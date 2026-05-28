# 下载与设置 jQuery

现在该搭建我们的开发环境了。下载 jQuery 比烤蛋糕要简单得多。在你的网页上开始使用 jQuery 有多种方式。你可以：

* 从 `jQuery.com` 下载 jQuery 库
* 从内容分发网络（CDN）引入 jQuery，例如 Google 的 CDN
* 从 Git 仓库克隆一份 jQuery 副本

我们将在接下来的章节中逐一介绍这些方法。

**注意：** 你可以选择 jQuery 的压缩版或非压缩版。经过压缩和精简的产品版本适用于生产环境；文件更小意味着网络传输的数据量更少，因此网站加载速度更快。未经压缩、可读性好的开发版本则适合测试或开发环境。

### 从官方网站下载

从官方网站下载 jQuery 库非常简单。你可以从 [`http://jquery.com`](http://jquery.com/) 获取。如果不确定该下载哪个版本，请下载网站上最新的稳定版本。但是，如果你的代码需要兼容 IE8 或更早版本，jQuery 官方建议使用 jQuery 1.x。图 2-2 展示了 jQuery 下载页面。

![A978-1-4842-0787-1_2_Fig2_HTML.jpg](img/A978-1-4842-0787-1_2_Fig2_HTML.jpg)

图 2-2. 下载 jQuery

jQuery 库是一个单独的 JavaScript 文件，现在你需要在代码中使用 `<script>` 标签来引用它。例如：

```html
<head>
<script src="jquery-1.11.1.min.js"></script>
</head>
```

**注意：** 关于脚本标签在网页中的放置位置，你需要做出一个决定。对于那些你希望在页面完全下载到客户端计算机后执行（或准备好执行）的任务，老旧的浏览器会要求你将脚本标签放在 body 标签的结束位置之后，这样当 JavaScript（或 jQuery）活动开始发生时，每一个 DOM 元素都必须已被下载。精通 JavaScript 的人会建议添加事件监听器，以便在 DOM 加载完成后启动 DOM 操作（或者使用 `$(document).ready()`）。但这是一种合成解决方案，并且会增加额外的编程复杂性。

现代浏览器也支持在脚本标签本身中使用 `async` 和 `defer` 属性。`async` 属性使脚本加载过程异步化：哪个脚本先被获取，就先执行哪个。`defer` 属性的工作方式略有不同，尽管目标相同：脚本按照它们被指定的顺序执行，但浏览器不会被阻塞。对这两个属性的讨论超出了本书的范围，但如果你对这两个概念的更多细节感兴趣，可以查阅 Mozilla 开发者网络（MDN）上的内容，地址为 [`https://developer.mozilla.org/en/docs/Web/HTML/Element/script`](https://developer.mozilla.org/en/docs/Web/HTML/Element/script)。

### 从 CDN 引入 jQuery

如果你想从 CDN（例如 jQuery 或 Google 的 CDN）引入 jQuery，你需要通过 URL 直接引用该文件，如下所示：

```html
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
```

你也可以使用来自 [`http://code.jquery.com`](http://code.jquery.com/) 的 jQuery CDN。

```html
<script src="//code.jquery.com/jquery-1.11.0.min.js"></script>
```

**提示：** 如果你想查看所有可用的 jQuery 版本和文件，请访问 [`http://code.jquery.com`](http://code.jquery.com/)。

### 从 GitHub 克隆

假设你已经有权限访问 GitHub，你可以通过命令行连接到仓库，并发出以下命令来克隆一份副本：

```bash
$ git clone git://github.com/jquery/jquery.git
```

**注意：** 如果你想检出并构建特定版本的 jQuery，假设是 1.11.0 版本，则使用 `$ git checkout 1.11.0`。

## jQuery 基础

下载好 jQuery 之后，我们准备继续前进，通过了解 jQuery 基础知识来探索这门技术的诀窍。jQuery 是一个（JavaScript）库，它使我们能够写更少的代码做更多的事情，从而让网页开发问题更容易解决，正如 jQuery 的标语所说：“write less, do more”（写得更少，做得更多，[`http://jquery.com`](http://jquery.com/)）。jQuery 框架中可用的方法简化了 DOM 操作。在第 1 章中，我们讨论了为什么要使用 jQuery。在本节内容中，我们将讨论如何使用 jQuery。那么，让我们抛开所有可能的疑问，从基本的 jQuery 使用语法开始。

### jQuery 语法

我们之前说过 jQuery 是一个 DOM 操作库。因此，为了保持当前主题与标题一致，我们将首先演示和解释 jQuery 最基本、最常见的用法。在最基本的场景中，你可以在 jQuery 中执行一个操作，例如：

```javascript
$(selector).action();
```

这里是 jQuery 机制真正开始运转的地方。让我们来分析一下我们刚才提到的最基本的用法。我们将该语法以列表形式概述如下：

* `$`（美元）符号用于定义和访问 jQuery。如果用常用的面向对象编程语言（如 PHP、Java 或 C++）来说，`$` 符号只是 jQuery 中的一个变量，它本身代表 `jQuery` 函数。这个陈述的另一种更简单的表述是，`$` 符号是 jQuery 的别名。为了更清楚地解释，使用 `$(selector).action();` 与使用 `jQuery(selector).action();` 效果相同。

* `(selector)` 用于查询（或查找）一个 HTML 元素。它可以是任何 HTML 元素——一个 `<p>` 或 `<h1>` 标签，甚至是一个 `<script>` 标签等等。学习并掌握选择器非常重要。如果你掌握了如何使用选择器的工作知识，你将能够非常轻松地应对你遇到的大部分网页开发问题。在此说明，我们将在下一章详细解释选择器。

* `action()` 是对元素执行的 jQuery 操作。这里所说的操作，是指要执行的一个动作，比如在 `click` 事件或 `mouseout` 事件上。我们将在接下来的章节中讨论事件，所以你现在可以先不用着急去担心不了解这个概念。

下面是一个具体的例子，在这个例子中，你想要隐藏所有 class 属性为 "apress" 的元素：

```javascript
$(".apress").hide();
```

`hide()` 函数用于隐藏该元素。我们将在第 7 章中更深入地讨论 `hide` 及其使用方法。

### 文档就绪事件

当我们讨论各种 JavaScript 对象以及浏览器中标准提供的相关可用特性时，我们提到了 `document` 对象具有的 `readyState` 属性。jQuery 框架利用该属性来“模拟”一个事件，即所谓的文档就绪事件。文档就绪事件非常重要，因为它为文档完全下载到客户端浏览器后，某些操作需要执行的时间线提供了依据。尽管大多数 Web 开发者极度滥用该事件，但 Web 开发者对这个事件最常见的（感知到的）用途是防止 jQuery 代码在文档加载完成前运行。jQuery 提供的 `ready` 方法可以在文档就绪时通过让你调用所需的方法（这些方法你希望在该事件发生时执行），从而安全地操作页面。语法如下：

```javascript
$(document).ready(function(){
   // jQuery 代码写在这里...
});
```

你可以提供一个命名引用，指向可能在其他地方定义的方法（但要在 `ready` 方法的可达范围内），如下所示：

```javascript
function doSomething (){
...
}
$(document).ready( doSomething );
```

**提示**

> 采用这种方法时需要格外谨慎，因为一旦你使用 `ready` 方法（在通常所说的文档就绪事件中）调用某个方法，你就将逻辑限制为仅使用一次，而且这也受到时间线的约束。此外，它还会增加命名空间，因为当你添加一个仅运行一次的方法时，会导致不必要的内存消耗，并影响性能。

还有一种简写方法可以实现与前面所述方法相同的任务。在当前场景中，可以如下使用：

```javascript
$(function(){
   // jQuery 方法写在这里...
});
```

### jQuery noConflict() 方法

# jQuery 冲突解决与选择器

在某些时候，你的网页上可能需要包含多个框架，而不仅仅是 jQuery 框架。另一个团队可能正在使用另一个框架，并且有可能该其他框架将相同的`$`符号用于某些特殊用途。由于 JavaScript 在解释时不会区分不同框架，并且所有用框架 X、Y 或 jQuery 编写的代码最终都会归结为 JavaScript 代码，因此所有内容都将由 JavaScript 引擎本身执行。因此，你编写的 jQuery 代码可能会停止工作或工作异常（如果它还能工作的话）。这种行为的异常是由其他框架与 jQuery 之间`$`符号的冲突引起的。在这种情况下，你必须使用`noConflict()`方法来避免冲突。我们已经讨论过`$`只是 jQuery 的别名，因此我们需要保存旧的引用——初始化时的`$`，然后使用`noConflict()`方法来恢复引用以供你使用。简而言之，该方法将重新确认`$`仅由 jQuery 框架使用。

如果你使用了两个版本的 jQuery，那么从第二个版本调用`$.noConflict(true)`会将全局范围内的 jQuery 变量返回到第一个版本，并且它会正常运行。不过 jQuery 团队建议你不要这样做。下面说明了使用`noConflict()`方法的语法：

```
$.noConflict(removeAll)
```

在这段代码片段中，`$`是 jQuery 的常用别名；`removeAll`是可选的布尔值参数；`noConflict`方法的返回值类型是代表 jQuery 的对象。

让我们看一个具体示例。在这个例子中，你将看到我们使用了全名而不是`$`别名。`noConflict()`方法释放了对`$`的控制，如下所示：

```html
<script src="jQuery.1.10.2.js"></script>
<script src="prototype.js"></script>
<script>
$.noConflict();
jQuery(document).ready(function(){
jQuery("button").click(function(){
jQuery("p").text("jQuery 正平稳运行");
});
});
$(document.body).insert("<p>Prototype JS 也能正常工作！</p>");
</script>
<body>
<p>这是一个段落。</p>
<button>点击测试 jQuery</button>
</body>
```

在这个示例中，你可以看到除了常见的 jQuery 框架外，我们还引入了另一个 JavaScript 框架`prototype.js`。当这段代码在你的浏览器中执行时，输出将如下：

`jQuery 正平稳运行`

`点击测试 jQuery (按钮)`

`Prototype JS 也能正常工作！`

借此机会解释一下我们提供的示例代码，我们首先要说的是这段代码很容易理解（我们总是这么说）。开个玩笑，这里我们在按钮的点击事件上执行了一个操作。因此，当按钮（即包含文本“点击测试 jQuery”的按钮）被点击时，将执行操作，将段落元素内的文本更改为“jQuery 正平稳运行”。我们想在这里说明的是`noConflict`方法有效，并且我们通过展示 jQuery 框架中的方法以及我们包含的另一个库（`prototype.js`）的方法都成功执行来证明了这一点。

由于你现在已经知道`noConflict()`方法提供对 jQuery 对象的引用，你完全可以考虑将引用保存在一个 JavaScript 变量中。在这里，我们想为你提供一个与软件工程原则之一紧密相关的演示：保持代码可读性。我们通过创建一个完全不同的 jQuery 对象引用来遵循这一原则。按照我们的建议，代码如下：

```javascript
var muk = $.noConflict();
muk(document).ready(function(){
muk("button").click(function(){
muk("p").text("jQuery 仍在运行！");
});
});
```

```html
<body>
<p>这是一个段落。</p>
<button>点击测试 jQuery</button>
</body>
```

上述用法提供的输出将与我们刚才提供的示例完全一致，因为我们重用了相同的示例，只更改了引用变量。

**重要**

> 当其他 JavaScript 库（在其方法和功能中使用`$`）需要在同一个网页上工作时，`noConflict()`方法非常有用。然而，不推荐同时使用两个不同的库，因为一个库在某个方面与另一个库同样出色。因此，选择库时需要明智决策，如果需要使用多个框架，则必须非常彻底地审查这一需求。

至此，你现在已经熟悉了基本的 jQuery 语法以及`ready()`和`noConflict()`方法。假设你对语法已经掌握，我们将进一步讲解基础知识，为你展示 jQuery 选择器的初步概念。我们说是初步概念，因为本章只涉及了部分内容——旨在提供一般性熟悉度的最基础部分。下一节将更详细地介绍选择器。

## jQuery 选择器

让我们从一个基本问题开始：什么是选择器？jQuery 选择器是一种功能，它利用表达式根据特定条件从 DOM 中查找匹配的元素。jQuery 中的选择器始终以美元符号 (`$`) 开头，后跟左括号，然后是选择器表达式本身，最后是右括号。简而言之，即 `$(selector)`，前提是你的网页代码没有占用 `$` 符号的引用。在文档中选择元素时，有三个基本构建块：

- 标签名：表示 DOM 树中可用的标签。例如，如果我们要选择所有 `h1` 标题，可以这样写：`$('h1')` 或 `jQuery('h1')`。

- 标签 ID：表示 DOM 树中具有特定 ID 的标签。因此，`$('#mukund')` 将选择 DOM 树中所有具有 ID `mukund` 的元素。

- 标签类：表示 DOM 树中具有特定 class 属性的标签。例如，`$('.mukund')` 选择 DOM 中所有具有 class 属性 `mukund` 的元素。

表 2-1 描述了三种相应的选择器和 `*` 通配符选择器。

**表 2-1. jQuery 选择器**

| 选择器 | 描述 |
| --- | --- |
| `NAME` | 选择所有匹配给定元素名称的元素 |
| `#ID` | 选择匹配给定 ID 的单个元素 |
| `.CLASS` | 选择所有匹配给定 class 名称的元素 |
| `*` (星号) | 选择 DOM 中的所有元素 |

### 选择器示例

在本节中，我们将考虑一些常见的选择器用例。如果我们的讲解看起来有点复杂，我们重申之前说过的话：我们的目的只是让你熟悉 jQuery 的语法。关于选择器的详细描述（它们是什么，如何分类等）将在下一章中介绍。现在，我们建议你快速浏览一下选择器的使用方式，以及它们所做的选择（在用法旁边标明）。

- `$("ul li:first")`：仅获取 `<ul>` 的第一个 `<li>` 元素

- `$("li > ul")`：选择所有由 `<ul>` 匹配且是 `<li>` 匹配元素的子元素

- `$("p strong, .mukund")`：选择所有由 `<strong>` 匹配且是 `<p>` 匹配元素的后代元素，以及所有 class 为 `mukund` 的元素

- `$(":empty")`：选择所有没有子元素的元素

- `$("p:empty")`：选择所有由 `<p>` 匹配且没有子元素的元素

- `$("code, em, strong")`：选择所有由 `<code>` 或 `<em>` 或 `<strong>` 匹配的元素

- `$("li:not(.mukund)")`：选择所有由 `<li>` 匹配且不具有 class `mukund` 的元素

### 选择器速览

顾名思义，jQuery 更强调查询。jQuery 库允许你使用与 CSS 选择器类似的语法来搜索或查找 DOM 元素。我们一直通过暗示选择器来为下一章做铺垫。你将在下一章中看到 jQuery 是如何被设计来选择 DOM 中可用元素的。但为了熟悉起见，我们在此说明，jQuery 框架使用原生浏览器 API 方法来遍历 DOM（这将在第 3 章中解释）。在本章的这部分，我们将讨论一些来自我们速查表的快速提示，关于使用选择器时需要牢记的要点，这不仅有助于你学习如何使用选择器，还能优化你的查询。我们从速查表中列出几点，我们认为这些足以激励你进入下一章。

- 使用基于 ID 的选择器。

- 要具体，但避免过度具体化。

- 不要重复选择器。

- 避免使用通用通配符 (`*`) 选择器。

让我们继续前进，先睹为快，了解一下所有这些建议/提示所传达的思想和实际演示。

#### 使用基于 ID 的选择器

我们都知道，`ID` 属性被创建为对于其分配到的每个元素都是唯一的，即使是较旧的浏览器也可以执行搜索来查找由 `ID` 属性指定的元素。这里值得注意的是，即使是较旧的浏览器也能够使用 `getElementById`，这个方法非常快。浏览器拥有这种自由度的原因很好理解：该方法在几乎所有主流浏览器的 `JavaScript` 实现中都可用。为了快速回顾，我们在第 1 章中介绍了 `getElementById` 方法。

我们首先演示基于 `ID` 的选择器的使用。示例如下所示：

`$("#apress div.mukund");`

与我们之前的陈述一致，这将是一个快速的查找操作，因为我们使用了 `ID` 属性。话虽如此，我们能否更进一步呢？你会注意到我们提到的选择器看起来更像 `CSS` 选择器。正如我们在上一章中所述，开始使用 `jQuery` 的原因之一是，如果你具备 `CSS` 基础知识，就可以轻松地在程序中编写选择器。但正如一切通常都有代价，世上没有完美的事物，在 `jQuery` 中轻松编写 `CSS` 选择器以高效获得正确结果是以速度为代价的。因此，我们希望进一步优化这些选择器的性能。这可以通过使用 `find()` 方法来实现。使用方法的演示如下：

`$("#apress").find("div.mukund");`

在选择器使用场景中引入 `.find()` 方法将使选择比之前的示例更快，因为第一次查找无需经过 `Sizzle` 选择器引擎。这种性能提升是由于 `jQuery` 仅 `ID` 选择器的实现速度与 `find()` 方法在缩小的 `DOM` 树子集上运行的效果累积而成的。为了记录和提供信息，`jQuery` 选择的实现被称为 `Sizzle` 引擎。它是 `jQuery API` 的核心组件，负责解析 `DOM` 以识别目标元素。有关 `Sizzle` 选择器引擎的更多信息，你可以访问其官方网站 [`sizzlejs.com`](http://sizzlejs.com/)。

### 要具体，但避免过度具体化

为了使选择器查询快速，你必须对选择器的右侧部分具体化。我们建议你在选择器的右侧使用 `DOM` 元素的 `class` 名称，而仅在左侧使用标签名称，例如：

`$(".data td.mukund");`

如果你写成 `$('.data tr td.mukund')`，将产生与 `$(".data td.mukund")` 相同的效果，原因很简单直接：所有 `TD` 都位于 `TR` 之下。因此，在执行查找时，`jQuery` 选择器引擎需要搜索的节点更少，这直接带来了性能提升。简而言之，扁平的选择器比深层嵌套的选择器更快。

### 避免重复选择器

应尽量避免重复使用同一个选择器来执行任务。即使某些情况下不得不这样做，也应当尽可能减少重复次数。每次指定选择器时，`jQuery` 引擎都需要在整个 `DOM` 树中执行查找操作，对于功能完整的网页而言，这可能是相当耗费性能的操作。以下示例展示了本可以通过单次引用完成的任务，却需要三次引用同一个 `div` 元素。

```
$("div").css("color", "red");
$("div").css("font-size", "1.4em");
$("div").text("Ankur is playing football");
```

为了提升性能，我们可以利用 `jQuery` 的链式方法将查询串联起来。链式调用将在第 3 章中详细说明，但简单来说，链式调用的特点是对单个对象执行多个操作，这些操作会按照编写顺序依次执行。以下是实现方式：

```
$("div").css({ "color": "red", "font-size": "1.4em"}).text("Ankur is playing football");
```

这里，第一个选择器返回的对象被操作了两次，因为示例中前两个操作合并为一次函数调用，而第三个操作则作用于合并操作后修改过的同一对象。性能提升的关键在于只需在 `DOM` 树中查找一次元素。下一章将指导你编写高效的选择器。

### 避免通用选择器

通用选择器是指选择所有元素的选择器。使用通用选择器会带来副作用，因为选择所有元素后，其中可能包含一些你不需要的元素，并且需要在 `DOM` 树中遍历非常长的路径，这会极大降低速度。因此，建议尽量少用此类选择器。下面我们看看如何避免使用通用选择器。考虑以下选择器：

```
$( ".buttons > *" );
```

你可以通过使用 `jQuery` 库的 `children()` 方法来避免选择按钮元素的所有子元素。选择器简化为：

```
$( ".buttons" ).children();
```

关于 `children` 方法的用法，`jQuery` 库提供的 `children` 方法会选择目标元素（在选择器表达式中指定）的所有直接子元素。

> **提示**
>
> 一般原则是尽可能保持简洁，避免复杂查询，除非你的 `DOM` 结构极其复杂（或者由他人编写！），且必须使用复杂查询才能完成任务。但我们要提醒你，作为程序员，你最清楚如何简化解决方案。牢记 `KISS` 原则（Keep it simple and straight，保持简单直接）。

## 使用 `jQuery`

通过前述讨论和演示，你应该已经了解如何使用 `jQuery` 解决问题。这里说的“使用 `jQuery` 解决问题”，不仅仅指编写 `jQuery` 代码，而是指利用可用的 `jQuery` 库方法来编写代码。我们将通过一个真实案例来展示 `jQuery` 的实际应用。假设你的老板要求你在网站的一个灯箱窗口中显示公司的条款与条件，并且你需要在极短时间内快速完成任务。此时，如果遵循我们的建议，你无需担心，可以直接向老板保证十分钟内就能实现需求。

## 问题陈述

我们始终建议先做规划。我们常说，规划越充分，解决问题时越轻松。在编写代码之前，你应该先构思灯箱窗口的外观样式（见图 2-3）。考虑老板给出的指令，思考类似“点击链接时应打开灯箱窗口，并在其中查看条款与条件”这样的需求描述。

![A978-1-4842-0787-1_2_Fig3_HTML.gif](img/A978-1-4842-0787-1_2_Fig3_HTML.gif)

*图 2-3. 描述待创建窗口概念的简单草图*

为了实现老板的目标，你需要一个锚点点击事件，触发后在浏览器屏幕中央显示窗口，同时还需要提供“关闭”按钮。接下来，我们为你呈现针对该问题的解决方案。

首先，从该场景的 `HTML` 和 `CSS` 代码开始。两者都非常简单易懂。

```
//HTML
<div class="text-center">
  <a href="javascript:void(0);" class="open-light-window">条款与条件</a>
</div>
<div class="light-box">
  <a href="javascript:void(0);" class="close-box">X</a>
  <h3>:: 条款与条件 ::</h3>
  <p class="text-justify">
    此处应显示与 Apress Practical jQuery 书籍相关的任何文本内容...
  </p>
</div>
<div class="light-bg"></div>

//CSS
<style>
.text-center{
  text-align:center;
}
.light-box, .light-bg {
  display: none;
}
.light-bg {
  background: #000;
  width: 100%;
  height: 100%;
  opacity: .8;
  position: fixed;
  left: 0;
  top: 0;
  z-index: 2;
}
.light-box {
  background: #fff;
  border: solid 10px #000;
  width: 50%;
  padding: 1em;
  position: absolute;
  left: 50%;
  top:  10%;
  margin-left: -25%;
  z-index: 3;
}
.close-box {
  background: #c75f05;
  color: #fff;
  font: bold 2em/1 Arial;
  position: absolute;
  display: inline-block;
  right: 0;
  top: 0;
  z-index: 4;
}
</style>
```

查看代码会发现，`CSS` 样式隐藏了灯箱的某些部分。当用户激活灯箱时，底层 `CSS` 属性会被动态修改，看起来就像灯箱凭空出现。下面快速进入代码的动作部分，我们推荐使用以下 `jQuery` 库函数：

# jQuery代码解析与概念说明

```html
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script>
$(document).ready(function () {
  function lightWindow() {
    $('.light-bg').fadeIn('slow');
    $('.light-box').slideDown('slow');
  }
  function closelightWindow() {
    $('.light-bg').fadeOut('slow');
    $('.light-box').slideUp('fast');
  }
  $('.open-light-window').on('click', function () {
    lightWindow();
  });
  $('.close-box').on('click', function () {
    closelightWindow();
  });
});
</script>
```

现在我们来解析这段 jQuery 代码：

将 jQuery 库引入到我们的代码中。可以在保存 HTML 文件的同一服务器上保留库的本地副本，或者从分布在全球各地的专用服务器上获取副本。以时间点作为触发代码执行的参考。这里的参考点是 DOM 树完全加载到 Web 浏览器中的时间点。我们使用 jQuery 的 `$(document).ready(function(){})` 工具。在函数体内，我们提供了两个函数：`lightWindow()` 和 `closelightWindow()`。`lightWindow()` 函数执行两个操作：淡入 `light-bg` 元素，然后向下滑动灯箱。`closelightWindow()` 函数也执行两个操作，但与 `lightWindow()` 的操作相反：淡出 `light-bg`，然后向上滑动灯箱。在锚点链接中，我们为锚点元素附加了一个 CSS 类作为 `open-light-window`，并且需要在 `click` 事件上执行某些操作，该操作将在此锚点链接上发生。在这里，我们通过编程方式执行的操作是调用 `lightWindow` 方法。最后，我们关闭了窗口，为此我们调用了 `closelightWindow()` 函数。

我们希望这个示例对你有意义。我们将在后续章节中更详细地探讨灯箱。

### 匿名函数

在使用的编程概念方面，JavaScript 与大多数其他面向对象编程语言不同。甚至在 JavaScript 中处理类和对象的方式也不同。除了这些实际上是 JavaScript 特点的差异之外，JavaScript 中还有一个概念称为匿名函数。用语言设计原则的术语来说，匿名函数是一等函数。一等函数是可以作为参数传递给其他函数的函数。匿名函数是一个普通函数，你在声明它时没有任何命名标识符来引用它。重新解释一下，我们可以说一等函数是不绑定到标识符的函数。匿名函数在计算方面比普通命名函数稍轻量，但建议仅在需要一两次（即次数较少）某些功能时使用。

为了说明这一点，让我们提出一种编写匿名函数的方法。假设有一个名为 `doSomething` 的方法，并且你必须通过其他任务来启动代码。我们建议你使用一个匿名函数，例如：

```javascript
function doSomething(withSomething){
    alert(withSomething());
}

doSomething(function(){
    return "Homework done!";
});
```

在这里，我们通过传递一个匿名函数（该函数仅返回一条消息）来调用 `doSomething` 方法。我们通过简单地用左括号和右括号调用参数来使用该匿名函数（使其看起来像函数调用）。

**注意**

你能尝试看看当移除 `alert` 语句中的括号时会发生什么吗？你的发现将帮助你从另一个角度理解一等函数的概念。

匿名函数可以通过多种方式使用。让我们通过一个使用 jQuery 预加载图像的实际用例，来了解匿名函数的实际应用。

### 使用 jQuery 预加载图像

当你想要为网页添加一些效果时，你无法拒绝使用 jQuery。添加效果或动画就像泡杯咖啡一样简单。我们将在以下示例中查看预加载图像。我们在第 7 章中深入探讨动画。

你可能遇到过很多网站，内容加载了，但图像仍然显示加载图标。如果你不喜欢这种在内容之后才下载图像的情况，你可能会对阅读以下预加载图像的示例感兴趣。

```javascript
(function($) {
    var cache = [];
    $.preLoadApressImages = function() {
        $.each(arguments, function(i) {
            cache.push($('img').attr("src", arguments[i]));
        });
    }
})(jQuery);
```

这是一个用于预加载图像的匿名函数，这样图像将在后台被预加载。这段代码没什么特别之处——你可以将 `$.preLoadApressImages` 这个有用的函数名更改为任何其他名称，并在 jQuery 外部使用它，但令你惊讶的是，这样做会将这段代码转换成某种插件。我们也在第 9 章和第 10 章中介绍了插件开发。在分解脚本之前，让我们看看如何调用我们创建的方法。调用非常简单：

```javascript
jQuery.preLoadApressImages("first_image.gif", "/path/to/second_image.gif");
```

现在，让我们花时间通过将图像预加载代码示例分解成可理解的块来理解它，从以下代码开始：

```javascript
(function($){
    ...// useful code here
})(jQuery)
```

在这里，我们将代码包装在一个匿名函数中，并使用 `$` 作为别名将其传递给 jQuery。这样做是为了避免与可能在网页内使用 `$` 符号的其他脚本发生任何冲突。我们在之前讨论 `jQuery.noConflict()` 方法时已经涵盖了避免（和解决）冲突的问题。你会注意到我们编写匿名函数的方式很奇怪。这种奇怪的方式是有原因的：这使得匿名函数自执行。这也符合我们的需求。我们需要预加载图像，所以我们希望功能自动执行，无需外部函数调用。

更深入地解释代码的工作原理，我们定义了一个变量 `cache` 来缓存页面需要加载的图像。我们警告你，如果将变量（或数组或任何此类存储）限制在循环的作用域内，有时图像将无法被预加载，这是因为某些浏览器的垃圾回收机制。因为一旦作用域结束，局部变量就会“消亡”，垃圾回收器会在退出作用域时清理局部变量。因此，我们通过遍历预加载图像列表中提到的所有单个元素来使用 `cache` 变量，并且我们不关心图像被预加载的顺序。

说完并做完所有事情后，我们创建图像元素并将这些图像添加到浏览器中。

**提示**

你希望根据你的需求为图像设置一个基础 URL，以便你可以在网页中使用这些图像。

你一定注意到我们在演示中使用了 `each()` 方法。我们继续前进，并在这方面为你提供一些额外信息。

### jQuery 中的 `each()` 方法

`each()` 方法用于为每个匹配的元素指定要运行的函数。其语法如下：

`$(selector).each(function(index,element){`

`...// 在这里编写有用的代码`

`});`

在语法中，有两个参数：`index` 和 `element`。`index` 参数提供当前在重复列表中的指针位置信息。`element` 参数提供当前实例中指针所指当前元素的信息。我们直接看一个关于 `each` 方法使用的演示示例，内容如下：

```html
<!DOCTYPE html>
<html>
<head>
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script>
$(document).ready(function(){
$( "li" ).each(function( index ) {
  console.log( index + ": " + $( this ).text() );
   });
});
</script>
</head>
<body>
<ul>
  <li>John</li>
  <li>Doe</li>
</ul>
</body>
</html>
```

这里，我们使用 `each()` 方法来遍历目标 `ul` 元素内的所有 `li` 元素。列表中的每一项都会记录输出信息。图 2-4 展示了浏览器控制台中，`ul` 元素内每个 `li` 元素所包含的文本输出结果。

![A978-1-4842-0787-1_2_Fig4_HTML.jpg](img/A978-1-4842-0787-1_2_Fig4_HTML.jpg)

# 图 2-4. 展示遍历 `ul` 元素内 `li` 元素后的输出结果

这并不是说这个循环无法按需控制。与其他循环（`for`、`while` 和 `do-while`）非常相似，它也可以通过从回调函数中返回布尔值 `false` 来轻松停止。示例如下：

```html
<html lang="en">
<head>
  <meta charset="utf-8">
  <title>each 演示</title>
  <style>
  div {
    width: 30px;
    height: 30px;
    margin: 5px;
    float: left;
    border: 2px gray solid;
    text-align: center;
  }
  span {
    color: red;
  }
  </style>
  <script src="//code.jquery.com/jquery-1.10.2.js"></script>
</head>
<body>
<button>点击更改颜色</button>
<span></span>
<div></div>
<div></div>
<div></div>
<div></div>
<div id="stop">停止</div>
<div></div>
<div></div>
<div></div>
<script>
$( "button" ).click(function() {
  $( "div" ).each(function( index, element ) {
    // 当前元素由 this 表示
    $( element ).css( "backgroundColor", "green" );
    if ( $( this ).is( "#stop" ) ) {
      $( "span" ).text( "在 div 索引 #" + index + " 处停止" );
      return false;
    }
  });
});
</script>
</body>
</html>
```

我们不会深入讲解 HTML 和 CSS 代码细节。上述代码仅用于演示目的，你可以很容易理解它包含多个默认带有灰色边框的 `div` 元素，以及一个 `id` 属性为 `stop`、文本颜色为红色的 `span` 元素。如果你查看 jQuery 代码，我们会遍历所有可用的 `div` 元素，并尝试匹配 ID 选择器 `stop`。当当前的 ID 选择器等于 `stop` 时，会返回布尔值 `false`，循环代码将立即停止。在浏览器中执行代码后，点击 `button` 元素，你会看到消息“在 div 索引 #4 处停止”，因为列表中的第四个 `div` 元素包含 `id` 属性 `stop`。

## 注意

`is()` 方法会根据选择器、元素或 jQuery 对象检查当前匹配的元素集，如果集合中至少有一个元素匹配给定的参数，则返回 `true`。

## 总结

本章旨在帮助你开始使用 jQuery。它提供了与设置必要框架相关的说明。在设置 jQuery 的过程中，我们明确必须了解 DOM 的基本知识。本章通过介绍一些入门主题，让你熟悉 jQuery，同时引用后续章节以便更详细地解释这些主题。本章通过演示多个实用的工作示例（包括灯箱窗口示例）圆满结束。

下一章，你将学习如何使用 jQuery 遍历 DOM，以及一些标准的 jQuery 概念，例如使用选择器、缓存选择器、方法链式调用、在 jQuery 中应用元素过滤等更多类似方面，这些都将帮助你越来越熟练地使用 jQuery。