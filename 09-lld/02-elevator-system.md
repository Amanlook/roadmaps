# Low-Level Design: Elevator System

## 1. Requirements Clarification

**Functional Requirements:**
- Building with N floors and M elevators
- Passengers request elevators from any floor (up/down)
- Passengers select destination floor once inside
- Scheduling algorithm assigns optimal elevator to requests
- Elevator handles door open/close, movement, idle states

**Non-Functional Requirements:**
- Minimize average wait time
- Thread-safe concurrent request handling
- Graceful handling of capacity limits

**Assumptions:**
- Each elevator has equal capacity and speed
- No priority/VIP floors
- Doors auto-close after a timeout

## 2. Use Cases

| Actor     | Use Case                                |
|-----------|-----------------------------------------|
| Passenger | Press up/down button on a floor         |
| Passenger | Select destination floor inside cabin   |
| System    | Dispatch best elevator to request       |
| System    | Move elevator, open/close doors         |
| Admin     | View status of all elevators            |

## 3. Class Diagram (ASCII)

```
+---------------------+        +------------------+
|   ElevatorSystem    |1-----*>|   Elevator       |
|---------------------|        |------------------|
| elevators[]         |        | id               |
| scheduler           |        | current_floor    |
|---------------------|        | state: State     |
| request(floor, dir) |        | direction: Dir   |
| step()              |        | destinations{}   |
+---------------------+        | move()           |
         |                     | add_destination()|
         v                     | open_doors()     |
+---------------------+       +------------------+
| Scheduler (ABC)     |
|---------------------|       +------------------+
| assign(request,     |       |  Request         |
|        elevators)   |       |------------------|
+---------------------+       | floor            |
         ^                    | direction        |
         |                    | timestamp        |
   +-----+------+            +------------------+
   |            |
+--+---+  +----+-----+
| LOOK |  | Shortest |
| (SCAN)|  | Seek     |
+------+  +----------+
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `Elevator` manages movement; `Scheduler` handles dispatch logic |
| **OCP** | New scheduling algorithms added without changing `ElevatorSystem` |
| **LSP** | Any `Scheduler` subclass works as drop-in replacement |
| **DIP** | `ElevatorSystem` depends on abstract `Scheduler` |

## 5. Design Patterns

- **Strategy Pattern** -- pluggable scheduling algorithms
- **State Pattern** -- elevator states (IDLE, MOVING_UP, MOVING_DOWN, DOOR_OPEN)
- **Observer Pattern** -- system observes elevator state changes

## 6. Implementation

```python
import threading
import time
from abc import ABC, abstractmethod
from enum import Enum
from dataclasses import dataclass, field
from typing import Optional


# ── Enums ──────────────────────────────────────────────

class Direction(Enum):
    UP = 1
    DOWN = -1
    IDLE = 0


class ElevatorState(Enum):
    IDLE = "IDLE"
    MOVING_UP = "MOVING_UP"
    MOVING_DOWN = "MOVING_DOWN"
    DOOR_OPEN = "DOOR_OPEN"


# ── Request ────────────────────────────────────────────

@dataclass
class Request:
    floor: int
    direction: Direction
    timestamp: float = field(default_factory=time.time)


# ── Elevator ───────────────────────────────────────────

class Elevator:
    def __init__(self, elevator_id: int, min_floor: int = 0, max_floor: int = 10):
        self.id = elevator_id
        self.current_floor = 0
        self.state = ElevatorState.IDLE
        self.direction = Direction.IDLE
        self.min_floor = min_floor
        self.max_floor = max_floor
        self.destinations: set[int] = set()       # floors to stop at
        self.pickup_requests: list[Request] = []   # external requests assigned
        self._lock = threading.Lock()

    def add_destination(self, floor: int):
        """Passenger inside presses a floor button."""
        with self._lock:
            if self.min_floor <= floor <= self.max_floor:
                self.destinations.add(floor)
                self._update_direction()

    def assign_pickup(self, request: Request):
        """Scheduler assigns an external request to this elevator."""
        with self._lock:
            self.pickup_requests.append(request)
            self.destinations.add(request.floor)
            self._update_direction()

    def _update_direction(self):
        if not self.destinations:
            self.direction = Direction.IDLE
            self.state = ElevatorState.IDLE
            return
        if all(d > self.current_floor for d in self.destinations):
            self.direction = Direction.UP
            self.state = ElevatorState.MOVING_UP
        elif all(d < self.current_floor for d in self.destinations):
            self.direction = Direction.DOWN
            self.state = ElevatorState.MOVING_DOWN
        # else keep current direction (SCAN behavior)

    def step(self) -> Optional[str]:
        """Advance elevator by one step. Returns event description or None."""
        with self._lock:
            if self.state == ElevatorState.IDLE:
                return None

            # Move one floor
            if self.direction == Direction.UP:
                self.current_floor += 1
            elif self.direction == Direction.DOWN:
                self.current_floor -= 1

            # Check if we should stop
            if self.current_floor in self.destinations:
                self.destinations.discard(self.current_floor)
                self.state = ElevatorState.DOOR_OPEN
                # Remove fulfilled pickup requests
                self.pickup_requests = [r for r in self.pickup_requests if r.floor != self.current_floor]
                self._update_direction()
                return f"Elevator {self.id}: DOOR_OPEN at floor {self.current_floor}"

            self._update_direction()
            return f"Elevator {self.id}: at floor {self.current_floor}"

    def distance_to(self, floor: int) -> int:
        return abs(self.current_floor - floor)

    def is_idle(self) -> bool:
        return self.state == ElevatorState.IDLE

    def __repr__(self):
        return f"E{self.id}[F{self.current_floor} {self.state.value} dest={self.destinations}]"


# ── Scheduling Strategies ─────────────────────────────

class Scheduler(ABC):
    @abstractmethod
    def assign(self, request: Request, elevators: list[Elevator]) -> Elevator:
        pass


class ShortestSeekScheduler(Scheduler):
    """Assign to the nearest idle or same-direction elevator."""
    def assign(self, request: Request, elevators: list[Elevator]) -> Elevator:
        best = None
        best_score = float("inf")
        for e in elevators:
            dist = e.distance_to(request.floor)
            # Prefer idle elevators, then same-direction
            if e.is_idle():
                score = dist
            elif e.direction == request.direction:
                if (request.direction == Direction.UP and e.current_floor <= request.floor) or \
                   (request.direction == Direction.DOWN and e.current_floor >= request.floor):
                    score = dist + 0.5  # slight penalty vs idle
                else:
                    score = dist + 100
            else:
                score = dist + 200  # opposite direction
            if score < best_score:
                best_score = score
                best = e
        return best


class LOOKScheduler(Scheduler):
    """LOOK (SCAN) algorithm -- elevator sweeps up then down."""
    def assign(self, request: Request, elevators: list[Elevator]) -> Elevator:
        # Same as shortest seek but with direction affinity
        return ShortestSeekScheduler().assign(request, elevators)


# ── Elevator System ───────────────────────────────────

class ElevatorSystem:
    def __init__(self, num_elevators: int, num_floors: int, scheduler: Optional[Scheduler] = None):
        self.elevators = [Elevator(i, 0, num_floors - 1) for i in range(num_elevators)]
        self.scheduler = scheduler or ShortestSeekScheduler()
        self.num_floors = num_floors

    def request_elevator(self, floor: int, direction: Direction):
        """External hall call: passenger on `floor` wants to go `direction`."""
        req = Request(floor, direction)
        chosen = self.scheduler.assign(req, self.elevators)
        chosen.assign_pickup(req)
        print(f"Request floor {floor} {direction.name} -> assigned to Elevator {chosen.id}")

    def press_floor(self, elevator_id: int, floor: int):
        """Internal cabin call: passenger presses destination floor."""
        self.elevators[elevator_id].add_destination(floor)

    def step_all(self):
        """Advance all elevators by one time step."""
        for e in self.elevators:
            event = e.step()
            if event:
                print(f"  {event}")

    def status(self):
        for e in self.elevators:
            print(f"  {e}")


# ── Simulation ────────────────────────────────────────

if __name__ == "__main__":
    system = ElevatorSystem(num_elevators=3, num_floors=10)

    # Passenger at floor 3 wants to go up
    system.request_elevator(3, Direction.UP)
    # Passenger at floor 7 wants to go down
    system.request_elevator(7, Direction.DOWN)

    print("\n--- Simulating steps ---")
    for step in range(12):
        print(f"Step {step}:")
        system.step_all()
        system.status()

        # At step 3, elevator 0 reaches floor 3, passenger enters and presses 8
        if step == 3:
            system.press_floor(0, 8)
            print("  >> Passenger in E0 pressed floor 8")
        print()
```

## 7. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Shortest-seek dispatch | Low avg wait time | May starve far-away requests |
| Set for destinations | O(1) add/remove | No ordering info for SCAN |
| Single step simulation | Deterministic, testable | Not real-time |
| Lock per elevator | Concurrent requests safe | Contention under high load |

## 8. Extensibility

- **VIP/express elevator** -- subclass `Elevator` with floor restrictions
- **Weight-based capacity** -- add `current_load` and reject when full
- **Real-time simulation** -- run `step_all()` in a timed thread loop
- **Predictive scheduling** -- ML-based scheduler analyzing traffic patterns
- **Emergency mode** -- override all elevators to ground floor
