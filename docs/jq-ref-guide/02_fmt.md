# 二、选择器表达式

> 你让我仰望高处
>
> 你让我在低处搜索
>
> -德沃，
>
> “来回颠簸”

借用 CSS 1-3 和基本 XPath，然后添加自己的，jQuery 提供了一组强大的选择器表达式，用于匹配文档中的一组元素。在本章中，我们将依次检查 jQuery 提供的每个选择器表达式。

# CSS 选择器

以下选择器基于 W3C 概述的 CSS 1-3。有关规范的更多信息，请访问[http://www.w3.org/Style/CSS/#specs](http://www.w3.org/Style/CSS/#specs)。

## 元素：T

标记名为`T`的所有元素。

### 示例

1.  `$('div')`：选择文档中标签名为`div`的所有元素
2.  `$('em')`：选择文档中标签名为`em`的所有元素

### 说明

jQuery 使用 JavaScript 的`getElementsByTagName()`函数作为标记名选择器。

## ID:#myid

ID 等于`myid`的唯一元素。

### 示例

1.  `$('#myid')`：选择具有`id='myid'`的唯一元素，无论其标记名如何
2.  `$('p#myid')`：选择`id`为`'myid'`的单个段落；换句话说，唯一的元素`<p id='myid'>`

### 说明

每个`id`值在文档中只能使用一次。如果有多个元素被分配了相同的`id`，则使用该`id`的查询将只选择 DOM 中第一个匹配的元素。

可能还不清楚为什么有人想要指定一个与特定的`id`相关联的标记名，因为`id`无论如何都需要是唯一的。但是，在某些情况下，部分 DOM 由用户生成，可能需要更具体的表达式来避免误报。此外，当同一脚本在多个页面上运行时，可能需要识别`id's`元素，因为页面可能会将相同的`id`与不同的元素相关联。例如，页面 A 可能有`<h1 id='title'>`，而页面 B 有`<h2 id='title'>`。

对于上面的示例 2 这样的普通`id`选择器，jQuery 使用 JavaScript 函数`getElementById()`。如果脚本的执行速度至关重要，则应使用普通的`id`选择器。

## 类别：我的类别

具有`myclass`类的所有元素。

### 示例

1.  `$('.myclass')`：选择类为`myclass`的所有元素
2.  `$('p.myclass')`：选择类别为`myclass`的所有段落
3.  `$('.myclass.otherclass')`：选择类为`myclass`和`otherclass`的所有元素

### 说明

就速度而言，示例 2 通常优于示例 1（如果我们可以将查询限制为给定的标记名），因为它首先使用本机 JavaScript 函数`getElementsByTagName()`过滤搜索，然后在匹配的 DOM 元素子集中查找类。相反，jQuery 目前没有本机的`getElementsByClassName()`可供使用，因此使用裸类名迫使 jQuery 将其与 DOM 中的每个元素进行匹配。但是，速度上的差异随着页面的复杂性和 DOM 元素的数量而变化。

一如既往，请记住，开发时间通常是最宝贵的资源。除非性能明显需要改进，否则不要将重点放在选择器速度的优化上。

作为一个 CSS 选择器，所有现代 web 浏览器都支持示例 3 的多类语法，但 Internet Explorer 版本 6 及以下版本不支持*而支持*，这使得该语法对于通过 jQuery 跨浏览器应用样式特别方便。

## 后代：EF

由`F`匹配的所有元素，这些元素是由`E`匹配的元素的后代。

### 示例

1.  `$('#container p')`：选择与`<p>`匹配的所有元素，这些元素是 id 为`container`的元素的后代
2.  `$('a img')`：选择`<img>`匹配的所有元素，这些元素是`<a>`匹配的元素的后代

### 说明

元素的后代可以是该元素的子代、孙辈、曾孙辈等。例如，在下面的 HTML 中，`<img>`元素是`<span>, <p>, <div id="inner">`和`<div id="container">`元素的后代：

```js
<div id="container">
  <div id="inner">
    <p>
      <span><img src="example.jpg" alt="" /></span>
    </p>
  </div>
</div>
```

## 儿童：E>F

由`F`匹配的所有元素，都是由`E`匹配的元素的子元素。

### 示例

1.  `$('li > ul')`：选择`<ul>`匹配的所有元素，这些元素是`<li>`匹配的元素的子元素
2.  `$('p > code')`：选择`<code>`匹配的所有元素，这些元素是`<p>`匹配的元素的子元素

### 说明

作为 CSS 选择器，子 combinator 受到所有现代 web 浏览器的支持，包括 Safari、Mozilla/Firefox 和 Internet Explorer 7，但 Internet Explorer 版本 6 和更低版本不支持。示例 1 是选择所有嵌套无序列表（即顶层除外）的简便方法。

子组合子可以被认为是（单个空间）后代组合子的一种更具体的形式，因为它只选择第一级后代。因此，在下面的 HTML 中，`<img>`元素只是`<span>`元素的子元素。

```js
<div id="container">
  <div id="inner">
    <p>
      <span><img src="example.jpg" alt="" /></span>
    </p>
  </div>
</div>
```

## 相邻兄弟姐妹：E+F

由`F`匹配的所有元素，即*立即跟随*的元素，并且与`E`匹配的元素具有相同的父元素。

### 示例

1.  `$('ul + p')`：通过`<p>`（段落）选择紧跟在`<ul>`（无序列表）匹配的同级元素之后的所有元素
2.  `$('strong + em')`：选择与`<em>`匹配的所有元素，这些元素紧跟在与`<strong>`匹配的兄弟元素之后

### 说明

一个重要的点要考虑的是，无论是 Ty0T0-组合器还是 ALE ?? 组合器（下一个）都是他们只选择兄弟姐妹。考虑下面的 HTML：

```js
<div id="container">
  <ul>
    <li></li>
    <li></li>
  </ul>
  <p>
    <img/>
  </p>
</div>
```

`$('ul + p')`选择`<p>`是因为它紧跟在`<ul>`之后，并且两个元素共享同一父元素`<div id="container">`。

`$('ul + img')`不选择任何内容，因为（除其他原因外）`<ul>`在 DOM 树中比`<img>`高一级。

`$('li + img')`不选择任何内容，因为尽管`<li>`和`<img>`在 DOM 树中处于同一级别，但它们不共享同一父级。

## 一般同胞：E~F

与`E`匹配的元素具有相同父元素的`F`匹配的所有元素。

### 示例

1.  `$('p ~ ul')`：选择`<ul>`匹配的所有元素，这些元素位于`<p>`匹配的兄弟元素之后
2.  `$('code ~ code')`：选择`<code>`匹配的所有元素，这些元素位于`<code>`匹配的兄弟元素之后

### 说明

一个重要的点要考虑的是，无论是 Ty0T0-组合器还是 ALE ?? 组合器，它们只选择了 Ty4 ?? 兄弟姐妹 Ty5 ??。两者的显著区别在于各自的覆盖范围。当`+`组合符仅到达紧跟的*兄弟元素时，`~`组合符将该到达扩展到*所有*兄弟元素。*

考虑下面的 HTML：

```js
<ul>
  <li class="first"></li>
  <li class="second"></li>
  <li class="third></li>
</ul>
<ul>
  <li class="fourth"></li>
  <li class="fifth"></li>
  <li class="sixth"></li>
</ul>
```

`$('li.first ~ li')`选择`<li class="second">`和`<li class="third">`。

`$('li.first + li')`选择`<li class="second">`。

## 多元素：E、F、G

选择由选择器表达式`E, F`或`G`匹配的所有元素。

### 示例

1.  `$('code, em, strong')`：选择`<code>`或`<em>`或`<strong>`匹配的所有元素
2.  `$('p strong, .myclass')`：选择`<strong>`匹配的所有元素，这些元素是`<p>`匹配的元素的后代，以及具有`myclass`类的所有元素

### 说明

这个逗号（，）组合符是选择不同元素的有效方法。该组合器的另一种替代方法是[第 3 章](03.html "Chapter 3. DOM Traversal Methods")中描述的`.add()`方法。

## 第 n 个孩子（`:nth-child(n)`）

作为父元素`nth`子元素的所有元素。

### 示例

1.  `$('li:nth-child(2)')`：选择`<li>`匹配的所有元素，这些元素是其父元素的第二个子元素
2.  `$('p:nth-child(5)')`：选择`<p>`匹配的所有元素，这些元素是其父元素的第五个子元素

### 说明

由于 jQuery 对`:nth-child(n)`的实现严格源自 CSS 规范，`n`的值是基于 1 的，这意味着计数从 1 开始。然而，对于所有其他选择器表达式，jQuery 遵循 JavaScript 的“基于 0”计数。因此，给定一个包含两个`<li>s, $('li:nth-child(1)')`的`<ul>`选择第一个`<li>`，而`$('li:nth(1)')`选择第二个。

因为两者看起来非常相似，`:nth-child(n)`伪类很容易与`:nth(n)`混淆，尽管正如我们刚才看到的，这两个类可能会导致截然不同的匹配元素。使用`:nth-child(n)`时，所有子元素都会被计数，而不管它们是什么，并且仅当指定的元素与附加到伪类的选择器匹配时，才会选择该元素。使用`:nth(n)`时，仅计算附加到伪类的选择器，不限于任何其他元素的子元素，并选择第 n 个。为了演示这一区别，让我们检查以下 HTML 中几个选择器表达式的结果：

```js
<div>
  <h2></h2>
  <p></p>
  <h2></h2>
  <p></p>
  <p></p>
</div>
```

`$('p:nth(1)')`选择第二个`<p>`，因为`:nth(n)`的编号以`0`开头。

`$('p:nth-child(1)')`不选择任何内容，因为没有`<p>`元素是其父元素的第一个子元素。

`$('p:nth(2)')`选择第三个`<p>`。

`$('p:nth-child(2)')`选择第一个`<p>`，因为它是其父项的第二个子项。

除了取整数外，`:nth-child(n)`还可以取`even`或`odd`。当文档中出现多个表时，这对于表行分条解决方案特别有用。同样，考虑到上面的 HTML 片段：

`$('p:nth-child(even)')`选择第一个和第三个`<p>`，因为它们是其父代的子代 2 和子代 4（均为偶数）。

## 第一个孩子（`:first-child`）

作为其父元素的第一个子元素的所有元素：

### 示例

1.  `$('li:first-child')`：选择`<li>`匹配的所有元素，这些元素是其父元素的第一个子元素
2.  `$(strong:first-child')`：选择`<strong>`匹配的所有元素，这些元素是其父元素的第一个子元素

### 说明

`:first-child`伪类是`:nth-child(1)`的缩写。有关`:X-child`伪类的更多信息，请参阅`:nth-child(n)`的讨论。

## 最后一个孩子（`:last-child`）

作为其父元素最后一个子元素的所有元素。

### 示例

1.  `$('li:last-child')`：选择`<li>`匹配的所有元素，这些元素是其父元素的最后一个子元素
2.  `$('code:last-child')`：选择`<code>`匹配的所有元素，这些元素是其父元素的最后一个子元素

### 说明

有关`:X-child`伪类的更多信息，请参阅`:nth-child(n)`的讨论。

## 独生子女（`:only-child`）

作为其父元素唯一子元素的所有元素。

### 示例

1.  `$(':only-child')`：选择作为其父元素唯一子元素的所有元素
2.  `$('code:only-child')`：选择`<code>`匹配的所有元素，这些元素是父元素的唯一子元素

## 非（`:not`）

与选择器`s`不匹配的所有元素。

### 示例

1.  `$('li:not(.myclass)')`：选择`<li>`匹配的所有没有`class="myclass"`的元素
2.  `$('li:not(:last-child)')`：选择`<li>`匹配的所有元素，这些元素不是其父元素的最后一个子元素

## 空（`:empty`）

没有子元素的所有元素（包括文本节点）。

### 示例

1.  `$(':empty')`：选择所有没有子元素的元素
2.  `$('p:empty')`：选择`<p>`匹配的所有没有子元素的元素

### 说明

W3C 建议`<p>`元素至少有一个子节点，即使该子节点仅仅是文本（请参见[http://www.w3.org/TR/html401/struct/text.html#edef-P](http://www.w3.org/TR/html401/struct/text.html#edef-P)）。另一方面，根据定义，其他一些元素是空的（即没有子元素）：`<input>, <img>, <br>`和`<hr>`。

关于`:empty`（和`:parent`）需要注意的一点是子元素包括文本节点。

## 通用（`*`）

所有元素。

### 示例

1.  `$('*')`：选择文档中的所有元素
2.  `$('p > *')`：选择段落元素的所有子元素

### 说明

`*`选择器在与其他元素组合以形成更具体的选择器表达式时特别有用。

# XPath 选择器

XPath 选择器表达式以文件系统的目录树导航为模型，提供了另一种访问 DOM 元素的方法。尽管 XPath 是作为 XML 文档的选择器语言开发的，但 jQuery 使其选择器的基本子集可用于 XML 和 HTML 文档。

有关 XPath 1.0 的更多信息，请访问 W3C 上的规范：[http://www.w3.org/TR/xpath](http://www.w3.org/TR/xpath) 。

## 后代（`E//F`）

由`F`匹配的所有元素，这些元素是由`E`匹配的元素的后代。

### 示例

1.  `$('div//code')`：选择`<code>`匹配的所有元素，这些元素是`<div>`匹配的元素的后代
2.  `$('//p//a')`：选择`<a>`匹配的所有元素，这些元素是`<p>`匹配的元素的后代

### 说明

此 XPath 子体选择器的工作原理与相应的 CSS 子体选择器`($('E F'))`相同，只是 XPath 版本可以指定它从文档根开始，这在查询 XML 文档时可能很有用。

在示例 2 中，初始的`//p`告诉 jQuery 从文档根开始，并匹配作为其后代的所有`<p>`元素。请记住，如果此选择器表达式遵循 DOM 遍历方法（如`.find()`），则此语法不会选择任何内容，因为文档根不能是其他内容的子项。由于 jQuery 允许自由混合 CSS 和 XPath 选择器，因此初始的`//`是多余的，因此可以省略。

## 儿童（`E/F`）

由`F`匹配的所有元素，都是由`E`匹配的元素的子元素。

### 示例

1.  `$('div/p')`：选择`<p>`匹配的所有元素，这些元素是`<div>`匹配的元素的子元素
2.  `$('p/a')`：选择`<a>`匹配的所有元素，这些元素是`<p>`匹配的元素的子元素
3.  `$('/docroot/el')`：选择`<el>`匹配的所有元素，这些元素都是`<docroot>`匹配的元素的子元素，只要`<docroot>`实际位于文档根

### 说明

XPath 子选择器`$('E/F')`是 CSS 子选择器`$('E > F')`的替代品。如果选择器表达式以一个斜杠开头，如示例 3 所示，则斜杠后面的选择器必须位于文档根。HTML 文档中不建议以单斜杠开头，因为表达式后面必须始终跟有`body`才能匹配页面上的任何元素。但是，对于 XML 文档，在文档根中标识特定的元素或属性可能很有用。

## 家长（`E/..`）

与`E`匹配的元素的父元素的所有元素。

### 示例

1.  `$('.myclass/..')`：选择类为`myclass`的所有元素的父元素
2.  `$('.myclass/../')`：选择属于`myclass`类元素父级的所有元素。换句话说，它选择了所有具有`myclass`类的元素及其同级元素
3.  `$('.myclass/../p')`：选择`<p>`匹配的所有元素，这些元素是`myclass`类元素的子元素

### 说明

让我们看一些示例 HTML 来帮助理解这一点：

```js
<div>
  <p id="firstp"></p>
  <div id="subdiv"></div>
  <p id="secondp">
    <span class="myclass"></span>
  </p>
</div>
<div>
  <p></p>
</div>
```

`$('span.myclass/..')`选择`<p id="secondp">`，因为它是`<span class="myclass">`的父项。

# 包含：[F]

包含与`F`匹配的元素的所有元素。

## 示例

1. `$('div[p]')`：选择`<div>`匹配的所有元素，其中包含`<p>`匹配的元素
2. `$('p[.myclass]')`：选择`<p>`匹配的所有元素，其中包含一个类为`myclass`的元素

## 说明

此选择器类似于子体选择器（无论是`E//F`还是`E F`的反面），因为它选择具有由`F`匹配的子体元素的所有元素，而不是由`F`匹配的作为其他某个元素的子体的所有元素。

XPath`包含`选择器，不能与 CSS`属性`选择器混淆，后者共享此语法。jQuery 也使用 XPath 风格的表达式作为属性选择器，如下面的`属性选择器`部分所述。

# 属性选择器

由于 jQuery 同时支持 CSS 和 XPath 样式的表达式，并且这两种表达式在使用方括号时存在冲突，因此 jQuery 对属性选择器采用 XPath 表示法，以`@`符号开头。

当使用以下任一属性选择器时，我们应该考虑具有多个空格分隔值的属性。由于这些选择器将属性值视为单个字符串，因此此选择器（例如，`$('[a@rel=nofollow]')`）将选择`<a rel="nofollow" href="example.html">Some text</a>`，但*不会选择*`<a rel="nofollow self" href="example.html">Some text</a>`。

选择器表达式中的属性值可以写为裸字，也可以用引号括起来。因此，以下变化同样正确：

*   空话：`$('[a@rel=nofollow self]')`
*   单引号内的双引号：`$('[a@rel="nofollow self"]')`
*   双引号中的单引号：`$("[a@rel='nofollow self']")`
*   单引号内的转义单引号：`$('[a@rel=\'nofollow self\']')`
*   双引号内的转义双引号：`$("[a@rel=\"nofollow self\"]")`

我们选择的变化通常是风格或方便的问题。

## 有属性：[@foo]

具有`foo`属性的所有元素。

### 示例

1. `$('a[@rel]')`：选择`<a>`匹配的所有具有`rel`属性的元素
2. `$('p[@class]')`：选择`<p>`匹配的所有具有`class`属性的元素

### 说明

有关此属性选择器的更多信息，请参阅上文`属性选择器`的介绍。

## 属性值等于：[@foo=bar]

具有`foo`属性且值正好等于`bar`的元素。

### 示例

1. `$('a[@rel=nofollow]')`：选择`<a>`匹配的`rel`值正好等于`nofollow`的所有元素
2. `$('input[@name=myname]')`：选择`<input>`匹配的`name`值正好等于`myname`的所有元素

### 说明

有关此属性选择器的更多信息，请参阅上文`属性选择器`的介绍。

## 属性值不等于：[@foo！=bar]

所有没有*而不是*的元素都有一个值正好等于`bar`的`foo`属性。

### 示例

1. `$('a[@rel!=nofollow]')`：选择与`<a>`匹配的、没有`rel`属性且值正好等于`nofollow`的所有元素
2. `$('input[@name!=myname]')`：选择与`<input>`匹配的、没有`name`属性且值正好等于`myname`的所有元素

### 说明

由于这些选择器将属性值视为单个字符串，`$('[a@rel!=nofollow]')`我们*将*选择`<a rel="nofollow self" href="example.htm">Some text</a>`。

如果我们只需要选择在其`rel`属性中没有`nofollow`的`<a>`元素，我们可以使用以下选择器表达式：`$('a:not([@rel*=nofollow])')`。

## 属性值开始：[@foo^=bar]

所有具有`foo`属性且值*以*开头且与字符串`bar`完全相同的元素。

### 示例

1. `$('a[@rel^=no]')`：选择`<a>`匹配的所有元素，这些元素的`rel`属性值以`no`开头
2. `$('input[@name^=my]')`：选择`<input>`匹配的所有元素，其`name`值以`my`开头

### 说明

由于这些选择器将属性值视为单个字符串，`$('[a@rel^=no]')`将选择`<a rel="nofollow self" href="example.htm">Some text</a>`，但*不会选择*`<a rel="self nofollow" href="example.htm">Some text</a>`。

## 属性值结束：[@foo$=bar]

具有`foo`属性且值以字符串`bar`结尾的所有元素。

### 示例

1. `$('a[@href$=index.htm]')`：选择所有与`<a>`匹配且`href`值以`index.htm`结尾的元素
2. `$('a[@rel$=self]')`：选择`<p>`匹配的所有元素，其`class`值以`bar`结尾

### 说明

由于这些选择器将属性值视为单个字符串，`$('[a@rel$=self]')`将选择`<a rel="nofollow self" href="example.htm">Some text</a>`，但*不会选择*`<a rel="self nofollow" href="example.htm">Some text</a>`。

## 属性值包含：[@foo*=bar]

具有`foo`属性且值*包含*子字符串`bar`的所有元素。

### 示例

1. `$('p[@class*=bar]')`：选择`<p>`匹配的`class`值包含`bar`的所有元素
2. `$('a[@href*=example.com]')`：选择`<a>`匹配的`href`值包含`example.com`的所有元素

### 说明

这是与值匹配的 jQuery 属性选择器中最慷慨的选择器。如果选择器的字符串出现在元素属性值中的任何位置，它将选择一个元素。因此，`$('p[@class*=my]')`将选择`<p class="yourclass myclass">Some text</p>, <p class="myclass yourclass">Some text</p>`、*和*`<p class="thisismyclass">Some text</p>`。

# 表单选择器

以下选择器可用于访问处于各种状态的表单元素。当使用除`:input`以外的任何表单选择器时，建议同时提供标签名称（例如，`input:text`，而不是`:text`）。

*   所有形式元素（`<input>`（所有类型）、`<select>, <textarea>, <button>`
*   所有文本字段（`<input type="text">`
*   所有密码字段（`<input type="password">`
*   所有无线电场（`<input type="radio">`
*   所有复选框字段（`<input type="checkbox">`
*   所有提交输入和按钮元素（`<input type="submit">, <button>`
*   所有图像输入（`<input type="image">`
*   所有复位按钮（`<input type="reset">`
*   所有按钮元件和类型为`button`（`<button>,<input type="button">`的输入元件
*   所有启用的用户界面元素
*   所有禁用的用户界面元素
*   选中的所有用户界面元素复选框和单选按钮
*   隐藏的所有元素，包括`<input type="hidden" />`

有关更多信息，请参阅下面的`自定义选择器`部分中关于`:hidden`的讨论。

# 自定义选择器

以下选择器被添加到 jQuery 库中，试图解决 CSS 或基本 XPath 都无法满足的常见 DOM 遍历需求。

## 偶数元素（：偶数）奇数元素（：奇数）

具有偶数索引的所有元素：

`:even`

具有奇数索引的所有元素：

`:odd`

## 示例

1.  `$('li:even')`：选择与`<li>`匹配且具有偶数`index`值的所有元素

2.  `$('tr:odd')`：选择与`<tr>`匹配且具有奇数`index`值的所有元素

## 说明

因为自定义的`:even`和`:odd`伪类根据其`index`匹配元素，所以它们使用 JavaScript 本机的基于零的编号。

因此，`:even`选择第一、第三、第五（等等）个元素，而`:odd`选择第二、第四、第六（等等）个元素，这有点违反直觉。

这个规则的一个例外是`:nth-child(n)`选择器，它是一个基于。因此，`:nth-child(even)`选择其父元素的第二、第四、第六个子元素（依此类推）。另外值得注意的是，与`:nth-child()`一起使用时，`even`或`odd`前面没有冒号。

## 第 n 个元素（：等式（n），：第 n（n））

索引值等于 n 的元素。

### 示例

1.  `$('li:eq(2)')`：选择第三个`<li>`元素

2.  `$('p:nth(1)')`：选择第二个`<p>`元素

### 说明

因为 JavaScript`index`是基于零的，`:eq(0)`和`:nth(0)`选择第一个匹配的元素，`:eq(1)`和`:nth(1)`选择第二个，依此类推。

## 大于：gt（n）

索引大于 N 的所有元素。

### 示例

1.  `$('li:gt(1)')`：选择第二个元素后`<li>`匹配的所有元素

2.  `$('a:gt(2)')`：选择第三个元素后`<a>`匹配的所有元素

### 说明

因为 JavaScript`index`是基于零的，`:gt(1)`选择从第三个开始的所有匹配元素，`:gt(2)`选择从第四个开始的所有匹配元素，依此类推。考虑下面的 HTML：

```js
<ul>
  <li id="first">index 0</li>
  <li id="second">index 1</li>
  <li id="third">index 2</li>
  <li id="fourth">index 3</li>
</ul>
```

`$('li:gt(1)')`选择`<li id="third">`和`<li id="fourth">`，因为它们的`indexes`大于`1`。

`$(li:gt(2)')`选择`<li id="fourth">`，因为其`index`大于`2`。

## 小于：lt（n）

指数小于`N`的所有元素。

### 示例

1.  `$('li:lt(2)')`：选择第三个元素之前`<li>`元素匹配的所有元素；换句话说，前两个`<li>`元素

2.  `$('p:lt(3)')`：选择第四个元素之前`<p>`元素匹配的所有元素；换句话说，前三个`<p>`元素

### 说明

因为 JavaScript`index`是基于零的，`:lt(2)`选择前两个匹配的元素，或者在第三个元素之前选择所有匹配的元素；`:lt(3)`选择前三个匹配元素，或选择第四个之前的所有匹配元素；等等

## 第一：第一

元素的第一个实例。

### 示例

1.  `$('li:first')`：选择第一个`<li>`元素

2.  `$('a:first')`：选择第一个`<a>`元素

### 讨论

`:first`伪类是`:eq(0)`的缩写。也可以写成`:lt(1)`。

## 最后：最后

元素的最后一个实例。

### 示例

1.  `$('li:last)`：选择最后一个`<li>`元素

2.  `$('#container .myclass:last)`：选择`class`为`myclass`且`id`为`container`的元素的后代的最后一个元素

### 说明

虽然`:first`具有等价的选择器（n（0）和`eq(0))`，但`:last`伪类的独特之处在于它能够仅选择匹配元素集中的最后一个元素。

## 家长：家长

作为另一个元素的父元素的所有元素，包括文本。

### 示例

1.  `$(':parent')`：选择其他元素的父元素，包括文本

2.  `$(td:parent')`：选择`<td>`匹配的其他元素的父元素，包括文本

### 说明

W3C 建议`<p>`元素至少有一个子节点，即使该子节点仅仅是文本（请参见[http://www.w3.org/TR/html401/struct/text.html#edef P](http://www.w3.org/TR/html401/struct/text.html#edef)）。例如，另一方面，根据定义，某些元素是空的（即没有子元素）：`<input>, <img>, <br>`和`<hr>`。

关于`:parent`（和`:empty)`需要注意的一点是，子元素包括文本节点。

## 包含：包含（文本）

包含指定文本的所有元素。

### 示例

1.  `$('p:contains(nothing special)')`：选择`<p>`匹配的包含文本`nothing special`的所有元素

2.  `$('li:contains(second)')`：选择`<li>`匹配的包含文本`second`的所有元素

### 说明

匹配的文本可以出现在选择器元素或该元素的任何子元素中。因此，示例 1 仍将选择以下段落：

```js
<p>This paragraph is <span>nothing <strong>special</strong>
                                                          </span></p>
```

与属性值选择器一样，`:contains()`括号内的文本可以写为裸字或用引号括起来。此外，文本必须具有要选择的匹配大小写。

## 可见：可见

所有可见的元素。

### 示例

1.  `$('li:visible')`：选择`<li>`匹配的所有可见元素

2.  `$('input:visible')`：选择`<input>`匹配的所有可见元素

### 讨论

`:visible`选择器包括显示为`block`或`inline`（或除`none)`之外的任何其他值且可见性为`visible`的项目。不包括具有`type="hidden"`的表单元素。

需要注意的是，即使它们的父元素（或其他祖先元素）显示为`none`，只要它们自己显示为`block`或`inline`（或`none)`以外的任何其他值），元素也会被`:visible`伪类选择.因此，一个元素可以从视图中隐藏，但仍然可以由`:visible`选择。

考虑下面的 HTML：

```js
<div id="parent" style="display:none">
  <div id="child" style="display:block">
  </div>
</div>
```

尽管`<div id="child">`由于其父`<div>'s`显示属性而在网页上不可见，但仍被`$('div:visible')`选中。

## 隐藏：隐藏

隐藏的所有元素

### 示例

1.  `$('li:hidden)`：选择`<li>`匹配的所有隐藏元素

2.  `$('input:hidden)`：选择`<input>`匹配的所有隐藏元素

### 说明

`:hidden`选择器包括 CSS 声明为`display:none`或`visibility:hidden`的元素，以及带有`type="hidden"`的表单元素。

如果某个元素仅因为其父元素（或其他祖先元素）的显示为`none`或可视性为`hidden`而被隐藏，则当其自身的`display`属性不是`none`且其`visibility`属性不是`hidden`时，`:hidden`将不会选择该元素。

考虑下面的 HTML：

```js
<div id="parent" style="display:none">
  <div id="child" style="display:block">
  </div>
</div>
```

虽然子`<div>`在网页上不可见，因为其父`<div>`的显示属性，`$('div:hidden')`只选择`<div id="parent">`。