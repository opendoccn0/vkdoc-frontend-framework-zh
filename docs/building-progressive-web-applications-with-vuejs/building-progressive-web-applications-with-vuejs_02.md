# 1. 创建你的第一个渐进式网络应用

欢迎踏上构建你的第一个渐进式网络应用（PWA）的旅程。在本章中，我们将构建`VueNoteApp`，这是一个简单的笔记本应用，然后将其转换为一个 PWA，并在此过程中探索一些关键概念。

## 什么是 PWA？

PWA 代表了网页开发演进方向的一种趋势。因此，接触并花时间研究这项技术至关重要。

PWA 是网页交互与移动应用用户体验的交汇点。你会在 PWA 中发现以下一些特性：

- *渐进式*：它们适用于每一位用户。
- *自适应*：无论设备是移动端、桌面端、平板电脑还是其他类型，其功能都能适应设备。
- *独立于连接*：除优质连接或 LiFi 外，它们还支持离线功能。
- *应用风格*：对用户而言，PWA 类似于从应用商店下载的应用。
- *时时更新*：得益于其缓存策略，只要有网络连接，它们就会更新。
- *安全*：它们通过 HTTPS 运行。
- *可发现*：搜索引擎能够索引 PWA 并将其识别为应用。
- *可再交互*：用户安装后，可以像从商店下载的应用一样，允许发送推送通知。
- *可安装*：它们允许用户在设备上像安装从商店下载的应用一样，通过访问图标来使用该应用。
- *可分享*：可以通过 URL 轻松分享。

要熟悉 PWA 的强大功能，请访问 [`https://pwa.rocks/`](https://pwa.rocks/)。

## 为什么要构建 PWA？

PWA 开辟了一个全新的可能性领域，能够扩展网络应用的能力，并为用户提供熟悉的体验。选择构建 PWA 而非其他技术的一些优势如下：

- *网络平台*：网络功能强大且已扩展至主流的移动端和桌面端操作系统。
- *网页开发者*：入门网页开发门槛低且包容性强。所有网络技术都是开放的，没有软件限制。
- *分发*：网络浏览器就是分发渠道。PWA 可以通过 URL 轻松分享。
- *易于部署*：无需等待修复或新功能的审批；只需将代码推送到服务器，瞬间就能获得新版本。
- *低摩擦*：对于新用户来说，应用商店的使用体验可能令人紧张。使用 PWA，你只需一个链接即可安装。

## PWA 的结构是什么？

广义上讲，渐进式应用就是一个常规的单页应用。也就是说，它们具有网络应用或单页应用（SPA）的常规结构，包含一个索引文件（`index.html`）以及 HTML、层叠样式表（CSS）和 JavaScript（JS）文件。但除了这些元素之外，还需要满足另外三个条件才能被视为 PWA：

1. *清单文件*：描述 PWA 信息的文件。
2. *应用图标*：安装在移动设备上时用作图标的图像。
3. *服务工作线程*：在浏览器中注册的 JS 文件，用于执行缓存、推送通知等任务。

那么，在介绍一些先决条件之后，我们将着手创建这些内容。

## 入门准备

要开始构建我们的第一个 PWA，我们需要了解并安装一些技术。



### Node.js

`Node.js` 是一个 JS 运行时环境。大多数使用 JS 的项目都通过 `Node` 来安装依赖项，并创建脚本来自动化开发工作流程。

你可以从 [`https://nodejs.org/en/`](https://nodejs.org/en/) 下载 `Node` 并将其安装到你的机器上。

下载安装程序后，运行它（图 1-1）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig1_HTML.jpg](img/483082_1_En_1_Fig1_HTML.jpg)

图 1-1

`Node.js` 安装包

按照说明操作。图 1-2 显示了欢迎页面。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig2_HTML.jpg](img/483082_1_En_1_Fig2_HTML.jpg)

图 1-2

安装步骤 1

完成此步骤后，打开终端并运行：

```
$node -v
```

如果一切正常，你将在终端中看到 `Node` 的版本号（图 1-3）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig3_HTML.jpg](img/483082_1_En_1_Fig3_HTML.jpg)

图 1-3

终端 `node` 版本命令

### npm

当你安装 `Node.js` 时，也会安装 `npm`，它是 JS 的包管理器。它是 `Node` 的默认包管理器，包含一个名为 `npm` 的命令行客户端，以及一个名为 `npm registry` 的在线包数据库。

检查你正在运行的 `npm` 版本（图 1-4）：

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig4_HTML.jpg](img/483082_1_En_1_Fig4_HTML.jpg)

图 1-4

终端 `npm` 版本命令

```
$npm -v
```

### Google Chrome

`Chrome` 是一个对 PWA 提供出色支持的网页浏览器，并包含 `Chrome DevTools`，这对开发者来说是一个便捷的功能。你可以从以下地址下载并安装：

[`https://www.google.com/chrome/`](https://www.google.com/chrome/)

要安装，只需运行安装程序并按照步骤操作。结果如图 1-5 所示。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig5_HTML.jpg](img/483082_1_En_1_Fig5_HTML.jpg)

图 1-5

已安装 `Google Chrome`

### Chrome DevTools

如前所述，`Chrome DevTools`（图 1-6）是 `Google Chrome` 浏览器内置的一套 Web 开发者工具。`DevTools` 帮助开发者诊断应用中的问题，并让他们的应用运行得更快。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig6_HTML.jpg](img/483082_1_En_1_Fig6_HTML.jpg)

图 1-6

`Google Chrome DevTools`

### Lighthouse

`Lighthouse` 是一个开源、自动化的工具，用于提高网页质量（图 1-7）。默认情况下，`Chrome DevTools` 在 `Audits` 选项卡中集成了 `Lighthouse`。了解更多关于 `Lighthouse` 的信息，请访问 [`https://developers.google.com/web/tools/lighthouse/`](https://developers.google.com/web/tools/lighthouse/)。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig7_HTML.jpg](img/483082_1_En_1_Fig7_HTML.jpg)

图 1-7

`Google Chrome DevTools Audits` 选项卡

### Vue

在本书各章的示例中，我们将使用 `Vue.js` 框架。`Vue.js` 是一个直观且令人耳目一新的 JS 框架。`Vue` 主要专注于视图层，但我们可以添加所需的功能，并利用其生态系统中的所有工具构建强大的 PWA。

在项目中使用 `Vue` 非常简单。将以下内容添加到 `index.html` 中：

或

### Vue CLI

`Vue CLI` 是一个用于快速 `Vue.js` 开发的完整系统。借助 `Vue CLI`，我们可以避免在处理 `Webpack`、`ESLint` 和其他工具时的额外工作，只需专注于在应用中构建业务逻辑。在你的终端中安装 `Vue CLI`：

```
$npm install -g @vue/cli
```

### Material Design

`Material Design` 是一种视觉语言，它融合了优秀设计的永恒原则与技术和科学的创新。它被用于 Web 和 Android 设备。你可以通过第三方库将 `Material Design` 添加到你的 Web 应用程序中。以下是一些最流行的库：

*   [`https://getmdl.io/`](https://getmdl.io/)
*   [`https://materializecss.com/`](https://materializecss.com/)
*   [`https://www.muicss.com/`](https://www.muicss.com/)

在我们的项目中，我们将使用 `Vuetify`，因为它是专门为 `Vue` 设计的。

### Vuetify

`Vuetify` 是一个为 `Vue` 设计的语义化组件框架。它旨在提供清晰、语义化、可复用的组件，使构建应用程序变得轻而易举。要了解更多关于 `Vuetify` 的信息，请访问 [`https://github.com/vuetifyjs/vuetify#introduction`](https://github.com/vuetifyjs/vuetify%2523introduction)。简而言之，`Vuetify` 是一个元素集合，允许你将 `Material Design` 的指导原则应用到应用程序中。

要在项目中使用 `Vuetify`，我们需要使用 `Vue CLI` 在 `Vue` 中创建一个项目。在项目内部，我们需要运行：

```
$ vue add vuetify
```

### Workbox

`Workbox` 是一组库和 `Node` 模块，可以轻松地缓存资源并充分利用构建 PWA 的功能。要了解更多关于 `Workbox` 的信息，请访问 [`https://developers.google.com/web/tools/workbox/`](https://developers.google.com/web/tools/workbox/)。你需要在你的系统上安装它：

```
$npm install workbox-cli --global
```

### Firebase

`Firebase` 是一项云服务，可帮助自动化后端开发任务。`Firebase` 是一个无需后端知识即可保存数据和资源以及验证用户身份的平台。`Firebase` 功能强大，并且由 Google 提供支持。你需要在你的终端上安装 `Firebase CLI`：

```
$npm install -g firebase-tools
```

此外，你还需要注册：

[`https://firebase.google.com/`](https://firebase.google.com/)

现在我们需要创建一个新项目。我创建了 `appress-book-pwa` 项目，在其中将所有这些特性与我们的 PWA 连接起来（图 1-8）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig8_HTML.jpg](img/483082_1_En_1_Fig8_HTML.jpg)

图 1-8

`Firebase` 网络控制台项目概览

### Firebase Hosting

`Firebase Hosting` 是一项托管服务，我们可以在其中提供所有静态文件、关联我们的域名，并通过简单的部署快速获取安全套接字层（SSL）证书。

你可以在你的网络控制台 ([`https://console.firebase.google.com`](https://console.firebase.google.com)) 的 `Develop ➤ Hosting` 中找到 `Firebase Hosting`（图 1-9）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig9_HTML.jpg](img/483082_1_En_1_Fig9_HTML.jpg)

图 1-9

`Firebase` 网络控制台托管

### Firebase Database

`Firebase Database` 是一项允许我们添加远程数据库来保存用户数据的服务。此外，它还是在我们的应用程序中处理实时数据的一个绝佳选择——这意味着，我们可以从移动设备和桌面端打开我们的应用程序，并且会看到相同的信息（图 1-10）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig10_HTML.jpg](img/483082_1_En_1_Fig10_HTML.jpg)

图 1-10

`Firebase` 网络控制台数据库

### Firebase Cloud Messaging

`Firebase Cloud Messaging` 是一项服务，允许我们在无需处理棘手的服务器设置的情况下发送推送通知。



### Git

Git 是一款版本控制系统，旨在处理项目中的各类变更。我们将使用 Git 来管理我们的 Web 应用项目，并处理在每章中逐步遇到的推进步骤。你可以从以下网址下载并安装 Git：

[`https://git-scm.com/downloads`](https://git-scm.com/downloads)

下载安装程序，然后运行向导（图 1-11）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig11_HTML.jpg](img/483082_1_En_1_Fig11_HTML.jpg)

图 1-11 Git 安装程序步骤 1

按照步骤操作。图 1-12 提供了一个示例。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig12_HTML.jpg](img/483082_1_En_1_Fig12_HTML.jpg)

图 1-12 Git 安装程序步骤 3

### Visual Studio Code

Visual Studio Code 是一款免费的代码编辑器，通过一系列集成工具帮助我们进行开发。它还提供了通过插件进行扩展的可能性。你可以从以下地址下载：

[`https://code.visualstudio.com/`](https://code.visualstudio.com/)

在所有平台上安装都很简单。这里我在 macOS 上进行演示。在你的电脑上解压软件包（图 1-13）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig13_HTML.jpg](img/483082_1_En_1_Fig13_HTML.jpg)

图 1-13 Visual Studio Code 解压软件包

然后，只需将 Visual Studio Code 拖放到“应用程序”文件夹中（图 1-14）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig14_HTML.jpg](img/483082_1_En_1_Fig14_HTML.jpg)

图 1-14 将 Visual Studio Code 拖放到“应用程序”文件夹

虽然代码编辑器有很多种，但我们在本书中使用 Visual Studio Code，主要是因为它是免费的、运行流畅，并且拥有庞大的插件生态系统。

## 应用壳模型

应用壳模型包含激活用户界面所需的最基本的 HTML、CSS 和 JS。缓存用于提高重复访问的可靠性。这样，应用壳并非每次用户访问时都从网络加载，而是从缓存中加载。只有关键性的网络内容（通常是更新后的内容）才会被加载。

在我们的应用中，我们将应用壳定义为页头、背景和主按钮，它们每次都从缓存中加载（图 1-15）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig15_HTML.jpg](img/483082_1_En_1_Fig15_HTML.jpg)

图 1-15 VueNoteApp 中的应用壳设计

此外，内容（图 1-16）包括从网络动态加载的元素。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig16_HTML.jpg](img/483082_1_En_1_Fig16_HTML.jpg)

图 1-16 VueNoteApp 中的内容元素设计

我们可以将应用壳模型视为 UI 的骨架，以及让应用运行起来所必需的核心组件。应用壳架构的优势如下：

* **性能快速**：静态的 HTML、CSS 和 JS 在首次访问时被缓存，因此在重复访问时可以立即加载。
* **类似原生应用体验**：我们可以创建支持离线功能的体验，类似于从应用商店下载的原生应用。
* **数据使用最少**：仅在必要时才为用户获取数据。

应用壳模型非常适合与 Service Worker 一起使用。我们可以缓存应用壳，使其能够离线工作，并使用 JS 填充其内容。

## 我们的应用

在本书中，我们将构建 `VueNoteApp`（图 1-17）。这是一个简单的笔记本应用，如果你的手机也与 Firebase 连接，我们可以用它来收集备忘，并在我们在线时更新信息。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig17_HTML.jpg](img/483082_1_En_1_Fig17_HTML.jpg)

图 1-17 VueNoteApp 设计

在每一章中，我们都会学习一项新技能，并扩展 `VueNoteApp` 的功能。你可以在以下地址找到所有源代码：

[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)

我建议你克隆这个仓库，当你在逐章操作时没有得到预期结果时，可以用它来扫除障碍。我按步骤将代码分开存放。你可以使用以下命令进入特定阶段：

```
$git checkout [version]
```

我已经为你包含了 `[version]`。当我在本书中提及时，你可以在需要时直接切换到那里。

让我们开始吧。首先，我们需要使用 Vue CLI 创建我们的项目（图 1-18）：

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig18_HTML.jpg](img/483082_1_En_1_Fig18_HTML.jpg)

图 1-18 Vue CLI 的 `create` 命令

```
$vue create vue-note-app
```

我们想要一个名为 `vue-note-app` 的文件夹，其中包含反映 Vue 项目基本结构的一系列文件。接下来，我们通过以下操作从 Visual Studio Code 打开这个项目：

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig19_HTML.jpg](img/483082_1_En_1_Fig19_HTML.jpg)

图 1-19 Visual Studio Code 打开文件夹

1. 打开 Visual Studio Code。
2. 转到文件 ➤ 打开…（图 1-19）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig20_HTML.jpg](img/483082_1_En_1_Fig20_HTML.jpg)

图 1-20 `vue-note-app` 文件夹

3. 在你的电脑上搜索 `vue-note-app` 文件夹并选中它（图 1-20）。

你应该能在编辑器中看到项目中的所有文件（图 1-21）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig21_HTML.jpg](img/483082_1_En_1_Fig21_HTML.jpg)

图 1-21 Visual Studio Code 的 `explorer` 文件夹

这个文件夹中重要的地方在于 `src`，这是我们编写代码的地方（图 1-22）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig22_HTML.jpg](img/483082_1_En_1_Fig22_HTML.jpg)

图 1-22 Visual Studio Code 的 `src` 文件

在终端中，当 Vue CLI 完成时，在终端中运行以下命令：

```
$cd vue-note-app
$npm run serve
```

现在访问 `http://localhost:8080`。你应该会看到图 1-23 所示的页面。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig23_HTML.png](img/483082_1_En_1_Fig23_HTML.png)

图 1-23 Vue 项目 `npm run serve`

恭喜！你已经在 Vue.js 中建立了第一个应用。你可以从仓库（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）中通过以下命令切换到该状态：

```
$git checkout v1.0.1
```

现在我们可以检查它在手机屏幕上的外观。为此，我们使用 Chrome 开发者工具。在 Chrome 标签页上点击右键，选择“检查”（如图 1-24 所示），或者按 Command+Option+C (Mac) 或 Control+Shift+C (Windows、Linux、Chrome OS)。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig24_HTML.png](img/483082_1_En_1_Fig24_HTML.png)

图 1-24 Google Chrome 右键 ➤ 检查

在屏幕右上方选择“停靠侧边栏”（图 1-25）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig25_HTML.jpg](img/483082_1_En_1_Fig25_HTML.jpg)

图 1-25 Google Chrome 开发者工具更改停靠侧边栏



之后，您应该会看到 Chrome DevTools 停靠在侧边（图 1-26）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig26_HTML.jpg](img/483082_1_En_1_Fig26_HTML.jpg)

**图 1-26**  
侧边视图下的 Google Chrome DevTools

选择切换设备工具栏（图 1-27 中右上角的图标），或按下 `Command+Shift+M` (Mac)。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig27_HTML.jpg](img/483082_1_En_1_Fig27_HTML.jpg)

**图 1-27**  
Google Chrome DevTools 切换设备工具栏

现在我们可以将我们的应用视为移动应用（图 1-28）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig28_HTML.jpg](img/483082_1_En_1_Fig28_HTML.jpg)

**图 1-28**  
Google Chrome iPhone 5/SE 视图

您可以通过访问设备下拉菜单来切换屏幕分辨率（图 1-29）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig29_HTML.jpg](img/483082_1_En_1_Fig29_HTML.jpg)

**图 1-29**  
Google Chrome DevTools 设备视图

我更喜欢使用 iPhone 5/SE 的屏幕分辨率，因为它在开发环境中是一个很好的屏幕比例参考点。现在让我们将 Vuetify 添加到项目中：

```
$npm install vuetify --save
```

我们需要进入 `src/main.js` 文件并添加

```
import Vue from 'vue'
import App from './App.vue'
import Vuetify from 'vuetify'
import 'vuetify/dist/vuetify.min.css'
Vue.config.productionTip = false
Vue.use(Vuetify)
new Vue({
render: h => h(App),
}).$mount('#app')
```

### 注意

`main.js` 是驱动我们应用的主入口 JS 文件。如果你看到这个文件，会注意到我们正在导入 Vue 库和 `App.vue` 组件。之后，我们创建了一个 `Vue` 实例。`Vue` 实例是一个代表我们根组件的对象，而根组件则代表我们的应用程序。

现在我们可以使用 Vuetify 组件了，但我们也想使用图标。为此，我们需要将 Material Icons 字体添加到 `public/index.html` 文件中：

### 注意

Material Icons 字体是一种遵循 Material Design 指南，轻松添加外观和样式的便捷方式。

```
...

...
```

此外，我们还需要在 `src/App.vue` 文件的 `<template></template>` 中进行一些修改：

### 注意

`App.vue` 是 Vue 世界中的一个文件组件。它包含三块代码——HTML、CSS 和 JS——我之前提到过。刚开始理解起来可能有些棘手，但这是创建自包含组件的好方法，这些组件在一个文件中包含了我们所需的一切。

```

arrow_back

VueNoteApp

```

在上面的代码中，我们添加了 `<v-toolbar>` 和 `<v-content>` 组件，它们由 Vuetify 提供。在 Vue.js 中，我们构建新的模块以在浏览器中显示。这些模块被称为 *Vue 组件*，我们以对自己有意义的方式来命名它们。理解 Vue 组件的一种方法是将其类比为 HTML5 中的 `<audio>` 或 `<video>` 标签。您知道，当您将它们添加到 HTML 中时，就会显示音频或视频播放器。

如果一切正常，您应该能够看到我们的应用具有 Material Design 的用户体验/UI（图 1-30）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig30_HTML.jpg](img/483082_1_En_1_Fig30_HTML.jpg)

**图 1-30**  
带有 Material 工具栏的 VueNoteApp

您可以通过以下命令从 [`repo`](https://github.com/carlosrojaso/appress-book-pwa) (`https://github.com/carlosrojaso/appress-book-pwa`) 获取此版本：

```
$git checkout v1.0.2
```

## 构建我们的清单文件

清单文件是一种向 Web 浏览器，尤其是移动设备指明我们的 Web 应用可以安装以及如何显示的方式。它是一个 JSON 文件，我们在其中指定多个属性及其值。

清单文件会被放置在我们应用的根目录下，文件名为 `manifest.json`。在其中，我们指定诸如应用的名称、应用的一个或多个图标、一个名称、是垂直显示还是水平显示、与您网站外观和感觉一致的主题和颜色等内容。

为了生成清单文件，我们现在使用一个生成器。不过，在第 2 章中，我们将从头开始创建清单文件。

`https://app-manifest.firebaseapp.com/`

我们用于上传的图标位于此处：

`https://github.com/carlosrojaso/appress-book-pwa/blob/c9191ea119ecd0d7ebe0053cde0cdc909b877780/public/icons/icon-512x512.png`

我们设置以下选项并生成图标。生成器会创建我们需要的 JSON 文件，然后我们将它附加到我们的应用中（图 1-31）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig31_HTML.jpg](img/483082_1_En_1_Fig31_HTML.jpg)

**图 1-31**  
Web 应用清单生成器

最后，您应该会看到类似于以下的内容：

```
{
"name": "VueNoteApp",
"short_name": "VueNoteApp",
"theme_color": "#36495d",
"background_color": "#36495d",
"display": "standalone",
"orientation": "portrait",
"Scope": "/",
"start_url": "/",
"icons": [
{
"src": "./icons/icon-72x72.png",
"sizes": "72x72",
"type": "image/png"
},
{
"src": "./icons/icon-96x96.png",
"sizes": "96x96",
"type": "image/png"
},
{
"src": "./icons/icon-128x128.png",
"sizes": "128x128",
"type": "image/png"
},
{
"src": "./icons/icon-144x144.png",
"sizes": "144x144",
"type": "image/png"
},
{
"src": "./icons/icon-152x152.png",
"sizes": "152x152",
"type": "image/png"
},
{
"src": "./icons/icon-192x192.png",
"sizes": "192x192",
"type": "image/png"
},
{
"src": "./icons/icon-384x384.png",
"sizes": "384x384",
"type": "image/png"
},
{
"src": "./icons/icon-512x512.png",
"sizes": "512x512",
"type": "image/png"
}
],
"splash_pages": null
}
```

当您按下“Generate ZIP”按钮时，您将获得包含图标和 JSON 文件的压缩包。只需将它们移动到 `public/folder` 目录下。

接下来，我们需要告诉我们的 Web 应用存在一个清单文件。为此，请将以下行添加到 `index.html` 文件中：

```

```

您可以通过以下命令从 [`repo`](https://github.com/carlosrojaso/appress-book-pwa) (`https://github.com/carlosrojaso/appress-book-pwa`) 获取此版本：

```
$git checkout v1.0.3
$npm run serve
```

现在来检查 `manifest.json`。我们打开 Chrome DevTools 并选择“Application”选项卡。然后，选择 Manifest。这样，关于我们应用的信息就会显示在屏幕上（图 1-32）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig32_HTML.jpg](img/483082_1_En_1_Fig32_HTML.jpg)

**图 1-32**  
Google Chrome DevTools 清单属性视图

至此，我们拥有了将应用转换为 PWA 所需的三个条件中的两个：一个 Web 清单和一个应用图标。在下一节中，我们将创建 Service Worker。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将以下英文文本翻译成中文。


## 创建我们的 Service Worker

Service Worker 是一个在后台运行的脚本（JS 文件），无论网页是否打开，它都会运行。要实现离线支持和推送通知等功能，都需要用到它。

为了创建我们的 Service Worker，我们使用一个名为 [Workbox](https://developers.google.com/web/tools/workbox/) 的库（更多信息，请访问 [`https://developers.google.com/web/tools/workbox/`](https://developers.google.com/web/tools/workbox/)），它是 [sw-toolbox](https://github.com/GoogleChromeLabs/sw-toolbox) 和 [sw-precache](https://github.com/GoogleChromeLabs/sw-precache)（更多信息，请访问 [`https://github.com/GoogleChromeLabs/sw-toolbox`](https://github.com/GoogleChromeLabs/sw-toolbox) 和 [`https://github.com/GoogleChromeLabs/sw-precache`](https://github.com/GoogleChromeLabs/sw-precache)）的继任者。我们在本章的“入门”部分已经安装了这个库。

你可以通过运行以下命令来检查 Workbox 是否在你的机器上正常工作：

```
$ workbox --version
```

屏幕上应该会显示 Workbox 的版本号。

现在，在项目根目录下，我们使用以下命令生成一个 Service Worker：

```
$ workbox wizard
```

这将在终端中启动一个配置向导。我们回答它提出的问题，以便生成一个配置文件（图 1-33）。我们选择 `public/`。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig33_HTML.jpg](img/483082_1_En_1_Fig33_HTML.jpg)

图 1-33 Workbox 向导步骤 1

如图 1-34 所示，我们选择所有选项。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig34_HTML.jpg](img/483082_1_En_1_Fig34_HTML.jpg)

图 1-34 Workbox 向导步骤 2

图 1-35 展示了我们如何选择默认值 (`dist/sw.js`) 并按回车。稍后，我们可以选择另一个默认值 (`workbox-config.js`) 并按回车。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig35_HTML.jpg](img/483082_1_En_1_Fig35_HTML.jpg)

图 1-35 Workbox 向导步骤 3

接下来，我们需要在 `public/index.html` 中执行一个额外的步骤，因为我们需要在我们的项目中注册 Service Worker：

```
if ('serviceWorker' in navigator) {
window.addEventListener('load', function() {
navigator.serviceWorker.register('/sw.js');
});
}
```

然后，在生成 Service Worker 之前，我们先从 Vue 项目生成所有文件。这是因为 `generateSW` 会扫描 `dist/` 文件夹中的所有文件。为此，我们在根文件夹中运行以下命令：

```
$ npm run build
```

然后运行：

```
$ workbox generate:sw workbox-config.js
```

现在，如果你打开 `/dist/sw.js`，你应该会看到类似如下的内容：

```
/**
* Welcome to your Workbox-powered service worker!
*
* You'll need to register this file in your web app and you should
* disable HTTP caching for this file too.
* See https://goo.gl/nhQhGp
*
* The rest of the code is auto-generated. Please don't update this file
* directly; instead, make changes to your Workbox build configuration
* and re-run your build process.
* See https://goo.gl/2aRDsh
*/
importScripts("https://storage.googleapis.com/workbox-cdn/releases/4.3.0/workbox-sw.js");
self.addEventListener('message', (event) => {
if (event.data && event.data.type === 'SKIP_WAITING') {
self.skipWaiting();
}
});
/**
* The workboxSW.precacheAndRoute() method efficiently caches and responds to
* requests for URLs in the manifest.
* See https://goo.gl/S9QRab
*/
self.__precacheManifest = [
{
"url": "favicon.ico",
"revision": "1ba2ae710d927f13d483fd5d1e548c9b"
},
{
"url": "icons/icon-128x128.png",
"revision": "ffaadd7090ccc9894c343dc6edcf7d63"
},
{
"url": "icons/icon-144x144.png",
"revision": "4eb27c4935821238c7bc0ca80a20b63d"
},
{
"url": "icons/icon-152x152.png",
"revision": "7b77bf7ba95c6157993e8f8d576cbe27"
},
{
"url": "icons/icon-192x192.png",
"revision": "32c1b8e4c143af7fd3ea577946dc133a"
},
{
"url": "icons/icon-384x384.png",
"revision": "13c5a5b2b57f768a89cfc71cce51e6bd"
},
{
"url": "icons/icon-512x512.png",
"revision": "577afa5f8be8a0be114f8f83e14bc73e"
},
{
"url": "icons/icon-72x72.png",
"revision": "6f7bf21f0a3ddb87395d77d0f77432aa"
},
{
"url": "icons/icon-96x96.png",
"revision": "60c33f9b23cc43fe1d884a4dfe7b6032"
},
{
"url": "index.html",
"revision": "ddfe356a2e66115d4924f9e5a1294ba2"
},
{
"url": "manifest.json",
"revision": "2c956a55ebdeb23295c6ad907fc29b4f"
}
].concat(self.__precacheManifest || []);
workbox.precaching.precacheAndRoute(self.__precacheManifest, {});
```

> 注意：`sw.js` 每次都是不同的，因为当我们运行 `$ npm run build` 时，Vue CLI 会根据我们的 Vue 项目生成新文件。然后我们每次都需要运行 `$ workbox generate:sw`。

现在，我们 Web 应用中成为 PWA 所需的三个条件中的最后一个我们也有了：一个 Service Worker。

因为 `$ npm run serve` 是一个开发服务器，我们需要在生产环境中测试我们的应用，所以我们需要在这里采取一些额外的步骤。官方 Vue.js 文档建议安装 [serve](https://github.com/zeit/serve) ([`https://github.com/zeit/serve`](https://github.com/zeit/serve)) 这个包。更多信息可以在 [`https://cli.vuejs.org/guide/deployment.html#general-guidelines`](https://cli.vuejs.org/guide/deployment.html%2523general-guidelines) 找到。

`serve` 是一种提供静态文件的简单方法。要准备就绪，我们需要运行：

```
$ npm install -g serve
```

然后运行：

```
$ serve -s dist
```

你现在应该会看到类似图 1-36 所示的内容。接下来，我们开始测试我们的第一个 PWA！

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig36_HTML.jpg](img/483082_1_En_1_Fig36_HTML.jpg)

图 1-36 在生产环境中运行我们的 PWA

我们在 Chrome DevTools 的 Application 选项卡中检查 Service Worker（图 1-37）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig37_HTML.jpg](img/483082_1_En_1_Fig37_HTML.jpg)

图 1-37 Google Chrome DevTools Application 选项卡

每次测试 PWA 时，清空存储是一个好习惯，因为我们会将数据保存到浏览器中。如果跳过这一步，可能会得到意想不到的结果。为此，我们只需进入 Clear storage 选项卡（图 1-38）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig38_HTML.jpg](img/483082_1_En_1_Fig38_HTML.jpg)

图 1-38 Google Chrome DevTools Application ➤ Clear storage 选项卡

现在，从 Application 选项卡中选择 Service Workers。你应该会看到类似图 1-39 所示的内容。



![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig39_HTML.jpg](img/483082_1_En_1_Fig39_HTML.jpg)

**图 1-39** Google Chrome DevTools 的 Service Workers 选项

我们可以通过勾选 **Offline** 复选框并刷新应用来测试离线功能（图 1-40）。

![../images/483082_1_En_1_Chapter/483082_1_En_1_Fig40_HTML.jpg](img/483082_1_En_1_Fig40_HTML.jpg)

**图 1-40** Google Chrome DevTools 的 Service Workers 离线选项

这表明我们的 PWA 已经准备好了。恭喜！

最后一件事。每次我们在 service worker 或应用中进行更改时，都需要运行

```
$ npm run build
$ workbox generate:sw workbox-config.js
$serve -s dist
```

你可以通过以下命令从[`代码仓库`](https://github.com/carlosrojaso/appress-book-pwa)访问相关代码

```
$git checkout v1.0.4
```

## 总结

PWA 是能够提供原生移动应用体验的 Web 应用程序。你可以将这些应用安装到设备上，离线访问它们，并且无需保持应用活跃即可与之交互。推送通知就是一个例子。渐进式应用本质上是一个普通的网站。也就是说，它们拥有 Web 应用或 SPA 的常规结构，包含一个入口文件（`index.html`）以及 HTML、CSS 和 JS 文件。此外，要被视为 PWA，它还必须包含清单文件、应用图标和 Service Workers。

