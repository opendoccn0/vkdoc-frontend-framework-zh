# 十一、优化模式

本章介绍了几种可用于提高 jQuery 应用程序性能的优化技术，特别是当它们变得庞大和复杂时。

我们将从捆绑和缩小 JavaScript 文件等简单实践开始，并讨论使用`CDN`加载第三方库的好处。然后，我们将继续分析一些用于编写高效 JavaScript 代码的简单模式，并学习如何编写高效的 CSS 选择器，以便使用 jQuery 提高页面的呈现速度和 DOM 遍历。

然后，我们将研究 jQuery 的具体实践，例如 jQuery 复合集合对象的缓存，如何最小化 DOM 操作，并提醒大家注意`委托观察者模式`是`Flyweight 模式`的一个很好的例子。最后，我们将介绍`延迟加载`的先进技术，并演示如何根据用户操作逐步加载实现的不同模块。

在本章结束时，我们将能够将最常见的优化模式应用到我们的实现中，并在将应用程序移动到生产环境之前，将本章用作最佳实践和性能提示的清单。

在本章中，我们将：

*   了解捆绑和缩小 JavaScript 文件的好处
*   了解如何通过 CDN 服务器加载第三方库
*   学习一些简单的 JavaScript 性能技巧
*   了解如何优化 jQuery 代码
*   介绍 Flyweight 模式并展示其一些示例
*   了解如何在用户操作需要时懒散地加载部分应用程序

## 将脚本放在页面末尾附近

加快页面初始呈现速度的第一个技巧是收集所有必需的 JavaScript 文件，并将它们的`<script>`标记放在页面末尾附近，最好在结束`</body>`标记之前。此更改将对初始呈现页面所需的时间产生很大影响，特别是对于具有低速连接的用户（如移动用户）。如果您已经将`$(document).ready()`方法用于与 DOM 相关的所有初始化目的，那么移动`<script>`标记应该不会影响实现的功能。

这样做的主要原因是，即使浏览器并行下载页面的 HTML 和其他资源（CSS、图像等），当遇到`<script>`标记时，浏览器会暂停所有其他内容，直到下载并执行为止。为了克服规范的这一限制，HTLM5 中的`defer` 和`async`等属性已经作为`<script>`标记规范的一部分引入，但不幸的是，最近才开始被一些浏览器采用。因此，即使在较旧的浏览器上，这种做法仍然被广泛用于获得良好的页面加载速度。

### 注

有关`<script>`标签的更多信息，请访问：[https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script](https://developer.mozilla.org/en-US/docs/Web/HTML/Element/script)

## 捆绑和缩小资源

当试图加快页面加载速度时，首先要考虑的是如何减少 HTTP 请求的数量和总大小。这样做的好处在于，浏览器可以下载更大的内容块，而不是花时间等待大量的小往返到达服务器。这对于具有低速连接的用户（如移动用户）尤其有利。

资源连接是一个简单的概念，不需要任何介绍。这可以手动完成，但最好使用捆绑脚本自动化此任务，或者为您的项目引入构建步骤。根据您的开发环境，有不同的捆绑解决方案可供选择。如果您使用`Grunt`或`Gulp`作为开发堆栈的一部分，您可以使用类似`grunt-contrib-concat`（[https://github.com/gruntjs/grunt-contrib-concat](https://github.com/gruntjs/grunt-contrib-concat)）和`gulp-concat`（[https://github.com/contra/gulp-concat](https://github.com/contra/gulp-concat)）的解决方案。

缩小 JavaScript 文件是一个更复杂的过程，它包括一系列应用于目标源代码的代码转换，从删除空白到重命名变量等更复杂的任务。缩小 JavaScript 的流行解决方案包括：

*   YUI 压缩机在[http://yui.github.io/yuicompressor/](http://yui.github.io/yuicompressor/)提供
*   谷歌的闭包编译器可在[https://developers.google.com/closure/compiler/](https://developers.google.com/closure/compiler/)上找到
*   UglifyJS 可在[https://github.com/mishoo/UglifyJS2](https://github.com/mishoo/UglifyJS2)上获得

同样，存在各种各样的解决方案，它们将上述库与您首选的开发环境很好地集成在一起，并使缩小成为一项简单的任务。`Grunt`和`Gulp`的集成示例包括`grunt-contrib-uglify`（[https://github.com/gruntjs/grunt-contrib-uglify](https://github.com/gruntjs/grunt-contrib-uglify)）和`gulp-uglify`（[https://github.com/terinjokes/gulp-uglify](https://github.com/terinjokes/gulp-uglify)）。

最后，请记住，您的代码应该尽可能具有可读性和逻辑结构。绑定和缩小 JavaScript 和 CSS 文件是开发和部署过程中最有效的构建步骤。

### 使用 IIFE 参数

除了有助于避免污染全局名称空间之外，使用 IIFEs 包装您的实现也有助于缩小 JavaScript 文件的大小。让我们看看下面的代码，其中，将 `$`、`window`、`document` 和 `undefined` 变量作为调用参数传递给模块的 IIFE。

```js
(function ( $, window, document, undefined ) { 
    if (window.myModule === undefined) { 
        window.myModule = {}; 
    } 

    myModule.init = function() { /*...*/ };

    $(document).ready(myModule.init); 

})( jQuery, window, document ); 
```

我们在上一章中看到了一个类似的模式，作为创建 jQuery 插件的建议模板的一部分。尽管变量别名不会影响实现的功能，但它允许代码缩小者在比以前更多的地方应用变量重命名，从而产生如下代码：

```js
(function(b, a, c, d) { 
    a.myModule === d && (a.myModule = {}); 
    myModule.init = function() { /*...*/ };
    b(c).ready(myModule.init); 
})(jQuery, window, document); 
```

正如您在上面的代码中所看到的，IIFE 的所有调用参数都被 minifier 重命名为单字母标识符，这增加了缩小的收益，尤其是当原始标识符在多个地方使用时。

### 提示

作为一个额外的好处，别名还可以保护我们的模块，防止原始变量意外地被赋予不同的值。例如，当不使用 IIFE 参数时，来自不同模块内的类似于`$ = {}`或`undefined = 7`的赋值将中断所有实现。

## 使用 CDN

而不是为您的 Web 服务器提供第三方库的所有 JavaScript 和 CSS 文件，您应该考虑使用一个 CDN。使用 CDN 为您的网站使用的库的静态文件提供服务可以加快加载速度，因为：

*   CDN 具有高速连接和多个缓存级别。
*   CDN 有许多地理上分布的服务器，可以更快地交付请求的文件，因为它们离最终用户更近。
*   CDN 有助于并行化资源请求，因为大多数浏览器最多只能从任何特定域同时下载四个资源。

此外，如果用户在访问另一个使用相同 CDN 的网站时缓存了静态资源，那么他或她就不必再次下载这些资源，从而减少了网站加载所需的时间。

下面列出了最广泛使用的 JavaScript 库 CDN，您可以在实现中使用这些 CDN：

*   [https://code.jquery.com/](https://code.jquery.com/)
*   [https://developers.google.com/speed/libraries/](https://developers.google.com/speed/libraries/)
*   [https://cdnjs.com/](https://cdnjs.com/)
*   [http://www.jsdelivr.com/](http://www.jsdelivr.com/)

### 使用 JSDeliver API

CDN 领域的一个新来者是 JSDeliver，它因其独特的特性而越来越受欢迎。除了为现有静态文件提供服务外，JSDeliver 还提供了一个 API（[https://github.com/jsdelivr/api](https://github.com/jsdelivr/api)），这允许我们创建并使用定制捆绑包和我们需要加载的资源，帮助我们最小化我们站点需要的 HTTP 请求。此外，它的 API 允许我们针对具有不同特定性级别的库（主要、次要或 bug 修复版本），甚至允许我们只加载库的特定部分。

例如，看看下面的 URL，它允许我们用一个请求加载 jQuery v1.11.x 的最新 bug 修复版本，以及 jQuery UI v1.10.x 和 Bootstrap v3.3.x 的某些部分：[http://cdn.jsdelivr.net/g/jquery@1.11，jquery。ui@1.10（jquery.ui.core.min.js+jquery.ui.widget.min.js+jquery.ui.mouse.min.js+jquery.ui.sortable.min.js），bootstrap@3.3](http://cdn.jsdelivr.net/g/jquery@1.11,jquery.ui@1.10(jquery.ui.core.min.js+jquery.ui.widget.min.js+jquery.ui.mouse.min.js+jquery.ui.sortable.min.js),bootstrap@3.3)

# 优化常用 JavaScript 代码

在部分中，我们将分析一些性能技巧，这些技巧不是 jQuery 特有的，可以应用于大多数 JavaScript 实现。

## 为循环写得更好

当使用`for`循环对数组或类似数组的集合的项进行迭代时，提高迭代性能的一个简单方法是避免访问每个循环的`length`属性。这可以通过将迭代`length`存储到一个单独的变量来轻松实现，该变量在循环之前声明，甚至与循环一起声明，如下所示：

```js
for (var i = 0, len = myArray.length; i < len; i++) { 
    var item = myArray[i]; 
    /*...*/ 
} 
```

此外，如果我们需要迭代不包含`falsy`值的数组项，我们可以使用一种更好的模式，通常用于迭代包含对象的数组：

```js
var objects = [{ }, { }, { }]; 
for (var i = 0, item; item = objects[i]; i++) { 
    console.log(item); 
}
```

在这种情况下，我们不依赖数组的属性，而是利用对数组越界位置的访问返回`undefined`，这是错误的并停止迭代。此技巧可用于的另一个示例情况是迭代`节点列表`或 jQuery 复合集合对象，如下所示：

```js
var anchors = $('a'); // or document.getElementsByTagName('a');
for (var i = 0, anchor; anchor = anchors[i]; i++) { 
    console.log(anchor.href); 
} 
```

### 注

有关`truthy`和`falsy`JavaScript 值的更多信息，请访问：[https://developer.mozilla.org/en-US/docs/Glossary/Truthy](https://developer.mozilla.org/en-US/docs/Glossary/Truthy) 和[https://developer.mozilla.org/en-US/docs/Glossary/Falsy](https://developer.mozilla.org/en-US/docs/Glossary/Falsy)

# CSS 选择器的写入性能

即使尽管`Sizzle`（jQuery 的选择器引擎）隐藏了基于复杂 CSS 选择器的 DOM 遍历的复杂性，但我们应该了解选择器的执行情况。了解 CSS 选择器如何与 DOM 元素匹配有助于我们编写更高效的选择器，当与 jQuery 一起使用时，这些选择器的性能更好。

高效 CSS 选择器的关键特征是特异性。根据这一点，ID 和类选择器总是比具有许多结果的选择器（如`div`和`*`）更有效。在编写复杂的 CSS 选择器时，请记住它们是从右到左计算的，并且在对每个父元素进行递归测试直到 DOM 根元素之前，选择器都会被拒绝。

因此，使用最右边的选择器时，应尽量具体，以便在选择器执行期间尽可能快地减少匹配的元素。

```js
// initially matches all the anchors of the page 
// and then removes those that are not children of the container 
$('.container a'); 

// performs better, since it matches fewer elements 
// in the first step of the selector's evaluation 
$('.container .mySpecialLinks');
```

另一个性能技巧是在适用的情况下使用子选择器（“父>子”），以消除 DOM 树的所有层次结构上的递归。可以应用这一点的一个很好的例子是，目标元素可以在公共祖先元素的特定后代级别找到：

```js
// initially matches all the div's of the page, which is bad 
$('.container div') ;

// a lot faster than the previous one,
// since it avoids the recursive class checks
// until reaching the root of the DOM tree 
$('.container > div');

// best of all, but can't be used always 
$('.container > .specialDivs');
```

### 提示

同样的提示也可以应用于用于页面样式设置的 CSS 选择器。尽管浏览器一直在尝试优化任何给定的 CSS 选择器，但上述提示可以大大减少呈现网页所需的时间。

### 注

有关 jQuery CSS 选择器性能的更多信息，请访问：[http://learn.jquery.com/performance/optimize-selectors/](http://learn.jquery.com/performance/optimize-selectors/)

# 编写高效的 jQuery 代码

现在让我们继续分析最重要的特定于 jQuery 的性能提示。有关 jQuery 最新性能提示的更多信息，请关注 jQuery 学习中心的相关页面：[http://learn.jquery.com/performance](http://learn.jquery.com/performance)

## 最小化 DOM 遍历

由于 jQuery 使 DOM 遍历变得如此简单，许多 web 开发人员在任何地方都过度使用了`$()`函数，甚至在随后的代码行中，通过执行不必要的代码，使得他们的实现速度变慢。操作的复杂性经常被忽略的一个主要原因是 jQuery 使用的优雅而简约的语法。尽管 JavaScript 浏览器引擎在过去几年中速度快了很多倍，性能与许多编译语言相当，但 DOM API 仍然是它们最慢的组件之一，因此，开发人员必须尽量减少与它的交互。

### 缓存 jQuery 对象

将`$()`函数的结果存储到一个局部变量中，然后使用它对检索到的元素进行操作，这是消除相同 DOM 遍历的不必要执行的最简单方法。

```js
var $element = $('.boxHeader');
if ($element.css('position') === 'static') {
  $element.css({ position: 'relative' });
}
$element.height('40px');
$element.wrapInner('<b>');
```

在前面的章节中，我们甚至建议将重要页面元素的复合集合对象存储为模块的属性，并在应用程序中随处重用它们：

```js
    dashboard.$container = null; 
    dashboard.init = function() { 
        dashboard.$container = $('.dashboardContainer'); 
    };
```

### 提示

当不从页面中删除元素时，在模块上缓存检索到的元素是一种非常好的做法。请记住，在处理寿命较短的元素时，为了避免内存泄漏，您必须确保在从页中删除它们时清除它们的所有引用，或者在需要时检索一个新引用，并将其仅缓存在函数中。

### 作用域元素遍历

而不是为遍历编写复杂的 CSS 选择器，如：

```js
$('.dashboardContainer .dashboardCategories');
```

相反，您可以通过使用已经重试的祖先元素来确定 DOM 遍历的范围，以更有效的方式获得相同的结果。这样，您不仅可以使用更简单的 CSS 选择器来更快地匹配页面元素，还可以减少必须检查的元素数量。此外，生成的实现具有较少的代码重复（比较枯燥），并且使用的 CSS 选择器简单，因此可读性更强。

```js
var $container = $('.dashboardContainer');
$container.find('.dashboardCategories');
```

此外，这种实践对于模块范围的缓存元素（如我们在前几章中使用的元素）效果更好：

```js
$boxContainer = dashboard.$container.find('.boxContainer');
```

### 链接 jQuery 方法

所有 jQuery API 的特征之一是它们是`流畅的`接口实现，使我们能够在单个复合集合对象上链接多个方法调用。

```js
$('.boxContent').html('') 
    .append('<a href="#">') 
    .height('40px') 
    .wrapInner('<b>');
```

正如我们在前几章中所讨论的，链接允许我们减少使用的变量的数量，并以更少的代码重复实现更可读的实现。

## 不要过度

请记住，jQuery 还提供了`$.fn.end()`方法（[http://api.jquery.com/end/](http://api.jquery.com/end/) 作为一种从链式遍历向后移动的方式。

```js
$('.box') 
    .filter(':even') 
    .find('.boxHeader') 
    .css('background-color', '#0F0') 
    .end() 
    .end() // undo the filter and find traversals
    .filter(':odd') // applied on  the initial .box results
    .find('.boxHeader') 
    .css('background-color', '#F00');
```

尽管在许多情况下这是一种方便的方法，但您应该避免过度使用它，因为它会损害代码的可读性和性能。在许多情况下，使用缓存的元素集合而不是`$.fn.end()`会导致更快、更可读的实现。

## 改进 DOM 操作

正如我们前面提到的，DOM API 的广泛使用是使应用程序速度变慢的最常见的因素之一，特别是当用于操作 DOM 树的状态时。在本节中，我们将展示一些在操作 DOM 树时提高性能的技巧。

### 创建 DOM 元素

创建 DOM 元素的最有效的方法是构造一个 HTML 字符串，并使用`$.fn.html()`方法将其附加到 DOM 树中。此外，由于这在某些用例中过于有限，您还可以使用`$.fn.append()`和`$.fn.prepend()`方法，这两种方法速度稍慢，但可能更适合您的实现。理想情况下，如果需要创建多个元素，您应该尝试通过创建一个定义所有元素的 HTML 字符串，然后将其插入 DOM 树来最小化这些方法的调用，如下所示：

```js
var finalHtml = ''; 
for (var i = 0, len = questions.length; i < len; i++) { 
  var question = questions[i]; 
  finalHtml += '<div><label><span>' + question.title + ':</span>' + 
    '<input type="checkbox" name="' + question.name + '" />' + 
  '</label></div>'; 
} 
$('form').html(finalHtml);
```

实现相同结果的另一种方法是使用数组存储每个中间元素的 HTML，然后在插入 DOM 树之前将它们连接起来：

```js
var parts = []; 
for (var i = 0, len = questions.length; i < len; i++) { 
  var question = questions[i]; 
  parts.push('<div><label><span>' + question.title + ':</span>' + 
    '<input type="checkbox" name="' + question.name + '" />' + 
  '</label></div>'); 
} 
$('form').html(parts.join(''));
```

### 注

这是一种常用的模式，因为直到最近，它的性能比将中间结果与“+=”连接起来要好。

### 造型和动画

尽可能使用 CSS 类，通过使用`$.fn.addClass()`和`$.fn.removeClass()`方法进行样式化操作，而不是使用`$.fn.css()`方法手动操作元素的样式。当您需要为大量元素设置样式时，这尤其有用，因为这是 CSS 类的主要目的，而浏览器已经花了数年时间对其进行优化。

### 提示

作为一个额外的优化步骤，您可以将 CSS 类应用于单个公共祖先元素，并使用后代 CSS 选择器应用您的样式，如下所示：[https://developer.mozilla.org/en-US/docs/Web/CSS/Descendant_selectors](https://developer.mozilla.org/en-US/docs/Web/CSS/Descendant_selectors)

当您仍然需要使用`$.fn.css()`方法时，例如，当您的实现需要强制执行时，请使用接受对象参数的调用重载：[http://api.jquery.com/css/#css-属性](http://api.jquery.com/css/#css-properties)。这样，当对元素应用多个样式时，所需的方法调用被最小化，并且代码组织得更好。

此外，避免将操作 DOM 的方法与从 DOM 读取的方法混用，因为这将强制页面回流，以便浏览器可以计算页面元素的新位置。

而不是像这样做：

```js
$('h1').css('padding-left', '2%'); 
$('h1').css('padding-right', '2%'); 
$('h1').append('<b>!!</b>'); 
var h1OuterWidth = $('h1').outerWidth(); 

$('h1').css('margin-top', '5%'); 
$('body').prepend('<b>--!!--</b>'); 
var h1Offset = $('h1').offset();
```

喜欢将非冲突的操作分组在一起，如下所示：

```js
$('h1').css({ 
    'padding-left': '2%', 
    'padding-right': '2%', 
    'margin-top': '5%' 
}).append('<b>!!</b>'); 
$('body').prepend('<b>--!!--</b>'); 

var h1OuterWidth = $('h1').outerWidth(); 
var h1Offset = $('h1').offset();
```

因此，浏览器可以跳过页面的一些重新呈现，从而减少代码执行的暂停。

### 注

有关回流焊的更多信息，请访问以下页面：[https://developers.google.com/speed/articles/reflow](https://developers.google.com/speed/articles/reflow)

最后，请注意，v1.x 和 v2.x 中的所有 jQuery 生成的动画都是使用`setTimeout()`函数实现的。这将在 jQuery 的 v3.x 中发生变化，它计划使用`requestAnimationFrame()`函数，这是创建命令式动画的更好匹配。在此之前，您可以使用`jQuery requestAnimationFrame`插件（[https://github.com/gnarf/jquery-requestAnimationFrame](https://github.com/gnarf/jquery-requestAnimationFrame) 哪只猴子会在 jQuery 可用时为其动画使用`requestAnimationFrame()`功能。

### 操纵分离元件

另一种避免在操作 DOM 元素时对页面进行不必要的重新绘制的方法是将元素与页面分离，并在完成操作后重新附加。使用分离的内存元素速度更快，并且不会导致页面上的回流。

为了实现这一点，我们使用了`$.fn.detach()`方法，与`$.fn.remove()`相比，它保留了分离元素上的所有事件处理程序和 jQuery 数据。

```js
var $h1 = $('#pageHeader'); 
var $h1Cont = $h1.parent(); 
$h1.detach(); 

$h1.css({ 
    'padding-left': '2%', 
    'padding-right': '2%', 
    'margin-top': '5%' 
}).append('<b>!!</b>'); 

$h1Cont.append($h1); 
```

此外，为了能够将被操纵的元素放回其原始位置，我们可以创建一个隐藏的占位符元素并将其插入 DOM 中。此空且隐藏的元素不会影响页面的呈现，并且在将原始项放回其原始位置后将被删除。

```js
var $h1PlaceHolder = $('<div style="display: none;"></div>'); 
var $h1 = $('#pageHeader'); 
$h1PlaceHolder.insertAfter($h1); 

$h1.detach(); 

$h1.css({ 
    'padding-left': '2%', 
    'padding-right': '2%', 
    'margin-top': '5%' 
}).append('<b>!!</b>'); 

$h1.insertAfter($h1PlaceHolder); 
$h1PlaceHolder.remove(); 
$h1PlaceHolder = null; 
```

### 注

有关`$.fn.detach()`方法的更多信息，您可以阅读以下文档：[http://api.jquery.com/detach/](http://api.jquery.com/detach/)

## 引入飞锤模式

根据计算机科学，Flyweight 是一种对象，通过提供与其他对象实例共享的功能和/或数据来减少实现的内存消耗。JavaScript 构造函数函数的`原型`可以被描述为 Flyweights，因为每个对象实例都可以使用其原型中定义的所有方法和属性，直到它覆盖它们为止。另一方面，经典飞锤是与使用它们的对象族分离的对象，通常在特殊数据结构中保存共享数据和功能。

## 使用代表观察员

jQuery 应用程序中 Flyweights 的一个很好的示例是委托观察器，正如我们在[第 2 章](02.html#H5A42-e8d3cd3d052d4ee0b4673af57a64ddef "Chapter 2. The Observer Pattern")中的仪表板示例中所看到的，观察器模式可以通过作为一个大型元素组的集中事件处理程序来大大减少实现的内存需求。通过这种方式，我们可以避免为每个元素设置单独的观察者和事件处理程序的成本，并使用浏览器的事件冒泡机制在单个公共祖先元素上观察它们并过滤它们的来源。

```js
$boxContainer.on('click', '.boxCloseButton', function() { 
    var $button = $(this); 
    dashboard.informationBox.close($button); 
});
```

### 注

实际的 Flyweight 对象是事件处理程序以及附加到祖先元素的回调。

## 使用`$.noop()`

jQuery 库提供了`$.noop()`方法，它实际上是一个空函数，可以在实现之间共享。通过减少`if`语句的数量，使用空函数作为默认回调值简化并提高了实现的可读性。这对于已经封装了复杂功能的 jQuery 插件来说非常方便。

```js
function doLater(callbackFn) { 
    setTimeout(function() { 
        if (callbackFn) { 
            callbackFn(); 
        } 
    }, 500); 
} 

// with $.noop() 
function doLater(callbackFn) { 
    callbackFn = callbackFn || $.noop(); 
    setTimeout(function() { 
        callbackFn(); 
    }, 500); 
} 
```

在这种情况下，当开发人员的实现需求或个人喜好导致使用空函数时，`$.noop()`方法作为一种通过在实现的所有不同部分之间共享单个空函数实例来降低内存消耗的方法非常有用。对实现的每个部分使用`$.noop()`方法的另一个好处是，我们还可以通过简单地检查`callbackFn === $.noop()`来检查传递的函数引用是否为空函数。

### 注

有关更多信息，您可以在以下网址找到文档：[http://api.jquery.com/jQuery.noop/](http://api.jquery.com/jQuery.noop/)

## 使用`$.single` 插件

jQuery 应用程序中 Flyweight 模式的另一个简单示例是 James Padolsey 在其文章中描述的`jQuery.single`插件*76 字节用于更快的 jQuery*，当我们需要在单个页面元素上应用 jQuery 方法时，它试图消除新 jQuery 对象的创建。该实现非常小，创建了一个 jQuery 复合集合对象，该对象在每次调用`jQuery.single()`方法时返回，其中包含用作参数的页面元素。

```js
jQuery.single = (function(){ 
    var collection = jQuery([1]);
    // Fill with 1 item, to make sure length === 1 
    return function(element) { 
        collection[0] = element; // Give collection the element: 
        return collection; // Return the collection: 
    }; 
}());
```

`jQuery.single`插件在`$.fn.on()`等观察者和`$.each()`等迭代方法中使用时非常有用。

```js
$boxContainer.on('click', '.boxCloseButton', function() { 
    // var $button = $(this); 
    var $button = $.single(this);
    // this is not creating any new object
    dashboard.informationBox.close($button); 
});
```

使用`jQuery.single`插件的好处在于，我们创建的对象更少，因此，浏览器的垃圾回收器在释放短生命对象的内存时也会有更少的工作要做。

作为旁注，记住每次调用`$.single()`方法都会返回一个 jQuery 对象的副作用，以及最后一个调用参数将被存储到下一次调用该方法之前的事实：

```js
var buttons = document.getElementsByTagName('button'); 
var $btn0 = $.single(buttons[0]); 
var $btn1 = $.single(buttons[1]); 
$btn0 === $btn1 // this is true
```

此外，如果您使用类似于`$btn1.remove()`的东西，那么元素将不会被释放，直到下一次调用`$.single()`方法将其从插件的内部集合对象中移除。

另一个类似但更广泛的插件是`jQuery.fly`插件，它可以用数组和 jQuery 对象作为参数调用。

### 注

有关`jQuery.single`和`jQuery.fly`的更多信息，您可以访问以下 URL:[http://james.padolsey.com/javascript/76-bytes-for-faster-jquery/](http://james.padolsey.com/javascript/76-bytes-for-faster-jquery/) 和[https://github.com/matjaz/jquery.fly](https://github.com/matjaz/jquery.fly) 。

另一方面，用单个页面元素处理`$()`方法调用的 jQuery 实现并不复杂，只创建一个简单的对象。

```js
jQuery = function( selector, context ) { 
  return new jQuery.fn.init( selector, context ); 
}; 
/*...*/ init = jQuery.fn.init = function( selector, context, root ) { 
  /*... else */ 
  if ( selector.nodeType ) { 
    this.context = this[ 0 ] = selector; 
    this.length = 1; 
    return this; 
  } /* ... */ 
}; 
```

此外，现代浏览器的 JavaScript 引擎在处理短期对象时已经变得相当高效，因为这些对象通常作为方法调用参数传递给应用程序。

# 延迟加载模块

最后，我们将介绍延迟加载模块的先进技术。这种做法的关键概念是，在页面加载期间，浏览器将只下载并执行页面初始呈现所需的模块，而其余的应用程序模块将在页面完全加载后请求，并需要响应用户操作。`RequireJS`（[http://requirejs.org/](http://requirejs.org/) ）是一个流行的 JavaScript 库，用作模块加载器，但对于简单的情况，我们可以使用 jQuery 获得相同的结果。

作为一个例子，我们将使用它在用户第一次单击仪表板的`<button>`后，延迟加载我们在前面章节中看到的仪表板示例的`informationBox`模块。我们将把负责下载和执行 JavaScript 文件的实现抽象为一个名为`moduleUtils`的通用可重用模块：

```js
(function() { 
    'use strict'; 

    dashboard.moduleUtils = dashboard.moduleUtils || {}; 

    dashboard.moduleUtils.getModule = function(namespaceString) { 
        var parts = namespaceString.split('.'); 
        var result = parts.reduce(function(crnt, next){ 
            return crnt && crnt[next]; 
        }, window); 
        return result; 
    }; 

    var ongoingModuleRequests = {}; 

    dashboard.moduleUtils.ensureLoaded = function(namespaceString) { 
        var existingNamespace = this.getModule(namespaceString); 
        if (existingNamespace) { 
            return $.Deferred().resolve(existingNamespace); 
        } 

        if (ongoingModuleRequests[namespaceString]) { 
            return ongoingModuleRequests[namespaceString]; 
        } 

        var modulePromise = $.getScript(namespaceString.toLowerCase() + '.js') 
            .always(function() { 
                ongoingModuleRequests[namespaceString] = null; 
            }).then(function() { 
               return dashboard.moduleUtils.getModule(namespaceString); 
            }); 
        ongoingModuleRequests[namespaceString] = modulePromise; 
        return modulePromise; 
    };

})(); 
```

`getModule()`方法接受模块的名称空间作为字符串参数，并返回模块的单例对象本身或 falsy 值（如果模块尚未加载）。这是通过`Array.reduce()`方法完成的，该方法用于迭代名称空间字符串的不同部分，使用点（`.`）作为分隔符，并从`window`开始计算前一个对象上下文中的每个部分。

### 注

有关方法`Array.reduce()`的更多信息，请访问：[https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array/Reduce)

`ensureLoaded()`是`moduleUtils`模块的主要方法，负责检索和执行尚未加载的模块。它首先使用`getModule()`方法检查请求的模块是否已经加载，如果已经加载，则返回其名称空间对象作为已解析的承诺。

如果模块尚未加载，则下一步是检查`ongoingModuleRequests`对象，以验证请求的模块是否尚未下载。为此，`ongoingModuleRequests`对象使用模块的名称空间字符串作为属性，并存储用于从服务器检索`.js`文件的 AJAX 请求的承诺。如果 Promise 对象可用，那么我们可以推断 AJAX 请求仍在进行中，并且我们返回现有的 Promise，而不是启动新的 Promise。

最后，当上述任何一个都不返回结果时，我们使用前面章节讨论的小写模块文件命名约定，并使用 jQuery 的`$.getScript()`方法启动 AJAX 请求以检索请求的模块文件。为 AJAX 请求创建的承诺被分配给`ongoingModuleRequests`对象的适当属性，然后返回给方法的调用方。当承诺在稍后的某个时间点实现时，我们重新评估模块并将其作为返回的承诺的最终结果返回。此外，无论 AJAX 请求的结果如何，承诺也会从`ongoingModuleRequests`对象中删除，以便在出现网络故障时保持实现的可重用性，并释放为请求分配的内存。

### 注

请记住，当页面通过文件系统加载时，`$.getScript()` 方法可能在某些浏览器中不起作用，但在使用 Apache、IIS 或 nginx 等 web 服务器提供服务时，确实起到了预期的作用。有关`$.getScript()`的更多信息，请访问：[http://api.jquery.com/jQuery.getScript/](http://api.jquery.com/jQuery.getScript/)

在本次演示中，我们对`informationBox`模块的现有实现进行的唯一更改是使其可自初始化，以降低`ensureLoaded()`方法的复杂性。

```js
(function() { 
    'use strict'; 

    dashboard.informationBox = dashboard.informationBox || {}; 

    var $boxContainer = null; 

    dashboard.informationBox.init = function() { /* … */ };

    $(document).ready(dashboard.informationBox.init); 

   /*...*/
})(); 
```

最后，我们还必须更改`categories`模块的实现，以便在使用`informationBox`模块之前使用`ensureLoaded()`方法。正如您在下面看到的，我们必须重构处理仪表板`<button>`上点击事件的代码，因为`ensureLoaded()`方法会返回一个承诺：

```js
// in dashboard.categories.init 
dashboard.$container.find('.dashboardCategories').on('click', 'button', function() { 
    var $button = $(this); 
    var itemName = $button.text(); 

    var p = dashboard.moduleUtils.ensureLoaded('dashboard.informationBox');

    p.then(function(){ 
        dashboard.informationBox.openNew(itemName); 
    }); 
});
```

# 总结

在本章中，我们学习了几种可用于提高 `jQuery` 应用程序性能的优化技术，特别是当它们变得庞大和复杂时。

我们从捆绑和缩小 `JavaScript` 文件等简单实践开始，并讨论了使用 `CDN` 加载第三方库的好处。然后，我们继续分析一些简单的模式来编写高效的 `JavaScript` 代码，并学习如何使用 `jQuery` 编写高效的 `CSS` 选择器来提高页面的呈现速度和 `DOM` 遍历。

我们继续进行 `jQuery` 特定的实践，例如 `jQuery` 复合集合对象的缓存，如何最小化 `DOM` 操作，并提醒您注意委托观察者模式，这是 `Flyweight` 模式的一个很好的示例。最后，我们介绍了延迟加载的高级技术，并演示了如何基于用户操作逐步加载实现的各个模块。

完成本章之后，我们现在能够将最常见的优化模式应用到实现中，并在将应用程序移动到生产环境之前，将本章用作最佳实践和性能提示的检查表。