> -**NOT RELEASED**_

Lazo creates the initial page response using an internal [Handlebars](http://handlebarsjs.com/) template. In some cases you
might need to heavily modify the output of the initial page response. If you add `app/views/page.hbs` to your application Lazo
will use the file to render the initial page response. The source from
[page.hbs](https://githubcom/walmartlabs/lazojs/blob/master/lib/common/templates/page.hbs) can be used as a template for
creating an application specific page template.

> If you remove or omit certain blocks in `app/views/page.hbs` it will break Lazo. These required blocks have been noted via
Handlebars comment blocks in [page.hbs](https://github.com/walmartlabs/lazojs/blob/master/lib/common/templates/page.hbs).