---
title: Golang Design Patterns - Factory Method
slug: golang-factory-method-design-pattern
description: Factory Method centralizes object creation behind a single function, letting callers request a product by name without knowing the concrete type being instantiated.
date: 2026-06-21
status: published
tags: [golang, design patterns, backend, creational patterns]
series: golang-design-patterns
seriesOrder: 3
cover: https://res.cloudinary.com/dl2s04kym/image/upload/v1781972808/site/blog/factory_method_header.svg
---

# I. Factory Method - Creational Pattern

The **Factory Method** is a Creational Design Pattern that provides an interface for creating objects in a superclass, but allows subclasses — or in Go's case, a dedicated factory function — to decide which class to instantiate.

The core idea is simple: **centralize object creation**. Instead of scattering `new(Latte)` or `new(Cappuccino)` calls throughout your codebase, all creation logic lives in one place. Callers simply request a product by name and receive an interface — they never need to know the concrete type behind it.

This approach offers three key benefits:

- **Decoupling**: Callers depend on the `ICoffeeDrink` interface, not on concrete structs.
- **Extensibility**: Adding a new drink type only requires changing the factory function — nothing else.
- **Centralized error handling**: Unknown types return an error from one place, consistently.

# II. Real-world Example

A coffee bar needs to serve multiple drink types — **Latte** and **Cappuccino** — without forcing the caller to know how each drink is constructed. A single factory function `GetCoffeeDrink` handles this: given a drink name, it returns the correct `ICoffeeDrink` implementation, or an error if the name is unrecognized.

This use case introduces the following components:

1. **ICoffeeDrink** *(interface)*: The shared contract. Defines `GetName() string` — the only method callers need.
2. **CoffeeDrink** *(base struct)*: Holds the `name` field and implements `GetName()`. Both `Latte` and `Cappuccino` embed this struct to inherit the behavior.
3. **Latte**: Embeds `CoffeeDrink`. Created privately via `newLatte()` with `name = "Latte"`.
4. **Cappuccino**: Embeds `CoffeeDrink`. Created privately via `newCappuccino()` with `name = "Cappuccino"`.
5. **GetCoffeeDrink(name string)**: The factory function. Uses a `switch` statement to route the name to the correct private constructor. Returns `(ICoffeeDrink, error)`.

The class diagram for the above scenario:

```mermaid
classDiagram
    class GetCoffeeDrink {
        <<factory function>>
        GetCoffeeDrink(name string) (ICoffeeDrink, error)
    }
    class ICoffeeDrink {
        <<interface>>
        +GetName() string
        +GetMilkOz() float32
        +GetCoffeeOz() float32
    }
    class CoffeeDrink {
        Name string
        MilkOz float32
        CoffeeOz float32
    }
    class Latte {
        CoffeeDrink
        Name: "Latte"
        MilkOz: 8
        CoffeeOz: 2
    }
    class Cappuccino {
        CoffeeDrink
        Name: "Cappuccino"
        MilkOz: 4
        CoffeeOz: 2
    }
    note for ICoffeeDrink "implemented by Latte, Cappuccino"
    GetCoffeeDrink ..> ICoffeeDrink : returns
    ICoffeeDrink ..> CoffeeDrink : base struct
    Latte ..> CoffeeDrink : embeds
    Cappuccino ..> CoffeeDrink : embeds
    Latte ..|> ICoffeeDrink : implements
    Cappuccino ..|> ICoffeeDrink : implements
```

## III. Implementation

- The shared interface:

```go
package factory_method

type ICoffeeDrink interface {
	GetName() string
}
```

- The base struct that implements the interface:

```go
package factory_method

type CoffeeDrink struct {
	name string
}

func (me *CoffeeDrink) GetName() string {
	return me.name
}
```

- Latte — private constructor:

```go
package factory_method

type Latte struct {
	CoffeeDrink
}

func newLatte() *Latte {
	return &Latte{
		CoffeeDrink: CoffeeDrink{
			name: "Latte",
		},
	}
}
```

- Cappuccino — private constructor:

```go
package factory_method

type Cappuccino struct {
	CoffeeDrink
}

func newCappuccino() *Cappuccino {
	return &Cappuccino{
		CoffeeDrink: CoffeeDrink{
			name: "Cappuccino",
		},
	}
}
```

- The factory function — the single entry point:

```go
package factory_method

import "fmt"

const (
	latteName      = "Latte"
	cappuccinoName = "Cappuccino"
)

func GetCoffeeDrink(name string) (ICoffeeDrink, error) {
	switch name {
	case latteName:
		return newLatte(), nil
	case cappuccinoName:
		return newCappuccino(), nil
	default:
		return nil, fmt.Errorf("unknown coffee drink: %s", name)
	}
}
```

- Running the example:

```go
fmt.Println("*** Example Factory Method ***")
cappuccino, err := factory_method.GetCoffeeDrink("Cappuccino")
if err != nil {
	fmt.Println(err)
} else {
	fmt.Println(cappuccino.GetName())
}

latte, err := factory_method.GetCoffeeDrink("Latte")
if err != nil {
	fmt.Println(err)
} else {
	fmt.Println(latte.GetName())
}

_, err = factory_method.GetCoffeeDrink("Error")
if err != nil {
	fmt.Println(err)
}
fmt.Print("*** End of Factory Method ***\n\n\n")
```

With the output:

```javascript
*** Example Factory Method ***
Cappuccino
Latte
unknown coffee drink: Error
*** End of Factory Method ***
```

## IV. Explain the example above

This example shows how `GetCoffeeDrink` acts as the single point of control for object creation, keeping the caller completely unaware of the concrete types.

---

### 1. Requesting a known drink — Cappuccino

```go
cappuccino, err := factory_method.GetCoffeeDrink("Cappuccino")
if err != nil {
    fmt.Println(err)
} else {
    fmt.Println(cappuccino.GetName())
}
```

- `GetCoffeeDrink` receives `"Cappuccino"`, matches the `case cappuccinoName` branch, and calls the private `newCappuccino()`.
- The caller receives an `ICoffeeDrink` — not a `*Cappuccino`. It only knows about `GetName()`.
- `err` is `nil`, so `GetName()` is called.

**Log result:**

```javascript
Cappuccino
```

---

### 2. Requesting a known drink — Latte

```go
latte, err := factory_method.GetCoffeeDrink("Latte")
```

Same flow — matches `case latteName`, calls `newLatte()`, returns `ICoffeeDrink` backed by a `*Latte`.

**Log result:**

```javascript
Latte
```

---

### 3. Requesting an unknown drink — error handling

```go
_, err = factory_method.GetCoffeeDrink("Error")
if err != nil {
    fmt.Println(err)
}
```

- No `case` matches `"Error"`, so the `default` branch executes.
- `fmt.Errorf("unknown coffee drink: %s", name)` returns a descriptive error.
- The caller handles it gracefully without a panic or undefined behavior.

**Log result:**

```javascript
unknown coffee drink: Error
```

---

### 4. Adding a new drink — zero changes to callers

To add an `Espresso`, you only need:

1. Create a private `newEspresso()` constructor.
2. Add `case "Espresso": return newEspresso(), nil` in `GetCoffeeDrink`.

No existing caller changes. No interface changes. This is the **Open/Closed Principle** in action: open for extension, closed for modification.

---

### Summary

|  | Without Factory Method | With Factory Method |
| --- | --- | --- |
| Object creation | Scattered across codebase | Centralized in one function |
| Adding new types | Edit multiple files | Edit factory only |
| Caller dependency | Depends on concrete types | Depends on interface only |
| Error handling | Inconsistent | Consistent, in one place |

## V. Conclusion

The Factory Method pattern is one of the most practical patterns in everyday Go code. A single factory function acting as the entry point for object creation keeps your codebase clean, extensible, and easy to test.

That said, it's not always necessary. If you only ever create one type of object, a direct constructor is simpler and more readable. The most important thing is to choose the solution that best fits your specific context.

Thank you for taking the time to read this article! 😊

## VI. References

- Go Design Patterns (Mario Castro Contreras)
- Full source code for Go design patterns: available [**here**](https://github.com/khaaleoo/golang-design-patterns/tree/main/creational-patterns/factory-method).
