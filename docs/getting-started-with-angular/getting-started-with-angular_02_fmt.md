# 1. Angular 框架简介

本章旨在简要介绍 Angular，然后着手搭建我们的开发环境。有一些是必须安装的；其余的虽然不是必需的，但会很方便。一个好的 IDE 能提供巨大帮助，而拥有合适的包可以显著提高我们的生产效率。

如果你正在阅读本书，你可能已经听说过 Angular。你甚至可能已经学习过一些教程并开发过一些应用程序。然而，我的目标是无需对你起点的水平做任何假设即开始。

我们将从基础开始，逐步构建越来越复杂的示例，使你能够掌握在真实项目中使用 Angular 所需的技能。

## 关于 Angular

在其网站[`https://angular.io/`](https://angular.io/)上，Angular 被定义为一个用于开发 Web 应用程序的平台。然而，这个简短的定义隐藏了这个框架的强大功能，它可以用来构建 Web、移动甚至桌面应用程序。

Angular 最初被称为 AngularJS。这是一个非常流行的框架，功能有趣但存在局限性。于是，Angular 2 应运而生。然而，这个名称可能会导致混淆，因为实际上 Angular 2 并不是一个简单的更新，而是一个完全不同的框架。事实上，将一个用 AngularJS 构建的应用程序迁移到 Angular 2 是一个一点也不简单的过程，需要极其谨慎地考虑。

我们很快看到了 Angular 如何从 2 变为 3、4，等等。在撰写本文时，Angular 已经到达版本 15。

但我想明确以下几点：在本书中，我们将简单地称该平台为 Angular。每当发生涉及重大变更的更新时，相关章节将相应进行更新，以使本书在未来多年内持续有用。

因此，有必要解释 Angular 处理其版本的方式。

### 语义化版本控制

Angular 使用所谓的语义化版本控制。也就是说，Angular 版本始终以`主版本号.次版本号.修订号`的形式呈现，例如`5.2.7`。

然后，从右向左看，我们有：

*   `7`（修订号）。指的是包含错误修复的更新，始终与次版本保持兼容。

*   `2`（次版本号）。表示在保持兼容性的同时增加了功能。通常，无需对应用程序进行修改，但如果愿意，你也可以在方便时使用这些新功能。

*   `5`（主版本号）。意味着 API 发生了变化，需要进行仔细分析才能执行应用程序迁移。

可能需要以如此快的速度处理这些版本变更可能会被认为是繁琐的，甚至可能会妨碍我们学习。但我想向你保证，这实际上是一件好事。一个不发布新版本的框架是一个不与时俱进的框架，最终会消亡。

### 发布频率

通常每六个月会发布一个新的主版本。在每次主版本更新之前，预计会有一到三个次版本更新。修订版本几乎每周都会发布。

手头有一个版本发布日历会很有用。可以在[`angular.io`](https://angular.io/guide/releases)找到。当然，这些日期并非一成不变，可能会被修改，但它们提供了一个大致的指南。

我们现在已经准备好开始。让我们开始吧！

## 所需安装

## NodeJS

[`https://nodejs.org/en/`](https://nodejs.org/en/)

我们关注 Node 的是其自带的`npm`（Node 包管理器），这是一个强大的包管理器，只需一行代码就能安装库。它是必不可少的。要验证一切正常，我们可以在命令行中输入`node --version`，如图 1-1 所示。

![](img/600184_1_En_1_Fig1_HTML.jpg)

命令行显示：victor at DESKTOP-0QOHJ2QMINGW64。$ node --version。v16.17.1。

**图 1-1**

Node 版本

如果你的版本大于或等于此版本，我们可以继续，不会出现问题。

### Google Chrome

[`www.google.es/chrome/browser/desktop/`](http://www.google.es/chrome/browser/desktop/)

虽然我们将使用的示例在任何现代浏览器中都能运行，但建议使用 Chrome，因为它拥有宝贵的开发者工具。

### TypeScript

[`www.typescriptlang.org/`](http://www.typescriptlang.org/)

TypeScript 是 JavaScript 的一个超集，它具有非常有趣的特性，例如强类型和引入适当的类。我们将大量使用 TypeScript 来定义我们的 Angular 组件，但不必担心，本书有一个专门介绍此语言的章节，其中通过示例解释并展示了所有需要的内容，以便你能熟练使用。如果你已经有过使用 TypeScript 的经验，可以直接跳过该章节，完全没问题。

我们将全局安装 TypeScript，这样我们可以在终端中的任何位置使用`tsc`命令。我们可以通过输入命令`tsc --version`来验证安装，如图 1-2 所示。

![](img/600184_1_En_1_Fig2_HTML.jpg)

命令行显示：victor at DESKTOP-0QOHJ2QMINGW64。$ tsc --version。Version 4.8.3。

**图 1-2**

TypeScript 版本

### Angular CLI

[angular.​io](https://cli.angular.io/)

`angular-cli` ([`https://github.com/angular/angular-cli`](https://github.com/angular/angular-cli))

Angular CLI 是 Angular 的命令行工具，允许我们自动生成组件、管道、服务等的骨架。这里，我们关心的命令是`ng version`，它应该会输出类似于图 1-3 所示的内容。

![](img/600184_1_En_1_Fig3_HTML.jpg)

Angular CLI 命令行输出截图。

**图 1-3**

Angular CLI 版本

### Ionic

Ionic 是一个用于开发混合移动应用的框架，它允许从单个代码库将应用部署到 Android、iOS 和 Windows 设备上。

这个框架本身就应该有一本书来介绍它，但从一开始，它就与 Angular 有着很好的集成。本书中包含了一个章节，用于开发一个完整的 Ionic 应用，以说明我们将在后续 Angular 应用中需要的概念，例如不纯管道（impure pipes）。

### IDE

如果你已经有自己偏好的 IDE 或文本编辑器，你很可能可以毫无问题地使用它。但是，本书中的示例是使用 IDE Visual Studio Code ([`https://code.visualstudio.com/`](https://code.visualstudio.com/)) 制作的。它是一个免费且开源的应用，确实非常出色。

如果你决定安装 VS Code（我再次推荐这么做），那么我要求你安装以下包：

*   Angular 2 TypeScript Emmet

*   Angular 5 Snippets – TypeScript, HTML, Angular Material, etc.

*   Angular Language Service

*   Angular v5 Snippets

*   Angular2-inline

*   Bootstrap 4 and Font Awesome snippets

*   HTML CSS Support

*   JavaScript (ES6) code snippets

*   JS-CSS-HTML Formatter

*   JSHint

*   Material Icon Theme

*   Prettier – Code Formatter

*   Terminal

*   TSLint

*   TypeScript Hero

*   TypeScript Importer

这不是必需的，但它们会让开发变得简单得多。

![](img/600184_1_En_1_Fig4_HTML.jpg)

截图左侧列出了 5 个图标。向左的箭头指向底部的图标。

**图 1-4**

在 VS Code 中安装包

1.  要在 VS Code 中安装包，我们必须点击图 1-4 中所示的图标。

![](img/600184_1_En_1_Fig5_HTML.jpg)

一个说明包安装过程的截图。在左侧，Angular 2 TypeScript Emmet 包已被选中。

**图 1-5**

在 VS Code 中安装包

1.  然后我们将进入下一个屏幕，我们只需输入要安装的包名称，选择它，然后安装它，如图 1-5 所示。

另一个优秀的可选方案是使用 Atom ([`https://atom.io/`](https://atom.io/))。在其网站上，它被描述为一个文本编辑器，但这个名称并不足以体现它的价值。它具有许多功能，使其非常有用且强大。

如果你决定使用 Atom 或者已经在用，以下是我推荐安装的包：

*   Angular 2 TypeScript Snippets
*   Atom Bootstrap3
*   Atom TypeScript
*   File Icons
*   PlatformIO Terminal IDE
*   V Bootstrap4

要在 Atom 中安装包，我们按照图 1-6 所示的步骤进行。

![](img/600184_1_En_1_Fig6_HTML.jpg)

一个名为“untitled atom”的截图。左上角的“文件”选项卡被选中。从上下文菜单中，选择了“设置”选项。

**图 1-6** 在 Atom 中安装包

![](img/600184_1_En_1_Fig7_HTML.jpg)

Atom 中设置窗口的截图。选项如下：核心（core）、编辑器（editor）、URI 处理（URI handling）、系统（system）、快捷键（key bindings）、包（packages）、主题（themes）、更新（updates）和安装（install）。

**图 1-7** 在 Atom 中安装包

1.  通过“文件（File）➤ 设置（Settings）”，我们进入图 1-7 所示的屏幕。

![](img/600184_1_En_1_Fig8_HTML.jpg)

一个说明安装过程的截图。“安装包”部分包含搜索字段。旁边是“包和主题”选项。底部是“精选包”部分，右下角有一个“安装”按钮。

**图 1-8** 在 Atom 中安装包

1.  通过“安装（Install）”选项，我们将进入一个新屏幕，在那里我们可以输入我们感兴趣的包名称，选择我们想要安装的包（图 1-8）。

**注意**

`TypeScript`、`Angular CLI` 和 `Ionic` 的安装可能会出现问题或无法按预期工作，特别是如果你有旧版本。请记住，答案很可能在谷歌上。调查和寻找解决方案的能力对于开发者来说是无价的。

### Postman

Postman ([`www.getpostman.com/`](http://www.getpostman.com/)) 是一个 API 开发环境。当我们与服务协作时，我们将使用第三方和自有的 API。这个工具允许我们测试这些 API，发送`GET`、`POST`、`PUT`和`PATCH`请求、认证令牌以及许多其他功能。这个工具的功能远远超出了本书涉及的范围，我建议你尽可能深入地去研究它。

### 错误

本书中包含的每一行代码都经过仔细审查。但错误仍可能发生，若您发现任何问题，非常感谢能联系我并告知详情，以便我能立即更正。这将惠及所有人。

另一方面，当示例代码超过几行时，除了在书中展示外，我还会在官方代码仓库中提供代码片段的链接，以便您参考该链接，并在需要时更舒适地复制代码。

按照给出的示例自行编写代码，是增强信心并熟悉语法的绝佳方式，但您始终可以获取应用程序的完整代码，以便直接使用。

## 本章小结

本章首先简要介绍了 Angular，然后讲解了开发环境的配置。除了 `Node`、`TypeScript` 和 `angular-cli` 之外，其余安装项并非强制要求，但推荐安装。一个好的 IDE 能提供巨大帮助，而拥有合适的软件包能显著提高我们的生产力。

学习任何新框架，最初都会有些令人望而生畏，尤其是像 Angular 这样强大的框架。但请坚持并保持耐心，让我们一步一步来。学习它，对某些人来说会很容易，而另一些人则需要更努力。但我可以保证，随着我们不断深入，应用程序的开发将成为一段愉快而激动人心的体验。我们投入的时间和精力将获得丰厚的回报。现在就开始吧！