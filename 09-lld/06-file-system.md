# Low-Level Design: In-Memory File System

## 1. Requirements Clarification

**Functional Requirements:**
- `mkdir(path)` -- create directory (and all intermediate dirs)
- `ls(path)` -- list contents of directory, or return file name
- `add_content(path, content)` -- append content to a file (create if needed)
- `read_content(path)` -- return content of a file
- `rm(path)` -- remove file or directory
- `find(path, name)` -- search for files/dirs by name

**Non-Functional Requirements:**
- O(depth) for path traversal operations
- Support arbitrary nesting depth

**Assumptions:**
- Paths are Unix-style with `/` separator
- Root is always `/`
- No permissions or ownership model

## 2. Use Cases

| Actor | Use Case                        |
|-------|---------------------------------|
| User  | Create nested directories       |
| User  | Write/read file content         |
| User  | List directory contents         |
| User  | Delete files or directories     |
| User  | Search for files by name        |

## 3. Class Diagram (ASCII)

```
+-------------------+
|   FileSystemNode  | (ABC)          <<Composite Pattern>>
|-------------------|
| name: str         |
| is_file() -> bool |
+-------------------+
        ^   ^
        |   |
+-------+   +----------+
|                      |
+-----------+   +----------------+
|   File    |   |   Directory    |
|-----------|   |----------------|
| content   |   | children: dict |
|-----------|   |----------------|
| append()  |   | add_child()    |
| read()    |   | remove_child() |
+-----------+   | get_child()    |
                | list()         |
                +----------------+

+--------------------+
|   FileSystem       |
|--------------------|
| root: Directory    |
|--------------------|
| mkdir(path)        |
| ls(path)           |
| add_content(p, c)  |
| read_content(p)    |
| rm(path)           |
| find(path, name)   |
+--------------------+
```

## 4. OOP & SOLID Principles

| Principle | Application |
|-----------|-------------|
| **SRP** | `File` manages content; `Directory` manages children; `FileSystem` handles path resolution |
| **OCP** | New node types (symlinks) extend `FileSystemNode` without modifying existing code |
| **LSP** | `File` and `Directory` both usable as `FileSystemNode` |
| **ISP** | `FileSystemNode` has minimal interface; file/dir specifics in subclasses |

## 5. Design Patterns

- **Composite Pattern** -- `File` and `Directory` share common interface; directories contain children
- **Iterator Pattern** -- `find` traverses tree recursively

## 6. Implementation

```python
from abc import ABC, abstractmethod
from typing import Optional


# ── Composite Pattern: Node hierarchy ─────────────────

class FileSystemNode(ABC):
    def __init__(self, name: str):
        self.name = name

    @abstractmethod
    def is_file(self) -> bool:
        pass

    @abstractmethod
    def size(self) -> int:
        pass


class File(FileSystemNode):
    def __init__(self, name: str):
        super().__init__(name)
        self.content = ""

    def is_file(self) -> bool:
        return True

    def append(self, text: str):
        self.content += text

    def read(self) -> str:
        return self.content

    def size(self) -> int:
        return len(self.content)


class Directory(FileSystemNode):
    def __init__(self, name: str):
        super().__init__(name)
        self.children: dict[str, FileSystemNode] = {}

    def is_file(self) -> bool:
        return False

    def add_child(self, node: FileSystemNode):
        self.children[node.name] = node

    def remove_child(self, name: str) -> Optional[FileSystemNode]:
        return self.children.pop(name, None)

    def get_child(self, name: str) -> Optional[FileSystemNode]:
        return self.children.get(name)

    def list_contents(self) -> list[str]:
        return sorted(self.children.keys())

    def size(self) -> int:
        return sum(c.size() for c in self.children.values())


# ── File System ────────────────────────────────────────

class FileSystem:
    def __init__(self):
        self.root = Directory("")

    def _parse_path(self, path: str) -> list[str]:
        """Split path into components, filtering empty strings."""
        return [p for p in path.split("/") if p]

    def _traverse(self, parts: list[str], create_dirs: bool = False) -> Optional[FileSystemNode]:
        """Walk the tree following path parts. Optionally create missing directories."""
        node: FileSystemNode = self.root
        for part in parts:
            if isinstance(node, File):
                return None  # can't traverse into a file
            dir_node: Directory = node
            child = dir_node.get_child(part)
            if child is None:
                if create_dirs:
                    child = Directory(part)
                    dir_node.add_child(child)
                else:
                    return None
            node = child
        return node

    def _traverse_parent(self, path: str) -> tuple[Optional['Directory'], str]:
        """Return (parent_directory, child_name) for a path."""
        parts = self._parse_path(path)
        if not parts:
            return None, ""
        parent = self._traverse(parts[:-1])
        if parent is None or parent.is_file():
            return None, ""
        return parent, parts[-1]

    # ── Public API ────────────────────────────────────

    def mkdir(self, path: str):
        """Create directory at path, including intermediate directories."""
        parts = self._parse_path(path)
        self._traverse(parts, create_dirs=True)

    def ls(self, path: str = "/") -> list[str]:
        """List directory contents or return file name."""
        parts = self._parse_path(path)
        node = self._traverse(parts) if parts else self.root
        if node is None:
            raise FileNotFoundError(f"Path not found: {path}")
        if node.is_file():
            return [node.name]
        return node.list_contents()

    def add_content(self, path: str, content: str):
        """Append content to file, creating file and parent dirs if needed."""
        parts = self._parse_path(path)
        parent = self._traverse(parts[:-1], create_dirs=True)
        if not isinstance(parent, Directory):
            raise ValueError(f"Invalid parent path")
        file_name = parts[-1]
        child = parent.get_child(file_name)
        if child is None:
            child = File(file_name)
            parent.add_child(child)
        if not child.is_file():
            raise IsADirectoryError(f"{path} is a directory")
        child.append(content)

    def read_content(self, path: str) -> str:
        """Read content of a file."""
        parts = self._parse_path(path)
        node = self._traverse(parts)
        if node is None:
            raise FileNotFoundError(f"File not found: {path}")
        if not node.is_file():
            raise IsADirectoryError(f"{path} is a directory")
        return node.read()

    def rm(self, path: str):
        """Remove a file or directory."""
        parent, name = self._traverse_parent(path)
        if parent is None:
            raise FileNotFoundError(f"Path not found: {path}")
        if parent.remove_child(name) is None:
            raise FileNotFoundError(f"Not found: {path}")

    def find(self, path: str, target_name: str) -> list[str]:
        """Find all files/dirs matching target_name under path."""
        parts = self._parse_path(path)
        start = self._traverse(parts) if parts else self.root
        if start is None or start.is_file():
            return []
        results = []
        self._find_recursive(start, path.rstrip("/"), target_name, results)
        return results

    def _find_recursive(self, node: Directory, current_path: str,
                        target: str, results: list[str]):
        for name, child in node.children.items():
            child_path = f"{current_path}/{name}"
            if name == target:
                results.append(child_path)
            if not child.is_file():
                self._find_recursive(child, child_path, target, results)

    def tree(self, path: str = "/", prefix: str = "") -> str:
        """Pretty-print directory tree."""
        parts = self._parse_path(path)
        node = self._traverse(parts) if parts else self.root
        if node is None:
            return "Not found"
        lines = []
        name = node.name or "/"
        lines.append(f"{prefix}{name}{'/' if not node.is_file() else ''}")
        if isinstance(node, Directory):
            children = sorted(node.children.values(), key=lambda c: c.name)
            for i, child in enumerate(children):
                is_last = (i == len(children) - 1)
                connector = "└── " if is_last else "├── "
                extension = "    " if is_last else "│   "
                sub = self.tree_node(child, prefix + connector, prefix + extension)
                lines.append(sub)
        return "\n".join(lines)

    def tree_node(self, node: FileSystemNode, prefix: str, child_prefix: str) -> str:
        lines = []
        suffix = "/" if not node.is_file() else f" ({node.size()}B)"
        lines.append(f"{prefix}{node.name}{suffix}")
        if isinstance(node, Directory):
            children = sorted(node.children.values(), key=lambda c: c.name)
            for i, child in enumerate(children):
                is_last = (i == len(children) - 1)
                connector = "└── " if is_last else "├── "
                extension = "    " if is_last else "│   "
                lines.append(self.tree_node(child, child_prefix + connector, child_prefix + extension))
        return "\n".join(lines)


# ── Demo ───────────────────────────────────────────────

if __name__ == "__main__":
    fs = FileSystem()

    fs.mkdir("/home/user/documents")
    fs.mkdir("/home/user/downloads")
    fs.mkdir("/var/log")

    fs.add_content("/home/user/documents/notes.txt", "Hello World\n")
    fs.add_content("/home/user/documents/notes.txt", "Second line\n")
    fs.add_content("/var/log/app.log", "INFO: started\n")

    print("ls /:", fs.ls("/"))
    print("ls /home/user:", fs.ls("/home/user"))
    print("ls /home/user/documents:", fs.ls("/home/user/documents"))

    print("\nread notes.txt:")
    print(fs.read_content("/home/user/documents/notes.txt"))

    print("find 'notes.txt':", fs.find("/", "notes.txt"))

    print("\nTree:")
    print(fs.tree())

    fs.rm("/home/user/downloads")
    print("\nAfter rm downloads:")
    print("ls /home/user:", fs.ls("/home/user"))
```

## 7. Trade-offs

| Decision | Pro | Con |
|----------|-----|-----|
| Dict for children | O(1) child lookup | No ordering guarantee (sorted on ls) |
| Composite pattern | Uniform tree traversal | `isinstance` checks needed sometimes |
| String content | Simple | Inefficient for large binary files |
| Recursive find | Simple DFS | Stack overflow on very deep trees |

## 8. Extensibility

- **Symlinks** -- new `SymLink(FileSystemNode)` pointing to target path
- **Permissions** -- add `mode`, `owner` to `FileSystemNode`
- **File versioning** -- store list of content snapshots
- **Watch/notify** -- observer pattern for file change events
- **Disk-backed storage** -- serialize tree to actual file system
