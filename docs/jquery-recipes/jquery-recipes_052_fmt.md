# 排版后的 Markdown 文档

样式让格式化工作变得更加轻松高效。为了赋予网站吸引人的外观，样式被广泛使用。样式可以写在 HTML 文档内部，也可以外部引入，而外部样式表通常被认为是更好的选择。`jQuery` 是一个强大的 `JavaScript` 库，它允许我们为网站添加动态元素。它不仅易于学习，而且易于实现。`jQuery` 选择器用于选择文档中我们想要应用样式的区域。`jQuery` 还具有处理事件的能力，这意味着我们可以在特定动作发生时应用样式。

你可以使用 `margin`、`color` 和 `font-style` 属性来突出显示文本。以下是你将在外部样式表中编写的样式规则。

**`Stylepullquote.css`**

```css
.quote{
margin:5%;
color:#00a;
font-style: italic;
border:5px solid black;
padding: .5em;
}
```

以下是应用样式规则 `quote` 到具有 `feature` 类名的段落的 `jQuery` 代码。

**`Pullquotejq.js`**

```javascript
$(document).ready(function() {
$('p.feature').addClass('quote');
});
```

### 工作原理

`margin` 属性将段落从四个边界向内缩进 5%。`color` 属性将段落颜色设置为蓝色。`font-style` 属性使其变为斜体。要为拉引文添加边框，请在 `quote` 样式规则中再添加两个属性：`border` 在段落周围创建指定宽度的边框，`padding` 属性在边框和段落文本之间创建间隙。

应用样式规则后，段落将显示为带边框的拉引文，如图 12-10 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig10_HTML.jpg](img/192218_2_En_12_Fig10_HTML.jpg)

**图 12-10** 被区分为带边框拉引文的段落

## 12.10 使用图片创建拉引文

### 问题

为了让文本在大段文字中显得更吸引人和动态，你想通过添加图片来制作拉引文，使其脱颖而出。拉引文可以像图片一样，为文字密集的文档提供视觉焦点，而无须真正插入图片。

### 解决方案

对于这个技巧，你使用与技巧 12-7 相同的 `HTML` 文档。你知道在该 `HTML` 中，你想与其余文本区分开的段落被分配了 `feature` 类名。

为了在拉引文的两个对角应用图片，你需要准备两张图：`leftfig.jpg` 和 `rightfig.jpg`。`leftfig.jpg` 如图 12-11 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig11_HTML.jpg](img/192218_2_En_12_Fig11_HTML.jpg)

**图 12-11** `leftfig.jpg` 文件中的图片

需要放置在段落右下角的图片如图 12-12 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig12_HTML.jpg](img/192218_2_En_12_Fig12_HTML.jpg)

**图 12-12** `rightfig.jpg` 文件中的图片

你需要为要突出显示的段落应用两张图片：一张在左上角，另一张在右下角。由于一个元素只能应用一个样式，因此为了给段落元素应用两张图片，你需要将其包裹在一个 `div` 元素中。现在，你可以为段落元素应用一个样式（添加一张图片），并为 `div` 元素应用另一个样式以添加另一张图片。以下是将具有 `feature` 类名的段落包裹在 `div` 元素中后的 `HTML` 文件。

**`Pullquoteimages.html`**

```html
<!DOCTYPE html>
<html>
<head>
<link rel="stylesheet" type="text/css" href="stylepullquote.css">
<script type="text/javascript" src="jquery.js"></script>
<script type="text/javascript" src="pullquotejq.js"></script>
<style type="text/css">
.pullquote-img {
background: url(leftfig.jpg) no-repeat top left;
}
.pullquote-img p {
background: url(rightfig.jpg) no-repeat bottom right;
}
</style>
</head>
<body>
<h1>jQuery 与 CSS 拉引文</h1>
<div class="pullquote-img">
<p class="feature">
样式让格式化工作变得更加轻松高效。为了赋予网站吸引人的外观，样式被广泛使用。样式可以写在 HTML 文档内部，也可以外部引入，而外部样式表通常被认为是更好的选择。jQuery 是一个强大的 JavaScript 库，它允许我们为网站添加动态元素。它不仅易于学习，而且易于实现。
</p>
</div>
</body>
</html>
```