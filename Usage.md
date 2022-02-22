## WARNING: Before you start

Although we try to make this package work 100% with Laravel, there might be some instances where based on all the changes made to the original project, it is impossible for us to make it work. Therefore, before you run any of the commands PLEASE make sure to make a copy of your project. If you use Git, you can always run `git resotre .`, so all the changes are reverted.

## Purpose

The idea of this package is for you to organize the application in a very opinionated way, capable of scaling and making it easier later down the line to divide the monolith into microservices. The organization is also based on Domain-Driven Design (DDD), where you would have Domain logic completely separated from the Application logic.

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

