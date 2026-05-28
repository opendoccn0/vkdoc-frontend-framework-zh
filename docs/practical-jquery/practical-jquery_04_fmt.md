# 老派挑战

由于原生 JavaScript 库提供了大量方法和属性，大多数 Web 开发人员在熟悉 JavaScript 后都感到轻松自如。然而，这种轻松是有代价的。这个代价就是需要克服在不同浏览器环境中使用相同 JavaScript 方法时出现的挑战。某些属性和特性并非标准，因此这些属性和特性也就没有标准的实现方式。每个浏览器都实现了自己版本的属性，于是差异便开始显现。

其中一些挑战值得一提。开发人员不得不通过在代码中添加额外的检查与平衡机制来克服这些挑战。虽然这在大多数情况下解决了问题，但也引发了一个新问题：就连 Web 开发人员也开始对自己编写的代码在不同平台上的表现感到不确定。在接下来的部分中，我们将集中列举一些曾经面临的挑战。

## 与 Window 对象相关的挑战

`window` 对象如同一个母对象，几乎代表了浏览器窗口所有可能的操作或可用的属性，但它也给 Web 开发人员带来了一些挑战。让我们就此深入探讨，发现那些可能阻碍 Web 开发人员前进的挑战。

`innerHeight` 属性在 Firefox 和 Chrome 上按预期正常工作。Internet Explorer 对此属性添加了例外情况。在 IE 8 及更早版本中，尝试访问此属性时会显示错误。因此，

`window.alert(window.innerHeight);`

在 IE8 下会弹出一个显示值为 `undefined` 的警告框。`innerWidth`、`outerHeight` 和 `outerWidth` 也是如此。所有这些属性在被访问时，都会向调用过程返回“undefined”。因此，在编写以下任何一行代码时，所引用的 Web 浏览器都会弹出一个显示“undefined”消息的警告框：

`window.alert(window.innerWidth);`

`window.alert(window.outerHeight);`

`window.alert(window.outerWidth);`

现在摆在眼前的问题是：当已知的特性不识别此特定属性时，该如何获取它？答案在于特定浏览器的 JavaScript 实现。与我们关注的 Firefox 和 Chrome 等其他浏览器相比，Internet Explorer 有某种实现方式来访问窗口的相同属性，尽管方式不同。Internet Explorer 8 及更早版本拥有不同的层级结构，有效高度由 `document` 对象的 `documentElement` 对象定义的 `clientHeight` 属性提供。因此，在 Internet Explorer 下，如果你希望弹出浏览器窗口的有效高度，你需要编写：

`alert(document.documentElement.clientHeight);`

类似地，在非 IE 浏览器下，以下两行代码中的每一行都会弹出相同的结果：

`alert(document.documentElement.clientWidth);`

`alert(window.innerHeight);`

注意：IE8 及更早版本没有 `outerWidth` 和 `outerHeight` 属性。

## 与 Document 对象相关的挑战

在 `document` 对象中，同样存在对 Web 开发人员构成挑战的情况。对于某些元素，`getElementsByName` 方法在 IE8 或更早版本下无法正常工作。所以，如果你有一些 HTML 代码如下：

`<div name="apress">This is a practical in jquery</div>`

并且你编写了：

`document.getElementsByName("apress")[0].innerHTML);`

它在非 IE 浏览器上会弹出“This is a practical in jquery”，而在 IE8 及更早版本上则会弹出“`undefined`”。

有什么变通方法吗？对于所有此文档方法无法捕获其 name 属性的 HTML 元素，你可以尝试添加 `"some-id"` 作为 id 属性，以使 `document.getElementById("some-id")` 正常工作。

另一个表现出不一致行为的方法是 `document` 对象提供的 `getElementsByClassName`。在 Chrome 或 Firefox 这类非 IE 浏览器上访问时，该方法能正常工作。但在 IE8 及更早版本上，它会在浏览器控制台中显示错误。为了演示差异，假设 HTML 代码如下：

`<div class="madhav">This is to test some challenge.</div>.`

那么，如果你编写了：

`alert(document.getElementsByClassName("madhav")[0].innerHTML);`

结果在非 IE 浏览器上会是“This is to test some challenge”，但在 IE8 或更早版本上，会显示以下错误消息：“Object doesn’t support property or method '`getElementsByClassName`'”，如图 1-2 所示。

![A978-1-4842-0787-1_1_Fig2_HTML.jpg](img/A978-1-4842-0787-1_1_Fig2_HTML.jpg)

**图 1-2.** 旧版 IE 浏览器中显示的错误

同样的问题再次浮现：当此属性不受支持时，如何完成任务？答案是针对不支持此类方法的浏览器编写更多的 JavaScript 代码。编写更多代码意味着花费更多时间，因此构成了一个挑战。更多代码也意味着代码维护面临挑战。因此，当 `getElementsByClassName` 在 IE 下无法工作时，我们可以转而编写：

`alert(document.querySelector(".madhav")[0].innerHTML);`

这将使代码按预期方式运行。

## 与全局变量相关的挑战

JavaScript 中的全局变量是理解和跨浏览器工作的另一个挑战。全局变量是在特定脚本的所有部分都可访问的变量。它们不需要引用，可以从任何作用域访问。在 JavaScript 中，通过编写一行简单的代码来创建全局变量，例如：

`apressAuthors = "Mukund and Ankur";`

在探讨这一现象带来的挑战之前，理解全局变量的内部机制很重要。由于`window`是一个默认可用且包含所有其他对象（按适当层次结构）的对象，每当创建一个新的全局变量时，它都是作为`window`对象的一个属性被创建的。因此，变量`apressAuthors`实际上不是一个变量，而是`window`对象的一个属性。为了更好地理解这种差异，我们做一个小的演示。以下两种用法将产生相同的结果：在输出流（Web 浏览器）上显示`Mukund and Ankur`，如下所示：

`alert(apressAuthors);`

`alert(window.apressAuthors);`

因此，一旦这成为`window`对象的属性，它也可以像其他对象一样在`for`循环中被迭代。因此，虽然以下代码预期可以工作，但在 IE8 或更早的浏览器中却不行。

```
apressAuthors = "Mukund and Ankur";

for (var variableNames in window) {
    if(variableNames === 'apressAuthors') {
        alert(variableNames) // 在 Chrome 上会输出，但在 IE8 上不会
    }
}
```

现在，关于出现的挑战。`variableNames`没有满足条件，因此，在 IE8 上没有输出。浏览器实现全局变量的方式造成了这种差异。在 Chrome、Firefox 等浏览器下，全局变量是可枚举的，也就是说，你可以遍历这些元素，但在 IE8 下，这是完全不可能的。同样，必须做更多的工作来确认（业务）逻辑。为了完全消除这个问题，我们可以像下面这样声明全局变量：

`var apressAuthors = "Mukund and Ankur";`

同样地，在 IE8 或更早版本上删除隐式全局变量也会有问题。因此，如果需要移除变量`apressAuthors`，以下代码可能会产生问题。因此，虽然

`delete window.apressAuthors;`

后面跟着

`alert(apressAuthors);`

会在 Chrome 和 Firefox 等浏览器上弹窗提示“undefined”，但在 IE 下会显示一个错误：“Object doesn't support this action”。

同样，需要重新设计来克服这个挑战。你可能可以使用异常处理来解决这个问题。因此，你可以编写以下代码：

```
try{
    delete window.apressAuthors;
} catch( error ) {
    window['apressAuthors'] = undefined
}
```

因此，使用 JavaScript 存在许多挑战，尽管 JavaScript 看起来是一种非常通用且强大的语言，可以处理 Web 开发人员在日常活动中遇到的 Web 开发问题。因此，必须要有某种出路，开发人员必须找到消除兼容性和跨平台功能问题的方法。

## 革命的需要

开发人员对于必须编写额外的代码行来跨浏览器实现所需功能的不满日益增加。人们过去向开发人员支付同样多的钱。但由于开发人员必须做更多工作却获得更少报酬，社区中对于拥有某种万能解决方案的呼声越来越高。

必须使用冗长的 JavaScript 代码来操作 Web 浏览器中呈现的文档，而且甚至无法保证这些代码在不同浏览器中都能正常工作。即使代码能在各种浏览器上运行，开发人员仍然需要编写很长的代码行。例如，考虑到 HTML `<div id="test"></div>`，以下代码对于所有支持 JavaScript 的浏览器来说，创建一个新的错误消息容器是完全没问题的：

```javascript
var div = document.createElement("div");
    div.setAttribute("class", "error");
    div.innerHtml = "There was an error";
    var testDiv = document.getElementById("test");
    testDiv.appendChild(div);
```

这段代码做了什么？步骤如下：

1.  在文档（网页）中创建一个新元素。

2.  将此元素的 `class` 属性设置为 `error`。（之前已经定义了 `error` 的 CSS。假设一些外部 CSS 或包含定义的 `style` 标签已经在其他地方编写好了。）

3.  将此 div 内的文本设置为“There was an error”。

4.  在文档中定位一个 id 为 `test` 的 div。

5.  将新创建的 div 附加到这个已定位的 div 内。由于这个已定位的 div 已经在文档中，新创建的 div 也会被添加到文档中。

让我们考虑一个需要通过 JavaScript 操作某些 CSS 属性的情况。假设有一个 div 带有一些预设的 CSS 属性，我们必须使用 JavaScript 更改该 div 的不透明度。因此，下面的代码片段值得一看：

```javascript
var div = document.getElementById("test");
    div.style.opacity = 0.5;
    div.style.filter = "alpha(opacity=50) ";
```

现在，这里发生的情况是，IE8 之前的浏览器不理解 `opacity` 属性；它们理解 `filter`。因此，为了实现一个单一的目标，必须编写更多代码，以特定浏览器能理解和解释的形式。

你可以很容易地看到，执行的任务相当简单，但仍然需要编写很多行代码。这对开发人员来说变得不可接受。必须有人来掌控局面，并且突然之间，必须有东西为 Web 开发人员指明方向。开发人员迫切希望减少他们必须编写的代码量。他们希望能够专注于业务逻辑，而不是底层浏览器的 CSS 和 JavaScript 实现。他们想要一种能够在所有系统上统一运行的代码。

### 谁是革命者？

有一位名叫 John Resig 的先生，他曾经编写 Web 应用程序，并且他是同感编写冗长 JavaScript 代码之苦的开发社区中的一员，而且还无法保证使用无 hack 的方法。他继续 Web 开发，并在此过程中，收集了他需要的许多库，并逐渐将它们合并。这次合并产生了一个新的包，Resig 通过修改现有代码来不断完善这个包。最终，一个名为 jQuery 的新包向社区开放。由于 Resig 显著侧重于 DOM 操作能力，并且存在一个名为 cssQuery 的 CSS 库，因此 jQuery 这个名称变得有影响力并被最终确定。

在完成了所有的准备工作后，Resig 创建了一个包，并于 2006 年 8 月 26 日将其作为框架发布。世界了解到一个将彻底改变 Web 前端编程方式的新框架。即使在彻底改变了 Web 前端开发之后，Resig 也没有止步不前。他目前居住在纽约布鲁克林，在一所学院担任计算机科学主任，同时仍在不断突破新的障碍，为 Web 开发社区提供巨大帮助。

**注意**

你可以从位于 [https://en.wikipedia.org/wiki/John_Resig](https://en.wikipedia.org/wiki/John_Resig) 的维基百科页面获取关于 John Resig 的更多信息。

### 为什么选择 jQuery？

当人们能够看到某项行动所固有的优势时，它就会变成一场革命。这同样需要时间。因此，随着 jQuery 的名声在 Web 开发社区中传播开来，它开始变得重要且流行。Web 前端开发者开始使用 jQuery 的原因有很多。其中最重要的原因包括：

- 代码简洁易写

- 代码可读性高/整洁

- 易于处理 CSS

- 动画方法

- 直观的函数调用

我们将在接下来的章节中逐一讨论这些原因。

### 代码简洁易写

jQuery 是基于 JavaScript 开发的，因此可以稳妥地将其称为一个 JavaScript 框架。但与 JavaScript 固有的冗长编码风格不同，jQuery 被设计得十分简单。冗长的 JavaScript 代码可以轻松地被简洁的 jQuery 代码替代。考虑以下 HTML：

`<div id="test"></div>`

以及对应的 JavaScript 代码：

```javascript
var testDiv = document.getElementById("test");
testDiv.setAttribute("class", "error");
testDiv.innerHtml = "There was an error";
```

可以编写以下 jQuery 代码来达到相同的结果，同样简单：

```javascript
$("#test").addClass("error").html("There was an error"));
```

这两种情况的结果都会是 HTML 代码 `<div id="test" class="error">There was an error</div>`。这段 jQuery 代码可以正常工作，因为它通过查找 `id` 属性来搜索目标元素。我们将在后续章节详细讨论 jQuery 遵循的语法和语义，但作为快速参考，元素的 ID 是通过在 `id` 属性中指定的名称前加上井号（`#`）来选择的。

再来看一个用更简短、更易读的 jQuery 代码替换冗长 JavaScript 代码的例子。如果你有 HTML 代码 `<div class="apress">Hello Apress!</div>` 和一段用来访问这个 HTML 节点的 JavaScript 代码 `document.getElementsByClassName("madhav")[0].innerHTML`，那么使用 `$(".apress").html()` 就可以实现同样的目的。为了简要说明两种不同代码如何实现相同目的（我们将在后续章节详细讨论），jQuery 代码也通过类名查找元素，其选择器定义为 `点(.)`，后跟 `class` 属性中指定的名称。细心的读者可能会注意到，同一个方法（`html`）被使用了两次。通过观察前面的代码并与紧接着的示例进行比较，我们很容易发现，同一个 `html` 方法根据传入参数的不同而表现出不同的行为。这使得 jQuery 易于编写，因为开发人员无需记住大量的方法及其签名来实现类似的功能。总而言之，当不为 `html` 方法传递任何参数时，它会返回目标节点内写入的文本；而如果将一个有效的字符串作为参数传递，同样的方法则会将该字符串设置为目标节点内的文本。

### 代码可读性高/整洁

另一个让你转向使用 jQuery 的原因是，它为使用 jQuery 编写的代码增加了可读性。可读性是编程语言的一种特性，它使得接手他人代码的后续开发者能够尽可能地阅读和理解代码。jQuery 通过非常简单的语法（所有具有 ID 属性的元素都可以用相同的方式选择）为代码增加了可读性。同样地，所有具有指定类属性的元素也可以用相同的方式选择。简而言之，jQuery 为所编写的代码增加可读性的一个方面，就是元素选择的便利性。以下讨论提供了大量例子来支持这一论断。

以 HTML 代码 `<div class='apress'>Hello Apress Fans!</div>` 为例，可以通过编写以下 JavaScript 代码来选择此节点内的文本：

```javascript
document.getElementsByClassName("madhav")[0].innerHTML;
```

以及 jQuery 代码：

```javascript
$(".madhav").html();
```

类似地，如果有以下 JavaScript 代码，旨在将渲染网页中所有 `div` 内的文本颜色设为红色：

```javascript
document.getElementsByTagName("div")[0].style.color = 'red';
```

同样的目标可以通过编写以下 jQuery 代码实现：

# jQuery 的核心特性

作为其效用的进一步证明，jQuery 提供了一个方法，你可以用它来切换由某个选择器标识的特定节点的可见性（从显示到隐藏，或从隐藏到显示）。简而言之，你可以通过使用一个单独的方法 `toggle` 来隐藏或显示匹配的元素。稍后会提供对这个方法的详细解释。目前，如果 HTML 代码是 `<div class="test">This will demonstrate <strong>toggle</strong></div>`，为了在显示和隐藏之间切换 `strong` HTML 节点的可见性，你只需编写以下 jQuery 代码：

```javascript
$(.test).on('click', function(){
    $('strong').toggle();
});
```

从这些例子中可以清楚地看出，jQuery 为你编写的代码增加了可读性。对于解决常见问题，冗长且容易出错的 JavaScript 代码确实有以简洁的 jQuery 形式存在的替代方案。

## 易于处理 CSS

如前所述，jQuery 创建背后的动机和灵感来源于 `cssQuery`。作为一个旨在简化 CSS 使用的框架，jQuery 被设计成能够更轻松地处理 CSS。其中有一个名为 `css` 的方法。为了能够使用这个方法，你只需记住原始的 CSS 语法（如果你还记得 JavaScript 编写 CSS 的方式）。因此，要为文档中的某个选择器设置单个 CSS 属性，你只需从三种可用用法中选择一种：

```javascript
$('html-selector').css('css-property', 'css-value '); // 设置单个属性
$('html-selector').css({'css-property': 'css-value', ...}); //以 CSS 方式设置多个属性
$('html-selector').css({cssProperty: 'css-value', ...}), ...}); //以 JavaScript 方式设置多个属性
```

因此，你能想到的所有 CSS 操作都可以通过这个 `css` 方法本身来实现，从简单的文本颜色更改到复杂的过渡效果。所需要做的只是提供普通的 CSS 属性和相应的值。CSS 处理的简单和便捷如下所示：

```javascript
$("div").css('color', 'red'); //将文档中所有 div 内的文本颜色改为红色
$("div").css({'color': 'red', 'border': '1px solid #000', 'background-color': '#fefefe'}); // 设置多个属性
```

> **注意**：多个 CSS 属性以 JSON 格式传递给此方法。

类似地，如果需要添加某个 CSS 类，有一个 `addClass` 方法可以向指定的选择器添加某个 CSS 类。该方法的签名是：

```javascript
$('html-selector').addClass('some-css-class');
```

这个方法的使用非常简单。让我们采用前面例子中的一个，并以 jQuery 的方式编写它。考虑 HTML 代码 `<div id="test"></div>`，如果你想给这个节点添加一个 CSS 类属性，你需要编写以下 jQuery 代码：

```javascript
$("#test").addClass("error");
```

这段 jQuery 代码的效果是修改后的 HTML 将变成 `<div id="test" class="error"></div>`。因此，所有与 `error` 类相关联的属性现在都会被添加到这个匹配的 div 上。这很好地展示了 jQuery 提供的便捷 CSS 处理功能。

## 动画方法

如果你问一位 Web 开发者开始使用 jQuery 的原因，最可能的回答就是动画效果。jQuery 提供了许多支持出色动画效果的方法，包括 `animate`、`fadeIn`、`fadeOut`、`fadeTo` 等，这些方法为给任何想要添加动画的元素提供了便捷的方式。其中最常用的方法是 `animate` 方法。`animate` 方法有一个简单的签名，如下所示。关于该方法及其在不同情况下的使用的详细描述将在后续讨论中展开。因此，要为某个 div（例如 `<div class="error">This is some visible text</div>`）提供淡入淡出效果，你可以像下面这样使用 `animate` 方法：

```javascript
$('.error').animate({'color':'red'}, 500, function(){alert('Animation Completed!')});
```

简而言之，`animate` 方法在前面的示例中所做的事情是：

- 找到匹配的 class 为 `error` 的节点
- 将 CSS `color` 属性更改为红色
- 动画完成需要 500 毫秒
- 提供动画已完成的信息

在当前示例中，一旦动画完成，你的浏览器会弹出一条消息“Animation Completed!”。

类似地，还有一个 `slideToggle()` 方法可用，Web 开发者发现它非常方便。顾名思义，该方法交替地折叠一个元素以完全隐藏它，或者向下滑动一个元素使其完全可见。你可以通过指定毫秒数或一些预定义的常量（如 `slow` 或 `fast`）来设置动画执行的速度。你还可以设置一些回调方法，这些方法会在动画完成后执行。因此，为了方便参考，考虑以下 HTML 代码：

```html
<div class="error">There was an error (You would not like to show it to your users for long!)</div>
<div class="button">Click this button to hide the error message</div>
```

可以通过编写以下 jQuery 代码来实现预期的功能：

```javascript
$(".button").click(function(){
    $(".error").slideToggle();
});
```

在这种情况下，默认所需时间为 400 毫秒。执行相同操作的另一种方式如下所示，使用 `swing` 作为默认缓动：

```javascript
$(".button").click(function(){
    $(".error").slideToggle(400, "swing", function(){
        alert("Animation Completed!");
    });
});
```

在前面的代码片段中，用法的差异意味着以下任务按照它们编写的顺序完成：

- 点击 CSS class 为 `button` 的元素时，动画被触发。
- class 为 `error` 的元素在 400 毫秒的时间内以 `swing` 效果进行动画。
- 动画完成后，在警报框中显示消息“Animation Completed!”。

## 直观的函数调用

使 jQuery 独一无二的特点是其方法调用的直观方式（在某个选定的元素上）。通过查看 jQuery 代码，你可以轻松地分辨出将要执行的操作。假设有一系列操作需要执行。jQuery 允许你编写操作的方式与你向他人口述或思考其发生过程的方式是一致的。例如，看下面的代码片段（假设 HTML 代码为 `<div id="test"></div>`）：

```javascript
//jQuery 较长的方法
$("#test").addClass("error");
$("#test").html("There was an error!");

//jQuery 替代方法：
$("#test").addClass("error").html("There was an error");
```

替代方法执行的任务与较长方法完全相同。jQuery 提供的这种现象被称为链式调用，根据该特性，你可以像思考或规划的那样，将多个任务分配给同一个匹配的元素。这是可读性的另一个方面。

因此，不要认为你可以完全忽略 JavaScript 并转向 jQuery，因为 jQuery 是一个构建在 JavaScript 之上的库。jQuery 利用 JavaScript 提供的所有功能来为你提供更多功能，减少解决已解决问题所花费的时间，并显然标准化 Web 开发者编写代码的方式。毕竟，jQuery 只是一个框架。

所以，尽情享受 jQuery 吧！