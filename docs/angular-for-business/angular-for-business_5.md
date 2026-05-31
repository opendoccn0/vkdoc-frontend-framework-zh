# 支持 `[(ngModel)]` 的自定义 Angular 复选框

最近，我需要在一个 Angular 应用中为复选框添加一些自定义样式。我找到了一个能实现我想要功能的简单示例，它完全用 CSS 和 HTML 实现，并且不包含任何命令式代码。对这个发现感到欣喜之余，我将 CSS 复制到了我的页面中，经过少量调整后它就能正常工作了。然后我思考，如果把它变成一个可以复用的自定义组件需要做些什么。事实证明，这比我想象的要难，但并非不可克服。解决方案在此描述。

#### 自定义样式的复选框

我正在尝试复制的 UI 设计要求一个自定义样式的复选框。这个复选框在选中时需要显示一个绿色方框内带有粗体白色对勾，在未选中时显示一个空的灰色方框。此外，设计还要求复选框控件本身比正常尺寸大，并且对标签的间距有特定要求。

#### CSS

我将首先展示最终的 CSS，以防您想跟着一起做，但我不会详细描述这些样式。本文的重点是展示 Angular 组件。如果您想要更完整的样式说明，这是我获取 HTML 和 CSS 的来源：W3School ([`www.w3schools.com`](http://www.w3schools.com))。我对他们的 CSS 做了一些调整，但改动不大。


```css
:host {
  display: block;
  /* 容器 */
  .cb-container {
    display: inline-block;
    position: relative;
    padding-left: 30px;
    margin-bottom: 12px;
    cursor: pointer;
    -webkit-user-select: none;
    -moz-user-select: none;
    -ms-user-select: none;
    user-select: none;
    line-height: 22px;
  }
  /* 隐藏浏览器默认复选框 */
  .cb-container input {
    position: absolute;
    opacity: 0;
    cursor: pointer;
    height: 0;
    width: 0;
  }
  /* 创建自定义复选框 */
  .checkmark {
    position: absolute;
    top: 0;
    left: 0;
    height: 20px;
    width: 20px;
    background-color: #ffffff;
    border: 1px solid #00aa00;
    border-radius: 2px;
  }
  /* 鼠标悬停时添加灰色背景 */
  .cb-container:hover input ~ .checkmark {
    background-color: #ffffff;
  }
  /* 复选框选中时添加绿色背景 */
  .cb-container input:checked ~ .checkmark {
    background-color: #00aa00;
    border-color: #00aa00;
  }
  /* 创建选中标记/指示器（未选中时隐藏） */
  .checkmark:after {
    content: "";
    position: absolute;
    display: none;
  }
  /* 选中时显示选中标记 */
  .cb-container input:checked ~ .checkmark:after {
    display: block;
  }
  /* 设置选中标记/指示器的样式 */
  .cb-container .checkmark:after {
    left: 6px;
    top: 0px;
    width: 7px;
    height: 17px;
    border: solid white;
    border-width: 0 4px 4px 0;
    -webkit-transform: rotate(45deg);
    -ms-transform: rotate(45deg);
    transform: rotate(45deg);
  }
  .cb-container.disabled {
    cursor: not-allowed;
    pointer-events: none;
    opacity: 0.5;
  }
}
```

`my-checkbox.component.css`

##### 组件

复选框样式达到预期效果后，我的下一个想法是将其打包为 Angular 组件，以便在其他页面复用。随后我意识到，UX 设计要求复选框标签必须始终位于右侧，且尺寸和距复选框的距离保持一致。这时，它越来越像一个自定义组件了。既然考虑自定义组件，我应该让它支持 `[(ngModel)]`。

以下是我预想的自定义复选框组件的使用方式。

这意味着我需要一种方法：传入标签字符串、设置禁用属性的布尔值，以及复选框值的双向绑定。前两项相当简单，第三项则需要一些自定义 Angular 代码。

#### 创建组件

首要任务是借助 Angular CLI 创建组件。

```
ng generate component MyCheckbox --standalone --skip-tests=true
CREATE src/app/my-checkbox/my-checkbox.component.css (0 bytes)
CREATE src/app/my-checkbox/my-checkbox.component.html (26 bytes)
CREATE src/app/my-checkbox/my-checkbox.component.ts (316 bytes)
```

该组件没有业务逻辑可言，因此我跳过了测试。日后或许会后悔，但目前这样就行。此命令创建了上述三个文件。自 Angular 15.2 以来，我一直以“独立”模式创建组件，不依赖 `NgModule`。任何需要引入 `MyCheckboxComponent` 的其他页面或组件，都必须直接导入它，稍后您就会看到。

##### 添加 HTML 模板

接下来，我需要为新创建的组件添加简单的 HTML。HTML 代码如下：

```html
<label class="cb-container">
  {{ text }}
  <input type="checkbox"
         [checked]="isChecked"
         (change)="onChanged($event)"
         (blur)="onTouched()"
         [disabled]="disabled"/>
  <span class="checkmark"></span>
</label>
```

`<label>` 元素作为复选框的容器。它包裹着输入框，意味着用户可以点击标签来勾选或取消勾选复选框。标签内部有一个文本占位符，将被组件中的值替换。类型为 `checkbox` 的 `<input>` 元素代表复选框本身。它包含一些重要属性：

- `checked` 属性根据组件中的值决定复选框是否被选中。
- `change` 事件处理器在复选框值变化时触发组件中的方法。我们很快会用到它。
- `blur` 事件在复选框失去焦点时触发 Angular 组件中的方法。您很快就会看到它的重要性。
- `disabled` 属性顾名思义：根据组件中的值禁用复选框。不出所料，如果设置为“真值”，复选框将被禁用。带有 `checkmark` 类的 `<span>` 元素代表复选框的可视化指示器。

##### 组件字段

HTML 模板完成后，下一步是创建所引用的字段和函数。我在组件类的顶部添加了两个字段，并在构造函数之后添加了事件处理器。

```typescript
@Input() text = '';
@Input() disabled = false;
```

两个字段都使用了 Angular 的 `@Input` 装饰器进行注解，这使得它们的值可以从父组件通过标准 HTML 语法进行指定。

```typescript
onChanged($event: Event) {
  const isChecked = ($event.target as HTMLInputElement)?.checked;
  this.isChecked = isChecked;
}
```

每当 `<input>` 发生变化时（即复选框被勾选或清除），`onChanged` 函数就会被调用。`$event` 参数是一个标准的 HTML DOM `Event` 对象。在此函数中，我根据复选框的实际状态手动将 `isChecked` 字段设置为 `true` 或 `false`。我有点过于谨慎，将事件目标转换为 `HTMLInputElement`，并在获取 `checked` 属性之前确保其值为“真”。也许有点多虑，但确实有效。

#### 没有值访问器

至此，我们有了一个可以嵌入任何其他组件的自定义复选框。

```html
<app-my-checkbox text="你喜欢猫吗？" disabled="false"></app-my-checkbox>
```

它可以工作，但存在两个问题：

- 宿主容器在运行时无法获取复选框的状态。
- 无法使用 `[(ngModel)]` 属性。如果使用，运行时将收到一个讨厌的错误，提示组件上没有“值访问器（No Value Accessor）”。

幸运的是，这两个问题有共同的解决方案。自定义组件需要实现 Angular 的 `ControlValueAccessor` 接口。

#### ControlValueAccessor

如果您查阅该接口，会发现它包含四个函数，每个函数都需要在组件中实现。我们将逐一分析这些函数。

##### writeValue()

每当宿主组件更改值时，Angular 会调用此函数。您只需要处理传入的值。这里，我只是简单地存储该值，由于内部数据绑定，这会同时更改复选框的状态。

```typescript
writeValue(obj: boolean): void {
  this.isChecked = obj;
}
```

##### registerOnChange()

Angular 会调用此函数，以提供一个回调函数，组件在发生更改时需要调用该回调函数。

```typescript
onChange = (_) => {}; // 空操作
registerOnChange(fn: any): void {
  // 将内部函数替换为提供的函数
  this.onChange = fn;
}
```

我遵循的模式是在组件上创建一个默认的 `onChange` 函数，该函数不做任何操作。然后当 Angular 调用 `registerOnChange` 时，组件的 `onChange` 函数被替换为提供的回调函数。

然而，这只是故事的一半。自定义组件需要调用这个回调，这发生在绑定到复选框的 `onChanged` 函数中。为此，组件直接调用内部的 `onChange` 函数，该函数应该是 Angular 注册的回调。如果没有注册回调，则会调用默认的空操作函数。这避免了“是否为空”的检查。

```typescript
onChanged($event: Event) {
  const isChecked = ($event.target as HTMLInputElement)?.checked;
  this.isChecked = isChecked;
  this.onChange(isChecked);
}
```

##### registerOnTouched()

这个函数稍微隐晦一些，对于复选框控件来说似乎不是必需的。根据官方文档：

> 在实现自己的值访问器中的 `registerOnTouched` 时，请保存给定的函数，以便在控件应被视为失去焦点或“被触碰”时，你的类能调用它。


### 自定义表单控件实现

这不应与移动设备中“已触摸”的概念混淆。相反，它指的是表单被触摸或修改过。在这个自定义组件中，我连接了复选框的`blur`事件。其模式与`registerOnChange()`相同。

```
onBlur = (_) => {}; // 空操作
registerOnTouched(fn: any): void {
// 调用父组件注册的 onTouched 函数（如果存在）。
// 这让父组件知道复选框失去了焦点。
this.onBlur = fn;
}
```

#### `setDisabledState()`

这个函数的作用正如你所想：当自定义组件应被禁用时，表单 API 会调用它。在此例中，我根据提供的布尔值设置了一个内部的`isDisabled`字段。然后通过数据绑定将该值反映到组件上，从而适当地启用或禁用复选框。

```
setDisabledState?(isDisabled: boolean): void {
this.disabled = isDisabled;
}
```

对于复选框来说，这一切都非常直接。你也可以想象一个更复杂的控件，它可能包含多个可以分别禁用的输入元素。Angular 表单将自定义组件视为单一控件。当它禁用该控件时，可能需要根据不同的规则禁用内部的各个元素。具体如何在你的控件中处理这一点取决于你。我添加了一些 CSS，以便在禁用时将透明度设置为 50%。

#### 注册 Provider

还有最后一步才能让所有部分协同工作。自定义组件内部的代码已经完成，但 Angular 对此仍一无所知。自 Angular 发布以来，解决方案已经发生了变化，我发现了多个已经失效的解决方案。此示例已在 Angular 8 到 16 上测试过。

注册自定义组件的最后一步是让组件在其`@Component`装饰器的`providers`数组内提供`NG_VALUE_ACCESSOR`，如下所示：

```
providers: [
{
provide: NG_VALUE_ACCESSOR,
useExisting: forwardRef(() => MyCheckboxComponent),
multi: true,
},
];
```

这段代码向 Angular 表明，该组件使用一个已存在的组件提供了自己的`NG_VALUE_ACCESSOR`。这里存在一个“第 22 条军规”式的问题，即组件此时尚未定义。Angular 通过使用`forwardRef`函数来允许这样做。基本上，它告诉依赖注入系统，所提供的组件尚未定义，但将在运行时可用。`forwardRef`函数的参数是一个返回自定义组件类的箭头函数。

最后一个属性`multi: true`表示可能会向应用程序提供多个`NG_VALUE_ACCESSOR`，可能来自多个地方。记住将其设置为`true`即可。

### 总结

至此，自定义复选框组件已准备好放入应用程序的任何其他页面或组件中。由于它是在自定义模块中定义的，任何想要使用它的其他组件都需要将该模块导入到其自身的模块（或应用程序的模块）中。

如前所示，这是在另一个组件中使用此自定义组件的完整示例。

如你所见，这需要付出一些努力，但结果是`[(ngModel)]`现在可以简单地“直接工作”，这正是我们的目标。最后，由于该组件被 Angular 识别为表单控件，它还可以添加到响应式表单中，并附带自定义验证规则（如果你需要的话）。

##### 完整组件

为方便起见，以下是完整的组件：

```
import { Component, Input, forwardRef } from "@angular/core";
import { ControlValueAccessor, NG_VALUE_ACCESSOR } from "@angular/forms";

@Component({
selector: "app-my-checkbox",
templateUrl: "./my-checkbox.component.html",
styleUrls: ["./my-checkbox.component.css"],
standalone: true,
providers: [
{
provide: NG_VALUE_ACCESSOR,
useExisting: forwardRef(() => MyCheckboxComponent),
multi: true,
},
],
})
export class MyCheckboxComponent implements ControlValueAccessor {
// 可绑定的属性
@Input() text = "";
@Input() disabled = false;

// 内部属性
isChecked = false;
onChange = (_: unknown) => {};
onBlur = (_: unknown) => {};

writeValue(obj: boolean): void {
this.isChecked = obj;
}
registerOnChange(fn: any): void {
this.onChange = fn;
}
registerOnTouched(fn: any): void {
this.onBlur = fn;
}
setDisabledState?(isDisabled: boolean): void {
this.disabled = isDisabled;
}
onChanged($event: Event) {
const isChecked = ($event.target as HTMLInputElement)?.checked;
this.isChecked = isChecked;
this.onChange(isChecked);
}
}
```

文件名：`my-checkbox.component.ts`

### 模板部分

```
<label class="checkbox">
<input
type="checkbox"
[checked]="isChecked"
(change)="onChanged($event)"
(blur)="onBlur()"
[disabled]="disabled"
/>
{{ text }}
</label>
```

文件名：`my-checkbox.component.html`

你已经在章节开头看到了 CSS 代码，因此此处不再赘述。

### 本章小结

在本章中，我们经历了一次在 Angular 应用中创建和自定义复选框的旅程，将一个普通的 HTML 和 CSS 示例转变为一个可复用的 Angular 组件。

展望未来，请牢记我们在此学到的原则——可复用组件可以显著提升开发者体验和用户界面。

展望未来，我鼓励你尝试将此自定义复选框组件添加到模板驱动表单或响应式表单中。祝你编码愉快！

### 更多信息

-   Angular 关于`ControlValueAccessor`的文档：[Angular 文档](https://angular.io/api/forms/ControlValueAccessor)（`https://angular.io/api/forms/ControlValueAccessor`）
-   W3School 自定义复选框教程：[W3Schools 教程](https://www.w3schools.com/howto/howto_css_custom_checkbox.asp)（`www.w3schools.com/howto/howto_css_custom_checkbox.asp`）
-   HTML DOM 事件对象：[HTML DOM 事件](https://www.w3schools.com/jsref/dom_obj_event.asp)（`www.w3schools.com/jsref/dom_obj_event.asp`）

