# 样式规则

样式规则将 `color` 和 `font-style` 属性应用于具有 `intro` id 的列表项。您可以看到只有部分列表被高亮显示，如图 12-16 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig16_HTML.jpg](img/192218_2_En_12_Fig16_HTML.jpg)

**图 12-16** 将样式属性应用于具有 `intro` id 的列表项

## 将样式应用于使用子选择器选中的列表项

符号 `>` 是一个子组合器，用于查找作为具有指定 id（或类）的元素的子元素的每个列表项，并应用给定的样式规则。为了理解子选择器的工作原理，让我们将一个名为 `drink` 的 id 分配给一个无序列表，如下面的 HTML 所示。

**Listselectedchildselector.html**

```
<ul id="drink">
  <li>Tea
    <ul>
      <li>Darjeeling</li>
      <li>Assam</li>
    </ul>
  </li>
  <li>Green Leaves
    <ul>
      <li>Herbal</li>
      <li>Kerala</li>
    </ul>
  </li>
  <li>Coffee
    <ul>
      <li>Cochin</li>
      <li>Kerala</li>
    </ul>
  </li>
</ul>
```

假设样式表包含一个高亮样式规则，该规则应用绿色并使文本以斜体显示。

**Stylechildselector.css**

```css
.highlight {
  font-style: italic;
  background-color: #0f0;
}
```

以下是 jQuery 代码，用于将高亮样式规则应用于具有 `drink` id 的无序列表的子元素。

**Childselectorjq.js**

```javascript
$(document).ready(function() {
  $('#drink > li').addClass('highlight');
});
```

使用子选择器时，它会查找作为具有 `drink` id 的元素的子元素的每个列表项，并将 `highlight` 类应用于它。

## 将样式应用于未应用 CSS 类的列表项

您也可以将样式应用于未应用特定 CSS 类的元素。让我们在 JavaScript 文件中编写以下 jQuery 代码。

**Stylestocssnotjq.js**

```javascript
$(document).ready(function() {
  $('#drink > li').addClass('highlight');
  $('#drink li:not(.highlight)').addClass('redandbold');
});
```

假定样式表文件包含两个样式规则：`highlight` 和 `redandbold`，如下所示。

**Stylechildselector.css**

```css
.highlight {
  font-style: italic;
  background-color: #0f0;
}
.redandbold {
  color: red;
  font-family: arial;
  font-weight: bold;
}
```

### 工作原理

此示例查找未应用 `highlight` 的所有列表项，并应用在 `redandbold` 类中定义的属性。输出可能如图 12-17 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig17_HTML.jpg](img/192218_2_En_12_Fig17_HTML.jpg)

**图 12-17** 应用两种不同的样式

## 12.13 在列表项之间放置分隔线

### 问题

您希望列表项以直线显示（无缩进），并且每项之间有分隔线。

### 解决方案

对于此方法，您使用与配方 12-10 相同的 HTML。该 HTML 显示某些列表项，如图 12-14 所示。以下是样式规则。

**Styledividerbetlist.css**

```css
.applytopborders {
  border-top: 1px solid black;
}
.applybottomborder {
  border-bottom: 1px solid black;
}
.liststyle {
  list-style-type: none;
  padding-left: 0;
}
```

您将一个样式规则应用于无序列表，一个应用于除最后一个之外的所有列表项，第三个应用于最后一个列表项。

**Dividerbetweenlistjq.js**

```javascript
$(document).ready(function() {
  $('ul').addClass('liststyle');
  $('li').addClass('applytopborders');
  $('li:last').addClass('applybottomborder');
});
```

### 工作原理

此方法使用三个样式规则：

-   `liststyle` 应用于无序列表，以移除列表项的传统项目符号和层次缩进。
-   `applytopborder` 应用于除最后一个之外的所有列表项，以对每个列表项应用顶部边框。
-   `applybottomborder` 应用于最后一个列表项，以对其应用底部边框。

应用这些样式后的输出如图 12-18 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig18_HTML.jpg](img/192218_2_En_12_Fig18_HTML.jpg)

**图 12-18** 列表项以直线显示并带有分隔线

## 12.14 为列表应用图像标记

### 问题

您希望用图像替换列表项中的传统项目符号。

### 解决方案

对于此方法，您创建如下显示的某些列表项的 HTML。

**Imagemarkerlist.html**

```
<ul id="drink">
  <li>Tea
    <ul>
      <li>Darjeeling</li>
      <li>Assam</li>
    </ul>
  </li>
  <li>Green Leaves
    <ul>
      <li>Herbal</li>
      <li>Kerala</li>
    </ul>
  </li>
  <li>Coffee
    <ul>
      <li>Cochin</li>
      <li>Kerala</li>
    </ul>
  </li>
</ul>
```

在此方法中，样式规则使用了两个属性：`list-style-type` 和 `list-style-image`。前者用于移除列表项的传统项目符号，后者则应用指定的图像代替项目符号。您想要用来代替项目符号的图像是 `flower.jpg`。以下是样式表中的样式规则。

**Styleimagemarker.css**

```css
.liststyle {
  list-style-type: none;
  list-style-image: url(flower.jpg);
}
```

以下是 jQuery 代码，用于将 `liststyle` 样式规则应用于无序列表。

**Imagemarkerjq.js**

```javascript
$(document).ready(function() {
  $('ul').addClass('liststyle');
});
```

### 工作原理

通过将 `list-style-type` 属性设置为 `none`，项目符号从列表项中消失；通过将 `list-style-image` 属性设置为 `flower.jpg`，存储在此文件中的图像被应用于列表项。

应用样式规则时，列表项中的传统项目符号会被替换为存储在 `flower.jpg` 中的图像。输出如图 12-19 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig19_HTML.jpg](img/192218_2_En_12_Fig19_HTML.jpg)

**图 12-19** 列表项以直线显示并带有分隔线

## 12.15 创建内联列表

### 问题

您希望列表项显示在水平行中，没有任何层次级别。

### 解决方案

对于此方法，您创建如下显示的某些列表项的 HTML。

**Inlinelist.html**

```
<ul id="drink">
  <li>Tea
    <ul>
      <li>Darjeeling</li>
      <li>Assam</li>
    </ul>
  </li>
  <li>Green Leaves
    <ul>
      <li>Herbal</li>
      <li>Kerala</li>
    </ul>
  </li>
  <li>Coffee
    <ul>
      <li>Cochin</li>
      <li>Kerala</li>
    </ul>
  </li>
</ul>
```

在此方法中，样式规则使用了 `display`、`list-style`、`margin` 和 `padding` 等属性，如下面的样式表所示。

**Styleinlinelist.css**

```css
.liststyle {
  display: inline;
  list-style: none;
  margin: 0;
  padding: 0;
}
```

以下是 jQuery 代码，用于将 `liststyle` 样式规则应用于无序列表及其列表项。

**Inlinejq.js**

```javascript
$(document).ready(function() {
  $('ul').addClass('liststyle');
  $('li').addClass('liststyle');
});
```

### 工作原理

`display` 属性的 `inline` 值使列表项显示在一行（即同一行）中。将 `list-style` 的值设置为 `none` 会移除列表项的传统项目符号。最后，将 `margin` 和 `padding` 的值设置为 `0` 会移除列表项中的层次缩进。

应用样式属性后，列表项将在一行中显示，没有传统的项目符号，如图 12-20 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig20_HTML.jpg](img/192218_2_En_12_Fig20_HTML.jpg)

**图 12-20** 列表项作为内联元素在一行中显示

## 12.16 将样式应用于超链接和 mailto

### 问题

超链接通常带有下划线以区别于静态文本。您希望移除这些下划线并将其他样式应用于这些链接。

### 解决方案

为了将样式应用于超链接，让我们创建一个包含超链接的 HTML 文件。

**Hyperlinks.html**

```html
<!DOCTYPE html>
<html>
<head>
  <title>Hyperlinks</title>
</head>
<body>
  <p>Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript.</p>
  <p>jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too.</p>
  <p>jQuery is an open source project. <a href="http://jquery.com">Click Here</a> for more information</p>
</body>
</html>
```


  
你可以看到“Click Here”是一个超链接，并在网页上显示为带下划线的样式。当访问者点击此链接时，会被导航到[abc.com](http://abc.com)网站。  
要移除超链接的下划线并应用其他样式属性，你需要在外部样式表文件中编写以下样式规则。

**`Stylehyperlinksmailto.css`**

```
.linkstyle{
font-weight:bold;
background-color: #00f;
color:#fff;
text-decoration:none;
}
```

要将`linkstyle`样式规则应用于超链接，`jQuery`代码可以编写如下。

**`hyperlinksjq.js`**

```
$(document).ready(function() {
$('a[href]').addClass('linkstyle');
});
```

现在，让我们看看如何将样式应用于`mailto`超链接。这里有一个 HTML 文件，其中包含一个`mailto`超链接，当选中该链接时，会打开一个邮件客户端程序来向相关人员发送邮件。

**`mailto.html`**

```
Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript.
jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too.
jQuery is an open source project. Contact Us for more information
```

以下是包含`jQuery`代码的 JavaScript 文件的内容。

**`mailtojq.js`**

```
$(document).ready(function() {
$('a[href^="mailto:"]').addClass('linkstyle');
});
```

**工作原理**  
我们的 CSS 样式规则使用`font-weight`属性使超链接显示为粗体。`background-color`属性将超链接背景色设置为蓝色，`color`属性设置为白色，`text-decoration`属性的值设置为`none`以移除超链接上传统的下划线。

以下是`jQuery`语句：

```
$('a[href]').addClass('linkstyle');
```

选择文档中所有具有`href`属性的锚元素（`a`），并将`linkstyle`类应用于它们。输出结果如图 12-21 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig21_HTML.jpg](img/192218_2_En_12_Fig21_HTML.jpg)

**图 12-21** 移除超链接上的传统下划线

以下语句选择文档中所有具有`href`属性且以`mailto`开头的锚元素（`a`），并将`linkstyle`类应用于它们。

```
$('a[href^="mailto:"]').addClass('linkstyle');
```

输出结果可能如图 12-22 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig22_HTML.jpg](img/192218_2_En_12_Fig22_HTML.jpg)

**图 12-22** 将`linkstyle`应用于`mailto`选项

## 12.17 为 HTML 元素分配不同尺寸

**问题**  
你想要限制某些段落元素的大小。

**解决方案**  
为此解决方案，你需要创建一个包含两个段落元素的 HTML 文件，这两个元素分别被分配了`feature1`和`feature2`类名。

**`Differentdimension.html`**

```
Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript.  
jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too.  jQuery is an open source project that provides a wide range of features with cross platform compatibility. JQuery has hundreds of plug-ins to extend its features. jQuery helps in increasing interactions with a web site
```

要将`width`属性应用于具有`feature1`和`feature2`类名的段落元素，你可以编写以下`jQuery`代码。

**`Differentdimensionjq.js`**

```
$(document).ready(function() {
$('.feature1').css({'width':'50%', 'padding':'10px', 'border':'1px dashed'});
$('.feature2').css({'padding':'30px', 'border':'2px solid'});
});
```

**工作原理**  



### 解决方案

该方案使用了`css()`方法（详见 Recipe 3-7）。在 jQuery 代码中，第一条语句将第一段限制为浏览器窗口宽度的 50%。`border`属性创建了 1px 厚度的虚线边框，`padding`属性在段落文本与边框之间创建了 10px 间距。第二条语句使段落文本占满浏览器窗口的全部宽度。`border`属性创建了 2px 厚度的实线边框，`padding`属性在段落文本与边框之间创建了 30px 间距。输出结果如图 12-23 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig23_HTML.jpg](img/192218_2_En_12_Fig23_HTML.jpg)

**图 12-23** 指定百分比宽度属性

你也可以像下面这个 jQuery 代码那样，以像素为单位指定宽度。

```
$('.feature1').css({'width':'300px', 'padding':'10px', 'border':'1px dashed'});
$('.feature2').css({'padding':'30px', 'border':'2px solid'});
```

第一个段落的宽度被限制为 300 像素，如图 12-24 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig24_HTML.jpg](img/192218_2_En_12_Fig24_HTML.jpg)

**图 12-24** 指定像素宽度属性

## 12.18 放置 HTML 元素

### 问题

你想让一个段落元素出现在另一个段落元素的右侧或左侧。

### 解决方案

让我们创建一个 HTML 文件，其中包含两个分别分配了`feature1`和`feature2`类名的段落元素。

**Placinghtml.html**

```

Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript.  
jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too.  jQuery is an open source project that provides a wide range of features with cross platform compatibility. jQuery has hundreds of plug-ins to extend its features.jJQuery helps in increasing interactions with a web site

```

要对具有`feature1`和`feature2`类名的段落元素应用`float`属性，你需要编写以下 jQuery 代码。

**Placinghtmljq.js**

```
$(document).ready(function() {
$('.feature1').css({'width':'50%', 'border':'1px dashed', 'float':'left'});
$('.feature2').css({'border':'2px solid'});
});
```

### 制作两列布局

你也可以让第一个段落向左浮动，第二个段落向右浮动。让我们修改以下 jQuery 代码。

**Twocolumnsjq.js**

```
$(document).ready(function() {
$('.feature1').css({'width':'50%', 'border':'1px dashed', 'float':'left'});
$('.feature2').css({'width':'48%','border':'2px solid', 'float':'right'});
});
```

### 反转列

你也可以交换列的位置。也就是说，第一个段落可以设置为向右浮动，第二个段落向左浮动。用于此目的的 jQuery 代码可以编写如下。

**Reversingcolumnsjq.js**

```
$(document).ready(function() {
$('.feature1').css({'width':'50%', 'border':'1px dashed', 'float':'right'});
$('.feature2').css({'width':'48%', 'border':'2px solid', 'float':'left'});
});
```

### 工作原理

在 jQuery 代码中，第一条语句指定了`float:left`属性，使第一个段落出现在浏览器窗口的左侧，在右侧留出 50%的空间，然后第二个段落占据该空间（参见图 12-25）。`border`属性在第一个段落周围创建了 1px 厚度的虚线边框。第二条语句在第二个段落周围创建了 2px 厚度的实线边框。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig25_HTML.jpg](img/192218_2_En_12_Fig25_HTML.jpg)

**图 12-25** 应用`float`属性

当第一个段落被设置为向左浮动以形成两列布局时，它在其右侧创建了一个空间（由第二个段落使用）。类似地，当`float:right`属性应用于第二个段落时，它在浏览器窗口的左侧创建了一个空间，可以被第一个段落使用。应用样式后的输出如图 12-26 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig26_HTML.jpg](img/192218_2_En_12_Fig26_HTML.jpg)

**图 12-26** 应用`float`属性

反转后的布局如图 12-27 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig27_HTML.jpg](img/192218_2_En_12_Fig27_HTML.jpg)

**图 12-27** 交换两列

## 12.19 创建多列布局

### 问题

你想创建一个三列布局（即三个段落定位在页面的特定位置）。

### 解决方案

通过将列定位在网页的三个不同位置来创建三列布局。让我们创建一个包含三个段落元素的 HTML 文件，它们的类名分别设置为`leftalign`、`centeralign`和`rightalign`。以下是 HTML 文件。

**Multicolumn.html**

```

Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript.   
jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too. 
jQuery is an open source project that provides a wide range of features with cross platform compatibility. jQuery has hundreds of plug-ins to extend its features. JQuery helps in increasing interactions with a web site.

```

以下是将三个段落元素放置在相应位置的 jQuery 代码。

**Multicolumnjq.js**

```
$(document).ready(function() {
$('.leftalign').css({'position':'absolute', 'left':'50px', 'width':'300px'});
$('.centeralign').css({'position':'absolute', 'left':'400px', 'width':'300px'});
$('.rightalign').css({'position':'absolute', 'left':'750px', 'width':'300px'});
});
```

### 应用浮动

你可以通过应用`float`属性获得相同的输出（三列布局），如下面的解决方案所示。在以下 HTML 文件中，你定义了三个段落元素（不分配任何类名）。

**Applyfloats.html**

```

Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript. 
JQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too. 
JQuery is an open source project that provides a wide range of features with cross platform compatiblity. JQuery has hundreds of plug-ins to extend its features. JQuery helps in increasing interactions with a web site.

```

然后你编写以下 jQuery 代码。

**Applyfloatsjq.js**

```
$(document).ready(function() {
$('p').css({'float':'left',  'width':'300px','margin':'5px'});
});
```

### 增加列之间的间距

`Gutter`指的是列之间的间距。你也可以通过设置`width`和`margin`属性的值来增加列之间的间距。通过减少列的宽度并增加`margin`的大小，你可以增加列之间的间距（间距大小）。让我们减少`width`属性，并按少量增加`margin`值，如下面的 jQuery 代码所示。

**Applyfloatsjq.js**

```
$('p').css({'float':'left',  'width':'375px','margin':'15px'});
```

### 工作原理



在第一组 jQuery 代码中，你会看到第一条语句设置了 `class="leftalign"` 的 HTML 元素的 CSS 属性。它将段落元素显示为宽度 300 像素，并在其包含元素（此处为浏览器窗口）中将其定位在左侧 50 像素处。类似地，第二条语句将 `class="centeralign"` 的 HTML 元素定位在距离浏览器窗口左侧 400 像素处。第三条语句将 `class="rightalign"` 的 HTML 元素定位在距离浏览器窗口左侧 750 像素处。输出结果如图 12-28 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig28_HTML.jpg](img/192218_2_En_12_Fig28_HTML.jpg)

**图 12-28** 使用 `position` 属性实现的三栏布局

在浮动示例中，你为每个段落元素设置宽度为 300 像素，并使它们依次向左浮动到浏览器窗口。第一个段落首先出现，占据 300 像素宽度。在 5 像素的边距之后，第二个段落出现（即距离浏览器窗口左侧 305 像素处）。第二个段落也占据 300 像素宽度。最后，第三个段落出现在第二个段落保持 5 像素边距之后（即位于浏览器窗口的最右侧），如图 12-29 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig29_HTML.jpg](img/192218_2_En_12_Fig29_HTML.jpg)

**图 12-29** 使用 `float` 属性实现的三栏布局

最后，图 12-30 展示了增大间距后的示例。间距指的是列与列之间的间隔。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig30_HTML.jpg](img/192218_2_En_12_Fig30_HTML.jpg)

**图 12-30** 增大间距后的三栏布局

## 12.20 在图片周围环绕文本

### 问题
通常，当你在网页上显示图片和文本时，两者会依次出现。要么图片跟在文本后面，要么文本跟在图片后面（取决于在 HTML 文件中的放置位置）；默认情况下，两者不会相邻显示。有时，你希望图片被周围的文本环绕。

### 解决方案
让我们按如下方式将图片放置在 HTML 文件中。

**Wraptext.html**

现在你编写 jQuery 代码，将 `img` 元素包裹在一个 `div` 元素内，然后向 `div` 元素追加一个包含一些文本的段落元素。以下是 jQuery 代码。

**Wrapjq.js**

```javascript
$(document).ready(function() {
$('img').wrap('<div></div>');
$('<p>样式使格式化工作更加轻松高效。为了给网站带来吸引人的外观，样式被广泛使用。一个人必须精通 HTML 和 CSS，并了解一点 Javascript。jQuery 是一个强大的 JavaScript 库，它允许我们向网站添加动态元素。它不仅易于学习，而且易于实现。jQuery 是一个开源项目，提供了跨平台兼容的广泛功能。jQuery 有数百个插件来扩展其功能。jQuery 有助于增加与网站的交互。</p>').appendTo('div');
$('img').css({'float':'left',  'width':'200px','height':'200px'});
$('p').css({'clear':'right'});
});
```

### 工作原理
应用于图片的 CSS 属性使用了 `float` 属性，使其在浏览器窗口中向左浮动（允许文本显示在其右侧）。`width` 属性将图片限制为 200 像素（任何小于浏览器窗口总宽度的尺寸），从而为文本环绕图片留出空间。`height` 属性将图片的高度限制为特定尺寸。

当 `"right"` 被赋给 `clear` 属性时，它会使额外的段落文本向左移动。它试图使右侧的空间保持空白（即，如果左侧有空间，它会尝试填充左侧）。因此，超出图片高度的额外段落文本会移动到左侧，使文本环绕图片。

将上述 CSS 属性应用于图片和段落元素后，你会得到如图 12-31 所示的输出结果。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig31_HTML.jpg](img/192218_2_En_12_Fig31_HTML.jpg)

**图 12-31** 在图片周围环绕文本

## 12.21 在图片后面放置投影

### 问题
你希望在图片后面放置一个投影。

### 解决方案
要创建投影，你需要制作两张图片，一张用于在图片右侧创建投影，另一张用于在底部创建阴影效果。这些图片可以使用画笔或任何技术制作。我们将用于图片右侧投影的图片命名为 `shadowright.jpg`，如图 12-32 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig32_HTML.jpg](img/192218_2_En_12_Fig32_HTML.jpg)

**图 12-32** 右侧的背景阴影图片

类似地，用于在图片底部投影的图片命名为 `shadowbottom.jpg`。如图 12-33 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig33_HTML.jpg](img/192218_2_En_12_Fig33_HTML.jpg)

**图 12-33** 底部的背景阴影图片

假设图片文件名为 `image4.jpg`。以下是显示它的 HTML 代码。

**Dropshadow.html**

要应用于 `img` 元素和 `span` 元素的样式规则通过 `css()` 方法应用，如下面 jQuery 代码所示。

**Dropshadowjq.js**

```javascript
$(document).ready(function() {
$('span').css({'background':'url(shadowright.jpg)', 'background-position':'right',   'background-repeat':'no-repeat', 'padding':'195px 15px 0px 0px'});
$('img').css({'width':'200px','height':'200px','background':'url(shadowbottom.jpg)',  'background-repeat':'no-repeat','background-position':'bottom', 'padding':'0 0 10px 0' });
});
```

### 工作原理
注意，`img` 元素被包裹在一个 `span` 元素内。这样做的原因是，你需要将两条样式规则应用于 `img` 元素，一条用于在图片右侧放置投影，另一条用于在显示的图片底部放置投影。但你无法对一个元素应用两条以上的样式规则。因此，为了将两条样式规则应用于 `img` 元素，将其包裹在一个 `span` 元素中，这样一条样式规则可以应用于 `span` 元素（最终应用于 `img` 元素），另一条样式规则可以应用于 `img` 元素本身。

第一个 `css()` 调用包含四个属性。

*   `background:url` 属性设置为显示存储在文件 `shadowright.jpg` 中的图片，作为图片的背景。
*   `background-repeat` 属性设置为 `no-repeat`，以仅显示阴影图片一次。
*   `background-position` 设置为 `"right"`，以在图片的右侧显示阴影图片，并与底部对齐。
*   `padding` 属性设置了阴影图片距离实际图片的距离。这有助于确定阴影的宽度。
*   同样，第二个 `css()` 调用包含六个属性。



- `width`和`height`属性被设置为`200px`，以约束实际显示图像的宽度和高度为 200 像素。
- `background:url`属性被设置为显示文件`shadowbottom.jpg`中存储的图像，该图像将显示在图像的背景中。
- `background-repeat`被设置为`no-repeat`，以便仅显示一次阴影图像。
- `background-position`被设置为`bottom`，以便将阴影图像显示在实际图像的底部。
- `padding`属性设置了阴影图像与实际图像之间的距离。

将这些属性应用于图像后，会在图像的右侧和底部添加投影，如图 12-34 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig34_HTML.jpg](img/192218_2_En_12_Fig34_HTML.jpg)

**图 12-34** 带有背景阴影的图像

## 12.22 当鼠标移过链接时更改光标

### 问题
你希望在鼠标移过链接时更改光标的样式。

### 解决方案
针对此问题，你需要创建一个 HTML 文件，该文件在一个`div`元素中包含一些信息以及一个“Click Here”链接，选择该链接后将导航到`abc.com`网站。以下为 HTML 代码。

**Changecursor.html**

```
Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript.
jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too.
jQuery is an open source project. Click Here for more information
```

为了将不同的`cursor`属性应用于超链接，你需要编写以下 jQuery 代码。

**Changecursorjq.js**

```
$(document).ready(function() {
$(a).hover(
function(){
$(this).css({'cursor': 'wait', 'color': 'blue' , 'background-color':'cyan'});
},
function(){
$(this).css({'cursor': 'default', 'color': '#000000' , 'background-color':'#ffffff'});
});
});
```

### 工作原理

`hover()` 方法包含两个函数：一个在鼠标指针悬停在所选元素上时执行，另一个在鼠标指针移开所选元素时执行。初始输出如图 12-35 所示。可以看到，超链接带有下划线，并且鼠标指针为默认指针。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig35_HTML.jpg](img/192218_2_En_12_Fig35_HTML.jpg)

**图 12-35** 链接未被访问时的默认光标

当鼠标移过链接时，在`hover()`中定义的 CSS 属性将被应用，鼠标指针形状会改变，看起来像是在等待某事发生，并且链接的背景颜色变为青色，前景颜色变为蓝色，如图 12-36 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig36_HTML.jpg](img/192218_2_En_12_Fig36_HTML.jpg)

**图 12-36** 鼠标移过链接时光标发生变化

## 12.23 在特定区域内显示长文本

### 问题
你希望在特定区域内显示一段长文本。

### 解决方案
以下 HTML 文件定义了一个段落元素，你希望将其限制在页面上的一个较小区域内。

**Longtextinarea.html**

```
Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript.  
jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too.  jQuery is an open source project that provides a wide range of features with cross platform compatibility. jQuery has hundreds of plug-ins to extend its features. jQuery helps in increasing interactions with a web site
```

为了限制文本并将`overflow`属性应用于段落元素，你可以使用以下 jQuery 代码。

**Longtextinareajq.js**

```
$(document).ready(function() {
$('p').css({ 'width':'50%', 'height':'100px','overflow':'scroll' });
});
```

### 工作原理
你为段落分配了浏览器窗口宽度的`50%`以及`100`像素的高度。通过将`overflow`的值设置为`scroll`，如果段落元素的文本在指定的高度和宽度内无法完全显示，则会出现滚动条。输出如图 12-37 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig37_HTML.jpg](img/192218_2_En_12_Fig37_HTML.jpg)

**图 12-37** 将`overflow`元素与`scroll`选项结合使用

现在，看看当将`overflow`属性设置为`hidden`时会发生什么。无法在指定区域内显示的段落文本将变得不可见，如图 12-38 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig38_HTML.jpg](img/192218_2_En_12_Fig38_HTML.jpg)

**图 12-38** 将`overflow`元素与`hidden`选项结合使用

接下来，将`overflow`属性的值设置为`auto`。此时滚动条仅针对高度而非宽度（与`scroll`值不同），即滚动条仅在需要时出现。此样式的输出如图 12-39 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig39_HTML.jpg](img/192218_2_En_12_Fig39_HTML.jpg)

**图 12-39** 将`overflow`元素与`auto`选项结合使用

最后，将`overflow`属性的值设置为`visible`。段落文本完全可见（即，它不受限于分配给它的区域），如图 12-40 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig40_HTML.jpg](img/192218_2_En_12_Fig40_HTML.jpg)

**图 12-40** 将`overflow`元素与`visible`选项结合使用

## 12.24 制作圆角列

### 问题
你希望制作一个带有圆角的单列。

### 解决方案
为使该列呈现圆角效果，你需要制作一个带圆角的矩形，并将其粘贴为文本的背景。制作一个圆角矩形，如图 12-41 所示，并将其命名为`columnfig.jpg`。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig41_HTML.jpg](img/192218_2_En_12_Fig41_HTML.jpg)

**图 12-41** 圆角矩形

将该图像设置为文本的背景。接下来创建一个包含一些文本的段落元素的 HTML 文件，内容如下。

**Roundedcolumn.html**

```
Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript.
jQuery is powerful JavaScript library used to make dynamic sites.
```

在样式表中，编写一条样式规则，将圆角矩形粘贴为段落元素的背景。该样式规则包含`width`、`padding`、`background`和`background-repeat`等属性，具体如下。

**Styleroundedcolumn.css**

```
.backfig{
width:150px;
padding:10px;
background:url(columnfig.jpg);
background-repeat:no-repeat;
}
```

编写 jQuery 代码，将`backfig`样式规则应用于段落元素。以下是 jQuery 代码。

**Roundedcolumnjq.js**

```
$(document).ready(function() {
$('p').addClass('backfig');
});
```



### 工作原理

`backfig` 样式规则为段落文本分配了与圆角矩形等宽的宽度，从而确保段落文本始终限制在圆角矩形的边界内。`padding` 属性在矩形边界与段落文本之间保持一定间距。`background` 属性用于将存储在 `columnfig.jpg` 中的圆角矩形图像设置为段落文本的背景，并且 `background-repeat` 的值设置为 `no-repeat`，以使圆角矩形仅出现一次。

将圆角矩形图像作为背景应用后，段落文本的效果如图 12-42 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig42_HTML.jpg](img/192218_2_En_12_Fig42_HTML.jpg)

图 12-42 — 带圆角的单列

## 12.25 应用文本装饰

### 问题

您希望对特定文本应用文本装饰（例如上划线和下划线样式）以引起注意。同时还需要应用删除线等效果，以便进行比较。例如，演示某件商品之前折扣与当前折扣的对比。

### 解决方案

以下是包含三个段落元素的 HTML，它们分别被赋予类名 `feature1`、`feature2` 和 `feature3`。

**Textdecor.html**

```
jQuery is powerful
Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript. jQuery is powerful JavaScript library used to make dynamic sites.
10% Discount on all products
20% Discount  on all products
```

以下是用于对段落元素应用文本装饰的 jQuery 代码。

**Textdecorjq.js**

```
$(document).ready(function() {
$('p.feature1').css({'text-decoration':'underline'});
$('p.feature2').css({'text-decoration':'overline'});
$('p.feature3').css({'text-decoration':'line-through'});
});
```

您还可以同时对标题（即 `feature1` 类段落）应用上划线和下划线值，以突出显示它。

```
jQuery is powerful
```

现在样式规则发生了变化。

**Textdecor2jq.js**

```
$(document).ready(function() {
$('p.feature1').css({'text-decoration':'underline'});
$('div').css({'text-decoration':'overline'});
$('p.feature3').css({'text-decoration':'line-through'});
});
```

### 工作原理

第一次调用 `css()` 将 `class="feature1"` 段落的文本显示为下划线文本。类似地，第二次调用将 `class="feature2"` 段落的文本显示为上方带有一条线。第三次调用将 `class="feature3"` 段落的文本显示为中间带有一条线，仿佛文本被划掉了一样。输出结果如图 12-43 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig43_HTML.jpg](img/192218_2_En_12_Fig43_HTML.jpg)

图 12-43 — 通过类应用 `text-decoration` 的不同选项

使用 `line-through` 的好处在于，访问者可以了解之前的内容，并与当前内容进行比较。正如前面的解决方案所示，之前的折扣率为 10%，现在已提高至 20%。

为了突出显示标题，由于不能对同一元素应用两条样式规则，您将 `feature1` 类段落包含在一个 `div` 元素内，这样就可以对 `div` 应用一条样式规则，对段落元素应用另一条样式规则。您可以看到，第一条样式规则使 `feature1` 类段落显示为下划线。第二条样式规则使 `div` 元素的内容（即 `feature2` 类段落）上方出现一条上划线。第三条样式规则使 `feature2` 类段落显示为删除线。输出结果如图 12-44 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig44_HTML.jpg](img/192218_2_En_12_Fig44_HTML.jpg)



### 图 12-44
为文本标题添加上划线和下划线

## 12.26 缩放图像

### 问题
你希望图像可以缩放（即，如果放置图像的块尺寸缩小），图像的尺寸也应自动缩小。同理，如果外层块的尺寸增大，你也希望图像尺寸随之增大。

### 解决方案
让我们沿用配方 12-19 中使用的相同 HTML（该配方的结果见图 12-30）。这一次，你以包含块元素的 `%`（百分比）来定义图像的宽度。由于图像的包含块是浏览器窗口，因此图像的宽度会随浏览器窗口尺寸的变化而增大或减小。以下是修改后的样式规则。

**Stylescaling.css**

```css
.moveleft
{
width:40%;
float:left;
}
.imagewrap {
clear:right;
}
```

以下是将样式规则应用于图像和段落元素的 jQuery 代码。

**Scalingimagesjq.js**

```javascript
$(document).ready(function() {
$('img').wrap('<div></div>');
$('Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript. jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too.  jQuery is an open source project that provides a wide range of features with cross platform compatiblity. jQuery has hundreds of plug-ins to extend its features. JQuery helps in increasing interactions with a web site. ').appendTo('div');
$('img').addClass('moveleft');
$('p').addClass('imagewrap');
});
```

### 工作原理
如果你从配方 12-19 开始增大浏览器窗口的宽度，你会发现图像的尺寸保持不变，不会随浏览器窗口宽度的变化而缩放，如图 12-45 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig45_HTML.jpg](img/192218_2_En_12_Fig45_HTML.jpg)

**图 12-45** 增加浏览器窗口宽度后，图像未缩放

图像未缩放的原因在于应用于它的原始样式。这些样式已添加到一个供参考的样式规则中。

**Stylescaling.css**

```css
.moveleft
{
width:200px;
height:200px;
float:left;
}
```

你可以看到图像的宽度被固定为 `200px`，因此，无论浏览器窗口大小如何变化，图像的宽度都保持不变。

新的 `moveleft` 样式规则包含两个属性。

*   `width` 属性被设置为浏览器窗口宽度的 `40%`（即，每当浏览器窗口宽度改变时），图像的宽度会随之改变以保持 `40%` 的比例。
*   `float` 属性被设置为 `left`，使图像保持在浏览器左侧，为段落文本出现在其右侧腾出空间。

`imagewrap` 样式规则应用于段落文本，并包含一个单独属性 `clear`，使超出图像尺寸的额外段落文本显示在图像下方，从而使图像看起来被文本环绕。该属性的效果仅在调整浏览器窗口大小，使得段落文本高度超过图像高度时才可见。

应用这些样式后，你会发现图像会随浏览器窗口的尺寸缩放，如图 12-46 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig46_HTML.jpg](img/192218_2_En_12_Fig46_HTML.jpg)

**图 12-46** 增加浏览器窗口宽度后，图像已缩放（尺寸增大）

---

## 12.27 设置背景图像

### 问题
你希望一张图像作为文本的背景出现。

### 解决方案
假设以下 HTML 包含一个用于显示简单文本的段落元素。

**Backgroundimage.html**

```html
<p>Styles make the formatting job much easier and efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS and a bit of Javascript.
jQuery is a powerful JavaScript library that allows us to add dynamic elements to our web sites. Not only it is easy to learn but easy to implement too.
jQuery is an open source project that provides a wide range of features with cross platform compatiblity. jQuery has hundreds of plug-ins to extend its features. jQuery helps in increasing interactions with a web site.</p>
```

为了将图像作为文本的背景应用，你需要编写一个样式规则，如下所示。

**Stylebackgroundimage.css**

```css
.placeimage
{
background-image:url(cell.jpg);
background-repeat:no-repeat;
}
```

你现在需要编写 jQuery 代码，将 `placeimage` 应用到 `body` 标签上。以下是 jQuery 代码。

**Backgroundimagejq.js**

```javascript
$(document).ready(function() {
$('body').addClass('placeimage');
});
```

### 工作原理
假设有一个名为 `cell.jpg` 的图像文件。在 `placeimage` 样式规则中，你使用了两个属性：`background-image` 和 `background-repeat`。借助 `background-image`，你使得存储在 `cell.jpg` 中的图像作为文本的背景出现。默认情况下，图像会多次重复以填满包含块。因此，你将 `background-repeat` 属性的值设置为 `no-repeat`，使得图像仅在背景中出现一次。

将 `placeimage` 样式规则应用于 HTML 文件的 `body` 后，存储在 `cell.jpg` 文件中的图像就会作为文本的背景出现，如图 12-47 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig47_HTML.jpg](img/192218_2_En_12_Fig47_HTML.jpg)

**图 12-47** 图像被设置为文本的背景

---

## 12.28 在浏览器中将背景图像居中

### 问题
通常，当你设置一张图像作为背景时，它会与浏览器窗口的左边缘对齐。你希望背景图像出现在浏览器屏幕的中央。

### 解决方案
在本配方中，你使用与配方 12-26 相同的 HTML 文件，该文件将图像显示为背景（左对齐）。为了将左对齐的背景图像显示在屏幕中央，你使用 `background-position` 属性。通过将 `background-position` 属性的值设置为 `center`，背景图像会出现在浏览器屏幕的中央。

让我们将 `background-position` 添加到 `placeimage` 样式规则中（参见配方 12-26），如下所示。

**Stylecenteringimage.css**

```css
.placeimage
{
background-image:url(cell.jpg);
background-repeat:no-repeat;
background-position:center;
}
```

以下是将 `placeimage` 样式规则应用于 HTML 的 `body` 的 jQuery 代码。

**Centeringimagejq.js**

```javascript
$(document).ready(function() {
$('body').addClass('placeimage');
});
```

### 工作原理
`background-image` 属性使得 `cell.jpg` 中的图像作为背景出现。为了使背景图像仅出现一次（即，阻止其重复并填满整个块），你将 `background-repeat` 属性的值设置为 `no-repeat`。最后，通过将 `center` 值赋给 `background-position` 属性，你确保背景图像出现在浏览器窗口的中央。

将 `placeimage` 样式规则应用于 HTML 文件的 `body` 后，存储在 `cell.jpg` 中的图像就成为背景并位于浏览器窗口的中央，如图 12-48 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig48_HTML.jpg](img/192218_2_En_12_Fig48_HTML.jpg)

**图 12-48** 背景图像被放置在浏览器屏幕的中央

---

## 12.29 使背景图像固定不动



### 问题

浏览网页时，图片和文本会随页面上下滚动。你希望背景图片在滚动页面时保持静止。

### 解决方案

本方案使用的 HTML 文件与方案 12-26 中的相同。此处，你向段落中添加了更多文本，使其内容足够多，以便产生滚动效果。为了在滚动网页时保持背景图片静止，你需要使用 `background-attachment` 属性。将 `background-attachment` 属性的值设置为 `fixed`，就能让背景图片在滚动网页时保持固定不动。那么，现在就将 `background-attachment` 属性添加到你在上一个方案中使用的样式表中吧。

**Styleimagestationary.css**

```
.placeimage
{
background-image:url(cell.jpg);
background-repeat:no-repeat;
background-position:center;
background-attachment: fixed;
}
```

以下是将 `placeimage` 样式规则应用于 HTML 文件主体的 jQuery 代码。

**Imagestationaryjq.js**

```
$(document).ready(function() {
$('body').addClass('placeimage');
});
```

### 工作原理

以下是 `placeimage` 样式规则中使用的每个属性的功能说明。

*   `background-image` 属性使 `cell.jpg` 图片显示为背景。
*   通过将 `background-repeat` 属性的值赋为 `no-repeat`，背景图片被设置为仅显示一次。
*   `background-position` 属性被设置为 `center`，以使背景图片显示在浏览器屏幕的中央。
*   `background-attachment` 属性被设置为 `fixed`，以实现在滚动网页时背景图片保持静止。

将 `placeimage` 样式规则应用于 HTML 文件的主体后，背景图片就会作为背景显示出来，如图 12-49 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig49_HTML.jpg](img/192218_2_En_12_Fig49_HTML.jpg)

**图 12-49** 当文本内容超出浏览器窗口大小时，滚动条出现

现在，当你向下滚动网页时（参见右侧的滚动条），背景图片保持在浏览器屏幕中央，而文本则随之滚动，如图 12-50 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig50_HTML.jpg](img/192218_2_En_12_Fig50_HTML.jpg)

**图 12-50** 即使文本滚动，背景图片仍保持静止

