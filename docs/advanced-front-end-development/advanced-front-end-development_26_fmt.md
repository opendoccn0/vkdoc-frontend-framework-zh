# 11. 表单处理与验证

表单是用户与 Web 应用程序交互的主要方式。它们能够出于用户身份验证、产品搜索和订单提交等目的收集数据。在 React 中，可以通过使用`受控组件`和`非受控组件`来简化表单处理。本章将涵盖这两种方法，深入探讨`验证技术`，探索第三方库，并实现一个实用的结账表单示例。

## 受控组件与非受控组件

### 受控组件

受控组件是 React 中的核心概念，它简化了表单数据的管理流程。这类组件完全依赖 React 的 state 来管理和控制表单输入的值。在这种方法中，每个输入字段都绑定到组件中的某个状态变量，任何对输入值的更改都由事件（如 `onChange`）处理，该事件会更新对应的状态变量。这确保 React 始终能控制表单中显示的数据，提供了一种无缝同步用户界面 (UI) 与应用程序状态的方式。

受控组件的主要优势之一是能够轻松地进行验证。由于输入值由 React state 管理，开发者可以轻松地在同一个 `onChange` 或 `onSubmit` 处理程序中融入验证逻辑。例如，你可以在用户输入时立即检查电子邮件是否有效，或者在必填字段为空时阻止提交。另一个显著优势是 UI 与应用程序状态之间的完全同步。这种同步不仅确保了数据的一致性，还允许开发者通过简单地修改 state 来预填充表单数据，或以编程方式重置表单。在需要实时反馈（如错误消息或动态输入验证）的复杂表单中，受控组件尤其有用。它们声明式的特性与 React 的设计理念完美契合，使得表单管理既可预测又高效，如列表 11-1 所示。

```jsx
const ControlledExample = () => {
const [username, setUsername] = React.useState("");
const handleChange = (e) => {
setUsername(e.target.value);
};
return (

Username:

Typed Username: {username}

);
}
列表 11-1
受控组件
```

这个示例展示了 React 中受控组件的精髓。`username` 状态直接绑定到输入字段的值，用户所做的任何更改都通过 `onChange` 事件处理，该事件用新值更新状态。这种设置确保 React 完全控制表单数据，使得应用程序状态和 UI 保持完美同步。此外，由于状态驱动组件，开发者可以轻松地以编程方式操作表单，或在用户交互期间验证输入数据。这使得受控组件非常适合需要动态表单更新或实时验证的场景。

### 非受控组件

在非受控组件中，表单元素的状态不由 React 管理，而是由 DOM 自身管理。这种方法利用 React 的 `ref` 来直接与 DOM 元素交互，以获取其当前值。由于 React 不维护其状态中的输入值，非受控组件非常适合需要对表单数据进行最少交互的场景，例如简单的、一次性数据收集表单。这种方法还减少了状态管理的开销，使其成为特定用例的轻量级选项，如列表 11-2 所示。

```jsx
const UncontrolledExample = () => {
const inputRef = React.useRef();
const handleSubmit = (e) => {
e.preventDefault();
alert(`Input value: ${inputRef.current.value}`);
};
return (

Username:

Submit

);
}
列表 11-2
非受控组件
```

这个示例说明了非受控组件如何通过使用 `ref` 属性直接访问 DOM 元素的值来工作。与受控组件不同，输入的值不存储在 React 的 state 中，而是在需要时直接获取。这种方法很简单，避免了持续更新状态的需要，使其成为不需要实时验证或动态行为的表单的理想选择。然而，它限制了 React 对表单输入提供的灵活性和控制力。

## 处理用户输入

React 通过利用事件处理来简化管理用户输入的过程。像 `onChange`、`onSubmit` 和 `onClick` 这样的事件使开发者能够创建响应式、可交互的表单，以响应用户的操作。这些事件是 React 表单处理中不可分割的一部分，允许开发者实时捕获和处理用户输入。理解 React 如何处理事件是构建健壮且响应式应用程序的关键。

React 使用一个合成事件系统来包装原生 `DOM` 事件。该系统在不同的浏览器中提供一致的接口，确保无缝的开发者体验。React 中的事件处理程序被编写为接受事件对象作为参数的函数。该对象包含有关事件的所有详细信息，例如 `target 元素`、`输入值` 和 `事件类型`。

### OnChange 事件

无论何时输入元素的值发生变化，`onChange` 事件都会被触发。此事件通常用在`受控组件`中，用最新的用户输入来更新状态，如列表 11-3 所示。

```jsx
const InputExample = () => {
const [text, setText] = React.useState("");
const handleChange = (e) => {
setText(e.target.value); // 用输入的值更新状态
};
return (

Enter Text:

You typed: {text}

);
}
列表 11-3
基础输入处理
```

`onChange` 事件用于检测输入字段的变化，允许开发者动态处理用户输入。在这个例子中，每当输入值发生变化时，`handleChange` 函数就会被触发。此函数从事件对象中捕获新值，并用它来更新 `text` 状态。通过将输入的 `value` 属性绑定到 `text` 状态，React 确保 UI 实时反映最新的输入。输入字段和状态之间的这种同步使表单具有响应性和交互性，在用户输入时提供即时反馈。

### OnSubmit 事件

当表单被提交时，`onSubmit` 事件会被触发。React 允许开发者阻止默认的表单提交行为（重新加载页面）并以编程方式处理提交，如列表 11-4 所示。

```jsx
const FormSubmitExample = () => {
const [email, setEmail] = React.useState("");
const handleSubmit = (e) => {
e.preventDefault(); // 阻止默认的表单提交
alert(`Email submitted: ${email}`);
};
return (

Email:
 setEmail(e.target.value)}
/>

Submit

);
}
列表 11-4
处理表单提交
```

`onSubmit` 事件绑定到 `<form>` 元素上，使 React 能够以编程方式处理表单提交。在示例中，当表单提交时，`handleSubmit` 函数被触发。此函数通过调用 `e.preventDefault()` 来阻止浏览器的默认行为，例如重新加载页面。相反，它以受控的方式处理表单数据。此外，输入字段的值使用 `onChange` 处理程序进行动态管理，确保状态随用户输入实时更新。这种组合允许一个无缝且高效的表单提交过程。

### 组合事件

React 支持将多个事件组合起来，创建复杂的交互式表单。例如，你可以使用 `onBlur` 在用户离开输入字段时进行验证，或使用 `onFocus` 在用户聚焦输入时提供反馈，如清单 11-5 所示。

```jsx
const BlurFocusValidationExample = () => {
const [username, setUsername] = React.useState("");
const [error, setError] = React.useState("");
const [focusMessage, setFocusMessage] = React.useState("");
const handleBlur = () => {
if (username.trim() === "") {
setError("用户名不能为空。");
} else {
setError("");
}
};
const handleFocus = () => {
setFocusMessage("请输入有效的用户名（例如，至少 3 个字符）。");
};
return (

用户名:
 setUsername(e.target.value)}
onBlur={handleBlur}
onFocus={handleFocus}
/>

{focusMessage && {focusMessage}}
{error && {error}}

);
}
清单 11-5
使用 onBlur 和 onFocus 进行验证和反馈
```

在此示例中，当用户将焦点从输入字段移开时，`onBlur` 事件用于验证输入，如果字段为空则显示错误消息。此外，当用户聚焦于输入字段时，`onFocus` 事件通过显示一条有用的消息来指导用户输入，从而提供反馈。这种方法展示了如何通过组合多个事件，同时提供上下文相关的反馈和验证，以增强用户体验。

### 事件对象

React 中的事件对象提供了关于已触发事件的详细信息，如清单 11-6 所示，包括：

*   `target`：触发事件的元素
*   `type`：事件类型（例如，`click`、`change`）
*   `preventDefault`：一种阻止浏览器默认行为的方法

```
const EventObjectExample = () => {
  const handleClick = (e) => {
    console.log(`事件类型: ${e.type}`);
    console.log(`目标元素的值: ${e.target.value}`);
  };
  return (
    <button onClick={handleClick}>点击我</button>
  );
}
// 清单 11-6 访问事件属性
```

`e.type` 属性提供了关于触发事件类型的信息，例如 `click` 或 `change` 事件。同时，`e.target.value` 属性用于获取发起事件的元素的当前值，使开发人员能够在事件处理程序中访问和利用用户的输入或交互。

## 表单验证

### 客户端验证

表单验证是确保用户输入在提交前满足必要标准的关键步骤。在 React 中，可以使用状态管理和简单的条件检查来有效实现客户端验证，如清单 11-7 所示。通过在客户端验证输入，开发人员可以向用户提供即时反馈，从而改善整体用户体验，同时减少因无效提交而导致的非必要服务器请求。

验证逻辑通常被整合到 `onChange`、`onBlur` 或 `onSubmit` 事件处理程序中。例如，当用户在表单字段中打字时，你可以实时验证其输入并显示相应的错误消息。或者，你也可以仅在用户尝试提交表单时才进行验证，确保所有字段都满足必要的要求。

```
const BasicValidation = () => {
  const [username, setUsername] = React.useState("");
  const [error, setError] = React.useState("");
  const validate = () => {
    if (username.length < 3) {
      setError("用户名至少需要3个字符");
      return false;
    }
    setError("");
    return true;
  };
  const handleSubmit = (e) => {
    e.preventDefault();
    if (validate()) {
      alert("表单提交成功！");
    }
  };
  return (
    <form onSubmit={handleSubmit}>
      <label>
        用户名:
        <input type="text" value={username} onChange={(e) => setUsername(e.target.value)} />
      </label>
      {error && <div style={{ color: "red" }}>{error}</div>}
      <button type="submit">提交</button>
    </form>
  );
};
// 清单 11-7 基础验证
```

`handleChange` 函数负责在用户输入字段中输入时更新 `name` 状态，确保应用程序实时跟踪最新输入。`handleSubmit` 函数在表单提交时执行，并检查 `name` 字段是否为空。如果验证失败（例如字段留空），则会向用户显示错误消息，并停止表单提交。另一方面，如果验证通过，则会清除错误消息，并成功处理表单数据。此示例突出了如何有效利用 React 的状态管理来实现表单验证逻辑。客户端验证通过提供即时反馈并及早阻止无效提交来减轻服务器负担，在提升用户体验方面发挥着至关重要的作用。

### 实时验证

实时验证是一项用户友好的功能，可在用户输入字段时提供即时反馈。通过利用 React 动态更新状态的能力，开发人员可以实时验证用户输入并显示结果，从而创造更具交互性和吸引力的用户体验。这种方法有助于用户在输入时纠正错误或改进输入，从而降低无效表单提交的可能性并提高整体可用性，如清单 11-8 所示。

```
const PasswordStrength = () => {
  const [password, setPassword] = React.useState("");
  const [strength, setStrength] = React.useState("");
  const handleChange = (e) => {
    const value = e.target.value;
    setPassword(value);
    if (value.length < 6) {
      setStrength("弱");
    } else if (value.length <= 10) {
      setStrength("中等");
    } else {
      setStrength("强");
    }
  };
  return (
    <div>
      <label>
        密码:
        <input type="password" value={password} onChange={handleChange} />
      </label>
      <div>强度: {strength}</div>
    </div>
  );
};
// 清单 11-8 密码强度指示器
```

该示例演示了如何使用密码强度指示器实现实时验证。每当用户在密码字段中键入时，`handleChange` 函数会更新 `password` 状态。同时，它会根据输入密码的长度评估其强度，并相应地更新 `strength` 状态。如果密码长度少于六个字符，则强度被归类为“弱”。对于长度在六到十个字符之间的密码，则被归类为“中等”，而对于长度超过十个字符的密码，则被视为“强”。

反馈信息会立即显示在输入字段下方，为用户在输入时提供明确的密码强度指示。这种实时反馈不仅能增强用户体验，还能引导用户创建更强的密码，确保更好的安全性。这种交互式验证功能在现代应用中越来越被期待，并且可以利用 React 的状态管理功能轻松实现。在下一节中，我们将探讨如何使用第三方库处理更复杂的验证需求。

## 使用第三方库

### Formik

`Formik` 是一个强大的库，可简化 React 应用程序中的表单处理与验证。它提供了一个声明式 API，最大程度减少了样板代码，使开发者能够专注于应用逻辑，而非手动管理表单状态。`Formik` 的突出特性之一是其能与 `Yup` 等验证库无缝集成，从而轻松实施验证规则并显示错误消息。这种组合提供了一种结构化的高效方式，能以最少的工作量处理复杂表单。

在下面的示例中，`Formik` 用于创建一个包含 `email` 输入字段的表单。`initialValues` 属性初始化表单状态，将 `email` 字段的默认值设置为空字符串。`onSubmit` 函数在用户提交表单时处理表单数据。验证规则使用 `Yup` 定义，确保 `email` 字段必须包含有效的电子邮件地址且不能留空。`Formik` 的 `<Field>` 组件自动将输入字段绑定到表单状态，减少了显式编写 `onChange` 处理程序的需要。此外，`<ErrorMessage>` 组件会动态显示验证错误消息，向用户提供即时反馈，如清单 11-9 所示。相应的输出如图 11-1 所示。

![](img/637644_1_En_11_Fig1_HTML.jpg)

一个带有标签的电子邮件输入字段和下方蓝色“提交”按钮的表单。

图 11-1 `Formik` 与 `Yup` 集成

```javascript
import { Formik, Form, Field, ErrorMessage } from "formik";
import * as Yup from "yup";

const FormikExample = () => {
  const validationSchema = Yup.object({
    email: Yup.string().email("Invalid email").required("Required"),
  });

  return (
    <Formik
      initialValues={{ email: "" }}
      validationSchema={validationSchema}
      onSubmit={(values) => console.log(values)}
    >
      {() => (
        <Form>
          <label htmlFor="email">Email:</label>
          <Field type="email" name="email" />
          <ErrorMessage name="email" component="div" />
          <button type="submit">Submit</button>
        </Form>
      )}
    </Formik>
  );
};

export default FormikExample;
// 清单 11-9 Formik 与 Yup 集成
```

在这个示例中，`Formik` 的声明式方法通过自动处理状态更新、验证和错误显示，简化了表单管理。使用 `Yup` 定义的 `validationSchema` 强制执行两条关键规则：电子邮件必须有效，且字段不能为空。`Formik` 的 `<Field>` 组件将电子邮件输入绑定到其内部状态，而 `<ErrorMessage>` 组件在验证失败时动态显示错误消息。当用户提交表单时，`onSubmit` 函数将表单值记录到控制台。

此示例展示了 `Formik` 和 `Yup` 如何协同工作以简化表单处理和验证。通过减少样板代码并集中验证逻辑，`Formik` 使得在 React 应用程序中构建健壮且可维护的表单更加容易。这种方法不仅节省了开发时间，还通过实时验证和错误反馈增强了用户体验。

### React Hook Form

`React Hook Form` 是一个轻量级且高性能的库，用于在 React 中管理表单。与 `Formik` 不同，它利用非受控组件，依赖 DOM 来管理表单值。这种方法减少了对 React 状态更新的需求，最大程度减少了重新渲染，并提高了性能，尤其适用于大型或复杂表单。`React Hook Form` 具有高度灵活性，提供了用于验证、错误处理以及与第三方库集成的强大工具，使其成为高效表单处理的绝佳选择，如清单 11-10 所示。

# React 表单处理与验证示例

```javascript
import { useForm } from "react-hook-form";

const HookFormExample = () => {
const {
register,
handleSubmit,
formState: { errors }, // 在 v7+中访问 errors 的正确方式
} = useForm();

const onSubmit = (data) => console.log(data);

return (
<form onSubmit={handleSubmit(onSubmit)}>
<label htmlFor="email">Email:</label>
<input type="email" {...register("email", { required: true })} />
{errors.email && <span>{errors.email.message}</span>}
<button type="submit">Submit</button>
</form>
);
};

export default HookFormExample;
// 清单 11-10 使用 React Hook Form 进行电子邮件验证
```

在示例中，`useForm`钩子提供了`register`、`handleSubmit`和`errors`等基本工具。`register`函数将输入字段绑定到`React Hook Form`，从而可以直接应用验证规则。此处，电子邮件字段被标记为必填项，如果用户试图在未提供值的情况下提交表单，则会动态显示一条错误消息。`handleSubmit`函数封装了提交逻辑，并确保在调用`onSubmit`函数之前执行验证。这种验证与提交逻辑的无缝集成分离了样板代码，并提供了一种简洁、声明式的表单处理方法。此外，`errors`对象会动态跟踪验证问题，使向用户提供实时反馈变得容易。这种方法展示了`React Hook Form`如何简化表单处理和验证，为在 React 应用程序中管理表单提供了一个轻量级且高效的解决方案。

## 示例：结账表单

结账表单旨在简化客户信息收集流程，确保数据有效并可供提交。该表单将收集用户的姓名、电子邮件和收货地址，并执行基本验证与异步验证以提供即时反馈。当所有输入通过验证后，表单将通过 API 调用处理提交数据，模拟真实世界的电商工作流程执行存储或处理操作。如清单 11-11 所示，此示例集成了表单处理和验证的关键特性，打造了稳健且用户友好的结账体验。结账表单的输出结果如图 11-2 所示。

![](img/637644_1_En_11_Fig2_HTML.jpg)

一个包含"姓名"、"电子邮件"和"地址"字段的表单，每个字段均配有文本输入框。字段下方是一个蓝色的"结账"按钮。

图 11-2

带表单处理与验证的结账表单

```javascript
import React from "react";
import "./CheckoutForm.css"; // 导入外部 CSS 样式
const CheckoutForm = () => {
// 用于存储表单数据的状态
const [formData, setFormData] = React.useState({
name: "",
email: "",
address: "",
});
// 用于存储验证错误信息的状态
const [errors, setErrors] = React.useState({});
// 验证必填字段的函数
const validate = () => {
const newErrors = {};
if (!formData.name.trim()) newErrors.name = "姓名为必填项";
if (!formData.email.includes("@")) newErrors.email = "电子邮件格式无效";
if (!formData.address.trim()) newErrors.address = "地址为必填项";
setErrors(newErrors);
// 若没有错误则返回 true
return Object.keys(newErrors).length === 0;
};
// 处理表单提交
const handleSubmit = (e) => {
e.preventDefault();
if (validate()) {
console.log("表单已提交:", formData);
}
};
// 处理输入字段变化并更新状态
const handleChange = (e) => {
setFormData({ ...formData, [e.target.name]: e.target.value });
};
return (

{/* 姓名字段 */}
姓名：

{errors.name && {errors.name}}
{/* 电子邮件字段 */}
电子邮件：

{errors.email && {errors.email}}
{/* 地址字段 */}
地址：

{errors.address && {errors.address}}
{/* 提交按钮 */}
结账

);
};
export default CheckoutForm;
清单 11-11
结账表单
```

此结账表单展示了在 React 应用中实现表单处理、验证与提交的全面方案。`formData`状态用于管理姓名、电子邮件和地址字段的输入值，而`errors`状态则跟踪每个字段的验证信息，确保用户在输入无效或不完整信息时能获得即时反馈。基本验证通过`validate`函数实现，该函数检查所有字段是否已填写，并使用正则表达式验证电子邮件格式是否有效。验证错误信息借助条件渲染在相关字段旁动态显示，从而提升用户体验。

该表单还集成了异步验证与提交功能。`handleSubmit`函数首先验证输入内容，若检测到错误则阻止提交。输入验证通过后，函数通过 API 调用模拟端点(`https://api.example.com/checkout`)处理表单数据。提交成功后，将显示成功消息告知用户；若提交失败，则会显示错误消息提醒用户问题所在，确保每一步都有清晰的沟通。此外，`isSubmitting`状态用于在 API 调用期间禁用提交按钮并向用户提供反馈，防止重复提交并增强可用性。这一全面的实现展示了 React 中处理表单的最佳实践，融合了实时验证、异步操作和友好的用户反馈。

## 总结

本章全面探讨了 React 中的表单处理与验证，涵盖了有效管理用户输入的多种技术与工具。我们首先分析了受控组件与非受控组件的区别，着重说明受控组件依赖 React 状态管理输入，而非受控组件则利用 DOM 实现更简单的使用场景。随后，我们深入研究了实时验证技术，该技术可在用户输入时提供即时反馈，确保更顺畅、更互动的用户体验。

本章还介绍了异步验证以及`Formik`和`React Hook Form`等第三方库的使用。`Formik`简化了表单状态管理，并能与`Yup`等验证库无缝集成，实现基于模式的验证。而`React Hook Form`则利用非受控输入并通过最小化重渲染来提升性能。这些库通过实际示例进行了演示，展示了如何在 React 应用中实现高效且用户友好的表单。

为了巩固这些概念，我们构建了一个功能完整的结账表单应用。此示例集成了状态管理、验证、错误处理和 API 调用，展示了如何在真实场景中应用这些技术。该表单融合了基本验证与异步验证，在提交前提供即时反馈并确保数据完整性。这些示例共同为现代 React 应用中的表单处理与验证奠定了坚实基础。

在下一章中，我们将探讨**路由与导航**，学习如何使用`React Router`实现动态导航、嵌套路由及更多功能，从而在单页面应用中实现无缝切换并提升用户体验。