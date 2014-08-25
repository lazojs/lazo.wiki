Lazo supports asset strings and files. Assets can be defined at the application or component level. You are free to
define your own assets provider. The default implementation is described below.

### Default Assets Provider
The default assets provider checks for `assets` directories in each component folder and in the `app` folder. It then
resolves to subdirectories using the `accept-language` header. In the examples below `en-US` is used. `strings.json`
is read into the assets property for the component or application. All other file names become assets property keys.
The values for these properties are the file paths that are accessible from the client.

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
    "age": 101,
    "carl.png": "/components/component_name/assets/en-US/carl.png"
}
```

#### Accessing Assets
Assets are part of a component's context. They are automatically serialized to a view's template context.

```javascript
// inside a view instance method
this.ctl.ctx.assets.age;
this.ctl.ctx.assets.app.name;

// inside a controller instance method
this.ctx.assets.age;
this.ctx.assets.app.name;
```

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
Check back later. Much, much later.
