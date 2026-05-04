# Low-Level Design: Library Management System

## 1. Requirements Clarification

**Functional Requirements:**
- Book catalog management: add books with ISBN, title, author, multiple copies
- Member management: student and teacher types with different borrowing limits
- Borrow/return workflow with automatic due date calculation (14 days default)
- Fine calculation: ₹1/day for students, ₹2/day for teachers (Strategy pattern)
- Search books by title, author, or ISBN
- Reservation/hold system: place hold when book unavailable
- Notification when reserved book is returned (Observer pattern)
- Track physical rack/shelf location of each book copy

**Non-Functional Requirements:**
- Thread-safe borrow/return operations
- O(1) ISBN lookup, efficient text search
- Extensible for new member types and fine policies

**Assumptions:**
- Each book copy has a unique barcode; ISBN identifies the title
- A member cannot borrow the same book twice simultaneously
- Reservations are FIFO; auto-cancelled after 3 days if not picked up
- Students can borrow up to 5 books, teachers up to 10

## 2. Use Cases

| Actor     | Use Case                                   |
|-----------|--------------------------------------------|
| Librarian | Add/remove books to catalog                |
| Librarian | Register/deactivate members                |
| Member    | Search for books                           |
| Member    | Borrow a book copy                         |
| Member    | Return a book copy                         |
| Member    | Place a hold on unavailable book           |
| System    | Calculate overdue fines                    |
| System    | Notify member when reserved book returned  |
| System    | Track rack/shelf location of copies        |

## 3. Class Diagram (ASCII)

```
+-------------------+       +-------------------+       +-------------------+
|  Library          |1----*>|  Book             |1----*>|  BookCopy         |
|-------------------|       |-------------------|       |-------------------|
| books{}           |       | isbn              |       | barcode           |
| members{}         |       | title             |       | book: Book        |
| active_loans{}    |       | author            |       | rack_location     |
| reservations{}    |       | copies[]          |       | status: CopyStatus|
|-------------------|       |-------------------|       +-------------------+
| add_book()        |       | available_copies()|
| register_member() |       | add_copy()        |       +-------------------+
| borrow()          |       +-------------------+       |  Loan             |
| return_book()     |                                   |-------------------|
| search()          |       +-------------------+       | loan_id           |
| place_hold()      |       |  Member (ABC)     |       | member            |
+-------------------+       |-------------------|       | book_copy         |
        |                   | member_id         |       | borrow_date       |
        |                   | name              |       | due_date          |
        |                   | member_type       |       | return_date       |
        |                   | active_loans[]    |       +-------------------+
        |                   |-------------------|
        |                   | can_borrow() bool |       +-------------------+
        |                   | borrow_limit()    |       |  Reservation      |
        |                   +-------------------+       |-------------------|
        |                          ^                    | member            |
        |                    +-----+------+             | book              |
        |                    |            |             | reserved_date     |
        |               Student      Teacher            | status            |
        |               limit=5      limit=10           +-------------------+
        |
        v
+-------------------+       +-------------------+
| FineStrategy(ABC) |       | NotificationObs   |
|-------------------|       |  (ABC)            |
| calculate(days)   |       |-------------------|
+-------------------+       | on_book_returned()|
        ^                   | on_hold_available()|
   +----+----+              +-------------------+
   |         |                      ^
Student   Teacher            ConsoleNotifier
Fine      Fine
₹1/day    ₹2/day
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `Book` manages metadata, `BookCopy` tracks physical state, `Loan` tracks borrowing, `Library` orchestrates |
| **OCP** | New member types (e.g., researcher) added with own `FineStrategy` without modifying existing code |
| **LSP** | `Student` and `Teacher` are fully substitutable for `Member` |
| **ISP** | `FineStrategy` has single method; `NotificationObserver` has focused callbacks |
| **DIP** | `Library` depends on abstract `Member` and `FineStrategy`, not concrete classes |

## 5. Design Patterns

- **Strategy Pattern** -- fine calculation varies by member type (`StudentFineStrategy`, `TeacherFineStrategy`)
- **Observer Pattern** -- notify members when a reserved book becomes available
- **Factory Method** -- `MemberFactory` creates correct member type with associated fine strategy

## 6. Implementation

```python
import uuid
from abc import ABC, abstractmethod
from datetime import datetime, timedelta
from enum import Enum
from typing import Optional


# ── Enums ──────────────────────────────────────────────

class MemberType(Enum):
    STUDENT = "student"
    TEACHER = "teacher"


class CopyStatus(Enum):
    AVAILABLE = "available"
    BORROWED = "borrowed"
    RESERVED = "reserved"
    LOST = "lost"


class ReservationStatus(Enum):
    ACTIVE = "active"
    FULFILLED = "fulfilled"
    CANCELLED = "cancelled"


# ── Fine Strategy ──────────────────────────────────────

class FineStrategy(ABC):
    @abstractmethod
    def calculate(self, overdue_days: int) -> float:
        pass


class StudentFineStrategy(FineStrategy):
    def calculate(self, overdue_days: int) -> float:
        return max(0, overdue_days) * 1.0  # ₹1/day


class TeacherFineStrategy(FineStrategy):
    def calculate(self, overdue_days: int) -> float:
        return max(0, overdue_days) * 2.0  # ₹2/day


# ── Notification Observer ──────────────────────────────

class NotificationObserver(ABC):
    @abstractmethod
    def on_book_returned(self, book_title: str, member_name: str):
        pass

    @abstractmethod
    def on_hold_available(self, book_title: str, member_name: str):
        pass


class ConsoleNotifier(NotificationObserver):
    def on_book_returned(self, book_title: str, member_name: str):
        print(f"  [NOTIFY] '{book_title}' returned by {member_name}")

    def on_hold_available(self, book_title: str, member_name: str):
        print(f"  [NOTIFY] '{book_title}' is now available for {member_name} (reservation)")


# ── Domain Models ──────────────────────────────────────

class BookCopy:
    def __init__(self, barcode: str, book: "Book", rack_location: str):
        self.barcode = barcode
        self.book = book
        self.rack_location = rack_location
        self.status = CopyStatus.AVAILABLE

    def __repr__(self):
        return f"Copy({self.barcode}, {self.status.value}, rack={self.rack_location})"


class Book:
    def __init__(self, isbn: str, title: str, author: str):
        self.isbn = isbn
        self.title = title
        self.author = author
        self.copies: list[BookCopy] = []

    def add_copy(self, rack_location: str) -> BookCopy:
        barcode = f"{self.isbn}-{len(self.copies) + 1:03d}"
        copy = BookCopy(barcode, self, rack_location)
        self.copies.append(copy)
        return copy

    def available_copies(self) -> list[BookCopy]:
        return [c for c in self.copies if c.status == CopyStatus.AVAILABLE]

    def total_available(self) -> int:
        return len(self.available_copies())

    def __repr__(self):
        return f"Book('{self.title}' by {self.author}, ISBN={self.isbn}, copies={len(self.copies)})"


class Member(ABC):
    def __init__(self, member_id: str, name: str, member_type: MemberType,
                 fine_strategy: FineStrategy):
        self.member_id = member_id
        self.name = name
        self.member_type = member_type
        self.fine_strategy = fine_strategy
        self.active_loans: list["Loan"] = []
        self.total_fines_paid: float = 0.0

    @abstractmethod
    def borrow_limit(self) -> int:
        pass

    def can_borrow(self) -> bool:
        return len(self.active_loans) < self.borrow_limit()

    def __repr__(self):
        return f"{self.member_type.value}({self.name}, loans={len(self.active_loans)})"


class Student(Member):
    def __init__(self, member_id: str, name: str):
        super().__init__(member_id, name, MemberType.STUDENT, StudentFineStrategy())

    def borrow_limit(self) -> int:
        return 5


class Teacher(Member):
    def __init__(self, member_id: str, name: str):
        super().__init__(member_id, name, MemberType.TEACHER, TeacherFineStrategy())

    def borrow_limit(self) -> int:
        return 10


class Loan:
    def __init__(self, member: Member, book_copy: BookCopy, loan_days: int = 14):
        self.loan_id = str(uuid.uuid4())[:8]
        self.member = member
        self.book_copy = book_copy
        self.borrow_date = datetime.now()
        self.due_date = self.borrow_date + timedelta(days=loan_days)
        self.return_date: Optional[datetime] = None

    def is_overdue(self, as_of: Optional[datetime] = None) -> bool:
        check_date = as_of or datetime.now()
        return check_date > self.due_date and self.return_date is None

    def overdue_days(self, as_of: Optional[datetime] = None) -> int:
        check_date = as_of or datetime.now()
        if self.return_date:
            check_date = self.return_date
        delta = (check_date - self.due_date).days
        return max(0, delta)

    def close(self, return_date: Optional[datetime] = None):
        self.return_date = return_date or datetime.now()

    def __repr__(self):
        status = "active" if not self.return_date else "returned"
        return f"Loan({self.loan_id}, {self.book_copy.barcode}, {status})"


class Reservation:
    def __init__(self, member: Member, book: Book):
        self.reservation_id = str(uuid.uuid4())[:8]
        self.member = member
        self.book = book
        self.reserved_date = datetime.now()
        self.status = ReservationStatus.ACTIVE

    def __repr__(self):
        return f"Reservation({self.member.name}, '{self.book.title}', {self.status.value})"


# ── Member Factory ─────────────────────────────────────

class MemberFactory:
    _counter = 0

    @classmethod
    def create(cls, name: str, member_type: MemberType) -> Member:
        cls._counter += 1
        mid = f"M{cls._counter:04d}"
        if member_type == MemberType.STUDENT:
            return Student(mid, name)
        elif member_type == MemberType.TEACHER:
            return Teacher(mid, name)
        raise ValueError(f"Unknown member type: {member_type}")


# ── Library System ─────────────────────────────────────

class Library:
    def __init__(self, name: str):
        self.name = name
        self.books: dict[str, Book] = {}           # isbn -> Book
        self.members: dict[str, Member] = {}        # member_id -> Member
        self.active_loans: dict[str, Loan] = {}     # barcode -> Loan
        self.reservations: dict[str, list[Reservation]] = {}  # isbn -> [Reservation]
        self._observers: list[NotificationObserver] = []

    def add_observer(self, observer: NotificationObserver):
        self._observers.append(observer)

    # ── Book Management ─────────────────────────────

    def add_book(self, isbn: str, title: str, author: str,
                 num_copies: int = 1, rack: str = "A-1") -> Book:
        if isbn not in self.books:
            self.books[isbn] = Book(isbn, title, author)
        book = self.books[isbn]
        for i in range(num_copies):
            book.add_copy(rack)
        print(f"  Added {num_copies} copy(ies) of '{title}' [ISBN: {isbn}] at rack {rack}")
        return book

    # ── Member Management ───────────────────────────

    def register_member(self, name: str, member_type: MemberType) -> Member:
        member = MemberFactory.create(name, member_type)
        self.members[member.member_id] = member
        print(f"  Registered {member}")
        return member

    # ── Search ──────────────────────────────────────

    def search_by_title(self, query: str) -> list[Book]:
        query_lower = query.lower()
        return [b for b in self.books.values() if query_lower in b.title.lower()]

    def search_by_author(self, query: str) -> list[Book]:
        query_lower = query.lower()
        return [b for b in self.books.values() if query_lower in b.author.lower()]

    def search_by_isbn(self, isbn: str) -> Optional[Book]:
        return self.books.get(isbn)

    # ── Borrow ──────────────────────────────────────

    def borrow(self, member_id: str, isbn: str) -> Optional[Loan]:
        member = self.members.get(member_id)
        if not member:
            print(f"  ERROR: Member {member_id} not found")
            return None

        book = self.books.get(isbn)
        if not book:
            print(f"  ERROR: Book ISBN {isbn} not found")
            return None

        if not member.can_borrow():
            print(f"  ERROR: {member.name} reached borrow limit ({member.borrow_limit()})")
            return None

        # Check if member already has this book
        for loan in member.active_loans:
            if loan.book_copy.book.isbn == isbn:
                print(f"  ERROR: {member.name} already has a copy of '{book.title}'")
                return None

        available = book.available_copies()
        if not available:
            print(f"  '{book.title}' unavailable. Use place_hold() to reserve.")
            return None

        copy = available[0]
        copy.status = CopyStatus.BORROWED
        loan = Loan(member, copy)
        member.active_loans.append(loan)
        self.active_loans[copy.barcode] = loan

        print(f"  {member.name} borrowed '{book.title}' "
              f"[{copy.barcode}] due: {loan.due_date.strftime('%Y-%m-%d')}")
        return loan

    # ── Return ──────────────────────────────────────

    def return_book(self, barcode: str,
                    return_date: Optional[datetime] = None) -> Optional[float]:
        loan = self.active_loans.pop(barcode, None)
        if not loan:
            print(f"  ERROR: No active loan for barcode {barcode}")
            return None

        loan.close(return_date)
        loan.book_copy.status = CopyStatus.AVAILABLE
        loan.member.active_loans.remove(loan)

        # Calculate fine
        overdue = loan.overdue_days()
        fine = loan.member.fine_strategy.calculate(overdue)
        if fine > 0:
            loan.member.total_fines_paid += fine

        book = loan.book_copy.book
        member = loan.member

        print(f"  {member.name} returned '{book.title}' [{barcode}]"
              f"{f' | Fine: ₹{fine:.0f} ({overdue} days overdue)' if fine else ''}")

        # Notify observers
        for obs in self._observers:
            obs.on_book_returned(book.title, member.name)

        # Check reservations
        self._fulfill_reservation(book)

        return fine

    # ── Reservation ─────────────────────────────────

    def place_hold(self, member_id: str, isbn: str) -> Optional[Reservation]:
        member = self.members.get(member_id)
        book = self.books.get(isbn)
        if not member or not book:
            print(f"  ERROR: Invalid member or book")
            return None

        if book.total_available() > 0:
            print(f"  '{book.title}' is available — borrow directly instead.")
            return None

        reservation = Reservation(member, book)
        self.reservations.setdefault(isbn, []).append(reservation)
        print(f"  {member.name} placed hold on '{book.title}'")
        return reservation

    def _fulfill_reservation(self, book: Book):
        """Check if any reservation can be fulfilled after a return."""
        isbn = book.isbn
        if isbn not in self.reservations:
            return
        pending = [r for r in self.reservations[isbn]
                   if r.status == ReservationStatus.ACTIVE]
        if not pending or book.total_available() == 0:
            return

        reservation = pending[0]
        reservation.status = ReservationStatus.FULFILLED
        for obs in self._observers:
            obs.on_hold_available(book.title, reservation.member.name)

    # ── Display ─────────────────────────────────────

    def display_catalog(self):
        print(f"\n{'=' * 70}")
        print(f"  {self.name} — Catalog")
        print(f"{'=' * 70}")
        print(f"  {'ISBN':<15} {'Title':<25} {'Author':<20} {'Avail':>5}")
        print(f"  {'-'*15} {'-'*25} {'-'*20} {'-'*5}")
        for book in self.books.values():
            print(f"  {book.isbn:<15} {book.title:<25} {book.author:<20} "
                  f"{book.total_available():>3}/{len(book.copies)}")
        print()

    def display_members(self):
        print(f"\n  Members:")
        for m in self.members.values():
            print(f"    {m.member_id}: {m.name} ({m.member_type.value}) "
                  f"loans={len(m.active_loans)}/{m.borrow_limit()} "
                  f"fines=₹{m.total_fines_paid:.0f}")
        print()


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    lib = Library("Central Library")
    lib.add_observer(ConsoleNotifier())

    # Add books
    print("\n--- Adding Books ---")
    lib.add_book("978-0-13-468599-1", "Clean Code", "Robert Martin", 2, "A-1")
    lib.add_book("978-0-201-63361-0", "Design Patterns", "GoF", 1, "A-2")
    lib.add_book("978-0-13-235088-4", "Clean Architecture", "Robert Martin", 1, "A-1")
    lib.add_book("978-0-596-51774-8", "JavaScript Good Parts", "Crockford", 2, "B-1")

    # Register members
    print("\n--- Registering Members ---")
    alice = lib.register_member("Alice", MemberType.STUDENT)
    bob = lib.register_member("Bob", MemberType.TEACHER)
    charlie = lib.register_member("Charlie", MemberType.STUDENT)

    lib.display_catalog()

    # Search
    print("--- Search by author 'Martin' ---")
    results = lib.search_by_author("Martin")
    for r in results:
        print(f"  Found: {r}")

    # Borrow
    print("\n--- Borrowing ---")
    lib.borrow(alice.member_id, "978-0-13-468599-1")   # Clean Code
    lib.borrow(bob.member_id, "978-0-13-468599-1")     # Clean Code copy 2
    lib.borrow(charlie.member_id, "978-0-201-63361-0")  # Design Patterns

    lib.display_catalog()

    # Try to borrow unavailable book
    print("--- Attempt borrow of unavailable book ---")
    lib.borrow(alice.member_id, "978-0-201-63361-0")  # no copies

    # Place hold
    print("\n--- Place hold ---")
    lib.place_hold(alice.member_id, "978-0-201-63361-0")

    # Return with fine simulation
    print("\n--- Returns ---")
    # Simulate overdue: Charlie returns Design Patterns 5 days late
    overdue_date = datetime.now() + timedelta(days=5)
    lib.return_book("978-0-201-63361-0-001", return_date=overdue_date)

    # Normal return
    lib.return_book("978-0-13-468599-1-001")

    lib.display_catalog()
    lib.display_members()

    # Duplicate borrow check
    print("--- Edge case: borrow same book twice ---")
    lib.borrow(bob.member_id, "978-0-13-468599-1")
    lib.borrow(bob.member_id, "978-0-13-468599-1")  # should fail
```

## 7. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| ISBN as book key | Industry standard, unique | Assumes all books have ISBN |
| Barcode per copy | Tracks individual physical copies | More IDs to manage |
| Strategy for fines | Easy to add new member types | Extra class per type |
| FIFO reservations | Fair ordering | No priority system |
| In-memory storage | Fast, simple | Lost on restart; no persistence |
| Observer for returns | Decoupled notification | May miss if observer not registered |

## 8. Extensibility

- **New member types** -- add subclass (e.g., `Researcher` with limit=20) + fine strategy
- **Email/SMS notifications** -- implement `NotificationObserver` with email/SMS API
- **Persistence** -- add repository layer (database) behind `Library` methods
- **Renewal system** -- extend `Loan` with `renew()` method and max renewal count
- **Multi-branch** -- add `Branch` class; `Library` becomes a branch manager
- **Barcode scanning** -- integrate with scanner input for borrow/return flows
- **Analytics** -- track most borrowed books, peak hours, overdue trends
