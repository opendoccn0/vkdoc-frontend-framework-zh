# 带有加号和减号图标的行

对于这些行（如图 8-23 所示），您希望在其左侧显示一个加号图标。当这些行被悬停时，它应该展开以显示相应范围内的记录，并且加号图标应替换为减号图标。jQuery 代码可以修改如下：

`Rowswithiconsjq.js`

```javascript
$(document).ready(function() {
$('.studgroup').css(
{'background-image':"url(plus.jpg)",
'background-repeat':"no-repeat",
'background-position':"left"}
);
$('table tbody tr').hide();
$('table tbody').find('.studgroup').parent().show();
$('tbody tr').hover(
function(){
$(this).find('.studgroup').css(
{'background-image':"url(minus.jpg)",
'background-repeat':"no-repeat",
'background-position':"left"}
);
var tr=$('table tbody tr');
var rindex=$(this).parent().children().index(this);
for(var i=rindex;i<=rindex+5;i++)
{
$(tr[i]).show();
}
$(this).addClass('hover');
},
function(){
$(this).find('.studgroup').css(
{'background-image':"url(plus.jpg)",
'background-repeat':"no-repeat",
'background-position':"left"}
);
$('table tbody tr').hide();
$('table tbody').find('.studgroup').parent().show();
$(this).removeClass('hover');
}
);
});
```

该 jQuery 代码的含义如下。在显示学号范围的行中（即跨三列并分配了类 `.studgroup` 的 `td` 元素），显示存在于图像文件 `plus.jpg` 中的加号图标。同时，在 `.css()` 方法中使用 `background-repeat` 和 `background-position` 属性，使该图标仅出现一次并位于行的左侧。然后，隐藏表格 `tbody` 元素内嵌套的所有行。也就是说，隐藏所有学生记录（表头行除外），因为您希望仅当鼠标悬停在相应行的加号图标上时才显示它们。接着，显示显示学号范围的那三行（即分配了 `studgroup` 类名并附加了加号图标的行）。

当任何行被悬停时，其加号图标会通过使用 `.css()` 方法替换为减号图标，并将 `background-repeat` 和 `background-position` 属性分别设置为 `no-repeat` 和 `left`，以使减号仅出现一次并位于行的左侧。另外，在悬停事件处理程序中，检索表格的所有行并将其存储在变量 `tr` 中（即此时 `tr` 是一个包含表格所有行的数组，并找出用户悬停所在行的索引号，将其存储在变量 `rindex` 中）。之后，借助 `for` 循环显示接下来的五行（即显示行标题（类名为 `studgroup`）下方的行）。最后，针对悬停事件，应用 `hover` 样式规则中定义的属性来高亮悬停的行。

当鼠标指针移出悬停行时，其减号图标会通过使用 `.css()` 方法替换为加号图标，并将 `background-repeat` 和 `background-position` 属性分别设置为 `no-repeat` 和 `left`，以使加号图标仅出现一次并位于行的左侧。然后，隐藏表格中除显示学号范围的行（带有加号图标）之外的所有行（这就是当鼠标指针移出悬停行时所期望的效果）。最后，移除 `.hover` 样式规则中定义的属性，使行在鼠标指针移出时恢复其初始外观。

执行此 jQuery 代码后，您会看到三行文本：`Roll 101-105`、`Roll 106-110` 和 `Roll 111-115`，它们标明了其下方的记录分组。此外，您还会发现每行的左侧都有一个加号图标，表示这些行当前处于折叠模式，如图 8-26 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig26_HTML.jpg](img/192218_2_En_8_Fig26_HTML.jpg)

`图 8-26` 标有下方记录分组并带有左侧加号图标的行

当您将鼠标悬停在任何行上时，例如 `Roll 101-105`，该行会高亮显示，并且学号范围在 101-105 的学生记录会显示出来。同时，被悬停行的加号图标会替换为减号图标，如图 8-27 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig27_HTML.jpg](img/192218_2_En_8_Fig27_HTML.jpg)

`图 8-27` 被悬停的行组显示其范围内的记录，加号图标替换为减号图标

同样地，如果您将鼠标悬停在 `Roll 106-110` 行上，该行会高亮，并显示学号范围在 106-110 的学生记录。同时，被悬停行的加号图标会替换为减号图标，而之前失去焦点（先前被悬停）的行会恢复加号图标，并像最初一样显示，如图 8-28 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig28_HTML.jpg](img/192218_2_En_8_Fig28_HTML.jpg)

`图 8-28` 行组在失去焦点后会恢复加号图标，表示折叠状态

## 8.8 排序列表项

### 问题

您有一个无序列表，包含几个列表项，并且您想要对这些列表项进行排序。

### 解决方案

创建一个包含无序列表的 HTML 文件：

`Sortinglist.html`

```html
<ul>
<li>Tea</li>
<li>Coffee</li>
<li>Pepsi</li>
<li>Energy Drink</li>
<li>Soup</li>
</ul>
```

在浏览器中打开此 HTML 文件，将显示如图 8-29 所示的列表项。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig29_HTML.jpg](img/192218_2_En_8_Fig29_HTML.jpg)

`图 8-29` 原始未排序的列表项

用于对无序列表元素中的列表项进行排序的 jQuery 代码如下：

`Sortinglistjq.js`

```javascript
$(document).ready(function() {
var drinks = $('ul').children('li').get();
drinks.sort(function(a, b) {
var val1 = $(a).text().toUpperCase();
var val2 = $(b).text().toUpperCase();
return (val1 < val2) ? -1 : (val1 > val2) ? 1 : 0;
});
$.each(drinks, function(index, row) {
$('ul').append(row);
});
});
```

### 工作原理

jQuery 代码语句的含义如下。您获取所有作为无序列表子元素的列表项，并将其存储在变量 `drinks` 中，该变量将成为包含列表项文本的数组。

然后，您在 `drinks` 数组上调用 `.sort()` 函数，该函数每次迭代地取数组中的两个元素，并将它们分配给参数 `a` 和 `b` 进行比较。排序函数将根据分配给参数 `a` 和 `b` 的值返回一个值。当函数返回时：

* `<0`：表示第二个值大于第一个值，因此会向下移动。

* `=0`：表示两个值相等，无需更改排序顺序。

* `>0`：表示第一个值大于第二个值，必须向下移动。

在调用排序算法之前，您将传递给排序函数的两个数组元素转换为大写。然后，您使用排序算法返回如上所述的值，这将按字母顺序（升序）对列表项进行排序。最后，`each()` 函数对数组 `drinks`（包含已排序的列表项）进行操作，您提取其中存储的每个元素并将其附加到无序列表元素中（即，将排序后的列表项附加到无序列表元素中以供显示）。

执行 jQuery 代码后，您将得到如图 8-30 所示的排序后的项目列表。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig30_HTML.jpg](img/192218_2_En_8_Fig30_HTML.jpg)

`图 8-30` 排序后的列表项

## 8.9 对表格进行排序

### 问题

您有一个包含几行几列的表格。您希望当选择表格的任一列时，其内容按所选列的升序排序。

### 解决方案

创建一个包含表格元素的 HTML 文件，其中定义了一些行和列元素：

# Sortingtable.html

```html
<table border="1">
<tr>
<th>Roll</th>
<th>Name</th>
<th>Marks</th>
</tr>
<tr>
<td>103</td>
<td>Chirag</td>
<td>85</td>
</tr>
<tr>
<td>102</td>
<td>Naman</td>
<td>90</td>
</tr>
<tr>
<td>101</td>
<td>John</td>
<td>87</td>
</tr>
</table>
```

在此 HTML 文件中，您可以看到定义了一个边框为 1px 的表格，包含三个列标题（使用`th`元素定义）：`Roll`、`Name`和`Marks`。此外，它包含三行学生记录。表格标题嵌套在`thead`元素内，表格主体（包含信息的行）嵌套在`tbody`元素内。

## 您将分三个步骤学习此方法：

1.  确定点击了哪个列标题
2.  根据所选列对表格进行排序（仅升序）
3.  根据所选列对表格进行升序和降序排序

### 确定点击了哪个列标题

在按任意列的升序或降序对表格进行排序之前，您需要知道选择了表格的哪个列标题。为了突出显示用户选择的列标题，您需要在样式表文件中定义一个名为`.hover`的样式规则：

**stylesortingtable.css**

```css
.hover{
cursor: default;
color: blue ;
background-color:cyan
}
```

用于显示用户选择了哪个列标题的 jQuery 代码如下：

**Sortingtablejq.js**

```javascript
$(document).ready(function() {
$('th').each(function() {
$(this).hover(
function(){
$(this).addClass('hover');
},
function(){
$(this).removeClass('hover');
}
);
$(this).click(function(){
alert($(this).text()+' column is selected');
});
});
});
```

### 工作原理

在样式表文件中，样式规则`.hover`将`cursor`属性设置为`default`，以使鼠标指针显示为正常外观（指针形式）。`color`和`background`颜色属性分别设置为蓝色和青色，以将高亮列标题的背景颜色变为青色，前景颜色变为蓝色。

您可以在 jQuery 代码中看到，会检查每个表格标题是否被悬停。如果表格标题被悬停（鼠标指针移到其上），则应用样式规则`.hover`中定义的样式属性来突出显示它（其背景颜色变为青色，前景颜色变为蓝色）。此外，当鼠标指针移离列标题时，将移除`.hover`样式规则的样式属性，使列标题恢复为最初的外观。同时，您还会检查是否有任何表格标题被点击。如果表格标题被点击，您将使用`alert()`方法显示列标题的文本。

将鼠标指针移到任何列标题上时，该标题会高亮显示，并通过`alert()`方法显示其名称，如图 8-31 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig31_HTML.jpg](img/192218_2_En_8_Fig31_HTML.jpg)

**图 8-31** 悬停列标题时显示的列名称

### 根据所选列对表格进行排序（仅升序）

用于按所选列升序对表格进行排序的 jQuery 代码如下：

**Sortingtablecolumjq.js**

```javascript
$(document).ready(function() {
$('th').each(function(column) {
$(this).hover(
function(){
$(this).addClass('hover');
},
function(){
$(this).removeClass('hover');
}
);
$(this).click(function(){
var rec=$('table').find('tbody >tr').get();
rec.sort(function(a, b) {
var val1 = $(a).children('td').eq(column).text().toUpperCase();
var val2 = $(b).children('td').eq(column).text().toUpperCase();
return (val1 < val2) ? -1 : (val1 > val2) ? 1 : 0;
});
$.each(rec, function(index, row) {
$('tbody').append(row);
});
});
});
});
```

在这段代码中，`>`符号是一个选择器，用于查找所选元素的子元素：它是一个选择器，表示所选元素的子元素。

语法：

```
E1>E2
```

`E2`选择元素`E1`的所有子元素。

该 jQuery 代码的含义如下：检查每个表头是否被鼠标悬停。如果某个表头被悬停，则应用`.hover`样式规则中定义的样式属性来高亮它。同时，当鼠标指针移开列标题时，移除`.hover`样式规则的样式属性，使列标题恢复初始外观。

然后，为每个表头附加一个点击事件。在点击处理函数中，检索所有（嵌套在`tbody`元素中的）表格行，并将其存储在变量`rec`中。`rec`现在是一个包含所有表格行的数组。通过对`rec`数组调用`sort()`函数，每次取数组中的两个元素（行）并按升序排列。

为此，传递给`sort()`函数的第一个和第二个参数（行）的列内容被提取，并在比较前转换为大写。`sort()`函数随后返回三个值`<0`、`=0`或`>0`中的一个，这有助于决定哪个列内容应在排序顺序中前移，哪个应后移。当这个`sort`函数执行完毕后，`rec`数组中的所有行已按所选列的升序排列。

最后，从`rec`数组中检索排序后的行，并将其追加到表格的`tbody`元素中进行显示。

最初，表格显示如图 [8-32]（#192218_2_En_8_Chapter.xhtml#Fig32）所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig32_HTML.jpg](img/192218_2_En_8_Fig32_HTML.jpg)

**图 8-32** 原始未排序表格

选择 **Roll** 列时，该列被高亮，表格行按学号的升序排列，如图 [8-33]（#192218_2_En_8_Chapter.xhtml#Fig33）所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig33_HTML.jpg](img/192218_2_En_8_Fig33_HTML.jpg)

**图 8-33** 按学号升序排序的表格

类似地，选择 **Name** 列时，该列被高亮，表格行按姓名的升序排序，如图 [8-34]（#192218_2_En_8_Chapter.xhtml#Fig34）所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig34_HTML.jpg](img/192218_2_En_8_Fig34_HTML.jpg)

**图 8-34** 按姓名升序排序的表格

## 基于所选列以升序和降序对表格进行排序

如果某个列标题被首次点击，表格必须按该列的升序排列；如果该列被再次点击，表格必须按该列的降序排列。换句话说，希望每次点击都能切换排序顺序。为了告知用户当前应用于某列的排序顺序，需要在列标题中显示向上或向下的箭头。向上箭头表示当前表格按该列的升序排列，向下箭头表示表格按该列的降序排列。

要在列标题中显示上下箭头，需要在样式表文件`stylesortcolascdesc.css`中定义两个样式规则：

**`stylesortcolascdesc.css`**

```css
.asc{
background:url('up.png') no-repeat; padding-left:20px;
}
.desc{
background:url('down.png') no-repeat; padding-left:20px;
}
```

让我们修改 jQuery 代码，以便按所选列的升序和降序对表格进行排序。jQuery 代码如下：

**`Sortcolascdescjq.js`**

```
$(document).ready(function() {
$('th').each(function(column) {
$(this).hover(
function(){
$(this).addClass('hover');
},
function(){
$(this).removeClass('hover');
}
);
$(this).click(function(){
if($(this).is('.asc'))
{
$(this).removeClass('asc');
$(this).addClass('desc');
sortdir=-1;
}
else
{
$(this).addClass('asc');
$(this).removeClass('desc');
sortdir=1;
}
$(this).siblings().removeClass('asc');
$(this).siblings().removeClass('desc');
var rec=$('table').find('tbody >tr').get();
rec.sort(function(a, b) {
var val1 = $(a).children('td').eq(column).text().toUpperCase();
var val2 = $(b).children('td').eq(column).text().toUpperCase();
return (val1  val2) ? sortdir : 0;
});
$.each(rec, function(index, row) {
$('tbody').append(row);
});
});
});
});
```

### 工作原理

样式规则`.asc`包含设置为`url(up.png)`的`background`属性，用于在列标题中显示一个向上箭头指针。`no-repeat`值将使指针仅在列标题中出现一次，而`padding-left`属性设置为`20px`以在左侧留出一些空间。类似地，样式规则`.desc`包含`background`属性，用于在列标题中显示向下箭头指针。

jQuery代码执行以下任务：检查每个表格标题是否有悬停事件。如果鼠标悬停在某个表格标题上，则应用样式规则`.hover`中定义的样式属性来高亮显示该标题。此外，当鼠标指针从列标题移开时，将移除`.hover`样式规则的样式属性，使列标题恢复原样。

然后，你为每个表格标题附加一个点击事件，并检查所选列标题是否已应用样式规则`.asc`。也就是说，检查表格是否已按所选列标题的升序排序。

如果是，则移除样式规则`.asc`中定义的样式属性，并应用样式`.desc`中定义的样式属性（当已按升序排序的列标题被再次点击时）。结果，列标题左侧将显示一个向下箭头指针。同时，变量`sortdir`的值被设置为`-1`，用于控制`sort`函数的返回值，以执行降序排序。

如果所选列已经应用了样式规则`.desc`（即表格已按所选列的降序排序），则移除样式规则`.desc`中定义的样式属性，并应用样式规则`.asc`中定义的属性，这将在列标题左侧显示一个向上箭头指针。同时，变量`sortdir`的值被设置为`1`，以使`sort`函数执行升序排序。

一旦对某列完成排序，你需要从所有其他列标题（可能之前已被应用于其他列标题）中移除样式规则`.asc`和`.desc`的样式属性，但用户选中的那个列标题除外。你还需要检索所有表格行（嵌套在`tbody`元素中），并将其存储在变量`rec`中。此时，`rec`将是一个包含所有表格行的数组。

然后，你可以在`rec`数组上调用`sort`函数。`sort`函数会依次取出数组中的两个元素（行），并根据变量`sortdir`中的值决定排序顺序。`sort`函数首先提取传递给它的第一个和第二个参数（行）的列内容，并在比较之前将其转换为大写。

该函数返回三个值之一：<0、=0 或 >0，这有助于确定哪些列内容应该在排序顺序中前移，哪些应该后移。当这个`sort`函数执行完毕后，`rec`数组中的所有行将根据变量`sortdir`分配的值，按所选列的升序或降序排列。

最后，从`rec`数组中检索排序后的行，并将其追加到表格的`tbody`元素中以进行显示。

最初，表格可能如图 8-35 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig35_HTML.jpg](img/192218_2_En_8_Fig35_HTML.jpg)

**图 8-35** 包含若干行和列的原始未排序表格

当您第一次点击`Name`列标题时，您会看到其左侧出现一个向上箭头指针（表示将按升序进行排序），并且表格将按名称的字母顺序排序，如图 8-36 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig36_HTML.jpg](img/192218_2_En_8_Fig36_HTML.jpg)

**图 8-36** 按名称升序排序的表格

当您再次点击`Name`列标题时，您会发现列标题中出现一个向下指针（表示将按降序进行排序），并且表格将按名称的降序排序，如图 8-37 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig37_HTML.jpg](img/192218_2_En_8_Fig37_HTML.jpg)

**图 8-37** 按名称降序排序的表格

## 8.10 从表格中筛选行

### 问题

你有一个包含若干行和列的表格，并且在表格前面有一个输入文本字段。你希望根据用户在输入文本字段中输入的字符来筛选表格的行。因此，如果用户输入了字符`c`，表格中所有名称以字符`c`开头的行将显示，其余行应被筛选掉。

### 解决方案

创建一个包含`table`元素以及一些行和列元素的HTML文件。同时，在表格前显示消息**Enter the character**，后跟一个输入文本字段。在输入文本字段下方，显示一个“提交”按钮，点击该按钮将显示表格的筛选信息。HTML文件如下：

**Filteringrowstable.html**

# 从表格中筛选行

```html
<!DOCTYPE html>
<html>
<head>
    <title>从表格中筛选行</title>
    <link href="stylefilteringrows.css" rel="stylesheet" type="text/css">
</head>
<body>
    <span class="label">输入字符</span>
    <input type="text" class="infobox">
    <input type="submit" class="submit" value="筛选">
    <table border="2">
        <thead>
            <tr>
                <th>学号</th>
                <th>姓名</th>
                <th>分数</th>
            </tr>
        </thead>
        <tbody>
            <tr><td>101</td><td>John</td><td>87</td></tr>
            <tr><td>102</td><td>Naman</td><td>90</td></tr>
            <tr><td>103</td><td>Chirag</td><td>85</td></tr>
            <tr><td>104</td><td>David</td><td>92</td></tr>
            <tr><td>105</td><td>Kelly</td><td>81</td></tr>
            <tr><td>106</td><td>Charles</td><td>77</td></tr>
            <tr><td>107</td><td>Jerry</td><td>91</td></tr>
            <tr><td>108</td><td>Beth</td><td>75</td></tr>
            <tr><td>109</td><td>Caroline</td><td>82</td></tr>
            <tr><td>110</td><td>Hanen</td><td>71</td></tr>
            <tr><td>111</td><td>Douglas</td><td>57</td></tr>
            <tr><td>112</td><td>Tim</td><td>86</td></tr>
            <tr><td>113</td><td>Michael</td><td>68</td></tr>
            <tr><td>114</td><td>Kimbley</td><td>88</td></tr>
            <tr><td>115</td><td>Christina</td><td>72</td></tr>
        </tbody>
    </table>
    <script src="jquery-1.11.1.js"></script>
    <script src="Filteringrowstablejq.js"></script>
</body>
</html>
```

您可以看到，文本消息嵌套在类别为 `label` 的 `span` 元素中，输入文本字段被分配了类名 `infobox`，“提交”按钮被分配了类名 `submit`，这样类选择器 `.label`、`.infobox` 和 `.submit`（在样式表文件中定义）中定义的样式属性可以自动应用于它们。

包含相应类选择器的样式表如下：

**stylefilteringrows.css**

```css
.label {float: left; width: 120px; }
.infobox {width: 200px; }
.submit { margin-left: 125px; margin-top: 10px;}
```

用于筛选表格行以显示名称以输入文本字段中字符开头的 jQuery 代码如下：

**Filteringrowstablejq.js**

```javascript
$(document).ready(function() {
    var rows;
    var coldata;
    $('.submit').click(function(event){
        $('table').find('tbody tr').hide();
        var data=$('.infobox').val();
        var len=data.length;
        if(len>0)
        {
            $('table tbody tr').each(function(){
                coldata=$(this).children().eq(1);
                if(coldata.text().charAt(0).toUpperCase()==data.charAt(0).toUpperCase())
                {
                    $(this).show();
                }
            });
        }
        event.preventDefault();
    });
});
```

## 工作原理

类选择器 `.label` 中定义的属性包括 `float` 属性，其值设为 `left`，以使标签显示在浏览器窗口左侧，为下一个元素在右侧显示腾出空间。`width` 属性设为 `200px`，使标签宽度适配 200 像素。类选择器 `.infobox` 包含 `width` 属性，设为 `200px`，使输入文本字段宽 200 像素；而类选择器 `.submit` 包含 `margin-left` 属性，设为 `125px`，使提交按钮显示在距离浏览器窗口左边界 125 像素的位置（从而出现在输入文本字段下方）。`margin-top` 属性设为 `10px`，使提交按钮出现在输入文本字段上方 10 像素的位置。

jQuery 代码执行以下任务。首先，为提交按钮附加一个点击事件，在该事件中隐藏表格的所有行（嵌套在 `tbody` 元素内的 `tr` 元素），仅显示列标题。然后，检索输入文本字段（该字段被指定了类名 `infobox`）中键入的内容，并将其存储在变量 `data` 中。接下来，计算变量 `data` 的长度，并扫描表格的每一行（嵌套在 `tbody` 元素内的 `tr` 元素）。对于每一行，获取行元素的子元素中索引值为 1 的内容（即 `姓名` 列的内容），并将其存储在变量 `coldata` 中。现在开始过滤：将列内容（`coldata` 中）的第一个字符与输入文本字段中键入的字符（两者均转换为大写）进行比较。如果匹配，则显示该行。最后，调用事件对象的 `.preventDefault()` 方法，以避免将用户输入的信息提交到服务器（即避免浏览器在点击按钮时的默认行为）。

执行 jQuery 代码后，会出现一个带有提交按钮的输入文本字段。如果在输入文本字段中输入字符 `c`，则表格中所有以字符 `c` 开头的姓名将被显示出来，其余行会被过滤掉，如图 8-38 所示。

![../images/192218_2_En_8_Chapter/192218_2_En_8_Fig38_HTML.jpg](img/192218_2_En_8_Fig38_HTML.jpg)

**图 8-38** 表格显示以输入文本字段中字符开头的行

## 8.11 小结

在本章中，你了解了在表格上执行不同功能的各种方法，包括高亮行和列、过滤所选行、删除所选列、分页显示表格行等。你还学习了展开和折叠表格行的方法，并了解了如何按所选列的升序或降序对表格进行排序。在下一章中，你将学习使用 jQuery UI 提供的不同小部件。你将学习如何使用日期选择器轻松选择日期，如何利用自动完成小部件获取建议，以及如何通过手风琴、对话框和选项卡在类别中显示大量内容。