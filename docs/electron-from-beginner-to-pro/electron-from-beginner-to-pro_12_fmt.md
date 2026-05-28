# 4. BrowserWindow 基础

如前几章所述，渲染器进程是你的应用呈现的地方。渲染器进程使用 Chromium 来渲染用户界面。主进程通过创建`BrowserWindow`对象的实例来创建渲染器进程。

在本章中，我们将探讨创建`BrowserWindow`实例的基本选项，以及无框窗口和透明窗口类型。

## 开始入门

让我们花点时间更新一些节点，让这个`package.json`符合我们的项目需求。

1. 将 name 节点改为`"browser-window-sample"`。
2. 由于我们刚开始开发，将版本号改为`"0.0.1"`。如果你不熟悉语义化版本控制，版本号由三个元素组成：主版本号.次版本号.修订号。作为起始版本，我们将从`0.0.1`开始编号。
3. 在描述字段，我们可以使用类似`"一个用于演示 BrowserWindow 创建的示例 Electron 应用程序"`的内容。
4. 移除 repository 属性。如果你决定将项目放入仓库，可以稍后用正确的地址修改或重新添加此属性。
5. 关键词可以是`"Electron"、"BrowserWindow"、"sample"`。
6. `"author"`：此处填写你的名字。
7. 如果你想更改许可类型，可以通过此属性进行修改。默认设置为知识共享 1.0 通用许可。有许多其他选项可供选择；请选择最适合你需求的许可。

## 禁用 Chrome 开发者工具

在本章中，我们将反复启动和停止项目，以观察不同设置如何影响项目创建的窗口。我们还需要确保开发者工具处于关闭状态，以免干扰我们观察的内容。打开`main.js`文件，找到代码中让开发者工具显示的那一行，并将其注释掉，如下所示（注意高亮显示的代码）：

```javascript
// Open the DevTools.
// mainWindow.webContents.openDevTools()
```

既然排除了开发者工具的干扰，让我们看看默认代码在不启用开发者工具时创建的效果（图 4-1）。从终端应用程序中，导航到项目文件夹并运行以下命令：

![A437153_1_En_4_Fig1_HTML.jpg](img/A437153_1_En_4_Fig1_HTML.jpg)

图 4-1. 未启用 Chrome 开发者工具的入门级 Electron 窗口

```bash
npm start
```

请记住这条命令，因为本章中我们会多次用到它。

如你所见，这是一个简单的窗口，没什么特别之处。让我们回顾一下在`main.js`文件中`createWindow`方法里初始化这个窗口的代码：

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
  // mainWindow.webContents.openDevTools()
  // Emitted when the window is closed.
  mainWindow.on('closed', function () {
    // Dereference the window object, usually you would store windows
    // in an array if your app supports multi windows, this is the time
    // when you should delete the corresponding element.
    mainWindow = null
  })
}
```

当调用`createWindow`时，通过调用`new BrowserWindow`构造函数创建了`mainWindow`变量。构造函数接收一个参数，该参数是一个包含`width`和`height`属性的对象。

在该代码块的下方，我们对`mainWindow`调用了`loadURL`方法。`loadURL`方法所需的参数是通过 Node 的`url`模块创建的，这是一个有助于创建和格式化 URL 的实用模块：

```javascript
// and load the index.html of the app.
mainWindow.loadURL(url.format({
  pathname: path.join(__dirname, 'index.html'),
  protocol: 'file:',
  slashes: true
}))
```

`url`模块中的`format`方法允许你创建一个指向渲染进程将要渲染的文件的链接。请注意`format`方法参数中使用的属性。这是 Node 喜欢的 URL 创建方式：

* `pathname`：使用 Node 的`path`模块，通过连接路径的两个部分（`__dirname`，这是一个 Node 全局变量，以及要渲染的文件名）来创建一个字符串。
* `protocol`：要使用的加载协议。通常对于 Electron，设置为`'file:'`。请注意冒号的使用。
* `slashes`：将此属性设置为`true`会在协议后添加`'//'`，使其变成`'file:///'`，在这种情况下，正确使用了三个斜杠。

在为窗口加载文件之后，我们需要为窗口添加一个监听器，以便捕获`'closed'`事件，并按照桌面应用程序的最佳实践，清除`mainWindow`变量：

```javascript
// Emitted when the window is closed.
mainWindow.on('closed', function () {
  // Dereference the window object, usually you would store windows
  // in an array if your app supports multi windows, this is the time
  // when you should delete the corresponding element.
  mainWindow = null
})
```

## 更新代码以使用 ready-to-show 事件

我们要对代码进行的第一个更改是，建立一个最佳实践：在显示窗口之前，等待 BrowserWindow 的`ready-to-show`事件。Electron 的文档中推荐了这一最佳实践，但常常被忽略。像当前代码那样直接创建`BrowserWindow`时，渲染进程会立即启动并显示。但你显示的内容可能并未完全渲染。为避免这种情况，我们将监听`'ready-to-show'`事件，并调用 BrowserWindow 的`show()`方法来显示窗口。对`createWindow`方法进行以下更改：

```javascript
function createWindow () {
  // Create the browser window.
  mainWindow = new BrowserWindow({
    show: false,
    backgroundColor: '#FFF',
    width: 800,
    height: 600
  })
  // and load the index.html of the app.
  mainWindow.loadURL(url.format({
    pathname: path.join(__dirname, 'index.html'),
    protocol: 'file:',
    slashes: true
  }))
  // Open the DevTools.
  // mainWindow.webContents.openDevTools()
  // Wait for 'ready-to-show' to display our window
  mainWindow.once('ready-to-show', () => {
    mainWindow.show()
  })
  // Emitted when the window is closed.
  mainWindow.on('closed', function () {
    // Dereference the window object, usually you would store windows
    // in an array if your app supports multi windows, this is the time
    // when you should delete the corresponding element.
    mainWindow = null
  })
}
```

在此代码块的顶部，我们添加了设置为`false`的`show`属性，这会阻止创建的窗口显示。

下一个新增的属性是`backgroundColor`。这里的最佳实践是尽量匹配应用程序中使用的背景颜色，这样，如果窗口在内容渲染之前就显示了，窗口默认的背景颜色`'#FFF'`（白色）与应用程序背景颜色之间就不会出现闪烁。虽然此设置在`show`属性设置为`true`时同样有效，但通常是值得遵循的好做法。此属性仅接受十六进制颜色代码作为其值，不接受`rgb()`或`rgba()`定义的颜色。值得注意的是，该参数只接受十六进制值，不接受`rgb()`或`rgba()`形式的任何值。

在代码块稍后面的部分，我们添加了对`'ready-to-show'`事件的监听器。在当前代码中，该事件会很快触发，因为我们的示例中没有像真实应用程序那样加载大量代码和资源。我们还使用了 ES6 的新特性之一——胖箭头函数。如果你不熟悉这个特性，它提供了一种简写符号，用于让回调函数执行其功能。

在 ES5 中，我们可能会这样编写一个简单的乘法函数：

```javascript
var multiply = function (x,y) {
return x * y;
}
```

但在 ES6 中，使用新的箭头函数格式，我们可以这样写相同的函数：

```javascript
var multiply = (x, y) => { return x * y };
```

箭头函数示例让我们用更少的代码行数和大约一半的输入量实现了相同的结果。

现在我们已经建立了这些最佳实践，让我们来探索一下 `BrowserWindow` 的选项。

## `BrowserWindow` 选项参数

让我们在这里做一个实验，以便更深入地了解 `BrowserWindow` 的参数是如何工作的。如果尚未操作，请退出应用程序并删除参数对象，使那行代码看起来像这样：

```javascript
mainWindow = new BrowserWindow()
```

运行 `npm start` 命令，观察窗口如何显示（图 4-2）。

![A437153_1_En_4_Fig2_HTML.jpg](img/A437153_1_En_4_Fig2_HTML.jpg)

图 4-2。

使用 `'ready-to-show'` 事件打开的 Electron 启动窗口

如果看起来没有任何变化，那么你是对的。窗口在屏幕上居中显示，宽度为 800 像素，高度为 600 像素。如果拖动标题栏，窗口会移动。拖动窗口的任何边缘，你可以将其调整为任意大小。

这里想说明的几点是：

-   `BrowserWindow` 的选项参数不是必需的。

-   `BrowserWindow` 拥有默认设置，因此如果你没有在参数中输入像 `width` 和 `height` 这样的属性，窗口仍然会显示。

所有可用选项的列表可以在 Electron 文档中找到 < [`https://electron.atom.io/docs/api/browser-window/#class-browserwindow`](https://electron.atom.io/docs/api/browser-window/#class-browserwindow) >

在这种情况下，`width` 的默认值是 `800(px)`，`height` 的默认值是 `600(px)`。`BrowserWindow` 的文档列出了超过 40 个可选属性，并且都有默认值。我们继续查看一些我们可以访问的其他窗口属性。

### 基本窗口属性（`width`、`height`、`minWidth`、`minHeight`、`maxWidth`、`maxHeight`）

让我们更新代码，为 `BrowserWindow` 方法添加一个参数。

```javascript
// 创建浏览器窗口。
mainWindow = new BrowserWindow({
show: false,                   // 默认值：true
backgroundColor: "#FFF",       // 默认值：'#FFF'
width: 800,                    // 默认值：800
height: 600,                   // 默认值：600
minWidth: 800,                 // 默认值：0
maxWidth: 1024,                // 默认值：无限制
minHeight: 600,                // 默认值：0
maxHeight: 768,                // 默认值：无限制
resizable: true,               // 默认值：true
movable: true                  // 默认值：true
})
```

花点时间注意一下我们在代码注释中试图说明的内容。左侧是我们希望影响的窗口属性。右侧是说明每个属性默认值的注释。虽然这些注释不是必需的，但它们将有助于我们完成本章的学习。

现在，在终端中运行 `npm start`，看看这些额外的属性如何改变我们的窗口。无需给你截图，窗口的初始外观没有变化。虽然屏幕尺寸是 `800 x 600` 像素，但如果你尝试调整窗口大小，你会发现无法将其缩小到比当前更小，也无法放大到超过 `1024 x 768` 像素。

请注意，这些尺寸限制是针对用户的限制。一旦窗口创建完成，你可以使用 `BrowserWindow` 的方法（如 `setBounds(bounds)` 和 `setSize(width, height)`）来调整窗口大小。如果你决定调整窗口大小，应该查看 `setMinimumSize(width, height)` 和 `setMaximumSize(width, height)` 方法来应用新的尺寸限制。

### `center`、`x` 和 `y` 属性

你可能会注意到这段代码没有在选项参数中传递 `center` 属性。最佳实践建议，如果你的应用程序是单窗口应用，它最初应该出现在屏幕中央。由于我们的示例应用程序在屏幕中央加载，我们可以假设 `center` 的默认设置是 `true`，尽管当前文档中并未记录这个默认值。

另外，我们的代码中也没有出现 `x` 和 `y` 选项，它们控制窗口左上角出现的位置。这些选项的默认值是使窗口居中。也就是说，当你没有将 `x` 和 `y` 选项作为 `BrowserWindow` 选项参数的一部分传递时，Electron 会根据 `width` 和 `height` 属性以及屏幕尺寸进行计算，并设置 `x` 和 `y` 属性，使窗口居中。设置 `x` 和 `y` 选项实际上会将 `center` 选项变为 `false`。

`x` 和 `y` 选项是唯一需要同时使用的选项。这是什么意思？如果你传递了 `x` 选项，就必须同时传递 `y` 选项。传递 `y` 选项时也是如此，`x` 选项也必须同时传递。如果你单独传递其中任何一个选项，该选项将被忽略。

在本练习中，这些属性不会添加到我们的代码中。使用默认设置即可。

### `resizable` 和 `movable` 属性

让我们对代码再做一次修改，以便观察更改 `resizable` 和 `movable` 属性如何影响其他属性：

```javascript
// 创建浏览器窗口。
mainWindow = new BrowserWindow({
show: false,                  // 默认值：true
backgroundColor: '#FFF'       // 默认值：'#FFF'
width: 800,                   // 默认值：800
height: 600,                  // 默认值：600
minWidth: 800,                // 默认值：0
maxWidth: 1024,               // 默认值：无限制
minHeight: 600,               // 默认值：0
maxHeight: 768,               // 默认值：无限制
resizable: false,             // 默认值：true
movable: false                // 默认值：true
})
```

退出应用程序并再次运行 `npm start`，你会发将 `resizable` 属性设置为 `false` 会限制应用程序的任何大小调整。实际上，`minWidth`、`minHeight`、`maxWidth` 和 `maxHeight` 属性基本被忽略了。但这并不意味着如果你的窗口不可调整大小，就应该忽略这些属性。你可能需要打开和关闭 `resizable` 属性。设置最小和最大尺寸是一个好习惯。

现在尝试通过拖动标题栏来移动窗口。这个窗口将无法移动。这里的最佳实践是始终使用默认设置 `movable: true`，除非有令人信服的理由使其不可移动。大多数桌面应用程序允许用户决定应用程序窗口出现的位置。

`alwaysOnTop` 属性是另一个重要的设置。该属性的默认值是 `false`。将 `alwaysOnTop` 设置为 `true` 意味着，在应用程序运行期间，此窗口将位于应用程序及计算机中所有其他窗口之上。我们可以将 `alwaysOnTop` 添加到选项参数的末尾，并重置 `resizable` 和 `movable` 属性，使我们的代码如下所示：

```javascript
// 创建浏览器窗口。
mainWindow = new BrowserWindow({
show: false,                  // 默认值：true
backgroundColor: '#FFF'       // 默认值：'#FFF'
width: 800,                   // 默认值：800
height: 600,                  // 默认值：600
minWidth: 800,                // 默认值：0
maxWidth: 1024,               // 默认值：无限制
minHeight: 600,               // 默认值：0
maxHeight: 768,               // 默认值：无限制
resizable: true,              // 默认值：true
movable: true,                // 默认值：true
alwaysOnTop: true             // 默认值：false
})
```

退出应用程序并运行 `npm start` 来观察效果。如前所述，窗口将始终位于所有内容之上，甚至包括操作系统本身的窗口。再次强调，最佳实践是使用此属性的默认设置 `false`，除非有令人信服的理由需要阻止所有其他用户界面，从而惹恼用户。

### `title` 属性

你可能觉得 `title` 这样的属性很简单。没错，它确实简单，但它的工作方式可能和你想的不太一样，所以请留意。`title` 属性用于你的窗口标题栏。`Electron` 文档指出，`title` 属性和其他所有属性一样，其默认值为 “Electron”。但让我们来看看它实际是如何工作的。

在不向项目添加任何代码的情况下，运行 `npm start` 命令，观察标题栏中出现的文本（图 4-3）：

![A437153_1_En_4_Fig3_HTML.jpg](img/A437153_1_En_4_Fig3_HTML.jpg)

图 4-3. 窗口标题栏中显示的应用名称

看，就在这里：”Hello, World!“ 这是从哪儿来的？让我们一探究竟。退出应用，打开项目中的 `index.html` 文件。这就是我们指示 `BrowserWindow` 渲染的文件。在该文件的 `head` 元素中，你会看到 `title` 元素：

```html
<title>Hello World!</title>
```

所以，我们了解到，在渲染后的 HTML 文件的 `head` 元素中，`title` 元素内的文本将显示在应用的标题栏中。但让我们再深入挖掘一下。打开项目中的 `main.js` 文件，向 `BrowserWindow` 的参数对象添加 `title` 选项（确保将 `alwaysOnTop` 重置为 `false`）：

```javascript
// 创建浏览器窗口。
mainWindow = new BrowserWindow({
  show: false,                  // 默认值: true
  backgroundColor: '#FFF'       // 默认值: '#FFF'
  width: 800,                   // 默认值: 800
  height: 600,                  // 默认值: 600
  minWidth: 800,                // 默认值: 0
  maxWidth: 1024,               // 默认值: 无限制
  minHeight: 600,               // 默认值: 0
  maxHeight: 768,               // 默认值: 无限制
  resizable: true,              // 默认值: true
  movable: true,                // 默认值: true
  alwaysOnTop: false,           // 默认值: false
  title: "Goodbye, Moon?"       // 默认值: "Electron"
})
```

运行 `npm start` 命令，查看结果（图 4-4）。

![A437153_1_En_4_Fig4_HTML.jpg](img/A437153_1_En_4_Fig4_HTML.jpg)

图 4-4. 更新 `Electron` 窗口标题

等等，怎么回事？为什么我们的标题栏中没有看到 `"Goodbye, Moon?"`？你看，渲染进程渲染的 HTML 内容会覆盖可选的 `title` 参数。让我们来验证这一点。回到 `index.html` 文件，将 `title` 元素注释掉：

```html
<!-- <title>Hello World!</title> -->
```

现在运行 `npm start`，看看标题栏中显示什么（图 4-5）。

![A437153_1_En_4_Fig5_HTML.jpg](img/A437153_1_En_4_Fig5_HTML.jpg)

图 4-5. `Electron` 窗口标题已正确更新

我们的 `"Goodbye, Moon?"` 出现了。不错。让这个实验更进一步，将可选的 `title` 参数也注释掉。

```javascript
// title: "Goodbye, Moon?" // 默认值: "Electron"
```

现在，我们的代码中，`main.js` 文件里的 `title` 参数被注释了，`index.html` 文件里的 `title` 元素也被注释了，那么我们标题栏中应该会看到默认设置 `"Electron"`，对吗？运行 `npm start` 命令查看（图 4-6）：

![A437153_1_En_4_Fig6_HTML.jpg](img/A437153_1_En_4_Fig6_HTML.jpg)

图 4-6. 通过 `package.json` 值显示的 `Electron` 窗口标题

好吧，刚刚发生了什么？你看到的结果和我们一样吗？我们看到标题栏中显示的是 `"browser-window-sample"`，但你看到的可能有所不同。在撰写本文时，我们询问了 `Electron` 项目的贡献者这是否是设计如此，但尚未得到回复。毋庸置疑，如果你按照本章开头建议的方式修改了 `package.json` 中的属性，那么你可能会看到你设置在那里的文本。很奇怪，对吧？让我们通过删除 `package.json` 文件中的那一行来测试一下。通常，我们会让你注释掉那一行，但 JSON 中不允许注释。请记住，在这个实验之后要重新创建那一行。因此，在 `package.json` 文件中没有 `name` 属性的情况下，我们可以运行 `npm start` 命令，最终看到（图 4-7）：

![A437153_1_En_4_Fig7_HTML.jpg](img/A437153_1_En_4_Fig7_HTML.jpg)

图 4-7. `Electron` 窗口标题恢复

`"Electron"`！太好了！我们起初也感到困惑。但我们学到了一些东西，对吧？如果你在创建 `BrowserWindow` 实例时没有提供 `title` 参数，或者在你渲染的 HTML 文件中没有提供 `title`，你可能会得到一个你不想要的标题。（请确保在 `package.json` 文件中重新创建 `name` 这一行。）

关于 `title` 选项的最佳实践是，主动控制标题栏中显示的文本。你可以在主进程或渲染进程中进行此操作。根据你创建的应用类型，标题栏中显示的文本可能是动态变化的。你可能需要在标题文本的末尾或开头添加一个 `"*"`，以指示文件尚未保存。渲染进程加载的文件可能是一个动态加载其他文件、甚至导航到其他文件的模板。默认情况下确保 `title` 元素位于 HTML 文件中，在许多情况下可能有效，但如果没有效果，请考虑哪个进程适合管理标题栏中显示的文本。

要在 macOS 上动态更改标题，你可以调用 `mainWindow.setTitle('Goodbye, Moon');`，这将覆盖你的窗口标题（即使在 HTML 中已设置）。Windows（操作系统）则更棘手，它会保留默认标题（来自 HTML 或 `package.json`），直到用户与窗口交互（最大化/最小化/调整大小）。

## 其他窗口类型

虽然本章到目前为止我们创建的窗口通常是应用会使用的窗口类型，但我们还应提及另外两种窗口类型：无框窗口和透明窗口。

### 无边框窗口

无边框窗口是指没有窗口边框的窗口。这意味着窗口将不显示任何与浏览器窗口相关的边框或工具栏，仅显示所提供的 HTML 内容。让我们看看如何创建一个无边框窗口。

可以通过使用 `frame` 选项并将其设置为 `false` 来创建无边框窗口。将此选项添加到我们的 `BrowserWindow` 代码底部，如下所示：

```javascript
// 创建浏览器窗口。
mainWindow = new BrowserWindow({
show: false,                  // 默认值：true
backgroundColor: '#FFF'       // 默认值：'#FFF'
width: 800,                   // 默认值：800
height: 600,                  // 默认值：600
minWidth: 800,                // 默认值：0
maxWidth: 1024,               // 默认值：无限制
minHeight: 600,               // 默认值：0
maxHeight: 768,               // 默认值：无限制
resizable: true,              // 默认值：true
movable: true,                // 默认值：true
alwaysOnTop: false            // 默认值：false
title: '再见，月亮？',        // 默认值："Electron"
frame: false                  // 默认值：true
})
```

现在，我们可以运行 `npm start` 命令并查看一个无边框窗口（图 4-8）。

![A437153_1_En_4_Fig8_HTML.jpg](img/A437153_1_En_4_Fig8_HTML.jpg)

图 4-8. 我们的 Electron 应用程序在无边框窗口中

这就是一个无边框、光秃秃的窗口。没有边框，没有标题栏，没有工具栏。只有光秃秃的窗口。但我们需要审视一下那些我们看不到却缺失的东西。如果你在 macOS 上运行，首先可能注意到的是左上角常规的窗口控制键不见了。就是那个红、黄、绿按钮构成的交通灯。缺少这些控件，你就无法用鼠标关闭这个窗口。说到鼠标，试着移动这个窗口。你做不到。因为没有标题栏可供拖拽。某些情况下，这种行为可能是理想的。但有时我们可能希望窗口看起来无边框，同时仍能赋予用户对窗口的常规控制，因此我们必须确保在需要时能够恢复这些功能。

要在 macOS 上获得带有窗口控制键的无边框窗口，我们必须以另一种方式创建无边框窗口。要达到期望的效果，我们根本不用 `frame` 选项，而是需要使用 `titleBarStyle` 选项。`titleBarStyle` 的默认选项是 `'default'`，但我们想要使用 `'hidden'` 或 `'hidden-inset'` 选项。注释掉包含 `frame` 选项的那行代码，然后添加以下代码：

```javascript
// 创建浏览器窗口。
mainWindow = new BrowserWindow({
show: false,                  // 默认值：true
backgroundColor: '#FFF'       // 默认值：'#FFF'
width: 800,                   // 默认值：800
height: 600,                  // 默认值：600
minWidth: 800,                // 默认值：0
maxWidth: 1024,               // 默认值：无限制
minHeight: 600,               // 默认值：0
maxHeight: 768,               // 默认值：无限制
resizable: true,              // 默认值：true
movable: true,                // 默认值：true
alwaysOnTop: false,           // 默认值：false
title: '再见，月亮？',        // 默认值："Electron"
// frame: false,              // 默认值：true
titleBarStyle: 'hidden'       // 默认值：'default'
})
```

运行 `npm start` 命令并查看效果（图 4-9）。

![A437153_1_En_4_Fig9_HTML.jpg](img/A437153_1_En_4_Fig9_HTML.jpg)

图 4-9. 带有窗口控制键的无边框窗口中的 Electron 应用程序

这里我们看到窗口控制键显示出来了，但正如 `'hidden'` 选项所暗示的那样，标题栏并不可见。`titleBarStyle` 的另一个选项是 `'hidden-inset'`。我们可以更改代码，看看那个窗口是如何显示的。如果应用程序仍在运行，请退出它，对代码进行如下更改，然后运行 `npm start` 命令：

```javascript
titleBarStyle: 'hidden-inset' // 默认值：'default'
```

这个变化很细微（图 4-10）。与 `'hidden'` 设置相比，控制键略微嵌入到了窗口中。根据你的目的选择相应的选项。注意：此属性对 Windows 操作系统无效。

![A437153_1_En_4_Fig10_HTML.jpg](img/A437153_1_En_4_Fig10_HTML.jpg)

图 4-10. 在嵌入模式下添加了窗口控制键的无边框窗口中的 Electron 应用程序

现在，我们需要考虑如何恢复移动无边框窗口的能力。对于这个问题，我们需要依赖一些 CSS。如果我们想让整个窗口可以移动，只需对正在渲染的 HTML 的 `body` 应用一个样式即可。如果应用程序仍在运行，请退出它，打开 `index.html`，并对 `body` 元素进行如下更改：

```css
body {
  -webkit-app-region: drag;
}
```

运行 `npm start` 命令并测试我们的应用程序。

这里不需要给你看截图，但我们应该讨论一下这个更改带来的效果。使用鼠标在窗口顶部区域的任意位置按住并拖拽窗口。没错！我们可以移动窗口了。但让我们在窗口底部区域尝试同样的操作。不行。这是怎么回事？

由于我们将 CSS 修复应用到了 `body` 元素上，只有该元素会触发拖拽，但 `body` 元素的大小受到其内容的限制。退出应用程序，以便我们对 CSS 进行修改，从而看清实际情况：

```css
body {
  border: 1px solid red;
  -webkit-app-region: drag;
}
```

当我们运行 `npm start` 命令时，会看到窗口顶部内容周围有一个红色框。现在我们可以看清哪里可以拖拽窗口，哪里不行。这是因为 `body` 元素的边界受到其包含内容的约束。因此，这种技术可能不是重新创建此功能的最佳方式。我们还需要考虑 `body` 元素内部可能应用的按钮元素会发生什么情况。CSS 会覆盖按钮行为，导致按钮失效。那选择文本呢？不行，那也不管用。

从这个实验我们学到了什么？移动无边框窗口的最佳实践是在窗口顶部提供一个可以拖拽的元素。用户期望的是这种行为，而不是在窗口任意位置点击按住。

请注意，如果你将窗口属性 `movable` 设置为 `false`，它将覆盖我们在 `body` 上设置的 CSS 属性并阻止拖拽。

### 透明窗口

我们可以探索的另一种窗口类型是透明窗口。这种窗口正如你所料：你可以看到窗口底部的任何东西。在我们探索如何制作透明窗口之前，请注意以下警告：你可能会发现你的应用程序“丢失”了。在 100% 透明度下，你是看不见它的。这可能会让人迷失方向，所以不要惊慌。如果你感到困惑，请返回终端窗口，使用 `control-c` 键盘组合键来停止应用程序。

让我们对我们的 `main.js` 文件进行一些更改，以实现透明窗口：

# 5. 添加自定义菜单

菜单同样是传统 Web 应用从未能触及的功能。应用菜单一直是浏览器的菜单。如果用户在页面上访问上下文菜单，会出现默认的浏览器上下文菜单。Web 应用无法更改这两者中的任何一个。然而，Electron 让你能够完全控制创建应用级菜单和上下文菜单。

我们将探讨如何创建应用级菜单和上下文菜单。Electron 使用 `Menu` 和 `MenuItem` 模块协同工作，为你的应用程序创建自定义菜单。

## 开始

让我们克隆一份新的 Electron 快速入门示例。

```
git clone https://github.com/electron/electron-quick-start custom-menu-demo
```

接下来，将你的当前目录更改为 `electron-quick-start`。

```
cd custom-menu-demo
```

现在，我们需要安装依赖项：

```
npm install
```

最后，使用以下命令重置 Git：

```
git init
```

你可能已经注意到，我们之前的 Electron 示例已经包含了一个标准的应用程序菜单。事实上，它是一个功能强大的菜单系统，定义了许多标准功能（图 5-1）。

![A437153_1_En_5_Fig1_HTML.jpg](img/A437153_1_En_5_Fig1_HTML.jpg)

图 5-1. 默认的 Electron 菜单

但如果我们希望在应用程序中拥有自定义菜单，那么整个菜单的创建必须由开发者来定义。所以，让我们开始构建我们的基本应用程序菜单。图 5-2 展示了在 macOS 上我们最终的菜单结构。

![A437153_1_En_5_Fig2_HTML.gif](img/A437153_1_En_5_Fig2_HTML.gif)

图 5-2. 菜单层级结构图

现在，应用程序菜单仅在主进程中可用，所以让我们在编辑器中打开 `main.js` 文件。在我们现有的常量中，我们将为 `Menu` 模块再定义一个：

```
const Menu = electron.Menu
```

然后，一旦我们的应用程序准备就绪，我们就可以附加我们的菜单。在 `main.js` 中找到这个函数：

```
app.on('ready', createWindow)
```

并将其替换为：

```
app.on('ready', function () {
const menu = Menu.buildFromTemplate(template)
Menu.setApplicationMenu(menu)
createWindow()
})
```

`Menu` 模块提供的一个方法是可以从模板创建菜单对象。Electron 允许我们创建一个菜单模板，并让它为我们正确地生成菜单对象，而不是逐个添加菜单项。一旦我们创建了菜单对象，我们就可以替换 Electron shell 提供的默认应用程序菜单。

> **注意**
>
> 如果你在目前状态下运行应用程序，将会遇到一个错误，因为我们尚未定义 `template`。

## 菜单模板

让我们开始创建我们的菜单模板。对于任何像样的应用程序，你都会有一个相当长的模板，所以我们将分步骤构建模板，以确保格式正确。

在我们定义了 `mainWindow` 变量之后，添加这个代码块，用于创建一个简单的菜单，它包含两个顶级菜单，每个菜单有一个菜单项：

```
let template = [{
label: '菜单 1',
submenu: [{
label: '菜单项 1'
}]
}, {
label: '菜单 2',
submenu: [{
label: '另一个菜单项'
}, {
label: '又一个菜单项'
}]
}]
```

## 总结

在本章中，我们探讨了 `BrowserWindow` 创建的基本选项：`show`、`width`、`height`、`minWidth`、`maxWidth`、`minHeight`、`maxHeight`、`resizable`、`movable` 和 `alwaysOnTop`。我们还探讨了两种窗口类型：无框窗口和透明窗口。我们在此获得的知识将有助于我们进入后续章节的学习。

## 透明窗口

运行 `npm start` 命令，准备好惊叹吧（图 4-11）。

![A437153_1_En_4_Fig11_HTML.jpg](img/A437153_1_En_4_Fig11_HTML.jpg)

图 4-11. 启用了透明度的 Electron 窗口

等等。这可不是一个透明窗口，它看起来完全就是一个无框窗口。看来仅仅将 `transparent` 选项设置为 `true` 还不够。让我们再修改一个选项——`backgroundColor` 选项，看看会得到什么效果。具体来说，我们将注释掉这个选项：

![A437153_1_En_4_Fig12_HTML.jpg](img/A437153_1_En_4_Fig12_HTML.jpg)

图 4-12. 正确启用透明度的 Electron 窗口

```
mainWindow = new BrowserWindow({
show: false,                  // 默认值: true
// backgroundColor: '#FFF'    // 默认值: '#FFF'
width: 800,                   // 默认值: 800
height: 600,                  // 默认值: 600
minWidth: 800,                // 默认值: 0
maxWidth: 1024,               // 默认值: 无限制
minHeight: 600,               // 默认值: 0
maxHeight: 768,               // 默认值: 无限制
resizable: true,              // 默认值: true
movable: true,                // 默认值: true
alwaysOnTop: false            // 默认值: false
frame: false                  //  默认值: true
//  titleBarStyle: 'hidden'   // 默认值: 'default'
transparent: true             // 默认值: false
})
```

没错，这就像样多了。取决于你屏幕上的内容，你几乎看不到 `index.html` 的文本。我们已经创建了一个透明窗口，但我们也需要了解这种窗口的限制。将 `frame` 选项设置为 `false` 后，你将面临所有典型无框窗口的限制：没有标题栏，没有工具栏，并且不进行修改的话窗口将无法移动。除此之外，你可能还会发现调整透明窗口的大小几乎是不可能的。你怎么调？因为你看不到窗口的边缘。请注意：将 `reset` 选项设置为 `true` 可能会使透明窗口失效。有关在不同平台上创建透明窗口的更多限制和信息，请参阅 Electron 的文档。另外请注意，在 Windows 上，此属性会导致整个窗口及其内容消失，从而使应用程序无法使用。

使用透明窗口时请务必负责任。你肯定不希望应用程序的用户认为你在耍花招；但是你可以在 `<html>` 或 `<body>` 标签上设置一个 `rgba()` 背景色，来获得一个半透明窗口，这样既能提供背景，又能让你看到下面的内容。

## 初始窗口配置

```
mainWindow = new BrowserWindow({
show: false,                   // 默认值：true
backgroundColor: '#FFF'        // 默认值：'#FFF'
width: 800,                    // 默认值：800
height: 600,                   // 默认值：600
minWidth: 800,                 // 默认值：0
maxWidth: 1024,                // 默认值：无限制
minHeight: 600,                // 默认值：0
maxHeight: 768,                // 默认值：无限制
resizable: true,               // 默认值：true
movable: true,                 // 默认值：true
alwaysOnTop: false             // 默认值：false
frame: false,                  // 默认值：true
// title: '再见，月亮？',      // 默认值：'default'
transparent: true              // 默认值：false
})
```

菜单模板是一个对象数组。每个对象将定义一个将在应用程序菜单栏中显示的单独菜单。要定义要显示的文本，我们将其值赋给 `label` 属性。在这个代码示例中，我们定义了两个菜单：`菜单 1` 和 `菜单 2`。

要定义菜单项——即用户选择该菜单时显示的元素——我们将 `submenu` 属性设置为一个菜单对象数组。对于 `菜单 1`，我们只定义了一个标签为 `菜单项 1` 的菜单项。对于第二个菜单 `菜单 2`，我们将定义两个菜单项：`另一个菜单项` 和 `又一个菜单项`。

## 在测试菜单之前

我们需要为 `macOS` 系统做一个特殊调整。

### `macOS` 的应用程序菜单

忽略系统级的 `Apple` 菜单，在 `macOS` 上，应用程序菜单的第一个菜单项是应用程序的名称。目前，这个菜单标记为 `Electron`，因为这是我们正在使用的根应用程序。一旦我们构建好应用程序准备分发，这个标签将反映我们实际的应用程序名称。

这个应用程序菜单用于放置应用程序的偏好设置菜单、隐藏应用程序或其他应用程序的功能以及退出菜单。如果我们简单定义菜单模板而不考虑这个特殊菜单，就会出现问题。我们的第一个菜单定义将无法正确显示。主菜单标签不会显示，但菜单项会被插入到应用程序菜单下。

为了解决这个问题，如果我们在 `macOS` 上运行，我们需要将我们的菜单向后移动一个位置。在 `main.js` 文件的 `template` 定义之后，我们可以添加以下代码，以便在 `macOS` 系统上偏移我们的模板：

```
if (process.platform === 'darwin') {
const name = electron.app.getName()
template.unshift({
label: name,
submenu: [{
label: '退出',
accelerator: 'Command+Q',
click: function () {
app.quit()
}
}]
})
}
```