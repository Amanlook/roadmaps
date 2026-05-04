# Low-Level Design: Vending Machine

## 1. Requirements Clarification

**Functional Requirements:**
- Product inventory with configurable prices and quantities
- Accept coins: 1, 5, 10, 25 denomination units
- Insert money, select product, dispense product, return change
- State machine: Idle → HasMoney → Dispensing → ReturningChange
- Change calculation using greedy algorithm
- Cancel transaction and refund inserted money at any point

**Non-Functional Requirements:**
- Thread-safe inventory and money operations
- Correct change every time (or reject if exact change not possible)
- Extensible for new payment methods (card, UPI)
- Clear error messages for all failure scenarios

**Assumptions:**
- Machine has a finite coin inventory for making change
- One transaction at a time (single user)
- Products identified by a slot code (e.g., A1, A2, B1)
- No partial dispense: full product or nothing

## 2. Use Cases

| Actor    | Use Case                                    |
|----------|---------------------------------------------|
| Customer | Insert coins into machine                   |
| Customer | Select a product by slot code               |
| Customer | Cancel transaction and get refund            |
| System   | Validate sufficient funds for selection      |
| System   | Dispense product and calculate change        |
| System   | Handle out-of-stock and insufficient funds   |
| Admin    | Restock products                            |
| Admin    | Refill coin inventory                       |

## 3. State Machine Diagram (ASCII)

```
                    insert coin
            ┌──────────────────────┐
            │                      │
            v       insert coin    │
     +──────────+  ──────────> +───────────+
     │   IDLE   │              │ HAS_MONEY │◄──┐
     +──────────+  <────────── +───────────+   │
            ^       cancel/        │           │
            │       refund         │ select    │ insert coin
            │                      │ product   │
            │                      v           │
            │              +───────────+       │
            │              │DISPENSING │───────►│
            │              +───────────+  insufficient
            │                      │      funds
            │                      │ success
            │                      v
            │              +───────────────+
            └──────────────│RETURNING_CHANGE│
                           +───────────────+

  Error states (handled in-place, no transition):
    - OUT_OF_STOCK: product unavailable
    - NO_CHANGE: machine cannot make change
```

## 4. Class Diagram (ASCII)

```
+-------------------+       +-------------------+
|  VendingMachine   |1----1>|  State (ABC)      |
|-------------------|       |-------------------|
| inventory         |       | insert_coin()     |
| coin_inventory    |       | select_product()  |
| current_state     |       | dispense()        |
| inserted_amount   |       | cancel()          |
|-------------------|       +-------------------+
| insert_coin()     |              ^
| select_product()  |       +------+------+------+--------+
| cancel()          |       |      |      |               |
| restock()         |    Idle  HasMoney Dispensing  ReturningChange
+-------------------+
        |
        +----1----*---->+-------------------+
                        |  Product          |
                        |-------------------|
                        | slot_code         |
                        | name              |
                        | price             |
                        | quantity          |
                        +-------------------+
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | Each `State` class handles behavior for one machine state; `VendingMachine` manages inventory only |
| **OCP** | New states added as new classes without modifying existing state logic |
| **LSP** | All state subclasses are substitutable for the abstract `State` |
| **ISP** | `State` interface has only the actions relevant to user interaction |
| **DIP** | `VendingMachine` depends on abstract `State`, not concrete state classes |

## 5. Design Patterns

- **State Pattern** -- each machine state is a class; transitions handled by state objects
- **Singleton Pattern** -- single vending machine instance per physical machine

## 6. Implementation

```python
from abc import ABC, abstractmethod
from enum import Enum
from typing import Optional


# ── Coin Denominations ─────────────────────────────────

class Coin(Enum):
    PENNY = 1
    NICKEL = 5
    DIME = 10
    QUARTER = 25


# ── Product ────────────────────────────────────────────

class Product:
    def __init__(self, slot_code: str, name: str, price: int, quantity: int):
        self.slot_code = slot_code
        self.name = name
        self.price = price  # in smallest denomination units
        self.quantity = quantity

    def is_available(self) -> bool:
        return self.quantity > 0

    def dispense_one(self):
        if self.quantity <= 0:
            raise RuntimeError(f"{self.name} is out of stock")
        self.quantity -= 1

    def __repr__(self):
        return f"[{self.slot_code}] {self.name} (price={self.price}, qty={self.quantity})"


# ── State Interface ────────────────────────────────────

class State(ABC):
    def __init__(self, machine: "VendingMachine"):
        self.machine = machine

    @abstractmethod
    def insert_coin(self, coin: Coin) -> str:
        pass

    @abstractmethod
    def select_product(self, slot_code: str) -> str:
        pass

    @abstractmethod
    def dispense(self) -> str:
        pass

    @abstractmethod
    def cancel(self) -> str:
        pass

    @abstractmethod
    def state_name(self) -> str:
        pass


# ── Concrete States ────────────────────────────────────

class IdleState(State):
    def insert_coin(self, coin: Coin) -> str:
        self.machine.inserted_amount += coin.value
        self.machine.inserted_coins.append(coin)
        self.machine.set_state(HasMoneyState(self.machine))
        return f"Inserted {coin.name} ({coin.value}). Balance: {self.machine.inserted_amount}"

    def select_product(self, slot_code: str) -> str:
        return "Please insert coins first."

    def dispense(self) -> str:
        return "Insert coins and select a product first."

    def cancel(self) -> str:
        return "No transaction to cancel."

    def state_name(self) -> str:
        return "IDLE"


class HasMoneyState(State):
    def insert_coin(self, coin: Coin) -> str:
        self.machine.inserted_amount += coin.value
        self.machine.inserted_coins.append(coin)
        return f"Inserted {coin.name} ({coin.value}). Balance: {self.machine.inserted_amount}"

    def select_product(self, slot_code: str) -> str:
        product = self.machine.get_product(slot_code)
        if product is None:
            return f"Invalid slot: {slot_code}"

        if not product.is_available():
            return f"{product.name} is out of stock."

        if self.machine.inserted_amount < product.price:
            diff = product.price - self.machine.inserted_amount
            return (f"Insufficient funds. {product.name} costs {product.price}, "
                    f"you have {self.machine.inserted_amount}. Insert {diff} more.")

        self.machine.selected_product = product
        self.machine.set_state(DispensingState(self.machine))
        return self.machine.current_state.dispense()

    def dispense(self) -> str:
        return "Select a product first."

    def cancel(self) -> str:
        refund = self.machine.inserted_amount
        coins = self.machine.inserted_coins[:]
        self.machine._reset_transaction()
        self.machine.set_state(IdleState(self.machine))
        return f"Transaction cancelled. Refunded: {refund} ({[c.name for c in coins]})"

    def state_name(self) -> str:
        return "HAS_MONEY"


class DispensingState(State):
    def insert_coin(self, coin: Coin) -> str:
        return "Please wait, dispensing product..."

    def select_product(self, slot_code: str) -> str:
        return "Please wait, dispensing product..."

    def dispense(self) -> str:
        product = self.machine.selected_product
        if product is None:
            self.machine.set_state(IdleState(self.machine))
            return "Error: no product selected."

        change_amount = self.machine.inserted_amount - product.price
        change_coins = self.machine._calculate_change(change_amount)

        if change_coins is None and change_amount > 0:
            # Cannot make change — refund and go back
            refund = self.machine.inserted_amount
            self.machine._reset_transaction()
            self.machine.set_state(IdleState(self.machine))
            return (f"Cannot make change for {change_amount}. "
                    f"Transaction cancelled. Refunded: {refund}")

        # Dispense product
        product.dispense_one()
        self.machine.coin_inventory.setdefault(Coin.QUARTER, 0)  # ensure key exists

        # Add inserted coins to machine inventory
        for c in self.machine.inserted_coins:
            self.machine.coin_inventory[c] = self.machine.coin_inventory.get(c, 0) + 1

        # Remove change coins from inventory
        if change_coins:
            for c in change_coins:
                self.machine.coin_inventory[c] -= 1

        result = f"Dispensed: {product.name}"
        if change_amount > 0 and change_coins:
            result += f" | Change: {change_amount} ({[c.name for c in change_coins]})"
        elif change_amount == 0:
            result += " | Exact amount, no change."

        self.machine.set_state(ReturningChangeState(self.machine))
        self.machine._reset_transaction()
        self.machine.set_state(IdleState(self.machine))
        return result

    def cancel(self) -> str:
        return "Cannot cancel during dispensing."

    def state_name(self) -> str:
        return "DISPENSING"


class ReturningChangeState(State):
    def insert_coin(self, coin: Coin) -> str:
        return "Returning change, please wait..."

    def select_product(self, slot_code: str) -> str:
        return "Returning change, please wait..."

    def dispense(self) -> str:
        return "Returning change, please wait..."

    def cancel(self) -> str:
        return "Returning change, please wait..."

    def state_name(self) -> str:
        return "RETURNING_CHANGE"


# ── Vending Machine ───────────────────────────────────

class VendingMachine:
    def __init__(self):
        self.products: dict[str, Product] = {}
        self.coin_inventory: dict[Coin, int] = {
            Coin.PENNY: 50,
            Coin.NICKEL: 30,
            Coin.DIME: 30,
            Coin.QUARTER: 20,
        }
        self.inserted_amount: int = 0
        self.inserted_coins: list[Coin] = []
        self.selected_product: Optional[Product] = None
        self.current_state: State = IdleState(self)
        self._state_log: list[str] = []

    def set_state(self, state: State):
        self._state_log.append(f"{self.current_state.state_name()} -> {state.state_name()}")
        self.current_state = state

    def get_product(self, slot_code: str) -> Optional[Product]:
        return self.products.get(slot_code.upper())

    def add_product(self, slot_code: str, name: str, price: int, quantity: int):
        self.products[slot_code.upper()] = Product(slot_code.upper(), name, price, quantity)

    def restock(self, slot_code: str, quantity: int):
        product = self.products.get(slot_code.upper())
        if product:
            product.quantity += quantity
            print(f"  Restocked {product.name}: +{quantity} (total: {product.quantity})")

    def refill_coins(self, coin: Coin, count: int):
        self.coin_inventory[coin] = self.coin_inventory.get(coin, 0) + count

    def _calculate_change(self, amount: int) -> Optional[list[Coin]]:
        """Greedy change calculation. Returns list of coins or None if impossible."""
        if amount == 0:
            return []

        change_coins: list[Coin] = []
        remaining = amount
        # Sort coins by value descending (greedy)
        sorted_coins = sorted(Coin, key=lambda c: c.value, reverse=True)

        temp_inventory = dict(self.coin_inventory)

        for coin in sorted_coins:
            while remaining >= coin.value and temp_inventory.get(coin, 0) > 0:
                change_coins.append(coin)
                remaining -= coin.value
                temp_inventory[coin] -= 1

        if remaining != 0:
            return None  # Cannot make exact change
        return change_coins

    def _reset_transaction(self):
        self.inserted_amount = 0
        self.inserted_coins = []
        self.selected_product = None

    # ── Public Interface (delegates to state) ──────

    def insert_coin(self, coin: Coin) -> str:
        return self.current_state.insert_coin(coin)

    def select_product(self, slot_code: str) -> str:
        return self.current_state.select_product(slot_code)

    def cancel(self) -> str:
        return self.current_state.cancel()

    # ── Display ────────────────────────────────────

    def display_products(self):
        print(f"\n  {'Slot':<6} {'Product':<20} {'Price':>6} {'Stock':>6}")
        print(f"  {'-'*6} {'-'*20} {'-'*6} {'-'*6}")
        for p in self.products.values():
            status = f"{p.quantity}" if p.quantity > 0 else "EMPTY"
            print(f"  {p.slot_code:<6} {p.name:<20} {p.price:>6} {status:>6}")
        print()

    def display_state(self):
        print(f"  State: {self.current_state.state_name()} | "
              f"Balance: {self.inserted_amount}")

    def display_transitions(self):
        print("  State transitions:")
        for t in self._state_log:
            print(f"    {t}")
        print()


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    vm = VendingMachine()

    # Stock the machine
    print("=== Setting up Vending Machine ===")
    vm.add_product("A1", "Cola", 50, 3)
    vm.add_product("A2", "Pepsi", 45, 2)
    vm.add_product("B1", "Chips", 75, 1)
    vm.add_product("B2", "Candy Bar", 30, 5)
    vm.add_product("C1", "Water", 25, 10)
    vm.display_products()

    # ── Scenario 1: Successful purchase with change ──
    print("=== Scenario 1: Buy Cola (price=50) with 75 inserted ===")
    vm.display_state()
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    vm.display_state()
    print(f"  {vm.select_product('A1')}")
    vm.display_state()
    print()

    # ── Scenario 2: Exact amount ──
    print("=== Scenario 2: Buy Water (price=25) exact amount ===")
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.select_product('C1')}")
    print()

    # ── Scenario 3: Insufficient funds ──
    print("=== Scenario 3: Insufficient funds for Chips (price=75) ===")
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.select_product('B1')}")
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.select_product('B1')}")
    print()

    # ── Scenario 4: Cancel transaction ──
    print("=== Scenario 4: Cancel transaction ===")
    print(f"  {vm.insert_coin(Coin.DIME)}")
    print(f"  {vm.insert_coin(Coin.NICKEL)}")
    vm.display_state()
    print(f"  {vm.cancel()}")
    vm.display_state()
    print()

    # ── Scenario 5: Out of stock ──
    print("=== Scenario 5: Out of stock ===")
    # Buy the last Chips
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.select_product('B1')}")
    # Try again
    print(f"  {vm.insert_coin(Coin.QUARTER)}")
    print(f"  {vm.select_product('B1')}")
    print(f"  {vm.cancel()}")
    print()

    # ── Scenario 6: No product selected in idle ──
    print("=== Scenario 6: Edge cases ===")
    print(f"  {vm.select_product('A1')}")
    print(f"  {vm.cancel()}")
    print()

    # Final state
    vm.display_products()
    vm.display_transitions()
```

## 7. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| State pattern | Clean separation of behavior per state | More classes for simple machine |
| Greedy change algorithm | Simple O(n) by denominations | May fail when DP solution exists (rare with standard coins) |
| Coin enum | Type-safe, limited denominations | Cannot add new coins without code change |
| Single transaction model | Simple, no concurrency needed | Cannot serve multiple users |
| In-memory coin inventory | Fast | Lost on restart |

## 8. Extensibility

- **Card/digital payment** -- add `PaymentMethod` strategy alongside coin insertion
- **New coin types** -- extend `Coin` enum (e.g., 50-cent, dollar)
- **Admin panel** -- add `AdminState` for restocking and cash collection
- **DP change algorithm** -- replace greedy with dynamic programming for edge cases
- **Persistence** -- save inventory and coin state to file/database
- **Multiple product selection** -- extend to support shopping cart before dispensing
- **Audit logging** -- observer on state transitions for transaction records
