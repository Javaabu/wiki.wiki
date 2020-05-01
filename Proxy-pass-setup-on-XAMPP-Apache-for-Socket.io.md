Make sure these lines are commented out in `xampp\apache\conf\httpd.conf`:
More info at https://rada.neocities.org/xampp-windows-proxy-server.html

```
LoadModule proxy_module modules/mod_proxy.so
LoadModule proxy_connect_module modules/mod_proxy_connect.so
LoadModule proxy_http_module modules/mod_proxy_http.so
LoadModule proxy_wstunnel_module modules/mod_proxy_wstunnel.so
```

Add these lines to your vhost config:
More info at https://stackoverflow.com/questions/36472920/apache-proxy-configuration-for-socket-io-project-not-in-root

```
RewriteEngine On
RewriteCond %{REQUEST_URI}  ^/socket.io            [NC]
RewriteCond %{QUERY_STRING} transport=websocket    [NC]
RewriteRule /(.*)           ws://localhost:6001/$1 [P,L]

ProxyPass        /socket.io http://localhost:6001/socket.io
ProxyPassReverse /socket.io http://localhost:6001/socket.io
```

Your .env setup for laravel-echo-server should be:
```
LARAVEL_ECHO_SERVER_AUTH_HOST=http://domain.test
LARAVEL_ECHO_SERVER_HOST=localhost
LARAVEL_ECHO_SERVER_PORT=6001
```

Client side connection config:
```
window.Echo = new Echo({
    broadcaster: 'socket.io',
    host: window.location.hostname
});
```

Note: If using multi-auth, remember to provide relevant middlewares to broadcast routes in BroadcastServiceProvider. Keep in mind that the default web middleware would get overwritten, so you need to provide the web middleware yourself to use the session driver.
```
Broadcast::routes([
    'middleware' => ['web', 'auth.any-guard:web_customer,web_owner,web_admin', 'active'],
]);
```

Note: The error `Client can not be authenticated, got HTTP status 403` is caused by laravel not receiving the session user. The error `Cannot POST /` is caused by improper proxy pass setup.

For nginx proxy pass setup, refer to the official docs https://github.com/tlaverdure/laravel-echo-server/blob/master/README.md#alternative-ssl-implementation