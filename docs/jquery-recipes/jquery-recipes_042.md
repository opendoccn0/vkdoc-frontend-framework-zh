# `Distinguishhtmljq.js`

```
$(document).ready(function() {
$('p.feature1').addClass('greencolor');
$('.feature2').addClass('highlight');
$('h1.feature3').addClass('redandbold');
});
```

### 工作原理

第一条语句将 `greencolor` 中定义的属性**仅**应用于属于 `feature1` 类的段落元素（即，以 `<p class="feature1">` 标签开头的元素）。第二条语句将 `highlight` 样式规则中定义的属性应用于 `feature2` 类中的任何 HTML 元素。在 HTML 文件中，有一个段落元素和一个 `h1` 元素属于 `feature2` 类（由 `<p class="feature2">` 和 `<h1 class="feature2">` 标签表示），因此此规则中定义的属性将应用于这两个元素。第三条语句将 `feature3` 样式规则中定义的属性**仅**应用于属于 `feature3` 类的 `h1` 元素。输出结果如图 12-1 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig1_HTML.jpg](img/192218_2_En_12_Fig1_HTML.jpg)

**图 12-1** 对 `<p>` 和 `<h1>` 标签应用不同的类

## 12.2 为嵌套在另一个元素内部的元素应用样式

### 问题
有时，`span` 元素嵌套在具有特定 `id` 或 `class` 的另一个 HTML 元素内部，你需要为这个嵌套的 `span` 元素应用样式。

### 解决方案
在以下 HTML 文件中，你定义了一个属于 `feature` 类的段落元素。在此段落元素中，你定义了一个 `span` 元素。

