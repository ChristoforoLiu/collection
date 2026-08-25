# AGENTS.md

## Cursor Cloud specific instructions

This repository is a single standalone PHP library (`hyperf/collection`, extracted from the Hyperf monorepo). It is **not** a deployable app: there is no web server, database, or long-running service. "Running the app" means exercising the library from a PHP script and running the PHPUnit suite.

### Toolchain
- PHP 8.3 CLI and Composer are installed as system dependencies (not part of the repo). The startup update script runs `composer install`.
- Dependencies live in `vendor/` (gitignored). `composer.lock` is committed for reproducible installs.

### Standalone test setup (non-obvious)
Upstream, these tests run from the Hyperf monorepo root, so the split package ships **without** `require-dev`, a PHPUnit config, or a bootstrap. This repo adds them so it is testable on its own:
- `require-dev` in `composer.json` pulls in PHPUnit, Mockery, Carbon, Monolog, and the `hyperf/*` packages the tests import.
- `phpunit.xml` uses `bootstrap.php`, which defines the `BASE_PATH` constant. `ArrTest::testArrMerge` references `BASE_PATH`; without it that single test errors. Do not remove `bootstrap.php`.

### Common commands
- Run tests: `vendor/bin/phpunit`
- Lint (syntax check, no linter configured): `find src tests -name '*.php' -print0 | xargs -0 -n1 php -l`
- Quick manual check: write a script that `require`s `vendor/autoload.php` and use `collect()`, `Hyperf\Collection\Arr`, `LazyCollection`, etc.

There is no build step (library code is autoloaded via Composer PSR-4).
