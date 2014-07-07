`application.js` initializes the your application. It is extended from `LazoApplication`. This is where you load environment specific configuration, set application level properties, and define application level CSS and JavaScript.

```javascript
define(['lazoApp'], function (LazoApp) {

    'use strict';

    return LazoApp.extend({

        css: ['/app/client/app.css'],

        js: ['/app/utils.js'],

        initialize: function (callback) {
            return callback();
        }

    });

});
```