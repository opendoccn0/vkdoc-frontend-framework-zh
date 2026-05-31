# 缓存选择器与方法链

每当通过某个方法调用查询 DOM 树时，无论是 jQuery 方法还是其他 JavaScript 实现，都会消耗时间。这里消耗的时间是遍历整个 DOM 树所需的时间。尽管在实现时（无论是在浏览器层面还是编程层面）对树遍历进行了速度优化，但仍会耗费一定的时间。因此，如何合理使用选择器方法是一个值得注意的问题，需要一定的理解才能有效使用选择器。

实际上有两种值得注意的方法：选择器缓存和方法链。我们曾在第 2 章中提及这两者。接续之前的内容，我们将解释并演示为何要谨慎处理这些选择器。同时，我们也会指导你应采取何种策略来消除重复使用选择器带来的问题。由于优化现有功能是通用原则，我们建议你在继续学习前掌握选择器的使用，并采用优化策略。

### 选择器缓存

我们先从选择器缓存说起。简单来说，缓存意味着将某物隐藏或存储在某个地方。延伸这一概念，计算机科学赋予了它“为快速访问而存储”的含义。因此，当我们谈论 jQuery 中的缓存选择器时，意味着我们存储选择器返回的某个 jQuery 对象，并用它来引用选中的 DOM 节点，而不是反复查询 DOM。让我们少说多做。

我们从一个小案例开始讨论。沿用先前解释 jQuery DOM 遍历方法时的同一个 HTML 场景，我们来添加一些复杂的 CSS 样式以美化 HTML，并通过 jQuery 实现更多功能。尝试将`段落`元素内的`span`元素的字体颜色改为颜色代码`#999`（一种灰色阴影），并将字体系列设置为无衬线字体。最可能的 jQuery 代码写法如下：

```
var spanInParagraph = $('p').find('span');
spanInParagraph.css({'font-family': 'sans-serif', 'color':'#999'});

var form = $('p').siblings('form');
var input = form.find('input');
input.css({'display': 'block', 'border':'1px solid #aaa'});
```

这样写虽然能实现功能，但就像你仔细检查一件便宜买来的商品时，可能会发现划痕、瑕疵等。类似地，这段代码也存在效率低下的问题。我们来找出问题所在。jQuery 选择器对元素`p`出现了多次。这显然意味着，尽管我们希望引用同一个`p`元素实例，却要求 jQuery 多次搜索同一个元素。在当前这个非常小的示例中，这种影响可能不大（这只是一个演示），但在实际场景中，这样的代码会导致浏览器过载，从而降低执行速度。有问题就一定有解决方案。因此，我们的解决方案是：必须缓存选择器。演示如下：

```
var p = $('p');

var spanInParagraph = p.find('span');
spanInParagraph.css({'font-family': 'sans-serif', 'color':'#999'});

var form = p.siblings('form');
var input = form.find('input');
input.css({'display': 'block', 'border':'1px solid #aaa'});
```

这里值得观察的是，代码仍然按预期工作。只是变量做了小小的调整，但这个调整意义重大。因为处理的是同一个`p`，我们将其引用保存在变量`p`中。由于`p`元素永远不会改变，这些引用也不会改变。这个引用将用于以更快的速度执行操作。这是选择器缓存的一种方法。

让我们考虑一个更复杂的例子。HTML 代码如下：

```
<!DOCTYPE html>
<html>
<head>
<title></title>
</head>
<body>
<div class="apress">
<p>
<span>A new reader waits to learn jQuery.</span>
<ul>
<li>Have you done your homework?</li>
<li>Is it that you are having leisure time?</li>
<li>Would you like to have challenges in life?</li>
<li>Click here to know the solution.</li>
</ul>
</p>
<p>If you liked this example, tell others. If not, tell us!</p>
</div>
</body>
<script src="//code.jquery.com/jquery-1.10.2.js"></script>
</html>
```

现在是用 jQuery 为这段 HTML 添加功能的环节。我们计划在网页和你（最终用户）之间建立一些交互。例如，在某些交互后更改最后一个`li`元素的文本。在此示例中，jQuery 代码将在某个 HTML 元素上发生点击事件后实现文本更改，如下所示：

```
$('div.apress').find('ul').children('li').css({'color':'#dedede', 'font-family': 'tahoma, sans-serif'});

$('div.apress').find('ul').on('click', function(){
    $('div.apress').find('ul').children('li').last().html('All we need is an attentive reader!');
    $('ul').children('li').last().css({'color':'seagreen'});
});
```

图 3-12 显示了交互前的页面，图 3-13 显示了点击事件后的页面。

![A978-1-4842-0787-1_3_Fig13_HTML.jpg](img/A978-1-4842-0787-1_3_Fig13_HTML.jpg)

**图 3-13.** 点击后代码的输出

![A978-1-4842-0787-1_3_Fig12_HTML.jpg](img/A978-1-4842-0787-1_3_Fig12_HTML.jpg)

**图 3-12.** 点击前代码的输出

现在来看缓存部分。你可以从示例中发现选择器出现了多次。因此，当你尝试缓存重复的选择器时，代码将变为：

```
var divApress = $('div.apress');
var ulsInsideApress = $('div.apress').find('ul');
var lisInsideUl = $('div.apress').find('ul').children('li');

lisInsideUl.css({'color':'#dedede', 'font-family': 'tahoma, sans-serif'});

ulsInsideApress.on('click', function(){
    var lastLi = lisInsideUl.last();
    lastLi.html('All we need is an attentive reader!');
    lastLi.css({'color': 'seagreen'});
});
```

我们称此为代码净化。jQuery 社区则称之为选择器缓存。我们之所以用“净化”这个词，是因为通过这种操作，代码变得更易读、更整洁。我们有意使用“净化”一词，是因为此操作并不一定能带来代码性能的最佳化。虽然它确实使用了缓存选择器，但代码的性能和整洁度还有更大的提升空间。更干净的代码版本如下：

```
var divApress = $('div.apress');
var ulsInsideApress = divApress.find('ul');
var lisInsideUl = ulsInsideApress.children('li');

lisInsideUl.css({'color':'#dedede', 'font-family': 'tahoma, sans-serif'});

ulsInsideApress.on('click', function(){
    var lastLi = lisInsideUl.last();
    lastLi.html('All we need is an attentive reader!').css({'color': 'seagreen'});
});
```

输出保持不变。代码中被清理的方面如下：

- 重复出现的选择器已被相应的变量替换。
- 为了对同一元素执行多个操作，这些操作已被链式组合在一起。

这引出了我们的下一个主题：方法链。


好的，作为高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


### 链式调用

我们在第 2 章中提到了“链式调用”这个词。这是代码清理过程中的另一个方面。如果你还记得前一章读到的内容，你就会明白链式调用是一个简单的过程，其目的是减少某些代码块重复的次数。让我们以前面刚刚讨论过的例子来说明，其中列表项中的一些文本被替换并赋予了文本颜色。jQuery 代码如下：

`lastLi.html('All we need is an attentive reader!').css({'color': 'seagreen'});`

到目前为止，在本书中，你已经多次遇到方法链式调用。让我们通过引用代码片段并解释在没有链式调用的情况下场景会是什么样子，来帮你回忆一下。下面，我们列出了前面使用过的一些方法链式调用的例子，以及实现相同目标的可替代的“非链式”方法。

**链式调用：**
```
$('ul').siblings('p').css('border', '1px solid red');
```

**非链式调用：**
```
var ul = $('ul');
var siblings = ul.siblings('p');
siblings.css('border', '1px solid red');
```

**链式调用：**
```
$('body').find($('p')).css('border', '1px solid red');
```

**非链式调用：**
```
var body = $('body');
var p = $('p');
var pInBody = body.find(p);
pInBody.css('border', '1px solid red');
```

**链式调用：**
```
$('input').parents("form").css('border', '1px solid red');
```

**非链式调用：**
```
var input = $('input');
var form = input.parents('form');
form.css('border', '1px solid red');
```

你可以很容易地看到，链式调用这一现象减少了代码中使用的变量数量。沿着我们介绍当前讨论主题时的思路继续，你很自然地会问这样一个问题：是否有必要进行链式调用？要回答这个问题可能很费时间，但为了尽可能简洁，我们只能简单地说，优化某些机制、算法或功能是需要付出努力的。对于组织来说，时间就是金钱。因此，如果你要着手优化某些代码，你应该事先考虑时间成本的关系，否则，你很容易成为组织的开支来源。

### jQuery 过滤

每当我们讨论 DOM 树遍历时，讨论内容必须包括另一个现象：结果过滤。因为在现实场景中，渲染到 Web 浏览器上的 HTML 是由一个复杂且通常庞大的 DOM 树组成的，从搜索结果中过滤掉不需要的元素为你作为 Web 开发者提供了极大的便利。因此，在当前的讨论中，我们将介绍 jQuery 框架提供的过滤功能，并且，正如我们一直做的那样，我们会在需要时提供相关的演示。

jQuery 库提供了许多实现过滤的方法。我们将列出一些最常用和必需的方法，并附上一些解释和示例。我们按照方法名的字母升序排列。由于我们现在有了两个示例 DOM，我们将本章开头提到的那个称为“jquery-simple”，将较新的那个称为“jquery-complex”。我们将在本节中讨论的方法包括：

*   `.eq()`
*   `.filter()`
*   `.first()`
*   `.last()`
*   `.has()`
*   `.is()`
*   `.not()`

### `.eq()` 方法

`.eq()` 方法允许你匹配并筛选出 jQuery 对象中指定索引处的元素。索引从 0 开始，这意味着第一个元素的索引为 0。我们来考虑一个例子。为了清晰起见，我们将采用在解释树遍历时用到的两个示例。

对于 jquery-simple DOM，实现过滤的 jQuery 代码如下：

```
$('div').eq(0).css('background', '#efefef');
```

这段代码过滤掉所有索引为 0 的 `div` 元素，这些元素位于表示 `div` 的 jQuery 对象中。由于 `div` 本身就在索引 0 处，样式被应用到了其自身。输出如图 3-14 所示。

![A978-1-4842-0787-1_3_Fig14_HTML.jpg](img/A978-1-4842-0787-1_3_Fig14_HTML.jpg)  
**图 3-14.** `.eq()` 方法的输出

现在，考虑 jquery-complex DOM 示例，让我们尝试先过滤出某个列表元素，然后对其应用一些样式。实现此功能的 jQuery 代码如下：

```
$('li').eq(2).css('color', 'seagreen');
```

图 3-15 显示了输出结果。

![A978-1-4842-0787-1_3_Fig15_HTML.jpg](img/A978-1-4842-0787-1_3_Fig15_HTML.jpg)  
**图 3-15.** 过滤后的结果

你自然会问，如果向此方法传递负数会发生什么。当传递负数时，搜索会反转遍历的顺序，并从末尾开始。因此，如果你编写：

```
$('li').eq(-2).css('color', 'seagreen');
```

将选择从最后一个元素算起索引为 2 的元素（即倒数第二个元素）。如果你问为什么不是倒数第三个元素，答案与负数有关。第一个小于 0 的负数是 -1。因此，此方法将反向索引视为从 1 开始。

### `.filter()` 方法

这个方法不需要太多解释，因为它的名字已经很好地表明了其功能。使用此方法，你可以轻松地从搜索条件中过滤出所需的元素，从而获得期望的结果。通过演示可以更好地解释 `.filter()` 方法的使用。让我们从一个 jquery-simple 示例开始。

要为带有类属性 `apress` 的 `div` 添加一些样式，可以使用如下代码中的过滤器：

```
$('div').filter('.apress').css({'display': 'block', 'border':'1px solid #aaa'});
```

输出将类似于图 3-16。

![A978-1-4842-0787-1_3_Fig16_HTML.jpg](img/A978-1-4842-0787-1_3_Fig16_HTML.jpg)  
**图 3-16.** `.filter()` 的输出结果

考虑在 jquery-simple 示例中更复杂地使用 `.filter()`，jQuery 代码如下：

```
$('body').find('form').children().filter($('input[type=text]')).css({'display': 'block', 'border': '1px solid powderblue'});
```

这段代码：

*   从 `body` 元素开始
*   在 `body` 元素内查找 `form` 元素
*   查找 `form` 元素的子元素
*   过滤出所有 `type` 属性为 `text` 的子元素
*   对过滤出的元素应用 CSS 样式

生成的输出如图 3-17 所示。

![A978-1-4842-0787-1_3_Fig17_HTML.jpg](img/A978-1-4842-0787-1_3_Fig17_HTML.jpg)  
**图 3-17.** 过滤结果

为了说明 `.filter()` 方法的另一种用途，我们举一个 jquery-complex 的例子。演示此用法的 jQuery 代码如下：

```
$('div').find('li').filter(function(index){
    return index == 1;
}).css({'font-family': 'serif', 'color': 'powderblue'});
```

上述代码执行了以下操作：

*   从 `div` 元素开始
*   在 `div` 内查找 `li` 元素
*   过滤所有找到的索引为 1 的 `li` 元素
*   对过滤出的元素应用 CSS 样式

这段代码将产生如图 3-18 所示的输出。

![A978-1-4842-0787-1_3_Fig18_HTML.jpg](img/A978-1-4842-0787-1_3_Fig18_HTML.jpg)  
**图 3-18.** 过滤器的输出



### `.first()` 方法

如果你熟悉包装函数，这个方法就是体现相同概念的绝佳示例。该方法包装的是 `.eq()` 函数，将索引作为参数，并将传入值设为 0。

以 jquery-simple 为例，演示 `.first()` 方法的 jQuery 代码如下：

```jquery
$('div').first().css('background', '#efefef');
```

产生的输出如图 3-19 所示。

![A978-1-4842-0787-1_3_Fig19_HTML.jpg](img/A978-1-4842-0787-1_3_Fig19_HTML.jpg)

**图 3-19.** `.first()` 方法的输出

你可以将其与演示 `.eq()` 时提供的代码示例进行比较。你会发现，如果使用如下代码，结果是相同的：

```jquery
$('div').eq(0).css('background', '#efefef');
```

### `.last()` 方法

`.last()` 方法同样会调用 `.eq()` 方法，但传入的值为 -1。如前所述，0 之前的数字是 -1，因此该方法会在所表示的 jQuery 对象中选择最后一个索引处的元素。以 jquery-complex 示例为例，其 jQuery 代码如下：

```jquery
$('li').last().css('color', 'seagreen');
```

这将产生如图 3-20 所示的输出。

![A978-1-4842-0787-1_3_Fig20_HTML.jpg](img/A978-1-4842-0787-1_3_Fig20_HTML.jpg)

**图 3-20.** `.last()` 的输出

同样，你会发现其输出与使用参数值为 -1 的 `.eq()` 方法产生的输出相同。因此，输出将与使用以下 jQuery 代码生成的输出一致：

```jquery
$('li').eq(-1).css('color', 'seagreen');
```

### `.has()` 方法

`.has()` 方法用于基于元素包含的后代元素来过滤元素。后代元素以字符串或 jQuery 对象的形式指定。因此，要演示此方法，你可以将以下 jQuery 代码与 jquery-simple 示例配合使用：

```jquery
$('p').has($('span')).css({'font-family': 'sans-serif', 'color': 'seagreen'});
```

或者这段代码：

```jquery
$('p').has('span').css({'font-family': 'sans-serif', 'color': 'seagreen'});
```

会将所有包含 `span` 元素作为后代的段落元素的字体系列设置为无衬线字体，并将字体颜色设置为海洋绿（`rgb[46, 139, 87]`）。结果如图 3-21 所示。

![A978-1-4842-0787-1_3_Fig21_HTML.jpg](img/A978-1-4842-0787-1_3_Fig21_HTML.jpg)

**图 3-21.** `.has()` 的效果

### `.is()` 方法

jQuery 框架提供了 `.is()` 方法来过滤元素，前提是它们符合给定的条件。因此，你可以向此 `.is()` 方法传递一个表示有效选择器表达式的字符串、一个 jQuery 对象，甚至是一些返回布尔值的函数。为避免混淆，我们直接进入演示来支持上述情况。让我们以 jquery-simple 示例和以下 jQuery 代码为例：

```jquery
if($('span').parent().is('p')){
    $('span').parent('p').css({'font-family': 'sans-serif', 'color':'#999'});
}
```

此代码将为所有是 `span` 元素父元素的 `p` 元素分配 CSS 样式。

接下来，我们来看 jquery-complex 示例的代码。

```jquery
if($('div').children().is('p')){
    $('p').children('span').css({'font-family': 'serif', 'color': 'turquoise'});
}
```

此代码检查 `div` 是否包含某些是 `p` 元素的子元素，并为 `p` 元素中是 `span` 的子元素分配一些 CSS 样式。此代码产生的输出如图 3-22 所示。

![A978-1-4842-0787-1_3_Fig22_HTML.jpg](img/A978-1-4842-0787-1_3_Fig22_HTML.jpg)

**图 3-22.** `.is()` 方法的输出

再次以 jquery-complex 示例为例，让我们看以下 jQuery 代码：

```jquery
var isFirstChild = $('ul').is(function(){
    if($('ul').children().length == 4)
        return true;
    else
        return false;
});
if(isFirstChild){
    alert("这个 UL 是一个拥有 4 个孩子的大家庭！");
} else {
    alert("这个 UL 还可以有更多孩子！");
}
```

当你加载包含 HTML 的页面时，浏览器会在屏幕上弹出一条消息，例如“这个 UL 是一个拥有 4 个孩子的大家庭！”，因为 `ul` 元素实际上有四个 `li` 项。

### `.not()` 方法

jQuery 提供的这个方法会从目标元素中消除（过滤掉）一些（不）需要的元素。结果元素是一个包含所需元素的新的 jQuery 对象。为了演示这一点，我们再次以 jquery-simple 示例为例。结果代码如下：

```jquery
$('div').not('.apress').css({'font-family': 'sans-serif', 'color': 'seagreen'});
```

该代码在 DOM 树中查找所有不具有 `apress` 类属性的 `div`，并将一些 CSS 样式应用于结果集中的 `div`。

该代码产生的输出如图 3-23 所示。

![A978-1-4842-0787-1_3_Fig23_HTML.jpg](img/A978-1-4842-0787-1_3_Fig23_HTML.jpg)

**图 3-23.** `.not()` 方法的输出

## 总结

至此，我们结束了本章的内容。在本章中，你学习了如何使用 DOM，以及如何利用 jQuery 框架及其提供的方法。本章通过指导你使用 CSS 应用相同的选择器，加深了你对在 jQuery 中使用选择器的理解。在本章中，你还学习了如何缓存 jQuery 选择器，从而提高脚本性能。本章最后通过若干演示深入讲解了使用 jQuery 进行过滤的技术。下一章将教你如何使用 jQuery 操作同一 DOM——即你在本章中学习的遍历对象。

