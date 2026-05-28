# 14. 测试你的应用程序

测试是现代应用程序开发的基石，它确保您的 React 应用程序按预期运行，并且在扩展时保持稳健。鉴于 React 的动态特性和模块化架构，测试对于保持可靠性、防止回归以及建立对代码库的信心变得尤为关键。本章将向您介绍测试的核心层次——单元测试、集成测试和端到端测试，同时提供关于如何利用 `Jest`、`React Testing Library` 和 `Cypress` 等强大工具实现全面覆盖的实践指导。通过实际示例，您将获得创建结构化且可靠的测试套件所需的专业知识。

## 为什么测试很重要

测试不仅仅是为了发现错误；更是为了确保您的应用程序持续提供无缝的用户体验。一个稳健的测试策略的关键优势之一是**可靠性**——验证您的应用在各种条件下是否按预期行为运行。测试还有助于**防止回归**，识别当新更改引入代码库时可能出现的问题。对于开发人员而言，经过充分测试的应用程序能够促进**改进的开发工作流**，使重构和优化工作充满信心，而无需担心破坏现有功能。

### 测试金字塔

为了有效构建您的测试方法，请考虑**测试金字塔**，它强调了平衡不同类型测试以获得最佳结果的重要性：

1.  **单元测试（基座）**：这些测试专注于隔离的单个函数、组件或模块，在受控环境中验证其行为。单元测试因其简单、快速和易于维护，构成了金字塔的基座。
2.  **集成测试**：这些测试评估不同的组件或模块如何相互交互，确保应用程序各部分之间的无缝协作。集成测试对于识别在孤立的单元测试中可能不会出现的問題至关重要。
3.  **端到端测试**：位于金字塔顶部，这些测试从用户的角度模拟真实场景，覆盖整个应用程序流程。虽然资源密集型更高，但端到端测试对于验证整体用户体验和功能来说是无价之宝。

通过理解测试金字塔并恰当地划分不同测试类型的优先级，您可以为 React 应用程序实现一个平衡且高效的测试策略。在接下来的章节中，我们将更深入地探讨这些测试层次，探索有效实施它们的实用工具和技术。

## 设置测试环境

在深入测试您的 React 应用程序之前，建立一个配备合适工具的稳健测试环境至关重要。这包括安装和配置支持不同类型测试的库和框架。通过这样做，您可以确保在所有层级（单元、集成和端到端）的测试编写和运行流程顺畅。

首先，安装以下关键工具以覆盖各种测试需求：

1.  **Jest**：一个专为 JavaScript 设计的多功能测试框架，`Jest` 在编写和执行单元测试和集成测试方面表现出色，且设置简单。
2.  **React Testing Library**：一个专门用于测试 React 组件的库，它鼓励编写侧重于用户交互和结果而非实现细节的测试。
3.  **Cypress**：一个用于端到端测试的强大工具，`Cypress` 使开发人员能够模拟用户流程并在真实场景中验证应用程序的行为。

```bash
npm install --save-dev jest @testing-library/react @testing-library/jest-dom cypress
```

**清单 14-1** 安装 Jest、React Testing Library 和 Cypress

清单 14-1 中显示的命令将 `Jest`、`React Testing Library` 和 `Cypress` 添加为开发依赖项，确保它们不会增加生产构建的体积。

### 配置 Jest

大多数现代 React 项目（例如使用 **Create React App** 或 **Vite** 创建的项目）都已预配置好 `Jest`，让你可以轻松上手。然而，如果你正在使用自定义配置，则可能需要手动配置 `Jest`。为了简化测试流程，你可以在 `package.json` 文件中按如下方式定义测试脚本：

```json
"scripts": {
  "test": "jest"
}
```

通过此配置，你可以使用 `npm test` 命令便捷地运行测试。`Jest` 的零配置方法简化了测试过程，让你能够专注于编写有效的测试，而无需为配置问题烦恼。

### 配置 React Testing Library

`React Testing Library` 可以与 `Jest` 无缝协作。为了增强测试能力，请安装额外的软件包 `@testing-library/jest-dom`，它提供了像 `toBeInTheDocument()` 和 `toHaveTextContent()` 这样的自定义匹配器。安装完成后，你可以将以下设置包含在项目的 `setupTests.js` 文件中（如果该文件存在）：

```javascript
import '@testing-library/jest-dom';
```

这样可以确保你所有的测试都能使用 `React Testing Library` 提供的自定义匹配器。

### 配置 Cypress

对于 `Cypress`，可能需要一些最小配置来指定测试文件夹并自定义行为。默认情况下，`Cypress` 会扫描 `cypress/integration` 文件夹以查找测试文件。你可以更新 `cypress.json` 配置文件以添加其他设置，例如应用的 base URL：

```json
{
  "baseUrl": "http://localhost:3000",
  "viewportWidth": 1280,
  "viewportHeight": 720
}
```

要运行 `Cypress` 测试，请执行以下命令：

```bash
npx cypress open
```

这会打开 `Cypress` 测试运行器，允许你选择并运行端到端测试用例。

## 单元测试

单元测试是软件开发中的一项基本实践，它专注于独立验证各个功能片段。使用 `Jest`（一个流行的 JavaScript 测试框架），我们可以创建快速、可靠的测试，以确保特定的函数、工具或 React 组件按预期工作。

单元测试旨在验证应用程序中最小的可测试部分，例如工具函数或组件。通过独立测试这些单元，我们可以在开发过程中尽早发现错误，并为应用程序构建坚实的基础。工具函数是单元测试的常见候选，因为它们封装了可重用的逻辑。让我们来看一个测试简单函数的例子。

```javascript
// utils.jsx
export function add(a, b) {
  return a + b;
}
// utils.test.js
import { add } from './utils';
test('adds two numbers correctly', () => {
  expect(add(2, 3)).toBe(5);
});
```

列表 14-2 使用 Jest 对工具函数进行单元测试

在列表 14-2 中，测试通过检查 `2` 和 `3` 的和是否等于 `5` 来验证 `add` 函数按预期工作。这确保了该工具函数正确执行其基本操作。类似地，也可以测试 React 组件，以确保它们根据其 props 和 state 渲染预期的输出。让我们来看一个例子。

```javascript
// Greeting.jsx
const Greeting = ({ name }) => {
  return <div>Hello, {name}!</div>;
}
export default Greeting;
// Greeting.test.js
import { render, screen } from '@testing-library/react';
import Greeting from './Greeting';
test('renders greeting message', () => {
  render(<Greeting name="John" />);
  expect(screen.getByText('Hello, John!')).toBeInTheDocument();
});
```

列表 14-3 使用 React Testing Library 对 React 组件进行单元测试

在列表 14-3 中，`Greeting` 组件被渲染，其 `name` prop 设置为 "John"。使用 `screen.getByText` 函数定位预期的文本，并使用 `toBeInTheDocument` 匹配器验证包含问候消息的元素是否存在于渲染输出中。

## 集成测试

集成测试确保应用程序中的多个组件或模块能够协同工作。与专注于代码孤立部分的单元测试不同，集成测试评估组件之间的交互，帮助开发者发现模块组合时可能出现的问题。这类测试对于验证 React 应用程序中复杂的用户流程和状态变化尤其有价值。

在列表 14-4 的例子中，`Counter` 组件包含一个按钮，点击该按钮可以增加显示的数字。

## 列表 14-4：Counter 组件的集成测试

```javascript
// Counter.jsx
const Counter = () => {
  const [count, setCount] = React.useState(0);
  return (
    <div>
      Count: {count}
      <button onClick={() => setCount(count + 1)}>Increment</button>
    </div>
  );
}
export default Counter;

// Counter.test.js
import { render, screen, fireEvent } from '@testing-library/react';
import Counter from './Counter';

test('increments count on button click', () => {
  render(<Counter />);
  const button = screen.getByText('Increment');
  fireEvent.click(button);
  expect(screen.getByText('Count: 1')).toBeInTheDocument();
});
```

在列表 14-4 中，集成测试验证了 `Counter` 组件在与按钮交互时的行为是否符合预期。`render` 方法会将组件挂载到由 React Testing Library 提供的模拟 DOM 环境中。`screen.getByText` 函数识别出 "Increment" 按钮，而 `fireEvent.click` 函数则模拟用户点击该按钮。点击事件发生后，测试通过使用 `toBeInTheDocument` 匹配器检查文档中是否存在文本来确认显示文本是否已更新为 "Count: 1"。