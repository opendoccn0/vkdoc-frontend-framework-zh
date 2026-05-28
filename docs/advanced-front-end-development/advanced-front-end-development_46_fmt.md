# GraphQL 集成

GraphQL 提供了一种现代且灵活的 REST API 替代方案，它允许客户端精确地请求他们所需的数据。凭借其查询语言和基于模式的设计，GraphQL 提高了数据获取的效率，并最大限度地减少了 React 应用程序中的数据过度获取或获取不足的问题。

## 什么是 GraphQL？

`GraphQL` 是一种 API 查询语言，它允许客户端精确指定所需数据的结构和字段。与 REST 不同（REST 由预定义的端点决定数据格式），`GraphQL` 提供了一个单一端点，让客户端控制数据检索。这种灵活性使得 `GraphQL` 成为动态和数据密集型应用的绝佳选择。为了将 `GraphQL` 集成到 React 应用中，我们使用 `Apollo Client`，这是一个用于管理 `GraphQL` 查询和缓存的流行库。以下是设置步骤的详细说明。

### 步骤 1：安装 Apollo Client

首先，安装必要的包：

```
npm install @apollo/client graphql
```

### 步骤 2：配置 Apollo Client

接下来，使用你的 `GraphQL` 端点和缓存机制配置 `Apollo Client`。使用 `ApolloProvider` 包裹你的应用，以便为 `app` 中的所有组件提供客户端实例，如清单 18-4 所示。

```
import { ApolloClient, InMemoryCache, ApolloProvider } from "@apollo/client";
import YourComponent from "./YourComponent"; // 导入你的组件
// 配置 Apollo Client
const client = new ApolloClient({
uri: "https://example.com/graphql", // 替换为真实的 GraphQL API
cache: new InMemoryCache(),
defaultOptions: {
watchQuery: {
fetchPolicy: "cache-and-network", // 使用缓存的同时获取最新数据
errorPolicy: "all", // 允许在出现错误时获取部分数据
},
query: {
errorPolicy: "all",
},
},
});
// 主应用组件
const App = () => {
return (
<ApolloProvider client={client}>
<YourComponent />
</ApolloProvider>
);
}
export default App;
清单 18-4
配置 Apollo Client
```

### 步骤 3：编写 GraphQL 查询

使用 `gql` 模板字面量编写 `GraphQL` 查询，并使用 `useQuery` 钩子执行它们。清单 18-5 中的示例演示了如何从 `GraphQL` API 获取帖子，相应的输出如图 18-3 所示。

![图 18-3](img/637644_1_En_18_Fig3_HTML.jpg)

图片展示了一个标题为“GraphQL Posts”的部分，包含两个条目。第一个条目编号为“1”，有一个拉丁文的粗体标题，后跟一段占位符文本。第二个条目编号为“2”，格式类似，包含一个粗体标题和一段占位符文本。两个条目都设置在浅蓝色背景上。

图 18-3 使用 GraphQL 获取数据

```
import { gql, useQuery } from "@apollo/client";
const GET_POSTS = gql`
query GetPosts {
posts {
id
title
content
}
}
`;
const Posts = () => {
const { loading, error, data } = useQuery(GET_POSTS, {
fetchPolicy: "cache-and-network", // 优先使用缓存，但会获取最新数据
errorPolicy: "all", // 如果发生错误，允许返回部分结果
});
if (loading) return <p>加载中...</p>;
if (error) return <p>错误: {error.message}</p>;
if (!data || !data.posts || data.posts.length === 0)
return <p>没有可用的帖子。</p>;
return (
<div>
{data.posts.map((post) => (
<div key={post.id}>
<h3>{post.title}</h3>
<p>{post.content}</p>
</div>
))}
</div>
);
}
export default Posts;
清单 18-5
编写和使用 GraphQL 查询
```

`GET_POSTS` GraphQL 查询指定了要为每个帖子获取的字段（`id`、`title` 和 `content`），确保只检索所需的数据。`useQuery` 钩子用于执行查询，并提供三种状态——`loading`、`error` 和 `data`——这些状态有助于根据查询的进度和结果来管理 UI。成功获取数据后，会将其动态渲染为列表，每个条目由 `data.posts` 数组生成，从而创建出高效且响应迅速的内容显示。

通过集成 `Apollo Client`，开发者可以在 React 应用中高效地管理 `GraphQL` 查询和缓存。在下一节中，我们将探讨如何集成 Firebase 和 Stripe 等流行的第三方服务，为你的项目增加高级功能。

## 支付网关集成

将支付网关集成到 React 应用中对实现安全无缝的交易至关重要。Stripe 是一个广泛使用的支付网关，它提供了易于集成的 API 和 React 库，使其成为实现支付功能的绝佳选择。以下步骤演示了如何将 Stripe 集成到 React 应用中，以处理支付流程。

### 步骤 1：安装 Stripe 库

首先，使用 npm 安装所需的 Stripe 库：

```
npm install @stripe/react-stripe-js @stripe/stripe-js
```

### 步骤 2：设置 Stripe Provider

使用 Stripe 的 `Elements` 提供者包裹你的应用，并传入一个使用 `loadStripe` 方法创建的 `stripePromise` 对象。此设置确保 Stripe 上下文可用于所有子组件，如清单 18-6 所示。

```
import { loadStripe } from "@stripe/stripe-js";
import { Elements } from "@stripe/react-stripe-js";
import PaymentForm from "./PaymentForm";
const stripePromise = loadStripe(import.meta.env.VITE_STRIPE_STRIPE_PUBLIC_KEY); // 安全使用密钥
const PaymentPage = () => {
return (
<Elements stripe={stripePromise}>
<PaymentForm />
</Elements>
);
}
export default PaymentPage;
清单 18-6
配置 Stripe Provider
```

`loadStripe` 函数通过使用你的可发布密钥来初始化 Stripe，该密钥可从 Stripe 仪表板获取。此密钥对于与 Stripe API 建立安全连接至关重要。`Elements` 组件充当提供者，为其作用域内的所有子组件提供 Stripe 上下文。此设置确保所有组件都能无缝访问 Stripe 的特性和功能。

### 步骤 3：创建支付表单

设计一个包含卡号输入字段和提交按钮的支付表单。使用 Stripe 的 `CardElement` 安全地收集卡号详情，并使用 `useStripe` 和 `useElements` 钩子处理支付，如清单 18-7 所示。相应的输出如图 18-4 所示。

![图 18-4](img/637644_1_En_18_Fig4_HTML.jpg)

一个支付界面，显示一张 Visa 信用卡，卡号为 4242 4242 4242 4242，有效期 04/28，CVV 为 100，邮政编码为 33558。下方是一个标有“支付”的蓝色按钮。

图 18-4 使用 Stripe 集成支付网关

## 清单 18-7 创建支付表单

```jsx
// PaymentForm.jsx
import { useState } from "react";
import { CardElement, useStripe, useElements } from "@stripe/react-stripe-js";
const PaymentForm = () => {
const stripe = useStripe();
const elements = useElements();
const [error, setError] = useState(null);
const [loading, setLoading] = useState(false);
const handleSubmit = async (event) => {
event.preventDefault();
if (!stripe || !elements) {
setError("Stripe 未正确初始化。");
return;
}
setLoading(true);
setError(null);
const { error, paymentMethod } = await stripe.createPaymentMethod({
type: "card",
card: elements.getElement(CardElement),
});
if (error) {
setError(error.message);
setLoading(false);
} else {
console.log("支付成功:", paymentMethod);
setError(null);
setLoading(false);
alert("支付成功!"); // 模拟成功消息
}
};
return (
<form onSubmit={handleSubmit}>
<CardElement />
{error && <div style={{ color: "red" }}>{error}</div>}
<button type="submit" disabled={!stripe || loading}>
{loading ? "处理中..." : "支付"}
</button>
</form>
);
}
export default PaymentForm;
```

`CardElement` 组件提供了一个预建的 UI，用于安全地捕获卡号详情，确保符合安全标准。`useStripe` 和 `useElements` 钩子有助于与 Stripe API 进行无缝通信，同时有效管理表单元素。`createPaymentMethod` 函数使用用户输入的卡号详情生成一个支付方式，成功时返回 `paymentMethod` 对象，失败时返回错误信息。