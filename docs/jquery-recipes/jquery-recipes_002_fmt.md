# 1. jQuery 基础

本章我们将处理 jQuery 的基础知识，例如选择元素、应用样式等。我们将在本章介绍以下配方：

*   在网页中包含 jQuery 库
*   在处理前确保文档就绪
*   为包装集应用样式
*   为特定段落应用样式
*   统计特定类别的段落并为其应用样式
*   返回到先前的选择
*   移除 DOM（文档对象模型）以及前插和后插元素
*   应用链式操作以便对选定的列表元素应用样式
*   使用 `for` 循环显示无序列表的元素
*   替换 DOM 元素
*   替换文本和 HTML
*   克隆 DOM
*   显示兄弟元素
*   设置和获取属性
*   统计 DOM 中的节点数并显示其文本
*   获取元素的 HTML
*   为不同的 HTML 元素分配相同的类名

在开始之前，让我们快速回顾一下一些 jQuery 基础知识。

## 1.1 什么是 jQuery？

jQuery 是一个轻量级、跨平台的 JavaScript 库。凭借其易于使用的语法，jQuery 使得在任何网站上引入 JavaScript 变得非常简单。它不仅简化了复杂的编码，还减少了代码量。

以下是 jQuery 的一些特性：

- jQuery 是一个开源项目，遵循 MIT 许可证，允许在任何网站上免费使用，如果需要，还可以在 GNU 公共许可证下重新授权，以包含在其他 GNU 许可的开源项目中。
- 它拥有庞大的用户和贡献者社区，每天都在让 jQuery 变得更好。社区发布了大量关于错误修复和功能增强的文章。
- 它拥有海量的插件，使你能够向网页添加功能，并开发兼容不同平台的应用程序。
- 它的 API 文档齐全，易于使用，并能轻松访问其全部功能。
- 它支持大多数 CSS3 选择器。此外，jQuery 拥有强大的 DOM 交互和操作方法。也就是说，jQuery 提供了多种方法，使得选择所需的 DOM 以及轻松迭代和遍历 DOM 变得非常简单。
- 它的学习曲线非常平缓。因为它使用 CSS 和 HTML，所以学习其概念非常容易。
- 它针对大多数现代浏览器进行了优化，包括 Chrome、Internet Explorer、Opera、Firefox 和 Safari。
- 由于支持链式方法调用，jQuery 的编码量大大减少。链式方法调用意味着一个接一个地调用方法，一个方法的结果作为另一个方法的输入，从而减少了大量的语句。

使用 jQuery 无需安装。只需从官网 [`http://jquery.com/`](http://jquery.com/) 下载 jQuery，该网站提供多个版本的 jQuery。你可以下载最稳定的版本。

将 jQuery 下载到本地文件系统后，只需使用 HTML 的 `<script>` 元素引用该文件的位置即可。此外，jQuery 也可以通过内容分发网络免费获取。许多公司（如谷歌和微软）将 jQuery 文件部署在全球各地强大、低延迟的服务器上，以实现快速访问。由于服务器分布和缓存机制，通过 CDN 托管的 jQuery 副本访问速度非常快，但如果你无法访问互联网，你始终可以下载一份 jQuery 副本并从本地磁盘访问。

在本书中，我们将频繁使用两个术语：*DOM* 和 *选择器*。因此，在开始第一个教程之前，让我们先理解它们。

## 1.2 理解 DOM

DOM 将 HTML 元素表示为一个对象网络，类似于页面上元素的树形结构。以下示例将帮助你理解网页上的元素树是如何存在的：

```html
<html>
<head>
    <title>网页标题</title>
</head>
<body>
    <ul>
        <li>第一个列表项</li>
        <li>第二个列表项</li>
        <li>第三个列表项</li>
    </ul>
</body>
</html>
```

这里，`<html>` 是网页上所有元素的祖先或父级。也就是说，所有元素都是 `<html>` 的后代或子级。`<head>` 和 `<body>` 元素是 `<html>` 的后代或子级。`<li>` 元素是 `<ul>` 的子级或后代。`<ul>` 是所有 `<li>` 元素的父级，并且所有 `<li>` 元素互为兄弟元素。

## 1.3 选择器

顾名思义，jQuery 选择器有助于根据 id、名称、类型、属性、类等条件在 HTML 文档中查找 DOM 元素。jQuery 选择器返回单个元素或元素列表。

### 选择器的类型

可以使用不同的元素属性（如类型、类、id、属性或索引位置）来选择网页上的元素，如下所示：

- **类型：** 以下 jQuery 选择器将选择所有 `<p>` 元素：
  `$("p")`
  `$("*")` 将选择所有元素。

- **类：** 以下 jQuery 选择器将选择所有 class 为 `info` 的元素：
  `$(".info")`
  `$(".info,.features")` 将选择所有 class 为 `info` 或 `features` 的元素。

- **ID：** 以下 jQuery 选择器将选择 ID 为 `ElectronicsProducts` 的元素：
  `$("#ElectronicsProducts")`

- **属性：** 以下 jQuery 选择器将选择所有定义了 `href` 属性的元素：
  `$("[href]")`

- **索引位置：** 以下 jQuery 选择器将选择第二个 `<p>` 元素。与所有编程语言一样，索引从 0 开始，因此第一个元素位于索引 0 位置，第二个元素位于索引 1 位置，以此类推。
  `$("p:eq(1)")`

## 1.4 在网页中包含 jQuery 库

### 问题

你想要在网页中使用 jQuery JavaScript 库。

### 解决方案

考虑以下 HTML 文件，其中你希望使用 jQuery 库：

`selectprg.html`

```html
第一个 jQuery 示例
.....
```

要包含 jQuery JavaScript 库，你需要使用 HTML `<script>`元素，并在`src`属性中提供 jQuery 文件的 URL 或目录路径。

在网页中嵌入 jQuery 库有两种方式：

-   使用任意托管的内容分发网络（CDN）将 jQuery 引入网页。
-   从`jQuery.com`下载 jQuery，并从你的文件系统中使用它。

为了使用谷歌托管的 CDN，请在 HTML 页面中使用以下语句：

```html
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
```

在上述 HTML 文件中，`selectprgstyle.css`假定为层叠样式表文件，`selectprgjq.js`假定为包含要应用于网页的 jQuery 代码的文件。

### 工作原理

HTML `<script>`元素将通过其`src=""`属性，将当前网页中指定 URL 提供的 jQuery 库链接起来。使用谷歌托管版本的 jQuery 的好处是，你可以获得一个稳定、可靠、无错误、全球可用的 jQuery 副本。

如果你没有互联网访问权限，或者不想使用谷歌托管的 jQuery 代码副本，你始终可以从`jQuery.com`下载 jQuery，将其托管在你的本地文件系统中，并将`src`属性值替换为 jQuery 文件所在位置的目录路径。以下脚本标签从本地文件系统引入了 jQuery 库：

```html
<script src="/path/to/jquery.min.js"></script>
```

## 1.5 1-2. 在 DOM 就绪后处理文档

### 问题

在遍历或操作 DOM 之前，必须确保 DOM 已加载且可被操作。不仅是 DOM，你还想确保图片和其他文件在 jQuery 代码应用之前已加载完成。

### 解决方案

JavaScript 代码在浏览器中解析到它时就会立即执行，通常是在处理头部信息时。因此，你需要延迟代码的执行，直到 DOM 可用时再进行操作。换句话说，你需要延迟 jQuery 函数的执行，直到 DOM“准备好”被处理。通过`$(document).ready()`方法，jQuery 会推迟函数调用，直到 DOM 加载完毕。

一旦 DOM 就绪，jQuery 就会执行回调函数，该函数完成以下任务：

-   使用所需的选择器访问元素。选择器返回匹配的元素。
-   操作选中的元素或对其应用所需的处理。

以下是演示如何等待文档就绪后再执行任何 jQuery 代码的示例：

```javascript
$(document).ready(function() {
..................
..................
})
```

### 工作原理

更准确地说，`ready()`方法指定了一个在 DOM 完全加载时执行的函数。`function`关键字后没有函数名，函数体包含要应用于 DOM 的代码。函数体也作为参数传递给`ready`方法，因为你希望函数立即执行但只执行一次。

## 1.6 1-3. 为包装器集合应用样式

### 问题

你需要获取 jQuery 包装器集合并应用样式。当你从 HTML 页面中选择某些 DOM 元素时，它们会被封装上 jQuery 功能。你希望对这个包装器集合应用不同的 jQuery 函数和属性。让我们看看如何实现。

### 解决方案

以下是一个包含几个段落元素和一个标题 1 元素的 HTML 文件。**欢迎来到我们的网站**这段文本使用一级标题显示。三个`<p>`元素用于显示特定文本。

`Wrapperpage.html`

```
jQuery 包装器集合

欢迎来到我们的网站 
 我们以非常合理的价格提供电子产品，如手机、笔记本电脑、洗衣机 
 我们也提供送货上门服务 
 优质产品和非常合理的价格
```

你希望对该 HTML 文件中的所有段落元素应用特定的样式。创建`wrapperstyle.css`文件并在其中创建样式，如下所示。

`Wrapperstyle.css`

```
.highlight{
font-style: italic;
background-color: #0f0;
}
```

在上面的 CSS 样式表文件中，创建了一个名为`highlight`的 CSS 样式类，用于将字体样式改为斜体，并将背景颜色改为绿色。

为了将 CSS 文件中定义的名为`highlight`的样式应用于 HTML 页面的段落元素，在`wrapperjq.js`文件中编写了以下 jQuery 代码：

`Wrapperjq.js`

```
$(document).ready(function() {
$('p').addClass('highlight');
})
```

### 工作原理

为了选择所需的 DOM，你需要使用 jQuery 中的选择器 API。要使用选择器 API，你只需编写一个名为`$`（美元符号）的对象。美元符号也可以被字符串`"jQuery"`替换。实际上，`$`变量包含了整个 jQuery 框架，并且是开始 jQuery 编码所必需的。`$`变量有多个成员属性和方法，可以调用它们来选择所需的 DOM。简而言之，`$`变量是 jQuery 函数和命名空间的别名。`$()`函数通常接受一个字符串作为参数，该字符串可以是 CSS 选择器，并返回一个新的 jQuery 对象实例，该实例可能包含零个或多个 DOM 元素，可对其应用所需的处理。

jQuery 将扫描整个 HTML 页面，并将所有`<p>`元素放入包装器集合中，以便对其应用 jQuery 方法。隐式迭代会自动应用，因此包装器集合中的每个 DOM 元素都会被处理，并且指定的`highlight`类会被应用于包装器集合中的每个段落元素。`addClass`方法无需任何循环即可应用于页面上的每个`<p>`元素，这意味着对包装器集合中的所有元素应用了隐式迭代。

运行 HTML 文件后，你会看到 H1 标题级别以最高标题级别显示文本。此外，应用名为`highlight`的 CSS 类后，三个段落的文本将以斜体模式显示，并带有绿色背景，如图 1-1 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig1_HTML.jpg](img/192218_2_En_1_Fig1_HTML.jpg)

**图 1-1** 为`<p>`元素应用样式

## 1.7 1-4. 为特定段落应用样式

### 问题

你有一个 HTML 文件，希望根据段落的位置来选中它们并应用样式。

### 解决方案

考虑以下包含一个一级标题元素和三个段落的 HTML 文件：

`selectprg.html`

```
JQuery 示例

欢迎来到我们的网站 
 我们以非常合理的价格提供电子产品，如手机、笔记本电脑、洗衣机 
 我们也提供送货上门服务 
 优质产品和非常合理的价格
```

在这个 HTML 文件中，文本**欢迎来到我们的网站**以一级标题显示，三个段落元素用于显示特定文本。

`selectprgstyle.css`

```
.highlight1{
font-style: italic;
background-color: #f00;
}
.highlight2{
font-style: bold;
background-color: #f00;
}
```

此样式表文件中包含两个 CSS 样式：`highlight1`和`highlight2`。`highlight1`样式包含使文本显示为斜体并将背景变为绿色的代码。`highlight2`样式包含使文本显示为粗体并将背景颜色变为红色的代码。

`selectprgjq.js`

```
$(document).ready(function() {
$('p:even').addClass('highlight1');
$('p:eq(1)').addClass('highlight2');
})
```

在上述 jQuery 代码中，使用了`addClass()`方法，让我们来看看这个方法。

### `addClass()` 方法

`.addClass()`方法将一个 CSS 类应用于选定的 DOM 元素。

**语法**

```
$(selector).addClass(class_name)
```

其中 `class_name` 参数代表要添加的类。你可以使用 `.removeClass()` 方法从选中的 DOM 元素中移除指定的 CSS 类。

### 工作原理

`p:even` 选择器会选择位于偶数索引位置的段落元素（即第 0、第 2、第 4 等索引位置）。请记住，几乎所有编程语言都使用基于 0 的索引，因此位于第 0 索引位置的段落元素表示第一个段落，位于第 2 索引位置的段落元素表示第三个段落，并且 `highlight1` 样式将应用于它们。

`eq(1)` 选择器会选择位于第一个索引位置的 `<p>` 元素，因此 `highlight2` 样式将应用于第二个段落元素。

在这段代码中，你会找到文档中所有位于偶数索引位置的 `<p>` 元素（即第 0、第 2、第 4 等索引位置的 `<p>` 元素）。并且 `highlight1` 类会应用于所有这些 `<p>` 元素。

**注意：** 无需迭代即可将类添加到所有偶数索引的 `<p>` 元素，因为 jQuery 在其中使用了隐式迭代。

运行此 HTML 文件后，你会看到 CSS 样式 `highlight1` 应用于索引位置为 0 和 2 的段落元素，使文本以斜体显示并带有绿色背景色。同时，CSS 样式 `highlight2` 应用于索引位置为 1 的段落元素，使其文本以粗体显示并带有红色背景色，如图 1-2 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig2_HTML.jpg](img/192218_2_En_1_Fig2_HTML.jpg)

**图 1-2** 不同的样式分别应用于偶数索引位置的 `<p>` 元素和第一个索引位置的 `<p>` 元素

## 1.8 1-5. 统计特定类的段落数量并对其应用样式

### 问题

你在网页中有一些段落，想要统计被分配了特定类的段落数量，并对其应用一个 CSS 样式类。

### 解决方案

考虑以下包含一个一级标题元素和几个段落的 HTML 文件，这些段落被分配了某个类以进行区分：

`countprg.html`

```html
<html>
<body>
<h1>jQuery 示例</h1>
<p class="info">欢迎访问我们的网站</p>
<p>我们以非常合理的价格经营电子产品，如手机、笔记本电脑、洗衣机</p>
<p class="info">我们也提供送货上门服务</p>
<p>最好的产品和非常合理的价格</p>
</body>
</html>
```

在上述代码中可以看到，文本消息**欢迎访问我们的网站**显示在一级标题中。使用了三个段落元素来显示特定文本。第一个和第三个段落元素被分配了 `info` 类。

以下是包含你想应用于所选段落的样式规则的 CSS 文件：

`countprgstyle.css`

```css
.highlight1{
font-style: italic;
background-color: #0f0;
}
```

CSS 文件包含了名为 `highlight1` 的样式，该样式包含使文本以斜体显示并将其背景色设置为绿色的代码。

`countprgjq.js`

```javascript
$(document).ready(function() {
alert($('p').filter('.info').length+" 个段落匹配给定类");
$('p').filter('.info').addClass('highlight1');
})
```

### 工作原理

`alert()` 方法会显示一个带有指定消息的对话框。该对话框有一个“确定”按钮，在用户单击“确定”按钮之前，显示消息的对话框会一直存在。换句话说，警报对话框会将焦点从当前窗口移开，迫使查看者阅读消息。`alert` 方法会显示一个对话框，其中显示具有 `info` 类的段落元素的数量。

`.filter()` 方法会遍历匹配的元素集合（即遍历所有 `<p>` 元素），并筛选出具有 `info` 类的元素。也就是说，所有具有 `info` 类的 `<p>` 元素都会被选中并返回，以便能够对其应用 `highlight1` 样式。所有不具有 `info` 类的 `<p>` 元素都会被过滤掉（即从匹配集合中移除）。

警报对话框将出现，显示匹配 `info` 类的段落数量（见图 1-3 (a)）。警报对话框会显示计数 2，并且 CSS 样式 `highlight1` 将应用于具有 `info` 类的段落（即第一个和第三个段落的文本将变为斜体，其背景色将变为绿色）。见图 1-3(b)。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig3_HTML.jpg](img/192218_2_En_1_Fig3_HTML.jpg)

**图 1-3** (a) 显示具有特定样式的 `<p>` 元素数量的警报对话框 (b) 应用于属于 `info` 类的 `<p>` 元素的样式

## 1.9 1-6. 返回到先前的选择

### 问题

你已经使用选择器选择了某个 DOM，现在想要返回到之前的 DOM 以执行某些任务。

### 解决方案

以下是包含一个一级标题元素和几个段落的 HTML 文件：

**Returnpriorpage.html**

```html
<html>
<body>
<h1>jQuery 示例</h1>
<p class="info">欢迎访问我们的网站</p>
<p>我们以非常合理的价格经营电子产品，如手机、笔记本电脑、洗衣机</p>
<p class="info">我们也提供送货上门服务</p>
<p>最好的产品和非常合理的价格。点击了解详情</p>
</body>
</html>
```

在上述代码中可以看到，一级标题元素用于显示文本“欢迎访问我们的网站”。通过三个段落元素显示了特定文本。为了在 jQuery 代码中具体访问它们，第一个和第三个段落被分配了 `info` 类。

以下是包含你想应用于所选段落的样式的 CSS 文件：

**Returnpriorstyle.css**

```css
.highlight1{
font-style: italic;
background-color: #0f0;
}
```

`highlight1` 样式包含使文本以斜体显示并将其背景色设置为绿色的代码。

以下是用以区分所需段落并对其应用 CSS 样式的 jQuery 代码：

**Returnpriorjq.js**

```javascript
$(document).ready(function() {
$('p').filter('.info').addClass('highlight1');
})
```

### 工作原理

具有 `info` 类的段落元素被过滤出来（即被选中），并且 CSS 样式 `highlight1` 被应用于它们，使它们的文本以斜体显示并带有绿色背景色，如图 1-4 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig4_HTML.jpg](img/192218_2_En_1_Fig4_HTML.jpg)

**图 1-4** 将 `highlight1` 的 CSS 样式应用于具有 `info` 类的 `<p>` 元素

如果你添加 `end()` 方法，控制权将返回到之前的 DOM（即返回到所有三个段落元素）：

```javascript
$(document).ready(function() {
$('p').filter('.info').end().addClass('highlight1');
})
```

因此，CSS 样式 `highlight1` 将应用于所有三个段落元素，如图 1-5 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig5_HTML.jpg](img/192218_2_En_1_Fig5_HTML.jpg)

**图 1-5** 将 `highlight1` 的 CSS 样式应用于全部三个 `<p>` 元素

你可以在 jQuery 代码中应用 `filter()` 和 `find()` 方法来更精确地选择段落：

```javascript
$(document).ready(function() {
$('p').filter('.info').find('a').addClass('highlight1');
})
```

具有 `info` 类的段落元素会被筛选出来（选中），然后从中搜索 `<a>` 元素（超链接），如果找到该超链接，则对其应用 CSS 样式 `highlight1`。最终，只有超链接文本会以斜体显示并带有绿色背景（如图 1-6 所示）。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig6_HTML.jpg](img/192218_2_En_1_Fig6_HTML.jpg)

**图 1-6** 应用于超链接的 `highlight1` 的 CSS 样式

**注意** 你可以应用多个 `end()` 方法来返回之前选中的更多 DOM。

## 1.10 1-7. 移除 DOM 以及前置和追加元素

### 问题

在本节中，你将学习如何移除不需要的 DOM，以及如何在网页的所需位置前置和追加所需元素。

### 解决方案

以下是包含一级标题元素和三个段落的 HTML 文件：

**removingdom.html**

```html
<html>
<body>
<h1>JQuery Examples</h1>
<p>欢迎来到我们的网站</p>
<p>我们以非常合理的价格销售手机、笔记本电脑、洗衣机等电子产品</p>
<p>我们还提供送货上门服务</p>
<p>最好的产品和最合理的价格</p>
</body>
</html>
```

你可以看到，在上述代码中，文本“欢迎来到我们的网站”以一级标题形式出现。三个段落元素用于显示特定文本。

**removingdomjq.js**

```javascript
$(document).ready(function() {
$('H1').remove();
$('p:eq(0)').prepend('<img src="a1.jpg"><br>');
$('p:eq(2)').remove();
$('p:eq(1)').append('<p>节日优惠开始</p>');
})
```

在上述 jQuery 代码中，使用了几个方法：`remove()`、`prepend()` 和 `append()`。让我们看看这三个方法。

### `remove()`

`remove()` 方法从 DOM 中移除匹配的元素。它不仅删除指定的元素，还会删除其内部的所有元素。换句话说，匹配元素的所有子元素也会被删除。

**语法**

```javascript
$(selector).remove(selector)
```

其中参数 `selector` 表示要移除的一个或多个元素。如果要移除多个元素，这些元素需要用逗号（,）分隔。

### `prepend()`

`prepend()` 方法用于在所选元素的开头插入指定内容。

**语法**

```javascript
$(selector).prepend(content_to_be_inserted)
```

其中 `selector` 用于选择要插入内容的元素，`content_to_be_inserted` 参数是将通过选择器选中的 DOM 之前添加的内容。

### `append()`

`append()` 方法在所选元素的末尾插入指定内容。

**语法**

```javascript
$(selector).append(content_to_append)
```

其中 `selector` 用于选择要追加内容的 DOM，`content_to_append` 是在所选 DOM 末尾添加的内容。

### 工作原理

一级标题元素会从网页中移除。在索引位置 0 的段落元素（即第一个段落）之前，添加一个名为 `a1.jpg` 的图像。随后插入一个换行符，并将索引位置 2 的段落元素（即第三个段落）从网页中移除。此外，在索引位置 1 的段落元素（即第二个段落）之后，添加一个包含文本“节日优惠开始”的段落元素。运行程序后，你会得到如图 1-7 所示的输出。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig7_HTML.jpg](img/192218_2_En_1_Fig7_HTML.jpg)

**图 1-7** 移除 `H1`、前置图像、移除索引位置 2 的 `<p>` 元素并追加文本后的输出

## 1.11 1-8. 应用链式调用为选中的列表元素设置样式

### 问题

你有一个包含若干列表项的无序列表，并希望使用链式调用对特定列表项应用特定样式。

### 解决方案

jQuery 中的链式调用使你能够通过一条语句对同一个元素运行多个 jQuery 方法。链式调用中使用的多个 jQuery 方法将依次在所选元素上执行。进行链式调用时，你只需在前一个操作后添加另一个 jQuery 动作。

以下是一个显示无序列表的 HTML 文件：

**chaining.html**

```html
<html>
<body>
<ul>
<li>列表项 1</li>
<li>列表项 2</li>
<li>列表项 3</li>
<li>列表项 4</li>
</ul>
</body>
</html>
```

```
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.0/jquery.min.js"></script>
<script src="chainingjq.js"></script>
<link rel="stylesheet" type="text/css" href="chainingstyle.css">
</head>
<body>
<ul id="ElectronicsProducts">
<li>Cameras</li>
<li>Cell Phones</li>
<li>Laptops</li>
</ul>
</body>
</html>
```

你可以在上述代码中看到，创建了一个 ID 为 `ElectronicsProducts` 的无序列表，其中包含三个列表项：`Cameras`、`Cell Phones` 和 `Laptops`。

为了对选定的列表项应用样式，CSS 文件中编写了以下样式规则：

**chainingstyle.css**

```css
.highlight1{
font-style: italic;
background-color: #0f0;
}
.highlight2{
font-style: bold;
background-color: #f00;
}
```

样式表包含两个样式，分别命名为 `highlight1` 和 `highlight2`。`highlight1` 样式包含将文本转换为斜体并将其背景颜色更改为绿色的代码。类似地，`highlight2` 类包含将文本转换为粗体并将其背景颜色更改为红色的代码。

为了利用链式调用方法将不同的样式应用于无序列表的不同列表项，编写了以下 jQuery 代码：

**chainingjq.js**

```js
$(document).ready(function() {
$('li:contains(Cell Phones)').parent().find('li:eq(0)')
.addClass('highlight1').end().find('li:eq(2)')
.addClass('highlight2');
});
```

在上述 jQuery 代码中，使用了 `find()` 方法，因此让我们看一下这个方法。

### `find()`

`find()` 方法用于查找所选元素的所有后代元素。该方法会扫描所有元素，直到 DOM 中所选元素的最后一个叶子节点。以下是使用 `find()` 方法的两种方式：

**语法：**

```
$(selector).find()
```

其中 `selector` 是待查找其所有后代元素的元素。该函数返回所有找到的后代元素。

**语法：**

```
selector.find( selector )
```

其中 `find` 方法左侧的 `selector` 用于选择需要扫描其后代元素的元素，而作为参数传递给 `find` 方法的 `selector` 用于从找到的后代元素中选择元素。

### 工作原理

会搜索所有列表项，查看其中是否包含字符串 `Cell Phones`。如果找到该列表项，则选择其父元素。`Cell Phones` 文本位于第二个列表项中，而 `<li>` 元素的父元素是 `<ul>` 元素，因此会选中一个无序列表元素，然后从其后代元素中，会选择索引位置为 0 的列表项元素（即第一个列表项）（也就是选择文本为 `Cameras` 的列表项，并应用样式 `highlight1`）。当调用 `end()` 方法时，控制权将返回到父元素（即无序列表元素）。再次从无序列表的后代元素中，选择索引位置为 2 的列表项元素（即第三个列表项）（文本为 `Laptops`），并对其应用样式 `highlight2`（如图 1-8 所示）。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig8_HTML.jpg](img/192218_2_En_1_Fig8_HTML.jpg)

图 1-8：在索引位置 0 的列表项应用了 `highlight1` 样式，在索引位置 2 的列表项应用了 `highlight2` 样式

## 1.12 1-9. 使用 `for` 循环显示无序列表的元素

### 问题

你有一个包含若干个列表项的无序列表。你想使用 `for` 循环显示无序列表的所有列表项。

### 解决方案

以下 HTML 程序包含一个包含几个列表项的无序列表。

**fordisplay.html**

```html
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.0/jquery.min.js"></script>
</head>
<body>
<ul>
<li>Cameras</li>
<li>Cell Phones</li>
<li>Laptops</li>
</ul>
</body>
</html>
```

在以上代码中，可以看到创建了一个无序列表，其 `id` 为 `ElectronicsProducts`，包含三个列表项：`Cameras`、`Cell Phones` 和 `Laptops`。该 `id` 被分配给无序列表，以便在 jQuery 代码中精确访问它。以下是用于访问该无序列表的列表项并显示它们的 jQuery 代码：

**`fordisplayjq.js`**

```js
$(document).ready(function() {
var $nodes = $('#ElectronicsProducts').children();
alert('Number of nodes is '+$nodes.length);
var txt="";
for (var i = 0; i < $nodes.length; i++){
txt+=$('#ElectronicsProducts').find('li:eq('+i+')').text()+" ";
}
alert("Items in the unordered lists are "+txt);
});
```

在上述 jQuery 代码中，使用了 `children()` 方法，因此我们首先来看看这个方法。

### `children()`

`children()` 方法查找所选元素的所有子元素并返回它们。该方法遍历所有子元素，直到所选元素的叶子元素，并返回所有子元素。

### 语法

```js
$(selector).children()
```

其中 `selector` 是需要返回其子元素的元素。

### 工作原理

所有 `id` 为 `ElectronicsProducts` 的元素的子节点都会被访问并返回给 `nodes` 变量。该无序列表的 `id` 为 `ElectronicsProducts`，因此它的三个列表项将被赋值给 `nodes` 变量。由于存在多个列表项，`nodes` 将成为一个包含这三个列表项的数组。将显示一个警告对话框，显示子节点的数量（即列表项的数量），因此对话框中会显示 3（见图 1-9(a)）。

初始化一个字符串变量，并设置一个 `for` 循环，从索引值 0 开始执行，直到小于 `nodes` 数组长度的值。也就是说，`for` 循环将在其变量 `i` 的值从 0 到 2 的范围内运行。使用从第 0 个值到第 2 个值的 `for` 循环，访问索引位置 0 到 2 的列表项，并将其文本拼接到字符串变量 `txt` 中。前三个列表项的文本（即 `Cameras`、`Cell Phones` 和 `Laptops`）被赋值给 `txt` 变量。最后，通过一个警告对话框显示这三个列表项的文本（见图 1-9(b)）。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig9_HTML.jpg](img/192218_2_En_1_Fig9_HTML.jpg)

**图 1-9** (a) 显示节点数量的警告对话框 (b) 显示所有列表项文本的警告对话框

## 1.13 1-10. 替换一个 DOM 元素

### 问题

你有一个 HTML 文件中的段落元素，想要将其替换为一个无序列表。

### 解决方案

以下 HTML 程序包含三个带有特定文本的段落元素。为了区分这些段落，为它们分配了唯一的类。

**`replacedom.html`**
```

```markdown
## 1.13 1-10. 替换元素

### 问题

你有一个 HTML 页面，其中包含一些段落元素，希望将其中一个段落替换为无序列表。

### 解决方案

以下 HTML 文件包含三个段落元素：

```html
<!doctype html>
<html>
<head>
<title>JQuery Examples</title>
</head>
<body>
<p class="features">We deal with electronic products like mobile phones, laptops, washing machine at very reasonable prices</p>
<p class="info">We do provide home delivery also</p>
<p class="features">Best products and very reasonable prices</p>
</body>
</html>
```

在上述 HTML 代码中，可以看到通过三个段落元素显示了一些文本。第一个和第三个段落元素被分配了类 `features`，第二个段落元素被分配了类 `info`。以下是用于将段落元素替换为无序列表的 jQuery 代码：

`replacedomjq.js`

```js
$(document).ready(function() {
$( "p.info" ).replaceWith( "We provide: Free Home Delivery Fast Delivery with Charges" );
});
```

在上述 jQuery 代码中，使用了一个名为 `replaceWith()` 的方法，因此我们来看看这个方法。

### `replaceWith(new_content)`

该方法将所选元素集合中的每个元素替换为所需的新内容。参数 `new_content` 可以是 HTML 字符串、DOM 元素、数组或 jQuery 对象。请记住，所选元素的内容将被移除，而 `new_content` 将粘贴到其位置。

### 工作原理

第二个段落（即带有 `info` 类的段落）被替换为一个无序列表，该列表由文本“We provide”和两个列表项“Free Home Delivery”及“Fast Delivery with Charges”组成。因此，第一个和第三个段落之间会出现一个无序列表，如图 1-10 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig10_HTML.jpg](img/192218_2_En_1_Fig10_HTML.jpg)

图 1-10

`<p>` 元素被替换为无序列表

## 1.14 1-11. 替换文本与 HTML

### 问题

你有一个标题元素和一个段落元素，希望替换标题元素的文本，并为段落元素指定 HTML 代码。

### 解决方案

以下 HTML 文件包含一个标题元素和一个段落元素：

`Replacehtmltextpage.html`

```html
JQuery 示例

欢迎来到我们的网站 
 我们以非常合理的价格提供电子产品，如手机、笔记本电脑、洗衣机
```

在上述代码中，可以看到一条文本消息 **欢迎来到我们的网站** 通过一级标题显示。标题下方是一个显示某些文本的段落元素。用于替换一级标题元素的文本并为段落元素设置 HTML 的 jQuery 代码如下：

`Replacehtmltextjq.js`

```js
$(document).ready(function() {
$("h1").text("欢迎了解最新创新");
$("p").html("最新笔记本电脑、相机、手机，价格诱人，现已上市");
})
```

### 工作原理

一级标题的文本被替换为“欢迎了解最新创新”。段落元素的文本被替换为 HTML 代码 `<b> 最新笔记本电脑、相机、手机，价格诱人，现已上市 </b>`。该文本将以粗体显示，并替换原始段落文本，如图 1-11 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig11_HTML.jpg](img/192218_2_En_1_Fig11_HTML.jpg)

图 1-11

H1 和 `<p>` 元素的文本已被替换

## 1.15 1-12. 克隆 DOM

### 问题

你有一个 HTML 元素，希望复制它。更准确地说，你希望复制一个段落元素并将其粘贴到所需位置。

### 解决方案

以下是一个 HTML 程序，包含若干显示特定文本的段落元素：

`cloningdom.html`

```html
我们以非常合理的价格提供电子产品，如手机、笔记本电脑、洗衣机 
 我们也提供送货上门服务 
 最佳产品和非常合理的价格
```

在上述代码中，可以看到某些文本通过三个段落元素显示。为了通过 jQuery 代码访问它们，第二个和第三个段落分别被分配了 `info` 和 `features` 类。用于复制段落元素并将其粘贴到另一个段落之后的 jQuery 代码如下：

`cloningdomjq.js`

```js
$(document).ready(function() {
$( "p.info" ).clone().appendTo("p.features");
});
```

### 工作原理

`clone()` 方法会复制选定的元素及其子元素。顾名思义，该方法会创建元素（包括文本和属性）的精确副本。

选定带有 `info` 类的段落元素，创建其克隆（即副本），然后将该克隆添加到带有 `features` 类的段落元素的末尾，如图 1-12 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig12_HTML.jpg](img/192218_2_En_1_Fig12_HTML.jpg)

图 1-12

创建了 `<p>` 元素（类为 `info`）的克隆，并将其追加到 `<p>` 元素（类为 `features`）中

### 注意

使用 `.clone()` 方法时，你可以在插入之前修改克隆的元素或其外观。

让我们对正在克隆的段落元素应用样式。为此，请将脚本行替换为以下 jQuery 脚本文件：

`cloningdombjq.js`

```js
$(document).ready(function() {
$( "p.info" ).clone().appendTo("p.features").addClass('highlight1');
});
```

可以看到，选择了带有 `info` 类的段落元素，并创建了它的副本。随后，该副本被添加到带有 `features` 类的段落元素的末尾。对于这个克隆的段落元素，应用了 `highlight1` 的 CSS 类。

为了将样式应用到克隆的段落，添加以下语句，以便在 HTML 文件的 `<head>` 元素中引入 CSS 文件：

```html
<link rel="stylesheet" type="text/css" href="cloningdomstyle.css">
```

其中 `cloningdomstyle.css` 包含以下 CSS 样式：

```css
.highlight1{
font-style: italic;
background-color: #0f0;
}
.highlight2{
font-style: bold;
background-color: #f00;
}
```

该 CSS 文件包含两个 CSS 类：`highlight1` 和 `highlight2`。你将在 jQuery 代码中使用 `highlight1` 样式。CSS 样式 `highlight1` 包含的代码可以将文本转换为斜体显示，并将其背景颜色更改为绿色。运行程序后，你可以看到克隆的段落（即在其被添加到末尾之前的第二个图表）首先被应用了 `highlight1` 的 CSS 样式，如图 1-13 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig13_HTML.jpg](img/192218_2_En_1_Fig13_HTML.jpg)

图 1-13

创建了 `<p>` 元素的副本，并在对其应用 `highlight1` 样式后进行了追加

## 1.16 1-13. 显示兄弟元素

### 问题

你有一些 HTML 元素相互嵌套，并且你想要显示或找出特定 HTML 元素的兄弟元素。

### 解决方案

以下 HTML 程序包含一个 `<div>` 元素以及嵌套在其中的若干其他 HTML 元素：

`Siblingpage.html`
```

# 1.17 1-14. 设置和获取属性

## 问题

你希望动态设置和获取 HTML 元素的属性。在本节中，你将学习如何访问超链接的属性值，以及如何设置或更改其属性值。

## 解决方案

以下 HTML 文件定义了两个带有特定文本的段落元素。第二个段落被分配了 `info` 类，随后定义了一个超链接，如下所示：

`Getsetattribpage.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>jQuery 示例</title>
    <script src="jquery.js"></script>
</head>
<body>
<p>我们也提供送货上门服务</p>
<p class="info">优质产品和非常合理的价格。</p>
<a href="http://bmharwani.com">点击查看详情</a>
</body>
</html>
```

用于获取和设置 HTML 元素属性值的方法是 `attr()`，现在我们来看一下 `attr()` 方法。

## `attr( )`

`attr()` 方法用于获取和设置 HTML 元素的属性值。当向 `.attr()` 函数传递单个参数时，它会返回所选元素上传递的属性值。

**语法：**

```javascript
$([selector]).attr([attribute name]);
```

为了给某个元素赋值，你需要在属性名之后提供属性值。

**语法：**

```javascript
attr(attributeName, attributeValue)
```

**示例：**

```javascript
$('a').attr('title', '点击查看详情');
```

`title` 属性有助于为 HTML 元素分配文本，当鼠标悬停在该元素上时会显示该文本。为了设置和获取超链接的属性值，你需要编写以下 jQuery 代码：

`Getsetattribjq.js`

```javascript
$(document).ready(function() {
    alert($('a').attr('href'));
    $('a').attr('title', '点击访问 bmharwani.com');
    $('a').attr('href','http://jquery.com');
    alert($('a').attr('href'));
})
```

## 工作原理

超链接的属性值将通过一个警告对话框显示。因为超链接最初指向 `http://bmharwani.com`，所以这个 URL 将显示在警告对话框中（参见图 1-16(a)）。超链接的标题被设置为“点击访问 bmharwani.com”，因此，当鼠标指向该超链接时，将显示该标题（参见图 1-16(c)）。超链接被设置为指向 `http://jquery.com`。超链接的 `href` 属性通过一个警告对话框显示（即，超链接指向的 URL 通过警告对话框显示）。参见图 1-16(b)。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig16_HTML.jpg](img/192218_2_En_1_Fig16_HTML.jpg)

**图 1-16** (a) 显示超链接指向 URL 的警告对话框 (b) 显示超链接 `href` 属性的警告对话框 (c) 鼠标指向超链接时显示的超链接标题

---

# 1.18 1-15. 统计 DOM 中的节点数并显示其文本

## 问题

你希望通过 jQuery 访问 DOM 及其节点。

## 解决方案

在 DOM 中，网页以树状结构表示，包含一个根节点（父节点）和多个分支（子节点），其中每个 HTML 元素都以节点的形式表示。借助 jQuery，可以根据需要访问和操作这些节点。让我们看看以下 HTML 页面：

`countnodes.html`

```html
<!DOCTYPE html>
<html>
<head>
    <title>jQuery 示例</title>
    <script src="jquery.js"></script>
    <script src="countnodesjq.js"></script>
</head>
<body>
<div id="root">
    <div>大吉岭</div>
    <div>阿萨姆</div>
    <div>喀拉拉邦</div>
</div>
</body>
</html>
```

你可以看到，前面的 HTML 文件包含了用于加载 jQuery 库以及包含 jQuery 代码的 JavaScript 文件（`countnodesjq.js`）的 `<script>` 标签。该 HTML 文件包含一个 `id="root"` 的 `div` 元素。这个 `div` 元素内的所有元素都是子元素（即，`id="root"` 的 `div` 是它内部描述的所有 `div` 元素的父元素）。为了统计 DOM 节点数并显示其文本，请编写以下 jQuery 代码：

`countnodesjq.js`

```html
<!DOCTYPE html>
<html>
<head>
    <title>JQuery 示例</title>
</head>
<body>
    <div>
        <p>电子产品</p>
        <ul>
            <li>相机</li>
            <li>手机</li>
            <li>笔记本电脑</li>
        </ul>
        <h1>零食</h1>
        <ul>
            <li>披萨</li>
            <li>汉堡</li>
        </ul>
    </div>
</body>
</html>
```

在上述 HTML 程序中，可以看到创建了一个 `<div>` 元素。在这个 `<div>` 元素内部，有一个 `<p>` 元素、一个 `<ul>` 元素、一个 `<h1>` 元素以及另一个 `<ul>` 元素。这两个 `<ul>` 元素各自包含其对应的 `<li>` 元素。为了将样式应用到所需 HTML 元素的特定兄弟元素，需要在 CSS 文件中定义某些样式规则，如下所示：

`Siblingstyle.css`

```css
.highlight{
font-style: italic;
background-color: #0f0;
}
```

可以看到，该 CSS 文件包含一个名为 `highlight` 的样式，它可以将文本转换为斜体模式，并将其背景颜色更改为绿色。以下是用于显示 `<div>` 元素兄弟元素的 jQuery 代码：

`Siblingjq.js`

```javascript
$(document).ready(function() {
$('div').siblings();
})
```

## 工作原理

将显示 `<div>` 元素的兄弟元素（即段落元素、包含三个列表项的无序列表、一级标题元素以及包含两个列表项的另一个无序列表），如图 1-14 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig14_HTML.jpg](img/192218_2_En_1_Fig14_HTML.jpg)

**图 1-14**   显示了 `<div>` 元素的两个兄弟元素

为了仅将 `highlight` 样式应用到 `<div>` 元素的特定兄弟元素（即仅应用到无序列表），修改 jQuery 代码如下所示：

```javascript
$(document).ready(function() {
$('p').siblings('ul').addClass('highlight');
})
```

在 `<div>` 元素的所有兄弟元素中（即 `<p>`, `<ul>`, `<h1>` 和 `<ul>` 元素），选择了 `<ul>` 元素，并将 `highlight` 样式应用到这两个无序列表元素，从而将列表项的文本转换为斜体模式，并将其背景颜色更改为绿色（见图 1-15）。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig15_HTML.jpg](img/192218_2_En_1_Fig15_HTML.jpg)

**图 1-15**   将 `highlight` 样式应用到兄弟无序列表元素

```markdown
## 工作原理

`id="root"` 的 div 的所有子元素都被访问并赋值给变量 `$nodes`。你使用第一个 `alert` 语句显示子节点集合的长度（参见图 1-17(a)）。之后，借助 `each()` 方法，你逐个访问存储在 `$nodes` 中的所有元素。你使用 `text()` 方法访问并将元素的文本拼接到字符串变量 `txt` 中。最后，所有子元素的文本通过另一个 `alert()` 方法显示出来，如图 1-17(b) 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig17_HTML.jpg](img/192218_2_En_1_Fig17_HTML.jpg)

**图 1-17** (a) 通过警告对话框显示的节点数量 (b) 显示的 HTML 元素的文本内容

让我们逐一看看前面 jQuery 代码中使用的方法。

### `each()`

`each()` 是一种用于遍历包装集合（选定元素）中每个元素的方法。它包含一个迭代器函数，你可以在其中编写应用于集合中每个单独元素的代码。

### `text()`

`text()` 是 jQuery 对象的一个方法，用于访问所选元素的文本内容。所选元素的文本内容会被合并并以字符串形式返回。要查看段落元素的文本内容，你可以编写以下 jQuery 代码：

```javascript
alert($('p').text());
```

假设段落元素如下例所示：

```html
<p>样式使格式化工作更简单、更高效。为了给网站提供有吸引力的外观，样式被广泛使用。
<span>jQuery 是一个强大的 JavaScript 库，它允许我们向网站添加动态元素。</span>它不仅易于学习，而且易于实现。<br>
<a href="a1.htm"> jQuery 选择器</a> 用于选择我们想要应用样式的文档区域 </p>
```

上面的 jQuery 代码将显示如图 1-18 所示的输出。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig18_HTML.jpg](img/192218_2_En_1_Fig18_HTML.jpg)

**图 1-18** HTML 文件段落元素的文本内容

你可以通过以下语句查看段落元素子元素的文本内容：

```javascript
$(document).ready(function() {
    alert($('p').children().text());
});
```

### `parent()`

`parent()` 方法是一种树遍历方法，用于查找每个选定元素的直接父元素，并返回一个新的 jQuery 对象。此方法仅在 DOM 树中向上遍历一级。要获取 span 元素父元素的文本内容，你可以使用以下 jQuery 代码：

```javascript
alert($('span').parent().text());
```

---

## 1.19 1-16. 获取元素的 HTML

### 问题

你希望查看所选元素的 HTML 代码。

### 解决方案

首先，假设 HTML 文件包含以下段落元素：

**obtainhtml.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>jQuery 示例</title>
    <script src="jquery.js"></script>
</head>
<body>
<p>样式使格式化工作更简单、更高效。为了给网站提供有吸引力的外观，样式被广泛使用。
<span>jQuery 是一个强大的 JavaScript 库，它允许我们向网站添加动态元素。</span>它不仅易于学习，而且易于实现。<br>
<a href="a1.htm"> jQuery 选择器</a> 用于选择我们想要应用样式的文档区域 </p>
</body>
</html>
```

用于显示段落元素 HTML 代码的 jQuery 代码如下所示：

**obtainhtmljq.js**

```javascript
$(document).ready(function() {
    alert($('p').html());
});
```

### 工作原理

首先访问段落元素的内容，并借助 `html()` 方法将其 HTML 代码显示出来。`html()` 方法会获取所选元素中第一个元素的 HTML 内容，并以字符串形式返回。`html()` 与 `text()` 的区别在于：`text()` 方法既可应用于 XML 文档也可用于 HTML 文档，而 `html()` 只能用于 HTML 文档。另一个区别是，`html()` 方法会同时显示标签和文本。

你将得到的输出如图 1-19 所示。可以看到，输出结果中包含了标签和文本。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig19_HTML.jpg](img/192218_2_En_1_Fig19_HTML.jpg)

**图 1-19** HTML 文件中段落元素的 HTML 内容

要获取 span 元素的 HTML 内容，请使用以下语句：

```javascript
alert($('span').html());
```

要获取 span 元素父元素的 HTML 内容，请使用以下 jQuery 代码：

```javascript
alert($('span').parent().html());
```
```