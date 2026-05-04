# Low-Level Design: Chess Game

## 1. Requirements Clarification

**Functional Requirements:**
- 8x8 board with standard initial piece placement
- Six piece types: Pawn, Rook, Knight, Bishop, Queen, King
- Move validation per piece type with correct movement rules
- Path obstruction checking (pieces cannot jump, except Knight)
- Capture opponent's pieces by moving to their square
- Check detection: determine if a king is under attack
- Checkmate detection (basic): king in check with no legal moves
- Turn management: white and black alternate turns
- Pawn: forward 1 (or 2 from starting row), diagonal capture
- ASCII board display with unicode chess pieces

**Non-Functional Requirements:**
- O(1) piece lookup by position
- Clean separation of move validation from game logic
- Extensible for castling, en passant, promotion (not implemented here)

**Assumptions:**
- No castling, en passant, or pawn promotion in this version
- Stalemate is not detected (only checkmate)
- No time control or clock
- Two-player local game

## 2. Use Cases

| Actor   | Use Case                                   |
|---------|--------------------------------------------|
| Player  | Move a piece from one square to another    |
| Player  | View current board state                   |
| System  | Validate move legality for piece type      |
| System  | Check for path obstruction                 |
| System  | Detect check condition                     |
| System  | Detect checkmate and end game              |
| System  | Alternate turns between white and black    |

## 3. Class Diagram (ASCII)

```
+-------------------+       +-------------------+
|  Game             |1----1>|  Board            |
|-------------------|       |-------------------|
| board             |       | grid[8][8]        |
| current_turn      |       | pieces{}          |
| move_history[]    |       |-------------------|
| is_over           |       | get_piece(pos)    |
|-------------------|       | move_piece()      |
| make_move()       |       | is_path_clear()   |
| is_in_check()     |       | find_king()       |
| is_checkmate()    |       | display()         |
| play()            |       +-------------------+
+-------------------+              |
                              1    |   *
+-------------------+       +------v-----------+
| MoveStrategy(ABC) |<------| Piece (ABC)      |
|-------------------|  uses |------------------|
| get_valid_moves() |       | color: Color     |
+-------------------+       | piece_type       |
        ^                   | position: Pos    |
        |                   | has_moved: bool  |
   +----+----+----+---+     | symbol()         |
   |    |    |    |   |     | get_valid_moves()|
 Pawn Rook Knight |  King   +------------------+
 Move Move  Move  |  Move          ^
                Bishop      +------+------+----+----+----+
                Move        |Pawn  |Rook  |Knight|Bishop|Queen|King
                            +------+------+------+------+-----+----+
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `Board` manages grid state; `Game` manages rules and turns; each `Piece` knows its movement |
| **OCP** | New piece types added as new classes without modifying `Game` or `Board` |
| **LSP** | All piece subclasses substitutable for `Piece` — `get_valid_moves()` always works |
| **ISP** | `Piece` has focused interface: `symbol()`, `get_valid_moves()` |
| **DIP** | `Game` and `Board` work with abstract `Piece`, not concrete piece types |

## 5. Design Patterns

- **Strategy Pattern** -- each piece type encapsulates its own movement validation logic
- **Template Method** -- `Piece.get_valid_moves()` provides framework; subclasses implement specifics

## 6. Implementation

```python
from abc import ABC, abstractmethod
from enum import Enum
from typing import Optional


# ── Core Types ─────────────────────────────────────────

class Color(Enum):
    WHITE = "white"
    BLACK = "black"

    def opponent(self) -> "Color":
        return Color.BLACK if self == Color.WHITE else Color.WHITE


class Position:
    def __init__(self, row: int, col: int):
        self.row = row
        self.col = col

    def is_valid(self) -> bool:
        return 0 <= self.row < 8 and 0 <= self.col < 8

    def __eq__(self, other):
        return isinstance(other, Position) and self.row == other.row and self.col == other.col

    def __hash__(self):
        return hash((self.row, self.col))

    def __repr__(self):
        col_letter = chr(ord('a') + self.col)
        return f"{col_letter}{self.row + 1}"


# ── Piece Base Class ──────────────────────────────────

class Piece(ABC):
    def __init__(self, color: Color, position: Position):
        self.color = color
        self.position = position
        self.has_moved = False

    @abstractmethod
    def symbol(self) -> str:
        pass

    @abstractmethod
    def piece_name(self) -> str:
        pass

    @abstractmethod
    def get_valid_moves(self, board: "Board") -> list[Position]:
        """Return all positions this piece can move to."""
        pass

    def _slide_moves(self, board: "Board", directions: list[tuple[int, int]]) -> list[Position]:
        """Generate moves for sliding pieces (rook, bishop, queen)."""
        moves = []
        for dr, dc in directions:
            r, c = self.position.row + dr, self.position.col + dc
            while 0 <= r < 8 and 0 <= c < 8:
                target = Position(r, c)
                occupant = board.get_piece(target)
                if occupant is None:
                    moves.append(target)
                elif occupant.color != self.color:
                    moves.append(target)  # capture
                    break
                else:
                    break  # blocked by own piece
                r += dr
                c += dc
        return moves

    def __repr__(self):
        return f"{self.piece_name()}({self.color.value}, {self.position})"


# ── Concrete Pieces ────────────────────────────────────

class Pawn(Piece):
    def symbol(self) -> str:
        return "♙" if self.color == Color.WHITE else "♟"

    def piece_name(self) -> str:
        return "Pawn"

    def get_valid_moves(self, board: "Board") -> list[Position]:
        moves = []
        direction = 1 if self.color == Color.WHITE else -1
        start_row = 1 if self.color == Color.WHITE else 6

        # Forward one
        one_ahead = Position(self.position.row + direction, self.position.col)
        if one_ahead.is_valid() and board.get_piece(one_ahead) is None:
            moves.append(one_ahead)
            # Forward two from start
            if self.position.row == start_row:
                two_ahead = Position(self.position.row + 2 * direction, self.position.col)
                if two_ahead.is_valid() and board.get_piece(two_ahead) is None:
                    moves.append(two_ahead)

        # Diagonal capture
        for dc in [-1, 1]:
            diag = Position(self.position.row + direction, self.position.col + dc)
            if diag.is_valid():
                occupant = board.get_piece(diag)
                if occupant and occupant.color != self.color:
                    moves.append(diag)

        return moves


class Rook(Piece):
    def symbol(self) -> str:
        return "♖" if self.color == Color.WHITE else "♜"

    def piece_name(self) -> str:
        return "Rook"

    def get_valid_moves(self, board: "Board") -> list[Position]:
        return self._slide_moves(board, [(0, 1), (0, -1), (1, 0), (-1, 0)])


class Knight(Piece):
    def symbol(self) -> str:
        return "♘" if self.color == Color.WHITE else "♞"

    def piece_name(self) -> str:
        return "Knight"

    def get_valid_moves(self, board: "Board") -> list[Position]:
        moves = []
        offsets = [(-2, -1), (-2, 1), (-1, -2), (-1, 2),
                   (1, -2), (1, 2), (2, -1), (2, 1)]
        for dr, dc in offsets:
            target = Position(self.position.row + dr, self.position.col + dc)
            if target.is_valid():
                occupant = board.get_piece(target)
                if occupant is None or occupant.color != self.color:
                    moves.append(target)
        return moves


class Bishop(Piece):
    def symbol(self) -> str:
        return "♗" if self.color == Color.WHITE else "♝"

    def piece_name(self) -> str:
        return "Bishop"

    def get_valid_moves(self, board: "Board") -> list[Position]:
        return self._slide_moves(board, [(1, 1), (1, -1), (-1, 1), (-1, -1)])


class Queen(Piece):
    def symbol(self) -> str:
        return "♕" if self.color == Color.WHITE else "♛"

    def piece_name(self) -> str:
        return "Queen"

    def get_valid_moves(self, board: "Board") -> list[Position]:
        return self._slide_moves(board, [
            (0, 1), (0, -1), (1, 0), (-1, 0),
            (1, 1), (1, -1), (-1, 1), (-1, -1)
        ])


class King(Piece):
    def symbol(self) -> str:
        return "♔" if self.color == Color.WHITE else "♚"

    def piece_name(self) -> str:
        return "King"

    def get_valid_moves(self, board: "Board") -> list[Position]:
        moves = []
        for dr in [-1, 0, 1]:
            for dc in [-1, 0, 1]:
                if dr == 0 and dc == 0:
                    continue
                target = Position(self.position.row + dr, self.position.col + dc)
                if target.is_valid():
                    occupant = board.get_piece(target)
                    if occupant is None or occupant.color != self.color:
                        moves.append(target)
        return moves


# ── Board ──────────────────────────────────────────────

class Board:
    def __init__(self):
        self.grid: dict[Position, Piece] = {}
        self._setup_pieces()

    def _setup_pieces(self):
        """Place all 32 pieces in standard starting positions."""
        # Pawns
        for col in range(8):
            self._place(Pawn(Color.WHITE, Position(1, col)))
            self._place(Pawn(Color.BLACK, Position(6, col)))

        # Rooks
        for col in [0, 7]:
            self._place(Rook(Color.WHITE, Position(0, col)))
            self._place(Rook(Color.BLACK, Position(7, col)))

        # Knights
        for col in [1, 6]:
            self._place(Knight(Color.WHITE, Position(0, col)))
            self._place(Knight(Color.BLACK, Position(7, col)))

        # Bishops
        for col in [2, 5]:
            self._place(Bishop(Color.WHITE, Position(0, col)))
            self._place(Bishop(Color.BLACK, Position(7, col)))

        # Queens
        self._place(Queen(Color.WHITE, Position(0, 3)))
        self._place(Queen(Color.BLACK, Position(7, 3)))

        # Kings
        self._place(King(Color.WHITE, Position(0, 4)))
        self._place(King(Color.BLACK, Position(7, 4)))

    def _place(self, piece: Piece):
        self.grid[piece.position] = piece

    def get_piece(self, pos: Position) -> Optional[Piece]:
        return self.grid.get(pos)

    def get_all_pieces(self, color: Color) -> list[Piece]:
        return [p for p in self.grid.values() if p.color == color]

    def find_king(self, color: Color) -> Optional[Position]:
        for p in self.grid.values():
            if isinstance(p, King) and p.color == color:
                return p.position
        return None

    def move_piece(self, from_pos: Position, to_pos: Position) -> Optional[Piece]:
        """Move piece and return captured piece if any."""
        piece = self.grid.pop(from_pos, None)
        if piece is None:
            return None

        captured = self.grid.pop(to_pos, None)
        piece.position = to_pos
        piece.has_moved = True
        self.grid[to_pos] = piece
        return captured

    def undo_move(self, from_pos: Position, to_pos: Position,
                  captured: Optional[Piece], had_moved: bool):
        """Undo a move (used for check validation)."""
        piece = self.grid.pop(to_pos)
        piece.position = from_pos
        piece.has_moved = had_moved
        self.grid[from_pos] = piece
        if captured:
            self.grid[to_pos] = captured

    def is_under_attack(self, pos: Position, by_color: Color) -> bool:
        """Check if a position is attacked by any piece of given color."""
        for piece in self.get_all_pieces(by_color):
            if pos in piece.get_valid_moves(self):
                return True
        return False

    def display(self):
        print("\n    a   b   c   d   e   f   g   h")
        print("  +---+---+---+---+---+---+---+---+")
        for row in range(7, -1, -1):
            line = f"{row + 1} |"
            for col in range(8):
                piece = self.get_piece(Position(row, col))
                symbol = piece.symbol() if piece else " "
                line += f" {symbol} |"
            line += f" {row + 1}"
            print(line)
            print("  +---+---+---+---+---+---+---+---+")
        print("    a   b   c   d   e   f   g   h\n")


# ── Game ───────────────────────────────────────────────

class MoveRecord:
    def __init__(self, piece: Piece, from_pos: Position, to_pos: Position,
                 captured: Optional[Piece] = None):
        self.piece = piece
        self.from_pos = from_pos
        self.to_pos = to_pos
        self.captured = captured

    def __repr__(self):
        cap = f" x {self.captured.piece_name()}" if self.captured else ""
        return f"{self.piece.piece_name()} {self.from_pos}->{self.to_pos}{cap}"


class Game:
    def __init__(self):
        self.board = Board()
        self.current_turn = Color.WHITE
        self.move_history: list[MoveRecord] = []
        self.is_over = False
        self.winner: Optional[Color] = None

    def is_in_check(self, color: Color) -> bool:
        king_pos = self.board.find_king(color)
        if king_pos is None:
            return False
        return self.board.is_under_attack(king_pos, color.opponent())

    def _would_be_in_check(self, from_pos: Position, to_pos: Position, color: Color) -> bool:
        """Test if making this move would leave own king in check."""
        piece = self.board.get_piece(from_pos)
        if piece is None:
            return True
        had_moved = piece.has_moved
        captured = self.board.move_piece(from_pos, to_pos)
        in_check = self.is_in_check(color)
        self.board.undo_move(from_pos, to_pos, captured, had_moved)
        return in_check

    def get_legal_moves(self, pos: Position) -> list[Position]:
        """Get all legal moves for piece at position (filters out self-check)."""
        piece = self.board.get_piece(pos)
        if piece is None:
            return []
        valid = piece.get_valid_moves(self.board)
        return [m for m in valid if not self._would_be_in_check(pos, m, piece.color)]

    def is_checkmate(self, color: Color) -> bool:
        if not self.is_in_check(color):
            return False
        # Check if any piece of this color has a legal move
        for piece in self.board.get_all_pieces(color):
            if self.get_legal_moves(piece.position):
                return False
        return True

    def make_move(self, from_str: str, to_str: str) -> bool:
        """Make a move using algebraic notation (e.g., 'e2', 'e4')."""
        from_pos = self._parse_position(from_str)
        to_pos = self._parse_position(to_str)

        if from_pos is None or to_pos is None:
            print(f"  Invalid position: {from_str} or {to_str}")
            return False

        piece = self.board.get_piece(from_pos)
        if piece is None:
            print(f"  No piece at {from_str}")
            return False

        if piece.color != self.current_turn:
            print(f"  It's {self.current_turn.value}'s turn, not {piece.color.value}'s")
            return False

        legal_moves = self.get_legal_moves(from_pos)
        if to_pos not in legal_moves:
            print(f"  Illegal move: {piece.piece_name()} {from_str} -> {to_str}")
            return False

        captured = self.board.move_piece(from_pos, to_pos)
        record = MoveRecord(piece, from_pos, to_pos, captured)
        self.move_history.append(record)

        cap_str = f" captures {captured.piece_name()}" if captured else ""
        print(f"  {self.current_turn.value}: {piece.piece_name()} "
              f"{from_str} -> {to_str}{cap_str}")

        # Switch turn
        self.current_turn = self.current_turn.opponent()

        # Check for check/checkmate
        if self.is_checkmate(self.current_turn):
            self.is_over = True
            self.winner = self.current_turn.opponent()
            print(f"\n  CHECKMATE! {self.winner.value} wins!")
        elif self.is_in_check(self.current_turn):
            print(f"  {self.current_turn.value} is in CHECK!")

        return True

    def _parse_position(self, s: str) -> Optional[Position]:
        if len(s) != 2:
            return None
        col = ord(s[0].lower()) - ord('a')
        row = int(s[1]) - 1
        pos = Position(row, col)
        return pos if pos.is_valid() else None

    def display_move_history(self):
        print("\n  Move History:")
        for i, move in enumerate(self.move_history):
            turn = "W" if i % 2 == 0 else "B"
            move_num = i // 2 + 1
            prefix = f"  {move_num}. " if turn == "W" else "     "
            print(f"{prefix}{move}")


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    game = Game()

    print("=== Chess Game Demo ===")
    game.board.display()

    # Scholar's mate (4-move checkmate)
    print("--- Playing Scholar's Mate ---\n")

    moves = [
        ("e2", "e4"),  # White: King's pawn
        ("e7", "e5"),  # Black: King's pawn
        ("f1", "c4"),  # White: Bishop to c4
        ("b8", "c6"),  # Black: Knight to c6
        ("d1", "h5"),  # White: Queen to h5
        ("g8", "f6"),  # Black: Knight to f6 (blunder)
        ("h5", "f7"),  # White: Queen takes f7 — CHECKMATE
    ]

    for from_sq, to_sq in moves:
        game.make_move(from_sq, to_sq)
        if game.is_over:
            break

    game.board.display()
    game.display_move_history()

    # ── Demo 2: Show legal moves ──
    print("\n=== Legal Moves Demo ===")
    game2 = Game()
    print("Legal moves for white knight at b1:")
    moves = game2.get_legal_moves(Position(0, 1))
    print(f"  {[str(m) for m in moves]}")

    print("Legal moves for white pawn at e2:")
    moves = game2.get_legal_moves(Position(1, 4))
    print(f"  {[str(m) for m in moves]}")

    print("Legal moves for white king at e1 (blocked by own pieces):")
    moves = game2.get_legal_moves(Position(0, 4))
    print(f"  {[str(m) for m in moves]}")

    # ── Demo 3: Invalid move handling ──
    print("\n=== Error Handling Demo ===")
    game3 = Game()
    game3.make_move("e2", "e5")   # Pawn can't jump 3 squares
    game3.make_move("e7", "e5")   # Wrong turn (it's white's turn)
    game3.make_move("a1", "a5")   # Rook blocked by pawn
    game3.make_move("b1", "c3")   # Valid knight move
    print()
```

## 7. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Dict-based grid | O(1) lookup, sparse representation | Iteration requires filtering |
| Move-undo for check validation | Correct without board cloning | Mutates and restores state |
| No castling/en passant/promotion | Simpler, focused design | Incomplete chess rules |
| Per-piece move logic | Clean OCP, easy to extend | Each piece class needed |
| Algebraic notation input | Standard chess notation | Requires parsing |
| Basic checkmate only | Core feature covered | Stalemate, draw conditions missing |

## 8. Extensibility

- **Castling** -- add logic in `King.get_valid_moves()` checking rook position and clear path
- **En passant** -- track last pawn double-move in `Game`, check in `Pawn.get_valid_moves()`
- **Pawn promotion** -- prompt for piece type when pawn reaches 8th rank
- **Stalemate/draw** -- check no legal moves when not in check; 50-move rule, repetition
- **Move notation** -- add PGN export from `move_history`
- **AI opponent** -- add `PlayerStrategy` with minimax/alpha-beta evaluation
- **Undo/redo** -- use Command pattern wrapping each move with full undo capability
- **Network play** -- serialize moves as algebraic notation over WebSocket
