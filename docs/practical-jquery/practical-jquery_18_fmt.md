# jQuery 的 `animate()`

jQuery 框架提供了 `animate()` 函数，该函数在大多数情况下表现良好。网页中的动画过程主要是通过修改 CSS 属性来实现的。作为动画的一部分，你需要通过修改对象的 `left` 和 `top` CSS 属性来调整其大小或位置。该 jQuery 方法的使用签名非常简单。我们沿用上一节中的示例。同样，需要实现的目标是“让一个简单的方块沿直线方向从屏幕对角线移动到底部”。我们为此目的提出的代码如下：

```javascript
$('#to-move-block').animate({'left': 1000, 'top': 500});
```

虽然这段代码看起来很简单，但使用它时可以发现许多方面的问题。我们将列出所有我们能关注到的要点。我们鼓励你在掌握代码背后的思路后，自行发现更多此类线索，并记住它们以便快速参考。

## DOM 选择器

我们必须有一个 DOM 选择器才能调用 `animate()` 方法。在这里你可以指定一个类属性。所以，如果你的 HTML 代码采用如下形式：

```html
<div class='about-to-move'>This would be moving at some point in the future</div>
```

你可以这样调用 `animate()` 方法：

```javascript
$('.to-move-block').animate({'left': 1000, 'top': 500});
```

这段代码将产生与使用 `id` 选择器调用动画时相同的效果。选择器是我们在本书开头几章的许多示例中描述过的一种实体。

## CSS 属性参数

`animate()` 方法必须将 CSS 属性作为强制参数。jQuery 框架既允许将单个 CSS 属性作为强制参数，也允许将一组 CSS 属性作为强制参数。因为我们是从一组属性开始的，所以需要以 JSON 格式类似的键值对形式将这些属性列表传递给该方法。为了演示和说明，我们在示例中传递给 `animate()` 方法的值是：

- 给 CSS 的 `left` 属性赋值 1000 像素

- 给 CSS 的 `top` 属性赋值 500 像素

从演示和说明中可以明显看出，`animate()` 方法使用的默认单位是像素（PX）。

## 速度属性

还有一个速度属性，用于指定该方法完成动画过程所需的时间，单位是毫秒。你可能会问，我们示例中的速度属性在哪里？我们的答案是，`animate()` 方法默认将速度属性设为 400 毫秒。为了解释速度属性，假设方块的左侧需要从位置 `left = 400` 移动到 `left = 1000`。它在屏幕上需要移动的路径是 600 像素。你希望它完成这段路径的时间是 400 毫秒。由于速度 = 距离 / 时间，而时间是变化量，开发者社区便创造了“速度”这个术语来描述动画的快慢。值越小意味着速度越快，因为动画完成所需的时间更短；值越大意味着速度越慢，因为很自然地，该方法完成动画所需的时间会更长。

使用较大的值可以实现较慢的动画。因此，我们可以通过使用速度值 1000 来减缓上一段中所示例的动画速度。这可以通过以下用法演示：

```javascript
$('#to-move-block').animate({'left': 1000, 'top': 500}, 1000);
```

同样，如果你想让动画更快，就需要一个较小的值。沿用同样的示例，代码如下：

```javascript
$('#to-move-block').animate({'left': 1000, 'top': 500}, 100);
```

作为最后一个参数传递给 `animate()` 的数字代表相应的毫秒数。因此，更快的动画将在十分之一秒内完成，而较慢的动画将需要一秒钟来完成。jQuery 框架提供了一些常量来表示快动画和慢动画。因此，`fast` 代表 200 毫秒的值，`slow` 代表 600 毫秒。用法如下：

```javascript
$('#to-move-block').animate({'left': 1000, 'top': 500}, 'slow');
```

或

```javascript
$('#to-move-block').animate({'left': 1000, 'top': 500}, 'fast');
```

## 缓动（Easing）属性

动画象征着“活”的状态。jQuery 的 `animate()` 方法试图通过提供一个 `easing`（缓动）属性来“赋予生命”，你可以选择将它作为第三个参数传递。`easing` 属性可以使动画对象的运动外观更佳。有两种缓动模式可供选择：`linear`（线性）和 `swing`（摇摆）。

`linear` 缓动使动画遵循规则且线性的时间。动画将在其整个持续时间内以一致的速度运行。要使用此效果，你可以将 `linear` 作为第三个参数。用法如下：

```javascript
$('#to-move-block').animate({'left': 1000, 'top': 500}, 8000, 'linear');
```

同样，可以使动画对象缓慢启动，然后在动画中途加速到最大速度，从此时开始动画对象减速，持续减速直到动画结束时完全停止。这种动画效果是通过将 `swing` 作为第三个参数来实现的。用法与上一示例所示非常相似。

```javascript
$('#to-move-block').animate({'left': 1000, 'top': 500}, 8000, 'swing');
```

我们想强调几点。

- 如果你提供的持续时间（也就是速度）值很小，则两种缓动之间的差异将不可见。这就是为什么我们指定了一个较大的数值——动画完成耗时八秒。

- 如果你指定了 `swing` 缓动，算法会通过使用数学余弦函数进行一些计算来增减速度。如果你还记得数学课上学过的基础知识，看到这里应该会心一笑。对于其他人，图 7-2 展示了速度变化。

![A978-1-4842-0787-1_7_Fig2_HTML.gif](img/A978-1-4842-0787-1_7_Fig2_HTML.gif)

图 7-2. 展示 jQuery 中动画速度的增加与减少

## 回调函数

`animate()` 方法的另一个特性是提供了第四个参数。这个第四个参数的需求源于那些你希望在动画完成后执行某些操作的情况。按照回调函数的常规特性，你可以传递命名回调或匿名回调。因为你已经对回调方法及其在 jQuery 方法中的使用有了一定了解，我们将快速演示在当前上下文中如何使用回调。我们假设你需要显示使用 `animate()` 方法进行动画的方块的左侧和顶部坐标。

```javascript
$('#to-move-block').animate(
  {'left': 1000, 'top': 500},
  8000,
  'linear',
  function() {
    var top = $(this).css('top');
    var left = $(this).css('left');
    alert("方块现在位于: (" + top + ", " + left + ")");
  }
);
```

因此，回调操作非常容易理解。动画一完成，就获取了 `left` 和 `top` CSS 属性，并将其组合成一个字符串，然后在（浏览器）窗口中弹出显示。你也可以在回调中使用命名方法。用法如下：

```javascript
function getCurrentPosition() {
  var blockReference = $('#to-move-block');
  var top = blockReference.css('top');
  var left = blockReference.css('left');
  alert("方块现在位于: (" + top + ", " + left + ")");
}

$('#to-move-block').animate(
  {'left': 1000, 'top': 500},
  800,
  'linear',
  getCurrentPosition
);
```

这个例子相当简单。除了在一些微妙的细节上有所不同之外，其代码与上一个示例完全相同。这些差异始于函数的命名：`getCurrentPosition()`。它们一直延续到将命名方法作为第四个参数调用，这与传递整个函数的方式形成对比。此代码的工作效率与我们使用匿名函数时一样高。

**提示**

你可以将 `animate()` 方法的用法记忆为四个问题的顺序：(1) 动画化什么？(2) 动画持续多久？(3) 如何动画化？(4) 动画完成后做什么？

我们建议将此方法的用法记忆为：

`animate('目标', '时长', '方式', '完成后操作');`

# 在 jQuery 中实现淡入

在向您介绍了 `animate()` 方法之后，我们现在继续讨论动画的应用。正如我们之前所讨论的，动画是一个通用术语，应用于为某些对象添加一些运动或活动。就其本身而言，这有时会成为为 Web 前端编写代码的 Web 开发人员面临的编程挑战。但是，由于您已经掌握了一些使用 jQuery 进行动画的知识，我们可以将动画纳入我们日常 Web 开发活动中面临的常见挑战之中。

# jQuery动画效果：淡入与淡出

其中一个挑战是如何改变元素的透明度，从而改变其外观。我们接下来将讨论这一点。jQuery 框架提供了两种方法来管理此操作：`fadeOut()` 和 `fadeIn()`。这两个方法都是自解释的。`fadeOut()` 方法使元素看起来淡出，而 `fadeIn()` 方法则将淡出的元素恢复为正常状态。那么，我们从 `fadeOut()` 方法开始。

### 使用 `fadeOut()` 方法

为了清晰起见，我们将沿用相同的 HTML 示例，并让该方法在其上工作。回顾一下，HTML 代码包含一个位于浏览器屏幕左上角的 `div` 元素。为了使其在视觉上更吸引人，我们将为这个 `div` 添加一些样式。或者，等等！让我们提供一个全新的 HTML 代码。

```html
<html>
<head>
<style type="text/css">
#fading-block{
    position: absolute;
    top: 0px;
    left: 0px;
    height: 200px;
    width: 200px;
    background: powderblue;
    text-align: center;
}
</style>
<title>:: 动画与动画效果 ::</title>
</head>
<body>
<div id="fading-block">点击此块即可触发动画</div>
</body>
</html>
```

让我们快速浏览一下这段 HTML 代码。这段代码（像往常一样）非常简单。我们添加的额外 CSS 样式是给 `height` 和 `width` 属性赋予了 100px 的值。为了使淡出效果可见，我们添加了一个背景颜色属性。由于我们对浅蓝色调情有独钟，我们选择了 `powderblue` 这种色调。让我们继续看 jQuery 代码。我们尝试为 `id` 属性为 `fading-block` 的 `div` 添加一个事件处理程序，这样一旦在该 `div` 上触发 `click` 事件，它就会淡出并变得不可见。我们在此情况下提出的代码如下：

```javascript
$('#fading-block').on('click', function( ){
    $(this).fadeOut( );
});
```

再说一次，这段代码很简单（这是我们的标志性风格！）我们只是将 `click` 事件绑定到所讨论的 `div` 上，使得 `click` 事件会让元素淡出，直到它完全消失。我们已经迈出了一步来使用 `fadeOut()`，让我们再进一步。您可以自由选择 `fadeOut()` 方法的速度属性。重复我们在前面章节所说的，速度属性是完成 `fadeOut` 所需的时间（以毫秒为单位）。因此，此参数将是一个数值，表示动画完成所需的毫秒数。例如，您可以使用以下代码：

```javascript
$('#fading-block').on('click', function( ){
    $(this).fadeOut(1000);
});
```

这将在大约一秒钟内完成 `fadeOut`（或者一千毫秒，看您喜欢哪个）。图 7-3 以一系列帧的形式展示了这段代码的效果。

![A978-1-4842-0787-1_7_Fig3_HTML.jpg](img/A978-1-4842-0787-1_7_Fig3_HTML.jpg)

图 7-3. 展示 `fadeOut` 效果的帧序列

此外，还有一些预定义的常量值。使用这些常量，您不必每次都去猜测执行快速或慢速淡出效果所需的毫秒数。因此，通过将速度指定为 `slow`，可以实现慢速淡出效果。如下所示：

```javascript
$('#fading-block').on('click', function( ){
    $(this).fadeOut('slow');
});
```

回想一下，`slow` 速度指的是 600 毫秒的时间跨度，而 `fast` 速度指的是 200 毫秒的时间跨度。您可以通过以下方式实现快速淡出：

```javascript
$('#fading-block').on('click', function( ){
    $(this).fadeOut('fast');
});
```

**注意**

如前所述，`fadeOut()` 方法使用默认的速度值 400 毫秒，这意味着如果您不指定速度值，动画将需要 400 毫秒才能完成。

jQuery 的 `fadeOut()` 方法提供了一种机制，使您能够在淡出效果完成后执行某些操作。这就是我们在本书中一直提到的回调操作。您可以传递某个方法本身，甚至方法的名称，如果您认为业务逻辑可能会导致代码不够整洁的话。以下是一些示例：

```javascript
$(this).fadeOut('slow', function( ){
    var span = document.createElement('span');
    span.innerHTML = '这里曾经是一个包含一些文本的 div...';
    document.body.appendChild(span);
});
```

在上述代码中，代码创建了一个新的 `span` 元素，向其中添加了一些文本，并将这个节点（刚创建的 `span` 元素）追加到 `body` 元素。一旦 `slow` 淡出效果完成，网页的用户就可以看到所有这些。通过向 `fadeOut()` 方法传递一个命名函数也可以达到同样的效果，如下所示：

```javascript
function replaceBySpan( ){
    var span = document.createElement('span');
    span.innerHTML = '这里曾经是一个包含一些文本的 div...';
    document.body.appendChild(span);
}

$(this).fadeOut('slow', replaceBySpan);
```

除了有一个封装了业务逻辑的新方法以实现更简洁的代码之外，前面代码的解释保持不变。图 7-4 试图将动画解释为一系列帧。

![A978-1-4842-0787-1_7_Fig4_HTML.jpg](img/A978-1-4842-0787-1_7_Fig4_HTML.jpg)

图 7-4. 此帧序列展示了使用 `fadeIn` 方法的效果

**注意**

如果元素通过 CSS `display: none` 属性在视图中被隐藏，`fadeOut()` 方法会保持 DOM 元素不变，不做任何更改。`fadeOut()` 方法保持 DOM 元素不变的其他情况包括：存在隐藏类型的元素、高度和宽度设置为 0，或者该元素的某个祖先元素被隐藏时。

### 使用 `fadeIn()` 方法

jQuery 框架同样提供了一个与 `fadeOut()` 作用相反的方法。从方法名中即可看出：`fadeIn()`。`fadeIn()` 方法会改变元素的显示状态，直至元素完全可见。

> **注意**
> `fadeIn()` 方法要求目标元素的 CSS 属性被设置为 `display:none`。

技术讨论需要辅助示例。因此，我们提供了本次演示所需的 HTML 代码。

```html
<html>
<head>
    <style type="text/css">
        #fading-block{
            position: absolute;
            top: 0px;
            left: 0px;
            height: 200px;
            width: 200px;
            background: powderblue;
            text-align: center;
            display: none;
            z-index: -1;
        }
    </style>
    <title>:: 动画与动画效果 ::</title>
</head>
<body>
    <div id="fading-block"></div>
    <span id="to-display-div">点击此处揭示隐藏内容！</span>
</body>
</html>
```

这段 HTML 与我们在 `fadeOut()` 演示中使用的示例非常相似，但做了一些细微调整，比如为 HTML 中唯一的 `div` 样式添加了 `display: none`。此外，还增加了一个用作开关的 `span` 元素来触发效果。因此，计划如下：有一个 `span` 元素，当点击它时，`span` 本身消失，另一个元素出现并取而代之。提议的 jQuery 代码如下：

```javascript
var div = $('div#fading-block');
var span = $('span#to-display-div');
span.on('click', function( ){
    $(this).fadeOut( );
    div.fadeIn( );
});
```

图 7-5 演示了此动画效果。

![A978-1-4842-0787-1_7_Fig5_HTML.jpg](img/A978-1-4842-0787-1_7_Fig5_HTML.jpg)

**图 7-5.** 此帧序列展示了使用 `fadeIn` 方法的效果

这为我们带来了多种可能的用法，提供了许多可供选择的选项。我们可以选择动画的速度或持续时间，也可以选择淡入效果完成后要执行的操作。所有这些如下所示。您可以选择慢速 `fadeIn`，使动画持续 600 毫秒。

```javascript
span.on('click', function( ){
    $(this).fadeOut( );
    div.fadeIn('slow');
});
```

您可以创建一个仅持续 200 毫秒的快速动画，如下所示：

```javascript
span.on('click', function( ){
    $(this).fadeOut( );
    div.fadeIn('fast');
});
```

> **提示**
>
> 在一个动作中包含两种动画方法，可以让您在选择两种方法中的慢速和快速动画时，获得多种效果。我们鼓励您继续尝试这些组合。

您可以通过以下两个演示来选择淡入完成后要执行的操作。

**传递匿名函数**

```javascript
span.on('click', function( ){
    $(this).fadeOut( );
    div.fadeIn('slow', function( ){
        alert('揭示完成');
    });
});
```

**按名称传递函数**

```javascript
function doSomething( ){
    alert('揭示完成');
}

span.on('click', function( ){
    $(this).fadeOut( );
    div.fadeIn('slow', doSomething);
});
```

图 7-6 尝试通过执行任一选项时的帧序列来展示获得的淡入动画效果。

![A978-1-4842-0787-1_7_Fig6_HTML.jpg](img/A978-1-4842-0787-1_7_Fig6_HTML.jpg)

**图 7-6.** 此帧序列展示了使用回调方法的淡入动画效果

在某些元素上使用 `fadeIn()` 时，您可能会遇到一个问题，即目标元素的显示状态。因此，如果 CSS 的 `display` 属性已设置为 `block`，或任何其他使元素已经可见的值，`fadeIn()` 方法将无法工作。

## 使用 `fadeTo()` 方法

如果您希望将某个元素的透明度更改为 0（完全透明）或 1（完全不透明）以外的所需值，可以使用 `fadeTo()` 方法。在许多情况下，这可以创建良好的视觉效果，您需要通过淡出某些元素来为网页中的特定元素分配焦点（视觉焦点）。`fadeTo()` 方法接受两个参数：速度属性和元素要达到的不透明度百分比。保持 HTML 部分不变，我们提出以下 `fadeTo()` 用法：

```javascript
var div = $('div#fading-block');
var span = $('span#to-display-div');
span.on('click', function( ){
    div.fadeTo('slow', 0.5)
})
```

该代码将 CSS 透明度属性设置为 0.5，从而使 `div` 元素变为半透明。这里值得注意的是，`fadeTo()` 在两种情况下都有效。当指定了 `display` 属性时，`fadeTo()` 可以使目标元素透明度降低（类似于元素的 `fadeOut()`），如图 7-7 所示。当未指定 `display` 属性时，`fadeTo()` 可以使目标元素透明度增加（类似于元素的 `fadeIn()`）。

![A978-1-4842-0787-1_7_Fig7_HTML.jpg](img/A978-1-4842-0787-1_7_Fig7_HTML.jpg)

**图 7-7.** 此帧序列展示了透明度从 100% 到 50% 的变化

您可以通过向 `fadeTo()` 方法传递一个函数或函数名作为第三个参数，来指定在 `fadeTo` 执行完成后要执行的操作。一个示例将更好地说明这一点。

```javascript
var div = $('div#fading-block');
var span = $('span#to-display-div');
function doSomething( ){
    alert('揭示完成');
}

span.on('click', function( ){
    div.fadeTo('slow', 0.5, doSomething);
});
```

这与 `fadeIn()` 的用法类似。因此，用法的解释是隐含的。点击给定的 `span` 元素时，某个 `div` 元素将淡出至 50% 的透明度。仅此而已。查看图 7-8，通过观察显示的帧序列，尝试理解动画是如何发生的。

![A978-1-4842-0787-1_7_Fig8_HTML.jpg](img/A978-1-4842-0787-1_7_Fig8_HTML.jpg)

**图 7-8.** 此帧序列展示了使用回调方法的相同效果

## 使用 `fadeToggle()` 方法

我们还需要考虑动画制作中常遇到的一种场景。通常，我们需要实现平滑显示切换的效果。所谓平滑显示切换，是指动画以一种平稳过渡的方式让隐藏元素变为可见，或让可见元素变为隐藏。这种效果类似于调光器对灯泡的控制。在此类场景中，你会发现 jQuery 的 `fadeToggle()` 方法非常有用。该方法作用于一个选择器，并可接受三个参数——均为可选参数。我们首先通过不传递任何参数来演示。jQuery 代码如下：

```javascript
var div = $('div#fading-block');
var span = $('span#to-display-div');
span.on('click', function( ){
    div.fadeToggle( );
})
```

这是最简单的用法演示。接下来我们让事情稍微复杂一点，尝试一些速度值。与 `fadeIn()` 和 `fadeOut()` 类似，jQuery 为 `fadeTo()` 支持关键字 `slow` 和 `fast`。因此，以下代码可以正常工作：

```javascript
var div = $('div#fading-block');
var span = $('span#to-display-div');
span.on('click', function( ){
    div.fadeToggle('fast');
});
```

以下代码也可以正常工作，但会以较慢的淡入淡出效果执行：

```javascript
var div = $('div#fading-block');
var span = $('span#to-display-div');
span.on('click', function( ){
    div.fadeToggle(1000);
});
```

你可以像为 `animate()` 指定缓动效果一样，为它指定一个缓动效果。你可能会问，既然我们没有指定缓动属性，该方法为何仍然具有某种类似缓动的效果？我们可以通过提供一个代码示例来回答。

请注意，要达到与前面示例完全相同效果的 jQuery 代码如下：

```javascript
var div = $('div#fading-block');
var span = $('span#to-display-div');
span.on('click', function( ){
    div.fadeToggle(1000, 'swing');
});
```

这是因为 `fadeToggle()` 方法的默认缓动值是 `swing`。另一个可用于 `fadeToggle()` 的缓动值是 `linear`。你还有另一个选项：一旦淡入淡出效果完成，你可以执行一个动作——即回调动作。同样，这可以通过两种方式传递给 `fadeToggle()` 方法：要么作为函数的命名引用，要么作为匿名函数本身。你需要将此作为第三个参数传递给 `fadeToggle()` 方法。我们将继续进行演示，沿用之前用于展示淡入淡出效果的同一个用例。我们提出的 jQuery 代码如下：

```
var div = $('div#fading-block');
var span = $('span#to-display-div');
function fadingCallbackAction( ){
    if( div.css('display') == 'none' ){
        alert('Div element hidden');
    } else {
        alert('Div element shown');
    }
}
span.on('click', function( ){
div.fadeToggle('slow', 'linear', fadingCallbackAction);
});
```

这个例子解释了 `fadeToggle()` 的另一个方面，我们曾在本节开头尝试说明过——即 `fadeToggle()` 会在目标元素的显示状态之间切换，从显示到隐藏，再从隐藏到显示。简单来说，`fadeToggle()` 切换的是 CSS 的 `display` 属性。因此，如果你持续点击文本，当 `div` 被隐藏和显示时，会交替显示两条消息：“Div element hidden”和“Div element shown”。

## jQuery 中的滑动效果

Web 开发人员经常被分配的另一个非常常见的动画任务是，在某个目标元素上创建滑动效果。在当前上下文中，滑动可以理解为修改 CSS 的 `height` 属性以实现以下两种效果之一：

- 增加目标元素的高度，使其完全可见

- 减少目标元素的高度，使其完全隐藏

如果我们在动画的语境中讨论滑动，那么上述效果必须以无缝的方式实现，使得动画看起来是连续的。

jQuery 框架提供了三种方法帮助我们实现这一功能：`slideDown()`、`slideUp()` 和 `slideToggle()`。让我们首先探讨 `slideUp` 方法。

### 使用 `slideUp()` 方法

`slideUp()` 方法作用于一个选择器，并可接受两个可选参数。让我们从无参数开始，考察所有可能的组合。在演示这些滑动动画时，我们将使用以下 HTML 代码：

```html
<html>
<head>
    <style type="text/css">
        #fading-block{
            position: absolute;
            top: 0px;
            left: 0px;
            height: 200px;
            width: 200px;
            background: powderblue;
            text-align: center;
            z-index: -1;
        }
    </style>
    <title>:: Animations and animations ::</title>
</head>
<body>
    <div id="fading-block">This block would do something on clicking</div>
</body>
<script src="jquery-1.10.2.js"></script>
<script type="text/javascript">
    var div = $('div#fading-block');
    div.on('click', function( ){
       $(this).slideUp( );
    });
</script>
</html>
```

我们提出的用于在点击同一元素时将其向上滑动的 jQuery 代码如下：

```javascript
var div = $('div#fading-block');
div.on('click', function( ){
    $(this).slideUp( );
});
```

你可以通过查看图 7-9 来观察动画效果。

![A978-1-4842-0787-1_7_Fig9_HTML.jpg](img/A978-1-4842-0787-1_7_Fig9_HTML.jpg)

图 7-9。该图展示了默认的向上滑动动画，以一系列帧表示

你可以指定一个速度属性，例如通常的 `slow` 或 `fast`，或者一些毫秒数，来自定义动画。我们选择将 `slow` 作为速度属性传递。如下所示：

```javascript
var div = $('div#fading-block');
div.on('click', function( ){
    $(this).slideUp('slow');
});
```

`slideUp()` 方法可以传递一个缓动属性，可以是 `linear` 或 `swing`。`swing` 是 `slideUp()` 方法默认处理的缓动效果。因此，通过传递 `linear` 缓动效果，我们可以提出 `slideUp()` 方法的用法如下：

```javascript
var div = $('div#fading-block');
div.on('click', function( ){
    $(this).slideUp('slow', 'linear');
});
```

这个动画可以视为图 7-10 中的一系列帧。

![A978-1-4842-0787-1_7_Fig10_HTML.jpg](img/A978-1-4842-0787-1_7_Fig10_HTML.jpg)

图 7-10。该图展示了线性向上滑动动画，以一系列帧表示

你可以在动画完成后传递一个回调动作。我们建议在滑动动画完成后，在浏览器上显示一条警告消息。该方法的使用方式可以是：

```javascript
var div = $('div#fading-block');
div.on('click', function( ){
    $(this).slideUp('fast', 'linear', function( ){
        alert('Object slid up completely');
    });
});
```

你可以通过查看图 7-11 来了解实现此动画所发生的变化。

![A978-1-4842-0787-1_7_Fig11_HTML.jpg](img/A978-1-4842-0787-1_7_Fig11_HTML.jpg)

图 7-11。该图展示了快速且线性的向上滑动动画，以一系列帧表示

### 使用 `slideDown()` 方法

`slideDown()` 方法则与 `slideUp()` 方法作用正好相反。它作用于一个选择器，通过将目标元素的高度从 0（零）增加到元素的实际高度，从而使元素可见。与 `slideUp()` 类似，`slideDown()` 方法同样作用于一个选择器，并接受三个可选参数：持续时间、缓动效果和回调操作。其用法也与 `slideUp()` 方法非常相似。我们将依次演示所提到的三种用法，首先从不传递任何参数开始。我们提议的用法如下：

```html
<html>
<head>
    <style type="text/css">
        #fading-block{
            position: absolute;
            top: 0px;
            left: 0px;
            height: 200px;
            width: 200px;
            background: powderblue;
            text-align: center;
            display: none;
            z-index: -1;
        }
    </style>
    <title>:: 动画与动画 ::</title>
</head>
<body>
    <span id="fading-initiator">点击拉下帷幕！</span>
    <div id="fading-block"></div>
</body>
<script src="//code.jquery.com/jquery-1.10.2.js"></script>
<script type="text/javascript">
    var div = $('div#fading-block');
    var span = $('span#fading-initiator');
    span.on('click', function( ){
        div.slideDown( );
    })
</script>
</html>
```

图 7-12 让你能够直观地看到这个动画。

![A978-1-4842-0787-1_7_Fig12_HTML.jpg](img/A978-1-4842-0787-1_7_Fig12_HTML.jpg)

图 7-12. 这一系列帧展示了所提到的向下滑动动画是如何发生的

接下来介绍另一种用法，你可以向 `slideUp` 方法传递一个速度属性，既可以是一个预定义的常量（`slow` 或 `fast`），也可以是某段以毫秒为单位的持续时间（例如，600 或 200，分别代表慢速和快速持续时间，或者其他特定的持续时间）。我们选择一个 `fast` 动画，并提议以下用法：

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
    div.slideDown('fast');
});
```

为了能够指定缓动效果，你需要将缓动值作为第二个参数传入。你可以通过编写如下的 jQuery 代码，为 `div` 添加一个匀速且快速的滑动动画：

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
    div.slideDown('fast', 'linear');
});
```

请参考图 7-13，以便更好地理解这个动画。

![A978-1-4842-0787-1_7_Fig13_HTML.jpg](img/A978-1-4842-0787-1_7_Fig13_HTML.jpg)

图 7-13. 此图以一系列帧的形式展示了快速且线性的动画

同样也提供了回调操作的功能。你需要向 `slideDown()` 方法传递一个函数名或函数本身（作为匿名函数），这与我们在 `slideUp()` 方法中所做的非常类似。我们提议以下用法：

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
    div.slideDown('fast', 'linear', function( ){
        alert('对象已完全滑下');
    });
});
```

如果你想看看动画的实际效果，见图 7-14。

![A978-1-4842-0787-1_7_Fig14_HTML.jpg](img/A978-1-4842-0787-1_7_Fig14_HTML.jpg)

图 7-14. 这一系列帧展示了带有回调方法的快速线性向下滑动动画是如何进行的

**注意**：`slideDown()` 方法要求 CSS 的 `display` 属性设置为 `none`；否则，`slideDown()` 函数将无法正常工作。

### 使用 `slideToggle()` 方法

`slideUp()` 和 `slideDown()` 方法在很大程度上是单向的。如果某个元素被动画化（滑上/滑下）后，需要将该对象恢复到原始状态（动画之前的状态），则需要额外的逻辑。这时，你可以考虑使用 jQuery 框架提供的一个名为 `slideToggle()` 的方法。`slideToggle()` 方法的工作方式与 `fadeToggle()` 方法非常相似，它通过同样的方法使可见元素滑上——减小高度使其完全不可见，然后将 `display` 设置为 `none`。它也能使隐藏元素可见，方法是在将 `display` 设置为 `block` 后，将高度增加到元素的原始高度。

以下是 `slideToggle()` 方法的演示：

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
    div.slideToggle( );
});
```

这将会使已经隐藏的 `div` 元素滑下，并使可见的 `div` 元素滑上。你可以在图 7-15 中看到这个动画。

![A978-1-4842-0787-1_7_Fig15_HTML.jpg](img/A978-1-4842-0787-1_7_Fig15_HTML.jpg)

图 7-15. 使用一系列帧展示的滑动动画

你可以通过向 `slideToggle()` 方法传递一个速度值作为第一个参数来控制切换动作。速度值可以是 `slow` 或 `fast`，或者一个指定毫秒数的正数。默认情况下，`slideToggle()` 假定为 `slow`。这种情况下的用法是：

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
    div.slideToggle('fast');
});
```

通过向 `slideToggle()` 方法传递回调操作，可以利用该方法的全部功能。让我们为监听 `click` 事件的链接添加一些交互，从而创造更好的用户体验。我们提议以下用法：

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
    div.slideToggle('fast', function( ){
        alert('对象已完全滑上');
        if(span.html( ) == '点击拉下帷幕！'){
            span.html('点击拉起帷幕！');
        } else {
            span.html('点击拉下帷幕！');
        }
    });
});
```

此处，一旦 `click` 事件发生，`span` 节点中的文本会更改，以使即将发生的操作看起来更相关。

到目前为止，你会注意到我们提到的所有方法都有一些共同点。但凡需要指定速度属性，它要么是 `slow` 或 `fast`，要么是某个毫秒数。但凡需要应用某种缓动效果，你传递给方法的参数要么是 `linear`，要么是 `swing`。我们要求你回想一下 `animate()` 方法，这些参数最初就是在该方法中被描述为可以传递的。所有这些方法在底层都使用了 `animate()` 方法。为了强调这一点，让我们看一下 jQuery 框架对这些方法的实现。

*   `fadeTo()` 方法直接调用 `animate()` 方法，传入速度、要达到的目标不透明度、要遵循的缓动效果以及在动画结束时需要执行的回调操作。

*   `slideDown()`、`slideUp()` 和 `slideToggle()` 方法根据各自的算法设置高度以及上下内边距，然后传递给 `animate()` 方法。

*   `fadeIn()`、`fadeOut()` 和 `fadeToggle()` 方法根据各自的算法修改不透明度属性，然后传递给 `animate()` 方法。

在这里，一旦你了解了底层原理，可能会非常容易倾向于避免使用 jQuery 提供的方法。对此，我们想提醒你注意软件工程中的 DRY 原则。当你已经引入了框架本身时，再添加额外的代码行去实现已经实现的功能，并非明智的工程决策。然而，如果你认为某些功能的实现方式可以比框架本身更好，我们鼓励你联系 jQuery 开发者社区。这是一个开源软件的时代，为什么不向社区伸出援手呢！

## jQuery 中的 `Toggle()`

`toggle()` 方法是 jQuery 用于处理元素两种基本可见性状态——可见与隐藏——的过程。然而，在讨论 `toggle()` 方法之前，我们想就 jQuery 中处理可见性状态的另一种方法提出几点看法。jQuery 框架提供了诸如 `show()` 和 `hide()` 这样的方法，它们独立使用时能达到目的。`show()` 和 `hide()` 方法与前面章节描述的其他方法非常相似。`show()` 方法会设置高度、所有外边距和内边距以显示元素，从而调用 `animate()` 方法。`hide()` 方法则恰好相反，它会设置高度、所有外边距和内边距以隐藏元素，从而调用 `animate()` 方法。

如前所述，`toggle()` 方法是 jQuery 试图为所有那些需要为元素选择两种可见性状态——可见或隐藏——的场景提供帮助。让我们从一个演示开始。我们提供以下 HTML 代码，它将用于支持该演示：

# jQuery `toggle()` 方法详解

主要任务由对 jQuery `toggle()` 方法的调用完成，如下所示。代码的目的非常简单。点击 `span` 元素会根据 `div` 元素当前的显示状态，将其显示从开切换到关，或从关切换到开。

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
div.toggle( );
});
```

## 控制动画速度

你可以向 `toggle()` 方法传递众所周知的 `speed` 参数，以控制方法完成所需的时间。`speed` 参数可以是 `slow`、`fast`，或者毫秒数——默认值为 400 毫秒。将 `speed` 参数设置为 `slow` 的用法如下所示：

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
div.toggle('slow');
});
```

## 控制缓动行为

你可以像控制滑动和淡入淡出动画那样控制动画的缓动行为。该方法中控制缓动的值可以是 `swing` 或 `linear`，默认值为 `swing`。我们建议的用法是：

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
div.toggle('slow', 'linear');
});
```

## 回调函数

如果你愿意，可以在 `toggle` 完成后指定一些回调操作，采用通常的方法——传递一个已定义方法的命名引用，或者传递某个匿名方法本身。我们在以下代码片段中演示了这一点：

```javascript
var div = $('div#fading-block');
var span = $('span#fading-initiator');
span.on('click', function( ){
div.toggle('slow', 'linear', function( ){
alert('再次点击 span 以继续播放')
});
});
```

## 工作原理

`toggle()` 方法的实现与我们前面讨论和演示的其他动画方法类似。不过，为了清晰起见，`toggle()` 方法在接收 `speed`、`easing` 和回调操作（均为 `toggle()` 方法的可选参数）后，会调用 `animate()` 方法。因此，当你调用 `toggle()` 方法时，在幕后，所有四个外边距、所有四个内边距、高度以及不透明度属性的值会发生变化以进行切换，从而使 `animate()` 方法对结果对象进行操作。

**注意**

jQuery 中还有另一个 `toggle` 方法，它与我们在此描述的 `toggle()` 方法功能完全不同。另一个 `toggle` 方法现已弃用（从版本 1.8 开始）。仅供参考，已弃用的 `toggle` 方法用于为选择器匹配的元素上的 `click` 事件绑定两个或多个处理程序。这些事件处理程序会以循环方式触发。如果有三个处理程序，执行顺序将是 1-2-3-1，依此类推。