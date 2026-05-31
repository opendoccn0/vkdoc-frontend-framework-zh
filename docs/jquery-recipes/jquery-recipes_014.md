# 实现原理

在 HTML 文件中，请注意锚点元素的第一个字符被高亮显示，并作为快捷键使用。因此，**Web 开发**锚点元素的快捷键被设置为字符 `w`，这样一来，只需按下字符 `w`（或 `W`）就可以直接访问该菜单项。为了让用户知道 `w` 是快捷键，需要为其添加下划线。为了给菜单项**Web 开发**中的 `W` 添加下划线，你将其嵌套在 `span` 元素内，并为该 `span` 元素指定 class 名 `hot`，以便在样式表文件中对其进行标识。同理，所有你想要表示为快捷键的字符都被嵌套在 class 为 `hot` 的 `span` 元素中。

此外，为了让菜单显示在左侧、内容显示在右侧，你创建了一个表格，并将菜单放在第一列，将包含相关菜单项信息的段落放在表格的第二列。

在样式表文件中，类型选择器 `ul` 包含设置为 `200px` 的 `width` 属性，用于定义菜单标题**书籍**的宽度。类型选择器 `ul li ul` 应用于菜单项。它包含设置为 `none` 的 `list-style-type` 属性，用于移除无序列表元素的传统项目符号。`margin` 属性设置为 `5`，使菜单项相对于菜单标题看起来稍微缩进。`width` 属性设置为 `200px`，用于定义菜单项的宽度以容纳所有内容。

类型选择器 `a` 包含设置为 `block` 的 `display` 属性，使锚点元素显示为块状而不是独立元素。`border-bottom` 属性设置为 `1px solid #fff`，以便在每个锚点元素下方添加一个实心的 1px 白色边框（作为分隔符）。`text-decoration` 属性设置为 `none`，用于移除通常出现在超链接下方的传统下划线。所有锚点元素的背景色设置为蓝色，前景色设置为白色。`padding` 属性设置为 `.5em`（即默认字体大小的 50%），用于定义锚点文本与其边框之间的间距。

类型选择器 `li` 设置为 `inline`，用于移除列表项之间的任何空白。

CSS 类 `.hover` 包含 `background` 属性，用于在用户点击菜单项（锚点元素）时，将其背景色设置为黑色。

CSS 类 `.hot` 包含设置为 `underline` 的 `text-decoration` 属性，用于使每个菜单项的快捷键字符（嵌套在 class 为 `hot` 的 `span` 元素内）显示为下划线形式。

在 jQuery 代码中，最初所有三个段落元素都被隐藏，因为你希望只有在按下任何快捷键或悬停在任何菜单项上时，才显示相关信息。你还在 HTML 文件的 `body` 上附加了一个 `keypress` 事件，用于检测是否有按键被按下。如果发生任何 `keypress` 事件，你将使用条件语句来检查按下的键是否为以下字符之一：`w`、`W`、`p`、`P`、`r` 或 `R`。如果按下了上述任一字符，你将在相应的锚点元素上调用 `hover` 事件。因此，如果按下了字符 `w` 或 `W`，将调用 **Web 开发**（id 为 `webd` 的锚点元素）上的 `hover` 事件来显示相关信息。你还在所有三个菜单项上附加了 `hover` 事件。众所周知，`hover` 事件包含两个事件处理函数。在 `hover` 事件的第一个事件处理函数（当鼠标悬停在此菜单项上时执行）中，你将包含相关信息的段落设置为 `visible`（可见）模式，从而显示所需信息。同时保持其他段落元素隐藏。此外，你将样式规则 `.hover`（在样式表中定义）中定义的属性应用于悬停的菜单项以高亮显示它，并在 `hover` 事件的第二个事件处理函数（当鼠标指针从菜单项上移开时执行）中移除 `.hover` 样式规则。



## 5.5 创建右键上下文菜单

**问题**

您希望显示一段文本，当右键点击该文本时，屏幕上应出现一个上下文菜单。并且，上下文菜单的菜单项应具有悬停效果（即鼠标指针移过时菜单项高亮）。当按下 `Esc` 键时，上下文菜单应消失。

**解决方案**

创建一个包含段落元素和一个用于菜单的无序列表的 HTML 文件。无序列表的列表项代表菜单标题和菜单项。菜单项编写为嵌套在列表项内的锚点元素。锚点元素指向一个名为 `http://example.com` 的假设网站，点击任何菜单项，用户将被导航至该网站。HTML 文件可能如下所示：

**Contextrightclick.html**

```html
<p class="info">
书籍是信息的世界。俗话说，书籍是最好的朋友。智者总是拥有一个藏有多种书籍的图书馆。
</p>

<ul id="contextmenu">
<li>书籍
<ul>
<li><a href="http://example.com">Web 开发</a></li>
<li><a href="http://example.com">编程</a></li>
<li><a href="http://example.com">关系数据库管理系统</a></li>
</ul>
</li>
</ul>
```

您需要在外联样式表中定义一些样式规则，以使无序列表呈现菜单形状，并在鼠标指针悬停于菜单项上时高亮显示。外联样式表中的样式规则可能如下所示：

**stylehover.css**

```css
ul {
width: 200px;
}
ul li ul {
list-style-type:none;
margin: 5;
width: 200px;
}
a {
display:block;
border-bottom: 1px solid #fff;
text-decoration: none;
background: #00f;
color: #fff;
padding: 0.5em;
}
li {
display:inline;
}
.hover {
background: #000;
}
```

用于初始隐藏菜单并在用户右键点击段落元素时显示菜单的 jQuery 代码如下所示。该 jQuery 代码还实现了按下 `Esc` 键时上下文菜单消失的功能。

**Contextrightjq.js**

```javascript
$(document).ready(function() {
$('#contextmenu').hide();
$('.info').mousedown(function(event){
if(event.button==2){
$('#contextmenu').show();
$('#contextmenu').css({'position': 'absolute', 'left':event.screenX,
'top':event.screenY-70});
}
});
$('a').hover(function(event){
$(this).addClass('hover');
},function(){
$(this).removeClass('hover');
});
$('body').keypress(function(event){
if(event.keyCode==27)
{
$('#contextmenu').hide();
}
});
});
```

**工作原理**

显示上下文菜单时常见的问题是，当您右键点击段落元素以显示上下文菜单时，浏览器的上下文菜单也会作为默认菜单与您的菜单一同出现。为了禁用浏览器默认的上下文菜单，请在 body 元素中使用属性 `oncontextmenu="return false"`。段落元素被分配了类名 `info`，以便借助选择器在 jQuery 中访问它。用于显示上下文菜单的无序列表被分配了 id `contextmenu`。您可以看到，无序列表的第一个列表项代表文本**书籍**（它将作为菜单标题）。该列表项内部将包含一个无序列表，该列表代表菜单项。

在外联样式表文件中，类型选择器 `ul` 包含值为 `200px` 的 `width` 属性，用于定义菜单标题**书籍**的宽度。类型选择器 `ul li ul` 应用于菜单项。它包含值为 `none` 的 `list-style-type` 属性，用于移除无序列表元素的传统项目符号。`margin` 属性设置为 `5`，使菜单项相对于菜单标题稍微缩进。`width` 属性设置为 `200px`，用于定义菜单项宽度以容纳所有内容。

类型选择器 `a` 包含值为 `block` 的 `display` 属性，使锚点元素显示为块级元素而非内联元素。`border-bottom` 属性设置为 `1px solid #fff`，在每个锚点元素下方创建一个 1 像素宽的白色实线边框（作为分隔符）。`text-decoration` 属性设置为 `none`，以移除超链接下方通常出现的传统下划线。所有锚点元素的背景色设置为蓝色，前景色设置为白色。`padding` 属性设置为 `.5em`（即默认字体大小的 50%），用于定义锚点文本与其边框之间的间距。

类型选择器 `li` 设置为 `inline`，以移除列表项之间的任何空白。

CSS 类 `.hover` 包含 `background` 属性，用于在用户点击菜单项（锚点元素）时将其背景色设置为黑色。

在 jQuery 代码中，首先隐藏由 id 为 `contextmenu` 的无序列表表示的菜单。然后检查鼠标按钮是否在类名为 `info` 的段落元素上被按下。请回想，您在 HTML 文件中已将段落元素分配了类名 `info`。如果已按下，则检查按下的鼠标按钮是否为右键。`event` 对象的 `button` 属性包含值 `1`（左键按下）和值 `2`（右键按下）。如果是右键，则将屏幕上由 id 为 `contextmenu` 的无序列表元素表示的菜单设为可见。使用 `css()` 方法，使上下文菜单位于 `event` 对象的 `screenX` 和 `screenY` 属性指定的位置显示，这两个属性表示鼠标按钮按下时的位置。从 `screenY` 属性存储的坐标值中减去 70，使上下文菜单更靠近段落（即减少菜单位置与段落之间的间隙）。

此外，还为锚点元素（菜单和菜单项）绑定 `hover()` 事件。当鼠标指针移到任何菜单项上时，将外联样式表文件中定义的样式规则 `.hover` 中的样式属性应用于锚点元素（使菜单项背景色变为黑色）。当鼠标指针移开菜单项时，样式规则 `.hover` 中的样式属性将从锚点元素中移除，使其恢复初始状态。

最后，为 body 元素绑定一个 `keypress` 事件，以检测是否有按键被按下。如果有按键被按下，则检查是否为 `Esc` 键（`Esc` 键的键码为 27）。如果按下的是 `Esc` 键，则隐藏上下文菜单。



当在段落文本上右键单击鼠标时，屏幕上会出现上下文菜单。菜单中的菜单项将具有悬停效果，如图 5-6 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig6_HTML.jpg](img/192218_2_En_5_Fig6_HTML.jpg)

**图 5-6** 右键单击段落文本后出现的上下文菜单

## 5.6 创建两个包含独立菜单项的菜单

### 问题
你想要显示两个菜单，每个菜单都有各自的菜单项。你还希望菜单及其菜单项具有悬停效果。

### 解决方案
创建一个 HTML 文件，用于表示两个菜单标题及其对应的菜单项。你可以借助无序列表（一个嵌套在另一个内部）来实现这一点。

**Creatingtwomenu.html**

```
Books

Web Development
Programming
RDBMS

Movies

Latest Movie Trailers
Movie Reviews
Celebrity Interviews
```

从这段代码中可以看出，有一个 id 为 `dropdownmenu` 的无序列表，其中包含两个分配了类名 `mainmenu` 的列表项。这两个列表项代表菜单 **Books** 和 **Movies**。这两个列表项各自内部又包含一个包含三个元素的无序列表。**Books** 菜单有三个列表项：**Web Development**、**Programming** 和 **RDBMS**。同样地，列表项 **Movies** 包含一个包含三个元素的无序列表：**Latest Movie Trailers**、**Movie Reviews** 和 **Celebrity Interviews**。

要对无序列表应用样式，使其呈现为两个菜单及菜单项的外观，请参见以下样式表文件：

**Styletwomenu.css**

```
.mainmenu {float:left; width:220px; list-style-type:none; margin-right:5px;}
li.mainmenu ul {margin: 0;  }
a  {width: 200px;display:block; text-decoration: none; background: #00f;  color: #fff;padding: 0.5em;   border-bottom: 1px solid #fff; }
ul#dropdownmenu li a:hover {  background: #000;}
ul{ margin: 0; list-style: none; }
```

当鼠标指针移动到相应菜单标题上时，用于显示两组菜单项中其中一组的 jQuery 代码如下：

**Twomenujq.js**

```
$(document).ready(function(){
$('li.mainmenu').hover(
function() {
$('ul', this).show();
},
function() {
$('ul', this).hide();
}
);
});
```

### 工作原理
在样式表文件中，类选择器 `.mainmenu` 包含将自动应用于两个菜单标题 **Books** 和 **Movies** 的属性。其中 `float` 属性设置为 `left`，使第一个菜单标题在浏览器窗口中向左浮动（为第二个菜单标题在其右侧留出空间）。`width` 属性设置为 `220px`，使菜单标题宽度为 220 像素。`margin-right` 属性设置为 `5px`，在两个菜单标题之间创建 5 像素的间距。

类型选择器 `li.mainmenu ul` 包含将自动应用于嵌套在类 `.mainmenu` 列表项内的无序列表的样式属性（即应用于充当文本为 **Books** 和 **Movies** 的列表项菜单项的无序列表）。它包含的属性是 `margin` 属性，设置为值 0，使无序列表的列表项（菜单项，如 **Web Development**、**Programming** 等，属于两个菜单标题 **Books** 和 **Movies**）逐个显示（左侧没有任何层级间距）。

类型选择器 `a` 包含将应用于所有锚点元素（即应用于菜单及所有菜单项）的属性。`width` 属性设置为 `200px`，用于指定每个菜单项的宽度。`display` 属性设置为 `block`，使锚点元素表现为一个独立的块；`text-decoration` 属性设置为 `none`，用于移除超链接的传统下划线；`background` 属性将菜单标题和菜单项的背景色设置为蓝色；`color` 属性将菜单上文本（菜单标题和菜单项）的前景色设置为白色。`padding` 属性设置为 `.5em`，在菜单文本与其边框之间创建默认字号 50% 的间距。`border-bottom` 属性设置为 `1px solid #fff`，在每个锚点元素下方创建一条 1 像素宽的白色实线，作为菜单项之间的分隔符。

类型选择器 `ul#dropdownmenu li a:hover` 包含的样式属性将在悬停时自动应用于菜单标题及菜单项。它包含 `background` 属性，当鼠标指针悬停在其上方时，该属性会将菜单标题和菜单项的背景色更改为黑色。

从 jQuery 代码中可以看出，当鼠标指针移动到类 `mainmenu` 的列表项上时（即任何菜单标题上），会显示嵌套在该列表项内的无序列表（包含菜单项）。将鼠标指针从菜单标题移开，其菜单项将变为不可见，因为该列表项的无序列表被设置为隐藏模式。

初始时，两个菜单标题将如图 5-7 所示显示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig7_HTML.jpg](img/192218_2_En_5_Fig7_HTML.jpg)

**图 5-7** 两个菜单标题：Books 和 Movies

当鼠标指针移动到菜单标题 **Books** 上时，其菜单项（嵌套在文本为 **Books** 的列表项内的无序列表）将显示，如图 5-8 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig8_HTML.jpg](img/192218_2_En_5_Fig8_HTML.jpg)

**图 5-8** Books 菜单的菜单项显示并带有悬停效果

当鼠标指针移动到菜单标题 **Movies** 上时，其菜单项将显示，而菜单标题 **Books** 的菜单项将变为不可见，如图 5-9 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig9_HTML.jpg](img/192218_2_En_5_Fig9_HTML.jpg)

**图 5-9** Movies 菜单的菜单项带有悬停效果

## 5.7 创建两个包含子菜单项的菜单



### 问题
您希望显示两个包含菜单项的菜单，并为其中部分菜单项添加子菜单项。同时，还希望菜单、菜单项及子菜单项具有悬停效果。

### 解决方案
创建一个 HTML 文件，用于呈现两个菜单标题及其对应的菜单项。您还需要定义子菜单项。这可以通过使用无序列表（将一个列表嵌套在另一个列表中）来实现。HTML 文件内容如下：

**Twomenuwithsub.html**

```
<!DOCTYPE html>
<html>
<head>
<title>带有子菜单的双菜单</title>
<link rel="stylesheet" type="text/css" href="styletwomenusub.css">
<script type="text/javascript" src="http://ajax.googleapis.com/ajax/libs/jquery/1.3.2/jquery.js"></script>
<script type="text/javascript" src="Twomenuwithsubjq.js"></script>
</head>
<body>
<ul class="dropdown">
<li>书籍
<ul>
<li>编程</li>
<li>Web 开发
<ul>
<li>.Net</li>
<li>JSP</li>
</ul>
</li>
<li>关系数据库</li>
<li>Web 服务</li>
<li>开源</li>
</ul>
</li>
<li>电影
<ul>
<li>影评</li>
<li>名人访谈</li>
<li>最新好莱坞电影
<ul>
<li>阿诺德·施瓦辛格</li>
<li>西尔维斯特·史泰龙</li>
<li>布鲁斯·威利斯</li>
</ul>
</li>
<li>动作片
<ul>
<li>007：大战皇家赌场</li>
<li>第一滴血 III</li>
<li>喜剧电影</li>
</ul>
</li>
</ul>
</li>
</ul>
</body>
</html>
```

为无序列表分配的样式属性，使其以菜单标题、菜单项和子菜单项的形式呈现，如下所示：

**styletwomenusub.css**

```
a{ text-decoration: none; color:#000;}
ul{margin:0; list-style: none; }
ul.dropdown li {float: left;  background: cyan; }
ul.dropdown a:hover {background: #0f0; color: #00f; }
ul.dropdown li a {display: block; padding: 4px; border-right: 1px solid #000; }
ul.dropdown ul {width:150px; visibility: hidden; position: absolute;  }
ul.dropdown ul li {background: yellow; border-bottom: 1px solid #000; width:100%; }
ul.dropdown ul li a { border-right: none; width:100%; }
ul.dropdown ul ul {left:100%; width:100%;top: 0; }
.hover {position: relative; }
```

用于使菜单项和子菜单项在屏幕上显示的 jQuery 代码如下：

**Twomenuwithsubjq.js**

```
$(document).ready(function(){
$("ul.dropdown li").hover(function(){
$(this).addClass("hover");
$('ul:first',this).css('visibility', 'visible');
}, function(){
$(this).removeClass("hover");
$('ul:first',this).css('visibility', 'hidden');
});
$("ul.dropdown li ul li:has(ul)").find("a:first").append("  >");
});
```

### 工作原理
在 HTML 文件中，创建了一个无序列表，并为其指定类名 `dropdown`。该列表包含两个列表项，其文本内容分别为**书籍**和**电影**。这两个列表项各自又包含无序列表项，这些列表项被赋予了 `submenu` 类名。**书籍**列表项的无序列表包含五个列表项：**编程**、**Web 开发**、**关系数据库**、**Web 服务**和**开源**。在这些列表项中，**Web 开发**项包含一个无序列表，用于表示名为 `.Net` 和 `JSP` 的子菜单项。

类似地，**电影**列表项包含的无序列表包含四个列表项：**影评**、**名人访谈**、**最新好莱坞电影**和**动作片**。在这些列表项中，**最新好莱坞电影**包含一个无序列表，用于表示名为**阿诺德·施瓦辛格**、**西尔维斯特·史泰龙**和**布鲁斯·威利斯**的子菜单项。此外，**动作片**列表项包含一个无序列表，用于表示子菜单项**007：大战皇家赌场**、**第一滴血 III**和**喜剧电影**。

在样式表文件中，类型选择器 `a` 的 `text-decoration` 属性设为 `none`，以移除所有锚元素（即菜单标题、菜单项和子菜单项）传统的下划线；`color` 属性设为黑色，使所有菜单上的文本显示为黑色。

类型选择器 `ul` 的 `margin` 属性设为 `0`，以移除列表项左侧的层级缩进，并使菜单项上下排列。`list-style` 属性设为 `none`，以移除无序列表传统的项目符号。

类型选择器 `ul.dropdown li` 中定义的样式会自动应用于属于 `dropdown` 类的无序列表中的列表项（即菜单标题**书籍**和**电影**）。`float` 属性设为 `left`，使一个菜单标题显示在浏览器窗口左侧，为下一个菜单标题在其右侧显示留出空间。背景颜色设为青色。

属性选择器 `ul.dropdown a:hover` 包含 `background` 和 `color` 属性，分别用于将鼠标悬停的锚元素（所有菜单项）的背景色和前景色设置为绿色和蓝色。

类型选择器 `ul.dropdown li a` 包含的样式属性将应用于代表菜单标题**书籍**和**电影**的锚元素。其 `display` 属性设为 `block`，使锚元素作为独立的块级元素；`padding` 属性设为 `4px`，在菜单文本与其边框之间创建一些间距；`border-right` 属性设为 `1px solid #000`，在每个菜单标题右侧生成 1 像素的黑色边框（以显示其分隔性）。

类型选择器 `ul.dropdown ul` 包含的样式将应用于包含菜单项的无序列表。`width` 属性设为 `150px`，使每个菜单项宽 150 像素；`visibility` 属性设为 `hidden`，使整个菜单块保持隐藏，仅在鼠标悬停于菜单标题上方时可见。`position` 属性设为 `absolute`，使菜单块显示在各自菜单标题的下方。

类型选择器 `ul.dropdown ul li` 包含的属性将应用于所有代表菜单项的列表项。`background` 属性将所有菜单项和子菜单项的背景色设为黄色；`border-bottom` 属性设为 `1px solid #000`，在每个菜单项下方生成 1 像素的黑色边框以作分隔。

类型选择器 `ul.dropdown ul li a` 包含的属性将应用于所有代表菜单项和子菜单项的锚元素。`border-right` 属性设为 `none`，以移除菜单项右侧的边框（因为子菜单项将显示在菜单项右侧）。`width` 属性设为 `100%`，使锚元素占满所分配的 200 像素宽度。

类型选择器 `ul.dropdown ul ul` 应用于代表子菜单项的无序列表。`left` 属性设为 `100%`，使子菜单项在距离左侧 100% 的位置显示（即菜单项宽度之后），否则会与菜单项重叠。`top` 属性设为 `0`，使子菜单项与当前显示子菜单项的菜单项保持（距浏览器顶部边框）相同的距离。

样式规则 `.hover` 通过 jQuery 代码应用于列表项，使子菜单项相对于其菜单项显示在正确位置。

在开始理解 jQuery 代码之前，我们先了解一下代码中使用的 `:first` 的作用。



`:first`

这是一个自定义选择器，用于返回指定元素的第一个实例。

示例：

```
$('p:first')
```

该代码将返回第一个段落元素。

在上述 jQuery 代码中，当鼠标指针移动到任意菜单标题（即 `Books` 或 `Movies`）上时，样式表文件中定义的 CSS 类 `.hover` 的属性将被应用于该标题，并且第一个无序列表（对应菜单标题的菜单项）将变为可见。同样地，当鼠标悬停在任何包含无序列表（即以子菜单项形式存在）的菜单项上时，该无序列表也会显示出来（即子菜单项变为可见）。当鼠标指针离开菜单项或菜单标题时，菜单项或子菜单项将分别被隐藏。此外，对于所有嵌套有无序列表的列表项，其锚点元素后会追加 `>` 符号，以标明它包含子菜单项。

初始状态下，两个菜单标题 `Books` 和 `Movies` 如图 5-10 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig10_HTML.jpg](img/192218_2_En_5_Fig10_HTML.jpg)

**图 5-10** 菜单标题：Books 和 Movies

当鼠标指针移动到菜单标题 `Books` 上时，其菜单项将显示，如图 5-11 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig11_HTML.jpg](img/192218_2_En_5_Fig11_HTML.jpg)

**图 5-11** Books 菜单的菜单项（包含子菜单项的菜单项会显示 `>` 符号）

当鼠标指针移到带有子菜单的菜单项上时，子菜单项将显示，如图 5-12 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig12_HTML.jpg](img/192218_2_En_5_Fig12_HTML.jpg)

**图 5-12** Books 菜单的子菜单项高亮显示

同样的效果也适用于第二个菜单标题 `Movies`。当鼠标悬停时，其菜单项将变为可见。同样，当鼠标悬停在子菜单项上时，子菜单项也会显示，如图 5-13 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig13_HTML.jpg](img/192218_2_En_5_Fig13_HTML.jpg)

**图 5-13** Movies 菜单的子菜单项高亮显示

## 5.8 制作手风琴菜单

### 问题

你希望以手风琴菜单的形式显示两个菜单（即：当鼠标悬停时，被悬停菜单的菜单项将变为可见，而其他菜单标题的菜单项通过滑动向上或滑动向下的技术变为不可见）。你还希望当鼠标指针离开两个菜单时，菜单项消失。

### 解决方案

让我们创建一个 HTML 文件来表示两个菜单标题及其菜单项。我们借助一个无序列表来实现，其中一个嵌套在另一个内部。HTML 文件可能如下所示：

**Makingaccordion.html**

```
Books
Web Development
Programming
RDBMS

Movies
Latest Movie Trailers
Movie Reviews
Celebrity Interviews
```

为了对上述无序列表应用样式，使其呈现出手风琴菜单的外观，请使用以下文件：

**styleaccordion.css**

```
.menus{
width: 200px;
padding:5px;
margin:1px;
font-weight:bold;
background-color: #0ff;
}
.menuitems{
display:none;
}
a{
display:block;
border-bottom: 1px solid #fff;
text-decoration: none;
background: #00f;
color: #fff;
padding:10px;
font-weight:bold;
width: 190px;
}
.menuitems a:hover {
background: #000;
}
li {
display:inline;
}
ul{display:inline;}
```

用于显示悬停菜单标题的菜单项并隐藏其他菜单标题（鼠标指针移开）菜单项（带有滑动效果）的 jQuery 代码如下：

**Makingaccordionjq.js**

```
$(document).ready(function() {
$('p.menus').mouseout(function(){
$("div.menuitems'").slideUp("slow");
$('p').css({backgroundImage:""});
});
$('p.menus').mouseover(function(){
$(this).css({'background-image':"url(down.png)", 'background-repeat':"no-repeat",
'background-position':"right"}).next("div.menuitems").slideDown(500)
.siblings("div.menuitems").slideUp("slow");
$(this).siblings().css({backgroundImage:""});
});
});
```



### 工作原理

在 HTML 文件中，有两个类名为 `menus` 的段落元素，其文本分别为**书籍**和**电影**，用于表示两个菜单标题。每个段落元素后跟一个类名为 `menuitems` 的 `div` 元素，其中包含一个无序列表，每个列表各含三个列表项，用于表示每个菜单标题下的菜单项。文本为**书籍**的段落元素下方的无序列表包含三个列表项：**Web 开发、编程**和**关系型数据库**。同样，名为**电影**的段落元素下方的无序列表包含三个列表项：**最新电影预告片、影评**和**名人访谈**。

在样式表文件中，类选择器 `.menus` 中定义的属性将自动应用于类名为 `.menu` 的段落元素，使其呈现菜单标题的样式。`width` 属性设置为 `200px`，用于定义菜单标题宽度为 200 像素；`padding` 属性设置为 `5px`，用于在边框和菜单文本之间保留一定间距。`margin` 属性设置为 `1px`，用于在两个菜单标题之间保留 1 像素的间距。`font-weight` 属性设置为 `bold`，使菜单标题以粗体显示；通过将 `#0ff` 代码应用于 `background-color` 属性，将菜单标题的背景色设置为青色。

类选择器 `.menuitems` 中的属性将自动应用于类名为 `menuitems` 的 `div` 元素。其中 `display` 属性设置为 `none`，用于初始隐藏菜单项。

类型选择器 `a` 中定义的属性将应用于所有锚元素（即所有菜单项）。`display` 属性设置为 `block`，使锚元素表现为块级元素。`border-bottom` 属性设置为 `1px solid #fff`，用于在每个锚元素下方创建一条 1 像素宽的白色实线，以分隔所有菜单项。`text-decoration` 属性设置为 `none`，用于移除锚元素传统的下划线。背景和颜色属性分别用于将菜单项的背景色和前景色设置为蓝色和白色。`padding` 属性设置为 `10px`，用于定义菜单项文本与边框之间的间距。`font-weight` 属性设置为 `bold`，使菜单项以粗体显示；`width` 属性设置为 `190px`，使菜单项宽度为 190 像素。

属性选择器 `.menuitems a:hover` 中定义的属性将自动应用于嵌套在类名为 `menuitems` 的 `div` 元素内的锚元素，当鼠标指针悬停在菜单项上时生效。其中包含的背景属性会使悬停菜单项的背景色变为黑色。

类型选择器 `li` 包含一个设置为 `inline` 的 `display` 属性，用于移除列表项之间的任何间距。类似地，类型选择器 `ul` 的 `display` 属性也设置为 `inline`，用于移除无序列表上方和下方的间距。

以上 jQuery 代码的逐句含义如下：
您将 `mouseout` 事件附加到类名为 `menus` 的段落元素上（即菜单标题**书籍**和**电影**）。这么做的原因是，如果鼠标指针离开这两个菜单，您希望隐藏菜单项。接着，您将 `mouseover` 事件附加到类名为 `menus` 的段落元素上（即菜单标题**书籍**和**电影**）。然后，您使用 `.css()` 方法在被悬停的菜单标题上显示一个向下指示符的图片（以指示当前处于展开模式）。`background-repeat` 属性设置为 `no-repeat`，使其仅显示一次；`background-position` 属性设置为 `right`，使向下指示符出现在菜单标题的右端。通过下滑效果，使下一个元素（与选择器匹配的元素，即类名为 `menuitems`、包含被悬停段落元素的菜单项的 `div` 元素）的内容变为可见；同时，通过上滑效果，使与其同级的、与选择器匹配的元素（即另一个菜单标题对应的菜单项，如类名为 `menuitems` 的 `div` 元素）变为不可见。最后，从失去焦点的菜单项中移除背景图像。



执行上述 jQuery 代码后，菜单标题将依次出现，如图 5-14 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig14_HTML.jpg](img/192218_2_En_5_Fig14_HTML.jpg)

图 5-14
两个菜单标题：Books 和 Movies

将鼠标悬停在第一个菜单标题 **Books** 上时，其菜单项将以滑下效果显示，如图 5-15 所示。可以看到菜单标题带有一个向下指针，表示当前处于展开模式。此外，这些菜单项具有悬停效果（即鼠标指针移过时会高亮显示）。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig15_HTML.jpg](img/192218_2_En_5_Fig15_HTML.jpg)

图 5-15
Books 菜单的菜单项以滑下效果出现

同样，将鼠标指针移到另一个菜单标题（如 **Movies**）上时，其菜单项会显示，而 **Books** 菜单的菜单项则以滑上效果消失，如图 5-16 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig16_HTML.jpg](img/192218_2_En_5_Fig16_HTML.jpg)

图 5-16
Movies 菜单的菜单项以滑下效果出现

## 5.9 制作一个动态可视化菜单

**问题**
你想要制作一个带有曲线标签的导航菜单，该菜单包含三个菜单项：**Books**、**Movies** 和 **Music**。你希望菜单标签具有悬停效果（鼠标移过时高亮显示），并且当鼠标悬停在菜单标签上时，显示与之相关的信息。

**解决方案**
创建一个 HTML 文件，定义带有文本 **Books**、**Movies** 和 **Music** 的锚元素，并将它们嵌套在类名为 `buttons` 的 `span` 元素中。这些锚元素分别分配了 `booksbutton`、`moviesbutton` 和 `musicbutton` 作为 `id`（以便通过 jQuery 代码访问），并指向一个假设的网站 `example.com`，如果选中该菜单项，用户将被引导至该网站。HTML 文件如下所示：

**Dynamicvisualmenu.html**

```html

Books 
 Movies  
 Music 
Books of different subjects available at reasonable prices. Ranging from web development, programming languages and text books all are available at heavy discount. Shipping is free. Also available in stock the popular Magazines, E-books and Tutorial CDs at affordable prices.
Find new movie reviews & latest hollywood movie news. Includes new movie trailers, latest hollywood releases, movie showtimes, entertainment news, celebrity interviews etc. Also find Hollywood actress, actor, videos biography, filmography, photos, wallpapers, music, jokes live tv channels at your doorsteps
Find music videos, internet radio, music downloads and all the latest music news and information. We have a large collection of music and songs classified by type, language and region. All downloads are streamed through RealAudio. You can also watch free music videos, tune in to AOL Radio, and search for your favorite music artists.

```

在 `span` 元素下方，有三个段落元素，分别分配了 `books`、`movies` 和 `music` 作为类名。这些段落包含与三个菜单标签相关的信息。

对于此解决方案，你需要两张标签图片。一张图片用于菜单标签的左侧，以形成曲线斜坡，如图 5-17 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig17_HTML.jpg](img/192218_2_En_5_Fig17_HTML.jpg)

图 5-17
用于菜单标签左侧的图片

左侧图片保存为文件名 `tabl.jpg`，右侧菜单标签图片保存为文件名 `tabr.jpg`，如图 5-18 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig18_HTML.jpg](img/192218_2_En_5_Fig18_HTML.jpg)

图 5-18
用于菜单标签右侧的图片

图 5-17 和 5-18 中的两张图片是黑色的。你还需要同样的绿色图片（用于鼠标悬停在菜单标签上时）。与图 5-17 和 5-18 中具有左右斜坡的图片分别对应、但颜色为绿色的两张图片，保存为文件名 `tablselect.jpg` 和 `tabrselect.jpg`。

样式表文件 `style.css` 包含若干样式规则，用于使 `span` 元素呈现为标签导航菜单。`style.css` 文件如下所示：

**stylevisualmenu.css**

```css
.buttons{
background-image:url(tabl.jpg);
background-repeat:no-repeat;
background-position: left;
background-color:#000;
width: 80px;
float: left;
text-align: center;
}
a{
display:block;
background-image:url(tabr.jpg);
background-repeat:no-repeat;
background-position: right;
padding:3px;
text-decoration:none;
font-weight:bold;
color:#fff;
}
.rightselectfig{
display:block;
background-image:url(tabrselect.jpg);
background-repeat:no-repeat;
background-position: right;
padding:3px;
text-decoration:none;
font-weight:bold;
color:#fff;
}
.leftselectfig{
background-image:url(tablselect.jpg);
background-repeat:no-repeat;
background-position: left;
background-color:#0f0;
width: 80px;
float: left;
text-align: center;
}
```

用于为菜单标签应用悬停效果并显示相关信息的 jQuery 代码如下所示：

**Visualmenujq.js**

```javascript
$(document).ready(function() {
$('.books').hide();
$('.movies').hide();
$('.music').hide();
$('a').hover(
function(event){
$(this).addClass('rightselectfig');
$(this).parent().addClass('leftselectfig');
},
function(){
$(this).removeClass('rightselectfig');
$(this).parent().removeClass('leftselectfig');
}
);
$('#booksbutton').click(function(event){
event.preventDefault();
$('.books').show('slow');
$('.movies').hide();
$('.music').hide();
});
$('#moviesbutton').click(function(event){
event.preventDefault();
$('.movies').show('slow');
$('.books').hide();
$('.music').hide();
});
$('#musicbutton').click(function(event){
event.preventDefault();
$('.music').show('slow');
$('.books').hide();
$('.movies').hide();
});
});
```



### 工作原理

类选择器 `.buttons` 包含的样式属性会自动应用于类名为 `buttons` 的 span 元素（即全部三个文本：`Books`、`Movies` 和 `Music`）。其中，`background-image` 属性被设置为 `url(tabl.jpg)`，以使菜单文本旁显示图 5-17 中所示的图像；`background-repeat` 属性被设置为 `no-repeat`，使图像仅显示一次；`background-position` 属性被设置为 `left`，使图像出现在菜单文本左侧，为其左侧赋予一个斜边。

菜单选项卡的 `background` 颜色被设置为 `black`，`width` 被设置为 `80px`。`float` 属性被设置为 `left`，使菜单选项卡出现在浏览器窗口左侧，在其右侧留出空间（供其他菜单选项卡显示）。`text-align` 属性被设置为 `center`，使菜单文本在定义的 80px 宽度内居中显示。

类型选择器 `a` 中定义的属性会自动应用于所有锚元素。`display` 属性被设置为 `block`，使锚元素作为块级元素而非独立元素显示。`background-image` 属性被设置为 `tabr.jpg`，以将图 5-18 中所示的图像应用于菜单选项卡的右侧。`background-repeat` 属性被设置为 `no-repeat`，使图像仅显示一次。`background-position` 被设置为 `right`，使图像出现在右侧，为其右侧赋予一个斜边形状。`padding` 属性被设置为 `3px`，使菜单文本与其边框之间保持 3px 的间距。`text-decoration` 属性被设置为 `none`，以移除通常出现在锚元素下方的传统下划线。`font-weight` 属性被设置为 `bold`，使菜单文本以粗体显示；`color` 被设置为 `white`，使菜单文本以白色显示。

样式规则 `.rightselectfig` 包含当鼠标指针悬停于锚元素上时将应用的属性。其中 `display` 属性被设置为 `block`，使锚元素作为块级元素而非独立元素显示。`background-image` 属性被设置为 `tabrselect.jpg`，以将图 5-18 中所示绿色图像应用于菜单选项卡的右侧。`background-repeat` 属性被设置为 `no-repeat`，使图像仅显示一次。`background-position` 被设置为 `right`，使图像出现在右侧，为其右侧赋予一个斜边形状。`padding` 属性被设置为 `3px`，使菜单文本与其边框之间保持 3px 的间距。`text-decoration` 属性被设置为 `none`，以移除通常出现在锚元素下方的传统下划线。`font-weight` 属性被设置为 `bold`，使菜单文本以粗体显示；`color` 被设置为 `white`，使菜单文本以白色显示。

样式规则 `.leftselectfig` 包含当鼠标指针悬停于菜单选项卡按钮上将应用的属性。其中背景图像属性被设置为 `url(tablselect.jpg)`，以使菜单文本旁显示图 5-17 中所示的绿色图像。`background-repeat` 属性被设置为 `no-repeat`，使图像仅显示一次；`background-position` 属性被设置为 `left`，使图像出现在菜单文本左侧，为其左侧赋予一个斜边。菜单选项卡的 `background` 颜色被设置为 `green`，以营造悬停效果。`width` 被设置为 `80px`。`float` 属性被设置为 `left`，使菜单选项卡出现在浏览器窗口左侧，在其右侧留出空间（供其他菜单选项卡显示）。`text-align` 属性被设置为 `center`，使菜单文本在定义的 80px 宽度内居中显示。

在 jQuery 代码中，所有属于类 `books`、`movies` 和 `music` 的段落元素都被设为不可见，因为只有当鼠标悬停于对应的菜单选项卡上时，你才会显示它们。然后，你将悬停事件绑定到锚元素，并将样式规则 `.rightselectfig` 中定义的属性应用到被悬停的菜单选项卡，为其添加绿色，并在右侧添加图像（`tabrselect.jpg`）以呈现右侧斜边。你以相同方式处理左侧。

当鼠标不再悬停于选项卡上时，你移除样式规则 `.rightselectfig` 和 `.leftselectfig` 的样式属性，使菜单选项卡在鼠标移开后恢复为其初始外观。

接下来是选项卡的点击事件。在其中，你阻止表单在点击菜单选项卡时提交到服务器或导航到目标网站。然后，你显示与所点击选项卡关联的信息，并隐藏与其他选项卡关联的段落元素内容。



当您将鼠标悬停在 **Books** 菜单选项卡上时，您会发现其背景颜色变为绿色，并且还会显示与书籍相关的信息，如图 5-19 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig19_HTML.jpg](img/192218_2_En_5_Fig19_HTML.jpg)

*图 5-19*
*菜单选项卡在悬停时高亮显示，并显示相应的信息*

为了给显示的文本添加动画效果，您可以使用`slideDown()`和`slideUp()`方法，而不是简单的`show()`和`hide()`方法，如下面的 jQuery 代码所示：

**Menuslidejq.js**

```javascript
$(document).ready(function() {
$('.books').hide();
$('.movies').hide();
$('.music').hide();
$('#booksbutton').mouseover(function(){
$('.books').slideDown('slow');
$('.movies').slideUp('slow');
$('.music').slideUp('slow');
});
$('#moviesbutton').mouseover(function(){
$('.movies').slideDown('slow');
$('.books').slideUp('slow');
$('.music').slideUp('slow');
});
$('#musicbutton').mouseover(function(){
$('.music').slideDown('slow');
$('.books').slideUp('slow');
$('.movies').slideUp('slow');
});
});
```

## 5.10 总结
在本章中，您学习了如何创建不同类型的菜单，例如面包屑导航、上下文菜单、手风琴菜单和动态视觉菜单。您还学习了如何使用访问键访问菜单项以及如何创建具有悬停菜单项的菜单。
在下一章中，您将学习如何将动画应用于不同的 HTML 元素。您将学习从右侧和左侧动画化图像、操作 jQuery 队列、通过单击按钮逐个显示图像、放大图像、在单击“阅读更多”链接时显示详细信息以及使用动画展开和折叠列表。

