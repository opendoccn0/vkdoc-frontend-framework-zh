# 每个节点代表一个 HTML 元素。例如，参考图 1-1 查看清单 1-1 的 DOM 树结构。

***图 1-1.** DOM 树*

## 第 1 章 是时候了解 React 了

接下来，浏览器会确定哪些样式需要应用于元素，并创建另一棵树，称为 CSS 对象模型（`CSSOM`）树。然后，它将`DOM`和`CSSOM`树合并以生成渲染树。`DOM`树和渲染树的区别在于，渲染树了解样式信息。与`DOM`树相比，渲染树拥有样式信息。

之后，浏览器会计算渲染树中每个节点的宽度、高度、位置、大小和坐标。最后，它将元素绘制到屏幕上。这使我们能够查看屏幕上的内容。

接下来，让我们看看如何使用 JavaScript 向这个我们创建的 HTML 文件中添加一个额外的元素。修改清单 1-1，在`div`元素下方添加一个`script`标签。参考清单 1-2。

***清单 1-2.*** 包含 JavaScript 的 HTML

```html
<!DOCTYPE html>
<html>
<head>
  <title> 我的第一个 HTML 页面 </title>
</head>
<body>
  <div id="app">
    <p id="p1" style="color:red">Just React</p>
    <p id="p2" style="color:green">2022</p>
    <button onClick="changeContent()">更改内容</button>
  </div>
  <script>
    function changeContent() {
      const p1 = document.getElementById('p1');
      p1.textContent = '欢迎来到 Web';
      const p2 = document.getElementById('p2');
      p2.textContent = '1991';
    }
  </script>
</body>
</html>
```

## 第 1 章 是时候了解 React 了

在 HTML 文件中，我们可以使用`script`标签添加对 JS 代码的引用。如果你刷新浏览器屏幕并点击按钮，你会看到内容已更改为`欢迎来到 Web`和`1991`。这里到底发生了什么？当浏览器引擎解释 HTML 文件时，它也注意到了`script`标签并执行了它。

在`script`标签内，我们定义了一个名为`changeContent`的函数。函数是执行特定任务的一组代码。该函数在按钮点击时被调用。我们为按钮元素添加了一个`onClick`属性。`onClick`是一个 JavaScript 事件。我们将在下一章更详细地探讨事件，但现在只需了解，当我们向按钮添加`onClick="changeContent()"`时，当按钮被点击时`changeContent`函数就会执行。在这个函数中，我们访问了两个`p`元素并更改了它们的内容。因此，内容被改变了。这里的 JavaScript 通过访问`p`元素并更改其内容来操作`DOM`树。当`DOM`树的部分内容发生变化时，浏览器会重新计算 CSS，重新验证渲染树的部分内容，进行回流（重新进行布局），然后重绘屏幕。在这个函数中，我们对`DOM`树进行了两次更改，以更新每个`p`元素的内容。

在浏览器屏幕上，按键盘上的`F12`键打开开发者工具。你可以在"元素"选项卡下看到 HTML。参考图 1-2。

![](img/index-19_1.png)

## 第 1 章 是时候了解 React 了

***图 1-2.** HTML 和 JavaScript*

本节旨在向你展示 HTML 和 JavaScript 如何在网页上协同工作，以及 JS 如何操作 DOM。在下一节中，我们将了解纯 JavaScript 与 React 的对比。

## 第 1 章 是时候了解 React 了

## React 与 JavaScript 的响应方式对比

在本节中，我们将比较纯 JavaScript（原生 JS）和 React 的工作方式以及它们的主要区别。

如果你查看清单 1-2，我们使用以下代码来访问`p`元素：`const p1 = document.getElementById('p1');`

这里的`document`代表`DOM`树的根节点。`getElementById`搜索`DOM`树并返回`id`属性与指定字符串匹配的`p`元素。因此，我们将第一个`p`元素对象赋值给了变量`p1`。在下一行，我们更新了它的内容：

`p1.textContent = '欢迎来到 Web';`

同样，我们也更新了下一个`p`元素的内容：

`const p2 = document.getElementById('p2');`
`p2.textContent = '1991';`

所以每次脚本都会遍历`DOM`树来查找特定的节点并更新对应的`p`元素。更新后，浏览器执行回流并重绘已更新的部分，如上一节所述。每次更新 DOM，这个过程都会重复。对于具有庞大 DOM 树和更多 DOM 更新的大型应用程序，这可能会对性能产生负面影响。

React 使用一种称为虚拟 DOM 的概念，其工作方式略有不同。它在内存中创建 DOM 的两个副本。当我们更改 DOM 时，它会更改其中一个副本。然后，它将那个副本与另一个副本进行比较，以确定哪些内容发生了变化。这个过程称为差异对比（diffing）。然后 React 批量处理这些更改，并一次性将它们应用到真实的 DOM 上。这样，它最大限度地减少了回流和重绘。这就是 React 提高性能的方式。

接下来，让我们看看纯 JavaScript 和 React 中 UI 渲染过程的区别。正如我们在上一节中所看到的，我们使用 HTML 创建了初始 UI，然后浏览器将其显示出来。接着，JavaScript 被执行，浏览器用更新后的 UI 重绘了屏幕。

## 第 1 章 是时候了解 React 了

如果你查看清单 1-1，在我们添加脚本之前，我们发送给浏览器的 HTML 如下：

```html
<div id="app">
  <p>Just React</p>
</div>
```

所以我们在本地驱动文件中定义了 UI，浏览器根据这些定义构建了 UI。它就是这样以红色显示内容`Just React`的。

考虑我们将其创建为一个 React 应用。在 React 中，我们不会像使用纯 JS 那样初始定义 UI。相反，我们只定义一个没有任何内容的根元素：

```html
<div id="app"></div>
```

然后，UI 将根据我们创建的指令在浏览器中定义。这些指令在组件内部定义。UI 的每个部分都作为组件创建。我们定义的每个组件实际上都是一个 JavaScript 函数。例如，我们可以像这样在 React 中定义清单 1-1 的 UI：

```javascript
function App() {
  return (
    <>
      <p>Just React</p>
      <p>2022</p>
      <button onClick={changeContent}>更改内容</button>
    </>
  )
}
```

这个组件`App`返回 JavaScript XML（`JSX`）。`JSX`看起来像 HTML，但实际不是。你将在第[3 章](https://doi.org/10.1007/978-1-4842-8294-6_3)中详细了解`JSX`。现在只需理解，它是描述你想要创建的 UI 的一种简单方式。其语法类似于 HTML。`JSX`在内部创建 React 元素。

在浏览器中，这个被描述的组件最终会被渲染到根`div`元素上，该元素最初被加载到浏览器中。

## 第 1 章 是时候了解 React 了

这是组件当前的状态。如果我们想像清单 1-2 中使用 JS 那样更新`p`元素的内容，我们需要更新组件的状态。

让我编写完整的`App`组件定义，以使用 React 进行相同的更新。参考清单 1-3。

***清单 1-3.*** 使用 React 进行 DOM 更新

```javascript
import { useState } from "react";

function App() {
  const [statep1, setStatep1] = useState("Just React");
  const [statep2, setStatep2] = useState("2022");

  function changeContent() {
    setStatep1("欢迎来到 Web");
    setStatep2("1991");
  }

  return (
    <>
      <p>{statep1}</p>
      <p>{statep2}</p>
      <button onClick={changeContent}>更改内容</button>
    </>
  );
}

export default App;
```

**注意：** 现阶段不要担心代码。相反，只需关注我们要实现的目标。所有技术术语将在我们从第[3 章](https://doi.org/10.1007/978-1-4842-8294-6_3)开始逐步学习每个概念时得到更详细的解释。到时候代码就会变得容易理解了。

![](img/index-23_1.png)

## 第 1 章 是时候了解 React 了



