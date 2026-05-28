# 单元测试简介

开门见山地说，`QUnit` 是一个为简化单元测试而编写的框架。因此，每当我们进行单元测试时，实际上是在测试目标代码中最小功能单元的功能。你可能会好奇为什么使用“单元”这个术语。对此，我们的回答是：由于理想的代码是按模块化方式编写的，在这样的模块化代码中，“单元”就是被其他部分代码调用以提供附加功能的最基本代码片段。我们理解掌握这一概念并不容易，因此准备了一个小例子来解释单元代码长什么样。

假设有一个方法 `do()` 和一个方法 `check()`。这两个方法都接受一个参数，分别表示“要执行的任务”和“要检查的任务”。用 JavaScript 编写这两个方法的代码如下：

```javascript
function do(thisThing) {
    ...// 执行名为 "thisThing" 的任务
}

function check(thisThing) {
    ...// 检查名为 "thisThing" 的任务是否可执行
}
```

现在假设有一个功能，它接收一个任务、检查任务，然后执行该任务。该功能的 JavaScript 实现如下：

```javascript
function carryOut(someThing) {
    var thisThing = someThing;
    if(check(thisThing)) {
        do(thisThing);
    } else {
        ...// 显示相应错误
    }
}
```

在这里，方法 `carryOut` 依赖于方法 `check` 和 `do`。因此，要测试方法 `carryOut` 是否正常运行，你必须确保方法 `check` 和 `do` 各自都正常运行。也就是说，`check`、`carryOut` 和 `do` 是独立运行的最小代码片段，无论被调用多少次，对于相同的输入，这三个方法的输出都不会改变。因此，它们就是整个代码生态系统（包含 `check`、`do` 和 `carryOut` 方法）中的“单元”。所以，当需要测试这些单元的功能时，单元测试的原理便派上了用场。

> **注意：** 单元是应用程序中可测试的最小部分。

我们希望尽可能多地介绍单元测试的内容，以便你能做好准备，开始使用 `QUnit`。因此，你需要掌握一个重要的概念——**测试用例**。它不仅会帮助你使用 `QUnit`，也适用于任何其他单元测试框架。从最通用的角度来说，测试用例是一种用于判断目标应用程序是否正常运行的算法。在这里，你可以重新回顾我们之前给出的例子，感受一下测试用例可能是什么样子的。因此，从算法的角度看，你为检查目标代码中的方法而编写的整个过程，就是测试用例。所以，如果你编写了一个名为 `testCarryOut` 的方法来检查 `carryOut` 方法在输入正确时是否输出正确结果，那么恭喜你，你已经创建了一个测试用例。创建测试用例是我们将在后续章节中很快探讨的主题。

## 单元测试的必要性

在介绍代码编写相关内容的书籍中提及测试，其主要目的是让你相信：测试过程可以通过编写代码来执行，即测试可以实现自动化。掌握了编写代码来测试已有代码的方法后，你就可以轻松地继续实现更多功能，而无需担心修改会对现有代码产生不希望的副作用。下面我们举一个例子，说明为什么以及何时需要建立单元测试。

我们坚信，用同一个例子来展示问题的多个维度，对读者（也就是你）来说更有益处；因此，全书我们始终秉持这一信念。这里，为了说明为什么以及何时需要单元测试，我们也采用 第 8 章 中的一个例子。在该章中，我们编写了一个名为 `Validation` 的类，用于讨论通过 Ajax 进行表单验证。如果要求你检查这个类的功能，一种常见做法是：编写一个 HTML 表单，将 `Validation` 功能附加到该表单上，然后传入一些随机值来检查输出。虽然这对于 `Validation` 类这样简单的场景可能看似合适，但对于更复杂的功能，你可能会遗漏许多可能产生错误的输入。

此时，通过编写测试用例来测试代码的单元部分就显得至关重要了。在 `Validation` 类中，我们可以将 `check` 方法识别为一个单元。我们提醒一下，`Validation` 类中的 `check` 方法接受一个 `name` 参数，并据此检查由选择器标识的 HTML 表单元素是否包含无效元素。一旦该方法遇到任何无效元素，就会抛出异常。因此，如果你想测试 `check` 方法的功能，就需要为此编写一些代码。让我们看看测试代码长什么样：

```javascript
Validation.prototype.testCheckName = function(value, expected) {
    this.name = value;
    var result = 'Passed';
    try {
        this.check('name');
    } catch(exception) {
        result = "Failed";
    }
    if(result != expected) {
        return "Failed";
    } else {
        return "Passed";
    }
}

var validate = new Validation();
console.log(validate.testCheckName("Practical jQuery", "Pass"));
```

请注意，我们将这个测试功能添加到了 `Validate` 类本身中。这也会让你对 `QUnit` 的起源有所了解。我们稍后会介绍这一点。言归正传，在 `testCheckName` 方法中，我们尝试检查验证名称的功能是否正确。我们通过向测试方法传递一个值以及预期结果来实现这一点。如果提供的值有效，该方法将返回 `"Passed"`；如果无效，则返回 `"Failed"`。实现也很简单：如果提供的输入无效，`check` 方法会抛出异常，我们很好地利用了这一点。默认情况下，测试方法假设输入会通过测试；如果出现异常（由于无效输入），方法返回 `"Failed"`；如果没有异常，则返回 `"Passed"`。类似地，根据方法处理的值的类型，还可以有 `testCheckEmail`、`testCheckPhone` 等多种方法。

> **注意：** 正如我们通过向 `Validate` 类添加新方法来测试特定方法的功能一样，你可以很自然地联想到 `QUnit` 框架的起源。后来，由于意识到需要建立完善的测试框架，这些方法被分离出来，以便用于通用的 JavaScript 代码。

### 为什么选择 QUnit？

当你开始编写测试代码时，一个很自然的问题会浮现在脑海中：既然可以自己编写代码，为什么还需要一个框架？考虑到学习曲线、业务需求的强度等因素，这个问题完全可以理解。但是，框架能帮助你避免重复编写用于执行某些常见任务的代码。在这里，常见的任务就是单元测试，而 QUnit 框架提供了许多方法可以帮助你完成这项工作。因此，一旦你使用了 QUnit，就无需再为诸如测试用例执行结果的显示界面等问题而烦恼。

如果你编写一个测试用例来检查 `check` 方法的功能，你就必须实现整个测试流程，而这通常是缺乏标准化的。另一个人做同样的事情时，又需要从头实现相同的算法。这并非明智且高效的编程资源利用方式。使用一个框架（此语境下指 QUnit）可以避免这种低效。你可以利用框架提供的方法，轻松地测试多个方法（一次测试一个）。我们保证会介绍 QUnit 提供的所有此类方法。我们只是在等待你掌握足够多的 QUnit 基础知识后再进行介绍。

虽然我们列举的使用 QUnit 的理由可能看起来并不重要——你可能会轻易地认为自己可以创建自己的用户界面来查看测试结果——但使用框架所带来的差异是实质性的。这种差异是可以量化的：创建 UI 所需付出的努力，加上让 UI 兼容不同浏览器所需的额外工作。诚然，你现在可能已经具备编写浏览器兼容用户界面的专业知识和信息，但当有人（具象化的 QUnit 先生/女士）免费为你完成这项任务时（QUnit 是免费且开源的），接受这样一双援助之手并非不明智之举！使用 QUnit 还有一个不那么明显但很重要的影响：你可以为目标代码编写测试用例（即你希望应用程序在何种场景下被测试）。虽然 QUnit 框架提供的方法都有完善的文档，但这样做实际上是为将要接手目标代码库的新开发者简化了工作。原因很简单，想想看：你写下了代码将运行的各种场景，新开发者就能拥有更平缓的学习曲线！你编写的测试用例将简化跨浏览器测试 JavaScript 或 jQuery 代码的任务。你只需执行测试用例，或者用你喜欢的叫法——代码测试程序。执行完成后，你可以轻松比较结果，查看哪个代码在哪个浏览器上失败，从而可以着手寻找问题的解决方案。

### QUnit 入门

使用任何框架的第一步都是将其下载到开发系统中。这对 QUnit 也同样适用。你需要从 QUnit 官方网站 [`http://qunitjs.com`](http://qunitjs.com/) 获取一份框架副本。QUnit 网站提供最新版本的框架。在撰写本文时，最新版本是 1.18.0，可下载文件名为 `qunit-1.18.0.js`。此时，你应该知道 QUnit 提供的功能需要在网页内部使用，以便测试执行的结果能以视觉友好的格式显示。为此，你还需要下载一个名为 `qunit-1.18.0.css` 的样式表。

**提示**

既然你对 jQuery 框架已经有了相当的了解，你自然会好奇任何需要在网页浏览器上运行的应用程序的浏览器兼容性问题。QUnit 对此做出了澄清：QUnit 1.x 支持所有 jQuery 1.x 框架所支持的浏览器。

### QUnit 语法

让我们快速了解一下 QUnit 框架的语法。我们特意用了“快速”这个词，因为 QUnit 框架的语法并不难理解。它只是一个基于 JavaScript 的框架，所以语法对你来说会相当熟悉。如果说它的语法会让你想起 jQuery 语法，你肯定会同意，因为你可能还记得本章前面提到过 QUnit 本身就源自 jQuery。为了让你熟悉 QUnit 的语法，让我们先瞥一眼编写测试用例时需要用到的一个函数。这个函数直观地被称为 `test`。它的作用就是测试某个功能。该方法的写法是 `QUnit.test`。这个 `test` 方法需要两个输入参数：第一个参数是测试用例的标题，另一个是实际测试代码的回调函数。因此，整个 `test` 方法的语法如下：

```
QUnit.test('测试用例标题', function(assert){
    ...// 测试代码在这里
});
```

**注意**

我们稍后会详细解释 `test` 方法，所以你不用为该方法的功能和用法等细节担心。

这是你需要了解的唯一语法。整个 QUnit 框架中所有可用的方法都使用这种语法。如果你更仔细地观察 `test` 方法的语法，你会注意到，就像 jQuery 方法通过 `jQuery.methodName` 或 `$.methodName`（取决于别名）调用一样，QUnit 方法的调用方式也完全相同。在这里，你应该知道 `QUnit` 是编写测试方法的类名，因此方法必须通过该类名来调用。

### 设计测试结果的样式

我们之前提到过，QUnit 提供了一种样式化的方式来展示你使用 QUnit 执行的测试用例的结果。为了设计结果的样式，QUnit 要求你添加一些元素，这样它就可以将样式注入到你想要显示测试用例执行结果的网页中。因此，你需要添加两个 HTML `div` 元素，其 ID 分别为 `qunit` 和 `qunit-fixture`。你还必须添加以下 `div` 元素：

```
<div id="qunit"></div>
<div id="qunit-fixture">
```

**提示**

你可能还记得，在下载框架时，我们要求你除了下载 JavaScript 文件外，还要下载一个 CSS 文件。我们提到的样式完全来自这个样式表。

为了使 CSS 样式对包含 `test` 结果的整个网页生效，你需要在文档的 `head` 部分添加 `script` 标签。至于包含 JavaScript 文件（QUnit 框架本身），你必须决定将其放置在何处。你可能需要参考第 2 章，我们在其中建议你将一些 JavaScript 库包含在你的网页中。

### 编写第一个测试用例

现在，你可以继续使用 `QUnit` 框架中提供的方法，编写你的第一个测试用例。我们将以你在第 8 章中编写的 `Validation` 功能为例，为你呈现一个测试用例，以便你能将相关主题联系起来，理解其工作原理。为简化过程，我们将 JavaScript 代码和测试代码并列展示，方便你对比观察。待你足够熟悉后，便可以轻松地将两类代码分开。这里还需要说明一下，我们对 `Validation` 类做了细微调整，使其更适配测试场景。不过，我们向你保证，这些改动不会改变你编写 `Validation` 类的方式。代码如下所示：

```
<html>
<head>
<link rel="stylesheet" href="http://code.jquery.com/qunit/qunit-1.18.0.css" />
<script type="text/javascript" src="http://code.jquery.com/jquery-1.10.2.js" ></script>
<script type="text/javascript" src="http://code.jquery.com/qunit/qunit-1.18.0.js" ></script>
<script type="text/javascript" >
function Validation() {
    this.name = !$('input[name="name"]').val() ? '' : $('input[name="name"]').val();
    this.email = !$('input[name="email"]').val() ? '': $('input[name="email"]').val();
    this.phone = !$('input[name="phone"]').val() ? '': $('input[name="phone"]').val();
}
Validation.prototype.check = function (what) {
    switch (what) {
        case 'name':
            var validName = /^(a-z?(\ )?){3,}$/i;
            if (this.name.length > 0 && validName.test(this.name) === false) {
                throw "Invalid characters in name";
            }
            break;
        case 'email':
            var validEmail = /^([a-z0-9]\.?\_?)+\@[a-z0-9]+\.?[a-z]{2,3}\.?[a-z]{2,3}$/i;
            if (this.email.length > 0 && validEmail.test(this.email) === false) {
                throw "Email format not proper.";
            }
            break;
        case 'phone':
            var validPhone = /^\+?[0-9]{6,15}$/i;
            if (this.phone.length > 0 && validPhone.test(this.phone) === false) {
                throw "Phone number needs to be worked upon";
            }
            break;
    }
}
QUnit.test("Checking Valid Name", function(assert){
    var validate = new Validation();
    validate.name = 'Practical jQuery ED1';
    assert.throws(
        function () {
            validate.check('name');
        },
        /Invalid characters in name/,
        "Input String Not Proper"
    );
});
</script>
</head>
<body>
<div id="qunit"></div>
<div id="qunit-fixture"></div>
</body>
</html>
```

查看上述代码，你会发现我们只是复用了 `check` 方法。这里你需要注意到的新代码部分，是我们使用 `QUnit` 框架提供的一种方法——`test` 方法编写的测试用例。因此，`QUnit` 框架提供的 `test` 方法，是执行测试用例的一种途径。你可能还记得本章前面部分曾简要介绍过该方法：它接受一个字符串作为第一个参数，以及一个作为回调函数执行的函数作为第二个参数。作为 `test` 方法第二个参数指定的回调函数，实际上是定义在 `QUnit` 框架内部的一个对象，该框架包含执行断言的方法。

# 单元测试中的断言

单元测试中的断言，是一个尝试做出某些声明并检查该声明是否成功执行的过程。简单来说，如果有一个功能，断言会假设该函数能给出正确输出，然后检查输出是否真的正确。为此，`QUnit` 框架提供了一个名为 `assert` 的对象。这个对象是父对象 `QUnit` 的子对象，包含提供断言功能的方法。正是这个 `assert` 对象作为唯一参数传递给回调方法，由 `test` 方法执行。我们将在本章后续部分介绍最常用的断言方法，但为了让你理解如何编写测试用例，当前你需要先了解 `throws` 方法——这是一种断言方法，用于检查 `Validation` 类提供的 `check` 方法。

回到对提供代码的解释，我们执行了一个测试，用于检查目标方法（`check` 方法）能否识别无效字符串。为使测试用例正常工作，我们对 `Validation` 类的构造器做了细微改动。如果你记得旧版 `Validation` 类，会想起构造器中没有对非空值的检查；我们现在为每个成员变量（姓名、电子邮件和电话号码）都添加了此类检查。这虽然增加了一个检查点以防止未初始化的变量，但其更重要的区别在于，我们现在可以从类外部为每个成员变量设置值。

就测试用例而言，我们在其中声明了一个 `Validation` 类的新对象。利用该对象，我们在成员变量 `name` 中设置了要测试的值。在准备好对象以检查输入后，我们调用 `throws` 方法来测试 `check` 方法是否能针对给定输入正常工作。`throws` 方法使用了三个参数。第一个参数是一个函数，它调用了一个预期会抛出异常的方法（具体是 `check` 方法）。`throws` 方法的第二个参数是一个正则表达式模式，用于与抛出的异常消息进行比对。第三个参数（也是最后一个参数）是一条消息，当测试通过时会在网页浏览器中显示。这里你可以看到浏览器的输出：你传入一个无效输入，并预期该无效输入会抛出异常。一旦异常被抛出，`throws` 方法会比对抛出异常时显示的消息。简而言之，当测试通过时（即输入本身是无效字符串），你会看到“Input String Not Proper”这条消息。

执行测试后，你将看到一个如图 12-1 所示的页面。

![A978-1-4842-0787-1_12_Fig1_HTML.jpg](img/A978-1-4842-0787-1_12_Fig1_HTML.jpg)

图 12-1. 测试的执行

## 常用的 QUnit 方法

现在，你可以了解一下 `QUnit` 框架提供的其他断言方法。我们相信，上述演示足以让你探索 `QUnit` 提供的各种方法。这些方法也能帮助你为各种条件编写测试用例。

`QUnit` API 包含多种方法，可在测试目标代码时进行断言。本章列出了一些常用方法，并在可能的情况下演示了其用法。以下讨论将极大帮助你理解如何使用 `QUnit` 编写测试用例。

### `equal`

程序员深知相等运算符比较的重要性。它是比较中最常用的操作之一。在 QUnit 中，提供了一个使用 `equal` 方法检查相等性的功能。`equal` 方法实际上是一个断言。它接受三个参数：第一个参数表示你想要测试的对象；第二个参数表示期望值的对象；第三个参数（恰好是这个断言方法的最后一个参数）表示断言成功后输出到浏览器的消息。让我们看一个例子来更好地理解它的用法。考虑一个根据传入的类型参数返回某个值的函数。我们将演示如何使用 `equal` 断言方法来检查函数的输出。

```javascript
function returnValue(type){
    switch(type){
        case "number":
            return 987654321;
        case "string":
            return "I return string";
        case "boolean":
            return true;
    }
}
    QUnit.test("Checking equal()", function(assert){
        assert.equal(
            returnValue('number'),
            "987654321",
            "Match Pass"
        );
    });
```

执行测试用例的输出如图 12-2 所示。

![A978-1-4842-0787-1_12_Fig2_HTML.jpg](img/A978-1-4842-0787-1_12_Fig2_HTML.jpg)

图 12-2. `equal` 断言的输出

### `strictEqual`

像你这样细心的开发者都观察敏锐。你可以轻易发现，即使 `returnValue` 方法返回的值是数字类型，`equal` 方法也只是检查值而忽略类型。`strictEqual` 断言克服了这一点，它在检查值的同时还会检查类型。考虑同一个 `returnValue` 方法，使用 `strictEqual` 断言就足以让你理解其工作原理。进行此断言的代码如下，图 12-3 展示了其输出。

![A978-1-4842-0787-1_12_Fig3_HTML.jpg](img/A978-1-4842-0787-1_12_Fig3_HTML.jpg)

图 12-3. `strictEqual` 的输出

```javascript
QUnit.test("Checking equal()", function(assert){
    assert.strictEqual(
        returnValue('number'),
        "987654321",
        "Matching Values"
    );
});
```

### `notEqual`

既然有 `equal` 断言，那么也必然有 `notEqual` 断言。很明显，它的作用与 `equal` 相反：它在不考虑待匹配值类型的情况下断言不相等。考虑同一个 `returnValue` 方法，补充说明 `notEqual` 断言的代码如下：

```javascript
QUnit.test("Checking notEqual()", function(assert){
    assert.notEqual(
        returnValue('number'),
        "987654321",
        "Matching Values"
    );
});
```

该断言的输出如图 12-4 所示。

![A978-1-4842-0787-1_12_Fig4_HTML.jpg](img/A978-1-4842-0787-1_12_Fig4_HTML.jpg)

图 12-4. `notEqual` 断言输出

### `deepEqual`

当目标值是原始类型（如字符串、数字、布尔值）时，你可以匹配这些值，但如果要比较两个非原始值（对象），该怎么办？为此，QUnit 提供了一个名为 `deepEqual` 的方法，它在比较两个对象时进行断言，并检查断言是否为真。考虑同一个 `returnValue` 方法，我们为其添加一个新的 case，以演示按需返回对象（通过向其传递适当的值作为参数）。`deepEqual` 方法的代码和用法如下所示：

```javascript
function returnValue(type){
    switch(type){
        case "number":
            return 987654321;
        case "string":
            return "I return string";
        case "boolean":
            return true;
        case "object":
            var returnObject = {
                name: "Practical jQuery",
                authors: "By Kumar and Chaudhary",
                isbn: 9781484207888
            }
        return returnObject;
    }
}

QUnit.test("Checking deepEqual()", function(assert){
    var checkObject = {
        name: "Practical jQuery",
        authors: "By Kumar and Chaudhary",
        isbn: "9781484207888"
    };
    assert.deepEqual(
        returnValue('object'),
        checkObject,
        "Matching Objects"
    );
});
```

执行测试的结果如图 12-5 所示。

![A978-1-4842-0787-1_12_Fig5_HTML.jpg](img/A978-1-4842-0787-1_12_Fig5_HTML.jpg)

**图 12-5.** `deepEqual` 的执行

### `ok`

这是最容易使用的断言方法，在需要检查布尔值（`true` 或 `false`）的场景中非常有用。当遇到 `true` 值时，此断言成功。该方法接受两个参数：第一个是要检查的值或表达式，第二个是断言的描述（以字符串形式）。我们来了解一下这个断言方法的用法。我们再次对 `returnValue` 方法进行了一些修改，添加了一个默认 case。添加这个后，如果没有向 `returnValue` 方法传递参数，该方法将返回布尔值 `false`。综合起来，代码和测试用例如下：

```
function returnValue(type){
    switch(type){
        case "number":
            return 987654321;
        case "string":
            return "I return string";
        case "boolean":
            return true;
        case "object":
            var returnObject = {
                name: "Practical jQuery",
                authors: "By Kumar and Chaudhary",
                isbn: 9781484207888
        }
        return returnObject;
        default:
            return false;
    }
}

QUnit.test('Checking ok()', function(assert){
    assert.ok(
        returnValue(),
        "Checking true or false"
    );
});
```

执行测试的输出如图 12-6 所示。

![A978-1-4842-0787-1_12_Fig6_HTML.jpg](img/A978-1-4842-0787-1_12_Fig6_HTML.jpg)

**图 12-6.** `ok` 断言的执行

### `notOk`

`QUnit`框架提供的`notOk`断言与`ok`断言功能相反。与`ok`断言非常相似，`notOk`也接受两个参数：第一个是要检查是否为`true`或`false`（即布尔值）的值或表达式，第二个参数是表示断言描述的字符串。`notOk`和`ok`之间的区别在于：当被评估的值或表达式结果为`false`时，`notOk`断言成功（与`ok`断言中的`true`值相反）。查看以下代码，您将清楚理解这一概念：

```
QUnit.test('Checking notOk()', function(assert){
    assert.notOk(
        returnValue(),
        "Checking true or false"
    );
});
```

在这个示例中，我们没有做任何改动，而是直接使用了`returnValue`方法提供的相同功能。当未向`returnValue`方法传递任何参数时，它返回布尔值`false`。因此，当`returnValue`方法返回的值是`false`时，`notOk`断言成功。

执行测试用例的输出如图 12-7 所示。

![A978-1-4842-0787-1_12_Fig7_HTML.jpg](img/A978-1-4842-0787-1_12_Fig7_HTML.jpg)

**图 12-7.** `notOk`测试执行输出

**提示**

如前所述，`QUnit`是一个用于自动化单元测试的框架，它通过`QUnit` API 提供了丰富的方法集来帮助您测试目标应用程序。我们仅介绍了一些我们认为能让您入门的方法。完整的 API 文档可在`QUnit`官方网站上找到，网址为：[`http://api.qunitjs.com/`](http://api.qunitjs.com/)。

### 测试 DOM 操作

读到此处，您已经获取了关于编写测试用例以测试代码单元部分的足够信息。同时，您很自然地会开始思考是否可以将这些知识应用于测试`jQuery`更常用的功能：DOM（文档对象模型）操作。您会记得，`jQuery`框架是一个 DOM 操作库，因为它提供了便捷的 DOM 操作工具。因此，我们借此机会，通过讨论如何使用`QUnit`测试`jQuery`代码所做的更改是否有效，将本章与本书其他部分联系起来。

您会记得，DOM 代表 web 浏览器中渲染的 HTML，为了操作网页，您必须对 DOM 进行更改（使用`jQuery`）。本书中您对 DOM 进行的操作类型，要么是更改（通过添加或替换）某个 DOM 节点的文本值，要么是更改某些 CSS 属性。这种 DOM 操作类型在使用`jQuery`时最为常见。让我们专注于为这类 DOM 操作编写测试用例，这样您将学会如何为您在日常 web 开发活动中可能遇到的其他 DOM 操作编写测试用例。

假设您已经熟悉 DOM 操作，让我们看一个代码示例，它将帮助您理解如何编写测试有效 DOM 操作的测试用例。假设您有一个非常简单的 HTML，例如：

```
<!DOCTYPE HTML>
<html>
<head>
<title>--::Testing DOM manipulation using QUnit::--</title>
<link rel="stylesheet" href="http://code.jquery.com/qunit/qunit-1.18.0.css" />
<script type="text/javascript" src="http://code.jquery.com/jquery-1.10.2.js" ></script>
<script type="text/javascript" src="http://code.jquery.com/qunit/qunit-1.18.0.js" ></script>
</head>
<body>
<div id="qunit"></div>
<div id="qunit-fixture">
<div id="target">This text will be changed on page load </div>
</div>
<script type="text/javascript">
function manipulateDOM(targetElement){
    $('#'+targetElement).html('This is the changed text');
}
QUnit.test('Testing simple DOM manipulation', function(assert){
    manipulateDOM('target'),
    assert.equal(
        $('#target').html(),
        'This is the changed text',
        'Checking DOM manipulation'
    );
});
</script>
</body>
</html>
```

**注意**

这里提供的 HTML 包含一个您应该了解的`QUnit`框架的非常有趣的属性。在我们提供的 HTML 中，我们使用了`id`为`qunit-fixture`的`div`，之前我们把它留空了。无论需要测试什么代码，这段代码都让您知道它的存在，并且 DOM 中的正确位置应该在这个`qunit-fixture div`内部。

让我们解释一下 DOM 操作测试用例。我们在此测试的 DOM 操作是针对`id`为`target`的`div`。当测试用例执行时，它首先更改`id`为`target`的`div`元素，然后针对更改后的值进行断言（通过使用`jQuery`的`html()`方法获取目标`div`内包含的文本）。由于测试用例所做的断言是正确的，因此测试通过。

执行测试的输出如图 12-8 所示。

![A978-1-4842-0787-1_12_Fig8_HTML.jpg](img/A978-1-4842-0787-1_12_Fig8_HTML.jpg)

**图 12-8.** 我们 DOM 操作测试的输出

**提示**

如果您仔细查看我们测试 DOM 操作的方式，会发现我们是以文本格式处理对 DOM 所做的更改。因此，同样的函数集在此同样适用，就像它们处理本章前面讨论的常规字符串一样。

我们之前举的例子是一个非常简单的 DOM 操作，只修改了 `div` 元素内的文本。为了让您更熟悉如何编写测试用例来检查各种 DOM 操作，让我们考虑一个更复杂的例子。在这个例子中，我们将向现有 DOM 添加一个节点，然后检查该节点是否已正确添加。代码如下：

# 使用 QUnit 测试 DOM 操作

```html
<!DOCTYPE HTML>
<html>
<head>
<title>--::使用 QUnit 测试 DOM 操作::--</title>
<link rel="stylesheet" href="http://code.jquery.com/qunit/qunit-1.18.0.css" />
<script type="text/javascript" src="http://code.jquery.com/jquery-1.10.2.js" ></script>
<script type="text/javascript" src="http://code.jquery.com/qunit/qunit-1.18.0.js" ></script>
</head>
<body>
<div id="qunit"></div>
<div id="qunit-fixture">
<div id="target">此节点将在页面加载时被更改</div>
</div>
<script type="text/javascript">
function manipulateDOM(targetElement){
    var span = document.createElement('span');
    span.innerHTML = '这是插入的节点';
    $('#'+targetElement).empty().append(span)
}
QUnit.test('测试复杂的 DOM 操作', function(assert){
    manipulateDOM('target');
    assert.ok(
        ($('#target').find('span').html() ? true : false),
        '检查 DOM 操作'
    );
});
</script>
</body>
</html>
```

在这个例子中，我们修改了 `manipulateDOM` 方法以满足需求。所做的更改是创建一个新的 `span` 元素，向其中添加一些文本，然后将其追加到 `id` 属性为 `target` 的 `div` 元素中。在此过程中，我们通过调用 jQuery 的 `empty()` 方法来确保删除 `div` 元素中已有的内容，该方法会简单地删除选定元素中的所有子元素。在测试用例中，我们调用了这个 `manipulateDOM` 方法。该测试用例对 `target` 的 `div` 内部是否存在 `span` 进行了断言。如果找到，断言结果为 `true`，测试通过；如果未找到，断言结果为 `false`，测试失败。

执行测试的输出如图 12-9 所示。

![A978-1-4842-0787-1_12_Fig9_HTML.jpg](img/A978-1-4842-0787-1_12_Fig9_HTML.jpg)

**图 12-9.** 使用 QUnit 进行 DOM 操作的输出

## 重构代码

一旦学会了如何编写测试用例，就打赢了一半的仗。另一半显然更难应付。大多数 `JavaScript` 或 `jQuery` 代码都与 `HTML` 代码混杂在一起。为检查混合了 `jQuery`/`JavaScript` 和 `HTML` 的代码而编写测试用例并非易事。如果连代码中的单元都无法识别，又怎么能进行单元测试呢？但有难题，就有解决方法。

您需要以这样的方式重新组织代码：使代码中的单元部分可识别，并且您可以将时间花在为这些单元设计测试用例上。这就是代码重构的用武之地。简单来说，当您以改变代码形式但不改变其功能的方式重新组织代码时，您就在进行代码重构。代码重构需要非常小心，因为一旦您尝试改变代码形式，就存在引入副作用甚至遗漏某些功能的风险。为了能够进行重构，您需要先有测试用例；但为了有测试用例，您需要先识别代码的单元部分；而您又无法识别单元部分，因为待测试的代码与 `HTML` 代码混杂在一起。这是一个必须打破的恶性循环。

## 一个简单的重构示例

为了打破这个恶性循环，您必须再向前走一步。我们建议您将待测试的 `JavaScript` 或 `jQuery` 代码与 `HTML` 代码分离，这样当您需要测试时，就不必在测试用例中包含整个 `HTML`。让我们举一个例子，该例子恰好使用了我们之前演示如何测试 DOM 操作时所用的同一个 `HTML`。我们要重构的是操纵 DOM 的 `JavaScript` 代码，将其移到一个名为 `manipulation.js` 的单独脚本中。为了在网页中使用它，我们只需包含该 `JavaScript` 文件，函数即可使用。代码如下：

```html
<!DOCTYPE HTML>
<html>
    <head>
        <title>--::使用 QUnit 测试 DOM 操作::--</title>
        <link rel="stylesheet" href="http://code.jquery.com/qunit/qunit-1.18.0.css" />
        <script type="text/javascript" src="http://code.jquery.com/jquery-1.10.2.js" ></script>
        <script type="text/javascript" src="http://code.jquery.com/qunit/qunit-1.18.0.js" ></script>
        <script type="text/javascript" src="manipulation.js" ></script>
    </head>
    <body>
        <div id="qunit"></div>
        <div id="qunit-fixture">
            <div id="target">此节点将在页面加载时被更改</div>
        </div>
        <script type="text/javascript">
        QUnit.test('测试复杂的 DOM 操作', function(assert){
            manipulateDOM('target');
            assert.ok(
            ($('#target').find('span').html() ? true : false),
                '检查 DOM 操作'
            );
        });
        </script>
    </body>
</html>
```

这种重构的优势在于，`manipulation.js` 脚本可以包含在任何需要它的测试中。尽管这里只有一个函数 `manipulateDOM`，但在实际使用场景中，您会享受到将 `JavaScript` 移至外部文件的好处。一旦将 `JavaScript` 方法移至外部文件，您就有了可供测试考虑的代码单元部分。

**注意**

根据 `QUnit` 官方网站的说法：“在不修改其当前行为的情况下，提取代码并以不同形式呈现的过程称为重构。”

## 重构的进阶

重构的任务尚未结束。我们之前采用的示例较为简单，考虑到这一点，我们将提供一个更复杂的例子，以便你更深入地理解重构如何帮助编写单元测试用例。让我们重新审视 `Validation` 类示例，因为在我们看来，这个示例很适合诠释诸多要点。我们作为重构起点的代码如下：

# 重构 Ajax 相关代码

根据我们之前提供的示例，你可以轻松执行第一类重构。这将涉及将 JavaScript 代码包含在一个外部文件中。将 JavaScript 代码保存到外部文件`validation.js`后，HTML 文件现在如下所示：

```html
<!DOCTYPE html>
<html>
<head>
<title>:: 重构 Ajax 相关代码 ::</title>
</head>
<body>
<div>
<form id="capture-data">
<input type="text" name="name"/>
<input type="text" name="email"/>
<input type="text" name="phone"/>
<input type="submit" value="发送" />
</form>
</div>
</body>
<script type="text/javascript" src="http://code.jquery.com/jquery-1.10.2.js" ></script>
<script type="text/javascript">
$('#capture-data').submit(function (event) {
if (!event)
var event = window.event;
event.preventDefault();
try {
var validation = new Validation();
validation.check('name');
validation.check('email');
validation.check('phone');
var data = '{"name": "' + validation.name + '", "email": "' + validation.email +
'", "phone": "' + validation.phone + '"}';
$.post('/path/to/server-url',
$(this).serialize(),
function () {
alert("服务器回复'好的，伙计！'")
});
} catch (exception) {
alert('出现了一些问题，请检查浏览器控制台');
console.log(exception);
}
});
</script>
</html>
```

这次重构可能会让你想起第 9 章和第 10 章，当时你编写了一个插件。你在这里做的和当时做的事情是一样的，区别仅在于要实现的目的。以前，你的目标是编写干净的代码；现在，你的目标是通过识别代码的单元部分，学习如何使代码可测试。继续我们的讨论，包含 JavaScript 代码的`validation.js`文件如下所示：

```javascript
function Validation() {
this.name = !$('input[name="name"]').val() ? '' : $('input[name="name"]').val();
this.email = !$('input[name="email"]').val() ? '': $('input[name="email"]').val();
this.phone = !$('input[name="phone"]').val() ? '': $('input[name="phone"]').val();
}
Validation.prototype.check = function (what) {
switch (what) {
case 'name':
var validName = /^(a-z?(\ )?){3,}$/i;
if (this.name.length > 0 && validName.test(this.name) === false) {
throw "名字中包含无效字符";
}
break;
case 'email':
var validEmail = /^([a-z0-9]\.?\_?)+\@[a-z0-9]+\.?[a-z]{2,3}\.?[a-z]{2,3}$/i;
if (this.email.length > 0 && validEmail.test(this.email) === false) {
throw "邮箱格式不正确。";
}
break;
case 'phone':
var validPhone = /^\+?[0-9]{6,15}$/i;
if (this.phone.length > 0 && validPhone.test(this.phone) === false) {
throw "电话号码需要修正";
}
break;
}
}
```

### 为重构后的代码编写另一个测试用例

现在，如果你想编写更多测试用例，由于你已经将 JavaScript 代码与 HTML 页面分离，你只需在测试运行器文件中添加更多代码即可。包含另一个测试用例的代码（你编写的另一个测试用例用于检查姓名功能是否有效）如下所示：

```html
<!DOCTYPE html>
<html>
<head>
<title>:: 重构 Ajax 相关代码 ::</title>
</head>
<body>
<div>
<form id="capture-data">
<input type="text" name="name"/>
<input type="text" name="email"/>
<input type="text" name="phone"/>
<input type="submit" value="发送" />
</form>
</div>
</body>
<script type="text/javascript" src="http://code.jquery.com/jquery-1.10.2.js" ></script>
<script type="text/javascript">
$('#capture-data').submit(function (event) {
if (!event)
var event = window.event;
event.preventDefault();
try {
var validation = new Validation();
validation.check('name');
validation.check('email');
validation.check('phone');
var data = '{"name": "' + validation.name + '", "email": "' + validation.email
+ '", "phone": "' + validation.phone + '"}';
$.post('url',
$(this).serialize(),
function () {
alert("服务器回复'好的，伙计！'")
});
} catch (exception) {
alert('出现了一些问题，请检查浏览器控制台');
console.log(exception);
}
});
function Validation() {
this.name = !$('input[name="name"]').val() ? '' : $('input[name="name"]').val();
this.email = !$('input[name="email"]').val() ? '': $('input[name="email"]').val();
this.phone = !$('input[name="phone"]').val() ? '': $('input[name="phone"]').val();
}
Validation.prototype.check = function (what) {
switch (what) {
case 'name':
var validName = /^(a-z?(\ )?){3,}$/i;
if (this.name.length > 0 && validName.test(this.name) === false) {
throw "名字中包含无效字符";
}
break;
case 'email':
var validEmail =
/^([a-z0-9]\.?\_?)+\@[a-z0-9]+\.?[a-z]{2,3}\.?[a-z]{2,3}$/i;
if (this.email.length > 0 && validEmail.test(this.email) === false) {
throw "邮箱格式不正确。";
}
break;
case 'phone':
var validPhone = /^\+?[0-9]{6,15}$/i;
if (this.phone.length > 0 && validPhone.test(this.phone) === false) {
throw "电话号码需要修正";
}
break;
}
}
</script>
</html>
```

## 总结

至此，本章与全书已接近尾声。在本章中，你了解了测试对于确保软件质量的重要性。你学习了单元测试，并明白了单元在测试中指的是什么。本章还介绍了`QUnit`——一个用 JavaScript 编写的框架，它旨在为所编写的代码自动化执行单元测试，这些代码不仅限于 jQuery，也包括通用的 JavaScript 代码。在学习如何编写测试用例的过程中，你还学会了如何重构部分代码，使其具备可测试性。

## 索引

### A

#### 手风琴效果
`accordion()` 方法创建定制 `.slideUp()` 和 `.slideDown()` 方法实现 UI 网站窗口探索

#### `after()` 方法

#### Ajax
定义 功能 HTML/CSS 组合 JavaScript JSON 参见 (JavaScript 对象表示法 (JSON)) 主方法——`ajax()` Netscape 技术 基于网络的应用程序

#### `angular.module()` 函数

#### 动画
`animate()` 方法 回调方法 fast `getCurrentPosition()` 方法 `key:value` 格式 linear easing slow 速度属性 swing 工程方面 `fadeIn()` 方法 `fadeOut()` 方法 `fadeToggle()` 方法 `fadeTo()` 方法 `fx` 对象 `getElement()` 方法 `hide()` 方法

#### 图片滑块
`checkAndSetLast()` 方法 代码审查者 `getDistance()` 方法 `getElement()` 方法 `go()` 方法 HTML 代码 jQuery 代码 `prepareRandomMovement()` 方法 `replaceClass()` 方法 需求

#### `interval` 属性

#### JavaScript 代码
灯箱创建 CSS 代码 HTML 代码 jQuery 代码 `setInterval` 方法 `setTimeout` 方法 `show()` 方法 `slideDown()` 方法 `slideToggle()` 方法 `slideUp()` 方法 `toggle()` 方法 回调操作 `div` 元素 HTML 代码 speed 参数 `swing`/`linear` 方法 关闭 补间算法

#### 匿名函数
JavaScript 预加载图片 `.appendChild()` 函数

#### 属性选择器
CSS 选择器 jQuery 选择器

#### `attr()` 方法

### B

#### 美化与丑化

#### `.before()` 方法

### C

#### 缓存选择器

#### 代码清理
HTML jQuery 代码含义 输出结果

#### 回调方法

#### 可链式调用性

#### 链式调用

#### `children()` 方法

#### 类选择器
CSS 选择器 jQuery 选择器

#### `clone()` 方法

#### `closest()` 方法

#### 代码清理

#### 代码清理

#### 压缩 vs. 缩减

#### 内容分发网络 (CDN)

#### 内容
`.html()` 方法 `.position()` 方法 `.text()` 方法

#### CSS 方法
`.css()` 函数 多个函数 获取属性 设置属性 表格表示

#### CSS 选择器
属性选择器 类选择器 元素 ID 选择器 jQuery 选择器 伪类选择器 基于关系的选择器 类型选择器 通用选择器

#### 幕布开启效果

#### 定制化

### D

#### `.detach()` 方法

#### 困境

#### 尺寸
`height()` 方法 `innerWidth()` 和 `innerHeight()` 方法 方法 `.outerWidth()` 和 `.outerHeight()` 方法 `width()` 方法

#### 分发。参见 缩减

#### `document.createElement()` 函数

#### 文档对象模型 (DOM)
另见 遍历方法 缓存选择器 链式调用 CSS 选择器 jQuery 过滤 (参见 过滤) jQuery 选择器 概述

#### 文档就绪事件

#### DOM 元素
`.append()` 与 `.appendTo()` `.before()` 和 `.after()` 创建和插入元素 HTML 代码 插入元素 移除和克隆

#### DOM 操作。另见 CSS 方法
内容 尺寸 编辑属性 元素 (参见 DOM 元素)

### E

#### `each()` 方法

#### `.empty()` 方法

#### `.eq()` 方法

#### `eval()` 方法

#### `Event()` 方法
构建事件 `currentTarget` 和 `relatedTarget` 事件冒泡 `event.which` 属性 jQuery 简写方法 方法和属性 `mouseover` 和 `mouseout` `nodeName` 属性 类型 解除事件绑定 W3C 模型

#### 事件冒泡模型

#### 事件捕获模型

#### 事件处理器

#### 事件监听器与事件处理器
`change` 事件 `click` 事件 `createElement` 方法 `keypress` 和 `keyup` 事件 `mousemove` 方法 `mouseover` 事件 `removeEventListener()` 方法 `window` 加载事件

#### 事件传播与冒泡

#### 事件。另见 真实世界事件与用户交互

你已经走了很长一段路，现在能够测试我们使用 jQuery 编写的代码了。我们始终相信，更多的实践能带来更高的专业技能，因此，我们鼓励你寻找更多此类示例，并尝试编写越来越多的测试用例，这样你才能编写出更高质量的代码。

```html
<!DOCTYPE HTML>
<html>
    <head>
        <link rel="stylesheet" href="http://code.jquery.com/qunit/qunit-1.18.0.css" />
        <script type="text/javascript" src="http://code.jquery.com/jquery-1.10.2.js" ></script>
        <script type="text/javascript" src="http://code.jquery.com/qunit/qunit-1.18.0.js" ></script>
        <script type="text/javascript" src="validation.js" ></script>
        <script type="text/javascript" >
        QUnit.test("检查有效姓名", function(assert){
            var validate = new Validation();
            validate.name = 'Practical jQuery ED1';
            assert.throws(
                function () {
                validate.check('name');
                },
                /名字中包含无效字符/,
                "输入字符串不正确"
            );
        });
        QUnit.test("检查有效电话", function(assert){
            var validate = new Validation();
            validate.phone = 'test123';
            assert.throws(
                function(){
                    validate.check('phone');
                },
                /电话号码需要修正/,
                "输入的电话号码不正确"
            );
        });
        </script>
    </head>
    <body>
        <div id="qunit"></div>
        <div id="qunit-fixture"></div>
    </body>
</html>
```

## 事件

浏览器 `click` 事件 输入元素 `change` 事件 `keypress` 事件 `mousemove` 事件 `mouseout` 事件 `mouseover` 事件 就绪状态 `window` 加载事件 回调方法 捕获与冒泡 DOM 元素 事件处理器 事件监听器与事件处理器 jQuery 库 阻止默认 传播 W3C 事件模型 网页交互

### `event.stopPropagation()` 方法

## F

### `fadeIn()` 方法

### `fadeTo()` 方法

### `fadeToggle()` 方法

### `filter()` 方法

### 过滤

`.eq()` 方法 `.first()` 方法 `.has()` 方法 `.is()` 方法 `.filter()` 方法 `.last()` 方法 方法 `.not()` 方法

### `find()` 方法

### `.first()` 方法

### 表单验证

HTML 数据 jQuery 定制化 插件

## G

### `get()` 方法

### GitHub 仓库

### Google 代码托管服务

### 陷阱，事件处理

动态元素 jQuery 动画积累 库方法

### `gt()` 选择器

## H

### `.has()` 方法

### `has()` 选择器

### `height()` 方法

### `hide()` 函数

### `.html()` 方法

## I

### ID 选择器

CSS 选择器 jQuery 选择器

### 图片滑块

`checkAndSetLast()` 方法 代码审查者 `getDistance()` 方法 `getElement()` 方法 `go()` 方法 HTML 代码 jQuery 代码 `prepareRandomMovement()` 方法 `replaceClass()` 方法 需求

### `innerWidth()` 和 `innerHeight()` 方法

### 集成插件。另见 插件

代码清理 困境 元素 外部脚本标签 查找并下载插件代码 脚本标签 结构

### `is()` 方法

## J, K

### JavaScript

AngularJS Bootstrap 优势 按钮和图标，添加 定义 网格系统 导航栏 挑战 文档对象 全局变量 `window` 对象

### `document` 对象

`document.createElement()` 方法 `document.getElementById()` 方法 `document.getElementsByClassName()` 方法 `document.getElementsByName()` 方法 `document.getElementsByTagName()` 方法 `document.write()` 方法 树形表示

### `history` 对象

`back()` 方法 `forward()` 方法 `go()` 方法

### `location` 对象

`assign()` 方法 `hostname` 属性 `href` 属性 `pathname` 属性 `reload()` 方法 `replace()` 方法

### `navigator` 对象

概述

### `screen` 对象

`screen.availHeight` 属性 `screen.availWidth` 属性 `screen.height` 属性 `screen.width` 属性

### Web 浏览器

### `window` 对象

`alert()` 方法 `clearInterval()` 方法 `clearTimeout()` 方法 `focus()` 方法 `innerHeight` 属性 `innerWidth` 属性 `outerHeight` 属性 `outerWidth` 属性 `setInterval()` 方法 `setTimeout()` 方法

### JavaScript。参见 匿名函数

### JavaScript 对象表示法 (JSON)

标准 特性 `parseJSON()` 方法 解析 `preventDefault()` 方法 基于文本的数据交换 使用

## jQuery

`animate` 方法 匿名函数 CDN 颜色选择器 CSS 处理 文档对象模型 文档就绪事件 `each()` 方法 基础 GitHub 内部队列处理器 直观的函数调用 最小化和易于编码 `noConflict()` 方法 官方网站 预加载图片 问题陈述 可读/干净代码 选择器 `slideToggle()` 方法 语法 UI 手风琴

### jQuery Mobile

Ajax 导航系统 弹出框 RWD

### jQuery 注册表

### jQuery 选择器

属性选择器 类选择器 CSS 选择器 ID 选择器 伪类 类型选择器 通用选择器

### jQuery UI

自动补全 日期选择器 可拖拽功能 放置功能 主题引擎

## L

### `last()` 方法

### 库方法

### `.live()` 方法

### LiveScript。参见 Netscape

### `load()` 方法

## M

### 方法链式调用。参见 缓存选择器

### 缩减

美化 代码创建 与压缩的区别 丑化代码

### 主方法——`ajax()`

### Mozilla 开发者网络 (MDN)

## N

### Netscape

### `next()` 方法

### `noConflict()` 方法

### 包管理器 (NPM)

### `.not()` 方法

## O

### 官方网站

### `outerWidth()` 和 `.outerHeight()` 方法

## P

### `parent()` 方法

### `parents()` 方法

### `parentsUntil()` 方法

### `parse()` 方法

### `parseJSON()` 方法

### 解析 JSON

`eval()` 方法 库方法 选项 `parse()` 方法

### 插件

手风琴 CSS 代码 默认值/传递参数 `extend()` 方法 HTML 代码 实际应用，聚焦的业务需求 代码模块化 定制化 定义 分发 易用性

### 表单验证

检测方法 代码实现 功能 HTML 表单 JavaScript 方法 `preventDefault` 方法 `serialize` 方法

### `noConflict()` 方法

参数 私有变量 公开变量 仓库 验证 编写指南

### 可链式调用性

jQuery 对象 修改对象 需求 可重用性

### `.position()` 方法

### `post()` 方法

### 预加载图片

### `preventDefault()` 方法

### `prev()` 方法

### 传播

### `.prop()` 方法

### 伪类选择器

CSS 选择器 jQuery 选择器

## Q

### `queue()` 方法

### QUnit

断言方法 `check` 方法 `deepEqual()` 方法 DOM 操作 `div` 元素 jQuery `empty()` 方法 节点，现有 DOM 测试用例，测试 `equal()` 断言方法 JavaScript 框架 方法 `notEqual()` 断言方法 `notOk()` 断言方法 概述 重构代码 DOM 操作测试用例 验证类 `returnValue()` 方法 `strictEqual()` 断言方法 样式化结果 语法 三个参数 `throws()` 方法 单元测试 `carryOut()` 方法 `check` 方法 `check()` 方法 `do()` 方法 验证类 验证类

## R

### 可读性

### 真实世界事件

事件传播与冒泡 陷阱 jQuery UI 手风琴 `queue()` 方法 队列 验证表单元素

### 基于关系的选择器

### `.remove()` 方法

### 仓库

GitHub Google 代码托管服务 jQuery 注册表 NPM 开源软件包 原则

### 响应式网页设计 (RWD)

## S

### 脚本标签

### 选择器

缓存 CSS 元素 元素 事实 文件 ID 属性 jQuery 查询 快速 重复事件 通用选择器 使用 `*` 通配符

### `siblings()` 方法

### `slideDown()` 方法

### `slideToggle()` 方法

### `slideUp()` 方法

### `.stop()` 方法

## T

### 标签

### `.text()` 方法

### `toggle()` 方法

回调操作 `div` 元素 HTML 代码 speed 参数 `swing` / `linear` 方法

### 遍历方法

### 树遍历

#### 类型选择器

CSS 选择器 jQuery 选择器

### 丑化与美化

### 单元测试

`carryOut()` 方法 `check()` 方法 `do()` 方法 验证类

### 通用选择器

CSS 选择器 jQuery 选择器

### 验证插件

### W3C 事件模型

#### 基于网络的应用程序

### `width()` 方法

### 窗口加载事件