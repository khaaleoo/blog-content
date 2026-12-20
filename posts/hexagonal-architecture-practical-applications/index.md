---
title: What is Hexagonal Architecture and its practical applications?
slug: hexagonal-architecture-practical-applications
description: An overview of Hexagonal Architecture (Ports and Adapters), its definition, structure, benefits, drawbacks, and practical applications in modern software development.
date: 2025-06-15
status: published
tags: [system design, hexagonal architecture, software architecture, ports and adapters]
cover: https://res.cloudinary.com/dl2s04kym/image/upload/v1749996588/Hexagonal_2560x512_plw4wj.png
---

# I. Overview of Software Architecture

![Application without architecture (source: Internet)](./img-01.png)

Application without architecture (source: Internet)

![Application with architecture (source: Internet)](./img-02.png)

Application with architecture (source: Internet)

# II. Why Do We Need to Architect Applications?

- To create applications that are easy to scale and maintain
- To avoid being affected by frameworks or libraries
- To make sharing easier among team members and stakeholders
- To reduce deployment time between teams (FrontEnd/Backend/MobileApp)

# III. What Is Hexagonal Architecture?

```mermaid
flowchart LR
  subgraph Driving["Driving side"]
    direction TB
    C1["Laptop"]
    C2["Point-of-sale terminal"]
    C3["Mobile phone"]
  end
  subgraph Hex["Hexagon"]
    direction LR
    P1["Ports"]
    R1["Repositories"]
    BIZ(("BIZ"))
    R2["Repositories"]
    P2["Ports"]
    P1 --> R1 --> BIZ --> R2 --> P2
  end
  subgraph Driven["Driven side"]
    direction TB
    D1[("Database")]
    D2["Email"]
    D3["Notification"]
  end
  C1 --> P1
  C2 --> P1
  C3 --> P1
  P2 --> D1
  P2 --> D2
  P2 --> D3
```

- Hexagonal Architecture (also known as the ports and adapters architecture) is a software design pattern. It focuses on building applications around business/application logic that is not affected by or dependent on any external components, interacting with them only through ports/adapters.
- Because of its independence, you can easily switch between data sources (libraries/frameworks) without impacting the business/application logic. Inputs and outputs of data sources are placed on the sides of the hexagon.
- You can implement business logic before choosing a library or framework.
- **Fun fact 😃**: Why a hexagon (six sides) and not another shape? The hexagon is just a name; in reality, it can be any polygon, with as many ports/adapters as needed to connect to external data sources.

# IV. Why Was Hexagonal Architecture Created?

The article below highlights common issues in codebases:

![](./img-04.png)

As we can see:

- Code files (e.g., functions/\*.php) containing mixed JavaScript, jQuery, HTML, and business logic all in one file
- Logic separated only by blank lines
- Very large files with both business and UI logic mixed together

How can we review or maintain it. In my case, no way (just kidding, I still have to fix it in real life LOL 😂)

# V. Solution Provided by Hexagonal Architecture

- Separate business/application logic from other components

  ```mermaid
  flowchart TB
    A["Business stuff"]
    B["Delivery stuff"]
    A ~~~ B
  ```
- With business stuff:

  ![](./img-06.png)
- With delivery stuff:

  ![](./img-07.png)
- Divide business code into Domain and Use Cases

  ```mermaid
  flowchart TB
    subgraph Business["Business stuff"]
      direction TB
      D["Domain"]
      U["Use cases"]
      D ~~~ U
    end
    Business ~~~ DS["Delivery stuff"]
  ```
- External components may depend on internal ones, but not the other way around

  ```mermaid
  flowchart TB
    subgraph UI["UI"]
      subgraph Adapter["Adapter"]
        subgraph Infra["Infrastructure"]
          subgraph UC["Use cases"]
            Domain["Domain"]
          end
        end
      end
    end
  ```

  ```mermaid
  flowchart TB
    subgraph Indep["Independent of the framework"]
      direction TB
      Domain["Domain"] ~~~ UC["Use cases"] ~~~ Infra["Infrastructure"]
    end
    subgraph FW["The framework (TM)"]
      direction TB
      Adapter["Adapter"] ~~~ UI["UI"]
    end
    Indep ~~~ FW
  ```

# VI. Implementation

Logic code is divided into two parts:

```text
domain/
  models
  repositories
  services
infrastructure/
  http
  instances
  repositories
```

- **Domain**
  - `models`: Create necessary models, types, or interfaces

    ![](./img-12.png)
  - `repositories`: All types and interfaces related to repositories (a repository is responsible for fetching data from various sources, such as web services, databases, or files)

    ![](./img-13.png)
  - `services`: Responsible for interacting with models and executing related actions (e.g., a method to check if a product can be added to the cart if stock > 0)

    ![](./img-14.png)
- **Infrastructufre**
  - `http`: Stores client-related objects (e.g., DTOs received from a repository)

    ![](./img-15.png)
  - `instances`: Instances of clients and repositories, considered the system’s entry point

    ![](./img-16.png)

    ![we can move easily from using axios to fetch or ajax by creating new instance for the new one](./img-17.png)

    we can move easily from using axios to fetch or ajax by creating new instance for the new one
  - `repositories`: Implements repositories defined in the domain

    ![](./img-18.png)

Example provided with VueJs

![](./img-19.png)

# VII. Summary

## Advantages:

✅ Organizes code around business rules, not frameworks or libraries

✅ Easy to control dependencies, only allowing inner layers to be depended on

✅ Supports testing and maintenance well

✅ Codebase is easy to extend

✅ Application is independent of technology evolution (libraries/frameworks)

✅ Reduces time spent choosing technology for the project

✅ Codebase can be shared across frontend, backend, and mobile apps

## Disadvantages:

❌ More complex code organization, takes more time

# VIII. References

- [Netflix tech blog on hexagonal architecture](https://netflixtechblog.com/ready-for-changes-with-hexagonal-architecture-b315ec967749)
- Other online resources
  - [Notist](https://on.notist.cloud/pdf/deck-dbe66987d567dd16.pdf)
  - [jmgarridopaz](https://jmgarridopaz.github.io/content/hexagonalarchitecture.html)

Thank you for reading. Happy coding 🙌
