# 9. 状态管理入门

欢迎学习使用 `@reduxjs/toolkit` 配合 Redux 进行状态管理的章节。在这里，我们将探讨 Redux 如何简化和精简 React 应用程序的状态管理。在本章中，我们将涵盖基本的 Redux 概念，如 action、reducer 和 Redux store。我们将重点利用 `@reduxjs/toolkit` 提供的功能来编写干净简洁的代码。

你将学习如何使用 `createSlice` 函数来定义 action 和 reducer，这极大地简化了过程。此外，我们将深入探讨如何使用 `createAsyncThunk` 处理异步操作，确保与 API 和数据获取的平滑集成。

测试 Redux slice 也是本章的关键部分。我们将探索如何使用 Jest 等流行框架编写全面的测试，保证状态管理逻辑的可靠性。

本章结束时，你将牢固掌握使用 `@reduxjs/toolkit` 配合 Redux 进行状态管理。你将能够高效处理 React 应用程序中的复杂状态变化，从而编写出更有组织、更易于维护的代码。准备好解锁 Redux 的力量，提升你的状态管理水平吧！

## 状态管理

随着时间的推移，前端开发一直在应对跨各种组件同步状态这一复杂任务。在诸如搜索框、标签页状态和路由等场景下管理状态，已被证明是令人困惑且要求严苛的，尽管出现了像 `Backbone` 这样的 MVVM（模型-视图-视图模型）库，或者 `Angular` 提供的双向数据绑定。在早期，我们今天所熟知的“组件”概念尚不存在，在 `jQuery` 领域内，仅仅存在 DOM（文档对象模型）片段。

然而，在当今的 Web 开发格局中，我们面临着全新的领域，交互和数据处理日益复杂。因此，处理这些复杂问题的方法也经历了重大变革。

### 构建 UI 的典型场景

我们以图 9-1 所示的页面为例。

![图 9-1](img/510354_2_En_9_Fig1_HTML.jpg)

一张标题为“网络弹性平台”的网页截图。屏幕左侧包含地图、图表和矩阵选项。图表选项已被选中。它在页面中间提供了一个 KPI 的图表视图，并在右侧提供了智能城市仪表和实体。

图 9-1

一个网络监控应用

页面中间有一个图表组件，右侧有一个树形组件。当点击树形组件上的一个节点时，它应根据其之前的状态折叠或展开，并且该状态变化应与图表同步。

如果你不使用外部库，使用自定义 DOM 事件可能会导致`死循环`——当你必须为 `graph` 注册一个监听器来监听 `tree` 的变化时，同时也要为 `tree` 做同样的事情。当一个事件被触发时，它会在这两个组件之间来回弹跳。当你拥有两个以上的组件时，情况很快就会变得糟糕。

一个更可靠的方法是提取底层数据并使用发布-订阅模式：树形组件和图表组件都监听数据的变化；一旦数据发生变化，组件应该重新渲染自身。

### 发布-订阅模式

发布-订阅（Pub-Sub）模式是一种消息传递模式，常用于软件架构中，以促进不同组件或模块之间的通信。它提供了一种解耦消息发送者（发布者）和接收者（订阅者）的方法，使它们能够在不需要相互了解的情况下进行交互。

在发布-订阅模式中，称为发布者的实体生成消息或事件。这些消息被发送到一个中央枢纽，该枢纽充当调解者，将这些消息传递给所有已表明对此类消息感兴趣的相应订阅者。

另一方面，订阅者通过订阅发布-订阅系统中的相关主题或频道来表达对特定消息类型的兴趣。当发布者向发布-订阅系统发送消息时，该消息会被广播给所有已表明对该特定主题感兴趣的订阅者。

发布-订阅模式的主要优势在于其解耦特性。发布者和订阅者可以独立运行，彼此之间没有直接依赖关系。这种松耦合实现了更好的可扩展性，因为可以动态添加或移除新的发布者或订阅者，而不会影响整个系统。

此外，发布-订阅模式促进了灵活性和可扩展性。发布者和订阅者可以独立演进，这使得在不破坏整个系统的情况下，更容易引入新功能或修改现有组件。

通过利用发布-订阅模式，软件架构可以实现松耦合、可扩展性和灵活性，从而实现组件之间的高效通信，并增强系统的整体韧性和可维护性。

现如今，这种模式在前端页面中的实现非常普遍。你几乎在每个网页上都能找到它。你可以实现自己的发布-订阅库。但是，你可能会发现它繁琐且难以维护。幸运的是，我们还有其他选择。

当底层数据发生改变时，无论是通过浏览器中的用户事件、定时器还是异步服务调用，我们都需要一种简单的方法来管理这些更改，并确保数据模型始终在所有组件中反映最新数据。

### Redux 简述

`Redux` 是 JavaScript 应用的一个可预测的状态容器。它提供了一种以可预测且集中的方式来管理和更新应用状态的方法。它常用于状态管理可能变得复杂的大规模应用，但也可以在希望更好地控制状态管理方式的任何应用中使用。

使用 `Redux` 的主要原则是将 UI 组件和应用状态的关注点分离。UI 组件只应负责渲染数据，而不应负责管理数据。所有状态更改都应由 `Redux` 处理，UI 组件应根据状态的变化进行更新。这种分离使得代码库更具模块化和可重用性，并且更容易理清应用的状态。

`Redux` 通过拥有一个保存整个应用状态的单一 store 来实现这一点。这个 store 只能通过派发 action 来更新，action 是描述要对状态进行的更改的对象。这些 action 由 reducer 处理，reducer 是纯函数，它接收当前状态和 action 作为输入，并基于 action 返回一个新的状态。更新后的状态随后会传播到所有依赖它的组件，触发 UI 的重新渲染。

它提供了一种简单有效的方式来测试和调试你的应用，以及追踪其状态。虽然它不特定于任何特定的库或框架，但最常见的用法是与 `React` 结合使用。

#### Redux 的三个原则

在 `Redux` 中，有三个构成其基础的原则：

*   所有状态都存储在一个全局的单一数据源中。

*   状态是不可变或只读的。

*   使用纯函数来进行更改。

每当发生更改时，例如用户点击按钮或从后端接收数据，都会以 JavaScript 对象的形式创建一个 action 来描述该更改。然后，这个 action 会经过一个 reducer 函数，该函数指定应用状态将如何响应 action 而改变。reducer 函数接收先前的状态和 action，并返回新的状态。遵循这些原则，测试和调试变得直接明了，因为状态可以轻松地追踪和追溯。

尽管 `Redux` 不绑定到任何特定的库或框架，但它最常与 `React` 一起使用。

`React` 和 `Redux` 配合得很好，因为 `React` 提供了一种高效渲染视图的方式，而 `Redux` 提供了一种简单且可预测的方式来管理应用状态。通过结合使用它们，开发者可以轻松构建复杂应用，并保持代码库的条理性和可维护性。

### 解耦数据与视图

如果你仔细观察我们的 `useBooks` 钩子，你会发现它实际上做了很多事情：

```javascript
const useBooks = () => {
  const [books, setBooks] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(false);
  const [term, setTerm] = useState('');
  useEffect(() => {
    const fetchBooks = async (term: string) => {
      setError(false);
      setLoading(true);
      try {
        const response = await axios.get(`http://localhost:8080/books?q=${term}&_sort=id`);
        setBooks(response.data);
      } catch (e) {
        setError(true);
      } finally {
        setLoading(false);
      }
    }
    fetchBooks(term);
  }, [term])
  return {
    loading,
    error,
    books,
    term,
    setTerm
  }
}
```

在这个钩子代码中：

1.  它向外部服务发起数据请求。

2.  它负责处理 URL 的变化。

3.  它管理多个状态，包括 `loading` 和 `error`。

其中一些状态总是会一起更新，例如：

```javascript
{
  books: [],
  loading: false,
  error: false
}
```

或者

```javascript
{
  error: true
}
```

这些状态会因各种因素而变化。例如，网络请求会改变 `loading` 和 `error` 状态，页面上的用户交互决定了 `term` 状态的值，而 `books` 状态则通过异步函数调用填充。

通过使用 Redux，我们可以建立一个能够准确反映应用程序状态的全局 `store`。此外，我们使用 `reducer` 来处理来自不同来源的状态修改。当 UI 中触发一个 `action` 导致状态修改时，更新后的数据会被传播到相关组件以进行重新渲染。

这就是状态管理容器发挥关键作用的地方。该容器负责监控变化、分发 `action`、规约状态和广播变更等关键任务。通过抽象这些细节，容器简化了整个状态管理过程，确保了组件之间的顺畅同步和无缝交互。

### 公式：`view = f(state)`

公式 `view = f(state)` 代表了软件应用中状态与视图之间的关系。它表示视图（即用户界面）由应用程序的当前状态决定。随着状态的变化，视图会相应地更新以反映新状态。

在这个公式中，`f` 代表将状态转换为适当视图表示的函数或逻辑。该函数接收当前状态作为输入，并生成相应的视图输出。

通过遵循此公式，开发人员可以确保用户界面准确地反映应用程序的底层状态。随着状态的变化，视图会动态更新，为用户提供响应式和交互式的体验。

`view = f(state)` 公式是响应式和声明式编程范式中的一个基本概念，它允许进行高效且可维护的 UI 开发。它促进了状态管理与视图渲染之间的清晰分离，从而有助于简化调试、测试以及未来的应用增强。

```javascript
const state = {
  books: [
    {
      'name': 'Refactoring',
      'id': 1,
      'description': 'Refactoring'
    },
    {
      'name': 'Domain-driven design',
      'id': 2,
      'description': 'Domain-driven design'
    },
    {
      'name': 'Building Microservices',
      'id': 3,
      'description': 'Building Microservices'
    }
  ],
  term: ''
}
```

当用户在搜索框中输入 `Domain` 时，状态快照变为：

```javascript
const state = {
  books: [
    {
      'name': 'Domain-driven design',
      'id': 2,
      'description': 'Domain-driven design'
    }
  ],
  term: 'Domain'
}
```

这两条数据（`state`）可以代表某个时刻的整个应用程序。由于 `view = f(state)`，对于任何给定的 `state`，`view` 总是可预测的，因此应用程序开发人员唯一关心的是如何操作数据，因为 `UI` 会自动渲染。

## 实现状态管理

### 环境搭建

首先，我们需要添加一些包以便能够使用 `redux`：

```bash
npm install @reduxjs/toolkit react-redux --save
```

在过去，Redux 需要非常冗长和重复的代码。后来 Redux 团队决定将几个最常用的库打包在一起，并称之为 `@reduxjs/toolkit`。

`@reduxjs/toolkit` 通过提供诸如 `configureStore`（用于轻松配置 `store` 并提供合理的默认值）等工具来简化 Redux 开发。它引入了“切片”（slices）用于简洁地创建 `reducer` 和 `action`。它使用 `immer` 处理不可变更新，并内置了对 Redux DevTools Extension 的支持。其他工具如 `createAsyncThunk`、`createSelector` 和 `createEntityAdapter` 增强了其功能。

我们可以从状态设计开始。

首先，我们定义一个新类型：

```typescript
type AppStateType = {
  books: Book[];
  loading: boolean;
  error: boolean;
  term: string;
};
```

这个类型将作为我们的应用状态，并且一开始我们可能有以下数据用于初始化应用：

```typescript
const initialState: AppStateType = {
  books: [],
  loading: false,
  error: false,
  term: "",
};
```

页面上没有任何书籍，`loading` 和 `error` 都被定义为 `false`，并且也没有设置关键字。在某个时候，我们需要触发一个事件来从后端获取数据——现在，这个任务是由 `useBooks` 钩子完成的。

### 定义一个切片

使用 `@reduxjs/toolkit`，我们可以定义一个切片。切片是与应用中特定功能或领域相对应的 Redux 状态的一部分。它封装了与该特定功能相关的状态、`action` 和 `reducer`。

创建一个 `bookListSlice.ts` 文件，内容如下：

```typescript
export const bookListSlice = createSlice({
  name: "books",
  initialState: initialState,
  reducers: {
    setTerm: (state, action) => {
      state.term = action.payload;
    },
  }
});
export const { setTerm } = bookListSlice.actions;
export default bookListSlice.reducer;
```

这段代码定义了一个用于管理书籍列表的 Redux 切片。该切片名为 `"books"`，并具有定义为 `initialState` 的初始状态。

在 `reducers` 对象中，有一个名为 `"setTerm"` 的 `action`。该 `action` 关联了一个 `reducer` 函数，该函数接收当前状态和 `action` 载荷作为参数。当 `"setTerm"` `action` 被分发时（例如，在 UI 中调用），它会将状态的 `term` 属性更新为 `action` 载荷中提供的值。

`bookListSlice.actions` 对象包含了所定义 `action` 的 `action` 创建器。在这个例子中，它包含了 `setTerm` `action` 创建器。而 `bookListSlice.reducer` 代表了该切片的 `reducer` 函数。

通过导出 `setTerm` `action` 创建器和 `reducer` 函数，应用程序的其他部分可以导入并使用它们来分发 `action`，并处理与 `"books"` 切片相关的状态更新。

### 从远程获取数据

容器组件需要做一些改动。因此，我们不再使用用于图书列表的 `useBooks` 钩子，而是需要在 Redux 中定义一个异步 `action`。这可以通过 `createAsyncThunk` API 来完成：

```typescript
export const fetchBooks = createAsyncThunk(
  "books/search",
  async (term: string = "") => {
    const response = await axios.get(
      `http://localhost:8080/books?q=${term}&_sort=id`
    );
    return response.data;
  }
);
```

`fetchBooks` 函数使用了 Redux Toolkit 提供的 `createAsyncThunk` 函数：

- 它接受两个泛型类型参数：`Book[]` 指定了 `action` payload 的类型，`string` 指定了 `term` 参数的类型。

- `createAsyncThunk` 的第一个参数是 `action` 的类型，这里设置为 `"books/search"`。

- 第二个参数是一个处理异步逻辑的 `async` 函数。它接收 `term` 参数，并使用提供的 `term` 作为查询参数发起 HTTP GET 请求，从服务器获取图书数据。

- 然后，返回的响应数据作为 `action` 的 `fulfilled` 值。

这个 `action` 会产生三种可能的结果：一个包含图书列表的 `fulfilled` 承诺（fulfilled promise）、发生错误时的 `rejected` 状态（rejected state），以及表示进程正在进行的 `pending` 状态（pending state）。

我们需要为 `bookListSlice` 扩展一个新的部分，名为 `extraReducers`：

```
export const bookListSlice = createSlice({
//...
extraReducers: (builder) => {
builder.addCase(fetchBooks.fulfilled, (state, action) => {
state.books = action.payload;
state.loading = false;
});
builder.addCase(fetchBooks.pending, (state) => {
state.loading = true;
});
builder.addCase(fetchBooks.rejected, (state) => {
state.error = true;
state.loading = false;
});
},
});
```

对于上面的代码片段：

- `extraReducers` 字段允许你定义额外的 reducer 逻辑，以响应特定的 action 类型。

- 在 `extraReducers` 内部，使用 `builder` 来为不同的 action 类型添加 case reducer。

- 为每个 action 类型调用 `addCase` 函数，后跟相应的 case reducer 函数。

- 在这个示例中，`fetchBooks.fulfilled` 是一个 action 类型，表示 `fetchBooks` 异步 action 成功完成。

- `fetchBooks.fulfilled` 的 case reducer 通过将 `action.payload`（获取到的图书数据）赋值给 `books` 属性，并将 `loading` 设置为 `false` 来更新 `state`。

- 类似地，为 `fetchBooks.pending` 和 `fetchBooks.rejected` 动作定义了 case reducer，它们会根据异步动作的 pending 和 rejected 状态相应地更新 `state`。

通过包含这些额外的 reducer，Redux 将自动处理 `fetchBooks` 中定义的异步 action。异步 action 不同阶段（如 pending、fulfilled 或 rejected）的状态更新将由 Redux 负责。这使我们能够方便地访问并在我们的应用程序中使用这些状态。

### 定义 Store

在一个 store 中，你可以将多个 slice 组合在一起来配置全局状态（在文件 `store.ts` 中）：

```
import { configureStore } from '@reduxjs/toolkit'
import bookListReducer from './bookListSlice';
const store = configureStore({
reducer: {
list: bookListReducer
}
});
export default store;
```

这段代码演示了如何使用 `@reduxjs/toolkit` 配置和设置 Redux store。我们对代码进行分解：

1.  `configureStore` 函数从 `@reduxjs/toolkit` 中导入。它用于创建和配置 Redux store。

2.  `bookListReducer`（从 `'./bookListSlice'` 导入）作为 reducer 对象中 `"app"` 键的 reducer 传入。

3.  调用 `configureStore` 函数并传入配置了 reducer 的对象来创建 Redux store。

通过以这种方式配置 store，Redux store 被设置好，并在 `"app"` 键下拥有一个单一的 reducer（`bookListReducer`）。

同时，我们还需要导出这些类型供 React 组件引用，以便在整个应用程序中类型安全地使用 Redux store 和 actions：

```
export type RootState = ReturnType
export type AppDispatch = typeof store.dispatch;
```

一旦配置好 store，我们就可以在应用程序的根目录中使用它。这意味着除了在前一章中介绍的 Router 之外，我们将使用 `react-redux` 中的 `Provider` 包裹整个应用程序。Provider 唯一必需的 prop 就是 store，这样所有子节点都可以通过 hooks 访问 store：

```
import { Provider } from "react-redux";
import store from "./store";
const root = ReactDOM.createRoot(
document.getElementById('root') as HTMLElement
);
root.render(

);
```

太棒了，现在我们所有必要的部分都准备好了。我们的应用程序目前仍在运行，hooks 正在被使用，并且定义了一个空的 store。所有测试也都能通过。

### 迁移应用程序

在将 Redux 集成到我们的容器组件之前，我们需要对测试进行一些修改。这是因为组件中使用的 hooks 依赖于访问一个 provider 来访问状态：

```
import { Provider } from "react-redux";
import store from "./store";
const customRender = (component: JSX.Element) => {
return {
...render(

{component}

)
}
}
```

并且 `App.test.tsx` 将被更新为：

```
it('renders bookish', () => {
customRender();
const heading = screen.getByText(/Bookish/i);
expect(heading).toBeInTheDocument();
});
```

### 图书列表容器

```
import { useDispatch, useSelector } from "react-redux";
import { fetchBooks } from "../bookListSlice";
import type { AppDispatch, RootState } from "../store";
const BookListContainer = () => {
const { term, setTerm } = useBooks();
const { books } = useSelector((state: RootState) => ({
books: state.list.books,
}));
const dispatch = useDispatch();
useEffect(() => {
dispatch(fetchBooks(""));
}, [dispatch]);
return (

);
};
export default BookListContainer;
```

更新后的代码片段展示了使用 Redux 和 React 的 `BookListContainer` 组件：

- 使用 `useSelector` 钩子从 Redux store 中选择 `books` 状态。选中的状态被赋值给 `books` 变量。

- 使用 `useDispatch` 钩子获取 dispatch 函数，并传入 `AppDispatch` 类型。

- 使用 `useEffect` 钩子创建一个副作用，以空字符串作为 term 来 dispatch `fetchBooks` action。这将在组件挂载时触发异步 action 来获取图书。

注意，来自 `react-redux` 的 `useSelector` 钩子允许 React 组件从 Redux store 中选择和检索特定数据。它会自动订阅所选数据的变更，并在数据发生更改时触发重新渲染。

上述代码混合使用了 `useBooks` 钩子和 `useSelector`，由于我们已经将逻辑从钩子迁移到了 Redux，这种情况应该避免。

### 优化 SearchBox

`SearchBox` 组件的修改略有不同。我们需要从 `SearchBox` 触发 `setTerm` 动作，因此这相当于让 `SearchBox` 了解外部世界的存在。

我们应该先考虑修改测试。让我们定义一个 `mockStore`，这样我们就可以向其 `dispatch` 动作，并验证 `state`：

```
import { configureStore } from "@reduxjs/toolkit";
import bookListReducer from "../bookListSlice";
const mockStore = configureStore({
reducer: {
list: bookListReducer,
},
});
```

然后在每个测试中，我们将`SearchBox`组件包裹在传入`mockStore`的Provider中：

```
it("renders input", () => {
const mockStore = configureStore({
reducer: {
list: bookListReducer,
},
});
render(
<Provider store={mockStore}>
<SearchBox />
</Provider>
);
const input = screen.getByRole("textbox");
act(() => {
userEvent.type(input, "domain");
});
const state = mockStore.getState();
expect(state.list.term).toEqual("domain");
});
```

现在确保`SearchBox`正在使用我们新的Redux来触发reducers：

```
const SearchBox = () => {
const dispatch = useDispatch();
const performSearch = (event: any) => {
const value = event.target.value;
if (value && value.trim().length === 0) {
return;
}
dispatch(setTerm(value));
dispatch(fetchBooks(value));
};
return (
<div>
<input
type="text"
placeholder="Search for books"
onChange={performSearch}
/>
</div>
);
};
```

注意这里，当关键字非空时，我们将dispatch两个动作：`setTerm`和`fetchBooks`。`fetchBooks`是一个异步动作，如前所述，Redux将处理这一切，并相应地控制`loading`和`error`。

### 测试独立的Reducers

你可能已经注意到，之前的测试类似于集成测试，因为它们与应用程序的各个组件交互，包括状态管理、UI组件和reducers。然而，在某些场景下，你可能更倾向于关注更低层级的测试，特别是单元测试。

在这些情况下，重点在于测试reducers内部的逻辑，而不考虑UI方面：

```
import bookListReducer, { setTerm } from "./bookListSlice";
describe("bookListReducer", () => {
const initialState = {
term: "",
books: [],
loading: false,
error: false,
};
it("should handle setTerm action", () => {
const action = setTerm("Refactoring");
const newState = bookListReducer(initialState, action);
expect(newState.term).toEqual("Refactoring");
});
});
```

这个测试用例确保了`bookListReducer`通过使用提供的payload更新状态中的`term`属性，从而正确处理`setTerm`动作。

### Book Details Slice

类似于book list slice，我们可以为书籍详情定义一个独立的slice：

```
export const fetchBookDetails = createAsyncThunk(
"bookDetails/fetch",
async (id) => {
const response = await axios.get(`http://localhost:8080/books/${id}`);
return response.data;
}
);
```

此外，我们还需要定义slice的数据类型以及slice本身：

```
type BookDetailType = {
book: Book;
loading: boolean;
error: boolean;
};
const initialState: BookDetailType = {
book: {
id: 0,
name: "",
},
loading: false,
error: false,
};
const bookDetailsSlice = createSlice({
name: "bookDetails",
initialState: initialState,
reducers: {},
extraReducers: (builder) => {
builder
.addCase(fetchBookDetails.pending, (state) => {
state.loading = true;
state.error = false;
})
.addCase(fetchBookDetails.fulfilled, (state, action) => {
state.book = action.payload;
state.loading = false;
})
.addCase(fetchBookDetails.rejected, (state, action) => {
state.loading = false;
state.error = true;
});
},
});
```

一旦我们定义并导出reducers，就可以在`store.ts`中将这两个reducers合并在一起：

```
import { configureStore } from '@reduxjs/toolkit'
import bookListReducer from './bookListSlice';
import bookDetailsReducer from './bookDetailSlice';
const store = configureStore({
reducer: {
list: bookListReducer,
detail: bookDetailsReducer
}
});
```

相应的`BookDetailsContainer`组件将被修改为类似这样：

```
const BookDetailContainer = () => {
const { id = "" } = useParams();
const { book } = useSelector((state: RootState) => ({
book: state.detail.book,
}));
const dispatch = useDispatch();
useEffect(() => {
dispatch(fetchBookDetails(id));
}, [dispatch]);
return <div>{/* Book details UI */}</div>;
};
export default BookDetailContainer;
```

### 你需要一个状态管理库吗？

在考虑你的应用是否需要状态管理库时，评估状态管理需求的复杂性至关重要。像Redux这样的状态管理库对于具有复杂状态交互的大型应用程序非常有用，在这些应用中，维护数据一致性和跨多个组件管理状态变得具有挑战性。

如果你的应用程序涉及需要被多个组件访问和修改的共享状态，或者你发现自己需要通过多个组件层级传递props，那么状态管理库可以帮助简化你的代码并提高可维护性。

状态管理库在处理诸如缓存数据、管理全局应用状态、处理异步操作或实现撤销/重做功能等场景时表现出色。这些库提供了以可预测和集中的方式组织、更新和访问状态的工具和模式。

另一方面，对于状态需求较简单的小型应用程序，引入状态管理库可能会增加不必要的复杂性。React内置的状态管理能力，如组件状态和`Context`，可能就足以满足状态管理需求。

对于像Bookish这样的应用程序，正如我们目前所展示的，状态管理库可能不是必需的。利用hooks，最多加上`Context` API，就能提供足够的状态管理能力。然而，当需求出现时，理解使用状态管理库的优势和考虑因素，以及如何有效测试应用中的相关组件，是至关重要的。

许多遗留系统目前使用Redux作为其状态管理方案，并通过全面的测试覆盖提供了宝贵的错误防护。虽然Redux是一个强大的工具，但根据项目的具体需求和复杂性来评估其实现是否合理是很重要的。通过权衡利弊，你可以就何时何地使用像Redux这样的状态管理库做出明智的决策。

## 摘要

在本章中，我们成功地将Redux集成到应用中，用Redux状态管理取代了`useBooks`自定义Hook。这一转变使我们能够更高效地集中管理和控制应用状态。

我们重构了 `SearchBox` 和 `BookListContainer` 组件，使其通过 `useSelector` 和 `useDispatch` Hook 分发动作并访问状态，从而使用 `Redux`。这种重构改善了代码库的整体组织结构和可维护性。

此外，我们通过编写全面的测试来确保 `Redux` 实现的可靠性。通过覆盖各种场景，我们验证了动作、`Reducer` 和状态管理逻辑的正确运行。所有测试均顺利通过，这让我们对应用的稳定性充满信心。

通过采用 `Redux`，我们获得了一种更加结构化和可扩展的状态管理方法。分离组件与状态管理逻辑的职责，带来了更简洁的代码和更高的可维护性。借助 `Redux`，我们可以自信地处理复杂的状态变化，并在 React 应用中提供更好的用户体验。

总之，我们成功地将 `Redux` 集成到项目中，重构了组件以使用 `Redux` 状态管理，并通过全面的测试验证了我们的实现。有了坚实的 `Redux` 基础，我们的应用现在已准备好应对复杂的状态需求，并适应未来的发展与增强。