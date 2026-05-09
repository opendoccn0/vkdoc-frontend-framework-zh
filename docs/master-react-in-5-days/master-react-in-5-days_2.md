# 第 2 步：`index.html` 文件的内容

以下是应用程序 `public` 目录下 `index.html` 文件的内容，我们已突出显示了 `<div>` 元素：

*文件：`public/index.html`*

```
<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="utf-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1" />
    <meta name="theme-color" content="#000000" />
    <meta
      name="description"
      content="Web site created using create-react-app"
    />
    <title>React App</title>
  </head>
  <body>
    <noscript>You need to enable JavaScript to run this app.</noscript>
    <div id="root"></div>
    <!--
      This HTML file is a template.
      If you open it directly in the browser, you will see an empty page.

      You can add webfonts, meta tags, or analytics to this file.
      The build step will place the bundled scripts into the <body> tag.

      To begin the development, run `npm start` or `yarn start`.
      To create a production bundle, use `npm run build` or `yarn build`.
    -->
  </body>
</html>
```

## 第 3 步：`App.js` 文件的内容

现在，让我们查看一下 `App.js` 文件的内容，该文件对应着 `App` 组件。这个组件随后会以 JSX 中的 `<App />` 形式被使用（详见 `src/index.js`）。

*App 组件（文件 `src/App.js`）*

```
import logo from './logo.svg';
import './App.css';

function App() {
  return (
    <div className="App">
      <header className="App-header">
        <img src={logo} className="App-logo" alt="logo" />
        <p>
          Edit <code>src/App.js</code> and save to reload.
        </p>
        <a
          className="App-link"
          href="https://reactjs.org"
          target="_blank"
          rel="noopener noreferrer"
        >
          Learn React
        </a>
      </header>
    </div>
  );
}

export default App;
```

我们来描述一下前述 `App` 组件的内容。它对应一个返回 JSX 代码的 `App()` 函数。当 `App` 组件被渲染时，这些 JSX 代码会被转换为 HTML 代码。`App()` 函数在模块末尾被导出，这使得其他使用它的模块（尤其是在前面看到的 `index.js` 中）可以访问它。

这里我们可以看到，一个 React 组件就是一个简单的 JavaScript 函数，它返回在组件显示时将会被渲染的 JSX 代码。

现在，我们简要解释一下 React 中的 JSX 语法。由于这是 React 中一个非常重要的主题，下一章也将完全致力于此。

## React 中的 JSX 语法

React 中的 JSX 语法允许你以一种熟悉且富有表现力的方式，通过结合 JavaScript 和 HTML 来编写 UI 元素。这使得在 React 中创建 UI 变得更简单、更易读。

术语 JSX 代表 JavaScript 和 XML。这里使用的 XML 元素可以是使用 XML 语法编写的传统 HTML 元素，也可以是我们自己创建的 React 组件。

在 JSX 中，你可以像编写 HTML 代码一样编写 UI 元素，但你也可以在这些元素中嵌入 JavaScript 代码。这意味着你可以创建自定义组件、管理应用逻辑和状态、以及使用 JavaScript 与数据交互，同时使用熟悉的语法来构建你的 UI。

以下是一个 React 中 JSX 的示例：

*文件：`App.js`*

```
import React from "react";

function App() {
  const name = "John Doe";
  const greeting = <h1>Hi, {name}!</h1>;

  return (
    <div>
      {greeting}
      <p>This is an example of JSX code in React.</p>
      <button onClick={() => alert('Clicked!')}>Click</button>
    </div>
  );
};

export default App;
```

在这个例子中，我们有一个函数式组件 `App`，它使用 JSX 定义了用户界面的结构，这里对应于函数返回的 `<div>` 元素。我们还使用 JavaScript 变量（例如 `name`）来动态生成用户界面中的内容。JSX 代码中使用的 JavaScript 变量用花括号（如 `{name}`）括起来，以指示这是我们想要计算的 JavaScript 语句。

然后，JSX 代码会被转换为纯 JavaScript 代码，以便在浏览器中执行。这意味着 JSX 代码最终被解释为创建 UI 元素的 React 函数调用。

JSX 代码在 React 生态系统中被广泛使用，因为它提供了一种便捷且简洁的方式来创建用户界面，同时利用 JavaScript 的强大功能来管理应用逻辑和状态。

JSX 代码包括前面展示的传统 HTML 元素，但也可能涉及 React 组件。现在，让我们看看如何按照此模式创建自己的 React 组件。

## 创建第一个 React 组件

我们想要创建一个 `Counter` 组件，该组件能够每秒自动显示一个递增的计数器。该组件将以 `<Counter />` 的形式被使用。我们将逐步学习如何创建这个组件。

`App.js` 文件被修改为显示 `Counter` 组件，该组件以 JSX 中的 `<Counter />` 形式被使用。`Counter` 组件将在 `Counter.js` 文件中定义，该文件与 `App.js` 文件位于相同的 `src` 目录下。

以下是 `App.js` 和 `Counter.js` 文件的描述：

*App 组件（文件 `src/App.js`）*

```
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";

function App() {
  return (
    <div className="App">
      <Counter />
    </div>
  );
}

export default App;
```

*Counter 组件（文件 `src/Counter.js`）*

```
function Counter() {
  var count = 0;

  return (
    <>
      <p>The counter is set to: {count}</p>
    </>
  )
}

export default Counter;
```

我们可以对 `Counter` 组件的代码进行两个（重要的）观察：

*   我们使用了一个空元素 `<>`，没有在其中指定任何标签。这个元素以 `</>` 结尾，它允许我们在其中分组一个或多个 HTML 元素或 React 组件。提供的（作为函数返回值的）JSX 代码必须是格式良好的，这意味着它应该有一个包裹其他元素的根元素。我们本来可以使用 `<div>` 作为根元素，但这会产生一个不必要的、不需要存在的 `<div>` 元素。使用 `<>` 的好处是，这个元素不会被插入到 DOM 树中，这与 `＜div＞` 不同，如果使用后者，它会被插入。

*   我们使用了花括号 `{}` 表示法，这里用于将 `count` 变量的值显示为 `{count}`。React 使用这种表示法在返回的 JSX 代码中编写 JavaScript 表达式。这里，我们使用 `{count}` 来获取 `count` 变量的值，但我们也可以使用 `{count+10}`，因为 `count+10` 也是一个 JavaScript 表达式。

让我们也修改一下 `App.css` 文件，该文件包含了应用中定义的样式。我们将现有行替换为以下内容：

*应用样式（文件 `src/App.css`）*

```
body {
  margin:10px;
}
```

在 HTML 页面周围指定了 10px 的外边距，以确保显示的文本不会太靠近窗口边缘。

新的页面将直接在浏览器中通过 URL `http://localhost:3000` 显示。在窗口下方（按 F12 键），会显示控制台，允许您查看由我们程序中的 `console.log()` 显示的文本，以及任何信息或错误消息（见图 1-9）。

![](img/611554_1_En_1_Fig9_HTML.jpg)

一张 React 应用窗口的截图。计数器设置为 0。Components, Profiler, Network, Style Editor, Performance, Memory, Storage, Accessibility, 和 Application。选项列在 Debugger 标签下。

**图 1-9** `Counter` 组件的显示

控制台中显示了一条有用的提示，建议下载 React DevTools 工具，它允许您在显示的页面上可视化 React 组件。

让我们点击控制台中提供的链接，并在使用的浏览器中安装此工具。



### 第一步：安装 React DevTools

React 使用一组特定工具（称为 React DevTools）来协助开发 React 应用程序。

一旦安装了 React DevTools（点击控制台中显示的先前链接即可安装），控制台窗口将多出两个标签页（`Components` 和 `Profiler` 标签页）（见图 1-10）。

![](img/611554_1_En_1_Fig10_HTML.jpg)

React 应用窗口截图。计数器设置为 0。显示了 Components、Profiler、Network、Style Editor、Performance、Memory、Storage、Accessibility 和 Application 等选项，均列在 Debugger 标签页下。

图 1-10

使用 React DevTools

让我们从列表中选择 `Components` 标签页。将显示应用程序中使用的 React 组件的描述。可以在那里找到 `App` 和 `Counter` 的组件层级结构。这在应用程序调试期间特别有用（见图 1-11）。

![](img/611554_1_En_1_Fig11_HTML.jpg)

React 应用窗口截图。计数器设置为 0。Component 标签页被高亮显示。底部屏幕显示了一些编程代码。

图 1-11

React DevTools 中组件的显示

让我们继续编写程序。现在我们需要增加显示的计数器，它当前仍为 0。为此，我们将使用 JavaScript 的 `setInterval()` 函数。

在下面的例子中，我们要编写的代码可能并非在了解 React 内部工作原理后直接写出的那种代码。然而，我们采取的循序渐进的方法将帮助我们逐步探索并理解 React 的工作方式。

### 第二步：使用 setInterval() 增加计数器

JavaScript 的 `setInterval(callback, timeout)` 函数允许我们按固定时间间隔触发一个进程。要执行的进程在作为参数传递给该函数的 `callback` 函数中指定。除非调用 `clearInterval()` 函数来停止重复的进程，否则该进程会每隔 `timeout` 毫秒执行一次。

*使用 `setInterval()` 增加计数器（文件 `src/Counter.js`）*

```
function Counter() {
  var count = 0;
  setInterval(function() {
    count++;
    console.log("count =", count);
  }, 1000);
  return (
    <div>
      The counter is set to: {count}
    </div>
  )
}
export default Counter;
```

让我们在浏览器中运行这个程序，并显示控制台窗口以查看计数器的值。该计数器值也通过表达式 `{count}` 显示在 HTML 页面上（见图 1-12）。

![](img/611554_1_En_1_Fig12_HTML.jpg)

React 应用窗口截图。计数器设置为 0。Console 标签页被高亮显示。底部屏幕显示 Count = 1, Count = 2, Count = 3, Count = 4, 以及 Count = 5。

图 1-12

增加计数器

控制台中每一行都显示两次，因此控制台中每行右侧显示数字 2。这是由于使用了 React 的严格模式，即在 `index.js` 文件中使用了 `<React.StrictMode>` 标签。要停止使用此严格模式，只需移除 `index.js` 文件中包裹 `<App/>` 标签的 `<React.StrictMode>` 标签。

我们在 `index.js` 文件中移除 `<React.StrictMode>` 标签，文件内容如下：

*文件 `src/index.js`*

```
import React from 'react';
import ReactDOM from 'react-dom/client';
import './index.css';
import App from './App';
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

现在让我们观察浏览器窗口和控制台中显示的值。我们可以看到计数器的值在控制台中递增，但浏览器窗口中的显示仍为 0。

这很正常。要在显示的页面中更改 `count` 变量的值，必须将 `count` 变量定义为一个响应式变量。组件渲染后，只有响应式变量才能在显示中被修改。

为此，React 使用了一个称为“状态（state）”的概念。组件中的状态代表了该组件中定义的响应式变量集合。

要在组件中定义响应式变量，我们使用 React 中定义的 `useState()` 方法。现在让我们看看如何在组件中使用 `useState()` 方法。



### 第三步：在组件中使用 `useState()` 方法

`useState()` 方法允许我们定义一个响应式变量。响应式变量用于在 HTML 页面中显示某个值，并且由于该变量是响应式的，后续可以在显示过程中对其进行修改。

在程序中修改响应式变量的值将自动更新其显示内容。请注意，如果变量不是响应式的，更改其值并不会影响显示内容。

当组件中的响应式变量被修改时，整个组件会重新渲染。从修改响应式变量到重新渲染组件之间的延迟由 React 管理，虽然延迟非常短，但并非瞬间完成。

显示过程中响应式变量的修改是在我们之前提到的协调（reconciliation）过程中进行的。

用于定义响应式变量的 `useState()` 方法被称为“钩子”。我们稍后会看到 React 还定义了其他在我们的程序中很有用的钩子。

要在组件中使用 `useState()` 方法，只需从 React 定义的 `"react"` 模块中导入它即可。`useState()` 方法确实是由标准的 `"react"` 模块导出的，并且可以在组件中使用。

*使用 `useState()` 方法（文件 `src/Counter.js`）*

```
import { useState } from "react";
function Counter() {
const [count, setCount] = useState(0);
setInterval(function() {
setCount(count+1);
console.log("count =", count);
}, 1000);
return (

计数器设置为：{count}

)
}
export default Counter;
```

现在让我们解释一下前面的代码：

`import` 语句用于访问定义在 `"react"` 模块中的 `useState()` 方法。

`useState(initValue)` 方法用于定义一个初始值为 `initValue` 的响应式变量。`useState()` 方法返回一个包含两个值的数组：

-   第一个值对应响应式变量的名称。在这个例子中，响应式变量将被命名为 `count`，其初始值将是 `useState(0)` 调用参数中指定的值，即 `0`。
-   第二个值对应响应式变量的更新函数。该更新函数将被命名为 `setCount()`。因此，我们将使用这个更新函数，而绝不要使用像 `count = count + 1` 这样的简单赋值，这无法在 React 中正常工作。这就是为什么即使 `"count"` 变量增加了，之前的显示也没有变化的原因。

总而言之，`"count"` 变量是只读的。它只能通过 `setCount(newValue)` 函数进行修改。这使得 React 能够更新显示的组件，而直接更新 `"count"` 变量则无法实现这一点。

请注意，在编写 `[count, setCount] = useState(0)` 这条语句时，这其实是 JavaScript 的一种简写方式（称为数组解构）。这种简写是表达以下三行指令的一种更简洁的方式：

如果不使用数组解构来处理 `useState()`，你也可以编写如下代码：

*等同于 `const [count, setCount] = useState(0);`*

```
const stateCount = useState(0);
const count = stateCount[0];
const setCount = stateCount[1];
```

显然，使用 JavaScript 允许的数组解构比上面几行代码更简单、更快捷。

变量名（此处的 `count`）和更新函数名（此处的 `setCount`）是任意的，由开发者选择。通常的惯例是将更新函数命名为 `"set"` 后跟响应式变量的名称。

再次注意，现在 `"count"` 变量的递增是通过 `setCount(count+1)` 执行的。如果你写成 `count++`（或 `count=count+1`），它仍然不会生效，因为显示组件的更新将不会执行。

让我们看看在浏览器窗口和控制台中得到的结果（图 1-13）。

![](img/611554_1_En_1_Fig13_HTML.jpg)

React 应用窗口截图。计数器设置为 0。控制台选项卡高亮显示。底部屏幕显示 Count = 0、Count = 1 和 Count = 2。

**图 1-13** 使用 `useState()`

一段时间后，观察到显示出现故障，这也可以从控制台中 `"count"` 变量值的重复显示看出来。

实际上，`setCount()` 函数更新了响应式变量，从而触发了 `Counter` 组件的重新显示。

每次修改响应式变量 `"count"` 时，`Counter` 组件都会更新，并且 `Counter()` 函数会再次执行。这导致了通过执行 `setInterval()` 指令启动一个新的计时器。

结果，`setInterval()` 函数再次被执行，导致计数器同时被多次显示。在响应式变量 `"count"` 被更新之前，应该清除由 `setInterval()` 设置的计时器。该计时器将在下一次组件显示时重新启动。

React 提供了一种在组件初始化结束时（首次显示）或每次更新前后（后续显示，即组件的响应式变量被修改时）执行处理的方法。我们使用 `useEffect()` 方法（React 定义的新钩子）来实现这一点。接下来，让我们看看如何在我们的示例中使用 `useEffect()`。



### 第四步：在组件中使用 `useEffect()` 方法

React 定义的 `useEffect(callback)` 方法允许你将一组指令组合在一起，在组件的每次显示时执行：

-   要么在首次显示时
-   要么在后续更新时，即当 `useState()` 定义的反应变量被修改时

需要在每次组件更新时执行的操作，在作为 `useEffect()` 参数的回调函数中指定。

此外，`useEffect()` 方法允许在每次显示之前（即组件更新之前）执行一个操作。这正是我们这里感兴趣的，因为我们需要在更新 HTML 页面中的计数器之前清除计时器。

要在每次组件更新之前执行一个操作，只需要让 `useEffect()` 方法返回一个回调函数。`useEffect()` 返回的回调函数中指定的操作将在每次组件更新之前执行。

让我们使用 `useEffect()` 方法在每次计数器显示之前清除计时器。

*使用 `useEffect()` 方法（文件 `src/Counter.js`）*

```
import { useState, useEffect } from "react";
function Counter() {
const [count, setCount] = useState(0);
useEffect(function() {
var timer = setInterval(function() {
setCount(count+1);
console.log("count =", count);
}, 1000);
// 如果 useEffect() 返回一个函数，
// 它允许在每次组件更新之前执行一个操作
return function() {
clearInterval(timer);
}
});
return (

计数器设置为: {count}

)
}
export default Counter;
```

让我们解释一下之前的代码行：

`useEffect()` 方法从 `"react"` 模块中导入，使其可以在组件中使用。

我们将 `setInterval()` 方法嵌入到 `useEffect(callback)` 方法的回调函数中。我们获取 `setInterval()` 返回的计时器值，以便在 `clearInterval(timer)` 函数调用中使用这个计时器参数。

请注意，`clearInterval()` 函数是在 `useEffect()` 返回的回调函数中使用的。这确保了计时器在组件更新之前被清除。在随后的组件更新中，计时器将被重新激活。

让我们验证计数器现在是否正常工作（参见图 1-14）。

![](img/611554_1_En_1_Fig14_HTML.jpg)

React 应用窗口截图。计数器设置为 0。控制台选项卡被高亮显示。底部屏幕显示 Count = 0, Count = 1, Count = 2, Count = 3, Count = 4, Count = 5, Count = 6, Count = 7, Count = 8, 以及 Count = 9。

**图 1-14** 使用 `useEffect()`

计数器逐渐递增。但是，页面上显示的值（此处为 10）与控制台中显示的值（此处为 9）之间存在差异。这是因为使用 `setCount(value)` 语句更新反应变量 `"count"` 不是立即的，而是异步的。

我们可以通过在 `useEffect()` 函数内连续两次更新 `"count"` 的值来验证这一点。

*在 `useEffect()` 中双重递增 `"count"`（文件 `src/Counter.js`）*

```
import { useState, useEffect } from "react";
function Counter() {
const [count, setCount] = useState(0);
useEffect(function() {
var timer = setInterval(function() {
setCount(count+1);  // 第一次递增
setCount(count+1);  // 第二次递增
console.log("count =", count);
}, 1000);
// 如果 useEffect() 返回一个函数，
// 它允许在每次组件更新之前执行一个操作
return function() {
clearInterval(timer);
}
});
return (

计数器设置为: {count}

)
}
export default Counter;
```

人们可能期望计数器每秒递增 2。然而，如图 1-15 所示，计数器只递增了 1。

![](img/611554_1_En_1_Fig15_HTML.jpg)

React 应用窗口截图。计数器设置为 0。控制台选项卡被高亮显示。底部屏幕显示 Count = 0, Count = 1, Count = 2, Count = 3, Count = 4, 以及 Count = 5。

**图 1-15** 计数器每秒递增 1 而不是 2

递增 1 而不是 2 的原因是，在第二次调用 `setCount()` 时，我们使用的 `"count"` 变量值不是最新的更新值。因此，第二次递增使用的 `"count"` 值不是第一次递增更新后得到的结果，而是回调函数初始化时得到的值。

为了处理这些需要反应变量最新值的情况，我们使用 `setCount()` 的另一种形式，它接受一个回调函数作为参数，形式为 `setCount(callback)`，而不是 `setCount(value)` 形式。回调函数的形式是 `callback(value)`，其中 `value` 是变量的当前值。回调函数应返回变量的新值（根据传入的当前 `value` 计算得出）。

我们这样写：

*使用 `setCount(callback)` 函数（文件 `src/Counter.js`）*

```
import { useState, useEffect } from "react";
function Counter() {
const [count, setCount] = useState(0);
useEffect(function() {
var timer = setInterval(function() {
// 不要这样写：
// setCount(count+1);  // 第一次递增
// setCount(count+1);  // 第二次递增
// 我们这样写：
setCount((count)=>count+1);  // 第一次递增
setCount((count)=>count+1);  // 第二次递增
console.log("count =", count);
}, 1000);
// 如果 useEffect() 返回一个函数，
// 它允许在每次组件更新之前执行一个操作
return function() {
clearInterval(timer);
}
});
return (

计数器设置为: {count}

)
}
export default Counter;
```

这里回调函数的 `"count"` 参数代表 `"count"` 变量的当前值。这里的回调函数返回 `count+1`。这个返回值在第二次调用 `setCount()` 时被使用，因此第二次调用使用的是第一次调用 `setCount()` 期间更新的值。

我们可以在图 1-16 中看到，现在计数器每秒递增 2。

![](img/611554_1_En_1_Fig16_HTML.jpg)

React 应用窗口截图。计数器设置为 0。控制台选项卡被高亮显示。底部屏幕显示 Count = 0, Count = 2, Count = 4, Count = 6, Count = 8, Count = 10, Count = 12, Count = 14, Count = 16, 以及 Count = 18。

**图 1-16** 计数器每秒递增 2

当在诸如 `useEffect(callback)` 使用的回调函数中执行变量更新时，使用回调函数来更新反应变量（通过 `setCount(callback)`）是必要的。这种方法允许我们使用反应变量的最新值，而不是旧值。

现在让我们看看如何将参数传递给组件。为此，我们使用属性，也称为 props。



### 第 5 步：在组件中使用属性

可以向组件传递参数。每个参数都被定义为组件中的一个属性。我们也使用术语"props"来指代它们。下面我们将介绍如何编写它们。

考虑之前的 `Counter` 组件，我们想为其指定一个起始计数的初始值，而不是像之前那样从 `0` 开始。为此，我们使用 `init` 属性（或任何其他名称）。然后，`Counter` 组件的 `init` 属性值将以以下形式之一写在 `App` 组件中：

*   作为字符串（用单引号或双引号括起来）
*   作为 JavaScript 值（用花括号 `{` 和 `}` 括起来）

*将 `init` 属性的值作为字符串使用（文件 `src/App.js`）*

```
*将 `init` 属性的值作为 JavaScript 值使用（文件 `src/App.js`）*
```

如果在编写 `Counter` 组件时没有使用 `init` 属性，则认为该属性的值将被替换为 `0`。这将在使用 `Counter` 组件时提供更大的灵活性。

*不使用 `init` 属性，默认为 `0`（文件 `src/App.js`）*

```
现在让我们通过编写 `Counter` 组件来看看如何实现这一点。属性以对象的形式（此处命名为 `props`，意为属性或参数）作为参数传递给组件的创建函数。`Counter` 组件变成如下形式：

*在组件中使用 `init` 属性（文件 `src/Counter.js`）*

```
import { useState, useEffect } from "react";
function Counter(props) {
var init = parseInt(props.init || 0);
const [count, setCount] = useState(init);
useEffect(function() {
var timer = setInterval(function() {
setCount((count)=>count+1);
}, 1000);
return function() {
clearInterval(timer);
}
});
return (

计数器的初始值是：{init}

计数器的值是：{count}

)
}
export default Counter;
```

定义组件的 `Counter()` 函数现在包含了 `props` 参数，使之成为 `Counter(props)`。这允许在组件内部访问 `props.init` 的值，从而访问 `Counter` 组件中使用的 `init` 属性的值。`props.init` 的值用于初始化状态中响应式变量 `count` 的初始值，而不是像之前那样使用 `0`，具体编写如下：

*使用 `init` 变量初始化计数器*

```
const [count, setCount] = useState(init);
```

我们还使用 `parseInt(props.init)` 函数来获取指定的 `init` 值（作为整数）；否则，如果以 `<Counter init="5" />` 的形式编写，我们得到的是一个字符串值。语句 `props.init || 0` 使得在使用组件时若未提供 `init` 属性，则初始化为 `0`。请注意，如果我们使用花括号内的 JavaScript 值编写 `<Counter init={5} />`，在这种情况下 `parseInt()` 函数是可选的（甚至是不必要的），因为传递给组件的是数值 `5`，而不是字符串 `"5"`。

让我们修改 `App` 组件的 `App.js` 文件，以使用 `Counter` 组件的 `init` 属性的不同编写形式。我们将在页面上插入多个 `Counter` 组件，每个组件初始化为不同的值。

*使用带有 `init` 属性的 `Counter` 组件（文件 `src/App.js`）*

```
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (

由 {""} 定义的计数器  :    
由 {""} 定义的计数器 :    
由 {""} 定义的计数器 :

)
}
export default App;
```

请注意，在组件返回的 JSX 代码中，我们用花括号包围了一个字符串（例如 `{"<Counter />"}`），因为要在 JSX 代码中将包含组件的字符串解释为字符串，需要将其包含在花括号内（否则，它会被替换为组件的 HTML 代码）。

![](img/611554_1_En_1_Fig17_HTML.jpg)

React 应用程序窗口的屏幕截图。计数器由以下定义，计数器初始值等于 10。计数器的初始值是 10。计数器是 15。然后是 5 和 10，以及 0 和 5。

**图 1-17** 在组件中使用属性

如图 1-17 所示，属性值的各种编写形式都得到了正确处理，并产生了预期的结果。

通常，通过将组件属性指定为 JavaScript 对象的命名属性来使用 ES6 语法。与其编写

*第一种编写形式（不使用 ES6 语法）*

```
function Counter(props) {
var init = parseInt(props.init || 0);
```

也可以编写为，一种更易读的方式

*第二种编写形式（使用 ES6 语法）*

```
function Counter({init}) {
init = parseInt(init || 0);
```

使用对象 `{init}` 形式的属性而不是 `props` 参数，允许我们在组件内部直接使用它们。因此，当在组件中使用 `init` 属性时，我们编写 `init` 而不是 `props.init`。

## 结论

我们 React 学习之旅的第一天致力于创建 React 组件。我们了解到组件是 React 的基本构建块，使我们能够创建可重用且模块化的用户界面。我们还发现了如何使用 JSX 语法创建 React 组件，以及如何利用组件的属性和状态使我们的用户界面具有动态性。最后，我们见证了 React 是一个灵活且强大的库，用于制作动态且响应式的用户界面。我们已经准备好继续 React 之旅，并进一步探索这个激动人心的 JavaScript 库的关键概念，特别是深入了解如何在组件中更有效地编写 JSX 代码。

# 第 2 天：掌握在 React 组件中编写 JSX 代码

在本章中，我们将通过使用 JSX 创建复杂组件，更深入地理解这种用于创建 React 组件的语法。JSX 是一种语法扩展，允许开发人员以直观且可读的方式创建 React 组件。通过使用 JSX，你可以将 HTML 和 JavaScript 结合起来，创建更适合你任务需求的更复杂的组件。

准备好提升你的 React 技能了吗？让我们开始吧！

## 使用 `React.Fragment` 组件

React 组件的 JSX 代码必须有一个根元素来封装其所有子元素；否则，会发生运行时错误。为了解决这个问题，可以用一个包裹性的 `<div>` 元素来包裹组件中包含的 JSX 元素。这个包含组件所有 HTML 元素的包裹性 `<div>` 元素，将是描述组件的函数返回的元素。然而，在这种情况下，这个 `<div>` 元素是被人为添加的，因为它实际上并不是必需的（除了用于封装以避免错误）。

为了避免在 JSX 代码中使用不必要的 `<div>` 元素，React 创建了一个特殊元素，用于封装此根元素中的所有元素。这个根元素不会显示在组件返回的 HTML 代码中。这就是 `React.Fragment` 组件（也被称为元素）的作用。

`React.Fragment` 组件通过以下三种形式之一使用：

*   直接使用 `<React.Fragment>` 标签
*   直接使用 `<Fragment>` 标签
*   使用 `<>` 标签，这是前两种的简写形式（我们在上一章中已经使用过这个标签）

让我们看看如何在 JSX 代码中使用这些标签中的每一个。

### 第 1 步：使用 `<React.Fragment>` 标签

以下是在组件的 JSX 代码中使用 `<React.Fragment>` 标签的方法。

*使用 `<React.Fragment>` 标签（文件 `src/App.js`）*

```
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
return (

{ /* 组件返回的组件 JSX 代码 */ }
由 {""} 定义的计数器  :    
由 {""} 定义的计数器 :    
由 {""} 定义的计数器 :

)
}
export default App;
```



# React 中的 `Fragment` 组件

`React.Fragment` 组件定义在 `"react"` 模块中，需要使用该组件时必须包含此模块（因此需要 `import React from "react"` 语句）。放置在注释中的代码被 `/*` 和 `*/` 包围，同时还需要花括号 `{` 和 `}`，如 `{ /* JSX code of the components returned by the component */ }` 所示。这些花括号是必需的，用于表示内部内容对应的是 JavaScript 代码（注释本身就是 JavaScript 代码）。

请注意，注释写在 `/*` 和 `*/` 之间，因为如果使用 `//`，在这种情况下，右花括号 `}` 必须放在单独的一行上（否则它会被视为注释的一部分，从而不会被当作 JavaScript 代码的结束）。

### 步骤 2：使用 `<Fragment>` 标签

你也可以使用 `<Fragment>` 标签，它与 `<React.Fragment>` 是同义词。写法如下：

*使用 `<Fragment>` 标签（`src/App.js` 文件）*

```javascript
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
// import React from "react";
import { Fragment } from "react";
function App() {
return (

{ /* JSX code of the components returned by the component */ }
Counter defined by {""}  :    
Counter defined by {""} :    
Counter defined by {""} :

)
}
export default App;
```

我们用 `Fragment` 特性替代了 `React` 模块的引入，但由于此特性不是 `"react"` 模块中的默认导出，因此需要使用花括号将其名称括起来，格式为 `import { Fragment } from "react"`。

### 步骤 3：使用 `<>` 标签

让我们使用 `<>` 标签编写相同的代码，它是 `<React.Fragment>` 或 `<Fragment>` 的简洁等效形式：

*使用 `<>` 标签（`src/App.js` 文件）*

```javascript
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
// import React from "react";
// import { Fragment } from "react";
function App() {
return (

{ /* JSX code of the components returned by the component */ }
Counter defined by {""}  :    
Counter defined by {""} :    
Counter defined by {""} :

)
}
export default App;
```

此处不再需要从 `"react"` 模块导入，因为 `React.Fragment` 组件未直接使用。相反，我们将使用 `<>` 和 `</>` 来包裹多个组件。然而，有时需要直接使用 `React.Fragment`，我们将在后续内容中看到（例如在列表中使用 `key` 属性的情况）。

## 在 JSX 中插入 JavaScript 代码

可以在 JSX 中编写 JavaScript 代码，前提是最终结果必须是 JSX 代码。这意味着我们编写的 JavaScript 代码必须返回 JSX 代码，并与现有的 JSX 代码合并。所有 JSX 代码随后会被转换为 HTML 代码并在浏览器中显示。

我们编写的 JavaScript 代码必须使用花括号 `{` 和 `}` 括起来；否则，它会被解释为普通的 HTML 代码。

让我们看看如何在 JSX 中编写主要的指令形式，即条件判断和循环处理。

## 在 JSX 中编写条件判断

首先，我们展示如何编写一个条件测试，根据条件为真或假返回不同的 JSX 代码。

我们将以之前的计数器为例，为 `Counter` 组件添加一个 `end` 属性，用于指示计数器在哪个值停止。如果组件中未指定 `end` 属性或将其设置为 `0`，则计数器不会停止。计数器的结束值显示在其下方，如果计数器正在运行，显示文本 `"Counter in progress"`；如果计数器已停止，显示文本 `"Counter stopped"`。这对应了我们需要在 JSX 中编写的条件。

包含计数器的 `App.js` 文件如下：

*在计数器中使用 `end` 属性（`src/App.js` 文件）*

```javascript
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (

{ /* JSX code of the components returned by the component */ }
Counter defined by {""}  :

Counter defined by {""} :

Counter defined by {""} :

)
}
export default App;
```

第一个计数器从 5 到 10，第二个从 5 到 15，第三个从 0 到无穷大。

`Counter` 组件经过了修改以考虑 `end` 属性。可以通过以下两种方法之一来实现：

*   使用立即调用的 JavaScript 函数
*   使用 JavaScript 三元运算符

我们先使用立即调用的 JavaScript 函数。

### 步骤 1：使用立即调用的 JavaScript 函数编写条件测试

编写条件的第一种方法是将其集成到一个立即调用的 JavaScript 函数中。立即调用该函数会生成要使用的 JSX 代码。

*在 `Counter` 组件中考虑 `end` 属性（`src/Counter.js` 文件）*

```javascript
import { useState, useEffect } from "react";
function Counter({init, end}) {
init = parseInt(init || 0);
end = parseInt(end || 0);
const [count, setCount] = useState(init);
useEffect(function() {
if (end && count >= end) return;
var timer = setInterval(function() {
setCount((count)=>count+1);
}, 1000);
return function() {
clearInterval(timer);
}
});
return (

Initial value of the counter is: {init}

End of the counter at: {end}

The counter is: {count}

{
(function(){
if (end && count >= end) return Counter stopped;
else return Counter in progress;
})()
}

)
}
export default Counter;
```

我们来解释一下这里的几行代码：

我们为组件的两个属性 `init` 和 `end` 提供了 `{ init, end }` 组件参数。`end` 的值随后显示在组件的 JSX 代码中。

我们根据计数器的当前值（变量 `count`）是否大于或等于 `end`，来显示文本 `"Counter stopped"` 或 `"Counter in progress"`。

有趣的部分是编写条件测试。它被集成到一个立即执行的 JavaScript 函数中（因此其末尾有 `()`）。实际上，组件中显示的 JSX 代码必须是一条或多条 JavaScript 指令的结果，这就是为什么这里使用了立即调用的函数（该函数又返回 JSX 代码）。

几秒钟后，前两个计数器停止，而第三个计数器无限期地继续运行（见图 2-1）。

![图表说明](img/611554_1_En_2_Fig1_HTML.jpg)

*图 2-1：使用条件测试显示 JSX 代码*

请注意，返回 JSX 代码的立即调用函数可以被替换为一个简单的测试，该测试使用 JavaScript 三元运算符（由问号表示）编写。我们现在来研究这一点。

### 步骤 2：使用 JavaScript 三元运算符编写条件测试

编写条件测试的第二种形式是使用 JavaScript 三元运算符。它的形式如下：

*使用 JavaScript 三元运算符*

```javascript
condition ? Statement 1 : Statement 2
```

如果条件为真，则执行 `Statement 1`；如果条件为假，则执行 `Statement 2`。

之前使用立即调用的函数编写的条件测试（参见上一节）可以改写为：

*使用 `?` 运算符（称为三元运算符）编写测试（`src/Counter.js` 文件）*

```javascript
(end && count >= end) ? Counter stopped : Counter in progress
```

如果表达的条件为真，则指令块的结果是第一个编写的 JSX 代码（`?` 之后、`:` 之前的代码）；否则，是第二个代码（`:` 之后的代码）。

`Counter` 组件文件变为如下形式：

*使用三元运算符的 `Counter` 组件（`src/Counter.js` 文件）*



```jsx
import { useState, useEffect } from "react";
function Counter({init, end}) {
init = parseInt(init || 0);
end = parseInt(end || 0);
const [count, setCount] = useState(init);
useEffect(function() {
if (end && count >= end) return;
var timer = setInterval(function() {
setCount((count)=>count+1);
}, 1000);
return function() {
clearInterval(timer);
}
});
return (

计数器的初始值为：{init}

计数器的结束值为：{end}

当前计数为：{count}

{
(end && count >= end) ? 计数器已停止 : 计数器正在运行
}

)
}
export default Counter;
```

第二种写法（使用三元运算符而非立即调用函数）是最常用的方式，因为它在写法上最为简洁。  
为了通过条件测试获得 JSX 指令，切勿在未封装于立即调用函数中的 JavaScript 代码块里直接使用 `if(condition)` 语句；否则无法返回结果。  
我们已经了解了如何编写条件语句，现在来探索如何执行循环操作。

## 在 JSX 中编写循环

继续我们的 JSX 学习，下面演示如何编写返回 JSX 代码的循环。

我们希望在 JSX 中使用循环来显示三个计数器（每个计数器都对应 `Counter` 组件）。每个计数器的起始值和结束值如下：

*   第一个计数器从 5 开始，到 10 结束。这等价于 `<Counter init="5" end="10" />` 形式的 JSX 指令。
*   第二个计数器从 5 开始，到 11 结束。这等价于 `<Counter init="5" end="11" />` 形式的 JSX 指令。
*   第三个计数器从 5 开始，到 12 结束。这等价于 `<Counter init="5" end="12" />` 形式的 JSX 指令。

这里我们通过循环处理三个计数器，但你可以为更多元素创建循环。

要编写 JSX 指令的循环，有以下几种可行的方法，我们将在下文中逐一说明：

*   使用立即调用函数
*   使用 JavaScript `Array` 类的 `map()` 方法

我们先介绍第一种解决方案，即使用立即调用函数来编写 JSX 指令的循环。

### 第一步：使用立即调用函数编写 JSX 循环

正如我们在编写条件测试时所见，可以使用立即调用函数来生成 JSX 代码。我们将此函数包裹在花括号 `{` 和 `}` 中。  
由于 `App.js` 文件会显示 `Counter` 组件，因此需要修改此文件来编写显示计数器的 JSX 指令循环。

*使用立即调用函数显示三个 Counter 组件（文件 `src/App.js`）*

```jsx
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
function App() {
return (

{
(function() {
var jsx = [];
for (var i=0; i
计数器{i}定义为{``}：

);
}
return jsx;
})()
}

)
}
export default App;
```

立即调用函数中的变量 `jsx`（属于 `Array` 类）被初始化为空数组。该变量用于累积函数返回的 JSX 指令。通过 `jsx.push()` 方法将 JSX 指令累加到 `jsx` 数组变量中。表示计数器结束值的 `end` 属性，对于第一个计数器为 `10+0`，第二个为 `10+1`，第三个为 `10+2`。  
请注意使用反引号 `` ` `` 和 `` ` `` 来打开和关闭字符串，以及使用 `${val}` 形式的 JavaScript 表达式将变量 `val` 的值嵌入字符串中。

运行程序并停止第一个和第二个计数器后，显示的页面如图 2-2 所示。

![](img/611554_1_En_2_Fig2_HTML.png)

页面截图展示了计数器停止的电脑程序。搜索按钮中显示了一个 react app 命令。页面显示了一条警告：列表中的每个子元素都应拥有唯一的 key 属性。请检查 App 的 render 方法。

**图 2-2** 通过循环显示的计数器

尽管程序运行正常，但我们有意显示控制台窗口（通过按键盘上的 F12 键），因为该窗口包含有价值的信息。React 建议为通过循环显示的每个 JSX 元素添加一个名为 `key` 的特殊属性。这个 `key` 属性的值在循环中显示的每个 JSX 元素中必须唯一，这能让 React 更高效地处理长列表。  
我们马上来看看如何采纳 React 的这一宝贵建议，展示如何在使用循环显示的 JSX 元素中使用 `key` 属性。

### 第二步：在循环显示的 JSX 元素中使用“key”属性

让我们看看如何将 `key` 属性集成到列表中显示的每个元素中。

*使用 key 属性显示列表中的每个元素（`src/App.js` 文件）*

```jsx
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
return (

{
(function() {
var jsx = [];
for (var i=0; i
计数器{i}定义为{``}：

);
}
return jsx;
})()
}

)
}
export default App;
```

`key` 属性可以放在任何 JSX 元素上，但由 `<>` 和 `</>` 定义的片段元素除外。不过你可以用其等价元素 `<React.Fragment>` 替换该片段元素，前提是导入 `"react"` 模块中定义的 `React` 对象（因此需要 `import React from "react"` 语句）。  
你可以验证列表现在能以相同方式显示，且控制台中不会出现任何错误消息。

### 第三步：关于列表元素中“key”属性值的重要规则

每个 `key` 属性的值在列表中必须唯一，并且每个列表元素必须始终保留其之前被分配的 `key` 属性值，否则可能会出现错误。  
例如，如果你使用元素在列表中的索引作为 `key` 属性的值，这可能会导致潜在的错误。插入的某个元素的索引可能与之前删除的元素的索引相同。这将导致错误，因为两个不同的元素在列表中会具有相同的 `key` 属性值。  
同样重要的是，每个列表元素应始终维持相同的 `key` 属性值。如果某个元素的 `key` 属性发生变更，React 会将其视为新元素并重新创建，这可能会影响性能并导致状态和渲染问题。  
总之，通过遵循这些唯一且稳定的 key 规则，React 可以有效优化列表元素的更新，确保最佳性能并防止显示错误。

### 第四步：使用 JavaScript Array 类的 `map()` 方法编写 JSX 循环

现在我们已经介绍了在 JSX 元素列表中正确使用 `key` 属性的主要规则，接下来探讨第二种编写 JSX 指令循环的方法：使用 JavaScript `Array` 类的 `map()` 方法。  
实际上，JavaScript `Array` 类的 `map()` 方法也常用于返回 JSX 代码块的循环。  
`map(callback)` 方法作用于一个数组，对于数组中的每个元素，使用 `callback(elem)` 函数返回一个新元素，该元素将替换 `elem` 出现在 `map()` 方法返回的最终数组中。  
`map()` 方法允许你根据初始数组构建一个新数组。无论何种情况，新数组包含的元素数量与初始数组相同（例如，与 JavaScript `Array` 类的 `filter()` 方法相比，`filter()` 可能返回比初始数组更少的元素）。  
让我们使用之前相同的示例，即显示三个具有不同 `end` 值的计数器。  
这次我们不使用立即调用函数，而是使用 `map()` 方法循环从 0 到 2（含）。`map()` 方法会返回将要显示的每个列表元素：

*使用 `map()` 方法在 JSX 中创建列表（`src/App.js` 文件）*



# 排版后内容

```javascript
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
return (

{
[0, 1, 2].map(function(i) {
return (

Counter {i} defined by {``}  :

)
})
}

)
}
export default App;
```

每个初始数组`[0, 1, 2]`的元素都被传递给`map(callback)`方法中指示的回调函数。该回调函数返回一个 JSX 代码块（与我们在上一节中用`for`循环构建的代码块相同）。`map()`方法调用结果构建的新数组将用于显示`App`组件。

当然，我们使用了带有`key`属性的`React.Fragment`组件，正如前几节所解释的那样。

## 步骤 5：使用`map()`方法显示大型元素列表

现在，我们针对需要使用`map()`方法循环大量元素的情况提供一些建议。我们将解释如何使用`map()`方法循环十个元素，但该原理适用于任意数量的元素。

要循环十个元素，无需编写包含十个元素的数组（如`[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]`），而是可以这样写：

*等效于`[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]`*

```javascript
[...Array(10).keys()]
```

实际上，`Array(10)`会创建一个包含十个空元素（值为`undefined`）的数组。该数组的`keys()`方法会返回一个`Array Iterator`对象，其中包含数组中每个索引的键（即对应数组索引的值`0, 1, 2, …, 9`）。前面的展开运算符`...`会列出这些值，而方括号`[`和`]`会将此结果转换为一个 JavaScript 数组。

最后，如果你想从 1 而不是 0 开始，你可以使用`slice()`方法，如下所示：

*等效于`[1, 2, 3, 4, 5, 6, 7, 8, 9, 10]`*

```javascript
[...Array(11).keys()].slice(1)
```

实际上，`slice(1)`方法允许你移除数组中的第一个元素（包含值`0`的那个元素）。要获得一个包含 10 个值的序列，你可以创建一个包含 11 个元素的数组，并通过移除第一个元素来仅保留最后 10 个元素。

## 在 JSX 中使用样式

为了结束我们对 JSX 的学习，让我们看看如何在 JSX 中为 HTML 元素编写样式。为此，我们使用`style`属性，其值应该是一个 JavaScript 对象，代表 HTML 元素的不同样式属性和值。

例如，你可以指定`{ color: “red”, fontSize: “15px” }`。在编写样式时，CSS 属性`font-size`在 JSX 中写作`fontSize`（驼峰命名法）。

注意，在 JSX 中，你使用双花括号编写`style={{ color: “red”, fontSize: “15px” }}`。第一个`{`表示你在 JSX 中使用了 JavaScript 代码，而第二个`{`表示所使用 JavaScript 对象的开始。

显示红色、字体大小为 20px 的文本“Counter stopped”的`Counter`组件变成：

*在 JSX 元素中显示样式（`src/Counter.js`文件）*

```javascript
import { useState, useEffect } from "react";
function Counter({init, end}) {
init = parseInt(init || 0);
end = parseInt(end || 0);
const [count, setCount] = useState(init);
useEffect(function() {
if (end && count >= end) return;
var timer = setInterval(function() {
setCount((count)=>count+1);
}, 1000);
return function() {
clearInterval(timer);
}
});
return (

Initial value of the counter is: {init}

End of the counter at: {end}

The counter is: {count}

{
(end && count >= end) ? Counter stopped :
Counter in progress
}

)
}
export default Counter;
```

当第一个计数器停止而其他计数器仍在运行时，显示结果如图 2-3 所示。

![](img/611554_1_En_2_Fig3_HTML.jpg)

一张页面截图展示了一个用于计数器停止的计算机程序。搜索按钮中有一个 react app 命令。第一个步骤停止计数器，接下来的 2 个步骤中计数器正在运行。

**图 2-3**  
在组件中使用样式

第一个计数器中的文本“Counter stopped”以红色显示，字体大小为 20px。



## 结论

我们学习 React 的第二天专注于在 React 组件中编写 JSX 代码。我们学习了如何将 JavaScript 代码集成到 JSX 中，通过使用条件测试和处理循环，使我们的用户界面更具动态性。现在我们已经准备好继续 React 的学习之旅，探索这个强大的 JavaScript 库提供的更多可能性，特别是学习如何管理用户界面事件。

# 3. 第三天：掌握 React 组件中的事件处理

在本章中，我们将学习如何在 React 组件中处理事件。事件是用户触发的操作，例如点击按钮或在表单中输入文本。在 React 中，你可以为元素添加事件处理器，以控制它们响应用户操作时的行为。

在本章中，你将学习：

-   如何在 React 组件中处理事件
-   如何响应用户界面事件来操作应用程序的状态

准备好在你的 React 应用程序中添加交互性了吗？让我们开始吧！

## 处理按钮上的点击事件

让我们从管理组件内按钮的点击事件开始，研究 React 中的事件处理。我们将学习如何：

-   在组件的 JSX 代码中捕获事件
-   执行与按钮点击相关的处理
-   管理组件内部使用的响应式变量

首先，让我们探讨事件在 React 组件中是如何被处理的。

### 第一步：在 React 组件中捕获事件

现在让我们深入了解 React 如何允许在组件内进行事件处理。事件捕获直接在组件的 JSX 代码中完成。如果您想了解更多或更好地理解 JSX 代码，请参考详细解释它的前一章节。

要在 JSX 代码中捕获事件，你使用 HTML 事件属性，但在 JSX 代码中需将其名称转换为驼峰命名法。例如，你将使用 `onClick` 属性来处理对 HTML 元素的点击，或使用 `onDoubleClick` 来处理双击。这些属性名称对应于 HTML 的 `onclick` 和 `ondoubleclick` 属性。

与属性关联的值指向一个在 React 组件中定义的 JavaScript 处理函数。在属性的值中，你需要用花括号 `{ }` 将函数名括起来（因为函数名被视为一个 JavaScript 表达式，所以需要花括号）。例如，你会编写 `onClick={handleClick}` 来让点击处理在 `handleClick()` 函数中执行。

这个处理函数将在组件内部定义，并且可以访问组件内由 `useState()` 定义的响应式变量。请注意，不要写成 `onClick={handleClick()}`。这样写意味着在每次组件渲染时都会执行`handleClick()`函数，而我们希望它仅在每次按钮点击时执行。

让我们看几个如何在 React 组件中处理事件的例子。

### 第二步：通过点击递增按钮增加计数器

为了学习如何在 React 组件中处理事件，让我们从简单的开始。我们想要使用上一章节中的计数器（`Counter` 组件），但是通过点击一个“count+1”按钮来管理其递增，而不是每秒自动递增。

`Counter` 组件被修改以处理对“count+1”按钮的点击。这里，递增不再像以前那样按固定间隔执行，而是通过点击“count+1”按钮来触发。

修改后的 `Counter` 组件，现在可以处理对“count+1”按钮的点击，如下所示：

*插入用于递增计数器的按钮 (src/Counter.js 文件)*

```
import { useState } from "react";
function Counter({init, end}) {
init = parseInt(init || 0);
end = parseInt(end || 0);
const [count, setCount] = useState(init);
function incr() {
setCount((count)=>count+1);
}
return (

计数器的初始值为: {init}

计数器的结束值为: {end}

当前计数器值为: {count}

{
(count 
正在计数&nbsp;
count+1
:
计数已停止
}

)
}
export default Counter;
```

让我们再次强调一下属性值的语法：你写的是 `onClick={incr}` 而不是 `onClick={incr()}`。实际上，如果你写 `incr()`，就意味着函数 `incr()` 会在每次组件渲染时被自动调用（因为 JSX 代码内的任何函数调用都会在组件渲染期间执行）。为了防止这种情况并确保 `incr()` 调用仅在点击按钮时发生，你只需写成 `{incr}`。这样，你提供的是对点击事件处理函数的引用。

负责显示计数器的 `App` 组件保持不变（与上一章节中的文件相同）：

*显示三个计数器的 App 组件 (src/App.js 文件)*

```
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
return (

{
[0, 1, 2].map(function(i) {
return (

计数器 {i} 由 {``} 定义 :

)
})
}

)
}
export default App;
```

通过点击按钮将第一个计数器递增到其最大值（10），该计数器的“count+1”按钮消失了（图 3-1）。

![](img/611554_1_En_3_Fig1_HTML.jpg)

React 应用程序截图。第一段文字为：计数器 0 由 init 等于 5，end 等于 10 定义。计数器的初始值为 5。计数器结束值为 10。当前计数器值为 10。计数已停止。

**图 3-1** 点击“count+1”按钮

程序运行正确，点击“count+1”按钮产生了预期的结果。

现在让我们看另一个例子，它允许通过点击“开始”按钮来启动一个计数器，使其每秒自动递增 1。

### 第三步：通过点击开始按钮启动周期性计数器

现在我们不再通过点击“count+1”按钮来修改计数器，而是使用一个“开始”按钮，该按钮启动计数直到达到最终值。点击“开始”按钮后它会消失，并在达到最终值后重新出现，从而允许启动新的计数。

为了实现这一点，我们使用了一个名为“start”的新响应式变量，它指示“开始”按钮是否应该显示（`start` 为 `true`）或不显示（`start` 为 `false`）。“开始”按钮在组件初始渲染时显示（`start` 被初始化为 `true`），然后在计数器开始向其最终值计数时立即消失（`start` 被设置为 `false`）。

*带有开始按钮的计数器 (文件 src/Counter.js)*

```
import { useState, useEffect } from "react";
function Counter({init, end}) {
init = parseInt(init || 0);
end = parseInt(end || 0);
const [count, setCount] = useState(init);
const [start, setStart] = useState(true);  // true 表示显示开始按钮
useEffect(function() {
if (!start) {
// 开始按钮未显示；您可以启动计时器。
var timer = setInterval(function() {
setCount((count)=>{
var newCount = count+1;
if (newCount >= end) setStart(true);
return newCount;
});
}, 1000);
}
return function() {
clearInterval(timer);
}
});
function restart() {
setStart(false);  // 隐藏开始按钮
setCount(init);   // 将 "count" 重置为初始值。
}
return (

计数器的初始值为: {init}

计数器的结束值为: {end}

当前计数器值为: {count}

{
(start) ?

计数已停止&nbsp;
开始
:
正在计数
}

)
}
export default Counter;
```

如第 1 章所述，我们利用 `useEffect()` 方法在组件渲染或更新时执行操作。这使得我们可以启动计时器，每秒递增一次计数器。

`restart()` 函数管理对“开始”按钮的点击。它隐藏了“开始”按钮（`start` 被设为 `false`）并将计数器“count”重置为初始值“init”。

程序启动后，计数器处于暂停状态并准备开始（图 3-2）。

![](img/611554_1_En_3_Fig2_HTML.jpg)



## React 计数器自动启动与输入字段管理

### 计数器状态展示

以下为 React 应用的截图描述。第一段文本显示：

`Counter 0 is defined by, counter init equals 5, and end equals 10.` 计数器的初始值为 5，结束值为 10。计数器当前值为 10，计数器已停止。

**图 3-2**  
计数器已准备就绪

让我们点击第二个计数器关联的 `Start` 按钮；它将开始计数，直到达到其结束值。以下是进行中的显示（图 3-3）。

![](img/611554_1_En_3_Fig3_HTML.jpg)

React 应用截图。第一段文本显示：

`Counter 0 is defined by, counter init equals 5, and end equals 10.` 计数器的初始值为 5，结束值为 10。计数器当前值为 10，计数器已停止。

**图 3-3**  
第二个计数器正在运行

当计数器达到最终值（此处第二个计数器为 11）时，显示如图 3-4 所示。

![](img/611554_1_En_3_Fig4_HTML.jpg)

React 应用截图。第一段文本显示：

`Counter 0 is defined by, counter init equals 5, and end equals 10.` 计数器的初始值为 5，结束值为 10。计数器当前值为 10，计数器已停止。

**图 3-4**  
第二个计数器现已停止

一旦计数器达到最大值，`Start` 按钮会再次显示。点击此 `Start` 按钮将重新启动计数器。现在让我们增强程序功能，允许计数器在首次时自动启动。

### 步骤 4：首次自动启动计数器

我们希望在 `Counter` 组件中引入一个名为 `autostart` 的新属性。此 `autostart` 属性指示我们是否希望计数器在首次时自动启动（无需在首次点击 `Start` 按钮）：

- 我们将编写 `autostart="1"` 来让计数器自动启动。
- 我们将编写 `autostart="0"` 来不让计数器自动启动。
- 如果未指定 `autostart` 属性，则假定其值为 0。

我们只希望前两个显示的计数器自动启动，而后续的计数器需要用户点击各自的 `Start` 按钮才能启动。`App` 组件已被修改，以在 `Counter` 组件中使用 `autostart` 属性。

#### 在 Counter 组件中使用 `autostart` 属性（文件 `src/App.js`）

```javascript
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
return (

{
[...Array(3).keys()].map(function(i) {
var val = i 
Counter {i} defined by {``}  :

)
})
}

)
}
export default App;
```

`autostart` 属性的值基于显示的计数器的索引 `i` 计算得出。

`Counter` 组件已被修改，以考虑 `autostart` 属性：

#### 在 Counter 组件中使用 `autostart` 属性（文件 `src/Counter.js`）

```javascript
import { useState, useEffect } from "react";
function Counter({init, end, autostart}) {
init = parseInt(init || 0);
end = parseInt(end || 0);
autostart = parseInt(autostart || 0);
const [count, setCount] = useState(init);
const [start, setStart] = useState(true);  // true for displaying the Start button
useEffect(function() {
if (!start) {
// The Start button is not displayed; you can initiate the timer.
var timer = setInterval(function() {
setCount((count)=>{
var newCount = count+1;
if (newCount >= end) setStart(true);
return newCount;
});
}, 1000);
}
return function() {
clearInterval(timer);
}
});
useEffect(function() {
if (autostart) restart()
}, );
function restart() {
setStart(false);  // Hide the Start button
setCount(init);   // Reset "count" to the initial value.
}
return (

Initial value of the counter is: {init}

End of the counter at: {end}

The counter is: {count}

{
(start) ?

Counter stopped&nbsp;
Start
 :
Counter in progress

}
)
}
export default Counter;
```

`autostart` 属性已被集成到组件的参数中（除了 `init` 和 `end` 属性之外）。前面代码中比较有趣的部分是使用了第二个 `useEffect()` 方法调用。我们使用了对 `useEffect()` 方法的第二次调用，并带有一个附加参数，即一个空数组。

事实上，在一个组件内可以使用多个 `useEffect()` 方法。让我们解释一下第二个 `useEffect()` 方法调用的用途：

除了在组件渲染或更新时执行作为 `useEffect(callback)` 参数提供的回调函数外，我们还可以指定执行回调函数的条件。例如，我们可能希望仅在组件的初始渲染时执行它（而不是在组件的后续更新时）。为此，我们提供一个空数组作为 `useEffect()` 方法的第二个参数。这个空数组表明回调函数应仅在组件的初始渲染时执行。

由于此参数设置为`[]`，`restart()` 函数将仅在组件初始渲染时被调用，而不会在后续更新时被调用。此行为符合预期结果。

程序启动时，我们验证前两个计数器自动启动（`autostart` 设置为 1），而下一个计数器则等待用户点击其 `Start` 按钮（图 3-5）。

![](img/611554_1_En_3_Fig5_HTML.jpg)

React 应用截图。其中包含一些文本。`Counter 0 is defined by, counter autostart equals 1, counter init equals 5, and end equals 10.` 计数器的初始值为 5，结束值为 10。计数器当前值为 7，计数器正在运行。

**图 3-5**  
前两个计数器自动启动

在这些章节中，我们通过几个示例学习了如何处理按钮上的事件。现在，让我们探索如何处理与 HTML 页面中输入字段相关的其他事件。

## 管理输入字段的内容

在此示例中，我们只需显示并管理一个输入字段。之前的计数器被替换为一个可以输入任意值的输入字段。输入的值也会显示在输入字段下方。它会随用户的输入而更新。

`App` 组件已被修改，以整合新的 `Counter` 组件：

### 整合了 Counter 组件的 App 组件（文件 `src/App.js`）

```javascript
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
return (

)
}
export default App;
```

显示输入字段的 `Counter` 组件变为：

### 整合了输入字段的 Counter 组件（文件 `src/Counter.js`）

```javascript
import { useState } from "react";
function Counter() {
const [value, setValue] = useState("");
function change(event) {
setValue(event.target.value);
}
return (

Counter :  
Input Value : {value}

)
}
export default Counter;
```

我们使用响应式变量 `value` 在页面上显示输入字段中输入的值。我们通过使用 `onChange` 属性来实现这一点，该属性允许我们接收指示字段值已修改的事件。

在输入字段上接收到 `onChange` 事件时，`change()` 函数被触发。它使用 `event.target.value` 检索字段中输入的值，然后使用 `setValue()` 方法将此值设置在响应式变量 `value` 中，`setValue()` 由 `useState()` 返回。

让我们验证当我们在输入字段中键入时，显示的值会随之变化（图 3-6）。

![](img/611554_1_En_3_Fig6_HTML.jpg)

React 应用截图。主菜单有文件、编辑、查看、历史、书签、工具和帮助选项。输入字段包含一些值。`Counter 1 4 7 8 9 a b, input value 1 4 7 8 9 a b.`

**图 3-6**  
输入时显示值



## 仅允许在输入字段中输入数字

实际上，当在输入字段中输入每个字符时，屏幕上显示的响应式变量会相应地更新。现在，让我们看看如何改进这个程序，使其仅允许在输入字段中输入数字。

### 步骤 1：仅允许在输入过程中输入数字

让我们增强之前的程序，仅允许输入数字，同时允许使用移动键（方向左键`ArrowLeft`、方向右键`ArrowRight`、Tab 键）和删除键（退格键`Backspace`和删除键`Delete`）。在之前的程序中，可以在输入字段中输入任何字符。为了仅允许在字段中输入数字，我们不应使用`onChange`事件，因为它检测字段内容的变化，但不会根据按下的键进行过滤。相反，我们将使用`onKeyDown`属性，该属性表示键盘上的某个键已被按下。根据按下的键，我们将决定该键是否被接受。

**仅允许在输入字段中输入数字（文件`src/Counter.js`）**

```
import { useState } from "react";
function Counter() {
const [value, setValue] = useState("");
function change(event) {
setValue(event.target.value);
}
function keydown(event) {
// 在控制台中显示按下的键
console.log(event.key);
// 允许退格键、删除键、方向左键、方向右键和 Tab 键
if (["Backspace", "Delete", "ArrowLeft", "ArrowRight", "Tab"].includes(event.key)) return;
// 然后禁止除 0 到 9 之外的所有其他键
if (event.key  "9") event.preventDefault();
}
return (

Counter :  
Input Value : {value}

)
}
export default Counter;
```

我们使用与函数中作为参数接收的事件对象相关联的`event.preventDefault()`方法来拒绝非数字键的按键操作。`preventDefault()`方法是与`Event`类对象关联的一种 JavaScript 方法。我们可以确认，只有数字键和移动键会被输入字段接受。

### 步骤 2：组件渲染时将焦点自动赋予输入字段

让我们增强之前的程序，在组件渲染时自动将焦点赋予输入字段（无需点击它）。我们使用 JavaScript 中定义的`focus()`方法来实现这一点，该方法用于我们希望赋予焦点的 DOM 元素。为此，我们需要从 JavaScript 或 JSX 代码中访问 DOM 元素。React 引入了引用的概念（简称为 refs）来解决这个问题。React 提供了`useRef()`方法，该方法返回一个引用，可以通过 HTML 的`ref`属性放置在 JSX 代码中。

让我们修改`Counter`组件的代码，使用此功能来实现焦点管理：

**自动将焦点赋予输入字段（文件`src/Counter.js`）**

```
import { useState, useEffect, useRef } from "react";
function Counter() {
const [value, setValue] = useState("");
const refCounter = useRef();
useEffect(function() {
refCounter.current.focus();  // refCounter.current 表示与该引用关联的 DOM 元素
}, );
function change(event) {
setValue(event.target.value);
}
function keydown(event) {
// 在控制台中显示按下的键
console.log(event.key);
// 允许退格键、删除键、方向左键、方向右键和 Tab 键
if (["Backspace", "Delete", "ArrowLeft", "ArrowRight", "Tab"].includes(event.key)) return;
// 然后禁止除 0 到 9 之外的所有其他键
if (event.key  "9") event.preventDefault();
}
return (

Counter :

Input Value : {value}

)
}
export default Counter;
```

让我们解释一下之前的代码：

首先，我们通过语句`refCounter = useRef()`获取一个名为`refCounter`的引用。这个`refCounter`引用也在 JSX 代码中使用`ref`属性进行标识，具体是在`<input>`元素中写入了`ref={refCounter}`。这就在 JSX 代码和前面的 JavaScript 代码之间建立了连接。

接下来，我们需要能够将焦点赋予`refCounter`引用的元素。为此，我们使用`useEffect(callback, )`方法，其中我们提供了一个空数组作为第二个参数。这个空数组表示回调函数只应在组件创建后执行一次。

通过`refCounter`的`current`属性（即`refCounter.current`）来访问被引用的 DOM 元素。对此 DOM 元素调用`focus()`方法，即可在组件渲染时直接赋予其焦点。

我们验证一下，在程序启动时输入字段会立即获得焦点（图 3-7）。

![](img/611554_1_En_3_Fig7_HTML.jpg)

React 应用截图。主菜单包含文件、编辑、查看、历史、书签、工具和帮助等选项。计数器和输入值的输入字段为空白。

**图 3-7** 输入字段立即获得焦点

在下一节中，我们进一步增强程序，允许显示多个计数器，并在字段中输入数字时显示它们的总和。

### 步骤 3：显示多个计数器并实时显示它们的和

现在，我们希望显示多个计数器，并在输入字段中输入数字时显示所有计数器的总和。

例如，有三个计数器，在第一个中输入 10，第二个中输入 20，第三个中输入 30，则会显示总和为 60，如图 3-8 所示。

![](img/611554_1_En_3_Fig8_HTML.jpg)

React 应用截图。主菜单包含文件、编辑、查看、历史、书签、工具和帮助等选项。输入字段包含一些值。计数器 10，输入值为 10。计数器 20，输入值为 20。计数器 30，输入值为 30。总计 60。

**图 3-8** 三个计数器总和的计算

为了实现这一点，我们修改`App`和`Counter`组件。`App`组件引入了一个名为`"total"`的新响应式变量，它将显示三个计数器的总和。这个响应式变量`"total"`被初始化为 0。

**显示计数器及其总和的 App 组件（文件`src/App.js`）**

```
import { useState } from "react";
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
const [total, setTotal] = useState(0);
return (

Total : {total}

)
}
export default App;
```

`"total"`变量被放置在`App`组件的状态中，并初始化为 0。由`useState()`返回的`setTotal()`函数用于更新这个响应式变量。这个`setTotal()`函数作为属性传递给`Counter`组件，以便它可以用来更新显示的总和。

使用作为属性传递的`setTotal()`函数的`Counter`组件如下所示：

**使用在`App`组件中定义的`setTotal()`方法的 Counter 组件（文件`src/Counter.js`）**



```javascript
import { useState, useEffect, useRef } from "react";
function Counter({setTotal}) {
const [value, setValue] = useState("");
const refCounter = useRef();
useEffect(function() {
refCounter.current.focus();  // refCounter.current 代表与该引用关联的 DOM 元素
}, []);
function change(event) {
var newValue = parseInt(event.target.value||0);
// 字段中的新值
setValue(newValue);
// 新总数
setTotal((total)=>(total-value));     // 减去旧值
setTotal((total)=>(total+newValue));  // 加上新值
}
function keydown(event) {
// 在控制台显示按下的键
console.log(event.key);
// 允许 Backspace、Delete、ArrowLeft、ArrowRight 和 Tab 键
if (["Backspace", "Delete", "ArrowLeft", "ArrowRight", "Tab"].includes(event.key)) return;
// 然后禁止除 0 到 9 之外的所有其他键
if (event.key  "9") event.preventDefault();
}
return (

计数器 :  
输入值 : {value}

)
}
export default Counter;
```

新总数的计算如下：

*   我们从总数中减去该字段的旧值。
*   然后我们将该字段的新值加到总数上。

例如，如果我们在最后一个计数器中输入 30，在输入 0 时，我们从总数中减去值 3，然后加上值 30。

注意，我们将 `setTotal()` 函数传递给了 `Counter` 组件，但并未传递 `total` 变量。没有必要传递 `total` 变量，因为我们使用 `setTotal(callback)` 函数，并将回调函数作为参数来更新总数（总数作为参数传递给回调函数）。

现在，让我们看看如何进一步提高这个程序的功能。

### 第 4 步：让第一个显示的计数器获得焦点

当你启动上一个程序时，你可能会注意到最后一个显示的计数器的输入字段获得了焦点。这是因为 `Counter` 组件将焦点赋予输入字段，因此最后一个显示的计数器最终获得了焦点。

相反，我们希望将焦点分配给一个 `Counter` 组件的输入字段，该组件有一个新属性，我们称之为 `focus`。`Counter` 组件中存在 `focus` 属性，表示该 `Counter` 组件应该获得焦点：

*   如果有多个 `Counter` 组件具有此属性，则最后指定的 `Counter` 组件将获得焦点。
*   如果没有 `Counter` 组件具有 `focus` 属性，则不会将焦点分配给任何字段。

`App` 和 `Counter` 组件都进行了修改。在 `App` 组件中，我们通过在该组件中使用 `focus` 属性来指示第一个 `Counter` 组件应该获得焦点：

*在 `Counter` 组件中指示 `focus` 属性的 App 组件（文件 `src/App.js`）*

```javascript
import { useState } from "react";
import logo from './logo.svg';
import './App.css';
import Counter from "./Counter.js";
import React from "react";
function App() {
const [total, setTotal] = useState(0);
return (

总数 : {total}

)
}
export default App;
```

因此，我们在第一个 `Counter` 组件中指示了 `focus` 属性。无需为此属性提供值；其存在本身就足以表示该组件应该获得焦点。

集成 `focus` 属性并将焦点分配给使用此属性的组件的 `Counter` 组件变为：

*使用 `focus` 属性的 Counter 组件（文件 `src/Counter.js`）*

```javascript
import { useState, useEffect, useRef } from "react";
function Counter({setTotal, focus}) {
const [value, setValue] = useState("");
const refCounter = useRef();
useEffect(function() {
// 如果指示了 "focus" 属性，则将焦点赋予该字段
if (focus) refCounter.current.focus();
}, []);
function change(event) {
var newValue = parseInt(event.target.value||0);
// 字段中的新值
setValue(newValue);
// 新总数
setTotal((total)=>(total-value));     // 减去旧值
setTotal((total)=>(total+newValue));  // 加上新值
}
function keydown(event) {
// 在控制台显示按下的键
console.log(event.key);
// 允许 Backspace、Delete、ArrowLeft、ArrowRight 和 Tab 键
if (["Backspace", "Delete", "ArrowLeft", "ArrowRight", "Tab"].includes(event.key)) return;
// 然后禁止除 0 到 9 之外的所有其他键
if (event.key  "9") event.preventDefault();
}
return (

计数器 :  
输入值 : {value}

)
}
export default Counter;
```

我们验证第一个计数器现在拥有焦点（图 3-9）。

![React 应用截图。主菜单有文件、编辑、查看、历史、书签、工具和帮助选项。计数器和输入值的输入字段均为空白。总数为 0。](img/611554_1_En_3_Fig9_HTML.jpg)

**图 3-9** 第一个显示的计数器获得焦点

## 结论

我们学习 React 之旅的第三天专注于 React 的事件处理。我们学习了如何在 React 组件中创建事件处理器，以使我们的用户界面更具交互性。

现在，我们已经准备好继续探索 React，并更深入地研究这个令人兴奋的 JavaScript 库所提供的可能性，我们将进入 React Hook 的全面学习。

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

# 5. 第 5 天：实际应用——使用 React 管理任务列表

在本章中，我们将通过创建一个管理任务列表的应用，将之前几天学到的所有知识付诸实践。我们将使用组件、事件和 Hook 来创建一个动态且交互式的用户界面，允许用户添加、编辑和删除列表中的任务。我们还将看到如何使用状态和表单处理来管理 React 应用中的数据。

通过创建这个应用，你不仅将实践前几章学到的概念，还将发现如何逐步将这些元素组合起来，创建一个完整的 React 应用。准备好将你的 React 技能付诸实践了吗？让我们开始吧！

## 应用界面

首先，让我们展示应用的界面来解释其功能。我们将在本章剩余部分编写 React 代码。

最初，任务列表是空的。图 [5-1] 中的“Add Item”按钮允许你每次点击向列表中插入一个新项目。

![React App 页面截图，带有菜单栏。它有一个名为“add item”的图标。](img/611554_1_En_5_Fig1_HTML.jpg)

**图 5-1** 应用启动界面

让我们多次点击“Add Item”按钮（这里点击三次，见图 [5-2]）。

![React App 页面截图，带有菜单栏。它有一个名为“add item”的图标。它显示了已添加三个项目。每个项目旁边都有修改和删除图标。](img/611554_1_En_5_Fig2_HTML.jpg)


### 图 5-2  
点击三次“添加项目”按钮后  

每个插入的项目在列表中都会被分配一个索引（从 1 开始）（例如项目 1、项目 2 等）。列表中每个项目的旁边会添加一个“删除”按钮和一个“修改”按钮。  

让我们点击第二行（项目 2）的“修改”按钮。该项目的文本将被替换为一个输入框，光标在其中闪烁，以便进行编辑（见图 5-3）。  

![](img/611554_1_En_5_Fig3_HTML.jpg)  

React 应用页面截图，带有菜单栏。其中有一个名为 `add item` 的图标。画面显示已添加三个项目。项目 2 可以使用 `modify` 图标进行修改。  

### 图 5-3  
列表中的第二个项目可被修改  

让我们在输入框中输入文本“已修改的项目 2”（图 5-4）。  

![](img/611554_1_En_5_Fig4_HTML.jpg)  

React 应用页面截图，带有菜单栏。其中有一个名为 `add item` 的图标。画面显示已添加三个项目。项目 2 正在通过 `modify` 图标进行编辑。  

### 图 5-4  
编辑列表项  

要应用对项目的修改，你需要点击页面上的其他位置来退出输入框（图 5-5）。  

![](img/611554_1_En_5_Fig5_HTML.jpg)  

React 应用页面截图，带有菜单栏。其中有一个名为 `add item` 的图标。画面显示已添加三个项目。项目 2 已被修改，项目 1 和项目 3 未被修改。  

### 图 5-5  
项目的修改已应用  

最后，让我们点击第一行和第三行的“删除”按钮（图 5-6）。  

![](img/611554_1_En_5_Fig6_HTML.jpg)  

React 应用页面截图，带有菜单栏。其中有一个名为 `add item` 的图标。画面显示被修改后的项目 2。  

### 图 5-6  
删除第一个和最后一个项目后  

现在让我们看看如何使用 React 创建这个应用。  

## 使用 `create-react-app` 创建应用  

我们通过在命令提示符中输入命令 `create-react-app list` 来创建“列表”应用。我们将使用此命令创建的目录结构，特别是在所创建应用的 `src` 目录中使用或创建新文件。  

![](img/611554_1_En_5_Fig7_HTML.jpg)  

页面截图。显示新 React 应用的安装程序。它通过 `cra-template` 安装 `react`、`react-dom` 和 `react-scripts`。  

### 图 5-7  
创建“列表”应用  

一旦应用创建完成，启动服务器的命令会显示在应用创建过程的末尾（图 5-8）。  

![](img/611554_1_En_5_Fig8_HTML.jpg)  

页面截图。显示一个程序，你可以运行多个命令，如 `npm start`、`npm run build`、`npm test` 和 `npm run eject`。  

### 图 5-8  
应用创建结束  

要启动位于 URL `http://localhost:3000` 的应用，只需依次输入命令 `cd list` 和 `npm start`。  

## 将应用拆分为组件  

根据前面列出的应用界面截图，我们已经可以识别出应用的主要组件：  

- `App` 组件是包含其他组件的主要应用组件。  
- `Items` 组件对应项目列表。  
- `Item` 组件对应列表中的单个项目。  

因此，`App` 组件将包含“添加项目”按钮和 `Items` 组件。  
为了管理项目列表，我们将使用一个响应式变量 `items`，它是一个数组，包含列表中每个项目的名称。每当插入、删除或修改项目时，这个响应式变量 `items` 都会被更新。由于在点击位于 `App` 组件中的“添加项目”按钮时需要访问它，因此我们将把这个响应式变量集成到 `App` 组件中。



### 向列表中添加条目

现在，我们来探讨如何执行各种列表操作，具体包括：

- 向列表中添加条目
- 从列表中删除条目
- 修改列表中的条目

我们先从研究如何向列表中添加条目开始。

我们将按照之前描述的方式实现 `App`、`Items` 和 `Item` 组件。随着我们添加更多功能，这些组件也会相应调整。在当前阶段，我们的重点是处理“添加条目”按钮的点击事件。  
这些文件位于 `list` 应用的 `src` 目录下。我们将修改 `App` 组件的 `App.js` 文件，并为 `Items` 和 `Item` 组件生成必要的文件。

`App` 组件的概要如下：

**App 组件（文件 `src/App.js`）**

```javascript
import logo from './logo.svg';
import './App.css';
import { useState } from "react";
import Items from "./Items";
function App() {
const [items, setItems] = useState([]);
function add() {
var item = "Item " + (items.length + 1);
items.push(item);
setItems([...items]);
}
return (
<div className="App">
  <header className="App-header">
    <img src={logo} className="App-logo" alt="logo" />
    <p>
      <button onClick={add}>Add Item</button>
    </p>
    <Items items={items} />
  </header>
</div>
);
}
export default App;
```

解释：

- 我们使用 `useState()` 钩子来定义响应式变量 `items`，并将其初始化为空数组 `[]`。该变量将存储与列表中条目关联的字符串，这些字符串的格式为 `"Item"` + `(items.length + 1)`。列表初始为空，因此初始化为 `[]`。
- 为了修改这个响应式变量的内容，我们使用由 `useState()` 返回的 `setItems()` 方法。当使用 `setItems()` 修改列表时，我们传入一个新数组作为参数，因为触发变量更新的是数组引用的改变，而不是其内容的修改。因此，我们使用 `[...items]` 来创建一个包含相同内容但具有不同内存引用的新数组。
- `App` 组件返回的 JSX 代码包含“添加条目”按钮，该按钮有一个 `onClick` 事件用于处理按钮点击，同时也包含了要显示的条目列表，该列表与 `Items` 组件关联。我们将存储在响应式变量 `items` 中的条目列表传递给该组件。`Items` 组件将使用这个 `items` 参数来显示它所包含的条目列表。

注意，返回的 JSX 代码必须始终有一个根元素来包裹所有其他元素。由于 `<button>` 和 `<Items>` 元素没有共同的根元素，我们使用 `<>` 和 `</>` 添加了一个虚拟的根元素。

我们还需要修改包含应用样式的 `App.css` 文件。我们只想在显示的元素和窗口边缘之间添加 10 像素的外边距。

**应用样式（文件 `src/App.css`）**

```css
body {
margin : 10px;
}
```

### Items 组件

接下来我们来描述应用的其他组件。先从用于整体显示列表的 `Items` 组件开始。

**Items 组件（文件 `src/Items.js`）**

```javascript
import Item from "./Item";
function Items({ items }) {
return (
<div>
  {items.map(function (item, index) {
    return <Item key={index} item={item} />;
  })}
</div>
);
}
export default Items;
```

在 `Items` 组件的参数中，我们以 `{items}` 的形式指定了传递给它的 `items` 属性的名称。然后通过 `map()` 方法使用这个 `items` 参数，为列表中的每一项返回要显示的 JSX 代码。  
对于列表中的每一项，我们返回一个新组件，此处命名为 `Item`，并向其传递要显示的条目文本（通过 `item` 属性）以及该项在列表中的索引（通过 `key` 属性），因为我们知道 React 要求显示的列表中的每个元素都必须有一个 `key` 属性，且该属性值在列表中唯一。

### Item 组件

现在，让我们看看 `Item` 组件的描述，它是我们应用的最后一个组件。这个 `Item` 组件使用传递给它的 `name` 属性（包含要显示的条目文本）来显示列表中的一项。

**Item 组件（文件 `src/Item.js`）**

```javascript
function Item({ name }) {
return (
<li>{name}</li>
);
}
export default Item;
```



```jsx
function Item({name, index, setItems}) {
  function remove() {
    setItems(function(items) {
      items = items.filter(function(item, i) {
        if (index == i) return false;
        else return true;
      });
      return [...items];
    });
  }
  return (
    <li>
      {name}
      &nbsp;
      Modify
      &nbsp;
      Remove
    </li>
  );
}
export default Item;
```

`Item`组件用于展示列表项的文本（包含在`"item"`属性中），以及当前处于未激活状态的`Modify`和`Remove`两个按钮。

接下来，我们验证能否通过点击`Add Item`按钮向列表中添加项目（图 5-9）。

![](img/611554_1_En_5_Fig9_HTML.jpg)

这是带有菜单栏的 React 应用页面截图。页面上有一个名为`add item`的图标，显示已添加了三个项目。每个列表项旁边都有`modify`和`remove`图标。

**图 5-9** 向列表中插入三个项目

向列表插入功能正常。接下来，我们来看看如何从列表中移除项目。

## 从列表中移除项目

要从列表中移除项目，只需点击`Item`组件中的`Remove`按钮即可。我们将在`Item`组件中创建一个名为`remove()`的方法，该方法负责从列表中移除项目。

从列表中移除项目时，需要更新`App`组件中的响应式变量`"items"`。这种更新只能通过使用`App`组件中`useState()`返回的`setItems()`函数来实现。

因此，`Item`组件需要能够访问并更新位于父组件（`App`组件）中的这个响应式变量`"items"`。为此，我们将把`setItems()`方法作为一个属性传递下去。我们将引入一个新属性，例如命名为`setItems`，其值为`{setItems}`。该属性将从`App`组件传递到`Items`组件，然后再传递到`Item`组件。这将使`Item`组件能够更新位于`App`组件中的响应式变量`"items"`。

值得注意的是，我们也可以使用`useContext()`钩子，它支持在组件与其直接或嵌套的子组件之间共享数据。这样就不需要将`setItems()`更新函数传递给其他组件了。

此外，我们还需要传递待删除项目在列表中的索引。为此，我们在`Item`组件中使用`"index"`属性。当在`Items`组件中创建每个`Item`组件时，会设置这个`"index"`属性。

请注意，项目的索引也用于`"key"`属性，但该属性是 React 内部的，不能在我们的组件中直接使用。

需要修改`App`组件，以便在`App`组件内创建`Items`组件时，加入`setItems`属性。

现在的`App`组件如下所示：

*App 组件 (`src/App.js` 文件)*

```jsx
import logo from './logo.svg';
import './App.css';
import { useState } from "react";
import Items from "./Items";
function App() {
  const [items, setItems] = useState();
  function add() {
    var item = "Item " + (items.length + 1);
    items.push(item);
    setItems([...items]);
  }
  return (
    <div>
      <div>
        <button onClick={add}>Add Item</button>
      </div>
      <Items items={items} setItems={setItems} />
    </div>
  );
}
export default App;
```

需要修改`Items`组件，使其能够接收传递进来的`setItems`属性，并在创建每个`Item`组件时添加`index`属性。

现在的`Items`组件如下所示：

*Items 组件 (`src/Items.js` 文件)*

```jsx
import Item from "./Item";
function Items({ items, setItems }) {
  return (
    <ul>
      {items.map(function (item, index) {
        return <Item name={item} index={index} setItems={setItems} />;
      })}
    </ul>
  );
}
export default Items;
```

最后，需要修改`Item`组件，使其通过组件内新增的`remove()`方法来处理`Remove`按钮的点击事件。`index`和`setItems`属性会被传递到该组件。

现在的`Item`组件如下所示：

*Item 组件 (`src/Item.js` 文件)*

```jsx
function Item({name, index, setItems}) {
  function remove() {
    setItems(function(items) {
      items = items.filter(function(item, i) {
        if (index == i) return false;
        else return true;
      });
      return [...items];
    });
  }
  return (
    <li>
      {name}
      &nbsp;
      <button onClick={modify}>Modify</button>
      &nbsp;
      <button onClick={remove}>Remove</button>
    </li>
  );
}
export default Item;
```

通过组件属性传递进来的`setItems()`函数在`Item`组件内部变得可访问。这里也可以通过`setItems(callback)`中的回调函数来访问响应式变量`"items"`。

要从列表中移除一个项目，只需使用`setItems()`函数更新响应式变量`"items"`即可。`Array`类的`filter()`方法允许我们返回一个新数组，其中对于要保留的元素返回`true`，对于要移除的元素返回`false`。在本例中，除了具有指定`index`属性的元素外，我们保留所有其他元素。

此外，为了触发响应式变量的更新，我们需要返回它的一个新引用，因此使用`[...items]`创建了一个新数组。这会创建一个具有新内存地址的新数组，其中包含与之前相同的元素。

> **注意**  
> JavaScript 中的`filter()`方法会返回一个具有新内存引用的新数组。因此，这里不需要使用数组解构`return [...items]`，我们可以简单地使用指令`return items`。

让我们验证一下这个功能是否有效。我们创建了四个项目，然后移除了第二个和第三个项目。只剩下第一个和第四个项目（见图 5-10）。

![](img/611554_1_En_5_Fig10_HTML.jpg)

这是带有菜单栏的 React 应用页面截图。页面上有一个名为`add item`的图标，显示已添加了`Item 1`和`Item 4`两个项目。每个列表项旁边都有`modify`和`remove`图标。

**图 5-10** 从列表中移除项目

我们已经了解了如何向列表中添加和移除项目。现在，让我们看看如何修改它们。

## 修改列表中的项目

修改列表中的项目实现起来稍微复杂一些。让我们一步步来理解需求。

首先，我们需要将列表项的文本转换成一个输入字段，该字段初始时包含列表项的文本。程序的变化将发生在`Item`组件内部。

### 第 1 步：修改项目

为了根据是否点击了`Modify`按钮来显示输入字段或纯文本，我们使用一个新的响应式变量`"modifyOn"`。这是一个布尔变量，如果显示输入字段（已点击`Modify`按钮），则设为`true`；如果只显示纯文本（未点击`Modify`按钮），则设为`false`。这个响应式变量`"modifyOn"`初始化为`false`，当点击`Modify`按钮时变为`true`。

使用响应式变量允许我们在变量被修改时动态更改显示，这正是响应式变量的作用。

因此，`Item`组件变成如下所示。后续页面会进一步修改它以逐步达到最终目标，以便更好地理解。

*Item 组件 (`src/Item.js` 文件)*

```jsx
import { useState } from "react";
function Item({name, index, setItems}) {
  const [modifyOn, setModifyOn] = useState(false);
  function remove() {
    setItems(function(items) {
      items = items.filter(function(item, i) {
        if (index == i) return false;
        else return true;
      });
      return [...items];
    });
  }
  function modify() {
    setModifyOn(!modifyOn);
  }
  return (
    <li>
      { modifyOn ?
        <input type="text" value={name} /> :
        {name}
      }
      &nbsp;
      <button onClick={modify}>Modify</button>
      &nbsp;
      <button onClick={remove}>Remove</button>
    </li>
  );
}
export default Item;
```

如前所述，我们使用了初始化为`false`的响应式变量`"modifyOn"`。当点击`Modify`按钮时，该变量会在`modify()`函数中被修改，该函数由`Modify`按钮点击触发。

组件的 JSX 代码利用响应式变量`"modifyOn"`的值来决定显示输入字段还是文本元素。在这两种情况下，我们都在输入字段或文本元素中显示项目`{name}`的值。

让我们运行这个程序，同时使用`F12`打开控制台，其中包含任何潜在的错误信息。我们插入一个项目，然后点击`Modify`按钮（图 5-11）。



# Markdown 排版结果

![](img/611554_1_En_5_Fig11_HTML.jpg)

一张包含菜单栏的 React 应用页面截图。页面上有一个名为“添加项目”的图标。它提供了添加项目 1 的空间。控制台下方显示了警告信息。

## 图 5-11 点击修改按钮

我们观察到，点击修改按钮会在输入字段和文本元素之间切换显示。实际上，修改组件内的响应式变量（此处为 `modifyOn`）会触发组件的更新，从而重新渲染。控制台中的消息（此处为警告）提示我们需要在输入字段中实现 `onChange` 事件。由于我们初始化了该字段的 `value` 属性，因此也需要处理其可能的变化。

接下来，让我们在输入字段中实现 `onChange` 事件的处理。目前，我们将其内容显示在控制台中（即 `event.target.value` 的值）。

#### 处理输入字段中的 onChange 事件（`src/Item.js` 文件）

```
import { useState } from "react";
function Item({name, index, setItems}) {
const [modifyOn, setModifyOn] = useState(false);
function remove() {
setItems(function(items) {
items = items.filter(function(item, i) {
if (index == i) return false;
else return true;
});
return [...items];
});
}
function modify() {
setModifyOn(!modifyOn);
}
function change(event) {
console.log(event.target.value);
}
return (

{ modifyOn ?
 :
{name}
}
&nbsp;
修改
&nbsp;
移除

);
}
export default Item;
```

让我们在输入字段中输入字符，例如，依次输入“a”、“b”、“c”、“d”，最后输入“e”（见图 5-12）。

![](img/611554_1_En_5_Fig12_HTML.jpg)

一张包含菜单栏的 React 应用页面截图。页面上有一个名为“添加项目”的图标。它提供了添加项目 1 的空间。在控制台按钮下方，显示了包含 5 个项目的列表。

## 图 5-12 修改输入字段：它并未更新

我们可以看到，字符能被 `onChange` 事件正确捕获，但在输入字段中却不可见，输入字段保持原样。实际上，要修改输入字段，我们需要更新组件的显示，因为输入字段的 `value` 属性初始设置为初始值，即项目的文本，也就是 `{name}`。输入字段的 `value` 属性需要反映每次键入字符后在输入字段中的当前值。

为了实现这一点，我们使用一个新的响应式变量，此处命名为 `text`，它将用于存储和显示输入字段中的值。

让我们在 `Item` 组件中使用响应式变量 `text` 来处理输入字段的修改：

#### 修改输入字段（`src/Item.js` 文件）

```
import { useState } from "react";
function Item({name, index, setItems}) {
const [modifyOn, setModifyOn] = useState(false);
const [text, setText] = useState(name);
function remove() {
setItems(function(items) {
items = items.filter(function(item, i) {
if (index == i) return false;
else return true;
});
return [...items];
});
}
function modify() {
setModifyOn(!modifyOn);
}
function change(event) {
console.log(event.target.value);
setText(event.target.value);
}
return (

{ modifyOn ?
 :
{text}
}
&nbsp;
修改
&nbsp;
移除

);
}
export default Item;
```

`text` 变量会在键入字符时由 `onChange` 事件触发更新。这个 `text` 变量是响应式的，并且在 JSX 代码中显示，取代了非响应式的 `name` 变量。这使得每次键入字符时，输入字段中显示的文本能够更新。

让我们像之前一样显示输入字段并输入字符。我们可以看到，键入的字符能同时在控制台和输入字段中正确显示（图 5-13）。

![](img/611554_1_En_5_Fig13_HTML.jpg)

一张包含菜单栏的 React 应用页面截图。页面上有一个名为“添加项目”的图标。它提供了添加项目 1 a b c d e 的空间。在控制台按钮下方，显示了包含 5 个项目的列表。

## 图 5-13 修改输入字段：它终于更新了

接下来，我们进入下一步，即考虑修改输入字段。

### 步骤 2：验证修改

输入字段已变得可编辑。现在，我们需要通过重新显示文本元素（替换输入字段）并在项目列表（响应式 `items` 变量中）中更新此元素，来处理离开输入字段（`onBlur` 事件）的情况：

- 要恢复文本元素以替换输入字段，只需将响应式变量 `modifyOn` 设置为 false。
- 要修改响应式 `items` 变量中元素的值，请更新 `items` 数组中的元素，然后使用 `return [...items]` 返回一个新数组。

让我们修改 `Item` 组件以纳入这些更改。

#### `Item` 组件（`src/Item.js` 文件）

```
import { useState } from "react";
function Item({name, index, setItems}) {
const [modifyOn, setModifyOn] = useState(false);
const [text, setText] = useState(name);
function remove() {
setItems(function(items) {
items = items.filter(function(item, i) {
if (index == i) return false;
else return true;
});
console.log(items);
return [...items];
});
}
function modify() {
setModifyOn(!modifyOn);
}
function change(event) {
// console.log(event.target.value);
setText(event.target.value);
}
function blur(event) {
// 移除输入字段
setModifyOn(false);
// 修改 items 变量中的项目
setItems(function(items) {
items[index] = event.target.value;
return [...items];
});
}
return (

{ modifyOn ?
 :
{text}
}
&nbsp;
修改
&nbsp;
移除

);
}
export default Item;
```

我们还添加了一个控制台日志，用于在每次从列表中移除项目后显示响应式变量 `items`。这有助于验证移除功能是否仍正常工作。

让我们向列表中插入三个项目，然后移除列表中的第一个项目。观察控制台中显示的响应式变量 `items` 的值，并将其与页面上显示的列表进行比较（见图 5-14）。

![](img/611554_1_En_5_Fig14_HTML.jpg)

一张包含菜单栏的 React 应用页面截图。页面上有一个名为“添加项目”的图标。它显示已添加两个项目。项目列表中的每个项目旁边都有修改和移除图标。同时显示了包含项目 2 和项目 3 的数组。

## 图 5-14 移除第一个项目后的列表



我们观察到，控制台中的 `items` 变量与预期结果一致，但页面显示却没有更新！即使第一个列表项本应被移除，它却依然存在。造成这种不一致的原因可能是什么？

在 React 中，`key` 属性用于帮助 React 识别列表中的每一项。当 React 更新列表内容时，它会基于列表项的键（`key` 属性）来比较新旧两个列表。这使得 React 能够确定哪个列表项被添加、移除或修改。为每个列表项赋予唯一的键非常重要，因为这能让 React 区分每一项，并在发生变化时正确地更新它们。如果两个列表项拥有相同的键，React 将不知道应该更新哪一个，从而导致意想不到的行为。

此外，每个列表项都应始终使用之前分配给它的同一个键。这确保了 React 不会在每次更新列表时都创建新的项，从而避免潜在的性能问题。

总之，在列表中使用唯一且一致的键，对于确保 React 在更新列表内容时正常运行至关重要。因此，需要对程序进行修改，以便每个列表项都关联一个唯一的键，这个键不能是该项在列表中的索引。在因移除项而修改列表的情况下，使用索引作为键将不具有唯一性。

### 步骤 3：为 `key` 属性分配一个唯一值

为了给每个列表项的 `key` 属性分配一个唯一值，我们使用一个名为 `key` 的响应式变量，该变量将使用 `useState()` 返回的 `setKey(value)` 方法进行更新。

现在，放入 `items` 数组中的每一项都将是一个对象 `{ name, key }`，这使得我们能够知道与每个列表项关联的唯一 `key`。

因此，`App` 组件修改如下：

*App 组件（src/App.js 文件）*

```
import logo from './logo.svg';
import './App.css';
import { useState } from "react";
import Items from "./Items";
function App() {
const [items, setItems] = useState();
const [key, setKey] = useState(1);
function add() {
var name = "Item " + key;  // Item 1, Item 2, ...
setKey(key+1);  // 获取与列表项关联的下一个键
items.push({name, key});
setItems([...items]);
console.log(items);
}
return (

Add Item

);
}
export default App;
```

需要修改 `Items` 组件以适应 `items` 数组的新结构。

*Items 组件（src/Items.js 文件）*

```
import Item from "./Item";
function Items({ items, setItems }) {
return (

{items.map(function (item) {
var {name, key} = item;
return ;
})}

);
}
export default Items;
```

现在，在 `Item` 组件中使用的 `key` 属性对于每个列表项都是唯一的。`index` 属性也被设置为 `key` 键的值。

`Item` 组件也相应修改，以便对某个项的修改或移除操作是基于与该项关联的 `key` 键的值（该值设置在 `index` 属性中）来执行的。

为什么要使用两个属性（`key` 和 `index`）来引用同一个值？

React 为了其内部运作，要求使用 `key` 属性，并且该属性必须为列表中的每一项提供唯一值。然而，我们无法直接在程序中操作这个 `key` 属性，因此这里使用了另一个名为 `index` 的属性，它持有相同的值。我们可以在程序中操作这个 `index` 属性来执行相关操作。

*Item 组件（src/Item.js 文件）*

```
import { useState } from "react";
function Item({name, index, setItems}) {
const [modifyOn, setModifyOn] = useState(false);
const [text, setText] = useState(name);
function remove() {
setItems(function(items) {
items = items.filter(function(item) {
// 移除索引等于 item.key 的项
if (index == item.key) return false;  // 移除
else return true;  // 保留
});
console.log(items);
return [...items];
});
}
function modify() {
setModifyOn(!modifyOn);
}
function change(event) {
// console.log(event.target.value);
setText(event.target.value);
}
function blur(event) {
// 移除输入框
setModifyOn(false);
// 修改 items 变量中的项
setItems(function(items) {
items = items.map(function(item) {
// 修改索引等于 item.key 的项
if (index == item.key) item.name = event.target.value;
return item;
});
return [...items];
});
}
return (

{ modifyOn ?
 :
{text}
}
&nbsp;
Modify
&nbsp;
Remove

);
}
export default Item;
```

让我们验证这些修改是否产生了预期的变化。我们创建三个列表项，然后移除第一个。之前的 bug 现在已经解决了（参见图 5-15）。

![](img/611554_1_En_5_Fig15_HTML.jpg)

一个带有菜单栏的 React 应用页面的截图。它有一个名为“add item”的图标。界面显示已添加了两个项目。每个列表项旁边都有“修改”和“移除”图标。在控制台按钮下显示了数组内容。

**图 5-15** 修改和移除项目后的正确显示

在这个例子中，我们展示了在 React 的列表项中为 `key` 属性分配唯一值的重要性。这个值必须是唯一的，无论列表中现有或将来可能有哪些项目。

### 步骤 4：直接将焦点获取到输入字段

最后，我们需要确保在点击 `Modify` 按钮时，输入字段能直接获得焦点，而不是需要用户再点击字段内部来聚焦。

为了实现这一点，我们将使用上一章解释过的 `useRef()` 钩子。我们将在 `Item` 组件中 JSX 代码的 `<input>` 元素上设置 `ref` 属性。`ref` 属性的值应来自组件代码中先前调用 `useRef()` 钩子所获得的值。

例如，如果我们定义 `const refInput = useRef()`，我们将在 `<input>` 元素的 JSX 代码中使用 `ref={refInput}`。然后，可以使用语句 `refInput.current.focus()` 来调用 `focus()` 方法。

何时使用这条指令？

这条指令应该在输入字段出现在 `Item` 组件中时使用，即在点击 `Modify` 按钮之后。React 允许使用 `useEffect()` 钩子在每次组件渲染或更新后执行操作，该钩子会在此时被调用。实际上，在组件中将文本字段转换为输入字段对应于组件的更新。

然而，有必要确保组件的更新涉及显示输入字段（`Item` 组件可以在没有输入字段的情况下显示或更新）。为此，只需在 `useEffect()` 钩子内测试 `refInput.current` 的值是否存在即可。如果存在，则表示输入字段在渲染期间存在，我们可以对此变量使用 `focus()` 方法。否则，在渲染项时会发生错误，因为输入字段不存在。

让我们使用 `useRef()` 和 `useEffect()` 钩子在输入字段创建时为其赋予焦点。

*Item 组件（src/Item.js 文件）*



```jsx
import { useState, useEffect, useRef } from "react";
function Item({name, index, setItems}) {
const [modifyOn, setModifyOn] = useState(false);
const [text, setText] = useState(name);
const refInput = useRef();
useEffect(function() {
// 如果输入框存在，则给予焦点
if (refInput.current) refInput.current.focus();
});
function remove() {
setItems(function(items) {
items = items.filter(function(item) {
// 移除索引等于 item.key 的项
if (index == item.key) return false;  // 移除
else return true;  // 保留
});
console.log(items);
return [...items];
});
}
function modify() {
setModifyOn(!modifyOn);
}
function change(event) {
// console.log(event.target.value);
setText(event.target.value);
}
function blur(event) {
// 移除输入框
setModifyOn(false);
// 修改 items 变量中的项
setItems(function(items) {
items = items.map(function(item) {
// 修改索引等于 item.key 的项
if (index == item.key) item.name = event.target.value;
return item;
});
return [...items];
});
}
return (

{ modifyOn ?
 :
{text}
}
&nbsp;
修改
&nbsp;
删除

);
}
export default Item;
```

我们来点击列表中第一个项目的 `修改` 按钮，焦点便会直接移动到输入框上（图 5-16）。

![](img/611554_1_En_5_Fig16_HTML.jpg)

React 应用的一个页面截图，显示有菜单栏。其中有一个名为“添加项目”的图标。页面显示已添加了三个项目。在项目列表中，每个项目旁边都有修改和删除图标。项目 1 正在被修改。

**图 5-16** 输入框直接获得焦点

## 结论

本章探索了如何使用 React 创建和管理列表。我们学习了如何处理带有唯一键的列表项，以及如何根据用户事件动态更新列表。本章所学技能对于创建各种类型的 Web 应用程序非常有用，包括企业仪表盘、待办事项应用或电子商务应用。通过运用这些技能，您能够创建动态且可交互的列表，从而使用户能够高效地操作和可视化数据。

现在，我们仅在 5 天内就完成了 React 的学习！您已掌握本书中有效使用 React 的基本要素，并理解了其内部运作机制。如果本书令您满意，恳请您在您使用的社交媒体平台上发表评论。除了购买本书，这将是对我最好的回报！

在下一章中，我们将为您总结之前使用的 JavaScript 特性。

# 6. JavaScript 要点回顾

这里是本书《5 天精通 React》的最后一章“JavaScript 要点回顾”。在深入 React 世界之前，回顾 JavaScript 的基础知识很重要。本章旨在帮助您回忆并复习本书中使用的关键 JavaScript 概念。

我们将涵盖诸如变量、数组、对象、箭头函数和模块等关键概念。我们还将探讨一些更高级的概念，比如异步函数。

*   如果您已经熟悉 JavaScript，本章将帮助您回忆并确保您拥有理解 React 代码示例所需的基础知识。
*   如果您是 JavaScript 新手，本章将为您提供扎实的基础，以便掌握我们将在全书中使用的概念。

准备好巩固您的 JavaScript 知识了吗？让我们开始吧！

## 在 JavaScript 中使用 `let` 和 `var` 关键字

在 JavaScript 中，`let` 和 `var` 是用于声明变量的两个关键字。两者之间的主要区别在于变量的作用域。`var` 关键字具有函数作用域，这意味着变量在其声明的函数内部以及该函数内部的任何位置都可以访问。

例如：

*使用 `var` 定义变量*

```javascript
function example() {
var x = 10;
if (true) {
var x = 20; // 变量 x 在函数 example() 内部是可访问的
}
console.log(x); // 显示 20
}
```

在这个例子中，变量 `x` 在函数 `example()` 内声明，但它在 `if` 块内也可以访问，因为 `var` 具有函数作用域。因此，编写 `var x = 20;` 并不会创建一个新变量，因为变量 `x` 之前已经声明过，并且可以直接在 `if` 块内访问。通过编写 `var x = 20;`，我们只是修改了之前创建的变量的值。

另一方面，`let` 关键字具有块级作用域，这意味着变量只能在其声明的块内以及该块内部的所有嵌套块中访问。

例如：

*使用 `let` 定义变量*

```javascript
function example() {
let x = 10;
if (true) {
let x = 20; // 变量 x 仅在 "if" 块内可访问
}
console.log(x); // 显示 10
}
```

在这个例子中，变量 `x` 在函数 `example()` 内声明。然而，在 `if` 块内第二次声明 `x` 创建了一个新的变量 `x`，它只能在该块内访问。`if` 块外部的变量 `x` 保持其初始值 10。

总而言之，`let` 和 `var` 的主要区别在于变量的作用域：`var` 具有函数作用域，而 `let` 具有块级作用域。通常建议在 JavaScript 代码中使用 `let` 而不是 `var`，因为它能更好地控制变量作用域，并有助于避免在不同块之间意外重用变量。

## 在 JavaScript 中使用 `const` 关键字

在 JavaScript 中，`const` 关键字用于声明一个在初始值赋值后无法重新赋值的变量。它创建了一个对值的常量、不可更改的引用。这意味着一旦将值赋给 `const` 变量，就不能在后面的代码中将其重新赋值为不同的值。

以下是对 `const` 关键字工作原理及其关键特性的说明：

使用 `const` 声明变量时，必须立即为其赋值。与 `var` 或 `let` 关键字不同，不能声明一个未初始化的 `const` 变量。

*声明和初始化*

```javascript
const pi = 3.14159;
```

一旦将值赋给 `const` 变量，其值就无法更改。尝试重新赋值 `const` 变量将导致错误。

*值不可变性*

```javascript
const pi = 3.14159;
pi = 3.14; // 这将导致错误
```

与使用 `let` 声明的变量一样，`const` 变量具有块级作用域。它们只能在定义它们的块（由花括号括起来）内访问。

*块级作用域*

```javascript
if (true) {
const message = "Hello";
console.log(message); // 可以
}
console.log(message); // 错误：'message' 未定义
```

如果已经用 `const` 声明了一个变量，就不能在同一作用域内声明另一个同名变量。

*不能重复声明*

```javascript
const value = 42;
const value = 100; // 错误：标识符 'value' 已声明
```

当将 `const` 用于对象和数组时，对对象或数组本身的引用是不可变的，但对象内的属性或数组内的元素仍然可以修改。

*修改对象的属性和数组的元素*

```javascript
const person = { name: "Alice", age: 30 };
person.age = 31; // 有效，修改对象内部的属性
const numbers = [1, 2, 3];
numbers.push(4); // 有效，向数组添加元素
```

总而言之，`const` 关键字用于声明在初始赋值后应保持不变的变量。它确保变量引用的不可变性，但使用 `const` 声明的对象和数组内部的属性或元素仍然可以修改。对于在变量整个作用域内不应更改的值，请使用 `const`。

## 在 JavaScript 中操作对象

在 JavaScript 中，对象的结构化和解构是允许高效数据操作的技术。



## JavaScript 中对象与数组的解构与构造

### 第一步：构造一个对象

构造对象是指为该对象定义一个数据结构。你可以通过一组属性及其对应的值来创建一个对象。例如，你可以按如下方式创建一个包含 `name`、`age` 和 `city` 属性的 `person` 对象：

*创建 `person` 对象*

```
const person = {
  name: "Gaby",
  age: 40,
  city: "Austin"
};
```

这样我们就可以访问 `person.name` (值为 “Gaby”)、`person.age` (值为 40) 和 `person.city` (值为 “Austin”)。

### 第二步：对象解构

另一方面，对象解构允许你提取对象属性并独立使用它们。例如，你可以按如下方式从 `person` 对象中提取 `name` 和 `age` 属性：

*解构 `person` 对象*

```
const { name, age } = person;
```

在这个例子中，我们创建了两个变量 `name` 和 `age`，它们与 `person` 对象中的同名属性相对应。现在我们可以独立于对象的其他部分来使用这些变量。解构也可以用于更简洁地将参数传递给函数。例如，你可以创建一个函数，它接受一个 `person` 对象作为参数并显示该人物的姓名和年龄：

*在函数定义中使用解构*

```
function displayNameAge({ name, age }) {
  console.log(`The name is ${name} and the age is ${age}`);
}
```

在这个例子中，我们使用解构从作为参数传入的 `person` 对象中提取 `name` 和 `age` 属性。我们现在可以像这样使用 `person` 对象来调用这个函数：

*使用该函数*

```
displayNameAge(person);
```

这将在控制台中显示 “The name is Gaby and the age is 40”。

总而言之，JavaScript 中的对象构造和对象解构是强大且高效的技术，可以实现简洁的数据操作。

### 第三步：将对象作为函数参数传递

在 JavaScript 中，`{ key1, key2 }` 这种写法被用于函数参数中，以执行对象解构。这种写法允许你解构一个字面量对象，提取指定属性关联的值，并将它们赋值给与属性同名的变量。

下面是一个例子来说明其用法：

*对象作为函数参数*

```
function displayDetails({ name, age }) {
  console.log(`Name: ${name}`);
  console.log(`Age: ${age}`);
}

const person = {
  name: "Gaby",
  age: 40,
  city: "Austin",
  profession: "Developer",
};

displayDetails(person);    // 显示 "Name: Gaby" 和 "Age: 40"
```

在这个例子中，`displayDetails()` 函数接受一个对象作为参数，并解构该对象以提取与 `name` 和 `age` 属性关联的值。然后使用提取出的值来显示该人物的详细信息。

需要注意的是，如果解构写法中指定的属性在对象中不存在，那么它的值将是 `undefined`。此外，还可以使用 `{ property: newVariable }` 这种语法来重命名提取出的变量。

总而言之，函数参数中的 `{ key1, key2 }` 写法允许进行对象解构，提取与指定属性关联的值。这带来了更简洁、更易读的代码，避免了在函数体内部直接访问属性。

### 第四步：在对象中使用 “...” 符号

现在我们来解释一下在对象中使用 “...” (三个连续的点) 符号的问题。JavaScript 中的 “...” 符号，也称为展开或剩余运算符，用于展开或收集数组或对象的元素。

当与对象一起使用时，“...” 符号会创建原始对象的一个浅拷贝，包含其所有属性及对应的值。例如：

*在对象中使用 “...” 符号*

```
const object1 = { x: 1, y: 2 };
const object2 = { ...object1 };
console.log(object2);     // { x: 1, y: 2 }
```

在这个例子中，“...” 符号被用来将 `object1` 的属性展开到 `object2` 中。这会创建 `object1` 的一个浅拷贝，具有相同的属性和值。

如果你写成 `const object2 = object1;`，那效果是完全不同的！这条语句创建了一个变量 `object2`，它与 `object1` 具有相同的内存引用，因此引用了与 `object1` 相同的内容。如果你修改了 `object1` 或 `object2` 的内容，另一个对象也会被相应修改。

“...” 符号也可以用于将多个对象合并成一个。例如：

*使用 “...” 合并对象*

```
const object1 = { x: 1, y: 2 };
const object2 = { z: 3 };
const object3 = { ...object1, ...object2 };
console.log(object3);    // { x: 1, y: 2, z: 3 }
```

在这个例子中，“...” 符号被用来将 `object1` 和 `object2` 对象的属性合并到一个新的对象 `object3` 中。

需要注意的是，“...” 符号只创建原始对象的一个浅拷贝。如果对象包含本身也是对象或数组的属性，这些属性不会被深拷贝，并且在原始对象和拷贝之间仍然是共享的（因为复制的是对象或数组的引用，所以它们在原始对象和新对象之间共享）。

---

## 在 JavaScript 中操作数组

在 JavaScript 中，数组是一种数据结构，允许你将多个元素存储为一个有序列表并进行访问。

### 第一步：构造一个数组

JavaScript 中的数组构造指的是创建、初始化和操作数组以存储和组织数据。

在 JavaScript 中，创建数组有几种方式。最常见的方式是声明一个空数组，然后使用 `push()` 方法添加元素。例如：

*使用 `push()` 方法创建数组*

```
let array = [];
array.push(1);
array.push(2);
array.push(3);
console.log(array);    // [1, 2, 3]
```

另一种常见的创建数组的方法是使用数组字面量表示法，它允许你在一步之内声明并初始化数组。例如：

*使用 `[]` 创建数组*

```
let array = [1, 2, 3];
console.log(array);    // [1, 2, 3]
```

### 第二步：数组解构

JavaScript 中的数组解构指的是将数组中的元素提取到单独的变量中。这个特性对于以更简洁和可读的方式操作数组非常有用。例如：

*将数组解构到单独的变量中*

```
let array = [1, 2, 3];
let [firstElement, secondElement, thirdElement] = array;
console.log(firstElement);   // 1
console.log(secondElement);  // 2
console.log(thirdElement);   // 3
```

### 第三步：在数组中使用 “...” 符号

解构还允许你使用 “...” 语法获取数组的一部分。例如：

*使用 “...” 符号解构数组*

```
let array = [1, 2, 3, 4, 5];
let [a, b, ...rest] = array;
console.log(a);     // 1
console.log(b);     // 2
console.log(rest);  // [3, 4, 5]
```

在这个例子中，“...” 符号被用来获取数组中剩余的元素，在将前两个元素分配给变量 `a` 和 `b` 之后。变量 `rest` 将包含元素 3、4 和 5，作为一个数组，即 `[3, 4, 5]`。

---

## 在 JavaScript 中使用模块的导入和导出

在 JavaScript 中，模块是可以包含函数、变量和类的代码文件，这些内容可以被导入并在其他代码文件中使用。模块允许对 JavaScript 代码进行结构化组织，使其更具模块化，更易于维护。

在 JavaScript 中，有多种定义和导入模块的方式，但最常见的方法是使用 `import` 和 `export` 语法。模块可以使用 `export` 和 `export default` 关键字导出，也可以使用 `import` 关键字导入。

下面是一个简单的例子，说明如何在 JavaScript 中创建和使用模块（文件 `myModule.js`）：

*文件: `myModule.js`*



```javascript
export const myVariable = "Hello world";
export function myFunction() {
console.log("This is my function");
}
export default class MyClass {
constructor() {
console.log("This is my class");
}
}
```

我们在模块 `myModule.js` 中导出了变量 `myVariable`、函数 `myFunction()` 和 JavaScript 类 `MyClass`。在另一个 JavaScript 文件（例如 `test.js`）中，我们导入这些先前导出的元素：

*文件：test.js*

```javascript
import { myVariable, myFunction } from './myModule.js';
import MyClass from './myModule.js';
console.log(myVariable);
myFunction();
const myInstance = new MyClass();
```

你也可以将 `import` 语句写成一行，如下所示：

*文件：test.js*

```javascript
import MyClass, { myVariable, myFunction } from './myModule.js';
console.log(myVariable);
myFunction();
const myInstance = new MyClass();
```

这样，我们就可以在 `test.js` 文件中访问 `myModule.js` 文件中导出的元素。

### 步骤 1：在 HTML 文件中使用模块

要在 HTML 文件中使用 JavaScript 模块，我们使用 `<script>` 标签，并将其 `type` 属性设置为 `module`。下面是一个导入名为 `myModule.js` 的模块的 HTML 代码示例：

*文件：index.html*

```html
<!DOCTYPE html>
<html>
<head>
    <title>在 HTML 中使用模块的示例</title>
</head>
<body>
    <h1>在 HTML 中使用模块的示例</h1>
    <script type="module">
        import { myFunction } from './myModule.js';
        myFunction();
    </script>
</body>
</html>
```

浏览器控制台中会显示消息 “This is my function”，这表明 `myFunction()` 在 HTML 文件的 JavaScript 代码中可以被成功访问。

### 步骤 2：使用 `import` 语句

`import` 语句用于在 JavaScript 中将模块从一个文件导入到另一个文件。导入模块的基本语法如下：

*从模块导入数据*

```javascript
import { variableName, functionName } from './path/to/module';
```

此语法允许你从模块中导入特定的变量或函数。该模块的路径应相对于当前 JavaScript 文件。以下是在 JavaScript 中使用 `import` 语句的一些示例：

*在模块中使用 `import`*

```javascript
// 导入特定变量
import { myVariable } from './myModule.js';
console.log(myVariable);

// 导入多个变量和一个函数
import { myVar1, myVar2, myFunction } from './myModule.js';
console.log(myVar1);
console.log(myVar2);
myFunction();

// 导入所有导出的变量和函数
import * as myModule from './myModule.js';
console.log(myModule.myVar1);
console.log(myModule.myVar2);
myModule.myFunction();
```

在这些示例中，`import` 语句用于从模块中导入特定的变量和函数。在最后一个示例中，使用 `*` 运算符导入了所有导出的变量和函数，并创建了一个别名 `myModule` 来访问这些导出的元素。需要注意的是，`import` 语句只能在模块上下文中使用。JavaScript 文件必须通过在调用它的 HTML 文件的 `<script>` 标签中使用 `type=module` 指令，才能被显式标记为模块。

### 步骤 3：使用 `export` 语句

JavaScript 中的 `export` 语句用于将变量、函数、类或其他元素从一个 JavaScript 文件导出到另一个文件。导出的元素可以通过导入包含它们的模块在其他文件中使用。在 JavaScript 中，有两种主要的导出方式：使用 `export` 语法或 `export default` 语法。`export` 语法用于导出命名的元素。例如，要从文件 `myModule.js` 中导出一个命名变量 `myVariable` 和一个命名函数 `myFunction`，可以使用以下语法：

*导出变量（文件 myModule.js）*

```javascript
export const myVariable = "Hello world";
export function myFunction() {
console.log("This is my function");
}
```

然后，可以使用 `import` 语句将这些导出的元素导入到另一个文件中。示例如下：

*在另一个模块中导入变量*

```javascript
import { myVariable, myFunction } from './myModule.js';
console.log(myVariable); // 显示 "Hello world"
myFunction(); // 显示 "This is my function"
```

### 步骤 4：使用 `export default` 语句

`export default` 语法用于从模块中导出一个默认元素。例如，要从文件 `myModule.js` 中导出一个默认类，可以使用以下语法：

*使用 export default（文件 myModule.js）*

```javascript
export default class MyClass {
constructor() {
console.log("This is my class");
}
}
```

在此示例中，`MyClass` 类被作为默认值导出。可以使用以下语法将其导入另一个文件：

*在另一个模块中导入变量*

```javascript
import MyClass from './myModule.js';
const myInstance = new MyClass(); // 创建 MyClass 类的一个新实例
```

总之，JavaScript 中的 `export` 语句允许你从模块中导出元素，以便在其他 JavaScript 文件中可用。它可以用于导出变量、函数、类或其他元素，并且可以与 `import` 语句结合使用，以创建模块化和可重用的 JavaScript 应用程序。

### 步骤 5：`export` 与 `export default` 语句的区别

在 JavaScript 中决定使用 `export` 还是 `export default`，取决于你希望如何暴露模块元素以及后续如何导入它们。`export` 语法用于从模块中导出多个命名的元素。这意味着当导入一个模块时，导出的元素必须使用其原始名称导入，并用花括号括起来。例如：

*先导出，再导入*

```javascript
// 在文件 "myModule.js" 中
export const myVar1 = "Hello";
export const myVar2 = "World";
export function myFunction() {
console.log("This is my function");
}

// 在导入该模块的文件中
import { myVar1, myVar2, myFunction } from './myModule.js';  // 使用花括号
```

在此示例中，导出的元素必须使用其原始名称导入，并用花括号括起来。如果我们尝试使用与导出时指定的名称不同的名称导入元素，将会产生错误。`export default` 语法用于从模块中导出一个默认元素。这意味着被导出为默认值的元素可以在以后使用我们选择的任何名称进行导入。在一个模块中只能将一个元素导出为默认值，以避免混淆。JavaScript 会理解我们想要导入模块中的默认导出元素，因为我们导入它时不使用花括号表示法，这与使用 `export` 语句导出的元素不同，后者在导入时必须使用花括号表示法。例如：

*先导出默认值，再导入*

```javascript
// 在文件 "myModule.js" 中
export default class MyClass {
constructor() {
console.log("This is my class");
}
}

// 在导入该模块的文件中
import MyCustomName from './myModule.js';   // 不使用花括号
const myInstance = new MyCustomName();
```

在此示例中，默认导出的元素（`MyClass` 类）可以使用我们选择的名称（本例中为 `MyCustomName`）进行导入。如果我们希望为导入的元素赋予更有意义的名称或避免命名冲突，这会很有用。总之，`export` 用于从模块中导出多个命名的元素，而 `export default` 用于导出在导入时将被视为默认值的元素。选择使用哪一种取决于我们希望如何暴露模块元素以及希望如何将它们导入到其他文件中。

## 在 JavaScript 中使用箭头函数

箭头函数是 ECMAScript 6 (ES6) 中引入的一种新的函数语法，用于以更简洁、更易读的方式编写函数。以下是箭头函数与传统函数的主要区别：

- **更简洁的语法**：箭头函数比传统函数拥有更简洁的语法。与经典的 `function() {函数体}` 不同，箭头函数的写法是：`() => {函数体}`。



## 理解 JavaScript 中的箭头函数与数组方法

### 没有绑定的 “this” 关键字

在传统函数中，“this” 关键字绑定到调用该函数的对象。而在箭头函数中，“this” 则绑定到函数定义时的词法上下文。这意味着箭头函数中的 “this” 指向其父级作用域中的 “this”（即箭头函数中的 “this” 值将与父级作用域中的 “this” 值相同）。

除了写法更简洁之外，在 JavaScript 代码中使用箭头函数的决定性因素，主要是我们对 `this` 变量期望的值。

现在，我们先来看看这些函数的语法，然后解释每个用例中 “this” 的值。

### 第一步：使用箭头函数语法

首先，我们来检查一下这些函数的编写语法。下面是一个示例：

#### 使用传统函数和箭头函数

```javascript
// 计算数字平方的传统函数
function square(x) {
  return x * x;
}

// 计算数字平方的箭头函数
const square2 = (x) => x * x;

// 使用函数
console.log(square2(5)); // 结果: 25
```

在这个例子中，第一个函数是一个计算数字平方的传统函数。第二个函数是同一函数的箭头函数版本，它使用了更简洁的语法。两个函数的功能相同，但箭头函数版本更简洁，也更容易阅读。

请注意，箭头函数语法包括参数周围的括号（本例中为 `x`），后跟箭头 `=>`，然后是函数体（本例中为 `x * x`）。这里箭头函数版本不需要 `return` 关键字，因为它会自动返回计算后的值。

下面是一个在 JavaScript 中使用 `return` 语句的箭头函数示例：

#### 使用 return 关键字的函数

```javascript
// 在数组中查找最大数字的传统函数
function findLargest(array) {
  let largest = 0;
  for (let i = 0; i < array.length; i++) {
    if (array[i] > largest) {
      largest = array[i];
    }
  }
  return largest;
}

// 在数组中查找最大数字的箭头函数
const findLargest2 = (array) => {
  let largest = 0;
  for (let i = 0; i < array.length; i++) {
    if (array[i] > largest) {
      largest = array[i];
    }
  }
  return largest;
};

// 使用函数
console.log(findLargest2([4, 8, 2, 10, 5])); // 结果: 10
```

在这个例子中，第一个函数是一个在数组中查找最大数字的传统函数。第二个函数是同一函数的箭头函数版本，它使用了更简洁的语法。两个函数的功能相同，箭头函数版本也使用了 `return` 语句来返回计算后的值。

请注意，箭头函数语法仍然包括参数周围的括号和 `=>` 箭头，但这次还使用了花括号来界定函数体。并且使用了 `return` 语句来返回计算后的值。

### 第二步：理解箭头函数中 “this” 的值

箭头函数中 “this” 的值是由函数定义时的词法上下文决定的，这与传统函数中 “this” 的值是由函数如何被调用所决定的规则不同。

在箭头函数中，“this” 指向父级作用域中 “this” 的值。这意味着，例如，如果箭头函数是在一个对象内部定义的，那么箭头函数中的 “this” 指向的是父级对象，而不是调用该函数的对象。

下面是一个说明此概念的示例：

#### 传统函数和箭头函数中 “this” 的值

```javascript
const obj = {
  name: "John",
  sayHello: function() {
    console.log(`Hello, my name is ${this.name}`);  // "John" (this 指向 obj)
  },
  sayHelloArrow: () => {
    console.log(`Hello, my name is ${this.name}`);  // undefined (this 指向 obj 的父级)
  }
};

obj.sayHello();       // 结果: "Hello, my name is John"
obj.sayHelloArrow();  // 结果: "Hello, my name is undefined"
```

在这个例子中，对象 `obj` 包含两个函数：`sayHello()` 和 `sayHelloArrow()`。`sayHello()` 是一个常规函数，它使用 “this” 来访问对象的 “name” 属性；而 `sayHelloArrow()` 是一个箭头函数，同样使用 “this” 来访问 “name” 属性。

当调用 `sayHello()` 函数时，“this” 指向 `obj` 对象，从而可以访问 “name” 属性并在控制台中显示出来。然而，当调用 `sayHelloArrow()` 函数时，“this” 指向函数定义时的词法上下文，在本例中即全局上下文。因此，在箭头函数中 `this.name` 是 `undefined`，控制台会显示 `undefined`。

根据我们想要访问的 “this” 的值，我们会相应地选择使用常规函数还是箭头函数。

## 使用 JavaScript 数组类中的 `map()` 和 `filter()` 方法

`map(callback)` 和 `filter(callback)` 方法是 JavaScript 中用于操作数组（或对象集合）的两个常用的高阶函数。它们经常与 React 一起使用。下面是每个方法的解释。

### 第一步：使用 `map()` 方法

`map(callback)` 方法通过将给定的函数（这里命名为 `callback()`）应用于原始数组的每个元素，来创建一个新数组。`map()` 方法接受一个 `callback()` 函数作为参数。

然后，`callback()` 函数会被应用于原始数组的每个元素。这个函数最多可以接受三个参数：

- `element`：当前正在处理的元素
- `index`（可选）：数组中当前正在处理的元素的索引
- `array`（可选）：我们正在应用函数的原始数组

然后，`map()` 方法会返回一个新数组，其中包含将 `callback()` 函数应用于每个原始元素后的结果。结果数组的长度将与原始数组相同。

下面是一个简单的示例，以便更好地理解：

#### 使用 `map()` 方法

```javascript
const array = [1, 2, 3, 4, 5];
const doubledArray = array.map(function(element) {
  return element * 2;
});
console.log(doubledArray); // [2, 4, 6, 8, 10]
```

在这里，我们创建了一个包含数字的数组，然后使用 `map()` 方法创建了一个新数组，其中的数字与原始数组相同，但每个数字都乘以了 2。

`map()` 方法返回一个由原始数组元素构建的新数组。结果数组的元素数量将与原始数组相同。

为了减少结果数组中的元素数量，我们将使用 `filter()` 方法，它允许我们选择要包含在结果数组中的元素（但不对它们进行修改）。现在，让我们来看看 `filter()` 方法。

### 第二步：使用 `filter()` 方法

`filter(callback)` 方法同样会创建一个新数组，但它会过滤出原始数组中满足指定条件的那些元素。这个方法也接受一个 `callback()` 函数作为参数，该函数会被应用于原始数组的每个元素。这个 `callback()` 函数必须返回一个布尔值：如果该元素应该被保留在 `filter()` 方法返回的结果数组中，则返回 `true`，否则返回 `false`。

用于过滤的 `callback()` 函数也最多可以接受三个参数：

- `element`：当前正在处理的元素
- `index`（可选）：数组中当前正在处理的元素的索引
- `array`（可选）：正在应用函数的原始数组

然后，`filter()` 方法会返回一个新数组，其中包含原始数组中满足指定条件的所有元素。

下面是一个简单的示例，以便更好地理解：

#### 使用 `filter()` 方法

```javascript
const array = [1, 2, 3, 4, 5];
const filteredArray = array.filter(function(element) {
  return element % 2 === 0;  // 如果元素是偶数则返回 true（元素被保留），否则返回 false
});
console.log(filteredArray); // [2, 4]
```

在这里，我们创建了一个包含数字的数组，然后使用 `filter()` 方法创建了一个仅包含偶数的新数组。


好的，作为高级文档工程师和翻译员，我将根据您提供的注意事项和示例，将给定的英文文本翻译成中文。


### 步骤 3：在 React 中使用 `map()` 和 `filter()` 方法

`map()` 和 `filter()` 方法在 React 中被广泛用于操作数据数组和生成用户界面元素。

以下是在 React 中使用这些方法的一些原因：

- **列表渲染**：当你的 React 应用程序中有一个数据列表时，你可以使用 `map()` 方法来动态生成用户界面元素列表。例如，如果你有一个想要在屏幕上显示的名称列表，你可以使用 `map()` 为列表中的每个名称生成一个列表项。
- **数据过滤**：`filter()` 方法用于根据特定条件过滤数据列表。例如，你可以过滤一个产品列表，只显示有库存或特定价格的产品。
- **数据操作**：通过使用 `map()` 方法，你还可以操作列表中的数据，以创建可用于生成用户界面元素的新数据。例如，你可以获取一个原始数据列表，并使用 `map()` 创建一个新列表，其中的元素已根据某些业务规则进行了转换。
- **性能**：在 React 中使用 `map()` 和 `filter()` 通常优于传统的 “for” 循环，因为它可以提高性能。实际上，`map()` 和 `filter()` 方法针对数组处理进行了优化，并且通常可以比 “for” 循环更高效地执行。

总之，`map()` 和 `filter()` 方法在 React 中非常有用，可用于根据数据列表动态生成用户界面元素、根据特定条件过滤数据、操作数据以创建新数据以及提高性能。

## 在 JavaScript 中使用 Promise 对象

JavaScript 中的 Promise 对象用于处理异步任务，即那些不会立即完成的任务。Promise 对象代表一个可能不会立即可用，但会在未来的某个时间点被解决（即变得可用）的值。

### 步骤 1：Promise 对象定义

Promise 对象通常作为函数的返回值创建，因为它们提供了一种更清晰、更有结构的方式来处理异步任务。当执行一个异步任务时，它不会立即返回结果，因为它需要执行一个可能需要时间的操作（例如 HTTP 请求或文件读取）。在等待此操作完成期间，后续的代码会继续执行，这可能会导致同步和阻塞问题。

Promise 对象用于解决此问题。它们通过返回一个代表未来结果承诺的对象，提供了一种清晰且结构化的方式来处理异步任务。这个对象可用于附加回调函数，这些回调函数将在异步任务完成且结果可用时被调用。例如，一个执行 HTTP 请求的函数可以返回一个 Promise 对象，代表该请求结果的承诺。然后可以使用 `then()` 和 `catch()` 方法将回调附加到这个 Promise 对象上，以处理成功的结果或异步任务执行期间可能发生的错误。

总之，Promise 对象是作为函数的返回值创建的，用于以结构化的方式处理异步任务，方法是返回一个代表未来结果承诺的对象，并附加回调来处理结果或错误。

一个 Promise 对象可以处于以下三种状态之一：

- “pending”（待定）：Promise 对象的初始状态，表示异步任务当前正在执行。
- “resolved”（已解决）：Promise 对象以一个值被解决的状态。
- “rejected”（已拒绝）：Promise 对象以一个错误原因被拒绝的状态。

Promise 对象暴露了两个用于处理异步任务结果的方法：

- `then()` 方法：用于在任务成功解决时处理结果。
- `catch()` 方法：用于处理任务被拒绝时发生的错误。

通过使用 Promise 对象，可以更高效、更易于阅读和维护的方式在 JavaScript 中执行异步任务。

为了理解 Promise 对象的使用，让我们先看一个未使用它们的例子，然后再看一个使用了它们的相同例子。

### 步骤 2：不使用 Promise 对象

这是一个没有使用 Promise 对象的例子。假设我们想从服务器加载图像并在应用程序中显示它。如果不使用 Promise 对象，我们将不得不使用回调来处理异步：

*不使用 Promise 对象*

```
function loadImage(url, callback) {
  const img = new Image();
  img.onload = function() {
    // 没有错误
    callback(null, img);
  };
  img.onerror = function() {
    // 出错
    callback("无法加载图像。", null);
  };
  img.src = url;  // 图像加载
}
loadImage("https://example.com/image.jpg", function(error, img) {
  if (error) {
    console.error(error);
  } else {
    document.body.appendChild(img);
  }
});
```

这个例子使用 `Image` 对象从服务器加载图像。`loadImage()` 函数接收图像 URL 和一个回调函数作为参数。这个回调将在图像加载完成后被调用。图像加载后，可以在回调函数中进行进一步处理，以处理异步。回调函数有两个参数：一个可能的错误和加载的 `img`（图像）本身。

### 步骤 3：使用 Promise 对象

现在，这是使用 Promise 对象的相同例子：

*使用 Promise 对象*

```
function loadImage(url) {
  return new Promise(function(resolve, reject) {
    const img = new Image();
    img.onload = function() {
      // 没有错误
      resolve(img);
    };
    img.onerror = function() {
      // 出错
      reject("无法加载图像。");
    };
    img.src = url;  // 图像加载
  });
}
loadImage("https://example.com/image.jpg")
  .then(function(img) {
    document.body.appendChild(img);
  })
  .catch(function(error) {
    console.error(error);
  });
```

在这里，`loadImage()` 函数返回一个 Promise 对象，如果图像加载成功，则使用该图像解决该对象；如果加载失败，则使用错误消息拒绝该对象。通过使用 `then()` 方法，我们可以在图像加载完成后处理它，而使用 `catch()` 方法，我们可以处理发生的错误。在这个例子中使用 Promise 对象使代码更易读、更易理解，并提供了简化的错误处理。

## 在 JavaScript 中使用 “async” 和 “await” 语句

“async” 和 “await” 语句是 JavaScript 的特性，它们使使用 Promise 对象处理异步任务变得更加易读和易于理解。通过使用 “async” 和 “await” 语句，可以像编写同步代码（即指令按顺序执行）一样编写代码，同时仍然有效地管理异步任务。“async” 语句用于将一个函数标记为异步函数，允许在该函数内部使用 “await” 语句。“await” 语句用于等待一个 Promise 对象被解决，然后再继续执行代码。这避免了使用回调，并使代码更易于阅读和理解。

例如，下面是一个使用 Promise 对象发起 HTTP 请求的例子。然后我们将看到如何使用 “async” 和 “await” 语句编写相同的代码。

*使用 Promise 对象发起 HTTP 请求*

```
fetch("https://api.example.com/data")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

JavaScript 中的 `fetch()` 和 `json()` 方法各自返回一个 Promise 对象，使得可以在这些方法上使用 `then()` 和 `catch()` 方法。现在，以下是我们如何使用 “async” 和 “await” 语句重写这段代码：

*使用 “async” 和 “await” 语句发起 HTTP 请求*

```
async function getData() {
  try {
    const response = await fetch("https://api.example.com/data");
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
getData();
```



在这里，`getData()` 函数被标记为 `async`，这使得在 `getData()` 函数内部可以使用 `await` 语句来等待 `fetch()` 函数和 `json()` 方法返回的 `Promise` 对象执行完毕。使用 `async` 和 `await` 语句，可以在高效管理异步任务的同时，编写出更具可读性、更易于理解的代码。

总而言之，`async` 和 `await` 语句的使用提供了一种更简单、更具可读性的方式来利用 `Promise` 对象处理异步任务。这有助于避免使用回调函数并降低代码复杂度。

### 创建能够使用 JavaScript `await` 语句的异步函数

现在我们来看看如何创建一个能够使用 `await` 语句的异步函数。为此，使用 `await` 的函数应属于以下两种情况之一：

*   该函数返回一个 `Promise` 对象。例如，前面的 `fetch()` 和 `json()` 方法就属于这种情况。
*   该函数使用 `async` 关键字声明。在这种情况下，该函数的返回值始终被视为一个 `Promise` 对象（即使该函数返回其他值）。

现在让我们来研究这两种情况。

#### 步骤 1：在返回 `Promise` 对象的函数中使用 `await`

要让函数能够与 `await` 一起使用，该函数可以返回一个 `Promise` 对象，或者使用 `async` 关键字声明。

下面是一个返回 `Promise` 对象的函数示例：

*返回 `Promise` 对象的函数*

```
function wait(ms) {
return new Promise(resolve => setTimeout(resolve, ms));
}
```

`wait(ms)` 函数接收一个毫秒数作为输入，并返回一个将在指定毫秒数后兑现（resolve）的 `Promise` 对象。该函数利用 `setTimeout()` 函数在指定延迟后触发 `Promise` 对象的兑现。

要将 `wait(ms)` 函数与 `await` 语句一起使用，只需在一个标记为 `async` 的函数中调用它即可，如下所示：

*在 `async` 函数中使用 `await`*

```
async function myFunction() {
console.log("Start");   // 显示 "Start"
await wait(2000);       // 等待 2 秒
console.log("End");     // 然后显示 "End"（2 秒后）
}
myFunction();
```

这个 `myFunction()` 函数使用 `await` 语句来等待 `wait()` 函数返回的 `Promise` 对象兑现。该函数首先在控制台打印 `Start`，然后使用 `await wait(2000)` 等待两秒钟，最后在控制台打印 `End`。

当 `wait(ms)` 函数想要返回一个值时，你可以简单地将该值（`value`）作为参数提供给 `resolve(value)` 函数调用。`wait(ms)` 函数变为如下形式：

*返回值的 `wait(ms)` 函数*

```
function wait(ms) {
return new Promise(resolve => setTimeout(() => resolve("Waiting for " + ms + " ms"), ms));
}
```

我们不能再像之前那样简单地写成 `setTimeout(resolve, ms)`，因为现在需要显式调用 `resolve()` 函数并将返回值作为参数传递。因此，新语法写为 `setTimeout(() => resolve(value), ms)`。

我们使用 `wait(ms)` 函数返回的值的方式如下：

*使用 `wait(ms)` 函数返回的值*

```
async function myFunction() {
console.log("Start");           // 显示 "Start"
const result = await wait(2000); // 等待 2 秒
console.log(result);            // 显示 wait() 函数返回的结果
console.log("End");             // 然后显示 "End"
}
myFunction();
```

#### 步骤 2：在使用 `async` 声明的函数中使用 `await`

这是调用函数时使用 `await` 语句的第二种方式。该函数必须在定义时使用 `async` 关键字声明。

使用 `async` 关键字声明的函数被认为会返回一个 `Promise` 对象。因此，它可以在被调用时使用 `then()` 和 `catch()` 方法，也可以与 `await` 关键字一起使用。

*在 `myFunction()` 函数中使用 `await`*


好的，请查收翻译后的中文版本：


```
function wait(ms) {
  return new Promise(resolve => setTimeout(() => resolve("Waiting for " + ms + " ms"), ms));
}
async function myFunction() {
  console.log("Start");             // 显示 "Start"
  const result = await wait(2000);  // 等待 2 秒
  console.log(result);              // 显示 wait() 函数返回的结果
  console.log("End");               // 然后显示 "End"
  return "myFunction(): Waiting for 2000ms";
}
async function myMainFunction() {
  const result = await myFunction();
  console.log("result =", result);
}
myMainFunction();
```

由于 `myFunction()` 是用 `async` 声明的，因此可以在一个名为 `myMainFunction()` 的新函数中使用 `await` 关键字来调用它。`myFunction()` 返回的结果将作为 `myMainFunction()` 中的返回值被异步使用（等待两秒后）。同样的过程也可以使用 Promise 和 `then()` / `catch()` 方法来编写：

*使用 Promise 代替 await*

```
function wait(ms) {
  console.log("wait(" + ms + ")");
  return new Promise(resolve => setTimeout(() => resolve("Waiting for " + ms + " ms"), ms));
}
async function myFunction() {
  console.log("Start");             // 显示 "Start"
  const result = await wait(2000);  // 等待 2 秒
  console.log(result);              // 显示 wait() 函数返回的结果
  console.log("End");               // 然后显示 "End"
  return "myFunction(): Waiting for 2000ms";
}
myFunction().then((res) => { console.log(res) });
```

在 `myFunction()` 这个 Promise 上使用的 `then(res)` 方法，允许我们在参数 `res` 中获取该 Promise 的结果，即字符串 “myFunction(): Waiting for 2000ms”。

## 本书总结

《5 天精通 React》是一本全面的指南，使读者能够在短短五天内学习 JavaScript 库 React 的基础知识。本书涵盖了组件创建、JSX 使用、事件处理、Hook 使用等关键概念。读者已经对 React 有了深刻的理解，现在可以使用它来构建现代的 Web 应用程序。通过本书获得的技能使读者能够从事实际项目，并创建交互式用户界面、表单和控件、仪表盘、电子商务应用程序等等。

此外，读者可以利用从本书中学到的技能继续学习和探索 React。在线资源非常丰富，并且有许多可以增强 React 技能的补充工具和库。

总而言之，希望《5 天精通 React》对你来说是一次丰富而有教育意义的学习体验！本书提供了对 React 库的扎实理解，并使读者能够发展实用的 Web 开发技能。从本书获得的技能为成为一名有能力且高效的 React 开发者奠定了坚实的基础，也为将来继续探索 React 提供的众多可能性打下了基础。

## 索引

**A, B**

`App()` 函数  
自动启动  

**C**

`callback()` 函数  
`catch()` 方法  
`change()` 函数  
`clearInterval()` 函数  
“const” 关键字  
`Counter()` 函数  
`createContext()` 方法  
`create-react-app` 命令  
自定义 Hook  
  组件更新  
  数据格式化  
  从服务器获取数据  
  过滤显示的数据  
  限制计数器值  
  响应式变量  

**D**

DevTools 工具  
`displayDetails()` 函数  
文档对象模型 (DOM)  

**E**

电子商务应用程序  
事件处理  
  点击事件，按钮  
  捕获事件  
  组件  
  计数器组件  
  增加按钮  
  周期性计数器，开始按钮  
  元素  
  输入字段  
    App 组件  
    数字  
    显示的计数器  
    显示值  
    `focus()` 方法  
    实时求和  

**F**

`fetch()` 和 `json()` 方法  
`fetch(url)` 方法  
`filter()` 方法  
`focus()` 方法  
`forceUpdate()` 函数  

**G**

`getData()` 函数  

**H**

`handleClick()` 函数  
`handleIncrement()` 函数  
Hooks  
  定义  
  函数  
  主要规则  
`useContext()` 方法  
    子组件  
    父级 App 组件  
    响应式变量  
    解决问题  
  `useContext()` Hook  
  `useEffect()`  
  `useReducer()` Hook  
    动作参数  
    计数器组件  
    功能  
    状态参数  
  `useState()`  
  `useRef()`  
`useState(initValue)`  
`useState()` 方法  
    无限循环  
    响应式变量  

**I**

`incrValue()` 函数  

**J**

JavaScript 库  
JavaScript 要点回顾  
  箭头函数  
  async 和 await 语句  
  异步函数  
  const 关键字  
  导入/导出模块  
    示例  
    export default 语句  
    export *与* export default 语句  
    函数  
    HTML 文件  
    语句  
  let 和 var 关键字  
  操作数组  
    解构  
    记号  
    结构化  
  操作对象  
    函数参数  
    记号对象  
    对象解构  
    结构化  
  `map()`/`filter()` 方法  
  Promise 对象  
    定义  
    使用对象  
    不使用对象  
  `json()` 方法  
JSX 代码  
  HTML 和 JavaScript  
  JavaScript  
  JavaScript 代码  
  React.Fragment 组件  
  样式  
  编写条件  
    App.js 文件  
    结束属性  
    JavaScript 函数  
    JavaScript 三元运算符  
  编写循环  
    调用的函数  
    key 属性  
    key 属性，列表元素  
    列表元素，`map()` 方法  
    `map()` 方法  
    值  
  `jsx.push()` 方法  

**K**

“key” 属性  

**L**

`loadImage()` 函数  

**M**

`map(callback)` 方法  
`map()` 方法  
`modify()` 函数  
`myFunction()` 函数  

**N**

`npm command`  

**O**

`onChange` 事件  
`onClick` 属性  
`ondoubleclick` 属性  
`onKeyDown` 属性  

**P, Q**

`parseInt()` 函数  
`parseInt(props.init)` 函数  
`preventDefault()` 方法  

**R**

React  
  分析主要文件  
    App.js 文件  
    目录  
    index.html 文件  
    index.js 文件  
  组件  
  `create-react-app` 命令  
  创建组件  
    App.css 文件  
    App.js/Counter.js 文件  
    属性  
    计数器组件代码  
    DevTools，安装  
    显示计数器  
      `setInterval()`  
      `useEffect()` 方法  
      `useState()` 方法  
    分解应用程序，组件  
    定义  
    JSX 语法  
    协调过程  
    用户友好  
    虚拟 DOM  
    虚拟树，创建  
  ReactDOM  
  React.Fragment 组件  
    表单  
    `<Fragment>` 标签  
    HTML 元素  
    `<React.Fragment>` 标签  
    `<>` 标签  
  React 库  
  React Native  
  `remove()` 方法  
  `restart()` 函数  
  `res.text()` 方法  
  `root.render()` 方法  

**S**

`sayHelloArrow()` 函数  
`sayHello()` 函数  
`setCount()` 函数  
`setCount(newValue)` 函数  
`setInterval()` 函数  
`setInterval()` 方法  
`setItems` 属性  
`setItems()` 函数  
`setItems()` 方法  
`setKey(value)` 方法  
`setTimeout()` 函数  
`setTotal` 属性  
`setTotal()` 函数  
`setTotal()` 方法  
`setValue()` 函数  
`setValue()` 方法  
`sort()` 方法  
“src” 目录  

**T**

任务列表  
  添加项目  
    应用程序屏幕  
    组件  
    create-react-app  
  修改项目  
    输入字段  
    key 属性  
    modifyOn  
    验证  
  移除项目  
`then()` 方法  

**U**

`useContext()` Hook  
`useContext()` 方法  
`useEffect(callback)` 方法  
`useEffect()` 方法  
`useFetch()` 方法  
`useReducer()` 方法  
`useRef()` Hook  
`useRef()` 方法  
`useState()` Hook  
`useState(initValue)` 方法  
`useState()` 方法  

**V, W, X, Y, Z**

“var” 关键字  
虚拟 DOM