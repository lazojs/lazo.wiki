Lazo executes the same component execution and rendering life cycle on both the client and the server.

### First Route/Page Response
Lazo renders the first page response on the server so that search engines can easily index a Lazo
application/site without any additional efforts or technology.

![alt text](https://raw.githubusercontent.com/wiki/walmartlabs/lazojs/img/first-request-lifecycle.png "First Route/Page Response")

### Subsequent Route/Page Responses
If a user’s browser supports
[session history management](https://developer.mozilla.org/en-US/docs/Web/Guide/API/DOM/Manipulating_the_browser_history)
then Lazo transitions to a single page application model executing component actions and rendering on the client.

![alt text](https://raw.githubusercontent.com/wiki/walmartlabs/lazojs/img/subsequent-request-lifecycle.png "Subsequent Route/Page Response")