# 七、动画

到目前为止，动画的主题已经在本书中多次提到，但只是非常基础的部分。你已经做了一些褪色和滑动，但仅此而已-直到现在。jQuery 有一个全功能的动画库，但是它也有自己的怪癖:有时事情并不完全像你预期的那样发生。本章将涵盖这些“疑难杂症”以及更多内容，包括:

*   jQuery 的`animate()`方法，它允许您将大量属性制作成动画。

*   更多的 jQuery 便利方法，比如`fadeOut()`、`slideIn()`等等。

*   jQuery 的动画队列，它决定了动画运行的方式和时间。它们并不总是像你想象的那样运行。

*   初学者在制作动画时常犯的错误——以及如何避免这些错误。

*   增强你的手风琴的动画效果，使它不那么容易出错。

*   臭名昭著的 jQuery 项目:图像滑块。

这将是相当沉重的一章。图像滑块将结合到目前为止你所学的一切。我们开始吧！

## animate()方法

`animate()`方法可用于在一段时间内动态显示元素的许多属性。

### 基本用法

jQuery API 对哪些属性可以被动画化有一个简洁的解释:

> All animated attributes should be animated into a single numerical value unless otherwise stated; Most non-numeric attributes can't be animated with basic jQuery function (for example, `width`, `height` or `left` can be animated, but `background-color` can't unless jQuery. Use color plug-ins). Unless otherwise specified, the attribute value is considered as the number of pixels. Where applicable, units `em` and% can be specified. ( [`http://api.jquery.com/animate/`](http://api.jquery.com/animate/) )

插件可用于动画复杂的属性，如颜色，但你通常会动画有一个独特的价值，如宽度或高度。`animate()`的基本用法与`css()`方法的语法非常相似:

```js
animate({
  property: value,
  property2: value2
}, 500);
```

通常情况下，这是方法中使用的形式。它接受一个将属性与值相关联的键-值对对象。

第二个参数是持续时间。与便利方法一样，这可以是`fast`、`normal`或`slow`——分别是 200、400 和 600 毫秒的快捷方式。否则，以毫秒为单位指定一个值。如果您没有指定持续时间，则默认使用 400 秒(或“正常”)。

你也可以传入另一个参数，一个回调函数，在本书中你已经用过几次了。当处理动画时，回调函数是动画结束后执行的函数。

您可能想知道为什么不能简单地调用`animate()`然后运行如下代码:

```js
$("div").animate({ "height": 50 }, 500);
$("p").text("animation finished");
```

这背后的原因归结于 jQuery 如何处理动画。它不只是运行动画，然后移动到下一行。它让动画开始，然后在动画进行过程中移动到下一行——因此需要使用回调。稍后您将对此进行更详细的研究。

添加回调函数非常简单:

```js
animate({
  property: value,
  property2: value2
}, 500, function() {
  console.log("finished");
});
```

在回调函数中，`this`的值将引用刚刚被动画化的 DOM 元素。如果您想对该对象使用 jQuery 方法，只需将它传递给 jQuery，如下所示:`$(this)`。

### 松开

jQuery 中的动画支持缓动函数，该函数指定动画在动画中不同点的运行速度。例如，您可以选择让动画在除了最后几个瞬间之外的所有瞬间都快速移动，在最后几个瞬间，您可以减慢它的速度，以便它慢慢进入最终位置。默认情况下，jQuery 只支持两种缓解方法:`linear`和`swing`。Swing 是默认的，所以如果你没有指定一个特殊的缓动方法，swing 将被使用。

图 7-1 显示了摆动和直线的区别。上面的线是摆动的，下面的线是线性的。x 轴是时间，y 轴是距离。

`img/A310335_2_En_7_Fig1_HTML.jpg`

图 7-1。

A graph showing how the animation progresses by comparing “swing” and “linear”

这个图表摘自詹姆斯·帕多尔塞的 jQuery Easing 说明( [`https://j11y.io/demos/jquery/easing/`](https://j11y.io/demos/jquery/easing/) )，这是一个伟大的网站，查看所有不同的缓解效果。你可以看到两者之间有一个微妙的区别:线性以恒定的速度前进，而摆动开始缓慢，然后加速，然后再次减速。

jQuery UI(用户界面)项目中内置了进一步的缓动效果( [`http://jqueryui.com`](http://jqueryui.com) )。jQuery UI 项目是一组用于公共 UI 组件的 jQuery 插件，但它也包含额外的 jQuery 附加组件，包括一组缓解效果。稍后，您将使用一些额外的缓动函数，但现在，看看如何使用线性函数而不是默认的 swing 来制作动画:

```js
$("div").animate({
  "height": 500
}, 500, "linear");
```

要使用的缓和方法只是作为第三个参数进入`animate()`函数。这一点在`animate()`的 jQuery 文档中有所体现:

```js
animate( properties [, duration] [, easing] [, complete] )
```

这表明`animate()`方法最多可以接受四个参数。方括号中的参数是可选的。jQuery 足够聪明，可以判断出哪些参数是传入的，哪些是不传入的。如果您想传入一个回调函数，以及要使用的缓动函数，只需将它作为最后一个参数添加即可:

```js
$("div").animate({
  "height": 500
}, 500, "linear", function() {
  console.log("finished!");
});
```

### 传入两个对象

当传入这么多参数时，事情会变得有点混乱，所以您可以为其他参数传入第二个对象:

```js
$("div").animate({
  "height": 500
}, {
  "duration": 500,
  "easing": "linear",
  "complete":  function() { console.log("finished!"); }
});
```

在第二个对象中，不需要以任何顺序定义参数。按名称传递它们可以更容易地看到发生了什么。有些人喜欢这样，有些人不喜欢。这往往是个人偏好。

### 动画快捷方式

大多数情况下，您将设置一个值— `height, width, opacity`的动画，或者其他。我通常将动画设置到特定的高度，也许是为了在用户悬停在链接上时显示额外的信息，或者是为了视觉效果而让内容滑入:

```js
$("div").animate({ "height": 300 }, 500);
```

但是，通常情况下，您通常会将动画制作到相对于元素原始高度的高度。您可能需要展开元素以显示更多文本，或者如果元素包含允许输入的文本区域，用户可能需要展开文本框以容纳消息。jQuery 让您像这样制作动画:

```js
$("div").animate({ "height": "+=200px" }, 500);
```

这使得`div`比开始时多了 200 个像素。你也可以使用`"-="`来制作比开始时少 200 的动画。

当然，你并不局限于像素动画。jQuery 假设您是按像素制作动画，但是您也可以按 ems、百分比或任何其他有效单位制作动画。只需指定它，就像这样:

```js
$("div").animate({ "height" : "+=10%" }, 500);
```

现在你对动画方法已经比较熟悉了，让我们看看一些更流行的便捷方法以及它们的动画效果。

## 更多方便的方法

您已经遇到了最常见的便利方法，但是在您深入研究动画之前，最好先回顾一下它们——这样您就知道它们实际上是做什么的，并且您可以轻松地使用它们。这不会花很长时间，因为大多数方便的方法都遵循相同的模式，并且可以通过两种方式调用它们:

```markdown
## 衰退

fade 方法用于通过动画显示元素的 `opacity` 属性来淡化元素。它们如下:

*   `fadeIn();`

*   `fadeOut();`

*   `fadeToggle();`

*   `fadeTo();`

唯一变化的方法就是 `fadeTo()`。它需要一个额外的必需参数，即淡化元素的不透明度值。这是一个介于 0(透明)和 1(完全不透明)之间的数字。因为不透明度是第二个参数，这意味着还必须提供持续时间:

```js
$("div").fadeTo(500, 0.5);
```

这有点不直观，可能会让你犯几次错误，但是你很快就会习惯的。

> **Note**
> 方便的方法也设置元素的 `display` 属性。例如，当 `fadeOut()` 运行时，它将不透明度设置为 0，然后将显示属性设置为 `"none"`。然而 `animate()` 不这样做。它只会让你要求它做的事情变得生动，仅此而已。

## 滑

slide 方法反映了 fade 方法，唯一的遗漏是没有匹配的“slideTo”方法。这是因为你很少会想让一个元素的高度既不是 0 也不是它的初始高度。请记住，如果没有一个方便的方法能完全满足您的需求，那么只需使用 `animate()`。这些方法只是围绕着 `animate()` 方法的方便的包装器，以便提供通用功能的快捷方式。

*   `slideUp();`

*   `slideDown();`

*   `slideToggle();`

> **Note**
> 如果您发现自己在滑入/淡入某个元素之前检查它是否可见，使用切换方法可以节省一些工作。

## 滑动和褪色

jQuery 还有三种很少使用的方法来显示和隐藏元素:

*   `show()`

*   `hide()`

*   `toggle()`

调用时没有任何参数，它们可以立即显示或隐藏一个元素。但是，如果您传入任何参数，它们会变成动画，同时显示宽度、高度和不透明度。这些方法采用与 slide 和 fade 方法相同的参数:持续时间和回调，或者持续时间、缓动和回调。

## 动画队列

当您在单个元素上运行多个动画时，它们不会同时运行，而是被添加到 jQuery 的动画队列中。您可以通过一个示例看到这一点。

创建一个新的 `index.html` 文件，并填入以下内容:

```js
<!DOCTYPE html>
<html>
  <head>
    <title>Chapter 07, Exercise 01</title>
    <script src="jquery.js"></script>
    <script src="app.js"></script>
    <link rel="stylesheet" type="text/css" href="style.css" />
  </head>
  <body>
    <div id="box">
      box!
    </div>
  </body>
</html>
```

设计 `div` 的样式，以便更容易看到正在发生的事情:

```js
#box {
  width: 500px;
  height: 500px;
  background: blue;
}
```

然后将以下代码添加到 `app.js`:

```js
$(function() {
  $("div")
    .animate({ "height" : 300 })
    .fadeOut()
    .show(500)
    .animate({ "width" : 100 })
    .css("background", "red");
});
```

在浏览器中打开 `index.html`。在动画结束之前，你会看到 `div` 的背景变成红色。这是因为 jQuery 将动画一个接一个地排队运行。

浏览器只有一个线程，这意味着它一次只能运行一位代码。多线程应用能够在不同时间运行多个代码块，这意味着它们可以同时做多件事情。多线程允许任务异步执行，而不是同步执行。在浏览器中，这是不可能的。如果一段代码运行了很长时间，用户将无法使用浏览器，因为这段代码会运行并阻塞线程。

为了解决这个问题，jQuery 对其动画做了一些变通，以确保它们是非阻塞的，以便用户能够在动画运行时与页面进行交互。当您调用 `animate()`——或者任何调用 `animate()` 的方法——该动画被添加到一个队列中。这个队列是先进先出(FIFO)队列，这意味着动画被添加到队列中，然后按照添加的顺序运行。一旦一个动画结束，它将触发队列中的下一个动画，如果它存在的话。

这就是为什么 `div` 的背景很快变成红色。第一个动画开始运行，然后所有其他的都被添加到队列中，这意味着对 `css()` 方法的调用实际上几乎在第一个动画开始时就发生了。

jQuery 通过一系列的 `setTimeout()` 调用来执行动画。`setTimeout()` 是一个 JavaScript 方法，在定义的时间间隔后运行代码。当你运行代码使 `div` 的不透明度从 1 到 0 时，它实际上会随着时间的推移对不透明度做大量非常小的改变来模拟动画。没有实际的褪色发生。这只是非常迅速地改变了少量的不透明度，给人以动画的错觉。

### 常见的问题

此队列的一个常见问题是动画的堆积。接下来，您将构建一些代码，在每次单击标题时将动画显示一个 `div`,这样您就可以看到它的实际效果。

用以下内容创建一个 `index.html` 文件:

```js
<!DOCTYPE html>
<html>
  <head>
    <title>Chapter 07, Exercise 02</title>
    <script src="jquery.js"></script>
    <script src="app.js"></script>
    <link rel="stylesheet" type="text/css" href="style.css" />
  </head>
  <body>
    <h5>Animate</h5>
    <div id="box">
      box!
    </div>
  </body>
</html>
```

在 `style.css` 中添加一些样式:

```js
#box {
  width: 500px;
  height: 500px;
  background: blue;
}
```

而 JavaScript 在 `app.js`:

```js
$(function() {
  $("h5").on("click", function() {
    $("div").fadeToggle(500);
  });
});
```

如果你运行这个并点击标题，你会看到 `div` 淡出。再点一下就会淡入。现在试着快速点击标题多次。您将看到队列在运行。动画将会建立起来，当您停止单击时，动画仍然会运行，从而产生滞后效果。如果您想避免这种影响，您需要一种在每次运行新动画时清除队列的方法。谢天谢地，jQuery 开发人员也想到了这一点，并提供了 `stop()` 方法( [`http://api.jquery.com/stop/`](http://api.jquery.com/stop/) )。

`stop()` 方法让你清除所有排队的动画。为了避免累积，您可以在添加新动画之前清除当前队列，这意味着您永远不会遇到滞后效应的情况。

首先，尝试将您的 `app.js` 文件更改为以下内容:

```js
$(function() {
  $("h5").on("click", function() {
    $("div").stop().fadeToggle(500);
  });
});
```

尝试多次单击标题。这并不完全符合你的要求。正如 jQuery API 解释的那样:“当在元素上调用 `.stop()` 时，当前运行的动画(如果有的话)会立即停止。”

如果你点击它很多次，`div` 会在动画中的随机点停止动画。当不带参数调用 `stop()` 时，当前动画立即停止，队列中的下一个动画开始。在清空队列之前，您可能想要完成当前动画。从 jQuery 1.7 开始，`stop()` 方法有三个可选参数:`queue`、`clearQueue` 和 `jumpToEnd`，其中最后两个是布尔值，默认为 `false`。

第一个参数是一个字符串，表示包含要停止的动画的队列的名称。如果将 `true` 作为第二个参数传入，jQuery 将清除整个动画队列，清除积压。

如果为第三个参数传递 `true`，jQuery 将立即跳到动画的结尾。因此，如果当以 `true` 作为第二个参数调用 `stop()` 时，`div` 正处于淡入的中途，`div` 将立即完全淡入。

您需要这两者的结合:

```js
methodName(duration, callback);

methodName(duration, easing, callback);
```

这三个参数都是可选的。所有即将出现的方法都遵循这种模式，除非另有说明。
```

## stop() 方法详解

```js
$(function() {
  $("h5").on("click", function() {
    $("div").stop(true, true).fadeToggle(500);
  });
});
```

在浏览器中运行页面并频繁点击。当您单击时，您会清除队列并结束当前动画，导致没有堆积，从而防止滞后。在任何复杂的滑动功能中，你最有可能使用`stop(true, true)`。

这也是为什么回调在动画中如此重要——它们是确保其中的代码只在动画完成时运行的唯一方法。当您不带参数调用`stop()`时，回调函数不会被调用。回调函数只在动画结束时调用。如果在第二个参数为真的情况下调用`stop`使动画在调用`stop()`时立即完成，那么回调将被调用，因为动画已经完成，即使它必须比预期更快完成。

与`stop()`类似的方法是`finish()`。在 jQuery 1.9 中添加，它完成所有当前正在运行的动画，并删除队列中的所有内容。这两种方法最大的区别在于，`stop()`设置当前动画的值并删除队列中的所有内容，而`finish()`将队列中动画的所有属性设置为结束值。

## 修理你的手风琴

前面的问题也是你的手风琴所面临的问题。让我们回顾一下在第六章的结尾，你和你的手风琴在哪里。下面是`index.html`:

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Chapter 06, Accordion</title>
    <script src="jquery.js"></script>
    <script src="app.js"></script>
    <link rel="stylesheet" type="text/css" href="style.css" />
  </head>
  <body>
    <div id="accordion">
      <h2>Heading</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
      <h2>Heading 2</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
      <h2>Heading 3</h2>
      <p>Lorem ipsum dolor sit amet, consectetur adipisicing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.</p>
    </div>
  </body>
</html>
```

和一些快速的造型:

```css
#accordion {
  width: 500px;
  border: 1px solid black;
}

#accordion h2 {
  padding: 5px;
  margin: 0;
  background: #ddd;
}

#accordion p {
  padding: 0 5px;
}
```

这是造成滞后问题的 JavaScript 代码:

```js
$(function() {
  var accordion = $("#accordion");
  var headings = $("h2");
  var paragraphs = $("p");
  paragraphs.not(":first").hide();
  accordion.on("click", "h2", function() {
    var t = $(this);
    var tPara = t.next();
    if(!tPara.is(":visible")) {
      tPara.trigger("showParagraph");
    }
  });

  accordion.on("showParagraph", "p", function() {
    paragraphs.slideUp("normal");
    $(this).slideDown("normal");
  });
});
```

由于标题之间的间隙，实际上很难点击足够的次数来造成任何巨大的延迟，因为你没有动画一个已经可见的段落。这意味着很难点击不同的标题来造成滞后，因为一旦该部分可见，点击相同的标题不会做任何事情。通过改变绑定到您触发的`showParagraph`事件的函数，修复任何“滞后”效应的可能性:

```js
accordion.on("showParagraph", "p", function() {
  paragraphs.stop(true, true).slideUp("normal");
  $(this).stop(true, true).slideDown("normal");
});
```

接下来，尝试几种不同的缓动选项。正如前面所解释的，大多数都存在于 jQuery UI 中，所以您需要包含它才能访问它们。然而，仅仅为了它的简化功能而包含整个 jQuery UI 库将是对空间的巨大浪费。令人欣慰的是，该网站让你可以只使用你需要的位( [`http://jqueryui.com/download/`](http://jqueryui.com/download/) )进行定制构建，如图 7-2 所示。

![图 7-2。](img/A310335_2_En_7_Fig2_HTML.jpg)

The jQuery UI custom builds page

你唯一需要勾选的是效果核心。不要担心勾选任何其他方框或在页面底部填写主题。一旦你点击下载按钮，你会得到一个压缩文件。解压缩 zip 文件后，您会看到如图 7-3 所示的文件夹结构。

![图 7-3。](img/A310335_2_En_7_Fig3_HTML.jpg)

The resulting download from the jQuery UI custom build page

您需要的文件(在撰写本文时)称为`jquery-ui-1.12.1.custom.min.zip`。解压文件并使用“jquery-ui-min.js”。这是定制的，但为你缩小了。将它复制到您的项目文件夹中，并将其重命名为更短的名称，比如简单的`jqueryui.js`。

## jQuery UI 缓动效果

进入`index.html`并编辑顶部，添加一个包含`jquery-ui-min.js`文件的链接。确保在 jQuery 源代码之后这样做，因为 jQuery UI 不出所料地依赖于 jQuery:

```js
<script src="jquery.js"></script>
<script src="jqueryui.js"></script>
<script src="app.js"></script>
<link rel="stylesheet" type="text/css" href="style.css" />
```

要查看现在可用的所有缓解选项，请查看 jQuery UI 文档页面( [`https://api.jqueryui.com/easings/`](https://api.jqueryui.com/easings/) )。试试`"easeInBack"`:

```js
accordion.on("showParagraph", "p", function() {
  paragraphs.stop(true, true).slideUp("normal", "easeInBack");
  $(this).stop(true, true).slideDown("normal", "easeInBack");
});
```

随意试用几款，找到你最喜欢的。最终，我们选定了`"easeInCirc"`:

```js
accordion.on("showParagraph", "p", function() {
  paragraphs.stop(true, true).slideUp(1000, "easeInCirc");
  $(this).stop(true, true).slideDown(1000, "easeInCirc");
});
```

这段代码有很多重复。这两行看起来非常相似，如果您想更改持续时间或缓动，您必须在两行上进行更改。这从来都不是一个好兆头。正是这种时候，你应该把它抽象成一个效用函数:

```js
var animateAccordion = function(elem, duration, easing) {
  paragraphs.stop(true, true).slideUp(duration, easing);
  $(elem).stop(true, true).slideDown(duration, easing);
}
```

该函数有三个参数:`elem`，它指的是您想要向下滑动的元素，以及`duration`和`easing`。然后，它像以前一样做同样的动画，向上滑动所有段落，向下滑动活动元素。这确实整理了事件处理程序:

```js
accordion.on("showParagraph", "p", function() {
  animateAccordion(this, 600, "easeInCirc");
});
```

这可能看起来没什么变化，但在我们看来，让事情变得尽可能简单真的很重要。我们倾向于将这些小函数称为“效用函数”从长远来看，它们节省了大量的时间和打字——而且你几乎肯定会在未来的项目中发现它们的用处。

## 图像滑块

是时候开始构建图像滑块了。

在深入研究代码之前，您需要考虑您需要它如何工作。在进入 JavaScript 之前，您还必须做一些 CSS 工作。图像列表将被表示为一个无序列表。然后，您可以设置图像的样式，使它们水平布局。你可以根据需要列出足够多的清单来容纳所有人。接下来，这个无序列表位于一个`div`中，它只有一个图像那么宽，它的溢出属性设置为 hidden。这样，只显示当前图像。然后，操纵无序列表的边距，以动画形式显示图像。

这一切都很简单。只是听起来比实际情况更糟！

从初始设置开始。创建一个新目录，并将 jQuery 源文件放入其中。你还需要`index.html`、`style.css`和`app.js`文件。

将以下内容添加到您的`index.html`:

```js
<!DOCTYPE html>
<html>
  <head>
    <title>Chapter 07 Slider</title>
    <script src="jquery.js"></script>
    <script src="app.js"></script>
    <link rel="stylesheet" type="text/css" href="style.css" />
  </head>
  <body>
    <div id="slider">
      <ul>
        <li><img src=" https://unsplash.it/300/300/?random " alt="Random Image" /></li>
        <li><img src=" https://unsplash.it/300/300/?random " alt="Random Image" /></li>
        <li><img src=" https://unsplash.it/300/300/?random " alt="Random Image" /></li>
        <li><img src=" https://unsplash.it/300/300/?random " alt="Random Image" /></li>
        <li><img src=" https://unsplash.it/300/300/?random " alt="Random Image" /></li>
      </ul>
    </div>
  </body>
</html>
```

我们使用相当棒的 Unsplash It 网站( [`http://unsplash.it`](http://unsplash.it) )来提供占位符图片。它们在列表项中表示。您需要对这些进行样式化，所以将以下内容添加到您的`style.css`中:

```js
#slider {
  width: 300px;
  height: 300px;
}

#slider ul {
  list-style: none;
  width: 1500px;
  height: 300px;
  margin: 0;
  padding: 0;
}
#slider li {
  float: left;
  width: 300px;
  height: 300px;
}
```

如果你查看页面，你应该会看到所有的图片都排成一行离开页面，如图 7-4 所示。

img/A310335_2_En_7_Fig4_HTML.jpg)

图 7-4。

Random images, aligned in a row following the small CSS additions

您可以通过将`overflow: hidden;`添加到`#slider` `div`中来解决这个问题，如下所示。当你这样做的时候，你得到的只是一个随机的图像，就像预期的那样(见图 7-5 )。

img/A310335_2_En_7_Fig5_HTML.jpg)

图 7-5。

Once overflow: hidden; is added, only the first random image is visible.

```js
#slider {
  width: 300px;
  overflow: hidden;
  height: 400px;
}
```

最后，添加按钮，让用户通过滑块向前和向后导航。将这些添加到无序列表的结束标记之后:

```js
<span class="button back">Back</span>
<span class="button next">Next</span>
```

然后设计它们的样式:

```js
.button {
  font-family: Arial, sans-serif;
  font-size: 14px;
  display: block;
  padding: 6px;
  border: 1px solid #ccc;
  margin: 10px 0 0 0;
}

.back {
  float: left;
}
.next {
  float: right;
}
```

也给身体一点填充，只是稍微移动滑块，以便更容易看到:

```js
body {
  padding: 50px;
}
```

所有这些样式都让您准备好使用 JavaScript。你的图像滑块和按钮看起来应该如图 7-6 所示。

img/A310335_2_En_7_Fig6_HTML.jpg)

图 7-6。

The fully styled image slider and buttons , ready to be implemented

每当你处理一个相当复杂的问题时，考虑列出你需要的所有功能，然后一点一点地实现它。你需要做的是:

*   当单击 Back 按钮时，将无序列表动画化，使其边距增加 300 像素(一个图像的宽度)。

# 图像滑块实现指南

## 功能概述

*   当单击“下一步”按钮时，动画显示无序列表，将边距减少 300 个像素。
*   如果在第一个图像，禁用后退按钮。
*   如果在最后一个图像，禁用下一个按钮。

一旦你完成了所有这些，你将会看到添加更复杂的功能。然而，前面的已经足够让你坚持下去了。所以，让我们开始吧！

## 变量初始化

首先，存储一些你肯定会用到的变量:

```js
$(function() {
  var sliderWrapper = $("#slider");
  var sliderList = sliderWrapper.children("ul");
  var sliderItems = sliderList.children("li");
  var buttons = sliderWrapper.children(".button");
});
```

## 创建动画函数

接下来，创建一个函数来激活你的滑块。它需要两个参数:动画的方向，或者是`"+"`或者是`"-"`，以及动画应该持续的时间。这里有一个例子:

```js
var animateSlider = function(direction, duration) {
  if(direction === "+") {
    sliderList.animate({
      "margin-left" : "+=300px"
    }, duration);
  } else {
    sliderList.animate({
      "margin-left" : "-=300px"
    }, duration);
  }
};
```

这是一个非常简单的函数，它只是根据方向参数是`"+"`还是`"-"`来上下移动 300 个像素。这里当然有一些重构的空间——有很多重复的代码——但是现在的重点是让一个基本的实现工作，然后重新访问代码。

## 按钮事件处理

现在您已经有了这个函数，您需要在单击按钮时运行它。这也很简单:

```js
buttons.on("click", function() {
  if($(this).hasClass("back")) {
    animateSlider("+", 1000);
  } else {
    animateSlider("-", 1000);
  };
});
```

如果你刷新页面，你有一个工作滑块！您只完成了前两个要点，但是恭喜您，您已经实现了一个基本的图像滑块！真的没那么糟。

## 功能优化

在进入下两个要点之前，做一些重构，特别是在`animateSlider()`方法中:

```js
var animateSlider = function(direction, duration) {
  if(direction == "+") {
    sliderList.animate({
      "margin-left" : "+=300px"
    }, duration);
  } else {
    sliderList.animate({
      "margin-left" : "-=300px"
    }, duration);
  }
};
```

这里的重复是可怕的。您只想让对`animate`的呼叫出现一次。原来有一种简单的方法可以解决这个问题:

```js
var animateSlider = function(direction, duration) {
  sliderList.animate({
    "margin-left" : direction + "=300px"
  }, duration);
};
```

当您传递方向时，您只需将`"=300px"`添加到`direction`变量，这将为您提供`"+=300px"`或`"-=300px"`，这正是您所需要的。那好多了。

现在看看按钮上的 click 事件处理程序:

```js
buttons.on("click", function() {
 if($(this).hasClass("back")) {
    animateSlider("+", 1000);
  } else {
    animateSlider("-", 1000);
  };
});
```

还是那句话，两次调用`animateSlider()`很乱。这里有一个很好的解决方案，可以将事件处理程序精简为一行代码:

```js
buttons.on("click", function() {
  animateSlider(($(this).hasClass("back") ? "+" : "-"), 1000);
});
```

这里你使用了一个三元运算符。花点时间更仔细地研究一下:

```js
($(this).hasClass("back") ? "+" : "-")
```

这只是一个语法上的快捷方式

```js
if($(this).hasClass("back")) { return "+" } else { return "-" }
```

问号左边的位被评估为真或假。如果为真，则返回问号后的项。如果为 false，则返回冒号后的位。所以在这里，如果按钮有一个`"back"`的类，就会返回`"+"`；但是如果它没有那个类，它将返回`"-"`。在这里要小心。虽然你是在往回走，但实际上你是在积极地给页边空白添加动画效果——尽管一开始看起来有些违反直觉。

这让你的整个滑块看起来更整洁。所有这些功能只需 16 行代码！

## 完整代码

```js
$(function() {
  var sliderWrapper = $("#slider");
  var sliderList = sliderWrapper.children("ul");
  var sliderItems = sliderList.children("li");
  var buttons = sliderWrapper.children(".button");

  var animateSlider = function(direction, duration) {
    sliderList.animate({
      "margin-left" : direction + "=300px"
    }, duration);
  };

  buttons.on("click", function() {
    animateSlider(($(this).hasClass("back") ? "+" : "-"), 1000);
  });
});
```

## 边界条件处理

新的问题是，你可以无限地点击任何一个按钮，而页边空白仍然是动态的，在图像应该在的地方留下一个空白。

如果无序列表的 margin 设置为 0，这意味着您在第一个图像，因此 Back 按钮应该被禁用。如果边距设置为–1200 像素，则位于最后一幅图像。这个值就是图像的宽度，乘以你拥有的图像数量。首先，编写一个 helper 函数来告诉你滑块是否在开头:

```js
var isAtStart = function() {
  return parseInt(sliderList.css("margin-left"), 10) === 0;
};
```

这使用了一个新的叫做`parseInt()`的 JavaScript 方法，您还没有见过。它接受一个字符串并把它转换成一个整数。对于字符串`"300px"`，它将返回整数 300。它采用的第二个参数是字符串的基数。这是可选的，但是强烈建议您使用它来保证预期的结果。通常情况下，你会使用十进制。如果边距为 0，则您在开始处；如果它不是 0，你就不是在开始，所以你可以简单地返回`parseInt(sliderList.css("margin-left"), 10) == 0`作为结果。它被评估为真或假。

现在重新编写事件处理程序。这里有一个如何做到这一点的例子:

```js
buttons.on("click", function() {
  var $this = $(this);
  var isBackBtn = $this.hasClass("back");
  if(isBackBtn && isAtStart()) {
    return;
  }
  animateSlider(( isBackBtn ? "+" : "-"), 1000);
});
```

这存储了`$this.hasClass("back")`的结果，因为很可能你至少会引用它两次。然后，如果`isBackBtn`为真并且`isAtStart()`也为真，您只需`return`，它将返回并停止事件处理程序的任何进一步执行。这可以确保当您到达开头时,“后退”按钮不起作用。

接下来，当用户在滑块末尾单击后退按钮时，执行相同的操作:

# 这是基本的 JavaScript 滑块。

你必须在这里多做一点工作。首先，通过获取单个列表项的宽度来计算图像的宽度。最大边距是项目的宽度乘以图像的数量，再减去 1。这是因为边距为 0 时，显示第一幅图像；所以在–300 像素时，它显示的是第二幅图像，而不是第一幅。你`return`如果滑块边距确实是最大边距。您的事件处理程序变成

```js
buttons.on("click", function() {
  var $this = $(this);
  var isBackBtn = $this.hasClass("back");
  if(isBackBtn && isAtStart()) {
    return;
  }
  if(!isBackBtn && isAtEnd()) {
    return;
  }
  animateSlider(( isBackBtn ? "+" : "-"), 1000);
});
```

但是您可以使用 or (`||`)运算符将这些条件合并在一起:

```js
buttons.on("click", function() {
  var $this = $(this);
  var isBackBtn = $this.hasClass("back");
  if( (isBackBtn && isAtStart()) || (!isBackBtn && isAtEnd()) ) { return; }
  animateSlider(( isBackBtn ? "+" : "-"), 1000);
});
```

请注意，这也将`return`语句和大括号放在同一行，原因很简单，因为在单独一行中只显示“return”似乎是对空间的愚蠢浪费。您的四个要点已经完成——全部在 31 行 JavaScript 中完成:

```js
$(function() {
  var sliderWrapper = $("#slider");
  var sliderList = sliderWrapper.children("ul");
  var sliderItems = sliderList.children("li");
  var buttons = sliderWrapper.children(".button");

  var animateSlider = function(direction, duration) {
    sliderList.animate({
      "margin-left" : direction + "=300px"
    }, duration);
  };

  var isAtStart = function() {
    return parseInt(sliderList.css("margin-left"), 10) === 0;
  };

  var isAtEnd = function() {
    var imageWidth = sliderItems.first().width();
    var imageCount = sliderItems.length;
    var maxMargin = -1 * (imageWidth * (imageCount-1));
    return parseInt(sliderList.css("margin-left"), 10) === maxMargin;
  }

  buttons.on("click", function() {
    var $this = $(this);
    var isBackBtn = $this.hasClass("back");
    if( (isBackBtn && isAtStart()) || (!isBackBtn && isAtEnd()) ) { return; }
    animateSlider(( isBackBtn ? "+" : "-"), 1000);
  });

});
```

## 在结束本章之前

还有最后一件事要讲:动画滞后问题。您还希望能够传递一个对`animateSlider()`函数的回调，因为当您稍后改进这个滑块时(您将把它变成一个插件)，它可能会派上用场:

```js
var animateSlider = function(direction, duration, callback) {
  sliderList.stop(true, true).animate({
    "margin-left" : direction + "=300px"
  }, duration, callback);
};
```

你所需要做的就是调用`stop(true, true)`，这将导致它清空动画队列，并在开始下一个动画之前立即到达当前正在运行的动画的末尾。使用回调很简单:你只需让你的`animateSlider()`方法接受参数并将其传递给`animate()`方法。如果不需要使用回调，就不必传入一个。jQuery 会发现回调是未定义的，不会尝试执行它。

如果你连续点击“下一页”按钮几次，你会发现你点击的次数足够多，以至于它可以滚动到末尾。这是为什么？这是因为只有当 margin 正好是–1200 时，`isAtEnd()`方法才返回 true。但是，如果你在播放动画时点击“下一页”按钮，页边距在–900 到–1200 之间。因此，您实际上想要检查边距是否小于(负值，记住)-900，即`the imageWidth * (imageCount - 2)`:

```js
var isAtEnd = function() {
  var imageWidth = sliderItems.first().width();
  var imageCount = sliderItems.length;
  var maxMargin = -1 * (imageWidth * (imageCount-2));
  return parseInt(sliderList.css("margin-left"), 10) < maxMargin;
}
```

这解决了这个问题，但是后退按钮有类似的问题。同样，您只需要检查边距是否大于–300 像素，而不是正好为零。

```js
var isAtStart = function() {
  return parseInt(sliderList.css("margin-left"), 10) > -300;
};
```

现在你有了一个更加健壮的滑块。

### 摘要

你的滑球还有很多工作要做。在本书的后面，当您将它转换为 jQuery 插件时，您将会看到这一点。作为将它转化为插件的过程的一部分，您将重构和重做它。您还将看到如何让它无限无缝地滚动。

动画是 jQuery 的重要组成部分。这是一个重要的章节:您已经改进了您的手风琴，编写了迄今为止最复杂的 JavaScript，并且了解了 jQuery 的动画是如何在幕后工作的。