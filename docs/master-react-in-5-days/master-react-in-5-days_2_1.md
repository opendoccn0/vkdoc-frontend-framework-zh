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

