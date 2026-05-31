# 渲染属性 (Render Props)

渲染属性是一种设计模式，允许组件通过使用一个作为属性传递的函数来共享逻辑。与依赖 HOC 那样的包装组件不同，渲染属性为开发者提供了灵活性，可以根据其逻辑或状态定义组件应如何渲染。这种模式促进了可复用性，并简化了组件间状态或逻辑的共享。

实现渲染属性模式的组件通常接受一个 `函数作为属性或子组件`。这个函数负责根据组件管理的数据，渲染所需的输出。代码清单 19-2 演示了如何有效地使用渲染属性模式。

```  
import React, { useState, useEffect } from "react";
const MouseTracker = ({ children }) => {
const [position, setPosition] = useState({ x: 0, y: 0 });
useEffect(() => {
const handleMouseMove = (e) => {
setPosition({ x: e.clientX, y: e.clientY });
};
window.addEventListener("mousemove", handleMouseMove);
return () => window.removeEventListener("mousemove", handleMouseMove);
}, []);
return children(position); // 使用 `children` 替代 `render`
};
const App = () => {
return (
<MouseTracker>
{(position) => <div>鼠标位置: {position.x}, {position.y}</div>}
</MouseTracker>
);
}
export default App;
代码清单 19-2
使用渲染属性的鼠标追踪器
```

![](img/637644_1_En_19_Fig2_HTML.jpg)

文本显示 "鼠标位置: 343, 490"，指示屏幕上鼠标光标当前坐标。

图 19-2

渲染属性示例

在这个示例中，`MouseTracker` 组件使用 `useState` 钩子来追踪鼠标位置，每当鼠标移动时，使用 `useEffect` 钩子来管理事件监听器并更新该位置。`MouseTracker` 组件并未直接渲染其输出，而是将渲染职责委托给了作为子组件传递的函数，如图 19-2 所示。这使得组件既灵活又可复用，因为父组件可以定义鼠标位置应如何显示。

## 渲染属性与 HOC 的比较

渲染属性提供了一种比 HOC 更明确、更灵活的替代方案。渲染属性允许逻辑直接在组件结构内部共享，而不是包装组件，使其更容易理解和控制。然而，它们有时也会导致代码冗长或嵌套过深，尤其是在组合多个渲染属性组件时。例如，将此模式与代码清单 19-1 和 19-2 中的 HOC 方法进行比较。渲染属性消除了对包装器的需求，提供了对渲染的更多控制，但代价是可能产生更冗长的 JSX。



## 复合组件

复合组件是 React 中的一种设计模式，它允许多个相关组件协同工作，从而创建灵活且可复用的 API。复合组件并非在父组件与子组件之间硬编码关系，而是通过 React 的 `children` 属性或 Context API 进行隐式通信。这种模式特别适合构建复杂的交互式用户界面（如标签页、下拉菜单或表单向导），同时保持代码的简洁和声明性。以下示例展示了使用复合组件模式实现的父子关系。具体实现详见清单 19-3。

```javascript
import React, { useState } from "react";
// 父组件
const Parent = ({ children }) => {
const [value, setValue] = useState("默认值");
return (

父组件
{React.Children.map(children, (child) =>
React.cloneElement(child, { value, setValue }) // 自动传递属性
)}

);
}
// 子组件
const Child = ({ value, setValue }) => {
return (

子组件接收到的内容: {value}
 setValue("从子组件更新")}>更新父组件值

);
}
const App = () => {
return (

);
}
export default App;
清单 19-3
父子复合组件示例
```

![显示“父组件”的界面，其中包含一条消息“子组件接收到的内容: 从子组件更新。”下方是一个带有“更新父组件值”标签的绿色按钮。](img/637644_1_En_19_Fig3_HTML.jpg)

图 19-3: 复合组件示例

在此示例中，`Parent` 组件维护状态（`value`），并使用 `React.cloneElement` 将其提供给每个 `Child` 组件。每个 `Child` 组件接收当前值和一个用于更新该值的函数，从而确保所有子组件保持同步。当点击某个 `Child` 组件的按钮时，它会更新 `Parent` 中的 `value`，导致所有 `Child` 组件使用更新后的状态重新渲染，如图 19-3 所示。这种方法使得在 `Parent` 及其子组件之间能够无缝地共享状态并进行协调，而无需显式的属性逐层传递（prop drilling）。

复合组件具有多项优势，使其成为构建可复用和灵活 UI 元素的有力模式。一个关键优势在于其简洁且声明式的 API，允许开发者通过 `children` 或 Context API 来定义组件之间的关系。这种方法使代码更直观，更易于理解和维护。此外，复合组件通过共享的父级上下文实现隐式交互，从而减少耦合。这最大限度地减少了组件之间紧密绑定的依赖关系，进而产生更加模块化和易于维护的代码库。

## 受控组件与非受控组件

受控组件和非受控组件是 React 中处理用户输入的两种方法。受控组件依赖 React 来管理其状态，确保组件的值始终与应用程序的状态同步。另一方面，非受控组件则依赖 DOM 来管理其状态，提供了一种更直接但响应性较差的解决方案。

受控组件非常适合那些需要 React 管理状态和验证的场景，例如复杂表单或动态输入字段。由于组件的状态完全由 React 控制，开发者可以轻松地验证输入、跟踪更改以及实现自定义逻辑。相反，非受控组件更适用于简单的、无需管理的输入，或者需要与非 React 库交互的情况。它们在轻量级用例中实现起来更快捷，但对组件行为的控制较少。清单 19-4 展示了这两种方法的示例。

```javascript
import React, { useState, useRef } from "react";
// 受控组件
const ControlledInput = () => {
const [value, setValue] = useState("");
return (

受控输入框
 setValue(e.target.value)}
/>
当前值: {value}

);
}
// 非受控组件
const UncontrolledInput = () => {
const inputRef = useRef();
const handleSubmit = (e) => {
e.preventDefault(); // 阻止表单的默认提交行为
alert(`输入的值: ${inputRef.current.value}`);
};
return (

非受控输入框

提交

);
}
const App = () => {
return (

);
}
export default App;
清单 19-4
受控与非受控输入框对比
```

![该图片展示了受控输入框和非受控输入框的对比。受控输入部分显示一个文本框，内容为"Nitesh"，并带有一个指示当前值为"Nitesh"的标签。非受控输入部分则有一个类似的文本框，内容为"Nitesh"，其下方有一个绿色的"Submit"（提交）按钮。](img/637644_1_En_19_Fig4_HTML.jpg)

图 19-4: 受控组件和非受控组件示例

在 `ControlledInput` 组件中，每次按键都会更新 `value` 状态，使输入字段与 React 的状态保持同步。这使得实现验证或动态行为变得容易。相比之下，`UncontrolledInput` 组件使用 `ref` 来直接访问 DOM 元素。该值在需要时才被获取（例如在表单提交时），如图 19-4 所示，这种方法与 React 的生命周期关联性较弱。

## 自定义 Hooks

自定义 Hooks 是 React 的一个强大特性，它允许开发者将逻辑封装起来并在不同组件之间复用。通过将通用功能提取到自定义 Hooks 中，开发者可以减少代码冗余并改善代码组织。自定义 Hooks 在处理状态管理、API 调用和性能优化方面特别有用，是构建可扩展 React 应用程序的基本工具，如清单 19-5 所示。

```javascript
import { useState, useEffect } from "react";
const useFetch = (url) => {
const [data, setData] = useState(null);
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);
useEffect(() => {
let isMounted = true; // 防止组件卸载时出现内存泄漏
async function fetchData() {
try {
setLoading(true); // 确保在新请求时更新加载状态
const response = await fetch(url);
if (!response.ok) throw new Error(`HTTP 错误! 状态码: ${response.status}`);
const result = await response.json();
if (isMounted) setData(result);
} catch (err) {
if (isMounted) setError(err.message);
} finally {
if (isMounted) setLoading(false);
}
}
fetchData();
return () => {
isMounted = false; // 清理函数，防止在已卸载的组件上更新状态
};
}, [url]);
return { data, loading, error };
}
const App = () => {
const { data, loading, error } = useFetch("https://jsonplaceholder.typicode.com/posts");
if (loading) return 加载中...;
if (error) return 错误: {error};
return (

 自定义 Hook 数据获取 
{data.map((post) => (
{post.title}
))}

);
}
export default App;
清单 19-5
用于获取数据的自定义 Hook
```

![一个用户界面，显示一个标题为“Custom Hook Fetch Data”（自定义 Hook 数据获取）的列表，其中有五个浅蓝色框的条目。条目中包含拉丁文的占位文本，例如“sunt aut facere repellat provident”和“qui est esse”。](img/637644_1_En_19_Fig5_HTML.jpg)

图 19-5: 自定义 Hook 获取数据示例

在本例中，`useFetch` 钩子抽象了从 API 获取数据的逻辑。它使用 React 的 `useState` 钩子初始化了 `data`、`loading` 和 `error` 的状态。`useEffect` 钩子在 `url` 依赖项发生变化时运行，触发一个异步函数来获取数据。错误被捕获并存放在 `error` 状态中，而 `loading` 状态则跟踪获取请求的进度。这个钩子可以在多个组件中复用，以标准化 API 交互方式并简化组件逻辑。



## 总结

本章我们探讨了高级组件模式，这些模式能够帮助开发者构建可扩展、可复用且易于维护的 React 应用程序。我们从**高阶组件**入手，它通过包裹额外功能来增强组件。接着讨论了**渲染属性**模式，该模式通过一个函数属性实现灵活的逻辑共享。随后，我们介绍了**复合组件**，这是一种通过关联组件间无缝通信来构建可复用 API 的强大模式。

接下来，我们研究了**受控组件与非受控组件**的区别，理解了在管理表单输入和用户交互时，何时采用哪种方法。我们还深入探讨了**自定义 Hook**，它能封装可复用的逻辑，如状态管理和 API 调用，从而简化组件功能。

通过掌握这些高级模式，开发者能够创建模块化、可维护且高效的 React 应用程序，轻松应对复杂的 UI 需求。在下一章中，我们将把这些模式和概念应用到**构建一个真实世界的零售商店应用程序**中，展示如何将 React 基础知识与实际需求相结合。

