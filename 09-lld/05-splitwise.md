# Low-Level Design: Splitwise

## 1. Requirements Clarification

**Functional Requirements:**
- Users can create groups and add members
- Add expenses with different split types: equal, exact, percentage
- Track balances between every pair of users
- Simplify debts to minimize number of transactions
- Show individual user balances

**Non-Functional Requirements:**
- Consistent balance state (no money lost in rounding)
- Support large groups efficiently

**Assumptions:**
- All amounts in same currency
- No partial payments; settle full simplified debt
- Rounding handled by assigning remainder to payer

## 2. Use Cases

| Actor | Use Case                           |
|-------|------------------------------------|
| User  | Create group, add members          |
| User  | Add expense with split type        |
| User  | View balances / who owes whom      |
| User  | Settle a debt                      |
| System| Simplify debts across group        |

## 3. Class Diagram (ASCII)

```
+-------------+       +-------------+       +--------------+
|    User     |       |   Group     |1----*>|   Expense    |
|-------------|       |-------------|       |--------------|
| user_id     |       | group_id    |       | expense_id   |
| name        |       | name        |       | paid_by: User|
| email       |       | members[]   |       | amount       |
|-------------|       | expenses[]  |       | split: Split |
| get_balance |       |-------------|       | description  |
+-------------+       | add_expense |       +--------------+
                      | balances()  |              |
                      | simplify()  |              v
                      +-------------+       +--------------+
                                            | Split (ABC)  |
                                            |--------------|
                                            | get_shares() |
                                            +--------------+
                                               ^  ^  ^
                                    +----------+  |  +----------+
                                    |             |             |
                              +-----+---+ +------+----+ +------+------+
                              |EqualSplit| |ExactSplit | |PercentSplit |
                              +---------+ +-----------+ +-------------+
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `Split` computes shares; `Group` tracks balances; `DebtSimplifier` optimizes |
| **OCP** | New split types added by subclassing `Split` |
| **LSP** | All `Split` subclasses return valid share mappings |
| **DIP** | `Expense` depends on abstract `Split`, not concrete types |

## 5. Design Patterns

- **Strategy Pattern** -- split calculation strategies
- **Observer Pattern** -- notify users on new expenses (extensible)

## 6. Implementation

```python
import uuid
from abc import ABC, abstractmethod
from collections import defaultdict
from dataclasses import dataclass, field
from typing import Optional
import heapq


# ── User ───────────────────────────────────────────────

@dataclass
class User:
    user_id: str
    name: str
    email: str = ""

    def __hash__(self):
        return hash(self.user_id)

    def __eq__(self, other):
        return isinstance(other, User) and self.user_id == other.user_id


# ── Split Strategies ──────────────────────────────────

class Split(ABC):
    @abstractmethod
    def get_shares(self, amount: float, participants: list[User]) -> dict[User, float]:
        """Return how much each participant owes."""
        pass


class EqualSplit(Split):
    def get_shares(self, amount: float, participants: list[User]) -> dict[User, float]:
        n = len(participants)
        per_person = round(amount / n, 2)
        shares = {p: per_person for p in participants}
        # Fix rounding: assign remainder to first participant
        remainder = round(amount - per_person * n, 2)
        if remainder != 0:
            first = participants[0]
            shares[first] = round(shares[first] + remainder, 2)
        return shares


class ExactSplit(Split):
    def __init__(self, exact_amounts: dict[str, float]):
        """exact_amounts: {user_id: amount}"""
        self.exact_amounts = exact_amounts

    def get_shares(self, amount: float, participants: list[User]) -> dict[User, float]:
        shares = {}
        for p in participants:
            shares[p] = self.exact_amounts.get(p.user_id, 0.0)
        total = sum(shares.values())
        if round(total, 2) != round(amount, 2):
            raise ValueError(f"Exact amounts {total} don't sum to {amount}")
        return shares


class PercentSplit(Split):
    def __init__(self, percentages: dict[str, float]):
        """percentages: {user_id: percent}"""
        self.percentages = percentages

    def get_shares(self, amount: float, participants: list[User]) -> dict[User, float]:
        total_pct = sum(self.percentages.get(p.user_id, 0) for p in participants)
        if round(total_pct, 2) != 100.0:
            raise ValueError(f"Percentages sum to {total_pct}, not 100")
        return {p: round(amount * self.percentages.get(p.user_id, 0) / 100, 2)
                for p in participants}


# ── Expense ────────────────────────────────────────────

class Expense:
    def __init__(self, paid_by: User, amount: float, participants: list[User],
                 split: Split, description: str = ""):
        self.expense_id = str(uuid.uuid4())[:8]
        self.paid_by = paid_by
        self.amount = amount
        self.participants = participants
        self.split = split
        self.description = description
        self.shares = split.get_shares(amount, participants)


# ── Debt Simplification ───────────────────────────────

class DebtSimplifier:
    """Minimize number of transactions using greedy algorithm.
    
    Algorithm:
    1. Compute net balance for each user (positive = owed, negative = owes)
    2. Use max-heap for creditors and min-heap for debtors
    3. Match largest creditor with largest debtor repeatedly
    """

    @staticmethod
    def simplify(balances: dict[User, float]) -> list[tuple[User, User, float]]:
        # net_balance: positive means others owe this user
        creditors = []  # max-heap (negate for max)
        debtors = []    # min-heap

        for user, balance in balances.items():
            if balance > 0.01:
                heapq.heappush(creditors, (-balance, user.user_id, user))
            elif balance < -0.01:
                heapq.heappush(debtors, (balance, user.user_id, user))

        transactions = []
        while creditors and debtors:
            credit_amt, _, creditor = heapq.heappop(creditors)
            debt_amt, _, debtor = heapq.heappop(debtors)
            credit_amt = -credit_amt  # un-negate

            settle = min(credit_amt, -debt_amt)
            transactions.append((debtor, creditor, round(settle, 2)))

            remaining_credit = round(credit_amt - settle, 2)
            remaining_debt = round(-debt_amt - settle, 2)

            if remaining_credit > 0.01:
                heapq.heappush(creditors, (-remaining_credit, creditor.user_id, creditor))
            if remaining_debt > 0.01:
                heapq.heappush(debtors, (-remaining_debt, debtor.user_id, debtor))

        return transactions


# ── Group ──────────────────────────────────────────────

class Group:
    def __init__(self, name: str):
        self.group_id = str(uuid.uuid4())[:8]
        self.name = name
        self.members: list[User] = []
        self.expenses: list[Expense] = []

    def add_member(self, user: User):
        if user not in self.members:
            self.members.append(user)

    def add_expense(self, paid_by: User, amount: float, participants: list[User],
                    split: Split, description: str = "") -> Expense:
        expense = Expense(paid_by, amount, participants, split, description)
        self.expenses.append(expense)
        return expense

    def get_balances(self) -> dict[User, float]:
        """Net balance per user. Positive = is owed money, negative = owes money."""
        balances: dict[User, float] = defaultdict(float)
        for exp in self.expenses:
            balances[exp.paid_by] += exp.amount
            for user, share in exp.shares.items():
                balances[user] -= share
        return dict(balances)

    def get_pairwise_balances(self) -> dict[tuple[User, User], float]:
        """How much each user owes each other user."""
        owes: dict[tuple[User, User], float] = defaultdict(float)
        for exp in self.expenses:
            for user, share in exp.shares.items():
                if user != exp.paid_by:
                    owes[(user, exp.paid_by)] += share
        # Net out
        result = {}
        seen = set()
        for (a, b), amt in owes.items():
            if (b, a) in seen:
                continue
            seen.add((a, b))
            reverse = owes.get((b, a), 0)
            net = round(amt - reverse, 2)
            if net > 0:
                result[(a, b)] = net
            elif net < 0:
                result[(b, a)] = -net
        return result

    def simplify_debts(self) -> list[tuple[User, User, float]]:
        return DebtSimplifier.simplify(self.get_balances())


# ── Splitwise App ─────────────────────────────────────

class SplitwiseApp:
    def __init__(self):
        self.users: dict[str, User] = {}
        self.groups: dict[str, Group] = {}

    def create_user(self, name: str, email: str = "") -> User:
        user = User(str(uuid.uuid4())[:8], name, email)
        self.users[user.user_id] = user
        return user

    def create_group(self, name: str, members: list[User]) -> Group:
        group = Group(name)
        for m in members:
            group.add_member(m)
        self.groups[group.group_id] = group
        return group


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    app = SplitwiseApp()
    alice = app.create_user("Alice")
    bob = app.create_user("Bob")
    charlie = app.create_user("Charlie")
    diana = app.create_user("Diana")

    group = app.create_group("Trip", [alice, bob, charlie, diana])

    # Alice pays $400 dinner, split equally
    group.add_expense(alice, 400, [alice, bob, charlie, diana], EqualSplit(), "Dinner")

    # Bob pays $200 cab, split equally
    group.add_expense(bob, 200, [alice, bob, charlie, diana], EqualSplit(), "Cab")

    # Charlie pays $120, exact split
    exact = ExactSplit({alice.user_id: 20, bob.user_id: 50, charlie.user_id: 30, diana.user_id: 20})
    group.add_expense(charlie, 120, [alice, bob, charlie, diana], exact, "Groceries")

    print("=== Net Balances ===")
    for user, bal in group.get_balances().items():
        status = "is owed" if bal > 0 else "owes"
        print(f"  {user.name}: {status} ${abs(bal):.2f}")

    print("\n=== Simplified Debts ===")
    for debtor, creditor, amount in group.simplify_debts():
        print(f"  {debtor.name} pays {creditor.name}: ${amount:.2f}")
```

## 7. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Greedy simplification | O(n log n), simple | Not always globally optimal (NP-hard) |
| Per-expense share calc | Immutable history | Recompute balances from scratch |
| Rounding to first user | Deterministic | Slightly unfair to that user |
| In-memory storage | Fast | No persistence |

## 8. Extensibility

- **Recurring expenses** -- schedule with cron-like repetition
- **Multi-currency** -- add exchange rate conversion in `Split`
- **Payment integration** -- settle debts via UPI/Venmo
- **Activity feed** -- observer pattern for expense notifications
- **Expense categories** -- tag-based analytics and summaries
