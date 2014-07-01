Lazo executes the same component execution and rendering life cycle on both the client and the server.

> Click on images to view larger versions

### First Route/Page Response
Lazo renders the first page response on the server so that search engines can easily index a Lazo
application/site without any additional efforts or technology.

[![First Route/Page Response](https://github.com/walmartlabs/lazojs/wiki/img/first-request-lifecycle.png)](https://github.com/walmartlabs/lazojs/wiki/img/first-request-lifecycle.png)

### Subsequent Route/Page Responses
If a user’s browser supports
[session history management](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/Manipulating_the_browser_history)
then Lazo transitions to a single page application model executing component actions and rendering on the client.

[![Subsequent Route/Page Responses](https://github.com/walmartlabs/lazojs/wiki/img/subsequent-request-lifecycle.png)](https://github.com/walmartlabs/lazojs/wiki/img/subsequent-request-lifecycle.png)