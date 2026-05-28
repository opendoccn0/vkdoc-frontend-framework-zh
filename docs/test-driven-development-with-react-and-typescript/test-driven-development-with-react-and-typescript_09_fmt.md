# 5. 项目设置

在深入本书核心内容之前，建立必要的基础设施至关重要。在本章中，我们将重点设置关键组件，为项目奠定基础。首先，我们将使用 `create-react-app` 创建项目代码库和骨架结构。其次，我们将集成 `Material UI` 框架以简化用户界面的开发。最后，我们将配置 `Cypress` 端到端 UI 测试框架。

这些设置对于确保我们后续讨论的坚实基础，并实现高效的开发和测试流程至关重要。让我们从建立这些基本基础设施开始，为后续章节的成功做好准备。

## 应用需求

在本书中，我们将从头开始开发一个 Web 应用程序。我们将其命名为 `Bookish`；顾名思义，这是一个关于 `书籍` 的简单应用程序。在该应用中，用户可以拥有一个书籍列表，并可以通过关键字搜索书籍，用户还可以导航到书籍详情页面，查看书籍的 `描述`、`评论` 和 `排名`。我们将以迭代的方式完成部分功能，并在过程中应用 `验收测试驱动开发 (ATDD)`。

在该应用中，我们将开发几个典型功能，包括书籍列表和书籍详情页面，以及搜索和评论功能。

### 功能 1 – 书籍列表

在现实中，一个功能的粒度通常比本书中描述的要大得多。通常，一个功能内会包含多个用户故事，例如书籍列表、分页、书籍列表的样式等。这里我们先假设每个功能只有一个用户故事。

我们可以用以下形式描述用户故事：

> **作为一名** 用户，**我想要** 看到书籍列表，**以便** 我能学到新知识

这种描述用户故事的格式被广泛使用，并且有几个优点。以 "作为一名" 开头，强调了将从这个功能中受益的用户，而 "我想要" 则解释了用户将如何与系统交互。最后一句 "以便" 描述了该功能的商业价值。

通过遵循这种格式，我们不得不从利益相关者的角度来看待故事，并向业务分析师和开发人员传达用户故事最重要、最有价值的部分。

验收标准如下：

- 假设系统中有 `10` 本书，用户应该在页面上看到 `10` 个条目。

- 在每个条目中，应显示以下信息：书名、作者、价格、评分。

验收标准有时可以写成以下格式：

```
给定 图书馆中有 `10` 本书
当 用户访问首页
那么 他/她将在页面上看到 `10` 本书
并且 每本书应至少包含 `名称`、`作者`、`价格` 和 `评分`
```

`给定` 子句说明了应用程序的当前状态；`当` 意味着用户触发了某个操作，例如点击按钮或导航到页面；`那么` 是一个断言，表明应用程序的预期表现。

### 功能 2 – 书籍详情

我们的第二个功能是实现书籍详情页面：

> **作为一名** 用户，**我想要** 查看一本书的详细信息，**以便** 我能快速了解它的内容

验收标准如下：

- 用户点击书籍列表中的某个条目，并被重定向到详情页面。

- 详情页面显示书名、作者、价格、描述以及任何评论。

### 功能 3 – 搜索

第三个功能是实现按名称搜索，可描述如下：

> **作为一名** 用户，**我想要** 通过名称搜索书籍，**以便** 我能快速找到我感兴趣的书

验收标准如下：

- 用户输入 `Refactoring` 作为搜索词。

- 书籍列表中只显示名称中包含 `Refactoring` 的书籍。

### 功能 4 – 书籍评论

然后，我们需要在详情页面的其他部分之外显示评论信息：

> **作为一名** 用户，**我希望能够** 为我之前读过的书添加评论，**以便** 有相同兴趣的人可以决定这本书是否值得一读

对应的验收标准如下：

- 用户可以在详情页面上阅读评论。

- 用户可以为特定书籍发布评论。

- 用户可以编辑他们已发布的评论。

所有需求都已明确定义，我们可以开始项目设置了。

## 创建项目

首先，让我们进行一些必要的软件包安装和配置。确保你已在本地安装了 `node`（至少需要 node >= 8.10 和 npm >= 5.6）。之后，你可以使用 `npm` 来安装构建 `Bookish` 应用所需的工具（我们在前一章已经介绍过这部分，如果你还没看，可以去查阅一下）。

### 使用 `create-react-app`

安装完成后，我们可以使用 `create-react-app` 包来创建项目：

```
npx create-react-app bookish-react --template typescript
```

`create-react-app` 默认会安装 `react`、`react-dom` 以及名为 `react-scripts` 的命令行工具。此外，它还会自动下载这些库及其依赖项，包括 `webpack`、`babel` 等。使用 `create-react-app`，我们无需进行任何配置即可启动并运行应用程序。

创建过程结束后，按照控制台日志的提示，我们可以进入 `bookish-react` 文件夹并运行 `npm start`，此时应该能看到如图 5-1 所示的界面。

```
cd bookish-react
npm start
```

![](img/510354_2_En_5_Fig1_HTML.jpg)

*输出窗口的截图，显示 `bookish-react` 审查编译成功并运行 `npm start`。其中包含本地和网络 URL。下方有一条注释说明开发构建未优化。*

**图 5-1** – 在终端中启动应用程序

浏览器中会自动打开一个新标签页，地址为：`http://localhost:3000`。用户界面应如图 5-2 所示。

![](img/510354_2_En_5_Fig2_HTML.jpg)

*标题为 React App 的输出窗口截图。浏览器标签页中的地址是 `http://localhost:3000`。页面中央的 UI 包含一个 URL `Edit src/App.tsx and save to reload.`。URL 下方是带下划线的 `Learn React`。*

**图 5-2** – 在浏览器中运行的应用程序

### 项目文件结构

我们不需要 `create-react-app` 生成的所有文件，因此先做一些清理工作。可以删除 `src` 文件夹中所有无关的文件，只保留以下文件：

```
src
├── App.css
├── App.test.tsx
├── App.tsx
├── index.css
├── index.tsx
└── setupTests.ts
```

修改 `App.tsx` 文件的内容，使其看起来如下：

```
import React from 'react';
import './App.css';
function App() {
return (

Hello world

);
}
export default App;
```

`index.tsx` 文件修改如下：

```
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
const root = ReactDOM.createRoot(
document.getElementById('root') as HTMLElement
);
root.render();
```

此时用户界面应大致如图 5-3 所示。

![](img/510354_2_En_5_Fig3_HTML.jpg)

*标题为 React App 的窗口截图。浏览器标签页中的地址是 `localhost:3000`。屏幕显示 `Hello world` 字样。*

**图 5-3** – 清理之后

### Material UI 库

为了使我们在此演示的应用程序看起来更逼真，并减少代码片段中的 `css` 技巧，我们将使用 Material UI。Material UI 是一个实现了 Google Material Design 的 React UI 组件库。

它包含许多可直接使用的可重用组件，例如 `Tabs`、`ExpandablePanel` 等。这将帮助我们更快、更轻松地构建 `bookish` 应用。

安装过程非常简单，只需执行另一个 `npm install` 命令：

```
npm install @mui/material @emotion/react @emotion/styled @mui/icons-material --save
```

之后，我们可以在 `public/index.html` 中添加一些字体来改善外观和体验。

### 字体和图标

请注意，第二行用于 `svg` 图标：

这就是我们目前所需的全部内容。

### 以 `Typography` 为例

我们可以在代码中使用来自 `Material UI` 的 `Component`，在 `App.js` 中像这样导入模块：

```
import Typography from '@mui/material/Typography';
```

然后将 `h1` 替换为 `<Typography>`：

```
function App() {
return (

Bookish

);
}
```

使用 Material UI 后，我们不再需要单独的 `css` 文件，因为它利用 `css-in-js` 方法使组件封装且独立。然后我们可以删除所有 `.css` 文件，并确保同时删除所有对它们的引用。

现在项目结构只剩下两个文件：

```
src
├── App.tsx
└── index.tsx
```

`index.tsx` 应如下所示：

```
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
const root = ReactDOM.createRoot(
document.getElementById('root') as HTMLElement
);
root.render();
```

`App.tsx` 应如下所示：

```
import React from "react";
import Typography from "@mui/material/Typography";
function App() {
return (

Bookish

);
}
export default App;
```

好了，现在我们已经搭建好了基本应用程序。你应该能在浏览器中看到如图 5-4 所示的结果。

![](img/510354_2_En_5_Fig4_HTML.jpg)

*标题为 React App 的窗口截图。浏览器标签页中的地址是 `localhost:3000`。屏幕显示 `bookish` 字样。*

**图 5-4** – 在浏览器中启动应用程序

接下来，让我们安装本书后续部分将使用的端到端测试框架。

### 安装 Cypress

在本书的第一版中，我使用 [`puppeteer`](https://github.com/puppeteer/puppeteer) 作为 UI 功能测试的引擎，它是一个很出色的工具。然而，我发现对于大多数初学者来说，它的 API 过于底层。从最终用户的角度来看，在查询页面元素时，必须记住许多不必要的细节，例如 `async/await` 配对。而且它不提供基本的辅助工具，例如 `fixtures` 或 `stubs`，这些在 `TDD` 中被广泛使用。

因此，这次我将改用 [`Cypress`](https://www.cypress.io/) —— 核心理念大致相同；`Cypress` 提供了更多选项和更好的机制来减少编写测试的工作量。诸如 `fixture` 和 `route` 等功能内置于该工具中，可以让我们的生活轻松许多。

好消息是安装很简单，而且完全不需要配置。

### 设置 Cypress

让我们运行以下命令开始：

```
npm install cypress --save-dev
```

安装完成后，确保应用程序正在运行，然后我们可以运行 `cypress` 命令来启动 GUI（如图 5-5 所示）以创建我们的第一个测试套件：

![](img/510354_2_En_5_Fig5_HTML.jpg)

*标题为 Cypress 的窗口截图。页面显示 `Welcome to Cypress`，并包含不同测试类型的概述。它提供了两个文件夹：`E2E Testing` 文件夹和 `Component Testing` 文件夹。*

**图 5-5** – 从终端启动 cypress

```
npx cypress open
```

这将在项目代码之外创建一个名为 `cypress` 的新文件夹。按照 cypress 配置向导，我们可以创建一个新的规范文件（此处即为测试文件），命名为 `bookish.spec.cy.ts`。该文件将位于项目下的 `cypress/e2e` 文件夹中：

```
cypress
├── downloads
├── e2e
│    └── bookish.spec.cy.ts
├── fixtures
│    └── example.json
└── support
    ├── commands.ts
    └── e2e.ts
```

目前，我们只需要关心 `bookish.spec.cy.ts`。我们将在后续章节中研究 `fixtures`。

#### 我们的第一个端到端测试

还记得我们讨论过 `TDD` 最棘手的地方可能在于如何起步以及写出第一个测试吗？

我们第一个测试的一个可行方案是：

- 确保页面上存在一个 `Heading` 元素，并且其内容为 `Bookish`。

这个测试乍看起来可能毫无意义，但实际上它能确保：

- 前端代码可以编译和转换。

- 浏览器能正确渲染我们的页面（且没有任何脚本错误）。

因此，在 `bookish.spec.cy.ts` 文件中，只需添加：

```
describe('Bookish application', function() {
    it('Visits the bookish', function() {
        cy.visit('http://localhost:3000/');
        cy.get('h2[data-test="heading"]').contains('Bookish')
    })
})
```

`cy` 是 `cypress` 中的全局对象，它包含了编写测试所需的一切：导航到浏览器、查询页面上的元素以及执行断言。我们刚才编写的测试试图访问 `http://localhost:3000/`，然后确保带有 `data-test` 属性值为 `heading` 的 `h2` 元素的内容等于字符串 `Bookish`（图 5-6）。

![](img/510354_2_En_5_Fig6_HTML.jpg)

*图 5-6* – 我们在 Cypress 中的第一个端到端测试

在日常开发工作流中，尤其是当同时运行多个端到端测试时，你可能不想看到所有细节（如填写表单字段、滚动页面或某些通知），因此你可以将其配置为在无头模式下运行：

```
npx cypress run
```

#### 定义快捷命令

只需在 `package.json` 的 `scripts` 部分下定义一个任务：

```
"scripts": {
    "start": "react-scripts start",
    "build": "react-scripts build",
    "test": "react-scripts test",
    "eject": "react-scripts eject",
    "e2e": "cypress run"
},
```

确保应用正在运行（`npm start`），然后在另一个终端中运行 `npm run e2e`。这将为你完成所有繁琐的工作，并在所有测试完成后提供详细的报告。

### 将代码提交到版本控制

太棒了！我们现在有了一个验收测试及其对应的实现，我们可以将代码提交到版本控制，以备将来回顾。本书将使用 `git`，因为它是最流行的版本控制系统，你会发现如今几乎所有开发者的电脑上都安装了它。

运行以下命令会将当前文件夹初始化为一个 `git` 仓库：

```
git init
```

然后在本地提交。当然，你可能还想将其推送到 GitHub 或 GitLab 等远程仓库，以便与同事共享：

```
git add .
git commit -m "make the first e2e test pass"
```

#### 需要忽略的文件

如果你有一些不想发布或与他人共享的内容，可以在根目录中创建一个 `.gitignore` 文本文件，并将不想共享的文件名放入其中，如下所示：

```
*.log
.idea/
debug/
```

上述列表将忽略所有扩展名为 `log` 的文件以及 `.idea` 文件夹（该文件夹由 WebStorm 等 JetBrains IDE 自动生成）。

## 总结

在本章中，我们在项目设置和执行第一个端到端测试方面取得了重大进展。使用 `create-react-app`，我们建立了初始项目结构，为开发提供了坚实的基础。为了增强用户界面，我们集成了 `Material UI` 并利用了其可定制组件。

我们引入并配置了 `Cypress`（一个强大的测试工具），使我们能够执行端到端测试。作为第一步，我们创建了第一个端到端测试，验证了应用程序的功能。

这些成果建立了一个健壮的测试框架，并为后续开发奠定了基础。随着项目设置完成、`Material UI` 集成成功以及第一个端到端测试顺利通过，我们现在可以专注于实现核心功能了。

在此基础之上，我们将满怀信心地应对接下来的挑战。我们稳固的项目结构和测试能力确保了能够构建一个健康的应用程序，满足所需的功能特性。