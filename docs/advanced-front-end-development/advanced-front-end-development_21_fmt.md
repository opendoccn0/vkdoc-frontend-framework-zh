# 生命周期方法与 Hooks

React 组件遵循一个明确定义的生命周期，从创建到从 DOM 中移除，经历不同的阶段。理解这一生命周期对于管理状态、处理副作用以及在动态应用中确保高效性能至关重要。

传统上，类组件依赖`componentDidMount`、`componentDidUpdate`和`componentWillUnmount`等生命周期方法来与这些阶段交互。然而，React Hooks（如`useEffect`和`useState`）的引入彻底改变了函数组件，使其能够更直观、更简洁地管理状态和生命周期事件。

本章将探讨组件生命周期的关键阶段——挂载、更新和卸载——及其对应的生命周期方法和 Hooks。通过实际示例、高级技术和最佳实践，你将学习如何利用这些工具创建清晰、高效且响应迅速的应用程序。无论你使用的是类组件还是函数组件，掌握这些概念都是编写现代 React 应用的基础。

## 理解组件生命周期

React 组件遵循一个结构化的生命周期，控制着其从创建到移除的行为。该生命周期分为三个关键阶段：挂载、更新和卸载。理解并管理这些阶段，使开发者能够高效地处理状态初始化、副作用、DOM 更新和资源清理等任务。

- **挂载阶段**：此阶段始于组件被创建并插入 DOM。它非常适合执行诸如设置初始状态或获取数据等任务。例如：
  - 在类组件中，使用`componentDidMount`方法在组件渲染后获取 API 数据。
  - 在函数组件中，使用带有空依赖数组`[]`的`useEffect` Hook 执行类似任务。

- **更新阶段**：此阶段在组件的状态或属性发生变化、触发重新渲染时发生。开发者利用此阶段更新 DOM 或响应用户交互。
  - 在类组件中使用`componentDidUpdate`处理更新，或在函数组件中使用带有依赖项的`useEffect` Hook。
  - 为优化性能，`shouldComponentUpdate`方法允许你控制不必要的重新渲染。

- **卸载阶段**：此最终阶段将组件从 DOM 中移除。开发者必须清理事件监听器、定时器或订阅等资源，以防止内存泄漏。
  - 在类组件中，使用`componentWillUnmount`方法。
  - 在函数组件中，在`useEffect` Hook 内实现清理函数。

React 还通过`componentDidCatch`方法提供了一个错误处理阶段，用于在渲染或生命周期事件期间优雅地管理错误，例如记录错误或显示备用 UI。

通过有效利用生命周期方法和 Hooks，开发者可以优化性能、高效管理资源，并确保 React 应用中的数据一致性。

## 类组件中的生命周期方法

React 中的生命周期方法专属于类组件，允许开发者切入组件的特定生命周期阶段。这些方法对于处理数据获取、性能优化和资源清理等任务至关重要。生命周期分为三个主要阶段：挂载、更新和卸载。

### 挂载阶段

挂载阶段发生在组件被创建并插入到 DOM 时，如代码清单 9-1 所示。

1. `constructor`：这是组件创建时调用的第一个方法。它用于初始化状态和绑定方法。应避免在此处调用 `setState`，因为它仅用于初始设置。

2. `componentDidMount`：在组件被渲染到 DOM 后立即调用。它通常用于执行数据获取、启动订阅或进行 DOM 操作等任务。

```
class DataFetcher extends React.Component {
  constructor(props) {
    super(props);
    this.state = { data: null };
  }
  componentDidMount() {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then((response) => response.json())
      .then((data) => this.setState({ data }));
  }
  render() {
    return {this.state.data ? 'Data Loaded' : 'Loading...'};
  }
}
```

代码清单 9-1 挂载与数据获取

**注意**：避免在 `constructor` 中调用 `setState`。请在 `componentDidMount` 中使用它来进行初始渲染后的状态更新。

### 更新阶段

更新阶段发生在组件因其状态或属性发生变化而重新渲染时，如代码清单 9-2 所示。

1. `shouldComponentUpdate`：该方法允许你控制组件是否重新渲染。通过返回 `false`，你可以避免不必要的渲染并优化性能。

2. `componentDidUpdate`：在组件在 DOM 中更新后调用。这对于响应状态或属性的变化而执行操作（例如获取新数据或更新 DOM）非常有用。

### 卸载阶段

卸载阶段发生在组件从 DOM 中移除时。

1. `componentWillUnmount`：此方法用于执行清理任务，例如移除定时器、事件监听器或取消服务订阅。适当的清理可以确保资源得到释放并防止内存泄漏。

```
class Timer extends React.Component {
  componentDidMount() {
    this.timerID = setInterval(() => console.log('Tick'), 1000);
  }
  componentWillUnmount() {
    clearInterval(this.timerID);
  }
  render() {
    return Timer Running;
  }
}
```

代码清单 9-2 在 `componentWillUnmount` 中进行清理

**提示**：始终在 `componentWillUnmount` 中清理定时器、事件监听器或订阅，以避免内存泄漏。

## 函数式组件的 Hooks

React 在 16.8 版本中引入了 Hooks，彻底革新了函数式组件，使其能够使用之前仅限于类组件的状态和生命周期特性。Hooks 使开发者能够编写更简洁、更清晰的代码，同时避免了类的复杂性。最常用的 hooks 包括用于管理状态的 `useState` 和用于处理副作用的 `useEffect`。

### 使用 `useEffect` 处理副作用

`useEffect` hook 将 `componentDidMount`、`componentDidUpdate` 和 `componentWillUnmount` 的功能整合到一个方法中。它允许函数式组件处理副作用，如数据获取、DOM 更新或订阅。

`useEffect` 的语法包括一个执行副作用的函数，以及一个可选的从该函数返回的清理函数。一个依赖数组决定了副作用何时应重新运行。如果依赖数组为空，则副作用仅在初始渲染后运行一次，如代码清单 9-3 和 9-4 所示。

```
useEffect(() => {
  // 执行副作用
  return () => {
    // 清理
  };
}, [dependencies]);
```

代码清单 9-3 `useEffect` 语法

```
const DataFetcher = () => {
  const [data, setData] = React.useState(null);
  React.useEffect(() => {
    fetch('https://jsonplaceholder.typicode.com/posts')
      .then((response) => response.json())
      .then((data) => setData(data));
  }, []); // 空的依赖数组确保此操作仅运行一次
  return {data ? 'Data Loaded' : 'Loading...'};
}
```

代码清单 9-4 使用 `useEffect` 进行数据获取

`useState` hook 用于在函数式组件中管理数据状态，提供一种简单的方式来初始化和更新状态值。`useEffect` hook 负责在组件挂载时获取数据，由空的依赖数组指示，这确保了副作用仅在初始渲染后运行一次。这种方法有效地取代了类组件中使用的 `componentDidMount` 生命周期方法，使逻辑更简洁、更易读且更易于管理。通过将状态和副作用逻辑整合到函数式组件中，hooks 在不牺牲功能的前提下简化了 React 开发。

### 使用 `useState` 管理状态

`useState` hook 将状态管理引入函数式组件，允许它们持有和更新局部状态。与使用 `this.setState` 的类组件不同，`useState` 提供了一种更简单的方式来声明状态变量并更新它们，如代码清单 9-5 和 9-6 所示。

```
const [state, setState] = useState(initialValue);
```

代码清单 9-5 `useState` 语法

`state` 持有状态的当前值，而 `setState` 函数负责更新状态并触发组件的重新渲染。这确保了对状态的任何更改都会立即反映在 UI 中，使组件与其数据保持同步。

```
const Counter = () => {
  const [count, setCount] = React.useState(0);
  return (
    <div>
      <p>Count: {count}</p>
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
```

代码清单 9-6 使用 `useState` 的计数器组件

`useState` hook 使用初始值 `0` 初始化 `count` 状态，为在函数式组件中管理局部状态提供了一种简单的方式。每当按钮被点击时，`setCount` 函数用于增加计数，更新状态并触发重新渲染。这种方法取代了类组件中使用的 `this.state` 和 `this.setState`，使状态管理更加直接且易于实现。