# 6. jQuery 中的真实世界事件

在上一章中，我们讨论了 jQuery 中的事件，我们将在本章继续这个讨论，提供 jQuery 中的真实世界事件。对事件采取的操作编程必须谨慎设置，我们可以向你保证这不是简单的事情。如果程序员对事件了解有限或理解不完整，这可能会带来麻烦。为了充分释放事件的力量，程序员必须对事件有透彻的理解。在本章中，读者将发现处理事件所需的真正基础工作，此外还将获得事件应用的实践知识。在本章结束时，读者将熟悉：

*   事件处理中常见的陷阱
*   防止事件传播和冒泡
*   处理事件队列
*   构建 jQuery UI 手风琴
*   验证表单元素

## 事件处理中的常见陷阱

上一章讲述了事件，我们假设你现在已经熟悉了处理事件所需的方法，并能应用你学到的概念在现实世界的应用程序中实现事件处理。但在引导你走上这条道路之前，值得一提的是，作为 Web 开发者，你在事件处理中会遇到一些陷阱。本节将讨论一些此类情况并建议解决方案。

### 处理动态元素

Web 开发者面临的最常见问题之一是如何处理动态添加到文档对象模型（DOM）中的元素的事件。当我们说“动态添加”时，我们指的是那些通过程序以编程方式添加到 DOM 中的元素，无论是使用基于程序中某些算法的 JavaScript 代码，还是通过 Ajax 调用。

#### 问题

在提到动态向 DOM 添加元素后，我们来看一个示例：使用 Ajax 调用向 DOM 添加元素，并尝试处理该新增元素上的事件。考虑如下非常简单的 HTML 代码：

```html
<html>
    <head>
        <title>请让我工作起来...</title>
    </head>
    <body>
        <div id="find-something"></div>
    </body>
</html>
```

我们来看一段 jQuery 代码，它适用于 DOM 中已存在元素但当前上下文中不存在的情况：

```javascript
$(document).ready(function(){
    $('find-something').load('apress.html');
    $('#apress').click(function(){
        alert('你找到我了！');
    });
});
```

这段代码的问题在于：当它尝试选择`id`属性为`apress`的元素时，会失败。因为查看 HTML 代码后你会发现，目标元素并不在 DOM 中。这凸显了 `click` 方法的一个重要事实：这类事件处理器只对页面中已加载的元素生效。

#### 解决方案

使用 jQuery 框架中你常遇到的`on()`方法（详见第 5 章）可以轻松解决此问题。快速回顾`on()`方法的定义：它用于为所选元素及子元素绑定一个或多个事件处理器。解决方案如下代码所示：

```javascript
$(document).ready(function(){
    $('find-something').load('apress.html');
    $('#apress').on('click', function(){
        alert('你找到我了！');
    });
});
```

在上述代码示例中，我们使用`.on()`方法将事件处理器绑定到`id`属性为`apress`的元素上。因此，当 DOM 树中加载了`id`属性为`apress`的元素并接收到鼠标`click`事件时，该事件处理器就会被执行。

**注意**

在 jQuery 旧版本（1.7 之前）中，有一个`.live()`方法具有相同功能。你可以使用`.live()`方法为 DOM 中所有匹配当前选择器的元素绑定事件处理器。该`.live()`方法在 1.7 版本中弃用，并在 1.9 版本中被移除。

### 处理 jQuery 动画累积

使用 jQuery 框架提供的库方法，你可以为同一元素绑定多个事件处理器。虽然这提供了便利——无需重复编写相同的选择器——但当多个事件在短时间内发生时，可能会导致异常行为。这并非 jQuery 的缺陷，但有时从最终用户的角度来看可能显得不美观。

#### 前奏

在深入探讨下一个问题之前，我们建议你通过示例了解一些相关主题。以下讨论将提供两种事件绑定的示例：单事件绑定和多事件绑定。这两种类型非常直观。单事件绑定中，目标元素只处理一个事件；而多事件绑定中，目标元素处理多个事件。

考虑以下单事件绑定的代码示例：

```javascript
$('.click-event').on('click',function(){
            alert( '点击了具有 click-event 类的元素');
        });
```

同样，请注意以下示例，它展示了多个事件但只执行一个操作：

```javascript
$('.many-event').on( 'click mouseleave', function() {
            alert( '鼠标悬停或移出链接');
        });
```

jQuery 框架还支持事件处理中的链式调用，如下例所示。这里我们为单个元素链式绑定了多个事件处理器（即每个事件绑定对应一个函数）：

```javascript
$('.chaining-event').on({
    mouseenter: function () {
        alert('悬停在链接上');
    },
    mouseleave: function () {
    alert('鼠标离开链接');
    },
    click: function () {
    alert('点击了链接');
    }
});
```

#### 问题

在“前奏”部分，我们旨在引出另一个与 jQuery 事件处理编程相关的问题讨论。我们想强调，这实际上是 jQuery 提供的一项功能，但正如章节引言所述，缺乏对该功能的正确理解会导致问题。这里所说的功能就是 jQuery 动画累积。

当前一个事件处理器尚未执行完毕时，如果同一元素上连续发生多个事件，问题便会显现。以`click`事件为例：当过多点击事件进入队列时，你可能需要等待事件执行完成，页面表现也会变差——最终用户可能会觉得页面在自主运行！

#### 解决方案

jQuery 框架提供了`.stop()`方法来停止任何排队中的动画并防止动画队列累积。因此，你可以使用此方法来解决上述问题。用法如下代码所示：

```javascript
$('#anySelector').stop().animate('slow', function(){
    //.. 执行某些任务。
});
```

在直接进入解决方案之前，我们认为你应该了解`.stop()`方法及其签名。签名非常简单：

```javascript
$('#anySelector').stop(clearQueue,jumpToEnd);
```

此方法适用于所有 jQuery 动画函数，包括淡入淡出、滑动及任何自定义动画。两个参数都是可选的，默认值为`false`。第一个参数`clearQueue`指定是否同时移除队列中的动画并停止当前动画。第二个参数`jumpToEnd`指示是否应立即完成当前正在执行的动画。

现在，你可以看以下示例，它展示了如何使用`.stop()`方法实现一个简单动画，从而解决我们提到的问题：

```html
//HTML
<div id="apress">点击以动画移动其他 div！</div>
<div id="container">读者们好！</div>
```

```javascript
//jQuery
$(document).ready(function(){
    $("#apress").click(function () {
        $("#container").stop().animate({
            height: '+=50'
        }, 1000);
    });});
```

```css
//CSS
#container,#apress
{
    padding:5px;
    text-align:center;
    background-color:#4679BD;
    border:solid 1px #c3c3c3;
}

#container
{
    height: 20px;
}
```

因此，在上述示例中，我们使用`.stop()`方法在`id`属性为`apress`的`div`元素上发生多次`click`事件时，阻止可能累积的所有排队动画。这样，当`.animate()`被调用且多个`click`事件快速连续发生时，`.stop()`会停止所有之前排队的动画，仅响应最后一个发生的`click`事件。

**注意**

可尝试在 jsfiddle 上查看结果：[`http://jsfiddle.net/mukund002/q0umgs29/3/`](http://jsfiddle.net/mukund002/q0umgs29/3/)。我们建议在此示例中对比使用和不使用`.stop()`方法的效果。

### 阻止事件传播与冒泡

我们在第 5 章中讨论了事件传播与冒泡的基本概念，但这里我们将进行更深入的探讨。你可能还记得，在第 5 章中提到，当单个事件（例如鼠标点击）可能由 DOM 不同层级上定义的两个或多个事件处理程序处理时，事件冒泡的概念会派上用场。你可能还从上一章中了解到，就事件传播方式而言，事件捕获与冒泡是相反的。在捕获的情况下，事件在第一层级（最高层级）被处理，然后逐级向下传递。

要停止事件传播（无论是通过停止事件捕获还是事件冒泡），我们必须告知事件处理程序停止进一步传播，这可以通过使用以下 jQuery 代码来实现：

```
event.stopPropagation();
```

`event.stopPropagation()` 在除 9.0 版本之前的 IE 之外的所有浏览器中均有效。对于早期 IE 版本，你可以将 IE 的 `cancelBubble` 属性设置为 `true`，如下面的 JavaScript 代码所示：

```
event.cancelBubble = true;
```

实现跨浏览器的单行代码方法如下代码片段所示：

```
event.stopPropagation ? event.stopPropagation() : (event.cancelBubble=true);
```

现在你已经熟悉了 `event.stopPropagation` 的功能，我们将介绍 jQuery 框架提供的另一个方法——`preventDefault` 方法。这一讨论将帮助你理解这两个方法之间的区别，并能清晰掌握在何种情况下使用哪种方法。

`preventDefault` 方法在事件对象上调用，用于阻止浏览器在事件发生时执行的默认操作。

例如，请看以下代码，其中我们在一个 `div` 元素内有一个按钮元素，并且我们编写了一个事件处理程序来响应这两个元素上的鼠标 `click` 事件：

```
<div id="apress">
    <a id="author">点击我</a>
</div>
```

支持该示例的 jQuery 代码如下所示：

```
$("#apress").click(function() {
   alert("Apress!!");
});

$("#author").click(function(event) {
   alert("Authors!!");
   event.preventDefault();
});
```

因此，在我们提供的代码设置中，当 `click` 事件发生时，会先调用锚点元素的点击处理程序，然后是 `div` 的点击处理程序，因为 `preventDefault` 方法仅阻止与锚点元素相关联的默认操作发生，但并不阻止事件传播到 DOM 的其他部分。因此，你会看到两条警报信息：先是 `"Authors!!"`，然后是 `"Apress!!"`。

为了进一步明确区分这两个方法的用途，我们建议你查看以下代码片段（这仅是对前一个示例增加了一行代码）：

```
$("#apress").click(function() {
   alert("Apress!!"); // 鼠标点击在 div 元素上
});

$("#author").click(function(event) {
   alert("Authors!!");
   event.preventDefault();
   event.stopPropagation();
});
```

在这里，不仅阻止了默认操作的发生，而且事件也被阻止在 DOM 中进一步传播。此情况下的输出将仅为 `"Authors!!"`。

### 处理事件队列

如你所知，队列通常是指人们排队等待被接待的一列或一个序列，例如人们在公交站排队上车。

在计算机科学中，队列是一种抽象数据类型，其中第一个元素在一端（称为队尾）插入，而现有元素从另一端（称为队首）删除。这构成了 FIFO（先进先出）规则，这意味着最先插入的元素将最先被移除。队列的例子可以在呼叫中心电话系统、在单个共享资源上处理请求（例如 CPU 任务调度、打印机队列等）中看到。

就事件队列而言，有一个或多个函数在等待运行。在大多数情况下，队列可用于创建动画，但当你需要运行一系列函数时，都可以使用队列。我们当前讨论的语境中，队列一词具有类似含义。在接下来的文本讨论中，我们将为你提供关于如何在 jQuery 中处理队列的更多细节。

### jQuery 事件队列中的处理机制

事件队列可以由 jQuery 内部队列处理程序处理，该处理程序附加到特定元素上的特定事件。当你首次将事件绑定到该元素时，它会初始化队列，并使用 JavaScript 方法 `addEventListener` 将该事件绑定到 jQuery 的通用事件处理函数。当事件被触发时，该函数使用 `event.target` 来确定其所在的元素，然后找到与之关联的处理程序队列，并按顺序调用它们。

`.on()` 方法利用了这一机制，并充分利用了事件冒泡。当事件发生时，它会在特定的目标元素上触发，也会在其所有包含元素上触发，包括子元素以及动态添加的元素。当你将处理程序绑定到容器时，它会将选择器字符串保存在队列条目中。当在处理程序队列中处理该条目时，它会测试 `event.target`（仍然是你点击的特定元素）是否与选择器匹配，然后执行处理程序函数。这一机制允许你为尚未添加到 DOM 中的元素绑定处理程序。当你有一个通过 Ajax 调用动态更新的元素列表时（例如，向表格添加行，或在某个事件上添加特定的 `div`），这尤其有用。

既然我们已经讨论了 jQuery 事件队列的内部机制工作原理，接下来让我们讨论 jQuery 框架提供的 `queue()` 方法。

### jQuery 的 `queue()` 方法

一个元素可以拥有多个队列。`queue()` 方法用于显示要在匹配元素集上执行的函数队列。

其签名非常易于理解：

`$(selectorElement).queue(queueName);`

在此签名中，参数 `queueName` 是可选的。

jQuery 中的默认队列是 `fx`，它具有一些其他队列所不具备的特殊属性。因此，当使用 `$(elem).queue( function() {} )` 形式的队列方法时，如果队列尚未启动，`fx` 队列将自动出列下一个函数并自动运行它。

**注意**

`fx` 队列尤其被 `.animate()` 方法所使用。在第 7 章中，我们将更详细地介绍此方法以及 jQuery 框架提供的其他用于简化动画创作的方法。

如果你使用的是任何自定义队列，则必须手动将函数出列，因为它不会自动启动。

让我们考虑一个包含许多待执行事件的事件队列示例。

```
//HTML
<div class='relative'>
    <a class='event-queue'>点击此处</a>
</div>

//CSS
<style>
    .relative {
        position: relative;
    }
    .event-queue {
        background: green;
        border-radius: 4px;
        color: #fff;
        display: inline-block;
        left: 0;
        padding: 5px;
        position: absolute;
        top: 60px;
    }
</style>

//jQuery
$('.event-queue').on('click', function () {
    $(this).animate({left: '+=400'}, 4000)
            .slideToggle(1000)
            .slideToggle('fast')
            .animate({ left: '-=400'}, 1500)
            .hide('slow')
            .show(1200)
            .slideUp('slow')
            .slideDown('slow')
            .animate({ left: '+=400'}, 4000);
});
```

从上述代码可以看出，我们设置了一个等待在选择器 `click` 事件上执行的事件队列。代码的输出是一个动画化的“点击此处”按钮，它会以不同的速度左右滑动，并出现和消失。正如我们之前在注释中提到的，我们将在下一章讨论 `.slideUp()`、`.slideDown()`、`.slideToggle()`、`.hide()` 和 `.show()` 方法。

**注意**

你必须尝试此 fiddle 以查看输出：[`jsfiddle.net/mukund002/d2v7vpyc/`](http://jsfiddle.net/mukund002/d2v7vpyc/)。

### 构建 jQuery UI 手风琴

手风琴是一种特殊类型的标签式 UI，在有限的空间内展示大量数据时非常有用（见图 6-1）。你可以根据需要对手风琴进行任何自定义。在学习如何制作自定义手风琴之前，我们将先探讨 jQuery UI 手风琴。

![A978-1-4842-0787-1_6_Fig1_HTML.jpg](img/A978-1-4842-0787-1_6_Fig1_HTML.jpg)

图 6-1. 一个 jQuery UI 手风琴

## 使用 jQuery UI 手风琴

jQuery UI 使得创建手风琴变得简单，在可用空间小但需要向最终用户展示大量信息的情况下非常有用。下面的示例使用了一个现成的 jQuery 手风琴，说明了使用它是多么容易。jQuery 团队已经为你准备好了手风琴，你只需“上菜”即可。

```html
<div id="apress-accordion">
    <h3>jQuery</h3>
    <div>
        <p>《实用 jQuery》—— Mukund 与 Ankur 著</p>
    </div>
    <h3>PhpStorm</h3>
    <div>
        <p>《PhpStorm 从入门到精通》—— Mukund 与 Ankur 著</p>
    </div>
    <h3>PMP（即将出版）</h3>
    <div>
        <p> 正在筹划中</p>
    </div>
</div>
```

```javascript
$( "#apress-accordion" ).accordion();
```

图 6-2 显示了这个示例的输出。

![A978-1-4842-0787-1_6_Fig2_HTML.jpg](img/A978-1-4842-0787-1_6_Fig2_HTML.jpg)

图 6-2. 使用基本 jQuery `accordion()` 方法创建的手风琴

**注意**

你可以通过使用位于 [`jsfiddle.net/mukund002/rn7meh7x/`](http://jsfiddle.net/mukund002/rn7meh7x/) 的 fiddle 执行代码来查看此手风琴示例的实际效果。

这里需要注意的重要事项是，你必须包含 jQuery UI 才能获得结果。需要说明的是，jQuery UI 是另一个基于 jQuery 框架提供的功能构建的框架。引用 jQuery UI 官方网站的话：

> jQuery UI 是在 jQuery JavaScript 库之上构建的一系列精选的用户界面交互、效果、小部件和主题。无论你是在构建高度交互的 Web 应用程序，还是只需要为表单控件添加日期选择器，jQuery UI 都是完美的选择。

**注意**

感兴趣的读者可以从位于 [`jqueryui.com/`](http://jqueryui.com/) 的 jQuery UI 官方网站获取更多详细信息。

此外，jQuery UI 框架可用于开发网页，方法是在所需网页中使用 CDN URL（需从 [`code.jquery.com/ui/`](http://code.jquery.com/ui/) 选择适当的版本）。也可以下载 jQuery UI 框架并将其包含在所需的网页中。第 11 章将提供 jQuery UI 的详细介绍。

在我们之前提供的代码示例中，你会注意到我们只是调用了现成的手风琴方法，该方法为你完成了所有工作。虽然这非常方便，但我们不建议你借助内置方法来创建手风琴。我们不推荐使用它的原因是我们希望你能学习如何创建手风琴，如下一节所述。然而，正如我们之前指出的，内置方法对于满足非常基本的手风琴需求可能很有用。

### 自定义手风琴组件

手风琴组件可通过多种方式自定义以适应不同需求，在编写代码时需注意以下几点：

- 同一时间只能展开一个内容区块。例如，若手风琴包含五个区块，任何时候仅有一个处于展开状态，其余四个保持折叠。
- 您需要决定通过 `click` 事件、鼠标悬停还是键盘按键来触发展开。
- 可以使用 `.slideUp()` 和 `.slideDown()` 方法或任意其他函数来实现展开与折叠的动画效果。

手风琴最常用于常见问题（FAQ）场景。若直接将问题和答案全部展示在页面上，页面会变得冗长，用户难以快速找到所需内容。允许用户浏览答案并选择可能解答问题的主题，能带来更佳体验。

本示例采用的方式是：当类 `"apress-accordion"` 的直接子元素触发 `click` 事件时，移除所有 `dt` 元素的 `"active"` 类属性，并对所有 `dd` 元素的直接子元素执行向上滑动动画。

我们将提供一个自定义手风琴的示例，并演示其工作原理。

```html
<fieldset>
<legend>自定义手风琴</legend>
<dl class="no-bullets apress-accordion">
<dt class="active"><strong>简介</strong></dt>
<dd style="display: block">
<b>关于《实用 jQuery》</b>
<p>《实用 jQuery》是一本循序渐进的指南，带你从下载 jQuery 库开始，学习如何编写自定义插件，以及使用 QUnit 测试 DOM。</p>
</dd>
<dt><strong>目标读者</strong></dt>
<dd>
<b>目标读者</b>
<p>本书面向熟悉 HTML 和 CSS、掌握基础 JavaScript 但难以深入理解 jQuery 的 Web 开发人员。适合希望提升技能、实现更高效编码的开发者。</p>
</dd>
<dt><strong>学习内容</strong></dt>
<dd>
<b>为何选择《实用 jQuery》及学习要点</b>
<ul>
<li>了解 jQuery 广受欢迎的原因及下载安装方法。</li>
<li>运用 jQuery 强大的操作工具动态更新网站内容。</li>
<li>利用 jQuery 动画工具制作内容动画和图片轮播。</li>
<li>通过编写自定义插件扩展 jQuery 库。</li>
<li>使用社区插件并将其集成到网站中。</li>
<li>重构并使用 QUnit 测试 DOM 操作。</li>
</ul>
</dd>
</dl>
</fieldset>
```

```css
fieldset{
border-radius:1em;
border:solid 1px #ccc;
}
.apress-accordion dt {
font: bold 14px/18px "Trebuchet Ms", Arial, "sans-serif";
color: #545c60;
cursor: pointer;
border: solid 1px #cfcfcf;
padding: 0.535rem
}
.apress-accordion dt.active {
background-color: #f1f1f1
}
.apress-accordion dd {
background-color: #f1f1f1;
border: solid 1px #cfcfcf;
padding: 0.535rem;
display: none;
margin:0
}
.apress-accordion dd.show {
display: block
}
```

```javascript
$('.apress-accordion > dt').on('click', function () {
$('.apress-accordion > dt').removeClass('active');
$('.apress-accordion > dd').slideUp('fast');
$(this).next('dd').slideDown('fast');
$(this).addClass('active');
});
```

现在进行一些说明。CSS 部分易于理解。我们定义了一个名为 `"active"` 的 CSS 类，通过设置背景色来区分活动与非活动（折叠）状态。在 HTML 代码中，可以看到一个名为 `"apress-accordion"` 的容器。在手风琴示例中，当点击 `dt` 元素时，我们会移除其活动类，使用 `.slideUp()` 动画函数将 `dt` 元素向下滑动（模拟展开效果），随后将其标记为 `active`。这一过程与移除先前活动元素的 `active` 类同步进行，并通过 `.slideUp()` 动画方法呈现折叠效果。简而言之，我们仅为点击的元素添加活动类，并从之前点击的元素中移除 `"active"` 类属性。

图 6-3 展示了示例的运行结果。

![A978-1-4842-0787-1_6_Fig3_HTML.jpg](img/A978-1-4842-0787-1_6_Fig3_HTML.jpg)

图 6-3 示例代码创建的手风琴效果

注：您也可以在 jsfiddle 上查看运行效果，访问地址为 [`http://jsfiddle.net/mukund002/0s71pyax/1/`](http://jsfiddle.net/mukund002/0s71pyax/1/)。

### 表单元素验证

在验证表单元素时，不同开发者采用的方法各异，有时还需根据业务需求自定义表单验证的样式。表单验证有助于在将 HTML 表单数据发送至服务器前进行预处理。jQuery 可检查的 HTML 数据包括但不限于以下内容：

- 必填字段是否全部填写完毕。
- 电子邮件地址格式是否有效。
- 日期格式是否正确。
- 需要数字输入的字段是否包含文本。
- 输入内容是否达到最小长度。

以上是可通过 jQuery 表单验证检查的部分条件。尽管可验证的内容更多，但所列项目是开发者最常用的。我们将通过一个示例演示 jQuery Validate 插件的工作原理。

### 使用 Validate 插件

首先，我们必须引入 jQuery Validate 插件，为此我们借助内容分发网络（CDN）的 URL 来引入该文件。其 URL 如下：

[`http://ajax.aspnetcdn.com/ajax/jquery.validate/1.13.1/jquery.validate.js`](http://ajax.aspnetcdn.com/ajax/jquery.validate/1.13.1/jquery.validate.js)

接下来，我们编写一些 HTML 代码来渲染表单。然后，我们添加一些 CSS 以改善外观，最后通过 jQuery 代码完成示例。所有这些操作如下方代码所示：

```html
<form id="apress_contact" method="post" action="">
<div class="form-row">
<span class="label">Name *</span>
<input type="text" name="name_contact" />
</div>
<div class="form-row">
<span class="label">E-Mail *</span>
<input type="text" name="email_contact" />
</div>
<div class="form-row">
<span class="label">URL</span>
<input type="text" name="url_contact" />
</div>
<div class="form-row">
<span class="label">Enter Your comment *</span>
<textarea name="comment_contact" ></textarea>
</div>
<div class="form-row">
<input class="submit" type="submit" value="Submit">
</div>
</form>
```

```css
* { font-family: Verdana; font-size: 11px; line-height: 14px; }
.submit { margin-left: 125px; margin-top: 10px;}
.label { display: block; float: left; width: 120px; text-align: right; margin-right: 5px; }
.form-row { padding: 5px 0; clear: both; width: 700px; }
label.error { width: 250px; display: block; float: left; color: red; padding-left: 10px; }
input[type=text], textarea { width: 250px; float: left; }
textarea { height: 50px; }
```

```javascript
$(document).ready(function () {
    $('#apress_contact').validate({ // 初始化插件
        rules: {
            name_contact: {
                required: true
            },
            email_contact: {
                required: true,
                email: true
            },
            url_contact: {
                required: true
            },
            comment_contact: {
                required: true
            }
        },
        messages: {
            name_contact: "请输入您的全名。",
            url_contact: "请输入有效的 URL",
            comment_contact: "请输入一些评论。"
        } ,
        submitHandler: function (form) {
            alert('有效的表单已提交');
            return false;
        }
    });
});
```

在 HTML 中，你可以看到一个表单，它有一个唯一的 `id` 属性 `"apress_contact"`，用于验证该表单。通过创建适当的边距、内边距，并将包含此类 CSS 代码的 CSS 类分配给输入框、文本区域等元素，添加的 CSS 代码使得 HTML 页面更具吸引力。

在 jQuery 代码中，你可以看到我们使用了 `validate()` 方法，该方法会初始化 Validate 插件并处理需要应用的验证条件。进一步解释，在前面的示例中，我们对第一个元素使用了 `name="name_contact"` 并对其应用了 `required: true` 规则，这表示该字段为必填项。`email: true` 规则表明你只能以正确的格式输入电子邮件 ID。对于电子邮件，我们有两个规则：一个用于验证必填值，另一个用于验证正确格式。图 6-4 显示了完成的表单，但其中没有有效的电子邮件格式。

![A978-1-4842-0787-1_6_Fig4_HTML.jpg](img/A978-1-4842-0787-1_6_Fig4_HTML.jpg)

**图 6-4。** 我们示例中创建的表单，显示了正在工作的验证功能

你可以为任何字段设置自定义消息。如果你没有设置任何自定义消息，它将使用插件使用的默认消息。

在前面的示例中，你只处理了规则和消息，但你还有更多选项可以探索，例如 `groups`。例如，你可能希望使用名字和姓氏并对错误消息进行分组。在这种情况下，你可以使用 `groups`。一个 `groups` 对象由作为键的逻辑组名和作为值的以空格分隔的元素名称列表组成。你可以使用 `errorPlacement` 来控制组消息的放置位置。

```javascript
$("#apress_contact").validate({
    groups: {
        name_contact: "fname lname"
    },
    errorPlacement: function(error, element) {
        if (element.attr("name") == "fname" || element.attr("name") == "lname" ) {
            error.insertAfter("#lastname"); // 将（关于名字或姓氏的）错误消息插入到 lastname 之后
        } else {
            error.insertAfter(element); // 将错误消息插入到产生错误的元素之后
        }
    }
});
```

在这段代码中，你可以看到，如果元素属性名等于 `fname` 或 `lname`，在这两种情况下，我们都会将错误插入到 `lastname` 之后；如果条件不成立，则将其插入到元素之前。

jQuery Validate 插件对新手用户尤其有用，他们可以借助它毫不费力地快速设置表单验证。

**注意：** 你可以在 jsfiddle 上通过以下链接探索此示例代码：[`http://jsfiddle.net/mukund002/xs5vrrso/124/`](http://jsfiddle.net/mukund002/xs5vrrso/124/)。

### 使用自定义 jQuery 验证表单元素

理解验证任务背后的逻辑至关重要，如此一来，你便能掌握如何使用自定义 jQuery 代码来验证表单元素。我们将提供另一个示例，说明如何使用基于 jQuery 的自定义表单验证代码（而非插件）来验证表单元素，但在此之前，你需要了解何时该使用自定义代码。

设想你正在开发一个功能非常有限、无需复杂操作的小型项目。你的应用程序不需要 jQuery Ajax 和 CSS 提供的能力。在这种场景下，你无需保留 jQuery 库中的所有代码，使用自定义的 jQuery 构建即可。以下是构建自定义 jQuery 代码的快速链接：[`https://github.com/jquery/jquery#how-to-build-your-own-jquery`](https://github.com/jquery/jquery#how-to-build-your-own-jquery)。

> 提示
> 建议你编写自定义代码，因为它不仅能减少代码行数，还能让你专注于想要实现的主要目标。

以下 HTML 代码创建了用于自定义表单验证的表单：

```html
<div class="container">
  <form name="myform" action="#" method="post">
    <fieldset>
      <legend>联系我</legend>
      <div class="form-group">
        <label>姓名</label>
        <input type="text" required name="name" placeholder="姓名*"
               data-error-message="请输入您的全名。" />
      </div>
      <div class="form-group">
        <label>电子邮箱地址</label>
        <input type="email" required name="email" placeholder="电子邮箱地址*"
               data-error-message="请输入您的邮箱地址。" />
      </div>
      <div class="form-group">
        <label>电话号码</label>
        <input type="tell" required name="phone" placeholder="电话号码*"
               data-error-message="请输入您的电话号码。" />
      </div>
      <div class="form-group">
        <label>留言信息</label>
        <textarea required name="message" placeholder="留言信息*"
                  data-error-message="请在此处输入您的留言信息。"></textarea>
      </div>
      <button type="submit" class="btn btn-success">提交</button>
    </fieldset>
  </form>
</div>
```

从上述代码中，可以看到我们有一个包含 `input type` 和 `textarea` 元素的表单，如下所示：

```html
<input type="text" required name="name" placeholder="姓名*" data-error-message="请输入您的全名。">
...
<textarea required name="message" placeholder="留言信息*" data-error-message="请在此处输入您的留言信息。"></textarea>
```

我们有一个名为 `required` 的属性，它将在我们的 jQuery 代码中用于检查某个元素是否需要强制输入。我们还有另一个属性 `data-error-message`，用于在某个必填字段留空时显示相应的提示信息。

接下来，我们添加一些 CSS 代码，让 HTML 元素看起来更美观。

```css
*, *:before, *:after {
  box-sizing: border-box;
}

.container {
  max-width: 46em;
  margin: 0 auto;
  width: 100%;
  font: 400 13px/15px Arial;
}

fieldset {
  border-radius: .5em;
  padding: 0 20px 20px 20px;
}

legend {
  font: 800 16px/18px Arial;
}

input[type="text"],
input[type="email"],
input[type="tell"],
textarea {
  background-color: #ffffff;
  border: 1px solid #ccc;
  border-radius: 4px;
  box-shadow: 0 1px 1px rgba(0, 0, 0, 0.075) inset;
  color: #2c3e50;
  font: 400 13px/15px Arial;
  padding: 10px;
  transition: border-color 0.15s ease-in-out 0s, box-shadow 0.15s ease-in-out 0s;
  width: 100%;
}

input:focus {
  border-color: #2c3e50;
  box-shadow: 0 1px 1px rgba(0, 0, 0, 0.075) inset, 0 0 8px rgba(44, 62, 80, 0.6);
  outline: 0 none;
}

.btn {
  background-color: #009948;
  border: 1px solid #18bc9c;
  border-radius: 4px;
  cursor: pointer;
  color: #fff;
  display: inline-block;
  margin-top: 20px;
  padding: 4px 15px;
  white-space: nowrap;
}

.error {
  color: red;
}

label {
  display: block;
  font-size: 0.85em;
  line-height: 1.76471em;
  margin: 5px 0;
  opacity: 0;
}
```

`transition: top 0.3s ease 0s, opacity 0.3s ease 0s;`

```css
}
.fillingStart label {
  opacity: 1;
}
```

现在是时候看看 jQuery 的实际应用了。我们将 jQuery 代码拆分成几个部分，以便在讲解过程中逐步解释。

```javascript
//jQuery
$(document).ready(function () {
  var fieldElement = $('input,textarea'), errorMessage = '';
  $(fieldElement).on('keyup blur', function () {
    var thisElement = $(this);
    if (thisElement.attr('required')) {
      errorMessage = thisElement.attr('data-error-message');
      if (thisElement.val().length > 0) {
        thisElement.parent('div').addClass('fillingStart');
        if (thisElement.next('.error')) {
          thisElement.next('.error').remove();
        }
      } else {
        thisElement.parent('div').removeClass('fillingStart');
        if (thisElement.next('.error').length == 0) {
          thisElement.parent('div').append('<div class="error">' + errorMessage + '</div>');
        }
      }
    }
  });
});
```

在这部分 jQuery 代码中，我们有一个变量 `fieldElement`，用于存储表单字段元素。本例中仅包含 `input` 和 `textarea` 元素。当表单元素触发 `keyup` 或 `blur` 事件时，会调用一个函数。如果当前属性是必填的，则显示我们在 `data-error-message` 中编写的信息。如果用户开始向输入框填写内容，我们会添加一个 CSS 类 `fillingStart`，并移除错误消息的显示。

简单来说，我们只是检查了几个条件，例如元素是否为空，如果为空则显示相应消息。如果字段内容正确，我们则移除该错误类，错误消息也会随之消失。

在接下来的代码块中，我们检查输入的电子邮件 ID 格式是否正确。如果当前元素的 `type` 属性等于 `email`，则当前元素必须以给定的正则表达式开头。如果不满足条件，则会显示一些错误信息。

```javascript
if (thisElement.attr('type') == 'email') {
  if (
    !thisElement.val()
    .toLowerCase()
    .match(/^[_a-z0-9-]+(\.[_a-z0-9-]+)*@[a-z0-9-]+(\.[a-z0-9-]+)*(\.[a-z]{2,4})$/)
  ) {
    if (thisElement.next('.error').length == 0) {
      errorMessage = '请输入有效的电子邮件 ID';
      thisElement.parent('div')
        .append('<div class="error">' + errorMessage + '</div>');
    }
  }
}
```

以下代码将检查 `type` 属性是否等于 `tell`，并依据某个正则表达式判断电话号码是否有效：

```javascript
if (thisElement.attr('type') == 'tell') {
  if (!thisElement.val()
    .toLowerCase()
    .match(/^((\+[1-9]{1,4}[ \-]*)|(\([0-9]{2,3}\) [\-]*)|([0-9]{2,4})[ \-]*)*?[0-9]{3,4}?[ \-]*[0-9]{3,4}?$/)) {
    if (thisElement.next('.error').length == 0) {
      errorMessage = '请输入有效的电话号码';
      thisElement.parent('div')
        .append('<div class="error">' + errorMessage + '</div>');
    }
  }
}
```

以下代码展示了 `:submit` 选择器的用法：

```javascript
$(':submit').on('click', function () {
  var fieldElement = $(this).parents('form').find($('input,textarea')),
    success = true;
  fieldElement.each(function () {
    if ($(this).val() == '') {
      fieldElement.each(function () {
        $(this).focus()
      });
      success = false;
    }
  });
  if (success == true) {
    $(this).parents('form').submit();
  }
});
```

在上述代码中，`:submit` 选择器选中了 `type` 属性为 `submit` 的 `input` 元素，并在 `click` 事件上执行相应操作。如果表单元素都已填写，则提交表单。图 6-5 展示了我们示例中渲染出的表单。

![A978-1-4842-0787-1_6_Fig5_HTML.jpg](img/A978-1-4842-0787-1_6_Fig5_HTML.jpg)

**图 6-5.** 示例中使用的表单

> **注意：** 使用 `input:submit` 作为选择器不会选中 `button` 元素。你可以通过此链接查看代码：[`jsfiddle.net/mukund002/dmq7rfxb/1/`](http://jsfiddle.net/mukund002/dmq7rfxb/1/)。

## 总结

你在第 5 章已经了解了事件处理的基础知识，但本章运用了这些知识，并探讨了一些常见问题及其通过事件处理的解决方案。本章还教你如何处理事件队列。此外，本章还让你熟悉了 jQuery UI 的手风琴组件，并从事件处理的角度解释了如何使用 jQuery 进行表单验证。

在下一章中，我们将讲解 jQuery 中的动画，并介绍多种常用的动画应用，例如幻灯片和灯箱。