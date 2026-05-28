# 五、使用和理解 HTML 元素属性

在第五章，你要准备好全面、深入、无拘无束地讨论与元素属性相关的一切。你在第四章学到的一切都将被证明是有用的，当你在你的属性之旅中应用这些知识的时候。我将确保您对属性有正确的理解，它们是如何产生并成为 HTML 的一部分的，以及它们如何适应 web API。此外，您将学习如何使用属性来定位 DOM 元素。虽然这在第四章中有所涉及，但你会发现这里的覆盖面要广泛得多。最后，我将深入研究属性，并演示如何在任何 DOM 元素上读取、添加和更新它们。还将包括关于`data-`和`class`属性的特殊部分。

除了几个例外，本章中的大多数 web API 代码都完全支持所有现代浏览器，甚至在许多情况下支持 Internet Explorer 8。完成本章后，您不仅会对属性有一个完整的理解，您还会有信心阅读它们、修改它们，并使用它们在所有浏览器中选择元素，即使是像 Internet Explorer 8 这样古老的浏览器。请继续阅读，继续探索超越 jQuery 的道路！

## 什么是属性？

从声明的角度来说，HTML 元素由三部分组成:名称、内容和属性，最后两部分是可选的。看一下下面这个简单的片段，我在解释这三个部分的时候会引用它。

```js
1  <form action="/rest/login.php" method="POST">
2     <input name="username" required>
3     <input type="password" name="password" required>
4  </form>
```

在该标记中，您可以看到三个元素标签:一个`<form>`和两个`<input>`。`<form>`元素的标签名为“form”。事实上，`tagName`是 DOM 中实现了`Element`接口的每个对象都有的属性。这个属性被标准化为 W3C 的 DOM Level 2 核心规范的一部分。 <sup>1</sup> 在前面的 HTML 中，表示为`HTMLFormElement`对象的`<form>`元素、 <sup>2</sup> 有一个值为“form”的`tagName`属性。这两个`<input>`元素被表示为`HTMLInputElement`对象、 <sup>3</sup> ，不出所料，它们每个都有`tagName`的“输入”值。

内容是元素的第二部分，描述作为元素后代的任何其他节点。我的例子`<form>`有两个`<input>`元素作为内容，而两个`<input>`元素没有内容。事实上，`<input>`元素不允许有任何内容。这种限制很可能是因为`<input>`元素最初是在 HTML 2 规范中引入的， <sup>4</sup> 只是在 HTML 3 官方标准文档中首次明确提到。 <sup>5</sup>

A note about my example form markup

通常，您会希望将每个表单字段与一个`<label>`相关联，该字段包含一个带有字段显示名称的文本节点。此外，提交按钮通常是谨慎的，但我将所有这些都从前面的标记中去掉了，以保持简单并专注于属性的讨论。

属性是元素的第三个也是最后一个部分，也是可选的，它提供了一种直接在标记中注释元素的方法。您可以使用它们来提供数据或状态。例如，上面的`<form>`元素包含两个这样的属性:`action`和`method`，它们一起告诉表单在提交表单时向“/rest/login.php”服务器端点(`action`)发送 POST 请求(`method`)。第一个输入具有“用户名”的属性`name`，第二个输入具有“密码”的属性`name`。当服务器解析表单 submit 时，这些信息用于构造请求并将这些元素与它们的值联系起来。尽管在前面的 HTML 中并不明显，但您甚至可以创建自己的专有属性，并在代码中引用它们，以便将状态或数据与标记中的元素相关联。虽然没有严格要求，但更标准的方法是使用`data-`属性，这将在本章后面提到。

除了提供数据或状态，一些属性还用于定义多用途元素的特定行为。请看前面片段中第二个输入的`type`属性，这是一个例子。这个`type`属性将第二个输入定义为密码输入，它通知浏览器屏蔽用户输入到这个字段中的任何字符。第一个输入可以包括一个值为“text”的`type`属性，但这不是必需的，因为所有的`<input>`元素都是默认的文本输入。这个缺省值在 HTML 出现时就已经存在了，在规范的早期草案中就可以看到。属性强加的行为的另一个例子可以在前面的两个输入中看到。注意每个输入上的`required`属性——这是给任何支持`constraints API`的浏览器的一个信号，如果用户将这些字段中的任何一个留空，它将阻止表单提交。 <sup>7</sup>

### 历史和标准化

属性一直是 HTML 的一部分，在第一个详述 HTML 标签的文档中有所描述，该文档由蒂姆·伯纳斯·李于 1992 年撰写。在这篇文章中，Berners-Lee 描述了今天在 HTML 中使用的两种通用类型的属性——布尔型和变量型——这两种属性我稍后会进一步阐述。调用属性的段落在文档的开头附近:

*   有些标签带有参数，称为属性。属性在标签后给出，用空格隔开。某些属性仅仅因为它们的存在而产生影响，其他的属性后面有一个等号和一个值。

Berners-Lee 继续提到了一些这样的属性，以锚标签的`href`、`type`和`name`属性为例。不过请注意，`<a>`元素上的`name`属性不再可用，因为它在 HTML5 规范中被删除了。自从 HTML 的第一次描述以来，元素属性的数量和重要性都大大增加了。

任何 HTML 规范都不支持也从未正式支持过未绑定的自定义属性。但是，从 HTML5 规范开始，您可以在自己选择的属性名前面加上“data-”(稍后将详细介绍)。但是，如果您想在标记中引入一个纯粹的自定义属性，比如“myproject-uuid ”,您当然可以这样做。该页面将正常呈现，并且在您的浏览器的开发人员工具控制台中不会出现错误。一切都会好的。唯一的缺点是您的文档将无法通过验证，因为它将包含非标准属性——任何公认的 HTML 标准中都没有提到的属性。非标准定制属性实际上相当常见，甚至在流行的 JavaScript 框架中也很普遍，比如 AngularJS，它严重依赖非标准定制属性来促进与元素指令的通信。

最新推荐的 HTML 规范—HTML 5—定义了四种不同类型的属性。 <sup>10</sup> 一种通常被称为“布尔属性”的类型 <sup>11</sup> 被表示为没有任何显式值的元素属性。以常见于`<input>`元素的`required`属性为例(参见上一节的 HTML 片段)。如规范所述，“元素上布尔属性的存在代表真值，属性的缺失代表假值。”HTML 5.1 标准化的`hidden`属性 <sup>12</sup> 指示浏览器不呈现任何带有该属性的元素，这是第一种类型的另一个例子。

第二种类型的属性被描述为“无引号的”一个鲜为人知的事实是，如果属性值不包含空格、等号、尖括号(`<`和`>`)或空字符串(以及其他不太重要的字符限制)，您可以省略属性值两边的引号。因此，上一节中的 HTML 片段可以重写如下:

```js
1  <form action=/rest/login.php method=POST>
2     <input name=username required>
3     <input type=password name=password required>
4  </form>
```

HTML 元素属性的最后两种类型非常相似:单引号和双引号。两者是相似的，因为它们在很大程度上有相同的限制，并且比不带引号的属性更常见，尽管双引号属性可以说是所有类型中最常见的。与未加引号的属性值相反，用单引号或双引号括起来的属性值可能包含空格、等号、尖括号或空字符串。最新的 W3C 规范中描述属性值的部分只提到它们不能包含任何模糊的&字符。“与号字符”是一个`&`符号，后跟一个标准化的 ASCII 字符代码，以分号(`;`)结束。“不明确的&字符”是指这个 ASCII 字符代码与规范的命名字符引用 <sup>13</sup> 部分中定义的任何字符代码都不匹配。

### 属性和特性有什么不同？

现在您已经对什么是元素属性有了很好的理解，但是您可能仍然对它们与元素“属性”的关系感到困惑，特别是如果您已经使用 jQuery 一段时间的话。 <sup>14</sup> 在一个非常基本的层面上，属性和属性彼此完全不同。虽然属性是在元素的标记中的 HTML 级别声明的，但是属性是在元素的对象表示中声明和更新的。例如，考虑以下元素:

```js
1 <div class="bold">I'm a bold element</div>
```

`<div>`有一个值为“bold”的`class`属性。但是我们也可以在这个元素上设置属性。假设我们想将属性`index`的值设为`0`:

```js
1  <div class="bold">I'm a bold element</div>
2
3  <script>
4     document.querySelector('.bold').index = 0;
5  </script>
```

在执行了前面的片段之后，我们的`<div>`现在有了一个值为“bold”的`class`属性和一个值为`0`的`index`属性。该属性是在底层 JavaScript 对象上设置的，在本例中，该对象是`HTMLDivElement` <sup>15</sup> 接口的一个实现。像我们的`index`这样的元素对象属性也被称为“expando”属性，这只是一种对非标准元素对象属性进行分类的简洁方法。请理解，并非所有元素属性都是 expando 属性。如果这还不完全清楚，不要担心。在本节结束之前，我将更多地讨论标准化元素的属性。

尽管属性和特性在概念上和语法上是不同的，但在某些情况下它们是紧密联系在一起的。事实上，所有标准化的元素属性都在元素的对象表示中定义了相应的属性。在大多数情况下，每个标准属性和属性对共享相同的值。除了一种情况之外，所有的属性和特性都使用相同的名称。这些标准化属性的特殊之处在于，您可以在不接触标记的情况下更新它们。更新相应的元素对象的属性值将导致浏览器更新文档中的属性值，更新属性值将依次增加元素的属性值。让我们来看一个简单的例子，我们定义了一个以`href`开头的锚链接，然后使用 JavaScript 更新锚指向一个不同的位置:

```js
1  <a href="http://www.widen.com/blog/">Read the Widen blog</a>
2
3  <script>
4  document.querySelector('A').href = 'http://www.widen.com/blog/ray-nicholus';
5  </script>
```

执行上述代码块中的脚本后，锚点现在出现在文档中，如下所示:

```js
1  <a href="http://www.widen.com/blog/ray-nicholus">Read the Widen blog</a>
```

在这种情况下，`HTMLAnchorElement`， <sup>16</sup> 是`<a>`的对象表示，在其原型上定义了一个`href`属性，该属性直接连接到元素标签上的`href`属性。这个`href`属性实际上是从`URLUtils`接口 <sup>17</sup> 继承而来的，`HTMLAnchorElement`对象也实现了这个接口。`URLUtils`是 WHATWG URL 生活标准 <sup>18</sup> 规范中正式定义的接口。

还有许多其他具有连接属性的元素属性，例如`id`(所有元素)、`action`(表单元素)和`src`(脚本元素)，等等。请记住，HTML 规范中出现的所有属性都属于这一类。但是有一些特殊情况和要点需要考虑。首先，`class`属性有点不同，对应的属性名不是`class`，而是`className`。这是因为“类”在许多语言中都是保留字，比如 JavaScript。 <sup>19</sup> 关于`class`属性的更多内容稍后介绍。还要记住，单选按钮和复选框输入元素共有的`checked`属性最初只连接到相应的元素属性值。考虑下面的代码来更清楚地演示这种限制:

```js
1  <input type="checkbox" checked>
2
3  <script>
4      // this does not remove the checked attribute
5      document.querySelector('INPUT').checked = false;
6  </script>
```

在执行了前面的脚本之后，您可能会期望从 input 元素中删除属性`checked`，因为这也会发生在其他布尔属性上，比如`required`和`disabled`。然而，`checked`属性仍然保留在元素上，即使属性值已经被更改为`false`并且复选框确实没有被选中。

“自定义”属性，即未在任何公认规范中定义的属性，不会以任何方式链接到元素对象上类似命名的属性。为匹配非标准属性而创建的任何属性也被视为 expando 属性。

## 使用属性查找元素

基于第四章的类和 ID 选择器的例子，本节将提供一个更全面的使用 web API 选择任何和所有属性的指南。虽然 ID 和 class 属性的选择通常是使用特定于这两种类型属性的选择器语法来完成的，但是您也可以使用本章中介绍的更通用的属性选择方法。在某些情况下，当寻找遵循已知 ID 或类模式的多个元素时，这里展示的一些通用但强大的属性选择器是最合适的。

为了保持一致性和便于参考，本节将提供 jQuery 示例。但是不使用 jQuery 也可以用多种方式选择属性，只需使用`querySelector`或`querySelectorAll`即可。由于属性选择器最初是作为 W3C CSS 2 规范的一部分引入的， <sup>20</sup> 从 Internet Explorer 8 开始，这里所有简单的 web API 示例(但不是所有更复杂的示例)都受到支持！您真的不需要 jQuery 来编写简单但功能强大的属性选择器。

### 使用属性名查找元素

我将很快详细介绍值，但是让我们首先关注属性名。为什么您可能只想关注属性名呢？也许有很多原因:

1.  定位`disabled`元素或`required`表单字段。

2.  查找一个或多个包含自定义属性的元素，该属性以某种方式对这些元素进行分组。

3.  定位文档中的无效标记，例如没有`src`属性的`<img>`元素。

下面的 jQuery 和 web API 示例将围绕上面的#1 展开。为此，将使用一个小的 HTML 片段作为参考:

```js
1  <form action="/submitHandler.php" method="POST">
2      <input name="first-name">
3      <input name="last-name" required>
4      <input type="email" name="email" required>
5      <button disabled>submit</button>
6  </form>
```

#### 框架

有一种方法可以在 jQuery 中选择给定属性的元素，那就是将有效的 CSS 2+属性选择器字符串传递给 jQuery 函数:

```js
1  var $result = $('[required], [disabled]');
```

前面的代码将产生一个包含“姓氏”和“电子邮件”元素的`$result` jQuery 对象，以及被禁用的提交`<button>`。为了防止选择器字符串中的逗号给你造成一些困惑，我在前一章的多元素选择器一节中介绍了这一点。这个 jQuery 代码完全依赖于幕后的 web API。

#### Web API

如同第四章中的许多本地解决方案一样，使用属性名定位元素所需的代码与您刚刚看到的 jQuery 解决方案惊人地相似(如清单 5-1 所示)。

```js
1  var result = document.querySelectorAll('[required], [disabled]');
```
Listing 5-1.Selecting by Attribute Name: Web API, All Modern Browsers, and Internet Explorer 8

与 jQuery 示例类似，前面的代码将使用包含“姓氏”和“电子邮件”输入的`NodeList`填充`result`变量，以及禁用的提交按钮。

虽然`disabled`和`required`是布尔属性，但是即使我们给它们赋值，前面的代码也会产生相同的结果。属性选择器只是匹配属性名——值(或缺少值)无关紧要。这意味着您可以轻松地在文档中找到分配了 CSS 类的所有元素。例如，清单 5-2 显示了一个简单的属性选择器。

```js
1  var result = document.querySelectorAll('[class]');
```
Listing 5-2.Selecting All Elements with a Class Attribute: Modern Browsers and Internet Explorer 8

给定以下 HTML:

```js
1  <div class="bold">I'm bold</div>
2  <span>I'm not</span>
```

。。。前面选择器中的`result`变量将产生一个元素:`<div>`。但是要注意，简单地给`<span>`添加一个空的`class`属性可能会导致一个意外的结果集:

```js
1  <div class="bold">I'm bold</div>
2  <span class>I'm not</span>
```

尽管没有给`<span>`分配任何 CSS 类，但是属性`class`的存在意味着我们的选择器将它和`<div>`一起包含在结果集中。这可能不是我们想要的。这不是选择器 API 的缺陷，但是准确理解属性名选择器的工作方式是很重要的。注意，如果您没有牢牢掌握这个 CSS 选择器，使用 jQuery 也会遇到同样的“问题”。

# 使用属性名和值查找元素

有时，仅通过属性名定位一个元素或一组元素是不够的。例如，您可能想要定位所有密码输入字段，在这种情况下，您需要找到所有具有“password”属性的`<input>`元素。或者您可能需要定位链接到特定端点的所有锚元素，在这种情况下，您需要键入所有`<a>`元素的`href`属性的期望值。

为了设置我们的 jQuery 和 web API 示例，让我们使用下面的 HTML 并声明我们的目标是定位链接到 ajax 表单 web 组件文档页面的所有锚点:

```js
<section>
    <h2>web components</h2>
    <ul>
        <li>
            <a href="http://file-input.raynicholus.com/">file-input</a>
        </li>
        <li>
            <a href="http://ajax-form.raynicholus.com/">ajax-form</a>
        </li>
    </ul>
</section>
<section>
    <h2>no-dependency libraries</h2>
    <ul>
        <li>
            <a href="http://ajax-form.raynicholus.com/">ajax-form</a>
        </li>
        <li>
            <a href="http://fineuploader.com/">Fine Uploader</a>
        </li>
    </ul>
</section>
```

## 框架

为了找到所有指向 ajax 表单库页面的锚元素，我们将使用一个标准化的 CSS 选择器字符串传递到`jQuery`函数中，就像我们以前多次看到的那样:

```js
var $result = $('A[href="http://ajax-form.raynicholus.com/"]');
```

前面的选择器返回一个 jQuery 对象，该对象包含示例标记中的两个 ajax 形式的`HTMLAnchorElement`对象。

## Web API

您已经看到了在使用 jQuery 时，如何要求标准 CSS 选择器根据属性名和值进行选择，因此，当试图在没有 jQuery 的情况下查找特定的锚元素时，同样的选择器当然是最合适的。正如您在大多数其他元素选择示例中看到的那样，这里的解决方案几乎与 jQuery 方法相同，但效率更高:

```js
var result =
    document.querySelectorAll('A[href="http://ajax-form.raynicholus.com/"]');
```

`result`变量是一个`NodeList`,包含本节开头的示例 HTML 中的两个 ajax 表单锚。请注意，我将属性名称/值选择器与标记名称选择器结合在一起。这确保了可能包含非标准`href`属性的任何其他元素都被忽略(以及任何`<link>`元素)，因为我们只关心锚链接。

还记得“按属性名选择”一节中的空类属性示例吗？在我们用 CSS 类搜索所有元素的过程中，我们无法用简单的属性名选择器忽略空的`class`属性。但是如果我们将一个属性名称/值选择器与第四章的排除选择器配对，如清单 5-3 所示，我们可以有效地过滤掉空的`class`属性。

```js
var result = document.querySelectorAll('[class]:not([class=""]');
```
*Listing 5-3.Find Anchors with Specific href Attributes: Web API, Modern Browsers*

使用初始空类属性示例一节中的示例 HTML，前面的代码块`result`包含一个`NodeList`，该代码块只包含属性为“bold”的`<div>`。属性为空的`<span>`已被成功跳过。

# 通配符和模糊属性选择器的威力

属性选择器部分的最后一部分关注更高级的用例。在这一节中，我演示了四个非常强大的属性选择器技巧，它们也很容易理解，并且在所有现代浏览器以及 Internet Explorer 8 中都得到支持。您已经(多次)看到的 jQuery 和 web API 选择器代码之间的模式将在最后一组示例中继续。因此，让我们放弃 jQuery 和 web API 代码片段，因为在讨论元素选择器时，它们大多是多余的。如果您真的想以“jQuery 方式”运行下面的例子，只需用`$()`替换`document.querySelectorAll()`，并做好代码运行速度变慢的准备。

## 寻找特定的字符

还记得属性名和值部分的例子吗？我们希望定位文档中指向特定端点的锚链接。但是如果我们不关心整个 URL 呢？如果我们只关心领域呢？考虑下面的 HTML 片段:

```js
<a href="http://fineuploader.com/">home page</a>
<a href="http://fineuploader.com/demos">demos</a>
<a href="http://docs.fineuploader.com/">docs</a>
<a href="http://fineuploader.com/purchase">purchase</a>
```

如果我们想在 [`http://fineuploader.com`](http://fineuploader.com) 定位所有锚链接，实例子串属性选择器，首先在 W3C CSS 3 规范中标准化， <sup>21</sup> 允许我们这样做:

```js
var result =
   document.querySelectorAll('A[href*="http://fineuploader.com"]');
```

上面的`result`变量是一个节点列表，包含除第三个之外的所有锚链接。这是为什么？我们正在寻找一个包含字符串`"` [`http://fineuploader.com`](http://fineuploader.com) `"`的 href 属性。第三个锚链接不包含此字符串。也许这不是我们的意图，我们只是想找到所有的锚链接，以某种方式指向 fineuploader.com。简单！

```js
var result =
   document.querySelectorAll('A[href*="fineuploader.com"]');
```

## 寻找特定的单词

也许我们需要在属性值中定位一个特定的“单词”,而不是寻找字符组。例如，我们可以使用这个属性词选择器编写一个替代的 CSS 类选择器。考虑下面的 HTML 片段:

```js
<div class="one two three">1 2 3</div>
<div class="onetwothree">123</div>
```

假设我们只想找到 CSS 类为“two”的元素。除了我在第四章中演示的 CSS 类选择器之外，我们还可以利用一个特殊的属性选择器来完成这个任务:

```js
var result = document.querySelectorAll('[class∼=two]');
```

`result`变量是一个包含一个条目的`NodeList`——样本元素集合中的第一个`<div>`——这正是我们要寻找的。但是为什么我们需要创建另一个类选择器呢？我们不知道，前面的例子也不太实际，尽管它很好地说明了这个选择器的行为。一个更现实的例子可能是在元素`title`属性中定位一个特定的单词。考虑这组元素:

## 以开头或结尾的属性值

需要注意的最后一组有用的高级属性选择器允许您在文档中定位属性值以一个或多个特定字符开头或结尾的元素。从实用的角度来说，也许您现在想知道为什么这样的选择器会有用。正如我们以前多次做过的那样，让我们从一点 HTML 开始，然后讨论这两个属性选择器对我们的重要性:

```js
<img id="dancing-cat" srcimg/dancing-cat.gif">
<img id="still-cat" srcimg/still-cat.png">
<img id="dancing-zebra" src="dancing-zebra.gif">
<a href="#dancing-zebra">watch the zebra dance</a>
<a href="/logout">logout</a>
```

该片段很可能出现在一个大文档中，出现在许多其他锚链接和图像中，但是可以被认为是许多这样的元素的代表。假设我们想在这个文档中找到两件东西:

1.  所有 GIF 图片。
2.  引用当前页面上元素的所有锚点。

令人耳目一新的现实是，我们可以在不依赖任何第三方的情况下同时实现这两个目标:

```js
var result = document.querySelectorAll('A[href^="#"], [src$=".gif"]');
```

前面的选择器使用第四章中介绍的多重选择器语法，分别组合了一个“开始于”和一个“结束于”属性值选择器。我们的“starts with”选择器以任何带有以散列标记开始的`href`属性的锚元素为目标，这将只包括引用当前页面的锚。第二个选择器关注属性值以“.”结尾的元素。gif”。这将包括对 GIF 图像的引用，假设图像 URL 以预期的扩展名结尾。

## 读取和修改元素属性

所以现在您确切地知道了什么是属性(以及什么不是属性)，并且您非常熟悉通过属性名称和值来选择元素。我要讨论的属性的最后一个方面包括读取和更新元素的属性，以及创建新的属性。您将发现解析、添加、删除和更改属性的适当方法可能取决于属性的类型。在这最后一节中，我将介绍三种不同类型的属性:类属性、数据属性以及所有其他通用的本地和定制属性。

### 类别属性

到目前为止，元素类属性似乎是“超越 jQuery”中的一个热门话题。第四章详细讨论了它们，我在本章前面的属性与属性部分提到了`class`属性如何不同于它的元素属性名，我甚至在最近的用属性查找元素部分展示了如何使用类属性选择元素。好了，我们又在这里讨论阶级了。但是这次，我将向您展示如何读取特定元素的类，以及添加、切换和删除元素的类。

#### 阅读课

“读取和修改属性”一节中的所有情况都假设您已经有了特定元素的句柄。因此，既然我们已经有了一个元素，也许我们想知道它与什么特定的 CSS 类相关联。或者也许我们只是想找出它是否与某个特定的类相关联。本节将研究这两种需求。

让我们从一个实际元素开始，以供参考:

```js
<p class="product-name out-of-stock manual-tool">saw</p>
```

假设这个元素是一个大型文档中许多其他工具中的一个特定工具的名称。假设我们想知道关于我们已经登陆的特定工具元素的两件事情:

1.  这种工具有存货吗？
2.  这是手动工具还是电动工具？

jQuery 提供的解决方案利用了它的`hasClass` API 方法:

```js
var inStock = !$toolEl.hasClass('out-of-stock');
var type = $toolEl.hasClass('manual-tool') ? 'manual' : 'power';
```

布尔变量`inStock`将被设置为值`false`，因为该元素包含一个“缺货”类。而`type`是“手动的”,因为存在一个“手动工具”类。这里没有惊喜。

但是我们不想用 jQuery！那么，如果没有它，我们怎么做呢？幸运的是，由于`Element`接口上的`classList`属性，现代 web API 提供了一个同样优雅的解决方案。<sup>22</sup>WHATWG 网络标准组织最初起草了`classList`的规范，W3C 也将其包含在其 DOM4 文档 <sup>23</sup> 中。

注意，`classList`属性是一个`DomTokenList`。<sup>24</sup>`DomTokenList`接口包含四个值得注意的方法，我将在本节中逐一演示。您将很快看到如何使用`classList`对元素的`class`属性执行各种操作，但是首先我将关注这样一个方法:`contains`。 <sup>25</sup> 为了确定特定元素是否包含特定 CSS 类，DOM API 在`classList`对象上提供了一个直观的属性:`contains`。

```js
var inStock = !toolEl.classList.contains('out-of-stock');
var type = toolEl.classList.contains('manual-tool') ? 'manual' : 'power';
```

前面的代码与 jQuery 示例相同——只需用`classList.contains`替换`hasClass`,就能获得性能优势！ <sup>26</sup>

如果您需要支持旧的浏览器，您将需要求助于正则表达式来确定您的目标元素是否包含某个类。幸运的是，这也相当简单(适用于任何浏览器):

```js
var hasClass = function(el, className) {
   return new RegExp('(^|\\s)' + className + '(\\s|$)').test(el.className);
};
var inStock = !hasClass(toolEl, 'out-of-stock');
var type = hasClass(toolEl, 'manual-tool') ? 'manual' : 'power';
```

无论您是否使用 jQuery，如果您想要获得与一个元素相关联的所有 CSS 类的列表，您必须直接访问`Element`对象上的`class`属性或`className`属性。在这两种情况下，该值将是附加到该元素的所有 CSS 类的以空格分隔的字符串。

#### 添加和删除类

接下来，我们有一个元素，我们需要删除“红色”类，并添加一个“蓝色”类:

```js
<p class="red">I'm red. Make me blue!</p>
```

我们都知道，`addClass`和`removeClass` jQuery 函数分别用于在元素中添加和删除 CSS 类：

```js
$pEl.removeClass('red').addClass('blue');
```

jQuery 解决方案非常漂亮，我们可以在一行代码中完成所有工作，而不会牺牲可读性。没有 jQuery 我们能做同样的事情吗？好吧，web API 方法有点冗长，链接不是它构建的，但它也一样简单。非 jQuery 解决方案也更快，<sup>27</sup> 并且适用于除 IE9 之外的所有现代浏览器：

```js
pEl.classList.remove('red');
pEl.classList.add('blue');
```

`classList`再一次出手相救。也许你在对自己说，“原生解决方案让我多键入几个字符。这会大大影响我的工作效率。”真的吗？如果您频繁地通过 JavaScript 添加和删除类，那么多几个字符就会对敏捷性产生严重的负面影响，那么也许是时候重新评估您的应用设计了。

卡在支持 IE9 及更老版本？覆盖世界上所有浏览器的解决方案类似于上一节中的`contains`的后备方案：

```js
var removeClass = function(el, className) {
   el.className =
      el.className.replace(new RegExp('(^|\\s)' + className + '(\\s|$)'), ' ');
};
removeClass(pEl, 'red');
pEl.className += ' blue';
```

这比`addClass(...)`和`removeClass(...)`难多了。幸运的是，`classList`是标准化的，是 jQuery 的类操作的合适替代品。

#### 切换类别

假设我们有一个元素，我们想切换它的可见性，也许是为了响应一个按钮的点击。我稍后将介绍事件，所以让我们只关注切换该元素的可见性所需的逻辑：

```html
<section class="hide">
  <h1>User Info</h1>
</section>
```

jQuery 提供了大家熟悉的`toggleClass()`方法，用法如下：

```js
// removes "hide" class
$sectionEl.toggleClass('hide');

// re-adds "hide" class
$sectionEl.toggleClass('hide');
```

如果您使用的是现代浏览器(IE9 除外)，没有 jQuery 也一样简单：

```js
// removes "hide" class
sectionEl.classList.toggle('hide');

// re-adds "hide" class
sectionEl.classList.toggle('hide');
```

IE9 和更老版本的解决方案有点麻烦，但仍然可行。它包括检查该类是否存在，然后根据当前状态添加或删除它：

```js
var toggleClass = function(el, className) {
  var pattern = new RegExp('(^|\\s)' + className + '(\\s|$)');
  if (pattern.test(el.className)) {
    el.className = el.className.replace(pattern, ' ');
  }
  else {
    el.className += ' ' + className;
  }
};

// removes "hide" class
toggleClass(sectionEl, 'hide');

// re-adds "hide" class
toggleClass(sectionEl, 'hide');
```

请注意，您可以稍微重构前面的代码示例，直接引用前面代码示例中的`hasClass()`和`removeClass()`方法。

### 数据属性

尽管 CSS 类属性通常用于设计元素的样式，但是正如您所料，数据属性用于将数据附加到元素上。数据属性必须以“data-”为前缀，并且可以包含与特定元素相关联的字符串数据。任何有效的属性值都是可以接受的。虽然可以构造和使用非标准的元素属性，但是 W3C HTML5 规范声明自定义属性实际上应该是数据属性。<sup>28</sup>

还有其他方法可以将更复杂的数据附加到元素上。第六章介绍了数据属性、HTML5 `dataset`对象、元素数据的历史以及 jQuery 在解决这个问题中的作用，还有更多与元素数据相关的内容。

### 使用其他标准和自定义属性

正如您已经看到的，`class`属性是特殊的属性，需要更具体的方法来正确地操作和读取它们。事实上，`class`属性是两种“特殊”属性中的一种，`data-`是另一种。但是所有其他的元素属性呢？我们如何才能最好地与他们合作？本节包括读取、写入、删除和创建标准和自定义属性。您可能已经熟悉并习惯了 jQuery 对这些任务的支持，但是您将会看到使用浏览器的功能处理属性是多么容易。

#### 读取属性

让我们从一个简单的输入元素开始，它包括一个布尔属性和一个标准字符串值属性：

```html
<input type="password" name="user-password" required>
```

假设我们得到了这个元素，我们想要两个问题的答案：

1.  这个元素是什么类型的`<input>`？

2.  这`<input>`是必填字段吗？

这是 jQuery 在减轻开发人员负担方面失败的地方之一。虽然读取属性值很简单，但是没有专门的 API 方法来检测特定元素上属性的存在。虽然使用 jQuery 仍然可以做到这一点，但是这个解决方案不是很直观，可能需要库的新手做一些 web 搜索：

```js
// returns "password"
$inputEl.attr('type');

// returns "true"
$inputEl.is('[required]');
```

jQuery 没有定义一个`hasAttr`方法。相反，您必须使用 CSS 属性名称选择器来检查元素。web API 确实提供了这些便利，而且从 Internet Explorer 8:

```js
// returns "password"
inputEl.getAttribute('type');

// returns "true"
inputEl.hasAttribute('required');
```

早在 1997 年，作为 W3C DOM Level 1 核心规范的一部分，`getAttribute`方法首次在`Element`接口上定义。<sup>29</sup> 和`hasAttribute`在 3 年后的 2000 年，在 DOM Level 2 核心规范中被添加到相同的接口。<sup>30</sup>

我们可以让 jQuery 例子的后半部分更直观一点，只需跳出 jQuery 对象，直接在底层`Element`上操作:

```js
// returns "true"
$inputEl[0].hasAttribute('required');
```

因此，无论出于什么原因，如果您坚持使用 jQuery，可以将前面的例子视为一种更直接的方法来确定元素是否包含特定属性。作为一个额外的收获，你会发现在这里尽可能地绕过 jQuery 比完全依赖库更有效。

#### 修改属性

我们在文档中有一个特定的`<input>`元素的句柄，该元素如下所示:

```html
<input name="temp" required>
```

我们想以三种方式修改这个`HTMLInputElement`:

1.  使其成为“电子邮件”输入字段。

2.  确保它不是必需的。

3.  将其重命名为“userEmail”。

jQuery 要求我们使用`attr()`添加和更改属性，使用`removeAttr()`删除属性来解决这个问题:

```js
$inputEl
  .attr('type', 'email') // #1
  .removeAttr('required') // #2
  .attr('name', 'userEmail'); // #3
```

没有 jQuery，我们的解决方案看起来几乎是一样的，并且具有同样广泛的浏览器支持。从 W3C 的 DOM Level 1 核心规范开始，`Element` 接口被定义为具有 `setAttribute` 方法。 <sup>32</sup> 用这个方法，我们可以改变和添加元素属性，就像 jQuery 的 `attr()` 方法一样。为了移除属性，我们使用了 `removeAttribute()`，这是在 DOM Level 1 Core 的 `Element` 接口上定义的另一个方法。 <sup>33</sup> 通过这两种方法，我们可以很容易地修改我们的输入元素，如前所述:

```js
1  inputEl.setAttribute('type', 'email'); // #1

2  inputEl.removeAttribute('required'); // #2

3  inputEl.setAttribute('name', 'userEmail'); // #3
```

除了缺乏链接支持之外，原生方法和依赖 jQuery 的方法一样直观。这是一个 web 标准已经足够的领域，而 jQuery 只提供了很小的便利性优势。正如您在本节中所看到的，在没有任何库帮助的情况下，处理属性通常非常容易。

Footnotes 1

[`www.w3.org/TR/2000/REC-DOM-Level-2-Core-20001113/core.html#ID-104682815`](http://www.w3.org/TR/2000/REC-DOM-Level-2-Core-20001113/core.html#ID-104682815)

 2

[`www.w3.org/TR/html5/forms.html#the-form-element`](http://www.w3.org/TR/html5/forms.html#the-form-element)

 3

[`www.w3.org/TR/html5/forms.html#the-input-element`](http://www.w3.org/TR/html5/forms.html#the-input-element)

 4

[`www.w3.org/MarkUp/html-spec/html-spec_toc.html`](http://www.w3.org/MarkUp/html-spec/html-spec_toc.html)

 5

[`www.w3.org/MarkUp/html3/input.html`](http://www.w3.org/MarkUp/html3/input.html)

 6

[`www.w3.org/MarkUp/HTMLPlus/htmlplus_41.html`](http://www.w3.org/MarkUp/HTMLPlus/htmlplus_41.html)

 7

[`www.w3.org/TR/html5/forms.html#constraints`](http://www.w3.org/TR/html5/forms.html#constraints)

 8

[`www.w3.org/History/19921103-hypertext/hypertext/WWW/MarkUp/Tags.html`](http://www.w3.org/History/19921103-hypertext/hypertext/WWW/MarkUp/Tags.html)

 9

[`www.w3.org/TR/html5/text-level-semantics.html#the-a-element`](http://www.w3.org/TR/html5/text-level-semantics.html#the-a-element)

 10

[`www.w3.org/TR/html5/syntax.html#attributes-0`](http://www.w3.org/TR/html5/syntax.html#attributes-0)

 11

[`www.w3.org/TR/html5/single-page.html#boolean-attributes`](http://www.w3.org/TR/html5/single-page.html#boolean-attributes)

 12

[`www.w3.org/TR/html51/editing.html#the-hidden-attribute`](http://www.w3.org/TR/html51/editing.html#the-hidden-attribute)

 13

[`www.w3.org/TR/html5/syntax.html#named-character-references`](http://www.w3.org/TR/html5/syntax.html#named-character-references)

 14

[`http://blog.jquery.com/2011/05/03/jquery-16-released/`](http://blog.jquery.com/2011/05/03/jquery-16-released/)

 15

[`www.w3.org/TR/html5/grouping-content.html#the-div-element`](http://www.w3.org/TR/html5/grouping-content.html#the-div-element)

 16

[`www.w3.org/TR/html51/semantics.html#the-a-element`](http://www.w3.org/TR/html51/semantics.html#the-a-element)

 17

[`https://url.spec.whatwg.org/#urlutils`](https://url.spec.whatwg.org/#urlutils)

 18

[`https://url.spec.whatwg.org`](https://url.spec.whatwg.org)

 19

[`www.ecma-international.org/ecma-262/6.0/#sec-keywords`](http://www.ecma-international.org/ecma-262/6.0/#sec-keywords)

 20

[`www.w3.org/TR/CSS2/selector.html#attribute-selectors`](http://www.w3.org/TR/CSS2/selector.html#attribute-selectors)

 21

[`www.w3.org/TR/css3-selectors/#attribute-substrings`](http://www.w3.org/TR/css3-selectors/#attribute-substrings)

 22

[`https://dom.spec.whatwg.org/#dom-element-classlist`](https://dom.spec.whatwg.org/#dom-element-classlist)

 23

[`www.w3.org/TR/dom/#dom-element-classlist`](http://www.w3.org/TR/dom/#dom-element-classlist)

 24

[`https://dom.spec.whatwg.org/#domtokenlist`](https://dom.spec.whatwg.org/#domtokenlist)

 25

[`https://dom.spec.whatwg.org/#dom-domtokenlist-contains`](https://dom.spec.whatwg.org/#dom-domtokenlist-contains)

 26

[`http://jsperf.com/classlist-contains-vs-hasclass`](http://jsperf.com/classlist-contains-vs-hasclass)

 27

[`http://jsperf.com/jquery-addclass-removeclass-vs-dom-classlist`](http://jsperf.com/jquery-addclass-removeclass-vs-dom-classlist)

 28

[`www.w3.org/TR/html5/dom.html#embedding-custom-non-visible-data-with-the-data-%2A-attributes`](http://www.w3.org/TR/html5/dom.html#embedding-custom-non-visible-data-with-the-data-%2A-attributes)

 29

[`www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#ID-666EE0F9`](http://www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#ID-666EE0F9) 30
[`www.w3.org/TR/DOM-Level-2-Core/core.html#ID-666EE0F9`](http://www.w3.org/TR/DOM-Level-2-Core/core.html#ID-666EE0F9) 31
[`http://jsperf.com/hasattribute-vs-jquery-is`](http://jsperf.com/hasattribute-vs-jquery-is) 32
[`www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-setAttribute`](http://www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-setAttribute) 33
[`www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-removeAttribute`](http://www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-removeAttribute)