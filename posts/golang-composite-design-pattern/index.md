---
title: Golang Design Patterns - Composite Pattern
slug: golang-composite-design-pattern
description: Learn how the Composite pattern lets you treat individual objects and groups of objects uniformly using a tree structure — without inheritance.
date: 2026-06-27
status: published
tags: [golang, backend, system design, design patterns, structural patterns]
series: golang-design-patterns
seriesOrder: 7
cover: https://res.cloudinary.com/dl2s04kym/image/upload/v1782544271/composite_header_5x1_ofax0p.png
---

# I. Composite — Structural Pattern

The **Composite pattern** is a structural design pattern that lets you compose objects into tree structures to represent part-whole hierarchies. It allows clients to treat individual objects and groups of objects uniformly.

The key idea behind Composite is **"has-a" over "is-a"** — instead of inheriting from a base class, objects hold references to other objects of the same interface. This makes it natural to model recursive, tree-like structures where leaves and branches behave the same way from the outside.

Use Composite when:

- You need to represent a hierarchy of objects (e.g. file systems, UI components, org charts)
- You want to treat individual items and containers of items the same way
- You want to apply operations recursively across a tree without special-casing leaf vs. branch

# II. Real-world Example

Imagine a **file system** with folders and files:

1. A `Folder` can contain multiple `File` items and nested `Folder` items
2. A `File` is a leaf — it has no children
3. Both `Folder` and `File` support the same operations: `GetName()` and `Print()`
4. When you call `Print()` on a `Folder`, it recursively prints all of its children, indented by depth level
5. The client code doesn't need to know whether it's dealing with a leaf or a composite — it just calls `Print()`

```mermaid
classDiagram
direction TB
class Component {
  <<interface>>
  GetName() string
  Print(args ...interface#123;#125;)
}
class File {
  name string
  GetName() string
  SetName(name string)
  Print(args ...interface#123;#125;)
}
class Folder {
  name string
  components []Component
  GetName() string
  SetName(name string)
  Add(c ...Component)
  Print(args ...interface#123;#125;)
}
note for Component "renders tree recursively"
note for File "Print calls fmt.Println(m.GetName())"
note for Folder "Print recurses into components"
File ..|> Component : implements
Folder ..|> Component : implements
Folder o-- Component : contains
```

Usage example:

```go
root := &Folder{name: "root"}
docs := &Folder{name: "docs"}
docs.Add(&File{name: "readme.md"})
root.Add(docs, &File{name: "main.go"})
root.Print()
// Output: root
// |--docs
// |--readme.md
// |--main.go
```

## III. Implementation

**component.go** — the shared interface

```go
package composite

type Component interface {
	GetName() string
	Print(args ...interface{})
}
```

**file.go** — the leaf node

```go
package composite

import (
	"fmt"
)

type File struct {
	name string
}

func (m *File) GetName() string {
	return m.name
}

func (m *File) SetName(name string) {
	m.name = name
}

func (m *File) Print(args ...interface{}) {
	fmt.Println(m.GetName())
}
```

**folder.go** — the composite node

```go
package composite

import (
	"fmt"
	"log"
	"strings"
)

type Folder struct {
	name       string
	components []Component
}

func (m *Folder) GetName() string {
	return m.name
}

func (m *Folder) SetName(name string) {
	m.name = name
}

func (m *Folder) Print(args ...interface{}) {
	fmt.Println(m.name)
	nested := 0
	if len(args) > 0 {
		var ok bool
		nested, ok = args[0].(int)
		if !ok {
			log.Fatal("first argument must be a number")
		}
	}
	for _, s := range m.components {
		fmt.Printf("%s%s%s", strings.Repeat("  ", nested), strings.Repeat(" ", nested), "|--")
		s.Print(nested + 1)
	}
}

func (m *Folder) Add(c ...Component) {
	m.components = append(m.components, c...)
}
```

## IV. Explain the example above

Let's trace through a concrete usage:

```go
root := &Folder{name: "root"}
docs := &Folder{name: "docs"}
src  := &Folder{name: "src"}

docs.Add(&File{name: "readme.md"}, &File{name: "changelog.md"})
src.Add(&File{name: "main.go"}, &File{name: "handler.go"})
root.Add(docs, src, &File{name: ".gitignore"})

root.Print()
```

**Output:**

```javascript
root
|--docs
   |--readme.md
   |--changelog.md
|--src
   |--main.go
   |--handler.go
|--|-- .gitignore
```

Step by step:

1. `root.Print()` is called with no args → `nested = 0`, prints `"root"`
2. It iterates over its components: `docs`, `src`, `.gitignore`
3. For `docs` (a `Folder`): prints `"|--"` then calls `docs.Print(1)` → prints `"docs"`, then indents its children with `nested=1`
4. `readme.md` and `changelog.md` are `File` nodes — `Print()` on a `File` simply calls `fmt.Println(m.GetName())`, no recursion needed
5. Same flow repeats for `src`, then `.gitignore` is printed as a flat leaf

The client code (`root.Print()`) never checks whether a component is a `File` or `Folder` — both satisfy the `Component` interface. The tree walks itself through polymorphism and recursion.

The `Add()` variadic signature lets you add multiple children in one call:

```go
docs.Add(&File{name: "readme.md"}, &File{name: "changelog.md"})
// equivalent to two separate Add() calls
```

## V. Conclusion

The Composite pattern shines when you need to work with **hierarchical, recursive structures** — file systems, UI trees, org charts, menu systems. By hiding the leaf/composite distinction behind a common interface, it makes client code clean and extensible.

However, like all patterns, it comes with trade-offs:

- **Good fit**: when leaves and containers behave nearly identically and you want to add new component types without touching existing code (Open/Closed Principle)
- **Poor fit**: when the differences between leaves and composites are significant — forcing them into the same interface adds unnecessary complexity and makes the design harder to maintain

No pattern is universally superior. Use Composite when the uniformity it provides genuinely simplifies your design.

## VI. References

- *Go Design Patterns* — Mario Castro Contreras
- [Source code on GitHub](https://github.com/khaaleoo/golang-design-patterns/tree/main/structural-patterns/composite)
