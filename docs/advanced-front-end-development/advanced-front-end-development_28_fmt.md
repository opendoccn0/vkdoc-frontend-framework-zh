# 路由懒加载

懒加载是一种优化技术，通过将应用程序拆分为更小的代码块，并仅在需要时加载它们，从而显著提升 React 应用的性能。该技术对于拥有大量路由的大型应用尤其有用，它能避免用户预先下载不必要的组件。取而代之的是，仅在用户导航到特定路由时，浏览器才会获取该路由对应的组件，从而缩短初始加载时间，提升整体用户体验。

懒加载通过确保仅加载当前视图所必需的组件，显著提升了应用性能。在传统的 React 设置中，所有组件通常被打包在一起，导致包体积过大和加载速度缓慢。懒加载通过减少初始加载时间解决了这些问题，因为应用启动时只加载核心组件。此外，它通过按需加载用户在应用中导航时所需的其他组件来提升性能，使加载过程更加高效。这种方法还优化了资源使用，因为未使用的路由和组件不会在需要之前被获取，从而确保资源得到有效分配，并最大限度地减少不必要的数据传输。

React 提供了`lazy`函数来定义应按需加载的组件。当与`Suspense`组件结合使用时，可实现无缝的懒加载体验。请参考代码清单 12-11。

```javascript
import { lazy, Suspense } from "react";
const ProductDetails = lazy(() => import("./ProductDetails"));
const App = () => {
return (
    <BrowserRouter>
        <Suspense fallback={<div>正在加载...</div>}>
            <Routes>
                <Route path="/product/:id" element={<ProductDetails />} />
            </Routes>
        </Suspense>
    </BrowserRouter>
);
}
```

**代码清单 12-11** 路由的懒加载

`lazy`函数会动态导入指定的组件，使其仅在需要时才被加载。在此示例中，当用户导航到`/product/:id`路由时，`ProductDetails`组件会被动态导入。这种方法减少了初始 JavaScript 包的大小，从而提升了应用性能。`Suspense`组件充当了懒加载组件的备用机制。在获取`ProductDetails`组件的过程中，`fallback`属性中指定的内容（例如`<div>正在加载...</div>`）会显示给用户。一旦组件加载完成，它会无缝地替换掉备用内容。此外，懒加载的`ProductDetails`组件通过`Route`组件的`element`属性被集成到路由结构中，确保路由逻辑保持清晰且易于管理。这种`lazy`、`Suspense`和 React Router 的组合，确保了高效且用户友好的路由动态加载。

## 错误处理

错误处理是构建健壮 Web 应用的关键环节。React Router 提供了内建机制来处理诸如未匹配路由和懒加载失败等错误。通过整合错误处理，您可以确保应用能够优雅地应对意外情况，并在出现问题时向用户提供清晰的反馈。

React Router 中错误处理的一个常见用例是为未匹配的路径定义一个备用路由。当用户导航到应用中不存在的路由时，您可以显示一个自定义的 404 页面，告知他们未能找到请求的页面。这可以通过通配符路由（`*`）来实现，它充当所有未定义路径的捕获器。请参考代码清单 12-12。

```javascript
import { BrowserRouter, Routes, Route } from "react-router-dom";
const NotFound = () => {
    return <div>404 - 页面未找到</div>;
}
const App = () => {
    return (
        <BrowserRouter>
            <Routes>
                <Route path="/" element={<div>首页</div>} />
                <Route path="/about" element={<div>关于我们</div>} />
                <Route path="*" element={<NotFound />} />
            </Routes>
        </BrowserRouter>
    );
}
export default App;
```

**代码清单 12-12** 定义 404 页面

使用`path="*"`定义的通配符路由会匹配应用中未对应任何已定义路由的任何 URL。它通常放在`Routes`组件的末尾，作为未匹配路径的备用方案。`NotFound`组件用于显示自定义的 404 页面，其中可以包含一条消息或设计，告知用户所请求的页面不可用。该组件还可以包含有用的导航链接，引导用户返回首页或网站的其他有效部分。通过集成通配符路由，您的应用能够优雅地处理所有未匹配的路径，确保为用户提供无缝且友好的体验。

除了处理未匹配的路由，React 还提供了`Suspense`组件来管理懒加载过程中的错误。例如，如果某个组件由于网络问题而加载失败，`Suspense`组件可以显示一条备用消息，或按照“路由懒加载”一节中讨论的方法实施重试逻辑。

通过为未匹配的路由整合精心设计的 404 页面，并有效管理懒加载组件中的错误，您的应用可以优雅地处理意外情况，同时保持精致而专业的外观。

## 示例：使用 React Router 的简单博客导航

为了将本章讨论的所有概念整合起来，我们将实现一个博客应用的实用示例。该应用将使用 React Router 演示路由和导航，同时融合动态路由、懒加载、受保护路由和错误处理等高级概念。应用将包含几个关键页面：首页（`/`）、博客文章详情页（`/blog/:id`）、针对已认证用户的受保护仪表盘页面（`/dashboard`），以及用于未匹配路由的 404 错误页面。

应用的路由结构整合了懒加载、路由保护和错误处理。请参见代码清单 12-13 概览。

```javascript
//BlogApp.js
import React, { lazy, Suspense } from "react";
import { Routes, Route, Navigate } from "react-router-dom";
const HomePage = lazy(() => import("./Home"));
const BlogPost = lazy(() => import("./BlogPost"));
const Dashboard = lazy(() => import("./Dashboard"));
const NotFound = lazy(() => import("./NotFound"));
function ProtectedRoute({ element, isAuthenticated }) {
    return isAuthenticated ? element : <Navigate to="/" />; // 导航返回
}
const BlogApp = () => {
    const isAuthenticated = false; // 模拟的身份验证状态
    return (
        <BrowserRouter>
            <Suspense fallback={<div>正在加载...</div>}>
                <Routes>
                    <Route path="/" element={<HomePage />} /> {/* 匹配 /example/17 */}
                    <Route path="/blog/:id" element={<BlogPost />} /> {/* 匹配 /example/17/blog/:id */}
                    <Route path="/dashboard" element={<ProtectedRoute element={<Dashboard />} isAuthenticated={isAuthenticated} />} /> {/* 匹配 /example/17/dashboard */}
                    <Route path="*" element={<NotFound />} /> {/* 匹配 /example/17/* */}
                </Routes>
            </Suspense>
        </BrowserRouter>
    );
};
export default BlogApp;
```

**代码清单 12-13** 定义路由

### 页面实现

1.  **主页**：展示产品列表，并包含指向各产品详情页的链接。参见清单 12-14。

1.  **博客文章页**：使用动态路由展示特定产品信息。参见清单 12-15。

# 总结

路由与导航是创建流畅且用户友好的单页应用（SPA）的基本要素。本章深入探讨了 React Router 的核心功能，包括动态路由、嵌套路由、懒加载、受保护路由和错误处理。每个概念都通过实际示例进行解释，并整合到一个博客应用中，以展示其实际用途。

动态路由使应用能够根据路由参数获取并展示数据，而嵌套路由则允许在父子层级结构中构建相关视图。懒加载通过将应用拆分成更小的代码块并仅在必要时加载路由来提升性能。受保护路由确保应用的敏感部分（如仪表盘页面）仅对已认证用户可访问。通过自定义的 404 页面实现的错误处理，提供了一种用户友好的方式来管理未匹配路径。

这些路由原则在博客应用中得到了整合，用户可以在主页、博客文章页和仪表盘页面之间导航。通过结合所有讨论的概念，该应用提供了流畅的导航体验，并展示了 React Router 功能的可扩展性。在进入下一章时，我们将聚焦于性能优化，这是提升 React 应用效率和响应能力的关键步骤。

该博客应用包含多项高级功能，展示了 React Router 的有效运用。`/dashboard` 路由通过 `ProtectedRoute` 组件得到保护，确保只有已认证用户才能访问，从而保护了应用的受限部分。所有页面均使用 React 的 `lazy` 和 `Suspense` 函数进行懒加载，仅在需要时加载必要组件，以优化性能。`/blog/:id` 路由展示了动态路由，利用路由参数动态获取并展示特定博客内容。在错误处理方面，实现了通配符路由 `(*)` 来优雅地处理未匹配路径，将用户重定向到自定义的 `NotFound` 页面。

应用的流程旨在提供无缝的用户体验。用户可以导航至 `/` 查看主页，该页面展示博客文章列表。点击某篇博客文章会跳转到 `/blog/:id` 页面，用户可在此查看所选文章的详情。`/dashboard` 页面仅对已认证用户开放，为管理内容提供了受保护的视图。此外，输入一个`无效`的 URL 会将用户重定向到 404 页面，确保所有路径都得到妥善处理。这一完整流程展示了 React Router 特性在真实博客应用中的实践应用。

![](img/637644_1_En_12_Fig1_HTML.jpg)

图 12-1 使用 React Router 的博客应用

该图片展示了一个博客页面，顶部是标题“欢迎来到我的博客”。下方是两个博客文章标题：“理解 React Hooks”和“JavaScript ES6 特性简介”，两者均以蓝色高亮显示。

1.  **受保护的仪表盘页面**：一个仅限已认证用户访问的受保护路由。参见清单 12-16。

```javascript
const Dashboard = () => {
return Dashboard: Only Accessible to Logged-in Users;
}
export default Dashboard;
```

`Listing 12-16 Dashboard Page Implementation`

2.  **404 页面**：使用自定义信息处理未匹配路由。参见清单 12-17。

```javascript
const NotFound = () => {
return 404 - Page Not Found;
}
export default NotFound;
```

`Listing 12-17 404 Page Implementation`

```javascript
import React from "react";
import { Link } from "react-router-dom";
const Home = () => {
const posts = [
{ id: 1, title: "Understanding React Hooks" },
{ id: 2, title: "Introduction to JavaScript ES6 Features" },
];
return (

Welcome to My Blog

{posts.map((post) => (

{post.title} {/* Relative path */}

))}

);
};
export default Home;
```

`Listing 12-14 Home Page Implementation`

```javascript
import { useParams } from "react-router-dom";
const BlogPost = () => {
const { id } = useParams();
return Blog Post Content for ID: {id};
}
export default BlogPost;
```

`Listing 12-15 Blog Post Page Implementation`