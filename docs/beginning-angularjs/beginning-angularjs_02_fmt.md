# 控制流

一般来说，除非你通过使用循环或分支语句等方式另行指定，否则 JavaScript 会逐行被浏览器读取。循环是指能够重复执行某段代码多次；而分支则是指能够跳转到一段代码或可能跳转到另一段代码。

## 循环

让我们从循环开始。可以说，JavaScript 中最常见的循环结构是 `for` 循环。`for` 循环一开始可能看起来比较复杂，但一旦你理解了它的组成部分，使用起来并不困难。

`for` 循环有四个关键部分：

-   `计数器变量`。这是创建出来且通常只在 `for` 循环中使用的变量。其主要任务是记录循环已被进入的次数。
-   `条件逻辑`。这是决定 `for` 循环是否应该继续的地方。
-   `计数器变量`。这通常在每次循环之后递增或以其他方式改变。
-   `代码块`。这是每次循环迭代时实际执行的代码块。

结合这些解释，我们来看看清单 1-22，它展示了 `for` 循环的实际应用。希望你能通读这段代码，并将每个部分与前述要点对应起来。

**清单 1-22.** `for` 循环实例

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript 入门</title>
</head>
<body>
<script>
    console.log("循环开始");
    // 在这里设置 for 循环
    for (i = 0; i < 5; i++) {
        console.log("i 的当前值是 " + i + "。我们将再次循环，因为 " + i + " 小于 5");
    }
    console.log("循环结束");
</script>
</body>
</html>
```

我们做的第一件事是在控制台打印 `循环开始`。然后我们进入 `for` 循环。我们进入 `for` 循环是因为条件检查，即 `i < 5` 这一部分。嗯，`i`（即计数器）从 0 开始，所以 `i < 5` 的求值结果为 `true`。只有当 `i < 5` 的求值结果为 `false` 时，循环才会结束并继续执行下一行代码，在这里，就是打印 `循环结束` 到控制台的代码。

那么，变量 `i` 为什么会改变它的初始值 0 呢？这是因为每次循环执行时，它也会执行 `i++` 逻辑。因此，计数器在每次循环中都会增加，最终循环结束。

结果如下。在我稍后介绍 JavaScript 数组时，我们将再次看到 `for` 循环的实际应用。

```
循环开始
i 的当前值是 0。我们将再次循环，因为 0 小于 5
i 的当前值是 1。我们将再次循环，因为 1 小于 5
i 的当前值是 2。我们将再次循环，因为 2 小于 5
i 的当前值是 3。我们将再次循环，因为 3 小于 5
i 的当前值是 4。我们将再次循环，因为 4 小于 5
循环结束
```

`while` 循环是 `for` 循环的一个相对简单的版本。它不需要那么多的设置，但功能也没那么强大（至少在没有额外工作的情况下是如此）。`while` 循环的基本结构如下所示：

```
while( 某个值为真 ){
    执行这段代码块
}
```

当然，上面的代码不是真实的代码，但清单 1-23 提供了一个 `while` 循环的基本演示。

**清单 1-23.** `while` 循环实例

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript 入门</title>
</head>
<body>
<script>
    var i = 0;
    while (i < 10) {
        console.log("i 的值是 " + i);
        i++;
    }
</script>
</body>
</html>
```

你可能会认为 `while` 循环是 `for` 循环结构化程度较低的版本。确实，你可以愉快地用 JavaScript 编程，永远忽略 `while` 循环而只使用 `for` 循环。然而，你会遇到许多使用 `while` 循环既方便又简洁的情况。

## 条件语句

条件语句允许你实现“岔路口”逻辑。也就是说，如果指定条件为真，JavaScript 可以执行一条或多条语句。如果这个条件为假，你也可以执行一条或多条语句。

这个用户是否已登录？是？让他/她查看这些数据。否？那么将他/她发送到登录页面。清单 1-24 演示了如何在 JavaScript 中编写这种逻辑。

**清单 1-24.** JavaScript 中的 `if/else` 实例

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript 入门</title>
</head>
<body>
<script>
    var userIsLoggedIn = false;
    if(userIsLoggedIn){
        console.log("欢迎回来 - 将您导向一些非常私密的数据");
    }else{
        console.log("抱歉 - 访问被拒绝");
    }
</script>
</body>
</html>
```

通过给 `userIsLoggedIn` 变量赋值 `false`，我们设置了一个模拟用户，可以认为该用户未登录，这样我们就有东西可用了。接下来是代码的 `if(userIsLoggedIn)` 部分。`if` 语句期望放在这些圆括号之间的任何表达式或变量的求值结果为 `true` 或 `false`。只有当求值结果为 `true` 时，它才会执行关联代码块中的代码。如果求值结果为 `false`，它会执行 `else` 语句中的代码块。

我希望以下结果看起来完全合理。

```
抱歉 - 访问被拒绝
```

如果你的程序不需要，你不必提供 `else` 语句。此外，你还可以将 `if` 和 `if/else` 语句相互嵌套。清单 1-25 演示了这两个概念。

**清单 1-25.** 嵌套的条件逻辑

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript 入门</title>
</head>
<body>
<script>
    var userIsLoggedIn = false;
    var userIsVIP = true;
    if(userIsLoggedIn){
        console.log("欢迎回来 - 向您展示一些非常私密的数据");
        if(userIsVIP){
            console.log("您有权享受 25% 的折扣！");
        }else{
            console.log("您有权享受 10% 的折扣！");
        }
    }
</script>
</body>
</html>
```

此清单与清单 1-23 类似，不同之处在于 `if` 语句没有对应的 `else` 部分。在这些情况下，当条件求值为 `false` 时，根本不会执行任何操作。此外，我们使用了嵌套的 `if/else` 语句。因此，如果用户已登录，我们会再问一个问题：这个用户是 VIP 会员吗？由于 `userIsVIP` 求值为 `true`，我们给予该会员更高的折扣。

```
欢迎回来 - 将您导向一些非常私密的数据
您有权享受 25% 的折扣！
```

### 使用数组

JavaScript 数组用于在单个变量中存储多个值。JavaScript 数组非常灵活，你可以在其中存储不同类型的变量（某些语言不允许这样做）。数组允许你通过使用数字索引，根据所包含项目的位置进行操作。清单 1-26 是一个创建数组并向其中添加值的基本示例。

**清单 1-26.** 使用数组

```html
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript 入门</title>
</head>
<body>
<script>
    var myArray = [];
    myArray[0] = "Andrew";
    myArray[1] = "Monica";
    myArray[2] = "Catie";
    myArray[3] = "Jenna";
    myArray[4] = "Christopher";
    console.log("索引 0 处的项目: " + myArray[0]);
    console.log("索引 1 处的项目: " + myArray[1]);
    console.log("索引 2 处的项目: " + myArray[2]);
    console.log("索引 3 处的项目: " + myArray[3]);
    console.log("索引 4 处的项目: " + myArray[4]);
</script>
</body>
</html>
```

这里，我们创建了一个名为 `myArray` 的数组，并用五个字符串值填充它。由于 JavaScript 中的数组是从零开始的，我们从零开始，到四结束，总共五个项目。结果如下：

```
索引 0 处的项目: Andrew
索引 1 处的项目: Monica
索引 2 处的项目: Catie
索引 3 处的项目: Jenna
索引 4 处的项目: Christopher
```

试图保持索引清晰，即跟踪哪个项目在哪个位置，可能会有些棘手。JavaScript 提供了 `Array.length` 属性，以便你可以利用它进行操作。清单 1-27 提供了一个使用 `length` 属性的示例。

**清单 1-27.** 使用 Length 属性

```
...
var myArray = [];
myArray[myArray.length] = "Andrew";
myArray[myArray.length] = "Monica";
myArray[myArray.length] = "Catie";
myArray[myArray.length] = "Jenna";
myArray[myArray.length] = "Christopher";

// 显示第一个项目
console.log("第一个项目是: " + myArray[0]);
// 显示最后一个项目
console.log("最后一个项目是: " + myArray[myArray.length - 1]);
...
```

清单 1-27 与清单 1-26 类似，但这里我们没有硬编码索引值，而是使用 `length` 属性来计算当前位置。请注意需要适应数组从零开始的特性。要访问数组中的最后一个项目，我们需要从 `length` 属性中减去 1。

```
第一个项目是: Andrew
最后一个项目是: Christopher
```

## 数组字面量

到目前为止，我们创建数组的方式可能被认为是一种冗长的方法。我将向你展示另一种更简洁的方法，并且可以说，当你一次性创建数组并用值填充它时，可读性更强。不必这样做：

```
var myArray = [];
    myArray[0] = "Andrew";
    myArray[1] = "Monica";
    myArray[2] = "Catie";
    myArray[3] = "Jenna";
    myArray[4] = "Christopher";
```

你可以通过以下方式达到相同的结果：

```
var myArray = ["Andrew","Monica","Catie","Jenna","Christopher"];
```

在大多数情况下，这当然是我偏爱的风格。我选择第一种方法主要是因为它更能体现数组基于索引的特性。

## 枚举和修改数组值

枚举数组的常用方法是使用 `for` 循环，我在本章前面的“控制流”部分已经介绍过。清单 1-28 展示了这种方法的实际应用。

**清单 1-28.** 枚举数组

```
var myArray = ["Andrew","Monica","Catie","Jenna","Christopher"];

for(var i = 0; i < myArray.length; i++) {
    console.log(myArray[i]);
}
```

清单 1-28 的输出如下：

```
Andrew
Monica
Catie
Jenna
Christopher
```

如你所见，该方法依赖于 `Array.length` 属性，从 0 循环到数组中的最后一个索引。

修改数组值与修改任何其他变量的值相同，只是你需要知道它在数组中的位置。清单 1-29 展示了如何通过向每个项目添加姓氏来更新整个数组。

**清单 1-29.** 修改数组值

```
<!DOCTYPE html>
<html>
<head>
    <title>JavaScript 入门</title>
</head>
<body>
<script>
    var myArray = ["Andrew","Monica","Catie","Jenna","Christopher"];
    console.log("修改前: ", myArray);

    for(var i = 0; i < myArray.length; i++) {
        myArray[i] = myArray[i] + " Grant";
    }

    console.log("修改后: ", myArray);
</script>
</body>
</html>
```

此清单中最关键的部分是 `myArray[i] = myArray[i] + " Grant";`。这里我们做的只是在每次循环遍历时，将姓氏追加到位置 `i` 处的现有值上。注意，我在修改数组内容之前和之后都将整个数组记录到了控制台。将数组传递给 `console.log()` 是一种方便的转储整个数组内容以供检查的方法。输出如下：

```
修改前: ["Andrew", "Monica", "Catie", "Jenna", "Christopher"]
修改后: ["Andrew Grant", "Monica Grant", "Catie Grant", "Jenna Grant", "Christopher Grant"]
```

### 回调函数

对于新手程序员和经验丰富的专业人士来说（至少对于那些刚接触回调函数所基于的函数式编程风格的人来说），回调函数可能都有点令人困惑。我认为，理解的关键首先是要明白：函数也是对象，可以像 JavaScript 中的任何其他值一样被传递。

让我们慢慢来。清单 1-30 展示了一个示例，说明了如何创建一个变量，然后将一个函数存储在该变量中。

**清单 1-30.** 在变量中存储函数引用：第一部分

```
<!DOCTYPE html>
<html>
<head>
<title>JavaScript Primer</title>
</head>
<body>
<script>
var myFunctionReference = function () {
console.log('callbacks part 1')
}
myFunctionReference();
myFunctionReference;
myFunctionReference();
</script>
</body>
</html>
```

清单 1-30 非常简短，但其中阐释了一个特别重要的概念。我们首先声明了一个名为 `myFunctionReference` 的变量，并在其中存储了一个函数，或者更准确地说，是存储了一个对函数的引用。

你可能会觉得这个函数看起来有点奇怪；它没有名字。这没关系，因为它被存储在变量 `myFunctionReference` 中，所以当我们想使用这个函数时，可以使用圆括号来调用它。

仔细看最后三行。在两行中，我使用了圆括号，但在其中一行中，我没有使用。在没有使用圆括号的情况下，函数引用不会被调用（或执行）。正是圆括号（也称为调用运算符）使得函数得以运行。以下是输出结果：

```
callbacks part 1
callbacks part 1
```

函数本身是可以赋值给变量的值，这个概念很重要。如果你以前没有使用过匿名函数（没有名称的函数），清单 1-31 的做法可能（也可能不）会让你觉得更直观。

**清单 1-31.** 在变量中存储函数引用：第二部分

```
<!DOCTYPE html>
<html>
<head>
<title>JavaScript Primer</title>
</head>
<body>
<script>
function anotherFunctionReference() {
console.log('callbacks part 2');
}
var x = anotherFunctionReference;
x();
anotherFunctionReference();
x();
anotherFunctionReference();
x();
</script>
</body>
</html>
```

清单 1-31 定义了一个函数，并分两步将该函数的引用存储了起来。这次，函数是有名字的。我们可以同时使用函数名和引用来调用它。以下输出结果证实了这一点。

```
callbacks part 2
callbacks part 2
callbacks part 2
callbacks part 2
callbacks part 2
```

牢记函数是可以赋值给变量的值这一概念，我们接下来看看回调函数。回调函数其实就是你传递给其他函数的函数，以便它们可以在稍后的某个时间点被调用。你想这样做的原因可能各不相同，但通常是因为某些情况需要等待一段时间，你的函数才能获得足够的上下文来有意义地执行，例如向 Web 服务器发起 Ajax 调用时。

# JavaScript 回调函数与 JSON

> **注意：** Ajax 允许通过在后台与服务器交换少量数据来异步更新网页。这使得无需重新加载整个页面就能更新网页的某些部分。AngularJS 支持此功能的方式之一是通过其 `$http` 服务，我们将在第 7 章中看到更多相关内容。

清单 1-32 有点刻意，但它展示了回调函数工作的一般原理。

**清单 1-32.** 一个简单的回调函数实战

```
<!DOCTYPE html>
<html>
<head>
<title>JavaScript Primer</title>
</head>
<body>
<script>
var actionsToTakeWhenServerHasResponded = function () {
console.log('The server just responded!')
}
function communicateWithServer(callback) {
callback();
}
communicateWithServer(actionsToTakeWhenServerHasResponded);
</script>
</body>
</html>
```

这里有一个名为 `actionsToTakeWhenServerHasResponded` 的变量。这个变量是一个函数引用。在接下来的一行，我们有一个名为 `communicateWithServer` 的函数。这里需要注意的一点是，这个函数接受一个参数，我们将其命名为 `callback`，它期望该参数是一个函数引用。

最后，在最后一行，我们调用了 `communicateWithServer` 函数，并将 `actionsToTakeWhenServerHasResponded` 变量传递给它。我希望你能看到，在我们的 `communicateWithServer` 函数内部，我们的 `actionsToTakeWhenServerHasResponded` 函数通过回调引用被执行了。请查看以下结果：

```
The server just responded!
```

在很大程度上，这个例子代表了回调函数的本质。但它有一个没有很好地展现的点，那就是当 `communicateWithServer` 执行某个可能冗长的任务时，时间的流逝。而这恰恰是回调函数的真正意义所在——你的程序可以继续执行，而不是闲置等待某个冗长的进程完成。以下是一个代码片段，展示了这在实战中可能的样子：

```
console.log('1')
$http.post('http://someurl.com/someService', data).success(function () {
console.log('2')
});
console.log('3')
```

这个例子的有趣之处在于 `success` 方法。它接受一个函数作为参数。这次我们懒得将函数存储在变量中。它直接在方法调用中创建（这是一种非常常见的技术）。`$http.post()` 方法必须调用服务器并等待响应。在稍后的某个时间点，如果一切顺利，`success` 方法将会执行我们传递给它的回调函数。这个过程通常至少需要几秒钟。我们看看这种场景下的输出会是什么样子。

```
1
3
2
```

这里需要观察的关键点是，输出中 3 出现在 2 之前。这是因为包含 `console.log('2')` 语句的回调函数是在未来的某个时间点执行的。得益于回调函数的力量，你的程序无需等待；它会继续正常执行，心里明白以后会有"回调"发生。

### JSON

JavaScript 对象表示法（JSON）是一种轻量级的数据交换格式。本质上，它用一种比 XML 更紧凑、同时既相对可读又完全可机器解析的方式来表示数据。如果你需要在不同位置之间发送数据，甚至将其存储在某处，JSON 通常是个不错的选择。

因为 JSON 就是 JavaScript（准确地说，是 JavaScript 的一个子集），所以使用起来非常方便。与 XML 不同，它在网络传输中速度要快得多。我不会过多深入介绍 JSON，但会展示它的样子。清单 1-33 展示了一个 JSON 数据示例。

**清单 1-33.** JSON 数据示例

```
{
    "firstName": "John",
    "lastName": "Smith",
    "address": {
        "streetAddress": "21 2nd Street",
        "city": "New York",
        "state": "NY",
        "postalCode": 10021
    },
    "phoneNumbers": [
        "212 555-1234",
        "646 555-4567"
    ]
}
```

我之前介绍过 JavaScript 对象，所以希望这段代码看起来眼熟。这本质上是一个包含多个属性的 JavaScript 对象，用于表示 John Smith 的联系信息。`firstName` 和 `lastName` 是简单的字符串值。`address` 属性本身是一个对象，而 `phoneNumbers` 属性是一个数组。

同样的内容用 XML 表示会冗长得多，在 JavaScript 中操作起来相对困难，并且会占用更多内存和存储空间。清单 1-34 展示了将清单 1-33 中的 JSON 表示为 XML 的形式。

**清单 1-34.** 将清单 1-33 中的 JSON 表示为 XML

```
<?xml version="1.0" encoding="UTF-8" ?>
<contact>
    <firstName>John</firstName>
    <lastName>Smith</lastName>
    <address>
        <streetAddress>21 2nd Street</streetAddress>
        <city>New York</city>
        <state>NY</state>
        <postalCode>10021</postalCode>
    </address>
    <phoneNumbers>
        <phoneNumber>212 555-1234</phoneNumber>
        <phoneNumber>646 555-4567</phoneNumber>
    </phoneNumbers>
</contact>
```

请务必记住，JSON 是 XML 的一种替代方案，而非取代品。XML 也有其优势：它比 JSON 更具自描述性，并且可以说对人更可读。不过，当你以 JavaScript 开发者的身份工作时，更可能会频繁遇到 JSON，因为它被广泛应用于许多常见场景，例如与后端服务器通信。

## 总结

对 JavaScript 的这番简要介绍不会让你成为专家，但我希望它是一次有用的复习或快速入门。我们研究了核心语言特性，如语句、函数、数组和对象。在本书后续章节中，我们将一直使用这些特性。在适当的地方，我会提供一些有用的提示和注释，对这些主题及其他内容进行详细阐述。这对于那些与 AngularJS 同步学习 JavaScript 的读者来说尤其有用。