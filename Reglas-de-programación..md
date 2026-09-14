# Guía de Laravel Pint

Laravel Pint es el formateador de código PHP del proyecto. Se instala como dependencia de desarrollo en `JeWeblryStore/composer.json` y actualmente se utiliza la versión definida por `laravel/pint: ^1.27`.

## Configuración actual

El proyecto no contiene `pint.json`, `.pint.json`, `pint.php` ni otro archivo de configuración de Pint. Por tanto, Pint utiliza su configuración integrada predeterminada, cuyo preset es `laravel`.

El preset Laravel aplica reglas de estilo PHP basadas en PHP-CS-Fixer y cubre principalmente:

* formato compatible con PSR-12 y las convenciones habituales de Laravel;
* indentación, espacios, saltos de línea y llaves;
* organización de imports y declaraciones;
* formato consistente de arrays, argumentos, operadores y estructuras de control;
* limpieza de sintaxis y ajustes de estilo que no cambian la lógica de la aplicación.

Pint solo formatea archivos PHP que encuentre en las rutas indicadas. No valida las reglas arquitectónicas de [CODING_GUIDELINES.md](CODING_GUIDELINES.md), como el uso de getters, el empaquetado `$viewData` o la carga ansiosa de relaciones.

## Comandos del proyecto

Ejecutar los comandos desde `JeWeblryStore`:

```bash
cd JeWeblryStore
```

Comprobar el formato sin modificar archivos:

```bash
./vendor/bin/pint --test
```

Aplicar el formato a todo el proyecto:

```bash
./vendor/bin/pint
```

Aplicar el formato solo a archivos modificados y no confirmados:

```bash
./vendor/bin/pint --dirty
```

Formatear una carpeta o archivo concreto:

```bash
./vendor/bin/pint app/Models
./vendor/bin/pint app/Http/Controllers
./vendor/bin/pint app/Models/Jewel.php
```

Mostrar más información durante la ejecución:

```bash
./vendor/bin/pint -v
```

## Configuración explícita

Si el proyecto necesita apartarse del preset predeterminado, debe añadirse un archivo `pint.json` en la raíz de `JeWeblryStore`. La configuración debe ser mínima y mantenerse alineada con las convenciones Laravel del proyecto.

Ejemplo:

```json
{
    "preset": "laravel"
}
```

Los presets se pueden consultar y seleccionar con `--preset`. También se puede indicar una configuración concreta con `--config=CONFIG`. La opción `--no-config` ignora los archivos de configuración encontrados.

## Checklist

Antes de entregar cambios:

1. Ejecutar `./vendor/bin/pint --test` para comprobar el formato.
2. Si falla, ejecutar `./vendor/bin/pint` y revisar los cambios generados.
3. Confirmar por separado las reglas de arquitectura en [CODING_GUIDELINES.md](CODING_GUIDELINES.md).