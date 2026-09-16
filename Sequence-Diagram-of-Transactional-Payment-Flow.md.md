```mermaid
graph TD
    %% Inicio del flujo
    Navegador((Navegador Web))

    %% Enrutamiento
    subgraph Enrutamiento [Capa de Enrutamiento]
        Rutas(Rutas Web<br>routes/)
    end

    %% Controladores específicos del proyecto
    subgraph Capa_Controladores [Capa de Controladores]
        AuthC[Auth Controllers<br>Login, Register, etc.]
        AdminC[Admin Controllers<br>AdminJewel, AdminCategory]
        ShopC[Tienda Controllers<br>Jewel, Category, Order, Cart]
    end

    %% Modelos específicos
    subgraph Capa_Modelos [Capa de Modelos]
        UserM[User]
        JewelM[Jewel & Category]
        OrderM[Order & Payment]
    end

    %% Vistas
    subgraph Capa_Vistas [Capa de Vistas]
        BladeViews[Plantillas Blade<br>.blade.php]
    end

    %% Base de datos
    DB[(Base de Datos)]

    %% Interacciones paso a paso
    Navegador -- "1. Petición URL (GET/POST)" --> Rutas
    
    Rutas -- "2. Asigna ruta de autenticación" --> AuthC
    Rutas -- "2. Asigna ruta de administración" --> AdminC
    Rutas -- "2. Asigna ruta de compras/catálogo" --> ShopC

    AuthC -- "3. Verifica credenciales" --> UserM
    AdminC -- "3. Gestiona inventario" --> JewelM
    ShopC -- "3. Consulta joyas / Crea pedidos" --> JewelM
    ShopC -- "3. Procesa compras" --> OrderM

    UserM -. "Interactúa" .- DB
    JewelM -. "Interactúa" .- DB
    OrderM -. "Interactúa" .- DB

    AuthC -- "4. Envía variables" ---> BladeViews
    AdminC -- "4. Envía variables" ---> BladeViews
    ShopC -- "4. Envía variables" ---> BladeViews

    BladeViews -- "5. Renderiza vista final" --> Navegador