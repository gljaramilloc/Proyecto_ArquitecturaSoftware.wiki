#  JeWeblryStore — Core Documentation (Wiki)

Welcome to the official technical and architectural documentation for **JeWeblryStore**, an e-commerce web platform specialized in the exhibition, cataloging, commercialization, and end-to-end management of fine jewelry.

---

##  Documentation Index (Wiki Directory)

###  1. Team & Project Identity
* [Team Name & Logo](https://github.com/gljaramilloc/Proyecto_ArquitecturaSoftware.wiki.git) — Contributor profiles and project branding.

### 2. 👥 Team Members

| Name | Role / Responsibility | GitHub Profile |
| :--- | :--- | :--- |
| **Samuel Madrid Ossa** | Backend / Architect | [HardlinePizza21) |
| **David Felipe Rios ** | Developer 1 | [davidfra2) |
| **Gisel Lorena Jaramillo** | Developer 2 / Desing| [gljaramilloc) |
| **Johan Mesa Vanegas** | Developer 3| [cirkandia) |

###  3. Requirements & Domain Modeling
* [Definitive Verbal Model](Modelo-Verbal-Definitivo) — Business logic rules, functional specifications, and use cases.
* [Interesting Features](Funcionalidades-Interesantes) — Key technical highlights and platform capabilities.

###  4. Software Architecture & UML Design
* [MVC Architecture Diagram](Diagarama_MVC.md) — Interaction model across Routes, Controllers, Eloquent Models, and Blade Views.
* [Class Diagram](Class_Diagram.md) — Domain class structure, entities, and database relationships.
* [Sequence Diagram Flow](Sequence_Diagram_Flow.md) — Request lifecycle execution and interaction trace.

###  5. Coding Standards & Guidelines
* [Programming Style Guide](Guía-de-estilo-de-programación) — Naming conventions, code formatting, and PSR-12 compliance.
* [Programming Rules](Reglas-de-programación.) — Technical constraints and team development rules.

###  6. Showcase & User Interface
* [Screenshots](Pantallazos) — Visual walkthrough of the catalog, cart, checkout, and profile screens.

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