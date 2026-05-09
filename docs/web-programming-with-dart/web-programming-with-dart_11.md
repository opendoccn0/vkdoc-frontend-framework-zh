# 第 7 部分：Dart 的 Future

### 29. 实现设计模式与创建 Web 组件

Web 组件是当前的最新趋势，它们是非常有趣的资源，因为它们将 Web 开发“提升到了新的水平”。它们使我们能够以更自然、更连贯的方式使用 MVC 模式（Model-View-Controller），并允许我们封装和重用功能。

在本章中，我们将了解什么是 Web 组件，什么是影子 DOM（Shadow DOM），以及如何使用影子 DOM 创建 Web 组件。然后，我们将了解如何借助 `Polymer.dart` 库在 Dart 中使用这些功能。我们还将开发一个完整的示例，以展示 Web 组件的强大功能以及如何在 Dart 中使用它们。

#### Web 组件

如果您以前使用过 .NET 或 Java 进行开发，那么您会知道，从应用程序中取出某些部分或特定组件，然后在另一个应用程序中重用它们，或者甚至通过借用现有组件来创建新组件是非常容易的。使用 Web 组件，您可以在 Web 开发中做完全相同的事情。您可以创建一个拥有其样式和特定行为的组件，然后将所有内容打包，就可以轻松地在您的应用程序中使用此组件。这要归功于 HTML 在其最新版本中提供的新可能性，包括：

-   DOM 变化观察者。指示 DOM 元素变化的观察者。
-   指针事件。在所有现有平台上以相同方式处理鼠标和触摸设备。
-   影子 DOM。在元素内封装结构和样式。
-   自定义元素。定义您自己的 HTML5 元素。这些自定义元素的名称中使用了连字符，作为一种命名空间的方式，并将其与标准 HTML 元素区分开。根据 W3C 规范，名称中的连字符是必需的。
-   HTML 导入。一种打包元素的方式。这些包可以包含 HTML、CSS 和 JavaScript。
-   模型驱动视图（MDV）。支持将界面、逻辑和数据绑定直接绑定到 HTML 中。
-   Web 动画。一个用于统一不同 Web 动画技术的 API。

感谢 `Polymer.dart` 库，我们现在就可以在 Dart 中使用所有这些新特性。下面，我们将向您展示一个创建和使用 `Polymer.dart` 的示例，它是一个用于在 Dart 中处理 Web 组件的框架。

##### Polymer.dart

`Polymer.dart` 包含了 Polymer 库（ [`www.polymer-project.org/`](http://www.polymer-project.org/) ），因此您可以使用所有这些最新的 Web 技术从 Dart 创建自己的 HTML 组件。您可以创建新的 Web 组件，像使用标准 HTML 标签一样在您的 Web 应用程序中使用它们。下面您可以看到一个自定义 Web 组件的示例。

`<user-login></user-login>`

通过这个简单的标签，您就可以显示用户登录 Web 组件及其自定义样式、HTML 结构和行为。这个标签将在一个包中包含 HTML、CSS 和 Dart 代码。如果您曾在复杂的 Web 项目中工作过，并且需要引入任何框架、JavaScript 库内容，甚至来自另一个项目的任何样式表，那么就会出现一个大问题：名称冲突。例如，您的项目 CSS 中的定义可能与您添加到项目中的任何库的 CSS 同名。这里有一个解决方案：我们有 Web 组件来解决这个问题，并让我们享受更多好处，包括：

-   封装
-   重用
-   数据绑定

您可以封装特定项目的结构、样式和行为。同时，您可以在其他 HTML 文档中重用此元素，并且可以将图形元素表示与业务逻辑分离，但数据却完美地连接起来，在两者之间流动。这意味着，界面中的更改会反映在数据模型中，反之亦然。

Polymer 使用了我们本章前面讨论过的许多 Web 技术：DOM 变化观察者、HTML 导入、模型驱动视图、自定义元素，尤其是影子 DOM，可以让您轻松地从 Dart 创建新的 Web 组件。该技术允许您将组件与其他组件隔离，以避免名称冲突，并封装其结构、样式和行为。



##### 什么是 Shadow DOM？

之前我们提到过，`Shadow DOM` 是用于创建 Web 组件的新 HTML 技术之一，但 `Shadow DOM` 具体是什么意思呢？`Shadow DOM` 指的是 Web 浏览器在渲染文档中创建并包含一个新 DOM 树节点的能力，这个节点不在主 DOM 树中，而是作为一种子树存在。使用 `Shadow DOM` 创建的新元素被称为 `Shadow Host`，而这个新元素用于承载其余部分的主节点被称为 `Shadow Root`。

理论够了，我们来看一下 `Shadow DOM` 的实际应用，以谷歌浏览器为例。如果你的浏览器指向 [`http://jsfiddle.net/`](http://jsfiddle.net/)，就能看到屏幕被分成四个区域，你可以在其中创建 HTML、CSS、JavaScript，并看到所有这些代码的结果。对于小型的测试脚本或 CSS 样式来说，这是一个很好的工具，我们将在接下来的示例中使用它。

创建一个 `type="date"` 的 HTML5 日历输入元素（如图 29-1 所示），然后点击左上角的“运行”按钮。

![A978-1-4842-0556-3_29_Fig1_HTML.jpg](img/A978-1-4842-0556-3_29_Fig1_HTML.jpg)

图 29-1. 在 `jsfiddle.net` 中运行的日期输入元素

在我们的示例中，我们添加了一个日期作为默认值，因此结果面板中会出现一个设置了日期的输入框。如果你点击输入框，就会出现一个日历供你修改日期。在日历中（如图 29-2 所示），你可以在日、周、月、年之间导航。这使得日期选择对用户来说更加方便。

![A978-1-4842-0556-3_29_Fig2_HTML.jpg](img/A978-1-4842-0556-3_29_Fig2_HTML.jpg)

图 29-2. 日历视图

我们创建了一个标准的 HTML 输入元素，但谷歌浏览器在你需要选择日期时显示了这个很棒的日历。这种“魔法”就是 `Shadow DOM` 的作用。浏览器检测到我们创建了一个日期输入元素，并自动加载了日历。

> **注意：** 我们在示例中使用谷歌浏览器，因为目前并非所有浏览器都支持此功能。

将鼠标悬停在 `jsfiddle.net` 中创建的元素上，右键点击，然后选择“检查元素”，如图 29-3 所示。

![A978-1-4842-0556-3_29_Fig3_HTML.jpg](img/A978-1-4842-0556-3_29_Fig3_HTML.jpg)

图 29-3. 使用谷歌浏览器开发者工具检查元素

谷歌浏览器中会出现特殊面板，显示渲染的文档和日历元素信息（图 29-4）。

![A978-1-4842-0556-3_29_Fig4_HTML.jpg](img/A978-1-4842-0556-3_29_Fig4_HTML.jpg)

图 29-4. 谷歌浏览器开发者工具中的 Shadow DOM

点击右上角的齿轮图标。会出现一个新窗口。勾选“元素 ➤ 显示 Shadow DOM”复选框（图 29-5）。

![A978-1-4842-0556-3_29_Fig5_HTML.jpg](img/A978-1-4842-0556-3_29_Fig5_HTML.jpg)

图 29-5. 在谷歌浏览器开发者工具中勾选“显示 Shadow DOM”

一旦在谷歌浏览器开发者工具中激活此选项，当你检查我们的日期输入元素时，你会看到新的选项（图 29-6）。

![A978-1-4842-0556-3_29_Fig6_HTML.jpg](img/A978-1-4842-0556-3_29_Fig6_HTML.jpg)

图 29-6. 启用 Shadow DOM 后检查我们的日期输入元素

正如你所看到的，在启用 `Shadow DOM` 之前，它只是一个 HTML 输入元素。现在你可以看到它的内容，以及组成这个出色日历日期选择器的各个 `div` 元素。在使用 Polymer 和 Dart 时，你会得到完全相同的结果。一个简单的 HTML 标签，而这个标签内部将是 HTML 结构、CSS 样式及其行为。让我们通过一个如何创建自定义 Web 组件的示例来看看如何使用 Dart 和 Polymer。

#### 使用 `Polymer.dart`

我们已经看到了 `Shadow DOM` 的“魔法”，并讨论了我们可以用新的 HTML5 技术做些什么。在本节中，我们将通过一个示例来演示如何使用 Polymer 和 Dart 创建我们的第一个元素。我们之前提到过，`Polymer.dart` 允许你创建自己的 Web 组件，并从 Dart 轻松地在 HTML 文档中使用它们。因此，让我们做一个完整的示例来实际看看，我们将看到构成该组件的结构和 HTML 标签。这种结构将与样式（用于设计组件样式的 CSS 定义）和 Dart 代码分离开来。Dart 代码将提供功能、事件管理以及界面与逻辑之间的数据绑定。

在创建我们的自定义元素之前，让我们看看如何使用 Dart Editor 开始使用 Dart 和 Polymer 是多么简单。我们将像往常一样，通过点击“创建一个新的 Dart 项目”图标或选择“文件 ➤ 新建项目...”来创建一个新的 Dart 应用程序。在窗口中，输入你的新 Polymer 项目的名称，然后选择“使用 polymer 库的示例 Web 应用程序 [移动端友好]”，然后点击“完成”（图 29-7）。

![A978-1-4842-0556-3_29_Fig7_HTML.jpg](img/A978-1-4842-0556-3_29_Fig7_HTML.jpg)

图 29-7. 创建我们的第一个示例 polymer dart 应用程序

你可以在图 29-8 中看到 Dart Editor 如何为新项目创建所有目录结构，并且 Pub 开始下载所有必要的包。

![A978-1-4842-0556-3_29_Fig8_HTML.jpg](img/A978-1-4842-0556-3_29_Fig8_HTML.jpg)

图 29-8. Dart Editor 中的 Dart 和 Polymer 目录结构

正如你所看到的，目录结构与任何简单的 Web 应用程序非常相似。使用 Polymer 的 Dart Web 应用程序只需要更多的包来正常运行。现在让我们看看生成的代码，以理解一个 Dart Polymer 应用程序。主文件是 `chapter_29.html`。如下所示，我们已突出显示了此代码中最重要的部分。

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>示例应用</title>
<!-- 包含支持 Dart 的 web_components polyfills。 -->
<script src="packages/web_components/platform.js"></script>
<script src="packages/web_components/dart_support.js"></script>
<!-- 导入 click-counter -->
<link rel="import" href="clickcounter.html">
<link rel="stylesheet" href="chapter_29.css">
</head>
<body>
<h1>第 29 章</h1>
<p>来自 Dart 的 Hello world！</p>
<div id="sample_container_id">
<click-counter count="5"></click-counter>
</div>
<!-- 启动 polymer -->
<script type="application/dart">export 'package:polymer/init.dart';</script>
<script src="packages/browser/dart.js"></script>
</body>
</html>
```

在文件的头部，我们添加了支持 Dart 的 Web 组件所需的脚本。然后我们导入了自定义的 Web 组件。接着我们创建了 body HTML，并结构化并引用了我们的自定义 Web 组件 `<click-counter>`。在文件的末尾，你可以看到负责启动 Polymer 的脚本。Dart Editor 创建了一个名为 `<click-counter>` 的自定义 Web 组件。让我们看看 `clickcounter.html` 和 `clickcounter.dart` 文件。

在 `clickcounter.html` 文件中，我们为 Web 组件定义了 HTML 结构。

```html
<!-- 导入 polymer-element 的定义 -->
<link rel="import" href="packages/polymer/polymer.html">

<polymer-element name="click-counter" attributes="count">
<template>
<style>
div {
font-size: 24pt;
text-align: center;
margin-top: 140px;
}
button {
font-size: 24pt;
margin-bottom: 20px;
}
</style>
<div>
<button on-click="{{increment}}">点我</button><br>
<span>(点击次数: {{count}})</span>
</div>
</template>
<script type="application/dart" src="clickcounter.dart"></script>
</polymer-element>
```




第一部分导入了所需的`polymer`包。然后我们使用`<polymer-element>`标签创建自定义 Web 组件，并指定其名称。在该标签内部，有两个重要部分：第一个是`<template>`标签，它包含 Web 组件的所有 CSS 样式和 HTML 结构；第二个是与 Web 组件关联的 Dart 代码脚本。

在该 Web 组件中，我们以粗体标记了两个重要内容：`{{increment}}`和`{{count}}`。`{{increment}}`元素是一个方法，每次用户点击按钮时都会执行。`{{count}}`元素是一个变量，在`clickcounter.dart`文件中与`{{increment}}`方法一起定义。

关键在于，使用这些简单的标签，Polymer 会自动为我们完成数据绑定。因此，你无需使用`document.querySelector`方法检索`button`元素，也无需为`onClick`事件附加新的事件处理器。`clickcounter.dart`文件包含为 Web 组件提供功能的 Dart 代码。

```dart
import 'package:polymer/polymer.dart';

/**
 * A Polymer click counter element.
 */
@CustomTag('click-counter')
class ClickCounter extends PolymerElement {
  @published int count = 0;

  ClickCounter.created() : super.created() {
  }

  void increment() {
    count++;
  }
}
```

我们将导入`polymer`包，然后用这段简单的代码创建自定义的`click-counter`元素。我们创建了`ClickCounter`类，并使用`@CustomTag`注解来指定自定义标签名称。你定义的每个 Web 组件都必须继承自`PolymerElement`类。

在`ClickCounter`类中，我们有一个用`@published`注解的`count`变量，这使得 Polymer 能够与之前看到的 HTML 代码进行数据绑定。我们还定义了默认的`created()`构造函数。最后，可以看到`increment()`方法，该方法已在`clickcounter.html`文件中引用。现在是时候享受成果了，让我们运行这个 Polymer 应用，看看它的工作效果。点击“运行”按钮，你会看到 Dartium 启动并展示你的第一个 Dart 和 Polymer 应用，如图 29-9 所示。

![A978-1-4842-0556-3_29_Fig9_HTML.jpg](img/A978-1-4842-0556-3_29_Fig9_HTML.jpg)

图 29-9. 在 Dartium 中运行 Dart 和 Polymer 应用

多次点击“Click me”按钮，你会看到下方的文本随之更新。既然你已经知道如何使用 Polymer 库创建包含示例内容的 Dart Web 应用，接下来我们将创建一个自定义 Web 组件来管理用户访问。该组件将由一个 HTML 文件组成（如前一示例所示，用于定义组件的结构）和 CSS 定义（用于设计登录系统的样式）。最终效果将如图 29-10 所示。

![A978-1-4842-0556-3_29_Fig10_HTML.jpg](img/A978-1-4842-0556-3_29_Fig10_HTML.jpg)

图 29-10. 用于管理用户访问的 Polymer 元素示例

下面是应用程序主 HTML 文件`chapter_29.html`的代码。

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Sample app</title>
  <!-- include the web_components polyfills with support for Dart. -->
  <script src="packages/web_components/platform.js"></script>
  <script src="packages/web_components/dart_support.js"></script>
  <!-- import the login-user component -->
  <link rel="import" href="login.html">
  <link rel="stylesheet" href="chapter_29.css">
</head>
<body>
  <h1>Welcome to Polymer and Dart</h1>
  <login-user></login-user>
  <!-- bootstrap polymer -->
  <script type="application/dart">export 'package:polymer/init.dart';</script>
  <script src="packages/browser/dart.js"></script>
</body>
</html>
```



我们已经导入了 `login.html` 文件，其中包含 `<login-user>` Web 组件的 HTML 结构和样式。在文档正文中，我们添加了一个 `h1` 元素和自定义的 `<login-user>` 元素。

现在来看看我们的 `<login-user>` 元素是如何定义的。

```
<!-- 导入 polymer-element 的定义 -->
<link rel="import" href="packages/polymer/polymer.html">
<polymer-element name="login-user">
<template>
<!-- 导入 login-user 的 CSS 样式 -->
<link rel="stylesheet" href="login.css">
<div id="login">
<h1><strong>欢迎。</strong> <span>使用您的用户名和密码登录</span></h1>
<template if="{{error == true}}">
<div id="login_msg">{{login_error}}</div>
</template>
<fieldset>
<p><input type="text" required id="user" name="user" placeholder="用户名"></p>
<p><input type="password" required id="password" name="password" placeHolder="密码"></p>
<p><a href="#" on-click="{{rememberPassword}}"> 忘记密码？</a></p>
<p><button on-click="{{login}}">登录</button></p>
</fieldset>
<p><span class="btn-round">或</span></p>
<p>
<a class="facebook-before"><span class="fontawesome-facebook"></span></a>
<button class="facebook" on-click="{{facebookLogin}}">使用 Facebook 登录</button>
</p>
<p>
<a class="twitter-before"><span class="fontawesome-twitter"></span></a>
<button class="twitter" on-click="{{twitterLogin}}">使用 Twitter 登录</button>
</p>
</div>
</template>
<script type="application/dart" src="login.dart"></script>
</polymer-element>
```

如您所见，第一步是导入 `polymer` 包，然后使用带有自定义元素名称的 `<polymer-element>` 特殊标签来定义自定义元素。我们使用 `<template>` 标签来定义元素模板的基础。在这里，我们定义了所有必要的 HTML 元素，它们将构成我们的元素。在这种情况下，我们首先放置样式表的引用。这将为我们的元素添加颜色和样式。在定义的末尾，我们添加了指向 Dart 代码文件脚本的链接，该脚本将为自定义元素提供功能。在我们的元素中，我们可以使用 `{{variable}}` 表示法引用 Dart 应用程序中的变量。我们还可以使用相同的命名法，并通过指示将执行该方法的事件，在界面中设置与 Dart 代码方法关联的动作。

```
<button on-click = "{{login}}"> 登录</ button>
```

当你点击“登录”按钮时，将执行 Dart 应用程序的 `login` 方法，下文将对此进行讨论。Polymer 模板系统允许我们遍历 HTML 结构并设定条件，正如您在此代码块中所见。

```
<template if="{{error}} == true">
<div id="login_msg"> {{login_error}} </ div>
</ template>
```

如果出现错误，我们将定义一个设置为 `true` 的 `error` 变量。借助模板系统，我们可以设定一个条件来显示描述登录错误的消息。一旦定义了组件的结构并设计了动作，我们就必须为访问系统设置样式。这是该组件的 CSS 代码。

```
/* CSS 文档 */
a { text-decoration: none; }
h1 { font-size: 1em; }
h1, p {
margin-bottom: 10px;
}
span {
color: #5a5656;
font-weight: lighter;
}
strong {
font-weight: bold;
}
.uppercase { text-transform: uppercase; }
/* ---------- 登录 ---------- */
#login {
margin: 50px auto;
width: 300px;
}
#login_msg {
background: url('error.png') no-repeat #FBE3E4 5px 5px;
padding: 1em;
padding-left: 3.5em;
border: 2px solid #FBC2C4;
color: #D12F19;
}
fieldset input[type="text"], input[type="password"] {
background-color: #e5e5e5;
border: none;
border-radius: 3px;
-moz-border-radius: 3px;
-webkit-border-radius: 3px;
color: #5a5656;
font-family: 'Open Sans', Arial, Helvetica, sans-serif;
font-size: 14px;
height: 50px;
outline: none;
padding: 0px 10px;
width: 280px;
-webkit-appearance:none;
}
fieldset button {
background-color: #008dde;
border: none;
border-radius: 3px;
```



`-moz-border-radius: 3px;`
`-webkit-border-radius: 3px;`
`color: #f4f4f4;`
`cursor: pointer;`
`font-family: 'Open Sans', Arial, Helvetica, sans-serif;`
`height: 50px;`
`text-transform: uppercase;`
`width: 300px;`
`-webkit-appearance:none;`
`}`
`fieldset a {`
`color: #5a5656;`
`font-size: 10px;`
`}`
`fieldset a:hover { text-decoration: underline; }`
`.btn-round {`
`background-color: #5a5656;`
`border-radius: 50%;`
`-moz-border-radius: 50%;`
`-webkit-border-radius: 50%;`
`color: #f4f4f4;`
`display: block;`
`font-size: 12px;`
`height: 50px;`
`line-height: 50px;`
`margin: 30px 125px;`
`text-align: center;`
`text-transform: uppercase;`
`width: 50px;`
`}`
`.facebook-before {`
`background-color: #0064ab;`
`border-radius: 3px 0px 0px 3px;`
`-moz-border-radius: 3px 0px 0px 3px;`
`-webkit-border-radius: 3px 0px 0px 3px;`
`color: #f4f4f4;`
`display: block;`
`float: left;`
`height: 50px;`
`line-height: 50px;`
`text-align: center;`
`width: 50px;`
`}`
`.facebook {`
`background-color: #0079ce;`
`border: none;`
`border-radius: 0px 3px 3px 0px;`
`-moz-border-radius: 0px 3px 3px 0px;`
`-webkit-border-radius: 0px 3px 3px 0px;`
`color: #f4f4f4;`
`cursor: pointer;`
`height: 50px;`
`text-transform: uppercase;`
`width: 250px;`
`}`
`.twitter-before {`
`background-color: #189bcb;`
`border-radius: 3px 0px 0px 3px;`
`-moz-border-radius: 3px 0px 0px 3px;`
`-webkit-border-radius: 3px 0px 0px 3px;`
`color: #f4f4f4;`
`display: block;`
`float: left;`
`height: 50px;`
`line-height: 50px;`
`text-align: center;`
`width: 50px;`
`}`
`.twitter {`
`background-color: #1bb2e9;`
`border: none;`
`border-radius: 0px 3px 3px 0px;`
`-moz-border-radius: 0px 3px 3px 0px;`
`-webkit-border-radius: 0px 3px 3px 0px;`
`color: #f4f4f4;`
`cursor: pointer;`
`height: 50px;`
`text-transform: uppercase;`
`width: 250px;`
`}`

一旦定义了元素的结构和样式，我们将创建控制器来处理事件，并为我们的 Polymer 组件提供功能。

这是我们 `login.dart` 文件的代码。我们没有详细阐述方法的实现，因为在这个例子中，我们专注于控制器中定义的变量方法与接口之间的数据绑定。

```
import 'package:polymer/polymer.dart';

/**
 * 一个 Polymer 登录用户系统。
 */
@CustomTag('login-user')
class LoginUser extends PolymerElement {
  @observable String user;
  @observable String password;
  @observable bool error = false;
  @observable String login_error = '';

  LoginUser.created() : super.created();

  /// 校验用户名和密码。
  void login() {
    if(user == null || user.trim() == '' ||
        password == null || password.trim() == '') {
      error = true;
      login_error = '请输入用户名和密码。';
      return;
    }
  }

  /// 用于记住忘记的密码。
  void rememberPassword() {}

  /// 用于通过 Facebook 登录。
  void facebookLogin() {}

  /// 用于通过 Twitter 登录。
  void twitterLogin() {}
}
```

首先要做的是导入 `polymer` 包以创建你自己的组件。

```
import 'package:polymer/polymer.dart';
```

接着，你必须创建组件名称，并创建一个继承自 `PolymerElement` 的类。

```
@CustomTag('login-user')
class LoginUser extends PolymerElement { ... }
```

所有继承自 `PolymerElement` 的元素都有 `created()` 构造函数，该函数会在我们的主文档中创建该元素。

```
LoginUser.created() : super.created();
```

现在让我们看看实例变量和方法，以及我们如何表明希望它们与接口关联。

```
@observable String user;
@observable String password;
@observable bool error = false;
@observable String login_error = '';

/// 校验用户名和密码。
void login() {
  if(user == null || user.trim() == '' ||
      password == null || password.trim() == '') {
    error = true;
    login_error = '请输入用户名和密码。';
    return;
  }
}

/// 用于记住忘记的密码。
void rememberPassword() {}

/// 用于通过 Facebook 登录。
void facebookLogin() {}

/// 用于通过 Twitter 登录。
void twitterLogin() {}
```

对于方法，我们无需做任何特殊处理。你只需创建我们的元素将拥有的不同方法即可。要使用实例变量，我们必须使用 `@observable` 注解来表明该变量是可见的，并且可以从元素中引用。因此，在 HTML 元素定义中，我们可以使用 `{{user}}` 这样的表示法。

真正的威力在于数据绑定。Polymer 会记录我们变量中的任何变化，并进行双向更新。如果用户在输入框中输入了用户名，我们会实时自动地在 `@observable String user;` 变量中接收到这个数据。同样地，如果我们更改了 `@observable String login_error = '';` 变量的值，这个更改会自动反映在界面上。之所以能做到这一点，是因为 `@observable` 注解。这就是它与我们在上一个示例中看到的 `@published` 注解的区别。使用前者，数据可以在 Dart 代码和 HTML 元素之间双向流动；而使用后者，数据只能从 Dart 流向 HTML。

`@published` 注解意味着一个变量可以作为我们创建的自定义 HTML 标签上的一个属性被引用，例如：

`<user-login username="xxx"></user-login>`

我们已经定义了第一个元素的结构；定义了期望的设计，并通过管理与界面特定事件相关的动作来添加了功能。现在，如果你想实际使用这个组件，就像我们在之前的例子中所做的那样，点击“运行”按钮，看看 Dartium 如何使用 `<login-user>` 自定义元素运行我们的应用程序。来试试这个元素吧；不输入用户名和密码，直接点击“登录”按钮，如图 29-11 所示。

![A978-1-4842-0556-3_29_Fig11_HTML.jpg](img/A978-1-4842-0556-3_29_Fig11_HTML.jpg)

**图 29-11.** 我们的登录用户组件显示错误消息

#### 本章小结

在本章中，我们学会了：

*   什么是 Web 组件
*   它们使用了哪些新的 HTML 技术
*   什么是影子 DOM
*   如何在 Google Chrome 开发者工具中启用影子 DOM 以查看 Web 组件的内容
*   如何使用 Dart Editor 创建一个使用 Polymer 库的示例 Dart Web 应用程序
*   如何创建自定义 Web 组件
*   如何为 Web 组件创建 HTML 结构
*   如何以内联方式和在引用的 CSS 文件中为组件设置样式
*   如何为自定义元素创建控制器

### 30. 开发一个 Dart 应用

我们来到了本书的最后一章，是时候撸起袖子，利用我们学到的所有知识，用 Dart 开发一个完整的应用程序了。在本章中，我们将使用 Polymer 库、谷歌地图和 IndexedDb 来开发一个 Dart Web 应用程序。我们将利用这些工具来开发一个管理联系人的应用程序。我们将使用之前章节中开发的一些类，例如在第 23 章中开发的 `idbContacts` 类。在这最后一章中，我们希望你能运用所学的所有 Dart 知识，因此我们将使用异步编程、Future 对象、抽象类、映射、polymer 以及其他 pub 包。现在，让我们融合所有这些知识，看看如何创建一个实用的 Dart Web 应用程序。



#### 设计应用程序

您的新应用程序可让您管理联系人及其信息。因此，您可以添加新联系人，以及编辑或删除现有联系人。您的联系人将使用 `lawndart` 软件包存储在浏览器内的 IndexedDb 中。

您可以使用 `google_maps` 软件包通过谷歌地图查看他们的位置。您将使用 HTML 和 CSS 来创建应用程序的界面。您将使用 Polymer 库来创建此应用程序所需的 Web 组件，并且还将使用 Bootstrap 的 HTML、CSS 和 JavaScript 框架 (`http://getbootstrap.com`) 来为 Web 组件设置样式。

尽管这个出色的框架让我们可以使用大量组件和 JavaScript，但我们只对 HTML 和 CSS 部分感兴趣。在图 30-1 中，我们向您展示了新应用程序的简要架构。应用程序将查询数据库以获取现有联系人的列表。它允许您将新联系人添加到 IndexedDb 浏览器数据库，并删除或修改其中任何一个联系人。它还将使用数据库搜索联系人，并根据其地址使用谷歌地图检索精确的地图。

![A978-1-4842-0556-3_30_Fig1_HTML.jpg](img/A978-1-4842-0556-3_30_Fig1_HTML.jpg)

图 30-1. 简要应用程序架构

#### 创建应用程序

第一步是打开 Dart Editor 并使用 Polymer 库创建一个新的 Dart Web 应用程序，如图 30-2 所示。

![A978-1-4842-0556-3_30_Fig2_HTML.jpg](img/A978-1-4842-0556-3_30_Fig2_HTML.jpg)

图 30-2. 创建项目

我们决定将其命名为 `chapter_30`，但如果您愿意，可以更改名称。默认情况下，Dart Editor 创建了 `chapter_30.html`、`chapter_30.css`、`clickcounter.html` 和 `clickcounter.css` 文件。您可以删除 `chapter_30.css`、`clickcounter.html` 和 `clickcounter.css`，因为我们不会使用它们。如上所述，我们将使用 Bootstrap CSS 框架来为应用程序设置样式，并创建自己的 Web 组件。

接下来，我们将为此应用程序添加必要的软件包。因此，您必须添加 `lawndart` 和 `google_maps`，如图 30-3 所示。Polymer 库已默认添加，因为您在创建项目时使用了 Polymer 库。

![A978-1-4842-0556-3_30_Fig3_HTML.jpg](img/A978-1-4842-0556-3_30_Fig3_HTML.jpg)

图 30-3. 添加 `lawndart` 和 `google_maps` 软件包

#### 编码应用程序

这将是我们的 `chapter_30.html` 主文件应用程序。

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">
<title>我的联系人！</title>
<!-- 包含支持 Dart 的 web_components polyfills。 -->
<script src="packages/web_components/platform.js"></script>
<script src="packages/web_components/dart_support.js"></script>
<!-- 导入 Web 组件 -->
<link rel="import" href="my_contacts.html">
</head>
<body>
<my-contacts></my-contacts>
<!-- 启动 polymer -->
<script type="application/dart">export 'package:polymer/init.dart';</script>
<script src="http://maps.googleapis.com/maps/api/js?sensor=false"></script>
<script src="packages/browser/dart.js"></script>
</body>
</html>
```

在此文件的头部，我们添加了 Bootstrap CSS 样式链接，并导入了我们的 `my_contacts.html` Web 组件，以便在 HTML body 中使用。在文件末尾，我们添加了谷歌地图 API 的链接。让我们看看 `my_contacts.html` 文件的内容。这是主要的 Polymer 元素，它将构建应用程序界面。此 Polymer 元素将使用其他 Web 组件，例如用于添加或编辑联系人。在图 30-4 中，您可以看到应用程序的外观。

![A978-1-4842-0556-3_30_Fig4_HTML.jpg](img/A978-1-4842-0556-3_30_Fig4_HTML.jpg)

图 30-4. 应用程序界面

下面我们将向您展示 `my_contacts.html` 文件，它将包含我们主要 Web 组件的 HTML 和 CSS 结构。

```
<!-- 导入 polymer-element 的定义 -->
<link rel="import" href="packages/polymer/polymer.html">
<!-- 导入 Web 组件 -->
<link rel="import" href="grid.html">
<link rel="import" href="add.html">
<polymer-element name="my-contacts">
<template>
<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">
<div class="container"><br/>
<button type="button" class="navbar-toggle collapsed" data-toggle="collapse" data-target="#bs-example-navbar-collapse-1">
<span class="sr-only">切换导航</span>
<span class="icon-bar"></span>
<span class="icon-bar"></span>
<span class="icon-bar"></span>
</button>
<div class="page-header">
<h1>我的联系人</h1>
</div>
</div>
<div class="container">
<div class="collapse navbar-collapse" id="bs-example-navbar-collapse-1">
<div class="navbar-form navbar-left" role="search">
<div class="form-group">
<input type="text" class="form-control" placeholder="搜索" on-keyup="{{handle_search_input}}" value="{{search_term}}">
</div>
<button class="btn btn-default" on-click="{{search}}">提交</button>
</div>
<ul class="nav navbar-nav navbar-right">
<li><a on-click="{{add}}"><span class="glyphicon glyphicon-plus"></span> 添加新联系人</a></li>
<li><a on-click="{{list}}"><span class="glyphicon glyphicon-th-list"></span> </a></li>
</ul>
</div>
<div id="info_results"></div>
<div id="data_results"></div>
<div id="data_form"></div>
</div>
</template>
<script type="application/dart" src="my_contacts.dart"></script>
</polymer-element>
```

我们导入了 `polymer` 包和另外两个 Web 组件：我们将使用 `grid.html` 显示包含联系人信息的网格，并使用 `add.html` 添加新联系人或在数据库中编辑现有联系人。

我们为此组件创建了结构，并使用 `{{variable_or_method}}` 模板符号添加了变量或方法。在文件末尾，我们为此组件添加了 Dart 文件脚本 `my_contacts.dart`。



接下来我们将展示 `my_contacts.dart` 文件的不同部分。第一部分包含所有必需的软件包、类以及额外的 Web 组件。

```
import 'dart:html';
import 'package:polymer/polymer.dart';
import 'contacts.dart';
import 'grid.dart';
import 'add.dart';
```

导入所有将要用到的内容后，我们将创建 Polymer 元素，其中包含其实例变量、构造方法以及特殊方法 `attached`。一旦该 Web 组件被插入到 DOM 中，Polymer 库就会执行此方法。

Polymer 中的每个自定义元素都有一个构造方法和三个可重写的生命周期方法：

*   `CustomElement.created()`。创建自定义元素实例时使用的构造函数。
*   `attached()`。当自定义元素的实例被插入到 DOM 时调用。
*   `detached()`。当自定义元素的实例从 DOM 中移除时调用。
*   `attributeChanged()`。当自定义元素实例的属性（例如 `class`）被添加、更改或移除时调用。

```
/**
 * 联系人应用程序。
 */
@CustomTag('my-contacts')
class MyContacts extends PolymerElement {
  /// IndexedDb idbContacts 对象。
  idbContacts idbC;

  /// 搜索词。
  @observable String search_term = '';

  /// 数据库中的联系人
  Map contacts;

  /// 结果显示容器。
  DivElement data_results;
  DivElement info_results;
  DivElement data_form;

  /// 构造函数
  MyContacts.created() : super.created();

  /// void attached 方法
  void attached() {
    super.attached();
    data_results = shadowRoot.querySelector('#data_results');
    info_results = shadowRoot.querySelector('#info_results');
    data_form = shadowRoot.querySelector('#data_form');
    idbC = new idbContacts();
    list();
  }
}
```

在 `attached` 方法中，我们获取了一些后续会用到的 HTML 元素。要完成此任务，我们必须使用 `shadowRoot.querySelector` 而非 `document.querySelector`，因为当前位于 Shadow DOM 元素内部。之后，我们创建了在此组件中使用的 `idbContacts` 对象，并执行了 `list` 方法。

```
/// 列出数据库中已有的联系人
void list() {
  idbC.list().then((results) {
    contacts = results;
    grid();
  });
}
```

`list` 方法负责查询 IndexedDb 以获取所有已有的联系人，然后调用 `grid` 方法来显示网格 Web 组件。现在我们已经创建了搜索功能所需的方法。每当用户在搜索输入文本框中键入字符时，就会执行 `handle_search_input` 方法。`search` 方法则用于查询浏览器数据库，查找包含所键入词条的联系人。

```
/// 处理搜索输入文本框中的 onKeyUp 事件。
void handle_search_input(KeyboardEvent e) {
  if(e.keyCode == KeyCode.ENTER) {
    search();
  }
  if(search_term.trim().isEmpty) {
    info_results
      ..nodes.clear()
      ..classes.clear();
    list();
  }
}

/// 执行搜索。
void search() {
  if(search_term.trim().isNotEmpty) {
    idbC.search(search_term.trim().toLowerCase()).then((results) {
      if(results.length <= 0) {
        data_results.nodes.clear();
        contacts.clear();
        _show_info_results();
      } else {
        data_results.nodes.clear();
        contacts = results;
        _show_info_results();
        grid();
      }
    });
  }
}
```

在该文件的末尾，你可以找到 `grid`、`add` 和 `_show_info_results` 方法。

```
/// 以网格形式显示数据
void grid() {
  ShowGrid grid = new Element.tag('show-grid');
  grid.contacts = contacts;
  data_form.style.display = 'none';
  data_results
    ..style.display = 'block'
    ..nodes.clear()
    ..nodes.add(grid);
}
```

`grid` 方法用于实例化 `show-grid` Polymer 元素，并将浏览器数据库中找到的联系人传入，然后显示网格。

```
/// 显示添加新联系人的表单。
void add() {
  AddContact add = new Element.tag('add-contact');
  data_results.style.display = 'none';
  data_form
    ..style.display = 'block'
    ..nodes.clear()
    ..nodes.add(add);
}
```



`add`方法用于实例化`add-contact` Polymer 元素，该元素显示以向 IndexedDb 数据库添加新联系人。

```
void _show_info_results() {
  if(contacts.length <=0) {
    info_results
      ..nodes.clear()
      ..classes = ['alert', 'alert-warning']
      ..setInnerHtml('No matches found');
  } else {
    info_results
      ..nodes.clear()
      ..classes = ['alert', 'alert-info']
      ..setInnerHtml('Found ${contacts.length} reg(s)');
  }
}
```

辅助方法`_show_info_results`用于显示一条消息，告知用户是否找到结果，如图 30-5 和图 30-6 所示。

![A978-1-4842-0556-3_30_Fig6_HTML.jpg](img/A978-1-4842-0556-3_30_Fig6_HTML.jpg)

**图 30-6.** 成功搜索后的信息消息

![A978-1-4842-0556-3_30_Fig5_HTML.jpg](img/A978-1-4842-0556-3_30_Fig5_HTML.jpg)

**图 30-5.** 失败搜索后的信息消息

以下是完整的`my_contacts.dart`文件。

```
import 'dart:html';
import 'package:polymer/polymer.dart';
import 'contacts.dart';
import 'grid.dart';
import 'add.dart';

/**
 * Contacts application.
 */
@CustomTag('my-contacts')
class MyContacts extends PolymerElement {
  /// IndexedDb idbContacts object.
  idbContacts idbC;

  /// search term.
  @observable String search_term = '';

  /// contacts in database
  Map contacts;

  /// results div container.
  DivElement data_results;
  DivElement info_results;
  DivElement data_form;

  /// constructor
  MyContacts.created() : super.created();

  /// void attached
  void attached() {
    super.attached();
    data_results = shadowRoot.querySelector('#data_results');
    info_results = shadowRoot.querySelector('#info_results');
    data_form = shadowRoot.querySelector('#data_form');
    idbC = new idbContacts();
    list();
  }

  /// list existing contacts in database
  void list() {
    idbC.list().then((results) {
      contacts = results;
      grid();
    });
  }

  /// Handles onKeyUp events in search input text.
  void handle_search_input(KeyboardEvent e) {
    if(e.keyCode == KeyCode.ENTER) {
      search();
    }
    if(search_term.trim().isEmpty) {
      info_results
        ..nodes.clear()
        ..classes.clear();
      list();
    }
  }

  /// Perform the search.
  void search() {
    if(search_term.trim().isNotEmpty) {
      idbC.search(search_term.trim().toLowerCase()).then((results) {
        if(results.length <= 0) {
          data_results.nodes.clear();
          contacts.clear();
          _show_info_results();
        } else {
          data_results.nodes.clear();
          contacts = results;
          _show_info_results();
          grid();
        }
      });
    }
  }

  /// Display data as grid
  void grid() {
    ShowGrid grid = new Element.tag('show-grid');
    grid.contacts = contacts;
    data_form.style.display = 'none';
    data_results
      ..style.display = 'block'
      ..nodes.clear()
      ..nodes.add(grid);
  }

  /// Display the add new contacts form.
  void add() {
    AddContact add = new Element.tag('add-contact');
    data_results.style.display = 'none';
    data_form
      ..style.display = 'block'
      ..nodes.clear()
      ..nodes.add(add);
  }

  /// Show info results
  void _show_info_results() {
    if(contacts.length <=0) {
      info_results
        ..nodes.clear()
        ..classes = ['alert', 'alert-warning']
        ..setInnerHtml('No matches found');
    } else {
      info_results
        ..nodes.clear()
        ..classes = ['alert', 'alert-info']
        ..setInnerHtml('Found ${contacts.length} reg(s)');
    }
  }
}
```

在展示其余 Web 组件之前，我们先向你展示`contacts.dart`文件。这个文件你非常熟悉，因为它与我们在第 23 章中开发的几乎相同。该文件包含抽象类和具体类，用于管理 IndexedDb 数据库中的联系人，并获取与联系人地址关联的 Google Map。

```
library idb_contacts;

import 'dart:async';
import 'dart:html';
import 'dart:math';
import 'package:lawndart/lawndart.dart';
import 'package:google_maps/google_maps.dart';

/// Abstract class to manage contacts.
abstract class Contacts {
  /// Creates a new contact.
```



```dart
/// 返回新联系人 ID。
Future add(Map data);

/// 更新现有联系人。
Future update(var id, Map data);

/// 删除现有联系人。
Future delete(var id);

/// 获取指定联系人的数据。
Future get(var id);

/// 列出所有现有联系人。
Future list();

/// 搜索联系人。
Future search(String query);

/// 从联系人位置获取地图。
Future map(String address, String container);

/// 具体实现类，使用 IndexedDb 管理浏览器中存储的联系人。
/// 此类需要 lawndart 包。
/// https://pub.dartlang.org/packages/lawndart
class idbContacts extends Contacts {
  /// IndexedDb 数据库对象。
  IndexedDbStore _db;

  /// 数据库名称。
  String _dbName;

  /// 数据库表名称。
  String _tableName;

  /// 构造函数。
  idbContacts([String dbName='idbContacts', String tableName='contacts']) {
    _dbName = dbName;
    _tableName = tableName;
    _db = new IndexedDbStore(_dbName, _tableName);
  }

  /// 删除数据库中的所有信息。
  Future dropDB() {
    return _db.open().then((_) => _db.nuke());
  }

  /// 创建新联系人。
  Future add(Map data) {
    var now = new DateTime.now().millisecondsSinceEpoch;
    var rand = new Random().nextDouble().toString().split('.')[1].substring(0, 10);
    var id = 'c_$now$rand';
    return _db.open().then((_) => _db.save(data, id));
  }

  /// 更新现有联系人。
  Future update(String id, Map data) {
    return _db.open().then((_) => _db.save(data, id));
  }

  /// 删除现有联系人。
  Future delete(String id) {
    return _db.open().then((_) => _db.removeByKey(id));
  }

  /// 获取指定联系人的数据。
  Future get(String id) {
    return _db.open().then((_) => _db.getByKey(id));
  }

  /// 列出所有现有联系人。
  Future<Map> list() {
    var results = {};
    var c = new Completer();
    _db.open().then((_) {
      _db.keys().listen((key) {
        results[key] = _db.getByKey(key);
      }, onDone: () => Future.wait(results.values).then((vals) {
        var i = 0;
        results.forEach((k, v) {
          results[k] = vals[i];
          i++;
        });
        c.complete(results);
      }));
    });
    return c.future;
  }

  /// 搜索联系人。
  Future<Map> search(String query) {
    var matches = {};
    var c = new Completer();
    list().then((results) {
      results.forEach((k, v) {
        v.values.forEach((f) {
          if(f.toString().toLowerCase().contains(query.toLowerCase())) {
            matches[k] = v;
          }
        });
      });
      c.complete(matches);
    });
    return c.future;
  }

  Future map(String address, var element) {
    var c = new Completer();
    var req = new GeocoderRequest();
    req.address = address;
    new Geocoder().geocode(req, (results, status) {
      // 获取地址的经纬度
      var latlng = results[0].geometry.location;
      final coords = new LatLng(latlng.lat, latlng.lng);
      // 地图
      final mapOptions = new MapOptions()
        ..zoom = 18
        ..center = coords
        ..mapTypeId = MapTypeId.ROADMAP;
      final map = new GMap(element, mapOptions);
      // 标记
      final markerOptions = new MarkerOptions()
        ..position = coords
        ..map = map
        ..title = address;
      final marker = new Marker(markerOptions);
      // 完成 future
      c.complete(true);
    });
    return c.future;
  }
}
```

我们将在`my_contacts.dart`文件中向您展示上文提到的`show-grid` Polymer 元素。与其他所有 Polymer 元素一样，`show-grid`有两个文件：`grid.html`用于组件的结构，`grid.dart`用于其功能。

```html
<!-- 导入 polymer-element 的定义 -->
<link rel="import" href="packages/polymer/polymer.html">

<!-- 导入 web 组件 -->
<link rel="import" href="add.html">

<polymer-element name="show-grid">
  <template>
    <link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">
    <div id="grid_result" style="display:none;" class="alert alert-success">联系人删除成功</div>
  </template>
</polymer-element>
```


```html
<div id="del_alert" class="alert alert-danger alert-dismissible fade in" role="alert" style="display:none">
```

```html
<button type="button" on-click="{{alert_close}}" class="close" data-dismiss="alert"><span aria-hidden="true">×</span><span class="sr-only">关闭</span></button>
```

```html
<h4>您将要删除此项目</h4>
```

```html
<p>您确定要删除此项目吗？</p>
```

```html
<p>
<button type="button" on-click="{{alert_accept}}" class="btn btn-danger">是，删除它！</button>
<button type="button" on-click="{{alert_cancel}}" class="btn btn-default">不</button>
</p>
```

```html
</div>
```

```html
<template if="{{contacts.keys.length <= 0}}">
<h2>未找到联系人</h2>
<p> 用户 + 添加新联系人按钮，可在数据库中创建新联系人 </p>
</template>
```

```html
<template if="{{contacts.keys.length > 0}}">
<div class="panel panel-default">
<div class="panel-heading">联系人</div>
<table class="table">
<thead>
<tr>
<th>键</th>
<th>名字</th>
<th>姓氏</th>
<th>地址</th>
<th>电话</th>
<th>电子邮件</th>
<th>邮编</th>
<th>国家</th>
<th>州/省</th>
<th></th>
</tr>
</thead>
<tbody>
<tr template repeat="{{k in contacts.keys}}" id="tr_{{k}}">
<td>{{k}}</td>
<td><a on-click="{{edit}}" id="edi_{{k}}">{{contacts[k]['fname']}}</a></td>
<td>{{contacts[k]['lname']}}</td>
<td>{{contacts[k]['address']}}</td>
<td>{{contacts[k]['phone']}}</td>
<td>{{contacts[k]['email']}}</td>
<td>{{contacts[k]['zip']}}</td>
<td>{{contacts[k]['city']}}</td>
<td>{{contacts[k]['country']}}</td>
<td><button class="btn btn-primary" id="del_{{k}}" on-click="{{delete}}"><span class="glyphicon glyphicon-trash"></span></button></td>
</tr>
</tbody>
</table>
</div>
</template>
</template>
```

```html
<script type="application/dart" src="grid.dart"></script>
```

```html
</polymer-element>
```

在`grid.html`中，我们引入了所需的`polymer`包以及内部使用的其他 web 组件。然后添加了必要的 CSS 并创建了 HTML 结构。最后添加了 Dart 代码脚本。该文件最重要的部分是使用`<template if>`标签来添加条件，以及使用`<template repeat>`标签来创建网格。通过这些代码块，我们会在应用程序首次运行时显示一条消息。

```html
<template if="{{contacts.keys.length <= 0}}">
<h2>未找到联系人</h2>
<p> 用户 + 添加新联系人按钮，可在数据库中创建新联系人 </p>
</template>
```

通过这些代码，我们构建了包含查询结果的`table`元素。这里`template repeat`部分位于`tr`元素内部。这是 Polymer 库的一种特殊行为，用于为联系人结果映射中的每个元素重复`tr`元素。

```html
<table class="table">
<thead>
<tr>
<th>键</th>
<th>名字</th>
<th>姓氏</th>
<th>地址</th>
<th>电话</th>
<th>电子邮件</th>
<th>邮编</th>
<th>国家</th>
<th>州/省</th>
<th></th>
</tr>
</thead>
<tbody>
<tr template repeat="{{k in contacts.keys}}" id="tr_{{k}}">
<td>{{k}}</td>
<td><a on-click="{{edit}}" id="edi_{{k}}">{{contacts[k]['fname']}}</a></td>
<td>{{contacts[k]['lname']}}</td>
<td>{{contacts[k]['address']}}</td>
<td>{{contacts[k]['phone']}}</td>
<td>{{contacts[k]['email']}}</td>
<td>{{contacts[k]['zip']}}</td>
<td>{{contacts[k]['city']}}</td>
<td>{{contacts[k]['country']}}</td>
<td><button class="btn btn-primary" id="del_{{k}}" on-click="{{delete}}"><span class="glyphicon glyphicon-trash"></span></button></td>
</tr>
</tbody>
</table>
```

现在，我们来看`grid.dart`文件。如您所知，第一步是导入所需的包和组件，并创建带有实例变量和方法的自定义 Web 组件。

```dart
library show_grid;

import 'package:polymer/polymer.dart';
import 'dart:html';
import 'contacts.dart';
import 'add.dart';

/**
 * 以网格形式显示联系人。
 */
@CustomTag('show-grid')
class ShowGrid extends PolymerElement {
  /// 联系人列表
  @observable Map contacts;

  /// 选中的项目。
  var item;

  /// 警告 div 元素
  DivElement alert;
```


`DivElement grid_result;`

`/// IndexedDb 联系人对象`

`idbContacts idbC;`

`/// 构造函数`

`ShowGrid.created() : super.created();`

`void attached() {`
  `super.attached();`
  `idbC = new idbContacts();`
  `alert = shadowRoot.querySelector('#del_alert');`
  `grid_result = shadowRoot.querySelector('#grid_result');`
`}`

`/// 编辑联系人`

`void edit(Event event, var detail, var target) {`
  `item = target.id.replaceAll('edi_', '');`
  `AddContact edit = new Element.tag('add-contact');`
  `edit.edit = true;`
  `edit.item = item;`
  `this.parent.parent.querySelector('#data_form')`
  `..style.display = 'block'`
  `..nodes.clear()`
  `..nodes.add(edit);`
  `this.parent.style.display = 'none';`
`}`

`/// 删除联系人`

`void delete(Event event, var detail, var target) {`
  `item = target.id.replaceAll('del_', '');`
  `alert.style.display = 'block';`
`}`

`/// 关闭提示`

`void alert_close() => alert_cancel();`

`/// 取消提示操作`

`void alert_cancel() {`
  `item = null;`
  `alert.style.display = 'none';`
`}`

`/// 确认提示操作并删除条目`

`void alert_accept() {`
  `idbC.delete(item).then((_) {`
    `contacts.remove(item);`
    `shadowRoot.querySelector('#tr_${item}').remove();`
    `grid_result.style.display = 'block';`
    `alert.style.display = 'none';`
  `});`
`}`

`}`

之后，我们使用 `attached` 方法来初始化一些变量和对象，并获取 `alert` `div` 元素，这是一个额外的 `div` 元素，用于在联系人即将被删除时进行确认。为此，我们创建了 `alert_close`、`alert_cancel` 和 `alert_accept` 方法。

`alert_close` 和 `alert_cancel` 方法使 `alert` `div` 元素消失。`alert_accept` 会在用户点击确认以永久删除所选项目时执行。该方法将执行 `idbContacts.delete` 方法，并在删除操作成功后显示一条成功消息，如图 30-7 和 30-8 所示。

![A978-1-4842-0556-3_30_Fig8_HTML.jpg](img/A978-1-4842-0556-3_30_Fig8_HTML.jpg)

**图 30-8.**  删除项目后显示成功消息

![A978-1-4842-0556-3_30_Fig7_HTML.jpg](img/A978-1-4842-0556-3_30_Fig7_HTML.jpg)

**图 30-7.**  点击一个项目上的删除按钮并显示确认元素

如下所示，当用户点击联系人姓名时，`show-grid` Polymer 元素的 `edit` 方法会被执行。该方法获取项目的键，实例化 `AddContact` Polymer 元素，并将其显示在对应的 HTML 元素中。

`/// 编辑联系人`

`void edit(Event event, var detail, var target) {`
  `item = target.id.replaceAll('edi_', '');`
  `AddContact edit = new Element.tag('add-contact');`
  `edit.edit = true;`
  `edit.item = item;`
  `this.parent.parent.querySelector('#data_form')`
  `..style.display = 'block'`
  `..nodes.clear()`
  `..nodes.add(edit);`
  `this.parent.style.display = 'none';`
`}`

让我们来看看最终开发的、用于在数据库中创建新联系人的自定义 Web 组件 `add-contact`，如图 30-9 所示。

![A978-1-4842-0556-3_30_Fig9_HTML.jpg](img/A978-1-4842-0556-3_30_Fig9_HTML.jpg)

**图 30-9.**  用于向浏览器数据库添加新联系人的组件

该组件也用于编辑数据库中已有的联系人，并显示联系人地址的谷歌地图（图 30-10）。

![A978-1-4842-0556-3_30_Fig10_HTML.jpg](img/A978-1-4842-0556-3_30_Fig10_HTML.jpg)

**图 30-10.**  显示联系人的信息和地址位置

`add.html` 文件将包含 HTML 结构和两个条件：`<template if="{{edit==false}}">` 用于在添加新联系人时显示某些部分，以及 `<template if="{{edit==true}}">` 用于在编辑已有联系人时：

`<!-- 导入 polymer-element 的定义 -->`

`<link rel="import" href="packages/polymer/polymer.html">`

`<polymer-element name="add-contact">`

`<template>`



<link rel="stylesheet" href="https://maxcdn.bootstrapcdn.com/bootstrap/3.2.0/css/bootstrap.min.css">

```
<div class="container">
<div class="row">
<div class="col-xs-12 col-sm-6 col-md-6 col-lg-6">
<template if="{{edit==false}}">
<h3>添加新联系人</h3><br/>
</template>
<template if="{{edit==true}}">
<h3>编辑联系人</h3><br/>
</template>
<div id="info" class="alert" style="display:none;"></div>
<form role="form" action="#">
<div class="form-group">
<div class="input-group">
<div class="input-group-addon"><span class="glyphicon glyphicon-user"></span> </div>
<input class="form-control" name="fname" id="fname" value="{{fname}}" type="text" placeholder="名字" required autofocus>
</div>
</div>
<div class="form-group">
<div class="input-group">
<div class="input-group-addon"><span class="glyphicon glyphicon-user"></span> </div>
<input class="form-control" name="lname" id="lname" value="{{lname}}" type="text" placeholder="姓氏">
</div>
</div>
<div class="form-group">
<div class="input-group">
<div class="input-group-addon"><span class="glyphicon glyphicon-phone"></span> </div>
<input class="form-control" name="phone" id="phone" value="{{phone}}" type="text" placeholder="电话">
</div>
</div>
<div class="form-group">
<div class="input-group">
<div class="input-group-addon">@</div>
<input class="form-control" name="contact-email" id="email" value="{{email}}" type="email" placeholder="电子邮件">
</div>
</div>
<div class="form-group">
<div class="input-group">
<div class="input-group-addon"><span class="glyphicon glyphicon-home"></span> </div>
<input class="form-control" name="address" id="address" value="{{address}}" type="text" placeholder="地址">
</div>
</div>
<div class="form-group">
<div class="input-group">
<div class="input-group-addon"><span class="glyphicon glyphicon-map-marker"></span> </div>
<input class="form-control" name="zip" id="zip" value="{{zip}}" type="text" placeholder="邮政编码">
</div>
</div>
<div class="form-group">
<div class="input-group">
<div class="input-group-addon"><span class="glyphicon glyphicon-globe"></span> </div>
<input class="form-control" name="city" id="city" value="{{city}}" type="text" placeholder="城市">
</div>
</div>
<div class="form-group">
<div class="input-group">
<div class="input-group-addon"><span class="glyphicon glyphicon-globe"></span> </div>
<input class="form-control" name="country" id="country" value="{{country}}" type="text" placeholder="国家/地区">
</div>
</div>
<a type="button" class="btn btn-danger" on-click="{{cancel}}"><span class="glyphicon glyphicon-remove"></span>&nbsp;取消</a>
<a class="btn btn-success" on-click="{{save}}"><span class="glyphicon glyphicon-ok"></span>&nbsp;保存更改</a>
</form>
</div>
<template if="{{edit==true}}">
<div class="col-xs-12 col-sm-6 col-md-6 col-lg-6" style="min-height:500px; border:1px solid #000;">
<div id="contact_map" style="height:500px;"></div>
</div>
</template>
</div>
</div>
</template>
<script type="application/dart" src="add.dart"></script>
</polymer-element>
```

在这个文件中，我们定义了用于添加或编辑联系人的表单字段的 HTML 结构。如果正在编辑联系人，我们还会显示地址位置的谷歌地图结果。最后，我们添加了 Dart 代码文件脚本。

`add.dart` 文件为 `add-contact` Polymer 元素提供了功能。与往常一样，在第一部分中，我们定义了导入以及该 Polymer 元素的 `AddContact` 类，包括其实例变量、构造函数方法以及其他方法。下面你可以找到 `add.dart` 文件的代码。

```
library add_contact;

import 'package:polymer/polymer.dart';
import 'dart:html';
import 'contacts.dart';
import 'dart:async';

/**
 * 将联系人显示为块。
 */
@CustomTag('add-contact')
class AddContact extends PolymerElement {
```



```dart
/// 定义我们是在添加还是编辑联系人。
@observable bool edit = false;

/// 要编辑的项目。
@observable var item;

/// 可观察字段
@observable String fname = '';
@observable String lname = '';
@observable String phone = '';
@observable String email = '';
@observable String address = '';
@observable String zip = '';
@observable String city = '';
@observable String country = '';

/// 信息结果 div 元素
DivElement info;

/// IndexedDb 联系人对象
idbContacts idbC;

/// 构造函数
AddContact.created() : super.created();

void attached() {
  super.attached();
  idbC = new idbContacts();
  info = shadowRoot.querySelector('#info');
  if(edit == true && item != null) {
    idbC.get(item).then((c) {
      fname = c['fname'];
      lname = c['lname'];
      phone = c['phone'];
      email = c['email'];
      address = c['address'];
      zip = c['zip'];
      city = c['city'];
      country = c['country'];
      var full_address = '$address, $zip, $city, $country';
      if(full_address.trim().isNotEmpty) {
        idbC.map(full_address, shadowRoot.querySelector('#contact_map'));
      }
    });
  }
}

/// 保存更改
void save() {
  if(fname.isEmpty) {
    info
      ..classes = ['alert', 'alert-danger']
      ..style.display = 'block'
      ..setInnerHtml('请输入联系人的名字');
    _hide_info();
    return;
  }
  var data = {
    'fname': fname,
    'lname': lname,
    'phone': phone,
    'email': email,
    'address': address,
    'zip': zip,
    'city': city,
    'country': country
  };
  if(edit == false) {
    idbC.add(data).then((id) {
      info
        ..classes = ['alert', 'alert-success']
        ..style.display = 'block'
        ..setInnerHtml('联系人保存成功！');
      _cleanup();
      _hide_info();
    });
  } else {
    idbC.update(item, data).then((_) {
      info
        ..classes = ['alert', 'alert-success']
        ..style.display = 'block'
        ..setInnerHtml('联系人保存成功！');
      _hide_info();
    });
  }
}

/// 取消添加新联系人
void cancel() {
  (this.parentNode as Element)
    ..style.display = 'none'
    ..previousElementSibling.style.display = 'block';
}

/// 清理表单
void _cleanup() {
  fname = '';
  lname = '';
  phone = '';
  email = '';
  address = '';
  zip = '';
  city = '';
  country = '';
}

/// 4 秒后隐藏信息
void _hide_info({int seconds: 4}) {
  new Timer.periodic(new Duration(seconds:seconds), (t) {
    info.style.display = 'none';
    t.cancel();
  });
}
```

当 Polymer 元素加载到 DOM 中时，会执行以下方法，我们利用它来进行声明和初始操作。

```dart
void attached() {
  super.attached();
  idbC = new idbContacts();
  info = shadowRoot.querySelector('#info');
  if(edit == true && item != null) {
    idbC.get(item).then((c) {
      fname = c['fname'];
      lname = c['lname'];
      phone = c['phone'];
      email = c['email'];
      address = c['address'];
      zip = c['zip'];
      city = c['city'];
      country = c['country'];
      var full_address = '$address, $zip, $city, $country';
      if(full_address.trim().isNotEmpty) {
        idbC.map(full_address, shadowRoot.querySelector('#contact_map'));
      }
    });
  }
}
```

如果我们在编辑一个已有联系人，我们会从数据库中检索其信息并显示在表单字段中。此外，我们执行 `idbContacts.map` 函数来获取其地址的谷歌地图。在我们的添加或编辑联系人表单中有两个按钮：一个用于取消操作，另一个用于将信息保存到数据库中。`cancel` 方法绑定到 onClick 事件，它会显示先前加载的网格系统并隐藏 `add-contact` 组件。

```dart
/// 取消添加新联系人
void cancel() {
  (this.parentNode as Element).style.display = 'none';
  (this.parentNode as Element).previousElementSibling.style.display = 'block';
}
```

`save` 方法进行验证，强制用户至少为他们正在添加或编辑的联系人输入一个名字。该方法还根据表单字段构建一个包含所有联系人信息的映射，并判断是添加还是编辑，以分别执行 `idbContacts.add` 方法或 `idbContacts.update` 方法。

```dart
/// 保存更改
void save() {
  if(fname.isEmpty) {
    info
      ..classes = ['alert', 'alert-danger']
      ..style.display = 'block'
      ..setInnerHtml('请输入联系人的名字');
    _hide_info();
    return;
  }
  var data = {
    'fname': fname,
    'lname': lname,
    'phone': phone,
    'email': email,
    'address': address,
    'zip': zip,
    'city': city,
    'country': country
  };
  if(edit == false) {
    idbC.add(data).then((id) {
      info
        ..classes = ['alert', 'alert-success']
        ..style.display = 'block'
        ..setInnerHtml('联系人保存成功！');
      _cleanup();
      _hide_info();
    });
  } else {
    idbC.update(item, data).then((_) {
      info
        ..classes = ['alert', 'alert-success']
        ..style.display = 'block'
        ..setInnerHtml('联系人保存成功！');
      _hide_info();
    });
  }
}
```

该文件还包含两个辅助方法，`_cleanup` 和 `_hide_info`。第一个方法在添加新联系人后执行，用于清理表单字段，以便你可以轻松添加另一个联系人。第二个方法用于自动隐藏向用户显示的操作结果信息消息，如图 30-11 所示。

```dart
/// 清理表单
void _cleanup() {
  fname = '';
  lname = '';
  phone = '';
  email = '';
  address = '';
  zip = '';
  city = '';
  country = '';
}

/// 4 秒后隐藏信息
void _hide_info({int seconds: 4}) {
  new Timer.periodic(new Duration(seconds:seconds), (t) {
    info.style.display = 'none';
    t.cancel();
  });
}
```

![A978-1-4842-0556-3_30_Fig11_HTML.jpg](img/A978-1-4842-0556-3_30_Fig11_HTML.jpg)
图 30-11.

保存联系人更改后显示的消息

如你所见，仅使用三个 Web 组件（每个组件的代码都不超过 150 行）和一个简单而强大的后端操作类，我们就以非常简单的方式，利用现代库和最新的 HTML 技术构建了一个非常强大且结构化的 Web 应用程序。

#### 总结

在本章中，我们学习了如何：

- 集成不同的 Dart 函数来构建一个完整的应用程序
- 使用 Dart 的 Polymer 库构建应用程序的所有界面
- 实现不同 Web 组件之间的互操作
- 为你自定义的 Web 组件创建 HTML 结构
- 使用外部 CSS 文件和 Bootstrap CSS 框架为组件设置样式
- 为你的自定义元素创建控制器
- 使用 Polymer 库的 `attached` 方法在 Web 组件加载到 DOM 后执行操作
- 使用 `shadowRoot` 查询位于 Shadow DOM 元素中的 HTML 元素
- 利用异步编程的强大功能，结合其他库构建应用程序的后端
- 使用 `lawndart` pub 包将所有联系人信息存储到浏览器的 IndexedDb 数据库中
- 使用 `google_maps` pub 包获取地址的位置地图



