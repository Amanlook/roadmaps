# Design Patterns - Complete Reference for System Design

> A practical, implementation-focused guide to the 19 essential design patterns every software engineer must know. Each pattern includes the problem it solves, ASCII class diagrams, complete Python implementations, and mappings to real LLD interview problems.

---

## Table of Contents

1. [Creational Patterns](#creational-patterns) — Singleton, Factory Method, Abstract Factory, Builder, Prototype
2. [Structural Patterns](#structural-patterns) — Adapter, Decorator, Facade, Proxy, Composite, Bridge
3. [Behavioral Patterns](#behavioral-patterns) — Observer, Strategy, Command, State, Template Method, Iterator, Chain of Responsibility, Mediator
4. [Pattern Selection Guide](#pattern-selection-guide)
5. [Anti-Patterns](#anti-patterns-what-not-to-do)

---

## Creational Patterns

> Creational patterns deal with object creation mechanisms. They abstract the instantiation process, making the system independent of how objects are created, composed, and represented.

---

### 1. Singleton

**Problem:** Some classes should have exactly one instance system-wide — a database connection pool, a logger, or a configuration manager. Without enforcing this, multiple instances can lead to resource conflicts, inconsistent state, or wasted memory. The Singleton pattern ensures a class has only one instance and provides a global point of access to it.

**ASCII Class Diagram:**

```
┌──────────────────────────────┐
│         Singleton            │
├──────────────────────────────┤
│ - _instance: Singleton       │
│ - _lock: Lock                │
├──────────────────────────────┤
│ + get_instance(): Singleton  │
│ + some_business_logic()      │
└──────────────────────────────┘
        ▲
        │ only one instance exists
        │
   ┌────┴────┐
   │ Client  │
   └─────────┘
```

**Implementation A — Thread-Safe Singleton with Metaclass:**

```python
import threading

class SingletonMeta(type):
    """Thread-safe Singleton metaclass using double-checked locking."""
    _instances = {}
    _lock = threading.Lock()

    def __call__(cls, *args, **kwargs):
        # First check (no lock) — fast path for already-created instances
        if cls not in cls._instances:
            with cls._lock:
                # Second check (with lock) — prevents race condition
                if cls not in cls._instances:
                    instance = super().__call__(*args, **kwargs)
                    cls._instances[cls] = instance
        return cls._instances[cls]


class DatabaseConnectionPool(metaclass=SingletonMeta):
    """Example: a DB connection pool that must be a singleton."""

    def __init__(self, max_connections: int = 10):
        self.max_connections = max_connections
        self._connections: list = []
        print(f"Pool created with max={max_connections}")

    def get_connection(self):
        if len(self._connections) < self.max_connections:
            conn = f"conn-{len(self._connections) + 1}"
            self._connections.append(conn)
            return conn
        raise Exception("Pool exhausted")

    def release_connection(self, conn):
        self._connections.remove(conn)


# Usage
pool1 = DatabaseConnectionPool(max_connections=5)
pool2 = DatabaseConnectionPool(max_connections=20)  # ignored, same instance
assert pool1 is pool2  # True — same object
```

**Implementation B — Singleton with `__new__`:**

```python
import threading

class Logger:
    """Thread-safe singleton using __new__ with double-checked locking."""
    _instance = None
    _lock = threading.Lock()

    def __new__(cls, *args, **kwargs):
        if cls._instance is None:
            with cls._lock:
                if cls._instance is None:
                    cls._instance = super().__new__(cls)
                    cls._instance._initialized = False
        return cls._instance

    def __init__(self, log_file: str = "app.log"):
        if self._initialized:
            return
        self._initialized = True
        self.log_file = log_file
        self._entries: list[str] = []

    def log(self, message: str):
        entry = f"[LOG] {message}"
        self._entries.append(entry)
        print(entry)

    def get_logs(self) -> list[str]:
        return list(self._entries)


# Usage
logger1 = Logger("system.log")
logger2 = Logger("other.log")  # same instance, init skipped
assert logger1 is logger2
```

**When to Use:**
- Database connection pool — only one pool should manage all connections
- Logger — all components should write to the same log destination
- Configuration manager — single source of truth for app settings
- Thread pool / cache manager — shared resource that must be centralized

**When to AVOID:**
- Makes unit testing harder (hidden global state, hard to mock)
- Introduces hidden dependencies between classes
- Violates Single Responsibility Principle (manages its own lifecycle)
- Multithreaded environments need careful locking (added complexity)

**Real-World Examples:**
- Python's `logging` module uses singleton-like root logger
- Django's `settings` object
- **LLD Course:** Parking Lot (`ParkingLotSystem`), Rate Limiter (global limiter instance)

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Guarantees single instance | Hard to unit test (global state) |
| Lazy initialization possible | Hides dependencies |
| Global access point | Can become a bottleneck in concurrent systems |
| Thread-safe with proper locking | Violates SRP |

---

### 2. Factory Method

**Problem:** When a class cannot anticipate the exact type of objects it needs to create, or when subclasses should decide which class to instantiate, hard-coding `new ConcreteClass()` everywhere creates tight coupling. The Factory Method pattern defines an interface for creating objects but lets subclasses decide which class to instantiate, promoting loose coupling and adherence to the Open/Closed Principle.

**Simple Factory vs Factory Method vs Abstract Factory:**

```
┌─────────────────┬──────────────────────────┬─────────────────────────┐
│  Simple Factory  │    Factory Method         │   Abstract Factory      │
├─────────────────┼──────────────────────────┼─────────────────────────┤
│ One factory      │ Each creator subclass     │ Family of related       │
│ with if/else     │ overrides factory method  │ objects created together │
│                  │                           │                         │
│ NOT a GoF        │ GoF pattern               │ GoF pattern             │
│ pattern          │ Uses inheritance          │ Uses composition        │
└─────────────────┴──────────────────────────┴─────────────────────────┘
```

**ASCII Class Diagram:**

```
       ┌───────────────────┐        ┌──────────────────┐
       │   Creator (ABC)   │        │   Product (ABC)   │
       ├───────────────────┤        ├──────────────────┤
       │                   │        │ + deliver()       │
       │ + factory_method()│───────▶│                   │
       │ + send()          │        └──────┬───────────┘
       └───────┬───────────┘               │
               │                    ┌──────┴───────┐
        ┌──────┴──────┐            │              │
        │             │     ┌──────┴───┐   ┌─────┴──────┐
  ┌─────┴──────┐ ┌────┴─────┐│EmailNotif│   │SMSNotif    │
  │EmailCreator│ │SMSCreator ││          │   │            │
  │            │ │           │└──────────┘   └────────────┘
  └────────────┘ └───────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod


# --- Product hierarchy ---
class Notification(ABC):
    """Abstract product."""
    @abstractmethod
    def deliver(self, message: str) -> str:
        pass


class EmailNotification(Notification):
    def __init__(self, email: str):
        self.email = email

    def deliver(self, message: str) -> str:
        return f"Email to {self.email}: {message}"


class SMSNotification(Notification):
    def __init__(self, phone: str):
        self.phone = phone

    def deliver(self, message: str) -> str:
        return f"SMS to {self.phone}: {message}"


class PushNotification(Notification):
    def __init__(self, device_id: str):
        self.device_id = device_id

    def deliver(self, message: str) -> str:
        return f"Push to {self.device_id}: {message}"


# --- Creator hierarchy ---
class NotificationFactory(ABC):
    """Abstract creator with the factory method."""
    @abstractmethod
    def create_notification(self, recipient: str) -> Notification:
        pass

    def send(self, recipient: str, message: str) -> str:
        """Template that uses the factory method — this is the key insight."""
        notification = self.create_notification(recipient)
        return notification.deliver(message)


class EmailFactory(NotificationFactory):
    def create_notification(self, recipient: str) -> Notification:
        return EmailNotification(email=recipient)


class SMSFactory(NotificationFactory):
    def create_notification(self, recipient: str) -> Notification:
        return SMSNotification(phone=recipient)


class PushFactory(NotificationFactory):
    def create_notification(self, recipient: str) -> Notification:
        return PushNotification(device_id=recipient)


# Usage — client code works with any factory
def notify_user(factory: NotificationFactory, recipient: str, msg: str):
    print(factory.send(recipient, msg))

notify_user(EmailFactory(), "user@example.com", "Your order shipped!")
notify_user(SMSFactory(), "+1234567890", "OTP: 482910")
notify_user(PushFactory(), "device-abc-123", "New message received")
```

**When to Use:**
- You don't know ahead of time which concrete class to instantiate
- A class wants its subclasses to specify the objects it creates
- You want to localize the knowledge of which class gets created
- Adding new product types should not require modifying existing code

**Real-World Examples:**
- Python's `collections.abc` and `dict.fromkeys()` are factory-like
- Django's form field creation
- **LLD Course:** Vehicle creation in Parking Lot, Payment processing in various systems

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Decouples client from concrete classes | Can lead to many small classes |
| Open/Closed Principle — add new types easily | Requires subclassing the creator |
| Single Responsibility — creation logic isolated | Slightly more complex than direct instantiation |

---

### 3. Abstract Factory

**Problem:** When a system needs to create families of related objects (e.g., a UI toolkit that produces buttons, checkboxes, and text fields for either Windows or macOS), using individual factories leads to inconsistent object families. The Abstract Factory provides an interface for creating entire families of related objects without specifying their concrete classes, ensuring compatibility among products.

**ASCII Class Diagram:**

```
  ┌──────────────────────┐
  │  UIFactory (ABC)     │
  ├──────────────────────┤         ┌────────────────┐
  │ + create_button()    │────────▶│  Button (ABC)  │
  │ + create_checkbox()  │         ├────────────────┤
  └──────┬───────────────┘         │ + render()     │
         │                         └───┬────────┬───┘
   ┌─────┴──────┐                      │        │
   │            │              ┌───────┴──┐ ┌──┴────────┐
┌──┴─────────┐ ┌┴────────────┐│WinButton │ │MacButton  │
│WinFactory  │ │MacFactory   │└──────────┘ └───────────┘
│            │ │             │
│create_     │ │create_      │  ┌────────────────┐
│ button()   │ │ button()    │  │ Checkbox (ABC) │
│create_     │ │create_      │  ├────────────────┤
│ checkbox() │ │ checkbox()  │  │ + toggle()     │
└────────────┘ └─────────────┘  └──┬─────────┬──┘
                                   │         │
                           ┌───────┴──┐ ┌───┴──────────┐
                           │WinCheck  │ │MacCheckbox   │
                           └──────────┘ └──────────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod


# --- Abstract Products ---
class Button(ABC):
    @abstractmethod
    def render(self) -> str:
        pass

class Checkbox(ABC):
    @abstractmethod
    def toggle(self) -> str:
        pass


# --- Windows family ---
class WindowsButton(Button):
    def render(self) -> str:
        return "[Windows Button]"

class WindowsCheckbox(Checkbox):
    def toggle(self) -> str:
        return "[Windows Checkbox toggled]"


# --- macOS family ---
class MacButton(Button):
    def render(self) -> str:
        return "(Mac Button)"

class MacCheckbox(Checkbox):
    def toggle(self) -> str:
        return "(Mac Checkbox toggled)"


# --- Abstract Factory ---
class UIFactory(ABC):
    @abstractmethod
    def create_button(self) -> Button:
        pass

    @abstractmethod
    def create_checkbox(self) -> Checkbox:
        pass


class WindowsFactory(UIFactory):
    def create_button(self) -> Button:
        return WindowsButton()

    def create_checkbox(self) -> Checkbox:
        return WindowsCheckbox()


class MacFactory(UIFactory):
    def create_button(self) -> Button:
        return MacButton()

    def create_checkbox(self) -> Checkbox:
        return MacCheckbox()


# --- Client code works with any factory ---
def build_ui(factory: UIFactory):
    button = factory.create_button()
    checkbox = factory.create_checkbox()
    print(button.render())
    print(checkbox.toggle())


# Select factory based on environment
import platform
factory = WindowsFactory() if platform.system() == "Windows" else MacFactory()
build_ui(factory)
```

**When to Use:**
- System must be independent of how products are created and composed
- System must use one of several families of products
- Related products are designed to work together and you need to enforce this
- You want to provide a library of products and expose only interfaces

**Real-World Examples:**
- Cross-platform UI toolkits (Qt, wxWidgets)
- Database drivers (MySQL, PostgreSQL families of Connection, Cursor, Result)
- **LLD Course:** Theme/styling systems, cross-platform rendering

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Ensures product compatibility within a family | Adding new product types requires changing all factories |
| Isolates concrete classes from client | Can result in many classes |
| Easy to swap entire product families | Increased complexity for simple cases |

---

### 4. Builder

**Problem:** When constructing a complex object requires many steps or configurations — like building an SQL query, a meal order, or a house with optional features — telescoping constructors (constructors with many parameters) become unreadable and error-prone. The Builder pattern separates the construction of a complex object from its representation, allowing the same construction process to create different representations.

**ASCII Class Diagram:**

```
  ┌─────────────┐       ┌──────────────────────┐
  │  Director   │──────▶│   Builder (ABC)       │
  ├─────────────┤       ├──────────────────────┤
  │ + construct()│       │ + build_step_a()     │
  └─────────────┘       │ + build_step_b()     │
                        │ + get_result()        │
                        └──────────┬───────────┘
                                   │
                          ┌────────┴────────┐
                          │                 │
                   ┌──────┴──────┐  ┌──────┴──────┐
                   │ConcreteBldr1│  │ConcreteBldr2│
                   └─────────────┘  └─────────────┘
```

**Implementation:**

```python
from __future__ import annotations


class Query:
    """The complex product being built."""
    def __init__(self):
        self.table: str = ""
        self.columns: list[str] = []
        self.conditions: list[str] = []
        self.order_by: str | None = None
        self.limit: int | None = None

    def __str__(self) -> str:
        cols = ", ".join(self.columns) if self.columns else "*"
        sql = f"SELECT {cols} FROM {self.table}"
        if self.conditions:
            sql += " WHERE " + " AND ".join(self.conditions)
        if self.order_by:
            sql += f" ORDER BY {self.order_by}"
        if self.limit:
            sql += f" LIMIT {self.limit}"
        return sql


class QueryBuilder:
    """Fluent builder for constructing SQL queries step by step."""

    def __init__(self, table: str):
        self._query = Query()
        self._query.table = table

    def select(self, *columns: str) -> QueryBuilder:
        self._query.columns.extend(columns)
        return self  # fluent interface — enables method chaining

    def where(self, condition: str) -> QueryBuilder:
        self._query.conditions.append(condition)
        return self

    def order_by(self, column: str) -> QueryBuilder:
        self._query.order_by = column
        return self

    def limit(self, n: int) -> QueryBuilder:
        self._query.limit = n
        return self

    def build(self) -> Query:
        return self._query


# --- Director (optional, encapsulates common build sequences) ---
class QueryDirector:
    """Encapsulates common query construction sequences."""

    @staticmethod
    def build_active_users_query(builder: QueryBuilder) -> Query:
        return (builder
                .select("id", "name", "email")
                .where("status = 'active'")
                .where("last_login > '2025-01-01'")
                .order_by("last_login DESC")
                .limit(100)
                .build())


# Usage — fluent interface
query = (QueryBuilder("users")
         .select("name", "email")
         .where("age > 18")
         .where("country = 'US'")
         .order_by("name")
         .limit(50)
         .build())

print(query)
# SELECT name, email FROM users WHERE age > 18 AND country = 'US' ORDER BY name LIMIT 50

# Using director for pre-defined queries
q2 = QueryDirector.build_active_users_query(QueryBuilder("users"))
print(q2)
```

**When to Use:**
- Object construction requires many optional parameters
- You want to build different representations of the same object
- Construction process must allow step-by-step assembly
- You want immutable objects but complex construction logic

**Real-World Examples:**
- Python's `StringBuilder` equivalent (list + join)
- Django ORM's QuerySet chaining
- **LLD Course:** Complex object creation in any system with many configurations

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Fluent, readable construction code | More code than simple constructor |
| Can create different representations | Builder can become complex itself |
| Isolates complex construction logic | Requires a separate builder class |
| Enables immutable objects with many fields | |

---

### 5. Prototype

**Problem:** When creating an object is expensive (complex initialization, database reads, network calls) and you need many similar objects, recreating each from scratch is wasteful. The Prototype pattern lets you copy existing objects without depending on their concrete classes, using a clone method that produces a duplicate of the current object.

**ASCII Class Diagram:**

```
  ┌─────────────────────┐
  │  Prototype (ABC)    │
  ├─────────────────────┤
  │ + clone(): Prototype│◀──── Client calls clone()
  └──────────┬──────────┘
             │
     ┌───────┴───────┐
     │               │
┌────┴──────┐  ┌────┴──────┐
│ConcreteA  │  │ConcreteB  │
│+ clone()  │  │+ clone()  │
└───────────┘  └───────────┘
```

**Implementation:**

```python
import copy
from abc import ABC, abstractmethod


class DocumentTemplate(ABC):
    """Prototype interface."""
    @abstractmethod
    def clone(self) -> "DocumentTemplate":
        pass

    @abstractmethod
    def render(self) -> str:
        pass


class Report(DocumentTemplate):
    """Concrete prototype — expensive to initialize from scratch."""

    def __init__(self, title: str, headers: list[str], styling: dict):
        self.title = title
        self.headers = headers  # mutable — needs deep copy
        self.styling = styling  # nested dict — needs deep copy
        self.content: list[str] = []

    def clone(self) -> "Report":
        # Deep copy ensures nested mutable objects are independent
        return copy.deepcopy(self)

    def add_content(self, text: str):
        self.content.append(text)

    def render(self) -> str:
        header_str = " | ".join(self.headers)
        content_str = "\n".join(self.content)
        return f"=== {self.title} ===\n{header_str}\n{content_str}"


# --- Prototype Registry ---
class TemplateRegistry:
    """Stores pre-built prototypes and clones them on demand."""

    def __init__(self):
        self._templates: dict[str, DocumentTemplate] = {}

    def register(self, name: str, template: DocumentTemplate):
        self._templates[name] = template

    def create(self, name: str) -> DocumentTemplate:
        proto = self._templates.get(name)
        if proto is None:
            raise KeyError(f"Template '{name}' not found")
        return proto.clone()


# Usage
registry = TemplateRegistry()

# Create an expensive base template once
base_report = Report(
    title="Monthly Sales",
    headers=["Region", "Revenue", "Growth"],
    styling={"font": "Arial", "colors": {"header": "blue", "body": "black"}}
)
registry.register("sales_report", base_report)

# Clone it cheaply for each month
jan_report = registry.create("sales_report")
jan_report.title = "January Sales"      # modify clone independently
jan_report.add_content("North | $50K | +12%")

feb_report = registry.create("sales_report")
feb_report.title = "February Sales"

# Originals are unaffected
assert base_report.title == "Monthly Sales"
assert len(base_report.content) == 0
```

**Shallow vs Deep Copy:**

```
Shallow copy (copy.copy):         Deep copy (copy.deepcopy):
┌────────┐   ┌────────┐          ┌────────┐   ┌────────┐
│Original│   │  Copy  │          │Original│   │  Copy  │
│        │   │        │          │        │   │        │
│ list ──┼─┐ │ list ──┼─┐       │ list ──┼─┐ │ list ──┼─┐
└────────┘ │ └────────┘ │       └────────┘ │ └────────┘ │
           ▼            ▼                  ▼            ▼
       ┌───────┐   SAME OBJECT!      ┌───────┐   ┌───────┐
       │[a,b,c]│                      │[a,b,c]│   │[a,b,c]│
       └───────┘                      └───────┘   └───────┘
                                     INDEPENDENT COPIES
```

**When to Use:**
- Object creation is expensive and similar objects are needed frequently
- You want to avoid a parallel hierarchy of factories
- Objects differ only in a few properties
- Runtime object configuration that must be duplicated

**Real-World Examples:**
- Game development — cloning enemy templates with variations
- Spreadsheet cell formatting — clone a styled cell
- **LLD Course:** Document templates, game entity spawning

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Avoids expensive initialization | Deep copy can be expensive for complex graphs |
| Runtime object creation flexibility | Circular references need careful handling |
| Eliminates repeated initialization code | Must decide shallow vs deep copy correctly |

---

## Structural Patterns

> Structural patterns deal with object composition, creating relationships between objects to form larger structures while keeping them flexible and efficient.

---

### 6. Adapter

**Problem:** You have an existing class with a useful interface, but it doesn't match the interface your client code expects. Rewriting either side is impractical — the existing class may be a third-party library, and the client code may be used elsewhere. The Adapter pattern wraps an incompatible object with a new interface that the client expects, acting as a translator between two incompatible interfaces.

**ASCII Class Diagram:**

```
  ┌─────────────────┐       ┌─────────────────────┐
  │  Client         │──────▶│  Target (ABC)        │
  │                 │       ├─────────────────────┤
  └─────────────────┘       │ + request(): dict   │
                            └──────────┬──────────┘
                                       │
                            ┌──────────┴──────────┐
                            │     Adapter          │
                            ├─────────────────────┤
                            │ - adaptee: Adaptee  │
                            │ + request(): dict   │──── converts format
                            └──────────┬──────────┘
                                       │ uses
                                       ▼
                            ┌─────────────────────┐
                            │    Adaptee           │
                            │ (incompatible iface) │
                            ├─────────────────────┤
                            │ + specific_request() │
                            └─────────────────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod
import json


# --- Target interface our system expects ---
class DataSource(ABC):
    @abstractmethod
    def get_data(self) -> dict:
        pass


# --- Adaptee: third-party XML service we cannot modify ---
class LegacyXMLService:
    """Returns data as XML string — incompatible with our JSON-based system."""

    def fetch_xml(self) -> str:
        return "<user><name>Alice</name><age>30</age><city>NYC</city></user>"


# --- Adapter: bridges the gap ---
class XMLToJSONAdapter(DataSource):
    """Adapts the XML service to our dict-based DataSource interface."""

    def __init__(self, xml_service: LegacyXMLService):
        self._xml_service = xml_service

    def _parse_xml(self, xml: str) -> dict:
        """Simple XML to dict conversion (production code would use lxml)."""
        import re
        result = {}
        # Extract tag-value pairs from flat XML
        for match in re.finditer(r"<(\w+)>([^<]+)</\1>", xml):
            key, value = match.group(1), match.group(2)
            if key == "user":
                continue
            result[key] = value
        return result

    def get_data(self) -> dict:
        xml = self._xml_service.fetch_xml()
        return self._parse_xml(xml)


# --- Client code works only with DataSource interface ---
def display_user(source: DataSource):
    data = source.get_data()
    print(f"Name: {data['name']}, Age: {data['age']}, City: {data['city']}")


# Usage
legacy_service = LegacyXMLService()
adapter = XMLToJSONAdapter(legacy_service)
display_user(adapter)  # Name: Alice, Age: 30, City: NYC
```

**When to Use:**
- Integrating a third-party library with an incompatible interface
- Working with legacy code that cannot be modified
- Unifying multiple classes with different interfaces under one common interface
- Wrapping external APIs to match your internal contracts

**Real-World Examples:**
- Python's `io.TextIOWrapper` adapts byte streams to text streams
- `requests` library adapting `urllib3` responses
- **LLD Course:** Payment gateway integration (adapting Stripe/PayPal APIs)

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Single Responsibility — conversion logic isolated | Adds indirection and complexity |
| Open/Closed — new adapters without changing client | Can obscure what's really happening |
| Reuses existing incompatible code | Sometimes simpler to just modify the service |

---

### 7. Decorator

**Problem:** You need to add responsibilities to objects dynamically — like adding encryption to a data stream, or adding logging to a service call — but subclassing for every combination leads to a class explosion. The Decorator pattern attaches additional behavior to an object at runtime by wrapping it in a decorator object with the same interface, allowing stacking of multiple behaviors.

**ASCII Class Diagram:**

```
  ┌───────────────────┐
  │ Component (ABC)   │◀──────────────────────────────┐
  ├───────────────────┤                                │
  │ + execute(): str  │                                │
  └──────┬────────────┘                                │
         │                                             │
   ┌─────┴──────────┐                    ┌────────────┴──────────┐
   │ConcreteComponent│                    │  Decorator (ABC)      │
   │                 │                    ├───────────────────────┤
   │ + execute()     │                    │ - wrapped: Component  │
   └────────────────┘                    │ + execute()           │
                                         └──────┬────────────────┘
                                                │
                                     ┌──────────┴──────────┐
                                     │                     │
                              ┌──────┴──────┐      ┌──────┴──────┐
                              │Encryption   │      │Compression  │
                              │Decorator    │      │Decorator    │
                              └─────────────┘      └─────────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod


class DataSource(ABC):
    """Component interface."""
    @abstractmethod
    def write_data(self, data: str) -> str:
        pass

    @abstractmethod
    def read_data(self) -> str:
        pass


class FileDataSource(DataSource):
    """Concrete component — basic file operations."""

    def __init__(self, filename: str):
        self.filename = filename
        self._data = ""

    def write_data(self, data: str) -> str:
        self._data = data
        return f"Written to {self.filename}: {data}"

    def read_data(self) -> str:
        return self._data


class DataSourceDecorator(DataSource, ABC):
    """Base decorator — delegates to wrapped component."""

    def __init__(self, source: DataSource):
        self._wrapped = source

    def write_data(self, data: str) -> str:
        return self._wrapped.write_data(data)

    def read_data(self) -> str:
        return self._wrapped.read_data()


class EncryptionDecorator(DataSourceDecorator):
    """Adds encryption on write, decryption on read."""

    def _encrypt(self, data: str) -> str:
        # Simple ROT13 for illustration
        return data.translate(str.maketrans(
            "abcdefghijklmnopqrstuvwxyz", "nopqrstuvwxyzabcdefghijklm"))

    def _decrypt(self, data: str) -> str:
        return self._encrypt(data)  # ROT13 is its own inverse

    def write_data(self, data: str) -> str:
        encrypted = self._encrypt(data)
        return super().write_data(encrypted)

    def read_data(self) -> str:
        return self._decrypt(super().read_data())


class CompressionDecorator(DataSourceDecorator):
    """Adds compression on write, decompression on read."""

    def _compress(self, data: str) -> str:
        import zlib, base64
        compressed = zlib.compress(data.encode())
        return base64.b64encode(compressed).decode()

    def _decompress(self, data: str) -> str:
        import zlib, base64
        decompressed = zlib.decompress(base64.b64decode(data))
        return decompressed.decode()

    def write_data(self, data: str) -> str:
        return super().write_data(self._compress(data))

    def read_data(self) -> str:
        return self._decompress(super().read_data())


# Usage — decorators can be stacked in any order
source = FileDataSource("data.txt")
encrypted = EncryptionDecorator(source)
compressed_and_encrypted = CompressionDecorator(EncryptionDecorator(source))

encrypted.write_data("hello world")
print(encrypted.read_data())  # "hello world" (decrypted transparently)
```

**Connection to Python's `@decorator` syntax:**

```python
# Python's @decorator is syntactic sugar, not the GoF Decorator pattern.
# But the concept is similar — wrapping a function to add behavior.

def log_calls(func):
    def wrapper(*args, **kwargs):
        print(f"Calling {func.__name__}")
        result = func(*args, **kwargs)
        print(f"Finished {func.__name__}")
        return result
    return wrapper

@log_calls  # equivalent to: process_order = log_calls(process_order)
def process_order(order_id: int):
    print(f"Processing order {order_id}")
```

**When to Use:**
- Adding behavior to individual objects without affecting others
- Responsibilities can be added/removed at runtime
- Extension by subclassing is impractical (too many combinations)
- You want to stack multiple behaviors transparently

**Real-World Examples:**
- Python's `io` module — BufferedReader wraps FileIO wraps RawIO
- Django middleware (each middleware decorates the request pipeline)
- **LLD Course:** Logging/metrics decorators, notification enrichment

**Pros and Cons:**

| Pros | Cons |
|------|------|
| More flexible than inheritance | Many small decorator objects |
| Behaviors can be composed at runtime | Order of wrapping matters and can be confusing |
| Single Responsibility — each decorator does one thing | Hard to debug deeply nested decorators |
| Open/Closed — new decorators without modifying existing | Removing a specific decorator from the stack is hard |

---

### 8. Facade

**Problem:** A complex subsystem has many classes with intricate interdependencies. Client code that interacts directly with these classes becomes tightly coupled and difficult to maintain. The Facade pattern provides a simplified, higher-level interface to a subsystem, reducing the learning curve and coupling between client code and the subsystem's internals.

**ASCII Class Diagram:**

```
  ┌──────────┐        ┌───────────────────────┐
  │  Client  │───────▶│       Facade          │
  └──────────┘        ├───────────────────────┤
                      │ + watch_movie()       │
                      │ + end_movie()         │
                      └───┬─────┬─────┬───────┘
                          │     │     │
                 ┌────────┘     │     └────────┐
                 ▼              ▼              ▼
          ┌──────────┐  ┌────────────┐  ┌──────────┐
          │   TV     │  │  Speaker   │  │  Lights  │
          └──────────┘  └────────────┘  └──────────┘
```

**Implementation:**

```python
class TV:
    def on(self) -> str: return "TV is ON"
    def off(self) -> str: return "TV is OFF"
    def set_input(self, source: str) -> str: return f"TV input: {source}"


class SoundSystem:
    def on(self) -> str: return "Sound system ON"
    def off(self) -> str: return "Sound system OFF"
    def set_volume(self, level: int) -> str: return f"Volume: {level}"
    def set_mode(self, mode: str) -> str: return f"Sound mode: {mode}"


class StreamingPlayer:
    def on(self) -> str: return "Streaming player ON"
    def off(self) -> str: return "Streaming player OFF"
    def play(self, movie: str) -> str: return f"Playing: {movie}"
    def stop(self) -> str: return "Playback stopped"


class SmartLights:
    def dim(self, level: int) -> str: return f"Lights dimmed to {level}%"
    def on(self) -> str: return "Lights ON at 100%"


class HomeTheaterFacade:
    """Facade — one simple method for a complex multi-step operation."""

    def __init__(self):
        self._tv = TV()
        self._sound = SoundSystem()
        self._player = StreamingPlayer()
        self._lights = SmartLights()

    def watch_movie(self, movie: str) -> list[str]:
        """Single call replaces 7+ individual subsystem calls."""
        steps = [
            self._lights.dim(20),
            self._tv.on(),
            self._tv.set_input("HDMI1"),
            self._sound.on(),
            self._sound.set_volume(50),
            self._sound.set_mode("surround"),
            self._player.on(),
            self._player.play(movie),
        ]
        return steps

    def end_movie(self) -> list[str]:
        steps = [
            self._player.stop(),
            self._player.off(),
            self._sound.off(),
            self._tv.off(),
            self._lights.on(),
        ]
        return steps


# Usage — client only needs to know the Facade
theater = HomeTheaterFacade()
for step in theater.watch_movie("Inception"):
    print(f"  → {step}")

print("\n--- Movie Over ---\n")
for step in theater.end_movie():
    print(f"  → {step}")
```

**When to Use:**
- Providing a simple interface to a complex subsystem
- Decoupling client code from subsystem internals
- Layering a system — facades define entry points to each layer
- Wrapping a poorly designed API with a cleaner interface

**Real-World Examples:**
- Python's `requests.get()` is a facade over `urllib3`, sockets, SSL, etc.
- `jQuery` was a facade over browser DOM APIs
- **LLD Course:** API gateway layers, system initialization sequences

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Simplifies complex subsystem usage | Can become a God Object if too much is added |
| Decouples clients from subsystem | May limit power users who need fine-grained control |
| Provides a clear entry point | Adds an extra layer of indirection |

---

### 9. Proxy

**Problem:** Sometimes you need to control access to an object — delaying its creation until needed (virtual proxy), checking permissions (protection proxy), or caching results (caching proxy). Directly modifying the real object to add these concerns violates SRP. The Proxy pattern provides a surrogate or placeholder for another object to control access to it.

**ASCII Class Diagram:**

```
  ┌─────────────────┐
  │  Subject (ABC)  │◀────────────────────────┐
  ├─────────────────┤                          │
  │ + request()     │                          │
  └──────┬──────────┘                          │
         │                                     │
   ┌─────┴──────────┐              ┌──────────┴──────────┐
   │  RealSubject   │◀─────────── │       Proxy          │
   ├────────────────┤   delegates  ├─────────────────────┤
   │ + request()    │              │ - real: RealSubject  │
   └────────────────┘              │ + request()          │
                                   └─────────────────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod
import time


class Image(ABC):
    """Subject interface."""
    @abstractmethod
    def display(self) -> str:
        pass

    @abstractmethod
    def get_filename(self) -> str:
        pass


class HighResImage(Image):
    """Real subject — expensive to create (simulates loading from disk)."""

    def __init__(self, filename: str):
        self.filename = filename
        self._load_from_disk()

    def _load_from_disk(self):
        print(f"  [Loading {self.filename} from disk... slow operation]")
        time.sleep(0.1)  # simulate I/O

    def display(self) -> str:
        return f"Displaying {self.filename} (high-res)"

    def get_filename(self) -> str:
        return self.filename


class ImageProxy(Image):
    """Virtual Proxy — delays loading until display() is actually called."""

    def __init__(self, filename: str):
        self.filename = filename
        self._real_image: HighResImage | None = None

    def _ensure_loaded(self):
        if self._real_image is None:
            self._real_image = HighResImage(self.filename)

    def display(self) -> str:
        self._ensure_loaded()  # lazy initialization
        return self._real_image.display()

    def get_filename(self) -> str:
        return self.filename  # no need to load for this


class AccessControlProxy(Image):
    """Protection Proxy — checks permissions before allowing access."""

    def __init__(self, image: Image, user_role: str):
        self._image = image
        self._user_role = user_role

    def display(self) -> str:
        if self._user_role not in ("admin", "editor"):
            return f"ACCESS DENIED for role '{self._user_role}'"
        return self._image.display()

    def get_filename(self) -> str:
        return self._image.get_filename()


# Usage — Virtual Proxy
print("Creating proxy (no loading yet)...")
proxy = ImageProxy("photo_8k.raw")
print(f"Filename: {proxy.get_filename()}")  # no loading triggered
print(proxy.display())                       # NOW it loads

# Usage — Protection Proxy
admin_proxy = AccessControlProxy(proxy, user_role="admin")
guest_proxy = AccessControlProxy(proxy, user_role="guest")
print(admin_proxy.display())  # allowed
print(guest_proxy.display())  # denied
```

**When to Use:**
- Lazy initialization of heavyweight objects (virtual proxy)
- Access control based on user roles (protection proxy)
- Caching results of expensive operations (caching proxy)
- Logging, monitoring, or rate-limiting access to a resource

**Real-World Examples:**
- Python's `__getattr__` for lazy attribute loading
- ORMs like Django/SQLAlchemy use proxy patterns for lazy-loaded relations
- **LLD Course:** Caching proxy in URL Shortener, access control in any auth system

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Controls access without modifying real object | Adds indirection — response may be delayed |
| Can manage lifecycle of real object | Code becomes more complex |
| Open/Closed — new proxies without changing subject | Proxy must maintain same interface |

---

### 10. Composite

**Problem:** You have a tree structure where individual objects and compositions of objects should be treated uniformly — like files and directories in a file system, or individual shapes and groups of shapes in a drawing app. Without a common interface, client code needs type-checking everywhere. The Composite pattern lets you compose objects into tree structures and then work with these structures as if they were individual objects.

**ASCII Class Diagram:**

```
  ┌──────────────────────┐
  │  Component (ABC)     │◀──────────────────────┐
  ├──────────────────────┤                        │
  │ + get_size(): int    │                        │ children
  │ + display(indent)    │                        │
  └──────┬───────────────┘                        │
         │                                        │
   ┌─────┴──────┐                    ┌───────────┴──────────┐
   │            │                    │                      │
┌──┴─────┐  ┌──┴──────────────┐     │                      │
│ File   │  │  Directory      │─────┘                      │
│        │  ├─────────────────┤  contains Components       │
│+get_   │  │ - children: []  │                            │
│ size() │  │ + add(component)│                            │
└────────┘  │ + remove()      │                            │
            │ + get_size()    │ ← sums children's sizes    │
            └─────────────────┘                            │
```

**Implementation:**

```python
from abc import ABC, abstractmethod


class FileSystemComponent(ABC):
    """Component — common interface for files and directories."""

    def __init__(self, name: str):
        self.name = name

    @abstractmethod
    def get_size(self) -> int:
        pass

    @abstractmethod
    def display(self, indent: int = 0) -> str:
        pass


class File(FileSystemComponent):
    """Leaf — cannot contain other components."""

    def __init__(self, name: str, size: int):
        super().__init__(name)
        self.size = size

    def get_size(self) -> int:
        return self.size

    def display(self, indent: int = 0) -> str:
        return f"{'  ' * indent}📄 {self.name} ({self.size} bytes)"


class Directory(FileSystemComponent):
    """Composite — contains children (files or other directories)."""

    def __init__(self, name: str):
        super().__init__(name)
        self._children: list[FileSystemComponent] = []

    def add(self, component: FileSystemComponent) -> None:
        self._children.append(component)

    def remove(self, component: FileSystemComponent) -> None:
        self._children.remove(component)

    def get_size(self) -> int:
        # Recursively sum all children — uniform treatment
        return sum(child.get_size() for child in self._children)

    def display(self, indent: int = 0) -> str:
        lines = [f"{'  ' * indent}📁 {self.name}/"]
        for child in self._children:
            lines.append(child.display(indent + 1))
        return "\n".join(lines)


# Usage — build a file tree
root = Directory("src")
root.add(File("main.py", 1200))
root.add(File("config.yaml", 350))

models = Directory("models")
models.add(File("user.py", 800))
models.add(File("order.py", 650))
root.add(models)

utils = Directory("utils")
utils.add(File("helpers.py", 400))
root.add(utils)

# Uniform interface — works for both files and directories
print(root.display())
print(f"\nTotal size: {root.get_size()} bytes")
# get_size() works identically whether called on a File or Directory
```

**When to Use:**
- You need to represent part-whole hierarchies (tree structures)
- Clients should treat individual objects and compositions uniformly
- You want to add new component types without changing existing code
- Operations need to be applied recursively over a structure

**Real-World Examples:**
- GUI widget trees (a Panel contains Buttons and other Panels)
- HTML DOM — elements contain other elements
- **LLD Course:** File System design (Module 09), Organization hierarchy

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Uniform treatment of simple and complex elements | Can make design overly general |
| Easy to add new component types | Hard to constrain component types in composite |
| Simplifies client code — no type checking | Harder to restrict specific compositions |

---

### 11. Bridge

**Problem:** When an abstraction can vary independently of its implementation — for example, shapes (circle, square) and rendering methods (vector, raster) — combining them through inheritance leads to a Cartesian product explosion of classes (CircleVector, CircleRaster, SquareVector, SquareRaster...). The Bridge pattern decouples an abstraction from its implementation so both can vary independently.

**ASCII Class Diagram:**

```
  ┌──────────────────┐         ┌───────────────────┐
  │ Abstraction      │────────▶│  Implementor (ABC)│
  ├──────────────────┤  has-a  ├───────────────────┤
  │ - impl: Impl     │         │ + render_circle() │
  │ + draw()         │         │ + render_rect()   │
  └──────┬───────────┘         └─────────┬─────────┘
         │                               │
   ┌─────┴──────┐                 ┌──────┴──────┐
   │            │                 │             │
┌──┴─────┐ ┌───┴────┐    ┌──────┴─────┐ ┌────┴───────┐
│ Circle │ │ Square │    │VectorRender│ │RasterRender│
└────────┘ └────────┘    └────────────┘ └────────────┘

Without Bridge: 2 shapes × 2 renderers = 4 classes
With Bridge:    2 shapes + 2 renderers  = 4 classes (scales linearly!)
```

**Implementation:**

```python
from abc import ABC, abstractmethod


# --- Implementation hierarchy (HOW to render) ---
class Renderer(ABC):
    @abstractmethod
    def render_circle(self, x: int, y: int, radius: int) -> str:
        pass

    @abstractmethod
    def render_rectangle(self, x: int, y: int, w: int, h: int) -> str:
        pass


class VectorRenderer(Renderer):
    def render_circle(self, x: int, y: int, radius: int) -> str:
        return f"Vector circle at ({x},{y}) r={radius}"

    def render_rectangle(self, x: int, y: int, w: int, h: int) -> str:
        return f"Vector rect at ({x},{y}) {w}x{h}"


class RasterRenderer(Renderer):
    def render_circle(self, x: int, y: int, radius: int) -> str:
        return f"Raster circle at ({x},{y}) r={radius} [pixels]"

    def render_rectangle(self, x: int, y: int, w: int, h: int) -> str:
        return f"Raster rect at ({x},{y}) {w}x{h} [pixels]"


# --- Abstraction hierarchy (WHAT to render) ---
class Shape(ABC):
    def __init__(self, renderer: Renderer):
        self._renderer = renderer  # bridge to implementation

    @abstractmethod
    def draw(self) -> str:
        pass


class Circle(Shape):
    def __init__(self, renderer: Renderer, x: int, y: int, radius: int):
        super().__init__(renderer)
        self.x, self.y, self.radius = x, y, radius

    def draw(self) -> str:
        return self._renderer.render_circle(self.x, self.y, self.radius)


class Rectangle(Shape):
    def __init__(self, renderer: Renderer, x: int, y: int, w: int, h: int):
        super().__init__(renderer)
        self.x, self.y, self.w, self.h = x, y, w, h

    def draw(self) -> str:
        return self._renderer.render_rectangle(self.x, self.y, self.w, self.h)


# Usage — mix any shape with any renderer
vector = VectorRenderer()
raster = RasterRenderer()

shapes = [
    Circle(vector, 10, 20, 5),
    Circle(raster, 10, 20, 5),
    Rectangle(vector, 0, 0, 100, 50),
    Rectangle(raster, 0, 0, 100, 50),
]

for shape in shapes:
    print(shape.draw())
```

**When to Use:**
- Both abstraction and implementation need to be extended independently
- You want to avoid a Cartesian product class explosion
- Implementation can be switched at runtime
- You want to hide implementation details from client code

**Real-World Examples:**
- JDBC drivers — database abstraction bridged to vendor-specific implementations
- Remote controls (abstraction) and devices (implementation)
- **LLD Course:** Notification system (channel × urgency), rendering engines

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Decouples abstraction from implementation | Increased complexity for simple cases |
| Both hierarchies evolve independently | Requires identifying the two dimensions upfront |
| Scales linearly instead of exponentially | Can be confused with Adapter |

---

## Behavioral Patterns

> Behavioral patterns are concerned with algorithms and the assignment of responsibilities between objects. They describe patterns of communication between objects.

---

### 12. Observer (Pub/Sub)

**Problem:** When one object changes state, an unknown number of other objects need to be notified — but you don't want the subject to be tightly coupled to specific observer classes. Hard-coding notifications creates rigid, hard-to-extend code. The Observer pattern defines a one-to-many dependency between objects so that when one object changes state, all its dependents are notified automatically.

**ASCII Class Diagram:**

```
  ┌────────────────────┐         ┌──────────────────┐
  │  EventManager      │         │  Listener (ABC)  │
  ├────────────────────┤         ├──────────────────┤
  │ - listeners: dict  │────────▶│ + update(data)   │
  ├────────────────────┤  1..*   └────────┬─────────┘
  │ + subscribe(event, │                  │
  │     listener)      │          ┌───────┴───────┐
  │ + unsubscribe()    │          │               │
  │ + notify(event,    │   ┌──────┴────┐  ┌──────┴────┐
  │     data)          │   │EmailAlert │  │LogAlert   │
  └────────────────────┘   └───────────┘  └───────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod
from collections import defaultdict


class EventListener(ABC):
    """Observer interface."""
    @abstractmethod
    def update(self, event: str, data: dict) -> None:
        pass


class EventManager:
    """Subject / Publisher — manages subscriptions and notifications."""

    def __init__(self):
        self._listeners: dict[str, list[EventListener]] = defaultdict(list)

    def subscribe(self, event: str, listener: EventListener) -> None:
        self._listeners[event].append(listener)

    def unsubscribe(self, event: str, listener: EventListener) -> None:
        self._listeners[event].remove(listener)

    def notify(self, event: str, data: dict) -> None:
        for listener in self._listeners.get(event, []):
            listener.update(event, data)


class EmailAlertListener(EventListener):
    def __init__(self, email: str):
        self.email = email

    def update(self, event: str, data: dict) -> None:
        print(f"  Email to {self.email}: [{event}] {data}")


class SlackAlertListener(EventListener):
    def __init__(self, channel: str):
        self.channel = channel

    def update(self, event: str, data: dict) -> None:
        print(f"  Slack #{self.channel}: [{event}] {data}")


class AuditLogListener(EventListener):
    def __init__(self):
        self.logs: list[str] = []

    def update(self, event: str, data: dict) -> None:
        entry = f"AUDIT: {event} — {data}"
        self.logs.append(entry)
        print(f"  {entry}")


# --- Domain class that publishes events ---
class OrderService:
    def __init__(self):
        self.events = EventManager()

    def place_order(self, order_id: str, amount: float):
        print(f"Order {order_id} placed for ${amount}")
        self.events.notify("order.placed", {
            "order_id": order_id, "amount": amount
        })

    def cancel_order(self, order_id: str):
        print(f"Order {order_id} cancelled")
        self.events.notify("order.cancelled", {"order_id": order_id})


# Usage
service = OrderService()
service.events.subscribe("order.placed", EmailAlertListener("admin@shop.com"))
service.events.subscribe("order.placed", SlackAlertListener("orders"))
service.events.subscribe("order.cancelled", EmailAlertListener("admin@shop.com"))
service.events.subscribe("order.placed", AuditLogListener())

service.place_order("ORD-001", 99.99)
service.cancel_order("ORD-001")
```

**When to Use:**
- When changes to one object require changing others, and you don't know how many
- When an object should notify others without making assumptions about who they are
- When you need event-driven architecture with loose coupling
- When multiple objects need to react to state changes independently

**Real-World Examples:**
- JavaScript DOM event listeners
- Python `signal` module in Django
- **LLD Course:** BookMyShow (seat availability notifications), Splitwise (balance updates), Notification systems

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Loose coupling between subject and observers | Observers notified in unpredictable order |
| Open/Closed — add observers without modifying subject | Can lead to memory leaks (forgotten subscriptions) |
| Supports broadcast communication | Cascade of updates can be hard to debug |

---

### 13. Strategy

**Problem:** When you have multiple algorithms for a specific task (sorting, pricing, compression) and want to switch between them at runtime, embedding all algorithms in one class with conditionals makes it bloated and hard to extend. The Strategy pattern defines a family of algorithms, encapsulates each one, and makes them interchangeable at runtime.

**ASCII Class Diagram:**

```
  ┌─────────────────┐        ┌───────────────────┐
  │    Context       │───────▶│  Strategy (ABC)   │
  ├─────────────────┤  has-a ├───────────────────┤
  │ - strategy      │        │ + execute(data)    │
  │ + set_strategy()│        └─────────┬─────────┘
  │ + do_work()     │                  │
  └─────────────────┘          ┌───────┴───────┐
                               │               │
                        ┌──────┴─────┐  ┌──────┴─────┐
                        │StrategyA   │  │StrategyB   │
                        └────────────┘  └────────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod


class PricingStrategy(ABC):
    """Strategy interface for pricing calculation."""
    @abstractmethod
    def calculate(self, base_price: float) -> float:
        pass


class RegularPricing(PricingStrategy):
    """No discount."""
    def calculate(self, base_price: float) -> float:
        return base_price


class HappyHourPricing(PricingStrategy):
    """50% discount during happy hours."""
    def calculate(self, base_price: float) -> float:
        return base_price * 0.5


class MemberPricing(PricingStrategy):
    """20% discount for members + flat $2 off."""
    def calculate(self, base_price: float) -> float:
        return max(0, base_price * 0.8 - 2.0)


class BulkPricing(PricingStrategy):
    """Tiered discount based on quantity."""
    def __init__(self, quantity: int):
        self.quantity = quantity

    def calculate(self, base_price: float) -> float:
        if self.quantity >= 100:
            return base_price * 0.6
        elif self.quantity >= 50:
            return base_price * 0.75
        elif self.quantity >= 10:
            return base_price * 0.9
        return base_price


class Order:
    """Context — uses a pricing strategy to compute total."""

    def __init__(self, items: list[tuple[str, float]]):
        self.items = items  # (name, base_price) pairs
        self._pricing: PricingStrategy = RegularPricing()

    def set_pricing(self, strategy: PricingStrategy) -> None:
        self._pricing = strategy

    def get_total(self) -> float:
        return sum(self._pricing.calculate(price) for _, price in self.items)

    def display(self) -> str:
        lines = [f"  {name}: ${self._pricing.calculate(price):.2f}"
                 for name, price in self.items]
        lines.append(f"  TOTAL: ${self.get_total():.2f}")
        return "\n".join(lines)


# Usage — switch strategy at runtime
order = Order([("Coffee", 5.0), ("Sandwich", 8.0), ("Cake", 6.0)])

print("Regular pricing:")
print(order.display())

order.set_pricing(HappyHourPricing())
print("\nHappy hour pricing:")
print(order.display())

order.set_pricing(MemberPricing())
print("\nMember pricing:")
print(order.display())
```

**When to Use:**
- You have multiple algorithms for a specific behavior
- You want to switch algorithms at runtime
- You want to eliminate large conditional blocks (if/elif chains)
- Related classes differ only in their behavior

**Real-World Examples:**
- Python's `sorted(key=...)` — the key function is a strategy
- Payment processing (Stripe, PayPal, bank transfer)
- **LLD Course:** Rate Limiter (token bucket, sliding window, fixed window), Parking Lot (pricing strategies), Elevator System (scheduling algorithms)

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Algorithms are interchangeable at runtime | Clients must know about available strategies |
| Eliminates conditional logic | Overkill if only 2 algorithms that rarely change |
| Each algorithm in its own class (SRP) | Increases number of objects |
| Open/Closed — new strategies without modifying context | |

---

### 14. Command

**Problem:** You need to decouple the object that invokes an operation from the object that performs it — for example, menu items, toolbar buttons, and keyboard shortcuts all trigger the same action. You also want to support undo/redo, queuing, and logging of operations. The Command pattern encapsulates a request as an object, thereby letting you parameterize clients with different requests, queue or log requests, and support undoable operations.

**ASCII Class Diagram:**

```
  ┌──────────┐      ┌──────────────────┐      ┌──────────────┐
  │ Invoker  │─────▶│  Command (ABC)   │─────▶│  Receiver    │
  │          │      ├──────────────────┤      │              │
  │ button,  │      │ + execute()      │      │ actual work  │
  │ menu,    │      │ + undo()         │      │ happens here │
  │ shortcut │      └──────┬───────────┘      └──────────────┘
  └──────────┘             │
                    ┌──────┴──────┐
                    │             │
             ┌──────┴──────┐ ┌───┴──────────┐
             │TypeCommand  │ │DeleteCommand │
             └─────────────┘ └──────────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod


class Command(ABC):
    @abstractmethod
    def execute(self) -> None:
        pass

    @abstractmethod
    def undo(self) -> None:
        pass


class TextEditor:
    """Receiver — the actual object being manipulated."""

    def __init__(self):
        self.content: list[str] = []

    def insert(self, text: str) -> None:
        self.content.append(text)

    def delete_last(self) -> str:
        return self.content.pop() if self.content else ""

    def get_text(self) -> str:
        return "".join(self.content)


class TypeCommand(Command):
    """Concrete command — types text into the editor."""

    def __init__(self, editor: TextEditor, text: str):
        self._editor = editor
        self._text = text

    def execute(self) -> None:
        self._editor.insert(self._text)

    def undo(self) -> None:
        self._editor.delete_last()


class DeleteCommand(Command):
    """Concrete command — deletes the last character/chunk."""

    def __init__(self, editor: TextEditor):
        self._editor = editor
        self._deleted: str = ""

    def execute(self) -> None:
        self._deleted = self._editor.delete_last()

    def undo(self) -> None:
        if self._deleted:
            self._editor.insert(self._deleted)


class CommandHistory:
    """Invoker — executes commands and maintains undo/redo stacks."""

    def __init__(self):
        self._undo_stack: list[Command] = []
        self._redo_stack: list[Command] = []

    def execute(self, command: Command) -> None:
        command.execute()
        self._undo_stack.append(command)
        self._redo_stack.clear()  # new action invalidates redo history

    def undo(self) -> None:
        if not self._undo_stack:
            print("Nothing to undo")
            return
        cmd = self._undo_stack.pop()
        cmd.undo()
        self._redo_stack.append(cmd)

    def redo(self) -> None:
        if not self._redo_stack:
            print("Nothing to redo")
            return
        cmd = self._redo_stack.pop()
        cmd.execute()
        self._undo_stack.append(cmd)


# Usage
editor = TextEditor()
history = CommandHistory()

history.execute(TypeCommand(editor, "Hello"))
history.execute(TypeCommand(editor, " "))
history.execute(TypeCommand(editor, "World"))
print(f"Text: '{editor.get_text()}'")  # Hello World

history.undo()
print(f"After undo: '{editor.get_text()}'")  # Hello

history.undo()
print(f"After undo: '{editor.get_text()}'")  # Hello

history.redo()
print(f"After redo: '{editor.get_text()}'")  # Hello

history.execute(DeleteCommand(editor))
print(f"After delete: '{editor.get_text()}'")  # Hell (assuming chunks)
```

**When to Use:**
- You need undo/redo functionality
- You want to queue, schedule, or log operations
- You need to parameterize objects with operations (callbacks on steroids)
- You want to implement macro recording (sequence of commands)

**Real-World Examples:**
- Text editor undo/redo (every major editor)
- Database transaction logs
- **LLD Course:** Text editor design, task schedulers, transaction processing

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Decouples invoker from receiver | Can result in many command classes |
| Supports undo/redo naturally | Increased complexity vs direct calls |
| Commands can be composed into macros | Command objects consume memory |
| Supports queuing and logging | |

---

### 15. State

**Problem:** An object's behavior changes dramatically based on its internal state — a vending machine behaves differently when idle, when it has a coin inserted, and when dispensing a product. Implementing this with conditionals (if state == X, elif state == Y) in every method leads to unmaintainable code. The State pattern lets an object alter its behavior when its internal state changes, appearing as if the object changed its class.

**ASCII Class Diagram:**

```
  ┌─────────────────────┐         ┌──────────────────┐
  │  VendingMachine     │────────▶│   State (ABC)     │
  ├─────────────────────┤  has-a  ├──────────────────┤
  │ - state: State      │         │ + insert_coin()  │
  │ - balance: float    │         │ + select_item()  │
  │ + set_state(state)  │         │ + dispense()     │
  │ + insert_coin()     │         └──────┬───────────┘
  │ + select_item()     │               │
  │ + dispense()        │        ┌──────┼──────────┐
  └─────────────────────┘        │      │          │
                          ┌──────┴──┐ ┌─┴────┐ ┌──┴────────┐
                          │IdleState│ │HasCoin│ │Dispensing  │
                          └─────────┘ └──────┘ └───────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod


class State(ABC):
    """State interface — each state handles all possible actions."""

    def __init__(self, machine: "VendingMachine"):
        self._machine = machine

    @abstractmethod
    def insert_coin(self, amount: float) -> str:
        pass

    @abstractmethod
    def select_item(self, item: str) -> str:
        pass

    @abstractmethod
    def dispense(self) -> str:
        pass


class IdleState(State):
    def insert_coin(self, amount: float) -> str:
        self._machine.balance += amount
        self._machine.set_state(HasCoinState(self._machine))
        return f"Inserted ${amount:.2f}. Balance: ${self._machine.balance:.2f}"

    def select_item(self, item: str) -> str:
        return "Please insert a coin first"

    def dispense(self) -> str:
        return "Please insert a coin and select an item"


class HasCoinState(State):
    def insert_coin(self, amount: float) -> str:
        self._machine.balance += amount
        return f"Added ${amount:.2f}. Balance: ${self._machine.balance:.2f}"

    def select_item(self, item: str) -> str:
        price = self._machine.inventory.get(item, {}).get("price", 0)
        stock = self._machine.inventory.get(item, {}).get("stock", 0)
        if stock == 0:
            return f"{item} is out of stock"
        if self._machine.balance < price:
            return f"{item} costs ${price:.2f}, balance is ${self._machine.balance:.2f}"
        self._machine.selected_item = item
        self._machine.set_state(DispensingState(self._machine))
        return self._machine.dispense()

    def dispense(self) -> str:
        return "Please select an item first"


class DispensingState(State):
    def insert_coin(self, amount: float) -> str:
        return "Please wait, dispensing in progress"

    def select_item(self, item: str) -> str:
        return "Please wait, dispensing in progress"

    def dispense(self) -> str:
        item = self._machine.selected_item
        price = self._machine.inventory[item]["price"]
        self._machine.inventory[item]["stock"] -= 1
        self._machine.balance -= price
        change = self._machine.balance
        self._machine.balance = 0
        self._machine.selected_item = None
        self._machine.set_state(IdleState(self._machine))
        result = f"Dispensed: {item}"
        if change > 0:
            result += f". Change: ${change:.2f}"
        return result


class VendingMachine:
    """Context — delegates behavior to current state."""

    def __init__(self):
        self.balance: float = 0
        self.selected_item: str | None = None
        self.inventory: dict = {
            "Cola":  {"price": 1.50, "stock": 3},
            "Chips": {"price": 1.00, "stock": 5},
            "Water": {"price": 1.00, "stock": 0},
        }
        self._state: State = IdleState(self)

    def set_state(self, state: State) -> None:
        self._state = state

    def insert_coin(self, amount: float) -> str:
        return self._state.insert_coin(amount)

    def select_item(self, item: str) -> str:
        return self._state.select_item(item)

    def dispense(self) -> str:
        return self._state.dispense()


# Usage
vm = VendingMachine()
print(vm.select_item("Cola"))        # Please insert a coin first
print(vm.insert_coin(1.00))          # Inserted $1.00
print(vm.insert_coin(1.00))          # Added $1.00. Balance: $2.00
print(vm.select_item("Cola"))        # Dispensed: Cola. Change: $0.50
print(vm.select_item("Chips"))       # Please insert a coin first (back to idle)
```

**When to Use:**
- Object behavior depends on its state and must change at runtime
- Operations have large conditional blocks depending on state
- State transitions are well-defined and finite
- You want state transitions to be explicit and documented

**Real-World Examples:**
- TCP connection states (Listening, Established, Closed)
- Order lifecycle (Pending, Processing, Shipped, Delivered)
- **LLD Course:** Vending Machine, Elevator System (Moving, Idle, DoorOpen), Traffic Light

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Eliminates complex conditionals | Can be overkill for few states |
| Each state is a separate class (SRP) | Increases number of classes |
| State transitions are explicit | States may need access to context internals |
| Easy to add new states (OCP) | |

---

### 16. Template Method

**Problem:** Multiple classes share the same algorithm structure but differ in specific steps — for example, data parsers that all read, parse, validate, and process data, but each format (CSV, JSON, XML) implements these steps differently. Duplicating the overall algorithm in each subclass leads to code duplication. The Template Method defines the skeleton of an algorithm in a base class and lets subclasses override specific steps without changing the algorithm's structure.

**ASCII Class Diagram:**

```
  ┌───────────────────────────┐
  │  DataParser (ABC)         │
  ├───────────────────────────┤
  │ + parse_file(path)        │ ← template method (final algorithm)
  │ - read_data(path)         │ ← concrete step (common)
  │ # parse(raw_data) {abc}   │ ← abstract step (subclass overrides)
  │ # validate(data)  {abc}   │ ← abstract step
  │ - log_result(data)        │ ← hook (optional override)
  └───────────┬───────────────┘
              │
     ┌────────┴────────┐
     │                 │
┌────┴───────┐  ┌─────┴──────┐
│ CSVParser  │  │ JSONParser │
│            │  │            │
│ + parse()  │  │ + parse()  │
│ + validate()│  │ + validate()│
└────────────┘  └────────────┘
```

**Implementation:**

```python
from abc import ABC, abstractmethod
import json
import csv
import io


class DataParser(ABC):
    """Abstract class with template method defining the parsing algorithm."""

    def parse_file(self, path: str) -> dict:
        """Template method — defines the algorithm skeleton. Do NOT override."""
        raw_data = self._read_file(path)
        parsed = self.parse(raw_data)
        self.validate(parsed)
        self.after_parse(parsed)  # hook — optional override
        return parsed

    def _read_file(self, path: str) -> str:
        """Common step — same for all parsers."""
        with open(path, "r") as f:
            return f.read()

    @abstractmethod
    def parse(self, raw_data: str) -> dict:
        """Abstract step — each format implements its own parsing."""
        pass

    @abstractmethod
    def validate(self, data: dict) -> None:
        """Abstract step — each format has its own validation rules."""
        pass

    def after_parse(self, data: dict) -> None:
        """Hook — subclasses CAN override but don't have to."""
        pass


class JSONDataParser(DataParser):
    def parse(self, raw_data: str) -> dict:
        return json.loads(raw_data)

    def validate(self, data: dict) -> None:
        if not isinstance(data, dict):
            raise ValueError("JSON root must be an object")
        if "id" not in data:
            raise ValueError("Missing required field: id")

    def after_parse(self, data: dict) -> None:
        print(f"  [JSON] Parsed {len(data)} fields")


class CSVDataParser(DataParser):
    def parse(self, raw_data: str) -> dict:
        reader = csv.DictReader(io.StringIO(raw_data))
        rows = list(reader)
        return {"rows": rows, "count": len(rows)}

    def validate(self, data: dict) -> None:
        if data["count"] == 0:
            raise ValueError("CSV file is empty")

    def after_parse(self, data: dict) -> None:
        print(f"  [CSV] Parsed {data['count']} rows")


# Usage — same algorithm, different implementations
# parser = JSONDataParser()
# result = parser.parse_file("data.json")  # reads → parses → validates → hook

# Simulating without actual files:
json_parser = JSONDataParser()
json_data = json_parser.parse('{"id": 1, "name": "Alice"}')
json_parser.validate(json_data)
json_parser.after_parse(json_data)
print(f"Result: {json_data}")
```

**When to Use:**
- Multiple classes implement the same algorithm with variations in specific steps
- You want to enforce a fixed algorithm structure while allowing customization
- Common behavior should be consolidated in one place (DRY principle)
- You want to provide hooks for optional extension points

**Real-World Examples:**
- Python's `unittest.TestCase` — setUp → test → tearDown
- Django's class-based views — get_queryset, get_context_data, etc.
- **LLD Course:** Any processing pipeline with fixed structure but variable steps

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Eliminates code duplication | Can be hard to maintain with many steps |
| Enforces algorithm structure | Subclasses are constrained by the base skeleton |
| Hook methods provide flexibility | Liskov Substitution can be violated if not careful |

---

### 17. Iterator

**Problem:** You need to traverse a collection's elements without exposing its internal representation — whether it's a list, tree, graph, or custom data structure. The client should be able to iterate uniformly regardless of the underlying structure. The Iterator pattern provides a standard way to access elements of a collection sequentially without needing to understand its internal structure.

**ASCII Class Diagram:**

```
  ┌────────────────────┐       ┌──────────────────────┐
  │  Iterable (ABC)    │       │  Iterator (ABC)       │
  ├────────────────────┤       ├──────────────────────┤
  │ + __iter__()       │──────▶│ + __next__()         │
  └────────┬───────────┘       │ + __iter__()         │
           │                   └──────────┬───────────┘
           │                              │
  ┌────────┴────────┐          ┌──────────┴───────────┐
  │ BSTCollection   │          │ BSTIterator          │
  └─────────────────┘          │ (in-order traversal) │
                               └──────────────────────┘
```

**Implementation:**

```python
from collections.abc import Iterator, Iterable
from typing import Any


class TreeNode:
    """Binary Search Tree node."""
    def __init__(self, value: int):
        self.value = value
        self.left: TreeNode | None = None
        self.right: TreeNode | None = None


class BSTInOrderIterator(Iterator):
    """Iterates BST in sorted order using an explicit stack (no recursion)."""

    def __init__(self, root: TreeNode | None):
        self._stack: list[TreeNode] = []
        self._push_left(root)

    def _push_left(self, node: TreeNode | None) -> None:
        """Push all left children onto the stack."""
        while node:
            self._stack.append(node)
            node = node.left

    def __next__(self) -> int:
        if not self._stack:
            raise StopIteration
        node = self._stack.pop()
        self._push_left(node.right)  # process right subtree next
        return node.value

    def __iter__(self) -> "BSTInOrderIterator":
        return self


class BinarySearchTree(Iterable):
    """Collection that supports in-order iteration via Python's protocol."""

    def __init__(self):
        self.root: TreeNode | None = None

    def insert(self, value: int) -> None:
        if not self.root:
            self.root = TreeNode(value)
            return
        current = self.root
        while True:
            if value < current.value:
                if current.left is None:
                    current.left = TreeNode(value)
                    return
                current = current.left
            else:
                if current.right is None:
                    current.right = TreeNode(value)
                    return
                current = current.right

    def __iter__(self) -> BSTInOrderIterator:
        return BSTInOrderIterator(self.root)


# Usage — BST works seamlessly with Python's for loop
bst = BinarySearchTree()
for val in [5, 3, 7, 1, 4, 6, 8]:
    bst.insert(val)

# Iteration yields sorted values (in-order traversal)
print(list(bst))        # [1, 3, 4, 5, 6, 7, 8]

for value in bst:
    print(value, end=" ")  # 1 3 4 5 6 7 8
```

**When to Use:**
- You need to traverse a complex data structure without exposing its internals
- You want to support multiple traversal strategies for the same collection
- You want uniform iteration across different collection types
- You need lazy evaluation (one element at a time, not loading all into memory)

**Real-World Examples:**
- Python's `__iter__`/`__next__` protocol (every for loop uses this)
- Generator functions (`yield`) are syntactic sugar for iterators
- **LLD Course:** Iterating over game boards, custom collection traversal

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Clean separation of traversal from collection | Overkill for simple lists |
| Multiple iterators on same collection simultaneously | Adds classes for simple cases |
| Lazy evaluation — memory efficient | Modifying collection during iteration is dangerous |
| Works with Python's for loop and builtins | |

---

### 18. Chain of Responsibility

**Problem:** A request needs to be handled by one of several handlers, but you don't want the sender to be coupled to a specific handler. Each handler should decide whether to process the request or pass it along. Hard-wiring the handler logic creates rigid, hard-to-extend processing pipelines. The Chain of Responsibility pattern lets you pass requests along a chain of handlers, where each handler decides to either process the request or pass it to the next handler.

**ASCII Class Diagram:**

```
  Client
    │
    ▼
  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐
  │  Handler A   │───▶│  Handler B   │───▶│  Handler C   │───▶ None
  │  (can handle │    │  (can handle │    │  (can handle │
  │   type X)    │    │   type Y)    │    │   type Z)    │
  └──────────────┘    └──────────────┘    └──────────────┘
     process or           process or           process or
     pass along           pass along           pass along
```

**Implementation:**

```python
from abc import ABC, abstractmethod
from enum import Enum


class LogLevel(Enum):
    DEBUG = 1
    INFO = 2
    WARNING = 3
    ERROR = 4
    CRITICAL = 5


class LogHandler(ABC):
    """Base handler in the chain."""

    def __init__(self, level: LogLevel):
        self._level = level
        self._next: LogHandler | None = None

    def set_next(self, handler: "LogHandler") -> "LogHandler":
        self._next = handler
        return handler  # allows chaining: a.set_next(b).set_next(c)

    def handle(self, level: LogLevel, message: str) -> None:
        if level.value >= self._level.value:
            self.write(level, message)
        if self._next:
            self._next.handle(level, message)

    @abstractmethod
    def write(self, level: LogLevel, message: str) -> None:
        pass


class ConsoleHandler(LogHandler):
    def write(self, level: LogLevel, message: str) -> None:
        print(f"[Console] {level.name}: {message}")


class FileHandler(LogHandler):
    def __init__(self, level: LogLevel, filename: str):
        super().__init__(level)
        self.filename = filename

    def write(self, level: LogLevel, message: str) -> None:
        print(f"[File:{self.filename}] {level.name}: {message}")


class AlertHandler(LogHandler):
    """Only handles ERROR and above — sends alerts."""
    def write(self, level: LogLevel, message: str) -> None:
        print(f"[ALERT! PagerDuty] {level.name}: {message}")


# --- Support ticket escalation example ---
class SupportHandler(ABC):
    def __init__(self):
        self._next: SupportHandler | None = None

    def set_next(self, handler: "SupportHandler") -> "SupportHandler":
        self._next = handler
        return handler

    def handle(self, ticket: dict) -> str:
        if self.can_handle(ticket):
            return self.process(ticket)
        elif self._next:
            return self._next.handle(ticket)
        return f"No handler available for: {ticket['issue']}"

    @abstractmethod
    def can_handle(self, ticket: dict) -> bool:
        pass

    @abstractmethod
    def process(self, ticket: dict) -> str:
        pass


class L1Support(SupportHandler):
    def can_handle(self, ticket: dict) -> bool:
        return ticket["severity"] == "low"

    def process(self, ticket: dict) -> str:
        return f"L1 resolved: {ticket['issue']}"


class L2Support(SupportHandler):
    def can_handle(self, ticket: dict) -> bool:
        return ticket["severity"] == "medium"

    def process(self, ticket: dict) -> str:
        return f"L2 resolved: {ticket['issue']}"


class L3Support(SupportHandler):
    def can_handle(self, ticket: dict) -> bool:
        return ticket["severity"] == "high"

    def process(self, ticket: dict) -> str:
        return f"L3 engineering fix: {ticket['issue']}"


# Usage — Logger chain
console = ConsoleHandler(LogLevel.DEBUG)
file_handler = FileHandler(LogLevel.WARNING, "errors.log")
alert = AlertHandler(LogLevel.ERROR)

console.set_next(file_handler).set_next(alert)

console.handle(LogLevel.DEBUG, "Variable x = 42")      # console only
console.handle(LogLevel.WARNING, "Disk 85% full")       # console + file
console.handle(LogLevel.CRITICAL, "Database down!")      # console + file + alert

# Usage — Support chain
l1 = L1Support()
l2 = L2Support()
l3 = L3Support()
l1.set_next(l2).set_next(l3)

print(l1.handle({"issue": "Password reset", "severity": "low"}))
print(l1.handle({"issue": "App crash", "severity": "medium"}))
print(l1.handle({"issue": "Data corruption", "severity": "high"}))
print(l1.handle({"issue": "Unknown", "severity": "unknown"}))
```

**When to Use:**
- Multiple objects may handle a request and the handler isn't known in advance
- You want to issue a request without specifying the receiver explicitly
- The set of handlers should be configurable dynamically
- Processing should happen in a specific order with possible short-circuiting

**Real-World Examples:**
- Web middleware (Express.js, Django middleware, Java servlet filters)
- Exception handling — try/except chains
- **LLD Course:** Request validation pipelines, approval workflows

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Decouples sender from receiver | Request might go unhandled |
| Chain can be composed dynamically | Can be hard to debug (which handler ran?) |
| Each handler focuses on one responsibility | Performance cost of traversing the chain |
| Easy to add/remove handlers | |

---

### 19. Mediator

**Problem:** When multiple objects communicate directly with each other, the connections grow as N×N, creating a tangled web of dependencies. Adding a new object requires modifying many existing objects. The Mediator pattern centralizes complex communication and control logic between related objects, reducing direct connections from N×N to N (each object only talks to the mediator).

**ASCII Class Diagram:**

```
  Without Mediator:                With Mediator:

    A ←──→ B                         A
    ↑ ╲  ╱ ↑                         │
    │  ╲╱  │                    B ───┤ Mediator ├─── C
    │  ╱╲  │                         │
    ↓ ╱  ╲ ↓                         D
    C ←──→ D
                              N objects, N connections
  N objects, N×(N-1)/2           (linear, not quadratic)
    connections
```

**Implementation:**

```python
from abc import ABC, abstractmethod
from datetime import datetime


class ChatMediator(ABC):
    """Mediator interface."""
    @abstractmethod
    def send_message(self, message: str, sender: "User") -> None:
        pass

    @abstractmethod
    def add_user(self, user: "User") -> None:
        pass


class User:
    """Colleague — communicates through the mediator, never directly."""

    def __init__(self, name: str):
        self.name = name
        self._mediator: ChatMediator | None = None
        self.inbox: list[str] = []

    def set_mediator(self, mediator: ChatMediator) -> None:
        self._mediator = mediator

    def send(self, message: str) -> None:
        print(f"{self.name} sends: {message}")
        self._mediator.send_message(message, self)

    def receive(self, message: str, from_user: str) -> None:
        entry = f"[From {from_user}]: {message}"
        self.inbox.append(entry)
        print(f"  {self.name} received: {entry}")


class ChatRoom(ChatMediator):
    """Concrete mediator — a chat room that routes messages."""

    def __init__(self, name: str):
        self.name = name
        self._users: list[User] = []

    def add_user(self, user: User) -> None:
        self._users.append(user)
        user.set_mediator(self)
        print(f"[{self.name}] {user.name} joined")

    def send_message(self, message: str, sender: User) -> None:
        """Broadcast to all users except the sender."""
        for user in self._users:
            if user != sender:
                user.receive(message, sender.name)


class AuctionMediator(ChatMediator):
    """Another mediator — auction room with bidding logic."""

    def __init__(self):
        self._users: list[User] = []
        self._highest_bid: float = 0
        self._highest_bidder: User | None = None

    def add_user(self, user: User) -> None:
        self._users.append(user)
        user.set_mediator(self)

    def send_message(self, message: str, sender: User) -> None:
        """Interpret messages as bids."""
        try:
            bid = float(message)
        except ValueError:
            sender.receive("Invalid bid format", "System")
            return

        if bid > self._highest_bid:
            self._highest_bid = bid
            self._highest_bidder = sender
            for user in self._users:
                if user != sender:
                    user.receive(
                        f"New high bid: ${bid:.2f} by {sender.name}",
                        "Auction"
                    )
            sender.receive(f"Your bid of ${bid:.2f} is the highest!", "Auction")
        else:
            sender.receive(
                f"Bid too low. Current high: ${self._highest_bid:.2f}",
                "Auction"
            )


# Usage — Chat Room
room = ChatRoom("Engineering")
alice = User("Alice")
bob = User("Bob")
charlie = User("Charlie")

room.add_user(alice)
room.add_user(bob)
room.add_user(charlie)

alice.send("Hey team!")     # Bob and Charlie receive
bob.send("Hi Alice!")       # Alice and Charlie receive
```

**When to Use:**
- Many objects communicate in complex but well-defined ways
- Reusing an object is difficult because it refers to many other objects
- You want to customize distributed behavior without subclassing
- You need to reduce N×N connections to N connections

**Real-World Examples:**
- Air traffic control — planes communicate through the tower
- Chat rooms, multiplayer game servers
- **LLD Course:** Chat System design, auction systems, event coordination

**Pros and Cons:**

| Pros | Cons |
|------|------|
| Reduces coupling between components | Mediator can become a God Object |
| Centralizes control logic | Single point of failure |
| Components are reusable independently | Can become complex if too much logic |
| Easy to add new components | |

---

## Pattern Selection Guide

### Decision Flowchart

```
START: What problem are you solving?
│
├─── "I need to CREATE objects"
│    │
│    ├── Only one instance? ────────────────── Singleton
│    ├── Unknown type at compile time? ──────── Factory Method
│    ├── Family of related objects? ─────────── Abstract Factory
│    ├── Complex construction, many params? ─── Builder
│    └── Clone existing objects? ────────────── Prototype
│
├─── "I need to COMPOSE/STRUCTURE objects"
│    │
│    ├── Incompatible interfaces? ──────────── Adapter
│    ├── Add behavior dynamically? ─────────── Decorator
│    ├── Simplify complex subsystem? ───────── Facade
│    ├── Control access to object? ─────────── Proxy
│    ├── Tree structure, uniform treatment? ── Composite
│    └── Two independent dimensions? ──────── Bridge
│
└─── "I need objects to COMMUNICATE/BEHAVE"
     │
     ├── Notify many objects of changes? ───── Observer
     ├── Swap algorithms at runtime? ──────── Strategy
     ├── Undo/redo, queue operations? ──────── Command
     ├── Behavior changes with state? ──────── State
     ├── Fixed algorithm, variable steps? ──── Template Method
     ├── Traverse without exposing internals? ─ Iterator
     ├── Pass request along a chain? ──────── Chain of Responsibility
     └── Reduce N×N to N connections? ──────── Mediator
```

### LLD Problems → Patterns Mapping

```
┌────────────────────────┬────────────────────────────────────────┐
│ LLD Problem            │ Patterns Used                          │
├────────────────────────┼────────────────────────────────────────┤
│ Parking Lot            │ Singleton, Strategy, Factory, Observer │
│ Elevator System        │ State, Strategy, Observer, Command     │
│ Vending Machine        │ State, Strategy, Singleton             │
│ BookMyShow             │ Observer, Strategy, Factory            │
│ Splitwise              │ Observer, Strategy, Command            │
│ Rate Limiter           │ Strategy, Singleton, Factory           │
│ File System            │ Composite, Iterator, Visitor           │
│ URL Shortener          │ Proxy (caching), Singleton, Factory   │
│ Chat System            │ Mediator, Observer, Command            │
│ Snake & Ladder         │ State, Strategy, Observer              │
│ Library Management     │ Observer, State, Iterator, Strategy    │
│ Traffic Light          │ State, Observer, Mediator              │
│ ATM Machine            │ State, Chain of Responsibility         │
│ Hotel Booking          │ Observer, Strategy, State, Builder     │
│ Food Delivery          │ Observer, State, Strategy, Mediator    │
│ Notification Service   │ Observer, Factory, Strategy, Decorator │
│ Logging Framework      │ Singleton, Chain of Resp., Decorator   │
│ Payment System         │ Strategy, Adapter, Factory             │
└────────────────────────┴────────────────────────────────────────┘
```

### Quick Cheat Sheet

```
"I want only one instance"                    → Singleton
"I want to hide creation logic"               → Factory Method
"I want families of related objects"           → Abstract Factory
"I want step-by-step construction"            → Builder
"I want to copy existing objects"             → Prototype
"I want to make incompatible things work"     → Adapter
"I want to add features without subclassing"  → Decorator
"I want a simple interface to complex stuff"  → Facade
"I want to control access to something"       → Proxy
"I want to treat trees uniformly"             → Composite
"I want to vary two things independently"     → Bridge
"I want to broadcast state changes"           → Observer
"I want to swap algorithms"                   → Strategy
"I want undo/redo and request objects"        → Command
"I want behavior to change with state"        → State
"I want a fixed algorithm with flexible steps"→ Template Method
"I want to traverse without exposing guts"    → Iterator
"I want a pipeline of handlers"               → Chain of Responsibility
"I want centralized communication"            → Mediator
```

---

## Anti-Patterns (What NOT to Do)

> Knowing what NOT to do is as important as knowing the patterns. These are common mistakes that feel like solutions but create worse problems.

### 1. God Object / God Class

**What it is:** A single class that knows too much or does too much — handles UI, business logic, database access, and validation all in one.

```python
# BAD — God Object
class ApplicationManager:
    def authenticate_user(self): ...
    def process_payment(self): ...
    def send_email(self): ...
    def generate_report(self): ...
    def manage_inventory(self): ...
    def handle_http_request(self): ...
    # 2000 more lines...

# GOOD — Single Responsibility
class AuthService: ...
class PaymentService: ...
class EmailService: ...
class ReportGenerator: ...
```

**Why it's harmful:** Violates SRP, impossible to test in isolation, merge conflicts in teams, one change can break everything.

### 2. Spaghetti Code

**What it is:** Code with no clear structure — tangled control flow, deeply nested ifs, goto-like jumps, functions that call each other in unpredictable ways.

**Fix:** Apply strategy pattern for conditional logic, extract methods, use state machines for complex flows.

### 3. Premature Optimization

**What it is:** Optimizing code before knowing where the bottleneck is. Adding caches, complex data structures, and micro-optimizations before profiling.

```python
# BAD — premature optimization
class UserCache:
    """Hand-rolled LRU cache with complex eviction, written on day 1."""
    # 200 lines of cache code for a feature that handles 10 users/day

# GOOD — optimize when data shows the need
from functools import lru_cache

@lru_cache(maxsize=128)
def get_user(user_id: int): ...
```

**Why it's harmful:** Wastes development time, adds complexity, often optimizes the wrong thing. "Measure, then optimize."

### 4. Copy-Paste Programming

**What it is:** Duplicating code blocks instead of extracting shared logic into functions or base classes.

**Fix:** Use Template Method for shared algorithms, Strategy for varying behavior, or simply extract functions.

### 5. Golden Hammer

**What it is:** Using a familiar pattern/tool for every problem. "When all you have is a hammer, everything looks like a nail."

```python
# BAD — using Singleton for everything because you know it
class UserServiceSingleton: ...      # Why does this need to be a singleton?
class OrderServiceSingleton: ...     # Or this?
class NotificationSingleton: ...     # Or this?

# GOOD — use patterns only where they solve a real problem
class UserService: ...               # Regular class, injected where needed
class OrderService: ...
```

**Why it's harmful:** Overcomplicates simple problems, makes code harder to understand, introduces unnecessary coupling.

### 6. Lava Flow

**What it is:** Dead code, unused variables, commented-out blocks, and deprecated methods that nobody dares remove because "it might be needed."

**Fix:** Use version control. Delete dead code. It's in git history if you ever need it.

---

## Summary

Design patterns are **tools, not goals**. Use them when they solve a real problem, not to impress in code reviews. The best code uses the simplest solution that works — sometimes that's a pattern, sometimes it's a plain function.

**Rules of thumb:**
1. Understand the problem before picking a pattern
2. Prefer composition over inheritance (most patterns do this)
3. Program to interfaces, not implementations
4. If a pattern adds complexity without solving a real problem, skip it
5. Know when to combine patterns — real systems use 3-5 patterns together

---

*Reference for Module 09 — Low Level Design. Each pattern is demonstrated in one or more LLD problems throughout the course.*
