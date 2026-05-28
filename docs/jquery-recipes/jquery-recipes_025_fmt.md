# 创建了一个带有 `slideshow` id 的 `<div>` 元素。在该 `<div>` 元素内部，定义了一个带有 `scroll` id 的无序列表元素。为 `<div>` 和 `<ul>` 元素分配这些 id，是为了能在 jQuery 代码中访问它们。通过 `<ul>` 元素中的五个列表项来显示五张图片。

为了对图片、无序列表和 `<div>` 元素应用样式，定义了以下样式类：

`Animation3style.css`

```css
img{
width: 300px;
height: 200px;
padding: 10px;
margin: 10px;
}
#scroll{
list-style: none;
width: 320px;
height: 1000px;
margin: 0;
padding: 0;
}
#slideshow {
width: 320px;
height: 220px;
border: 5px solid red;
overflow: hidden;
margin: auto;
display: block;
}
```

图片被设置为以 300 像素宽、200 像素高显示。图片的内边距和外边距均设为 10 像素。回想一下，内边距是指元素与其边框之间的间距，而外边距则是元素周围的间距（即两个元素边框之间的间距）。

在 id 为 `scroll` 的无序列表中，列表项的默认标记（默认为 `disc`）被设置为 `none`（即列表项不显示任何标记）。虽然图片设置为在 300 像素宽度内显示，但为了让图片及其内边距一同显示，`<ul>` 元素的宽度被设为 320 像素。共有五张图片，每张高 200 像素，因此 `<ul>` 元素的高度被设为 1000 像素。该无序列表的外边距和内边距均被设为 0 像素。

包含 `<ul>` 列表的 `<div>` 元素的宽度和高度分别被设为 320 像素和 220 像素。这样做是因为希望一次只显示一张图片。图片周围显示一条 5 像素厚的红色边框。利用 `overflow` 属性，设置为一次只显示一张图片，超出给定宽度和高度的任何图片将被裁剪。`<div>` 元素被设置为以块级方式显示（即其内的图片将在新行上显示，并占据分配给它的全部宽度）。

使图片在框中逐个滚动的 jQuery 代码如下：

`animation3jq`

```javascript
$(document).ready(function() {
var imageslide = function() {
$("#slideshow").children("ul").animate({
"margin-top": -1000}, 4000, function() {
$('#slideshow').append($('#scroll').clone());
$('#scroll').css({ "margin-top": 0 });
});
imageslide();
}
imageslide();
});
```

定义了一个名为 `imageslide` 的函数。该函数使无序列表中的所有列表项（即所有图片）以动画形式缓慢向上滚动，直到顶部外边距达到 -1000 像素。回想每张图片高度为 200 像素，因此所有图片将逐个向上滚动，直到顶部外边距变为 -1000 像素（即最后一张，也就是第五张图片向上滚动时）。之后，会创建克隆（即 id 为 `scroll` 的 `<ul>` 元素内所有列表项的副本），并将其追加到 id 为 `slideshow` 的 `<div>` 元素中。追加列表项的副本是为了让图片能够无限地持续向上滚动。`<ul>` 元素的顶部外边距被设为 0 像素。该函数被递归调用，以便 `<ul>` 元素内的图片再次向上滚动，直到顶部外边距变为 -1000 像素。该函数将持续递归调用，使图片连续不断地向上滚动（参见图 7-3 ）。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig3_HTML.jpg](img/192218_2_En_7_Fig3_HTML.jpg)

图 7-3 图片连续向上滚动

## 7.4 垂直显示图片，每张图片依次替换

### 问题

你有几张图片，希望它们全部垂直显示。除此之外，你希望它们每隔几秒就更换位置。也就是说，所有图片都显示出来，每张图片按顺序被下一张替换。

### 解决方案

通过无序列表的列表项来定义图片的 HTML 代码如下所示。为了产生滚动效果并应用样式，无序列表被包含在一个 `<div>` 元素中。

`Animation4.html`

定义了一个 id 为 `slideshow` 的 `<div>` 元素。在该 `<div>` 元素内，定义了一个 id 为 `scroll` 的 `<ul>` 元素。在无序列表中定义了多个列表项，每个列表项包含一张图片。也就是说，通过无序列表中的五个列表项来显示五张图片。

以下是对图片、无序列表和 `<div>` 元素应用样式的层叠样式表文件：

`Animation4style.css`

```css
img{
width: 300px;
height: 200px;
padding: 10px;
margin: 10px;
}
#scroll{
list-style: none;
width: 320px;
height: 1000px;
margin: 0;
padding: 0;
}
#slideshow {
width: 320px;
height: 1000px;
border: 5px solid red;
overflow: hidden;
margin: auto;
display: block;
}
```

图片被设置为以 300 像素宽、200 像素高显示。为了让图片之间有合适的间距，内边距和外边距均设为 10 像素。因为想显示所有图片，无序列表的宽度和高度分别被设为 320 像素和 1000 像素。无序列表中不设置间距，因为图片之间已有足够的间距。`<div>` 元素的宽度和高度分别被设为 320 像素和 1000 像素。同时，在 `<div>` 元素（即图片周围）绘制了一条 5 像素厚的红色实线边框。`<div>` 元素被设置为以块级方式显示，它将占据整个可用宽度。

用于垂直显示所有图片并使其按顺序被下一张替换的 jQuery 代码如下：

`Animation4jq.js`

```javascript
$(document).ready(function() {
setInterval(function() {
$("#slideshow ul li:first").animate({
"scrollTop": 200}, 400, function(){
$("#scroll").find('li:last').after($('li:first', "#scroll"));
});
},1000);
});
```

在这段 jQuery 代码中，使用了 `scrollTop` 属性和 `after()` 方法，因此在理解 jQuery 代码之前，我们先快速了解一下它们。

### `scrollTop` 属性

用于指定元素应垂直滚动的像素数。此外，此属性还可用于返回元素已垂直滚动的像素数。

**语法：**

```javascript
element.scrollTop
```

此代码返回 `scrollTop` 属性（即元素已垂直滚动的像素数）。

```javascript
element.scrollTop = pixels
```

此代码设置 `scrollTop` 属性。

### `after()`

用于在所选元素之后插入指定的元素。

**语法：**

* `element` 表示要插入的元素。

* `function(index)` 表示返回要插入内容的函数。`index` 位置表示集合中的元素。

```javascript
$(selector).after(element,function(index))
```

你可以在 jQuery 代码中看到，定义了一个函数，并将其设置为每 1000 毫秒执行一次。第一个图片（包含在第一个列表元素中）被设置为垂直向上滚动 200 像素。当第一个图片向上滚动后，它被添加到最后一个列表项的后面。现在第二个图片变成了第一个图片，因为第一个图片已向上滚动，从顶部消失，并被追加到了底部。该函数再次被调用，当前位于顶部的图片向上滚动，并被追加到最后一项。当前最后一个列表项是第一个图片，因此第二个图片被追加在第一个图片之后。此过程无限持续（参见图 7-4 ）。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig4_HTML.jpg](img/192218_2_En_7_Fig4_HTML.jpg)

图 7-4 图片向上滚动。向上滚动的图片被追加到最后一张图片之后

## 7.5 制作新闻滚动条

### 问题

你有一段文字，希望它像屏幕上的新闻滚动条一样滚动显示。当鼠标悬停在文字上时，滚动停止；当鼠标移开时，新闻再次开始滚动。

### 解决方案

# 滚动新闻实现

你将使用一个 `<p>` 元素来显示文本。为了实现滚动效果，它会被嵌套在一个 `<div>` 元素中。以下是实现此功能的 HTML 代码：

`Scrollingnews.html`

```
jQuery 是一个开源项目，遵循 MIT 许可协议，允许在任何网站上免费使用，如有需要，还可以根据 GNU 公共许可协议重新授权，以包含在其他 GNU 许可的开源项目中。
它拥有庞大的用户和贡献者社区，每天都在使其变得更好。社区发布了大量关于其错误修复和功能增强的帖子。
它拥有海量的插件，使您能够为网页添加额外功能，并开发兼容不同平台的应用程序。
其 API 文档完善，易于使用和访问其全部功能。
```

定义了一个 `<div>` 元素，并为其分配了一个名为 `scroller` 的类。在该 `<div>` 元素内部，是包含特定文本（即你想要滚动的新闻）的 `<p>` 元素。`<p>` 元素被分配了 `scroll` 这个类。

为了对段落和 `<div>` 元素应用样式，在层叠样式表文件 `scrollingnewsstyle.css` 中定义了一些样式类，内容如下：

`Scrollingnewsstyle.css`

```
.scroller {
width: 200px;
height: 400px;
overflow: hidden;
margin: auto;
padding:10px;
position: relative;
border: 1px solid;
}
.scroll {
position: relative;
}
```

`<div>` 元素的宽度和高度分别设置为 `200px` 和 `400px`。超出给定宽度和高度的内容将被裁剪。`<div>` 元素与浏览器窗口之间的 `margin`（外边距）设置为 `auto`（即由浏览器决定间距）。`<div>` 元素周围绘制了 `1px` 厚度的边框。`<div>` 和 `<p>` 元素的 `position` 属性都设置为 `relative`，以便可以看到 `top` 属性（通过 jQuery 代码应用）产生的效果。

使新闻滚动并在鼠标悬停时停止滚动的 jQuery 代码如下：

`Scrollingnewsjq.js`

```
$(document).ready(function() {
$('.scroller').append($('.scroll').clone());
var scroll = function(content) {
$('.scroll').animate({
top: -400
}, 4000, function() {
$('.scroll').css({
top: 0
});
scroll($(this));
});
$('.scroll').hover(function() {
$('.scroll').stop(true, false);
});
$(".scroll").mouseleave(function(){
scroll();
});
}
scroll();
});
```

在这段 jQuery 代码中，使用了 `stop()` 方法，因此我们首先来了解其用法。

### `stop( )`

停止所选元素当前正在运行的动画。

**语法：**

- `stop_queued` 是一个布尔值。这里传入 `true` 以停止排队的动画。默认值为 `false`。

- `complete_all` 是一个布尔值。这里传入 `true` 以立即完成所有动画。默认值为 `false`。

```
$(selector).stop(stop_queued,complete_all)
```

运行应用程序后，`<p>` 元素中的所有文本如图 7-5(a) 所示。会创建 `scroll` 类 `<p>` 元素的一个克隆（即副本），并将其附加到 `scroller` 类的 `<div>` 元素中。定义了一个名为 `scroll` 的函数。在该函数内，设置 `scroll` 类的 `<p>` 元素进行动画处理（即向上滚动，直到其位置位于 `<div>` 元素顶部边缘上方 `400px` 处）。此向上滚动将以 `4000` 毫秒持续时间的动画形式发生（见图 7-5(b)）。之后，`<p>` 元素的位置被设置为距离 `<div>` 元素顶部边缘 `0px`。此函数被递归调用，以使过程持续进行（即 `<div>` 元素中可见的任何文本都会向上滚动，使其顶部边缘到达 `<div>` 元素顶部边缘上方 `400px` 处）。滚动上来的文本会附加到底部，然后过程继续。

当鼠标指针悬停在 `<p>` 元素上时，会调用 `stop()` 方法，该方法会停止 `<p>` 元素上当前正在运行的动画。

当鼠标指针移开 `<p>` 元素时，会再次调用 `scroll()` 函数，以继续滚动 `<p>` 元素。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig5_HTML.jpg](img/192218_2_En_7_Fig5_HTML.jpg)

图 7-5 (a) 显示 `<p>` 元素中的所有文本。(b) 文本向上滚动

## 7.6 悬停时逐一显示图像

### 问题

你有几张图像需要显示，并且希望一张一张地展示。先显示第一张图像，当你悬停其上时，希望它淡出，同时另一张图像淡入。然后，希望第二张图像在悬停时淡出，第三张图像淡入，以此类推。最后一张图像显示后，希望第一张图像重新出现。

### 解决方案

创建一个 HTML 文件，以超链接形式显示所有五张图像，这样如果访问者点击图像，他们将被导航到目标网站，该网站显示图像所代表对象的完整信息。目前，假定目标网站为任意一个假设的网站。HTML 文件如下：

`showimageonhover.html`

所有锚点元素都被分配了类名 `imge`，以便自动应用在外部样式表（`style.css`）中定义的类选择器 `.imge` 中的样式属性。类名也用于标识要应用 jQuery 代码的元素。此外，所有图像都被指定了相同的宽度和高度（`300px`），以使其外观统一。样式表代码如下：

`stylesliding.css`

```
.imge{
position:absolute;
top:10px;
left:10px;
}
```

使一幅图像缓慢淡出（变为不可见）并被另一幅缓慢淡入（变为可见）的图像取代的 jQuery 代码如下：

`showimageonhoverjq.js`

```
$(document).ready(function() {
$(".imge").hide();
$('.imge:first').fadeIn('slow');
$('.imge').hover(
function(){
$(this).fadeIn('slow');
},
function(){
var next = ($(this).next().length) ? $(this).next() :$('.imge:first');
$(this).fadeOut('slow');
next.fadeIn('slow');
}
);
})
```

### 工作原理

你的目标是在鼠标悬停时，让同一位置的一张图片被另一张图片替换。因此，你需要使用 `position` 属性，并将类选择器 `.imge` 设置为 `absolute`，以精确定义图片在网页上显示的位置。同时，将 `top` 和 `left` 属性设置为 `10px`，确保图片显示在距浏览器窗口顶部和左侧边界 `10px` 的位置。

现在来看 jQuery 代码本身，你首先将所有图片设置为不可见，因为你希望它们一张一张地出现。接着，你让所有 `imge` 类 HTML 元素中的第一个元素缓慢地出现在网页上。也就是说，（所有图片中的）第一张图片会在网页打开时缓慢出现。这是将首先出现在网页上的初始图片。完成这一步后，你将 hover 事件附加到所有图片（所有属于 `imge` 类的 HTML 元素）上。

在 hover 事件中，当鼠标悬停在图片上时，你让当前图片缓慢出现。当鼠标指针从当前显示的图片上移开时，你会看到下一张图片将要被显示。你首先检查自己是否不在最后一张图片上（对于 `imge` 类的元素），然后将序列中的下一张图片赋值给变量 `next`。如果你在最后一张图片上，则将第一张图片（属于 `imge` 类的 HTML 元素）赋值给变量 `next`。换句话说，变量 `next` 被设置为指向序列中的下一张图片，或者第一张图片（如果你已经到达了 `imge` 类的最后一张图片）。

一旦你决定了接下来要显示的图片，当前可见的图片就会缓慢淡出。最后，变量 `next` 中的图片（指向序列中的下一张图片）被设置为在网页上缓慢出现（淡入）。初始时，你在屏幕上得到五张图片中的第一张，如图 7-6 所示。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig6_HTML.jpg](img/192218_2_En_7_Fig6_HTML.jpg)

**图 7-6** 网页加载时显示的第一张图片

当鼠标悬停在该图片上时（即，将鼠标移到图片上然后移开），序列中的下一张图片会缓慢出现，如图 7-7 所示。类似地，所有图片将一张一张地显示。当显示到最后一张图片时，第一张图片会再次出现。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig7_HTML.jpg](img/192218_2_En_7_Fig7_HTML.jpg)

**图 7-7** 悬停时第一张图片被序列中的下一张图片替换

### 制作幻灯片

那么，让我们来制作一个幻灯片。你将显示一张图片，点击它时，它会被序列中的另一张图片替换，以此类推。你只需要对前面的 jQuery 代码做一处修改：不是将 `hover` 事件，而是将 `click` 事件（即，`mousedown` 事件）附加到图片上。jQuery 代码如下：

`slideshowjq.js`

```
$(document).ready(function() {
$(".imge").hide();
var next;
$('.imge:first').fadeIn('slow');
$('.imge').on("mousedown", function(event) {
$(this).fadeIn('slow');
next = ($(this).next().length) ? $(this).next() :$('.imge:first');
$(this).fadeOut('slow');
next.fadeIn('slow');
event.preventDefault();
});
});
```

可以看到，所有图片初始都设置为不可见。第一张图片通过淡入效果变为可见。一个 `mousedown` 事件被附加到图片上，如果点击事件发生在任何一张图片上，就会获取序列中的下一张图片并存储在变量 `next` 中。之前可见的图片会通过淡出效果缓慢变为不可见，而序列中的下一张图片（存储在变量 `next` 中）则通过淡入效果变为可见。为了防止点击图片时跳转到目标网页，使用了事件对象（由 JavaScript 自动传递给事件处理函数）的 `preventDefault` 方法。

## 7.7 分页显示图片

### 问题

你有一个包含多张图片的网页，并且希望按页显示它们，每页可以包含一张或多张图片（取决于网页空间）。在图片上方，你想要用数字来表示页码。你希望选中的页码所对应的图片显示在屏幕上。

### 解决方案

创建一个 HTML 文件来定义你想要显示的五张图片。同时，由于你希望图片充当超链接，将访问者导航到目标网页（该网页将显示关于所选图片的更详细信息），你需要将 `img` 元素嵌套在 `a` 元素内。HTML 文件如下：

`imagespagewise.html`

你可以在 HTML 页面中看到，所有 `img` 元素都被赋予了相同的宽度和高度 `150px`，以保证外观统一，并且 `a` 元素指向某个假设的网站，当选择任何图片时，访问者将被导航到此网站。

现在，让我们在外部样式表文件 `stylepagewise.css` 中定义 CSS 类：

`stylepagewise.css`

```
.page{
margin:5px;
}
.hover{
color: blue ;
background-color:cyan
}
```

将图片分页并显示选中页面图片的 jQuery 代码如下：

`imagespagewisejq.js`

```
$(document).ready(function() {
var $pic = $('#images a');
$pic.hide();
var imgs = $pic.length;
var next=$pic.eq(0);
next.css({'position': 'absolute','left':10});
next.show();
var $pagenumbers=$('');
for(i=0;i'+(i+1)+'').appendTo($pagenumbers);
}
$pagenumbers.insertBefore(next);
$('.page').hover(
function(){
$(this).addClass('hover');
},
function(){
$(this).removeClass('hover');
}
);
$('span').on("mousedown", function(event){
$pic.hide();
next=$pic.eq($(this).text()-1);
next.show();
});
});
```

### 工作原理

CSS 类 `.page` 包含样式属性 `margin`，其值设置为 `5px`，用于定义页码之间的间距；而类 `.hover` 包含两个属性 `color` 和 `background-color`，分别设置为蓝色和青色，用于在鼠标指针移到页码上时更改页码的前景色和背景色。

现在来看 jQuery 代码本身。首先，检索出嵌套在 ID 为 `images` 的 `div` 元素中的所有锚元素（即锚元素中包含的所有图片），并将其存储在变量 `$pic` 中。对象 `$pic` 包含所有图片。然后，隐藏所有图片并设置一些变量：图片的数量存储在变量 `imgs` 中，`$pic` 对象中的第一张图片存储在变量 `next` 中。

对于存储在变量 `next` 中的第一张图片，使用 `.css()` 方法应用一些样式属性。将 `position` 属性设置为 `absolute`，`left` 属性设置为 `10px`，从而使存储在变量 `next` 中的图片出现在距浏览器窗口左边框 10px 的位置。完成后，让变量 `next` 中的图片在屏幕中可见，并定义一个变量 `$pagenumbers`，并将一个 ID 为 `pages` 的 `div` 元素赋值给它。

然后使用 `for` 循环创建若干个类为 `page` 的 `span` 元素（数量与图片数量一致）。`span` 元素中的文本为 1, 2...（用作页码）。这些 `span` 元素被赋予类名 `page`，以便在类选择器 `.page`（在 `style.css` 文件中）中定义的属性能够自动应用于它们。将这些 `span` 元素追加到之前赋值给变量 `$pagenumbers` 的、ID 为 `pages` 的 `div` 元素中。

整个包含有 `span` 元素（包含页码）的、ID 为 `pages` 的 `div` 元素被插入到通过变量 `next` 显示的第一张图片之前。当鼠标指针移到页码上时，对页码（类为 `page` 的 `span` 元素）应用和移除 CSS 类 `hover`。然后，需要将 `mousedown` 事件附加到这些 `span` 元素（即页码）上。

在这里，将包括用户选择某个页码时当前显示的那一张在内的所有图片都隐藏起来。最后，根据所选页码的值，从 `$pic` 对象（包含一个图片数组）中获取对应的图片；将其存储在变量 `next` 中，并显示该变量 `next` 中获取到的图片。

执行 jQuery 代码后，初始状态下第一张图片会显示在其上方的页码列表中，如图 7-8 所示。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig8_HTML.jpg](img/192218_2_En_7_Fig8_HTML.jpg)

*图 7-8 – 第一张图片及其上方的页码列表*

选中某个页码后，对应页码的图片将显示出来，如图 7-9 所示。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig9_HTML.jpg](img/192218_2_En_7_Fig9_HTML.jpg)

*图 7-9 – 点击页码 4 后显示的图片*

## 7.8 图片双向滑动切换

### 问题

你希望在网页上一个不可见窗口内显示几张图片，并在图片下方放置左右箭头按钮。期望实现的效果是：当按下左箭头按钮时，图片向左滑动（使之前隐藏的图片向左滚动显示）；当按下右箭头按钮时，所有图片向右滚动，显示隐藏的图片。

### 解决方案

创建一个 HTML 文件来定义你想要显示的图片。图片嵌套在 ID 为 `images` 的 `div` 元素中（用于通过 jQuery 代码应用样式和代码），而该 `div` 元素又嵌套在 ID 为 `scroller` 的 `div` 元素中。你要创建的 HTML 文件如下所示：

`shufflingeither.html`

图片被包含在锚元素内，以便访问者导航到目标网页，查看所选图片的详细信息。暂时将目标网站假设为某个虚拟网站。包含 `img` 元素的锚元素被嵌套在两个 `div` 元素中，一个在另一个内部。外层 `div` 元素被赋予 ID `scroller`，内层 `div` 元素被赋予 ID `images`。对外层 `div` 元素应用样式属性来定义不可见窗口的宽度，即决定一次能看到多少张图片。对内层 `div` 元素应用样式属性来决定完整图片块的总宽度。所有图片都被赋予相同的宽度和高度（150px），以保持外观一致。此外，使用 `img` 元素来显示左右箭头按钮。这些 `img` 元素分别被赋予类名 `leftarrow` 和 `rightarrow`，以便类选择器中定义的样式属性可以应用于它们。两个箭头嵌套在 ID 为 `direction` 的 `div` 元素中。在样式表 `styleshufflingeither.css` 中为 `div` 元素和 `img` 元素定义样式属性，如下所示：

`styleshufflingeither.css`

```css
#scroller {
position: relative;
height:150px;
width: 460px;
overflow:hidden;
margin:auto;
}
#images{
width: 770px;
}
#images a img { border:0; position:relative;}
#direction
{
width: 460px;
margin:auto;
}
.leftarrow{margin-top:10px;}
.rightarrow{margin-left:300px;margin-top:10px;}
```

用于在选择左右箭头图片时使图片滚动的 jQuery 代码如下所示：

`shufflingeitherjq.js`

```javascript
$(document).ready(function() {
var $wrapper=$('#scroller a img');
var leftanimator = function(imgblock) {
imgblock.animate({left:-310 }, 2000);
}
var rightanimator = function(imgblock) {
imgblock.animate({left:0 }, 2000);
}
$('.leftarrow').on("mousedown", function(event){
leftanimator($wrapper);
event.preventDefault();
});
$('.rightarrow').on("mousedown", function(event){
rightanimator($wrapper);
event.preventDefault();
});
});
```

### 工作原理

在 `style.css` 文件中，可以看到 ID 选择器 `#scroller` 包含了设置为 `relative` 的 `position` 属性，这是实现图片滚动（当为图片分配与其当前位置相关的某个位置时，图片便会滚动）的必要条件。高度和宽度分别设置为 `150px` 和 `460px`。`460px` 的宽度是为了能同时显示最多三张图片（该宽度包含三张各为 `150px` 的图片宽度，以及它们之间的间隔空间）。`overflow` 属性设置为 `hidden`，以使超出此不可见窗口宽度的图片区域隐藏起来。`margin` 属性设置为 `auto`，以使水平滚动条出现在浏览器窗口宽度的中央。

ID 选择器 `#images` 包含了将应用于内部 `div` 元素的宽度属性。该宽度属性设置为 `770px`，这是所有希望在滚动条中显示的图片的总宽度（加上图片之间的间距）。此处的宽度属性决定了希望在水平滚动条中看到的图片数量。此外，样式表包含一个类型选择器 `#images a img`，用于将样式属性应用于嵌套在锚点元素内部的 `img` 元素，而该锚点元素又被包裹在 ID 为 `images` 的 HTML 元素中。你会注意到，`images` 的 `border` 属性设置为 `0`（以使图片边框不可见），并且 `position` 属性设置为 `relative` 以实现图片滚动。

ID 选择器 `#direction` 包含了将应用于左右箭头图片块（block）的样式属性。`width` 属性设置为 `460px`，指定了此块（包含两个箭头图片）可占据的最大宽度；`margin` 值设为 `auto`，使得该块（两个图片）出现在浏览器窗口的中央，位于图片块的正下方。

类选择器 `.leftarrow` 包含了自动应用于左箭头图片的属性。其 `margin-top` 属性设置为 `10px`，以使左箭头与其上方的图片块保持 `10px` 的距离。同时，类选择器 `.rightarrow` 包含了自动应用于右箭头图片的样式属性。其 `margin-left` 属性设置为 `300px`，以使右箭头图片在分配的 `460px` 宽度内右对齐；`margin-top` 属性设置为 `10px`，以使其与上方的图片块保持 `10px` 的距离。

现在来看本方案中的 jQuery 代码，你会注意到，所有嵌套在 ID 为 `scroller` 的 `div` 元素的锚点元素内部的图片都被检索出来，并存储在一个名为 `$wrapper` 的变量中。接着，定义一个名为 `leftanimator` 的函数，它接受参数 `imgblock`，使该图片块缓慢向左滚动，并在距离左边界 `-310px`（即左边界内 `310px` 处）的位置停下。结果是，图片块左侧的两张图片消失在不可见窗口的左边界内，使得右侧原本隐藏的两张图片变得可见。

`rightanimator` 方法接受参数 `imgblock`，使该图片块缓慢向右滚动，并在距离左边界 `0px` 的位置停下。也就是说，它让图片块向右边界滚动，并在该块的第一张图片变得可见时停止。当不可见窗口中能看到前三张图片时，滚动停止。它使得右侧的两张图片变得不可见。

接下来，将一个鼠标按下（mousedown）事件绑定到左箭头图片上。当在该图片上发生鼠标按下（即鼠标点击事件）时，会调用 `leftanimator` 函数，并将包含所有五张图片块的 `$wrapper` 变量传递给它，该变量会被赋值给函数参数 `imgblock`。该函数使图片块向左滚动，显示最后三张图片。同时，会调用事件对象的 `preventDefault` 方法，以避免导航至该图片（嵌套在锚点元素内）所指向的目标网站。

最后，给右箭头图片附加一个 `mousedown` 事件，当鼠标点击事件在该图片上发生时，会调用 `rightanimator` 函数，并将包含全部五张图片的 `$wrapper` 变量传递给它，该变量将赋值给其参数 `imgblock`。该函数使图片块向右滚动，使前三张图片重新出现在屏幕上。调用事件对象的 `preventDefault` 方法来避免导航到图片（嵌套在锚点元素内）所指向的目标网站。最初，前三张图片以及它们下方的左右箭头会显示出来，如图 7-10 所示。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig11_HTML.jpg](img/192218_2_En_7_Fig11_HTML.jpg)

**图 7-11** 选择左箭头后图片向左滚动

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig10_HTML.jpg](img/192218_2_En_7_Fig10_HTML.jpg)

**图 7-10** 最初显示三张图片，底部有左右箭头。选择左箭头按钮后，图片将向左滚动，您将能看到（五张图片块中的）最后三张图片，如图 7-11 所示。

类似地，如果您选择右箭头按钮，图片将向右滚动，使前三张图片重新出现。

## 7.9 编写一个摆式滚动器

### 问题

您有一个包含五张图片的图片块，您希望它能这样工作：最初，五张图片中的三张出现在一个不可见窗口中。然后这些图片应向左滚动并消失在窗口之外，就像它们在秋千上摆动一样。当最后一张图片也消失时，您希望图片从左侧边框出现并向右边框滚动（使最后一张图片首先出现，接着是第四张，依此类推）。所有图片将向右滚动并从窗口消失。当第一张图片消失时，您希望图片再次向左边框滚动，并且此过程持续进行。

### 解决方案

让我们创建一个 HTML 文件来定义您想要显示的图片。这些图片嵌套在 ID 为 `images` 的 `div` 元素内部（以便通过 jQuery 代码应用样式和代码），而该 div 又嵌套在 ID 为 `scroller` 的 `div` 元素内部。HTML 文件如下：

`pendulum.html`

图片被包裹在锚点元素内，以便将访问者导航到目标网页，以显示所选中图片的详细信息。目前，请将目标网站假设为某个虚拟网站。

包含 `img` 元素的锚点元素被包裹在两个 `div` 元素中，一个在另一个内部。外部 `div` 元素被分配 ID `scroller`，内部 `div` 元素被分配 ID `images`。在外部 `div` 元素上，应用样式属性来定义不可见窗口的宽度；也就是说，它决定了您一次想看到多少张图片。在内部 `div` 元素上，您应用样式属性来决定整个图片块的总宽度。所有图片都被分配了相同的宽度和高度（150px），以使它们具有统一的外观。

在本食谱中，您将使用与食谱 7-8 中相同的样式表 `styleshufflingeither.css`，来为 `div` 元素和 `img` 元素应用样式属性。

使图片像钟摆一样滚动的 jQuery 代码如下所示：

**pendulumjq.js**

```javascript
$(document).ready(function() {
var $wrapper=$('#scroller a img');
var left_rightanimator = function() {
$wrapper.animate(
{left:-770}, 5000,
function() {
$wrapper.animate({left:465 }, 5000);
left_rightanimator();
}
);
}
left_rightanimator();
});
```

### 工作原理

您可以在 `style.css` 文件中看到，ID 选择器 `#scroller` 包含一个设置为 `relative` 的 `position` 属性——这是使图片滚动的必要条件（当您为图片分配相对于其当前位置的某个位置时，图片会滚动）。高度和宽度分别设置为 150px 和 460px。

需要 460px 的宽度才能一次最多显示三张图片（该宽度包括三张宽度为 150px 的图片的宽度，以及它们之间的一些间距）。`overflow` 属性被设置为 `hidden`，以使落在该不可见窗口宽度之外的图片区域不可见。`margin` 属性被设置为 `auto`，以使水平滚动条出现在浏览器窗口宽度的中心。

ID 选择器 `#images` 包含应用于内部 `div` 元素的 `width` 属性。该宽度属性设置为 770px，这是您希望在滚动条中显示的所有图片的宽度总和（图片之间有一些距离）。此处的宽度属性决定了您希望在水平滚动条中看到的图片数量。

此外，样式表包含一个类型选择器 `#images a img`，用于将样式属性应用于嵌套在锚点元素内的 `img` 元素，而该锚点元素又包含在 ID 为 `images` 的 HTML 元素中。它包含一个设置为 `0` 的 `border` 属性（以使图片边框不可见）和一个设置为 `relative` 的 `position` 属性，以使图片滚动。

现在来看 jQuery 代码，所有嵌套在锚点元素和 ID 为 `scroller` 的 `div` 元素中的图片都被检索出来并存储在 `$wrapper` 变量中。也就是说，`$wrapper` 变量包含整个五张图片块。

接下来，您定义一个名为 `left_rightanimator` 的函数，该函数将图片块向（不可见窗口的）左边界动画移动，并在距离左边界 -770px 处停止（即，从左边界向内 770px），这将使整个五张图片块消失（回想一下，每张图片宽 150px，图片之间有一些间距）。因此，图片块再次被设置为从左边界出现，并被设置为向右动画移动（使最后一张图片首先出现），当第一张图片也从窗口（从右边界）消失时，滚动停止，此时距离左边界 465px，也就是第一张图片也在不可见窗口的右边界消失时。

此方法的最后一个动作是对 `left_rightanimator()` 函数进行递归调用，以使图片块持续左右滚动。最后，您调用 `left_rightanimator()` 函数来启动整个过程。

图片向左边界滚动、消失，然后从左边界重新出现，并向右边界滚动。在向左滚动时，最后两张图片会显示出来，如图 7-12 所示。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig12_HTML.jpg](img/192218_2_En_7_Fig12_HTML.jpg)

**图 7-12** 图片向左滚动并消失

## 7.10 使用数组滚动图片

### 问题

您有一个包含五张图片的图片块，您希望它能这样工作：最初，五张图片中的三张出现在不可见窗口中。然后这些图片应向左边界滚动（使最后两张隐藏的图片出现在不可见窗口中）。所有图片都应消失在左边界之外。您希望借助数组来实现这一点。

### 解决方案

您将使用与食谱 7-9 中相同的 HTML 文件和样式表文件 `styleshufflingeither.css`。使每张图片向左边界滚动并逐一消失的 jQuery 代码如下：

**scrollingusingarraysjq.js**

```javascript
$(document).ready(function() {
var $pic = $('#scroller a img');
var imgs = $pic.length;
var next;
for (var i=0;i<imgs;i++){
next=$pic.eq(i);
scroll(next);
};
});
function scroll(im)
{
im.animate({'left': -770}, 5000);
};
```

此处，你首先获取 ID 为 `scroller` 的 `div` 元素内所有锚点元素中嵌套的图片，并将其存储在变量 `$pic` 中。此时 `$pic` 是一个包含五张图片的数组。接着，你计算出 `$pic` 数组中图片的数量并将该数值存储在 `imgs` 变量中。在 `for` 循环中，你从 `$pic` 数组中依次获取每张图片并赋值给变量 `next`。换言之，所有图片将被逐一分配给变量 `next`。为了实现滚动效果，你调用了 `scroll()` 函数，并将存储在变量 `next` 中的图片传递给它（即，将变量 `next` 赋值给其参数 `im`）。

在 `scroll()` 方法中，图片被设置为向左移动，并在距离左边界 -770 像素处停止（即向左移动 770 像素），使得最后一张（第五张）图片也完全消失。滚动过程中的图片效果可能如图 7-13 所示。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig13_HTML.jpg](img/192218_2_En_7_Fig13_HTML.jpg)

**图 7-13** 所有图片向左滚动

## 在一张图片之上滚动另一张图片

假设你想调整上述方案，让三张图片静止不动，而第四张图片在这三张图片之上滚动。实现该方案的 jQuery 代码如下：

**scrollingimageoverjq.js**

```javascript
$(document).ready(function() {
var $pic = $('#scroller a img');
var next;
next=$pic.eq(3);
scroll(next);
});
function scroll(im)
{
im.animate({'left': -770}, 5000);
};
```

可以看到，在第四条语句中，变量 `next` 被赋值为 `$pic` 数组中的第四张图片（索引位置为 3），并传递给 `scroll()` 函数，使其在其他图片上方滚动。初始状态下，可见窗口内显示三张图片，如图 7-14 所示。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig14_HTML.jpg](img/192218_2_En_7_Fig14_HTML.jpg)

**图 7-14** 网页加载时的初始图片

第四张图片从右侧边界开始，在（可见窗口的）左边界方向滚动，并覆盖前三张图片，如图 7-15 所示，该图中第四张图片正位于第二和第三张图片之上。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig15_HTML.jpg](img/192218_2_En_7_Fig15_HTML.jpg)

**图 7-15** 一张图片在其他图片上方向左滚动

## 仅滚动鼠标悬停的图片

初始状态下，可见窗口内显示三张图片。你希望实现这样的功能：鼠标悬停在任意一张图片上，该图片就会向左滚动并消失。jQuery 代码如下：

**scrollingimagehoveredjq.js**

```javascript
$(document).ready(function() {
var $pic = $('#scroller a img');
$pic.hover(
function(){
$(this).animate({'left': -770}, 5000);
});
});
```

可以看到，第三条语句将 hover 事件绑定到图片集合（存储在 `$pic` 数组中），在其事件处理函数中，你将悬停的图片向左移动，并在距离左边界 –770 像素处停止（即向左移动 770 像素），使其完全不可见。如果将鼠标悬停中间图片，它将开始向左滚动，如图 7-16 所示。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig16_HTML.jpg](img/192218_2_En_7_Fig16_HTML.jpg)

**图 7-16** 鼠标悬停的图片开始向左滚动

当中间图片完全滚动至左边界后，图片中间会出现一个空白区域，如图 7-17 所示。

![../images/192218_2_En_7_Chapter/192218_2_En_7_Fig17_HTML.jpg](img/192218_2_En_7_Fig17_HTML.jpg)

**图 7-17** 中间图片向左滚动后形成的空白

## 淡出并替换图片

初始状态下，可见窗口内显示三张图片。你希望鼠标悬停在任意图片上时，该图片以淡出效果逐渐消失，其位置由下一张图片填补（使隐藏的图片显示出来）。jQuery 代码如下：

`fadingoutreplacingjq.js`

```javascript
$(document).ready(function() {
var $pic = $('#scroller a img');
$pic.hover(
function(){
$(this).fadeOut(5000);
});
});
```

一个 hover 事件被绑定到变量`$pic`（即包含五张图片的数组）。在该 hover 事件的事件处理函数中，你让鼠标悬停的图片在 500 毫秒内淡出。当图片完全消失的那一刻，`$pic`数组中的下一张图片会填充空白区域。初始状态下，窗口内显示三张图片，如图 7-16 所示。当鼠标悬停在第一张图片上时，它会慢慢淡出，其位置将被序列中的下一张图片占据。

## 图片左移、右移与中间图片淡出

让我们以一个更具创意性的修改来结束这组示例，以便让你进一步了解在掌握了滚动和淡出的核心解决方案后还有哪些可能性。假设初始状态下，可见窗口内显示三张图片，你希望第一张图片向左滚动并消失，第三张图片向右滚动并消失，而中间的图片保持原位并慢慢淡出。本次的 jQuery 代码如下：

`scrollingleftrightjq.js`

```javascript
$(document).ready(function() {
var $pic = $('#scroller a img');
$pic.eq(0).animate(
{'left': -155}, 5000,
function(){
$pic.eq(2).animate(
{'right': -155}, 5000,
function(){
$pic.fadeOut(5000);
}
);
}
);
});
```

所有嵌套在 ID 为`scroller`的锚点元素中的图片元素被获取并存储在变量`$pic`中。第一张图片（`$pic`数组中索引为 0 的图片）被设置为向左移动，并在距离左边界-155 像素处停止（即向左移动 155 像素），这足以让宽度为 150 像素的图片完全消失。类似地，第三张图片被设置为向右移动，并在距离右边界-155 像素处停止（即向右移动 155 像素），使其消失。剩余的中间图片被设置为在 5000 毫秒内慢慢淡出。

## 7.11 总结

在本章中，你学习了如何显示无限左右滑动的图片。你还学习了如何让球体弹跳。你学习了如何在盒子内水平及垂直滑动图片。最后，你学习了如何制作新闻滚动条。在下一章中，你将学习表格。你将学习如何对表格进行排序、筛选所需信息、对表格内容进行分页等。