# 1. 你需要了解的 JavaScript

如果你想学习 AngularJS，那么你需要了解 JavaScript。不过，你不需要成为 JavaScript 专家。如果你已经对 JavaScript 相当熟悉，可以跳过本章，并将其作为便捷参考，尽管我会在本书的某些地方提醒你回顾本章内容。

> **注意**
> 经常能听到人们将 AngularJS 框架简称为 Angular。由于《Beginning AngularJS》是本书的书名，我在全书中将称其为 AngularJS。

本书的篇幅仅够非常简要地介绍基础知识；不过，随着本书内容的深入，我会在相关章节中扩展和强化某些主题。

## JavaScript 入门

与 C++ 和 Java 等许多其他编程语言相比，JavaScript 相对容易上手和使用。在接下来的部分中，我将通过解释如何在网页中包含脚本，以及如何使用各种控制结构、语句、函数和对象来帮助你入门，还会涉及一些其他主题，比如回调和 JSON。

### 在页面中包含脚本

一切从这里开始：我们需要某种方式来告诉浏览器它必须处理我们的 JavaScript。为此，我们使用 `<script>` 标签。清单 1-1 使用 `src` 属性指向一个 JavaScript 文件的位置。

**清单 1-1.** 引用外部脚本

```html
<!DOCTYPE html>
<html>
  <head>
    <title>JavaScript 入门</title>
  </head>
  <body>
    <!-- 引用 myScript.js 脚本文件 -->
    <script src="scripts/myScript.js"></script>
  </body>
</html>
```

在本例中，该文件名为 `myScript.js`，位于名为 `scripts` 的目录中。你也可以将脚本直接写在 HTML 文件中。清单 1-2 演示了这种技术。

**清单 1-2.** 使用内联脚本

```html
<!DOCTYPE html>
<html>
  <head>
    <title>JavaScript 入门</title>
  </head>
  <body>
    <!-- 一个内联脚本 -->
    <script>console.log("Hello");</script>
  </body>
</html>
```

大多数情况下，使用第一种方法（引用包含脚本的单独文件）更好。这样，你可以在多个文件中重用相同的脚本。第二种方法通常称为内联脚本，最常用于不需要重用，或者仅为方便起见的情况。

假设文件 `script.js` 包含与内联脚本完全相同的代码，浏览器输出将如下所示：

```
Hello
```

在大多数情况下，我将在本章中包含完整的代码清单，以便你可以将其加载到浏览器中进行实验。通过摆弄代码并查看其输出，你学到的知识会比仅仅依赖这个粗略的介绍要多得多。

### 语句

一个 JavaScript 应用程序本质上是一系列表达式和语句的集合。在没有其他结构（如分支和循环语句，我稍后将讨论这些）辅助的情况下，浏览器会一条接一条地执行这些语句。每条语句通常独占一行，并且可选地以分号结尾（见清单 1-3）。

**清单 1-3.** 语句执行

```html
<!DOCTYPE html>
<html>
  <head>
    <title>JavaScript 入门</title>
    <script>
      console.log("我是一条语句");
      console.log("我也是一条语句");
    </script>
  </head>
  <body>
    <script>
      console.log("这里是另一条语句");
      console.log("这里是最后一条语句");
    </script>
  </body>
</html>
```

上面的清单只是将输出记录到控制台，并产生如下输出所示的结果。如果你不熟悉浏览器 JavaScript 控制台的位置，你可以在 Chrome 中通过“工具 ➤ JavaScript 控制台”访问它，或者如果你使用 Internet Explorer，则按 F12 调出开发者工具，然后单击控制台图标。当然，你可以使用你喜爱的搜索引擎来查找 JavaScript 控制台在你偏好的浏览器中藏在哪里。在本章中，我将大量使用方便的 `console.log()` 方法来显示程序输出。

我希望下面的输出与你预期的一致。尽管我在这里使用了两个单独的 `<script>` 标签，即使我将所有语句按照完全相同的顺序放入第一个 `<script>` 标签中，输出也会相同。浏览器并不关心这个；它只是按找到脚本的顺序处理它们。

```
我是一条语句
我也是一条语句
这里是另一条语句
这里是最后一条语句
```

你可能注意到了我之前关于分号是可选的评论。这一事实常常是混乱的根源。避免任何混淆或代码错误的最简单方法就是始终使用分号，就好像它们是必需的一样。不要给自己省略它们的选择。不过，这里还是交代一下背景。

看一下清单 1-4。这两条语句都没有以分号结尾。从语法角度来看，这是完全合法的。打个比方，想象一下阅读纯英文的句子。即使作者省略了句子末尾的句号，你仍然可以推断出句子结束了，因为紧接着会有一个新的段落。

**清单 1-4.** 无分号——一切正常

```javascript
...
<script>
  console.log("这里是一条语句")
  console.log("这里是最后一条语句")
</script>
...
```

清单 1-5 则完全是另一回事。这里我们在同一行上有两条语句。这不是合法的 JavaScript，运行时会出现问题。更具体地说，在大多数网络浏览器中，你会收到一条 `SyntaxError: Unexpected identifier` 错误消息。本质上，JavaScript 运行时不清楚一条语句在哪里结束，另一条语句在哪里开始。回到我们的比喻：一个段落何时开始、何时结束可能很清晰，但对于一连串的句子来说，情况并非如此。

**清单 1-5.** 两条语句在同一行——不好

```javascript
<script>
  console.log("这里是一条语句") console.log("这里是最后一条语句");
</script>
```

清单 1-6 展示了如何恢复秩序并克服清单 1-5 中的问题。由于两条语句在同一行，分号使得一条语句在哪里结束、另一条在哪里开始变得清晰。

**清单 1-6.** 两条语句在同一行——一切正常

```javascript
<script>
  console.log("这里是一条语句"); console.log("这里是最后一条语句");
</script>
```

正如我所说，处理这个问题的最佳方法是完全避开它。将使用分号作为一种习惯和最佳实践。

语句或语句组的用途并不总是显而易见的。考虑到这一点，为代码添加有意义的注释是一个好习惯。JavaScript 提供了两种方式来实现这一点：单行注释和多行注释。看一下清单 1-7。

**清单 1-7.** 使用注释

```html
<!DOCTYPE html>
<html>
  <head>
    <title>JavaScript 入门</title>
    <script>
      // 此脚本块中的行将首先执行
      console.log("我是一条语句");
      console.log("我也是一条语句");
    </script>
  </head>
  <body>
    <script>
      /*此脚本块中的行将在
      上方脚本块中的行之后执行*/
      console.log("这里是另一条语句");
      console.log("这里是最后一条语句");
    </script>
  </body>
</html>
```

清单 1-7 在功能上与清单 1-3 相同，但此版本在每个脚本块中都使用了注释。第一个使用了单行注释，这对于不需要跨多行的简短注释很有用。第二个使用了多行方法。理想情况下，你应该确保你的注释能说明代码的用途和上下文，这将帮助你自己或他人理解为什么这段代码会存在。

### 函数

函数是一段定义一次但可以执行（或称调用）任意多次的 JavaScript 代码块。创建函数很容易：只需输入关键字 `function`，为函数起一个名称，然后将函数代码放在一对花括号之间。清单 1-8 展示了一个简单的 JavaScript 函数示例。

**清单 1-8.** 一个简单函数

```html
<!DOCTYPE html>
<html>
<head>
<title>JavaScript 入门</title>
  <script>
    function mySimpleFunction() {
                console.log("Hello");
    }
    mySimpleFunction();
    mySimpleFunction();
  </script>
</head>
<body>
</body>
</html>
```

此处我们定义了一个名为`mySimpleFunction`的函数。也可以将其命名为`mysimplefunction`（全小写）或`mySIMPLefunCTion`（大小写混合），但最佳实践要求我们在每个新单词的开头使用大写字母（这种命名法称为驼峰命名法）。这样会使代码更具可读性。

函数定义好后，我们想使用它。使用函数只需输入函数名，后跟一对圆括号，这一过程称为调用函数。这里我们调用了`mySimpleFunction`两次。虽然这个函数没什么实际用途，但能说明我们只需定义一次函数，之后便可按需重复使用。输出结果如下：

```
Hello
Hello
```

### 参数与返回值

我们来看一个使用参数并能返回值的函数。将其命名为`tripler`，因为它能将传入的任何数值扩大三倍。`tripler`函数将定义一个参数（即一个数字），并返回该数字乘以三的结果（参见清单 1-9）。

**清单 1-9.** 带参数和返回值的函数

```html
<!DOCTYPE html>
<html>
<head>
  <title>JavaScript 入门</title>
  <script>
    function tripler(numberToTriple) {
         return 3 * numberToTriple;
    }
    console.log(tripler(150));
    console.log(tripler(300));
  </script>
</head>
<body>
</body>
</html>
```

清单 1-9 展示了`tripler`函数的实际运用。首先，我们定义了函数。为了保持简单，在函数体（花括号之间的代码）中，我们直接使用`return`将计算后的结果返回给调用者。本例中有两个调用者：一个传入值 150，另一个传入值 300。

`return`语句在此处至关重要。它负责退出函数并将计算值传回给调用者。同样重要的是`numberToTriple`参数，因为它包含了我们要进行三倍计算的数值。

我们再次使用控制台输出结果。果然，我们得到了两次调用函数的结果：每次传入不同的参数，返回不同的结果。

```
450
900
```

**提示**

我刚才用“实参”一词指代传入函数的值。你可能会疑惑为什么不继续用“形参”？虽然混用可能也能理解，但实际上两者有细微差别。形参是函数定义时设置的变量，而实参是实际传入并赋给这些变量的值。

### 类型与变量

变量是承载应用程序数据的容器。本质上，它们是计算机内存中带有名称的区域，你可以在其中存储和检索操作的数据。清单 1-10 展示了如何声明变量。

**清单 1-10.** 一次性声明多个变量

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript 入门</title>
</head>
<body>
<script>
    var color = "red";
    console.log("The color is " + color);
</script>
</body>
</html>
```

在前面的清单中，我们使用`var`关键字声明一个新变量，并立即为其赋值为`"red"`。下面的输出结果可能并不令人意外。

```
The color is red
```

清单 1-11 提供了另一个示例。这次我们一次性声明了三个变量，然后分别赋值。

**清单 1-11.** 一次性声明多个变量

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript 入门</title>
</head>
<body>
<script>
    // 声明一些变量
    var color, size, shape;
    // 为它们赋值
    color = 'blue';
    size = 'large';
    shape = 'circular';
    console.log("Your widget is the color " + color + " and its size is " + size + ". It is " +                shape + " in shape.");
</script>
</body>
</html>
```

常见做法是像清单 1-11 那样将多个变量声明在同一行，但也会看到每个变量单独占一行，如下列代码片段所示：

```
// 声明一些变量
var color,
    size,
    shape;
```

我更喜欢第一种方式，但这通常只是个人偏好。清单 1-11 生成如下输出：

```
Your widget is the color blue and its size is large. It is circular in shape.
```

你会注意到，我们到目前为止使用的每个值都是字符串类型，即一系列字符。这只是 JavaScript 支持的类型之一。下面来看其他类型。

### 基本类型

JavaScript 支持多种基本类型。这些类型之所以称为基本类型，是因为它们是可直接使用的基础内置类型。我将在下一节讨论的对象通常由这些基本类型构成。

#### 布尔值

布尔值旨在表示两种可能状态：`true`（真）和 `false`（假）。示例如下：

```javascript
var isLoggedIn  =  true;
var isMember  =  false;
```

请注意，在这两种情况下，我们都没有给值加引号，即`true`和`false`与`"true"`和`"false"`并不相同。后者是字符串类型，而非布尔类型。

有趣的是，如果你确实将字符串`"false"`分配给一个变量，在布尔意义上，该变量的值将是 `true`。请考虑以下示例：

```javascript
isMember  =  "false";
isMember  =  1;
isMember  =  "Hello";
```

这些变量各自都含有固有的布尔值，即一种使我们将其归类为“真值”的特性。也就是说，这些值都代表`true`。相反，以下每个值都是“假值”。

```javascript
isMember  =  "";
isMember  =  0;
isMember  =  -0;
```

#### 字符串

字符串存储一系列字符，例如“Hello JavaScript”。创建字符串时，你有两种选择：可以使用单引号或双引号。下面的两个变量都是字符串类型。

```javascript
var firstName = "Jane";    // 由双引号括起
var lastName = 'Doe';      // 由单引号括起
```

实际上使用哪种引号无关紧要，但保持一致性是一种良好的实践。这种灵活性带来的一个好处是，你可以在一种引号内使用另一种引号。也就是说，你可以在使用双引号创建的字符串内部使用单引号，就像我在下面这个例子中所做的那样：

```javascript
// 在双引号字符串内使用单引号
var opinion = "It's alright";
```

反之亦然，如下例所示：

```javascript
// 在单引号字符串内使用双引号
var sentence = 'Billy said, "How are you today?", and smiled.';
```

你也可以使用方便的反斜杠来实现同样的效果，无论你采用哪种方式创建字符串。

```javascript
// 使用反斜杠转义单引号和双引号
var sentence = "Billy said, \"How are you today?\", and smiled.";
var opinion = 'It\'s alright';
```

如果还不清楚为什么必须以这种方式处理字符串，请思考以下字符串带来的问题：

```javascript
var bigProblem = "Billy said, "How are you today?", and smiled.";
console.log(bigProblem);
```

这将产生下面相当令人不悦的输出。对 JavaScript 来说，你声明了一个包含字符串 `"Billy said,"` 的变量，然后紧接着输入了无效的 JavaScript 代码！

```
Uncaught SyntaxError: Unexpected identifier
```

你不应该做的是混用单引号和双引号，就像我在下面这个例子中所做的那样：

```javascript
// 这是一个坏主意！
var badIdea = "This will not end well';
```

这里，我用双引号开始字符串，却用单引号结束——这确实是一个非常糟糕的主意，因为这将导致语法错误。

#### 数字

数字类型用于表示 JavaScript 中的数字，包括整数和浮点数。JavaScript 会查看值并相应地处理它。清单 1-12 使用一个简单的脚本来演示这一点。

**清单 1-12.** JavaScript 中的数字

# JavaScript 基础

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Primer</title> </head>
<body>
<script>
    var val1 = 22;
    var val2 = 23;
    console.log(val1 + val2);
    var val3 = 22.5;
    var val4 = 23.5;
    console.log(val3 + val4);
    var val5 = 50;
    var val6 = .6;
    console.log(val5 + val6);
    // 注意！
    var val7 = 25;
    var val8 = "25";
    console.log(val7 + val8);
</script>
</body>
</html>
```

观察下面的输出，你可以看到 JavaScript 大部分都按预期工作；然而，你会在最后一行输出中看到一些可能不寻常的现象。

```
4
46
50.6
2525
```

如果你再看一遍清单 1-12，你会发现变量 `val8` 实际上被声明为字符串。JavaScript 推断出你的意图，并强制将 `val7` 也转换为字符串类型。因此，你最终得到的是两个字符串拼接在一起（这就是 `+` 运算符在用于字符串时的行为）。稍后我将进一步讨论 JavaScript 的类型转换。

## Undefined 和 Null

JavaScript 有两种区别微妙的类型来表示缺失值：`undefined` 和 `null`。

```javascript
var myName;
console.log(myName);
```

这里我们有一个名为 `myName` 的变量，但我们没有给它赋值。当我们将这个变量的值打印到控制台时，会得到以下结果：

```
undefined
```

JavaScript 使用 `undefined` 来表示一个已被声明但尚未被赋值的变量。这与以下情况有细微差别：

```javascript
var myName = null;
console.log(myName);
```

在这个例子中，我专门赋予了 `null` 值。因此，输出如下：

```
null
```

从这些例子可以清楚地看出，`undefined` 和 `null` 是两种不同的类型：`undefined` 是一种类型（`undefined`），而 `null` 是一个对象。在 JavaScript 中，`null` 和 `undefined` 的概念可能相当棘手，但作为一般经验法则，当你需要声明一个变量但尚未准备好为其赋值时，应该倾向于使用 `null`。

## JavaScript 运算符

JavaScript 支持你在编程语言中期望找到的所有标准运算符。表 1-1 列出了一些更常用的运算符。

**表 1-1.** 常用的 JavaScript 运算符

| 运算符 | 描述 |
| --- | --- |
| `++`, `--` | 前置或后置递增和递减 |
| `+`, `-`, `*`, `/`, `%` | 加法、减法、乘法、除法、取余 |
| `<`, `<=`, `>`, `>=` | 小于、小于等于、大于、大于等于 |
| `==`, `!=` | 相等性和不等性测试 |
| `===`, `!==` | 同一性和非同一性测试 |
| `&&`, `\|\|` | 逻辑与和逻辑或（`\|\|` 用于合并 `null` 值） |
| `=` | 赋值 |
| `+` | 字符串拼接 |

其中一些运算符可能直观易懂，另一些则可能不然。让我们编写一个简单程序来了解它们的行为。其中有几个运算符我们会在稍后更仔细地研究，因此我将在清单 1-13 中省略它们，然后立即处理。

**清单 1-13.** 常用运算符的实际运用

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Primer</title>
</head>
<body>
<script>
    console.log("执行赋值");
    var myName = "Catie";
    console.log(myName);
    console.log("执行算术运算");
    console.log(5 + 5);   // 10
    console.log(5 - 5);   // 0
    console.log(5 * 5);   // 25
    console.log(5 / 5);   // 1
    console.log(5 % 5);   // 0
    console.log(11 % 10); // 1
    console.log("执行比较运算");
    console.log(11 > 10);  // true
    console.log(11 < 10);  // false
    console.log(10 >= 10); // true
    console.log(11 <= 10); // false
    console.log("执行字符串拼接");
    console.log(myName + " Grant"); // "Catie Grant"
    console.log("执行布尔逻辑运算");
    console.log(true && true);  // true
    console.log(true && false); // false
    console.log(true || true);  // true
    console.log(true || false); // true
</script>
</body>
</html>
```

清单 1-13 展示了一些基本操作的结果。我已经将输出以注释的形式放在每行代码旁边，以便于对照。你可以使用表 1-1 来厘清每个运算符如何产生其相应输出的理解。

## 相等性 vs. 同一性

我之前提到过，我想把其中一些运算符作为特殊情况来讲解。同一性运算符（`===`）和相等运算符（`==`）就是这样的特殊情况。这些运算符看起来很相似，甚至行为也相似，但实际上，它们有着显著的区别。

在执行比较时，相等运算符（`==`）在进行比较之前会尝试将数据类型转换为相同的类型。而同一性运算符（`===`）则要求两个数据类型必须相同，这是先决条件。这是那种最好通过代码来理解的概念之一，如清单 1-14 所示。

**清单 1-14.** 转换类型并比较

```html
<!DOCTYPE html>
<html>
<head>
<title>JavaScript Primer</title>
</head>
<body>
<script>
var valueOne = 3;
var valueTwo = "3";
if (valueOne == valueTwo) {
console.log("ValueOne and ValueTwo are the same");
} else {
console.log("ValueOne and ValueTwo are NOT the same");
}
</script>
</body>
</html>
```

考虑到我们正在比较数字 3 和字符串值 `"3"`，我不确定你会期望看到什么输出结果。你可能会感到惊讶，也可能不会，但这些值被认为是相同的。

```
ValueOne and ValueTwo are the same
```

`==` 运算符认为 `"3"` 和 3 相同的原因是，它在进行比较之前实际上会将操作数（`==` 运算符两侧的值）转换为相同的类型。但是，如果我们像下面这样将运算符改为同一性运算符，我们会看到完全不同的输出：

```
if (valueOne === valueTwo)
```

```
ValueOne and ValueTwo are NOT the same
```

因为我们这次使用了 `===` 运算符，并且由于该运算符不进行任何类型转换，所以我们会看到字符串值 `"3"` 和数字 3 终究不是相同的。

当有疑问时，一个相对安全的选择是养成使用同一性运算符（`===`）的习惯。当然，最安全的选择是熟悉它们之间的差异，这样你才能了解幕后真正发生的事情。

JavaScript 在类型方面非常灵活，它给了你很大的自由度，但代价是幕后发生的事情并不总是显而易见的。例如，你已经看到 `+` 运算符扮演了双重角色：它既可以执行加法，也可以执行字符串拼接。考虑到这一点，请检查以下代码片段。你能预测它的输出吗？

```javascript
// 这会生成数字 2 还是字符串 "11"？
console.log("1" + 1);
```

输出结果是：

```
11
```

由此，我们可以推断出 JavaScript 必须将数字值转换为字符串值，并执行了拼接操作，而不是加法操作。

可以想象，有时候我们希望在一定程度上控制类型。幸运的是，JavaScript 提供了合适的工具。表 1-2 显示了你可用的其中一些工具。

**表 1-2.** 一些内置的类型相关实用工具

| 函数 / 运算符 | 描述 |
| --- | --- |
| `typeof` | 允许你查询其操作数的数据类型。它可以提供以下值：`"number"`、`"string"`、`"boolean"`、`"object"`、`"undefined"`、`null` |
| `parseInt` | `parseInt()` 函数解析一个字符串并返回一个数字。如果它无法返回一个数字，则会返回 `NaN`（非数字）。 |
| `toString` | 将一个值（例如数字）转换为字符串 |
| `isNaN` | `isNaN` 函数可以告诉你一个给定的值是否不是数字。例如，`isNaN('three')` 会返回 `true`；`isNaN(3)` 会返回 `false`。 |

清单 1-15 展示了每个工具的实际应用。

**清单 1-15.** 类型转换示例

```html
<!DOCTYPE html>
<html>
<head>
<title>JavaScript Primer</title>
</head>
<body>
<script>
// 创建一个字符串变量
var myStringType = "22";
// 使用方便的 typeof 运算符来
// 确认类型确实是字符串
console.log(typeof myStringType );
// 创建一个数字变量
var myNumberType = 45;
// 使用方便的 typeof 运算符来
// 确认类型确实是数字
console.log(typeof myNumberType );
// 现在让我们使用 parseInt() 方法
// 将 myStringType 转换为数字类型
var myStringType = parseInt(myStringType);
// 确认类型确实是数字
console.log(typeof myStringType );
// 最后，让我们将 myNumberType
// 转换为字符串
var myNumberType = myNumberType.toString();
// 确认类型确实是字符串
console.log(typeof myNumberType );
</script>
</body>
</html>
```

非常值得探索这些内置函数以及其他类似的函数。JavaScript 的动态类型系统通常是一件好事，但这确实意味着任何严肃的 JavaScript 程序员都必须习惯于了解类型在幕后是如何被管理的。

### 前置 vs. 后置递增

我将通过探讨最后一种特殊情况来结束本节：前置和后置递增运算符（`++`）以及它们对应的递减运算符（`--`）。

这些运算符表面上相对容易理解。本质上，它们是执行运算的一种更紧凑的方式，例如下面的代码：

```javascript
myNumber = myNumber + 1;
myNumber += myNumber;
```

另一种可以达到与前面两种技术相同结果的方法是：

```javascript
myNumber = ++myNumber;
```

在所有情况下，`myNumber` 的值都会增加 1。这里要特别注意，前置递增运算符出现在变量 `myNumber` 之前。在这种情况下，我们称之为前置递增。你可以猜到，后置递增则如下所示：

```javascript
myNumber = myNumber++;
```

这看起来足够简单，那么我为什么要把这些运算符当作特殊情况来处理呢？因为在使用它们时，可能会犯一个严重的错误。这将在清单 1-16 中演示。

**清单 1-16.** 前置与后置递增行为

```html
<!DOCTYPE html>
<html>
<head >
    <title>JavaScript Primer</title>
</head>
<body>
<script>
    // 前置递增
    var myNumber = 1;
    myNumber = myNumber + 1;
    myNumber = ++myNumber;
    console.log("Pre-increment result is " + myNumber);
    // 后置递增
    var myOtherNumber = 1;
    myOtherNumber = myOtherNumber + 1;
    myOtherNumber = myOtherNumber++;
    console.log("Post increment result is " + myOtherNumber);
</script>
</body>
</html>
```

通读清单 1-15，看看你是否能找出为什么输出结果如下所示。答案在于这些运算符如何以及何时执行其工作的本质。

```
Pre-increment result is  3
Post-increment result is 2
```

如果你觉得后置递增的结果是 2 而不是 3 很奇怪，原因如下：后置递增操作发生在赋值操作之后。让我通过分解来澄清这一点。

```javascript
myNumber = ++myNumber;
```

用通俗的英语来解读上面的代码片段，你可能会说：“增加 `myNumber` 的当前值，然后将其存储到变量 `myNumber` 中。”但是，如果你看后置递增的变体：

```javascript
myNumber = myNumber++;
```

你现在必须将其解释为“将 `myNumber` 的当前值存储到 `myNumber` 中，然后再进行递增操作。”在这种情况下，最终结果是递增发生在赋值操作之后，所以 `myNumber` 变量实际上从未收到更新（递增）后的值。同样的原理也适用于前置和后置递减（`--`）运算符。

## 对象的使用

对象通常用作数据的容器，但它们也可以作为函数的宿主。它们是 JavaScript 语言中一个特别多功能的方面，掌握这个概念非常重要。

### 创建对象

让我们通过查看对象的创建方式来开始对对象的简要了解。清单 1-17 展示了创建对象的常用方法。

**清单 1-17.** 创建对象

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Primer</title>
</head>
<body>
<script>
    // 示例 1
    var myFirstObject = {};
    myFirstObject.firstName = "Andrew";
    myFirstObject.lastName = "Grant";
    console.log(myFirstObject.firstName);
    // 示例 2
    var mySecondObject = {
        firstName: "Andrew",
        lastName: "Grant"
    };
    console.log(mySecondObject.firstName);
    // 示例 3
    var myThirdObject = new Object();
    myThirdObject.firstName = "Andrew";
    myThirdObject.lastName = "Grant";
    console.log(myThirdObject.firstName);
</script>
</body>
</html>
```

清单 1-17 展示了几种不同的对象创建方式。我个人不太常用或见到 `new Object()` 这种技术（在清单中标注为示例 3），我认为你会更频繁地看到另外两种方式。示例 1、2 和 3 都做了同样的事情：它们创建了一个对象，向其中添加了几个属性，并为这些属性赋予了一些值。每个示例都会在控制台输出以下内容：

```
Andrew
Andrew
Andrew
```

> **注意**
> 你可以将属性视为定义在对象上的变量。然而，在本书未涉及的面相对象编程领域中，有更好的定义。

### 读取和修改对象的属性

更改属性的值可以通过几种方式来完成。清单 1-18 演示了如何访问和更改对象的值。

**清单 1-18.** 访问和更改对象的值

# JavaScript 对象基础

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Primer</title>
</head>
<body>
<script>
    var myFirstObject = {};
    myFirstObject.firstName = "Andrew";
    console.log(myFirstObject.firstName);
    myFirstObject.firstName = "Monica";
    console.log(myFirstObject.firstName);
    myFirstObject["firstName"] = "Catie";
    console.log(myFirstObject["firstName"]);
</script>
</body>
</html>
```

如下输出所示，我们首先将 `firstName` 属性的值设置为 `Andrew`；紧接着，我们将其更改为 `Monica`。在这两次操作中，我们都使用了点语法，即对象名，后跟一个点，然后是属性名。稍后，我们再次更改它，但这次我们使用了关联数组语法。这种语法要求我们使用对象名，然后在方括号内指定属性名。

```
Andrew
Monica
Catie
```

使用哪种方法通常取决于个人偏好，但关联数组语法有一些巧妙的好处。例如，你可以在方括号内使用变量名，这实现了一些非常方便的动态行为。`清单 1-19` 提供了这样一个简单的例子。

`清单 1-19.` 关联数组

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Primer</title>
</head>
<body>
<script>
    var myFirstObject = {};
    myFirstObject["firstName"] = "Catie";
    console.log(myFirstObject["firstName"]);
    // 这里我们使用一个变量来确定
    // 我们正在访问哪个属性
    var propertyName = "firstName";
    myFirstObject[propertyName] = "Christopher";
    console.log(myFirstObject["firstName"]);
</script>
</body>
</html>
```

`清单 1-18` 中重要的部分是我们使用之前声明的 `propertyName` 变量更新 `firstName` 属性的地方。使用点语法，你无法做到这一点。输出如下：

```
Catie
Christopher
```

注意：在使用关联数组语法时要小心。如果你敲错了，比如说，写了 `["firstNme"]` 而不是 `["firstName"]`，你实际上会在对象上创建一个名为 `firstNme` 的新属性。

## 对象操作

### 为对象添加方法

我们之前看过函数，现在我们将要研究方法。好消息是：方法和函数非常相似，你基本上已经掌握了。让我们看看 `清单 1-20` 中所示的例子。

`清单 1-20.` 带有方法的对象

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Primer</title>
</head>
<body>
<script>
    var myCleverObject = {
        firstName: "Andrew",
        age: 21,
        myInfo: function () {
            console.log("My name is " + this.firstName + ". ");
            console.log("My age is " + this.age + ".");
        }
    };
    myCleverObject.myInfo();
</script>
</body>
</html>
```

如果你通读 `清单 1-20`，你会发现它并没有什么特别之处，直到你看到 `myInfo` 属性。这个属性和其他属性一样有一个值，只是它恰好是一个函数。最后一行显示通过对象引用调用了它。

以这种方式附加到对象上的函数被称为方法。这是为什么呢？简短而简单的答案是，实际上，无论从 JavaScript 处理它们的方式来看，还是从作为开发者的你应如何使用它们来看，它们之间都存在细微的差别。

你注意到在 `myInfo` 方法内部，我们使用 `this.name` 来引用 `name` 吗？通过使用特殊的 `this` 关键字，你可以访问同一对象的其他属性。本质上，`this` 是对当前对象的引用。（有些人可能熟悉其他语言，其中类似 `this` 的东西以 `Me` 或 `self` 的形式存在。）以下是输出：

```
My name is Andrew.
My age is 21.
```

我想对上面的清单做一个小小的改动。以下是受影响区域 `myInfo` 方法的一个片段：

```javascript
myInfo: function () {
    console.log("My name is " + firstName + ". ");
    console.log("My age is " + age + ".");
}
```

除了我从 `firstName` 和 `age` 中删除了 `this` 关键字之外，其他一切都完全相同。这是一个反面例子。如下输出所示，我的浏览器并不喜欢这样。

```
Uncaught ReferenceError: firstName is not defined
```

这个故事的寓意是（并非双关语）：如果你想避免不可预测的结果，请确保通过 `this` 关键字访问当前对象的属性。

我无法在此深入探讨面向对象编程技术，因为这是一个巨大的话题，本身就能写满很多本书。然而，尽管我在此没有过多涉及，但值得了解的是，如果你希望进一步探索，JavaScript 确实很好地支持这种范式。

### 枚举属性

你可以使用 `for in` 循环来枚举对象的属性。这是查询任何对象的一种简单方法，并且它还有许多其他用途。`清单 1-21` 提供了一个 `for in` 循环的示例。

`清单 1-21.` `for in` 循环

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript Primer</title>
</head>
<body>
<script>
    var myObject = {
        firstname: "Andrew",
        surname:"Grant",
        age: 21
    };
    for (var prop in myObject) {
        console.log(myObject[prop]);
    }
</script>
</body>
</html>
```

`清单 1-21` 使用 `for in` 循环将 `myObject` 的每个属性打印到控制台。这在某些时候会非常方便，尽管这个例子并不特别令人印象深刻。我们在这里所做的只是使用变量 `prop`（它在每次循环中都会改变）来将属性的值打印到控制台。

```
Andrew
Grant
21
```

还记得我们之前讨论的关联数组语法的使用吗？`myObject[prop]` 是一个很好的例子，说明了在何处需要这种技术。