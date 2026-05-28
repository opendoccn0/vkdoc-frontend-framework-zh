# 3. 组件、属性和状态

在 React 中，一切都围绕组件展开，组件构成了应用程序用户界面的构建块。组件是可复用的 UI 片段，它们可以通过**状态**管理自己的数据和行为，并通过**属性**接收外部数据。在本章中，我们将深入探讨 React 组件的核心概念，探索**函数组件**和**类组件**之间的区别，并介绍属性和状态管理。

到本章结束时，你将扎实理解如何创建和使用组件、管理组件的状态，以及以构建动态、交互式用户界面的方式向组件传递数据。

## 组件介绍

React 中的**组件**本质上是一个返回 UI 片段的 JavaScript 函数或类。组件允许你将应用程序分解为更小、自包含的单元，从而使你的代码更有条理且更易于复用。React 组件可以简单到只是一个按钮，也可以复杂到涵盖整个页面布局。图 3-1 展示了用于在 `src` 目录中组织 React 组件的文件夹结构。

在我们深入创建组件之前，先来组织一下项目：

1. 导航到 React 项目中的 `src` 文件夹。

2. 创建一个名为 `components` 的文件夹，用于存放所有组件。

3. 在 `components` 文件夹内，创建两个子文件夹：
   - `functionalComponents`
   - `classComponents`

![](img/637644_1_En_3_Fig1_HTML.jpg)

展示了 React 项目的目录结构。根文件夹是 "src"，包含两个子文件夹："assets" 和 "components"。"components" 文件夹包含两个子文件夹："classComponents" 和 "functionalComponents"。在 "src" 文件夹中还有一个名为 "App.jsx" 的文件。

图 3-1

展示 React 项目中函数组件和类组件组织方式的文件夹结构

## React 中组件的类型

React 支持两种主要类型的组件：**函数组件**和**类组件**。

### 函数式组件

函数式组件是返回 React 元素的 JavaScript 函数。它们是现代 React 中最常用的组件创建方式，尤其是在 **Hooks** 引入之后。函数式组件简单且轻量，非常适合不需要生命周期方法等高级功能的组件。在 `functionalComponents` 文件夹内，创建一个名为 `Greeting.jsx` 的文件，并添加如代码清单 3-1 所示的代码。

```javascript
// Greeting.jsx
const Greeting = () => {
return <h1>Functional Based Component!</h1>;
}
export default Greeting;
```

代码清单 3-1
Greeting 函数式组件

要渲染此组件，请打开 `src` 文件夹中的 `App.js`，导入 `Greeting` 组件并使用它，如代码清单 3-2 所示。图 3-2 展示了 `Greeting` 函数式组件的渲染输出。

![](img/637644_1_En_3_Fig2_HTML.jpg)

白色背景上的文本，以粗体黑色字体显示“Functional Based Component!”。

图 3-2

`Greeting` 函数式组件在浏览器中的渲染输出

```javascript
// App.jsx
import Greeting from './components/functionalComponents/Greeting.jsx';
import './App.css'
const App = () => {
return (
<div>
<Greeting />
</div>
);
}
export default App;
```

代码清单 3-2
应用程序入口点——函数式组件

在此示例中，`Greeting` 是一个函数式组件，它返回一个包含文本“Functional Based Component!”的 `h1` 元素。当你运行开发服务器时，此输出将显示在浏览器中。

### 类组件

在 Hooks 引入之前，**类组件**是创建更复杂组件的标准方式。类组件是使用 ES6 类创建的，并提供诸如**生命周期方法**之类的额外功能。尽管带有 Hooks 的函数式组件在很大程度上取代了类组件，但了解它们仍然有用，因为你可能会在旧版代码库中遇到类组件。在 `classComponents` 文件夹内，创建一个名为 `Greeting.jsx` 的文件，并添加如代码清单 3-3 所示的代码。

```javascript
// Greeting.jsx
import React, { Component } from 'react';
class Greeting extends Component {
render() {
return <h1>Class Based Component!</h1>;
}
}
export default Greeting;
```

代码清单 3-3
Greeting 类组件

要渲染此组件，请打开 `src` 文件夹中的 `App.js`，导入 `Greeting` 组件并使用它，如代码清单 3-4 所示。图 3-3 展示了 `Greeting` 类组件的渲染输出。

![](img/637644_1_En_3_Fig3_HTML.jpg)

白色背景上的文本，以粗体黑色字体显示“Class Based Component!”，强调了编程或软件开发中基于类的组件的概念。

图 3-3

`Greeting` 类组件在浏览器中的渲染输出

```javascript
// App.jsx
import Greeting from './components/class-components/Greeting.jsx';
const App = () => {
return (
<div>
<Greeting />
</div>
);
}
export default App;
```

代码清单 3-4
应用程序入口点——类组件

在此示例中，`Greeting` 是一个类组件，它继承自 `React.Component`，并拥有一个返回包含文本“Class Based Component!”的 `h1` 元素的 `render` 方法。当你运行开发服务器时，此输出将显示在浏览器中。

**注意**

虽然在新开发中推荐使用函数式组件，但了解类组件对于处理旧版 React 代码非常有益。

## 属性：向组件传递数据

**属性**（“properties”的缩写）是一种将数据从父组件传递到子组件的方式。属性是**只读的**，子组件无法修改它们；它们旨在提供组件正确渲染所需的信息。

在实现函数式组件时，`Props` 作为参数传递给函数式组件，并可在组件内部使用。让我们更新 `functionalComponents` 文件夹中的 `Greeting.jsx` 文件以使用属性，如代码清单 3-5 所示。

```javascript
// Greeting.jsx
const Greeting = ({ name }) => {
return <h1>Hello, {name}!</h1>;
}
export default Greeting;
```

代码清单 3-5
Greeting 函数式组件——带有名称属性

要渲染此组件，请打开 `src` 文件夹中的 `App.js`，导入 `Greeting` 组件并使用它，如代码清单 3-6 所示。图 3-4 展示了渲染输出。

![](img/637644_1_En_3_Fig4_HTML.jpg)

白色背景上的文本，以粗体黑色字体显示“Hello, John!”。

图 3-4

接收了 `name` 属性的 `Greeting` 函数式组件在浏览器中的渲染输出

```javascript
import Greeting from './components/functionalComponents/Greeting.jsx';
import './App.css'
const App = () => {
return (
<div>
<Greeting name="John" />
</div>
);
}
export default App;
```

代码清单 3-6
应用程序入口点——带有名称属性的函数式组件

在此示例中，`name` 是一个传递给 `Greeting` 组件的属性，使其能够动态显示“Hello, John!”。

在实现类组件时，`Props` 通过 `this.props` 对象访问。让我们更新 `classComponents` 文件夹中的 `Greeting.jsx` 文件以使用属性，如代码清单 3-7 所示。

# React 组件中的 Props 与 State

## 属性（Props）

```javascript
// Greeting.jsx
import React, { Component } from 'react';
class Greeting extends Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```
代码清单 3-7
`Greeting` 类组件——通过 `this.props` 访问属性

要渲染此组件，请打开 `src` 文件夹中的 `App.js`，导入 `Greeting` 组件并使用它，如代码清单 3-8 所示。图 3-5 展示了渲染输出。

![图 3-5](img/637644_1_En_3_Fig5_HTML.jpg)

该图像在白色背景上显示粗体黑色字母组成的文本“Hello, Jane!”。

图 3-5
通过 `this.props` 接收属性的 `Greeting` 类组件在浏览器中的渲染输出

```javascript
import Greeting from './components/classComponents/Greeting.jsx';
import './App.css'
const App = () => {
  return (
    <div>
      <Greeting name="Jane" />
    </div>
  );
}
export default App;
```
代码清单 3-8
应用程序入口点——类组件通过 `this.props` 访问属性

在此示例中，`name` 是一个传递给 `Greeting` 组件的属性，使其能够动态显示“Hello, Jane!”。

React 允许你为组件设置**默认属性**，以确保在没有提供属性时它们具有默认值。此外，可以使用**属性类型**来对属性实施类型检查，通过确保组件接收正确类型的数据来帮助防止错误，如代码清单 3-9 所示。

```javascript
import PropTypes from 'prop-types';
function Greeting({ name }) {
  return <h1>Hello, {name}!</h1>;
}
Greeting.defaultProps = {
  name: 'Guest'
};
Greeting.propTypes = {
  name: PropTypes.string
};
export default Greeting;
```
代码清单 3-9
使用默认属性和属性类型

**提示**
使用默认属性和属性类型可以提高代码的可靠性，并使你的组件更易于理解和维护。

## 状态：管理组件数据

**状态**是一种在组件内管理可能随时间变化的数据的方式。与从父组件传递到子组件的属性不同，状态是**组件内部**的，并且可以由组件自身更新。当状态发生变化时，React 会自动重新渲染组件以反映新状态。

### 在函数组件中使用状态

函数组件使用 `useState` Hook 来管理状态。`useState` Hook 返回一个包含两个元素的数组：当前状态和一个用于更新状态的函数，如代码清单 3-10 所示。此外，图 3-6 展示了 `Counter` 组件的渲染输出，其中计数从零开始，每次点击按钮都会递增。

![图 3-6](img/637644_1_En_3_Fig6_HTML.jpg)

一个数字计数器界面，显示“Count: 0”，下方有一个蓝色按钮，按钮上写着“Increment”。

**图 3-6** 使用 `useState` Hook 的 `Counter` 组件的输出

```javascript
import React, { useState } from 'react';
import './Counter.css';
function Counter() {
  const [count, setCount] = useState(0);
  return (
    <div>
      Count: {count}
      <button onClick={() => setCount(count + 1)}>
        Increment
      </button>
    </div>
  );
}
export default Counter;
```
**代码清单 3-10** 使用 `useState` 的简单计数器组件

在此示例中，`count` 是状态变量，`setCount` 是用于更新 `count` 的函数。每次点击按钮时，`setCount` 都会更新 `count`，从而触发组件重新渲染。

### 在类组件中使用状态

在类组件中，状态是通过 `this.state` 对象来管理的，并通过 `this.setState` 进行更新。下面是一个在代码清单 3-11 中以类组件形式实现的简单计数器组件示例。

```javascript
import React, { Component } from 'react';
import './Counter.css'; // 导入 CSS 文件
class Counter extends Component {
  constructor(props) {
    super(props);
    this.state = { count: 0 };
  }
  increment = () => {
    this.setState((prevState) => ({ count: prevState.count + 1 }));
  };
  render() {
    return (
      <div>
        Count: {this.state.count}
        <button onClick={this.increment}>
          Increment
        </button>
      </div>
    );
  }
}
export default Counter;
```
**代码清单 3-11** 类组件中的简单计数器组件

在此示例中，`this.state.count` 保存当前状态，`this.setState` 更新 `count`，从而使组件使用更新后的值重新渲染。每次点击“Increment”按钮时，`increment` 方法都会通过递增 `count` 值来更新状态。图 3-7 展示了 `Counter` 类组件的渲染输出，其中显示了计数和递增按钮。

![图 3-7](img/637644_1_En_3_Fig7_HTML.jpg)

一个数字计数器显示，文本“Count: 4”上方有一个蓝色按钮，按钮上写着“Increment”。该按钮被设计为点击时增加计数。

**图 3-7** 使用 `this.state` 和 `this.setState` 的 `Counter` 类组件的输出

> **警告**
> 在类组件中，避免直接修改 `this.state`；始终使用 `this.setState` 来更新状态。

## Props 与 State 的区别

在 React 中，props 和 state 在数据管理中都扮演着重要角色，但它们服务于不同的目的，并且处理方式也有所不同。理解它们之间的区别对于构建有效且可维护的组件至关重要。请参考表 3-1 了解 props 和 state 之间的对比。

**表 3-1** Props 与 State 的对比

| 特性 | Props | State |
| --- | --- | --- |
| 定义 | 从父组件传递给子组件的数据 | 在组件内部管理的数据 |
| 可变性 | 只读 | 可修改 |
| 目的 | 传递信息 | 存储动态数据 |
| 在函数组件中的访问 | 直接访问（作为函数参数） | `useState` Hook |
| 在类组件中的访问 | `this.props` | `this.state` |

1.  **Props**：它是“属性”的缩写，用于将数据从父组件传递给子组件。Props 是只读的，意味着接收数据的组件不能直接修改它们。Props 使组件更具可复用性和可定制性，因为你可以为每个实例传递不同的值。

2.  **State**：与从父组件传递下来的 props 不同，state 是在组件内部进行管理的。它代表可以随时间变化的数据。组件可以修改自己的 state，当 state 更新时，React 会重新渲染组件以反映新数据。State 通常用于动态变化的数据，如表单输入或开关切换。

## 使用 Props 和 State 的最佳实践

在 React 中使用 props 和 state 时，遵循最佳实践有助于你构建干净、可维护且高效的组件。其中一条关键原则是尽可能将状态保持在组件本地。状态应仅用于随时间变化且特定于该组件的数据。对于共享或静态数据，请考虑使用 props 或 context 代替。过度使用状态会不必要地使组件复杂化，并使其更难以维护，因此在适当的地方使用 props 和 context 非常重要。例如，如果需要管理多个相关的状态片段，通常最好将它们分组到一个单一对象中，以便于处理并减少错误。

当通过 `props` 传递数据时，一个好的做法是在组件函数中直接解构 `props`。这可以减少对 `props` 对象的重复引用，从而简化代码，使其更具可读性和简洁性。另一个重要的最佳实践是使用 `PropTypes` 来验证 `props` 的数据类型。这可以确保将正确类型的数据传递给你的组件，有助于你在开发早期发现潜在的错误。此外，设置默认 `props` 可以为未明确传递的 `props` 提供回退值，这可以防止应用程序中出现意外行为。

为了进一步维护干净的代码库，请避免直接修改状态。始终使用适当的状态更新函数，例如类组件中的 `setState` 或函数组件中的 `useState` 更新器，以确保 React 能够正确地跟踪并触发重新渲染。同样，尽量不要向子组件传递过多的 `props`；只传递必要的 `props` 以保持代码简单且易于理解。对于子组件需要向父组件通信的情况，一个很好的做法是使用作为 `props` 传递的回调函数。这允许子组件在其父组件中触发特定操作，确保数据和事件的清晰流动。

通过遵循这些最佳实践，你可以使你的 React 组件更具可预测性、更易于复用和调试。无论是在本地管理状态、通过 `props` 传递数据，还是利用 `PropTypes` 进行验证，这些原则都将帮助你创建可扩展且健壮的应用程序。

> **注意**
>
> 遵循 `props` 和 `state` 的最佳实践可以使你的代码更具可预测性，更易于调试。