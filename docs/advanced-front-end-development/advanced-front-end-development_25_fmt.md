# React Context API

`React Context API` 是一个内置解决方案，允许开发者在组件之间共享状态，而无需手动传递 props。Context 提供了一种将数据“广播”给子组件的方式，简化了全局状态的管理过程。Context 是 React 中的一种机制，使组件能够共享主题、用户数据或应用设置等值，而无需显式传递 props。它由三个主要部分组成：`createContext`、`Provider` 和 `useContext`。

要创建 context，请使用 `createContext` 方法，该方法返回一个 `Provider` 和一个 `Consumer`。`Provider` 包裹组件以提供数据，而 `useContext` 允许子组件访问共享数据。清单 10-1 中的示例展示了如何使用 `useContext` Hook 来使用 Context。

```jsx
// ThemeProvider.jsx
import React, { createContext, useContext, useState } from 'react';
const ThemeContext = createContext();
const ThemeProvider = ({ children }) => {
const [theme, setTheme] = useState('light');
return (
<ThemeContext.Provider value={{ theme, setTheme }}>
{children}
</ThemeContext.Provider>
);
}
const ThemedButton = () => {
const { theme, setTheme } = useContext(ThemeContext);
return (
<button onClick={() => setTheme(theme === 'light' ? 'dark' : 'light')}>
Current Theme: {theme}
</button>
);
}
const App = () => {
return (
<ThemeProvider>
<ThemedButton />
</ThemeProvider>
);
}
// Listing 10-1
// Using Context with useContext Hook
```

在这个例子中，`ThemeContext` 使用 `createContext` 方法创建，它建立了一个 context，用于在多个组件之间共享当前主题状态（亮色或暗色）等数据。`ThemeProvider` 组件用 `ThemeContext.Provider` 包裹子组件，并将主题状态（`theme`）和更新函数（`setTheme`）作为 context 值提供。这样一来，provider 内的任何子组件都可以访问和修改共享状态，而无需通过多层显式传递 props，从而解决了`属性透传`的问题。

`useContext` Hook 简化了子组件中访问 context 的过程。在 `ThemedButton` 组件中，我们使用 `useContext(ThemeContext)` 来直接获取主题值和 `setTheme` 函数。当按钮被点击时，`setTheme` 函数会在“亮色”和“暗色”主题之间切换状态。当状态更新时，React 会自动重新渲染所有消费该 context 的组件，确保 UI 无缝地反映当前主题。

这种方法展示了 `React Context 的强大能力`，无需外部库即可进行全局状态管理，使其非常适合主题切换、用户认证或共享简单的应用全局数据等场景。通过将组件包裹在 context provider 中，并使用 `useContext` Hook 访问共享状态，开发者可以创建更简洁、更易于维护的代码，而无需不必要的属性传递。

## Redux Toolkit 简介

Redux Toolkit 是 `Redux` 的官方现代化工具集，以最少的样板代码简化了状态管理。与原生 Redux 不同，Redux Toolkit 简化了创建 reducer、管理 actions 和设置 store 等常见任务。

Redux Toolkit 是一个工具集合，帮助高效管理全局状态。它提供了 `createSlice`（用于 reducer 和 actions）、`configureStore`（用于创建 store）等抽象，以及 `useSelector` 和 `useDispatch` 等 hook，用于将状态连接到组件。

### Redux Toolkit 的核心特性

1. `createSlice`：将 reducer 和 actions 合并为一个函数

2. `configureStore`：通过内置中间件简化 store 的创建

3. `createAsyncThunk`：管理 API 调用等异步操作

Redux Toolkit 通过减少样板代码并提供现代工具来有效管理全局状态，从而简化了 React 应用中的状态管理。设置过程包括几个关键步骤：安装、创建 slice、配置 store，以及将 store 集成到 React 应用中。让我们逐步分解。

**步骤 1：安装 Redux Toolkit 和 React-Redux**

第一步是安装所需的依赖项，如清单 10-2 所示。Redux Toolkit 提供状态管理的核心功能，而 react-redux 允许 React 组件连接到 Redux store。运行清单 10-2 中的命令。

```bash
npm install @reduxjs/toolkit react-redux
# Listing 10-2
# Install Dependencies
```

此命令会安装 Redux Toolkit 和 react-redux 库，这对于将 store 连接到 React 应用至关重要。

**步骤 2：创建 Slice**

一个 `slice` 代表应用状态的一个逻辑片段，如清单 10-3 所示，它将状态结构、reducer 逻辑和 action 创建者组合到一个可管理的单元中。Redux Toolkit 的 `createSlice` 简化了这一过程。

```javascript
import { createSlice } from '@reduxjs/toolkit';
const initialState = {
cart: [],
};
const cartSlice = createSlice({
name: 'cart', // Slice name
initialState, // Initial state
reducers: {
addItem: (state, action) => {
state.cart.push(action.payload); // Add item to cart
},
removeItem: (state, action) => {
state.cart = state.cart.filter((item) => item.id !== action.payload.id); // Remove item
},
},
});
// Export actions and reducer
export const { addItem, removeItem } = cartSlice.actions;
export default cartSlice.reducer;
// Listing 10-3
// Creating a Slice
```

在此示例中，`createSlice` 函数通过将状态、actions 和 reducer 逻辑都放在一处来简化状态管理。`initialState` 定义了 slice 的默认结构，其中 `cart` 被初始化为一个空数组，以表示空的购物车。`reducers` 字段包含操作状态的逻辑。具体来说，`addItem` reducer 将一个新项目推入 `cart` 数组，从而有效地将其添加到状态中。类似地，`removeItem` reducer 过滤 `cart` 数组，以移除与给定 `id` 匹配的项目，确保项目被高效移除。最后，actions（`addItem` 和 `removeItem`）和 reducer 被导出。actions 允许组件触发状态更新，而 reducer 无缝集成到 Redux store 中进行全局状态管理。这种方法使得状态逻辑简洁、可复用且易于维护。

**步骤 3：配置 Store**

`store` 是管理全局状态的地方。Redux Toolkit 提供了 `configureStore` 函数，该函数简化了 store 的创建，并包含了用于开发的默认中间件，如清单 10-4 所示。

```
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './cartSlice';
const store = configureStore({
reducer: {
cart: cartReducer, // Add the cart slice to the store
},
});
export default store;
```

`configureStore`函数简化了在 Redux 应用中组合所有切片（slice）的 reducer 的过程。在此示例中，从`cartSlice`导出的`cartReducer`被集成到 store 中，并分配给`cart`键。这使得`cart`切片能够管理其对应的那部分应用状态。配置好的 store 随后被导出，以便提供给 React 应用，从而使组件能够无缝地访问和交互全局状态。

## 步骤 4：将 Store 提供给 React 应用

为了使 Redux store 对 React 应用中的所有组件可用，store 被传递给来自`react-redux`库的`Provider`组件。`Provider`包裹应用的根组件，允许子组件访问全局状态，如列表 10-5 所示。

```
import React from 'react';
import { Provider } from 'react-redux';
import store from './store';
import App from './App';
function Root() {
return (

);
}
export default Root;
```

`Provider`组件包裹根`App`组件，并将 Redux store 作为一个属性（prop）接收。这种设置确保 store 对应用内的所有组件都可用。通过这样做，组件可以使用`useSelector`钩子访问全局状态，并使用`useDispatch`钩子派发动作来更新状态，从而实现整个应用的无缝状态管理。

## 将 Redux Toolkit 与 React 组件连接

Redux Toolkit 通过`react-redux`库与 React 无缝集成。它提供了诸如`useSelector`（用于访问状态）和`useDispatch`（用于触发动作）之类的钩子，并且`createSlice`函数将 reducer 逻辑和动作集中在一个地方，如列表 10-6 所示。

```
import { createSlice, configureStore } from '@reduxjs/toolkit';
import { Provider, useSelector, useDispatch } from 'react-redux';
// Define a slice
const counterSlice = createSlice({
name: 'counter',
initialState: { value: 0 },
reducers: {
increment: (state) => { state.value += 1; },
decrement: (state) => { state.value -= 1; },
},
});
// Configure store
const store = configureStore({ reducer: { counter: counterSlice.reducer } });
// Counter component
const Counter = () => {
const count = useSelector((state) => state.counter.value);
const dispatch = useDispatch();
return (

 dispatch(counterSlice.actions.decrement())}>-
{count}
 dispatch(counterSlice.actions.increment())}>+

);
}
// App component
const App = () => {
return (

);
}
```

在此示例中，`createSlice`函数用于定义状态和动作，例如用于管理应用状态的`increment`和`decrement`，使其结构清晰。`useSelector`钩子允许组件从 Redux store 中检索当前状态值，确保组件保持与最新状态同步。同时，`useDispatch`钩子提供了一种派发动作的方式，例如触发`increment`或`decrement`来更新状态。这些钩子共同将组件与 Redux store 无缝连接起来，实现了高效的状态管理和响应性。

## 比较 Context API 与 Redux Toolkit

虽然 Context API 和 Redux Toolkit 都可以管理全局状态，但它们服务于不同的目的。Context API 适用于简单的用例，如主题、身份验证或小型应用。另一方面，Redux Toolkit 更适合需要结构化状态管理、高级调试和中间件支持的复杂应用。图 10-1 展示了它们在设置复杂度、调试工具、样板代码和用例方面的比较。

![](img/637644_1_En_10_Fig1_HTML.jpg)

一个比较 Context API 和 Redux Toolkit 在四个特性上的表格。在设置复杂度方面，Context API 较低，而 Redux Toolkit 适中。在样板代码方面，Context API 最少，而 Redux Toolkit 结构性更强。调试工具方面，Context API 有限，而 Redux Toolkit 广泛，包括 Redux DevTools。Context API 的最佳用例是带有局部状态的简单应用，而 Redux Toolkit 适用于带有全局状态的复杂应用。

**图 10-1** Context API 与 Redux Toolkit 的比较

## 状态管理的最佳实践

有效的状态管理对于构建可扩展和可维护的 React 应用至关重要。React Context API 是处理轻量级状态需求的绝佳选择，例如主题、身份验证或跨组件共享用户偏好。它允许在无需 Redux 复杂性的情况下实现无缝的全局状态共享，使其非常适合中小型功能。然而，对于具有复杂状态需求的较大应用，强烈推荐使用 Redux Toolkit。其结构化的方法、更少的样板代码以及诸如`createSlice`和`createAsyncThunk`等特性简化了 reducer 和异步逻辑的管理，使其成为企业级应用的有力工具。

为了优化性能，保持状态规范化非常重要，确保相关数据存储在单一数据源中，而不是在状态中重复存储。这可以避免冗余并使更新更高效。此外，将状态拆分为逻辑切片——每个切片代表一个不同的领域或特性，例如`cart`、`user`或`products`——可以使 reducer 保持模块化并易于管理。在获取数据或与 API 同步状态时，始终使用像`useEffect`这样的钩子或订阅来确保状态与服务器保持一致。遵循这些最佳实践可以确保您的状态管理策略高效、可维护，并且同样适用于简单和复杂的应用。

## 示例：使用 Redux Toolkit 构建购物车

在这个实践示例中，我们将创建一个功能齐全的购物车应用，它使用 Redux Toolkit 来管理购物车的状态。购物车将支持添加、删除和更新商品的动作，而用户界面将动态地反映这些变化。Redux Toolkit 通过将状态、动作和 reducer 组合成切片（slice），简化了状态管理，从而实现了清晰、有组织的代码。让我们逐步了解这个示例，演示如何使用 Redux Toolkit 高效地管理购物车状态，以及它如何与 React 组件交互。

### 步骤 1：定义购物车切片

使用 Redux Toolkit 的`createSlice`，我们定义一个状态切片来管理购物车。这个切片将包含一个`initialState`以及用于诸如`addItem`、`removeItem`和`updateItemQuantity`等动作的 reducer，如列表 10-7 所示。

# 使用 Redux Toolkit 管理购物车状态

## 步骤 1：创建切片

```javascript
import { createSlice } from '@reduxjs/toolkit';
const initialState = {
cart: [],
};
const cartSlice = createSlice({
name: 'cart',
initialState,
reducers: {
addItem: (state, action) => {
state.cart.push(action.payload); // 添加新商品
},
removeItem: (state, action) => {
state.cart = state.cart.filter((item) => item.id !== action.payload.id); // 根据 ID 移除商品
},
updateItemQuantity: (state, action) => {
const item = state.cart.find((item) => item.id === action.payload.id);
if (item) {
item.quantity = action.payload.quantity; // 更新数量
}
},
},
});
export const { addItem, removeItem, updateItemQuantity } = cartSlice.actions;
export default cartSlice.reducer;
```

`Listing 10-7 创建切片`

这里，`createSlice`函数定义了购物车的状态和动作。`addItem` reducer 向购物车添加一个新商品，`removeItem`根据其唯一 ID 移除一个商品，`updateItemQuantity`更新现有商品的数量。稍后，组件将派发这些动作来修改状态。

## 步骤 2：配置 Store

我们配置 Redux store 并添加 `cartSlice` reducer，如代码清单 10-8 所示。

```javascript
import { configureStore } from '@reduxjs/toolkit';
import cartReducer from './cartSlice';
const store = configureStore({
reducer: {
cart: cartReducer,
},
});
export default store;
```

`代码清单 10-8 配置 Store`

`configureStore` 函数会合并 reducer 并设置 Redux store。此处，`cartReducer` 负责管理与购物车相关的状态，并无缝集成到全局 store 中。

## 步骤 3：向应用程序提供 Store

使用 `react-redux` 中的 `Provider` 组件将 Redux store 提供给 React 应用程序，如代码清单 10-9 所示。

```javascript
import React from 'react';
import { Provider } from 'react-redux';
import store from './store';
import App from './App';
const Root = () => {
return (

);
}
export default Root;
```

`代码清单 10-9 向应用程序提供 Store`

`Provider` 组件包裹着根组件 `App`，并将 store 作为 prop 传递。这确保了应用程序中的所有组件都可以访问 Redux 状态并分发 action。

## 步骤 4：构建购物车组件

购物车组件与 Redux store 进行交互以显示购物车中的商品，它使用 `useSelector` 访问状态，并使用 `useDispatch` 分发 action，如代码清单 10-10 所示。购物车组件的输出如图 10-2 所示，展示了商品如何显示，以及用于更新和删除商品的控制按钮。

![img/637644_1_En_10_Fig2_HTML.jpg](img/637644_1_En_10_Fig2_HTML.jpg)

一个数字购物车界面，显示两个标记为“New Product”的商品。第一件商品数量为 6，第二件商品数量为 4。每个商品条目都包含蓝色的“增加”按钮和红色的“移除”按钮，用于调整数量。一个绿色的“添加商品”按钮位于商品列表上方。

`图 10-2 使用 Redux 状态管理的购物车组件`

```javascript
import React from "react";
import { useSelector, useDispatch } from "react-redux";
import { addItem, removeItem, updateItemQuantity } from "../../store/cartSlice";
import "./ShoppingCart.css";
const ShoppingCart = () => {
const cart = useSelector((state) => state.cart.cart);
const dispatch = useDispatch();
const handleAddItem = () => {
const newItem = { id: Date.now(), name: "New Product", quantity: 1 };
dispatch(addItem(newItem));
};
const handleRemoveItem = (id) => {
dispatch(removeItem({ id }));
};
const handleUpdateQuantity = (id, quantity) => {
dispatch(updateItemQuantity({ id, quantity }));
};
return (

Shopping Cart

Add Item

{cart.map((item) => (

{item.name}
Quantity: {item.quantity}

 handleUpdateQuantity(item.id, item.quantity + 1)}
>
Increase

 handleRemoveItem(item.id)}
>
Remove

))}

);
};
export default ShoppingCart;
```

`代码清单 10-10 购物车组件`

`useSelector` 钩子是一个关键工具，用于访问由 Redux 管理的当前状态。在此示例中，它获取购物车状态，使组件能够动态渲染购物车中的商品列表。`useDispatch` 钩子与之相辅相成，提供了一种机制来分发用于更新状态的 action。例如，`handleAddItem` 函数利用 `useDispatch` 向购物车添加新商品，`handleRemoveItem` 根据商品的唯一 ID 移除商品，而 `handleUpdateQuantity` 则修改购物车中现有商品的数量。这些钩子共同实现了组件与 Redux store 之间的无缝交互。此外，`cart.map` 函数遍历购物车数组，渲染每个商品及其对应的操作按钮（例如，移除或更新数量）。这种集成确保了 UI 能够及时响应并有效反映最新的状态变化。

此示例展示了 Redux Toolkit 在管理应用程序状态方面的强大功能和简便性。通过将状态组织成切片，并使用 `useSelector` 和 `useDispatch` 等钩子将其与 React 组件连接起来，Redux Toolkit 消除了样板代码，并为状态管理提供了一种清晰、结构化的方法。购物车示例说明了 Redux Toolkit 如何使构建可扩展、可维护的 React 应用程序变得简单。

## 本章小结

在本章中，我们探讨了使用 `React Context API` 和 `Redux Toolkit` 在 React 中进行状态管理，这两种多功能工具都能解决管理局部和全局状态的挑战。Context API 为跨组件简单数据共享提供了一种轻量级解决方案，消除了属性逐层传递的需要。对于更复杂的应用程序，Redux Toolkit 作为一个强大而高效的框架脱颖而出，它通过 `createSlice`、`configureStore` 以及 `useSelector` 和 `useDispatch` 等钩子简化了状态管理。

我们演示了 Redux Toolkit 的设置，包括创建切片、配置 Redux store，以及使用 `Provider` 组件将 store 连接到 React 组件。通过构建一个购物车的实用示例，我们展示了 Redux Toolkit 如何通过添加、移除和更新购物车中商品的 action 来高效处理状态更新，从而确保 UI 的响应性和一致性。

此外，还讨论了一些最佳实践，包括保持状态规范化、将其拆分为逻辑切片，以及根据应用程序的复杂性选择合适的状态管理工具。这些指导原则确保了 React 应用程序的可维护性和可扩展性。

在下一章中，我们将重点介绍表单中用户输入的管理、验证逻辑的实现，以及使用受控组件和`Formik`、`React Hook Form`等库来确保流畅的用户体验。