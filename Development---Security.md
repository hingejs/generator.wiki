No Front end app can be fully secured because a user has full control of the page on their machine.  There are things a developer can do to mitigate XSS and other security problems.

> There is no guarantee that this work 100% of the time, but should work for most to all cases.

### Debugging tricks

- console.trace()
- console.table()
- console.dir()

### Testing for XSS Attacks

you can use the following code with innerHTML to ensure the output is secure

```html
 <img src=x onerror="alert('XSS Attack')">
```

Use case

```html
<body>
  <div id="app"></div>
  <script>
    const app = document.querySelector('#app')
    app.innerHTML = '<img src=x onerror="alert(\'XSS Attack\')">'
  </script>
</body>
```

## Remedy

### Alternatives to innerHTML

If there is no need for innerHTML you can do the following

```js
const element = document.querySelector('div')
element.firstChild.nodeValue = '<strong>value</strong>'
// or
element.textContent = '<strong>value</strong>'
```

### Reusable Function

Feel free to use this solution to convert html to display as a safe string.

```js
function safeInnerHTML(html = '') {
  return String(input)
      .replace(/&(?=[^amp;|lt;|gt;|quot;|#])/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;')
      .replace(/'/g, '&#39;')
      .replace(/\//g, '&#x2F;')
}
```

if there is a JSON object with values that want to be satanized, use the following function below with the `safeInnerHTML` function

```js
  function mapRecursive(obj, func) {
      if ((typeof obj !== 'object' && !Array.isArray(obj)) || !obj) {
        return func(obj)
      }
      let accObj = Array.isArray(obj) ? [] : {}
      const arrObj = Array.isArray(obj) ? [...obj.entries()] : Object.entries(obj)
      return arrObj.reduce((acc, [key, value]) => {
        acc[key] = mapRecursive(value, func)
        return acc
      }, accObj)
    }
```

Use

```js
const keyValues = [] || {}
mapRecursive(keyValues, safeInnerHTML.bind(this))
```