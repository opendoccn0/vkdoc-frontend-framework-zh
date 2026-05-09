# 消息对话框

除了成对的"文件打开"和"文件保存"方法外，Dialog API 还支持显示消息对话框（图 7-6）。这些对话框通常被称为警告对话框。

![A437153_1_En_7_Fig6_HTML.jpg](img/A437153_1_En_7_Fig6_HTML.jpg)

图 7-6。消息对话框示例

`showMessageBox`方法也遵循相同的一般参数顺序：`browserWindow`、`options`和回调函数。MessageBox 有四种变体：`info`、`error`、`question`和`none`。这些通过设置`options`对象中的`type`属性来定义。在 macOS 上，这些 MessageBox 类型的显示没有区别，但在 Windows 上，图标会根据类型变化（见图 7-7 至 7-10）。

![A437153_1_En_7_Fig10_HTML.jpg](img/A437153_1_En_7_Fig10_HTML.jpg)

图 7-10。Windows 上的`none`类型 MessageBox

![A437153_1_En_7_Fig9_HTML.jpg](img/A437153_1_En_7_Fig9_HTML.jpg)

图 7-9。Windows 上的警告类型 MessageBox

![A437153_1_En_7_Fig8_HTML.jpg](img/A437153_1_En_7_Fig8_HTML.jpg)

图 7-8。Windows 上的`error`类型 MessageBox

![A437153_1_En_7_Fig7_HTML.jpg](img/A437153_1_En_7_Fig7_HTML.jpg)

图 7-7。Windows 上的`info`类型 MessageBox

让我们扩展 Electron 对话框示例，以支持显示这些类型。

在`index.html`中，我们将为每种类型添加四个按钮：

```
Message Box
Info Type Dialog
Error Type Dialog
Question Type Dialog
None Type Dialog
```

在`renderer.js`文件中，我们将获取每个按钮的引用：

```
const infoDialogBtn = document.getElementById('info')
const errorDialogBtn = document.getElementById('error')
const questionDialogBtn = document.getElementById('question')
const noneDialogBtn = document.getElementById('none')
```

然后为每个按钮创建点击事件监听器：

```
infoDialogBtn.addEventListener('click', function (event) {
ipc.send('display-dialog', 'info')
})
errorDialogBtn.addEventListener('click', function (event) {
ipc.send('display-dialog', 'error')
})
questionDialogBtn.addEventListener('click', function (event) {
ipc.send('display-dialog', 'question')
})
noneDialogBtn.addEventListener('click', function (event) {
ipc.send('display-dialog', 'none')
})
```

我们将利用在 IPC 调用中传递额外参数的能力，来传递我们想要显示的对话框类型。在`main.js`文件中，我们可以创建这个起始监听器。

```
ipc.on('display-dialog', function (event, dialogType) {
console.log(dialogType)
})
```



让我们展开对话框`options`参数中的属性。  
第一个要设置的属性是定义自定义按钮标签。  
该属性可以接受一个字符串作为标签，或一个字符串数组作为多个标签。在 macOS 上，按钮的顺序是从右到左排列的。在 Windows 上，按钮是垂直排列的。  
因此，将对话框按钮设置为此数组：

```
dialog.showMessageBox({
buttons: ['保存', '取消', '不保存']
})
```

这会使我们的对话框在图 7-11 中显示如下（暂不包含标题和描述，因为它们尚未添加）。

![A437153_1_En_7_Fig11_HTML.jpg](img/A437153_1_En_7_Fig11_HTML.jpg)

图 7-11.  
macOS 上的消息对话框

另需注意，在 Windows 上：如果此数组包含字符串`'Cancel'`或`'No'`，则该按钮将自动定位在对话框底部。

下一个可设置的属性是`defaultId`。这个整数值会告诉对话框将`button`数组中的哪一项设置为默认按钮。由于我们希望`保存`按钮作为默认操作，因此可以将此值设置为`0`，不过，即使不设置此参数，默认值也是`0`。

```
defaultId: 0
```

`canceled`属性仅在 Windows 平台上使用，并且仅当`buttons`数组不包含`'Cancel'`或`'No'`时生效。由于 Windows 消息对话框的右上角也包含一个关闭按钮，因此我们可以为元素分配此索引值。如果`buttons`数组确实包含上述任一字符串，则该按钮将返回与显示的`Cancel`或`No`按钮相同的值。

定义好按钮后，我们可以将注意力转向对话框中的文本。`dialog`方法包含三个独立的文本元素：`title`、`message`和`detail`。

`title`属性仅在 Windows 上使用，并显示在对话框的顶部。

下一个显示属性是`message`字符串。在前面的 macOS 示例中，此文本以较大字体且加粗显示。

最后一个文本显示属性是`detail`字符串。这是显示在对话框主体中的内容。以下是目前为止的`showMessageBox`代码：

```
dialog.showMessageBox({
type: dialogType,
buttons: ['保存', '取消', '不保存'],
defaultId: 0,
cancelId: 1,
title: '保存分数',
message: '备份您的分数文件？',
detail: '消息详情'
})
```

此代码将创建一个如图 7-12 所示的对话框。

![A437153_1_En_7_Fig12_HTML.jpg](img/A437153_1_En_7_Fig12_HTML.jpg)

图 7-12.  
消息对话框

## 自定义图标

在 Mac 上，每种对话框类型显示的图标都是应用程序图标。如果您想使用自定义图标，例如在应用程序图标上叠加警告图标，请参见图 7-13 所示。

![A437153_1_En_7_Fig13_HTML.jpg](img/A437153_1_En_7_Fig13_HTML.jpg)

图 7-13.  
一个自定义图标示例

首先，我们需要在`main.js`文件中从 Electron 导入`nativeImage`模块。

```
const nativeImage = electron.nativeImage
```

此模块允许我们更方便地处理图标。这里我们将引用自定义图标：

```
let warningIcon = nativeImage.createFromPath('images/warning.png') [建议在这里使用 path 模块]
```

然后在对话框选项中将`icon`属性设置为此值：

```
ipc.on('display-dialog', function (event, dialogType) {
dialog.showMessageBox({
type: dialogType,
buttons: ['保存', '取消', '不保存'],
defaultId: 0,
cancelId: 1,
title: '保存分数',
message: '备份您的分数文件？',
detail: '消息详情',
icon: warningIcon
}, function (index) {
console.log(index)
});
})
```

因此，现在显示对话框时，将显示我们的自定义图标而不是默认图标（图 7-14）。

![A437153_1_En_7_Fig14_HTML.jpg](img/A437153_1_En_7_Fig14_HTML.jpg)

图 7-14.  
使用自定义图标的对话框

您可能会考虑编写更通用的对话框方法，通过输入参数按需切换图标、标签和按钮文本。

## 处理响应

回调函数会接收对话框响应的索引值。

```
ipc.on('display-dialog', function (event, dialogType) {
console.log(dialogType)
dialog.showMessageBox({
type: dialogType,
buttons: ['保存', '取消', '不保存'],
defaultId: 0,
cancelId: 1,
title: '保存分数',
message: '备份您的分数文件？',
detail: '消息详情',
icon: warningIcon
}, function (index) {
console.log(index)
})
})
```

根据代码结构的不同，您可以在此函数内处理响应，或向渲染进程发送一条`ipc`消息来处理它。

## 错误对话框

尽管`showMessageBox`确实支持`error`类型，但还有另一个方法可在应用尚未触发`ready`事件时调用。这就是`showErrorBox`方法；示例如图 7-15 所示。此方法接受两个参数：标题和内容。目前不支持自定义图标。

![A437153_1_En_7_Fig15_HTML.jpg](img/A437153_1_En_7_Fig15_HTML.jpg)

图 7-15.  
错误消息对话框。默认情况下它将使用应用程序的图标。

```
dialog.showErrorBox('糟了！', '赛隆人报告在左舷机库甲板！')
```

此方法不支持自定义图标，也不支持更改按钮选项（有一个默认的`'确定'`按钮可以关闭对话框，但无法自定义）。另外注意，此方法没有回调函数，因为只能发生单一响应。

## 总结

在本章中，我们探讨了文件保存和文件打开对话框及其显示选项。我们还研究了消息对话框。我们审视了此方法的各种变体，以便您能根据平台的用户界面指南显示正确的类型。最后，我们演示了简单的错误对话框方法。

## WebContents、屏幕和区域设置

GitHub 的开发团队为 Electron 增加了许多优秀功能。本章中，我们希望您了解并尝试其中一些功能。

首先，我们将研究`BrowserWindow`的一个名为`webContents`的属性，它有许多事件和方法，但我们将重点关注几个我们认为您应该熟悉的项目：捕获事件、管理窗口以及将窗口捕获为图像或 pdf 文件。之后，我们将查看`screens`模块，学习如何检测用户系统连接的屏幕。最后，我们将回顾如何检测系统区域设置，以便在应用程序中为用户显示正确的语言。

让我们先设置好 Electron 快速启动项目，这样就有了一个干净的起点。

## 开始入门

与每个示例一样，我们使用 Electron 快速启动示例。我们将使用`git clone`在新文件夹中创建快速启动的一个新副本，本例中文件夹命名为`webcontents-screens-locale-example`。  
首先，打开终端并导航到您希望放置代码的文件夹。

```
git clone https://github.com/electron/electron-quick-start webcontents-screens-locale-example
```

接下来，将当前目录更改为`electron-quick-start`。

```
cd webcontents-screen-locals-example
```

现在，我们需要安装依赖项：

```
npm install
```

最后，用以下命令重置 Git：

```
git init
```

现在，您已经安装了我们的示例项目，在终端应用中输入`npm start`，确保应用按预期加载和运行。

让我们花点时间修改这个`package.json`文件，通过更新一些节点来匹配我们自己的项目。

1.  将`name`节点更改为`"webcontents-screens-locale-example"`。
2.  将版本号更改为`"0.0.1"`，因为我们才刚刚开始。
3.  在描述中，我们使用类似`"演示在线检测的 Electron 示例应用程序"`的内容。



#### 4. 移除存储库节点。如果您决定将结果放入存储库，可以使用正确的地址更改或重新添加此节点。

#### 5. 关键词可以是 "Electron," "webcontents,", "screens," "locale," "example."。

#### 6. "author"：在此处填写您的姓名。

#### 7. 将 "license" 节点改为 "MIT"。

现在我们已经创建了 `webcontents-screens-locale-example` 项目并确保它可以运行，让我们开始对代码进行一些修改。

## 探索 Electron 的 WebContents

如果您想用 GitHub Electron 构建一个 Web 浏览器，您会频繁使用 Electron 的 `webContents` 事件发射器。请注意，我们并不建议您用 Electron 构建浏览器。虽然有人这样做过，但这听起来工作量很大。尽管如此，`webContents` 对象中的许多事件和方法，除了我们想提醒您注意的几个项目外，您的应用程序可能并不需要。

Web 内容可以直接在主进程中访问，也可以作为 `BrowserWindow` 实例的一部分访问。如何访问 `webContents` 的事件和方法取决于您要完成的任务。在本章中，我们将尝试为您提供一些关于如何访问这些事件和方法的指导。

我们首先要做的是查看 `webContents` 在打印到控制台时的样子。打开您喜欢的代码编辑器中的 `main.js` 文件，首先添加 `webContents` 常量的代码行以及控制台日志语句，如下所示，放在代码顶部：

```javascript
const electron = require('electron')
// 模块，用于控制应用程序生命周期。
const app = electron.app
// 模块，用于创建原生浏览器窗口。
const BrowserWindow = electron.BrowserWindow
const webContents = electron.webContents
const path = require('path')
const url = require('url')
console.log('webContents', webContents.getAllWebContents())
```

我们在这里所做的只是创建一个常量，让我们能够访问 Electron 的 `webContents` 对象，然后使用 `webContents.getAllWebContents()` 方法将 `webContents` 对象的内容记录到控制台。保存文件，然后在终端应用程序中运行 `npm start` 命令，查看输出结果（图 8-1）。

![A437153_1_En_8_Fig1_HTML.jpg](img/A437153_1_En_8_Fig1_HTML.jpg)

**图 8-1.** 控制台中的消息显示启动时 `webContents` 是一个空数组

好吧，这没什么令人兴奋的。我们看到的唯一输出是 `webContents []`。当然，我们是有意这样做的，以便向您展示在应用程序启动过程的早期阶段，`webContents` 是一个空数组。换句话说，在我们将 `BrowserWindow` 对象添加到屏幕之前，这个数组中不会显示任何内容。我们现在就来操作。

在 `createWindow` 函数的底部，将这里看到的控制台日志添加到您的代码中 `createWindow` 方法的底部。

```javascript
function createWindow () {
// 创建浏览器窗口。
mainWindow = new BrowserWindow({width: 800, height: 600})
// 然后加载应用的 index.html。
mainWindow.loadURL(url.format({
pathname: path.join(__dirname, 'index.html'),
protocol: 'file:',
slashes: true
}))
// 打开开发者工具。
// mainWindow.webContents.openDevTools()
// 当窗口关闭时触发。
mainWindow.on('closed', function () {
// 取消引用窗口对象，通常如果您的应用支持多窗口，您会将窗口存储在一个数组中，这时应该删除相应的元素。
mainWindow = null
})
console.log('webContents', webContents.getAllWebContents());
}
```

退出示例 Electron 应用程序，保存文件，然后在终端中再次运行 `npm start` 命令，这样我们就能看到在应用程序中创建窗口后 `webContents` 内部显示的内容（图 8-2）。

![A437153_1_En_8_Fig2_HTML.jpg](img/A437153_1_En_8_Fig2_HTML.jpg)

**图 8-2.** 新控制台日志显示创建窗口后的 `webContents` 数组

这样看起来好多了，对吧？数据真多！我们把它打印出来，以便查看其中的内容。

```
webContents []
webContents [ WebContents {
webContents: [Circular],
history: [],
currentIndex: -1,
pendingIndex: -1,
inPageIndex: -1,
_events:
{ 'navigation-entry-commited': [Function],
'ipc-message': [Function],
'ipc-message-sync': [Function],
'pepper-context-menu': [Function],
'devtools-reload-page': [Function],
'will-navigate': [Function],
'did-navigate': [Function],
destroyed: [Object],
'devtools-opened': [Function],
'-new-window': [Function],
'-web-contents-created': [Function],
'-add-new-contents': [Function],
move: [Function],
activate: [Function],
'page-title-updated': [Function] },
_eventsCount: 15,
_maxListeners: 0,
browserWindowOptions: { width: 800, height: 600 } } ]
```

当然，第一行是我们的第一次控制台日志调用，返回一个空数组。第二行开始变得有趣。数组内部是一个 `WebContents` 对象，这里以一种原始的方式展现出来。您可以看到有一个 `history` 数组，它包含表示此窗口加载的页面的对象。`currentIndex`、`pendingIndex` 和 `inPageIndex` 是 `WebContents` 跟踪历史记录的方式。接下来的一组行是一个对象，包含了对 `WebContents` 使用的内部事件的引用。最后，底部是 `browserWindowOptions` 对象，它显示了创建窗口时指定的选项。我们来测试一下。

在我们的 `createWindow` 方法内部，用以下加粗的行更新代码。

```javascript
function createWindow () {
// 创建浏览器窗口。
mainWindow = new BrowserWindow({width: 800, height: 600, title: 'hello world'})
```

现在我们可以运行 `npm start` 命令，在控制台日志输出中看到窗口的标题（图 8-3）。

![A437153_1_En_8_Fig3_HTML.jpg](img/A437153_1_En_8_Fig3_HTML.jpg)

**图 8-3.** `webContents` 数组的控制台输出

明白原理了吗？如果您看不清，有趣的部分是这样的：

```
browserWindowOptions: { width: 800, height: 600, title: 'hello world' }
```

## 开始前的一些准备

为了使这个示例对我们展示的内容更有效，我们需要对当前代码进行一些更新。这个示例将创建两个窗口，我们也可以创建两个独立的方法。但让我们实际一点，将当前的 `createWindow` 方法更新得更具动态性。让我们将 `createWindow` 改成这样：

```javascript
function createWindow (fileStr, options) {
// 创建浏览器窗口。
let win= new BrowserWindow(options)
// 然后加载应用的 index.html。
win.loadURL(url.format({
pathname: path.join(__dirname, fileStr),
protocol: 'file:',
slashes: true
}))
// 打开开发者工具。
// win.webContents.openDevTools()
// 当窗口关闭时触发。
win.on('closed', function () {
// 取消引用窗口对象，通常如果您的应用支持多窗口，您会将窗口存储在一个数组中，这时应该删除相应的元素。
win = null
})
return win
}
```

注意加粗的项目。我们的 `createWindow` 方法现在接受两个参数：`fileStr`，预计是窗口将要加载的文件名；以及 `options`，预计是一个包含窗口设置的对象。接下来，我们为新窗口创建一个名为 `win` 的变量，通过传递 `options` 参数实例化该窗口，使用 `fileStr` 参数加载该窗口的 URL，最后返回该窗口。

现在，为了让这一切生效，我们需要修改 `ready` 事件监听器。进行如下更改：

```javascript
app.on('ready', () => {
mainWindow = createWindow('index.html', { width: 800, height: 600, title: 'MAIN' })
})
```



在这里，我们通过向 `createWindow` 方法传递参数来设置 `mainWindow` 变量。很好。现在，还需要做一件事才能使其正常工作。打开 `index.html` 文件，删除头部 `title` 标签内的文本。代码应该如下所示：

我们在此处清除 HTML 头部标题的原因是，目前在 macOS 上，如果头部存在标题，则 Electron 窗口创建过程中不会覆盖该标题。此问题在 Windows 平台上不会出现。

让我们在终端中运行 `npm start` 命令，确保它正常工作（图 8-4）。

![A437153_1_En_8_Fig4_HTML.jpg](img/A437153_1_En_8_Fig4_HTML.jpg)

图 8-4. 更新后的主窗口

请注意，标题栏中的标题现在是“MAIN”。不错吧。一个以更动态方式创建的窗口。再做一处更改，我们就可以继续了。首先，在文件顶部，更新下面这一行，以便我们有一个名为 `secondWindow` 的新变量。

```javascript
let mainWindow, secondWindow
```

现在，让我们更新“ready”监听器，以创建另一个窗口：

```javascript
app.on('ready', () => {
  mainWindow = createWindow('index.html', { width: 800, height: 600, title: 'MAIN' })
  secondWindow = createWindow('index.html', { width: 400, height: 400, title: 'SECOND' })
})
```

如果一切顺利，我们应该能看到两个窗口。我们通过运行 `npm start` 命令来检查一下（图 8-5）。

![A437153_1_En_8_Fig5_HTML.jpg](img/A437153_1_En_8_Fig5_HTML.jpg)

图 8-5. 主窗口和第二个窗口加载

完成。现在我们准备继续为项目添加一些事件监听器。

## WebContents 事件

现在，既然你对 `WebContents` 对象代表什么有了初步了解，并且能够设置项目加载两个窗口，那我们就开始利用 `webContents` 来获取更多信息。`BrowserWindow` 的 `WebContents` 对象会触发一些你可能在应用程序中需要用到的事件。为了让你了解这些事件有哪些，以下是按字母顺序列出的事件：

*   “before-input-event”
*   “certificate-error”
*   “context-menu”
*   “crashed”
*   “cursor-changed”
*   “destroyed”
*   “devtools-closed”
*   “devtools-focused”
*   “devtools-opened”
*   “devtools-reload-page”
*   “did-change-theme-color”
*   “did-fail-load”
*   “did-finish-load”
*   “did-frame-finish-load”
*   “did-get-response-details”
*   “did-get-redirect-request”
*   “did-navigate”
*   “did-navigate-in-page”
*   “did-start-loading”
*   “did-stop-loading”
*   “dom-ready”
*   “found-in-page”
*   “login”
*   “media-started-playing”
*   “media-paused”
*   “new-window”
*   “page-favicon-updated”
*   “paint”
*   “plugin-crashed”
*   “select-client-certificate”
*   “select-bluetooth-device”
*   “update-target-url”
*   “will-attach-webview”
*   “will-navigate”
*   “will-prevent-unload”

根据你所构建的应用程序的功能，并非所有这些事件都与你的需求相关。它们的命名非常实用，因此你可以猜出它们代表什么。我们在此列出每个事件是为了让你了解 `webContents` 会触发多少事件，如果你对其中任何一个感兴趣，应该查阅文档以清楚了解它们的作用。我们假设你正在创建一个基本上独立运行，且不从互联网加载 Web 应用程序的应用。基于这一假设，我们将重点讨论几个你可能觉得有用的事件：“did-start-loading”、“did-get-response-details”、“dom-ready”、“did-finish-load”和“did-stop-loading”。

如果你想探索其他可用事件，请随意使用本练习生成的代码作为起点进行研究。

## “did-start-loading” 事件

我们要看的第一个事件是“did-start-loading”事件。这个事件由窗口的 `WebContent` 对象触发，奇怪的是，它在窗口开始加载时发生。出于各种原因，我们可能希望在我们的应用程序的主进程中捕获此事件，也许是为了通知用户这一活动，或触发另一个活动。让我们在 `createWindow` 方法中创建一个监听器，看看它是如何工作的。在 `main.js` 文件中，`createWindow` 方法的底部，`return window` 这一行之前，添加以下事件处理程序：

```javascript
win.webContents.on('did-start-loading', event => {
  console.log('did-start-loading', event.sender.webContents.browserWindowOptions.title)
})
```

这是一个非常简单的事件监听器，通常用于调试。因为知道 `event.sender` 是一个 `BrowserWindow` 对象，并且有一个 `webContents` 属性，所以我们可以在控制台中记录 `browserWindowOptions` 的 `title` 属性。运行 `npm start` 命令看看效果（图 8-6）。

![A437153_1_En_8_Fig6_HTML.jpg](img/A437153_1_En_8_Fig6_HTML.jpg)

图 8-6. 我们发送到控制台的消息未收到

等等。这不起作用。我们哪里做错了？良好的做法是在事件触发之前将事件监听器放置在对象上。在这种情况下，由于“did-start-loading”事件是在调用 `window.loadURL()` 时触发的，我们需要在该行之前附加该事件。将那一行代码上移到 `win` 变量创建之后的位置：

```javascript
function createWindow (fileStr, options) {
  // 创建浏览器窗口。
  let win = new BrowserWindow(options)
  win.webContents.on('did-start-loading', event => {
    console.log('did-start-loading', event.sender.webContents.browserWindowOptions.title)
  })
```

现在我们可以运行 `npm start` 命令，看看事件是否被正确捕获（图 8-7）。

![A437153_1_En_8_Fig7_HTML.jpg](img/A437153_1_En_8_Fig7_HTML.jpg)

图 8-7. 现在控制台消息出现在终端窗口中

现在我们可以看到控制台日志以及我们发送给 `createWindow` 方法的标题。太棒了。现在我们可以添加几个在你的应用程序中可能重要的其他事件：“dom-ready”、“did-finish-load”和“did-stop-loading”。在 `main.js` 文件中，紧接在“did-start-loading”事件监听器下方，添加“dom-ready”、“did-finish-load”和“did-stop-loading”的监听器，如下所示：

```javascript
function createWindow (fileStr, options) {
  // 创建浏览器窗口。
  let window = new BrowserWindow(options)
  window.webContents.on('did-start-loading', event => {
    console.log('did-start-loading', event.sender.webContents.browserWindowOptions.title)
  })
  window.webContents.on('dom-ready', event => {
    console.log('dom-ready')
  })
  window.webContents.on('did-finish-load', event => {
    console.log('did-finish-load', event.sender.webContents.getTitle())
  })
  window.webContents.on('did-stop-loading', event => {
    console.log('did-stop-loading', event.sender.webContents.id)
  })
  // 并加载应用的 index.html。
  window.loadURL(url.format({
    pathname: path.join(__dirname, fileStr),
    protocol: 'file:',
    slashes: true
  }))
  // 当窗口关闭时发出。
  window.on('closed', function () {
    // 取消引用窗口对象，如果你的应用支持多窗口，通常会将窗口存储
    // 在数组中，此时应删除相应的元素。
    window = null
  })
  return window
}
```

我们有意包含了这些事件，每个事件都有特定目的。请注意每个监听器中 `console.log` 调用的不同。“dom-ready”的监听器只是记录事件名称，而“did-finish-load”记录发送方的 `WebContent` 标题，“did-stop-loading”记录发送方的 `WebContent` 的 `id`。



作为一个小提醒，请记住这些事件名称之间的区别：“`load`”和“`loading`”分别出现在“`did-finish-load`”和“`did-stop-loading`”中。如果你决定同时使用这两个事件，但其中一个没有被捕获，你可能错误地使用了“`did-finish-loading`”而不是“`did-finish-load`”。这两个事件名称可能会让你措手不及。

在终端中运行`npm start`命令，看看会发生什么（图 8-8）。

![A437153_1_En_8_Fig8_HTML.jpg](img/A437153_1_En_8_Fig8_HTML.jpg)

**图 8-8.** 来自事件监听器的消息出现在终端窗口中

很有趣，对吧？以下是控制台日志的输出，供我们回顾。

```
did-start-loading MAIN
did-start-loading SECOND
dom-ready
dom-ready
did-finish-load index.html
did-stop-loading 1
did-finish-load index.html
did-stop-loading 2
```

首先注意，每条消息都记录了两遍。前两条消息当然可以帮助你理解原因，那是因为我们打开了两个窗口。现在，让我们花点时间思考一下我们新事件监听器的控制台日志。

你是否期望“`dom-ready`”最后出现？或者是“`did-finish-load`”？作为 Web 开发者，我们通常习惯于关注“`dom-ready`”事件，但“`did-finish-load`”和“`did-stop-loading`”都发生在“`dom-ready`”事件触发之后。而且，如果你的`BrowserWindow`对象加载的应用程序很复杂——比如一个 Angular 或 React 应用程序，而不是我们当前加载的简单`index.html`文件——那么该应用程序可能也在等待“`dom-ready`”事件触发。如果你的主进程在尝试与窗口交互之前等待窗口准备就绪，你可能希望依赖“`did-stop-loading`”事件。

为什么“`did-finish-load`”事件记录的是“`index.html`”而不是“`MAIN`”或“`SECOND`”？我们之前也对此感到疑惑。在我们的调查中，似乎依赖`getTitle`方法不是好主意，因为它没有显示我们请求的信息。至少我们可以看到在“`did-stop-loading`”中 ID 似乎是正确的。

让我们在“`did-finish-load`”监听器中尝试其他方法，看看能否做得更好。在`main.js`文件中将以下代码修改为粗体部分：

```javascript
window.webContents.on('did-finish-load', event => {
console.log('did-finish-load', BrowserWindow.fromId(event.sender.webContents.id).getTitle())
})
```

再次注意，如果你没有移除 HTML 头部中的标题文本，那么捕获到的可能是该文本，而不是动态设置的那个。

我们在这里所做的是利用`BrowserWindow`类的`fromId`方法，传入事件发送者的`WebContents`的`id`来获取窗口对象，以便对其调用`getTitle()`。我知道这听起来像技术上的花活，但如果你想要一种一致的方式获取窗口标题，这个方法可能会很有用。

运行`npm start`命令，看看它的效果（图 8-9）。

![A437153_1_En_8_Fig9_HTML.jpg](img/A437153_1_En_8_Fig9_HTML.jpg)

**图 8-9.** 事件监听器捕获到更好的信息

## `capturePage` 方法

`WebContents`对象还有另一个你可能希望利用的好特性：`capturePage`方法。捕获应用程序的屏幕是开发者经常被要求实现的功能。幸运的是，Electron 的开发者让我们可以轻松捕获窗口的图像，Electron 的进程间通信使得主进程和渲染进程之间的通信变得简单，而 Node.js 使得保存图像变得容易。这个示例需要花点时间设置，但我们确信你会发现它很有价值。

让我们从渲染进程开始。打开你的`index.html`文件。记住，我们正在使用这个文件作为“`MAIN`”和“`SECOND`”两个窗口的基础，因此对这个文件的更改将同时出现在两个窗口中。在`index.html`代码中，在`body`元素的结束标签（`</body>`）上方进行以下更新：

```html
<button id="captureButton">Capture PNG</button>
```

基本上，我们只是向窗口添加了一个按钮。现在，打开`renderer.js`文件，渲染进程的 JavaScript 代码存储在这里。目前只有几行注释文本。将以下代码添加到文件中：

```javascript
const { ipcRenderer } = require('electron')
document.getElementById('captureButton').addEventListener('click', captureButtonClickHandler)
function captureButtonClickHandler() {
ipcRenderer.send('capture-window')
}
```

在代码的第一行，我们将 Electron 的`ipcRenderer`模块添加到项目中。如果你还记得前面章节的内容，`ipcRenderer`是渲染进程与主进程通信的方式。下一行是我们添加到`index.html`文件中的“`captureButton`”元素的点击监听器。最后，我们添加了`captureButtonClickHandler`方法，在该方法中，我们通过“`capture-window`”事件调用主进程。在我们继续讨论此示例的主进程部分之前，让我们运行`npm start`命令并查看我们得到的结果（图 8-10）。

![A437153_1_En_8_Fig10_HTML.jpg](img/A437153_1_En_8_Fig10_HTML.jpg)

**图 8-10.** 新按钮出现在两个窗口中

两个窗口？确认。每个窗口上都有新按钮？确认。我们通过检查了！现在打开`main.js`文件，并将以下代码以粗体形式添加到文件顶部：

```javascript
const electron = require('electron')
// Module to control application life.
const app = electron.app
// Module to create native browser window.
const BrowserWindow = electron.BrowserWindow
const webContents = electron.webContents
const ipcMain = electron.ipcMain
const path = require('path')
const url = require('url')
const fs = require('fs')
// Keep a global reference of the window object, if you don't, the window will
// be closed automatically when the JavaScript object is garbage collected.
let mainWindow, secondWindow, windowToCapture
```

这里我们添加了`ipcMain`（用于进程间通信的主进程模块）以及`fs`（Node.js 的文件系统模块，它让我们可以访问计算机的驱动器）。最后，我们添加了`windowToCapture`变量，稍后将用到它。另外，你可能希望删除此处的`console.log()`行，因为它是不必要的。

接下来，在`main.js`文件的底部添加以下代码：

```javascript
ipcMain.on('capture-window', event => {
windowToCapture = BrowserWindow.fromId(event.sender.webContents.id)
let bounds = windowToCapture.getBounds()
windowToCapture.webContents.capturePage({x: 0, y: 0, width: bounds.width, height: bounds.height}, imageCaptured)
})
function imageCaptured(image) {
let desktop = app.getPath('desktop')
let filePath = desktop + '/' + windowToCapture.getTitle() + '-captured-file.png'
console.log(filePath)
let png = image.toPNG()
fs.writeFileSync(filePath, png)
}
```

这里第一项是“`capture-window`”事件监听器，它设置了`windowToCapture`变量，通过访问`BrowserWindow`的`getBounds`方法创建了一个`bounds`对象（一个包含`x`、`y`、`width`和`height`属性的对象）。最后，监听器调用`BrowserWindow`的`WebContents`的`capturePage`方法，为`x`和`y`传入`0`，然后传入`bounds`对象的`width`和`height`。`capturePage`方法的第二个参数是回调函数`imageCaptured`的名称，当`capturePage`完成其工作时会调用该函数。



```markdown
接下来是`imageCaptured`方法，它期望接收一个`NativeImage`对象作为参数。`NativeImage`是 Electron 提供的一个便捷对象，允许开发者创建 PNG 和 JPEG 格式的应用图标，以处理这类情况。然后，该方法通过调用`app.getPath('desktop')`创建了一个名为`desktop`的变量，这是一个表示电脑桌面文件夹路径的字符串。最佳实践是弹出一个对话框让用户选择文件保存位置，但为了节省时间我们可以走捷径。请查看“对话框”一章获取更多相关信息，并始终记得询问用户希望文件保存在哪里。

获取`desktop`路径后，我们将其与窗口标题拼接，并添加`-captured-file.png`。请注意，`desktop`路径末尾没有斜杠`/`，因此我们在桌面路径和窗口标题之间添加了斜杠。接着，我们调用`NativeImage`的`toPNG()`方法，将窗口图像转换为名为`png`的变量。现在有了`png`和保存路径，剩下的就是保存这个`png`文件。这时就需要用到 FS 模块。通过使用`writeFileSync`方法并传入路径和`png`，我们触发一个写入函数，该函数要么成功执行，要么抛出错误。

顺便提一下，如果您计划在 Electron 应用中保存文件，请确保熟悉 Node.js 的 FS 模块以及`writeFileSync`和`writeFile`方法。我们在这里使用`writeFileSync`是因为它符合我们的需求，但`writeFile`方法是异步运行的，在保存大文件时可能更有助于避免阻塞用户界面。

现在保存文件并运行`npm start`命令，看看效果如何。应用加载后，点击“capture image”按钮。桌面应该会保存一张图片。

我们选择点击名为“SECOND”窗口中的按钮，因此得到了以下结果（图 8-11）。

![A437153_1_En_8_Fig11_HTML.jpg](img/A437153_1_En_8_Fig11_HTML.jpg)

图 8-11 捕获窗口。请注意桌面上的已保存文件。

太棒了。我们的代码成功将文件保存到桌面并正确命名。打开文件查看一下（图 8-12）。

![A437153_1_En_8_Fig12_HTML.jpg](img/A437153_1_En_8_Fig12_HTML.jpg)

图 8-12 捕获的图像。请注意按钮的颜色。

嗯，这不对劲。这个文件有两个问题。首先，按钮为什么是蓝色的？这是因为我们抓取图像时，按钮处于按下状态。所以图像确实正确显示了按钮，但这并不是我们想要的效果。另外，请注意图像背景是灰色的。难道不应该像屏幕上显示的那样是白色吗？

我们可以轻松解决这些问题。首先，在`main.js`文件的“ready”监听器中，用粗体添加以下更新：

```
app.on('ready', () => {
mainWindow = createWindow('index.html', { width: 800, height: 600, title: 'MAIN', backgroundColor: '#FFF' })
secondWindow = createWindow('index.html', { width: 400, height: 400, title: 'SECOND', backgroundColor: '#FFF' })
})
```

这里，我们在`options`对象中添加了`backgroundColor`属性，这样窗口创建时就有了背景颜色。如果不设置此属性，Electron 会认为窗口没有颜色，从而使图像显示为灰色背景（实际上是透明的）。

接下来，我们需要在按钮释放后捕获窗口图像。有几种方法可以实现。我们选择使用 JavaScript 的`setTimeout`方法来触发`capturePage`方法。在`capture-window`监听器中，用粗体进行以下修改：

```
ipcMain.on('capture-window', event => {
windowToCapture = BrowserWindow.fromId(event.sender.webContents.id)
let bounds = windowToCapture.getBounds()
// 这样做可以在按钮弹起时捕获屏幕
setTimeout(() => {
windowToCapture.webContents.capturePage({x: 0, y: 0, width: bounds.width, height: bounds.height}, imageCaptured)
}, 500)
})
```

这段代码等待半秒钟（`setTimeout()`中的`500`参数表示毫秒），然后调用与之前相同的函数来捕获窗口图像。尝试一下，看看结果（图 8-13）。

![A437153_1_En_8_Fig13_HTML.jpg](img/A437153_1_En_8_Fig13_HTML.jpg)

图 8-13 未显示按钮按下状态的窗口捕获图像

好了！这才对嘛！干得好！

## `printToPDF`方法

与`capturePage`方法类似，`WebContents`的`printToPDF`方法也同样实用。其基本设置与`capturePage`示例相同。我们开始吧。

打开`index.html`文件，用粗体添加以下代码以增加第二个按钮：

```
Hello World!

我们正在使用 Node.js document.write(process.versions.node),
Chromium document.write(process.versions.chrome),
以及 Electron document.write(process.versions.electron).

Capture PNG
Print to PDF

```

然后，在`renderer.js`文件中，用粗体更新文件顶部的这行代码，以添加一个名为`windowToPrint`的新变量。

```
let mainWindow, secondWindow, windowToCapture, windowToPrint
```

现在，用粗体添加以下代码来监听点击事件，并通过进程间通信（IPC）向主进程广播事件：

```
const { ipcRenderer } = require('electron')
document.getElementById('captureButton').addEventListener('click', captureButtonClickHandler)
document.getElementById('printButton').addEventListener('click', printButtonClickHandler)
function captureButtonClickHandler() {
ipcRenderer.send('capture-window')
}
function printButtonClickHandler() {
ipcRenderer.send('print-to-pdf')
}
```

现在，打开`main.js`文件并在文件末尾添加以下代码：

```
ipcMain.on('print-to-pdf', event => {
windowToPrint = BrowserWindow.fromId(event.sender.webContents.id)
windowToPrint.webContents.printToPDF({}, pdfCreated)
})
function pdfCreated(error, data) {
let desktop = app.getPath('desktop')
let filePath = desktop + '/' + windowToPrint.getTitle() + '-printed.pdf'
if(error) {
console.error(error.message)
}
if(data) {
fs.writeFile(filePath, data, error => {
if(error) {
console.error(error.message)
}
})
}
}
```

与本章的`capturePage`部分一样，我们通过 IPC 监听事件，而这次监听的是从渲染进程广播的`print-to-pdf`事件。我们利用事件的`WebContents`对象的`id`属性创建一个`BrowserWindow`对象，然后调用该`BrowserWindow`对象的`WebContents`的`printToPDF`方法。`printToPDF`方法的第一个参数是一个对象，用于设置任何自定义选项，例如页面边距、页面大小以及是否捕获窗口背景。我们传入一个空对象，表示接受此 PDF 文件的默认选项。最后，和之前一样，我们使用 FS 模块将文件写入桌面。保存文件并在控制台中运行`npm start`命令查看结果，结果应类似下图（图 8-14 和图 8-15）。

![A437153_1_En_8_Fig15_HTML.jpg](img/A437153_1_En_8_Fig15_HTML.jpg)

图 8-15 使用`printToPDF`创建的 PDF

![A437153_1_En_8_Fig14_HTML.jpg](img/A437153_1_En_8_Fig14_HTML.jpg)

图 8-14 使用`printToPDF`将文件保存到桌面

## 获取屏幕信息
```


你的 Electron 应用可能需要访问的另一个实用功能是 Electron 的 `screen` 模块。`screen` 模块提供关于连接到用户计算机的屏幕或屏幕组的信息。你还可以使用 `screen` 来监听新显示器的添加或移除事件，或者显示器尺寸变化事件。其中某些功能对于你正在计划构建的应用类型来说可能并不重要，因此本练习将引导你使用 `screen` 的一个实用功能：使用 `screen` 模块来设置窗口的位置。

我们将继续使用本章的代码，但请花一点时间注释或删除代码中的控制台日志，以便我们有一个干净的终端窗口来处理。

作为开发者，我们经常使用连接到计算机的多个显示器。这里使用的计算机就是这种情况，我们将利用这一点。让我们先在 `main.js` 文件的底部添加一个方法。

```javascript
// SCREEN FUNCTIONS AND EVENTS
function getScreenInfo() {
  let screen = electron.screen
  let currentScreens = screen.getAllDisplays()
  console.log('screens', currentScreens)
}
```

此方法通过引用 `electron.screen` 创建了一个名为 `screen` 的变量，这一点很重要。如果我们在文件顶部创建了一个常量来代表 `screens` 模块，则会收到一个错误，提示 `electron.screens` 在应用程序准备就绪之前不可用。这是有道理的：直到应用程序初始化后，它才能访问计算机的屏幕。

接着，我们使用 `getAllDisplays` 方法创建了 `currentScreens` 变量。然后，我们记录 `currentScreens` 变量的内容，以便在终端窗口中查看它们的内容。

现在，我们需要调用此方法。在我们的应用程序的 `ready` 监听器中，更新以下代码（粗体部分）以调用 `getScreenInfo()`：

```javascript
app.on('ready', () => {
  getScreenInfo()
  mainWindow = createWindow('index.html', { width: 800, height: 600, title: 'MAIN', backgroundColor: '#FFF' })
  secondWindow = createWindow('index.html', { width: 400, height: 400, title: 'SECOND', backgroundColor: '#FFF' })
})
```

让我们通过在终端中运行 `npm start` 命令来查看结果（图 8-16）。

![A437153_1_En_8_Fig16_HTML.jpg](img/A437153_1_En_8_Fig16_HTML.jpg)

图 8-16. 屏幕信息显示在终端窗口中

终端窗口中有大量数据。我们将其打印出来，以便一起查看。

```
screens [ { id: 709428740,
bounds: { x: 0, y: 0, width: 1920, height: 1200 },
workArea: { x: 0, y: 23, width: 1920, height: 1173 },
size: { width: 1920, height: 1200 },
workAreaSize: { width: 1920, height: 1173 },
scaleFactor: 1,
rotation: 0,
touchSupport: 'unknown' },
{ id: 69731266,
bounds: { x: 1920, y: 300, width: 1440, height: 900 },
workArea: { x: 1920, y: 300, width: 1440, height: 900 },
size: { width: 1440, height: 900 },
workAreaSize: { width: 1440, height: 900 },
scaleFactor: 2,
rotation: 0,
touchSupport: 'unknown' },
{ id: 709428739,
bounds: { x: -1920, y: 0, width: 1920, height: 1200 },
workArea: { x: -1920, y: 0, width: 1920, height: 1200 },
size: { width: 1920, height: 1200 },
workAreaSize: { width: 1920, height: 1200 },
scaleFactor: 1,
rotation: 0,
touchSupport: 'unknown' } ]
```

首先，请注意 `screen` 变量是一个包含三个对象的数组。这三个对象代表连接到这台计算机的三个显示器（或屏幕）。每个对象都有 `bounds`、`workArea`、`size`、`workAreaSize`、`scaleFactor`、`rotation` 和 `touchSupport` 这些属性。信息量很大。查看每个对象的 `bounds` 属性，注意坐标没有重叠。例如，三个 `x` 属性值分别是 `0`、`1920` 和 `-1920`。这意味着屏幕 1 位于中间的 `0` 位置，屏幕 2 位于屏幕 1 右侧的 `1920` 位置，屏幕 3 位于屏幕 1 左侧的 `-1920` 位置。希望这说得通。但是，就实用目的而言，信息量太大了，让我们更新代码并使用不同的方法来缩小范围。

将 `getScreenInfo` 方法更新为以下代码。我们注释掉了原来对 `getAllDisplays` 的调用，并添加了对 `getPrimaryDisplay` 的调用。

```javascript
// SCREEN FUNCTIONS AND EVENTS
function getScreenInfo() {
  let screen = electron.screen
  let primaryScreen = screen.getPrimaryDisplay()
  console.log('prime', primaryScreen)
}
```

现在，让我们尝试运行 `npm start` 命令，看看会得到什么结果（图 8-17）。

![A437153_1_En_8_Fig17_HTML.jpg](img/A437153_1_En_8_Fig17_HTML.jpg)

图 8-17. 主显示器的信息显示在终端窗口中

好的，`getPrimaryDisplay` 方法返回了一个屏幕。很好。其属性与我们从 `getAllDisplays` 接收到的对象相同，只是这个对象代表用户指定为其主屏幕的屏幕（或者在这个例子中，是 macOS 的 Dock 所在的屏幕）。让我们利用这些信息来定位我们的第二个屏幕。

首先，在我们的 `getScreenInfo` 方法中，让我们注释掉两行代码，并返回 `getPrimaryDisplay` 的 `bounds`，以便稍后可以使用它。对方法进行以下更新：

```javascript
// SCREEN FUNCTIONS AND EVENTS
function getScreenInfo() {
  let screen = electron.screen
  return screen.getPrimaryDisplay().bounds
}
```

现在，我们需要将这些信息投入使用。在 `ready` 监听器中，进行以下粗体部分的更改：

```javascript
app.on('ready', () => {
  let screenBounds = getScreenInfo()
  mainWindow = createWindow('index.html', { width: 800, height: 600, title: 'MAIN', backgroundColor: '#FFF' })
  let newX = screenBounds.width - 400
  let newY = screenBounds.height - 400
  secondWindow = createWindow('index.html', { x: newX, y: newY, width: 400, height: 400, title: 'SECOND', backgroundColor: '#FFF' })
})
```

我们在这里所做的是，通过使用一点数学运算并更新窗口选项，将 `secondWindow` 放置在主屏幕的右下角。首先，我们创建一个名为 `screenBounds` 的变量，并调用 `getScreenInfo` 方法来设置它。然后，我们取 `screenBounds` 的 `width` 属性，由于我们知道第二个窗口的宽度是 400 像素，所以减去窗口的宽度。然后，我们对 `height` 做同样的操作。这样我们就得到了用于定位第二个窗口的新 `x` 和 `y` 坐标。需要注意的是，在 macOS 上，当 Dock 锁定在屏幕上时，窗口在调整大小时不能与 Dock 重叠，因此 `bounds` 永远不会等于主屏幕的 `bounds`。另外，请记住 `BrowserWindow` 章节中的内容：在设置窗口选项时，必须同时使用 `x` 和 `y` 属性；否则这些属性会被忽略。

运行 `npm start` 命令，查看第二个窗口显示的位置（图 8-18）。

![A437153_1_En_8_Fig18_HTML.jpg](img/A437153_1_En_8_Fig18_HTML.jpg)

图 8-18. 第二个窗口显示在底部角落

查找区域设置


```markdown
# Electron 的 Locales 特性

本章将回顾的最后一个实用特性是 Electron 的 `Locales` 特性。`Locales` 用于发现所用计算机的语言设置。国际化（`i18n`）之所以如此命名，是因为单词以 "I" 开头，以 "n" 结尾，中间有 18 个字符；而本地化（`l10n`）之所以重要，是因为如今 Electron 应用可以轻松通过互联网分发给世界各地的用户。能够以用户偏好的语言显示文本和菜单项岂不是很棒？当然，你会喜欢这样做，因为你关爱你的用户，并希望他们享受使用你的应用的体验。

如何实现 `i18n` 特性将取决于你。你在渲染进程中显示的 Web 应用可能拥有可用于实现 `i18n` 的模块，但你仍然需要检测它。当然，你可以在渲染进程中检查 `window.navigator.userLanguage`，但应用的菜单是在主进程中创建的。在主进程中发现应用运行所在系统的 `locale` 是至关重要的。

现在，让我们在 "ready" 监听器中添加以下加粗的行：

```
app.on('ready', () => {
console.log(app.getLocale())
mainWindow = createWindow('index.html', { width: 800, height: 600, title: 'MAIN', backgroundColor: '#FFF' })
let newX = screenBounds.width - 400
let newY = screenBounds.height - 400
secondWindow = createWindow('index.html', { x: newX, y: newY, width: 400, height: 400, title: 'SECOND', backgroundColor: '#FFF' })
})
```

现在，运行 `npm start` 命令并查看你的终端窗口（图 [8-19]）。

![A437153_1_En_8_Fig19_HTML.jpg](img/A437153_1_En_8_Fig19_HTML.jpg)

图 8-19. 终端窗口中显示的 locale

在这台计算机上，终端窗口中的日志条目显示为 `en-US`，这当然意味着该计算机已设置为根据美国人的习惯显示英语以及货币和度量单位等内容。在 Electron 文档中，你会找到一个长长的语言列表，这些语言都可以通过 `getLocale()` 发现。现在你已经知道如何访问 `locale`，绝对没有理由不为你的应用启用国际化。

## 总结

在本章中，我们了解了 `webContents`、`screen` 和 `Locales`。我们学习了如何访问 `webContents` 对象的方法，例如 `BrowserWindow` 对象上的 `getTitle()`。我们为重要的 `webContents` 事件创建了监听器。我们学习了如何使用 `webContents` 对象的 `capturePage()` 和 `printToPDF()` 方法从窗口中创建图像和 PDF 文件。我们学习了如何获取用户计算机上所有显示器的信息，以及如何识别主显示器。最后，我们学习了如何发现用户计算机设置使用的 `locale`。我们希望这些信息对你有所帮助。

# 9. macOS 上的 Dock 图标

Dock 是 macOS 主屏幕底部出现的一行应用程序（图 [9-1]）。Dock 允许你查看常用应用程序的图标、活动中的应用程序，当然还有可爱的垃圾桶。Dock 有一个隐藏选项，这是某些用户可能选择的设置。当 Dock 隐藏时，你可以将鼠标移动到其通常所在的区域来使其出现。当应用程序需要你的注意时，出现在 Dock 中的应用程序图标可以弹跳。它们也可以通知你有用的事件。例如，邮件应用程序图标会显示收件箱中有多少封未读邮件。

![A437153_1_En_9_Fig1_HTML.jpg](img/A437153_1_En_9_Fig1_HTML.jpg)

图 9-1. Dock

这些 Dock 功能中的每一个都是你的应用所期望的功能，GitHub 的工程师们已经将这些功能作为 Electron 的一部分。本章重点介绍仅适用于 macOS 应用的功能。如果你从未打算为 macOS 创建应用，我们理解你选择跳过本章。

## 入门

与每个示例一样，我们使用 Electron 快速入门示例。我们将使用 `git clone` 在一个新文件夹中创建快速入门的新副本，本例中文件夹名为 `electron-dock-example`。

1.  打开终端并导航到你想放置代码的文件夹：

```
    git clone https://github.com/electron/electron-quick-start electron-dock-example
```

2.  将你的活动目录更改为 `electron-quick-start`：

```
    cd electron-dock-example
```

3.  安装依赖项：

```
    npm install
```

4.  重置 Git：

```
    git init
```

现在你已经安装了我们的示例项目，在终端应用中输入 `npm start` 以确保应用加载并正常运行。

让我们花点时间修改这个 `package.json` 文件，通过更新一些节点来使其符合我们的需求。

1.  将 `name` 节点更改为 `"electron-dock-example"`。

2.  将版本号更改为 `"0.0.1"`，因为我们才刚刚开始。

3.  在描述中，让我们使用类似 `"A sample Electron application to demonstrate macOS dock features."` 的内容。

4.  删除 `repository` 节点。如果你决定将结果放入仓库，可以使用正确的路径重新添加此节点。

5.  关键词可以是 `"Electron"`、`"macOS"`、`"dock"`、`"example"`。

6.  `"author"`：这里写上你的名字。

7.  让我们将 `"license"` 节点更改为 `"MIT"`。

现在我们已经创建了 `electron-dock-example` 项目并确保其运行，让我们开始对代码进行一些修改。

## 应用程序的 Dock 图标

此时，你已在 `electron-dock-example` 文件夹中安装了快速入门项目，并测试了它以确保其工作正常。好了，那么让我们从最简单的功能开始：为你的应用设置 Dock 图标。

我们需要做的第一件事是创建一些图标。我们知道要求开发者创建图形是件糟糕的事。但我们真的要求得并不多。本练习我们需要三个图标。Apple 在 `https://developer.apple.com/macos/human-interface-guidelines/icons-and-images/app-icon/` 提供了应用图标指南（图 [9-2]）。

![A437153_1_En_9_Fig2_HTML.jpg](img/A437153_1_En_9_Fig2_HTML.jpg)

图 9-2. Apple 人机界面指南网站

顺便说一句，如果这个 URL 在你阅读时有效，那很好。不幸的是，Apple 喜欢经常更改他们的指南网站。如果链接无效，请在网站上搜索 "app icon"，这应该会带你到类似的页面。

另外提一下：你还没访问过 Apple 的人机界面指南网站？如果你正在为 Apple 的操作系统构建应用，你真的应该花些时间阅读这份文档。你可以避免一些麻烦。

指南规定，应用图标的图形尺寸范围可以从 `16px x 16px` 到 `1024px x 1024px`，并且你应该为发布的应用创建所有这些尺寸的图形。就我们的目的而言，我们需要三个 `1024px x 1024px` 的图形。它们可以是简单的单色图形，只要你能区分它们之间的差异即可。

如果你害怕制作图形，请访问本书在 apress.com 上的页面，获取为本练习创建的图形：`1.png`、`2.png` 和 `3.png`。在项目的根目录下创建一个名为 `assets` 的新文件夹，并将这些文件放在那里。
```


打开您喜欢的代码编辑器，选择`main.js`文件。在`createWindow`方法中，找到调用`BrowserWindow`对象的代码行，并像我们展示的那样，将`icon`属性添加到参数对象中：

```javascript
function createWindow () {
  // 创建浏览器窗口。
  mainWindow = new BrowserWindow({width: 800, height: 600, icon: path.join(__dirname, 'assets/1.png')})
```

现在，运行`npm start`命令。结果如图 9-3 所示。

![A437153_1_En_9_Fig3_HTML.jpg](img/A437153_1_En_9_Fig3_HTML.jpg)

图 9-3.

在创建`BrowserWindow`对象时设置`icon`属性并不会在 macOS 上设置图标。

等等，那不是我们的图标，对吧？不，那绝对不是我们的图标。我们做错了什么？其实没什么。如果您使用的是 Windows 或 Linux 机器，您没有做错任何事。这就是在这些平台上设置窗口图标的方法，但不是 Mac OS X 程序坞中的图标。让我们保留这段代码不变。

现在，让我们修改代码来真正设置 macOS 程序坞中的图标。我们通过 Electron 的`app`模块来访问程序坞。在`createWindow`方法的底部，像下面这样，将`app.dock.setIcon(path.join(__dirname, 'assets/2.png'))`这行代码放置在检查当前系统是否为 macOS 的`if`语句内部。在这行代码中，我们访问了`app`模块的`dock`对象并设置了图标。

```javascript
// 当窗口关闭时触发。
mainWindow.on('closed', function () {
  // 取消引用窗口对象，通常如果您的应用支持多窗口，您会将窗口存储在一个数组中，这时您应该删除对应的元素。
  mainWindow = null
})

if (process.platform === 'darwin') {
  app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
}
```

运行`npm start`命令，然后查看您的程序坞。如果您使用我们提供的图形资源，您应该会看到一个黄色的笑脸从程序坞中回望着您，如图 9-4 所示。

![A437153_1_En_9_Fig4_HTML.jpg](img/A437153_1_En_9_Fig4_HTML.jpg)

图 9-4.

已使用`app.dock.setIcon`设置了应用程序图标

### 让程序坞图标跳动

现在我们的图标已经出现在程序坞中，让我们让它跳动起来。程序坞图标最重要的功能之一就是通过跳动来吸引用户的注意。即使程序坞被隐藏，也能看到跳动的图标。跳动有两种类型：信息型（informational）和严重型（critical）。默认的跳动类型是信息型，这意味着图标会跳动一秒钟。设置为严重型的跳动会使图标持续跳动，直到应用程序变为活动状态或跳动被取消。

让我们让图标跳动起来。将下面这行加粗的代码添加到您的`createWindow`方法中：

```javascript
app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
app.dock.bounce()
```

在终端中运行`npm start`命令，看看会发生什么。

等等，什么都没有发生。您没有做错任何事。我们这一步练习的重点是：如果应用程序处于焦点状态，图标不会跳动。如果应用程序是活动的，程序坞没有理由试图吸引您的注意。因此，要测试跳动，我们需要修改一些代码，并依靠您敏捷的反应速度。

首先，让我们让图标在`setTimeout`方法内部跳动。用以下代码替换我们刚刚添加的那行代码：

```javascript
app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
setTimeout(() => {
  app.dock.bounce()
}, 5000)
```

这段代码的意思是说，在五秒后让图标跳动。

其次，要看到应用程序的图标在程序坞中跳动，我们需要确保应用程序不处于焦点状态。也就是说，我们需要确保我们的应用程序不是前台应用程序。这就是考验您反应速度的地方。当您这次运行`npm start`命令时，一旦应用程序可见，请立即点击您的桌面。这将使 macOS 的访达（Finder）获得焦点。然后您就能看到您的图标跳动了。试试看。

效果怎么样？您看到您的应用程序图标高高跳起一次了吗？很酷吧？

让我们更新代码，这样我们就不必再快速点击了。我们可以为窗口访问的事件之一是`blur`事件。也就是当应用程序失去焦点时触发的事件。我们可以利用这个事件来触发我们的`bounce`调用。

更新您的代码：

```javascript
app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
mainWindow.on('blur', () => {
  setTimeout(() => {
    app.dock.bounce('critical')
  }, 5000)
})
```

这样，`bounce`调用将不会在应用程序启动后立即执行，而是在`blur`事件触发五秒后执行。我们还为`bounce`调用添加了`'critical'`参数。这意味着图标开始跳动后，将不会停止，直到应用程序重新获得焦点。

这个修改使我们的例子更接近于真实的应用程序场景：我们的应用程序变为非活动状态（您仍然需要通过点击桌面来激活访达），而应用程序内部的某个活动需要用户的注意（在这个例子中，是定时器被触发了）。当您在终端中运行`npm start`命令并点击桌面后，五秒钟后图标将会跳动并持续跳动。点击应用程序或程序坞中的图标来激活应用程序，图标停止跳动。再次点击桌面，五秒钟后图标会再次开始跳动。试试看。

之前我们提到过取消程序坞图标的跳动，所以我们应当说明，您通常不需要手动取消程序坞图标的跳动。吸引用户的注意力通常会导致用户激活应用程序，这会自动取消图标的跳动。尽管如此，有一种场景下取消跳动可能是必要的。假设您的应用程序依赖于网络连接，而您的应用程序在后台运行时网络连接断开了。检测到连接状态变化后，应用程序会使用`critical`参数让程序坞图标跳动，以便图标持续跳动直到应用程序回到前台。假设应用程序继续检测连接状态，并且连接恢复了。在这种情况下，当连接重新建立时，会调用`app.dock.cancelBounce`方法来停止跳动。如果您选择使用`cancelBounce`，请注意您需要在创建`dock`图标时捕获其`id`，并将该`id`作为参数传递给`cancelBounce`方法。虽然我们不会在本例中使用取消方法，但我们想告知您如何在必要时取消程序坞图标的跳动。

### 更改程序坞图标

现在让我们再迈出有用的一步。还记得我们放入`assets`文件夹中的第三张图片吗？让我们把它用起来。使用加粗的代码对您的代码进行以下更新：

```javascript
app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
mainWindow.on('blur', () => {
  setTimeout(() => {
    app.dock.setIcon(path.join(__dirname, 'assets/3.png'))
    app.dock.bounce('critical')
  }, 5000)
})
mainWindow.on('focus', () => {
  app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
})
```



这些更改允许我们在图标弹跳时更换图标。还记得我们将图标设置为`3.png`文件的地方吗？更换图标是让用户知道应用程序需要其注意的另一种方式，但它也可用于表明应用程序已进入特定状态。例如，当 Cisco AnyConnect 安全移动客户端（一款虚拟专用网络 VPN 应用程序）连接到网络时，应用程序图标可以从普通图标变为表示已连接到 VPN 的图标（图 9-5）。

![A437153_1_En_9_Fig5_HTML.jpg](img/A437153_1_En_9_Fig5_HTML.jpg)

**图 9-5** 某流行 VPN 应用程序使用的不同 Dock 图标截图

尝试运行此代码：在终端中输入 `npm start`；点击桌面；五秒后您将看到红色的“悲伤脸”图标在 Dock 中弹跳。

## Dock 图标徽章

很好。现在我们知道了如何在 Dock 中设置应用程序图标并让其弹跳。我们还能让它做什么呢？显示徽章怎么样？您以前见过徽章。在 macOS 上，它们以红色圆点形式出现在 Dock 图标上方，通常显示一个数字。Mail 应用程序会显示徽章表示收件箱中有多少未读邮件。Slack 会显示徽章表示您在某个频道中有新消息。

Electron 团队让为应用程序图标添加徽章变得相当简单。`app.dock.setBadge` 方法接受一个字符串参数来设置徽章中的文本。让我们通过更新代码来尝试一下：

```
app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
mainWindow.on('blur', () => {
setTimeout(() => {
app.dock.setBadge('!')
app.dock.setIcon(path.join(__dirname, 'assets/3.png'))
app.dock.bounce('critical')
}, 5000)
})
mainWindow.on('focus', () => {
app.dock.setBadge('')
app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
})
```

这段代码在 `'blur'` 事件监听器中将徽章设置为显示感叹号，并在 `'focus'` 事件监听器中重置它。注意，我们传递了一个空字符串 `app.dock.setBadge('')` 来重置徽章并让红点消失。您可以根据喜好尝试其他文本，但苹果的指南建议保持简洁，使用单个字符或数字。如果您的应用程序需要让用户知道有数百条消息在等待他们，您可能希望将徽章文本设置为 `"99+"`，或者像 Slack 那样将徽章设置为 `"*"`。

让我们更进一步，基于读取当前徽章文本的方式来更改徽章文本。将代码更新为以下内容：

```
app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
mainWindow.on('blur', () => {
setTimeout(() => {
let badgeString = app.dock.getBadge()
if(badgeString === '') {
app.dock.setBadge('1')
} else {
app.dock.setBadge((parseInt(badgeString) + 1).toString())
}
app.dock.setIcon(path.join(__dirname, 'assets/3.png'))
app.dock.bounce('critical')
}, 5000)
})
mainWindow.on('focus', () => {    app.dock.setIcon(path.join(__dirname, 'assets/2.png'))
})
```

在 `"blur"` 事件监听器中，我们使用 `app.dock.getBadge` 方法将 `badgeString` 变量设置为当前徽章的文本。然后，我们在 `if...else` 语句中根据该文本更改徽章。如果 `app.dock.getBadge` 返回空字符串，我们将徽章设置为包含数字 `1` 的字符串。否则，我们执行 `app.dock.setBadge((parseInt(badgeString) + 1).toString())`，通过将当前徽章字符串转换为数字、加 1、再将结果转换为字符串来更新徽章。请记住，`setBadge` 需要一个参数，且该参数必须是字符串。

此更新代码的预期行为是：初始没有徽章显示，每次应用程序收到 `blur` 事件时，徽章计数都会增加 1。在终端中运行 `npm start` 命令，看看这段代码的实际效果！当应用程序不是焦点应用时，您的 Dock 应该有一个看起来像图 9-6 的图标。

![A437153_1_En_9_Fig6_HTML.jpg](img/A437153_1_En_9_Fig6_HTML.jpg)

**图 9-6** 应用程序处于后台且徽章设置为 2 时的 Dock 图标

它是否按预期工作？很好。如果没有，请确保您的 `blur` 和 `focus` 监听器已按照上述代码示例正确设置。您可以通过添加一些 `console.log` 语句来调试代码，以确认监听器是否正常工作。请记住，在主进程中放置的 `console.log` 语句的结果会显示在终端窗口中。

## 总结

Dock 图标不仅仅是向 macOS 用户显示您的应用程序正在运行。它们会弹跳以吸引用户的注意。它们会变化以指示应用程序状态的变化。它们还通过显示徽章向用户提供更多关于应用程序的信息。如果您是为 macOS 构建应用程序，这些功能是必不可少的，因此了解如何正确使用 Dock 图标非常重要。

