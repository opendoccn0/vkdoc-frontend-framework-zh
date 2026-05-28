# 十一、jQuery 图像滑块

您将通过构建著名的 jQuery 插件：image slider 来完成这本书。这将把你到目前为止只孤立研究过的书中的许多部分汇集在一起。您将使用动画来制作图像和事件的动画，让用户点击滑动条，最终得到一个可以投入生产的插件。你还会遇到你还没有研究过的新功能。例如，你可以把你的滑块挂在键盘上，这样用户就可以按向左或向右的箭头来导航。而且，通过允许用户暂停和播放滑块，以及让它每 20 秒自动播放一次动画，您将进一步增加复杂性。尽管你在第七章中制作了一个滑块，你将从头开始这个新的。

## 行动计划

在着手一个大项目之前，不管它是一个完整的网站还是一个插件，你都应该列出你想要实现的关键特性。这是你在本章要遵循的列表：

*   允许用户点击屏幕上的前进和后退按钮来浏览图像。
*   让用户使用左右箭头键浏览图像。
*   当到达滑块末尾时，使导航按钮循环到开头。
*   让幻灯片每 20 秒自动播放一次。
*   如果用户单击“下一步”或“上一步”按钮，重置滑块计时器，这样它就不会在用户单击按钮后自动滚动。

我们开始吧！

## 项目设置

您已经这样做了很多次，可能已经习惯了，但是您需要用适当的子文件夹创建一个新的项目目录，其中应该包含以下文件（暂时将它们全部留空）：

*   `index.html`
*   `css/style.css`
*   `scripts/app.js`
*   `scripts/slider.jquery.js`

你还应该下载最新版本的 jQuery 并保存到`jquery.js`。如果你已经安装了 Node.js，那么确保你已经安装了`http-server`。

编辑`index.html`的内容，看起来像下面的代码。这只是加载您的 JavaScript 和 CSS 文件，并设置将成为滑块的 HTML 结构。

```html
<!DOCTYPE html>
<html>
  <head>
    <title>Chapter 11, Image Slider</title>
    <link rel="stylesheet" href="css/style.css">
    <script src="scripts/jquery.js"></script>
    <script src="scripts/slider.jquery.js"></script>
    <script src="scripts/app.js"></script>
  </head>
  <body>
    <div class="slider">
      <ul>
        <li><img src=" http://placekitten.com/g/300/300 " alt="Kitten" width="300" height="300" /></li>
        <li><img src=" http://placekitten.com/g/300/300 " alt="Kitten" width="300" height="300" /></li>
        <li><img src=" http://placekitten.com/g/300/300 " alt="Kitten" width="300" height="300" /></li>
        <li><img src=" http://placekitten.com/g/300/300 " alt="Kitten" width="300" height="300" /></li>
        <li><img src=" http://placekitten.com/g/300/300 " alt="Kitten" width="300" height="300" /></li>
        <li><img src=" http://placekitten.com/g/300/300 " alt="Kitten" width="300" height="300" /></li>
        <li><img src=" http://placekitten.com/g/300/300 " alt="Kitten" width="300" height="300" /></li>
        <li><img src=" http://placekitten.com/g/300/300 " alt="Kitten" width="300" height="300" /></li>
        <li><img src=" http://placekitten.com/g/300/300 " alt="Kitten" width="300" height="300" /></li>
      </ul>
      <a href="#" class="button back">Back</a>
      <a href="#" class="button forward">Forward</a>
    </div>
  </body>
</html>
```

你将要使用的 CSS 和你在第七章中用于滑块的 CSS 几乎是一样的。它只是让无序列表大到足以水平容纳所有图片，然后让它所在的`div`的宽度仅够显示一张图片。这里我们使用的图片来自 [`http://unsplash.com`](http://unsplash.com)。

```css
body {
  padding: 50px;
}

.slider {
  width: 300px;
  overflow: hidden;
  height: 400px;
}

.slider ul {
  list-style: none;
  width: 3000px;
  height: 300px;
  margin: 0;
  padding: 0;
}

.slider li {
  float: left;
  width: 300px;
  height: 300px;
}

.button {
  font-family: Arial, sans-serif;
  font-size: 14px;
  display: block;
  padding: 6px;
  border: 1px solid #ccc;
  margin: 10px 0 0 0;
}

.back {
  float: left;
}

.forward {
  float: right;
}

a:link, a:visited {
  color: blue;
  text-decoration: underline;
}

a:hover {
  text-decoration: none;
}
```

HTML 和 CSS 就绪后，在命令行运行`http-server`，你应该会看到类似图 11-1 的东西。

![图 11-1。](img/A310335_2_En_11_Fig1_HTML.jpg)

图 11-1。The styled slider, complete with kittens

## 插件设置

现在在你选择的文本编辑器中打开`slider.jquery.js`。添加下面的代码，它只对您的插件进行初始设置。它通过用用户传入的设置扩展默认设置来建立`settings`变量（现在这是空的，但是随着您的继续，您会发现应该将变量转换为选项的地方）。然后它进入循环，该循环遍历调用插件的每个元素，并在其中设置一些初始变量。

```javascript
function($) {
  $.fn.slider = function(options) {
    var defaults = {};
    var settings = $.extend({}, defaults, options);
    return this.each(function() {
      var $slider = $(this);
      var $sliderList = $slider.children("ul");
      var $sliderItems = $sliderList.children("li");
      var $allButtons = $slider.find(".button");
      var $buttons = {
        forward: $allButtons.filter(".forward"),
        back: $allButtons.filter(".back")
      };
    });
  };
})(jQuery);
```

请注意，这段代码还将这两个按钮存储在一个对象中。这意味着您可以使用`$buttons.forward`按钮前进，使用`$buttons.back`按钮后退。将它们作为`$buttons.forward`放在一个对象中比每个都有一个变量更好读。要访问它们，您可以使用`filter()`方法缩小按钮集，只包含您需要的具有特定类的按钮。

接下来，进入您的`app.js`文件并添加以下内容：

```markdown
## 制作滑块动画

你在第七章中制作的滑块有一个用于制作滑块动画的实用函数。它有三个参数：方向、持续时间和回调。虽然你不会直接从章节 7 滑块中复制每一段代码，但是你会使用工具方法：

```js
var animateSlider = function(direction, duration, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left" : direction + "=300px"
  }, duration, callback);
};
```

注意一个小的调整：变量现在被称为`$sliderList`，而不是简单的`sliderList`。

> **Note**
> 你会注意到，现在我们使用的是混合变量，一些变量以`$`开头（`$sliderList`），一些没有（`settings`）。处理大量变量的一种方法是在开头给所有引用 jQuery 对象的变量一个`$`——以便区分它们。

将该方法添加到设置`$buttons`对象的行的正下方。现在是时候给按钮添加一个`click`事件来让滑块工作了。你可以用你在第七章中的同样方法来做这件事。当点击一个按钮时，检查它是否是后退按钮。如果是，以`"+"`为方向调用`animateSlider()`，否则以`"-"`调用。这个方法现在看起来很简单，事实也的确如此。稍后它将需要重构。

```js
$allButtons.on("click", function(event) {
  var isBackButton = $(this).hasClass("back");
  animateSlider((isBackButton ? "+" : "-"), 1000);
  event.preventDefault();
});
```

滑块在这一点上工作，但有一些大的陷阱。您可以无限地点击按钮，这意味着您可以滚动过去的最后一个图像，并在一个空白页结束。你会记得你在第七章中处理过这个问题，当滑块到达第一张/最后一张图片时，你简单地禁用了后退/前进按钮。这一次，你将会以不同的方式处理它，并使滑块连续循环，这样当你在最后一个图像时点击前进按钮将会把你带回到第一个图像。

## 无限循环

如果`margin-left`是 0，你知道滑块在开始，如果它的左边距是`-( (numberOfImages -1 ) * widthOfOneImage)`，你知道滑块在结尾。以下是检测滑块是在开头还是结尾的两个小方法：

```js
var isAtBeginning = function() {
  return parseInt($sliderList.css("margin-left"), 10) === 0;
};

var isAtEnd = function() {
  var endMargin = ($sliderItems.length - 1) * $sliderItems.first().children("img").width();
  return parseInt($sliderList.css("margin-left"), 10) === -endMargin;
};
```

记住，`$sliderList.css("margin-left")`会给你一个字符串——比如“300px ”，所以使用 JavaScript 的`parseInt()`来从中解析整数 300。`parseInt()`采用第二个参数，这是使用的基础。在这里，你可以发现你可能在这个滑块中不止一次地解析页边空白，所以把它变成一个新的实用方法。这整理了代码：

```js
var getLeftMargin = function() {
  return parseInt($sliderList.css("margin-left"), 10);
};

var isAtBeginning = function() {
  return getLeftMargin() === 0;
};

var isAtEnd = function() {
  var endMargin = ($sliderItems.length - 1) * $sliderItems.first().children("img").width();
  return getLeftMargin() === -endMargin;
};
```

编写一个额外的方法看起来会让你的代码更长，但是它极大地整理了前面的例子；另外，你很可能需要在其他地方使用它。

既然您可以检测滑块是在开头还是结尾，那么您需要对无限循环进行排序。

如果滑块在开头，点击了后退按钮，就需要一直走到结尾。如果滑块在末尾，并且单击了前进按钮，则需要一直跳到开头。前进按钮的行为稍微容易一些，因为将滑块返回到起点只是将左边距设置为 0。

您可以在所单击按钮的事件处理程序中完成此操作。如果单击的按钮不是后退按钮，并且您在末尾，那么您需要循环：

```js
$allButtons.on("click", function(event) {
  var isBackButton = $(this).hasClass("back");
  if(!isBackButton && isAtEnd()) {
    // loop to the beginning
  }
  animateSlider((isBackButton ? "+" : "-"), 1000); event.preventDefault();
});
```

要循环，您需要将滑块的边距设置为 0。因为您可能需要多次这样做，所以创建另一个实用方法，并将其插入到您定义`animateSlider()`方法的位置的正下方：

```js
var animateSliderToMargin = function(margin, duration, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left": margin
  }, duration, callback);
};
```

接下来你要制作动画，因为动画会让用户更清楚地看到发生了什么。下面的代码显示了如何在 click 处理程序中使用新方法。一旦这个改变被实现，你将能够无限循环地向前移动滑块。

```js
$allButtons.on("click", function(event) {
  var isBackButton = $(this).hasClass("back");
  if(!isBackButton && isAtEnd()) {
    animateSliderToMargin(0, 1000);
  } else {
    animateSlider((isBackButton ? "+" : "-"), 1000);
  }
  event.preventDefault();
});
```

接下来，您将使后退按钮工作。为此，您需要将边距设置为尽可能大的负边距。您在编写`isAtEnd()`方法时已经计算过了：

```js
var endMargin = ($sliderItems.length - 1) * $sliderItems.first().children("img").width();
```

因为您将再次使用它，所以您需要将它移到一个实用方法中，这样就不会重复。然而，在一个工具方法中使用它是多余的。当滑块初始化时，你可以简单地计算这个变量一次，然后在以后引用它。就在您定义变量`$buttons`的下方，添加以下内容：

```js
var endMargin = ($sliderItems.length - 1) * $sliderItems.first().children("img").width();
```

现在更新`isAtEnd()`方法，简单地使用：

```js
var isAtEnd = function() {
  return getLeftMargin() === -endMargin;
};
```

你要再做一个改变。与其保持`endMargin`为正值，并在需要时将其用作`-endMargin`，不如一开始就简单地将`endMargin`设为负值要容易得多。将`endMargin`的变量声明改为如下：

```js
var endMargin = -(($sliderItems.length - 1) * $sliderItems.first().children("img").width());
```

现在你的`isAtEnd()`方法更简单了：

```js
var isAtEnd = function() {
  return getLeftMargin() === endMargin;
};
```

现在，您可以在事件处理程序中使用它来使滑块在后退时无限循环，如下所示：
```

## 滑块插件逻辑

```js
$allButtons.on("click", function(event) {
  var isBackButton = $(this).hasClass("back");
  if(!isBackButton && isAtEnd()) {
    animateSliderToMargin(0, 1000);
  } else if(isBackButton && isAtBeginning()) {
    animateSliderToMargin(endMargin, 1000);
  } else {
    animateSlider((isBackButton ? "+" : "-"), 1000);
  }
  event.preventDefault();
});
```

首先，检查前进按钮，确认用户位于滑块上的最后一个图像。如果是这样，动画回到开始。如果没有，检查是否单击了后退按钮，用户是否在滑块的开始位置。如果是，动画回到结尾；否则，你只是像平常一样前后移动，因为用户既不在开始也不在结束。

如果你在浏览器中刷新`index.html`，你应该可以点击后退按钮，转到列表的最末尾。事实上，你现在应该可以随意点击后退和前进，而不会到达“终点”，因为一旦到达终点，你的滑块就会循环。

## 完整代码

这是一个休息一下，看看我们在哪里的好地方。下面的代码显示了我们的`slider.jquery.js`文件的全部内容:

```js
(function($) {

  $.fn.slider = function(options) {
    var defaults = {};
    var settings = $.extend({}, defaults, options);

    return this.each(function() {
      // store some initial variables
      var $slider = $(this);
      var $sliderList = $slider.children("ul");
      var $sliderItems = $sliderList.children("li");
      var $allButtons = $slider.find(".button");
      var $buttons = {
        forward: $allButtons.filter(".forward"),
        back: $allButtons.filter(".back")
      };
      var endMargin = -(($sliderItems.length - 1) * $sliderItems.first().children("img").width());

      var animateSlider = function(direction, duration, callback) {
        $sliderList.stop(true, true).animate({
          "margin-left" : direction + "=300px"
        }, duration, callback);
      };

      var animateSliderToMargin = function(margin, duration, callback) {
        $sliderList.stop(true, true).animate({
          "margin-left": margin
        }, duration, callback);
      };

      var getLeftMargin = function() {
        return parseInt($sliderList.css("margin-left"), 10);
      };

      var isAtBeginning = function() {
        return getLeftMargin() === 0;
      };

      var isAtEnd = function() {
        return getLeftMargin() === endMargin;

      };

      $allButtons.on("click", function(event) {
        var isBackButton = $(this).hasClass("back");
        if(!isBackButton && isAtEnd()) {
          animateSliderToMargin(0, 1000);
        } else if(isBackButton && isAtBeginning()) {
          animateSliderToMargin(endMargin, 1000);
        } else {
          animateSlider((isBackButton ? "+" : "-"), 1000);
        }
        event.preventDefault();
      });
    });
  };
})(jQuery);
```

## 优化选项

也看看你可以把一些东西变成用户可以传入的选项。显而易见的是每个动画的持续时间。您在多个地方将持续时间手动编码为`1000`，因此将其设置为选项将减少代码的重复性。

编辑`defaults`变量的声明，为持续时间设置默认值:

```js
var defaults = {
  duration: 1000
};
```

您需要改变两种方法。首先是`animateSlider()`法。您将持续时间和回调传递到这个方法中，但是现在您只需要传递方向和回调。将您的`animateSlider()`方法改为如下所示:

```js
var animateSlider = function(direction, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left" : direction + "=300px"
  }, settings.duration, callback);
};
```

最后，在按钮点击事件处理程序中编辑对`animateSlider()`的调用，以便只传递方向，而不传递持续时间。你可以通过一个回调，但现在，你不需要，所以不要打扰。

```js
animateSlider((isBackButton ? "+" : "-"));
```

接下来，更新`animateSliderToMargin`:

```js
var animateSliderToMargin = function(margin, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left": margin
  }, settings.duration, callback);
};
```

同样，在事件处理程序中更新对它的调用，使它们不再通过持续时间:

```js
$allButtons.on("click", function(event) {
  var isBackButton = $(this).hasClass("back");
  if(!isBackButton && isAtEnd()) {
    animateSliderToMargin(0);
  } else if(isBackButton && isAtBeginning()) {
    animateSliderToMargin(endMargin);
  } else {
    animateSlider((isBackButton ? "+" : "-"));
  }
  event.preventDefault();
});
```

在开发插件时，您还应该注意固定值。你所有的价值都需要计算；例如，滑块中每个图像的宽度应该是计算出来的，而不是硬编码的。虽然您已经用这个插件完成了，但是有一个地方我们保留了一个硬编码的值，应该在那里进行计算。你能看到哪里吗？

就在你的`animateSlider()`法里:

```js
var animateSlider = function(direction, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left" : direction + "=300px"
  }, settings.duration, callback);
};
```

# 滑块动画实现指南

每次以固定的 300 像素制作动画。你应该从一张图片的宽度来计算。您可以在`animateSlider()`方法中这样做，但是您应该在插件设置好之后，在最顶端进行计算。如果你用`animateSlider()`方法来做，它会在每次动画运行时重新计算，效率很低。在计算`endMargin`变量的代码行上方添加以下代码行:

```js
var imageWidth = $sliderItems.first().children("img").width();
```

然后，您可以整理`endMargin`变量，使用刚刚计算的`imageWidth`变量:

```js
var endMargin = -(($sliderItems.length - 1) * imageWidth);
```

现在在`animateSlider()`方法中使用这个变量:

```js
var animateSlider = function(direction, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left" : direction + "=" + imageWidth
  }, settings.duration, callback);
};
```

当您传入宽度时，也可以从动画调用中删除“px”——如果您不指定，jQuery 默认为像素。

## 保持跟踪

在添加键盘支持之前，我们需要实现一个小特性。最好在滑块下方显示一个与滑块中当前图像相关的数字，这样当您第一次加载页面时，它显示 1，当您单击前进时，它显示 2，以此类推。在阅读如何实现之前，先看看你自己能不能做到。你需要

*   有一个变量来跟踪当前图像。

*   每次用户后退或前进时更新此变量。

*   支持无限循环。例如，如果用户在第一张图片上点击后退按钮，数字不应该从 1 到 0，而应该从 1 到最后一张图片，也就是 9。

*   在 HTML 中添加一个元素来显示数字，并在每次索引改变时更新这个值。

这是我们的解决方案，但尝试自己做。首先，创建新变量:

```js
var totalImages = $sliderItems.length;
var currentIndex = 1;
```

在 HTML 中，在 Forward 链接下面，添加一个快速的`span`来显示值:

```html
<span class="index">1</span>
```

然后，在指定`currentIndex`的位置下添加另一个变量，以存储对这个新 span 元素的引用:

```js
var $index = $(".index");
```

将`index`类添加到样式化按钮的同一组 CSS 中，并将文本居中对齐。将这些样式添加到您的`style.css`文件的底部:

```css
.button, .index {
  font-family: Arial, sans-serif;
  font-size: 14px;
  display: block;
  padding: 6px;
  border: 1px solid #ccc;
  margin: 10px 0 0 0;
}
.index {
  text-align: center;
}
```

这使得滑块看起来如图 11-2 所示。

![img/A310335_2_En_11_Fig2_HTML.jpg](img/A310335_2_En_11_Fig2_HTML.jpg)

图 11-2。新样式的 span 标签显示索引

接下来，在您的`slider.jquery.js`文件中创建一个名为`updateIndex()`的方法，它接收新的索引。然后，它将这个值存储在`currentIndex`变量中，并使用您创建的`$index`变量更新 span 中显示的值。

```js
var updateIndex = function(newIndex) {
  currentIndex = newIndex;
  $index.text(currentIndex);
};
```

最后，只是在 click 事件处理程序中使用这个方法的问题。下面的代码显示了如何做到这一点。调用它并传入 0 或最后一个数字(如果滑块从末尾循环到开头)。

```js
$allButtons.on("click", function(event) {
  var isBackButton = $(this).hasClass("back");
  if(!isBackButton && isAtEnd()) {
    animateSliderToMargin(0);
    updateIndex(1);
  } else if(isBackButton && isAtBeginning()) {
    animateSliderToMargin(endMargin);
    updateIndex(totalImages);
  } else {
    animateSlider((isBackButton ? "+" : "-"));
  }
  event.preventDefault();
});
```

接下来，您有显示新的`animateSlider()`方法的代码。根据动画的前进方向，只需从索引中减去 1 或加上 1。

```js
var animateSlider = function(direction, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left" : direction + "=" + imageWidth
  }, settings.duration, callback);
  if(direction == "+") {
    // back button
    updateIndex(currentIndex - 1);
  } else {
    // forward
    updateIndex(currentIndex + 1);
  }
};
```

当然，您可以使用三元运算符对其进行重构。这个方法现在被很好地精简了:

```js
var animateSlider = function(direction, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left" : direction + "=" + imageWidth
  }, settings.duration, callback);

  var increment = (direction === "+" ? -1 : 1);
  updateIndex(currentIndex + increment);
};
```

再一次，这里是我的整个`slider.jquery.js`文件，这样您可以很容易地将您的索引实现与我们的进行比较，并确保在您开始添加键盘支持之前，您与我们在同一页上。

```markdown
## 键盘支持

添加键盘支持是我们故意在第 5 和 6 章的事件报道中省略的事情之一，所以我们可以在这里讨论。这实际上比你想象的要简单得多。

其中一个事件是`keyup`事件。当一个键被按下然后释放时，该事件被激发。你所需要做的就是捕捉那个事件，并在它发生时做些什么。记住，对于每个事件，jQuery 都要通过事件对象；该事件对象的属性之一是`keyCode`。它对应于触发事件的按键。每个密钥都有一个唯一的数字，它是一个整数。您将使用的两个键是左右箭头键。左箭头的键码是 37，右箭头的键码是 39。如果你想找到其他键的键码，Cambia Research 在 [`https://www.cambiaresearch.com/articles/15/javascript-char-codes-key-codes`](https://www.cambiaresearch.com/articles/15/javascript-char-codes-key-codes) 的博客文章提供了一个全面的列表。

您可以监听`keyup`事件，并根据键码触发后退或前进按钮上的点击事件。为此，您需要一个元素来绑定`keyup`事件。它需要是一个始终在焦点上的元素，这样当用户按下箭头时，无论鼠标位于何处，滑块都将工作。

你的第一个想法可能是使用“`body`”，这是明智的。然而，旧版本的 Internet Explorer 在这方面的支持有点粗糙。在我们对这本书的研究中，我们发现“`body`”在 IE9 及以下版本上不起作用。实际上最好使用`document.documentElement`，它是文档对象的一个属性——一个存储文档内容信息的 DOM 对象。`documentElement`包含对页面上所有内容的引用，因为它返回的元素是根元素——浏览器中的`<html>`标签。了解了这一点，您可以将一个`keyup`事件绑定到它，并根据所按下的键触发一次点击:

```js
$(document.documentElement).on("keyup", function(event) {
  if(event.keyCode === 37) {
    //left arrow
    $(".back").trigger("click");
  } else if (event.keyCode === 39) {
    //right arrow
    $(".forward").trigger("click");
  }
});
```

如果你在浏览器中打开你的滑块，你会发现你现在可以用箭头来控制你的滑块了！就这么简单。

你的下一个挑战是每 20 秒自动激活滑块。为此，您需要能够通过直接调用方法来激活滑块，而不仅仅是通过触发按钮上的 click 事件。这是因为当自动触发动画时，与用户手动点击按钮相比，你需要做不同的事情。因此，您将获取事件处理程序中包含的主要功能，并将其移动到自己的函数中。

调用这个函数`triggerSlider()`，将事件处理程序的内容移入其中:

```js
var triggerSlider = function(direction, callback) {
  var isBackButton = (direction === "+");
  if(!isBackButton && isAtEnd()) {
    animateSliderToMargin(0, callback);
    updateIndex(1);
  } else if(isBackButton && isAtBeginning()) {
    animateSliderToMargin(endMargin, callback);
    updateIndex(totalImages);
  } else {
    animateSlider(direction, callback);
  }
};
```
```

这个函数将接受一个参数，方向，它可以是`"+"`或`"-"`。然后在此基础上设置`isBackButton`的值。JavaScript 将评估`(direction === "+")`为`true`或`false`，并相应地设置`isBackButton`的结果。这意味着按钮的 click 事件处理程序要小得多:

```js
$allButtons.on("click", function(event) {
  var isBackButton = $(this).hasClass("back");
  triggerSlider((isBackButton? "+" : "-"));
  event.preventDefault();
});
```

您需要修改`keyup`事件处理程序来调用`triggerSlider()`:

```js
$(document.documentElement).on("keyup", function(event) {
  if(event.keyCode === 37) {
    triggerSlider("+");
  } else if (event.keyCode === 39) {
    triggerSlider("-");
  }
});
```

这给你留下了更好的代码和一种触发动画而不触发点击事件的方法。这是很重要的，因为你会看到下一步，当你研究自动动画你的滑块。

## 自动动画

为了实现滑块的自动动画，您将使用一个名为`setTimeout()`的 JavaScript 方法。它有两个参数:一个函数和一个以毫秒为单位的时间。您传入的函数在特定时间后执行；例如:

```js
setTimeout(function() { alert("hey"); }, 1000);
```

如果你运行这个，你会看到警告弹出，但只是在 1 秒钟后。你可以用它来制作滑块的动画。

为了让你的滑块无限运行，你可以创建一个执行然后调用`setTimeout()`的函数，把它自己作为第一个参数传递。下面的代码演示了这一点，但是您不应该在浏览器中执行它！你会收到无数的警告。

```js
var alertHey = function() {
  alert("Hey");
  setTimeout(alertHey, 1000);
}
setTimeout(alertHey, 1000);
```

`alertHey`函数提醒“嘿”,然后运行`setTimeout()`, 1 秒钟后调用。一旦你调用了这个函数，它将继续每秒运行一次。

知道了这一点，你就可以很容易地实现你的自动滑动:

```js
var automaticSlide = function() {
  setTimeout(function() {
    triggerSlider("-", function() {
      automaticSlide();
    });
  }, 1000);
};
setTimeout(automaticSlide, 1000);
```

如果你在浏览器中刷新，你应该看到你的滑块每秒钟都在动。但是有个问题！你可以点击，但这不会停止动画。向后导航特别困难，因为滑块每秒向前移动一次。

在解决这个问题之前，您将添加一个新选项`animationDelay`，它是自动动画之间的间隔。这里，默认值设置为 5000，比之前的值稍高。如果你想多一点或少一点，请随意调整。

```js
var defaults = {
  duration: 1000,
  animationDelay: 5000
};
```

然后更新动画代码:

```js
var automaticSlide = function() {
  setTimeout(function() {
    triggerSlider("-", function() {
      automaticSlide();
    });
  }, settings.animationDelay);
};
setTimeout(automaticSlide, settings.animationDelay);
```

有可能清除正在等待的超时。`setTimeout()`返回一个 ID，即挂起超时的 ID。然后您可以将它传递给`clearTimeout()`来取消超时。因此，您需要执行以下操作:

*   当用户单击按钮时，取消超时。
*   设置另一个超时时间，但要长得多(可能 30 秒)，在这个时间重新启动自动动画。
*   如果用户同时点击按钮，也取消超时。

首先，插入新的一行，设置初始超时，将其结果存储在变量`timer`中:

```js
var timer = setTimeout(automaticSlide, settings.animationDelay);
```

然后，编辑`automaticSlide()`方法以使用相同的变量:

```js
var automaticSlide = function() {
  timer = setTimeout(function() {
    triggerSlider("-", function() {
      automaticSlide();
    });
  }, settings.animationDelay);
};
```

现在您在`timer`变量中有了一个对当前设置的定时器的引用，您可以通过将它传递给`clearTimeout()`来取消它。为此，创建另一个名为`resetTimer()`的实用方法。这应该会取消挂起的超时，然后设置一个新的超时，但时间周期要长得多:

```js
var resetTimer = function() {
  if(timer) {
    clearTimeout(timer);
  }
  timer = setTimeout(automaticSlide, 30000);
}
```

该方法首先检查`timer`变量是否计算为`true`，这意味着它包含一个值。如果是这样，就清除超时。然后设置一个新的超时，将结果存储回`timer`变量。然后，您需要调用此方法两次:第一次，当用户单击按钮时:

```js
$allButtons.on("click", function(event) {
  resetTimer();
  var isBackButton = $(this).hasClass("back");
  triggerSlider((isBackButton? "+" : "-"));
  event.preventDefault();
});
```

当用户使用箭头键导航时:

```js
$(document.documentElement).on("keyup", function(event) {
  if(event.keyCode === 37) {
    resetTimer();
    triggerSlider("+");
  } else if (event.keyCode === 39) {
    resetTimer();
    triggerSlider("-");
  }
});
```

有了这些改变，你应该能够使用箭头键或按钮来导航，而不会有自动滑动的阻碍。如果你等 30 秒，自动滑行应该会恢复。

## 错误修复

对于任何像这样的大型插件，总是会有 bug 出现。我们特意留了一个来演示一个实际的 bug，并告诉你如何解决它。尝试在浏览器中打开滑块，然后快速按下键盘上的左箭头按钮。如果你这样做的次数足够多，你应该会得到如图 11-3 所示的结果。您已经设法跳过了无限循环检测代码，并在 Image–9 上结束。

img/A310335_2_En_11_Fig3_HTML.jpg)

图 11-3。

Definitely a bug that needs fixing!

花点时间想想可能会发生什么。其实一点都不太明显。作为线索，这个 bug 存在于以下两种方法中:

```js
var isAtBeginning = function() {
  return getLeftMargin() === 0;
};

var isAtEnd = function() {
  return getLeftMargin() === endMargin;
};
```

当你连续点击左箭头时，它会在很短的时间内发出大量的动画。虽然您使用 jQuery 的`stop()`方法来消除这个问题，但是您可能会在滑块的开始处结束，但是边距不完全是 0。当许多动画快速启动，然后突然停止时，你可能会在两个图像之间的空白处结束。然后，边距可能不是您期望的整数(0、300、600 等)。)，反而是略偏。所以你需要不那么具体。如果滑块在开头，左边距将等于或大于 0。同样，如果滑块在末尾，左边距将小于或等于`endMargin`(小于是因为值是负数，记住)。继续前进，做出改变:

```js
var isAtBeginning = function() {
  return getLeftMargin() >= 0;
};

var isAtEnd = function() {
  return getLeftMargin() <= endMargin;
};
```

当您现在运行滑块并快速按下箭头键时，您会发现无法跳过开头或结尾。不过，还有一个问题：显示的指数可能会短暂地过高或过低。你有图像 1-9，但是当你太快地点击左箭头时，索引将短暂地到达 0 或 10。你能找出这个错误的来源吗？它在`animateSlider()`方法中：

```js
var animateSlider = function(direction, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left" : direction + "=" + imageWidth
  }, settings.duration, callback);
  var increment = (direction === "+" ? -1 : 1);
  updateIndex(currentIndex + increment);
};
```

在这里，您在动画开始后立即更新当前索引。相反，你应该在动画结束后更新当前的索引，所以你应该在回调中完成。通过这样做，您可以确保动画完成后，索引会按照您的预期进行更新。这也意味着只有当动画运行到结束时，索引才会更新。您需要重构您的`animateSlider()`方法，因此在回调中更新索引。一旦这样做了，就可以调用传入到`animateSlider()`方法中的回调。这显示了您重构的`animateSlider()`方法：

```js
var animateSlider = function(direction, callback) {
  $sliderList.stop(true, true).animate({
    "margin-left" : direction + "=" + imageWidth
  }, settings.duration, function() {
    var increment = (direction === "+" ? -1 : 1);
    updateIndex(currentIndex + increment);
    if(callback && typeof callback == "function") {
      callback();
    }
  });
};
```

在回调中，您可以更新索引，然后调用传入的回调。这里要小心，因为你首先需要检查回调是否被设置为某个值，并且它是一个函数。快速条件句会帮你做到这一点。有了这个，你的滑球有了很大的改进，错误也被粉碎了。干得好！

## 摘要

多么精彩的一章！您从头开始创建了自己的图像滑块，包括自动动画和键盘快捷键。通过适当地清除动画并以数学方式计算所有值，而不是硬编码它们中的任何一个，您已经使它变得健壮和通用。

为了让你欣赏自己的作品，下面是完整的滑块插件：

```js
(function($) {

  $.fn.slider = function(options) {
    var defaults = {
      duration: 1000,
      animationDelay: 5000
    };
    var settings = $.extend({}, defaults, options);

    return this.each(function() {
      // store some initial variables
      var $slider = $(this);
      var $sliderList = $slider.children("ul");
      var $sliderItems = $sliderList.children("li");
      var $allButtons = $slider.find(".button");
      var $buttons = {
        forward: $allButtons.filter(".forward"),
        back: $allButtons.filter(".back")
      };
      var $index = $(".index");
      var imageWidth = $sliderItems.first().children("img").width();
      var endMargin = -(($sliderItems.length - 1) * imageWidth);

      var totalImages = $sliderItems.length;
      var currentIndex = 1;
      var isPaused = false;

      var animateSlider = function(direction, callback) {
        $sliderList.stop(true, true).animate({
          "margin-left" : direction + "=" + imageWidth
        }, settings.duration, function() {
          var increment = (direction === "+" ? -1 : 1);
          updateIndex(currentIndex + increment);
          if(callback && typeof callback == "function") {
            callback();
          }
        });
      };

      var animateSliderToMargin = function(margin, callback) {
        $sliderList.stop(true, true).animate({
          "margin-left": margin
        }, settings.duration, callback);
      };

      var getLeftMargin = function() {
        return parseInt($sliderList.css("margin-left"), 10);
      };

      var isAtBeginning = function() {
        return getLeftMargin() >= 0;
      };

      var isAtEnd = function() {
        return getLeftMargin() <= endMargin;
      };

      var updateIndex = function(newIndex) {
        currentIndex = newIndex;
        $index.text(currentIndex);
      };

      var triggerSlider = function(direction, callback) {
        var isBackButton = (direction === "+");
        if(!isBackButton && isAtEnd()) {
          animateSliderToMargin(0, callback);
          updateIndex(1);
        } else if(isBackButton && isAtBeginning()) {
          animateSliderToMargin(endMargin, callback);
          updateIndex(totalImages);
        } else {
          animateSlider(direction, callback);
        }
      };

      var automaticSlide = function() {
        timer = setTimeout(function() {
          triggerSlider("-", function() {
            automaticSlide();
          });
        }, settings.animationDelay);
      };
      var timer = setTimeout(automaticSlide, settings.animationDelay);
      var resetTimer = function() {
        if(timer) {
          clearTimeout(timer);
        }
        timer = setTimeout(automaticSlide, 30000);
      }

      $allButtons.on("click", function(event) {
        resetTimer();
        var isBackButton = $(this).hasClass("back");
        triggerSlider((isBackButton? "+" : "-"));
        event.preventDefault();
      });

      $(document.documentElement).on("keyup", function(event) {
        if(event.keyCode === 37) {
          resetTimer();
          triggerSlider("+");
        } else if (event.keyCode === 39) {
          resetTimer();
          triggerSlider("-");
        }
      });
    });
  }
})(jQuery);

```

本章和其他章节的所有代码都可以从 Apress 网站下载。

## 结论

这就把我们带到了这本书的结尾。我们希望您读完它后，能够自信地利用 JavaScript 和 jQuery 来解决您面临的任何相关问题。除了展示实际用途之外，我们还试图展示重要的概念和方法，希望这些概念和方法能够帮助您解决问题并产生一个健壮的解决方案。如果您想知道接下来该怎么做，我们建议您坚持使用从本书中学到的 jQuery 技能，如果您想更深入地研究 JavaScript，我们建议您阅读一本关于纯 JavaScript 的书。jQuery 只是 JavaScript，JavaScript 越好，jQuery 越好。