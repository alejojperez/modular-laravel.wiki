#Install

## Purpose

The idea of this package is for you to organize the application in a very opinionated way, capable of scaling and making it easier later down the line to divide the monolith into microservices. The organization is also based on Domain-Driven Design (DDD), where you would have Domain logic completely separated from the Application logic.

You can install the package via composer:

```bash
composer require alejojperez/modular-laravel
```

## WARNING: Before you start

Although we try to make this package work 100% with Laravel, there might be some instances where based on all the changes made to the original project, it is impossible for us to make it work. Therefore, before you run any of the commands PLEASE make sure to make a copy of your project. If you use Git, you can always run `git resotre .`, so all the changes are reverted.

## 1. Export and configure

Run the vendor publish command from Laravel in order to get the config of the package

```bash
php artisan vendor:publish --tag="modular-laravel-config"
```

You can now go into the `config/modular-laravel.php` and edit the name of the folders that the install command is going to use. You should do this before running any command if you want to have your own folder names:
```php
return [
    "sourceFolderName" => "src",
    "domainFolderName" => "Domain",
    "appFolderName" => "App",
];
```

## 2. Run the install command

Thanks to Laravel package discovery you don't need to add any service provider to the `app.php` config file and all the artisan commands are already available. Now that you have a saved copy of your project you can go ahead and run:
```bash
php artisan modular-laravel:install {appName?}
```

The argument `appName` is going to be used as the default application name for the original files that come with Laravel. You can think of `appName` as the name that we are going to rename the original `app` folder that comes with Laravel. If you do not provide any value, we are going to use `Default` as the default value.

This command is going to restructure your project to the as follow and will also make all the underlying necessary changes for Laravel to work with the new structure:

![image](https://user-images.githubusercontent.com/18728972/155228172-d458c837-a52c-4256-b46c-462e9b053bb1.png)

## 3. Configure post install wiring

You are almost there!! Make sure to add the following line of code to your `src/App/Default/Providers/AppServiceProvider.php` in the register mehtod:
```php

namespace App\Default\Providers;

use Illuminate\Support\ServiceProvider;

class AppServiceProvider extends ServiceProvider
{
    /**
     * Register any application services.
     *
     * @return void
     */
    public function register()
    {
        \ModularLaravel\ModularLaravelServiceProvider::postInstallWiring($this->app);
        
        ...
    }
}
```
