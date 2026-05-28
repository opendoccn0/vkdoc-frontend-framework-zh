# 1.20

## 1-17. 为不同 HTML 元素分配相同类名并应用样式

### 问题

你想为两个 HTML 元素分配相同的类名，并为其应用样式。这两个元素可以是一个段落和一个 `h1` 元素。

### 解决方案

我们来看一下以下 HTML 文件，其中类名 `features` 被分配给了段落和 `h1` 元素：

**assignsameclass.html**

```
<html>
<head>
<title>JQuery 示例</title>
</head>
<body>
<p class="features">样式让格式化工作变得更加轻松高效。</p>
<h1 class="features">为了让网站外观更具吸引力，样式被广泛使用。</h1>
<p>使用 jQuery</p>
</body>
</html>
```

要为上述 HTML 文件中类名为 `features` 的元素应用样式，可以创建内容如下的外部样式表（`style.css`）：

```
.features{color:green;font-style:italic}
```

如果你希望样式规则通过 jQuery 代码（而非自动）应用于 HTML 元素，则需要在样式表中为样式规则指定其他名称。

```
.highlight{color:green;font-style:italic}
```

然后，你需要编写以下 jQuery 代码：

**sameclassjq.js**

```
$(document).ready(function() {
$('.features').addClass('highlight');
});
```

### 工作原理

在 HTML 文件中，段落和 `h1` 元素都属于类 `features`。在最终的样式表中，样式规则的选择器是 `.highlight`，这意味着该规则中定义的属性将应用于所有属于类 `highlight` 的 HTML 元素。该样式规则定义了两个属性：`color` 和 `font-style`，这些属性会应用绿色和斜体样式。

上述 jQuery 代码会为所有类名为 `features` 的 HTML 元素设置 CSS 类 `highlight`。输出结果如图 1-20 所示。

![../images/192218_2_En_1_Chapter/192218_2_En_1_Fig20_HTML.jpg](img/192218_2_En_1_Fig20_HTML.jpg)

**图 1-20** 应用于 `<p>` 和 `<h1>` 标签的相同类