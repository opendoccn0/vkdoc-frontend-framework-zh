# CSS 文件中的图像样式设置

在 CSS 文件中，可以看到图像元素被设置为`300px`宽和`200px`高。此外，图像周围显示`5px`厚的红色边框，并且在边框内（边框与图像之间）创建了`10px`的内边距。同时，在边框外部创建了`10px`的外边距。

带有`slideshow` ID 的`<div>`元素的`margin`被设置为`30px`。`<div>`元素的`position`设置为`relative`，其`width`和`height`分别设置为`350px`和`250px`。`<div>`元素的宽度和高度设置是为了确保一次只显示一张图像。`padding`空间被设置为`10px`（即图像与`<div>`元素边框之间的间距被设置为`10px`）。`<li>`元素的`position`设置为`absolute`（即这些列表项相对于它们的祖先元素`<div>`进行定位）。

以下 jQuery 代码将使浏览器窗口顶部中央位置只显示一张图像，然后该图像会在片刻后消失，并被序列中的下一张图像取代。

**Animation1jq.js**

```javascript
$(document).ready(function() {
  $("#slideshow ul li").slice(1).hide();
  setInterval(function() {
    $('#slideshow ul li:first')
      .fadeOut(500)
      .next()
      .fadeIn(500)
      .end()
      .appendTo('#slideshow ul');
  }, 2000);
});
```

这段 jQuery 代码使用了`slice()`、`next()`、`end()`、`setInterval()`和`appendTo()`方法，因此我们首先快速了解一下它们。

## slice()

从所选元素中提取一组元素，从指定的索引位置开始提取。

**语法：**

*   `starting_index_location`表示开始提取的索引位置。索引位置从`0`开始。如果使用负值，则表示从末尾开始提取。
*   `stop_index_location`是要提取到的索引位置。如果省略此参数，则提取到集合的末尾。

```javascript
$(selector).slice(starting_index_location, stop_index_locatin)
```

## next()

获取所选元素的下一个兄弟元素。兄弟元素是指具有相同父元素的元素。

**语法：**

```javascript
$(selector).next(filter)
```

其中`filter`表示用于查找下一个兄弟元素的表达式。

## end()

结束最近的操作，并将匹配的元素恢复到之前的状态。

**语法：**

```javascript
recent_operation(s).end()
```

## setInterval()

用于按指定时间间隔调用函数或执行某些操作。重新调用函数或执行操作的时间以毫秒为单位指定。此方法将持续调用所需函数或执行所需操作，直到调用`clearInterval()`方法或关闭窗口。

## appendTo()

将指定元素插入到所选元素的末尾。

**语法：**

*   `required_elements`表示要插入的内容。
*   `selected_element`表示要追加元素的所选元素。

```javascript
$(required_elements).appendTo(selected_element)
```

如果`required_element`已经存在，那么它将被从其当前位置移除，并追加到所选元素中。

在 jQuery 代码中，首先隐藏从索引位置`1`到末尾的所有列表项（即除了第一张图像外，所有通过列表项显示的图像都不可见）。然后设置一个函数，每隔`2000`毫秒执行一次。在该函数中，通过第一个列表项显示的第一张图像在`500ms`内缓慢消失（参见图 7-1(a)）。接着，第二张图像在`500ms`内缓慢显示（参见图 7-1(b)）。然后将第一张图像追加到无序列表的末尾。此函数将每隔`2000`毫秒持续执行。再次，已变为第一个列表项的第二张图像逐渐消失，下一个列表项（即第三张图像）缓慢显示。第二张图像被添加到无序列表的末尾（位于之前追加的第一张图像之后）。这个过程会无限重复。

![images/192218_2_En_7_Chapter/192218_2_En_7_Fig1_HTML.jpg](img/192218_2_En_7_Fig1_HTML.jpg)

**图 7-1** (a) 第一张图像可见。(b) 第一张图像消失并被第二张图像取代

---

## 7.2 制作弹跳球

### 问题

您希望使用动画让球弹跳。每次弹跳时，球升起的高度减半，最终球停止。

### 解决方案

显示球图像的 HTML 代码如下：

**Animation2.html**

您可以在该代码中看到，通过使用`<img>`元素显示一个球。为了对球图像应用样式，创建了一个 CSS 文件，代码如下：

**Animation2style.css**

```css
#ball {
  position: absolute;
}
```

球的`position`设置为相对于`body`元素的`absolute`。现在可以通过 jQuery 代码应用`bottom`属性轻松实现球的弹跳。

使球弹跳的 jQuery 代码如下：

**Animation2jq.js**

```javascript
$(document).ready(function() {
  function bounce() {
    var height = 250;
    var speed = 1000;
    for (var i = 1; i <= 6; i++) {
      $('#ball').animate({
        'bottom': height
      }, speed);
      $('#ball').animate({
        'bottom': 0
      }, speed);
      height = height / 2;
    }
  }
  bounce();
});
```

定义了一个名为`bounce`的函数。在该函数中，`height`和`speed`分别初始化为`250`和`1000`。由于您希望球在停止前弹跳六次，因此`for`循环设置为运行六次。您可以根据需要让球弹跳任意次数。在`for`循环的每次迭代中，球的高度将减半（即球的高度除以`2`）。首先，球以动画形式逐渐上升到一定高度，然后球回到底部（即球触地）。在进入下一次`for`循环迭代之前，球的高度减半（除以`2`）。文档就绪后调用`bounce`函数，球将看起来在弹跳，并且每次弹跳时高度减半，最终停止（参见图 7-2）。

![images/192218_2_En_7_Chapter/192218_2_En_7_Fig2_HTML.jpg](img/192218_2_En_7_Fig2_HTML.jpg)

**图 7-2** 弹跳的球。球将垂直上下弹跳

---

## 7.3 在框内垂直向上滚动图像

### 问题

您有多张图像，希望它们在位于浏览器窗口中央顶部的框内持续向上滚动。在最后一张图像之后，将从第一张图像继续滚动。

### 解决方案

通过无序列表的列表项显示五张图像的 HTML 代码如下。无序列表嵌套在`<div>`元素内。

**Animation3.html**



