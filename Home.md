#  JeWeblryStore — Core Documentation (Wiki)

Welcome to the official documentation and architectural hub for **JeWeblryStore**, an e-commerce web platform specialized in the exhibition, commercialization, and comprehensive management of fine jewelry pieces.

This space gathers the architectural foundations, data design, interactions between Model-View-Controller (MVC) components, functional modules, and the technical guidelines required to understand, maintain, and scale the system.

---

##  Table of Contents
1. [System Overview](#-system-overview)
2. [Software Architecture](#-software-architecture)
   - [MVC Pattern Implementation](#mvc-pattern-implementation)
   - [Architecture & Request Cycle Diagram](#architecture--request-cycle-diagram)
3. [Repository Structure](#-repository-structure.md)
4. [Core System Modules](#-core-system-modules)
   - [1. Authentication, Profiles, and Roles](#1-authentication-profiles-and-roles)
   - [2. Jewelry Catalog and Dynamic Filtering](#2-jewelry-catalog-and-dynamic-filtering)
   - [3. In-Memory Session Shopping Cart](#3-in-memory-session-shopping-cart)
   - [4. Order Management and Payment Gateway](#4-order-management-and-payment-gateway)
   - [5. Administration Panel (Backoffice)](#5-administration-panel-backoffice)
   - [6. Internationalization (i18n)](#6-internationalization-i18n)
5. [Data Model and Database](#-data-model-and-database)
   - [Entity-Relationship Diagram](#entity-relationship-diagram)
   - [Entity Descriptions](#entity-descriptions)
6. [High-Value Technical Features](#-high-value-technical-features)
7. [Installation and Setup Guide](#-installation-and-setup-guide)
8. [Coding Standards and Best Practices](#-coding-standards-and-best-practices)
9. [Quality Assurance and Testing](#-quality-assurance-and-testing)
10. [Wiki Page Index](#-wiki-page-index)

---

##  System Overview

**JeWeblryStore** was designed to offer a seamless, fast, and secure experience for both retail customers and inventory administrators. The solution implements:

* **Reactive and Modular Front-End:** Rendered using the **Blade** templating engine, complemented by reusable modular components and optimized styling with SCSS/Vite.
* **Robust Back-End:** Developed on the **Laravel 11** framework, applying single-responsibility principles, business logic encapsulation, and strict typing in PHP 8.2+.
* **Hybrid Persistence:** Utilizing a relational database for permanent entities (users, products, orders, transactions) combined with the `session driver` for volatile transactions like the shopping cart.

---

##  Software Architecture

### MVC Pattern Implementation
The application adopts an architecture based on the decoupled **Model-View-Controller (MVC)** pattern, enhanced with auxiliary service and validation layers:

1.  **Routing Layer (`routes/web.php`):** The entry point that intercepts every URI, verifies the localization middleware state (`SetLocale`), and directs traffic to the appropriate controller.
2.  **Controller Layer (`app/Http/Controllers/`):** Coordinates user interaction. It extracts parameters from the HTTP request, invokes validation rules in Form Requests (`app/Http/Requests/`), requests operations from models, and selects the proper view.
3.  **Model Layer (`app/Models/`):** Eloquent ORM classes that encapsulate business rules, local scopes (`active()`, `search()`), type casting, and database relationships (`hasMany`, `belongsTo`).
4.  **View Layer (`resources/views/`):** Blade templates that structure the DOM, hierarchically organized into layouts (`layouts/app.blade.php`), module-specific views, and reusable components.
5.  **Service Layer (`app/Services/`):** Handles specialized tasks isolated from web logic, such as image processing and uploading (`ImageUploadService`).

### Architecture & Request Cycle Diagram

```mermaid
flowchart TD
    classDef client fill:#2C3E50,stroke:#fff,color:#fff,stroke-width:2px;
    classDef router fill:#2980B9,stroke:#fff,color:#fff,stroke-width:2px;
    classDef box fill:#1A252F,stroke:#4E5D6C,color:#ECF0F1;
    classDef db fill:#D35400,stroke:#fff,color:#fff,stroke-width:2px;
    classDef res fill:#27AE60,stroke:#fff,color:#fff,stroke-width:2px;

    ClientIn((Web Browser<br>HTTP Request)):::client
    Router([Web Router<br>routes/web.php]):::router

    ClientIn --> Router

    subgraph Controllers [1. Controller Layer - app/Http/Controllers/]
        direction LR
        AuthC[Auth Controllers]
        AdminC[Admin Controllers]
        ShopC[Shop Controllers]
    end
    class Controllers box

    Router -->|/login, /register| AuthC
    Router -->|/admin/*| AdminC
    Router -->|/, /jewels, /cart, /orders| ShopC

    subgraph Models [2. Eloquent Model Layer - app/Models/]
        direction LR
        UserM[User]
        JewelM[Jewel & Category]
        OrderM[Order & Payment]
    end
    class Models box

    AuthC --> UserM
    AdminC --> JewelM
    ShopC --> JewelM & OrderM

    DB[(Relational Database)]:::db
    UserM & JewelM & OrderM <--> DB

    subgraph Views [3. Presentation Layer - resources/views/]
        direction LR
        AuthV[Auth Views]
        AdminV[Admin Views]
        ShopV[Store & Home Views]
    end
    class Views box

    AuthC --> AuthV
    AdminC --> AdminV
    ShopC --> ShopV

    Response([Unified HTTP Response<br>HTML / CSS / JS]):::router
    AuthV & AdminV & ShopV --> Response

    ClientOut((Web Browser<br>Renders View)):::res
    Response --> ClientOut
```
