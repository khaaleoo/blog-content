---
title: Golang Design Patterns - State Pattern
slug: golang-state-design-pattern
description: State lets an Order change its behavior as its internal state object changes — from Pending to Brewing to Served — without a single if/switch statement.
date: 2026-07-03
status: published
tags: [golang, design patterns, backend, behavioral patterns]
series: golang-design-patterns
seriesOrder: 16
cover: https://res.cloudinary.com/dl2s04kym/image/upload/v1783068018/site/blog/golang-state-header.png
---

# I. State — Behavioral Pattern

State lets an object change its behavior when its internal state changes, as if the object had switched to a different class. Instead of one big method full of `if status == "pending"` / `else if status == "brewing"` branches, each state is extracted into its own type that implements a shared interface, and the object simply delegates to whichever state it currently holds.

The problem this solves is state-conditional logic that grows unbounded. As more states and more transitions are added, a single method with branching logic becomes harder to read and easier to break — forgetting to update one branch when a new state is introduced is a common source of bugs. With State, adding a new state means adding a new type, not touching the existing ones.

It also makes illegal transitions explicit: a state simply doesn't provide a transition to a state it shouldn't reach.

# II. Real-world Example

A coffee order that moves through a fixed lifecycle:

1. **Order (Context)** — holds a reference to its current `OrderState` and delegates `Advance()` and `Status()` to it. It doesn't contain any state-specific logic itself.
2. **OrderState (interface)** — declares `Next(order *Order) string` and `Status() string`, the contract every state must implement.
3. **PendingState** — the order's starting state; advancing moves it to Brewing.
4. **BrewingState** — the drink is being made; advancing moves it to Served.
5. **ServedState** — the terminal state; advancing does nothing further, the order is done.

Each state decides for itself what the *next* state is — Order never needs to know the full lifecycle graph.

```mermaid
classDiagram
    class OrderState {
        <<interface>>
        +Next(order *Order) string
        +Status() string
    }
    class Order {
        -state OrderState
        +Advance() string
        +Status() string
    }
    class PendingState {
        -order *Order
        +Next(order) string
        +Status() string
    }
    class BrewingState {
        -order *Order
        +Next(order) string
        +Status() string
    }
    class ServedState {
        -order *Order
        +Next(order) string
        +Status() string
    }
    Order --> OrderState : holds
    OrderState <|.. PendingState : implements
    OrderState <|.. BrewingState : implements
    OrderState <|.. ServedState : implements
    PendingState ..> BrewingState : transitions
    BrewingState ..> ServedState : transitions
    note for PendingState "// -> BrewingState"
    note for BrewingState "// -> ServedState"
    note for ServedState "// terminal state"
```

## III. Implementation

**order\_state.go**

```go
package state

type OrderState interface {
	Next(order *Order) string
	Status() string
}
```

**order.go**

```go
package state

type Order struct {
	ID    string
	Drink string
	state OrderState
}

func NewOrder(id string, drink string) *Order {
	order := &Order{
		ID:    id,
		Drink: drink,
	}
	order.state = &PendingState{order: order}
	return order
}

func (o *Order) Advance() string {
	return o.state.Next(o)
}

func (o *Order) Status() string {
	return o.state.Status()
}

func (o *Order) setState(state OrderState) {
	o.state = state
}
```

**order\_states.go**

```go
package state

type PendingState struct {
	order *Order
}

func (s *PendingState) Next(order *Order) string {
	order.setState(&BrewingState{order: order})
	return "Order accepted, brewing started"
}

func (s *PendingState) Status() string {
	return "Pending"
}

type BrewingState struct {
	order *Order
}

func (s *BrewingState) Next(order *Order) string {
	order.setState(&ServedState{order: order})
	return "Drink is ready"
}

func (s *BrewingState) Status() string {
	return "Brewing"
}

type ServedState struct {
	order *Order
}

func (s *ServedState) Next(order *Order) string {
	return "Order already served"
}

func (s *ServedState) Status() string {
	return "Served"
}
```

**main.go (usage)**

```go
order := state.NewOrder("ORD-002", "Cappuccino")
fmt.Println("Status:", order.Status())
fmt.Println(order.Advance())
fmt.Println("Status:", order.Status())
fmt.Println(order.Advance())
fmt.Println("Status:", order.Status())
```

## IV. Explain the example above

1. `state.NewOrder("ORD-002", "Cappuccino")` creates an Order and sets its initial state to `&PendingState{order: order}`.
2. `order.Status()` delegates to the current state's `Status()` — at this point, `PendingState.Status()` returns `"Pending"`.
3. `order.Advance()` calls `PendingState.Next(order)`, which calls `order.setState(&BrewingState{order: order})` to swap the internal state pointer, then returns a message describing the transition.
4. `order.Status()` now delegates to `BrewingState.Status()`, returning `"Brewing"`.
5. `order.Advance()` again calls the *current* state's `Next` — now `BrewingState.Next` — which swaps to `ServedState` and returns its own message.
6. `order.Status()` finally returns `"Served"`.

Running it produces:

```javascript
*** Example State ***
Status: Pending
Order accepted, brewing started
Status: Brewing
Drink is ready
Status: Served
*** End of State ***
```

Notice that `Order.Advance()` never changes — it always just calls `o.state.Next(o)`. All the branching lives inside the state types themselves, and `ServedState.Next` is a natural place to guard against advancing past the terminal state.

## V. Conclusion

State is worth reaching for when an object's behavior depends heavily on which "mode" it's in, and that set of modes is stable enough to model as types — order lifecycles, connection states, game character states, and similar finite-state workflows are a good fit. It trades a single method with visible branching for several small types, which makes each transition easy to reason about in isolation but harder to see the whole state machine at a glance without reading every state type.

For two or three states that rarely change, a plain enum with a switch statement is often simpler and easier to grep than a full State pattern implementation. The pattern earns its keep once the number of states or transitions grows enough that the switch statement itself becomes the maintenance burden.

No pattern is universally superior.

## VI. References

- Go Design Patterns (Mario Castro Contreras)
- [Source code on GitHub](https://github.com/khaaleoo/golang-design-patterns/tree/main/behavioral-patterns/state/)
