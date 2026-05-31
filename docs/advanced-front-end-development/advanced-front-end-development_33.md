# Mock 与 Stub

Mock 与 Stub 是测试中的关键技术，用于隔离组件并确保测试期间行为的可预测性。它们使您能够模拟依赖项，例如 **API 调用**或**第三方库**，而无需依赖真实的实现。这在测试从外部源获取数据或依赖复杂依赖项的 React 组件时特别有用。

## Mock API 调用

Mock API 调用可以避免测试期间与实际服务器进行交互，从而使测试更快、更可靠且不依赖于网络状况。在此示例中，使用 `jest-fetch-mock` 库来 Mock 一个用于获取产品列表的 React 组件中 fetch API 的行为。首先，如果尚未安装 `jest-fetch-mock`，请先安装：

```
npm install --save-dev jest-fetch-mock
```

```
// ProductList.jsx
import React, { useEffect, useState } from 'react';

const ProductList = () => {
const [products, setProducts] = useState([]);

useEffect(() => {
fetch('/api/products')
.then((res) => res.json())
.then((data) => setProducts(data));
}, []);

return (
<div>
<h1>Product List</h1>
<ul>
{products.map((product) => (
<li key={product.id}>{product.name}</li>
))}
</ul>
</div>
);
}
export default ProductList;

// ProductList.test.js
import { render, screen, waitFor } from '@testing-library/react';
import ProductList from './ProductList';

// 启用 fetch mock
global.fetch = jest.fn();

beforeEach(() => {
fetch.mockClear();
});

test('displays products fetched from API', async () => {
fetch.mockResolvedValueOnce({
json: async () => [{ id: 1, name: 'Product 1' }]
});

render(<ProductList />);

await waitFor(() => {
expect(screen.getByText('Product 1')).toBeInTheDocument();
});
});
清单 14-7
为产品列表 Mock API 调用
```

清单 14-7 的解释强调了在测试中 Mock API 调用所涉及的关键步骤。此示例没有使用 `fetchMock.enableMocks()`，而是直接使用 Jest 内置的 `jest.fn()` 来 Mock `fetch`，从而无需额外的依赖项。

为了保持测试隔离，在每个测试之前调用 `fetch.mockClear()` 以重置任何先前 Mock 的数据。然后使用 `fetch.mockResolvedValueOnce()` 函数通过返回一个包含产品列表的 Mock JSON 响应来模拟 API 调用。

在测试中，`ProductList` 组件在受控环境中渲染，从而允许验证其行为。`waitFor` 函数确保像验证 DOM 中是否存在产品名称这样的断言仅在组件完成使用 Mock 数据进行渲染后执行。

这种方法提供了一种**轻量级且易于遵循的 API 调用测试方法**，使初学者更容易上手，同时有效地验证 `ProductList` 组件是否正确地从 Mock 的 API 获取并显示数据。



## 总结

测试是维护高质量应用程序的基石，能够确保在开发和扩展过程中的可靠性与信心。在本章中，我们探讨了测试的三个主要层级：用于验证单个组件或函数的**单元测试**、用于验证组件间交互的**集成测试**，以及用于模拟整个应用中用户流程的**端到端（E2E）测试**。

我们通过**Jest**和**React Testing Library**演示了单元测试，重点关注独立的功能和渲染。集成测试展示了诸如计数器更新和数据交互等工作流程，确保了组件之间无缝衔接的行为。对于 E2E 测试，我们使用**Cypress**模拟了现实场景，例如浏览产品详情页面。快照测试通过捕获组件输出以备将来比较，增加了另一层保障；而模拟和桩代码则允许在不访问真实服务器的情况下测试 API 调用。

应用这些测试策略可以确保应用程序在保持无缝用户体验的同时，保持稳健、可靠和可扩展。这种全面的测试方法不仅能及早发现错误，还能通过提升对应用程序稳定性的信心来简化开发流程。

下一章将重点介绍**保护你的 React 应用程序**，讨论应对漏洞、保护用户数据以及遵循行业标准以实现安全开发生命周期的策略。

