# 12. 路由与导航

**路由**是像 React 构建的单页面应用（SPA）中最基础的方面之一。与传统的多页面应用不同，SPA 会根据 URL 动态更新单个 HTML 页面的内容，无需完全重新加载页面。这种方式带来了更流畅、更快速的用户体验。在 React 中，路由是通过使用**React Router**等专门库实现的，它们提供了强大的工具来处理导航和管理不同的视图或页面。

本章将深入探讨`React Router`的核心概念，它是在 React 应用中实现路由功能最广泛使用的库。我们将涵盖路由定义、动态路由、嵌套路由、受保护路由以及编程式导航等主题。通过本章的学习，你将清楚理解如何在应用中创建结构化且直观的导航流程。此外，我们还将演示如何通过在一个**博客**应用中实现路由与导航功能来应用这些概念，使用户能够在该应用的各个页面之间无缝切换，例如首页、博客文章页面和仪表盘页面。

## 理解 SPA 中的路由

路由是单页面应用（SPA）中的一项关键功能，它使得在同一应用内不同视图或页面之间实现平滑切换成为可能。与传统的多页面应用不同——后者导航时需要从服务器获取新页面——SPA 在客户端处理路由。这意味着 URL 会动态变化，而无需完全重新加载页面。取而代之的是，React 会根据当前 URL 更新屏幕上显示的内容，使导航体验既无缝又高效。



### 单页应用（SPA）的路由处理方式

在单页应用中，路由完全由前端应用程序管理。当用户导航到不同路由时，SPA 会拦截请求并动态更新视图，而无需服务器参与。例如，当用户点击链接查看产品详情页时，应用程序会更新内容以显示产品信息，同时保持应用程序的其他部分（如导航栏）不变。这种方法提供了以下几个关键优势：

1.  **更快的导航**：由于 SPA 仅更新应用程序的必要部分，与需要重新加载整个页面的传统应用相比，导航过程要快得多。
2.  **更流畅的用户体验**：无需完全重新加载页面，为用户创造了更流畅、响应更快的体验，模仿了原生应用的感觉。
3.  **降低服务器负载**：通过在客户端处理大部分渲染工作，SPA 最大限度地减少了从服务器获取 HTML 页面的请求次数，从而减轻了服务器负担。

为了在 React 中实现路由，开发者依赖于 `React Router`，这是 React 应用程序中处理导航的最流行且使用最广泛的库。`React Router` 提供了一种声明式的方法来定义路由，允许开发者指定每个 URL 应渲染哪个组件。它通过将 URL 映射到相应的组件或视图来高效处理动态路由，使开发者能够构建可扩展且易于维护的应用程序。

使用 `React Router`，你可以定义嵌套路由、动态参数、受保护路由等，提供了创建健壮导航系统所需的一切工具。其声明式的特性和丰富的功能集使其成为构建现代 SPA 的重要工具。在接下来的章节中，我们将详细探讨这些功能，并演示如何在我们的博客应用中实现它们。

## 设置 React Router

设置 `React Router` 是在 React 应用中实现路由和导航的第一步。`React Router` 提供了一个强大的声明式 API 来定义和管理路由，是构建单页应用（SPA）的重要工具。本节将说明如何安装 `React Router`，如何在你的应用中配置它，以及如何设置基本路由。

首先，你需要安装 `react-router-dom` 包，该包专为基于 Web 的 React 应用设计。它包含了客户端路由所需的所有必要组件和工具。请参考清单 12-1 查看安装命令。

```bash
npm install react-router-dom
```

*清单 12-1：安装命令*

此命令会将 `React Router` 库添加到你的项目中，使你能够使用诸如 `BrowserRouter`、`Routes` 和 `Route` 等功能来定义导航路径。

安装完成后，`React Router` 要求你使用 `BrowserRouter` 组件包裹你的应用程序。该组件使 `React Router` 能够监听浏览器 URL 的变化，并动态渲染相应的组件。请参考清单 12-2 查看配置示例。

```jsx
import { BrowserRouter, Routes, Route } from "react-router-dom";

function Home() {
  return <h1>欢迎来到首页</h1>;
}

function About() {
  return <h1>关于我们</h1>;
}

const App = () => {
  return (
    <BrowserRouter>
      <Routes>
        <Route path="/" element={<Home />} />
        <Route path="/about" element={<About />} />
      </Routes>
    </BrowserRouter>
  );
};

export default App;
```

*清单 12-2：配置示例*

`BrowserRouter` 组件作为一个高级包装器，允许 `React Router` 与浏览器的历史 API 进行交互，确保应用程序能够正确响应 URL 的变化。通过使用 `BrowserRouter` 包裹应用程序，你可以让 `React Router` 管理导航，并根据当前 URL 渲染相应的组件。在 `BrowserRouter` 内部，`Routes` 组件充当应用中所有定义路由的容器。它取代了旧版 `React Router` 中的 `Switch` 组件，并提供了一种更直观的方式来组织和维护路由逻辑。在 `Routes` 组件内定义的每个 `Route` 都指定了一个 `path` 和要渲染的对应组件。

例如，导航到 `/` 会渲染 `Home` 组件，显示“欢迎来到首页”；而导航到 `/about` 会渲染 `About` 组件，显示“关于我们”。这种声明式的路由方法确保了路由的结构可以直接在 JSX 中清晰定义，使逻辑易于理解和维护。`React Router` 的声明式特性不仅简化了路由过程，还增强了代码库的可读性和可扩展性。

## React Router 的核心概念

`React Router` 提供了一种健壮且灵活的方式来管理 React 应用中的导航和路由。理解其核心概念对于创建高效且用户友好的导航体验至关重要。本节将介绍基础知识，包括路由匹配和页面间的导航，重点说明 `React Router` 如何以声明式和编程式方式处理这些任务。

### 路由匹配

`React Router` 使用路由匹配来确定基于浏览器当前 URL 应该渲染哪个组件。它将 URL 路径与每个 `Route` 组件的 `path` 属性进行比较，如果找到匹配项，则渲染关联的组件。`React Router` 支持静态路由和动态路由，使开发者能够创建灵活且可扩展的导航。动态路由允许你处理 URL 中的动态片段。这些片段使用冒号（`:`）后跟参数名来定义。例如，参考清单 12-3 中的动态路由。

```jsx
<Route path="/product/:id" element={<ProductDetails />} />
```

*清单 12-3：动态路由*

在此示例中，`:id` 代表一个动态参数，可以容纳任何值（例如 `/product/1`、`/product/42`）。该动态值可以在 `ProductDetails` 组件内部使用 `useParams` 钩子访问。参考清单 12-4 的示例。

```jsx
import { useParams } from "react-router-dom";

const ProductDetails = () => {
  const { id } = useParams();
  return <h1>产品 ID: {id}</h1>;
};

export default ProductDetails;
```

*清单 12-4：使用 useParams 访问动态参数*

这种方法使你能够创建根据提供的 URL 参数动态调整的页面。例如，在基于产品的应用中，`ProductDetails` 组件可以使用 `id` 参数获取并显示特定产品的数据，从而提供高度灵活且针对用户的导航体验。



### 页面导航

在 React Router 中，导航可以通过声明式和编程式两种方式实现。这些方法为设计单页应用 (SPA) 的用户流程提供了灵活性。

`<Link>` 组件用于声明式导航。它允许用户在页面间导航而无需触发整个页面的重新加载。例如，请参考代码清单 12-5。

```
关于
代码清单 12-5
使用 <Link> 进行声明式导航
```

当用户点击此链接时，URL 会变为 `/about`，React Router 会动态渲染 `About` 组件，而无需刷新页面。这种方法简单高效，非常适合像菜单和链接这类导航元素。

React Router 也通过 `useNavigate` 钩子支持编程式导航。当需要基于某个事件（例如按钮点击或表单提交）触发导航时，这种方式很有用。请参见代码清单 12-6 中的示例。

```
import { useNavigate } from "react-router-dom";
const Home = () => {
const navigate = useNavigate();
return <button onClick={() => navigate("/about")}>前往关于</button>;
}
export default Home;
代码清单 12-6
使用 useNavigate 进行编程式导航
```

在此示例中，点击按钮会通过编程方式将用户导航到 `/about` 页面，并渲染 `About` 组件。React Router 的路由匹配和导航核心概念使开发者能够创建动态且交互性强的单页应用程序。定义动态路由的能力简化了对 URL 中参数的处理，而声明式和编程式导航的灵活性则增强了用户体验。这些工具共同为构建具有高效、直观导航功能的现代 React 应用程序提供了坚实的基础。在下一节中，我们将探索如嵌套路由和受保护路由等高级路由特性，以进一步增强您应用的导航逻辑。

## 嵌套路由

嵌套路由是 React Router 中一项强大的功能，它允许开发者在父子层级结构中组织相关的视图。通过嵌套路由，您可以定义属于应用中某个较大区块（例如包含多个子版块的仪表盘）的路由。这种方法增强了路由逻辑的组织性和可扩展性，使得管理和导航相关组件变得更加容易。

要定义嵌套路由，您可以在父路由内嵌套 `<Route>` 组件。这会形成一个层级结构，其中子路由会作为父组件结构的一部分被渲染。例如，请参考代码清单 12-7。

```
<Route path="/dashboard" element={<Dashboard />}>
  <Route path="analytics" element={<Analytics />} />
  <Route path="settings" element={<Settings />} />
</Route>
代码清单 12-7
动态路由
```

在这个配置中：

-   导航至 `/dashboard` 会渲染 `Dashboard` 组件。
-   导航至 `/dashboard/analytics` 会在 `Dashboard` 布局中渲染 `Analytics` 组件。
-   导航至 `/dashboard/settings` 会在 `Dashboard` 布局中渲染 `Settings` 组件。

这种设置非常适合具有复杂结构的应用程序，例如管理面板或用户仪表盘，这些应用中需要在通用的父布局内显示多个子版块。它通过将相关路由分组在一起，增强了路由逻辑的组织性和可扩展性。

为了渲染这些嵌套路由，父组件必须包含由 React Router 提供的 `<Outlet>` 组件。`<Outlet>` 作为一个占位符，当路由匹配时，它会被子路由的组件所替换。请参见代码清单 12-8 中的示例。

```
const Dashboard = () => {
  return (
    <div>
      <h1>仪表盘</h1>
      <Outlet />
    </div>
  );
}
代码清单 12-8
使用 <Outlet> 渲染嵌套路由
```

在此示例中：

-   `Dashboard` 组件总是显示标题“仪表盘”。
-   `<Outlet>` 会根据 URL 动态渲染匹配的子组件，例如 `Analytics` 或 `Settings`。

这种方法使得开发者能够轻松构建复杂的路由系统。例如，一个仪表盘页面可以显示共享的导航元素，并为每个子版块（如分析、设置）动态加载相关内容，而无需重新加载页面。

## 受保护路由

在应用程序中，某些页面或区块应仅对已认证用户开放，受保护路由是实现此需求的一项重要功能。例如，在一个电子商务应用中，用户个人资料、订单历史或管理面板可能需要根据用户的认证状态进行限制。React Router 允许您使用自定义组件和条件渲染无缝地实现此类访问控制。

一个受保护路由充当了您想要保护的组件的外壳。它会检查用户是否已通过认证，并根据认证状态，要么渲染受保护的组件，要么将用户重定向到登录页面。请参考代码清单 12-9。

```
const ProtectedRoute = ({ element, isAuthenticated }) => {
  return isAuthenticated ? element : <Navigate to="/login" />;
}
代码清单 12-9
受保护路由组件
```

在此组件中，`isAuthenticated` 属性作为一个布尔指示器，用于判断用户是否已登录。如果 `isAuthenticated` 为 `true`，则渲染通过 `element` 属性传入的组件，允许访问受保护的内容。然而，如果 `isAuthenticated` 为 `false`，则使用 `Navigate` 组件将用户重定向到 `/login` 页面，确保只有经过身份验证的用户才能访问指定的路由。此逻辑在 React 应用程序中提供了一种安全且直接的方式来管理受保护路由。

您可以使用 `ProtectedRoute` 组件来保护特定的路由。例如，要保护用户个人资料页面，请参考代码清单 12-10。

```
<Route
  path="/profile"
  element={<ProtectedRoute element={<Profile />} isAuthenticated={isLoggedIn} />}
/>
代码清单 12-10
使用 ProtectedRoute 保护路由
```

在此示例中，`/profile` 路由被配置为仅在 `isLoggedIn` 值为 `true` 时才能访问。如果用户未通过认证（即 `isLoggedIn` 为 `false`），任何访问 `/profile` 路由的尝试都会自动将其重定向到 `/login` 页面。这确保了只有授权用户才能查看个人资料页面，而未通过认证的用户将被引导先登录才能访问。



