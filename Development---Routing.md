Routing is based on history API and does not use a hash fallback. Params and optional params are supported as well.
## How it works
The `<h-route-link>` custom element is a way to create links that will update the `window.history` object to change the window url.  This action will be picked up by the `Router` service via a custom window event or the `popstate` when using the back and forward buttons.  Based on the url a function will be execute.  Within the function, `<h-route-display>` should be updated to with the html for that route.

### <h-route-link>
For links to change the url use the custom element `<h-route-link>`
```html
<h-route-link data-route="home" data-title="Home Page">Home</h-route-link>
```
The browser url will change to <http://localhost:9000/home> when clicked on.  This element will dispatch a custom window event that can be picked up.

Attributes
- **data-title**: <string> will set the document title
- **data-back**: <boolean[true|false]> will this be used as a back/return button
- **data-link**: <string> url to route
- **data-disabled**: <boolean[true|false]> Disable the button from being clicked on

### <h-route-display>
This should be used to display html from a given template and style.  The `<template>` tag with the HTML to display is required.

Attributes
- **data-transition-type**: defaults to opacity
- **data-transition-start**: defaults to 0
- **data-transition-end**: defaults to 1
- **data-transition-enable**: <boolean[true|false]> must be false to disable, can be omitted

Methods
- **empty()**: remove html from display
- **insertContent(content)**: content should be a string with a <template> and optional <style> tags with HTML and CSS
- **addElementToContent(element, position = 'beforeend')**: uses insertAdjacentElement to insert an element to the display


### Routing Service
The routing service manages what to do when a route event is triggered. Route params are supported e.g. `data-route="home/:id`

**Sample**
```js
import { Router } from '@hingejs/services'

const RouteCtrl = async (req, next) => {
  const $routeDisplay = document.querySelector('h-route-display')
  await $routeDisplay.insertContent(HtmlCache.get('features/todo/home.html'))
  req.exit(async () => {
    // remove if not needed
  })
  next()
}

Router
  .setPath('todo/home', RouteCtrl)
```

#### .setPath(path, ...Controllers)
For the setPath the first parameter is the route.  The next parameters are functions(middleware) to run.  This is useful to check for authentication.  Remember that the next() function needs to be invoked to run the next function in the stack.

```js
function AuthCtrl(req, next) {
  if(isAllowed) {
    next()
  } else {
    Router.goto('login/')
  }
}

Router
  .setPath('todo/home', AuthCtrl, RouteCtrl)
```

#### req variable

- **req.exit**: pass a function to run when leaving this route,
- **req.params**: a new Map() of parameters configured for the route,
- **req.search**: returns new URLSearchParams(window.location.search) 

#### Routing Path
All routing paths are absolute but a parameter can be added with a colon :.

```js
RouterService
  .setPath('/alerts/:id', alertController)
  .setPath('/alerts/:id?', alertControllerOptional)
  .setPath('/alerts/:id/warn/:status?', alertWarnControllerOptional)
```

Adding a question mark ? will make the param optional. 

The req object will have a new Map() named params that will have the the values found from the url.

```js
const homeController = (req, next) => {
  req.params.get('id')
  req.params.get('status')
  next()
}
```