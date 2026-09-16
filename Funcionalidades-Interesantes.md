# Wiki: Funcionalidades Interesantes

Esta página documenta las cuatro funcionalidades principales del proyecto **JeWeblryStore**, detallando su propósito, la lógica detrás de ellas y su ubicación exacta en el código fuente.

---

## 1. Búsqueda por categoría y nombre
Permite a los usuarios filtrar y encontrar joyas específicas dentro del catálogo de la tienda, ya sea por su nombre(completo o partes de el) o por categoría(se despliega un menú que muestra las categorías existentes en la página para que el usuario escoja una opción) optimizando la experiencia de usuario al navegar por el inventario.

*   **Modelo:** `app/Models/Jewel.php `
*   **Línea exacta:** `[202]` (Método `scopeSearch` )
*   **Vista:** `resources/views/jewels/index.blade.php`
*   **Línea exacta:** `[14]` (Formulario `<form>` de búsqueda)
*   **Controlador:** `app/Http/Controllers/JewelController.php`
*   **Línea exacta:** `[16]` (Método `index`)

## 2. Carrito de Compras (Sesión)
Maneja la lógica para agregar o quitar joyas al carrito utilizando variables de sesión (`session()->put('cart', [...])`). Esta funcionalidad es dinámica y no requiere interactuar con una tabla en la base de datos hasta que el usuario decida pagar. Al hacer el *checkout*, el contenido íntegro del carrito se convierte en una entidad `Order` con sus correspondientes `OrderItem`.

*   **Archivo:** `app/Http/Controllers/CartController.php`
*   **Línea exacta:** `[105 , 49]` (Métodos de agregación y eliminación)

## 3. Top 3 Joyas Más Vendidas
Muestra en la vista pública (página de inicio) las tres joyas con mayor volumen de ventas. Su implementación requiere una consulta a la base de datos que agrupa los registros del modelo `OrderItem` por `jewel_id`, suma las cantidades vendidas totales, ordena los resultados de forma descendente y aplica un límite de 3.

*   **Archivo:** `app/Http/Controllers/HomeController.php`
*   **Línea exacta:** `[10]` (Método `index`)

## 4. Historial de Compras
Permite a los usuarios autenticados consultar las compras que han realizado en el pasado. Utiliza la arquitectura MVC donde una `Order` tiene una relación `hasMany` con `OrderItem`, y cada `OrderItem` pertenece (`belongsTo`) a una `Order` y a una `Jewel`, mostrando así el detalle completo de cada transacción.

*   **Archivo:** `app/Http/Controllers/OrderController.php`
*   **Línea exacta:** `[16]` (Método `index` para usuarios autenticados)

---
*Documentación generada para la arquitectura interna de JeWeblryStore.*