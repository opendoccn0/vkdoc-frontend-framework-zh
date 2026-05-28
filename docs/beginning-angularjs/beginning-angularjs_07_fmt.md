# 文档排版

`plan: 'super-basic-plan'`

`};`

`// 在此进行小写转换，而非使用过滤器`

`someData.firstName = someData.firstName.toLowerCase();`

`someData.surname = someData.surname.toLowerCase();`

`$scope.data = someData;`

`}`

`</script>`

采用清单 4-3 中的方法，我们确实绕过了对过滤器的需求，但在决定采用此方法前，有几点需要考虑。正如我在上一章所述，使用 AngularJS 的一个充分理由是为了更好地组织代码，并遵循一些常见的软件开发最佳实践。

我们已经讨论过**关注点分离**原则，因此不妨花点时间思考：格式化任务（例如更改呈现给最终用户的文本大小写）在逻辑上是否应归属于控制器。这难道不应该是视图负责的任务吗？从某种意义上看，为展示而格式化数据确实是视图相关的关注点。然而，你也可以主张控制器应当承担部分责任，确保数据可供视图使用。

AngularJS 的开发者对此持明确立场：此类关注点更适合在数据从控制器流向视图的过程中处理。事实上，这正是过滤器被称为“过滤器”的原因——数据在从控制器进入视图时被“过滤”。

有些过滤器可能比简单的大小写转换器复杂得多。在小写转换场景中，我们只需在控制器中直接调用一个 JavaScript 方法，而不会显得杂乱无章。但如果我们想实现标题大小写（即每个单词首字母大写，其余字母小写），事情就会复杂得多，需要更模块化的解决方案。显然，在每个需要此逻辑的控制器或应用中重复编写这样的代码，并非**DRY**原则所倡导的做法。

**提示**

DRY 原则指出：“系统中的每项知识必须具有单一、明确且权威的表述。”简单来说就是“不要重复自己”。

尽管过滤器可能会在视图的多个位置被使用，但过滤器的底层实现只需编写一次。

当然，如何应对特定情况取决于你自己。过滤器只是你可以选择的一种工具。尽管如此，过滤器是保持代码模块化和简洁的绝佳方式，因为它构成了跨 AngularJS 项目复用的良好单元。事实上，活跃的开发者社区正在线上贡献并分享 AngularJS 过滤器，使其成为每个人都能复用的优秀组件。

**提示**

一个获取模块（过滤器、指令和服务）的优质资源是 [`ngmodules.org/`](http://ngmodules.org/)。

## 内置过滤器

在我看来，过滤器的强大之处在于能够创建自定义过滤器，并与团队成员（或 AngularJS 社区）共享。即便如此，AngularJS 本身也附带了一套非常实用的过滤器。现在我们将从`number`过滤器开始，了解这些内置过滤器。本章结束前，我们还将学习如何构建自定义过滤器。

### 数字过滤器

此过滤器将帮助我们解决示例数据中的另一个问题：`consumption`属性（表示客户在当前计费周期内使用的数据量）的数值过于精确。让我们通过四舍五入保留小数点后指定位数，使其更友好。清单 4-4 展示了如何实现这一点。

**清单 4-4.** 使用`number`过滤器对数值进行四舍五入

```
<!DOCTYPE html>
<html>
<head>
    <title>清单 4-4</title>
    <script src="js/angular.min.js"></script>
    <script>
        function MyFilterDemoCtrl($scope) {
            var someData = {
                firstName: 'JENNA',
                surname: 'GRANT',
                dateJoined: new Date(2010, 2, 23),
                consumption: 123.659855,
                plan: 'super-basic-plan'
            };
            $scope.data = someData;
        }
    </script>
</head>
<body ng-controller="MyFilterDemoCtrl">
<p>
    消费量: {{data.consumption }}<br/>
    消费量: {{data.consumption | number }}
</p>
</body>
</html>
```

图 4-2 展示了段落元素中未过滤和已过滤的数据对比。这是一个小改进，现在小数点后只有三位数字，而不是六位。

![A978-1-4842-0160-2_4_Fig2_HTML.jpg](img/A978-1-4842-0160-2_4_Fig2_HTML.jpg)

**图 4-2.** 使用`number`过滤器对数字进行四舍五入

当然，保留两位小数会更好，也更符合终端用户的预期。事实上，`number`过滤器接受一个参数，用于指定要对数字进行四舍五入的小数位数。这就引出一个问题：如何向过滤器传递参数？幸运的是，这非常简单。你只需使用冒号，然后输入参数值，如下面的代码片段所示。

```
<p>本季度数据用量: <strong> {{ data.consumption | number:2 }} </strong>GB</p>
```

将清单 4-4 中的段落替换为上述代码片段，并在浏览器中加载，你将看到与图 4-3 完全相同的输出。

![A978-1-4842-0160-2_4_Fig3_HTML.jpg](img/A978-1-4842-0160-2_4_Fig3_HTML.jpg)

**图 4-3.** 使用参数控制过滤器的行为

如你所见，`number`过滤器（实际上所有过滤器）使用起来都非常简单。你可以在不更改底层数据源、也不在视图或控制器中充斥展示相关代码的情况下，轻松更改数据格式。

如果你处理的数据需要精确无误，那么在执行四舍五入操作时应格外谨慎。由于计算机内部表示数字的方式，结果并非总是完全准确。关于浮点数精度的讨论超出了本文范围，但如果这对你至关重要，你可以使用你喜欢的搜索引擎了解更多。

### 日期过滤器

日期过滤器不可或缺且极其灵活。以示例数据中的 `dateJoined` 属性为例，它的值根据你查看时间的不同，看起来像这样：`2010-03-22T13:00:00.000Z`。你肯定不希望以这种格式将其展示给最终用户！

> **提示**
>
> 不要被名称迷惑。日期过滤器不仅适用于日期，也适用于时间。

日期过滤器的灵活性，部分归因于你可以向其传递大量格式参数，以及如何组合这些参数以实现几乎无限制的日期和时间（或日期和时间片段）显示方式。表 4-1 和表 4-2 展示了可用的参数。先浏览一下这些参数，然后我们将看一段代码清单，展示一些常用参数的实际应用。

#### 表 4-1. 日期过滤器参数

| 参数 | 描述 |
| --- | --- |
| `yyyy` | 四位数的年份表示（例如，`公元 1 年 => 0001`，`公元 2010 年 => 2010`） |
| `yy` | 两位数的年份表示，补零（00–99）（例如，`公元 2001 年 => 01`，`公元 2010 年 => 10`） |
| `y` | 一位数的年份表示（例如，`公元 1 年 => 1`，`公元 199 年 => 199`） |
| `MMMM` | 月份（`January-December`） |
| `MMM` | 月份（`Jan-Dec`） |
| `MM` | 月份，补零（`01-12`） |
| `M` | 月份（`1-12`） |
| `dd` | 月份中的日期，补零（`01-31`） |
| `d` | 月份中的日期（`1-31`） |
| `EEEE` | 星期几（`Sunday-Saturday`） |
| `EEE` | 星期几（`Sun-Sat`） |
| `HH` | 一天中的小时，补零（`00-23`） |
| `H` | 一天中的小时（`0-23`） |
| `hh` | 上午/下午的小时，补零（`01-12`） |
| `h` | 上午/下午的小时（`1-12`） |
| `mm` | 小时中的分钟，补零（`00-59`） |
| `m` | 小时中的分钟（`0-59`） |
| `ss` | 分钟中的秒，补零（`00-59`） |
| `s` | 分钟中的秒（`0-59`） |
| `.sss` 或 `,sss` | 秒中的毫秒，补零（`000-999`） |
| `a` | 上午/下午标记 |
| `Z` | 四位（带符号）的时区偏移量表示（`-1200 – +1200`） |
| `ww` | ISO 8601 一年中的第几周（`00-53`） |
| `w` | ISO 8601 一年中的第几周（`0-53`） |

#### 表 4-2. 预定义日期参数

| 参数 | 描述 |
| --- | --- |

| `medium` | 在 en_US 区域设置中等同于 `'MMM d, y h:mm:ss a'`（例如，`2010 年 9 月 3 日 下午 12:05:08`） |
| --- | --- |
| `short` | 在 en_US 区域设置中等同于 `'M/d/yy h:mm a'`（例如，`9/3/10 下午 12:05`） |
| `fullDate` | 在 en_US 区域设置中等同于 `'EEEE, MMMM d, y'`（例如，`2010 年 9 月 3 日，星期五`） |
| `longDate` | 在 en_US 区域设置中等同于 `'MMMM d, y'`（例如，`2010 年 9 月 3 日`） |
| `mediumDate` | 在 en_US 区域设置中等同于 `'MMM d, y'`（例如，`2010 年 9 月 3 日`） |
| `shortDate` | 在 en_US 区域设置中等同于 `'M/d/yy'`（例如，`9/3/10`） |
| `mediumTime` | 在 en_US 区域设置中等同于 `'h:mm:ss a'`（例如，`下午 12:05:08`） |
| `shortTime` | 在 en_US 区域设置中等同于 `'h:mm a'`（例如，`下午 12:05`） |

表 4-1 中的参数无疑提供了混合搭配并创建几乎任何你需要的日期和时间结构的能力，但通常情况下，你只需要一个典型的日期表示。为此，你可以使用表 4-2 中描述的预定义参数。

我不打算涵盖所有可能的日期参数组合——那将产生极其冗长的代码清单！不过，清单 4-5 展示了一些典型的日期过滤器用法。前三个段落元素中输出的示例使用了预定义参数，最后一个段落元素中输出的示例展示了“混合搭配”方法。

##### 清单 4-5. 日期过滤器实战

```html
<!DOCTYPE html>
<html>
<head>
<title>清单 4-5</title>
<script src="js/angular.min.js"></script>
<script>
function MyFilterDemoCtrl($scope) {
var someData = {
firstName: 'JENNA',
surname: 'GRANT',
dateJoined: new Date(2010, 2, 23),
consumption: 123.659855,
plan: 'super-basic-plan'
};
$scope.data = someData;
}
</script>
</head>
<body ng-app ng-controller="MyFilterDemoCtrl">
<p>medium:<strong> {{ data.dateJoined | date:'medium'}} </strong></p>
<p>mediumDate:<strong> {{ data.dateJoined | date:'mediumDate'}} </strong></p>
<p>shortDate:<strong> {{ data.dateJoined | date:'shortDate'}} </strong></p>
<p>这位客户在 {{ data.dateJoined | date:'MMMM'}} 月的某个 {{ data.dateJoined | date:'EEEE'}} {{ data.dateJoined | date:'ha'}} 加入了</p>
</body>
</html>
```

在大多数情况下，预定义的日期参数完全够用；不过最后一段也展示了你可以采用更细粒度的方法。你可以在图 4-4 中看到结果。

![A978-1-4842-0160-2_4_Fig4_HTML.jpg](img/A978-1-4842-0160-2_4_Fig4_HTML.jpg)

**图 4-4.** 日期过滤器参数实际应用

请注意，为了生成月份和日期，我们分别使用了 `'MMMM'` 和 `'EEEE'`，这两个参数都出现在表 4-1 中。但是，你不会在表 4-1 中找到用于生成时间部分（`12AM`）的 `'ha'`。你会看到 `'h'` 和 `'a'`，前者是小时，后者是上午/下午标记。以这种方式组合日期参数是完全可接受的，并且通常是必要的。

#### `limitTo` 过滤器

我们最后要介绍的内置过滤器是 `limitTo` 过滤器。这个便捷的过滤器可以限制从数组中显示的信息数量。它的工作原理是创建一个新的数组，其中包含原始数组中一个子集元素。为了展示这个过滤器的实用性，我们将在示例数据源中添加一个新属性。这个新属性将包含客户过去 12 个月的历史数据使用量。清单 4-6 是修改后的控制器，展示了这个新属性。

**清单 4-6.** 向数据源添加历史数据

```html
<script>
    function MyFilterDemoCtrl($scope) {
        var someData = {
            firstName: 'JENNA',
            surname: 'GRANT',
            dateJoined: new Date(2010, 2, 23),
            consumption: 123.659855,
            plan: 'super-basic-plan',
            // 过去 12 个月的数据使用量
                monthlyUsageHistory:
                [123.659855,
                89.645222,
                97.235644,
                129.555555,
                188.699855,
                65.652545,
                123.659855,
                89.645222,
                97.235644,
                129.555555,
                188.699855,
                65.652545]
        };
        $scope.data = someData;
    }
</script>
```

我们在 `monthlyUsageHistory` 数组中包含 12 个月的数据，但这同样也可以是，比如说，五年的数据。清单 4-7 使用 `limitTo` 过滤器来显示数据的摘要视图（仅显示最后三个值）。

**清单 4-7.** 显示 `monthlyUsageHistory` 数据的一个子集

```html
<body ng-app ng-controller="MyFilterDemoCtrl">
<h2>过去 3 个月使用的千兆字节数</h2>
<ul>
    <li ng-repeat="gigabytes in data.monthlyUsageHistory | limitTo:5">
        {{ gigabytes | number:2}}
    </li>
</ul>
</body>
```

使用 `ngRepeat`，我们遍历 `monthlyUsageHistory` 数组并输出每个值（该值本身使用 `number` 过滤器进行格式化）。如图 4-5 所示，只显示了前五个项目。这是因为我们实际上并没有遍历 `monthlyUsageHistory` 数组。我们实际遍历的是一个全新的数组；这个数组是由 `limitTo` 过滤器生成的。

![A978-1-4842-0160-2_4_Fig5_HTML.jpg](img/A978-1-4842-0160-2_4_Fig5_HTML.jpg)

**图 4-5.** 使用 `limitTo` 过滤器显示数据的子集

当然，如果你想只显示前三项，可以使用 `limitTo:3` 来实现。如果你想只显示最后三项呢？指定一个负值可以实现这一点。如果替换清单 4-7 中的 `li` 元素，使用以下代码片段，你应该会看到如图 4-6 所示的结果。

```html
<li ng-repeat="gb in data.monthlyUsageHistory | limitTo:-3">
```

![A978-1-4842-0160-2_4_Fig6_HTML.jpg](img/A978-1-4842-0160-2_4_Fig6_HTML.jpg)

**图 4-6.** 使用 `limitTo` 显示数组末尾的项目

> **提示** 过滤器不会改变它们所操作的底层数据。

还有其他方便的内置过滤器可供使用，你可以在 API 文档 `https://docs.angularjs.org/api/ng/filter` 中找到它们。我们现在先暂停一下过滤器的讨论，来看看 Angular 模块。理解模块将使我们处于更有利的位置来处理自定义过滤器；这将是本章最后一节的内容。

## AngularJS 模块

到目前为止，我们还没有接触过 AngularJS 模块。相反，我们使用 `script` 标签将所有代码放在嵌入 HTML 文件中的控制器里。这种方法有其适用场景，但通常仅限于非常小的应用程序和演示（就像本书中的代码清单这样的）。对于严肃的开发，这不是推荐的方法。

### 什么是模块？

模块是控制器、指令、过滤器、服务和其他配置信息的集合。其中最主要的角色是 `angular.module`，因为它是进入 `Module API` 的门户，是配置 Angular 模块的机制。它用于注册、创建和检索先前创建的 AngularJS 模块。

这一切听起来可能相当抽象，所以让我们通过一个实际示例来了解，我们将逐步为我们的应用程序设置一个默认模块。默认模块是 AngularJS 将用作应用程序入口点的模块（它甚至可能是你使用的唯一模块）。如果这一切现在还不太明白，也不必担心，当我们构建自定义过滤器时，我们会看到一个完整的列表并详细讨论发生的事情。

将以下代码添加到一个新的 JavaScript 文件中，你可以将其命名为 `myAppModule.js`。

```
// 创建一个新模块
var myAppModule = angular.module('myAppModule', []);
```

你刚刚创建了一个模块。是不是很简单？`module` 方法用于创建一个名为 `myAppModule` 的模块。我们还将返回的对象（对新创建模块的引用）赋值给了一个变量，同样命名为 `myAppModule`。

你会注意到我们还向 `module` 方法传递了一个空数组。这可以用来传递依赖列表；也就是说，这个模块所依赖的其他模块。我们没有任何依赖，所以只传递了一个空数组。

现在我们有了一个模块和该模块的引用，所以现在我们可以通过添加以下代码（位于上一行代码下方）来用自定义过滤器配置它：

```
// 用过滤器配置模块
myAppModule.filter('stripDashes', function() {
        return function(txt) {
          // 过滤器代码将写在这里
        };
});
```

现在不要太担心 `filter` 方法内部的代码。这将在下一节构建自定义过滤器时看到更多。重要的是你将一个过滤器附加到了模块上。`filter` 方法允许你通过第一个参数命名你的过滤器（我们将其命名为 `stripDashes`，因为正如你将在下一节看到的那样，它会移除字符串中可能包含的短划线），并允许你将一个函数作为第二个参数传入。我们稍后将探讨这个函数的目的。

类似地，我们也可以向我们的模块添加一个控制器。在前面的代码中，我们使用了 `filter` 方法来配置一个过滤器。在接下来的代码中，我们使用 `controller` 方法来配置一个控制器。

```
// 用控制器配置模块
myAppModule.controller('MyFilterDemoCtrl', function ($scope) {
         // 控制器代码将写在这里
      }
);
```

同样，我们需要提供一个名称（`'MyFilterDemoCtrl'`）并传入一个函数。这个函数基本上就是到目前为止我们在 `script` 标签内用作控制器的同一个函数，只是现在它被附加到了一个模块上。

如果控制器和其他逻辑（例如过滤器）是在 AngularJS 模块内部创建的，那么它们如何被访问和使用呢？这涉及到 AngularJS 的引导过程。我们现在就来探讨一下。

### 引导启动 AngularJS

我们在本书前面部分简要讨论过 `ngApp` 指令，但并未真正深入探讨它在引导启动 AngularJS 过程中扮演的角色。你可能已经意识到，AngularJS 在幕后辛勤工作，例如监控表单字段，以便能够响应任何变化并立即更新所有绑定。

事实上，AngularJS 在后台做了大量工作，这一切在文档加载完成后便会开始，因为它找到了一个 `ngApp` 指令。到目前为止，我们使用的 `ngApp` 都是其最简单的形式，即一个不带任何值的属性。不过，你也可以通过提供一个值来指定一个 AngularJS 默认模块。下面的代码片段展示了 `ngApp` 的使用，其值为 `'myAppModule'`，这正是我们刚刚创建的模块名称。

```
<html ng-app="myAppModule">
```

有了 `ngApp` 指令，我们可以将模块文件 `myAppModule.js` 保存到 `js` 目录中。然后，我们可以创建一个新页面 `index.html`，该页面将使用这个模块。接下来的两个代码清单（清单 4-8 和清单 4-9）将把这一切整合在一起。

#### 清单 4-8. `myAppModule.js`

```
// 创建一个名为 'myAppModule' 的新模块，并将
// 其引用保存在名为 myAppModule 的变量中
var myAppModule = angular.module('myAppModule', []);

// 使用 myAppModule 变量
// 为模块配置一个控制器
myAppModule.controller('MyFilterDemoCtrl', function ($scope) {
    // 控制器代码将写在这里
}
);

// 使用 myAppModule 变量
// 为模块配置一个过滤器
myAppModule.filter('stripDashes', function() {
    return function(txt) {
        // 过滤器代码将写在这里
    };
});
```

清单 4-8 是模块文件，我们在其中创建了一个模块，然后配置了一个控制器和一个过滤器。请注意，我们将 JavaScript 文件命名为 `'myAppModule.js'`；我们将存储模块引用的变量命名为 `'myAppModule'`；我们也将模块本身命名为 `'myAppModule'`。这没有问题，命名也不一定非得遵循这种模式。关键在于要认识到，当我们谈论模块时，我们指的是调用 `angular.module` 方法时创建并命名的那个对象。正是这个名字，让我们可以在需要时随时获取对该模块的引用。为了阐明这一点，清单 4-9 展示了设置和配置模块的一种略有不同的方法。

#### 清单 4-9. 通过名称引用模块

```
// 创建一个新模块
angular.module('myAppModule', []);

// 为模块配置一个控制器
angular.module('myAppModule').controller('MyFilterDemoCtrl', function ($scope) {
    // 控制器代码将写在这里
}
);

// 为模块配置一个过滤器
angular.module('myAppModule'). filter('stripDashes', function() {
    return function(txt) {
        // 过滤器代码将写在这里
    };
});
```

这个文件没有使用变量来存储模块引用。相反，它使用了 `angular.module` 方法的单参数版本来获取引用。这个单一参数就是我们创建模块时赋予它的名称。使用哪种方法实际上并没有太大区别，两种方法都很常用。我更喜欢清单 4-8 中的方法，即存储引用，因为这样可以减少模块名称的重复，从而降低拼写错误潜入的可能性。不过，有时你可能会发现需要获取一个模块的引用，而单参数版本的 `module` 方法可能是获取它的唯一途径。现在，让我们将注意力转向清单 4-10 和流程中的下一步。

#### 清单 4-10. 一个设置为使用 `myAppModule` 的 `index.html` 文件

```
<!DOCTYPE html >
<html ng-app="myAppModule" >
<head lang="en">
    <meta charset="UTF-8">
    <title>清单 4-10</title>
    <script src="js/angular.min.js"></script>
    <script src="js/myAppModule.js"></script>
</head>
<body ng-controller="MyFilterDemoCtrl">
</body>
</html>
```

创建好默认模块后，我们现在要做的就是将其与我们的 `index.html` 页面关联起来。我们使用带有模块名称作为其值的 `ngApp` 指令来引导启动整个 AngularJS 过程。请注意，我们仍然需要提供对 `myAppModule.js` 文件的脚本引用，以便 AngularJS 能够实际找到我们在 `ngApp` 指令中声明的模块。

与将所有内容都塞进 HTML 文件相比，设置一个默认模块需要多做一些工作，但这足够简单，并且很快就会成为第二天性。看到上面 `index.html` 页面简洁的外观，你应当会感到些许启发。正如你将看到的，将 JavaScript 文件与 HTML 分离是值得的。然而，这并非我们取得的全部成果。我们还建立了应用程序来使用 AngularJS 模块系统，这使你能够利用其带来的所有优势。

## 创建自定义过滤器

终于到了创建自定义过滤器的时候了。模块虽然重要，但或许算不上最激动人心的话题！这可能是因为它们不会直接产生任何视觉输出。然而，自定义过滤器就更有趣了，我们将用它来解决样本数据中的另一个问题。

出于某些未知原因，返回给我们的一些值是用短横线分隔的。后端团队告诉我们，这是数据在数据库中的存储方式，而且无法更改。尽管如此，我们并不想把这种格式直接展示给最终用户。`plan` 属性就是一个例子；它的值是 `"super-basic-plan"`。不用过滤器，我们也能轻松处理这一个案例，但我们将假设这是一个普遍问题，并用过滤器在整个应用中解决它。

我发现，编写过滤器的最佳方法是先忘记过滤器本身。我会先用常规的 JavaScript 让逻辑正常工作，然后在我满意之后再将其封装到过滤器中。这里的需求相对简单：我们要移除所有短横线，并用空格替换它们。清单 4-11 展示了一个满足需求的基础脚本。

### 清单 4-11. 一个简单的短横线替换函数

```javascript
<script>
function stripDashes(txt) {
  return txt.split('-').join(' ');
};
console.log(stripDashes("super-basic-plan"));
console.log(stripDashes("something-with-a-lot-more-dashes-plan"));
console.log(stripDashes("noDashesPlan"));
</script>
```

这个函数相对简单直接。它接受一个参数——用短横线分隔的字符串——并返回修改后的字符串。我们使用了几个 `console.log` 调用来验证我们的预期，即它会移除所有短横线，并用空格替换它们。以下输出表明该函数适用于此目的：

```
super basic plan
something with a lot more dashes plan
noDashesPlan
```

**提示**

如今，JavaScript 程序员编写正式单元测试的做法越来越普遍，但我们不会在本书中深入探讨这个话题。实际上，仅仅调用几次 `console.log` 方法并不能构成真正的测试。既然你选择阅读一本关于完全支持单元测试的框架的书，我强烈建议你在不久的将来进一步学习这个主题。

由于函数按预期工作，我们现在准备将其转换为 AngularJS 过滤器。用于创建 AngularJS 过滤器的方法名称不出所料是 `filter`。它接受两个参数：过滤器的名称和一个工厂函数。我们将过滤器命名为 `'stripDashes'`，并创建一个工厂函数来返回我们的 `stripDashes` 函数。这听起来可能有点令人困惑，特别是关于工厂函数的部分。像往常一样，代码清单会帮助我们澄清。清单 4-12 是对清单 4-9 中 `filter` 方法的修订，包含了实际的过滤器逻辑。

### 清单 4-12. 一个 Angular 过滤器的实现

```javascript
myAppModule.filter('stripDashes', function () {
  // 我们所在的函数会返回
  // 下面的函数
  return function(txt) {
    return textToFilter.split('-').join(' ');
  };
});
```

特别需要注意的是，`filter` 函数本身并没有实现我们的逻辑；而是返回一个实现该逻辑的函数。这就是为什么提供给 `filter` 方法的第二个参数被称为“工厂函数”；它生命的主要意义在于制造函数。起初这可能有点奇怪，但这是一种常见的设计模式（通常称为工厂模式），而且实现起来肯定不难。从 AngularJS 的角度来思考可能会有所帮助：我们不是现在就要使用某个函数，而是希望向 AngularJS 返回一个函数，以便在我们调用相关过滤器时由它来使用。

我们命名为 `txt` 的参数代表了过滤器使用时所传入的表达式值，也就是说，它是我们正在过滤的值。在清单 4-13 中（该清单使用了我们新的自定义过滤器），你可以看到 `txt` 将是 `data.plan` 的值。

### 清单 4-13. 试用 `stripDashes` 过滤器

```html
<!DOCTYPE html>
<html>
<head>
  <title>过滤器演示</title>
  <script src="js/angular.min.js"></script>
  <script src="js/myModules/myAppModule.js"></script>
</head>
<body ng-app="myAppModule" ng-controller="MyFilterDemoCtrl">
  <p>计划类型：{{data.plan}}</p>
  <p>计划类型：{{data.plan | stripDashes}}</p>
</body>
</html>
```

就是这样，一个非常方便的过滤器，我们可以在整个应用中重复使用。作为额外示例，让我们再创建一个过滤器。正如本章前面提到的，我们可以通过使用一种称为首字母大写的技巧来改进处理 `firstName` 和 `surname` 的方式，而不是简单地将它们转换为小写。我们可以确保第一个字符是大写，其余所有字符都是小写。和之前一样，让我们先编写实现此功能的代码，然后再创建过滤器本身。请看清单 4-14。

### 清单 4-14. 一个基础的首字母大写函数

```javascript
<script>
function toTitleCase(str)
{
  return str.charAt(0).toUpperCase() + str.substr(1).toLowerCase();
}
console.log(toTitleCase("jennifer"));
console.log(toTitleCase("jENniFEr"));
console.log(toTitleCase("jENniFEr amanda Grant"));
</script>
```

让我们看看清单 4-14 的输出，检查它是否满足我们的需求。

```
Jennifer
Jennifer
Jenni.amanda grant
```

这是一个相当简单的函数，它确实完成了我们需要它做的事情。也就是说，它确实会将 `firstName` 和 `surname` 转换为首字母大写。它通过使用字符串方法的 `charAt()` 方法来访问并将第一个字符转换为大写（由 `str.charAt(0).toUpperCase()` 返回），然后将结果值与字符串中除第一个字符外其余部分的小写形式（由 `str.substr(1).toLowerCase()` 返回）拼接起来。

但是，我不喜欢这个函数在传入多词字符串时只对第一个词起作用的事实。虽然在我们只处理单个词语的情况下或许可以蒙混过关，但这并不是一个很有远见的方法。让我们增加处理多个词语的能力（见清单 4-15）。

### 清单 4-15. 一个更好的首字母大写函数

```javascript
<script>
function toTitleCase(str)
{
  return str.replace(/\w\S*/g, function(txt){return txt.charAt(0).toUpperCase() + txt.substr(1).toLowerCase();});
}
console.log(toTitleCase("jennifer"));
console.log(toTitleCase("jENniFEr"));
console.log(toTitleCase("jENniFEr amanda Grant"));
</script>
```

以下输出表明这是一个更好的实现。现在最后一行显示每个单词的第一个字符都已转换为大写。

```
Jennifer
Jennifer
Jennifer Amanda Grant
```

当然，这个函数现在稍微复杂了一些。理解它的关键在于使用了字符串对象的 `replace()` 方法。这个方法非常强大，但需要一些正则表达式的知识才能真正掌握。正则表达式是一系列符号和字符，用于表达在一段较长的文本中要搜索的模式。该方法的第一个参数是一个正则表达式，看起来像这样：`/\w\S*/g`。更具体地说，在这个特定例子中，它是在寻找每个单独的词语。作为第二个参数的匿名函数会为找到的每个词语执行。这个函数使用了你在清单 4-12 中看到的相同逻辑；因此，现在每个单词的第一个字符都会被转换为大写，所有剩余字符都会被转换为小写。

现在我们将运用这种方法，在清单 4-9 所创建的模块中再创建一个过滤器。我们将其命名为 `toTitleCase`。具体实现如清单 4-16 所示。

### 清单 4-16. Angular 过滤器实现

```
myAppModule.filter("toTitleCase", function () {
  return function (str) {
    return str.replace(/\w\S*/g, function(txt){ return txt.charAt(0).toUpperCase() + txt.substr(1).toLowerCase();});
  };
});
```

过滤器创建完成后，我们就可以使用它了。清单 4-17 展示了它的实际应用。在这个例子中，我们展示了过滤器分别对单个单词（`firstName` 和 `surname`）的作用，同时也看到了它对 `firstName` 与 `surname` 拼接字符串的处理效果。

清单 4-17. 使用 `toTitleCase` 过滤器

```
<!DOCTYPE html>
<html>
<head>
<title>过滤器演示</title>
<script src="js/angular.min.js"></script>
<script src="js/myModules/myAppModule.js"></script>
</head>
<body ng-app="myAppModule" ng-controller="MyFilterDemoCtrl">
<!-- 以首字母大写形式显示客户姓名 -->
<p>名字：{{data.firstName | toTitleCase}}</p>
<p>姓氏：{{data.surname | toTitleCase}}</p>
<p>全名：{{ data.firstName + data.surname | toTitleCase}}</p>
</body></html>
```

## 小结

本章我们探讨了过滤器和模块，并了解了它们之间的关系。AngularJS 内置了一些实用的过滤器，现在你也学会了如何创建自己的过滤器。此外，你还可以利用网络上已有的过滤器（例如在 `http://ngmodules.org/` 上找到的那些）。模块为我们提供了“挂载”过滤器的载体，同时你也了解到模块是 AngularJS 打包和组织代码的推荐机制。在本书剩余章节中，我们将持续采用模块化方式，因此即使该主题目前看起来还有些模糊，你仍有足够的时间观察其实际应用。