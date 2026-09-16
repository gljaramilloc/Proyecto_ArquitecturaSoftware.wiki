#  JeWeblryStore — Core Documentation (Wiki)

Welcome to the official technical and architectural documentation for **JeWeblryStore**, an e-commerce web platform specialized in the exhibition, cataloging, commercialization, and end-to-end management of fine jewelry.

---

##  Documentation Index (Wiki Directory)

###  1. Team & Project Identity
* [Team Name & Logo](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware/wiki/Team-name-and-Team-Logo) — Contributor profiles and project branding.

### 2. 👥 Team Members

| Name | Role / Responsibility | GitHub Profile |
| :--- | :--- | :--- |
| **Samuel Madrid Ossa** | Developer 1 / Architect | [@HardlinePizza21](https://github.com/HardlinePizza21) |
| **David Felipe Rios** | Developer 2 | [@davidfra2](https://github.com/davidfra2) |
| **Gisel Lorena Jaramillo** | Developer 3 / Design | [@gljaramilloc](https://github.com/gljaramilloc) |
| **Johan Mesa Vanegas** | Developer 4 | [@cirkandia](https://github.com/cirkandia) |

###  3. Requirements & Domain Modeling
* [Definitive Verbal Model](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware/wiki/Definitive-Verbal-Model) — Business logic rules, functional specifications, and use cases.
* [Interesting Features](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware/wiki/Interesting-Features) — Key technical highlights and platform capabilities.

###  4. Software Architecture & UML Design
* [MVC Architecture Diagram](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware/wiki/MVC_Diagram.md) — Interaction model across Routes, Controllers, Eloquent Models, and Blade Views.
* [Class Diagram](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware/wiki/Class_Diagram.md) — Domain class structure, entities, and database relationships.
* [Sequence Diagram Flow](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware/wiki/Sequence_Diagram_Flow.md) — Request lifecycle execution and interaction trace.

###  5. Coding Standards & Guidelines
* [Programming Style Guide](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware/wiki/Programming-Style-Guide) — Naming conventions, code formatting, and PSR-12 compliance.
* [Programming Rules](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware/wiki/Programming-Rules) — Technical constraints and team development rules.

###  6. Showcase & User Interface
* [Screenshots](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware/wiki/Screenshots) — Visual walkthrough of the catalog, cart, checkout, and profile screens.

---

##  7. Software Architecture (MVC)

The application follows the native **Model-View-Controller (MVC)** architectural pattern in Laravel, ensuring clear separation of concerns:

```mermaid
flowchart LR
    Client([Browser / Client]) -->|HTTP Request| Router[Routes: web.php]
    Router -->|Middleware / Validation| Controller[Controllers]
    Controller <-->|ORM Queries| Model[Eloquent Models]
    Model <-->|SQL Persistence| DB[(Database)]
    Controller -->|Data Injection| View[Blade Views]
    View -->|HTML Response| Client