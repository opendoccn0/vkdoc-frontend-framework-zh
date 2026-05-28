# 删除目录

当需要从用户计算机中删除目录时，可以使用`fs.rmdir()`或`fs.rmdirSync()`方法。只需将目录路径传递给这些方法即可。它不会提示用户确认操作。

```javascript
fs.rmdir(myDir, function(err){
    if (err) {
        console.log('rmdir err:'+err)
        return
    }
    console.log('deleted the directory')
})
```

关于此模块的更多信息，请参考 Node 文档，因为还有许多其他方法值得了解。