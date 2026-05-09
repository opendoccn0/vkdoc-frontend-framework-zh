# 5. 指令

大多数 JavaScript 框架都有其“独特之处”，使其与众不同。而 AngularJS 的独特之处无疑就是指令。能够使用声明式方法来扩充 HTML，使其具备新功能，这一想法极具吸引力。我认为这很大程度上归功于其简洁的外观和直观的语法，但也可能因为它是一种有趣且愉快的客户端 Web 开发方式。在本章中，我将通过介绍内置指令来回顾一些我们已经使用过的内容，同时你也会首次接触到如何创建自定义指令。

在 AngularJS 中，指令本质上是当 AngularJS 框架编译文档对象模型（DOM）时被调用的 JavaScript 函数。关于“编译”DOM 的含义，我将在本章稍后揭开幕后细节时进行说明；但目前你只需知道，当文档加载时，指令会被“附加”到对应的 DOM 元素上。

**提示：** 不要被“编译器”这个词吓到！它只是 AngularJS 用来描述将指令与 HTML 元素关联起来的内部机制的术语。

凭借这一强大概念，AngularJS 允许你创建全新的指令，用于封装逻辑并简化 DOM 操作——这些指令可以修改甚至创造 HTML 中全新的行为。

我们可以用指令做什么？由于指令可以修改甚至创造全新的行为，因此从简单的静态内容可重用块，到具备网络和数据库连接的复杂客户端用户界面，以及介于两者之间的所有场景，指令都能派上用场。内置指令提供了你所期望的一般功能水平——可以说是最基础的指令——而自定义指令则能让你走得更远。唯一的限制就是你的想象力。（当然，你的 JavaScript 技能可能也会对此有所影响！）

当然，AngularJS 远不止指令这一项功能；但指令似乎确实是最主要的吸引力。我希望在本章结束时，你能体会到为何会如此。

## 指令基础

指令长什么样？你无疑会认为到目前为止你已经看到了足够多的例子，足以回答这个问题。但了解到指令可以呈现几种不同的形式，可能会让你感到惊讶。我们以 `ngController` 指令为例。

如你所知，`ngController` 指令看起来像这样：

```
<div ng-controller="myFilterDemoCtrl"></div>
```

这是一种典型的指令声明方式，也是目前为止最常用的指令使用方式：即作为属性使用。这种方法的一个潜在问题是，包含该属性的文档将无法通过 HTML5 合规性验证。如果你或你的组织对此有顾虑，可以改为使用以下方式：

```
<div data:ng-controller="myFilterDemoCtrl"></div>
```

这与我们习惯的方式非常相似，只不过我们在指令名称前加了前缀 `data:`。验证器对此是认可的，因为它采用了创建自定义数据属性的标准方法。

在前两种情况下，我们都是通过属性来调用指令，但这并非唯一选项。以下所有方法在技术上也都是可行的：

- 作为属性：`<span my-directive></span>`
- 作为元素：`<my-directive></my-directive>`
- 作为类：`<span class="my-directive: expression;"></span>`
- 作为注释：`<!-- directive: my-directive expression -->`

我之所以说“技术上可行”，是因为指令的作者可能启用或未启用其指令以所有可能的形式使用。在本章后面我们构建自定义指令时，你会了解更多相关内容。实际上，你不会用到后两种选项，因为它们主要用于较老的浏览器，你在实际项目中也很少见到它们。不过，有多种选择总是好的，而且即使你偶然遇到这些形式，至少也不会感到不知所措了。


### 使用指令

指令很少是孤立存在的。也就是说，指令通常需要与应用程序的其他部分进行通信和交互。这通常通过作用域来实现，正如你在前几章中看到的那样。让我们开始构建一个应用程序的小部分，以展示这一思想的实际应用。

清单 5-1 展示了 `product-detail.html`。这是一个产品选择页面的 HTML 和 CSS 代码。我们将把精力集中在一个令人兴奋的新虚构产品上：AngularJS 袜子。这些神奇的袜子专为温暖 AngularJS 开发者的脚而设计，有多种颜色可供选择。这里的要求是，在客户准备好选择颜色之前，隐藏可用颜色的列表。我们将用来实现这一切的指令是 `ngClick`、`ngHide` 和 `ngController`。

**注意：** 在 Angular 世界中有一个既定惯例，即在书面描述指令时使用驼峰命名法。例如，我们会在前面段落中那样写作 `ngController`。这可能会有点令人困惑，因为在代码中使用指令时，必须使用其短横线分隔的形式。例如，我们会将上述指令编码为 `ng-controller`。当你查看官方 Angular 文档或阅读其他相关主题的书籍时，会看到这一惯例的实际应用。

这段代码的主体是 CSS，它主要是为相关的 `div` 元素设置颜色。你会看到，由于每个 `div` 元素上都放置了 `ng-hide="isHidden"` 指令，页面默认处于颜色列表被隐藏的状态。

#### 清单 5-1. `product-detail.html`，一个基本的产品详情页面

```html
<!DOCTYPE html >
<html ng-app="myAppModule">
<head>
  <title></title>
  <script src="js/angular.js"></script>
  <script src="js/myAppModule.js"></script>
  <style>
    body {
      font-family: "Lucida Grande", "Lucida Sans Unicode", Helvetica, Arial, sans-serif;
    }
    div {
      margin: 20px;
      padding: 20px;
      font-size: 16px;
      color:#ffffff;
    }
    #red {
      background-color: red;
    }
    #green {
      background-color: green;
    }
    #blue {
      background-color: blue;
    }
    #purple {
      background-color: purple;
    }
    #gray {
      background-color: gray;
    }
    #olive {
      background-color: olive;
    }
  </style>
</head>
<body ng-controller="myProductDetailCtrl">
  <h2>AngularJS 袜子</h2>
  <p>用我们 100% 纯羊毛、100% 酷炫的 AngularJS 袜子温暖过冬吧！</p>
  <button ng-click="showHideColors()" type="button">
    {{isHidden ? '显示可用颜色' : '隐藏可用颜色'}}
  </button>
  <div id="red" ng-hide="isHidden">红色</div>
  <div id="green" ng-hide="isHidden">绿色</div>
  <div id="blue" ng-hide="isHidden">蓝色</div>
  <div id="purple" ng-hide="isHidden">紫色</div>
  <div id="gray" ng-hide="isHidden">暗板岩灰</div>
  <div id="olive" ng-hide="isHidden">橄榄绿</div>
</body>
</html>
```

图 5-1 显示了此页面首次加载时的样子。页面上显示了一个产品描述和一个按钮，点击该按钮可以显示或隐藏可用颜色。

![A978-1-4842-0160-2_5_Fig1_HTML.jpg](img/A978-1-4842-0160-2_5_Fig1_HTML.jpg)

**图 5-1.** `product-detail.html` 的默认视图

由于当今屏幕上的可用空间可能非常有限，因此能够隐藏信息并按需提供信息非常有用。图 5-2 显示了点击“显示可用颜色”按钮时的样子。

![A978-1-4842-0160-2_5_Fig2_HTML.jpg](img/A978-1-4842-0160-2_5_Fig2_HTML.jpg)

**图 5-2.** `product-detail.html` 的显示可用颜色视图

这个实现的有趣之处在于逻辑是如何组合的。它很直观，并且没有留下混乱的 JavaScript 代码痕迹。实际上，`product-detail.html` 文件主要是 HTML 和 CSS 代码。当然，某处肯定还有一些 JavaScript 代码。我希望，通过上一章对模块的讲解（以及第二行的 `ng-app="myAppModule"` 指令），你已经知道这些 JavaScript 代码在哪里了。它被放在一个模块文件中。我们现在来看看这个模块（见清单 5-2）。

#### 清单 5-2. `myAppModule.js` 应用程序模块

```javascript
// 创建模块
angular.module('myAppModule', []);

// 用控制器配置模块
angular.module('myAppModule').controller('myProductDetailCtrl', function ($scope) {
  // 默认隐藏颜色
  $scope.isHidden = true;

  // 一个放入作用域的函数，可以切换 isHidden 变量的值
  $scope.showHideColors = function () {
    $scope.isHidden = !$scope.isHidden;
  }
}
);
```

它出奇地短，主要是因为我们实际上并没有自己完成很多繁重的工作。相反，我们专注于管理 `isHidden` 变量的状态。`ngHide` 指令负责处理底层任务的实际实现方式。

正如你现在可能已经预料到的，我们正在利用作用域对象。因此，`isHidden` 变量和 `showHideColors()` 函数可以在指令表达式中使用。这两个操作构成了我们逻辑的“接线”。

看一下清单 5-1 中 `product-detail.html` 文件的以下摘录。你可以看到我们分配给作用域的 `showHideColors()` 函数是如何被 `ngClick` 使用的：

```html
<button ng-click="showHideColors()" type="button">
  {{isHidden ? '显示可用颜色' : '隐藏可用颜色'}}
</button>
```

...以及我们分配给作用域的 `isHidden` 变量是如何被 `ngHide` 使用的：

```html
<div id="red" ng-hide="isHidden">红色</div>
```

**提示：** 提醒一下：在这些 Angular 表达式中无需指定 `$scope` 对象，因为表达式会隐式地与一个作用域关联。例如，在上面的表达式中尝试使用 `$scope.isHidden` 将无法工作。

为什么所有颜色 `div` 默认都是隐藏的？这是因为传递给每个 `div` 上的 `ngHide` 指令的表达式 `isHidden` 的计算结果为 true。非常酷的是，由于 Angular JS 执行的实时更新，每当 `isHidden` 的值发生变化时，`ngHide` 都会相应地做出响应。当然，我们希望它发生变化，这就是我们使用“显示可用颜色”按钮以及 `ngClick` 指令的原因。

该按钮使用了 `ngClick` 指令，我们传递给该指令的表达式是对 `showHideColors()` 函数的调用。正是这个函数调用会改变 `isHidden` 变量的状态，从而导致 `ngHide` 指令的表达式现在计算为 false。因此，颜色 `div` 变得可见。

在按钮的情况下，一个有趣的需求是，我们希望按钮文本在点击时能够自适应。我们使用一种特别有用的技术来实现这一点，该技术可以在 Angular JS 表达式中使用。我指的是下面这行：

```
{{isHidden ? '显示可用颜色' : '隐藏可用颜色'}}
```

这个表达式使用了三元条件运算符。如果你以前没见过，可能会觉得有点奇怪，但实际上它很容易使用。第一部分，即 `?`（问号）之前的部分，必须计算为 true 或 false。如果计算结果为 true，则执行 `:`（冒号）之前的语句；否则，执行之后的语句。在我们的例子中，按钮上显示的文本会根据颜色 `div` 当前是否隐藏而自行更新，因为我们使用 `isHidden` 来驱动结果。



只需少量代码，我们就能获得相当实用的功能。这展示了指令如何产生“1+1>2”的效果。同时，我也希望这能表明，指令可以编写出封装良好、将复杂性隐藏起来的代码。我们还能做得更好，但这将留到本章最后一节讨论自定义指令时再展开。

## 内置指令

在本节中，我们将介绍几个非常实用的内置指令。我们无法在此逐一讲解所有指令，因为那会耗费过多时间。不过，我希望让您了解框架自带的指令集，并举例说明它们的工作方式。我不会过多关注与 HTML 表单相关的指令，因为下一章会专门介绍它们。

### ngBind

大多数时候，你不会直接使用`ngBind`，因为双花括号也能实现相同的功能。例如，以下两段代码在功能上是等价的：

```
<span ng-bind="2+2"></span>
```

```
{{2+2}}
```

`ngBind`和表达式语法都要求 Angular JS 显示给定表达式的值，并在该表达式的值发生变化时相应地更新输出。

既然有表达式，为什么还要费心使用`ngBind`呢？使用`ngBind`方法的一个好处是：如果文档加载需要一些时间，HTML 页面可能会临时向最终用户显示原始的表达式。也就是说，在 Angular JS 有机会编译并显示期望的值之前，用户可能会短暂地看到`{{2+2}}`这样的文字。使用`ngBind`则没有这个恼人的副作用。

你很可能不想放弃使用花括号语法，请继续往下看。`ngCloak`指令就是来救场的。

### ngCloak

如果你的文档加载缓慢，并且注意到原始表达式出现的问题，你不必使用前面提到的`ngBind`方法。你可以改用`ngCloak`。下面展示了该指令的实际用法：

```
<p ng-cloak>{{ 2 + 2 }}</p>
```

这里，我们仅通过声明`ngCloak`（该属性无需赋值）来“隐藏”Angular 表达式。隐藏表达式的原理是，`ngCloak`应用了一条 CSS 规则来隐藏它，不过这种隐藏仅在 Angular JS 确定可以显示求值结果之前有效。

我们很容易想把这个指令添加到`body`元素上，使其应用于整个文档层级，但这通常不是一个好主意。这会抑制浏览器逐步渲染页面的自然行为。相反，更好的做法是将其应用于单个元素。更棒的是，如果你的文档规模不大，不会出现这种不良行为，那就根本不要用它！

### ngInclude

这个方便的指令允许你在文档中嵌入另一个文件的内容。以清单 5-3 中一个非常小的文件为例，我们将其命名为`include-me.html`。

**清单 5-3.** `include-me.html`

```
<p>感谢您访问我们的网站！</p>
```

现在，让我们在`includes-in-action.html`的底部嵌入这个文件的输出内容（见清单 5-4）。

**清单 5-4.** `includes-in-action.html`

```
<!DOCTYPE html>
<html>
<head>
    <title></title>
</head>
<body>
<h1>包含文件演示</h1>
    <p> 您应该会在下方看到被包含文件的内容</p>
    <div ng-include="'include-me.html'"></div>
</body>
</html>
```

这个指令很容易使用，但对于 Angular JS 初学者来说有一个潜在痛点。请注意，`ngInclude`期望提供一个 Angular JS 表达式。记住，Angular JS 表达式是 JavaScript 的子集，遵循所有常规规则。字符串必须用单引号或双引号括起来。由于 Angular JS 表达式本身是用双引号括起来的，因此你在其中提供的字符串必须用单引号。这就是我们使用`"'include-me.html'"`的原因。直接使用`"include-me.html"`是行不通的。

**注意**

`ngInclude`指令还有其他选项，我将在第 9 章讨论动画时进一步介绍。

### ngShow 和 ngHide

`ngShow`指令将显示或隐藏定义它的 HTML 元素。通过添加或移除一个名为`ng-hide`的预定义 AngularJS 类来实现元素的显示或隐藏。在以下示例中，只有当`$scope.correctAnswer`为`true`时，`p`元素才会被显示。

```
<p ng-show="correctAnswer">这个答案是正确的！</p>
```

如果假设`$scope.correctAnswer`为`false`；查看 HTML 页面的源代码会发现，AngularJS 框架已经将`ngHide`类添加到了`p`元素上。

```
<p ng-show="isCorrectAnswer" class="ng-hide">这个答案是正确的！</p>
```

`ng-hide`类非常简单，仅仅是一个 CSS 规则，如下所示。

```
.ng-hide{
  display: none !important;
}
```

正如你可能想到的，`ngHide`指令的作用恰好相反。下面的示例通过换一种提问方式，实现了与前一个示例相同的结果。这里，当`$scope.correctAnswer`不为`true`时，`p`元素内的文本被隐藏。

```
<p ng-hide="!correctAnswer">这个答案是正确的！</p>
```

### ngRepeat

`ngRepeat`指令绝对是最有用的内置指令之一。本质上，它是一个循环结构，为集合（例如数组）中的每个项目实例化一次模板。它还提供了一些有用的内置变量，如表 5-1 所示。

**表 5-1.** `ngRepeat` 内置变量

| 变量名 | 类型 | 描述 |
| --- | --- | --- |
| `$index` | Number | 重复元素的迭代器偏移量 (0..length-1) |
| `$first` | Boolean | 如果重复元素是迭代器中的第一个，则为 True |
| `$middle` | Boolean | 如果重复元素位于迭代器的第一个和最后一个之间，则为 True |
| `$last` | Boolean | 如果重复元素是迭代器中的最后一个，则为 True |
| `$even` | Boolean | 如果迭代器位置 `$index` 是偶数，则为 True (否则为 false) |
| `$odd` | Boolean | 如果迭代器位置 `$index` 是奇数，则为 True (否则为 false) |

让我们看一段代码清单（清单 5-5），它演示了`ngRepeat`以及其中一些内置变量的用法。

**清单 5-5.** 使用`ngRepeat`及部分内置变量

```
<h2>我最喜欢的城市</h2>
<div ng-repeat="city in ['Liverpool','Perth','Sydney','Dublin','Paris']">
    {{$index}}. {{city}}
    {{$first ? '(这是第一行)' : ''}} {{$last ? '(这是最后一行)' : ''}}
</div>
```

输出结果如图 5-3 所示。`$index`变量提供了行号，我们使用`$first`和`$last`来根据条件分别输出是否位于第一行或最后一行。理解这个`ngRepeat`示例最关键的一点，是我们提供给它的表达式的格式。

`"city in ['Liverpool','Perth','Sydney','Dublin','Paris']"`

这种格式遵循“变量 in 集合”的模式。我选择“city”作为变量名，集合是城市数组。关于`ngRepeat`的另一件重要事情是，它在每次循环时都会创建一个新的作用域对象，每个作用域对象都与控制器自身的`$scope`对象完全不同。事实上，这就是为什么像`$index`和`city`这样的变量可以有不同值的原因。

![A978-1-4842-0160-2_5_Fig3_HTML.jpg](img/A978-1-4842-0160-2_5_Fig3_HTML.jpg)

**图 5-3.** 使用`ngRepeat`进行循环



## 事件处理指令

我们已经见过 `ngClick`，不过 Angular JS 还提供了类似的指令来处理常见的浏览器事件，例如 `ondblclick`、`onblur`、`onfocus` 和 `onsubmit`。每个指令的工作方式基本符合你的预期，并且命名格式相同。因此，针对我刚刚提到的事件列表，我们会有相应的 Angular JS 版本：`ngDblclick`、`ngBlur`、`ngFocus` 和 `ngSubmit`。

你不必非得使用这些指令，因为 Angular JS 绝不会阻止你使用常规的 JavaScript 事件处理器。然而，通常建议你使用它们，尤其是如果你想保持在 Angular JS 框架内。例如，常规事件与其 Angular JS 对应版本的一个重大区别在于，后者接受 Angular JS 表达式。这意味着你可以访问隐式可用的 `$scope` 对象以及其他内容。

## 使用 API 文档

这里能覆盖的指令远比我所能列举的要多，不过所有指令都在 [`https://docs.angularjs.org/api/ng/directive/`](https://docs.angularjs.org/api/ng/directive/) 上有完善的文档。这份文档相当不错，尽管有时会略显简洁。熟悉它非常值得。以下是关于其通常呈现方式的一个简要指南（见表 5-2）。

**表 5-2.** 在线 API 文档提供的信息

| 指令名称与概述 | 指令的名称，例如：`ngRepeat` |
| --- | --- |
| 指令信息 | 额外信息，例如可能影响指令行为的优先级 |
| 用法 | 这对应于我们关于指令如何使用的讨论。例如，有些指令只能作为属性使用。 |
| 参数 | 告诉你参数应该是 Angular JS 表达式、字符串还是其他值。 |
| 示例 | 该指令的简要使用示例 |

我希望我能说所有答案都能在 API 文档中找到，但我在在线论坛中看到的许多问题确实在这里很容易找到。如果你遇到问题，或者只是想查找更多指令，它绝对应该成为你寻求帮助的首选之地。

## 创建自定义指令

虽然内置指令很多，但有时你还是需要构建自己应用特定的指令。在本节中，我们将看一个示例，帮助你快速掌握如何做到这一点的基础知识。自定义指令一开始可能看起来有些令人生畏，主要是因为它涉及很多活动部件。

我的目标是让你快速掌握基础知识，并在你需要时为你处理更高级的方面打下良好基础。为此，我们将创建一个自定义指令，命名为 `colorList`。这个指令将封装我们在清单 5-1 中看到的大部分代码。回顾一下，该代码生成了一个颜色选择列表，可以通过按钮激活和停用。清单 5-6 展示了如何在 `product-detail.html` 文件中使用这个指令。

**清单 5-6.** 使用中的 `colorList` 指令

```
<!DOCTYPE html >
<html ng-app="myAppModule">
<head>
   <title>一个自定义指令</title>
   <script src="js/angular.min.js"></script>
   <script src="myAppModule.js"></script>
</head>
<body ng-controller="myDemoCtrl">
   <h2>AngularJS 袜子</h2>
   <p>用我们 100% 纯羊毛、100% 酷炫的 AngularJS 袜子温暖过冬！</p>
     <div color-list colors="colorsArray"></div>
</body>
</html>
```

如你所见，使用这个指令非常容易。它的外观和行为与 `product-detail.html` 相同。它包含一个用于显示和隐藏可用颜色的按钮，但我们不再像之前那样使用手动制作的 `div` 元素来硬编码颜色，而是通过一个 `colors` 属性使这个指令更具可复用性。这允许我们传入一个颜色数组，以便根据具体情况决定使用哪些颜色。

与过滤器和控制器一样，指令在模块上进行配置。让我们看看这是如何工作的（见清单 5-7）。它应该看起来相对熟悉。

**清单 5-7.** 配置一个指令

```
myAppModule.directive('colorList', function () {
    return {
        restrict: 'AE',
        template:
              "<button ng-click='showHideColors()' type='button'>"
            + "{{isHidden ? '显示可用颜色' : '隐藏可用颜色'}}"
            + "</button><div ng-hide='isHidden' id='colorContainer'>"
            + "</div>"
        }
});
```

我们将在此基础上继续构建，直到我们的指令完全实现，但现在，让我们关注清单 5-7 中实现的内容。通过模块上的 `directive` 方法，我们向 Angular JS 框架注册了一个指令。我们通过第一个参数将这个指令命名为 `colorList`。第二个参数是一个匿名函数，它返回一个指令定义对象。这是一个普通的 JavaScript 对象，我们需要用各种属性来配置它，以告诉 Angular JS 关于我们指令的一切。到目前为止，我们只配置了 `restrict` 和 `template` 选项。让我们先处理 `restrict`。

### `restrict` 选项

`restrict` 选项用于指定指令的调用方式。如你之前所见，有四种不同的方式可以调用指令。这对应于 `restrict` 的四个有效选项。

表 5-3 提供了每个有效选项的示例。由于我们的指令使用了值 `AE`，这意味着它可以作为属性或元素调用。正如我本章前面提到的，你不会用到最后两个选项 `C` 和 `M`，它们主要存在于支持更旧浏览器的场景中。

**表 5-3.** 有效的 `restrict` 选项

| 选项 | 示例 |
| --- | --- |
| `A` | `<span color-list ></span>` |
| `E` | `<color-list></color-list>` |
| `C` | `<span class="color-list"></span>` |
| `M` | `<!-- directive: color-list -->` |

何时应该使用元素，何时应该使用属性？两者皆可，最终结果相同。然而，Angular 团队建议，在创建控制模板的组件时使用元素，在向现有元素添加新功能时使用属性。



### `template` 选项

顾名思义，`template`选项允许你定义一个模板。默认情况下，该模板会被追加到你的指令声明中（不过还有一个`replace`选项，允许你完全替换指令所在的元素）。让我们来看一下我作为`template`选项值提供的 HTML 代码。我在清单 5-8 中再次展示了这段代码，但这次去掉了字符串引号，以便于阅读。

**清单 5-8.** `template`选项的值

```
<button ng-click='showHideColors()' type='button'>
{{isHidden ? 'Show Available Colors' : 'Hide Available Colors'}}
</button>
<div ng-hide='isHidden' id='colorContainer'></div>
```

你会认出其中的按钮及其内部的表达式。而 id 为`colorContainer`的`div`是新增的。这是因为我们将放弃手动硬编码颜色`div`的方式，转而根据数组值动态地将它们追加到这个`div`中。我们很快就会看到实际效果。

> **提示**  
> 为了方便，我把所有内容都放在了一起，但模板还有一个额外的选项可以使用`templateUrl`选项。这允许你将模板的源代码移到一个单独的文件中。然后通过 Ajax 加载该文件。对于较长的模板，这通常比使用`template`选项更好，因为你只需提供这个文件的 URL。

这里需要特别注意的是，模板包含了 Angular JS 代码，例如`ng-click`指令和渲染按钮文本的表达式。因此，你的模板可以根据需要设计得简单或复杂。

在介绍了`restrict`和`template`之后，我们现在需要一种方法来告诉 Angular JS 我们的底层逻辑。这个逻辑之前出现在我们的控制器函数中，但现在我们需要将它封装在这个自定义指令内部。一种方法是使用`link`选项。

### `link` 选项

你分配给`link`选项的函数是主要操作发生的地方。这个函数可以访问当前作用域（默认情况下）和声明了指令的元素（在这个例子中是`div`元素）。为了清晰起见，让我们精确地列出我们希望这个指令实现的功能。这将有助于更容易地理解实现逻辑背后的原理。该指令应执行以下操作：

-   在页面上添加一个按钮。这个按钮将作为切换开关，用于显示和隐藏颜色列表。
-   默认情况下，颜色列表应处于隐藏状态。
-   颜色应显示为`div`元素，这些元素可以根据对应颜色的字符串数组来显示颜色和颜色名称。
-   颜色列表应是一个包含 CSS 颜色名称值的数组。这个数组应在指令内部可用。

我们需要一个`link`函数来实现除第一个要求之外的所有要求。第一个要求已经满足，因为按钮是在我们通过`template`选项分配的 HTML 中定义的。第二个要求已部分满足，但仍需完善。我说部分满足，是因为模板中也有`colorContainer div`，它将是我们颜色列表的父容器。这个`div`使用了`ngHide`指令。

清单 5-9 展示了我们的`link`函数。这个函数完成了我们前面列出的要求。稍后我会将该函数与我们自定义指令的其余部分放在一起说明，但现在，先看看你是否能找出这里发生了什么。

**清单 5-9.** `link`函数

```
link: function ($scope, $element) {
    // 设置隐藏/显示的默认状态
    $scope.isHidden = true;

    // 添加管理隐藏/显示状态的函数
    $scope.showHideColors = function () {
        $scope.isHidden = !$scope.isHidden;
    }

    // DOM 操作
    var colorContainer = $element.find('div');
    angular.forEach($scope.$parent.colorsArray, function (color) {
        var appendString = "<div style='background-color:" + color + "'>" + color + "</div>";
        colorContainer.append(appendString);
    });
}
```

关于`link`函数，首先要注意到的是，我们可以访问定义指令的元素和一个作用域对象（通过函数接收的`$element`和`$scope`参数）。这些是由框架自动注入到我们函数中的。

该函数的第一部分逻辑只是设置指令的默认状态，使得颜色列表处于隐藏状态。接下来，我们将`showHideColors()`函数附加到作用域上。注释“DOM 操作”下方的下一部分逻辑才是指令的真正核心。

我们想要动态地向`colorContainer div`添加`div`元素，因此我们创建了一个名为`colorContainer`的变量。为此，我们使用了以下语句：

```
var colorContainer = $element.find('div');
```

如果你以前使用过 jQuery，这看起来可能很熟悉。这是因为`$element`是一个 jQuery 包装的元素，因此可以使用 jQuery 方法，例如`find()`和`append()`。

> **注意**  
> 默认情况下，Angular JS 使用 jqLite。这是 jQuery 的精简版，只包含最基本的功能。如果你为完整版的 jQuery 添加了脚本引用，Angular 会自动使用这个版本，而不是 jqLite。如果你渴望了解 jqLite 提供了哪些功能，可以查看这里：[`docs.angularjs.org/api/ng/function/angular.element`](https://docs.angularjs.org/api/ng/function/angular.element)。

获取到`colorContainer`的引用后，我们现在可以通过为数组中的每种颜色附加一个`div`来创建颜色列表。我们通过使用方便的`angular.forEach`方法循环遍历颜色数组，并在每次循环时通过`append`来构建颜色列表。


好的，作为一名高级文档工程师和翻译员，我将严格遵循您的注意事项，对给定的英文文本进行翻译。

以下是翻译后的中文版本：


### 处理后的文本

在`forEach`循环中，我们通过创建一个`div`元素（作为字符串值）来执行`append`操作，该元素使用当前数组项（CSS 颜色名称）构建。它既用作`background-color` CSS 规则的值，也用作显示在`div`中的文字内容。

```
var appendString = "<div style='background-color:" + color + "'>" + color + "</div>";
```

```
colorContainer.append(appendString);
```

使用该指令的 HTML 页面以及包含指令和控制器代码的模块分别如清单 5-10 和清单 5-11 所示。

#### 清单 5-10. `product-detail.html`，修改后使用自定义指令

```
<!DOCTYPE html >

<html ng-app="myAppModule">

<head>

<title></title>

<script src="https://ajax.googleapis.com/ajax/libs/angularjs/1.2.21/angular.min.js"></script>

<script src="/compass/src/js/myAppModule.js"></script>

<style>

#colorContainer div {

color: white;

text-transform: uppercase;

width: 200px;

padding: 10px;

margin:5px;

border-radius: 5px;

-moz-border-radius: 5px;

}

</style>

</head>

<body ng-controller="myDemoCtrl">

<h2>AngularJS Socks</h2>

<p>Keep warm this winter with our 100% wool, 100% cool, AngularJS socks!</p>

<div color-list colors="colorsArray"></div>

</body>

</html>
```

#### 清单 5-11. 包含我们指令注册和控制器的应用程序模块

```
// declare a module

var myAppModule = angular.module('myAppModule', []);

myAppModule.controller('myDemoCtrl', function ($scope) {

$scope.colorsArray = ['red', 'green', 'blue', 'purple', 'olive']

}

);

myAppModule.directive('colorList', function ($compile) {

return {

restrict: 'AE',

template: "<button ng-click='showHideColors()' type='button'>"

+ "{{isHidden ? 'Show Available Colors' : 'Hide Available Colors'}}"

+ "</button><div ng-hide='isHidden' id='colorContainer'>"

+ "</div>",

link: function ($scope, $element) {

// set default state of hide/show

$scope.isHidden = true;

// add function to manage hide/show state

$scope.showHideColors = function () {

$scope.isHidden = !$scope.isHidden;

}

// add colors divs to the document

var colorContainer = $element.find('div');

angular.forEach( $scope.colorsArray , function (color) {

var appendString = "<div style='background-color:" + color + "'>" + color +   "</div>";

colorContainer.append(appendString);

});

}

};

});
```

这对第一个指令来说还不错——尽管我想你会同意这里涉及的步骤相当多！为了保持简单，我使用内联样式设置了背景颜色，但你可能希望创建一个带有类的样式表并在这里使用该类。在大多数情况下，这无疑是更好的实践。自定义指令是一个值得用一整本书来讨论的话题。尽管如此，即使通过这个简短的介绍，你也可以构建各种可重用的逻辑和用户界面组件。我鼓励你进一步探索这个主题，也许可以利用一些在线教程或 Adam Freeman 的优秀著作《Pro AngularJS》（Apress, 2014）。

## 总结

AngularJS 中的指令非常强大，但完全理解其背后的所有过程可能需要一些时间——特别是在创建自定义指令时。在本章中，你第一次很好地了解了指令的许多方面，并且我希望你在这基础上为后续的探索打下了坚实的基础。

在下一章中，我们将探讨 AngularJS 另一个真正出彩的领域：HTML 表单。虽然 HTML 表单本身并非 AngularJS 的特性，但你会欣赏到 AngularJS 如何使它们变得更加愉快和高效。

