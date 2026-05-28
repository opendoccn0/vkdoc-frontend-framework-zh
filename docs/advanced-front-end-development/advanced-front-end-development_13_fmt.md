# 为组件行为创建可复用的函数

将逻辑封装到可复用的函数中，是维护清晰且模块化的 React 组件的关键实践。通过将特定行为隔离到函数中，你不仅可以简化组件，还能增强其可复用性和可测试性。处理重复或通用逻辑的函数能显著减少代码重复，让你的应用更易于管理。

请参考代码清单 5-8 中的示例，一个切换按钮在“开”和“关”状态之间切换。切换状态的逻辑被封装在了一个函数中，确保了组件保持组织结构清晰，并且专注于其自身目的。

```jsx
// ToggleButton.jsx
import React, { useState } from 'react';
const ToggleButton = () => {
const [isOn, setIsOn] = useState(false);
const toggle = () => setIsOn(!isOn);
return <button onClick={toggle}>{isOn ? 'ON' : 'OFF'}</button>;
}
export default ToggleButton;
```
代码清单 5-8 带函数的切换按钮

在此示例中，`toggle` 函数负责更新状态变量 `isOn`。每次点击按钮，`toggle` 函数就会在 `true` 和 `false` 之间切换状态。通过将此逻辑与 JSX 分离，组件在保持清晰并专注于渲染的同时，由函数来处理行为。

这种方法不仅提高了代码的可读性，还使逻辑具有可复用性。例如，同一个 `toggle` 函数也可以适配到需要类似功能的其他组件，比如切换可见性、启用/禁用功能或切换主题。

**提示：** 在列表中使用键（key）来帮助 React 识别哪些项目被更改、添加或移除。这在条件渲染列表时尤其重要，因为它能优化重新渲染。

## 示例：构建交互式登录表单

为了巩固本章讨论的事件处理和条件渲染概念，让我们创建一个交互式登录表单。该表单将处理用户输入、验证登录凭据，并在成功登录后显示个性化的欢迎信息。通过整合 React 的状态管理、事件处理和条件渲染，我们可以演示如何构建动态且响应式的用户界面。

整个应用旨在提供一个功能完善的交互式登录表单。代码清单 5-9 展示了 `LoginForm.jsx` 文件的代码，该文件是应用的入口点。

```jsx
// LoginForm.jsx
import React, { useState } from 'react';
import './LoginForm.css';
const LoginForm = () => {
const [username, setUsername] = useState('');
const [password, setPassword] = useState('');
const [isLoggedIn, setIsLoggedIn] = useState(false);
const [errorMessage, setErrorMessage] = useState('');
const handleSubmit = (event) => {
event.preventDefault();
if (username === 'user' && password === 'password') {
setIsLoggedIn(true);
setErrorMessage('');
} else {
setErrorMessage('凭据无效。请重试。');
}
};
const handleLogout = () => {
setIsLoggedIn(false);
setUsername('');
setPassword('');
};
return (
<div className="login-container">
{isLoggedIn ? (
<div>
<h2>欢迎，{username}！</h2>
<button onClick={handleLogout}>登出</button>
</div>
) : (
<form onSubmit={handleSubmit}>
<h2>登录</h2>
{errorMessage && <p className="error-message">{errorMessage}</p>}
<div>
<label>用户名：</label>
<input
type="text"
value={username}
onChange={(e) => setUsername(e.target.value)}
className="input-field"
/>
</div>
<div>
<label>密码：</label>
<input
type="password"
value={password}
onChange={(e) => setPassword(e.target.value)}
className="input-field"
/>
</div>
<button type="submit">登录</button>
</form>
)}
</div>
);
}
export default LoginForm;
```
代码清单 5-9 交互式登录表单

当用户未登录时，会显示登录表单，如图 5-1 所示。登录表单包含用户名和密码的输入字段，以及一个“登录”按钮。如果提交的凭据无效，还会显示一条错误信息。当 `isLoggedIn` 状态为 `false` 时，会显示此界面，提示用户输入凭据以继续。

![](img/637644_1_En_5_Fig1_HTML.jpg)

*图 5-1：一个登录表单，包含“用户名”和“密码”字段，以及字段下方的一个蓝色“登录”按钮。*

当用户成功登录时，会动态呈现欢迎界面，如图 5-2 所示。欢迎界面包含一条个性化问候语（`欢迎，{username}！`）和一个“登出”按钮。当 `isLoggedIn` 状态为 `true` 时，会显示此界面。

![](img/637644_1_En_5_Fig2_HTML.jpg)

*图 5-2：网页上的欢迎信息以粗体显示“Welcome, user!”，下方有一个蓝色“Logout”按钮。*

交互式登录表单展示了关键的 React 概念，提供了无缝且用户友好的体验。该应用利用**事件处理**来管理关键交互，如表单提交和登出操作。`handleSubmit` 方法验证用户输入，阻止浏览器的默认行为，并确保检查凭据。类似地，`handleLogout` 方法处理登出过程，将应用状态重置为初始值。

表单和欢迎信息基于 `isLoggedIn` 状态，通过**条件渲染**动态切换。这确保了用户只看到合适的界面，提升了可用性。**状态管理**通过 `useState` 钩子实现，该钩子追踪 `username`、`password`、`isLoggedIn` 和 `errorMessage` 状态，使 UI 能够实时更新。

应用还融入了**CSS 样式**，以创建清晰现代的界面，强调了美观在提升用户体验中的重要性。输入有效凭据（用户名为“user”，密码为“password”）后，应用会更新 `isLoggedIn` 状态并显示个性化欢迎信息。如果凭据无效，则会显示错误信息，而无需重新加载页面。“登出”按钮会重置状态，将用户重定向回登录表单。

此实现展示了 React 的强大功能，包括状态管理、条件渲染和事件处理，同时保持了注重用户交互和体验的专业设计。

## 摘要

在本章中，我们深入探讨了在 React 应用中处理用户交互与动态控制内容展示的关键概念。我们从事件处理入手，理解了在函数式组件和类组件中如何管理用户操作（如点击和表单提交）。本章重点阐述了函数式组件（利用 `useState` 等钩子）与类组件（需显式绑定事件处理函数以确保正确的上下文）在事件处理语法上的差异。

接着，我们研究了条件渲染，这是构建响应式与交互式用户界面的重要工具。我们涵盖了多种技术，包括针对复杂条件使用 `if` 语句、内联逻辑中运用三元运算符，以及利用逻辑 `&&` 运算符实现简洁的条件渲染。每种方法均通过实际示例进行阐释，以说明如何根据动态条件有效调整用户界面。

为巩固这些概念，我们构建了一个实际应用：一个交互式登录表单。该示例演示了如何处理表单提交事件、验证用户输入，以及运用条件渲染在成功登录后显示个性化欢迎信息。该登录表单还展示了清晰的 UI 设计与状态管理，将本章的关键主题整合在一个连贯、真实的场景中。

通过结合事件处理、状态管理和条件渲染，本章赋予你创建动态且用户响应式 React 应用的能力。在下一章中，我们将聚焦于高效地渲染列表，进一步深化这些技能。你将学习如何动态生成项目列表、唯一键在追踪组件更新中的作用，以及有效管理数据驱动用户界面的策略。掌握这些工具后，你将能够构建无缝处理数据集合的 React 应用。