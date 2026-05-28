# 涵盖如何通过 Oracle、MySQL、SQL Server 等进行数据库管理的各类书籍

为了让菜单显示在左侧，内容显示在右侧，你需要创建一个表格，并将菜单放入第一列，将包含相关菜单项信息的段落放入表格的第二列。

为了让无序列表元素呈现菜单的外观，你需要对 `<u>`、`<li>` 和 `<a>` 这三个元素应用特定的样式。你在样式表文件中编写它们的类型选择器，以便其中的属性可以自动应用于这三个元素。样式表文件如下：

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

显示悬停菜单项信息的 jQuery 代码如下：

**Contextualjq.js**

```javascript
$(document).ready(function() {
$('.web').hide();
$('.prog').hide();
$('.rdbms').hide();
$('#webd').hover(function(event){
$('.web').show();
$('.prog').hide();
$('.rdbms').hide();
$('#webd').addClass('hover');
}, function(){
$('#webd').removeClass('hover');
});
$('#pgmng').hover(function(event){
$('.web').hide();
$('.prog').show();
$('.rdbms').hide();
$('#pgmng').addClass('hover');
}, function(){
$('#pgmng').removeClass('hover');
});
$('#datab').hover(function(event){
$('.web').hide();
$('.prog').hide();
$('.rdbms').show();
$('#datab').addClass('hover');
}, function(){
$('#datab').removeClass('hover');
});
});
```

## 工作原理

在样式表文件中，类型选择器 `ul` 包含设置为 `200px` 的 `width` 属性，用于定义菜单标题 `Books` 的宽度。类型选择器 `ul li ul` 应用于菜单项。它包含设置为 `none` 的 `list-style-type` 属性，用于移除无序列表元素中的传统项目符号。`margin` 属性设置为 `5`，使菜单项相对于菜单标题看起来略有缩进。`width` 属性设置为 `200px`，用于定义菜单项的宽度以容纳所有内容。类型选择器 `a` 包含设置为 `block` 的 `display` 属性，使锚点元素显示为块状而非独立元素。`border-bottom` 属性设置为 `1px solid #fff`，在每个锚点元素下方创建 1px 的纯白色边框（作为分隔线）。`text-decoration` 属性设置为 `none`，移除超链接下方常见的下划线。所有锚点元素的背景色设置为蓝色，前景色设置为白色。`padding` 属性设置为 `.5em`（即默认字体大小的 50%），用于定义锚点文本与其边框之间的间距。

类型选择器 `li` 设置为 `inline`，以移除列表项之间的任何空白。

CSS 类 `.hover` 包含 `background` 属性，用于在用户点击菜单项时，将其（锚点元素）的背景色设置为黑色。

## jQuery 代码的含义

首先，你隐藏存储在三个段落（对应各菜单项）中的所有信息。也就是说，你隐藏了类 `web`、`prog` 和 `rdbms` 的三个段落中存储的信息，因为你只会在鼠标悬停相关菜单项时才显示它们。

然后，你为第一个菜单项 **Web Development**（即 id `webd` 的锚点元素）附加一个悬停事件。在悬停事件的第一个事件处理函数（当鼠标悬停于此菜单项时执行）中，你将类 `web` 的段落（包含 **Web Development** 的信息）设置为可见模式，向用户显示与 Web 开发书籍相关的信息。你保持其余段落元素隐藏。也就是说，类 `prog` 和 `rdbms` 的段落元素保持隐藏。此外，你将样式规则 `.hover`（在样式表中定义）中定义的属性应用于悬停的菜单项以突出显示它，并在鼠标指针移开菜单项时执行的悬停事件的第二个事件处理函数中移除 `hover` 样式规则。

接着，你为第二个菜单项 **Programming**（即 id `pgmng` 的锚点元素）附加一个悬停事件。在悬停事件的第一个事件处理函数（当鼠标悬停于此菜单项时执行）中，你将类 `prog` 的段落（包含 **Programming** 主题的信息）设置为可见模式，向用户显示与编程书籍相关的信息。你保持其余段落元素隐藏。也就是说，类 `web` 和 `rdbms` 的段落元素保持隐藏。此外，你将样式规则 `.hover`（在样式表中定义）中定义的属性应用于悬停的菜单项以突出显示它，并在鼠标指针移开菜单项时执行的悬停事件的第二个事件处理函数中移除 `hover` 样式规则。

最后，你为第三个菜单项 **RDBMS**（即 id `datab` 的锚点元素）附加一个悬停事件。在悬停事件的第一个事件处理函数（当鼠标悬停于此菜单项时执行）中，你将类 `rdbms` 的段落（包含 **RDBMS** 主题的信息）设置为可见模式，向用户显示与 RDBMS 书籍相关的信息。你保持其余段落元素隐藏。也就是说，类 `web` 和 `prog` 的段落元素保持隐藏。此外，你将样式规则 `.hover`（在样式表中定义）中定义的属性应用于悬停的菜单项以突出显示它，并在鼠标指针移开菜单项时执行的悬停事件的第二个事件处理函数中移除 `.hover` 样式规则。

执行上述 jQuery 代码后，你将得到一个包含三个菜单项的菜单。当你鼠标悬停在任何菜单项上时，该菜单项将被突出显示，并显示与其相关的信息，如图 5-4 所示。

![../images/192218_2_En_5_Chapter/192218_2_En_5_Fig4_HTML.jpg](img/192218_2_En_5_Fig4_HTML.jpg)

**图 5-4** 菜单项在鼠标悬停时保持突出显示，并显示相关信息

## 5.4 创建带访问键的导航菜单

### 问题

你希望显示一个包含几个菜单项的菜单。你希望显示菜单项的访问键。访问键代表菜单项的快捷键。此外，你希望当鼠标悬停在任何菜单项上时，显示与之相关的信息。无论是鼠标悬停在菜单项上，还是按下任何菜单项的访问键，信息都必须显示。当用户点击菜单项时，他们应被引导到相关的网站。

### 解决方案

创建一个 HTML 文件来展示标题为**书籍**的菜单以及三个菜单项。你可以借助无序列表来创建该菜单及其三个菜单项。列表项中包含用于表示菜单项的锚点元素。此外，你还需要用三个段落来撰写这三个菜单项的信息。为了让你想要表示成快捷键的菜单项字符显示为下划线形式，你将其嵌套在 class 为 `hot` 的 `span` 元素中。HTML 文件内容可能如下所示：

**Navigationmenu.html**

```html
<ul>
  <li>书籍</li>
  <ul>
    <li><a href="#" id="webd"><span class="hot">W</span>eb 开发</a></li>
    <li><a href="#" id="pgmng"><span class="hot">P</span>编程</a></li>
    <li><a href="#" id="datab"><span class="hot">R</span>DBMS 数据库</a></li>
  </ul>
</ul>
<p class="web">涵盖如何通过 ASP.NET、PHP、JSP 等实现 Web 开发的各类书籍。</p>
<p class="prog">涵盖如何通过 C、C++、Java 等培养编程技能的各类书籍。</p>
<p class="rdbms">涵盖如何通过 Oracle、MySQL、Sql Server 等进行数据库管理的各类书籍。</p>
```

为了让无序列表元素呈现出菜单的外观，你需要对 `<ul>`、`<li>` 和 `<a>` 这三个元素应用某些样式。你可以在样式表文件中编写它们的类型选择器，以便其中的属性能够自动应用于这三个元素。样式表文件的内容可能如下所示：

**stylehover.css**

```markdown
## Navigationjq.js

```css
ul {
  width: 200px;
}
ul li ul {
  list-style-type: none;
  margin: 5px;
  width: 200px;
}
a {
  display: block;
  border-bottom: 1px solid #fff;
  text-decoration: none;
  background: #00f;
  color: #fff;
  padding: 0.5em;
}
li {
  display: inline;
}
.hover {
  background: #000;
}
.hot {
  text-decoration: underline;
}
```

以下 jQuery 代码用于在按下快捷键或鼠标悬停菜单项时显示其相关信息。同时，通过应用某些样式规则，悬停的菜单项会被高亮显示。

```javascript
$(document).ready(function() {
  $('.web').hide();
  $('.prog').hide();
  $('.rdbms').hide();
  $('body').keypress(function(event){
    if(String.fromCharCode(event.keyCode)=="w" || String.fromCharCode(event.keyCode)=="W") {
      $('#webd').hover();
    }
    if(String.fromCharCode(event.keyCode)=="p" || String.fromCharCode(event.keyCode)=="P") {
      $('#pgmng').hover();
    }
    if(String.fromCharCode(event.keyCode)=="r" || String.fromCharCode(event.keyCode)=="R") {
      $('#datab').hover();
    }
  });
  $('#webd').hover(function(event){
    $('.web').show();
    $('.prog').hide();
    $('.rdbms').hide();
    $('#webd').addClass('hover');
  }, function(){
    $('#webd').removeClass('hover');
  });
  $('#pgmng').hover(function(event){
    $('.web').hide();
    $('.prog').show();
    $('.rdbms').hide();
    $('#pgmng').addClass('hover');
  }, function(){
    $('#pgmng').removeClass('hover');
  });
  $('#datab').hover(function(event){
    $('.web').hide();
    $('.prog').hide();
    $('.rdbms').show();
    $('#datab').addClass('hover');
  }, function(){
    $('#datab').removeClass('hover');
  });
});
```
```