# 不使用库方法进行解析

让我们来看一个 JSON 对象示例（复用我们之前提到的 JSON 示例）。

```
{
    'bookName': 'Practical jQuery',
    'authors': 'Ankur & Mukund',
    'pertainsTo': 'Web Development'
}
```

要使用此 JSON 对象的各个元素，只需记住在某些面向对象语言中访问对象成员的方法即可。示例代码如下：

```
var json = {
    'bookName': 'Practical jQuery',
    'authors': 'Ankur & Mukund',
    'pertainsTo': 'Web Development'
};
alert(json.bookName);
alert(json.authors);
alert(json.pertainsTo);
```

现在我们已经提供了一个示例来帮助您熟悉 JSON，我们鼓励您尝试更多的组合，而不是像我们在演示中使用的简单 `alert`，例如用数据填充 HTML 表格、将字符串转换为句子大小写，甚至计算每个字符串的长度等等。

接下来，我们将向您展示 JavaScript 库提供了用于这些目的的方法。我们首先讨论 `parse()` 方法，然后讨论 `eval()` 方法。

