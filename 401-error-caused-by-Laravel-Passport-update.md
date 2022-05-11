### Issue
A recent update that was made to Laravel Passport may cause problems in existing repos that have either had `composer update` run on them or if their development environments have been updated to PHP 8.*. 

This may cause `401` errors on APIs, with the (mostly unhelpful) feedback of `Unauthenticated`. 

### Underlying Issue
The Laravel Passport team updated their `firebase/php-jwt` version from `^5.0` to `^6.0`. As a result, the new version of PHP-JWT has changed their implementation of `decodeJwtTokenCookie` as found in `~\vendors\laravel\...\TokenGuard.php`. For further reference, [read this.](https://github.com/laravel/passport/commit/5bb6637cb5bf397381be4542719ea3694c808dcd)

Laravel Skeleton's `decodeJwtTokenCookie` (in `\App\Helpers\...\AuthenticateOAuthClient.php`) remains unchanged by the update.

### Quick Fix

The existing `decodeJwtTokenCookie` implementation in `AuthenticateOAuthClient.php` in older versions of Laravel Skeleton would be as follows:
```
    protected function decodeJwtTokenCookie($request)
    {
        return (array) JWT::decode(
            CookieValuePrefix::remove($this->encrypter->decrypt($request->cookie(Passport::cookie()), Passport::$unserializesCookies)), 
            $this->encrypter->getKey(),
            ['HS256']
        );
    }
```
Replace the function with the identically-named function from `TokenGuard.php`:
```
    protected function decodeJwtTokenCookie($request)
    {
        return (array) JWT::decode(
            CookieValuePrefix::remove($this->encrypter->decrypt($request->cookie(Passport::cookie()), Passport::$unserializesCookies)),
            new Key(Passport::tokenEncryptionKey($this->encrypter), 'HS256')
        );
    }
```

***UPDATE***
The issue in Laravel Skeleton has since been [fixed](https://github.com/Javaabu/Laravel-Skeleton/commit/7b9a4bf43d8622aa779240a30c80a255f1936e12); therefore, new installs of Laravel Skeleton should not face this problem anymore.