# jQuery 中的 `Event()` 方法

在具体讨论 `Event()` 方法之前，我们想提供一些背景知识，帮助您更好地理解框架。我们的论点如下：

-   框架是用其服务语言编写的程序。例如，您可以看到用 PHP 编写的 Zend 框架服务于 PHP，用 Java 编写的 Spring 框架服务于 Java，用 JavaScript 编写的 jQuery 框架服务于 JavaScript，等等。

-   框架通过提供易于调用的方法来封装通用功能，从而为开发者带来便利。如果没有框架，开发者将不得不反复编写解决常见问题的方案，导致网络带宽的低效使用。

-   框架为其编写语言中原生的对象和方法添加了包装器。

在前面的章节中，我们已经探讨了前两个论点。第三个论点与我们当前讨论的上下文相关。框架为原生对象和方法添加包装器，以增加更多功能。jQuery 框架在事件处理（以及其他场景，我们将在后面讨论）中也做了同样的事情。在当前上下文中，JavaScript 提供的事件对象被 jQuery 包装，以便添加一些额外的功能并实现跨浏览器兼容性。现在，您可能会问事件如何会不兼容跨浏览器。我们建议您回忆一下本章前面讨论的内容：所有浏览器都是独特的。因此，jQuery 框架通过采用 W3C 标准的事件模型，并将其应用于任何允许执行 jQuery 的浏览器，从而实现跨浏览器功能。

## 事件模型

实际上，主要有三种类型的事件模型：

-   DOM 0 级模型

-   DOM 2 级模型，或 W3C 模型

-   Microsoft 特定模型，或 MS Internet Explorer 模型

我们将在本章后续部分讨论这些事件模型，但目前，请先记住这些名称即可。

## 使用 `Event()` 包装事件

回到我们的讨论，jQuery 框架为原生事件对象添加了一些功能，同时仍然保持对其未包装的对象的访问。稍后，我们将为您提供一个与事件对象一起包装的属性和方法列表。但首先，事件的包装始于 `Event()` 方法。您可以使用此方法将任何原生 JavaScript 事件包装成 jQuery 事件。`Event()` 可以这样调用：

```javascript
$.Event('some-javascript-event')
```

或者：

```javascript
jQuery.Event('some-javascript-event')
```

因此，举例来说，您可以使用此 `Event()` 方法包装任何事件，例如 `keypress`、`keyup`、`mousemove`、`mouseover` 等。创建了 jQuery 事件后，您显然会想要使用它。您可以通过使用 jQuery 中的 `trigger()` 方法来使用它。总而言之，您可以合成地创建一个 jQuery 事件，并使它在某个 DOM 元素上合成地发生。是的，我们说的是真的。事件是可以被触发的。演示胜于陈述，那么让我们考虑与之前事件示例相同的 HTML 代码，并在第四个列表项的 `click` 事件上为网页添加功能。实现此功能的代码如下：

```javascript
var list = $('ul > li:nth-child(4)');

list.on('click', function(){
  var span = document.createElement('span');
  span.innerHTML = 'The events are: document ready, window load and so on.';
  list.append(span);
})

var jQueryEvent = $.Event('click');

list.trigger(jQueryEvent);
```

将这段代码与我们之前的演示进行比较，您会注意到我们只添加了两行代码，即现有示例中的最后两行。在当前使用场景下产生的区别在于，您的代码现在不再依赖于用户交互。在任何时候，您（开发者）都可以触发/发起/使发生一个点击事件，作用于绑定了相同事件的同一个元素。因此，这段代码的输出将与我们之前在*图 5-5* 中看到的一致。

## jQuery 简写方法

另一个有趣的事实是，您可以通过另一种方法达到相同的效果——jQuery 简写方法。简要解释这个新术语，jQuery 中有预定义的事件处理程序，它们执行与 `on()` 方法类似的操作。这里用“类似”一词是故意的，稍后会解释。所以，对于 `click` 事件，有一个 `click()` 方法；对于 `mouseover` 事件，有一个 `mouseover()` 方法；对于 `keypress`，有一个 `keypress()` 方法；等等。了解了这些信息后，让我们重新审视 `click` 事件的例子。在前面的例子中，`trigger()` 方法可以用 `click()` 方法替代，如下所示：

```javascript
var list = $('ul > li:nth-child(4)');

list.on('click', function(){
  var span = document.createElement('span');
  span.innerHTML = 'The events are: document ready, window load and so on.';
  list.append(span);
})

list.click();
```

## `Event()` 封装的属性和方法

接下来让我们看看 `Event()` 方法封装的属性和方法。由于列表很长，为了简洁起见，我们只介绍最常用的方法和属性。

-   `event.which`

-   `event.target`

-   `event.relatedTarget`

-   `event.currentTarget`

-   `event.stopPropagation`

-   `event.stopImmediatePropagation`

-   `event.pageX`

-   `event.pageY`

`event.which` 属性指示是哪个元素调用了事件。对于用户交互产生的事件，此属性提供一个数值（对应的 ASCII 码）。如果您按下键盘上的 A 键，该属性将返回 `97`；如果是 Shift+A，则返回值是 `65`。如果您点击了鼠标左键，该属性将返回 `1`，这是鼠标左键的按钮代码。现在来演示一下。

我们将像之前一样，使用相同的鼠标 `click` 事件和 `keypress` 事件示例（稍作修改）。首先是 `keypress` 事件。在下面的代码中，会显示您按下的键盘按钮的键码。此场景的代码如下：

```javascript
var ol = $('ol');

$('body').on('keypress',function (event) {
  var span = document.createElement('span');
  span.innerHTML = "The keycode for the key you pressed is: "+event.which;
  ol.find('span').remove();
  ol.append(span);
});
```

我们在此所做的工作通过以下要点进行解释：

-   我们从 DOM 中选取了 `ol` 元素，因为我们想操作有序列表。（我们同时做了这一步。）

-   我们让 `body` 元素响应 `keypress` 事件。（我们也同时做了这一步。）

-   我们创建了一个 `span` 元素并向其中添加了一些文本。（我们添加了一些计数器；这里我们添加了一些文本。）

-   文本包含了 `event.which` 属性。（这包含了您输入按钮的键码或 ASCII 值。）

-   我们首先查找并移除了 `ol` 可能已经拥有的所有 `span` 元素。（我们总是这样做，以避免 DOM 中出现重复。）

-   然后我们将新创建的 `span` 追加到有序列表中，我们的示例就完成了。（我们这样做是为了让示例更值得一看！）

> **注意：** 您可以通过链接 `http://jsfiddle.net/ankur6971/gaL78k7z/` 查看 fiddle 上的输出，或亲自尝试。

当一个事件有源（source）时，也必然有目标（target）。遵循此原则，jQuery 框架通过事件对象提供了一个 `target` 属性，用于指示事件被捕获的位置。由于 jQuery 框架遵循 W3C 模型（别担心，我们将在后续章节中详细解释这一特性），事件会沿着 DOM 树层级向上冒泡（这一点我们也会解释）。

简单来说，事件冒泡是一种现象：如果一个事件在其发生层级未被捕获，那么它会沿着 DOM 树向上冒泡或传播到父级元素。我们将通过一个示例来说明这一点。沿用相同的 HTML 示例，对应的 jQuery 代码如下所示：

# 绑定与解绑 DOM 元素的事件

```javascript
var ol = $('ol');

ol.on('click',function (event) {

var span = document.createElement('span');

span.innerHTML = "You just clicked a <strong>" + event.target.nodeName + "</strong>";

ol.find('span').remove();

ol.append(span);

});
```

这段代码的作用是显示事件发生节点的名称。这一信息由`event.target`所代表对象的`nodeName`属性提供。这段代码的输出值得仔细考量。如果你点击列表元素，`nodeName`将显示为`LI`；但如果你点击列表数字旁边的空白区域，点击操作将被视为在有序列表元素`OL`上执行。发生这种情况的原因将在后面解释。现在，你只需知道事件已经沿着 DOM 树层级冒泡，这种现象被称为事件冒泡。

因此，有两位直接的家族成员：`event.relatedTarget`和`event.currentTarget`。我们特意使用了“直接的家族成员”这个术语，因为这两个属性的行为紧密相连，但又存在细微差别。`currentTarget`表示直接与事件绑定的 DOM 元素，而`relatedTarget`表示促成该事件的 DOM 元素。这个区别在这里相当令人困惑，因此我们将通过一个小例子来澄清。按照我们修改先前示例的习惯，我们将采用相同的`mouseover`和`mouseout`示例，并根据我们的需求进行调整。代码如下：

```javascript
var list = $('ul > li:nth-child(2)');

list.on('mouseover',function (event) {

var span = document.createElement('span');

span.innerHTML = event.type+" | "+event.relatedTarget.nodeName+" | "+event.currentTarget.nodeName;

list.find('span').remove();

list.append(span);

}).on('mouseout', function (event) {

var span = document.createElement('span');

span.innerHTML = event.type+" | "+event.relatedTarget.nodeName+" | "+event.currentTarget.nodeName;

list.find('span').remove();

list.append(span);

});
```

以下是对示例中发生情况的正式解释。此处处理的事件是简单的`mouseover`和`mouseout`。之所以选择它们是有原因的。`relatedTarget`在事件冒泡阶段起作用（请耐心等待，我们很快会解释这一点）。因此，在我们采用的示例代码中，三个属性都得到了说明。如果你执行这段代码，你会观察到`event.type`要么是`mouseover`，要么是`mouseout`。`relatedTarget.nodeName`显示你的鼠标指针先前所在的 DOM 节点的名称。因此，当你在`li`元素上执行`mouseover`操作时，你一定刚从其他某个元素上执行了`mouseout`操作。`event.relatedTarget`就指向这个先前的元素。请注意，当你在`li`元素（即你绑定事件处理功能的元素）上执行`mouseout`操作时，`relatedTarget`的值不会改变，因为此时没有其他 DOM 元素参与。该场景中涉及的另一个属性`event.currentTarget`，将持续显示事件所绑定元素的值。因此，在我们的演示中，当事件触发时，`event.currentTarget`将显示为`LI`。

**注意**

你可以在 fiddle 上查看正在执行的代码：[`http://jsfiddle.net/6rckdyfh/2/`](http://jsfiddle.net/6rckdyfh/2/)。

接下来，jQuery 事件对象中还有一些属性，用于在`mousemove`事件持续触发时，随时指示鼠标指针的位置。我们提到这一点，是因为之前曾说过，只要你在网页上持续移动鼠标指针，`mousemove`事件就会持续触发。要获取这个值，你只需要调用`event.pageX`或`event.pageY`属性，就能得到鼠标指针相对于文档左边缘和上边缘的 x 或 y 坐标。以下代码快速演示了这一属性：

```javascript
var list = $('ol > li:nth-child(5)');

$(document).on('mousemove', function(event){

var span = document.createElement('span');

var x = event.pageX;

var y = event.pageY;

span.innerHTML = x+" , "+y;

list.find('span').remove();

list.append(span);

})
```

如果你注意到了，这实际上就是本章前面提供的`mousemove`演示中复制粘贴的同一个示例。唯一的区别在于，这里我们使用了`pageX`和`pageY`属性，而不是之前的`clientX`和`clientY`属性。我们鼓励你执行这段代码并检查其输出结果。

还有两个额外的属性，`event.stopPropagation`和`event.stopImmediatePropagation`，我们将在讨论事件的绑定与解绑以及事件冒泡现象之后再来介绍。

## 绑定事件

当我们谈到将事件绑定到 DOM 元素时，指的是让一个 HTML 元素监听事件，并通过执行某些操作来响应这些事件。这些操作可以很简单，比如调用方法，也可以很复杂，比如进行 DOM 操作，甚至发起异步 HTTP 请求。任何你能想到的 JavaScript 能做到的事情，都可以作为响应事件时要执行的操作。

考虑到我们在本章开头进行的讨论，让我们重新审视这些事件，并尝试绑定它们。同时，我们也会尝试解绑它们，稍后我们会解释解绑这一概念。我们之前用来解释的事件有：

- 鼠标悬停
- 鼠标移出
- 鼠标点击
- 鼠标移动
- 按键按下
- 按键释放
- 输入元素变化
- 窗口大小调整
- 窗口加载
- 文档就绪状态变化

jQuery 框架提供了将单个或多个事件绑定到同一个 DOM 元素的功能。在 HTML 中，只能将单个事件绑定到单个 DOM 元素。如果你记得 HTML，有一些关键字，比如 `onchange`、`onmouseover`、`onmouseout`、`onkeypress` 等，是直接写在 HTML 代码中的。这有一个缺点：JavaScript 代码与 HTML 代码混杂在一起，因此维护这样的代码非常困难。接手这类代码的开发者，在阅读并尝试理解它时，会感到如同噩梦一般。因此，jQuery 在这种情况下也为开发者提供了帮助。让我们快速看看其中的区别。假设我们有一个 `div` 元素，希望将其绑定到某个事件，在 HTML 代码本身中，你可以像下面这样做：

`<div class='alert-box alert' onclick='sendMail()'>某人需要在点击时发送电子邮件</div>`

这种情况下的 JavaScript 代码可能是向某个服务端脚本发送异步请求以启动发送电子邮件。但这超出了我们讨论的范围。让我们尝试用 jQuery 来看同样的场景。HTML 代码将是：

`<div class='alert-box alert' id='mail-send'>某人需要在点击时发送电子邮件</div>`

所以，HTML 代码的不同之处在于移除了事件处理部分。让我们转向 jQuery，将事件绑定逻辑放在合适的位置。

```javascript
$('#mail-send').on('click', function(){
    //一些有意义的操作
});
```

这是你熟悉的 jQuery 部分。你可以清楚地看到，jQuery 代码与 HTML 代码没有任何干扰。让我们尝试一些快捷方式。jQuery 提供了一些既快速又方便的方法，而且还提供了额外的功能。我们从 `mouseover` 事件及其对应事件 `mouseout` 开始。让我们重新使用之前用来解释事件的同一个 HTML 代码。`mouseover` 方法可以像下面这样使用：

```
var list = $('ul > li:nth-child(2)');

list.mouseover(function () {
    var span = document.createElement('span');
    span.innerHTML = '这些事件包括：mouseover、mouseout、keypress、keyup 等。';
    list.append(span);
}).mouseout(function () {
    list.find('span').remove();
});
```

快速浏览代码，我们发现一旦 `mouseover` 事件发生，它会找到无序列表 `ul` 中的第二个 `li` 元素，并在其末尾添加一个包含一些文本的 `span` 元素。一旦 `mouseout` 事件发生，就会搜索同一个元素中是否存在 `span`，并将其从列表元素 `li` 中移除。除了作为常规事件绑定方法使用外，`mouseover` 和 `mouseout` 事件还可用于触发 `mouseover` 和 `mouseout` 事件。作为另一种用法，你可以通过调用不带任何参数的 `mouseover()` 方法来触发相同的事件，例如 `list.mouseover()`。类似地，可以通过调用 `mouseout()` 方法来触发 `mouseout` 事件。

`click` 快捷方式方法在常见场景中特别有用。重新审视 `click` 事件示例，你可以采用另一种绑定 `click()` 方法的方式，如下所示：

```
var list = $('ul > li:nth-child(4)');

list.click(function(){
    var span = document.createElement('span');
    span.innerHTML = '这些事件包括：document ready、window load 等。';
    list.append(span);
})
```

输出结果将与使用 `.on` 时完全相同。此方法执行的操作也与 `.on` 相同。你可以通过在不使用任何参数的情况下调用 `click()` 方法（例如 `list.click()`），来人为地触发 `click` 事件。

接下来是 `mousemove` 事件，它可以绑定到 DOM 元素以监听某些事件。让我们以之前的例子为例。通过这个例子，你将了解一个关于合成触发事件的重要属性。当前情况下的 jQuery 代码将是：

```
var list = $('ol > li:nth-child(5)');

$(document).mousemove(function(event){
    var span = document.createElement('span');
    span.innerHTML = '事件已触发';
    if(event.pageX && event.pageY){
        var x = event.pageX;
        var y = event.pageY;
        span.innerHTML = x+" , "+y;
    }
    list.find('span').remove();
    list.append(span);
});

list.mousemove();
```

如果你将此代码与使用 `.on` 版本的 `mousemove` 事件进行比较，你会注意到代码中的一些变化。这些变化是有意为之，并且是针对此场景的。在解释这些变化之前，让我们先快速浏览一下代码。`mousemove` 已绑定到文档。代码创建了一个 `span`，并用一些不言自明的文本对其进行了初始化。该文本会根据条件追加鼠标指针当前位置的坐标。代码会移除 `list` 元素中任何先前出现的 `span`，然后追加这个新创建的 `span` 元素。

现在，让我们尝试理解这些差异。如前所述，简写的事件绑定方法可以触发事件。在当前场景中，`mousemove()` 方法将会起作用（不提供任何参数）。因此，事件会以这种方式触发；但是，会有一个区别，即在调用 `list.mousemove()` 之后，坐标将不会立即显示。因此，我们添加了一条信息来表明行为上的差异。默认情况下，输出将显示一条消息，表明事件已被触发，而鼠标坐标只有在你在网页上开始移动鼠标指针时才会显示。这就是为什么老一辈的人说“自然的才是酷的”！`keypress` 和 `keyup` 是另一对事件。`keyup` 在 `keypress` 发生后是必须发生的。我们已经陈述了原因：一个人不可能一直按着一个键不放，除非他不用键盘进行正常活动。以同样的例子为例，jQuery 代码将是：

```
var list2 = $('ol > li:nth-child(2)');
var list3 = $('ol > li:nth-child(3)');
var countKeyPress = 0;
var countKeyUp = 0;

$('body').keypress(function () {
    var span = document.createElement('span');
    countKeyPress++;
    span.innerHTML = countKeyPress;
    list2.find('span').remove();
    list2.append(span);
}).keyup(function () {
    var span = document.createElement('span');
    countKeyUp++;
    span.innerHTML = countKeyUp;
    list3.find('span').remove();
    list3.append(span);
})

$('body').keypress();
$('body').keyup();
```

我们在这里所做的改动并不多。我们只是改变了方法的调用方式。`.on`已被相应的简写方法所取代：`keypress`和`keyup`。因此，与之前的情况相比，输出不会改变太多。但是，是的，现在的默认输出会有所不同，因为我们使用了相同的简写方法来触发这两个事件。由于我们为这两个事件都绑定了处理程序，因此两个事件的发生次数都会增加一次。图 5-7 展示了当前情况下的输出结果。

![A978-1-4842-0787-1_5_Fig7_HTML.jpg](img/A978-1-4842-0787-1_5_Fig7_HTML.jpg)

图 5-7.

单个`keypress`和`keyup`事件的计数

现在我们将考虑输入元素 change 事件的情况。准确地说，我们将采用本章前面讨论 change 事件时使用的同一个示例。这种情况下的代码是：

```
$('input, select').change(function(){
    alert('Some change has occurred');
});
```

在这里，你也可以通过调用`change()`方法来触发 change 事件，如下代码行所示：

```
$('input, select').change();
```

这将触发警报消息`Some change has occurred`。

总而言之，在使用简写方法时，值得注意的是，一旦你使用了这些简写方法，自然行为并不会发生；只有相应的事件被触发。事件的触发方式与 trigger 方法完全相同。在底层，简写事件绑定方法在无参数调用时会依次使用`.on`和`.trigger`方法。一个显著的区别是，简写方法只能用于触发由用户交互触发的事件。这项功能不适用于 window load、document ready 等事件。简写方法与常规`.on`方法的另一个行为区别在于，通过`.on`的单个函数调用，你可以将多个事件绑定到单个 DOM 元素，而简写方法通过单个函数调用一次只能绑定一个事件。并且通过方法调用触发事件遵循 jQuery 的规则，例如链式调用。因此，以 change 事件的最后一个示例为例，你可以将事件的触发与所选元素进行链式调用，如下代码片段所示。代码执行后会立即弹出一条消息。

```
$('input, select').change(function(){
    alert('Some change has occurred');
}).change();
```

显然，你可以执行其他任务，而不仅仅是简单的警报！

### 解绑事件
```

成为一名 Web 开发者绝非易事。你需要同时考虑多个方面。尽管客户端机器变得更强大，但你不能假设编写的代码拥有无限的内存资源来执行。考虑这种可能性尤为重要，因为每次将事件绑定到某个 DOM 元素时，都会消耗一些内存。因此，你不能无休止地向 DOM 添加事件，然后达到目标就撒手不管。DOM 会变得越来越臃肿。不过，有一种解决方案可用，即解绑。解绑是绑定的逆向过程，也是你在编程事件时必须始终牢记的过程。因此，如果你使用`.on()`方法绑定事件，就可以使用`.off()`方法解绑同一事件。`off()`方法接受事件名称（字符串形式）、目标 DOM 元素选择器以及绑定到该事件的方法名称。为了完整展示解绑事件的场景，我们将使用一个 jQuery 代码片段，如下所示：

```javascript
var clickDemo = function (listElement){
    var span = document.createElement('span');
    span.innerHTML = 'The events are: document ready, window load and so on.';
    listElement.append(span);
}

var list = $('ul > li:nth-child(4)');
list.on('click mouseover', function(){
    new clickDemo(list);
})
```

这段代码将一个`click`事件和一个`mouseover`事件绑定到名为`clickDemo`的函数中指定的操作上。至此，我们有足够的素材来演示事件解绑了。要解绑`click`事件，你可以使用以下代码：

`list.off('click');` 如果你尝试点击该列表元素，什么也不会发生，因为现在没有人监听`click`事件了。以下简写方法也同样失效：

`list.click();`

然而，`mouseover`事件仍会被你的代码监听并响应。进一步拆解，你可以使用以下代码解绑`mouseover`事件：

`list.off('mouseover');` 现在`mouseover`事件将不再被监听，并且使用以下简写方法时也不会触发任何操作：

`list.mouseover();`

作为对事件解绑的精细控制，你可以通过不带任何参数调用`off()`方法来解绑绑定到`list`元素上的所有事件，如下所示：

`list.off();`

这种“破坏”将深入骨髓！

## 事件传播与事件冒泡

承诺必须兑现。我们在之前的讨论中简要提到了事件模型，并承诺会详细讲解这些模型及其特性。现在正是解释事件传播和事件冒泡现象的时候。如果你想获得关于事件的实操知识，理解这些概念至关重要。

“传播”一词的定义之一是“某物扩散到其他区域”。还有其他含义，但我们将专注于这个用法，因为它符合上下文。就像一种信念在区域间传播并为人们所知一样，浏览器中的事件一旦生成，也会传播到其他区域。遵循老习惯，让我们看一个示例。假设有以下 HTML：

```html
<div class="apress">
    <p>
        <span>Events are something which happen at all times:</span>
    <ul>
        <li>You bring about some events.</li>
        <li>Click here to know which are those events.</li>
    </ul>
    </p>
</div>
```

接着我们之前的话题，如果你点击第二个列表元素，`click`事件会发生。但还会有事件传播。该事件会传播到其他区域：`ul`、`p`、`div`以及`body`元素。这个事实可能令你惊讶，但这是真的：事件会沿着 DOM 层次结构向上冒泡。你可能会质疑我们一开始在解释冒泡现象时却谈论事件传播。对此，我们会说事件传播是事件冒泡的统称：冒泡描述了事件如何传播到 DOM 树中其他区域的一种方式。所以，如果有人提出事件传播和事件冒泡是相同的，你可以点头表示同意！

在这个广阔而不友好的世界里，浏览器有很多种，而且浏览器本身也并不友好。浏览器遵循不同的事件标准，这让 Web 开发者的生活苦不堪言。他们不得不编写大量额外的代码，才能使同一功能在所有用户可能使用的浏览器上正常工作。但是，对于你来说，黑暗中的一线希望是，这些行为背后存在一套特定的规则。从数学角度讲，浏览器所遵循的行为集是一个有限集。该集合中包含的值是事件冒泡和事件捕获模型。但由于我们是 Web 开发者而非数学家，让我们还是用通俗的 Web 开发术语来继续讨论吧。

## 事件捕获与事件冒泡模型

事件捕获模型指出事件沿 DOM 树向下传播。我们特意使用了`向下`这个术语，因为如果元素`B`内部存在元素`A`，并且元素`A`和`B`都绑定了同一事件所需的功能，那么发生在元素`A`上的事件会继续传递到元素`B`。为避免混淆，我们先看一段代码片段，然后再尝试解释我们刚才所述内容。让我们复用同一段（简单的）代码，并稍微做进一步简化。`click`事件被绑定到`div`元素以及无序列表的第二个子元素`li`上。

```html
<div class="apress">
    <p>
        <ul>
        <li>你引发了一些事件。</li>
        <li>点击此处了解是哪些事件。</li>
        </ul>
    </p>
</div>
```

继续我们的解释，如果要遵循事件捕获模型的思想，`click`事件将从带有`apress`类属性的`div`元素开始，然后向下传播。它会沿着路径依次经过段落元素`p`、无序列表元素`ul`，最终到达`li`元素。因此，重申一下我们所说的话：事件捕获模型指出，如果同一事件有多个处理程序（就像雨滴顺着树叶滴落，所有叶子都同样需要水分），事件将从 DOM 树的最顶层元素开始向下传播。旧版 Internet Explorer 曾遵循这一特定模型。

另一种模型被称为事件冒泡模型。这恰好与事件捕获模型相反，也就是说，如果为层级结构中的 DOM 元素定义了同一事件的事件处理程序，事件会在 DOM 层级中向上冒泡。因此，在我们使用的同一个示例中，事件将从`li`元素开始，然后通过`ul`元素向上传递到`p`元素，并最终到达`div`元素（事件处理程序绑定处）。较新的浏览器遵循此模型，但会与事件捕获模型结合使用。Mozilla 和 Opera 除了遵循事件捕获模型外，也遵循此模型。因此，在这些浏览器中，事件既会冒泡也会捕获（不一定是同时发生）。

## W3C 事件模型

W3C 标准试图通过采取折中方案来解决这两种模型之间的差异。因此，如果事件发生，它将首先向下移动，直到目标元素，然后从那里开始向上移动。因此，W3C 模型是一个很好的混合标准示例，兼具两者的优点。这是一个更加独立于浏览器的模型，因此 jQuery 框架使用了它。

这种行为差异只是其中一个方面。还有许多其他方面，我们在前几章中已经讨论过，并将在后续章节中继续探讨。如果你还记得本书的第一章，我们列出了使用 jQuery 框架的原因。现在我们又提供了一个理由：要实现跨浏览器支持，请使用 jQuery。jQuery 框架使用的事件模型是 W3C 模型。因此，生成的事件肯定会被传递到事件处理程序，因为生成的事件会执行双向传播——首先向下传播到后代元素，一旦到达目标元素，它们就会反方向向上传播到最初创建该事件的原始 DOM 元素。知识就是力量。能力越大，责任越大。知识越多，困惑也越大。这是我们自己改编的谚语版本。由于你知道 jQuery 框架遵循 W3C 事件模型，该模型通过事件捕获和事件冒泡支持双向事件传播，这给你——Web 开发者——带来了新的挑战。如果在 DOM 层级结构中同一事件有多个事件处理程序，并且所有 DOM 元素都被编程为对同一事件执行不同操作，会发生什么？你可能会认为可以在某个元素处捕获该事件，并在代码中进行一些修改，使事件不再向任何方向（向上或向下）进一步传播。但这会使其他事件处理程序无法接收到它被编程处理的事件通知。让我们通过以下代码来考虑一个示例：

```html
<div class="apress">
<p>
<ul>
<li>你引发了一些事件。</li>
<li>点击此处了解是哪些事件。</li>
</ul>
</p>
</div>
```

```javascript
var apress = $('div.apress');
apress.on('click', function(){
    alert('一个 div 被点击了');
    // 可以在此处添加一些功能
});

apress.find('ul > li:nth-child(2)').on('click', function(){
    alert('第二个列表元素被点击了');
    // 此处添加更多功能
});
```

# jQuery事件处理与回调方法

当您点击第二个`列表`元素时，`list`元素本身和`div`元素都会对`click`事件做出响应。这就是你需要关注的重点。你需要防止`click`事件传播到`div`元素，以防该事件是由`list`元素触发的。因此，jQuery 框架提供的最佳解决方案是使用`stopPropagation()`方法，该方法在这种情况下效果很好。让我们来看看该方法的使用方式。对前面的 jQuery 代码进行修改，新代码如下所示：

```javascript
var apress = $('div.apress');
apress.on('click', function(){
    alert('一个 div 被点击了');
});

apress.find('ul > li:nth-child(2)').on('click', function(event){
    alert('第二个列表元素被点击了');
    if(!event)
        event = window.event;
    event.stopPropagation();
});
```

代码修改很简单。如果变量`event`未以某种方式初始化，代码将使用`window`对象提供的 event 对象对其进行初始化。因此，`stopPropagation()`方法将阻止`click`事件传播到父元素。

**注意**

你可以通过以下链接尝试这个示例：[`jsfiddle.net/pkz5mhro/1/`](http://jsfiddle.net/pkz5mhro/1/)。

使用`return false`来立即停止事件是非常诱人的，但这其中会涉及一个陷阱。因此，如果你不使用`stopPropagation()`方法，而是编写`return false`，代码在当前情况下可以工作。但不能认为这样的代码没有副作用。`return false`是一个 JavaScript 构造，它表面上完成了工作，但在底层，它利用了三种功能：

*   停止事件传播。

*   停止执行默认操作。

*   立即停止执行流程并退出当前过程。

关于如何阻止执行默认操作，一个快速的解释是：jQuery 库提供了一个`preventDefault()`方法。该方法在事件对象本身的上下文中被调用，它阻止了 DOM 元素的默认操作发生。例如，如果你在锚点元素上使用了`preventDefault()`方法，则该锚点元素不会将你引导至`href`属性中指定的 URL。例如，我们讨论的方法用法是：

```javascript
//HTML
<a href="http://www.apress.com/authors">Click here to do nothing with the authors!</a>

//jQuery
$(a).click(function(){
  if(!event)
    event = window.event;
  event.preventDefault();
});
```

因此，如果你使用`return false`，它将会执行三项任务，而不是你想要的仅一项。你不会希望阻止默认操作发生。有时，这可能会对你的系统有害。你会希望在事件发生时立即执行一些回调方法。如果你求助于`return false`，你将无法调用那些回调方法，因为`return false`会立即从当前函数返回，这可能意味着在某个事件发生时需要执行的操作会立即停止。这是你绝对不希望的。

选择权在你：使用 jQuery，或者`makeYourCode('unmaintainable')`。

## 事件中的回调操作

我们在前一节的末尾提到了术语“回调方法”。现在我们将讨论该方法并解释其用法。我们还将尝试将该术语与我们迄今为止讨论过的其他示例或讨论联系起来。我们将向你展示如何让 jQuery（JavaScript）在事件发生时立即执行一个函数。

在回调中，你可以执行任何在常规函数内可以执行的常规编程任务。如果你认为回调是火箭科学，我们可以向你保证，它们只是一种在某个其他操作发生后调用某个函数的方法。因此，用极其简单的术语来说，回调就是一个函数调用。在 JavaScript 中，函数可以分为两种类型：命名函数和匿名函数。两者之间的区别在于内存使用和程序可维护性。回调方法消耗更多内存，但持续时间更短。jQuery 框架是用 JavaScript 编写的，因此继承了 JavaScript 的这个特性，我们也可以在 jQuery 代码中使用回调功能。让我们通过一个匿名函数来演示。为简单起见，我们将使用与处理`click`事件时相同的代码。代码如下：

```javascript
function clicking(functionObject){
    var span = document.createElement('span');
    span.innerHTML = 'The events are: document ready, window load and so on.';
    list.append(span);
    if(functionObject){
        functionObject();
    }
}

var list = $('ul > li:nth-child(4)');
list.on('click', function(){
    clicking(function(){
        alert('This would be done at the end.')
    })
});
```

带你了解代码：传递给`clicking`方法的参数是一个对函数的引用（对象）。你可以称它为函数指针；我们不会纠结于此，代码也不会！所以，当你调用`clicking`函数时，你正在传递一个完整的函数作为参数。由于在调用时定义了所传递的方法，并且它本身没有名称，因此该方法将作为匿名方法被调用。这个匿名方法将在代码末尾，在这之前的其他代码行执行完毕后被调用。这是回调方法的一个例子。让我们继续讨论另一种方法调用风格。保持`clicking`方法不变，我们将把匿名函数转换为命名函数，如下所示：

```javascript
function callbackMethod(){
    alert('This would be done at the end.')
}

var list = $('ul > li:nth-child(4)');
list.on('click', function(){
    clicking(callbackMethod)
});
```

作为一句告诫，我们想在此说明，回调函数只是常规函数的一种特殊情况，它们的行为与常规 JavaScript 方法完全相同。因为在我们提供的示例中，我们在没有 Ajax 请求或任何此类限时流程的情况下执行了代码，所以方法在最后被执行，但在现实世界的场景中，回调方法可能比平时花费更多时间。因此，你可以使用带有额外检查点的事件回调方法，来检查你的老板是否喜欢你的工作。

## 总结

你很可能是以一个对事件知之甚少的新手身份开始本章学习的。我们解释了核心概念，你学习了事件以及如何处理简写方法。本章解释了如何编程实现一个回调方法，并使你熟悉了浏览器遵循的事件模型以及浏览器如何处理事件。它还教你 jQuery 采用哪种方法来解释事件并使事件处理系统跨浏览器兼容。最后，你看到了如何创建回调方法并将其与事件一起使用。

在下一章中，我们将继续讨论事件，并更详细地介绍它们，因为我们相信事件是运行在浏览器上的一个智能网络应用程序最重要的组成部分。