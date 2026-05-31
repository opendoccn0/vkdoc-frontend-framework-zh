# 文件保存对话框

`showSaveDialog`方法类似于`openFileDialog`，只是参数更少。让我们在`index.html`中添加一个新按钮：

```
Save
```

并在`render.js`文件中添加以下代码：

```
const saveFileBtn = document.getElementById('saveFile')
saveFileBtn.addEventListener('click', function (event) {
ipc.send('save-file-dialog')
})
```

最后，在`main.js`中，我们将添加 IPC 监听器：

```
ipc.on('save-file-dialog', function (event) {})
```

让我们探索可以在`showSaveDialog`中设置的参数。与它的同类方法一样，第一个参数是应用程序窗口的引用。这个参数是可选的；如果包含它，对话框将以附加表单的形式出现（图 7-5）。

![A437153_1_En_7_Fig5_HTML.jpg](img/A437153_1_En_7_Fig5_HTML.jpg)

图 7-5。启用了表单选项的对话框

保存对话框有四个可以设置的选项：`title`、`defaultPath`、`buttonLabel`和`filters`。这些参数应与文件打开对话框中的参数相同。

```
ipc.on('save-file-dialog', function (event) {
let startPath = '';
if (process.platform === 'darwin') {
startPath = '/Users//Documents/'
}
dialog.showSaveDialog({
title: 'Save file...',
defaultPath: '/Users//Documents/highscores.txt',
buttonLabel: "Save",
filters: [
{ name: 'Text', extensions: ['txt'] }
]
}, function (file) {
console.log(file)
})
})
```

有几个细微的差异需要注意。第一个差异是`defaultPath`字符串。如果只传入路径，对话框将默认使用"Untitled"作为文件名。如果想给这个对话框传入建议的文件名，请将其作为`defaultPath`的一部分。

第二个差异是文件将继承`FileFilter`数组中最后一个条目的扩展名（如果设置了的话）。因此，如果没有设置默认名称，可能需要通过`filters`来设置首选扩展名。注意，如果启用了"隐藏扩展名"选项，则文件名将不显示扩展名，无论`FileFilter`设置如何。

该方法的结果是用户选择的完整文件路径。

```
/Users//Documents/highscores.txt
```

实际写入文件将通过 Node 的`FS`模块完成。在这个简单示例中，我们将保存一个小的文本字符串作为高分数据。以下是完整的文件保存对话框：

```
ipc.on('save-file-dialog', function (event) {
let startPath = "";
if (process.platform === 'darwin') {
startPath = '/Users//Documents/'
}
dialog.showSaveDialog({
title: 'Save file...',
defaultPath: startPath +'highscores.txt',
buttonLabel: "Save",
filters: [
{ name: 'Text', extensions: ['txt'] }
]
}, function (file) {
console.log(file);
if (file) {
let theData = "Chris,10000"
FS.writeFile(file, theData, function (err) {
if (err === null) {
console.log('It\'s saved!');
} else {
//ERROR OCCURRED
console.log(err);
}
});
}
})
})
```

