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

## Updating CSS Variables

Maybe you have to set a custom variable for your component.  If you want to find a particular css variable you wan to update for any reason, here is a snippet to help.

```css
<style>
:host {
  --tabs-width: 100px;
}
</style>
```

```js
this.rootStyle = this.findCSSSelectorText(this.shadowRoot, ':host')
this.rootStyle.style.setProperty('--tabs-width', `${newVal}%`)

findCSSSelectorText(element, selector) {
    let result
    const sheets = [...element.styleSheets]
    const len = sheets.length
    for (let i = 0; i < len; i++) {
      result = [...sheets[i].cssRules].find(rule => rule.selectorText === selector)
      if (result) {
        break
      }
    }
    return result
  }

```