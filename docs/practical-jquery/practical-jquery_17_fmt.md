# 没有 jQuery 的生活

让我们以一个简短且虚构的场景开启这全新的一章。

想象一个平行宇宙，其中 JavaScript 技术已经在网页开发领域找到了自己的位置。由于人们在 JavaScript 上投入了大量时间，他们对该编程语言已有相当程度的实用知识。有位开发者 A 被分配了一项任务，需要为网站添加一些移动的物体。由于他经验丰富，他将使用 JavaScript 来执行这项任务。

于是，A 将着手创建一个动画程序，用于操控 CSS 为 DOM 元素提供的 `left` 和 `top` 属性。由于动画过程需要移动（重新定位）目标 DOM 元素，开发者将使用诸如 `setTimeout` 和 `setInterval` 之类的方法来重复调用该动画程序。假设任务是让某个 `div` 元素沿着屏幕上的某个方向开始移动，A 可能会编写如下代码：

```html
<!DOCTYPE html>
<html>
<head>
<style type="text/css">
#to-move-block{
    position: absolute;
    top: 0px;
    left: 0px;
}
</style>
<title>:: 动画与动效 ::</title>
</head>
<body>
<div id="to-move-block">这是一个移动的块</div>
</body>
<script type="text/javascript">
var i = 0;
var blockToMove = document.getElementById('to-move-block');
setInterval(function( ){
    i ++;
    var pixelUnit = i+'px';
    blockToMove.style.left = pixelUnit;
    blockToMove.style.top = pixelUnit;
}, 5000);
</script>
</html>
```

让我们回到我们的现实世界，并尝试解释这段 JavaScript 代码的意图。不过，我们首先从 HTML 部分开始，以便你对 HTML 代码有所了解。HTML 代码只包含一个需要被动画化的 DOM 元素——即带有 `id` 属性 `to-move-block` 的 `div` 元素。CSS 代码相当简单易懂。我们将解释样式仅应用于这个 `div` 元素，并且这些样式将其牢固地定位在屏幕的最左上角。

接下来是动画引擎——JavaScript 代码部分。JavaScript 库提供了一个名为 `setInterval` 的方法。该方法的作用是，按照第二个参数指定的毫秒数间隔，重复调用第一个参数中指定的方法。在这里，`setInterval` 方法调用了一个匿名函数，将像素计数增加 1，并将其设为这个唯一 `div` 的新 `left` 和 `top` 位置，并且它以半秒为间隔调用此方法。你自然会问，是否可以使用像 JavaScript 这样成熟语言中已有的 `for`、`while` 或 `do-while` 结构来完成同样的任务。对此，我们的回答是：`for`、`while` 和 `do-while` 会使 CPU 持续处于繁忙状态，这可能导致渲染你创建的网页的浏览器卡死，从而影响用户体验。

因此，当页面被渲染时，动画便开始进行，开发者 A 也忠实地完成了分配的任务。在图 7-1 中，你可以看到动画是如何通过 JavaScript 代码进行的。

![A978-1-4842-0787-1_7_Fig1_HTML.jpg](img/A978-1-4842-0787-1_7_Fig1_HTML.jpg)

**图 7-1.** 这一帧序列展示了由 JavaScript 代码产生的动画效果

这个故事是虚构的，但它试图传达一些原因。它促使我们思考我们所处的时代。全球范围内有许多 JavaScript 专家，他们有能力使用 JavaScript 编写任何功能。到目前为止，一切顺利。但请考虑一个事实：每当开发者被要求创建某个功能，并且他们都按自己的方式去做时，他们不就是在重复造轮子吗？因此，如果有两位开发者——A 和 B——都在从事网页开发项目，并且他们都按照自己的方式编写所需功能的程序，他们确实满足了公司的需求，但这样做却违反了一条基本的软件工程原则。

软件工程原则总是强调不重复劳动。这被称为 DRY（不要重复自己）。在当前语境下，我们有充分的理由支持这个观点。这里，我们想强调的一个重要方面是：需求驱动技术的使用。因此，即使我们试图演示 jQuery 的用法，这种用法也可能不适用于某些特定的业务需求。可能有一些坚信 JavaScript 强大能力的人会反对使用 jQuery 来做动画，但对我们来说，在这两者之间做出选择，决定权在你——开发者手中。

**注意：** 如果你有机会一窥 jQuery 框架的源代码，你会发现即使 jQuery 也使用了 JavaScript 提供的方法。这很自然，因为说到底，jQuery 不过是用 JavaScript 编写的一个框架！

我们想强调的一点是：你在 jQuery 中能做到的事，在 JavaScript 中同样能做到，但我们关注的是工程学中的以下两个方面：

- 全球各地的开发者一遍又一遍地编写相同的代码，这对整个开发者社区毫无帮助。每个人都会被卡在编写 jQuery 默认提供的基础功能上。

- JavaScript 需要专业知识，而 jQuery 则不需要。因此，如果开发者用 JavaScript 编写代码而不使用 jQuery，那么从道义上讲，开发者有责任添加适当的文档，因为用 JavaScript 实现的算法可能难以被同一公司中下一个接手同一项目的人理解。这是代码可维护性的一个方面。由于 jQuery（或任何其他框架）都有标准的文档可用，你至少可以对你团队中新成员需要付出的工作量感到安心。