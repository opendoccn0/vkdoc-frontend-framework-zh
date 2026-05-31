# 2. 熟悉开发模板

如今，通过修改现有项目来启动一个开发项目是很常见的。以这种方式开始可以让你抢占先机，并加快开发过程。

在本章中，我们将创建一个示例应用程序`Echoes Player (Lite)`，它将在本书中用于演示`Angular`和`ngrx`工具的各种资产。`Echoes Player`从一个由`AngularClass`团队（[`https://angularclass.com/`](https://angularclass.com/)）制作的模板开始，并基于`Angular 2 Webpack starter`的官方模板（[`https://github.com/AngularClass/angular2-webpack-starter`](https://github.com/AngularClass/angular2-webpack-starter)）。

我们将详细讨论以下主题：

*   结构概览
*   `Webpack`工具的世界
*   开发与部署工作流

> **注意**
>
> `Webpack`是一个模块打包器，主要用于`web`开发。它从任何已由适当的加载器插件加载的文件创建依赖关系图，以便这些文件可以使用任何形式的模块加载导入到其他文件中。它也用于打包可用于部署的生产版本。

不过，在我们开始之前，理解模板的基本原理以及其中包含的库和工具，以及它们在开发过程中如何帮助我们，是非常重要的。



## 项目模板概述

项目的结构被组织成一组定义明确的目录和文件。此项目模板的依赖关系在 `package.json` 文件中指明。然而，除了跟踪依赖关系外，`package.json` 还包含 `scripts` 部分——即可以在终端中通过 `npm` 运行的任务。

此项目模板的 `package.json` 文件包含了许多我们可以交互的有序脚本；不过，我们只会用到其中的一部分。有些脚本通过开关调用其他脚本，有些则与生产或测试模式相关，而另一些则适用于多种开发模式。我们将在本书的后续部分与其中一些脚本进行交互。

观察目录结构（图 2-1），我们可以看到项目的第一层只有两个目录：`config` 和 `src`。现在让我们从宏观角度了解一下它们及其内容。

![A431785_1_En_2_Fig1_HTML.jpg](img/A431785_1_En_2_Fig1_HTML.jpg)

图 2-1. 本书项目模板的目录结构

### `config` 目录

`config` 目录将其工具中的主要构建和部署代码包含在内。用于 Webpack（正在使用的构建工具）的配置文件可以在这里找到。

有三个主要的 Webpack 配置文件。每一个都针对一个将由 Webpack 运行和编译的环境：

1.  开发配置 – `webpack.dev.js`
2.  生产配置 – `webpack.prod.js`
3.  测试配置 – `webpack.test.js`

还有一个 `webpack.common.js` 文件，因为所有这些环境都使用一些通用的配置设置。

**注意：** Github 上的 `gh-pages` 分支充当静态 Web 服务器。例如，可以通过 [`http://orizens.github.io/echoes-player`](http://orizens.github.io/echoes-player) 访问 Echoes Player `ng2` 项目。源文件托管在 [`http://github.com/orizens/echoes-player/tree/gh-pages`](http://github.com/orizens/echoes-player/tree/gh-pages) 。

还有其他配置文件，包括用于使用 Karma 运行单元测试的测试配置文件，以及用于 Protractor 的端到端配置文件。由于我们将尝试编写单元测试，让我们回顾一下 Karma 的配置文件。

### Karma

Karma 是一个 node.js 包，可以使用 `npm` 安装：

```
npm install karma --save-dev
```

#### 使用配置自定义 Karma

Karma 的插件、适配器和预处理器也是可以通过 `npm` 注册表安装的 node 模块。

Karma 通过 `karma.conf.js` 文件进行配置。我们可以在该文件中配置一些设置，以自定义测试环境。

Karma 加载包含在 `files` 数组条目中的文件。由于此项目模板使用 Webpack 和模块系统，这些文件通过单个脚本文件 `spec-bundle.js` 加载。这确保了项目的所有必需依赖项都已成功加载。

`preprocessors` 条目允许我们为 `files` 部分中定义的每个条目定义一个处理工具。在我们的案例中，加载的文件应使用 Webpack 及其相关的 Webpack 测试配置文件进行编译（`webpack` 条目是一个自定义条目键，仅由 `karma-webpack` 插件读取）。除此之外，可以在我们项目模板的每个条目上运行多个预处理器。`coverage` 和 `sourcemap` 预处理器对于为测试结果创建覆盖率摘要和为应用程序代码的 TypeScript 文件创建源映射字典文件非常有用。`coverage` 预处理器会创建一个新目录，其中结果被格式化为一个小型 HTML 网站（这是在 `coverageReporter` 条目中定义的）。

#### Karma 支持的框架

Karma 对于配置文件中的多个值保持框架无关性。它可以在任何已将其启动器作为插件加载的浏览器上运行测试。大多数浏览器都有启动器。除此之外，还可以同时在多个浏览器上运行测试。这是在 `browsers` 条目中定义的。

Karma 对于用于编写和断言测试的测试框架也保持框架无关性。每个框架都应通过专用的适配器接入 Karma。在我们的项目模板中，我们使用 Jasmine。这也是 Angular 团队使用的默认测试框架，并在 Angular 的文档网站 ([`​angular.​io/​docs/​ts/​latest/​guide/`](https://angular.io/docs/ts/latest/guide/)) 上有文档记录。

#### 配置 Karma 的输出结果

为了显示测试结果，Karma 使用 `reporters` 条目来确定它应该向谁或什么报告结果。报告器通常是一个将结果发送到输出设备的脚本。这个输出设备可以是终端、HTML 文件或持续集成 (CI) 服务器（例如 Travis-ci、Jenkins）。Karma 包含了默认的报告器 `dots` 和 `progress`。我们的项目模板配置为使用默认报告器 `mocha`，它会以绿色打印每个测试（或更确切地说，一个 spec）的描述，并带有成功或失败指示器（失败指示器将以红色打印）。此外，`coverage` 报告器与其预处理器一起使用，为整个应用程序输出覆盖率结果。

#### Karma 的测试进程模式

需要注意的两个重要条目是 `singleRun` 和 `autoWatch`。`singleRun` 条目告诉 Karma 只运行一次所有测试，然后退出进程并终止测试任务。当测试进程与诸如 `Travis-CI` 或 `Jenkins` 之类的 CI 集成时，这非常有用。如果此条目设置为 `false`，则测试进程会运行一次测试，然后挂起并等待其他命令；任务终止。这通常与 `autoWatch` 条目配合使用，该条目告诉 Karma 监视已加载文件中的更改。如果设置为 `true`，只要进程存活，Karma 就会再次运行测试。当 `singleRun` 设置为 `true` 时，此设置将被忽略。

`karma.conf.js` 文件中还定义了更多设置；不过，我们已经在本书中概述了我们需要的重要设置。Karma 的网站上有非常好的文档以及其他有用的信息。表 2-1 总结了与我们在本书中将使用的 `karma.conf.js` 项目模板相关的设置。

表 2-1. 本书项目模板中 Karma 配置文件摘要

| Karma 条目 | 插件 |
| --- | --- |
| 测试框架 | Jasmine |
| 预处理器 | Webpack, coverage, sourcemap |
| 浏览器 | Chrome |
| 单次运行 | `true` |
| 报告器 | mocha, coverage |

## Webpack

Webpack 是一个模块打包工具，但它能提供的远不止于此。Webpack 提供了一套非常全面的工具集，用于打包项目、运行开发和测试环境等等。

正如我之前所说，我们的项目模板中有四个 Webpack 配置文件。每个文件都为其用途包含了适当的配置设置，无论是开发、生产、测试还是 Github 部署。然而，这四个文件共享一些通用的设置；这些设置在 `webpack.common.js` 文件中进行配置。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您的注意事项和示例格式，为您翻译以下文本。


### Webpack 常用设置

让我们回顾一下 `webpack.common.js` 文件中的常用设置。首先你会注意到，有几个必需的 node 模块，我们稍后会将其用作后处理的插件。

其中一些常量用于以下目的：

1.  `title` – 定义将在 `index.html` 的 `title` 元素中渲染的标题
2.  `baseUrl` – 用于定义 `index.html` 中加载相关 URL 的“base” URL 元素
3.  `isDevServer` – 由 Webpack Dev Server 包使用，以便将 `webpack-dev-server.js` 文件包含在 `index.html` 中

```
/*
* Webpack 常量
*/
const HMR = helpers.hasProcessFlag('hot');
const METADATA = {
title: 'Echoes Player Lite - 开源 YouTube 媒体播放器',
baseUrl: '/',
isDevServer: helpers.isWebpackDevServer()
};
```

**注意**

Webpack Dev Server 是一个独立于 Webpack 的补充性 npm 包。它是一个基于 nodejs 和 `express.js` 的小型 Web 服务器，仅在开发期间用于提供 Webpack 打包后的文件。更多信息，请访问 [`https://webpack.github.io/docs/webpack-dev-server.html`](https://webpack.github.io/docs/webpack-dev-server.html) 。

一个 Webpack 配置文件最终会生成一个 `json` 对象。脚手架代码导出一个函数，该函数返回这个配置对象。在接下来的部分中，我将重点介绍一些配置选项，它们代表了 Webpack 实际使用的配置。

#### Entry（入口）

通过“Entry”，我们可以定义 Webpack 将从哪些文件开始打包；它最终会生成打包后的文件。这是一个简单的键值对对象，其中键代表输出文件的名称，值代表打包该文件及其依赖项的起始点。

在我们的脚手架代码中生成了以下三个文件：

1.  `polyfills` – 为旧浏览器添加缺失功能（如 es6 特性等）所需的库
2.  `vendor` – 第三方库文件，例如 Angular 的包、RxJS、ngrx 的文件等
3.  `main` – 我们自己编写的应用程序的实际代码

```
entry: {
'polyfills': './src/polyfills.browser.ts',
'vendor':    './src/vendor.browser.ts',
'main':      './src/main.browser.ts'
},
```

#### Resolve（解析）

“Resolve”是一组设置，用于配置在需要时如何解析文件。由于我们将使用 Typescript 编写代码，然后加载 `.ts` 扩展名的文件，因此这个设置会很有用。

```
resolve: {
/*
* 用于解析模块的扩展名数组。
*
* 请参阅：http://webpack.github.io/docs/configuration.html#resolve-extensions
*/
extensions: ['', '.ts', '.js', '.json'],
// 确保根目录是 src
root: helpers.root('src'),
// 移除其他默认值
modulesDirectories: ['node_modules'],
},
```

#### Module（模块）：pre-loaders（前置加载器）、loaders（加载器）和 post-loaders（后置加载器）

“module”设置是最有用的设置之一，也是 Webpack 中一个有趣的选项。正是这个设置使得 Webpack 成为一个与模块扩展名无关的模块加载器。

在 Webpack 的世界里，loader（加载器）是一种插件，它帮助 Webpack 将文件导入到应用程序中，并按预期方式解析它。加载器使用一个简单的 `json` 对象来定义。例如，为了能够将 HTML 文件作为字符串加载，我们可以使用 `raw-loader` 并像这样定义它：

```
{
test: /\.html$/,
loader: 'raw-loader',
exclude: [helpers.root('src/index.html')]
}
```

这个 `json` 对象被添加到 “loaders” 数组中，并为 Webpack 提供以下指令：

1.  `test` – 一个正则表达式，当 `import` 或 `require` 语句指向一个带有 `.html` 扩展名的文件时，应用此加载器
2.  `loader` – 使用一个或多个加载器来加载此 (html) 类型的文件；在这种情况下，只使用 `raw-loader`。
3.  `exclude`（可选） – 在尝试加载文件之前，忽略这些路径/文件。

现在你可以理解 Webpack 如何通过使用任何类型的加载器将任何类型的文件视为模块了。

**注意**

加载器是一个 npm 包，可以使用 npm 命令行进行安装。加载器的命名约定通常是在单词后添加 “loader” 作为后缀。不需要导入加载器——Webpack 会处理。

“pre-loaders” 数组是一组加载器，它们在主加载器应用之前处理已加载的文件。“post-loader” 数组是一组加载器，它们在前置加载器和加载器应用之后处理已加载的文件。

有几种方法可以将多个加载器应用于同一类型的文件。

1.  字符串数组 – 每个加载器单独定义，并按数组顺序应用；例如，`loaders: ['to-string-loader', 'css-loader']`
2.  用 “!” 分隔 – 每个加载器在一个字符串中用 “`!`” 分隔。Webpack 从右到左应用加载器；例如，`loaders: 'to-string-loader!css-loader'`

#### Plugins（插件）

“Plugins” 是一组处理器，它们在加载及其处理完成后对生成的 bundles 进行操作。这就像是对 Webpack 文件打包的输出结果进行后处理。

Webpack 的对象 `webpack` 包含几个内置插件。通常，一个插件是一个新创建的对象，例如：

```
new webpack.optimize.CommonsChunkPlugin({
name: ['polyfills', 'vendor'].reverse()
})
```

此数组中插件的顺序无关紧要（除非插件应用于相同的 bundle 或出于共同的目标）。

与加载器类似，插件通常是一个由 Webpack 编译器应用的函数。

#### Node

“Node” 设置为 node 环境中的各种对象提供 polyfills（填充物）或 mocks（模拟）。

### 自定义设置

还有更多用于自定义 Webpack 构建的设置。我们在本节中将要回顾的一些设置，在每个 Webpack 配置文件中都配置了不同的或附加的值。

这样，我们就可以应用适合预期目标的值。例如，在生产环境的打包中，我们可能希望压缩代码，并可能使用轻量级的 source map，这些 map 在需要时从外部源加载。我们可能希望使用特殊的开发设置，这些设置可以加快开发工作流程，并有助于提高工作效率。

**注意**

`webpack.common.js` 配置在运行时与任何其他 Webpack 配置文件合并。其他文件会将其设置添加到通用文件中，而不会覆盖它。

#### Output（输出）

“Output” 设置是 “Entry” 的对应部分。与入口设置相反，应该只有一个输出设置；它会影响所有入口。让我们回顾一下此设置中的一些选项。输出文件的扩展名是 JavaScript (`.js`) 扩展名文件。

*   `filename` – 我们可以使用方括号设置输出文件的名称。`[name].bundle.js` 是一种模板变量技术的示例，该技术应应用于每个入口（当配置了多个入口时）。
*   `path` – 这是编译结束后文件应放置的目标目录。
*   `sourceMapFilename` – 我们可以为生成的 sourcemap 文件设置模板名称：`[file].map`。

更多选项，请导航至 [`https://webpack.github.io/docs/configuration.html#output`](https://webpack.github.io/docs/configuration.html%23output) 。



#### `devtool`

此设置允许 Webpack 以多种方式为生成的文件创建 source map。Source map 是一种将转译后的代码解析回其原始来源的标准方式。此功能使我们能够在浏览器的开发者工具中查看按原始代码（即 TypeScript）编写的源代码。

Webpack 的 `devtool` 设置提供了一些有用的值。每个设置在构建性能、重新构建性能、生成代码质量以及生产环境支持方面都有各自的优缺点。这些配置如表 2-2 所示。

**表 2-2.** Webpack 的 Devtool 配置值摘要（改编自 [`https://webpack.github.io/docs/configuration.html#devtool`](https://webpack.github.io/docs/configuration.html#devtool)）

| `Devtool` 值 | 构建速度 | 重新构建速度 | 生产环境 |
| --- | --- | --- | --- |
| `eval` | 3 | 3 | 否 |
| `cheap-eval-source-map` | 1 | 2 | 否 |
| `cheap-source-map` | 1 | 0 | 是 |
| `cheap-module-eval-source-map` | 0 | 2 | 否 |
| `cheap-module-source-map` | 0 | - | 是 |
| `eval-source-map` | - | 1 | 否 |
| `source-map` | - | - | 是 |

至此，我们关于 Webpack 及其在我们的样板项目中职责的介绍就结束了。

## 第三方库

接下来，我将重点介绍允许我们添加第三方库的正确文件。我称它们为“正确”文件，因为使用这些文件添加第三方库是有原因的。

正如在 Webpack 部分所讨论的，有三个文件包——`main.browser.ts`、`vendor.browser.ts` 和 `polyfill.browser.ts`——每个都包含了我们用于应用程序的部分代码和库。出于性能考虑，最佳实践是尽可能减少 `index.html` 文件中的出站请求数量，这样我们的应用程序可以加载得更快。

由于 `main.browesr.ts` 包含我们添加到应用程序中的代码（即我们编写的代码），因此我们现在将重点放在另外两个主要的包文件上：`vendor.browser.ts` 和 `polyfills.browser.ts`。让我们了解一下每个文件的用途和内容。

### 供应商库（`vendor.browser.ts`）

`vendor.browser.ts` 位于 `src` 目录的根目录下，该文件会与 Webpack 的 `vendor` 入口一起编译。以下是一个展示导入 Angular 两个包的代码片段：

```
import '@angular/platform-browser';
import '@angular/platform-browser-dynamic';
import '@angular/core';
import '@angular/common';
import '@angular/forms';
import '@angular/http';
import '@angular/router';
```

在接下来的章节中，我们将添加像 `@ngrx/store` 这样的第三方库，这些库将被包含一次，并从输出文件 `vendor.js` 中提供服务。

在撰写本书时，建议在此文件中包含特定 RxJS 操作符和对象的导入，以减少应用程序中冗余代码的包含。

您会注意到，多亏了 Webpack 的 `DefinePlugin` 插件，这里引用了一个全局的 `ENV` 变量。`DefinePlugin` 允许我们定义全局环境变量，我们可以在应用程序内部像使用 Node.js 环境一样使用它们。这对于我们想要编写仅在应用程序处于生产模式时才运行的代码非常有用。

### Polyfills（`polyfills.browser.ts`）

Web 开发中的 Polyfill 一词是由 Remy Sharp（[`https://remysharp.com`](https://remysharp.com)）在 2010 年提出的。Polyfill 是一段代码片段（通常是一个文件），它提供了某个功能的实现，以弥补不支持该功能的浏览器中的缺失。以下是 `polyfills.browser.ts` 文件导入一些 ES6 核心实现的代码片段：

```
import 'core-js/es6/symbol';
import 'core-js/es6/object';
import 'core-js/es6/function';
import 'core-js/es6/parse-int';
import 'core-js/es6/parse-float';
import 'core-js/es6/number';
import 'core-js/es6/math';
```

在撰写本书时，大多数浏览器仅支持部分 ES6 特性。为了在所有浏览器中使用 ES6 特性，我们在该文件中添加了这些特性的实现。其他非 ES6 相关的功能也应包含在此文件中。例如，`zone.js` 被包含在此文件中，因为它目前不属于任何规范，并且已提交给 TC39（ECMAScript 技术委员会）进行提案。

## 应用目录

组件和逻辑的编写是本书最重要的收获之一。我们主要关注 `app` 目录的内容以添加新的组件、reducers 和服务。让我们来看看这个目录。

### 应用组件

在 `app` 目录的根目录下，定义了主应用程序模块及其配套文件。我将回顾一些与本书所涉及项目相关的最重要文件。

#### `app.module.ts`

此文件是主模块。最终，Angular 会在 `main.browser.ts` 中将其作为应用程序启动。我们将在此文件中导入其他模块，并根据需要定义它们。`HttpModule` 是一个很好的模块示例。

#### `app.component.ts`

这是主应用组件。其模板通常勾勒出应用程序的主要结构。它可以包含没有输入属性的高级组件（容器组件）。这些高级组件可以是特性模块。

在 Echoes Player 中，`app.component.ts` 模板包含一些高级组件和一个路由出口组件，当路由改变时，会渲染不同的组件。

### 核心目录

`core` 目录包含一些核心元素，这些元素被定义为应用程序的基础元素，每个模块都可能使用它们。`app/core` 目录包含以下子目录：

*   `components`
*   `directives`
*   `services`
*   `interfaces`
*   `pipes`
*   `store`（及其 reducers）
*   `effects`（使用 `ngrx/effects` 的副作用）

在本书中，当我们创建应用程序将使用的核心响应式元素时，我们将重点关注 `core/store` 和 `core/effects` 目录。让我们快速回顾一下这些目录。

`core` 目录的内容被封装在一个 `CoreModule` 中，该模块在 `index.ts` 中定义。这是一个共享模块，每个模块都可以导入并使用其导出的功能。



## 存储目录

此模块定义了应用可使用的核心存储模块。该存储方案采用 `ngrx/store` 作为响应式状态管理解决方案。

最终，此目录将包含归约器和操作目录。每个目录定义一个用于处理其状态更新或作为“令牌”派发状态更新的归约器。

### “*.reducer.ts” 文件

归约器是一个纯函数，它接收新状态和操作对象作为参数，并根据操作类型和载荷（可选的相关数据）返回新状态。

归约器是存储的一部分，代表存储中的特定数据结构。它是一个可能转换状态表示形式并生成新值保存到 `store` 对象中的函数。通常，归约器的结构类似于以下示例：

```
// my-reducer.reducer.ts
import { ActionReducer, Action } from '@ngrx/store';
import { MyReducerActions } from './my-reducer.actions';
export interface SomeInterface {
items: Item[],
filter: string
}
let initialState: SomeInterface = {
items: [],
filter: ''
}
export functoin MyReducer (state: SomeInterface = initialState, action: Action): ActionReducer {
switch (action.type) {
case MyReducerActions.ADD_ITEMS:
return Object.assign({}, state, { items: [...items, ...action.payload] });
case MyReducerActions.UPDATE_FILTER:
return Object.assign({}, state, { filter: action.payload });
default:
return state;
}
}
```

这是归约器函数的常见主体结构。它包含一个 `switch` 语句，该语句根据操作类型返回新的 `state` 对象（或相同的状态）。

需要注意的是，归约器必须返回一个新的 `state` 对象，而不能以任何形式直接修改状态。这是纯函数的特性之一，通过返回新的 `state` 对象，Angular 可以充分利用状态变更带来的性能优势。它可以通过识别哪些对象已更改来提高变更检测的性能，从而仅在必要时运行变更周期，避免浏览器重渲染无需更新的组件。

我们将在后续章节中深入探讨这部分内容。

### 副作用目录

此目录包含由我们即将使用的某些操作所产生的各类副作用。在此上下文中，副作用通常是指一系列操作的“链条”——一个操作触发后应始终跟随另一个操作。

副作用通过 `@Effect` 装饰器定义：

```
// some-effect.effect.ts
@Effect()
addItemsReady$ = this.actions$
.ofType(MyReducerActions.ADD_ITEMS)
.map(action => action.payload)
.switchMap(items => this.someServiceInfo.fetchMoreData(items)
.map(items => this.myReducerActions.queueItems(items))
.catch(() => Observable.of(this.myReducerActions.addItemsFailed(media)))
);
```

该 `@Effect` 装饰器对 `ADD_ITEMS` 操作做出响应。每当此操作被派发时，就会产生一个副作用——调用 `fetchMoreData` 方法，该方法会产生新的可观察对象。这就是我们使用 `switchMap` 来“监听”新数据流的原因。当该数据流被解析时，第二个 `action` 对象将由 `myReducerActions` 操作创建器调用，并由 `MyReducer` 归约器处理。如果出现错误，良好的实践是定义一个“捕获”处理程序，用于派发一个带有 `addItemsFailed` 的 `action` 对象。

注意

操作创建器是一个函数，它接收一个或多个可选数据参数，并返回一个同时包含类型和载荷的 `action` 对象。该方法封装了操作类型的附加过程，并提供了一个简单的纯函数来派发操作。这也使得使用操作创建器的代码更易于测试和推理。

使用副作用层在多种场景中非常有用。在这一层中，我们可以发起请求以更新后端服务。这对于更新或向状态添加额外数据（如数据的分页列表）也很有用。除此之外，它还促进了将服务设计为“纯”无状态对象的视角，使我们能够使用它从后端服务获取和更新数据，同时不将这些对象的状态保留在其中，而是保留在我们的存储中。

我们将在本书后面更深入地探讨副作用，以理解它们如何为我们的应用程序（或任何其他应用程序）的结构和逻辑流程做出贡献。

### 服务目录

此目录包含此应用的核心服务。通常，功能模块应使用这些服务来与外部数据 API（在此例中为 YouTube 的 API）进行交互。

这些服务的大部分代码已经编写完成；不过，我们将随着本书的进度对其进行更新，以便在 Angular 中体验和理解与服务的响应式编程。

### 其他目录（home）

在此级别的目录中，与 `app.*.ts` 文件相邻，我们将为那些能够访问应用服务和核心功能的组件创建容器组件（智能组件）。

`HomeModule` 包含 home 组件，这是此类容器组件的一个示例。它独立运行，并连接到应用的存储和服务。

我们将创建几个智能组件，每个组件最终将通过我们创建的路由被激活。每个智能组件可以定义自己的嵌套路由，其他组件可以附加到这些路由上。

为了创建模块化和可维护的组件，在智能组件目录内创建更小的嵌套组件（不一定附加到嵌套路由）是非常有用的。

## 运行项目

让我们继续运行本章的代码。从 `chapter-02` 目录下载本章项目文件后，打开一个终端（或命令行）。有一些预备步骤需要执行以准备好我们的项目。

1. 运行 `npm install`（或简写 `npm i`）。这将安装此项目的所有必要依赖项。这需要一些时间，但不会超过两三分钟（取决于您的网络连接）。
2. 运行 `npm start`。这将编译项目并启动一个本地服务器。

一旦您在终端中看到这些行（图 2-2），就意味着编译阶段已成功完成，您可以打开浏览器查看项目。

![A431785_1_En_2_Fig2_HTML.jpg](img/A431785_1_En_2_Fig2_HTML.jpg)

**图 2-2.** 表示编译阶段已完成的提示行

现在您可以打开浏览器并导航到 `http://localhost:3000`。您应该能看到一个空的应用框架（图 2-3），我们将在后续章节中向其添加组件。

![A431785_1_En_2_Fig3_HTML.jpg](img/A431785_1_En_2_Fig3_HTML.jpg)

**图 2-3.** 等待使用的空模板

## 其他可选模板

AngularClass 模板只是您可以用来启动 Angular 应用的数个模板之一。还有许多其他模板具有额外的功能和概念，例如：

* 服务端渲染
* Angular Material
* 仅限 ES6 的模板
* 其他 UI 库



