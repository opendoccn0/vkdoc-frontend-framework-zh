# 2. 设置你的开发环境

在本章中，我们将设置开始使用 React 构建应用程序所需的一切。配置一个良好的开发环境对于确保工作流程顺畅和优化生产力至关重要。我们将涵盖 `Node.js` 和 `npm` 的安装，使用 `create-react-app` 和 `Vite` 创建你的第一个 React 应用，以及一些有助于简化开发流程的基本工具，包括 `VS Code`、扩展和用于版本控制的 `Git`。

在本章结束时，你将拥有一个完整的、随时可用的 React 开发环境，可以直接开始构建你的应用程序。

## 安装 Node.js 和 npm

`Node.js`^(³) 是一个 JavaScript 运行时，它允许你在本地机器上、在浏览器之外运行 JavaScript。`npm`（Node 包管理器）与 Node.js 捆绑在一起，用于安装库和包，包括 React。以下是设置方法。

### 下载并安装 Node.js

访问 Node.js 官方网站，并为你操作系统下载安装程序。通常有两个版本可供选择：**LTS（长期支持版）** 和 **Current（当前版）**。为了稳定性，通常建议下载 LTS 版本。下载安装程序后，运行它并按照安装提示进行操作。安装程序也会为你设置好 npm。图 2-1 展示了 Node.js 网站的下载部分，并突出显示了 LTS 版本。

![Node.js 网站下载部分](img/637644_1_En_2_Fig1_HTML.jpg)

图片显示了一个用于下载 Node.js 的网页。它突出显示了“预构建安装程序”选项卡，其中包含选择版本、操作系统和架构的选项。选定的版本是适用于运行 ARM64 架构的 macOS 的 v22.11.0 (LTS)。底部有一个绿色的按钮，标有“下载 Node.js v22.11.0”。

**图 2-1** – Node.js 网站显示 LTS 版本下载选项

### 验证安装

安装完成后，你可以通过打开终端（或在 Windows 上打开命令提示符）并运行命令来验证 Node.js 和 npm 是否正确安装。清单 2-1 演示了如何检查 Node.js 和 npm 的已安装版本。图 2-2 为这些命令提供了示例输出。

![Node.js 和 npm 版本的终端输出](img/637644_1_En_2_Fig2_HTML.jpg)

MacBook Pro 上的一个终端窗口显示了检查 Node.js 和 npm 版本的命令。Node.js 版本是 23.3.0，npm 版本是 10.9.1。

**图 2-2** – 在终端中验证 Node.js 和 npm 版本的输出

```bash
node -v
npm -v
```

**清单 2-1** – 验证 Node 和 npm 的版本

你应该会看到 Node.js 和 npm 的版本号。如果没有看到，可能意味着安装时出现了问题，你可能需要尝试重新安装，或者查阅 Node.js 文档以获取故障排除提示。

**提示**

如果你是命令行新手，可以从练习简单的命令开始，比如使用 `cd` 切换目录，或使用 `ls`（在 Windows 上是 `dir`）列出文件。基本的命令行技能将使你成为更高效的开发者。

### 更新 Node.js 和 npm

如果你已经安装了 Node.js，你可能希望更新到最新版本，以确保与最新的包和功能兼容。要更新 npm，可以运行清单 2-2 中所示的命令。图 2-3 显示了使用终端更新 npm 的输出。

![更新 npm 的终端输出](img/637644_1_En_2_Fig3_HTML.jpg)

一个终端窗口显示正在执行命令 `npm install -g npm`。它显示了一条关于使用 `require()` 加载 ES 模块的 ExperimentalWarning，指出此功能是实验性的，可能会发生变化。该过程在 1 秒内更新了 18 个包。此外，还有 25 个包正在寻求资金支持，并建议运行 `npm fund` 以获取详细信息。

**图 2-3** – 将 npm 更新到最新版本的终端输出

```bash
npm install -g npm
```

**清单 2-2** – 更新 npm

要更新 Node.js，请访问 Node.js 网站并下载最新的安装程序，或者使用诸如 **nvm（Node 版本管理器）** 之类的工具，它允许你在多个 Node.js 版本之间切换。

## 使用 `create-react-app` 创建 React 应用

`create-react-app`^(⁴) 工具是一种广受欢迎的、对初学者友好的 React 项目搭建方式。它能帮你处理初始配置和设置，让你可以立即专注于构建功能。接下来，我们一起来使用 `create-react-app` 创建一个 React 应用。

### 创建你的第一个 React 应用

在终端中，导航到你想要创建项目的文件夹。例如，如果你想在“Projects”文件夹中创建项目，可以使用清单 2-3 所示的命令。

```bash
cd ~/Projects
```

接下来，运行清单 2-4 中的命令来创建一个新的 React 应用。

```bash
npx create-react-app my-first-app
```

将 `my-first-app` 替换为你想要的项目名称。`npx` 命令是一个随 npm 一起提供的包运行工具，它允许你执行包而无需全局安装。图 2-4 展示了运行 `npx create-react-app` 命令并提示用户继续时的终端输出。

![运行 npx create-react-app 时的初始终端输出](img/637644_1_En_2_Fig4_HTML.jpg)

一个终端窗口显示了一条使用 `npx create-react-app my-first-app` 创建新 React 应用的命令。它显示了一条关于使用 CommonJS 加载 ES 模块的实验性警告。终端提示用户安装 `create-react-app@5.0.1` 包，并要求确认是否继续：`Ok to proceed? (y)`。

**图 2-4**：运行 `npx create-react-app` 时的初始终端输出，提示用户确认

输入 `y` 以继续。执行完成后，将出现一条成功消息，提供有关你可以使用的可用命令的详细信息。图 2-5 显示了此成功消息的示例。

![初始化新 React 应用后的成功消息](img/637644_1_En_2_Fig5_HTML.jpg)

终端窗口显示在指定目录成功创建了一个名为 `my-first-app` 的项目。它列出了几个 npm 命令：`npm start` 用于启动开发服务器，`npm run build` 用于为生产环境打包应用，`npm test` 用于启动测试运行器，以及 `npm run eject` 用于移除该工具并将依赖项复制到应用目录中。它还建议从 `cd my-first-app` 和 `npm start` 开始。消息以 `Happy hacking!` 结束。

**图 2-5**：初始化新 React 应用后的成功消息，列出了可用命令

### `create-react-app` 的作用

此命令会创建一个项目文件夹（`my-first-app`），安装所有必要的依赖项，并配置初始文件结构。在项目文件夹内，你会看到诸如 `src`（存放源代码的地方）和 `public`（包含 `index.html` 等静态文件）之类的文件夹。图 2-6 展示了运行 `create-react-app` 命令后项目文件夹的结构。

![新创建的 React 应用项目文件夹的文件结构](img/637644_1_En_2_Fig6_HTML.jpg)

文件资源管理器窗口显示了目录结构。左窗格列出了“收藏夹”下的文件夹，包括“应用程序”、“桌面”、“文稿”、“下载”等。中间窗格突出了“Projects”文件夹，其中包含 `my-first-app`。右窗格显示了 `my-first-app` 的内容，包括 `node_modules`、`public`、`src` 文件夹以及 `package-lock.json`、`package.json` 和 `README.md` 文件。

**图 2-6**：新创建的 React 应用项目文件夹的文件结构，包含 `src` 和 `public` 目录

注意：`create-react-app` 针对简单易用进行了优化，使其成为新项目或刚接触 React 的开发者的绝佳选择。

### 理解项目结构

创建应用后，进入项目文件夹并列出文件。该项目包含的文件如：

*   `src/index.js`：React 应用的入口点
*   `src/App.js`：主应用组件，是开始编辑的好地方
*   `public/index.html`：应用的 HTML 模板

这些文件和文件夹都已为你设置好，让你可以专注于编码，而不是配置。图 2-7 突出显示了 `src` 文件夹的内容，而图 2-8 则展示了 `public` 文件夹的结构。

![public 文件夹的结构](img/637644_1_En_2_Fig8_HTML.jpg)

显示了名为 `my-first-app` 的项目文件目录结构。主目录包含文件夹和文件，包括 `node_modules`、`package-lock.json`、`package.json`、`public`、`README.md` 和 `src`。`public` 文件夹已打开，显示 `favicon.ico`、`index.html`、`logo192.png`、`logo512.png`、`manifest.json` 和 `robots.txt` 等文件。

图 2-8：新创建的 React 应用中 `public` 文件夹的文件结构

![](img/637644_1_En_2_Fig7_HTML.jpg)

显示了名为 `my-first-app` 的项目文件目录结构。主目录包含文件夹和文件：`node_modules`、`package-lock.json`、`package.json`、`public`、`README.md` 和 `src`。`src` 文件夹被突出显示，并包含文件：`App.css`、`App.js`、`App.test.js`、`index.css`、`index.js`、`logo.svg`、`reportWebVitals.js` 和 `setupTests.js`。

图 2-7：新创建的 React 应用中 `src` 文件夹的文件结构

### 运行开发服务器

要启动开发服务器，请使用清单 2-5 中所示的命令。

```
cd my-first-app
npm start
```

![](img/637644_1_En_2_Fig9_HTML.jpg)

终端输出显示名为 `my-first-app` 的 React 应用编译成功。它提供了用于查看应用的本地和网络 URL：`http://localhost:3000` 和 `http://192.168.0.217:3000`。一条注记表明开发构建未优化，并建议使用 `npm run build` 进行生产构建。一条警告突出显示了 `babel-preset-react-app` 导入了一个未声明的包的依赖问题，建议将其添加到 `devDependencies` 中以避免潜在错误。

图 2-9：启动 React 开发服务器后的终端输出

此命令会启动一个本地开发服务器，并在浏览器中打开你的应用，地址为 `http://localhost:3000`。你代码中的任何更改都会自动在浏览器中重新加载，让你能即时看到更新。图 2-9 显示了启动开发服务器时的终端输出，图 2-10 则显示了浏览器中默认的 React 应用。

![](img/637644_1_En_2_Fig10_HTML.jpg)

一个网络浏览器显示位于 `localhost:3000` 的本地开发服务器，React 标志居中显示。标志下方文字提示 `Edit src/App.js and save to reload`。还有一个标有 `Learn React` 的链接可见。

图 2-10：在浏览器中通过 `http://localhost:3000` 运行的默认 React 应用

### 停止服务器

要停止开发服务器，请转到运行服务器的终端，然后按 `Ctrl+C`（在 macOS 上为 `Cmd+C`）。这将停止服务器并释放端口供其他用途使用。

提示：具有自动重载功能的本地开发服务器是实时查看更改的好方法。完成当天工作后，请记得停止服务器。

## 使用 Vite 的替代方案

`Vite`^(⁵) 是一种更新的构建工具，可为现代 JavaScript 应用提供更快的开发和更好的优化。虽然 `create-react-app` 非常适合初学者，但对于寻求更快构建时间（尤其是在大型项目中）的开发者来说，Vite 是一个替代方案。

### 安装 Vite 并创建项目

要使用 Vite 创建一个新的 React 项目，请执行如代码清单 2-6 所示的命令。

```
npm create vite@latest my-vite-app -- --template react
cd my-vite-app
npm install
```

代码清单 2-6 使用 Vite 创建新项目

![](img/637644_1_En_2_Fig11_HTML.jpg)

终端窗口显示了使用 React 模板创建新 Vite 应用的命令：`npm create vite@latest my-vite-app --template react`。其中包含一条关于使用 CommonJS 模块和 ES 模块的警告，表明这是一个实验性功能。提示询问是否继续安装 `create-vite@0.6.1` 包，并提供确认选项 `(y)`。

图 2-11 使用 Vite 创建新 React 项目过程中的终端输出

在此过程中，系统会提示你输入 `y` 继续。完成后，终端将显示“完成”消息以及关于新项目可用命令的详细信息。图 2-11 展示了运行 Vite 项目创建命令时的终端输出，图 2-12 则显示了安装成功后的完成消息。

![](img/637644_1_En_2_Fig12_HTML.jpg)

终端窗口显示了使用 React 模板创建 Vite 应用的过程。展示了已执行的命令：`npx create-vite my-vite-app --template react`，随后是进入项目目录并使用 `npm install` 和 `npm run dev` 安装依赖的说明。一条关于在 CommonJS 中加载 ES 模块的警告被记录。该过程添加了 248 个包，审计了 249 个，其中 102 个包寻求资助，发现零个漏洞。

图 2-12 设置 Vite 项目后的完成消息和可用命令

### 运行 Vite 开发服务器

要启动 Vite 开发服务器，请使用代码清单 2-7 所示的命令。

```
npm run dev
```

代码清单 2-7 运行开发服务器

![](img/637644_1_En_2_Fig13_HTML.jpg)

终端窗口显示了 Vite 应用的构建过程。执行了命令 `npm run dev`，启动了 Vite 版本 6.0.1，该版本在 235 毫秒内准备就绪。本地服务器可通过 `http://localhost:5173/` 访问。说明包括使用 `--host` 暴露网络，以及按 `h + enter` 获取帮助。

图 2-13 启动 Vite 开发服务器后的终端输出

终端将输出一个本地服务器 URL，通常是 `http://localhost:5173/`，你的应用可以通过该地址访问。与 create-react-app 一样，Vite 支持热重载，使你能在浏览器中即时看到代码更改后的效果。图 2-13 显示了启动开发服务器后的终端输出，图 2-14 则展示了浏览器中的默认 Vite + React 应用。

![](img/637644_1_En_2_Fig14_HTML.jpg)

一个网页界面，顶部显示了 Vite 和 React 的 logo。logo 下方文本显示“Vite + React”。一个计数器显示“count is 0”。说明文字为：“编辑 `src/App.jsx` 并保存以测试 HMR。”底部的提示建议点击 logo 了解更多信息。

图 2-14 在 `http://localhost:5173` 的浏览器中显示的 Vite + React 应用

### Vite 与 create-react-app 的对比

与 create-react-app 相比，Vite 提供了更卓越的性能，因为它利用 ES 模块进行打包和热模块替换（HMR），这显著优化了开发速度。在配置方面，Vite 更加灵活，允许更大的定制化。然而，与 create-react-app 更直接的配置相比，这种灵活性可能需要对高级用例进行额外设置。

注意：如果你的项目需要复杂的配置或第三方集成，与 create-react-app 相比，Vite 可能需要额外的设置。在决定使用哪种工具之前，请考虑你的项目需求。

## React 开发必备工具

一个完善的开发环境包括能够提高生产力和代码质量的工具。让我们设置一些基本工具来增强你的 React 工作流程。

### Visual Studio Code (VS Code)

`VS Code`^(6) 是由微软开发的一款轻量级且功能强大的代码编辑器。它具有高度的可定制性，其扩展几乎支持包括 React 在内的所有编程语言。

*   **下载并安装 VS Code**

    访问 Visual Studio Code 网站，下载适用于你操作系统的安装程序。按照屏幕上的说明完成安装。

*   **基本配置**

    打开 VS Code 并调整你的设置，例如主题、字体大小和默认格式化选项。这些配置将改善你的工作流程和编码舒适度。

提示：`VS Code` 的集成终端让你无需离开编辑器即可运行终端命令，从而方便地管理你的开发工作流程。

### React 开发推荐扩展

为了充分利用 VS Code，以下是一些推荐的扩展：

*   **ESLint**：通过识别语法错误和执行编码标准，帮助你保持代码清洁和一致。

*   **Prettier**：自动格式化你的代码，确保一致性和可读性。

*   `ES7 React/Redux/GraphQL/React-Native Snippets`：为 React 添加有用的代码片段，使创建组件和导入模块更快捷。
*   `Bracket Pair Colorizer`：通过颜色编码帮助你匹配开闭括号，对于复杂的嵌套代码非常有用。
*   `GitLens`：为 VS Code 添加 Git 超能力，使在编辑器内管理版本控制更加容易。

注意：像 `ESLint` 和 `Prettier` 这样的扩展有助于强制执行代码标准，减少错误并确保代码库更整洁。

## 设置 Git 进行版本控制

`Git` 是一个版本控制系统，允许你跟踪代码的更改、与其他开发者协作，并在必要时回滚到之前的版本。如果你在开发个人项目，Git 对于管理代码历史记录非常宝贵；如果你在协作开发，它对于实现无缝团队协作至关重要。

### 下载并安装 Git

访问 Git 网站下载并安装适用于你操作系统的 Git。按照安装说明进行操作。图 2-15 显示了 Git 下载页面。

![图 2-15](img/637644_1_En_2_Fig15_HTML.jpg)

该图片是一个标题为“Downloads”的 Git 软件网页部分。它提供了针对 macOS、Windows 和 Linux/Unix 的下载选项，并包含指向旧版本和 GitHub 上 Git 源代码仓库的链接。一个高亮显示的框显示了最新源代码版本 2.47.1，发布日期为 2024-11-25，以及一个“Download for Mac”按钮。下方有“GUI Clients”和“Logos”部分，提供了内置 GUI 工具以及 PNG 和 EPS 格式的可用 Git logo 的信息，并附有查看更多内容的链接。“Git via Git”部分包含一条从 GitHub 克隆 Git 仓库的命令，并提及可通过 Web 界面访问该仓库。

图 2-15 用于选择合适版本的 Git 网站下载页面

### 初始 Git 配置

安装完成后，打开终端并配置你的姓名和邮箱（这些信息将与你的 Git 提交相关联）。列表 2-8 展示了如何使用用户名和邮箱地址配置 `Git`。

```
git config --global user.name "Your Name"
git config --global user.email your.email@example.com
```

列表 2-8 使用用户名和邮箱地址配置 Git

完成设置后，你可以运行 `git config --global --list` 来验证用户凭据是否已成功配置，如图 2-16 所示。

![图 2-16](img/637644_1_En_2_Fig16_HTML.jpg)

一个终端窗口，显示了执行命令 `git config --global --list` 的结果。它展示了全局 Git 配置设置，包括 `user.name` 设置为 "Nitesh Upadhyaya" 和 `user.email` 设置为 "niteshupadhyaya@gmail.com"。终端提示符在底部可见。

图 2-16 终端输出显示 Git 中的用户名和邮箱配置

### 初始化一个 Git 仓库

要初始化一个 Git 仓库，请导航到你的项目目录并运行如列表 2-9 所示的命令。

```
git init
```

列表 2-9 初始化 Git 仓库

该命令会在你的项目文件夹中初始化一个空的 Git 仓库，并建立必要的 `.git` 目录。图 2-17 展示了运行 `git init` 命令后的终端输出，该输出还提供了为仓库设置默认分支名称的指导。

![图 2-17](img/637644_1_En_2_Fig17_HTML.jpg)

一个终端窗口，显示使用命令 `git init` 初始化 Git 仓库的过程。输出包含关于默认分支名称 'master' 的警告，并建议使用 'main' 和 'trunk' 等替代名称。还提供了使用 `git config --global init.defaultBranch <name>` 更改默认分支名称，以及使用 `git branch -m <name>` 重命名分支的说明。仓库已在目录 `/Users/niteshupadhyaya/Projects/my-first-app/my-vite-app/.git/` 中初始化。

图 2-17 在项目目录中初始化 Git 仓库后的终端输出

### 基本 Git 工作流程

**暂存更改**：将你的更改添加到暂存区，如列表 2-10 所示。

```
git add .
```

列表 2-10 暂存已修改的文件

**提交更改**：使用一条描述更新内容的消息提交你的更改，如列表 2-11 所示。图 2-18 展示了暂存和提交更改后的终端输出。

```
git commit -m "Initial commit"
```

列表 2-11 提交更改

![图 2-18](img/637644_1_En_2_Fig18_HTML.jpg)

一个终端窗口，显示一个名为 "my-vite-app" 的项目的 Git 命令序列。用户使用 `git add .` 添加文件，并使用 `git commit -m "Initial commit"` 提交它们。输出显示 13 个文件被更改，新增了 4611 行，列举了诸如 `.gitignore`、`README.md`、`index.html` 以及各种配置和源文件。

图 2-18 暂存更改并提交初始提交后的终端输出

**推送到远程仓库（可选）**：如果你使用的是像 GitHub 这样的平台，在那里创建一个仓库并推送你的代码，如列表 2-12 所示。

```
git remote add origin https://github.com/yourusername/my-first-app.git
git push -u origin main
```

列表 2-12 推送到仓库

> **提示**：使用有意义的提交消息。清晰的提交历史可以让你更轻松地跟踪更改并了解项目进展。

## 总结

到目前为止，你应该已经掌握了使用 React 构建应用所需的一切。我们已经涵盖了设置开发环境的基本步骤，从安装 Node.js 和 npm（React 开发的基础工具）开始。然后，我们探讨了初始化新 React 项目的两种流行方法：**使用 create-react-app**（这是 Facebook React 团队提供的久经考验的方法）和 **Vite**（一种现代化、快速且固执己见的替代方案，旨在优化更流畅的开发体验）。

此外，我们还配置了 **VS Code** 作为你的 IDE，安装了必要的扩展以提高生产力，并确保安装了 Git 用于版本控制，以便你可以跟踪更改并无缝协作。这些工具和工作流程旨在赋能你，让你能够专注于构建应用程序，而无需担心设置方面的麻烦。

在下一章中，我们将深入探讨 React 的核心概念：组件、属性和状态。它们是任何 React 应用程序的构建块，使你能够创建动态、交互式的界面。环境现已完全配置好，你可以开始尝试编写 React 代码了。那么，让我们更深入地了解是什么让 React 成为如此强大的前端开发库吧！

脚注 1   2   3   4   5