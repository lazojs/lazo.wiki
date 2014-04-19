`application.js` initializes the your application. It is extended from `LazoApplication`. This is where you load environment specific configuration, set application level properties, add routes, and define application level CSS and JavaScript.

```javascript
define(['lazoApp'], function (LazoApp) {

    'use strict';

    return LazoApp.extend({

        css: ['/app/client/app.css'],

        js: ['/app/utils.js'],

        initialize: function (callback) {
            LAZO.app.addRoutes({
                '': 'component_a',
                'child(/)': { layout: 'component_layout', component: 'component_b' },
                'wrapper(/)': { layout: 'component_layout', component: 'component_c' }
            });

            return callback();
        }

    });

});
```