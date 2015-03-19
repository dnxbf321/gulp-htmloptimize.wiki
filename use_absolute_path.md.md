## 示例二 —— 使用绝对路径
```
|
+- test
|   +- index.html
|   +- assets
|       +- js
|          +- a.js
|          +- b.js
|   +- css
|       +- a.css
|       +- b.css
+- dist
|   +- index.html
|   +- static
|       +- merge2.css
|       +- merge2.js
```

####gulp task
```js
var htmloptimize = require('gulp-htmloptimize');
gulp.task('htmloptimize', function() {
  return gulp.src('./test/**/*.html')
    .pipe(htmloptimize({}))
    .pipe(gulp.dest('./dist'));
});
```

test/index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <!-- 将 a.css、b.css 合并到 merge2.css，tag 决定的顺序将高于 @import 规则，这里是 a.css concat b.css -->
  <!-- build:css /static/merge2.css -->
  <link rel="stylesheet" href="/test/css/a.css">
  <link rel="stylesheet" href="/test/css/b.css">
  <!-- endbuild -->
  <title>test</title>
</head>
<body>
  test body.
  <!-- 合并 a.js、b.js 到 merge2.js -->
  <!-- build:js /static/merge2.js -->
  <script src="/test/assets/js/a.js"></script>
  <script src="/test/assets/js/b.js"></script>
  <!-- endbuild -->
</body>
</html>
```
=>
dist/index.html
```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <link rel="stylesheet" href="/static/merge2.css">
  <title>test</title>
</head>
<body>
  test body.
  <script src="/static/merge2.js"></script>
</body>
</html>
```

test/css/a.css
```css
@import url(b.css);

body {
  height: 100px;

  background: #000;

  transform: scale(0.5);
}
```

test/css/b.css
```css
html {
  padding: 30px;
}
```
=>
dist/static/merge2.css
```css
body{height:100px;background:#000;-webkit-transform:scale(.5);-ms-transform:scale(.5);transform:scale(.5)}html{padding:30px}
```


test/assets/js/a.js
```js
(function(global, userAgent) {
  var isMobile = /mobile/i.test(userAgent);
  var browser = {
    ios: /iphone|ipod|ipad/i.test(userAgent),
    android: /android/i.test(userAgent),
    wechat: /micromessenger/i.test(userAgent),
    weibo: /weibo/i.test(userAgent)
  };
  global.browser = browser;
}(window, navigator.userAgent.toLowerCase()));
```

test/assets/js/b.js
```js
console.log('hello world!');
```

=>
dist/static/merge2.js
```js
(function(e,t){var n=/mobile/i.test(t),r={"ios":/iphone|ipod|ipad/i.test(t),"android":/android/i.test(t),"wechat":/micromessenger/i.test(t),"weibo":/weibo/i.test(t)};e.browser=r})(window,navigator.userAgent.toLowerCase()),console.log("hello world!")
```