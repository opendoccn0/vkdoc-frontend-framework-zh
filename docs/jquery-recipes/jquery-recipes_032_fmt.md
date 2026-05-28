# 图 9-7

在配置自动完成部件时，第一个食物条目会自动获得焦点。它被定位在输入框的右下角显示。

## 9.3 使用折叠面板

折叠面板是一种可折叠内容面板的组合，其中一次只能展开一个面板来显示其内容，因此它非常适合在较小的空间内展示大量信息。

### 问题

你希望在较小的空间内介绍产品及其特性。你希望用最小的篇幅介绍 jQuery、解释其特性，并讲解 DOM 和选择器。折叠面板可以高效地完成此任务。

### 解决方案

要展示关于 jQuery 及其特性，以及 DOM 和选择器的内容，请使用以下 HTML 代码：

`Accordion.html`

```
jQuery Intro

jQuery is a lightweight cross-platform JavaScript library. Because of its easy to use syntax, jQuery has made it quite easy to include JavaScript on any web site.

Features

jQuery has not only simplified the complex coding but also has reduced the size of code as well. Below are the features of jQuery:

It has huge number of plug-in enabling you to add additional features to your web page and develop the apps compatible to different platforms.
Its API is fully documented making it easy to use and access its full features
Its learning curve is very easy. Because it uses CSS and HTML, so it is every easy to learn its concepts.

Understanding DOM

DOM provides a representation of the HTML elements as a network of objects i.e. a tree of elements on the page.  
Here,  is the ancestor or parent of all the elements on the web page. That is, all the elements are descendants or children of .

Selectors

As the name suggests, the jQuery selectors helps in finding a DOM (Document Object Model) element in an HTML document based on id, name, types, attributes, class  etc.
```

一个 `<div>` 元素被赋予了 `id` 属性 `accordion`。它可以是任意 ID。正是通过这个 ID 来访问 `<div>` 元素。使用 `<h3>` 元素作为内容面板的标题，使用 `<div>` 元素来定义该内容面板的文本。`<div>` 元素内部可以包含 `<p>` 元素、`<ul>` 元素或任何其他 HTML 元素来表示其文本。因此，在最外层的 `<div>` 元素内部，有四对 `<h3>` 和 `<div>` 元素，分别用于定义内容面板的标题和文本。这四个 `<h3>` 元素包含的文本分别是 `jQuery Intro`、`Features`、`Understanding DOM` 和 `Selectors`，它们最终会成为内容面板的标题。

用于调用折叠面板（即，使不同的 `<div>` 元素以可展开和可折叠的内容面板形式呈现）的 jQuery 代码如下：

`Accordionjq.js`

```
$(document).ready(function() {
$( "#accordion" ).accordion();
});
```

折叠面板在上例中是在 ID 为 `accordion` 的 `<div>` 元素上调用的。你将得到四个内容面板及其相应的文本。单击某个内容面板的标题，该面板将展开以显示其内容。其余的内容面板将自动折叠（参见图 9-8）。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig8_HTML.jpg](img/192218_2_En_9_Fig8_HTML.jpg)

**图 9-8** 折叠面板显示四个内容面板，活动的那个内容面板以展开形式显示。

### 配置折叠面板

以下是可用于配置折叠面板的选项：

*   `active`: 确定哪个面板应被设置为活动或打开状态。面板从零开始编号。如果想从最后一个面板向前选择，则使用负值。默认值为 `0`。如果 `collapsible` 选项设置为 `true`，可以将其设置为 `false` 来折叠所有面板。

*   `animate`: 用于使面板具有动画效果。可以将此选项设置为 `false` 来禁用动画，或者以毫秒为单位指定动画持续时间并使用默认的缓动函数。

*   `disabled`: 通过将布尔值设置为 `true` 来禁用折叠面板。

*   `event`: 确定需要在标题上执行哪个事件以触发所需操作。默认事件是 `click`（点击）。可以使用 `mouseover`（鼠标悬停）、`mouseout`（鼠标移出）等。甚至可以使用空格分隔多个事件。

*   `collapsible`: 确定是否所有部分（包括活动部分）都可以关闭。默认值为 `false`。

*   `header`: 表示标题元素的选择器。记住，内容面板必须是紧跟在标题后面的兄弟元素。

*   `heightStyle`: 确定折叠面板及其面板的高度。有效选项为：

    *   `"auto"`: 所有面板的高度将被设置为与最高面板的高度相同。

    *   `"fill"`: 所有面板的高度将基于折叠面板父元素的高度来确定。

    *   `"content"`: 面板的高度将足够容纳其内容。

*   `icons`: 确定标题中使用的图标类型。可以将此选项设置为 `false` 以使标题中没有图标。默认值为：

```
{
"header": "ui-icon-triangle-1-e",
"activeHeader": "ui-icon-triangle-1-s"
}
```

要配置折叠面板，你需要对其应用不同的属性，如下列 jQuery 代码所示：

`Accordion1jq.js`

```
$(document).ready(function() {
$( "#accordion" ).accordion({
active: 3,
animate: 1000,
disabled: false,
event: "mouseover",
collapsible: true,
heightStyle: "content",
header: "h3",
icons: { "header": "ui-icon-arrowthick-1-s", "activeHeader": "ui-icon-arrowthick-1-n" }
});
});
```

默认情况下，你将第四个内容面板设置为活动状态（即，运行 HTML 程序时，第四个内容面板 `Selectors` 将以展开形式显示其内容，而其余内容面板将显示为折叠状态）。每当任何内容面板展开或折叠时，都会以动画形式发生，并伴有 1000 毫秒的延迟。通过将 `disabled` 属性设置为 `false` 来启用折叠面板。你无需点击内容面板的标题即可展开或折叠它；只需将鼠标悬停在内容面板的标题上就足以展开或折叠它，因为 `event` 属性设置为 `mouseover`。通过将 `collapsible` 属性设置为 `true`，内容面板在其标题栏被悬停时会展开，再次悬停时会折叠。内容面板的高度设置为其内容的高度（即，内容面板的高度足以完全显示其内容）。HTML 文件中的所有 `<h3>` 元素都被设置为表示标题（即，内容面板的标题栏）。当内容面板处于折叠状态时，标题（即内容面板标题栏）的图标变为 `ui-icon-arrowthick-1-s`。当内容面板处于活动状态（即展开）时，标题的图标变为 `ui-icon-arrowthick-1-n`。访问此 URL 可查看可用的图标：[`https://api.jqueryui.com/resources/icons-list.html`](https://api.jqueryui.com/resources/icons-list.html)。

运行 HTML 程序后，正如预期的那样，第四个内容面板将显示为活动状态（参见图 9-9(a)）。你可以悬停在任何内容面板上以展开它，并可以再次悬停以折叠它（参见图 9-9(b)）。同时，注意内容面板展开和关闭时的图标。图标会根据需要发生变化。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig9_HTML.jpg](img/192218_2_En_9_Fig9_HTML.jpg)

**图 9-9** (a) 第四个内容面板处于活动状态并呈展开形式。(b) 活动和非活动内容面板的图标已更改。

## 9.4 使用对话框

对话框是一个浮动框，用于向用户显示特定信息。它有一个标题和一个用于关闭对话框的`x`图标。对话框可以通过其标题栏移动，也可以通过拖拽边框调整大小。如果对话框缩小到无法显示全部内容，滚动条会自动出现。

### 问题

你希望借助对话框向用户显示某些内容，用户阅读信息后可将其关闭。

### 解决方案

要定义对话框的标题并通过它显示文本，HTML 代码如下：

**Dialog.html**

```
jQuery is a lightweight cross-platform JavaScript library. Because of its easy to use syntax, jQuery has made it quite easy to include JavaScript on any web site. It has not only simplified the complex coding but also has reduced the size of code as well. Below are the features of jQuery.
```

在上面的 HTML 代码中，你看到定义了一个`<div>`元素，其标题为 **jQuery 简介**。此标题将成为对话框的标题。为了让 jQuery 代码能够访问该`<div>`元素，为其分配了 id `jquery_intro`。在`<div>`元素内部有一个`<p>`元素，其中包含要通过对话框显示的文本。要调用对话框并将其与 id 为`jquery_intro`的`<div>`元素关联，需要编写如下 jQuery 代码：

**Dialogjq.js**

```
$(document).ready(function() {
$( "#jquery_intro" ).dialog();
});
```

可以看到，对话框被调用并与 id 为`jquery_intro`的`<div>`元素建立了关联。运行 HTML 程序后，会显示出对话框，其中显示了通过嵌套在`<div>`元素内的`<p>`元素定义的文本，如图 9-10。你可以随时使用对话框右上角的图标将其关闭。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig10_HTML.jpg](img/192218_2_En_9_Fig10_HTML.jpg)

**图 9-10** 显示指定文本的对话框

### 配置对话框的选项

你可以使用以下属性根据需要配置对话框：

* `appendTo`：用于将对话框附加到指定元素。使用`appendTo`选项时，对话框需要处于关闭状态。

* `title`：用于指定对话框的标题。默认值为`null`。如果未指定标题，则使用与选择器关联的标题。

* `autoOpen`：决定应用程序启动时对话框是打开还是关闭。如果将此选项设置为`false`，对话框将保持关闭状态，直到调用`open()`方法才会打开。默认值为`true`。

* `buttons`：决定在对话框上显示的按钮类型。你可以指定按钮的标签、图标以及当该按钮发生任何事件时要触发的回调函数。在对话框中，你可以拥有多个按钮，以数组形式呈现。

* `closeOnEscape`：默认情况下，此选项设置为`true`，这意味着当用户焦点在对话框上并按`Esc`键时，对话框将关闭。如果你不希望按`Esc`键时关闭对话框，可以将此选项设置为`false`。

* `draggable`：默认情况下，此选项为`true`，允许通过标题栏拖拽对话框。若要使其不可浮动，请将此选项设置为`false`。

* `height`：用于指定对话框的高度。默认值为`auto`，这意味着对话框的高度将设置为适应其内容。你也可以指定对话框的初始高度（以像素为单位）。

* `width`：用于指定对话框的宽度。默认值为`300 像素`。

* `hide`：用于指定对话框关闭时隐藏的方式。你可以指定关闭时所需的动画类型以及持续时间。如果不指定持续时间，动画将以默认持续时间执行。默认值为`true`，意味着对话框将以默认持续时间和默认缓动效果淡出。如果你为此选项赋值为布尔值`false`，则表示对话框将立即关闭，没有任何动画。

* `maxHeight`：决定对话框在调整大小时能达到的最大高度。默认值为`false`（即对话框可以调整到任意所需高度）。

* `maxWidth`：用于指定对话框可以调整到的最大宽度。默认值为`false`。

* `minHeight`：用于指定对话框可以调整到的最小高度（即对话框高度不能小于指定的值）。默认值为`150px`。

* `minWidth`：用于指定对话框可以缩小到的最小宽度。默认值为`150px`。

* `modal`：此选项可以设置为`true`，使对话框成为模态对话框。模态对话框会阻止你在关闭对话框之前与页面的其他部分进行交互。默认值为`false`。

* `resizable`：此选项决定对话框是否可以调整大小。默认值为`true`。如果将此选项设置为`false`，则对话框的高度和宽度无法更改。

* `show`：决定对话框是立即显示还是通过动画缓慢显示。如果此选项的值设置为`false`，对话框将立即打开。如果此选项设置为`true`，对话框将以默认持续时间和缓动效果淡入。你也可以指定动画、其持续时间和缓动效果。默认动画被视为`fadeIn`。如果未指定持续时间和缓动，则使用默认的持续时间和缓动效果。

要配置对话框，可以像下面的 jQuery 代码所示那样设置其不同属性：

**Dialog1jq.js**

```
$(document).ready(function() {
$( "#jquery_intro" ).dialog({
title: "What is jQuery",
closeOnEscape: false,
draggable: false,
height: "auto",
width: 200,
minHeight: 200,
maxHeight: 400,
minWidth: 150,
maxWidth: 300,
//  hide: "slideUp",
hide: { effect: "fadeOut", duration: 2000 },
buttons: [
{
text: "Close",
icon: "ui-icon-closethick",
click: function() {
$( this ).dialog( "close" );
}
}
],
modal: true,
//show: true
show: { effect: "slideDown", duration: 1000 }
});
});
```