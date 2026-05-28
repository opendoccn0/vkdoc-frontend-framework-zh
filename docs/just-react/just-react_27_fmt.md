# 第 3 章：开始响应

**注：** 随着章节的推进，你将逐渐熟悉 `props` 和 `state` 的概念，以及使用它们的最佳实践。

## 条件式响应

在第 [2](https://doi.org/10.1007/978-1-4842-8294-6_2) 章中，我们讨论了 JavaScript 中的条件渲染。条件渲染是指根据条件来渲染组件。React 中的条件渲染工作原理相同。你可以使用 `if` 或三元运算符等操作符，根据 `state` 用所需的元素更新 UI。

我们之前的示例展示了一个在注册学生时显示座位数的逻辑。然而，我们并没有区分本科生和研究生。假设我们要提供 60 个本科生座位和 40 个研究生座位。我们需要根据所选项目来显示座位。我们来看看如何通过条件渲染实现这一点。

让我们用清单 3-16 中的更新代码来更新 `App.js`。下面我来解释一下这些变化。`EnrolmentForm.js` 不需要做任何改动。

***清单 3-16.*** 带有条件渲染的 `App.js`

```javascript
import "./App.css";

import EnrolmentForm from "./EnrolmentForm";

import { useState } from "react";

function App() {

const [program, setProgram] = useState("UG");

const [ugSeats, setUgSeats] = useState(60);

const [pgSeats, setPgSeats] = useState(40);

const handleChange = (event) => {

setProgram(event.target.value);

};

const setUpdatedSeats = (updatedSeats) => {

if (program === "UG") {

setUgSeats(updatedSeats);

} else {

setPgSeats(updatedSeats);

}

};

return (

<div className="App">

<div className="programs">

<label>剩余本科生座位 - {ugSeats}</label>

<br />

<br />

<label>剩余研究生座位 - {pgSeats}</label>

<br />

<br />

<label>选择项目:</label>

<select

className="appDropDowns"

onChange={handleChange}

value={program}

>

<option value="UG">本科生</option>

<option value="PG">研究生</option>

</select>

</div>

<EnrolmentForm

chosenProgram={program}

setUpdatedSeats={ setUpdatedSeats}

currentSeats={program === "UG" ? ugSeats : pgSeats}

/>

</div>

);

}

export default App;
```

从上述代码可以看出，我们做了以下更改：

1.  我们移除了状态变量 `seats` 及其关联函数 `setSeats`。取而代之，我们引入了两个新变量：`ugSeats` 和 `pgSeats`，它们分别被初始化为初始值 60 和 40：

```javascript
const [ugSeats, setUgSeats] = useState(60);
const [pgSeats, setPgSeats] = useState(40);
```

2.  我们更新了函数 `setUpdatedSeats`。如果选中的项目是 `UG`，则调用 `setUgSeats`。否则，调用 `setPgSeats`。这确保了我们可以根据所选项目更新座位数：

```javascript
const setUpdatedSeats = (updatedSeats) => {
  if (program === "UG") {
    setUgSeats(updatedSeats);
  } else {
    setPgSeats(updatedSeats);
  }
};
```

3.  我们添加了另一个 `label` 元素。我们更新了每个标签变量的文本，以分别反映 `ugSeats` 和 `pgSeats` 的值：

```javascript
<label>剩余本科生座位 - {ugSeats}</label>
<label>剩余研究生座位 - {pgSeats}</label>
```

4.  在 `EnrolmentForm` 标签中，我们为 `currentSeats` prop 引入了一个三元运算符。如果选中的项目是 `UG`，则传递 `ugSeats` 作为 prop 值。否则，传递 `pgSeats`。这使得 `EnrolmentForm` 组件能够接收到对应项目座位的 `state`，并从 `handleSubmit` 函数中将相应的参数传递给 `setUpdatedSeats` 函数：

```javascript
currentSeats={program === "UG" ? ugSeats : pgSeats}
```

返回浏览器，选择本科生或研究生项目并提交学生信息。如果你选择本科生，它将只会减少本科生名额中的座位。如果你选择研究生，它将只会减少研究生名额中的座位。尝试提交多个注册。请参考图 3-17。

***图 3-17.*** 组件中的条件渲染（步骤：1，选择项目；2，输入详情；3，点击按钮；4，指定项目的座位已更新）

多亏了条件渲染，我们只做了最小的改动就实现了这个功能。由于现在 `state` 是按条件传递的，因此相应的 `state` 也会被更新。

**注：** 你可以在每章末尾从 GitHub 仓库下载或克隆整个项目。每章末尾的最终代码都存放在仓库中对应的章节部分。你可以通过书籍的产品页面访问该仓库：[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)。`just-react` 项目位于第 [3](https://doi.org/10.1007/978-1-4842-8294-6_3) 章 ➤ projects 目录下。克隆后，在运行代码之前，请先从项目文件夹运行 `npm install` 来安装所有必需的 node 模块。你可以访问第 [3](https://doi.org/10.1007/978-1-4842-8294-6_3) 章 ➤ Listings 文件夹下的所有清单。

本书包含的清单和代码片段已在 VS Code 中测试并验证，因此几乎不会发生错误。但是，如果某些代码无法工作或功能异常，可能是由于一些未见过的格式问题，请确保你获取了相应的组件代码，或直接从 GitHub 克隆整个项目。

## 总结

本章带你初步了解了 React。我们从头创建了一个 React 应用程序。我们走了一条艰难的路，学习了 React 的实际工作原理。你了解了 Babel 和 Webpack。最后，你创建了第一个 React 应用程序。

借助出色的工具 `create-react-app`，你更轻松地创建了第二个应用。然后，我们通过一个简单的学生注册表单讨论了 React 的基本概念。我们讨论了 React 组件、JSX、`props`、`state` 和虚拟 DOM。组件是 React 应用程序的构建块。每个组件代表一个任务。父组件可以通过 `props` 将数据传递给子组件。JSX 描述了组件在浏览器中应该呈现的样子。虚拟 DOM 是由 JSX 描述的组件在内存中的表示。`State` 是一个 JS 对象，代表了组件的当前状态。React 将 React 组件 `state` 的任何更改都更新到虚拟 DOM。React 将 `state` 更改批量处理，并比较虚拟 DOM 和更新前的虚拟 DOM。然后，它更新浏览器 DOM，最后浏览器将组件显示给用户。

你学习了如何将一个函数作为 `prop` 从父组件传递给其子组件。我们讨论了如何通过从子组件调用该函数来更新父组件的 `state`。最后，我们讨论了 React 中的条件渲染。我们通过一个简单的示例进行了说明。

我们将在本章你所学的每个概念上进行更深入的探讨。在下一章中，我们将进行更多的组件交互，并通过探索事件、`props`、`state` 和 `Hooks` 来进一步构建我们的注册应用程序。在这个过程中，你将开始像 React 一样思考！