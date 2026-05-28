# 十、浏览器事件

对页面上的变化做出反应是现代 web 应用开发的一个重要部分。虽然这在某种程度上可以通过锚链接和表单提交按钮来实现，但是事件系统的引入使得编写适应用户输入的代码成为可能，而无需重新加载或更改当前页面。您可能还会看到这是如何补充发送 AJAX 请求的能力的。自从 Internet Explorer 版本 4(引入了微软的 Trident 布局引擎)和 Netscape Navigator 版本 2(以及第一个 JavaScript 实现)以来，为了在浏览器中提供更动态的用户体验，可以侦听 DOM 事件。这个模型的第一次实现非常有限。但是随着浏览器通过标准化的发展，事件系统也在发展。今天，我们有了一个相当优雅的本地 API 来监听和触发标准化的 DOM 事件和定制事件。在本章中，你会看到如何在现代浏览器中利用事件来完成各种任务。

虽然现代 Web 提供了一套强大而直观的方法来处理事件，但情况并非总是如此。历史上这一不幸的时刻，再加上 Internet Explorer 和其他浏览器在事件 API 方面缺乏对等性，使得 jQuery 成为处理所有流行浏览器中的事件的绝佳库。除了规范化事件之外，jQuery 还通过支持事件委托和一次性事件监听器绑定来提供额外的帮助。不再需要 jQuery 来规范化浏览器之间的重大事件 API 实现差异，但它仍然通过额外有用的功能提供了额外的便利。在本章中，我还将向您展示如何简单地依靠本地 web API 来镜像最重要的与事件相关的 jQuery 特性。

在接下来的几节中，您将学习如何创建、触发和监听标准浏览器事件和自定义事件。jQuery 方法将与原生的 web API 方法进行比较，您会觉得自己处理事件比使用 jQuery 更舒服。至少，即使你决定在你的项目中继续使用 jQuery 进行事件处理，本章也会让你对浏览器提供的事件系统有一个全面的了解。在这一章中，我将主要关注现代浏览器，但是最后的一节将包括一些有用的信息，这些信息将帮助您理解 events API 在古代浏览器中是如何工作的，以及它与现代系统有何不同。

## 事件是如何工作的？

在我介绍使用事件解决常见问题之前，我认为谨慎的做法是首先概述浏览器事件是如何“工作”的。这个事件系统遵循基本的发布-订阅模式，但是浏览器事件远不止于此。首先，浏览器事件有多种分类。两个最广泛的类别被称为“习俗”和“本土”(我)。

“本地”浏览器事件可以进一步分配给子组，例如鼠标事件、键盘事件和触摸事件(仅举几个例子)。除了事件类型之外，浏览器事件还有一个独特的属性:将它们分发给注册的侦听器的过程。事实上，浏览器事件可以通过两种不同的方式在页面上传播。个人听众也可以以不同的方式影响这些事件。除了事件类型之外，我还将在本节中解释事件传播。完成第一部分后，您将对浏览器事件的核心概念有一个很好的理解。这将允许您有效地遵循概述事件 API 的更具体用途的后续部分。

### 事件类型:自定义和本机

为了开始我对浏览器事件的全面介绍，我现在将向您介绍所有事件都适合的两个高级类别:“自定义”和“本地”。本地事件是在官方 web 规范中定义的事件，例如由 WHATWG 或 W3C 维护的事件。在 W3C 维护的 DOM Level 3 UI 事件规范 <sup>1</sup> 中可以找到大多数事件的列表。请注意，这不是一个详尽的列表；它只包含今天可用事件的子集。一些本地事件包括“click”，当 DOM 元素通过定点设备或键盘激活时，浏览器触发的鼠标事件。另一个常见的事件是“load”，当一个`<img>`、文档、`window`或`<iframe>`(以及其他)成功加载时，就会触发这个事件。还有很多其他的本地活动。在 Mozilla Developer Network events 页面上可以看到一个很好的资源，它提供了所有当前可用的本地 DOM 事件的列表。 <sup>2</sup>

如您所料，自定义事件是专为特定应用或库创建的非标准事件。它们可以按需创建，以支持基于事件的动态工作流。例如，考虑一个文件上传库，它希望在文件上传开始时触发一个事件，然后在文件上传完成时触发另一个事件。就在上传开始之后(或者可能就在之前)，库可能想要触发一个“uploadStart”事件，然后在文件成功上传到服务器上之后触发“uploadComplete”事件。如果文件上传过早结束，它甚至会触发“uploadError”事件。确实没有任何本地事件提供这种情况所需的语义，所以自定义事件是最好的解决方案。幸运的是，DOM API 确实提供了触发定制事件的方法。尽管在一些没有聚合填充的浏览器中触发自定义事件有点不优雅，但这种情况正在改变。稍后会详细介绍。

不使用 jQuery 创建和触发的自定义事件可以使用 jQuery 的事件 API 进行观察和处理。然而，在处理定制事件时，jQuery 有一个有趣的限制，这是在 jQuery 文档中找不到的。如果不使用 jQuery 的事件 API，就无法观察和处理用 jQuery 的事件 API 创建和触发的自定义事件。换句话说，由 jQuery 创建的定制事件完全是专有的和非标准的。这样做的原因其实很简单。虽然 jQuery 可以为本地 DOM 事件触发特定元素上的所有事件处理程序，但是对于自定义事件来说却不可能，也不可能查询特定的 HTML 元素以获取其附加的事件侦听器。因此，jQuery 自定义事件只能由 jQuery 自定义事件处理程序使用。

有一个对象将自定义事件和本地事件联系在一起。这个中心对象是由 W3C 制定的规范中描述的`the Event`对象、 <sup>3</sup> 。每一个 DOM 事件，无论是自定义的还是本地的，都由一个`Event`对象表示，这个对象本身有许多用于识别和控制事件的属性和方法。例如，`type`属性使自定义或本地事件的名称可用。一个“点击”事件在其对应的`Event`对象上有一个“点击”的`type`。同一个`Event`对象实例还将包含一个`stopPropagation()`方法，调用该方法可以防止点击事件被进一步传播到页面上的其他侦听器。

### 事件传播:冒泡与捕获

在 Web 的早期，Netscape 提供了一种在整个 DOM 中分散事件的方法——事件捕获，而 Internet Explorer 提供了一种相反的过程——事件冒泡。在标准化之前，浏览器本质上是在实现特性时做出自己专有的选择，这就是导致这两种不同方法的原因。这一切在 2000 年 W3C 起草 DOM Level 2 Events 规范时都改变了。这个文档描述了一个包括事件捕获和冒泡的事件模型。所有遵循该规范的浏览器都遵循在 DOM 中分发事件的过程。目前，所有现代浏览器都实现了 DOM Level 2 事件。仅支持事件冒泡的古老浏览器将在本章末尾介绍。

在所有现代浏览器中，根据 DOM Level 2 Events 规范，当一个 DOM 事件被创建时，捕获阶段就开始了。假设事件在被触发后的某个时刻没有被取消，它从`window`开始，接着是`document`，向下传播，以触发事件的元素结束。捕获阶段完成后，冒泡阶段开始。从这个目标元素开始，事件在 DOM 中“冒泡”,触及每个祖先，直到事件被取消或再次触及`window`。

如果关于事件进展的描述仍然有点混乱，让我用一个简单的演示来解释一下。考虑下面的 HTML 文档:

```html
<!DOCTYPE html>
<html>
<head>
  <title>event propagation demo</title>
</head>
<body>
  <section>
    <h1>nested divs</h1>
    <div>one
      <div>child of one
        <div>child of child of one</div>
      </div>
    </div>
  </section>
</body>
</html>
```

假设点击了`<div>child of child of one</div>`元素。单击事件在 DOM 中采用以下路径:

#### 捕获阶段

1.  `window`
2.  `document`
3.  `<html>`
4.  `<body>`
5.  `<section>`
6.  `<div>one`
7.  `<div>child of one`
8.  `<div>child of child of one`

#### 起泡阶段

1.  `<div>child of child of one`
2.  `<div>child of one`
3.  `<div>one`
4.  `<section>`
5.  `<body>`
6.  `<html>`
7.  `document`
8.  `window`

那么，什么时候关注捕获阶段而不是冒泡阶段是合适的，或者反之亦然？最常见的选择是在冒泡阶段拦截事件。压倒性地关注冒泡阶段的一个原因是由于历史原因。在 Internet Explorer 9 之前，这是唯一可用的阶段。随着标准化和现代浏览器的出现，这不再是一个障碍。除了缺乏对古代浏览器中捕获的支持，jQuery 也缺乏对这一阶段的支持。这也许是它不是特别受欢迎的另一个原因，冒泡是默认的选择。但不可否认，事件冒泡的概念比捕捉更直观。设想一个在 DOM 树中向上移动的事件，从创建该事件的元素开始，似乎比以创建它的事件结束的事件更明智一些。事实上，在描述浏览器事件模型时很少讨论捕获。在使用 web API 监听事件时，将处理程序附加到事件冒泡阶段也是默认行为。

尽管事件冒泡阶段通常是首选，但在某些情况下，捕获是更好的(或唯一的)选择。利用捕获阶段似乎有性能优势。因为事件捕获发生在冒泡之前，这似乎是有意义的。Basecamp，一个基于网络的项目管理应用，已经利用事件捕获来提高他们项目的性能，例如 <sup>5</sup> 。使用捕获阶段的另一个原因:事件委托给“聚焦” <sup>6</sup> 和“模糊” <sup>7</sup> 事件。虽然这些事件不会冒泡，但是通过挂钩到捕获阶段，处理程序委托是可能的。我将在本章后面详细介绍事件委托。

捕获还可以用于对冒泡阶段中被取消的事件做出反应。取消事件的原因有很多，也就是说，为了防止它到达任何后续的事件处理程序。事件几乎总是在冒泡阶段被取消。我将在本章稍后讨论这个问题，但是现在想象一下在你的 web 应用中一个第三方库取消的点击事件。如果您仍然需要在另一个处理程序中访问该事件，您可以在捕获阶段在元素上注册一个处理程序。

jQuery 不幸地选择了人工冒泡事件。换句话说，当通过库触发事件时，它会计算预期的冒泡路径，并在该路径中的每个元素上触发处理程序。jQuery 没有利用浏览器提供的对冒泡和捕获的本地支持。这无疑增加了库的复杂性和膨胀，并可能带来性能后果。

## 创建和触发 DOM 事件

为了演示在有和没有 jQuery 的情况下触发 DOM 事件，让我们使用下面的 HTML 片段:

```js
 1  <div>
 2    <button type="button">do something</button>
 3  </div>
 4
 5  <form method="POST" action="/user">
 6    <label>Enter user name:
 7      <input name="user">
 8    </label>
 9    <button type="submit">submit</button>
10  </form>
```

### 用 jQuery 触发 DOM 事件

jQuery 的 events API 包含两个方法，允许创建 DOM 事件并在整个 DOM 中传播:`trigger`和`triggerHandler`。最常用的方法是`trigger`。它允许创建一个事件，并通过冒泡传播到原始元素的所有祖先。请记住，jQuery 人为地冒泡所有事件，它不支持事件捕获。`triggerHandler`方法与`trigger`的不同之处在于，它只在被调用的元素上执行事件处理程序；事件不会冒泡到祖先元素。jQuery 的`triggerHandler`在其他一些方面也不同于`trigger`，但是我提供的定义对于本节来说已经足够了。

在接下来的几个清单中，我使用 jQuery 的`trigger`方法来:

1.  以两种方式提交表单。
2.  聚焦文本输入。
3.  将焦点从输入元素上移开。

```js
 1  // submits the form
 2  $('FORM').trigger('submit');
 3
 4  // submits the form by clicking the button
 5  $('BUTTON[type="submit"]').trigger('click');
 6
 7  // focuses the text input
 8  $('INPUT').trigger('focus');
 9
10  // removes focus from the text input
11  $('INPUT').trigger('blur');
```
Listing 10-1.Triggering DOM Events: jQuery

公平地说，还有第二种方法可以用 jQuery 触发相同的事件，即使用库的 API 中定义的这些事件的别名。

```js
 1  // submits the form
 2  $('FORM').submit();
 3
 4  // submits the form by clicking the button
 5  $('BUTTON[type="submit"]').click();
 6
 7  // focuses the text input
 8  $('INPUT').focus();
 9
10  // removes focus from the text input
11  $('INPUT').blur();
```
Listing 10-2.Another Way of Triggering DOM Events: jQuery

如果我们想点击出现在表单前的按钮，但不想触发任何附加到祖先元素的点击处理程序，该怎么办？假设父节点`<div>`包含一个我们不想在这个实例中触发的点击处理程序。有了 jQuery，我们可以使用`triggerHandler()`来完成这项工作，如清单 10-3 所示。

```js
1  // clicks the first button - the click event does not bubble
2  $('BUTTON[type="button"]').triggerHandler('click');
```
Listing 10-3.Triggering DOM Events without Bubbling: jQuery

### Web API DOM 事件

有两三种方法可以在不使用 jQuery 的情况下触发刚才演示的相同事件。(有时候)有选择是好的。无论如何，使用 web API 触发上述事件的最简单方法是调用目标元素上相应的本地方法。清单 10-4 显示了与清单 10-2 非常相似的代码。

```js
 1  // submits the form
 2  document.querySelector('FORM').submit();
 3
 4  // submits the form by clicking the button
 5  document.querySelector('BUTTON[type="submit"]').click();
 6
 7  // focuses the text input
 8  document.querySelector('INPUT').focus();
 9
10  // removes focus from the text input
11  document.querySelector('INPUT').blur();
```
Listing 10-4.Triggering DOM Events: Web API, All Modern Browsers, and Internet Explorer 8

由于使用了`querySelector()`，前面的代码只限于 IE8 和更新的版本，但是考虑到当前浏览器支持的年份和状态，这已经足够了。从`HTMLElement`继承而来的所有 DOM 元素对象都可以使用`click()`、`focus()`和`blur()`方法。<sup>8</sup>`submit()`方法只对`<form>`元素可用，因为它是在`HTMLFormElement`接口上定义的。 <sup>9</sup> 用这些方法触发“点击”和“提交”事件时，它们会冒泡。根据 W3C 规范， <sup>10</sup> “模糊”和“聚焦”事件不会冒泡，但它们可用于编码为利用捕获阶段的事件处理程序。

前面的事件也可以通过使用`document`上可用的`Event()`构造函数或`the createEvent()`方法来创建。 <sup>11</sup> 除了任何版本的 Internet Explorer 之外，所有现代浏览器都支持前者。在下一个代码演示中，我将向您展示如何以编程方式确定是否支持`Event`构造函数，然后返回到触发事件的备选路径。也许您想知道为什么您甚至需要使用不同于这里概述的简单方法来触发事件。如果你想以某种方式改变事件的默认行为，需要构造一个`Event`对象。例如，为了模仿 jQuery 的`triggerHandler()`方法的行为并防止事件冒泡，我们必须在构造“click”事件时将特定的配置属性传递给它。您将在清单 10-5 的末尾看到这一点，它展示了触发事件的第二种方法。

```markdown
## 创建和触发自定义事件

请记住，自定义事件是那些没有作为公认的 web 规范的一部分进行标准化的事件，例如由 W3C 和 WHATWG 维护的事件。让我们想象一个场景，我们正在编写一个第三方库，处理从图片库中添加和删除项目。当我们的库被集成到一个更大的应用中时，我们需要提供一种简单的方法来通知任何侦听器我们的库添加或删除了一个项目。在这种情况下，我们的库将包装图片库，这样我们只需通过触发祖先元素可以观察到的事件，就可以发出删除或添加的信号。这里没有合适的标准化 DOM 事件，所以我们需要创建自己的事件，一个自定义事件。与删除图像相关联的自定义事件将被恰当地命名为“image-removed ”,并且需要包含被删除图像的 ID。

### jQuery 自定义事件

让我们首先使用 jQuery 触发这个事件。我们假设我们已经有了一个由库控制的元素的句柄。我们的事件将由以下特定元素触发:

```js
// Triggers a custom "image-removed" element,
// which bubbles up to ancestor elements.
$libraryElement.trigger('image-removed', {id: 1});
```

这看起来与用于触发原生 DOM 事件的代码相同，而且确实如此。jQuery 有一个简单、优雅和一致的 API 来触发所有类型的事件。但是这里有一个问题——在我们的 jQuery 库之外监听这个事件的代码也必须使用 jQuery 来观察这个事件。这是 jQuery 自定义事件系统的一个限制。如果我们的库的用户正在使用其他库，或者即使用户不想在这个库之外使用 jQuery，这也没有什么关系。也许我们的用户不清楚必须使用 jQuery 来监听这个事件。他们被迫只依靠 jQuery 和 jQuery 来接受来自我们库的消息。

### 使用 Web API 触发自定义事件

用 web API 触发定制事件就像触发本地 DOM 事件一样。这里的区别在于创建自定义事件，尽管过程和 API 仍然非常相似。

```js
var event = new CustomEvent('image-removed', {
  bubbles: true,
  detail: {id: 1}
});
libraryElement.dispatchEvent(event);
```

在这里，我们可以轻松地创建自定义事件，触发它，并确保它冒泡到祖先元素。因此，我们的“图像移除”事件在我们的图书馆之外是可观察到的。我们还在事件有效负载的`detail`属性中传递了图像 ID。稍后将详细介绍如何访问这些数据。但这里有一个问题:这在任何版本的 Internet Explorer 中都不适用。不幸的是，正如我在上一节提到的，Explorer 不支持`Event`构造函数。因此，我们必须退回到以下跨浏览器支持方法:

```js
var event = document.createEvent('CustomEvent');
event.initCustomEvent('image-removed', false, true, {id: 1});
libraryElement.dispatchEvent(event);
```

我们必须创建一个“客户事件”，而不是创建一个“事件”，正如我们在前面的部分中尝试在 Internet Explorer 中触发本机 DOM 事件时所做的那样这公开了一个在`CustomEvent`接口上定义的`initCustomEvent()`方法。这个特殊的方法允许我们将定制数据和这个事件一起传递，比如我们的图像 ID。

前面的代码目前(截至 2016 年年中)在所有现代浏览器中都能工作，但是一旦`CustomEvent`构造函数在所有浏览器中得到支持，这种情况可能会改变。它可能会从任何未来的浏览器版本中删除。为了使我们的代码经得起未来的考验，并且仍然确保它在 Internet Explorer 中工作，我们需要检查`CustomEvent`构造函数的存在，就像我们在上一节中对`Event`构造函数所做的那样:

```js
var event;

// If the `CustomEvent` constructor function is not supported,
// fall back to `createEvent` method.
if (typeof CustomEvent === 'function') {
  event = new CustomEvent('image-removed', {
    bubbles: true,
    detail: {id: 1}
  });
}
else {
    event = document.createEvent('CustomEvent');
    event.initCustomEvent('image-removed', false, true, {
      id: 1
    });
}

libraryElement.dispatchEvent(event);
```

在 Internet Explorer 逐渐过时，微软 Edge 取而代之之后，你可以独占使用`CustomEvent`构造函数，前面的代码将不再需要。

## 监听(和不监听)事件通知

触发事件是在 DOM 中传递消息的一个重要部分，但是这些事件通过相应的侦听器提供了更多的价值。在这一节中，我将介绍如何处理 DOM 和定制事件。您可能已经熟悉了用 jQuery 注册事件观察器的过程，但是我将首先演示这是如何完成的，这样当完全依赖于 web API 时，区别就很明显了。

当用户改变页面视图时，resize 事件处理程序对于调整复杂的应用可能很重要。当用户调整浏览器大小时，这个“resize”事件在`window`上被触发，它将为我们提供一个演示注册和注销事件监听器的好方法。

### jQuery 事件处理程序

jQuery 的`on` API 方法提供了观察元素上触发的 DOM 和定制事件所需的一切:

```js
$(window).on('resize', function() {
  // react to new window size
});
```

如果在将来的某个时候，我们不再关心窗口的大小，我们可以使用 jQuery 的适当命名的`off`处理程序来删除这个处理程序，但是这比添加一个新的侦听器要简单得多。我们有两个选择:

1.  移除所有调整事件监听器(简单)。
2.  只移除我们的 resize 事件监听器(有点难)。

让我们先来看看选项 1:

```js
// remove all resize listeners - usually a bad idea
$(window).off('resize');
```
```

第一个选项非常简单，但是我们冒着给页面上仍然依赖窗口大小调整事件的其他代码带来问题的风险。换句话说，选项 1 通常是一个糟糕的选择。这就给我们留下了选项 2，它要求我们存储一个对处理函数的引用，并将其提供给 jQuery，这样它就可以只解除对侦听器的绑定。因此，我们需要重写之前的事件侦听器调用，以便以后可以轻松地注销我们的侦听器:

```js
var resizeHandler = function() {
    // react to new window size
};

$(window).on('resize', resizeHandler);

// ...later

// remove only our resize handler

$(window).off('resize', resizeHandler);
```

将一个事件侦听器绑定到一个特定的元素，然后在以后不再需要它时移除它，这通常就足够了，但是我们可能会遇到这样的情况，一个事件处理程序只需要一次。在第一次执行之后，它可以而且应该被删除。也许我们有一个元素，一旦被点击，就会以这样一种方式改变状态，以至于后续的点击是不谨慎的。jQuery 为这种情况提供了一个`one` API 方法:

```js
$(someElement).one('click', function() {
  // handle click event
});
```

执行附加的处理函数后，将不再观察到 click 事件。

### 使用 Web API 观察事件

自古以来(几乎如此)，有两种简单的方法可以将事件处理程序附加到特定的 DOM 元素，这两种方法都可以被认为是“内联的”第一种，如清单 10-6 所示，包括将事件处理函数作为元素的属性值包含在文档标记中:

```html
<button onclick="handleButtonClick()">click me</button>
```

Listing 10-6. Inline Event Handler: Web API, All Browsers

这种方法有几个问题。首先，它需要一个全局`handleButtonClick()`函数。如果您有许多按钮或其他元素需要特定的点击处理函数，您将得到一个混乱的全局名称空间。应该始终限制全局变量和函数，以防止冲突和对内部逻辑的不受控制的访问。因此，这种类型的内联事件处理程序是朝着错误方向迈出的一步。

第二个不好的原因是:它需要在同一个文件中混合 JavaScript 和 HTML。一般来说，这是不鼓励的，因为它违背了关注点分离的原则。也就是说，内容属于 HTML 文件，行为属于 JavaScript 文件。这隔离了代码，从而降低了更改的风险，并且缓存得到了改进，因为对 JavaScript 的更改不会使标记文件无效，反之亦然。

注册同一个 click 事件的另一种方法需要将一个处理函数附加到元素的相应事件属性:

```js
buttonEl.onclick = function() {
  // handle button click
};
```

虽然这种方法比基于 HTML 的事件处理程序稍好，但由于我们没有被强制绑定到全局函数，所以它仍然不是最佳的解决方案。不能为同一元素上的同一事件指定基于属性的事件处理程序和元素属性处理程序。最后指定的处理程序将有效地移除给定事件类型的元素上的任何其他内联事件处理程序。事实上，对于给定元素上的给定事件，只能指定一个 total inline 事件处理程序。对于现代 web 应用来说，这可能是一个大问题，因为在同一个页面上存在多个不协调的模块是很常见的。也许不止一个模块需要将同一类型的事件处理程序附加到同一元素上。对于内联事件处理程序，这是不可能的。

从 Internet Explorer 9 开始，`EventTarget`接口上就有了一个`addEventListener()`方法。所有的`Element`对象都实现了这个接口，就像`Window`(在其他 DOM 对象中)一样。`EventTarget`接口首先出现在 W3C DOM Level 2 Events 规范中， <sup>12</sup> 和`addEventListener()`方法是这个接口初始版本的一部分。使用这种方法可以注册自定义和 DOM 事件，语法与 jQuery 的`on()`方法非常相似。继续按钮示例:

```js
buttonEl.addEventListener('click', function() {
  // handle button click
});
```

这个解决方案没有任何困扰内联事件处理程序的问题。不需要绑定到全局函数。您可以将任意数量的不同点击处理程序附加到这个按钮元素上。处理程序是纯 JavaScript 附带的，所以它可能只存在于 JavaScript 文件中。在上一节中，我提醒过您如何用 jQuery 将“resize”事件绑定到`window`。使用现代 web API 的相同处理程序如下所示:

```js
window.addEventListener('resize', function() {
  // react to new window size
});
```

这看起来很像我们用 jQuery 绑定到同一个事件的例子，除了一个更长的事件绑定方法(`on()`对`addEventListener()`)。您可能很高兴知道，如果我们在某个时候需要解绑处理程序，有一个适当命名的 web API 方法可以解绑我们的处理程序。`EventTarget`接口还定义了一个`removeEventListener()`方法。`removeEventListener()`方法与 jQuery 的`off`有一个显著的不同:没有办法从特定元素中移除给定类型的所有事件侦听器。也许这是一件好事。因此，为了删除我们的`window`“resize”处理程序，我们必须像这样构造我们的代码:

```js
var resizeHandler = function() {
    // react to new window size
};

window.addEventListener('resize', resizeHandler);

// ...later

// remove only our resize handler

window.removeEventListener('resize', resizeHandler);
```

还记得我们用 jQuery 的`one` API 方法创建的一次性点击处理程序吗？web API 中存在类似的东西吗？好消息:是的！坏消息:这是一个相当新的添加(添加到 WHATWG 的 DOM live standard(https://DOM . spec . WHATWG . org/# interface-event target)中)。截至 2016 年年中，只有 Firefox 提供支持，但这是一个令人兴奋的功能:

```js
someElement.addEventListener('click', function(event) {
   // handle click event
}, { once: true });
```

为了获得更好的跨浏览器支持，特别是因为没有任何优雅的方式来以编程方式确定对侦听器选项的支持，请改用以下方式:

```js
var clickHandler = function() {
  // handle click event

  // ...then unregister handler
  someElement.removeEventListener('click', clickHandler);
};
someElement.addEventListener('click', clickHandler);
```

在附加的 handler 函数被执行后，click 事件将不再被观察到，就像 jQuery 的`one()`方法一样。有更好的方法来解决这个问题，但是这个解决方案只利用了你在本书中学到的知识。在完成本书之后，尤其是在阅读了 JavaScript 工具之后，您可能会发现一种更优雅的方法。

## 控制事件传播

在前几节中，我已经向您展示了如何触发和观察事件，但是有时您需要做的不仅仅是创建或监听事件。有时，您需要影响冒泡/捕获阶段，或者甚至将数据附加到事件上，以便让后续的侦听器可以使用它。

作为一个虚构的例子(但在一个由不了解 web 的项目经理操纵的非常扭曲的 web 应用中可能是现实的)，假设您被要求阻止用户选择整个页面上的任何文本或图像。你怎么能做到这一点？也许通过某种方式干扰一些鼠标事件。但是哪一个事件，如何发生？也许要集中精力的事件是“点击”。如果这是你的第一个猜测，你很接近，但不太正确。

根据 W3C DOM Level 3 Events 规范，“mousedown”事件 <sup>13</sup> 启动拖动或文本选择操作作为其默认动作。因此，我们必须防止“鼠标按下”事件的默认动作。我们可以通过简单地在`window`上注册一个“mousedown”事件监听器，并调用`Event`对象上的`preventDefault()`方法来防止使用 jQuery 或纯 web API 在整个页面上选择/拖动文本和图像，一旦我们的处理程序被执行，这个对象就会被传递给我们的处理程序:

```js
1  $(window).on('mousedown', function(event) {
2    event.preventDefault();
3  });
4
5  // ...or...
6
7  $(window).mousedown(function(event) {
8    event.preventDefault();
9  });
```

防止默认事件操作- web API -现代浏览器

```js
1  window.addEventListener('mousedown', function(event) {
2    event.preventDefault();
3  });
```

jQuery 方法与仅依赖于本地 web API 的方法几乎相同。无论哪种方式，我们都满足了要求:不能在页面上选择或拖动文本或图像。

这可能是开始讨论`Event`对象的好时机。之前，当 jQuery 或浏览器执行一个`Event`实例时，它被传递给我们的事件处理函数。W3C DOM4 规范中定义了本地`Event`接口。 <sup>14</sup> 当创建自定义或本地 DOM 事件时，浏览器会创建一个`Event`实例，并在捕获和冒泡阶段将其传递给每个注册的侦听器。

传递给每个侦听器的事件对象包含许多属性，例如描述相关事件的属性，例如:

*   事件类型(单击、鼠标按下、焦点)
*   创建事件的元素
*   当前事件阶段(捕获或冒泡)
*   处于冒泡或捕获阶段的当前元素

还有其他类似的属性，但该列表代表了更值得注意的属性的一个很好的样本。除了描述事件的属性之外，还有许多允许控制事件的方法。一个这样的方法是`preventDefault()`，正如我刚才演示的。但是还有其他的，我很快就会谈到。

jQuery 有自己版本的`Event`接口(当然)。 <sup>15</sup> 根据 jQuery 的文档，他们的事件对象“根据 W3C 标准对事件对象进行规范化”这对古代的浏览器可能很有用。但是对于现代浏览器来说，就不是这样了。在很大程度上，除了一些属性和方法之外，这两个接口非常相似。

接下来的两个示例演示了如何防止特定事件到达其他已注册的事件处理程序。为了防止单击事件到达后续 DOM 节点上的任何事件处理程序，只需在传递的`Event`对象上调用`stopPropagation()`。该方法存在于 jQuery `Event`接口和标准化 web API `Event`接口中:

```js
1  $someElement.click(function(event) {
2      event.stopPropagation();
3  });
4
5  // ...or...
6
7  $someElement.on('click', function(event) {
8      event.stopPropagation();
9  });
```

使用 jQuery，您可以用`stopPropagation()`阻止事件冒泡，但是您不能在捕获阶段阻止事件，除非您遵从 web API，如清单 10-7 所示。

```js
1  // stop propagation during capturing phase
2
3  someElement.addEventListener('click', function(event) {
4      event.stopPropagation();
5  }, true);
6
7  // stop propagation during bubbling phase
8
9  someElement.addEventListener('click', function(event) {
10      event.stopPropagation();
11  });
```

Listing 10-7.Stop a Click Event from Propagating: Web API, Modern Browsers

web API 能够在捕获或冒泡阶段停止事件传播。但是`stopPropagation()`不会阻止事件到达同一元素上的任何后续侦听器。对于这个任务，`stopImmediatePropagation()`事件方法是可用的，它阻止事件到达任何进一步的处理程序，不管它们是在当前 DOM 节点还是后续节点上注册的。同样，jQuery(清单 10-8 )和 web API(清单 10-9 )共享相同的方法名，但是 jQuery 一如既往地被限制在冒泡阶段。

```js
1  $someElement.on('click', function(event) {
2      event.stopImmediatePropagation();
3  });
```

Listing 10-8.Stop a Click Event from Reaching Any Other Handlers: jQuery

```js
1  someElement.addEventListener('click', function(event) {
2      event.stopImmediatePropagation();
3  });
```

Listing 10-9.Stop a Click Event from Reaching Any Other Handlers: Web API, Modern Browsers

请注意，jQuery 和 web API 都提供了一种快捷方式来阻止事件的默认操作，并阻止事件到达后续 DOM 节点上的处理程序。通过在事件处理程序中返回`false`，可以有效地调用`event.preventDefault()`和`event.stopPropagation()`。

## 将数据传递给事件处理程序

有时，与事件相关的标准数据是不够的。事件处理程序可能需要关于它们正在处理的事件的更具体的信息。还记得我前面详述的“uploadError”自定义事件吗？这是从嵌入在页面上的库中触发的，而“uploadError”事件的存在是为了向库外的侦听器提供有关文件上传失败的信息。假设我们使用的文件上传库附加到一个容器元素，我们的应用包装这个容器元素并注册一个“uploadError”事件处理程序。当一个特定的文件上传失败时，这个事件被触发，我们的处理程序向用户显示一条信息性消息。为了定制此消息，我们需要失败文件的名称。上传库可以将文件名传递给我们在`Event`对象中的处理程序。

首先，让我们回顾一下如何使用 jQuery 将数据传递给事件处理程序:

```js
1  // send the failed filename w/ an error event
2
3  $uploaderElement.trigger('uploadError', {
4    filename: 'picture.jpeg'
5  });
6
7  // ...and this is a listener for the event
8
9  $uploaderParent.on('uploadError', function(event, data) {
10    showAlert('Failed to upload ' + data.filename);
11  });
```

jQuery 通过传递给处理程序的第二个参数使传递给`trigger()`函数的对象对任何事件监听器都可用。这样，我们可以访问传递的对象的任何属性。

为了用 web API 达到同样的结果，我们将利用`CustomElement`及其内置的处理数据的能力:

```js
 1  // send the failed filename w/ an error event
 2
 3  var event = new CustomEvent('uploadError', {
 4    bubbles: true,
 5    detail: {filename: 'picture.jpeg'}
 6  });
 7  uploaderElement.dispatchEvent(event);
 8
 9  // ...and this is a listener for the event
10
11  uploaderParent.addEventListener('uploadError', function(event) {
12    showAlert('Failed to upload ' + event.detail.filename);
13  });
```

这不像 jQuery 解决方案那样简洁，但至少在除 IE 之外的所有现代浏览器中是有效的。对于更跨浏览器的解决方案，您可以依赖旧的自定义事件 API，如前所述。在下面的演示中，我将只关注旧的 API，但是我鼓励您阅读前面提到的一种更经得起未来考验的创建`CustomEvent`实例的方法:

```js
// send the failed filename w/ an error event
var event = document.createEvent('CustomEvent');
event.initCustomEvent('uploadError', true, true, {
  filename: 'picture.jpeg'
});
uploaderElement.dispatchEvent(event);

// ...and this is a listener for the event
uploaderParent.addEventListener('uploadError', function(event) {
  showAlert('Failed to upload ' + event.detail.filename);
});
```

在这两种情况下，附加到`CustomEvent`的数据都可以通过标准化的`detail`属性提供给我们的侦听器。 <sup>16</sup> 通过`CustomEvent`构造函数，在创建新实例时传递的对象的`detail`属性上提供该数据。这个对象上的`detail`属性与我们的侦听器可用的`CustomEvent`对象上的`detail`属性相匹配，这很好而且一致。当使用旧的事件创建 API 设置我们的“uploadError”事件时，我们的侦听器仍然可以访问这个相同的`detail`属性，但是它被隐藏在传递给`initCustomEvent()`的大量参数中。根据我的经验，任何超过两个参数的东西都是令人困惑和不直观的。这并不是一个不常见的偏好，这可以解释为什么更现代的`CustomEvent`构造函数只要求两个参数，第二个参数是一个提供所有定制配置和数据的对象。

## 事件委托:功能强大且未被充分利用

有很多次，我都在回避一个非常重要的话题:事件委派。简而言之，事件委托涉及将单个事件处理程序附加到顶级元素，目的是处理从后代元素冒泡出来的事件。此顶级元素中的事件处理程序逻辑可能包含基于事件目标元素(首先接收事件的元素)而不同的代码路径。但是为什么要这样做呢？为什么不直接将特定的事件处理程序附加到适当的元素上呢？

已经讨论得令人生厌的一个原因是委托事件处理程序的潜在性能优势。通过绑定单个事件处理程序来节省 CPU 周期，该处理程序负责监视许多后代元素上的事件，而不是查询每个元素并将专用的处理程序函数直接附加到每个元素。这个理论很有道理，当然也是真的。但是，从 CPU 周期的角度来看，这里真正节省了多少时间呢？我想这个问题的答案是:视情况而定。首先，这取决于您打算监控多少个元素。

很难想象一个常见的场景，其中委托事件处理既是可取的，又对性能有害。这种做法已经流行起来，部分是因为预期的性能原因，也是因为能够将事件处理代码集中到一个特定的根元素，而不是分散到整个 DOM。以 React 为例。React 是一个 JavaScript 库，专门关注典型模型视图控制器 web 应用的“视图”部分。在事件处理方面，React 实现了一个有趣的抽象: <sup>17</sup>

*   React 实际上并不将事件处理程序附加到节点本身。当 React 启动时，它开始使用单个事件监听器监听顶层的所有事件。

换句话说，附加到带有 React 的元素的所有事件处理程序都被提升为公共父元素上的单个委托事件处理程序。也许您仍然看不到适合委托事件处理程序的实例。在本节的其余部分，我将重点关注一个简单的例子，它展示了事件委托的强大功能。

假设您有一个充满列表项的列表，每个列表项都有一个从列表中删除项的按钮。您可以为每个列表项的按钮附加一个单击处理程序。但是，循环遍历所有按钮元素并为每个元素附加完全相同的点击处理函数，这难道不是一种错误的方法吗？你可能会认为这不是不合理的，甚至很容易做到。但是，如果在初始页面加载之后，新的项目可以动态地添加到这个列表中呢？现在，在添加新的列表项后，给每个新的列表项附加一个新的事件处理程序变得不那么吸引人了。

这里的最佳解决方案是使用事件委托。换句话说，将一个单击处理程序附加到列表元素。当单击列表项元素中的任何删除按钮时，事件将冒泡到列表元素。此时，您的一个事件处理程序将被触发，通过检查事件对象，您可以很容易地确定哪个列表项被单击，并通过删除关联的列表项做出适当的响应。在这一节中，我们使用一些文本来使我们的删除按钮更容易访问，以及关闭/删除 Ionicons 网站 <sup>18</sup> 中的图标来增强我们按钮的外观。

此类列表的 HTML 可能如下所示:

```html
<link href="http://code.ionicframework.com/ionicons/2.0.1/css/ionicons.min.css"
      rel="stylesheet">
<ul id="cars-list">
    <li>Honda
      <button>
        <span>delete</span>
        <span class="ion-close-circled"></span>
      </button>
    </li>
    <li>Toyota
      <button>
        <span>delete</span>
        <span class="ion-close-circled"></span>
      </button>
    </li>
    <li>Kia
      <button>
        <span>delete</span>
        <span class="ion-close-circled"></span>
      </button>
    </li>
    <li>Ford
      <button>
        <span>delete</span>
        <span class="ion-close-circled"></span>
      </button>
    </li>
</ul>
```

使用 jQuery，我们可以使用`click`别名将一个点击处理程序附加到`<ul>`上，并通过检查事件对象来删除适当的汽车列表项:

```js
$('#cars-list').on('click', 'button', function() {
    $(this).closest('li').remove();
});
```

但是等等，我们根本不需要检查事件对象！jQuery 通过将事件处理函数的上下文(`this`)设置为 click 元素目标，提供了一个很好的特性。注意，这个点击事件可能指向“delete”span 元素或“x”图标，这取决于用户选择了这些元素中的哪一个。无论哪种情况，我们只对点击`<button>`或其子节点感兴趣。jQuery 确保我们的事件处理程序只有在这种情况下才会被调用，此时我们可以使用 jQuery 的`closest()`方法找到关联的`<li>`并将其从 DOM 中移除，如清单 10-10 所示。

```js
document.querySelector('#cars-list')
  .addEventListener('click', function(event) {
    if (event.target.closest('BUTTON')) {
      var li = event.target.closest('LI');
      li.parentElement.removeChild(li);
    }
  });
```

**Listing 10-10. Delegated Event Handling**

: Web API, All Modern Browsers (with closest Shim)

上面的纯 web API 解决方案比 jQuery 的 API 要罗嗦一点(好吧，罗嗦很多)。但是它展示了如何在没有 jQuery 的情况下完成一些常见的目标:

1.  将 click 事件处理程序附加到元素。

2.  检查一个`Event`对象，关注仅由我们的`<button>`元素之一触发的事件。

3.  移除与点击的删除按钮相关联的`<li>`。

我们在这里利用`Element.closest`很容易地找到父`<li>`并确定事件目标的父是否确实是一个`<button>`，所有这些都不需要明确处理事件目标可能在`<button>`或`<li>`之下的多个层次的事实。由于 Internet Explorer、Microsoft Edge(至少从版本 13 开始)或 iOS Safari 和 Android 的旧版本不支持`Element.closest`，如果您需要可靠的跨浏览器支持，您将需要使用第四章中演示的垫片。

与 jQuery 相比，这可能看起来有点不雅，这可能确实是真的。但是请记住，这本书的使命不一定是强迫你避开 jQuery 或任何其他库，而是向你展示如何在没有第三方依赖的帮助下自己解决同样的问题。从这些练习和演示中获得的知识将通过提供对 web API 的洞察力来增强您作为 web 开发人员的能力，并允许您在决定您的项目是否将受益于一些外部帮助时做出更好的决策。也许你会选择引入小而集中的填充(比如前面演示的`Element.closest` polyfill ),而不是依赖 jQuery 这样的大型库。

## 处理和触发键盘事件

如您所料，键盘事件是当用户按下键盘上的一个键时浏览器触发的本地 DOM 事件。就像所有其他事件一样，键盘事件会经历捕获和冒泡两个阶段。目标元素是按下键时聚焦的元素。你可能想知道为什么我专门为键盘事件开辟了一个特殊的部分。很快您就会看到，键事件与前面讨论的其他 DOM 和定制事件有些不同。另外，键盘事件比其他 DOM 事件更难处理。

这主要是由于最容易被误解的多键盘事件类型，以及用于标识不同浏览器支持的按键的令人困惑的事件属性阵列。不要担心——在本节之后，您将对键盘事件有一个相当好的理解。您将完全理解何时使用三种类型的键盘事件，如何识别按下的键，甚至如何将这些知识用于解决实际问题。

### 三种类型的键盘事件

键盘上的每个键都不是独立的事件类型。相反，键盘触发的动作被附加到三种可能的键盘特定事件类型之一:

1.  击键

2.  好好享受吧

3.  键击器

在按下的键被释放之前，浏览器触发“keydown”事件。如果该键被按住，它可能会重复触发，并且对于键盘上的任何键(甚至 Shift/Ctrl/Command/other)都会触发。虽然有些键在被按住时不会触发多个“keydown”事件，例如 Shift/Command/Option/Function。jQuery 在其 API 中提供了一个`keydown`别名来处理这些事件:

```js
$(document).keydown(function(event) {
  // do something with this event
});
```

同样的事件可以在没有 jQuery 的情况下处理(对于 web API 和现代浏览器):

```js
document.addEventListener('keydown', function(event) {
  // do something with this event
});
```

在按下位置的一个键(任何键)被释放后，浏览器触发一个“keyup”事件。处理该事件的逻辑与“keydown”相同，只需在刚才给出的代码示例中用“keyup”替换“keydown”即可。事实上,“keypress”事件也是如此，它是最终的键盘事件类型。“keypress”事件与“keydown”非常相似，当按下的键处于按下位置时，也会触发该事件。唯一的区别是“按键”事件只为可打印字符触发。例如，按下“a”、“Enter”或“1”键将触发“按键”事件。相反，“Shift”、“Command”和箭头键不会导致“keypress”事件。

### 识别按下的按键

假设我们正在构建一个模态对话框。如果我们对话框的用户按下“Esc”键，我们将关闭对话框。为了实现这一点，我们需要做几件事:

1.  侦听文档上的“keydown”事件。

2.  确定“keydown”事件是否对应于“Esc”键。

3.  如果“keydown”事件是按“Esc”的结果，则关闭模式对话框。

如果我们使用 jQuery，我们的代码看起来会像这样:

```js
$(document).keydown(function(event) {
  if (event.which === 27) {
    // close the dialog...
  }
});
```

数字 27 对应于 ESC 键的键码。 <sup>19</sup> 我们可以在没有 jQuery 的情况下使用相同的关键代码(用于 web API 和现代浏览器),方法是查看我们的处理程序接收到的`KeyboardEvent`上的`which`属性:

```js
document.addEventListener('keydown', function(event) {
  if (event.which === 27) {
    // close the dialog...
  }
});
```

但是 web API 在这方面开始超越 jQuery。W3C 维护的 UI 事件规范 <sup>20</sup> 定义了一个关于`KeyboardEvent` : `key`的新属性。 <sup>21</sup> 当一个键被按下时，`KeyboardEvent`(在支持的浏览器中)将包含一个`key`属性，其值对应于被按下的确切键(对于可打印字符)或描述被按下的键的标准化字符串(对于不可打印字符)。例如，如果按下“a”键，相应的`KeyboardEvent`上的`key`属性将包含值“a”。在我们的例子中，Esc 键被表示为字符串“Escape”。这个值以及其他不可打印字符的`key`值在 DOM Level 3 Events 规范中定义， <sup>22</sup> 也由 W3C 维护。如果我们能够使用这个`key`属性，我们的代码将如清单 10-11 所示。

```js
document.addEventListener('keydown', function(event) {
  if (event.key === 'Escape') {
    // close the dialog...
  }
});
```

Listing 10-11.Closing a Modal Dialog on Esc: Web API, All Modern Browsers Except Safari

目前，Safari 是唯一不支持这种`KeyboardEvent`属性的现代浏览器。随着 WebKit 引擎的发展，这种情况可能会改变。与此同时，在 Safari 更新之前，您可能会考虑继续使用`which`属性。

### 用 Web API 制作可访问的图像转盘键盘

掌握键盘事件的一个重要好处是:可访问性。可访问的 web 应用是那些具有不同需求的人可以容易地使用的应用。也许最常见的可访问性考虑包括确保那些不能使用定点设备的人能够完全有效地导航 web 应用。在某些情况下，这需要监听键盘事件并做出适当的响应。

假设您正在构建一个图像轮播库。图像 URL 的数组被传递到 carousel，第一个图像呈现在全屏模式对话框中，用户可以通过单击当前图像任一侧的按钮来移动到下一个或上一个图像。使用键盘在图像中循环成为可能允许那些不能使用定点设备的人使用转盘。它还为那些不想使用鼠标或触控板的人增加了便利。

为了简单起见，假设我们的图片库 HTML 模板如下所示:

```html
<div class="image-gallery">
  <button class="previous" type="button">Previous</button>
  <img>
  <button class="next" type="button">Next</button>
</div>
```

当按钮被点击时，JavaScript 循环显示图像，如下所示(适用于现代浏览器):

```markdown
## 确定某物何时装载

作为一名 web 开发人员，您可能会在某个时候想到以下问题:

*   什么时候页面上的所有元素都完全加载并使用应用的样式呈现？

*   什么时候所有的静态标记都放在页面上了？

*   页面上的特定元素何时被完全加载？什么时候元素加载失败？

所有这些问题的答案都在浏览器的本地事件系统中。W3C UI Events 规范中定义的“加载”事件， <sup>23</sup> 允许我们确定元素或页面何时被加载。还有一些其他的相关事件，比如“DOMContentLoaded”和“beforeunload”。我将在本节中讨论这两个问题。

### 什么时候页面上的所有元素都完全加载并使用应用的样式呈现？

为了回答这个特殊的问题，我们可以依靠由`window`对象触发的“load”事件。此事件将在以下时间后触发:

1.  所有标记都已放置在页面上。

2.  所有样式表都已加载。

3.  所有的`<img>`元素都已加载。

4.  所有的`<iframe>`元素都已完全加载。

jQuery 为“load”事件提供了一个别名，类似于许多其他 DOM 事件:

```js
$(window).load(function() {
  // page is fully rendered
});
```

但是您可以(也应该)使用通用的 `on()` 方法，并传入事件的名称——“load”——特别是因为 `load()` 别名已被弃用，并在 jQuery 3.0 中被删除。下面是同一个侦听器，但没有不推荐使用的别名:

```js
$(window).on('load', function() {
  // page is fully rendered
});
```

web API 解决方案看起来几乎与前面的 jQuery 代码一模一样。我们正在使用所有现代浏览器都可用的 `addEventListener()`，并传递事件的名称，然后在页面加载后调用一个回调函数:

```js
window.addEventListener('load', function() {
  // page is fully rendered
});
```

但是我们为什么要关心这个事件呢？为什么知道页面何时完全加载很重要？对 `load` 事件最常见的理解是，应该使用它来确定何时执行 DOM 操作是安全的。这在技术上是正确的，但是等待“load”事件可能是不必要的。在操作文档之前，您真的需要确保所有的图像、样式表和 iframes 都已经加载了吗？可能不会。

### 什么时候所有的静态标记都放在页面上了？

这里我们可以问的另一个问题是:我可以安全地操作 DOM 的最早时间点是什么时候？这个问题的答案和这个标题中的问题是一样的:等待浏览器触发“DOMContentLoaded”事件。此事件在所有标记都放置在页面上后触发，这意味着它通常比“加载”早得多。

jQuery 提供了一个“就绪”函数，它反映了本机“DOMContentLoaded”的行为。但是在幕后，它在现代浏览器中委托给“DOMContentLoaded”本身。下面是您确定页面何时可以与 jQuery 交互的方法:

```js
$(document).ready(function() {
  // markup is on the page
});
```

你甚至可能熟悉速记版本:

```js
$(function() {
  // markup is on the page
});
```

因为 jQuery 只是利用现代浏览器中浏览器的本地“DOMContentLoaded”事件来提供它的 `ready` API 方法，所以我们可以使用“DOMContentLoaded”和 `addEventListener()` 来构建我们自己的 `ready`:

```js
document.addEventListener('DOMContentLoaded', function() {
  // markup is on the page
});
```

请注意，您可能希望确保将注册“DOMContentLoaded”事件处理程序的脚本放在任何样式表 `<link>` 标记之前，因为加载这些样式表会阻止任何脚本执行，并延长“DOMContentLoaded”事件，直到定义的样式表完全加载完毕。

### 页面上的特定元素何时被完全加载？什么时候加载失败了？

除了 `window`，加载事件还与许多元素相关联，例如 `<img>`、`<link>` 和 `<script>`。这个事件在 `window` 之外最常见的用途是确定特定图像何时被加载。适当命名的“错误”事件用于表示加载图像失败(例如，`<link>` 或 `<script>`)。
```

正如您所料，jQuery 的 API 中有“load”和“error”事件的别名，但这两个别名都被弃用，并在 jQuery 3.0 中从库中删除。因此，要确定 jQuery 是否加载了图像，我们只需依靠 `on()` 方法。我们的代码应该是这样的:

```js
 1  $('IMG').on('load', function() {
 2    // image has successfully loaded
 3  });
 4
 5  $('IMG').on('error', function() {
 6    // image has failed to load
 7  });
```

jQuery 中使用的事件名称和浏览器本地事件系统中使用的事件名称之间存在一对一的映射。正如您所料，jQuery 依赖浏览器的“load”和“error”事件来分别表示成功和失败。因此，通过向 `addEventListener()` 注册这些事件，可以在没有 jQuery 的情况下达到相同的目的:

```js
1  document.querySelector('IMG').addEventListener('load', function() {
2    // image has successfully loaded
3  });
4
5  document.querySelector('IMG').addEventListener('error', function() {
6    // image has failed to load
7  });
```

正如我们以前多次看到的，jQuery 和现代浏览器的 web API 之间的语法惊人地相似。

## 防止用户意外离开当前页面

把自己想象成一个用户(我们不可能总是开发者)。您正在填写一系列(长)表单域。完成表格需要十分钟，但你终于完成了。还有。。。然后。。。你。。。意外地。。。关闭。。。浏览器选项卡。你所有的工作都没了！将“填表”替换为“写文档”或“画图”不管情况如何，这是一个悲剧性的转折。作为一个开发者，你怎样才能把你的用户从这个错误中拯救出来？你能吗？你可以！

“beforeunload”事件在当前页面卸载之前在 `window` 上触发。通过观察此事件，您可以强制用户确认他们确实想要离开当前页面，或者关闭浏览器，或者重新加载页面。他们将看到一个确认对话框，如果他们选择取消，他们将安全地停留在当前页面。

在 jQuery-land 中，您可以使用 `on` API 方法观察这个事件，并在确认对话框中为用户返回一条消息:

```js
1  $(window).on('beforeunload', function() {
2    return 'Are you sure you want to unload the page?';
3  });
```

请注意，并非每个浏览器都会显示此特定消息。有些总是显示硬编码的消息，jQuery 对此无能为力。

web API 方法是相似的，但是我们必须处理在不同浏览器之间实现这个事件的一个小差别:

```js
1  window.addEventListener('beforeunload', function(event) {
2    var message = 'Are you sure you want to unload the page?';
3    event.returnValue = message;
4    return message;
5  });
```

一些浏览器接受处理函数的返回值作为显示给用户的文本，而另一些浏览器采用更非标准的方法，要求在事件的 `returnValue` 属性上设置该消息。尽管如此，这并不是一个可以跳过的铁环。无论哪种方式都很简单。

## 历史课:古代浏览器支持

在事件章节的最后一节，我描述了 jQuery 是 web 应用必需的库的时代。本节仅适用于古代浏览器。当普遍支持 Internet Explorer 8 时，web API 在某些情况下有点混乱。在处理浏览器的事件系统时尤其如此。在这一节中，我将讨论如何在古老的浏览器中管理、观察和触发事件。因为对古代浏览器的担心变得不那么重要了，所有这些都更像是一堂历史课，而不是教程。请在阅读本节时记住这一点，因为它并不打算成为超老式浏览器中事件处理的全面指南。

### 用于监听事件的 API 是非标准的

请看下面的代码片段，它注册了一个点击事件:

```js
1  someElement.attachEvent('onclick', function() {
2    // do something with the click event...
3  });
```

您会注意到这与现代浏览器方法之间的两个明显区别:

1.  我们依靠的是 `attachEvent` 而不是 `addEventListener`。
2.  点击事件名称包括前缀“on”。

方法 `attachEvent()`<sup>24</sup>是微软 ie 浏览器的专利。事实上，直到(包括)Internet Explorer 10，它仍然受到技术支持。`attachEvent()` 从未成为任何官方标准的一部分。除非你必须支持 IE8 或更高版本，否则完全避免使用 `attachEvent()`。W3C 标准化的 `addEventListener()` 为观察事件提供了更加优雅和全面的解决方案。

也许您想知道如何根据当前浏览器的功能以编程方式使用正确的事件处理方法。如果你是专门为现代浏览器开发应用，这不是一个问题。但是，如果出于某种原因，您必须使用 IE8(或更早版本)等古老的浏览器，您可以使用以下代码在任何浏览器中注册一个事件:

```js
 1  function registerHandler(target, type, callback) {
 2    var listenerMethod = target.addEventListener
 3          || target.attachEvent,
 4
 5        eventName = target.addEventListener
 6          ? type
 7          : 'on' + type;
 8
 9    listenerMethod(eventName, callback);
10  }
11
12  // example use
13  registerHandler(someElement, 'click', function() {
14    // do something with the click event...
15  });
```

而如果你想在一个古老的浏览器中移除一个事件处理程序，你必须使用 `detachEvent()` 而不是 `removeEventListener()`。`detachEvent()` 是另一种非标准的专有 web API 方法。如果您正在寻找跨浏览器删除事件侦听器的方法，请尝试以下方法:

```js
 1  function unregisterHandler(target, type, callback) {
 2    var removeMethod = target.removeEventListener
 3          || target.detachEvent,
 4
 5        eventName = target.removeEventListener
 6          ? type
 7          : 'on' + type;
 8
 9    removeMethod(eventName, callback);
10  }
11
12  // example use
13  unregisterHandler(someElement, 'click', someEventHandlerFunction);
```

### 表单字段更改事件是一个雷区

非常旧版本的 Internet Explorer 有一些严重的变更事件缺陷。下面是你可能遇到的两个大问题(如果你还没有遇到的话):

1.  旧版本 IE 中的更改事件不会冒泡。
2.  在旧版本的 IE 中，复选框和单选按钮可能根本不会触发更改事件。

请记住，在很长一段时间内将 jQuery 与 IE7 和 ie8 一起使用时，第二个问题也会重现。据我所知，jQuery 的当前版本确实很好地解决了这个问题。但是这又一次提醒我们，jQuery 并不是没有缺陷。

要解决变更事件问题，您必须将一个变更处理程序直接附加到您想要监视的任何表单域，因为事件委托是不可能的。为了解决复选框和单选按钮的难题，最好的办法可能是将单击处理程序直接附加到单选/复选框字段(或者将处理程序附加到父元素并利用事件委托)，而不要依赖于 change 事件的发生。

**Note**

通常，回车键会触发一个点击事件(例如在一个按钮上)。换句话说，点击事件不仅仅是由定点设备触发的。出于可访问性的原因，通过键盘激活一个元素也会触发一个点击事件。在复选框或单选按钮输入元素的情况下,“enter”键不会激活表单域。相反，需要“空格键”来激活复选框或单选按钮并触发单击事件。

### 事件对象也是非标准的

在老版本的浏览器中，`Event`对象实例的一些属性有些不同。例如，虽然现代浏览器中的事件目标可以通过检查`Event`实例的`target`属性来找到，但 IE8 和更早版本包含了该元素的不同属性:`srcElement`。跨浏览器事件处理函数的相关部分可能如下所示:

```js
function myEventHandler(event) {
  var target = event.target || event.srcElement
  // ...
}
```

在现代浏览器中，`event.target`将会是 truthy，它缩短了刚刚给出的条件求值。但是在 IE8 和更早的版本中，`Event`对象实例将不包含`target`属性，所以`target`变量将是`Event`上`srcElement`属性的值。

在控制事件方面，`stopPropagation()`方法在 IE8 和更早版本的`Event`对象实例上不可用。如果您想阻止事件冒泡，您必须在`Event`实例上设置非标准的`cancelBubble`属性。跨浏览器解决方案如下所示:

```js
function myEventHandler(event) {
  if (event.stopPropgation) {
    event.stopPropagation();
  }
  else {
    event.cancelBubble = true;
  }
}
```

IE8 和更老的版本也没有`stopImmediatePropagation()`方法。没有太多的方法可以解决这个限制。然而，我个人并不认为缺乏这种方法是一个大问题。使用`stopImmediatePropagation()`对我来说就像是一种代码味道，因为这个调用的行为完全依赖于多个事件处理程序附加到相关元素的顺序。

本章的要点是:在没有 jQuery 的现代浏览器中处理事件非常简单，但是如果您不幸支持 Internet Explorer 8 或更早版本，可以考虑使用这里演示的跨浏览器功能，或者引入一个可靠的事件库来满足更复杂的事件处理需求。

[^1]: [`www.w3.org/TR/DOM-Level-3-Events`](http://www.w3.org/TR/DOM-Level-3-Events)
[^2]: [`https://developer.mozilla.org/en-US/docs/Web/Events`](https://developer.mozilla.org/en-US/docs/Web/Events)
[^3]: [`www.w3.org/TR/uievents/#h-event-interfaces`](http://www.w3.org/TR/uievents/#h-event-interfaces)
[^4]: [`www.w3.org/TR/DOM-Level-2-Events/`](http://www.w3.org/TR/DOM-Level-2-Events/)
[^5]: [`https://signalvnoise.com/posts/3137-using-event-capturing-to-improve-basecamp-page-load-times`](https://signalvnoise.com/posts/3137-using-event-capturing-to-improve-basecamp-page-load-times)
[^6]: [`www.w3.org/TR/uievents/#event-type-focus`](http://www.w3.org/TR/uievents/#event-type-focus)
[^7]: [`www.w3.org/TR/uievents/#event-type-blur`](http://www.w3.org/TR/uievents/#event-type-blur)
[^8]: [`www.w3.org/TR/html5/dom.html#htmlelement`](http://www.w3.org/TR/html5/dom.html#htmlelement)
[^9]: [`www.w3.org/TR/html5/forms.html#the-form-element`](http://www.w3.org/TR/html5/forms.html#the-form-element)
[^10]: [`www.w3.org/TR/DOM-Level-2-Events/`](http://www.w3.org/TR/DOM-Level-2-Events/)
[^11]: [`www.w3.org/TR/DOM-Level-3-Events/#widl-DocumentEvent-createEvent`](http://www.w3.org/TR/DOM-Level-3-Events/#widl-DocumentEvent-createEvent)
[^12]: [`www.w3.org/TR/DOM-Level-2-Events/`](http://www.w3.org/TR/DOM-Level-2-Events/)
[^13]: [`www.w3.org/TR/DOM-Level-3-Events/#event-type-mousedown`](http://www.w3.org/TR/DOM-Level-3-Events/#event-type-mousedown)
[^14]: [`www.w3.org/TR/dom/#interface-event`](http://www.w3.org/TR/dom/#interface-event)
[^15]: [`https://api.jquery.com/category/events/event-object/`](https://api.jquery.com/category/events/event-object/)
[^16]: [`https://dom.spec.whatwg.org/#dom-customevent-detail`](https://dom.spec.whatwg.org/#dom-customevent-detail)
[^17]: [`https://facebook.github.io/react/docs/interactivity-and-dynamic-uis.html#under-the-hood-autobinding-and-event-delegation`](https://facebook.github.io/react/docs/interactivity-and-dynamic-uis.html#under-the-hood-autobinding-and-event-delegation)
[^18]: [`http://ionicons.com`](http://ionicons.com)
[^19]: [`https://lists.w3.org/Archives/Public/www-dom/2010JulSep/att-0182/keyCode-spec.html#fixed-virtual-key-codes`](https://lists.w3.org/Archives/Public/www-dom/2010JulSep/att-0182/keyCode-spec.html#fixed-virtual-key-codes)
[^20]: [`www.w3.org/TR/uievents/`](http://www.w3.org/TR/uievents/)
[^21]: [`www.w3.org/TR/uievents/#widl-KeyboardEvent-key`](http://www.w3.org/TR/uievents/#widl-KeyboardEvent-key)
[^22]: [`www.w3.org/TR/DOM-Level-3-Events-key/`](http://www.w3.org/TR/DOM-Level-3-Events-key/)
[^23]: [`www.w3.org/TR/uievents/#event-type-load`](http://www.w3.org/TR/uievents/#event-type-load)
[^24]: [`https://msdn.microsoft.com/en-us/library/ms536343(VS.85).aspx`](https://msdn.microsoft.com/en-us/library/ms536343(VS.85).aspx)