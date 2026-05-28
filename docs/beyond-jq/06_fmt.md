# 六、HTML 元素数据存储和检索

在第五章中，我在讨论 HTML 元素属性的三种类型时提到了数据属性。关于将任何类型的数据连接到文档元素的所有内容，请不要再看了。所有的细节都在这一章中，这一章也将建立在第五章的通用属性和元素属性上。在演示将重要的数据结构连接到标签的过程中，还将简要介绍 JavaScript 对象。

当你继续阅读这一章的时候，你会理解为什么将数据连接到你的文档元素既重要又潜在棘手。和往常一样，我将向您展示如何将数据附加到元素上，然后最初使用 jQuery 读回数据。但最重要的是，您将看到如何在没有 jQuery 的情况下完成所有这些工作。我还将解释 jQuery 如何利用 web API 和 JavaScript 来提供对元素数据的支持。

管理元素数据的未来令人兴奋。我将向您展示 web API 和 JavaScript 如何准备在不久的将来超越 jQuery 对所有浏览器的元素数据支持。这种“未来派”的原生支持已经可以在许多浏览器上使用。我一定会包含丰富的代码示例，详细说明如何在您的项目中利用这种内置的支持。

## 为什么要将数据附加到元素上？

尤其是在现代 web 应用中，确实需要将数据与页面上的元素联系起来。在这一节中，我们将探索将自定义数据附加到标记的常见原因，以及通常是如何在较高层次上完成的。您将会看到，有许多原因使您发现跟踪数据和元素是有用的。

### 跟踪状态

也许您正在为一个房地产经纪人维护一个页面，其中包含一个当前市场上的房产表。大概，您会希望将它们从最受欢迎到最不受欢迎进行排序，并且您可能希望能够通过直接在页面上拖放来调整这个顺序:

```js
 1  <table>
 2    <thead>
 3      <tr>
 4        <th>Address</th>
 5        <th>Price</th>
 6      </tr>
 7    </thead>
 8    <tbody>
 9      <tr>
10        <td>6911 Mangrove Ln Madison, WI</td>
11        <td>$10,000,000</td>
12      </tr>
13      <tr>
14        <td>1313 Mockingbird Ln Mockingbird Heights, CA</td>
15        <td>$100,000</td>
16      </tr>
17    </tbody>
18  </table>
```

在移动一行之后，或者甚至作为初始标记的一部分，您可能希望用表中的原始索引来注释每一行。这可能用于在不调用服务器的情况下恢复任何更改。这里最合适的是一个`data-`或自定义属性(分别为`data-original-idx`或`original-idx`)。

您可能还想跟踪元素的初始样式信息，如尺寸。如果您允许用户动态地调整元素的宽度和高度，您可能会希望有一种简单的方法来重置这些尺寸，以防用户改变主意。您可以在元素旁边存储初始维度，可能使用`data-`属性。

### 连接元件

看似不同的元素很可能需要相互了解。例如，两个元素，其中一个元素的可见性由另一个元素的可见性决定。换句话说，如果一个元素可见，另一个元素不可见。这些元素如何以这种方式共存？答:通过维护彼此的引用。

这个场景有许多可能的解决方案。一种是将每个元素的伙伴元素的 CSS 选择器字符串嵌入到一个`data-`或自定义属性中。假设这是合理的，并且有唯一的选择器可用，这可能是最佳选择。如果这是不可能的，那么您将需要维护一个`Node`对象的地图。借助 JavaScript 对象，这可以通过几种不同的方式来实现。稍后会详细介绍。

### 将模型直接存储在元素中

您在页面上有一个用户列表:

```js
1  <ul>
2    <li>jack</li>
3    <li>jill</li>
4    <li>jim</li>
5  </ul>
```

现在，您可能希望将一些公共属性与这些用户元素相关联，以供页面上的其他 JavaScript 组件使用。例如:用户的年龄、ID 和电子邮件地址。这可能最好指定为 JSON，并且可以通过一个`data-`或自定义属性直接附加到用户元素。您可能会发现，这样的解决方案不适合不重要的数据，比如 JavaScript objects/JSON。在这种情况下，在一个“普通”的 JavaScript 对象中为标识元素及其数据的惟一键配对更合适。你可以在本章的后面阅读更多关于这种方法的内容。

## 将数据与元素配对的常见陷阱

由于快速发展的 web 和 JavaScript 规范，将数据与元素配对变得越来越容易。别担心，我很快会谈到细节。但是即使有了这些进步，生活也不简单。如果这种新的权力没有被负责任地使用，仍然有可能出现麻烦。当然，在现代网络和 JavaScript 出现之前，生活要困难得多。将普通数据附加到元素上是使用原始方法完成的。存储复杂的数据，比如其他的`Node`可能会导致内存泄漏。本节涵盖了所有这些内容。

### 内存泄漏

当将两个(或更多)元素连接在一起时，本能反应是简单地将对其他元素的引用存储在某个公共 JavaScript 对象中。例如，考虑以下标记:

```js
1  <ul>
2    <li>Ford</li>
3    <li>Chevy</li>
4    <li>Mercedes</li>
5  </ul>
```

这些汽车类型中的每一种都会响应单击事件，当其中一辆汽车被单击时，被单击的汽车必须具有突出的样式，而所有其他汽车必须变得不那么突出。实现这一点的一种方法是将对所有元素的引用存储在一个 JavaScript 数组中，并在单击其中一个列表项时遍历数组中的所有元素。被单击的项目必须是红色的，而其他项目应该设置为默认颜色。我们的 JavaScript 可能看起来像这样:

```js
 1  var standOutOnClick = function(el) {
 2      el.onclick = function() {
 3        for (var i = 0; i < el.typeEls.length; i++) {
 4          var currentEl = el.typeEls[i];
 5          if (el === currentEl) {
 6            currentEl.style.color = 'red';
 7          }
 8          else {
 9            currentEl.style.color = '';
10          }
11        }
12      };
13    },
14    setupCarTypeEls = function() {
15      var carTypes = [],
16        carTypeEls = document.getElementsByTagName('LI');
17
18        for (var i = 0; i < carTypeEls.length; i++) {
19          var thisCarType = carTypeEls[i];
20          thisCarType.typeEls = carTypes;
21          carTypes.push(thisCarType);
22          standOutOnClick(thisCarType);
23        }
24    };
25
26  setupCarTypeEls();
```

Don’t use inline event handlers

在前面的例子中，我通过元素的`onclick`属性为元素分配了一个点击处理程序。这被称为内联事件处理程序，您应该避免这样做。因为我还没有涉及到事件，所以我采用了这种快捷方式来使代码示例尽可能简单，但是您不应该在代码中使用内联事件处理程序赋值。要了解更多关于如何在没有 jQuery 的情况下正确处理事件的信息，请看第十章。

Avoid inline style assignment

在前面的例子中，我通过改变元素的`style`属性的`color`值来改变`<li>`的颜色。我采用这种快捷方式是为了让示例尽可能简单，但是您应该在代码中尽量避免这种类型的样式赋值。正确的方法包括为每个元素删除或添加 CSS 类，并在样式表中为这些特定的类定义适当的样式/颜色。有关如何在没有 jQuery 的情况下正确操作元素 CSS 类的更多信息，请参见第五章。

尽管存在一个很大的隐藏问题，但上述代码可以在所有可用的浏览器中运行，包括 Internet Explorer 6。它演示了一个循环引用，涉及一个 DOM 对象(`<li>`元素的 JavaScript 表示)和一个“普通”JavaScript 对象(`carTypeEls`数组)。每个`<li>`引用`carTypeEls`数组，而数组又引用`<li>`元素。这是一个很好的例子，说明了 Internet Explorer 6 和 7 中存在的大量内存泄漏。这种泄漏非常严重，以至于即使在页面刷新之后，内存也可能无人认领。幸运的是，微软在 Internet Explorer 8 中修复了这个问题，但这展示了与 HTML 元素一起存储数据的一些早期挑战。

# 管理数据

对于少量的数据，您可以利用`data-`属性或其他定制属性。但是如果需要存储大量数据呢？您也许可以将数据附加到元素的自定义属性上。这被称为 expando 属性。这在前面的例子中有所说明。为了避免潜在的内存泄漏，您可以选择将数据与关联元素的选择器字符串一起存储在 JavaScript 对象中。这确保了对元素的引用是“弱”的。不幸的是，这两种方法都不是特别直观，您会觉得要么是在重新发明轮子，要么是在编写蹩脚的脆弱代码。肯定有更容易的路线。

话说回来，什么是“微不足道”的数据量？什么时候属性变成了不太可行的存储和检索机制？对于以前没有遇到过这个问题的开发人员来说，大量的方法可能有点让人不知所措。可以简单地对所有实例使用 expando 属性吗？与其他方法相比，一种方法的缺点和优点是什么？不要担心，在本章的最后两节中，您不仅会了解在存储元素数据时如何以及何时使用特定的方法，而且还会学习如何轻松有效地做到这一点。

## 使用适用于所有浏览器的解决方案

尽管在新规范中有一些非常好的方法来读取和跟踪元素数据，比如 ECMAScript 2015 和 HTML5，但我意识到浏览器对其中一些 API 的支持还不够全面。在相对较短的时间内，这些新工具将在绝大多数正在使用的浏览器中实现。在此之前，您应该了解如何使用最常用的 API 来完成这些相同的任务。在某些情况下，本节中描述的方法可能会经受住时间的考验，即使 web 标准在继续发展，它们仍然是最合适和最简单的。

### 使用数据属性存储少量数据

首先出现在 W3C HTML5 规范中的数据属性， <sup>2</sup> 是现有标准的一个例子，它足够简单，可以在所有当前的浏览器中使用。它的简单性和灵活性使得它可以在未来的 web 规范中得到利用。事实上，由于 HTML5 规范中定义了一个相对较新的`Element`接口属性，数据属性已经变得更加强大了。

HTML5 规范将`data-`属性声明为自定义属性。这两者是一体的。唯一有效的定制属性是一个`data-`属性。该规范对`data-`属性描述如下:

*   自定义数据属性是名称空间中的属性，其名称以字符串“data-”开头，连字符后至少有一个字符。。。。

该规范还赋予了`data-`属性一个特定的用途。它们“旨在存储页面或应用专用的自定义数据，对于这些数据没有更合适的属性或元素。”因此，如果您需要描述锚链接的标题，请使用`title`属性。 <sup>3</sup> 如果您必须为一个段落定义一种不同于在`<html>`元素上为文档其余部分定义的语言，您应该使用`lang`属性。 <sup>4</sup>

但是如果您需要为一个`<img>`存储一个替代 URL，当图像通过键盘获得焦点或者当用户用一个定点设备(比如鼠标)将鼠标悬停在图像上时，就会使用这个 URL。在这种情况下，没有标准属性来存储这些信息。因此，我们必须利用自定义数据属性:

```js
1  <img src="default.png"
2    data-zoom-url="default-zoomed.png"
3    alt="default image">
```

聚焦/悬停时显示的图像存储在`data-zoom-url`属性中。如果我们想要用场景变化的偏移来注释一个`<video>`,我们可以遵循相同的方法:

```js
1  <video src="my-video.mp4" data-scene-offsets="9,22,38">
```

根据我们绑定到元素的`data-scene-offsets`自定义属性，前面的视频在 9 秒、22 秒和 38 秒标记处改变场景。

定义一个不符合 HTML5 规范中定义的`data-`约定的定制元素不会产生严重的后果。浏览器不会抱怨或者无法呈现你的文档。但是您将失去利用基于这个约定的 API 的任何未来部分的能力，包括`dataset`属性。稍后将详细介绍该特定属性。

#### 用 jQuery 读取和更新数据属性

现在我们有了一种通过标记用一些数据来注释元素的方法，那么我们如何在代码中读取这些数据呢？如果您熟悉 jQuery，您可能已经知道了`data()` API 方法。以防细节有点模糊，看看下面的例子:

```js
1  <video src="my-video.mp4" data-scene-offsets="9,22,38">
2
3  <script>
4  // offsets value will be "9,22,38"
5
6  var offsets = $('VIDEO').data('sceneOffsets');
7  </script>
```

注意，我们必须通过引用属性名的唯一部分来访问`data-`属性的值，作为一个驼峰式字符串。更改数据属性的值非常类似:

```js
1  <video src="my-video.mp4" data-scene-offsets="9,22,38">
2
3  <script>
4  // Does NOT update the attribute. Updates jQuery
5
6  // internal data store instead.
7
8  $('VIDEO').data('sceneOffsets', '1,2,3');
9  </script>
```

请注意，jQuery 的`data()`方法有些奇特和出乎意料的地方。当试图通过这个方法更新`data-`属性时，似乎什么也没发生。也就是说，`data-scene-offsets`属性值在文档中保持不变。相反，jQuery 将这个值和所有后续值存储在一个 JavaScript 数据存储中。这种实现有几个缺点:

1.  我们的标记现在与元素的数据不同步。

2.  我们对元素数据所做的任何更改只有 jQuery 可以访问。

虽然这种实现有一些很好的理由，但在这种情况下似乎很不幸。

#### 使用 Web API 读取和更新数据属性

稍后，我将描述一种使用 JavaScript 读取和更新`data-`属性的更现代的方法，它与 jQuery 的`data()`方法一样优雅，但是没有缺点。同时，让我们探索一种适用于任何浏览器的解决方案:

```js
1  <video src="my-video.mp4" data-scene-offsets="9,22,38">
2
3  <script>
4  // offsets value will be "9,22,38"
5
6  var offsets = document.getElementsByTagName('VIDEO')[0]
7    .getAttribute('data-scene-offsets');
8  </script>
```

我们已经在前一章的“读取属性”部分看到过这一点。当然，`data-`属性只是一个元素属性，所以我们可以在任何使用`getAttribute()`的浏览器中轻松读取它。

正如您所料，在没有 jQuery 的情况下更新`data-`属性会使用`setAttribute()`方法，这要归功于 web API 的`Element`接口:

```js
1  <video src="my-video.mp4" data-scene-offsets="9,22,38">
2
3  <script>
4  // updates the element's data attribute value to "1,2,3"
5
6  document.getElementsByTagName('VIDEO')[0]
7    .setAttribute('data-scene-offsets', '1,2,3');
8  </script>
```

在这种情况下，这种原始而有效的方法比 jQuery 的`data()`方法有两个好处:

1.  我们的标记总是与元素的数据同步。

2.  任何 JavaScript 都可以访问我们对元素数据所做的任何更改。

因此，在这种情况下，本地解决方案可能是更好的路线。

### 复杂元素数据存储和检索

简单元素数据由一个短字符串组成，如短语、单词或字符或数字的短序列。也许甚至一个小的 JSON 对象或数组也可以被认为是简单的。但是复杂的数据呢？复杂数据到底是什么？

还记得本章前面内存泄漏部分的汽车列表吗？我演示了一种链接单个列表项元素的方法，这样我们可以很容易地突出显示被单击的项，同时使列表中的其他项不那么突出。我们将 HTML 元素的 JavaScript 表示与其他元素相关联。这当然可以被认为是“复杂”的数据。

如果我们用`<video>`标签扩展前面的例子，可以演示复杂元素数据的另一个例子。除了场景偏移，我们还需要记录每个场景的简短描述，以及标题和位置。我们在这里描述的是需要一个适当的 JavaScript 对象，而不是存储为属性值的单个文本字符串。

我在内存泄漏一节中提出的解决方案涉及 expando 属性的使用，这在一定程度上导致了旧浏览器中的内存泄漏。尽管这个漏洞已经在所有现代浏览器中得到修补，但是不鼓励 expando 属性，以任何非标准方式修改元素的 JavaScript 表示也是如此。我之前详述的视频数据场景数据太多，无法存储在一个`data-`属性中。当然，我们也不应该求助于 expando 属性。因此，将这些类型的复杂数据与元素相关联的正确方法是维护一个 JavaScript 对象，该对象通过一个`data-`属性链接到一个或多个元素。这是 jQuery 采用的方法，没有 jQuery 我们也可以很容易地做到。

### 熟悉的 jQuery 方法

正如您可能已经猜到的，jQuery 解决方案涉及到了`data()`方法:

```js
 1  $('VIDEO').data('scenes', [
 2    {
 3      offset: 9,
 4      title: 'intro',
 5      description: 'introducing the characters',
 6      location: 'living room'
 7    },
 8    {
 9      offset: 22,
10      title: 'the problem',
11      description: 'characters have some issues',
12      location: 'the park'
13    },
14    {
15      offset: 38,
16      title: 'the resolution',
17      description: 'characters resolve their issues',
18      location: 'the cemetery'
19    }
20  ]);
```

现在，如果我们想查找第二个场景的标题:

```js
1  // variable will have a value of 'the problem'
2  var sceneTwoTitle = $('VIDEO').data('scenes')[1].title;
```

jQuery 在内部缓存对象中维护我们提供的数组。每个缓存对象都有一个“索引”，这个索引存储为 jQuery 添加到`HTMLVideoElement`对象的 expando 属性的值，该对象是一个`<video>`标记的 JavaScript 表示。

### 使用更自然的方法

在决定如何将复杂数据绑定到本节中的元素时，我们必须意识到我们的三个目标:

1.  不是 jQuery。
2.  必须适用于所有浏览器。
3.  没有 expando 属性。

我们可以通过模仿 jQuery 存储元素数据的方法来实现前两个目标。为了尊重第三点，我们必须对 jQuery 的方法进行一些调整。换句话说，我们必须通过一个简单的`data-`属性而不是 expando 属性将我们的元素绑定到底层 JavaScript 对象:

```js
 1  var cache = [],
 2    setData = function(el, key, data) {
 3      var cacheIdx = el.getAttribute('data-cache-idx'),
 4        cacheEntry = cache[cacheIdx] || {};
 5
 6        cacheEntry[key] = data;
 7        if (cacheIdx == null) {
 8          cacheIdx = cache.push(cacheEntry) - 1;
 9          el.setAttribute('data-cache-idx', cacheIdx);
10        }
11      };
12
13  setData(document.getElementsByTagName('VIDEO')[0],
14    'scenes', [
15    {
16      offset: 9,
17      title: 'intro',
18      description: 'introducing the characters',
19      location: 'living room'
20    },
21    {
22      offset: 22,
23      title: 'the problem',
24      description: 'characters have some issues',
25      location: 'the park'
26    },
27    {
28      offset: 38,
29      title: 'the resolution',
30      description: 'characters resolve their issues',
31      location: 'the cemetery'
32    }
33  ]);
```

这是怎么回事？首先，我创建了一个方便的方法(`setData`函数)来处理数据与特定元素的关联，并创建了一个数组(`cache`)来保存所有元素的数据。已经设置了`setData`函数来接受元素、数据键和数据对象，而`cache`数组为每个元素保存一个 JavaScript 对象，数据附加到(可能)多个键属性。

当处理一个调用时，我们首先检查元素是否已经绑定到我们的`cache`中的数据。如果是，我们使用存储在元素的`data-cache-idx`属性中的数组索引在`cache`中查找现有的数据对象，然后向该对象添加一个包含传递数据的新属性。否则，我们将创建一个新的对象，该对象被初始化为包含传递的数据和传递的键。如果这个元素在`cache`中还没有条目，那么还必须创建一个`data-cache-idx`属性，其索引为`cache`中的新对象。

与 jQuery 解决方案一样，我们希望查找第二个场景的标题，只需多一点代码就可以完成:

```js
1  var cacheIdx = document.getElementsByTagName('VIDEO')[0]
2    .getAttribute('data-cache-idx');
3
4  // variable will have a value of 'the problem'
5  var sceneTwoTitle = cache[cacheIdx].scenes[1].title;
```

我们可以很容易地为我们的`setData()`创建一个`getData()`函数，使存储和查找元素数据更加直观。但是这个全浏览器非 jQuery 解决方案出奇的简单。对于一个更优雅的面向更现代浏览器的非 jQuery 方法，请查看下一节，在那里我将演示`dataset`元素属性和`WeakMap` API。

#### 当从 DOM 中移除元素时，从缓存中移除数据

我刚才演示的方法的一个潜在问题是缓存将无限增长。当相应的元素从 DOM 中移除时，从缓存中移除项目将是有用的。理想情况下，我们可以简单地“监听”DOM 元素移除“事件”，并相应地从缓存中撤销元素。幸运的是，这在大多数现代浏览器中都是可以实现的，这要归功于`MutationObserver`，它是 WHATWG 维护的一个 web 标准，是其 DOM 规范的一部分。<sup>5</sup>ie 9 和 10 都是钉子户，但是 polyfill 填补了 <sup>6</sup> 这两个缺口。在`MutationObserver`之前，仍然有通过“突变事件”观察 DOM 变化的能力，但是这些被证明是非常低效的，并且不再是任何活动规范的一部分。我刚才提到的聚合填充可以追溯到 IE10 和 ie9 中的突变事件。

突变观察器允许在检测到任何 DOM 元素(或其子元素或后代元素)的任何变化时执行回调函数。这正是我们正在寻找的。更具体地说，当附加到缓存项的 DOM 元素被删除时，我们希望得到通知，以便清理缓存。以缓存示例中的`<video>`元素为例。请记住，我们在缓存对象中存储了一些关于视频中出现的各种场景的数据。当`<video>`被删除时，缓存条目也应该被删除，以防止我们的缓存不必要地增长。使用突变观察器，我们的代码可能看起来像这样:

```markdown
## 元素数据的未来

在没有 jQuery 的情况下，在所有浏览器中存储琐碎或复杂的数据并不特别困难，但也不是很优雅。对我们来说幸运的是，web 发展很快，两个新的 API 的存在应该会使我们的代码更漂亮，甚至可能更有性能。我将向您展示如何使用 HTML5 `dataset` 属性管理简单的元素数据，以及如何使用 ECMAScript 2015 集合管理复杂的数据。请记住，本节中的所有内容仅适用于最新的浏览器。在这两种情况下，都不能选择比 Internet Explorer 11 更早的版本。在很短的时间内，随着“现代浏览器”定义的演变以及 Internet Explorer 9 和 10 的退出，所有常见的浏览器都将得到支持。

### HTML5 数据集属性

HTML5 规范在 2014 年 10 月成为推荐标准，它在 `HTMLElement` 接口上定义了一个新的属性：`dataset`。 <sup>8</sup> 把这个新属性想象成任何元素对象上都可用的 JavaScript 对象。事实上，它是一个对象，更确切地说是一个 `DOMStringMap` 对象， <sup>9</sup> 也在 HTML5 规范中定义。添加到 `dataset` 对象中的任何属性都被反映为文档中元素标签上的 `data-` 属性。您还可以通过检查元素的 `dataset` 对象上的相应属性来读取元素标签上定义的任何 `data-` 属性。在这方面，`HTMLElement.dataset` 提供了所有你喜欢的关于 jQuery 的 `data()` 方法的行为。这是一种向元素读写数据的直观方式，没有缺点。因为对 `dataset` 对象属性的更改总是与元素的标记同步，反之亦然，这个新的标准属性是处理琐碎元素数据的完美方式。

`Element.dataset` 目前在“现代”浏览器的子集上可用——不支持 Internet Explorer 9 和 10，但可以使用聚合填充，如 [`https://www.npmjs.com/package/dataset`](https://www.npmjs.com/package/dataset) 。查看下面的代码示例时，请记住这一点。对于我们的第一个演示，让我们重写在前面关于使用 web API 读取和更新 `data-` 属性的部分中显示的第一个代码块：

```js
<video src="my-video.mp4" data-scene-offsets="9,22,38">

<script>
// offsets value will be "9,22,38"

var offsets = document.querySelector('VIDEO').dataset.sceneOffsets;
</script>
```

在这里，我们将前面的例子简化了很多。注意我们必须如何使用骆驼格形式的 `data-` 属性。可以说，`dataset` 模型比 jQuery 的 `data()` 方法更直观。我们将所有数据视为对象的属性，这正是 jQuery 在内部表示这些数据的方式。但是当使用 jQuery 的 API 时，我们应该调用函数，将键作为字符串参数传递。

看看第二个代码示例的更现代版本，它演示了如何更改元素或向元素添加数据：

```js
<video src="my-video.mp4" data-scene-offsets="9,22,38">

<script>
// updates the element's data attribute value to "1,2,3"

document.querySelector('VIDEO').dataset.sceneOffsets = '1,2,3';
</script>
```

元素数据和相关的 `data-` 属性已经更新，所有这些都是用一行简单而优雅的代码完成的。但是我们可以做得更多！因为 `dataset` 是一个 JavaScript 对象，我们可以很容易地从我们的元素中移除数据，就像我们从任何其他 JavaScript 对象中移除属性一样：

```js
<video src="my-video.mp4" data-scene-offsets="9,22,38">

<script>
// removes the element's data-scene-offsets attribute

delete document.querySelector('VIDEO').dataset.sceneOffsets;
</script>
```

您现在可以看到 `dataset` 实际上是如何超越 jQuery 的 `data()` 方法的便利性的。

### 利用 ECMAScript 2015 WeakMap 系列

您已经知道如何利用最新的 web 技术将琐碎的数据连接到元素。但是复杂的数据呢？我们可以利用前面的例子，但是也许最新最棒的 web 规范会给我们带来更优雅的解决方案，也许是更直观的解决这类问题的完美方法。

ECMAScript 2015 带来了一个名为 `WeakMap` 的新系列。 <sup>10</sup> 一个 `WeakMap` 可以包含对象的键和任何值——元素、对象、原语等等。在这个新的集合中，键被“弱”持有。这意味着如果没有其他对象引用它们，它们就有资格被浏览器进行垃圾回收。这允许我们安全地使用引用元素作为键！

虽然 `WeakMap` 仅在最新和最棒的浏览器（Internet Explorer 11+，Chrome 36+，Safari 7.1+）以及 Firefox 6+中受支持，但它提供了一种异常简单的方法来将 HTML 元素与数据相关联。还记得前面演示的全浏览器代码示例吗？让我们使用 `WeakMap` 开始重写它们：

```js
var cache = new WeakMap();
cache.set(document.querySelector('VIDEO'), {scenes: [
  {
    offset: 9,
    title: 'intro',
    description: 'introducing the characters',
    location: 'living room'
  },
  {
    offset: 22,
    title: 'the problem',
    description: 'characters have some issues',
    location: 'the park'
  },
  {
    offset: 38,
    title: 'the resolution',
    description: 'characters resolve their issues',
    location: 'the cemetery'
  }
]});
```

多亏了 `WeakMap`，我们已经成功地消除了早期非 jQuery 示例中的所有样板文件。这种方法的优雅程度相当于 jQuery 的 `data()` 方法，我之前也演示过。查找数据同样简单：

```js
var videoEl = document.querySelector('video'),
    observer = new MutationObserver(function(mutations) {
      var wasVideoRemoved = mutations.some(function(mutation) {
        return mutation.removedNodes.some(function(removedNode) {
          return removedNode === videoEl;
        });
      });

      if (wasVideoRemoved) {
        var cacheIdx = videoEl.getAttribute('data-cache-idx');
        cache.splice(cacheIdx, 1);
        observer.disconnect();
      }
    });

observer.observe(videoEl.parentNode, {childList: true});
```

在那里，我们的视频的父元素的子元素的所有变化都被观察到。如果我们直接观察视频元素，当它被删除时，我们不会被通知。传递给我们的观察者的 `childList` 配置选项确保了每当我们的视频或它的任何兄弟被改变时，我们得到通知。当我们的回调函数被调用时，如果我们的视频元素被删除，我们将删除缓存中相应的条目，然后断开我们的突变观察器，因为我们不再需要它。更多关于 `MutationObserver` 的信息，请看 Mozilla 开发者网络。
```

```js
// variable will have a value of 'the problem'

var sceneTwoTitle = cache.get(document.querySelector('VIDEO')).scenes[1].title;
```

最后，我们可以通过一个简单的 API 调用来删除我们不想再跟踪的元素，从而进行自我清理:

```js
cache.delete(document.querySelector('VIDEO'));
```

一旦从 DOM 中删除了元素，假设没有其他对该元素的引用，视频元素就应该有资格被浏览器进行垃圾收集。由于 `WeakMap` 持有的视频元素引用很弱，这本身并不能防止垃圾收集。因为一旦视频元素不再存在于 DOM 中，它就会自动从 `WeakMap` 中删除，所以我们甚至不需要显式删除这个条目。

没有 jQuery 的 web 看起来非常强大。

Footnotes 1

[https://msdn.microsoft.com/en-us/library/dd361842(VS.85).aspx](https://msdn.microsoft.com/en-us/library/dd361842(VS.85).aspx)

2

[www.w3.org/TR/html5/dom.html#embedding-custom-non-visible-data-with-the-data-%2A-attributes](http://www.w3.org/TR/html5/dom.html#embedding-custom-non-visible-data-with-the-data-%2A-attributes)

3

[www.w3.org/TR/html4/struct/global.html#edef-TITLE](http://www.w3.org/TR/html4/struct/global.html#edef-TITLE)

4

[www.w3.org/TR/html4/struct/dirlang.html#adef-lang](http://www.w3.org/TR/html4/struct/dirlang.html#adef-lang)

5

[https://dom.spec.whatwg.org/#mutation-observers](https://dom.spec.whatwg.org/#mutation-observers)

6

[https://github.com/webcomponents/webcomponentsjs/blob/v0.7.20/MutationObserver.js](https://github.com/webcomponents/webcomponentsjs/blob/v0.7.20/MutationObserver.js)

7

[https://developer.mozilla.org/en/docs/Web/API/MutationObserver](https://developer.mozilla.org/en/docs/Web/API/MutationObserver)

8

[www.w3.org/TR/html5/dom.html#dom-dataset](http://www.w3.org/TR/html5/dom.html#dom-dataset)

9

[www.w3.org/TR/html5/infrastructure.html#domstringmap-0](http://www.w3.org/TR/html5/infrastructure.html#domstringmap-0)

10

[www.ecma-international.org/ecma-262/6.0/#sec-weakmap-objects](http://www.ecma-international.org/ecma-262/6.0/#sec-weakmap-objects)