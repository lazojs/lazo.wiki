Lazo uses Backbone style [routes](http://backbonejs.org/#Router-routes). Routes are mapped to a component and an optional controller action for the component. `index` is the default action for a component. In addition to mapping to components routes can optionally map to layouts, which are applied to the route response. A default layout can be defined in [`application.js`](wiki/application.js) as well, `LAZO.app.defaultLayout = 'some_layout'`. Routes must be defined before the callback for `application.initialize` is called.

```javascript
LAZO.app.defaultRoute = 'layout_component';

LAZO.app.addRoutes({
    // the default layout will be applied to route response
    '': 'a_component', 
    // the alternative_layout layout will be applied to the route reSponse
    'path1(/)': { layout: 'alternative_layout', component: 'a_component' },
    // no layout will be applied to the route response
    'path2(/)': { layout: false, component: 'c_component' }
    // the foo action method for c_component will be executed and 
    // the default layout will be applied to route response
    'path3(/)': 'c_component#foo'
});
```