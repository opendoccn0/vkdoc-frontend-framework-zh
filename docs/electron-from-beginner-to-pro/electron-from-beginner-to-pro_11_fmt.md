# 更新项目以使其成为你的项目

设置好新的 Electron 项目后，第一步是更新 `package.json` 文件。如果你从头开始一个全新的项目（没有示例文件），运行 `npm init` 时会创建 `package.json` 文件。

现在，该文件的内容应该如下所示：

```json
{
  "name": "electron-quick-start",
  "version": "1.0.0",
  "description": "A minimal Electron application",
  "main": "main.js",
  "scripts": {
    "start": "electron ."
  },
  "repository": "https://github.com/electron/electron-quick-start",
  "keywords": [
    "Electron",
    "quick",
    "start",
    "tutorial",
    "demo"
  ],
  "author": "GitHub",
  "license": "CC0-1.0",
  "devDependencies": {
    "electron": "¹.4.1"
  }
}
```

此处需要注意以下几点：

- `"name"`：你的应用程序名称。预期的格式是使用小写字母，单词之间用短横线连接。在我们为本书构建的示例中，名称并不是那么重要，但对于未来的应用程序，名称可能至关重要。请确保将其更新为你希望使用的名称并保持更新。
- `"version"`：这代表你的应用程序代码的版本。它应该更新以匹配应用程序的当前发行版。
- `"description"`：奇怪的是，这个键是用来放置你的应用程序的简短描述的地方。
- `"main"`：这个键至关重要。这是你告诉 Electron 在哪里找到主进程代码的地方。如果你决定为此文件创建一个目录以保持项目结构整洁，则需要更新此节点以反映这一更改。否则，Electron 将无法运行。
- `"scripts"`：这个键告诉 Node 包管理器（`npm`）针对特定命令要执行什么操作。在这里，输入 `npm run start` 会导致执行命令 `electron .`。这是一种组织命令的便捷方式。
- `"repository"`：这个键指向存储你代码的仓库。请随意将其更改为你的仓库。
- `"keywords"`：输入任何可能用于描述你的应用程序的关键词。
- `"author"`：那就是你！在此处填写你的名字或你组织的名称。
- `"license"`：这是代表你决定以何种许可证发布代码的代码。你可以在以下链接找到超过 500 种许可证类型：[`https://gist.github.com/robertkowalski/7620849`](https://gist.github.com/robertkowalski/7620849)。在发布应用程序或仓库代码之前，你应该花时间审查你的许可证选项。
- `"Dependencies"` 和 `"devDependencies"`：这些是项目所需模块的名称和版本列表。当前这个项目没有 `dependencies` 键。`devDependencies` 键包含 `"electron"`，用于创建我们的应用程序。当你安装新模块时，这些属性将会更新。

现在我们已经检查了 `package.json` 文件，让我们通过以下命令来查看这个应用程序：

```bash
npm start
```

你应该会在屏幕上看到类似于图 3-1 的内容。

![A437153_1_En_3_Fig1_HTML.jpg](img/A437153_1_En_3_Fig1_HTML.jpg)

**图 3-1.** 入门版 Electron 应用程序的主窗口和开发工具

注意：你可以通过以下常规方法退出此应用程序：`command-q`、Electron ➤ 退出（Mac OS X）或文件 ➤ 退出（Windows）。在终端应用程序中，你也可以按 `control-c` 键组合来退出应用程序。

接下来，我们将查看使这个入门项目能够工作的代码。

## 主进程文件

如前所述，Electron 有两个进程：主进程和渲染进程。在我们的入门项目中，主进程的代码位于 `main.js` 文件中。

注意：将主进程文件命名为 `main.js` 是一种最佳实践。而且这很有道理：`main.js` 文件代表了 Node 启动你的主进程的起点。虽然你可能决定将主进程的代码组织到一个合理的目录和文件结构中，但你仍应保留一个 `main.js` 文件作为项目的起点。

`main.js` 文件包含任何 Electron 应用程序所需的基本代码以及一些有用的注释，如清单 3-1 所示。

```javascript
const electron = require('electron')
// Module to control application life.
const app = electron.app
// Module to create native browser window.
const BrowserWindow = electron.BrowserWindow
const path = require('path')
const url = require('url')
// Keep a global reference of the window object, if you don't, the window will
// be closed automatically when the JavaScript object is garbage collected.
let mainWindow
function createWindow () {
// Create the browser window.
mainWindow = new BrowserWindow({width: 800, height: 600})
// and load the index.html of the app.
mainWindow.loadURL(url.format({
pathname: path.join(__dirname, 'index.html'),
protocol: 'file:',
slashes: true
}))
// Open the DevTools.
mainWindow.webContents.openDevTools()
// Emitted when the window is closed.
mainWindow.on('closed', function () {
// Dereference the window object, usually you would store windows
// in an array if your app supports multi windows, this is the time
// when you should delete the corresponding element.
mainWindow = null
})
}
// This method will be called when Electron has finished
// initialization and is ready to create browser windows.
// Some APIs can only be used after this event occurs.
app.on('ready', createWindow)
// Quit when all windows are closed.
app.on('window-all-closed', function () {
// On OS X it is common for applications and their menu bar
// to stay active until the user quits explicitly with Cmd + Q
if (process.platform !== 'darwin') {
app.quit()
}
})
app.on('activate', function () {
// On OS X it's common to re-create a window in the app when the
// dock icon is clicked and there are no other windows open.
if (mainWindow === null) {
createWindow()
}
})
// In this file you can include the rest of your app's specific main process
// code. You can also put them in separate files and require them here.
```

**清单 3-1.** `main.js`

文件顶部使我们能够访问此应用程序所需的模块：

```
const electron = require('electron')
// Module to control application life.
const app = electron.app
// Module to create native browser window.
const BrowserWindow = electron.BrowserWindow
const path = require('path')
const url = require('url')
```

`electron` 常量，正如你所料，是 Electron 模块。它使你可以访问所有 Electron API 以及 Electron 提供的任何 Node 扩展。

`app` 常量是 Electron API 的一部分，它使你可以访问应用程序的事件生命周期。我们将在代码的后面部分看到如何使用 `app` 的示例。

`BrowserWindow` 常量代表你的渲染进程。我们将使用 `BrowserWindow` 来创建 Chromium 实例，即构成我们应用程序用户界面的窗口。

`path` 和 `url` 常量代表 Node 模块，是任何 Electron 应用程序都可以访问的 Node API 的一部分。`url` 用于帮助创建 URL。`path` 用于处理文件和目录。

下一段代码以注释的形式提供了一些指导：

```
// Keep a global reference of the window object, if you don't, the window will
// be closed automatically when the JavaScript object is garbage collected.
let mainWindow
```

如果你开始处理一个项目，打开了一个窗口但它却消失了，可能是因为主进程没有保存对`mainWindow`的引用。你创建的任何其他窗口也会出现这种情况。

接下来的代码是`createWindow`方法，用于创建主窗口：

```javascript
function createWindow () {
  // Create the browser window.
  mainWindow = new BrowserWindow({width: 800, height: 600})
  // and load the index.html of the app.
  mainWindow.loadURL(url.format({
    pathname: path.join(__dirname, 'index.html'),
    protocol: 'file:',
    slashes: true
  }))
  // Open the DevTools.
  mainWindow.webContents.openDevTools()
  // Emitted when the window is closed.
  mainWindow.on('closed', function () {
    // Dereference the window object, usually you would store windows
    // in an array if your app supports multi windows, this is the time
    // when you should delete the corresponding element.
    mainWindow = null
  })
}
```

该方法执行以下步骤：

*   创建一个`BrowserWindow`实例，并传入一个用于配置该窗口的对象，使其宽度为 800 像素，高度为 600 像素。

*   使用`path`和`url`模块加载该窗口以访问`index.html`文件。该文件是渲染器进程的起点。

*   代码行`mainWindow.webContents.openDevTools()`的作用正如你所想：打开属于 Chromium 的开发者工具。这些工具对于调试渲染器进程非常有用。

*   监听新窗口实例上的`closed`事件。这里的指导是关于如何管理多个窗口（如果应用使用了它们）。该函数只是将窗口实例置为`null`，但这正是你将来可能希望添加代码的地方。

最后，我们来到了代码中应用监听器控制何时创建窗口以及何时退出应用的部分。

```javascript
// This method will be called when Electron has finished
// initialization and is ready to create browser windows.
// Some APIs can only be used after this event occurs.
app.on('ready', createWindow)
// Quit when all windows are closed.
app.on('window-all-closed', function () {
  // On OS X it is common for applications and their menu bar
  // to stay active until the user quits explicitly with Cmd + Q
  if (process.platform !== 'darwin') {
    app.quit()
  }
})
app.on('activate', function () {
  // On OS X it's common to re-create a window in the app when the
  // dock icon is clicked and there are no other windows open.
  if (mainWindow === null) {
    createWindow()
  }
})
// In this file you can include the rest of your app's specific main process
// code. You can also put them in separate files and require them here.
```

`app`实例在此监听了三个事件：`ready`、`window-all-closed`和`activate`。

接收到`ready`事件后，会调用我们之前讨论过的`createWindow`。

正如注释中的指导所提到的，监听`window-all-closed`事件是因为在 Mac OS X 平台上，你可以关闭应用程序的所有窗口但不退出应用。这在 Windows 和 Linux 平台上是行不通的，因此这段代码在这些平台上会退出应用。

另外需要注意的是，这里使用了 Node API 中的`process`。例如，`process.platform`在 Mac OS X 上会返回`darwin`，在 Windows 平台上则返回`win32`。即使是在 64 位 Windows 上，`process.platform`也会是`win32`，而`process.arch`（代表架构）则会返回`x64`。由于在 Mac OS X 平台上应用可以在没有打开任何窗口的情况下保持运行，因此监听了`activate`事件，并在该事件触发时创建一个新窗口。这段代码没有测试应用运行在哪个平台，因为`activate`事件被触发且`mainWindow === null`的情况只会发生在 Mac OS X 平台上。

最后，在`main.js`文件的末尾，我们得到了更多指导，告知我们应该在此处添加更多的主进程代码，或者如果你希望以这种方式组织代码，也可以引入其他文件。

## 快速开始的渲染器进程

正如我们之前提到的，`main.js`文件标识了用于启动 Electron 渲染器进程的 HTML 文件。该进程通过以下代码块中的`mainWindow.loadURL()`调用启动：

```javascript
// and load the index.html of the app.
mainWindow.loadURL(url.format({
  pathname: path.join(__dirname, 'index.html'),
  protocol: 'file:',
  slashes: true
}))
```

使用 Node 的`url.format()`方法，这段代码通过将文件名与指向项目根目录下文件的 Electron 变量`__dirname`连接起来，创建了指向`index.html`文件的路径。

让我们来审视一下`index.html`文件：

```markdown
## 总结

构建 Electron 应用有很多种方式。如果你采用纯正的方法——即只使用普通的 JavaScript 而不使用框架——那么`renderer.js`文件就是你将要处理的核心文件。由于构建 Electron 应用的方法众多，一本书无法全部涵盖，我们将专注于通过简单的 JavaScript 示例来利用 Electron 的特性。使用 Electron 快速入门作为我们练习的起点，将有助于我们保持这个重点。

这又是一个简单的文件，是一个基础的 HTML 文件。但关于此文件，有几点重要事项需要记住，以帮助你理解 Electron 的工作方式。

首先，在页面中间，有几个`<script>`标签，其中包含对 Node 的`process` API 的调用：

```html
We are using Node.js <script>document.write(process.versions.node)</script>,
Chromium <script>document.write(process.versions.chrome)</script>,
and Electron <script>document.write(process.versions.electron)</script>.
```

正如从注释中看到的，所有 Node 的 API 都对渲染器进程可用，这就是为什么你能在这个 HTML 文件中访问`process` API。在此例中，这段代码让我们能够看到此应用正在使用的 Node、Chromium 和 Electron 的版本。图 3-1 展示了它的渲染效果。

![A437153_1_En_3_Fig2_HTML.jpg](img/A437153_1_En_3_Fig2_HTML.jpg)

图 3-2. 入门级 Electron 应用，版本号被动态添加

这段代码并非必要，但它有助于我们理解 Electron 的工作方式。`index.html`文件的另一个重要部分是文件底部的`<script>`标签：

```html
<script>
  // You can also require other files to run in this process
  require('./renderer.js')
</script>
```

这个标签使用`require`来导入`renderer.js`文件。在大多数情况下，这将是你的应用程序 JavaScript 的起点。如果我们查看实际的文件，会发现它只包含以下注释：

```javascript
// This file is required by the index.html file and will
// be executed in the renderer process for that window.
// All of the Node.js APIs are available in this process.
```

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="UTF-8">
    <title>Hello World!</title>
  </head>
  <body>
    <h1>Hello World!</h1>
    We are using Node.js <script>document.write(process.versions.node)</script>,
    Chromium <script>document.write(process.versions.chrome)</script>,
    and Electron <script>document.write(process.versions.electron)</script>.
  </body>

  <script>
    // You can also require other files to run in this process
    require('./renderer.js')
  </script>
</html>
```