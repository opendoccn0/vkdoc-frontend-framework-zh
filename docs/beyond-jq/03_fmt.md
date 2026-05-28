# 三、理解 Web API 和“普通”JavaScript

在我们进一步探索浏览器、JavaScript 和 jQuery 的奥秘之前，有一些重要的概念和术语需要讨论。如果您的计划是更好地理解浏览器中所有可用的不同本机工具，那么您必须了解这些工具的历史以及它们之间的相互关系。

浏览器可以分为几个不同的类别。在本书和其他地方，你会听到很多用来描述这些类别的术语，比如现代浏览器和常青树浏览器——这些将在本章中详细讨论。仔细观察这些分类的必要性将揭示为什么一些分组是移动的目标，并且潜在地具有可疑的重要性。除了基于浏览器的 JavaScript 之外，由于 `Node.js`，您甚至可以了解如何在浏览器之外使用这种语言，比如在服务器上。

`web API` 和 `JavaScript` 语言都是本书讨论的主题。在介绍这两个项目的复杂语法和用法之前，您需要清楚它们的作用和重要性。我将详细介绍 `web API` 和 `JavaScript` 的定义，以及这两个基本概念之间的关系。本章的另一个重要目标是说明这两种技术是如何受到标准化的影响的。制定这些标准的组织将被详细介绍。完成本章后，您将会非常熟悉构成本机浏览器堆栈的各种规范。

## 关于浏览器你需要知道的一切

最初(1990 年)，现代互联网的创始人之一蒂姆·伯纳斯·李开发了第一个网络浏览器 `Nexus`。1993 年，第一个完全图形化的浏览器 `Mosaic` 紧随其后。1994 年和 1995 年，分别发布了网景 `Navigator` 和微软 `Internet Explorer 1.0`。到 20 世纪 90 年代中期，`Netscape` 和 `Explorer` 几乎占据了所有常用的浏览器。它们都提供了一套快速增长的专有特性，使自己与众不同，但也有利于极性而不是标准化。这在一定程度上导致了后来工具(如 `jQuery`)的流行，这些工具允许 web 开发人员更有效地针对多种浏览器。虽然 `Nexus`、`Mosaic` 和当时的其他类似浏览器相对短暂，并且不受用户和开发者的青睐，但 `Netscape` 和 `Explorer` 开创了一个浏览器激烈竞争的时代。

以今天的标准来看，早期的网络是缺乏创意和原始的。在浏览器端，网络上只有静态内容。信息从服务器一次加载一整页，即使只需要更新页面的一小部分。单击锚链接时，`HTTP GET` 请求被发送到服务器，服务器用下一页的内容作出响应——页眉、正文、页脚等等。这不利于提供出色的用户体验，也不利于充分利用当时非常有限的带宽。然后在 20 世纪 90 年代后期出现了 `Java` 小程序和 `Flash`，它们允许开发人员创建动态的浏览器内应用。然而，这两种技术都需要在浏览器上安装第三方软件。早在万维网联盟制定官方标准之前，微软就允许开发人员创建一个页面，通过向服务器发送请求，返回一个文档的片段，可以部分更新该页面。然后，这个片段用于替换现有内容或创建附加内容，而不改变页面的其余部分。这就是通常所说的 `ajax` 请求，它的发明为本地浏览器带来了动态内容创建。微软对这一概念的实现是在 20 世纪 90 年代末，`Flash` 和 `Java` 小程序出现后不久引入的。尽管 `Ajax` 请求最初是在 1999 年左右引入的，但直到 2002 年包含在 `Mozilla Firefox` 浏览器中，它们才出现在其他地方，并且直到 2006 年它们仍然是非标准的。这是一个网络标准化远远落后于对更现代功能的渴望的时代。

尽管 `Internet Explorer` 及其专有功能在相当长一段时间内主导了浏览器市场，但显着的竞争在 21 世纪初到来。`Mozilla Firefox` 是微软产品的第一个可行对手。免费开源浏览器的推出让微软完全措手不及，并开创了一个新的网络时代。`Firefox` 的 `Gecko` 引擎是第一个挑战微软 `Trident` 的引擎。`Gecko` 发布几年后，苹果开发了 `WebKit` 渲染引擎来支持其 `Safari` 浏览器。`WebKit` 最初是 `Konqueror` 浏览器使用的 `KHTML` 渲染引擎的一个分支，`Konqueror` 浏览器是一种用于 `Linux` 桌面的浏览器。不久之后，谷歌开发了自己的浏览器 `Chrome`，也使用了苹果的 `WebKit` 引擎。后来，谷歌创建了自己的渲染引擎——`Blink`——它本身是 `WebKit` 的一个分支，类似于苹果最初对 `KDE KHTML` 引擎的分支。有趣的是:`Opera` 是一个小众浏览器，大部分时间都依赖于自己开发的“`Presto`”渲染引擎，在 2013 年转向了 `Chrome` 的“`Blink`”引擎。虽然 `Firefox` 最初在 `Windows` 上占据了相当大的市场份额，`Safari` 在 `OS X` 上也是如此，但 `Chrome` 在推出后不久就开始上升到跨操作系统的主导地位。`Chrome` 的成功可以归功于它的快速发展和对 web 标准化的重大影响。这是一个正式规范开始匹配并影响浏览器开发的时代。有了成熟的标准和相对可靠的浏览器质量保证，像 `jQuery` 这样的库开始变得不那么重要了。

我刚刚概述的历史描述了许多不同的移动和桌面浏览器，像大多数东西一样，可以以许多不同的方式进行分类。在本书的上下文中，将使用一组合理的类别来说明它们的现代性、可移植性和可更新性。在下面几节中，您将熟悉一些更常见的浏览器类别。我还将评论所有当前可用的浏览器的状态，并提供一些在考虑这些类别的浏览器时要考虑的警告。

### 古代浏览器

古代浏览器，也称为遗留浏览器，通常被认为是微软的 `Internet Explorer` 的旧版本。在撰写本书时，2016 年年中，古老的浏览器是比 `Internet Explorer 9` 更老的浏览器。`Explorer 7` 通常被认为是最古老的浏览器，无论出于何种目的，即使是 `Internet Explorer 10` 和更低版本也不再受微软支持，只有在大量用户无法升级的情况下，您的新 web 应用才会支持它。`IE6`、`Mosaic`、`Netscape` 和其他类似的浏览器不仅过时，而且大部分都没有使用过。它们不属于任何一套当前使用的浏览器，所以在本书未来的讨论中我们不会考虑它们。截至 2016 年 6 月，令人欣慰的是，在整个被测网络中，古代浏览器仅占当前使用浏览器的 1%左右。 <sup>1</sup>

老式浏览器是所有浏览器类别中最不受欢迎的。它们有许多缺点，这使得它们很难开发和支持，并且通常被认为与更现代的选择相比非常慢。他们对 `DOM API` 和其他相关 `web APIs` 的支持是原始的。由于当时缺乏现代规范，它们支持有限的 `JavaScript` 便利方法。它们中的许多，尤其是 `Internet Explorer 6`，充斥着显著而严重的布局错误。由于这些原因，古老的浏览器已经失宠，取而代之的是更加稳定、高效和方便的选择。

但是当使用年龄作为关键属性对浏览器进行分类时，我们必须小心。古代的浏览器代表了一个移动的目标。几年后，今天的新浏览器可能会被认为是古老的浏览器。在不久的将来，当一个古老的浏览器的市场份额实际下降到 0 时，它将被视为死亡。这种类型的分类不是特别实用，但是对于将那些在任何情况下都可以不用 `jQuery` 合理处理的浏览器与那些不能的浏览器分开来说，这种分类可以说是足够有效的。然而，未来的章节将探索其他更有效的技术，通过程序性特征检测的实践来区分有能力和无能力的浏览器。

### 现代浏览器

这个现代的形容词可以用来描述所有比那些被认为古老的浏览器更新的浏览器。在撰写本文时，现代浏览器都是比 `Internet Explorer 9` 更新的浏览器，包括 `Internet Explorer 9`。这个列表还包括 `Chrome`、`Firefox` 和 `Safari` 版本 6+。但是这种现代分类法与古代分类法有一个共同的特点。这个类别的后缘是一个移动的目标。现在现代的东西，几年后可能就是古代的了。与古代相似，现代只是在阅读这本书时用作上下文。在描述浏览器对一段代码的支持时，我会经常用到这些术语。

与古老的浏览器相比，现代浏览器更容易使用，这是因为它们拥有相对先进的开发工具、`web API` 和 `JavaScript` 支持以及稳定性。它们说明了一组无需像 `jQuery` 这样的包装器库的帮助就可以很好地解决的浏览器。以编程方式识别这类浏览器的冲动非常强烈。如果我们可以轻松地确定我们是在处理 `Internet Explorer 9` 还是 8，或者 `Safari 8` 还是 5，那么也许我们可以定义两个离散的代码路径——一个用于古代浏览器，另一个用于现代浏览器。但是你要忍住这种冲动。

这种主要基于年龄的对浏览器的笼统分类是没有意义的。更糟糕的是识别这一类别的浏览器，并根据浏览器的用户代理标识字符串做出所有的代码路径决策。正确的方法是测试浏览器的 `API` 实现是否有特定的功能，然后为该特定的功能选择合适的代码路径。我想明确这一点，以确保我迄今提出的分类在适当的背景下被看到，而不是被提升到比它们应得的更高的重要性水平。

> **Note**
> 用户代理字符串是标识特定类型和版本的 web 浏览器的一系列字符。您可以通过 `JavaScript` 检查 `navigator` 对象的 `userAgent` 属性来获取浏览器的 `UA` 字符串。

### 常青树浏览器

还有第三类浏览器，它是永恒的，并且在不断发展。常青树浏览器是网络的未来。属于这一类的浏览器无需任何用户干预就能自行更新。虽然它们都有版本，但大多数使用`evergreen`浏览器的人可能不知道他们浏览器的当前版本号（除了`Internet Explorer 10+`和`Safari`）。更新是完全透明的，即使是重大版本升级。这允许浏览器无缝地发展其`web API`和`JavaScript`支持。用户通常没有（容易地）保留在旧版本上的选项。这使得这些浏览器能够更快地实现新的`web`规范，并确保整个用户群是最新的。整个生态系统都赢了。

目前，`Chrome`、`Firefox`、`Safari`、`Opera`、`Internet Explorer 10+`和`Microsoft Edge`被认为是常青树浏览器。这个概念非常流行，并占据了今天大多数可用的浏览器。将一个浏览器版本与一组特定的操作系统版本或“服务包”捆绑在一起的模式，随着`Internet Explorer 9`和`Windows Vista`的出现，大部分已经消亡。微软最新重新设计的浏览器名为`Microsoft Edge`，更像其他传统的`evergreen`浏览器，因为与微软早期开发的产品相比，版本号没有那么突出。随着`evergreen`浏览器接管`web`，我们可以比以往任何时候都更快地利用快速发展的规范、安全改进和错误修复。在这个世界上，需要一个库来填补浏览器的空白变得不那么重要了。

### 移动浏览器

至少在美国，桌面浏览器仍然占网络流量的大部分。然而，目前的测量显示，移动浏览器的使用正在上升，而桌面流量正在下降。截至 2016 年 6 月，移动/平板设备约占网络流量的 42%， <sup>2</sup> ，其余大部分来自桌面浏览器。移动设备使用的稳步上升，以及“移动第一”的一贯（也是重要的）口号，?? 揭示了移动浏览器与常青树浏览器一样是网络未来的重要组成部分。可以说，移动网络仍处于起步阶段，但它不能也不应该被忽视。

在某些方面，许多移动浏览器也是非常常青的浏览器，因为它们中的一部分会自动更新，无需用户干预。就像在桌面上一样，这种行为允许移动浏览快速发展，并确保用户始终拥有他们选择的最新版本的浏览器。但是自动更新浏览器的好处在历史上是与物理设备的能力联系在一起的。例如，运行`Android 2.x`的旧手机可能无法处理`4.x`版本，从而无法使用最新版本的移动`Chrome`。同样的问题也存在于其他移动平台上，比如停留在过时的`iOS`版本上的老款苹果设备。

移动领域在很大程度上被运行`iOS`的苹果`iPhone`和`iPad`以及众多运行谷歌`Android`操作系统的其他设备所主导。尽管微软已经开始对他们的`Windows Phone`操作系统有所了解。对于本书的目的（以及大多数其他内容）来说，`Research in Motion`的黑莓操作系统无关紧要，因为它在移动网络流量中所占的份额很小，而且还在不断下降。不管使用什么移动设备，请记住，本书中用于替换`jQuery`的代码和技术将同样适用于所有现代/常青树浏览器，因此在这种情况下，除了性能考虑之外，移动和桌面之间的区别并不特别重要。

尽管移动网络越来越普及，但目前的情况并不乐观。移动浏览器带来了独特的挑战。与桌面系统相比，外形和电池方面的考虑使我们代码的性能结果更加明显。尤其是移动浏览器，相对于更大尺寸的浏览器来说，还不太成熟。伴随这种不成熟而来的是各种浏览器之间规范支持的不一致性。将手机浏览器与桌面浏览器进行比较时，这一点往往更加明显。`Chrome`和`Safari`是在移动和桌面设备上都存在的浏览器的两个例子。虽然这些浏览器可能在多个平台上共享相同的名称，但它们的目标各不相同，从而导致不同的体验。

在某些情况下，由于非常独特的移动性问题，比如数据使用，`web`规范的公共部分表现不同。以`HTML5` `<video>`元素上的`autoplay`布尔属性为例，它将确保相关视频在加载后立即开始播放。 <sup>5</sup> 桌面浏览器都支持这个标准特性，但是在移动端的支持有点不同。运行在`iOS`上的`Safari`不会观察到这一属性，以确保自动播放的视频不会对用户有限（且相对昂贵）的移动数据消耗产生不利影响。 <sup>6</sup> 还有其他类似的例子，移动浏览器的独特环境可能会导致意想不到的实施差距。在编写“移动优先”的库和应用时，必须考虑这一现实。

### 非浏览器

这一节可能看起来有点不合适，但是为了完整起见，我认为至少涉及另一个`JavaScript`蓬勃发展的环境是很重要的。由于`Node.js`的存在，两端都使用`JavaScript`的全栈软件开发成为可能，`node . js`是一种使用`Chrome JavaScript`引擎的服务器端运行时。 <sup>7</sup> 服务器端`JavaScript`开发不包含任何类型的`web API`，原因显而易见。因此，尽管贯穿本书的基于`web`的讨论（有很多）并不适用于`Node.js`世界，但许多纯`JavaScript`领域确实超越了浏览器。

如果您不太清楚特定于浏览器的`JavaScript`和语言规范中规定的`JavaScript`（以及可在浏览器之外使用的`JavaScript`）之间的区别，稍后当我比较、对比和定义`web API`和`JavaScript`语言时，会对此进行更多的讨论。这里重要的一点是理解本书的一些内容实际上适用于基于服务器的`JavaScript`开发。在很大程度上，服务器上的`JavaScript`为您提供了相对最新的语言规范支持，这意味着本书中大多数非特定于浏览器的示例也可以在服务器上使用。

## 这个 `Web API` 是什么，为什么它很重要？

我在整本书中都提到了`web API`，并将继续这样做。但是术语`web API`不是一个标准术语，甚至不是一个常用术语，所以有必要做一些解释来消除任何潜在的歧义。简单地说，`web API`指的是所有`JavaScript`方法和对象，这些方法和对象专门允许开发人员以编程方式处理和操作浏览器。这个通用的浏览器`API`由两个不同的部分组成：一个是文档对象模型（`DOM`）`API`，它是附加到`HTML`文档节点的一组方法和属性，第二个是仅在浏览器环境中可用但不直接与`HTML`相关的其他方法和函数的集合。如果这些简洁的定义仍然有点模糊，没必要担心。我保证在本节的后面会更详细地解释`DOM`和非`DOM APIs`。

我希望到现在为止，您对术语`web API`以及它与浏览器的关系已经比较熟悉了。但仍有一个问题：你为什么要在乎？除了它是本书大部分章节和概念的关键属性之外，它也是`web`开发人员可用的最重要的工具。`web API`提供了为最终用户甚至其他开发人员创建特别定制的动态体验所必需的一切。它在不断地快速发展，因此`web`注定最终会取代已安装的应用。作为一名专业开发人员，您对`web API`的理解（或缺乏理解）将对您有效设计和开发丰富复杂的`web`应用和库的能力产生重大影响。这本书的目标是灌输这种现实，并教你如何不仅很好地利用`web API`来代替`jQuery`，而且更好地理解浏览器环境，以便你可以更有效地使用包装了这种原生`API`的库。

### `DOM API`

`DOM`是一组用于表示`HTML`文档的方法和对象。这些表示通常（但不仅限于）使用`web`上最常见的语言：`JavaScript`来表达。`DOM`提供了镜像文档中元素的`JavaScript`对象。它允许创建、定位、操作和描述元素。这种语言绑定在所有`HTML`元素中公开了许多潜在的控制点。例如，`DOM API`在`DOM`的`Element`接口上定义了一个`className`属性。这个特定的属性允许编程读取和更改任何元素的`CSS` `class`属性。所有其他`HMTL`元素，比如锚点（`HTMLAnchorElement`）、`<div>`元素（`HTMLDivElement`）和`<span>`元素（`HTMLSpanElement`），都继承自`Element`接口，因此也在它们的`JavaScript`对象表示中包含了`className`属性。

上一个`className`示例中展示的元素层次结构是需要理解的重要内容。特定元素上可用的公共属性和方法通常继承自更常见的元素类型。`EventTarget`类型位于链的顶端，所有其他`HTML`节点的表示都继承自它。`EventTarget`类型定义了注册事件处理程序的方法，所有其他`HTML`项目都会继承这些方法。一个`Node`是一个`EventTarget`的子类型，所有其他元素也从它继承而来。这个`Node`接口提供了克隆`HTML`项目和定位兄弟节点的方法，以及其他行为。`Node`的子类型包括`Element`和`CharacterData. Element`对象，如您所料，所有节点都可以用标准化的`HTML`标签来表示，例如`<div>`和`<span>. CharacterData`项可以是文档中的文本或注释。

除了对每个元素的控制之外，还可以使用 JavaScript 对整个文档进行操作。事实上，文档有一个特殊的表示，恰当地命名为 `Document` 接口。一个 `Document` 对象继承自 `Node`（如果您还记得的话，它继承自基类——`EventTarget`）。例如，文档包含允许检查与标记关联的所有样式表的属性。许多重要的方法也是可用的，比如一种便于创建新的 HTML 元素的方法。请注意，没有任何东西是从 `Document` 继承的。出于本书讨论的目的，浏览器的 `document` 对象上的所有属性和方法也可以被认为是 DOM 规范的一部分。图 3-1 显示了 DOM 元素的层次结构。

![img/A430213_1_En_3_Fig1_HTML.jpg](img/A430213_1_En_3_Fig1_HTML.jpg)
图 3-1。DOM element hierarchy

所有这些类型、行为、属性、方法和关系都是标准 DOM 规范的一部分。 <sup>8</sup> 这个标准最初是由万维网联盟(W3C)在 1998 年创建的，称为 DOM Level 1。传统上有两种处理 DOM 的特定标准途径:DOM Core 和 DOM HTML。正如规范摘要所指出的，DOM Core 是“一个平台和语言中立的接口，允许程序和脚本动态地访问和更新文档的内容、结构和风格。”在撰写本文时，最新的此类标准(2004 年末成为推荐标准)是 DOM Level 3 Core，<sup>【10】</sup>，它定义了元素的新属性，比如可以用来读取或设置节点文本的 `textContent` 属性。

DOM HTML 规范摘要听起来类似于 DOM Core，但实际上有点不同。它声称该规范是“一个平台和语言中立的接口，允许程序和脚本动态访问和更新 HTML 4.01 和 XHTML 1.0 文档的内容和结构”(强调由我添加)。换句话说，正如您所料，DOM 核心规范定义了所有文档共有的核心功能，DOM HTML 规范对这一核心规范进行了一点扩展，提供了一个更加特定于 HTML 的 API。DOM HTML 规范定义了元素的公共属性，比如 `id`、`className` 和 `title`。在撰写本书时，最新的 DOM HTML 标准是 DOM Level 2 HTML，它在 2003 年末成为一个推荐标准。 <sup>11</sup>

还有其他相关的标准，比如选择器 API <sup>12</sup> ，正如你所料，它涵盖了选择元素。例如，`querySelector` 和 `querySelectorAll` 方法在 `Document` 和 `Element` 接口上都有定义，以允许使用选择器规范中定义的 CSS 选择器字符串选择文档中的元素(目前在第 4 级。 <sup>13</sup> 另一个相关的规范是 UI 事件规范， <sup>14</sup> 定义了原生 DOM 事件，比如鼠标和键盘事件。DOM4 规范试图集合所有这些标准以及更多标准。 <sup>15</sup>

然后是最广为人知的标准 HTML5，它在 2014 年末成为了一个推荐标准。 <sup>16</sup> 它是最新的 DOM 规范之一，继承了 DOM4 的目标以及许多其他与 DOM 无关的规范(我将在下一节谈到)。在 DOM 的上下文中，HTML5 定义了新元素(如 `<section>`、`<footer>` 和 `<header>`)、新属性(如 `placeholder` 和 `required`)和新元素方法和属性(如图像元素的 `naturalWidth` 和 `naturalHeight` 属性)。当然，这只是一小部分变化。W3C 维护了一个文档，该文档相当详细地描述了 HTML5 带来的变化。 <sup>17</sup> 目前，最新进行中的规范是 HTML 5.2，也是由万维网联盟策划的。HTML 5.1 和 5.2 为 DOM 带来了一些更新的元素。这些新元素中最值得注意的是 `<图片>`， <sup>18</sup> ，它允许指定多个图像源，并向浏览器提示要加载哪个图像。例如，图片来源可以与浏览器窗口大小或像素密度相关联。

简而言之，DOM API 提供了一种使用 JavaScript 读取、更新、遍历和创建文档元素的方法。元素本身及其属性也是由这个规范族定义的。web 中的真正力量部分是由 DOM APIs 定义的。没有它，动态 web 应用就不会以当前的形式存在。唯一的选择可能是嵌入式 Flash 或 Java 小程序——由于现代 DOM API 的强大功能，这两种技术很快就会过时。让我们明确另一件事:jQuery 构建在 DOM API 之上。没有 DOM API，jQuery 也不会存在。jQuery 主要是 DOM API 的包装器，提供了一定程度的抽象。Beyond jQuery 的很大一部分致力于在有或没有 jQuery 帮助的情况下使用 DOM APIs。

### 其他一切(非 DOM)

除了 DOM API 之外，还有另一组特定于浏览器的 API，它们组成了附加到浏览器的 `window` 对象的所有属性。浏览器“窗口”包含一个 HTML 文档和 `document` 对象(由 DOM API 定义)。这个窗口可以通过 JavaScript `window` 对象——一个全局变量——以编程方式访问。尽管 DOM API 定义了附加到 `document` 对象的所有东西，但是附加到 `window` 对象的所有东西都是由大量其他规范定义的。例如，文件 API<sup>19</sup>定义了一组用于在浏览器中读取、写入和标识文件的方法和属性，由两个接口表示:`Blob` 和 `File`。两个接口定义都可以在 `window` 对象上获得。

绑定到 `Window` 接口的另一个众所周知的 API 规范是 `XMLHttpRequest`， <sup>20</sup> ，它定义了一组用于通过 HTTP 与服务器异步通信的方法和属性。除了新的 DOM API 特性，HTML5 标准还定义了一大堆与 `window` 相关的属性。一个例子是 `History` 接口、 <sup>21</sup> ，其提供对浏览器历史的编程访问。这在 `window` 上显示为一个 `history` 对象。还有一个例子是 `Storage` 接口， <sup>22</sup> ，它包括在 `window` 上表示为 `sessionStorage` 和 `localStorage`，用于管理浏览器中少量数据的临时存储。

虽然上一节中讨论的关于 DOM 的 HTML 5.1 规范也在非 DOM APIs 的发展中发挥了作用，但它的作用比 HTML 5 标准小得多。在 W3C HTML 5.1 规范的当前版本中，最值得注意的非 DOM 参考是由另一个标准组织 WHATWG 起草的 `fetch` API、 <sup>23</sup> 。这就给我们带来了一个关于这个相对较新的现象的简短讨论:相互竞争的网络标准。一方面，我们有 W3C，它从 1994 年就开始为网络制定标准。它是由万维网的发明者蒂姆·伯纳斯·李领导的。我们今天使用和喜爱的 web 规范的起源是由 W3C 正式标准化的。W3C 出现十年后，网络超文本应用技术工作组(WHATWG)成立了。

WHATWG 提倡一种“生活标准”，一种与版本号或“级别”无关的标准。例如，它们没有 HTML5 或 HTML 5.1 规范，只是有一个随时更新的 HTML 规范。该组织自己也起草了一些原创的新标准，比如之前提到的 `Fetch` API，以及 `Notifications` API、 <sup>25</sup> 使 web 应用能够向用户显示通知。根据 FAQ 页面，该小组是出于对“W3C 对 XHTML 的指导、对 HTML 缺乏兴趣以及明显无视现实世界作者的需求”的不满而创建的。WHATWG 看起来确实是 W3C 的健康制衡力量，显然促进了网络的更快发展，这当然是件好事。

## JavaScript:不太优雅的 jQuery 版本？

引入 jQuery 的一个常见原因是为了弥补底层语言 JavaScript 本身的不足。这是最无聊的借口之一。仅仅为了稍微好一点的遍历对象属性和数组元素的方法，而引入像 jQuery 这样的第三方依赖有点过分。事实上，有了 `forEach` 和 `Object.keys()` 的存在，这是完全没有必要的，这两个在现代浏览器中都有。或者也许你认为 `$.inArray()` 是一个重要的实用功能。事实是，自从 Internet Explorer 9——`Array.prototype.indexOf` 成为语言的一部分以来，最优雅的解决方案是使用“普通的”JavaScript。当然，在本书中还会有更多明显的例子。

在前端开发人员中，尤其是那些对 web 开发了解有限的人，在编写客户端应用时，通常认为有两种“语言”可供选择:jQuery 或 JavaScript。对于经验丰富的 web 开发人员来说，这组选项中的缺陷是显而易见的。这两种“语言”实际上只有一种是语言。事实上，JavaScript 是一种标准化的语言，而 jQuery 只是提供了一组实用方法，旨在使 JavaScript 在各种浏览器中解决常见问题变得更容易、更优雅。jQuery 只不过是 web API 包装方法的集合。

## JavaScript 在 Web 开发中的角色

在开发 web 应用时，JavaScript 无处不在且不可避免，随着 Node.js 的出现，JavaScript 现在也是服务器上的一个可行选项。在接下来的部分中，我将解释 JavaScript 作为一种语言在 web 开发环境中的重要性。Beyond jQuery 没有一个明确的目标来深入研究语言语法和核心概念，如继承和范围，尽管如果与 jQuery 提供的抽象层有明确的联系，这些形式的语言细节可能会在整本书中不时出现。相反，您将了解 JavaScript 与 web API 的联系。类似于我们之前对 web API 的讨论，该语言的历史和标准化也将被探究。

> **Note**
>
> 实际上，JavaScript 在技术上是可以避免的，尤其是在 WebAssembly 出现之后，但是这个标准还处于起步阶段。如果你用编译成 WebAssembly 的非传统前端语言编写，假设 WebAssembly 是可靠的(目前情况并非如此)，那么你很可能不会受到 JavaScript 的攻击。但除此之外，它仍然是相当重要和不可避免的。

### 语言与 Web API

JavaScript 是 web API 不可或缺的组成部分。以 DOM 为例。虽然浏览器 DOM 通常用 C 或 C++实现，并打包为布局引擎(如 Safari 的 WebKit 和 Chrome 的 Blink)，但 DOM 最常见的操作是使用 JavaScript。例如，考虑一下使用 DOM 元素属性。为此，DOM Level 1 中描述了三种属性相关的方法:`getAttribute`、`setAttribute`、`removeAttribute`。另外 DOM Level 2 提供了`hasAttribute`。这四个方法都是在`Element`接口中定义的，在 JavaScript 中有相应的(也是众所周知的)实现。给定任何 HTML 元素，您都可以在 JavaScript 中读取和操作它的属性，就像这些规范中定义的那样。第五章将会包含更多关于属性的细节。

除了 DOM 之外，当与 web API 中不依赖于 DOM 的部分进行交互时，也使用 JavaScript，例如 web 消息传递 API，它是 W3C html 5 规范的一部分。Web 消息传递 API 为不同的浏览上下文提供了一种通过消息传递相互通信的方式。这为不同领域的两个`iframe`之间的通信，甚至是浏览器主 UI 线程和 Web Worker 线程之间的通信打开了一个简单的途径。该规范定义了一个`MessageEvent`接口，允许客户端监听传递的消息。在 JavaScript 中，这个事件对象在所有现代浏览器中实现，并允许开发人员使用在`window`、`document`和`element`对象上可用的`addEventListener`方法来监听消息。这些对象从`EventTarget`接口获得这个方法，你可能还记得本章前面的内容，它是顶级接口，许多其他本地浏览器对象都是从这个接口继承而来的。我将在第九章中更详细地介绍事件处理。作为第八章的一部分，我们会更详细地介绍 Web 消息 API。

尽管 JavaScript 是使用特定于浏览器的本地 API 的关键，但作为一种语言，它不能与 web 规范本身相混淆。JavaScript 用于在浏览器中与这些 web 规范的实现进行交互，但是语言本身有自己的规范:ECMAScript，我将在下一节对此进行更多的讨论。请注意，它并不依赖于 web，尽管它可以在所有的 Web 浏览器中实现。在某些方面，web API 建立在 JavaScript API 提供的基础之上。`Array`、`Object`、`Function`以及布尔和字符串等原语都在 JavaScript 规范中定义，在浏览器中(以及其他环境中)可用。ECMAScript 规范的这些核心元素被进一步定义为具有额外的属性。例如，`Array`包含一个检索特定项目索引的方法，实现为`indexOf`。`Function`接口包含`apply`或`call`方法，这些方法可以很容易地调用具有备用上下文(值为`this`)的函数以及传递参数。第十二章包含了大量与特定于 JavaScript 的实用函数相关的细节，将它们与 jQuery 的高级包装方法进行了比较。

### 历史和标准化

JavaScript 的故事从 Brendan Eich 开始，他在 1995 年作为 Netscape 的员工，在十天内开发了该语言的第一个工作版本。一种在 Netscape Navigator 中运行的脚本语言将被创建，并被要求“像 Java 一样”。艾希被任命承担这一愿景，并使之成为现实。结果是混合了 C，Self，和 Scheme，和一点 Java 的味道。JavaScript 化身的更多细节可以在 Brendan Eich 的博客中找到。

在正式的标准化过程建立之前，JavaScript 实际上是一种专有语言，只被 Netscape 在其旗舰浏览器中使用。但在 Netscape Navigator 中实现该语言后不久，微软创建了自己的实现 JScript，它首先在 Internet Explorer 3 中引入。JScript 和 Netscape 的 JavaScript 在名称上很相似。微软选择这个名字是为了避免 Java 商标的拥有者可能引起的任何商标纠纷，当时是 Sun Microsystems。

在 JScript 出现后不久，一个正式的语言规范就被起草并在后来被采用。但是缺乏标准化，即使是在相对较短的时间内，已经对网络造成了明显的影响。1996 年末，Netscape 与欧洲计算机制造商协会(ECMA)接洽，以创建一个正式的语言规范。这在一定程度上是由 Netscape Navigator 和 Microsoft Internet Explorer 3 之间的语言实现差异引起的。第一个规范于 1997 年 6 月完成，命名为 ECMA-262，也称为 ECMAScript。该规范目前由 ECMA 技术委员会 39(也称为 TC39)制定，该委员会是一个受委托发展和维护该语言的个人团体。TC39 的成员包括重量级人物，如道格拉斯·克洛克福特、布伦丹·艾奇和耶胡达·卡茨(他也是 jQuery 基金会的成员)。

ECMAScript 语言规范的第一个版本发布于 1997 年，名为“ECMAScript- 262，第一版”在撰写本文时，第 7 版刚刚完成。尽管在语言的整个生命周期中，新规范的发布是不一致的，但从第 6 版开始，每年发布更新规范的概念似乎越来越流行。为了证明这一目标，该规范的第 6 版也被命名为“ECMAScript 2015”，第 7 版被命名为“ECMAScript 2016”，并假设第 8 版将是“ECMAScript 2017”，以此类推。一组“和谐”规范也是讨论的焦点，这个术语的关键似乎与规范的一般顺序有关。版本 4 和更早的版本是不和谐的，而版本 5 和更早的版本是和谐的，这一时期的规范被命名为“和谐”应该注意的是，规范的第 4 版实际上从未完成。相反，它被整合到 ECMAScript 5 中。和谐，在这个上下文中，可能指的是目标和需求，比如“成为更好的写作语言”，以及“保持语言对于临时开发人员的愉悦”语言规范的和谐运动的另一个目标是“建立在 ES5 严格模式的基础上，以避免过多的模式。”换句话说，简化和可用性给语言带来了和谐。在撰写本文时，ECMAScript 3 的浏览器支持包括现有的所有浏览器。所有“现代”浏览器都完全支持 ECMAScript 5。ECMAScript 2015 目前在所有浏览器的大多数当前版本中都有不错的支持。ECMAScript 2016 目前的支持是不稳定的，但当然会随着时间的推移而改善。

---
**脚注**

1. `https://www.w3counter.com/globalstats.php?year=2016&month=6`
2. `http://gs.statcounter.com/#all-comparison-ww-monthly-201404-201606`
3. [`http://stratechery.com/2015/mobile-first/`](http://stratechery.com/2015/mobile-first/)
4. [`www.gartner.com/newsroom/id/2944819`](http://www.gartner.com/newsroom/id/2944819)
5.

[`www.w3.org/TR/html5/embedded-content-0.html#attr-media-autoplay`](http://www.w3.org/TR/html5/embedded-content-0.html#attr-media-autoplay) 6

[`https://developer.apple.com/library/safari/documentation/AudioVideo/Conceptual/Using_HTML5_Audio_Video/Device-SpecificConsiderations/Device-SpecificConsiderations.html`](https://developer.apple.com/library/safari/documentation/AudioVideo/Conceptual/Using_HTML5_Audio_Video/Device-SpecificConsiderations/Device-SpecificConsiderations.html) 7

[`https://code.google.com/p/v8/`](https://code.google.com/p/v8/) 8

[`www.w3.org/DOM/DOMTR`](http://www.w3.org/DOM/DOMTR) 9

[`www.w3.org/TR/1998/REC-DOM-Level-1-19981001/`](http://www.w3.org/TR/1998/REC-DOM-Level-1-19981001/) 10

[`www.w3.org/TR/DOM-Level-3-Core/`](http://www.w3.org/TR/DOM-Level-3-Core/) 11

[`www.w3.org/TR/DOM-Level-2-HTML/`](http://www.w3.org/TR/DOM-Level-2-HTML/) 12

[`http://dev.w3.org/2006/webapi/selectors-api2/`](http://dev.w3.org/2006/webapi/selectors-api2/) 13

[`http://dev.w3.org/csswg/selectors-4/`](http://dev.w3.org/csswg/selectors-4/) 14

[`https://dvcs.w3.org/hg/dom3events/raw-file/tip/html/DOM3-Events.html`](https://dvcs.w3.org/hg/dom3events/raw-file/tip/html/DOM3-Events.html) 15

[`www.w3.org/TR/domcore/`](http://www.w3.org/TR/domcore/) 16

[`www.w3.org/TR/html5/`](http://www.w3.org/TR/html5/) 17

[`www.w3.org/TR/html5-diff/`](http://www.w3.org/TR/html5-diff/) 18

[`www.w3.org/html/wg/drafts/html/master/semantics.html#the-picture-element`](http://www.w3.org/html/wg/drafts/html/master/semantics.html#the-picture-element) 19

[`www.w3.org/TR/FileAPI/`](http://www.w3.org/TR/FileAPI/) 20

[`https://xhr.spec.whatwg.org/`](https://xhr.spec.whatwg.org/) 21

[`www.w3.org/TR/html5/browsers.html#the-history-interface`](http://www.w3.org/TR/html5/browsers.html#the-history-interface) 22

[`www.w3.org/TR/html5/browsers.html#the-history-interface`](http://www.w3.org/TR/html5/browsers.html#the-history-interface) 23

[`https://fetch.spec.whatwg.org`](https://fetch.spec.whatwg.org) 24

[`www.w3.org/Consortium/facts#history`](http://www.w3.org/Consortium/facts#history) 25

[`https://notifications.spec.whatwg.org`](https://notifications.spec.whatwg.org) 26

[`https://wiki.whatwg.org/wiki/FAQ#What_is_the_WHATWG.3F`](https://wiki.whatwg.org/wiki/FAQ#What_is_the_WHATWG.3F) 27

[`www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-getAttribute`](http://www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-getAttribute) 28

[`www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-setAttribute`](http://www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-setAttribute) 29

[`www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-removeAttribute`](http://www.w3.org/TR/REC-DOM-Level-1/level-one-core.html#method-removeAttribute) 30

[`www.w3.org/TR/DOM-Level-2-Core/core.html#ID-ElHasAttr`](http://www.w3.org/TR/DOM-Level-2-Core/core.html#ID-ElHasAttr) 31

[`www.w3.org/TR/DOM-Level-2-Core/core.html#ID-ElHasAttr`](http://www.w3.org/TR/DOM-Level-2-Core/core.html#ID-ElHasAttr) 32

[`www.w3.org/TR/workers/`](http://www.w3.org/TR/workers/) 33

[`www.w3.org/TR/webmessaging/#the-messageevent-interfaces`](http://www.w3.org/TR/webmessaging/#the-messageevent-interfaces) 34

[`www.ecmascript.org`](http://www.ecmascript.org) 35

[`www.ecma-international.org/ecma-262/5.1/#sec-15.4`](http://www.ecma-international.org/ecma-262/5.1/#sec-15.4) 36

[`www.ecma-international.org/ecma-262/5.1/#sec-15.2`](http://www.ecma-international.org/ecma-262/5.1/#sec-15.2) 37

[`www.ecma-international.org/ecma-262/5.1/#sec-15.3`](http://www.ecma-international.org/ecma-262/5.1/#sec-15.3) 38

[`www.ecma-international.org/ecma-262/5.1/#sec-4.3.2`](http://www.ecma-international.org/ecma-262/5.1/#sec-4.3.2) 39

[`www.ecma-international.org/ecma-262/5.1/#sec-15.4.4.14`](http://www.ecma-international.org/ecma-262/5.1/#sec-15.4.4.14) 40

[`www.ecma-international.org/ecma-262/5.1/#sec-15.3.4.3`](http://www.ecma-international.org/ecma-262/5.1/#sec-15.3.4.3) 41

[`www.ecma-international.org/ecma-262/5.1/#sec-15.3.4.4`](http://www.ecma-international.org/ecma-262/5.1/#sec-15.3.4.4) 42

[`www.ecma-international.org/ecma-262/5.1/#sec-10.3`](http://www.ecma-international.org/ecma-262/5.1/#sec-10.3) 43

[`http://handbook.selflanguage.org/4.5/intro.html`](http://handbook.selflanguage.org/4.5/intro.html) 44

[`www.scheme.com/tspl4/intro.html`](http://www.scheme.com/tspl4/intro.html) 45

[`www.oracle.com/technetwork/topics/newtojava/downloads/index.html`](http://www.oracle.com/technetwork/topics/newtojava/downloads/index.html) 46

[`https://brendaneich.com/2008/04/popularity/`](https://brendaneich.com/2008/04/popularity/) 47

[`http://yuiblog.com/blog/2007/01/24/video-crockford-tjpl/`](http://yuiblog.com/blog/2007/01/24/video-crockford-tjpl/) 48

[`www.ecma-international.org/memento/TC39.htm`](http://www.ecma-international.org/memento/TC39.htm) 49

[`http://wiki.ecmascript.org/doku.php?id=harmony%3Aharmony`](http://wiki.ecmascript.org/doku.php?id=harmony%3Aharmony)