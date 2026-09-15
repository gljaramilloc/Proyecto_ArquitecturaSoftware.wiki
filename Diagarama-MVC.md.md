```mermaid
flowchart TB

    %% --- CLIENTE ---
    subgraph CLIENTE ["Lado del Cliente"]
        Browser["Navegador Web<br/>(Peticiones HTTP: GET, POST, PUT)"]
    end

    %% --- SERVIDOR ---
    subgraph SERVIDOR ["Lado del Servidor (Laravel Framework)"]

        subgraph ENRUTAMIENTO ["Capa de Entrada & Enrutamiento (routes/web.php)"]
            Router["Web Router<br/><code>/cart</code>, <code>/orders</code>, <code>/profile</code>, <code>/payments</code>..."]
            Middleware["Middleware: <code>auth</code>"]
            FormRequests["Form Requests (Validación)<br/><code>StorePaymentRequest</code><br/><code>UpdateProfileRequest</code>"]
        end

        subgraph MVC ["Patrón Modelo - Vista - Controlador"]
            
            subgraph CONTROLADORES ["Controladores (app/Http/Controllers)"]
                CartCtrl["CartController"]
                OrderCtrl["OrderController"]
                PaymentCtrl["PaymentController"]
                ProfileCtrl["ProfileController"]
                HomeCtrl["HomeController"]
                LangCtrl["LanguageController"]
            end

            subgraph MODELOS ["Modelos Eloquent (app/Models)"]
                Jewel["Jewel"]
                Category["Category"]
                Order["Order"]
                OrderItem["OrderItem"]
                Payment["Payment"]
                Status["Status"]
                User["User"]
            end

            subgraph VISTAS ["Vistas Blade (resources/views)"]
                VHome["home/ (*.blade.php)"]
                VCart["cart/index.blade.php"]
                VOrders["orders/ (index, show)"]
                VPayments["payments/ (create, show)"]
                VProfile["profile/edit.blade.php"]
            end
        end

        subgraph PERSISTENCIA ["Capa de Datos"]
            DB[(Base de Datos SQL<br/>Tablas: jewels, orders, order_items, payments...)]
        end

    end

    %% --- CONEXIONES CLIENTE-SERVIDOR ---
    Browser -->|"1. HTTP Request (URI + Verbo)"| Router
    Router --> Middleware
    Middleware --> FormRequests
    FormRequests -->|"2. Despacho a método"| CONTROLADORES

    %% --- CONTROLADORES A MODELOS ---
    CartCtrl & OrderCtrl & PaymentCtrl & ProfileCtrl -->|"3. Operaciones CRUD / Consultas"| MODELOS
    MODELOS -->|"4. Queries SQL (Eloquent ORM)"| DB
    DB -->|"5. Filas / Resultados"| MODELOS
    MODELOS -->|"6. Instancias y colecciones"| CONTROLADORES

    %% --- CONTROLADORES A VISTAS ---
    CONTROLADORES -->|"7. Inyecta datos (view('ruta', $data))"| VISTAS
    VISTAS --->|"8. HTML compilado por Blade"| CONTROLADORES

    %% --- RESPUESTA AL CLIENTE ---
    CONTROLADORES -->|"9. HTTP Response (Status 200/302 + HTML)"| Browser

    %% --- ESTILOS ---
    classDef client fill:#e1f5fe,stroke:#0288d1,stroke-width:2px,color:#01579b;
    classDef route fill:#ede7f6,stroke:#5e35b1,stroke-width:2px,color:#311b92;
    classDef ctrl fill:#fff3e0,stroke:#f57c00,stroke-width:2px,color:#e65100;
    classDef model fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px,color:#1b5e20;
    classDef view fill:#fce4ec,stroke:#c2185b,stroke-width:2px,color:#880e4f;
    classDef db fill:#f5f5f5,stroke:#424242,stroke-width:2px,color:#212121;

    class Browser client;
    class Router,Middleware,FormRequests route;
    class CartCtrl,OrderCtrl,PaymentCtrl,ProfileCtrl,HomeCtrl,LangCtrl ctrl;
    class Jewel,Category,Order,OrderItem,Payment,Status,User model;
    class VHome,VCart,VOrders,VPayments,VProfile view;
    class DB db;
    ...
```