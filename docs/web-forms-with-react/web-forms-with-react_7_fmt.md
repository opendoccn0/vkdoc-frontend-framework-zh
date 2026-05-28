# 5. 验证

在上一章中，我使用 React Hook Form 创建了两个表单：一个 BMI 计算器和一个注册表单。在这个过程中，你学习了如何将状态与输入字段集成、如何添加基本验证、如何添加自定义功能（例如在表单提交时禁用提交按钮），以及最后如何将受控组件与 React Hook Form 集成。

在本章中，我将详细讨论验证。我将演示如何在特定时机（值变化时、失去焦点时、提交时）验证或重新验证表单。我还将演示如何集成 Yup 和 Zod 等第三方模式库来验证表单。

关于样式设置，我将使用与第 4 章注册表单相同的样式表，因为在本章中我们将使用同一个表单来理解不同的验证模式。我将此样式表命名为 `Validation.css`，并在本章中全程使用。

## 使用 register 选项

在上一章中，我使用了 `register` 函数中的注册选项，对输入字段应用了一些验证规则，例如必填、模式匹配、最小长度等。

在本节中，我将再次应用相同的规则，但使用略有不同的方法，以便你了解使用注册选项进行验证的所有方式。

### register 结合验证与错误消息

在上一章中，我在 `register` 函数中定义验证规则的方式是，直接将验证条件作为值传递给注册选项对象的属性，如下所示。

```
清单 5-1
使用 register 选项进行验证
```

为了显示错误消息，我检查了错误对象的 `type` 属性是否为 `required`、`pattern` 或其他类型，并基于此映射错误，如清单 5-2 所示。

```
{errors.email?.type === "required" && (
Email is required
)}
{errors.email?.type === "pattern" && (
Email is invalid
)}
清单 5-2
映射错误
```

另一种方法是在注册选项内部指定错误消息，以便可以直接使用，例如 `errors?.email?.message`。

对于必填验证，你可以将错误消息作为 `required` 属性的值。对于其他验证选项，你可以将一个对象作为值赋给它，该对象的形状如清单 5-3 所示。

```
{
value: any;
message: string;
}
清单 5-3
register 选项验证对象的形状
```

验证条件的值（例如，在清单 5-1 中 `pattern` 的情况下为 `/^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$/`）会放在 `value` 属性中，而错误消息会放在 `message` 属性中。做出这些更改后，电子邮件字段的验证将如下所示，如清单 5-4 所示。

```
{errors?.email?.message}

清单 5-4
使用 register 选项和验证消息进行验证
```

同样的原则也适用于其他验证，例如密码字段的 `minLength`。`minLength` 将接收一个对象作为值，其中 `value` 属性的值为 `10`，`message` 属性包含相应的错误消息。

### 使用 `validate` 函数进行注册

通过使用上述预定义的 `register` 选项（`required`、`pattern`、`minLength`），你可以执行诸如检查值是否存在、模式匹配等基本验证。然而，如果你想在不使用任何第三方库（如 `Zod`）的情况下进行复杂验证，可以利用 `validate` 函数。

`register` 选项中的 `validate` 属性可以接受一个函数，或者一个以函数作为值的对象，详见清单 5-5。

```
{
  // 函数
  validate: () => {},
  // 函数对象
  validate: {
    key1: () => {},
    key2: () => {},
  },
};
清单 5-5
register 选项中 validate 属性可接受的值类型
```

如果仅将一个函数指定为 `validate` 属性的值，那么我在此函数中只能添加一条验证规则。如果此函数返回 `true`，则表示验证通过，且不会显示任何错误。否则，我必须返回一个字符串，该字符串即为验证错误信息。我可以使用 `validate` 函数重新实现电子邮件模式匹配验证，详见清单 5-6。

```
{
  if (/^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$/.test(email)) {
    return true;
  }
  return "Email is invalid";
},
})}
placeholder="Email"
/>
清单 5-6
validate 属性与函数值
```

我使用了 JavaScript 中正则表达式的 `test` 函数来测试输入中的电子邮件值是否匹配该特定正则模式。如果匹配，我返回 `true`；否则，我返回错误字符串。

`validate` 函数也可以是 `async` 异步的。假设我想通过向后端发送请求来检查输入的电子邮件是否有效。我可以通过将 `validate` 设为 `async` 函数来实现，详见清单 5-7。

```
{
  const isValid = await (
    await fetch(`/isValidEmail?email=${email}`)
  ).json();
  return isValid || "Email is invalid";
},
})}
placeholder="Email"
/>
清单 5-7
validate 属性与异步函数值
```

如果我想在 `validate` 函数中为输入（例如电子邮件输入字段的必填和模式匹配验证）添加多条验证规则，我可以在 `validate` 属性中传递一个对象，详见清单 5-8。该对象期望一个字符串键作为错误类型，以及一个函数值，其工作方式与之前所示完全相同。

```
{
  required: (email) => {
    return !!email || "Email is required";
  },
  isEmailValid: (email) => {
    if (/^[\w-\.]+@([\w-]+\.)+[\w-]{2,4}$/.test(email)) {
      return true;
    }
    return "Email is invalid";
  },
},
})}
placeholder="Email"
/>
清单 5-8
validate 属性与函数对象值
```

使用这种语法，我能够将必填和模式匹配这两种验证合并到一个 `validate` 对象中。

但是，你可能会注意到，到目前为止，我只能一次显示一条验证错误。有时你可能希望为某个字段同时显示多条验证错误。我将在下一节讨论这个问题。

## 验证选项

有许多验证选项可以传递给 `useForm` 钩子，以改变验证应用于表单字段的方式。在本节中，我将介绍这些选项。

### `mode` / `reValidateMode`

React Hook Form 中的验证分为两类：验证和重新验证。首次提交表单之前发生的验证称为验证，而首次提交表单之后发生的验证称为重新验证。

通过使用 `useForm` 钩子中的 `mode` 和 `reValidateMode` 参数，你可以更改表单提交之前和之后的验证策略（用于验证和重新验证）。默认情况下，验证会在 `submit` 事件上触发，而重新验证会在 `change` 事件上触发。

`mode` 参数可以包含清单 5-9 中所示的任何值。`mode` 参数的默认值是 `onSubmit`。

```
onChange | onBlur | onSubmit | onTouched | all
清单 5-9
mode 参数的类型
```

根据你传递给 `mode` 参数的值，验证将在表单周期的不同阶段触发。表格 5-1 将帮助你理解这一点。

**表 5-1** `mode` 参数的值描述

| 名称 | 描述 |
| --- | --- |
| `onSubmit` | 在提交事件时触发验证。 |
| `onBlur` | 在失焦事件时触发验证。 |
| `onChange` | 在变更事件时触发验证。 |
| `onTouched` | 首次在失焦事件时触发验证。之后，在每次变更事件时触发验证。 |
| `all` | 在失焦和变更事件时都触发验证。 |

`reValidateMode` 参数可以包含清单 5-10 中所示的任何值。`reValidateMode` 参数的默认值是 `onChange`。

```
onChange | onBlur | onSubmit
清单 5-10
reValidateMode 参数的类型
```

根据你传递给 `reValidateMode` 参数的值，验证将在表单周期的不同阶段触发。表格 5-2 将帮助你理解这一点。

**表 5-2** `reValidateMode` 参数的值描述

| 名称 | 描述 |
| --- | --- |
| `onSubmit` | 在提交事件时触发验证。 |
| `onBlur` | 在失焦事件时触发验证。 |

| `onChange` | 在变更事件时触发验证。 |

你可以根据表单的需求选择这些参数的组合。如果你更注重性能，那么可以尝试在 `blur` 和 `submit` 事件上触发验证。如果你希望持续在每次按键（`change` 事件）时执行验证，因为这是表单的需求，那么你可以在变更事件上触发验证。以此类推……

对于小型表单，这些参数的默认值是可以接受的。然而，对于较大的表单，我建议你为 `reValidateMode` 参数选择 `onBlur`，这样仅在 `blur` 事件上发生重新验证。

### `criteriaMode`

在之前展示的验证示例中，即使某个输入存在多个验证错误，`errors` 对象也仅包含一个错误。这可以通过 `criteriaMode` 参数进行控制。

`criteriaMode` 参数的默认值为 `firstError`。这意味着 React Hook Form 只会根据其验证顺序（随机）返回第一个错误。如果你想改变此行为并希望返回所有错误，则需将该值改为 `all`。

当 `criteriaMode` 参数值为 `all` 时，另一个属性 `types` 会被添加到相应的字段错误对象中，其结构如下，如清单 5-11 所示。

```
{
  type: string;
  ref: HTMLInputElement;
  message: string;
  types:{
    [errorKey: string]: string
  };
}
清单 5-11
errors 对象中 types 属性的结构
```

其中，键（key）是一个预定义的错误键，例如在您使用 `required` 和 `minLength` 添加验证时的键名，或者在使用 `validate` 对象添加验证时 `validate` 对象中的键名。值（value）则是您在相应验证中指定的错误字符串。

现在，如果我想展示某个字段（例如 email 字段）的所有当前错误，它将如下所示，如清单 5-12 所示。

```
{/* 以随机顺序映射错误 */}
{Object.values(errors?.email?.types || {})?.map((error) => (
  <p>{error}</p>
))}
{/* 按您指定的顺序映射错误 */}
{[
  errors?.email?.types?.isRequired,
  errors?.email?.types?.isEmailValid,
].map((error) => (
  <p>{error}</p>
))}
清单 5-12
使用 types 属性映射错误
```

如本例所示，如果你不关心验证错误的显示顺序，可以直接使用 `Object.values` 遍历它们。然而，如果你确实关心顺序，则可以自己创建一个按指定顺序排列的错误数组，然后进行映射。

### `shouldFocusError`

此参数默认值为 `true`。如果此参数为 `true`，则在提交表单时，第一个存在验证错误的字段将获得焦点，这提供了良好的用户体验。但是，如果你想禁用此行为，可以将此参数设为 `false`。

### `delayError`

如果你希望在验证发生时错误不会立即显示，则可以在此参数中传入一个毫秒数，用以延迟错误显示。

## 使用 Schema 进行验证

验证也可以通过传递一个使用第三方库（如 Yup、Zod、Joi 等）定义的 schema 来完成。如果你已经在项目中使用 Yup、Zod 等库进行其他内容的验证，这通常也是首选的验证方法。使用 schema 进行验证可以确保采用标准化的方式进行验证。让我们看看如何将这些库与 React Hook Form 集成。

首先，为了使用 schema 验证，我需要使用清单 5-13 中的安装命令安装一个名为 `@hookform/resolvers` 的包。

```
npm install @hookform/resolvers
清单 5-13
@hookform/resolvers 库的安装命令
```

之后，我将从这个包中导入对应 schema 库的 resolver 函数。我会用它来根据第三方库生成的 schema 创建一个 resolver，并将其传递给 `useForm` 钩子的 `resolver` 参数。

在本节中，我将只讨论 Yup 和 Zod。选择 Yup 是因为它已作为 Formik 的 schema 验证库被广泛使用；选择 Zod 则是因为它是最流行的 schema 验证库。现在，我将沿用上一章的注册（Signup）表单，并使用 Yup 和 Zod 实现其验证。

### 使用 Yup 进行 Schema 验证

首先，我将按照前述方法导入 `yupResolver`。然后，我将使用 Yup 创建 schema，将该 schema 传递给 `yupResolver` 函数，最后将结果传递给 `useForm` 钩子的 `resolver` 属性，如清单 5-14 所示。

```
import { SubmitHandler, useForm } from "react-hook-form";
import { yupResolver } from "@hookform/resolvers/yup";
import * as yup from "yup";
import "./Validation.css";

interface FormData {
  firstName: string;
  lastName?: string;
  password: string;
  email: string;
}

const schema = yup.object().shape({
  firstName: yup.string().required("名字不能为空"),
  email: yup.string().email("邮箱格式无效").required("邮箱不能为空"),
  password: yup
    .string()
    .required("密码不能为空")
    .min(10, "密码至少需要 10 个字符"),
});

export default function Signup() {
  const {
    register,
    handleSubmit,
    formState: { errors },
  } = useForm({
    criteriaMode: "all",
    resolver: yupResolver(schema),
  });

  const onSubmit: SubmitHandler = async () => {};

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <div>
        <input {...register("firstName")} />
        {Object.values(errors?.firstName?.types || {})?.map((error) => (
          <p>{error}</p>
        ))}
      </div>
      <div>
        <input {...register("email")} />
        {Object.values(errors?.email?.types || {})?.map((error) => (
          <p>{error}</p>
        ))}
      </div>
      <div>
        <input type="password" {...register("password")} />
        {Object.values(errors?.password?.types || {})?.map((error) => (
          <p>{error}</p>
        ))}
      </div>
      <button type="submit">注册</button>
    </form>
  );
}
清单 5-14
使用 Yup 进行 Schema 验证
```

### 使用 Zod 进行 Schema 验证

对于 Zod，我将执行相同的操作：使用 Zod 创建 schema，将该 schema 传递给 `zodResolver` 函数，最后将结果传递给 `useForm` 钩子的 `resolver` 属性，如清单 5-15 所示。

```
import { zodResolver } from "@hookform/resolvers/zod";
import { z } from "zod";

const schema = z.object({
  firstName: z.string().min(1, { message: "名字不能为空" }),
  email: z
    .string()
    .min(1, { message: "邮箱不能为空" })
    .email("邮箱格式无效"),
  password: z.string().min(10, "密码至少需要 10 个字符"),
});

const {
  register,
  handleSubmit,
  formState: { errors },
} = useForm({
  criteriaMode: "all",
  resolver: zodResolver(schema),
});
清单 5-15
使用 Zod 进行 Schema 验证
```

## 总结

在本节中，我们详细探讨了验证。我解释了如何显示自定义验证消息、如何使用 `validate` 注册选项创建自定义验证函数、如何使用各种 `useForm` 参数更改验证策略，以及最后如何使用 Zod 和 Yup 等第三方库执行验证。

在下一章中，我将演示如何使用 React Hook Form 实现一些常见的表单场景。