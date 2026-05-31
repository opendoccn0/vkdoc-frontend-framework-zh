# CSS 样式表与 Blueimp Gallery 插件

CSS 样式表文件 `blueimp-gallery.css` 被包含在 HTML 代码中。`blueimp-gallery.js` 文件也被包含在 HTML 文件中。除此之外，你可以看到一个定义了 `links` id 的 `<div>` 元素。该 id 用于自动应用 CSS 样式表中提到的样式，并使其可在 jQuery 代码中访问。在这个 `<div>` 元素内部有三个超链接。这三个超链接展示了三张缩略图，并链接到它们的大图版本。所有 `<a>` 元素（即超链接）的 `title` 属性都被设置为显示这三张被展示图片的标题。

以下是显示三张缩略图并在点击任意缩略图时显示图片轮播所需的 jQuery 代码。

**使用 `blueimpjq.js`**

```js
$(document).ready(function() {
document.getElementById('links').onclick = function (event) {
event = event || window.event
var target = event.target || event.srcElement
var link = target.src ? target.parentNode : target
var options = { index: link, event: event }
var links = this.getElementsByTagName('a')
blueimp.Gallery(links, options)
}
});
```

运行程序时，你会在浏览器窗口的左上角看到三张缩略图，如图 11-12(a) 所示。点击任意图片会显示其放大版本，标题位于左上角，如图 11-12(b) 所示。图片上还有左右按钮。你可以导航到任意图片。例如，在最后一张图片上点击“下一张”按钮会再次显示第一张图片。同样地，在第一张图片上点击“上一张”按钮会显示最后一张图片。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig12_HTML.jpg](img/192218_2_En_11_Fig12_HTML.jpg)

图 11-12  
(a) 左上角显示三张缩略图。(b) 点击任意图片会显示其放大版本及标题

## 拉伸图片

有时，你可能希望在保持图片宽高比的同时，将图库中的小图片拉伸到图库容器的尺寸。为此，需要将 `blueimp-gallery-contain` CSS 类添加到 Gallery 组件中。也就是说，修改 HTML 文件中外部 `<div>` 元素的类。在 HTML 程序中，你会看到外部 `<div>` 的类是 `blueimp-gallery blueimp-gallery-controls`。为方便你参考，相关行重复如下。

```html
<div
id="blueimp-gallery"
class="blueimp-gallery blueimp-gallery-controls"
```

通过修改上述语句，将 `<div>` 元素的类更改为 `blueimp-gallery blueimp-gallery-contain`，如下所示。

```html
<div
id="blueimp-gallery"
class="blueimp-gallery blueimp-gallery-contain"
```

无需其他更改。运行程序时，你会在浏览器窗口左上角看到三张缩略图。点击任意缩略图都会放大图片，并保持其宽高比不变。图片的高度变得与图库容器的高度相等。图片上的左右按钮使你能够导航到任意图片（见图 11-13）。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig13_HTML.jpg](img/192218_2_En_11_Fig13_HTML.jpg)

图 11-13  
被点击的缩略图被完全拉伸显示

## 制作图片轮播

Blueimp Gallery 插件让你能够以最少的努力制作一个图片轮播。图片轮播会在浏览器窗口中央显示一张图片。几秒钟后，该图片自动向左滑动至浏览器窗口左边界并消失。接着，另一张图片从浏览器窗口右边界出现，向左滑动，并在浏览器窗口中央停止。再次，几秒钟后，这张图片自动向左滑动，此过程不断重复。要制作一个每张图片持续滑动的图片轮播，你需要按如下方式修改 HTML 代码。

**使用 `blueimp.html`**

按如下方式修改 html 文件。

你可以在 HTML 代码中看到，凡是使用了 `blueimp-gallery` 类的地方，都被替换为 `blueimp-gallery-carousel` 类，以便插件 CSS 样式表中提到的样式类能自动应用于图片超链接，并且相应的 jQuery 代码也能应用于它们。

为了将图片超链接转换为图片轮播，jQuery 代码需要修改如下。

**使用 `blueimpjq.js`**

```js
$(document).ready(function() {
document.getElementById('links').onclick = function (event) {
event = event || window.event
var target = event.target || event.srcElement
var link = target.src ? target.parentNode : target
var options = { index: link, event: event }
var links = this.getElementsByTagName('a')
blueimp.Gallery(links, options)
}
blueimp.Gallery(document.getElementById('links').getElementsByTagName('a'), {
container: '#blueimp-gallery-carousel',
carousel: true
})
});
```

当你运行程序时，你会发现第一张图片位于浏览器屏幕中央。几秒钟后，该图片向左滑动到浏览器左边缘并消失。第二张图片从浏览器右边缘出现，向左滑动，并在浏览器窗口中央停止。几秒钟后，这第二张图片向左滑动到浏览器窗口左边缘并消失。第三张图片从右边缘出现，向左滑动，并在浏览器窗口中央停止。此过程无限循环。

如果你点击任意图片，“上一张”和“下一张”按钮就会出现。你可以使用它们导航到任意图片（见图 11-14）。并且，当你停止导航的那一刻，图片自动滑动就会重新开始。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig14_HTML.jpg](img/192218_2_En_11_Fig14_HTML.jpg)

图 11-14  
图片一张接一张地出现在浏览器屏幕中央。点击任意图片后会出现“上一张”和“下一张”按钮

## 11.8 11-7. 使用 jQuery 验证插件验证表单

jQuery 验证插件 v1.19.3 由 jQuery 团队成员 Jörn Zaefferer 编写和维护。这个 jQuery 插件为客户端表单验证提供了一种简单的方法，并提供了多种自定义选项来满足你的需求。该插件拥有多种验证方法，用于验证电子邮件地址、URL、用户名等，并且所有方法都带有默认的英文错误提示信息以及另外 37 种语言的翻译版本。该插件还提供了一个 API 来编写你自己的验证方法。所有捆绑的

你可以在 [`https://jqueryvalidation.org`](https://jqueryvalidation.org) 找到关于 jQuery 验证插件的更多信息。该页面展示了演示、下载、文档、GitHub 仓库等链接。点击“立即下载”链接，然后点击“源代码”链接来下载代码。一个 zip 格式的代码包会下载到你的电脑上。解压该文件。从 `dist` 子文件夹中，将 `jquery.validate.js` 文件复制到你网站的文件夹中。现在，你就可以在你的网页上使用 Blueimp Gallery 插件了。



### 问题

你有一个表单，用于让用户输入姓名、电子邮件地址、URL 和评论。你想要使用 jQuery 验证插件来验证此表单。

### 解决方案

你需要一个 HTML 表单来提示用户输入姓名、电子邮件地址、URL 和评论。以下是显示一个要求用户输入此信息的表单的 HTML 代码。

**`Usingformvalidate.html`**

```html
请提供您的姓名、电子邮件地址和评论

姓名（必填，至少 2 个字符）

电子邮件（必填）

网址（可选）

您的评论（必填）
```

可以看到，表单通过 `id` 属性设置为 `commentForm`，并带有 `cmsform` 类。`id` 和 `class` 的分配是为了自动应用 CSS 样式，并使其在 jQuery 代码中可访问。在 `<form>` 元素内部，有一个 `<fieldset>` 元素用于对表单元素进行分组。此外，嵌套元素周围会绘制一个框。使用 `<legend>` 元素在框的轮廓中显示“请提供您的姓名、电子邮件地址和评论”。之后，用户所需的信息通过一对 `<label>` 和 `<input>` 元素来询问，每对元素都包裹在 `<p>` 元素中。`<label>` 和 `<input>` 元素要求用户输入姓名、电子邮件地址、用户网站的 URL 和评论。在数据必须填写的地方，`<input>` 元素使用了 `required` 属性。`minlength` 属性与 `<input>` 元素一起使用，用于询问用户名，以告知用户姓名至少需要两个字符。用于获取姓名、电子邮件地址、URL 和评论的 `<input>` 元素分别被分配了唯一的 id：`cname`、`cemail`、`curl` 和 `ccomment`。正是通过这些 id，插件方法才能验证表单的这些元素。由于 URL 输入元素被设置为可选（即用户也可以将该输入框留空），因此不对 URL 进行验证。

用于应用表单验证的 jQuery 代码如下所示。

**`Usingformvalidatejq.js`**

```javascript
$(document).ready(function() {
    $("#myform").validate({
        submitHandler: function(form) {
            form.submit();
        }
    });
});
```

可以看到，访问了 id 为 `myform` 的表单，并调用了插件的 `validate` 方法。当用户点击“提交”按钮时，`submitHandler` 会调用回调函数来提交表单。但只有当所有 `<input>` 元素都通过验证后，表单才会被提交。如果某个 `<input>` 元素不符合条件，会弹出一个对话框显示错误信息。当用户开始在 `<input>` 元素中键入内容时，该弹出对话框会自动消失。如果用户点击“提交”按钮且任何 `<input>` 元素未通过验证，则弹出框会再次出现。

运行该 HTML 程序时，底部会显示四个输入框和一个“提交”按钮。这些输入框要求用户输入姓名、电子邮件地址、URL 和评论（参见图 11-15(a)）。

![../images/192218_2_En_11_Chapter/192218_2_En_11_Fig15_HTML.jpg](img/192218_2_En_11_Fig15_HTML.jpg)

**图 11-15**
(a) 显示四个输入框和一个“提交”按钮。(b) 出现错误提示，要求姓名至少输入两个字符。(c) 输入无效电子邮件地址时出现错误提示。(d) 如果评论框为空，则出现错误提示，要求填写评论框

输入姓名时至少需要两个字符，因此如果用户在姓名框中未输入任何内容或只输入一个字符，则会弹出一个错误提示，要求至少输入两个字符（参见图 11-15(b)）。如果用户未输入电子邮件地址或输入了没有 `@` 符号的无效电子邮件地址，则会弹出一个错误提示，要求输入有效的电子邮件地址（参见图 11-15(c)）。如果 URL 框为空或输入了任何无效的 URL，则不会出现错误提示，因为未对 URL 框进行验证。由于评论框不能为空，必须输入内容，因此如果评论框为空，则会弹出一个错误提示，要求用户填写评论框（参见图 11-15(d)）。

