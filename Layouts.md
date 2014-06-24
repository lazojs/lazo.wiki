Layouts are specialized [components](wiki/Components) that can be used to create a consistent look
and feel across an application or a set of pages. A good use case is applying a header and footer
to all pages within an application.

### Creating a Layout
The same rules for a creating a [component](https://github.com/walmartlabs/lazojs/wiki/Components#directory-structure)
apply to layouts. The only difference is that a layout template must contain a component container named
“lazo-layout-body”.

```html
<!-- layout template -->
<header lazo-cmp-container="header"></header>
<!--
    component that responds to a route will
    render in the lazo-layout-body component container
-->
<section lazo-cmp-container="lazo-layout-body"></section>
<footer lazo-cmp-container="footer"></footer>
```

### Applying a Layout to a Route
A layout can be applied on a per route basis or at the application level by specifying a `defaultLayout` in the
application [app/app.json](wiki/Configuration#app.json). If a default layout is defined for an application it
can be overridden on a route by defining a new layout or setting the layout property to `false`.

```javascript
// app/app.json
{
    "defaultLayout": "default_layout",
    "routes": {
        // override the default layout for a route
        "fancy(/)":    { "component": "fancy_component", "layout": "fancy_layout" },
        // no layout
        "plain(/)":    { "component": "plain_component", "layout": false }
    }
}
```
