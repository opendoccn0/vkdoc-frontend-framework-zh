# 14. 使用 Spectron 进行测试

“测试很难。”

这句话你可能以前就听过。经验丰富的开发者在他们的职业生涯中已经听过很多次了。无论是单元测试还是端到端测试，多年来，其在众多开发者中的流行度似乎总是起伏不定。但测试一直都很重要。能够以自动化方式测试应用程序，对个人开发者与企业团队来说都是一笔无价的财富。

既然你已经读到了本章，我们假设你已经认定对 Electron 应用程序进行测试是个好主意。我们同意这一点。而且，看起来 Electron 团队的开发者也同意，因为专为 Electron 设计的测试工具 Spectron 就是为了帮助 Electron 开发者进行测试而创建的。Spectron 为开发者提供了一种实用的方式来加载他们的应用程序，并测试你对 Electron API 以及自己代码的实现。Spectron 拥有强大的 API，允许开发者测试所创建窗口的属性、`webContents` 对象，以及你想用 Electron API 来测试应用程序的任何其他内容。

正如我们在前几章所述，我们专注于提供 Electron 的代码示例；因此在本章中，我们将不讨论对 Web 标准应用程序（即在渲染进程中运行的代码）的测试。我们假设你会在 Electron 外部对自己的代码进行单元测试，这种做法是可取的（拥有更多自动化测试总是件好事）。本章将重点介绍测试主进程，然后添加一些简单的代码到我们的渲染进程中，作为渲染进程到主进程测试的示例。

在本章中，我们将设置 Spectron，并使用 Mocha 和 Chai 对 Electron API 的元素以及自定义方法运行几个简单的测试。我们将使用 Spectron 作为测试运行器，即控制我们测试的库。Mocha 是测试框架，它为我们提供了定义测试结构的库，我们将用它来进行测试。你会看到名为 `describe`、`beforeEach` 和 `it` 的方法，它们是 Mocha 的基本方法。Chai 是我们在 Mocha 的 `it` 方法内部使用的断言库，是我们测试的核心部分。Chia 通过验证我们正在测试的条件来辅助我们。在进行这个练习的过程中，你会看到这三个库是如何协同工作的。

## 开始入门

与每个示例一样，我们使用 Electron 快速启动示例。我们将使用 `git clone` 在一个新文件夹中创建快速启动示例的新副本，在此示例中文件夹名为 `spectron-test-example`。首先，打开终端并导航到你想要放置代码的文件夹。

```
git clone https://github.com/electron/electron-quick-start spectron-test-example
```

接下来，将活动目录切换到新目录：

```
cd spectron-test-example
```

现在，我们需要安装依赖项：

```
npm install
```

最后，使用以下命令重置 Git：

```
git init
```

现在我们需要安装 Spectron，这个测试工具将允许我们在 Electron 项目上运行测试。我们将使用 `--save-dev` 设置，把 Spectron 作为开发依赖安装到我们的项目中。在终端中输入以下命令并按回车：

```
npm install --save-dev spectron
```

Spectron 非常灵活，它允许你使用任意数量的测试框架来运行测试。在本章中，我们将添加 Mocha 和 Chai。根据 [`https://mochajs.org/`](https://mochajs.org/) 上 Mocha 网站的描述，Mocha 是“一个运行在 Node.js 和浏览器中的、功能丰富的 JavaScript 测试框架。”我们咨询过许多 Node 开发者，他们都将 Mocha 推荐为行业标准。如果你过去做过一些测试，你可能已经全局安装了 Mocha。我们将通过在终端应用程序中运行以下命令，将 Mocha 作为开发依赖安装到项目中：

```
npm install --save-dev mocha
```

如果你愿意，你也可以选择使用以下命令全局安装 Mocha：

```
npm install -g mocha
```

Chai 是一个断言库，一个用于验证测试中关于 Node 和浏览器正确的假设是否正确的工具。在测试中，断言看起来像 `expect(1).toEqual(1)`，只不过你看到的第一个数字 1 处，测试会提供一个应用程序的条件，然后连同期望的条件（第二个数字 1）。在条件之间，这里是 `toEqual`，是一个表述对这些条件进行测试的短语。Chai 让开发者能够更轻松地测试他们的代码，并且有三种不同的断言风格：`expect`、`should` 和 `assert`。这些风格使得 Chai 对开发者来说非常灵活。在我们的测试中，我们将使用 `expect`，稍后你会看到。使用以下命令将 Chai 作为开发依赖安装到项目中：

```
npm install --save-dev chai
```

现在你已经安装好了示例项目，在你的终端应用程序中输入 `npm start`，以确保应用程序能按预期加载和运行。

让我们花点时间来修改这个 `package.json` 文件，通过更新一些节点使其符合我们的要求。

1. 将 name 节点改为 `spectron-test-example`。
2. 将版本号改为 `0.0.1`，因为我们才刚刚开始。
3. 在描述中，我们使用类似“一个用于演示使用 Spectron 进行测试的示例 Electron 应用程序”这样的内容。
4. 移除 repository 节点。如果你决定将结果放入仓库，可以稍后使用正确的地址重新添加此节点。
5. 关键词可以是 “Electron,” “Spectron,” “Testing,” “Mocha,” “Chai”。
6. `author`：这里填上你的名字。
7. 我们将 `license` 节点改为 `MIT`。

既然我们已经打开了 `package.json`，让我们添加另一个重要的元素来帮助我们运行测试。在 `scripts` 部分，像下面这样在 `package.json` 文件中添加 `test` 行：

```
"scripts": {
"start": "electron .",
"test": "mocha"
},
```

这是一行非常简单的代码，用于调用 Mocha，Mocha 将运行我们的测试。我们通过在终端应用程序中输入 `npm test` 来调用此脚本。当然，你可以直接在终端中输入 `mocha` 得到相同的结果，但在这里强制要求创建一个脚本项是因为，通常测试需要的步骤不止是调用 Mocha 这么简单。

我们还没有准备好运行测试脚本，但在继续之前，现在最好再次运行 `npm start` 命令，以确保我们的应用程序能够正常启动并工作。

## 添加测试文件

现在我们已经设置好了应用程序，让我们来设置测试。当你以这种方式调用 Mocha 时，Mocha 期望在当前工作文件夹中找到默认名为 `test.js` 的测试文件。在项目的根目录下添加一个新文件，并将其命名为 `test.js`。在你自己的项目中，你可以把这个文件移动到另一个文件夹，但如果这样做，你需要修改 `package.json` 文件中的 `test` 脚本以反映这一变化。例如，如果你将测试文件移到一个名为 `testing` 的文件夹中，则需要将脚本改为 `mocha /testing/test.js`。



在`"test.js"`文件中添加以下代码：
```
const electron = require('electron')
const Application = require('spectron').Application
const expect = require('chai').expect
describe('SPECTRON EXAMPLE', function() {
this.timeout(10000)
global.app = null
before(() => {
app = new Application({
path: electron,
args: ['.'],
})
return app.start()
.then(() => {
app.client.waitUntilWindowLoaded()
app.browserWindow.show()
return app
})
})
after(() => {
if(app && app.isRunning()) {
return app.stop()
}
})})
```

在文件顶部，我们引入了测试所需的模块。首先，创建了一个`electron`变量。然后，添加了`Spectron`的`Application`模块，它允许我们创建到应用程序的链接。当使用`Application`变量创建测试应用程序时，我们使用`electron`变量来设置 Electron 安装路径（位于`node_modules`文件夹内）。下一行创建了`expect`变量，从`Chai`中获得了`expect`风格的支持。

剩下的代码是使用`describe`、`before`和`after`控制测试的典型测试样板。`describe`函数是测试的主要结构。运行测试时，测试标题`'SPECTRON EXAMPLE'`会作为视觉提示出现在终端中。在`describe`内部，首先为`Mocha`和`Spectron`创建一个`timeout`变量，设置它们等待测试运行的时间。我们将此变量设置为`10000`（10 秒）。将来测试应用程序时，如果应用程序从互联网加载大量数据，可能需要将此时间调高。接下来，创建一个名为`app`的全局变量，它在`beforeEach`方法内部创建，并在整个测试中使用。使用之前添加的`Application`模块创建应用程序。注意传递给`Application`的参数中的`path`属性。在`before`底部的`args`属性中，运行`app.start`来启动应用程序。这意味着在任何测试运行之前，我们启动应用程序。这就是所谓的“启动”应用程序。

在`after`方法中，我们测试应用程序是否存在以及是否仍在运行，如果是，则停止它。这被称为“拆除”应用程序。

从经验角度来看，理解这对我们的意义很重要。运行测试时，我们会看到应用程序窗口快速打开然后关闭。我们运行的测试非常快，因此应用程序只会出现一瞬间。

关于此代码，有两个极其重要的事项需要记住。首先，注意`before`方法中的结构。它使用`Promise`来运行`app.start`过程。在整个测试中，我们都会使用这种语法。其次，注意我们在`before`和`after`方法中使用了箭头语法`() =>`。这种现代 JavaScript 语法有助于为代码提供更简单的作用域。但是，请看`describe`方法，它没有使用箭头函数，而是使用了匿名函数。这是为什么？因为`Spectron`中有一个 bug 会导致测试失败。所以，请记住这一点，避免浪费大量时间。

现在我们已经设置好了结构，让我们添加一个实际的测试。在`describe`方法内部，`after`方法下方和外部，添加以下代码：

```
it('should open a window', () => {
return app.client.waitUntilWindowLoaded()
.getWindowCount()
.then( count => {
expect(count).to.equal(1)
})
})
```

这里我们测试应用程序是否打开了一个窗口。如果你还记得基于`electron-quick-start`的早期示例，打开窗口是第一件事。注意标题“should open a window”。与`describe`方法中的标题结合，它应该读起来像一个句子：“SPECTRON EXAMPLE”“should open a window”。这是标准的测试实践，在看到测试运行时会更清晰。

注意`it`方法内部的结构。由于我们在构建`Promise`链，第一行以`return`开头。这里使用`Spectron` API 的`app.client.waitUntilWindowLoaded`方法来等待应用程序加载完成再开始测试。当然，`app`是我们之前在`before`方法中创建的`Application`实例。`app.client`是对`Application`实例的`client`属性的引用，它是`WebDriverIO`的一个实例——一个允许开发者控制浏览器和移动应用程序的优秀库。最后，`waitUntilWindowLoaded`如其名：等待窗口加载。这是一个有用的最佳实践，可以避免测试在应用程序完全加载之前运行。

在下一行，调用了`getWindowCount`方法，该方法返回一个`Promise`，这个`Promise`在`then`方法的代码中被捕获。然后使用`Chai`提供的`expect`风格进行实际测试。注意`expect`链的语法。`Chai`的语法使测试更简单易懂，读起来像句子：“Expect (the count) to equal 1”。明白了吗？

在运行测试之前，请注意我们尚未修改应用程序代码。我们知道应用程序可以运行，因为我们使用`npm start`命令设置并测试过它。我们需要修改应用程序代码，但目前已经准备好运行测试了。在终端中输入以下命令：

```
npm test
```

图 14-1 显示了终端中的测试结果。

![A437153_1_En_14_Fig1_HTML.jpg](img/A437153_1_En_14_Fig1_HTML.jpg)

图 14-1。

我们的第一个通过的测试

再次注意，结果在终端中的显示方式像句子一样可读。绿色的勾号和最终的“1 passing (2s)”绿色结果表示我们成功通过了单个测试。

我们应该让测试失败以观察失败结果。在`expect`行中，将 1 改为 2，如下所示：

```
expect(count).to.equal(2);
```

现在，再次运行`npm test`，你应该会看到如图 14-2 所示的结果（可能需要向上滚动才能看到）。注意输出的结构如何变化，提供了测试失败原因的信息。

![A437153_1_En_14_Fig2_HTML.jpg](img/A437153_1_En_14_Fig2_HTML.jpg)

图 14-2。

我们的第一个测试没有通过！

“AssertionError: expected 1 to equal 2” 与测试语法“Expect (the count) to equal 2”相匹配。明白这一切是如何结合在一起的了吗？

Windows 用户请注意：运行测试时，应用程序上方可能会出现一个额外的终端窗口。这虽然烦人，但并无害处。Electron 或 Spectron 似乎存在一个 bug，已有相关问题被提出。希望本书出版时此 bug 已被修复。

## 使用 Spectron 的 browserWindow API

现在我们已经测试了应用程序窗口的存在，并让它失败了，请恢复代码，使测试通过，然后添加更多测试。

```
expect(count).to.equal(1)
```

在我们第一个测试下方添加以下测试。这里添加了第一个测试，以提醒你通过测试时它应该是什么样子：



```
it('should open a working window', () => {
return app.client.waitUntilWindowLoaded()
.browserWindow.isVisible()
.then(res => {
expect(res).to.be.true
})
.browserWindow.isFocused()
.then(res => {
expect(res).to.be.true
})
.browserWindow.isMinimized()
.then(res => {
expect(res).to.be.false
})
.browserWindow.isDevToolsOpened()
.then(res => {
expect(res).to.be.false
})
})
```

我们的 `“should open a working window”` 测试确保我们创建的窗口是可见的、获得焦点的、未最小化的，并且开发者工具未打开。我们来看看它是如何工作的。首先，我们再次通过 Spectron 的 `app.client.waitUntilWindowLoaded` 调用等待应用程序窗口加载完成。之后，我们链式调用了多个 `browserWindow` API 来获取一些信息。首先，我们调用返回一个 Promise 的 `browserWindow.isVisible`，在该 Promise 中我们运行测试。接下来，我们调用 `browserWindow.isFocused` 来评估窗口是否获得焦点。接着，调用 `browserWindow.isMinimized` 来测试窗口在启动时是否已最小化。最后，我们使用 `browser.isDevToolsOpened` 来确保开发者工具未打开。巧合的是，这是一个非常实用的测试，因为你可能会在将代码提交到仓库之前运行这些测试。它可以防止你提交会显示开发者工具的代码。

让我们运行测试并在终端应用程序中查看输出。保存测试文件并运行 `npm test` 命令（图 14-3）。

![A437153_1_En_14_Fig3_HTML.jpg](img/A437153_1_En_14_Fig3_HTML.jpg)

*图 14-3. 第二个测试通过了*

太棒了！你已经通过了两个测试。但是，有时测试会让你变得多疑。我们真的通过了这些测试吗？让我们在代码中添加一些 `console` 调用，这样我们就可以在终端窗口中看到它们，从而缓解我们的压力：

```
it('should open a working window', () => {
return app.client.waitUntilWindowLoaded()
.browserWindow.isVisible()
.then(res => {
console.log('visible:', res)
expect(res).to.be.true
})
.browserWindow.isFocused()
.then(res => {
console.log('focused:', res)
expect(res).to.be.true
})
.browserWindow.isMinimized()
.then(res => {
console.log('minimized:', res)
expect(res).to.be.false
})
.browserWindow.isDevToolsOpened()
.then(res => {
console.log('devTools:', res)
expect(res).to.be.false
})
})
```

如你所见，我们记录了每次调用收到的结果（`res` 变量，“res” 代表响应）。当我们运行 `npm test` 命令时，我们应该能在终端窗口中看到这些输出。输出应该类似于图 14-4 所示。

![A437153_1_En_14_Fig4_HTML.jpg](img/A437153_1_En_14_Fig4_HTML.jpg)

*图 14-4. 第二个测试通过并带有日志消息*

很好。现在你知道了如何使用 console 命令来辅助调试测试。在我们开始下一个任务（测试 `browserWindow` 的大小）之前，你可能希望移除或注释掉这些 console 调用。

另一个可能绊倒你的重要注意事项。打开项目根目录下的 `main.js` 文件，取消注释（去掉该行前面的两个斜杠）以下行并打开开发者工具。

```
mainWindow.webContents.openDevTools()
```

现在，再次运行 `npm test` 命令，看看会发生什么。图 14-5 中没有太多信息能让你理解是什么导致测试失败。基本上，Spectron（`https://github.com/electron/spectron/issues/174`）中有一个错误，当开发者工具打开时，该错误会导致测试抛出错误。

![A437153_1_En_14_Fig5_HTML.jpg](img/A437153_1_En_14_Fig5_HTML.jpg)

*图 14-5. 开发者工具打开时测试失败*

由于像这样的端到端测试应该使用生产级代码进行，你永远不应该在开发者工具打开的情况下进行测试。所以，希望如果你遇到这个问题，你能记住我们的提示。

## 测试 `browserWindow` 的大小

另一个实用的测试是测试我们打开的窗口的属性。你的应用程序可能会打开一个窗口，该窗口会根据计算机屏幕大小动态设置其大小。如果是这样，你将需要对其进行测试。在下面的简化测试中，我们将检查窗口的边界，即窗口的 left、top、width 和 height，以测试它们是否符合预期。

快速查看你的 `main.js` 文件。在 `createWindow` 方法中，你会看到以下行：

```
mainWindow = new BrowserWindow({width: 800, height: 600})
```

从这一行我们可以看出我们的窗口大小是 800×600 像素。在你的 `test.js` 文件中，在 `describe` 方法内上一个测试的代码底部添加以下测试。

```
it('should open a window to correct size', () => {
return app.client.waitUntilWindowLoaded()
.browserWindow.getBounds()
.then(res => {
console.log('bounds:', res)
expect(res.width).to.equal(800)
expect(res.height).to.equal(600)
})})
```

同样，我们以应用最佳实践开始，即使用 `waitUntilWindowLoad` 等待窗口加载。窗口加载后，`browserWindow.getBounds` API 调用会获取边界对象。该行中的 `browserWindow` 部分代表 Application 实例的 `browserWindow` 属性，它是对已创建的窗口对象的引用。`getBounds()` 方法通过 Promise 返回一个对象，我们再次在 `then()` 方法中捕获它。然后，在测试宽度和高度之前，我们通过 console 记录结果，接着测试这些值。让我们再次运行 `npm test` 命令，看看我们的测试是否通过（图 14-6）。

![A437153_1_En_14_Fig6_HTML.jpg](img/A437153_1_En_14_Fig6_HTML.jpg)

*图 14-6. 第三个测试通过，日志语句显示了边界对象*

注意我们为终端中列出的结果添加的 console log 命令的输出：`bounds: { height: 600, width: 800, x: 560, y: 278 }`。我们添加这行代码是为了揭示从 `browserWindow.getBounds` API 调用返回的边界对象。它有四个属性：`x` 和 `y` 代表窗口左上角的位置，`width` 和 `height` 代表窗口的宽度和高度。这些属性可以在我们的测试中以多种方式使用。

## 测试渲染进程中的交互

测试我们的应用程序，特别是项目中在渲染进程中运行的部分，是我们示例的下一部分。在你自己的 Electron 应用程序中，你将使用 HTML、CSS 和 JavaScript 创建一个应用程序。我们的示例基于 `electron-starter` 项目，它只是一个功能不多的 HTML 文件，因此没有太多可测试的内容。

### 让示例具有交互性

让我们从更新 HTML 开始。在项目根目录下，打开 `index.html` 文件，并在 `body` 标签底部添加一个按钮，如下所示。

```
Hello World!

We are using Node.js document.write(process.versions.node),
Chromium document.write(process.versions.chrome),
and Electron document.write(process.versions.electron).
Get Foobar

```

已添加一个带有 `id` 为 `“foobarButton”` 的简单按钮。它还显示标签 `“Get Foobar.”`。接下来，我们需要让这个按钮执行一些操作。打开 `renderer.js` 文件并添加以下代码：

```
const ipcRenderer = require('electron').ipcRenderer
const foobarButton = document.getElementById('foobarButton')
foobarButton.addEventListener('click', () => {
ipcRenderer.send('foobar', ['hello'])
})
ipcRenderer.on('barfoo', (event, args) => {
foobarButton.innerText = args
})
```


好的，作为高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


让我们仔细审查这段代码。首先，我们添加了 Electron 的进程间通信（IPC）模块，它允许渲染进程和主进程相互通信。你可以在本书的前面章节中找到更多关于 IPC 工作原理的信息。接下来，我们识别出 id 为“foobarButton”的按钮，并将其保存为变量 `foobarButton`。在下一部分中，我们为按钮添加了一个点击事件监听器，该监听器使用 IPC 的 `send` 方法向主进程发送一个名为“foobar”的事件，并在参数数组中附带字符串“hello”。最后，我们为“barfoo”事件创建了一个 IPC 监听器。该事件期望从主进程接收一个事件和一个参数。我们使用参数字符串来更改按钮的文本。

所以，总结一下，我们添加了一个按钮，当点击时，它会向主进程发送一条“hello”消息，然后等待主进程发回消息，我们用它来更改按钮的标签。花点时间运行 `npm start` 命令，确保你不会收到错误，并且布局如图 14-7 所示。

![A437153_1_En_14_Fig7_HTML.jpg](img/A437153_1_En_14_Fig7_HTML.jpg)

图 14-7. 我们的新按钮正确渲染

现在，让我们向主进程添加代码，使其真正工作。打开项目根目录下的 `main.js` 文件，并在文件顶部附近，特别是创建 `electron` 常量之后，添加以下行：

```
const { ipcMain } = electron
```

就像我们在 `renderer.js` 文件中创建的 `ipcRenderer` 实例一样，`ipcMain` 让我们能够访问 IPC，从而可以与渲染进程发送和接收事件。我们将在需要放置在 `main.js` 文件底部的下一段代码中使用它：

```
ipcMain.on('foobar', (event, args) => {
event.sender.send('barfoo', args[0] + '!')
})
```

这段代码在 `ipcMain` 实例上创建了一个事件监听器，监听来自渲染进程的“foobar”事件，即点击“foobarButton”时发送的事件。监听器接收一个事件和参数。如果你还记得我们之前在 `renderer.js` 文件中放置的代码，参数位于一个数组中。我们使用收到的事件作为引用，将消息“barfoo”和参数数组中的第一个元素一起发送回去。捕获事件非常重要，不应被忽视。虽然你可以保留对你创建的窗口的引用（就像我们使用的 electron-starter 代码创建了 `mainWindow` 变量一样）并调用 `window.webContents.send`，但最佳实践是确保你正在响应正确的窗口。考虑一下你是否想从多个窗口发送“foobar”事件。捕获并使用来自该窗口的事件，并用该事件与特定的“发送者”进行通信，意味着只有那个窗口会收到响应。

现在，在我们为这个交互构建测试之前，我们应该运行 `npm start` 命令，以确保我们编写的代码能正常运行。运行代码，点击按钮，你应该会看到按钮标签发生了变化（图 14-8）。

![A437153_1_En_14_Fig8_HTML.jpg](img/A437153_1_En_14_Fig8_HTML.jpg)

图 14-8. 点击按钮后，按钮标签变为“hello!”

很好，现在让我们为我们的新功能构建一个测试。打开 `test.js` 文件，并将以下代码添加到 `describe` 的底部，紧接在最后一个测试之后：

```
it('should call foobar', () => {
return app.client.waitUntilWindowLoaded()
.then(() => {
return app.client.getText('#foobarButton')
})
.then(text => {
expect(text).to.equal('Get Foobar')
console.log(text)
return app.client.click('#foobarButton')
})
.then(() => {
return app.client.getText('#foobarButton')
})
.then(text => {
console.log(text)
expect(text).to.equal('hello')
})
})
```

现在，这段代码需要仔细审查，因为它与之前的测试略有不同。在这个测试中，我们将多个 Promise 链式连接在一起。注意在每个 `then` 方法内部，都有一个 `return`？这是因为我们希望代码能继续执行到下一个 `then()`。让我们逐步分析这段代码并解释发生的事情。

我们从 `app.client.waitUntilWindowLoaded` 调用开始，它返回一个 Promise。我们捕获该 Promise，然后返回 `app.client.getText` WebDriverIO API 调用，以获取 id 为“foobarButton”的元素（名称前面的“#”表示我们正在请求 id）。WebDriverIO 是我们用来控制浏览器并帮助获取浏览器显示信息的库，它可以使用 CSS 类名以及 id 属性作为标识符，因此你不必为你计划交互的所有元素都添加 id。`getText` 方法返回一个 Promise，我们捕获它，然后测试返回的文本是否为“Get Foobar”（我们也将其记录到控制台）。接下来，我们返回来自 `click` 方法的 Promise。当我们传递 id 给 `click` 方法时，WebDriverIO 将模拟对该 id 匹配的元素的点击操作。我们捕获 `click` 方法的结果，然后再次 `getText` 获取“foobarButton”的文本，并在最终的 `then` 中测试我们发送的消息，即字符串“hello”，是否被返回。

现在我们已经理解了测试代码，让我们运行 `npm test` 命令并获取测试结果。你会在图 14-9 中注意到我们看到了控制台日志“Get Foobar”和“hello”，因此我们捕获了按钮标签，但等等。我们的新测试是如何失败的？我们发送了“hello”，但接收到的却是“hello!”？没错。我们骗了你。我们没有提到我们的代码在返回字符串之前对其进行了修改。

![A437153_1_En_14_Fig9_HTML.jpg](img/A437153_1_En_14_Fig9_HTML.jpg)

图 14-9. 我们的最终测试失败，因为“hello!”不等于“hello”。

看一下 `main.js` 文件中的这一行代码：

```
event.sender.send('barfoo', args[0] + '!')
```

看到我们在发送的字符串末尾添加了一个感叹号吗？让我们通过在测试的这一行中添加一个感叹号来解决这个问题：

```
expect(text).to.equal('hello!')
```

你还应该移除 `console.log` 调用以使我们的输出更整洁。现在你应该看到所有测试都通过了（图 14-10）。

![A437153_1_En_14_Fig10_HTML.jpg](img/A437153_1_En_14_Fig10_HTML.jpg)

图 14-10. 我们所有的测试都通过了！

## 总结

在本章中，我们安装了 Spectron、Mocha 和 Chai 来测试我们的 Electron 应用程序。我们在 `package.json` 中添加了两个新脚本，以便我们可以构建和测试应用程序。我们在第一个测试中使用了 Spectron API 来测试应用程序是否创建了一个窗口，在第二个测试中检查窗口是否按预期工作，在第三个测试中检查窗口大小。然后，我们学习了如何通过使用 Spectron 设置环境变量，然后在主进程中检查该变量，来访问主进程中的自定义函数。

我们希望本章能在多方面对您有所帮助。您是否对为 Electron 应用程序设置测试感到更加得心应手了？使用 Spectron API 结合 Mocha 和 Chai 来测试 Electron 应用程序相当直接，对吗？也许现在你会说，“测试很有趣！”

