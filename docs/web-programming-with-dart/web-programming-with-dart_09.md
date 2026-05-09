# 第 5 部分：Dart 与其他 Web 技术



### 25. 集成 Dart 与 HTML5

本章将介绍什么是文档对象模型（DOM），以及如何使用 `dart:html` 库从 Dart 中对其进行管理。我们将了解 HTML 文档在 `dart:html` 中是如何构建的，以及如何使用 `querySelector` 和 `querySelectorAll` 方法检索元素。随后，我们将探讨 DOM 事件，以及如何创建附加到 DOM 元素上的事件处理器。

在本书中，我们已经看到了一些与 JavaScript 的异同点。Dart 的目标是解决当前 Web 开发中固有的某些问题，因此它使我们能够以更统一、更结构化的方式进行开发，并更有效地调试和维护大型应用程序。

Dart 与 HTML5 和 CSS3 完全集成；它们可以完美地协同工作。在本章中，我们将了解如何在 Dart 应用程序中处理 HTML，如何操作 DOM，并介绍 DOM 事件及其管理方法。

#### 使用 HTML

`dart:html` 库包含了处理 DOM 所需的类和方法。此外，如果你想利用现代浏览器支持的所有 HTML5 API，就必须使用 `dart:html` 以及一些额外的库，例如 `dart:web_audio`、`dart:svg`、`dart:web_gl`、`dart:indexed_db` 和 `dart:web_sql`。

这些库能让你在 Web 应用中处理和合成音频，在各种浏览器中使用可缩放矢量图形，在任何兼容浏览器中渲染交互式 3D 和 2D 图形，通过 IndexedDb 使用键值对管理客户端存储，或者在使用 SQL 变体查询的数据库中存储数据。这些库与 `dart:html` 的核心功能分离存放，以便在我们使用 `dart2js` 编译为 JavaScript 时优化 Dart 应用程序。

##### 什么是 DOM？

DOM 是文档对象模型（Document Object Model），由 W3C 负责制定，可被定义为一种为你提供以下功能的 API：

-   一套用于表示 HTML 和 XML 文档的标准对象集。
-   一个关于如何组合这些对象的标准模型。
-   一个用于访问和操作这些对象的标准接口。

当你处理 HTML 文档时，DOM 就像一棵树，所有的标签或节点都位于其中，共同构成整个文档。每个节点可以包含其他节点，以此类推。这棵树的根是 `document` 对象，而它本身又源自 `window` 对象。

正如你在其他示例中看到的那样，为了使用 Dart HTML 库，必须以如下方式将其导入到你的应用程序中：

```
import 'dart:html';
```

让我们从一些示例开始，看看 Dart 如何与 HTML 文档协同工作。通过使用 Dart Editor 创建的 Web 应用程序及其示例内容，我们可以快速开始工作和测试该库：

```
import 'dart:html';

void main() {
  var text = document.querySelector('#sample_text_id');
  text
    ..text = '欢迎使用 Dart！'
    ..lang = 'EN'
    ..attributes.forEach((k, v) => print('$k: $v'))
    ..style.backgroundColor = '#f87c45';
}
```

我们可以使用 `querySelectorAll` 和 `querySelector` 方法（它们接收一个选择器作为参数）来查找文档中的元素：

```
var text = document.querySelector('#sample_text_id');
```

如果你之前使用过 JavaScript，你会发现这可以极大地简化和统一从 DOM 中操作和检索元素的方式。在 JavaScript 中，我们有 `getElementById`、`getElementByClassName`、`getElementByName` 和 `getElementByTagName` 这些方法。然而，使用这些 Dart 方法，其工作方式更接近于使用 jQuery 框架及其 `$(selector)` 方法。

在 Dart 的早期版本中，`querySelector` 和 `querySelectorAll` 方法被称为 `query` 和 `queryAll`，但后来它们被更改以支持新提出的 HTML5 标准。`querySelector` 和 `querySelectorAll` 方法是 `Document` 类的方法。除了这两个方法之外，`Document` 类还具有与 JavaScript 中相同的用于在文档中定位元素的方法。让我们看几个示例，比较 Dart 中的 `querySelector` 与经典的 JavaScript 方法。

你可以通过元素的 `id` 属性来选择元素：

```
var element = document.querySelector('#sample_text_id');
var element = document.getElementById('sample_text_id');
```

你可以通过元素的 `class` 属性来选择元素：

```
var element = document.querySelector('.class');
var element = document.getElementByClassName('class');
```

你可以通过元素的类型来选择元素：

```
var element = document.querySelector('p');
var element = document.getElementsByTagName('p');
```

你还可以通过元素的 `name` 属性来选择元素：

```
var element = document.querySelector('[name="myName"]');
var element = document.getElementsByName('myName');
```



### 排版后的内容

如你所见，`querySelector` 和 `querySelectorAll` 方法的工作方式始终相同；你只需根据要查找的内容更改选择器字符串即可。`querySelectorAll` 方法返回一个匹配指定选择器的元素列表。每个找到的元素都是一个对象，因此拥有 `dart:html` 中为 DOM 元素定义的所有属性和方法。

使用此方法的另一个巨大优势在于，你将获得内置的 Dart 真实数据类型集合；即 `querySelectorAll` 将返回一个匹配指定选择器的元素列表，因此你可以使用在 `dart:core` 中见过的所有方法来处理 `List` 数据类型。请参见以下内容：

```
var elements = document.querySelectorAll('p').toList(growable: true);
var divs = document.querySelectorAll('div');
elements.addAll(divs);
elements.forEach((el) => print(el.tagName));
```

毫无疑问，这是此库中 Dart 最大的优势之一，因为整个 DOM 都被完美结构化，并且所有元素都被视为原生 Dart 对象，拥有 Dart 的所有属性和方法。当你定位并获取到特定的 DOM 元素后，可以通过以下方式访问其属性、事件和方法。

如果你的文档包含一个 HTML 段落元素，如下所示：

```
<p id="sample_text_id" class="clase" name="myName"></p>
```

在你的 Dart 应用程序中，你可以获取该元素并更改其任何属性，如下所示：

```
var text = document.querySelector('#sample_text_id');
text.text = 'Welcome to Dart !';
text.lang = 'EN';
```

你可以使用 `.` `forEach` 函数显示元素的所有属性，因为元素的属性存储在内置的 Dart `Map` 中：

```
text.attributes.forEach((k, v) => print('$k: $v'));
```

当你使用 Dart Editor 和 `dart:html` 库时，借助自动完成系统，你可以轻松查看和研究一个对象的所有类、方法、属性和事件，如图 25-1 所示。

![A978-1-4842-0556-3_25_Fig1_HTML.jpg](img/A978-1-4842-0556-3_25_Fig1_HTML.jpg)

图 25-1. HTML 对象的自动完成系统

在 `dart:html` 中，所有内容都使用类进行结构化和分类；所有元素都直接继承自 `HtmlElement`，而 `HtmlElement` 本身又继承自基础类 `Element`，后者定义了文档中的任何 HTML 元素，并包含所有元素共有的属性和方法。

随后，每个元素的特性在其各自的类中定义；例如，`InputElement` 的 checked 属性或 `TableElement` 的 `addRow` 方法将在它们各自的类中定义。

得益于这种非常详细的分类，在 HTML 文档中工作时创建元素变得简单且结构化。你可以通过以下方式创建一个段落元素，并使用级联操作符轻松地为多个属性一次性赋值：

```
var myp = new ParagraphElement();
myp..id = 'sample_text_2'
  ..text = 'Welcome to Dart !!'
  ..title = ' Welcome to Dart !!'
  ..lang = 'EN';
```

几乎每个 DOM 元素都有自己的构造函数。因此，如果你想创建一个 `Div` 元素，可以使用 new `DivElement()` 构造函数方法；如果你想创建一个 HTML 表格，则使用 `TableElement()`，依此类推。

> **注意：** 许多较新的 HTML5 元素（如 section、article 等）还没有自己的构造函数。

你已经了解了如何在文档中查找元素以及创建新元素。现在让我们看看如何将元素添加到 DOM 中。正如本章开头提到的，HTML 文档具有树形结构，其中每个元素都是一个节点，并且可以有多个子节点。

`dart:html` 中的 `Element` 类继承自另一个非常重要的类 `Node`，同时实现了另外两个类：`ChildNode` 和 `ParentNode`。这意味着 `Element` 拥有处理文档节点的所有功能，并且由于所有 HTML 元素都直接或间接继承自 `Element`，它们也都拥有此功能。

无论你是在 HTML 文件中创建元素，还是在运行时动态创建它们都没有关系。任何元素都可以看到哪些节点是其子节点，同时也可以看到其父节点是谁，因此你可以通过父节点或子节点在文档中向上或向下导航。

你可以通过这种简单的方式获取一个元素并访问其父元素：

```
var p = document.querySelector('#sample_text_id');
print(p.parent.tagName); // DIV
print(p.parent.id);      // sample_container_id
```

你可以根据需要向上移动任意层级：

```
print(p.parent.parent.tagName);        // BODY
print(p.parent.parent.parent.tagName); // HTML
```

或者，你可以使用 `.children` 或 `.childNodes` 来探索其子元素：

```
var body = document.querySelector('body');
body.children.forEach((el) => print(el.tagName));
body.childNodes.forEach((el) => print(el));
```

这些选项之间的主要区别在于，`.children` 返回一个 `Element` 对象列表，因此提供了这些对象的所有属性和方法；而 `.childNodes` 返回一个 `Node` 对象列表，将文档中的每个元素表示为一个节点。

除了这两种方法之外，文档中的每个元素都有 `.nodes` 方法，该方法返回该元素所有节点的可修改 `Iterable` 集合。因此，通过使用此方法，你可以轻松地将元素添加到文档中：

```
var myp = new ParagraphElement();
myp..id = 'sample_text_2'
  ..text = 'Welcome to Dart !!'
  ..title = 'Welcome to Dart !!'
  ..lang = 'EN';
document.body.nodes.add(myp);
```

如果你想要从 HTML 文档中移除一个元素，只需获取它并执行 `Node` 类中拥有的 `.remove()` 方法即可，该方法存在于所有 HTML 元素中。请看这里：

```
var p = document.querySelector ('# sample_text_id');
p.remove ();
```

如果你愿意，也可以使用 `.replaceWith` 来替换节点，如下所示：

```
var p = document.querySelector('#sample_text_id');
var div = new DivElement()
  ..id='sample_div_id'
  ..text = ' Replacement element';
p.replaceWith(div);
```



#### 事件管理

我们已了解如何查找和获取 DOM 元素、修改元素属性以及删除或添加新元素。现在来看如何管理用户与这些 DOM 元素交互时触发的事件。让我们了解如何向 HTML 文档中的元素添加事件处理程序。

创建一个新的`InputElement`元素并将其添加到主容器中。现在您将向这个新文本框添加事件。本例中，您将处理`onClick`事件。每当用户点击文本框时，就会触发此事件。此外，您还将添加`onKeyUp`事件，当用户在文本框中输入按键时触发。请看以下内容：

```
var input = new TextInputElement()
..id = 'sample_text_input'
..value = '插入值'
..placeholder = '插入值';
// input 元素上的 onClick 事件
input.onClick.listen((event) {
  if (input.value.trim() != '') {
    print(input.value);
  }
});
// input 元素上的 onKeyUp 事件
input.onKeyUp.listen((KeyboardEvent e) {
  print(e.keyCode);
});
var div = document.querySelector('#sample_container_id');
div.nodes.add(input);
```

在该示例中，每当用户在文本框中按下按键，都会显示所按按键的 ASCII 码。每当用户点击输入文本框时，如果文本框有值，您会在输出视图中看到该值。让我们来试用这个网页应用示例。下方是使用 Dart Editor 创建的网页应用示例内容的基本 HTML 结构：

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>第 25 章</title>
<script async type="application/dart" src="chapter_25.dart"></script>
<script async src="packages/browser/dart.js"></script>
<link rel="stylesheet" href="chapter_25.css">
</head>
<body>
<h1>第 25 章</h1>
<p>来自 Dart 的 Hello world!</p>
<div id="sample_container_id">
  <p id="sample_text_id">点我！</p>
</div>
</body>
</html>
```

在这个示例中，我们使用了`element.onEvent.listen`形式在该元素上创建事件处理程序，如下所示：

```
// input 元素上的 onKeyUp 事件
input.onKeyUp.listen((KeyboardEvent e) {
  print(e.keyCode);
});
```

虽然这是创建事件处理程序的首选方式，但还有另一种方法可以实现同样的效果，即使用`element.on['event'].listen`形式。请看此示例：

```
// input 元素上的 onKeyUp 事件
input.on['keyup'].listen((KeyboardEvent e) {
  print(e.keyCode);
});
```

我们将对 HTML 元素进行一些修改，并为它们添加不同的事件。但首先您需要将以下代码添加到 CSS 文件中。本章我们重点讨论 HTML 和 DOM 元素；在第 26 章中，我们将了解如何从 Dart 管理元素的样式属性。以下是所需的代码：

```
.terminal {
  border:1px solid #cecece;
  font-family: Andale Mono, monospace; line-height: 1em;
  font-size:13px;
  float: left;
  width: 100%;
  max-height:210px;
  min-height:210px;
  background:#ddd;
  padding:10px;
  line-height:1.5em;
  color: #63de00!important;
  overflow-y:scroll;
}
```

这将是一个小型应用，演示如何使用构造函数创建新元素、修改某些属性、添加事件处理程序以及将这些元素添加到 DOM 中。请看以下内容：

```
import 'dart:html';
import 'dart:math' as Math;

void main() {
  // 使用 querySelector 的不同方式
  var body = document.querySelector('body');
  print(body.innerHtml);
  var h1 = body.querySelector('h1');
  var p = body.querySelector('p');
  var sc = body.querySelector('#sample_container_id');
  var sp = sc.querySelector('#sample_text_id');
  // 更改 h1 文本
  h1.text = '整合 Dart 与 HTML';
  // 更改 p 文本
  p.text = '这是一个使用 DART 操作 DOM 元素的示例';
  // 清空 p#sample_text_id 文本
  sp.text = '';
  // 创建新元素
  var input = new InputElement()
    ..id = 'autocomplete'
    ..name = 'autocomplete'
    ..type = 'text'
```


```dart
`..placeholder = 'Type to search'`
`..width = 40;`
`var btnSearch = new ButtonElement()`
  `..id = 'btn_search'`
  `..name = 'btn_search'`
  `..text = 'Search!';`
`var btnClear = new ButtonElement()`
  `..id = 'btn_clear'`
  `..name = 'btn_clear'`
  `..text = 'Clear';`
`var br = new BRElement();`
`var display = new DivElement()`
  `..id = 'display'`
  `..classes  = ['terminal'];`

`// Setting event handlers.`
`input.onKeyUp.listen((KeyboardEvent e) {`
  `var value = e.keyCode.toString();`
  `showText(display, 'Type: ${value}');`
  `if(e.keyCode == KeyCode.ENTER) {`
    `showText(display, 'Searching: ${input.value.toString()} ...');`
  `}`
  `if(e.keyCode == KeyCode.ESC) {`
    `input.value = '';`
    `display.nodes.clear();`
  `}`
`});`

`btnSearch.onClick.listen((e) {`
  `if(input.value.trim() == '') {`
    `showText(display, 'Nothing to search !');`
  `} else {`
    `showText(display, 'Searching: ${input.value.toString()} ...');`
  `}`
`});`

`btnClear.onClick.listen((e) {`
  `input.value = '';`
  `display.nodes.clear();`
`});`

`// Adding new elements to DOM`
`sp.nodes.addAll([ input, btnSearch, btnClear, br, display]);`
`}`

`showText(display, value) {`
  `// adding new ParagraphElement with the value to the display DIV.`
  `display.nodes.add(new ParagraphElement()..text=value);`
  `// Autoscroll for the display DIV.`
  `var scrollHeight = Math.max(display.scrollHeight, window.innerHeight);`
  `display.scrollTop = scrollHeight - display.clientHeight;`
`}`
```

首次运行此应用程序时，您将看到图 25-2 所示的窗口。请注意元素的新文本内容。

![A978-1-4842-0556-3_25_Fig2_HTML.jpg](img/A978-1-4842-0556-3_25_Fig2_HTML.jpg)

**图 25-2.** 示例 Dart 应用程序中的新元素

在文本搜索输入框中开始输入，您将在灰色底部面板中看到您正在键入的字符代码。如果按下回车键或点击`Search!`按钮，您应该会看到`Searching`消息，如图 25-3 所示。`Clear`按钮用于清除底部面板。

![A978-1-4842-0556-3_25_Fig3_HTML.jpg](img/A978-1-4842-0556-3_25_Fig3_HTML.jpg)

**图 25-3.** 在输入框中输入并在底部面板显示结果

从这些示例中可以看出，使用 Dart 创建带有事件处理程序的新元素，然后将这些元素添加到文档中非常容易。我们展示了几个使用`onKeyup`和`onClick`事件处理程序的示例；然而，每个 HTML 元素都有大量我们可以使用的事件。这里列出 HTML 元素所有可用的事件：

```dart
`onAbort`
`onBeforeCopy`
`onBeforeCut`
`onBeforePaste`
`onBlur`
`onChange`
`onClick`
`onContextMenu`
`onCopy`
`onCut`
`onDoubleClick`
`onDrag`
`onDragEnd`
`onDragEnter`
`onDragLeave`
`onDragOver`
`onDragStart`
`onDrop`
`onError`
`onFocus`
`onInput`
`onInvalid`
`onKeyDown`
`onKeyPress`
`onKeyUp`
`onLoad`
`onMouseDown`
`onMouseEnter`
`onMouseLeave`
`onMouseMove`
`onMouseOut`
`onMouseOver`
`onMouseUp`
`onMouseWheel`
`onPaste`
`onReset`
`onScroll`
`onSearch`
`onSelect`
`onSelectStart`
`onSubmit`
`onTouchCancel`
`onTouchEnd`
`onTouchEnter`
`onTouchLeave`
`onTouchMove`
`onTouchStart`
`onTransitionEnd`
`onFullscreenChange`
`onFullscreenError`
```

`listen()`方法返回事件订阅（`StreamSubscription`），在应用程序中处理处理程序时，您可以使用`pause()`、`resume()`或`cancel()`方法来暂停、恢复或取消该订阅。

我们将向示例应用程序添加一个新按钮。这个新按钮将允许我们监听在输入搜索框中键入的字符，或者监听对“搜索”或“清除”按钮的点击。我们还可以使用此按钮暂停监听：

```dart
import 'dart:html';
import 'dart:math' as Math;

void main() {
  // Different ways to use querySelector.
  var body = document.querySelector('body');
  print(body.innerHtml);
  var h1 = body.querySelector('h1');
  var p = body.querySelector('p');
  var sc = body.querySelector('#sample_container_id');
  var sp = sc.querySelector('#sample_text_id');

  // Change h1 text.
  h1.text = 'Integrating Dart and HTML';
  // Change p text.
  p.text = 'This is an example of using DOM elements from DART';
  // Cleanup p#sample_text_id text.
  sp.text = '';

  // Creating new Elements.
  var input = new InputElement()
    ..id = 'autocomplete'
    ..name = 'autocomplete'
    ..type = 'text'
    ..placeholder = 'Type to search'
    ..width = 40;

  var btnSearch = new ButtonElement()
    ..id = 'btn_search'
    ..name = 'btn_search'
    ..text = 'Search!';

  var btnClear = new ButtonElement()
    ..id = 'btn_clear'
    ..name = 'btn_clear'
    ..text = 'Clear';

  var btnEvents = new ButtonElement()
    ..id = 'btnEvents'
    ..name = 'btnEvents'
    ..text = 'Events Off';

  var br = new BRElement();
  var display = new DivElement()
    ..id = 'display'
    ..classes  = ['terminal'];

  // Setting event handlers.
  var ss_keyup = input.onKeyUp.listen((KeyboardEvent e) {
    var value = e.keyCode.toString();
    showText(display, 'Type: ${value}');
    if(e.keyCode == KeyCode.ENTER) {
      showText(display, 'Searching: ${input.value.toString()} ...');
    }
    if(e.keyCode == KeyCode.ESC) {
      input.value = '';
      display.nodes.clear();
    }
  });

  var ss_cs = btnSearch.onClick.listen((e) {
    if(input.value.trim() == '') {
      showText(display, 'Nothing to search !');
    } else {
      showText(display, 'Searching: ${input.value.toString()} ...');
    }
  });

  var ss_cc = btnClear.onClick.listen((e) {
    input.value = '';
    display.nodes.clear();
  });

  // On/Off events.
  btnEvents.onClick.listen((e) {
    if(btnEvents.text.toLowerCase().contains('off')) {
      btnEvents.text = 'Events On';
      ss_keyup.pause();
      ss_cs.pause();
      ss_cc.pause();
    } else {
      btnEvents.text = 'Events Off';
      ss_keyup.resume();
      ss_cs.resume();
      ss_cc.resume();
    }
  });

  // Adding new elements to DOM
  sp.nodes.addAll([ input, btnSearch, btnClear, btnEvents, br, display]);
}

showText(display, value) {
  // adding new ParagraphElement with the value to the display DIV.
  display.nodes.add(new ParagraphElement()..text=value);
  // Autoscroll for the display DIV.
  var scrollHeight = Math.max(display.scrollHeight, window.innerHeight);
  display.scrollTop = scrollHeight - display.clientHeight;
}
```

运行此应用程序时，输入文本和按钮的事件处理程序将被激活。点击新的`Events Off`按钮后，所有事件将被暂停，并且我们的按钮标签将更改为`Events On`，如图 25-4 所示。如果您现在点击`Events On`按钮，所有事件处理程序将恢复运行。

![A978-1-4842-0556-3_25_Fig4_HTML.jpg](img/A978-1-4842-0556-3_25_Fig4_HTML.jpg)

**图 25-4.** 在应用程序中暂停事件

#### 总结

在本章中，我们学习了：

*   什么是 DOM
*   如何使用`dart:html`从 Dart 管理 DOM
*   HTML 文档在`dart:html`中的结构方式
*   如何使用`querySelector`和`querySelectorAll`方法检索元素
*   如何使用父元素或子元素方法（例如`parent`和`children`）在整个文档中向上或向下移动
*   如何向 HTML 文档添加元素
*   如何管理和更改元素属性
*   如何创建附加到 DOM 元素的事件处理程序
*   如何暂停、恢复和取消附加到 DOM 元素的事件处理程序



### 26. 整合 Dart 与 CSS

本章将介绍 CSS 以及如何在 Dart 中使用 CSS。我们将了解如何操控元素的样式属性，以及如何为元素添加或移除 CSS 类。随后，我们会学习如何将这一技能与事件处理器结合，在事件触发时改变元素的外观。最后，我们将展示如何在 Dart 应用中整合 CSS 创建视觉效果。

过去很长一段时间，开发仅限于使用 HTML 标签创建文档，并时常在 HTML 元素内部嵌入 JavaScript 脚本和样式，以改变元素的外观、颜色和格式。

CSS（层叠样式表）应运而生，旨在更好地结构化 HTML 文档并简化维护工作。这些 CSS 样式表允许你将文档元素的样式分离出来。与 HTML 一样，CSS 也在快速演进以支持更新更强的功能；CSS3 中的所有新特性同样受到 Dart 的支持。现在，我们来探讨 Dart 与 CSS，以及 Dart 如何管理元素的样式属性。

> **注解**
>
> 探究 CSS 语法本身不在本书讨论范围之内。全面介绍 CSS 语法需要一整本书的篇幅。如果你想加深对 CSS 的了解，可以从 W3C 网站开始：[`http://www.w3.org/Style/CSS/`](http://www.w3.org/Style/CSS/)。

#### 操作 CSS

如你所知，Dart 提供了高度结构化的 HTML 文档和元素，因此我们可以轻松访问元素的样式属性，无论这些属性是在文档中直接定义，还是在外部 CSS 文件中定义。让我们看一些 CSS 操作的示例，并了解 Dart 如何通过简单且定义明确的机制，以一致统一的方式处理这些属性。你可以使用元素的`style`属性从 Dart 访问与 HTML 元素样式相关的所有属性，Dart 编辑器会显示所有可用的样式属性，如图 26-1 所示。

![A978-1-4842-0556-3_26_Fig1_HTML.jpg](img/A978-1-4842-0556-3_26_Fig1_HTML.jpg)

**图 26-1.** 访问 HTML 元素的样式属性

关于 CSS 的一切都在`dart:html`中的`CSSStyleDeclaration`类中结构化，所有 HTML 元素都具有`style`属性来访问可用的样式属性。

从一个使用 Dart 编辑器创建、包含示例内容的新 Web 应用开始，让我们更改`#sample_text_id`段落的背景色、字体颜色和字体大小。

```
var p = document.querySelector('#sample_text_id');

p
  ..text = 'CSS 背景测试';
  ..style.backgroundColor = '#459fc2';
  ..style.color = '#fff';
  ..style.fontSize = '10pt';
```

如果你在 Dartium 中运行这段代码，你将看到如图 26-2 所示的结果。

![A978-1-4842-0556-3_26_Fig2_HTML.jpg](img/A978-1-4842-0556-3_26_Fig2_HTML.jpg)

**图 26-2.** 运行着操控元素样式的 Dart 应用的 Dartium

你可能已经猜到，从 Dart 中可以操作 HTML 元素的任何样式属性，但如果想要完美地结构化一切并使其易于维护，你必须分离 HTML、CSS 和 Dart 代码。在同一应用中，我们将编辑 Dart 编辑器创建新 Web 应用时生成的 CSS 文件，并创建一个 CSS 样式类，以便随后从 Dart 应用到我们的元素上。对于我们的段落元素，我们将创建带有不同样式的不同 CSS 类。下面你可以看到我们的示例应用的新 CSS 文件，其中包含新的`success`、`error`和`warning`样式类。

```
body {
  background-color: #F8F8F8;
  font-family: 'Open Sans', sans-serif;
  font-size: 14px;
  font-weight: normal;
  line-height: 1.2em;
  margin: 15px;
}

h1, p {
  color: #333;
}

#sample_container_id {
  width: 80%;
  height: 50px;
  position:relative;
}

#sample_text_id {
  font-size: 24pt;
  text-align: center;
  margin-top: 14px;
}

.success {
  background: #E6EFC2 5px 5px;
  padding: 1em;
  padding-left: 3.5em;
  border: 2px solid #C6D880;
  color: #529214;
}

.error {
  background: #FBE3E4 5px 5px;
  padding: 1em;
  padding-left: 3.5em;
  border: 2px solid #FBC2C4;
  color: #D12F19;
}

.warning {
  background: #FFF6BF 5px 5px;
  padding: 1em;
  padding-left: 3.5em;
  border: 2px solid #FFD324;
  color: #817134;
}
```

这个测试应用的 HTML 代码将如下所示。

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>第 26 章</title>
  <script async type="application/dart" src="chapter_26.dart"></script>
  <script async src="packages/browser/dart.js"></script>
  <link rel="stylesheet" href="chapter_26.css">
</head>
<body>
  <h1>第 26 章</h1>
  <p>来自 Dart 的问候，世界！</p>
  <div id="sample_container_id">
    <p id="sample_text_id">点击按钮！</p>
  </div>
</body>
</html>
```

现在，在我们的示例 Dart 应用中，我们将添加一些按钮，当点击它们时会改变我们 HTML 文档的样式。

```
import 'dart:html';

void main() {
  // 获取容器和段落元素
  var container = document.querySelector('#sample_container_id');
  var p = document.querySelector('#sample_text_id');

  // 创建新按钮并附加 onClick 事件处理器
  var btn1 = new ButtonElement()
    ..id = 'btn1'
```


```dart
..text = ' 错误 '
..onClick.listen((event){
container.classes
..clear()
..add('error');
p.text = '这是一条错误消息！';
});

var btn2 = new ButtonElement()
..id = 'btn2'
..text = '警告'
..onClick.listen((event) {
container.classes
..clear()
..add('warning');
p.text = '这是一条警告消息！';
});

var btn3 = new ButtonElement()
..id = 'btn3'
..text = '确定'
..onClick.listen((event) {
container.classes
..clear()
..add('success');
p.text = '这是一条确认消息';
});

// 将新按钮添加到文档中
document.body.nodes.addAll([btn1, btn2, btn3]);
}
```

如果你运行这个应用程序并点击任意按钮，就会看到段落文本如何变化，以及我们如何应用之前在 CSS 中定义的新样式类，从而改变容器元素的外观。你可以在图 26-3、26-4 和 26-5 中看到结果。

![A978-1-4842-0556-3_26_Fig5_HTML.jpg](img/A978-1-4842-0556-3_26_Fig5_HTML.jpg)

图 26-5.

点击 OK 按钮

![A978-1-4842-0556-3_26_Fig4_HTML.jpg](img/A978-1-4842-0556-3_26_Fig4_HTML.jpg)

图 26-4.

点击 ALERT 按钮

![A978-1-4842-0556-3_26_Fig3_HTML.jpg](img/A978-1-4842-0556-3_26_Fig3_HTML.jpg)

图 26-3.

点击 ERROR 按钮

Dart 代码处理了按钮的点击事件，移除容器之前设置的所有类，然后添加对应的新类。

```dart
var btn2 = new ButtonElement()
..id = 'btn2'
..text = '警告'
..onClick.listen((event) {
container.classes
..clear()
..add('warning');
p.text = '这是一条警告消息！';
});
```

我们可以利用在函数章节中学到的知识，重写上述代码，使事件处理更加简洁。因此，`btn1` 可以改写为：

```dart
var addClass = (String cls, String msg) => (event) {
container.classes
..clear()
..add(cls);
p.text = msg;
};

var btn1 = new ButtonElement()
..id = 'btn1'
..text = ' 错误 '
..onClick.listen(addClass('error','这是一条错误消息！'));
```

我们创建了一个名为 `addClass` 的新函数，它接受 `cls` 和 `msg` 作为参数，然后将这个函数用作事件处理程序。所有 HTML 元素都有 `classes` 属性。这个方法让我们能够将 CSS 类应用于该元素，或者使用它来添加新的类。该属性代表元素的一组 CSS 类，你可以通过这些方法进行操作。

* `toggle` 如果元素没有某个类则添加它，如果元素已分配该类则移除它。
* `contains` 检查某个样式类是否已分配给该元素。
* `add` 向元素添加一个样式类。
* `addAll` 向元素添加多个类。
* `remove` 移除元素的一个类。
* `removeAll` 移除给定元素的所有类。

在前面的示例中，我们对容器的 `classes` 属性使用了 `clear()` 和 `add()` 方法。现在我们来看看 `toggle()` 方法如何工作，以及如何向应用程序添加一个新按钮。我们将新的 `toggle` 类添加到 CSS 文件中。

```css
.toggle {
background: #cbe0f4 5px 5px;
padding: 1em;
padding-left: 3.5em;
border: 2px solid #96b6d3;
color: #286eae;
}
```

在我们的 Dart 应用程序中，我们添加一个带有“切换”标签的新按钮。我们附加 `onClick` 事件处理程序，最后将这个新按钮添加到文档中。

```dart
var btn4 = new ButtonElement()
..id = 'btn4'
..text = '切换'
..onClick.listen((event) {
container.classes.toggle('toggle');
p.text = '切换！';
});

document.body.nodes.add(btn4);
```

这段代码创建了一个显示“切换！”文本的新按钮，如果容器没有 `toggle` 类则添加它，如果已经添加则移除它（图 26-6）。反复点击这个新按钮，并与其他按钮配合使用，观察这个属性的工作方式。

![A978-1-4842-0556-3_26_Fig6_HTML.jpg](img/A978-1-4842-0556-3_26_Fig6_HTML.jpg)

图 26-6.

点击新的 Toggle 按钮

#### 视觉特效

（尤其是在 jQuery 普及之后）越来越多地看到网页使用简单优雅的动画来吸引用户。如果我们结合 HTML5、CSS3 和 Dart 的潜力，就能快速轻松地制作出非常引人注目的视觉特效。让我们来看一些例子。


##### 淡入与淡出

我们将在 HTML 文档中添加两个按钮，通过淡入或淡出效果，以引人注目的方式向用户显示或隐藏一条消息。

我们创建一个名为 `fade.css` 的文件，其中包含这些简单的 CSS 类。

```css
body {
  background-color: #F8F8F8;
  font-family: 'Open Sans', sans-serif;
  font-size: 14px;
  font-weight: normal;
  line-height: 1.2em;
  margin: 15px;
}

.message {
  background: #cbe0f4 5px 5px;
  padding: 1em;
  padding-left: 3.5em;
  border: 2px solid #96b6d3;
  color: #286eae;
  opacity: 0;
}

.fade-in {
  opacity: 1;
  -webkit-transition: opacity 1s ease-in;
  -moz-transition: opacity 1s ease-in;
  -o-transition: opacity 1s ease-in;
  -ms-transition: opacity 1s ease-in;
  transition: opacity 1s ease-in;
}

.fade-out {
  opacity: 0;
  -webkit-transition: opacity 1s ease-out;
  -moz-transition: opacity 1s ease-out;
  -o-transition: opacity 1s ease-out;
  -ms-transition: opacity 1s ease-out;
  transition: opacity 1s ease-out;
}
```

在这个新的 `fade.css` 文件中，我们添加了一个用于定义文档主体样式的类，一个用于定义消息样式的类，以及另外两个用于实现淡入（出现）和淡出（消失）效果的类。

创建另一个名为 `fade.html` 的文件，内容如下。你会看到这与允许 Dart Editor 创建新 Web 应用的示例非常相似。

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>第 26 章 - 淡入 淡出</title>
    <script async type="application/dart" src="fade.dart"></script>
    <script async src="packages/browser/dart.js"></script>
    <link rel="stylesheet" href="fade.css">
  </head>
  <body>
    <div id="sample_container_id">
      <p id="sample_text_id"></p>
    </div>
  </body>
</html>
```

最后，下面是我们添加了功能代码的 `fade.dart` 文件。

```dart
import 'dart:html';

void main() {
  var p = document.querySelector('#sample_text_id')
       ..classes.add('message')
       ..text = 'Welcome to Dart !';

  var btn1 = new ButtonElement()
     ..id = 'show'
     ..text = '显示'
     ..onClick.listen((e) {
       p.classes.retainWhere((c) => c=='message');
       p.classes.add('fade-in');
     });

  var btn2 = new ButtonElement()
     ..id = 'hide'
     ..text = '隐藏'
     ..onClick.listen((e) {
       p.classes.retainWhere((c) => c=='message');
       p.classes.add('fade-out');
  });

  document.body.nodes.addAll([btn1, btn2]);
}
```

首先，和往常一样，我们必须进行必要的导入。因为我们将会使用 CSS 样式和 DOM 元素，所以需要引入 `dart:html` 库。接着，我们获取段落元素，添加一条消息并设置 CSS `message` 类。最后，我们创建两个按钮，一个用于显示消息，另一个用于隐藏消息。我们将这两个按钮添加到了文档中。

如果你运行这个示例，你将看到点击“显示”按钮消息出现，点击“隐藏”按钮消息消失，从而实现了漂亮的淡入淡出效果。你可以在图 26-7 中看到淡入效果，在图 26-8 中看到淡出效果。

![A978-1-4842-0556-3_26_Fig8_HTML.jpg](img/A978-1-4842-0556-3_26_Fig8_HTML.jpg)

图 26-8. 点击“隐藏”按钮的淡出效果

![A978-1-4842-0556-3_26_Fig7_HTML.jpg](img/A978-1-4842-0556-3_26_Fig7_HTML.jpg)

图 26-7. 点击“显示”按钮的淡入效果

#### 闪烁效果

现在我们将创建一个消息闪烁效果。我们将创建一个红色圆形，并在其中放入未读消息的数量。我们会实现一个小的闪烁效果，向用户显示该数字并吸引他们的注意力。

这次我们将创建一个名为 `flash.css` 的文件，包含以下类。

```css
body {
  background-color: #F8F8F8;
  font-family: 'Open Sans', sans-serif;
  font-size: 14px;
  font-weight: normal;
  line-height: 1.2em;
  margin: 15px;
}

.inbox {
  width: 50px;
  height: 50px;
  background-color: red;
  border-radius: 100%;
  text-align: center;
}

.msg {
  position: relative;
  top: 15px;
  color: #ffffff;
  font-family: Verdana;
  font-size: 20pt;
  font-weight: bold;
  -webkit-transition: font-size 1s ease-in-out;
  -moz-transition: font-size 1s ease-in-out;
  -o-transition: font-size 1s ease-in-out;
  transition: font-size 1s ease-in-out;
}

.enlarge {
  font-size: 29pt;
}
```

这些类定义了 `body` 文档元素的样式。`inbox` 类定义了包含待读消息数量的红色圆形。`msg` 类定义了 `inbox` 内数字的样式。最后，`enlarge` 使数字的字体大小从 20pt 增加到 29pt。

`flash.html` 文件将在其内部显示前面示例的 div 容器；我们拥有显示消息数量的段落元素。你的 `flash.html` 文件将如下所示。

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width, initial-scale=1">
    <title>第 26 章 - 闪烁消息</title>
    <script async type="application/dart" src="flash.dart"></script>
    <script async src="packages/browser/dart.js"></script>
    <link rel="stylesheet" href="flash.css">
  </head>
  <body>
    <div id="sample_container_id">
      <p id="sample_text_id" class="inbox">
        <span id="messages" class="msg">2</span>
      </p>
    </div>
  </body>
</html>
```

而我们的 Dart 代码将如此简单。

```dart
import 'dart:html';
import 'dart:async';

void main() {
  var msg = document.querySelector('#messages');
  var timer = new Timer.periodic(new Duration(seconds: 1), (_){
     msg.classes.toggle('enlarge');
  });
}
```

我们获取包含待读消息数量的元素，并创建一个 `Timer` 对象，该对象每 2 秒重复一次。要使用这些对象，我们必须导入 `dart:async` 库。每次此进程运行时，它都会向该元素添加或移除 `enlarge` 类，从而导致消息数字放大或缩小其尺寸，以模拟闪烁效果。

最终结果是，消息数量具有非常柔和的闪烁效果，以吸引用户的注意力，如图 26-9 所示。

![A978-1-4842-0556-3_26_Fig9_HTML.jpg](img/A978-1-4842-0556-3_26_Fig9_HTML.jpg)

图 26-9. 使待读未读消息数量闪烁的效果



##### 展开与折叠项目

你在许多网站上都见过另一种有趣且实用的视觉效果：信息块的展开或折叠。在信息量很大的文档中，让用户能够显示或隐藏信息块是非常有用的，这样他们可以阅读某些部分的更多信息，而将其他部分隐藏起来。这样一来，我们可以在文档中加载大量信息，而不会损失易用性和可导航性。让我们看看如何使用 Dart、HTML5 和 CSS3 来实现这种效果。

首先，创建一个包含以下内容的 `block.html` 文件。

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>第 26 章 - 展开与折叠</title>
<script async type="application/dart" src="block.dart"></script>
<script async src="packages/browser/dart.js"></script>
<link rel="stylesheet" href="block.css">
</head>
<body>
<div id="libraries" class="block">
<h2><div class="arrow-right"></div>Dart SDK 库</h2>
<ul>
<li>dart:async</li>
<li>dart:collections</li>
<li>dart:convert</li>
<li>dart:core</li>
<li>dart:html</li>
<li>dart:indexed_db</li>
<li>dart:io</li>
<li>dart:isolate</li>
<li>dart:js</li>
<li>dart:math</li>
<li>dart:mirrors</li>
<li>dart:profiler</li>
<li>dart:svg</li>
<li>dart:typed_data</li>
<li>dart:web_audio</li>
<li>dart:web_gl</li>
<li>dart:web_sql</li>
</ul>
</div>
<div id="events" class="block">
<h2><div class="arrow-right"></div>Dart DOM 事件</h2>
<ul>
<li>onAbort</li>
<li>onBeforeCopy</li>
<li>onBeforeCut</li>
<li>onBeforePaste</li>
<li>onBlur</li>
<li>onChange</li>
<li>onClick</li>
<li>onContextMenu</li>
<li>onCopy</li>
<li>onCut</li>
<li>onDoubleClick</li>
<li>onDrag</li>
<li>onDragEnd</li>
<li>onDragEnter</li>
<li>onDragLeave</li>
<li>onDragOver</li>
<li>onDragStart</li>
<li>onDrop</li>
<li>onError</li>
<li>onFocus</li>
<li>onInput</li>
<li>onInvalid</li>
<li>onKeyDown</li>
<li>onKeyPress</li>
<li>onKeyUp</li>
<li>onLoad</li>
<li>onMouseDown</li>
<li>onMouseEnter</li>
<li>onMouseLeave</li>
<li>onMouseMove</li>
<li>onMouseOut</li>
<li>onMouseOver</li>
<li>onMouseUp</li>
<li>onMouseWheel</li>
<li>onPaste</li>
<li>onReset</li>
<li>onScroll</li>
<li>onSearch</li>
<li>onSelect</li>
<li>onSelectStart</li>
<li>onSubmit</li>
<li>onTouchCancel</li>
<li>onTouchEnd</li>
<li>onTouchEnter</li>
<li>onTouchLeave</li>
<li>onTouchMove</li>
<li>onTouchStart</li>
<li>onTransitionEnd</li>
<li>onFullscreenChange</li>
<li>onFullscreenError</li>
</ul>
</div>
</body>
</html>
```

我们创建了两个 `div` 容器（`libraries` 和 `events`）。在其中，我们创建了一个 `h2` 元素（标题），然后分别是 Dart SDK 库和 DOM 事件的列表。在 `h2` 元素内部，我们又添加了一个带有 `arrow-right` 类的 `div`。这个类将显示一个指向右方的箭头。使用 CSS3 我们可以做到这一点，而无需使用图片。

然后，创建一个包含这些类的 `block.css` 文件。

```
body {
background-color: #F8F8F8;
font-family: 'Open Sans', sans-serif;
font-size: 14px;
font-weight: normal;
line-height: 1.2em;
margin: 15px;
}
.block {
margin: 20px;
}
.block h2 {
font-size: 18px;
display: block;
padding-left: 30px;
padding-left: 32px;
margin: 0;
color: #628066;
text-decoration: none;
font-weight: normal;
border-bottom: 1px solid #628066;
}
.block ul {
color: #628066;
border: 1 px solid #628066;
background-color: #B0E5B8;
margin-top: 0px;
margin-left: 25px;
}
.hide {
display:none;
}
.arrow-down {
width: 0;
height: 0;
border-left: 7px solid transparent;
border-right: 7px solid transparent;
border-top: 7px solid #000000;
float:left;
margin-right: 7px;
cursor: pointer;
}
.arrow-right {
width: 0;
height: 0;
border-top: 7px solid transparent;
border-bottom: 7px solid transparent;
border-left: 7px solid #000000;
float:left;
margin-right: 7px;
cursor: pointer;
}
```

我们为 `body`、`h2` 和 `ul` 元素设置了样式，并创建了三个额外的样式类：一个用于隐藏列表，以及两个箭头类（一个指向下方，一个指向右方）。

最后，创建一个 `block.dart` 文件并添加以下代码。

```
import 'dart:html';
void main() {
var libs = document.querySelector('#libraries');
var libs_list = libs.querySelector('ul');
libs_list.classes.add('hide');
libs.onClick.listen((e) {
var arrow = libs.querySelector('h2 div');
arrow.classes.toggleAll(['arrow-right', 'arrow-down']);
libs_list.classes.toggle('hide');
});
var events = document.querySelector('#events');
var events_list = events.querySelector('ul');
events_list.classes.add('hide');
events.onClick.listen((e) {
var arrow = events.querySelector('h2 div');
arrow.classes.toggleAll(['arrow-right', 'arrow-down']);
events_list.classes.toggle('hide');
});
}
```

这段简单的代码获取了主要的 `libraries` 或 `events div` 容器元素以及其中的项目列表。它向列表添加了 `hide` 类，这样在网页首次加载时它们是不可见的，并且为 `div` 容器添加了一个 `onClick` 事件处理程序。如你所见，我们在 `libraries` 容器和 `events div` 容器中重复了代码。可以想象，你可以通过使用一个函数来修改代码，对作为参数传递的容器元素执行相同的操作。当你点击 `div` 时，它会将指向右方的箭头变为指向下方的箭头，并显示事件或库的项目列表。

在图 26-10、26-11 和 26-12 中，你可以看到这种效果。

![A978-1-4842-0556-3_26_Fig12_HTML.jpg](img/A978-1-4842-0556-3_26_Fig12_HTML.jpg)

图 26-12. 显示展开的 Dart DOM 事件列表

![A978-1-4842-0556-3_26_Fig11_HTML.jpg](img/A978-1-4842-0556-3_26_Fig11_HTML.jpg)

图 26-11. 显示展开的 Dart SDK 库列表

![A978-1-4842-0556-3_26_Fig10_HTML.jpg](img/A978-1-4842-0556-3_26_Fig10_HTML.jpg)

图 26-10. 显示两个可折叠列表（库和事件）的元素

#### 总结

在本章中，我们学习了：

*   什么是 CSS
*   如何从 Dart 中操作 CSS
*   如何操控元素的样式属性，以及如何管理 HTML 元素的 CSS 类
*   如何将 CSS 与事件处理程序结合，以便在事件发生时改变 DOM 元素的外观
*   如何通过将 CSS 与 Dart 集成，在你的 Dart 应用程序中创建视觉效果

