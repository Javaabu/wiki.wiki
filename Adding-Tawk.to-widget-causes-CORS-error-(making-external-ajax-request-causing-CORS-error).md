Tried to integrate Tawk.to into NGOPortal. Basically had to copy widget script tag from their dashboard into the project and thats it, widget is loaded. But widget didn't load because browser didnt allow the website to send external ajax request to tawk.to due to CORS preflight error. 

The error was in resource/app.js, where CSRF token is attached to the header of each outgoing request issued by the application. X-CSRF-TOKEN header was included in the request to Tawk.to and they didn't allow those header thats why the preflight request returned error. 

So solution was to check if the request is internal request, then attach the CSRF HTTP header, otherwise don't attach. Put this code at the top of resource/app.js

```javascript
/**
 * We'll register a HTTP interceptor to attach the "CSRF" header to each of
 * the outgoing requests issued by this application. The CSRF middleware
 * included with Laravel will automatically verify the header's value.
 */
(function () {
    var token = document.head.querySelector('meta[name="csrf-token"]');
    var site_domain = window.location.origin;

    if (token) {
        var op = XMLHttpRequest.prototype.open;
        XMLHttpRequest.prototype.open = function (method, url) {
            var resp = op.apply(this, arguments);
            var internal_request = url.indexOf(site_domain, 0) === 0 || url.indexOf('http') !== 0;

            if (internal_request) {
                this.setRequestHeader('X-CSRF-Token', token.content);
            }

            return resp;
        };
    }
}());
```