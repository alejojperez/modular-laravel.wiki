## Make App Command
```bash
modular-laravel:make:app {name?} {subModule?} {--empty}

#    name: The name of the application that is going to be created
# --empty: Whether or not we should create all the default scaffolding of the application

# IMPORTANT: Make sure to add the new app AppServiceProvider to providers list on your config app.php
```

Based on Domain-Driven Design, what is an App? An app is basically a way that your users can interact with your product. For example: the administration panel, the console, the client-facing website. All of these are examples of applications. By default, each application comes with a default scaffolding of resources that you are most likely to need. Feel free to delete the ones that you don't need or add the ones that might be missing.

![image](https://user-images.githubusercontent.com/18728972/155230658-7bcbbb73-f0b2-4538-b3d7-65b9eb2f7fd4.png)


***


## Make Domain Command
```bash
modular-laravel:make:domain {name?} {--empty}

#    name: The name of the domain that is going to be created
# --empty: Whether or not we should create all the default scaffolding of the domain
```

Based on Domain-Driven Design, what is a Domain? A Domain maps business domain concepts into specific modules of your system. For example, on an e-commerce website, you might have the following domains: Inventory, Orders, Payments, Shipping, etc... By default, each domain comes with a default scaffolding of resources that you are most likely to need. Feel free to delete the ones that you don't need or add the ones that might be missing.

![image](https://user-images.githubusercontent.com/18728972/155231780-ff50c150-049a-4814-9f8a-fd1752bda237.png)


***


## Wire Command
```bash
modular-laravel:wire:app {appName} {subModule} {arguments*}

#   appName: The name of the app that the command is going to be applied on top off. The name of the
#            app used when calling the make app command.
# subModule: The submodule of the app the command is going to be applied on top off.
# arguments: The original Laravel command that you want to call
#
# Example on how to create a migration for the Default app:
# modular-laravel:wire-app Default SubModule make:migration TestMigration
```

```bash
modular-laravel:wire:domain {domain} {arguments*}

#    domain: The name of the domain that the command is going to be applied on top off. The name of the
#            domain used when calling the make domain command.
# arguments: The original Laravel command that you want to call
#
# Example on how to create a migration for the Default app:
# modular-laravel:wire-domain Invoice make:migration TestMigration
```

We make our best effort to test all the commands and to make sure that the package is hundred percent compatible with Laravel, so if you find that something is not quite right, please let us know.

In addition, there are some commands that because of the way that they were built, we can't make them work. The following is a list of those commands (let us know if you find any other):
* `make:test ExampleTest`: This commands basically hard codes the route of the tests to be on the base path of the application, within the tests folder