# 20. 构建真实世界的零售商店应用

欢迎来到本书的最后一章，我们将通过一个激动人心的动手项目将所有知识融会贯通！在本章中，我们将构建一个**功能性零售应用**，演示您在本书中学到的概念如何在真实场景中协同工作。

此应用模拟了一个简单的电子商务平台，包含以下功能：
*   供用户浏览的**产品目录**
*   提供每件商品更多信息的**产品详情页面**
*   供用户添加、查看和管理所选商品的**购物车**
*   用户可使用模拟支付网关进行支付的**结账流程**

为此，我们将使用：
*   **React Router** 创建流畅的导航体验。
*   **Redux** 处理应用状态，例如管理购物车。
*   **Stripe** 在测试模式下集成模拟支付系统。

为了避免因代码库庞大而不知所措，我们将逐步讲解每个功能。您将学习如何设计可复用的组件、管理应用范围的状态，以及处理不同页面间的导航。在此过程中，我们还将讨论组织和构建代码的最佳实践。

对于那些渴望深入探索的读者，此应用的**完整源代码**可在我们的 GitHub 仓库中找到。您可以使用它进行实验、扩展功能，并探索本章可能未明确涉及的所有细节。

到本章结束时，您将拥有一个功能完整的零售应用，并更深入地理解如何在实际项目中运用 React 概念。让我们开始构建一些精彩的东西吧！

## 项目设置

为了构建我们的零售应用，我们需要设置项目环境、安装所需的依赖项并组织文件夹结构。请按照以下步骤为我们的应用做好准备。

1.  **初始化项目**

    我们将使用 `create-react-app` 快速搭建 React 项目。在终端中运行代码清单 20-1 所示的命令。

    ```
    npx create-react-app retail-app
    cd retail-app
    ```

    此命令会创建一个名为 `retail-app` 的新文件夹，其中包含 React 应用程序的所有样板代码。

    **注意：** 确保您的系统已安装 Node.js 和 npm（或 Yarn）。您可以通过运行 `node -v` 和 `npm -v` 来验证。

2.  **安装所需的依赖项**

    为了添加路由、状态管理和支付集成，请安装代码清单 20-2 中的依赖项。

    ```
    npm install react-router-dom redux react-redux @stripe/stripe-js @stripe/react-stripe-js
    ```

    `react-router-dom` 库用于在我们的应用中实现页面间的无缝导航，允许用户在产品列表、详情、购物车和结账流程之间切换。为了管理应用范围的状态，特别是针对购物车等功能，我们将使用 `redux` 以及 `react-redux`，后者提供了将 Redux 与 React 集成的绑定。此外，为了模拟支付系统，我们将使用 `@stripe/stripe-js` 和 `@stripe/react-stripe-js`，它们有助于在测试模式下集成 Stripe 的支付网关。

### 文件夹结构

为了保持项目的组织性和可扩展性，我们将按如下所示构建它。此结构将可复用的组件、页面、状态管理（Redux 切片）和数据分别放入不同的目录，如图 20-1 所示。

![](img/637644_1_En_20_Fig1_HTML.jpg)

图中展示了一个 Web 开发项目的目录结构。它包含以下文件夹：`components`、`pages`、`redux`、`data` 和 `utils`。列出的文件有 `App.js`、`index.js` 和 `styles.css`。

图 20-1 文件夹结构

*   `components/`：包含可复用的 UI 组件。这些是独立的构建块，例如用于显示单个产品信息的 `ProductCard`、`CheckoutForm` 和 `NavBar`。
*   `pages/`：包含页面级组件，例如 `HomePage`、`ProductDetailsPage`、`CartPage`、`CheckoutPage` 和 `ConfirmationPage`。每个组件都代表了应用中的一个路由。
*   `redux/`：包含用于管理全局状态（如购物车）的 Redux 切片。
*   `data/`：存放我们将在应用中展示的产品的静态模拟数据。这避免了对后端或数据库的需求。
*   `utils/`（可选）：如有需要，可在此添加辅助函数，例如格式化工具。

### 为什么采用这种结构？

这种文件夹结构旨在促进可复用性和可扩展性：
*   **模块化组织**：每个文件夹都有明确的用途，便于在应用增长时定位和管理文件。
*   **关注点分离**：组件、状态管理和静态数据相互隔离，以提高可维护性。
*   **未来的可扩展性**：如果添加了新功能，例如用户身份验证，可以轻松地容纳它们，而无需重构。

## 添加模拟数据

为了模拟零售应用中的产品列表，我们将使用存储在单独文件中的本地模拟数据。这种方法使我们能够专注于构建和展示应用的功能，而无需后端或数据库。

### 创建模拟数据文件

1.  **创建 `data` 文件夹：**

    在 `src` 目录下，创建一个名为 `data` 的文件夹来存放我们的模拟数据。

2.  **创建 `products.js` 文件：**

    在 `data` 文件夹内，创建一个名为 `products.js` 的文件，并添加以下代码：

    ```
    const products = [
    { id: 1, name: "Laptop", price: 999, image: "/images/laptop.jpg" },
    { id: 2, name: "Phone", price: 499, image: "/images/phone.jpg" },
    { id: 3, name: "Headphones", price: 199, image: "/images/headphones.jpg" },
    { id: 4, name: "Smart Watch", price: 299, image: "/images/smart-watch.jpg" },
    { id: 5, name: "Tablet", price: 399, image: "/images/tablet.jpg" },
    { id: 6, name: "Gaming Console", price: 499, image: "/images/gaming-console.jpg" },
    { id: 7, name: "Wireless Mouse", price: 49, image: "/images/wireless-mouse.jpg" },
    { id: 8, name: "Bluetooth Speaker", price: 149, image: "/images/bluetooth-speaker.jpg" },
    { id: 9, name: "External Hard Drive", price: 89, image: "/images/external-hard-drive.jpg" },
    { id: 10, name: "Camera", price: 599, image: "/images/camera.jpg" },
    ];
    export default products;
    ```

该模拟数据为每个产品包含几个关键属性。`id` 作为唯一标识符，确保应用内每个产品都能被单独引用和管理。`name` 表示产品名称，使用户易于识别。`price` 以美元为单位指定产品成本，为客户提供必要信息。最后，`image` 属性指向产品图片的文件路径，这些图片将存储在`public/images`文件夹中。这确保了应用能够在显示产品详情的同时，展示产品的可视化图像。

## 组织产品图片

为了在应用中显示产品图片，请将所有图片文件存储在`public/images`目录下。确保以下图片文件已保存在该目录中：
-   `laptop.jpg`
-   `phone.jpg`
-   `headphones.jpg`
-   `smart-watch.jpg`
-   `tablet.jpg`
-   `gaming-console.jpg`
-   `wireless-mouse.jpg`
-   `bluetooth-speaker.jpg`
-   `external-hard-drive.jpg`
-   `camera.jpg`

`public`文件夹可从应用的根目录访问，这使得产品数组中的图片路径（例如`/images/laptop.jpg`）无需额外配置即可生效。这种结构确保了产品图片易于访问，并能在整个应用中无缝显示。

### 模拟数据在应用中的作用

该模拟数据将用于：
-   填充**首页**上的产品列表
-   为**产品详情页**提供详细信息
-   实现将产品添加到购物车的功能

这个简单的静态数据源确保我们可以专注于前端功能开发，同时为未来集成真实 API 等增强功能保持灵活性。在下一节中，我们将使用这些模拟数据构建产品列表页面并显示单个产品卡片。

## 构建核心页面和组件

在本节中，我们将创建零售应用的核心页面和组件：`首页`、`产品卡片组件`和`产品详情页`。这些构成了我们应用的基础，允许用户浏览产品、查看详情，并为结账流程做准备。

### 产品页（首页）

`首页`是应用的入口，用户可以在网格布局中浏览所有可用产品。该页面使用可复用的 `ProductCard` 组件动态渲染每个产品。我们使用从模拟数据导入的 `products` 数组来列出所有产品。通过使用 `map()` 函数遍历该数组，每个产品作为 `props` 传递给 `ProductCard` 组件。网格布局使用 Tailwind CSS 进行样式设计，以实现视觉上吸引人的排列效果。清单 20-3 展示了`首页`的实现。

```javascript
import React from "react";
import products from "./data/product";
import ProductCard from "./components/ProductCard";
import Navbar from "./components/NavBar";
const HomePage = () => {
return (

Products
{/* 响应式网格：每行最多 2 个项目 */}

{products.map((product) => (

))}

);
};
export default HomePage;
清单 20-3
首页：src/pages/HomePage.js
```

### 产品卡片

`ProductCard` 组件是一个可复用的构建块，用于显示每个产品的信息。它接收 `product` 对象作为 `prop`，该对象包含产品的 `name`、`price` 和 `image`。该卡片利用这些信息，以美观、标准化的布局渲染产品详情。每个卡片还包含一个“查看详情”按钮，点击可跳转到产品详情页。该组件确保了模块化，使其可以在不同页面（如首页和产品详情页）中重复使用。清单 20-4 展示了 `ProductCard` 组件的实现。

```javascript
import React from "react";
import { Link } from "react-router-dom";
const ProductCard = ({ product }) => {
return (

{/* 产品图片 */}

{/* 产品名称 */}
{product.name}
{/* 价格 */}
${product.price}
{/* 查看详情按钮 */}

View Details

);
};
export default ProductCard;
清单 20-4
产品卡片：src/components/ProductCard.js
```

### 产品详情页

`产品详情页`提供所选产品的详细信息。此页面使用 React Router 的 `useParams` 钩子从 URL 中获取产品 ID。然后搜索 `products` 数组，根据 `id` 找到对应的产品。如果找到产品，则显示其 `name`、`image`、`price` 以及一个“添加到购物车”按钮。如果没有与提供的 ID 匹配的产品，则显示“Product not found”的错误消息。此页面演示了动态路由和条件渲染，是用户体验的重要组成部分。清单 20-5 展示了`产品详情页`的实现。

```javascript
import React from "react";
import { useParams, useNavigate } from "react-router-dom";
import { useDispatch } from "react-redux";
import { addToRetailCart } from "../../store/retailCartSlice";
import { toast } from "react-toastify";
import products from "./data/product";
import Navbar from "./components/NavBar";
const ProductDetailsPage = () => {
const { id } = useParams();
const navigate = useNavigate();
const dispatch = useDispatch();
const product = products.find((p) => p.id === parseInt(id));
if (!product) return Product not found;
const handleAddToCart = () => {
dispatch(addToRetailCart(product));
toast.success(`${product.name} added to cart!`);
};
return (

{/* 产品图片 */}

{/* 产品信息 */}

{product.name} Details

Price: ${product.price}

{/* 按钮 */}

Icon of a shopping cart with a barcode design on the basket, symbolizing online shopping or e-commerce. Shop

navigate(-1)}
className="flex items-center text-blue-500 hover:text-blue-700"
>
← Back

);
};
export default ProductDetailsPage;
清单 20-5
产品详情页：src/pages/ProductDetailsPage.js
```

这些核心页面和组件建立了用于浏览和与产品交互的用户界面。在下一节中，我们将使用 `Redux` 实现购物车功能，以便在应用中管理状态。

## 使用 Redux 进行状态管理

在本节中，我们将使用 `Redux` 在我们的应用中实现状态管理。`Redux` 允许我们管理全局应用状态（例如购物车），从而更轻松地在组件之间共享数据。我们将定义一个用于管理购物车功能的 `Redux` 存储和 `Redux` 切片，并将其连接到我们的 React 应用程序。

### 设置 Redux

要设置 `Redux`，我们需要定义购物车的状态和操作，并将 `Redux` 集成到我们的 React 应用中。

### 1. 创建 Store

清单 20-6 中的 `store.js` 文件将配置 `Redux` store 并合并所有 reducer。当有多个用于管理状态不同部分的 slice 时，这尤其有用。

```javascript
import { configureStore } from '@reduxjs/toolkit';
import retailCartReducer from "./retailCartSlice";
const store = configureStore({
reducer: {
retailCart: retailCartReducer,
},
});
export default store;
清单 20-6
创建 store.js：src/redux/store.js
```

`configureStore` 函数用于创建 `Redux` store，并包含所需的 reducer。在此设置中，`retailCartReducer` 被包含在 `reducer` 对象的 `retailCart` 键下，使得 store 能够管理购物车的状态。通过创建一个专用的 `store.js` 文件，我们建立了一个用于管理所有 reducer 的集中入口点。这种设置简化了状态管理，使得将来添加额外的 slice（例如 `userSlice` 或 `productSlice`）更加容易。这种方法还增强了可扩展性，确保了随着应用复杂性的增加，`Redux` store 仍然易于配置和维护。

### 2. 创建零售 Slice

`retailCartSlice` 将处理所有与购物车相关的操作，例如向购物车添加商品、更新数量和移除商品。这是使用 `Redux` Toolkit 中的 `createSlice` 工具实现的，它简化了状态和操作的管理过程。在 `src/redux` 文件夹中，创建一个名为 `retailCartSlice.js` 的文件，并添加清单 20-7 中所示的代码。

# 购物车 Slice 与 Redux 集成

```javascript
import { createSlice } from '@reduxjs/toolkit';
// 从 localStorage 加载购物车以持久化状态
const loadCartFromStorage = () => {
try {
const cartData = localStorage.getItem("retailCart");
return cartData ? JSON.parse(cartData) : [];
} catch (error) {
console.error("从 localStorage 加载购物车时出错：", error);
return [];
}
};
const initialState = {
retailCart: loadCartFromStorage(), // 专用于零售应用的购物车
};
const retailCartSlice = createSlice({
name: 'retailCart',
initialState,
reducers: {
addToRetailCart: (state, action) => {
const existingItem = state.retailCart.find((item) => item.id === action.payload.id);
if (existingItem) {
existingItem.quantity += 1;
} else {
state.retailCart.push({ ...action.payload, quantity: 1 });
}
localStorage.setItem("retailCart", JSON.stringify(state.retailCart));  // 保存到专用的 localStorage 键
},
removeFromRetailCart: (state, action) => {
state.retailCart = state.retailCart.filter((item) => item.id !== action.payload.id);
localStorage.setItem("retailCart", JSON.stringify(state.retailCart));
},
clearRetailCart: (state) => {
state.retailCart = [];
localStorage.removeItem("retailCart");  // 仅清除零售购物车
},
},
});
export const { addToRetailCart, removeFromRetailCart, clearRetailCart } = retailCartSlice.actions;
export default retailCartSlice.reducer;
```

清单 20-7 购物车 Slice：`src/redux/retailCartSlice.js`

零售购物车 slice 从一个初始状态开始，其中 `items` 数组为空，表示一个空购物车。slice 中的 reducer 处理购物车的主要操作。`addToRetailCart` reducer 向购物车添加一个新商品，如果商品已在购物车中，则增加其数量。另一方面，`removeFromRetailCart` reducer 通过过滤掉指定 ID 的商品来从购物车中移除一个商品。这两个 reducer 确保购物车的状态能够根据用户操作动态管理。最后，从 slice 中导出 `addToRetailCart` 和 `removeFromRetailCart` 操作，使其能够在应用的组件中使用，以便有效地与购物车状态交互。

### 3. 将 Redux 连接到应用

要使用购物车 slice，我们需要设置 Redux store 并将其提供给 React 应用。store 将管理全局状态，并使其对所有组件可访问。按清单 20-8 所示更新 `src/index.js` 文件。

```javascript
import React from "react";
import ReactDOM from "react-dom";
import { Provider } from "react-redux";
import store from "./redux/store";
import App from "./App";
ReactDOM.render(

,
document.getElementById("root")
);
```

清单 20-8 连接 Redux Store：`src/index.js`

Redux store 是使用 `configureStore` 函数创建的，该函数用 `retailCartReducer` 初始化 store。这个 reducer 管理购物车的状态，处理添加或移除商品等操作。为了使 Redux store 在整个应用中可访问，使用了来自 `react-redux` 的 `Provider` 组件。通过用 `Provider` 包裹 `App` 组件，store 被传递给所有子组件，使它们能够无缝地访问和交互全局状态。这种设置确保了跨应用的高效状态管理。

现在 Redux 已经设置完毕，我们可以将购物车功能集成到应用中。在下一节中，我们将构建**购物车页面**，该页面将显示购物车中的商品，并提供更新数量或移除商品的选项。最后，我们将集成结账页面与 Stripe，以模拟支付过程。这将完成我们零售应用的核心功能。

## 使用 Stripe 结账

在本节中，我们将为应用实现一个**结账流程**，使用户能够将商品添加到购物车并进行结账。使用 Stripe 的测试模式，我们将模拟支付功能。最后，我们将创建**购物车页面**、**结账页面**和**结账表单**来处理支付流程。

### 1. 安装 Stripe 依赖项

在集成 Stripe 之前，请确保已安装所需的库。如清单 20-9 所示，这些库支持安全的支付处理和与 Stripe API 的集成。

```bash
npm install @stripe/stripe-js @stripe/react-stripe-js
```

清单 20-9 安装 Stripe 库

该命令会安装核心 Stripe 库（`@stripe/stripe-js`）及其 React 集成库（`@stripe/react-stripe-js`），我们将在构建支付表单时使用它们。

### 2. 购物车页面

**购物车页面**让用户可以在结账前查看已选商品、调整数量以及移除产品。作为将商品加入购物车与最终购买之间的关键步骤，它提升了整体购物体验。在本节中，我们将实现购物车页面，并将其与 **Redux** 集成以高效管理购物车状态。此外，该页面将显示总价并包含一个**结账**按钮，如代码清单 20-10 所示。

# 购物车与结账页面实现

```javascript
import React from "react";
import { useSelector, useDispatch } from "react-redux";
import { removeFromRetailCart, clearRetailCart } from "../../store/retailCartSlice";
import { useNavigate } from "react-router-dom";
const CartPage = () => {
const cart = useSelector((state) => state.retailCart.retailCart);
const dispatch = useDispatch();
const navigate = useNavigate();
const handleRemove = (id) => {
dispatch(removeFromRetailCart({ id }));
};
const handleContinueShopping = () => {
navigate("/example/34/"); // 重定向回产品页面
};
const totalPrice = cart.reduce((total, item) => total + item.price * item.quantity, 0);
return (

Your Cart
{cart.length === 0 ? (

您的购物车是空的。立即开始购物吧！

一个黑白图标，描绘了一角折叠的文档，前面有一个树的符号，代表环保或可持续纸张。 继续购物

) : (

{/* 购物车商品列表 */}

{cart.map((item) => (

{/* 此处添加了固定宽度 */}

{item.name}
数量: {item.quantity}
${(item.price * item.quantity).toFixed(2)}

{/* 移除按钮不再拉伸 */}
 handleRemove(item.id)}
>
白色背景上的黑色“X”符号，通常用于表示关闭或取消操作。 移除

))}

{/* 总价 */}
总计: ${totalPrice.toFixed(2)}
{/* 按钮 */}

 dispatch(clearRetailCart())}
>
垃圾桶图标，带有一条对角线穿过，表示禁止丢弃垃圾。 清空购物车

带手柄的购物袋图标，正面有一个笑脸。 继续购物

 navigate("/example/34/checkout")}
>
一个登录表单，包含标注为“用户名”的用户名字段和标注为“密码”的密码字段。字段下方有一个“登录”按钮。表单背景为简单的单色。 结账

)}

);
};
export default CartPage;
```

代码清单 20-10 购物车页面: `src/pages/CartPage.js`

购物车页面与 Redux 无缝集成，以管理和显示购物车商品。`useSelector` 钩子从 Redux 存储中检索购物车商品列表，确保页面动态反映购物车的当前状态。`useDispatch` 钩子用于派发 `removeFromRetailCart` 动作，使用户能够轻松地从购物车中移除商品。总价通过遍历购物车商品，并使用 `reduce()` 方法累加每个商品的价格与数量的乘积来动态计算，为用户提供准确的总成本。

该页面旨在有效处理购物车的空状态与有商品状态。如果购物车为空，则会显示一条友好的提示消息，以及一个返回产品首页继续购物的链接。如果购物车中有商品，它们将以详细列表的形式呈现，显示产品名称、数量、价格以及移除商品的选项。此外，还提供了一个“结账”按钮，将用户链接到结账页面（`/checkout`），以便他们完成购买。这种结构化设计确保了流畅直观的购物体验。

### 3. 创建结账页面

代码清单 20-11 中的**结账页面**是用户可以查看购物车商品并输入付款详情的地方。它使用 Stripe 的 `Elements` 组件为其子组件（如**结账表单**）提供支付上下文。

```javascript
import React from "react";
import { useSelector } from "react-redux";
import { Elements } from "@stripe/react-stripe-js";
import { loadStripe } from "@stripe/stripe-js";
import CheckoutForm from "./components/CheckoutForm";
const stripePromise = loadStripe("your-stripe-public-key-here");
const CheckoutPage = () => {
const cart = useSelector((state) => state.retailCart.retailCart);
const totalPrice = cart.reduce((total, item) => total + item.price * item.quantity, 0);
return (

结账
总计: ${totalPrice.toFixed(2)}
{/* Stripe Elements 包装器 */}

);
};
export default CheckoutPage;
```

代码清单 20-11 结账页面: `src/page/CheckoutPage.js`

结账页面是支付流程的入口。它使用 `loadStripe` 函数初始化 Stripe，并将支付表单包裹在 `Elements` 组件中，该组件提供了一个安全的 Stripe 上下文。通过将结账表单封装在 Stripe 环境中，我们确保敏感支付详情得到安全处理，并符合行业标准。

### 4. 创建结账表单

代码清单 20-12 中的 **CheckoutForm** 组件处理支付表单和提交逻辑。用户可以使用 Stripe 的 `CardElement` 输入他们的银行卡详情。

```javascript
import React, { useState } from "react";
import { useStripe, useElements, CardElement } from "@stripe/react-stripe-js";
import { useDispatch } from "react-redux";
import { clearRetailCart } from "../../../store/retailCartSlice";
import { useNavigate } from "react-router-dom";
const CheckoutForm = () => {
const stripe = useStripe();
const elements = useElements();
const dispatch = useDispatch();
const navigate = useNavigate();
const [isProcessing, setIsProcessing] = useState(false);
const [message, setMessage] = useState("");
const handleSubmit = async (event) => {
event.preventDefault();
if (!stripe || !elements) {
return;
}
setIsProcessing(true);
// 模拟支付意图（实际应用中应替换为后端 API 调用）
setTimeout(() => {
setIsProcessing(false);
dispatch(clearRetailCart());
navigate("/example/34/confirmation");
}, 2000);
};
return (

输入付款详情
{/* 卡号元素包装器 */}

{/* 支付按钮 */}

{isProcessing ? "处理中..." : "信用卡图标，矩形形状，内部有一个较小的矩形和一条线表示卡号详情。设计简单且为单色。 立即支付"}

{/* 错误消息 */}
{message && {message}}

);
};
export default CheckoutForm;
```

代码清单 20-12 结账表单: `src/components/CheckoutForm.js`

`CheckoutForm` 组件处理用户输入付款详情和提交支付的操作。它使用 Stripe 的 `CardElement` 组件，该组件为信用卡信息提供了一个安全且可定制的输入字段。`useStripe` 和 `useElements` 钩子简化了与 Stripe API 的交互。为了提供更好的用户体验，使用 `isProcessing` 状态在提交期间禁用表单，防止重复支付。图 20-2 展示了购物车页面。

![img/637644_1_En_20_Fig2_HTML.jpg](img/637644_1_En_20_Fig2_HTML.jpg)

购物车界面，显示一台标价 999.00 美元的笔记本电脑，数量为一。商品旁边有一个绿色的“移除”按钮，下方有三个按钮：“清空购物车”、“继续购物”和“结账”。总金额为 999.00 美元。

## 图 20-2 购物车页面图示

## 路由

路由是我们应用的重要组成部分，使用户能够无缝地在不同页面之间导航。在本节中，我们将使用 `React Router` 为我们的应用程序设置路由。这些路由将允许用户访问**首页**、**产品详情页面**，以及稍后的其他页面，如**购物车页面**和**结账页面**。

### 添加路由

为了实现路由功能，我们使用 `react-router-dom` 来为不同组件定义路径。我们将如清单 20-13 所示，在 `src/App.js` 文件中配置路由。

1.  **React Router 设置**

    *   `Router` 组件包裹整个应用并启用路由功能。它确保应用内部定义的路由能够被 `React Router` 正确处理。

2.  **路由**

    *   `Routes` 组件包含所有定义的 `Route` 组件，每个组件都指定了一个路径和要渲染的对应组件。

3.  **首页路由**

    *   `/` 路径链接到 `HomePage` 组件，允许用户在打开应用后立即查看产品列表。

4.  **产品详情路由**

    *   `/product/:id` 路径链接到 `ProductDetailsPage` 组件。其中 `:id` 是一个动态片段，允许 `React Router` 通过 `useParams` 将 URL 中的产品 ID 传递给组件。

5.  **动态导航**

    *   通过这种设置，用户可以通过访问诸如 `/product/1` 的 URL 来导航到特定产品的详情页，其中 `1` 对应产品 ID。

```javascript
import { BrowserRouter as Router, Routes, Route } from "react-router-dom";
import HomePage from "./pages/HomePage";
import ProductDetailsPage from "./pages/ProductDetailsPage";
import CartPage from "./pages/CartPage";
import CheckoutPage from "./pages/CheckoutPage";
const App = () => (

} />
} />
} />
} />

);
export default App;
```

清单 20-13 在 `src/App.js` 中设置路由

## 部署

在本节中，我们将把 React 应用部署到托管服务提供商，使其能够被用户访问。我们将重点介绍如何将应用部署到 Netlify 等流行平台，这些平台为现代 Web 应用提供了无缝集成。

### 1. 构建应用

在部署之前，我们需要创建一个优化过的生产版本的应用。这可以通过以下命令完成。

#### 构建应用

```
npm run build
```

`npm run build` 命令会在项目目录中生成一个 `build` 文件夹，其中包含部署所需的所有静态文件。这些文件包括压缩后的 JavaScript、优化后的 CSS 以及其他准备用于生产环境的资源。确保在构建过程中没有错误非常重要。如果出现任何问题，请仔细检查控制台输出，识别问题所在，并在继续部署之前解决它们。

### 2. 部署到 Netlify

#### 步骤 1：注册/登录 Netlify

*   访问 [Netlify](https://www.netlify.com/)，如果没有账号请创建一个。

*   登录后，进入 Netlify 控制面板。

#### 步骤 2：创建新站点

*   点击“添加新站点”或“从 Git 新建站点”按钮。

*   你可以连接一个 GitHub 仓库，或者手动上传 `build` 文件夹。

#### 步骤 3：手动部署

*   如果你倾向于手动部署：

    1.  将 `build` 文件夹拖放到 Netlify 控制面板中。

    2.  Netlify 会处理这些文件，并为你的应用生成一个唯一的 URL。

#### 步骤 4：配置域名（可选）

*   你可以通过域名设置，为你的应用关联一个自定义域名并将其链接到 Netlify。

### 3. 测试部署后的应用

部署完成后，在浏览器中打开提供的 URL（例如 `https://your-app-name.netlify.app`）并测试应用。确保以下功能正常工作：

*   页面之间导航

*   将商品添加到购物车并更新数量

*   进入结算流程并完成支付模拟

## 总结

恭喜你读完了这本书！我们一起构建了一个功能齐全的零售应用，融合了 React、用于状态管理的 Redux、使用 `React Router` 实现路由，以及使用 Stripe 提供无缝结账体验等核心概念。在整个过程中，我们逐步介绍了创建健壮现代 Web 应用所需的关键步骤，同时强调了 React 开发中的模块化、可扩展性及最佳实践。

如需完整的源代码，可以访问 GitHub 仓库。这个项目仅仅是个开始——你现在已经有了一个坚实的基础可以继续发展。考虑通过添加高级功能来扩展应用，例如产品过滤与排序、实现搜索功能，或者使用 `localStorage` 或后端服务来持久化购物车数据。这些增强功能不仅会改进应用，还将加深你对全栈开发的理解。

感谢你的阅读，我们希望这本书能够帮助你在未来创建出更具动态性和交互性的应用。祝你编码愉快！