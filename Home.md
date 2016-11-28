Random development tips and notes.

## Autoload app files

When a new file is created in the [`app/`](app/) directory, for example, it should be automatically loaded into our app.

This functionality is handled via [`composer.json`](composer.json) using the `psr-4` “autoloading” setting, which is just a convention for namespacing.

```json
"App\\": "app"
```

… where:

1. `App` could be any name/identifier you want
1. `\\` is just a json-escaped backslash
1. `"app"` is the name of the directory we want to autoload files from

Now every new file is autoloaded in based on the namespace.

This will dump the autoload file:

```bash
$ php composer.phar dump-autoload -o
Generating optimized autoload files
```

## Rules and exceptions

We are using the [Respect library](https://github.com/Respect/Validation) for validation.

Respect lets us create custom validation “rules”, like checking if a user’s email already exists in the system.

For example, in `App\Controllers\Auth\AuthController`, we have:

```php
'email' => v::noWhitespace()->notEmpty()->email()->emailAvailable(),
```

… where `emailAvailable` is a custom rule defined in `App\Validation\Rules`.

When you need to add a new validation rule, follow these steps:

1. Create a new rule in `App\Validation\Rules`
1. Create a new related rule exception in `App\Validation\Exceptions`
1. Apply rule to controller logic

## Version Control

If you are setting up your project’s repo for the first time …

Create a new repository on GitHub, or Bitbucket, and copy the “remote repository URL”:

* **GitHub:** `git@github.com:user/repo.git`
* **Bitbucket:** `ssh://git@bitbucket.org/user/repo.git`

```bash
$ git add --all
$ git commit -am 'Hello world!'
# If using GitHub:
$ git remote add origin git@github.com:user/repo.git
# If using Bitbucket:
$ git remote add origin ssh://git@bitbucket.org/user/repo.git
$ git push -u origin master
```

All future changes can be managed using these commands:

```bash
$ git add --all
$ git commit -am 'Commit description'
$ git push
```

## Links

* [Composer Dependency Manager for PHP](https://getcomposer.org/)
* [Slim PHP micro framework](http://www.slimframework.com/)
* [TWIG The flexible, fast, and secure template engine for PHP](http://twig.sensiolabs.org/)
* [Authentication with Slim 3 (29 videos)](https://www.youtube.com/watch?v=RhcQXFeor9g&list=PLfdtiltiRHWGc_yY90XRdq6mRww042aEC)