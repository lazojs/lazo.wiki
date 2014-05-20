A Component is an encapsulation of business logic that is comprise of CSS, HTML, and JavaScript. The end result of a
component action is the rendering of markup.

### Directory Structure
The components directory contains a sub directory for each component. Underneath each component directory there is a
`views` directory and optional `client` and `server` directories.

```shell
|- components
    |- component_name
        |- views
           index.hbs
           index.js (optional)
        |- client (optional)
        |- server (optional)
        controller.js (optional)
```

### Component Parts
The minimum requirement for a component is an index template file. `controller.js` and `index.js` are optional, and
should only used if necessary.

#### Controller
`controller.js` contains the component’s business logic. This is where actions are defined and values are added
to the component instance [`context`](#Context).

#### Templates
Out of the box Lazo supports [Handlebars.js]( http://handlebarsjs.com/) and Underscore.js
[micro templates](http://underscorejs.org/#template). By default Lazo assumes Handlebars. To use a micro template the
view object property ` templateEngine` is set to “micro”. Lazo also has an interface for supporting other template
engines that return a string, which can be defined by your application.

Templates are passed a context object that contains a reference to the component context and any view property that
is not a function.

#### Views
[Lazo views](wiki/Views) are encapsulations of rendering logic and UI behavior. They are extended Backbone views
that run on the client and server with defined life cycles. The hook point for executing DOM is `afterRender` this
method executes on first page load after the views have been bound to the DOM and every time a view is rendered.

#### CSS
Lazo automatically loads component CSS after application CSS has been loaded. CSS should be placed in the `client`
directory or a sub directory of `client`.

#### Other JavaScript
Other JavaScript can be loaded for component by adding it to a view or controller `define` statement as a dependency.
The [`baseUrl`](http://requirejs.org/docs/api.html#config-baseUrl) is the application root, so paths can be relative to
it or they can be relative to the module which is listing them as a dependency.

```javascript
// include JavaScript in a view
define(['lazoView', 'l!./client/superWidget'], function (LazoView, SuperWidget) {

    'use strict';

    return LazoView.extend({
        afterRender: function () {
            this.widget = new SuperWidget(this.el);
        }
    });

});

// include JavaScript in a controller
define(['lazoCtl', 'components/cmp_name/util'], function (LazoCtl, util) {

    'use strict';

    return LazoCtl.extend({
        index: function (options) {
            this.ctx.params = util.doSomething(this.ctx.params);
            options.success('index');
        }
    });

});
```

The `l!` is a custom loader that noop's client code of the server and server code on the client. It does this by
examining the path for directory names `server`, `client`, and `node_modules`.

### Action
A component action is a method on the controller that can be mapped to a route or executed by calling the controller
`navigate` method. The default action method is `index`.

#### Arguments
A component action method is passed a set of options, which contain `success` and `error` callback functions.

The `success` callback accepts a single argument, which is the name of the template to be returned. If a view class
with the same name is found it will be bound to the markup that template generates in the DOM.

The `error` callback accepts a single argument, an error object or a string. The best practice is to pass an error
object. This will trigger a 500 error response and call the 500 error template.

#### Calling an Action
Actions can be mapped to [routes](wiki/Routes). In which case they are automatically executed for you when the route
is matched. Actions can also be executed by calling the controller [`navigate`](#Navigating) method.



