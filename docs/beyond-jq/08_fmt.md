# 八、DOM 操作

web API 最令人困惑和误解的方面之一与 DOM 操作有关。我怀疑您已经习惯了通过 jQuery 使用 DOM 元素。但是在这方面有必要继续依赖一个库吗？在本章中，我将向您展示如何在没有第三方代码帮助的情况下创建、更新和移动元素和元素内容。您将会体会到在几乎所有浏览器中使用 DOM 是多么容易。

## DOM:Web 开发的核心组件

你很可能听说过 DOM。这是 web 开发领域的一个常用术语。但是也许 DOM 对你来说仍然是一个非常神秘的词。DOM 到底是什么，为什么它如此重要？jQuery 如何以及为什么将 DOM API 从开发人员手中抽象出来？

正如 W3C 维护的早期文档之一所述， <sup>1</sup> “文档对象模型的历史，即众所周知的 DOM，与 JavaScript 和 JScript 脚本语言的起源紧密相关。”这个模型表达了一个 API，通常用 JavaScript 实现，用于 web 浏览器，允许对 HTML 文档进行编程访问。除了处理属性、选择元素和存储数据之外，DOM API 还提供了创建新内容、删除元素和在文档中移动现有元素的方法。DOM API 的这些特定方面是本章的主要焦点。

### jQuery 的存在是因为 DOM API

好吧，这不是创建 jQuery 的唯一原因，但肯定是原因之一。jQuery 的创始人 John Resig 在 2009 年雅虎的一次演讲中称 DOM 为“一团乱麻”。因此，这可能会让我们对 jQuery 要解决的问题有所了解。在 Resig 演讲的几年前，jQuery 1.0 发布了(2006 年)，它包含了大约 25 种特定于 DOM 操作的方法。这约占整个空气污染指数的 17%。即使 API 已经发展到可以处理 web API 的所有方面，DOM 操纵函数仍然只占 15%。

当然，jQuery 为使用 DOM 提供了一些优雅的解决方案。但是它们真的有必要吗？当然不是！DOM 还“破”吗？在我看来不是。DOM API 可能有些粗糙，但是它非常容易使用，非常可靠。没有 jQuery 的帮助，您可以轻松地操作 DOM。

### DOM API 没有坏，只是被误解了

在瑞西格在雅虎的演讲中，他说“几乎每一个 DOM 方法在某些浏览器中都以某种方式被破坏了。”尽管这有点夸张，但在 2009 年可能还是有一定道理的。然而，当前的浏览器时代描绘了一幅截然不同的画面。浏览器还是会有 bug，但是所有软件都是这样，甚至 jQuery 也是。jQuery 团队显然已经知道这个库不再是抵御浏览器漏洞的屏障，这一点从他们对特定于浏览器的问题的回应中可以明显看出。 <sup>4</sup>

jQuery 的主要目标之一一直是保护开发人员免受 DOM API 的影响。为什么呢？因为它在历史上一直是一团糟。当试图以编程方式更新页面标记时，它也被视为一条混乱的路径。这有点道理，但只是因为许多开发人员没有花时间学习 DOM API。正如你将在本章看到的，使用 DOM 并不像你想象的那么难，并且在所有流行的浏览器中都得到了很好的支持。jQuery 的 API 所提供的便利是毋庸置疑的。一旦您对 jQuery 本身所依赖的底层 DOM API 方法有了更好的理解，您甚至可以更好地使用 jQuery，如果您继续使用它的话。

## 移动和复制元素

在第一部分中，我将重点关注移动和复制现有的元素。您将学习如何在 DOM 中的任何地方插入元素，改变相邻元素的顺序，以及克隆一个元素。我将演示在`Document`、 <sup>5</sup> 、 <sup>6</sup> 、 <sup>7</sup> 、等接口上出现的方法。您将看到如何使用 jQuery 执行基本的 DOM 操作，然后是单独使用 DOM API 的相同任务的解释和演示。

### 在 DOM 中移动元素

我将从我的一个专利(正在申请中的)样本文档开始这一部分。为了主要关注可演示方法的功能，我将保持简单明了。不可否认，这导致了一个有些做作的例子，但我觉得它将很容易让我们在 DOM 操纵的上下文中比较 jQuery 和 DOM API。

我们这个超级简单的文档由冰淇淋的几个不同类别和属性组成:口味、类型和一个未分配类型和口味的部分。这份文件代表了冰淇淋店顾客的一些选择。使用这个标记，我们将解决几个“问题”，首先是 jQuery，然后是普通的旧 DOM API。

第一个挑战是根据受欢迎程度，按降序对口味和种类进行重新排序。巧克力是最受欢迎的口味，其次是香草和草莓。我们必须改变口味列表项的顺序来反映它们的流行程度，但是类型列表已经有了正确的顺序。

第二，我们真的想首先向读者展示冰淇淋的种类，然后是口味。目前的订单，首先包括口味，众所周知不太理想，因为我们的客户希望在决定口味之前先被告知类型。

最后，我们需要将“未分配”部分中的项目分配到适当的类别中。“Rocky road”是一种没有香草那么受欢迎，但比草莓更受欢迎的口味。“gelato”是其中最不受欢迎的一种:

```js
 1  <body>
 2    <h2>Flavors</h2>
 3    <ul class="flavors">
 4      <li>chocolate</li>
 5      <li>strawberry</li>
 6      <li>vanilla</li>
 7    </ul>
 8
 9    <h2>Types</h2>
10    <ul class="types">
11      <li>frozen yogurt</li>
12      <li>custard</li>
13      <li>Italian ice</li>
14    </ul>
15
16    <ul class="unassigned">
17      <li>rocky road</li>
18      <li>gelato</li>
19    </ul>
20  </body>
```

解决了上述问题后，我们的文档应该是这样的:

```js
 1  <body>
 2    <h2>Types</h2>
 3    <ul class="types">
 4      <li>frozen yogurt</li>
 5      <li>Italian ice</li>
 6      <li>custard</li>
 7      <li>gelato</li>
 8    </ul>
 9
10    <h2>Flavors</h2>
11    <ul class="flavors">
12      <li>chocolate</li>
13      <li>vanilla</li>
14      <li>rocky road</li>
15      <li>strawberry</li>
16    </ul>
17
18    <ul class="unassigned">
19    </ul>
20  </body>
```

#### 使用 jQuery 移动元素

为了正确排列口味，“香草”必须移到“巧克力”之后。为此，我们必须利用 jQuery 的`after()` API 方法:

```js
1  var $flavors = $('.flavors'),
2      $chocolate = $flavors.find('li').eq(0),
3      $vanilla = $flavors.find('li').eq(2);
4
5  $chocolate.after($vanilla);
```

对于我们的第二个挑战，我们必须将“类型”列表和标题(`<h2>`)移到“口味”列表之前。我们可以利用这一事实，即这意味着标题和列表必须是`<body>`元素中的第一组子元素。首先，我们使用`prependTo()`方法在`<body>`前添加“类型”标题，然后在新移动的标题后插入“类型”列表，再次使用 jQuery 的`after()`方法:

```js
1  var $typesHeading = $('h2').eq(1);
2
3  $typesHeading.prependTo('body');
4  $typesHeading.after($('.types'));
```

最后，我们需要将未赋值的“rocky road”移到口味列表中“strawberry”的正上方，将“gelato”移到“types”列表的末尾。对于第一步，我们可以再次使用 jQuery 的`after()`方法。对于第二步，我们将对“gelato”元素使用`appendTo`方法，将其作为“types”列表中的最后一个子元素插入:

```js
1  var $unassigned = $('.unassigned'),
2      $rockyRoad = $unassigned.find('li').eq(0),
3      $gelato = $unassigned.find('li').eq(1);
4
5  $vanilla.after($rockyRoad);
6  $gelato.appendTo($('.types'));
```

前面的解决方案都不是特别优雅或直观。当然有可能想出更吸引人的例子来解决这些问题，但是我认为这种尝试在 jQuery 开发人员中很常见。我们也可以利用一些 jQuery 专有的伪类，比如`:first`和`:last`，但是我们已经知道这些选项是多么低效。

## DOM API 对元素重新排序的解决方案

为了在没有 jQuery 的情况下对我们的冰淇淋店页面进行适当的调整，我将引入两个新的 DOM API 方法。你还会看到一些选择器和其他 DOM API 方法，这些在第四章中已经讨论过了。令人惊讶的是，本节中的所有代码都可以在所有现代浏览器和 Internet Explorer 8 中运行！在我们开始之前，我并没有忘记这个示例冰淇淋店标记令人眼花缭乱的本质，但是它允许我简洁地演示一些 DOM 操作操作，而不会陷入与手头问题无关的细节中。也就是说，让我们开始吧。

请记住，我们的第一个任务是将“香草”元素移动到“草莓”元素之前。为了实现这一点，我们可以使用`insertBefore()`方法、 <sup>8</sup> ，这是作为 W3C 的 DOM Level 2 核心规范的一部分添加到`Node`接口中的。可以想象，这个方法允许我们在 DOM 中将一个元素移动到另一个元素之前。因为这在`Node`接口上是可用的，我们有能力移动 DOM 中的任何东西，甚至是一个`Text`或`Comment`节点！看看我们是如何移动这个元素的——我将在下面的代码片段之后立即解释发生了什么:

```js
var flavors = document.querySelector('.flavors'),
    strawberry = flavors.children[1],
    vanilla = flavors.children[2];

flavors.insertBefore(vanilla, strawberry);
```

在前面代码的顶部，我只是选择了移动操作所需的元素。最后一行是最重要的一行。因为`insertBefore()`方法是在`Node`对象的`prototype`上定义的，所以我们必须在实现这个接口的 DOM 对象上调用`insertBefore()`。事实上，这个元素必须是我们正在移动的`Node`的父元素。因为我们正在移动“vanilla”`<li>`元素，所以我们可以使用它的父元素——“flavors”`<ul>`。

传递给`insertBefore()`的第一个参数是我们想要重新定位的元素:“普通”列表项。第二个参数是“参考节点”这是在移动操作之后将成为我们的目标元素的下一个兄弟的`Node`(“香草”`<li>`)。因为我们想将“香草”放在“草莓”之前，“草莓”`<li>`是我们的引用节点。

我们已经对口味进行了重新排序，但是我们仍然需要将口味标题和列表移动到文档的顶部。我们也可以用`insertBefore()`方法轻松实现这个目标:

```js
var headings = document.querySelectorAll('h2'),
    flavorsHeading = headings[0],
    typesHeading = headings[1],
    typesList = document.querySelector('.types');

document.body.insertBefore(typesHeading, flavorsHeading);
document.body.insertBefore(typesList, flavorsHeading);
```

> **Note**
> 关于前面代码清单中的这行代码——`document.body.insertBefore(typesHeading, flavorsHeading)`——其行为就像早期 jQuery 代码清单中的`$typesHeading.prependTo('body')`。为什么呢？因为`flavorsHeading`恰好是`document.body`的第一个子级。

我们逻辑的核心包含在前面代码的最后两行中。首先，我们将“类型”移到文档的顶部。这个标题的父元素是`<body>`元素，我们可以使用`document.body`很容易地选择它。当然，我们的目标元素是“类型”标题。我们希望将它移到“flavors”`<h2>`之前，这样它就成为了我们的参考元素。

第二个`insertBefore()`将冰淇淋类型的`<ul>`移动到最近移动的标题之后。同样，`<body>`是我们的母元素。因为我们需要将这个列表移到“口味”标题之前，所以这又是我们的引用节点。

我们最后的任务是将未赋值的元素移动到它们各自的列表中。为了实现这一点，我们将再次使用`insertBefore()`，但是您也将看到一个新的方法在起作用。W3C DOM Level 1 规范是一个相当老的规范，它首先定义了一个`appendChild()` method on the `Node`接口。 <sup>9</sup> 当我们结束练习时，这个方法会对我们有些用处:

```js
flavors.insertBefore(
  document.querySelector('.unassigned > li'), strawberry);

document.querySelector('.types').appendChild(
  document.querySelector('.unassigned > li'));
```

在第一条语句中，我们将“rocky road”元素从 unassigned 列表移到 flavors 列表中。正如所料，口味列表是我们的父元素。目标是 unassigned 列表的第一个列表项子，恰好是“rocky road”`<li>`。引用节点是 flavors 列表中的 strawberry 项，因为我们希望将“rocky road”移动到该元素之前。

我们还想将未分配的“gelato”列表项移动到类型列表的末尾。最简单的方法是使用`appendChild()`。与`insertBefore()`方法一样，`appendChild()`希望在我们计划移动的节点的父节点上被调用——“类型”列表。`appendChild()`方法只接受一个参数——将成为父元素的最后一个子元素的元素。此时，“gelato”项是未赋值列表中的第一个`<li>`子元素，因此我们可以使用与在`insertBefore()`语句中定位目标元素相同的选择器。

这一切出乎意料的简单，不是吗？DOM API 可能不像许多人说的那样可怕！

### 制作元素的副本

为了演示使用 jQuery 和 DOM API 克隆元素的各种方法，请考虑以下标记:

```js
<ol class="numbers">
  <li>one</li>
  <li>two</li>
</ol>
```

DOM API 提供了一种克隆`<ol>`及其子对象的方法，以及一种只克隆`<ol>`而不克隆其任何子对象/内容的方法。前者称为深度克隆，后者称为浅层克隆。jQuery 只提供了一种深度克隆的方法。

在 jQuery-land 中，我们必须使用`$.clone()`:

```js
// deep clone: return value is an exact copy
$('.numbers').clone();
```

如果您希望 jQuery 克隆元素上的任何数据和事件侦听器，您可以选择将布尔参数传递给前面的`clone()`。但是要注意，jQuery 只会复制事件侦听器和通过 jQuery 附加到元素的数据。任何在 jQuery API 之外添加的侦听器和数据都将丢失。

DOM API 在`Node`接口上提供了一个类似命名的方法`cloneNode()`。它最初被标准化为 DOM Level 2 Core 的一部分， <sup>10</sup> ，这在 2000 年成为 W3C 的推荐标准。因此，任何浏览器都支持`cloneNode()`。由于我使用了`querySelector()`，下一个例子仅限于 Internet Explorer 8 和更高版本(尽管这几乎不是一个有问题的限制):

```js
// shallow clone: return value is an empty <ol class="numbers">
document.querySelector('.numbers').cloneNode();

// deep clone: return value is an exact copy of the tree
document.querySelector('.numbers').cloneNode(true);
```

在这两种情况下，元素副本将包含标记中定义的所有内容，甚至类名和任何其他属性，如内联样式。事件侦听器不会包含在副本中，也不会在元素的 JavaScript 对象表示中专门设置任何属性。换句话说，`cloneNode()`只复制你看到的东西:标记。

无论您使用的是 jQuery 还是 DOM API，由`cloneNode()`创建的副本都不会添加到文档中。您需要使用本节前面演示的方法之一自己完成这项工作。

## 组成你自己的元素

既然我们已经探讨了移动和应对元素，那么如何创建和删除它们呢？您将看到这些常见问题是如何用 jQuery 解决的，以及如何用 DOM API 轻松解决它们。与上一节一样，这里的所有 DOM API 代码都可以在所有现代浏览器中工作，并且大多数代码在 Internet Explorer 8 中也受支持。

为了更好地演示最后一节中概述的所有概念，我将基于上一节中修改过的示例文档来演示移动元素。使用 jQuery 和裸 DOM API，我将向您展示如何对我们的示例文档执行各种操作，如下所示:

1. 加入一些新的冰淇淋口味。
2. 移除一些现有类型。
3. 对我们的文档进行简单的文本调整。
4. 将文档的部分内容读入一个字符串，以便保存。
5. 创建一个新的部分来进一步分类我们的冰淇淋。

### 创建和删除元素

假设我们有几个新口味添加到我们的列表:开心果和那不勒斯。这些当然属于“口味”部分。为了完成这项任务，我们需要创建两个新的`<li>`元素，其中的`Text Node`包含这两种新口味的名称。简单地将这些新风格添加到列表的末尾是很好的，这样我们就可以专注于创建有代表性的元素。我们还想从类型列表的末尾删除“gelato”类型，因为我们不再销售 gelato 冰淇淋。

使用 jQuery 创建元素非常容易，由于链接，我们可以在两行中添加这两个元素:

```js
var $flavors = $('.flavors');

// add two new flavors
$('<li>pistachio</li>').appendTo($flavors);
$('<li>neapolitan</li>').appendTo($flavors);
```

移除一个元素也不是很困难:

```js
// remove the "gelato" type
$('.types li:last').remove();
```

这里我们使用了 CSS 选择器，部分是专有的。带有“types”CSS 类的元素下面的最后一个`<li>`将从文档中删除。这正好是我们的“冰淇淋”类型。`:last` pseduo-class 是特定于 jQuery 的，因此性能不是特别好。有一个我们可以使用的本地 CSS pseduo 类，您马上就会看到，但是许多 jQuery 开发人员可能不知道它的存在，因为 jQuery API 提供了这个专有的替代方法作为其 API 文档的一部分。

我们如何用 DOM API 达到同样的结果？根据所需的浏览器支持，我们可能有几个选项。虽然新的浏览器可能比旧的浏览器允许更优雅的选项，但情况并不总是这样，在所有现代浏览器(甚至旧的浏览器)中，这些操作都相对简单，不依赖于 jQuery。

我们可以将我们的两种新口味添加到“口味”列表的末尾，总共两行，就像 jQuery 解决方案一样，尽管这两行稍长一些:

```js
var flavors = document.querySelector('.flavors');

// add two new flavors
flavors.insertAdjacentHTML('beforeend', '<li>pistachio</li>')
flavors.insertAdjacentHTML('beforeend', '<li>neapolitan</li>')
```

在前面的代码中，我使用了呈现在`Element`接口原型上的`insertAdjacentHTML`方法 <sup>11</sup> 。虽然这种方法可能已经在浏览器中存在多年，但它只是在 2014 年起草的 W3C DOM 解析和序列化规范 <sup>12</sup> 中首次标准化。

把“gelato”从我们的类型列表中去掉怎么样？在最新的浏览器中，我们有最优雅的解决方案:

```js
// remove the "gelato" type
document.querySelector('.types li:last-child').remove();
```

前面的代码与 jQuery 解决方案非常相似，但有一些明显的不同。首先，我当然是使用`querySelector`来定位要移除的元素。第二，我使用了`:last-child` CSS3 伪类 13 选择器。出现在`ChildNode`界面上的`remove()`方法相对较新，仅在微软 Edge、Chrome、Firefox 和 Safari 7 中受支持。任何版本的 Internet Explorer 都不支持它，苹果 iOS 浏览器也不支持它。这种方法首先由 WHATWG 定义为其 DOM 生活标准 <sup>14</sup> 的一部分，尤其是我们在浏览器支持方面的限制因素。

幸运的是，我们有一个覆盖所有现代浏览器的解决方案，只需要多一点代码:

```js
var gelato = document.querySelector('.types li:last-child');

// remove the "gelato" type
gelato.parentNode.removeChild(gelato);
```

我把`ChildNode.remove()`换成了`Node.removeChild()`，它从 DOM Level 1 Core、 <sup>15</sup> 开始就存在了，所以它在所有浏览器上都受支持。当然，要删除子节点，我们需要首先访问父节点。幸运的是，这真的很容易做到，正如你在第四章中学到的。在这种情况下，限制我们使用现代浏览器的代码是`:last-child` CSS3 伪类，它在 Internet Explorer 8 中不可用。

为了支持 IE8，你必须用`document.querySelectorAll('.types li')[3]`替换选择器。如果您不想硬编码 gelato 元素的索引，您必须将`querySelectorAll()`的结果移入一个变量，并通过检查该变量的`length`属性来访问返回集合中的最后一个元素。

### 文本内容

就元素文本而言，有两个工作流需要处理:更新和解析。虽然 jQuery 提供了一种特定的方法来完成这两项任务，但是 DOM API 提供了两种方法——两种方法都有不同的行为来满足不同的需求。在这一节中，我将演示 jQuery 的`text()`方法、本机`textContent`属性和本机`innerText`属性。当我们对冰淇淋类型和口味的文档进行更改，然后将结果文档输出为文本时，您将看到这些不同之处。

首先，让我们检查 jQuery 的`text()`方法，它允许我们读取和更新文档中的文本。请注意，我们的一种类型——“意大利冰”——以大写字母开头。其他类型或口味都没有这个特点。尽管“Italian”是一个恰当的形容词，通常应该以大写字母“I”开头，但让我们对其进行修改，以与我们的其他类型和口味保持一致:

```js
$('.types li').eq(1).text('italian ice');
```

您可能已经知道，元素的文本可以简单地通过传递新文本作为`text()`方法的参数来更新。这正是我所做的，为了使这种冰淇淋的情况正常化。如果我们使用 jQuery 的`text()`方法输出修改后的文档会是什么样子？像这样:

```js
"
  Types

    frozen yogurt
    italian ice
    custard
    gelato


  Flavors

    chocolate
    vanilla
    rocky road
    strawberry

"
```

添加了引号以显示输出的开始和结束位置。它们不是实际文本的一部分。注意，这个输出反映了我们的标记的结构。这可以通过检查文本的缩进以及文档末尾的换行符来验证。输出结束前的一系列换行符说明了空的“未赋值”列表。您将看到这个输出如何反映 DOM API 提供的两个本地文本操作属性之一的输出。

用于读取和更新文本的 DOM 元素有两个公共属性:`textContent`和`innerText`。这两种属性各有优缺点，但是它们的存在使得在处理文本时比单独使用 jQuery 的`text()`方法更加灵活。接下来，我将这两个属性相互进行比较，并与 jQuery 的`text()`方法进行对比，这样就可以清楚地知道什么时候应该选择其中一个。

我们先来考察一下`textContent`，它被添加到了 W3C 的 DOM Level 3 Core 的`Node`接口中)。 <sup>16</sup> 该属性允许在所有现代浏览器中读取和更新元素文本。将“意大利冰”列表项的文本改为“意大利冰”就像 jQuery 的`text()`方法一样简单:

```markdown
`textContent`属性不仅匹配 jQuery 的`text()`方法在写入文本时的行为，它在读取文本时的功能也与 jQuery 完全一样。以我们之前的例子为例，在修改了“Italian ice”类型之后，我们输出了整个冰激凌文档。DOM API 的`textContent`属性的输出与 jQuery 的`text()`完全匹配:

```js
"
  Types

    frozen yogurt
    italian ice
    custard
    gelato


  Flavors

    chocolate
    vanilla
    rocky road
    strawberry

"
```

如您所见，`textContent`输出元素及其后代中的文本，并按照文档标记的结构进行格式化，就像 jQuery 的`text()`一样。

第二个可用的属性是`innerText`，它在`HTMLElement`接口上可用，尽管有点奇怪，因为它还不是任何正式 web 规范的一部分。然而，它被所有浏览器的所有版本支持，除了 Firefox，它直到版本 45 才添加支持。 <sup>17</sup> 尽管`innerText`还没有标准化，但是已经有了一个初步的提案草案 <sup>18</sup> 由 Mozilla 的 Robert O'Callahan 创建。

使用`innerText`将“意大利冰”更改为“意大利冰”与`textContent`或 jQuery 的`text()`没有太大区别，除了增加了对 Internet Explorer 8 的支持以及缺少对 45:

```js
document.querySelectorAll('.types li')[1].innerText = 'italian ice';
```

那么，如果我们试图使用`innerText`输出我们的文档，会发生什么呢？您将看到结果看起来与从`textContent`和 jQuery 的`text()`获得的结果略有不同:

```js
"Types

frozen yogurt
italian ice
custard
gelato
Flavors

chocolate
vanilla
rocky road
strawberry"
```

最初，前面的输出可能看起来有点奇怪，但是如果您理解它所代表的含义，它实际上是完全有意义的。我希望您将前面列出的修改过的文档中的标记粘贴到浏览器中，将呈现的结果复制到系统的剪贴板中，然后将其粘贴到文本编辑器中。您会注意到粘贴的文本与这里列出的输出格式相同。正如草案规范所描述的，`innerText`“返回一个元素的‘渲染文本’。”

有一次有人问我“在处理读取元素文本时，有没有一个通用的解决方案来使用所有浏览器都支持的 web APIs？”嗯，那要看你的要求了。如果`textContent`的行为是适当的，并且您只需要现代浏览器支持，那么这可能是您的最佳选择。但是如前所述，确实存在`innerText`更合适的情况。jQuery 的`text()`的行为类似于`textContent`，因此，如果您想要反映 jQuery 的行为，并且需要支持所有现代浏览器，包括旧版本的 Firefox，这是支持`textContent`的另一个原因。

### 丰富的内容

HTML 只不过是按照一组 web 规范定义的约定格式化的文本。当我们需要序列化或反序列化文档或文档的一部分时，这种现实是有用的。当接收到响应 HTTP 请求的服务器生成的标记时，可能会发生 HTML 的反序列化。在这种情况下，响应中的 HTML 必须插入到 DOM 中的适当位置。我将演示这个特定的场景，并讨论如何在 DOM API 中可用的几种方法的帮助下完成这个过程。也许这个服务器生成的标记必须返回给服务器，并在以某种方式修改后保留下来供以后使用。这也可以用 DOM API 来完成，您将在最后一节中看到如何完成。

jQuery 提供了一种读写 HTML 的方法。这是使用名副其实的`html()`函数完成的。首先，假设我们已经从服务器收到了一个 HTML 字符串，我们需要将它插入到我们的文档中。为了与本章的主题保持一致，这个标记代表了冰淇淋店页面的一个全新部分。我们只需要将它插入到现有的部分之后。来自我们服务器的标记只是一长串 HTML，比如“
## 容器
*   cone
*   cup
”。这个 HTML 字符串将被存储在一个名为`container`的变量中。在这里，您可以看到如何使用 jQuery 将它插入到我们文档的末尾:

```js
$('<div>').html(container).appendTo('body');
```

首先，我们创建一个新的`<div>`，它与 DOM 断开连接，然后我们将这个断开连接的`<div>`的内容设置为来自服务器的 HTML，最后这个元素被添加到我们的冰激凌商店页面的末尾。在以各种方式修改了我们的页面之后，我们现在想要将标记发送回我们的服务器，这也可以使用 jQuery 的`html()`方法来完成:

```js
var contents = $('body').html();
// ...send `contents` to server
```

jQuery-less DOM API 路线稍逊一筹，但仍然非常简单并得到广泛支持。为了读写相同的标记，我们将使用在`Element`接口上定义的`innerHTML`属性。这一特性虽然在所有可以想象的浏览器中都得到支持，但直到最近才实现标准化。`innerHTML`最初是微软的 Internet Explorer 专有扩展，但现在是 W3C DOM 解析和序列化规范的一部分。 <sup>19</sup>

我们可以使用`innerHTML`将服务器生成的 HTML 添加到页面的末尾:

```js
var div = document.createElement('div');
div.innerHTML = container;
document.body.appendChild(div);
```

`Document`接口的`createElement`方法由 W3C 的 DOM Level 1 Core <sup>20</sup> 规范提供，这意味着它在任何浏览器中都受支持。为持久性服务器端读回我们文档的标记也使用了`innerHTML`，它和 jQuery 的`html()`方法一样优雅:

```js
var contents = document.body.innerHTML;
// ...send `contents` to server
```

在这个实例中，DOM API 比 jQuery 更灵活一些；它提供了更多的选择。例如，标准化的`Element.outerHTML`属性将在读取或更新 HTML 时考虑引用元素。相反，`innerHTML`只涉及引用元素的后代。如果我在上面的“添加一个字符串”演示中使用了`outerHTML`，那么文档中的所有内容，包括`<body>`元素，都将被替换为新的`<div>`包装的冰淇淋容器部分。在最后一个 DOM API 示例中，我们读回了文档的内容，如果我们使用了`outerHTML`，那么`<body>`元素就会包含在 stringified-html 中。根据您的要求，这可能是可取的。

虽然我肯定没有展示 DOM API 提供的所有属性和方法，但我想说的是，浏览器已经为 DOM 操作提供了足够多的合理和直观的本机支持。

Footnotes 1

[`www.w3.org/2002/07/26-dom-article.html`](http://www.w3.org/2002/07/26-dom-article.html)

 2

[`http://ejohn.org/blog/the-dom-is-a-mess/`](http://ejohn.org/blog/the-dom-is-a-mess/)

 3

[`https://github.com/jquery/jquery/issues`](https://github.com/jquery/jquery/issues)

 4

[`https://github.com/jquery/jquery/issues/2679#issuecomment-152289474`](https://github.com/jquery/jquery/issues/2679#issuecomment-152289474)

 5

[`https://developer.mozilla.org/en-US/docs/Web/API/Document`](https://developer.mozilla.org/en-US/docs/Web/API/Document)
```

6. `https://developer.mozilla.org/en-US/docs/Web/API/Element`
7. `https://developer.mozilla.org/en-US/docs/Web/API/Node`
8. `www.w3.org/TR/2000/REC-DOM-Level-2-Core-20001113/core.html#ID-952280727`
9. `www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#ID-184E7107`
10. `www.w3.org/TR/DOM-Level-2-Core/core.html#ID-3A0ED0A4`
11. `https://w3c.github.io/DOM-Parsing/#widl-Element-insertAdjacentHTML-void-DOMString-position-DOMString-text`
12. `https://w3c.github.io/DOM-Parsing/`
13. `www.w3.org/TR/css3-selectors/#last-child-pseudo`
14. `https://dom.spec.whatwg.org/#dom-childnode-remove`
15. `www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-removeChild`
16. `www.w3.org/TR/DOM-Level-3-Core/core.html#Node3-textContent`
17. `https://developer.mozilla.org/en-US/Firefox/Releases/45`
18. `https://rocallahan.github.io/innerText-spec/index.html`
19. `www.w3.org/TR/DOM-Parsing/#widl-Element-innerHTML`
20. `www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-createElement`