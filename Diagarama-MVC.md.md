```mermaid
graph TD
    %% Entidades externas
    Cliente((Navegador Web / Cliente))
    BD[(Base de Datos)]

    %% Servidor y Arquitectura
    subgraph Servidor [Servidor Web / Proyecto JeWeblryStore]
        
        Router([Enrutador<br>routes/web.php])
        
        subgraph Capas_MVC [Capas Modelo-Vista-Controlador]
            Controlador(Controlador<br>app/Http/Controllers)
            Modelo(Modelo Eloquent<br>app/Models)
            Vista(Vista Blade<br>resources/views)
        end
    end

    %% Flujo de la petición
    Cliente -- "1. Envía Petición HTTP" ----> Router
    Router -- "2. Asigna ruta y llama al método" ---> Controlador
    
    Controlador -- "3. Solicita/Actualiza datos" ---> Modelo
    Modelo <--> |"4. Lee/Escribe"| BD
    Modelo -- "5. Retorna Objetos/Colecciones" --> Controlador
    
    Controlador -- "6. Inyecta datos a la plantilla" --> Vista
    Vista -- "7. Compila y devuelve HTML/CSS" --> Cliente