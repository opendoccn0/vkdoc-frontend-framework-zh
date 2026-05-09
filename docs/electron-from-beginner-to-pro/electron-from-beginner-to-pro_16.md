# 删除文件

如果需要删除用户计算机上的文件，可以使用`fs.unlink()`方法。由于这些命令基于标准 POSIX 函数（一套用于操作文件和目录的标准命令集），因此删除函数被称为`unlink`。作为良好的实践，应在尝试删除文件之前使用`fs.existsSync()`方法测试文件是否存在。

```
if ( fs.existsSync(filePath) ) {
fs.unlink(filepath,function(err){
if(err){
console.log("An error ocurred updating the file"+ err.message)
return
}
console.log("File succesfully deleted")
})
}
```

