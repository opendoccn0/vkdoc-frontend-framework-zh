# 3. 将 Highcharts 与 Angular 集成

Sourabh Mishra^(a*)

^a IECE Digital, Bangalore, India

在本章中，你将学习 Angular 的基础知识以及如何配置和集成 Highcharts 与 Angular。Angular 与 Highcharts 是一个强大的组合。

## 什么是 Angular？

Angular 旨在构建单页应用程序。Angular 使你的 HTML 更强大、更快速。HTML 以其标签和静态网页开发而闻名，但使用 Angular，你可以应用局部变量、循环和 `if-else` 条件。Angular 提供了双向模型数据绑定。Angular 是 Google 的产品，受到数百万 Web 开发人员的高度评价。

Angular 提供了验证、路由和绑定功能，这使开发人员的生活更轻松，因此你可以更快地构建应用程序。你可以轻松显示来自数据模型的数据字段，跟踪更改并处理来自用户的更新。Angular 通过其设计提供了一种模块化方法。

每个 Web 应用程序都有一组构建模块，并且每个应用程序都与不同的模块连接。Angular 使内容易于开发，并且你可以通过组件创建可复用的代码。Angular 可以轻松连接到后端 Web 服务；使用此功能，Angular 应用程序可以轻松连接 `HTTP get` 和 `HTTP post` 数据来执行服务器端业务逻辑。

Angular 为速度而生，旨在改进你的 Web 应用程序。它提供更快的初始加载、改进的页面渲染时间和快速的变更检测。Angular 是一个现代化的框架，具有丰富的功能和最新的 JavaScript 标准。Angular 支持所有现代浏览器。Angular 是一个简单而丰富的 JavaScript 框架，它提供了内置指令和双向数据绑定。它易于学习和使用，这可以提高你日常工作中的生产力。

在后续章节中与 Highcharts 项目交互时，你将获得生产力的提升。

## Angular 的新特性

Angular 始于 2010 年的 `AngularJs`。后来，Google 决定使用强大的库重写这个框架，因此 Angular 2.0 于 2016 年创建。这是单页应用程序开发领域的一场革命。今天的关键改进包括对渐进式 Web 应用程序的支持，这有利于混合移动应用程序开发。

以下是 Angular 的新特性和关键特性：

-   `HttpClient` 是一个强大、智能且易于使用的库，用于为 API 调用发出 HTTP 请求。

-   从 Angular 9 开始，引入了 IVY 编译器。IVY 编译器是 Angular 团队为 Angular 应用程序发布的最新编译器。目前，Angular 使用 `View Engine` 编译器来编译 Angular 应用程序，这带来了许多优势，例如：
    -   更快的测试
    -   智能且小巧的打包
    -   改进的 CSS
    -   新的 AOT（预先编译）构建器，可缩短构建时间
    -   改进的国际化
    -   新的日期范围选择器
    -   改进的输出包大小和更快的开发速度

## 配置 Angular

要在你的系统中配置 Angular，你需要使用以下应用程序设置开发环境：

-   `Node.js`
-   代码编辑器
-   Angular CLI

### 设置 Node.js

`Node.js` 是一个免费、开源的服务端环境，提供跨平台特性，因此你可以使用 Windows、Linux 和 macOS。`Node.js` 使用 JavaScript，因此使用它来构建服务非常直接。`Node.js` 为开源库提供了广泛的生态系统。开发人员更喜欢 `Node.js`，因为他们可以在任何方向上快速扩展他们的开发。`Node.js` 对于开发实时、复杂的单页应用程序非常有用。

要在你的系统上安装 `Node.js`，请从 [https://nodejs.org/en/download/](https://nodejs.org/en/download/) 下载。打开此站点后，你将看到如图 3-1 所示的屏幕。

![Node.js 网站窗口截图。下载选项卡已打开，提供了两个版本的下载选项：LTS 和 Current。](images/488279_2_En_3_Chapter/488279_2_En_3_Fig1_HTML.jpg)

**图 3-1** Node.js 网站下载界面

图 3-1 展示了如何根据你的操作系统下载 `Node.js`。下载完成后，在你的系统上安装 `.exe` 文件（图 3-2 和 3-3）。

![Node.js 安装程序窗口截图。安装已完成，并选择了“完成”（Finish）按钮。](images/488279_2_En_3_Chapter/488279_2_En_3_Fig3_HTML.jpg)

**图 3-3** Node.js 安装完成

![Node.js 安装程序窗口截图。显示安装进度条几乎已满，状态显示正在复制文件。](images/488279_2_En_3_Chapter/488279_2_En_3_Fig2_HTML.jpg)

**图 3-2** 正在安装 Node.js

安装完成后，你可以在系统中看到 `Node.js` 命令提示符。点击“开始” ➤ “程序” ➤ “`Node.js` 命令提示符”。

以管理员身份打开 `Node.js` 命令提示符，并输入命令 `npm -v`（图 3-4）。

![Node.js 命令提示符窗口截图。输入的命令是 `npm -v`。在命令下方，显示了当前 npm 的版本。](images/488279_2_En_3_Chapter/488279_2_En_3_Fig4_HTML.jpg)

**图 3-4** Node.js 命令提示符界面

运行 `npm -v` 后，你将看到 npm 的当前版本。

### 代码编辑器

代码编辑器旨在通过语法高亮、缩进、自动完成和括号匹配功能来简化和加速源代码的编写。代码编辑器负责调试、构建和编译你的代码。这些编辑器还为不同的编程语言提供代码扩展。

在本书中，我们将主要使用 `Visual Studio Code`。`Visual Studio Code` 由微软开发。`Visual Studio Code` 提供跨平台特性，因此它可以轻松地在 Windows、macOS 和 Linux 操作系统上运行。你可以利用 IntelliSense 来超越语法高亮和自动完成，它根据函数定义、变量类型和导入的模块提供智能补全。`Visual Studio Code` 提供了丰富的编辑器内调试功能。你可以插入断点、非常容易地附加进程以进行调试并理解系统。你可以非常快速地将代码部署到云端。`Visual Studio Code` 还支持 Git 和其他 SCM 提供商。

它是一个免费的代码编辑器。你可以从 [https://code.visualstudio.com/download](https://code.visualstudio.com/download) 下载。

以下是你可以根据偏好下载的其他代码编辑器列表：

-   **Microsoft Visual Studio IDE**：由微软开发，用于开发 Web 应用程序、基于控制台的应用程序、移动应用程序、GUI、服务等。它支持多种编程语言，如 C#、Java、C++、VB、Python、JavaScript 和 TypeScript。
-   `Angular IDE`：专为开发基于 Angular 的应用而设计。它支持 JavaScript 和 TypeScript。
-   `WebStorm`：是开发基于 JavaScript 产品的强大工具。`WebStorm` 完全支持 HTML、CSS、JavaScript、TypeScript 和 Angular。
-   `Bluefish`：是一款面向程序员和 Web 开发者的代码编辑器。`Bluefish` 是一款非常轻量级的代码编辑器，支持所有现代编程语言。它运行快速，并支持多项目工作。`Bluefish` 提供代码自动恢复、内嵌拼写检查器、Unicode 字符映射表以及站点上传功能。

### 设置 Angular CLI

Angular 命令行界面（CLI）是为自动化 Angular 项目操作而开发的。它为开发者节省了时间和精力。使用 Angular CLI，你可以配置和设置你的开发环境。Angular CLI 有助于构建服务、组件、路由和项目，并帮助它们更快地编译和运行。

第一步是设置并安装 Angular CLI。要在 `Visual Studio Code` 中运行以下命令，请单击 “终端” 菜单 ➤ “新建终端”。然后输入以下命令（如图 3-5 所示）：

![Visual Studio Code 窗口的截图。在 “终端” 选项下，输入命令以安装 Angular CLI。内容为 `npm install -g @angular/cli`。所有字母均为小写。](img/488279_2_En_3_Fig5_HTML.jpg)

## 安装 Angular CLI

**图 3-5** 通过 VS Code 的终端窗口安装 Angular CLI

```
npm install -g @angular/cli
```

这里的 `-g` 代表全局安装。使用此选项，以便将来可以在 Angular 项目中快速调用 CLI。

![](img/488279_2_En_3_Fig6_HTML.jpg)

Visual Studio Code 窗口的截图。在 “终端” 选项下，输入命令安装 Angular CLI 后，安装完成。

**图 3-6** Angular CLI 安装完成

一旦 Angular CLI 的 `npm` 安装完成（图 3-6），就可以创建新的 Angular 应用了。要创建/生成一个新的 Angular 应用，请输入以下命令：

```
ng new application-name
```

在本演示中，你将创建一个名为 `myFirstAngularHighChart` 的应用。输入以下命令（图 3-7）：

![](img/488279_2_En_3_Fig7_HTML.jpg)

Visual Studio Code 窗口的截图。在 “终端” 选项下，输入命令以创建新的 Angular 应用。内容为 `ng new myFirstAngularHighChart`。

**图 3-7** 创建/生成一个新的 Angular 应用

```
ng new myFirstAngularHighChart
```

按下回车键后，CLI 会询问你一些问题。第一个问题是是否要添加 Angular 路由。按 `Y` 键，然后按回车键。

在接下来选择使用哪种样式表格式时，你可以根据需求设置为 `CSS` 或 `SCSS`。在本应用中，你将使用 `CSS`。按回车键（图 3-8）。

![](img/488279_2_En_3_Fig8_HTML.jpg)

Visual Studio Code 窗口的截图。创建新的 Angular 应用后，询问是否添加 Angular 路由，回答为 `Y`。然后选择 `CSS` 样式表格式。下方是一个文件列表。

**图 3-8** 创建新的 Angular 应用

现在将启动一个进程。安装你的 Angular 应用需要几分钟时间（图 3-9）。

![](img/488279_2_En_3_Fig9_HTML.jpg)

Visual Studio Code 窗口的截图。在 “终端” 选项下，Angular 应用已成功生成。其中包含一系列提示，并显示未发现任何漏洞。

**图 3-9** Angular 应用生成完成界面

如果你看到如图 3-9 所示的界面，则表示 Angular 创建过程已完成。前往 “文件” ➤ “打开文件夹”，选择文件夹，然后点击 “打开”。在左侧，你可以看到 CLI 生成的应用文件夹结构。现在，我们来了解 Angular 应用结构（表 3-1）。

## Angular 应用结构

**表 3-1** Angular 应用的应用结构

| 文件夹/配置文件 | 用途 |
| --- | --- |
| `e2e` | 端到端测试文件。`e2e` 文件夹包含用于测试的源文件。 |
| `node_modules` | 此文件夹包含整个应用的 `npm` 包。项目依赖项也位于此处。 |
| `src` | 在此文件夹中，你将获得应用级别的源代码，如模块、HTML、组件、应用级别的环境配置文件、图标文件以及主页索引文件。 |
| `.editorconfig` | 代码编辑器配置 |
| `.gitignore` | 此配置文件用于有意地取消追踪 Git 应忽略的文件。 |
| `angular.json` | 在此处，你可以为构建、服务、测试、索引页面、样式、`tsconfig` 等设置默认配置。 |
| `package.json` | 在此处，你将获得所有所需的项目依赖项及其版本信息。每当你为项目添加新的依赖项时，此处都会出现对应的条目。 |
| `tsconfig.json` | 整个应用的 `TypeScript` 配置文件 |
| `tslint.json` | `tslint` 的默认配置文件 |

现在，我将介绍一些在使用 Angular 与 Highcharts 工作时所需的基本内容。

### TypeScript

`TypeScript` 是一种由微软的 Anders Hejlsberg 开发的开源编程语言。在内部编译后，`TypeScript` 会转换为 `JavaScript`。`TypeScript` 是一种纯粹的强类型面向对象语言；在这里，你可以像在 `C#` 和 `Java` 中一样创建类和接口。Angular 与 `TypeScript` 的结合堪称完美。

## 配置 Highcharts

现在，是时候配置 Highcharts 与 Angular 应用了。为此，请打开项目，进入 Visual Studio Code 终端窗口，并输入以下命令：

```
npm install highcharts
```

此命令会将 Highcharts 依赖项添加到你的项目中。

### Highcharts Angular 包装器

Highcharts angular 包装器是开源的。它能在 Angular 应用中为 Highcharts 提供生动且动态的功能可视化。该包装器为所有现代浏览器（如 IE、Chrome、Safari 和 Mozilla）提供浏览器兼容性。还提供了 Highcharts 包装器 API，并支持 `TypeScript`。

要安装此包装器，请在终端窗口中运行以下命令：

```
npm install highcharts-angular
```

现在打开 `package.json` 文件。你可以在包列表中看到 Highcharts 的新条目。这表明你的 Highcharts 依赖项已正确安装，现在可以在应用中使用它们了。

在 Angular 应用中，如果你进入 `src` ➤ `app` 文件夹，会看到以下文件：

*   `app-routing.module.ts`：此文件负责路由。
*   `app.module.ts`：在此处定义了根模块；在此文件中，为一个模块添加所有相关的组件和依赖项（清单 3-1）。
*   `app.component.ts`：这是一个组件。在此处编写业务逻辑，并为 HTML 模板和绑定模型设置选择器（清单 3-2）。
*   `app.component.xhtml`：这是组件的 HTML 页面。在此处可以调用逻辑方法并绑定模型（清单 3-3）。
*   `app.component.css`：在此处为根代码添加基础的 `CSS` 样式表。
*   `app.component.spec.ts`：在此处为根组件设置单元测试。

首先，在 `app.module.ts` 中添加一些代码，如清单 3-1 所示。

```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { HighchartsChartModule } from 'highcharts-angular';
@NgModule({
declarations: [
AppComponent,
],
imports: [
BrowserModule,
AppRoutingModule,
HighchartsChartModule
],
providers: [],
bootstrap: [AppComponent]
})
export class AppModule { }
```

*清单 3-1*：`app.module.ts`

让我们逐行理解上述代码：

-   `import`：Angular 模块/组件是使用 `export` 关键字以 `TypeScript` 语言编写的，因此为了引用这些组件/模块，必须使用 `import` 语句。导入的语法如下：
-   `BrowserModule`：该模块导出 Angular 应用所需的所有基础架构。
-   `@angular/platform-browser`：使 Angular 应用能够在所有支持的浏览器上运行。
-   `NgModule`：`NgModule` 是一个包含 `@NgModule` 装饰器的类，负责添加依赖组件。
-   `@angular/core`：负责实现 Angular 的核心功能、工具和低级服务。
-   `AppRoutingModule`：属于 `app-routing.module.ts`，负责 Angular 应用的路由和导航。
-   `AppComponent`：`AppComponent` 是在 `app.component.ts` 中声明的类，您可以创建具有不同名称的类。
-   `HighchartsChartComponent`：用于 Highcharts，这是一个类，在此处您将此依赖项添加到 Angular 应用中。

-   `@NgModule`：`ngmodule`配置模块并注入相关依赖项。`ngmodule`是一个装饰器，用于声明`appcomponent`和`highchartcomponent`并导入模块，引导主组件。这里的`bootstrap`是启动应用的术语，因此每当应用运行时，`bootstrap`将初始化一个组件，该组件会将其相关的 HTML 渲染到浏览器中。

-   `export`：在 Angular 中，每当定义一个类并希望在不同的模块中使用它时，必须将其定义为`export`；这与 Java 和 C# 中的`public`关键字相同。

```
import {module/component} from 'path of the file system.'
```

现在将清单 3-2 中的代码复制到`app.component.ts`中。

```
import { Component } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
selector: 'app-root',
templateUrl: './app.component.xhtml',
styleUrls: ['./app.component.css']
})
export class AppComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: "column"
},
title: {
text: "按部门划分的月度销售图表"
},
subtitle: {
text: "2022 年"
},
xAxis: {
categories: ["一月", "二月", "三月", "四月", "五月", "六月",
"七月", "八月", "九月", "十月", "十一月", "十二月"]
},
yAxis: {
title: {
text: "销售额（百万美元）"
}
},
series: [{
type: "column",
name: '市场部',
data: [49.9, 51.5, 32.0, 82.0, 75.0, 66.0, 32.0, 25.0,
35.4, 65.1, 58.6, 34.4]
},
{
type: "column",
name: '计算机科学系',
data: [40.5, 34.5, 84.4, 39.2, 23.2, 45.0, 55.6, 18.5,
26.4, 14.1, 23.6, 84.4]
}]
};
}
```

*清单 3-2*：`app.components.ts`

在清单 3-2 中，`@Component`装饰器有助于创建 UI 的基本构建块。通过此装饰器，您的类成为组件。Angular 的组件是指令的一个子集。在下一行中，您使用了三个元数据属性。

-   `selector`：`selector`用于创建可在 HTML 中调用的标签。在此代码中，您使用了`app-root`，因此在 HTML 中您将这样调用它：`<app-root></app-root>`

-   `templateUrl`：Template URL 是 HTML 模板文件的相对 UI 路径。

-   `styleUrls`：在此处可以定义组件的 CSS 路径。这是一个数组类型，如果该组件有多个 CSS 文件，您可以在此处定义它们。

下一行创建了一个名为`AppComponent`的类。然后您调用了 Highcharts JavaScript 代码。下一步，将现有代码移动到`app.component.xhtml`文件中，并将清单 3-3 中的代码复制到`app.component.xhtml`文件中。

```
```

*清单 3-3*：`app.component.xhtml`

让我们探索清单 3-3 的代码。正如您在`app.component.xhtml`代码中所见，您在`<div>`中调用了`highcharts-chart`指令。

然后有两个模型：`[Highcharts]`和`[options]`。因此，在`app.component.ts`中，您将`Highcharts`和`chartOptions`定义为`AppComponent`类中的变量并定义了它们的值。在此 HTML 中，您只是绑定这些模型。所以`<highcharts-chart></highcharts-chart>`是一个调用指令，您有两个模型需要绑定：`[Highcharts]`和`[options]`。

清单 3-4 是您项目的主`index.xhtml`。其中有一个名为`<app-root></app-root>`的指令标签。在`app.component.ts`的 selector 元数据属性中，您将其定义为`selector: 'app-root'`。

```
MyHighChartsApp
```

*清单 3-4*：`index.xhtml`

每当此 Angular 应用编译并在浏览器中运行时，它会在组件装饰器中检查`<app-root>`，并从那里获取`component.xhtml`的模板 URL，然后您的组件页面将被渲染。

要运行此 Angular 应用，请从 VS Code 打开一个新终端，输入`ng serve`，然后按 Enter。默认情况下，它会给出 URL `localhost:4200`。现在打开浏览器并访问此 URL，您的应用将运行（图 3-10）。

![](img/488279_2_En_3_Fig10_HTML.jpg)

*图 3-10*：通过 `ng serve` 在浏览器中运行 Angular 应用

如果您想更改图表类型，请转到`app.component.ts`并更改其类型（清单 3-5）。

```
import { Component } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
selector: 'app-root',
templateUrl: './app.component.xhtml',
styleUrls: ['./app.component.css']
})
export class AppComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: "area"
},
title: {
text: "按部门划分的月度销售图表"
},
subtitle: {
text: "2021 年"
},
xAxis: {
categories: ["一月", "二月", "三月", "四月", "五月", "六月",
"七月", "八月", "九月", "十月", "十一月", "十二月"]
},
yAxis: {
title: {
text: "销售额（百万美元）"
}
},
series: [{
type: "area",
name: '市场部',
data: [49.9, 51.5, 32.0, 82.0, 75.0, 66.0, 32.0, 25.0, 35.4, 65.1, 58.6, 34.4]
},
{
type: "area",
name: '计算机科学系',
data: [40.5, 34.5, 84.4, 39.2, 23.2, 45.0, 55.6, 18.5, 26.4, 14.1, 23.6, 84.4]
}]
};
}
```

*清单 3-5*：`app.component.ts`

现在运行`ng serve`命令，您将得到如图 3-11 所示的输出。

![](img/488279_2_En_3_Fig11_HTML.jpg)

*图 3-11*：显示面积图的 Angular 应用

## 摘要

Angular 是 JavaScript 的超集。通过 Angular 创建、构建、编译和运行应用程序非常容易。Angular 提供了更快的执行速度、更快的构建能力和敏捷的开发体验。将 Angular 与 Highcharts 结合使用是一个绝佳的组合。借助 Highcharts 的 Angular 依赖项，你可以非常快速地开发出令人惊叹的精美图表。对于大型专业项目，Angular 非常受欢迎。在本章中，你了解了使用 Highcharts 创建 Angular 应用所需的基本构建模块。在下一章中，你将看到不同的图表类型，以及如何将 Highcharts 与 Angular 和 jQuery 结合使用。