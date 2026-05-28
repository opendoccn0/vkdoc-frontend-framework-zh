# 在 JSX 中嵌入 JavaScript 表达式

`JSX` 最强大的特性之一是其能够使用花括号（`{}`）将 `JavaScript` 表达式直接嵌入到代码中。这种能力使你能够将动态值无缝集成到 `JSX` 中，进行计算，甚至调用函数，使其比静态 `HTML` 更加灵活和动态。

## 嵌入变量

JSX 中的变量可以直接嵌入到标记中，从而能够动态填充内容。例如，你可能想根据用户的名字显示个性化的欢迎信息。你可以通过将代表名字的变量放在花括号内来实现这一点，如代码清单 4-11 所示。

```
const name = "React Developer";
const element = Welcome, {name}!;
Listing 4-11
嵌入变量
```

在这个例子中，`name` 变量被动态插入到 JSX 中，React 渲染出问候语：Welcome, React Developer! 这展示了 JSX 如何让你轻松地将 JavaScript 变量绑定到用户界面。

## 条件渲染

JSX 也支持条件渲染，使你能够根据条件显示不同的元素或内容。三元运算符常用于此目的，因为它提供了一种简洁的方式，直接在 JSX 中实现条件逻辑，如代码清单 4-12 所示。

```
const isLoggedIn = true;
const element = {isLoggedIn ? "Welcome back!" : "Please sign in."};
Listing 4-12
条件渲染
```

这里，`isLoggedIn` 变量决定用户是看到“Welcome back!”还是“Please sign in.”。React 会计算花括号内的 JavaScript 表达式并渲染相应的消息。条件渲染在创建交互式用户界面时特别有用，例如显示登录/注销按钮或特定于用户的内容。

## 调用函数

除了嵌入变量，JSX 还允许你调用 JavaScript 函数来动态生成内容。这在格式化数据或组合多个变量等场景下尤其有用，如代码清单 4-13 所示。

```
const formatName = (user) => {
return `${user.firstName} ${user.lastName}`;
}
const user = { firstName: "Alice", lastName: "Doe" };
const element = Hello, {formatName(user)}!;
Listing 4-13
JSX 中的 JavaScript 函数
```

在这个例子中，`formatName` 函数接收一个 `user` 对象并返回全名。JSX 随后在花括号内调用此函数，动态生成问候语：`Hello, Alice Doe!`。通过利用函数，你可以保持 JSX 的整洁，并将逻辑集中在独立的方法中，从而提高代码的可读性和可维护性。

注意

JSX 表达式应保持简单。避免在 JSX 中直接嵌入复杂逻辑；相反，应将其移至函数或方法中以提高可读性。

## 使用 Props 进行动态渲染

`Props` 在 React 中扮演着关键角色，允许父组件向子组件传递数据，从而能够渲染动态、个性化的内容。当与 JSX 结合使用时，props 提供了一种强大的机制来创建灵活且可复用的组件。例如，父组件可以向子组件传递一个 `name` prop 来渲染个性化的问候语，如代码清单 4-14 所示。

```
const Welcome = (props) => {
return Hello, {props.name}!;
}
const element = ;
ReactDOM.render(element, document.getElementById('root'));
Listing 4-14
向函数组件传递 Props
```

在这个例子中，`name` prop 通过花括号（`{}`）嵌入到 JSX 中，使得 `Welcome` 组件能够根据传递的值显示自定义消息。为了使代码更简洁，你可以直接在函数的参数列表中对 props 进行解构，如代码清单 4-15 所示。

```
const Welcome = ({ name }) => {
return Hello, {name}!;
}
Listing 4-15
在函数组件中解构 Props
```

类似地，对于类组件，可以通过 `this.props` 对象访问 props，如代码清单 4-16 所示。

```
class Welcome extends React.Component {
render() {
return Hello, {this.props.name}!;
}
}
Listing 4-16
在类组件中解构 Props
```

通过将 props 无缝集成到 JSX 中，React 使得组件能够根据接收到的数据渲染个性化和动态的内容。这种方法促进了可复用性，因为组件可以在无需修改的情况下适应不同的上下文。

提示

高效地使用 props 可以让你创建灵活且可复用的组件，这些组件能够根据它们接收到的数据进行调整。

## 高级 JSX 技术

随着你对 JSX 越来越熟悉，你会遇到需要更高级技术来有效处理样式、分组和条件渲染的场景。这些技术不仅让你的代码更整洁，还能增强其可读性和可维护性。

### 使用 React Fragments 对元素进行分组

在 JSX 中，你必须将多个兄弟元素包裹在一个单一的父元素中，以满足其对单一根元素的要求。虽然你可以使用 `<div>` 作为包装器，但这会不必要地向 DOM 中添加额外的节点，从而可能使输出杂乱并影响性能。React Fragments 提供了一种更简洁的解决方案，允许你组合多个元素而无需添加额外节点，如代码清单 4-17 所示。

```
function App() {
return (

Welcome to React
Enjoy learning JSX!

);
}
Listing 4-17
使用 React Fragments 进行分组
```

在这个例子中，空的尖括号（`<>` `</>`）是 React Fragments 的简写。它们对 `<h1>` 和 `<p>` 元素进行分组，而不会在 DOM 中引入不必要的 `<div>`。

### JSX 中的内联样式

JSX 支持内联样式，但与 HTML 不同，样式必须定义为使用驼峰式属性名称的 JavaScript 对象。这种方法确保了样式是动态的且可以通过编程方式控制，如代码清单 4-18 所示。

```
const element = <h1 style={{color: 'blue'}}>Hello, React!</h1>;
Listing 4-18
JSX 中的内联样式
```

这里，`style` 属性接受一个 JavaScript 对象，允许你直接在 JSX 中定义样式。内联样式对于依赖于变量或用户交互的动态样式非常有用。

### 在 JSX 中应用 CSS 类

为了将 CSS 类应用于元素，JSX 使用 `className` 属性而不是 `class`，如代码清单 4-19 所示。这种区分避免了与 JavaScript 中的 `class` 关键字产生冲突。

```
const element = <h1 className="header">Styled Header</h1>;
Listing 4-19
使用 CSS 类的 JSX
```

通过使用 `className`，你可以使用外部 CSS 样式化组件，将 JSX 声明式的能力与传统 CSS 的灵活性结合起来。

### 使用 JSX 展开属性

JSX 中的展开运算符（`...`）允许你将一个对象的所有属性作为 props 传递给组件，这使得它成为动态处理多个 props 的便捷方式，如代码清单 4-20 所示。

```
const user = { name: "Alice", age: 25 };
const element = <UserProfile {...user} />;
Listing 4-20
JSX 中的展开运算符
```

在这个例子中，`user` 对象的所有属性（`name` 和 `age`）都作为 props 传递给了 `UserProfile` 组件。当处理需要众多 props 的组件时，这种技术特别有用。

### 使用逻辑与（&&）运算符进行条件渲染

JSX 允许你使用逻辑 `&&` 运算符有条件地渲染元素。这种方法仅当第一个表达式为真时才渲染第二个表达式，在不需要 else 分支的情况下，提供了一种比三元运算符更简洁的替代方案，如代码清单 4-21 所示。

```
const showMessage = true;
const element = <div>{showMessage && <p>Welcome to our site!</p>}</div>;
Listing 4-21
使用逻辑与（&&）运算符进行条件渲染
```

在这个例子中，`<p>` 元素仅在 `showMessage` 为 `true` 时才会被渲染。这种技术是渲染可选 UI 元素（如通知或工具提示）的常见模式。

### 渲染元素列表

# 在 React 中渲染列表时

在 React 中渲染列表时，你会使用 `map` 方法来遍历数组并返回一个 JSX 元素列表。为了优化渲染，React 要求每个列表项都有一个唯一的 `key` 属性。这有助于 React 通过追踪哪些项目已被更改、添加或删除，来高效地更新 DOM，如清单 4-22 所示。

```javascript
const numbers = [1, 2, 3];
const listItems = numbers.map((number) => {number});
const element = {listItems};
```

清单 4-22 使用 Map 渲染列表

在此示例中，数字数组被映射成 `<li>` 元素，每个元素都带有一个唯一的 key。没有唯一 key 的情况下，React 无法准确识别更新，这可能导致意外的行为。

> **注意**
>
> Keys 帮助 React 识别哪些项目发生了变化，从而提升渲染性能。

## 示例：构建用户仪表盘应用

**用户仪表盘**将显示问候语、用户信息以及分配给该用户的任务列表。它还会使用条件渲染在任务列表为空时显示“没有可用任务”的消息。

### 特性

1.  使用 props 显示用户数据（姓名、电子邮件）。

2.  渲染带有条件渲染的动态任务列表。

3.  使用 React Fragments 对元素进行分组，而无需添加不必要的 DOM 节点。

4.  同时使用内联样式和 CSS 类来设置元素样式。

5.  使用 state 来管理任务列表，并允许用户添加或删除任务。

以下是完整应用可能的样貌。清单 4-23 展示了入口点的代码。

```jsx
// UserDashboard.jsx
import React, { useState } from "react";
import "./App.css"; // 导入 CSS 用于样式设置
function UserDashboard({ user }) {
const [tasks, setTasks] = useState(user.tasks);
const addTask = () => {
const newTask = `Task ${tasks.length + 1}`;
setTasks([...tasks, newTask]);
};
const removeTask = (index) => {
const updatedTasks = tasks.filter((_, i) => i !== index);
setTasks(updatedTasks);
};
return (

{/* 问候部分 */}

欢迎，{user.name}!
您的电子邮件：{user.email}

{/* 任务部分 */}

任务列表
{tasks.length > 0 ? (

{tasks.map((task, index) => (

{task}{" "}
 removeTask(index)}
style={{ marginLeft: "10px" }}
>
移除

))}

) : (
没有可用任务。添加一个任务以开始吧！
)}

添加任务

);
}
export default function App() {
const user = {
name: "Alice Doe",
email: "alice@example.com",
tasks: ["购买日用品", "完成 React 项目"],
};
return ;
}
```

清单 4-23 交互式用户仪表盘

图 4-1 展示了运行中的用户仪表盘，显示了问候语、用户详细信息以及一个动态任务列表。

![图 4-1](img/637644_1_En_4_Fig1_HTML.jpg)

给 Alice Doe 的欢迎消息，电子邮件为 alice@example.com。下方是一个任务列表，包含两个任务：“购买日用品”和“完成 React 项目”，每个任务都有一个“移除”按钮。底部还有一个“添加任务”按钮。

**图 4-1** 用户仪表盘，展示个性化问候语、用户详细信息，以及带有添加和删除功能的任务列表

`UserDashboard` 组件使用 React Fragments (`<>` `</>`) 来对问候部分和任务部分进行分组，而无需添加不必要的 DOM 元素，从而确保结构清晰。`user` 对象作为 prop 传递，允许动态渲染用户的姓名、电子邮件和任务。对于状态管理，使用了 `useState` 钩子来管理任务列表，使用户能够通过动态更新 UI 来添加或删除任务。该应用通过当 `tasks` 数组为空时显示一条鼓励用户添加任务的消息，展示了条件渲染。任务列表使用 `map` 方法进行动态渲染，每个任务都被分配了一个唯一的 key，以实现高效的更新和渲染。最后，仪表盘通过结合内联样式（例如，用于头部）和 CSS 类（例如，用于“添加任务”按钮）的方式整合了样式设置，展示了 React 样式方法的灵活性。

为了简洁明了，整个**用户仪表盘**应用是在一个 `App.jsx` 文件中实现的。然而，在一个实际项目中，最佳实践是将你的应用拆分成更小、可复用的组件。例如，你可以为头部、任务列表和任务项创建单独的组件，每个组件处理其特定的功能逻辑和样式。

以下是你如何构建这些组件的一个示例：

1.  `UserHeader.jsx`：负责显示用户姓名和电子邮件

2.  `TaskList.jsx`：管理并渲染任务列表

3.  `TaskItem.jsx`：表示具有各自操作（例如，删除任务）的单个任务

然后，这些组件会被导入并在 `App.jsx` 中渲染，以保持代码的组织性和可维护性。这种模块化的方法不仅提高了可读性，还使得在应用的不同部分测试和复用组件变得更加容易。

通过将整个应用放在一个文件中，我们旨在专注于教授核心概念，而不会引入复杂性。随着你的进步，你将看到将组件分离到单独文件中如何帮助更有效地管理大型应用。

## 摘要

在本章中，我们深入探讨了 JSX，这是一种对 JavaScript 的语法扩展，是 React 开发不可或缺的一部分。通过将 JavaScript 与类似 HTML 的语法相结合，JSX 简化了编写和维护 React 代码的过程，使其更具可读性和强大功能。我们首先了解了 JSX 的基本规则，强调每个 JSX 表达式必须有一个单一的根元素，并且所有标签都必须正确闭合。这些基础规则确保你的 React 代码符合该库所要求的结构完整性。

接下来，我们探讨了 React 如何使用 `ReactDOM.render` 方法将元素渲染到 DOM。这一过程使开发者能够高效地定义屏幕上显示的内容，无论是单个元素还是包裹在 React Fragments 中以避免不必要 DOM 节点的一组元素。此外，我们还讨论了在 JSX 中嵌入 JavaScript 表达式，强调了变量、函数和条件逻辑如何动态地影响渲染内容，从而增强组件的灵活性和交互性。

本章还重新审视了 props，说明了它们如何通过将数据从父组件传递到子组件来实现动态渲染。通过实际示例，我们演示了如何解构 props 以使代码更简洁，并回顾了它们在函数式组件和类组件中的用法。尽管 props 仍然是 React 可重用性的基石，但本章将它们与 JSX 显式地联系起来，以展示其实际实现。

在章节末尾，我们介绍了进一步扩展 JSX 能力的高级技术。这些技术包括用于在不添加额外 DOM 节点的情况下对元素进行分组的 React Fragments、用于对样式进行动态和程序化控制的内联样式，以及用于一次传递多个 props 的展开运算符。我们还研究了条件渲染以及使用唯一键高效处理列表的方法，强化了 React 的声明式特性和渲染优化能力。

通过将这些概念整合到一个连贯的示例应用（如用户仪表板）中，你看到了如何应用 JSX 规则、动态 props、状态和高级渲染技术来构建一个交互式、模块化的用户界面。本章不仅为使用 JSX 打下了坚实的基础，还强调了它如何充当 JavaScript 逻辑与 HTML 结构之间的桥梁。

在扎实理解了 JSX 和元素渲染之后，你现在已准备好应对更复杂的主题。在下一章中，我们将深入探讨事件处理和条件逻辑，使你的组件具备响应用户交互并动态适应状态变化的能力。随着学习的深入，构建真正交互式和响应式应用的能力将成为核心焦点。