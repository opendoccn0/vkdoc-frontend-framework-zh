# 5. 页面导航

在本章中，您将学习如何制作不同类型的菜单，以便导航到目标网站。您将在本章中学习的方案包括：

*   以面包屑导航的形式表示链接
*   带有悬停菜单项的菜单
*   创建上下文菜单
*   创建带有访问键的导航菜单
*   在右键单击时创建上下文菜单
*   两个包含各自菜单项的菜单
*   两个包含各自菜单项和子菜单项的菜单
*   制作手风琴菜单
*   制作动态可视化菜单

## 5.1 编写面包屑导航菜单

### 问题

您希望以面包屑导航的形式表示一个链接菜单。

### 解决方案

让我们将菜单**书籍**中的几个菜单项，即**Web 开发**、**编程**和**关系数据库管理系统**，以无序列表元素的形式表示。HTML 文件如下：

**Breadcrumb.html**

```
Books

Web Development
Programming
RDBMS
```

为了给列表项赋予面包屑导航的形状，您需要定义两个样式规则，`.liststyle` 和 `.ulistyle`，并带有一些样式属性，如下面的样式表文件 `style.css` 所示：

**style.css**

```
.liststyle {
background-image:url(arrow.jpg);
background-repeat:no-repeat;
background-position:left;
padding-left:30px;
display: inline;
}
.uliststyle {
list-style:none;
margin:0;
padding:0;
display: inline;
}
```



### jQuery 代码

将两个样式规则 `.uliststyle` 和 `.liststyle` 分别应用于无序列表及其元素的 jQuery 代码如下：

**Breadcrumbjq.js**

```javascript
$(document).ready(function() {
$('ul').addClass('uliststyle');
$('ul li ul li').addClass('liststyle');
});
```

### 工作原理

在 HTML 文件中，可以看到无序列表被分配了 `id` 为 `menu`，它由一个列表项 **Books** 组成，而该列表项本身又是一个包含三个元素（**Web Development**、**Programming** 和 **RDBMS**）的无序列表。此外，所有菜单项都指向一个假设的网站 `example.com`，当用户点击面包屑导航中的任意链接时，都会被引导至该目标网站。

在样式表文件中，`.liststyle` 规则将 `background-image` 属性设置为 `url(arrow.jpg)` 以显示箭头图像（请参考图 5-1）。`background-repeat` 属性设置为 `no-repeat`，使图像仅显示一次。`background-position` 属性设置为 `left`，使图像显示在其应用元素的左侧。`padding-left` 属性设置为 `30px`，在左侧创建 30px 的间距，`display` 属性设置为 `inline`，以消除块级元素之间的空格，使它们排成一行（无空格）。

样式规则 `uliststyle` 将 `list-style` 属性设置为 `none`，以移除无序列表中的传统项目符号。`margin` 和 `padding` 属性设置为 `0`，以移除列表项默认产生的传统空白，`display` 属性设置为 `inline`，使块级元素显示在同一行。

在 jQuery 代码中，样式规则 `.ulistyle` 被应用于无序列表元素，而 `.liststyle` 被应用于嵌套在无序列表第一个列表项内部的无序列表的列表项。

执行 jQuery 代码后，你将得到如图 5-1 所示的输出。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig1_HTML.jpg](img/192218_2_En_5_Fig1_HTML.jpg)

**图 5-1** 面包屑导航形式的锚点元素

## 5.2 为菜单项添加悬停效果

### 问题

你想显示一个包含若干菜单项的菜单。你还希望在菜单及其项目上实现悬停效果。

### 解决方案

创建一个 HTML 文件来表示菜单标题及其菜单项。你可以借助两个无序列表来实现，其中一个嵌套在另一个内部。

**Addinghover.html**

```html
<ul>
  <li>Books
    <ul>
      <li>Web Development</li>
      <li>Programming</li>
      <li>RDBMS</li>
    </ul>
  </li>
</ul>
```

在 HTML 文件中，你可以看到一个无序列表元素，其中包含一个列表项 **Books**，而它本身又是一个包含三个列表项的无序列表，分别代表 **Web Development**、**Programming** 和 **RDBMS** 的超链接。这些超链接指向一个名为 [`http://example.com`](http://example.com) 的假设网站，当用户点击任意菜单项时，就会被引导至该网站。

为了让无序列表元素具有菜单的外观，你需要对 `<u>`、`<li>` 和 `<a>` 这三个元素应用特定的样式。你在样式表文件中编写它们的类型选择器，这样其中的属性就能自动应用于这三个元素。样式表文件内容如下：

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

用于将悬停事件应用于锚点元素的 jQuery 代码如下：

**Addinghoverjq.js**

```javascript
$(document).ready(function() {
  $('a').hover(
    function(event){
      $(this).addClass('hover');
    },
    function(){
      $(this).removeClass('hover');
    }
  );
});
```

### 工作原理

类型选择器 `ul` 包含 `width` 属性，设置为 `200px` 以定义菜单标题 **Books** 的宽度。类型选择器 `ul li ul` 将应用于菜单项。它包含 `list-style-type` 属性，设置为 `none` 以移除无序列表元素中的传统项目符号。`margin` 属性设置为 `5`，使菜单项相对于菜单标题略微缩进。`width` 属性设置为 `200px`，以定义菜单项的宽度，容纳所有内容。

类型选择器 `a` 包含 `display` 属性，设置为 `block`，使锚点元素显示为块级元素而非独立元素。`border-bottom` 属性设置为 `1px solid #fff`，在每个锚点元素下方创建一个 1px 厚的纯白色边框（用作分隔线）。`text-decoration` 属性设置为 `none`，以移除通常出现在超链接下方的传统下划线。所有锚点元素的背景色设置为蓝色，前景色设置为白色。`padding` 属性设置为 `.5em`（即默认字体大小的 50%），以定义锚点文本与其边框之间的间距。

类型选择器 `li` 设置为 `inline`，以消除列表项之间的任何空白。CSS 类 `.hover` 包含 `background` 属性，当用户将鼠标悬停在任意锚点元素上时，该属性将菜单项（锚点元素）的背景颜色设置为黑色。

在 jQuery 代码中，你可以看到悬停事件被应用于锚点元素。回想一下，悬停事件包含两个事件处理函数：一个在鼠标指针移入任意锚点元素时调用，另一个在鼠标指针移出锚点元素时调用。在鼠标移入锚点元素时调用的事件处理函数中，你应用了 CSS 类 `hover`（在样式表文件中定义），使锚点元素的背景颜色变为黑色。在鼠标指针移出锚点元素时调用的事件处理函数中，你从锚点元素中移除 CSS 类 `hover`，使其恢复原样。

执行 jQuery 代码后，菜单将如图 5-2 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig2_HTML.jpg](img/192218_2_En_5_Fig2_HTML.jpg)

**图 5-2** 包含三个菜单项的 Books 菜单

当你将鼠标悬停在任意菜单项上时，其背景颜色会变为黑色，如图 5-3 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig3_HTML.jpg](img/192218_2_En_5_Fig3_HTML.jpg)

**图 5-3** 鼠标悬停时菜单项被高亮显示

## 5.3 创建上下文菜单

### 问题

你想显示一个包含若干菜单项的菜单。当鼠标悬停（鼠标指针移入）在任意菜单项上时，你想显示与其相关的信息，并且还想高亮显示该菜单项。当菜单项被点击时，用户将被引导至相关的网站。

### 解决方案

创建一个 HTML 文件来表示菜单标题 **Books** 及其三个菜单项。借助两个无序列表（一个嵌套在另一个内部）来创建菜单及其三个菜单项。列表项包含用于表示菜单项的锚点元素，并指向目标网站 [`http://example.com`](http://example.com)，用户在选择任意菜单项后会被引导至该网站（这是一个假设的网站）。此外，你在三个段落中编写了关于这三个菜单项的信息。HTML 文件如下：

**Contextualmenu.html**

```html
<ul>
  <li>Books
    <ul>
      <li>Web Development</li>
      <li>Programming</li>
      <li>RDBMS</li>
    </ul>
  </li>
</ul>
```



