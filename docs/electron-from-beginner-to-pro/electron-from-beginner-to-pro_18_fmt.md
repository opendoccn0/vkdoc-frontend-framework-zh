# 工作目录

在之前的所有示例中，我们只处理文件。`fs`模块也支持处理目录。要创建新目录，使用`fs.mkdir()`方法。

```
fs.mkdir(`myDir`, function(`err`){
if (`err`) {
console.log('mkdir err:'+`err`)
}
console.log('New Directory Created')
})
```