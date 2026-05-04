# Low-Level Design: Snake and Ladder Game

## 1. Requirements Clarification

**Functional Requirements:**
- Board with 100 positions (1-100)
- Configurable snakes (head → tail, moves player down) and ladders (bottom → top, moves player up)
- Support 2-4 players with turn-based play
- Dice rolling: configurable 1 or 2 dice (each 1-6)
- Automatic movement after dice roll
- Win detection: first player to reach or exceed position 100 wins
- Game state tracking: current positions, turn history

**Non-Functional Requirements:**
- Validate no snake/ladder conflicts (no overlap at same position)
- Extensible for different board sizes and dice strategies
- Clean separation of game logic from I/O

**Assumptions:**
- No stacking restriction: multiple players can occupy same cell
- If a player lands on a snake head, they slide down immediately
- If a player lands on a ladder bottom, they climb up immediately
- Exact landing not required to win (>= 100 wins)

## 2. Use Cases

| Actor   | Use Case                                    |
|---------|---------------------------------------------|
| Player  | Roll dice and move on the board             |
| Player  | View current board state                    |
| System  | Apply snake/ladder after landing            |
| System  | Detect winner and end game                  |
| System  | Manage turn rotation among players          |
| Admin   | Configure board with snakes and ladders     |

## 3. Class Diagram (ASCII)

```
+------------------+       +------------------+       +------------------+
|  Game            |1----1>|  Board           |1----*>|  BoardEntity     |
|------------------|       |------------------|       |------------------|
| board            |       | size             |       | start            |
| players[]        |       | snakes{}         |       | end              |
| dice             |       | ladders{}        |       | type: EntityType |
| current_turn     |       |------------------|       +------------------+
| is_finished      |       | get_new_position()|             ^
| observers[]      |       | has_snake()       |             |
|------------------|       | has_ladder()      |      +------+------+
| start()          |       | display()         |      | Snake|Ladder|
| play_turn()      |       +------------------+      +------+------+
| add_observer()   |
+------------------+       +------------------+       +------------------+
        |                  |  Player          |       |  DiceStrategy    |
        +-------1----*---->|------------------|       |  (ABC)           |
        |                  | name             |       |------------------|
        |                  | position         |       | roll() -> int    |
        |                  | move_history[]   |       +------------------+
        |                  +------------------+              ^
        |                                              +-----+-----+
        +-------1----1--->+------------------+         |           |
                          | GameObserver(ABC)|   SingleDie   TwoDice
                          |------------------|
                          | on_move()        |
                          | on_snake()       |
                          | on_ladder()      |
                          | on_win()         |
                          +------------------+
                                 ^
                                 |
                          +------------------+
                          | ConsoleObserver  |
                          +------------------+
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `Board` manages layout and entities; `Game` manages turns and rules; `DiceStrategy` handles rolling |
| **OCP** | New dice strategies (weighted, loaded) added without modifying `Game` |
| **LSP** | `SingleDie` and `TwoDice` are fully substitutable for `DiceStrategy` |
| **ISP** | `GameObserver` has focused callbacks per event type |
| **DIP** | `Game` depends on abstract `DiceStrategy` and `GameObserver`, not concrete classes |

## 5. Design Patterns

- **Strategy Pattern** -- pluggable dice rolling strategies (`SingleDie`, `TwoDice`)
- **Observer Pattern** -- game events (move, snake, ladder, win) broadcast to observers
- **Builder Pattern** -- `BoardBuilder` for fluent board configuration

## 6. Implementation

```python
import random
from abc import ABC, abstractmethod
from enum import Enum
from typing import Optional


# ── Enums ──────────────────────────────────────────────

class EntityType(Enum):
    SNAKE = "snake"
    LADDER = "ladder"


# ── Board Entities ─────────────────────────────────────

class BoardEntity:
    def __init__(self, start: int, end: int, entity_type: EntityType):
        self.start = start
        self.end = end
        self.entity_type = entity_type

    def __repr__(self):
        return f"{self.entity_type.value}({self.start}->{self.end})"


# ── Dice Strategy ─────────────────────────────────────

class DiceStrategy(ABC):
    @abstractmethod
    def roll(self) -> int:
        pass

    @abstractmethod
    def description(self) -> str:
        pass


class SingleDie(DiceStrategy):
    def roll(self) -> int:
        return random.randint(1, 6)

    def description(self) -> str:
        return "1d6"


class TwoDice(DiceStrategy):
    def roll(self) -> int:
        return random.randint(1, 6) + random.randint(1, 6)

    def description(self) -> str:
        return "2d6"


# ── Player ─────────────────────────────────────────────

class Player:
    def __init__(self, name: str):
        self.name = name
        self.position = 0  # 0 means not on board yet
        self.move_history: list[tuple[int, int]] = []  # (from, to)

    def move_to(self, new_position: int):
        self.move_history.append((self.position, new_position))
        self.position = new_position

    def __repr__(self):
        return f"Player({self.name}, pos={self.position})"


# ── Observer ───────────────────────────────────────────

class GameObserver(ABC):
    @abstractmethod
    def on_move(self, player: Player, dice_value: int, old_pos: int, new_pos: int):
        pass

    @abstractmethod
    def on_snake(self, player: Player, from_pos: int, to_pos: int):
        pass

    @abstractmethod
    def on_ladder(self, player: Player, from_pos: int, to_pos: int):
        pass

    @abstractmethod
    def on_win(self, player: Player, total_turns: int):
        pass


class ConsoleObserver(GameObserver):
    def on_move(self, player: Player, dice_value: int, old_pos: int, new_pos: int):
        print(f"  {player.name} rolled {dice_value}: {old_pos} -> {new_pos}")

    def on_snake(self, player: Player, from_pos: int, to_pos: int):
        print(f"  🐍 Snake! {player.name} slides from {from_pos} down to {to_pos}")

    def on_ladder(self, player: Player, from_pos: int, to_pos: int):
        print(f"  🪜 Ladder! {player.name} climbs from {from_pos} up to {to_pos}")

    def on_win(self, player: Player, total_turns: int):
        print(f"\n  🏆 {player.name} WINS after {total_turns} turns!")


# ── Board ──────────────────────────────────────────────

class Board:
    def __init__(self, size: int = 100):
        self.size = size
        self.snakes: dict[int, BoardEntity] = {}
        self.ladders: dict[int, BoardEntity] = {}

    def add_snake(self, head: int, tail: int):
        if head <= tail:
            raise ValueError(f"Snake head ({head}) must be above tail ({tail})")
        if head in self.ladders or head in self.snakes:
            raise ValueError(f"Position {head} already occupied")
        self.snakes[head] = BoardEntity(head, tail, EntityType.SNAKE)

    def add_ladder(self, bottom: int, top: int):
        if bottom >= top:
            raise ValueError(f"Ladder bottom ({bottom}) must be below top ({top})")
        if bottom in self.snakes or bottom in self.ladders:
            raise ValueError(f"Position {bottom} already occupied")
        self.ladders[bottom] = BoardEntity(bottom, top, EntityType.LADDER)

    def get_new_position(self, position: int) -> tuple[int, Optional[BoardEntity]]:
        """Returns (final_position, entity_hit_or_none)."""
        if position in self.snakes:
            return self.snakes[position].end, self.snakes[position]
        if position in self.ladders:
            return self.ladders[position].end, self.ladders[position]
        return position, None

    def display(self, players: list[Player]):
        """ASCII board display with player positions."""
        player_positions: dict[int, list[str]] = {}
        for p in players:
            player_positions.setdefault(p.position, []).append(p.name[0])

        print("\n" + "=" * 60)
        print("  SNAKE AND LADDER BOARD")
        print("=" * 60)
        for row in range(self.size // 10, 0, -1):
            if row % 2 == 0:
                cols = range((row - 1) * 10 + 1, row * 10 + 1)
            else:
                cols = range(row * 10, (row - 1) * 10, -1)
            line = "|"
            for cell in cols:
                marker = ""
                if cell in self.snakes:
                    marker = "S"
                elif cell in self.ladders:
                    marker = "L"
                if cell in player_positions:
                    marker = ",".join(player_positions[cell])
                line += f"{cell:>3}{marker:<2}|"
            print(line)
        print("=" * 60)

        print("  Snakes:", ", ".join(f"{s.start}->{s.end}" for s in self.snakes.values()))
        print("  Ladders:", ", ".join(f"{l.start}->{l.end}" for l in self.ladders.values()))
        print()


# ── Board Builder ──────────────────────────────────────

class BoardBuilder:
    def __init__(self, size: int = 100):
        self._board = Board(size)

    def with_snake(self, head: int, tail: int) -> "BoardBuilder":
        self._board.add_snake(head, tail)
        return self

    def with_ladder(self, bottom: int, top: int) -> "BoardBuilder":
        self._board.add_ladder(bottom, top)
        return self

    def build(self) -> Board:
        return self._board


# ── Game ───────────────────────────────────────────────

class Game:
    def __init__(self, board: Board, players: list[Player], dice: DiceStrategy):
        if not (2 <= len(players) <= 4):
            raise ValueError("Game requires 2-4 players")
        self.board = board
        self.players = players
        self.dice = dice
        self.current_turn = 0
        self.total_turns = 0
        self.is_finished = False
        self.winner: Optional[Player] = None
        self._observers: list[GameObserver] = []

    def add_observer(self, observer: GameObserver):
        self._observers.append(observer)

    def _notify_move(self, player: Player, dice_val: int, old: int, new: int):
        for obs in self._observers:
            obs.on_move(player, dice_val, old, new)

    def _notify_snake(self, player: Player, from_pos: int, to_pos: int):
        for obs in self._observers:
            obs.on_snake(player, from_pos, to_pos)

    def _notify_ladder(self, player: Player, from_pos: int, to_pos: int):
        for obs in self._observers:
            obs.on_ladder(player, from_pos, to_pos)

    def _notify_win(self, player: Player):
        for obs in self._observers:
            obs.on_win(player, self.total_turns)

    def play_turn(self) -> bool:
        """Play one turn. Returns True if game continues, False if over."""
        if self.is_finished:
            return False

        player = self.players[self.current_turn]
        dice_value = self.dice.roll()
        old_position = player.position
        new_position = old_position + dice_value

        if new_position >= self.board.size:
            new_position = self.board.size
            player.move_to(new_position)
            self._notify_move(player, dice_value, old_position, new_position)
            self.is_finished = True
            self.winner = player
            self._notify_win(player)
            return False

        player.move_to(new_position)
        self._notify_move(player, dice_value, old_position, new_position)

        # Check for snake or ladder
        final_position, entity = self.board.get_new_position(new_position)
        if entity is not None:
            if entity.entity_type == EntityType.SNAKE:
                self._notify_snake(player, new_position, final_position)
            else:
                self._notify_ladder(player, new_position, final_position)
            player.move_to(final_position)

        self.total_turns += 1
        self.current_turn = (self.current_turn + 1) % len(self.players)
        return True

    def play_full_game(self, max_turns: int = 1000):
        """Play until someone wins or max_turns reached."""
        print(f"\nStarting game with {len(self.players)} players, dice: {self.dice.description()}")
        self.board.display(self.players)

        while self.play_turn() and self.total_turns < max_turns:
            pass

        if not self.is_finished:
            print(f"\nGame ended after {max_turns} turns with no winner.")
        else:
            self.board.display(self.players)

        self._print_summary()

    def _print_summary(self):
        print("\n--- Game Summary ---")
        for p in self.players:
            print(f"  {p.name}: final position = {p.position}, moves = {len(p.move_history)}")
        if self.winner:
            print(f"  Winner: {self.winner.name}")
        print()


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    random.seed(42)

    # Build board with snakes and ladders
    board = (
        BoardBuilder()
        .with_snake(99, 10)
        .with_snake(87, 24)
        .with_snake(64, 19)
        .with_snake(52, 11)
        .with_snake(36, 6)
        .with_ladder(2, 38)
        .with_ladder(7, 14)
        .with_ladder(15, 46)
        .with_ladder(28, 84)
        .with_ladder(51, 67)
        .with_ladder(71, 91)
        .build()
    )

    # Create players
    players = [Player("Alice"), Player("Bob"), Player("Charlie")]

    # Strategy: single die
    game = Game(board, players, SingleDie())
    game.add_observer(ConsoleObserver())
    game.play_full_game(max_turns=200)

    # --- Second demo with two dice ---
    print("\n" + "=" * 60)
    print("  REMATCH WITH TWO DICE")
    print("=" * 60)

    board2 = (
        BoardBuilder()
        .with_snake(95, 30)
        .with_snake(78, 12)
        .with_snake(55, 3)
        .with_ladder(5, 45)
        .with_ladder(22, 68)
        .with_ladder(41, 79)
        .with_ladder(60, 92)
        .build()
    )

    players2 = [Player("Dave"), Player("Eve")]
    game2 = Game(board2, players2, TwoDice())
    game2.add_observer(ConsoleObserver())
    game2.play_full_game(max_turns=150)
```

## 7. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Position >= 100 wins | Simpler, fewer stuck turns | Less traditional than exact-100 rule |
| Observer for events | Decouples game logic from display | Slight overhead for small games |
| Builder for board | Fluent, readable configuration | Extra class for simple setup |
| No stacking limit | Simpler position tracking | Less realistic |
| Random seed in demo | Reproducible output | Must remove for real play |

## 8. Extensibility

- **Custom win rules** -- strategy for exact-100 (bounce back) vs. >= 100
- **Power-ups** -- add new `BoardEntity` types (e.g., double-turn, shield from snakes)
- **Multiplayer online** -- swap `ConsoleObserver` for network event broadcaster
- **Board variations** -- change `Board.size` for 8x8, 12x12 boards
- **Persistence** -- serialize `Game` state (positions, turn, entities) for save/load
- **AI players** -- add `PlayerStrategy` to auto-play with decision logic
