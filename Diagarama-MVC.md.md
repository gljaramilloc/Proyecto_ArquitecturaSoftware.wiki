```mermaid
flowchart TB
    %% --- CLIENT SIDE ---
    subgraph CLIENT ["Client Side"]
        Browser["Web Browser<br/>(HTTP Requests: GET, POST, PUT)"]
    end

    %% --- SERVER SIDE ---
    subgraph SERVER ["Server Side (Laravel Framework)"]

        subgraph ROUTING ["Entry & Routing Layer (routes/web.php)"]
            Router["Web Router<br/><code>/cart</code>, <code>/orders</code>, <code>/profile</code>, <code>/payments</code>..."]
            Middleware["Middleware: <code>auth</code>"]
            FormRequests["Form Requests (Validation)<br/><code>StorePaymentRequest</code><br/><code>UpdateProfileRequest</code>"]
        end

        subgraph MVC ["Model - View - Controller (MVC)"]
            
            subgraph CONTROLLERS ["Controllers Layer (app/Http/Controllers)"]
                CartCtrl["CartController"]
                OrderCtrl["OrderController"]
                PaymentCtrl["PaymentController"]
                ProfileCtrl["ProfileController"]
                HomeCtrl["HomeController"]
                LangCtrl["LanguageController"]
            end

            subgraph MODELS ["Eloquent Models Layer (app/Models)"]
                Jewel["Jewel"]
                Category["Category"]
                Order["Order"]
                OrderItem["OrderItem"]
                Payment["Payment"]
                Status["Status"]
                User["User"]
            end

            subgraph VIEWS ["Blade Views Layer (resources/views)"]
                VHome["home/ (*.blade.php)"]
                VCart["cart/index.blade.php"]
                VOrders["orders/ (index, show)"]
                VPayments["payments/ (create, show)"]
                VProfile["profile/edit.blade.php"]
            end
        end

        subgraph PERSISTENCE ["Persistence / Database Layer"]
            DB[(Relational SQL Database<br/>Tables: jewels, orders, order_items, payments...)]
        end

    end

    %% --- CLIENT-SERVER INTERACTIONS ---
    Browser -->|"1. HTTP Request (URI + HTTP Verb)"| Router
    Router --> Middleware
    Middleware --> FormRequests
    FormRequests -->|"2. Dispatches to controller action"| CONTROLLERS

    %% --- CONTROLLERS TO MODELS ---
    CartCtrl & OrderCtrl & PaymentCtrl & ProfileCtrl -->|"3. Query / CRUD operations"| MODELS
    MODELS -->|"4. SQL Queries (Eloquent ORM)"| DB
    DB -->|"5. Rows / Records"| MODELS
    MODELS -->|"6. Model instances & collections"| CONTROLLERS

    %% --- CONTROLLERS TO VIEWS ---
    CONTROLLERS -->|"7. Injects data (view('route', $data))"| VIEWS
    VIEWS ---->|"8. HTML compiled by Blade Engine"| CONTROLLERS

    %% --- RESPONSE TO CLIENT ---
    CONTROLLERS -->|"9. HTTP Response (Status 200/302 + HTML)"| Browser

    %% --- STYLING ---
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
```