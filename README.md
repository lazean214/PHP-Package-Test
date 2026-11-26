# PHP-Package-Test (`lazean214/ecommerce`)

A Composer package scaffold generated from the Laravel Package Boilerplate. Despite the package name "ecommerce", it contains **no e-commerce functionality** — it is an untouched starter skeleton demonstrating Laravel auto-discovery, a facade, a service provider, config publishing and a PHPUnit smoke test. Last commit: September 2021.

## What the code actually does

- `Lazean214\Ecommerce\Ecommerce` — main class with one `test()` method returning the string `this is just a test`.
- `EcommerceFacade` — Laravel facade resolving the container key `ecommerce`.
- `EcommerceServiceProvider` — merges an empty `config/config.php`, binds `ecommerce` as a singleton returning `new Ecommerce`, and in console mode publishes that config to `config/ecommerce.php`.
- `tests/ExampleTest.php` — an Orchestra Testbench test that only asserts `true`.
- `config/config.php` — returns an empty array; all view/asset/translation/migration publishing is commented out.

There is no cart, catalog, checkout, model, or command code in `src/`.

## Stack / requirements

- PHP `^7.1`; `illuminate/support` `^6.0` (Laravel 6 service provider + facade).
- Dev: `orchestra/testbench` `^4.0`, `phpunit/phpunit` `^8.0`.
- PSR-4 autoload: `Lazean214\Ecommerce\` → `src/`.

## Layout

```
composer.json                  metadata, deps, provider/alias auto-discovery
config/config.php              empty publishable config stub
src/Ecommerce.php              main class with test()
src/EcommerceFacade.php        facade over the 'ecommerce' binding
src/EcommerceServiceProvider.php  register() / boot()
tests/ExampleTest.php          trivial Testbench smoke test
phpunit.xml.dist               PHPUnit config, bootstraps vendor/autoload.php
.travis.yml                    CI matrix for PHP 7.1 / 7.2 / 7.3
.scrutinizer.yml, .styleci.yml, .editorconfig, .gitattributes
CHANGELOG.md, CONTRIBUTING.md, LICENSE.md (MIT, (c) Neil Salazar)
README.md                      this draft replaces the boilerplate text
```

## Setup / run

```bash
composer install
composer test           # vendor/bin/phpunit
composer test-coverage  # HTML coverage into coverage/
```

In a Laravel app:

```bash
composer require lazean214/ecommerce
```

Auto-discovery registers `EcommerceServiceProvider` and the `Ecommerce` alias. Optionally run `php artisan vendor:publish --tag=config`; then `Ecommerce::test()` returns the placeholder string.

## Limitations / status

- Not an e-commerce library: it is boilerplate with a placeholder method. Use it only as a starting point.
- Pinned to Laravel 6 / PHP 7.x; not verified against Laravel 8+ or PHP 8+.
- The only test asserts nothing about package behavior; there is no meaningful coverage.
- `CHANGELOG.md` still reads `1.0.0 - 201X-XX-XX`; badges target Travis, Scrutinizer and Packagist, but no working build was verified in this audit.
- Every PHP file passes `php -l` on PHP 8.4, but runtime compatibility with the declared Laravel 6 dependency was not exercised (no dependency install was performed).
- No activity since 2021.
