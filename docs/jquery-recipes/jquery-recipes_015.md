# 6. 实现动画

在本章中，您将学习如何将动画应用于不同的 HTML 元素。您将在本章中制作以下实例：

*   将图像向右然后向左动画化
*   管理和操纵 jQuery 队列
*   单击“下一个”和“上一个”按钮时逐个显示图像
*   鼠标悬停在图像上时放大图像
*   单击**阅读更多**链接时显示详细信息
*   使用动画展开和折叠列表

## 6.1 将图像向右然后向左动画化

### 问题
您有一张图像，希望它从左到右动画化，然后再返回其原始位置。

### 解决方案
以下是一个 HTML 程序，显示网页标题、一个按钮和一张图像：

**Animation1.html**

```html
<!DOCTYPE html>
<html>
<head>
<title>电子产品</title>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
<script src="Animation1jq.js"></script>
</head>
<body>
<h1>我们经营电子产品</h1>
<button id="anim">动画化图像</button>
<br>
<img id="pic1" src="chip.jpg" width="200" height="100">
</body>
</html>
```

您可以在上面的代码中看到，使用了一个段落元素来显示文本“**我们经营电子产品**”。文本下方是一个标签为“**动画化图像**”的按钮。为了唯一标识它，该按钮被赋予了一个 ID `anim`。按钮下方显示了芯片图像，宽度为 200px，高度为 100px。
将图片从左到右然后返回其原始位置进行动画化的 jQuery 代码如下：

**Animation1jq.js**

```javascript
$(document).ready(function() {
$("button#anim").click( function() {
$("img#pic1").animate({ left: '350px'}, 'slow',
function(){
$("img#pic1").animate({ left: '0px'}, 'slow');
});
});
});
```

这段 jQuery 代码使用了`left`属性，让我们快速了解一下它。

### `left` 属性
它设置 HTML 元素相对于浏览器窗口左边框的位置。有效的选项包括：

*   `distance`：元素被定位在指定的距离，单位如 px、cm 等。
*   `%`：元素的距离被设置为容器的指定百分比。
*   `auto`：浏览器确定元素距离左边框的位置。这是默认选项。
*   `initial`：选择默认值作为此元素的值。
*   `inherit`：此属性的值从其父元素继承。

### `position` 属性
在使用`left`属性之前，必须设置`position`属性，因为除非元素被定位，否则`left`属性将无法工作。以下是`position`属性的有效选项：

*   `absolute/fixed`：元素的左边缘将被设置为指定的值。
*   `relative`：元素的左边缘将相对于其当前位置设置。
*   `sticky`：它将根据其位置表现为`relative`或`fixed`。此选项不会让元素离开屏幕。
*   `static`：`left`属性将不起作用。

### 工作原理
当点击 ID 为`anim`的按钮时，ID 为`pic1`的图像会从当前位置以慢速向右方向动画化，并在距离浏览器屏幕左边框 350px 的位置停止（见图 6-1）。在`animate`方法的回调函数中（即当图像到达距离左边框 350px 的右侧目的地时），回调函数将执行，该函数会以慢速将图像向左方向动画化，并在图像到达距离浏览器屏幕左边框 0px 的位置时停止。

![../images/192218_2_En_6_Chapter/192218_2_En_6_Fig1_HTML.jpg](img/192218_2_En_6_Fig1_HTML.jpg)

*图 6-1*
*单击按钮时，图像向右方向动画化，然后又向左方向动画化*

在回调函数中，您可以放置另一张图片。让我们修改上面的 jQuery 代码，使得芯片图像向右动画化，同时其高度和宽度增加，最后芯片图像被笔记本电脑图像替换。jQuery 文件 `Animation1jq.js` 显示了这样做的代码。

**Animation1jq.js**

```javascript
$(document).ready(function() {
$("button#anim").click( function() {
$("img#pic1").animate({ left: '350px', width: '400px', height: '350px'}, 'slow',
function(){
$("img#pic1").attr("src", "computer.jpg");
});
});
});
```

最初，芯片图像和按钮将如图 6-2(a) 所示。当单击 ID 为`anim`的按钮时，ID 为`pic1`的芯片图像会从其当前位置向右方向动画化。芯片图像将一直动画化直到到达距离浏览器屏幕左边框 350px 的位置。在图像动画化过程中，其宽度将慢慢增加到 400px，高度也将慢慢增加到 350px（见图 6-2(b)）。在动画结束时（即当芯片图像变为 400px 宽和 350px 高时），它将通过回调函数被笔记本电脑图像替换（见图 6-2(c)）。

![../images/192218_2_En_6_Chapter/192218_2_En_6_Fig2_HTML.jpg](img/192218_2_En_6_Fig2_HTML.jpg)

*图 6-2*
*(a) 出现芯片图像和按钮。 (b) 芯片图像向右动画化，其宽度和高度随着动画增加。 (c) 芯片图像被笔记本电脑图像替换*

## 6.2 管理和操纵 jQuery 队列

### 问题
您在图像上执行了几个动画方法，这些方法存储在 jQuery 队列中。您根据需要操纵存储在队列中的方法。

### 解决方案
显示将要在其上执行不同动画方法的图像的 HTML 程序如下：

**Animation2.html**

```html
<!DOCTYPE html>
<html>
<head>
<title>jQuery 队列演示</title>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
<script src="Animation2jq.js"></script>
</head>
<body>
<p>jQuery 队列演示</p>
<img class="pic" id="pic1" src="test.jpg" width="200" height="100">
<br>
<button id="start">开始动画</button>
<button id="showQueue">显示队列</button>
</body>
</html>
```

您可以在上面的程序中看到，显示了一张宽度为 200px、高度为 100px 的图像。该图像被分配了类`pic`和 ID`pic1`。应用某些动画任务到图像并显示 jQuery 队列长度的 jQuery 代码如下：

**Animation2jq.js**

```javascript
$(document).ready(function() {
$("#start").click(function() {
$("#pic1")
.slideUp(2000)
.slideDown(2000)
.fadeOut(2000)
.fadeIn(2000);
});
$("#showQueue").click(function() {
alert("队列长度: " + $("#pic1").queue().length);
});
});
```


```javascript
$(document).ready(function() {
$("img#pic1")
.animate({ "height" : 300 })
.fadeOut()
.fadeIn()
.animate({ "width" : 400 })
.slideToggle( 3000 )
var n =$("img#pic1").queue( "fx" ).length;
alert("队列长度为 "+n);
});
```

在这段 jQuery 代码中，使用了 `slideToggle()` 和 `queue()` 方法，因此我们来快速了解这两个方法。

### `slideToggle( )`

顾名思义，`slideToggle()` 方法在所选元素上切换 `slideUp()` 和 `slideDown()` 两种效果。如果元素是隐藏的，则会执行 `slideDown()` 方法使其可见；同样，如果元素是可见的，则会执行 `slideUp()` 方法使其不可见。

**语法：**

- `speed` 定义滑动速度。该参数为可选参数，默认值为 400 毫秒。有效选项为 `slow`、`fast` 和毫秒值。
- `easing` 参数决定不同阶段的动画速度。有效选项如下：
  - `swing`：使过渡在开始和结束时较慢，中间较快。这是默认选项。
  - `linear`：使过渡以恒定速度进行。

```
$(selector).slideToggle(speed,easing,callback)
```

### `.queue( )`

顾名思义，队列包含应在所选元素上运行的函数。这些函数可以根据需要进行操作。队列使一系列函数能够在元素上异步执行。它本质上是一个以先进先出（FIFO）顺序处理的函数数组。

**语法：**

```
$(selector).queue(queue_name)
```

其中参数 `queue_name` 表示队列的名称。默认的 jQuery 队列名为 `fx`。要获取对 jQuery 队列的引用，你可以在不传递函数参数的情况下调用 `.queue()` 方法。

以下方法用于操作队列：

- `push`：用于在队列末尾添加一个函数
- `pop`：用于从队列中移除最后一个函数
- `unshift`：用于在队列开头插入一个函数
- `shift`：用于从队列开头移除一个函数
- `dequeue()`：调用此方法表示你想移动到队列中的下一个项目（即你想从队列中移除最顶部的函数并执行它）。
- `clearQueue()`：此方法移除队列中所有尚未执行的函数。当前正在执行的函数不受影响。

### 工作原理

ID 为 `pic1` 的图片会执行动画（即其高度会从当前高度逐渐增加，直到达到 300 像素）。然后图片会慢慢消失，再慢慢重新出现。之后，图片将继续执行动画，宽度逐渐增加到 400 像素。接着，`slideToggle()` 方法会使图片慢慢消失。由于在所选元素（即图片）上排队了五个动作，因此你会通过警告对话框获得队列长度为 5，如图 6-3 所示。

![../images/192218_2_En_6_Chapter/192218_2_En_6_Fig3_HTML.jpg](img/192218_2_En_6_Fig3_HTML.jpg)

**图 6-3** 警告对话框显示队列长度（即图片上排队的动作计数）

### 从队列中弹出最后一个函数

你可以使用 `pop()` 函数从 jQuery 队列中移除最后一个函数。jQuery 文件 `Animation2jq.js` 可以修改如下：

**Animation2jq.js**

```
$(document).ready(function() {
$("img#pic1")
.animate({ "height" : 300 })
.fadeOut()
.fadeIn()
.animate({ "width" : 400 })
.slideToggle( 3000 )
var queue = $("img#pic1").queue();
var popped_func = queue.pop();
});
```

你从 `<img>` 元素获取对 jQuery 队列的引用，并将其赋给变量 `queue`。最后一个方法 `slideToggle(3000)` 会从队列中移除并赋给变量 `popped_func`，因为最后一个方法已不在队列中，所以不会执行。结果，芯片图片（在高度和宽度增加后）不会消失，而是保持原样。

你甚至可以使用 `unshift()` 方法移除队列中的最后一个函数并将其插入到开头，操作如下：

```
var queue = $("img#pic1").queue();
var popped_func = queue.pop();
queue.unshift(popped_func);
```

第一个增加图片高度的 `animate` 方法在运行应用程序时执行。然后，最后一个方法 `slideToggle(3000)` 通过 `pop()` 方法从队列末尾移除并赋给 `popped_func` 变量。接着，`popped_func` 变量中的最后一个方法被添加到队列开头。在图片高度增加后，`slideToggle(3000)` 方法执行，使图片消失。

你可以通过添加以下语句到 jQuery 代码中清除队列中存储的所有方法来停止动画：

```
$("img#pic1").clearQueue();
```

由于上述语句会删除队列中的所有方法，动画将在当前正在执行的方法完成后立即停止。你甚至可以在点击按钮时调用 `clearQueue()` 方法，允许用户随时停止动画。

你还可以通过用所需的方法范围重新定义队列，来运行队列中的指定方法，如以下代码所示：

```
$("img#pic1").queue(queue.slice(3,4));
```

这里，从第三个索引位置到第四个索引位置之间的语句将用于创建新队列。指定索引位置的语句是 `.animate({ "width" : 400 })`，因此新队列将只包含这条语句。结果，芯片图片的宽度会慢慢增加到 400 像素。仅此而已。不会发生其他任何事情，因为队列中没有其他内容。

## 6.3 通过点击“下一个”和“上一个”按钮逐个显示图片

### 问题

你有一些图片，并希望一次只显示一张。当用户点击“下一个”按钮时，序列中的下一张图片会显示出来。类似地，通过点击“上一个”按钮，之前显示的图片应再次出现。

### 解决方案

以下 HTML 程序显示五张图片以及左右箭头键。为了管理外边距和显示格式，图片被包含在一个无序列表中，而该列表又被包含在一个 `<div>` 元素中。

**animation3.html**

你可以看到，在上述代码中，定义了一个 ID 为 `image_slider` 的 `<div>` 元素。在 `<div>` 元素内部定义了一个无序列表元素。在无序列表元素内部定义了五个列表项，每个列表项中定义了一张图片。在无序列表元素下方，左侧显示一个左箭头图片表示“上一个”按钮，右侧显示一个右箭头图片表示“下一个”按钮。

为了一次只显示一张图片并隐藏其余图片，并且对 `<ul>` 和 `<div>` 元素应用内边距和其他显示格式，某些样式被写入了 CSS 样式表。

**Animation3style.css**

```
body {
padding: 10px;
}
#image_slider {
width: 210px;
height: 230px;
overflow: hidden;
margin: auto;
display: block;
}
#image_slider ul {
list-style: none;
width: 1200px;
height: 210px;
margin: 0;
padding: 0;
}
#image_slider li {
width: 210px;
height: 200px;
float: left;
}
.leftarrow {
float: left;
width: 20px;
height: 20px;
}
.rightarrow {
float: right;
width: 20px;
height: 20px;
}
```

在这个 CSS 样式表中，使用了 `padding`、`overflow`、`display` 和 `float` 属性，因此我们来快速了解它们。

好的，作为高级文档工程师和翻译员，我将遵循您的注意事项和示例，将给定的英文文本翻译成中文。


