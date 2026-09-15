## Descripción general

JeWeblryStore es un ecommerce genérico de joyas que permite a los usuarios explorar un catálogo de productos organizados por categorías, agregarlos a un carrito de compras, y completar la compra registrando el pago correspondiente. El sistema mantiene un historial de las compras realizadas por cada usuario y ofrece un panel administrativo para la gestión del inventario.

## Alcance

El proyecto cubre el ciclo completo de una compra en línea:

**Catálogo y navegación:** los usuarios pueden explorar las joyas disponibles, filtrarlas por categoría, y buscarlas por nombre.
**Carrito de compras:** los usuarios agregan y quitan productos de su carrito antes de confirmar la compra, sin necesidad de crear una orden hasta el momento del checkout.
**Gestión de órdenes:** al completar el checkout, el contenido del carrito se convierte en una orden formal, compuesta por uno o más ítems de orden, cada uno asociado a una joya específica y su cantidad.
Pagos: cada orden puede tener asociado un único registro de pago, con su método, monto, fecha y estado.
**Historial de compras:** los usuarios autenticados pueden consultar sus órdenes pasadas, junto con el detalle de los productos comprados y el estado de su pago.
**Administración:** un usuario con rol de administrador puede gestionar el catálogo (crear, editar y desactivar categorías y joyas) desde una sección separada de la aplicación.
**Autenticación:** el sistema distingue entre usuarios autenticados y visitantes, restringiendo las acciones de compra y gestión de perfil a quienes tienen una cuenta activa.

Quedan fuera del alcance de este entregable: procesamiento real de pagos con pasarelas externas, envíos y logística, y reseñas o calificaciones de productos.

## Actores involucrados
**Usuario final (cliente):** cualquier persona que navega el catálogo, se registra, inicia sesión, gestiona su perfil, realiza compras y consulta su historial de órdenes.
Administrador: usuario con permisos elevados encargado de mantener actualizado el catálogo de productos (categorías y joyas) del que dependen las compras de los usuarios finales.
Beneficio de la propuesta

JeWeblryStore ofrece una solución simple y funcional para que un negocio de joyería pueda operar una tienda en línea sin depender de **plataformas de terceros:** controla directamente su catálogo, sus categorías, y el registro de cada venta. Para el usuario final, centraliza en un solo lugar la exploración de productos, la compra, y el seguimiento de sus pedidos anteriores, sin fricciones adicionales como registros complejos o pasos innecesarios en el checkout.