# 示例：构建一个简单的用户列表应用

在本节中，我们将构建一个**用户列表应用**，该应用演示了截至目前我们讨论的所有概念——**props**、**state**、**默认 props**、**解构**以及 React 最佳实践。此应用将显示一个用户列表，包含每个用户的姓名、电子邮件和活动状态。用户可以通过按钮动态地切换他们的活动状态。这个示例将所有这些概念结合在一起，创建了一个简单而实用的 React 应用。

我们从**App 组件**开始，它是应用的主入口点，如代码清单 3-12 所示。在此组件内部，我们使用一个用户列表来初始化 state，每个用户都被表示为一个包含 `id`、`name`、`email` 和 `isActive` 属性的对象。为了处理用户活动的变化，我们定义了一个 `toggleUserActivity` 函数，该函数接受一个用户的 ID 作为参数。此函数遍历用户列表，切换给定 ID 用户的 `isActive` 属性，同时保持其余 state 不变。这种方法遵循了 React 的最佳实践，确保了 state 的不可变更新。然后，`App` 组件通过 props 将用户数据和切换函数传递给 `UserList` 组件，使子组件能够访问和操作这些数据。以下是 `App` 组件的实现方式。

```
// App.jsx
import React, { useState } from 'react';
import UserList from './components/UserList';
const App = () => {
const [users, setUsers] = useState([
{ id: 1, name: 'John Doe', email: 'john@example.com', isActive: true },
{ id: 2, name: 'Jane Smith', email: 'jane@example.com', isActive: false },
]);
const toggleUserActivity = (id) => {
setUsers((prevUsers) =>
prevUsers.map((user) =>
user.id === id ? { ...user, isActive: !user.isActive } : user
)
);
};
return (

User List

);
}
export default App;
代码清单 3-12
App.jsx——应用的入口点
```

`UserList` 组件充当了一个中间层，它从 `App` 组件接收用户列表和切换函数作为 props。它使用 `map` 方法遍历用户列表，并为每个用户渲染一个 `User` 组件。该组件展示了如何通过 props 将数据和操作传递给子组件，如代码清单 3-13 所示。`UserList` 组件的实现如下所示。

```
// UserList.jsx
import React from 'react';
import User from './User';
import './UserList.css';
const UserList = ({ users, toggleActivity }) => {
return (

User List
{users.map((user) => (

))}

);
}
export default UserList;
代码清单 3-13
用户列表函数式组件
```

接下来，`User` 组件显示单个用户的详细信息。它使用**解构**来提取诸如 `id`、`name`、`email`、`isActive` 和 `toggleActivity` 等 props。此组件渲染用户的姓名、电子邮件和活动状态。它还包含一个按钮，点击时调用以用户 ID 为参数的 `toggleActivity` 函数，从而允许父组件更新用户的状态，如代码清单 3-14 所示。以下是 `User` 组件的实现。

```
// src/components/User.jsx
import React from 'react';
import PropTypes from 'prop-types';
import './UserList.css';
const User = ({ id, name, email, isActive, toggleActivity }) => {
return (

{name}
Email: {email}
Status: {isActive ? 'Active' : 'Inactive'}
 toggleActivity(id)}
>
{isActive ? 'Deactivate' : 'Activate'}

);
}
// PropTypes 和 defaultProps（可选，与原始代码一致）
User.propTypes = {
id: PropTypes.number.isRequired,
name: PropTypes.string.isRequired,
email: PropTypes.string.isRequired,
isActive: PropTypes.bool,
toggleActivity: PropTypes.func.isRequired,
};
User.defaultProps = {
isActive: false,
};
export default User;
代码清单 3-14
用户函数式组件
```

`User` 组件展示了几个关键的最佳实践。它使用 PropTypes 来强制检查它接收的 props 的类型，确保组件按预期运行并避免运行时错误。该组件还为 `isActive` 定义了一个默认 prop，如果未显式提供，则将其值设置为 `false`。通过使用解构，该组件避免了重复引用 `props`，使代码保持清晰和可读。

当你运行应用时，`App` 组件渲染 `UserList` 组件，后者又为列表中的每个 `user` 渲染一个 `User` 组件。每个 User 显示用户的姓名、电子邮件和活动状态，并带有一个可在“Active”和“Inactive”之间切换活动状态的按钮。点击该按钮会触发 `App` 组件中的 `toggleUserActivity` 函数，更新 state 并以更新后的状态重新渲染 UI。图 3-8 显示了应用渲染后的输出结果，包含一个用户列表及其各自的活动状态。

![](img/637644_1_En_3_Fig8_HTML.jpg)

一个显示两个用户卡片的用户列表界面。第一张卡片显示“John Doe”，电子邮件为“john@example.com”，状态为活跃，带有一个红色的“Deactivate”按钮。第二张卡片显示“Jane Smith”，电子邮件为“jane@example.com”，状态为非活跃，带有一个绿色的“Activate”按钮。

图 3-8

应用的渲染输出，展示带有活动状态切换功能的用户列表

此应用演示了 React 概念（如**状态管理**、**props**、**默认 props**、**解构**和 PropTypes）的实际应用。通过遵循最佳实践，你可以创建可复用、可预测且易于维护的组件，这些组件易于扩展。有了这些理解，你现在已经具备了在 React 中构建动态、交互式应用的能力。




## 总结

在本章中，我们探讨了 React 的基本构建块：`组件`、`属性`和`状态`。`组件`是 React 应用的核心单元，允许你将用户界面划分为更小、可复用且独立的模块。我们讨论了两类组件——`函数组件`（轻量且现代化）和`类组件`（较旧但在遗留代码库中仍重要）。这两类组件都用于渲染动态 UI 元素，其中函数组件因其简洁性和 Hooks 的引入而成为新开发项目的首选。

我们深入研究了`属性`——一种将数据从父组件传递到子组件的机制。属性是不可变的，因此非常适合定制和复用组件，同时确保单向数据流。通过使用属性，我们演示了如何将用户信息传递给子组件以实现动态内容生成。为了让代码更简洁易读，我们还引入了`解构属性`的概念，这是一种简化组件内属性访问方式的最佳实践。

本章还介绍了`状态`——一种管理随时间变化的组件特定数据的机制。与属性不同，状态是可变的，允许组件展现交互行为，例如切换用户活动状态或更新表单字段。通过将状态保持在所属组件内部并以不可变方式更新它，我们确保了可预测且易于维护的结构。我们还探索了状态和属性如何协同工作，通过状态管理数据、属性沿组件树向下传递数据，从而创建动态应用。

为将所有概念串联起来，我们构建了一个小型应用——`用户列表示例应用`——演示了如何协调使用组件、属性和状态。这个实践示例展示了如何：

*   使用属性将数据从父组件传递到子组件。
*   使用状态管理用户活动并动态更新 UI。
*   实施最佳实践，如解构属性、用 `PropTypes` 验证数据以及设置`默认属性`，以确保组件健壮且无错误。

最后，我们强调了有效管理状态和属性的最佳实践，包括保持状态本地化、避免过度使用状态以及确保数据验证。这些实践不仅能让你的 React 组件更易维护，还能提升性能和可靠性。

通过本章，你现在已经牢固掌握了如何创建和管理组件、如何利用属性在组件间传递数据、以及如何借助状态实现动态交互。这些概念构成了 React 开发的基石，使你能够构建可复用、可交互且可扩展的应用。在下一章中，我们将深入探讨`JSX 与元素渲染`，你将学习如何将 JavaScript 与类似 HTML 的语法结合，以定义组件的结构并实现动态渲染。

