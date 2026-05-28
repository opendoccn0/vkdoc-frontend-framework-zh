# 使用 `parse()` 方法进行解析

您可以使用 `parse()` 方法来实现与前面示例相同的结果。实际上有两种用法：一种使用单个参数，另一种使用两个参数。我们将从单个参数开始展示每种用法。关于参数，您只需要记住（在我们提到的两种情况下），`parse()` 方法接收一个 JSON 字符串。

以下是单个参数用法的示例：

```
var json = '{"bookName": "Practical jQuery","authors": "Ankur & Mukund","pertainsTo": "Web Development"}';
var result = JSON.parse(json);
alert(result.bookName);
alert(result.authors);
alert(result.pertainsTo);
```

接下来介绍 `parse()` 方法的另一种用法，您将使用一个文档中称为 `reviver` 函数的函数，我们将在下一个代码示例中演示它。我们在此用法中试图说明的是，使用 `reviver` 方法，您可以遍历作为第一个参数传递给 `parse()` 的 JSON 字符串中的每一个键值对。请看代码示例。

```
var json = '{"bookName": "Practical jQuery","authors": "Ankur & Mukund","pertainsTo": "Web Development"}';
var result = JSON.parse(json, function(key, value){
    if(typeof value === 'string')
        alert(JSON.stringify(key)+" : "+JSON.stringify(value));
});
```

因此，在我们提出的代码用法中，我们诚挚地尝试在屏幕上弹出一个包含键值对的提示消息，前提是该值的类型是字符串。我们使用这种比较只是为了进行简单的演示。我们再次鼓励您尝试更多的编程排列和组合。