# 3. React Hook Form 基础

在上一章中，我将 React Hook Form 与其他 React 表单库（如 `Formik` 和 `Redux Form`）进行了比较，并指出了这些库在性能、底层实现、流行度和社区支持等方面的差异。

本章将讨论 React Hook Form 的基础知识。你将了解该库的一些核心 API，并学习如何使用它们。

## 核心功能

React Hook Form 库的核心是 `useForm` 钩子。这个钩子返回了构建表单所需的一切：从用于输入字段的 `ref`（可用于执行验证），到各个输入字段的变化和失焦处理函数、表单的提交处理函数，以及验证错误信息等。

本节将详细剖析 `useForm` 钩子，以便你了解它期望的参数、返回值以及整体工作方式。

### 基本用法

以下是一个使用 React Hook Form 创建表单的基本示例。

```
import { useForm, SubmitHandler } from "react-hook-form";
type Inputs = {
  name: string;
  email: string;
};
export const BasicForm = () => {
  const { register, handleSubmit } = useForm<Inputs>();
  const onSubmit: SubmitHandler<Inputs> = (data) => console.log(data);
  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("name")} placeholder="名称" />
      <input {...register("email")} placeholder="邮箱" />
      <input type="submit" />
    </form>
  );
};
```

*列表 3-1*：使用 React Hook Form 构建的基础表单

![一个包含“名称”和“邮箱”两个输入字段以及一个“提交”按钮的表单。](img/622788_1_En_3_Fig1_HTML.jpg)

*图 3-1*：使用 React Hook Form 构建的示例表单

如图 3-1 所示，该示例表单包含两个输入字段：“名称”和“邮箱”。我使用了 `useForm` 钩子返回的 `register` 和 `handleSubmit` 函数来处理此表单。`register` 函数用于表单状态管理，`handleSubmit` 函数用于表单提交。这些函数将在本章后续的相应章节中详细解释。

### 使用 TypeScript

如前一章所述，React Hook Form 是一个兼容 TypeScript 的库，这意味着你应该使用类型来充分发挥其能力。在列表 3-1 的开头，你可以看到一个包含 `name` 和 `email` 两个属性的 `Inputs` 类型，这两个属性均为字符串类型。这两个类型属性表明，表单中有两个输入字段预期接收字符串类型的值（即文本字段）。

随后，该类型以泛型的形式传递给了 `useForm` 钩子。这确保了从 `useForm` 钩子中使用的任何属性或函数都将遵循你提供的类型，并为对象属性提供自动补全功能——这些属性必须与传入 `useForm` 钩子的类型中的属性名相对应。此外，如果你使用了不包含在该类型中的字段键，将会触发 TypeScript 错误，这对开发健壮的表单非常有益。

如果你使用 JavaScript，或者你不想这样做，也可以不向 `useForm` 钩子传递任何类型。在 `useForm` 中传递类型并非强制要求。不过，我建议你为 React Hook Form 使用类型，以便在 IDE/文本编辑器中获得适当的代码检查、自动补全和错误提示。

### useForm 的返回值

在最基本的实现中，`useForm` 钩子可以在不传递任何参数的情况下使用。如上例所示，它为我们提供了一些有用的对象和函数，可用于构建表单。让我们逐一介绍。

#### register

```
const { onChange, onBlur, name, ref } = register("firstName");
```

*列表 3-2*：`register` 函数

如列表 3-2 所示，`register` 函数是 `useForm` 钩子返回的核心函数之一。该函数驱动着表单中的每个输入字段。调用此函数时需要传入一个字符串键作为参数，该键在整个表单中必须是唯一的。调用 `register` 函数后，会返回对应字段的 `onChange`、`onBlur`、`name` 和 `ref`。

这个 `ref` 是 React Hook Form 行为的关键。React Hook Form 的核心优势在于它比其他库性能更好，而使用 `ref` 正是其性能更优的原因。如前一章所述，React Hook Form 使用 `ref` 而非状态（state）来管理表单数据。`register` 函数返回的 `ref` 负责在向 `useForm` 钩子提供初始值时将数据写入字段，并负责在 `onSubmit` 函数中获取数据等（更多细节将在后续章节介绍）。

`onChange`、`onBlur` 函数以及 `name` 字符串负责追踪正在输入的数据，并进而执行各种操作，例如对数据进行验证（在变化或失焦时）。你将在第 5 章中详细了解验证机制。`name` 字符串的值与传递给 `register` 函数的字符串键值相同。

`register` 函数还接受一个可选的对象作为第二个参数，你可以在其中提供基本的原生验证规则，例如字段是否为必填项、字段是否有长度限制等（更多内容将在后续章节讨论）。

#### handleSubmit

```
handleSubmit(onSubmit)()
```

*列表 3-3*：`handleSubmit` 函数

如列表 3-3 所示，`handleSubmit` 只是我们传递给 `form` 组件的 `onSubmit` 属性的函数的包装器。该函数仅在验证成功时才会获取表单数据。点击提交按钮后，会执行验证（如果有）。如果所有验证都通过，则会调用 `onSubmit` 函数，并将表单数据作为参数传入；否则，该函数不会被调用，验证错误信息会填充到 `formState` 中（将在后续章节讨论）。传入 `handleSubmit` 的函数可以是同步的，也可以是异步的。

#### watch

```
watch("name");
watch(["name", "email"]);
```

`watch`函数用于监听字段值的变化。该函数接收一个字符串值或字符串数组（如`["name", "email"]`）作为参数（见代码清单 3-4），该参数需与表单中的字段名称匹配。如果传入`watch`函数的字段名对应的任意字段发生变化，整个表单将重新渲染，你便可以基于这些字段变化执行任何操作（例如，使用`useEffect`根据表单中下拉菜单的值变化获取新记录）；否则，由于 React Hook Form 基于引用模型（ref model），组件不会重新渲染。

这非常棒，因为你可以决定只针对特定输入变化重新渲染表单组件，而非所有输入变化（如同第 2 章讨论的 Formik 那样），从而提升表单性能。

若要根据字段变化仅重新渲染子组件，更好的方式是使用`useWatch`钩子。我将在后续章节讨论该内容。

#### formState

```
const { errors, isLoading, isValid, ...rest } = formState;
```

`formState`是一个包含表单当前状态信息的对象（见代码清单 3-5）。该对象包含当前错误信息、已触发的字段名称（至少被聚焦和失焦一次的字段）、表单状态（是否正在加载、是否已被编辑、是否已成功提交、是否正在验证）等。

你可以利用这些信息在 UI 上执行特定操作，例如显示错误、禁用提交按钮（若表单字段未被触摸或未输入新数据）、在表单提交时显示加载器等。可能性是无限的。

#### reset

`reset`函数可将整个表单状态重置为`useForm`钩子中最初通过`defaultValues`参数指定的初始值。如果未通过`defaultValues`参数提供任何值，则该函数将清空所有字段。

`reset`函数还接收一个可选参数。若希望将表单状态重置为不同于`defaultValues`的值，可将该对象作为参数传递给`reset`函数。

### useForm 参数

`useForm`钩子也接收一些参数，这些参数可分为两类：表单值相关参数和验证相关参数。我们将在第 5 章详细讨论验证。现在，我们先只讨论表单值参数。

#### defaultValues

## `defaultValues`

```
useForm({
  defaultValues: {
    firstName: '',
    lastName: ''
  }
})
useForm({
  defaultValues: async () => fetch('/api-endpoint');
})
```

`defaultValues`参数用于填充表单的初始数据。它接收一个符合`useForm`钩子类型签名的对象，或一个异步函数（该函数返回一个符合该类型签名的对象，例如从后端获取初始值的异步函数），如代码清单 3-6 所示。

## `values`

```
useForm({
  values: {
    firstName: '',
    lastName: ''
  }
})
```

如代码清单 3-7 所示，该参数会响应变化；每当该参数变化时，`useForm`钩子会将此变化转发到整个表单。此参数在以下场景中非常有用：当你希望基于某些外部变化（例如从其他组件传递的 prop 值、某些全局状态或来自支持钩子库（如 TanStack Query）的查询数据）来更改表单状态时。

## 总结

在本章中，我们了解了 React Hook Form 的基本工作原理。我们探讨了 React Hook Form 的核心——`useForm`钩子。我们研究了使用该钩子构建的一个基本示例表单，并探索了其 API。

在下一章中，我们将通过实际使用 React Hook Form 构建一些表单，更深入地学习它。