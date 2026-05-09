# 3. Electron 快速入门

开始使用 `Electron` 可能会让人困惑。文件应该放在哪里？文件应该如何命名？你需要从什么代码开始？你的代码应该如何组织？

幸运的是，`Electron` 的开发者们创建了一个 Github 仓库来帮助我们（也帮助你们）快速上手 `Electron`。我们将使用 `Electron 快速入门` 作为本书中示例应用程序的起点。`Electron 快速入门` 位于 Github 上的 [`https://github.com/electron/electron-quick-start`](https://github.com/electron/electron-quick-start)。请查看此仓库中的代码。它非常简单，并且包含了处理 `Electron` 应用程序基本需求的代码。

编写 `Electron` 渲染进程代码的方式有很多种。你可以使用任意数量的框架：Angular、React、Vue……坦白说，多到无法在此一一列举。我们将这个决定留给你。本书的目标是确保你理解如何为 `Electron` 的主进程和渲染进程编写代码。通过使用像“快速入门”代码这样纯粹的方式，可以专注于 `Electron` 的特性，并为你在此基础上进行构建打下基础。

## 获取快速入门代码

你需要确保电脑上已安装 `Git`、`Node` 和 `npm`，才能基于 `Electron 快速入门` 进行构建。

开发者通常会在他们的系统上有一个用于存放代码项目的目录。通常，可能会有一个 `HOME/Code/` 目录。在本书中，我们假定这是你存放代码的位置。当看到 `HOME/Code/` 时，请记得使用你系统上的实际代码路径。

打开你的终端应用程序。在 Mac OS X 上，该应用程序位于 `应用程序/实用工具` 文件夹中。在 Windows 上，它位于 `开始 | 程序 | 附件 | 命令提示符`，不过你可能更倾向于使用 `Git Bash` 以便更轻松地下载示例。

从你的终端应用程序中，切换到你的 `Code` 文件夹。在你的 `Code` 文件夹中，输入以下命令：

```
git clone https://github.com/electron/electron-quick-start quick-start
```

此命令会在执行命令的路径下的 `quick-start` 文件夹中创建一个 `Electron 快速入门` 仓库的副本。

现在，切换到 `quick-start` 目录：

```
cd quick-start
```

然后清除仓库的历史记录，以便从 `Git` 的角度重新开始：

```
git init
```

你应该会看到类似如下的消息：

```
Reinitialized existing Git repository in /Users//Code//quick-start/.git/
```

Git 仓库和 `npm` 的好处之一是，你无需随时随地携带外部模块代码。我们只需使用以下命令请求 `npm` 安装与此项目关联的 node 模块：

```
npm install
```

现在，你已经准备好在你喜欢的集成开发环境中打开你的新项目了。我们使用的是 Microsoft Visual Studio Code，所以你会在我们的许多截图中看到那个界面。



