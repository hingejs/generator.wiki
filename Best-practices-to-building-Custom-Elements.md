Things to consider

If you find yourself always needing the same HTML/CSS and maybe JS for your web app, then that is a good indicator that building it into a custom element would be the right choice.

Related Links:
- https://www.webcomponents.org/community/articles/web-components-best-practices
- https://developers.google.com/web/fundamentals/web-components/best-practices

## Naming

Custom Elements must have a hyphen(-) in the name.  They can have more than one as well such as `three-hypen-element`.  Name spacing might or might not be consider a good practice such as `hinge-tooltip`.

## Use patterns that already exist for built-in HTML elements

Each custom element can mimic what is already done for native elements today.

* If an element is to be linked to another element, consider the `for=id` similar to label fields for input boxes.
```html
<div id="showtooltip">Hover me</div>
<tool-tip for="showtooltip">Message to show</tool-tip>
```
* Dispatch events and send out data similar to what just about every HTML element does.  This can allow developers to attach event listeners to your element
* Take advantage of slots
* They do not have to be implemented using the shadow dom.
* They can have functions and properties that can be accessed when querySelected
* Make sure they are as customizable as possible which leads us to the use of

## Attributes
Use `data-*` attributes since they are custom anyways.  Updating an attribute should update the custom element.  Using the `attributeChangedCallback` makes doing this a breeze.  Attributes should focus on changing the way the custom element works or how data is passed in.  If a lot of data needs to be passed to display consider the  use of slots.

## HTML and CSS
The idea of dropping in a single file into your web application and being able to use a new custom HTML element is very ideal. It is recommended to have all HTML and CSS included with the custom element implementation in just one JS file.  Use CSS variables if using shadow dom to allow developers to adjust the element look and feel.  Try to utilize CSS animations or solutions that are not always JavaScript base.

## Use Custom Events

Custom events can be a powerful feature for a developer to use `addEventListener`.  This should be limited to user interactions.  E.G. - A close event can be emitted if a user clicks on the close button.  In a form component two events can be emitted when a user tries to submit.  One for error and one for success.

```js
element.dispatchEvent(new CustomEvent('modal-close', { detail: eventName }))
```

## Use the Facade pattern

A facade is generally one exterior side of a building, usually the front. It is a foreign loan word from the French façade, which means “frontage” or “face”. This is the perfect pattern for custom elements.

**Why**
Encapsulating implementation details once can help manage the code.

**Do This**
```js
const loadingModalComponent = document.querySelector('h-modal-loading')
loadingModalComponent.close() // Facade to simplify actual code to close modal
loadingModalComponent.open() // Facade to simplify actual code to open modal
```

**Not this**
```js
const loadingModalComponent = document.querySelector('h-modal-loading')
//code to close modal
loadingModalComponent.dataset.show = 'false'
loadingModalComponent.dataset.allowClose = 'false'
loadingModalComponent.dataset.position = 'center'
loadingModalComponent.dataset.allowScreenClick = 'false'
// code to open modal
loadingModalComponent.dataset.show = 'true'
loadingModalComponent.dataset.allowClose = 'false'
loadingModalComponent.dataset.position = 'center'
loadingModalComponent.dataset.allowScreenClick = 'false'
```