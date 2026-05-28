# `Stylenestedjq.js`

```javascript
$(document).ready(function() {
$('p.feature').addClass('greencolor');
$('p.feature span').addClass('highlight');
});
```

## 工作原理

首先，我们来看看如何定义 CSS 样式。

```css
.feature{property:value; property:value;...}
```

它定义了一种可以应用于任何带有 `class="feature"` 的 HTML 元素的样式。

```css
.feature span {property:value; property:value;...}
```

它定义了一种可以应用于嵌套在任何带有 `class="feature"` 的 HTML 元素内部的 `span` 元素的样式。

```css
p.feature span {property:value; property:value;...}
```

它定义了一种可以应用于嵌套在带有 `class="feature"` 的段落元素内部的 `span` 元素的样式。

```css
feature1 span.feature2 {property:value; property:value;...}
```

它定义了一种可以应用于嵌套在任何带有 `class="feature1"` 的 HTML 元素内部，且自身带有 `class="feature2"` 的 `span` 元素的样式。

```css
p.feature1 span.feature2 {property:value; property:value;...}
```

它定义了一种可以应用于嵌套在带有 `class="feature1"` 的段落元素内部，且自身带有 `class="feature2"` 的 `span` 元素的样式。

第一条 jQuery 语句将 `greencolor` 中定义的样式属性应用于带有 `class="feature"` 的段落元素。第二条语句将 `highlight` 样式规则中定义的属性应用于定义在带有 `class="feature"` 的段落元素内部的 `span` 元素。换句话说，样式被应用于定义在带有 `class="feature"` 的段落元素内部的 `<span>` 和 `</span>` 标签所涵盖的文本区域。应用样式后的输出结果如图 12-2 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig2_HTML.jpg](img/192218_2_En_12_Fig2_HTML.jpg)

**图 12-2** 为嵌套在另一个 HTML 元素中的 `span` 元素应用样式

### 12.3 段落缩进

#### 问题

你有一个包含三个段落的 HTML 文件，并且希望它们以三种不同的级别进行缩进。

#### 解决方案

以下是包含这三个段落的 HTML 代码。