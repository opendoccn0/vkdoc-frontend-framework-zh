# 配置 Babel

这一步将配置 Babel。Babel 是一个 JavaScript 编译器，它能够将 ES6 及以上版本的代码转换为可在任何浏览器中运行的 JS 版本，同时也能转换 JSX 代码。

JSX 是我们在 React 中编写 HTML 所使用的语法。浏览器无法理解现代 JS 或 JSX。你用 JSX 和现代 JS 编写代码，而 Babel 负责确保浏览器能够理解这些代码。

![](img/index-74_1.jpg)

## 第 3 章 开始 React

我们将 Babel 称为转译器。转译是一种特殊的编译方式，它将用一种语言编写的源代码转换为另一种抽象级别相似的语言。

回到 VS Code 终端，运行以下命令安装 Babel 包：

```
npm install @babel/core babel-loader @babel/preset-env @babel/preset-react
--save-dev
```

`babel/core` 是 Babel 的核心库，负责执行转译工作。`babel/preset-env` 是一个预设，允许你使用现代 JS 而无需担心浏览器兼容性问题。`babel/preset-react` 的作用类似，但专门针对 JSX 代码。`babel-loader` 则是一个包，它告诉 Webpack 在打包之前如何解释和翻译文件。在 Webpack 构建依赖关系图之前，转换会基于每个文件进行。

请参考图 3-5，我们在此处安装了所有必需的 Babel 包。

**图 3-5.** 安装 Babel

## 第 3 章 开始 React

目前我们已经拥有了所有必需的包。但还缺少一件事，那就是将 Babel 加载器添加到 Webpack 配置中。我们将在下一步中完成。

### 步骤 6：更新 Webpack 以启用转译

正如我之前提到的，在 Webpack 配置中，我们需要使用 Babel 加载器来确保代码在打包之前被转译。为此，请将以下代码添加到 `webpack.config.js` 中。我们在步骤 4 期间已在根目录下创建了这个文件：

```
module: {
  rules: [
    {
      test: /\.?js$/,
      exclude: /node_modules/,
      use: {
        loader: "babel-loader",
        options: {
          presets: ["@babel/preset-env", "@babel/preset-react"],
        },
      },
    },
  ];
}
```

这段代码设置了一条使用 `babel-loader` 的规则。同时，我们通过 `/\.?js$/` 表达式指定仅转译 JS 文件。我们只需要转译自己的代码，而不需要转译 `node_modules` 文件夹。因此在 exclude 部分指定了 `node_modules`。

此外，我们添加了预设 `babel/preset-env` 和 `babel/preset-react`，这样 Babel 就能同时转译 ES6+ 语法和 JSX 代码。

更新 `webpack.config.js` 以包含上述代码。现在，该文件应如代码清单 3-5 所示。

**代码清单 3-5.** `webpack.config.js`

```
const path = require("path");
const HtmlWebpackPlugin = require("html-webpack-plugin");

module.exports = {
  mode: "development",
  entry: path.join(__dirname, "src", "index.js"),
  output: {
    path: path.resolve(__dirname, "dist"),
  },
  module: {
    rules: [
      {
        test: /\.?js$/,
        exclude: /node_modules/,
        use: {
          loader: "babel-loader",
          options: {
            presets: ["@babel/preset-env", "@babel/preset-react"],
          },
        },
      },
    ],
  },
  devServer: {
    open: true,
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: path.join(__dirname, "src", "index.html"),
    }),
  ],
};
```

### 步骤 7：构建并运行！

我们现在进入了构建和运行应用程序的最后一步。为此，请在 `package.json` 中找到 scripts 标签，并按如下方式更新：

```
"scripts": {
  "start": "webpack serve",
  "build": "webpack"
}
```

![](img/index-77_1.png)

## 第 3 章 开始 React

`start` 脚本将使用 Webpack 服务器并在本地运行应用程序。`build` 脚本将创建一个打包文件。

启动 VS Code 终端并运行命令 `npm start`。参见图 3-6。

**图 3-6.** 运行你的应用程序

这将打开 localhost，你可以在浏览器中看到标题 **Just React**。

请参考图 3-7。

![](img/index-78_1.jpg)

## 第 3 章 开始 React

**图 3-7.** 在本地服务器上执行的 React 代码



请记住，我们只提供了一个 `<h1>` 元素及其内容。我们可以在应用运行时修改 `index.html` 或 `index.js` 代码，以添加更多内容。浏览器页面将自动更新并显示我们修改后的内容，无需手动刷新。

**注意：** 现阶段 `index.js` 中的代码可能看起来有些奇怪，尤其是 `<h1>Just React</h1>` 这部分，因为你还没学习如何用 React 编码。目前，你只需理解这是一种添加标题以在浏览器中显示的方式。

在我接下来的章节中解释组件和 JSX 时，你会明白其中的原理。

恭喜！你已经以“困难”的方式开发出了你的第一个 React 应用。

而且整个过程完全由你独立完成！正如前面提到的，本次练习的全部意义在于帮助你理解 React 应用内部是如何工作的。

从现在开始，你可以直接使用 `create-react-app` 命令来为你创建一切。我们接下来将讨论这个。

**注意：** 若要在 VS Code 终端中停止执行，只需在键盘上按下 `Ctrl+C`，然后在终端的提示符下输入 `Y`。你可以使用 `cls` 命令清理控制台。要创建文件夹，请使用 `md` 命令。要进入文件夹，请使用 `cd` 命令。

## 第 3 章：开始 React 化

## `create-react-app`

`create-react-app` 命令是一个工具链，它允许你创建一个 React 应用，而无需担心配置问题。让我们使用这个工具创建一个 React 项目。

在 VS Code 终端中，如果你还没停止执行，请先停止。让我们创建一个新文件夹（`Projects`）。请记住，要在你上一节创建的项目文件夹之外创建它，以避免任何冲突。使用 `文件 > 打开文件夹` 在 VS Code 资源管理器中打开该文件夹。运行以下命令：

```
npx create-react-app just-react
```

Node 包执行（`npx`）是一个 npm 包运行器，你可以用它来运行 NPM 注册表中的任何包，甚至无需安装它。当你安装 Node.js 时，`npx` 会随 `npm` 一起提供。最后一个参数 `just-react` 是我们的项目名称。

该命令需要几分钟才能完成执行。它将安装相当多的包。图 3-8 说明了命令执行完成后 VS Code 资源管理器屏幕的外观。

![图 3-8. create-react-app](img/index-80_1.png)

**图 3-8.** `create-react-app`

如你所见，为你创建了几个 JS 文件，例如 `package.json`、`package-lock.json`、`node_modules` 等。使用 `cd just-react` 命令移动到你的项目文件夹。如果文件没有在 VS Code 资源管理器（左侧）中打开，请单击顶部的 `文件`，然后选择 `打开文件夹`，然后通过这种方式打开项目文件夹。接下来，运行命令 `npm start`。这将在你的浏览器中打开 `localhost` 页面。它将显示 React 徽标以及文本 "Edit `src/App.js` and save to reload"。

**注意：** 要运行命令，如果终端在 VS Code 中不可见，你可以单击顶部的“查看”，然后选择 `终端`。

转到 `src > App.js` 文件。更新文件中的一些内容。例如，你可以将 "Learn React" 文本更新为 "Just React"。让浏览器保持打开状态。你可以看到浏览器会自动刷新并显示新内容。

请参考清单 3-6，其中我刚刚将 "Learn React" 更新为 "Just React"。你可以编辑任何标签或内容。

**清单 3-6.** `App.js`

```javascript
import React, { Component } from "react";

class App extends Component {

render() {

return (

<div className="App">

<header className="App-header">

<p>

Edit <code>src/App.js</code> and save to reload.

</p>

<a

className="App-link"

href="https://reactjs.org"

target="_blank"

rel="noopener noreferrer"

>

Just React

</a>

</header>

</div>

);

}

}

export default App;
```

让我们看看这个渲染是如何工作的。

`index.html` 是我们应用的入口点。在 `public > index.html` 中，你可以看到带有 id `root` 的 `div` 元素。在 `src > index.js` 中，你可以看到以下代码，其中 `ReactDOM` 将 `App` 组件渲染到 `div` 中：

```javascript
const root = ReactDOM.createRoot(document.getElementById('root'));

root.render(

<React.StrictMode>

<App />

</React.StrictMode>

);
```

你可以看到 `index.js` 渲染了 `App` 组件，该组件随后在浏览器中加载了 `App.js` 中的内容。如你所见，它已经导入了组件中所有必需的包。`create-react-app` 工具已经为你预建好了一切。你只需要在此基础上构建你自己的组件。

总结一下，以下几点是我们学到的：

1.  如何使用 `create-react-app` 创建一个新的 React 项目。
2.  `create-react-app` 工具为你配置了一切，
    包括项目初始化、文件创建、包导入、
    Webpack 配置、Babel 配置等。
3.  `index.html` 是应用的入口点。
4.  `index.js` 将 `App` 组件加载到 `index.html` 的 `root` 元素中。
5.  我们在 `App.js` 文件中定义了 `App` 组件。
6.  通过修改 `App.js`（App 组件），你可以更改
    应用内容，并且浏览器会根据更改自动更新
    页面。

**注意：** 要查看你正在使用的 React 版本，请从 VS Code 终端运行命令 `npm ls react`。本书中的示例使用 react `18.1.0`。

当你运行 `create-react-app` 时，它将默认以最新版本创建应用。

让我们继续学习下一节中的组件和 JSX。我们将基于在本节中创建的项目进行构建。

## 组件简介

组件是任何 React 应用的构建块。一个 React 应用的用户界面 (UI) 是一个组件，它可以包含多个组件。一堵砖墙就是一个现实生活中的例子。这里的每一块砖都是一个组件，最终组合成墙这个组件。

组件是一个 JavaScript 类或函数，它可选地接收输入并返回一个 React 元素。该元素描述了 UI 的一部分应如何显示。

下面的例子将有助于说明这一点。

转到你在上一节中创建的项目。转到项目的 `src` 文件夹，将 `App.js` 中的全部代码替换为以下内容。请参考清单 3-7。

**清单 3-7.** `App.js`

```javascript
import './App.css';

function App() {

const handleClick = () => {

alert("Start Reacting");

}; return (

<div className="App">

<button onClick={handleClick}>Just React</button>

</div>

);

}

export default App;
```

你会看到浏览器页面已更新，并且出现了 `Just React` 按钮。

当你点击它时，你会收到一个警报 `Start Reacting`。这个组件 `App` 是一个函数式组件的例子。在这个例子中，该组件没有输入参数。该组件返回以下元素，它描述了 UI 部分应如何显示：

```javascript
<div className="App">

<button onClick={handleClick}>Just React</button>

</div>
```

在 `div` 元素内部，我们添加了一个值为 `Just React` 的按钮元素。`App` 函数返回这个元素。按钮点击会调用一个函数 `handleClick`。这个函数也是 `App` 组件的一部分：

```javascript
const handleClick = () => {

alert("Start Reacting!");

};
```

最后，有一个 `export` 关键字导出了这个组件，以便其他组件可以引用它：

```javascript
export default App;
```

一个组件既包含 UI 元素，也包含其关联的功能。在这里，`App` 组件将 `div` 和 `button` 元素的内容与 `handleClick` 函数结合在了一起。

在 React 中，组件实现了可重用性和模块化。每个组件都有一个任务，并专注于该任务。我们在 React 中有两种类型的组件：类组件和函数组件（你可以使用术语“函数式组件”或“函数组件”，两者都表示相同含义）。当你在本章中深入学习时，你将详细了解组件。



