By default Lazo does not combo handle responses. The default combo handler is called,
but it is effectively a no-op.

> Combo handling is disabled by setting a cookie named "development" with a value of "1"
at the root of the site/application, "/".

The combo handler is intended to work in conjunction with a static build process. For
JavaScript files it is best practice to use the RequireJS
[optimizer](http://requirejs.org/docs/optimization.html) to create a bundle file or files.
Bundles can be as granular as desired provided that all resources are available to complete
a given request when combo handling is enabled. Files can be served from the application
server or another server, e.g., a CDN, or servers.

### Implementing Combo Handling
Placing `app/bundle.js` in an application directory will extend the default combo handler.

```javascript
// example combo handler
define(['lazoBundle'], function (LazoBundler) {

    'use strict';

    return LazoBundler.extend({

        // in a real application one would typically examine
        // the route and uri parameters then respond accordiningly
        response: function (route, uri, options) {
            options.success({
                js: ['app/bundles/js/app.js', 'app/bundles/route_a.js'],
                css: ['app/bundles/css/app.css', 'app/bundles/css/route_a.css']
            });
        }

    });

});
```

### Combo Handler Methods
The base combo handler has four methods to make combo handling easier.

#### response
This method is used to instruct Lazo what JavaScript and CSS files to serve for a route.
The expected response to the callback argument is an object that contains an array of JavaScript and CSS files.
Files are served in order of elements in the array.

```javascript
// example response callback object
// that serves the entire application for each route
{
    js: ['app/bundle/app.js'],
    css: ['app/bundle/app.css']
}
```

#### getLibPath
This method is used to return the path to the combo-handled response for the Lazo framework.
The default implementation returns the value of `libPath` set by [`conf.json`](wiki/Configuration#conf.json).
This value can be overridden in an application level `conf.json` or the method itself can be overridden.

#### resolveBundleUrl
By default this returns the URL it was passed. It can be overridden and used to modify bundle URLs as they
are being set. A good used case is for prefixing URLs with a CDN host name.

```javascript
define(['lazoBundle'], function (LazoBundler) {

    'use strict';

    return LazoBundler.extend({

        cdn: 'http://some.cdn.com',

        resolveBundleUrl: function (bundle) {
            return this.cdn + '/' + bundle;
        }

        response: function (route, uri, options) {
            // pretend there are files listed in the arrays
            var bundles = { js: [], css: [], imports: [] };
            var self = this;

            for (var k in bundles) {
                _.map(bundles[k], function (bundle) {
                    return self.resolveBundleUrl(bundle);
                });
            }

            options.success(bundles);
        }

    });

});
```

#### getComponentDef
This method returns a component definition for a route. If additional properties were added to a route definition,
e.g., the path to the combo handled responses, for the route then these properties could be used at runtime to
help determine `response` callback property values.

```javascript
// example route definition in app.json with
// extra properties used to define route bundles
{
    "routes": {
        "": {
            "component": "home",
            "bundles": {
                "js": ["app/bundles/home.js"],
                "css": ["app/bundles/home.css"]
                "imports": ["app/bundles/home.html"]
            }
        }
    }
}
```

#### sortCss
This method can be used to modify and/or sort links before they are appended to the DOM.

```javascript
LazoBundler.extend({
    sortCss: function (links) {
        // let's wreak some havock on the UI
        return _.shuffle(links);
    }
})
```

#### sortImports
This method can be used to modify and/or sort import links before they are appended to the DOM.

```javascript
LazoBundler.extend({
    sortImports: function (links) {
        // let's wreak some havock on the UI
        return _.shuffle(links);
    }
})
```

#### getComponentImports
This method retrieves a list of import link files for a given component.

```javascript
// from inside another bundle method
this.getComponentImports('home');
```

#### getComponentCss
This method retrieves a list of link files for a given component.

```javascript
// from inside another bundle method
this.getComponentCss('home');
```

#### resolveImport
This method is used to resolve an import link node. For more information refer to the imports
[documentation](Imports#resolving-import-links).

```javascript
// example combo handler
define(['lazoBundle'], function (LazoBundler) {

    'use strict';

    return LazoBundler.extend({

        appBundles: {
            js: ['app/bundles/app.js'],
            css: ['app/bundles/app.css'],
            imports: ['app/bundles/app.html']
        },

        response: function (route, uri, options) {
            // in this case the route def has additional
            // properties that include the bundles, which
            // were created during a static build process,
            // to complete the request
            var routeBundles = this.getComponentDef(route).bundles;

            options.success({
                js: this.appBundles.concat(routeBundles.js),
                css: this.appBundles.concat(routeBundles.css),
                imports: this.appBundles.concat(routeBundles.imports)
            });
        }

    });

});
```