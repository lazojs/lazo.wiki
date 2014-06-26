By default Lazo does not combo handle responses. The default combo handler is called,
but it is effectively a no-op.

> Combo handling is disabled by setting a cookie named "development" with a value of "1"
at the root of the site/application, "/".

The combo handler is intended to work in conjunction with a static build process. For
JavaScript files it is best practice to use the RequireJS
[optimizer](http://requirejs.org/docs/optimization.html) to create a bundled file or files.
Bundles can be as granular as desired provided that all resources are available to complete
a given request. Files can be served from the application server or another server, e.g.,
a CDN, or servers.

### Implementing Combo Handling
Placing the following file in an application directory, `app/bundle.js`,
will extend the default combo handler.

```javascript
define(['lazoBundler'], function (LazoBundler) {

    'use strict';

    return LazoBundler.extend({

        response: function (route, uri, callback) {
            callback({
                js: ['app/bundles/js/app.js', 'app/bundles/route_a.js'],
                css: ['app/bundles/css/app.css', 'app/bundles/css/route_a.css']
            });
        }

    });

});
```

### Combo Handler Methods
The base combo handler has four methods to help make combo handling easier.

#### response
This method is used to instruct Lazo what to JavaScript and CSS files to serve for a route.
The expected response to the callback argument is an object that contains an array of JavaScript and CSS files.

#### getLibPath
This method is used to return the path to the combo-handled response for the Lazo framework.
The default implementation returns the value of `libPath` set by [`conf.json`](wiki/Configuration#conf.json).
This value can be overridden in an application level `conf.json` or the method itself can be overridden.

#### resolveBundleUrl
By default this returns the URL is was passed. It can be overridden and used to modify bundle URLs as they
are being set. A good used case is for prefixing URLs with a CDN host name.

#### getComponentDef
This method returns a component definition for a route. If additional properties were added to route definition,
e.g., the path to the combo handled responses, for the route then these properties could be used at runtime to
help determine `response` callback property values.