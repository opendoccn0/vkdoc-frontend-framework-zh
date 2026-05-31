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


## 第 2 步：`index.html` 文件的内容

以下是应用程序 `public` 目录下 `index.html` 文件的内容，我们已突出显示了 `<div>` 元素：

*文件：`public/index.html`*

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta
      name="description"
      content="Web site created using create-react-app"
    />
    <title>React App</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
    <!--
      This HTML file is a template.
      If you open it directly in the browser, you will see an empty page.

      You can add webfonts, meta tags, or analytics to this file.
      The build step will place the bundled scripts into the <body> tag.

      To begin the development, run `npm start` or `yarn start`.
      To create a production bundle, use `npm run build` or `yarn build`.
    -->
  </body>
</html>
```

## 第 3 步：`App.js` 文件的内容

现在，让我们查看一下 `App.js` 文件的内容，该文件对应着 `App` 组件。这个组件随后会以 JSX 中的 `<App />` 形式被使用（详见 `src/index.js`）。

*App 组件（文件 `src/App.js`）*

```
import logo from './logo.svg';
import './App.css';

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>
          Edit <code>src/App.js</code> and save to reload.
        </p>
        <a
          className="App-link"
          href="https://reactjs.org"
          target="_blank"
          rel="noopener noreferrer"
        >
          Learn React
        </a>
      </header>
    </div>
  );
}

export default App;
```

我们来描述一下前述 `App` 组件的内容。它对应一个返回 JSX 代码的 `App()` 函数。当 `App` 组件被渲染时，这些 JSX 代码会被转换为 HTML 代码。`App()` 函数在模块末尾被导出，这使得其他使用它的模块（尤其是在前面看到的 `index.js` 中）可以访问它。

这里我们可以看到，一个 React 组件就是一个简单的 JavaScript 函数，它返回在组件显示时将会被渲染的 JSX 代码。

现在，我们简要解释一下 React 中的 JSX 语法。由于这是 React 中一个非常重要的主题，下一章也将完全致力于此。

## React 中的 JSX 语法

React 中的 JSX 语法允许你以一种熟悉且富有表现力的方式，通过结合 JavaScript 和 HTML 来编写 UI 元素。这使得在 React 中创建 UI 变得更简单、更易读。

术语 JSX 代表 JavaScript 和 XML。这里使用的 XML 元素可以是使用 XML 语法编写的传统 HTML 元素，也可以是我们自己创建的 React 组件。

在 JSX 中，你可以像编写 HTML 代码一样编写 UI 元素，但你也可以在这些元素中嵌入 JavaScript 代码。这意味着你可以创建自定义组件、管理应用逻辑和状态、以及使用 JavaScript 与数据交互，同时使用熟悉的语法来构建你的 UI。

以下是一个 React 中 JSX 的示例：

*文件：`App.js`*

```
import React from "react";

function App() {
  const name = "John Doe";
  const greeting = <h1>Hi, {name}!</h1>;

  return (
    <div>
      {greeting}
      <p>This is an example of JSX code in React.</p>
      <button onClick={() => alert('Clicked!')}>Click</button>
    </div>
  );
};

export default App;
```

在这个例子中，我们有一个函数式组件 `App`，它使用 JSX 定义了用户界面的结构，这里对应于函数返回的 `<div>` 元素。我们还使用 JavaScript 变量（例如 `name`）来动态生成用户界面中的内容。JSX 代码中使用的 JavaScript 变量用花括号（如 `{name}`）括起来，以指示这是我们想要计算的 JavaScript 语句。

然后，JSX 代码会被转换为纯 JavaScript 代码，以便在浏览器中执行。这意味着 JSX 代码最终被解释为创建 UI 元素的 React 函数调用。

JSX 代码在 React 生态系统中被广泛使用，因为它提供了一种便捷且简洁的方式来创建用户界面，同时利用 JavaScript 的强大功能来管理应用逻辑和状态。

JSX 代码包括前面展示的传统 HTML 元素，但也可能涉及 React 组件。现在，让我们看看如何按照此模式创建自己的 React 组件。

## 创建第一个 React 组件

我们想要创建一个 `Counter` 组件，该组件能够每秒自动显示一个递增的计数器。该组件将以 `<Counter />` 的形式被使用。我们将逐步学习如何创建这个组件。

`App.js` 文件被修改为显示 `Counter` 组件，该组件以 JSX 中的 `<Counter />` 形式被使用。`Counter` 组件将在 `Counter.js` 文件中定义，该文件与 `App.js` 文件位于相同的 `src` 目录下。

以下是 `App.js` 和 `Counter.js` 文件的描述：

*App 组件（文件 `src/App.js`）*

```
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";

function App() {
  return (
    <div className="App">
      <Counter />
    </div>
  );
}

export default App;
```

*Counter 组件（文件 `src/Counter.js`）*

```
function Counter() {
  var count = 0;

  return (
    <>
      <p>The counter is set to: {count}</p>
    </>
  )
}

export default Counter;
```

我们可以对 `Counter` 组件的代码进行两个（重要的）观察：

*   我们使用了一个空元素 `<>`，没有在其中指定任何标签。这个元素以 `</>` 结尾，它允许我们在其中分组一个或多个 HTML 元素或 React 组件。提供的（作为函数返回值的）JSX 代码必须是格式良好的，这意味着它应该有一个包裹其他元素的根元素。我们本来可以使用 `<div>` 作为根元素，但这会产生一个不必要的、不需要存在的 `<div>` 元素。使用 `<>` 的好处是，这个元素不会被插入到 DOM 树中，这与 `＜div＞` 不同，如果使用后者，它会被插入。

*   我们使用了花括号 `{}` 表示法，这里用于将 `count` 变量的值显示为 `{count}`。React 使用这种表示法在返回的 JSX 代码中编写 JavaScript 表达式。这里，我们使用 `{count}` 来获取 `count` 变量的值，但我们也可以使用 `{count+10}`，因为 `count+10` 也是一个 JavaScript 表达式。

让我们也修改一下 `App.css` 文件，该文件包含了应用中定义的样式。我们将现有行替换为以下内容：

*应用样式（文件 `src/App.css`）*

```
body {
  margin:10px;
}
```

在 HTML 页面周围指定了 10px 的外边距，以确保显示的文本不会太靠近窗口边缘。

新的页面将直接在浏览器中通过 URL `http://localhost:3000` 显示。在窗口下方（按 F12 键），会显示控制台，允许您查看由我们程序中的 `console.log()` 显示的文本，以及任何信息或错误消息（见图 1-9）。

![](img/611554_1_En_1_Fig9_HTML.jpg)

一张 React 应用窗口的截图。计数器设置为 0。Components, Profiler, Network, Style Editor, Performance, Memory, Storage, Accessibility, 和 Application。选项列在 Debugger 标签下。

**图 1-9** `Counter` 组件的显示

控制台中显示了一条有用的提示，建议下载 React DevTools 工具，它允许您在显示的页面上可视化 React 组件。

让我们点击控制台中提供的链接，并在使用的浏览器中安装此工具。



### 第一步：安装 React DevTools

React 使用一组特定工具（称为 React DevTools）来协助开发 React 应用程序。

一旦安装了 React DevTools（点击控制台中显示的先前链接即可安装），控制台窗口将多出两个标签页（`Components` 和 `Profiler` 标签页）（见图 1-10）。

![](img/611554_1_En_1_Fig10_HTML.jpg)

React 应用窗口截图。计数器设置为 0。显示了 Components、Profiler、Network、Style Editor、Performance、Memory、Storage、Accessibility 和 Application 等选项，均列在 Debugger 标签页下。

图 1-10

使用 React DevTools

让我们从列表中选择 `Components` 标签页。将显示应用程序中使用的 React 组件的描述。可以在那里找到 `App` 和 `Counter` 的组件层级结构。这在应用程序调试期间特别有用（见图 1-11）。

![](img/611554_1_En_1_Fig11_HTML.jpg)

React 应用窗口截图。计数器设置为 0。Component 标签页被高亮显示。底部屏幕显示了一些编程代码。

图 1-11

React DevTools 中组件的显示

让我们继续编写程序。现在我们需要增加显示的计数器，它当前仍为 0。为此，我们将使用 JavaScript 的 `setInterval()` 函数。

在下面的例子中，我们要编写的代码可能并非在了解 React 内部工作原理后直接写出的那种代码。然而，我们采取的循序渐进的方法将帮助我们逐步探索并理解 React 的工作方式。

### 第二步：使用 setInterval() 增加计数器

JavaScript 的 `setInterval(callback, timeout)` 函数允许我们按固定时间间隔触发一个进程。要执行的进程在作为参数传递给该函数的 `callback` 函数中指定。除非调用 `clearInterval()` 函数来停止重复的进程，否则该进程会每隔 `timeout` 毫秒执行一次。

*使用 `setInterval()` 增加计数器（文件 `src/Counter.js`）*

```
function Counter() {
  var count = 0;
  setInterval(function() {
    count++;
    console.log("count =", count);
  }, 1000);
  return (
    <div>
      The counter is set to: {count}
    </div>
  )
}
export default Counter;
```

让我们在浏览器中运行这个程序，并显示控制台窗口以查看计数器的值。该计数器值也通过表达式 `{count}` 显示在 HTML 页面上（见图 1-12）。

![](img/611554_1_En_1_Fig12_HTML.jpg)

React 应用窗口截图。计数器设置为 0。Console 标签页被高亮显示。底部屏幕显示 Count = 1, Count = 2, Count = 3, Count = 4, 以及 Count = 5。

图 1-12

增加计数器

控制台中每一行都显示两次，因此控制台中每行右侧显示数字 2。这是由于使用了 React 的严格模式，即在 `index.js` 文件中使用了 `<React.StrictMode>` 标签。要停止使用此严格模式，只需移除 `index.js` 文件中包裹 `<App/>` 标签的 `<React.StrictMode>` 标签。

我们在 `index.js` 文件中移除 `<React.StrictMode>` 标签，文件内容如下：

*文件 `src/index.js`*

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
// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals();
```

现在让我们观察浏览器窗口和控制台中显示的值。我们可以看到计数器的值在控制台中递增，但浏览器窗口中的显示仍为 0。

这很正常。要在显示的页面中更改 `count` 变量的值，必须将 `count` 变量定义为一个响应式变量。组件渲染后，只有响应式变量才能在显示中被修改。

为此，React 使用了一个称为“状态（state）”的概念。组件中的状态代表了该组件中定义的响应式变量集合。

要在组件中定义响应式变量，我们使用 React 中定义的 `useState()` 方法。现在让我们看看如何在组件中使用 `useState()` 方法。



### 第三步：在组件中使用 `useState()` 方法

`useState()` 方法允许我们定义一个响应式变量。响应式变量用于在 HTML 页面中显示某个值，并且由于该变量是响应式的，后续可以在显示过程中对其进行修改。

在程序中修改响应式变量的值将自动更新其显示内容。请注意，如果变量不是响应式的，更改其值并不会影响显示内容。

当组件中的响应式变量被修改时，整个组件会重新渲染。从修改响应式变量到重新渲染组件之间的延迟由 React 管理，虽然延迟非常短，但并非瞬间完成。

显示过程中响应式变量的修改是在我们之前提到的协调（reconciliation）过程中进行的。

用于定义响应式变量的 `useState()` 方法被称为“钩子”。我们稍后会看到 React 还定义了其他在我们的程序中很有用的钩子。

要在组件中使用 `useState()` 方法，只需从 React 定义的 `"react"` 模块中导入它即可。`useState()` 方法确实是由标准的 `"react"` 模块导出的，并且可以在组件中使用。

*使用 `useState()` 方法（文件 `src/Counter.js`）*

```
import { useState } from "react";
function Counter() {
const [count, setCount] = useState(0);
setInterval(function() {
setCount(count+1);
console.log("count =", count);
}, 1000);
return (

计数器设置为：{count}

)
}
export default Counter;
```

现在让我们解释一下前面的代码：

`import` 语句用于访问定义在 `"react"` 模块中的 `useState()` 方法。

`useState(initValue)` 方法用于定义一个初始值为 `initValue` 的响应式变量。`useState()` 方法返回一个包含两个值的数组：

-   第一个值对应响应式变量的名称。在这个例子中，响应式变量将被命名为 `count`，其初始值将是 `useState(0)` 调用参数中指定的值，即 `0`。
-   第二个值对应响应式变量的更新函数。该更新函数将被命名为 `setCount()`。因此，我们将使用这个更新函数，而绝不要使用像 `count = count + 1` 这样的简单赋值，这无法在 React 中正常工作。这就是为什么即使 `"count"` 变量增加了，之前的显示也没有变化的原因。

总而言之，`"count"` 变量是只读的。它只能通过 `setCount(newValue)` 函数进行修改。这使得 React 能够更新显示的组件，而直接更新 `"count"` 变量则无法实现这一点。

请注意，在编写 `[count, setCount] = useState(0)` 这条语句时，这其实是 JavaScript 的一种简写方式（称为数组解构）。这种简写是表达以下三行指令的一种更简洁的方式：

如果不使用数组解构来处理 `useState()`，你也可以编写如下代码：

*等同于 `const [count, setCount] = useState(0);`*

```
const stateCount = useState(0);
const count = stateCount[0];
const setCount = stateCount[1];
```

显然，使用 JavaScript 允许的数组解构比上面几行代码更简单、更快捷。

变量名（此处的 `count`）和更新函数名（此处的 `setCount`）是任意的，由开发者选择。通常的惯例是将更新函数命名为 `"set"` 后跟响应式变量的名称。

再次注意，现在 `"count"` 变量的递增是通过 `setCount(count+1)` 执行的。如果你写成 `count++`（或 `count=count+1`），它仍然不会生效，因为显示组件的更新将不会执行。

让我们看看在浏览器窗口和控制台中得到的结果（图 1-13）。

![](img/611554_1_En_1_Fig13_HTML.jpg)

React 应用窗口截图。计数器设置为 0。控制台选项卡高亮显示。底部屏幕显示 Count = 0、Count = 1 和 Count = 2。

**图 1-13** 使用 `useState()`

一段时间后，观察到显示出现故障，这也可以从控制台中 `"count"` 变量值的重复显示看出来。

实际上，`setCount()` 函数更新了响应式变量，从而触发了 `Counter` 组件的重新显示。

每次修改响应式变量 `"count"` 时，`Counter` 组件都会更新，并且 `Counter()` 函数会再次执行。这导致了通过执行 `setInterval()` 指令启动一个新的计时器。

结果，`setInterval()` 函数再次被执行，导致计数器同时被多次显示。在响应式变量 `"count"` 被更新之前，应该清除由 `setInterval()` 设置的计时器。该计时器将在下一次组件显示时重新启动。

React 提供了一种在组件初始化结束时（首次显示）或每次更新前后（后续显示，即组件的响应式变量被修改时）执行处理的方法。我们使用 `useEffect()` 方法（React 定义的新钩子）来实现这一点。接下来，让我们看看如何在我们的示例中使用 `useEffect()`。



### 第四步：在组件中使用 `useEffect()` 方法

React 定义的 `useEffect(callback)` 方法允许你将一组指令组合在一起，在组件的每次显示时执行：

-   要么在首次显示时
-   要么在后续更新时，即当 `useState()` 定义的反应变量被修改时

需要在每次组件更新时执行的操作，在作为 `useEffect()` 参数的回调函数中指定。

此外，`useEffect()` 方法允许在每次显示之前（即组件更新之前）执行一个操作。这正是我们这里感兴趣的，因为我们需要在更新 HTML 页面中的计数器之前清除计时器。

要在每次组件更新之前执行一个操作，只需要让 `useEffect()` 方法返回一个回调函数。`useEffect()` 返回的回调函数中指定的操作将在每次组件更新之前执行。

让我们使用 `useEffect()` 方法在每次计数器显示之前清除计时器。

*使用 `useEffect()` 方法（文件 `src/Counter.js`）*

```
import { useState, useEffect } from "react";
function Counter() {
const [count, setCount] = useState(0);
useEffect(function() {
var timer = setInterval(function() {
setCount(count+1);
console.log("count =", count);
}, 1000);
// 如果 useEffect() 返回一个函数，
// 它允许在每次组件更新之前执行一个操作
return function() {
clearInterval(timer);
}
});
return (

计数器设置为: {count}

)
}
export default Counter;
```

让我们解释一下之前的代码行：

`useEffect()` 方法从 `"react"` 模块中导入，使其可以在组件中使用。

我们将 `setInterval()` 方法嵌入到 `useEffect(callback)` 方法的回调函数中。我们获取 `setInterval()` 返回的计时器值，以便在 `clearInterval(timer)` 函数调用中使用这个计时器参数。

请注意，`clearInterval()` 函数是在 `useEffect()` 返回的回调函数中使用的。这确保了计时器在组件更新之前被清除。在随后的组件更新中，计时器将被重新激活。

让我们验证计数器现在是否正常工作（参见图 1-14）。

![](img/611554_1_En_1_Fig14_HTML.jpg)

React 应用窗口截图。计数器设置为 0。控制台选项卡被高亮显示。底部屏幕显示 Count = 0, Count = 1, Count = 2, Count = 3, Count = 4, Count = 5, Count = 6, Count = 7, Count = 8, 以及 Count = 9。

**图 1-14** 使用 `useEffect()`

计数器逐渐递增。但是，页面上显示的值（此处为 10）与控制台中显示的值（此处为 9）之间存在差异。这是因为使用 `setCount(value)` 语句更新反应变量 `"count"` 不是立即的，而是异步的。

我们可以通过在 `useEffect()` 函数内连续两次更新 `"count"` 的值来验证这一点。

*在 `useEffect()` 中双重递增 `"count"`（文件 `src/Counter.js`）*

```
import { useState, useEffect } from "react";
function Counter() {
const [count, setCount] = useState(0);
useEffect(function() {
var timer = setInterval(function() {
setCount(count+1);  // 第一次递增
setCount(count+1);  // 第二次递增
console.log("count =", count);
}, 1000);
// 如果 useEffect() 返回一个函数，
// 它允许在每次组件更新之前执行一个操作
return function() {
clearInterval(timer);
}
});
return (

计数器设置为: {count}

)
}
export default Counter;
```

人们可能期望计数器每秒递增 2。然而，如图 1-15 所示，计数器只递增了 1。

![](img/611554_1_En_1_Fig15_HTML.jpg)

React 应用窗口截图。计数器设置为 0。控制台选项卡被高亮显示。底部屏幕显示 Count = 0, Count = 1, Count = 2, Count = 3, Count = 4, 以及 Count = 5。

**图 1-15** 计数器每秒递增 1 而不是 2

递增 1 而不是 2 的原因是，在第二次调用 `setCount()` 时，我们使用的 `"count"` 变量值不是最新的更新值。因此，第二次递增使用的 `"count"` 值不是第一次递增更新后得到的结果，而是回调函数初始化时得到的值。

为了处理这些需要反应变量最新值的情况，我们使用 `setCount()` 的另一种形式，它接受一个回调函数作为参数，形式为 `setCount(callback)`，而不是 `setCount(value)` 形式。回调函数的形式是 `callback(value)`，其中 `value` 是变量的当前值。回调函数应返回变量的新值（根据传入的当前 `value` 计算得出）。

我们这样写：

*使用 `setCount(callback)` 函数（文件 `src/Counter.js`）*

```
import { useState, useEffect } from "react";
function Counter() {
const [count, setCount] = useState(0);
useEffect(function() {
var timer = setInterval(function() {
// 不要这样写：
// setCount(count+1);  // 第一次递增
// setCount(count+1);  // 第二次递增
// 我们这样写：
setCount((count)=>count+1);  // 第一次递增
setCount((count)=>count+1);  // 第二次递增
console.log("count =", count);
}, 1000);
// 如果 useEffect() 返回一个函数，
// 它允许在每次组件更新之前执行一个操作
return function() {
clearInterval(timer);
}
});
return (

计数器设置为: {count}

)
}
export default Counter;
```

这里回调函数的 `"count"` 参数代表 `"count"` 变量的当前值。这里的回调函数返回 `count+1`。这个返回值在第二次调用 `setCount()` 时被使用，因此第二次调用使用的是第一次调用 `setCount()` 期间更新的值。

我们可以在图 1-16 中看到，现在计数器每秒递增 2。

![](img/611554_1_En_1_Fig16_HTML.jpg)

React 应用窗口截图。计数器设置为 0。控制台选项卡被高亮显示。底部屏幕显示 Count = 0, Count = 2, Count = 4, Count = 6, Count = 8, Count = 10, Count = 12, Count = 14, Count = 16, 以及 Count = 18。

**图 1-16** 计数器每秒递增 2

当在诸如 `useEffect(callback)` 使用的回调函数中执行变量更新时，使用回调函数来更新反应变量（通过 `setCount(callback)`）是必要的。这种方法允许我们使用反应变量的最新值，而不是旧值。

现在让我们看看如何将参数传递给组件。为此，我们使用属性，也称为 props。



### 第 5 步：在组件中使用属性

可以向组件传递参数。每个参数都被定义为组件中的一个属性。我们也使用术语"props"来指代它们。下面我们将介绍如何编写它们。

考虑之前的 `Counter` 组件，我们想为其指定一个起始计数的初始值，而不是像之前那样从 `0` 开始。为此，我们使用 `init` 属性（或任何其他名称）。然后，`Counter` 组件的 `init` 属性值将以以下形式之一写在 `App` 组件中：

*   作为字符串（用单引号或双引号括起来）
*   作为 JavaScript 值（用花括号 `{` 和 `}` 括起来）

*将 `init` 属性的值作为字符串使用（文件 `src/App.js`）*

```
*将 `init` 属性的值作为 JavaScript 值使用（文件 `src/App.js`）*
```

如果在编写 `Counter` 组件时没有使用 `init` 属性，则认为该属性的值将被替换为 `0`。这将在使用 `Counter` 组件时提供更大的灵活性。

*不使用 `init` 属性，默认为 `0`（文件 `src/App.js`）*

```
现在让我们通过编写 `Counter` 组件来看看如何实现这一点。属性以对象的形式（此处命名为 `props`，意为属性或参数）作为参数传递给组件的创建函数。`Counter` 组件变成如下形式：

*在组件中使用 `init` 属性（文件 `src/Counter.js`）*

```
import { useState, useEffect } from "react";
function Counter(props) {
var init = parseInt(props.init || 0);
const [count, setCount] = useState(init);
useEffect(function() {
var timer = setInterval(function() {
setCount((count)=>count+1);
}, 1000);
return function() {
clearInterval(timer);
}
});
return (

计数器的初始值是：{init}

计数器的值是：{count}

)
}
export default Counter;
```

定义组件的 `Counter()` 函数现在包含了 `props` 参数，使之成为 `Counter(props)`。这允许在组件内部访问 `props.init` 的值，从而访问 `Counter` 组件中使用的 `init` 属性的值。`props.init` 的值用于初始化状态中响应式变量 `count` 的初始值，而不是像之前那样使用 `0`，具体编写如下：

*使用 `init` 变量初始化计数器*

```
const [count, setCount] = useState(init);
```

我们还使用 `parseInt(props.init)` 函数来获取指定的 `init` 值（作为整数）；否则，如果以 `<Counter init="5" />` 的形式编写，我们得到的是一个字符串值。语句 `props.init || 0` 使得在使用组件时若未提供 `init` 属性，则初始化为 `0`。请注意，如果我们使用花括号内的 JavaScript 值编写 `<Counter init={5} />`，在这种情况下 `parseInt()` 函数是可选的（甚至是不必要的），因为传递给组件的是数值 `5`，而不是字符串 `"5"`。

让我们修改 `App` 组件的 `App.js` 文件，以使用 `Counter` 组件的 `init` 属性的不同编写形式。我们将在页面上插入多个 `Counter` 组件，每个组件初始化为不同的值。

*使用带有 `init` 属性的 `Counter` 组件（文件 `src/App.js`）*

```
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (

由 {""} 定义的计数器  :    
由 {""} 定义的计数器 :    
由 {""} 定义的计数器 :

)
}
export default App;
```

请注意，在组件返回的 JSX 代码中，我们用花括号包围了一个字符串（例如 `{"<Counter />"}`），因为要在 JSX 代码中将包含组件的字符串解释为字符串，需要将其包含在花括号内（否则，它会被替换为组件的 HTML 代码）。

![](img/611554_1_En_1_Fig17_HTML.jpg)

React 应用程序窗口的屏幕截图。计数器由以下定义，计数器初始值等于 10。计数器的初始值是 10。计数器是 15。然后是 5 和 10，以及 0 和 5。

**图 1-17** 在组件中使用属性

如图 1-17 所示，属性值的各种编写形式都得到了正确处理，并产生了预期的结果。

通常，通过将组件属性指定为 JavaScript 对象的命名属性来使用 ES6 语法。与其编写

*第一种编写形式（不使用 ES6 语法）*

```
function Counter(props) {
var init = parseInt(props.init || 0);
```

也可以编写为，一种更易读的方式

*第二种编写形式（使用 ES6 语法）*

```
function Counter({init}) {
init = parseInt(init || 0);
```

使用对象 `{init}` 形式的属性而不是 `props` 参数，允许我们在组件内部直接使用它们。因此，当在组件中使用 `init` 属性时，我们编写 `init` 而不是 `props.init`。

## 结论

我们 React 学习之旅的第一天致力于创建 React 组件。我们了解到组件是 React 的基本构建块，使我们能够创建可重用且模块化的用户界面。我们还发现了如何使用 JSX 语法创建 React 组件，以及如何利用组件的属性和状态使我们的用户界面具有动态性。最后，我们见证了 React 是一个灵活且强大的库，用于制作动态且响应式的用户界面。我们已经准备好继续 React 之旅，并进一步探索这个激动人心的 JavaScript 库的关键概念，特别是深入了解如何在组件中更有效地编写 JSX 代码。