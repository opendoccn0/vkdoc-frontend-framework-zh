# 10. 生态系统：扩展 React Native

*文明的进步在于扩展我们无需思考即可执行的操作数量。*

——阿尔弗雷德·诺思·怀特黑德

如果您已经走到这一步，您可以自豪地说自己已成为一名 React Native 开发者。在本最后一章中，您将学习如何使用一些非常有用、稳定且流行的库来加速 React Native 开发。这些库旨在让您的工作更轻松，并帮助您更快地创建应用程序。本章涵盖以下主题：



## 热门的 React Native 库

-   热门的 React Native 库
-   社区、帮助以及后续发展

## 热门的 React Native 库

自诞生之日起，React Native 生态系统便取得了飞跃式的发展。React Native 社区充满活力且极具生产力：每周都有新事物涌现，以解决开发中的复杂问题。当你读到这一章及我们完成本书时，想必又有了许多新的进展（本章稍后会分享如何持续关注社区动态）。然而，本章提供了一个按类别整理的精选库列表，旨在帮助你提高 React Native 开发效率。

### 用户界面

#### Styled-components

`Styled-components` 允许你编写真实的 CSS 代码来为组件设置样式。它消除了组件与样式之间的映射关系：将组件作为底层样式构建块使操作变得简单。参见 [`https://github.com/styled-components/styled-components`](https://github.com/styled-components/styled-components)。

#### Lottie-react-native

Lottie 是一个面向 Android 和 iOS 的移动端库，它能够解析通过 bodymovin（一个用于导出网页动画的 After Effects 扩展）导出为 JSON 格式的 Adobe After Effects 动画，并在移动平台上原生渲染。在此访问 `Lottie` 移动端库：[`https://github.com/react-native-community/lottie-react-native`](https://github.com/react-native-community/lottie-react-native)。

#### React-native-vector-icons

这个库非常适合用于按钮、Logo、导航栏和标签栏。它易于扩展、设计样式并集成到你的项目中。它为 React Native 提供了可自定义的图标，支持 `NavBar`/`TabBar`/`Toolbar`、图片源以及完整的样式设置。参见 [`https://github.com/oblador/react-native-vector-icons`](https://github.com/oblador/react-native-vector-icons)。

### 表单

#### Formik

Formik 是一个简单的库，它能帮你解决 React 中表单处理的三个复杂部分：获取表单状态中的值、验证和错误消息，以及处理表单提交。参见 [`https://github.com/jaredpalmer/formik`](https://github.com/jaredpalmer/formik)。

#### Redux-form

`Redux-form` 是在 Redux 中管理表单状态最便捷的方式。要使用此模块，你需要对 Redux 状态容器和高阶组件有一定的了解。参见 [`https://github.com/erikras/redux-form/`](https://github.com/erikras/redux-form/)。

### 类型检查与代码规范

#### ESLint

ESLint 是一个开源项目，其最终目标是为 JavaScript 提供一个可插拔的代码规范检查工具。有许多来自流行项目的现成 ESLint 配置可供你的应用程序导入，同时你也可以根据自己的需求创建新的自定义代码规范规则。参见 [`https://eslint.org/`](https://eslint.org/)。

#### Prop-types

`Prop-types` 是一个帮助在运行时对 React props 及类似对象进行类型检查的库。参见 [`https://www.npmjs.com/package/prop-types`](https://www.npmjs.com/package/prop-types)。

#### Flow

Flow 是一个 JavaScript 的静态类型检查器，它可以帮助你尽早发现代码中的问题，而无需猜测和手动检查。`Flow` 在你编码和修改时提供实时反馈。参见 [`https://flow.org/`](https://flow.org/)。

### 测试

#### Jest

Jest 是一个测试框架，易于使用并与你的 React Native 应用程序集成。React Native 0.38 及以上版本已内置 Jest。Jest 还支持快照测试，这是管理 UI 变更的一种绝佳方式。参见 [`https://jestjs.io/`](https://jestjs.io/)。

#### Enzyme

Enzyme 是由 Airbnb 创建并开源的测试工具。它支持大量功能，如浅渲染、完整 DOM 渲染和静态渲染标记。它是 Jest 的优秀补充。Enzyme 的 API 直观且灵活，因为它们模仿了用于 DOM 操作的 jQuery API。参见 [`https://github.com/airbnb/enzyme`](https://github.com/airbnb/enzyme)。

#### Chai

Chai 是一个基于测试驱动开发和行为驱动开发的断言测试库。与 Enzyme 一样，Chai 也能增强其他测试框架。参见 [`https://www.chaijs.com/`](https://www.chaijs.com/)。

#### Mocha

Mocha 是一个 JavaScript 测试框架，它让异步测试变得简单。Mocha 串行执行测试并提供准确的报告，同时能将未捕获的异常映射到正确的测试用例。参见 [`https://mochajs.org/`](https://mochajs.org/)。

### 与 API 和后端交互

#### Axios

Axios 是一个 JavaScript 的 HTTP 客户端，用于向 REST 端点发起 HTTP 请求并执行 CRUD 操作。Axios 支持 Promise API，能够拦截请求和响应，帮助转换请求和响应数据，并拥有更多其他功能。参见 [`https://github.com/axios/axios`](https://github.com/axios/axios)。

#### Apollo

如果你计划使用 GraphQL，你最终会用到 Apollo。它是 GraphQL 的一种实现，有助于在云端管理数据。Apollo 包含两个用于客户端和服务器的开源库，以及一些开发者工具，这些工具提供了在生产环境中自信运行图形 API 所需的一切。参见 [`https://www.apollographql.com/docs/react/recipes/react-native.html`](https://www.apollographql.com/docs/react/recipes/react-native.html)。

#### React-native-firebase

`React-native-firebase` 是一组官方 React Native 模块的集合，用于连接 Firebase 服务；每个模块都是一个轻量级的 JavaScript 层，连接 iOS 和 Android 的原生 Firebase SDK。参见 [`https://github.com/invertase/react-native-firebase`](https://github.com/invertase/react-native-firebase)。

### 路由

#### React Router

React Router 是一组导航组件，它们以声明方式与你的应用程序组合。无论你是希望你的 Web 应用拥有可添加书签的 URL，还是在 React Native 中拥有一种可组合的导航方式，React Router 都能完美胜任。参见 [`https://reacttraining.com/react-router`](https://reacttraining.com/react-router)。

#### React Navigation

React Navigation 诞生于 React Native 社区对一种易于扩展且易用的导航解决方案的需求，该方案完全用 JavaScript 编写（因此你可以阅读并理解所有源代码），并构建于强大的原生基础之上。参见 [`https://reactnavigation.org/`](https://reactnavigation.org/)。

### 工具类

#### Lodash

Lodash 是一个 JavaScript 库，它使用函数式编程范式为常见编程任务提供实用函数。Lodash 是任何应用程序中最常用的库之一，在 JavaScript 世界中非常流行。参见 [`https://lodash.com/docs/4.17.11`](https://lodash.com/docs/4.17.11)。

#### Ramda

Ramda 是一个专门为函数式编程风格设计的库，它使得创建函数管道变得容易，并且从不修改用户数据。参见 [`https://ramdajs.com/`](https://ramdajs.com/)。

#### Moment

`Moment.js` 在处理 JavaScript 中的日期方面非常出色，这在开发应用程序时总会遇到。参见 [`https://momentjs.com/`](https://momentjs.com/)。

#### Reselect

Reselect 是一个与 Redux 配合使用的简单“选择器”库。它具有关键特性，例如选择器可以计算派生数据，从而使 Redux 能够存储尽可能最小的状态。选择器非常高效；除非其参数之一发生变化，否则选择器不会重新计算。它们也是可组合的，并且可以作为其他选择器的输入。参见 [`https://github.com/reduxjs/reselect`](https://github.com/reduxjs/reselect)。

#### Validate.js

验证是任何应用程序的一部分。`Validate.js` 通过提供一种声明式的方式来验证 JavaScript 对象，从而服务于这个目的。使用 `Validate.js`，验证约束可以在 JSON 中声明，并在客户端和服务器之间共享。参见 [`https://validatejs.org/`](https://validatejs.org/)。



### React-native-device-info

这是一个简洁的库，顾名思义，它为 iOS 和 Android 平台的 `React Native` 提供设备信息。它拥有一系列丰富的 API，可深入提供应用运行所在设备的详细信息。参见 [`github.com/rebeccahughes/react-native-device-info`](https://github.com/rebeccahughes/react-native-device-info)。

## 获取帮助的途径

本节提供一些关于如何在 React Native 社区中获取帮助的建议。

### React Native 仓库

React Native 仓库由 Facebook 的全职 React Native 核心团队维护，但同时也有一个庞大的社区在不断贡献，以保持该框架的稳定性。如果你在框架中发现任何问题，都可以在 GitHub 仓库中提交 issue，并且在那里也可以找到以往问题的解决方案。参见 [`github.com/facebook/react-native/issues`](https://github.com/facebook/react-native/issues)。要报告框架中的 bug，你可以使用 [`github.com/facebook/react-native/issues/new?template=bug_report.md`](https://github.com/facebook/react-native/issues/new?template=bug_report.md) 提供的 bug 报告模板。

### Stack Overflow

Stack Overflow 是一个 React Native 社区成员互相帮助的地方。你可以在这里快速提问并得到解答。同时，在你迈向 React Native（或任何其他技术）专家的旅程中，你也可以帮助其他开发者。通过回答各种问题，你在 Stack Overflow 上的积分会提高，这也是激励人们帮助他人的一种方式。许多开发者甚至以他们的 Stack Overflow 统计数据为荣。请参阅 [`stackoverflow.com/questions/tagged/react-native?sort=frequent`](https://stackoverflow.com/questions/tagged/react-native?sort=frequent) 以查看现有的 React Native 问题列表。要提出带有 React Native 标签的问题，请访问 [`stackoverflow.com/questions/ask?tags=react-native`](https://stackoverflow.com/questions/ask?tags=react-native)。

### 关注 React Native 的最新动态

你还应通过 [`github.com/facebook/react-native-website`](https://github.com/facebook/react-native-website) 上的官方文档，随时了解 React Native 的最新动态。React Native 的官方博客维护在 [`facebook.github.io/react-native/blog/`](https://facebook.github.io/react-native/blog/)，它会让你随时了解新消息。你也可以关注 React Native 的官方 Twitter 账号，该账号会同步更新 React Native 和 Reactjs 的信息。参见 [`twitter.com/reactjs`](https://twitter.com/reactjs)。

### React Native 社区

有时，如果在 GitHub issues 或 Stack Overflow 上未能快速得到答案，最好能立即与更广泛的社区取得联系。为此，你可以加入 React Discord 频道，与同行开发者交流。顺便说一句，你不一定非得有问题才去；你随时可以分享你的发现，或许还有你的下一个开源 React Native 项目。这是一个获得关注的好方法。参见 [`discordapp.com/invite/0ZcbPKXt5bZjGY5n`](https://discordapp.com/invite/0ZcbPKXt5bZjGY5n)。

与 React Native 开发者社区互动的另一种方式是加入各种在线群组和论坛。以下是一些推荐加入的社区：

- **React Native Spectrum：** [`spectrum.chat/react-native`](https://spectrum.chat/react-native)
- **React Native Facebook 群组：** [`www.facebook.com/groups/react.native.community`](https://www.facebook.com/groups/react.native.community)
- **Expo 论坛：** [`forums.expo.io/`](https://forums.expo.io/)

## 知识拓展

除了官方的 React Native 博客，社区成员在其他博客上发布的一些精彩文章也能进一步提升你的知识水平。这里推荐两篇：



### React Native 资源与社区

- *DevTo 社区：* [`https://dev.to/t/reactnative`](https://dev.to/t/reactnative)
- *Medium 上的 React Native：* [`https://medium.com/tag/react-native`](https://medium.com/tag/react-native)

### 讨论与提案

React Native 虽然非常强大，但仍然是一个年轻的框架，其核心团队一直在寻找优秀的提案、改进和讨论。请参与这项解决问题的努力，并为这个蓬勃发展的社区做出贡献。您可以通过关注 [`https://github.com/react-native-community/discussions-and-proposals`](https://github.com/react-native-community/discussions-and-proposals) 上的官方渠道来实现这一点。

## 总结

现在我们已经到达了本书的结尾，也是最后一个总结。在本章中，我们提供了关于各种 React Native 库的信息，这些库可以加快我们的开发时间，并让我们能够访问 React Native 社区长期以来构建的巨大特性宝库。您还学习了如何通过从正确的来源获取信息来了解这个快速发展的框架的最新动态。虽然在本书的学习过程中您已经学到了很多，但要想真正掌握这个主题，您必须不断练习和创建应用程序。没有什么比在真实场景中自学更能成为技术专家的方法了。您可以通过创建一个尚不存在的模块，或者为现有的开源 React Native 仓库做出贡献，来回馈开发者社区。我们和您一样对 React Native 感到兴奋，并期待看到您的工作在移动开发和 React Native 世界中留下印记。

