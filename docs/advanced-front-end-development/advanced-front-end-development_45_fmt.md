# 使用 REST API

API 是现代 Web 应用的支柱，它实现了前端与外部数据源或服务之间的通信。本节将探讨如何使用 React 中的 `fetch` 和 `axios` 从 REST API 获取数据，以及优雅地处理错误的技术。

## 使用 `fetch` 获取数据

Fetch API 是一种用于发起 HTTP 请求的内置 JavaScript 方法。清单 18-1 展示了一个从 REST API 获取数据并在 React 组件中渲染的示例，如图 18-1 所示。

![img/637644_1_En_18_Fig1_HTML.jpg](img/637644_1_En_18_Fig1_HTML.jpg)

该图片展示了一个标题为“使用 Fetch API 获取的数据”的列表，以垂直格式显示了六个条目。每个条目包含拉丁语占位符文本，例如 “sunt aut facere repellat provident occaecati excepturi optio reprehenderit” 和 “qui est esse”。这些条目以浅蓝色方框的形式显示在白色背景上。

**图 18-1** 使用 Fetch API 获取数据

```javascript
import React, { useEffect, useState } from "react";
const FetchExample = () => {
const [data, setData] = useState(null); // Handle null case
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);
useEffect(() => {
fetch("https://jsonplaceholder.typicode.com/posts")
.then((response) => {
if (!response.ok) {
throw new Error(`HTTP error! Status: ${response.status}`);
}
return response.json();
})
.then((data) => {
setData(data);
setLoading(false);
})
.catch((error) => {
setError(error.message);
setLoading(false);
});
}, []);
if (loading) return Loading...;
if (error) return Error: {error};
return (

{data.map((item) => (
{item.title}
))}

);
}
export default FetchExample;
```

清单 18-1 使用 `fetch` 获取数据

`useEffect` 钩子用于在组件挂载后立即获取数据，确保 API 请求在组件的生命周期内仅被触发一次。然后，API 响应被转换为 JSON 格式，并通过 `setData()` 函数存储在 `data` 状态中。最后，`map()` 函数遍历获取到的数据，并将其动态渲染为一个列表，提供了一种简单有效的方式来显示检索到的信息。

## 使用 Axios 获取数据

Axios 是一个流行的 HTTP 客户端，它简化了数据获取过程，并提供了自动 JSON 解析和错误处理等高级功能。如果尚未安装 Axios，请使用 `npm install axios` 进行安装。清单 18-2 中的示例演示了如何使用 `axios` 在包含错误处理的情况下获取数据，相应的输出如图 18-2 所示。

![img/637644_1_En_18_Fig2_HTML.jpg](img/637644_1_En_18_Fig2_HTML.jpg)

图片展示了一个使用 Axios API 获取的数据列表。标题显示为“使用 Axios API 获取的数据”。该列表包含六个条目，条目内容为拉丁语占位符文本，每个条目显示在一个单独的浅蓝色方框中。

**图 18-2** 使用 Axios API 获取数据

```javascript
import axios from "axios";
import React, { useEffect, useState } from "react";
const AxiosExample = () => {
const [data, setData] = useState(null); // Use null instead of empty array
const [loading, setLoading] = useState(true);
const [error, setError] = useState(null);
useEffect(() => {
const controller = new AbortController(); // To prevent memory leaks
const fetchData = async () => {
try {
const response = await axios.get("https://jsonplaceholder.typicode.com/posts", {
signal: controller.signal, // Attach signal for request cancellation
});
setData(response.data);
} catch (error) {
if (axios.isAxiosError(error)) {
setError(`Error: ${error.response?.status || "Network Error"}`);
} else {
setError("Unexpected Error");
}
console.error("Error fetching data:", error);
} finally {
setLoading(false);
}
};
fetchData();
return () => {
controller.abort(); // Cleanup on unmount
};
}, []);
if (loading) return Loading...;
if (error) return {error};
return (

{data.map((item) => (
{item.title}
))}

);
}
export default AxiosExample;
```

清单 18-2 使用 Axios 获取数据

`axios.get()` 方法用于从 API 获取数据，返回的响应结果会存储到 `data` 状态中。在 API 请求过程中发生的任何错误都会被 `catch` 块捕获并保存到 `error` 状态中。如果遇到错误，系统会通过适当的错误消息向用户显示，从而确保更好的用户体验，并清晰地沟通有关 API 请求的问题。

## 优雅地处理 API 错误

在使用 API 时，错误处理对于提供更好的用户体验至关重要。请参阅清单 18-3 了解重试逻辑示例。

1.  **显示错误消息**：向用户显示有意义的错误消息，而不是通用消息。例如，“无法获取数据，请稍后重试”。
2.  **备用数据**：当 API 不可用时，使用默认数据或缓存数据作为备用。这可以确保应用程序即使在中断期间也能保持功能正常。
3.  **带有指数退避的重试逻辑**：对于不可靠的 API，实现重试逻辑，并在尝试之间增加延迟。这有助于缓解瞬态网络错误。

```javascript
import axios from "axios";
async const fetchDataWithRetry = (url, retries = 3, delay = 1000) => {
for (let i = 0; i < retries; i++) {
try {
const response = await axios.get(url);
return response.data;
} catch (error) {
if (i === retries - 1) {
throw error;
}
console.log(`Attempt ${i + 1} failed. Retrying in ${delay}ms...`);
await new Promise(resolve => setTimeout(resolve, delay));
delay *= 2; // Exponential backoff
} else {
console.error("Max retries reached. Throwing error.");
throw error;
}
}
}
}
// Example usage
fetchDataWithRetry("https://jsonplaceholder.typicode.com/posts")
.then((data) => console.log("Fetched data:", data))
.catch((error) => console.error("Final error:", error));
```

清单 18-3 重试逻辑示例

通过掌握上述技术，开发者可以高效地从 REST API 获取数据，同时优雅地处理错误。在下一节中，我们将深入探讨 GraphQL 的世界，并探索它如何为 React 应用程序中的数据获取提供一种比 REST 更灵活、更高效的替代方案。