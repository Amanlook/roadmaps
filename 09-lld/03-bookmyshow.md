# Low-Level Design: BookMyShow (Movie Booking System)

## 1. Requirements Clarification

**Functional Requirements:**
- Browse movies by city and theater
- View available shows and seat maps
- Select seats and book tickets
- Handle concurrent booking (no double-booking)
- Payment processing and booking confirmation
- Cancel booking with refund

**Non-Functional Requirements:**
- Seat selection must be atomic (no race conditions)
- Support thousands of concurrent users
- Booking timeout: hold seats for 5 minutes during payment

**Assumptions:**
- One screen per show at a time
- Fixed seat layout per screen
- No waitlist; if seats taken, user must pick others

## 2. Use Cases

| Actor  | Use Case                          |
|--------|-----------------------------------|
| User   | Search movies by city             |
| User   | View shows for a movie/theater    |
| User   | Select seats and initiate booking  |
| User   | Complete payment                  |
| User   | Cancel booking                    |
| System | Hold seats temporarily            |
| System | Release expired holds             |

## 3. Class Diagram (ASCII)

```
+----------+      +----------+1----*>+---------+1----*>+----------+
|  City    |1---*>| Theater  |       | Screen  |       |  Seat    |
|----------|      |----------|       |---------|       |----------|
| name     |      | name     |       | screen_id|      | row      |
| theaters |      | screens  |       | seats[] |       | number   |
+----------+      | city     |       +---------+       | seat_type|
                  +----------+           |1             +----------+
                                         |
+----------+      +----------+      +----+----+
|  Movie   |1---*>|  Show    |*---->| Screen  |
|----------|      |----------|      +---------+
| title    |      | movie    |
| duration |      | screen   |       +-----------+
| genre    |      | start    |       | SeatStatus|
+----------+      | seats{}  |       |-----------|
                  |----------|       | AVAILABLE  |
                  | lock_seat|       | HELD       |
                  | book()   |       | BOOKED     |
                  +----------+       +-----------+
                       |1
                       |            +-------------+
                  +----+-----+      | Payment     |
                  | Booking  |----->|-------------|
                  |----------|      | process()   |
                  | booking_id|     +-------------+
                  | user     |
                  | show     |
                  | seats[]  |
                  | status   |
                  | total    |
                  +----------+
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `Show` manages seat availability; `BookingService` orchestrates booking flow |
| **OCP** | New seat types or payment methods added without modifying core booking |
| **LSP** | All `PaymentGateway` implementations are interchangeable |
| **ISP** | `Searchable` interface separated from `Bookable` |
| **DIP** | `BookingService` depends on abstract `PaymentGateway` |

## 5. Design Patterns

- **Strategy Pattern** -- payment gateway selection
- **Observer Pattern** -- notify user on booking confirmation/cancellation
- **Repository Pattern** -- data access abstraction for movies, shows

## 6. Implementation

```python
import threading
import time
import uuid
from abc import ABC, abstractmethod
from enum import Enum
from dataclasses import dataclass, field
from datetime import datetime
from typing import Optional


# ── Enums ──────────────────────────────────────────────

class SeatType(Enum):
    REGULAR = "REGULAR"
    PREMIUM = "PREMIUM"
    VIP = "VIP"


class SeatStatus(Enum):
    AVAILABLE = "AVAILABLE"
    HELD = "HELD"
    BOOKED = "BOOKED"


class BookingStatus(Enum):
    PENDING = "PENDING"
    CONFIRMED = "CONFIRMED"
    CANCELLED = "CANCELLED"


SEAT_PRICES: dict[SeatType, float] = {
    SeatType.REGULAR: 150.0,
    SeatType.PREMIUM: 250.0,
    SeatType.VIP: 400.0,
}

HOLD_TIMEOUT_SEC = 300  # 5 minutes


# ── Domain Models ──────────────────────────────────────

@dataclass
class Seat:
    row: str
    number: int
    seat_type: SeatType

    @property
    def seat_id(self) -> str:
        return f"{self.row}{self.number}"


class Movie:
    def __init__(self, title: str, duration_min: int, genre: str):
        self.movie_id = str(uuid.uuid4())[:8]
        self.title = title
        self.duration_min = duration_min
        self.genre = genre


class Screen:
    def __init__(self, screen_id: str, seats: list[Seat]):
        self.screen_id = screen_id
        self.seats = seats


class Show:
    """A specific screening of a movie on a screen at a time."""
    def __init__(self, show_id: str, movie: Movie, screen: Screen, start_time: datetime):
        self.show_id = show_id
        self.movie = movie
        self.screen = screen
        self.start_time = start_time
        # Per-show seat status: seat_id -> (status, hold_time)
        self._seat_status: dict[str, tuple[SeatStatus, float]] = {
            s.seat_id: (SeatStatus.AVAILABLE, 0.0) for s in screen.seats
        }
        self._seat_map: dict[str, Seat] = {s.seat_id: s for s in screen.seats}
        self._lock = threading.Lock()

    def get_available_seats(self) -> list[Seat]:
        self._release_expired_holds()
        with self._lock:
            return [self._seat_map[sid] for sid, (st, _) in self._seat_status.items()
                    if st == SeatStatus.AVAILABLE]

    def hold_seats(self, seat_ids: list[str]) -> bool:
        """Atomically hold seats. Returns False if any seat unavailable."""
        self._release_expired_holds()
        with self._lock:
            # Check all seats are available
            for sid in seat_ids:
                status, _ = self._seat_status.get(sid, (None, 0))
                if status != SeatStatus.AVAILABLE:
                    return False
            # Hold all
            now = time.time()
            for sid in seat_ids:
                self._seat_status[sid] = (SeatStatus.HELD, now)
            return True

    def confirm_seats(self, seat_ids: list[str]) -> bool:
        with self._lock:
            for sid in seat_ids:
                status, _ = self._seat_status.get(sid, (None, 0))
                if status != SeatStatus.HELD:
                    return False
            for sid in seat_ids:
                self._seat_status[sid] = (SeatStatus.BOOKED, 0.0)
            return True

    def release_seats(self, seat_ids: list[str]):
        with self._lock:
            for sid in seat_ids:
                if sid in self._seat_status:
                    self._seat_status[sid] = (SeatStatus.AVAILABLE, 0.0)

    def _release_expired_holds(self):
        with self._lock:
            now = time.time()
            for sid, (status, hold_time) in list(self._seat_status.items()):
                if status == SeatStatus.HELD and (now - hold_time) > HOLD_TIMEOUT_SEC:
                    self._seat_status[sid] = (SeatStatus.AVAILABLE, 0.0)


class Theater:
    def __init__(self, name: str, city: str, screens: list[Screen]):
        self.name = name
        self.city = city
        self.screens = screens
        self.shows: list[Show] = []

    def add_show(self, show: Show):
        self.shows.append(show)


@dataclass
class User:
    user_id: str
    name: str
    email: str


# ── Booking ────────────────────────────────────────────

class Booking:
    def __init__(self, user: User, show: Show, seats: list[Seat]):
        self.booking_id = str(uuid.uuid4())[:8]
        self.user = user
        self.show = show
        self.seats = seats
        self.status = BookingStatus.PENDING
        self.total = sum(SEAT_PRICES[s.seat_type] for s in seats)
        self.created_at = datetime.now()


# ── Payment Gateway ───────────────────────────────────

class PaymentGateway(ABC):
    @abstractmethod
    def process(self, amount: float, user: User) -> bool:
        pass


class DummyPaymentGateway(PaymentGateway):
    def process(self, amount: float, user: User) -> bool:
        print(f"  Payment of ${amount} processed for {user.name}")
        return True


# ── Booking Service ───────────────────────────────────

class BookingService:
    def __init__(self, payment_gateway: PaymentGateway):
        self.payment_gateway = payment_gateway
        self.bookings: dict[str, Booking] = {}
        self._lock = threading.Lock()

    def create_booking(self, user: User, show: Show, seat_ids: list[str]) -> Optional[Booking]:
        # Step 1: Hold seats atomically
        if not show.hold_seats(seat_ids):
            print(f"  Seats {seat_ids} not available for {user.name}")
            return None

        seats = [show._seat_map[sid] for sid in seat_ids]
        booking = Booking(user, show, seats)

        # Step 2: Process payment
        if not self.payment_gateway.process(booking.total, user):
            show.release_seats(seat_ids)
            print(f"  Payment failed, seats released")
            return None

        # Step 3: Confirm
        if not show.confirm_seats(seat_ids):
            print(f"  Confirmation failed (hold expired)")
            return None

        booking.status = BookingStatus.CONFIRMED
        with self._lock:
            self.bookings[booking.booking_id] = booking
        print(f"  Booking {booking.booking_id} confirmed: {[s.seat_id for s in seats]} = ${booking.total}")
        return booking

    def cancel_booking(self, booking_id: str) -> bool:
        with self._lock:
            booking = self.bookings.get(booking_id)
        if not booking or booking.status != BookingStatus.CONFIRMED:
            return False
        booking.show.release_seats([s.seat_id for s in booking.seats])
        booking.status = BookingStatus.CANCELLED
        print(f"  Booking {booking_id} cancelled, refund ${booking.total}")
        return True


# ── Search Service ─────────────────────────────────────

class SearchService:
    def __init__(self):
        self.theaters: list[Theater] = []

    def add_theater(self, theater: Theater):
        self.theaters.append(theater)

    def search_by_city(self, city: str) -> list[Theater]:
        return [t for t in self.theaters if t.city.lower() == city.lower()]

    def search_shows_by_movie(self, city: str, movie_title: str) -> list[Show]:
        shows = []
        for t in self.search_by_city(city):
            for s in t.shows:
                if s.movie.title.lower() == movie_title.lower():
                    shows.append(s)
        return shows


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    # Setup
    seats = [Seat(r, n, SeatType.REGULAR if r < "D" else SeatType.PREMIUM)
             for r in "ABCDE" for n in range(1, 6)]
    screen = Screen("S1", seats)
    movie = Movie("Inception", 148, "Sci-Fi")
    show = Show("SH1", movie, screen, datetime(2025, 6, 15, 18, 0))
    theater = Theater("PVR Cinemas", "Mumbai", [screen])
    theater.add_show(show)

    search = SearchService()
    search.add_theater(theater)
    booking_svc = BookingService(DummyPaymentGateway())

    user1 = User("U1", "Alice", "alice@mail.com")
    user2 = User("U2", "Bob", "bob@mail.com")

    # Show available
    avail = show.get_available_seats()
    print(f"Available seats: {len(avail)}")

    # Both users try to book overlapping seats concurrently
    def book(user, seat_ids):
        booking_svc.create_booking(user, show, seat_ids)

    t1 = threading.Thread(target=book, args=(user1, ["A1", "A2"]))
    t2 = threading.Thread(target=book, args=(user2, ["A1", "A3"]))  # A1 conflicts
    t1.start()
    t2.start()
    t1.join()
    t2.join()

    avail = show.get_available_seats()
    print(f"Available seats after booking: {len(avail)}")
```

## 7. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Lock per Show | Allows parallel booking across shows | Contention on popular shows |
| Hold-then-confirm | Prevents payment without seat guarantee | Seats blocked during slow payments |
| In-memory state | Fast, simple | Lost on restart; use DB in production |
| Flat seat pricing | Simple | No dynamic/surge pricing |

## 8. Extensibility

- **Coupon/discount system** -- add `DiscountStrategy` applied before payment
- **Waitlist** -- queue users when show is full; notify on cancellation
- **Multiple cities/chains** -- `SearchService` scales with indexing
- **Seat map UI** -- `Screen` provides grid layout metadata
- **Notifications** -- observer pattern for email/SMS on booking events
