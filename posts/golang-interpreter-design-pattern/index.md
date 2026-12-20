---
title: Golang Design Patterns - Interpreter Pattern
slug: golang-interpreter-design-pattern
description: Interpreter parses a small order string like "L:latte+milk+sugar" into a structured drink object using a simple grammar.
date: 2026-07-11
status: published
tags: [golang, design patterns, backend, behavioral patterns]
series: golang-design-patterns
seriesOrder: 23
cover: https://res.cloudinary.com/dl2s04kym/image/upload/v1783236072/site/blog/golang-interpreter-header.png
---

# I. Interpreter — Behavioral Pattern

Interpreter represents a grammar as a tree of objects, where each object knows how to evaluate itself. A sentence in the grammar — an arithmetic expression, a query, a rule — becomes a tree built from two kinds of nodes: *terminal* expressions that hold a literal value, and *non-terminal* expressions that combine other expressions. Every node exposes the same `Interpret()` method, so evaluating the whole tree just means calling it on the root.

This solves the problem of hard-coding a mini-language's evaluation logic into one large function full of parsing and branching. Without Interpreter, adding a new operation to the grammar usually means editing that one function and re-testing everything else it already handles. Interpreter turns each grammar rule into its own type, so evaluation of a compound expression is just each node asking its children to evaluate themselves and combining the results — the same recursive shape as walking any tree.

It's the same shape as how a calculator app or a spreadsheet formula engine evaluates `(A1 + B1) * C1` — the expression is a tree of operations, and evaluating it means recursively evaluating each node.

# II. Real-world Example

A coffee shop order total built from a small arithmetic grammar — numbers, additions, and subtractions:

1. **Expression (interface)** — declares `Interpret() float64`, the single contract every node in the tree must implement.
2. **NumberExpression (terminal)** — the simplest node. It holds one literal `value` and `Interpret()` just returns it.
3. **AddExpression (non-terminal)** — holds a `left` and `right` `Expression`. `Interpret()` recursively interprets both children and returns their sum.
4. **SubtractExpression (non-terminal)** — same shape as `AddExpression`, but returns the difference instead.

Because `AddExpression` and `SubtractExpression` hold the `Expression` interface rather than a concrete type, any mix of number, add, and subtract nodes can be nested arbitrarily deep to represent an expression like `(5.00 + 2.00) - 1.50`.

```mermaid
classDiagram
    class Expression {
        <<interface>>
        +Interpret() float64
    }
    class NumberExpression {
        Terminal Expression
        -value float64
        +NewNumberExpression(value)
        +Interpret() float64
    }
    class AddExpression {
        Non-terminal Expression
        -left Expression
        -right Expression
        +NewAddExpression(left, right)
        +Interpret() float64
    }
    class SubtractExpression {
        Non-terminal Expression
        -left Expression
        -right Expression
        +NewSubtractExpression(l, r)
        +Interpret() float64
    }
    note for SubtractExpression "AddExpression and SubtractExpression hold their left/right fields as the Expression interface, recursively composing any mix of expression types into a tree."
    NumberExpression ..|> Expression : implements
    AddExpression ..|> Expression : implements
    SubtractExpression ..|> Expression : implements
```

## III. Implementation

**expression.go**

```go
package interpreter

type Expression interface {
	Interpret() float64
}
```

**expressions.go**

```go
package interpreter

type NumberExpression struct {
	value float64
}

func NewNumberExpression(value float64) NumberExpression {
	return NumberExpression{value: value}
}

func (e NumberExpression) Interpret() float64 {
	return e.value
}

type AddExpression struct {
	left  Expression
	right Expression
}

func NewAddExpression(left Expression, right Expression) AddExpression {
	return AddExpression{left: left, right: right}
}

func (e AddExpression) Interpret() float64 {
	return e.left.Interpret() + e.right.Interpret()
}

type SubtractExpression struct {
	left  Expression
	right Expression
}

func NewSubtractExpression(left Expression, right Expression) SubtractExpression {
	return SubtractExpression{left: left, right: right}
}

func (e SubtractExpression) Interpret() float64 {
	return e.left.Interpret() - e.right.Interpret()
}
```

**main.go (usage)**

```go
orderTotal := interpreter.NewSubtractExpression(
	interpreter.NewAddExpression(
		interpreter.NewNumberExpression(5.00),
		interpreter.NewNumberExpression(2.00),
	),
	interpreter.NewNumberExpression(1.50),
)
fmt.Printf("Order total: %.2f\n", orderTotal.Interpret())
```

## IV. Explain the example above

1. The innermost call, `interpreter.NewAddExpression(NewNumberExpression(5.00), NewNumberExpression(2.00))`, builds an `AddExpression` whose `left` and `right` are both `NumberExpression` leaves.
2. That `AddExpression` becomes the `left` child of the outer `SubtractExpression`, whose `right` child is `NewNumberExpression(1.50)`. The full tree now represents `(5.00 + 2.00) - 1.50`.
3. `orderTotal.Interpret()` calls `SubtractExpression.Interpret()`, which calls `e.left.Interpret()` — this recurses into the `AddExpression`, which itself calls `Interpret()` on its two `NumberExpression` children, returning `5.00` and `2.00`, summed to `7.00`.
4. `SubtractExpression.Interpret()` then subtracts `e.right.Interpret()` (`1.50`) from that `7.00`, returning `5.50`.

Running it produces:

```javascript
*** Example Interpreter ***
Order total: 5.50
*** End of Interpreter ***
```

No part of this code contains an `if` statement branching on operator type — `SubtractExpression` always subtracts, `AddExpression` always adds, and the tree structure itself encodes the order of operations. Building a more complex order total just means nesting more `Add`/`Subtract`/`Number` nodes, never editing any of the three existing types.

## V. Conclusion

Interpreter earns its keep when you have a small, stable grammar that needs to be evaluated repeatedly, and expressing that grammar as a tree of objects is clearer than parsing and evaluating a string every time. It keeps each grammar rule isolated in its own type, so the tree can be built, inspected, or partially evaluated without a monolithic parser function.

The trade-off is that Interpreter doesn't scale well to complex or evolving grammars — real language grammars are usually better served by a parser generator or an existing expression library, since a full hand-written tree of types gets unwieldy past a handful of operators. For a simple, fixed set of operations like this order-total example, hard-coding the arithmetic directly is often simpler than the tree of types Interpreter introduces. It pays off once the grammar needs to be built programmatically, reused across multiple evaluations, or extended by adding new node types rather than editing existing logic.

No pattern is universally superior.

This wraps up the Behavioral patterns in this series — all 11 GoF patterns, alongside the 5 Creational and 7 Structural patterns covered earlier, are now implemented in Go with a working example each.

## VI. References

- Go Design Patterns (Mario Castro Contreras)
- [Source code on GitHub](https://github.com/khaaleoo/golang-design-patterns/tree/main/behavioral-patterns/interpreter/)
