```mermaid
flowchart TD
    subgraph CLIENTE["1. Capa Cliente (Frontend / Navegador)"]
        UI["Interfaz de Usuario (Navegador Web)"]
        Assets["Assets Estáticos (CSS, JS, Imágenes)"]
    end

    subgraph SERVIDOR["2. Capa Servidor & Enrutamiento (HTTP Entrypoint)"]
        WebServer["Servidor Web (Apache / Nginx / Artisan Serve)"]
        FrontController["Punto de Entrada (public/index.php)"]
        Router["Enrutador Laravel (routes/web.php)"]
        Middleware["Middlewares (SetLocale, Auth, Session)"]
    end

    subgraph CONTROLADOR["3. Capa Controlador (Lógica de Aplicación)"]
        FormRequests["Validación (Form Requests: StoreJewelRequest, etc.)"]
        StoreControllers["Controladores Tienda (JewelController, CartController, OrderController)"]
        AdminControllers["Controladores Admin (AdminJewelController, AdminCategoryController)"]
        AuthControllers["Controladores Auth (Login, Register, Password)"]
        Services["Servicios (ImageUploadService)"]
    end

    subgraph MODELO["4. Capa Modelo (Datos y Lógica de Negocio)"]
        EloquentModels["Modelos Eloquent (Jewel, Category, Order, OrderItem, Payment, User, Status)"]
        Database[("Base de Datos Relacional (MySQL / SQLite)")]
    end

    subgraph VISTA["5. Capa Vista (Motor de Plantillas Blade)"]
        BladeLayouts["Plantillas Base (layouts/app.blade.php)"]
        BladeViews["Vistas de Páginas (Home, Jewels, Cart, Orders, Admin)"]
        LangFiles["Traducciones (lang/es, lang/en)"]
    end

    %% Relaciones
    UI -->|"Petición HTTP (GET, POST, PUT, DELETE)"| WebServer
    WebServer --> FrontController
    FrontController --> Router
    Router --> Middleware
    Middleware --> FormRequests
    FormRequests --> StoreControllers
    FormRequests --> AdminControllers
    Middleware --> AuthControllers

    StoreControllers --> Services
    AdminControllers --> Services

    StoreControllers -->|"Consulta / Mutación"| EloquentModels
    AdminControllers -->|"Consulta / Mutación"| EloquentModels
    AuthControllers -->|"Consulta / Mutación"| EloquentModels

    EloquentModels <-->|"Consultas SQL / ORM"| Database

    StoreControllers -.->|"Inyecta datos en"| BladeViews
    AdminControllers -.->|"Inyecta datos en"| BladeViews
    AuthControllers -.->|"Inyecta datos en"| BladeViews

    BladeViews --> BladeLayouts
    LangFiles -.-> BladeViews
    BladeLayouts -->|"HTML Renderizado"| UI
    Assets -.-> UI
```