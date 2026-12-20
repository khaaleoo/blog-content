---
title: Golang Design Patterns - Builder
slug: golang-builder-design-pattern
description: Builder design pattern constructs complex objects step by step using a director and concrete builders, reusing the same construction process for different representations.
date: 2026-06-20
status: published
tags: [golang, design patterns, backend, creational patterns]
series: golang-design-patterns
seriesOrder: 2
cover: https://res.cloudinary.com/dl2s04kym/image/upload/v1782018636/site/blog/builder_header_5x1.svg
---

# I. Builder - Creational Pattern

The **Builder** is a Creational Design Pattern that lets you construct complex objects **step by step**. Unlike other creational patterns, Builder doesn't require products to have a common interface. This makes it possible to reuse the same construction process to produce different representations of an object.

The pattern addresses the classic problem of **telescoping constructors** — when a class has too many optional fields, constructors quickly become unmanageable. Builder abstracts the initialization logic away from the caller, while ensuring that every concrete builder follows the same sequence of steps.

# II. Real-world Example

Imagine a vehicle manufacturing facility. The factory needs to build different types of vehicles — **bicycles** and **motorbikes** — using the same production steps. Each step (setting wheels, seats, and structure) must be executed in a defined sequence, but the outcome differs depending on which builder is active.

This use case introduces the following components:

1. **VehicleProduct**: The final assembled object. It holds three fields: `Wheels` (int), `Seats` (int), and `Structure` (string).
2. **BuildProcess** *(interface)*: Defines the construction contract — `SetWheels()`, `SetSeats()`, `SetStructure()`, and `GetVehicle()`. Each method returns the builder itself, enabling **method chaining**.
3. **BicycleBuilder**: A concrete builder that produces a bicycle — 2 wheels, 1 seat, structure `"Bicycle"`.
4. **MotorbikeBuilder**: A concrete builder that produces a motorbike — 2 wheels, 2 seats, structure `"Motorbike"`.
5. **ManufacturingDirector**: The orchestrator. It holds a reference to a `BuildProcess` and calls `Construct()` to execute all steps in the correct order, regardless of which builder is set.

The class diagram for the above scenario:

```mermaid
classDiagram
direction TB
class ManufacturingDirector {
  builder BuildProcess
  Construct()
  SetBuilder(b BuildProcess)
}
class BuildProcess {
  <<interface>>
  +SetWheels(wheels int) BuildProcess
  +SetSeats(seats int) BuildProcess
  +SetStructure(s string) BuildProcess
  +Build() VehicleProduct
}
class BicycleBuilder {
  wheels int
  seats int
  structure string
  SetWheels()
  SetSeats()
  SetStructure()
  Build()
}
class MotorbikeBuilder {
  wheels int
  seats int
  structure string
  SetWheels()
  SetSeats()
  SetStructure()
  Build()
}
class VehicleProduct {
  Wheels int
  Seats int
  Structure string
}
note for BuildProcess "implemented by BicycleBuilder, MotorbikeBuilder"
ManufacturingDirector --> BuildProcess : uses
BicycleBuilder ..|> BuildProcess : implements
MotorbikeBuilder ..|> BuildProcess : implements
BicycleBuilder ..> VehicleProduct : creates
MotorbikeBuilder ..> VehicleProduct : creates
```

## III. Implementation

- Definition of the product:

```go
package builder

type VehicleProduct struct {
	Wheels    int
	Seats     int
	Structure string
}
```

- Definition of the BuildProcess interface:

```go
package builder

type BuildProcess interface {
	SetWheels() BuildProcess
	SetSeats() BuildProcess
	SetStructure() BuildProcess
	GetVehicle() VehicleProduct
}
```

- BicycleBuilder — concrete builder for bicycles:

```go
package builder

type BicycleBuilder struct {
	v VehicleProduct
}

func (c *BicycleBuilder) SetWheels() BuildProcess {
	c.v.Wheels = 2
	return c
}
func (c *BicycleBuilder) SetSeats() BuildProcess {
	c.v.Seats = 1
	return c
}
func (c *BicycleBuilder) SetStructure() BuildProcess {
	c.v.Structure = "Bicycle"
	return c
}
func (c *BicycleBuilder) GetVehicle() VehicleProduct {
	return c.v
}
```

- MotorbikeBuilder — concrete builder for motorbikes:

```go
package builder

type MotorbikeBuilder struct {
	v VehicleProduct
}

func (c *MotorbikeBuilder) SetWheels() BuildProcess {
	c.v.Wheels = 2
	return c
}
func (c *MotorbikeBuilder) SetSeats() BuildProcess {
	c.v.Seats = 2
	return c
}
func (c *MotorbikeBuilder) SetStructure() BuildProcess {
	c.v.Structure = "Motorbike"
	return c
}
func (c *MotorbikeBuilder) GetVehicle() VehicleProduct {
	return c.v
}
```

- ManufacturingDirector — the orchestrator:

```go
package builder

type ManufacturingDirector struct {
	builder BuildProcess
}

func (f *ManufacturingDirector) SetBuilder(b BuildProcess) {
	f.builder = b
}
func (f *ManufacturingDirector) Construct() {
	f.builder.SetSeats().SetStructure().SetWheels()
}
```

- Running the example:

```go
fmt.Println("*** Example Builder ***")
manufacturingVehicle := builder.ManufacturingDirector{}
bicycleBuilder := &builder.BicycleBuilder{}

manufacturingVehicle.SetBuilder(bicycleBuilder)
manufacturingVehicle.Construct()

bicycle := bicycleBuilder.GetVehicle()
fmt.Printf("Vehicle is %s has %d wheels, %d seats.\n",
	bicycle.Structure, bicycle.Wheels, bicycle.Seats)
fmt.Print("*** End of Builder ***\n\n\n")
```

With the output:

```javascript
*** Example Builder ***
Vehicle is Bicycle has 2 wheels, 1 seats.
*** End of Builder ***
```

## IV. Explain the example above

This example demonstrates how the Builder pattern orchestrates step-by-step object construction through a director, decoupling the construction logic from the caller.

---

### 1. Setting up the Director and Builder

```go
manufacturingVehicle := builder.ManufacturingDirector{}
bicycleBuilder := &builder.BicycleBuilder{}
manufacturingVehicle.SetBuilder(bicycleBuilder)
```

- A `ManufacturingDirector` is created — it doesn't know how to build any specific vehicle.
- A `BicycleBuilder` is injected via `SetBuilder()`. The director now delegates all construction steps to this builder.
- The director is **decoupled** from the product details; it only knows the `BuildProcess` interface.

---

### 2. Constructing the vehicle

```go
manufacturingVehicle.Construct()
```

Internally, `Construct()` calls:

```go
f.builder.SetSeats().SetStructure().SetWheels()
```

Each method mutates the internal `VehicleProduct` and returns the builder itself (method chaining), so the steps execute fluently in sequence:

| Step | Method | Effect on BicycleBuilder |
| --- | --- | --- |
| 1 | `SetSeats()` | `Seats = 1` |
| 2 | `SetStructure()` | `Structure = "Bicycle"` |
| 3 | `SetWheels()` | `Wheels = 2` |

---

### 3. Retrieving the product

```go
bicycle := bicycleBuilder.GetVehicle()
fmt.Printf("Vehicle is %s has %d wheels, %d seats.\n",
	bicycle.Structure, bicycle.Wheels, bicycle.Seats)
```

`GetVehicle()` returns the fully assembled `VehicleProduct`. The caller retrieves it directly from the builder — not from the director.

**Log result:**

```javascript
Vehicle is Bicycle has 2 wheels, 1 seats.
```

---

### 4. Swapping the builder — zero changes to the director

To build a motorbike instead, only the builder needs to change:

```go
motorbikeBuilder := &builder.MotorbikeBuilder{}
manufacturingVehicle.SetBuilder(motorbikeBuilder)
manufacturingVehicle.Construct()

motorbike := motorbikeBuilder.GetVehicle()
// Vehicle is Motorbike has 2 wheels, 2 seats.
```

The director calls the exact same `Construct()` method. The difference is entirely encapsulated inside `MotorbikeBuilder` — `Seats = 2` and `Structure = "Motorbike"`.

---

### Summary

- The **Director** controls the *sequence* of steps — it doesn't care what is being built.
- The **Builder** controls the *details* of each step — it doesn't care about the order.
- Swapping builders produces a completely different product without touching the director.
- Method chaining makes the construction fluent and readable.

## V. Conclusion

The Builder pattern shines when you need to construct objects that require multiple steps, especially when the same process should produce different results. It cleanly separates *what to build* (the builders) from *how to orchestrate the build* (the director).

That said, we do not always need the Builder pattern to solve similar problems. If an object only has a few fields, a simple struct literal or constructor function is perfectly sufficient. The most important thing is to choose the solution that best fits your specific context.

Thank you for taking the time to read this article! 😊

## VI. References

- Go Design Patterns (Mario Castro Contreras)
- Full source code for Go design patterns: available [**here**](https://github.com/khaaleoo/golang-design-patterns/tree/main/creational-patterns/builder).
