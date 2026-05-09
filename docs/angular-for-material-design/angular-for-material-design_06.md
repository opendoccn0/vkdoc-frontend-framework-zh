# 2. 入门指南

本章是使用 TypeScript 和 Material Design 开发 Angular 应用程序的“入门指南”。学完本章后，你应该能够搭建一个示例项目——一个使用 TypeScript 和 Material Design 构建的基本“Hello World”版 Angular 应用程序。本章介绍的概念将在后续章节中详细阐述。

本章首先描述了启动示例应用程序所需的先决条件。我们运行它以查看第一个页面。本章还介绍了用于开发环境运行应用程序，以及打包、构建和生成静态代码分析结果的基本脚本。

本章介绍了一个贯穿全书的示例应用程序和故事主线。目标是确保应用程序需求的一致性，这有助于你更好地理解 Angular、TypeScript 和 Material Design 的概念。

## 先决条件

在开始使用 TypeScript 和 Material Design 开发 Angular 应用程序之前，需要在你的开发机器上设置好以下先决条件，以便遵循本书的示例和说明进行操作。

### Node.js

Node 是一个 JavaScript 运行时。最好使用 Node 的最新版本。在撰写本文时，Angular 推荐使用 Node 8.x 或 10.x 版本。

要验证你的机器上是否安装了 Node，请在终端（Mac）或命令提示符（Windows）中运行以下命令。

```
node -v
```

如果 Node 已正确安装在你的机器上，该命令将返回一个版本号。如果未安装，此命令将显示错误。请从 `https://nodejs.org` 下载并安装 Node。

### 包管理器

在使用 Angular 应用程序时，你需要一个包管理器。JavaScript 应用程序或库都有依赖项。这些依赖项又会有更多的依赖项。包管理器可以简化这些依赖项的安装和管理。

`npm` 和 Yarn 是两个流行的 JavaScript 包管理器；两者都是开源的。本书为这两种选项都提供了说明。

#### npm

`npm` 随 Node.js 一起安装。它是最流行的 JavaScript 包管理器。数百万开发者使用它，并每天从其仓库下载包。

#### Yarn

虽然 `npm` 可靠且拥有庞大的开发者用户群，但它仍有改进空间。Yarn 相对较快。它在运行包的依赖项时提高了安全性。这是一个由 Facebook、Google、Exponent 和 Tilde 驱动的开源项目。

要安装 Yarn，请运行以下命令。

```
npm install --global yarn
```

### 注意

此命令将 Yarn 全局安装在机器上。你需要在 Windows 机器上拥有管理员权限（以管理员身份运行命令提示符），或者在 Mac 上需要超级用户访问权限（`sudo npm install --global yarn`）。

如果你对这两个包管理器都不熟悉，请选择一个，并在执行本书中的示例时一致地使用它。

### Angular CLI

Angular CLI 是一个强大的工具，可以提高开发人员的生产力。它有助于从头开始创建新的 Angular 项目，并在整个开发生命周期中维护该项目。

在整本书中，我们主要使用 Angular CLI 来执行各种开发任务（在示例项目上）；然而，在必要时，我也会提供不使用 Angular CLI 的替代方案。

Angular CLI 极大地提高了生产力，但它绝不是必需的强制工具。

#### 安装 Angular CLI

最好将 Angular CLI 全局安装在机器上。

对于 `npm`，请运行以下命令。

```
npm install --global @angular/cli
```

对于 Yarn，请运行以下命令。

```
yarn global add @angular/cli
```

### 注意

Angular CLI 已全局安装在机器上。在 Mac 上使用 `sudo`，在 Windows 上使用管理员权限。

### Visual Studio Code

你需要一个编辑器或 IDE 来处理 Angular 和 TypeScript 代码。选择特定的编辑器是个人喜好。我见过许多非常擅长使用 `vi` 编辑器的开发者。他们为了速度而倾向于完全使用键盘操作，不切换到鼠标。还有其他选择，比如 Sublime、Atom，甚至像 Windows 的记事本这样的简单文本编辑器。

我的推荐是 Visual Studio Code。首先，它是免费、轻量且开源的。其功能集由微软驱动。我总能看到每月都有更新添加新功能和增强功能。

Visual Studio Code 非常适合处理 TypeScript。它会在你输入代码时快速显示警告和错误。可以轻松查看函数定义。它还拥有良好的生态系统和来自世界各地开发者创建的扩展。要安装 Visual Studio Code，请从 `https://code.visualstudio.com` 下载。

话虽如此，你还是可以选择自己感觉舒适的编辑器。

## 开始使用示例应用程序

要开始使用 TypeScript 和 Material Design 构建 Angular 应用程序，请考虑以下两个选项。

-   使用 Angular CLI，它会创建一个包含 TypeScript 和 Material Design 的新 Angular 应用程序。Angular CLI 是一个生产力工具，有助于创建和维护示例应用程序。在整本书中，我们将使用 Angular CLI 为示例应用程序添加许多功能。
-   手动将 Material Design 添加到现有的 Angular 和 TypeScript 应用程序中。



### 选项 1：使用 Angular CLI 快速入门

要使用 Angular CLI 启动一个 Angular 项目，请运行以下命令。

```
ng new superheroes --routing
```

`superheroes` 是示例项目的名称。该项目用于创建和列出超级英雄及其数据。

路由选项（`--routing`）会包含一个路由模块和默认配置值。在构建单页应用时，路由非常重要。我们将在后续章节中对此进行更深入的探讨。

安装完成后，使用以下命令安装 Angular Material CLI 脚手架。它有助于安装 Material Design 所需的依赖项。

```
ng add @angular/material
```

图 2-1 显示了该命令的详细信息，它会提示以下内容。

![../images/475625_1_En_2_Chapter/475625_1_En_2_Fig1_HTML.jpg](img/475625_1_En_2_Fig1_HTML.jpg)

**图 2-1** 添加 Angular Material 脚手架

*   Material Design 主题选择。
*   可选地安装 Hammer JS 以支持手势。这在触摸屏设备（如 iPhone 或 Android 手机、平板电脑以及支持多点触控的笔记本或台式机屏幕）上非常有用。对于当前项目，选择“是”。
*   可选地安装浏览器动画。请为示例项目选择“是”。
*   选择样式表选项。为简单起见，选择 CSS。

应用程序已生成、安装并准备就绪。使用以下命令查看应用程序编译、启动并运行的情况。我们可以通过一个在后台运行的启动脚本，进一步开发和调试应用程序。图 2-2 显示了启动脚本的配置。图 2-3 展示了启动并运行中应用程序的初貌。

![../images/475625_1_En_2_Chapter/475625_1_En_2_Fig3_HTML.jpg](img/475625_1_En_2_Fig3_HTML.jpg)

**图 2-3** 生成的应用程序初览

![../images/475625_1_En_2_Chapter/475625_1_En_2_Fig2_HTML.jpg](img/475625_1_En_2_Fig2_HTML.jpg)

**图 2-2** 运行启动脚本以查看应用程序运行情况

如果使用 Yarn，请运行以下命令：

```
yarn start
```

如果使用 npm，请运行以下命令：

```
npm start
```

请注意，在示例中，Material Design 已安装但尚未使用。这是一个使用 Angular 和 TypeScript 的起始项目。接下来的几个部分将在代码中添加 Material Design 引用。

### 注意

请跳到“添加 Material Design 代码引用”部分，继续使用通过 CLI 新创建的 Angular 应用程序。选项 2 描述了为现有 Angular 应用程序添加 Material Design 所需的更改。

### 选项 2：为不使用 Angular CLI 的现有应用程序添加 Material Design

如果你有一个不使用 Angular CLI 的现有 Angular 项目，请参考以下说明。

#### 安装 Angular Material 包

对于 npm，使用以下命令安装 Material Design 及相关包。

```
npm install --save @angular/material @angular/cdk @angular/animations
```

对于 Yarn，使用以下命令安装 Material Design 及相关包。

```
yarn add @angular/material @angular/cdk @angular/animations
```

#### 引用样式表/主题

要使用 Angular Material 提供的现有主题，请在 `styles.css`（或等效的全局样式表文件）中添加以下代码行。请注意，我们使用的是靛蓝粉红色主题。

```
@import "~@angular/material/prebuilt-themes/indigo-pink.css";
```

#### 引用字体和 Material Design 图标

更新 `index.html`（或加载 Angular 内容的 HTML 文件）。添加以下引用，它们分别为应用程序引入 Material Design 的排版、字体和图标。

请遵循接下来的几个部分为 Material Design 添加代码引用，然后像往常一样运行项目（考虑到这是一个现有项目）。通常，使用 `npm start` 来启动一个 Angular 项目（或任何 JavaScript 项目）以进行开发和调试。

### 模块引用

工具栏和卡片被打包在自己的 Angular 模块中。请参考清单 2-1，将这些模块导入到 TypeScript 文件和 `NgModule` 中。打开 `src/app.module.ts` 并进行清单 2-1 中所提及的更改。

Angular 模块与 JavaScript 模块不同。它封装了 Angular 组件、服务等。模块内的组件是内部作用域的。只有当从包含它的模块中导出时，它才能在其他模块中使用。

我将在后续章节中解释 Angular 模块。

```
--- app.module.ts ----
// 1. 添加以下行
// 导入工具栏和卡片模块
import { MatToolbarModule, MatCardModule } from '@angular/material';
/* 考虑到这是一个快速入门示例，导入 noop 动画模块，禁用动画。 */
import {NoopAnimationsModule} from '@angular/platform-browser/animations';
// 2. 使用这两个额外的模块更新 imports
@NgModule({
// 为了简洁起见，删除了其他属性
imports: [
MatToolbarModule,
MatCardModule,
NoopAnimationsModule
],
})
export class AppModule { }
```

**清单 2-1** 模块引用

### 修改模板

更新应用程序组件模板以显示 Material Design 的工具栏和卡片。删除 `src/app/app.component.html` 中的代码，并将其替换为清单 2-2 中的代码。

Angular 组件有一个模板，它是负责展示逻辑的 HTML 代码。它充当组件的视图。

```
<mat-toolbar color="primary">超级英雄</mat-toolbar>
<mat-card>你好，Material Design 世界</mat-card>
```

**清单 2-2** 使用工具栏和卡片的模板

当你保存这两个文件时，应用会重新编译并刷新浏览器以显示结果（参见图 2-4）。

![../images/475625_1_En_2_Chapter/475625_1_En_2_Fig4_HTML.jpg](img/475625_1_En_2_Fig4_HTML.jpg)

**图 2-4** Material Design

## 示例应用

当你踏上学习如何使用 TypeScript 和 Material Design 创建 Angular 应用之旅时，通过一个例子来具象化这些概念会更容易。这是一个贯穿全书学习过程的示例应用。有一个连贯的故事线会很有帮助。

### 剧情主线

我们将构建一个超级英雄应用程序。你可能已经注意到 Angular CLI 生成的示例应用程序的名称就是这个。

该应用允许添加、修改和删除超级英雄的数据。超级英雄可以搜索和列出其他超级英雄，查看详细信息，甚至可能与其他超级英雄对战。战斗可能发生在电影中，但不会出现在我们的应用里！

### 功能特性

在后续章节中，我们将继续构建超级英雄应用。以下是该应用的高级需求：

*   超级英雄喜欢功能上的精致感。应用需要多个屏幕。它需要构建为一个 SPA（单页应用），以便在页面之间切换时不会重新加载页面。
*   超级英雄喜欢一致性。应用需要一致的外观和感觉。页面上的控件——标签、按钮、下拉菜单、项目列表——需要在应用中具有相同的外观和行为。
*   超级英雄喜欢让生活更简单。应用需要直观；例如，用户应该能够在页面上一致的位置找到主要操作。用户需要轻松地找到各种功能。

以下是使用 TypeScript 和 Material Design 构建 Angular 应用时需要开发的一系列屏幕和底层功能：

*   一个包含图片和交互式动画的直观的超级英雄列表
*   筛选功能
*   每位超级英雄的详细信息界面
*   用于创建新超级英雄的表单
*   编辑超级英雄的功能


### 注意

至此，您已掌握进入下一章所需的所有内容。我们已搭建好基本的开发环境，示例应用也已成功运行。后续章节将介绍 CLI 生成的文件夹与文件，这些内容在当前阶段属于扩展信息（了解即可）。

## CLI 生成的文件与目录

让我们回顾一下 Angular CLI 生成的文件和目录。本节将对这些文件进行概要性介绍。学完本节后，您将理解每个文件的作用。各小节不会详述所有可用选项和配置。

### 根目录的配置文件

应用根目录下生成了多个配置文件。请查看以下文件列表，它们是主要配置文件。根据 IDE、源代码管理工具等不同，可能还会存在其他配置文件。

#### Package.json

`Package.json` 是新应用包的主要配置文件。它维护了应用名称、版本号及其他元数据。npm（Node 包管理器）或 Yarn 在此维护应用依赖和开发依赖。它是生成的依赖树和已安装依赖树的根文件。

该文件还包含脚本配置，即开发、单元测试和构建应用时执行的常规任务。CLI 生成的应用中的脚本依赖于 Angular 工作区配置。

#### angular.json

`angular.json` 是工作区配置文件。Angular CLI 在生成第一个 Angular 项目时创建此文件。工作区中可以添加更多项目，包括库、端到端测试项目等。Angular 命令和配置均包含在此文件中。部分配置包括：

* Serve：用于开发模式运行应用的配置
* Build：用于编译和打包 Angular 应用的配置
* 生产环境优化选项
* 单元测试和端到端测试配置

#### tsconfig.json

`tsconfig.json` 是 TypeScript 配置文件。它包含 TypeScript 编译器选项、模块系统相关配置、类型定义目录位置等信息。

它是根配置。工作区中的每个项目都有特定的 TypeScript 配置，这些配置继承自根目录下的此文件。请记住，当使用 Angular CLI 生成应用时，我们处于工作区上下文中；即首先创建一个默认项目，后续可向工作区添加更多项目。

#### tslint.json

`tslint.json` 是 TypeScript 代码的 lint 配置文件。本书广泛使用 TypeScript。lint 过程可确保代码质量、编码规范遵守和静态代码分析。TSLint 根据配置规则检查 TypeScript 和 Angular 应用代码，并对任何不一致之处发出警告。

这是根配置。工作区中的每个项目都有特定的 lint 配置，这些配置继承自根目录下的此文件。请记住，当使用 Angular CLI 生成应用时，我们处于工作区上下文中；即首先创建一个默认项目，后续可向工作区添加更多项目。

### 默认应用目录根目录：/src

第一个生成的 Angular 应用位于项目根目录的 `/src` 目录下。如前所述，当在新目录中使用 CLI 时，第一个项目会在 `/src` 文件夹下生成，并且是工作区中的默认项目。当我们使用 CLI 生成更多项目时，它们会被移至 `/projects` 文件夹。默认项目仍保留为 `/src` 中的第一个项目。您可以手动更改此设置。

请查看 `/src` 文件夹中的以下文件和目录。

#### TypeScript 配置

```
/-
--/src
---/src/tsconfig.app.json
---/src/tslint.json
---/src/tsconfig.spec.json
```

`tsconfig.app.json` 和 `tsconfig.spec.json` 继承自 `/tsconfig.json`（工作区级别的 TypeScript 配置文件）。`tsconfig.app.json` 文件为应用文件提供 TypeScript 配置。`tsconfig.spec.json` 为后缀为 `.spec.ts` 的单元测试文件提供 TypeScript 配置。

`/src` 中的 `tslint.json` 文件继承自根目录的 `tslint.json`。它为默认项目提供特定的 lint 配置。

如果使用 CLI 创建更多项目，每个项目都将拥有自己的 `tsconfig` 和 `tslint` 配置文件。

#### index.html

`index.html` 是主要的 HTML 文件。它引用了应用文件及其依赖项、样式表等。此文件引用了 Angular 应用的根组件。请查看以下 body 标签的代码，它加载了生成的 Angular 应用的根组件（名为 `app-root`）。

#### main.ts

`main.ts` 文件包含启动 Angular 应用的代码。请查看清单 2-3。

```ts
platformBrowserDynamic()
.bootstrapModule(AppModule)
.catch(err => console.error(err));
```

*清单 2-3 启动 Angular 应用*

该文件还包含有条件启用生产模式的代码（见清单 2-4）。框架在开发模式下会执行断言，例如确保变更检测过程不会产生额外意外的变更。如果它发现两次变更检测模式之间存在差异，就会抛出警告，提示可能存在 bug。启用生产模式后，此类断言将被移除。

```ts
if (environment.production) {
enableProdMode();
}
```

*清单 2-4 根据条件启用生产模式*


### 应用目录：`/src/app`

应用代码——包括模块、组件和服务——都放置在此目录中。我将在后续章节中解释每个概念；不过，以下内容介绍了每个文件的用途。

#### 根模块：`app.module.ts`

`src/app/app.module.ts` 是使用 Angular CLI 生成的默认项目的根 Angular 模块。在清单 2-5 中，通过使用 `NgModule` 装饰一个 TypeScript 类来创建 Angular 模块。

请注意，Angular 模块与 JavaScript 模块不同。Angular 模块可以包含一个或多个组件、服务以及其他 Angular 代码文件。它限定了这些代码单元的作用域；也就是说，如果 `module-1` 中的某个组件需要在 `module-2` 中使用，则需要显式地导出它。

```
@NgModule({
// 为简洁起见，移除了装饰器属性
})
export class AppModule { }
```

清单 2-5  
应用的根模块

#### 应用组件（根组件）

应用组件是一组文件，它们渲染应用的第一个文件和根组件。后续章节将详细讨论这些组件。

以下是这些文件。

- `src/app/app.component.ts`：组件的 TypeScript 代码文件。
- `src/app/app.component.spec.ts`：组件的单元测试文件。
- `src/app/app.component.css`：组件的样式表。
- `src/app/app.component.html`：组件的视图模板。它包含 HTML 标记并处理组件的呈现。

#### 路由模块：`app-routing.module.ts`

`src/app/app-routing.module.ts` 是一个模块文件。只有在创建项目时选择了路由，Angular CLI 才会生成它。此模块的目的是将路由逻辑封装到其自身的 Angular 模块中。

此模块被引用并导入到应用的主模块中。在清单 2-6 中，路由模块类在主模块中可用，并且需要首先将其导入到 JavaScript 中（参见第 2 行）。然后，将其导入到 `NgModule`（Angular 模块）中（参见第 5、6 和 7 行）。

```
1. // 导入路由模块（JavaScript 导入）
2. import { AppRoutingModule } from './app-routing.module';
3. // 将其导入到 Angular 模块中
4. @NgModule({
5. imports: [
6.   AppRoutingModule,
7. ],
8. // 为简洁起见，移除了代码
9. })
10. export class AppModule { }
```

清单 2-6  
导入路由模块

## 脚本

请考虑 `package.json` 中用于处理 Angular 应用主要任务的以下脚本。这些是使用 Angular CLI 创建的。

### 启动脚本

要运行启动脚本，请使用

```
yarn start
```

或

```
npm start
```

请参阅 `package.json` 中的启动脚本。启动脚本运行 Angular CLI 的 `ng serve` 命令。我们可以直接运行 `ng serve`；但是，通常的做法是使用启动脚本来运行应用程序。对于 Node 开发者来说，运行启动脚本来启动应用程序是一种常见约定。

`ng serve` 命令依赖于 `angular.json` 中的配置来启动应用程序。请参考图 2-5 了解使用该脚本运行应用程序的配置。

![../images/475625_1_En_2_Chapter/475625_1_En_2_Fig5_HTML.jpg](img/475625_1_En_2_Fig5_HTML.jpg)

图 2-5  
`ng serve` 命令的 Angular CLI 配置（由 `run` 脚本运行）

### 构建脚本

构建脚本编译、打包并将结果文件复制到项目根目录的 `dist` 文件夹中。此命令输出的 Angular 应用已准备好部署到 Web 服务器上。请考虑以下构建应用程序的命令。

```
yarn run build
```

或

```
npm run build
```

图 2-6 将“build”列为一个脚本。它运行 Angular CLI 的 `ng build` 命令。Angular CLI 使用 `angular.json` 文件中的配置来构建应用程序。它使用配置文件中的以下信息。这些是 Angular CLI 构建过程中的众多配置项中的一部分。

![../images/475625_1_En_2_Chapter/475625_1_En_2_Fig6_HTML.jpg](img/475625_1_En_2_Fig6_HTML.jpg)

图 2-6  
构建命令的配置与输出

- 放置打包后文件的目标目录
- 启动 Angular 应用的主文件
- 加载 Angular JavaScript 应用的 index HTML 文件
- TypeScript 配置
- 用于应用向后兼容性需求的 polyfill 配置
- 应用所需的资源，如图像和图标
- 应用所需的样式表

参见图 2-6 了解以下信息。

- 终端中的构建脚本输出
- 打开文件中针对 `build` 命令的 Angular CLI 配置
- 构建脚本产生的输出文件（在左侧导航栏中）

生成的文件类别如下。

- `index.html`，应用的启动文件
- `main.js` 打包后的应用程序
- 其他 JS 文件是应用运行所需的依赖项。
- Map 文件有助于调试过程
- 此时应用中的 ico 文件；但它会复制 assets 中所有可用的图像

生成的 JavaScript 文件经过了编译和打包，但未进行压缩。还有一些用于调试的额外 map 文件；因此，此构建脚本尚未为生产环境部署优化。它更适合用于开发环境部署，这是一种集成了外部依赖服务的环境，同时又具备调试功能，对开发者友好。

要获得生产环境优化的应用构建，请运行以下命令之一。

```
yarn run build --prod
```

或

```
npm run build --prod
```

生产环境优化的代码是经过压缩的（JavaScript 文件体积更小），没有用于调试的 map 文件，并且经过了 `tree shaking`。

### 代码检查脚本

代码检查帮助你在 Angular 项目中维护编码标准和约定。它会警告开发者关于编码标准、命名、格式等方面的常见错误。

使用以下命令之一来运行代码检查脚本。

```
yarn run lint
```

或

```
npm run lint
```

Angular CLI 使用该命令运行 TypeScript 代码检查过程（`tslint`）。与前两个脚本一样，Angular CLI 针对 `lint` 脚本的配置始于 `angular.json`；然而，针对 `tslint` 的配置在 `tslint.json` 中。`angular.json` 的配置指向 TypeScript 配置，TypeScript 配置再指向 `tslint.json`。

图 2-7 显示了代码检查脚本的结果。

![../images/475625_1_En_2_Chapter/475625_1_En_2_Fig7_HTML.jpg](img/475625_1_En_2_Fig7_HTML.jpg)

图 2-7  
代码检查脚本的结果

## 结论

本章提供了关于如何使用 TypeScript 和 Material Design 开始使用 Angular 应用的说明。本章列出了先决条件并提供了安装说明。

本章描述了将在后续所有概念中使用的示例应用程序的故事情节。

我倾向于使用 Angular CLI 来构建 Angular 应用。它描述了 CLI 生成的文件和文件夹。它还描述了预生成的用于执行 JavaScript 任务的脚本。

## 练习

创建一个新的 Angular 应用并包含一个 Angular Material 引用。启动该应用并确保出现一个预先创建的欢迎页面。

当应用在浏览器中启动并运行后，移除主组件模板中的内容。确保应用自动成功编译，然后刷新网页。

在主组件（app 组件）上，添加一个包含你自定义标题的工具栏。显示四个 Material Design 卡片，每张卡片包含独特的内容。



