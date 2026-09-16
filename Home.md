#  JeWeblryStore — Core Documentation (Wiki)

Welcome to the official technical and architectural documentation for **JeWeblryStore**, an e-commerce web platform specialized in the exhibition, cataloging, commercialization, and end-to-end management of fine jewelry.

---

##  Table of Contents
1. [System Overview](#-1-system-overview)
2. [Software Architecture (MVC)](#-2-software-architecture-mvc)
3. [Project Structure](#-3-project-structure)
4. [Core System Modules](#-4-core-system-modules)
5. [Data Model and Persistence](#-5-data-model-and-persistence)
6. [Local Installation and Setup Guide](#-6-local-installation-and-setup-guide)
7. [Coding Standards and Best Practices](#-7-coding-standards-and-best-practices)
8. [Wiki Page Index](#-8-wiki-page-index)

---

##  1. System Overview

The system is designed with a modular, robust, and scalable approach tailored for transactional e-commerce workflows:

* **Back-End:** Built with **PHP 8.2+** using the **Laravel 11** framework.
* **Front-End:** Server-rendered interface using **Blade** templates, styled with **SCSS**, and bundled via **Vite**.
* **Persistence & Sessions:**
  * Relational database for persistent business domain entities (users, product catalog, orders, and payments).
  * In-memory session driver for volatile client transactions such as the shopping cart.

---

##  2. Software Architecture (MVC)

The application follows the native **Model-View-Controller (MVC)** architectural pattern in Laravel, ensuring clear separation of concerns:

```mermaid
flowchart LR
    Client([Browser / Client]) -->|HTTP Request| Router[Routes: web.php]
    Router -->|Middleware / Validation| Controller[Controllers]
    Controller <-->|ORM Queries| Model[Eloquent Models]
    Model <-->|SQL Persistence| DB[(Database)]
    Controller -->|Data Injection| View[Blade Views]
    View -->|HTML Response| Client