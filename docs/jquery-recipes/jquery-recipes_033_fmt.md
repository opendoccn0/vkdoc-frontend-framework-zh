# 对话框标题设置为“What is jQuery”，对话框不仅可以通过右上角的图标关闭，还可以在焦点位于对话框时按 `Esc` 键关闭。通过将 `draggable` 属性设置为 `false`，对话框无法通过标题栏拖动。对话框的高度设置为根据内容自动调整。对话框的宽度设置为 `200px`。对话框的高度最高可增加到 `400px`，最低可减小到 `200px`。同样，对话框的宽度最高可增加到 `300px`，最低可减小到 `150px`。关闭对话框时，可以设置以 `slideUp` 效果进行动画。此功能已被注释掉，并设置为以 `fadeOut` 效果（持续时间 `2000ms`）进行动画。对话框中设置了一个按钮，文本为 `Close`，图标为 `ui-icon-closethick`，当在该按钮上发生点击事件时，对话框将关闭。请访问此 URL 查看可用图标：[`https://api.jqueryui.com/resources/icons-list.html`](https://api.jqueryui.com/resources/icons-list.html)。对话框设置为模态对话框（即，在对话框关闭之前，用户无法与网页的任何其他部分交互）。对话框可以通过动画显示。对话框设置为以 `slideDown` 动画打开，持续时间为 `1000ms`（见图 9-11）。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig11_HTML.jpg](img/192218_2_En_9_Fig11_HTML.jpg)

**图 9-11** 对话框中显示了一个“关闭”按钮，并且对话框设置为模态对话框。

## 9.5 使用标签页（Tabs）组件

标签页用于在有限的空间内显示分类信息。它是一个包含多个面板的单一区域，点击每个面板的标题或标签页即可显示所需信息。

### 问题

您希望使用标签页组件来显示与 jQuery 简介、jQuery 特性和理解 DOM 相关的信息，点击每个标签页或面板即可显示所需信息。

### 解决方案

第一步是定义通过标签页或面板显示的内容。在此，理解使用标签页组件的要求至关重要：标签页必须位于有序列表 `<ol>` 或无序列表 `<ul>` 中。标签页标题必须包含在每个 `<li>` 元素内，并使用 `href` 属性包裹。通过标签页组件显示内容的 HTML 代码如下：

**Tabs.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Tabs Example</title>
    <link rel="stylesheet" href="//code.jquery.com/ui/1.12.1/themes/base/jquery-ui.css">
    <script src="https://code.jquery.com/jquery-1.12.4.js"></script>
    <script src="https://code.jquery.com/ui/1.12.1/jquery-ui.js"></script>
    <script>
    $(function() {
        $( "#showinfo" ).tabs();
    });
    </script>
</head>
<body>

<div id="showinfo">
    <ul>
        <li><a href="#tab1">jQuery Intro</a></li>
        <li><a href="#tab2">Features</a></li>
        <li><a href="#tab3">Understanding DOM</a></li>
    </ul>
    <div id="tab1">
        <p>jQuery is a lightweight cross-platform JavaScript library. Because of its easy to use syntax, jQuery has made it quite easy to include JavaScript on any web site.</p>
    </div>
    <div id="tab2">
        <p>jQuery has not only simplified the complex coding but also has reduced the size of code as well. Below are the features of jQuery:</p>
        <ul>
            <li>It has huge number of plug-in enabling you to add additional features to your web page and develop the apps compatible to different platforms.</li>
            <li>Its API is fully documented making it easy to use and access its full features</li>
            <li>Its learning curve is very easy. Because it uses CSS and HTML, so it is every easy to learn its concepts.</li>
        </ul>
    </div>
    <div id="tab3">
        <p>DOM provides a representation of the HTML elements as a network of objects i.e. a tree of elements on the page.<br>
        Here, &lt;html&gt; is the ancestor or parent of all the elements on the web page. That is, all the elements are descendants or children of &lt;html&gt;.</p>
    </div>
</div>

</body>
</html>
```

您可以在 HTML 代码中看到，定义了一个 `id` 为 `showinfo` 的 `<div>` 元素。正是通过这个 `id`，jQuery 代码将访问该 `<div>` 元素，并将标签页组件与之关联。为了定义标签页或面板的标题，定义了一个包含三个 `<li>` 元素的无序列表 `<ul>`，每个 `<li>` 元素中嵌套了一个带有 `href` 属性的锚点 `<a>` 元素，用于将标签页或面板的标题与其各自的内容链接起来。锚点元素被设置为指向 `tab1`、`tab2` 和 `tab3` 这三个 `id`。这意味着，当单击任何锚点元素时，它将搜索具有指定 `id` 的元素并导航到该元素。这三个 `<li>` 元素分别设置为显示面板标题“jQuery Intro”、“Features”和“Understanding DOM”。

为了定义单击任何标签页或面板标题时要显示的内容，定义了三个 `id` 分别为 `tab1`、`tab2` 和 `tab3` 的 `<div>` 元素。也就是说，当单击带有 `href` 属性的任何锚点元素时，它将实现导航到其 `id` 与该锚点元素指向的 `id` 相匹配的 `<div>` 元素。`<div>` 元素使用 `<p>` 元素、`<ul>` 元素等来以所需格式显示其内容。

为了将 `<div>` 元素与标签页组件关联并通过其面板显示内容，需要以下 jQuery 代码：

**Tabsjq.js**

```javascript
$(document).ready(function() {
    $( "#showinfo" ).tabs();
});
```

访问了 `id` 为 `showinfo` 的 `<div>` 元素，并设置标签页组件通过 `<div>` 元素中定义的 `<ul>` 元素来显示面板标题。此外，带有 `href` 属性的锚点元素被链接到相应的 `<div>` 元素，以便在单击任何面板标题时显示信息，如图 9-12 所示。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig12_HTML.jpg](img/192218_2_En_9_Fig12_HTML.jpg)

**图 9-12** 标签页组件设置为显示面板标题，并显示被点击面板的信息。

### 配置标签页的选项

以下是可用于配置标签页组件的属性：

*   `active`：确定启动时哪个标签页保持激活状态。默认值为 `0`。

*   `collapsible`：如果此选项设置为 `true`，再次选择已选中的标签页将使其取消选中。如果此选项设置为 `false`，选择已选中的标签页不会取消选中它。默认值为 `false`。

*   `disabled`：用于禁用所需的标签页。例如，如果此选项设置为 `[1,2]`，它将禁用前三个标签页。默认值为 `false`。
*   `event`：您可以选择激活标签页的事件。事件可以是 `mouseover`、`mouseout`、`click` 等。默认事件是 `click`。
*   `heightStyle`：确定标签页组件的高度。以下是有效的选项：
    *   `"auto"`：所有标签页的高度将设置为与最高标签页的高度相等。
    *   `"fill"`：所有标签页的高度将基于标签页父元素的高度。
    *   `"content"`：标签页的高度将足以容纳其内容。
*   `hide`：确定隐藏标签页的动画。默认值为 `null`。
*   `show`：确定显示标签页所需的动画。默认值为 `null`。

要根据您的要求配置标签页组件，需要设置其不同的属性，因此 jQuery 代码修改如下：

**Tabs1jq.js**

```javascript
$(document).ready(function() {
    $( "#showinfo" ).tabs({
        active: 1,
        collapsible: true,
        //disabled: [1,2]
        event: "mouseover",
        heightStyle: "content"
    });
});
```

第二个面板默认在启动时处于激活状态。选择某个面板的标题时，该面板将被选中；再次选择活动面板的标题时，该面板将取消选中。第二个和第三个面板可以通过如上代码所示的 `disabled` 属性来禁用。但由于你希望所有面板都处于活动状态，因此 `disabled` 属性被注释掉了。要选择任意面板，你无需点击该面板；只需将鼠标悬停在其标题上即可，因为 `event` 属性被设置为 `mouseover`。面板的高度被设置为足以显示其内容。运行 HTML 程序后，你会得到如图 9-13 所示的标签部件来显示内容。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig13_HTML.jpg](img/192218_2_En_9_Fig13_HTML.jpg)

图 9-13 标签部件已设置用于显示内容

## 9.6 总结

在本章中，你学习了如何使用 jQuery UI 提供的不同部件。你学习了如何选择日期以及使用日期选择器部件格式化该日期。此外，你还了解了如何配置日期选择器部件并对其应用样式。接着，你学习了如何利用自动完成部件，在输入框中输入任何字符时显示建议。此外，你还学习了通过使用折叠面板和标签部件，以分类形式显示大量数据。除了显示所需内容外，你还学习了如何配置折叠面板和标签部件。同时，你还学习了通过可关闭对话框向用户显示信息。

下一章将向你展示实现 AJAX 的过程，使你的网页响应更迅速。你将学习从服务器返回单行和多行文本、使用 JSON 返回名称/值对、返回简单的 JSON 对象以及从服务器返回显示图像的 JSON 对象。你还将学习如何使用 AJAX 将字符串转换为大写、如何通过 AJAX 请求获取所选产品的价格，以及如何使用 AJAX 验证用户身份。