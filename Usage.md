## Make App Command
```bash
modular-laravel:make:app {name?} {--empty}

#    name: The name of the application that is going to be created
# --empty: Whether or not we should create all the default scaffolding of the application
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
modular-laravel:wire {appName} {arguments*}

#   appName: The name of the app that the command is going to be applied on top off. The name of the app used when calling the make app command. Ex (used on top): Default, ApplicationExample
# arguments: Whether or not we should create all the default scaffolding of the domain
```

Based on Domain-Driven Design, what is a Domain? A Domain maps business domain concepts into specific modules of your system. For example, on an e-commerce website, you might have the following domains: Inventory, Orders, Payments, Shipping, etc... By default, each domain comes with a default scaffolding of resources that you are most likely to need. Feel free to delete the ones that you don't need or add the ones that might be missing.
