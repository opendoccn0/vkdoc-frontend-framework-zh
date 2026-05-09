# 8.3 筛选行

### 问题

你有一个包含若干行和列的表格。你希望当鼠标指针移动到任意行时，该行能被高亮；并且当用户点击该行的任意部分时，表格中除被点击的行之外的所有行都应消失。

### 解决方案

对于本解决方案，你将使用与方法 8-1 中相同的 HTML 和样式表文件（`style.css`）。用于高亮鼠标悬停的行，并使除点击行之外的所有行变为不可见的 jQuery 代码如下：

**Filterrowsjq.js**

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
$('tbody tr').click(function(){
$('table').find('tbody tr').hide();
$(this).show();
});
});
```

### 工作原理

在 jQuery 代码的前半部分，你将 `hover()` 事件绑定到嵌套在 `tbody` 元素内部的 `tr`（行元素）上，因为你只想让包含学生信息的行响应悬停，而不包括包含列标题的行。在 hover 事件的处理函数中，你查找悬停行中的 `td` 元素，并应用样式规则 `.hover`（该规则存在于样式表文件 `style.css` 中）中定义的属性，将它们的背景色和前景色分别改为蓝色和白色，从而实现高亮。

在 jQuery 代码的后半部分，你将 click 事件绑定到所有 `tr` 元素（嵌套在 `tbody` 元素内部）上。在其事件处理函数中，你查找所有 `tr` 元素（嵌套在 `tbody` 元素内部的），并使它们全部不可见（即，表格中除列标题外的所有行都将不可见）。随后，你使被点击行的内容可见，从而只让被点击的行显示在表格中。

当鼠标悬停在表格的任意行上时，表格将如图 8-8 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig8_HTML.jpg](img/192218_2_En_8_Fig8_HTML.jpg)

图 8-8  
行在悬停时被高亮

当点击任意行时，所有行都将变为不可见，仅留下被点击的行，如图 8-9 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig9_HTML.jpg](img/192218_2_En_8_Fig9_HTML.jpg)

图 8-9  
选中的行保留在表格中

### 隐藏选中的行

你可以修改上面的 jQuery 代码来反转这个过程（即，不保留选中的行，而是隐藏它）。jQuery 代码如下：

**Hidingrowsjq.js**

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
$('tbody tr').click(function(){
$(this).hide();
});
});
```

你可以在这段 jQuery 代码中看到，通过使用 `.hide()` 方法使选中的行不可见，从而将其隐藏。当鼠标悬停在最后一行时，表格可能如图 8-8 所示。点击该行后，你会发现它被擦除，剩余的表格可能如图 8-10 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig10_HTML.jpg](img/192218_2_En_8_Fig10_HTML.jpg)

图 8-10  
选中的行从表格中被擦除

