1. Change passport version in composer.json to `"laravel/passport": "~6.0"`
1. Run `composer update`
1. Add the following to `AppServiceProvider` `register` method `Passport::withoutCookieSerialization();`
1. Update `CheckClientCredentials` `authenticateViaCookie()` and `decodeJwtTokenCookie()` methods
1. Update `CreateFreshApiToken` `decodeJwtTokenCookie()` method
1. Update `TestCase` `getOAuthCookie($user)` method
1. Run tests and make sure they pass

https://github.com/laravel/passport/issues/795

## For Laravel 5.5.x

### Note:
Laravel 5.5.50 breaks compatibility with passport 4.0.x-dev. Check this issue to see how to fix it https://github.com/laravel/passport/issues/1488

Run
```bash
composer require laravel/passport:4.0.x-dev
```

and add the following to `AppServiceProvider` `register` method `Passport::withoutCookieSerialization();`

More info  https://github.com/laravel/passport/pull/797