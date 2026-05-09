# 读取目录内容

通常需要读取整个目录的内容。为此，使用`fs.readdir()`或`fs.readdirSync()`方法。调用任一方法的结果将是包含父目录下文件和目录的数组。如果我们读取`electron-quick-start`目录：

```
fs.readdir('./', function(err, files){
if (err) {
console.log('readdir err:'+err)
return
}
console.log(files)
})
```

将得到以下数组：

```
[".git", ".gitignore", "LICENSE.md", "README.md", "index.html", "main.js", "node_modules", "package.json", "renderer.js"]
```

