# Low-Level Design: Meeting/Calendar Scheduler

## 1. Requirements Clarification

**Functional Requirements:**
- Users have calendars with events/meetings
- Find available time slots across multiple participants
- Book a meeting room with conflict detection
- Support recurring meetings (daily, weekly, monthly)
- View calendar for a specific date or range
- Cancel or modify meetings
- Multiple room selection strategies (first available, smallest, largest)

**Non-Functional Requirements:**
- O(N log N) conflict detection using interval overlap algorithm
- Clean separation: calendar management, room booking, scheduling
- Extensible for new recurrence patterns and room selection strategies

**Assumptions:**
- Time slots are in 30-minute increments
- Working hours: 9:00 AM to 6:00 PM
- Single timezone (no cross-timezone handling)
- No external calendar integration (Google Calendar, Outlook)
- No attendee RSVP tracking

## 2. Use Cases

| Actor   | Use Case                                                |
|---------|---------------------------------------------------------|
| User    | View my calendar for a day/week                        |
| User    | Book a meeting with participants and a room             |
| User    | Cancel or modify an existing meeting                    |
| User    | Find available slots across multiple participants       |
| System  | Detect room booking conflicts                          |
| System  | Select optimal room based on strategy                   |
| System  | Generate recurring meeting instances                    |
| System  | Validate meeting time within working hours              |

## 3. Class Diagram (ASCII)

```
+─────────────────────+        +──────────────────────+
| MeetingScheduler     |1──────*| Meeting              |
|─────────────────────|        |──────────────────────|
| users{}              |        | meeting_id           |
| rooms{}              |        | title                |
| meetings{}           |        | organizer            |
| room_strategy        |        | participants[]       |
|─────────────────────|        | room                 |
| add_user()           |        | time_slot            |
| add_room()           |        | recurrence           |
| schedule_meeting()   |        | is_cancelled         |
| cancel_meeting()     |        |──────────────────────|
| find_available_slots()|       | cancel()             |
| get_calendar()       |        | conflicts_with()     |
+─────────────────────+        +──────────────────────+

+──────────────────────+        +──────────────────────+
| User                 |        | MeetingRoom          |
|──────────────────────|        |──────────────────────|
| user_id              |        | room_id              |
| name                 |        | name                 |
| email                |        | capacity             |
| calendar: Calendar   |        | floor                |
|──────────────────────|        | amenities[]          |
| get_meetings()       |        | bookings[]           |
| is_available()       |        |──────────────────────|
+──────────────────────+        | is_available()       |
         |                      | book()               |
         | has-a                | cancel_booking()     |
         ▼                      +──────────────────────+
+──────────────────────+
| Calendar             |        +──────────────────────+
|──────────────────────|        | TimeSlot             |
| meetings[]           |        |──────────────────────|
|──────────────────────|        | start: datetime      |
| add_meeting()        |        | end: datetime        |
| remove_meeting()     |        |──────────────────────|
| get_meetings_on()    |        | overlaps_with()      |
| find_free_slots()    |        | duration_minutes()   |
+──────────────────────+        | contains()           |
                                +──────────────────────+

+──────────────────────+        +──────────────────────+
| RoomStrategy (ABC)   |        | Recurrence           |
|──────────────────────|        |──────────────────────|
| select_room()        |        | pattern: RecurPattern|
+──────────────────────+        | interval: int        |
         ^                      | end_date             |
    +────+────+────+            | occurrences: int     |
    |         |    |            |──────────────────────|
 First     Smallest Largest    | generate_dates()     |
 Available  Room    Room       +──────────────────────+
 Strategy  Strategy Strategy
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `Calendar` manages a user's schedule; `MeetingRoom` manages its bookings; `MeetingScheduler` orchestrates; `TimeSlot` handles interval logic |
| **OCP** | New room selection strategies and recurrence patterns added without modifying scheduler |
| **LSP** | All `RoomStrategy` subclasses substitutable for room selection |
| **ISP** | `RoomStrategy` has single method `select_room()`; `TimeSlot` focuses on interval operations |
| **DIP** | `MeetingScheduler` depends on abstract `RoomStrategy`, not concrete implementations |

## 5. Design Patterns

- **Strategy Pattern** — room selection (first available, smallest, largest)
- **Interval overlap algorithm** — efficient conflict detection using sorted intervals

## 6. Implementation

```python
from abc import ABC, abstractmethod
from enum import Enum
from datetime import datetime, timedelta, date
from typing import Optional
import uuid


# ── Core Types ─────────────────────────────────────────

WORK_START_HOUR = 9
WORK_END_HOUR = 18
SLOT_DURATION_MIN = 30


class TimeSlot:
    """Represents a time interval [start, end)."""

    def __init__(self, start: datetime, end: datetime):
        if end <= start:
            raise ValueError(f"End time must be after start time: {start} → {end}")
        self.start = start
        self.end = end

    def overlaps_with(self, other: "TimeSlot") -> bool:
        """Check if two time slots overlap. [start1, end1) ∩ [start2, end2)."""
        return self.start < other.end and other.start < self.end

    def contains(self, point: datetime) -> bool:
        return self.start <= point < self.end

    def duration_minutes(self) -> int:
        return int((self.end - self.start).total_seconds() / 60)

    def __repr__(self):
        fmt = "%Y-%m-%d %H:%M"
        return f"[{self.start.strftime(fmt)} → {self.end.strftime(fmt)}]"

    def __eq__(self, other):
        return (isinstance(other, TimeSlot) and
                self.start == other.start and self.end == other.end)

    def __hash__(self):
        return hash((self.start, self.end))

    def __lt__(self, other):
        return self.start < other.start


# ── Recurrence ─────────────────────────────────────────

class RecurrencePattern(Enum):
    NONE = "none"
    DAILY = "daily"
    WEEKLY = "weekly"
    MONTHLY = "monthly"


class Recurrence:
    def __init__(self, pattern: RecurrencePattern,
                 interval: int = 1,
                 end_date: Optional[date] = None,
                 occurrences: Optional[int] = None):
        self.pattern = pattern
        self.interval = interval
        self.end_date = end_date
        self.occurrences = occurrences

    def generate_dates(self, start_date: date) -> list[date]:
        """Generate all occurrence dates starting from start_date."""
        if self.pattern == RecurrencePattern.NONE:
            return [start_date]

        dates = []
        current = start_date
        count = 0
        max_occ = self.occurrences or 52  # default max 52 occurrences

        while count < max_occ:
            if self.end_date and current > self.end_date:
                break
            dates.append(current)
            count += 1

            if self.pattern == RecurrencePattern.DAILY:
                current += timedelta(days=self.interval)
            elif self.pattern == RecurrencePattern.WEEKLY:
                current += timedelta(weeks=self.interval)
            elif self.pattern == RecurrencePattern.MONTHLY:
                # Move to same day next month(s)
                month = current.month + self.interval
                year = current.year + (month - 1) // 12
                month = ((month - 1) % 12) + 1
                try:
                    current = current.replace(year=year, month=month)
                except ValueError:
                    # Handle months with fewer days (e.g., Jan 31 → Feb 28)
                    import calendar
                    last_day = calendar.monthrange(year, month)[1]
                    current = current.replace(year=year, month=month, day=min(current.day, last_day))

        return dates

    def __repr__(self):
        if self.pattern == RecurrencePattern.NONE:
            return "One-time"
        suffix = f" (every {self.interval})" if self.interval > 1 else ""
        return f"{self.pattern.value}{suffix}"


# ── Meeting Room ───────────────────────────────────────

class MeetingRoom:
    def __init__(self, room_id: str, name: str, capacity: int,
                 floor: int = 1, amenities: Optional[list[str]] = None):
        self.room_id = room_id
        self.name = name
        self.capacity = capacity
        self.floor = floor
        self.amenities = amenities or []
        self.bookings: list[tuple[str, TimeSlot]] = []  # (meeting_id, time_slot)

    def is_available(self, time_slot: TimeSlot) -> bool:
        """Check if room is free during the given time slot."""
        return not any(ts.overlaps_with(time_slot)
                       for _, ts in self.bookings)

    def book(self, meeting_id: str, time_slot: TimeSlot) -> bool:
        if not self.is_available(time_slot):
            return False
        self.bookings.append((meeting_id, time_slot))
        self.bookings.sort(key=lambda x: x[1].start)
        return True

    def cancel_booking(self, meeting_id: str):
        self.bookings = [(mid, ts) for mid, ts in self.bookings
                         if mid != meeting_id]

    def __repr__(self):
        return (f"Room({self.name}, capacity={self.capacity}, "
                f"floor={self.floor}, amenities={self.amenities})")


# ── Strategy Pattern: Room Selection ───────────────────

class RoomSelectionStrategy(ABC):
    @abstractmethod
    def select_room(self, rooms: list[MeetingRoom], time_slot: TimeSlot,
                    required_capacity: int) -> Optional[MeetingRoom]:
        pass

    @abstractmethod
    def name(self) -> str:
        pass


class FirstAvailableStrategy(RoomSelectionStrategy):
    """Select first room that is available and fits capacity."""

    def select_room(self, rooms: list[MeetingRoom], time_slot: TimeSlot,
                    required_capacity: int) -> Optional[MeetingRoom]:
        for room in rooms:
            if room.capacity >= required_capacity and room.is_available(time_slot):
                return room
        return None

    def name(self) -> str:
        return "First Available"


class SmallestRoomStrategy(RoomSelectionStrategy):
    """Select smallest room that fits the participants (avoid wasting space)."""

    def select_room(self, rooms: list[MeetingRoom], time_slot: TimeSlot,
                    required_capacity: int) -> Optional[MeetingRoom]:
        candidates = [r for r in rooms
                      if r.capacity >= required_capacity and r.is_available(time_slot)]
        if not candidates:
            return None
        return min(candidates, key=lambda r: r.capacity)

    def name(self) -> str:
        return "Smallest Fit"


class LargestRoomStrategy(RoomSelectionStrategy):
    """Select largest available room (for comfort / flexibility)."""

    def select_room(self, rooms: list[MeetingRoom], time_slot: TimeSlot,
                    required_capacity: int) -> Optional[MeetingRoom]:
        candidates = [r for r in rooms
                      if r.capacity >= required_capacity and r.is_available(time_slot)]
        if not candidates:
            return None
        return max(candidates, key=lambda r: r.capacity)

    def name(self) -> str:
        return "Largest Available"


# ── Calendar ───────────────────────────────────────────

class Calendar:
    def __init__(self, owner_id: str):
        self.owner_id = owner_id
        self.meetings: list["Meeting"] = []

    def add_meeting(self, meeting: "Meeting"):
        self.meetings.append(meeting)

    def remove_meeting(self, meeting_id: str):
        self.meetings = [m for m in self.meetings if m.meeting_id != meeting_id]

    def get_meetings_on(self, target_date: date) -> list["Meeting"]:
        """Get all active meetings on a specific date."""
        return sorted(
            [m for m in self.meetings
             if not m.is_cancelled and m.time_slot.start.date() == target_date],
            key=lambda m: m.time_slot.start
        )

    def get_meetings_in_range(self, start: date, end: date) -> list["Meeting"]:
        """Get all active meetings in date range [start, end]."""
        return sorted(
            [m for m in self.meetings
             if not m.is_cancelled
             and start <= m.time_slot.start.date() <= end],
            key=lambda m: m.time_slot.start
        )

    def get_busy_slots(self, target_date: date) -> list[TimeSlot]:
        """Get sorted list of busy time slots on a date."""
        meetings = self.get_meetings_on(target_date)
        return [m.time_slot for m in meetings]

    def find_free_slots(self, target_date: date,
                        duration_min: int = 30) -> list[TimeSlot]:
        """Find free slots of given duration during working hours."""
        work_start = datetime.combine(target_date,
                                      datetime.min.time().replace(hour=WORK_START_HOUR))
        work_end = datetime.combine(target_date,
                                    datetime.min.time().replace(hour=WORK_END_HOUR))

        busy = self.get_busy_slots(target_date)
        free_slots = []
        current = work_start

        for slot in busy:
            if slot.start > current:
                # Free gap before this meeting
                gap_start = current
                gap_end = slot.start
                # Generate slots of requested duration within this gap
                while gap_start + timedelta(minutes=duration_min) <= gap_end:
                    free_slots.append(TimeSlot(gap_start,
                                               gap_start + timedelta(minutes=duration_min)))
                    gap_start += timedelta(minutes=SLOT_DURATION_MIN)
            current = max(current, slot.end)

        # Free time after last meeting until end of work
        while current + timedelta(minutes=duration_min) <= work_end:
            free_slots.append(TimeSlot(current,
                                       current + timedelta(minutes=duration_min)))
            current += timedelta(minutes=SLOT_DURATION_MIN)

        return free_slots


# ── User ───────────────────────────────────────────────

class User:
    def __init__(self, user_id: str, name: str, email: str):
        self.user_id = user_id
        self.name = name
        self.email = email
        self.calendar = Calendar(user_id)

    def get_meetings_on(self, target_date: date) -> list["Meeting"]:
        return self.calendar.get_meetings_on(target_date)

    def is_available(self, time_slot: TimeSlot) -> bool:
        """Check if user has no conflicting meetings."""
        for meeting in self.calendar.meetings:
            if not meeting.is_cancelled and meeting.time_slot.overlaps_with(time_slot):
                return False
        return True

    def __repr__(self):
        return f"User({self.name})"


# ── Meeting ────────────────────────────────────────────

class Meeting:
    def __init__(self, meeting_id: str, title: str, organizer: User,
                 participants: list[User], room: MeetingRoom,
                 time_slot: TimeSlot,
                 recurrence: Optional[Recurrence] = None):
        self.meeting_id = meeting_id
        self.title = title
        self.organizer = organizer
        self.participants = participants
        self.room = room
        self.time_slot = time_slot
        self.recurrence = recurrence or Recurrence(RecurrencePattern.NONE)
        self.is_cancelled = False

    def cancel(self):
        self.is_cancelled = True

    def conflicts_with(self, time_slot: TimeSlot) -> bool:
        return not self.is_cancelled and self.time_slot.overlaps_with(time_slot)

    def __repr__(self):
        status = " [CANCELLED]" if self.is_cancelled else ""
        return (f"{self.title} | {self.time_slot} | "
                f"Room: {self.room.name} | "
                f"Participants: {[u.name for u in self.participants]}{status}")


# ── Meeting Scheduler ──────────────────────────────────

class MeetingScheduler:
    def __init__(self, room_strategy: RoomSelectionStrategy):
        self.users: dict[str, User] = {}
        self.rooms: list[MeetingRoom] = []
        self.meetings: dict[str, Meeting] = {}
        self.room_strategy = room_strategy

    def add_user(self, user: User):
        self.users[user.user_id] = user

    def add_room(self, room: MeetingRoom):
        self.rooms.append(room)

    def set_room_strategy(self, strategy: RoomSelectionStrategy):
        self.room_strategy = strategy
        print(f"  Room strategy changed to: {strategy.name()}")

    def find_available_slots(self, participants: list[User],
                             target_date: date,
                             duration_min: int = 30) -> list[TimeSlot]:
        """
        Find time slots where ALL participants are free.

        Algorithm (interval overlap):
        1. Collect all busy intervals from all participants
        2. Sort by start time
        3. Merge overlapping intervals
        4. Free slots = gaps between merged busy intervals within working hours
        """
        # Step 1: Collect all busy intervals
        all_busy: list[TimeSlot] = []
        for user in participants:
            all_busy.extend(user.calendar.get_busy_slots(target_date))

        work_start = datetime.combine(target_date,
                                      datetime.min.time().replace(hour=WORK_START_HOUR))
        work_end = datetime.combine(target_date,
                                    datetime.min.time().replace(hour=WORK_END_HOUR))

        if not all_busy:
            # Everyone is free all day
            slots = []
            current = work_start
            while current + timedelta(minutes=duration_min) <= work_end:
                slots.append(TimeSlot(current,
                                      current + timedelta(minutes=duration_min)))
                current += timedelta(minutes=SLOT_DURATION_MIN)
            return slots

        # Step 2: Sort by start time
        all_busy.sort(key=lambda s: s.start)

        # Step 3: Merge overlapping intervals
        merged: list[TimeSlot] = [all_busy[0]]
        for slot in all_busy[1:]:
            last = merged[-1]
            if slot.start <= last.end:
                # Overlapping or adjacent — merge
                merged[-1] = TimeSlot(last.start, max(last.end, slot.end))
            else:
                merged.append(slot)

        # Step 4: Find gaps (free slots)
        free_slots: list[TimeSlot] = []
        current = work_start

        for busy in merged:
            if busy.start > current:
                gap_start = current
                gap_end = busy.start
                while gap_start + timedelta(minutes=duration_min) <= gap_end:
                    free_slots.append(TimeSlot(gap_start,
                                               gap_start + timedelta(minutes=duration_min)))
                    gap_start += timedelta(minutes=SLOT_DURATION_MIN)
            current = max(current, busy.end)

        # Gap after last busy interval
        while current + timedelta(minutes=duration_min) <= work_end:
            free_slots.append(TimeSlot(current,
                                       current + timedelta(minutes=duration_min)))
            current += timedelta(minutes=SLOT_DURATION_MIN)

        return free_slots

    def schedule_meeting(self, title: str, organizer: User,
                         participants: list[User], time_slot: TimeSlot,
                         recurrence: Optional[Recurrence] = None,
                         required_capacity: Optional[int] = None
                         ) -> list[Meeting]:
        """
        Schedule a meeting (possibly recurring).
        Returns list of created Meeting instances.
        """
        all_participants = [organizer] + [p for p in participants
                                          if p.user_id != organizer.user_id]
        capacity = required_capacity or len(all_participants)

        # Generate dates for recurring meetings
        rec = recurrence or Recurrence(RecurrencePattern.NONE)
        dates = rec.generate_dates(time_slot.start.date())

        created_meetings: list[Meeting] = []

        for meeting_date in dates:
            # Create time slot for this occurrence
            start = datetime.combine(meeting_date, time_slot.start.time())
            end = start + timedelta(minutes=time_slot.duration_minutes())
            slot = TimeSlot(start, end)

            # Check all participants available
            unavailable = [u for u in all_participants if not u.is_available(slot)]
            if unavailable:
                names = [u.name for u in unavailable]
                print(f"  Conflict on {meeting_date}: {names} not available at {slot}")
                continue

            # Find room using strategy
            room = self.room_strategy.select_room(self.rooms, slot, capacity)
            if not room:
                print(f"  No available room on {meeting_date} at {slot} "
                      f"(need capacity {capacity})")
                continue

            # Create meeting
            meeting_id = str(uuid.uuid4())
            meeting = Meeting(meeting_id, title, organizer,
                              all_participants, room, slot, rec)

            # Book room and add to calendars
            room.book(meeting_id, slot)
            for user in all_participants:
                user.calendar.add_meeting(meeting)
            self.meetings[meeting_id] = meeting
            created_meetings.append(meeting)

        return created_meetings

    def cancel_meeting(self, meeting_id: str) -> bool:
        meeting = self.meetings.get(meeting_id)
        if not meeting:
            print(f"  Meeting {meeting_id[:8]} not found")
            return False

        meeting.cancel()
        meeting.room.cancel_booking(meeting_id)
        for user in meeting.participants:
            user.calendar.remove_meeting(meeting_id)
        print(f"  Cancelled: {meeting.title}")
        return True

    def get_calendar(self, user: User, target_date: date) -> list[Meeting]:
        return user.get_meetings_on(target_date)


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    print("=" * 65)
    print("  MEETING / CALENDAR SCHEDULER DEMO")
    print("=" * 65)

    # Setup scheduler with smallest-room strategy
    scheduler = MeetingScheduler(SmallestRoomStrategy())

    # Add rooms
    rooms = [
        MeetingRoom("r1", "Huddle-A", capacity=4, floor=1, amenities=["whiteboard"]),
        MeetingRoom("r2", "Conference-B", capacity=10, floor=2,
                    amenities=["projector", "whiteboard", "video"]),
        MeetingRoom("r3", "Boardroom-C", capacity=20, floor=3,
                    amenities=["projector", "whiteboard", "video", "phone"]),
        MeetingRoom("r4", "Phone Booth-D", capacity=2, floor=1, amenities=[]),
    ]
    for room in rooms:
        scheduler.add_room(room)

    # Add users
    alice = User("u1", "Alice", "alice@example.com")
    bob = User("u2", "Bob", "bob@example.com")
    carol = User("u3", "Carol", "carol@example.com")
    dave = User("u4", "Dave", "dave@example.com")
    for user in [alice, bob, carol, dave]:
        scheduler.add_user(user)

    today = date(2026, 5, 4)

    # ── Demo 1: Schedule a meeting ──
    print("\n--- Demo 1: Schedule a Meeting ---")
    slot1 = TimeSlot(
        datetime(2026, 5, 4, 10, 0),
        datetime(2026, 5, 4, 11, 0)
    )
    meetings = scheduler.schedule_meeting(
        "Sprint Planning", alice, [bob, carol], slot1
    )
    for m in meetings:
        print(f"  Scheduled: {m}")

    # ── Demo 2: Conflict detection ──
    print("\n--- Demo 2: Conflict Detection ---")
    slot2 = TimeSlot(
        datetime(2026, 5, 4, 10, 30),
        datetime(2026, 5, 4, 11, 30)
    )
    meetings2 = scheduler.schedule_meeting(
        "Design Review", bob, [dave], slot2
    )
    # Bob has conflict at 10:30-11:00, should fail for bob
    if not meetings2:
        print("  No meeting created (conflict detected)")

    # Schedule without Bob — should work
    meetings2b = scheduler.schedule_meeting(
        "Design Review", dave, [carol], slot2
    )
    # Carol also has conflict at 10:30-11:00
    if not meetings2b:
        print("  Carol also has conflict — no meeting created")

    # Dave alone with Alice (who is also busy)
    meetings2c = scheduler.schedule_meeting(
        "Quick Sync", dave, [], slot2
    )
    for m in meetings2c:
        print(f"  Scheduled: {m}")

    # ── Demo 3: Find available slots ──
    print("\n--- Demo 3: Find Available Slots ---")
    print(f"  Finding 30-min slots where Alice, Bob, and Carol are all free on {today}:")
    available = scheduler.find_available_slots([alice, bob, carol], today, 30)
    for slot in available[:8]:
        print(f"    {slot}")
    if len(available) > 8:
        print(f"    ... and {len(available) - 8} more slots")

    print(f"\n  Finding 60-min slots:")
    available60 = scheduler.find_available_slots([alice, bob, carol], today, 60)
    for slot in available60[:5]:
        print(f"    {slot}")
    if len(available60) > 5:
        print(f"    ... and {len(available60) - 5} more slots")

    # ── Demo 4: Recurring meetings ──
    print("\n--- Demo 4: Recurring Weekly Meeting ---")
    rec = Recurrence(RecurrencePattern.WEEKLY, interval=1, occurrences=4)
    slot3 = TimeSlot(
        datetime(2026, 5, 4, 14, 0),
        datetime(2026, 5, 4, 14, 30)
    )
    recurring = scheduler.schedule_meeting(
        "Weekly Standup", alice, [bob], slot3,
        recurrence=rec
    )
    print(f"  Created {len(recurring)} occurrences:")
    for m in recurring:
        print(f"    {m.time_slot}")

    # ── Demo 5: Room strategies ──
    print("\n--- Demo 5: Room Selection Strategies ---")
    slot4 = TimeSlot(
        datetime(2026, 5, 4, 15, 0),
        datetime(2026, 5, 4, 15, 30)
    )

    # Smallest room strategy (already active)
    meetings_small = scheduler.schedule_meeting(
        "1:1 Sync (smallest)", alice, [dave], slot4
    )
    for m in meetings_small:
        print(f"  Smallest strategy → Room: {m.room.name} (cap={m.room.capacity})")

    # Cancel and retry with largest room strategy
    if meetings_small:
        scheduler.cancel_meeting(meetings_small[0].meeting_id)

    scheduler.set_room_strategy(LargestRoomStrategy())
    meetings_large = scheduler.schedule_meeting(
        "1:1 Sync (largest)", alice, [dave], slot4
    )
    for m in meetings_large:
        print(f"  Largest strategy → Room: {m.room.name} (cap={m.room.capacity})")

    # Cancel and retry with first available
    if meetings_large:
        scheduler.cancel_meeting(meetings_large[0].meeting_id)

    scheduler.set_room_strategy(FirstAvailableStrategy())
    meetings_first = scheduler.schedule_meeting(
        "1:1 Sync (first)", alice, [dave], slot4
    )
    for m in meetings_first:
        print(f"  First available → Room: {m.room.name} (cap={m.room.capacity})")

    # ── Demo 6: View calendar ──
    print("\n--- Demo 6: Alice's Calendar ---")
    alice_meetings = scheduler.get_calendar(alice, today)
    print(f"  Alice's meetings on {today}:")
    for m in alice_meetings:
        print(f"    {m}")

    # ── Demo 7: Cancel a meeting ──
    print("\n--- Demo 7: Cancel Meeting ---")
    if meetings:
        mid = meetings[0].meeting_id
        print(f"  Before cancel: {meetings[0]}")
        scheduler.cancel_meeting(mid)
        print(f"  Alice's meetings after cancel:")
        for m in scheduler.get_calendar(alice, today):
            print(f"    {m}")

    # ── Demo 8: Edge cases ──
    print("\n--- Demo 8: Edge Cases ---")

    # Meeting outside working hours
    print("  Attempting meeting at 7 AM (before work hours):")
    slot_early = TimeSlot(
        datetime(2026, 5, 4, 7, 0),
        datetime(2026, 5, 4, 7, 30)
    )
    early = scheduler.schedule_meeting("Early Bird", alice, [], slot_early)
    if early:
        print(f"    Scheduled (system doesn't enforce work hours in booking)")
        # Note: work hours are enforced in find_available_slots, not in booking

    # All rooms booked
    print("\n  Booking all rooms at 16:00:")
    slot_busy = TimeSlot(
        datetime(2026, 5, 4, 16, 0),
        datetime(2026, 5, 4, 16, 30)
    )
    # Book each room with different people
    scheduler.set_room_strategy(FirstAvailableStrategy())
    booked = []
    users_pool = [alice, bob, carol, dave]
    for i, room in enumerate(rooms):
        user = users_pool[i % len(users_pool)]
        m = scheduler.schedule_meeting(f"Fill room {room.name}", user, [], slot_busy)
        booked.extend(m)
    print(f"    Booked {len(booked)} rooms out of {len(rooms)}")
    print()
```

## 7. Interval Overlap Algorithm Detail

```
The core of conflict detection uses the sweep-line / interval merge approach:

Input: List of busy intervals from all participants
  Alice:  [10:00-11:00], [14:00-14:30]
  Bob:    [10:00-11:00], [14:00-14:30]
  Carol:  [10:00-11:00]

Step 1: Collect all intervals
  [10:00-11:00], [14:00-14:30], [10:00-11:00], [14:00-14:30], [10:00-11:00]

Step 2: Sort by start time
  [10:00-11:00], [10:00-11:00], [10:00-11:00], [14:00-14:30], [14:00-14:30]

Step 3: Merge overlapping
  merged[0] = [10:00-11:00]
  [10:00-11:00] overlaps → merged[0] = [10:00-11:00] (same)
  [10:00-11:00] overlaps → merged[0] = [10:00-11:00] (same)
  [14:00-14:30] no overlap → merged[1] = [14:00-14:30]
  [14:00-14:30] overlaps → merged[1] = [14:00-14:30] (same)

  Result: [10:00-11:00], [14:00-14:30]

Step 4: Find gaps within working hours [9:00-18:00]
  Gap 1: [9:00 - 10:00]   → free
  Gap 2: [11:00 - 14:00]  → free
  Gap 3: [14:30 - 18:00]  → free

  For 30-min slots:
    [9:00-9:30], [9:30-10:00],
    [11:00-11:30], [11:30-12:00], ..., [13:30-14:00],
    [14:30-15:00], [15:00-15:30], ..., [17:30-18:00]

Time complexity: O(N log N) where N = total busy intervals across all participants
Space complexity: O(N)
```

## 8. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Strategy pattern for room selection | Swap strategy at runtime; easy to add new ones | Slight indirection for simple selection |
| Sorted interval merge for conflict detection | O(N log N) efficient; handles arbitrary overlaps | Must re-sort when new meetings added |
| Recurrence generates all instances upfront | Simple; each instance is independent meeting | Memory for many occurrences; hard to modify series |
| Calendar per user (not shared) | Clear ownership; fast single-user queries | Cross-user queries need to iterate all calendars |
| Meeting stores participant list | Easy to check who's in a meeting | Redundant with calendar entries |
| UUID meeting IDs | No coordination needed for ID generation | Longer than sequential IDs |

## 9. Extensibility

- **Attendee RSVP** — add `RSVPStatus` enum (accepted, declined, tentative) per participant
- **Timezone support** — store all times in UTC; convert for display using user's timezone
- **Buffer time** — add 5-min buffer between meetings when finding free slots
- **Room amenities filter** — extend strategy to filter rooms by required amenities
- **Conflict resolution** — suggest alternative slots when conflicts detected
- **Calendar sharing** — add visibility levels (free/busy, full details, private)
- **Integration** — serialize meetings to iCal format for Google Calendar / Outlook sync
- **Notification** — Observer pattern: notify participants on schedule/cancel/modify
