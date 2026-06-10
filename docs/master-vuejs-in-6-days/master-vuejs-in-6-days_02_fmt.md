# 1. 第一天：掌握 Vue.js 中的组件

欢迎来到我们六天掌握 Vue.js 之旅的第一章。在这第一天里，我们将深入 Vue.js 的世界，首先了解它为何如此强大，并探索其关键概念——虚拟 DOM。然后，我们将按部就班地创建第一个 Vue.js 应用程序，指导你安装 `Node.js` 和 `Vue CLI`，并检视 Vue.js 应用中生成的默认文件。

我们还将探讨 Vue.js 应用的结构，检查配置文件、目录和基本组件。此外，我们将演示如何将应用分解为 Vue.js 组件，遵循命名约定，并创建第一个组件。

最后，我们将深入探讨诸如响应式系统的使用、在 Vue.js 组件中定义方法和计算属性以及生命周期管理等基本内容。

## 为何使用 Vue.js

在选择用于现代交互式网页开发的 JavaScript 框架时，Vue.js 在众多热门且令人信服的选择中脱颖而出。凭借其简洁和响应式的方法，Vue.js 提供了流畅且愉悦的开发体验，适合初学者和经验丰富的开发者。

在本节中，我们将探讨为何 Vue.js 是你的开发项目明智选择的五个基本原因。从易于学习到最佳性能、创新的组合式 API 和充满活力的生态系统，让我们快速了解为何 Vue.js 当之无愧地成为现代开发框架之一。

当然，我们将在本书后面有机会深入探讨这些不同的方面。

1.  **易学易用**

    Vue.js 以学习曲线平缓而著称。其简洁声明式的语法，配合全面且友好的文档，使其成为初学网页开发者和经验丰富的专业人士的绝佳选择。组件、指令和组合式函数等概念直观易懂，能加速学习和开发过程。

2.  **响应式与高效渲染**

    响应式是 Vue.js 的核心。凭借其双向数据绑定系统和追踪应用状态变化的能力，Vue.js 确保了响应式和高效的渲染。用户界面的更新得到了优化处理，即使是复杂的应用，也能带来流畅且高性能的用户体验。

3.  **用于更好代码组织的组合式 API**

    通过引入组合式 API（从本书使用的 Vue.js 第 3 版开始），Vue.js 提供了一种更具结构化和模块化的代码组织方式。组合式 API 不是像 Vue.js 第 2 版那样按选项划分组件内的逻辑，而是允许按功能对逻辑进行分组，使代码更具可读性、可维护性和可扩展性。同时，它也便于组件间的逻辑共享。

4.  **丰富的库和工具生态系统**

    Vue.js 拥有一个充满活力的生态系统，由众多第三方库和补充工具组成。无论是使用 `Vuex` 进行状态管理、使用 `Vue Router` 进行路由，还是与其他库和框架集成，Vue.js 都提供了灵活的选项来满足各种开发需求。

5.  **最佳性能与轻量级体积**

    Vue.js 被设计为轻量且快速。凭借其小巧的体积和优化的性能，Vue.js 应用在浏览器中加载迅速，提升了整体用户体验。此外，Vue.js 支持服务端渲染，可在搜索引擎优化和首次加载时间方面获得更佳性能。

    Vue.js 以其简洁、响应式、灵活、性能和生态系统而脱颖而出，是开发现代动态网页应用的明智选择。

### 虚拟 DOM

虚拟 DOM（文档对象模型）是包括 Vue.js 在内的许多现代 JavaScript 框架中的关键概念。它是对真实 DOM 的一种轻量且高效的抽象，真实 DOM 在浏览器内存中表示网页的结构。虚拟 DOM 的目标是通过最小化可能耗时的直接操作来提高性能和张表更新的效率。

现在，让我们探索浏览器 DOM 与 Vue.js 的虚拟 DOM 之间的绑定是如何工作的。

#### 步骤 1：虚拟 DOM 操作

以下是 Vue.js 中虚拟 DOM 的工作原理：

1.  **虚拟 DOM 创建**：当创建一个 Vue.js 组件时，它会生成一个内部的虚拟 DOM，用以反映当前 DOM 的结构。这个虚拟 DOM 是真实 DOM 树的一个虚拟且轻量级的副本。

2.  **初始渲染**：在启动时，组件会利用 Vue.js 代码中定义的数据和模板来生成虚拟 DOM。

3.  **变更检测**：当组件的数据发生变化时（例如，由于用户交互，如点击按钮），Vue.js 会使用一个称为“响应式”的过程来检测数据变化。这会触发虚拟 DOM 的更新流程。

4.  **比较与更新**：一旦检测到数据变化，Vue.js 就会将虚拟 DOM 的新状态与先前的状态进行比较，找出两个版本之间的差异。

5.  **生成补丁**：Vue.js 会生成一组指令（即协调过程），描述为了反映这些变化需要对真实 DOM 进行哪些修改。这些指令的生成是高效的，最大限度地减少了直接操作 DOM 的次数。

6.  **DOM 更新**：最后，Vue.js 以优化的方式将协调过程应用到真实 DOM 上。只有发生变化的那部分 DOM 会被更新，与完全更新整个 DOM 相比，这显著提升了性能。

虚拟 DOM 的主要贡献在于其更新时的效率和速度。Vue.js 并非每次数据变化都直接操作 DOM，而是使用虚拟 DOM 来最小化实际的 DOM 修改，从而带来更好的性能和用户体验。这使得开发者可以专注于应用逻辑，而不是复杂的 DOM 操作。因此，Vue.js 的虚拟 DOM 是一项关键技术，它通过智能地检测变化并高效地更新 DOM 来优化浏览器性能，增强了响应性和用户体验。

#### 步骤 2：具体示例

这是一个具体示例，通过一个简单的场景（点击按钮递增计数器）来说明虚拟 DOM 在 Vue.js 中是如何工作的。

假设我们有一个名为 `MyCounter` 的 Vue.js 组件，它显示一个计数器和一个用于递增它的按钮。以下是它的实现方式（本章稍后会解释此代码示例，这里的关键是解释每次点击“递增”按钮时 DOM 是如何更新的）。`MyCounter` 组件与一个名为 `MyCounter.vue` 的文件关联，描述如下：

**文件 `MyCounter.vue`**

```
import { ref } from "vue";
const count = ref(0);
const increment = () => count.value++

Counter: {{ count }}
Increment
```

该组件在浏览器中显示如下：

![](img/616467_1_En_1_Fig1_HTML.jpg)

一个 Vue 应用窗口的截图。工具栏包含文件、编辑、视图、历史、书签、工具和帮助。窗口内容显示文本“计数器 0”和一个“递增”按钮。

图 1-1

Vue.js 应用的首次显示

点击“递增”按钮一次后，计数器值从 0 增加到 1：

![](img/616467_1_En_1_Fig2_HTML.jpg)

一个 Vue 应用窗口的截图。工具栏包含文件、编辑、视图、历史、书签、工具和帮助。窗口内容显示文本“计数器 1”和一个“递增”按钮。

图 1-2

计数器从 0 递增到 1

让我们仔细考察一下，当点击按钮递增计数器时，Vue.js 的虚拟 DOM 是如何处理更新的：

1.  在启动时，`MyCounter` 组件被挂载，并根据模板和初始数据创建虚拟 DOM。

2.  当点击“递增”按钮时，`increment()` 方法被调用。这会改变组件中 `count` 变量的值。

3.  Vue.js 通过其响应式系统检测到数据变化。

4.  更新虚拟 DOM 以反映 `count` 的新值。Vue.js 比较新旧虚拟 DOM 以确定差异。

5.  Vue.js 生成一组指令，描述需要对真实 DOM 进行的修改。在此例中，指令简单地指示需要更新计数器文本。

6.  通过执行的指令更新真实 DOM。只有与计数器对应的 DOM 部分被修改，从而最大限度地减少了直接的 DOM 操作。

这个示例说明了 Vue.js 的虚拟 DOM 如何通过检测变化，然后生成高效的指令来选择性地更新真实 DOM，从而优化 DOM 更新。这在优化性能的同时提供了响应式的用户体验。

## 创建第一个 Vue.js 应用程序

创建 Vue.js 应用程序需要安装 `Vue CLI` 工具，该工具可在从 `Node.js` 服务器安装 `npm` 工具后下载。

### 步骤 1：安装 Node.js 和 Vue CLI

确保你的系统已安装 `Node.js`，你可以从 `Node.js` 官方网站 (https://nodejs.org/) 下载。接下来，在终端中使用 `npm install -g @vue/cli` 命令安装 `Vue CLI`：

![](img/616467_1_En_1_Fig3_HTML.jpg)

一个终端窗口的截图。截图显示了安装进度和文档路径，以及变量 timing i d e。

图 1-3

Vue CLI 安装

一旦 `Vue CLI` 安装完成，你就可以使用 `vue create` 命令来创建 Vue.js 应用程序。

### 步骤 2：创建 Vue.js 应用程序

安装 `Vue CLI` 后，你可以通过运行命令 `vue create vueapp` 来创建一个新的 Vue.js 项目。这将在新创建的 `vueapp` 目录中创建 `vueapp` 应用程序：

![](img/616467_1_En_1_Fig4_HTML.jpg)

# 使用 Vue CLI 创建 Vue.js 应用程序

一个终端窗口的截图。截图显示了选择预设的提示，选项包括 Vue 3 和 Vue 2。Vue 3 被高亮显示，并带有“手动选择功能”选项。

图 1-4

系统会提示选择你想要的 Vue.js 版本。我们通过按键盘上的 Enter 键，保留当前版本 3 的默认选择。

名为 `vueapp` 的 Vue.js 应用程序开始创建：

![](img/616467_1_En_1_Fig5_HTML.jpg)

一个终端窗口的截图。截图显示了如何创建项目和安装 CLI 插件。它包含了文档的目录路径。

图 1-5

正在创建 Vue.js 应用程序

一旦应用程序创建过程完成，屏幕上会显示完成信息：

![](img/616467_1_En_1_Fig6_HTML.jpg)

一个终端窗口的截图。截图显示了在不同时间添加了 181 个包，并生成了 readme 文件以指示项目 vue app 创建成功。

图 1-6

Vue.js 应用程序创建完成

一旦 Vue.js 应用程序创建完成，下一步就是启动它。

## 第三步：启动 Vue.js 应用程序

要启动先前创建的 Vue.js 应用程序，只需在终端窗口中输入如下两个命令：`cd vueapp`，然后执行 `npm run serve`。

![](img/616467_1_En_1_Fig7_HTML.jpg)

终端窗口截图。图中显示了新增的 101 个包，生成了 readme 文件，并成功创建了项目 `vueapp`，以及后续的命令：`cd vueapp` 和 `npm run serve`。

图 1-7：启动 Vue.js 应用程序

`npm run serve` 命令会启动一个 Node.js 服务器，Vue.js 应用程序将在此服务器上运行。

Node.js 服务器启动后，终端屏幕显示如下：

![](img/616467_1_En_1_Fig8_HTML.jpg)

终端窗口截图。图中显示了本地和网络的 URL 地址，以及用于创建生产构建的命令 `npm run build`。

图 1-8：Vue.js 应用程序服务器启动过程完成

终端窗口提示，Vue.js 应用程序可通过 URL `http://localhost:8080` 访问。

让我们在浏览器中输入此 URL：

![](img/616467_1_En_1_Fig9_HTML.jpg)

浏览器窗口截图。图中展示了 `vueapp` 的主页，包含其对应的徽标和已安装的 CLI 插件选项卡。

图 1-9：创建好的默认 Vue.js 应用程序

现在，我们可以访问之前创建的 Vue.js 应用程序了。

# 分析 Vue.js 应用程序中默认创建的文件

`vue create vueapp` 命令创建了一个名为 `vueapp` 的目录，其中包含了配置文件和存放 Vue.js 应用程序源代码的目录。

![](img/616467_1_En_1_Fig10_HTML.jpg)

下拉列表截图。列表中包含 `node_modules`、`public`、`src`、`.gitignore`、`babel.config.js`、`jsconfig.json`、`package.json`、`package-lock.json`、`README.md` 和 `vue.config.js`。其中 `src` 文件夹处于选中状态。

图 1-10：Vue.js 应用程序中 `vueapp` 目录的内容

我们可以看到，Vue.js 应用程序目录主要包含配置文件和三个主要目录（`node_modules`、`public` 和 `src`）。现在让我们解释一下它们的作用和内容。

## 第一步：配置文件（扩展名为 `.js` 和 `.json`）

配置文件直接位于应用程序的根目录下。它们的作用之一是支持 Vue.js 应用程序在 Node.js 服务器上运行。例如，以下是 `package.json` 文件的内容，该文件传统上用于配置在 Node.js 服务器上运行的应用程序：

**文件 `package.json`**

```
{
"name": "vueapp",
"version": "0.1.0",
"private": true,
"scripts": {
"serve": "vue-cli-service serve",
"build": "vue-cli-service build",
"lint": "vue-cli-service lint"
},
"dependencies": {
"core-js": "³.8.3",
"vue": "³.2.13"
},
"devDependencies": {
"@babel/core": "⁷.12.16",
"@babel/eslint-parser": "⁷.12.16",
"@vue/cli-plugin-babel": "~5.0.0",
"@vue/cli-plugin-eslint": "~5.0.0",
"@vue/cli-service": "~5.0.0",
"eslint": "⁷.32.0",
"eslint-plugin-vue": "⁸.0.3"
},
"eslintConfig": {
"root": true,
"env": {
"node": true
},
"extends": [
"plugin:vue/vue3-essential",
"eslint:recommended"
],
"parserOptions": {
"parser": "@babel/eslint-parser"
},
"rules": {}
},
"browserslist": [
"> 1%",
"last 2 versions",
"not dead",
"not ie 11"
]
}
```

在此文件中，你可以找到应用程序运行所需的依赖项列表及其各自的版本。

`scripts` 键允许执行诸如 `npm run serve` 之类的命令，该命令会在 8080 端口启动开发服务器。

可以添加额外的脚本。例如，让我们在 `scripts` 部分插入一个新脚本 `start`，该脚本将在 3000 端口启动 Vue.js 应用程序，而不是默认的 8080 端口。

**添加 `start` 脚本（`package.json` 文件）**

```
"scripts": {
"serve": "vue-cli-service serve",
"start": "vue-cli-service serve --port 3000",
"build": "vue-cli-service build",
"lint": "vue-cli-service lint"
},
```

命令 `npm run start` 会在 3000 端口启动服务器。

![](img/616467_1_En_1_Fig11_HTML.jpg)

终端窗口截图。图中显示了启动开发服务器的相关信息，包括本地和网络 IP 地址。以及用于创建生产构建的命令 `npm run build`。

图 1-11：执行 `start` 脚本

现在，得益于在 3000 端口启动的服务器，Vue.js 应用程序可通过 URL `http://localhost:3000` 访问。

我们简要地查看了 Vue.js 应用程序的配置文件。现在让我们看看应用程序的目录，先从 `node_modules` 目录开始。

## 第二步：`node_modules` 目录

`node_modules` 目录包含 Vue.js 应用程序正常运行所需的外部依赖项（即 `package.json` 文件中指定的那些），以及之后可能添加到项目中的其他库和模块。

以下是创建应用程序后不久此目录的部分内容。

![](img/616467_1_En_1_Fig12_HTML.jpg)

窗口截图。其中有几个文件夹，如 `.bin`、`.cache`、`@aashutoshrathi`、`@achrinza`、`@ampproject`、`@babel`、`@discoveryjs`、`@eslint`、`@hapi` 和 `@humanwhocodes`。

图 1-12：`node_modules` 目录的部分内容

## 第三步：`public` 目录

`public` 目录包含应用程序的静态文件。此 `public` 目录通常包含以下两个文件：

*   `favicon.png` 文件，指定了要在浏览器标签页中显示的应用程序图标。

*   `index.html` 文件，它是 Vue.js 应用程序的起始文件。

让我们看看 `index.html` 文件的内容。该内容很少被修改，因为它包含了一个对 Vue.js 应用程序运行至关重要的 `<div>` HTML 元素。

**文件 `public/index.html`**

```
<!DOCTYPE html>
<html lang="">
<head>
    <meta charset="utf-8">
    <meta http-equiv="X-UA-Compatible" content="IE=edge">
    <meta name="viewport" content="width=device-width,initial-scale=1.0">
    <link rel="icon" href="<%= BASE_URL %>favicon.ico">
    <title><%= htmlWebpackPlugin.options.title %></title>
</head>
<body>
<noscript>
    <strong>We're sorry but <%= htmlWebpackPlugin.options.title %> doesn't work properly without JavaScript enabled. Please enable it to continue.</strong>
</noscript>
<div id="app"></div>
<!-- built files will be auto injected -->
</body>
</html>
```

`index.html` 文件包含一个 `<div>` 元素，该元素被分配了默认的标识符 `app`。这种约定允许我们将应用程序的 Vue.js 组件插入到这个 `<div>` 元素中，从而在浏览器中可视化 Vue.js 应用程序。我们将在后面看到这是如何实现的。

现在让我们检查一下 `src` 目录的内容，这将有助于我们理解前面那个 `<div>` 元素的用途。

## 第四步：`src` 目录

应用程序的 `src` 目录在构建 Vue.js 应用程序时使用最广泛且修改最频繁。它包含了我们 Vue.js 组件的源代码以及静态文件，例如图片或 CSS 样式文件。

它由以下文件和目录组成：

![](img/616467_1_En_1_Fig13_HTML.jpg)

下拉列表菜单截图。列表中包含 `assets`、`components`、`App.vue` 和 `main.js`。

图 1-13：`src` 目录的内容

让我们详细检查一下 `src` 目录中列出的每个文件和目录。我们从 `main.js` 文件开始。

### 第 5 步：`src/main.js`

`main.js` 文件对于启动 Vue.js 应用至关重要。让我们来看看它的内容：

文件 `src/main.js`

```
import { createApp } from 'vue'
import App from './App.vue'
createApp(App).mount('#app')
```

以下是上述代码的说明：

1.  第一条语句 `import { createApp } from 'vue'` 从“vue”包中导入了 `createApp()` 函数。“vue”包位于应用的 `node_modules` 目录中。`createApp()` 函数将在后续用于创建一个 Vue.js 应用实例。

2.  第二条语句 `import App from './App.vue'` 从 `App.vue` 文件导入了 `App` 组件。`App` 组件将是应用的根组件。

3.  最后，语句 `createApp(App).mount('#app')` 首先调用 `createApp(App)` 函数，使用先前导入的 `App` 组件创建一个 Vue.js 应用实例。然后，在该实例上调用了 `mount('#app')` 方法。这将应用挂载到 DOM 中具有 `id` 为 `"app"` 的元素上。该 `"app"` 元素存在于之前看到的 `index.html` 文件中。该元素充当 Vue.js 应用展示时的主要容器。

总而言之，`main.js` 文件中的代码使用 `App` 组件作为根组件创建了 Vue.js 应用的实例，然后将该实例挂载到 DOM 中具有 `id` 为 `"app"` 的元素上。这有效地初始化了 Vue.js 应用，并使其准备好可在浏览器中显示和使用。

### 第 6 步：`src/App.vue`

我们之前解释过，`App.vue` 文件与 `App` 组件相关联，该组件将显示在 HTML 页面中。`App` 组件使用 Vue.js 框架提供的语法描述了 Vue.js 应用的结构。以下是 `App.vue` 文件的内容：

App 组件 (`src/App.vue` 文件)

```
import HelloWorld from './components/HelloWorld.vue'
export default {
name: 'App',
components: {
HelloWorld
}
}

#app {
font-family: Avenir, Helvetica, Arial, sans-serif;
-webkit-font-smoothing: antialiased;
-moz-osx-font-smoothing: grayscale;
text-align: center;
color: #2c3e50;
margin-top: 60px;
}
```

`App.vue` 文件是一个 Vue.js 组件，它定义了应用主体的结构（`<template>` 部分）、逻辑（`<script>` 部分）和样式（`<style>` 部分）。以下是其内容的简要说明：

1.  **`<template>` 部分**

    *   `<template>` 标签之间的内容定义了组件的 HTML 结构。

    *   它包含一个显示 Vue.js 标志的 `<img>` 标签，以及一个带有 `"msg"` 属性的 `<HelloWorld>` 组件。

2.  **`<script>` 部分**

    *   `<script>` 部分包含了组件的 JavaScript 逻辑。

    *   它从 `HelloWorld.vue` 文件中导入了 `HelloWorld` 组件。

    *   导出的对象（通过 `export default` 语句）定义了组件的名称（此处为 `"App"`）以及它使用的组件（本例中为 `"HelloWorld"`）。

3.  **`<style>` 部分**

    *   `<style>` 部分包含了组件的 CSS 样式规则。

    *   具有 `id` 为 `"app"` 的元素通过多种 CSS 属性进行了样式设计，以格式化应用。回想一下，具有 `id` 为 `"app"` 的元素正是 Vue.js 应用“挂载”到的那个元素。

总而言之，`App.vue` 文件结合了 HTML 结构、JavaScript 逻辑和 CSS 样式，来定义应用的主体组件。它导入了 `HelloWorld` 组件，并在此组件内显示 Vue.js 标志和一条消息。样式应用于具有 `id` 为 `"app"` 的主容器。该文件构成了应用的视觉和功能基础。

这个 `App.vue` 文件（与 `App` 组件关联）稍后需要进行修改，以显示我们自己的 Vue.js 应用。

我们已经描述了 `src` 目录中的两个主要文件，即 `main.js` 文件和 `App.vue` 文件。我们已经看到 `App` 组件使用了另一个名为 `HelloWorld` 的组件。这个新组件位于应用的 `components` 目录中。让我们描述一下 `components` 目录的内容，特别是与 `HelloWorld` 组件关联的 `HelloWorld.vue` 文件。

### 第 7 步：`src/components` 目录

`src/components` 目录包含描述 Vue.js 应用内部组件的文件。如果需要更结构化的组织方式，可以添加子目录。

让我们检查一下该目录中当前存在的文件。它是与 `HelloWorld` 组件关联的 `HelloWorld.vue` 文件。

HelloWorld 组件 (`src/components/HelloWorld.vue` 文件)

```
{{ msg }}

For a guide and recipes on how to configure / customize this project,
check out the
vue-cli documentation.

Installed CLI Plugins

babel
eslint

Essential Links

Core Docs
Forum
Community
Chat
Twitter
News

Ecosystem

vue-router
vuex
vue-devtools
vue-loader
awesome-vue

export default {
name: 'HelloWorld',
props: {
msg: String
}
}

h3 {
margin: 40px 0 0;
}
ul {
list-style-type: none;
padding: 0;
}
li {
display: inline-block;
margin: 0 10px;
}
a {
color: #42b983;
}
```

我们发现了 Vue.js 组件的三个部分，这与我们在描述 `App` 组件时讨论的内容一致：

- `<template>` 部分定义了组件的 HTML 结构。

- `<script>` 部分描述了组件的 JavaScript 逻辑。

- `<style>` 部分描述了组件中使用的样式。此处指明的 `scoped` 属性将样式本地化，仅适用于 `HelloWorld` 组件。

在后续页面中，我们将有机会详细解释 Vue.js 组件可能包含的内容。我们已经知道它包含前面提到的三个部分。

## 第 8 步：`src/assets` 目录

`src/assets` 目录用于存储应用的静态文件，例如图片或用于整个 Vue.js 应用的全局 CSS 文件。在我们的案例中，它只包含 `logo.png` 文件，该文件对应于 Vue.js 应用中显示的图像。

我们现在已经完成了对使用 `vue create vueapp` 命令创建的默认 Vue.js 应用 `"vueapp"` 中每个文件和目录的快速描述。我们已经看到，描述我们应用的文件主要位于 `src` 目录及其子目录中。

我们接下来将解释如何根据我们想要实现的目标，通过将 Vue.js 应用分解成不同的组件来进行设计。

## 将 Vue.js 应用分解为组件

正如 Vue.js 所倡导的，将应用分解为组件是软件开发中的常见做法。这种方法论有助于创建模块化结构，从而简化代码的维护、复用和清晰度。

下面是一个将应用分解为组件的简单示例。

假设我们要设计一个应用，用于显示待办任务列表，每个任务旁都有一个复选框来表示其状态（已完成或未完成）。为此，我们首先要将应用分割成两个主要组件：一个名为 `TaskList` 的父组件和一个名为 `TaskItem` 的子组件。

父组件 `TaskList` 负责管理完整的待办任务列表。其职责包括从数据源（如 API 或数据库）检索列表数据、执行排序和过滤操作，然后将这些数据传递给子组件 `TaskItem`。

![](img/616467_1_En_1_Fig14_HTML.jpg)

任务列表截图。其中包含了任务项组件。

图 1-14

`TaskList` 和 `TaskItem` 组件

另一方面，子组件 `TaskItem` 负责显示单个任务。它会展示任务的名称和一个用于指示其状态（已完成或未完成）的复选框。该组件是可复用的，每当被父组件 `TaskList` 调用时，它就会显示相应的任务。

接下来，我们可以进一步将 `TaskList` 组件细分为子组件。例如，`TaskListHeader` 可以处理列表的头部，`TaskListFooter` 处理列表的底部，而 `TaskListFilter` 则负责管理列表内的筛选功能。每个子组件都负责任务列表的一个特定部分，这有助于代码的清晰性和可复用性。

![](img/616467_1_En_1_Fig15_HTML.jpg)

任务列表截图。其中包含了以下组件：任务列表头部、任务列表筛选器、以及任务列表底部。

图 1-15

`TaskList`、`TaskListHeader`、`TaskListFilter` 和 `TaskListFooter` 组件

最后，我们还可以将 `TaskItem` 组件进一步细分为更多的子组件。例如，`TaskName` 可以专注于显示任务的名称，`TaskCheckbox` 负责显示复选框，而 `TaskDueDate` 则用于显示任务的截止日期。这些子组件各自在显示单个任务中扮演特定角色，为设计带来更高的模块化程度，并简化代码管理。

![](img/616467_1_En_1_Fig16_HTML.jpg)

任务列表截图。其中包含了以下组件：任务名称、任务复选框、以及任务截止日期。

图 1-16

`TaskItem`、`TaskName`、`TaskCheckbox` 和 `TaskDueDate` 组件

通过将应用分解为组件，我们建立了一个模块化架构，简化了代码的可读性、更新管理和复用潜力。此外，由于每个组件负责一个明确定义的任务，调试过程也大大简化，因为每个组件都可以独立处理。

## Vue.js 组件的命名规范

Vue.js 组件名称采用 PascalCase 命名法，即组件名称中每个单词的首字母大写。为了避免指定可能与 HTML 元素关联的组件名称，Vue.js 组件名称必须至少由两个单词定义。所有 HTML 元素都只有一个单词，例如 `<img>`、`<p>`、`<span>` 等。因此，如果 Vue.js 组件名称至少由两个单词定义，就不会与 HTML 标签名混淆。

因此，你可以在 Vue.js 中创建 `MyCounter` 组件，但不能创建 `Counter` 组件，因为它只包含一个单词，而 `MyCounter` 包含两个单词。

此规则的唯一例外是 `App` 组件，它是唯一使用单个单词编写的组件。

一旦创建了 `MyCounter` 组件，它就可以在 `<template>` 部分中以 `<MyCounter>` 或 `<my-counter>` 的形式使用。这两种写法在 Vue.js 中是等价的，但推荐使用 `<MyCounter>` 语法。

## 使用 Vue.js 创建第一个组件

组件使用 `.vue` 扩展名的文件定义，并且必须采用类似 `App` 和 `HelloWorld` 组件的格式，这些组件定义在之前描述的 `App.vue` 和 `HelloWorld.vue` 文件中。因此，它包含 `<script>`、`<template>` 和 `<style>` 部分，这些部分将根据组件的需要进行填充。如果某个部分没有内容，则可以省略。`<style>` 部分经常出现这种情况。

下面是 `MyCounter.vue` 组件的一个示例，它简单地在一个 `<h1>` 标签中显示文本“MyCounter Component”。`MyCounter.vue` 文件将位于应用的 `src` 目录下的 `components` 目录中。

**文件 `src/components/MyCounter.vue`**

```
<template>
  <h1>MyCounter Component</h1>
</template>
<script>
</script>
<style>
</style>
```

`<script>` 和 `<style>` 部分并非必需，但此处保留是因为后续可能会添加指令。`MyCounter` 组件需要插入到 `App` 组件中才能在其中显示。实际上，`App` 组件当前使用的是之前看到的 `HelloWorld` 组件。让我们修改 `App` 组件以纳入 `MyCounter` 组件。

`App` 组件可以通过两种方式编写，具体取决于你希望使用的 Vue.js 语法：

- 选项式 API 语法（从 Vue.js 第 2 版开始可用）

- 组合式 API 语法（从 Vue.js 第 3 版开始可用）

使用选项式 API 语法，`App.vue` 文件将变为以下内容：

**使用选项式 API 语法（文件 `src/App.vue`）**

```
<script>
import MyCounter from './components/MyCounter.vue'
export default {
  components : {
    MyCounter : MyCounter
    // 由于键和值相同，我们也可以更简单地写为：
    // MyCounter
  }
}
</script>
<template>
  <MyCounter />
</template>
```

`MyCounter.vue` 文件通过 `import` 语句被导入到 `App` 组件的 `<script>` 部分。然后，`MyCounter` 组件在 `<template>` 部分中使用 `<MyCounter />` 标签进行显示。

## Vue.js 组件基础

在 `<script>` 部分，我们添加了 `export default` 语句，导出一个带有 `components` 选项的对象，该选项描述了在 `App` 组件中使用的组件。这是在 Vue.js 第 2 版中提出的使用选项语法的传统方式。它被称为选项式 API 语法。

从 Vue.js 第 3 版开始引入了另一种语法。它被称为组合式 API 语法。

现在让我们使用组合式 API 语法在 `App.vue` 文件中编写 `App` 组件：

**使用组合式 API 语法（文件 `src/App.vue`）**

```vue
<script setup>
import MyCounter from './components/MyCounter.vue'
</script>
<template>
  <MyCounter />
</template>
```

这里，请注意添加到 `<script>` 元素上的 `setup` 属性。`<script>` 标签中的这个属性允许导入 `MyCounter.vue` 文件，而无需在 `App` 组件中显式声明 `MyCounter` 组件。这是 Vue.js 第 3 版中新增的便利功能，被称为组合式 API 语法。

让我们通过访问 URL `http://localhost:8080` 来验证这两个版本的 `App` 组件是否都能工作。

![Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。窗口中显示文本“my counter component”。](img/616467_1_En_1_Fig17_HTML.jpg)

图 1-17 `MyCounter` 组件

编写 Vue.js 组件应该使用哪种语法，是选项式 API 还是组合式 API？我们在这里将使用组合式 API 语法，因为它更新且编写组件更简单。

## 在 Vue.js 组件中定义样式

让我们修改 `MyCounter` 组件中 `<h1>` 元素的样式。要执行此操作，只需在 `MyCounter` 组件的 `<style>` 部分添加一个 CSS 样式即可。

**`<h1>` 元素的样式（文件 `src/components/MyCounter.vue`）**

```vue
 MyCounter 组件 

h1 {
font-family:papyrus;
font-size:20px;
}
```

现在，`MyCounter` 组件将以新的字体样式显示。

![Vue 应用窗口截图。一个工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。它包含文本“My Counter Component”，并以不同的字体样式显示。](img/616467_1_En_1_Fig18_HTML.jpg)

**图 1-18** 具有新字体样式的 `MyCounter` 组件

现在，我们来解释 `<style>` 标签中 `scoped` 属性的用法。

### 在 `<style>` 标签中使用 Scoped 属性

Vue.js 中 `<style>` 标签的 `scoped` 属性用于将 CSS 样式的作用域限制在特定组件内。这意味着，在 `<style scoped>` 标签内定义的样式将仅应用于当前 Vue 组件中的元素，而不会传播到其他组件中的元素。

以下示例说明了使用 `scoped` 和不使用 `scoped` 的区别：

**不带 `scoped` 属性（文件 `src/components/MyCounter.vue`）**

```vue
MyCounter 组件

.red-text {
color: red;
}
```

在此示例中，CSS 类 `.red-text` 是在组件的全局样式中定义的。如果该 class 在应用程序的其他地方使用，则可能会影响其他组件。

**带有 `scoped` 属性（文件 `src/components/MyCounter.vue`）**

```vue
MyCounter 组件

.red-text {
color: red;
}
```

在此示例中，`.red-text` 类是在 `<style scoped>` 标签内定义的，表明它仅应用于当前组件内的元素。此处定义的样式不会对其他组件产生任何影响。

`scoped` 属性对于避免组件之间的样式冲突和保持样式隔离特别有用。它有助于创建可复用的组件，并简化 Vue.js 应用程序中的样式管理。每个组件都可以定义自己的样式，而无需担心其他组件中定义的样式，这有助于实现更好的代码组织和可维护性。

## 使用 Vue.js DevTools

Vue.js DevTools 是一款浏览器扩展，用于调试使用 Vue.js 构建的应用程序。只需在 Google 上搜索“Vue.js DevTools”，即可为您的浏览器下载。

例如，以下是 Firefox 的链接：

![浏览器窗口截图。它展示了附加组件，并列出了扩展下的选项，包括“Vue.js DevTools”和一个高亮的“添加到 Firefox”按钮。](img/616467_1_En_1_Fig19_HTML.jpg)

**图 1-19** 在 Firefox 上安装 Vue DevTools 扩展

点击“添加到 Firefox”按钮。接下来，按下键盘上的 `F12` 键显示控制台。然后，点击 `>>` 选择 `Vue` 菜单。

![浏览器窗口截图。它包含文本“My Counter Component”。它包含调试器的下拉列表，其中包含以下选项：网络、样式编辑器、性能、内存、存储、辅助功能、应用程序和 Vue。](img/616467_1_En_1_Fig20_HTML.jpg)

**图 1-20** 选择 Vue DevTools 扩展

控制台窗口刷新，显示应用程序中使用的组件：

![浏览器窗口截图。它包含文本“My Counter Component”。它包含 Vue 应用程序的设置和“My Counter”命令行。](img/616467_1_En_1_Fig21_HTML.jpg)

**图 1-21** Vue DevTools 中显示的应用程序组件

## 使用 `ref()` 方法实现 Vue.js 响应性

响应性是使用 Vue.js 开发应用程序时的一个关键概念。这个概念允许在程序中修改所谓的响应式变量时，自动更新 HTML 页面的显示。

如果程序修改了一个响应式变量，那么无论在组件显示中使用该响应式变量的任何地方，都会看到此修改。

此概念实现了程序变量与其显示位置的分离，因为 Vue.js 负责管理显示的修改。

响应式变量在组件内定义，并与其定义的组件相关联。我们使用 Vue.js 中定义的 `ref()` 方法来创建一个响应式变量。让我们演示如何使用 `ref()` 方法定义和修改一个响应式变量。我们将使用一个名为 `MyCounter` 的组件，它显示一个响应式变量 `count`，该变量在点击按钮时递增。

在以下所有示例中，包含 `MyCounter` 组件的 `App` 组件描述如下：

**App 组件（文件 `src/App.vue`）**

```vue
import MyCounter from './components/MyCounter.vue'
```

我们使用组合式 API 语法来定义和使用一个响应式变量 `count`，该变量在点击标签为“count+1”的按钮时递增。Vue.js 的组合式 API 定义了 `ref()` 方法，我们将使用它。

`MyCounter` 组件的编写如下：

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```vue
import { ref } from "vue";
// 创建一个初始值为 0 的响应式变量 count
const count = ref(0);

MyCounter 组件
响应式变量 count: {{ count }}

count+1
```

这里使用了 `<script setup>` 语法中的组合式 API。`ref()` 方法在 Vue.js 中定义，可以通过 `import { ref } from "vue"` 语句导入后使用。我们程序中使用的所有 Vue.js 方法都必须以这种方式导入之后才能使用。此语法的一种次要变体将在下一节中解释。

响应式变量 `count` 通过语句 `count = ref(value)` 创建并初始化。随后，`count` 变量可以在 `<template>` 部分中使用，如前所述。让我们在浏览器中显示 URL `http://localhost:8080`：

![Vue 应用窗口截图。一个工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。它包含文本“My Counter Component”和“Reactive variable count: 0”，以及一个高亮的“count+1”按钮。](img/616467_1_En_1_Fig22_HTML.jpg)

**图 1-22** 使用响应式变量 `count`

让我们多次点击“count+1”按钮：

![Vue 应用窗口截图。一个工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。它包含文本“My Counter Component”和“Reactive variable count: 3”，以及一个高亮的“count+1”按钮。](img/616467_1_En_1_Fig23_HTML.jpg)

# Vue 应用窗口截图

一个工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。它包含文本“My Counter Component”和“Reactive variable count: 5”，以及一个高亮的“count+1”按钮。

## 图 1-23 增加响应式变量 `count`

变量 `count` 确实是响应式的，因为它随着每次点击“count+1”按钮而被修改。

请注意，`count` 变量的递增操作是通过如下方式在 `<template>` 部分直接编写 `<button>` 元素来完成的：

### 响应式变量 `count` 的递增（文件 `src/components/MyCounter.vue`）

```html
count+1
```

这里执行的操作很简单，对应于 `"count++"` 指令。然而，在更复杂的场景中，使用函数调用来执行相应的处理会更合适。

## 将 Vue.js 方法导入我们的程序

使用 `ref()` 方法需要编写语句 `import { ref } from "vue"`，其中的花括号内包含了在 JavaScript 代码中使用的方法列表。

或者，也可以全局导入所有 Vue.js 方法，而无需在列表中一一列举。这可以通过使用语句 `import * as vue from "vue"` 来实现。`"as"` 关键字后面使用的变量名是任意的，但必须在后续的 JavaScript 代码中使用。让我们按照这个原则重写之前的程序：

### 使用 `import * as vue from "vue"`（文件 `src/components/MyCounter.vue`）

```javascript
import * as vue from "vue";
// 创建一个初始值为 0 的响应式变量 count
const count = vue.ref(0);
```

```html
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count: {{ count }}</p>
    <button @click="count++">count+1</button>
  </div>
</template>
```

我们注意到，`ref(0)` 语句需要以变量 `"vue"` 为前缀，因此写为 `vue.ref(0)`。在这个例子中，我们选择了使用变量名 `"vue"`，但也可以是任何变量名。

## 在 Vue.js 组件中定义方法

我们已经了解了如何使用 `ref(value)` 方法在组件中创建响应式变量。同样地，也可以在组件中创建方法，这些方法可以在组件的 `<template>` 部分使用。

之前，我们将点击按钮后要执行的处理逻辑直接写在 `@click` 属性的值中。现在，我们可以不用指定 `count++` 指令，而是用一个方法调用来替换它，例如 `increment()`。因此，我们将编写 `@click="increment()"` 而不是 `@click="count++"`。

让我们探索如何使用组合式 API 语法来定义和使用方法。

### `increment()` 方法的定义（文件 `src/components/MyCounter.vue`）

```javascript
import { ref } from "vue";
// 创建一个初始值为 0 的响应式变量 count
const count = ref(0);
function increment() {
  count.value++;  // 通过 count.value 访问 count 的值
}
```

```html
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count: {{ count }}</p>
    <button @click="increment()">count+1</button>
  </div>
</template>
```

函数定义在组件的 `<script setup>` 部分。在此部分定义的函数随后可以在组件的 `<template>` 部分中访问。

通过 `count = ref(0)` 定义的响应式变量 `count`，其访问是通过响应式变量 `count` 的 `value` 属性完成的，即 `count.value`。

请注意，变量 `count` 可以使用 `const` 关键字定义，因为它保持不变（其值，即内存中对象的引用，不会改变）。被修改的是该对象的 `value` 属性。

让我们验证一切是否以相同方式工作：

![Vue 应用窗口的屏幕截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中显示文本“MyCounter 组件”和“响应式变量 count: 7”，以及一个高亮的“count + 1”按钮。](img/616467_1_En_1_Fig24_HTML.jpg)

### 图 1-24 – 在组件中使用方法

请注意，`increment()` 函数也可以使用 ES6 语法定义。相比于：

#### `increment()` 函数的传统定义

```javascript
function increment() {
  count.value++;  // 通过 count.value 访问 count 的值
}
```

也可以编写如下：

#### 使用 ES6 语法定义的 `increment()` 函数

```javascript
const increment = () => {
  count.value++;
};
```

现在我们已经知道如何在组件中定义方法，接下来让我们探讨如何定义和使用依赖于已创建变量的新响应式变量。这些新的响应式变量被称为计算属性。

## 在 Vue.js 组件中定义计算属性

计算属性允许基于已定义的响应式变量创建新的响应式变量。由于计算属性也是响应式的，因此如果它们所依赖的任何响应式变量被修改，它们将会被更新。

计算属性的优势在于，仅当其关联的响应式变量之一被修改时，才会计算结果。与调用传统方法（因为方法在每次使用时都会执行其处理逻辑）相比，这节省了处理时间。

为了说明这一点，让我们创建一个名为 `doubleCount` 的新响应式变量，用于计算响应式变量 `count` 的两倍值。变量 `doubleCount` 是一个计算属性，因为它依赖于一个或多个响应式变量。每当它所依赖的任何响应式变量被更新时，其值将自动更新。

要使用组合式 API 定义和使用计算属性，我们使用 Vue.js 中定义的 `computed(callback)` 方法。`callback()` 函数应返回计算属性的值。`computed()` 方法的返回值与计算属性的名称相关联，形式为 `const doubleCount = computed(callback)`，以创建计算属性 `doubleCount`。

### 计算属性 `doubleCount` 的创建（文件 `src/components/MyCounter.vue`）

```javascript
import { ref, computed } from "vue";
// 使用 ref() 创建响应式变量
const count = ref(0);
// 使用 computed() 创建计算变量
const doubleCount = computed(function() {
  return count.value * 2;
});
const increment = () => {
  count.value++;
};
```

```html
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count: {{ count }}</p>
    <p>计算变量 doubleCount : {{ doubleCount }}</p>
    <button @click="increment()">count+1</button>
  </div>
</template>
```

多次点击“count+1”按钮后：

![Vue 应用窗口的屏幕截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中显示文本“MyCounter 组件”和“响应式变量 count: 7”以及“计算变量 doubleCount: 14”。](img/616467_1_En_1_Fig25_HTML.jpg)

### 图 1-25 – 计算属性 `doubleCount` 的创建

我们已经了解了如何使用按钮点击来递增响应式变量 `count`。但是，假设我们想让变量在组件显示后，每隔一秒自动递增。我们将需要使用一个新的概念，即使用 Vue.js 组件的生命周期方法。

## Vue.js 组件中的生命周期

当一个 Vue.js 组件在内存中创建时，它会遵循一个内部生命周期，对应其演化的不同阶段：

1.  它在内存中被创建，然后附加到当前 HTML 页面的 DOM 树中。

2.  接下来，如有必要（先在虚拟 DOM 中，然后在真实 DOM 中），它可能会被更新。

3.  最后，如有必要（从虚拟 DOM 和真实 DOM 中），它可能会被移除。

上述每个步骤都与 Vue.js 组件中的一个内部方法相关联。这些内部方法被称为生命周期方法，并且可以在每个 Vue.js 组件中使用。然后，你可以在每个方法中编写特定的处理逻辑。

以下是可以在 Vue.js 组件中使用的不同生命周期方法。它们都使用一个 `callback` 参数，这是一个函数，描述了在生命周期方法被触发时要执行的处理。这些方法由 Vue.js 按照这里列出的顺序执行：

1.  `setup`：`setup` 不与某个方法关联，而是对应写在 `<script setup>` 部分中的代码。它仅在组件在内存中创建时执行一次。

## Vue.js 生命周期方法

2.  `onMounted(callback)`：此方法仅在组件已插入到 HTML 页面后执行一次。此时，与该组件关联的 HTML 元素已经在 DOM 中。

3.  `onUpdated(callback)`：此方法在组件被更新后（在内存中和 DOM 中）执行。每次更新都会执行它。

4.  `onUnmounted(callback)`：此方法仅在组件从内存中移除时执行一次。

上述方法允许在组件插入、更新或销毁之后进行处理。还存在其他方法用于在执行这些操作之前进行处理。它们是以下方法：

1.  `onBeforeMount(callback)`：此方法仅在组件插入到 HTML 页面之前执行一次。

2.  `onBeforeUpdate(callback)`：此方法在组件更新之前执行，每次更新都会执行。

3.  `onBeforeUnmount(callback)`：此方法仅在组件被移除之前执行一次。

让我们在 `MyCounter` 组件中编写这些方法，并用它们在控制台中显示追踪信息。

**使用生命周期方法（文件 `src/components/MyCounter.vue`）**

```
import { ref, computed, onBeforeMount, onMounted, onBeforeUpdate, onUpdated, onBeforeUnmount, onUnmounted } from "vue";
console.log("setup: 组件已创建在内存中。");
// 使用 ref() 创建一个响应式变量
const count = ref(0);
// 使用 computed() 创建一个计算属性变量
const doubleCount = computed(function() {
return count.value * 2;
});
const increment = () => {
count.value++;
};
// 生命周期方法
onBeforeMount(() => {
console.log("onBeforeMount: 组件即将被挂载到 DOM 中。");
});
onMounted(() => {
console.log("onMounted: 组件已被挂载到 DOM 中。");
});
onBeforeUpdate(() => {
console.log("onBeforeUpdate: 组件即将被更新。");
});
onUpdated(() => {
console.log("onUpdated: 组件已被更新。");
});
onBeforeUnmount(() => {
console.log("onBeforeUnmount: 组件即将被卸载。");
});
onUnmounted(() => {
console.log("onUnmounted: 组件已被卸载。");
});

MyCounter 组件
响应式变量 count: {{ count }}

计算属性变量 doubleCount : {{ doubleCount }}

count+1
```

让我们运行前面的程序，并观察控制台中显示的追踪信息：

![](img/616467_1_En_1_Fig26_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含文本“my counter component”，以及响应式变量 count 0 和计算属性变量 double count 0。

图 1-26

生命周期方法

我们可以看到，组件首先在内存中创建，然后挂载到 DOM 中。

让我们点击“count+1”按钮。这将通过递增响应式变量 `count` 来更新组件：

![](img/616467_1_En_1_Fig27_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含文本“my counter component”，以及响应式变量 count 1 和计算属性变量 double count 2。

图 1-27

组件已更新

`onBeforeUpdate()` 和 `onUpdated()` 方法在响应式变量更新期间被执行。

如果我们再次点击“count+1”按钮，这些方法会再次执行：

![](img/616467_1_En_1_Fig28_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含文本“my counter component”，以及响应式变量 count 2 和计算属性变量 double count 4。

图 1-28

组件的新更新

## 在 Vue.js 组件中使用生命周期方法的示例

我们已经了解了生命周期方法何时被触发。

让我们看看如何使用这些生命周期方法，以便 `MyCounter` 组件能显示一个每秒递增的计数器（而不是像之前那样使用按钮点击）。为了实现这一点，我们需要使用 JavaScript 的 `setInterval()` 方法来设置一个定时器。定时器将在指示组件创建的方法之一中启动（例如 `onMounted()` 方法），并在指示组件移除的方法之一中停止（例如 `onUnmounted()` 方法）。

我们在 `MyCounter` 组件中定义两个新方法，即 `start()` 和 `stop()` 方法：

1.  `start()` 方法启动定时器，将在 `onMounted()` 方法中被调用。

2.  `stop()` 方法停止定时器，将在 `onUnmounted()` 方法中被调用。

**自动启动计数器（文件 `src/components/MyCounter.vue`）**

```
import { ref, computed, onMounted, onUnmounted } from "vue";
let timer;
const count = ref(0);
const doubleCount = computed(() => count.value * 2);
const increment = () => {
count.value++;
};
const start = () => {
timer = setInterval(function() {
increment();
}, 1000);
};
const stop = () => {
clearInterval(timer);
};
onMounted(() => {
start();
});
onUnmounted(() => {
stop();
});

MyCounter 组件
响应式变量 count: {{ count }}

计算属性变量 doubleCount : {{ doubleCount }}
```

由于计数器是自动启动的，“count+1”按钮已从组件中删除。`start()` 方法在 `onMounted()` 方法中被调用，但也可以直接从 `<script setup>` 部分调用。让我们验证一下，现在无需点击按钮，计数器就能自动启动：

![](img/616467_1_En_1_Fig29_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含文本“my counter component”，以及响应式变量 count 17 和计算属性变量 double count 34。

图 1-29

计数器自动启动

现在，当组件显示时，计数器会自动启动。

## 用 `customRef()` 方法自行管理响应性

在我们之前讲解的所有内容中，每当响应式变量更新时，它的新值都会自动反映到显示它的组件中。这一操作归功于 Vue.js 内部响应性机制的运作，它为我们自动完成了这一切。在大多数情况下，这正是我们所期望的行为。

然而，我们也可以创建自己的响应性机制。这使我们能够在响应式变量被显示之前或修改之前执行某些处理。

以下是使用这种机制的一些示例：

- **日期格式化**：在显示日期之前，我们根据使用该日期所在国家的格式对其进行格式化。日期在内部以 `YYYYMMDD` 格式存储，但显示时可能会采用 `DD/MM/YYYY` 格式以提升显示体验，或者遵循 `MM-DD-YYYY` 格式。

- **电子邮件验证**：一旦输入了电子邮件，我们先检查其格式是否正确，然后再进行存储。

- **字段输入时的处理**：我们不会对输入的每个字符都进行处理，而是等待输入达到最少字符数后再执行处理。这样可以避免向服务器发出过于频繁的请求。

- **检查密码格式**：有时需要检查所选密码是否具备某些特征，例如至少十个字符、至少一个数字、至少一个大写字母、至少一个小写字母等。

这一操作得以实现，要归功于 `customRef()` 方法，它允许创建具有特定行为的响应式变量。下面我们来研究 `customRef()` 方法如何工作，以定义新的响应式变量。

### 第一步：`customRef()` 的操作与使用

使用 `customRef()` 定义的响应式变量，其工作方式与使用 `ref()` 定义的变量相同。因此，变量的 `value` 属性允许对其进行读写访问。

然而，我们需要自行定义当读取变量时应返回什么内容，以及在变量值被初始化或修改时最终应包含什么内容。这就是使用 `customRef()` 而非 `ref()` 定义这种响应式变量的优势所在，因为我们可以修改变量的**读取结果**和/或**写入结果**，并且这种修改是集中式的（在 `customRef()` 方法内部完成）。

与 `ref()` 方法的区别在于，读取使用 `ref()` 定义的变量会返回变量内容的精确值，而写入操作则会将 `value` 属性中指定的值精确地写入变量。

使用 `customRef()` 创建变量时需要思考以下问题：

- 读取变量时，我们希望得到什么？

- 当变量被修改时，我们希望变量内容中得到什么？

如果这两个问题的答案都是保留当前值，那么直接使用 `ref()` 方法来创建响应式变量即可。在这种情况下，`customRef()` 方法不会带来任何额外的好处。

`customRef(callback)` 方法使用 `callback(track, trigger)` 函数，该函数返回一个具有 `{ get, set }` 属性的对象，这两个属性分别是定义变量读取（通过 `get()` 函数）和变量修改（通过 `set()` 函数）的函数。

- `get()` 函数必须返回访问变量时（读取时）想要读取的值。

- `set(newValue)` 函数必须设置变量的新值（写入时）。`newValue` 参数是想要写入的值，但它可以在 `set()` 方法中被修改。

回调函数的 `track()` 和 `trigger()` 参数是需要在触发读取（通过 `track()`）或更新（通过 `trigger()`）时调用的函数。

为了理解这些解释，最简单的方法是编写一个完成此工作的最小化程序。程序中写入的跟踪信息将有助于理解其工作方式。

我们创建一个由 `customRef()` 定义的 `count` 变量，每次点击 "count+1" 按钮，该变量就递增 `1`。

**递增由 `customRef()` 定义的计数变量（文件 `src/components/MyCounter.vue`）**

```
import { customRef } from 'vue';
// 创建一个自定义引用（customRef）
const count = customRef((track, trigger) => {
let value = 0;  // value 将是正在被追踪的变量，此处初始化为 0。
return {
get() {
// 当读取值时，追踪该依赖。
track();
console.log("get value =", value);
return value;
},
set(newValue) {
// 更新值并触发响应性。
value = newValue;
trigger();
console.log("set value =", value);
}
};
});
function increment() {
console.log("before increment value");
count.value += 1;  // 将变量的值增加 1。
console.log("after increment value");
}
```

`count` 变量是在调用 `customRef(callback)` 方法时创建的。创建 `count` 变量后，可以通过编写诸如 `count.value += 1` 这样的指令来使用它，此处将值递增 `1`。其使用原理与通过 `ref()` 创建的变量相同。

`customRef(callback)` 中使用的回调函数形式为 `callback(track, trigger)`，其中 `track()` 将在 `get()` 方法中使用，`trigger()` 将在 `set()` 方法中使用。

回调函数首先创建一个变量（此处为 `value`），该变量将是内部操作的变量，并对应于 `count` 变量的值。该变量在此处初始化为 `0`。

然后，回调函数返回一个定义了 `get()` 和 `set()` 方法的对象 `{ get, set }`：

- `get()` 方法调用 `track()` 方法，表明我们想要追踪下一个提到的变量，并且 `get()` 返回其值。

- 在此，我们想要返回读取 `count` 变量时将使用的变量的精确值，但我们也可以返回其他值。

- `set(newValue)` 方法调用 `trigger()` 方法，以表明我们将要修改变量的值，并且这个新值必须被纳入考虑。在此，我们将 `newValue` 赋值给 `value`，但我们也可以赋值其他值。

这里实现的功能与使用 `ref()` 方法的功能相对应。但是，通过在方法中执行的跟踪操作，可以观察到 `customRef()` 方法提供的内部运行机制。

让我们执行之前的程序，在控制台（按 F12 键）中显示跟踪信息：

![图 1-30](img/616467_1_En_1_Fig30_HTML.jpg)

*图 1-30 – 使用由 `customRef()` 定义的变量*

我们可以看到，在程序启动时，会调用 `get()` 方法来获取变量的值并将其显示在组件中。

接下来，让我们点击 "count+1" 按钮。

![图 1-31](img/616467_1_En_1_Fig31_HTML.jpg)

*图 1-31 – 递增由 `customRef()` 定义的变量*

点击 "count+1" 按钮时，会执行点击处理函数 `increment()`。我们从跟踪信息中可以看到，为了执行 `count.value += 1;` 指令，首先读取了值（通过 `get()`），然后更新了值（通过 `set()`）。之后，还会执行一次最终的读取（通过 `get()`），这对应于在组件中显示新值。

现在我们已经了解了 `customRef()` 的内部运行机制，接下来就使用它来产生一些更有趣的结果吧。

#### 第 2 步：限制变量的增量

在变量更新（`set()`方法）过程中，可以决定最终赋给变量的值。例如，我们可以创建一个计数器，使其在数值达到 10 时停止，无法继续增加。

在这个例子中，我们使用一个“count + 1”按钮来增加计数器，以及一个“count - 1”按钮来减少计数器。一旦达到最大值，我们只能减少计数器，之后可以再次增加。

**使用最大值（文件 `src/components/MyCounter.vue`）**

```
import { customRef } from 'vue';
// 不能超过的最大值
const maximum = 10;
// 创建自定义引用 (customRef)
const count = customRef((track, trigger) => {
  let value = 0;  // value 将是正在被追踪的变量，此处初始化为 0。
  return {
    get() {
      // 在读取值时追踪依赖。
      track();
      return value;
    },
    set(newValue) {
      // 更新值并触发响应性。
      if (newValue <= maximum) value = newValue;
      trigger();
    }
  };
});
function increment() {
  count.value += 1;  // 增加计数器的值。
}
function decrement() {
  count.value -= 1;  // 减少计数器的值。
}
```

```
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count: {{ count }}</p>
    <p>最大值: {{ maximum }}</p>
    <button @click="increment">count + 1</button>
    &nbsp;
    <button @click="decrement">count - 1</button>
  </div>
</template>
```

我们使用一个名为`maximum`的变量，其值为 10. 由于这个变量不会被修改，因此无需使其成为响应式变量。`count`变量由`customRef()`管理。只有当新值小于最大值时，`customRef()`管理的变量值才会被修改。当达到最大值（此处为 10）时，计数器被锁定：

![](img/616467_1_En_1_Fig32_HTML.jpg)

Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中包含文字“响应式变量 count 10”和“最大值 10”。

**图 1-32** 将计数器锁定在最大值

我们已经阻止了增加`count`变量值的可能性。让我们通过创建一个名为“composable”的函数来深入探讨程序结构，该函数可以轻松创建具有限制其值至最大值的特性的响应式变量。

#### 第 3 步：创建可组合函数 `useMaximum()` 以限制数值

我们不通过在组件代码中定义来创建`count`变量，而是创建一个生成所需变量的函数。这允许我们在程序的不同部分（如有必要）重用该函数。

这种方法将在第 6 章中探讨，对应的就是创建可组合函数（composables）。可组合函数是可以在程序的其他部分甚至在其他项目中使用的工具函数。

在这里，我们将创建`useMaximum()`可组合函数，它将响应式变量的值限制为指定的`max`值。

##### 创建并使用 `useMaximum(max)` 可组合函数（文件 `src/components/MyCounter.vue`）

```javascript
import { customRef } from 'vue';
// 不能超过的最大值
const maximum = 10;
const useMaximum = (max) => {
  // 创建自定义引用 (customRef)
  return customRef((track, trigger) => {
    let value = 0;  // value 将是正在被追踪的变量，此处初始化为 0。
    return {
      get() {
        // 在读取值时追踪依赖。
        track();
        return value;
      },
      set(newValue) {
        // 更新值并触发响应性。
        if (newValue <= max) value = newValue;
        trigger();
      }
    };
  });
}
const count = useMaximum(maximum);
function increment() {
  count.value += 1;  // 增加变量的值。
}
function decrement() {
  count.value -= 1;  // 减少变量的值。
}
```

```html
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count: {{ count }}</p>
    <p>最大值: {{ maximum }}</p>
    <button @click="increment">count + 1</button>
    &nbsp;
    <button @click="decrement">count - 1</button>
  </div>
</template>
```

`count`变量现在是在调用`useMaximum()`方法时创建的。这种方法允许我们轻松创建多个此类变量。

通常，可组合函数会被放在一个单独的文件中。因此，我们创建`useMaximum.js`文件，它对应于`useMaximum()`可组合函数的源代码。该文件放置于`src/composables`目录下，如果该目录不存在，则需要创建。

##### 可组合函数 `useMaximum()`（文件 `src/composables/useMaximum.js`）

```javascript
import { customRef } from "vue";
const useMaximum = (max) => {
  // 创建自定义引用 (customRef)
  return customRef((track, trigger) => {
    let value = 0;  // value 将是正在被追踪的变量，此处初始化为 0。
    return {
      get() {
        // 在读取值时追踪依赖。
        track();
        return value;
      },
      set(newValue) {
        // 更新值并触发响应性。
        if (newValue <= max) value = newValue;
        trigger();
      }
    };
  });
}
export default useMaximum;
```

随后，`MyCounter`组件的代码可以简化。只需将可组合函数`useMaximum()`文件导入到组件中即可：

##### 使用 `useMaximum()` 可组合函数的 MyCounter 组件（文件 `src/components/MyCounter.vue`）

```javascript
import useMaximum from "../composables/useMaximum.js"
// 不能超过的最大值
const maximum = 10;
const count = useMaximum(maximum);
function increment() {
  count.value += 1;  // 增加变量的值。
}
function decrement() {
  count.value -= 1;  // 减少变量的值。
}
```

```html
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count: {{ count }}</p>
    <p>最大值: {{ maximum }}</p>
    <button @click="increment">count + 1</button>
    &nbsp;
    <button @click="decrement">count - 1</button>
  </div>
</template>
```

组件的代码得到了简化。其功能保持不变。

#### 第四步：创建可组合函数 `useFormatDate()` 来格式化日期

使用 `customRef()` 的最后一个示例是创建一个可组合函数，用于根据所需格式显示日期：

-   `MM-DD-YYYY`（内部格式 `en-US`）
-   `DD-MM-YYYY`（内部格式 `en-GB`）
-   `MM/DD/YYYY`（内部格式 `en-US`）
-   `DD/MM/YYYY`（内部格式 `en-GB`）

`useFormatDate()` 可组合函数返回一个具有所需格式的响应式变量。

##### 可组合函数 `useFormatDate(date, format)`（文件 `src/components/MyCounter.vue`）

# 使用 `customRef` 创建可组合函数

## 日期格式化示例

```javascript
import { customRef } from "vue";
const formatDate = (date, format) => {
const options = { year: 'numeric', month: '2-digit', day: '2-digit' };
if (format == "MM-DD-YYYY")
return date.toLocaleDateString('en-US', options).replace(/\//g, '-');
else if (format == "DD-MM-YYYY")
return date.toLocaleDateString('en-GB', options).replace(/\//g, '-');
else if (format == "MM/DD/YYYY")
return date.toLocaleDateString('en-US', options);
else if (format == "DD/MM/YYYY")
return date.toLocaleDateString('en-GB', options);
}
const useFormatDate = (date, format) => {
return customRef((track, trigger) => {
let value = date;  // value 将是被追踪的变量
return {
get() {
// 在读取值时追踪依赖关系
track();
return formatDate(value, format);
},
set(newValue) {
// 更新值并触发响应性
value = newValue;
trigger();
}
};
});
};
const date= new Date();  // 当前日期
const dateMMDDYYYY = useFormatDate(date, "MM-DD-YYYY");
const dateDDMMYYYY = useFormatDate(date, "DD-MM-YYYY");
const dateMMDDYYYY_slash = useFormatDate(date, "MM/DD/YYYY");
const dateDDMMYYYY_slash = useFormatDate(date, "DD/MM/YYYY");

MyCounter Component

Current date : {{date}}

Date (MM-DD-YYYY) : {{ dateMMDDYYYY }}

Date (DD-MM-YYYY) : {{ dateDDMMYYYY }}

Date (MM/DD/YYYY) : {{ dateMMDDYYYY_slash }}

Date (DD/M/YYYY) : {{ dateDDMMYYYY_slash }}
```

我们用不同的格式显示了今天的日期。获得的结果显示如下：

![Vue 应用程序窗口截图。](img/616467_1_En_1_Fig33_HTML.jpg)

**图 1-33** – 以不同格式显示日期

与之前的示例一样，最好创建一个单独的文件来存放可组合函数的代码。这简化了组件的编写，并允许在其他组件中使用该可组合函数。

`useFormatDate()` 可组合函数的文件将被注册在一个名为 `useFormatDate.js` 的文件中，该文件位于 `src/composables` 目录下。

### 可组合函数 `useFormatDate()`（文件 `src/composables/useFormatDate.js`）

```javascript
import { customRef } from "vue";
const formatDate = (date, format) => {
const options = { year: 'numeric', month: '2-digit', day: '2-digit' };
if (format == "MM-DD-YYYY")
return date.toLocaleDateString('en-US', options).replace(/\//g, '-');
else if (format == "DD-MM-YYYY")
return date.toLocaleDateString('en-GB', options).replace(/\//g, '-');
else if (format == "MM/DD/YYYY")
return date.toLocaleDateString('en-US', options);
else if (format == "DD/MM/YYYY")
return date.toLocaleDateString('en-GB', options);
}
const useFormatDate = (date, format) => {
return customRef((track, trigger) => {
let value = date;  // value 将是被追踪的变量
return {
get() {
// 在读取值时追踪依赖关系
track();
return formatDate(value, format);
},
set(newValue) {
// 更新值并触发响应性
value = newValue;
trigger();
}
};
});
};
export default useFormatDate;
```

`MyCounter` 组件的代码如下所示：

### 使用 `useFormatDate()` 可组合函数的 `MyCounter` 组件（文件 `src/components/MyCounter.vue`）

```javascript
import useFormatDate from "../composables/useFormatDate.js"
const date= new Date();  // 当前日期
const dateMMDDYYYY = useFormatDate(date, "MM-DD-YYYY");
const dateDDMMYYYY = useFormatDate(date, "DD-MM-YYYY");
const dateMMDDYYYY_slash = useFormatDate(date, "MM/DD/YYYY");
const dateDDMMYYYY_slash = useFormatDate(date, "DD/MM/YYYY");

MyCounter Component

Current date : {{date}}

Date (MM-DD-YYYY) : {{ dateMMDDYYYY }}

Date (DD-MM-YYYY) : {{ dateDDMMYYYY }}

Date (MM/DD/YYYY) : {{ dateMMDDYYYY_slash }}

Date (DD/M/YYYY) : {{ dateDDMMYYYY_slash }}
```

## 第五步：输入大写文本

此机制的另一个用途是，例如，输入大写文本，这可以使应用程序中的姓名输入标准化。当字符输入到字段中时，该字段会被转换为大写。

我们仍然使用 `MyCounter` 组件，其中显示了一个对应于输入字段的变量 `name`。为了实现这一点，我们使用了 `v-model` 指令，该指令将在下一章中解释。

无论输入的字母是什么，字段中的输入都会以大写字母显示。

### 输入大写文本（文件 `src/components/MyCounter.vue`）

```javascript
import { customRef } from 'vue';
const name = customRef((track, trigger) => {
let value = "";  // value 将是被追踪的变量
return {
get() {
// 在读取值时追踪依赖关系
track();
return value.toUpperCase();
},
set(newValue) {
// 更新值并触发响应性
value = newValue;
trigger();
}
};
});

 MyCounter Component 
Uppercase Input:

Variable name: 

Variable name: {{ name }}
```

如前所述，只需将要从变量中读取的值替换为其大写表示形式即可。这是在 `get()` 方法中完成的。

![Vue 应用程序窗口截图。](img/616467_1_En_1_Fig34_HTML.jpg)

**图 1-34** – 大写姓名输入

也可以创建一个单独的文件，定义带有 `initialValue` 参数的 `useUpperCase(initialValue)` 可组合函数。文件 `useUpperCase.js` 将放置在 `src/composables` 目录中。

### 可组合函数 `useUpperCase(initialValue)`（文件 `src/composables/useUpperCase.js`）

## 使用 `useUpperCase()` 可组合函数的 `MyCounter` 组件

在 `MyCounter` 组件中使用 `useUpperCase()` 可组合函数的方式如下：

文件 `src/components/MyCounter.vue`

```javascript
import useUpperCase from "../composables/useUpperCase.js"
const name = useUpperCase("eric");

 MyCounter Component 
Uppercase Input:

Variable name: 

Variable name: {{ name }}
```

该组件被初始化，变量 `name` 设置为值 `eric`，该值会立即以大写形式显示在输入字段和随后的文本中。

![Vue 应用程序窗口截图。](img/616467_1_En_1_Fig35_HTML.jpg)

**图 1-35** – 使用 `useUpperCase()` 可组合函数

## 结论

在专门学习 Vue.js 的第一天里，我们已经取得了很大进展！我们涵盖了创建第一个 Vue.js 应用程序所需的必要步骤，从安装 Vue.js 到分析生成的文件。

我们还深入探讨了诸如组件结构、响应式、定义方法和计算属性以及管理组件生命周期等关键概念。

在接下来的章节中，我们将进一步深化 Vue.js 技能，探索更高级的概念，以创建高性能的 Web 应用程序。准备好迎接这段激动人心的学习之旅的后续内容吧！