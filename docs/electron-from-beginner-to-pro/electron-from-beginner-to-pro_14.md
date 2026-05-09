# 6. 理解 IPC 模块

我们之前简单介绍过，可以使用进程间通信（`IPC`）模块作为在应用中实现上下文菜单的一种解决方案。在本章中，我们将更深入地探讨这个模块。虽然这不是 API 中最引人注目的部分，但它无疑是许多实际应用所依赖的核心功能。

## 开始使用

由于 Electron 应用被划分为两个独立的进程（主进程和渲染进程），我们需要一个系统来实现它们之间的通信。这个系统就是 `IPC` 模块。该模块允许你在进程之间发送和接收同步及异步消息。每个进程都有对应的特定模块：`ipcRenderer` 和 `ipcMain`（图 6-1）。

![A437153_1_En_6_Fig1_HTML.gif](img/A437153_1_En_6_Fig1_HTML.gif)

图 6-1。`IPC`  API 在进程之间提供了通信桥梁。

让我们克隆一份全新的 Electron。

```
git clone https://github.com/electron/electron-quick-start ipc-example
```

接着，将当前工作目录切换至 `electron-quick-start`。

```
cd ipc-example
```

现在，我们需要安装依赖：

```
npm install
```

最后，重置 Git：

```
git init
```

现在，让我们开始探索各种 `IPC` 解决方案。

## 同步 IPC 消息传递

首先，为我们的按钮和响应字段定义一些简单的样式，最终效果见图 6-2。打开 `index.html` 文件，并将以下样式块放入 `<head>` 标签中：

```
p {
font-family: sans-serif;
border: 1px solid #ccc;
border-radius: 4px;
padding: .5rem;
background-color: #ddd;
box-shadow: inset 0 0 2px #aaa;
}
button {
color: rebeccapurple;
font-family: sans-serif;
font-weight: bold;
padding: .5rem;
background-color: #ccc;
box-shadow: 2px 2px 2px #ccc;
}
```

接着，将 `<body>` 标签中的内容替换为以下内容：

![A437153_1_En_6_Fig2_HTML.jpg](img/A437153_1_En_6_Fig2_HTML.jpg)

图 6-2。带有按钮的 Electron 应用

```
Ping Main Process
Awaiting response
```

现在，打开 `renderer.js` 文件，添加点击按钮时触发的代码，以及接收响应的代码。

首先，我们需要导入正确的 `IPC` 模块。由于这段代码将在渲染进程中执行，我们将使用 `IPCRenderer` 模块。

```
const ipc = require('electron').ipcRenderer
```

接下来，获取按钮的引用。

```
const syncMsgBtn = document.getElementById('sendSyncMsgBtn')
```

有了引用，我们就可以为其附加事件监听器：

```
syncMsgBtn.addEventListener('click', function () {
})
```

使用 `IPC` 很像艾萨克·牛顿第三运动定律（每个作用力都有一个大小相等的反作用力）。对于每一次 `IPC` 发送，都必须有一个 `IPC` 接收方法。

这种调用的基本结构是：

```
ipcRenderer.sendSync (channel, [, arg1][, arg2], [,...})
```

`channel` 是一个字符串，用作消息标识符。配套的接收方法会监听这个标识符。你还可以选择性地传递额外的值作为参数。这些值可以是任何 JavaScript 原始类型（字符串、数字、数组、对象）。本着通信的精神，让我们的函数发送亚历山大·格拉汉姆·贝尔的名言：

```
syncMsgBtn.addEventListener('click', function () {
const reply = ipc.sendSync('synchronous-message', 'Mr. Watson, come here.')
})
```

无论何时使用 `IPC` 事件，一旦编写了发送函数，我们就切换到另一个进程编写配套的存根函数。接下来，切换到 `main.js` 文件进行操作。

主进程也需要导入 `IPC` 模块。

```
const ipc = electron.ipcMain
```

现在，我们可以编写接收函数。该函数直截了当，定义了要监听的频道以及要执行的函数。

```
ipc.on('synchronous-message', function (event, arg) {
})
```

> **注意：**在编写 Electron 应用时，我们常常同时打开多个文件。我们不止一次忘记保存所有文件，然后纳闷代码为何不工作。你最好学习一下“全部保存”的快捷键，以确保所有文件都已保存，代码能正确执行。

回调函数有两个参数：`event` 对象和参数。参数包含发送函数传递过来的数据，而 `event` 对象则有一些特殊函数。`event` 对象具有内建的能力来响应发送方。这意味着，无需编写另一套监听器和接收器来传递响应。

对于同步 `IPC` 消息，方法是：

```
event.returnValue
```

该值可以是字符串、数字或对象。在本例中，我们只使用字符串。

```
ipc.on('synchronous-message', function (event, arg) {
event.returnValue = 'I heard you!'
})
```

切换回 `renderer.js` 文件，现在我们可以添加代码来处理返回的值。从主进程发送过来的值将存储在 `reply` 中。

```
syncMsgBtn.addEventListener('click', function () {
const reply = ipc.sendSync('synchronous-message', 'Mr. Watson, come here.')
console.log(reply)
})
```

然后，我们将构建一条简单的消息并显示出来。这里可以使用 ES6 的模板新特性。这通过 `${}` 语法实现，消息可以这样编写：

```
const message = `同步消息回复：${reply}`
```


好的，作为一名高级文档工程师和翻译员，我将严格遵守您提供的注意事项和示例格式，对给定的英文文本进行翻译。

---


如果之前没有使用过`${}`语法，它会极大地提高字符串拼接的可读性。你还会注意到我们使用的是反引号（`` ` ``）而不是单引号（`'`）或双引号（`"`）。这是另一个需要养成的新习惯。使用反引号的好处是，现在可以让字符串跨越多行。不过，在这个例子中，我们并不需要这个特性。

构建好消息字符串后，我们就可以更新段落的`innerHTML`了：

```javascript
document.getElementById('syncReply').innerHTML = message
```

以下是完整的代码：

```javascript
syncMsgBtn.addEventListener('click', function () {
  const reply = ipc.sendSync('synchronous-message', 'Mr. Watson, come here.')
  console.log(reply)
  const message = `Synchronous message reply: ${reply}`
  document.getElementById('syncReply').innerHTML = message
})
```

保存所有文件并运行应用程序。点击按钮，消息就会显示在窗口中（图 6-3）。

![A437153_1_En_6_Fig3_HTML.jpg](img/A437153_1_En_6_Fig3_HTML.jpg)

**图 6-3.** IPC 调用结果显示

这是在 Electron 中使用同步 IPC 的基础。接下来，让我们探索如何以异步方式使用 IPC 消息。

## 异步 IPC 消息

通常，通过发送 IPC 消息触发的某个事件可能需要花费明显的时间来完成方法处理，并将响应返回给渲染器进程。这会导致我们的渲染器进程失去响应，毫无疑问，这对应用程序的用户体验非常糟糕。在这种情况下，我们可以改用异步 IPC 方法。

让我们在 HTML 文件中再添加两个元素，结果如图 6-3 所示：

![A437153_1_En_6_Fig4_HTML.jpg](img/A437153_1_En_6_Fig4_HTML.jpg)

**图 6-4.** 已准备好异步 UI 的 Electron 应用程序

```html
Ping Main Process Async
Awaiting async response
```

切换到我们的`renderer.js`文件，获取新按钮的引用：

```javascript
const asyncMsgBtn = document.getElementById('asyncMsgBtn')
```

然后像之前一样，为按钮点击创建一个事件监听器：

```javascript
asyncMsgBtn.addEventListener('click', function () {
})
```

处理异步 IPC 消息有两个关键区别。第一个区别是，我们不使用`sendSync`方法，而是改用`send`方法。

```javascript
asyncMsgBtn.addEventListener('click', function () {
  ipc.send('asynchronous-message', 'That\'s one small step for man')
})
```

另一个区别是，我们现在需要显式编写回调函数来处理来自主进程的响应。

```javascript
ipc.on('asynchronous-reply', function (event, arg) {
  const message = `Asynchronous message reply: ${arg}`
  document.getElementById('asyncReply').innerHTML = message
})
```

主进程（`main.js`文件）中的 IPC 代码也略有变化。实际的监听器保持不变，但响应方法发生了变化。我们不再调用`Event`对象的`returnValue`方法，而是使用`event.sender.send`来响应。

```javascript
ipc.on('asynchronous-message', function (event, arg) {
  if (arg === 'That\'s one small step for man') {
    event.sender.send('asynchronous-reply', ', one giant leap for mankind.')
  }
})
```

> **注意**: 如果我们为异步响应使用不同的通道名称，就可以同时进行多个 IPC 消息流。

继续保存文件并运行应用程序。你应该能够触发这两种风格的 IPC 消息（图 6-5）。

![A437153_1_En_6_Fig5_HTML.jpg](img/A437153_1_En_6_Fig5_HTML.jpg)

**图 6-5.** 展示 IPC 调用结果的 Electron 应用程序

## 管理事件监听器

就像我们小时候听到的“自己打扫干净”的道理一样，对于在 Electron 应用中创建的任何事件监听器或 IPC 监听器也是如此。IPC 模块对于同步或异步进程的语法相同。如果我们要从主进程的方法中移除单个监听器，语法如下：

```javascript
ipcMain.removeListener(channel, listener)
```

从渲染器进程移除的语法是：

```javascript
ipcRenderer.removeListener(channel, listener)
```

这里的`listener`应该是对由`on`方法执行的函数的引用。

如果需要移除特定通道上的所有监听器，可以使用`removeAllListeners`方法。以下是基本语法：

```javascript
ipcMain.removeAllListeners(channel)
```

以及：

```javascript
ipcRenderer.removeAllListeners(channel)
```

在前面的两个例子中，我们的两个事件监听器的函数都是在监听器内部定义的。例如，如果我们的主进程需要知道用户是否已登录系统，我们可以编写以下事件框架：

```javascript
function userDidLogin() {
  ipcRenderer.on('userLogin', this.handleLoginSuccess);
}
function userDidLogout() {
  ipcRenderer.removeListener('userLogin', this.handleLoginSuccess);
}
function handleLoginSuccess(event, args) {
  console.log('data', args.data);
}
```

这可以用于根据用户的登录状态更改菜单项，或用于其他方法。在这个例子中，一旦状态发生了改变，就没有必要继续监听该事件了。移除它，就是减少了一件应用程序需要处理的事务。

Electron 的 IPC 模块还提供了另一个有用的方法，那就是：

```javascript
ipc.once(channel, listener)
```

此方法对主进程和渲染器进程都可用。该方法会在指定的通道上进行监听。一旦接收到事件，它将执行监听器函数，然后从 IPC 监听器中移除自身。

## 总结

虽然 IPC 模块的方法不多——仅仅只是发送和接收的变体——但它却是 Electron 进程共存的基石。你会使用这个模块，来根据渲染器进程中的用户操作，在主进程中启动一个第三方 Node 库。在下一章中，我们将大量使用它来处理 Electron 的对话框模块。

## 7. 使用对话框模块

Electron 的对话框模块（`dialog`）能让我们显示原生系统级别的对话框，包括文件打开、文件保存以及各种警报。如果你编写过传统的 Web 应用，就会知道这些类型的对话框并非完全可用。在本章中，我们将介绍三种对话框类型以及我们可以控制的众多参数。

对话框模块仅限于主进程使用，这意味着要与之交互，我们需要通过菜单事件调用其方法，通过渲染器进程的进程间通信（IPC，Inter-Process Communication）模块，或者使用远程模块（Remote module，如前一章所述）。

## 入门

让我们克隆一份全新的 Electron 代码库，以便拥有一个整洁的起点来探索对话框模块的交互。

```bash
git clone https://github.com/electron/electron-quick-start dialog-example
```

接下来，将你的活动目录切换到`electron-quick-start`。

```bash
cd dialog-example
```

现在，我们需要安装依赖项：

```bash
npm install
```

最后，重置 Git：

```bash
git init
```

### 文件打开对话框

与在传统 Web 应用中使用文件 API 打开和读取文件不同，在 Electron 中，我们将结合使用对话框模块和 Node 的`fs`模块。显示“文件打开”对话框的基本方法是`dialog.showOpenDialog`。

我们首先打开`index.html`文件，并将`<body>`标签内的内容替换为：

```html
<div id="result">
  <button id="selectFolder">选择一个目录</button>
  <p id="selectedFolder"></p>
</div>
```

这将为我们提供触发“文件打开”对话框的控制权，以及一个用于显示交互结果的容器。为了增加一点样式，还要添加以下 CSS（放在`<head>`标签内）：



```css
button {
color: rebeccapurple;
font-family: sans-serif;
font-weight: bold;
padding: .5rem;
background-color: #ccc;
box-shadow: 2px 2px 2px #ccc;
display: block;
margin: 1em;
}
textarea {
width: 90%;
}
```

接下来，切换到 `renderer.js` 文件。在这里，我们需要为按钮附加一个事件监听器，以便与主进程通信。由于我们将使用 IPC 模块，因此需要先导入它。

```javascript
const ipc = require('electron').ipcRenderer
```

现在，我们需要获取按钮的引用。

```javascript
const selectDirBtn = document.getElementById('select-directory')
```

最后，我们可以为这个按钮定义事件监听器：

```javascript
selectDirBtn.addEventListener('click', function (event) {
  ipc.send('open-directory-dialog')
})
```

我们将使用同步 IPC 调用，因为在对话框显示期间，应用程序基本上是“冻结”状态。

转到 `main.js` 文件，我们需要为我们刚刚创建的 IPC 事件编写对应的监听器。同样，我们需要在代码中导入 IPC 模块。此外，还需要 Dialog 模块。这些应放在代码的开头：

```javascript
const ipc = electron.ipcMain
const dialog = electron.dialog
```

定义好 IPC 模块和 Dialog 模块后，我们可以编写事件监听器。事件监听器很简单：

```javascript
ipc.on('open-directory-dialog', function (event) {})
```

在这个函数内部，我们将调用 Dialog 模块来显示文件打开对话框。该方法有三个可选参数，但其中两个几乎总是会被使用。

第一个参数是对 `BrowserWindow` 对象的引用。在 macOS 上，对话框通常会作为附加的工作表显示在活动窗口中，而不是独立显示。我们将在本章后面讨论这个参数。现在，我们可以先忽略它。

第二个可以传递给方法的参数是一个包含各种对话框设置的对象。我们将在第一个对话框正常运行后探讨这些设置。对于这个初始示例，我们需要设置打开对话框可以拥有的属性。表 7-1 列出了可以设置的属性。

**表 7-1.** Dialog 模块的 `showOpenDialog` 属性

| 属性名 | 对话框操作 |
|:---|:---|
| `openFile` | 允许选择文件。 |
| `openDirectory` | 允许选择目录。 |
| `multiSelections` | 允许多选。 |
| `createDirectory` | 会在对话框中添加一个“新建文件夹”按钮（仅限 macOS）。 |
| `showHiddenFiles` | 会显示通常隐藏的系统文件。 |
| `promptToCreate` | 如果用户输入了文件路径，会提示创建该路径（仅限 Windows）。 |

这些属性可以组合并以数组形式传递，如果只需要一个属性，也可以以字符串形式传递。

在 Windows 和 Linux 上，一个打开对话框不能同时选择文件和目录，因此如果你在这些平台上将属性设置为 `['openFile', 'openDirectory']`，则会显示目录选择器。

对于我们的代码，我们将允许选择一个目录。我们的 options 对象很简单：

```javascript
{
  properties: ['openDirectory']
}
```

最后一个参数是回调函数，假设你想对所选内容进行操作。这个回调将接收一个字符串或一个字符串数组，每个字符串代表所选项目的文件路径。对于这段示例代码，我们将简单地获取结果，并使用 IPC 模块将其发送到渲染进程。以下是完整的代码：

```javascript
ipc.on('open-directory-dialog', function (event) {
  dialog.showOpenDialog({
    properties: ['openDirectory']
  }, function (files) {
    if (files) event.sender.send('selectedItem', files)
  })
})
```

我们要为演示添加的最后一步是在渲染进程中编写 `'selected-directory'` IPC 事件的事件监听器。

```javascript
ipc.on('selectedItem', function (event, path) {
  document.getElementById('selectedItem').innerHTML = `You selected: ${path}`
})
```

这个函数会将路径写入我们的 `textarea`。

保存文件，并使用 `npm start` 运行应用程序。

点击“选择目录”按钮，然后在你的电脑上选择一个目录。路径信息将从主进程发送到渲染进程，并显示在文本区域中，如图 7-1 所示。

![A437153_1_En_7_Fig1_HTML.jpg](img/A437153_1_En_7_Fig1_HTML.jpg)

**图 7-1.** 选择目录样式对话框

### 附加的打开对话框属性

`showOpenDialog` 还有其他几个可以在 options 对象中设置的属性。第一个是 `title` 属性。

在 Windows 上，此字符串将显示在对话框顶部，如图 7-2 所示。

![A437153_1_En_7_Fig2_HTML.jpg](img/A437153_1_En_7_Fig2_HTML.jpg)

**图 7-2.** 显示的 `title` 属性

> **注意：** 在 macOS 上会忽略 `title` 属性。

下一个可以设置的属性允许您定义对话框打开时的初始路径。这对于预先导航用户到正确的目录非常有用。您需要传递一个正确构造的路径。如果我们希望对话框从文档目录开始，调用将如下所示：

```javascript
dialog.showOpenDialog({
  title: 'Select a workspace...',
  properties: [ 'openFile'],
  defaultPath: '/Users//Documents/',
}, function (files) {
  if (files) event.sender.send('selectedItem', files)
})
```

当然，您需要根据平台切换路径。例如，我们在这里根据平台定义用户的文档目录。**这就是为什么您应该优先使用 `dirname` 或 `./`，以及 `path` 模块，而不是硬编码默认路径。**

```javascript
let startPath = ''
if (process.platform === 'darwin') {
  startPath = '/Users//Documents/'
}
```

您还可以通过设置 `buttonLabel` 属性来更改默认按钮上的标签文本。这将覆盖系统对话框的默认“打开”标签。

```javascript
dialog.showOpenDialog({
  title: 'Select a workspace...',
  properties: [ 'openFile'],
  defaultPath: '/Users//Documents/',
  buttonLabel: "Select..."
}, function (files) {
  if (files) event.sender.send('selected-directory', files)
})
```

### 选择文件

接下来，我们不选择目录，而是看看如何从本地文件系统中选择特定文件。在 `index.html` 文件中，让我们在“选择目录”按钮后面添加一个新按钮：

```html
<button id="select-file">Choose an image file</button>
```

在 `renderer.js` 文件中，获取此按钮的引用：

```javascript
const selectFileBtn = document.getElementById('select-file')
```

并添加事件监听器：

```javascript
selectFileBtn.addEventListener('click', function (event) {
  ipc.send('open-file-dialog')
})
```

现在，让我们转到 `main.js` 文件并添加初始代码：

```javascript
ipc.on('open-file-dialog', function (event) {
  let startPath = ''
  if (process.platform === 'darwin') {
    startPath = '/Users//Documents/'
  }
  dialog.showOpenDialog({
    title: 'Select a workspace...',
    properties: ['openFile'],
    defaultPath: startPath,
    buttonLabel: "Select...",
  }, function (files) {
    if (files) event.sender.send('selectedItem', files)
  })
})
```

这看起来应该与之前的目录代码几乎相同。唯一的区别是 `properties` 数组现在设置为 `openFile`，而不是 `openDirectory`。

您可能希望包含的最后一个属性是设置文件过滤器。这允许您控制用户在对话框中可以选择的文件。这是一个对象数组，用于定义显示标签和允许的文件扩展名。在定义扩展名时，您只需要包含扩展名，而不需要点号或通配符元素（例如，使用 `'jpg'` 而不是 `'.jpg'` 或 `'*.jpg'`）。所以，我们的代码现在看起来像这样：


```javascript
ipc.on('open-file-dialog', function (event) {
let startPath = '';
if (process.platform === 'darwin') {
startPath = '/Users/chrisgriffith/Documents/'
}
dialog.showOpenDialog({
title: 'Select a file...',
properties: ['openFile'],
defaultPath: startPath,
buttonLabel: "Select...",
filters: [
{ name: 'Images', extensions: ['jpg', 'png', 'gif'] }
]
}, function (files) {
if (files) event.sender.send('selectedItem', files)
})
})
```

On Windows, this info will be displayed as a dropdown menu, allowing you to switch filters (Figure 7-3).  
在 Windows 上，这些信息会显示为一个下拉菜单，供你切换筛选器（图 7-3）。

![A437153_1_En_7_Fig3_HTML.jpg](img/A437153_1_En_7_Fig3_HTML.jpg)  

Figure 7-3. The "Save as type" option displayed  
图 7-3. 显示的“保存类型”选项

On macOS, this control is not shown, but the filters still apply to the dialog. Note that in this example, we changed the `'openDirectory'` property to `'openFile'`.  
在 macOS 上，不会显示此控件，但筛选器仍会作用于对话框。请注意，在此示例中，我们将`'openDirectory'`属性更改为`'openFile'`。

## `BrowserWindow`参数

We skipped the initial parameter supported by `showOpenDialog` because it is optional. On macOS, it is common to attach the "Open" dialog to the actual application window rather than opening it in a separate window, as shown in Figure 7-4.  
我们跳过了`showOpenDialog`支持的初始参数，因为它是可选的。在 macOS 上，通常会将“打开”对话框附加到实际的应用程序窗口，而不是在单独的窗口中打开，如图 7-4 所示。

![A437153_1_En_7_Fig4_HTML.jpg](img/A437153_1_En_7_Fig4_HTML.jpg)  

Figure 7-4. The "Open File" dialog attached to the application window on macOS  
图 7-4. macOS 上附加到应用程序窗口的“打开文件”对话框

If you choose not to attach the dialog to the application window, note that the file dialog won't auto-center, so you'll need to position it programmatically. To attach the dialog to the application window, simply pass a reference to the application window to the dialog's `show` method. The following is the basic code required to display a file selection dialog. After the user selects a file, the code sends an IPC event containing the selected file information to the renderer process.  
如果你选择不将对话框附加到应用程序窗口，请注意文件对话框不会自动居中，因此需要通过编程方式定位它。要将对话框附加到应用程序窗口，只需将应用程序窗口的引用传递给对话框的`show`方法。以下是显示选择文件对话框所需的基本代码。用户选择文件后，代码会向渲染进程发送一个包含所选文件信息的 IPC 事件。

```javascript
dialog.showOpenDialog(mainWindow, {
title: 'Select a file...',
properties: ['openFile'],
defaultPath: '/Users//Documents/',
buttonLabel: "Select...",
filters: [
{ name: 'Images', extensions: ['jpg', 'png', 'gif'] },
{ name: 'Text', extensions: ['txt'] }
]
}, function (files) {
if (files) event.sender.send('selected-directory', files)
})
```

Keep in mind that if your application is to support multiple windows, you need to ensure that you are referencing the correct window instance to attach the dialog to.  
请记住，如果你的应用程序要支持多个窗口，则需确保引用了正确的窗口实例来附加对话框。

## 快速了解 Node 的 `FS` 模块

Reading and writing files is handled using one of the core Node modules, `FS` (File System). This module provides both synchronous and asynchronous versions for each of its methods. Generally, using the asynchronous option is better than the synchronous one. This approach does not block user interaction because the code's execution thread is not blocked. The basic functionalities we can use are as follows:  
文件的读取和写入是使用 Node 的核心模块之一`FS`（文件系统）来处理的。该模块为其每个方法提供同步和异步版本。通常，使用异步选项比同步选项更好。这样做不会阻塞用户交互，因为代码的执行线程不会被阻塞。我们可以使用的基本功能如下：

- 打开或创建文件
- 获取文件状态和信息
- 向文件写入内容
- 读取文件内容
- 关闭文件
- 删除文件

To use the `fs` module, import it using the standard method:  
要使用`fs`模块，请使用标准方法导入它：

```javascript
const fs = require('fs')
```

### 打开文件

For most operations, you won't need to manually open and close the file you are working with. The standard read and write commands will handle this automatically for you. However, if you are dealing with streaming content or need to access a specific block in the file, you will need to use this method to handle the file correctly. Each parameter of the `fs` module is described in Table 7-2.  
对于大多数操作，你无需手动打开和关闭正在处理的文件。标准的读取和写入命令会自动为你完成此操作。但是，如果你正在处理流式内容或需要访问文件中的特定块，则需要使用此方法才能正确操作该文件。`fs`模块的每个参数均在表 7-2 中描述。

**表 7-2. `FS`模块的`open`方法的参数**

| 参数 | 描述 |
| --- | --- |
| `path` | 此字符串是完整的文件路径和文件名。 |
| `flags` | 控制与文件的交互（参见表 7-3）。 |
| `mode` | 定义权限的可选参数。 |
| `callback` | 此函数接收两个参数：错误代码和文件描述符。 |

```javascript
fs.open(path, flags[, mode], callback)
```

The `FS` module's `flags` parameter supports several different access settings for files, which are listed in Table 7-3.  
`FS`模块的`flags`参数支持对文件的几种不同访问设置，这些设置列在表 7-3 中。

**表 7-3. `FS`模块的访问标志值**

| 标志 | 描述 |
| --- | --- |
| `r` | 以读取模式打开文件。 |
| `r+` | 以读取和写入模式打开文件。 |
| `rs` | 以读取模式打开文件，同步模式。 |
| `rs+` | 以读取和写入模式打开文件，同步模式。 |
| `w` | 以写入模式打开文件。如果文件不存在，则会创建它。如果文件存在，它将被覆盖。 |
| `wx` | 以写入模式打开文件。如果文件存在，该函数将失败。 |
| `w+` | 以读取和写入模式打开文件。如果文件不存在，则会创建它。如果文件存在，它将被覆盖。 |
| `a` | 以追加模式打开文件。如果文件不存在，则创建该文件。 |
| `a+` | 以读取和追加模式打开文件。如果文件不存在，则创建该文件。 |
| `ax` | 以追加模式打开文件。如果文件存在，该函数将失败。 |
| `ax+` | 以读取和追加模式打开文件。如果文件存在，该函数将失败。 |

### 获取文件信息

If you need to get information about a file, use the `fs.stats` method. This is very useful for determining whether a file is a real file or a directory. The following is a snippet that takes a file path and then outputs the file information to the console:  
如果你需要获取有关文件的信息，请使用`fs.stats`方法。这在判断文件是真实文件还是目录时非常有用。以下是一个代码片段，它接收文件路径，然后将文件信息输出到控制台：

```javascript
fs.stat(filePath, function (err, stats) {
if (err) {
return console.error(err)
}
console.log(stats)
console.log("Got file info successfully!")
// Check file type
console.log("isFile ? " + stats.isFile())
console.log("isDirectory ? " + stats.isDirectory())
})
```

The output is as follows:  
输出结果如下：

```
fs.Stats
atime: Mon Mar 13 2017 15:13:31 GMT-0700 (PDT)
birthtime: Mon Mar 13 2017 15:09:16 GMT-0700 (PDT)
blksize: 4096
blocks: 8
ctime: Mon Mar 13 2017 15:13:12 GMT-0700 (PDT)
dev: 16777220
gid: 1859252656
ino: 30007351
mode: 33188
mtime: Mon Mar 13 2017 15:13:12 GMT-0700 (PDT)
nlink: 1
rdev: 0
size: 603
uid: 224974590
Got file info successfully!
isFile ? true
isDirectory ? false
```

### 写入文件

To write a file to the user's file system, simply use the `fs.writeFile` method. The parameters for this module are shown in Table 7-4.  
要将文件写入用户的文件系统，只需使用`fs.writeFile`方法。此模块的参数如表 7-4 所示。

**表 7-4. `FS`模块的参数**

| 参数 | 描述 |
| --- | --- |
| `path` | 此字符串是完整的文件路径和文件名。 |
| `flags` | 控制与文件的交互（参见表 7-3）。 |
| `mode` | 可选参数，包含有关编码、模式和标志的详细信息。默认情况下，编码值为`utf8`，模式为八进制值`0666`，标志为`'w'`。 |
| `callback` | 此函数接收两个参数：错误代码和文件描述符。 |

```javascript
fs.writeFile(file, data[, options], callback)
```

```javascript
fs.writeFile(fileName, content, function (err) {
if(err){
console.log("An error occurred creating the file "+ err.message)
} else {
console.log ("The file has been successfully saved")
}
})
```

### 读取文件

To read a file from the user's computer, you can do so in two ways: reading the entire file or reading it partially. The more common method is to read the entire file. The following is a code snippet for doing this:  
要从用户计算机读取文件，可以通过两种方式完成：读取完整文件或部分读取文件。更常用的方法是读取完整文件。以下是执行此操作的代码片段：

```javascript
fs.readFile(filepath, 'utf-8', function (err, data) {
if(err){
alert("An error occurred reading the file :" + err.message)
return
}
//Display the file contents
console.log("The file content is : " + data)
})
```

If you want to read the file in synchronous mode, use `fs.readFileSync()` instead. If you need to perform a partial file read, please refer to the documentation for the `fs` module, available at `<nodejs.org/api/fs.html>`.  
如果你想以同步模式读取文件，请改用`fs.readFileSync()`。如果你需要执行部分读取文件的操作，请参考`fs`模块的文档，可访问`<nodejs.org/api/fs.html>`获取。

