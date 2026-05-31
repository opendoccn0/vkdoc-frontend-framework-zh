# 高亮显示表格行与列

### 问题
你有一个由若干行和列组成的表格。当你将鼠标悬停（鼠标指针移过）在任何一行上时，希望该行能够被高亮显示。

### 解决方案
创建一个 HTML 文件，其中包含一个 `table` 元素，该元素内定义了若干行和列元素（`th`、`td`、`tr`）。HTML 文件内容如下：

**Hoverrows.html**

```html
RollNameMarks
101John87
102Naman90
103Chirag85
```

在样式表文件 `style.css` 中定义一个名为 `.hover` 的样式规则，用于将样式属性应用到被悬停的行上：

**style.css**

```css
.hover { background-color: #00f; color: #fff; }
```

用于为表格行添加悬停效果的 jQuery 代码如下：

**Hoverrowsjq.js**

```javascript
$(document).ready(function() {
$('tbody tr').hover(
function(){
$(this).find('td').addClass('hover');
},
function(){
$(this).find('td').removeClass('hover');
}
);
});
```

### 工作原理
在 HTML 文件中，你定义了一个边框为 1px 的表格。它包含三个列标题（使用 `th` 元素定义）：**学号、姓名**和**成绩**。此外，它还包括三行学生记录。表标题嵌套在 `thead` 元素内，表格主体（包含信息的行）嵌套在 `tbody` 元素内。

在样式表文件中，`.hover` 样式规则将 `background-color` 属性设置为 `#00f`，将 `color` 属性设置为 `#fff`，以便将被悬停行的背景色和前景色分别更改为蓝色和白色。

在 jQuery 代码中，你将 `hover()` 事件绑定到嵌套在 `tbody` 元素内的 `tr`（行元素）上，因为你只希望对包含学生信息的行进行悬停操作，而不希望对包含列标题的行进行操作。在 `hover` 事件的事件处理函数中，你查找被悬停行中的 `td` 元素，并应用样式规则 `.hover`（该规则存在于样式表文件 `style.css` 中）中定义的属性，分别将其背景色和前景色更改为蓝色和白色，从而实现高亮显示。

初始时，表格如图 8-1 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig1_HTML.jpg](img/192218_2_En_8_Fig1_HTML.jpg)

**图 8-1** 由若干行和列组成的表格

当鼠标指针移动到任何一行上时，该行将被高亮显示，如图 8-2 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig2_HTML.jpg](img/192218_2_En_8_Fig2_HTML.jpg)

**图 8-2** 鼠标悬停时被高亮显示的行

### 高亮显示交替列

### 问题
你有一个由若干行和列组成的表格。你希望表格中交替的列能被高亮显示（即对其应用某些样式）。

### 解决方案
对于此解决方案，你将使用与食谱 8-1 中相同的 HTML 文件和样式表文件（`style.css`）。

用于将样式规则 `.hover` 中定义的样式属性应用到表格交替列的 jQuery 代码如下：

**Highlightaltcolsjq.js**

```javascript
$(document).ready(function() {
$('td:nth-child(odd)').addClass('hover');
});
```

### 工作原理
由于你在上述 jQuery 代码中使用了 `:nth-child()` 方法，我们先来了解它的作用。

### `:nth-child( )`
此方法用于检索所有作为其父元素第 n 个子元素的元素。此方法基于 1（即它从 1 开始计数，而不是 0）。此方法与 `:eq()` 方法在以下两个方面有所不同：

*   `:eq()` 方法只匹配单个元素，而 `:nth-child()` 方法匹配多个元素（即，每个符合条件的父元素都有一个）。
*   `:eq()` 方法基于 0（即它从 0 开始计数），而 `:nth-child()` 基于 1（即它从 1 开始计数）。

例如，

```javascript
$('tr:nth-child(3)');
```

会选择所有作为其父元素（可能是 `tbody` 或 `table` 元素）第三个子元素的 `tr` 元素，因此它将选择表格的第三行。

类似地，语句

```javascript
$('tr:nth-child(even)');
```

会选择表格的所有偶数行。

在上述 jQuery 代码中，语句

```javascript
$('td:nth-child(odd)').addClass('hover');
```

会选择表格的奇数列（换句话说，每个作为其父元素奇数个子元素的 `td`），并将样式规则 `.hover` 中定义的样式属性应用到它们，将其背景色更改为蓝色，前景色更改为白色，如图 8-3 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig3_HTML.jpg](img/192218_2_En_8_Fig3_HTML.jpg)

**图 8-3** 奇数列被高亮显示的表格

### 高亮显示交替行
要高亮显示表格的交替行，请按如下方式修改 jQuery 代码：

**Highlightaltrowsjq.js**

```javascript
$(document).ready(function() {
$('table tr:odd').addClass('hover');
});
```

此 jQuery 代码将选择表格的所有奇数行，并将样式规则 `.hover` 中定义的样式属性应用到它们，以实现高亮显示，如图 8-4 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig4_HTML.jpg](img/192218_2_En_8_Fig4_HTML.jpg)

**图 8-4** 交替行被高亮显示的表格

### 高亮显示鼠标悬停的列
你希望只高亮显示那些列标题被鼠标悬停的列（即，当鼠标指针移动到任何列标题上时，你希望该列被高亮显示）。jQuery 代码如下：

**Highlightcolumjq.js**

```javascript
$(document).ready(function() {
$('th').hover(
function(){
var colindex=$(this).parent().children().index(this);
$('table td:nth-child('+(colindex+1)+')').addClass('hover');
},
function(){
$('table tr').children().removeClass('hover');
}
);
});
```

在开始理解此 jQuery 代码之前，让我们先了解一下代码中使用到的 `.index()` 方法。

### `.index( )`
此方法在每个匹配的元素中搜索传递进来的元素，如果找到，则返回该元素的序号索引（从 0 开始）。如果在匹配集中未找到传递进来的元素，则返回-1。如果在此方法中传递了一个 jQuery 对象，则只检查第一个元素。

**语法：**

```javascript
.index(element)
```

上述 jQuery 代码的含义如下。首先将 `hover` 事件绑定到表标题（`th`）元素上。当用户将鼠标悬停在一个表标题上时，找出其列的索引（列号）并将该索引位置存储在变量 `colindex` 中。`.index()` 方法使用基于 0 的计数，这意味着它从 0 开始计数。因此，索引 0 表示第一个列标题被悬停，1 表示第二个列标题被悬停，依此类推。

然后，将样式规则 `.hover` 中定义的样式属性应用到索引位置存储在变量 `colindex` 中的列。由于 `:nth-child()` 方法基于 1（即它从 1 开始计数，而 `.index()` 方法从 0 开始），你需要在 `hover` 事件的处理函数中将变量 `colindex` 中存储的值加 1，然后再将样式规则 `.hover` 应用于由 `colindex` 表示的列。

在鼠标指针从列标题移开时调用的事件处理函数中，你需要从表格的所有行中移除样式规则 `.hover` 中定义的样式属性。

列标题被悬停的列的内容将被高亮显示，如图 8-5 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig5_HTML.jpg](img/192218_2_En_8_Fig5_HTML.jpg)

**图 8-5** 被悬停的列标题所对应的列内容被高亮显示



### 悬停时同时高亮列标题

在上例中，当鼠标悬停在列标题上时，列内容会被高亮，但列标题本身不会被高亮，它保持最初的外观。你需要在 jQuery 代码中再加一条语句（以粗体显示），以便同时高亮列标题：

**Highlightcolheadjq.js**

```javascript
$(document).ready(function() {
$('th').hover(
function(){
var colindex=$(this).parent().children().index(this);
$(this).addClass('hover');
$('table td:nth-child('+(colindex+1)+')').addClass('hover');
},
function(){
$('table tr').children().removeClass('hover');
}
);
});
```

该语句

```javascript
$(this).addClass('hover');
```

会将样式规则 `.hover` 中定义的样式属性也应用于列标题（当鼠标悬停其上时），如图 8-6 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig6_HTML.jpg](img/192218_2_En_8_Fig6_HTML.jpg)

图 8-6  
高亮的列内容与列标题（当鼠标悬停于列标题时）

### 悬停时高亮表格的单个单元格

你希望当鼠标悬停在表格中除列标题外的任意单元格上时，该单元格能够被高亮。实现此功能的 jQuery 代码如下：

**Highlightcellhoveredjq.js**

```javascript
$(document).ready(function() {
$('td').hover(
function(){
$(this).addClass('hover');
},
function(){
$('table tr').children().removeClass('hover');
}
);
});
```

可以看到，这次 hover 事件被绑定到了 `td` 元素上。因此，当鼠标悬停于任意单元格（列标题除外）时，样式规则 `.hover` 中定义的属性会被应用，从而高亮该单元格，如图 8-7 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig7_HTML.jpg](img/192218_2_En_8_Fig7_HTML.jpg)

图 8-7  
表格单元格在悬停时被高亮

