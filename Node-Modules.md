Lazo uses [RequireJS](http://requirejs.org/) (AMD) for loading application modules to help normalize the
loading of modules between  the client and the server. Node uses `require`, which follows the
[CommonJS](http://wiki.commonjs.org/wiki/CommonJS) format. RequireJS will delegate to
Node's `require` in the event that it cannot find a module. Node `require` will attempt to resolve modules
from the script that started the process by traversing up the directory tree. In this case the script
that started the process is Lazo which resides where the Lazo node module was installed.

### Resolving Node Modules
If a server module fails to load the [Lazo loader](Module-Loader) will make a few different attempts to
load the module using Node `require`. For instance, if you have a node module in `app/server/node_modules/some_module`
the loader will expand the path from `app/server/some_module` to `ABSOLUTE_ PATH/app/server/some_module`.
If that fails it will try `ABSOLUTE_PATH/app/server/node_modules/some_module`.

> If a node module is global and `$NODE_PATH` is set then it can be loaded by id. Node core modules can also
be loaded by id.

<!--

### Why Should I Care?
At some point during development you will to want to include node modules in server side code, e.g. model
synchers. Since your application code may reside outside of the directory tree branch of the script, Lazo,
that started the node process RequireJS and Node `require` may not be able to resolve the node module IDs to
the physical location of the node module code. There are few different approaches to ensure that your node
modules load.

### Option 1: Add Paths to the `NODE_PATH` Environment Variable
You can write a shell script that adds the possible node modules paths to the `NODE_PATH` environment variable
and then starts your application.

PROS:
* `$NODE_PATH` is supported by Node per the
[documentation](http://nodejs.org/api/modules.html#modules_loading_from_the_global_folders)

CONS:
* You are forced to use Node’s `require` inside of a conditional block in your application modules that checks
if the application module is running on the server
* Per Node documentation global folders exist "mostly for historic reasons" and local modules load faster

### Option 2: Copy Modules on Post Install
You can use `package.json` to declare your Lazo application node module dependencies. Running `npm install` will
install them locally, i.e., the root of your application folder or your code base (depending on how you structure
your code). You can then define a post install script in your `package.json` that copies or moves the modules to a
`server` directory in your `app` folder upon installation. In your Lazo application module `define` statements
you can then refer to the node modules by specifying relative paths from the Lazo module including the node modules.

PROS:
* You can include node modules inside your Lazo module `define` statements and you do not need a conditional block
as you do when relying on `$NODE_PATH`

CONS:
* Upon application install if NPM can resolve a node module ID to an instance already installed on the machine then
it will not install it locally. Your post install script must use `module.resolve` to determine where the module resides
on the machine. This is not really con, but more something to be aware of.
* Permissions issues may arise if the user executing the post install script does not have adequate permissions.

### Options 3: Create Symbolic Links on Post Install
You can use `package.json` to declare your application's node module dependencies. This will install them locally,
i.e., the root of your application folder or code base. You can then define a post install script in your `package.json`
that creates symbolic links from `server` directories and/or `server` subdirectories in your application to the
`node_modules` directory where your application's node module dependencies were installed by NPM.

PROS:
* You can include node modules inside your Lazo module `define` statements and you do not need a conditional block as
you do when relying on `$NODE_PATH`

CONS:
* Upon application install if NPM can resolve a node module ID to an instance already installed on the machine then it
will not install it locally. Your post install script must use `module.resolve` to determine where the module resides on
the machine. This is not really con, but more something to be aware of.
* Permissions issues may arise if the user executing the post install script does not have adequate permissions.

### Option 4: Include Node Module Source Code in Your Source Code
You are free to copy an application’s node modules’ source code to a common directory in your application and then place
the node module code under version control along with your application.

PROS:
* Makes deployment easier and ensures that the same node module code is deployed to each application instance

CONS:
* Makes revision control unnecessarily complicated and bloats your application source code
* Defeats the purpose of NPM packaging and repository; prevents reuse of node modules across applications

-->