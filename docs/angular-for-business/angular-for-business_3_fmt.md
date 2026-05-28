# 用 Angular 组件拥抱简洁

化繁为简往往能带来强大的效果，Angular 组件也不例外。只需借助少量的 HTML 和 CSS，我们就能构建可复用的组件，它们可以成为任何项目的基石。本章将指导你创建一个通用的“加载”指示器组件。

在 Web 开发领域，最常见的需求之一就是从远程服务获取数据时的可视化提示。加载指示器正是为此而生，它巧妙地向用户传达：请求正在处理中，应用正在努力为你检索数据。Angular 强大的框架使得创建这样一个组件变得异常简单。

那么，让我们深入探讨如何使用 Angular 构建一个可复用的加载指示器，展示组件创建过程是多么简单而高效。你可能会发现，Angular 的简洁与强大让它成为一件令人愉悦的工具，甚至能将最平凡的任务转变为引人入胜的挑战。

随着我们深入这个旅程，我建议你在自己偏好的代码编辑器中跟着操作。编程之美在于它可以在多种平台上进行——无论是 Atom、Sublime、WebStorm，还是任何你顺手的工具。不过，为了本指南的演示，我将使用 `Visual Studio Code (VS Code)` 和我们在上一章安装的 `Angular CLI`。`VS Code` 提供了直观且用户友好的界面，而 `Angular CLI` 则让创建、管理和构建 Angular 应用变得轻而易举。请记住，目标不仅是阅读和理解，更是亲自动手编写代码。实践是最好的学习方法。

### 创建新的 Angular 应用

在开始创建我们的“加载”组件之前，我们需要一个 Angular 应用来承载它。这正是上一章安装的 `Angular CLI` 的用武之地。`CLI`（命令行界面）是一个强大的工具，它允许我们直接从命令行搭建和管理 Angular 应用。

我们将从创建一个新的 Angular 应用开始。打开终端，导航到你想要创建项目的目录，然后输入以下命令：

```
ng new --standalone
```

此命令要求 `Angular CLI` 创建一个新的应用，并使用 Angular 15.2 引入的 `standalone` 格式。运行此命令后，根据出现的提示设置路由并选择样式表格式。对于本书的示例代码，使用 `Angular Router` 和 `CSS` 作为样式就足够了。流程完成后，你将拥有一个全新的 Angular 应用，随时可以进行开发。

在进行下一步之前，请打开 `app.component.html` 文件并清空其内容。Angular 生成了很多默认内容，但这会妨碍并混淆后续操作。如果你想保留类似 `<h1>My Great App!</h1>` 这样的内容，那也没问题。

使用命令 `cd <app-name>` 进入新项目的目录。现在，我们已经准备就绪，可以开始创建“加载”组件了。

#### 创建组件

为了创建组件，我使用了 `Angular CLI`。我喜欢在 `VS Code` 中使用集成的终端，但你可以使用任何你习惯的方式。无论你使用什么工具，请确保你当前位于刚刚创建的应用的根目录下。

```bash
npx ng generate component Loading --skip-tests --dry-run
CREATE src/app/loading/loading.component.scss (0 bytes)
CREATE src/app/loading/loading.component.html (22 bytes)
CREATE src/app/loading/loading.component.ts (301 bytes)
```

此命令要求 `Angular CLI` 生成一个名为“Loading”的新组件，不生成测试文件（稍后我将解释原因），并且仅向我展示命令将要执行的操作（`--dry-run`）。

在让 `CLI` 为我生成任何内容之前，我几乎总是先进行一次预演。这样，我就能看到它将创建什么文件以及它们将被放在哪里。在某些项目中，我喜欢以不同于默认文件夹的方式组织组件。在创建之前看到文件路径，让我有机会纠正它们，只需在组件名称前添加路径前缀即可。

在这种情况下，我觉得组件放在 `app` 下的自有文件夹中就可以，因此我可以在没有 `--dry-run` 标志的情况下重新运行命令。

```bash
npx ng generate component Loading --skip-tests
CREATE src/app/loading/loading.component.scss (0 bytes)
CREATE src/app/loading/loading.component.html (22 bytes)
CREATE src/app/loading/loading.component.ts (301 bytes)
```

关于 `npx` 前缀的说明：我需要在命令中添加它，因为我的 `ng` 没有全局安装。使用 `npx` 会调用项目中 `node_modules` 文件夹内安装的 `Angular CLI`。如果你的 `Angular CLI` 是全局安装的，可以省略 `npx` 前缀。

#### 组件代码

这是最简单的一部分，因为实际上没有什么逻辑可言。我只是在创建一个没有任何其他行为的可视化组件。

在 `loading.component.ts` 文件中，生成的代码如下所示：

```typescript
import { Component } from "@angular/core";
import { CommonModule } from "@angular/common";
@Component({
  selector: "app-loading",
  standalone: true,
  imports: [CommonModule],
  templateUrl: "./loading.component.html",
  styleUrls: ["./loading.component.css"],
})
export class LoadingComponent {}
```

正如我所说，这里内容不多。两个导入语句之后是 `@Component` 装饰器，它定义了组件的实现方式。`selector` 定义了自定义组件的 HTML 标签，这是组件在页面上放置的方式。

你还可以看到 `standalone` 设置为 `true`，这意味着我们不需要 `NgModule` 就能使用该组件。接下来是 `imports` 数组，我们在“Angular 温和介绍”中已经见过。最后指定了 `templateUrl` 和 `styleUrls`。这两行代码告诉 Angular 编译器（以及我们）在哪里可以分别找到组件的标记和样式。

接下来是类的主体，它应该是空的。我们现在通过添加两个变量来修复这个问题。

```typescript
import { Component, Input } from "@angular/core";
import { CommonModule } from "@angular/common";
@Component({
  selector: "app-loading",
  standalone: true,
  imports: [CommonModule],
  templateUrl: "./loading.component.html",
  styleUrls: ["./loading.component.css"],
})
export class LoadingComponent {
  @Input() label = "";
  @Input() shown = false;
}
```

`@Input` 装饰器告诉 Angular 将这两个变量暴露为自定义 HTML 标签上的属性：

- `label` 将绑定到 HTML 中的一些文本，这样我们就能明确告知用户正在加载什么。如果你不需要这个功能，完全可以去掉它。

- `shown` 允许宿主根据需要显示或隐藏组件。如下所示：

```html
<app-loading label="请稍候，我们正在完成您的请求" [shown]="isLoading">
</app-loading>
```

通过这个示例标记，我硬编码了加载消息，但将 `shown` 属性绑定到了宿主组件的一个变量上。每当宿主组件中的 `isLoading` 为 `true` 时，加载组件就会可见；否则它将隐藏。这就是宿主需要关心的全部内容。加载组件内部如何实现可见性，与宿主无关。

#### 标记

现在让我们看一下标记。这也很简单，几乎微不足道。

```html
<div class="wrapper" [class.shown]="shown">
  <span>请稍候，我们正在完成您的请求</span>
  <span>{{label}}</span>
</div>
```

该组件由一个带有 `wrapper` 类的 `<div>` 组成，如图 4-1 所示。我们将在下一节关于样式的内容中了解更多。在这个 `<div>` 内部，还有三个元素。

### 来自 Pixabay.com 的加载 GIF

![加载 GIF](img/600283_1_En_4_Fig1_HTML.jpg)

一张来自 Pixabay 网站的 GIF 图片。

**图 4-1** 来自 Pixabay.com 的加载 GIF

- 一个指向动画 GIF 的`<img>`标签。你可以使用任何你喜欢的动画 GIF。我在 pixabay.com 上找到了一个合适的（稍后我会在书中详细说明）。供参考，这是我使用的图片：[Pixabay 图片](https://pixabay.com/gifs/load-loading-process-wait-delay-37) 或 [`https://pixabay.com/gifs/load-loading-process-wait-delay-37`](https://pixabay.com/gifs/load-loading-process-wait-delay-37)。

- 该图片放置在加载组件文件夹内的`images`文件夹中。构建时，它会被复制到正确的位置并适当地引用。

- 一个由`<h1>`标签表示标题，包含一条硬编码给用户的消息。

- 最后一部分内容是一个`<p>`标签，其文本绑定到组件的`@Input() label`字段。无论宿主组件传递什么作为`label`属性，都将在此处显示。

## 样式设置

真正的魔法发生在组件的样式表中。我将展示整个样式表，然后解释相关部分。

```css
h1 {
line-height: 30px;
font-size: 24px;
}
.loader {
width: 150px;
height: 150px;
display: inline-block;
background-image: url(images/loading.gif);
background-repeat: no-repeat;
background-size: contain;
}
.hidden {
display: none;
}
.wrapper {
text-align: center;
font-weight: 400;
line-height: 18px;
padding: 60px 20px 20px 20px;
background-color: #ffffff;
z-index: 9000;
width: 480px;
height: 326px;
position: absolute;
top: 50%;
left: 50%;
transform: translate(-50%, -50%);
outline: 9999px solid rgba(217, 217, 217, 0.75);
}
```

### `h1`

第一条规则针对`<h1>`标签，非常简单。它只是将`font-size`设置为 30px，`line-height`设置为稍低的值。这些值不会根本性地改变组件。它们纯粹是美观上的，你可以更改它们以反映你个人的风格。值得注意的是，加载组件将继承其宿主的字体选择，无论那是什么。

### `.div.loader`

带有`.loader`类的元素的宽度和高度均为 150 像素，并显示为`inline-block`。它们的背景图像设置为`images/loading.gif`，不重复，背景大小设置为`contain`。这就是动画 GIF。Angular 为我们做的一个小“魔法”是，它会确保 CSS 文件中引用的图像在构建时被复制到正确的位置，并且 CSS 引用也会相应更新。

### `.hidden`

组件的可见性由该类驱动。根据`shown`属性的值，包装的`<div>`元素会设置或不设置此类。为什么我不将`hidden`类放在宿主上而让宿主直接处理它呢？我之所以想使用`shown`，是为了我可以随意更改可见性实现，而无需更改任何宿主代码。例如，我可以添加一些 CSS 动画或实现其他复杂代码，而宿主组件甚至不会知道。它们将继续像现在一样设置`[shown]`。

### `.wrapper`

这是重点部分，为了方便，我将再次展示代码并逐一解释。

```css
text-align: center;
font-weight: 400;
line-height: 18px;
padding: 60px 20px 20px 20px;
background-color: #ffffff;
z-index: 9000;
```

你可以看到一些决定组件外观的规则。第一行表示包装器内的所有内容都将居中，包括文本和图像。接下来的三行将文本`font-weight`设置为 400（正常），默认`line-height`为 18px，以及一些提供空白空间的内边距。它的背景颜色是白色，用`#ffffff`表示。

`z-index`值为 9000 是一个相对的深度位置。数值较大的元素会显示在`z-index`值较小的元素“之上”或“前面”。将加载组件的`z-index`设置为 9000，可以大大提高没有其他元素出现在其前面的可能性。如果你发现情况并非如此，可以设置一个更高的值。浏览器似乎没有标准的“最大值”，但大多数现代浏览器应该允许值达到(2³¹ - 1)。

```css
width: 480px;
height: 326px;
```

这两个值只是为组件设置了固定的宽度和高度。我们可以更巧妙些，根据窗口或视口大小来指定值，但我想让这部分保持简单。可以随意尝试不同的值。这就是版本控制的作用，对吧？

```css
position: absolute;
top: 50%;
left: 50%;
transform: translate(-50%, -50%);
```

下一个代码块有助于定位加载组件。将元素定位在`top: 50%`和`left: 50%`，结合`transform: translate(-50%, -50%)`属性，是水平和垂直居中元素的常用方法。设置`top: 50%`和`left: 50%`会将元素左上角定位在其父容器的正中心。然而，仅凭这一点并不能完美地居中元素，因为它会偏移自身宽度和高度的一半。这时，`translate(-50%, -50%)`就发挥作用了。它将元素沿水平方向和垂直方向向后移动自身宽度和高度的 50%。这使得无论元素大小如何，都能完美居中。通过结合这些定位和变换属性，你可以实现一种一致且可靠的方式来水平和垂直居中元素。

```css
outline: 9999px solid rgba(217, 217, 217, 0.75);
```

我觉得巧妙的是最后一行：`outline`。组件的`outline`被定义为一个 75%不透明度（即 25%透明）、实心灰色、宽度为 9999px 的线条。这最终会用轮廓线覆盖整个宿主组件，使其无法被选中。这就是整个组件！

## 使用

我之前暗示过它的用法，但在你自己的项目中使用它需要三件事。

- 包含源文件。

- 在宿主组件的`imports`数组中导入该组件。

- 提供一些 HTML 标记来调用它，如下所示。

```html
<app-loading [shown]="isLoading" [label]="loadingText"> 加载中... </app-loading>
```

在此示例代码中，我使用 Angular 的属性绑定语法，将`label`和`shown`属性分别绑定到宿主组件的`loadingText`和`isLoading`变量。宿主组件上这些变量的变化将导致 Angular 根据需要重新渲染加载组件。

如果你正在跟着做，你应该能够直接将组件放到`app.component.html`页面中，如下所示：

```html
<h1>我的超赞应用！</h1>
<button (click)="load()">切换加载</button>
<app-loading [shown]="isLoading" label="加载中... 请稍候。"></app-loading>
```

除了显示文本“我的超赞应用！”的`<h1>`元素外，你可以看到我添加了一个标签为“切换加载”的`<button>`元素，以及一个`<app-loading>`组件，当`isLoading`变量为`true`时，它会显示一条加载消息。

要设置那个`isLoading`变量，你只需在`app.component.ts`中添加那个`load()`函数。一个可能的实现可以是：

```typescript
load() {
this.isLoading = true;
setTimeout(() => {
this.isLoading = false;
}, 2500);
}
```

`load()`函数会将`isLoading`属性设置为`true`，这将触发加载组件的显示。经过 2500 毫秒的延迟后，`isLoading`属性将被设置为`false`，从而隐藏加载组件。

## 结果

通过在命令行输入`ng serve`或`npm start`启动 Angular 服务器。你应该会得到类似图 4-2 的结果。

![切换按钮](img/600283_1_En_4_Fig2_HTML.jpg)

一张截图包含以下文本：“我的超赞应用”。一个切换按钮位于给定文本下方。

**图 4-2** 加载切换按钮

点击按钮后，您将看到该组件运行效果，如图 4-3 所示。

![加载页面](img/600283_1_En_4_Fig3_HTML.jpg)

加载页面的屏幕截图。页面包含以下文字："请稍候，正在处理您的请求。正在加载数据。"

# 图 4-3 可见的加载指示器

## 本章小结

在本章中，我们打破了 Angular 组件必须复杂的观念。我们证明了只需极简的 HTML 和 CSS，完全可以构建出一个可复用的"加载"组件。该组件功能简单却高效，可轻松集成到应用中的任何部分，在数据加载时提升用户体验。

此外，经过进一步调整和优化，我们还能将该组件升级为独立实体。这种与特定项目依赖解耦的独立组件，可以成为您开发工具包中的多面手，随时用于您开发的任何 Angular 项目。

那么，我们可以在哪些地方使用这样的组件呢？这正是下一章要探讨的内容。我们将深入研究"加载"组件的实际应用场景，了解它如何提升应用的交互性和响应速度。请继续关注，让我们一同踏上这段学习与探索之旅。一如既往，欢迎您就如何进一步改进和优化该组件提出想法和建议。

# 5. [Angular] 星系守护者

随着我们对 Angular 的深入探索，我们发现了更多强大的工具，它们不仅能增强应用的功能，还能保障其安全运行。路由守卫就是其中之一。路由守卫充当着看门人的角色，决定是否允许导航到所请求的路由。

本章我们将介绍路由守卫，并回顾一个简单的实现案例。那么，让我们深入了解这些路由守护者吧！

## 理解 Angular 路由守卫

Angular 路由守卫是告诉 Angular 路由器允许或拒绝导航到所请求路由的函数。它们充当安全检查点，控制用户能否导航到或离开特定路由。路由守卫是为 Angular 应用增加额外保护和控制层的强大工具。

Angular 提供了多种内置守卫类型，如 `CanActivate`、`CanDeactivate`、`CanLoad` 和 `Resolve`，每种类型在导航生命周期中都有特定用途。这些守卫可用于实现复杂场景，例如用户身份验证、基于角色的访问控制和表单更改确认。

### 守卫的价值主张

Angular 路由守卫具有以下优势：

- **用户访问控制**：可根据用户角色或权限控制哪些用户可以访问特定路由。
- **数据保护**：当用户导航离开时，可保护页面上的数据不丢失。
- **加载优化**：可在满足特定条件之前阻止惰性加载模块。
- **数据预取**：使用 `Resolve` 守卫可提前获取特定路由所需的数据。我们稍后会详细讨论解析器。

本章我将重点介绍 `CanActivate`。下一章会讲解 `Resolver` 守卫。

### 守卫的实践应用

为了解 Angular 路由守卫在实际应用中的工作方式，我们来创建一个守卫，用于检查路由中的日期参数是否有效且不是过去时间。

```typescript
export const dateGuard: CanActivateFn = (route, state) => {
  const dateParam = route.params['date'];
  const date = new Date(dateParam);
  if (!isNaN(date.getTime()) && date > new Date()) {
    return true;
  } else {
    alert('日期无效或已过期！');
    return false;
  }
}
```

请注意，`dateGuard` 是一个函数而非类。这是一个函数式路由守卫的示例。

它接受两个参数：`route`（`ActivatedRouteSnapshot` 的实例）和 `state`（`RouterStateSnapshot` 的实例）。该函数可以返回 `Observable`、`Promise`、`boolean` 或 `UrlTree`。

- 如果所有守卫都返回 `true`，继续导航。
- 如果任意守卫返回 `false`，取消导航。
- 如果任意守卫返回 `UrlTree`，取消当前导航，并开始一个新的导航，目标为守卫返回的 `UrlTree`。

上述代码中的 `dateGuard` 是 `CanActivateFn` 函数定义的简单实现。该函数验证 "date" 路由参数是否有效且不是过去时间。如果日期无效或已过期，则向用户显示提示，并且不允许导航到该路由。

然后在路由配置中将该守卫应用于路由：

```typescript
import { dateGuard } from "./date.guard";

const routes: Routes = [
  {
    path: "event/:date",
    component: EventComponent,
    canActivate: [dateGuard],
  },
];
```

在这个例子中，只有当路由中的 "date" 参数是有效日期且不是过去时，`EventComponent` 才会被激活。

### 超越参数验证

虽然前面的示例侧重于参数验证，但 Angular 路由守卫还可用于复杂的应用安全场景，例如用户身份验证和基于角色的访问控制。在这些场景中，守卫会检查用户的身份验证状态或角色，以确定是否应允许其导航到特定路由。

尽管守卫的内部逻辑和复杂程度可能有所不同，但其基本机制始终如一：分析情况（例如检查参数或用户的身份验证状态），然后决定是否允许导航。

以下是身份验证守卫的基本实现：

```typescript
export const authGuard: CanActivateFn = (route, state) => {
  const authService = inject(AuthService);
  if (authService.isAuthenticated()) {
    return true;
  } else {
    console.log("未通过身份验证，正在重定向...");
    authService.redirectToLogin();
    return false;
  }
}
```

在这个示例中，守卫通过调用 `AuthService` 的 `isAuthenticated()` 方法检查用户是否已通过身份验证。如果用户已通过身份验证，则返回 true，导航继续。如果未通过，则将用户重定向到登录页面并返回 false，停止导航。

或者，我们可以让守卫返回一个指向登录页面的 `UrlTree`，这将导致 Angular 路由器将用户重定向到该页面。

#### `inject` 函数

您可能注意到了前面代码中另一个新函数。这值得简要讨论一下。

Angular 中传统的构造器注入是一种将依赖项直接提供给类构造器的方法。类所需的依赖项声明为构造器参数，Angular 的依赖注入系统会在创建类时负责实例化并提供这些依赖项。以下是一个简单示例：

```typescript
@Injectable()
export class Car {
  constructor(private engine: Engine) {}
}
```

在这种传统方法中，依赖注入系统根据构造器中的类型注解识别 `Engine` 依赖项，并注入适当的实例。

另一方面，`inject` 函数提供了一种在注入上下文中获取依赖项的替代方法。它不仅可以在构造器中使用，还可以在字段初始值设定项和特定的工厂函数（称为*注入上下文*）中使用。以下是使用 `inject` 函数的方法：

```typescript
@Injectable({ providedIn: "root" })
export class Car {
  radio: Radio = inject(Radio);
  spareTire = inject(Tire);
  // 不再需要空构造器
}
```

传统构造器注入与使用 `inject` 函数的主要区别包括：

### 超越构造函数注入

- **超越构造函数的使用场景**：与依赖项仅通过构造函数参数注入的构造函数注入不同，`inject` 允许在属性初始化等环节手动注入依赖项。
- **显式注入**：`inject` 函数提供了一种更显式的依赖请求方式，使你可以选择在需要的位置注入依赖，而不仅仅局限于构造阶段。

#### 注入上下文

注入上下文是指可以安全使用 `inject` 函数的特定场景或位置。严格遵守注入上下文至关重要，因为在非注入上下文中调用 `inject` 函数会引发错误。该上下文确保依赖项的提供是一致且恰当的，从而维护应用程序架构的完整性。例如，在 `ngOnInit` 这类生命周期钩子中调用 `inject` 是不允许的，因为这被视为在有效的注入上下文之外。这种上下文感知机制保证了依赖项仅在合适的时机被注入，从而避免了应用程序中潜在的冲突或意外行为。

总之，`inject` 函数为构造函数注入提供了一种灵活且强大的替代方案，在控制力、代码简洁性和错误管理方面具有明显优势。深入理解并严格遵守注入上下文，对于在应用程序设计中有效使用该函数至关重要。

## 总结

Angular 路由守卫是 Angular 开发者不可或缺的工具，它为控制应用程序内的访问和导航提供了强大能力。通过利用其功能，开发者可以确保在正确的时间将正确的数据展示给正确的用户，从而增强数据安全性和用户体验。在下一章中，我们将深入探讨更复杂的守卫用例，并研究如何在守卫阻止导航时处理重定向。