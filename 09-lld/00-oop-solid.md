# OOP Principles, SOLID, and Design Fundamentals

> A comprehensive reference for Low-Level Design interviews.
> All code examples in Python. Every concept includes diagrams and code.

---

## 1. Object-Oriented Programming Fundamentals

---

### 1.1 Encapsulation

**Concept:** Bundle data (attributes) and methods (behavior) into a single unit (class),
and restrict direct access to internal state. The outside world interacts only through
a well-defined public interface.

```
┌─────────────────────────────────────────┐
│           BankAccount (Class)           │
│─────────────────────────────────────────│
│  PUBLIC INTERFACE        PRIVATE STATE  │
│  ┌───────────────┐   ┌───────────────┐ │
│  │ deposit()     │   │ __balance     │ │
│  │ withdraw()    │   │ __pin         │ │
│  │ get_balance() │   │ __tx_history  │ │
│  └───────┬───────┘   └───────▲───────┘ │
│          │   controlled      │         │
│          └───────────────────┘         │
│         access only via methods        │
└─────────────────────────────────────────┘

Outside code CANNOT do:  account.__balance = 999999
Outside code CAN do:     account.deposit(500)
```

**Python Access Modifiers:**

| Convention   | Meaning     | Enforcement            |
|-------------|-------------|------------------------|
| `name`      | Public      | Accessible everywhere  |
| `_name`     | Protected   | Convention only — "internal use" |
| `__name`    | Private     | Name-mangled to `_ClassName__name` |

#### Example 1: BankAccount

```python
class BankAccount:
    """Encapsulates balance and transaction logic."""

    def __init__(self, owner: str, initial_balance: float = 0.0):
        self.owner = owner                  # public — anyone can read the name
        self._account_type = "savings"      # protected — internal convention
        self.__balance = initial_balance     # private — name-mangled
        self.__tx_history: list[str] = []   # private

    # --- Public interface ---

    @property
    def balance(self) -> float:
        """Read-only access to balance via @property."""
        return self.__balance

    def deposit(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Deposit amount must be positive")
        self.__balance += amount
        self.__record(f"Deposited {amount}")

    def withdraw(self, amount: float) -> None:
        if amount <= 0:
            raise ValueError("Withdrawal amount must be positive")
        if amount > self.__balance:
            raise ValueError("Insufficient funds")
        self.__balance -= amount
        self.__record(f"Withdrew {amount}")

    def get_statement(self) -> list[str]:
        return list(self.__tx_history)       # return a copy, not the original

    # --- Private helper ---

    def __record(self, entry: str) -> None:
        """Private method — only called internally."""
        from datetime import datetime
        self.__tx_history.append(f"[{datetime.now():%Y-%m-%d %H:%M}] {entry}")


# Usage
acc = BankAccount("Alice", 1000)
acc.deposit(500)
acc.withdraw(200)
print(acc.balance)            # 1300.0 — via @property
print(acc.get_statement())    # list of formatted strings
# acc.__balance               # AttributeError!
# acc._BankAccount__balance   # 1300.0 — name mangling, but DON'T do this
```

#### Example 2: User with Validation

```python
class User:
    """Encapsulates user data with validation on write."""

    def __init__(self, username: str, email: str, age: int):
        self.__username = username
        self.email = email    # goes through @email.setter
        self.age = age        # goes through @age.setter

    @property
    def username(self) -> str:
        return self.__username

    @property
    def email(self) -> str:
        return self.__email

    @email.setter
    def email(self, value: str) -> None:
        if "@" not in value or "." not in value.split("@")[-1]:
            raise ValueError(f"Invalid email: {value}")
        self.__email = value

    @property
    def age(self) -> int:
        return self.__age

    @age.setter
    def age(self, value: int) -> None:
        if not (0 < value < 150):
            raise ValueError(f"Invalid age: {value}")
        self.__age = value

    def __repr__(self) -> str:
        return f"User({self.__username!r}, {self.__email!r}, age={self.__age})"


user = User("alice", "alice@example.com", 28)
# user.email = "bad"       # ValueError: Invalid email: bad
# user.age = -5             # ValueError: Invalid age: -5
user.email = "new@mail.com" # works — validated
```

**Key takeaway:** Encapsulation is not just about hiding data. It's about
controlling access so that invariants (e.g., "balance >= 0") can never be violated.

---

### 1.2 Abstraction

**Concept:** Expose only the essential interface, hide implementation complexity.
Users of a class don't need to know HOW it works — only WHAT it does.

```
       Caller's view                  Actual implementation
  ┌───────────────────┐          ┌──────────────────────────┐
  │   shape.area()    │          │  π * r²  (Circle)        │
  │   shape.perimeter │   ───►   │  w * h   (Rectangle)     │
  │                   │          │  ½*b*h   (Triangle)       │
  └───────────────────┘          └──────────────────────────┘
  Same interface                 Different implementations
```

#### Abstract Classes with ABC

```python
from abc import ABC, abstractmethod
import math


class Shape(ABC):
    """Abstract base — cannot be instantiated directly."""

    @abstractmethod
    def area(self) -> float:
        """Every shape MUST implement area()."""
        ...

    @abstractmethod
    def perimeter(self) -> float:
        """Every shape MUST implement perimeter()."""
        ...

    def describe(self) -> str:
        """Concrete method — shared by all shapes."""
        return f"{self.__class__.__name__}: area={self.area():.2f}, perimeter={self.perimeter():.2f}"


class Circle(Shape):
    def __init__(self, radius: float):
        self.radius = radius

    def area(self) -> float:
        return math.pi * self.radius ** 2

    def perimeter(self) -> float:
        return 2 * math.pi * self.radius


class Rectangle(Shape):
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height

    def area(self) -> float:
        return self.width * self.height

    def perimeter(self) -> float:
        return 2 * (self.width + self.height)


# shape = Shape()           # TypeError: Can't instantiate abstract class
shapes: list[Shape] = [Circle(5), Rectangle(4, 6)]
for s in shapes:
    print(s.describe())
# Circle: area=78.54, perimeter=31.42
# Rectangle: area=24.00, perimeter=20.00
```

#### Real-World: Database Driver Abstraction

```python
from abc import ABC, abstractmethod
from typing import Any


class DatabaseDriver(ABC):
    """Abstraction — callers don't care if it's MySQL, Postgres, or Mongo."""

    @abstractmethod
    def connect(self, connection_string: str) -> None: ...

    @abstractmethod
    def execute(self, query: str, params: dict | None = None) -> list[dict]: ...

    @abstractmethod
    def close(self) -> None: ...


class PostgresDriver(DatabaseDriver):
    def connect(self, connection_string: str) -> None:
        # psycopg2 specific logic
        print(f"Postgres: connecting to {connection_string}")

    def execute(self, query: str, params: dict | None = None) -> list[dict]:
        print(f"Postgres: executing {query}")
        return []

    def close(self) -> None:
        print("Postgres: connection closed")


class MongoDriver(DatabaseDriver):
    def connect(self, connection_string: str) -> None:
        print(f"Mongo: connecting to {connection_string}")

    def execute(self, query: str, params: dict | None = None) -> list[dict]:
        print(f"Mongo: executing {query}")
        return []

    def close(self) -> None:
        print("Mongo: connection closed")


def run_report(db: DatabaseDriver) -> None:
    """This function works with ANY database. It depends on the abstraction."""
    db.connect("localhost:5432/mydb")
    results = db.execute("SELECT * FROM users")
    db.close()


run_report(PostgresDriver())   # works
run_report(MongoDriver())      # also works — same interface
```

**Abstract vs Concrete — when to use:**

| Use Abstract Class When...              | Use Concrete Class When...         |
|-----------------------------------------|------------------------------------|
| Multiple implementations expected       | Only one implementation exists     |
| You want to enforce a contract          | Behavior is fully defined          |
| Template method pattern applies         | No need for subclassing            |

---

### 1.3 Inheritance

**Concept:** A class (child/subclass) derives attributes and behavior from another class
(parent/superclass), establishing an "is-a" relationship.

#### Single Inheritance

```python
class Animal:
    def __init__(self, name: str):
        self.name = name

    def speak(self) -> str:
        return f"{self.name} makes a sound"


class Dog(Animal):
    def speak(self) -> str:
        return f"{self.name} barks"


class Cat(Animal):
    def speak(self) -> str:
        return f"{self.name} meows"


dog = Dog("Rex")
print(dog.speak())          # Rex barks
print(isinstance(dog, Animal))  # True
```

#### Multilevel Inheritance

```python
class LivingThing:
    def breathe(self) -> str:
        return "breathing..."

class Animal(LivingThing):
    def move(self) -> str:
        return "moving..."

class Dog(Animal):
    def bark(self) -> str:
        return "woof!"

# Dog -> Animal -> LivingThing
d = Dog()
d.breathe()  # inherited from LivingThing (2 levels up)
d.move()     # inherited from Animal
d.bark()     # own method
```

#### Multiple Inheritance and the Diamond Problem

```
        ┌───────────┐
        │     A     │
        │  greet()  │
        └─────┬─────┘
         ╱         ╲
   ┌─────┴─────┐ ┌──┴──────┐
   │     B     │ │    C     │
   │  greet()  │ │  greet() │
   └─────┬─────┘ └──┬──────┘
         ╲         ╱
        ┌──┴───┴───┐
        │     D     │
        │  greet()? │  ← Which greet() does D get?
        └───────────┘

   Answer: Python uses C3 Linearization (MRO)
   D.mro() → [D, B, C, A, object]
   So D.greet() calls B.greet() first.
```

```python
class A:
    def greet(self) -> str:
        return "Hello from A"

class B(A):
    def greet(self) -> str:
        return "Hello from B"

class C(A):
    def greet(self) -> str:
        return "Hello from C"

class D(B, C):
    pass


d = D()
print(d.greet())          # "Hello from B" — B comes first in MRO

# Inspect the MRO
print(D.__mro__)
# (<class 'D'>, <class 'B'>, <class 'C'>, <class 'A'>, <class 'object'>)
```

#### Cooperative Multiple Inheritance with super()

```python
class A:
    def __init__(self):
        print("A.__init__")
        super().__init__()

class B(A):
    def __init__(self):
        print("B.__init__")
        super().__init__()

class C(A):
    def __init__(self):
        print("C.__init__")
        super().__init__()

class D(B, C):
    def __init__(self):
        print("D.__init__")
        super().__init__()

D()
# Output (follows MRO: D → B → C → A → object):
# D.__init__
# B.__init__
# C.__init__
# A.__init__
```

#### When Inheritance Goes Wrong

```python
# BAD: Deep inheritance hierarchies become unmaintainable
#
# Vehicle → MotorVehicle → Car → ElectricCar → TeslaModelS → TeslaModelSPlaid
#                                                               ↑
#                                              6 levels deep — nightmare to debug
#
# BAD: Inheriting for code reuse instead of "is-a"
#
# class Stack(list):     # Stack is NOT a list!
#     ...                # Users can call .insert(), .sort() — breaks stack semantics
#
# GOOD: Composition instead
# class Stack:
#     def __init__(self):
#         self._items: list = []
#     def push(self, item): ...
#     def pop(self): ...
```

**Rule of thumb:** If you can't say "X IS-A Y" naturally, don't use inheritance.
"Stack is-a List" → no. "Dog is-a Animal" → yes.

---

### 1.4 Polymorphism

**Concept:** Objects of different types respond to the same interface.
"Many forms" — same method name, different behavior depending on the object.

#### Method Overriding

```python
class PaymentProcessor(ABC):
    @abstractmethod
    def pay(self, amount: float) -> str: ...

    @abstractmethod
    def refund(self, transaction_id: str) -> str: ...


class CreditCard(PaymentProcessor):
    def __init__(self, card_number: str):
        self.card_number = card_number

    def pay(self, amount: float) -> str:
        return f"Charged ₹{amount} to card ending {self.card_number[-4:]}"

    def refund(self, transaction_id: str) -> str:
        return f"Refund {transaction_id} → card {self.card_number[-4:]}"


class UPI(PaymentProcessor):
    def __init__(self, upi_id: str):
        self.upi_id = upi_id

    def pay(self, amount: float) -> str:
        return f"₹{amount} sent via UPI {self.upi_id}"

    def refund(self, transaction_id: str) -> str:
        return f"Refund {transaction_id} → UPI {self.upi_id}"


class Wallet(PaymentProcessor):
    def __init__(self, wallet_name: str, balance: float = 0):
        self.wallet_name = wallet_name
        self.balance = balance

    def pay(self, amount: float) -> str:
        if amount > self.balance:
            return f"Insufficient {self.wallet_name} balance"
        self.balance -= amount
        return f"₹{amount} paid from {self.wallet_name} wallet"

    def refund(self, transaction_id: str) -> str:
        return f"Refund {transaction_id} → {self.wallet_name} wallet"


# Polymorphism in action — process_payment doesn't know or care about the type
def process_payment(processor: PaymentProcessor, amount: float) -> None:
    print(processor.pay(amount))

processors: list[PaymentProcessor] = [
    CreditCard("4111111111111234"),
    UPI("alice@okaxis"),
    Wallet("Paytm", balance=5000),
]

for p in processors:
    process_payment(p, 500)
# Charged ₹500 to card ending 1234
# ₹500 sent via UPI alice@okaxis
# ₹500 paid from Paytm wallet
```

#### Duck Typing

```python
# Python doesn't need formal interfaces — if it walks like a duck and
# quacks like a duck, it IS a duck.

class Duck:
    def quack(self): return "Quack!"

class Person:
    def quack(self): return "I'm quacking like a duck!"

class RubberDuck:
    def quack(self): return "Squeak!"

def make_it_quack(thing):     # no type constraint — just call .quack()
    print(thing.quack())

make_it_quack(Duck())         # Quack!
make_it_quack(Person())       # I'm quacking like a duck!
make_it_quack(RubberDuck())   # Squeak!
```

#### Operator Overloading

```python
class Vector:
    def __init__(self, x: float, y: float):
        self.x = x
        self.y = y

    def __add__(self, other: "Vector") -> "Vector":
        return Vector(self.x + other.x, self.y + other.y)

    def __eq__(self, other: object) -> bool:
        if not isinstance(other, Vector):
            return NotImplemented
        return self.x == other.x and self.y == other.y

    def __abs__(self) -> float:
        return (self.x ** 2 + self.y ** 2) ** 0.5

    def __repr__(self) -> str:
        return f"Vector({self.x}, {self.y})"

    def __mul__(self, scalar: float) -> "Vector":
        return Vector(self.x * scalar, self.y * scalar)


v1 = Vector(3, 4)
v2 = Vector(1, 2)
print(v1 + v2)      # Vector(4, 6)
print(abs(v1))       # 5.0
print(v1 * 3)        # Vector(9, 12)
print(v1 == Vector(3, 4))  # True
```

---

### 1.5 Composition vs Inheritance

```
  INHERITANCE ("is-a")              COMPOSITION ("has-a")

  ┌──────────┐                     ┌──────────┐
  │ Vehicle  │                     │   Car     │
  └────▲─────┘                     │──────────│
       │ is-a                      │ engine ──┼──► Engine
  ┌────┴─────┐                     │ wheels ──┼──► list[Wheel]
  │   Car    │                     │ gps    ──┼──► GPS
  └──────────┘                     └──────────┘

  Tight coupling.                  Loose coupling.
  Car gets ALL of Vehicle's        Car picks exactly what it needs.
  methods — even ones it           Can swap Engine at runtime.
  doesn't want.
```

#### Why "Favor Composition Over Inheritance"

```python
# --- INHERITANCE APPROACH (fragile) ---

class Vehicle:
    def start_engine(self): print("Engine started")
    def stop_engine(self): print("Engine stopped")
    def play_music(self): print("Playing music")

class ElectricCar(Vehicle):
    def start_engine(self):
        # Electric cars don't have "engines" in the traditional sense
        # Forced to override or leave misleading interface
        print("Motor activated")  # naming mismatch from parent


# --- COMPOSITION APPROACH (flexible) ---

class Engine:
    def start(self): print("Engine started")
    def stop(self): print("Engine stopped")

class ElectricMotor:
    def start(self): print("Electric motor activated")
    def stop(self): print("Electric motor deactivated")

class AudioSystem:
    def play(self): print("Playing music")

class Car:
    def __init__(self, motor, audio: AudioSystem):
        self.motor = motor              # inject dependency
        self.audio = audio

    def start(self):
        self.motor.start()

    def play_music(self):
        self.audio.play()


# Can swap motor type at construction time — no inheritance needed
petrol_car = Car(Engine(), AudioSystem())
electric_car = Car(ElectricMotor(), AudioSystem())

petrol_car.start()    # Engine started
electric_car.start()  # Electric motor activated
```

#### Decision Framework

```
Ask yourself these questions in order:

1. Is it truly an "is-a" relationship?
   NO  → Use composition.
   YES ↓

2. Will the subclass use MOST of the parent's interface?
   NO  → Use composition (you'd violate Interface Segregation).
   YES ↓

3. Is the hierarchy ≤ 2-3 levels deep?
   NO  → Flatten with composition.
   YES ↓

4. Will you need to swap behavior at runtime?
   YES → Use composition (strategy pattern).
   NO  → Inheritance is probably fine.
```

---

## 2. SOLID Principles — Deep Dive

---

### 2.1 S — Single Responsibility Principle (SRP)

> **"A class should have one, and only one, reason to change."**
> — Robert C. Martin

#### BAD: Violating SRP

```python
# This class has THREE reasons to change:
# 1. User data format changes
# 2. Email provider changes
# 3. Database schema changes

class UserService:
    def create_user(self, name: str, email: str) -> dict:
        # Reason 1: user validation logic
        if "@" not in email:
            raise ValueError("Invalid email")
        user = {"name": name, "email": email}

        # Reason 2: database persistence
        import sqlite3
        conn = sqlite3.connect("app.db")
        conn.execute("INSERT INTO users VALUES (?, ?)", (name, email))
        conn.commit()
        conn.close()

        # Reason 3: sending emails
        import smtplib
        server = smtplib.SMTP("smtp.gmail.com", 587)
        server.sendmail("admin@app.com", email, "Welcome!")
        server.quit()

        return user
```

```
  BEFORE (SRP violation)             AFTER (SRP applied)
  ┌──────────────────┐          ┌──────────────┐
  │   UserService    │          │  UserService  │ ← orchestrates only
  │──────────────────│          └──┬─────┬──┬───┘
  │ validate_user()  │             │     │  │
  │ save_to_db()     │    →    ┌───▼──┐ ┌▼──▼────┐ ┌──────────┐
  │ send_email()     │         │Validator│ │UserRepo│ │EmailSvc  │
  │ create_user()    │         └────────┘ └────────┘ └──────────┘
  └──────────────────┘         1 reason   1 reason    1 reason
  3 reasons to change          to change  to change   to change
```

#### GOOD: Following SRP

```python
class UserValidator:
    """Reason to change: validation rules change."""

    @staticmethod
    def validate(name: str, email: str) -> None:
        if not name.strip():
            raise ValueError("Name cannot be empty")
        if "@" not in email or "." not in email.split("@")[-1]:
            raise ValueError(f"Invalid email: {email}")


class UserRepository:
    """Reason to change: database/schema changes."""

    def __init__(self, db_path: str = "app.db"):
        self.db_path = db_path

    def save(self, user: dict) -> None:
        # Database logic isolated here
        print(f"Saved {user} to {self.db_path}")


class EmailService:
    """Reason to change: email provider/template changes."""

    def send_welcome(self, email: str) -> None:
        print(f"Welcome email sent to {email}")


class UserService:
    """Orchestrates user creation. Changes only if the workflow changes."""

    def __init__(self):
        self.validator = UserValidator()
        self.repo = UserRepository()
        self.email_svc = EmailService()

    def create_user(self, name: str, email: str) -> dict:
        self.validator.validate(name, email)
        user = {"name": name, "email": email}
        self.repo.save(user)
        self.email_svc.send_welcome(email)
        return user
```

**Real-world problem from violation:** Your email provider changes from SendGrid
to AWS SES. With the monolith `UserService`, you risk breaking user creation
and database logic while editing email code.

**Interview question:** *"You have a Report class that generates data, formats it
as PDF, and emails it. How would you refactor it using SRP?"*

---

### 2.2 O — Open/Closed Principle (OCP)

> **"Software entities should be open for extension, but closed for modification."**

#### BAD: Violating OCP

```python
# Every time a new discount type is added, you MODIFY this function.
# This risks breaking existing discount logic.

class DiscountCalculator:
    def calculate(self, customer_type: str, amount: float) -> float:
        if customer_type == "regular":
            return amount * 0.05
        elif customer_type == "premium":
            return amount * 0.10
        elif customer_type == "vip":
            return amount * 0.20
        # NEW TYPE? Must modify this class ← violates OCP
        elif customer_type == "employee":
            return amount * 0.30
        else:
            return 0.0
```

#### GOOD: Following OCP

```python
from abc import ABC, abstractmethod


class DiscountStrategy(ABC):
    @abstractmethod
    def calculate(self, amount: float) -> float: ...


class RegularDiscount(DiscountStrategy):
    def calculate(self, amount: float) -> float:
        return amount * 0.05


class PremiumDiscount(DiscountStrategy):
    def calculate(self, amount: float) -> float:
        return amount * 0.10


class VIPDiscount(DiscountStrategy):
    def calculate(self, amount: float) -> float:
        return amount * 0.20


# Adding a new discount? Just create a new class — NO modification needed.
class EmployeeDiscount(DiscountStrategy):
    def calculate(self, amount: float) -> float:
        return amount * 0.30


class DiscountCalculator:
    """Closed for modification — never needs to change."""

    def __init__(self, strategy: DiscountStrategy):
        self.strategy = strategy

    def apply(self, amount: float) -> float:
        return self.strategy.calculate(amount)


calc = DiscountCalculator(VIPDiscount())
print(calc.apply(1000))  # 200.0
```

```
  BEFORE                              AFTER
  ┌──────────────────┐           ┌─────────────────┐
  │ DiscountCalc     │           │ DiscountCalc     │ closed
  │──────────────────│           │ strategy ────────┼──► DiscountStrategy
  │ if regular...    │           └─────────────────┘        (ABC)
  │ elif premium...  │                                    ╱   |   ╲
  │ elif vip...      │    →                          Regular Premium VIP
  │ elif employee... │                                         +
  │ elif ???...      │                               EmployeeDiscount ← extend
  └──────────────────┘                               (no existing code touched)
```

**Interview question:** *"Your notification system sends SMS. Now you need to add
Email and Push. How do you apply OCP?"*

---

### 2.3 L — Liskov Substitution Principle (LSP)

> **"If S is a subtype of T, then objects of type T can be replaced with objects of
> type S without altering the correctness of the program."**

#### The Classic Rectangle/Square Problem

```python
# BAD: Square violates LSP when substituted for Rectangle

class Rectangle:
    def __init__(self, width: float, height: float):
        self._width = width
        self._height = height

    @property
    def width(self) -> float:
        return self._width

    @width.setter
    def width(self, value: float) -> None:
        self._width = value

    @property
    def height(self) -> float:
        return self._height

    @height.setter
    def height(self, value: float) -> None:
        self._height = value

    def area(self) -> float:
        return self._width * self._height


class Square(Rectangle):
    """Mathematically a square IS a rectangle, but in OOP this breaks LSP."""

    def __init__(self, side: float):
        super().__init__(side, side)

    @Rectangle.width.setter
    def width(self, value: float) -> None:
        self._width = value
        self._height = value    # FORCED coupling — width change alters height

    @Rectangle.height.setter
    def height(self, value: float) -> None:
        self._width = value
        self._height = value


def assert_area(rect: Rectangle) -> None:
    """This function expects standard Rectangle behavior."""
    rect.width = 5
    rect.height = 4
    assert rect.area() == 20, f"Expected 20, got {rect.area()}"

assert_area(Rectangle(0, 0))   # passes
assert_area(Square(0))         # FAILS! area() returns 16 (4*4), not 20
```

**The problem:** Code that works correctly with `Rectangle` breaks when a `Square`
is substituted — violating LSP.

```
  Expectation with Rectangle:     What happens with Square:
  ┌─────────────┐                 ┌────────────┐
  │  width = 5  │                 │  width = 5 │
  │  height = 4 │                 │  height = 4│ ← also sets width to 4!
  │  area = 20  │                 │  area = 16 │ ← WRONG
  └─────────────┘                 └────────────┘
```

#### GOOD: Fix with Separate Abstractions

```python
from abc import ABC, abstractmethod


class Shape(ABC):
    @abstractmethod
    def area(self) -> float: ...


class Rectangle(Shape):
    def __init__(self, width: float, height: float):
        self.width = width
        self.height = height

    def area(self) -> float:
        return self.width * self.height


class Square(Shape):
    def __init__(self, side: float):
        self.side = side

    def area(self) -> float:
        return self.side ** 2

# Now Square doesn't pretend to be a Rectangle. No LSP violation.
```

**How to detect LSP violations:**
1. Subclass overrides a method to throw `NotImplementedError` → violation
2. Subclass adds preconditions (stricter input checks) → violation
3. Subclass weakens postconditions (returns less than promised) → violation
4. Subclass changes side effects in unexpected ways → violation

**Interview question:** *"A Bird base class has fly(). Penguin extends Bird.
What's wrong and how do you fix it?"*

---

### 2.4 I — Interface Segregation Principle (ISP)

> **"Clients should not be forced to depend on interfaces they don't use."**

#### BAD: Fat Interface

```python
from abc import ABC, abstractmethod


class Worker(ABC):
    @abstractmethod
    def work(self) -> None: ...

    @abstractmethod
    def eat(self) -> None: ...

    @abstractmethod
    def sleep(self) -> None: ...


class HumanWorker(Worker):
    def work(self): print("Human working")
    def eat(self): print("Human eating")
    def sleep(self): print("Human sleeping")


class RobotWorker(Worker):
    def work(self): print("Robot working")
    def eat(self): raise NotImplementedError("Robots don't eat!")    # ← FORCED
    def sleep(self): raise NotImplementedError("Robots don't sleep!")  # ← FORCED
```

```
  FAT INTERFACE                   SEGREGATED INTERFACES
  ┌──────────────┐               ┌──────────┐ ┌──────────┐ ┌──────────┐
  │   Worker     │               │ Workable │ │ Feedable │ │ Sleepable│
  │──────────────│               │──────────│ │──────────│ │──────────│
  │ work()       │      →        │ work()   │ │ eat()    │ │ sleep()  │
  │ eat()        │               └─────▲────┘ └────▲─────┘ └────▲─────┘
  │ sleep()      │                     │           │            │
  └──────▲───────┘               ┌─────┴───────────┴────────────┴──┐
         │                       │         HumanWorker             │
    ┌────┴────────┐              └─────────────────────────────────┘
    │ RobotWorker │                    ┌───────────┐
    │ eat() → 💥  │              ┌─────┤RobotWorker├──────┐
    │ sleep()→ 💥 │              │     └───────────┘      │
    └─────────────┘              │ implements Workable    │
                                 │ (only what it needs)   │
                                 └────────────────────────┘
```

#### GOOD: Segregated Interfaces

```python
from abc import ABC, abstractmethod


class Workable(ABC):
    @abstractmethod
    def work(self) -> None: ...


class Feedable(ABC):
    @abstractmethod
    def eat(self) -> None: ...


class Sleepable(ABC):
    @abstractmethod
    def sleep(self) -> None: ...


class HumanWorker(Workable, Feedable, Sleepable):
    def work(self): print("Human working")
    def eat(self): print("Human eating")
    def sleep(self): print("Human sleeping")


class RobotWorker(Workable):
    """Only implements what it actually needs."""
    def work(self): print("Robot working 24/7")

# Clean — RobotWorker is never forced to implement eat() or sleep()
```

**Interview question:** *"You have a Printer interface with print(), scan(), fax().
A basic printer can only print. How do you fix the design?"*

---

### 2.5 D — Dependency Inversion Principle (DIP)

> **"High-level modules should not depend on low-level modules. Both should depend
> on abstractions."**

#### BAD: Direct Dependency on Concretions

```python
# OrderService (high-level) directly depends on MySQLDatabase (low-level).
# Cannot switch to Postgres without modifying OrderService.

class MySQLDatabase:
    def save(self, table: str, data: dict) -> None:
        print(f"MySQL: INSERT INTO {table} ...")

class OrderService:
    def __init__(self):
        self.db = MySQLDatabase()    # ← hardcoded concrete dependency

    def place_order(self, order: dict) -> None:
        # business logic...
        self.db.save("orders", order)
```

```
  BEFORE (violation)                  AFTER (DIP applied)

  ┌──────────────┐                 ┌──────────────┐
  │ OrderService │                 │ OrderService │
  │──────────────│                 │──────────────│
  │ db: MySQL ───┼──► MySQL       │ db: Database ┼──► «Database ABC»
  └──────────────┘    (concrete)  └──────────────┘         ▲
                                                      ╱         ╲
  High-level depends on                          MySQL         Postgres
  low-level directly.                          Both depend on the abstraction.
```

#### GOOD: Depend on Abstractions + Dependency Injection

```python
from abc import ABC, abstractmethod


class Database(ABC):
    """Abstraction — the contract."""

    @abstractmethod
    def save(self, table: str, data: dict) -> None: ...

    @abstractmethod
    def find(self, table: str, query: dict) -> list[dict]: ...


class MySQLDatabase(Database):
    def save(self, table: str, data: dict) -> None:
        print(f"MySQL: INSERT INTO {table} VALUES {data}")

    def find(self, table: str, query: dict) -> list[dict]:
        print(f"MySQL: SELECT * FROM {table} WHERE {query}")
        return []


class PostgresDatabase(Database):
    def save(self, table: str, data: dict) -> None:
        print(f"Postgres: INSERT INTO {table} VALUES {data}")

    def find(self, table: str, query: dict) -> list[dict]:
        print(f"Postgres: SELECT * FROM {table} WHERE {query}")
        return []


class InMemoryDatabase(Database):
    """Useful for unit testing — no real DB needed."""

    def __init__(self):
        self._store: dict[str, list[dict]] = {}

    def save(self, table: str, data: dict) -> None:
        self._store.setdefault(table, []).append(data)

    def find(self, table: str, query: dict) -> list[dict]:
        return self._store.get(table, [])


class OrderService:
    """High-level module depends on Database abstraction, NOT a concrete class."""

    def __init__(self, db: Database):         # ← dependency INJECTED
        self.db = db

    def place_order(self, order: dict) -> None:
        # business logic...
        self.db.save("orders", order)

    def get_orders(self) -> list[dict]:
        return self.db.find("orders", {})


# Production
order_svc = OrderService(PostgresDatabase())
order_svc.place_order({"id": 1, "item": "Laptop"})

# Testing — swap to in-memory, no code changes in OrderService
test_db = InMemoryDatabase()
test_svc = OrderService(test_db)
test_svc.place_order({"id": 1, "item": "Test Item"})
assert len(test_svc.get_orders()) == 1
```

**Real-world problem from violation:** You want to unit-test `OrderService` but
it's hardcoded to `MySQLDatabase`. Every test needs a running MySQL instance.
With DIP, inject `InMemoryDatabase` and tests run in milliseconds.

**Interview question:** *"How would you design a NotificationService that can
send via SMS, Email, or Push — and be testable without actually sending messages?"*

---

## 3. Other Important Principles

---

### 3.1 DRY — Don't Repeat Yourself

#### BAD: Duplicated Logic

```python
class OrderProcessor:
    def process_domestic_order(self, order: dict) -> float:
        subtotal = sum(item["price"] * item["qty"] for item in order["items"])
        tax = subtotal * 0.18
        discount = subtotal * 0.1 if order.get("coupon") else 0
        total = subtotal + tax - discount
        # ... 20 more lines of common logic ...
        print(f"Domestic order total: {total}")
        return total

    def process_international_order(self, order: dict) -> float:
        subtotal = sum(item["price"] * item["qty"] for item in order["items"])  # SAME
        tax = subtotal * 0.18                                                    # SAME
        discount = subtotal * 0.1 if order.get("coupon") else 0                  # SAME
        total = subtotal + tax - discount                                        # SAME
        # ... 20 more lines of common logic (copy-pasted) ...
        shipping = 500  # only difference
        print(f"International order total: {total + shipping}")
        return total + shipping
```

#### GOOD: Extract Common Logic

```python
class OrderProcessor:
    def _calculate_base_total(self, order: dict) -> float:
        subtotal = sum(item["price"] * item["qty"] for item in order["items"])
        tax = subtotal * 0.18
        discount = subtotal * 0.1 if order.get("coupon") else 0
        return subtotal + tax - discount

    def process_domestic_order(self, order: dict) -> float:
        total = self._calculate_base_total(order)
        print(f"Domestic order total: {total}")
        return total

    def process_international_order(self, order: dict) -> float:
        total = self._calculate_base_total(order) + 500
        print(f"International order total: {total}")
        return total
```

---

### 3.2 KISS — Keep It Simple, Stupid

#### BAD: Over-Engineered

```python
# Just checking if a number is even... why is this a class with a strategy?

class EvenCheckStrategyFactory:
    @staticmethod
    def create_strategy(mode: str):
        strategies = {
            "modulo": lambda n: n % 2 == 0,
            "bitwise": lambda n: n & 1 == 0,
            "string": lambda n: str(n)[-1] in "02468",
        }
        return strategies.get(mode, strategies["modulo"])

result = EvenCheckStrategyFactory.create_strategy("modulo")(4)
```

#### GOOD: Simple

```python
def is_even(n: int) -> bool:
    return n % 2 == 0
```

Don't build a spaceship when a bicycle will do.

---

### 3.3 YAGNI — You Aren't Gonna Need It

```python
# BAD: Building for imaginary future requirements

class UserService:
    def create_user(self, data):
        # "Maybe someday we'll need blockchain verification"
        self._blockchain_verify(data)           # never used
        # "Maybe we'll need multi-language support"
        self._translate_profile(data, "en")     # never used
        # "Maybe we'll need AI-based fraud detection"
        self._ml_fraud_check(data)              # never used
        # Actual requirement:
        self._save_to_db(data)


# GOOD: Build what you need NOW

class UserService:
    def create_user(self, data):
        self._validate(data)
        self._save_to_db(data)
        # Add blockchain/AI/translation WHEN there's an actual requirement
```

**The cost of YAGNI violations:**
- More code to maintain, test, and debug
- Abstractions built on guesses are usually wrong
- Slows down the features you actually need

---

## 4. UML Diagrams for LLD Interviews

---

### 4.1 Class Diagrams in ASCII

```
Visibility symbols:
  +  public
  -  private
  #  protected
  ~  package/internal

Relationships:
  A ───────► B      Association (A uses B)
  A ◇──────► B      Aggregation (A has B, B can exist independently)
  A ◆──────► B      Composition (A owns B, B dies with A)
  A ────────▷ B     Inheritance (A extends B)
  A - - - -► B      Dependency (A depends on B temporarily)
```

#### Full Example: E-Commerce Class Diagram

```
┌──────────────────────────┐        ┌────────────────────────┐
│        «abstract»        │        │      «interface»       │
│      PaymentMethod       │        │     Notifiable         │
│──────────────────────────│        │────────────────────────│
│                          │        │ + notify(msg: str)     │
│──────────────────────────│        └───────────▲────────────┘
│ + pay(amount: float)     │                    │ implements
│ + refund(txn_id: str)    │                    │
└───────────▲──────────────┘        ┌───────────┴────────────┐
            │ extends                │        User            │
     ┌──────┴──────┐                │────────────────────────│
     │             │                │ - id: int              │
┌────┴─────┐ ┌─────┴────┐          │ - name: str            │
│CreditCard│ │   UPI    │          │ - email: str           │
└──────────┘ └──────────┘          │────────────────────────│
                                    │ + place_order(): Order │
                                    │ + notify(msg: str)     │
                                    └──────────┬─────────────┘
                                               │ 1
                                               │
                                               │ places *
                                               ▼
┌──────────────────────────┐        ┌────────────────────────┐
│        Product           │ *    * │        Order           │
│──────────────────────────│◄──────►│────────────────────────│
│ - id: int                │        │ - id: int              │
│ - name: str              │        │ - status: str          │
│ - price: float           │        │ - created_at: datetime │
│──────────────────────────│        │────────────────────────│
│ + get_price(): float     │        │ + total(): float       │
└──────────────────────────┘        │ + cancel(): None       │
                                    └────────┬───────────────┘
                                             │ 1
                                             │ has 1
                                             ▼
                                    ┌────────────────────────┐
                                    │      Payment           │
                                    │────────────────────────│
                                    │ - amount: float        │
                                    │ - method: PaymentMethod│
                                    │────────────────────────│
                                    │ + process(): bool      │
                                    └────────────────────────┘
```

---

### 4.2 Sequence Diagrams in ASCII

#### User Login Sequence

```
  Client          AuthController      AuthService       UserRepo         Cache
    │                  │                  │                 │               │
    │  POST /login     │                  │                 │               │
    │  {email, pass}   │                  │                 │               │
    │─────────────────►│                  │                 │               │
    │                  │  authenticate()  │                 │               │
    │                  │─────────────────►│                 │               │
    │                  │                  │  find_by_email() │               │
    │                  │                  │────────────────►│               │
    │                  │                  │    User | None   │               │
    │                  │                  │◄────────────────│               │
    │                  │                  │                 │               │
    │                  │                  │── verify_password()             │
    │                  │                  │   (internal)    │               │
    │                  │                  │                 │               │
    │                  │                  │  cache token    │               │
    │                  │                  │────────────────────────────────►│
    │                  │   JWT token      │                 │               │
    │                  │◄─────────────────│                 │               │
    │  200 {token}     │                  │                 │               │
    │◄─────────────────│                  │                 │               │
    │                  │                  │                 │               │
```

#### Order Placement Sequence

```
  User        OrderController    OrderService     Inventory     PaymentSvc    NotifySvc
   │               │                 │                │              │            │
   │ place_order() │                 │                │              │            │
   │──────────────►│                 │                │              │            │
   │               │ create_order()  │                │              │            │
   │               │────────────────►│                │              │            │
   │               │                 │ check_stock()  │              │            │
   │               │                 │───────────────►│              │            │
   │               │                 │   in_stock=T   │              │            │
   │               │                 │◄───────────────│              │            │
   │               │                 │                │              │            │
   │               │                 │ reserve_stock()│              │            │
   │               │                 │───────────────►│              │            │
   │               │                 │    reserved    │              │            │
   │               │                 │◄───────────────│              │            │
   │               │                 │                │              │            │
   │               │                 │ process_payment()             │            │
   │               │                 │─────────────────────────────►│            │
   │               │                 │        payment_id            │            │
   │               │                 │◄─────────────────────────────│            │
   │               │                 │                │              │            │
   │               │                 │ send_confirmation()                       │
   │               │                 │──────────────────────────────────────────►│
   │               │  order_id       │                │              │            │
   │               │◄────────────────│                │              │            │
   │  201 {order}  │                 │                │              │            │
   │◄──────────────│                 │                │              │            │
```

---

## 5. How to Approach LLD Interview Problems

---

### Step-by-Step Framework

```
┌──────────────────────────────────────────────────────────┐
│                    45-min LLD Interview                   │
├────────┬─────────────────────────────────────────────────┤
│  0-7   │ Step 1: Clarify Requirements                    │
│  7-12  │ Step 2: Identify Core Objects                   │
│ 12-17  │ Step 3: Define Relationships                    │
│ 17-22  │ Step 4: Apply Design Patterns                   │
│ 22-40  │ Step 5: Write Code                              │
│ 40-45  │ Step 6: Discuss Trade-offs                      │
└────────┴─────────────────────────────────────────────────┘
```

### Step 1: Clarify Requirements

**Always ask these questions before coding:**

```
Functional:
- What are the core use cases? (list top 3-5)
- Who are the actors? (user, admin, system)
- What operations must be supported? (CRUD? search? real-time?)
- Any business rules or constraints?

Non-functional:
- Scale: how many users/requests?
- Concurrency: multiple users doing the same thing?
- Extensibility: what might change in the future?

Scope:
- "Should I design the full system or focus on [core feature]?"
- "Should I handle edge cases like [X] or keep it simple?"
- "Do I need to handle persistence or is in-memory OK?"
```

### Step 2: Identify Core Objects

```
Technique: Noun extraction from requirements.

Example: "Design a parking lot system"

Nouns → candidate classes:
  - ParkingLot
  - Floor
  - ParkingSpot (Compact, Regular, Large)
  - Vehicle (Car, Truck, Motorcycle)
  - Ticket
  - Payment
  - EntryGate / ExitGate
```

### Step 3: Define Relationships

```
For each pair of objects, ask:
  - Is it "is-a"?    → Inheritance     (Car IS-A Vehicle)
  - Is it "has-a"?   → Composition     (ParkingLot HAS Floors)
  - Is it "uses"?    → Association     (Gate USES Ticket)
  - Can it exist independently? → Aggregation vs Composition
```

### Step 4: Apply Design Patterns

```
Common patterns for LLD:

  Problem                          Pattern
  ─────────────────────────────    ──────────────
  Multiple payment methods     →   Strategy
  Building complex objects     →   Builder
  One instance globally        →   Singleton
  Notify on state change       →   Observer
  Undo/redo, state tracking    →   Memento / Command
  Hierarchical structures      →   Composite
  Wrap with extra behavior     →   Decorator
  Simplify complex subsystem   →   Facade
  Object creation logic        →   Factory / Abstract Factory
  FSM / workflow states        →   State
```

### Step 5: Write Code

```python
# Template structure for LLD interview code:

# 1. Enums and constants
from enum import Enum

class VehicleType(Enum):
    CAR = "car"
    TRUCK = "truck"
    MOTORCYCLE = "motorcycle"

# 2. Core models / entities
class Vehicle:
    def __init__(self, license_plate: str, vehicle_type: VehicleType):
        self.license_plate = license_plate
        self.vehicle_type = vehicle_type

# 3. Abstract interfaces
class ParkingStrategy(ABC):
    @abstractmethod
    def find_spot(self, vehicle: Vehicle) -> "ParkingSpot | None": ...

# 4. Concrete implementations
class NearestFirstStrategy(ParkingStrategy):
    def find_spot(self, vehicle: Vehicle) -> "ParkingSpot | None":
        ...

# 5. Service / manager classes (orchestration)
class ParkingLotService:
    def __init__(self, lot: "ParkingLot", strategy: ParkingStrategy):
        self.lot = lot
        self.strategy = strategy

    def park(self, vehicle: Vehicle) -> "Ticket":
        spot = self.strategy.find_spot(vehicle)
        if not spot:
            raise Exception("No spot available")
        spot.occupy(vehicle)
        return Ticket(vehicle, spot)
```

### Step 6: Discuss Trade-offs

```
Always mention:

1. Extensibility
   - "If we add a new vehicle type, we only need a new enum value
     and a new spot-matching rule — existing code doesn't change (OCP)."

2. Concurrency
   - "In a real system, find_spot + occupy must be atomic to prevent
     two cars getting the same spot. I'd use a lock or optimistic concurrency."

3. Persistence
   - "Currently in-memory. For production, ParkingSpot state would be
     stored in a database. The Repository pattern separates that concern."

4. Testing
   - "Because we inject ParkingStrategy (DIP), we can unit-test
     ParkingLotService with a mock strategy."
```

### Common Pitfalls

```
╔═══════════════════════════════════════════════════════════════╗
║  PITFALL                        │  HOW TO AVOID             ║
╠═════════════════════════════════╪═════════════════════════════╣
║  Jumping to code immediately    │  Spend 7 min on req first ║
║  God class (one class does all) │  Apply SRP rigorously     ║
║  Deep inheritance hierarchies   │  Prefer composition       ║
║  Premature optimization         │  Get it working first     ║
║  Ignoring edge cases            │  Mention them, even if    ║
║                                 │  you don't implement all  ║
║  Not using design patterns      │  At least use Strategy,   ║
║                                 │  Factory, Observer        ║
║  Over-engineering               │  YAGNI — solve the actual ║
║                                 │  problem, not imaginary   ║
║  No enums (using raw strings)   │  Always use Enum for      ║
║                                 │  fixed sets of values     ║
╚═════════════════════════════════╧═════════════════════════════╝
```

### Summary Cheat Sheet

```
OOP:
  Encapsulation  → Hide state, expose interface
  Abstraction    → ABC + @abstractmethod
  Inheritance    → "is-a", use sparingly, check MRO
  Polymorphism   → Same interface, different behavior
  Composition    → "has-a", prefer over inheritance

SOLID:
  S → One class, one reason to change
  O → Extend, don't modify
  L → Subtype must work wherever parent works
  I → Small focused interfaces > one fat interface
  D → Depend on abstractions, inject dependencies

Other:
  DRY  → Extract common logic
  KISS → Simplest solution that works
  YAGNI → Don't build what you don't need yet

Interview:
  Clarify → Objects → Relationships → Patterns → Code → Trade-offs
```

---

*End of reference. Use this as a quick refresher before LLD interviews.*
