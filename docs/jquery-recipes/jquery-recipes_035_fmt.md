# 11. 创建和使用 jQuery 插件

jQuery 插件使函数具有可移植性，并且易于集成到任意数量的项目中，从而实现代码的可重用性。在本章中，你将学习如何从头开始创建 jQuery 插件，以及如何使用一些流行的 jQuery 插件。你将通过本章中的菜谱学习如何执行以下操作。

*   创建一个插件，用于更改元素的字体大小、字体样式、前景色和背景色，并使该插件可链式调用
*   启用向插件传递自定义选项的功能
*   使用插件修改内容
*   使用 Magnific Popup 插件显示图片轮播
*   使用 iCheck 插件显示动态复选框和单选按钮
*   使用 blueimp Gallery 插件创建图片画廊和旋转木马
*   使用 jQuery 验证插件验证表单

## 11.1 创建插件

插件是编写在标准 JavaScript 文件中的代码，它提供了某些 jQuery 方法，这些方法可以与 jQuery 库方法一起直接应用。插件的编写方式使其可以在代码中轻松重用。因此，只需编写一次，即可多次受益。以下是创建插件的规则。

*   插件内部的所有方法必须以分号（`;`）结尾。
*   除非另有明确说明，否则方法必须返回 jQuery 对象。
*   关键字 `this.each` 必须遍历匹配的元素。
*   插件文件名必须以 `jquery` 为前缀，扩展名为 `.js`。

以下是命名 jQuery 插件的语法。

```
jquery.plugin_name.js
```

压缩版本通过添加 `min` 来表示，如下所示。

```
jquery.plugin_name.min.js
```

> **注意**
>
> 在命名创建的插件时使用 `jquery` 前缀可以避免与其他库的名称冲突。

你可以通过向原型添加函数来增加 jQuery 的特性。为此，你需要暴露 jQuery 原型。jQuery 原型通过 `jQuery.fn` 暴露。换句话说，创建插件最简单的方法是使用 `fn` 属性。在 jQuery 中，`fn` 属性是 `jquery.fn` 函数的 `prototype` 属性的简单别名。

**语法**

```
jQuery.fn = jQuery.prototype = {
  jquery code;
}
```

向此原型添加函数可以使这些函数能够被任何构造的 jQuery 对象调用和使用。构造的 jQuery 对象根据所使用的选择器持有一个元素数组。例如，`$('p')` 构造了一个包含 `<p>` 元素的 jQuery 对象。

## 11.2 11-1. 创建更改元素字体大小、字体样式、前景色和背景色的插件

### 问题

你想创建一个插件，当应用于任何 HTML 元素时，必须将其字体大小设置为 `25px`，将其字体样式更改为斜体，并将其前景色和背景色分别更改为红色和黄色。

### 解决方案

为了应用和测试该插件，让我们创建一个销售少数产品的 HTML 文件。以下 HTML 代码通过两个 `<p>` 元素显示了两种待售产品：手机和笔记本电脑。两个 `<p>` 元素都包裹在 `<div>` 元素中，如下所示。

`Crplugin1.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>产品促销</title>
  <script src="jquery.js"></script>
  <script src="jquery.crplugin1.js"></script>
  <script src="crplugin1jq.js"></script>
</head>
<body>
  <div>
    我们经营多种产品：
    <p>手机</p>
    <p>笔记本电脑</p>
  </div>
</body>
</html>
```

你可以看到，定义了一个带有特定文本的 `<div>` 元素。嵌套在 `<div>` 元素内部的是两个 `<p>` 元素，它们显示指示产品名称的文本，你将对其应用插件效果。

以下是创建包含名为 `style_products` 的函数的插件的 jQuery 代码。

`jquery.crplugin1.js`

```javascript
$.fn.style_products = function() {
  this.css({ fontSize: "25px",
             color: "red",
             "font-style": "italic",
             background: "yellow" });
};
```

请记住，插件函数中的 `this` 关键字代表调用该函数的构造的 jQuery 对象。该插件函数正在将 CSS 样式属性应用于 jQuery 对象。该对象的字体大小设置为 `25px`，前景色设置为红色，字体样式设置为斜体，背景色设置为黄色。

以下是将插件方法应用于 HTML 文件的 `<p>` 元素的 jQuery 代码。

`crplugin1jq.js`

```javascript
$(document).ready(function() {
  $("p").style_products();
});
```

当调用 `$("p").style_products()` 时，`this` 的值指向包含页面上所有 `<p>` 元素的 jQuery 对象。因此，两个产品名称的字体大小都为 `25px`，字体样式为斜体，背景颜色为黄色，文本颜色为红色，如图 11-1 所示。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig1_HTML.jpg](img/192218_2_En_11_Fig1_HTML.jpg)

**图 11-1** 两个产品名称的字体大小变为 25px，字体样式变为斜体，背景色变为黄色，前景色变为红色

## 11.3 11-2. 使插件可链式调用

为了让 jQuery 插件能够在实际示例中使用，需要支持*链式调用*，这意味着能够应用其他函数。为此，插件的函数必须返回原始的 jQuery 对象，如下所示。

`jquery.crplugin1.js`

```javascript
$.fn.style_products = function() {
  this.css({ fontSize: "25px",
             color: "red",
             "font-style": "italic",
             background: "yellow" });
  return this;
};
```

最后一条语句 `return this;` 返回原始的 jQuery 对象。

为了演示链式调用在所选元素上的应用，让我们创建一个包含名为 `enlarge` 的样式类的 CSS 样式表，如下所示。

`crplugin1style.css`

```css
.enlarge {
  width: 100px;
  height: 100px;
}
```

你可以看到，`enlarge` 样式类包含两个属性——`width` 和 `height`，这两个属性都设置为 `100px`。

为了应用并查看链式调用的效果，修改 jQuery 代码 `crplugin1jq.js` 如下。

```javascript
$(document).ready(function() {
  $("p").style_products().addClass("enlarge");
});
```

你可以看到，由于对选定的 `<p>` 元素应用了链式调用，jQuery 插件的 `style_products()` 方法被应用，然后 `enlarge` 也被应用于 `<p>` 元素。通过应用 `style_products()` 方法，两个产品名称的字体大小设置为 `25px`，字体样式设置为斜体，文本的背景颜色设置为黄色，文本颜色设置为红色。通过应用 `enlarge` 样式类，包含产品名称的 `<p>` 元素的宽度和高度设置为 `100px`，如图 11-2 所示。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig2_HTML.jpg](img/192218_2_En_11_Fig2_HTML.jpg)

**图 11-2** 设置字体大小、字体样式、背景和前景色后，产品名称的宽度和高度被设置为 100px

## 11.4 11-3. 启用向插件传递自定义选项的功能

### 问题

你想创建一个插件，并希望向其传递不同的自定义选项。

### 解决方案

有时，您希望一个插件是可定制的（即，用户可以更改或修改其某些默认值）。在本教程中，您将创建一个插件方法，定义其默认选项，并使用用户传递的选项覆盖它们（即，向插件传递不同的定制选项，使其可以在不同的选择器上重复使用）。为了创建可定制的插件，jQuery 提供了一个 `$.extend` 工具方法，用于创建插件，从而帮助增强 jQuery 的功能。

要通过可定制的插件将所需的选项应用于 HTML 元素，让我们创建一个 HTML 文件。以下是定义一个 `<div>` 元素的 HTML 代码，并且在 `<div>` 元素内部，定义了两个 `<p>` 元素，如下所示。

**Crplugin1b.html**

```
We deal with variety of products:
Mobiles
Laptops
```

您可以看到定义了一个 `<div>` 元素来显示一条消息，指示该网站销售的产品类型。定义了两个 `<p>` 元素来显示该网站销售的两种产品：手机和笔记本电脑。因为，您希望在一个 `<p>` 元素上使用默认选项应用插件函数，而在另一个 `<p>` 元素上使用用户提供的选项应用插件函数，所以为这两个 `<p>` 元素分别分配了不同的 id：`"phone"` 和 `"computer"`。

以下显示了带有 `style_products` 方法的 jQuery 插件代码。该方法包含属性的默认值，如果用户提供了值，则将这些值应用于属性。

**Jquery.crplugin1b.js**

```
(function ($) {
$.fn.style_products = function(custom) {
var settings = $.extend({
fontSize: "15px",
color : "white",
fontStyle: "bold",
background : "blue"
}, custom);
return this.css({
fontSize: settings.fontSize,
color: settings.color,
fontStyle: settings.fontStyle,
background: settings.background
});
};
}(jQuery));
```

您可以在代码中看到，默认设置分别指定字体大小为 15px、字体样式为粗体、背景色为蓝色、文字颜色为白色。如果用户提供了任何属性值（即字体大小、颜色、字体样式或背景颜色），则该属性的默认值将被用户指定的值覆盖。

以下是调用插件默认和可定制功能的 jQuery 代码。

**Crplugin1bjq.js**

```
$(document).ready(function() {
$("#computer").style_products();
$("#phone").style_products({
fontSize: "25px",
color: "red",
fontStyle: "italic",
background: "yellow"
});
});
```

该方法可以被调用来应用默认属性，也可以应用定制的属性。代码中的第一条语句调用了插件的 `style_products` 方法。默认属性被应用于 id 为 `computer` 的元素上（即“Laptops”文本以粗体白色显示，字体大小为 15px，背景颜色为蓝色）。为了了解用户如何在属性中提供定制值，`style_products()` 方法被调用于 id 为 `phone` 的 `<p>` 元素上。对于“Mobiles”文本，应用了用户指定值的属性。因此，“Mobiles”文本以红色斜体显示，字体大小为 25px，背景颜色为黄色（见图 11-3）。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig3_HTML.jpg](img/192218_2_En_11_Fig3_HTML.jpg)

**图 11-3** 应用属性后，文本“Mobiles”以字体大小 25px、斜体字体样式和黄色背景显示，并且文本颜色为红色。“Laptops”以字体大小 15px、粗体样式、蓝色背景和白色文字颜色显示。

## 使用插件修改内容

您可以使用插件覆盖任何 HTML 元素的样式属性。例如，您可以更改或追加文本（即，可以通过插件修改 HTML 元素的内容）。

为了向任何 HTML 元素追加文本，插件的方法被修改如下。

**Jquery.crplugin1b.js**

```
(function ($) {
$.fn.style_products = function(custom) {
var settings = $.extend({
product_name: 'Refrigerators',
fontSize: "15px",
color : "white",
fontStyle: "bold",
background : "blue"
}, custom);
return this.append(", "+settings.product_name).css({
fontSize: settings.fontSize,
color: settings.color,
fontStyle: settings.fontStyle,
background: settings.background
});
};
}(jQuery));
```

您可以看到一个用户自定义的属性 `product_name` 被设置为默认值 `Refrigerators`；用户总是可以通过提供此属性的期望值来更改其默认值。当返回 `this` jQuery 对象时，您会追加一个逗号（`,`）和赋给 `product_name` 属性的值。因此，`Refrigerators` 文本被追加到应用了该插件方法的 HTML 元素上。

您在 HTML 文件中有两个 `<p>` 元素，因此，对一个 `<p>` 元素应用带有默认值的插件方法，对第二个 `<p>` 元素应用带有用户值的插件方法。通过这样做，您可以看到插件方法在默认选项和用户值上的效果。

以下是应用带有默认选项和定制选项的插件方法的 jQuery 代码。

**Crplugin1bjq.js**

```
$(document).ready(function() {
$("#computer").style_products();
$("#phone").style_products({
product_name:'AirConditioners',
fontSize: "25px",
color: "red",
fontStyle: "italic",
background: "yellow"
});
});
```

`style_products` 方法被应用于 id 为 `computer` 的 `<p>` 元素，且没有提供任何属性的值。因此，`style_products()` 方法对其属性使用了默认值。`Refrigerators` 被追加到 id 为 `computer` 的 `<p>` 元素的文本中（即，`Laptops` 被修改为 `Laptops, Refrigerators`），如图 11-4 所示。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig4_HTML.jpg](img/192218_2_En_11_Fig4_HTML.jpg)

**图 11-4** 文本被修改为 `Laptops, Refrigerators`，并且 `AirConditioners` 被追加到 `Mobiles` 之后。

用户提供了 `AirConditioners` 值作为 `product_name` 属性。`AirConditioners` 被追加到 id 为 `phone` 的 `<p>` 元素的文本中。因此，段落文本显示为 `Mobiles, AirConditioners`。（见图 11-4）。

## 使用插件

jQuery 在 [`https://plugins.jquery.com`](https://plugins.jquery.com) 上有一个庞大的插件库。这些插件中的大多数都包含指向演示、示例、代码和文档的链接。此注册表中的插件都托管在 GitHub ([`http://github.com`](http://github.com)) 代码仓库中。GitHub 会追踪插件的流行度。我将演示使用几个插件的最快方法，并介绍其中一些方法的使用。我建议您参考此处讨论的插件的官方文档以获取完整的信息。

在代码中使用插件非常简单：下载并解压。将插件的 `.js` 和 `.css` 文件复制到您网站的文件夹中。一旦您将插件放入网站的目录中，您就可以在网页上引用它。请确保在主 jQuery 源文件之后、调用该插件的 jQuery 脚本之前引用该插件。

### 11.5

#### 11-4. 使用 Magnific Popup 插件显示图片轮播

Magnific Popup 由 Dmitry Semenov 开发。它是一个非常轻量且对移动设备友好的灯箱和模态对话框插件，专注于为用户提供最佳性能以及在任意设备上（适用于 jQuery 或 Zepto.js）的最佳体验。通过此插件，可以显示带有动画效果的图片、视频、谷歌地图和相册。您可以在 [`https://plugins.jquery.com/magnific-popup/`](https://plugins.jquery.com/magnific-popup/) 找到关于 Magnific Popup 的完整信息。该页面展示了演示、下载、文档、主页等链接。点击“Download now”链接即可下载代码。一个 zip 格式的代码包会被下载到您的电脑上。解压文件后，从 `dist` 文件夹中，将 `jquery.magnific-popup.js` 和 `magnific-popup.css` 文件复制到您网站的文件夹中。

## 问题

您希望使用 Magnific Popup 插件以图片轮播的形式显示某些图片和视频。

## 解决方案

您将一步步学习如何使用 Magnific Popup 插件制作图片轮播。首先，制作一个单张图片的小型图片弹出效果，然后增加图片数量。最后，您将学习制作一个完整的图片轮播，它不仅能显示图片，还能显示视频。使用 Magnific Popup 插件的最简单示例是显示一个超链接，点击后以动画效果打开关联的图片。以下是显示指向图片文件超链接的 HTML 代码。

### Usingpopup.html

```html
<a class="test-popup-link" href="images/chip.jpg">打开弹窗</a>
```

您可以看到，`magnific-popup.css` 插件提供的 CSS 样式表已与 `jquery.magnific-popup.js` 文件一起包含在 HTML 代码中。同时，您可以看到创建了一个“打开弹窗”超链接；它指向 `images` 文件夹中的 `chip.jpg`。`<a>` 元素被赋予了 `test-popup-link` 类，以便在 jQuery 代码中访问它，并自动应用插件 `magnific-popup.css` 文件中提到的 CSS 样式。

## 注意

我在本程序中使用了一些图片。不要忘记将本书代码包中提供的 `images` 文件夹复制到您网站的文件夹中。

以下是将插件方法应用于 HTML 文件中定义的超链接的 jQuery 代码。

### Usingpopupjq.js

```javascript
$(document).ready(function() {
  $('.test-popup-link').magnificPopup({
    type: 'image'
  });
});
```

您可以看到，对带有 `test-popup-link` 类的超链接，应用了插件的 `magnificPopup()` 方法，并将 `type` 属性设置为 `"image"` 值。结果，网页上出现一个“打开弹窗”链接，如图 11-5(a) 所示。当用户点击该超链接时，链接的图片会在一个对话框中弹出，右上角带有一个关闭按钮（见图 11-5(b)）。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig5_HTML.jpg](img/192218_2_En_11_Fig5_HTML.jpg)

**图 11-5** (a) “打开弹窗”链接出现在网页上。(b) 链接的图片作为对话框弹出

如果您想显示两张或更多图片，则需要为每个图片创建指向其对应图片的超链接。以下是执行此操作的 HTML 代码。

### Usingpopup.html

```html
<div class="parent-container">
  <a href="images/preprocessor.jpg">预处理芯片</a>
  <a href="images/risc_chip.jpg">RISC 芯片</a>
  <a href="images/cisc_chip.jpg">CISC 芯片</a>
</div>
```

您可以在 HTML 代码中看到，定义了三个超链接，每个都指向位于 `images` 文件夹中的对应图片。所有三个超链接都嵌套在 `<div>` 元素内部。为了使 `<div>` 元素及其超链接能够被插件方法访问，`<div>` 元素被赋予了 `parent-container` 类。为了将插件方法应用于包含超链接的 `<div>` 元素，jQuery 代码修改如下。

### Usingpopupjq.js

```javascript
$(document).ready(function() {
  $('.parent-container').magnificPopup({
    delegate: 'a', // 点击它时弹窗将会打开
    type: 'image'
  });
});
```

您可以在 jQuery 代码中看到，对 `parent-container` 类的 `<div>` 元素，应用了 `magnificPopup` 方法，并将 `delegate` 属性设置为 `'a'`，`type` 属性设置为 `"image"` 值。

结果，三个超链接出现在屏幕浏览器窗口的左上角。每个超链接都会打开其指向的相应图片（见图 11-6(a)）。点击一个超链接会在一个弹出窗口中显示其图片，右上角带有一个关闭按钮，如图 11-6(b) 所示。关闭对话框后，焦点回到超链接上，您可以点击任何其他超链接来查看其关联的图片。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig6_HTML.jpg](img/192218_2_En_11_Fig6_HTML.jpg)

**图 11-6** (a) 三个超链接出现在屏幕左上角 (b) 点击一个超链接会在弹出窗口中显示其图片

在之前的程序中，点击一个超链接会使关联的图片显示在一个弹出对话框中，您可以关闭它。关闭对话框后，您可以点击另一个超链接来查看另一张图片。现在，让我们看看如何为弹出对话框添加上一页和下一页按钮，以便您可以轻松导航到任何图片。假设您想要显示两个图片库。第一个图片库显示两张图片。第二个图片库显示两张图片和一个视频。HTML 代码修改如下。

### Usingpopup.html

```html
<div class="gallery">
  <a href="images/preprocessor.jpg">预处理芯片 (图库 #1)</a>
  <a href="images/risc_chip.jpg">RISC 芯片 (图库 #1)</a>
</div>
<div class="gallery">
  <a href="images/cisc_chip.jpg">CISC 芯片 (图库 #2)</a>
  <a href="images/epic_chip.jpg">EPIC 芯片 (图库 #2)</a>
  <a href="https://www.youtube.com/watch?v=xxx">打开我的视频</a>
</div>
```

您可以看到定义了两个 `<div>` 元素，每个都被赋予了 `gallery` 类。赋予此类是为了自动应用所附 CSS 样式表中提到的相应 CSS 样式给 `<div>` 元素，并使其在 jQuery 代码中可访问。第一个 `<div>` 元素包含两个超链接，指向要在第一个图片库中显示的两张图片。第二个 `<div>` 元素包含三个超链接，其中前两个指向两张图片，第三个超链接指向要在图片库中显示的视频。以下代码用于显示图片库，这些图片库可以展示图片和视频，并且能够导航到上一个或下一个图片/视频。

### Usingpopjq.js

```javascript
$(document).ready(function() {
  $('.gallery').each(function() { // 所有图库的容器
    $(this).magnificPopup({
      delegate: 'a', // 图库项目的选择器
      type: 'image',
      gallery: {
        enabled: true
      }
    });
  });
});
```

在 jQuery 代码中，您可以看到选择了 `gallery` 类中的 `<div>` 元素。在每个元素上，都会执行回调函数中的语句。在回调函数中，对 `<div>` 元素调用 `magnificPopup` 方法，并将 `delegate` 属性设置为 `'a'`，`type` 属性设置为 `'image'`，`gallery` 属性及其 `enabled` 元素设置为 `true`。结果，两个 div 元素中的超链接出现在网页左上角边框的两行中，如图 11-7(a) 所示。您可以点击任意图库中的任意链接来弹出其图片。点击图片超链接后，它会以弹窗形式打开，如图 11-7(b) 所示。您可以看到对话框右上角有一个关闭按钮，它允许您关闭图片库并返回到顶部的超链接。同时，您还可以看到图片右侧和左侧的下一页和上一页箭头。使用这些箭头，您可以在图库中导航到其他图片。图 11-7(c) 显示了视频在图库中呈现的效果。在最后一张图片/视频上点击“下一页”按钮会显示第一张图片/视频。类似地，在第一张图片/视频上点击“上一页”按钮会显示最后一张图片或视频。

![图 11-7](img/192218_2_En_11_Fig7_HTML.jpg)

*图 11-7* (a) 两个 `div` 元素中提到的超链接出现在左上角的两行中。(b) 点击画廊中的链接，图像会在弹出窗口中打开。(c) 视频出现在画廊中。

到目前为止，你已经看到了弹出对话框和画廊中的图像。接下来，你将学习在点击图像时将其放大。为了显示图像的缩略图，HTML 代码修改如下。

`Usingpopup.html`

可以看到，创建了一个显示图像缩略图的超链接。该缩略图的文件名为 `chip3thumnail.jpg`。超链接通过 `chip3.jpg` 链接到图像的放大版本。为了应用 CSS 样式并使其在 jQuery 代码中可访问，超链接被赋予了 `image-link` 类。以下是当点击缩略图时，在弹出窗口中显示更大版本图像的 jQuery 代码。

`Usingpopupjq.js`

```javascript
$(document).ready(function() {
$('.image-link').magnificPopup({
type: 'image',
mainClass: 'mfp-with-zoom', // 此类别用于下面的 CSS 动画
zoom: {
enabled: true, // 默认情况下为 false，所以不要忘记启用它
duration: 300, // 效果的持续时间，以毫秒为单位
easing: 'ease-in-out', // CSS 过渡缓动函数
opener: function(openerElement) {
return openerElement.is('img') ? openerElement : openerElement.find('img');
}
}
});
});
```

可以看到，选择了带有 `image-link` 类的超链接，并将插件方法 `magnificPopup` 应用于它，并将 `type` 属性设置为 `image`。`mainClass` 属性被设置为 `mfp-with-zoom`，以便在缩放图像时应用动画。`zoom` 属性的 `enabled` 元素设置为 `true`，动画持续时间设置为 300 毫秒，`easing` 过渡设置为 `ease-in-out`。`opener` 属性被设置为指向一个函数，该函数返回一个布尔值，即如果操作应用于 `img` 元素，则返回 `true`。

当应用程序运行时，会显示一个缩略图图像（见图 11-8(a)）。点击缩略图会在弹出窗口中显示一个更大的版本，如图 11-8(b) 所示。

![图 11-8](img/192218_2_En_11_Fig8_HTML.jpg)

*图 11-8* (a) 显示一个缩略图图像。(b) 点击缩略图会在弹出窗口中显示其放大版本。

## 11.6 使用 iCheck 插件显示动态复选框和单选按钮

`iCheck` 是由 Damir Sultanov 开发的一个 jQuery 插件。它提供了高度可定制的复选框和单选按钮。无论移动设备还是台式机，在不同的浏览器和设备上都有相同的复选框和单选按钮。这些输入元素也适用于 iOS、Android、BlackBerry、Windows Phone 和 Amazon Kindle 等触摸设备。它支持 jQuery 和 Zepto，并提供 32 个选项来定制复选框和单选按钮、11 个回调函数来处理更改、9 个方法以编程方式进行更改，以及更多功能。

你可以在 [`https://plugins.jquery.com/icheck/`](https://plugins.jquery.com/icheck/) 找到 `iCheck` 插件的完整信息。该页面显示了演示、下载、文档、主页等链接。点击“立即下载”链接下载代码。一个 zip 格式的代码包会被下载到你的电脑上。解压文件并将 `icheck.js` 文件复制到你网站的文件夹中。从 `skins` 子文件夹中，将 `minimal`、`futurico` 和 `line` 文件夹复制到你网站的文件夹中。这些文件夹包含了应用于复选框和单选按钮样式的 CSS 文件。

### 问题

你想要显示一个显示一些食品项目和付款方式的网页。用户可以选择任意数量的食品项目和付款方式。因为用户可能会选择多个食品项目，所以食品项目通过复选框显示。因为用户只选择一种付款方式，所以付款方式通过单选按钮显示。通过应用 `iCheck` 插件，你使这些复选框和单选按钮看起来更具动态感。

### 解决方案

你想显示三个食品项目和一个包含两种付款方式的选项。以下是显示三个复选框和两个单选按钮的 HTML 代码。

`Usingicheck.html`

```html
<p>选择你的快餐食品：</p>
<label><input type="checkbox" name="food" value="Pizza"> 比萨</label>
<label><input type="checkbox" name="food" value="Hot Dog"> 热狗</label>
<label><input type="checkbox" name="food" value="Burger" checked> 汉堡</label>
<p>选择付款方式：</p>
<form id="pay">
<label><input type="radio" name="iCheck" value="Payment By Card"> 刷卡付款</label>
<label><input type="radio" name="iCheck" value="Payment By Cash" checked> 现金付款</label>
</form>
<button id="btnSubmit">Submit</button>
```

访问 `minimal` 文件夹中的 `minimal.css` 文件，以便对复选框和单选按钮应用不同的 CSS 样式。此外，在 jQuery 文件之后包含了插件的 `icheck.js` 文件。

一个 `<p>` 元素显示“选择你的快餐食品：”文本。在段落元素下方，三对 `<label>` 和 `<input>` 元素显示了三个复选框。这三个复选框的名称都是 `food`，并分别分配了 `Pizza`、`Hot Dog` 或 `Burger` 值。`checked` 属性应用于 `Burger` 复选框，使其默认显示为已选中状态。

复选框之后出现单选按钮。定义了另一个 `<p>` 元素，其文本为“选择付款方式：”。因为只能选择一个单选按钮，所以两者都必须嵌套在 `<form>` 元素内。为了在 jQuery 代码中访问，`<form>` 元素被分配了 `id` 属性 `pay`。在 `<form>` 元素内，定义了两对 `<label>` 和 `<input>` 元素来显示单选按钮及其各自的标签。因为单选按钮旨在显示不同的付款方式，所以两个单选按钮的 `value` 和标签分别设置为 `Payment By Card` 和 `Payment By Cash`。为了在 jQuery 代码中访问它们，两个单选按钮都被分配了 `name` 属性 `iCheck`。同时，`checked` 属性应用于第二个单选按钮，因为你希望默认选中它。最后，为其分配了一个 `Submit` 按钮。

以下是 jQuery 代码，用于将不同的样式和其他尺寸应用于复选框和单选按钮。

`Usingicheckjq.js`

```javascript
$(document).ready(function() {
$('input').iCheck({
checkboxClass: 'icheckbox_minimal',
radioClass: 'iradio_minimal',
increaseArea: '20%' // 可选
});
$("#btnSubmit").click(function() {
var selected = [];
$.each($("input[name='food']:checked"), function(){
selected.push($(this).val());
});
paymethod =  $('input[name="iCheck"]:checked',  '#pay').val();
selected.push(paymethod)
alert("选定的食品项目和付款方式是：" + selected.join(", "));
});
});
```

可以看到，在所有输入元素上执行了插件的 `iCheck` 方法，以将所需的 CSS 样式应用于单选按钮和复选框。

当具有 `id` 属性 `btnSubmit` 的按钮被点击时。换句话说，当点击“提交”按钮时，就会发生 `click` 事件。其回调函数被执行，其中定义了 `selected` 数组。所有被选中的复选框的值都被推入（即添加到）`selected` 数组中。无论选择了 `Pizza`、`Hot Dog` 还是 `Burger`，其值都会被添加到 `selected` 数组中。

在检查完所有的复选框后，再检查单选按钮（即检查所有名为 `iCheck` 的输入元素）。如果其中任何一个被选中，其值就会被访问并赋值给 `paymethod` 变量。回想一下，所有单选按钮都被分配了名称 `iCheck`。无论用户选中了“刷卡付款”按钮还是“现金付款”单选按钮，相应的付款方式都会赋值给 `paymethod` 变量。`paymethod` 中的值会被推入 `selected` 数组，这意味着该数组包含了用户选择的食品项目以及用户选择的付款方式。

运行应用程序时，屏幕会提示你选择任意数量的食物并选择任一支付方式，如图 11-9(a)所示。用户选择的食物和支付方式均存储于 `selected` 数组中。最后，该数组中的所有信息将通过警告对话框显示在屏幕上，如图 11-9(b)所示。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig9_HTML.jpg](img/192218_2_En_11_Fig9_HTML.jpg)

**图 11-9** (a) 显示选择食物和任一支付方式的屏幕。(b) 通过警告对话框显示所选食物和支付方式

在此 HTML 程序中，你使用了 `minimal` 文件夹中的 `minimal.css` 样式表。iCheck 插件提供了许多不同的 CSS 样式表，使复选框和单选按钮看起来既美观又富有动态感。你可以在 HTML 程序中使用 `futurico` 文件夹中的 `futurico.css` 样式表。为此，需修改 HTML 文件中的语句以包含该插件的 CSS 样式表。

```
要将 futurico.css 文件中提到的样式应用于复选框和单选按钮，你需要在 jQuery 文件中进行修改。回顾一下，在 jQuery 代码中，以下两行使用了 minimal 样式类。

checkboxClass: 'icheckbox_minimal',
radioClass: 'iradio_minimal',
```

要应用 `futurico` 样式类而非 `minimal` 样式类，请将 jQuery 代码中的上述两行修改如下。

```
checkboxClass: 'icheckbox_futurico',
radioClass: 'iradio_futurico',
```

仅此而已，无需其他更改。运行 HTML 程序后，你会发现未选中的复选框不再是白色，而是黑色。此外，选中的复选框变为绿色。类似地，单选按钮变为黑色。当选中时，单选按钮会显示一个绿色小圆圈（参见图 11-10）。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig10_HTML.jpg](img/192218_2_En_11_Fig10_HTML.jpg)

**图 11-10** 未选中的复选框为黑色，选中后变为绿色。单选按钮为黑色，选中后包含一个绿色小圆圈

iCheck 插件还在 `line` 文件夹中提供了一个名为 `line.css` 的 CSS 样式表，该样式表通常占用整行来显示复选框或单选按钮。复选框和单选按钮的标签共享同一背景（即复选框的背景色），并且其标签相同。类似地，单选按钮及其标签的背景色也相同。要正确应用样式类，`<label>` 元素必须位于复选框或单选按钮元素之后（而不是像之前那样将复选框和单选按钮嵌套在 `<label>` 元素内部）。以下是修改后的 HTML 代码。

**Usingicheck2.html**

```
Select your fast food item:

Pizza

Hot Dog

Burger
 Select the payment method:

Payment By Card

Payment By Cash

```

你可以在 HTML 代码中看到，`<p>` 元素显示提示用户选择所需食物的文本。同时请注意，`<label>` 元素紧跟复选框和单选按钮元素。其余代码与之前的 HTML 代码相同。

要应用 `line.css` 样式表文件中提到的样式类，jQuery 代码必须进行如下修改。

**Usingicheckjq.js**

```
$(document).ready(function() {
$('input').each(function(){
var self = $(this),
label = self.next(),
label_text = label.text();
label.remove();
self.iCheck({
checkboxClass: 'icheckbox_line',
radioClass: 'iradio_line',
insert: '' + label_text
});
});
$("#btnSubmit").click(function() {
var selected = [];
$.each($("input[name='food']:checked"), function(){
selected.push($(this).val());
});
paymethod =  $('input[name="iCheck"]:checked',  '#pay').val();
selected.push(paymethod)
alert("Selected food items and pay method is: " + selected.join(", "));
});
});
```

你可以在代码中看到，所有输入元素都被选中，并且对每个输入元素执行一个回调函数。在回调函数中，访问 `<label>` 元素的文本并将其赋值给 `label_text` 变量。之后，将插件的 `iCheck` 方法应用于 `<input>` 元素，在此过程中将相应的样式类应用于复选框和单选按钮元素。除此之外，还使用 `label_text` 变量中的文本定义了一个 `<div>` 元素。为了自动对其应用特定样式，`icheck_line-icon` 类被分配给该 `<div>` 元素。换句话说，每个复选框和单选按钮都被替换为一个带有特定类的 `<div>` 元素。其余代码保持不变，用于检测被选中的复选框和单选按钮，并显示通过复选框选中的食物和通过单选按钮选中的支付方式。所选选项通过警告对话框显示，如图 11-11 所示。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig11_HTML.jpg](img/192218_2_En_11_Fig11_HTML.jpg)

**图 11-11** 每个复选框和单选按钮都被替换为一个带有特定类的 `<div>` 元素。样式类应用于复选框和单选按钮元素。所选选项通过警告对话框显示

## 11.7 使用 blueimp Gallery 插件创建图片库与轮播图

blueimp Gallery 插件由 Sebastian Tschan 创建。它是一个支持触摸、响应式且可自定义的图片和视频库、轮播图及灯箱，针对移动端和桌面端应用进行了优化。它支持滑动、鼠标和键盘导航以及过渡效果等特性，且易于使用。

你可以在 [`https://plugins.jquery.com/blueimp-gallery/`](https://plugins.jquery.com/blueimp-gallery/) 找到关于 blueimp Gallery 插件的完整信息。该页面显示了演示、下载、文档、主页等链接。点击“Download now”链接下载代码。一个 zip 格式的代码包将下载到你的计算机。解压文件。从 `js` 子文件夹中，将 `blueimp-gallery.js` 文件复制到你网站的文件夹中。从 `css` 子文件夹中，将 `blueimp-gallery.css` 文件复制到你网站的文件夹中。现在，你就可以在网页上使用 blueimp Gallery 插件了。

> **注意** 我使用此插件制作食谱时使用了图片，因此你需要将本书代码包中提供的 `images` 文件夹复制到你网站的文件夹中。

### 问题

你正在学习使用 blueimp Gallery 插件制作图片轮播图，但这需要循序渐进。首先，学习制作图片库。假设你有三张图片，想要使用 blueimp Gallery 插件创建一个图片库。初始时，显示图片的缩略图。点击任意缩略图，会以图片库形式显示其大版本，并带有“上一张”和“下一张”按钮，以便导航到任意图片。同时，正在显示的图片标题会出现在图片库的左上角。

### 解决方案

假设包含缩略图和放大图的 `images` 文件夹已复制到你网站的文件夹中，请创建一个 HTML 文件，其中包含如下三个超链接。

**Usingblueimp.html**