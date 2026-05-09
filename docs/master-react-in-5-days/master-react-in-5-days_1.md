# 1. 第一天：掌握使用 React 编写组件

本章作为我们的起点，将学习如何使用 JavaScript 库 React 创建组件。

React 是一个开源库，用于为 Web 应用创建交互式用户界面。通过使用 React，你可以构建可复用的组件，从而打造丰富且可扩展的用户界面。

在本章中，你将学习创建 React 组件的基础知识，并构建你的第一个组件。我们还将回顾 JSX 的基本原理（JSX 是用于创建 React 元素的一种语法），以及如何将其整合到我们的代码中。

通过创建简单的组件，你将扎实理解 React 的基础原则，并准备好将这些组件整合到更大的项目中。这种动手实践的方式将让你掌握 React 的基本要点，同时为参与更复杂的项目协作做好准备。

准备好开始了吗？我们出发吧！

## 为什么使用 React

React 是由 Facebook 创建的一个开源 JavaScript 库，用于构建复杂的用户界面。它因易于使用和在创建现代 Web 应用时的灵活性而广受欢迎。

以下是 React 易用且受欢迎的几个原因：

1. 可复用组件：React 建立在组件的概念之上，组件是可复用的代码块，可以组合起来构建复杂的用户界面。这种方法通过允许开发者从模块化构建块搭建应用，从而节省时间。

2. 虚拟 DOM：React 采用一种称为虚拟 DOM 的技术来提升用户界面性能。虚拟 DOM 是用户界面状态在内存中的一种表示。当用户与应用的用户界面交互时，React 会比较虚拟 DOM 的当前状态与之前的表示，并仅对发生变化的元素更新视图（即显示的内容）。这种方法比传统的用户界面更新方式更快，使 React 更高效、性能更优。

3. 庞大的社区与文档：React 拥有一个庞大的开发者社区，他们定期为该库做贡献。这意味着有大量资源可供学习 React，包括全面的文档、快速入门指南、代码示例和教学视频。丰富的资源使新开发者更容易学习 React，而本书就是其中的一部分。

4. 多平台支持：React 可用于开发 Web、移动端和桌面端应用。它还可以与其他库和框架集成，使其成为跨平台应用开发的多功能选择。

5. React Native：React Native 是一个框架，允许开发者使用 React 语法构建原生移动应用。这种方法使开发者能够使用与 Web 应用相同的源代码创建移动应用，从而降低成本并加速移动应用的开发。

6. 全面的生态系统：React 能与 Redux、GraphQL、Next.js、Gatsby、Material UI 等众多开发工具和库良好集成。这种集成使得创建具有高级功能和卓越性能的优质应用变得更加容易。

总之，React 的易用性和受欢迎程度源于其模块化、虚拟 DOM 方法、庞大的开发者社区以及跨平台应用开发的多功能性。能够创建可复用组件，结合与 React Native 的集成以及丰富的工具和库生态系统，使其成为寻求创建现代且可扩展 Web 应用的开发者的理想选择。



## React 虚拟 DOM

在 React 中，虚拟 DOM（文档对象模型）是实际 DOM（页面上显示元素的 HTML 表示）在内存中的一种表示形式。当对 React 组件进行更改时，React 首先会更新虚拟 DOM（它是真实 DOM 的虚拟表示），而不是直接更新实际 DOM。更新虚拟 DOM 比更新实际 DOM 要快得多，这就是使用它的好处所在。

更新虚拟 DOM 后，React 会执行一个称为“协调”的过程，在此过程中，它会将新的虚拟 DOM 与先前版本的虚拟 DOM 进行比较。此过程会确定需要对实际 DOM 进行的最少更改次数，以反映组件的修改（参见下一节中的示例）。

这种方法有几个优点。首先，它允许 React 优化更新实际 DOM 的过程，从而实现更快、更高效的更新。其次，它使开发人员能够独立于浏览器和底层 DOM 来编写组件，从而更容易创建在不同浏览器和设备上保持一致性的复杂用户界面。

### 步骤 1：创建虚拟 DOM

React 使用 JavaScript 代码中定义的组件创建一个虚拟树。每个组件描述了用户界面的某个部分应如何根据应用程序的状态进行显示。当状态发生变化时，React 会遍历组件并更新其虚拟表示，从而重新生成虚拟树。此步骤是为协调做准备，在协调过程中，React 会将新创建的虚拟树与旧虚拟树进行比较，以确定更改。

### 步骤 2：协调过程

React 中的协调是指 React 将代表用户界面当前状态的虚拟树与先前版本进行比较，以确定用户界面的哪些部分需要更新的过程。协调的目标是通过避免在每次更新时重新渲染整个元素树来优化性能。

以下是 React 中协调的一个简单示例：

假设我们有一个名为 `App` 的 React 组件，它显示一个计数器和一个用于每次点击将计数器加 1 的按钮。

以下示例中的代码将在后续章节中解释。这里的关键是理解协调过程是如何工作的。

*文件：App.js*

```
import React, { useState } from 'react';
function App() {
const [count, setCount] = useState(0);
const handleIncrement = () => {
setCount(count + 1);
};
return (

Counter: {count}
Increment

);
};
export default App;
```

现在，假设用户多次单击“Increment”按钮。每次点击，React 都会更新计数器的状态并触发协调过程来更新用户界面。

以下是协调过程中发生的事情：

1.  用户点击按钮，触发 `handleIncrement()` 函数。
2.  `handleIncrement()` 函数用新值更新计数器的状态。
3.  React 将代表用户界面当前状态的虚拟树与先前版本进行比较。
4.  React 通过比较虚拟树之间的差异来确定用户界面的哪些部分发生了变化。它识别出在第一次点击“Increment”按钮后，值 `0` 变成了 `1`。
5.  React 只更新实际 DOM 中发生更改的部分，而不是重新渲染整个元素树。

例如，假设计数器增加了 1，从 0 变为 1。更新前后的虚拟树如下所示：

*更新前*

```
 Counter: 0
Increment

```

*更新后*

```
 Counter: 1
Increment

```

在此示例中，React 注意到只有计数器值发生了更改（`0` 变为 `1`）。它将更新 DOM 的相关部分以反映此更改，而不会触及 DOM 的其他部分。

这就是 React 如何通过使用协调来仅更新用户界面中实际发生更改的部分，从而最大限度地减少昂贵的 DOM 操作次数，以此优化性能。

## 将应用程序分解为组件

将应用程序分解为组件（如 React 所建议的那样）是软件开发中的常见做法。这允许创建模块化结构，有利于代码维护、可重用性和理解性。

以下是将应用程序分解为组件的一个简单示例：

假设我们要构建一个显示待办任务列表的应用程序，每个任务都有一个复选框来指示任务是否完成。

第一步是将应用程序分为两个主要组件：一个父组件 `TaskList` 和一个子组件 `TaskItem`。

父组件 `TaskList` 将负责管理完整的待办任务列表。它将处理从数据源（例如，API 或数据库）检索列表数据、排序、过滤，并将它们传递给子组件 `TaskItem`（见图 1-1）。

![](img/611554_1_En_1_Fig1_HTML.png)

一个任务列表的示意图，包含 3 个标记为任务项的组件。

图 1-1

`TaskList` 和 `TaskItem` 组件

另一方面，子组件 `TaskItem` 将负责显示单个任务。它将显示任务名称和一个指示任务是否完成的复选框。此组件是可重用的，每次被父组件 `TaskList` 调用时都会显示一个任务项。

接下来，我们可以进一步将 `TaskList` 组件分解为子组件，例如 `TaskListHeader`（用于列表头部）、`TaskListFooter`（用于列表底部）或 `TaskListFilter`（用于管理列表中的过滤器）（见图 1-2）。

![](img/611554_1_En_1_Fig2_HTML.png)

一个任务列表的示意图，包含 3 个用于列表头部、过滤器和底部的子组件。

图 1-2

组件 `TaskList`、`TaskListHeader`、`TaskListFilter` 和 `TaskListFooter`

最后，我们还可以将 `TaskItem` 组件分解为子组件，例如 `TaskName`（用于显示任务名称）、`TaskCheckbox`（用于显示复选框）或 `TaskDueDate`（用于显示任务截止日期）（见图 1-3）。

![](img/611554_1_En_1_Fig3_HTML.png)

一个任务列表的示意图，包含 3 个用于显示任务名称、复选框和截止日期的子组件。

图 1-3

组件 `TaskItem`、`TaskName`、`TaskCheckbox` 和 `TaskDueDate`

通过将我们的应用程序分解为组件，我们创建了一个模块化结构，有利于代码的理解、维护和可重用性。此外，由于每个组件负责特定的任务，使得调试更容易，因为每个部分都可以单独管理。



## 创建第一个 React 应用程序

在应用程序中使用 React 最简单的方法是使用`create-react-app`命令，它会搭建起一个功能型 React 应用的最小架构。

使用`npm`命令安装`create-react-app`模块后，即可使用`create-react-app`命令。而`npm`命令在安装 Node.js 后便可使用。如果尚未安装 Node.js，请先进行安装。

准备工作就绪后，您可以在命令提示符中输入`npm install -g create-react-app`命令来安装`create-react-app`模块（见图 1-4）。

![终端标签页截图，显示编程代码：install g create-react-app npm warn deprecated。此版本的 tar 不再受支持。有 5 个包正在寻求资金支持。运行 npm fund 查看详情。](img/611554_1_En_1_Fig4_HTML.jpg)

图 1-4：安装`create-react-app`模块

模块安装完成后，即可使用`create-react-app`命令来创建 React 应用程序。

接下来，我们输入命令`create-react-app reactapp`。此命令将创建使用 React 运行的`reactapp`应用程序。

输入此命令后，应用程序将开始创建。由于应用程序运行所需的模块需要从互联网下载，创建过程会花费一些时间（见图 1-5）。

![npm 安装 React 窗口截图，显示编程代码。它创建一个新的 React 应用。它安装 react、react-dom、react-scripts 和 cra-template。](img/611554_1_En_1_Fig5_HTML.jpg)

图 1-5：正在创建 React 应用程序

然后，在`reactapp`应用程序创建完成后，您将看到如图 1-6 所示的界面。

![Cmd.exe 窗口截图，显示编程代码。文字内容为：启动测试运行器。npm run eject 会移除此工具并将构建依赖项、配置文件和脚本复制到应用目录中。如果这样做，将无法回退。cd reactapp。npm start。](img/611554_1_En_1_Fig6_HTML.jpg)

图 1-6：React 应用程序创建完成

应用程序创建完成后，只需在命令提示符中输入建议的命令：这些命令是`cd reactapp`，然后输入`npm start`。

`npm start`命令会启动一个基于 Node.js 的 HTTP 服务器，该服务器允许您在网页浏览器中查看 React 应用程序。启动的服务器监听 3000 端口的连接，如图 1-7 的命令提示符窗口所示。

![Windows PowerShell 截图，显示编程代码。提供了弃用警告。文字内容为：正在启动开发服务器，编译成功。您现在可以在浏览器中查看 reactapp。](img/611554_1_En_1_Fig7_HTML.jpg)

图 1-7：启动包含 React 应用程序的服务器

现在，我们使用 URL `http://localhost:3000`与服务器建立连接，如图 1-8 窗口所示。在您的网页浏览器中输入此 URL。

![React 应用程序窗口截图。主菜单有文件、编辑、历史、书签、工具和帮助。窗口有一个图标显示 React 应用。](img/611554_1_En_1_Fig8_HTML.jpg)

图 1-8：显示 URL `http://localhost:3000`

在网页浏览器中，您将看到我们使用`create-react-app`命令创建的`reactapp`应用程序。

`reactapp`应用程序是用 React 构建的，位于`reactapp`目录中。现在，让我们探索应用程序目录中的文件和子目录。

### 分析 React 应用程序的主要文件

之前显示的页面对应于位于应用程序`public`目录中的`index.html`页面（应用程序本身位于`reactapp`目录中）。

React 应用程序的其他主要文件位于应用程序的`src`目录中。在此目录中，您主要可以找到`index.js`和`App.js`文件：

- `index.js` 文件是在显示`index.html`页面时第一个被加载的文件。
- `App.js` 文件代表应用程序的`App`组件，它是全局组件。此文件从`index.js`文件加载。

在接下来的部分中，您将看到这两个文件的内容，首先从`index.js`文件开始。

### 步骤 1：`index.js` 文件的内容

让我们探索位于应用程序`src`目录中的`index.js`文件的内容。

*文件：`src/index.js`*

```
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
// 如果您想在应用中开始测量性能，可以传入一个函数
// 来记录结果（例如：reportWebVitals(console.log)）
// 或者发送到分析端点。了解更多：https://bit.ly/CRA-vitals
reportWebVitals();
```

让我们描述一下上面`index.js`文件中编写的代码。我们首先使用 JavaScript 的`import`语句将核心的 React 模块，即`React`和`ReactDOM`，导入到`index.js`文件中。

JavaScript 中的`import`语句用于从定义了一个或多个功能的目录或文件中导入它们。一旦这些功能被导入，它们就可以在导入它们的模块中访问。

`React`和`ReactDOM`模块位于`node_modules`目录中，该目录在使用`create-react-app`命令生成`reactapp`应用程序时自动创建：

- `React` 模块包含 React 库的代码。
- `ReactDOM` 模块专门用于在 HTML 页面中使用 React（React 也可以在原生移动应用程序中以 React Native 的名称使用）。

接下来，我们使用`import`语句从`App.js`文件中导入`App`组件：`import App from './App'`。我们可以看到`App`组件在`root.render()`方法的参数中的使用。`root.render()`方法用于指明将被插入到 id 为`root`的 HTML 元素中的 HTML 代码。

`App`组件在这里以`<App />`的形式编写，这是使用 React 编写组件的语法。这种编写风格称为 JSX，类似于 XML。请注意，我们编写 JSX 代码时没有用引号括起来（我们写`<App />`而不是`"<App />"`），因为我们在这里编写的不是字符串，而是代表 JSX 代码，它会在 React 程序执行期间被转换成 HTML 代码。

`index.js`文件的 JSX 代码中包含的`<React.StrictMode>`元素允许在发生错误时在 JavaScript 控制台中显示附加信息。您可以在 [`react.dev/reference/react/StrictMode`](https://react.dev/reference/react/StrictMode) 找到更多信息。

JavaScript 控制台通常通过按键盘上的 F12 键来显示。

id 为`root`的元素是通过指令`root = ReactDOM.createRoot(document.getElementById('root'))`获取的。如果您查看位于`public`目录中的`index.html`文件的内容，您会看到`index.html`页面中唯一的 HTML 代码是一个 id 为`root`的`<div>`元素（写作`<div id="root"></div>`）。调用`root.render()`方法时创建的 HTML 代码将被插入到这个`<div>`元素中。

让我们来看看`index.html`文件的内容。


好的，作为高级文档工程师和翻译员，我将严格遵循您的格式要求，将给定的英文文本翻译成中文。


