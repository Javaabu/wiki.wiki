This is caused because the social grant is not recognized by Laravel Passport as a valid grant type.
See https://github.com/coderello/laravel-passport-social-grant/pull/30

## The Fix
2 possible solutions:

1. Extend and modify SocialGrant class and fool Passport into thinking it's a password grant. Similar to the solution proposed in the pull request
```php
$finalizedScopes = $this->scopeRepository->finalizeScopes($scopes, 'password`, $client, $user->getIdentifier());
```

2. Extend and modify Passport\Bridge\ScopeRepository and and social grant as a valid grant type.
Read [here](https://medium.com/@orobogenius/extending-core-laravel-bindings-97f409140fc3) about how to extend container classes.
```php
    /**
     * {@inheritdoc}
     */
    public function finalizeScopes(
        array $scopes, $grantType,
        ClientEntityInterface $clientEntity, $userIdentifier = null)
    {
        // Allow * scope for social grant
        if (! in_array($grantType, ['password', 'personal_access', 'client_credentials', 'social'])) {
            $scopes = collect($scopes)->reject(function ($scope) {
                return trim($scope->getIdentifier()) === '*';
            })->values()->all();
        }

        return collect($scopes)->filter(function ($scope) {
            return Passport::hasScope($scope->getIdentifier());
        })->values()->all();
    }
```