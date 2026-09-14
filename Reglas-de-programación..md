# Guías de Arquitectura y Patrones

Este documento contiene únicamente los patrones arquitectónicos y las reglas de separación de responsabilidades del proyecto. Las reglas automáticas de formato PHP se documentan en [LARAVEL_PINT_GUIDELINES.md](LARAVEL_PINT_GUIDELINES.md).

## Rutas

En [JeWeblryStore/routes/web.php](JeWeblryStore/routes/web.php), las rutas solo deben dirigir las solicitudes hacia métodos de controladores.

* No incluir lógica de negocio, cálculos, cierres que retornen vistas ni respuestas directas.
* Mantener un único estilo de declaración de rutas en todo el proyecto.
* Usar `Route::resource()` cuando el recurso implemente las cinco operaciones CRUD estándar: `index`, `create`, `store`, `show` y `destroy`.

## Controladores

Los controladores coordinan la solicitud y delegan el trabajo a la capa correspondiente, sin contener elementos visuales ni HTML.

* Empaquetar todos los datos enviados a una vista en un único arreglo asociativo, normalmente `$viewData`.
* Declarar explícitamente los tipos de argumentos y el tipo de retorno de todos los métodos.
* Delegar la validación de formularios a clases `Form Request` en `App\Http\Requests`.
* Extraer la lógica repetida a una clase o servicio compartido.
* Importar modelos, requests y clases con directivas `use` al inicio del archivo.

## Modelos y encapsulamiento

Los modelos de [JeWeblryStore/app/Models](JeWeblryStore/app/Models) son la frontera de acceso a los datos de Eloquent.

* Incluir en la cabecera de cada modelo un docblock `@property` con todas sus columnas y tipos.
* Definir getters y setters tradicionales para todos los atributos, incluyendo `createdAt`, `updatedAt` y las claves foráneas.
* No acceder directamente a propiedades de un modelo. Leer mediante getters o `getAttribute()` y modificar mediante setters o `setAttribute()`.
* Declarar explícitamente `$fillable` o `$guarded` para controlar la asignación masiva.
* Encapsular las relaciones con getters explícitos, como `getComments()` o `getJewels()`, en lugar de consumir propiedades mágicas de Eloquent.
* Aplicar carga ansiosa con `with([...])` antes de iterar relaciones para evitar consultas N+1.

## Vistas Blade

Las vistas en [JeWeblryStore/resources/views](JeWeblryStore/resources/views) pertenecen exclusivamente a la capa de presentación.

* Usar Blade y sus directivas; no escribir bloques de PHP puro.
* Leer los atributos de modelos mediante sus getters y nunca mediante propiedades directas.
* No incluir texto estático en el HTML. Usar archivos de traducción mediante `__('file.key')` o `@lang('file.key')`.
* Todas las pantallas deben incluir el componente `<x-language-switch />`, preferiblemente desde el layout principal.
* Las cadenas nuevas deben registrarse tanto en inglés como en español.
