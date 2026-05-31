# 2. jQuery 入门

在上一章中，我们讨论了 jQuery 的演变，并试图展示“为什么要使用 jQuery？”这个问题的答案。既然你已经准备好更进一步，那么是时候设置开发环境了。在本章中，你将通过了解其工作原理来熟悉 jQuery 的基础知识。到本章结束时，你将熟悉以下主题：

- 文档对象模型在 Web 开发中的普遍性
- 下载和设置 jQuery
- jQuery 基础知识
- 使用 jQuery

## 文档对象模型（DOM）

我们特意使用了普遍性这个词来描述 DOM，因为它在 Web 编程中无处不在。使用 jQuery 编程最突出的一个方面是，在使用 jQuery 编写的编程问题中，大量使用 DOM 操作。因此，我们也可以将 jQuery 称为一个 DOM 操作库。术语 DOM 代表“文档对象模型”，它定义了一个标准，用于访问和操作你（Web 开发者）学习编写的 HTML、XTML 或 XML。

根据 W3C 的说法，文档对象模型是一个平台和语言中立的接口，它允许程序和脚本动态地访问和更新文档的内容、结构和样式。每个文档的节点都以树形结构组织，因此被称为 DOM 树（见图 2-1）。jQuery 附带了一堆与 DOM 相关的方法，这使得操作元素和属性变得容易。然而，在我们深入研究 jQuery 方法之前，让我们花一分钟了解 DOM 树。

![A978-1-4842-0787-1_2_Fig1_HTML.gif](img/A978-1-4842-0787-1_2_Fig1_HTML.gif)

**图 2-1.** DOM 树

`html`是任何 DOM 树的根元素。它有两个节点：一个是`head`，另一个是`body`。此外，元素`ul`有三个`li`子节点，用于导航。以下代码显示了一个实际 HTML 页面中的示例片段，该页面使用了这些树元素。

```
<html>
<head>
    <title> :: 欢迎 ::</title>
</head>
<body>
<ul class="right">
    <li class="has-dropdown"><a href="#">关于</a>
        <ul class="dropdown">
            <li><a href="#">关于我</a></li>
        </ul>
    </li>
    <li class="has-dropdown">
        <a href="#">UI 技术</a>
        <ul class="dropdown">
            <li><a href="#">CSS</a></li>
        </ul>
    </li>
    <li><a href="#">联系方式</a></li>
</ul>
</body>
</html>
```



