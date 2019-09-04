## For Attributes use data-*

While this is not required, it can be suggested to use `data-*` for `observedAttributes()`.  While you can use any attribute name of your choosing, try sticking to using HTML standards.

**Example**

```js
static get observedAttributes() {
  return ['data-selected']
}

attributeChangedCallback(attr, oldValue, newValue) {
  if (oldValue !== newValue) {
    this.render()
  }
}

render() {
  const isSelected = this.getAttribute('data-selected') === 'true'
  this.currentTab.classList.toggle('selected', isSelected)
}
```
