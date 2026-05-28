# 13. 优化性能

性能优化是现代 Web 应用开发的一个关键方面，尤其是在应用复杂度和规模不断增长的情况下。在 React 中，提供流畅且响应迅速的用户体验涉及解决诸如减少不必要的重新渲染、优化状态和属性管理以及最小化应用打包体积等挑战。优化不佳的应用可能导致性能迟缓，影响用户满意度和留存率。

本章深入探讨了优化 React 应用的最佳实践和技术。我们将探索诸如使用记忆化来防止冗余计算、通过懒加载改善初始加载时间，以及有效使用像 React Profiler 这样的开发者工具等概念。每种技术都将通过实际示例进行说明，确保你能将这些策略应用于现实场景。

## 理解 React 的渲染行为

React 使用虚拟 DOM 作为抽象层来优化对真实 DOM 的更新。虚拟 DOM 在内存中维护一个真实 DOM 的轻量级表示，并应用一个称为“协调”的过程来确定更新真实 DOM 所需的最小变更集。当组件的状态或属性发生变化时，React 会将当前的虚拟 DOM 与前一个版本进行比较以识别差异，此过程称为“差异对比”。只有发生变化的节点才会在真实 DOM 中更新，从而显著提升效率。

然而，如果 React 重新渲染了那些未经历任何有意义变化的组件，就可能会发生不必要的渲染。这可能导致计算资源浪费和应用性能下降。例如，如果父组件不必要地重新渲染，其所有子组件也会重新渲染，即使它们的 props 或 state 并未改变。理解和控制 React 的渲染行为对于提升性能至关重要。

React 应用中的性能瓶颈常表现为交互卡顿、页面切换缓慢或 CPU 和内存使用率过高。这些问题会降低用户体验，尤其在大型应用中。

### 瓶颈的症状

-   **交互卡顿**：点击按钮、输入文本或其他 UI 交互感觉延迟或无响应。
-   **页面切换缓慢**：在视图或页面间导航耗时明显较长。
-   **高 CPU 或内存使用率**：应用消耗过多资源，影响在性能较低设备上的表现。

### 识别瓶颈的工具

-   **React 开发者工具**：此浏览器扩展提供了 React 组件、其 props、state 和渲染行为的洞察。它允许你可视化组件层级结构，并检测渲染频率过高的组件。
-   **Chrome 开发者工具分析器**：此工具使你能够记录应用的性能并分析渲染时间线。它可以精确定位消耗过多资源的组件或操作。

通过结合使用这些工具，你可以系统性地识别并解决应用中的性能瓶颈。

## 防止不必要的重新渲染

在 React 中，不必要的重新渲染会导致性能瓶颈，尤其是在处理大型数据集或复杂 UI 结构的组件中。为了缓解这个问题，React 提供了 `React.memo`、`useCallback` 和 `useMemo` 等工具来优化渲染行为。

### React.memo

`React.memo` 是一个高阶组件（HOC），如果组件的 props 没有变化，它可以阻止函数组件重新渲染。它通过记忆化组件的渲染输出，并在后续渲染中复用该输出来工作，前提是 props 保持不变，如清单 13-1 所示。

```
const ProductCard = React.memo(({ product }) => {
  console.log("渲染 ProductCard");
  return <div>{product.name}</div>;
});

const ProductList = ({ products }) => {
  return (
    <div>
      {products.map((product) => (
        <ProductCard key={product.id} product={product} />
      ))}
    </div>
  );
}
清单 13-1
记忆化一个函数组件
```

在此示例中，`ProductCard` 组件被 `React.memo` 包裹。这确保了它仅在 `product` prop 发生变化时才会重新渲染。例如，如果 `products` 数组在渲染之间保持不变，那么 `ProductCard` 就不会不必要地重新渲染。

当处理具有稳定 props 的组件时（即组件对相同输入值渲染相同输出），应使用 `React.memo`。此优化对于防止不必要的重新渲染特别有益，从而提升性能。但是，应选择性地使用 `React.memo`，尤其是用于渲染成本较高的组件，因为过度使用可能会引入不必要的复杂性而无法带来显著的好处。

### useCallback 与 useMemo

React 的 `useCallback` 和 `useMemo` hooks 为函数组件中的记忆化提供了更精细的控制。`useCallback` hook 用于记忆化回调函数，防止其被不必要地重新创建，从而提升依赖于稳定函数引用的组件性能。另一方面，`useMemo` hook 旨在记忆化计算值，通过缓存计算结果来避免昂贵的重新计算，除非其依赖项发生更改。这些 hooks 通过减少冗余处理并优化 React 应用中的渲染性能来提升效率，如清单 13-2 所示。

```
// useCallback
const ProductList = ({ products }) => {
  const renderProduct = useCallback(
    (product) => <ProductCard key={product.id} product={product} />,
    []
  );
  return <div>{products.map(renderProduct)}</div>;
};

// useMemo
const ExpensiveCalculationComponent = ({ items }) => {
  const totalValue = useMemo(() => {
    console.log("计算总价值...");
    return items.reduce((sum, item) => sum + item.price, 0);
  }, [items]);
  return <div>总价: ${totalValue}</div>;
};
清单 13-2
使用 useCallback 记忆化回调函数，使用 useMemo 记忆化计算值
```

在此示例中，`useCallback` hook 记忆化了 `renderProduct` 函数，确保除非 `products` 数组发生变化，否则该函数不会在每次渲染时被重新创建。这减少了计算开销，特别是在将回调函数传递给子组件时。在另一个例子中，`useMemo` 确保仅在 `items` 变化时才重新计算总价值，避免了不必要的重新计算并提升了性能。

通过结合使用 `React.memo`、`useCallback` 和 `useMemo`，您可以有效防止 React 应用中出现不必要的重新渲染。然而，过度使用这些工具可能会导致代码复杂性增加，甚至在某些场景下降级性能。重要的是，使用 React Developer Tools 等工具对您的应用进行分析，并明智地应用这些优化，以达到最佳效果。

## 代码分割与懒加载

`代码分割` 和 `懒加载` 是通过减少初始加载时间来提升 React 应用性能的关键技术。这些策略并非一次性下载整个应用，而是将大型 JavaScript 包拆分成更小、更易于管理的代码块，仅在需要时才进行加载。

这种方法减轻了大型 JavaScript 文件对性能的影响，确保仅按需动态获取必要的组件。因此，应用响应更迅速，用户体验得到增强，且资源利用更高效。

React 通过使用动态 `import()` 语句来支持代码分割。此功能使开发者能够按需加载组件或模块，并能与路由等功能无缝集成。`React.lazy` 函数简化了这一过程，允许组件仅在需要时才被动态加载和渲染。清单 13-3 中的示例演示了如何为商品详情页面实现懒加载和代码分割。

```
import { lazy, Suspense } from "react";
// 懒加载组件
const ProductDetails = lazy(() => import("./ProductDetails"));

const App = () => {
  return (
    <div>
      <Suspense fallback={<div>加载中...</div>}>
        {/* 包含懒加载组件的路由 */}
        <Route path="/product/:id" component={ProductDetails} />
      </Suspense>
    </div>
  );
}
清单 13-3
使用 React Router 实现懒加载
```

在清单 13-3 中，`lazy` 函数动态导入了 `ProductDetails` 组件。这确保了该组件仅在用户导航到 `/product/:id` 路由时才会被加载。`Suspense` 组件在获取动态导入组件期间提供了一个回退 UI（本例中为"加载中..."消息）。一旦组件加载完成，它就会无缝替换回退内容。

通过将代码分割和懒加载整合到您的 React 应用中，您可以显著提升其性能。这些技术减少了初始加载所需的 JavaScript 量，并改善了用户体验，尤其适用于拥有多个路由和组件的大型应用。所示范的方法是现代 React 应用性能优化的基石。

## 优化状态管理

高效的状态管理对于确保您的 React 应用在扩展时保持高性能和可伸缩性至关重要。设计不良的状态结构可能导致不必要的重新渲染、深度嵌套的状态依赖以及难以维护的代码。本节将探讨使用本地状态和像 `Redux` 这样的全局状态库来优化状态管理的技术。

### 避免深层嵌套的状态

深层嵌套的状态结构会引入不必要的复杂性，并因小更新触发频繁的重新渲染而导致性能问题。尽可能保持状态扁平化，并在适当的位置进行本地化，可以提升性能和可维护性。例如：

-   **本地状态**：当一个状态仅与特定组件相关时，使用 `useState` 或 `useReducer` 在本地管理它，而不是不必要地提升状态。

-   **Context API**：避免对频繁变化的数据过度使用 React 的 `Context API`，因为它会导致重新渲染在整个组件树中传播。将其保留用于静态或很少变化的值，例如主题或本地化设置。

### 在 Redux 中使用选择器

选择器是优化 Redux 状态管理的一种强大方式。通过使用 `reselect` 这类库，你可以对派生状态进行记忆化处理，避免不必要的重新计算。当需要执行开销昂贵的操作或提取状态树的某些部分时，这一点尤其有用。代码清单 13-4 展示了具体示例。

```javascript
import { useSelector } from "react-redux";
import { createSelector } from "reselect";
// 基础选择器：获取购物车商品
const selectCartItems = (state) => state.cart.items;
// 记忆化选择器：计算总价
const selectTotalPrice = createSelector(
[selectCartItems],
(items) => items.reduce((total, item) => total + item.price, 0)
);
// 在组件中使用
const CartSummary = () => {
const totalPrice = useSelector(selectTotalPrice);
return 总价: ${totalPrice};
};
export default CartSummary;
```

代码清单 13-4 使用选择器记忆化状态

在此示例中，`selectCartItems` 从 Redux 状态中获取原始购物车商品，而 `selectTotalPrice` 则使用 `createSelector` 对派生出的总价进行记忆化处理。这确保了总价仅在购物车商品发生变化时才会重新计算，从而避免了不必要的计算和重新渲染。

## 优化大型列表

高效处理大型数据集对于在 React 应用中保持流畅的用户体验至关重要。未经优化就渲染大型列表可能会导致性能瓶颈，如渲染缓慢、内存占用高以及用户交互卡顿。**虚拟化**是提升需要展示大量列表的应用性能的一项强大技术。

### 虚拟化

虚拟化仅渲染列表中当前可见的部分，其余项目在进入视口之前保持隐藏状态。这极大地减少了创建和操作的 DOM 节点数量，从而提升了应用的性能。React 库如 `react-window` 和 `react-virtualized` 为在 React 应用中实现虚拟化提供了稳健的解决方案。

```javascript
import { FixedSizeList } from "react-window";
const Row = ({ index, style, data }) => (
{data[index].name}
);
const ProductList = ({ products }) => (

{Row}

);
export default ProductList;
```

代码清单 13-5 使用虚拟化高效渲染列表

在此示例中，使用了 `react-window` 库中的 `FixedSizeList` 组件来高效地创建一个可滚动列表，如代码清单 13-5 所示。`height` 和 `width` 属性定义了列表容器的可见尺寸，确保在任何给定时间只渲染列表的一部分。`itemCount` 属性指定数据集中的项目总数，而 `itemSize` 属性则确定每个列表项的高度。为了动态渲染可见项目，将一个函数作为子元素传递给 `FixedSizeList` 组件。该函数利用 `style` 属性将每个渲染项正确定位在容器内，从而确保平滑滚动和最佳性能。

## 优化图片和媒体

优化图片和媒体对于提升 Web 应用的性能至关重要，因为媒体文件通常占页面总大小的很大一部分。恰当的优化可确保更快的加载速度和更好的用户体验，尤其是在较慢的网络环境下。

### 图片懒加载

懒加载是一种有效的技术，可将图片的加载推迟到需要时（例如当它们进入用户的视口时）。这通过仅加载可见的媒体并按需获取其他资源，减少了初始加载时间。在 HTML 中，可以通过使用 `loading="lazy"` 属性来实现这一点，如代码清单 13-6 所示。

```html
<img src="image.jpg" alt="..." loading="lazy">
```

代码清单 13-6 图片懒加载

在此示例中，`loading="lazy"` 属性指示浏览器延迟加载该图片，直到它变得可见，从而节省带宽并改善“可交互时间”指标。

### 响应式图片

为了针对不同设备和屏幕尺寸优化图片，开发者可以使用 `<picture>` 元素。这允许浏览器根据用户设备的分辨率和屏幕尺寸选择最合适的图片。参考代码清单 13-7，它演示了这种方法。

```html
<picture>
  <source media="(min-width: 1024px)" srcset="large.jpg">
  <img src="small.jpg" alt="...">
</picture>
```

代码清单 13-7 响应式图片设置

在此示例中，`<picture>` 元素为屏幕宽度至少为 `1024` 像素的设备指定一张大图，并为其他设备指定一张较小图片作为备选。这种设置确保了大屏用户接收到更高分辨率的图片，而小屏设备则通过加载适当缩小的版本来节省带宽。

通过结合使用懒加载和响应式设计技术，开发者可以显著提升应用的性能和可用性。这些实践不仅能改善加载时间，还有助于在不同设备和网络条件下提供更精致、更专业的用户体验。

## 网络性能

优化网络性能对于创建快速响应的 Web 应用至关重要。实现这一目标的方法之一是采用高效的数据获取和缓存机制。`React Query` 是一个功能强大的库，它简化了数据管理，使开发者在 React 应用中能够以最少的精力获取、缓存和同步服务器状态。

### 使用 React Query 进行缓存

`React Query` 无缝处理数据的获取和缓存，减少重复的 API 调用并提升应用的响应性。当底层数据发生变化时，它会自动更新缓存，确保用户无需不必要的网络请求就能始终看到最新信息。代码清单 13-8 中的示例展示了使用 `React Query` 进行数据获取和缓存的基本用法。

```javascript
import { useQuery } from "react-query";
const fetchProducts = async () => {
const res = await fetch("/api/products");
if (!res.ok) {
throw new Error("获取产品失败");
}
return res.json();
};
const ProductList = () => {
const { data, isLoading, isError, error } = useQuery("products", fetchProducts);
if (isLoading) return 加载中...;
if (isError) return 错误: {error.message};
return (

{(data ?? []).map((product) => ( {product.name} ))}

);
}
export default ProductList;
```

代码清单 13-8 使用 React Query 获取和缓存数据

在此示例中，`useQuery` 钩子用于从 `/api/products` 端点获取并缓存产品数据。`fetchProducts` 函数定义了异步获取操作，通过检查 `res.ok` 来实现错误处理，若请求失败则抛出错误。`useQuery` 钩子不仅处理请求和管理缓存，还提供了 `isLoading` 和 `isError` 标志来管理不同的 UI 状态。这确保了用户在数据获取期间能看到加载指示器，并在请求失败时看到适当的错误信息。此外，`data ?? []` 的兜底处理确保了应用不会因意外的响应格式而崩溃。

`React Query` 的缓存机制通过存储 API 结果，并在发起相同请求时提供缓存数据，从而显著提升网络性能，减少了延迟和带宽使用。它还支持高级特性，如请求失败时自动重试、后台重新拉取以保持数据新鲜、分页和无限滚动。这些特性使 `React Query` 成为在现代化 React 应用中管理服务器状态的一个强大且多功能的绝佳选择。

### 预取数据

`Prefetching` 数据是一项高级技术，通过在需要数据之前主动获取数据来进一步优化网络性能。这种方法可以减少延迟，并确保更流畅的导航，尤其是在用户可能访问特定页面或与某些组件交互的场景中。通过在后台预加载数据，您可以显著减少关键信息的等待时间，从而增强用户体验。

React Query 的 `useQueryClient` Hook 提供了一个 `prefetchQuery` 方法，使开发人员能够提前获取并缓存数据。这在用户行为（例如悬停在链接或按钮上）表明意图导航到特定路由的场景中特别有用。`清单 13-9` 中的示例演示了如何在产品列表组件中实现预取。

```javascript
import { useQueryClient } from "react-query";
import { Link } from "react-router-dom";

const fetchProductDetails = async (productId) => {
  const res = await fetch(`/api/product/${productId}`);
  if (!res.ok) {
    throw new Error("Failed to fetch product details");
  }
  return res.json();
};

const ProductList = () => {
  const queryClient = useQueryClient();

  const handleMouseEnter = (productId) => {
    queryClient.prefetchQuery(["product-details", productId], () => fetchProductDetails(productId));
  };

  return (
    <div onMouseEnter={() => handleMouseEnter(1)}>
      Product 1
    </div>
  );
};

export default ProductList;
```

`清单 13-9` 使用 React Query 预取数据

在此示例中，`useQueryClient` Hook 用于访问 React Query 客户端实例。当用户悬停在包含产品链接的 `<div>` 上时，会触发 `handleMouseEnter` 函数。该函数动态调用 `prefetchQuery`，使用唯一的查询键 `(["product-details", productId])` 来缓存特定产品的数据。它调用了 `fetchProductDetails` 函数，该函数根据给定的 `productId` 获取产品详细信息。

通过将获取的数据存储在缓存中，当用户导航到 `/product/1` 路由时，应用程序会立即显示预加载的数据，从而减少网络请求并提高性能。这种优化对于更快的页面切换和更好的用户体验特别有用。

## 总结

本章深入探讨了优化 React 应用程序性能的关键方面。通过理解 React 的渲染行为，并运用诸如使用 `React.memo`、`useCallback` 和 `useMemo` 来防止不必要的重新渲染等技术，我们探索了提升效率的方法。使用懒加载和代码分割等高级功能展示了如何减少初始加载时间并改进资源利用率。通过虚拟化技术管理大型数据集以及通过像 `reselect` 这样的库优化状态管理，突出了可伸缩性的重要性。

对于媒体资源，诸如图片懒加载和利用 `<picture>` 元素实现响应式图片等策略，确保了跨设备的高效渲染。通过网络性能方面，通过使用 React Query 缓存数据以及预取技术来提供更流畅的导航。这些优化在示例中得到了整体应用，展示了它们在实际场景中的实际影响。通过遵循最佳实践，例如在优化前进行分析并利用现代工具，开发人员可以创建高度响应且可扩展的 React 应用程序。

下一章将重点介绍如何通过为 React 应用程序量身定制的严格测试方法和工具来确保应用程序的质量和可靠性。