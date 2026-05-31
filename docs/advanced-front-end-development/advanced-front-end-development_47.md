# 将 Firebase 与 React 集成

`Firebase` 是 `Google` 提供的一个**后端即服务（BaaS）**平台，可帮助开发者构建现代化的 Web 和移动应用，**无需管理服务器**。它提供了一套云端工具套件，包括 `Firestore`（数据库）、`authentication`（身份验证）、`storage`（存储）和 `hosting`（托管）。在本项目中，我们将使用 `Firebase Firestore`，这是一个支持实时数据存储和检索的 `NoSQL 云数据库`。

`Firebase Firestore` 消除了对后端的依赖，使开发者能够直接从前端存储和检索数据。它提供实时更新功能，确保多台设备之间的数据即时同步。`Firestore` 专为可扩展性而设计，能够高效处理从小型项目到企业级数据库等各种应用场景。此外，它由 `Google` 安全托管，提供内置的身份验证和可定制的安全规则。我将按照逐步说明，手动向 `Firestore` 中添加多条条目，并在 React 应用中检索这些数据。

## 步骤 1：安装 Firebase

首先，在你的项目中安装 `Firebase`：

```
npm install firebase
```

## 步骤 2：初始化 Firebase

在 `/src` 目录下创建一个 `firebase.js` 文件，如代码清单 18-8 所示。

```
//Firebase.js
import { initializeApp } from "firebase/app";
import { getFirestore, collection, getDocs } from "firebase/firestore";
//请将此配置替换为你自己的 Firebase 项目配置
const firebaseConfig = {
apiKey: "YOUR_API_KEY",
authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
projectId: "YOUR_PROJECT_ID",
storageBucket: "YOUR_PROJECT_ID.appspot.com",
messagingSenderId: "YOUR_SENDER_ID",
appId: "YOUR_APP_ID"
};
// 初始化 Firebase
const app = initializeApp(firebaseConfig);
const db = getFirestore(app);
// 导出 Firestore 函数
export { db, collection, getDocs };
清单 18-8
Firebase 配置文件
```

## 步骤 3：从 Firestore 获取数据

现在，让我们从 `Firestore` 的 `Product` 集合中**获取数据**，如代码清单 18-9 所示。

```
// FetchData.jsx
import { useState, useEffect } from "react";
import { db, collection, getDocs } from "./firebase";
function FetchData() {
const [data, setData] = useState([]);
useEffect(() => {
const fetchData = async () => {
try {
const querySnapshot = await getDocs(collection(db, "products")); //将此处替换为你的集合名称
const items = querySnapshot.docs.map(doc => ({ id: doc.id, ...doc.data() }));
setData(items);
} catch (error) {
console.error("获取数据时出错:", error);
}
};
fetchData();
}, []);
return (

从 Firebase 获取的数据

{data.map((item) => (
{item.name} - ${item.price}
))}

);
}
export default FetchData;
清单 18-9
从 Firebase 数据库获取数据
```

![](img/637644_1_En_18_Fig5_HTML.jpg)

一个标题为“从 Firebase 获取的数据”的列表显示了五项商品及其价格：笔记本电脑 799 美元、游戏显示器 299.99 美元、智能手机 699.99 美元、无线鼠标 29.99 美元以及机械键盘 89.99 美元。

**图 18-5** Firebase 与 React 应用集成

在这个示例中，我们成功地将 `Firebase Firestore` 集成到了 React 应用中。我们首先安装并初始化了 `Firebase`，确保项目配置正确。接着，我们创建了一个 `Firestore` 集合（`products`），并通过 `Firebase 控制台`手动添加了多条条目。最后，我们检索了存储的数据，并使用 `Firestore` 查询在 React 应用中动态展示了这些数据。通过利用 `Firestore`，我们无需后端即可确保可扩展性、安全性和实时更新。这种方法使应用能够无缝地存储和获取数据，而无需管理服务器。

## 总结

在本章中，我们探讨了如何将第三方服务和 API 集成到 React 应用中，以增强功能并简化开发流程。我们首先讨论了第三方服务的优势，例如节省开发时间、确保可靠性以及让开发者能够专注于构建独特的应用功能。

随后，我们介绍了如何使用 **REST API**，演示了如何使用 `Fetch API` 和 `Axios` 库获取数据。为了提高可靠性和用户体验，我们引入了错误处理技术，包括重试逻辑和显示备用数据。一个实际示例展示了如何在有效管理加载和错误状态的同时动态显示数据。

本章还介绍了 `GraphQL`，它是 REST 在数据获取方面的一种更高效的替代方案。通过 `Apollo Client`，我们探索了如何编写查询、处理缓存以及获取精确的数据字段。一个详细的示例说明了如何将 `Apollo Client` 集成到 React 应用中并执行 `GraphQL` 查询。

最后，我们逐步介绍了集成 `Stripe` 进行支付处理的流程。步骤包括设置 `Stripe` 提供者、创建安全的支付表单以及使用 `createPaymentMethod` 函数处理支付。本章以一个实际示例收尾，该示例将 React 与 `Firebase` 数据库集成，展示了如何构建一个处理数据库交互的综合应用。

在下一章中，我们将探讨**高级组件模式**，以增强 React 应用的可扩展性、可维护性和灵活性。主题将包括高阶组件、渲染属性、复合组件、受控组件与非受控组件。通过掌握这些模式，你将学会如何创建可复用、模块化且高效的组件，从而进行更稳健的应用开发。

