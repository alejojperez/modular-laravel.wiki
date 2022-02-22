#Install

## Installation

You can install the package via composer:

```bash
composer require alejojperez/modular-laravel
```

You can publish and run the migrations with:

```bash
php artisan vendor:publish --tag="modular-laravel-migrations"
php artisan migrate
```

You can publish the config file with:

```bash
php artisan vendor:publish --tag="modular-laravel-config"
```