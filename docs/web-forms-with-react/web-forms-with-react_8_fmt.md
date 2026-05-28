# 6. 常见用例

在上一章中，我详细讨论了验证。我讨论了如何在注册选项中为验证添加自定义错误消息、`validate` 函数、与验证相关的 `useForm` 钩子参数，以及如何将 Zod 和 Yup 等第三方 schema 验证库与 React Hook Form 集成以进行验证。

在本章中，我将讨论一些常见的表单用例，例如可复用的字段、嵌套表单等，以及如何使用 React Hook Form 实现它们。

对于本章将会讨论的一些表单示例，我将使用一个最小化的样式表，如下方清单 6-1 所示。在代码示例中，我将在使用它的地方将其引用为 `Form.css`。

```
* {
box-sizing: border-box;
}
form {
width: 200px;
}
select,
input[type="text"] {
padding: 12px;
margin-bottom: 10px;
border-radius: 4px;
border: 1px solid black;
display: block;
width: 100%;
}
label {
font-size: 14px;
}
input[type="checkbox"] {
margin-bottom: 10px;
}
.error {
margin: 0;
margin-bottom: 10px;
color: red;
font-size: 14px;
}
.name-list-item {
display: flex;
gap: 6px;
margin-bottom: 10px;
}
.name-list-item > input {
margin: 0;
width: 140px;
}
```

清单 6-1
表单场景示例的 CSS 样式

## 深度嵌套表单

对于较小的表单，如果某个字段需要使用 `useForm` 钩子中的方法或状态，可以直接通过 props 从 `useForm` 钩子中获取。然而，对于包含深度嵌套字段和子表单的大型表单，你需要通过 props 层层传递来获取这些属性，这在 React 中并非推荐的做法。

在这种情况下，更好的做法是使用 React Hook Form 的 `FormProvider` 组件。`FormProvider` 组件在底层使用 React 的 Context API，将表单相关的所有方法和数据提供给 `FormProvider` 的每一个子组件。如果你想在 `FormProvider` 的任何子组件中获取任何表单方法或状态，可以使用 `useFormContext` 钩子。它的用法如下所示。

```
import { useForm, FormProvider, useFormContext } from "react-hook-form";
import "./Form.css";
interface FormData {
name: string;
}
const NestedInput = () => {
const {
register,
formState: { errors },
} = useFormContext();
return (

{errors.name?.message}

);
};
export default function NestedForm() {
const form = useForm();
const { handleSubmit } = form;
const onSubmit = () => {};
return (

Signup

);
}
```

列表 6-2
使用 `FormProvider`/`useFormContext` 的深度嵌套表单示例

如列表 6-2 所示，`NestedInput` 是 `FormProvider` 组件的子组件，我能够通过 `useFormContext` 钩子在 `NestedInput` 内部使用诸如 `register` 和 `errors` 等表单方法和状态，而无需从父组件向子组件进行 props 逐层传递。这种方法对于创建可复用的字段非常有用，我将在后续章节中对此进行讨论。

## 依赖字段

在前一章中，我讨论了 `watch` 函数。`watch` 函数可用于监听任何字段的变化。但这样做的一个缺点是，每当某个特定字段发生变化时，整个表单都会重新渲染。

如果你希望只有某个特定的子组件（一个独立的依赖字段组件）在某个字段变化时重新渲染，那么你可以使用 `useWatch` 钩子。

`useWatch` 钩子期望接收某些参数，其中最重要的参数是 `name`。

你可以向 `name` 参数传递一个字符串或一个字符串数组（对应于表单中的字段键）。另一个参数是 `control` 参数。如果你正在使用 `FormProvider` 组件，则无需在 `useWatch` 钩子中传递此控制参数；否则，你必须将从 `useForm` 钩子中获取的控制对象传递给 `useWatch` 钩子的 `control` 参数。

在此示例中，如列表 6-3 所示，我有三个字段：一个文本字段“姓名”，一个复选框“是否已毕业？”，以及一个“专业”选择字段。我仅希望在“是否已毕业？”复选框被选中时才显示“专业”选择字段。我可以通过将“专业”选择字段（依赖字段）提取到一个单独的组件中，然后使用 `useWatch` 钩子，在特定复选框被选中（其对应值为 `true`）时渲染该组件来实现这一点。否则，我可以返回 `null`。实现代码大致如下。

```
import {
FormProvider,
SubmitHandler,
useForm,
useFormContext,
useWatch,
} from "react-hook-form";
import "./Form.css";
interface FormData {
name: string;
isGraduated: boolean;
specialization: string;
}
const SPECIALIZATIONS = ["电气工程", "软件工程", "数据科学"];
const SpecializationField = () => {
const isGraduated = useWatch({ name: "isGraduated" });
const { register } = useFormContext();
if (!isGraduated) return null;
return (

{SPECIALIZATIONS.map((specialization) => (
{specialization}
))}

);
};
export default function DependentFields() {
const form = useForm();
const { register, handleSubmit } = form;
const onSubmit: SubmitHandler = async (data) => {};
return (

是否已毕业？

提交

);
}
```

列表 6-3
使用 `useWatch` 的依赖字段示例

如 `SpecializationField` 组件所示，我向 `useWatch` 钩子传递了复选框的字段键 `isGraduated`，从而获取了该复选框的值。如果该值为 `false`，则返回 `null`，这意味着不会渲染任何内容；否则，我将渲染“专业”选择字段。如果你在 `DependentFields` 组件以及 `SpecializationField` 组件中添加 `console.log`，你会发现每当“是否已毕业？”复选框发生变化时，只有 `SpecializationField` 组件会重新渲染，而整个表单不会重新渲染，这是一种用于构建依赖字段的高性能方法。

## 可复用字段

在任何应用程序中，都有许多字段/子表单等可以在多个表单中复用，例如电子邮件和密码字段。对于一个普通的网站，电子邮件和密码字段会出现在登录表单、注册表单、编辑个人资料表单等中。这两个字段及其与注册函数和验证相关的代码可以制作成一个名为 `Credentials` 的独立组件，然后该组件可以在任何表单（如登录、注册等）中复用。我将使用 `FormProvider` 组件，这样我就可以在 `Credentials` 组件中直接使用 `useFormContext` 钩子提取 `register` 函数和必要的逻辑，并且该组件在使用时不需要任何 props。实现代码大致如下。

# React Hook Form 可复用组件示例

```javascript
import {
  FormProvider,
  SubmitHandler,
  useForm,
  useFormContext,
} from "react-hook-form";
import "./Form.css";

interface UserFormData {
  firstName: string;
  lastName: string;
  bio: string;
  age: number;
  email: string;
  password: string;
}

const Credentials = () => {
  const {
    register,
    formState: { errors },
  } = useFormContext();

  return (
    <>
      <input {...register("email", { required: true })} />
      {errors.email?.type === "required" && (
        <p>电子邮件为必填项</p>
      )}
      {errors.email?.type === "pattern" && (
        <p>电子邮件格式无效</p>
      )}

      <input {...register("password", { required: true, minLength: 10 })} />
      {errors.password?.type === "required" && (
        <p>密码为必填项</p>
      )}
      {errors.password?.type === "minLength" && (
        <p>密码应至少包含 10 个字符</p>
      )}
    </>
  );
};

export function ReusableSignup() {
  const form = useForm();
  const { register, handleSubmit } = form;
  const onSubmit: SubmitHandler = async (data) => {};

  return (
    <FormProvider {...form}>
      <form onSubmit={handleSubmit(onSubmit)}>
        <Credentials />
        <button type="submit">提交</button>
      </form>
    </FormProvider>
  );
}

export function ReusableSignin() {
  const form = useForm();
  const { handleSubmit } = form;
  const onSubmit: SubmitHandler = async (data) => {};

  return (
    <FormProvider {...form}>
      <form onSubmit={handleSubmit(onSubmit)}>
        <Credentials />
        <button type="submit">提交</button>
      </form>
    </FormProvider>
  );
}

export function ReusableProfile() {
  const form = useForm();
  const { register, handleSubmit } = form;
  const onSubmit: SubmitHandler = async (data) => {};

  return (
    <FormProvider {...form}>
      <form onSubmit={handleSubmit(onSubmit)}>
        <Credentials />
        <button type="submit">提交</button>
      </form>
    </FormProvider>
  );
}
```

**列表 6-4** 使用 `FormProvider`/`useFormContext` 的可复用字段/表单示例

如列表 6-4 所示，我运用了在嵌套表单示例中使用的相同原则。我创建了一个 `Credentials` 组件，在其中通过 `useFormContext` 钩子获取表单相关的附件，并通过将它们包裹在 `FormProvider` 组件中，无需传递任何 props 即可在三个表单（登录、注册和编辑个人资料）中非常轻松地复用这些字段。

如果你想使用此示例中的任何组件，你可以使用具名导入来引入它们，例如 `import {ReusableProfile} from …`，因为我在本例中没有使用任何默认导出。

## 可复用的受控组件

在之前的章节中，我谈到了为何需要使用 `Controller` 接口来将受控组件与 React Hook Form 集成，因为 React Hook Form 基于 ref 机制以非受控方式工作。

然而，在集成受控组件时会出现大量重复代码，因为表单中的每个受控组件都需要用 `Controller` 组件包裹。更好的方法是将这些受控组件抽取成独立的组件，让它们通过 `useController` hook 获取字段相关的方法和数据。

`useController` hook 与 `useWatch` hook 类似，如果使用了 `FormProvider`，它会通过上下文自动获取控制对象；否则，必须通过 props 手动传递。该 hook 的其他参数与之前讨论的 `Controller` 组件相同（如 `name`、`rules` 等）。我将使用 `useController` hook 为 Material UI 的 `TextField` 组件创建一个可复用组件（如代码清单 6-5 所示），然后像使用普通 HTML 输入框一样使用它，例如：

```javascript
import { TextField } from "@mui/material";
import {
  FormProvider,
  RegisterOptions,
  SubmitHandler,
  useController,
  useForm,
} from "react-hook-form";

interface FormData {
  name: string;
}

const Input = ({
  name,
  rules,
  label,
}: {
  name: string;
  rules?: RegisterOptions;
  label?: string;
}) => {
  const { field } = useController({
    name,
    rules,
  });
  return (
    <TextField
      {...field}
      label={label}
      error={!!formState.errors[name]}
      helperText={formState.errors[name]?.message}
    />
  );
};

export const ReusableControlledForm = () => {
  const form = useForm();
  const {
    handleSubmit,
    formState: { errors },
  } = form;
  const onSubmit: SubmitHandler<FormData> = async (data) => {};

  return (
    <FormProvider {...form}>
      <form onSubmit={handleSubmit(onSubmit)}>
        <Input name="name" label="Name" rules={{ required: true }} />
        {errors.name && <p>名字是必填项</p>}
        <button type="submit">提交</button>
      </form>
    </FormProvider>
  );
};
```

**代码清单 6-5** 使用 `useController` 实现可复用受控组件的示例

## 映射多字段

在表单中，经常需要映射多个相同类型的字段。关键是要有一套标准方法来操作字段数据的数组状态，例如，从字段列表中追加、删除、更新、替换字段等。

React Hook Form 为此提供了 `useFieldArray` hook。如果表单没有用 `FormProvider` 包裹，`useFieldArray` 需要传入 `control` 参数；否则会从表单上下文中获取。它还需要一个 `name` 参数，该参数必须与字段 key 匹配。它返回一个 `fields` 变量（一个可用于映射渲染字段的数组），以及大量数组函数（如 `append`、`remove` 等），这些函数可轻松对数组状态执行修改操作。

假设我有一个表单，需要以列表形式输入用户姓名。为此，我将映射一系列字段，每个字段包含一个文本输入框和一个删除按钮，用于从列表中删除对应字段。

使用 `useFieldArray` hook 的实现如下：

## 代码示例

```javascript
import { useForm, useFieldArray, SubmitHandler } from "react-hook-form";
import "./Form.css";

interface FormData {
  users: { name: string }[];
}

export default function MultipleFields() {
  const { register, control, handleSubmit } = useForm({
    defaultValues: { users: [{ name: "Usman" }] },
  });
  const { fields, append, remove, replace, insert, swap, prepend } =
    useFieldArray({
      control,
      name: "users",
    });

  const onSubmit: SubmitHandler<FormData> = (data) => {};

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      {fields.map((item, index) => (
        <div key={item.id}>
          <input {...register(`users.${index}.name`)} />
          <button type="button" onClick={() => remove(index)}>
            删除
          </button>
        </div>
      ))}
      <button type="button" onClick={() => append({ name: "" })}>
        添加新用户
      </button>
    </form>
  );
}
```

*代码清单 6-6 使用 `useFieldArray` 映射多字段的示例*

如代码清单 6-6 所示，我使用从 `useFieldArray` hook 获取的 `fields` 变量来映射字段。`fields` 数组中的每个对象都包含一个 `id`，用于唯一标识每个字段。这个 `id` 由 `useFieldArray` hook 自动生成，并用作每个字段的 `key`。而 `index` 则用于为每个字段的 `register` 函数创建字段 key。

我还使用了从 hook 中获取的 `append` 和 `remove` 函数来添加和删除字段列表中的字段。`append` 方法要求传入一个对象，其类型与 `FormData` 类型（即 `useForm` hook 中传入的类型）中指定的字段类型一致。调用 `append` 方法会将该对象添加到对应的字段数组状态中。`remove` 函数接受一个数字参数，对应想要从字段列表中删除的项索引。

类似地，`useFieldArray` hook 还提供了许多其他数组函数，如 `replace`、`insert`、`swap` 等，你可以使用它们轻松执行数组操作，无需手动修改状态。

由于此示例中的 `MultipleFields` 函数是默认导出函数，要在另一个组件中渲染此组件，你需要使用默认导入方式，例如 `import MultipleFields from ...` 来导入它。

## 总结

在本章中，我探讨了开发人员在处理表单时常见的一些场景，从可复用字段到嵌套表单、依赖字段、多个字段的映射等。接着我向你展示了 `React Hook Form` 是如何让处理这些场景变得非常便捷的。

本书到此结束。希望本书能帮助你提升 React 中的表单技能。祝你在前端职业生涯中好运。

## 索引

- **A**

  - `async` 函数

- **B**

  - BMI 计算器

  - CSS 样式

  - `error` 对象

  - 表单

  - HTML 骨架

  - HTML 结构

  - `onSubmit` 函数

  - React 组件

  - `register` 函数

  - `required` 属性

  - 显著特性

  - `type` 属性

  - `useForm` 钩子

  - `valueAsNumber:true` 值

- **C**

  - 常见表单用例

  - CSS 样式

  - 深度嵌套表单

  - 依赖字段

  - 映射多个字段

  - 可复用的受控组件

  - 可复用字段

  - 受控组件

  - 集成可复用组件

  - Credentials 组件

  - `criteriaMode` 参数

  - 跨平台

- **D**

  - 深度嵌套表单

  - `defaultValues` 参数

  - `delayError` 参数

  - DependentFields 组件

  - 开发者工具

- **E**

  - 电子邮件正则

- **F**

  - 表单构建器

  - Formik

  - `FormProvider` 组件

  - `formState` 函数

  - `formState` 对象

  - 表单提交逻辑

- **G**

  - GitHub 统计数据

- **H, I, J, K, L**

  - `handleSubmit` 函数

  - 处理验证

  - HTML5 验证

- **M**

  - Material UI 的 TextField

  - `minLength`

  - `mode` 和 `reValidateMode` 参数

  - MultipleFields 函数

- **N**

  - 原生表单处理

  - 处理验证

  - 学习库的优势

  - 健壮性

  - 可扩展性与可复用性

  - 标准状态处理

  - 原生状态处理

  - NestedInput

  - npm 安装量

- **O**

  - `onChange` 和 `onBlur` 函数

  - `onSubmit` 函数

  - `onSubmit` 功能

- **P, Q**

  - 拉取请求 (PRs)

- **R**

  - React 表单库

  - React Hook Form 库

  - 核心基本用法

  - `useForm` 参数

  - `useForm` 返回值

  - 使用 TypeScript

  - 跨平台

  - 开发者工具

  - 表单构建器

  - 对比 Formik

  - GitHub 统计数据

  - npm 安装量

  - 选项

  - 性能

  - 订阅机制

  - 类型安全

  - `useForm` 钩子

  - 验证

  - 零依赖

  - 正则表达式的 `test` 函数

  - `register` 和 `handleSubmit` 函数

  - `register` 函数

  - `reset` 函数

  - 可复用性

  - 可复用的受控组件

  - 可复用字段

- **S**

  - 可扩展性

  - `setValue` 函数

  - (布尔型) `shouldFocusError` 参数

  - 注册表单

  - CSS 样式

  - 电子邮件正则

  - `FormData` 类型

  - HTML 结构

  - `isDirty` 和 `isSubmitting` 值

  - `isSubmitting` 效果

  - 布局

  - 映射错误

  - 最小长度验证

  - `onSubmit` 函数

  - `onSubmit` 功能

  - 模式匹配验证

  - `register` 函数

  - `register` 选项

  - 显著特性

  - SpecializationField 组件

- **T**

  - TypeScript

- **U**

  - `useFieldArray` 钩子

  - `useFormContext` 钩子

  - `useForm` 钩子

  - `useForm` 参数 (`defaultValues` 值)

  - `useForm` 返回值

  - `formState` 函数

  - `handleSubmit` 函数

  - `register` 函数

  - `reset` 函数

  - `watch` 函数

  - `useWatch` 钩子

- **V**

  - `validate` 函数

  - 验证模式

  - `criteriaMode` 参数

  - `delayError`

  - `mode` 和 `reValidateMode` 参数

  - `register` 选项

  - 带 `validate` 函数的 `register`

  - 带验证和错误消息的 `register`

## W, X

### `watch` 函数

## Y

### `yupResolver`

## Z

### `zodResolver` 函数

- 使用 Yup 进行模式验证
- 使用 Zod 进行模式验证
- `shouldFocusError`
- 验证选项
- 使用模式验证
- `Values` 参数