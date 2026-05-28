# 1. 学习基础：React 快速入门之旅

> *千里之行，始于足下。*
> ——老子

在开始 `React Native` 之旅前，你需要先对 `React`（也称为 `ReactJS` 或 `React.js`）有所了解。本章将快速介绍 `React` 的核心概念，这有助于你后续学习 `React Native`。本章涵盖以下主题：

- `React` 简介
- 虚拟文档对象模型 (`DOM`)
- 单向数据流
- `React` 安装与配置
- 创建第一个 `React` Hello World 应用
- 组件简介
- `Props` 和 `State`

让我们开始吧！`React` 与大多数流行的 Web 技术有所不同，随着本章的深入，你将了解其原因。如果你在传统框架上投入了大量时间，`React` 的核心概念将为你开启一种新的思维方式；这种新思维有时被称为 `React` 式思维。你可能听过“一次编写，到处运行”的说法，但由于不同形态设备（Web、移动端、平板）的爆炸式增长，这种说法几乎不可能实现。而 `React` 遵循着不同的指导原则：“一次学习，随处编写。”这看起来截然不同，且令人解放。我们从快速了解 `React` 开始第一章，这将为你学习 `React Native` 做好准备。如果你对 `React` 有基础了解，可以跳过本章，直接进入第二章。

根据官方文档，`React` 是一个用于创建用户界面 (`UI`) 的 `JavaScript` (`JS`) 库（而非框架）。它由 `Facebook` 和 `Instagram` 的团队共同构建。`React` 于 2013 年首次面世，便迅速风靡全球，获得了社区的广泛认可，并成为 `Facebook` 核心技术的受益者。根据官方文档，一些人认为 `React` 是模型-视图-控制器 (`MVC`) 框架中的 `V`（视图），因为 `React` 不对所使用的其他技术栈做任何假设。你可以使用任何你期望的技术，并可以用 `React` 或 `React Native` 创建应用中的某个单独部分；你也可以通过渐进式地向已有应用中添加 `React` 来方便地进行修改。

## 为什么选择 React？

在一个充斥着 `JavaScript` 库和框架的世界里，我们真的还需要另一个 `JavaScript` 库吗？几乎每个月都会有新的 `JavaScript` 框架出现。

`React` 之所以诞生，是因为其创建者面临着一个重大问题：如何构建数据频繁变化的大型应用。这个问题几乎出现在所有现实世界的应用中，而 `React` 正是为此从头创建的。如你所知，许多流行的框架是 `MVC` 或模型-视图-通配符 (`MV*`)，但有一点需要指出并重申：`React` 不是一个 `MV*` 框架。它只是一个用于构建可组合 `UI` 的库，这些 `UI` 组件的数据会随时间变化。与流行的 `JS` 框架不同，`React` 不使用模板或超文本标记语言 (`HTML`) 指令。`React` 通过将 `UI` 分解成许多组件来构建 `UI`。仅此而已。这意味着 `React` 利用编程语言的全部特性和构建和渲染视图。

以下是为你的下一个项目选择 `React` 的一些优势：

- `React` 广泛使用 `JavaScript`：传统上，`HTML` 中的视图与 `JavaScript` 中的功能是分离的。使用 `React`，可以创建组件，并在一个整体部分中让 `JavaScript` 深入了解你的 `HTML`。
- 可扩展且可维护：组件通过统一的标记及其视图逻辑构成，这实际上使 `UI` 易于扩展和维护。
- 虚拟 `DOM`：`React` 应用速度极快。这归功于虚拟 `DOM` 及其差异对比算法。
- 单向数据流：双向数据绑定是一个好主意，但在实际应用中，它带来的痛苦多于好处。双向数据绑定的常见缺点之一是你无法得知数据是如何更新的。使用单向数据流，事情就简单了：你确切地知道数据在哪里发生变化，这使得维护和测试你的应用更加容易。

要扎实掌握一项新技术，理解其核心概念是必要的。下一节将探讨 `React` 的一些独特概念，这将使你离理解这项惊人技术更近一步。

## 虚拟 DOM

在所有 Web 应用中，应用承受的最昂贵的操作之一就是改变 `DOM`。为了解决这个问题，`React` 维护了一个 `DOM` 的虚拟表示（如图 1-1 所示），称为虚拟 `DOM` (`VDOM`)。配合差异对比算法，`React` 能够根据实际 `DOM` 计算数据，并仅更新 `DOM` 中发生改变的部分。因此，变更量更小，从而造就了闪电般快速的应用。在应用初期你可能感受不到，但随着你的项目变得日益复杂（这在现实应用中很常见），你将开始体验到为用户带来的流畅体验的好处。

![../images/346704_2_En_1_Chapter/346704_2_En_1_Fig1_HTML.jpg](img/346704_2_En_1_Fig1_HTML.jpg)

图 1-1 虚拟 `DOM` 与差异对比算法的操作

手动操作 `DOM` 是混乱的，并且追踪 `DOM` 的先前状态非常困难。如图 1-1 所示，`React` 通过保留 `VDOM` 的两个副本来解决这个问题。接着，在这两个 `VDOM` 上应用差异对比算法，该算法本质上会检查发生的变更，并返回一系列 `DOM` 操作。然后这些 `DOM` 操作被应用到实际的浏览器 `DOM` 上。

现在让我们从组件的角度来理解 `VDOM` 如何工作。在 `React` 中，每个组件都有一个状态（`state`）；这个状态是可观察的。每当状态发生变化时，`React` 就会知道这种变化需要重新渲染。当应用状态改变时，它会生成一个新的虚拟树；差异对比算法再次共享需要变更的 `DOM` 路径，如图 1-2 所示。这导致手动 `DOM` 操作被降至最低。

![../images/346704_2_En_1_Chapter/346704_2_En_1_Fig2_HTML.png](img/346704_2_En_1_Fig2_HTML.png)

图 1-2 使用虚拟 `VDOM` 的组件

`VDOM` 的这一特性不仅重要，更是 `React` 的一个杀手级特性。`DOM` 访问速度极慢，而且坦率地说，在大多数应用中反复访问 `DOM` 让情况变得更糟。为了使你的应用快速运行，你应该尽可能少地访问 `DOM`，而 `VDOM` 的实现很好地处理了这一点。对于小型且简单的应用，你可能不会注意到这一点，但一旦你的应用增长到包含成千上万个试图更新的 `DOM` 元素时，`React` 将不会让你的性能受损。

## 单向数据流

`React` 本质上属于 `MVC` 模式中的 `V` 层，但在深入理解 `React` 的单向数据流概念之前，必须先了解 `MVC` 框架所面临的挑战。`MVC` 框架最大的挑战之一就是视图管理。众所周知，`MVC` 框架中的视图组件本质上是 `DOM` 的表现形式。当你编写与 `DOM` 交互的代码时，这很简单，但对于框架而言，要处理各种 `DOM` 操作则非常复杂。

传统的 `MVC` 视图通常包含大量繁重的 `UI`，即使某个微小元素的数据发生变化，它也会重新渲染整个应用，如此循环往复。造成这种情况的原因是，大多数此类 `MVC` 框架都遵循双向数据绑定（见图 1-3）。

![../images/346704_2_En_1_Chapter/346704_2_En_1_Fig3_HTML.png](img/346704_2_En_1_Fig3_HTML.png)

图 1-3 双向数据绑定

在 `JavaScript` 中，内存中的数据发生变化时，它们会绑定到 `UI` 的视图上。这意味着，当内存中的 `JavaScript` 数据被修改时，`UI` 中的数据也会随之改变。反之，当用户通过点击按钮或任何其他事件在 `UI`（即 `DOM`）中修改数据时，内存中的数据也会相应更新，从而保持两者同步。理论上，这种方式运行完美，其理念也堪称完美。然而，在实际应用中，当你有一个相当复杂且大型的应用，并且多个视图代表某个模型中的数据时，问题就会出现。随着模型和视图的增多，这种双向数据绑定最终会变成一锅“意大利面条式”的代码，每一次数据变化都被“扔进锅里”，有时甚至会导致无限事件循环——一个视图更新模型，模型又更新另一个视图，如此反复，如图 1-4 所示。

![../images/346704_2_En_1_Chapter/346704_2_En_1_Fig4_HTML.png](img/346704_2_En_1_Fig4_HTML.png)

图 1-4 不想要的意大利面条式关系

该系统的另一个问题是，进行修改的成本非常高。当你让一位新开发者接手一个如此复杂的应用时，很难理解某个改动在这错综复杂的“意大利面条式”关系中会产生什么影响。

`React` 采用单向数据流来保持简洁性，如图 1-5 所示。其基础是关注点分离（`SoC`）原则。这是计算机科学中的一项设计原则，它主张将应用或程序划分为不同的部分，每个部分只处理一个或特定的关注点。这项设计原则的价值在于，它能简化开发过程，从而创建出易于维护和可扩展的应用。这带来了模块化的代码，使得每个独立部分都可以被重用、独立开发和修改。这非常有道理，确实是智慧思考的体现。

![../images/346704_2_En_1_Chapter/346704_2_En_1_Fig5_HTML.png](img/346704_2_En_1_Fig5_HTML.png)

图 1-5 `React` Native 的单向数据流

## 安装与设置

为了理解实际示例，你首先需要设置好环境来运行你的 `React` 代码。因为 `React` 只是一个 `node` 模块，所以有很多不同的方式来设置一个 `React` 项目。我们可以使用 `npm` 或 `yarn` 将 `React` 包含到现有项目中并开始使用。如果你正在开始一个新项目，我们建议使用 `create-react-app` 这个 `npm` 包。它是由 Facebook 创建的一个开箱即用的命令行界面（CLI），可以为 `React` 应用创建基本结构，并通过 `Babel` 和 `Webpack` 处理 ES7+ 的转译。你不需要关注配置，而可以专注于编写 `React` 代码。你可以在其官方 `npm` 页面上找到关于此模块的更多详细信息。如果你有兴趣，也可以从这里查看它的 `github` 仓库来阅读文档：[`https://www.npmjs.com/package/create-react-app`](https://www.npmjs.com/package/create-react-app)。

为了我们的目的，我们只需通过以下命令来为开发环境安装 `create-react-app`：

```
npm install -g create-react-app
```

此命令将全局安装 `create-react-app`。

### 注意

如果你想在同一台机器上使用多节点版本，我们可以使用 `nvm`：[`https://github.com/creationix/nvm`](https://github.com/creationix/nvm)

现在我们已经全局安装了 `create-react-app`，请导航到你希望创建项目的目录并运行以下命令：

```
create-react-app <application-name>
```

其中 `application-name` 是你为应用指定的名称。我们需要遵循 `npm` 的命名规范，因此名称应该使用小写字母，并且不能以点号或下划线开头。

现在我们已经准备好开始使用 `React` 了，但在创建第一个应用之前，我们建议你安装 `React Developer Tools`，这是一个非常有用的 Chrome 扩展程序，它允许你在 Chrome 浏览器中检查 `React` 组件层级。这个工具可以帮助提高你的生产力。要安装此扩展，请在 Chrome 应用商店中搜索 `React Developer Tools`，或者在 Chrome 浏览器中打开以下链接：

```
https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi
```

### 创建一个 Hello World 应用

现在让我们创建一个 Hello World 项目。此命令将安装必要的包并设置好我们的 `React` 项目。

```
> create-react-app hello-world
```

运行该命令会安装构建项目所需的依赖项，并生成初始项目结构。`Create React App` 会安装最新版本的 `React` 和 `React-DOM`，以及最新版本的 `react-scripts`——这是一个开发依赖项，用于管理所有其他开发依赖项，包括启动、测试和构建你的应用。`Create React App` 底层使用了 `Webpack` 和 `Babel`，但它只生成你开发 `React` 项目所需的文件。

使用你的终端或命令提示符进入该目录，并通过以下命令来体验这个应用：

```
cd hello-world
yarn start
```

它会在你的默认网页浏览器中自动打开 `http://localhost:3000/`，你就可以看到我们应用的第一页了。

`yarn` 是一个类似于 `npm` 的包管理器。它由 Facebook 创建，并且是 `create-react-app` 默认集成的包管理器。你可以自行选择使用 `yarn` 还是 `npm`。

`yarn` 相对于 `npm` 的一个优势是：`npm` 始终需要互联网连接，而如果你在过去某个时间点安装过某个包，`yarn` 可以在离线状态下使用。`Yarn` 在包安装方面也非常快，这可以在日常开发中节省大量时间。

## 组件简介

组件是 React 应用开发中最小的单元，它们确实是 React 最基础的部分。React 是一个用于构建用户界面的库，而组件是在 React 中创建任何用户界面的关键。你可以把它们想象成可以随处插入的小部件（就像 Flutter 中的 widget）。这些组件定义了 DOM 元素如何创建，以及用户如何与之交互。组件的核心理念是完全封装，这使得它们易于测试和复用。

创建可复用的组件是一门艺术，React 为你提供了许多特性和功能。我们很快就会深入探讨它们，但首先，让我们打开创建好的 hello world 应用。

在项目文件夹中导航到 `App.js`。

```
import React, { Component } from 'react';
import logo from './logo.svg';
import './App.css';
class App extends Component {
  render() {
    return (
      <div className="App">
        <header className="App-header">
          <img src={logo} className="App-logo" alt="logo" />
          <h1 className="App-title">Welcome to React</h1>
        </header>
        <p className="App-intro">
          To get started, edit src/App.js and save to reload.
        </p>
      </div>
    );
  }
}
export default App;
```

这就是主要的 `App` 组件。如你所见，它只是一个包含了一些 HTML 代码的 JavaScript 文件。如果你从事软件开发已经有一段时间了，你会知道将 HTML 和 JavaScript 代码分开是一种最佳实践。但看着这个例子，它似乎违背了这一基本的最佳实践。这种最佳实践存在的原因是为了降低耦合度并提高内聚性，这意味着我们将用户界面写在 HTML 中，将逻辑写在 JavaScript 中。这种方法面临的挑战是，我们只能通过 HTML 元素（如 ID、class 等）将行为附加到 HTML 上。像 jQuery 这样的库就是一个很好的例子。随着你的文件不断增长，管理和测试代码会变得困难。React 组件很好地解决了这个问题。

它允许你使用 HTML 语法来创建 JavaScript 对象。组件有两个目的：模板和显示逻辑。因此，标记和代码紧密地联系在一起。显示逻辑通常非常复杂，使用模板语言来表达它可能会变得非常困难。解决这个问题的最佳方法是从 JavaScript 本身生成 HTML 和组件。React JSX 通过其类似 HTML 的语法创建 React 树节点，从而解决了这些问题。

回到前面的代码片段，`App` 是一个继承自 React `Component` 类 API 的 JavaScript 类。组件可以通过两种方式创建：一种是使用 class，另一种是使用 function。使用 function 创建的组件也被称为无状态组件。我们将在后面的章节详细讨论这一点。

`App` 类有一个 `render` 函数（或方法）。顾名思义，它用于渲染我们的内容，即 JSX 标记。`render` 始终是一个纯函数，这意味着它是不可变的。就像电影中的一帧，它代表了某个时间点上的用户界面。在 `render` 内部更新状态会再次调用 `render` 函数，这又会触发 `render()`，如此无限循环。

我们还在 App 组件中导入了层叠样式表（CSS）。`Create React App` 使用了 `Webpack`，它负责在最终的打包文件中导入 CSS。

现在，让我们在项目文件夹中创建一个新组件 `Message.js`，并用以下代码更新它：

```
import React, { Component } from 'react';
class Message extends Component {
  render() {
    return (
      <div>
        Hello to React World
      </div>
    );
  }
}
export default Message;
```

现在，我们可以将这个组件导入到主组件 `App.js` 文件中，并在 `render` 方法中使用以下代码渲染它：

```
import React, { Component } from 'react';
import Message from './Message';
class App extends Component {
  render() {
    return (
      <div className="App">
        <Message />
      </div>
    );
  }
}
export default App;
```

现在，浏览 `http://localhost:3000/`，如图 1-6 所示。

![../images/346704_2_En_1_Chapter/346704_2_En_1_Fig6_HTML.jpg](img/346704_2_En_1_Fig6_HTML.jpg)

图 1-6 浏览默认消息

在我们深入探讨这个组件之前，让我们使用函数式的方法创建一个组件：

```
import React, { Component } from 'react';
const StatelessComponent = () => (
  <div>
    Hello to StatelessComponent
  </div>
);
export default StatelessComponent;
```

如果你的状态不会改变，这是创建组件的推荐方式。它消除了与类相关的额外代码，如 `extends` 和构造函数，并且使代码更易于测试。

## 深入探究组件

在本节中，我们将探讨组件的关键概念，这将帮助你轻松地使用它们。我们将学习 `Props` 和 `State`，它们有助于管理数据或状态的流动。`Props` 和 `State` 对象有一个重要的区别。在类组件内部，`State` 对象可以被更改，而 `Props` 对象则不能。现在，让我们更深入地研究一下 `Props` 和 `State`。

### 属性

`Props` 是属性（Properties）的简称。`Props` 用于组件之间的通信，其数据流是不可变的。`Props` 沿着组件树从父组件向下传递到子组件，反之亦然。需要牢记的关键一点是，当从父组件引用时，`props` 不能被修改。

让我们更新"Hello World"示例来使用 `props`。打开 `App.js` 并添加以下代码行：

```
这里我们正在初始化 `Message` 组件，
并传入一个名为 `text` 的 prop。让我们更新
`Message`
组件以显示该文本：
```

```
import React, { Component } from 'react';
class Message extends Component {
render() {
return (

{this.props.text}

);
}
}
export default Message;
```

如果刷新浏览器，你将在内部 HTML 中看到来自该属性的消息。

随着应用的不断增长，你需要确保组件从一开始就被正确创建。对于属性而言，你可以通过一系列验证器来指定属性的类型。这能确保并验证接收到的数据类型。让我们通过更新"Hello World"示例来看看这一点。我们创建的 `Message` 组件接受 `prop` 类型的 `text`，因此该字符串将始终是渲染 `Message` 组件所必需的。让我们更新 `Message` 组件。

```
import React, { Component } from 'react';
import PropTypes from 'prop-types';
class Message extends Component {
render() {
return (

{this.props.text}

);
}
}
Message.propTypes = {
text: PropTypes.string.isRequired
};
export default Message;
```

现在进行测试，进入 `App.js` 并暂时从 `Message` 中移除 `prop`：

```
现在检查浏览器中的控制台日志，如图 1-7 所示。
```

![../images/346704_2_En_1_Chapter/346704_2_En_1_Fig7_HTML.jpg](img/346704_2_En_1_Fig7_HTML.jpg)

图 1-7 检查控制台日志

`Prop` 验证是一个非常棒的模块，可以帮助开发者追踪错误。这里，`propType` 关键字表示一个由 prop 名称及其类型组成的哈希表。

还有许多其他属性类型。请注意，你可以将 `isRequired` 添加到任何 `propType` 的末尾，以使其成为必需的属性。

```
// 一些特定的 JS 原始类型
optionalArray: PropTypes.array,
optionalBool: PropTypes.bool,
optionalFunc: PropTypes.func,
optionalNumber: PropTypes.number,
optionalObject: PropTypes.object,
optionalString: PropTypes.string,
optionalSymbol: PropTypes.symbol,
// 如果某个 prop 的值是必需的
numberType: React.PropTypes.number.isRequired
```

属性中还有一种默认类型，通过关键字 `getDefaultProps` 实现。例如，在同一个组件中，你可以为 `text` 属性指定默认类型：

```
static defaultProps = {
text: '默认的 Hello World'
}
```

`defaultProps` 用于确保当父组件未指定值时，`this.props.text` 依然会有一个值。

### 状态

在上一节中，你了解了属性，它们是传入组件的静态值。而状态（State）则由组件自身维护和更新。`State` 用于让组件在其执行的任何渲染之间跟踪信息。当你调用 `setState` 时，它会更新状态对象，然后重新渲染组件。我们可以将 `props` 视为用于组件初始化的变量，而 `state` 则像影响组件渲染的内部数据，被视为私有数据。

让我们通过更新示例来理解这个概念，在项目文件夹中创建一个新组件 `Welcome.js`。

```
import React, { Component } from 'react';
import PropTypes from 'prop-types';
class Welcome extends Component {
constructor(props) {
super(props);
this.handleChange = this.handleChange.bind(this);
this.state = { text: '' };
}
handleChange(e) {
this.setState({ text: e.target.value });
}
render() {
return (

Welcome {this.state.text}

);
}
}
Welcome.propTypes = {
text: PropTypes.string.isRequired
};
export default Welcome;
```

用以下代码更新 `App.js`：

```
import React, { Component } from 'react';
import Message from './Message';
import Welcome from './Welcome';
class App extends Component {
render() {
return (

);
}
}
export default App;
```

如果运行这段代码，你将在浏览器中看到如图 1-8 所示的结果。

![../images/346704_2_En_1_Chapter/346704_2_En_1_Fig8_HTML.jpg](img/346704_2_En_1_Fig8_HTML.jpg)

图 1-8 使用状态显示的结果消息

现在，当你往文本框中输入某个名称时，它会自动反映在标签中，如图 1-9 所示。

![../images/346704_2_En_1_Chapter/346704_2_En_1_Fig9_HTML.jpg](img/346704_2_En_1_Fig9_HTML.jpg)

图 1-9 自动填充标签

让我们看看代码。在同一个组件中，你在 `constructor` 中初始化了状态，在此设置了消息的初始状态，并绑定了我们创建的 `handleChange` 函数：

```
constructor(props) {
super(props);
this.handleChange = this.handleChange.bind(this);
this.state = { text: '' };
}
```

与其他任何语言一样，JavaScript 类具有构造函数，这是一个在创建新对象时会被调用的函数。如果我们想更新构造函数，调用 `super` 是很重要的。调用此函数会调用我们父类的构造函数，并允许其进行自身的初始化。

> **注意**
>
> 构造函数是唯一可以直接通过覆盖 `this.state` 字段来更改或设置状态的地方。在所有其他情况下，你必须使用 `this.setState`。

接下来，与上一个示例不同，你使用 `this.state.text` 来访问此状态，该语句会打印消息状态的初始文本：

```
{this.state.text}
```

现在，在你的消息语句上方显示一个文本框。当你输入文本框时，消息会利用状态的概念实时更新：

```
<input type="text" value={this.state.text} onChange={this.handleChange} />
```

让我们看看你向组件添加了什么。首先，你引入了一个名为 `handleChange` 的函数：

```
handleChange(e) {
  this.setState({ text: e.target.value });
}
```

这个新函数 `handleChange` 接收一个名为 `(e)` 的事件，并更新 `text` 状态的值。输入框有一个 `onChange` 事件，每当状态更新时，它都会调用你的自定义方法 `handleChange`。当你在文本框中输入时，你打印的消息会立即更新。

## 总结

本章快速带你了解了 React。在开始下一章之前，让我们回顾一下目前所学的内容。我们介绍了 React 库及其发明背后的原因。然后你学习了如何安装和设置 React。你研究了该技术的基础知识，例如 VDOM、单向数据流和 JSX。你还了解了组件的概念，并深入研究了组件，理解了如何将状态和属性与组件配合使用。

既然你已经具备了在 React 生态系统中编码和工作所需的能力，你的旅程将从下一章开始，届时我们将开始使用 React Native。

---

## 最简单的程序：使用 React Native 实现“Hello World”

*伟大的事物始于微小的开端。*

—普罗米修斯

在上一章中，你对 React 生态系统有了一个很好的概述。现在是时候动手实践 React Native 了。在本章中，你将通过安装先决条件来搭建开发环境，然后创建你的第一个 React Native 应用程序。

最好的学习方式是通过实际例子。我们将在本书中延续这一主题，你将通过跟随简单的示例，亲自编程来理解关键概念，从而学习 React Native。

本章探讨以下主题：

- React Native 简介
- React Native 的基本要素
- React Native 的安装
- 你的第一个应用程序
- React Native 应用程序的结构解剖
- 如何调试你的应用程序

## 注意事项

你可能会遇到不同项目使用不同 `Node` 版本的情况。因此，建议你安装 Node 版本管理器（`NVM`），以便在多个项目之间切换不同的 `Node` 版本。

## 什么是 React Native？

React Native 是一个用于开发原生移动应用的开源平台；它主要由 Facebook 的一个团队开发。使用 React Native 的酷炫之处在于，你的程序使用了像 JavaScript（`JSX`）、`CSS` 和 `HTML` 这样的标准 Web 技术，但你的应用却是完全原生的。换句话说，你的应用快速且流畅，并且与使用传统 iOS 技术（如 `Objective-C` 和 `Swift`）构建的任何原生应用相当。然而，React Native 不会像那些使用 Web 技术构建 iOS 应用的流行混合框架那样，在性能和整体体验上有所妥协。

React Native 旨在将 `React` 的强大功能（已在第 1 章中解释）带到移动开发中。用 `React` 团队的话来说：“学习一次，随处编写。”使用 `React` 和 `React Native`，你将看到许多使用 `React` 为 Web 构建的组件如何能够轻松地移植到你的 `React Native` iOS 应用中，几乎无需或只需很少的修改。React Native 引入了一种高度功能化的 UI 构建方法，这与传统的 iOS 开发方法截然不同。

尽管 React Native 是由 Facebook 的开发人员构建的，但它是一个开源项目。代码可在 [`https://github.com/facebook/react-native`](https://github.com/facebook/react-native) 获取。

## 安装

让我们快速进行一次性的 React Native 安装设置。React Native 是 JavaScript 和 Swift 代码的混合体，因此你需要一些工具来创建、运行和调试用 JavaScript 编写的原生应用。我们逐个进行说明。

### 安装 Node 和 npm

`Node.js` 是一个基于 Chrome JavaScript 运行时构建的开源平台；它提供了一种轻松构建快速、可扩展程序的方法。`Node.js` 允许你在终端中运行 JavaScript，并有助于创建模块。如果你正在使用 `nvm`（这是推荐的使用 node 的方式），请输入：

```
> nvm install node
```

如果你不想使用 `nvm`，你也可以通过在终端中运行以下命令来安装 `Node.js`：`>brew install node`。

`Homebrew` 是 Mac 的包管理器。如果你使用其他操作系统，也可以从 [`https://nodejs.org`](https://brew.sh/) 下载 Node 安装程序并手动安装。对于 Windows 操作系统，你可以访问 [`https://nodejs.org`](https://brew.sh/) 并使用向导安装 Node。

`npm` 也会随 `node` 一起安装，它是 `Node.js` 的包管理器。如果你来自 iOS 开发领域，它类似于 `CocoaPods`。

通过在终端中运行以下命令来检查你的 `Node` 安装：

```
>> node –v
v10.8.0
>> npm –v
6.2.0
```

### 安装 React Native 包

要使用 React Native，从头开始使用 Facebook 的 `create-reactive-app` 启动项目是最好的开始方式。它是一个 `npm` 模块：

```
npm install -g create-react-native-app
```

### 更新 React Native

React Native 和 iOS 都是快速发展的框架。建议每当有新版本发布时就进行更新。升级 React Native 很简单。首先安装 `react-native-git-upgrade` 模块：

```
$ npm install -g react-native-git-upgrade
```

接下来，运行以下命令以开始升级到最新版本的过程：

```
$ react-native-git-upgrade
```

有关 React Native 升级的更多信息，你可以参考 Facebook 的官方文档，网址为 [`https://facebook.github.io/react-native/docs/upgrading`](https://facebook.github.io/react-native/docs/upgrading)。

## 注意事项

你应该极少（理想情况下从不）需要更新 `create-react-native-app` 的全局安装。

## 你的第一个应用

现在你已经对 React Native 充满热情并完成了系统设置，是时候创建你的第一个应用了。为了简单起见，一开始只需跟着做。有时你可能会因为单调地输入代码而感到脱节，但暂时跟着做就足够了。请记住，模仿是一种强大的学习方式；我们正是通过它学会了大多数技能，比如说话、阅读和写作，同样，你也将通过它学会使用 React Native 编程。随着学习的深入，这种方法将帮助你彻底理解为什么要编写某些代码。

在本书中，你将创建一个应用，并把它从一个简单的 `Hello World` 导向一个全面的、可分发级别的应用，除了少数几个地方，我们需要暂时偏离主题去独立探索一个概念。因此，在开始设置之前，让我们先谈谈你计划解决的问题。在本书过程中创建的应用计划解决一些住房问题；它将是任何流行的房产搜索应用的一个非常原始的版本。我们称之为 `HouseShare`。它将具有一些基本功能，如房源列表、创建条目、地理定位房产等。随着学习的深入，你将看到各种 React Native 特性如何与你的应用相匹配。

内容很多，但在本章中，你只需使用 React Native 和一些 `Hello World` 代码为你的项目创建基本结构。

### 创建基本骨架

启动你的终端并输入以下命令：

```
create-react-native-app HouseShare
...
...
...
```

成功！已在 `/Users/abhisheknalwaya/Documents/book/HouseShare` 创建了 `HouseShare`。在该目录内，你可以运行多个命令：

-   启动开发服务器，以便你可以在手机上的 `Expo` 应用中打开你的 React Native 应用。

    ```
    yarn start
    ```

-   启动开发服务器，并在 iOS 模拟器中加载你的应用。

    ```
    yarn run ios
    （仅限 Mac，需要 Xcode）
    ```

-   启动开发服务器，并在已连接的 Android 设备或模拟器上加载你的应用。

    ```
    yarn run android
    （需要 Android 构建工具）
    ```

-   启动测试运行器。

    ```
    yarn test
    ```

-   移除该工具，并将构建依赖项、配置文件和脚本复制到应用目录中。如果这样做，将无法回退！

    ```
    yarn run eject
    ```

我们建议你首先输入：

```
cd HouseShare
yarn start
```

尽情编程吧！

到目前为止，我们已经多次提到 `Expo`，那么什么是 `Expo`？`Expo` 是一个围绕 React Native 构建的开源工具链，用于帮助构建 iOS 和 Android 应用。`Expo` 是快速启动 React Native 开发的最快方式。因为它开箱即用地与 React Native 一同提供，所以你无需在机器上执行任何额外的设置。你需要做的唯一额外事情是，从 Apple App Store（适用于 iOS）和 Google Play Store（适用于 Android）安装 `Expo` 应用。使用这个应用，你将能够在开发阶段测试并与你正在构建的应用进行交互。

此代码使用 CLI 工具构建一个 React Native 项目，该项目已准备好进行构建和运行。此命令为你的 React Native iOS 项目创建基本的文件夹结构。

```
> cd HouseShare
> yarn start
```

你应该会看到类似于图 2-1 的输出。

这将为我们启动一个开发服务器，并在你的终端中打印一个二维码。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig1_HTML.jpg](img/346704_2_En_2_Fig1_HTML.jpg)

**图 2-1** 构建 React Native 应用时的终端输出

要使用此二维码，请下载适用于 iOS 或 Android 设备的 Expo 应用（[`https://expo.io/`](https://expo.io/)）。若你使用 Android，只需从 Expo 应用扫描终端中的二维码，应用将自动加载。若你使用 iOS，请在终端中按“`s`”键，如图 2-2 所示。

现在打开邮件，如图 2-3 所示：

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig3_HTML.jpg](img/346704_2_En_2_Fig3_HTML.jpg)

**图 2-3** 邮件中收到的 Expo 链接

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig2_HTML.jpg](img/346704_2_En_2_Fig2_HTML.jpg)

**图 2-2** 若你使用 iOS，请按 `s` 键

> **注意**：你的移动设备需要连接到与电脑相同的无线网络，否则你将无法打开应用。

如果设备上已安装 Expo 应用，点击链接后，它将在 Expo 应用中自动运行 React Native 应用，如图 2-4 所示。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig4_HTML.jpg](img/346704_2_En_2_Fig4_HTML.jpg)

**图 2-4** 在 Expo 应用中打开的 React Native 应用

这真是既快速又简单。无需安装 iOS 和 Android 软件开发工具包（SDK），我们就能使用 Expo 在设备上运行应用。得益于一条简单的命令，项目的基本结构就已就绪，并且应用已在设备上加载。另请注意，终端必须始终保持打开状态。这是 React Native 的 Node 包管理器。如果你终止它，应用将停止工作。终端被打开以启动 React Native Packager 和一个服务器来处理前述请求。React Native Packager 负责读取和构建 JSX（稍后会介绍）及 JavaScript 代码。

请在你偏好的任意编辑器中设置你的项目。React Native 不会强迫你使用，也没有偏好任何特定的编辑器，因此你可以继续使用你喜欢的编辑器。

现在，让我们更新应用中的一些代码。在 `App.js` 中添加以下代码：

```javascript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';
export default class App extends React.Component {
render() {
return (

Hello World

);
}
}
const styles = StyleSheet.create({
container: {
flex: 1,
backgroundColor: '#fff',
alignItems: 'center',
justifyContent: 'center',
},
});
```

保存文件，然后检查设备上的 Expo 应用。它会自动重新加载页面，并显示如图 2-5 所示的屏幕。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig5_HTML.jpg](img/346704_2_En_2_Fig5_HTML.jpg)

**图 2-5** 保存后，更新后的文本组件出现在屏幕上

这速度真快！在几分之一秒内，你就能看到你应用的更改。你不需要编译代码或重启模拟器来查看 React Native 的更改。如果你之前做过原生 iOS 应用开发，按下刷新键就能看到更改，这简直像个奇迹。

现在，让我们理解一下代码。文件顶部是以下几行：

```javascript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';
```

这行代码加载了 `React` 模块，并将其赋值给一个可在代码中使用的 `React` 变量。React Native 使用了与 `Node.js` 相同的模块加载技术；这大致相当于 Swift 中的链接和导入库。你正在将多个对象属性赋值给一个变量；这被称为解构赋值。这个很酷的功能在 ES6 之后的 JavaScript 版本中就已存在。虽然它并非强制使用，但非常有益；否则，每次在代码中使用组件时，你都必须使用其完全限定名称，例如 `React.Stylesheet`，等等。这可以节省大量时间。

接下来，你创建了一个视图：

```javascript
export default class App extends React.Component {
render() {
return (

Hello World

);
}
}
```

React 的基本构建块被称为组件。你可以使用 `React.Component` 方法来创建自定义组件类。这个类只有一个函数，即 `render()`，它负责屏幕上显示的内容。你使用 JavaScript 语法扩展（JSX）来渲染 UI。JSX 是一种看起来类似于 XML 的 JavaScript 语法扩展。

现在，你定义应用的样式。这里你将使用 Flexbox；它类似于 CSS 之于 HTML。现在，你可以输入这段代码。我们将在下一章解释样式。

```javascript
const styles = StyleSheet.create({
container: {
flex: 1,
backgroundColor: '#fff',
alignItems: 'center',
justifyContent: 'center',
},
});
```

可以看到，这种样式与 CSS 非常相似；你可以定义字体大小、对齐方式等。

### 在模拟器上运行应用的先决条件

使用 Expo iOS 或 Android 应用来测试你的应用存在一个缺点：你不能总是随身携带设备来测试应用。为此，iOS 和 Android 都提供了模拟器，可以设置在你的开发机器上。以下是设置它们的一些先决条件。

#### iOS

# iOS 开发环境

*   iOS 应用只能在安装了 OSX 的 Apple Mac 上开发。你需要 OSX 版本 11 或更高版本。

*   你需要 Xcode 9 或更高版本，它包含了 iOS SDK 和模拟器。React Native 仅支持 iOS7 或更高版本。Xcode 可以从 Apple App Store 下载。

*   如果你已加入 Apple iOS Developer Program，那会很有帮助。如果你未加入 iOS Developer Program，你将无法执行以下操作：
    *   在真实设备上测试应用。
    *   访问测试版 OS 版本。
    *   使用 TestFlight 进行测试版测试。
    *   将应用提交到 App Store。

# Android 开发环境

*   React Native 需要较新版本的 Java SE Development Kit（JDK）。

*   下载并安装 Android Studio。在提示选择安装类型时，选择“自定义”设置。确保选中以下所有复选框：
    *   Android SDK
    *   Android SDK Platform
    *   Performance (Intel ® HAXM)
    *   Android Virtual Device

*   通过从 Android Studio 中打开 AVD Manager 来安装 Android Virtual Devices（AVD）。你也可以使用`genymotion`。

## 在模拟器上运行应用

现在，让我们回到我们的应用并启动它（见图 2-6）：

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig6_HTML.jpg](img/346704_2_En_2_Fig6_HTML.jpg)

**图 2-6** 在模拟器上运行演示应用

```bash
yarn start
```

这将在模拟器上安装 Expo 客户端并运行你的 React Native 应用。你也可以使用如`yarn ios`或`yarn android`之类的命令，直接启动已安装应用的模拟器，而不是在 Expo 模拟器应用中加载应用。

## 它不是 UIWebView

你使用的是 Web 技术，但你的应用并没有 Web 组件；它有一个原生组件。打开 Debug ➤ View Debugging ➤ Capture View Hierarchy（见图 2-7）。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig7_HTML.jpg](img/346704_2_En_2_Fig7_HTML.jpg)

**图 2-7** 使用原生组件

当你遍历`UIWindow`树时，你会看到代码中没有`UIWebView`，而“Hello World !!”是`RCTText`的调用，如图 2-8 所示。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig8_HTML.jpg](img/346704_2_En_2_Fig8_HTML.jpg)

**图 2-8** “Hello World !!”是`RCTText`的调用

## 启用实时重载

React Native 的另一个酷炫功能是实时重载。当你对代码做出更改时，它会立即在 iOS 模拟器中重新加载应用程序的视图。默认情况下，此功能是开启的。要停用此选项，你需要摇晃设备，在 iOS 模拟器中打开的应用中访问开发者菜单，然后选择“禁用实时重载”选项。

## React Native 有何不同？

在你更深入地了解 React Native 的世界之前，你必须明白为什么需要另一个框架来构建移动应用。我们生活的世界已经充满了能够构建移动应用的框架和工具链。在 React Native 诞生之前，使用 Web 技术构建移动应用可以通过两种策略实现：

- **基于 WebView**：这些框架使用常见的 Web 技术，如 HTML 和 JavaScript，并使用 WebView 来加载应用程序。一个例子是流行的框架 Phonegap。

- **使用 Web 技术的原生应用**：这些框架同样使用常见的 Web 技术，如 HTML 和 JavaScript（准确地说，它们模仿使用 JavaScript 和 HTML）来创建原生应用。一个例子是流行的框架 Titanium Appcelerator。

使用这些策略创建的应用存在性能问题。基于 WebView 的应用速度较慢，因为它们使用 DOM，而 DOM 操作代价高昂，这会导致性能问题。正如 Flipboard 的一篇博客文章（参见 [`http://engineering.flipboard.com/2015/02/mobile-web/`](http://engineering.flipboard.com/2015/02/mobile-web/)）所述：“你无法使用 DOM 构建一个 60fps 的滚动列表视图。”这是通过这种技术开发的应用的 fundamental 问题之一：虽然开发时间可能很快，但最终会带来迟钝的用户体验。

另一种策略，即框架模仿 JavaScript 和 HTML，并将它们转换为原生代码，则面临着其他挑战。尽管最终的应用本质上是原生的，但在从 JavaScript 到原生的转换过程中存在一个基本问题：它运行在主线程上。在这些应用中，你始终直接与原生对象交互，这再次导致了缓慢迟钝的体验。

React Native 从根本上不同于这两种方法。它将所有布局放在单独的线程上运行，你的主线程可以自由更新 UI，这使得动画和 UI 渲染流畅，就像 100% 纯原生应用一样。React Native 使用 JavaScriptCore 框架来运行 JavaScript。在 iOS 7 中，Apple 为 JavaScriptCore 引入了原生的 Objective-C API。这个框架允许 JavaScript 和 Objective-C 相互通信。这意味着你可以从 Objective-C 创建并调用 JavaScript 函数，或者从 JavaScript 回调到 Objective-C。这一切都运行得非常完美。

React Native 在另一个方面也有所不同。正如你在 Hello World 示例中所见，你像使用 React 一样用 JavaScript 编写一个组件，只是不使用 HTML `div`，而是使用像 `View` 和 `Text` 这样的标签。在 iOS 应用的情况下，一个 `View` 基本上就是一个 `UIView`。

## 弹出 React Native 应用程序

在我们开始探索应用程序结构之前，我们必须将应用程序从 Expo 项目中弹出（参见图 2-9）。除非必要，否则你不应该将应用从 Expo 环境中弹出。我们在这里这样做是为了理解 `create-react-native` 是如何工作的。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig9_HTML.jpg](img/346704_2_En_2_Fig9_HTML.jpg)

**图 2-9** 弹出 Expo 应用程序

```bash
yarn eject
```

这将在仓库中为 iOS 和 Android 创建两个文件夹。如果你打开 HouseShare 项目，它看起来像一个普通的 Xcode 项目。它有以下文件夹结构：

```
|ios
|- HouseShare
|- HouseShare.xcodeproj
|- HouseShareTests
|android
node_modules
App.js
App.test.js
index.js
package.json
yarn.lock
```

> **注意**：此处定义的文件夹结构可能会随着框架的发展而更改或修改，但大部分功能保持不变。

如果你在 Xcode 中打开该项目，它将具有不同的文件夹结构。Xcode 中的“文件夹”实际上是组，不一定像我们在 Finder 中看到的那样链接到文件夹。

- **iOS**：`iOS` 文件夹包含两个文件夹和一个文件。如前所述，有一个 `HouseShare` 文件夹，其中包含所有 Objective-C 代码，例如 `AppDelegate`、`Images.xcassets`、`Info.plistLaunchScreen.xib` 和其他文件。另一个文件夹是 `HouseShareTests`，所有测试用例都位于此处。最后，还有你的 Xcode 项目文件 `HouseShare.xcodeproj`，用于加载到 Xcode 中以构建应用程序。

- **package.json**：此文件夹包含关于应用的元数据，当你运行 `npm install` 时，它将安装所有依赖项。如果你熟悉 Ruby，它类似于 Gemfile。

- **node_modules**：`package.json` 中提到的所有 Node 模块都将被下载到此文件夹。此文件夹还包含 React Native 框架的代码。

- **App.js**：这是你开始编程应用的文件。

- `AppDelegate.m`：这是任何 iOS 应用的起点。

- `Android`：React Native 也支持 Android 开发。你所有的原生 Android 代码都位于此文件夹中。

让我们从 `HouseShare/ios/HouseShare/AppDelegate.m` 打开 `AppDelegate.m` 文件：

```
#import "AppDelegate.h"
#import 
#import 
@implementation AppDelegate
- (BOOL)application:(UIApplication ∗)application didFinishLaunchingWithOptions:(NSDictionary ∗)launchOptions
{
NSURL ∗jsCodeLocation;
jsCodeLocation = [[RCTBundleURLProvider sharedSettings] jsBundleURLForBundleRoot:@"index" fallbackResource:nil];
RCTRootView ∗rootView = [[RCTRootView alloc] initWithBundleURL:jsCodeLocation
moduleName:@"HouseShare"
initialProperties:nil
launchOptions:launchOptions];
rootView.backgroundColor = [[UIColor alloc] initWithRed:1.0f green:1.0f blue:1.0f alpha:1];
self.window = [[UIWindow alloc] initWithFrame:[UIScreen mainScreen] bounds];
UIViewController ∗rootViewController = [UIViewController new];
rootViewController.view = rootView;
self.window.rootViewController = rootViewController;
[self.window makeKeyAndVisible];
return YES;
}
@end
```

`RCTRootView` 是 React Native 提供的一个 Swift 类，它继承自 iOS 的 `UIView` 类。它接收你的 JavaScript 代码并执行它。它还会加载 `index 包` URL，该 URL 包含了你在 `App.js` 中编写的代码以及 React Native 框架添加的程序。

> `注意`：弹出后，你需要使用 Xcode 来运行 iOS 应用，使用 Android Studio 来运行 Android 应用。

要开始，在终端上运行 `yarn start`，如图 2-10 所示。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig10_HTML.jpg](img/346704_2_En_2_Fig10_HTML.jpg)

图 2-10

在不使用 Expo 的情况下启动应用程序

现在打开 `HouseShare.xcodeproj`。这个 Xcode 项目文件将在 Xcode 中打开你的项目。接下来，让我们在 iOS 模拟器中加载你的应用程序。要构建你的应用程序并将其加载到模拟器中，只需点击左上角的运行按钮（或执行 `Command + R`），如图 2-11 所示。这将编译、构建并在 iOS 模拟器中启动你的项目。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig11_HTML.jpg](img/346704_2_En_2_Fig11_HTML.jpg)

图 2-11

使用 Xcode 构建应用程序

这将打开模拟器，你可以看到应用正在运行。

## 调试

### 使用 React Native 进行调试

使用 React Native 进行调试与调试 Web 应用的方法一致；简而言之，这非常简单。要访问调试选项，请通过从`硬件`菜单中选择`分享手势`来共享模拟器。这将打开一个菜单，提供多种调试选项，如图 2-12 所示。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig12_HTML.jpg](img/346704_2_En_2_Fig12_HTML.jpg)

`图 2-12` React Native 应用程序的调试选项

对于最终构建版本，您必须禁用此菜单，因为您的最终用户不应看到这些选项。要禁用它，请在 Xcode 中打开项目，然后依次选择`Product` ➤ `Scheme` ➤ `Edit Scheme`（或按 `Command + <`）。接着从左侧菜单中选择`运行`,并将`构建配置`更改为`发布`。

让我们回顾一下图 2-12 中显示的每个选项。

#### 重新加载

`重新加载`选项无需重新编译项目，即可使用最新的 React Native 代码刷新模拟器屏幕。这可以通过两种方式完成：从菜单中选择`重新加载`选项，或按 `Command + R`。这将重新加载 JavaScript 代码中的所有更改。在 Swift 或 Objective-C 文件中进行的任何更改都不会生效，因为这些更改需要重新编译。此外，如果您添加了任何资源（如图像），则需要重新启动应用程序。

#### 在 Chrome 中进行调试

这是调试用 React Native 编写的 JavaScript 代码的最佳且最常用的选项之一。与 Web 应用一样，您可以在 Chrome 中调试 React Native 应用程序。当您点击`在 Chrome 中调试`时，它会在 Chrome 中打开 `http://localhost:8081/debugger-ui`（图 2-13）。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig13_HTML.jpg](img/346704_2_En_2_Fig13_HTML.jpg)

`图 2-13` 在 Chrome 中进行调试

安装 `React Developer Tools`，这是一个用于调试 React 应用程序和 React Native 代码的 Chrome 扩展程序。它允许您在 Chrome 开发者工具中检查 React Native 组件层次结构。要安装它，请访问 Chrome 网上应用店或访问 [`https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi?hl=en`](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi%253Fhl%253Den.)。扩展程序安装完成后，在 Chrome 浏览器中按 `Command + Option + J` 或选择`视图` ➤ `开发者` ➤ `开发者工具`，以访问开发者工具控制台。

您将在 Chrome DevTools 中看到一个名为 `React` 的新标签页。这会显示已渲染到页面上的根 React 组件，以及它们最终渲染出的子组件。您还可以查看 props、state、组件和事件监听器，如图 2-14 所示。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig14_HTML.jpg](img/346704_2_En_2_Fig14_HTML.jpg)

`图 2-14` 在 Chrome DevTools 中进行调试

查看图 2-15，您可以看到与 Xcode 中类似的层次结构：Hello World 被包裹在 `RCTText` 中，而后者又被包裹在 `RCTview` 中。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig15_HTML.jpg](img/346704_2_En_2_Fig15_HTML.jpg)

`图 2-15` 在 Chrome DevTools 中使用 React 标签调试应用程序

#### 在 Safari 中进行调试

如果您没有 Chrome，也可以使用 Safari 进行调试，但对于调试 React Native 应用程序，Chrome 是首选。

#### 显示性能监视器

许多应用程序会使用大量的动画和图形。这些动画的流畅度由每秒传输帧数 (`FPS`) 定义，这在游戏应用中被广泛使用。当您从菜单中选择 **显示 FPS 监视器** 时，它会在模拟器中显示应用程序的一些属性（见图 2-16）。尽管在您的 `Hello World` 应用程序中您可能发现这些属性用处不大，但对于动画密集型的应用程序来说，它们非常适合防止性能低下，因为性能低下会造成糟糕的用户体验。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig16_HTML.jpg](img/346704_2_En_2_Fig16_HTML.jpg)

**图 2-16** 模拟器中的附加属性

## 检查元素

您还可以从模拟器中检查 `React Native` 元素，这在一定程度上类似于在浏览器中检查元素，尽管您目前无法像在浏览器中那样实时更改属性的值。目前，您可以查看任何对象的样式表属性。点击 **HelloReact!!** 文本（图 2-17），它将打开该元素的详细信息。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig17_HTML.jpg](img/346704_2_En_2_Fig17_HTML.jpg)

**图 2-17** 点击文本查看元素详细信息

该元素的详细信息显示在图 2-18 的左下角。

![../images/346704_2_En_2_Chapter/346704_2_En_2_Fig18_HTML.jpg](img/346704_2_En_2_Fig18_HTML.jpg)

**图 2-18** 字体详细信息

您可以看到 `Hello World` 的字体大小为 25，并且是居中对齐的。

## 总结

在本章中，您了解了 `React Native`。您学习了如何设置 `React Native` 开发环境，并编写了您的第一个应用程序。您还了解了 `Expo` 以及 `React Native` 应用程序的文件夹结构和调试方法。现在，您已经准备好探索使用 `React Native` 为您的 `iOS` 应用程序创建 `UI`。第 3 章将介绍 `Flux` 和 `Redux`，这是一对非常重要的设计模式，通常与 `React Native` 应用程序一起使用。