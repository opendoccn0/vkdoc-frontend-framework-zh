# 10. Shell

Electron 的 `shell` 功能帮助开发者以有用的方式与桌面环境交互。`shell` 中的方法被设计为快捷方式，用于帮助识别和打开我们的应用程序无法（也不应）自行打开的文件。您的应用程序可以在后台打开文件，这通常是您使用 `shell` 的方式。但您可能希望允许用户通过“文件 ➤ 打开”菜单自行打开文件。您可能出于多种原因希望使用应用程序打开文件：打开应用程序保存的偏好设置文件、打开用户先前由应用程序保存的文件、或加载以平面文件（JSON 或文本文件）形式保存的应用程序数据。此外，请记住应用程序的渲染进程本质上是一个 Web 浏览器，因此您可以加载任何 HTML 文件。当您的 Electron 应用程序创建或引用文件或 URL 时，用户期望应用程序能帮助他们定位并打开这些文件或 URL。借助 `shell`，Electron 使开发者和用户都能轻松完成这些任务。

**最佳实践**：虽然 Electron 的 `shell` 函数在主进程和渲染进程中都可用，但我们建议您在主进程中使用它们，以便更好地控制其使用。使用进程间通信（IPC）作为渲染进程和主进程之间的桥梁，使这些函数正常工作。

在本章中，我们将从 Electron 快速入门项目开始，并添加 `shell` 方法：`beep`、`showItemInFolder`、`openItem` 和 `openExternal`。

## 入门

与每个示例一样，我们使用 Electron 快速入门项目开始。我们将使用 `git clone` 在一个新文件夹中创建快速入门的新副本，此文件夹命名为 `electron-shell-example`。

1.  打开终端并导航到您要放置代码的文件夹：

```
git clone https://github.com/electron/electron-quick-start electron-shell-example
```

2.  将当前目录更改为 `electron-quick-start`：

```
cd electron-shell-example
```

3.  安装依赖：

```
npm install
```

4.  重置 Git：

```
git init
```

现在我们已经安装了示例项目，请在终端应用程序中输入 `npm start`，以确保应用程序按预期加载和运行。

让我们花点时间修改 `package.json` 文件，使其与我们的文件匹配，更新一些节点。

1.  将 `name` 节点更改为 `"electron-shell-example"`。

2.  由于是刚开始，将版本号更改为 `"0.0.1"`。

3.  在描述中，请使用类似“使用`Electron`演示`shell`功能的示例应用”这样的表述。

4.  删除`repository`节点。如果你决定将结果放入存储库，可以使用正确的地址修改或重新添加该节点。

5.  关键词可以是`Electron`、`shell`和`example`。

6.  `author`：在此处填写你的名字。

7.  将`license`节点改为`MIT`。

现在我们已经创建了`electron-shell-example`项目，并确保其能够运行，接下来开始对代码进行一些修改。

## 发出系统提示音

让我们从最简单的`shell`方法开始：`shell.beep`，它会提示计算机发出系统提示音。打开项目根目录下的`main.js`文件，在文件顶部添加以下代码：

```javascript
const { shell } = require('electron')
```

这种使用花括号包裹模块名`shell`的语法，让你能够访问`Electron`的`shell`包，现在你可以通过引用`shell`变量来调用相关方法。让我们试试看。

在`createWindow`方法的底部添加`shell.beep`调用：

```javascript
function createWindow () {
  // 创建浏览器窗口。
  mainWindow = new BrowserWindow({width: 800, height: 600})

  // 加载应用的 index.html。
  mainWindow.loadURL(url.format({
    pathname: path.join(__dirname, 'index.html'),
    protocol: 'file:',
    slashes: true
  }))

  // 打开开发者工具。
  // mainWindow.webContents.openDevTools()

  // 当窗口关闭时触发。
  mainWindow.on('closed', function () {
    // 取消引用 window 对象，如果你的应用支持多窗口，通常会将窗口存储在数组中。
    // 此时应删除对应的元素。
    mainWindow = null
  })
  
  shell.beep()
}
```

在终端应用中输入`npm start`来测试。听到提示音了吗？很酷吧？好吧，也许没那么酷，但它确实有效。如果你没有听到提示音，请确保电脑没有静音，或者没有佩戴未连接的耳机。当我们需要通过让任务栏图标跳动等方式吸引用户注意时，可以使用`shell.beep`。系统提示音可能会让人厌烦，因此请负责任地使用，尽量少用。

让我们进一步将`shell.beep`也添加到`renderer.js`文件中，代码如下：

```javascript
// 此文件由 index.html 引入，并在该窗口的渲染进程中被执行。
// 该进程中可以访问所有 Node.js API。
const { shell } = require('electron')
shell.beep()
```

现在在终端中运行`npm start`，你应该会听到两次提示音：一次来自主进程，一次来自渲染进程。如前所述，我们并不认为在渲染进程中使用`shell.beep`是一个好主意——我们倾向于将所有系统集成功能保留在主进程中——但我们希望确保你知道如何在找到合适用例时进行操作。

## 在操作系统中显示文件

接下来，我们讨论更实用的功能：在用户操作系统中显示文件。这是一个你的应用可能需要的非常实用的功能。假设在应用的处理过程中生成了一个文件，并且你想在它所在的文件夹中显示该文件。这时就可以使用这个方法。

开始之前，请确保删除我们刚创建的两个`shell.beep`调用，因为如前所述，频繁的提示音很烦人。

首先，创建一个新的文本文件，以便测试这个方法。在代码编辑器中，于项目根目录创建一个新文件，命名为`test.txt`，并在其中输入一些文本，例如“shell is swell”。

现在我们已经有了测试文件，可以使用`shell.showItemInFolder`。在`main.js`文件中，更新`createWindow`方法内的代码如下：

```javascript
let filePath = app.getAppPath() + '/test.txt'
shell.showItemInFolder(filePath)
```

在这段代码中，我们使用了主进程`app`包的`getAppPath`方法来获取应用路径，以便找到`test.txt`文件。我们添加了`/`和文件名，使`filePath`变量成为一个代表目标文件的字符串。前面的`/`很重要，因为`getAppPath`返回的路径末尾没有`/`，没有这个斜杠会导致路径错误，无法找到文件。在下一行中，我们将`filePath`变量作为`showItemInFolder`方法的路径参数传入。

在再次启动应用之前，请确保想要打开的文件夹尚未打开，以免对结果感到失望。现在，当你从终端运行`npm start`时，你将看到文件夹和文件，如图[10-1]所示。

![A437153_1_En_10_Fig1_HTML.jpg](img/A437153_1_En_10_Fig1_HTML.jpg)

图 10-1

此图展示了`shell.openItemInFolder`打开文件夹并高亮显示 Mac OS X Finder 中的文件。

请注意，正确的文件夹已打开，正确的文件已被选中并高亮显示给用户。任务完成！

## 使用操作系统打开文件

既然我们已经能够在操作系统中定位文件，接下来可以基于此功能，使用`shell.openItem`方法来打开文件。该方法允许你使用文件类型对应的默认程序打开文件。例如，假设你的应用为用户创建了一个文本文件。你可以使用`shell.openItem`为用户打开该文件。我们继续使用`test.txt`文件作为示例，在系统中，该文件将使用 Mac OS X 上的默认文本编辑器打开。

使用以下高亮显示的代码更新你的代码：

```javascript
let filePath = app.getAppPath() + '/test.txt'
shell.openItem(filePath)
```

现在，在终端中运行`npm start`，你将看到此方法的实际效果（图[10-2]）。

![A437153_1_En_10_Fig2_HTML.jpg](img/A437153_1_En_10_Fig2_HTML.jpg)

图 10-2

此图展示了`shell.openItem`使用系统默认文本编辑器`TextEdit`打开文本文件。

请注意，我们的`Electron`应用已使用`TextEdit`打开了文本文件。这对于常见的系统文本文件和图像文件（这些文件已有分配的默认应用程序）非常有用。`shell.openItem`无法很好处理的一种常见文件类型是 HTML 文件。这时就需要使用`shell.openExternal`。最佳实践是：使用外部应用程序打开文件时应要求用户交互。如果用户没有使用“文件 ➤ 打开”菜单项或渲染进程中的特定按钮，请告知用户即将打开一个文件。

## 使用操作系统打开 HTML 文件

在`Electron`中打开 HTML 文件有点棘手。你看，`Electron`本质上是一个浏览器，因此使用`shell`打开 HTML 文件可能令人困惑：我们是在 `Electron` 中还是在浏览器中打开 HTML 文件？如果在当前的`Chromium`窗口中打开 HTML 文件，你的应用会消失，即使你能提供一个返回按钮，从离开的位置重新启动应用可能也很困难。因此，`shell.openItem`不能打开 HTML 文件。我们需要使用`shell.openExternal`，它会在你的默认浏览器中打开文件。

开始这个示例之前，我们需要在项目根目录创建另一个文件，这次命名为`test.html`，并在文件中输入文本“test html file”。在这个示例中，我们实际上并没有使用用 HTML 编码的文件，只是一个带有`.html`扩展名的文件。

现在，更新`main.js`文件，使其与以下代码匹配：

```javascript
let filePath = 'file:///' + app.getAppPath() + '/test.html'
shell.openExternal(filePath)
```

在这段代码中我们添加了两行代码。第一行我们创建了`filePath`变量，但这次我们创建的是 URL 格式的字符串，并为其添加`file:///`前缀，以便浏览器理解此文件位于我们的文件系统中，而非互联网上的某台服务器。如果想要打开在线 URL，可以将此字符串设置为典型的 URL，例如`https://electron.atom.io/`或任何真实地址。

**最佳实践：** `Electron` 应用程序与任何桌面应用程序一样，拥有对用户系统的完全访问权限。作为 Web 开发者，习惯浏览器内置安全性可能会让您对桌面环境的安全性准备不足。请遵循目标平台上桌面应用程序开发的安全准则，不要造成损害。

在终端中运行`npm start`命令，通过浏览器查看已打开的文件。观察我们的简单 HTML 文件如何被打开并在`Chrome`（默认浏览器）中显示（图 10-3）。

![A437153_1_En_10_Fig3_HTML.jpg](img/A437153_1_En_10_Fig3_HTML.jpg)

**图 10-3.** 此图片展示了使用`shell.openExternal`打开 HTML 文件的结果

不过此场景存在一些注意事项。如果你打算使用`shell`打开 HTML 文件，我们建议你将 HTML 文件限制为使用简单语法，并小心使用外部 CSS 和图像文件，务必在目标平台的多个浏览器中进行充分测试。每个浏览器处理`file:///`地址的方式略有不同，因此保持内容简洁或许能使其正常工作。

## 总结

本章我们介绍了 `Electron` 的`shell`包中几个方法：`shell.beep`——使系统发出蜂鸣声的简单命令；`shell.openItemInFolder`——允许应用程序在用户操作系统中显示文件的方法；`shell.openItem`——当你希望应用程序使用该文件类型的默认程序打开文件时使用的方法；以及`shell.openExternal`——用于打开文件和互联网 URL 的方法。这些`shell`方法对于任何应用程序都可能是必需的。我们建议在主进程中使用`shell`，以便将系统集成功能集中在一处。

## 11. 在线/离线检测

如今，开发者往往假设使用其应用程序的用户始终在线。甚至可能认为，只要用户使用的是台式机或笔记本电脑，在编写本书时他们就能连接到以太网线或 Wi-Fi 信号。现实告诉我们，这种假设并不正确，作为桌面应用程序开发者，我们需要相应地进行规划。

利用云存储用户活动制品是现代 Web 应用的常态。你可能会正确假设，如果用户已登录你的应用程序，那么他们就在线。但是，当你使用 `Electron` 将代码部署到桌面时，应用程序代码位于可执行文件内部，而非服务器上。如果你依赖网络连接，检测该连接是否活跃便是一项基本任务。

在本章中，我们将创建一个示例应用程序，用于检查应用程序运行的计算机是否在线，并告知用户状态已发生变化。通过创建此示例的过程，我们将探讨各种在线检测技术，并创建一个同时利用主进程和渲染进程的解决方案。典型的 Node 开发者可能尝试将所有内容放在主进程中，而典型的 Web 开发者可能尝试将所有内容放在渲染进程中。在本章中，我们相信你将看到，如果利用这两个进程的特性，你将实现一个更优雅的解决方案。

## 开始入门

与每个示例一样，我们使用 `Electron` 快速入门示例。我们将使用`git clone`在新建文件夹中创建一份快速入门副本，此文件夹命名为`online-detection-example`。首先，打开终端，导航到你想存放代码的文件夹。

```bash
git clone https://github.com/electron/electron-quick-start online-detection-example
```

接着，将活动目录切换到`online-detection-example`。

```bash
cd online-detection-example
```

现在，我们需要安装依赖：

```bash
npm install
```

最后，重置 Git：

```bash
git init
```

现在我们已经安装好示例项目，在终端应用中输入`npm start`，以确保应用程序能按预期加载和运行。

让我们花点时间修改`package.json`文件以匹配我们的需求，更新一些字段。

1. 将`name`字段改为`"online-detection-example"`。

2. 将版本号改为`"0.0.1"`，因为我们才刚刚开始。

3. 在`description`中，使用类似于`"A sample Electron application to demonstrate online detection."`的描述。

4. 删除`repository`字段。如果你决定将结果放入仓库，可以稍后使用正确地址重新添加此字段。

5. `keywords`可以设置为`"Electron", "online", "detection", "sample"`。

6. `"author"`：在此处填写你的名字。

7. 将`"license"`字段改为`"MIT"`。

### 使用渲染进程检测在线状态

通常，在任何 Web 应用中，你都会使用事件监听器来检测在线状态的变化。代码大致如下：

```javascript
window.addEventListener( 'online', updateOnlineStatus )
window.addEventListener( 'offline', updateOnlineStatus )
```

此示例代码正在等待`window`对象触发`online`或`offline`事件，当这些事件中的任何一个发生时，将调用`updateOnlineStatus`函数。这是一种相当简单的技术，让我们开始吧。

首先，我们设置 HTML 和 CSS 文件。在我们的`index.html`文件中，将`body`标签改为以下代码：

```html
<body>
  <header>
    <h1>Are You Online?</h1>
    <div class="button-holder">
      <button id="checkStatusButton">Check Status</button>
    </div>
  </header>
  <section>
    <h2 id="status-online">You are Online</h2>
    <h2 id="status-offline">You are NOT Online</h2>
  </section>
  <footer></footer>
</body>
```

这段代码将`body`标签分为三个部分：`header`、`main`（即`section`）和`footer`。在`header`标签内，我们放置了标题的`h1`和一个`id`为`checkStatusButton`的按钮。我们让`footer`内容为空，但在 CSS 中会对其进行样式设置。

# Web应用在线状态检测示例

`section`标签是我们的主要内容所在。它包含三个带有`id`属性的`h2`元素。这些`id`将用于根据当前在线状态显示或隐藏这些`h2`元素。

现在我们已经为示例创建了基本结构，需要创建 CSS 进行布局和样式设置。首先，我们需要创建一个 CSS 文件，然后在`index.html`中添加链接，以便使用它。

首先，在项目根目录下，创建一个新文件并命名为`index.css`。

以下是`index.css`文件的代码：

```css
html,
body {
  padding: 0;
  margin: 0;
}
body {
  font-family: 'Helvetica Neue', Helvetica, sans-serif;
}
header {
  position: absolute;
  width: 100%;
  height: 20px;
  top: 0;
  left: 0;
  padding-left: 15px;
  padding-top: 5px;
  background-color: #CCC;
  border-bottom: 1px solid #999;
}
header h1 {
  font-size: 12px;
  font-weight: bolder;
  margin: 0;
  padding: 0;
}
.button-holder {
  position: absolute;
  right: 25px;
  bottom: 5px;
  width: auto;
  height: auto;
  padding-top: 5px;
}
section {
  width: 100%;
  margin-top: 30px;
}
section h2 {
  display: none;
  font-size: 48px;
  font-weight: 100;
  margin: 0;
  padding: 0;
  text-align: center;
}
footer {
  position: absolute;
  left: 0;
  bottom: 0;
  width: 100%;
  height: 10px;
  padding-bottom: 5px;
  border-top: 1px solid #999;
  background-color: #CCC;
}
```

我们在此保持 CSS 简洁，但亮点如下：

*   `.button-holder`标签将按钮定位到标题的右侧。
*   `section`和`section h2`用于样式化我们的主要部分。
*   `footer`提供了一个漂亮的灰色条。

现在我们已经有了 CSS 文件，让我们将其链接到项目中。打开 `index.html` 文件，并在 `head` 标签中添加以下高亮显示的代码：

```html
<link rel="stylesheet" href="styles.css" />
```

如果现在运行我们的项目，它看起来会像图 11-1。

![A437153_1_En_11_Fig1_HTML.jpg](img/A437153_1_En_11_Fig1_HTML.jpg)

**图 11-1** 示例的空 UI

请注意，你在主容器中看不到任何内容。这是因为我们对 `h2` 标签的 CSS 使用了 `display: none;`，所以所有标签都被隐藏了。现在我们可以添加一些 JavaScript 来检测我们的应用程序是否在线，并显示相应的 `h2` 元素。

打开 `renderer.js` 文件。该文件顶部当前有一些被注释的行。我们将删除这些注释并输入以下代码：

```javascript
const updateOnlineStatus = () => {
  if (navigator.onLine) {
    document.body.style.backgroundColor = 'green'
    document.getElementById('h2-checking').style.display = 'none'
    document.getElementById('h2-online').style.display = 'block'
    document.getElementById('h2-offline').style.display = 'none'
  } else {
    document.body.style.backgroundColor = 'red'
    document.getElementById('h2-checking').style.display = 'none'
    document.getElementById('h2-online').style.display = 'none'
    document.getElementById('h2-offline').style.display = 'block'
  }
}
window.addEventListener('online', updateOnlineStatus)
window.addEventListener('offline', updateOnlineStatus)
document.getElementById('checkStatusButton').addEventListener('click', updateOnlineStatus)
updateOnlineStatus()
```

在这个代码块顶部是我们定义的 `updateOnlineStatus` 方法。所有操作都在这里发生。状态变量是通过检查 `navigator.onLine` 方法返回的字符串 `'online'` 或 `'offline'` 来创建的。从那里开始，代码分支，分别改变对应 `h1` 标签的样式以显示正确的消息，以及 `body` 标签的背景颜色。在这个代码块的底部是我们的事件监听器。分别有一个用于 `'online'` 和 `'offline'` 事件，它们会调用我们的 `updateOnlineStatus` 方法，还有一个用于标题按钮的 `'click'` 事件。最后，我们调用 `updateOnlineStatus` 方法来启动我们的应用程序。

现在，如果你查看 `index.html` 文件的底部，你会看到 `renderer.js` 文件已经被引用：

```javascript
// You can also require other files to run in this process
require('./renderer.js')
```

如果我们使用 `npm start` 启动应用程序（并且你在线），你应该会看到图 11-2。

![A437153_1_En_11_Fig2_HTML.jpg](img/A437153_1_En_11_Fig2_HTML.jpg)

**图 11-2** 显示计算机在线的示例 UI

如果你断开与互联网的连接，你应该会看到图 11-3。

![A437153_1_En_11_Fig3_HTML.jpg](img/A437153_1_En_11_Fig3_HTML.jpg)

**图 11-3** 显示计算机离线的示例 UI

我们可以通过添加一个附加功能来进一步扩展这个示例：**通知**。Notification API 是 HTML 规范的一部分，是用于通知用户重要信息的 UI 元素的绝佳选择。使用通知还可以在应用程序不在前台运行时通知用户在线状态的变化。

我们可以在 `updateOnlineStatus` 方法的底部添加一个通知代码：

# 在线状态检测示例

```javascript
const updateOnlineStatus = () => {
  let status = navigator.onLine ? 'online' : 'offline'
  console.log(status)
  if (navigator.onLine) {
    document.body.style.backgroundColor = 'green'
    document.getElementById('h2-checking').style.display = 'none'
    document.getElementById('h2-online').style.display = 'block'
    document.getElementById('h2-offline').style.display = 'none'
  } else {
    document.body.style.backgroundColor = 'red'
    document.getElementById('h2-checking').style.display = 'none'
    document.getElementById('h2-online').style.display = 'none'
    document.getElementById('h2-offline').style.display = 'block'
  }
  let note = new Notification('You are ' + status, { body: 'You are now ' + status })
  note.onclick = () => {
    console.log('Notification clicked!')
  }
}
```

该方法的新代码从 `let note` 开始，它创建了一个 `Notification` 对象变量，参数是一段简单的文本。接下来的几行代码在通知被点击时在控制台输出消息。这是一个使用 HTML5 Notification API 的简单示例，该 API 随 Chromium 一起提供。

现在，当你打开或关闭互联网访问时，你将看到屏幕右上角出现一条通知（图 11-4）。

![A437153_1_En_11_Fig4_HTML.jpg](img/A437153_1_En_11_Fig4_HTML.jpg)

**图 11-4** 屏幕右上角出现了一条通知

## 仅使用渲染进程解决方案的优缺点

这个示例运行得很好！它使用了基于 Chromium 的渲染进程中可用的 Window 和 Notification API，并且在我们手动更改自己的互联网访问时能够可靠地工作。

但这种解决方案有一个主要缺点：`LieFi`。这是许多人在能够连接到路由器，但路由器未连接到互联网时遇到的情况。你看到自己的信号满格，但无法从网络加载任何内容。你的连接是虚假的。如果你不担心这种情况，可以随意使用并改进这个示例。否则，让我们看看使用主进程的解决方案。

## 仅使用主进程的解决方案

由于仅使用渲染进程的在线/离线检测可能不足以满足我们的需求，我们应该尝试使用主进程。我们需要一种方法让 Node 检查是否存在与 Web 的活动链接。为此，我们需要向项目添加一个模块。幸运的是，GitHub 用户 `@sindresorhus` 创建了一个名为 `is-online` 的模块（[`github.com/sindresorhus/is-online`](https://github.com/sindresorhus/is-online)）。你可能不知道，`@sindresorhus` 还维护着 Awesome Electron（[`github.com/sindresorhus/awesome-electron`](https://github.com/sindresorhus/awesome-electron)），这是一个包含有用 Electron 链接的页面。有空可以看看。`is-online` 模块会 ping 根服务器，如果在 2 秒内得到响应，则表明你的应用程序确实在线——没有谎言。我们需要创建一个间隔（`interval`），即按固定周期调用的代码循环，来调用 `is-online`。最后，我们需要告诉渲染进程当前状态，以便使用 Electron 的进程间通信（IPC）进行显示。那么，让我们开始吧。

要安装 `is-online`，我们需要在项目根目录的终端应用程序中运行以下命令：

```bash
npm install is-online --save
```

查看项目根目录下的 `package.json` 文件。应该出现一个新的 `dependencies` 节点，并且它应该看起来像这样：

```json
"dependencies": {
  "is-online": "⁷.0.0"
}
```

在撰写本文时，可用的版本是 7.0.0。你可能看到更高的版本号，但这没问题。现在我们可以开始在主进程中使用 `is-online`。打开项目根目录下的 `main.js` 文件，并在文件顶部添加以下高亮显示的行：

```javascript
const electron = require('electron')

// Module to control application life.

const app = electron.app

// Module to create native browser window.

const BrowserWindow = electron.BrowserWindow

const path = require('path')

const url = require('url')

const ipcMain = electron.ipcMain

const isOnline = require('is-online')

let checkIsOnlineInterval

let currentOnlineStatus
```

第一行让我们能够访问 Electron 的进程间通信 API，我们将用它来从主进程向渲染进程发送消息。第二行允许我们使用 `is-online` 模块。第三行创建了一个变量 `checkIsOnlineInterval`，用于创建检查在线状态的间隔。第四行创建了变量 `currentOnlineStatus`，用于保存当前连接状态。

在 `main.js` 文件的底部，我们将插入以下方法：

```javascript
function checkIsOnline() {

isOnline().then( online => {

console.log( "Online? " + online )

mainWindow.webContents.send( 'update-online-status' , { online: online })

if( currentOnlineStatus !== online ) {

if (process.platform === 'darwin') {

app.dock.bounce( 'informational' )

}

}

currentOnlineStatus = online

})

}
```

这是我们用来检查是否在线的函数。`isOnline` 函数返回一个 Promise，在 `then` 方法内部，我们进行了一次 IPC 调用 `'update-online-status'`，向渲染进程发送一个包含在线状态引用的参数对象。

在接下来的 `if` 语句中，如果状态为离线，我们希望通过在 macOS 平台的程序坞中弹跳应用图标来通知用户：

```javascript
app.dock.bounce( 'informational' )
```

程序坞是 macOS 电脑屏幕底部通常出现的图标集合，因此这显然是 Mac 独有的功能。这行代码使用文件顶部创建的 `app` 引用，访问该对象的 `dock` 对象的 `bounce` 方法。你可以像我们这里一样传入参数 `"informational"`，或者传入 `"critical"`。使用 `"informational"` 参数时，图标只会弹跳一秒钟。使用 `"critical"` 时，图标会一直弹跳，直到应用被激活或调用了 `app.dock.cancelBounce(id)`。我们将在另一章中探讨这种情况。

最后，我们将 `currentOnlineStatus` 变量设置为与在线状态匹配，以便以后可以引用它。

现在我们需要创建一个间隔，以便可以重复调用 `checkIsOnline`。将以下代码放在 `main.js` 文件的底部：

```javascript
function startCheckingOnlineStatus() {

checkIsOnlineInterval = setInterval(checkIsOnline, 10000 )

}
```

`setInterval` 方法创建了一个间隔，用于调用 `checkIsOnline` 方法。就我们的目的而言，我们将检查间隔设置为 10000，即 10 秒。现在我们已经创建了用于创建间隔的方法，我们需要调用它来启动它。将以下高亮代码放在 `createWindow` 方法的底部：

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

startCheckingOnlineStatus()

}
```

现在，当主窗口创建时，间隔也会被创建。

**注意**

在我们的 `checkIsOnline` 方法内部，我们进行了一次 `console` 调用：

```javascript
console.log( "Online? " + online )
```

请务必记住，当我们在主进程中创建控制台消息时，这些消息不会出现在 Chromium DevTools 控制台窗口中。这些消息将出现在你运行 `npm start` 启动应用的终端窗口中。

让我们在终端窗口中输入 `npm start` 来启动应用，看看它是如何工作的。你应该每 10 秒在终端窗口中看到一次消息（图 11-5）。

![A437153_1_En_11_Fig5_HTML.jpg](img/A437153_1_En_11_Fig5_HTML.jpg)

图 11-5. 主进程的消息出现在终端窗口中

很好！由于你的应用用户永远不会看到终端窗口，我们需要在渲染进程的代码中进行一些处理，以便更好地通知他们在线状态的任何变化。

更新 `renderer.js` 文件中的以下高亮行：

```javascript
const { ipcRenderer } = require('electron')

let onlineStatus

const updateOnlineStatus = ( event, status ) => {

if( status.online ) {

document.body.style.backgroundColor = 'green'

document.getElementById( 'h2-checking' ).style.display = 'none'

document.getElementById( 'h2-online' ).style.display = 'block'

document.getElementById( 'h2-offline' ).style.display = 'none'

} else {

document.body.style.backgroundColor = 'red'

document.getElementById( 'h2-checking' ).style.display = 'none'

document.getElementById( 'h2-online' ).style.display = 'none'

document.getElementById( 'h2-offline' ).style.display = 'block'

}

if( this.onlineStatus !== undefined && this.onlineStatus !== status.online ) {

let note = new Notification('You are ' + (status.online ? 'online' : 'offline'),

{ body: 'You are now ' + (status.online ? 'online' : 'offline')})

note.onclick = () => {

console.log( 'Notification clicked!' )

}

}

this.onlineStatus = status.online

}

ipcRenderer.on('update-online-status', updateOnlineStatus )
```

在这个新代码块的第一行是对 `ipcRenderer` 的引用，我们从 Electron 中获取它。`ipcRenderer` 将允许渲染进程接收来自主进程的消息。我们稍后会进行设置。

在第二行，我们创建了一个变量 `onlineStatus`，用于保存当前的在线状态。

接下来创建了 `updateOnlineStatus` 方法。它期望两个参数：`event` 和 `status`。`event` 参数由主进程默认发送。`status` 参数表示一个对象，该对象具有一个 `online` 属性，是一个指示应用是否在线的布尔值。

我们在 `updateOnlineStatus` 方法内部的 `if` 语句的下一个代码块中设置了 `onlineStatus` 变量：

```javascript
if( this.onlineStatus !== undefined && this.onlineStatus !== status.online )
```

如果在线状态没有改变，我们不需要更新用户。这个 `if` 语句询问我们的 `onlineStatus` 变量是否存在，并且是否与 `status` 参数的 `online` 属性不相同；如果是，我们需要更新屏幕。`status` 参数也用于创建 Notification，因此我们也需要更新那里的代码。在 `updateOnlineStatus` 方法的底部，我们更新了 `onlineStatus` 变量。

在这个代码块的底部，我们设置了监听器，用于监听来自主进程（`main.js`）中 `checkIsOnline` 方法的 IPC 调用：

```javascript
ipcRenderer.on('update-online-status', updateOnlineStatus )
```

这意味着 `ipcRenderer` 对象正在等待 `'update-online-status'` 事件，当该事件发生时，将调用 `updateOnlineStatus` 方法。

值得注意的是，我们注释掉了最后三行。我们将在本章的下一节中再次使用它们，但现在我们不需要它们。

现在在终端窗口中输入 `npm start` 来启动应用，看看这些更新是如何工作的。

## 仅使用主进程方法的优缺点

如您所见，在主进程中进行所有在线检测效果良好。我们能够避免“李鬼网络”效应，并让渲染进程知晓在线状态的任何变化。但这种方法存在一个问题：间隔时间。通常，永远每 10 秒运行一次间隔并不可取，但鉴于这是我们进行检测的唯一方式，时间间隔越短越好。而且，我们每次都会等待 10 秒才进行检查。如果我们延长检查之间的时间，就会增加错过在线状态变化的几率。

让我们尝试将渲染进程方案与主进程方案结合起来，以提供一个更好的在线检测解决方案。

## 组合方案

正如我们目前所见，尝试过的两种在线检测方法都存在一些问题。我们不能信任纯渲染进程解决方案，因为它无法阻止“李鬼网络”现象，即计算机可能连接到路由器，但该路由器并未连接到互联网的情况。纯主进程解决方案使用了计时器，这使得检测因检测事件之间的时间间隔而变得不可靠。因此，让我们组合这两种方法，以创建一个更优的解决方案。

我们新方案所需的大部分更改都发生在 `renderer.js` 文件中。首先，我们将在 `updateOnlineStatus` 方法下方添加一个新方法：

```
const checkOnlineStatus = () => {
  document.body.style.backgroundColor = 'white'
  document.getElementById('h2-checking').style.display = 'block'
  document.getElementById('h2-online').style.display = 'none'
  document.getElementById('h2-offline').style.display = 'none'
  ipcRenderer.send('check-online-status')
}
```

这个新方法做了两件事：它将 UI 状态更改为“检查中”状态（白色背景并显示文本“Checking…”），然后该方法向主进程发送一条`check-online-status`的 IPC 消息。

在新增的`checkOnlineStatus`方法下方，是我们在之前方案中注释掉的行。让我们取消注释并修改它们，使其看起来像这样：

```
window.addEventListener('online', checkOnlineStatus)
window.addEventListener('offline', checkOnlineStatus)
document.getElementById('checkStatusButton').addEventListener('click', checkOnlineStatus, false)
```

如您所见，我们更改了这些事件监听器的处理程序，使其使用新的`checkOnlineStatus`方法。这意味着对于每一个这些事件，我们将请求主进程检查状态，而不是直接更改状态。即使`window`的`online`或`offline`事件是准确的，此代码不是让渲染进程直接响应状态变化，而是通知主进程状态已发生变化，并允许它也运行检测，从而使主进程成为在线状态检测的核心。

最后，让我们在代码底部添加一个调用：

```
checkOnlineStatus()
```

通过添加此代码，我们在渲染进程启动时立即启动新的检测例程，从而消除了主进程检测中的任何时间间隙。

现在，我们回到`main.js`文件。这里的更改也同样简单。在文件底部，我们需要监听`check-online-status`的 IPC 调用：

```
ipcMain.on('check-online-status', checkIsOnline)
```

有了这个监听器，主进程触发`checkIsOnline`方法，该方法检测在线状态，然后通知任何正在监听`update-online-status`事件的应用程序部分。

运行`npm start`试一下，并确保将您的计算机切换为在线/离线状态，以查看检测的速度。

## 总结

我们在本章的目标是创建一个在线检测解决方案。我们添加了允许渲染进程使用`navigator.onLine`方法（Chromium 中可用）处理在线/离线检测的代码。然后，我们研究了使用 Node 模块`is-online`从主进程内部检测在线状态。最后，我们组合了这两种方法以创建更好的解决方案。在此过程中，我们希望能揭示出：评估 Electron 应用程序问题的解决方案时，开发者需要超越传统的前端或后端 Web 开发者角色，通过利用主进程和渲染进程来找到更好的解决方案，从而创造出更完整的结果。您可以利用您的 Node、HTML/CSS/JavaScript 知识和技能以及可用的开源项目来创建强大的 Electron 应用程序。
```