# 3. 使用 Flux 与 Redux 以不同方式解决问题

*简单是可靠的前提。*

——迪杰斯特拉

Flux 是由 Facebook 引入的一种应用程序架构，用于构建客户端应用程序。它通过使用单向数据流补充了 React 的可组合视图组件范式。它更像是一种模式而非框架，人们可以立即开始使用 Flux 而无需过多的代码负担。Redux 是一个适用于 JavaScript 应用程序的可预测状态容器，这意味着它帮助我们编写在不同环境（客户端、服务器或本机）中行为一致的应用程序。它也使您的应用程序易于调试和测试。

在我们深入探讨其细节之前，了解一种最流行且常用的 MVC 模式很重要。然后我们可以了解我们使用 MVC 时面临的挑战，以及 Flux 和 Redux 如何解决这些挑战。

本章涵盖以下主题：

- MVC 模式

- MVC 问题

- Flux

- Flux 深入探讨

- Redux

- Redux 核心概念

- 将 Redux 与 React Native 结合使用

- 使用 Redux 的好处

## MVC 模式

从历史上看，MVC 模式将代码分为三个不同的部分：模型、视图和控制器。此模式的主要目的是将信息的表示与用户交互隔离开来。让我们分别描述每一部分。

- **模型：** 此元素管理应用程序的行为和数据。

- **视图：** 这是模型在 UI 中的表示层。

- **控制器：** 此元素接收用户输入并对模型进行必要的操作，从而导致视图层得到更新。

### MVC 堪称传奇，是一种非常出色的代码组织方式。

不过，当源码开始膨胀、变得复杂时，情况就会变得有些棘手。尽管 MVC 是一种非常流行的应用设计模式，但它自身也存在一系列问题。图 3-1 展示了 MVC 的工作原理。

![../images/346704_2_En_3_Chapter/346704_2_En_3_Fig1_HTML.jpg](img/346704_2_En_3_Fig1_HTML.jpg)

图 3-1

简单的 MVC 模式

图 3-1 展示了 MVC 最简单的实现方式，这种模式在小型应用中运行良好。但随着应用的成长，对新功能的需求也会增加，就需要有空间容纳更多的模型和视图。接下来，我们看看当模型和视图在实际应用中增加时会发生什么（图 3-2）。

![../images/346704_2_En_3_Chapter/346704_2_En_3_Fig2_HTML.jpg](img/346704_2_En_3_Fig2_HTML.jpg)

图 3-2

大型应用的 MVC 模式

哇！这简直是箭头的爆炸。欢迎来到真实世界，这里有许多模型和视图相互交互。一个控制器触发另一个模型，如此循环往复，就像意大利面条一样杂乱无章，最终常常陷入死循环。最糟糕的是，在这种情况下调试代码极其困难，最终导致系统变得脆弱。嗯，Facebook 也曾面临过这个模式带来的类似问题，并通过一种名为 Flux 的新模式解决了它。

Flux 摒弃了 MVC，转而采用单向数据流。Flux 运行良好，因为单向数据流使得应用在成长和变得复杂时，易于理解和修改。之前我们发现，双向数据绑定会导致级联更新，即一个数据模型的变化会导致另一个数据模型的更新，这使得预测单个用户交互会产生什么变化变得非常困难。

Flux 应用包含三个主要部分：调度器、存储和视图（这里我们使用 React 组件）。不应将它们与 MVC 模式中的模型、视图和控制器相提并论（图 3-3）。

![../images/346704_2_En_3_Chapter/346704_2_En_3_Fig3_HTML.png](img/346704_2_En_3_Fig3_HTML.png)

图 3-3

React 应用数据流

尽管 Flux 应用中确实存在控制器，但它们是控制器视图，即位于层次结构顶层的视图，负责从存储中检索数据并将其转发给子级。

如果我们审视 Flux 架构，最重要的部分是调度器。它是一个单例，负责引导数据流并确保更新不会级联（图 3-4）。

![../images/346704_2_En_3_Chapter/346704_2_En_3_Fig4_HTML.jpg](img/346704_2_En_3_Fig4_HTML.jpg)

图 3-4

Flux 数据流

随着应用的成长，调度器最终会变得更加关键，因为它负责通过按特定顺序调用已注册的回调来管理存储之间的依赖关系。当用户与 React 视图交互时，该视图通过调度器发送一个动作（通常表示为一个带有一些字段的 JavaScript 对象），调度器会通知持有应用数据和业务逻辑的各种存储。当存储状态改变时，它们会通知视图有内容更新了。这与 React 的声明式模型配合得尤其好，该模型允许存储发送更新，而无需指定如何在状态之间转换视图。

以下是使用 Flux 的一些主要优点：

*   提高数据一致性。

*   更容易定位 Bug。

*   可以进行更有意义的单元测试。因为模块的所有状态都在同一个地方，我们可以独立地测试一个模块。

*   包含可预测的代码。

有了可预测的代码，好事自然会随之而来，如图 3-5 所示。

![../images/346704_2_En_3_Chapter/346704_2_En_3_Fig5_HTML.jpg](img/346704_2_En_3_Fig5_HTML.jpg)

图 3-5

可预测的代码

## Flux 的成功

Facebook 最受欢迎的功能之一是其聊天功能。然而，它存在着大量 Bug，并且用户负面反馈率很高。Facebook 实现的新聊天系统使用了 Flux 模式，提供了无缝的体验。你可以在 Facebook 的一个 React 示例中查看聊天代码示例，地址是 [`https://github.com/facebook/flux/tree/master/examples`](https://github.com/facebook/flux/tree/master/examples)。

## 深入探索 Flux

既然我们已经知道了 Flux 是什么，接下来让我们深入探讨并理解诸如调度器、存储和动作这些概念。

### 调度器

调度器是管理 Flux 应用中所有数据流的中央枢纽。它本质上是存储中回调的注册表，本身没有真正的智能；实际上，它是一个用于将动作分发到各个存储的简单机制。每个存储都会注册自己并提供一个回调。当动作创建者向调度器提供一个新动作时，应用中的所有存储都会通过注册表中的回调接收到该动作。调度器还像一个交通控制器。即使在数据层仍在处理时收到一个动作，它也能确保运行该动作。有了调度器，你就知道你的动作从何开始，以及对数据层做了哪些更改。其间会产生级联效应。你确实可以完全掌控你的系统。

### 调度器的必要性 [`dispatch()` 和 `waitFor()`]

随着应用的成长，不同存储之间的依赖关系也会增加。例如，想象一种情况：存储 A 需要存储 B 先更新自身，这样它自己才知道如何更新。我们需要调度器能够为存储 B 调用回调，并在继续处理存储 A 之前完成该回调。为了断言这种依赖关系，存储需要与调度器通信，以首先完成更新存储 B 的动作。调度器通过 `waitFor()` 方法提供了此功能。`dispatch()` 方法提供了一种简单的同步迭代，依次调用回调。当在一个回调中遇到 `waitFor()` 时，该回调的执行会暂停，并且 `waitFor()` 为我们提供了一个在依赖项上的新迭代周期。在整个依赖项集合都完成后，原始回调才会继续执行。

此外，`waitFor()` 方法可以在同一个存储的回调中，针对不同的动作以不同的方式使用。在一种情况下，存储 A 可能需要等待存储 B。而在另一种情况下，它可能需要等待存储 C。在特定于某个动作的代码块内部使用 `waitFor()`，使我们能够对这些依赖关系进行细粒度的控制。

然而，如果存在循环依赖，问题就会出现；也就是说，如果存储 A 需要等待存储 B，而存储 B 又需要等待存储 A。这可能会导致无限循环。Flux 仓库中当前提供的调度器通过抛出一个信息性错误来提醒开发者此问题已经发生，从而对此进行了防范。然后，开发者可以创建第三个存储来解决循环依赖问题。

### 存储

存储包含应用状态与逻辑。其角色类似于传统 MVC 中的模型，但管理的是多个对象的状态——它们不像 ORM（对象关系映射）模型那样代表单一数据记录。存储不仅管理一组 ORM 风格的对象，更重要的是管理应用中特定领域的应用状态。

如前所述，存储会向调度器注册自己，并提供回调函数。该回调接收动作作为参数。在存储注册的回调内部，通过基于动作 `type` 的 `switch` 语句来解析动作，并为存储内部方法提供适当的钩子。这使得动作能够通过调度器更新存储的状态。存储更新后，会广播声明状态已更改的事件，视图便可查询新状态并自行更新。

#### 动作

当新数据进入系统时（无论是用户与应用交互还是通过 Web API 调用），这些数据会被封装成一个动作——一个包含新数据字段和特定动作类型的对象字面量。我们通常会创建一组名为动作创建器的辅助方法库，这些方法不仅创建动作对象，还会将动作传递给调度器。

不同动作通过`type`属性进行标识。当所有存储接收到动作时，通常会使用该属性来决定是否以及如何响应。在 Flux 应用中，存储和视图都自行控制；外部对象不会对它们施加作用。动作通过存储定义并注册的回调流入存储，而非通过 setter 方法。

让存储自行更新消除了 MVC 应用中常见的许多纠缠问题——在 MVC 中，模型之间的级联更新可能导致不稳定状态，并使精确测试变得非常困难。Flux 应用中的对象高度解耦，严格遵循迪米特法则——即系统中每个对象应尽可能少地了解其他对象。这使得软件更易于维护、适应、测试，也更方便新工程团队成员理解。

## Redux

在了解 Flux 之后，我们接下来讨论另一种模式——Redux。Redux 可视为 Flux 架构的前身，同时也受到函数式编程语言 Elm 的启发。Redux 由 Dan Abramov 于 2015 年年中创建。当时 React 世界正经历重大变革，新事物层出不穷。但没有人能想到，一个仅有 2KB 的小型库会在我们与 React 应用交互和创建方式的层面引发如此剧变。

Redux 建立在函数式编程概念之上。函数式编程的设计使我们能够编写更易于测试、调试和维护的清晰模块化代码。在函数式编程中，代码以作用域和逻辑相互隔离的小函数形式呈现，从而提高了可重用性。由于小段代码天然独立，几乎不存在耦合，这些微小函数可作为应用中的模块使用。在函数式 JavaScript 中，你会频繁看到纯函数、匿名函数和高阶函数。Redux 大量使用了纯函数，因此深入理解这一概念至关重要。

纯函数基于传入的参数返回值。它们不会修改或变更现有对象，而是返回新对象。这些函数不依赖于被调用时的状态，对于任何给定的参数，只会返回唯一且相同的结果。正因如此，它们非常可预测。由于纯函数不修改任何值，因此没有任何可观察的副作用。Redux 使用了称为 reducer 的纯函数。我们将在下一节详细学习 reducer 及其他 Redux 代码概念。

### Redux 核心概念

Redux 有三个核心支柱：动作、存储和 reducer（图 3-6）。这些术语听起来可能复杂，但实际上非常简单。

![../images/346704_2_En_3_Chapter/346704_2_En_3_Fig6_HTML.png](img/346704_2_En_3_Fig6_HTML.png)

图 3-6 Redux 数据流

#### 动作

动作是从应用（用户交互、API 调用、表单提交等）向存储发送数据的事件。存储始终通过动作获取信息。内部动作是简单的 JavaScript 对象，包含`type`属性（通常为常量），描述动作类型以及发送到存储的信息负载。要将它们发送到存储，我们使用`store.dispatch()`。

顾名思义，动作创建器是创建动作的函数。很容易混淆`动作`和`动作创建器`这两个术语，请尽量使用正确的术语。要在应用中任何位置调用这些动作创建器函数，我们使用`dispatch`。如前所述，`dispatch()`函数可以直接从存储中通过`store.dispatch()`访问，但更常见的是通过辅助工具（如 react-redux 的`connect()`方法）来访问。你可以使用`bindActionCreators()`将多个动作创建器自动绑定到`dispatch()`函数。

> **注意：** 动作创建器也可以是异步的，并具有副作用。这是一个高级主题，目前无需深入探讨。

#### Reducer

Reducer 指定应用状态如何响应发送到存储的动作而发生变化。请记住，动作仅描述发生了什么，但不涉及应用状态的任何变化。理解 reducer 的工作原理在使用 Redux 的应用中至关重要，因为它们负责大部分工作。我们通过一个简单示例来说明。

```javascript
function appAuth(state, action) {
  return Object.assign({}, state, {
    authType: action.payload
  });
}
```

这是一个非常简单的 reducer，它接收当前状态（`state`）和一个动作（`action`）作为参数，然后返回下一个状态。在复杂应用中，我们将使用 Redux 提供的`combineReducers()`工具。它将应用的所有 reducer 合并成一个单一的 index reducer。每个 reducer 负责应用状态的自己部分，并且每个 reducer 的`state`参数都不同。`combineReducers()`工具使文件结构更易于维护。

#### Store

到目前为止，我们已经了解了 actions 代表发生了什么，而 reducers 根据这些 actions 更新状态。`store`是将它们整合在一起的对象。`store`保存应用状态，并提供了一些辅助方法来访问状态、分发 actions 和注册监听器。整个状态由一个单一的`store`表示。任何 action 都会通过 reducers 返回一个新的状态。以下是几个辅助方法：

*   `getState()`: 允许访问状态。
*   `dispatch(action)`: 允许更新状态。
*   `subscribe(listener)`: 注册监听器。
*   `replaceReducer(nextReducer)`: 替换 store 当前用于计算状态的 reducer。

### Redux 与 React Native

为了理解 Redux 如何与 React Native 协同工作，让我们在 React Native 中创建一个简单的 Todo 应用，包括了解 Redux 如何简化我们的工作。开始之前，请使用本章提供的源代码。在项目目录内，运行`yarn install`来安装两个新的包。

```bash
redux
react-redux
```

Redux 模块是必需的，这样你才能在应用中使用 Redux。安装这两个包后，`react-redux`将帮助你连接 React Native 应用和 Redux。图 3-7 显示了我们的应用文件夹结构。

![../images/346704_2_En_3_Chapter/346704_2_En_3_Fig7_HTML.jpg](img/346704_2_En_3_Fig7_HTML.jpg)

*图 3-7 项目文件夹结构列表*

你必须创建所有这些文件夹：`components`、`containers`、`reducers`、`store`，以及一个`TodoApp.js`文件。在这些文件夹中，我们将有更多的 JavaScript 文件位于我们的 actions、stores、reducers 和 components 中。这样，我们的代码保持模块化，逻辑保持隔离。在这里，Redux 部分在 action、reducer 和 store 文件夹下管理，但我们需要使用它们的 components。

因此，我们在这里有两个文件夹：`components`，包含纯粹的 dumb 组件，这些是应用的展示组件，不知道应用中是否存在 Redux。第二，我们有与 Redux 交互的 smart 组件，它们位于`containers`文件夹中。

首先，让我们创建一个 store。在`store`文件夹内创建一个`index.js`文件，并粘贴以下代码：

```jsx
import { createStore } from 'redux'
import rootReducer from '../reducers'
export default store = createStore(rootReducer)
```

在这里，我们从`redux`导入了`createStore`。这里我们使用`rootReducer`合并了所有 reducers，并导出它。稍后你将看到我们如何创建了两个计划与 store 一起使用的 reducers，通过`rootReducer`。

接下来，通过在`App.js`中添加以下代码，将此 store 导入到应用中：

```jsx
import store from './src/store'
import { Provider } from 'react-redux'
export default class App extends React.Component {
render() {
return (

);
}
}
```

在这里，我们导入了 store，并且使用了来自`react-redux`的`Provider`。一旦我们将`Provider`和 store 传入其中，它就可以在`TodoApp`中的任意层级被访问。很好！这样我们的 store 就设置好了。

虽然我们的 store 已经设置好，但我们还需要一些 UI 组件。如果你查看`containers`文件夹，我们会看到一个`addTodo`组件，它是一个简单的`TextInput`，将用于创建一个新的`todo`。因此，在这个文本输入字段上将会有某个 action 触发它来创建一个新的`todo`。

在我们创建 action 和 reducer 之前，我们必须思考这个应用中可能有哪些状态。根据我们的设计，应该有两个状态：一个用于 `Todo`，一个用于可见性。因此，在 `reducers` 文件夹中，你会找到两个文件：一个用于 `todo` reducer，另一个用于 `visibilityFilter` reducer。

```jsx
const visibilityFilter = (state = "SHOW_ALL", action) => {
return state
}
```

这里，可见性过滤器 reducer 接收状态 `SHOW_ALL`，并根据 action 给出预期结果并返回状态。在这种情况下，它负责显示所有 `todo` 记录。接下来，让我们看看 `todo` reducer：

```jsx
const todos = (state = [], action) => {
switch (action.type) {
case 'ADD_TODO':
return [
...state, {
id: action.id,
text: action.text,
completed: false
}
]
case 'TOGGLE_TODO':
return state.map(todo =>
(todo.id === action.id)
? { ...todo, completed: !todo.completed } :
todo)
default:
return state
}
}
export default todos
```

这里我们有两个 actions——`ADD_TODO` 和 `TOGGLE_TODO`——它们分别负责在列表中添加新记录和通过各自的 actions 标记记录完成。我们能够通过 `action.type` 确定 actions 的类型。

此时，两个 reducer 是独立的，所以我们需要一种方法来合并它们，你可以在 `reducers` 文件夹中的第三个文件 `index.js` 中找到。让我们看看 `reducers/index.js` 内部的代码：

```jsx
import { combineReducers } from 'redux'
import todos from './todos'
import visibilityFilter from './visibilityFilter'
export default combineReducers({
todos,
visibilityFilter
})
```

这里我们使用了来自 `redux` 的 `combineReducers`。这有助于保持逻辑部分分离，但以一种只拥有一个 reducer 的方式使用它。

### 与组件协同工作

现在我们已经了解了 reducers，让我们看看到目前为止这些如何与我们的组件协同工作。打开 `containers/AddTodo.js` 文件。

```jsx
import { connect } from 'react-redux '
import { addTodo } from '../actions'
class AddTodo extends Component {
state = {
text:  ' '
}
addTodo = (text) => {
// redux store
this.props.dispatch(addTodo(text))
this.setState({ text: '' })
}
render() {
return (

this.setState({ text })}
value={this.state.text}
placeholder="E.g. Create New Video"
style={{ borderWidth: 1, borderColor: '#f2f2e1', backgroundColor: '#eaeaea', height: 50, flex: 1, padding: 5 }}
/>
 this.addTodo(this.state.text)}>

);
}
}
export default connect()(AddTodo);
```

首先，我们必须设置初始本地状态：

```jsx
state = {
text: ''
}
```

这只是一个空字符串，用于保持文本输入为空。

接下来，当用户输入时，我们必须从文本输入更新文本。这是通过 `onChangeText` 完成的，其中状态被更新为用户输入的文本。

```jsx
onChangeText={(text) => this.setState({ text })}
value={this.state.text}
```

一旦用户提交了 `todo`，它必须更新到我们的 store。为此，我们使用来自 `react-redux` 的辅助方法 `connect`。

```jsx
import { connect } from 'react-redux'
```

此外，`connect` 辅助方法应传入将要连接到 Redux store 的组件。在这种情况下，使用 `AddTodo`：

```jsx
export default connect()(AddTodo);
```

我们还需要导入我们计划使用的 action；在这种情况下，它是 `addTodo`：

```jsx
import { addTodo } from '../actions'
```

好的，作为高级文档工程师，我已根据您提供的规则和示例，对给定的文本进行了翻译。

太好了！现在我们已经将 store 连接到了组件，让我们在 `onPress` 事件中触发它，以便将 `todo` 添加到列表中：

```jsx
 this.addTodo(this.state.text)}>
```

因为这个组件已连接到 Redux store，我们可以将 action 分发到相应的 store：

```jsx
addTodo = (text) => {
this.props.dispatch(addTodo(text))
this.setState({ text: '' })
}
```

这会更新 `todo` 列表，并将文本输入状态重置为空字符串，以便稍后添加新值。为了显示数据，我们使用一个哑组件，其唯一目的是显示待办事项列表。这个组件与 Redux 无关。你可以在 `component/TodoList.js` 中找到这个哑组件。

最后，当我们运行应用程序时，会在模拟器中看到如图 3-8 所示的结果。

![../images/346704_2_En_4_Chapter/346704_2_En_4_Fig1_HTML.jpg](img/346704_2_En_4_Fig1_HTML.jpg)

**图 3-8** 在 iPhone 上显示待办事项列表

如你所见，在应用程序中使用 Redux 需要一些工作，并且像任何新技术或新模式一样，开发者们总是会问这个问题：**为什么我要一开始就使用它？**

使用 Redux 来理解和实现某些内容可能有点复杂，但一旦你理解了基本原理，它会带来许多好处，包括：

*   **可预期的结果：** 使用 Redux，我们不会对单一数据源的位置感到困惑；它始终是 store。

*   **代码的可维护性和组织性：** 有了严格的结构和可预测的结果，维护代码变得更加容易。Redux 对代码的组织方式也有特定要求，这在应用程序变得庞大时，对维护源代码至关重要。

*   **工具：** 借助开发者工具，开发者可以实时跟踪应用程序中发生的事情。

*   **社区：** Redux 并非刚刚出现；它确实已经经受住了时间的考验。其社区蓬勃发展，你可以轻松获得对该库的支持和定期更新。

*   **易于测试：** Redux 的函数在设计上是小型、纯粹且隔离的，这使它们成为编写测试的绝佳候选。Redux 应用程序自然而然地使测试变得容易。

## 总结

在本章中，你了解了 Flux 模式、它有何不同之处，以及它如何以不同于传统 MVC 模式的方式解决一个基本问题。我们还更仔细地研究了 Flux 的核心概念。接下来，你了解了 Flux 的继任者 Redux，它的核心概念、优势，以及如何将其用于 React Native 应用程序，这些内容将在实际应用程序和后续章节中发挥作用。第 4 章将介绍如何在 React Native 应用中创建 UI 和导航。最后，你将学习如何在视图中使用动画。

## 4. 画布、画笔与上色：使用用户界面

*A user interface is the process of shifting from chaotic complexity to elegant simplicity.*

—Akshat Paul

第 3 章介绍了如何使用 Flux 和 Redux 进行 React Native 状态管理，并且你创建了第一个 React Native 应用程序。现在你已有了项目骨架，让我们用惊艳的 UI 来填充它。本章涵盖以下主题：

*   React Navigation

*   Flexbox

*   `TouchableHighlight`

*   `ListView`

*   `ScrollView`

*   动画

任何有经验的软件从业者都会同意：一个应用的成功取决于它不仅要运行无瑕，而且外观要出色。因此，出色的 UI 对应用的成功至关重要。布局系统是一个需要掌握的基本概念，才能创建出色的应用程序。让我们从理解如何在 iOS 和 Android 应用中使用 React Native 进行导航开始。

## React Navigation

`React Navigation` 是用于在 React Native 应用程序中处理路由的最流行的 JavaScript 库之一。iOS 和 Android 有不同处理导航的方式，而 `react-navigation` 则同时处理了两个平台。

首先，我们需要安装 `react-navigation` npm 模块。让我们基于第 2 章创建的 HouseShare 应用程序进行构建：

```
yarn add react-navigation
```

让我们创建一个将通过 `react-navigation` 渲染的屏幕。我们将在根目录中创建一个名为 `screens` 的新文件夹，并在该文件夹中创建一个 `HomeScreen.js` 文件。在 `HomeScreen.js` 中添加以下代码：

```javascript
import React from 'react';
import { StyleSheet, Text, View, Button } from 'react-native';
export default class HomeScreen extends React.Component {
render() {
return (

Home Screen

);
}
}
const styles = StyleSheet.create({
home: {
flex: 1,
alignItems: 'center',
justifyContent: 'center',
},
});
```

我们刚刚创建了一个 `HomeScreen` React 组件，它显示居中排列的文本。由于此组件是从 `App.js` 导出的，而 `App.js` 是应用程序的入口点并且所有其他组件都是从它派生的，因此我们需要更新 `App.js` 以包含 Navigation。让我们在 `App.js` 中导入 `HomeScreen` 组件并更新以下代码：

```javascript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';
import { createStackNavigator } from 'react-navigation';
import HomeScreen from './screens/HomeScreen';
const AppNavigator = createStackNavigator({
Home: {
screen: HomeScreen
},
});
export default class App extends React.Component {
render() {
return ;
}
}
```

现在在模拟器中运行应用程序：

```bash
$ yarn start
```

图 `4-1` 展示了一个使用 `react-navigation` 渲染的 `HomeScreen`。我们使用了 `createStackNavigator`，它返回一个 React 组件。

![../images/346704_2_En_4_Chapter/346704_2_En_4_Fig1_HTML.jpg](img/346704_2_En_4_Fig1_HTML.jpg)

**图 `4-1`** 已加载的 HomeScreen React 组件

`createStackNavigator` 接收一个路由配置对象，由于它返回一个 React 组件，我们可以在 `App` 组件中使用它。它为你的应用提供了一种在组件之间进行转换并管理导航历史、手势和动画的方式，这些在 Android 和 iOS 中都是原生提供的。目前，我们只使用了 `HomeScreen` 组件。让我们再添加一个屏幕，并使用 `react-navigation` 路由到这个新屏幕。

让我们在 `screens` 文件夹中创建 `AboutScreen.js` 组件，并添加以下代码：

```javascript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';
export default AboutScreen = () => {
return (

About Screen

);
}
const styles = StyleSheet.create({
about: {
flex: 1,
alignItems: 'center',
justifyContent: 'center',
},
});
```

这里我们创建了一个无状态的 React 组件，它显示居中排列的文本。现在我们更新 `StackNavigator` 将此屏幕添加到堆栈中。打开 `App.js` 并添加此路由：

```javascript
const AppNavigator = createStackNavigator({
Home: {
screen: HomeScreen
},
About: {
screen: AboutScreen
}},
{
initialRouteName: 'Home',
}
);
export default class App extends React.Component {
render() {
return ;
}
}
```

我们还定义了一个 `initialRouteName`，它将作为应用程序的第一个屏幕打开。现在让我们为 `HomeScreen` 添加一个按钮。这个按钮的目的是在点击时导航到 `AboutScreen`。我们将通过使用 `react-navigation` 属性 `this.props.navigation.navigate('TargetRoute')` 来实现，该属性会自动注入到你的组件中。让我们用以下代码更新 `HomeScreen.js`：

```javascript
import React from 'react';
import { StyleSheet, Text, View, Button } from 'react-native';
export default class HomeScreen extends React.Component {
static navigationOptions = {
title: 'Welcome',
};
render() {
const { navigate } = this.props.navigation;
return (

Home Screen

```jsx
navigate('About')
}
/>
);
}
);
}
const styles = StyleSheet.create({
home: {
flex: 1,
alignItems: 'center',
justifyContent: 'center',
},
});
```

接下来在模拟器中测试我们的应用：

```bash
$ yarn start
```

图 `4-2` 展示了两个屏幕以及用户如何在它们之间导航。

![../images/346704_2_En_4_Chapter/346704_2_En_4_Fig2_HTML.jpg](img/346704_2_En_4_Fig2_HTML.jpg)

**图 `4-2`** 使用 React Navigation 进行导航

我们使用了 `createStackNavigator`，它创建了一个屏幕堆栈，可以通过顶部的返回按钮进行导航。它管理一个屏幕堆栈，为分层内容提供逐层深入界面。

接下来自定义标题栏。你既可以在全局级别进行设置，也可以在屏幕级别进行设置。我们先从全局级别开始。用以下内容更新 `App.js`：

```jsx
}
}
}
);
```

运行应用。图 `4-3` 展示了所有屏幕更新后的标题栏样式，但你也可以通过在组件中添加静态变量来覆盖特定屏幕的样式。

![../images/346704_2_En_4_Chapter/346704_2_En_4_Fig3_HTML.jpg](img/346704_2_En_4_Fig3_HTML.jpg)

**图 `4-3`** 标题栏样式已更新

## `NavigatorIOS`

如果你的应用仅面向 iOS，也可以使用 `NavigatorIOS`。它封装了 UIKit 导航功能，并允许你为应用添加返回滑动特性。`NavigatorIOS` 管理一个视图控制器堆栈，为分层内容提供逐层深入界面。现在我们已经了解了 `NavigatorIOS` 的功能，接下来在项目中实现它。

**注意：** `NavigatorIOS` 有助于处理最基本的 iOS 路由。路由是一个对象，它描述了导航器中的每个视图。

```jsx
We have done a little bit of styling in this section, which might be something new for you if you come from a grid-layout background. React Native uses Flexbox for styling, which is discussed in detail next.
```

## Flexbox

在创建前面示例的布局时，你肯定已经注意到了样式中的 `flex` 属性。这是因为 React Native 应用使用了 Flexbox 布局模型。

React Native Flexbox 布局模型的灵感源于 CSS3 中的 CSS Flex Box 布局。React Native 团队专门为 iOS 重写了这一功能。Flexbox 的核心思想是能够创建布局，而无需担心不同的屏幕尺寸或设备方向。Flex 容器会扩展项目以填充可用空间，或者收缩项目以防止溢出。我们来学习一些 Flexbox 基础知识，以加快布局开发速度。首先，更新 `HomeScreen.js` 中的视图：

```jsx
// Houseshare/screens/HomeScreen.js
export default class HomeScreen extends React.Component {
static navigationOptions = {
title: 'House Share',
};
render() {
const { navigate } = this.props.navigation;
return (

);
}
}
```

我们创建了一个包含样式容器的主视图，以及两个分别包含样式 `topBox` 和 `bottomBox` 的子视图。现在，让我们创建样式：

```jsx
var styles = StyleSheet.create({
container: {
flex: 1,
flexDirection: 'column'
},
topBox: {
flex: 2,
backgroundColor: '#CCE5FF'
},
bottomBox: {
flex: 1,
backgroundColor: '#FFFFCC'
}
});
```

返回模拟器，使用 `Command + R` 刷新视图。现在旋转模拟器，你会看到这些彩色方块的大小会自动调整。图 4-4 展示了竖屏模式下的模拟器。

![`img/346704_2_En_4_Fig4_HTML.jpg`](img/346704_2_En_4_Fig4_HTML.jpg)

`图 4-4` 竖屏模式下的屏幕

将模拟器切换到横屏模式（见图 4-5）。使用 `Command + 右/左箭头键（⌘ + Left Arrow）` 即可轻松完成。你可以看到方块如何调整其大小，以及标题如何调整其宽度以使用所有可用空间。多亏了 Flexbox，一项相当繁琐的任务变得简单了。

![`img/346704_2_En_4_Fig5_HTML.jpg`](img/346704_2_En_4_Fig5_HTML.jpg)

`图 4-5` 横屏模式下的界面

现在，我们来回顾一下 Flex 属性 `Flex-direction` 和 `flex`。

### flexDirection

Flexbox 是一种单向布局概念。`flexDirection` 允许你定义子元素的排布方向。它可以取两个值：`row` 和 `column`。在前面的示例中，我们使用了 `column`。现在改成 `row`：

```
container: {
flex: 1,
flexDirection: 'row'
}
```

回到模拟器，按 `Command + R` 刷新视图（见图 4-6）。

![`img/346704_2_En_4_Fig6_HTML.jpg`](img/346704_2_En_4_Fig6_HTML.jpg)

`图 4-6` 改变盒子的方向

可以看到盒子的方向发生了变化。现在将 `flexDirection` 属性改为 `column`（见图 4-7）。

![`img/346704_2_En_4_Fig7_HTML.jpg`](img/346704_2_En_4_Fig7_HTML.jpg)

`图 4-7` 将属性改为 `column`

### Flex

你一定在样式表中见过 `flex` 值；它可以取整数或小数，表示盒子的相对大小：

```
container: {
flex: 1,
flexDirection: 'column'
},
topBox: {
flex: 2,
backgroundColor: '#CCE5FF',
},
bottomBox: {
flex: 1,
backgroundColor: '#FFFFCC'
}
```

我们的视图表明：

`flex` 定义了盒子的尺寸百分比。可以看到容器内有两个视图：`topBox` 和 `bottomBox`，它们的 `flex` 值分别为 `2` 和 `1`（见图 4-8）。

![`img/346704_2_En_4_Fig8_HTML.jpg`](img/346704_2_En_4_Fig8_HTML.jpg)

`图 4-8` 比例为 2:1 的容器

现在，更新视图，在 `container` 视图中添加一个 `topBox` 视图：

刷新视图。容器现在包含三个视图：`topBox`、`bottomBox`，以及另一个 `topBox`（见图 4-9）。

![`img/346704_2_En_4_Fig9_HTML.jpg`](img/346704_2_En_4_Fig9_HTML.jpg)

`图 4-9` 包含三个视图的容器

这将视图划分为 2:1:2 的比例，因为它们的 `flex` 值之比为 2:1:2。

为了更直观地理解其工作原理，我们修改 `flex` 值，看看屏幕如何变化。将 `topBox` 的 `flex` 值改为 `1`。将 CSS 更新为：

```
container: {
flex: 1,
flexDirection: 'column'
},
topBox: {
flex: 1,
backgroundColor: '#CCE5FF',
},
bottomBox: {
flex: 1,
backgroundColor: '#FFFFCC'
}
```

刷新视图即可看到变化，如图 4-10 所示。

![`img/346704_2_En_4_Fig10_HTML.jpg`](img/346704_2_En_4_Fig10_HTML.jpg)

`图 4-10` 比例为 1:1:1 的视图

可以看到，现在的屏幕被划分为 1:1:1 的比例，因为各视图的 `flex` 值之比为 1:1:1。使用 Flexbox，可以轻松创建能根据屏幕尺寸和方向自动调整大小的布局。这里只是对 Flexbox 的简单介绍；我们会在本书后续章节中根据需求讲解更多属性。你也可以在 [`https://facebook.github.io/react-native/docs/flexbox.html`](https://facebook.github.io/react-native/docs/flexbox.html) 找到更多选项。

## 图片

React Native 内置了一个 `Image` 组件，可以帮助我们显示图片，包括网络图片、临时本地图片，以及来自本地磁盘（如相机胶卷）的图片。首先，我们来显示本地图片。

从 `assets` 文件夹复制一张主页图片，并更新 `HomeScreen.js`：

```jsx
import React from 'react';
import { StyleSheet, Text, View, Button, Image} from 'react-native';
export default class HomeScreen extends React.Component {
static navigationOptions = {
title: '房屋共享',
};
render() {
const { navigate } = this.props.navigation;
return (
```

```javascript
);
}
}
const styles = StyleSheet.create({
container: {
flex: 1,
flexDirection: 'column'
},
topBox: {
flex: 1,
backgroundColor: '#C0C0C0'
},
bottomBox: {
flex: 2,
backgroundColor: '#fff'
},
homeBanner: {
bottom:0,
flex: 1,
alignSelf: 'stretch',
width: undefined,
height: undefined,
}
});
```

现在运行模拟器。结果如图 4-11 所示。

![../images/346704_2_En_4_Chapter/346704_2_En_4_Fig11_HTML.jpg](img/346704_2_En_4_Fig11_HTML.jpg)

**图 4-11** 添加图片

我们也可以指定任意服务器图片 URL 作为源，`Image` 组件会负责从网络加载它。针对不同的屏幕尺寸，你还可以通过在同一文件夹中使用 `@2x` 和 `@3x` 后缀来提供不同分辨率的图片。本章稍后我们将从服务器加载一张图片。

## TouchableHighlight

触摸是与应用中视图交互的方式之一。`TouchableHighlight` 是 React Native 的一个组件，它帮助我们创建可点击的视图，并在触摸时给出适当的响应。为了通过示例理解 `TouchableHighlight`，我们继续构建应用，添加一个视图来列出住房选项。这需要通过点击展示的房屋图片来完成，点击后将重定向到另一个组件。

让我们添加 `TouchableHighlight` 组件，使我们已添加的图片变为可点击视图。更新视图，移除 `View`，并在 `HomeScreen.js` 中添加 `TouchableHighlight`：

```
navigate('HomeListScreen')}>
```

让我们回顾一下这里的操作；我们为“列出属性”部分的 `TouchableHighlight` 组件添加了一个 `onPress` 属性。每当有人点击“列出属性”图片时，它会调用 `navigate('HomeListScreen')`。

我们还在 `screens` 文件夹中创建了一个 `HomeListScreen.js` 页面：

```
import React from 'react';
import { Text, View} from 'react-native';
export default HomeListScreen = () => {
return (
<View>
<Text>Home List Screen</Text>
</View>
);
}
```

最后，在 `App.js` 中更新此页面：

```
import HomeListScreen from './screens/HomeListScreen';
const AppNavigator = createStackNavigator({
Home: {
screen: HomeScreen
},
About: {
screen: AboutScreen
},
HomeListScreen: {
screen: HomeListScreen
}
},
{
initialRouteName: 'Home',
navigationOptions: {
headerStyle: {
backgroundColor: '#48BBEC',
},
headerTintColor: '#fff',
headerTitleStyle: {
fontWeight: 'bold',
}
}
}
);
```

在模拟器中刷新应用，你将看到图片。当你点击该图片时，将显示图 4-12 所示的新页面。

![../images/346704_2_En_4_Chapter/346704_2_En_4_Fig12_HTML.jpg](img/346704_2_En_4_Fig12_HTML.jpg)

**图 4-12** 使用 `TouchableHighlight` 的可点击视图

现在我们将从服务器加载图片，然后创建一个美观的属性视图。效果将类似图 4-13。

![../images/346704_2_En_4_Chapter/346704_2_En_4_Fig13_HTML.jpg](img/346704_2_En_4_Fig13_HTML.jpg)

**图 4-13** 属性名称和地址

在根文件夹中创建一个 `components` 文件夹，并在 `components` 文件夹内创建 `HouseItem.js`：

```
import React from 'react';
import { StyleSheet, Text, View, Image } from 'react-native';
export default HomeItem = (props) => {
return (
<View style={styles.row}>
<Image style={styles.thumbnail} source={{uri: props.images}} />
<View style={styles.rightBox}>
<Text style={styles.name}>{props.name}</Text>
<Text style={styles.address}>{props.address}</Text>
</View>
</View>
);
}
const styles = StyleSheet.create({
row: {
flex: 1,
flexDirection: 'row',
alignItems: 'center',
backgroundColor: '#F5FCFF',
borderWidth: 1,
borderColor: '#d6d7da',
},
thumbnail: {
width: 53,
height: 81,
},
rightBox: {
flex: 1,
},
name: {
fontSize: 20,
marginBottom: 8,
textAlign: 'center',
},
address: {
textAlign: 'center',
},
});
```

现在打开 `HomeListScreen.js`：

```
HouseShare/screens/HomeScreen.js
import React from 'react';
import { Text, View} from 'react-native';
import HouseItem from '../components/HouseItem';
export default HomeListScreen = () => {
return (
<View>
<HouseItem name={'Mr. Johns Conch house'} address={'12th Street, Neverland'} images={'http://hmp.me/ol5'} />
</View>
);
}
```

让我们在 iOS 模拟器中刷新应用以查看更改（参见图 4-14）。

![../images/346704_2_En_4_Chapter/346704_2_En_4_Fig14_HTML.jpg](img/346704_2_En_4_Fig14_HTML.jpg)

**图 4-14** 带属性名称和地址的缩略图

## ListView

在上一节中，我们填充了一个元素。在本节中，我们将使用 `ListView` 填充一个数据列表。在开始之前，让我们进一步了解在 React Native 中展示 `ListView` 组件的另一种方式。React Native 有两个组件：`FlatList` 和 `SectionList`。`FlatList` 是一个专为填充动态数据的垂直滚动列表而设计的组件。最简步骤是创建一个 `FlatList` 数据源，并用一个类似原生 `TableView` 数据源的数据数组来填充它。`ListView` 看起来与 `TableView` 非常相似，但其实现实际上并未使用 `TableView`。相反，它在后台使用了 `ScrollView`。诸如滑动删除、重新排序等功能无法直接通过 `ListView` 实现。

我们将以房屋地址列表为例，展示移动设备上最常见的数据表示形式。通过我们的 HouseShare 应用，我们将创建一个表格视图，显示属性列表，每个属性左侧都有一个缩略图。其余详细信息应显示在它旁边。

为了在本章中保持简单，我们模拟数据而不是从外部服务拉取（稍后，你将学习如何从外部 API 拉取相同的数据）。使用这些数据，我们将展示属性名称、地址和缩略图。在 `HouseListScreen.js` 中替换以下代码：

# HouseShare/screens/HomeListScreen.js

```javascript
import React from 'react';
import { Text, View, FlatList } from 'react-native';
import HouseItem from '../components/HouseItem';

const MOCK_DATA = [
  { name: 'Mr. Johns Conch house', address: '12th Street, Neverland', images: 'http://hmp.me/ol5' },
  { name: 'Mr. Pauls Mansion', address: '625, Sec-5, Ingsoc', images: 'http://hmp.me/ol6' },
  { name: 'Mr. Nalwayas Villa', address: '11, Heights, Oceania', images: 'http://hmp.me/ol7' },
  { name: 'Mr. Johns Conch house', address: '12th Street, Neverland', images: 'http://hmp.me/ol5' },
  { name: 'Mr. Pauls Mansion', address: '625, Sec-5, Ingsoc', images: 'http://hmp.me/ol6' },
  { name: 'Mr. Nalwayas Villa', address: '11, Heights, Oceania', images: 'http://hmp.me/ol7' },
  { name: 'Mr. Johns Conch house', address: '12th Street, Neverland', images: 'http://hmp.me/ol5' },
  { name: 'Mr. Pauls Mansion', address: '625, Sec-5, Ingsoc', images: 'http://hmp.me/ol6' },
  { name: 'Mr. Nalwayas Villa', address: '11, Heights, Oceania', images: 'http://hmp.me/ol7' }
];

export default HomeListScreen = () => {
  return (
    <View>
      <FlatList
        data={MOCK_DATA}
        renderItem={({item}) => <HouseItem name={item.name} address={item.address} images={item.images} />}
        keyExtractor={(item, index) => index.toString()}
      />
    </View>
  );
}
```

在模拟器中刷新应用以查看更新后的视图，如图 4-15 所示。

![../images/346704_2_En_4_Chapter/346704_2_En_4_Fig15_HTML.jpg](img/346704_2_En_4_Fig15_HTML.jpg)

**图 4-15** 可滚动的地址列表

太好了！现在我们有了一个可以滚动的属性列表。让我们回顾一下实现：

```javascript
import { Text, View, FlatList } from 'react-native';
import HouseItem from '../components/HouseItem';
```

我们再次指定了本节中将使用的所有组件。这里新增了一个组件 `FlatList`。

接下来，我们创建了 `MOCK_DATA`，它是一个包含属性详细信息的哈希数组。

```javascript
var MOCK_DATA = [
  { name: 'Mr. Johns Conch house', address: '12th Street, Neverland', images: {thumbnail: 'http://hmp.me/ol5'} },
  { name: 'Mr. Pauls Mansion', address: '625, Sec-5, Ingsoc', images: {thumbnail: 'http://hmp.me/ol6'} },
  { name: 'Mr. Nalwayas Villa', address: '11, Heights, Oceania', images: {thumbnail: 'http://hmp.me/ol7'} },
  { name: 'Mr. Johns Conch house', address: '12th Street, Neverland', images: {thumbnail: 'http://hmp.me/ol5'} },
  { name: 'Mr. Pauls Mansion', address: '625, Sec-5, Ingsoc', images: {thumbnail: 'http://hmp.me/ol6'} },
  { name: 'Mr. Nalwayas Villa', address: '11, Heights, Oceania', images: {thumbnail: 'http://hmp.me/ol7'} },
  { name: 'Mr. Johns Conch house', address: '12th Street, Neverland', images: {thumbnail: 'http://hmp.me/ol5'} },
  { name: 'Mr. Pauls Mansion', address: '625, Sec-5, Ingsoc', images: {thumbnail: 'http://hmp.me/ol6'} },
  { name: 'Mr. Nalwayas Villa', address: '11, Heights, Oceania', images: {thumbnail: 'http://hmp.me/ol7'} }
];
```

在这段代码中，我们添加了更多条目来创建一个 `FlatList` 视图。现在，让我们看看在组件中所做的更改：

```javascript
keyExtractor={(item, index) => index.toString()}
/>
```

我们在 `FlatList` 组件中传递了三个属性：`data`、`renderItem` 和 `keyExtractor`：

*   `data` 是列表的数据源。
*   `renderItem` 从数据源中提取一个条目，并返回一个格式化的组件进行渲染。
*   `keyExtractor` 告诉列表使用这些 ID 作为 React 的 key 属性，而不是默认的 key 属性。

## ScrollView

虽然我们在 HouseShare 应用中并未使用 `ScrollView`，但它可以作为填充列表的另一种方式，就像我们使用 `ListView` 一样。`ScrollView` 是最通用且最有用的控件之一，因为它非常适合列出尺寸大于屏幕尺寸的内容。

我们可以通过以下代码来添加一个基础的 `ScrollView`：

```jsx
<ScrollView>
  <Text>请滚动我</Text>
</ScrollView>
```

这是一个基础的 `ScrollView`；如果我们希望水平滚动，并且希望锁定该方向，可以通过以下方式实现：

```jsx
<ScrollView horizontal={true}>
  {/* 内容 */}
</ScrollView>
```

`ScrollView` 还提供了许多其他选项；有关文档和示例，可以访问 [`facebook.github.io/react-native/docs/scrollview.html`](https://facebook.github.io/react-native/docs/scrollview.html)。

### `<ScrollView>` 与 `<FlatList>` 对比

`ScrollView` 易于使用，它会一次性渲染其所有 React 子组件，而 `FlatList` 则采用懒加载方式，仅在项目即将出现时渲染，并移除滚动出屏幕较远的项目，以节省内存和处理时间。

## 动画

在创建良好的用户体验时，动画至关重要。如果你回想任何流行的移动应用，你很可能会在沉浸式用户体验的核心找到动画。React Native 提供了一个动画 API，可以轻松执行不同类型的动画。

有许多不同的 `Animated` 方法可用于创建动画，包括以下这些：

*   `Animated.timing()`：基于时间范围的动画。
*   `Animated.decay()`：动画以初始速度开始，并逐渐减速直至停止。
*   `Animated.spring()`：这是一个简单的单弹簧物理模型，它追踪速度状态，以在 `toValue` 更新时创建流畅的运动，并且可以链式调用。
*   `Animated.parallel()`：同时启动一组动画。
*   `Animated.sequence()`：我们可以按顺序执行一组动画，等待每个动画完成后再开始下一个。

让我们在 `HouseShare` 应用中添加一些动画。在 `components` 文件夹中创建一个 `FadeInView.js` 文件，并添加以下代码：

```javascript
// HouseShare/components/FadeInView.js
import React from 'react';
import { Animated, Text, View } from 'react-native';

export default class FadeInView extends React.Component {
  state = {
    fadeAnim: new Animated.Value(0),
  }

  componentDidMount() {
    Animated.timing(
      this.state.fadeAnim,
      {
        toValue: 1,
        duration: 4000,
      }
    ).start();
  }

  render() {
    let { fadeAnim } = this.state;
    return (
      <Animated.View style={{opacity: fadeAnim}}>
        {this.props.children}
      </Animated.View>
    );
  }
}
```

我们定义了一个状态 `this.state.fadeAnim`，它代表不透明度值。我们将此状态的初始值定义为 0。然后，`View` 上的 `opacity` 属性被映射到这个动画值。我们使用 `Animated.timing` 在 4000 毫秒内将不透明度从 0 增加到 1。接下来，我们使用任意 `View` 包裹 `FadeInView`，它便能让该 `View` 在 4000 毫秒内实现淡入效果。让我们打开 `HomeItem.js`，并将根 `View` 替换为 `FadeInView`，如下所示：

```javascript
// HouseShare/components/HomeItem.js
import FadeInView from './FadeInView';

<FadeInView>
  <Image style={styles.image} source={this.props.image} />
  <View style={styles.textContainer}>
    <Text style={styles.nameText}>{props.name}</Text>
    <Text style={styles.addressText}>{props.address}</Text>
  </View>
</FadeInView>
```

运行应用，你可以在首页列表中看到 `FadeIn` 动画。还有几种不同的配置可用，相关文档请访问 [`facebook.github.io/react-native/docs/animated#configuring-animations`](https://facebook.github.io/react-native/docs/animated#configuring-animations)。

## 总结

在本章中，我们学习了一些对于创建出色用户体验至关重要的基础知识。我们涵盖了以下内容：

*   React Navigation
*   用于实现应用内返回滑动手势的 `NavigatorIOS`
*   Flexbox 布局模型
*   `TouchableHighlight`，一个用于让视图正确响应触摸的包装器
*   使用 `ListView` 实现垂直列表的高效滚动
*   使用 `ScrollView` 列出比屏幕尺寸更大的内容
*   使用 React Native 的动画 API 对 `View` 进行动画处理。

下一章将介绍不同的设备功能，如 `MapView`、`AsyncStorage`、原生 `Alert`、`WebView` 和深度链接。

## 5. 探索设备功能

*软件会让你获得尊重，但硬件会赋予你力量。*

—阿克沙特·保罗（Akshat Paul）

移动设备不仅仅局限于拨打电话；它们是有史以来发明的最先进的消费技术产品之一。它们的真正力量在于智能手机拥有的各种功能。iOS 和 Android 平台允许我们使用各种设备特性，为用户打造更具吸引力的应用体验。本章将探讨以下设备功能：

*   `MapView` 和 `GeoLocation`
*   `AsyncStorage`
*   原生 `Alert`
*   `WebView`
*   深度链接

## MapView 和 GeoLocation

在本节中，我们将学习如何在 React Native 应用中使用 iOS 和 Android 的位置服务。位置服务在许多流行应用中非常常用，尤其是在旅行、导航、拼车等领域。这一单一功能显著提升了用户体验，而额外的好处是它非常容易实现。

不过，在学习 `GeoLocation` 之前，我们需要先了解 `MapView`，它本质上是为了在地图上显示位置而设计的。我们使用 `react-native-maps` npm 模块（[`www.npmjs.com/package/react-native-maps`](https://www.npmjs.com/package/react-native-maps)），这是一个用于 iOS 和 Android 显示地图的组件。访问你的终端，创建一个应用来实现此功能：

```bash
$ expo init GeoLocationMaps
```

这将使用 Expo CLI 创建一个 React Native 应用。接下来，使用 `yarn` 添加 `react-native-maps` npm 模块：

```bash
$ yarn add react-native-maps
```

`react-native-maps` ([`github.com/react-community/react-native-maps`](https://github.com/react-community/react-native-maps)) 是用于地图视图的最佳模块之一。它包含了大量可用的自定义选项，帮助你设计可能的最佳地图体验。

由于 `App.js` 是 React Native 应用的入口点，请在该文件中更新以下代码：

`GeolocationMaps/App.js`

```javascript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';
import MapView from 'react-native-maps';

export default class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      region: {
        latitude: 37.3230,
        longitude: -122.0322,
        latitudeDelta: 0.0922,
        longitudeDelta: 0.0922,
      }
    };
  }

  render() {
    return (
      <View style={styles.container}>
        <MapView
          style={{flex: 1}}
          region={this.state.region}
        />
      </View>
    );
  }
}

const styles = StyleSheet.create({
  container: {
    flex: 1,
  },
});
```

现在，通过执行以下命令构建您的应用程序，并打开 iOS 或 Android 模拟器：

```bash
$ yarn start
```

您将看到如图 5-1 所示的地图。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig1_HTML.jpg](img/346704_2_En_5_Fig1_HTML.jpg)

### 图 5-1. 地理位置 MapView

### 审查 GeoLocationMap 代码

现在，让我们理解我们在程序的这一部分完成了什么。

```javascript
import React from 'react';
import { StyleSheet, Text, View } from 'react-native';
import MapView from 'react-native-maps';
```

我们从 `react-native-maps` 导入了 `MapView` 组件。接下来，我们使用 `MapView` 组件来绘制地图：

```javascript
export default class App extends React.Component {
  constructor(props) {
    super(props);
    this.state = {
      region: {
        latitude: 37.3230,
        longitude: -122.0322,
        latitudeDelta: 0.0922,
        longitudeDelta: 0.0922,
      }
    };
  }

  render() {
    return (
      <View style={styles.container}>
        <MapView
          style={{flex: 1}}
          region={this.state.region}
        />
      </View>
    );
  }
}
```

在这里，我们为区域设置了初始状态，包含了特定的 `latitude`、`longitude`、`latitudeDelta` 和 `longitudeDelta` 参数，这些参数稍后在我们使用 `MapView` 组件渲染函数时会被设置。在 `MapView` 组件中，我们使用了 `region` 状态，该状态提供了 `latitude`、`longitude`、`longitudeDelta` 和 `latitudeDelta`。这些值必须是数字（整数或浮点数），因为它们帮助我们在地图上绘制特定区域。最后，我们使用 Flex 添加了一些样式，并注册了我们的组件。

iOS 设备默认显示 Apple 地图。我们可以选择使用其他提供商，如 Google。使用以下代码将 `provider` 更新为 `google`：

现在运行应用程序。您可以看到它加载的是 Google 地图，而不是 Apple 地图（图 5-2）。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig2_HTML.jpg](img/346704_2_En_5_Fig2_HTML.jpg)

图 5-2. 使用 Google 地图的地理位置

有大量的自定义选项可用。您可以查看 [`https://github.com/react-community/react-native-maps/blob/master/docs/mapview.md`](https://github.com/react-community/react-native-maps/blob/master/docs/mapview.md) 了解更多详情。

## 在地图上添加标注

标注提供了一种在地图上突出显示特定坐标的方法。对于任何使用地理定位功能的移动应用程序，通常会添加这个有价值的信息。让我们向我们的应用程序添加一个标注标记，并用新的状态标注更新初始状态，其中包含标记的 `latitude` 和 `longitude` 参数。

```javascript
constructor(props) {
super(props);
this.state = {
region: {
latitude: 37.3230,
longitude: -122.0322,
latitudeDelta: 0.0922,
longitudeDelta: 0.0922,
},
coordinate: {
latitude: 37.3230,
longitude: -122.0322,
},
};
}
```

现在使用名为 `coordinate` 的新属性更新 `MapView` 组件：

刷新并观察变化。您将看到类似于图 5-3 所示的屏幕。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig3_HTML.jpg](img/346704_2_En_5_Fig3_HTML.jpg)

图 5-3. 添加了参数的 `MapView`

## 显示当前位置的纬度和经度

在我们地理定位应用程序的最后一部分，我们将显示当前屏幕上的经纬度。在前一个例子中，我们有一个固定的位置；在这一部分，我们将实时移动到当前位置。这听起来令人兴奋，那么让我们开始构建它。有两种方法可以在地图上检查当前位置。一种是将 `showsUserLocation={true}` 添加到 `MapView` 组件中。另一种方法是使用 `NSLocationWhenInUseUsageDescription` 地理定位。让我们尝试第一种方法。如果您在现有项目中使用地理定位，您需要在 iOS 的 `info.plist` 中更新 `NSLocationWhenInUseUsageDescription`，并在 Android 的 `AndroidManifest.xml` 中添加 `<uses-permission android:name="android.permission.ACCESS_FINE_LOCATION" />`。因为我们创建了一个 Expo 项目，它最初使用 `react-native init`，地理定位默认是启用的。

使用以下代码更新 `App.js Marker` 组件：

现在刷新应用程序以在 iOS 模拟器上加载它，您将看到类似于图 5-4 的画面。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig4_HTML.jpg](img/346704_2_En_5_Fig4_HTML.jpg)

图 5-4. 访问位置提示

如果我们允许此请求，地图将移动到我们在代码中指定的位置；本例中是位于加利福尼亚州库比蒂诺的苹果总部（图 5-5）。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig5_HTML.jpg](img/346704_2_En_5_Fig5_HTML.jpg)

图 5-5. 移动到代码中指定的地图位置

现在，让我们使用另一种方法来获取用户的当前位置，即使用 Geolocation API，该 API 是 Geolocation Web 规范（[`https://developer.mozilla.org/en-US/docs/Web/API/Geolocation`](https://developer.mozilla.org/en-US/docs/Web/API/Geolocation)）的扩展。首先，将 `MapView` 的 `ref` 更新为 `this.map`，以便我们可以使用它：

```jsx
<MapView
  ref={ref => { this.map = ref; }}
  style={styles.container}
  provider="google"
  showsUserLocation={true}
  followUserLocation={true}
  loadingEnabled={true}
  initialRegion={this.state.region}
>
```

现在，在同一文件中添加 `navigator.geolocation.watchPosition`：

```javascript
componentDidMount() {
navigator.geolocation.watchPosition(
(position) => {
console.log(position);
this.map.animateToRegion({
latitude: position.coords.latitude,
longitude: position.coords.longitude,
latitudeDelta: 0.005,
longitudeDelta: 0.005
});
},
(error) => console.log(error.message),
{ enableHighAccuracy: false, timeout: 200000, maximumAge: 1000 },
);
}
```

在这里，在 `componentDidMount` 中，我们从 `navigator.geolocation` 的 `watchPosition` 函数获取当前位置，该函数会持续检查位置，因为我们需要在用户移动时获取位置坐标。Google 地图地理定位 API 有一个 `watchPosition` 方法，它将在位置坐标发生变化时帮助我们获取它们。还有其他可用的函数，如 `getCurrentPosition`，它在应用程序刷新时只检查一次当前位置（图 5-6）。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig6_HTML.jpg](img/346704_2_En_5_Fig6_HTML.jpg)

图 5-6. 显示当前位置的地图

因为我们有控制台日志，我们可以看到出现在控制台中的位置，如图 5-7 所示。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig7_HTML.jpg](img/346704_2_En_5_Fig7_HTML.jpg)

图 5-7. 控制台日志中显示的当前位置

现在我们能看到当前位置。接下来，尝试修改位置。要修改位置，从模拟器菜单栏选择 **调试** ➤ **位置** ➤ **高速公路驾驶**（见图 5-8）。高速公路驾驶模式会持续改变模拟器位置。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig8_HTML.jpg](img/346704_2_En_5_Fig8_HTML.jpg)

图 5-8. 使用模拟器修改位置

我们可以看到，应用程序中的位置在动态变化。由于选择了高速公路驾驶模式，可以看到位置和地图沿高速公路持续移动（图 5-9）。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig9_HTML.jpg](img/346704_2_En_5_Fig9_HTML.jpg)

图 5-9. 位置变更为高速公路

## AsyncStorage

`AsyncStorage` 是一个基于键/值对的存储系统。它易于实现，并且对应用程序全局可用。这个持久化系统简单且异步，也是推荐的数据存储方式。要创建一个 `AsyncStorage` 示例应用，请执行以下命令：

```
$expo init AsyncStorage
```

在 `App.js` 中添加以下代码：

```
import React from 'react';
import { StyleSheet, Text, View, TextInput, Button, AsyncStorage } from 'react-native';
export default class App extends React.Component {
constructor(props) {
super(props);
this.state = {storedText: '', inputBoxText: ''}
}
async componentDidMount() {
this.setState({storedText: await this.retrieveData()});
}
onPressSave = async () => {
try {
await AsyncStorage.setItem('@AsyncStorageExample:someKey', this.state.inputBoxText);
this.setState({storedText: this.state.inputBoxText})
} catch (error) {
console.log("Error in saving data");
}
}
retrieveData = async () => {
try {
const value = await AsyncStorage.getItem('@AsyncStorageExample:someKey');
return value;
} catch (error) {
console.log("Error in Fetching Data")
}
}
render() {
return (
style={styles.textField}
placeholder="Type here!"
onChangeText={(text) => this.setState({inputBoxText: text})}
/>
onPress={this.onPressSave}
title="Save"
color="blue"
accessibilityLabel="Click will save to database"
/>
Text from local Storage:
{this.state.storedText}
);
}
}
const styles = StyleSheet.create({
container: {
flex: 1,
backgroundColor: '#fff',
alignItems: 'center',
justifyContent: 'center',
},
header: {
fontFamily: 'Georgia',
fontSize: 20,
fontWeight: 'bold',
paddingTop: 40,
},
text: {
fontFamily: 'Georgia',
fontSize: 18,
fontStyle: 'italic',
paddingTop: 10,
},
textField: {
height: 40,
width: 300,
borderColor: '#C0C0C0',
borderBottomWidth: 1,
}
});
```

现在构建我们的应用以查看结果。你可以在文本框中输入文本（如图 5-10 所示），然后点击`保存`。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig10_HTML.jpg](img/346704_2_En_5_Fig10_HTML.jpg)

*图 5-10. 存储已更新*

完成后，刷新页面，结果如图 5-11 所示。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig11_HTML.jpg](img/346704_2_En_5_Fig11_HTML.jpg)

*图 5-11. 来自 AsyncStorage 机制的文本*

这次，下方显示的“此文本来自本地存储”文本，正是通过我们实现的 `AsyncStorage` 机制获取的。

### 审查 AsyncStorage 代码

在本示例中，我们将 `AsyncStorage` 默认组件包含在了示例应用使用的组件列表中。接下来，让我们详细了解这段代码的具体工作原理。

```
import React from 'react';
import { StyleSheet, Text, View, TextInput, Button, AsyncStorage } from 'react-native';
```

我们在 `App` 组件中使用了 `AsyncStorage` 这个 React 组件。之前，我们还指定了一个将用于 `AsyncStorage` 的键。

在 `App` 组件内部，我们设置了 `constructor` 和 `componentDidMount` 方法，并创建了 `onPressSave` 和 `retrieveData` 方法。让我们逐一讨论。

```
constructor(props) {
super(props);
this.state = {storedText: '', inputBoxText: ''}
}
```

在 `constructor` 中，我们为 `storedText` 和 `inputBoxText` 指定了空值，这些值将在状态发生变化时进行更新。

```
async componentDidMount() {
this.setState({storedText: await this.retrieveData()});
}
```

`componentDidMount` 仅在初始渲染时被调用，负责在更新存储并刷新应用后，显示“此文本来自本地存储”下方的文本。我们使用 `async` 和 `await` 来调用 `retrieveData`，这表示执行会等待直到该函数完全执行完毕。

```
retrieveData = async () => {
try {
const value = await AsyncStorage.getItem('@AsyncStorageExample:someKey');
return value;
} catch (error) {
console.log("Error in Fetching Data")
}
}
```

方法 `retrieveData` 用于检索存储在本地存储中的值。调用 `AsyncStorage.getItem` 可获取存储在本地存储中的值。

```
onPressSave = async () => {
try {
await AsyncStorage.setItem('@AsyncStorageExample:someKey', this.state.inputBoxText);
this.setState({storedText: this.state.inputBoxText})
} catch (error) {
console.log("Error in saving data");
}
}
```

更新存储会更新 `AsyncStorage` 的值，这些值会持久保存。

```
render() {
return (

this.setState({inputBoxText: text})}
/>

Text from local Storage:  
{this.state.storedText}

);
}
}
```

上述代码设置了 `AsyncStorageExample` 组件的各个部分。这里，我们可以更改文本输入字段来更新 `textInputMessage` 状态。我们还在 `TouchableHighlight` 组件上设置了一个 `onPress` 属性，该属性会调用 `updatedStorage` 方法并永久保存值。最后，通过访问消息的当前状态，我们显示已保存的消息。

```
const styles = StyleSheet.create({
container: {
flex: 1,
backgroundColor: '#fff',
alignItems: 'center',
justifyContent: 'center',
},
header: {
fontFamily: 'Georgia',
fontSize: 20,
fontWeight: 'bold',
paddingTop: 40,
},
text: {
fontFamily: 'Georgia',
fontSize: 18,
fontStyle: 'italic',
paddingTop: 10,
},
textField: {
height: 40,
width: 300,
borderColor: '#C0C0C0',
borderBottomWidth: 1,
}
});
```

最后，我们使用一些自解释的 Flex 设置来配置 UI 样式，并注册了 `AsyncStorageExample` 组件。

## Native Alert

警报用于向应用用户提供重要信息。基本警报包含一个带有特定标题、消息和按钮的对话框。有时，警报框会出现在应用中，以显示重要的信息。警报的按钮可以是简单的“确定”以继续使用应用，也可以是“确定”、“取消”、“稍后询问我”等，这要求用户做出决定。点击按钮可以与执行一个 `onPress` 回调相关联，以执行一段代码。默认情况下，警报对话框会有一个按钮。

让我们创建一个项目来进一步了解 Native Alert：

```
$ expo init NativeAlertApp
```

React Native 提供了 `Alert` 组件，该组件同时适用于 iOS 和 Android。我们添加一个按钮，当点击它时会打开一个警报框。用以下代码更新 `App.js`：

```
import React from 'react';
import { StyleSheet, Text, View, Button, Alert } from 'react-native';
export default class App extends React.Component {
onPressButton1() {
Alert.alert(
'Alert Title',
'Alert Message',
)
}
render() {
return (

);
}
}
const styles = StyleSheet.create({
container: {
flex: 1,
backgroundColor: '#fff',
alignItems: 'center',
justifyContent: 'center',
},
});
```

让我们构建此应用并在模拟器中测试。图 5-12 显示了结果。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig12_HTML.jpg](img/346704_2_En_5_Fig12_HTML.jpg)

**图 5-12.** 一个点击后会打开警告对话框的按钮

轻触 `Button 1` 按钮可查看警告框，如图 5-13 的示例所示。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig13_HTML.jpg](img/346704_2_En_5_Fig13_HTML.jpg)

**图 5-13.** 一个警告对话框

### 回顾 NativeAlert 代码

现在你已经创建了一个新的 `NativeAlert` 项目，接下来创建一个新的 `NativeAlert` 组件：

```
export default class App extends React.Component {
onPressButton1() {
Alert.alert(
'Alert Title',
'Alert Message',
)
}
render() {
return (

);
}
}
```

在组件 `NativeAlert` 中，我们使用了 `onPress` 回调。`Alert` 方法传入了字符串 `'Alert Title'` 和 `'Alert Message'`，从而生成一个包含标题、消息和一个按钮的警告对话框。`Alert` 提供了两种方法：`alert` 和 `prompt`，如下所示。`alert` 用于创建并显示一个警告框，而 `prompt` 则用于创建并显示一个用于输入文本的提示框。

```
static alert(title: string, message?: string, buttons?: Array, type?: string)
static prompt(title: string, value?: string, buttons?: Array, callback?: Function)
```

### 扩展 NativeAlert 示例

现在，为了给应用程序添加更多按钮，请在 `App.js` 中用以下代码替换你的 `NativeAlert` 组件：

```
export default class App extends React.Component {
onPressButton1() {
Alert.alert(
'Alert Title',
'Alert Message',
)
}
onPressButton2() {
Alert.alert(
'Alert Title',
'Alert Message with Buttons',
[
{text: 'Button 1', onPress: () => console.log('Button 1 pressed')},
{text: 'Button 2', onPress: () => console.log('Button 2 pressed')},
{text: 'Cancel', onPress: () => console.log('Cancel Pressed'), style: 'cancel'},
],
)
}
render() {
return (

);
}
}
```

让我们刷新视图以查看图 5-14 中显示的变化。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig14_HTML.jpg](img/346704_2_En_5_Fig14_HTML.jpg)

**图 5-14.** 屏幕上添加了两个按钮

点击 `Button 2` 可查看图 5-15 所示的结果。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig15_HTML.jpg](img/346704_2_En_5_Fig15_HTML.jpg)

**图 5-15.** 选择 `Button 1`、`Button 2` 或 `Cancel`

轻触 `Button 2` 会触发一个 `onPress` 回调，该回调使用 `Alert` 的 `alert` 方法为我们的警告框设置标题、消息和按钮。在 `NativeAlert` 组件的这一部分中，我们设置了三个按钮。

## WebView

`WebView` 负责在原生视图中渲染 Web 内容。简单来说，`WebView` 是一个用于在你的 React Native 应用程序内加载网页 URL 的环境。`WebView` 允许你将 Web 内容作为应用的一部分进行显示，但它缺少功能完善的浏览器所具有的一些特性。让我们开始为此生成一个应用程序：

```
$ react-native init WebViewApp
$yarn add react-native-webview
$react-native link react-native-webview
```

现在使用以下其中一个命令来构建应用。第一个命令用于 iOS 模拟器，第二个命令用于 Android 模拟器。

```
$react-native  run-ios
$react-native  run-android
```

接下来，打开 `App.js` 并将其代码替换为以下代码：

```
import React, {Component} from 'react';
import {StyleSheet, SafeAreaView} from 'react-native';
import { WebView } from "react-native-webview";
export default class App extends Component {
render() {
return (
    );
}
}
const styles = StyleSheet.create({
container: {
flex: 1,
backgroundColor: '#F5FCFF',
},
});
```

让我们通过运行以下命令来构建应用程序：

```
react-native  run-ios
```

结果如图 5-16 所示。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig16_HTML.jpg](img/346704_2_En_5_Fig16_HTML.jpg)

**图 5-16.** 包含一个 URL 的 `WebView`

### 审查 WebView 代码

在此示例中，我们创建了一个返回 `WebView` 的组件 `App`。以下代码创建了一个视图，并在 `WebView` 中加载了我们所需的 URL。

```javascript
export default class App extends Component {
  render() {
    return (
      <WebView source={{ uri: 'https://example.com' }} />
    );
  }
}
```

## 深度链接

深度链接是一种技术，允许应用在响应外部事件时打开到特定的用户界面或资源。这里的“深度”指的是页面在应用页面层级结构中的深度。这是增强用户参与度的非常关键的特性，因为它也使应用响应更迅速，并能响应推送通知、电子邮件、网页链接等外部事件，导航到任意内容。

实现深度链接有两种方法：使用 URL scheme 或通用链接。尽管 URL scheme 是实现深度链接的常用方法，但通用链接是苹果公司实现的新方式，可以轻松地将您的网页和应用绑定到同一个链接下。在我们的示例中，我们实现了 URL scheme 来处理外部 URI。假设我们想要一个像 `myapp://article/4` 这样的 URI 来打开我们的应用，并直接链接到显示文章 1 的文章页面。

我们使用的是 React Native CLI 而不是 Expo CLI，因为我们想要在 iOS 和 Android 代码中进行自定义。我们可以使用 Expo 创建项目，然后也可以将其弹出。

```bash
$ react-native init DeepLinkApp
$ yarn add react-navigation
$ react-native link react-native-gesture-handler
```

创建项目后，我们将添加 React Navigation，然后使用 `link` 命令链接 React Native 的手势处理。在根文件夹中创建一个 `src` 文件夹，并添加 `Article.js` 和 `Home.js` 文件。接下来，在 `Home.js` 中添加以下代码：

```javascript
import React from 'react';
import { Text } from 'react-native';
class Home extends React.Component {
  static navigationOptions = {
    title: 'Home',
  };
  render() {
    return <Text>Hello from Home!</Text>;
  }
}
export default Home;
```

我们创建了一个简单的 `React` 组件，它渲染了来自 `Home!` 的 `Text Hello`。接下来，我们在 `src` 文件夹中创建一个文件 `Article.js`，并添加以下代码：

```javascript
import React from 'react';
import { Text } from 'react-native';
class Article extends React.Component {
  static navigationOptions = {
    title: 'Article',
  };
  render() {
    const { id } = this.props.navigation.state.params;
    return <Text>Hello from Article {id}!</Text>;
  }
}
export default Article;
```

我们现在已经创建了两个组件，`Home.js` 和 `Article.js`，并且可以将它们添加到 React Navigation 的路由中。打开 `App.js` 并更新以下代码：

```javascript
import React, {Component} from 'react';
import {Platform, StyleSheet, Text, View} from 'react-native';
import { createAppContainer, createStackNavigator} from "react-navigation";
import Home from './src/Home';
import Article from './src/Article';

const AppNavigator = createStackNavigator({
  Home: { screen: Home },
  Article: { screen: Article, path: 'article/:id', },
},
{
  initialRouteName: "Home"
});

const prefix = Platform.OS == 'android' ? 'myapp://myapp/' : 'myapp://';
const App = createAppContainer(AppNavigator)
const MainApp = () => <App uriPrefix={prefix} />;
export default MainApp;
```

至此，我们已经创建了 React Navigation 并为两个页面创建了路由。我们配置了 `navigation` 容器，使其能够从应用的传入 URI 中提取路径。在 Android 上，URI 前缀通常除了 scheme 之外还包含一个主机，所以我们使用了 `myapp://myapp/`。

现在我们需要为 iOS 和 Android 编写自定义代码。首先，通过点击 `DeepLinkApp.xcodeproj` 打开 iOS 文件夹中的 iOS 项目。从文件夹列表中选择项目标题，然后导航到“Info”选项卡，如图 5-17 所示。向下滚动到“URL Types”部分并添加一个。对于新的 URL 类型，将“Identifier”设置为 `mychat`，将“URL Scheme”设置为 `mychat`。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig17_HTML.jpg](img/346704_2_En_5_Fig17_HTML.jpg)

图 5-17. 使用 Xcode 实现深度链接

打开根文件夹中的 `AppDelegate.m`，并在 `@end` 之前添加以下代码。

```objectivec
- (BOOL)application:(UIApplication *)application openURL:(NSURL *)url
sourceApplication:(NSString *)sourceApplication annotation:(id)annotation
{
  return [RCTLinkingManager application:application openURL:url
                      sourceApplication:sourceApplication annotation:annotation];
}
```

现在让我们更新 Android 的代码。要在 Android 中配置外部链接，我们需要在清单文件中创建一个新的 `intent`。打开 `/src/main/AndroidManifest.xml`，在 `MainActivity` 条目中添加一个新的 `intent-filter`，并使用 `VIEW` 类型的操作：

让我们开始运行应用，首先在 iOS 上：

```bash
$react-native run-ios
```

结果如图 5-18 所示。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig18_HTML.jpg](img/346704_2_En_5_Fig18_HTML.jpg)

图 5-18. 在 iOS 上运行应用

要测试深度链接，请打开 Safari 浏览器并输入 `myapp://article/4`。这将自动打开应用并打开文章 4（图 5-19）。

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig19_HTML.jpg](img/346704_2_En_5_Fig19_HTML.jpg)

图 5-19. 导航到深度链接页面

您也可以通过在你的终端上运行以下命令来打开深度链接页面（图 5-20）：

![../images/346704_2_En_5_Chapter/346704_2_En_5_Fig20_HTML.jpg](img/346704_2_En_5_Fig20_HTML.jpg)

图 5-20. 导航到深度链接页面

```bash
xcrun simctl openurl booted myapp://article/3
```

## 总结

# React Native 设备功能

本章涵盖了使用 React Native 的 iOS 和 Android 设备的多种功能。这些功能帮助我们在纯用户界面之外构建更强大的特性。我们学习了如何使用 `GeoLocation` 和为你的应用加载地图、使用 `AsyncStorage` 持久化数据、使用原生 `Alert` 在应用中共享重要信息、使用 `WebView` 加载 HTML5 内容，以及最后的深度链接。

第 6 章将讨论如何与后端服务器交互，因为不连接到后端并使用 API，任何现实应用都是不完整的。