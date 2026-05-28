# 使用 eval() 方法进行解析

还有第三种可用于解析 JSON 输入的方法——`eval()` 方法。使用 `eval()` 方法，您可以很好地解析 JSON 字符串，但在所有（JSON）输入来自不受信任来源的用例中，这被认为是有风险的。如果您问为什么会这样，我们会说 JavaScript 库中的 `eval()` 方法是一种用于评估并执行某些有效 JavaScript 表达式的方法。因此，如果 JSON 输入以某种方式包含恶意代码（例如，包含数据库删除语句的字符串），`eval()` 也可以执行它。结果您可以很容易想象到。

现在我们为您提供一个使用 `eval()` 方法评估 JSON（更确切地说，是解析 JSON）的示例。

```javascript
var json = '{"bookName": "Practical jQuery","authors": "Ankur & Mukund","pertainsTo": "Web Development"}';
eval("var result = "+json);
alert(result.bookName);
alert(result.authors);
alert(result.pertainsTo);
```

我们在这里所做的是让 JavaScript 为我们评估一个字符串。我们与 JavaScript 解释器玩的一个小把戏是让它认为输入只是一个字符串。但因为 `eval()` 方法会评估并执行您传递给它的任何内容，它会将该字符串评估为一个有效的赋值语句，然后执行该语句，从而得到一个名为 `result` 的对象。我们更进一步地使用这个对象来执行我们的任务——成功获取 JSON 字符串中包含的信息。

## 警告

如果您仔细检查，使用 `eval()` 可能存在严重的安全问题。我们可以轻松地让 `eval()` 方法告诉 JavaScript 引擎生成一个赋值语句。考虑到这种可能性，我们警告您要极其谨慎地使用 `eval()`，因为有很多人以破坏他人的工作为乐。因此，万一有这样一个人访问了您的网站，而您在其中使用了 `eval()` 来执行某些任务（无论是解析 JSON 还是其他任何事情），这可能会对您的网站造成极其糟糕的后果。