Lazo offers cross-site request forgery protection via the Hapi
[Crumb]( https://github.com/spumko/crumb) plugin. The crumb value can be accessed in the
rendering context via `crumb` property. It can also be accessed in by calling the `getCookie`
method of any controller context.

```javascript
define(['lazoCtl'], function (LazoController) {

    'use strict';

    return LazoController.extend({

        getCrumb: function () {
            return this.ctx.getCookie('crumb');
        }

    });

});
```