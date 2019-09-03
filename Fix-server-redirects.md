If you are hosting a Single page application, the server should re-direct all 404 pages to index.html.  Here are some solutions that might help.

### Apache 
`.htaccess` file
```sh
RewriteEngine On
RewriteBase /
RewriteCond %{REQUEST_FILENAME} !-f
RewriteCond %{REQUEST_FILENAME} !-d
RewriteCond %{REQUEST_FILENAME} !-l
RewriteRule ^.*$ / [L,QSA]
```

### or 

```sh
RewriteEngine On
# set the base URL prefix
RewriteBase /
# for requests for index.html, just respond with the file
RewriteRule ^index\.html$ - [L]
# if requested path is not a valid filename, continue rewrite
RewriteCond %{REQUEST_FILENAME} !-f
# if requested path is not a valid directory, continue rewrite
RewriteCond %{REQUEST_FILENAME} !-d
# if you have continue to here, respond with index.html
RewriteRule . /index.html [L]
```
### 404.html

```html
<!doctype html>
<html lang="en">
    <head>
        <meta charset="utf-8">        
    </head>
    <body>
        <script> window.location.replace(window.location.origin) </script>
    </body>
</html>
```
### Express Node.js

> https://www.npmjs.com/package/forever can be used to run the server in case of crashes

With use of environment variables.  Would need to add `dotenv`.

```js
const express = require('express')
const helmet = require('helmet')
const app = express()
const port = process.env.UI_APP_PORT || 9000
const root = __dirname

const fallback = (...pathOptions) => (req, res, next) => {
  if ((req.method === 'GET' || req.method === 'HEAD') && req.accepts('html')) {
    res.sendFile.call(res, ...pathOptions, error => error && next())
  } else next()
}

app.use(helmet())
app.use(express.static(root))
app.use(fallback('index.html', { root }))

let httpInstance = app.listen(port)

process.on('SIGINT', () => {
  console.log('\x1b[42m \u2713  \x1b[0m \x1b[32m Gracefully shutting down \x1b[0m')
  httpInstance.close()
  process.exit(0)
})
```

For a dependency less solution that uses process arguments

> This is the default solution used

#### Package.json

```js
"scripts": {
  "start": "node serve.js --port=9000"
},
```

#### index.js or serve.js
```js
#!/usr/bin/env node

const express = require('express')
const helmet = require('helmet')
const app = express()

const args = process.argv.slice(2)
  .map(arg => arg.split('='))
  .reduce((acc, [key, val]) => ({ ...acc, [key.toUpperCase().replace(/-/g, '')]: val || true }), {})

const PORT = normalizePort(args.PORT) || 9000
const root = __dirname

const fallback = (...pathOptions) => (req, res, next) => {
  if ((req.method === 'GET' || req.method === 'HEAD') && req.accepts('html')) {
    res.sendFile.call(res, ...pathOptions, error => error && next())
  } else next()
}

app.use(helmet())
app.use(express.static(root))
app.use(fallback('index.html', { root }))

let httpInstance = app.listen(PORT)

process.on('SIGINT', () => {
  console.log('\x1b[42m \u2713  \x1b[0m \x1b[32m Gracefully shutting down \x1b[0m')
  httpInstance.close()
  process.exit(0)
})

function normalizePort(val) {
  const port = parseInt(val, 10)
  return isNaN(port) || port < 0 ? false : port
}

```
