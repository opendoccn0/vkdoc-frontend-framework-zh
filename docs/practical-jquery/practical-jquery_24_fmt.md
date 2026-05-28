# 使用 jQuery 替代 JavaScript

是的，jQuery 框架中有一个功能允许您解析 JSON 并获取对象中包含的信息。该功能以方法的形式提供给您——`parseJSON()` 方法。在借此机会解释 `parseJSON()` 的工作原理之前，我们想先提供一个示例，以便您可以再次建立联系。我们建议的代码用法是：

```javascript
var json = '{"bookName": "Practical jQuery","authors": "Ankur & Mukund","pertainsTo": "Web Development"}';
var result = $.parseJSON(json);
alert(result.bookName);
alert(result.authors);
alert(result.pertainsTo);
```

结果将与我们在解释 JSON 解析时之前提到的所有情况完全相同。屏幕上将弹出三条消息提示：书名、作者姓名以及本书涉及的技术。

由于 jQuery 是一个用 JavaScript 编写的框架，因此 `parseJSON()` 方法会使用 JavaScript 的 `parse()` 方法（您现在应该已经熟悉了）。因此，在底层，框架会检查浏览器实现的 JavaScript 中是否实现了 `parse()` 方法。如果该方法可用，框架会将传递给 `parseJSON()` 方法的 JSON 字符串传递给 `parse()` 方法进行调用。如果没有传递任何参数，则返回空值（`null`）！

## Ajax 与 JSON 使用示例

> 没有使用的艺术便无用武之地。为了能够运用某些有用的技艺，你需要学会判断何时使用它们；而要做出这种判断，你又需要先运用这些有用的技艺，从而理解何时该出手。

现在，我们准备提供一个简化的真实应用场景，将你在 jQuery 课程中学到的所有知识融合起来。

我们选择一个极其常见的问题（执行用户输入验证），并尝试使用 Ajax 和 jQuery（同时运用 JSON）来解决它。整个用例是为本次演示而虚构的，但我们保证，你一定能将这个演示与你日常 Web 开发中遇到的某些常见问题联系起来。接下来，让我们列出作为本次演示路线图的要点。

-   我们将创建一个用户输入表单。
-   该表单将收集一些基本信息，例如姓名、电子邮件地址和电话号码。
-   输入表单将应用一些验证规则，如下面的子列表所示。
    -   姓名中除句点（`.`）外，不得包含任何非字母字符。
    -   电子邮件地址必须为有效的电子邮件格式。
    -   电话号码必须为有效的电话号码格式。
-   验证操作应仅在客户端执行。
-   数据应通过 Ajax 发送到运行在某台 Web 服务器上的脚本。
-   成功或失败消息将从服务器端脚本获取，并显示在客户端。

根据这些要点，我们继续提供一个示例。假设某 HTML 页面上有如下一个输入表单：

```html
<form id="capture-data">
    <input type="text" name="name"/>
    <input type="text" name="email"/>
    <input type="text" name="phone"/>
    <input type="submit" value="发送" />
</form>
```

根据我们收到的需求，我们提出以下代码解决方案：

```javascript
$('#capture-data').submit(function (event) {
    if (!event)
        var event = window.event;
    event.preventDefault();
    try {
        var validation = new Validation();
        validation.check('name');
        validation.check('email');
        validation.check('phone');
        var data = '{"name": "' + validation.name + '", "email": "' + validation.email + '", "phone": "' + validation.phone + '"}';
        $.post('url-on-server', data, function () {
            alert("服务器说 '没问题，伙计！'")
        });
    } catch (exception) {
        alert('出现了一些问题，请检查浏览器控制台');
        console.log(exception);
    }
});

function Validation() {
    this.name = $('input[name="name"]').val();
    this.email = $('input[name="email"]').val();
    this.phone = $('input[name="phone"]').val();
}

Validation.prototype.check = function (what) {
    switch (what) {
        case 'name':
            var validName = /^(a-z?(\ )?){3,}$/i;
            if (this.name.length > 0 && validName.test(this.name) === false) {
                throw "姓名中包含非法字符";
            }
            break;
        case 'email':
            var validEmail = /^([a-z0-9]\.?\_?)+\@[a-z0-9]+\.?[a-z]{2,3}\.?[a-z]{2,3}$/i;
            if (this.email.length > 0 && validEmail.test(this.email) === false) {
                throw "电子邮件格式不正确。";
            }
            break;
        case 'phone':
            var validPhone = /^\+?[0-9]{6,15}$/i;
            if (this.phone.length > 0 && validPhone.test(this.phone) === false) {
                throw "电话号码需要修改";
            }
            break;
    }
}
```

现在进入更困难的部分——解释。我们首先解释构建此示例所用到的各个零散部分。你将在这里看到重量级的操作：jQuery 选择器、JavaScript 类、类成员、正则表达式、异常处理、事件处理、JSON、Ajax 等等。

代码首先为 DOM 中指定的表单元素分配一个事件处理程序。要执行的操作与 `submit` 事件（即点击表单中的“发送”按钮时触发的事件）绑定。因此，一旦事件发生，会检查事件对象。如果它没有作为参数传递给方法，则会从 `window` 对象中重新创建。鉴于我们提到的目的，我们的目标是让请求异步执行，因此我们必须阻止表单元素的默认操作（即通过重新加载整个页面以同步方式将数据发送到服务器）。我们通过调用 `preventDefault()` 方法（在窗口事件上下文中）来实现这一目标。顺便提一下，请回想一下你在本书前面关于此方法的内容。

我们接下来检查姓名、电子邮件地址和电话号码，以确保它们是有效的输入。我们的目标通过我们定义的 `Validation` 类来实现，我们稍后将提供其解释。一旦确定用户输入没有问题，我们就将表单数据转换为 JSON 字符串，并将其传递给 `post()` 方法。因此，该 `post()` 方法执行异步数据发送到服务器，并接收来自服务器的响应。你可以使用此响应来执行一些有用的操作。

`注意`

> 你会注意到我们没有使用任何特殊工具将现有数据转换为 JSON 字符串。这是另一个帮助你理解 JSON 只是技术重用的例子。

因此，一旦输入出现问题，就会向用户显示一条警告消息，错误信息会记录到浏览器控制台，脚本执行结束。如果输入没有问题，则不会抛出异常，数据会异步发送到服务器，并且在回调方法中执行与响应相关有用的任务。

继续我们定义的 `Validation` 类。我们认为验证逻辑应该与其他逻辑分开，这促使我们为此编写了一个 JavaScript 类。此类总共包含四个成员——三个成员变量分别代表输入表单提供的姓名、电话和电子邮件输入，第四个成员是此类的唯一成员方法。我们使用了属性选择器（我们在第 3 章中详细讨论过）来选择相应的输入。`check` 方法接受一个名称作为其唯一参数（且为必填参数），该名称代表要验证的元素。我们的代码根据此参数做出决策，并按照相应标准验证这三个输入。关于标准，请查看以下列表：

-   有效姓名：可以包含任何字母字符（大写或小写）、句点（`.`）以及中间的空格。姓名中必须至少包含三个字母字符才算有效。
-   有效电子邮件地址：包含字母数字字符、句点或下划线的组合，后跟 `@` 符号。其后应全部为字母字符，中间只允许出现句点。
-   有效电话号码：开头可以有一个可选的 `+`（加号），后跟 6 到 15 位数字。

我们使用了正则表达式。对于那些看到正则表达式就畏缩不前的人，我们想宽慰你：承认吧，大多数开发者看到正则表达式时都会感到同样程度的惶恐。所以，我们能做的就是鼓励你更频繁地练习使用正则表达式。为此，以下几点或许能促使你使用正则表达式。字符串搜索可能极其复杂。如果使用字符串来搜索，你可能不得不指定多个字符串来进行匹配。但如果你求助于正则表达式进行相同的搜索，你最终可能会简化代码，因为你可以减少需要指定的字符串数量。因此，重新审视我们提供的示例中的正则表达式部分：如果你必须指定所有有效的电子邮件，你最终会得到一个庞大的列表。相反，你使用了一个模式，你的代码更简洁、更短，而且最重要的是，它有效！

## 注意

我们应该声明，我们的代码并非生产级代码。我们的意图仅仅是演示事物的工作原理。因此，我们的代码可能不是最佳的，因为最好的程序员可能是你，而不是我们。尽管如此，我们鼓励你继续使用我们建议的代码，并对其进行优化，将其转换为更好、更有用的代码。

## 总结

至此，我们结束了一个主题，该主题虽简洁，但对 Web 开发而言却极为有用。我们希望你觉得本章包含的信息很有趣，并且你将受益于在日常 Web 开发中运用 Ajax。总结本章，你学习了什么是 Ajax，以及促使人们思考 Ajax 的背景。我们还介绍了 JSON 及其在客户端和服务器之间传输数据时提供的实用性。最后，我们粗略了解了 Ajax 在实际使用中的样子。在下一章中，在学习如何编写插件后，你将发现插件的实用性。我们将从本章结束的地方继续，教你创建与本章概述的相同任务相关的插件。