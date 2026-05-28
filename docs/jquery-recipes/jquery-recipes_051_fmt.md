# `Initialcapjq.js`

```
$(document).ready(function() {
$('span.cap').addClass('initialcap');
});
```

## 工作原理

您可以在 HTML 中看到，为了区分段落首字符与正文其余部分，它被包含在一个 `span` 标签中，并分配了一个 `cap` 类。随后，通过 jQuery 代码向该 `cap` 类应用样式规则。您可以看到，首字符的字体大小被设置为默认字体（即段落其余部分）大小的两倍，如图 12-4 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig4_HTML.jpg](img/192218_2_En_12_Fig4_HTML.jpg)

图 12-4 段落首字符被设置为首字母大写

您还可以更改首字符的前景色和背景色，如下面的样式规则所示。

`Styleinitialcap.css`

```
.initialcap{
    font-size:2em;
    background-color:black;
    color:white;
}
```

## 12.5 移除标题与段落之间的间距

### 问题
当你对任何段落应用标题时，标题和段落之间会出现间距。你想要移除这个间距。

### 解决方案
以下是标题和段落的 HTML。

`Removinggap.html`

```
Formatting Makes Attractive
Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. Styles can be written within HTML document or can be attached externally. External styles are considered better
```

以下是用于移除段落与标题之间间距的样式规则。

`Styleremovinggap.css`

```
.heading{
    margin:0;
    padding:0;
}
p{
    margin:0;
    padding:0;
}
```

以下是用于将样式应用到 `h3` 元素的 jQuery 代码。

`Removinggapjq.js`

```
$(document).ready(function() {
    $('h3').addClass('heading');
});
```

### 工作原理
未应用任何 jQuery 代码时 HTML 的原始输出如图 12-5 所示。您可以看到标题和段落之间存在较大的间距。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig5_HTML.jpg](img/192218_2_En_12_Fig5_HTML.jpg)

图 12-5 段落和标题及其之间常见的间距

在此样式表中，一个标题类选择器（`.heading`）被应用于 `h3` 元素，一个 `p{}` 类型选择器被直接应用于段落元素。

在将样式应用于段落和标题后，您会发现它们之间的间距被移除了，如图 12-6 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig6_HTML.jpg](img/192218_2_En_12_Fig6_HTML.jpg)

图 12-6 段落与标题之间的常见间距被移除

## 12.6 对标题文本应用样式

### 问题
你想要对文本的标题应用样式。

### 解决方案
你使用配方 12-4 中相同的 HTML，其中包含一个段落和一个标题。为了突出显示标题，你首先需要移除标题和段落之间的常见间距。然后，将其设为斜体并为其添加边框。你在样式表中编写如下样式规则。

`Stylestoheading.css`

```
.heading{
    margin:0;
    padding:0;
    font-style: italic;
    border-top:5px solid black;
    border-bottom:5px solid black;
}
p{
    margin:0;
    padding:0;
}
```

让我们通过以下 jQuery 代码将样式应用于 `h3` 元素。

`Stylestoheadingjq.js`

```
$(document).ready(function() {
    $('h3').addClass('heading');
});
```

### 工作原理
样式规则中的 `margin` 和 `padding` 属性移除了标题与段落之间的常见间距，而 `font-style` 使标题呈现为斜体。`border` 属性为标题添加了顶部和底部边框。

应用样式后的段落标题如图 12-7 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig7_HTML.jpg](img/192218_2_En_12_Fig7_HTML.jpg)

图 12-7 带有样式化标题的段落

## 12.7 缩进多个段落的首行

### 问题
你想要缩进文档中段落的第一行。

### 解决方案
我们编写一些包含几个段落的 HTML，如下所示。

`Indentingfirstline.html`

```
Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used . Styles can be written within HTML document or can be attached externally. External styles are considered better
jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too.
jQuery Selectors are used for selecting the area of the document where we want to apply styles. JQuery has the power of handling events also meaning we can apply styles when a particular action takes place
```

该 HTML 显示了三个没有任何缩进的段落。要为段落的第一行应用缩进，你需要使用 `text-indent` 属性。以下是样式表中的样式规则。

`Styleindentfirstline.css`

```
.firstindent{
    text-indent:10%;
}
```

以下是用于将 `firstindent` 类应用于 HTML 文件中所有段落元素的 jQuery 代码。

`Indentingfirstlinejq.js`

```
$(document).ready(function() {
    $('p').addClass('firstindent');
});
```

### 工作原理
应用样式后，HTML 文件的段落将具有缩进的首行，如图 12-8 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig8_HTML.jpg](img/192218_2_En_12_Fig8_HTML.jpg)

图 12-8 首行缩进的段落

## 12.8 创建悬挂缩进的段落

### 问题
你希望文档中段落的第一行具有悬挂缩进。

### 解决方案
在本配方中，你使用与配方 12-6 中相同的 HTML。该 HTML 有三个段落元素。
你使用 `text-indent` 和 `margin-left` 属性来创建悬挂缩进。以下是样式规则。

`Stylehangingindent.css`

```
.hangingindent{
    text-indent:-10%;
    margin-left:10%;
}
```

以下是用于将悬挂缩进样式规则应用于段落的 jQuery 代码。

`Hangingindentjq.js`

```
$(document).ready(function() {
    $('p').addClass('hangingindent');
});
```

### 工作原理
通过将`margin-left`属性设置为`10%`，你将段落相对于浏览器窗口左侧偏移了浏览器窗口宽度的10%（即，整个段落向右移动了浏览器窗口宽度的10%）。通过将`text-indent`的值设为`-10%`，你使段落的第一行向左移动了相当于浏览器窗口宽度10%的距离，从而产生了悬挂缩进的效果。
应用样式后，每个段落的第一行都具有悬挂缩进，如图12-9所示。
![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig9_HTML.jpg](img/192218_2_En_12_Fig9_HTML.jpg)
**图 12-9** 首行悬挂缩进的段落

## 12.9 创建带边框的拉引引用
### 问题
在一大段文本中间，你想要突出显示某些文本来吸引访问者的注意。也就是说，你需要创建一个带边框的拉引引用。
### 解决方案
我们编写一些包含三个段落的HTML，其中你想要突出显示的段落通过分配一个`feature`类名与其他段落区分开来。以下是HTML。
`Pullquote.html`
```