# 创建第一个 Vue.js 应用程序

创建 Vue.js 应用程序需要安装 Vue CLI 工具，该工具可在从 Node.js 服务器安装 `npm` 工具后下载。

## 步骤 1：安装 Node.js 和 Vue CLI

确保你的系统已安装 Node.js，你可以从 Node.js 官方网站 (https://nodejs.org/) 下载。接下来，在终端中使用 `npm install -g @vue/cli` 命令安装 Vue CLI：

![](img/616467_1_En_1_Fig3_HTML.jpg)

一个终端窗口的截图。截图显示了安装进度和文档路径，以及变量 timing i d e。

图 1-3
Vue CLI 安装

一旦 Vue CLI 安装完成，你就可以使用 `vue create` 命令来创建 Vue.js 应用程序。

## 步骤 2：创建 Vue.js 应用程序

安装 Vue CLI 后，你可以通过运行命令 `vue create vueapp` 来创建一个新的 Vue.js 项目。这将在新创建的 `vueapp` 目录中创建 `vueapp` 应用程序：

![](img/616467_1_En_1_Fig4_HTML.jpg)

一个终端窗口的截图。截图显示了选择预设的提示，选项包括 Vue 3 和 Vue 2。Vue 3 被高亮显示，并带有“手动选择功能”选项。

图 1-4
使用 Vue CLI 创建 Vue.js 应用程序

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

## 分析 Vue.js 应用程序中默认创建的文件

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



#### 第 5 步：`src/main.js`

`main.js` 文件对于启动 Vue.js 应用至关重要。让我们来看看它的内容：

**文件 `src/main.js`**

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

#### 第 6 步：`src/App.vue`

我们之前解释过，`App.vue` 文件与 `App` 组件相关联，该组件将显示在 HTML 页面中。`App` 组件使用 Vue.js 框架提供的语法描述了 Vue.js 应用的结构。以下是 `App.vue` 文件的内容：

**App 组件 (`src/App.vue` 文件)**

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

1.  **<template> 部分**
    *   `<template>` 标签之间的内容定义了组件的 HTML 结构。
    *   它包含一个显示 Vue.js 标志的 `<img>` 标签，以及一个带有 `"msg"` 属性的 `<HelloWorld>` 组件。

2.  **<script> 部分**
    *   `<script>` 部分包含了组件的 JavaScript 逻辑。
    *   它从 `HelloWorld.vue` 文件中导入了 `HelloWorld` 组件。
    *   导出的对象（通过 `export default` 语句）定义了组件的名称（此处为 `"App"`）以及它使用的组件（本例中为 `"HelloWorld"`）。

3.  **<style> 部分**
    *   `<style>` 部分包含了组件的 CSS 样式规则。
    *   具有 `id` 为 `"app"` 的元素通过多种 CSS 属性进行了样式设计，以格式化应用。回想一下，具有 `id` 为 `"app"` 的元素正是 Vue.js 应用“挂载”到的那个元素。

总而言之，`App.vue` 文件结合了 HTML 结构、JavaScript 逻辑和 CSS 样式，来定义应用的主体组件。它导入了 `HelloWorld` 组件，并在此组件内显示 Vue.js 标志和一条消息。样式应用于具有 `id` 为 `"app"` 的主容器。该文件构成了应用的视觉和功能基础。

这个 `App.vue` 文件（与 `App` 组件关联）稍后需要进行修改，以显示我们自己的 Vue.js 应用。

我们已经描述了 `src` 目录中的两个主要文件，即 `main.js` 文件和 `App.vue` 文件。我们已经看到 `App` 组件使用了另一个名为 `HelloWorld` 的组件。这个新组件位于应用的 `components` 目录中。让我们描述一下 `components` 目录的内容，特别是与 `HelloWorld` 组件关联的 `HelloWorld.vue` 文件。

#### 第 7 步：`src/components` 目录

`src/components` 目录包含描述 Vue.js 应用内部组件的文件。如果需要更结构化的组织方式，可以添加子目录。

让我们检查一下该目录中当前存在的文件。它是与 `HelloWorld` 组件关联的 `HelloWorld.vue` 文件。

**HelloWorld 组件 (`src/components/HelloWorld.vue` 文件)**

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

#### 第 8 步：`src/assets` 目录

`src/assets` 目录用于存储应用的静态文件，例如图片或用于整个 Vue.js 应用的全局 CSS 文件。在我们的案例中，它只包含 `logo.png` 文件，该文件对应于 Vue.js 应用中显示的图像。

我们现在已经完成了对使用 `vue create vueapp` 命令创建的默认 Vue.js 应用 `"vueapp"` 中每个文件和目录的快速描述。我们已经看到，描述我们应用的文件主要位于 `src` 目录及其子目录中。

我们接下来将解释如何根据我们想要实现的目标，通过将 Vue.js 应用分解成不同的组件来进行设计。



