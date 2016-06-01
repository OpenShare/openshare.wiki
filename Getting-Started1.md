#### CDN1

The fastest way to get started with OpenShare is to include a link from the CDN in a script tag just below your closing body tag.

```html
<!doctype html>
<body>
  <script src='https://cdn.rawgit.com/dsurgeons/OpenShare/master/dist/open-share.js'></script>
</body>
```

#### Download

The CDN doesn't guarantee up time.  If you want to be safe, you can download the [minified OpenShare.js file](https://github.com/dsurgeons/OpenShare/blob/master/dist/open-share.js) directly.

```html
<!doctype html>
<body>
  <script src='your-folder/open-share.js'></script>
</body>
```

#### NPM

You can install OpenShare through npm:

```js
npm install open-share --save
```

---

`require` it in your js file:

```js
var OpenShare = require('open-share')
```

---

If you are not using the OpenShare JS API (only the data attribute API) then all you need to do is:

```js
require('open-share') // data attribute API just works 🚀
```

#### NPM (custom builds)

You can `require` just the parts of OpenShare that you need.

##### Examples:
If you only need to create share nodes:

```js
var share = require('open-share/share')
```

> Before

```js
var shareNode = new OpenShare.share(options, element)
```

> After

```js
var shareNode = new share(options, element)
```

---
If you only need to create count nodes:

```js
var count = require('open-share/count')
```

> Before

```js
var countNode = new OpenShare.count(options)
```

> After

```js
var countNode = new count(options)
```