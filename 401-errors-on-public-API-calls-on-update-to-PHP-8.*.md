### Issue
A public user is unable to properly access publicly-available APIs. The API fails in a `401` error which reads nothing more than `Unauthenticated`. 

### Possible Solution
The error may arise after there has been a recent switch to PHP 8.* in your system or repo or if you've run a `composer update` recently, the error may be caused by an update in the Passport package's method signatures (see the end of this wiki).

Check where the error is being thrown. 

If the error is arising from the function `decodeJwtTokenCookie` in `\App\Helpers\...\AuthenticateOAuthClient.php`, ensure if the function is implemented identically in `~\vendor\laravel\passport\...\TokenGuard.php`.

If they are not identical, copy-paste the `decodeJwtTokenCookie` function from `TokenGuard.php` into `AuthenticateOAuthClient.php`.

The old code in `AuthenticateOAuthClient.php`:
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

Replace the above function with the following function from `TokenGuard.php`:
```
    protected function decodeJwtTokenCookie($request)
    {
        return (array) JWT::decode(
            CookieValuePrefix::remove($this->encrypter->decrypt($request->cookie(Passport::cookie()), Passport::$unserializesCookies)),
            new Key(Passport::tokenEncryptionKey($this->encrypter), 'HS256')
        );
    }
```

### Underlying Cause

This is caused because the Laravel Passport team updated their `firebase/php-jwt` version from `^5.0` to `^6.0` in March 2022. Check their [commit](https://github.com/laravel/passport/commit/5bb6637cb5bf397381be4542719ea3694c808dcd) for more information. 