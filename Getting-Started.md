## Getting Started

#### CDN

The fastest way to get started with OpenShare is to include a link from the CDN in a script tag just below your closing body tag.

```
<!doctype html>
<body>
  <script src='https://cdn.rawgit.com/dsurgeons/OpenShare/master/dist/open-share.js'></script>
</body>
```

#### Download

cdn.rawgit.com doesn't guarantee up time.  If you want to be safe, you can download the [minified OpenShare.js file](https://github.com/dsurgeons/OpenShare/blob/master/dist/open-share.js) directly.

```
<!doctype html>
<body>
  <script src='your-folder/open-share.js'></script>
</body>
```

#### NPM

You can install OpenShare through npm:

```
npm install open-share --save
```

`require` it in your js file:

```
var OpenShare = require('open-share')
```

If you are not using the OpenShare JS API (only the data attribute API) then all you need to do is:

```
require('open-share') // data attribute API just works 🚀
```

#### NPM (custom builds)

You can `require` just the parts of OpenShare that you need.

##### Examples:
If you only need to create share nodes:

```
var share = require('open-share/share')
```

> Before:

```
var shareNode = new OpenShare.share(options, element)
```

> After:

```
var shareNode = new share(options, element)
```

---
If you only need to create count nodes:

```
var count = require('open-share/count')
```

> Before:

```
var countNode = new OpenShare.count(options)
```

> After:

```
var countNode = new count(options)
```