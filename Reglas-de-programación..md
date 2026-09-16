# Architecture and Pattern Guidelines

This document contains only the architectural patterns and separation-of-responsibilities rules for the project. Automatic PHP formatting rules are documented in [LARAVEL_PINT_GUIDELINES.md](LARAVEL_PINT_GUIDELINES.md).

## Routes

In [JeWeblryStore/routes/web.php](JeWeblryStore/routes/web.php), routes must only direct requests to controller methods.

* Do not include business logic, calculations, closures that return views, or direct responses.
* Maintain a single route declaration style throughout the project.
* Use `Route::resource()` when the resource implements the five standard CRUD operations: `index`, `create`, `store`, `show`, and `destroy`.

## Controllers

Controllers coordinate the request and delegate work to the appropriate layer, without containing visual elements or HTML.

* Package all data sent to a view into a single associative array, typically `$viewData`.
* Explicitly declare argument types and the return type for all methods.
* Delegate form validation to `Form Request` classes in `App\Http\Requests`.
* Extract repeated logic into a shared class or service.
* Import models, requests, and classes with `use` directives at the top of the file.

## Models and Encapsulation

The models in [JeWeblryStore/app/Models](JeWeblryStore/app/Models) are the access boundary for Eloquent data.

* Include an `@property` docblock at the top of each model listing all its columns and types.
* Define traditional getters and setters for all attributes, including `createdAt`, `updatedAt`, and foreign keys.
* Do not access a model's properties directly. Read via getters or `getAttribute()`, and modify via setters or `setAttribute()`.
* Explicitly declare `$fillable` or `$guarded` to control mass assignment.
* Encapsulate relationships with explicit getters, such as `getComments()` or `getJewels()`, instead of consuming Eloquent's magic properties.
* Apply eager loading with `with([...])` before iterating relationships to avoid N+1 queries.

## Blade Views

The views in [JeWeblryStore/resources/views](JeWeblryStore/resources/views) belong exclusively to the presentation layer.

* Use Blade and its directives; do not write plain PHP blocks.
* Read model attributes through their getters, never through direct properties.
* Do not include static text in the HTML. Use translation files via `__('file.key')` or `@lang('file.key')`.
* All screens must include the `<x-language-switch />` component, preferably from the main layout.
* New strings must be registered in both English and Spanish.