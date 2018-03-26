Laravel Authorization requires PHP 7.1 or 7.2. This version supports Laravel 5.5 or 5.6 only.

To get the latest version, simply require the project using Composer:
```sh
$ composer require enea/laravel-authorization
```

Once installed, if you are not using automatic package discovery, then you need to register the [Enea\Authorization\AuthorizationServiceProvider](https://github.com/eneav/laravel-authorization/blob/master/src/AuthorizationServiceProvider.php) service provider in your `config/app.php`.