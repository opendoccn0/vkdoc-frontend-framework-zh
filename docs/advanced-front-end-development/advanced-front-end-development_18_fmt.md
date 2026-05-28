# 7. 组件化思维

React 的强大之处在于它能够将复杂的用户界面分解成小巧、可复用且模块化的组件。这种组件驱动架构帮助开发者创建可扩展、可维护且灵活的应用。在本章中，我们将学习如何通过“组件化思维”来设计用户界面，探索创建模块化结构的最佳实践，并通过一个实际示例将这些理念串联起来。

## 理解组件

其核心在于，`组件`是 UI 中的一个独立单元。每个组件封装了其结构（HTML）、行为（逻辑）和样式（CSS），使其更易于复用和管理。无论你是在设计一个简单的按钮还是一个完整的仪表盘，组件都允许你将界面划分为更小的部分，并使它们无缝协作。以`按钮`组件为例，如代码清单 7-1 所示。

```javascript
function Button(props) {
  return <button>{props.label}</button>;
}
```

代码清单 7-1 按钮组件

这个简单的 `Button` 组件接受一个 `label` 属性，允许你使用不同的文本复用它，如代码清单 7-2 所示。

代码清单 7-2 可复用的按钮组件

与其编写重复的 HTML，你只需构建一次然后随处复用。

> **注**：组件可以是`函数式组件`或`类组件`。由于函数式组件简单且与钩子兼容，在现代 React 应用中使用更为普遍。

## 为何采用组件化方法？

组件化思维不仅仅是 React 的一种惯例，它更是一种设计哲学。采用这种方法，你将获得几个优势：

1.  **复用性**：组件可在整个应用程序中复用，减少了重复工作和开发成本。例如，一个 `Card` 组件可复用于展示产品、用户资料或文章。

2.  **可维护性**：较小的组件更容易调试、测试和增强，且不影响应用程序的其他部分。

3.  **可扩展性**：随着应用程序的增长，组件驱动设计确保了代码库保持有序和模块化。

4.  **关注点分离**：逻辑、样式和标记被封装在一起，使得组件自成一体，更易于理解。

> **提示**：将组件视为构建块。就像乐高积木一样，小积木可以组合成复杂的 UI。

## 组件化思维的步骤

将 UI 分解为组件需要系统的方法。以下是设计 React 应用的结构化方式。

首先审视 UI 设计（或线框图），识别出不同的部分。每个服务于特定目的的部分都可考虑作为一个组件。例如，在一个`购物车页面`中，UI 可能包括：

*   用于显示应用名称的`标题`

*   显示购物车中商品的`商品列表`

*   显示总价和“结算”按钮的`购物车摘要`

接下来，将页面划分为较小的、可管理的组件。以购物车为例，你可以创建一个层级结构：

![购物车页面结构示意图，显示了层级。顶层是 `ShoppingCartPage`，分支出三个部分：红色的 `Header`、带有子分支 `ProductItem` 的 `ProductList`，以及 `CartSummary`。](img/637644_1_En_7_Figa_HTML.jpg)

在此阶段：

*   `Header` 是一个独立的组件，用于显示导航。

*   `ProductList` 负责包含一系列 `ProductItem` 组件。

*   `CartSummary` 处理价格计算和结算操作。

一旦组件被识别出来，就需要确定它们如何交互。父组件（如 `ProductList`）管理数据，并通过属性将其传递给子组件（`ProductItem`）。代码清单 7-3 到 7-5 分别展示了 `ProductItem`、`ProductList` 和 `ShoppingCartPage` 组件。

```javascript
function ShoppingCartPage() {
  const products = [
    { id: 1, name: 'Laptop', price: 1000 },
    { id: 2, name: 'Phone', price: 500 },
  ];
  return <ProductList products={products} />;
}
```

代码清单 7-5 `ShoppingCartPage` 组件

```javascript
const ProductList = ({ products }) => {
  return (
    <ul>
      {products.map((product) => (
        <ProductItem key={product.id} name={product.name} price={product.price} />
      ))}
    </ul>
  );
}
```

代码清单 7-4 `ProductList` 组件

```javascript
const ProductItem = ({ name, price }) => {
  return (
    <li>
      <span>{name}</span>
      <span>Price: ${price}</span>
    </li>
  );
}
```

代码清单 7-3 `ProductItem` 组件

在此：

*   `ProductList` 负责渲染列表。

*   `ProductItem` 是一个可复用的子组件，用于显示单个商品的详细信息。

*   数据通过属性从父组件（`ShoppingCartPage`）流向子组件。

从构建较小的组件（如 `ProductItem`）开始，然后逐步将它们组合成更大的组件。一种常见的 React 策略是`自下而上的开发`，即先实现单个组件，再将其集成到父组件中。

## 组件类型

React 组件主要分为两种类型。

### 函数式组件

函数式组件是`JavaScript 函数`，接受属性作为输入，并返回 `JSX`（JavaScript XML）来渲染 UI 元素。作为 React 现代开发方法的一部分引入，函数式组件相比类组件更简单、更简洁且更易于理解。它们现在是构建 React 组件的首选方式。代码清单 7-6 展示了一个函数式组件的例子。

```javascript
function Greeting(props) {
  return <h1>Hello, {props.name}!</h1>;
}
```

代码清单 7-6 函数式组件

### 类组件

类组件是继承了 `React.Component` 的 `ES6 类`。它们用于创建更复杂的组件，这些组件可以管理其`自身状态`并包含`生命周期方法`。虽然在现代 React 开发中更倾向于使用函数式组件，但理解类组件仍然很重要，尤其是在处理较旧的 React 代码库时。代码清单 7-7 展示了一个类组件的例子。

```javascript
class Greeting extends React.Component {
  render() {
    return <h1>Hello, {this.props.name}!</h1>;
  }
}
```

代码清单 7-7 类组件

> **注意**：新项目推荐使用函数式组件。类组件仍然有效，但由于钩子的存在，在现代 React 中已不太推荐使用。

## 可复用性与组合

React 中的组件是用户界面的构建块。为了最大化效率，组件应兼具可复用性和可组合性。可复用性确保单个组件能够以不同的数据或上下文被多次使用，从而减少冗余并提高可维护性。为此，组件应使用 `props` 来接收动态数据，避免在组件内部硬编码值。例如，一个接受 `name` 和 `price` 作为 props 的 `Product` 组件，无需单独实现即可展示不同的商品。通过让组件保持通用且无状态，开发者可以进一步提升其灵活性。无状态组件专注于呈现数据，避免自行管理状态，将此职责交由通过 props 传递数据的父组件。清单 7-8 展示了一个 `Product` 组件可复用性的示例。

```javascript
function Product({ name, price }) {
  return (
    <div>
      <h3>{name}</h3>
      <p>Price: ${price}</p>
    </div>
  );
}
```

清单 7-8 React 中的组件可复用性

组合涉及将较小的组件整合在一起构建复杂的用户界面。React 不鼓励创建庞大、单一的组件，而是提倡将 UI 拆分为更小、模块化的组件，并将它们嵌套在一起。例如，一个应用可以由 `Header`、`ProductList` 和 `CartSummary` 组成，其中 `ProductList` 自身复用了 `ProductItem` 组件来展示单个商品。这种模块化结构使代码清晰、易读且易于维护，同时也促进了关注点的清晰分离。父组件处理状态和行为，而子组件专注于展示。清单 7-9 展示了 React 中组合的示例。

```javascript
function App() {
  return (
    <div>
      <Header />
      <ProductList products={products} />
      <CartSummary total={total} />
    </div>
  );
}
```

清单 7-9 React 中的组件组合

**提示：** 尽量创建无状态组件。让父组件处理状态，并通过 props 将状态传递给子组件。

## 组件设计最佳实践

在设计 React 组件时，遵循最佳实践至关重要，以确保代码保持模块化、可维护且易于测试。单一职责原则指出，每个组件应有且只有一个清晰的目的，聚焦于 UI 或逻辑的特定部分。避免让组件承担过多职责；相反，应将大型组件拆分为更小、可复用的子组件，这些子组件更易于管理和调试。

使用有意义的名称同样重要。像 `ProductCard` 或 `UserProfile` 这样的描述性名称能清晰地表明组件的作用，而像 `Card` 或 `Box` 这样的通用名称，随着应用增长可能会引起混淆。此外，组件应使用 `PropTypes` 或 TypeScript 等工具实现 prop 验证，以确保作为 props 传递的数据类型正确。这能减少运行时错误并提高代码可靠性。

保持组件小巧是一个很好的经验法则。如果一个组件代码超过 200 行，应考虑将其拆分为更小、更聚焦的组件。这能促进可复用性，并确保代码保持简洁和可读。

**注意：** 避免创建处理过多功能或独自渲染整个页面的“上帝组件”。这类组件难以测试、维护和扩展，有悖于 React 基于组件的架构理念。遵循这些最佳实践，你将能设计出模块化、可扩展且在应用生命周期内更易于使用的 React 组件。

## 示例：设计购物车页面

让我们将购物车页面拆分为可复用组件进行设计，如清单 7-10 所示。该应用被结构化为模块化组件，例如 `Header`、`ProductList` 和 `CartSummary`，每个组件服务于特定目的，以增强可维护性和可扩展性。

`Header` 组件显示页面标题，`ProductList` 动态渲染商品列表及其详细信息，`CartSummary` 则汇总总价并附带“结账”按钮。通过将这些组件组合在一起，UI 保持清晰、有条理且易于理解。

图 7-1 展示了购物车页面的输出效果，演示了各组件如何无缝协作，以结构清晰的布局展示商品和购物车摘要。这一设计体现了可复用性和组合的原则，确保了模块化和可扩展的解决方案。

### Header 组件

```javascript
import React from "react";
const Header = () => {
return (

购物车

);
};
export default Header;
```

清单 7-10 购物车应用

### Product 组件

```javascript
import React from "react";
const Product = ({ name, price }) => {
return (

{name}
价格：${price}

);
}
export deafult Product;
```

### ProductList 组件

```javascript
import React from "react";
const ProductList = ({ products }) => {
return (

商品

{products.map((product) => (

{product.name}
价格：${product.price}

))}

);
};
export default ProductList;
```

### CartSummary 组件

```javascript
import React from "react";
const CartSummary = ({ total }) => {
return (

购物车摘要
总价：${total.toFixed(2)}

);
};
export default CartSummary;
```

### 组合页面

购物车界面显示两种商品：一台售价 1000 美元的笔记本电脑和一部售价 500 美元的手机。购物车摘要显示总价为 1500 美元。

**图 7-1** 购物车页面输出效果

```javascript
import React from "react";
import Header from "./Header";
import ProductList from "./ProductList";
import CartSummary from "./CartSummary";
import "./ShoppingCart.css"; // 导入此组件的全局样式
const ShoppingCart = () => {
const products = [
{ id: 1, name: "笔记本电脑", price: 1000 },
{ id: 2, name: "手机", price: 500 },
];
const total = products.reduce((sum, product) => sum + product.price, 0);
return (

);
};
export default ShoppingCart;
```

## 组件化思维中的常见挑战

在 React 中设计组件时，开发者经常遇到几个挑战。一个常见问题是过度组件化，即 UI 被拆分成过多的小组件。虽然模块化至关重要，但组件数量过多可能使代码难以阅读、理解和维护。

另一个挑战是状态管理。决定状态应存在于何处可能很棘手，尤其是在复杂应用中。最佳实践是将状态提升到需要管理或共享它的最近公共祖先组件。这确保了子组件保持无状态，并仅专注于呈现数据。

最后，平衡可复用性和特化性可能很困难。虽然可复用性很重要，但使组件过于通用会使其实现复杂化并降低清晰度。组件应足够灵活以处理各种情况，但不能如此抽象以至于难以使用或理解。找到合适的平衡点可确保组件干净、可维护且可复用，而不会增加不必要的复杂性。

## 总结

在本章中，我们探讨了**以组件为思考核心**来设计应用的概念，这是 React 开发的核心原则。组件是可复用的代码片段，封装了 UI 元素，使应用更易于管理和扩展。通过将 UI 拆分成更小、更易于管理的部分，组件提升了代码库的**可复用性**、**可维护性**和**可扩展性**。

我们讨论了**以组件为思考核心的关键步骤**，包括分析 UI、将其分解为更小的部分、识别可复用的元素，以及定义清晰的组件层级结构。我们着重强调了**可复用性**和**组合**的概念，突出了使用 `props` 传递数据、保持组件小巧且专注，以及将其设计为可组合的重要性。

为了确保设计简洁高效，我们探讨了**最佳实践**，例如遵循**单一职责原则**和验证 `props`，以保持代码的清晰性和可预测性。最后，我们通过构建一个购物车页面实现了**实践示例**。该示例演示了如何创建模块化、可复用的组件（如 `Header`、`ProductList` 和 `CartSummary`），以高效地构建完整的 UI。

在下一章中，我们将深入研究如何通过现代样式技术和最佳实践来增强组件的视觉表现。