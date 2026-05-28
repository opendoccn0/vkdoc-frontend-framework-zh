# 显示表单状态与错误信息

当验证失败时，Angular Material 组件会指示错误状态。这些组件使用验证器来显示错误状态。以图 9-12 中的表单为例，`name`、`email` 和 `details` 字段显示为错误状态，因为它们各自的验证器（必填字段验证、电子邮件格式验证和最小字符长度验证）均未通过。错误状态通过表单字段周围的红色边框来指示。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig12_HTML.jpg](img/475625_1_En_9_Fig12_HTML.jpg)

图 9-12 Angular Material 显示错误状态。字段周围有一圈红色边框

**注意**

仅在表单字段被 `触摸`（获得键盘焦点）后，才会显示错误信息。

正如你在模板驱动表单中所见，一个字段可以处于以下几种状态之一。

## 有效/无效

如果表单字段的验证器条件得到满足，则该字段是有效的。以电子邮件验证器为例，如果用户提供了一个格式正确的邮箱地址（例如 `emailaddress@domainname.com`），则该字段有效；否则，该字段无效。

要访问字段及其有效性状态，请参见代码清单 9-35 和 9-36。

```typescript
get email(){
return this.superheroFormGroup
.get("email");
}
```

代码清单 9-35: 电子邮件字段的 Getter 方法

请记住，`email` 是表单组的一部分。需要使用表单组中的 `get` 函数来访问该表单字段。在组件级别编写 getter 方法可以使代码更简洁，也更容易访问表单字段。

使用 getter 方法即可访问有效和无效字段（参见代码清单 9-36）。

```html
Invalid email. Use YourEMail@DomainName.com
```

代码清单 9-36: 访问无效状态

模板在显示错误消息之前会检查表单字段是否为无效状态。请注意，此代码会在表单加载时立即显示错误消息，这并不理想。我们将在下一节中解决这个问题。

如果需要，我们也可以使用 `valid` 状态字段。代码清单 9-37 展示了一个指示器，它是一个 Material Design 图标，用于表示验证成功。

```html
1\.   
2\.   <mat-form-field>
3\.     <input matInput ...>
4\.     <mat-icon matSuffix>check_circle</mat-icon>
5\.     <mat-hint>How do I contact the superhero for help?</mat-hint>
6\.   </mat-form-field>
```

代码清单 9-37: 访问有效状态

图 9-13 显示了结果。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig13_HTML.jpg](img/475625_1_En_9_Fig13_HTML.jpg)

图 9-13: 使用 Material Design 图标指示有效状态

**注意**

代码清单 9-37 中的第 4 行使用了 Angular Material 中的 `mat-icon` 组件。在前面的代码示例中，我们将 `MatIconModule` 导入到了 `SuperheroesMaterialDesignModule`。如果尚未导入，请立即导入。

## 已触摸/未触摸

如果用户将键盘焦点带到了表单字段上，则该字段为 `已触摸`；否则为 `未触摸`。请使用表单字段中的 `touched` 和 `untouched` 字段。

通常，在显示表单验证状态消息时，仅仅检查表单字段的 `valid`/`invalid` 状态是不够的。在用户尝试输入值之后，显示或隐藏错误消息才是合乎逻辑的。当表单加载时，大多数字段是空白的，或者预加载了当前数据。此时表单代码和用户都还未进行控制。

在代码清单 9-38 中，我们修改了代码，使其仅在字段为 `已触摸` 状态时才显示错误消息。

```html
<mat-error *ngIf="email.invalid && email.touched">
  Invalid email. Use YourEMail@DomainName.com
</mat-error>
```

代码清单 9-38: 访问无效状态

## 未修改/已修改

如果用户尝试编辑了一个字段，则该字段被标记为 `已修改`；否则为 `未修改`（字段为空或含有默认数据）。这些标志的一个常见用例是，如果任何字段为已编辑状态，则强制用户保存表单数据。如果用户在未保存的情况下离开，可以显示一个提示数据可能丢失的警告。当所有字段都处于未修改状态时，则无需显示此类错误。参见代码清单 9-39 和图 9-14。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig14_HTML.jpg](img/475625_1_En_9_Fig14_HTML.jpg)

图 9-14: 打印 pristine 或 dirty 状态。此图仅为展示标志之用

```html
Pristine: {{ email.pristine }}. Dirty: {{ email.dirty }}
```

代码清单 9-39: 打印未修改或已修改状态

### 验证器错误标志

我们已经使用了 `valid`/`invalid`、`touched`/`untouched`、`pristine`/`dirty` 标志来获取某个时间点的表单字段状态。针对每个验证器，Angular 还会添加错误标志。

回想代码清单 9-39 中的电子邮件标志。表单控件创建时使用了两个验证器：`required` 和 `email`。

```typescript
email:[", Validators.required, Validators.email],
```

如果这两个验证器中的任何一个返回 `false`，就会添加一个错误标志。该标志会被添加到表单控件的 `errors` 对象中。

在代码清单 9-40 中，单独的错误标志提供了显示特定错误消息的能力。如果必填字段为空，则指明其为必填字段。如果电子邮件格式失败，则显示电子邮件需要遵循提供的格式。参见图 9-15。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig15_HTML.jpg](img/475625_1_En_9_Fig15_HTML.jpg)

图 9-15: 基于错误标志显示特定的错误消息

```html
<mat-error *ngIf="email.errors?.required">
  *Email is a required field
</mat-error>
<mat-error *ngIf="email.errors?.email">
  *Invalid email. Use YourEMail@DomainName.com
</mat-error>
```

代码清单 9-40: 根据错误标志显示错误消息

## 总结

Angular 提供了两种构建表单的方式。本章讨论了这两种方法：模板驱动表单和响应式表单。模板驱动表单易于构建，使用了 `ngModel` 和双向数据绑定。模板驱动表单是可变的。响应式表单更复杂，最适合复杂的表单。

在本章中，我们导入了用于模板驱动表单的 Angular 模块 `FormsModule`。我们使用 Angular Material 组件来构建表单。我们主要使用了 `ngModel` 指令来实现双向数据绑定。模板中的表单数据与 TypeScript 类组件中的模型对象相匹配。

我们还讨论了一些内置的表单验证功能。这些验证是在浏览器端的 Angular 代码中在客户端执行的。因此，它们速度很快，并能验证数据的正确性。

本章还讨论了 Angular Material 组件的特性以及 Angular 表单中用于在验证失败时显示错误的特性。

## 练习

增强第 8 章中创建的恐龙表单。允许用户提供以下输入。

*   恐龙名称：创建一个具有标准外观的文本字段。

    *   确保名称是必填字段。名称长度应至少为四个字符。

*   恐龙科属：创建一个包含以下值的下拉列表。

    *   阿贝力龙科

    *   诺亚龙科

    *   巨齿龙科

*   生存年代：创建一个文本字段和一个后缀 `Mil-yrs-ago`（百万年前）。

    *   添加最小值和最大值的验证。将其设为必填字段。

*   恐龙描述：创建一个文本区域，最小行数为 6 行，最大行数为 20 行。

*   生存大陆：使用一个可以接受用户动态值的 chips 列表。

## 参考

*   Angular Material 文档 ([`https://material.angular.io/`](https://material.angular.io/))