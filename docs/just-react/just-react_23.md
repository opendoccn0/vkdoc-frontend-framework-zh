# React 入门指南

让我们保持项目文件夹打开。在 VS Code 中，点击资源管理器左侧的“打开文件夹”，然后打开你执行命令并创建`package.json`的文件夹位置。我在`code`文件夹内创建了它。

### 步骤 2：安装 `react` 和 `react-dom`

下一步是安装两个依赖包，即`react`和`react-dom`。`react`和`react-dom`是 React 应用所需的 npm 包。

- `react`包是 React 库本身。它是你的代码所依赖的库，用于生成将在浏览器中运行的 HTML、CSS 和 JS。它是帮助你构建出色用户界面的实际 React 库。

![](img/index-69_1.jpg)

你将`ReactDOM`用作在浏览器中渲染 React 元素的中间人。`react-dom`包帮助你使用`root.render()`将根 HTML 文件放入浏览器。首先，我们使用`ReactDOM`的`createRoot()`方法访问根节点，然后调用`render()`。除了`createRoot()`和`render()`之外，你不会在代码中频繁直接与`ReactDOM`交互。为什么我们需要两个包？React 包与浏览器之间的松耦合是有意义的。我们不在移动设备上使用`ReactDOM`。我们在使用 React 进行移动开发时使用`React-Native`。`React-Native`在那里充当中间人。我们只在 Web 应用中使用`ReactDOM`。

现在让我们安装这两个包。在终端中输入`npm install react react-dom`。参见图 3-3。`npm install`是一个 npm 命令，用于安装一个或多个 npm 包。

***图 3-3.** 安装 `react` 和 `react-dom`

如图 3-3 所示，该命令成功安装了这些包。创建了一个`node_modules`文件夹，其中包含`react`和`react-dom`文件夹。同时，还创建了一个 JSON 文件`package-lock.json`。这些包现在已链接到项目。

在`npm install`过程中，它自动生成了`package-lock.json`。该文件记录了所有已安装包的精确版本，这样即使维护者更新了包，产品也能 100% 可重现。`package-lock.json`包含有关 React 包版本及其依赖项的信息。你可以看到 React 包依赖于三个包：`js-tokens`、`loose-envify`和`scheduler`。

这些包在你运行命令时也已安装。你可以在`node_modules`文件夹中找到它们对应的文件夹。`node_modules`文件夹包含通过 npm 下载的所有库。

到目前为止，我们已经初始化了项目并安装了运行 React 代码所需的 npm 包。如果你查看`package.json`，可以看到它也将`react`和`react-dom`列为依赖项。

### 步骤 3：创建你的索引文件

我们需要创建 HTML 和 JS 文件，作为项目的入口点。你可以在 CODE 文件夹旁边看到“新建文件夹”和“新建文件”图标。点击“新建文件夹”创建一个新文件夹并将其命名为`src`。然后选择`src`文件夹并点击“新建文件”。将其命名为`index.html`。将列表 3-2 中的代码复制到`index.html`中。

***列表 3-2.*** `index.html`

```html
<html>
<body>
  <div id="root"></div>
  <script src="index.js"></script>
</body>
</html>
```

从列表 3-2 可以看出，这个 HTML 文件有一个`id`为`root`的`div`元素。此外，它还引用了我们尚未创建的`index.js`文件。在同一个`src`文件夹下创建一个新文件并将其命名为`index.js`。将列表 3-3 中的代码复制到`index.js`中。

***列表 3-3.*** `index.js`

```javascript
import React from 'react';
import ReactDOM from "react-dom/client";

const root = ReactDOM.createRoot(document.getElementById("root")); 
root.render(
  <React.StrictMode>
    <h1>Just React</h1>
  </React.StrictMode>
);
```

在`index.js`文件中，我们导入了`react`和`react-dom`包。我们使用了`ReactDOM`的`createRoot`和`render`方法在根`div`元素内渲染一个`h1`元素。

这段代码现在能运行吗？不能，浏览器在此阶段还无法理解我们的代码。

让我们继续下一步。

### 步骤 4：设置 Webpack

是时候设置 Webpack 了。如前所述，在 React 应用中，我们会引用大量的代码模块。因此，整个应用包的大小可能会变得很大。Webpack 是一个打包器，用于打包所有 JS 文件。它会遍历应用包并创建一个依赖关系图来映射你的所有模块。

根据该依赖关系图，它会创建一个`bundle.js`文件，然后该文件可以被插入到 HTML 文件中。

让我们安装 Webpack 包并创建一个 Webpack 配置文件。之后我们将进一步探索 Webpack。

要安装 Webpack 包，请返回 VS Code 终端并输入以下命令：

```
npm install webpack webpack-cli webpack-dev-server html-webpack-plugin --save-dev
```

- 我们使用`webpack`包来打包所有代码。
- `webpack-dev-server`包允许我们在开发期间在本地服务器上执行应用程序。
- `webpack-cli`包提供了一组我们在设置项目时可以使用的命令。
- `html-webpack-plugin`是一个 Webpack 插件，用于将打包后的 JS 文件注入到 HTML 文件中。
- 使用`--save-dev`选项确保只将这些包添加为开发依赖项。我们在生产环境中运行应用程序时不需要前面这些包，但在开发环境中需要。

图 3-4 显示了命令的执行过程。同时，你可以看到当前包含 HTML 和 JS 文件的文件夹结构。

![](img/index-72_1.jpg)

***图 3-4.** 安装 Webpack 依赖项*

安装完 Webpack 包后，我们需要设置一个 Webpack 配置文件。在根文件夹（即`package.json`所在的目录）下创建一个名为`webpack.config.js`的文件。然后，从列表 3-4 中复制代码。

**注意** 你可以从根目录运行命令`touch webpack.config.js`来创建此文件。如果通过点击图标从 VS Code 资源管理器创建，它可能会创建在任何子文件夹内。如果发生这种情况，将其拖到根目录。

***列表 3-4.*** `webpack.config.js`

```javascript
const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin');

module.exports = {
  mode: "development",
  entry: path.join(__dirname, "src", "index.js"),
  output: {
    path: path.resolve(__dirname, "dist"),
  },
  devServer: {
    open: true
  },
  plugins: [
    new HtmlWebpackPlugin({
      template: path.join(__dirname, "src", "index.html"),
    }),
  ],
};
```

在第一步中，我们定义了两个变量：`path`和`HtmlWebpackPlugin`。`require`函数将模块映射到相应的变量。`path`变量保存了`path`模块，`HtmlWebpackPlugin`保存了`html-webpack-plugin`模块。`path`是一个原生的 Node.js 模块，允许我们拼接文件路径。

在下一行中，我们为 Webpack 定义了一个入口点。这是 Webpack 进行打包和创建依赖关系图的地方。我们将入口点指向了`index.js`文件。我们还定义了模式为`development`。这很重要，因为它告诉 Webpack 使用其内置的优化功能。接下来，我们定义了一个输出。这告诉 Webpack 将应用打包到哪里。我们将其指定为根文件夹下的一个新文件夹`dist`。`devServer`键可以让你在未输入 URL 的情况下默认启动本地服务器。使用`plugins`键可确保打包后的 JS 被注入到`index.html`中。

我们现在已经为你的应用程序设置了打包功能，这样我们只需向浏览器发送一个 JS 文件。但是，浏览器仍然无法理解你的代码，因为 Webpack 打包的是包含了 JSX 代码以及 ECMAScript 2015（ES6）及更高版本代码的内容。在打包并发送到浏览器之前，你需要将代码转换为浏览器可以理解的内容。让我们在下一步中完成这个任务。

### 步骤 5：设置 Babel



