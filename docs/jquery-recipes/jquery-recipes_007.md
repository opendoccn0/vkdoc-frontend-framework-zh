# 图书、电影、音乐

各类主题的图书价格合理，从网页开发、编程语言到教科书，均以大幅折扣出售，且免运费。此外，热门杂志、电子书和教程 DVD 也以实惠价格现货供应。

查找最新电影评论及好莱坞电影资讯，包括最新电影预告片、好莱坞新片发布、电影排期、娱乐新闻、名人访谈等。同时提供好莱坞女演员、男演员、视频、传记、作品集、照片、壁纸、音乐、笑话以及直播电视频道，尽在指尖。

寻找音乐视频、网络电台、音乐下载及所有最新音乐新闻与资讯。我们拥有按类型、语言和地区分类的大量音乐与歌曲收藏。所有下载均通过 RealAudio 流式传输。您还可以免费观看音乐视频，收听 AOL 电台，并搜索您喜爱的音乐艺人。

### 工作原理

在本方案中，你将使用与方案 3-12 中相同的外部样式表文件`stylebuttons.css`。该样式表的内容在此重复以供参考：

`stylebuttons.css`
```
.buttons{
width: 100px;
float: left;
text-align: center;
margin: 5px;
border: 2px solid;
font-weight: bold;
}
```

以下是用于隐藏段落文本并当按钮被点击时以动画效果显示段落内容的 jQuery 代码：

`textanimationjq.js`
```
$(document).ready(function() {
$('.books').hide();
$('.movies').hide();
$('.music').hide();
$('#booksbutton').on("mousedown", function() {
$('.books').show('slow');
$('.movies').hide();
$('.music').hide();
});
$('#moviesbutton').on("mousedown", function() {
$('.movies').show('slow');
$('.books').hide();
$('.music').hide();
});
$('#musicbutton').on("mousedown", function() {
$('.music').show('slow');
$('.books').hide();
$('.movies').hide();
});
});
```

在 HTML 文件中，你能看到文本**Books**、**Movies**和**Music**被包含在类`buttons`的`span`元素中，这样样式表中定义的类选择器`buttons`中的属性就能自动应用到它们上面。类选择器`buttons`包含了赋予这个文本按钮形状的属性。此外，这些按钮被分配了唯一的 ID`booksbutton`、`moviesbutton`和`musicbutton`，以便你可以单独为它们附加点击事件（即`mousedown`事件），并编写代码来隐藏旧文本（来自先前按钮点击的信息）并显示与所点击按钮相关的信息。

在 jQuery 代码中，你首先隐藏了类`books`、`movies`和`music`的段落文本（也就是说，网页加载之初只有按钮是可见的）。然后你将`mousedown`事件链接到 ID 为`booksbutton`的 HTML 元素上（即**Books**按钮）。当**Books**按钮被点击时，类`books`的段落内容会缓慢显示，呈现动画效果（其中包含与图书相关的信息），同时类`movies`和`music`的段落内容变得不可见，因此在屏幕上只显示所点击按钮对应的信息。

最初只显示**Books**、**Movies**和**Music**这三个按钮，如图 3-31 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig31_HTML.jpg](img/192218_2_En_3_Fig31_HTML.jpg)

图 3-31：三个按钮：图书、电影和音乐

当**Books**按钮被点击时，会显示与之相关的信息；也就是说，类`books`的段落会被显示出来，如图 3-32 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig32_HTML.jpg](img/192218_2_En_3_Fig32_HTML.jpg)

图 3-32：点击图书按钮时显示与图书相关的信息

类似地，如果点击**Movies**按钮，它会隐藏与图书或音乐相关的信息，并使与电影相关的信息（即类`movies`的段落）以动画效果缓慢出现在屏幕上，如图 3-33 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig33_HTML.jpg](img/192218_2_En_3_Fig33_HTML.jpg)

图 3-33：点击电影按钮时显示与电影相关的信息

### 添加鼠标悬停事件

除了对按钮应用点击事件，你还可以为它们附加`mouseover`事件。`mouseover`事件会在鼠标指针进入按钮时显示相应的信息（无需点击按钮）。附加`mouseover`事件的 jQuery 代码如下：

`textanimationhoverjq.js`
```
$(document).ready(function() {
$('.books').hide();
$('.movies').hide();
$('.music').hide();
$('#booksbutton').mouseover(function(){
$('.books').show('slow');
$('.movies').hide();
$('.music').hide();
});
$('#moviesbutton').mouseover(function(){
$('.movies').show('slow');
$('.books').hide();
$('.music').hide();
});
$('#musicbutton').mouseover(function(){
$('.music').show('slow');
$('.books').hide();
$('.movies').hide();
});
});
```

## 用滑动效果替换文本

### 问题

你想要一段文本被另一段文本替换；第一段文本缓慢消失的同时另一段文本逐渐出现。

### 解决方案

在此解决方案中，你将直接使用`css()`方法将 CSS 样式应用于元素，而不是从样式表中获取它们。假设你有一个 HTML 文件，其中包含两个段落元素，通过分配 ID`message1`和`message2`来区分彼此。

`replacingtext.html`
```
<p id="message1">jQuery 是一个开源项目</p>
<p id="message2">使用 jQuery 操作 DOM</p>
```

以下是实现滑动效果的 jQuery 代码：

`replacingtextjq.js`
```
$(document).ready(function() {
$('p#message1').css({'border': '2px solid', 'text-align': 'center','fontweight':'bold'}).hide();
$('p#message2').css({'backgroundColor': '#f00','color':'#fff','text-align': 'center','font-weight':'bold'}).on("mousedown", function() {
$(this).slideUp('slow');
$('p#message1').slideDown('slow');
}
);
});
```

### 工作原理

对于 ID 为`message1`的段落，你为其设置了 2 像素的实线边框，将文本在浏览器窗口居中，并设置为粗体显示。ID 为`message2`的段落的背景色设为红色，文本前景色设为白色，并在浏览器窗口中居中显示。

在 jQuery 代码中，一些文本会使用`slideDown()`方法逐渐消失，并被使用`slideUp()`方法慢慢出现的其他文本替换，所以让我们来看看这两个方法的工作原理。

`slideDown()`以滑动方式显示选中的元素。

```
.slideDown(speed, callback)
```

`speed`决定了动画的持续时间。可以以字符串形式指定为`fast`、`normal`或`slow`，也可以使用毫秒。毫秒数越大，动画持续时间越长。`callback`是动画完成后触发的函数。

相反，`slideUp()`以滑动方式使选中的元素不可见。

```
.slideUp(speed, callback)
```

`speed`和`callback`的含义与`slideDown()`中的相同。



