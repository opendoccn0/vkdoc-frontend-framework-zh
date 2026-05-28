# 零、序言

欢迎来到*jQuery 热点*。本书旨在尽可能多地介绍构成 jQuery 的不同方法和实用程序。阅读和理解本书所包含的项目不需要成为 jQuery 高手，但当您读完本书时，您应该是 jQuery 高手。

除了学习如何使用 jQuery 外，我们还将学习一系列相关技术，包括使用一些最新的 HTML5 和相关 API，如 `localStorage`，如何使用和创建 jQuery 插件，以及如何使用其他 jQuery 库，如 jQuery UI、jQuery Mobile 和 jQuery 模板。

多年来，jQuery 一直在改变我们编写 JavaScript 的方式。它并不是第一个在开发人员中流行和广泛使用的 JavaScript 库，但其强大的选择器引擎、跨浏览器兼容性和易于使用的语法迅速推动它成为有史以来最流行和最广泛使用的 JavaScript 框架之一。

JQuery 除了易于使用和抽象成简单的 API 和复杂的技术外，还受到不断增长的开发者社区的支持，并且可能是唯一由一个非盈利性基金会保护的 JavaScript 库，以确保库的开发保持活跃。而且只要它可用，它就对每个人都是开源和免费的。

最好的事情之一是任何人都可以参与其中。您可以编写插件供其他开发人员使用，以完成常见或不常见的任务。您可以使用 bug 跟踪器来提出新的问题，或者使用源代码来添加特性，或者修复 bug 并通过 Git 以 pull 请求的形式返回。简言之，对于每个想参与其中的人，不管他们的背景或技能如何，都有一些事情要做。

# 开始使用 jQuery

本书中的每个项目都是围绕 jQuery 构建的；这是我们所做的一切的基础。要下载 jQuery 的副本，我们可以访问 jQuery 网站 [http://jquery.com/](http://jquery.com/)。这里有下载按钮，可以获取库的生产和开发版本，以及丰富的其他资源，包括完整的 API 文档、教程，以及更多帮助您熟悉使用库的内容。

jQuery 的核心概念之一是从网页的**文档对象模型**（**DOM**）中选择一个或多个元素，然后使用库公开的方法对这些元素进行操作。

我们将在书中的整个项目中查看一系列从页面选择元素的不同方法，以及我们可以调用元素的各种不同方法，但现在让我们来看一个基本示例。

假设页面上有一个元素的 `id` 属性为 `myElement`。我们可以使用其 `id` 选择此元素，代码如下：

```js
jQuery("#myElement");
```

如您所见，我们使用简单的 CSS 选择器从页面中选择我们希望使用的元素。这些可以是简单的 `id` 选择器，如本例中的 `class` 选择器，也可以是更复杂的属性选择器。

除了使用 `jQuery` 选择元素外，使用 `$` 别名也很常见。这将使用 `$` 而不是 `jQuery` 编写，如下所示：

```js
$("#myElement");
```

以这种方式选择元素后，我们会说元素是用 jQuery 包装的，或者说它是包含该元素的 jQuery 对象。使用带有选择器的 `jQuery`（或 `$`）方法始终会返回元素集合。

如果没有与选择器匹配的元素，则集合的长度为 `0`。当使用 `id` 选择器时，我们希望集合包含单个元素。集合中可以返回的元素数量没有限制；这完全取决于所使用的选择器。

我们现在可以调用 jQuery 方法，这些方法对已选择的一个或多个元素进行操作。大多数 jQuery 方法的一个重要特性是，根据传递给该方法的参数，可以使用相同的方法获取值，也可以设置值。

因此，为了继续我们的示例，我们选择了 `id` 属性为 `myElement` 的元素，如果我们想找出它的 `width` 像素，我们可以使用 jQuery 的 `width()` 方法：

```js
$("#myElement").width();
```

这将返回一个数字，指定元素的宽度。但是，如果我们希望设置元素的 `width`，我们可以将希望元素宽度设置为的像素数作为参数传递给相同的方法：

```js
$("#myElement").width(500);
```

当然，使用 jQuery 要比这些简单的例子显示的多得多，我们将在本书中包含的项目中探讨更多内容，但这种简单性是该库的核心，也是它如此流行的原因之一。

# 这本书涵盖的内容

[项目 1](01.html "Chapter 1. Sliding Puzzle")、*滑动拼图*帮助我们制作一款滑动拼图游戏。我们将一起使用 jQuery 和 jQueryUI 来生成这个有趣的应用，并查看 `localStorage` API。

[项目 2](02.html "Chapter 2. A Fixed Position Sidebar with Animated Scrolling")*一个带有动画滚动的固定位置边栏*，帮助我们实现了一个流行的用户界面功能——固定位置边栏。我们专注于使用 CSS 的元素、动画和事件处理。

[项目 3](03.html "Chapter 3. An Interactive Google Map")*互动谷歌地图*教我们如何使用谷歌丰富的地图 API 创建互动地图。我们将介绍一系列 DOM 操作方法，以及如何与其他框架一起使用 jQuery。

[项目 4](04.html "Chapter 4. A jQuery Mobile Single-page App")*是一款 jQueryMobile 单页应用*，为了构建一个将 jQuery 与 Stack Exchange API 相结合的移动应用，它将研究优秀的 jQueryMobile 框架。我们还将介绍 jQuery 的官方模板引擎 JsRender。

[项目 5](05.html "Chapter 5. jQuery File Uploader")、*jQuery 文件上传器*再次使用 jQuery UI，这次实现了 Progressbar 小部件，作为动态前端文件上传器的一部分。我们还将通过使上传程序成为可配置的 jQuery 插件来编写 jQuery 插件。

[项目 6](06.html "Chapter 6. Extending Chrome with jQuery")*使用 jQuery*扩展 Chrome，向我们展示了如何使用 jQuery、HTML 和 CSS 构建的扩展来扩展流行的 Chrome web 浏览器。我们再次使用 JsRender。

[项目 7](07.html "Chapter 7. Build Your Own jQuery")、*构建您自己的 jQuery*，我们将研究如何使用一系列关键的 web 开发人员工具（包括 `Node.js`、`Grunt.js`、`Git` 和 `QUnit`）构建自定义版本的 jQuery。

[项目 8](08.html "Chapter 8. Infinite Scrolling with jQuery")、*无限滚动与 jQuery*一起，来看看另一个流行的用户界面特性——无限滚动。我们关注 jQuery 的 AJAX 功能，再次使用 JsRender，并查看方便的 `imagesLoaded` 插件。

[项目 9](09.html "Chapter 9. A jQuery Heat Map")*一个 jQuery 热图*，帮助我们构建一个 jQuery 驱动的热图。该项目有几个方面，包括在访问页面时捕获点击的代码，以及聚合并向站点管理员显示信息的管理控制台。

[项目 10](10.html "Chapter 10. A Sortable, Paged Table with Knockout.js")*一个带有 Knockout.js*的可排序分页表，向我们展示了如何使用 jQuery 和 MVVM framework `Knockout.js` 构建动态应用，使用户界面与数据保持同步。

# 这本书你需要什么

本书中涉及的一些项目只需使用浏览器和简单的文本编辑器即可完成。当然，一个完整的 IDE 总是能够让事情变得更简单，它具有代码完成、代码着色和可折叠块等特性。因此，建议在简单的文本编辑器上使用 IDE。

其他项目依赖于额外的 JavaScript 框架或社区构建的插件。有几个项目使用 Internet 上托管的第三方服务来使用数据。一个项目需要使用几个额外的高度专业化的应用。

如果需要额外的软件或脚本，或需要 API 访问，则在相关项目中讨论这些要求，并包括从何处获取所需代码或应用、如何安装它们以及如何充分使用它们以完成项目的信息。

# 这本书是给谁的

本书主要针对对 HTML、CSS 和 JavaScript 有一定知识和理解的前端开发人员。需要一些 jQuery 经验，但不是必需的。所有的代码，无论是 HTML、CSS 还是 JavaScript（包括 jQuery），都将被完整地讨论，以解释如何使用它来完成项目。

# 公约

在这本书中，你会发现几个标题经常出现。

为了明确说明如何完成程序或任务，我们使用：

## 任务简报

本节介绍了您将构建的内容，以及已完成项目的屏幕截图。

## 为什么太棒了？

本节解释了为什么这个项目很酷、独特、令人兴奋和有趣。它描述了该项目将给您带来的优势。

## 你的热门目标

本节介绍完成项目所需的主要任务。

*   任务 1

*   任务 2

*   任务 3

*   任务 4 等等

## 任务清单

本节介绍项目的所有先决条件，如需要下载的资源或库等。

## 任务 1

本节介绍您将执行的任务。

## 准备起飞

本节介绍在开始执行任务之前可能需要做的任何准备工作。

## 启动推进器

本节列出了完成任务所需的步骤。

## 目标完成-小型任务汇报

本节解释了上一节中执行的步骤如何使我们能够完成任务。本节是强制性的。

## 机密情报

本节中的额外信息与任务相关。

您还将发现许多文本样式，可以区分不同类型的信息。下面是这些风格的一些例子，并解释了它们的含义。

文本中的代码如下所示：“首先我们定义一个名为`correctPieces`的新变量，并将其值设置为`0`

代码块设置如下：

```js
<!DOCTYPE html>

<html lang="en">
  <head>
    <meta charset="utf-8" />
    <title></title>
    <link rel="stylesheet" href="css/common.css" />
  </head>
  <body>
    <script src="js/jquery-1.9.0.min.js"></script>
  </body>
</html>
```

两行独立的代码如下所示：

```js
<div data-role="header">
    <a href="bounty-hunter.html" data-icon="home" 
```

由于空间限制而溢出到下一行的代码将显示如下：

```js
        filter: "!)4k2jB7EKv1OvDDyMLKT2zyrACssKmSCXeX5DeyrzmOdRu8sC5L8d7X3ZpseW5o_nLvVAFfUSf"
```

当我们希望提请您注意代码块的特定部分时，相关行或项目以粗体显示：

```js
pieces.appendTo(imgContainer).draggable("destroy");

if (timer) {
 clearInterval(timer);
 timerDisplay.text("00:00:00");
}

timer = setInterval(updateTime, 1000);
currentTime.seconds = 0;
currentTime.minutes = 0;
currentTime.hours = 0;

pieces.draggable({
```

任何命令行输入或输出的编写方式如下：

```js
cd C:\\msysgit\\msysgit\\share\\msysGit

```

**新术语**和**重要词语**以粗体显示。例如，您在屏幕上、菜单或对话框中看到的文字出现在文本中，如下所示：“单击**下一个**按钮可将您移动到下一个屏幕”。

### 注

警告或重要注释显示在这样的框中。

### 提示

提示和技巧如下所示。

# 读者反馈

我们欢迎读者的反馈。让我们知道你对这本书的看法你喜欢或可能不喜欢什么。读者反馈对于我们开发您真正从中获益最多的标题非常重要。

要向我们发送一般反馈，只需向`<[feedback@packtpub.com](mailto:feedback@packtpub.com)>`发送电子邮件，并通过邮件主题提及书名即可。

如果您对某个主题有专业知识，并且您有兴趣撰写或贡献一本书，请参阅我们的作者指南，网址为[www.packtpub.com/authors](http://www.packtpub.com/authors)。

# 客户支持

既然您是一本 Packt 图书的骄傲拥有者，我们有很多东西可以帮助您从购买中获得最大收益。

## 下载示例代码

您可以下载您在[账户购买的所有 Packt 书籍的示例代码文件 http://www.packtpub.com](http://www.packtpub.com) 。如果您在其他地方购买了本书，您可以访问[http://www.packtpub.com/support](http://www.packtpub.com/support) 并注册，将文件直接通过电子邮件发送给您。

## 勘误表

虽然我们已尽一切努力确保内容的准确性，但错误确实会发生。如果您在我们的一本书中发现错误，可能是文本或代码中的错误，如果您能向我们报告，我们将不胜感激。通过这样做，您可以使其他读者免于沮丧，并帮助我们改进本书的后续版本。如果您发现任何错误，请访问[进行报告 http://www.packtpub.com/submit-errata](http://www.packtpub.com/submit-errata) ，选择您的书籍，点击**勘误表****提交****表单**链接，输入您勘误表的详细信息。一旦您的勘误表得到验证，您的提交将被接受，勘误表将上传到我们的网站上，或添加到该标题勘误表部分的任何现有勘误表列表中。通过从[中选择您的标题，可以查看任何现有勘误表 http://www.packtpub.com/support](http://www.packtpub.com/support) 。

## 盗版

在互联网上盗版版权材料是所有媒体的一个持续问题。在 Packt，我们非常重视版权和许可证的保护。如果您在互联网上发现我们作品的任何形式的非法复制品，请立即向我们提供地址或网站名称，以便我们采取补救措施。

请致电`<[copyright@packtpub.com](mailto:copyright@packtpub.com)>`与我们联系，并提供可疑盗版材料的链接。

我们感谢您在保护我们的作者方面的帮助，以及我们为您带来有价值内容的能力。

## 问题

如果您对本书的任何方面有疑问，请致电`<[questions@packtpub.com](mailto:questions@packtpub.com)>`与我们联系，我们将尽力解决。