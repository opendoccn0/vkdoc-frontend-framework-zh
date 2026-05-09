# Angular 温和入门

本章旨在提供一个对 Angular 的温和介绍，为你的团队提供有效驾驭该平台所需的基础知识。这不是一份掌握 Angular 的详尽指南，而是对其独特习语和模式（即构成其语法和结构精髓的那些特殊的“Angular 风格”）的介绍。

我们将逐步了解 Angular 的基本元素，以清晰易懂的方式呈现核心概念。这将使你的团队成员在理解 Angular 基本原理的基础上，自信地深入代码。这种初步理解至关重要，它将作为他们继续构建知识和专长的基础。

要完成本章中的示例，请在浏览器中打开 [Stackblitz](https://stackblitz.com/fork/angular)。这将为你提供一个即时沙盒，让你可以跟着操作。一旦打开，你应该会在中央面板中看到以下代码，该文件名为 `main.ts`。

原始 URL: [`https://stackblitz.com/fork/angular`](https://stackblitz.com/fork/angular)

```
import 'zone.js/dist/zone';
import { Component } from '@angular/core';
import { CommonModule } from '@angular/common';
import { bootstrapApplication } from '@angular/platform-browser';
@Component({
selector: 'my-app',
standalone: true,
imports: [CommonModule],
template: `
欢迎使用 {{ name }}!

了解更多 Angular 信息

`,
})
export class App {
name = 'Angular';
}
bootstrapApplication(App);
```

### Angular 的关注点分离概念

我们首先来谈谈 Angular 的关注点分离概念。在这个示例应用中，你可能看不到太多的分离，但它确实存在。随着你创建更大的应用，你肯定会用到它。

就个人而言，除非是最简单的组件，否则我不建议你将所有这些代码都合并到一个文件中。话虽如此，也有许多支持者主张将所有组件代码放在一个文件中。找到你自己的平衡点；它可能介于“总是”和“绝不”这样做之间。

### 理解组件

在 Angular 中，UI 功能被封装在组件中。一个组件可以代表从一段文本、一个按钮、一个表单，甚至整个页面的任何东西。组件可以包含其他组件，并且它们可以通过定义明确的接口相互通信。

你使用 `@Component` 装饰器来指定一个 TypeScript 类是一个组件。装饰器通过注释或修改类或类成员来提供附加信息。

在这种情况下，组件装饰器向 Angular 提供了关于该类将如何行为的额外元数据。



#### 理解属性

`selector`属性告诉 Angular，使用 HTML 标签 `<my-app>` 来暴露该组件。

`standalone`属性告诉 Angular，该组件不驻留在单独的 `NgModule` 中。独立组件最初是在 Angular 15.2 中作为开发者预览版引入的。

`imports`属性表示该组件中的代码使用了 `"CommonModule"` 中的功能。我们将在本章后面用到其中一些功能，因此导入它是很重要的。

`template`属性直接包含 HTML 标记。

#### 理解组件类

组件代码的可执行部分位于类定义中。该类只包含一行代码，意味着它没有做太多事情。

尽管所有内容都在一个文件中，但这正是我所说的“关注点分离”。代码、标记和样式彼此分离。

#### 理解标记

看一下标记。这是一个 TypeScript 模板字符串字面量，包含纯 HTML 内容。

```
Hello from {{name}}!

Learn more about Angular
```

注意，第一行包含一个常见的 HTML 标签 `<h1>`。

该标签内部有一个名为 `name` 的属性，其值设置为 `{{ name }}`。这是一个 Angular “单向”绑定表达式。在页面渲染阶段，Angular 看到该表达式，并知道将 `name` 属性的值设置为组件上变量 `name` 的运行时值。如果使用不同的变量名，可能就不会那么令人困惑了。

现在，更改组件代码中的 `name` 变量，并为其赋予不同的值。我将其改成了这样。

```
export class App {
  name = 'Mike';
}
```

查看图 2-1，即右侧窗格中显示的结果。您提供的值应该会代替原始值显示出来。

![](img/600283_1_En_2_Fig1_HTML.jpg)

给定程序代码的输出。它包含以下文本：Hello from Mike!

图 2-1

程序的输出，显示“Hello from Mike!”

#### 问候组件

让我们创建一个简单的组件，用它来封装之前的信息，以便将来重复使用。在左侧面板中，找到 `src` 文件夹并右键单击它。将出现一个菜单，提供多个选项。选择标记为“Angular Generator”的选项，然后选择“Component”，如图 2-2 所示。

![](img/600283_1_En_2_Fig2_HTML.jpg)

一个标题为“项目”的屏幕截图包含以下选项：Info。Files。在 Files 中，main.tts 选项被选中。

图 2-2

Stackblitz 的文件布局

将您的新组件命名为 `Hello`。Stackblitz 将创建一个名为 `hello` 的新文件夹，其中包含三个文件。

在这里，您将能够看到真正的关注点分离，尽管对于这个简单的示例，我更倾向于将它们整合在一起。再次强调，您最终会找到自己的平衡点。没有对错之分。

打开文件 `hello.component.ts` 并查看其实现。您首先可能注意到的是，其标记定义在另一个文件中。它还有一个我们之前没见过的 `styleUrls` 数组。这是定义 Angular 组件更传统的方式，清晰地将命令式组件代码与声明式标记和样式分离开来。该组件本身相当平淡，尚未包含任何代码。

它还缺少一些关键的东西，至少对我们这里的目的是如此。这个新组件既未被标记为独立组件，也不是更大 `NgModule` 的一部分。由于独立组件可以说是 Angular 的未来，让我们通过紧跟在 `selector` 之后添加一个 `standalone` 属性来修正它。您的 `@Component` 装饰器现在应该如下所示：

```
@Component({
  selector: 'app-hello',
  standalone: true,
  templateUrl: './hello.component.html',
  styleUrls: ['./hello.component.css']
})
```

组件类的构造函数和 `ngOnInit` 函数都是空的。您可以保留它们，不会造成任何问题。在构造函数上方，添加一行代码：

```
@Input() name: string = '';
```

`@Input` 是另一种装饰器，它指定 `name` 是一个字符串属性，可以在使用此组件的任何客户端标记中提供。我们现在就来操作。

如果您看到 `@Input` 被红色下划线标记，这意味着 StackBlitz 没有为您导入它。见图 2-3。如果单击 `@Input` 并仔细查看该行的开头，您应该会看到一个小灯泡图标。单击它，StackBlitz 通常会主动为您完成正确操作。在这种情况下，其默认选项是帮我们添加导入。

![](img/600283_1_En_2_Fig3_HTML.jpg)

一个屏幕截图包含自动导入功能。突出显示了来自 angular 和 core 选项的更新导入。

图 2-3

显示自动导入功能的屏幕截图

或者，您可以手动将其添加到来自 `'@angular/core'` 的现有导入行中，如下所示：

```
import {
  Component,
  Input,
  OnInit,
} from '@angular/core';
```

无论哪种方式，您最终都应该在文件顶部出现这样一行。

现在，让我们让这个组件做些有趣的事情。打开标记文件 `hello.component.html`。删除其内容并添加一行：

```
Hello from {{ name }}!
```

如果这看起来很眼熟，那它类似于我们在 `main.ts` 中已经看到的内容。

#### 组件复用

像这样创建一个组件的真正威力在于，您可以在任何地方复用该组件，只需替换其 `name` 属性，它就会一致地渲染。

回到 `main.ts`，我们需要导入新组件以便使用它。找到 `imports` 属性。注意其值是一个数组。将 `HelloComponent` 添加到数组中，紧跟在 `CommonModule` 之后。现在它应该如下所示：

```
imports: [CommonModule, HelloComponent],
```

如果您操作正确，StackBlitz 会自动在文件顶部导入 `HelloComponent`，并且您会在文件顶部与其他导入语句一起看到这一行。

```
import { HelloComponent } from './hello/hello.component';
```

如果那一行不存在，请单击灯泡自动添加它，或者在另一个 import 语句之后手动添加。

### Import 与 Imports 的区别

TypeScript `import` 语句用于将其他 TypeScript 或 JavaScript 模块中的类、函数、类型和其他导出项导入到当前文件中。这些导入允许您在 TypeScript 代码中使用外部功能。

另一方面，从 Angular 15.2 开始，`@Component` 装饰器现在包含一个 `imports` 数组。这个数组与 TypeScript 的 `import` 语句无关。相反，它是 Angular 特有的，用于为独立组件提供编译上下文。它包含独立组件模板中使用的所有其他组件、指令、管道和 `NgModule`。

因此，虽然两者都涉及“import”一词，但它们的用途不同。

现在 `HelloComponent` 已可用于该组件，请用几个 `<hello>` 标签及其不同名称替换 `<h1>` 标签及其内容。也许像这样。

现在输出应类似于图 2-4 中的内容。此外，我们无需关心 `<hello>` 标签在后台是如何工作的。我们可以直接复用它。

![](img/600283_1_En_2_Fig4_HTML.jpg)

四行文本。描述了带有不同名称的问候组件。文本内容如下：Hello from Mike! Hello from Greg! Hello from Jonathan! Hello from Neil!

图 2-4

多个具有不同名称的问候组件



#### `ngFor`

但如果你有一堆名字呢？将组件上的 `name` 变量更改为一个名为 `names` 的数组。

```
names = ['Mike', 'Greg', 'Jonathan', 'Neil'];
```

以这种方式复用组件的好处在于，你完全不需要修改 `hello` 组件。你只需更改调用代码，使用 `ngFor` 即可。`ngFor` 是一个 Angular 指令，用于根据引用数组中元素的数量，创建 `hello` 组件的多个实例。

使用 `ngFor` 时，将其作为属性添加到你想要复制的元素上。引号内的值是循环表达式。它由关键字 `let` 后跟将在该元素及其所有子元素中使用的变量名、关键字 `of`，以及组件上要遍历的数组名称组成。

删除单个的 `app-hello` 标签，用一个带有 `ngFor` 表达式的单个标签替换它们，如下所示：

```
星号是必需的，它向 Angular 指示该指令将以某种方式操作 DOM（即页面的文档对象模型）。请注意，使用这种绑定时，花括号内的表达式始终会被转换为字符串。当你尝试绑定到期望布尔值或数字的属性时，这可能会成为一个问题。

### 属性绑定

还有另一种与 HTML 属性配合使用的绑定语法。如果你想要将属性的值设置为你组件上的某个值，请在属性名称外使用方括号。这也是一种单向数据绑定，但属性绑定不会将值转换为字符串，而是保留其数据类型。例如，如果我们在 TypeScript 代码中绑定一个布尔值，那么在传递给 HTML 元素属性时，它仍将保持为布尔值。

```
通常，如果你处理的是需要保留其类型的值（如布尔值或数字），则应使用属性绑定。如果你处理的是字符串值或特别需要字符串值，则插值更为合适。稍后我将详细说明这一点。

### HTML 事件绑定

你还可以绑定到 HTML 事件。任何事件都可以成为触发组件上函数执行的触发器。最简单的说明方式是创建一个按钮并提供一个点击处理程序。通过将事件名称（此处为 `click`）用括号括起来来实现。然后在引号内调用你想要执行的组件函数。你可以向函数传递参数，这在 `*ngFor` 内创建事件绑定时很常见，可以将当前的循环变量传递给事件处理程序。

在本例中，只需调用 `toggle()`。让我们去掉那个 `<a>` 标签，并用以下代码替换它：

```
Click Me
```

回到组件类内部，我们需要实现 `toggle` 函数。在应用组件中，紧接在 `names` 数组之后添加以下代码。

```
isToggled = false;
toggle() {
this.isToggled = !this.isToggled;
}
```

现在，当你点击切换按钮时，`isToggled` 变量的值将在 `true` 和 `false` 之间来回切换。

#### `ngIf`

如果不做点什么，`isToggled` 变量就是无用的。在组件模板中添加一行新代码。这就是 `ngIf` 的用武之地。它用于根据表达式条件性地向 DOM 添加或删除元素。如果表达式计算结果为真值，则元素会被添加到 DOM；如果为假值，则元素会被移除。这使得 `ngIf` 在根据 TypeScript 代码中的条件控制元素可见性方面非常有用。请记住，与 `ngFor` 一样，作为结构型指令，`ngIf` 在模板中使用时需在指令前加上星号（`*`），如下所示：`*ngIf="condition"`。

在本例中，让我们添加一个段落标签，给它一个 `ngIf` 指令，并将其条件设置为 `isToggled`。你应该会看到如图 2-5 所示的输出。

![](img/600283_1_En_2_Fig5_HTML.jpg)

屏幕截图包含以下文本：来自 Neil 的问候！点击我按钮位于文本下方。

**图 2-5**  
来自 Neil 的问候！但缺少新段落

```
I am toggled on!!!
```

现在，当你点击按钮时，该段落将出现和消失，如图 2-6 所示。

![](img/600283_1_En_2_Fig6_HTML.jpg)

屏幕截图包含以下文本：来自 Neil 的问候！点击我按钮位于文本下方。I am toggled on !!! 位于点击我按钮下方。

**图 2-6**  
来自 Neil 的问候！但新段落可见

这些是你使用 Angular 需要了解的基础知识。

### 总结

到目前为止，我们涵盖的概念构成了 Angular 开发的基石。它们是您开始创建动态、健壮的 Angular 应用程序所需的基本构建块。然而，Angular 是一个拥有众多功能和最佳实践的庞大框架。如需更详细和全面的信息，[Angular 官方文档](https://angular.io) 是一个宝贵的资源。原始网址是 [`https://angular.io`](https://angular.io)。它提供了关于 Angular 各种功能的深入指导，从基础到高级主题。请放心，这只是个开始。在本书的剩余部分，我们将更深入地探讨 Angular，探索更复杂的概念和功能，构建更复杂的应用程序，并掌握这个强大的框架。

## 3. Angular CLI 快速参考

Angular 生态系统中一个最强大的工具是 Angular 命令行界面（CLI），也被称为 `ng` CLI。Angular CLI 是 Angular 开发者不可或缺的工具，它提供了一套全面的命令，可以简化和精简创建、搭建和管理 Angular 应用程序的过程。CLI 抽象掉了设置新 Angular 项目时带来的许多复杂性和样板代码，使您可以专注于编写应用程序逻辑。Angular CLI 还支持各种自定义任务，在许多项目场景中减少了手动配置和设置的需求。

### 安装 NodeJS 和 NPM

安装 Angular CLI 最直接的方式是通过 `npm`，即 Node 包管理器，它是 Node.js 的默认包管理器。这意味着您需要先安装 NodeJS 和 `npm`。大多数系统可能默认不包含它们，所以我们假设您没有安装。如果您已经安装了，可以跳过本节。

#### 对于 Windows 和 macOS

对于 Windows、macOS 和 Linux，您可以直接从 Node.js 官方网站 ([`https://nodejs.org/`](https://nodejs.org/)) 下载 Node.js 和 `npm`。该网站为各种平台提供了预构建的安装程序：

*   访问 Node.js 下载页面 [这里](https://nodejs.org/en/download/) ([`https://nodejs.org/en/download/`](https://nodejs.org/en/download/))。
*   为您的平台（Windows 或 macOS）选择合适的安装程序。
*   下载并运行安装程序，它将在您的系统上同时安装 Node.js 和 `npm`。

#### 对于 Linux

*   大多数 Linux 发行版在其软件包仓库中都有 Node.js 可用，其中也包含 `npm`。您可以使用发行版的包管理器安装 Node.js 和 `npm`。例如，在 Ubuntu 或 Debian 上，您可以在终端中使用以下命令：

```
sudo apt update
sudo apt install nodejs npm
```

*   或者，您也可以从 Node.js 网站下载并运行 Node.js 安装程序，流程与 Windows 和 macOS 类似。

#### 替代方案：Node 版本管理器

Node 版本管理器（NVM）是一个有用的工具，用于管理多个活动的 Node.js 版本。它允许您轻松地安装、卸载和切换不同版本的 Node.js。虽然 NVM 是一个强大的工具，但其使用的详细说明超出了本书的范围。

NVM 存在于各种平台。



- 对于 macOS 和 Linux，你可以在[此处](https://github.com/nvm-sh/nvm)找到 NVM 仓库（[`https://github.com/nvm-sh/nvm`](https://github.com/nvm-sh/nvm)）。
- 对于 Windows，有一个名为“nvm-windows”的类似工具。你可以在[此处](https://github.com/coreybutler/nvm-windows)找到它（[`https://github.com/coreybutler/nvm-windows`](https://github.com/coreybutler/nvm-windows)）。

尽管我们不会在本书中深入探讨 NVM，但它值得探索，因为它可以显著简化你的 Node.js 开发流程。

### 安装 Angular CLI

安装好 Node.js 和 npm 后，你可以通过在你的终端或命令提示符中运行以下命令，在系统上全局安装 Angular CLI：

```
npm install -g @angular/cli
```

### 获取帮助

安装完成后，只需几个按键即可获取帮助。

```
ng help
```

此命令可用于获取通用帮助或特定 `ng` 命令的帮助。

### 启动一个新的 Angular 项目

此命令会创建一个新的目录和一个新的 Angular 应用，例如 `ng new [name]`。

```
ng new
```

一些常用的选项包括：

- `--dry-run` (布尔值) (默认值: `false`) – 运行过程但不做任何更改。
- `--skip-install` (布尔值) (默认值: `false`) – 跳过安装依赖包。
- `--skip-git` (布尔值) (默认值: `false`) – 跳过初始化 git 仓库。
- `--standalone` (布尔值) (默认值: `false`) – 基于独立 API 创建应用，不使用 NgModules。
- `--style` (字符串) (默认值: `css`) – 样式文件的默认扩展名。你的选择有 `css`、`scss`、`sass` 或 `less`。
- `--prefix` (字符串) (默认值: `app`) – 用于所有组件选择器的前缀。
- `--routing` (布尔值) (默认值: `false`) – 生成路由模块。

如果你运行 `ng new` 而不带任何参数，Angular CLI 将会引导你完成所有步骤。

### 生成项目资产

此命令通过一个简单的命令创建（生成）组件、路由、服务、接口、管道等。

```
ng generate
```

默认情况下，CLI 还会为所有这些生成简单的测试文件。

可用的原理图（schematics）：

- `appShell`
- `application`
- `class`
- `component`
- `directive`
- `enum`
- `guard`
- `interceptor`
- `interface`
- `library`
- `module`
- `pipe`
- `service`
- `serviceWorker`
- `webWorker`

#### 原理图的常用标志

这些标志通常与大多数原理图一起使用：

- `--flat` (布尔值)：指示是否创建目录的标志。默认情况下，`ng` CLI 会为大多数蓝图创建一个单独的文件夹，即使只有一个文件。如果你知道自己不会创建多个文件（模板、测试等），可以将此标志设置为 `true`，CLI 就不会创建单独的文件夹。
- `--spec` (布尔值)：指定是否生成 spec 文件。将此标志设置为 `false` 可阻止 CLI 为你生成测试文件。请谨慎使用。很少有理由不为你的代码编写单元测试。
- `--app` (字符串)：指定要使用的应用名称。
- `--standalone` (布尔值)：指定是否在无需现有 NgModule 的情况下创建组件或指令。
- `--module` (字符串)：允许指定声明模块。默认情况下，生成的项目将附加到“最近包含的模块”。CLI 会向上遍历文件夹树寻找模块。在此处指定不同的模块将覆盖该行为。

这些蓝图还有许多其他选项可用，可以进一步自定义其行为。

### 启动开发 Web 服务器

构建并提供你的应用服务，并在文件更改时重新构建。

```
ng serve
```

当运行 `ng serve` 时，编译后的输出是从内存中提供的，而不是从磁盘中。这意味着正在服务的应用程序并不位于磁盘上的 `dist` 文件夹中。默认情况下，`ng serve` 会在 `http://localhost:4200` 上提供你的应用服务。但是，它不会为你打开网页浏览器。你可以通过以下选项覆盖这些设置：

- `--host` (字符串)：允许你更改服务的主机。
- `--port` (数字)：允许你覆盖服务的端口。
- `--open`：让 CLI 自动打开你的默认浏览器。

还有许多其他选项可用，但这三个可能是你最想覆盖的最常见的默认设置。

### 检查你的编码风格

在现有项目中检查代码。此命令可用于确保代码风格符合行业标准做法，并有助于保持团队代码风格的一致性。

```
ng lint
```

`ng lint` 最酷的选项之一是 `--fix=true`。顾名思义，此选项会尝试修复它发现的任何 lint 错误。它可以做出的一些常见修复包括间距问题、缺少分号、一致的引用类型（单引号或双引号）。我建议你仅在未提交修改的 git 仓库上运行此选项，这样如果它破坏了某些内容，可以很容易地撤销。

### 运行单元测试

在现有项目中运行单元测试。

```
ng test
```

`ng` CLI 默认会设置你的测试，除非你覆盖该行为。你无需花费宝贵的时间来配置测试。如果你使用 `ng` CLI，它们将会自动配置。

### 构建你的项目

构建你的应用并将其放置到输出路径（默认为 `dist/`）。

```
ng build
```

### 其他命令

以下是一些不那么常用但这里列出以供参考的命令：

- `ng doc <keyword>`：为给定的关键字打开官方的 Angular 文档。
- `ng e2e <options...>`：在现有项目中运行端到端（集成）测试。
- `ng version <options...>`：输出 Angular CLI 版本。
- `ng xi18n <options...>`：从源代码中提取国际化（i18n）消息。

### 总结

总之，Angular CLI 是一个强大且多功能的工具，它使开发者能够自动化和简化从项目创建到测试和部署的广泛任务。它不仅提高了生产力，还确保了代码质量和风格的一致性。有关利用 Angular CLI 全部潜力的更全面指导与见解，你可以参阅 [Angular CLI](https://cli.angular.io/) 的官方文档（原始 URL：[`https://cli.angular.io/`](https://cli.angular.io/)）。

4. 一个简单的 Angular 组件



