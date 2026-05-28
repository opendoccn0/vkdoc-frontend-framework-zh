# 插值

插值是一种特殊的语法，用于在 HTML 视图中展示数据。默认情况下，Angular 模板使用双花括号（`{{ }}`）分隔符在 HTML 元素中嵌入变量、表达式或函数返回的值。清单 5-1 和图 5-1 展示了插值示例的结果。它将变量 `name` 的值以 `<h2>` 元素的形式嵌入。一个简单的加法也被插值了，它计算了两个数的和并显示结果。此外，一个函数调用展示了从该函数返回的值。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig1_HTML.jpg](img/475625_1_En_5_Fig1_HTML.jpg)

**图 5-1** 清单 5-1 中插值示例的结果

```
{{name}}

 {{ 1243 + 232 }} 

 First appeared in {{getFirstAppearance()}} 
```

清单 5-1
数据绑定：插值

数据绑定的上下文是 TypeScript 类组件。也就是说，变量和函数是该组件上的类级属性和方法（参见清单 5-1 中的变量 `name` 和函数 `getFirstAppearance()`）。这些变量的值可能会动态变化。数据绑定可以自动更新 DOM 中视图的值。

> **注意**
> 我们可以通过使用组件装饰器上的 `interpolation` 字段，用不同的字符串值来覆盖默认的插值分隔符（`{{ }}`）。

## 属性绑定

属性绑定允许你将动态值绑定到 DOM 属性上。它简单自然，就像我们一直使用 HTML 元素属性一样。对于启用或禁用控件、为文本字段设置动态值或为图像设置动态路径等常见任务，你不需要使用任何特殊的 Angular 关键字（参见清单 5-2）。

```
<select [disabled]="isOptionsDisabled">
  <option>Blue</option>
  <option>Red</option>
</select>

<img [src]="imageUrl"/>

<input type="text" [value]="textValue">
```

清单 5-2
属性绑定

属性用方括号括起来以进行数据绑定。应用属性绑定只需这些操作。我们使用 TypeScript 类中定义的字段作为值。清单 5-3 包含了所使用的值：`isOptionsDisabled`、`imageUrl` 和 `textValue`。清单 5-3 在 TypeScript 文件组件中定义了这些变量。

```
@Component({
  selector: 'app-sample',
  templateUrl: './sample.component.html',
  styleUrls: ['./sample.component.css']
})
export class SampleComponent
{
  isOptionsDisabled: boolean = true;
  imageUrl: string = "/assets/angular-image.png";
  textValue: string = "welcome";
  constructor() {}
}
```

清单 5-3
带有字段的 TypeScript 类组件

你可以动态更改这些字段的值。这可以即时启用下拉菜单、更改图像并为文本字段设置新值。

### 属性绑定的替代语法

作为将属性括在方括号中的替代方法，你可以在属性名前加上 `bind-` 前缀。例如，你可以使用 `bind-disabled` 代替 `[disabled]`。两者的工作方式没有区别，只是个人喜好问题。一些开发者可能觉得某种方式比另一种更易读。清单 5-4 使用了 `bind-disabled` 语法而不是 `[disabled]`。

```
<select bind-disabled="isOptionsDisabled">
  <option>Blue</option>
  <option>Red</option>
</select>
```

清单 5-4
使用 `bind-属性名` 语法的属性绑定

> **注意**
> `bind-` 语法并不常用。将属性括在方括号中是流行的方法。此处描述替代语法仅供信息参考。

请注意，数据绑定的方向是单向的，从组件类到 HTML 模板。当组件中的值发生变化时，视图会更新。各种事件，例如服务器端 API 调用和 DOM（文档对象模型）事件，都可能导致值发生变化。数据绑定确保了视图的更新。

使用属性绑定时，绑定的目标是元素的 DOM 属性，而不是 HTML 元素的属性。请注意，DOM 的对象不同于 HTML 元素。后者是在 HTML 网页加载时创建的。DOM 属性由 HTML 元素和属性初始化。在使用网页时，DOM 元素属性可能会发生更改。

在许多情况下，属性名与属性名是匹配的，但也有例外，Angular 属性绑定依赖于 DOM 属性。

考虑一个 HTML 表格中 `<td>` 上带有 `colspan` 属性的示例。其属性名是 `colSpan`（带有大写字母 S）。清单 5-5 展示了一个错误的结果。它尝试使用带有小写字母 `s` 的属性名。请注意，`spanTwoCells` 是在 TypeScript 类中定义的变量。该值被设置为任意数字。

```
<table border=1>
  <tr>
    <td [colspan]="spanTwoCells">2.b</td>
  </tr>
</table>
```

清单 5-5
在属性绑定中错误地使用了属性

请注意以下错误。

```
compiler.js:2427 Uncaught Error: Template parse errors:
Can't bind to 'colspan' since it isn't a known property of 'td'.
```

要解决此问题，请使用带有大写字母 S 的属性名。

```
<table border=1>
  <tr>
    <td [colSpan]="spanTwoCells">2.b</td>
  </tr>
</table>
```

清单 5-6
使用 `colSpan` 属性名的属性绑定

在某些情况下可能需要使用属性名。使用属性绑定可将元素属性与变量绑定。在属性名前加上 `attr` 前缀。在清单 5-7 中，使用 `colspan`（小写字母 s）的属性名不会返回错误。

```
<table border=1>
  <tr>
    <td [attr.colspan]="spanTwoCells">2.b</td>
  </tr>
</table>
```

清单 5-7
属性绑定

## 类绑定（CSS 类）

类绑定允许你即时对元素应用 CSS 类。通常，CSS 类定义了元素的多种样式方面，包括字体、前景/背景颜色、边框样式等。

使用数据绑定可以为一个元素应用一个或多个 CSS 类。它还提供了更改 CSS 类的能力，从而改变元素的样式。

使用类绑定时，我们将所有 CSS 类合并成一个用空格分隔的字符串。在清单 5-8 中，与属性绑定类似，`class` 元素属性被括在方括号中。变量 `myCssClass` 持有一个 CSS 类列表，用于应用于 `<div>` 元素。

```
<div [class]="myCssClass">Welcome to data binding</div>
```

清单 5-8
类绑定示例

`myCssClass` 类变量的声明在清单 5-9 中。CSS 类 `show-border` 和 `show-bg-color` 位于一个用空格分隔的字符串中。

```
myCssClass: string = "show-border show-bg-color"
```

清单 5-9
在变量上使用 CSS 字符串的类

我们可以从此字符串中添加更多 CSS 类或移除现有的 CSS 类。这将改变元素的外观和感觉。

然而，编辑字符串复杂且容易出错。有一种替代方法可以即时更改 CSS 类：使用布尔变量，通过切换这些变量来启用或禁用 CSS 类。当为 true 时，应用该 CSS 类（反之亦然）。清单 5-10 在组件类中声明了布尔变量。这些值已初始化。该值可以根据用户交互、服务调用或任何其他条件动态更改。

```
showBorder: boolean = false;
showBgColor: boolean = true;
applyMargin: boolean = true;
```

清单 5-10
用于控制元素上 CSS 类显示或隐藏的布尔变量

在模板中，使用 `[class.class-name]` 语法与布尔变量绑定（参见清单 5-11）。

```
<div [class.show-border]="showBorder"
     [class.show-bg-color]="showBgColor"
     [class.apply-margin]="applyMargin">
  Welcome to data binding
</div>
```

清单 5-11
将布尔变量与类绑定进行绑定

图 5-2 展示了当 `showBorder` 的值为 false 时，`showBgColor` 和 `applyMargin` 为 true。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig2_HTML.jpg](img/475625_1_En_5_Fig2_HTML.jpg)

**图 5-2** 一个通过类绑定应用了 CSS 类的 div

### `ngClass` 指令

除了上一节介绍的类绑定之外，Angular 还提供了一种更简单、更好的方式来动态应用 CSS 类。该框架提供了一个开箱即用的指令 —— `ng-class` —— 它具备现成的功能，可以轻松更新 CSS 类。它允许将类名封装在一个 `TypeScript` 对象中。在清单 5-12 中，各个类名被组合到一个对象中。

```typescript
cssClasses: {[key: string]: boolean} = {
  'show-border': false,
  'show-bg-color': true,
  'apply-margin': true
}
```

清单 5-12：为数据绑定封装 CSS 类的对象

请注意 `cssClasses` 变量的数据类型 `{[key: string]: Boolean}`。让我们解读一下此示例中定义的匿名 `TypeScript` 类型。从表面上看，它是一个包含键/值对的对象。键是一个字符串。清单 5-13 中的值（`show-border`、`show-bg-color` 等）在键名中使用了连字符。典型的 `JSON` 对象不会在键名或字段名中使用连字符。考虑到我们正在定义一个 `CSS` 类，在 `CSS` 类名中使用连字符是一种常见的做法。

我们将每个键（也就是 `CSS` 类名）切换为 `true` 或 `false`。这些值可以动态更改。通过指令应用的数据绑定，`CSS` 类会反映在视图中。

#### 注意

`Angular` 中的指令允许为 `HTML` 标记和元素添加自定义行为。我将在后续章节中讨论指令。

`cssClasses` 变量在 `HTML` 模板中的用法如清单 5-13 所示。它是一个属性指令，其使用方式类似于属性数据绑定。

```html
清单 5-13：使用 `ngClass` 的模板
```

## 样式绑定

样式绑定允许你动态更改元素的样式。类绑定作用于 `CSS` 类（将多个 `CSS` 样式封装到单个 `CSS` 类中），而样式绑定则有助于处理内联样式（参见清单 5-14）。

```html
{{name}}
```

清单 5-14：样式绑定

样式绑定以单词 `style` 作为前缀。在清单 5-15 中，`fontSize` 和 `fontColor` 是 `TypeScript` 类组件中的字段；这些值可以动态更改（参见清单 5-15）。

```typescript
fontSize: number = 16;
fontColor: string = "red";
```

清单 5-15：在组件中定义的样式值

#### 注意

`font-size` 后面还跟了一个单位。在清单 5-15 中，它是 `pt`（磅值）。你可以使用其他度量单位，如 `%` 或 `px`。

根据条件更改样式的值是一种常见做法。我们可以在模板中或组件文件中完成此操作。清单 5-15 在英雄的体重大于 `180` 时应用红色文本。

```html
180 ? 'red' : 'black'">{{name}}
```

图 5-3 显示了结果。内联样式已应用到开发者工具中。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig3_HTML.jpg](img/475625_1_En_5_Fig3_HTML.jpg)

图 5-3：样式绑定的结果

### `ngStyle` 指令

`Angular` 提供了另一种更简单、更好的方式来动态应用 `CSS` 样式。使用 `ngStyle` 指令可将所有样式值封装到一个对象中。清单 5-16 位于 `TypeScript` 类组件中。`styles` 对象使用所有必要的内联样式创建。这些值是有条件的，可以更改并更新元素中的样式。

```typescript
styles: {[key: string]: string} = {
  'font-size.pt': this.fontSize,
  'color': this.heroWeight > 180 ? 'red': 'black',
  'font-weight': this.heroWeight > 180 ? 'bold': 'normal',
  'text-decoration': this.heroWeight > 180 ? 'underline': 'none'
}
```

清单 5-16：用于内联样式的样式对象

清单 5-17 是使用 `ngStyles` 指令的模板。

```html
{{name}}
```

清单 5-17：用于内联样式的 `ngStyle` 指令

图 5-4 显示了结果。请参阅开发者工具，其中已内联添加了所需的样式。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig4_HTML.jpg](img/475625_1_En_5_Fig4_HTML.jpg)

图 5-4：使用 `ngStyles` 的结果

## 事件绑定

当用户更改文本字段的值、单击按钮或提交表单时，`TypeScript` 代码需要捕获用户的操作和数据输入。事件绑定用于此目的。每次操作、按键和按钮点击都会生成事件。绑定的方向是从视图或 `HTML` 模板到 `TypeScript` 文件组件。它与属性绑定的方向相反。

我们将元素上的事件与 `TypeScript` 文件组件中的函数绑定。绑定的上下文（如同属性绑定）保留在 `TypeScript` 类组件中。

`Angular` 捕获元素发出的事件并创建一个 `$event` 对象。由于存在多种类型的事件（由各种控件触发），因此 `$event` 对象的结构也有所不同。根据事件类型，我们可以从该对象中捕获必要的信息。

在清单 5-18 中，有一个文本字段。我们将捕获文本字段中的输入事件。要捕获输入事件，请将事件名称括在花括号中。我们可以调用在 `TypeScript` 类组件中定义的处理函数。此函数通常处理该事件。对于此示例，我们将打印事件对象。

```html
--HTML 模板文件中的内容---
<input [value]="name" (input)="handleEvent($event)">

--TypeScript 事件处理程序---
handleEvent(event) {
  console.log("$event 对象", event);
  console.log(`事件类型`, event.type);
  console.log("事件目标元素上的值", event.target.value);
}
```

清单 5-18：输入事件和处理程序

#### 注意

对于绑定，事件可以用花括号括起来，也可以加上 `on-eventName` 前缀。`(click)="handlerName()"` 等同于 `on-click="handlerName"`。

有三个 `console.log` 语句打印事件对象。

-   第一个语句打印完整的事件对象。
-   第二个语句打印事件类型信息，该信息因 `HTML` 元素可生成的各类事件而异。
-   第三个语句打印元素的值，这对于文本字段、下拉列表等输入控件非常有用。另一方面，按钮等元素的值通常不会改变。

我们通过 `target` 对象中的 `value` 字段来获取值。`target` 位于元素所引发的事件对象上。

图 5-5 展示了结果。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig5_HTML.jpg](img/475625_1_En_5_Fig5_HTML.jpg)

**图 5-5** 输入文本字段的事件处理器输出

事件类型是 `"input"`，值是输入到文本字段中的数据。

让我们在其他各种事件上测试这个处理函数。代码清单 5-19 和图 5-6 展示了一个下拉列表的变更事件。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig6_HTML.jpg](img/475625_1_En_5_Fig6_HTML.jpg)

**图 5-6** 下拉列表的事件处理器输出

```html
Blue
Red
```

代码清单 5-19：带变更事件的下拉列表

事件类型是 `"change"`，值是下拉列表中选中的值。代码清单 5-20 和图 5-7 展示了一个按钮点击事件。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig7_HTML.jpg](img/475625_1_En_5_Fig7_HTML.jpg)

**图 5-7** 按钮的事件处理器输出

```html
Click me
```

代码清单 5-20：带点击事件的按钮

通常，事件类型是`"click"`，并且按钮的值并不重要。

此示例中的事件处理器仅用于演示。典型的事件处理器可能会更新与组件关联的模型对象。该模型对象最终可能被发送到服务器 API 以在数据库中进行插入或更新操作。

属性绑定和插值将值从模型对象（组件字段）`提供给视图`（HTML 模板）。事件绑定捕获视图或 HTML 模板中的用户输入。它将值从视图（HTML 模板）`提供给模型对象`（组件字段）。

到目前为止，数据绑定是单向的——要么从模型对象到视图，要么从视图到模型对象。

在代码清单 5-21 中，我们结合了这两者，并使用事件绑定将文本字段中捕获的值更新到一个变量中。它使用属性绑定在一个元素中显示该值。

```
代码清单 5-21
结合属性绑定和事件绑定
```

我们使用`$event.target.value`将文本字段的输入值捕获到一个名为`superheroName`的变量中。我们使用`innerText`属性绑定来在一个元素中显示输入字段的值。当触发`input`事件时（每次按键都会触发），它会更新标签。图 5-8 展示了结果。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig8_HTML.jpg](img/475625_1_En_5_Fig8_HTML.jpg)

**图 5-8** 属性绑定与事件绑定的结合结果

## 双向数据绑定

双向数据绑定简化了当用户更改视图时更新模型对象，以及当模型对象更改时更新视图的过程；因此，它被称为双向绑定。

为了简化双向数据绑定，Angular 提供了一个指令——`ngModel`，该指令直接来自`@angular/forms`中的`FormsModule`。请按照以下步骤实现双向数据绑定。

1.  导入表单模块。

    我们一直在构建超级英雄组件，作为超级英雄 Material Design 模块的一部分。在其中导入表单模块，以便我们可以使用`ngModel`进行双向数据绑定。在`superheroes-material-design.module.ts`中做出如代码清单 5-22 所示的修改。

    请注意，我们从`@angular/forms`导入了`FormsModule`。接着，我们将其添加到了 TypeScript 类的`@NgModule`装饰器的`imports`数组中。

2.  在组件中使用`ngModel`进行双向数据绑定。如上一节所述，双向数据绑定是将属性绑定（使用方括号括起变量的语法）和事件绑定（使用圆括号括起变量的语法）结合起来。

```
import { FormsModule } from '@angular/forms';

@NgModule({
  declarations: [
    // 为简洁起见，代码已移除
  ],
  imports: [
    // 为简洁起见，代码已移除
    FormsModule
  ],
})
export class SuperheroesMaterialDesignModule { }
```

代码清单 5-22
为`ngModel`导入`FormsModule`

`ngModel`指令使您能够通过将指令名称放在中间来将两者结合起来：`[(ngModel)]`。它通常被称为`盒子里的香蕉`。

考虑对超级英雄个人资料组件中文本输入字段的以下修改（见代码清单 5-23）。

```
代码清单 5-23
文本字段上用于双向数据绑定的 ngModel
```

在视图中使用插值或属性绑定的不同元素上使用`superheroName`变量（模型变量）。当对文本字段进行更改时，该值会反映在另一个元素中（见代码清单 5-24）。

```
{{superheroName}}
```

代码清单 5-24
使用插值或属性绑定显示`ngModel`值

或者

`ngModel`指令在每次文本字段发生更改时，都会在内部引发一个`ngModelChange`事件。该事件在模型对象上设置一个值。Angular 将该指令添加到输入元素中。

# 变更检测

到目前为止，你已经了解了数据绑定及其方法。你知道 Angular 会从模型更新视图，反之亦然。模型指的是 TypeScript 类组件中的一个字段或对象。模型是视图（数据）的对象表示。

变更检测在数据绑定中扮演着重要角色。数据可能因各种原因发生变更，包括：

*   **用户交互：** 使用按钮、滑动等控件编辑字段并执行操作。
*   **Ajax 调用：** 使用 RESTful API 调用从远程服务器检索数据的 XHR 和 fetch 调用。
*   **JavaScript API：** 超时机制，例如`setTimeout`和`setInterval`。

变更检测过程会识别变更并同步视图和模型。

Angular 在变更检测过程中使用了`Zone.js`。它是 Angular 附带的一个 JavaScript 库。它为变更检测提供了执行上下文。借助`Zone.js`，Angular 能够接入浏览器 API 来识别变更。当用户与视图交互，或 Ajax 调用返回数据时，每个组件都会进行变更检测。

如第 4 章所述，组件被组织成一棵树。Angular 从一个主 Angular 模块上的根组件开始，该模块负责启动应用程序。其中包含子组件，而子组件又包含更多组件。图 5-9 是一个用于演示组件树的假设性示例。它描绘了一个根组件，该根组件有三个组件，分别用于实现页面导航、左侧导航、标签页和工具栏。标签页组件有两个子组件，用于添加和展示超级英雄。工具栏组件有一个标题组件。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig9_HTML.jpg](img/475625_1_En_5_Fig9_HTML.jpg)

**图 5-9** – 组件树及每个组件对应的变更检测器

Angular 会为每个组件创建一个变更检测器。这个变更检测器并非整个应用程序通用的，而是专门为每个组件创建的，这使得变更检测过程更快。变更检测器识别模板表达式的变更，并更新视图和模型对象。图 5-9 描绘了每个组件中独立的变更检测器。

Angular 强调通过输入属性实现从父组件到子组件的单向数据流。当检测到变更时，它会传播到所有子组件，进而向下传递到其他节点。

检测变更是一个比较组件先前输入与新输入的简单过程。如果识别到变更，则在组件下的完整树中，验证模板表达式与模型是否同步。

## 变更检测策略

变更检测策略应用于组件级别。我们可以将策略作为组件装饰器的一部分进行指定。它会影响该组件及其子组件。Angular 提供了两种变更检测策略：默认策略和`OnPush`策略。

变更可能由用户交互（例如点击按钮或 API 调用）引起。变更会从父组件传播到子组件。通常，通过输入参数值的变更来识别变更。

在图 5-10 中，`AppComponent`有两个子组件：`Toolbar`和`SuperheroProfile`。`AppComponent`包含一个表单，用于将超级英雄从一个城市移动到另一个城市。当在`AppComponent`中识别到变更（用户点击“Go”按钮）时，需要将该变更传播到`SuperheroProfile`组件，以便更新概要文件中的城市名称。

![../images/475625_1_En_5_Chapter/475625_1_En_5_Fig10_HTML.jpg](img/475625_1_En_5_Fig10_HTML.jpg)

**图 5-10** – 变更检测示例

### 默认变更检测策略

顾名思义，默认变更检测策略是组件及其子组件的默认策略。在图 5-10 中，`SuperheroProfile`组件拥有清单 5-25 中所示的输入属性。`AppComponent`中的属性数据绑定和字段如清单 5-25 所示。

```
清单 5-25
SuperheroProfile 组件的输入属性
```

清单 5-26 展示了在组件类中声明的`name`、`address`和`superpowers`属性。

```
export class AppComponent {
  title: string = "Superheroes";
  name: string = "Chhota Bheem";
  firstAppearance: number = 2008;
  superpowers: Array = [
    "Can fly",
    "Strength and Stamina",
    "Kids love him"
  ];
  address: AddressType = {
    firstLine: "Road # 4",
    city: "Bengaluru"
  };
  // 为简洁起见，其余代码已移除
}
```

清单 5-26
作为 Superhero Profile 组件输入属性的类字段

## 注意

如前所述，每个组件都会生成一个独立的变更检测器。当引发可能导致变更的事件时，它会比较输入属性、先前值和最新值。如果存在差异，则识别出变更并更新组件模板。

对于 `SuperheroProfile` 组件，每个输入属性值——`superpowers`、`address`、`name`、`firstAppearance` 和 `lives-in`——都会被比较。

以默认变更检测策略为例，`name` 和 `firstAppearance` 会在前后值之间进行比较。它们的值类型分别是字符串和数字。如果值发生变更，简单的 `===` 比较就能识别出来；但对于引用类型（例如 `address`），情况则不同。如果我们更新 `address` 对象，相等比较（`===`）将会失败。引用比较检查的是对象的内存地址。我们更新的是同一个对象，因此不会识别出任何变更。在这里，`address` 是一个可变类型对象。

还有不可变类型对象，其值不会改变。要更新这些类型的值，我们需要在不同的内存位置创建一个新对象。

因此，Angular 必须比较对象中的所有字段。在默认变更检测策略中，这正是由特定组件的变更检测器完成的；但是，它只比较那些属于超级英雄概要文件组件模板中的字段。在上例中，比较了 `address` 字段、`city` 字段和 `firstLine` 变量的值。

当用户在 `AppComponent` 的文本字段中更改值时，新值会传播到 `SuperheroProfile` 组件。

这种方法开销较大，因为代码必须比较子对象和子字段，但在识别变更方面非常有效。

## 注释

总体来看，与 AngularJS 1.x 的 digest 循环性能相比，Angular 组件级的变更检测器效率更高、速度更快。

清单 5-27 明确指出了默认的变更检测策略。由于该策略是默认策略，因此无需显式指定。

```typescript
@Component({
  selector: 'app-superhero-profile',
  templateUrl: './superhero-profile.component.html',
  changeDetection: ChangeDetectionStrategy.Default
})
export class SuperheroProfileComponent implements OnInit, OnChanges {
  // 为简洁起见，省略了其余代码
}
```

清单 5-27 默认变更检测策略

### OnPush 变更检测策略

`OnPush` 按引用来比较值。它不会比较引用类型中的各个字段；因此，它比默认方法更快。

在清单 5-28 中，`address` 对象是按引用比较的。即使 `SuperheroProfile` 组件的模板中包含这两个地址字段（`firstLine` 和 `city`），也不会对它们进行比较。

如果使用 `OnPush` 策略（以获得更好的性能），我们需要使用不可变对象。如前所述，不可变对象永远不能被修改或更新。每次发生变化时都会创建一个新实例。因此，新实例拥有新的内存位置。这确保了引用比较能够识别出变化，并且由于无需比较各个字段，比较速度更快。

清单 5-28 是 `OnPush` 变更检测策略。

```typescript
@Component({
  selector: 'app-superhero-profile',
  templateUrl: './superhero-profile.component.html',
  changeDetection: ChangeDetectionStrategy.OnPush
})
export class SuperheroProfileComponent implements OnInit, OnChanges {
  // 为简洁起见，省略了其余代码
}
```

清单 5-28 OnPush 变更检测策略

## 本章小结

本章涵盖了 Angular 的数据绑定和变更检测特性。首先解释了数据绑定及其如何简化 Web 应用程序的开发。

插值绑定和属性绑定有助于在模板中显示 TypeScript 组件字段的值。它们作用于模板或视图，而非模型。

事件绑定允许用户所做的更改反映到模型对象中。模型对象在 TypeScript 组件类中定义。这些是使用组件定义的字段和对象。

CSS 类绑定和样式绑定将数据绑定的能力与网页样式功能结合起来。

变更检测对于构建高性能、流畅的 Web UI 应用程序至关重要。本章讨论了两种变更检测策略：默认策略和 on-push 策略。

## 练习

创建一个表单，允许用户输入恐龙的以下信息。

*   恐龙名称
*   描述
*   科属下拉菜单：可选值有 [Herrerasauridae](https://en.wikipedia.org/wiki/Herrerasauridae)、Ceratopsidae、Tyrannosauridae 和 Plateosauridae
*   提交按钮

用户应在页面的一个独立区域中看到恐龙信息。该区域可以在表单的侧面或下方。使用插值绑定在此区域显示恐龙的值。

使用 `ngModel` 和双向数据绑定将表单的值持久化到模型对象中。

当点击提交按钮时，控制台会记录用户提供的值。

# 6. Angular：指令

Angular 有助于构建声明式的、使用 HTML 标记的视图。Angular 有助于重用大部分 HTML 元素和特性。它有助于扩展功能，使其成为一个强大的框架。

本章描述了各种类型的指令。列出了一些 Angular 最流行的内置指令。这些指令有助于在 HTML 模板中编写条件逻辑、遍历集合并动态应用样式。

## 指令

Angular 提供了增强 HTML 模板并添加额外特性和功能的能力。指令在其中扮演着重要角色。Angular 中有三类指令。

*   本章讨论 Angular 中的内置指令。它们功能强大，在构建 Web 应用程序时经常使用。

*   **组件**：这种类型的指令允许你创建自定义元素。这是一个强大的特性，提供了 Angular 应用程序的最大可重用性。它可以说是 Angular 中使用最广泛的特性。本书有一整章专门介绍组件。

*   **结构型指令**：这种类型的指令允许你自定义和修改视图的结构。例如，超级英雄列表就是一个视图。你可以使用一个指令来遍历可用的超级英雄列表，并以有序列表的形式展示它们。再比如，想象一下超级英雄的联系信息默认是隐藏的。你可以根据用户请求有条件地显示它。

    有条件地显示或隐藏联系信息是对超级英雄视图的结构性更改。遍历超级英雄列表并显示可用的超级英雄也是一种结构性操作。

*   **属性型指令**：属性型指令增强元素的行为和视图。它可能为元素添加额外的功能。`ngStyle` 就是一个属性型指令的例子。本章节将描述此指令。

### 在 HTML 模板中使用 `ng-template` 指令

`ng-template` 是一个 Angular 元素。你可以用它来引用 HTML 模板中的一个块。这对于显示或隐藏组件的某个部分，或者在模板的一个或多个位置使用一个 HTML 块非常有用。

你可以使用*模板引用变量*为 HTML 块提供一个名称。在清单 6-1 中，一个显示超级英雄信息的组件将联系信息部分包裹在了 `ng-template` 中（见第 8 至 13 行）。提供了一个模板引用变量来引用其内容（见第 8 行的 `#heroContactDetails`）。

## 注释

请参考第 4 章中的 `@ViewChild()` 实现，了解如何在 TypeScript 文件组件中使用模板引用变量。

第 8 至 13 行中的 HTML 块在页面加载时不会显示。它是一个等待被使用的 HTML 块。请参考第 5 行，它使用了 `ngTemplateOutlet` 结构型指令。它引用了 `heroContactDetails`，即第 8 行中定义的模板引用变量。因此，超级英雄联系信息的 HTML 块在第 5 行被渲染出来。

我们将模板放在 `<hr>` 元素之间，以突出显示模板位置已被渲染。结果如图 6-1 所示。

![../images/475625_1_En_6_Chapter/475625_1_En_6_Fig1_HTML.jpg](img/475625_1_En_6_Fig1_HTML.jpg)

图 6-1 联系信息模板

```html
1. <div>
2.   <h2>
3.     小屁孩贝姆
4.     爱 laddu。每天都变得更强壮
5.     <ng-container *ngTemplateOutlet="heroContactDetails"></ng-container>
6.   </h2>
7. </div>
8. <ng-template #heroContactDetails>
9.   <hr>
10.   <div>
11.     <p>联系信息</p>
12.     <p>邮箱：ChhottaBheem@angularsample.com</p>
13.     <p>在印度的 Dholakpur 村与他见面。</p>
14.   </div>
15. </ng-template>
```

清单 6-1 在超级英雄组件中使用 `ng-template`

### 在 HTML 模板中使用 `if…else` 条件

要在 HTML 模板中加入条件逻辑，我们可以使用 `*ngIf` 指令。这是一个结构型指令。想象一下，我们想根据条件显示或隐藏组件的某一部分。让我们增强一下清单 6-2。考虑在用户明确选中某个复选框时，显示超级英雄的联系方式。默认情况下（或当用户取消选中复选框时），联系信息是隐藏的。

我们可以通过 `*ngIf` 指令实现此功能。在清单 6-2 的第 1 行，当 `showContacts` 值为 `true` 时，显示联系方式模板。联系方式模板写在第 2 行到第 7 行。

```
1. <div *ngIf="showContacts">
2.   <div>
3.     <h4>联系详情</h4>
4.     <p>邮箱：ChhottaBheem@angularsample.com</p>
5.     <p>在印度 Dholakpur 村庄与他相见。</p>
6.   </div>
7. </div>
```

**清单 6-2** 满足条件时显示元素

### 注意

结构型指令以星号（`*`）为前缀。

在清单 6-3 中，`showContacts` 的值由一个带有 `ngModel` 数据绑定的复选框设置。当用户选中或取消选中该复选框时，数据绑定会更新 `*ngIf`。我们可以实时显示或隐藏联系信息。

```
<label>
  <input type="checkbox" [(ngModel)]="showContacts"> 显示联系详情
</label>
```

**清单 6-3** 用于切换真/假条件的复选框

让我们通过添加一个 `else` 条件来改进这段示例代码。当复选框未被选中时，显示一条消息，表明联系信息已被隐藏。清单 6-4 为指令添加了一个 `else` 条件。注意使用了 `hiddenText` 模板的 `else` 条件。第 8 行到第 11 行之间的 HTML 代码用于显示消息文本。

请注意第一行中与 `*ngIf` 指令一起使用的 `if…else` 语法（见清单 6-4）。我们使用了两个模板引用变量：第一个变量 `contactDetails`，后跟 "then" 关键字，用于条件为 `true` 时；第二个变量 `hiddenText`，后跟 "else" 关键字，用于条件为 `false` 时。

```
1. <div *ngIf="showContacts; then contactDetails else hiddenText"></div>
2.  
3. <ng-template #contactDetails>
4.   <div>
5.     <h4>联系详情</h4>
6.     <p>邮箱：ChhottaBheem@angularsample.com</p>
7.     <p>在印度 Dholakpur 村庄与他相见。</p>
8.   </div>
9. </ng-template>
10. <ng-template #hiddenText>
11.   <p><em>联系信息已被隐藏。</em></p>
12. </ng-template>
```

**清单 6-4** 超级英雄联系方式的 Else 条件

### 注意

清单 6-4 使用了一个布尔变量 `showContacts`，它可以为 `true/false`。任何返回 `true/false` 的条件语句都可以与 `*ngIf` 一起使用。

### 在 HTML 模板中使用 `ng-container` 指令

`ng-container` 用于包裹 HTML 元素。通常，HTML 元素被包裹在像 `<div>`、`<span>`、`<p>` 等元素中；然而，应用程序可能会使用这些元素时预定义的特定样式。例如，一个 Web 应用程序上可能存在全局样式，为 `<div>` 元素应用特定的外边距和内边距。当你试图在组件中包裹一组元素时，这种样式可能会产生干扰。为了解决这种情况，你可以使用 `ng-container`。它在浏览器中渲染时不会作为 HTML 元素显示；因此，不会有样式应用过来干扰它所封装的那组元素。

请参考清单 6-3 和清单 6-4 的第一行。这里使用了 `<div>` 作为条件逻辑的占位符；在其位置显示的是 `#contactDetails` 模板或 `#hiddenText` 模板。如果 `<div>` 使用了全局样式，此处也会应用该样式。你可以在这里使用 `ng-container` 来代替 `<div>`。

你可以进一步简化代码示例，将内容直接放在 `ng-container` 内部显示，而不是为其使用单独的模板。这移除了 `#contactDetails` 作为一个独立的部分（见清单 6-5）。

```
1. <ng-container *ngIf="showContacts; else hiddenText">
2.   <div>
3.     <h4>联系详情</h4>
4.     <p>邮箱：ChhottaBheem@angularsample.com</p>
5.     <p>在印度 Dholakpur 村庄与他相见。</p>
6.   </div>
7. </ng-container>
8. <ng-template #hiddenText>
9.   <p><em>联系信息已被隐藏。</em></p>
10. </ng-template>
```

**清单 6-5** 简化的条件逻辑

注意，`*ngIf="showContacts; then contactDetails else hiddenText"` 被简化为 `*ngIf="showContacts else hiddenText"`。

图 6-2 显示了结果。

![../images/475625_1_En_6_Chapter/475625_1_En_6_Fig2_HTML.jpg](img/475625_1_En_6_Fig2_HTML.jpg)

**图 6-2** 联系详情有条件地显示/隐藏

在图 6-3 中，`ng-container` 不会作为元素在渲染后的 HTML 中显示。

![../images/475625_1_En_6_Chapter/475625_1_En_6_Fig3_HTML.jpg](img/475625_1_En_6_Fig3_HTML.jpg)

**图 6-3** 使用 `ng-container` 时渲染的 HTML

### 在 HTML 模板中使用 Switch Case

`*ngIf` 对于简单的 `if/else` 条件非常有用。如果条件涉及比较多个值，请使用以下指令。

- `*ngSwitch`：要与多个值进行比较的变量。
- `*ngSwitchCase`：要比较的众多值之一。通常会使用一系列 `ngSwitchCase` 指令。
- `*ngSwitchDefault`：当没有任何值匹配时的默认值。

为了更好地理解用法，假设出生地是一个输入文本字段。如果用户输入的是地球上的地点，则显示“地球人”标签。对于外星地点，则显示“外星人”标签。如果它与任何已知值都不匹配，则显示一条默认消息，要求提供一个已知值。清单 6-6 使用了 `ngSwitch`、`ngSwitchCase` 和 `ngSwitchDefault` 指令。

```
1. <div>
2.   <label>提供出生地： </label>
3.   <input type="text" [(ngModel)]="birthplace">
4. </div>
5. <div [ngSwitch]="birthplace">
6.   <p *ngSwitchCase="'Dholakpur'">地球人</p>
7.   <p *ngSwitchCase="'Kryptonopolis'">外星人</p>
8.   <p *ngSwitchCase="'Oa'">外星人</p>
9.   <p *ngSwitchCase="'Earth'">地球人</p>
10.  <p *ngSwitchCase="'Mars'">地球人</p>
11.  <p *ngSwitchDefault>请提供一个已知的出生地</p>
12. </div>
```

**清单 6-6** Switch/Case 有条件地验证多个值

请参考清单 6-7 中的第 2 行。`ngSwitch` 指令检查 `birthplace` 变量中的相等性条件。如果文本字段中提供的值（第 1 行）与第 3 行到第 8 行之间提供的某个值匹配，则会显示相应的值。`ngSwitch` 变量会与 `ngSwitchCase` 值进行比较。在示例中，我们使用的是字符串值。像 `Dholakpur`、`Kryptonopolis` 等值并未与变量进行数据绑定。

当没有任何值匹配时，会显示一条默认消息“请提供一个已知的出生地”（见第 9 行）。图 6-4 显示了结果。

![../images/475625_1_En_6_Chapter/475625_1_En_6_Fig4_HTML.jpg](img/475625_1_En_6_Fig4_HTML.jpg)

**图 6-4** 使用 Switch/Case 的结果

### 在 HTML 模板中遍历数组

使用 `*ngForOf` 结构型指令来遍历一个元素数组。考虑一个例子。组件中有一个要显示的超级英雄列表。我们可以遍历这些对象以处理并显示每个对象。为简单起见，我们考虑使用一个由简单字符串组成的数组，如清单 6-7 所示。

```
@Component({ // 为简洁起见，删除了代码 })
export class HomeComponent implements OnInit {
  superheroes = [
    "Spiderman",
    "Chhota Bheem",
    "Superman",
    "Batman"
  ];
  constructor() { }
  ngOnInit() {  }
}
```

**清单 6-7** TypeScript 文件组件中的超级英雄列表

经常使用 `*ngForOf` 指令的简写形式。清单 6-8 遍历 `superheroes` 并在列表中显示这些值。我们创建了一个 `hero` 变量，通过 `*let hero of superheroes` 来表示每个英雄字符串。考虑到 `hero` 是一个简单的字符串，我们使用插值数据绑定（`{{hero}}`）来显示该值。

### 注意

如果 `superheroes` 是一个对象数组，那么 `hero` 局部变量就是数组中的一个对象。你可以使用 `hero.fieldName` 语法来显示字段。

```
<ul>
  <li *ngFor="let hero of superheroes">{{hero}}</li>
</ul>
```

**清单 6-8** 在 HTML 模板中遍历超级英雄

图 6-5 显示了结果。

![../images/475625_1_En_6_Chapter/475625_1_En_6_Fig5_HTML.jpg](img/475625_1_En_6_Fig5_HTML.jpg)

图 6-5  
超级英雄列表

清单 6-9 是 `ngFor` 的简写形式。这种形式简化了语法。我们可以将 `*ngFor` 简写形式展开为 `ngForOf` 语法（参见清单 6-9）。

```
{{hero}}
```

清单 6-9

使用超级英雄数组的 `ngForOf`

### 在 `ngFor` 中使用局部变量

你可以与该指令一起使用以下局部变量。

*   `index`：为每次迭代存储一个从零开始的索引号
*   `first`：如果是第一次迭代，则设置为 `true`。
*   `last`：如果是最后一次迭代，则设置为 `true`。
*   `even`：如果是偶数次迭代，则设置为 `true`。
*   `odd`：如果是奇数次迭代，则设置为 `true`。

清单 6-10 使用了这些变量。在第一行中，每个局部变量都被起了别名以便使用；例如，`index` 的别名为 `i`。第 2 行显示了项目编号。我们将其加一，因为它是从零开始的索引。

在第 3 到第 6 行中，有条件地检查局部变量值是否设置为 `true`。如果是，我们将显示字符串，标识它是第一个项目还是最后一个项目，或者是偶数项还是奇数项。

```
1.    
2.    {{i+1}}. {{hero}}
3.    (first)
4.    (last)
5.    (even)
6.    (odd)
7.  
```

清单 6-10

显示局部变量

### 注意

注意 `[ngIf]="expressionOrBoolean"`。`*ngIf="expressionOrBoolean"` 指令语法在页面加载时不会显示该值。使用后者时，模板预期在其他地方被引用和使用。

图 6-6 显示了结果。

![../images/475625_1_En_6_Chapter/475625_1_En_6_Fig6_HTML.jpg](img/475625_1_En_6_Fig6_HTML.jpg)

图 6-6  
在 `ngFor` 上带有局部变量的超级英雄列表

### 使用 `ngStyle` 动态更改样式

我们使用 `ngStyle` 指令来动态更新元素上的样式。通常，样式是预定义的，我们不需要指令来更新它们。然而，考虑一种需求，即当用户选择或取消选择屏幕上的值时更新样式。我们可以使用 `ngStyle`（一个用于分组样式的属性指令）将其应用于元素。图 6-7 是一个用例。

![../images/475625_1_En_6_Chapter/475625_1_En_6_Fig7_HTML.jpg](img/475625_1_En_6_Fig7_HTML.jpg)

图 6-7  
用于动态更新样式的 `ngStyle`

可选样式包括粗体、斜体和删除线。

使用 `ngStyle` 指令将组合的派生样式应用于标题元素 Chhotta Bheem。在清单 6-11 中，`titleStyle` 变量保存了分组的样式值。

```
Chhotta Bheem
```

清单 6-11

`ngStyle` 用法

清单 6-12 将样式分组（在 TypeScript 文件组件中），并通过 getter 函数将其暴露给 HTML 模板。getter 函数在清单 6-12 中使用。

```
@Component({// 为简洁起见，删除了代码})
export class HomeComponent implements OnInit {
  isItalic = false;
  isBold = false;
  isStrikeThrough = false;
  get titleStyle(){
    return {
      'text-decoration': this.isStrikeThrough ? 'line-through' : 'none',
      'font-weight': this.isBold ? 'bold': 'normal',
      'font-style': this.isItalic ? 'italic': 'normal',
      'font-size': '24px'
    };
  }
  constructor() { }
  ngOnInit() {  }
}
```

清单 6-12

`titleStyle`，一个为超级英雄标题分组样式的变量

`text-decoration`、`font-weight` 和 `font-style` 样式是条件应用的。它们基于 `isItalic`、`isBold` 和 `isStrikeThrough` 类变量。这些变量与模板 HTML 文件中的 `ngModel` 双向数据绑定一起使用。`text-decoration`、`font-weight` 和 `font-style` 名称与 CSS 样式名称匹配。它们被包装在一个 JSON 对象中（参见清单 6-13）。

```
1\. 
2\.       粗体
3\. 
4\. 
5\.    斜体
6\. 
7\. 
8\.   9\.    删除线
10\. 
11\. Chhotta Bheem
```

清单 6-13

带有 `ngStyle` 的 HTML 模板

`ngStyle` 属性指令应用于第 11 行。当用户更改值时，组件会重新渲染，以通过 `ngStyle` 指令应用新的样式。它将 JSON 对象中的样式转换为元素上的样式。图 6-8 显示了该指令对元素应用选定的 CSS 样式。

![../images/475625_1_En_6_Chapter/475625_1_En_6_Fig8_HTML.jpg](img/475625_1_En_6_Fig8_HTML.jpg)

图 6-8  
`ngStyle` 修改 DOM 上的样式

## 结论

本章向你介绍了指令。它描述了组件型指令、结构型指令和属性型指令的类型。

它描述了两个 Angular 元素的目的和用法：`ng-template` 和 `ng-container`。

它列出了一些重要且常用的指令，这些指令有助于在模板中编写条件逻辑：`*ngIf`、`*ngSwitch` 以及 `*ngSwitchCase` 和 `*ngSwitchDefault`。

本章还描述了 `*ngForOf`，它帮助你遍历数组。

## 练习

创建一个列表页面，显示恐龙的列表。同时遍历以下恐龙科列表，在每个项目旁边显示复选框。当用户选择一个科时，只显示属于该选定科的恐龙。

*   阿贝力龙科
*   新猎龙科
*   巨齿龙科

## 参考

*   Angular 文档（[`https://angular.io/`](https://angular.io/)）

# 7. Angular：服务与依赖注入

Angular 提供了有助于将可重用逻辑封装到服务中的功能。Angular 服务没有视图。它是在后台（仍在浏览器中）运行的逻辑和代码。

除了 Angular 服务，本章还介绍了异步结构。它从 JavaScript 中的简单回调函数开始，然后描述了 Promise 和 Observable。RxJS 用于 Observable 实现。

本章描述了 Angular 中的依赖注入，并介绍了 Angular 服务，这是功能强大且常用的功能。

## 异步函数调用

异步编程与函数调用功能强大且应用广泛，它们有助于构建流畅且能快速响应用户交互的应用程序。在构建用户界面时，长时间运行的过程可能会对用户体验产生不利影响。当某个函数调用需要花费数秒才能完成时，应用程序必须保持可用状态，并能响应用户的点击和键盘输入，这一点至关重要。

典型的函数会执行一组语句并返回一个值。调用函数会等待这个返回值。这是一种传统且同步的模型。这种模型不适用于长时间运行的函数；例如，远程服务调用（服务器端 API/HTTP 调用）可能需要数秒才能返回结果。再比如，需要用户交互和决策的用户提示可能很耗时。这可能是一个确认记录已被删除的提示。用户通常需要一两秒的时间来点击“是”或“否”进行响应。在同步模型中，应用程序在等待用户输入时不会运行其他语句。

在深入探讨 JavaScript 和 TypeScript 中的异步编程细节之前，我们先来讨论一下函数回调。这是一种广泛使用的范式。JavaScript 编程（包括 Angular 和 TypeScript）大量使用了回调，回调是由调用函数传入的一个函数。*被调用的函数*在任务完成或结果可用时会调用此回调。清单 7-1 是一个使用回调函数的示例。它使用了 `setTimeout()` API，该 API 会在指定的毫秒数后执行。

```
1. console.log("message 1");
2. setTimeout(
3.    function(){ console.log("callback invoked after 3 seconds") }
4.    , 3000);
```

5. `console.log("message 2");`

清单 7-1

`setTimeout`，一个异步函数回调的示例

```
清单 7-1 包含三条 JavaScript 语句：第 1、2 和 5 行。`setTimeout` 函数跨越了三行：第 2、3 和 4 行。

我们在 `setTimeout()` 函数中传入一个函数作为参数。这是一个简单的函数，用于打印一条控制台日志消息。`setTimeout` 的第二个参数是回调函数需要被调用的毫秒数。我们传入了 3000 毫秒/3 秒。`setTimeout`（被调用的函数）会在超时后异步地调用回调函数。被调用的函数不会等待超时发生。它会执行第 1、2 和 5 行，然后完成任务。三秒后，回调被异步调用，以打印最终的控制台消息。

输出结果如下。

- message 1
- message 2
- callback invoked after 3 seconds

## JavaScript Promise

函数回调允许你不按顺序执行语句，这为数据准备好时运行一行或多行代码提供了可能。语句无需按顺序执行，也不会阻塞其余语句。

Promise 是异步编程中的渐进式演进。一个函数可以返回一个 promise 对象。调用函数将返回的值赋给一个变量。返回的值并非真正的值，而是一个 promise（对象）。它是对任务将会被尝试执行的一个承诺（参见清单 7-2）。

```
let promiseRef: Promise = aTimetakingTask(false);
```

清单 7-2

函数调用返回的 Promise

清单 7-3 展示了 `Promise` 构造函数，该函数受到浏览器的原生支持。

```
Promise(executorCallback(resolve, reject));
```

清单 7-3

`Promise` 构造函数

每当一段代码运行时，存在两种可能性：语句成功执行并获得结果，或者出现错误，函数未能完全运行。返回 promise 的异步函数要么解决（resolve）该 promise，要么拒绝（reject）它。如果输入参数为 `true`，清单 7-4 会成功解决；否则，promise 将失败并执行拒绝操作。

```
1. aTimetakingTask (input){
2.    return new Promise( (resolve, reject) => {
3.      if(input){
4.        resolve("job well done");
5.      }else{
6.        reject("job failed");
7.      }
8.    })
9.  }
```

清单 7-4

返回 Promise 的函数

第 2 行返回了 promise。第 4 行和第 6 行的条件逻辑要么解决要么拒绝该 promise。

回到清单 7-4 中的调用函数，为了从 `promiseRef` 中检索数据，我们调用了一个 `then()` 函数。它期望接收两个回调函数：一个用于异步函数成功时的解决（resolve），另一个用于异步函数失败时的拒绝（reject）（参见清单 7-5）。

```
1.  let promiseRef: Promise = this.aTimetakingTask (false);
2.  promiseRef.then(
3.      (result) => console.log(result),
4.      (error) => console.log(error)
5.      );
```

清单 7-5

调用函数使用的 Promise 引用

或者，我们可以使用 `catch()` 函数来链式连接成功和错误处理程序。清单 7-5 实际上与清单 7-4 相似。然而，`then()` 函数会返回一个 promise。`catch()` 函数会被调用在由 `then()` 返回的 promise 上。在前面的示例中，成功和错误处理程序都定义在 `then()` 函数上。

这种替代方法对于链式连接成功和错误处理程序非常有用。它不仅在解决或拒绝时处理错误，还会处理 `then()` 成功处理程序中的错误。考虑清单 7-6 中的内容。如果在第 4 行到第 7 行之间发生错误，`catch()` 函数会处理该错误。控制权被传递到第 9 行，因为 `catch()` 正在处理由 `then()` 返回的 promise。

```
1.   promiseRef
2.     .then(
3.       (result) => {
4.            console.log(result)
5.            /* 更多代码行
6.                用于处理 promise 返回的数据。 */
7.      })
8.     .catch(
9.       (error) => console.log(error)
10.     );
```

清单 7-6

使用 `catch()` 进行错误处理

图 7-1 是使用 promise 的可视化表示。

![../images/475625_1_En_7_Chapter/475625_1_En_7_Fig1_HTML.jpg](img/475625_1_En_7_Fig1_HTML.jpg)

图 7-1

使用 Promise

## 使用 RxJS 进行响应式编程

RxJS（JavaScript 的响应式扩展）是一个开源库，它在 JavaScript 和 TypeScript 中使用响应式编程技术。Angular 大量使用 RxJS。

本节介绍 RxJS，并提供足够的信息让您理解本书中所描述的 Angular 概念。这些概念非常广泛，完整覆盖已超出本书范围。

### Observable

`Observable` 会异步地、随时地提供一个值的集合。RxJS 具有 observable 的实现。observable 将值流式传输给订阅者。

### 注意

promise 返回一个值后即关闭。而另一方面，observable 可以流式传输一系列值。

#### 我们在 Angular 中哪里会用到 Observable？

以下是在 Angular 中 observable 的两个常见用例。

- `远程服务 API`。当 Angular 应用程序向远程服务器发出 HTTP 调用时，API 可能需要很长时间才能响应结果。我们可以创建并返回一个 observable。调用函数通过一个回调函数进行订阅。当结果可用时，回调就会被调用。

- `用户提示和对话框`。Angular 组件向用户提示数据、打开模态对话框、创建警告等；用户通过输入或选择来响应。父组件会订阅一个 observable。父组件不会停止并冻结屏幕或浏览器。应用程序会继续流畅运行，直到用户返回响应。

### 创建 Observable

导入并使用 `Observable` 构造函数来创建 observable。在清单 7-7 中，我们从 `rxjs` 模块导入了 `Observable`。

```
1.  import { Observable } from 'rxjs';
2.  observableSample(input): Observable{
3.    return new Observable((observer) => {
4.      let values = ["value1", "value2", "value3", "value4"];
5.      if(input){
6.        values.map( value => observer.next(value));
7.      }else{
8.        observer.error("error");
9.      }
10.     observer.complete();
11.    });
12.  }
```

清单 7-7

创建 `Observable`

## Angular 服务

服务是 Angular 应用中可重用的代码单元。其功能可以是一个值、一个函数或一个类。服务与组件及其他指令相分离，它们没有用户界面或视图。代码在后台运行，但仍在浏览器中。

让我们回顾一下 Angular 中服务的一些使用场景。

- 考虑一个类，它抽象了从组件获取超级英雄数据的逻辑。该逻辑可在整个应用中重复使用，因此它很可能是一个服务。
- 一个聚合和转换数据对象的函数也可以成为服务。我们可能从多个来源接收要显示在组件中的数据。服务可以将这些数据拼接在一起，并提供一种结构，使组件能够立即（借助数据绑定功能）将其显示在屏幕上。

我们可以构建服务来封装横切关注点，例如日志记录、审计等。这样就能在整个应用中重用该功能。

### 创建服务

要使用 Angular CLI 创建服务，请运行清单 7-9 中所示的命令。

```
ng g service data-services/superhero-data
```

清单 7-9 使用 Angular CLI 创建服务

### 注意

Angular CLI 命令的第一个参数 `g` 代表生成。你也可以用 `ng generate service my-service-name` 命令替代。

该命令会在 `data-services` 文件夹下创建一个服务文件。在超级英雄代码示例中，`data-services` 不是一个模块，它只是一个用于存放新创建服务的文件夹。如果存在同名模块，则该服务会被添加到那个模块中。

## Angular 中的依赖注入

Angular 的一个显著特性是依赖注入。Angular 会创建并维护类和类型的实例。这一过程决定了实例的可重用性。

什么是依赖？组件使用服务来实现可重复使用的功能。如前所述，超级英雄列表组件可以使用超级英雄数据服务来获取超级英雄对象列表。这里，服务就是组件的一个依赖。

Angular 将装饰器中定义的元数据作为依赖注入的指令。Angular 结合 TypeScript，在模块、组件、服务等几乎所有地方都使用了装饰器。

### 服务的提供者

Angular 框架会创建注入器。这些注入器通常是应用级别的。注入器负责创建和维护实例。提供者是另一个对象，它指导注入器如何创建和获取待重用的服务实例。

元数据为我们提供了在以下任意级别“提供”服务的选项。同样，它会在该级别创建实例。

- **根级**：对于在根级提供的服务，其实例只创建一次，并在整个应用中重复使用。
- **模块级**：服务实例在模块内重复使用。
- **组件级**：服务实例是特定于组件的。Angular 会为每个组件创建相应数量的服务实例。

在图 7-2 中，`Service-1` 实例在整个应用中重复使用，无需重新实例化。`Service-2` 实例在 `模块 A` 的 `组件-1` 和 `组件-2` 中重复使用。`Service-3` 实例特定于 `组件-3`。

![../images/475625_1_En_7_Chapter/475625_1_En_7_Fig2_HTML.jpg](img/475625_1_En_7_Fig2_HTML.jpg)

图 7-2：在不同级别提供的服务

默认情况下，清单 7-10 中的 Angular CLI 命令会在根级创建并提供服务。请参考清单 7-10 中新增的服务，我们在其中添加了一个返回超级英雄对象列表的 `getSuperheroes()` 函数。

### 说明

`getSuperheroes()` 返回一个在此函数中硬编码的英雄列表。这是为了简化代码示例。在实际应用中，可能会调用 HTTP 服务和服务器端 API 来返回英雄列表。你将在第 16 章学习如何实现这一点。

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class SuperheroDataService {
  constructor() { }

  getSuperheroes(): Array {
    return [
      {
        // Superhero objects go here.
        // removed code for brevity
      },
      { }, {
      }
    ];
  }
}
```

清单 7-10 Angular CLI 创建的服务

装饰器 `@Injectable` 在第 1 行从 `@angular/core` 导入，并用于类上方。这将该类标记为在根级别提供的服务。整个应用程序中会复用一个实例。如果未使用该服务，它还会使注入器不会不必要地创建实例。

如图 7-3 所示，让我们在不同层级提供该服务。要在模块级别注入服务，请考虑删除 `providedIn: 'root'`，并在 `@NgModule()` 装饰器中的 Superheroes Material Design 模块中进行此操作。参考清单 7-11 并注意第 10 行的 `providers` 数组。通过此更改，该服务在模块级别可用。

```typescript
import { SuperheroDataService } from '../data-services/superhero-data.service';

@NgModule({
  declarations: [
    // Removed code for brevity
  ],
  imports: [
  ],
  exports: [
  ],
  providers:[
    SuperheroDataService,
  ],
  entryComponents: [
    // removed code for brevity
  ]
})
export class SuperheroesMaterialDesignModule { }
```

清单 7-11 在模块级别提供

我们可以在组件级别注入该服务。考虑将其包含在组件的 `@Component` 装饰器中（参见清单 7-11 的第 7 行）。

无论服务在哪个层级提供，都需要将其注入到组件或另一个服务中。在清单 7-12 中，它被注入到构造函数中，以便组件可以使用引用。此时，该服务已成为组件的一个依赖项。

我们在第 14 行通过调用 `getSuperheroes()` 函数来使用服务引用。

```typescript
import { Component, OnInit, ViewChild } from '@angular/core';
import { SuperheroDataService } from 'src/app/data-services/superhero-data.service';

@Component({
  selector: 'app-superhero-new-list',
  templateUrl: './superhero-new-list.component.html',
```

#### 区分在模块级别与组件级别“提供”服务的示例

让我们通过一个示例来更好地理解这种区别：创建一个 TypeScript 计数器类，用于维护组件或页面的点击计数。这是一个简单的类，包含一个用于维护计数器的类字段。我们可以随时递增该值（参见列表 7-15）。

```typescript
import { Injectable } from '@angular/core';

@Injectable()
export default class HitCounter {
  private _counter: number;

  constructor() {
    this._counter = 0;
  }

  // 这是一个类的 getter。请注意没有 setter，这意味着该类控制着私有变量 _counter 的更改。
  // 我们无法从类外部设置计数器的值。
  get counter(): number {
    return this._counter;
  }

  incrementCounter() {
    this._counter += 1;
  }
}
```

*列表 7-15 – 一个计数器的实现*

我们将从在模块级别提供计数器服务开始。在模块级别会创建该类的一个实例。该模块中的所有组件将共享同一个计数器值（参见列表 7-16）。

```typescript
import HitCounter from './utilities/hit-counter';

@NgModule({
  /* 为简洁起见，移除了不相关的代码块 */
  exports: [],
  providers: [HitCounter]
})
export class SuperheroesMaterialDesignModule { }
```

*列表 7-16 – 在模块级别提供的点击计数器*

我们将在`SuperheroProfileComponent`组件中使用`HitCounter`组件（参见列表 7-17）。我们在构造函数中注入了`HitCounter`。

```typescript
import HitCounter from "../utilities/hit-counter.service";

@Component({
  selector: 'app-superhero-profile',
  templateUrl: './superhero-profile.component.html',
  styleUrls: ['./superhero-profile.component.css'],
})
export class SuperheroProfileComponent implements OnInit {
  constructor(public hitCounter: HitCounter) {
  }
}
```

*列表 7-17 – 注入到组件中的计数器*

我们在模板中显示计数器的值（参见列表 7-18）。双花括号语法是插值数据绑定。它显示组件中变量的值。同时请注意按钮上的`(click)="incrementCounter()"`。它会调用 TypeScript 类组件中的`incrementCounter`函数。

```html
Superhero profile.
<button (click)="incrementCounter()">Increment Counter</button>
You have visited {{hitCounter.counter}} times.
```

*列表 7-18 – 包含计数器值的模板*

当用户点击`Increment Counter`按钮时，会调用列表 7-19 中所示的函数。该函数在组件类中定义。它进而调用`HitCounter`服务类实例上的函数，该函数会递增私有变量。

```typescript
incrementCounter() {
  this.hitCounter.incrementCounter();
}
```

*列表 7-19 – 点击按钮时递增计数器*

让我们在页面上创建两个`SuperheroProfile`组件的实例。当用户单击其中一个组件中的按钮时，它也会更新第二个组件的值。请记住，点击计数器是在模块级别提供的。两个组件共享同一个实例（参见图 7-4）。

![../images/475625_1_En_7_Chapter/475625_1_En_7_Fig4_HTML.jpg](img/475625_1_En_7_Fig4_HTML.jpg)

*图 7-4 – 无论在哪里点击 Increment Counter 按钮（组件的第一个或第二个实例），两个值都会被递增*

在组件级别提供 TypeScript 类（参见列表 7-20）。进行此更改后，每个组件级别都会维护一个`HitCounter`实例。

```typescript
@Component({
  selector: 'app-superhero-profile',
  templateUrl: './superhero-profile.component.html',
  styleUrls: ['./superhero-profile.component.css'],
  providers: [HitCounter]
})
export class SuperheroProfileComponent {
}
```

*列表 7-20 – 在组件级别提供*

图 7-5 展示了组件行为的变化。组件的每个实例都维护着不同的计数器值。计数器值如图 7-5 所示。

![../images/475625_1_En_7_Chapter/475625_1_En_7_Fig5_HTML.jpg](img/475625_1_En_7_Fig5_HTML.jpg)

*图 7-5 – 在组件级别提供的 HitCounter*

注入的实例会被树中的所有子组件使用。所有`SuperheroProfile`子组件的状态都会被维护。

## 结论

Angular 服务是 Angular 应用的基本构建块之一。Angular 服务有助于为 Angular 应用带来可复用性，并将复杂功能与应用的其余部分分离开。

Angular 服务广泛使用依赖注入，这是该框架中一个强大且高频使用的特性。该特性有助于抽象对象创建逻辑并大量复用服务实例。

本章介绍了异步编程结构，并描述了回调、Promises 和 Observables（借助 RxJS 库）。还解释了如何使用 Angular CLI 创建服务，以及在根级别、模块级别或组件级别提供服务的多种可能性。

本章使用异步、响应式的编程结构 observable 与服务结合，为组件获取超级英雄数据。

## 练习

为恐龙数据创建一个新的数据服务。使用 Angular CLI 创建该服务。更新显示恐龙数据的组件；通过注入的方式使用新创建的服务。在模块级别提供此服务。

确保恐龙数据通过 promise 或 observable 异步返回。

使用 Angular CLI 创建一个日志记录器服务，该服务将给定的对象信息记录到控制台。在根级别提供此服务。

# 8. Material Design：用户输入

应用程序的一个重要方面是接受用户输入。用户通过文本字段、单选或多选下拉列表、单选按钮、日期控件等控件输入数据。Angular Material 库提供了许多此类现成的组件，这些组件符合 Material Design 准则。

本章解释如何使用输入字段来接受用户输入。我们从输入元素的设计方面开始。我们讨论使用符合 Material Design 准则的文本字段和文本区域控件。接下来，我们介绍使用 Material Design 下拉列表，包括单选和多选。最后，我们讨论 chips，这是一种用于多选下拉列表的 Material Design 组件，可以动态添加值。

## Material 输入元素

Material Design 美学定义了文本字段、文本区域、下拉列表等输入元素，其特性如图 8-1 所示。文本字段就是一个例子。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig1_HTML.jpg](img/475625_1_En_8_Fig1_HTML.jpg)

*图 8-1 – 示例 Material Design 输入元素*

请注意，文本字段带有下划线。该控件的行为是，当用户将光标聚焦到文本字段时，下划线会得到强调。浮动标签显示文本字段的标题。当用户将光标聚焦到文本字段时，它会移开。占位符文本会显示在其位置，直到用户向文本字段键入值。

## Material Design 表单字段

Angular Material 库提供了 `mat-form-field` 组件，该组件通常用于包裹以下控件。

- 文本字段
- 文本区域
- 下拉列表
- Chip 输入（用于为输入字段选择多个项目）

在这些控件上，`mat-form-field` 封装了外观、浮动标签、提示文本和占位符。

### 注意事项

Angular Material 库中开箱即用的组件和指令均以 `mat` 作为前缀。我们可以通过这种命名约定轻松识别 Material 组件。

要使用 `mat-form-field`，需从 `@angular` 单体仓库的 `material/form-field` 路径导入 `MatFormFieldModule`。在本书第 1 章创建的代码示例中，我们为 Material Design 组件创建了一个单独的模块。该 TypeScript 类模块被命名为 `SuperheroesMaterialDesignModule`（位于 `src/app/superheroes-material-design/superheroes-material-design.module.ts` 路径下）。代码清单 8-1 展示了导入模块的代码。

```typescript
import { NgModule } from '@angular/core';

import { MatFormFieldModule } from '@angular/material/form-field'

// 为简洁起见，移除部分代码

@NgModule({

declarations: [

// 为简洁起见，移除部分代码

],

imports: [

BrowserAnimationsModule,

MatFormFieldModule

],

exports: [

CreateSuperheroComponent

],

// 为简洁起见，移除部分代码

})

export class SuperheroesMaterialDesignModule { }
```

代码清单 8-1

使用 `mat-form-field` 组件的导入模块

请注意 `exports` 数组中的 `createSuperheroComponent`。我们在主模块（名为 `AppModule`）中使用了这个新生成的组件，因此需要将其导出。

要使用该组件，请将其添加到 `AppComponent` 模板文件中。这是临时措施。最终，我们将能够在应用程序的不同 URL 上使用多个组件。详见代码清单 8-2。

```html
--- app.component.html ---
```

代码清单 8-2

在主模块中使用创建超级英雄组件

### 外观

`Appearance` 是一个输入属性。该组件提供以下选项（另请参见图 8-2）。

*   `legacy`
*   `standard`
*   `fill`
*   `outline`

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig2_HTML.jpg](img/475625_1_En_8_Fig2_HTML.jpg)

图 8-2  
不同外观的文本字段

代码清单 8-3 展示了 `mat-form-field` 中的 `appearance` 输入属性。

```html
代码清单 8-3

带有 appearance 属性的 mat-form-field
```

### `mat-form-field` 内的文本字段

您已经在图 8-1 和图 8-2 中看到了包含文本字段的 `mat-form-field` 的外观、感觉和行为。让我们来回顾如何创建一个 Material Design 文本字段。

Angular 提供了开箱即用的 `matInput` 指令。该指令用于 `<input />` 元素（文本字段）。所有 Angular Material 组件和指令都以 `mat` 为前缀。

要使用该指令，您需要导入该指令所在的模块。代码清单 8-4 从 `@angular/material` 的单体仓库中导入了 `MatInputModule`。它扩展了我们在代码清单 8-3 中看到的内容。

```typescript
import { NgModule } from '@angular/core';

import { MatFormFieldModule } from '@angular/material/form-field'

import { MatInputModule } from '@angular/material/input';

// 为简洁起见，移除部分代码

@NgModule({

declarations: [

// 为简洁起见，移除部分代码

],

imports: [

MatInputModule,

MatFormFieldModule,

// 为简洁起见，移除部分代码

],// 为简洁起见，移除部分代码

})

export class SuperheroesMaterialDesignModule { }
```

代码清单 8-4

导入 `MatInputModule`

### 超级英雄代码示例

在我们开始使用指令和其他组件之前，考虑增强超级英雄代码示例。由于本章我们处理用户输入，让我们创建一个接受超级英雄数据作为输入的组件。我们将其命名为 `create-superhero` 组件。使用代码清单 8-5 中的命令来创建此组件。

```bash
ng g c superheroes-material-design/create-superhero
```

代码清单 8-5

生成 `create-superhero` 组件

## 使用 Angular CLI 生成组件

这里我们使用 Angular CLI 来生成一个新组件，因此使用了 `ng` 命令。使用 `g` 标志来生成它。`c` 标志指的是组件。该组件位于 `superheroes-material-design` 模块和文件夹下，因此 `create-superhero` 组件名称前加了前缀 `superheroes-material-design/`。

代码清单 8-5 中的 Angular CLI 命令是简写形式。为了清晰起见，如果您更倾向于使用完整命令，请参考以下内容：

```
ng generate component superheroes-material-design/create-superhero
```

该命令会创建一个新组件，其文件如图 8-3 所示。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig3_HTML.jpg](img/475625_1_En_8_Fig3_HTML.jpg)

图 8-3 Angular CLI 生成的 `create-superhero` 组件

现在我们已经为*超级英雄输入表单*创建了一个新组件，并且指令已可供使用，接下来编辑 `create-superhero.component.html` 模板文件。在 `<input />` 元素中添加 `matInput` 指令。请记住，`mat-form-field` 包裹着输入元素和表单字段。将输入元素作为 `mat-form-field` 组件的一部分（参见代码清单 8-6 和图 8-4）。这赋予了 Material Design 的外观和感觉，并添加了一条下划线，在聚焦（键盘光标）时会被强调。占位符文本会一直显示，直到用户开始输入。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig4_HTML.jpg](img/475625_1_En_8_Fig4_HTML.jpg)

图 8-4 Material 文本字段

```
代码清单 8-6
使用 matInput 创建 Material 文本字段
```

## 浮动标签

在 `mat-form-field` 内部，使用 `mat-label` 添加标题或浮动标签。它是 `MatFormFieldModule` 的一部分，该模块已被导入。默认情况下，浮动标签显示在文本字段内，当用户聚焦键盘光标以输入文本时，它会移开（参见代码清单 8-7 和图 8-5）。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig5_HTML.jpg](img/475625_1_En_8_Fig5_HTML.jpg)

图 8-5 带有浮动标签的 Material 文本字段

```
超级英雄名称
代码清单 8-7
带有浮动标签的 Material 文本字段
```

请注意 `floatLabel` 输入属性。在代码清单 8-7 中，它的默认值为 `float`。您可以将其更改为以下之一。

*   `always`：始终浮动在文本字段上方，即使键盘光标未聚焦在文本字段上。
*   `none`：从不浮动。它只能与 `mat-form-field` 中的 `appearance` 值为 `legacy` 时一起使用。
*   `float`：默认值。当键盘光标聚焦在文本字段上时，它会浮动到顶部。

当 `mat-form-field` 组件中的 `appearance` 值为 `legacy` 时，输入元素（文本字段）中的占位符文本会替代浮动标签。此行为不适用于其他外观，即 `standard`、`fill` 和 `outline`。后者需要一个明确的 `mat-label` 组件来用作浮动标签。

## 必填字段

在输入元素中使用 `required` 属性来标记必填输入字段。它会在浮动标签上添加一个星号（参见代码清单 8-8 和图 8-6）。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig6_HTML.jpg](img/475625_1_En_8_Fig6_HTML.jpg)

图 8-6 必填字段为浮动标签添加星号

```
超级英雄名称
输入名称
代码清单 8-8
必填输入字段
```

如果您不希望显示必填字段指示器（星号），可以在 `mat-form-field` 中使用 `hideRequiredMarker` 输入属性（参见代码清单 8-9）。该表单字段仍然是必填字段。如果有自定义实现来高亮显示必填字段，您可以隐藏星号。

```
代码清单 8-9
隐藏星号，指示必填字段
```

## 提示文本

使用 `mat-hint` 组件来提供提示文本。它是 `MatFormFieldModule` 的一部分，该模块已被导入。该组件有两个输入属性：

*   **`align`**：使用 `"end"` 值将提示文本右对齐。默认值为 `start`。
*   **`id`**：提示文本的唯一 ID。

### 注意

你也可以选择在 `mat-form-field` 中使用 `hintLabel` 输入属性，而不是使用单独的 `mat-label` 组件；但是，使用此输入属性无法将标签定位在起始或结束位置。

清单 8-10 是一个文本字段的完整代码片段。图 8-7 显示了提示文本和浮动标签。

```
超级英雄姓名
输入姓名
清单 8-10
带有浮动标签和提示文本的输入文本字段
```

### 注意

你可以使用 `matPrefix` 和 `matSuffix` 指令来显示前缀和后缀。对于货币值，美元符号可以作为文本字段的前缀。

## 使用 `matInput` 的输入类型

你已经看到将 `matInput` 指令与 `<input type="text" />` 一起使用。以下是指令支持的其他类型：

*   日期和时间相关类型
    *   `date`
    *   `datetime-local`
    *   `month`
    *   `time`
    *   `week`
*   用户数据类型
    *   `password`
    *   `email`
    *   `tel`
    *   `url`
*   其他常用类型
    *   `number`
    *   `search`
    *   `color`

以下输入类型不受支持：

*   `checkbox`
*   `file`
*   `hidden`
*   `image`
*   `radio`
*   `range`
*   `reset`
*   `submit`

### 注意

尽管 `matInput` 指令不支持复选框，但作为 Angular Material 组件的 `mat-checkbox` 提供了此功能，并具有 Material Design 的外观和行为。你需要导入 `MatCheckboxModule` 才能使用此组件。

## `mat-form-field` 中的文本区域

你可以将文本区域与 `mat-form-field` 和 `matInput` 指令一起使用。在清单 8-11 中，对超级英雄能力的解释需要多行文本字段。你可以为此使用 `textarea`。

```
能力
解释超级英雄能力
清单 8-11
使用 mat-form-field 和 matInput 的文本区域
```

图 8-7 显示了结果。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig7_HTML.jpg](img/475625_1_En_8_Fig7_HTML.jpg)
图 8-7：使用 `matInput` 的文本区域

### 自动调整文本区域大小

你可以在文本区域中输入多行文本。要配置行数，请在 `<textarea />` 元素中使用 `rows` 属性。例如，如果我们将行数的值设为 5，则当用户输入第六行文本时，`textarea` 会添加一个滚动条。

当用户输入时，文本区域能够随之增大或缩小，这非常有用。使用 `cdkTextareaAutosize` 指令可以根据文本内容添加或删除行。但是，如果文本区域一开始非常小然后无限增长，可能会带来不便。你可以设置最小和最大行数。为此，分别使用 `cdkAutosizeMinRows` 和 `cdkAutosizeMaxRows`。清单 8-12 中的文本区域从四行开始，最大高度增长到十行。它在第十一行时添加滚动条。

```
能力
解释超级英雄能力
清单 8-12
使用 cdkTextareaAutosize 的文本区域
```

在图 8-8 中，文本区域从四行的高度开始，即使文本只占用了其中的两行。它会增长到十行而没有滚动条。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig8_HTML.jpg](img/475625_1_En_8_Fig8_HTML.jpg)
图 8-8：最小高度为四行、最大高度为十行的文本区域

## Material 下拉菜单

用于数据输入的表单控件通常从下拉菜单中选择一个值。Angular Material 库提供了 `mat-select` 和 `mat-option` 组件，它们遵循 Material Design 的外观和风格。这些组件被包裹在 `mat-form-field` 中（与文本字段相同）。

首先，导入 `MatSelectModule`，它使 `mat-select` 和 `mat-option` 组件在应用程序中可用（参见清单 8-13）。

```typescript
import { MatSelectModule } from '@angular/material/select';

@NgModule({
  // 为简洁起见，省略了代码
  imports: [
    BrowserAnimationsModule,
    MatSelectModule,
    MatInputModule,
    MatFormFieldModule
  ],
})
export class SuperheroesMaterialDesignModule { }
```

清单 8-13：导入 Material Design 选择组件的模块

在清单 8-14 中，`mat-select` 组件封装了所有可用的选项。`mat-option` 组件被重复使用以显示每个组件。

```html
<mat-select placeholder="国家">
  <mat-option>无</mat-option>
  <mat-option>印度</mat-option>
  <mat-option>美国</mat-option>
  <mat-option>外太空</mat-option>
</mat-select>
```

清单 8-14：使用 `mat-select` 和 `mat-option`

结果如图 8-9 所示。请注意，`mat-form-field` 的外观设置为 `outline`。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig9_HTML.jpg](img/475625_1_En_8_Fig9_HTML.jpg)
图 8-9：Material Design 下拉菜单

请注意下拉菜单的 Material Design 外观、感觉和行为。默认情况下，`"国家"` 的 `mat-label` 值显示在下拉菜单中。当用户选择一个值时，它会上移成为一个浮动标签。

在 `mat-select` 和 `mat-option` 组件中使用 `value` 字段：

*   在 `mat-option` 组件中，它唯一标识一个选项或一个值。通常，你使用一个 ID 来表示该选项（参见清单 8-15）。
*   在 `mat-select` 中，注意与组件类中变量的双向数据绑定。

```html
<mat-form-field>
  <mat-select placeholder="国家" [(value)]="selectedCountry">
    <mat-option>无</mat-option>
    <mat-option value="in">印度</mat-option>
    <mat-option value="us">美国</mat-option>
    <mat-option value="os">外太空</mat-option>
  </mat-select>
</mat-form-field>
<p>超级英雄来自 "{{selectedCountry}}"</p>
```

清单 8-15：在选择框中使用 `value` 属性

请注意，为了演示目的，显示了 `strong` 元素中的标签（参见第 12 行）。一旦用户在菜单中选择了一个选项，所选值会立即显示在标签上。`mat-select` 上的 `value` 属性作用类似于 `ng-model`，如数据绑定所示（参见图 8-10）。`"os"` 标签是 `mat-option` 中的值（参见第 9 行）。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig10_HTML.jpg](img/475625_1_En_8_Fig10_HTML.jpg)
图 8-10：使用 `value` 字段的双向数据绑定

### 注意

`无` 这个 `mat-option` 没有设置 `value`。在用户选择了一个值之后，如果需要重置国家，可以使用一个没有值的选项。这很有用，因为用户无法删除已选中的值（不像文本字段）。我们可以显示一个或多个禁用的选项。在 `mat-option` 中添加 `disabled` 属性即可。

### 对选项进行分类

当可供选择的选项太多时，对选项进行分组会非常有用。使用 `mat-optgroup` 组件对选项进行分组。使用 `mat-optgroup` 中的 `label` 属性为组添加标签。

请看清单 8-16 中的第 7 行和第 11 行。注意组件中指定的类别标题。图 8-11 显示了结果。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig11_HTML.jpg](img/475625_1_En_8_Fig11_HTML.jpg)
图 8-11：分类后的选项

```html
<mat-form-field>
  <mat-select placeholder="国家">
    <mat-option>无</mat-option>
    <mat-optgroup label="地球">
      <mat-option>印度</mat-option>
      <mat-option>美国</mat-option>
    </mat-optgroup>
    <mat-optgroup label="其他">
      <mat-option>阿斯加德</mat-option>
    </mat-optgroup>
  </mat-select>
</mat-form-field>
```

清单 8-16：分组选项

### 多选

默认情况下，下拉菜单用于为字段选择单个选项。您也可以将其用于多选。当下拉菜单展开时，组件会使用复选框来指示已选中的选项（见图 8-12）。当折叠时，它会显示所有已选中的选项。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig12_HTML.jpg](img/475625_1_En_8_Fig12_HTML.jpg)

**图 8-12** 多选下拉菜单

要使用多选功能，请在 `mat-select` 元素上添加 `multiple` 属性（参见代码清单 8-17 的第 5 行）。

```html
<mat-form-field>
  <mat-select placeholder="Special Powers" multiple>
    <mat-option>None</mat-option>
    <mat-option>fly</mat-option>
    <mat-option>wield hammer</mat-option>
    <mat-option>grow powerful</mat-option>
  </mat-select>
</mat-form-field>
<p>My superhero can "{{powers}}"</p>
```

**代码清单 8-17** 启用了多选的 `mat-select`

图 8-13 显示了结果。值绑定会以逗号分隔的字符串形式捕获多个选中的值。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig13_HTML.jpg](img/475625_1_En_8_Fig13_HTML.jpg)

**图 8-13** 选中了多个选项的值字段

## Material Design：Chips

`Chips` 是一种用于从列表中选择一个或多个项目的界面。其用法类似于多选下拉菜单。`chips` 组件允许输入新值，但已选项的呈现方式不同。在图 8-14 中，叉号按钮可以轻松移除已选中的项目。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig14_HTML.jpg](img/475625_1_En_8_Fig14_HTML.jpg)

**图 8-14** Material Design：Chips

`chips` 的值位于文本字段中，可以在其中输入新值。

与任何其他 Angular Material 库组件一样，要使用 `chips`，您需要导入所需的模块。在代码清单 8-18 中，我们需要导入 `MatChipsModule` 和 `MatIconModule` 才能在应用程序中使用 `chips`。

```typescript
import { MatChipsModule } from '@angular/material/chips';
import { MatIconModule } from '@angular/material/icon';

@NgModule({
  // Removed code for brevity
  imports: [
    MatChipsModule,
    MatIconModule
  ],
})
export class SuperheroesMaterialDesignModule { }
```

**代码清单 8-18** 导入 Chips 模块

`Chips` 被包裹在 `mat-form-field` 中，这与 `input` 元素的 `matInput` 指令和 `mat-select` 组件类似。`Chips` 是一个项目列表，因此它们被包裹在 `mat-chip-list` 指令中。每个 `chip` 项目由 `mat-chip` 元素渲染（参见代码清单 8-19）。

```html
<mat-form-field>
  <mat-chip-list #chipList>
    <mat-chip *ngFor="let food of availableFoods" [selectable]="true"
             [removable]="true" (removed)="remove(food)">
      {{food.name}}
      <mat-icon matChipRemove>cancel</mat-icon>
    </mat-chip>
    <input placeholder="New food..."
           [matChipInputFor]="chipList"
           [matChipInputSeparatorKeyCodes]="separatorKeyCodes"
           [matChipInputAddOnBlur]="addOnBlur"
           (matChipInputTokenEnd)="add($event)">
  </mat-chip-list>
</mat-form-field>
```

清单 8-19：使用 `chips` 组件

# 9. Angular：构建表单

传统上，表单是 Web 应用程序的一个重要方面。数据通过表单输入，经过验证后保存在后端。Angular 在处理表单和用户数据方面有一套成熟的方法。该框架提供了两种创建表单的选择。

- **模板驱动表单**：简单且易于构建
- **响应式表单**：模型驱动，适用于创建复杂表单。

## 模板驱动表单

模板驱动表单可以处理许多处理用户数据的典型用例。它们易于构建，是异步的，并且数据是可变的（对表单的更改会更新模型对象或 TypeScript 类字段）。

### 注意

可变的 JavaScript 对象允许您在创建后更新其值。使用不允许对象值发生变化的不可变对象是一种好习惯。为了提高可靠性，尤其是在比较对象时，建议使用不可变的 JavaScript 对象。它们会为每次更改创建一个新对象。

### 模板驱动表单入门

在 Superhero 应用程序中，`SuperheroesMaterialDesignModule` 的组件依赖于 Angular Material。为了实现模板驱动表单，我们使用在名为 `FormsModule` 的 Angular 模块中定义的指令和提供者。

首先，将 `FormsModule` 导入到 `SuperheroesMaterialDesignModule` 中。在代码清单 9-1 中，请注意第 1 行和第 5 行。

```
1. import { FormsModule } from '@angular/forms';
2. @NgModule({
3. // 为简洁起见，代码已省略
4. imports: [
```

## 结论

本章介绍了接受用户输入文本和值的基础知识，并解释了如何使用 Angular Material 库组件。本章首先介绍了 Material Design 输入字段的外观、感觉和行为，这部分内容包括浮动标签、提示文本、占位符文本等。

本章还介绍了 `mat-form-field`，它封装了文本字段、文本区域、下拉列表和纸片组件。讨论了如何使用带有 `matInput` 指令的文本框和文本区域来呈现 Material Design 的外观和风格。接着，详细介绍了如何使用 Material Design 下拉组件 `mat-select` 和 `mat-options` 构建输入字段，并描述了包括多选下拉列表在内的许多功能。

本章介绍了纸片和纸片列表，它们允许进行动态和自定义的多选，其值可即时创建。介绍了 `mat-chip` 和 `mat-chiplist` 组件，以及构建纸片所需的各种输入和输出属性及指令。

## 练习

构建一个“创建恐龙”表单。允许用户提供以下输入内容。

- 恐龙名称：构建一个标准外观的文本字段。
- 恐龙科：构建一个包含以下值的下拉列表。
  - 阿贝力龙科
  - 诺亚龙科
  - 巨齿龙科
- 时间跨度：构建一个文本字段，并附带“百万年前”的后缀。
- 恐龙描述：构建一个文本区域，最小行数为 6，最大行数为 20。
- 它们生活的大陆：使用一个接受用户动态值的纸片列表。

## 参考

- Angular Material 文档（[`https://material.angular.io/`](https://material.angular.io/)）

## 9. Cheeseburger

**代码清单 8-19** 基本的 Chip 列表

请注意`#favFood`。它是一个模板引用变量。详情将在后续章节中讨论。目前，您只需要知道`chip`列表是通过一个名为`favFood`的模板级变量来标识的。我们在`input`元素上使用了`matChipInputFor`指令，并将该变量映射到该元素。图 8-15 显示了结果。与图 8-14 中原始的`chips`相比，这个版本较为基础。

![../images/475625_1_En_8_Chapter/475625_1_En_8_Fig15_HTML.jpg](img/475625_1_En_8_Fig15_HTML.jpg)

**图 8-15** 基本的 chip 列表

### 向 Chip 列表添加项目

在代码清单 8-20 中，两个值（`Laddu`和`Cheeseburger`）被硬编码在了 HTML 模板中。在该示例中，它们是静态的，列表不会改变。请参见第 4 行到第 11 行之间的代码。

您也可以在 TypeScript 类组件中使用数组来存放动态列表（参见代码清单 8-20）。为简单起见，TypeScript 文件组件中的数组变量使用了硬编码的值。然而，在实际场景中，您可能会从远程服务检索这些值。

```
--- create-superhero.component.ts ---

1\. items: Array = ["Laddu", "Cheeseburger", "Pizza" ];

--- create-superhero.component.html ---

1\.     

2\.       Likes to eat

3\.       

4\.         

5\.           {{item}}

6\.         

7\.       

8\.       

12\.      

```

**代码清单 8-20** 动态 Chip 列表

请注意组件 HTML 文件中的第 4 行。在`mat-chip`上使用`*ngFor`指令来遍历数组。数组中的每个值都会创建一个`mat-chip`元素。我们将在另一章中讨论`ngFor`指令。目前，您只需要理解它是 HTML 模板中的一个`for`循环。

如前所述，`chip`列表允许您向列表中添加自定义的动态值。用户可以在文本字段中输入一个新值，该值将被添加到`chip`列表中。为此，请向文本字段添加一个`matChipInputTokenEnd`事件处理器。请注意代码清单 8-20 中的第 10 行。当用户向列表添加新值时，会触发此事件。换句话说，当用户在文本字段中提交或按下`Enter`键时，会触发该事件。

使用`matChipInputTokenEnd`事件来捕获用户输入的新值。通过将该值添加到`items`数组来创建一个新的`chip`（在前面的示例中，数组变量名为`items`）。代码清单 8-21 将用户添加的新项目推入数组对象中。

```
--- create-superhero.component.ts ---

addItem(event){

this.items.push(event.value);

}

```

**代码清单 8-21** 从`matChipInputTokenEnd`捕获事件值

另一个输入属性`matChipInputAddOnBlur`，除了按下`Enter`键之外，还会在失去焦点（`blur`）时触发`matChipInputTokenEnd`事件。

### 从 Chip 列表中移除项目

到目前为止，我们创建的`chips`还没有移除选项。请重新查看图 8-14 和图 8-15。前者带有移除图标，而图 8-15 中没有显示该图标。没有这个选项，用户就无法移除意外选中的项目。

让我们为`chips`添加移除选项。要显示取消按钮，请为每个`chip`添加一个取消图标（参见代码清单 8-22）。请注意 HTML 模板文件中的第 4 行，它添加了取消图标。由于它被包裹在`mat-chip`组件中，因此取消按钮成为了`chip`的一部分。请记住，我们已经导入了`MatIconModule`。

```
--- create-superhero.component.ts ---

1\.  removeHandler(item: string){

2\.    this.items.splice(this.items.indexOf(item), 1);

3\.  }

--- create-superhero.component.html ---

1\.   

2\.      

3\.         {{item}}

4\.         cancel

5\.      

6\.   

```

**代码清单 8-22** 添加了取消用的`mat-icon`

在 HTML 模板中，`removed`事件处理器被添加到了`mat-chip`上（第 2 行）。我们用它来处理移除操作。它会触发`MatChipEvent`。然而，在此示例中，我们将选中的`chip`项目作为值传递。请注意 TypeScript 文件组件中的`removeHandler`代码。该文件中的第 2 行对`items`数组（用于显示`chip`列表的数组）执行了`splice`操作。换句话说，它从列表中移除了该项目。

通过添加这些代码，我们实现了预期的效果，如图 8-15 所示。

### 注意

我们可以将部分或全部`chips`标记为可移除。默认情况下，所有`chips`都是可移除的。我们可以在`mat-chip`中添加一个`removable`字段并将其值设置为`false`，以禁用移除`chip`的功能。

# 5. FormsModule

```typescript
// 为简洁起见，代码已省略
providers: []
})
export class SuperheroesMaterialDesignModule { }
```

**代码清单 9-1** 导入表单模块

## 构建表单的方法

在示例应用程序中，我们构建了一个组件（名为 `app-create-superhero`）来创建一个超级英雄。考虑创建一个代表创建超级英雄表单的模型对象。这是一个代表超级英雄表单的 TypeScript 对象。我们使用双向数据绑定和 `ngModel` 指令将模板文件中的每个控件与 TypeScript 模型对象绑定。图 9-1 可视化了代表该表单的模型对象。

![代表表单的模型](img/475625_1_En_9_Fig1_HTML.jpg)

**图 9-1** 代表表单的模型

要使用 Angular CLI 创建一个 TypeScript 类（将用作模型），请使用代码清单 9-2 中的命令。

```bash
ng g class superheroes-material-design/models/superhero
```

**代码清单 9-2** 创建用作模型的 TypeScript 类

在超级英雄类中，添加代表表单上控件的字段（参见图 9-1）。多选控件下拉列表（用于特殊能力）和纸片（用于最喜欢的食物）在模型中使用数组。在此表单中，其余字段是字符串。

将该类导入到 `CreateSuperheroComponent`（`app-create-superhero` 的 TypeScript 类）组件中。创建一个类字段并实例化它。在代码清单 9-3 中，请注意第 1 行和第 11 行。

```typescript
import { Superhero } from '../models/superhero';
// 为简洁起见，代码已省略
@Component({
  selector: 'app-create-superhero',
  templateUrl: './create-superhero.component.html',
  styleUrls: ['./create-superhero.component.css']
})
export class CreateSuperheroComponent implements OnInit {
  // 为简洁起见，代码已省略
  superhero: Superhero;
  constructor() {
    this.superhero = new Superhero();
  }
  ngOnInit() {
  }
}
```

**代码清单 9-3** 在组件中使用模型

接下来，增强模板。将超级英雄表单中的文本字段和下拉列表包裹在一个表单元素中。Angular 会自动为每个表单元素添加 `ngForm` 指令。该指令是我们之前导入的 `FormsModule` 的一部分。

代码清单 9-4 添加了一个模板引用变量 `#superheroForm`，我们稍后将使用它来引用该表单。

**代码清单 9-4** 将表单控件包裹在表单中

接下来，在模板中使用模型对象对文本字段和下拉列表进行双向数据绑定。

`ngModel` 是 `FormsModule` 中提供的一个指令（参见代码清单 9-4）。该模块已被导入，并可以在 `SuperheroesMaterialDesignModule` 中直接使用。请记住，`app-create-superhero` 组件是同一个模块的一部分。

代码清单 9-5（第 5 行）展示了在文本字段中使用 `ngModel` 进行双向数据绑定。我们以名称字段为例。名称字段位于 TypeScript 类组件中的 `superhero` 对象内。

```html
<mat-form-field>
  <mat-label>超级英雄名称</mat-label>
  <input matInput placeholder="输入名称" [(ngModel)]="superhero.name">
</mat-form-field>
```

**代码清单 9-5** 文本字段上的 `ngModel`

### 注意

文本字段还使用了 `matInput` 指令，这赋予了它 Material Design 的外观和风格。在代码清单 9-5 中，输入类型为“text”。只要输入类型受 `matInput` 支持，`ngModel` 就可以与之结合使用（有关 `matInput` 支持的输入类型列表，请参见第 6 章的“与 Matinput 的输入类型”部分）。

在使用模板驱动表单构建表单时，我们会对所有表单控件使用双向数据绑定。在下拉列表的 `mat-select` 元素中，我们可以使用 `value` 字段进行双向数据绑定。代码清单 9-6 的第 3 行是 `mat-select` 组件提供的一个属性。

```html
<mat-form-field>
  <mat-label>国家</mat-label>
  <mat-select [(value)]="superhero.country">
    <mat-option>无</mat-option>
    <mat-option value="India">印度</mat-option>
    <mat-option value="USA">美国</mat-option>
    <mat-option value="Asgard">阿斯加德</mat-option>
  </mat-select>
</mat-form-field>
```

**代码清单 9-6** 在 `mat-select` 组件上使用 `value` 字段进行双向数据绑定

### 注意

为保持一致性，你可以将 `[(ngModel)]` 与 `mat-select` 搭配使用。如果已导入 `FormsModule`，请使用 `ngModel`。当 `ngModel` 不可用时，该值非常有用。

为了演示双向数据绑定，我们将在模板中打印模型对象。出于调试目的，这只是临时操作；我们最终会将其删除。

要打印模型对象的字符串化版本，请在组件类中编写一个 getter 函数（参见代码清单 9-7）。

```typescript
get model() {
  return JSON.stringify(this.superhero);
}
```

**代码清单 9-7** 打印模型对象的 Getter 函数

在组件模板中使用此函数（参见代码清单 9-8）。

```html
{{model}}
```

**代码清单 9-8** 显示模型对象的字符串化版本

### 注意

或者，我们也可以在 HTML 模板中使用 `{{superhero | json}}`。它会打印出 `superhero` 的 JSON 对象。

图 9-2 展示了用户向表单字段输入值的过程。

![使用 ngModel 实现的双向数据绑定](img/475625_1_En_9_Fig2_HTML.jpg)

**图 9-2** 使用 `ngModel` 实现的双向数据绑定

请注意屏幕底部的字符串化模型对象。当用户实时输入数据时，文本会随之更新。假设我们点击取消按钮时重置模型对象，并清除所有文本字段。无需对 DOM 执行任何额外操作。

### 表单验证与错误

考虑模板驱动表单中的以下验证器。它们开箱即用，可与表单字段一起使用。它们确保表单以及用户输入数据的有效性和正确性。

#### 必填项

在 HTML 模板中，必填字段使用 `required` 属性进行标记（参见代码清单 9-8）。`name` 和 `specialPowers` 字段被标记为必填（参见第 6 行和第 28 行）。如果这些字段没有值，表单无效。

#### 电子邮件

添加 `email` 属性以验证提供的文本是否为电子邮件地址。让我们向模板添加电子邮件字段，并修改 `Superhero` 模型对象以反映此更改（参见代码清单 9-8 第 13 行）。如果没有以 `emailname@domainname.com` 格式提供的有效电子邮件地址，表单无效。

#### 最小长度

使用 `minlength` 属性强制表单字段中的文本具有最小长度。在示例中，`details` 字段强制要求最少四个字符。如果其中少于四个字符，表单无效（参见代码清单 9-8 第 20 行）。

#### 最大长度

使用 `maxlength` 属性强制表单字段中的文本具有最大长度。在示例中，考虑 `details` 字段，其最大长度为 100 个字符。如果文本长度超过此限制，表单无效。具有 `maxlength` 的控件不允许用户输入超过 100 个字符（参见代码清单 9-9 第 20 行）。

```html
<mat-form-field>
  <mat-label>超级英雄名称</mat-label>
  <input matInput placeholder="输入名称" [(ngModel)]="superhero.name" required>
</mat-form-field>

<mat-form-field>
  <mat-label>电子邮件</mat-label>
  <input matInput placeholder="如何联系这位超级英雄寻求帮助？" [(ngModel)]="superhero.email" email>
</mat-form-field>
```

### 在表单控件中使用状态字段

当我们在表单上使用 `ngModel` 时，它会跟踪表单字段的状态。表单字段可以是下拉列表、文本字段等。可能的状态如下。

- **已触摸/未触摸**：如果用户接触、访问或聚焦（键盘）在表单字段上，则为已触摸。默认情况下，所有表单字段都是未触摸的，Angular 会在它们上面应用 `ng-untouched` CSS 类。当用户聚焦表单字段时，该类会被替换为 `ng-touched` CSS 类。

- **脏/原始**：如果用户尝试更改表单字段的值，则处于脏状态。默认情况下，所有表单字段都是原始的。Angular 应用 `ng-pristine` CSS 类。当用户将焦点移至表单字段时，该类会被替换为 `ng-touched` CSS 类。

- **有效/无效**：正如你在上一节所见，可以对表单字段应用验证。当未发现验证错误时，表单字段有效。Angular 应用 `ng-valid` CSS 类；否则，表单可能无效。例如，当一个必填字段被触摸但没有值时，会应用 `ng-invalid` CSS 类。

Angular Material 的 `mat-form-field` 组件在处理表单时会添加一些行为。它会给无效的表单字段添加高亮颜色边框，这表明该字段存在问题。图 9-3 是一个包含无效电子邮件值的电子邮件字段。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig3_HTML.jpg](img/475625_1_En_9_Fig3_HTML.jpg)

*图 9-3* — 指示无效状态的 `mat-form-field`

在默认主题中，浮动标签、光标和边框被标记为红色。

在图 9-3 中，高亮边框表示表单字段存在问题，但未向用户显示友好的消息。代码清单 9-10 第 3 行使用了分配给 `ngModel` 的 `#email` 模板引用变量。现在，该引用变量代表表单字段的状态。

```
1\.         

2\.         电子邮件

3\.         

4\.         如何联系这位超级英雄寻求帮助？

5\.         
```

*代码清单 9-10* — 带有分配给 `ngModel` 的模板引用变量的输入元素

以下描述了表单字段中的状态。

- **valid**：当表单字段有效时为 `true`。用法 `email.valid` 结果为 `true`/`false`。

- **pristine**：当用户未尝试更改表单字段的值时为 `true`。用法 `email.pristine`。当字段不为脏时为 `true`。

- **touched**：当用户未将键盘焦点放在表单字段上时为 `true`。用法 `email.touched` 当用户聚焦于该字段时为 `true`。

代码清单 9-11 在用户触摸字段且状态无效时显示一条消息（注意第 2 行，其中是对 `email.valid` 的否定）。我们检查触摸状态，因为大多数表单字段在首次加载表单时都会以无效状态加载。它需要在用户准备提交表单时变为有效。

```
1\.  

2\.  

3\.    请输入有效的电子邮件地址。

4\.  
```

*代码清单 9-11* — 向用户显示友好的错误消息

结果如图 9-4 所示。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig4_HTML.jpg](img/475625_1_En_9_Fig4_HTML.jpg)

*图 9-4* — 带有友好错误消息的电子邮件字段

### 说明

在图 9-4 中，类上的初始字段不包含 `email`。请在 TypeScript 类组件中添加一个 `string` 类型的 `email` 字段。

#### 表单的状态

请注意清单 9-11 中的第一行。我们为整个表单元素创建了一个模板引用变量。上一节描述的所有状态标志在表单引用中也可用。上一节描述了表单字段中的状态字段，而不是表单本身。清单 9-12 打印了表单的状态字段。

```
Form Status, Valid- {{superheroForm.valid}}. Pristine- {{superheroForm.pristine}}. Touched- {{superheroForm.touched}}
```

*清单 9-12* — 打印表单状态

结果如图 9-5 所示。表单加载时状态为无效，因为大多数表单字段没有数据。由于没有编辑任何表单字段，表单处于原始状态。`touched` 状态为 false，因为键盘焦点从未进入任何表单字段。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig5_HTML.jpg](img/475625_1_En_9_Fig5_HTML.jpg)

*图 9-5* — 表单的默认状态

在图 9-5 和清单 9-12 中，我们打印状态用于演示目的。在实际场景中如何使用这些字段？在清单 9-13 中，如果表单有效，我们启用表单的提交按钮（注意取反）。这是验证的一部分，以确保良好的数据从表单进入数据库。

```
<button mat-raised-button> 取消 </button>

<button mat-stroked-button> 保存 </button>
```

*清单 9-13* — 在表单无效时禁用提交

图 9-6 显示了结果。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig6_HTML.jpg](img/475625_1_En_9_Fig6_HTML.jpg)

*图 9-6* — 在无效表单上禁用提交/保存

### 说明

清单 9-12 和清单 9-13 使用了各种 Angular Material 组件和指令，如 `mat-select`、`mat-button`/`mat-stroked-button`、`MatInput` 等。到目前为止，我们已经导入了 Angular 模块，如 `MatSelectModule`、`MatButtonModule`、`MatInputModule` 等。如果尚未完成，请将相应的模块导入到 `SuperheroesMaterialDesignModule` 中。

## 响应式表单

响应式表单是模型驱动的、不可变的且同步的。

*   **模型驱动**：组件中维护的一个数据对象，代表表单。
*   **不可变**：对表单的每次更改都会创建表单的新状态，并保持模型（在组件中）的完整性。
*   **响应式表单**：由于数据或表单状态是可预测的，并且可以通过组件轻松访问，因此易于进行单元测试。

### 响应式表单入门

在 Superhero 应用程序中，`SuperheroesMaterialDesignModule` 的组件依赖于 Angular Material。

要开始使用响应式表单，请将 `ReactiveFormsModule` 导入到 `SuperheroesMaterialDesignModule` 中（见清单 9-14 的第 1 行和第 7 行）。

```
1. import { ReactiveFormsModule } from '@angular/forms';

2. @NgModule({

3. declarations: [

4.   // 为简洁起见，省略了代码

5. ],

6. imports: [

7.     ReactiveFormsModule

8. ],

9. exports: [

10.   ],

11. providers:[HitCounter]

12. })

13. export class SuperheroesMaterialDesignModule { }
```

*清单 9-14* — 导入 `ReactiveFormsModule`

创建一个新组件来试验响应式表单。我们将构建相同的 `create-superhero` 组件作为响应式表单。为此，请运行清单 9-15 中所示的 Angular CLI 命令。

```
ng g component superheroes-material-design/create-superhero-reactive-form
```

*清单 9-15* — 使用 Angular CLI 创建一个组件来演示响应式表单

# 响应式表单是模型驱动的

响应式表单是模型驱动的，这是组件类的一部分。它绑定到组件模板。

## 使用 FormBuilder 创建表单控件

一个表单控件代表一个表单字段。表单控件的实例在 Angular 组件的 TypeScript 文件中创建。它可以代表一个表单字段，如文本字段、下拉框或单选按钮。

`FormBuilder` 是 `@angular/forms` Angular 单体仓库中的一个 Angular 服务。它简化了在 Angular 响应式表单中创建表单控件的过程。

响应式表单是模型驱动的。我们将在 TypeScript 类中创建一个模型。让我们通过添加 `name` 字段（超级英雄名称）来创建它。`name` 字段是 HTML 模板中的文本字段。它是模型中 `FormControl` 类的一个实例。

清单 9-16 导入并注入 `FormBuilder`。`FormBuilder` 实例创建一个代表超级英雄名称的表单控件。它通过一个名为 `control` 的辅助函数创建 `FormControl` 的实例。`control` 函数使用一个值初始化表单控件。在清单 9-16 中，我们用一个空字符串初始化它（见第 11 行）。

```typescript
import { Component, OnInit } from '@angular/core';

// 导入 FormBuilder 和 FormControl
import { FormBuilder, FormControl } from '@angular/forms';

@Component({
  selector: 'app-create-superhero-reactive-form',
  templateUrl: './create-superhero-reactive-form.component.html',
  styleUrls: ['./create-superhero-reactive-form.component.css']
})
export class CreateSuperheroReactiveFormComponent implements OnInit {
  // 使用 FormBuilder 创建 FormControl 的实例
  name: FormControl = this.fb.control("");

  // 注入 FormBuilder
  constructor(private fb: FormBuilder) { }

  ngOnInit() {

  }
}
```

清单 9-16 使用 `FormBuilder` 创建一个 `FormControl`

在 HTML 模板中，我们使用 `formControl` 指令来引用来自 TypeScript 类的模型对象（见清单 9-17 中的第 3 行）。

```html
<mat-form-field>
  超级英雄名称
  <input matInput formControl="name" placeholder="输入名称">
</mat-form-field>
```

清单 9-17 使用 `formControl` 指令引用模型（在 TypeScript 类中）

## 说明

使用 `FormBuilder` 不是强制性的。我们也可以直接使用 `new` 关键字创建 `FormControl` 实例。正如您将在接下来的章节中看到的，`FormBuilder` 提供了语法糖，简化了响应式表单的创建。清单 9-18 使用 `new` 关键字创建 `FormControl` 的实例。

```typescript
export class CreateSuperheroReactiveFormComponent implements OnInit {
  // 使用 FormBuilder 创建 FormControl 的实例
  name: FormControl = new FormControl("默认名为 Chhotta Bheem");

  // 注入 FormBuilder
  constructor(private fb: FormBuilder) { }

  ngOnInit() {

  }
}
```

清单 9-18 使用 `new` 关键字创建 `FormControl`

`FormControl` 的构造函数使用默认值“默认名为 Chhotta Bheem”进行初始化。结果显示在图 9-7 中。表单显示了默认值。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig7_HTML.jpg](img/475625_1_En_9_Fig7_HTML.jpg)

图 9-7 使用 `new` 关键字初始化的 `FormControl`

## 捕获表单控件的变更

表单是为用户输入数据或选择数值而构建的。用户会在表单控件中进行一系列变更。当用户输入数据时，这并非一次性活动。用户的交互是一连串的变更流。

Angular 应用使用可观察对象来流式传输变更。在此情况下，用户所做的变更由可观察对象进行流式传输。在 `FormControl` 实例中，通过 `valueChanges` 访问该可观察对象（参见代码清单 9-19）。

```typescript
ngOnInit() {
  this.name.valueChanges.subscribe( result => console.log(result));
}
```

代码清单 9-19 文本字段变更的可观察对象

代码清单 9-19 订阅了该可观察对象，并将结果值打印到控制台（参见图 9-8）。这只是一个演示可观察对象的示例。一个真实的示例可能会转换数据，并将其发送到服务器上的远程服务。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig8_HTML.jpg](img/475625_1_En_9_Fig8_HTML.jpg)

图 9-8 由可观察对象记录的结果

### 访问快照

前面的示例访问了一个可观察对象；然而，也可以访问单个值。在文本字段中使用变更处理器。表单控件提供了该值在某个时间点的快照。这与你之前示例中看到的流不同（参见代码清单 9-20 的第 5 行）。

```html
<mat-form-field>
  超级英雄姓名
  <input matInput (change)="changeHandler()" placeholder="输入姓名">
</mat-form-field>
```

代码清单 9-20 已附加变更处理器的表单字段模板

当文本字段发生变更时，会调用 `changeHandler` 函数。`FormControl` 字段的快照可在 `value` 字段中获得。代码示例将该快照记录到控制台。

```typescript
changeHandler(){
  console.log("记录某一时间点的快照, ", this.name.value);
}
```

代码清单 9-21 变更时调用的变更处理器函数

图 9-9 显示了结果。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig9_HTML.jpg](img/475625_1_En_9_Fig9_HTML.jpg)

图 9-9 记录到浏览器控制台的文本字段快照值

## 在 FormControl 上设置值

在前面的示例中，用户在表单控件中设置的值由 Angular TypeScript 代码组件读取。我们用一个默认值初始化了表单控件；但是，我们没有设置值。

设想一下，当服务端 API 返回一个值时，需要在表单控件上设置该值。为了模拟此场景，并且不因服务端 API 调用而让示例复杂化，我们使用 `setTimeout`。这仅用于示例。我们在规定的毫秒数之后，在表单控件上设置一个值。

要在表单控件上设置值，请使用 `setValue` API（参见代码清单 9-22）。

```typescript
ngOnInit() {
  setTimeout( () => this.name.setValue("超时设置的值"), 1000);
}
```

代码清单 9-22 在表单控件上设置值

## 使用 FormBuilder 创建表单组

在前面的示例中，只创建了一个 `FormControl` 实例（超级英雄姓名）。这种方法适用于表单控件数量较少的情况。随着表单规模变大，要表示一组控件，请使用 `FormGroup`。当使用表单组时，可以在表单级别执行 `reset` 之类的操作。无需从单独的变量读取表单上的值，可以直接从一个表单级对象上读取。

让我们继续使用创建超级英雄组件；对于完整的超级英雄表单，创建 `FormGroup`。使用 `FormBuilder` 实例的辅助函数 `group` 来创建表单组。我们提供一个包含键/值对的 JSON 对象来表示模型对象或包含创建超级英雄所需所有字段的表单。代码清单 9-23 创建了一个 `FormGroup` 实例，并将其赋值给一个类级字段——`superheroFormGroup`（参见第 3 行和第 7 至 14 行）。

```typescript
export class CreateSuperheroReactiveFormComponent implements OnInit {
  // 代表 FormGroup 的类变量。
  superheroFormGroup: FormGroup;
  // 注入 Form Builder
  constructor(private fb: FormBuilder) { }
  ngOnInit() {
    // 使用 FormBuilder 创建 FormGroup 对象。
    this.superheroFormGroup = this.fb.group({
      name: "",
      email: "",
      details: "",
      powers: "",
      country: ""
    });
  }
}
```

代码清单 9-23 使用 `FormBuilder` 创建 `FormGroup`

每个字段名称——`email`、`details` 等——都用一个空字符串初始化。我们可以指定默认值进行初始化。

在 HTML 模板中，将表单标识为一个表单组，并将其中的各个表单控件标识为子元素。代码清单 9-24 是表单的完整 HTML 模板。注意表单元素中高亮显示的 `formGroup` 指令（第 1 行）。每个表单控件在输入元素中通过 `formControlName` 属性标识（参见第 6、14、21、29 和 46 行）。

```html
<form [formGroup]="superheroFormGroup" (ngSubmit)="submitHandler()">
  <div>
    <label>超级英雄姓名</label>
    <input formControlName="name" placeholder="输入姓名">
  </div>
  <div>
    <label>邮箱</label>
    <input formControlName="email" placeholder="如何联系这位超级英雄寻求帮助？">
  </div>
  <div>
    <label>能力</label>
    <textarea formControlName="details" placeholder="解释超级英雄的能力"></textarea>
  </div>
  <div>
    <label>国家</label>
    <select formControlName="country">
      <option value="">无</option>
      <option value="India">印度</option>
      <option value="USA">美国</option>
      <option value="Asgard">阿斯加德</option>
    </select>
    <!-- 超级英雄来自 " {{country}} " -->
  </div>
  <div>
    <label>特殊能力</label>
    <select formControlName="powers">
      <option value="">无</option>
      <option value="flying">飞行</option>
      <option value="hammer">挥舞锤子</option>
      <option value="strong">变得强大</option>
    </select>
    <!-- 我的超级英雄可以 " {{powers}} " -->
  </div>
  <button type="button">取消</button>
  <button type="submit">保存</button>
</form>
```

代码清单 9-24 HTML 模板中的表单组和表单控件

请注意，`FormBuilder` 再次扮演了语法糖的角色，它简化了创建表单控件和表单组的过程。同样的代码也可以写成创建 `FormGroup` 的实例，该实例组合了使用 `new` 关键字实例化的多个 `FormControl` 对象（参见代码清单 9-25）。

```typescript
ngOnInit() {
  this.superheroFormGroup = new FormGroup({
    name: new FormControl(""),
    email: new FormControl(""),
    details: new FormControl(""),
    powers: new FormControl(""),
    country: new FormControl("")
  });
}
```

代码清单 9-25 使用 `new` 关键字实例化的 `FormControl` 对象集合创建 `FormGroup` 对象

### 将表单组值作为流读取

在读取表单组中的值之前，我们先创建一个代表表单的模型对象。以下是一个 `Superhero` 表单。该模型类引用了表单组中的每个控件。

```typescript
export class Superhero {
  name: string;
  email: string;
  details: string;
  country: string;
  specialPowers: Array<string> = [];
}
```

与表单控件类似，我们可以订阅表单组的变化。Angular 应用使用可观察对象（observable）来流式传输这些变化。这个可观察对象会流式传输用户所做的更改。在表单组中，你可以通过 `valueChanges` 访问该可观察对象。请参考以下示例中的第 11 到 16 行。

```typescript
ngOnInit() {
  // 创建 FormGroup 对象
  this.superheroFormGroup = this.fb.group({
    name: "",
    email: "",
    details: "",
    powers: "",
    country: "",
    favFood: ""
  });
  // 订阅表单组的变化
  this.superheroFormGroup
    .valueChanges
    .subscribe(item =>
      console.log("表单变化时的流数据：", item as Superhero));
}
```

上面的示例订阅了可观察对象，并将结果值打印到控制台。由于这是一个流，每次变化时都会在控制台上打印出一系列值。这只是一个演示可观察对象的示例。实际应用可能会对数据进行转换，并将其发送到服务器上的远程服务。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig10_HTML.jpg](img/475625_1_En_9_Fig10_HTML.jpg)

请注意，`subscribe` 方法中的成功处理函数会接收每一次变化。数据存储在名为 `item` 的变量中。接收到的表单组值实例会被类型转换为 `Superhero` 类。

### 将表单组值作为快照读取

与表单控件类似，表单组的值也可以作为快照读取。你可以使用表单上的 submit 事件。当用户点击提交时，它会提供表单以及所有控件值的快照。

请查看模板文件中添加表单提交处理程序的修改。

请参考处理函数的内容。它会打印出表单组的快照。该快照可通过 `value` 变量获取。与上一节相同，我们将快照类型转换为 `Superhero` 模型对象。

```typescript
submitHandler() {
  let superhero = this.superheroFormGroup.value as Superhero;
  console.log("Superhero 模型对象：", superhero);
}
```

结果如下所示。它会将表单组的快照打印到浏览器控制台。

![../images/475625_1_En_9_Chapter/475625_1_En_9_Fig11_HTML.jpg](img/475625_1_En_9_Fig11_HTML.jpg)

### 表单验证

考虑响应式表单中的验证器。它们可以直接使用，与表单字段配合使用。它们确保了表单及用户输入数据的有效性和正确性。

要在响应式表单中使用验证器，请从 `@angular/forms` 仓库中导入验证器。

```typescript
import { Validators } from '@angular/forms';
```

#### 必填（required）

在创建表单控件时，将必填字段标记为 `required`。`required` 验证器在验证器中立即可用。

你已经看到了两种创建表单控件的方法：使用 Form Builder 和 `new` 关键字。下面的示例使用了 `required` 验证器。

```
// 1. 如果使用 FormControl 构造函数，则将验证器作为第二个参数传入
name = new FormControl("", [Validators.required])

// 2. 使用 FormBuilder，将验证器作为数组中初始值后的后续对象提供
this.superheroFormGroup = this.fb.group({
  name: ["", Validators.required],
  // 表单组上的更多表单控件
});
```

在 `FormControl` 构造函数中，第二个参数是一个数组。如果表单控件中有多个验证规则，请将所有验证器都放在该数组中。

#### 电子邮件（email）

添加 email 验证器以确保提供的文本是电子邮件地址。将 email 验证器添加到 email 表单控件中。如果表单中没有符合 `emailname@domainname.com` 格式的有效电子邮件地址，则该表单无效。

```
// 1. 如果使用 FormControl 构造函数，则将 email 验证器作为第二个参数传入
this.superheroFormGroup = new FormGroup({
  name: new FormControl("", Validators.required),
  email: new FormControl("", [Validators.required, Validators.email]),
});

// 2. 使用 FormBuilder，将验证器作为数组中初始值后的后续对象提供
this.superheroFormGroup = this.fb.group({
  name: ["", Validators.required],
  email: ["", Validators.required, Validators.email],
});
```

示例中的 email 表单控件是必填项，并且会验证电子邮件格式。

> **注意：** 使用 `new` 关键字时，表单控件可以是表单组的一部分。验证器仍然适用。这与使用 Form Builder 的情况类似。表单控件可以作为组的一部分创建，也可以使用 `control` 函数创建。

#### 最小长度（minLength）

使用 `minLength` 验证器来确保用户在该字段中至少输入了指定的字符数。下面的示例展示了 `minLength` 应用于 `details` 表单字段的情况。

```
// 如果使用 FormControl 构造函数，则将 minlength 验证器作为第二个参数传入
details = new FormControl("", Validators.minLength(5))

// 2. 使用 FormBuilder，将验证器作为数组中初始值后的后续对象提供（参见下面的 details 字段）
this.superheroFormGroup = this.fb.group({
  name: ["", Validators.required],
  email: ["", Validators.required, Validators.email],
  details: ["", Validators.minLength(5)],
});
```

#### 最大长度（maxLength）

使用 `maxLength` 验证器来确保用户在该字段中最多输入指定的字符数。下面的示例展示了 `maxLength` 应用于 `details` 表单字段的情况。

```
// 1. 向 FormControl 构造函数传入验证器
this.superheroFormGroup = new FormGroup({
  name: new FormControl("", Validators.required),
  email: new FormControl("", [Validators.required, Validators.maxLength(100)]),
});

// 2. 使用 FormBuilder，将验证器作为数组中初始值后的后续对象提供（参见下面的 details 字段）
this.superheroFormGroup = this.fb.group({
  name: ["", Validators.required],
  email: ["", Validators.required, Validators.email],
  details: ["", Validators.minLength(5), Validators.maxLength(100)],
});
```