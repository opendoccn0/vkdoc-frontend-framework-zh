# 4. 第 4 天：掌握 React Hook

在本章中，我们将更深入地探讨 React 的一个特性：Hook。

在前面的篇幅中，我们介绍了一些 Hook，例如 `useState()`、`useEffect()` 和 `useRef()`。现在，我们将回顾这些知识，深入研究，并发现我们尚未使用的新 Hook。

Hook 是 React 16.8 中引入的一个特性，它允许开发者通过将状态和副作用逻辑与显示逻辑分离来重用组件逻辑。Hook 是允许在函数式组件中访问状态、副作用和其他 React 特性的函数。

通过本章，你将学习如何在组件中更好地使用 Hook，如何创建自定义 Hook，以及如何在 React 应用中重用逻辑。

准备好深入了解 React Hook 了吗？让我们开始吧！

## Hook 的定义

React Hook 在 React 的较新版本（从 16.8 版本开始）中引入，简化了 React 组件的设计和编程。它们显著地将响应式特性引入了作为 JavaScript 函数定义的组件，而此前这仅能通过作为 JavaScript 类描述的组件实现。这极大地简化了 React 的组件编程。

一般来说，Hook 对应于 React 中定义的方法。要在组件中使用 Hook，你需要使用 JavaScript 的 `import` 语句导入相应的方法。

React 定义的 Hook 都以单词 `use` 开头，后跟你想使用的 Hook 的名称。例如，`useState` 用于管理状态，即响应式变量，而 `useEffect` 用于管理副作用。你也可以定义自己的自定义 Hook，并像使用 React 定义的 Hook 一样使用它们。

## 关于 Hook 的主要规则

关于 Hook 的主要规则可以总结为以下两点：

*   Hook 必须按顺序使用。
*   Hook 只能在定义 React 组件的函数中使用。



### 顺序使用 Hook

顺序使用 Hook 意味着它们不能（例如）在条件语句或循环中使用。与 Hook 关联的使用指令必须直接在定义组件的函数中，位于函数的顶层。无论使用一个或多个 Hook 的组件其使用条件如何，组件内部 Hook 调用的顺序必须始终保持一致，并且不应（例如）在条件语句中使用。

React 为常见用例定义了许多标准 Hook。例如：

- `useState()` 方法用于定义一个响应式变量。在程序中修改该变量时，显示页面中任何使用该变量的地方都会自动更新（得益于 React）。
- `useRef()` 方法用于定义一个非响应式变量。在程序中修改该变量不会影响其在页面上的显示值（只要组件不是因某个响应式变量的修改而更新）。
- `useEffect()` 方法用于定义在特定条件下创建或更新组件时执行的代码块。
- `useReducer()` 方法用于根据程序中定义的动作来管理一个响应式变量。它比之前的 `useState()` 方法提供了更多可能性。

让我们在后续章节中逐一了解这些方法的使用方式。请注意，我们在本书的前面章节中已经使用并解释过其中一些方法。此处旨在集中讲解，以便更好地理解这些方法的工作原理。

## 使用 `useState()` Hook

`useState(initValue)` 方法用于创建一个响应式变量。如果一个变量的内部修改（在程序内部）会改变 HTML 页面中任何使用该变量位置的显示值，则该变量被视为响应式变量。React 在内部使用一种流程，每当响应式变量被修改时，就更新 DOM。`useState(initValue)` 方法可用于创建任意数量的响应式变量。这些变量将限定于创建它们的组件内部。`initValue` 参数对应变量的初始值。如果未指定，初始值为 `undefined`。

### 第一步：编写 `useState()` 方法

`useState()` 方法返回一个包含两个值的数组：

- 返回数组的第一个值（索引 0）对应响应式变量的值。
- 返回数组的第二个值（索引 1）是一个用于更新此响应式变量值的函数。实际上，响应式变量不能直接通过赋值新值来更新；应始终使用 `useState()` 方法返回的更新函数。

通常使用数组解构（这是较新版本 JavaScript 支持的特性），可以写成如下形式：

*使用解构来获取 `useState()` 的结果*

```javascript
const [value, setValue] = useState();
```

变量 `value` 对应响应式变量的值，而 `setValue` 是允许使用 `setValue(newValue)` 更新此变量的函数。

让我们编写一个 `Counter` 组件，该组件在点击按钮时递增一个变量值。变量 `value` 表示计数器值，并显示在按钮旁边。

*用于递增变量的计数器组件（文件 `src/Counter.js`）*

```javascript
import { useState } from "react";
function Counter() {
  const [value, setValue] = useState(0);
  function incrValue() {
    setValue(value+1);
  }
  return (
    <div>
      value + 1
      &nbsp;=>
      value = {value};
      &nbsp;&nbsp;
      <button onClick="{incrValue}">+1</button>
    </div>
  )
}
export default Counter;
```

这里我们描述了 `Counter` 组件。它使用了响应式变量 `value`，该变量会在点击按钮时递增。然后，`Counter` 组件在 `App` 组件中使用。我们在 `App` 组件中将其放置在两个位置，从而显示两个计数器。这表明每个 `Counter` 组件都有自己独立的响应式变量（与其他组件相互独立）。

*使用 `Counter` 组件的 `App` 组件（文件 `src/App.js`）*

```javascript
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
  return (
    <div className="App">
      Counter#1 :
      <Counter />
      <hr />
      Counter#2 :
      <Counter />
    </div>
  )
}
export default App;
```

一条水平分隔线 `<hr>` 分隔了两个显示的 `Counter` 组件（图 4-1）。

![](img/611554_1_En_4_Fig1_HTML.jpg)

Firefox 浏览器截图，打开了 React 应用。顶部菜单栏有 7 个选项。屏幕上显示的文字为：Counter#1: value + 1 => value = 0，Counter#2: value + 1 => value = 0。

**图 4-1** 通过点击按钮递增的计数器

让我们在第一按钮上点击两次，在第二个按钮上点击三次（图 4-2）。

![](img/611554_1_En_4_Fig2_HTML.jpg)

Firefox 浏览器截图，打开了 React 应用。顶部菜单栏有 7 个选项。屏幕上显示的文字为：Counter#1: value + 1 => value = 2，Counter#2: value + 1 => value = 3。

**图 4-2** 计数器的递增

这说明每个组件内部的响应式变量 `value` 都是独立的。

### 第二步：使用响应式变量的最新值

在某些情况下，响应式变量在程序中被修改，但其新值不会立即赋值。例如，如果我们在每次按钮点击时连续递增计数器两次，则只有第一次递增被考虑：

*仅递增变量一次的计数器组件（文件 `src/Counter.js`）*

```javascript
import { useState, useEffect } from "react";
function Counter() {
  const [value, setValue] = useState(0);
  function incrValue() {
    setValue(value+1);    // "value" 的值被修改了，
    setValue(value+1);    // 但此处使用的是 "value" 的旧值
                          // （而非刚刚递增后的值）。
  }
  return (
    <div>
      value + 1
      &nbsp;=>
      value = {value};
      &nbsp;&nbsp;
      <button onClick="{incrValue}">+1</button>
    </div>
  )
}
export default Counter;
```

每次点击按钮，`value` 增加 1 而非预期的 2（图 4-3）。

![](img/611554_1_En_4_Fig3_HTML.jpg)

Firefox 浏览器截图，打开了 React 应用。顶部菜单栏有 7 个选项。屏幕上显示的文字为：Counter#1: value + 1 => value = 1，Counter#2: value + 1 => value = 1。

**图 4-3** 每次仅递增 1 而非 2



## React 状态更新与协调

在此程序中，当调用 `incrValue()` 函数时，它会通过连续两次调用 `setValue()` 函数来更新 `"value"` 的值。然而，每次调用 `setValue()` 都会触发一次新的组件渲染，但值的更新并非即时生效。相反，React 会将值的更新安排到下一次渲染时进行，这是因为状态更新是异步处理的。因此，当连续两次调用 `setValue(value+1)` 时，`"value"` 实际上只被更新了一次。

### 协调过程

当使用 `useState()` 定义响应式变量并在程序中进行修改时，修改结果不会立即可见，因为 React 会运用一个称为"协调"的过程。这意味着 React 会比较变量的新状态与其先前状态，并确定发生了哪些变化。然后，React 会更新 DOM 来反映这些变化。这种协调过程使得 React 具有高性能，因为它只更新 DOM 中需要更新的部分，而不是重新加载整个页面。然而，这也意味着更新并非即时完成。如果部分代码在协调完成之前依赖于变量的当前状态，有时就会导致问题。

换句话说，第二次调用 `setValue()` 时使用的是 `"value"` 的初始值，而不是刚刚更新后的值。这意味着，即使连续两次调用 `setValue()`，`"value"` 的最终值每次点击也只增加 1。

为了避免这个问题，你应该使用以回调函数作为参数的更新函数版本 `setValue(callback)`。回调函数的形式 `callback(value)` 会将 `"value"` 变量的最新值作为参数使用。

*使用 `setValue(callback)` 的 Counter 组件（文件 `src/Counter.js`）*

```javascript
import { useState } from "react";
function Counter() {
const [value, setValue] = useState(0);
function incrValue() {
// setValue(value+1);
// setValue(value+1);
setValue(function(value) { return value+1 });   // "value" 被更新，
setValue(function(value) { return value+1 });   // 然后我们使用它的新值。
}
return (

value + 1
&nbsp;=>
value = {value};

)
}
export default Counter;
```

特别地，使用 `setValue()` 对变量进行第二次递增时，需要采用 `setValue(callback)` 的形式。

现在，每次点击按钮，值都会递增两次（图 4-4）。

![](img/611554_1_En_4_Fig4_HTML.jpg)

一张 Firefox 浏览器打开 React 应用程序的截图。顶部菜单栏有 7 个选项。屏幕上的文本显示：计数器 1：值加 1 等于大于 值等于 2，计数器 2：值加 1 等于大于 值等于 2。

**图 4-4** 递增 2 而不是 1

### 步骤 3：避免更新响应式变量时的无限循环

当响应式变量被更新时，它会在协调过程中触发已显示组件的更新，导致关联的组件函数被执行。但是，如果在显示期间更新了响应式变量，则会再次触发显示的更新，可能导致无限循环。

以下程序演示了这一点，该程序在组件显示期间更新了响应式变量 `"value"`：

*带有无限循环的 Counter 组件（文件 `src/Counter.js`）*

```javascript
import { useState } from "react";
function Counter() {
const [value, setValue] = useState(0);
function incrValue() {
setValue(value+1);
}
setValue(1);
return (

value + 1
&nbsp;=>
value = {value};

)
}
export default Counter;
```

上述程序会触发无限循环，因为每次组件渲染时都会调用 `setValue(1)`。这引发了一个连锁反应：组件被不断更新，导致无休止的渲染循环。

当点击按钮时触发的 `incrValue()` 函数也会调用 `setValue()`，但它不会导致无限循环，因为 `setValue(value+1)` 是异步调用的（仅在点击按钮时），并且不会立即更新 `"value"` 的值。

另一方面，`incrValue()` 函数外部的 `setValue(1)` 这行代码在每次组件渲染时都会同步执行，导致值更新被持续触发，从而产生无限循环。

结果，Counter 组件无法在窗口中显示，并且图 4-5 中显示了错误消息（包括在控制台中）。

![](img/611554_1_En_4_Fig5_HTML.jpg)

一张 Firefox 浏览器打开 React 应用程序的截图。顶部菜单栏有 7 个选项。屏幕上的文本显示：未捕获的运行时错误，错误，过多的重新渲染。React 限制了渲染次数以防止无限循环。后面跟着一个链接。

**图 4-5** 错误"过多的重新渲染"

为了解决在使用 `useState()` 的程序中出现的无限循环问题，你可以使用 `useEffect()` 钩子，在特定条件下执行响应式变量更新代码。这可以通过在 `useEffect(callback, conditions)` 的依赖数组中传递"条件"参数来实现。

*使用 `useEffect()` 钩子的 Counter 组件（文件 `src/Counter.js`）*

```javascript
import { useState, useEffect } from "react";
function Counter() {
const [value, setValue] = useState(0);
function incrValue() {
setValue(value+1);
}
useEffect(function() {
setValue(1);
}, []);  // conditions = [] 表示 setValue(1) 仅在初始显示时执行。
return (

value + 1
&nbsp;=>
value = {value};

)
}
export default Counter;
```

指令 `setValue(1)` 现在只执行一次，即在组件的初始显示期间（在它被渲染之后）。这是因为 `useEffect()` 方法的 "conditions" 参数被初始化为 `[]`，这意味着仅在初始组件渲染后执行钩子的处理。我们可以在图 4-6 中看到错误已经消失了。

![](img/611554_1_En_4_Fig6_HTML.jpg)

一张 Firefox 浏览器打开 React 应用程序的截图。屏幕上的文本显示：计数器 1：值加 1 等于大于 值等于 1，计数器 2：值加 1 等于大于 值等于 1。下面是带有文本光标的控制台屏幕。

**图 4-6** `"value"` 变量被直接设置为 1

我们可以看到屏幕上和控制台中都没有错误消息了，因此也就不再有无限循环。这得益于 `useEffect()` 钩子的使用。

## 使用 `useContext()` 钩子

`useContext()` 方法允许我们定义可以在内部组件中传递和使用的元素（变量、对象、函数）。

为了更好地理解这个钩子的好处，让我们考虑一个场景：我们想要显示前两个计数器的总和。我们将通过两种不同的方式来实现：首先是不使用 `useContext()` 钩子，然后使用它。但让我们先解释一下我们要解决的问题。一旦问题解释清楚，我们就继续解决它，无论是否使用 `useContext()` 钩子。



### 步骤 1：呈现要解决的问题

我们希望显示两个计数器的总和。每个计数器可通过点击关联按钮来递增。点击按钮不仅会递增计数器的值，还需要递增计数器总数，该总数将显示在页面底部。

在每个 `Counter` 组件中定义的响应式变量的总和，将在 `App` 组件中使用一个新的名为 `"total"` 的响应式变量来显示，该变量会在每次点击按钮时更新。

显示计数器总值的 `App` 组件如下所示：

*显示计数器总值的 App 组件（文件 `src/App.js`）*

```
import { useState } from "react";
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
const [total, setTotal] = useState(0);
return (

Counter#1 :

Counter#2 :

Total value = {total}

)
}
export default App;
```

`"total"` 变量由 `useState()` 管理，该方法还返回 `setTotal()` 函数，用于更新响应式变量 `"total"`。

`Counter` 组件与之前相同。此处复现它是为了展示后续将对其进行的修改。

*管理计数器递增的 Counter 组件（文件 `src/Counter.js`）*

```
import { useState } from "react";
function Counter() {
const [value, setValue] = useState(0);
function incrValue() {
setValue(value+1);
}
return (

value + 1
&nbsp;=>
value = {value};
&nbsp;&nbsp;

)
}
export default Counter;
```

随后我们得到图 [4-7] 所示的显示结果。你会注意到，点击按钮后，计数器总和（页面底部）并未更新。

![](img/611554_1_En_4_Fig7_HTML.jpg)

**图 4-7** 计数器总和未更新

计数器总和没有更新。实际上，我们使用了一个响应式变量 `"total"`（初始化为 0），它本应在每次点击 `Counter` 组件的按钮时递增。为此，必须在 `Counter` 组件内部使用 `useState()` 返回的 `setTotal()` 方法，因为这是更新响应式变量 `"total"` 的唯一途径。

更新响应式变量只能通过 `useState()` 返回的专用函数实现，该函数位于 `useState()` 返回数组的索引 1 处。

问题在于 `Counter` 组件并不知道 `setTotal()` 方法，因为它属于父组件 `App`。我们将探讨如何让 `Counter` 组件通过使用或不使用 `useContext()` 钩子来访问 `setTotal()` 方法。

我们首先解释在不使用 `useContext()` 钩子的情况下如何操作。

### 步骤 2：在不使用 `useContext()` 钩子的情况下显示计数器总和

要解决的问题是让 `Counter` 组件能够知晓 `setTotal()` 方法（该方法定义在父组件 `App` 中），以便 `Counter` 组件在点击 "`value + 1`" 按钮递增计数器值时能够使用它。

如果不使用 `useContext()` 钩子，让 `Counter` 组件访问父组件 `App` 中定义的 `setTotal()` 方法的唯一途径，就是在 `App` 组件中创建 `Counter` 组件时，将该方法作为属性传递给 `Counter` 组件。

我们在 `Counter` 组件中使用了名为 `setTotal` 的属性（或其他名称，但 `setTotal` 更容易记忆以便后续使用）。该 `setTotal` 属性将被初始化为指向 `setTotal()` 函数的引用。因此，我们使用 `<Counter setTotal={setTotal} />` 的形式来调用 `Counter` 组件。现在，`setTotal` 属性将成为 `Counter` 组件属性的一部分。

`App` 组件经过修改，将 `setTotal` 属性传递给 `Counter` 组件：

*使用 `Counter` 组件时传递 `setTotal` 属性的 App 组件（文件 `src/App.js`）*

```
import { useState } from "react";
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
const [total, setTotal] = useState(0);
return (

Counter#1 :

Counter#2 :

Total value = {total}

)
}
export default App;
```

`setTotal` 属性被放置在每次使用 `Counter` 组件的地方，包括编写两个 `Counter` 组件时。

随后，`Counter` 组件也被修改，以接受 `setTotal` 属性并使用它来递增计数器总和：

*使用 `setTotal` 属性的 Counter 组件（文件 `src/Counter.js`）*

```
import { useState } from "react";
function Counter({setTotal}) {
const [value, setValue] = useState(0);
function incrValue() {
setValue(value+1);
setTotal((total)=>total+1);
}
return (

value + 1
&nbsp;=>
value = {value};
&nbsp;&nbsp;

)
}
export default Counter;
```

请注意，`setTotal()` 函数使用了 `setTotal(callback)` 形式，其中回调函数的参数 `"total"` 代表响应式变量 `"total"` 的当前值。实际上，除了使用这种 `setTotal(callback)` 方法的形式外，没有其他方法可以获知 `"total"` 变量的值；否则，`"total"` 变量将是不可访问的（在回调函数外部）。

现在来验证计数器总和是否正确显示（见图 [4-8]）。

![](img/611554_1_En_4_Fig8_HTML.jpg)

**图 4-8** 计数器总和正确显示

我们已经学习了第一种向子组件传递数据的方法：使用属性。现在来探讨第二种方法：使用 React 提供的 `useContext()` 钩子。

### 步骤 3：使用 `useContext()` 钩子显示计数器总和

我们不将 `setTotal()` 函数作为属性传递给 `Counter` 组件，而是让该函数对所有后代组件都可用。也就是说，从 `App` 组件开始，我们让 `setTotal()` 函数对子组件可用，这里是指在父组件 `App` 内部使用的 `Counter` 组件。

为实现这一目标，React 为我们提供了 `createContext()` 和 `useContext()` 方法：

- `createContext()` 方法在父组件中使用，用于使某些功能可用。
- `useContext()` 方法在子组件中使用，用于使用已提供的功能。

现在来看看如何使用这两个方法，首先从 `createContext()` 方法开始。


好的，作为高级文档工程师和翻译员，我将严格按照您的要求和示例格式，将以下英文文本翻译成中文。


### 第 4 步：在父组件中使用 `createContext()` 方法

首先，我们来看看如何在父组件 `App` 中使用 `createContext()` 方法。

*在 `App` 组件中使用 `createContext()` 方法（文件 `src/App.js`）*

```jsx
import { useState, createContext } from "react";
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
const TotalContext = createContext();
function App() {
const [total, setTotal] = useState(0);
return (
<div className="App">
<header className="App-header">
<img src={logo} className="App-logo" alt="logo" />
<TotalContext.Provider value={[total, setTotal]}>
Counter#1 :
<Counter /><br />
Counter#2 :
<Counter /><br />
Total value = {total}
</TotalContext.Provider>
</header>
</div>
);
}
// export default App;
export { App, TotalContext };
```

首先，从 `"react"` 模块中导入 `createContext()` 方法。接着，我们使用 `createContext()` 方法创建一个上下文（此处命名为 `TotalContext`）。这为我们提供了新的 `TotalContext.Provider` 组件，其 `value` 属性指明了可供子组件使用的资源。

在本例中，我们希望提供响应式变量 `"total"` 及其 `setTotal()` 更新函数。若要提供其他信息，只需将它们包含在 `TotalContext.Provider` 组件的 `value` 属性所设置的数组中即可。

此外，我们希望子组件（包括 `Counter` 组件）能够访问 `TotalContext` 上下文。为此，我们需要导出这个元素。因此，我们将 `export default App` 语句替换为 `export { App, TotalContext }`，以便 `App` 和 `TotalContext` 对象都可被使用。

如果在 `App.js` 文件中使用 `export { App, TotalContext }` 而非 `export default App`，则还需要修改导入 `App` 组件的 `index.js` 文件。将 `import App from './App';` 语句替换为 `import { App } from './App';`。修改后的 `index.js` 文件如下所示：

*修改 `index.js` 文件（文件 `src/index.js`）*

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
// import App from './App';
import { App } from './App';
import reportWebVitals from './reportWebVitals';
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(
  <React.StrictMode>
    <App />
  </React.StrictMode>
);
// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals();
```

现在，所需的元素已在父组件中可用，下一步是在子组件中使用它们。让我们看看如何操作。

### 第 5 步：在子组件中使用 `useContext()` 方法

一旦元素在父组件中可用，下一步就是在子组件中使用它们。为此，我们在子组件 `Counter` 中使用 `useContext()` 钩子。这样，`Counter` 组件就可以访问所提供的 `setTotal()` 函数。

*在 `Counter` 组件中使用 `useContext()` 方法（文件 `src/Counter.js`）*

```jsx
import { useState, useContext } from "react";
import { TotalContext } from "./App";
function Counter() {
const [value, setValue] = useState(0);
const [total, setTotal] = useContext(TotalContext);
function incrValue() {
setValue(value+1);
setTotal((total)=>total+1);
}
return (
<div>
value + 1
&nbsp;=>
value = {value};
&nbsp;&nbsp;
<div>{total}</div>
</div>
)
}
export default Counter;
```

`useContext()` 钩子从 `"react"` 模块导入，而 `TotalContext` 上下文则从 `App` 组件导入。

`useContext(TotalContext)` 方法允许我们检索在 `TotalContext.Provider` 组件中设置的 `value` 属性的值。这样，我们就能获取数组 `[total, setTotal]`，从而可以使用修改响应式变量 `"total"` 的 `setTotal()` 函数。

我们来验证功能是否正确（见图 4-9）。

![](img/611554_1_En_4_Fig9_HTML.jpg)

一张 Firefox 浏览器打开 React 应用的截图。屏幕上的文本显示为：Counter #1: value + 1 => value = 3, Counter #2: value + 1 => value = 4。Total value = 7。

**图 4-9** 总数正确递增

### 第 6 步：何时使用 `useContext()` 钩子？

如前所述，使用 `useContext()` 钩子需要在不同文件中进行一些准备工作才能设置好。如果多个组件需要访问更高级别的响应式变量，或者许多响应式变量需要与不同组件共享，这种方法会很有用。

然而，如果只需要为少数几个响应式变量或组件提供访问权限，您可能会更倾向于第一种解决方案，即在将使用这些变量的组件的属性中传递响应式变量更新函数。

## 使用 `useRef()` 钩子

`useRef()` 钩子用于两种不同的情况：

-   当您想要访问组件 JSX 代码中定义的特定 DOM 元素时使用。在这种情况下，您将在 JSX 代码中编写该元素时使用 `ref` 属性，并且与 `useRef()` 钩子返回值的对应关系将在 `useEffect()` 方法中建立。我们在上一章中已经见过这种情况，当时我们想要将焦点设置到一个输入字段上。
-   当您想要创建非响应式变量时也会用到，这些变量可以更新而不会引起组件重新渲染。

`useRef()` 的第一种用例前面已经解释过了。现在我们来详细看看第二种用例。

`useRef(initValue)` 钩子允许您创建非响应式变量，这意味着更新它们不会触发包含该变量的组件重新渲染。此功能使您可以在组件中更新（使用 `useRef()` 创建的）变量，而不会导致其重新渲染：

-   更新使用 `useState()` 创建的响应式变量会触发包含该变量的组件重新渲染。
-   相反，更新使用 `useRef()` 创建的非响应式变量则不会触发包含该变量的组件重新渲染。

让我们演示如何使用 `useRef()` 在不使用响应式变量的情况下维护信息。

我们将使用 `Counter` 组件，现在它显示两个按钮，分别用于递增两种类型的变量：

-   `"value + 1"` 按钮递增使用 `useState()` 创建的响应式变量 `"value"`（如前所述），并将其显示在按钮旁边。
-   `"ref + 1"` 按钮递增使用 `useRef()` 创建的 `"ref"` 变量。此 `"ref"` 变量的值显示在按钮旁边。

修改 `Counter` 组件的文件以处理这两种类型的变量。这使我们能够直观地看到响应式变量和非响应式变量之间的行为差异。

*更新使用 `useState()` 和 `useRef()` 定义的变量（文件 `src/Counter.js`）*

```jsx
import { useState, useRef } from "react";
function Counter() {
const [value, setValue] = useState(0);
const valueRef = useRef(0);
function incrValue() {
setValue(value+1);
}
function incrRef() {
valueRef.current += 1;
}
return (
<div>
value + 1
&nbsp;=>
value = {value};
&nbsp;&nbsp;
ref + 1
&nbsp;=>
ref = {valueRef.current};
&nbsp;&nbsp;
</div>
)
}
export default Counter;
```

使用 `useRef()` 创建的变量的值通过 `useRef()` 返回的对象的 `"current"` 属性获取。该变量被初始化为 `initValue` 参数中指定的值，如果此参数中未提供任何值，则初始化为 `undefined`。

`App` 组件的文件恢复为其原始内容，显示由一条水平线分隔的两个 `Counter` 组件。

*显示两个 `Counter` 组件的 `App` 组件（文件 `src/App.js`）*

```jsx
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (
<div className="App">
<header className="App-header">
<img src={logo} className="App-logo" alt="logo" />
Counter#1 :
<Counter /><br />
Counter#2 :
<Counter />
</header>
</div>
);
}
export default App;
```

同时，`index.js` 文件也恢复为之前的版本。



*文件 `src/index.js`*

```
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
import reportWebVitals from './reportWebVitals';
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(

);
// 如果你想开始测量应用中的性能，可以传入一个函数
// 来记录结果（例如：reportWebVitals(console.log)）
// 或者发送到分析端点。了解更多：https://bit.ly/CRA-vitals
reportWebVitals();
```

得到如图 4-10 所示的显示效果。

![](img/611554_1_En_4_Fig10_HTML.jpg)

一张已打开 React 应用的 Firefox 浏览器截图。屏幕上的文字显示为：Counter hash 1 colon value + 1 = greater than value = 0, ref + 1 = greater than ref = 0, Counter hash 2 colon value + 1 = greater than value = 0, ref + 1 = greater than ref = 0。

**图 4-10** 使用 `useRef()` 的变量

“value + 1”按钮会递增响应式变量 `value`，而“ref + 1”按钮会递增非响应式变量 `ref`。

让我们分别点击一次“value + 1”按钮：每个按钮旁边显示的响应式变量 `value` 在点击后会递增，这是预期行为，因为更新响应式变量会刷新使用该变量的组件（图 4-11）。

![](img/611554_1_En_4_Fig11_HTML.jpg)

一张已打开 React 应用的 Firefox 浏览器截图。屏幕上的文字显示为：Counter hash 1 colon value + 1 = greater than value = 1, ref + 1 = greater than ref = 0, Counter hash 2 colon value + 1 = greater than value = 1, ref + 1 = greater than ref = 0。

**图 4-11** 递增响应式变量 `value`

现在让我们分别点击一次“ref + 1”按钮（图 4-12）。

![](img/611554_1_En_4_Fig12_HTML.jpg)

一张已打开 React 应用的 Firefox 浏览器截图。屏幕上的文字显示为：Counter hash 1 colon value + 1 = greater than value = 1, ref + 1 = greater than ref = 0, Counter hash 2 colon value + 1 = greater than value = 1, ref + 1 = greater than ref = 0。

**图 4-12** 递增非响应式变量 `ref`

我们观察到，非响应式变量 `ref` 的递增在屏幕上是不可见的。虽然 `ref` 变量确实被递增了，但由于它不是响应式的（意味着它不会触发包含它的显示组件重新渲染），其显示值保持不变。要查看 `ref` 变量的更新值，你只需要刷新包含它的组件即可。为此，让我们点击一次第一个“value + 1”按钮（图 4-13）。这个操作会更新第一个显示的 Counter 组件中的响应式变量 `value`，同时也会触发刷新后的组件中非响应式变量 `ref` 的新值的显示。

![](img/611554_1_En_4_Fig13_HTML.jpg)

一张已打开 React 应用的 Firefox 浏览器截图。屏幕上的文字显示为：Counter hash 1 colon value + 1 = greater than value = 2, ref + 1 = greater than ref = 1, Counter hash 2 colon value + 1 = greater than value = 1, ref + 1 = greater than ref = 0。

**图 4-13** 刷新第一个 Counter 组件

我们可以看到，第一个组件中显示的 `ref` 变量已被刷新，因为更新响应式变量会触发包含该变量的组件进行更新。此外，该组件中的 `value` 变量由于是响应式的，也因点击而递增。

要触发第二个 Counter 组件中 `ref` 变量的更新，只需更新与该组件关联的响应式变量 `value` 即可。让我们点击第二个“value + 1”按钮（图 4-14）。

![](img/611554_1_En_4_Fig14_HTML.jpg)

一张已打开 React 应用的 Firefox 浏览器截图。屏幕上的文字显示为：Counter hash 1 colon value + 1 = greater than value = 2, ref + 1 = greater than ref = 1, Counter hash 2 colon value + 1 = greater than value = 2, ref + 1 = greater than ref = 1。

**图 4-14** 刷新第二个 Counter 组件

第二个 Counter 组件中的 `ref` 变量现在已经更新。`useRef()` 钩子非常适合存储持久值而无需触发重新渲染，为 `useState()` 提供了一种替代方案。这使得它非常适合用于 DOM 元素、计数器和临时值。因此，`useState()` 用于管理影响显示的状态，而 `useRef()` 用于在不影响用户界面的情况下实现持久化。

## 使用 `useEffect()` 钩子

在组件内部使用的 `useEffect(callback, dependencies)` 方法允许你将一组指令分组，这些指令将在特定条件下执行。要执行的指令在 `callback` 函数中表达，而条件由 `dependencies` 参数指定。

可以在一个组件中多次使用 `useEffect()` 方法，每个回调函数中可以指定不同的指令，或者每个方法指定不同的依赖关系。在组件的初始渲染期间，无论指定的条件如何，回调函数总是会执行。在组件的后续更新期间，回调函数将根据 `dependencies` 参数中表达的条件来执行。

请记住，如果组件的任何响应式变量被修改，组件就会发生更新。在所有情况下，注册在 `useEffect()` 方法中的回调函数都会在组件显示或更新之后执行。

`dependencies` 参数是 `useEffect(callback, dependencies)` 方法的第二个参数。它在组件更新时被使用。它对应于一个数组，该数组可以包含三种类型的值，指示是否执行第一个参数指定的回调函数：

*   如果未指定 `dependencies` 参数（或为 `null` 或 `undefined`），则在 `useEffect(callback, dependencies)` 中指定的回调函数会在初始渲染和后续每次组件更新时执行。

*   如果 `dependencies` 参数是一个空数组，则在 `useEffect(callback, dependencies)` 中指定的回调函数将仅在组件的初始渲染期间执行。如果组件更新，该回调函数不会执行。

*   如果 `dependencies` 参数是一个非空数组 `[value1, value2, ...]`，则在 `useEffect(callback, dependencies)` 中指定的回调函数会在组件初始渲染时执行，然后在后续更新中，如果数组中至少有一个值 `valueX` 自上次执行回调函数以来发生了更改，则会再次执行。

此外，每个回调函数可以返回一个清理函数，该函数将在组件更新之前执行。这为下一次更新做好准备（例如，停止一个计时器，以便稍后重新启动它）。

为了更好地形象化和理解这些解释，这里有一个使用之前 `Counter` 组件的程序。我们在程序中使用了三个 `useEffect()` 方法，每个方法都使用了前面提到的三种条件类型之一：

*   第一个 `useEffect()` 方法不使用任何条件。因此，它将在初始渲染时和组件的每次后续更新时执行。

*   第二个 `useEffect()` 方法使用一个空数组作为条件。因此，它只会在组件的初始渲染期间执行。



### 调整 `useEffect()` 的条件依赖

第三个 `useEffect()` 方法使用了一个包含 `valueRef.current` 作为条件的数组。因此，它将在初始渲染时以及组件的每次后续更新时执行，但仅当该值自上次执行以来发生变化时才会执行。请注意，该值是通过点击“ref + 1”按钮来修改的。

上述每个 `useEffect()` 方法关联的回调函数都会在控制台中显示一条消息，以指示它使用的是哪个计数器、属于哪个 `useEffect()` 方法，以及变量 `value` 和 `valueRef` 的值。在每个 `useEffect()` 方法中，我们都返回了一个清理函数。请注意，`useEffect()` 返回的函数将在组件下一次更新之前被调用。我们将显示类似的控制台消息，以演示此函数的执行。

`App` 和 `Counter` 组件已修改以实现此目的。让我们从描述 `App` 组件开始。它在 `Counter` 组件中使用了一个名为 `name` 的新属性，允许为每个计数器命名。这有助于识别哪个计数器正在执行其显示或更新操作。其使用方式如下：

*为 `Counter` 组件使用 `name` 属性的 `App` 组件（文件 `src/App.js`）*

```jsx
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (
<div>
<Counter name="Counter#1" />
<Counter name="Counter#2" />
</div>
)
}
export default App;
```

以下是包含上述各种 `useEffect()` 用法的 `Counter` 组件：

*使用 `useEffect()` 的 `Counter` 组件（文件 `src/Counter.js`）*

```jsx
import { useState, useEffect, useRef } from "react";
function Counter({name}) {
const [value, setValue] = useState(0);
const valueRef = useRef(0);
function incrValue() {
setValue(value+1);
}
function incrRef() {
valueRef.current += 1;
}
// useEffect#1: 无条件使用
useEffect(function() {
console.log(
`${name} useEffect#1: value = ${value}, valueRef.current = ${valueRef.current}`
);
return function() {
console.log(
`${name} return useEffect#1: value = ${value}, valueRef.current = ${valueRef.current}`
);
};
});
// useEffect#2: 条件为 [] 时使用
useEffect(function() {
console.log(
`${name} useEffect#2: value = ${value}, valueRef.current = ${valueRef.current}`
);
return function() {
console.log(
`${name} return useEffect#2: value = ${value}, valueRef.current = ${valueRef.current}`
);
};
}, []);
// useEffect#3: 条件为 [valueRef.current] 时使用
useEffect(function() {
console.log(
`${name} useEffect#3: value = ${value}, valueRef.current = ${valueRef.current}`
);
return function() {
console.log(
`${name} return useEffect#3: value = ${value}, valueRef.current = ${valueRef.current}`
);
};
}, [valueRef.current]);
console.log(`${name} 在 useEffect() 外部`);
return (
<div>
<button onClick={incrValue}>value + 1</button>
&nbsp;=>
value = {value};
&nbsp;&nbsp;
<button onClick={incrRef}>ref + 1</button>
&nbsp;=>
ref = {valueRef.current};
&nbsp;&nbsp;
</div>
)
}
export default Counter;
```

除了 `useEffect()` 方法内部使用的日志外，我们还在 `useEffect()` 方法外部显示了一个日志。这使我们能够验证 `useEffect()` 方法中的代码是在组件显示或更新之后执行的。

我们还在 `Counter` 组件中使用了一个新属性，即从 `App` 组件传递而来的 `name` 属性。此属性将显示在控制台日志中显示消息的 `Counter` 组件的名称。

让我们根据按钮点击观察控制台中显示的消息。

启动程序后，显示如图 4-15 所示。

![一张打开 React App 的 Firefox 浏览器截图。屏幕上的文字显示：Counter hash 1 colon value + 1 = greater than value = 0, ref + 1 = greater than ref = 0, Counter hash 2 colon value + 1 = greater than value = 0, ref + 1 = greater than ref = 0。下方是计数器的详细信息。](img/611554_1_En_4_Fig15_HTML.jpg)

**图 4-15** 程序启动时

在程序启动对应于组件初始显示时，任何副作用外部的代码首先被执行，然后副作用按照它们在组件中编写的顺序执行（对于每个组件）。

为了清晰地查看即将出现的控制台消息，让我们清除当前显示的消息（通过点击相关的垃圾桶按钮）。

接下来，我们点击第一个计数器关联的“ref + 1”按钮。控制台中不会显示任何消息，屏幕上也不会出现任何变化。这是正常的，因为没有反应式变量被更新，组件也就不会被刷新。

然后，让我们点击第一个计数器关联的“value + 1”按钮。由于 `value` 变量是反应式的，第一个组件被刷新，并且 `useEffect()` 方法被执行（图 4-16）。

![一张打开 React App 的 Firefox 浏览器截图。屏幕上的文字显示：Counter hash 1 colon value + 1 = greater than value = 1, ref + 1 = greater than ref = 1, Counter hash 2 colon value + 1 = greater than value = 0, ref + 1 = greater than ref = 0。下方是计数器的详细信息。](img/611554_1_En_4_Fig16_HTML.jpg)

**图 4-16** 修改反应式变量 `value` 后

被执行的副作用是 #1 和 #3，它们分别对应于在所有情况下都执行的副作用（对于 effect #1，没有显式条件）以及仅在 `valueRef.current` 被修改时才执行的副作用（对于 effect #3，条件为 `[valueRef.current]`）。实际上，我们之前通过点击“ref + 1”按钮修改了 `valueRef.current` 的值。

Effect #2 不再执行，因为它仅与组件的初始显示有关（这是通过使用参数条件 `[]` 实现的）。

我们还注意到，被指定为副作用返回的函数是在组件更新之前执行的（在该函数中 `value` 的值为 0，之后变为 1）。

让我们再次清除控制台消息，然后直接点击第一个计数器的第一个“value + 1”按钮。因此，这里 `valueRef.current` 的值没有被修改（图 4-17）。

![一张打开 React App 的 Firefox 浏览器截图。屏幕上的文字显示：Counter hash 1 colon value + 1 = greater than value = 2, ref + 1 = greater than ref = 1, Counter hash 2 colon value + 1 = greater than value = 0, ref + 1 = greater than ref = 0。下方是计数器的详细信息。](img/611554_1_En_4_Fig17_HTML.jpg)

**图 4-17** 修改 `value` 而不修改 `valueRef.current`

在这里，我们可以观察到 effect #3 不再执行，因为 `valueRef.current`（它是 effect #3 条件的一部分）的值没有被修改。只有所有情况下都会执行的 effect #1 在这里被执行了。

总结一下，通过调整 `useEffect()` 条件数组中的值，我们可以控制副作用的执行时机，同时考虑应用的性能和特定需求：

*   **如果未指定条件**：副作用在每次显示或更新后运行。如果副作用在每次组件更新时都不是必需的，这可能会导致性能下降。
*   **如果提供了一个空的条件数组**：副作用仅在初始渲染后运行一次。这对于初始化很有用，但不会响应更新。
*   **如果提供了一个包含值的条件数组**：副作用在初始显示时以及数组中的值在更新之间发生变化时运行。这通过仅在必要时触发副作用的执行来优化副作用的执行，从而提高应用的性能。

既然我们已经详细研究了 `useEffect()` hook，接下来让我们继续学习 `useReducer()` hook，它允许我们以不同于之前使用的 `useState()` hook 的方式来管理反应式变量。



## 使用 `useReducer()` 钩子

`useReducer()` 钩子用于在组件中管理响应式变量，而无需使用 `useState()`。当一个或多个响应式变量的新值依赖于其旧值及要执行的操作时，就会使用 `useReducer()` 钩子。

例如，当递增一个响应式变量 `value`（如之前所见）时，我们可以认为新值依赖于旧值，并在此基础上执行递增操作。我们还可以提供一个递减操作。此外，我们可以在操作的额外参数中包含变量递增或递减的具体数值。

让我们使用 `Counter` 组件，其中我们将使用 `value + 1` 和 `value - 1` 按钮来递增或递减响应式变量 `value` 的值。

我们将首先使用 `useState()` 钩子，然后使用 `useReducer()` 钩子。这将使我们能够观察两种方法之间的差异。

### 步骤 1：使用 `useState()` 钩子的计数器组件

以下是使用 `useState()` 方法管理响应式变量 `value` 的 `App` 和 `Counter` 组件。

`App` 组件如下所示：

*显示 Counter 组件的 App 组件（文件 `src/App.js`）*

```
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (

Counter#1 :

Counter#2 :

)
}
export default App;
```

使用 `useState()` 方法的 `Counter` 组件如下所示：

*显示按钮和响应式变量值的 Counter 组件（文件 `src/Counter.js`）*

```
import { useState } from "react";
function Counter() {
const [value, setValue] = useState(0);
function incrValue() {
setValue(value+1);
}
function decrValue() {
setValue(value-1);
}
return (

value + 1
&nbsp;&nbsp;
value - 1
&nbsp;
=>
value = {value};

)
}
export default Counter;
```

我们显示两个按钮 `value + 1` 和 `value - 1`，它们用于更新响应式变量 `value`。在每个组件上多次点击按钮后，我们得到如图 4-18 所示的屏幕，证明了其功能正常。

Firefox 浏览器打开 React App 的屏幕截图。屏幕上的文本显示：Counter hash 1 colon value plus 1 value minus 1 equal to greater than value equal to 4，Counter hash 2 colon value plus 1 value minus 1 equal to greater than value equal to 2。

**图 4-18** 带有递增和递减按钮的计数器

现在让我们看看如何使用 `useReducer()` 钩子（而不是 `useState()`）来实现相同的功能。

### 步骤 2：使用 `useReducer()` 钩子的计数器组件

`useReducer(reducer, initState)` 钩子用于管理使用该钩子的组件中一个或多个响应式变量的演进。由 `useReducer()` 管理的一个或多个响应式变量被分组到所谓的状态（state）中，该状态对应一个对象或一个简单变量（根据需要而定）。

让我们解释一下 `useReducer(reducer, initState)` 方法的 `reducer` 和 `initState` 参数：

*   `reducer` 参数对应一个形式为 `reducer(state, action)` 的回调函数。`reducer(state, action)` 函数根据执行的操作更新状态变量。当前状态和要执行的操作都作为参数传递给回调函数。回调函数返回执行操作后要使用的新状态。
*   `initState` 参数对应状态的初始值，可以是任何值（数值、数组、对象等）。

当使用 `useReducer()` 钩子时，首先需要确定将在状态中管理的变量以及导致它们变化（演进）的操作。在我们的示例中，我们可以看到状态由单个变量 `value` 表示，而使该变量演进的两个操作分别命名为 `INCR`（用于递增 value）和 `DECR`（用于递减 value）。

通常将操作命名为字符串，但任何其他类型的值也同样有效，我们稍后会看到。

让我们看看如何在 `Counter` 组件中使用 `useReducer()` 方法。`App` 组件保持与之前相同。

*使用 `useReducer()` 钩子的 Counter 组件（文件 `src/Counter.js`）*

```
import { useReducer } from "react";
function Counter() {
const [value, dispatch] = useReducer(function(value, action) {
if (action == "INCR") value += 1;
if (action == "DECR") value -= 1;
return value;
}, 0);
function incrValue() {
dispatch("INCR");
}
function decrValue() {
dispatch("DECR");
}
return (

value + 1
&nbsp;&nbsp;
value - 1
&nbsp;
=>
value = {value};

)
}
export default Counter;
```

`useReducer()` 钩子返回一个包含两个值的数组：

*   数组的第一个元素（索引为 0）代表状态的新值。
*   数组的第二个元素（索引为 1）代表一个函数（通常命名为 `dispatch`），它允许你根据要执行的操作来更新状态。`dispatch()` 函数的使用形式为 `dispatch(action)`。

在我们的示例中，我们使用 `dispatch("INCR")` 方法来递增 value，使用 `dispatch("DECR")` 方法来递减 value。调用这两个方法会触发 reducer 回调函数的执行。回调函数使用两个参数：`value`（状态的当前值）和 `action`（要执行以修改状态的操作），计算并返回状态的新值。

让我们验证一下功能是否与之前使用 `useState()` 的示例完全相同（参见图 4-19）。

Firefox 浏览器打开 React App 的屏幕截图。屏幕上的文本显示：Counter hash 1 colon value plus 1 value minus 1 equal to greater than value equal to 1，Counter hash 2 colon value plus 1 value minus 1 equal to greater than value equal to 3。

**图 4-19** 使用 `useReducer()` 钩子的计数器

在这个示例中，我们使用了 `useReducer()` 方法而不是 `useState()` 方法。`useReducer()` 方法提供了更多可能性，特别是允许使用一个将多个值分组在一起的状态，而不是像以前那样仅使用单个值。

现在，让我们看看当状态表示为一个对象（将多个属性分组）而不是单个值时，如何在 `useReducer()` 钩子中管理状态。

### 步骤 3：将 `state` 参数用作对象

`useReducer()` 方法使用的 `state` 参数通常是一个对象，而不是先前展示的简单变量。这允许你将多个响应式变量分组到同一个对象中，使用对象的属性。

我们可以调整之前的程序，使用一个形式为 `{ value1, value2, ... }` 的状态对象，而不是一个简单的变量 `value`。

让我们看看如何进行。`Counter` 组件被修改了：

*将 state 用作对象的 Counter 组件（文件 `src/Counter.js`）*

```
import { useReducer } from "react";
function Counter() {
const [state, dispatch] = useReducer(function(state, action) {
if (action == "INCR") state.value += 1;
if (action == "DECR") state.value -= 1;
return { ...state };   // 绝对不要写成 return state; !!!
}, {value : 0});
function incrValue() {
dispatch("INCR");
}
function decrValue() {
dispatch("DECR");
}
return (

value + 1
&nbsp;&nbsp;
value - 1
&nbsp;
=>
value = {state.value};

)
}
export default Counter;
```



# React 中的响应式变量与状态

响应式变量 `"value"` 的值现在以 `{ value }` 的形式存储在一个名为 `"state"` 的对象中。该状态对象仅包含 `"value"` 属性，因为我们在这里只管理这一个变量，但如有需要，它也可以包含其他属性。

请注意，状态通过 `{ value: 0 }` 这个对象进行初始化，并且对状态中 `"value"` 属性的访问，在所有地方都通过 `"state.value"` 来实现。

值得注意的一个有趣点是，reducer 返回了状态的新值，但它并非像人们可能想象的那样简单地执行 `"return state"`。实际上，当你编写 `"return state"` 时，你返回的是对 `state` 对象的一个引用（即它的内存地址），而该对象本身在这种情况下并未被修改（被修改的是该内存地址所指向的内容，即通过 `"state.value += 1"` 修改了内容，而地址本身并未改变）。

因此，为了让 React 意识到状态已发生更改（并刷新显示的组件），需要改变返回的状态对象的内存地址。这可以通过使用 `{ ...state }` 来实现，它会创建一个与 `state` 对象具有相同内容的新内存对象。

### 步骤 4：将 `"action"` 参数作为对象使用

目前，`"action"` 参数被用作字符串，例如 `"INCR"` 或 `"DECR"`。我们也可以将其用作一个对象，这将允许我们在使用 `dispatch()` 方法时提供额外的参数。

现在，我们假设 `"action"` 参数是一个对象。要执行的动作名称对应于该对象的 `"type"` 属性。使用 `"type"` 属性来包含要执行的动作名称是一种常见的做法。

让我们修改之前的 `Counter` 组件，使其将 `"action"` 作为一个对象 `{ type }` 来使用。

*将 `"action"` 作为对象使用的 Counter 组件（文件 `src/Counter.js`）*

```jsx
import { useReducer } from "react";
function Counter() {
const [state, dispatch] = useReducer(function(state, action) {
if (action.type == "INCR") state.value += 1;
if (action.type == "DECR") state.value -= 1;
return { ...state };   // 绝对不要写成 return state; !!!
}, {value : 0});
function incrValue() {
dispatch({type : "INCR"});
}
function decrValue() {
dispatch({type : "DECR"});
}
return (

value + 1
&nbsp;&nbsp;
value - 1
&nbsp;
=>
value = {state.value};

)
}
export default Counter;
```

我们验证一下 `Counter` 组件的工作方式与之前相同（参见图 4-20）。

![](img/611554_1_En_4_Fig20_HTML.jpg)

一张打开 React App 的 Firefox 浏览器截图。屏幕上显示的文字为：Counter hash 1 colon value plus 1 value minus 1 equal to greater than value equal to 2, Counter hash 2 colon value plus 1 value minus 1 equal to greater than value equal to 3。

**图 4-20** `useReducer()` hook 将 action 作为对象使用

将 action 作为对象传递的优势在于能够向 action 添加其他属性。例如，我们可以包含 `"value"` 属性来指示计数器的增减量。

因此，要将计数器增加 10 而不是 1，我们可以这样写 `dispatch({type: "INCR", value: 10})`。`Counter` 组件将被修改以使用 action 中这个新的 `"value"` 属性：

*在派发的 action 中使用 `"value"` 属性的 Counter 组件（文件 `src/Counter.js`）*

```jsx
import { useReducer } from "react";
function Counter() {
const [state, dispatch] = useReducer(function(state, action) {
if (action.type == "INCR") state.value += action.value;
if (action.type == "DECR") state.value -= action.value;
return { ...state };   // 绝对不要写成 return state; !!!
}, {value : 0});
function incrValue() {
dispatch({type : "INCR", value : 10});
}
function decrValue() {
dispatch({type : "DECR", value : 10});
}
return (

value + 1
&nbsp;&nbsp;
value - 1
&nbsp;
=>
value = {state.value};

)
}
export default Counter;
```

此时我们得到的屏幕显示如图 4-21 所示。

![](img/611554_1_En_4_Fig21_HTML.jpg)

一张打开 React App 的 Firefox 浏览器截图。屏幕上显示的文字为：Counter hash 1 colon value plus 1 value minus 1 equal to greater than value equal to 30, Counter hash 2 colon value plus 1 value minus 1 equal to greater than value equal to 20。

**图 4-21** 计数器每次增加或减少 10

每次点击其中一个按钮都会导致数值增加或减少 10。然而，如果按钮上显示的是 +10 而不是 +1，-10 而不是 -1，效果会更好。让我们使用变量 `"valueIncr"` 和 `"valueDecr"` 来保存递增和递减的步长。

*使用 `"valueIncr"` 和 `"valueDecr"` 变量来增加状态（文件 `src/Counter.js`）*

```jsx
import { useReducer } from "react";
function Counter() {
const valueIncr = 10;  // 每次递增 +10
const valueDecr = 10;  // 每次递减 -10
const [state, dispatch] = useReducer(function(state, action) {
if (action.type == "INCR") state.value += action.value;
if (action.type == "DECR") state.value -= action.value;
return { ...state };   // 绝对不要写成 return state; !!!
}, {value : 0});
function incrValue() {
dispatch({type : "INCR", value : valueIncr});
}
function decrValue() {
dispatch({type : "DECR", value : valueDecr});
}
return (

value + {valueIncr}
&nbsp;&nbsp;
value - {valueDecr}
&nbsp;
=>
value = {state.value};

)
}
export default Counter;
```

现在显示如下（图 4-22）。

![](img/611554_1_En_4_Fig22_HTML.jpg)

一张打开 React App 的 Firefox 浏览器截图。屏幕上显示的文字为：Counter hash 1 colon value plus 1 value minus 1 equal to greater than value equal to 10, Counter hash 2 colon value plus 1 value minus 1 equal to greater than value equal to negative 40。

**图 4-22** 按钮文本已更新

## 其他 Hooks

我们已经了解了 React 提供的主要 hooks，即 `useState()`、`useEffect()`、`useRef()`、`useContext()` 和 `useReducer()`。React 还提供了其他具有特定功能的 hooks。例如，`useCallback()` 用于在每次组件渲染时避免函数被重复创建，从而优化性能；而 `useMemo()` 则允许对计算开销大的结果进行记忆化处理，以提高性能。

此外，为了满足特定需求，还可以创建你自己的自定义 hook，我们现在就来解释一下。

## 创建你自己的自定义 Hook

一个 hook 本质上就是一个函数。建议将函数名以 `"use"` 开头，以便在我们的应用程序中快速区分出 hooks。

由于 hook 是一个函数，它可以接受 0 到 n 个参数，并返回所需的数据。通常，一个 hook 会返回一个数据数组，例如 `useState()` hook 返回一个响应式变量的值及其更新函数（简洁地写作 `[count, setCount]`）。

一个 hook 也可以使用其他 hook（包括 React 中定义的 hook 以及你已经创建好的 hook）。当然，hook 的主要规则（顺序调用）同样适用于我们的自定义 hook。

创建你自己的自定义 hook 的好处在于，可以更好地组织使用它的程序，并且能够在多个组件之间复用。

让我们通过几个示例来探讨如何创建和使用我们自己的自定义 hook。

### 步骤 1：创建一个限制计数器值的 Hook

我们想要创建一个能够限制计数器值的 hook。这些计数器与之前展示的类似，但现在它们有一个最大值，该值通过 `Counter` 组件的 `"max"` 属性传递。

当点击 `"value + 1"` 增加按钮时，如果达到了最大值，则会显示一条错误消息，并且增加操作将变得不可行。点击 `"value - 1"` 减少按钮则会移除错误消息并减少计数器的值。



### React 自定义 Hook 实现

#### 功能概述

使用该 Hook 的 `Counter` 组件的功能如下：当第一个计数器的值达到 5（`max` 属性的值）时，其下方会显示一条消息，并且该计数器会被锁定在该值（如图 4-23 所示）。

![Firefox 浏览器截图，显示 React App 界面](img/611554_1_En_4_Fig23_HTML.jpg)

屏幕上显示文本：`Counter hash 1 colon value + 1 value minus 1 equal to greater than value equal to 5, Message colon the maximum 5 is reached, Counter hash 2 colon value + 1 value minus 1 equal to greater than value equal to 0`。

**图 4-23** 第一个计数器显示消息并锁定在值 5

#### 修改组件

`App` 和 `Counter` 组件都需要修改。修改后的 `App` 组件如下，它为每个计数器添加了 `max` 属性：

*显示计数器的 App 组件（文件 src/App.js）*

```
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (

Counter#1 :

Counter#2 :

)
}
export default App;
```

`App` 组件使用了两个计数器。第一个计数器最多可增加到 5，第二个计数器最多可增加到 10。这是通过 `Counter` 组件的 `max` 属性实现的。

#### 创建 useCounterMax(max) Hook

现在我们将创建 `useCounterMax(max)` Hook，其中 `max` 表示计数器不应超过的最大值。我们将在 `useCounterMax.js` 文件中编写此 Hook。该文件稍后将导入到需要使用此 Hook 的组件中。

要创建此 Hook，我们需要问自己以下几个问题：它的参数是什么？它返回什么数据或功能？这些是你在创建自己的 Hook 时应始终考虑的问题。

以下是这两个问题的答案：

- Hook 的参数是要达到的最大值（`max` 参数）。
- Hook 返回的数据包括：
  - 计数器的当前值（存储在 `value` 变量中）
  - `value` 变量的递增函数（命名为 `incr()`）
  - `value` 变量的递减函数（命名为 `decr()`）
  - 可选的错误消息，当计数器值达到最大值时显示（存储在 `error` 变量中）

这四项数据将放在一个数组中，由 Hook 返回。

以下是 `useCounterMax.js` 文件中描述的 Hook：

*useCounterMax Hook（文件 src/useCounterMax.js）*

```
import { useState } from "react";
function useCounterMax(max) {
const [value, setValue] = useState(0);
function incr() {
if (value = max) error = `Message: the maximum (${max}) is reached`;
return [value, incr, decr, error];
}
export default useCounterMax;
```

Hook 使用 `useState()` Hook 创建了一个响应式变量 `value`。函数 `incr()` 和 `decr()` 被创建并修改 `value` 变量的值。与 `error` 变量关联的消息默认设置为空字符串 `""`，除非计数器值已达到最大值。最后，Hook 返回数组 `[value, incr, decr, error]`。该数组可在使用此 Hook 的组件中使用。

#### 在 Counter 组件中使用新 Hook

*使用 useCounterMax() Hook 的 Counter 组件（文件 src/Counter.js）*

```
import useCounterMax from "./useCounterMax";
function Counter({max}) {
if (!max) max = 5;  // If max is not specified, it defaults to 5
const [value, incr, decr, error] = useCounterMax(max);
function incrValue() {
incr();
}
function decrValue() {
decr();
}
return (

value + 1
&nbsp;&nbsp;
value - 1
&nbsp;
=>
value = {value};
{error}

)
}
export default Counter;
```

通过 JavaScript 的 `import` 语句将 Hook 导入到组件中。通过直接调用 `useCounterMax(max)` 来使用 Hook。此调用返回一个包含四个值的数组，顺序与 Hook 在返回数组中放置的顺序一致。然后这些返回的数据可以在我们的 `Counter` 组件中使用。

请注意，`useState()` Hook 不再直接在 `Counter` 组件中使用，而是通过我们创建的新 `useCounterMax()` Hook 来使用。

### 第二步：创建强制组件更新的 Hook

我们知道，当一个组件的响应式变量被修改或父组件更新时，该组件会更新。

有时强制组件更新是有用的。例如，之前使用 `useRef()` Hook 时，我们注意到更新 `useRef()` 返回的变量不会触发包含组件的刷新（参见“使用 useRef() Hook”部分）。在这种情况下，我们可以创建一个强制组件更新的新 Hook。

让我们重新审视之前使用以下 `App` 和 `Counter` 组件的示例。

原始的 `App` 组件如下：

*显示两个 Counter 组件的 App 组件（文件 src/App.js）*

```
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (

Counter#1 :

Counter#2 :

)
}
export default App;
```

`Counter` 组件如下：

*更新由 useState() 和 useRef() 定义的变量（文件 src/Counter.js）*

```
import { useState, useRef } from "react";
function Counter() {
const [value, setValue] = useState(0);
const valueRef = useRef(0);
function incrValue() {
setValue(value+1);
}
function incrRef() {
valueRef.current += 1;
}
return (

value + 1
&nbsp;=>
value = {value};
&nbsp;&nbsp;
ref + 1
&nbsp;=>
ref = {valueRef.current};
&nbsp;&nbsp;

)
}
export default Counter;
```

当我们运行应用程序并多次单击 `ref + 1` 按钮时，`ref` 引用的值不会随每次单击而更新。这是因为你需要单击 `value + 1` 按钮，该按钮会更新响应式变量 `value` 并触发组件的刷新（参见图 4-24）。

![Firefox 浏览器截图，显示 React App 界面](img/611554_1_En_4_Fig24_HTML.jpg)

屏幕上显示文本：`Counter hash 1 colon value + 1 = greater than value = 1, ref + 1 = greater than ref = 3, Counter hash 2 colon value + 1 = greater than value = 0, ref + 1 = greater than ref = 0`。

**图 4-24** 仅当 `value` 变量更新时，引用才会更新

我们希望添加一个新的 `Refresh` 按钮，该按钮更新显示的 `ref` 引用，而不修改响应式 `value` 变量。

例如，你可以多次单击 `ref + 1` 按钮，而不单击 `value + 1` 按钮。通常，`ref` 值不会随每次单击而修改，但单击 `Refresh` 按钮会自动更新它们（参见图 4-25）。

![React App 窗口截图](img/611554_1_En_4_Fig25_HTML.jpg)

屏幕上显示文本：`Counter hash 1 colon value + 1 = greater than value = 0, ref + 1 = greater than ref = 3, Counter hash 2 colon value + 1 = greater than value = 0, ref + 1 = greater than ref = 0`。左下角是刷新按钮。

**图 4-25** 通过单击 `Refresh` 按钮更新引用

为实现这一点，我们创建一个 Hook，命名为 `useForceUpdate()`。它返回函数 `forceUpdate()`，该函数允许我们更新调用它的组件。如果该组件包含其他组件，它们也会根据 React 的内部机制更新。

关于创建新 Hook 时需要考虑的问题：

- **参数是什么？** 此处不需要参数。
- **返回什么值？** 它返回 `forceUpdate()` 函数，该函数允许更新组件。



#### 现在让我们看看如何编写 `useForceUpdate()` 钩子的内容。

它返回的 `forceUpdate()` 函数应使用一个响应式变量，该变量在每次调用函数时都会被修改。当组件内的响应式变量被修改时，会触发 React 更新该组件（以及其中包含的任何子组件）。为此，我们使用一个简单的布尔型响应式变量，每次调用时将其取反：如果为 true，则设为 false；如果为 false，则设为 true。另一种方法是使用一个计数器，每次调用时递增，同样可以实现组件刷新。

*`useForceUpdate()` 钩子的说明（文件 `src/useForceUpdate.js`）*

```javascript
import { useState, useEffect } from "react";
function useForceUpdate() {
const [value, setBoolean] = useState(true);
function forceUpdate() {
setBoolean(!value);  // 反转响应式变量的值
}
return forceUpdate;
}
export default useForceUpdate;
```

该钩子现在在 `App` 组件中使用，通过点击“Refresh”按钮触发。

*在 App 组件中使用 `useForceUpdate()` 钩子（文件 `src/App.js`）*

```javascript
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import useForceUpdate from "./useForceUpdate.js";
function App() {
const forceUpdate = useForceUpdate();
function refresh() {
forceUpdate();
}
return (

Counter#1 :

Counter#2 :

Refresh

)
}
export default App;
```

`Counter` 组件保持不变。

### 第 3 步：创建用于获取响应式变量先前值的钩子

`useState()` 钩子允许我们了解响应式变量的当前值并设置其下一个值。然而，有时了解这个响应式变量的先前值会很有用。

例如，让我们在 `Counter` 组件中使用一个输入字段。该字段对应一个响应式变量，每次输入字符时都会修改它。响应式变量的先前值对应于输入最后一个字符之前的字段内容。例如，如果我们按顺序输入了字符“abcde”，那么该字段的先前值将是“abcd”。

我们在输入字段下方显示输入字段的先前内容（图 4-26）。

![](img/611554_1_En_4_Fig26_HTML.jpg)

一张 Firefox 浏览器截图，显示已打开的 React 应用。顶部菜单栏有 7 个选项，分别是文件、编辑、查看、历史记录、书签、工具和帮助。屏幕上的文字显示：当前值冒号 a b c d e，先前值冒号 a b c d。

**图 4-26** 显示输入字段的先前值

为此，我们创建 `usePreviousState(state)` 钩子，它返回与输入字段内容关联的响应式变量 `state` 的先前值。每次在输入字段中输入字符时，响应式变量 `state` 都会通过 `onChange` 事件被修改。

在描述 `usePreviousState()` 钩子的内容之前，让我们先看看如何在 `Counter` 组件中使用它。

*使用 `usePreviousState()` 钩子管理输入字段（文件 `src/Counter.js`）*

```javascript
import { useState, useRef } from "react";
import usePreviousState from "./usePreviousState";
function Counter() {
const [value, setValue] = useState("");    // 输入字段的当前内容
const prevValue = usePreviousState(value); // 输入字段的先前内容
function change(event) {
var value = event.target.value;
setValue(value);
}
return (

Current Value :  
Previous value : {prevValue}

)
}
export default Counter;
```

使用 `Counter` 组件的 `App` 组件如下：

*使用 `Counter` 组件的 App 组件（文件 `src/App.js`）*

```javascript
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (

)
}
export default App;
```

现在让我们编写 `usePreviousState(state)` 钩子的内容。为了存储 `state` 变量的先前值，我们使用通过 `useRef(state)` 获取的引用，它将记住这个值。使用引用而不是响应式变量来存储它，可以防止无限循环：实际上，如果我们通过创建一个新的响应式变量来记忆一个响应式变量，那么这个新响应式变量的创建会触发另一个的创建，如此反复，导致无限循环（这在本章前一节中已经解释过）。

*`usePreviousState(state)` 钩子的内容（文件 `src/usePreviousState.js`）*

```javascript
import { useRef } from "react";
function usePreviousState(state) {
var ref = useRef();
var oldValue = ref.current;
ref.current = state;
return oldValue;
}
export default usePreviousState;
```

变量 `ref.current` 保存着作为参数传入的响应式变量 `state` 的先前值。该值由钩子返回，然后 `state` 变量被更新为新值。

我们验证这能按照前面所述工作。然而，当尝试使用 Backspace 或 Delete 键清除字段内容时，会出现一个小问题。实际上，当擦除字段的所有内容后，最后一个字符仍然会保留在先前值的显示中（图 4-27）。

![](img/611554_1_En_4_Fig27_HTML.jpg)

一张 Firefox 浏览器截图，显示已打开的 React 应用。顶部菜单栏有 7 个选项，分别是文件、编辑、查看、历史记录、书签、工具和帮助。屏幕上的文字显示：当前值冒号，后跟一个空的输入框。进一步文字显示：先前值冒号 a。

**图 4-27** 先前值的最后一个字符没有被擦除

问题源于当输入字段为空时，我们第二次按下 Backspace 或 Delete 键时，`Counter` 组件不会更新。实际上，与该字段关联的响应式变量 `value` 不再被修改，因为它的值已经是空字符串。然而，只有响应式变量的修改才会触发组件更新。

为了解决这个问题，让我们使用前面提到的 `useForceUpdate()` 钩子。这个钩子通过其返回的方法 `forceUpdate()` 实现组件更新。当输入过程中按下 Backspace 或 Delete 键时，我们应该调用这个方法。为此，我们将在输入字段内使用新的 `onKeyDown` 事件。

*在 `onKeyDown` 事件期间使用 `useForceUpdate()` 钩子（文件 `src/Counter.js`）*

```javascript
import { useState, useRef } from "react";
import usePreviousState from "./usePreviousState";
import useForceUpdate from "./useForceUpdate";
function Counter() {
const [value, setValue] = useState("");    // 输入字段的当前内容
const prevValue = usePreviousState(value); // 输入字段的先前内容
const forceUpdate = useForceUpdate();
function change(event) {
var value = event.target.value;
setValue(value);
}
function keydown(event) {
if (event.key == "Backspace" || event.key == "Delete") forceUpdate();
}
return (

Current Value :  
Previous value : {prevValue}

)
}
export default Counter;
```

我们验证当输入字段为空时，第二次按下 Backspace 键后，先前值会被重置为 `""`（空）（图 4-28）。

![](img/611554_1_En_4_Fig28_HTML.jpg)

一张 Firefox 浏览器截图，显示已打开的 React 应用。顶部菜单栏有 7 个选项，分别是文件、编辑、查看、历史记录、书签、工具和帮助。屏幕上的文字显示：当前值冒号，后跟一个空的输入框。进一步文字显示：先前值冒号，没有值。

**图 4-28** 如果输入字段为空，现在先前值会被擦除



### 第四步：创建用于从服务器获取数据的 Hook

这里有一个非常实用的 Hook，它能实现与任何服务器的通信。我们将使用 JavaScript 中的 `fetch(url)` 方法，该方法允许我们根据提供的 URL 参数从服务器检索数据。这个名为 `useFetch(url)` 的 Hook，其目的是从服务器获取数据并将其提供给请求的组件。作为示例，我们将使用 [`https://restcountries.com`](https://restcountries.com) 服务器提供的服务。URL [`https://restcountries.com/v3.1/all`](https://restcountries.com/v3.1/all) 允许我们获取关于全球不同国家的 JSON 格式详细信息。

在图 4-29 中，我们展示了这个 URL，它可以让我们查看该服务返回的第一个国家的特征——此处是巴巴多斯。当你使用此 URL 时，巴巴多斯可能不是显示的第一个国家，因为自那以后服务器的国家显示顺序可能已更改。

要以图 4-29 所示的格式显示结果，在 Firefox 中，请点击 `Raw Data` 选项卡，然后点击 `Pretty Print` 按钮。

![](img/611554_1_En_4_Fig29_HTML.jpg)

Firefox 浏览器的截图，打开了一个链接 `https://restcountries.com/v3.1/all` 服务。顶部菜单栏有 7 个选项。下方是 3 个选项：`JSON`、`Raw Data` 和 `Headers`。`Raw Data` 已被选中。屏幕上有一段 JavaScript 代码。

**图 4-29** 使用 [`https://restcountries.com/v3.1/all`](https://restcountries.com/v3.1/all) 服务

要在我们的 React 程序中使用 `useFetch()` Hook，我们将通过 `Countries` 组件来实现，该组件会根据我们的需求逐步开发。`Countries` 组件在 `App` 组件中使用（取代之前的 `Counter` 组件）：

*使用 Countries 组件的 App 组件（文件 `src/App.js`）*

```
import logo from './logo.svg';
import './App.css';
import Countries from "./Countries.js";
function App() {
  return (

  )
}
export default App;
```

现在，我们来描述 `useFetch(url)` Hook，它允许我们检索指定 URL 提供的数据，并返回该数据或一个错误。此 Hook 的返回值是一个包含数据（`data`）或错误（`error`）的元组 `[data, error]`。如果这两个元素不存在，它们都会被设置为 `null`。`useFetch.js` 文件概述了 `useFetch()` Hook：

*useFetch() Hook（文件 `src/useFetch.js`）*

```
import { useState, useEffect } from "react";
const useFetch = function(url) {
  const [data, setData] = useState("");
  const [error, setError] = useState("");
  useEffect(function() {
    fetch(url)
      .then((res) => res.text())
      .then((data) => setData(data.toString()))
      .catch((err) => setError(err.toString()))
      ;
  }, [url]);
  return [data, error];
};
export default useFetch;
```

首先，解释一下 `fetch(url)` 方法。它返回一个 `Promise` 对象，允许调用第一个 `then()` 方法。`res.text()` 方法也返回一个 `Promise` 对象，允许调用第二个 `then()` 方法。末尾指定的 `catch()` 方法用于处理错误。

接下来，解释这里使用的两个响应式变量 `data` 和 `error`。为什么在这种情况下要使用响应式变量？假设我们不使用响应式变量。`fetch()` 方法会发起一个服务器调用，该调用在一定的延迟后返回数据或错误。如果 `useFetch()` 方法返回的变量不是响应式的，那么返回的值将是初始值，而不是从服务器响应中获取的值（因为后者在 `useFetch()` 函数返回这些值之后才到达）。虽然服务器数据最终会到达，但使用这些数据的组件不会看到它们的修改，因为相关的变量不是响应式的。如果返回的变量是响应式的，那么它们后续的修改会被使用它们的组件所考虑，从而导致组件中从服务器获取的数据得到更新。

最后，解释为什么使用 `useEffect()` Hook。它允许我们将 `fetch(url)` 函数的执行条件设置为依赖于 `url` 参数的修改。如果使用 `useFetch(url)` 的组件被刷新，`fetch()` 方法将不会再次使用，因为 `url` 参数保持不变。

现在，我们来编写使用 `useFetch()` Hook 的 `Countries` 组件。

*使用 useFetch() Hook 的 Countries 组件（文件 `src/Countries.js`）*

```
import useFetch from "./useFetch";
function Countries() {
  const [data, error] = useFetch("https://restcountries.com/v3.1/all");
  return (
    <div>
      { (!error && !data) ? <p>Waiting</p> :
        (error ? <p>{error}</p> : <p>{data}</p>)
      }
    </div>
  )
}
export default Countries;
```

如果变量 `data` 和 `error` 为空，则显示消息 `“Waiting”`。否则，显示 `error` 返回的错误消息，或 `data` 返回的数据。如前所述，`data` 和 `error` 变量在 `useFetch()` Hook 中是响应式的，这使得使用此 Hook 的 `Countries` 组件能够受益于它们的响应性，并在值发生变化时显示这些变化。

启动程序后，将显示图 4-30 中的屏幕。

![](img/611554_1_En_4_Fig30_HTML.jpg)

Firefox 浏览器的截图，打开了 React App。顶部菜单栏有 7 个选项：文件、编辑、查看、历史、书签、工具和帮助。右上角是最小化、最大化和关闭按钮。屏幕上的文字显示为 `Waiting`。

**图 4-30** 程序正在等待来自服务器的数据

当从服务器收到数据时，它将替代等待消息显示出来（图 4-31）。

![](img/611554_1_En_4_Fig31_HTML.jpg)

Firefox 浏览器的截图，打开了 React App。顶部菜单栏有 7 个选项：文件、编辑、查看、历史、书签、工具和帮助。右上角是最小化、最大化和关闭按钮。屏幕上显示了一段代码。

**图 4-31** 已从服务器收到数据

我们已经了解了如何从服务器获取信息。现在来看看如何在显示的页面上格式化这些信息。

### 第五步：创建用于数据格式化的 Hook

之前，服务器返回的信息直接以 JSON 字符串的形式显示在 HTML 页面上，没有任何格式。现在，我们只想按国家名称的字母顺序显示每个国家的名称。为此，我们创建一个名为 `useCountries()` 的新 Hook。这个新 Hook 将使用之前的 `useFetch()` Hook。它将直接在 `Countries` 组件中使用，取代 `useFetch()`。

*useCountries() Hook（文件 `src/useCountries.js`）*


```javascript
import useFetch from "./useFetch";
const useCountries = function() {
  const [data, error] = useFetch("https://restcountries.com/v3.1/all");
  var countries;
  if (data) {
    countries = JSON.parse(data).map(function(elem) {
      return elem.name.common;
    });
    countries = countries.sort((n1, n2) => (n1 > n2));
  }
  return countries;
};
export default useCountries;
```

`JSON.parse()`方法允许我们将字符串转换为 JSON 格式对象，在本例中是一个元素数组。`map()`方法使我们能够遍历该数组中的元素，并返回每个国家的名称（记录在每个元素的`name.common`属性中）。返回的名称数组随后使用`sort()`方法按字母顺序排序。最后，该数组由 Hook 返回，供`Countries`组件使用。

使用新 Hook 的`Countries`组件如下所示：

*使用`useCountries()`Hook 的`Countries`组件 (文件 `src/Countries.js`)*

```javascript
import useCountries from "./useCountries";
import { Fragment } from "react";
function Countries() {
  const countries = useCountries();
  return (
    <div>
      { (!countries) ? <p>Waiting</p> :
        (
          <ul>
            {
              countries.map(function(name, index) {
                return <li key={index}>{name}</li>
              })
            }
          </ul>
        )
      }
    </div>
  )
}
export default Countries;
```

当国家列表被传递到浏览器后，它们会按字母顺序显示在 HTML 页面上（图 [4-32]）。

![Firefox 浏览器中打开的 React App 截图。屏幕显示了一个包含 12 个国家的列表。这些国家是：阿富汗、阿尔巴尼亚、阿尔及利亚、美属萨摩亚、安道尔、安哥拉、安圭拉、南极洲、安提瓜和巴布达、阿根廷、亚美尼亚、阿鲁巴和澳大利亚。](img/611554_1_En_4_Fig32_HTML.jpg)

**图 4-32** 按字母顺序显示的国家列表

现在，让我们看看如何通过允许根据国家名称进行筛选来进一步增强`Countries`组件。

### 步骤 6: 创建一个筛选显示数据的 Hook

我们的目标是改进`useCountries()`Hook，使其能够接收一个字符串参数，该字符串应包含在要显示的国家的名称中。为此，我们在国家列表上方使用一个输入字段。当我们在输入字段中键入时，国家列表会更新，仅显示那些名称包含所键入字符串的国家（见图 [4-33]）。

![Firefox 浏览器中打开的 React App 截图。屏幕上的文字显示“Pays colon f r”。屏幕还显示了一个包含 6 个国家的列表。这些国家是：中非共和国、法国、法属圭亚那、法属波利尼西亚、法属南部和南极领地以及南非。](img/611554_1_En_4_Fig33_HTML.jpg)

**图 4-33** 包含字符串“fr”的国家列表

`useCountries()`Hook 被修改为使用参数`name`，该参数将用于筛选出包含由`name`参数指定字符串的国家名称。

*`useCountries(name)`Hook (文件 `src/useCountries.js`)*

```javascript
import useFetch from "./useFetch";
const useCountries = function(name) {
  const [data, error] = useFetch("https://restcountries.com/v3.1/all");
  var countries;
  if (data) {
    countries = JSON.parse(data).map(function(elem) {
      return elem.name.common;
    });
    countries = countries.sort((n1, n2) => (n1 > n2));
    if (name) countries = countries.filter((n) => n.toUpperCase().includes(name.toUpperCase()));
  }
  return countries;
};
export default useCountries;
```

在 JavaScript 的`Array`类上定义的`filter()`方法允许我们仅保留`countries`数组中包含指定`name`字符串的国家名称。为避免大小写问题，在比较前会将国家名称转换为大写。

`Countries`组件使用 Hook 提供的`name`参数。这个`name`参数在`Countries`组件的属性中指定。`name`参数将通过`App`组件传递给`Countries`组件，`App`组件负责显示`Countries`组件。

*使用`name`属性的`Countries`组件 (文件 `src/Countries.js`)*

```javascript
import useCountries from "./useCountries";
import { Fragment } from "react";
function Countries({name}) {
  const countries = useCountries(name);
  return (
    <div>
      { (!countries) ? <p>Waiting</p> :
        (
          <ul>
            {
              countries.map(function(name, index) {
                return <li key={index}>{name}</li>
              })
            }
          </ul>
        )
      }
    </div>
  )
}
export default Countries;
```

现在，我们需要修改`App`组件，以允许输入要显示的国家名称中的字母。我们在`App`组件的 JSX 代码中插入一个`<input>`元素。

*实现国家名称筛选功能的`App`组件 (文件 `src/App.js`)*

```javascript
import logo from './logo.svg';
import './App.css';
import Countries from "./Countries.js";
import { useState } from "react";
function App() {
  const [name, setName] = useState("");
  function change(event) {
    var value = event.target.value;
    setName(value);
  }
  return (
    <div>
      <p>Country:</p>
      <input type="text" value={name} onChange={change} />
      <Countries name={name} />
    </div>
  )
}
export default App;
```

我们在`App`组件中创建了新的响应式变量`name`。它被传递给`Countries`组件的属性。由于这个变量是响应式的，每当它的值发生变化时，`Countries`组件都会更新，因为这个响应式变量被传递给了它。

## 结论

我们 React 学习之旅的第四天专注于 Hook 的使用。我们学习了如何使用 Hook 来更有效地管理状态和组件生命周期。Hook 是在 React 中管理状态和组件生命周期的强大工具。我们现在有能力使用 Hook 来让我们的代码更简洁、更高效、更易于维护。我们已准备好继续我们的 React 学习之旅，并利用积累的所有知识，进一步探索这个令人兴奋的 JavaScript 库所提供的可能性，以创建一个任务列表管理应用。

