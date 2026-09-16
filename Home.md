#  JeWeblryStore — Documentación Central (Wiki)

Bienvenido a la documentación técnica y arquitectónica oficial de **JeWeblryStore**, una plataforma web de comercio electrónico especializada en la exhibición, catalogación, comercialización y gestión integral de piezas de joyería fina.

---

##  Tabla de Contenidos
1. [Visión General del Sistema](#-1-visión-general-del-sistema)
2. [Integrantes del equipo]
3. [Arquitectura de Software (MVC)](#-2-arquitectura-de-software-mvc)
4. [Estructura del Proyecto](#-3-estructura-del-proyecto)
5. [Módulos Principales](#-4-módulos-principales)
6. [Modelo de Datos y Persistencia](#-5-modelo-de-datos-y-persistencia)
7. [Guía de Instalación y Configuración Local](#-6-guía-de-instalación-y-configuración-local)
8. [Estándares y Buenas Prácticas](#-7-estándares-y-buenas-prácticas)
9. [Índice de Páginas de la Wiki](#-8-índice-de-páginas-de-la-wiki)

---

##  1. Visión General del Sistema

El sistema está diseñado bajo un enfoque modular, robusto y escalable para aplicaciones transaccionales de venta en línea:

* **Back-End:** Desarrollado sobre **PHP 8.2+** utilizando el framework **Laravel 11**.
* **Front-End:** Interfaz web renderizada en servidor mediante plantillas **Blade**, estilizada con **SCSS** y empaquetada con **Vite**.
* **Persistencia y Sesiones:** 
  * Base de datos relacional para entidades de negocio persistentes (usuarios, catálogo de productos, órdenes y pagos).
  * Manejador de sesiones en memoria para transacciones intermedias y volátiles como el carrito de compras.

---

##  2. Arquitectura de Software (MVC)

La aplicación implementa el patrón de diseño **Modelo-Vista-Controlador (MVC)** nativo de Laravel, asegurando la separación clara de responsabilidades:

```mermaid
flowchart LR
    Cliente([Navegador / Cliente]) -->|Petición HTTP| Router[Rutas: web.php]
    Router -->|Middleware / Validación| Controller[Controladores]
    Controller <-->|Consultas ORM| Model[Modelos Eloquent]
    Model <-->|Persistencia SQL| DB[(Base de Datos)]
    Controller -->|Inyección de Datos| View[Vistas Blade]
    View -->|Respuesta HTML| Cliente