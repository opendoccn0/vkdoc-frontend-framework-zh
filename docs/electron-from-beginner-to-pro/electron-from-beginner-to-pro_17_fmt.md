# 监听更新

在`fs`模块中另一个有用的方法是`fs.watch()`方法。

```
fs.watch(fileName, {
  persistent: true
}, function(event, filename) {
  console.log(event + " event occurred on " + filename)
})
```