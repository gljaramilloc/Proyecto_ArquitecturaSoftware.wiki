```mermaid
flowchart TD
    %% --- 1. CLIENTE ---
    subgraph S1 ["1. Capa Cliente (Frontend)"]
        Browser["Navegador Web<br/>(Petición HTTP: GET, POST, PUT)"]
    end

    %% --- 2. ENTRADA Y SEGURIDAD ---
    subgraph S2 ["2. Entrada, Enrutamiento y Middleware"]
        Router["routes/web.php<br/>(Mapeo de URIs)"]
        Middleware["Middleware: auth / SetLocale<br/>(Filtro de Sesión e Idioma)"]
        FormReq["Form Requests<br/>(StorePayment / UpdateProfile)"]
    end

    %% --- 3. CONTROLADORES ---
    subgraph S3 ["3. Capa Controlador (app/Http/Controllers)"]
        CartHome["CartController / HomeController"]
        OrderPay["OrderController / PaymentController"]
        UserAuth["ProfileController / Auth Controllers"]
    end

    %% --- 4. MODELO Y VISTA EN PARALELO ---
    subgraph S4A ["4A. Capa Modelo y Persistencia"]
        EloqModels["Modelos Eloquent:<br/>Jewel, Category, Order,<br/>OrderItem, Payment, Status, User"]
        DB[(Base de Datos SQL<br/>Tablas Relacionales)]
    end

    subgraph S4B ["4B. Capa Vista (resources/views)"]
        BladeViews["Vistas Blade:<br/>cart/, orders/, payments/,<br/>profile/, home/, auth/*"]
        Layout["Layout Base<br/>(layouts/app.blade.php)"]
    end

    %% --- 5. RESPUESTA Y SALIDA ---
    subgraph S5 ["5. Salida y Renderizado Final"]
        HTTPResponse["Respuesta HTTP (200 OK / 302)<br/>(HTML5 Compilado)"]
        DOMRender["Navegador del Usuario<br/>(Construcción del DOM y Vista Final)"]
    end

    %% --- ENLACES ESTRICTAMENTE DESCENDENTES ---
    Browser -->|"1. HTTP Request"| Router
    Router -->|"2. Filtra sesión"| Middleware
    Middleware -->|"3. Valida datos"| FormReq
    FormReq -->|"4. Despacha acción"| CartHome & OrderPay & UserAuth

    CartHome & OrderPay & UserAuth -->|"5. Consultas / CRUD"| EloqModels
    EloqModels <-->|"6. SQL Queries"| DB

    CartHome & OrderPay & UserAuth -->|"7. Inyecta datos"| BladeViews
    BladeViews --> Layout
    Layout -->|"8. Blade compila HTML"| HTTPResponse
    HTTPResponse -->|"9. Entrega respuesta"| DOMRender

    %% --- ESTILOS ---
    classDef client fill:#e0f2fe,stroke:#0284c7,stroke-width:1.5px,color:#0369a1;
    classDef route fill:#ede7f6,stroke:#5e35b1,stroke-width:1.5px,color:#311b92;
    classDef ctrl fill:#fffbeb,stroke:#d97706,stroke-width:1.5px,color:#92400e;
    classDef model fill:#ecfdf5,stroke:#059669,stroke-width:1.5px,color:#065f46;
    classDef view fill:#fdf2f8,stroke:#db2777,stroke-width:1.5px,color:#9d174d;
    classDef resp fill:#f0fdf4,stroke:#16a34a,stroke-width:1.5px,color:#14532d;
    classDef db fill:#f1f5f9,stroke:#475569,stroke-width:1.5px,color:#1e293b;

    class Browser client;
    class Router,Middleware,FormReq route;
    class CartHome,OrderPay,UserAuth ctrl;
    class EloqModels model;
    class DB db;
    class BladeViews,Layout view;
    class HTTPResponse,DOMRender resp;
```