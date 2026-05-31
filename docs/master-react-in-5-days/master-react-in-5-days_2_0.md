

# 2. 第 2 天：掌握在 React 组件中编写 JSX 代码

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

