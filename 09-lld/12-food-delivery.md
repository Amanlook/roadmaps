# Low-Level Design: Food Delivery Order System

## 1. Requirements Clarification

**Functional Requirements:**
- Order lifecycle management: placed → accepted → preparing → ready → picked_up → delivered
- Restaurant can accept/reject orders and update preparation status
- Assign nearest available delivery agent to an order
- Customers, restaurants, and delivery agents receive real-time status updates
- Menu management per restaurant with item availability
- Delivery fee calculation based on distance, demand, weather
- Order history for customers

**Non-Functional Requirements:**
- O(1) order status lookup
- State transitions validated (no skipping states)
- Extensible for new order states and delivery fee strategies
- Clean separation: domain logic, notifications, fee calculation

**Assumptions:**
- Single-city operation (no cross-city routing)
- No real-time GPS tracking (simplified location as coordinates)
- Payment is abstracted (not implemented here)
- No restaurant search/discovery

## 2. Use Cases

| Actor          | Use Case                                        |
|----------------|-------------------------------------------------|
| Customer       | Place order from restaurant menu                |
| Customer       | Track order status in real-time                 |
| Restaurant     | Accept or reject incoming order                 |
| Restaurant     | Update order: preparing → ready                 |
| Delivery Agent | Accept delivery assignment                      |
| Delivery Agent | Update: picked_up → delivered                   |
| System         | Assign nearest available delivery agent         |
| System         | Calculate delivery fee                          |
| System         | Notify observers on status change               |

## 3. Class Diagram (ASCII)

```
+--------------------+        +--------------------+
| OrderManager       |1------*| Order              |
|--------------------|        |--------------------|
| orders{}           |        | order_id           |
| restaurants{}      |        | customer           |
| agents{}           |        | restaurant         |
| fee_strategy       |        | items[]            |
|--------------------|        | state: OrderState  |
| place_order()      |        | delivery_agent     |
| assign_agent()     |        | delivery_fee       |
| transition()       |        | total              |
| get_order()        |        | timestamps{}       |
+--------------------+        | observers[]        |
                              |--------------------|
                              | add_observer()     |
                              | notify_observers() |
                              | transition_to()    |
                              +--------+-----------+
                                       |
                                       | has-a
                                       ▼
                              +--------------------+
                              | OrderState (ABC)   |
                              |--------------------|
                              | handle()           |
                              | next_states()      |
                              +--------------------+
                                       ^
                    +------+------+----+----+------+--------+
                    |      |      |         |      |        |
                 Placed Accepted Preparing Ready PickedUp Delivered
                  State  State   State     State  State    State

+--------------------+    +--------------------+    +--------------------+
| Customer           |    | Restaurant         |    | DeliveryAgent      |
|--------------------|    |--------------------|    |--------------------|
| customer_id        |    | restaurant_id      |    | agent_id           |
| name               |    | name               |    | name               |
| address            |    | address            |    | location           |
| phone              |    | menu: Menu         |    | is_available       |
+--------------------+    | is_open            |    | current_order      |
                          |--------------------|    |--------------------|
                          | add_item()         |    | assign_order()     |
                          | remove_item()      |    | complete_delivery()|
                          | get_available()    |    | distance_to()      |
                          +--------+-----------+    +--------------------+
                                   |
                                   ▼
                          +--------------------+    +--------------------+
                          | Menu               |    | MenuItem           |
                          |--------------------|    |--------------------|
                          | items{}            |    | item_id            |
                          |--------------------|    | name               |
                          | add_item()         |    | price              |
                          | get_available()    |    | is_available       |
                          +--------------------+    | category           |
                                                    +--------------------+

+--------------------+    +--------------------+
| DeliveryFee        |    | OrderObserver(ABC) |
| Strategy (ABC)     |    |--------------------|
|--------------------|    | on_status_change() |
| calculate()        |    +--------------------+
+--------------------+           ^
        ^                   +----+--------+
   +----+----+----+         |             |
   |         |    |    CustomerNotifier  RestaurantNotifier
FlatFee  Distance Surge                  AgentNotifier
Strategy Strategy Strategy
```

## 4. State Machine Diagram

```
                    place_order()
                         │
                         ▼
                   ┌──────────┐
                   │  PLACED  │
                   └────┬─────┘
                        │ restaurant accepts
                        ▼
                   ┌──────────┐         restaurant rejects
                   │ ACCEPTED │ ─────────────────────────────► CANCELLED
                   └────┬─────┘
                        │ restaurant starts cooking
                        ▼
                   ┌───────────┐
                   │ PREPARING │
                   └────┬──────┘
                        │ food is ready
                        ▼
                   ┌──────────┐
                   │  READY   │
                   └────┬─────┘
                        │ agent picks up
                        ▼
                   ┌───────────┐
                   │ PICKED_UP │
                   └────┬──────┘
                        │ agent delivers
                        ▼
                   ┌───────────┐
                   │ DELIVERED │ (terminal)
                   └───────────┘

Valid transitions:
  PLACED    → ACCEPTED, CANCELLED
  ACCEPTED  → PREPARING, CANCELLED
  PREPARING → READY
  READY     → PICKED_UP
  PICKED_UP → DELIVERED
  DELIVERED → (none — terminal)
  CANCELLED → (none — terminal)
```

## 5. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `Order` manages state; `OrderManager` orchestrates; each `OrderState` handles its own transitions; `DeliveryFeeStrategy` computes fees |
| **OCP** | New states (e.g., `RETURNING`) added as new classes without modifying existing states. New fee strategies added without modifying `OrderManager` |
| **LSP** | All `OrderState` subclasses substitutable — `handle()` works uniformly |
| **ISP** | `OrderObserver` has single method `on_status_change()`. Strategies have single `calculate()` |
| **DIP** | `OrderManager` depends on abstract `DeliveryFeeStrategy`, not concrete implementations. `Order` depends on abstract `OrderState` |

## 6. Design Patterns

- **State Pattern** — each order state encapsulates valid transitions and behavior
- **Strategy Pattern** — delivery fee calculation is interchangeable (flat, distance, surge)
- **Observer Pattern** — customers, restaurants, agents notified on state changes
- **Factory** — `OrderState` creation from state name string

## 7. Implementation

```python
from abc import ABC, abstractmethod
from enum import Enum
from typing import Optional
from datetime import datetime
import math
import uuid


# ── Core Types ─────────────────────────────────────────

class Location:
    def __init__(self, lat: float, lng: float):
        self.lat = lat
        self.lng = lng

    def distance_to(self, other: "Location") -> float:
        """Euclidean distance in km (simplified)."""
        dlat = (self.lat - other.lat) * 111  # ~111 km per degree latitude
        dlng = (self.lng - other.lng) * 111 * math.cos(math.radians(self.lat))
        return math.sqrt(dlat ** 2 + dlng ** 2)

    def __repr__(self):
        return f"({self.lat:.4f}, {self.lng:.4f})"


class StatusName(Enum):
    PLACED = "placed"
    ACCEPTED = "accepted"
    PREPARING = "preparing"
    READY = "ready"
    PICKED_UP = "picked_up"
    DELIVERED = "delivered"
    CANCELLED = "cancelled"


# ── Menu & Items ───────────────────────────────────────

class MenuItem:
    def __init__(self, item_id: str, name: str, price: float,
                 category: str = "main", is_available: bool = True):
        self.item_id = item_id
        self.name = name
        self.price = price
        self.category = category
        self.is_available = is_available

    def __repr__(self):
        status = "✓" if self.is_available else "✗"
        return f"{self.name} (${self.price:.2f}) [{status}]"


class Menu:
    def __init__(self):
        self.items: dict[str, MenuItem] = {}

    def add_item(self, item: MenuItem):
        self.items[item.item_id] = item

    def remove_item(self, item_id: str):
        self.items.pop(item_id, None)

    def get_available_items(self) -> list[MenuItem]:
        return [item for item in self.items.values() if item.is_available]

    def get_item(self, item_id: str) -> Optional[MenuItem]:
        return self.items.get(item_id)

    def display(self):
        print("  Menu:")
        for item in self.items.values():
            print(f"    {item}")


# ── Actors ─────────────────────────────────────────────

class Customer:
    def __init__(self, customer_id: str, name: str, address: Location, phone: str):
        self.customer_id = customer_id
        self.name = name
        self.address = address
        self.phone = phone

    def __repr__(self):
        return f"Customer({self.name})"


class Restaurant:
    def __init__(self, restaurant_id: str, name: str, address: Location):
        self.restaurant_id = restaurant_id
        self.name = name
        self.address = address
        self.menu = Menu()
        self.is_open = True

    def add_menu_item(self, item: MenuItem):
        self.menu.add_item(item)

    def get_available_items(self) -> list[MenuItem]:
        return self.menu.get_available_items()

    def __repr__(self):
        status = "OPEN" if self.is_open else "CLOSED"
        return f"Restaurant({self.name}, {status})"


class DeliveryAgent:
    def __init__(self, agent_id: str, name: str, location: Location):
        self.agent_id = agent_id
        self.name = name
        self.location = location
        self.is_available = True
        self.current_order: Optional[str] = None

    def assign_order(self, order_id: str):
        self.is_available = False
        self.current_order = order_id

    def complete_delivery(self):
        self.is_available = True
        self.current_order = None

    def distance_to(self, location: Location) -> float:
        return self.location.distance_to(location)

    def __repr__(self):
        status = "available" if self.is_available else f"on delivery ({self.current_order})"
        return f"Agent({self.name}, {status})"


# ── Observer Pattern ───────────────────────────────────

class OrderObserver(ABC):
    @abstractmethod
    def on_status_change(self, order_id: str, old_status: str,
                         new_status: str, details: str):
        pass


class CustomerNotifier(OrderObserver):
    def __init__(self, customer: Customer):
        self.customer = customer

    def on_status_change(self, order_id: str, old_status: str,
                         new_status: str, details: str):
        print(f"    [SMS → {self.customer.name}] Order {order_id[:8]}: "
              f"{old_status} → {new_status}. {details}")


class RestaurantNotifier(OrderObserver):
    def __init__(self, restaurant: Restaurant):
        self.restaurant = restaurant

    def on_status_change(self, order_id: str, old_status: str,
                         new_status: str, details: str):
        print(f"    [Dashboard → {self.restaurant.name}] Order {order_id[:8]}: "
              f"{old_status} → {new_status}. {details}")


class AgentNotifier(OrderObserver):
    def __init__(self, agent: DeliveryAgent):
        self.agent = agent

    def on_status_change(self, order_id: str, old_status: str,
                         new_status: str, details: str):
        print(f"    [Push → Agent {self.agent.name}] Order {order_id[:8]}: "
              f"{old_status} → {new_status}. {details}")


# ── Strategy Pattern: Delivery Fee ────────────────────

class DeliveryFeeStrategy(ABC):
    @abstractmethod
    def calculate(self, distance_km: float, order_total: float) -> float:
        pass

    @abstractmethod
    def name(self) -> str:
        pass


class FlatFeeStrategy(DeliveryFeeStrategy):
    def __init__(self, flat_fee: float = 2.99):
        self.flat_fee = flat_fee

    def calculate(self, distance_km: float, order_total: float) -> float:
        return self.flat_fee

    def name(self) -> str:
        return f"Flat (${self.flat_fee:.2f})"


class DistanceBasedStrategy(DeliveryFeeStrategy):
    def __init__(self, base_fee: float = 1.99, per_km: float = 0.50):
        self.base_fee = base_fee
        self.per_km = per_km

    def calculate(self, distance_km: float, order_total: float) -> float:
        return round(self.base_fee + self.per_km * distance_km, 2)

    def name(self) -> str:
        return f"Distance (${self.base_fee:.2f} + ${self.per_km:.2f}/km)"


class SurgePricingStrategy(DeliveryFeeStrategy):
    def __init__(self, base_fee: float = 1.99, per_km: float = 0.50,
                 surge_multiplier: float = 2.0):
        self.base_fee = base_fee
        self.per_km = per_km
        self.surge_multiplier = surge_multiplier

    def calculate(self, distance_km: float, order_total: float) -> float:
        base = self.base_fee + self.per_km * distance_km
        return round(base * self.surge_multiplier, 2)

    def name(self) -> str:
        return f"Surge ({self.surge_multiplier}x)"


# ── State Pattern: Order States ────────────────────────

class OrderState(ABC):
    @abstractmethod
    def status_name(self) -> StatusName:
        pass

    @abstractmethod
    def handle(self, order: "Order", action: str, **kwargs) -> bool:
        """Process an action in this state. Return True if state changed."""
        pass

    @abstractmethod
    def next_states(self) -> list[StatusName]:
        """Return list of valid next states from this state."""
        pass

    def __repr__(self):
        return self.status_name().value


class PlacedState(OrderState):
    def status_name(self) -> StatusName:
        return StatusName.PLACED

    def next_states(self) -> list[StatusName]:
        return [StatusName.ACCEPTED, StatusName.CANCELLED]

    def handle(self, order: "Order", action: str, **kwargs) -> bool:
        if action == "accept":
            order.transition_to(AcceptedState())
            return True
        elif action == "reject" or action == "cancel":
            order.transition_to(CancelledState())
            return True
        print(f"    Invalid action '{action}' in PLACED state")
        return False


class AcceptedState(OrderState):
    def status_name(self) -> StatusName:
        return StatusName.ACCEPTED

    def next_states(self) -> list[StatusName]:
        return [StatusName.PREPARING, StatusName.CANCELLED]

    def handle(self, order: "Order", action: str, **kwargs) -> bool:
        if action == "start_preparing":
            order.transition_to(PreparingState())
            return True
        elif action == "cancel":
            order.transition_to(CancelledState())
            return True
        print(f"    Invalid action '{action}' in ACCEPTED state")
        return False


class PreparingState(OrderState):
    def status_name(self) -> StatusName:
        return StatusName.PREPARING

    def next_states(self) -> list[StatusName]:
        return [StatusName.READY]

    def handle(self, order: "Order", action: str, **kwargs) -> bool:
        if action == "mark_ready":
            order.transition_to(ReadyState())
            return True
        print(f"    Invalid action '{action}' in PREPARING state")
        return False


class ReadyState(OrderState):
    def status_name(self) -> StatusName:
        return StatusName.READY

    def next_states(self) -> list[StatusName]:
        return [StatusName.PICKED_UP]

    def handle(self, order: "Order", action: str, **kwargs) -> bool:
        if action == "pick_up":
            order.transition_to(PickedUpState())
            return True
        print(f"    Invalid action '{action}' in READY state")
        return False


class PickedUpState(OrderState):
    def status_name(self) -> StatusName:
        return StatusName.PICKED_UP

    def next_states(self) -> list[StatusName]:
        return [StatusName.DELIVERED]

    def handle(self, order: "Order", action: str, **kwargs) -> bool:
        if action == "deliver":
            order.transition_to(DeliveredState())
            return True
        print(f"    Invalid action '{action}' in PICKED_UP state")
        return False


class DeliveredState(OrderState):
    def status_name(self) -> StatusName:
        return StatusName.DELIVERED

    def next_states(self) -> list[StatusName]:
        return []

    def handle(self, order: "Order", action: str, **kwargs) -> bool:
        print(f"    Order is already DELIVERED. No further transitions.")
        return False


class CancelledState(OrderState):
    def status_name(self) -> StatusName:
        return StatusName.CANCELLED

    def next_states(self) -> list[StatusName]:
        return []

    def handle(self, order: "Order", action: str, **kwargs) -> bool:
        print(f"    Order is CANCELLED. No further transitions.")
        return False


# ── Order ──────────────────────────────────────────────

class OrderItem:
    def __init__(self, menu_item: MenuItem, quantity: int):
        self.menu_item = menu_item
        self.quantity = quantity
        self.subtotal = menu_item.price * quantity

    def __repr__(self):
        return f"{self.menu_item.name} x{self.quantity} = ${self.subtotal:.2f}"


class Order:
    def __init__(self, order_id: str, customer: Customer,
                 restaurant: Restaurant, items: list[OrderItem],
                 delivery_fee: float):
        self.order_id = order_id
        self.customer = customer
        self.restaurant = restaurant
        self.items = items
        self.delivery_fee = delivery_fee
        self.delivery_agent: Optional[DeliveryAgent] = None
        self.state: OrderState = PlacedState()
        self.timestamps: dict[str, datetime] = {
            StatusName.PLACED.value: datetime.now()
        }
        self.observers: list[OrderObserver] = []

        # Calculate total
        self.items_total = sum(item.subtotal for item in items)
        self.total = self.items_total + self.delivery_fee

    def add_observer(self, observer: OrderObserver):
        self.observers.append(observer)

    def notify_observers(self, old_status: str, new_status: str, details: str = ""):
        for observer in self.observers:
            observer.on_status_change(self.order_id, old_status, new_status, details)

    def transition_to(self, new_state: OrderState):
        old_name = self.state.status_name().value
        new_name = new_state.status_name().value
        self.state = new_state
        self.timestamps[new_name] = datetime.now()
        self.notify_observers(old_name, new_name,
                              f"Order updated at {datetime.now().strftime('%H:%M:%S')}")

    def process_action(self, action: str, **kwargs) -> bool:
        return self.state.handle(self, action, **kwargs)

    def assign_agent(self, agent: DeliveryAgent):
        self.delivery_agent = agent
        agent.assign_order(self.order_id)
        if not any(isinstance(o, AgentNotifier) and o.agent == agent
                   for o in self.observers):
            self.add_observer(AgentNotifier(agent))

    def display(self):
        print(f"\n  Order: {self.order_id[:8]}...")
        print(f"  Status: {self.state.status_name().value.upper()}")
        print(f"  Customer: {self.customer.name}")
        print(f"  Restaurant: {self.restaurant.name}")
        print(f"  Items:")
        for item in self.items:
            print(f"    - {item}")
        print(f"  Items total: ${self.items_total:.2f}")
        print(f"  Delivery fee: ${self.delivery_fee:.2f}")
        print(f"  Total: ${self.total:.2f}")
        if self.delivery_agent:
            print(f"  Delivery agent: {self.delivery_agent.name}")
        print(f"  Timeline:")
        for status, ts in self.timestamps.items():
            print(f"    {status}: {ts.strftime('%H:%M:%S')}")


# ── Order Manager ──────────────────────────────────────

class OrderManager:
    def __init__(self, fee_strategy: DeliveryFeeStrategy):
        self.orders: dict[str, Order] = {}
        self.restaurants: dict[str, Restaurant] = {}
        self.agents: dict[str, DeliveryAgent] = {}
        self.fee_strategy = fee_strategy

    def register_restaurant(self, restaurant: Restaurant):
        self.restaurants[restaurant.restaurant_id] = restaurant

    def register_agent(self, agent: DeliveryAgent):
        self.agents[agent.agent_id] = agent

    def set_fee_strategy(self, strategy: DeliveryFeeStrategy):
        self.fee_strategy = strategy
        print(f"  Fee strategy changed to: {strategy.name()}")

    def place_order(self, customer: Customer, restaurant_id: str,
                    item_quantities: dict[str, int]) -> Optional[Order]:
        """Place a new order. item_quantities = {item_id: quantity}."""
        restaurant = self.restaurants.get(restaurant_id)
        if not restaurant:
            print(f"  Restaurant {restaurant_id} not found")
            return None

        if not restaurant.is_open:
            print(f"  {restaurant.name} is currently closed")
            return None

        # Build order items
        order_items = []
        for item_id, qty in item_quantities.items():
            menu_item = restaurant.menu.get_item(item_id)
            if not menu_item:
                print(f"  Item {item_id} not found in menu")
                return None
            if not menu_item.is_available:
                print(f"  {menu_item.name} is unavailable")
                return None
            order_items.append(OrderItem(menu_item, qty))

        # Calculate delivery fee
        distance = customer.address.distance_to(restaurant.address)
        items_total = sum(oi.subtotal for oi in order_items)
        delivery_fee = self.fee_strategy.calculate(distance, items_total)

        # Create order
        order_id = str(uuid.uuid4())
        order = Order(order_id, customer, restaurant, order_items, delivery_fee)

        # Attach observers
        order.add_observer(CustomerNotifier(customer))
        order.add_observer(RestaurantNotifier(restaurant))

        self.orders[order_id] = order

        print(f"\n  Order placed! ID: {order_id[:8]}...")
        print(f"  Distance: {distance:.1f} km | Fee strategy: {self.fee_strategy.name()}")
        print(f"  Delivery fee: ${delivery_fee:.2f} | Total: ${order.total:.2f}")

        return order

    def find_nearest_agent(self, restaurant: Restaurant) -> Optional[DeliveryAgent]:
        """Find nearest available delivery agent to the restaurant."""
        available = [a for a in self.agents.values() if a.is_available]
        if not available:
            return None
        return min(available, key=lambda a: a.distance_to(restaurant.address))

    def assign_agent_to_order(self, order_id: str) -> bool:
        """Auto-assign nearest available agent to order."""
        order = self.orders.get(order_id)
        if not order:
            print(f"  Order {order_id[:8]} not found")
            return False

        agent = self.find_nearest_agent(order.restaurant)
        if not agent:
            print(f"  No available delivery agents")
            return False

        order.assign_agent(agent)
        distance = agent.distance_to(order.restaurant.address)
        print(f"  Assigned agent {agent.name} (distance: {distance:.1f} km)")
        return True

    def transition_order(self, order_id: str, action: str) -> bool:
        """Transition order state via action."""
        order = self.orders.get(order_id)
        if not order:
            print(f"  Order {order_id[:8]} not found")
            return False

        print(f"\n  Action: '{action}' on order {order_id[:8]}...")
        result = order.process_action(action)

        # Auto-complete agent delivery on DELIVERED
        if (result and order.state.status_name() == StatusName.DELIVERED
                and order.delivery_agent):
            order.delivery_agent.complete_delivery()

        return result

    def get_order(self, order_id: str) -> Optional[Order]:
        return self.orders.get(order_id)


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    print("=" * 60)
    print("  FOOD DELIVERY ORDER SYSTEM DEMO")
    print("=" * 60)

    # Setup
    manager = OrderManager(fee_strategy=DistanceBasedStrategy())

    # Create restaurant with menu
    restaurant = Restaurant("r1", "Pizza Palace", Location(12.9716, 77.5946))
    restaurant.add_menu_item(MenuItem("m1", "Margherita Pizza", 12.99, "pizza"))
    restaurant.add_menu_item(MenuItem("m2", "Pepperoni Pizza", 14.99, "pizza"))
    restaurant.add_menu_item(MenuItem("m3", "Garlic Bread", 4.99, "sides"))
    restaurant.add_menu_item(MenuItem("m4", "Coke", 1.99, "drinks"))
    manager.register_restaurant(restaurant)

    # Create delivery agents
    agent1 = DeliveryAgent("a1", "Ravi", Location(12.9700, 77.5900))
    agent2 = DeliveryAgent("a2", "Priya", Location(12.9800, 77.6000))
    agent3 = DeliveryAgent("a3", "Amit", Location(12.9600, 77.5800))
    manager.register_agent(agent1)
    manager.register_agent(agent2)
    manager.register_agent(agent3)

    # Create customer
    customer = Customer("c1", "Alice", Location(12.9650, 77.5850), "+91-9876543210")

    # ── Demo 1: Full order lifecycle ──
    print("\n--- Demo 1: Full Order Lifecycle ---")

    restaurant.menu.display()

    order = manager.place_order(customer, "r1", {"m1": 2, "m3": 1, "m4": 2})
    if order:
        order_id = order.order_id

        # Restaurant accepts
        manager.transition_order(order_id, "accept")

        # Assign delivery agent
        manager.assign_agent_to_order(order_id)

        # Restaurant starts preparing
        manager.transition_order(order_id, "start_preparing")

        # Food ready
        manager.transition_order(order_id, "mark_ready")

        # Agent picks up
        manager.transition_order(order_id, "pick_up")

        # Agent delivers
        manager.transition_order(order_id, "deliver")

        # Display final order
        order.display()

    # ── Demo 2: Order rejection ──
    print("\n\n--- Demo 2: Order Rejection ---")
    order2 = manager.place_order(customer, "r1", {"m2": 1})
    if order2:
        manager.transition_order(order2.order_id, "reject")
        print(f"  Final status: {order2.state.status_name().value.upper()}")

    # ── Demo 3: Invalid state transitions ──
    print("\n\n--- Demo 3: Invalid Transitions ---")
    order3 = manager.place_order(customer, "r1", {"m1": 1})
    if order3:
        # Try to skip to "mark_ready" from PLACED (invalid)
        manager.transition_order(order3.order_id, "mark_ready")
        # Try to deliver from PLACED (invalid)
        manager.transition_order(order3.order_id, "deliver")

    # ── Demo 4: Strategy pattern - change fee strategy ──
    print("\n\n--- Demo 4: Fee Strategies ---")

    strategies = [
        FlatFeeStrategy(2.99),
        DistanceBasedStrategy(1.99, 0.50),
        SurgePricingStrategy(1.99, 0.50, 2.5),
    ]

    for strategy in strategies:
        manager.set_fee_strategy(strategy)
        order = manager.place_order(customer, "r1", {"m1": 1})

    # ── Demo 5: Agent assignment (nearest) ──
    print("\n\n--- Demo 5: Nearest Agent Assignment ---")
    print(f"  Restaurant location: {restaurant.address}")
    for agent in [agent1, agent2, agent3]:
        d = agent.distance_to(restaurant.address)
        print(f"  {agent.name}: {agent.location}, distance: {d:.2f} km, "
              f"available: {agent.is_available}")

    # Reset agent availability
    agent1.complete_delivery()
    agent2.complete_delivery()
    agent3.complete_delivery()

    manager.set_fee_strategy(FlatFeeStrategy())
    order5 = manager.place_order(customer, "r1", {"m1": 1})
    if order5:
        manager.assign_agent_to_order(order5.order_id)
    print()
```

## 8. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| State pattern for order lifecycle | Type-safe transitions; impossible to skip states | More classes than simple enum + if/else |
| Strategy pattern for delivery fees | Easy to add/swap fee logic at runtime | Slight indirection for simple fee rules |
| Observer for notifications | Decoupled notification logic; easy to add channels | Observers must be managed (add/remove) |
| UUID for order IDs | Globally unique, no coordination needed | Larger than integer IDs |
| In-memory nearest-agent search | Simple O(N) scan of agents | Doesn't scale to 100K agents (need spatial index) |
| Separate OrderItem from MenuItem | Order preserves price at order time (snapshot) | Slight duplication |

## 9. Extensibility

- **New states** — add `ReturnedState`, `RefundedState` as new `OrderState` subclasses
- **Rating system** — add `RatingObserver` that prompts for rating after DELIVERED
- **Real-time tracking** — add periodic location updates from agent; attach to WebSocket
- **Spatial index for agents** — replace linear scan with geohash or k-d tree for O(log N) nearest
- **Payment integration** — add `PaymentService` called during `place_order`
- **Order scheduling** — add `ScheduledState` before `PlacedState` with a future timestamp
- **Multi-restaurant orders** — split into sub-orders per restaurant; each follows its own state machine
