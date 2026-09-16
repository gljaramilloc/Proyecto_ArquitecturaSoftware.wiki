# Laravel Pint Guide

Laravel Pint is the project's PHP code formatter. It is installed as a development dependency in `JeWeblryStore/composer.json`, and the version currently in use is the one defined by `laravel/pint: ^1.27`.

## Current Configuration

The project does not contain a `pint.json`, `.pint.json`, `pint.php`, or any other Pint configuration file. Therefore, Pint uses its built-in default configuration, whose preset is `laravel`.

The Laravel preset applies PHP style rules based on PHP-CS-Fixer and mainly covers:

* PSR-12-compliant formatting and common Laravel conventions;
* indentation, spacing, line breaks, and braces;
* organization of imports and declarations;
* consistent formatting of arrays, arguments, operators, and control structures;
* syntax cleanup and style adjustments that don't change the application's logic.

Pint only formats PHP files it finds in the specified paths. It does not validate the architectural rules from [CODING_GUIDELINES.md](CODING_GUIDELINES.md), such as the use of getters, `$viewData` packaging, or eager loading of relationships.

## Project Commands

Run the commands from `JeWeblryStore`:

```bash
cd JeWeblryStore
```

Check formatting without modifying files:

```bash
./vendor/bin/pint --test
```

Apply formatting to the entire project:

```bash
./vendor/bin/pint
```

Apply formatting only to modified, uncommitted files:

```bash
./vendor/bin/pint --dirty
```

Format a specific folder or file:

```bash
./vendor/bin/pint app/Models
./vendor/bin/pint app/Http/Controllers
./vendor/bin/pint app/Models/Jewel.php
```

Show more information during execution:

```bash
./vendor/bin/pint -v
```

## Explicit Configuration

If the project needs to deviate from the default preset, a `pint.json` file must be added at the root of `JeWeblryStore`. The configuration should be minimal and stay aligned with the project's Laravel conventions.

Example:

```json
{
    "preset": "laravel"
}
```

Presets can be reviewed and selected with `--preset`. A specific configuration can also be specified with `--config=CONFIG`. The `--no-config` option ignores any configuration files found.

## Checklist

Before submitting changes:

1. Run `./vendor/bin/pint --test` to check formatting.
2. If it fails, run `./vendor/bin/pint` and review the generated changes.
3. Confirm the architecture rules separately in [CODING_GUIDELINES.md](CODING_GUIDELINES.md).