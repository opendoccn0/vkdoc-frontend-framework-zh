# 8.4 隐藏选中的列

### 问题

你有一个包含若干行和列的表格。你希望当鼠标指针移动到任意列标题上时，该列（包括列标题）能被高亮。同时，当用户点击任意列标题时，该列及其标题应完全隐藏。

### 解决方案

对于本解决方案，你将使用与方法 8-1 中相同的 HTML 和样式表文件（`style.css`）。用于高亮列（当鼠标悬停于其列标题上时），并在点击时使其内容变为不可见的 jQuery 代码如下：

**Hidingcolumnsjq.js**

```javascript
$(document).ready(function() {
$('th').hover(
function(){
var colindex=$(this).parent().children().index(this);
$(this).addClass('hover');
$('table td:nth-child('+(colindex+1)+')').addClass('hover');
},
function(){
$('table tr').children().removeClass('hover') ;
}
);
$('th').click(function(){
$(this).hide();
colindex=$(this).parent().children().index(this);
$('table td:nth-child('+(colindex+1)+')').hide();
});
});
```

### 工作原理

jQuery 代码的含义如下。首先，你将 hover 事件绑定到表格的所有列标题上。在事件处理函数中，你找出被悬停的列标题的索引位置，并将其存储在变量 `colindex` 中。`.index()` 方法使用基于 0 的计数（即从值 0 开始）。

然后，你将样式规则 `.hover` 中定义的样式属性应用于被高亮的列标题，以及索引位置存储在 `colindex` 变量中的列（即被悬停的列），以将其高亮。由于 `:nth-child()` 方法是基于 1 的（即从 1 而不是 0 开始计数），你在高亮它之前将 `colindex` 的值增加 1。

当鼠标指针移离列标题时，你从表格的所有行中移除样式规则 `.hover` 中定义的属性。

在 click 事件处理函数中，你隐藏被点击的列标题，并找出其索引，将其存储在 `colindex` 变量中。最后，你隐藏值存储在 `colindex` 变量中的列内容（即被点击的列标题的索引位置）。因此，当任意列标题被点击时，该列标题及其完整的列内容都将变为不可见。



将鼠标悬停在列标题上时，该标题及其所在列的完整内容会高亮显示，如图 8-11 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig11_HTML.jpg](img/192218_2_En_8_Fig11_HTML.jpg)

**图 8-11** 当鼠标悬停在列标题上时，列标题和列内容会高亮显示。

单击列标题时，该标题及其列内容将被擦除，如图 8-12 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig12_HTML.jpg](img/192218_2_En_8_Fig12_HTML.jpg)

**图 8-12** 所选列从表格中被擦除。

### 过滤列

你希望让表格中除了被点击列标题的那一列之外，所有其他列都不可见。也就是说，你希望保留被点击的列（及其标题），而将表格的其余列隐藏。

修改后的 jQuery 代码如下，用于高亮列（当鼠标悬停在列标题上时），并隐藏除被点击列之外的所有列：

**Filteringcolumnsjq.js**

```javascript
$(document).ready(function() {
$('th').hover(
function(){
var colindex=$(this).parent().children().index(this);
$(this).addClass('hover');
$('table td:nth-child('+(colindex+1)+')').addClass('hover');
},
function(){
$('table tr').children().removeClass('hover') ;
}
);
$('th').click(function(){
colindex=$(this).parent().children().index(this);
$('table th:not(:nth-child('+(colindex+1)+'))').hide();
$('table td:not(:nth-child('+(colindex+1)+'))').hide();
});
} );
```

### 工作原理

让我们看看这段 jQuery 代码中使用的`:not()`选择器。

### `:not()`

该选择器会选择所有与指定选择器不匹配的元素。例如：

```javascript
$('table :not(.student)')
```

会选择表格中所有不属于`student`类的元素。

这段 jQuery 代码的含义如下：在`hover`事件处理程序中，找到当前悬停的列标题的索引位置，并将其存储在变量`colindex`中。`.index()`方法使用基于 0 的计数（即，从 0 开始计数）。然后，将样式规则`.hover`中定义的样式属性应用到高亮的列标题和索引位置存储在`colindex`变量中的列上（即被悬停的列）。由于`:nth-child()`方法是基于 1 的（即从 1 开始计数，而非 0），因此在应用高亮之前，需要将`colindex`的值加 1。

当鼠标指针移开列标题时，你会从表格的所有行中移除样式规则`.hover`中定义的属性。

在`click`事件处理程序中，你找到被点击的列标题的索引，并将该值存储在`colindex`变量中。然后，使用`:not`选择器隐藏所有未被点击的列标题（即保留索引位置存储在`colindex`变量中的列标题），其余列标题变为不可见。最后，隐藏所有列内容中其值不等于存储在`colindex`变量中的索引位置（即被点击的列标题的索引位置）的列。也就是说，所有列标题未被点击的列都被隐藏了。换句话说，唯一保持可见的列就是其列标题被点击的那一列。

将鼠标悬停在列标题上时，该标题及其所在列的完整内容会高亮显示，如图 8-13 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig13_HTML.jpg](img/192218_2_En_8_Fig13_HTML.jpg)

**图 8-13** 当鼠标悬停在列标题上时，列标题和列内容会高亮显示。

单击任何列标题时，该标题及其列内容将被过滤掉，使表格的其余列不可见，如图 8-14 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig14_HTML.jpg](img/192218_2_En_8_Fig14_HTML.jpg)

**图 8-14** 所选列被过滤掉。

### 表格分页

### 问题

你有一个包含若干行和列的表格。你希望表格的行按页显示。也就是说，在表格顶部，你希望显示页码，当点击任何页码时，显示属于该页码的行。

### 解决方案

对于此解决方案，你将使用与食谱 8-1 中相同的 HTML 文件。你需要定义样式规则以高亮页码（当鼠标悬停时）并在页码之间保持一定间距。你定义的两个样式规则是`.hover`和`.page`，如下面的样式表文件所示：

**stylepaginating.css**

```css
.hover { background-color: #00f; color: #fff; }
.page{ margin:5px; }
```

将表格行分页（根据每页想查看的行数）并在点击页码时显示相应行的 jQuery 代码如下：

**Paginatingtablejq.js**

```javascript
$(document).ready(function() {
var rows=$('table').find('tbody tr').length;
var no_rec_per_page=1;
var no_pages= Math.ceil(rows/no_rec_per_page);
var $pagenumbers=$('');
for(i=0;i<no_pages;i++)
{
$(document.createTextNode(i+1)).wrap('<span class="page"></span>').parent().appendTo($pagenumbers);
}
$pagenumbers.insertBefore('table');
$('.page').hover(
function(){
$(this).addClass('hover');
},
function(){
$(this).removeClass('hover');
}
);
$('table').find('tbody tr').hide();
var tr=$('table tbody tr');
$('span').click(function(event){
$('table').find('tbody tr').hide();
for(var i=($(this).text()-1)*no_rec_per_page;
i<=$(this).text()*no_rec_per_page-1;
i++)
{
$(tr[i]).show();
}
});
});
```



### 工作原理

样式规则 `.hover` 包含了 `background-color` 和 `color` 属性，分别设置为 `#00f` 和 `#fff`，用于将悬停页码的背景色变为蓝色，前景色变为白色。样式规则 `.page` 包含了 `margin` 属性，设置为 `5px`，用于在页码之间创建 5 像素的间距。

jQuery 代码执行以下任务。首先，统计行数（嵌套在 `tbody` 元素内的 `tr` 元素），并将计数存储在变量 `rows` 中。对于此示例，我们希望每页只显示一行，因此将变量 `no_rec_per_page` 的值初始化为 1。接下来，需要通过将总行数除以每页希望显示的记录数来得出总页数，并将页数赋值给变量 `no_pages`。在开始处理事件处理器之前，最后一项操作是设置页码显示。首先，定义一个 `id` 为 `pages` 的 `div` 元素，并将其赋值给变量 `$pagenumbers`。借助 `for` 循环，创建若干个 `span` 元素（数量与页数相等），这些元素包含页码序列 1,2,…，并将 `span` 元素指定为名为 `page` 的类，以便自动将 `.page` 类选择器中定义的样式属性应用于所有页码。最后，将所有包含页码的 `span` 元素追加到 `id` 为 `pages` 的 `div` 元素中。作为收尾工作，将存储在变量 `$pagenumbers` 中的 `id` 为 `pages` 的 `div` 元素插入到表格元素之前。这样，页码就会显示在表格上方。

接下来，将 `hover()` 事件附加到页码（类为 `.pages` 的 `span` 元素）上。在事件处理器中，当鼠标指针移动到页码上时，高亮显示该页码（样式规则 `.hover` 中定义的属性被应用于页码，将其背景色和前景色分别更改为蓝色和白色）。相反，当鼠标指针移离页码时，则移除（样式规则 `.hover` 的）样式属性。在悬停事件处理器之后，由于我们不希望页面首次加载时显示任何数据，因此隐藏表格的所有行（嵌套在 `tbody` 元素内的 `tr` 元素），仅保留列标题可见。只有当用户选择某个页码时，才会显示该页码对应的行。然后，检索表格的所有行并将它们存储在变量 `tr` 中（即，现在 `tr` 是一个包含表格所有行的数组）。

在页码的点击事件处理器中，隐藏表格的所有行（仅保留列标题可见）。然后，使用 `tr` 数组显示属于被点击页码范围内的行。

最初，会得到一个只有列标题和顶部页码的空白表格，如图 8-15 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig15_HTML.jpg](img/192218_2_En_8_Fig15_HTML.jpg)

**图 8-15** – 带有列标题和页码的表格

当鼠标悬停在任意页码上时，该页码会被高亮显示；点击它时，将显示该页码对应的行，如图 8-16 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig16_HTML.jpg](img/192218_2_En_8_Fig16_HTML.jpg)

**图 8-16** – 显示页码 1 的行（假设每页 1 行）

由于已设置变量 `no_rec_per_page`（决定每页显示行数）的值为 1，所以只显示了一行（参见语句编号 3）。现在将其值设置为 5。假设 HTML 文件的表格元素中新增了更多行，那么选择任何页码时，都将显示五行，如图 8-17 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig17_HTML.jpg](img/192218_2_En_8_Fig17_HTML.jpg)

**图 8-17** – 显示页码 1 的行（假设每页五行）

此外，可以修改 jQuery 代码，使其在初始时显示属于页码 1 的行（而不是仅显示列标题；参见图 8-15）。默认显示第一页行的 jQuery 代码如下：

**Rowsfirstpagejq.js**

```javascript
$(document).ready(function() {
var rows=$('table').find('tbody tr').length;
var no_rec_per_page=1;
var no_pages= Math.ceil(rows/no_rec_per_page);
var $pagenumbers=$('');
for(i=0;i'+(i+1)+'').appendTo($pagenumbers);
}
$pagenumbers.insertBefore('table');
$('.page').hover(
function(){
$(this).addClass('hover');
},
function(){
$(this).removeClass('hover');
}
);
$('table').find('tbody tr').hide();
var tr=$('table tbody tr');
for(var i=0;i<=no_rec_per_page-1;i++)
{
$(tr[i]).show();
}
$('span').click(function(event){
$('table').find('tbody tr').hide();
for(i=($(this).text()-1)*no_rec_per_page;i<=$(this).text()*no_rec_per_page-1;i++)
{
$(tr[i]).show();
}
});
});
```

可以看到，添加了一个 `for` 循环，使得第一页的行（取决于赋值给变量 `no_rec_per_page` 的值）在屏幕上可见。

---

## 8.6 展开与折叠列表项

### 问题

你有一个包含两个列表项的无序列表，这两个列表项各自又包含一个嵌套的无序列表。你希望这两个列表项左侧显示一个加号（`+`）图标（表示其中隐藏了某些项目）。当用户选择加号图标时，希望该列表项展开以显示所有隐藏在其内部的元素，并且在展开模式下，希望加号图标替换为减号（`-`）图标。

### 解决方案

创建一个 HTML 文件，其中包含一个带有两个列表项的无序列表，分别是**茶**和**咖啡**。这两个列表项都被指定了类名 `drink`，以便通过 jQuery 代码识别和访问它们。第一个列表项（**茶**）包含一个带有三个列表项的无序列表。这三个列表项的文本分别是**大吉岭**、**阿萨姆**和**喀拉拉邦**。列表项**阿萨姆**被指定了名为 `drink` 的类，它包含一个带有两个列表项的无序列表：**绿叶**和**草本**。第二个列表项，**咖啡**，包含一个带有两个列表项的无序列表元素：**科钦**和**喀拉拉邦**。HTML 文件如下：

**Expandingcollapsinglist.html**

```html
<ul>
<li>Tea
<ul>
<li>Darjeeling</li>
<li>Assam
<ul>
<li>Green Leaves</li>
<li>Herbal</li>
</ul>
</li>
<li>Kerala</li>
</ul>
</li>
<li>Coffee
<ul>
<li>Cochin</li>
<li>Kerala</li>
</ul>
</li>
</ul>
```

在不应用任何样式或 jQuery 代码的情况下，上述 HTML 文件执行后会显示带有其各自列表项的无序列表，如图 8-18 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig18_HTML.jpg](img/192218_2_En_8_Fig18_HTML.jpg)

**图 8-18** – 带有列表项的无序列表元素

要为列表项添加加号和减号图标，需要应用某些样式规则。样式表文件 `style.css` 包含以下样式规则：

**styleexpandlist.css**

```css
.plusimageapply{list-style-image:url(plus.jpg);}
.minusimageapply{list-style-image:url(minus.jpg);}
.noimage{list-style-image:none;}
```

为了将这些样式规则应用于列表项，并使其在选中左侧的加号和减号图标时能够展开和折叠，需要使用以下 jQuery 代码：

**Expandcollapselistjq.js**


```javascript
$(document).ready(function() {
$('li.drink').addClass('plusimageapply');
$('li.drink').children().addClass('noimage');
$('li.drink').children().hide();
$('li.drink').each(
function(column) {
$(this).click(function(event){
if (this == event.target) {
if($(this).is('.plusimageapply')) {
$(this).children().show();
$(this).removeClass('plusimageapply');
$(this).addClass('minusimageapply');
}
else
{
$(this).children().hide();
$(this).removeClass('minusimageapply');
$(this).addClass('plusimageapply');
}
}
});
}
);
});
```

### 工作原理

样式规则 `plusimageapply` 应用于所有包含嵌套无序列表的列表项（处于折叠模式），其 `list-style-image` 属性设置为 `url(plus.jpg)`，将传统的项目符号替换为加号图标（位于 `plus.jpg` 图像文件中）。同样地，样式规则 `minusimageapply` 应用于所有处于展开模式的列表项，其 `list-style-image` 属性设置为 `url(minus.jpg)`，在列表项左侧显示减号图标。（`minus.jpg` 图像文件包含一个减号图标。）样式规则 `noimage` 应用于所有没有嵌套无序列表的列表项，其 `list-style-image` 属性设置为 `none`，使它们显示为传统的项目符号。

jQuery 代码的含义如下。对于类别为 `drink` 的列表项（即那些包含嵌套无序列表的列表项），应用样式规则 `plusimageapply`，使其左侧显示加号图标。对于其余的列表项（没有嵌套列表项的），应用样式规则 `noimage`，使它们显示为传统的项目符号。初始状态下，将所有列表项中（包含无序列表项的）嵌套元素设为不可见。也就是说，让所有包含无序列表项的列表项以折叠模式显示。

为实现展开功能，需要逐个为每个包含无序列表项的列表项绑定点击事件。在事件处理程序中，检查发生点击事件的列表项当前是否应用了样式规则 `plusimageapply`。即判断该列表项是否带有加号图标。如果是，则显示该列表项的隐藏内容。然后移除样式规则 `plusimageapply` 的样式属性，并应用样式规则 `minusimageapply` 的样式属性，将加号图标替换为减号图标，以表示列表项已展开。

如果被点击的列表项左侧显示的是减号图标（即未应用样式规则 `plusimageapply`），则隐藏其嵌套内容。同时移除样式规则 `minusimageapply` 的样式属性，并应用样式规则 `plusimageapply` 的样式属性，将减号图标替换为加号图标，使列表项恢复折叠模式（需要折叠已应用 `minusimageapply` 样式规则且被点击的列表项）。

初始状态下，列表项将以折叠模式显示，左侧带有加号图标，如图 8-19 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig19_HTML.jpg](img/192218_2_En_8_Fig19_HTML.jpg)

**图 8-19** — 处于折叠模式的两个列表项

点击加号图标（或列表项本身）后，列表项将展开，显示其中的嵌套无序列表，并将加号图标替换为减号图标，如图 **8-20** 所示。**Assam** 列表项包含一个无序列表项，因此其左侧带有加号图标。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig20_HTML.jpg](img/192218_2_En_8_Fig20_HTML.jpg)

**图 8-20** — 点击后显示的第一个列表项内容

点击 **Assam** 列表项的加号图标后，它将展开并显示其中的隐藏列表项，加号图标将被替换为减号图标，如图 8-21 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig21_HTML.jpg](img/192218_2_En_8_Fig21_HTML.jpg)

**图 8-21** — 点击后显示的第一个列表项中嵌套列表项（折叠的列表项）的内容

点击 **Coffee** 列表项的加号图标（或列表项本身）后，它将展开并显示其中的列表项，加号图标将被替换为减号图标，如图 8-22 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig22_HTML.jpg](img/192218_2_En_8_Fig22_HTML.jpg)

**图 8-22** — 点击后显示的第二个列表项内容

## 8.7 表格行的展开与折叠

### 问题

你有一个包含 15 行的表格，每行有三列。该表格表示学生记录。表格初始显示三行：**学号 101-105**、**学号 106-110** 和 **学号 111-115**。你希望每次最多查看五条学生记录，因此当鼠标悬停在 **学号 101-105** 行上时，它会展开显示学号在 101 到 105 之间的学生记录。类似地，当鼠标悬停在 **学号 106-110** 行上时，它会展开显示该学号范围内的学生记录，以此类推。

### 解决方案

创建一个包含 `table` 元素的 HTML 文件，该元素包含表头和由 15 个行（`tr`）元素组成的表格主体，如下所示：

**Expandcollapserows.html**

```html
<table>
<thead>
<tr><th>学号</th><th>姓名</th><th>成绩</th></tr>
</thead>
<tbody>
<tr class="studgroup"><td colspan="3">学号 101-105</td></tr>
<tr><td>101</td><td>约翰</td><td>87</td></tr>
<tr><td>102</td><td>纳曼</td><td>90</td></tr>
<tr><td>103</td><td>奇拉格</td><td>85</td></tr>
<tr><td>104</td><td>大卫</td><td>92</td></tr>
<tr><td>105</td><td>凯莉</td><td>81</td></tr>
<tr class="studgroup"><td colspan="3">学号 106-110</td></tr>
<tr><td>106</td><td>查尔斯</td><td>77</td></tr>
<tr><td>107</td><td>杰瑞</td><td>91</td></tr>
<tr><td>108</td><td>贝丝</td><td>75</td></tr>
<tr><td>109</td><td>卡罗琳</td><td>82</td></tr>
<tr><td>110</td><td>哈宁</td><td>71</td></tr>
<tr class="studgroup"><td colspan="3">学号 111-115</td></tr>
<tr><td>111</td><td>道格拉斯</td><td>57</td></tr>
<tr><td>112</td><td>提姆</td><td>86</td></tr>
<tr><td>113</td><td>迈克尔</td><td>68</td></tr>
<tr><td>114</td><td>金布利</td><td>88</td></tr>
<tr><td>115</td><td>克里斯蒂娜</td><td>72</td></tr>
</tbody>
</table>
```

表头由嵌套在 `thead` 元素中的 `th` 元素表示，学生记录由嵌套在 `tbody` 元素中的 `tr` 元素表示。为标记每五行一组的区块，定义了三个行（由横跨三列的 `td` 元素组成），分别称为 **学号 101-105**、**学号 106-110** 和 **学号 111-115**。这些行（横跨三列的 `td` 元素）被分配了 `studgroup` 类，以便在 jQuery 中识别和使用。

为突出显示这些行，在样式表文件 `style.css` 中定义了一个样式规则 `.hover`，内容如下：

**style.css**

```css
.hover { background-color: #00f; color: #fff; }
```

用于在鼠标悬停到相应行（表示相应行区块的行）时展开隐藏行的 jQuery 代码如下：

**Expandcollapserowsjq.js**

```javascript
$(document).ready(function() {
$('table tbody tr').hide();
$('table tbody').find('.studgroup').parent().show();
$('tbody tr').hover(
function(){
var tr=$('table tbody tr');
var rindex=$(this).parent().children().index(this);
for(var i=rindex;i<=rindex+5;i++)
{
$(tr[i]).show();
}
$(this).addClass('hover');
},
function(){
$('table tbody tr').hide();
$('table tbody').find('.studgroup').parent().show();
$(this).removeClass('hover');
}
);
});
```


### 工作原理

`.hover` 样式规则包含两个属性：`background-color` 设置为 `#00f`，`color` 设置为 `#fff`，分别用于将悬停行的背景色和前景色更改为蓝色和白色。jQuery 代码的含义如下。首先，隐藏表格 `tbody` 元素内嵌套的所有行（即除表头行外，隐藏所有行）。然后，显示代表五个行的三行（包含一个跨三列的 `td` 元素）：**Roll 101-105、Roll 106-110** 和 **Roll 111-115**。这三行被分配了 `studgroup` 类名称。接着，将悬停事件附加到表格的可见行上。在事件处理程序中，当鼠标指针移过某一行时，高亮该行（`.hover` 样式规则中定义的属性会被应用到该行，将其背景色和前景色分别更改为蓝色和白色）。相反，当鼠标指针移出该行时，移除（`.hover` 样式规则中的）样式属性。另外，在悬停事件处理程序中，检索表格的所有行并将其存储在变量 `tr` 中（即此时 `tr` 是一个包含表格所有行的数组，并找出用户悬停所在行的索引号，将其存储在变量 `rindex` 中）。之后，借助 `for` 循环显示接下来的五行（即显示行标题（类名为 `studgroup`）下方的行）。在鼠标指针移出这些行时执行的悬停事件处理程序中，除了移除 `hover` 样式规则的属性外，还会隐藏表格中除标题行外的所有行。

执行上述 jQuery 代码后，您会看到三行文本：**Roll 101-105、Roll 106-110** 和 **Roll 111-115**，它们标明了其下方的记录分组，如图 8-23 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig23_HTML.jpg](img/192218_2_En_8_Fig23_HTML.jpg)

**图 8-23** 带有标识下方行组行的表格

当悬停在任一分组行上时，嵌套在 `studgroup` 类名所在行内的五条记录分组将会显示。因此，如果悬停在 **Roll 101-105** 行上，将会看到如图 8-24 所示的行，并且悬停的行也会被高亮。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig24_HTML.jpg](img/192218_2_En_8_Fig24_HTML.jpg)

**图 8-24** 悬停在其所属分组行上时显示的学生记录

类似地，当悬停在 **Roll 111-115** 行上时，该行不仅会被高亮，而且属于该学号范围的学生记录也会显示出来，如图 8-25 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig25_HTML.jpg](img/192218_2_En_8_Fig25_HTML.jpg)

**图 8-25** 悬停在其所属分组行上时显示的相应学生记录

