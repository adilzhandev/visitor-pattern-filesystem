<div align="center">

# 🌳 Visitor Pattern — Advanced File System

**An in-memory hierarchical file system where every operation is a separate Visitor.**

Assignment 06 · *Software Design Patterns* (ShP-2216) · Astana IT University

![Java](https://img.shields.io/badge/Java-17%2B-ED8B00?style=for-the-badge&logo=openjdk&logoColor=white)
![Maven](https://img.shields.io/badge/Maven-3.8%2B-C71A36?style=for-the-badge&logo=apachemaven&logoColor=white)
![JUnit 5](https://img.shields.io/badge/JUnit-5.10-25A162?style=for-the-badge&logo=junit5&logoColor=white)
![Pattern](https://img.shields.io/badge/pattern-Visitor-8A2BE2?style=for-the-badge)

![Tests](https://img.shields.io/badge/tests-40-brightgreen?style=flat-square)
![Double dispatch](https://img.shields.io/badge/instanceof-0-blue?style=flat-square)
![Report](https://img.shields.io/badge/report-PDF-red?style=flat-square&logo=adobeacrobatreader&logoColor=white)
![Last commit](https://img.shields.io/github/last-commit/adilzhandev/visitor-pattern-filesystem?style=flat-square)
![Code size](https://img.shields.io/github/languages/code-size/adilzhandev/visitor-pattern-filesystem?style=flat-square)

[Quick start](#-quick-start) •
[How it works](#-how-it-works) •
[Demo](#-demo-output) •
[Design decisions](#-design-decisions) •
[Tests](#-tests) •
[Report](docs/report.pdf)

</div>

---

## 📖 About

A tree of files and directories with **three independent operations**, each implemented as a Visitor:

| Visitor | What it computes |
| --- | --- |
| 📏 `TotalSizeVisitor` | Sum of file sizes in a subtree |
| 🔍 `SearchVisitor` | Files matching a name criterion and a minimum size |
| 📊 `StatisticsVisitor` | File count, directory count and maximum depth |

Adding a new operation means adding **one new class** — the element classes stay untouched.

## 🚀 Quick start

Requirements: **Java 17+** and **Maven 3.8+**.

```bash
mvn test                     # run the test suite
mvn -q compile exec:java     # run the deterministic demonstration
```

## 🧠 How it works

```mermaid
classDiagram
    direction LR
    class Element {
        <<interface>>
        +getName() String
        +accept(Visitor)
    }
    class Visitor {
        <<interface>>
        +visit(FileNode)
        +visit(DirectoryNode)
    }
    Element <|.. AbstractElement
    AbstractElement <|-- FileNode
    AbstractElement <|-- DirectoryNode
    DirectoryNode o-- Element : children
    Visitor <|.. TotalSizeVisitor
    Visitor <|.. SearchVisitor
    Visitor <|.. StatisticsVisitor
    Element ..> Visitor : accept
```

**Double dispatch:** `element.accept(visitor)` picks the method by the element's runtime type,
then `visitor.visit(this)` picks the overload — no `instanceof`, casts or reflection.

## 🖥 Demo output

```text
Total size: 63656 bytes
Search name ends with '.java' and size >= 2048:
  src-old/App.java
  src/App.java
  src/util/Parser.java
Files: 7
Directories: 6
Maximum depth: 3
Total size after running the same visitor twice: 63656 bytes
Rejected change: Duplicate sibling name: README.md
```

## 📂 Project structure

```text
src/main/java/kz/aitu/filesystem/
├── Main.java                    Deterministic demonstration on a fixed tree
├── model/
│   ├── Element.java             Common interface: getName(), accept(Visitor)
│   ├── AbstractElement.java     Shared name and parent ownership
│   ├── FileNode.java            Leaf with a non-negative byte size
│   └── DirectoryNode.java       Named children and tree integrity rules
└── visitor/
    ├── Visitor.java             visit(FileNode), visit(DirectoryNode)
    ├── TotalSizeVisitor.java
    ├── SearchVisitor.java
    └── StatisticsVisitor.java
docs/report.pdf                  Assignment report with UML diagram
```

## 🧩 Design decisions

<details>
<summary><b>Double dispatch, traversal, tree integrity, visitor state, paths, extension boundary</b></summary>

#### Double dispatch

`element.accept(visitor)` selects the implementation by the element's runtime type. Inside it, `visitor.visit(this)` selects the overload by the static type of `this`. No `instanceof`, `getClass()`, reflection or casts are used.

#### Traversal owner

Visitors own the traversal. Each `visit(DirectoryNode)` loops over `getChildren()` and calls `child.accept(this)`. The tree has no cycles and each element has one parent, so every reachable node is visited exactly once per run. This keeps the elements small and lets each visitor track the path or depth it needs. The cost is one repeated loop per visitor.

#### Tree integrity

`DirectoryNode.add` is the only way to change the tree. It rejects a null child, an element that already has a parent, a duplicate sibling name and any change that would create a cycle. Invalid input throws `IllegalArgumentException` before any state changes. Names must not be blank or contain `/`. `getChildren()` returns an immutable copy.

#### Visitor state

Visitor instances are reusable. Each visitor keeps a `depth` counter, and a `visit` call at depth 0 starts a new run and clears earlier results. Results always describe the latest run only, so they do not depend on run order. If a run fails midway, `try/finally` restores the traversal state, so the next run starts clean. Getters return values or immutable copies. Instances are not thread-safe.

#### Paths and depth

Search paths are relative to the element on which `accept` was called, and the root's own name is left out. Directories are joined with `/`. When the root is a file, the path is the file's name. Paths are kept in a `TreeSet`, so they are sorted lexicographically by the full path string, which means `src-old/App.java` comes before `src/App.java`.

The root has depth 0 and each level below adds 1. Maximum depth is the largest depth of any visited file or directory, including empty directories.

#### Extension boundary

A new operation is one new class implementing `Visitor`. `StatisticsVisitor` was added this way: its commit changes no file in `model/`. A new element type is the opposite case, because `Visitor` needs a new overload and every existing visitor must implement it. The compiler reports each place that needs the change, but all visitors have to be edited. Visitor therefore suits a stable set of element types with a growing set of operations.

</details>

## ✅ Tests

| Check | Test class |
| --- | --- |
| T1 Dispatch reaches the right overload | `ElementDispatchTest` |
| T2 Size across nesting levels | `TotalSizeVisitorTest` |
| T3 Search combines both filters | `SearchVisitorTest` |
| T4 Deterministic root-relative paths | `SearchVisitorTest` |
| T5 Counts and maximum depth | `StatisticsVisitorTest` |
| T6 Empty structures and no matches | `TotalSizeVisitorTest`, `SearchVisitorTest`, `StatisticsVisitorTest` |
| T7 Repeat runs keep no old state | `TotalSizeVisitorTest`, `SearchVisitorTest`, `StatisticsVisitorTest` |
| T8 Invalid mutations rejected, valid nesting kept | `TreeIntegrityTest` |

## 👤 Author

<img src="https://github.com/adilzhandev.png" width="40" align="left">

**[Adilzhan Kuandykov](https://github.com/adilzhandev)** · Astana IT University
