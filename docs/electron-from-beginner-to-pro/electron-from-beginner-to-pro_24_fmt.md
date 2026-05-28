# 12. 高级`BrowserWindow`

在之前的章节中，我们讨论了如何使用`BrowserWindow`对象创建窗口。但我们常常发现，仅仅创建窗口是不够的。一个有效的应用程序可能需要创建多个窗口，并在窗口之间建立通信。我们认为，教您这些概念基础的一个好方法是实现一个简单的启动屏幕（splash screen）示例。

在本章中，我们将强化使用`BrowserWindow`对象创建窗口的方法，创建一个无边框且不可调整大小的窗口，检索并显示应用程序的版本，使用进程间通信（IPC）集成这些窗口之间的通信，并为一个启动缓慢的应用程序设置模拟场景。

## 加载应用程序

用户通常通过单击或双击其计算机系统界面中的图标来启动 Electron 应用程序，就像其他桌面应用程序一样。每个人对这种交互都有经验：您找到应用程序图标，点击它，然后您的应用程序就会出现在屏幕上。但是，在用户点击和应用程序出现之间发生了什么？很可能发生了很多事情：应用程序代码被初始化；用户授权被检查；用户首选项被加载；并且通过在线服务或本地数据库获取数据，然后处理这些数据以便显示。所有这些任务中的任何一个或全部都可能需要很多秒。

记住`BrowserWindow`对象如何使用默认参数显示是很重要的。当 Chromium 准备好时，空白窗口框架将出现，然后一旦应用程序准备好，Chromium 将渲染应用程序 UI。由于我们的起始代码并没有对 CPU 造成太大的负担，我们甚至注意不到这一点。如果您正在构建的应用程序非常简单，这可能不是问题。如果不是，您的用户在等待应用程序渲染时，可能会体验到一个看似应用程序已损坏的现象。如果我们在过去 10 年的移动开发中学到了什么，那就是用户不喜欢等待应用程序启动，即使在他们的桌面计算机上也是如此。这就是启动窗口发挥作用的地方。

### 启动窗口

每个应用程序都可以使用启动窗口。对于桌面应用程序，启动窗口类似于移动应用程序的启动窗口，它为用户提供应用程序正在加载的即时反馈，并覆盖任何系统信息收集、用户首选项和任何数据的预加载。一些应用程序将启动窗口作为起点：点击此处加载最近的文件。其他应用程序仅将启动窗口作为品牌宣传的手段。无论哪种方式，了解如何开始创建启动窗口都是很好的。

## 安装快速启动项目

与每个示例一样，我们使用 Electron 快速启动示例。我们将使用`git clone`在名为`splash-window-example`的新文件夹中创建快速启动项目的新副本。首先，打开终端并导航到您想要放置代码的文件夹。

1.  克隆并初始化示例项目

首先，使用`git clone`命令克隆 Electron 的快速启动项目：

```
git clone https://github.com/electron/electron-quick-start splash-window-example
```

然后将当前工作目录切换到`splash-window-example`：

```
cd splash-window-example
```

接着安装项目依赖：

```
npm install
```

最后重置 Git 仓库：

```
git init
```

现在你已经安装了示例项目，在终端中输入`npm start`来确认应用程序能够正常加载和运行。

2.  设置启动窗口

创建完`splash-window-example`项目并安装依赖后，我们需要修改一些代码来让项目具备我们的特色。

在代码编辑器中，找到项目根目录下的`package.json`文件并打开它，进行以下加粗的修改：

```
{
  "name": "splash-window-example",
  "version": "1.0.1",
  "description": "一个使用启动窗口的示例应用",
  "main": "main.js",
  "scripts": {
    "start": "electron ."
  },
  "repository": "",
  "keywords": [
    "Electron",
    "splash",
    "window",
    "example"
  ],
  "author": "在此输入你的名字",
  "license": "CC0-1.0",
  "devDependencies": {
    "electron": "∼1.6.2"
  }
}
```

**最佳实践**：当使用 starter 项目构建应用时，务必记住`package.json`中可能包含原作者的信息。因为你不会向 starter 项目提交代码，所以更新这些信息可以避免潜在问题。同时要记得保持`package.json`中的`version`和`description`等信息是最新的。

对`package.json`的修改并非必须，但我们习惯先做这件事，因为如果现在不做，以后也总会想起来要补上。我们首先将`name`字段改为`splash-window-example`，接着将`version`更新为`1.0.1`（你可以使用任何数字）。然后更新`keywords`数组，加入`Electron`、`splash`、`window`和`example`这些关键词。最后修改`author`字段——代码片段中显示为"在此输入你的名字"，你可以填入自己的名字。

3.  创建启动窗口文件

下一步是创建文件并编写代码来实现我们的启动窗口。由于快速启动代码已经使用`index.html`作为应用程序用户界面的起点，我们将继续使用它，但需要修改`main.js`文件来优先打开启动窗口。在此之前，让我们先创建一些新代码。

在项目根目录下使用代码编辑器创建一个名为`splash.html`的文件，并在其中放入以下代码：

```
<!DOCTYPE html>
<html>
<head>
    <meta charset="UTF-8">
    <title>启动窗口</title>
</head>
<body>
    <h1>欢迎使用我们的应用</h1>
</body>
</html>
```

没错，这只是一个非常基础的 HTML 页面，但总得有个起点，对吧？现在打开项目根目录下的`main.js`文件。这个文件的起始部分是需要修改的，以便打开我们新创建的启动窗口文件。在文件顶部附近找到写着`let mainWindow`的那一行，并在其下方添加以下加粗显示的代码：

```
let mainWindow
let splashWindow
function createSplashWindow() {
    splashWindow = new BrowserWindow({
        width: 320,
        height: 240,
        frame: false,
        resizable: false,
        backgroundColor: '#FFF',
        alwaysOnTop: true,
        show: false
    })
    splashWindow.loadURL(url.format({
        pathname: path.join(__dirname, 'splash.html'),
        protocol: 'file',
        slashes: true
    }))
    splashWindow.on('closed', () => {
        splashWindow = null
    })
    splashWindow.once('ready-to-show', () => {
        splashWindow.show()
    })
}
```

第一行代码创建了`splashWindow`变量，我们可以在`main.js`文件中的任何位置引用它。`createSplashWindow`方法紧接着出现。在方法的第一部分，我们使用`width`、`height`、`frame`、`resizable`、`backgroundColor`、`alwaysOnTop`和`show`这些属性创建了一个`BrowserWindow`对象。让我们逐一分析这些属性，理解为什么要这样设置。

*   **`width`和`height`**：我们将它们设置为任意的数值——典型的 320x240 像素。这些数字可能会根据启动窗口内容的实际设计而变化。目前我们的启动窗口基本上是空白的，所以先用这个尺寸。

*   **`frame`**：这个属性控制窗口是否带有边框。为了视觉效果，我们将其设置为`false`，这样启动窗口就没有边框。

*   **`resizable`**：控制用户是否可以调整启动窗口的大小。结合无边框的设置，这给用户一个视觉提示：此窗口不期望任何交互。

*   **`alwaysOnTop`和`show`**：我们希望启动窗口出现在所有其他窗口之上，所以需要将`alwaysOnTop`设为`true`。如果不用这个设置或设置为`false`，后面创建的窗口就会覆盖在启动窗口之上。将`show`属性设置为`false`，可以让我们在启动窗口准备好之后再显示它。稍后，我们会在方法中使用`'ready-to-show'`事件来显示启动窗口。

在`createSplashWindow`方法的下一部分，我们使用`BrowserWindow`的`loadURL`方法将`splash.html`文件加载到`BrowserWindow`对象中。这个方法使用了之前在代码中加载的`path`模块（上面的代码片段中没有体现）。

`createSplashWindow`方法最后的两段代码是事件监听器。我们监听来自`splashWindow`的`closed`事件，以便通过将`splashWindow`设置为`null`来从内存中移除它。由于我们创建启动窗口时将`show`属性设为了`false`，所以正是在这里让启动窗口变为可见。

现在你已经创建了`createSplashWindow`方法，接下来需要调用它。在代码中找到设置`'ready'`事件监听器的那一行，将`createWindow`修改为以下内容：

```javascript
app.on('ready', createSplashWindow)
```

打开终端，导航到项目文件夹，运行`npm start`命令，看看目前的视觉效果（图 12-1）。

![A437153_1_En_12_Fig1_HTML.jpg](img/A437153_1_En_12_Fig1_HTML.jpg)

**图 12-1.** 初始的启动窗口

好吧，看起来并不令人兴奋——就像程序员的幽灵在暴风雪中烤棉花糖。这就是为什么项目里需要设计师。让我们给启动窗口的显示增加一点魔力。

### 4. 在启动窗口中显示版本号

启动窗口中常见的一个元素是显示应用程序的版本号。虽然我们可以直接在 HTML 文件中放入一些文本来显示版本号，但这意味着我们需要记住去更新它，以保持与实际版本号一致。在我们的项目中，版本号记录在`package.json`文件中。把版本号放在一个地方是一个好主意，所以让我们用 Electron 来获取版本号并显示在启动窗口中。

首先需要获取版本号。打开项目根目录下的`main.js`文件。在文件顶部，几个模块被创建的地方，添加以下加粗显示的代码：

```javascript
const electron = require('electron')
// 控制应用生命周期的模块
const app = electron.app
// 进程间通信（IPC）
const ipcMain = electron.ipcMain
// 创建原生浏览器窗口的模块
const BrowserWindow = electron.BrowserWindow
```

我们添加了一条注释来提醒这段代码向`main.js`文件中添加了 IPC 模块。现在，滚动到文件底部，找到以下代码片段中包含注释的地方，并添加相应内容：

```javascript
// 在此文件中，您可以包含应用主进程的其他特定代码。
// 也可以将它们放在独立的文件中，并通过 require 引入。
// 启动窗口：版本请求
ipcMain.on('get-version', event => {
  console.log('应用版本：', app.getVersion())
  event.sender.send('set-version', app.getVersion())
})
```

在之前介绍 IPC 的章节中，我们已经讲解过其工作原理，但这里我们回顾一下这段代码以加深印象。在 `main.js` 文件中，我们添加了 `ipcMain` 模块，该模块用于让主进程与渲染进程之间收发消息。在第二段代码中，我们为 `'get-version'` 事件添加了一个监听器。当收到该事件时，我们通过 `app` 对象的 `getVersion` 方法获取版本号，并将版本号发送回发送方。这个版本号就是 `package.json` 文件中显示的字符串。请记住，本章前面部分我们已经修改过这个版本号。在监听器中，我们还添加了 `console.log` 命令，用于在终端窗口中显示版本号。

现在，我们已经配置好代码，可以获取版本号并在终端窗口中显示，接下来需要让启动窗口触发该事件。打开 `splash.html` 文件，在 body 结束标签（`</body>`）下方添加以下代码：

```javascript
const { ipcRenderer } = require('electron')
ipcRenderer.send('get-version')
```

在 script 标签中，我们引入了 `ipcRenderer` 模块，并向主进程发送了 `'get-version'` 事件。

现在我们已经设置好获取版本号的代码，来看看实际效果（图 [12-2]（#A437153_1_En_12_Chapter.html#Fig2））。

![A437153_1_En_12_Fig2_HTML.jpg](img/A437153_1_En_12_Fig2_HTML.jpg)

**图 12-2.** 应用程序版本号显示在终端窗口中

注意，终端窗口中显示了 `"1.0.1"`。太棒了！如果你想进一步尝试，可以退出应用程序，打开 `package.json` 文件，修改版本号后重新测试。

现在，让我们让版本号显示在启动窗口中。打开 `splash.html`，在 body 标签中添加一个段落标签，内容如下，并更新 script 标签中的代码，监听 `'set-version'` 事件。

```html
<span id="versionSpan"></span>

<script>
const { ipcRenderer } = require('electron')
ipcRenderer.on('set-version', (event, arg) => {
  const versionSpan = document.getElementById('versionSpan')
  versionSpan.innerHTML = arg
})
ipcRenderer.send('get-version')
</script>
```

如你所见，这就是我们在启动窗口中使用 IPC 的方式。在 script 标签中，我们创建了常量 `ipcRenderer`，这是在渲染进程中使用 IPC 所需的模块。我们首先使用 `ipcRenderer` 监听 `'set-version'` 事件，然后发送 `'get-version'` 事件。需要注意的是，这些事件名称字符串必须与主进程和渲染进程代码中的名称完全一致。例如，如果你从渲染进程发送了 `'get-version'` 事件，而主进程期望的事件是 `'my-get-version'`，那么通信将会失败。

在 `'set-version'` 事件的监听器中，我们捕获返回的版本号参数，并将其设置到 id 为 `'versionSpan'` 的 span 元素中。操作相当简单，让我们来看看结果（图 [12-3]（#A437153_1_En_12_Chapter.html#Fig3））。

![A437153_1_En_12_Fig3_HTML.jpg](img/A437153_1_En_12_Fig3_HTML.jpg)

**图 12-3.** 版本号显示在启动窗口中

不错！正如我们之前所说，设计师可能会嫌弃你的新启动窗口，但我们得到了想要的信息：一个能够显示应用程序版本号的启动窗口。不过，我们还没有完成。现在需要显示主应用程序窗口，对吧？

## 加载主窗口

现在，当应用程序启动时，我们的简单启动窗口已经能够显示，接下来需要显示主窗口。打开 `main.js` 文件，添加以下加粗显示的代码。

```javascript
splashWindow.once('ready-to-show', () => {
  splashWindow.show()
  createWindow()
})
```

这里我们所做的，就是在 `splashWindow` 的 `'ready-to-show'` 事件监听器中调用 `createWindow` 方法。让我们看看现在运行 `npm start` 命令会发生什么（图 [12-4]（#A437153_1_En_12_Chapter.html#Fig4））。

![A437153_1_En_12_Fig4_HTML.jpg](img/A437153_1_En_12_Fig4_HTML.jpg)

**图 12-4.** 启动窗口显示在主窗口之上

这很好。我们完成了。收拾东西回家吧。

好吧，可能效果并不那么理想。首先，启动窗口一直停留在主窗口上方，既无法移动又遮挡视线。其次，两个窗口似乎同时立即加载并显示。这主要是因为这两个窗口非常简单，不需要大量 CPU 资源就能渲染到屏幕上。我们需要更新代码，让启动窗口和主窗口按照我们的期望工作。

## 设置主窗口

为了让启动窗口示例按照我们的预期工作，我们需要让简单的主窗口模拟应用程序加载需要几秒钟的时间，这样我们才能看到启动窗口的实际效果。那么，开始吧。

首先，更新 `renderer.js` 文件，模拟应用程序加载某些内容。可以将其想象为从本地或在线数据库加载数据所需的时间。为了演示，我们将为主窗口添加一个定时器。

打开 `renderer.js` 文件，添加以下代码。

```markdown
# 该文件由 index.html 文件引用，并将在该窗口的渲染进程中执行。
# 在此进程中，所有 Node.js API 均可用。
const { ipcRenderer } = require('electron')
setTimeout(() => {
  ipcRenderer.send('app-init')
}, 5000)
```

提醒一下，`renderer.js` 文件是与 `index.html` 关联的 JavaScript 文件。它控制着 Electron 的渲染进程。我们刚刚添加的代码非常简单。与 `splash.html` 文件中的操作类似，我们添加了 `ipcRenderer` 常量，以便通过 Electron 的 IPC 功能发送消息。在 `ipcRenderer` 声明下方，我们使用了一个简单的 JavaScript 超时函数 `setTimeout`，该函数会在等待五秒后向主进程发送一个 `'app-init'` 事件。

现在打开 `main.js` 文件，以便监听 `'app-init'` 事件。在文件末尾添加以下代码。

```javascript
// 主窗口：加载完成
ipcMain.on('app-init', event => {
  if (splashWindow) {
    setTimeout(() => {
      splashWindow.close()
    }, 2000)
  }
  mainWindow.show()
})
```

之前我们已经在文件中添加了 `ipcMain` 常量，因此可以在此处再次使用它。这段代码是我们在 `renderer.js` 文件中设置的 `'app-init'` 事件的监听器。首先，我们检查 `splashWindow` 是否存在，如果存在，则再设置一个两秒的超时，然后使用 `close` 方法关闭 `splashWindow`。最后，我们调用 `show` 方法显示 `mainWindow`。

为了让示例正常工作，还需要修改一处。在文件顶部的 `createWindow` 方法中，需要进行以下修改，以便主窗口不会自动显示。

```javascript
function createWindow () {
  // 创建浏览器窗口。
  mainWindow = new BrowserWindow({width: 800, height: 600, show: false})
```

在测试新代码之前，让我们回顾一下它的工作流程。首先，主进程创建并显示启动窗口。当启动窗口显示时，主窗口（渲染进程）被加载，这会触发一个五秒的定时器，然后发送 `'app-init'` 事件。当主进程捕获到该事件后，显示主窗口，并创建一个两秒的定时器来关闭启动窗口。

此时，截取窗口截图已经毫无意义，因为运行这段代码时，你将看到的是窗口动画。所以，运行 `npm start` 命令，看看你的启动窗口是如何实际工作的吧。

## 总结

在本章中，我们创建了一个示例应用程序，该程序使用启动窗口给用户留下我们的应用程序已开始启动的印象，以掩盖任何可能减慢主应用程序窗口渲染的启动活动。为了创建启动窗口，我们使用了 `BrowserWindow` 的 `frameless`、`resizable` 和 `alwaysOnTop` 参数，使启动窗口的外观与主应用程序窗口不同。我们使用 IPC 获取版本号并将其显示在启动窗口中，同时让主窗口在准备就绪时通知主进程。最后，我们使用计时器将启动窗口在屏幕上短暂停留，然后使其消失。

## 13. 调试 Electron 应用程序

希望到目前为止，在阅读本书的过程中，您需要进行的调试仅限于修正简单的拼写错误。但随着您开始开发自己的 Electron 应用程序，您将有需要以更复杂的方式调试代码的时候。在本章中，我们将介绍一些可用的工具和技术。

### Chromium 的开发者工具

您应该已经熟悉了用于调试渲染进程的主要工具——Chromium 内置的开发者工具（DevTools）。默认情况下，`electron-quick-start` 代码库已启用这些工具。要显示开发者工具，只需调用：

```javascript
mainWindow.webContents.openDevTools()
```

该命令将在应用程序窗口内打开开发者工具的副本，如图 13-1 所示。这些工具与您在 Google Chrome 中进行调试时可能使用的工具相同。

![A437153_1_En_13_Fig1_HTML.jpg](img/A437153_1_En_13_Fig1_HTML.jpg)

*图 13-1. Chrome 开发者工具*

我们可以检查单个 HTML 元素并探索其 CSS 样式。熟悉的 JavaScript 控制台也可用，允许我们检查 JavaScript 代码的输出。

您还应该了解其他两个相关的 Electron 命令。如果您想关闭开发者工具的实例，可以简单地调用：

```javascript
mainWindow.webContents.closeDevTools()
```

但是，在开发过程中，与其手动管理开发者工具的隐藏和显示，通常会在菜单中添加一组专门用于调试的额外菜单项。这是我们在开发 Electron 项目时使用的一种技巧。这并不复杂，只是一个名为 `Debug` 的顶级菜单和一个允许我们切换开发者工具显示的单个菜单项。实际命令很简单：

```javascript
mainWindow.webContents.toggleDevTools()
```

以下是我们 `Debug` 菜单的代码片段，您可以将其插入到菜单定义中：

```json
{
  "label": "Debug",
  "submenu": [
    {
      "label": "Toggle Developer Tools",
      "accelerator": "(function () {\n        if (process.platform === 'darwin') {\n          return 'Alt+Command+I';\n        } else {\n          return 'Ctrl+Shift+I';\n        }\n      })()",
      "click": "function (item, focusedWindow) {\n        if (focusedWindow) {\n          focusedWindow.toggleDevTools();\n        }\n      }"
    }
  ]
}
```

我们通过 `focusedWindow` 参数将对活动 `BrowserWindow` 的引用传递给 `click` 函数。如果您的 Electron 应用程序有多个窗口，此参数将允许我们在正确的窗口上切换开发者工具。

有关使用 Chrome 开发者工具的更多信息，请参阅 [`https://developer.chrome.com/devtools`](https://developer.chrome.com/devtools) 上的详细教程。

#### 调试主进程

虽然 Chrome 的开发者工具允许我们调试渲染进程，但调试主进程需要进行一些额外的更改。由于主进程是 Node 进程，它在没有直接暴露的情况下执行。要调试在此进程中运行的任何代码，我们必须依赖支持 V8 调试协议的外部调试器。支持此功能的两个常见工具是 VS Code 和 `node-inspector`。

#### 在 VS Code 中调试主进程

调试 Electron 主进程的最简单方法之一是使用 VS Code 内置的调试工具。VS Code 对 Node.js 有内置的调试支持，可以调试 JavaScript、TypeScript 以及任何其他被转译（transpile）为 JavaScript 的语言。

> **注意**
>
> 对于不熟悉“转译”一词的读者，这是将一种语言重新创建为另一种语言的过程。例如，用 CoffeeScript 编写代码并生成标准 JavaScript。

要使用此功能，我们需要为项目添加一个调试配置。首先，如果项目顶层目录中还没有 `.vscode` 目录，我们需要创建一个。在此目录中，创建一个 `launch.json` 文件。此文件将包含 VS Code 用于连接到 Electron 应用程序实例的调试配置。

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Debug Electron Main Process",
      "type": "node",
      "request": "launch",
      "cwd": "${workspaceRoot}",
      "runtimeExecutable": "${workspaceRoot}/node_modules/.bin/electron",
      "program": "${workspaceRoot}/main.js"
    }
  ]
}
```

对于 Windows，请在 `runtimeExecutable` 中使用 `"${workspaceRoot}/node_modules/.bin/electron.cmd"`。

设置好 VS Code 以调试主进程后，让我们尝试一下。在 `main.js` 文件中添加一个断点，方法是双击要添加断点的行左侧的空白区域（装订线），如图 13-2 所示。接下来，切换到 VS Code 中的调试视图（快捷键：`Shift-Cmd-D`）。

![A437153_1_En_13_Fig2_HTML.jpg](img/A437153_1_En_13_Fig2_HTML.jpg)

*图 13-2. VS Code 的调试面板*

接下来，确保从调试面板的下拉菜单中选择了 `Debug Electron Main Process` 配置，如图 13-3 所示。

![A437153_1_En_13_Fig3_HTML.jpg](img/A437153_1_En_13_Fig3_HTML.jpg)

*图 13-3. 调试目标选项菜单*

然后点击该菜单旁边的绿色调试按钮。VS Code 将为您启动 Electron，一旦遇到断点，您便可以检查代码的状态，如图 13-4 所示。在早期版本的 VS Code 中，有报告称使用此功能时存在问题。建议的解决方法是取消选中“异常断点”选项。根据在 GitHub 上提交的问题（[`https://github.com/Microsoft/vscode/issues/16321`](https://github.com/Microsoft/vscode/issues/16321)），此问题已得到解决。但是，没有什么比无法调试 Bug 更令人沮丧的了。

![A437153_1_En_13_Fig4_HTML.jpg](img/A437153_1_En_13_Fig4_HTML.jpg)

*图 13-4. VS Code 中用于主进程的调试器*

有关使用 VS Code 进行调试的更多信息，请访问 [`https://code.visualstudio.com/Docs/editor/debugging`](https://code.visualstudio.com/Docs/editor/debugging)。

### 在 node-inspector 中调试主进程

如果您的背景更偏向 Node.js 开发人员，而不是前端开发人员，您可能更熟悉使用诸如 `node-inspector` 之类的工具，如图 13-5 所示。要将此解决方案与 Electron 结合使用，我们需要执行几个安装步骤。

首先，我们需要安装 `node-gyp` 所需的工具。对于那些不熟悉 `node-gyp` 的人，它是一个用 Node.js 编写的跨平台命令行工具，用于编译 Node.js 的原生附加模块。此安装的详细说明可在以下位置找到：[`https://github.com/nodejs/node-gyp#installation`](https://github.com/nodejs/node-gyp#installation)

接下来，我们可以安装 `node-inspector` 本身。此包封装了 `node-inspector` 包以与 Electron 协同工作。

```
npm install node-inspector --save-dev
```

现在，下一个要安装的是 `node-pre-gyp` 包。此包是 npm 和 `node-gyp` 之间的接口，允许从第三方二进制文件使用 C++ 插件。

```
npm install node-pre-gyp
```

安装好这两个包后，让我们继续为 Electron 重新编译 `node-inspector` 的 v8 模块。

```bash
$ node_modules/.bin/node-pre-gyp --target=VERSION --runtime=electron --fallback-to-build --directory node_modules/v8-debug/ --dist-url=https://atom.io/download/atom-shell reinstall
$ node_modules/.bin/node-pre-gyp --target=VERSION --runtime=electron --fallback-to-build --directory node_modules/v8-profiler/ --dist-url=https://atom.io/download/atom-shell reinstall
```

**注意**

你需要将 `target` 参数更新为你使用的 Electron 版本号。

现在，我们需要能够启用调试端口来运行 Electron。这可以通过一个命令行开关 `--debug=[port]` 来实现。使用此开关后，Electron 将监听 V8 调试器协议消息。默认端口是 `5858`。你可以直接在命令行中使用以下命令启动 Electron：

```bash
electron --debug=5858 .
```

或者，你可以在 `package.json` 文件中编辑脚本以包含此开关：

```json
"scripts": {
  "start": "electron --debug=5858 ."
}
```

如果你希望在 JavaScript 的第一行暂停执行，请改用 `--debug-brk` 开关：

```bash
electron --debug-brk=5858 .
```

在 Electron 运行的同时，打开另一个终端窗口以启动 `node-inspector` 服务器：

```bash
ELECTRON_RUN_AS_NODE=true path/to/electron.app|exe
node_modules/node-inspector/bin/inspector.js
```

现在，在 Chrome 中打开 `http://127.0.0.1:8080/debug?ws=127.0.0.1:8080&port=5858`。如果使用 `--debug-brk` 启动，你可能需要点击暂停按钮来强制更新 UI。

![A437153_1_En_13_Fig5_HTML.jpg](img/A437153_1_En_13_Fig5_HTML.jpg)

*图 13-5. `node-inspector` 与我们的 Electron 应用配合工作*

现在你可以使用 `node-inspector` 来调试你的应用程序了。

## Chrome DevTools 扩展

Chrome 的 DevTools 可以通过附加扩展来扩展。这非常有用，因为你可能正在使用诸如 React 或 Angular 之类的附加框架构建 Electron 应用程序。以下 DevTools 扩展已经在 Electron 中经过测试并保证可用：

- Ember Inspector
- React Developer Tools
- Backbone Debugger
- jQuery Debugger
- AngularJS Batarang
- Vue.js devtools
- Cerebral Debugger
- Redux DevTools Extension

要使用这些扩展之一，请访问 [`http://electron.atom.io/docs/tutorial/devtools-extension/`](http://electron.atom.io/docs/tutorial/devtools-extension/) 了解安装步骤。

### Devtron

还有一个专门为 Electron 设计的 DevTools 扩展，叫做 Devtron。这个扩展旨在专注于一些 Electron 特定的需求，比如监控 IPC 消息和代码检查。Devtron 的安装是基于项目进行的。为了了解这个扩展的功能，我们将使用之前探索 Electron IPC 系统时构建的示例应用。将命令行的当前工作目录设置到该项目后，输入以下命令：

```bash
npm install devtron --save-dev
```

这将安装该包作为仅开发依赖项。继续使用 `npm start` 启动我们的 Electron 应用程序。

为了在你的 Electron 应用程序中使用 Devtron，你需要能够访问 Chrome 的 DevTools，如图 13-6 所示。DevTools 扩展现在应该已经加载，并作为 DevTools 窗口顶部的一个可选选项卡出现。

![A437153_1_En_13_Fig6_HTML.jpg](img/A437153_1_En_13_Fig6_HTML.jpg)

*图 13-6. Devtron 的用户界面*

#### 让我们探索 Devtron 的五个部分

##### Require Graph

随着 Electron 应用复杂度的增加，你将依赖越来越多的库。`Require Graph` 窗格（如图 13-7 所示）允许你查看和追踪 JavaScript 文件的加载顺序。要查看此检查的输出，请点击 `Load Graph` 按钮。

![A437153_1_En_13_Fig7_HTML.jpg](img/A437153_1_En_13_Fig7_HTML.jpg)

`图 13-7.` Require Graph 界面

我们不仅能看到库的加载顺序，还能看到它们的依赖关系。如果你开始遇到启动时间问题或渲染速度变慢，使用此图表可能有助于你找到瓶颈。

### Event Listeners

Devtron 允许你探查应用已注册的事件和监听器，如图 13-8 所示。不幸的是，它只监听核心 Electron API，这意味着你所有的自定义监听器都不会被追踪，比如 UI 中的按钮点击。但随着你构建应用，你会更多地与这些核心事件交互，以为用户提供更原生的应用体验，并且你需要确保它们被正确注册并处于活动状态。

![A437153_1_En_13_Fig8_HTML.jpg](img/A437153_1_En_13_Fig8_HTML.jpg)

`图 13-8.` Devtron 的事件监听器界面

这里我们看到应用的 `createWindow` 函数，它是由 `electron.remote.app` 的 `ready` 事件调用的。

### IPC Monitor

在我们探索使用 Electron IPC 模块的过程中，我们使用简单的控制台日志来追踪消息。Devtron 的 IPC 监控面板允许你追踪和检查 IPC 消息（包括同步和异步），如图 13-9 所示。由于在复杂应用中 IPC 消息流量可能非常大，你需要手动启用事件记录。点击工具栏中的 `Record` 开始记录。如果你有任何可以触发的 IPC 消息，请触发它们。每个 IPC 通道及其传递的参数都会被记录。

![A437153_1_En_13_Fig9_HTML.jpg](img/A437153_1_En_13_Fig9_HTML.jpg)

`图 13-9.` Devtron 的 IPC 监控界面

这里我们看到从第 6 章的示例 IPC 应用中触发同步和异步 IPC 消息的结果。

### Linter

Devtron 还提供了一些应用级别的代码检查功能，你可以调用这些功能。虽然它不会深入你的代码并检查特定于应用的问题，但 Devtron 的 linter 会检查你的应用是否存在一些常见问题，比如处理各种错误事件，如图 13-10 所示。

![A437153_1_En_13_Fig10_HTML.jpg](img/A437153_1_En_13_Fig10_HTML.jpg)

`图 13-10.` Devtron 的 Lint 检查界面

对于我们的简单 IPC 演示应用，linter 报告了以下内容：

- 我们没有使用最新版本的 Electron。

- 我们将应用打包成了 `asar` 归档文件。

- 我们没有处理 `crashed` 事件。

- 我们没有处理 `unresponsive` 事件。

- 我们没有处理 `uncaughtException` 事件。

虽然对我们的演示来说这不是问题，但在构建可发布的应用程序时，这些都是你的代码应该处理的事项。

### Accessibility

Devtron 还会对你的应用进行基本的可访问性审计。点击 `Audit App` 按钮，让 Devtron 扫描你的应用是否存在常见的可访问性问题，如图 13-11 所示。

![A437153_1_En_13_Fig11_HTML.jpg](img/A437153_1_En_13_Fig11_HTML.jpg)

`图 13-11.` Devtron 的可访问性界面

例如，我们未能满足内容的人类语言指示这一可访问性要求。这是一个很容易修复的问题。在 `index.html` 中，将 `<html>` 替换为 `<html lang="en">`。要了解更多关于每个问题指的是什么，请使用 `docs` 按钮查看 Devtron 所使用规则的详细指南。

如你所见，Devtron 在调试 Electron 应用程序时可以提供一些有用的工具。

## Spectron

大多数商业级应用程序都会采用某种形式的自动化测试。Spectron 是一个框架，允许你为 Electron 应用编写集成测试。它基于 ChromeDriver 和 WebdriverIO 构建，因此主进程和渲染进程都可以被测试。

要安装 Spectron，只需导航到项目的主目录并运行：

```bash
npm install spectron --save-dev
```

Spectron 支持与 Travis 或 AppVeyor 等持续集成服务协作，并且兼容 Mocha、Jasmine 和 Chai 等众多测试库。编写实际测试用例超出了本书的讨论范围，但若想了解更多关于 Spectron 的信息，请访问 [https://electron.atom.io/spectron/](https://electron.atom.io/spectron/)。

## 总结

作为开发者，你始终致力于交付没有缺陷或问题的产品。在本章中，我们探讨了几种可用于调试 Electron 应用程序特殊性的技术和工具。对于希望利用集成测试来测试应用程序的开发者，我们介绍了 Spectron 模块。