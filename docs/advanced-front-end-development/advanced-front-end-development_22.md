# 生命周期场景的高级 Hooks

React 提供了 `useRef` 和 `useLayoutEffect` 等高级 hooks，用于在函数组件中处理更复杂的生命周期场景。这些 hook 在管理可变引用以及在 DOM 更新后同步逻辑方面提供了强大的能力。

`useRef` hook 用于创建一个在重新渲染期间持久存在的可变引用。与状态变量不同，更新 `useRef` 的值不会触发重新渲染，因此它非常适用于访问 DOM 元素或在不引起不必要更新的情况下维护某些值。

另一方面，`useLayoutEffect` hook 在 DOM 更新之后、浏览器绘制屏幕之前同步执行。它特别适用于测量 DOM 元素或同步滚动位置等任务，因为它能确保在 effect 运行之前 DOM 已经更新。然而，开发者应谨慎使用 `useLayoutEffect`，因为如果过度使用，它会阻塞渲染并影响性能。清单 9-7 中的示例演示了如何使用 `useRef` 在组件挂载时将输入字段滚动到视图中。

```jsx
const ScrollToInput = () => {
  const inputRef = React.useRef(null);
  React.useEffect(() => {
    inputRef.current.scrollIntoView({ behavior: 'smooth' });
  }, []);
  return <input ref={inputRef} />;
}
```

清单 9-7 滚动到输入框

在这里，`useRef` 创建了一个对输入字段的引用，并且 `useEffect` hook 在组件渲染时将其滚动到视图中。这种方法避免了触发额外的重新渲染，并高效地与 DOM 进行交互。

**注意**

仅在必要时使用 `useLayoutEffect`，例如用于测量元素或同步 DOM，因为它是同步运行的，可能会延迟渲染。对于大多数副作用，`useEffect` 仍然是首选。

通过结合使用像 `useRef` 和 `useLayoutEffect` 这样的 hooks，开发者可以处理高级的生命周期场景，在保持代码简洁高效的同时，对函数组件的行为获得更强的控制力。

## 示例：带有清理功能的计时器组件

在清单 9-8 所示的示例中，我们使用 React hooks 构建了一个计时器组件，该组件每秒动态更新当前时间。这演示了如何使用 `useEffect` hook 处理副作用以及如何使用清理函数来防止资源泄漏。如图 9-1 所示，计时器组件的输出会每秒动态更新当前时间。

![](img/637644_1_En_9_Fig1_HTML.jpg)

图片显示当前时间，标题为"当前时间"的绿色文字。下方，时间以加粗黑色文字显示在白色背景上："下午 4:27:29"。

图 9-1 计时器组件动态显示当前时间

```jsx
const Timer = () => {
  const [time, setTime] = React.useState(new Date());
  React.useEffect(() => {
    // 启动一个计时器，每秒更新状态
    const timerID = setInterval(() => setTime(new Date()), 1000);
    // 组件卸载时清除计时器的清理函数
    return () => clearInterval(timerID);
  }, []); // 空依赖数组确保该 effect 只运行一次
  return <h1>{time.toLocaleTimeString()}</h1>;
}
```

清单 9-8 使用 Hooks 的计时器组件

在此示例中，我们使用 React hooks 创建了一个计时器组件，用于动态显示当前时间并每秒更新一次。该组件演示了使用 `useState` hook 进行状态管理，以及使用 `useEffect` hook 处理副作用，并附带一个清理函数来防止资源泄漏。

`useState` hook 使用 `new Date()` 初始化一个名为 `time` 的状态变量，并赋予其当前日期和时间。此状态将负责保存需要定期更新的当前时间。为了实现这一点，`useEffect` hook 使用 `setInterval` 设置了一个计时器，该计时器每秒通过调用带有更新值的 `setTime` 函数来更新 `time` 状态。`useEffect` hook 确保此副作用仅在组件挂载时运行一次，如空依赖数组 `[]` 所示。

此实现的一个关键方面是 `useEffect` 返回的清理函数。当组件卸载时，React 会自动调用此清理函数，确保使用 `clearInterval(timerID)` 清除通过 `setInterval` 创建的计时器。这种清理至关重要，因为如果不清理计时器，即使组件不再是 DOM 的一部分，它也会继续在后台运行。这类残留的定时器可能导致内存泄漏、不必要的性能开销或意外行为，尤其在组件被多次重新挂载时。

每秒钟更新一次的 `time` 状态，通过 `toLocaleTimeString()` 方法进行显示。该方法将 `Date` 对象格式化为可读的时间字符串，例如"上午 10:45:20"。格式化后的值在 `<h1>` 元素中渲染，UI 会随着状态的变化每秒无缝更新。

通过结合使用 `useState` 和 `useEffect`，这个计时器组件取代了传统的类组件生命周期方法，如用于设置计时器的 `componentDidMount` 和用于清理的 `componentWillUnmount`。这种方法使代码更简洁、更易于维护。总的来说，这个示例说明了带有 hooks 的函数组件如何高效地处理动态更新和资源清理，确保最佳性能并防止内存泄漏。

## 常见挑战与解决方案

在使用 React 组件和 hooks 时，开发者经常会遇到可能影响应用程序性能和行为的常见挑战。一个常见问题是内存泄漏，它发生在诸如计时器、订阅或事件监听器等资源未正确清理时。解决方案是确保所有副作用都通过 `useEffect` 中的清理函数或类组件中的 `componentWillUnmount` 方法得到清理。正确的清理可以防止那些可能拖慢或导致应用程序崩溃的残留操作。

另一个挑战是 `useEffect` 中的无限循环，这通常发生在 effect 的依赖数组中的依赖项未正确定义时。如果一个频繁变化的变量被不必要地包含在内，或者在需要时被忽略，effect 就会无限地重复运行。解决方案是仔细管理依赖数组，仅包含必要的变量，确保 effect 可预测地运行，并避免意外行为。

最后，hooks 中的逻辑混杂会使代码更难阅读和维护。在单个 `useEffect` hook 中混合不相关的逻辑会导致混乱并降低可重用性。推荐的解决方案是通过使用多个 `useEffect` hook 来分离关注点。每个 hook 应处理特定的逻辑片段，例如数据获取、事件监听或清理。这种方法有助于编写更清晰、模块化的代码，使其更易于理解和调试。



