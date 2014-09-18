Lazo supports asset strings and files. Assets can be defined at the application or component level. You are free to
define your own assets provider. The default implementation is described below.

> Assets are *_opt in_*. Assets can be enabled by setting an `assets` property to `true` in an application's `app.json` file.

### Default Assets Provider
The default assets provider checks for `assets` directories in each component folder and in the `app` folder. It then
resolves to subdirectories using the `accept-language` header on the server and `navigator.languages` in the browser.
In the examples below `en-US` is used. `strings.json` is read into the assets property for the component or application.
All other file names become assets property keys. The values for these properties are the file paths that are accessible
from the client.

#### Directory Structure
```shell
|- app
    |- assets
        |- en-US
            strings.json

|- components
    |- component_name
        |- assets
            |- en-US
                strings.json
                carl.png
```

#### app/assets/en-US/strings.json
```javascript
{
    "name": "Carl"
}
```

#### components/component_name/assets/en-US/strings.json
```javascript
{
    "age": 101
}
```

#### Accessing Assets
Component assets are part of a component's context. They are automatically serialized to a view's template context.

```javascript
// inside a view instance method
this.ctl.ctx.assets.age;

// inside a controller instance method
this.ctx.assets.age;
```

Application assets can be accessed using `LAZO.app.assets`.
```javascript
// inside a method
this.ctx.assets.age;
LAZO.app.assets.name;
```

> Application assets are only accessible within the context of a route request. Application assets are automatically
serialized to view template rendering context, `assets.app`, so a component assets cannot have key name of `app`.

```html
<!-- inside a view's template -->
<p>
    <img src="{{assets.[carl.png]}}" alt="{{assets.app.name}}}" />
    {{assets.app.name}}} is {{assets.age}} years old.
</p>
```

#### Template Output
```html
<p>
    <img src="/components/component_name/assets/en-US/carl.png" alt="Carl" />
    Carl is 101 years old.
</p>
```

### Defining a Custom Assets Provider
A custom assets provider can be defined by extending the `lazoAssets` module. The
[assets resolver module](https://github.com/walmartlabs/lazojs/blob/master/lib/common/resolver/assets.js)
is mixed into the `lazoAssets` module. These methods and properties are utilized by the default provider's
`get` method.

```javascript
define(['lazoAssets'], function (LazoAssets) {

    'use strict';

    return LazoAssets.extend({

        // override locales for testing or an application that has a locale selector
        getLocales: function (ctx) {
            var locales = ctx.getCookie('locales');

            if (locales) {
                try {
                    // example return value ['en-US', 'defaults']
                    return JSON.parse(locales);
                } catch (e) {
                    // log error, throw warning, whatever you don't just swallow or I will come looking for you
                }
            }

            return LazoAssets.prototype.getLocales.call(this, ctx);
        }

    });

});

```