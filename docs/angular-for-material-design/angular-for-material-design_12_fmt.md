# 5. Angular：数据绑定与变更检测

标记语言（如 `HTML`）更适合构建视图。它是声明式的，并且易于阅读。当我们在 `Angular` 应用程序中构建网页时，视图是用 `HTML` 构建的。数据和逻辑则保留在 `TypeScript` 类中。传统上，`JavaScript` API（以及 `JQuery`）允许你查询和选择 `HTML` 元素。`JavaScript` 代码可能会读取所选元素的值或为其设置值。随着应用程序规模和复杂性的增长，这种方法变得容易出错且复杂。

`Angular` 通过数据绑定解决了这个问题。数据绑定有助于将 `TypeScript` 代码中的数据带到视图或 `HTML`，反之亦然。本章讨论数据绑定及其方法。本章还涵盖了 `Angular` 的变更检测策略。这是 `Angular` 实现数据绑定的一个关键特性。`Angular` 的新方法（与 `AngularJS` 1.x 的 `digest cycle` 相比）是构建性能更优的现代 `Angular` 应用程序的核心。

让我们从数据绑定开始。