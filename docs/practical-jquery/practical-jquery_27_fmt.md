# 11. 使用 jQuery 框架

jQuery 框架帮助你轻松构建网页。我们已经讨论了开发可复用代码片段和框架是如何成为代码可复用性的最佳范例。每个框架都有自己的解决问题的方式，在本章中，我们将探索多个框架，你将了解一些基于 jQuery 构建的流行框架，并获得一些常用且流行的方法的信息。在本章结束时，你将熟悉：

*   一些流行的框架
*   jQuery 中的组件
*   jQuery 用户界面（UI）和特性
*   jQuery Mobile 和特性

## JavaScript 与 jQuery 框架

框架是软件系统中一组可复用的组件、库或类集合。一般来说，框架迫使你通过使用一组特定的规则来实现解决方案。例如，不同的框架可能以不同的方式选择数据库或执行查询。如你所知，`jQuery` 是一组旨在简化 HTML 客户端脚本编写的 `JavaScript` 库。`jQuery` 是最常用的库之一。一个框架可以完成几件事，例如：

*   即使是初学者，也能更容易地使用复杂技术，因为你不需要了解框架的全部细节就可以开始。
*   它迫使开发团队遵守软件工程原则，这样应用程序更一致、有更少的错误，并且更灵活，前提是你选择了正确的框架。
*   它还允许用户只需少量信息即可进行测试和调试。

市场上存在一些不错的框架，但我们将重点放在几个基于 `jQuery` 或 `JavaScript` 构建的框架上。我们将讨论的第一个框架是 `Bootstrap`。

## Bootstrap

`Bootstrap` 是最流行的用于在 Web 上开发响应式、移动优先项目的 `HTML`、`CSS` 和 `JavaScript` 框架。`Bootstrap` 提供了三套不同的工具包，您可以根据业务需求选择使用。您可以按照 `Bootstrap` 文档中清晰的步骤轻松下载和配置 `Bootstrap`，文档位于 [`http://getbootstrap.com/getting-started/#download`](http://getbootstrap.com/getting-started/#download)。

`Bootstrap` 帮助您以更少的精力创建网页。`Bootstrap` 是一个用于 Web 开发的流畅、直观且功能强大的前端框架。它是基于 `jQuery` 构建的最佳框架之一，因此我们决定对其做一个概述。`Bootstrap` 配备了用于各种 Web 和用户界面组件的 `HTML`、`CSS` 和 `JavaScript`。

在讨论 `Bootstrap` 的一些重要方法之前，我们先回顾一下它的一些最大优势。首要也是最重要的一点是，它提供了一套免费的工具，用于创建灵活且响应式的网页布局。另一个优势是，通过使用 `Bootstrap` 数据 API，您无需编写一行 `JavaScript` 代码即可创建高级界面组件。

其他优势包括：

- 节省 Web 开发时间
- 响应式布局
- 易于使用
- 一致的设计
- 支持主流浏览器
- 开源

## 一些重要方法

在本节中，我们将演示 `Bootstrap` 中使用的几个重要方法。首先，我们将包含 `Bootstrap CSS` 和 `JavaScript`，如下所示：

```html
<!-- 最新编译和压缩的 CSS -->
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css">

<!-- 最新编译和压缩的 JavaScript -->
<script src="https://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/js/bootstrap.min.js"></script>
```

### 使用 Bootstrap 网格

`Bootstrap` 允许您创建一个网格，在页面上最多可添加 12 列。`Bootstrap` 中的网格系统本质上是响应式的，列可以根据屏幕尺寸重新排列，因此您无需担心它们在移动设备、平板或大屏幕上的显示效果。

`Bootstrap` 中的网格系统遵循以下规则：

- 对于固定宽度的布局，行应放置在 `.container` 内；如果使用全宽，则必须放置在 `.container-fluid` 内。
- 所有内容必须放置在列内，且只有列可以是行的直接子元素。
- `Bootstrap` 有一些预定义的类，例如 `.row` 和 `.col-sm-4`，用于制作网格布局。
- 网格列的创建基于总共可用的 12 列。例如，如果您需要两个等宽的列，您可以使用 `.col-sm-6`；对于三个等宽的列，则使用 `.col-sm-4`。

**注意**

此处未提及一些附加规则。您可以在 [`http://getbootstrap.com/examples/grid/`](http://getbootstrap.com/examples/grid/) 查看它们。

`Bootstrap` 网格系统有四个类：

- `xs`（用于手机）
- `sm`（用于平板电脑）
- `md`（用于桌面电脑）
- `lg`（用于更大的桌面电脑）

**注意**

在一行中添加超过 12 列对视口没有影响。此外，在考虑像 `sm` 或 `xs` 这样的网格类时，请注意，如果您希望在所有设备上提供相同的缩放视图，则必须使用 `xs`。

以下示例展示了两个不等宽列的布局网格：

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Bootstrap 示例</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet" href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
    <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/js/bootstrap.min.js"></script>
</head>
<body>
<div class="container-fluid">
    <h1>欢迎来到 Bootstrap 网格系统！</h1>
    <p>调整浏览器窗口大小以查看效果。</p>
    <div class="row">
        <div class="col-sm-4" style="background-color:orange;">显示 .col-sm-4</div>
        <div class="col-sm-8" style="background-color:lightblue;">显示 .col-sm-8</div>
    </div>
</div>
</body>
</html>
```

在图 11-1 中，您可以看到我们使用了一个具有两个不等宽列的布局——一个 25%，另一个 75%——分别通过使用 `class="col-sm-4"` 和 `class="col-sm-8"` 实现。

![A978-1-4842-0787-1_11_Fig1_HTML.jpg](img/A978-1-4842-0787-1_11_Fig1_HTML.jpg)

**图 11-1.** 我们示例网格的输出，具有不等宽的列

### 添加按钮和图标

在 `Bootstrap` 中添加按钮和图标非常简单。您可以对 `<a>`、`<button>` 或 `<input>` 元素使用按钮类。如果您想要一个大的浅蓝色按钮，您需要使用 `.btn-lg` 和 `.btn-info`。如果您想要一个小的绿色按钮，请使用 `.btn-sm` 和 `.btn-success`。

例如：

- 对于带有浅蓝色调的大按钮：

```html
<input type="button" class="btn btn-info btn-lg">提交</a>
```

- 对于带有绿色调的小按钮：

```html
<input type="button" class="btn btn-success btn-sm">提交</a>
```

关于添加图标，`Bootstrap` 提供了 Glyphicons 图标，您可以根据需要从 260 个图标中进行选择。要获取所有 `Bootstrap` Glyphicons 图标的列表，请访问 [`http://getbootstrap.com/components/#glyphicons-glyphs`](http://getbootstrap.com/components/#glyphicons-glyphs)。

**注意**

在`Bootstrap`中，特定的按钮默认与特定的颜色关联。例如，`btn-success`是绿色，`btn-info`是浅蓝色，`btn-danger`是红色，等等。如果您选择这样做，可以更改默认颜色。更多信息，请参见[`http://getbootstrap.com/components/#alerts`](http://getbootstrap.com/components/#alerts)。其中解释了警告颜色。

例如，如果您想添加一个搜索图标，您可以在`<span>`元素下使用`class="glyphicon glyphicon-search"`，如下所示：

```html
<span class="glyphicon glyphicon-search"></span>
```

要使用打印图标，您需要编写

```html
<span class="glyphicon glyphicon-print"></span>
```

## 使用 Bootstrap 添加导航栏

导航栏在任何网页中都很常见。它是页面顶部的导航标题。在Bootstrap中，你可以根据屏幕尺寸或特定需求来展开或折叠导航栏。要创建导航栏，你需要编写`<nav class="navbar navbar-default">`。如果你想创建一个固定在某个位置的导航栏，则需要使用`<nav class="navbar navbar-inverse navbar-fixed-top">`。

以下示例展示了Bootstrap中一个包含`container`的基本导航栏。

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <title>Bootstrap Case</title>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <link rel="stylesheet"
        href="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/css/bootstrap.min.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
    <script src="http://maxcdn.bootstrapcdn.com/bootstrap/3.3.4/js/bootstrap.min.js"></script>
</head>
<body>
<nav class="navbar navbar-default">
    <div class="container-fluid">
        <div class="navbar-header">
            <a class="navbar-brand" href="#">Practical jQuery</a>
        </div>
        <div>
            <ul class="nav navbar-nav">
                <li class="active"><a href="#">主页</a></li>
                <li><a href="#">Apress</a></li>
                <li><a href="#">Springer</a></li>
            </ul>
        </div>
    </div>
</nav>
<div class="container">
    <div class="jumbotron">
        <h1>实用 jQuery！</h1>
        <p>此处可放置一些文本...</p>
        <a href="#" class="btn btn-info btn-lg"><span class="glyphicon glyphicon-search"></span> 搜索</a>
    </div>
    <div class="clearfix visible-lg"></div>
</div>
</body>
</html>
```

## AngularJS

在介绍AngularJS的基础知识之前，你应该明白它与jQuery无关。AngularJS是一个JavaScript框架，此处介绍是为了让那些有兴趣了解该框架基础的读者阅读。其他读者可以跳过此主题，因为它与本书中涵盖的其他内容没有任何联系。

AngularJS是一个用JavaScript编写的JavaScript框架。它是一个结构化框架，适用于制作动态Web应用和SPA（单页应用）。AngularJS通过指令（有时也称为`ng`指令）扩展了HTML属性，并使用表达式将数据绑定到HTML。

要使用AngularJS，你必须具备HTML、CSS和JavaScript的基础知识。AngularJS由Google支持，于2009年开发并于2010年发布。它易于学习且充满乐趣。

要开始使用AngularJS，你需要使用`script`标签将该文件添加到网页中：

```html
<script src="http://ajax.googleapis.com/ajax/libs/angularjs/1.3.14/angular.min.js"></script>
```

有几个概念你必须理解，虽然它们不仅限于下面解释的这些。

- **指令**：它通过自定义属性和元素扩展HTML。指令是DOM元素上的标记，例如属性、元素名或CSS类，它们告诉AngularJS的HTML编译器将指定的行为附加到该DOM或其子元素上。AngularJS中有一套指令集，包括`ngBind`、`ngModel`和`ngClass`。

- **表达式**：它从作用域中访问变量和函数。模板中的表达式类似于一个JavaScript代码片段，允许读写变量。与JavaScript一样，AngularJS也为表达式可访问的变量提供了一个作用域。

> **注意**：表达式中的变量不是全局的。它有一个作用域。

- **数据绑定**：它在模型和视图之间同步数据。例如，如果我们在标题中使用`ng-bind`指令，它会在将CSS文件包含到`<head>`中之前，以及将JavaScript文件包含在结束的`</body>`标签之前，使页面的标题与我们的模型保持同步。

还有更多概念，我们建议你从[`https://docs.angularjs.org/guide/concepts`](https://docs.angularjs.org/guide/concepts)了解更多相关信息。

现在你对AngularJS有了一些了解。别担心；随着你亲手实践代码，你会学到更多。所以，以下是我们的第一个AngularJS示例：

```html
<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/angularjs/1.0.7/angular.min.js"></script>

<div ng-app>
在框中输入你的名字：
<input type="text" ng-model="sometext" />
<h1>你好 {{ sometext }}！</h1>
</div>
```

如果你运行并在此框中输入一些文本，你会看到`你好`后面的值如何变化。我们没有编写一行JavaScript代码，而代码完美运行！你可能已经注意到我们在HTML文档中放入了一些标签。让我们逐步讨论代码。

你首先看到的是标签内的属性`ng-app`，它告诉AngularJS在该页面中保持激活状态。因此，无论何时你想在网页的特定位置启用AngularJS，都必须为`<div>`元素或其他标签定义`ng-app`属性。

然后我们在文本框中定义`ng-model`为`ng-model="somevalue"`；`ng-model`将文本框的状态与一个模型值绑定；我们定义了一个模型`somevalue`。该模型值与文本框的值绑定，AngularJS会自动显示文本。

下面是另一个示例，展示了如何从头开始构建一个AngularJS应用：

```html
<!DOCTYPE html>
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.2.5/angular.min.js"></script>
</head>
<body ng-app="apressApp">
<div ng-controller="MyController" >
<h2>你好 `{{welcome.title}}`</h2>
```

# AngularJS 与 jQuery UI 示例解析

```html
</div>

<script>
var app = angular.module("apressApp", [])

app.controller("MyController", function($scope) {
  $scope.welcome = {};
  $scope.welcome.title = "欢迎各位读者！";
});
</script>

</body>

</html>
```

现在我们来详细看看这个例子。首先，为了使用 AngularJS，我们需要在 HTML 页面中包含 AngularJS 文件。之后，我们需要指定页面的哪一部分包含 AngularJS 应用，这可以通过在根元素上添加 `ng-app` 来实现。在前面的例子中，我们将其添加到了 `body` 元素 `ng-app="apressApp"` 上。这告诉 AngularJS 所有控制器函数都必须添加到 `apressApp` 模块中。在 `body` 部分之后，我们有一个包含 `ng-controller` 属性的 `div` 元素，其值为 `MyController`。这意味着视图使用的控制器函数名为 `MyController`。

视图的 HTML 部分是

```html
<h2>Hello {{welcome.title}}</h2>
```

如果你注意到了，除了表达式部分 `{{welcome.title}}` 之外，这是一个普通的 HTML。这告诉 AngularJS 将名为 `welcome.title` 的模型值插入到 HTML 的对应位置。

最后，我们有一个接受单一参数的控制器。我们将其称为 `$scope` 参数。`$scope` 参数是控制器函数及其视图要使用的模型对象。控制器函数可以向模型对象中插入数据和函数。

继续看 `script` 部分，我们调用了一个函数 `angular.module()`。同时，我们传递了参数 `apressApp`，这与根元素的 `ng-app` 属性中指定的名称相匹配。这样，AngularJS 就知道了哪个控制器函数注册到了 `apressApp` 模块中。

> **注意：** `angular` 对象是由 AngularJS 的 JavaScript 代码创建的全局对象，该代码包含在页面的开头。

关于 AngularJS 需要学习的东西还有很多，我们建议你通过官方文档 [`docs.angularjs.org/tutorial`](https://docs.angularjs.org/tutorial) 来获取更多信息。

## jQuery 中的组件

世界上的万事万物都有其存在的目的，组件也是如此。引用对象管理组织 UML 规范，维基百科的“组件 (UML)”文章 ([`en.wikipedia.org/wiki/Component_(UML)`](http://en.wikipedia.org/wiki/Component_(UML))) 指出：

> 在统一建模语言中，组件“代表系统的一个模块化部分，它封装了其内容，并且其表现形式在其环境中是可替换的。组件通过提供和所需的接口来定义其行为。”

jQuery 拥有丰富的 UI 组件，其中有许多优秀的组件值得探索。我们将重点介绍一个简单的组件，它能够以类似 Adobe Photoshop 的方式选择颜色。

要使用这个颜色选择器组件，你首先需要下载源代码。可以从 [www.eyecon.ro/colorpicker/#download](http://www.eyecon.ro/colorpicker/#download) 下载。

除此之外，你还需要将 JavaScript 和 CSS 文件附加到你的文档中，并按如下方式编辑其路径：

```html
<link rel="stylesheet" media="screen" type="text/css" href="css/colorpicker.css" />
<script type="text/javascript" src="js/colorpicker.js"></script>
```

这样就可以了。现在你可以调用代码了。你只需要以 jQuery 的方式选择元素并调用插件，如下所示：

```javascript
$('input').ColorPicker(options);
```

现在让我们看看可能的选项值。

*   `eventName`：类型为字符串，你可以提供任何你想要触发颜色选择器的事件名称。默认事件是点击。

*   `Color`：可以接受字符串或哈希值。默认颜色是 `ff0000`。

*   其他一些选项值可能包括 `flat`、`livePreview`、`onShow`、`onBeforeShow`、`onHide`、`onChange`、`onSubmit`。

例如，如果你想设置一个新颜色，可以使用以下代码：

```javascript
$('input').ColorPickerSetColor(colorname);
```

图 11-2 展示了颜色选择器。

![A978-1-4842-0787-1_11_Fig2_HTML.jpg](img/A978-1-4842-0787-1_11_Fig2_HTML.jpg)

*图 11-2. 默认模式下的颜色选择器*

> **注意：** 前面显示的所有参数都是可选的。

## jQuery UI

在我们深入探讨 jQuery UI 的特性之前，我们需要知道 jQuery UI 是什么。jQuery UI 是 UI 开发人员和设计人员的绝佳工具，它是一个有组织的集合，包含用户界面交互、效果、小部件和主题，并且构建在 jQuery JavaScript 库之上。jQuery UI 提供了一个强大的主题引擎，其中 UI 代表用户界面，jQuery 库为你的网站提供了大量 UI 增强功能。

主题方面有两种选择：你可以下载一个已有的主题并进行自定义，或者，正如专家建议的那样，从头开始创建一个主题。从头开始创建主题不会产生浪费或未使用的功能，因为你是出于特定目的自行创建的。对于那些对主题更感兴趣的读者，请查看 jQuery UI ThemeRoller：[`jqueryui.com/themeroller/`](http://jqueryui.com/themeroller/)。它允许你选择不同的颜色、字体、阴影等，以适配你的网页。你可以从 ThemeRoller 画廊中选择主题，并根据你的需求进行自定义。

在从头开始创建主题之前，你必须了解 jQuery UI 主题的结构。从 jQuery 资源下载一个主题，以熟悉文件夹的结构。它们包含 CSS、JS 和一个开发包。开发包中包含一个名为 `themes` 的文件夹，jQuery UI 主题就存放在这里。你可以重命名主题文件夹，并让它包含一个 CSS 文件，该文件整合了所有组件或小部件的 CSS 标记。现在你可以根据需求开始自定义样式了。

除了主题功能之外，jQuery UI 还是一个丰富的预置函数库，这些函数易于使用。它们被分为用户交互、小部件和效果三类。我们将从每个类别中挑选几个示例，并详细探讨它们。

## 使用 jQuery UI 实现拖放功能

jQuery UI 为任何 DOM 元素提供了拖放功能。让我们看一些示例，了解如何使元素可拖拽和可放置。

使元素可拖拽，即可通过鼠标移动它。通过对任意 DOM 元素启用 `draggable` 功能，我们可以通过鼠标单击并拖动来移动该对象。

**注意：**

`draggable` 微件有三个依赖项：UI 核心、Widget 工厂和鼠标交互。

以下是代码示例：

```html
<!-- HTML -->
<script src="http://code.jquery.com/jquery-1.10.2.js"></script>
<script src="http://code.jquery.com/ui/1.11.4/jquery-ui.js"></script>

<div id="apress-drag">
    <p>用鼠标拖拽我。</p>
</div>
```

```css
/* CSS */
<style>
#apress-drag p {
    width: 200px;
    padding: 0.5em;
    background-color: rgba(0,0,0,.5);
    border-radius: 50%;
    padding: 18% 0;
    text-align: center;
    color: #fff;
}
</style>
```

```javascript
/* jQuery */
<script>
$(function() {
    $( "#apress-drag" ).draggable();
});
</script>
```

**注意：**

你可以在 [`http://jsfiddle.net/mukund002/7ojoy3eh/`](http://jsfiddle.net/mukund002/7ojoy3eh/) 查看效果。

使一个元素可放置，可以创建一个可拖拽元素的目标。`drop` 函数能使任何 DOM 元素成为可放置目标。

以下是另一个示例代码：

```markdown
# jQuery UI 交互组件

## 拖放功能

```html
<!-- HTML -->
<script src="http://code.jquery.com/jquery-1.10.2.js"></script>
<script src="http://code.jquery.com/ui/1.11.4/jquery-ui.js"></script>

<div id="apress-drag">
    <p>将我拖拽到目标区域</p>
</div>

<div id="apress-drop">
    <p>放到这里</p>
</div>
```

```css
/* CSS */
<style>
#apress-drag p {
    width: 150px;
    padding: 0.5em;
    background-color: rgba(0,0,0,.5);
    padding:10% 0;
    text-align:center;
    color:#fff;
}
#apress-drop p {
    width: 300px;
    padding: 0.5em;
    background-color: rgba(0,0,0,.5);
    padding:15% 0;
    text-align:center;
    color:#fff;
}
</style>
```

```javascript
/* jQuery */
<script>
$(function() {
    $( "#apress-drag" ).draggable();
    $( "#apress-drop" ).droppable({
        drop: function( event, ui ) {
            $( this )
                .addClass( "ui-state-highlight" )
                .find( "p" )
                .html( "你把我放下了！" );
        }
    });
});
</script>
```

图 11-3 显示了元素被拖放前的 HTML 输出。

![A978-1-4842-0787-1_11_Fig3_HTML.jpg](img/A978-1-4842-0787-1_11_Fig3_HTML.jpg)

`图 11-3.` 元素放置前的 HTML 显示

一旦你将元素拖拽到另一个 `div`，它会触发 `drop` 函数，该函数在可接受的拖拽元素被放到放置目标上时被触发。

在上面的代码中，我们可以看到我们通过指定 `drop` 回调来初始化了 `droppable`。

```javascript
$( "#apress-drop" ).droppable({
    drop: function( event, ui ) {
        // 代码写在这里...
    }
});
```

图 11-4 显示了 `drop` 操作的结果。

![A978-1-4842-0787-1_11_Fig4_HTML.jpg](img/A978-1-4842-0787-1_11_Fig4_HTML.jpg)

`图 11-4.` Drop 操作的执行

**注意：**

你可以在 [`http://jsfiddle.net/mukund002/for1eax7/`](http://jsfiddle.net/mukund002/for1eax7/) 查看输出结果。

接下来要介绍的 UI 微件部分是折叠面板、自动完成和日期选择器。由于我们已在前面章节中介绍过折叠面板，我们将在此处讨论自动完成和日期选择器。

## 自动完成

自动完成功能使用户在键入时能够快速查找并预填充值列表中的结果，从而提升用户体验。它会提供建议，例如，如果你输入 `JA`，它会提供诸如 Java、JavaScript 等建议。

任何可以接收输入的字段（如 `<input>` 元素、`<select>` 元素或 `<textarea>` 元素）都可以转换为自动完成控件。

让我们看一个示例代码。

```html
<!-- HTML -->
<div class="ui-widget">
    <label for="name">搜索姓名：</label>
    <input id="name">
</div>
```

```javascript
/* jQuery */
$(function() {
    var availableNames = [
        "Aalia", "Arun","Ankur","Brandon","Celia",
        "Citu","Durien","Enthony","Fummi","Gary",
        "Hamir","Javed","Jahid","Priyansh","Priyanshu",
        "Rohit","Sambit","Sameer"
    ];
    $( "#name" ).autocomplete({
        source: availableNames
    });
});
```

图 11-5 展示了自动完成功能的实际效果。

![A978-1-4842-0787-1_11_Fig5_HTML.jpg](img/A978-1-4842-0787-1_11_Fig5_HTML.jpg)

`图 11-5.` 自动完成功能的输出

**注意：**

你也可以在 [`http://jsfiddle.net/mukund002/3wc5atcr/`](http://jsfiddle.net/mukund002/3wc5atcr/) 查看结果。

你是否注意到它是如何工作的？这很简单，尽管需要一点解释。我们传入了 `selector.autocomplete`，并在其中指定了 `source`。在我们的例子中，我们使用了一个简单的数组作为源，但你可以使用不同的源。

`source` 可以有以下三种类型：数组、字符串或函数（对象请求，函数响应 [对象数据]）。

-   **数组**：数组是一种特殊的变量，可以同时保存多个值。例如，如果你有一个书籍列表，将所有书籍存储在一个变量中，看起来像这样：`var books = new Array("Practical jQuery", "PHPStorm Cookbook", "Guide to PMP");` 它可用于本地数据，以及当要搜索的数据量较少时。支持两种数组格式：

    -   包含字符串的数组，例如 `["Ankur","Mukund"]`

    -   包含具有 `label` 和 `value` 属性的对象的数组，例如 `[ { label: "输入姓名", value: "Madhav" }, ... ]`

-   **字符串**：字符串是一个不可变对象，可以包含零个、一个或多个字符。当你在源中使用字符串时，自动完成插件期望该字符串指向一个返回 JSON 数据的 URL 资源。自动完成插件会添加一个带有 `term` 字段的查询字符串，服务器端脚本应使用该字段来过滤结果。

    例如，如果 `source` 选项设置为 `"http://apress.com"`，并且用户键入 `jQuery`，则会向 `http://apress.com?term=jquery` 发起一个 `GET` 请求。

-   **函数**：最后一个源是回调函数，可用于将任何数据源连接到自动完成功能。回调函数接收两个参数：

    -   一个 `request` 对象，具有一个 `term` 属性，该属性引用文本输入中的当前值。例如，如果用户在某个城市字段中输入 `"Del"`，则自动完成的 `term` 将等于 `"Del"`。

    -   一个 `response` 回调函数，它期望一个参数：要提供给用户的数据。这些数据应根据提供的 `term` 进行过滤，并且可以是之前为简单本地数据描述的任何格式。

    在本地过滤数据时，你可以使用内置的 `$.ui.autocomplete.escapeRegex` 函数。它接受一个字符串参数，并转义所有正则表达式字符，使结果可以安全地传递给新的 `RegExp()`。

**警告：**

当提供自定义的源回调来处理请求期间的错误时，即使遇到错误，你也必须始终调用 `response` 回调。这是为了确保微件始终保持正确的状态。

## 日期选择器

`Datepicker` 用于从日历中选择日期。jQuery UI 的 `Datepicker` 是高度可配置的插件之一，几乎可以针对任何业务需求进行定制。您可以自定义日期格式或语言、限制日期范围以及添加图标。

以下是一个代码示例：
```

```markdown
# jQuery UI Datepicker

```html
//HTML
<script src="http://code.jquery.com/jquery-1.10.2.js"></script>
<script src="http://code.jquery.com/ui/1.11.4/jquery-ui.js"></script>

<p>选择日期：<input type="text" id="datepicker"></p>

//jQuery
<script>
$(function() {
    $( "#datepicker" ).datepicker();
});
</script>
```

图 11-6 展示了 `datepicker`。

![A978-1-4842-0787-1_11_Fig6_HTML.jpg](img/A978-1-4842-0787-1_11_Fig6_HTML.jpg)

**图 11-6.** `datepicker` 的输出

默认情况下，`datepicker` 日历在一个小型浮层中打开。若想使用内联日历，只需将其附加到 `<div>` 或 `<span>` 元素中即可。

若要更改所有日期选择器的默认选项，您需要使用：

`$.datepicker.setDefaults( options )`

这里，`options` 用于更改实例的选项。若要将日期格式化为指定格式的字符串值，您需要编写：

`$.datepicker.formatDate( format, date, options )`

> **注意：** 有关 `Datepicker` 的更多详细信息，请访问 [`http://api.jqueryui.com/datepicker/`](http://api.jqueryui.com/datepicker/)。

## jQuery Mobile

随着智能手机、平板电脑和其他手持设备的普及，您的业务迫切需要构建一个触控友好、响应式的网站，而 jQuery Mobile 正是为此而生的。jQuery Mobile 是一个基于 HTML5 的用户界面系统，旨在构建可在智能手机、平板电脑和桌面设备上访问的响应式网站和应用。它秉承了 jQuery“写得更少，做得更多”的理念。

jQuery Mobile 框架使用渐进增强来提升用户体验，例如触控友好的输入表单以及简单高效的页面加载。在深入了解 jQuery Mobile 的特性之前，我们先探讨一些使用它的理由。

- **广泛支持的平台：** jQuery Mobile 支持所有主流设备，例如台式机、平板电脑、智能手机或其他手持设备。由于采用了渐进增强，这些设备大多拥有增强的、带有 Ajax 动画的页面过渡效果。

- **触控友好的表单输入和 UI 小部件：** jQuery Mobile 可帮助您提供完整的用户体验。它拥有大而厚实的触控目标，方便手指操作。它们支持手指友好的表单输入和 UI 小部件。

- **响应式网页设计：** 您可以在 jQuery Mobile 之上开发响应式网站，因为它是一个移动优先的框架。并且在 jQuery Mobile 1.3 版本中，更多的重点放在了响应式网页设计特性上。随着手持设备使用量的增加，拥有天生具备响应式特性的网站已是势在必行。

### jQuery Mobile 的一些酷炫功能

jQuery Mobile 功能丰富，是一个移动优先的框架，尽管它并非仅限于移动端。jQuery Mobile 的主要特性包括：

- 响应式网页设计（RWD）

- Ajax 驱动的导航系统

- 强大且统一的 UI 小部件

- 更广泛的浏览器和操作系统支持

- 用于创建自定义构建的模块化架构

- 体积小巧

除了列出的这些之外，还有更多特性，但让我们逐一深入探讨这些要点。

#### 响应式网页设计

响应式网页设计始于一个 `media` 查询类。媒体查询由一个媒体类型和至少一个表达式组成，该表达式通过使用诸如宽度、高度、颜色和字体等媒体特性来限制样式表的作用范围。CSS3 中新增的媒体查询有助于针对不同设备调整内容的呈现。在处理响应式网页设计时，它们非常有用。您需要定义最小/最大宽度断点，例如 `min-width:40rem` 和 `max-width:60rem`。

以下示例代码展示了基本的媒体查询类：

```css
@media screen and (max-width:40em) {

    h1{

font-size:2.44444rem;

    }

}

@media screen and (min-width: 40.063em) and (max-width: 64em) {

    h1{

        font-size:2.05556rem;

    }

}

@media screen and (min-width: 64.063em) and (max-width: 120em) {

    h1{

        font-size:1.5rem;

    }

}

@media screen and (min-width: 120.063em) {

    h1{

        font-size:1.27778rem;

    }

}

/* 横向模式 */

@media screen and (orientation: landscape) {

    h1{

        font-size:1.1rem;

    }

}

/* 纵向模式 */

@media screen and (orientation: portrait) {

    h1{

        font-size:1rem;

    }

}
```

jQuery Mobile 中的宽度断点是通过 `$.mobile.addResolutionBreakpoints` 函数添加的，该函数接受单个数字或一个数字数组，这些数字将在适用时被添加到最小/最大断点中。例如：

```javascript
// 为 800 像素宽度添加 min/max 类
$.mobile.addResolutionBreakpoints(800);

// 为 800 和 1200 像素宽度添加 min/max 类
$.mobile.addResolutionBreakpoints([800, 1200]);
```

您还可以测试某个 CSS 媒体查询是否适用。您需要调用 `$.mobile.media()` 并传入一个媒体类型或查询。如果浏览器支持，该函数返回 `true`；否则返回 `false`。

```javascript
// 测试屏幕媒体类型
$.mobile.media("screen");

// 测试 max-width 媒体查询
$.mobile.media("screen and (max-width: 1200px)")
```

> **提示：** 我们建议使用 CSS3 编写媒体查询，并且在定义最小/最大宽度断点时，使用 `em` 或 `rem` 而不是 `px`。

### Ajax 导航系统

我们首先讨论 jQuery Mobile 的导航模型。jQuery Mobile 中的一个页面通常由一个 `<div>` 元素组成，其 `data-role` 属性设置为 `page`，该元素内部包含扮演页眉、内容和页脚角色的 `<div>` 元素，每个元素都包含常见的标记、表单和自定义的 jQuery Mobile 小部件。

在加载页面时，首先会发出一个 HTTP 请求，然后后续页面会被请求并插入到页面的 DOM 中。因此，DOM 可能同时拥有多个“页面”，并且可以通过 `data-url` 属性重新访问它们。使用 jQuery Mobile 导航的主要优势在于，它允许您预取那些可能被访问的静态页面。

#### Ajax 和哈希驱动的页面导航

jQuery Mobile 创建的哈希值是相对于 URL 的完整路径。如果您想获取一个不带哈希的 URL，必须从 URL 中移除 `#`。例如，如果您的地址栏中有 `#about.html`，通过移除 `#`，页面将会刷新。jQuery Mobile 中的所有导航都基于对 `location.hash` 的更改和更新，无论该页面是否已在 DOM 中，还是通过 Ajax 自动加载。

当页面被加载时，`hashchange` 事件处理程序会将 `location.hash` 发送给 `$mobile.changePage()` 函数，该函数进而加载或显示引用的页面。一旦引用的页面进入 DOM，`$mobile.changePage()` 会在当前活动页面和新页面之间应用过渡效果。当涉及到新页面时，会添加活动类（使其变为活动的任何类），并移除前一个页面的活动类。

例如，以下代码启用了一个带有 `slideup` 过渡效果跳转到“联系我们”页面的功能：

```javascript
$.mobile.changePage( "contact/us.html", { transition: "slideup"} );
```

以下代码使用来自 ID 为 `apress` 的表单数据，过渡到搜索结果页面：
```

```markdown
```javascript
$.mobile.changePage( "searchresults.php", {
    type: "post",
    data: $("form#apress").serialize()
});
```

> **注意：** `$.mobile.changePage()` 函数包含了查找要过渡到和要过渡自的页面所需的全部逻辑，以及如何处理各种响应情况（例如页面未找到）的逻辑，处理方式包括使用 URL、类型（`get` 或 `post`）并根据 ID 搜索记录。

### jQuery Mobile 中的弹出框

当您想要显示文本、照片、菜单或其他内容时，弹出框非常有用。它们看起来类似于对话框。由于对话框在 jQuery Mobile 1.4 版本中已弃用，并可能在下一版本中移除，因此本书将不涉及对话框。

创建弹出框非常简单。您需要将 `data-role="popup"` 添加到弹出框内的 `<div>` 元素中。之后，您必须创建一个带有 `href` 的链接，并设置该 `div` 的 ID。然后，在 `div` 内部插入您想要显示的内容。

让我们看一个示例。

```html
<!DOCTYPE html>
<html>
<head>
<meta name="viewport" content="width=device-width, initial-scale=1">
<link rel="stylesheet" href="http://code.jquery.com/mobile/1.4.5/jquery.mobile-1.4.5.min.css">
<script src="http://code.jquery.com/jquery-1.11.2.min.js"></script>
<script src="http://code.jquery.com/mobile/1.4.5/jquery.mobile-1.4.5.min.js"></script>
</head>
<body>
<div data-role="page">
    <div data-role="header">
        <h1>欢迎使用弹出框</h1>
    </div>
    <div data-role="main" class="ui-content">
        <a href="#Popup" data-rel="popup" data-transition="slideup" data-overlay-theme="a" class="ui-btn ui-btn-inline ui-corner-all">点击打开弹出框</a>
        <div data-role="popup" id="Popup">
            <p>弹出框与对话框相似，两者都会覆盖页面的一部分。当您想要显示小段文本、照片、地图或其他内容时，弹出框非常有用。</p>
        </div>
    </div>
    <div data-role="footer">
        <h1>@2015. 版权所有，Apress 保留所有权利</h1>
    </div>
</div>
</body>
</html>
```

在上面的代码中，您可以看到我们使用了 `data-rel="popup"`，这表示要显示弹出框。为了找到这个弹出框，我们使用了 `id="Popup"`。默认情况下，弹出框没有任何过渡效果，因此如果您想要过渡效果，必须指定 `data-transition="somevalue"`。在上面的示例中，我们使用了 `data-transition="slideup"`，但您也可以使用其他值，例如 `fade` 或 `slidedown`。

另外，您可以看到，为了给弹出框对话框添加页眉和页脚部分，我们使用了 `data-role="header"` 和 `data-role="footer"`。

这是一个展示菜单导航的示例代码：

```html
<a href="#menu" data-rel="popup" data-role="button">Apress 菜单</a>
<div data-role="popup" id="menu" data-theme="a">
    <ul data-role="listview" data-theme="c" data-inset="true">
        <li data-role="divider" data-theme="a">首页</li>
        <li><a href="#">Apress 访问</a></li>
        <li><a href="#">访问图书馆</a><span class="ui-li-count">12</span></a></li>
    </ul>
</div>
```

在上面的代码中，我们没有包含 jQuery 库。您需要包含它才能运行代码。图 11-7 显示了结果。

![A978-1-4842-0787-1_11_Fig7_HTML.jpg](img/A978-1-4842-0787-1_11_Fig7_HTML.jpg)

**图 11-7.** 代码执行结果

### 本章小结

在本章中，您了解了 Bootstrap 和 AngularJS 的基础知识以及代码可重用性和可维护性的强大之处。您还发现了 jQuery UI 和小部件的强大功能。本章还重点介绍了 jQuery Mobile。在下一章中，我们将探讨一些有趣的主题，包括 QUnit、使用 QUnit 测试您的 jQuery 代码、重构代码以及可测试性。

**脚注**

[1] 对象管理组织，“OMG 统一建模语言（OMG UML），超结构，V2.1.2，” [`www.omg.org/spec/UML/2.1.2/Superstructure/PDF`](http://www.omg.org/spec/UML/2.1.2/Superstructure/PDF)，2007 年。
```