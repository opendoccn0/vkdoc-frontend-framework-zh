# 4. 使用 React Hook Form 构建表单

在上一章中，我讨论了 React Hook Form 的核心——`useForm`钩子。我讲解了如何使用`useForm`钩子构建基本表单，以及`useForm`钩子返回的每个对象和函数的作用。

在本章中，我将使用 React Hook Form 构建几个表单。我将首先描述要构建的内容，然后逐步使用 React Hook Form 构建这些表单，以便你能够透彻理解。

## BMI 计算器

在本节中，我将开发一个 BMI 计算器。该表单将具备以下显著特点：

- 一个包含身高和体重两个数字字段的表单。
- 身高和体重字段为必填项，因为计算 BMI 需要这两个值。当执行验证时，相应的验证错误信息（例如，身高为必填项等）将显示在每个字段下方。
- 提交表单后，将根据公式：体重（千克）/ 身高（米）² 计算 BMI，计算结果将显示在提交按钮旁边。

首先，我将编写表单的 HTML 代码。它将包含一个 React 组件，该组件返回一个带有两个输入字段和一个提交按钮的 `form` 标签，如清单 4-1 所示。

```
export default function BMI() {
return (

计算
BMI：

);
}
```

清单 4-1：BMI 计算器的 HTML 骨架

样式设计不是我们的首要任务，但我仍会为其应用一些基本样式，如清单 4-2 所示。

```
input {
margin-bottom: 10px;
padding: 12px;
border-radius: 4px;
border: 1px solid black;
display: block;
}
p {
margin: 0;
}
.error {
margin-bottom: 5px;
color: red;
font-size: 14px;
}
.footer {
display: flex;
align-items: center;
gap: 12px;
}
.result {
font-size: 14px;
}
```

清单 4-2：BMI 表单的 CSS 样式

表单的外观大致如图 4-1 所示。

![](img/622788_1_En_4_Fig1_HTML.jpg)

BMI 计算器界面的屏幕截图，包含以米为单位的身高和以千克为单位的体重的输入字段，一个“计算”按钮以及一个显示“BMI：”等待结果的标签。

图 4-1：BMI 计算器表单

现在，我们开始向表单中添加与 React Hook Form 相关的代码。首先，我将为 `useForm` Hook 定义类型，如清单 4-3 所示。由于表单中有两个字段（身高和体重），且二者均为 `number` 类型，因此表单的类型如下所示。

```
interface FormData {
height: number;
weight: number;
}
```

清单 4-3：`useForm` 的 `FormData` 类型

然后，我将在 BMI 组件内部调用 `useForm` Hook，并将 `FormData` 类型传递给它，如清单 4-4 所示。

```
import { useForm } from "react-hook-form";
export default function BMI() {
const {
register,
handleSubmit,
formState: { errors },
} = useForm();
```

清单 4-4：调用 `useForm` Hook

如前一章所述，`register` 函数是 React Hook Form 运行的关键。`register` 函数会返回特定字段的 `onChange`、`onBlur`、`name` 和 `ref`。

我将把 `register` 函数展开到两个字段中，如清单 4-5 所示。

```

```

清单 4-5：在输入字段中展开 `register` 函数

如你所见，除了 `register` 函数的第一个参数（字段键）外，我还传递了一个对象作为第二个参数，其中包含两个键值对：`required:true` 和 `valueAsNumber:true`。

如果 `required` 属性设为 `true`，则会在表单中为该字段添加一个验证，即如果该字段未输入任何文本，则无法提交表单。

默认情况下，输入文本字段中的任何值都是字符串类型。但是，对于身高/体重字段中输入的文本，我需要数值类型。设置 `valueAsNumber:true` 会将输入的值解析为数字，因此我可以在 `onSubmit` 函数中获取到身高和体重的数值。

现在，我想在表单中显示验证错误。我会在每个字段下方显示各自的验证错误信息。我从 `formState` 对象中获取验证错误，该对象由 `useForm` Hook 返回，如清单 4-4 所示。

`errors` 变量是一个对象。键是字段名，值是以下类型的错误对象，如清单 4-6 所示。

```
{
message: string;
type: string;
ref: React.RefObject;
}
```

清单 4-6：错误对象的形状

其中，在必填验证的情况下，`type` 属性的值为 `required`。对于这个特定的表单，我将检查 `errors` 对象是否包含与字段对应的字段键（即存在错误）。然后，我将检查该对象的 `type` 属性值是否为 `required`。如果是，我将为该字段在其下方显示相应的错误信息，如清单 4-7 所示。

```
{errors.height?.type === "required" && (
身高为必填项
)}

{errors.weight?.type === "required" && (
体重为必填项
)}
```

清单 4-7：映射错误信息

现在，我将为表单添加 `onSubmit` 函数。我会将 `handleSubmit` 函数作为 prop 值传递给 `form` 组件的 `onSubmit` 函数，并传入一个自定义的 `onSubmit` 函数作为参数，在其中编写表单提交的代码。该函数会接收表单数据，我将使用我之前在表单描述中提到的公式来计算 BMI 值。

计算完值后，我将设置一个状态，并将其显示在表单底部 BMI 标签的旁边，如清单 4-8 所示。

```
import { useState } from "react"
import { useForm, SubmitHandler } from "react-hook-form"
export default const BMI() {
const [bmi, setBMI] = useState();
const onSubmit: SubmitHandler = (data) => {
const { height, weight } = data;
const bmi = (weight / height ** 2).toFixed(1);
setBMI(bmi);
};
return (

```

清单 4-8：表单提交逻辑

如果你现在输入有效的身高和体重，例如 3 米和 50 千克，然后点击“计算”按钮，你将看到 BMI 值为 5.6 显示在“BMI：”标签旁边，如图 4-2 所示。

![](img/622788_1_En_4_Fig2_HTML.jpg)

BMI 计算器界面的屏幕截图，显示两个输入字段中分别填入了数字 3 和 50，一个“计算”按钮，以及一个显示 BMI 为 5.6 的结果。

图 4-2：通过 BMI 计算器计算出的 BMI 值

就是这样。通过这种方式，我使用 React Hook Form 成功地创建了一个基础表单。

## 注册表单

在本节中，我将构建一个注册表单。该表单具有以下显著特点：

- 包含四个字段：名字、姓氏、电子邮件和密码。
- 名字、电子邮件和密码字段为必填项。电子邮件字段将进行电子邮件格式验证，确保文本框中仅能输入有效的邮箱地址。密码字段将进行最小长度验证，要求至少 10 个字符，以确保密码足够长。执行验证时，各字段下方将显示相应的验证错误信息，例如“名字为必填项”等。
- 提交表单时，表单数据将被发送至一个模拟端点 `/signup`。
- 提交过程中，提交按钮文本将从 `Signup` 变为 `Submitting ...`。在提交过程中，或当没有任何输入字段被修改时，提交按钮将被禁用。
- 将集成第三方 UI 组件库（Material UI）。

表单的基本 HTML 结构如代码清单 4-9 所示。

```
export default function Signup() {
return (

Signup

);
}
```

代码清单 4-9：注册表单的 HTML 骨架

我将应用一些基本样式，如代码清单 4-10 所示。

### CSS 样式

```css
* {
box-sizing: border-box;
}
.form-container {
width: 400px;
display: grid;
grid-template-columns: 200px 200px;
column-gap: 10px;
}
input {
margin-bottom: 10px;
padding: 12px;
border-radius: 4px;
border: 1px solid black;
display: block;
width: 100%;
}
.error {
margin: 0;
margin-bottom: 10px;
color: red;
font-size: 14px;
}
```

代码清单 4-10 注册表单的 CSS 样式

表单的外观将类似于图 4-3。

![图 4-3 注册表单](img/622788_1_En_4_Fig3_HTML.jpg)

一个用于用户注册的数字表单，显示名字、姓氏、电子邮件和密码字段，字段下方有一个 `Signup` 按钮。每个字段在矩形框内都有相应的标签。

### 定义 `useForm` 钩子的类型

现在我将为 `useForm` 钩子定义类型。由于我有四个字段，且它们都是 `string` 类型，因此类型将如代码清单 4-11 所示。

```typescript
interface FormData {
firstName: string;
lastName: string;
password: string;
email: string;
}
```

代码清单 4-11 `useForm` 钩子的 `FormData` 类型

### 调用 `useForm` 钩子

随后我将调用 `useForm` 钩子，并传入此类型，如代码清单 4-12 所示。

```typescript
import { useForm } from "react-hook-form";
export default function Signup() {
const {
register,
handleSubmit,
formState: { errors },
} = useForm();
```

代码清单 4-12 调用 `useForm` 钩子

### 展开 `register` 函数

现在我将把 `register` 函数展开到所有字段中。由于我知道名字、电子邮件和密码字段是必填项，因此我会在 `register` options 对象中添加 `required:true`，如代码清单 4-13 所示。

```typescript
// 代码清单 4-13 在输入字段中展开 register 函数
```

### 添加模式匹配验证

现在我想为电子邮件字段添加模式匹配验证。这可以通过在 `register` options 参数中传递一个 `pattern` 属性轻松实现，该属性的值是一个正则表达式。如果对应的输入值与该正则表达式不匹配，则会为该模式添加一个验证错误。

电子邮件正则表达式如代码清单 4-14 所示。

```regex
/^[\w\-\.]+@([\w-]+\.)+[\w-]{2,4}$/
```

代码清单 4-14 电子邮件的正则模式

其中

* `^[\w\-\.]+` 匹配字符串开头，包括单词字符、`-` 和 `.`，重复一次或多次。
* `@` 匹配 `@` 字符。
* `([\w-]+\.)+` 匹配单词字符一次或多次。`\.` 匹配一个点。
* `[\w-]{2,4}$` 匹配字符串结尾，单词字符长度在 2 到 4 之间。

我将把这个模式传递给 `register` options 的 `pattern` 属性，如代码清单 4-15 所示。

```typescript
// 代码清单 4-15 在 register options 中传递 pattern 属性
```

### 添加最小长度验证

类似地，对于密码，我想添加最小长度验证。这可以通过在 `register` options 的 `minLength` 属性中传入所需长度来轻松实现，如代码清单 4-16 所示。

```typescript
// 代码清单 4-16 在 register options 中传递 minLength 属性
```

### 映射错误信息

让我们映射错误。使用 `required` 时，我仅在 `type` 值为 `required` 时映射必填项错误。现在对于其他错误类型，如 `pattern`，我仅在 `type` 值为 `pattern` 时显示错误，以此类推。代码如代码清单 4-17 所示。

```jsx
{errors.firstName?.type === "required" && (
名字为必填项
)}

{errors.email?.type === "required" && (
邮箱为必填项
)}
{errors.email?.type === "pattern" && (
邮箱格式无效
)}

{errors.password?.type === "required" && (
密码为必填项
)}
{errors.password?.type === "minLength" && (
密码应至少包含 10 个字符
)}
```

代码清单 4-17 映射错误信息

### 添加表单提交逻辑

现在我将为表单添加 `onSubmit` 功能。如最初所述，我会将表单数据发送至模拟端点 `/signup`，如代码清单 4-18 所示。

```typescript
import { SubmitHandler } from "react-hook-form";
export default function Signup() {
const onSubmit: SubmitHandler = (data) => {
fetch("/signup", {
method: "post",
body: JSON.stringify(data),
});
};
return (
// 代码清单 4-18 添加表单提交逻辑
```

### 使用 `isDirty` 和 `isSubmitting`

现在我想为提交按钮添加一些最初描述的功能。为此，我将从 `formState` 中获取 `isDirty` 和 `isSubmitting` 值，如代码清单 4-19 所示。

```typescript
const {
register,
handleSubmit,
formState: { errors, isDirty, isSubmitting },
} = useForm();
```

代码清单 4-19 从 `formState` 中提取 `isDirty` 和 `isSubmitting`

利用这些值，如果 `isDirty` 为 `false` 或 `isSubmitting` 为 `true`，我将禁用提交按钮。此外，如果 `isSubmitting` 为 `true`，我会将提交按钮文本从 `Signup` 改为 `Submitting ...`，如代码清单 4-20 所示。

```jsx
{isSubmitting ? "Submitting..." : "Signup"}
```

代码清单 4-20 使用 `isDirty` 和 `isSubmitting`

为了看到 `isSubmitting` 的效果，我将在 `onSubmit` 函数中添加一个 1 秒的模拟延迟，如代码清单 4-21 所示。

```typescript
const sleep = (timeout: number) =>
new Promise((resolve) => {
setTimeout(resolve, timeout);
});
const onSubmit: SubmitHandler = async (data) => {
await sleep(1000);
fetch("/signup", {
method: "post",
body: JSON.stringify(data),
});
};
```

代码清单 4-21 在 `onSubmit` 函数中添加模拟延迟

现在你将能够看到 `isSubmitting` 的效果。当没有字段被修改时，按钮最初是禁用的。在提交过程中，提交按钮的文本将从 `Signup` 改变为 `Submitting ...`，并且按钮将被禁用，以避免多次提交。

### 集成受控组件

通常，前端开发人员在处理用户界面时，不会自己从头构建组件，而是使用如 Material UI 等第三方库中的 UI 组件。

然而，这些库大多提供的是`受控组件`，而你知道 React Hook Form 是以`非受控`方式工作的。为了集成受控组件（无论是你自己开发的还是第三方的），你需要使用 React Hook Form 提供的 `Controller` 接口。

我将从 React Hook Form 中导入 `Controller` 组件，然后用它来替代我们通常使用的输入字段。

这个组件的主要属性是 `control`，它来自 `useForm` 钩子。在 `name` 属性中，你需要传入字段的键名。你可以在 `Controller` 组件的 `rules` 属性中传递注册选项。最后，在 `render` 属性中，我将渲染从 Material UI 获取的受控 `TextField` 组件。

为了演示，我将使用这个 `Controller` 组件来替换名字输入字段，如清单 4-22 所示。同样的原则也适用于其他需要集成的场景。

```
import { Controller, SubmitHandler, useForm } from "react-hook-form";
import { TextField } from "@mui/material";
export default function Signup() {
const {
register,
handleSubmit,
control,
formState: { errors, isValid, isDirty, isSubmitting },
} = useForm();
return (

 (

)}
/>
{errors.firstName?.type === "required" && (
First Name is required
)}

清单 4-22
在 `React Hook Form` 中集成受控组件
```

将名字输入字段替换为 `Material UI` 的 `TextField` 后的表单，将如图 4-4 所示。

![](img/622788_1_En_4_Fig4_HTML.jpg)

一张注册表单的截图，包含名字、姓氏、电子邮件和密码字段。名字字段使用了 `Material UI` 的 `TextField` 组件。输入字段下方有一个“注册”按钮。

图 4-4

集成 `Material UI` `TextField` 组件

## 本章小结

在本章中，我使用 `React Hook Form` 构建了两个表单：一个 BMI 计算器和一个注册表单。你了解了如何利用表单的详细信息，构建带有验证功能以及许多其他自定义功能的表单。

在下一章中，我将深入探讨 `React Hook Form` 的验证功能。