# 6. 使用表单

自 90 年代中期引入以来，HTML 表单将一个基本静态的万维网转变为商业场所和丰富的交互与娱乐源泉。最初，HTML 表单在功能上受限且笨拙，但规范不断演进，开发者也学会了解决各种问题。今天，在很大程度上要归功于 AngularJS 这样的框架，HTML 表单成为基于 Web 的应用程序现在能够与传统桌面应用程序相抗衡的根本原因。更简洁地说：HTML 表单不容忽视！

在本章中，我们将探讨如何将 AngularJS 与表单结合使用，以及如何执行模型绑定和数据验证等任务。幸运的是，AngularJS 并不要求你从头开始学习表单，因为它只是简单地增强了表单已有的工作方式，尽管这些增强有时并不明显或直观。然而，在深入讨论之前，让我们先简要回顾一下标准表单提供了什么。

## HTML 表单概述

我可能会用几章来介绍表单，但我不打算这么做，因为我们的重点显然是 AngularJS。然而，我这里提供的是一个相对简短的要点回顾。如果你已经掌握了表单，可以跳过。

**注意**

AngularJS 在处理表单时依赖于一些相对较新但支持良好的 HTML5 特性。如果你担心旧版浏览器，在测试时应特别注意表单的行为。

### form 元素

`form`元素本身是一个很好的起点。该元素整体定义了表单，并且是告诉浏览器在用户按下`submit`按钮后该做什么的负责机制。例如，它应该将收集到的数据发送到哪里，以及应该使用什么方法发送这些数据？它分别通过`action`和`method`属性来实现这一点。

```
<form name="myForm" action="myserver/someaction" method="post">

  ...

</form>
```

前面代码片段中的表单配置为使用`post`方法，并将数据提交到`myserver/somescript.php`。除了设置这些值的`method`和`action`属性外，还有一个`name`属性，我们将其设置为`myForm`。在 AngularJS 中，`name`属性很可能比`form`元素的其他属性重要得多。这是为什么呢？简而言之，是因为开发者倾向于使用 Ajax 向服务器发送数据，并且通常不依赖`form`元素的属性来确定 Ajax 操作的执行方式。（我将在下一章进一步讨论这一点。）在表单上设置名称将使你能够访问一些非常有价值的 AngularJS 特性，我们稍后将进行探讨。

**提示**

Ajax 是一组组合使用的技术。然而，JavaScript 开发者通常使用这个术语来指代使用 JavaScript 在浏览器和服务器之间异步交换数据，以避免页面完全重新加载。

当然，表单如果没有嵌套在其中的与`form`相关的元素是没有用的，所以我们接下来看看这些元素。我们将从非常通用的`input`元素开始。

### input 元素

`input`元素是表单的主力。你可以使用它创建文本字段、复选框、单选按钮等。这一切都取决于你为其`type`属性指定的值。其可能的值包括以下内容：

`button`

`checkbox`

`file`

`hidden`

`image`

`password`

`radio`

`reset`

`submit`

`text`

接下来，我们将看看这些属性中最常用的一些。

#### button

这是一个简单的可点击按钮，如果单独使用，它实际上什么也不做。它通常与 JavaScript 一起使用来实现某种自定义行为。以下是创建方法：

```
<input name="save-button" type="button" value="Click me"/>
```



#### `submit`

这是一个按钮。不过，与`button`不同，它内置了相关功能。`submit`按钮会触发浏览器收集并提交表单的所有数据，并将其发送到目标位置。该目标位置是`form`元素上声明的`action`属性的值。这里重要的一点是，只有存放`submit`按钮的表单内的数据才会被发送到目标位置。考虑到一个页面上可以有多个表单，这完全合乎逻辑。其形式如下：

`<input type="submit" name="submit" value="Register"/>`

是`value`属性决定了按钮上显示的文本。`name`属性可用作引用。例如，在表单提交后，你可以在 JavaScript 代码或服务器端处理逻辑（如 PHP 脚本）中使用它。这个属性适用于所有`form`元素，并且在每种情况下都起着相同的作用。

#### `text`

作为迄今为止最常用的输入类型，`text`输入创建一个单行文本框，用户可以在其中输入文本。其形式如下：

`<input placeholder="First Name" type="text" name="first-name" size="20"/>`

在此示例中，我使用了`placeholder`属性来创建关于此字段预期值的提示。使用`placeholder`可以非常有效地利用可用屏幕空间，因为它可以替代标签。`size`属性决定了字段的宽度。我很少使用这个属性，因为我倾向于使用 CSS，这样能提供更高的精确度和控制力。以下是使用这种方法的一个示例：

`<input placeholder="First Name" type="text" name="first-name" style="width: 220px;"/>`

在这里，我使用了`style`属性来内联一个 CSS 规则，并将宽度属性设置为 220 像素。像这样内联 CSS 规则适合演示，但当然，你可以（并且可能应该）为所有 CSS 规则使用专用的样式表。

> **注意**
> 
> 我之前提到过，`placeholder`属性可以非常有效地利用可用屏幕空间。然而，它可能会产生可访问性问题。通常，使用`label`元素是更好的方法。`label`元素（将在本节后面介绍）在浏览器中的支持也更好。

#### `checkbox`

如果你希望用户用是或否、真或假或其他两种状态的值来回应，`checkbox`就是你需要的输入类型。唯一可能的操作是选中或取消选中该复选框。其形式如下：

`<input type="checkbox" name="chknewsletter" value="opt-in-newsletter"/>`

`value`属性决定了发送到服务器的值。例如，你可以将值设置为`opt-in-newsletter`，这个字符串值将作为被选中的值发送到服务器。

下面是另一个几乎相同的示例。在这种情况下，我们添加了`checked`属性，这样复选框默认就会处于选中状态。

`<input type="checkbox" name="chknewsletter" value="opt-in-newsletter" checked />`

#### `password`

`password`字段与标准文本输入非常相似。它看起来像这样：

`<input type="password" name="pin" id="pin">`

`password`输入的不同之处在于，输入其中的字符在浏览器中会被屏蔽，以防止旁人窥探。

#### `radio`

`radio`按钮控件可能是最棘手的输入类型。它得名于老式收音机，那些收音机使用按钮而不是旋钮（或像现代收音机那样的扫描功能），通过一系列预先调谐到特定电台的按钮来切换电台。按下其中一个按钮会导致任何其他按下的按钮弹回。网页上的单选按钮也是如此；也就是说，在任何给定时间，你只能“按下”或选择一个按钮。

不过，要使这个系统生效，你希望用户从中选择的组中的每个`radio`按钮必须具有相同的名称。在清单 6-1 中，你可以看到每个`radio`按钮都被赋予了`"station"`这个名称。

**清单 6-1\. 一组 `radio` 按钮**

`<div>`

  `<input type="radio" name="station" id="rad1" value="triple-m"/> <label for="rad1">Triple M</label>`

`</div>`

`<div>`

  `<input type="radio" name="station" id="rad2" value="today-fm"/> <label for="rad2">Today FM</label>`

`</div>`

`<div>`

  `<input type="radio" name="station" id="rad3" value="abc-news"/> <label for="rad3">ABC News</label>`

`</div>`

`<div>`

  `<input type="radio" name="station" id="rad4" value="triple-j"/> <label for="rad4">Triple J</label>`

`</div>`

需要特别注意的一点是，虽然每个`name`属性的值相同，但`value`属性却不同。由于用户实际上不会在`radio`按钮中输入任何文本（这显然不可能），因此必须有一种方法来为每个按钮赋予含义。

与`name`属性不同，`id`属性应该是唯一的。在这里，`label`元素通过其`for`属性将自己与其所标注的输入关联起来。我们将在本节末尾再次讨论`label`元素。

### `textarea`元素

`textarea`元素与`text`输入类似，但它允许用户输入多行文本，而不是单行文本。这使得它非常适合输入大量文本。与`input`元素不同，`textarea`元素有一个开始标签`<textarea>`和一个结束标签`</textarea>`，其中只允许包含文本内容。

`<textarea name="description"></textarea>`

通过使用`cols`和`rows`属性，可以轻松更改`textarea`元素的大小。你可以想象，这些属性分别指定了水平输入行数（行数）以及以列数表示的`textarea`宽度。

`<textarea name="description" rows="4" cols="50" ></textarea>`



### `select` 元素

`select` 元素是系列 `option` 元素的容器。这些 `option` 元素在浏览器中显示为下拉列表。除非使用 `multiple` 属性，否则此控件只允许用户从选项列表中选择一项。请看清单 6-2，它展示了两个 `select` 元素，一个指定了 `multiple` 属性，另一个则没有指定。

**清单 6-2.** 两个非常相似的 `select` 元素，两种截然不同的结果

```
<!-- 呈现为一个下拉列表 -->
<select name="favorite-food" id="favorite-food">
    <option>鸡蛋</option>
    <option>鱼</option>
    <option>面包</option>
</select>

<!-- 呈现为一个完整列表 -->
<select name="favorite-food" id="favorite-food" multiple>
    <option>鸡蛋</option>
    <option>鱼</option>
    <option>面包</option>
</select>
```

这两个元素几乎相同。唯一的区别是第二个 `select` 元素使用了 `multiple` 属性。图 6-1 展示了渲染后的列表。

![A978-1-4842-0160-2_6_Fig1_HTML.jpg](img/A978-1-4842-0160-2_6_Fig1_HTML.jpg)

**图 6-1.** 带与不带 `multiple` 属性的列表

通常会将 `select` 元素设置成其第一个选项作为用户提示。例如，清单 6-3 中的 `select` 元素使用其第一个 `option` 来显示 "选择你最喜欢的食物"。

**清单 6-3.** 使用第一个 `option` 元素作为提示

```
<select name="favorite-food" id="favorite-food">
    <option value="">选择你最喜欢的食物</option>
    <option value="eggs">我爱鸡蛋！</option>
    <option value="fish">鱼是我的最爱！</option>
    <option value="bread">面包最棒了！</option>
</select>
```

关于清单 6-3，需要重点注意的一点是它使用了 `value` 属性。如果用户选择了 "我爱鸡蛋！"这个选项，那么提交给服务器的值将是 "eggs"。用作提示的 `option` 的值是一个空字符串。这只是一种表示方式，说明该选项并非真正可选，而只是为用户提供指引。

当然，关于 `select` 元素乃至整个表单还有很多内容可讲，但我希望本节内容能给你一个简要的介绍（或者重新激活那些差点就要彻底干涸消失的知识！）。

### `label` 元素

`label` 元素为 `input` 元素定义标签。此元素可提升可用性，因为它会与其所指的输入元素建立连接。因此，例如屏幕阅读器可以更好地辨别你提供的标签文本与输入字段相关。另一个好处是，标签还能帮助用户更精准地点击与其关联的输入元素，因此复选框和单选按钮会更容易点击，因为现在可以通过点击标签本身来激活它们。

在接下来的示例中，你可以看到这种连接是通过在 `for` 属性上指定一个与输入元素的 `id` 属性值匹配的值来实现的。在此例中，两者都使用了 `first-name`。

```
<label for="first-name">输入您的名字</label>
<input type="text" name="first-name" id="first-name" size="20"/>
```

这是另一个示例，这次使用了复选框。

```
<label for="terms">我同意条款和条件</label>
<input type="checkbox" name="terms" id="terms" value="agree">
```

只需点击 "我同意条款和条件" 这段文字即可激活此复选框。如果我们没有使用 `label`，而是选择了其他元素（如 `p` 或 `div`），用户就必须直接点击复选框本身。

### 模型绑定

当我们谈到绑定时，实际上是指以一种使事物保持相互同步的方式连接它们。我们这里讨论的是哪些事物呢？例如，我们可以将一个名为 `firstName` 的模型属性绑定到一个文本输入框。这种绑定将在两者之间建立一种特殊关系，使文本输入框显示模型属性的值，同时模型属性存储文本输入框的值。

然而，它远不止如此，因为它是双向且近乎实时工作的。如果你更改了文本输入框中的值，模型属性会立即更新自身以反映这个新值。如果你更改了模型属性的值，文本输入框中的值也会立即更新自身以显示这个新值。由于这一切都是近乎实时发生的，因此更改会立即在用户界面中可见。

> **注意：** AngularJS 的模型绑定发生在一个称为摘要循环的过程中。简单来说，每当 AngularJS 监视的值发生变化时，就会触发摘要循环。我在这里使用“近乎实时”这个术语，是因为这个过程虽然很快，但从技术上讲并非“实时”。在某些高级用例中，这种细微差别很重要。

那么，如何建立一个模型属性（如 `firstName`）与文本输入框之间的绑定呢？嗯，得益于 `ngModel` 指令，这出奇地简单。

```
<input type="text" name="firstName" ng-model="firstName" />
```

在这里，我们在输入元素上使用 `ngModel` 指令来定义一个双向绑定。因为我们指定 `firstName` 作为 `ngModel` 指令的值，所以它连接到了同名的模型属性上。这个过程一个非常重要的方面是，它都是针对当前作用域进行的。在这个特定（且常见）的场景中，它将是控制器中使用的作用域对象。当 `firstName` 绑定到文本输入框时，实际绑定的是 `$scope.firstName`。正如本书前面所讨论的，在 AngularJS 表达式中，作用域引用是隐式的。

让我们看看清单 6-4，并观察一些模型绑定的实际应用。以下是控制器代码：

**清单 6-4.** 在作用域上设置一些模型属性

```
angular.module("myapp", [])
.controller("MyController", function ($scope) {
    var person = {
        firstName: "吉米",
        age: 21,
        address: {
            street: '萨姆维尔路 16 号',
            suburb: '肯尼迪港',
            state:  '西澳大利亚州'
        }
    }
    $scope.person = person;
});
```

现在让我们看看清单 6-5，它展示了一段使用此控制器和模型的 HTML 代码。

**清单 6-5.** `ngModel` 的实际应用

```
<div ng-app="myapp">
    <div ng-controller="MyController">
        <form name="theForm">
            <input type="text" name="firstName" ng-model="person.firstName" /><br/>
            <input type="text" name="firstName" ng-model="person.address.street" />
        </form>
        <p>
            名字是：  {{person.firstName}} <br/>
            街道名是： {{person.address.street}}
        </p>
    </div>
</div>
```

清单 6-4 和清单 6-5 展示了绑定的通用原则在实践中的应用。请特别关注我们绑定到一个包含嵌套对象的模型属性（`person` 对象的 `address` 属性，它本身也是一个对象）这一事实。两个文本输入框都正确地反映了这种层级结构，如代码清单中的粗体所示。

更正式地说，我在本节中讨论的内容被称为双向绑定。之所以进行这种区分，是因为 AngularJS 也支持单向绑定。你已经使用过单向绑定了，并且在清单 6-5 中就有应用。单向绑定出现在以下代码片段中：

```
名字是：  {{person.firstName}} <br/>
街道名是： {{person.address.street}}
```


好的，作为一名高级文档工程师和翻译员，我已经根据您提供的格式要求和注意事项，将以下英文文本翻译成了中文。


我们之前已经见过这种类型的绑定，不过当时并没有实际使用“单向绑定”这一术语。我所说的单向绑定究竟是什么意思？理解这一点的一个简单方法是考虑：用户无法更改以纯文本内容形式输出的值。这与输出到文本输入框和其他可编辑`form`元素的值形成了鲜明对比。AngularJS 处理纯文本输出时工作量较小，因为它不必管理双向的关系。因此，这被称为单向绑定。AngularJS 不会浪费资源来监控静态内容的更改。

实际上，作为双花括号语法的一种替代方案，你可以使用`ngBind`指令。将前面的代码片段用`ngBind`重写后，如下所示：

`First name is:`  `<span ng-bind="person.firtName"></span> <br/>`

`Street name is:` `<span ng-bind=" person.address.street "></span>`

双花括号的方法更自然易读，并且比`ngBind`方法需要更少的输入。然而，`ngBind`可能很有用，因为它类似于上一章讨论过的`ngCloak`指令，即内容只在 AngularJS 加载完成后才可见。

关于 AngularJS 在缺少关联模型属性时如何处理绑定，这里有一个很好的知识点：如果你在`ngModel`指令中引用了某个模型属性，而该属性实际上并不存在，AngularJS 会为你创建它。请查看清单 6-6 和清单 6-7，然后我们将快速讨论这揭示了关于绑定过程的哪些信息。

**清单 6-6\. 隐式模型绑定——HTML 代码**

```
<div ng-app="myapp" ng-controller="MyController">
  <form name="theForm">
    <div>
      <input type="text" name="firstName" ng-model="firstName"> <br/>
      <input type="button" value="Show first name" ng-click="showFirstName()"/>
    </div>
  </form>
</div>
```

以下是关联的控制器代码：

**清单 6-7\. 隐式模型绑定——控制器代码**

```
angular.module("myapp", [])
  .controller("MyController", function ($scope) {
    $scope.showFirstName = function(){
      alert("Name is: " + $scope.firstName);
    }
  });
```

与清单 6-4 和清单 6-5 不同，清单 6-7 中的控制器没有为我们的视图模板创建模型。然而，正如你在清单 6-6 中所见，我们在`ngModel`指令中清楚地引用了名为`firstName`的模型属性。此外，当按下`Show first name`按钮时，我们还会向用户显示它的值。`firstName`模型属性是何时以及如何被创建的呢？

AngularJS 在遇到文本`input`元素上的`ngModel`指令时为我们创建了这个模型属性。更准确地说，是在它遇到一个可以绑定的值时创建的。当页面首次加载时，你可以单击`Show first name`按钮，你会得到如图 6-2 所示的结果。

![A978-1-4842-0160-2_6_Fig2_HTML.jpg](img/A978-1-4842-0160-2_6_Fig2_HTML.jpg)

**图 6-2.**
一个空的文本输入框——没有可绑定的内容

也许，正如你所料，`firstName`的值显示为`undefined`。当前不存在这样的模型属性，所以这完全合理。现在，让我们在文本输入框中输入一些文本（见图 6-3）。

![A978-1-4842-0160-2_6_Fig3_HTML.jpg](img/A978-1-4842-0160-2_6_Fig3_HTML.jpg)

**图 6-3.**
文本已输入到文本输入框中

这一次，`firstName`的值是“Jimmy”。由于 AngularJS 是实时工作的，一旦输入了文本，它就能够创建绑定。了解这种行为是件好事。尽管如此，它可能导致`undefined`这样的值，这意味着你应该进行防御性编码。这在清单 6-8 中得到了演示。

**清单 6-8\. 防御性编码**

```
$scope.showFirstName = function(){
  if( angular.isDefined($scope.firstName)) {
    alert("Name is: " + $scope.firstName);
  }else{
    alert("Name is empty, please enter a value");
  }
}
```

在清单 6-8 中，我们首先测试模型属性是否存在，并且仅当它存在时才显示。此清单使用了方便的`angular.isDefined`方法。在这个版本的`showFirstName`函数中，即使你按退格键删除“First name”字段中的所有文本，`angular.isDefined($scope.firstName)`的结果也将为`true`。它将输出一个空字符串作为值，尽管这与未定义值有很大不同。AngularJS 此前已在该文本输入框中找到一个值；因此，绑定和关联的变量已被创建并持续存在。

**提示**

`angular.isDefined`只是你可以使用的众多便捷实用方法之一。这些方法可以节省你的时间，并为某些任务提供标准方法。我鼓励你在文档中查找它们，你可以在这里找到： [`https://docs.angularjs.org/api/ng`](https://docs.angularjs.org/api/ng) 。

掌握了这些关于绑定的知识后，现在我们继续使用它来创建表单。更具体地说，我们将创建一个规模虽小，但我希望能有启发作用的用户注册表单。



## AngularJS 表单

在讨论了标准表单和模型绑定之后，我们已经具备了处理 AngularJS 表单的良好条件。当然，AngularJS 表单实际上只是通过 AngularJS 的强大功能增强了的常规表单。

在本节中，我们将从头开始构建一个用户注册表单，并以此提升我们的 AngularJS 技能。我们将从简单的需求开始，并逐步增强它。让我们先了解这个表单的一些基本需求。这些需求如表 6-1 所示。

**表 6-1.** 用户注册表单需求

| 字段名称 | 数据类型 | 备注 |
| --- | --- | --- |
| 名字 | 文本 | 必填 |
| 姓氏 | 文本 | 必填 |
| 电子邮件地址 | 文本 | 必填 必须格式化为电子邮件地址 |
| 您是如何得知我们的？ | 文本 从一组选项中选择一项：电视、广播、社交媒体、其他 | 必须与市场部通过各种沟通渠道询问的问题集相匹配 |
| 您是否希望订阅我们的季度通讯？ | 是或否 | 默认必须为未选中状态 |
| 注册 | 文本 | 出现在`submit`按钮上的文本 |

> **提示** 即使在编写一个简单的表单之前，您获取的信息和细节越多，后续的测试和质量控制过程就越容易！

从这些需求中可以相当清楚地看出，在用户界面方面，至少大概知道我们需要构建什么。让我们看一下一些初稿 HTML 代码（清单 6-9），这些代码反映了与我们目标相近的内容。

**清单 6-9.** 用户注册表单的初稿 HTML 代码

```
<div ng-app="myapp" ng-controller="MyController">

<form name="registrationForm">

<input type="text" placeholder="名字" name="firstName" ng-model="person.firstName" required>

<br/>

<input type="text" placeholder="姓氏" name="lastName" ng-model="person.lastName" required>

<br/>

<input type="email" placeholder="电子邮箱" name="email" ng-model="person.email" required>

<br/>

<select name="channels" ng-model="person.channels"

<option value="">您是如何得知我们的？</option>

</select>

<br/>

<input ng-model="person.newsletterOptIn" type="checkbox" name="newsletterOptIn"

id="newsletterOptIn" value="newsletterOptIn"/>

<label for="newsletterOptIn">接收月度

通讯</label>

<br/>

<input type="submit" value="注册">

</form>

</div>
```

大部分情况下，这只是简单的 HTML。需要注意的两个最重要的事情是：每个`form`元素上都存在`ngModel`指令，以及我们给表单起了名字。给表单起名字意味着我们可以访问一些有趣的 AngularJS 功能，稍后我将讨论这些功能。这个表单目前还未能满足需求，但我们正在顺利推进。图 6-4 展示了表单当前的样子。

![A978-1-4842-0160-2_6_Fig4_HTML.jpg](img/A978-1-4842-0160-2_6_Fig4_HTML.jpg)

**图 6-4.** 初稿用户注册表单

它远非完美，但我们走在正确的道路上。让我们逐一处理每个字段，从名字和姓氏字段开始（它们在需求方面是相同的）。请注意，这两个字段都使用了`required`属性。这个属性是 HTML5 属性，而非 AngularJS 构造，它告诉浏览器在允许提交表单之前，必须确保输入了值。我将在下一节更详细地讨论验证时，更多地谈到这一点。

我们继续看`Email`字段。这个`input`元素的类型是`"email"`。这与文本输入非常相似，但专门用于捕获电子邮件地址。

```
<input type="email" placeholder="电子邮箱" name="email" ng-model="person.email" required>
```

这不是 AngularJS 的特性，而是 HTML5 规范的一部分。如果该字段不包含格式正确的电子邮件地址，符合规范的浏览器将认为该字段无效。我将在即将到来的验证部分再次提及这一点。

市场部要求我们在注册表单中包含一些调研问题。他们想知道用户是通过哪一组沟通渠道找到我们公司的。到目前为止，我们已经创建了适当的`form`元素，如下面的代码片段所示。然而，目前我们只提供了一个选项：用户的提示性文字。

```
<select name="channels" ng-model="person.channels">

<option value="">您是如何得知我们的？</option>

</select>
```

这个`select`元素需要一些 AngularJS 的工作，因为`select`元素本身只是故事的一半。我们必须转向控制器，如清单 6-10 所示，我们可以在其中为选项列表创建一些数据。

**清单 6-10.** 驱动`select`元素的控制器代码

```
angular.module("myapp", [])

.controller("MyController", function ($scope) {

$scope.person = {};

$scope.person.channels = [

{ value: "television", label: "电视" },

{ value: "radio", label: "广播" },

{ value: "social-media", label: "社交媒体" },

{ value: "other", label: "其他" }

];

});
```

控制器通过`scope`对象将`person`对象提供给我们的视图模板。更具体地说，因为我们的`select`元素需要这些数据，它向我们在`select`元素的`ngModel`指令上使用的模型属性添加了一个对象数组：`person.channels`。还需要一步操作，因为我们希望`select`元素根据我们刚刚添加到作用域的模型属性，填充一组`option`元素。对于这一步，我们使用`ngOptions`指令。清单 6-11 展示了修改后的`select`元素。

**清单 6-11.** 使用`ngOptions`指令生成选项

```
<select name="channels" ng-model="person.channels"

ng-options="obj.value as obj.label for obj in person.channels" >

<option value="">您是如何得知我们的？</option>

</select>
```

`ngOptions`指令期望一个理解表达式。当你第一次遇到这个表达式时，它可能看起来有点吓人，但我们可以分解它。它本质上是一个查询，我们用它来告诉 AngularJS 如何将我们的模型属性（本例中是`person.channels`数组）映射到一组 HTML 选项上。这个数组包含一组对象，AngularJS 想知道这组对象的哪些属性应该成为 option 元素的值，哪些应该成为最终用户可见的内容。下面是这个表达式再次：

`obj.value as obj.label for obj in person.channels`

这不是一个特别直观的语法，但我们可以辨认出关键组件。用通俗的英语来说，这句话大致可以理解为：

> 使用 value 属性作为选项元素的值属性，并使用 label 属性作为选项元素内显示的文本。哦，顺便说一下，我指的是包含在`person.channels`数组中的对象。

> **提示** 在 AngularJS 术语中，这种表达式被称为理解表达式。它用于从对象或数组为`ngSelect`指令创建数据源。您可以在 [`https://docs.angularjs.org/api/ng/directive/select`](https://docs.angularjs.org/api/ng/directive/select) 的在线文档中找到更多信息。

虽然我们使用了`ngOptions`指令来生成选项元素，但我们手动添加了`您是如何得知我们的？`这个选项。当然，您也可以向`person.channels`数组添加一个额外的对象来表示这个选项，但我更喜欢这种方法，因为它更好地反映了我们保持事物在正确位置的意图。这个`option`元素只是对用户的指示，它仅作为用户界面的一部分存在，实际上并不是我们模型的一部分。



接下来是“您想订阅我们的季度简报吗？”这个问题。由于这需要“是”或“否”的回答，`checkbox`元素非常适合我们的需求。我们这里唯一需要满足的要求是市场团队希望此复选框默认处于未选中状态。我们自动满足了这一要求，因为复选框默认就是未选中的。不过，我们还是通过为复选框设置的绑定来显式地设定这一点。以下是复选框代码：

```
<input ng-model="person.newsletterOptIn" type="checkbox" name="newsletterOptIn"
id="newsletterOptIn" value="newsletterOptIn"/>
```

在我们的控制器中，我们只需将`person.newsletterOptIn`属性设置为`false`。由于这被用作绑定，复选框完全知道需要根据`true`和`false`值来自行选中或取消选中，因此它会自动采用正确的值。如果我们希望复选框显示为已选中，我们可以将此值设置为`true`，这会导致复选框显示为已选中。当然，将退出选择的责任推给用户并不是一个好习惯，所以我们不会这样做。清单 6-12 展示了这一过程。

**清单 6-12. 驱动复选框的控制器代码**

```
angular.module("myapp", [])
.controller("MyController", function ($scope) {
    $scope.person = {};
    $scope.person.newsletterOptIn = false;
    $scope.person.channels = [
        { value: "television", label: "Television" },
        { value: "radio", label: "Radio" },
        { value: "social-media", label: "Social Media"},
        { value: "other", label: "Other"}
    ];
});
```

这种方法虽然不像在 HTML 代码中添加`checked`属性那样简单，但额外的工作量也不算太大。我选择这种方法是因为它能更好地展示绑定的运作方式。不过，它在其他场景中也有优势，例如当需要用现有数据填充表单时（如用户可以稍后回来更新的表单）。

最后一个`form`元素是`submit`按钮。到目前为止，我们所做的只是将其值改为`"register"`，而不是保留默认值`"Submit"`。市场团队尚未告知我们用户注册时应如何处理这些数据，但我猜想他们会在下一章之前及时告知我们。不过，现在我们可以为表单附加一个提交处理程序，以便准备好处理这个待定需求。以下是修改后的`form`元素：

```
<form name="registrationForm" ng-submit="person.register()" >
```

通过使用`ngSubmit`指令，我们告知表单在用户提交时使用`person`对象上的一个方法（`register()`方法）。修改后的控制器代码如清单 6-13 所示。

**清单 6-13. 添加`submit`处理程序**

```
angular.module("myapp", [])
.controller("MyController", function ($scope) {
    $scope.person = {};
    $scope.person.newsletterOptIn = false;
    $scope.person.channels = [
        { value: "television", label: "Television" },
        { value: "radio", label: "Radio" },
        { value: "social-media", label: "Social Media"},
        { value: "other", label: "Other"}
    ];
    $scope.person.register = function () {
        <!-- pending implementation -->
    }
});
```

我们离满足需求更近了一步，但仍然有工作要做。在继续讨论验证主题之前，我们先做一个检查点。清单 6-14 展示了 HTML 代码，清单 6-15 展示了经过轻微重构的 JavaScript 代码。

**清单 6-14. 表单代码**

```
<div ng-app="myapp" ng-controller="MyController">
    <form name="registrationForm" ng-submit="person.register()">
        <input type="text" placeholder="First Name" name="firstName" ng-model="person.firstName" required>
        <br/>
        <input type="text" placeholder="Last Name" name="lastName" ng-model="person.lastName" required>
        <br/>
        <input type="email" placeholder="Email" name="email" ng-model="person.email" required>
        <br/>
        <select name="level" ng-model="person.levels"
                ng-options="obj.label as obj.value for obj in person.channels">
            <option value="">Where did you hear about us?</option>
        </select>
        <br/>
        <input ng-model="person.newsletterOptIn" type="checkbox" name="newsletterOptIn"
               id="newsletterOptIn" value="newsletterOptIn"/>
        <label for="newsletterOptIn">Recieve monthly newsletter</label>
        <br/>
        <input type="submit" value="Register" ng-click="person.register()">
    </form>
</div>
```

清单 6-15 中 JavaScript 代码的唯一变化是，首先构造`person`对象，然后最后一步再将其赋值给`$scope`。最终结果相同，但这样可读性更好。

**清单 6-15. AngularJS 代码**

```
angular.module("myapp", [])
.controller("MyController", function ($scope) {
    var person = {};
    person.newsletterOptIn = false;
    person.channels = [
        { value: "television", label: "Television" },
        { value: "radio", label: "Radio" },
        { value: "social-media", label: "Social Media"},
        { value: "other", label: "Other"}
    ];
    person.register = function () {
        <!-- pending implementation -->
    }
    $scope.person = person;
});
```



## 表单验证

我们通常需要至少验证用户在表单中输入的部分数据。虽然验证确实可以在服务器端完成，且服务器端程序通常能够处理更复杂的验证规则，但我们仍然需要在 Web 浏览器中进行第一道防线验证。借助 JavaScript 验证，我们在考虑将数据发送到服务器之前，就能完成大部分验证工作。这样可以节省带宽并减轻 Web 服务器的负载。JavaScript 验证能提供即时反馈，这也是一大优势。

使用 AngularJS 实现 JavaScript 验证并不困难，也不会耗费太多时间。我们的注册表单已经迈出了第一步：当为表单命名时，我们就启用了对 AngularJS 验证功能的访问权限。

在探讨具体字段的验证之前，先看看 AngularJS 在表单整体层面为我们提供了哪些功能。在这个表单级别上，AngularJS 会回答一些重要问题：用户是否已在表单中输入数据？整个表单是否处于有效状态？等等。

这类问题的答案在很多场景下都很有用。你会在注册表单验证中看到一个例子：我们将根据表单是否完全有效来决定是否允许提交表单。之所以能这样做，是因为 AngularJS 通过一组内置的表单属性提供了这些问题的答案，如表 6-2 所示。

**表 6-2.** 内置表单级属性

| 属性名 | 描述 |
| --- | --- |
| `$pristine` | 如果用户尚未与表单交互，则为真 |
| `$dirty` | 如果用户已与表单交互，则为真 |
| `$valid` | 如果所有包含的表单和 `form` 元素都有效，则为真 |
| `$invalid` | 如果至少有一个包含的 `form` 元素或表单无效，则为真 |

我们还可以使用一些非常方便的 CSS 样式钩子。当表单状态发生变化时（例如从有效变为无效），AngularJS 会动态添加和移除 CSS 类以反映当前状态。你可以为这些类创建自己的 CSS 规则，从而根据每个状态为表单设置合适的样式。这些类别在表 6-3 中列出。在实际使用中，样式钩子和内置表单属性会更容易理解。

**表 6-3.** 动态管理的验证类

| 类 | 描述 |
| --- | --- |
| `ng-valid` | 如果表单有效，则设置 |
| `ng-invalid` | 如果表单无效，则设置 |
| `ng-pristine` | 如果表单处于初始状态，则设置 |
| `ng-dirty` | 如果表单已被修改，则设置 |
| `ng-submitted` | 如果表单已提交，则设置 |

如果你已经接触过 HTML5 规范，可能会很高兴地发现 AngularJS 尊重诸如 `type` 和 `required` 等属性。它还添加了一些自己的指令来进一步支持表单和表单验证。通常，使用 AngularJS 验证的第一步是在 `form` 元素上添加 `novalidate` 属性，如下所示：

```
<form name="registrationForm" ng-submit="person.register()" novalidate>
```

奇怪的是，我们明明想要验证，却要使用 `novalidate` 属性。请记住，`novalidate` 属性并不是 AngularJS 指令；它是一个标准的 HTML 属性，用于阻止内置的浏览器验证。我们使用它的原因是希望 AngularJS 来验证表单。将内置浏览器行为排除在外是解决可能出现的其他问题的最佳方法。我们仍然可以使用相同的方法，只是由 AngularJS 来主导，而不是浏览器。

由于我们已经为表单命名并添加了 `novalidate` 属性，现在它已准备好进行验证。接下来看看“名字”和“姓氏”字段的验证。这些字段的验证并不复杂，规则很简单，就是必填。我们必须做两件事：提供验证本身，以及在验证失败时向用户提供反馈。请查看清单 6-16。

**清单 6-16.** 验证必填字段并向用户显示反馈

```
<input type="text" placeholder="名字" name="firstName" ng-model="person.firstName" required>

<span ng-show="firstNameInvalid">请输入名字的值</span>

<br/>

<input type="text" placeholder="姓氏" name="lastName" ng-model="person.lastName" required>

<span ng-show="lastNameInvalid">请输入姓氏的值</span>
```

验证很直接；我们只需在 `input` 元素上添加 `required` 属性即可。添加此属性后，AngularJS 会要求这些字段都有值，才会认为表单有效。然而，它的提醒方式很安静，所以我们需要在出现问题时告知用户，并说明如何修复。这里采用的方法是使用 `span` 元素包含验证错误消息。我们希望一直隐藏它们，直到需要显示为止。这通过 `ngShow` 指令实现。让我们专注于为“名字”字段添加的 span 元素。

```
<span ng-show="firstNameInvalid">请输入名字的值</span>
```

你可能还记得上一章关于 `ngShow` 的介绍，它期望一个能计算为布尔值的表达式。现在来看看控制器代码中的 `register` 方法，如清单 6-17 所示，这将展示如何操作 `firstNameInvalid` 变量来触发验证消息的显示和隐藏。

**清单 6-17.** 包含一些验证的注册方法

```
$scope.register = function () {
  $scope.firstNameInvalid = false;
  $scope.lastNameInvalid = false;

  if(!$scope.registrationForm.firstName.$valid){
    $scope.firstNameInvalid = true;
  }

  if(!$scope.registrationForm.lastName.$valid){
    $scope.lastNameInvalid = true;
  }

  if($scope.registrationForm.$valid){
    <!-- 待实现 -->
  }
}
```

文档首次加载时，`firstNameInvalid` 和 `lastNameInvalid` 都计算为 `false`。因此，`ngShow` 指令会保持 `span` 元素（以及验证消息）隐藏。当用户按下 `submit` 按钮时，我们利用 AngularJS 能够逐个字段地判断输入是否有效这一特性。对于“名字”字段（我们命名为 `firstName`，表单命名为 `registrationForm`），可以使用 `$scope.registrationForm.firstName.$valid` 来查看该字段当前是否有效。如你所料，这种 `scope.formName.fieldName.$property` 格式同样适用于“姓氏”字段。

`register()` 方法中的两个条件语句工作方式相同；它们都检查这些字段当前是否无效。如果确实无效，则将 `firstNameInvalid` 和 `lastNameInvalid` 变量设置为 `true`。这将导致 `ngShow` 指令显示验证错误消息。

接下来看电子邮件地址输入，要求也是必填。在这种情况下，值还必须是一个格式正确的电子邮件地址。使用基于 HTML5 的方法很容易实现。研究以下 `input` 元素，它将实现这一点：

```
<input type="email" placeholder="邮箱" name="email" ng-model="person.email" required>
```

**注意**



与之前一样，我们再次使用了 `required` 属性。同时，我们还采用了基于 HTML5 的输入类型之一，并将输入类型指定为 `email`。这意味着只有格式正确的电子邮件地址才会被视为有效。稍后您将看到，我们可以采用与处理“名字”和“姓氏”字段完全相同的方法，使用 `ngShow` 指令来显示和隐藏相关的验证错误消息。同样，这也适用于研究问题中的 `select` 元素。

**注意**

我通常谨慎地使用“格式正确的电子邮件地址”这一说法，而非“有效的电子邮件地址”。这两者是完全不同的概念。字符串 `x@xx.zx` 的格式看起来像是一个电子邮件地址，但它并不是一个有效的电子邮件地址！

接下来，让我们使用我们曾在表 6-2 中提到的另外两个表单级属性。虽然这个例子有些刻意，但它能很好地展示 `$pristine` 和 `$dirty` 的用法。

在表单顶部，我们将放置两个 `div` 元素；它们都使用了 `ngShow` 指令。`$dirty` 属性告诉我们表单是否已发生交互。如果至少输入了一些数据，该属性值为 `true`。而 `$pristine` 属性则相反，它告诉我们表单是否尚未发生交互。在任何给定时间，这两个 `div` 元素中只有一个可见；也就是说，一个表单不可能同时处于两种状态。

```
<div ng-show="registrationForm.$pristine">尚未开始表单输入</div>
<div ng-show="registrationForm.$dirty">已开始表单输入</div>
```

接着，我们将在表单下方添加一个 `div` 元素。这个 `div` 元素包含我们希望在用户成功完成表单后看到的“感谢”消息。该元素同样使用了 `ngShow` 指令。在这里，我们依赖于 `doShow` 变量的值来决定是否显示“感谢”消息，该变量我们在控制器的 `register()` 方法中设置。

```
<div ng-show="doShow">
    感谢您花时间注册！
</div>
```

我很快就会展示完整的代码清单。在结束之前，还有一件事需要处理。目前，表单的外观不太理想。如图 6-4 所示，它看起来有些局促且不够美观。我们将对其进行优化，使其效果更好，如图 6-5 所示。

![A978-1-4842-0160-2_6_Fig5_HTML.jpg](img/A978-1-4842-0160-2_6_Fig5_HTML.jpg)  
图 6-5. 美化后的表单

得益于少量的 CSS，表单看起来整洁多了。清单 6-18 中展示的大部分 CSS 都与表单的视觉效果相关。不过，我也使用了表 6-3 中指出的几个 AngularJS 样式钩子。以下是 CSS 代码，其中 AngularJS 样式钩子以粗体显示。

**清单 6-18.** 包含表单背后 AngularJS 样式钩子的 CSS

```
body {
    font: normal 16px/1.4 Georgia;
}

input:not([type='checkbox']), select {
    width: 250px;
}

select, input {
    padding: 5px;
    margin-top: 12px;
    font-family: inherit;
}

input[type='submit'] {
    width: 264px;
}

form span {
    color: red;
}

input[name='email'].ng-dirty.ng-invalid {
    color: red;
}

input[name='email'].ng-dirty.ng-valid {
    color: green;
}
```

最后两条 CSS 规则（即样式钩子）的作用并不明显，除了它们都将 CSS 的 `color` 属性设置为红色和绿色之外。图 6-6 揭示了其中的奥妙。当用户开始输入时，输入文本显示为红色，表示电子邮件地址尚无效。一旦电子邮件地址被识别为有效，文本就会变为绿色。图 6-6 展示了这两种状态下的效果。

![A978-1-4842-0160-2_6_Fig6_HTML.jpg](img/A978-1-4842-0160-2_6_Fig6_HTML.jpg)  
图 6-6.



电子邮件输入，带有可视化的实时验证反馈

这项功能特别有趣之处在于，它只需要添加一些非常基础的 CSS。如前所述，当表单状态发生变化时，AngularJS 会动态地添加 CSS 类。在这个例子中，页面首次加载时，电子邮件`input`元素上会设置几个类，其中之一是`ngValid`类。以下是页面加载时 AngularJS 如何增强这个特定输入元素的：

```
<input type="email" placeholder="Email" name="email" ng-model="person.email" required="" class="ng-pristine ng-invalid ng-invalid-required ng-valid-email">
```

特别注意两个加粗的类：`ng-pristine`和`ng-invalid`。前者之所以被添加，是因为该输入尚未被触碰，处于原始状态；后者则是因为该字段当前是无效的。一旦用户开始输入电子邮件地址，AngularJS 会即时更新这个类列表。在第一次按键时，输入就不再是原始状态了。如以下代码片段所示，它现在是“脏”的。

```
<input type="email" placeholder="Email" name="email" ng-model="person.email" required="" class="ng-dirty ng-invalid ng-invalid-required ng-valid-email">
```

此时，我们的`input[name='email'].ng-dirty.ng-invalid`规则生效，文本变为红色。它会一直保持红色，直到电子邮件地址变得有效。当它变得有效时，AngularJS 会再次修改 CSS 类列表。

```
<input type="email" placeholder="Email" name="email" ng-model="person.email" required="" class="ng-dirty ng-valid-required ng-valid ng-valid-email">
```

这一修改意味着我们的`input[name='email'].ng-dirty.ng-valid`规则生效。因此，文本变为绿色。这是一项非常强大的技术，因为一旦你知道 AngularJS 何时添加了哪些类，你就可以将这些类用作钩子，来实现你想要的几乎任何功能。当然，能这么做并不意味着你应该这么做！在我们的注册表单中构建验证和验证反馈代码确实需要一些准备工作，但并非过于复杂。这一章相对较长，我建议你在浏览器和你喜欢的 IDE 中加载这段代码；花些功夫进行实验是非常值得的。最终版本可以在清单 6-19 和清单 6-20 中找到。诚然，我们在这里研究的验证规则相当基础，但我们使用的通用方法可以带你走得很远。

**清单 6-19\. 注册表单——HTML 代码**

```
<div ng-app="myapp" ng-controller="MyController">
	<div ng-show="registrationForm.$pristine">表单输入尚未开始</div>
	<div ng-show="registrationForm.$dirty">表单输入已经开始</div>
	<form name="registrationForm" ng-submit="register()" novalidate>
		<input type="text" placeholder="名字" name="firstName" ng-model="person.firstName" required />
		<span ng-show="firstNameInvalid"><br/>请输入名字</span>
		<br/>
		<input type="text" placeholder="姓氏" name="lastName" ng-model="person.lastName" required />
		<span ng-show="lastNameInvalid"><br/>请输入姓氏</span>
		<br/>
		<input type="email" placeholder="电子邮件" name="email" ng-model="person.email" required />
		<span ng-show="emailInvalid"><br/>需要一个有效的电子邮件地址</span>
		<br/>
		<select name="research" ng-model="person.levels"
				ng-options="obj.label as obj.value for obj in person.channels" required>
			<option value="">您是从哪里听说我们的？</option>
		</select>
		<span ng-show="researchInvalid"><br/>请告诉我们您从哪里听说我们</span>
		<br/>
		<input ng-model="person.newsletterOptIn" type="checkbox" name="newsletterOptIn"
			   id="newsletterOptIn" value="newsletterOptIn"/>
		<label for="newsletterOptIn">订阅月度通讯</label>
		<br/>
		<input type="submit" value="注册"/>
	</form>
	<div ng-show="doShow">
		感谢您花时间注册！
	</div>
</div>
```

以下是关联的控制器代码：

**清单 6-20\. 注册表单——JavaScript 代码**

```
angular.module("myapp", [])
.controller("MyController", function ($scope) {
	$scope.person = {};
	$scope.person.newsletterOptIn = false;
	$scope.person.channels = [
		{ value: "television", label: "电视" },
		{ value: "radio", label: "广播" },
		{ value: "social-media", label: "社交媒体" },
		{ value: "other", label: "其他" }
	];
	$scope.register = function () {
		$scope.firstNameInvalid = false;
		$scope.lastNameInvalid = false;
		$scope.emailInvalid = false;
		if(!$scope.registrationForm.firstName.$valid){
			$scope.firstNameInvalid = true;
		}
		if(!$scope.registrationForm.lastName.$valid){
			$scope.lastNameInvalid = true;
		}
		if(!$scope.registrationForm.email.$valid){
			$scope.emailInvalid = true;
		}
		if(!$scope.registrationForm.research.$valid){
			$scope.researchInvalid = true;
		}
		if($scope.registrationForm.$valid){
			<!-- pending implementation -->
			$scope.doShow = true;
		}
	}
});
```

## 总结

在本章中，我对 HTML 表单做了一个简短的介绍，然后我们研究了如何使用 AngularJS 更轻松地增强 HTML `form` 元素。我们还探讨了验证技术以及一些提供验证反馈的有趣方法。这绝不是对 AngularJS 中表单处理的详尽介绍，但我希望这能给你一个很好的概览，让你渴望学习更多。

尽管我们实际上并未对本章创建的表单所捕获的数据进行任何处理，但我们将在下一章中这样做。



