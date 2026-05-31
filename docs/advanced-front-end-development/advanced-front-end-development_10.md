# 渲染元素

在 React 中，渲染元素是定义屏幕上应显示内容的过程。元素是 React 用户界面的最小构建块，类似于传统 `HTML` `DOM` 中的 `DOM` 节点。这些元素描述了在任何时间点你希望在屏幕上看到的内容，而 React 确保实际的 `DOM` 反映这些描述。渲染是 React 声明式编程范式的核心，它使你能够专注于描述 `UI`，而无需担心如何操作 `DOM`。

要渲染元素，React 依赖于 `ReactDOM.render` 方法。此方法接受两个参数：要渲染的元素以及应显示该元素的 `DOM` 容器。让我们通过实践示例来探讨渲染。

## 渲染单个元素

渲染单个元素很简单。考虑清单 4-8 中的示例，我们在屏幕上渲染一条简单的“Hello, React!”消息。

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
const element = Hello, React!;
ReactDOM.render(element, document.getElementById('root'));
清单 4-8
渲染一个元素
```

在此示例中，常量 `element` 保存了一个 React 元素的 `JSX` 表示。`ReactDOM.render` 方法将此元素插入到 `ID` 为 `root` 的 `DOM` 容器中。如果你检查浏览器，你会发现渲染后的输出如下所示：

```html
Hello, React!
```

在这里，React 有效地将你的 `JSX` 转换为实际的 `DOM` 节点，并相应地更新浏览器显示。

## 渲染多个元素

要渲染多个元素，它们必须被包裹在一个单一的根元素中。这是因为 React 强制 `JSX` 使用单一根元素，以保持清晰且可预测的结构。你可以使用 `<div>` 作为包装器，或者为了更清晰的代码，使用 React 片段（`<>` `</>`）来避免向 `DOM` 添加不必要的元素。以下示例展示了如何渲染多个元素，如清单 4-9 所示。

```javascript
const element = (

Hello, React!
Welcome to learning JSX!

);
ReactDOM.render(element, document.getElementById('root'));
清单 4-9
渲染多个元素
```

在此示例中，`<h1>` 和 `<p>` 元素被包裹在一个片段内，确保了它们共享一个单一的根。React 将这些元素渲染到指定的 `DOM` 容器中。生成的 `DOM` 结构如清单 4-10 所示。

```html
Hello, React!
Welcome to learning JSX!

清单 4-10
渲染多个元素的 DOM 可视化
```

这种方法有助于保持你的 `DOM` 整洁，并避免不必要的包装器，这在处理大型嵌套组件时特别有用。

## React 的高效渲染

React 的一个突出特性是其高效渲染更改的能力。与传统 `DOM` 操作（可能会替换或重新渲染整个 `DOM` 部分）不同，React 将虚拟 `DOM` 的当前状态与其先前状态进行比较。它识别出 `DOM` 中已更改的部分，并仅更新这些部分。这个过程称为**协调**，它确保 React 应用程序不仅速度快，而且响应性高。

例如，如果你更新了特定元素的内容，React 将仅更新该特定的 `DOM` 节点，而不会重新渲染整个页面。这种选择性更新机制是 React 被认为比传统 `DOM` 操作库性能更高的一个关键原因。

> **注意**  
React 只重新渲染 `DOM` 中已更改的部分，使其比传统 `DOM` 操作更高效。

