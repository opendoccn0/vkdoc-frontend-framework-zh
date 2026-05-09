# 4. JSX 与元素渲染

在 React 中，`JSX`（JavaScript XML）是一种允许我们在 JavaScript 中编写类似 HTML 代码的语法。JSX 是 React 的重要组成部分，因为它使代码更具可读性、更直观，并直接与应用的视觉结构关联。本章将涵盖 JSX 的基础知识、元素渲染方法、如何在 JSX 中使用 JavaScript 表达式创建动态内容，以及如何在 JSX 中使用属性实现动态渲染。我们还将深入探讨一些高级主题，如 React 片段、内联样式和条件渲染。

学完本章后，你将掌握如何有效使用 JSX，并根据动态数据渲染元素。

## JSX 简介

JSX 是 `JavaScript XML` 的缩写，它是一种 JavaScript 语法扩展，允许开发者在 JavaScript 文件中编写类似于 HTML 的代码。尽管与 HTML 相似，但 JSX 并非 HTML。相反，它是一种强大的抽象，将 HTML 的视觉结构与 JavaScript 的动态能力相结合。在 JSX 渲染到浏览器之前，Babel 等工具会将其编译为标准 JavaScript，使其能被浏览器的 JavaScript 引擎理解。这种转换过程弥合了开发者易于阅读的声明式语法与 JavaScript 命令式执行之间的差距。例如，请查看代码清单 4-1 中的 JSX 片段。

```
const element = <h1>你好，世界！</h1>;
代码清单 4-1
JSX 示例片段
```

这里的 `<h1>你好，世界！</h1>` 看起来像一个 HTML 元素，但实际上是 JSX。在底层，React 的编译器会将其转换为 `React.createElement` 函数调用，从而生成一个表示 DOM 节点的对象。这个过程确保了 JSX 不仅可读性强，而且性能优越，且与 React 的虚拟 DOM 兼容。

JSX 的主要优势在于，它使开发者能够以声明式方式编写 UI 代码，关注点聚焦于 **UI 应该呈现的样子**，而非实现它的具体步骤。通过将标记与 JavaScript 逻辑相结合，JSX 创造了无缝的开发体验，让你能够清晰高效地构建复杂的用户界面。



