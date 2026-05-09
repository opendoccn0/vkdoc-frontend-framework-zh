# 第 3 章: 开始 React 之旅

本章的重点是带你踏上 React 之旅。本章的主要目标是教你如何搭建 React 项目以及 React 的基本概念。

我们的第一步是为 React 搭建开发环境。接下来，你将通过手动配置所有设置来创建你的第一个项目。我们将从零开始构建一个 React 应用程序，以了解 React 在后台是如何工作的。在这个过程中，我将向你介绍 Babel 和 Webpack。之后，我们将使用一个名为 `create-react-app` 的工具来创建 React 应用程序。

我们将讨论组件和 JavaScript 可扩展标记语言 (JSX)。

你将学习虚拟 DOM、props 和 state 等概念。我将通过一个示例应用程序来解释这些概念。你将创建一个简单的学生注册表单。你还将学习组件之间如何相互交互。

本章将通过一个示例项目，带你进入组件、JSX、prop、state 等激动人心的世界，并为学习 React 奠定基础。在离开每一节之前，请务必掌握其中的概念和基础知识。在本章结束时，你将能够很好地尝试和学习 React 的各种特性。让我们从搭建软件环境开始。

## 搭建“React”环境

第一步，安装 Visual Studio Code (VS Code)，你可能在第 [1](https://doi.org/10.1007/978-1-4842-8294-6_1) 章时已经完成了安装。下一步是安装 Node。Node 是 JavaScript (JS) 的运行时环境。访问 [`nodejs.org/`](https://nodejs.org/) 并安装最新的 LTS 版本。安装完 Node 后，重启 VS Code。通过点击终端 ➤ 新建终端，你可以在 VS Code 中运行命令。使用命令 `node -v` 可以显示当前 Node 版本。示例请参见图 3-1。

© Hari Narayn 2022
H. Narayn, *Just React!*, [`doi.org/10.1007/978-1-4842-8294-6_3`](https://doi.org/10.1007/978-1-4842-8294-6_3#DOI)

![](img/index-65_1.jpg)

***图 3-1.** VS Code 终端*

**注意** 本书使用的是 Node 16.13.0。我建议使用相同版本，以避免在运行代码时出现任何问题。但是，在构建新项目时，你也可以自由使用当时可用的最新 LTS 版本。下载 16.13.0 版本的直接链接是 [`nodejs.org/dist/v16.13.0/`](https://nodejs.org/dist/v16.13.0/)。在此页面上，根据你的操作系统点击相应的文件链接。例如，对于 Windows x64 机器，请点击 `node-v16.13.0-x64.msi`，文件将开始下载。

## 如何 React？

现在你可以开始创建你的第一个 React 项目了。创建 React 项目最简单的方法是使用 `create-react-app` 命令。使用此命令，你可以设置一个前端构建管道，而无需了解 Babel 或 Webpack 的工作原理。但是，我们不会使用此命令来创建第一个项目。这是因为他需要理解 React 内部是如何工作的。因此，让我们先走这条艰难的路。之后，我们就可以使用强大的工具 `create-react-app` 来创建 React 项目了。

在项目创建过程中，理解每个概念至关重要。在进入下一步之前，请花时间理解每一步。

你正在自行完成所有设置，这将使你能够理解 React 内部是如何工作的。

**注意** 本章中使用的所有代码清单和项目都可以在 GitHub 仓库的 Chapter [3](https://doi.org/10.1007/978-1-4842-8294-6_3) 文件夹中找到。你可以通过本书的产品页面 [`github.com/Apress/Just_React`](https://github.com/Apress/Just_React) 进行查阅。

我们开始吧。打开 VS Code，点击顶部的视图，然后选择终端。这将打开终端。或者，你可以按 Ctrl+` 快捷键来打开终端。然后，在你的本地驱动器上设置你希望放置项目的目录路径。

然后，按照以下步骤操作。

### 第 1 步：初始化项目。

运行 `npm init` 命令。持续按回车键直到命令停止执行。这将目录中创建 `package.json` 文件。请参考图 3-2。

![](img/index-67_1.png)

***图 3-2.** 创建 package.json*

于是，我们使用 `npm init` 命令创建了一个名为 `package.json` 的文件。你可能会问，什么是 Node Package Manager (npm)？什么是 `npm init`？什么是 `package.json`？

npm 是一个包含代码包的包管理工具。你已经在第 [2](https://doi.org/10.1007/978-1-4842-8294-6_2) 章中学习了模块。代码包与之类似。你可以将一个项目打包并作为 Node.js 模块发布到 npm。然后，其他项目可以通过将其安装为依赖项来引用此包。我们可以通过命令行安装这些依赖项。你需要安装 Node.js 才能使用 npm。我们已经在环境搭建过程中安装了 Node.js。NPM 作为此 Node 安装过程的一部分被安装。`package.json` 包含有关项目的信息，例如其名称、版本、描述等。通过你刚刚创建的 `package.json`，你可以看到所有这些信息。该信息采用 JSON 格式，包含键/值对。目前所有值都设置为默认值。请参考代码清单 3-1。

**注意** 打包和发布项目有不同的流程。我们这里不讨论这个问题。这里，我们讨论的是如何将 npm 包安装到我们的项目中。

***代码清单 3-1.*** `package.json`

```
{
  "name": "code",
  "version": "1.0.0",
  "description": "",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
  "author": "",
  "license": "ISC"
}
```

`init` 命令是 initialize（初始化）的简写方式。所以我们在这里做的是使用 npm 初始化项目。结果是 `package.json` 文件，其中包含我们项目的信息。



