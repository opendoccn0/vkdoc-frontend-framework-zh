# 排版后的内容

`const book = { bookname: "Just React", publisher: "Apress", year: 2022}; console.log(\`The book ${book.bookname}, is published in ${book.year} \`);`

请看下方示例，我们在模板字面量内部调用了一个函数：

```
function multiply(a, b)
{
  return a*b;
}
```

`console.log(\`If you multiply 5 with 6, you get ${multiply(5,6)} \`);`

我们在 [`jsfiddle.net`](https://jsfiddle.net) 中执行它并查看结果。请参考图 2-13。

***图 2-13.** 模板字面量（步骤：1，将代码复制到 JS 框中；2，运行代码；3，查看控制台日志）*

在构建 React 项目时，模板字面量是一项非常有用的功能。

