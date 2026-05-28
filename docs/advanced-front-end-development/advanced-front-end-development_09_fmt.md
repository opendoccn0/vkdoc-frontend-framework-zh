# JSX 的基本规则

`JSX` 虽然与 `HTML` 相似，但它遵循自己的一套规则和语法约定，以确保与 `JavaScript` 和 React 组件系统的无缝集成。理解这些规则对于避免常见错误以及充分利用 `JSX` 在构建动态用户界面方面的能力至关重要。

## 每个表达式必须有一个根元素

`JSX` 的基本规则之一是，每个 `JSX` 表达式必须仅有**一个根元素**。这一要求强制了清晰的层次结构，并确保 React 能够正确管理虚拟 `DOM`。例如，清单 4-2 中的 `JSX` 代码片段是无效的，因为它试图返回两个同级根元素。

```javascript
// 这会导致错误
const invalidElement = <Hello /><World />;
```

清单 4-2：无效的 JSX 表达式

要解决此问题，请将两个元素包裹在单个父元素中，例如 `<div>`。这会创建一个单一的根元素，满足 `JSX` 的要求，如清单 4-3 所示。

```javascript
const validElement = (
  <div>
    <Hello />
    <World />
  </div>
);
```

清单 4-3：有效的 JSX 表达式

虽然此示例使用 `<div>` 作为父元素，但现代 React 允许使用一种称为**片段**（`<>` 和 `</>`）的简写语法，这可以避免向 `DOM` 中添加不必要的包装元素，如清单 4-4 所示。

```javascript
const validElementWithFragment = (
  <>
    <Hello />
    <World />
  </>
);
```

清单 4-4：使用片段的有效 JSX 表达式

## 每个标签都必须闭合

`JSX` 的另一条关键规则是**每个标签都必须闭合**，即使是像 `<img>` 或 `<br>` 这样的自闭合元素也是如此。虽然 `HTML` 允许未闭合的标签，但 `JSX` 强制执行更严格的语法以避免歧义。例如，`<img>` 标签必须在闭合尖括号前包含一个正斜杠（`/`），如清单 4-5 所示。

```javascript
const element = <img src="photo.jpg" />;
```

清单 4-5：自闭合 JSX 表达式

这种语法确保了 `JSX` 的一致性和明确性，尤其是在处理嵌套组件或复杂的 `UI` 结构时。

## 使用花括号嵌入 JavaScript 表达式

`JSX` 最强大的特性之一是能够使用花括号（`{}`）直接在标记中嵌入 **JavaScript 表达式**。这允许你动态地插入值、调用函数或计算表达式，从而在定义 `UI` 时实现高度的灵活性。例如，你可以使用 `JavaScript` 变量来个性化问候语，如清单 4-6 所示。

```javascript
const name = "Alice";
const element = <h1>Hello, {name}!</h1>;
// 输出：Hello, Alice!
```

清单 4-6：使用花括号将 JS 嵌入 JSX 表达式

> **提示**
>
> `JSX` 表达式不是字符串。它们是编译为 `React.createElement()` 调用的 `JavaScript` 表达式，这些调用会为 React 构建组件树。

这些花括号可以包含任何有效的 `JavaScript` 表达式，包括函数调用、条件语句和数学运算，如清单 4-7 中的其他示例所示。

```javascript
const currentTime = new Date().toLocaleTimeString();
const element = <p>The current time is {currentTime}.</p>;
```

清单 4-7：JSX 表达式附加示例

这种动态特性使 `JSX` 远比静态的 `HTML` 强大，因为它允许你将逻辑和数据直接集成到标记中。需要注意的是，**JSX 表达式不是字符串**。它们是 `JavaScript` 对象，由 React 的编译器转换为 `React.createElement` 函数调用。此过程构建组件树，使 React 能够高效地管理对 `DOM` 的更新。

通过遵循这些基本规则，`JSX` 为构建用户界面提供了一种健壮且灵活的语法。这些规则不仅确保你的 `JSX` 代码在语法上是正确的，而且使你的组件具有可预测性并易于调试。随着我们的深入，这些原则将成为创建动态交互式 React 应用程序的基础。