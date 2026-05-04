# Low-Level Design: Parking Lot System

## 1. Requirements Clarification

**Functional Requirements:**
- Multi-level parking lot with configurable floors and spots per floor
- Support different vehicle types: motorcycle, car, bus/truck
- Entry and exit gates with ticket generation
- Payment system supporting hourly rates by vehicle type
- Real-time spot availability tracking
- Assign nearest available spot to vehicle

**Non-Functional Requirements:**
- Thread-safe spot allocation (concurrent entry/exit)
- O(1) spot lookup for availability
- Extensible for new vehicle types and payment methods

**Assumptions:**
- One ticket per vehicle; no re-entry on same ticket
- Motorcycles fit in any spot; cars in compact or large; buses need large only
- Flat hourly rate per vehicle type

## 2. Use Cases

| Actor    | Use Case                        |
|----------|---------------------------------|
| Driver   | Enter lot, receive ticket       |
| Driver   | Exit lot, pay fee               |
| Admin    | View occupancy per floor        |
| System   | Assign optimal spot             |
| System   | Calculate parking fee           |

## 3. Class Diagram (ASCII)

```
+----------------+       +----------------+       +------------------+
|  ParkingLot    |1----*>|  Floor         |1----*>|  ParkingSpot     |
|----------------|       |----------------|       |------------------|
| floors[]       |       | floor_number   |       | spot_id          |
| entry_gates[]  |       | spots[]        |       | spot_type: Enum  |
| exit_gates[]   |       |----------------|       | vehicle: Vehicle |
|----------------|       | get_available()|       | is_available()   |
| add_floor()    |       +----------------+       | park(vehicle)    |
| find_spot()    |                                 | unpark()         |
| process_entry()|       +----------------+       +------------------+
| process_exit() |       |  Vehicle       |
+----------------+       |----------------|       +------------------+
        |                | license_plate  |       |  Ticket          |
        |                | vehicle_type   |       |------------------|
        v                +----------------+       | ticket_id        |
+----------------+              ^                 | vehicle          |
|  Gate          |              |                  | spot             |
|----------------|    +---------+---------+       | entry_time       |
| gate_id        |    | Car | Moto | Bus  |       | exit_time        |
| gate_type:Enum |    +-------------------+       +------------------+
+----------------+                                        |
                         +------------------+             v
                         | PaymentProcessor |    +------------------+
                         |------------------|    | HourlyRatePolicy |
                         | process(ticket)  |    |------------------|
                         +------------------+    | calculate(ticket)|
                                                 +------------------+
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `ParkingSpot` manages spot state only; `PaymentProcessor` handles billing only |
| **OCP** | New vehicle types added via enum + new rate policy without modifying existing code |
| **LSP** | All vehicle subclasses substitutable where `Vehicle` is expected |
| **ISP** | `ParkingStrategy` interface has single method `find_spot` |
| **DIP** | `ParkingLot` depends on abstract `ParkingStrategy`, not concrete implementations |

## 5. Design Patterns

- **Strategy Pattern** -- pluggable spot-finding algorithms (nearest, spread-out)
- **Factory Pattern** -- `VehicleFactory` creates vehicle objects from type
- **Singleton Pattern** -- single `ParkingLot` instance

## 6. Implementation

```python
import threading
import time
import uuid
from abc import ABC, abstractmethod
from enum import Enum
from datetime import datetime
from typing import Optional


# ── Enums ──────────────────────────────────────────────

class VehicleType(Enum):
    MOTORCYCLE = 1
    CAR = 2
    BUS = 3


class SpotType(Enum):
    SMALL = 1      # motorcycle only
    COMPACT = 2    # motorcycle or car
    LARGE = 3      # any vehicle


class GateType(Enum):
    ENTRY = 1
    EXIT = 2


SPOT_COMPATIBILITY: dict[VehicleType, list[SpotType]] = {
    VehicleType.MOTORCYCLE: [SpotType.SMALL, SpotType.COMPACT, SpotType.LARGE],
    VehicleType.CAR: [SpotType.COMPACT, SpotType.LARGE],
    VehicleType.BUS: [SpotType.LARGE],
}

HOURLY_RATES: dict[VehicleType, float] = {
    VehicleType.MOTORCYCLE: 10.0,
    VehicleType.CAR: 20.0,
    VehicleType.BUS: 40.0,
}


# ── Domain Models ──────────────────────────────────────

class Vehicle:
    def __init__(self, license_plate: str, vehicle_type: VehicleType):
        self.license_plate = license_plate
        self.vehicle_type = vehicle_type


class ParkingSpot:
    def __init__(self, spot_id: str, spot_type: SpotType, floor_number: int):
        self.spot_id = spot_id
        self.spot_type = spot_type
        self.floor_number = floor_number
        self.vehicle: Optional[Vehicle] = None
        self._lock = threading.Lock()

    def is_available(self) -> bool:
        return self.vehicle is None

    def can_fit(self, vehicle: Vehicle) -> bool:
        return self.spot_type in SPOT_COMPATIBILITY[vehicle.vehicle_type]

    def park(self, vehicle: Vehicle) -> bool:
        with self._lock:
            if not self.is_available() or not self.can_fit(vehicle):
                return False
            self.vehicle = vehicle
            return True

    def unpark(self) -> Optional[Vehicle]:
        with self._lock:
            v = self.vehicle
            self.vehicle = None
            return v


class Floor:
    def __init__(self, floor_number: int, spots: list[ParkingSpot]):
        self.floor_number = floor_number
        self.spots = spots

    def get_available_spots(self, vehicle_type: VehicleType) -> list[ParkingSpot]:
        return [s for s in self.spots if s.is_available() and s.can_fit(Vehicle("", vehicle_type))]

    def occupancy(self) -> tuple[int, int]:
        used = sum(1 for s in self.spots if not s.is_available())
        return used, len(self.spots)


class Ticket:
    def __init__(self, vehicle: Vehicle, spot: ParkingSpot):
        self.ticket_id = str(uuid.uuid4())[:8]
        self.vehicle = vehicle
        self.spot = spot
        self.entry_time = datetime.now()
        self.exit_time: Optional[datetime] = None

    def close(self):
        self.exit_time = datetime.now()

    def duration_hours(self) -> float:
        end = self.exit_time or datetime.now()
        return max((end - self.entry_time).total_seconds() / 3600, 1)


class Gate:
    def __init__(self, gate_id: str, gate_type: GateType):
        self.gate_id = gate_id
        self.gate_type = gate_type


# ── Strategy Pattern ───────────────────────────────────

class ParkingStrategy(ABC):
    @abstractmethod
    def find_spot(self, floors: list[Floor], vehicle: Vehicle) -> Optional[ParkingSpot]:
        pass


class NearestSpotStrategy(ParkingStrategy):
    """Assign the first available compatible spot starting from floor 0."""
    def find_spot(self, floors: list[Floor], vehicle: Vehicle) -> Optional[ParkingSpot]:
        for floor in sorted(floors, key=lambda f: f.floor_number):
            for spot in floor.spots:
                if spot.is_available() and spot.can_fit(vehicle):
                    return spot
        return None


# ── Payment ────────────────────────────────────────────

class PaymentProcessor:
    def calculate_fee(self, ticket: Ticket) -> float:
        rate = HOURLY_RATES[ticket.vehicle.vehicle_type]
        return round(ticket.duration_hours() * rate, 2)

    def process(self, ticket: Ticket) -> float:
        ticket.close()
        return self.calculate_fee(ticket)


# ── Parking Lot (Singleton) ───────────────────────────

class ParkingLot:
    _instance = None
    _lock = threading.Lock()

    def __new__(cls, *args, **kwargs):
        with cls._lock:
            if cls._instance is None:
                cls._instance = super().__new__(cls)
            return cls._instance

    def __init__(self):
        if hasattr(self, "_initialized"):
            return
        self._initialized = True
        self.floors: list[Floor] = []
        self.entry_gates: list[Gate] = []
        self.exit_gates: list[Gate] = []
        self.active_tickets: dict[str, Ticket] = {}  # license_plate -> ticket
        self.strategy: ParkingStrategy = NearestSpotStrategy()
        self.payment = PaymentProcessor()
        self._ticket_lock = threading.Lock()

    @classmethod
    def reset(cls):
        cls._instance = None

    def add_floor(self, floor: Floor):
        self.floors.append(floor)

    def set_strategy(self, strategy: ParkingStrategy):
        self.strategy = strategy

    def process_entry(self, vehicle: Vehicle) -> Optional[Ticket]:
        spot = self.strategy.find_spot(self.floors, vehicle)
        if spot is None:
            print(f"No spot available for {vehicle.license_plate}")
            return None
        if not spot.park(vehicle):
            return None
        ticket = Ticket(vehicle, spot)
        with self._ticket_lock:
            self.active_tickets[vehicle.license_plate] = ticket
        print(f"Ticket {ticket.ticket_id} issued | Spot {spot.spot_id} Floor {spot.floor_number}")
        return ticket

    def process_exit(self, license_plate: str) -> Optional[float]:
        with self._ticket_lock:
            ticket = self.active_tickets.pop(license_plate, None)
        if ticket is None:
            print(f"No active ticket for {license_plate}")
            return None
        fee = self.payment.process(ticket)
        ticket.spot.unpark()
        print(f"Vehicle {license_plate} exited | Fee: ${fee}")
        return fee

    def display_availability(self):
        for floor in self.floors:
            used, total = floor.occupancy()
            print(f"  Floor {floor.floor_number}: {total - used}/{total} available")


# ── Helper: build a lot ───────────────────────────────

def build_lot(num_floors: int = 3, spots_per_floor: int = 10) -> ParkingLot:
    ParkingLot.reset()
    lot = ParkingLot()
    spot_types = [SpotType.SMALL, SpotType.COMPACT, SpotType.LARGE]
    for f in range(num_floors):
        spots = []
        for s in range(spots_per_floor):
            st = spot_types[s % len(spot_types)]
            spots.append(ParkingSpot(f"F{f}-S{s}", st, f))
        lot.add_floor(Floor(f, spots))
    return lot


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    lot = build_lot(3, 6)
    lot.display_availability()

    t1 = lot.process_entry(Vehicle("ABC-123", VehicleType.CAR))
    t2 = lot.process_entry(Vehicle("MOTO-1", VehicleType.MOTORCYCLE))
    t3 = lot.process_entry(Vehicle("BUS-99", VehicleType.BUS))
    lot.display_availability()

    time.sleep(1)
    lot.process_exit("ABC-123")
    lot.process_exit("MOTO-1")
    lot.display_availability()
```

## 7. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Singleton ParkingLot | Simple global access | Hard to test; need `reset()` |
| Per-spot lock | Fine-grained concurrency | Memory overhead per lock |
| Linear scan for spot | Simple | O(floors * spots); use heap for large lots |
| Flat hourly rate | Easy to reason about | No tiered/dynamic pricing |

## 8. Extensibility

- **New vehicle types** -- add enum value + spot compatibility + rate
- **Dynamic pricing** -- replace `PaymentProcessor` with strategy pattern
- **Reservation system** -- add `ReservedSpot` state and timer-based release
- **EV charging spots** -- new `SpotType.EV_CHARGING` with power tracking
- **Analytics** -- add observer pattern to publish entry/exit events
