# 4. Angular：组件

组件是 Angular 应用程序的构建块。组件为视图带来了可重用性。想象一个视图，它在我们正在构建的示例应用程序（一个超级英雄档案）中显示用户档案和订单信息。我们可能需要在许多地方显示相同的数据。与其在每个实例中重复代码，不如创建一个组件并重复使用它。

本章介绍 Angular 组件。它涵盖了创建新的组件。一个 Angular 应用程序需要描述组件的元数据。元数据定义了我们在应用程序中如何使用该组件。本章将详细阐述元数据元素，这些元素通常被编码为组件类顶部 TypeScript 装饰器的参数。

本章还解释了如何向组件提供输入数据以及如何从组件接收输出。本章最后讨论了组件的生命周期钩子。

## 简介

在 Angular 应用程序中，视图是通过组件树构建的。在一个典型的 HTML 页面中，DOM（文档对象模型）节点被组织成树状结构。它从一个根节点开始，该节点有许多子节点。每个子节点可能也有自己的子节点。清单 4-1 是一个捕获用户输入的小表单。它有一个根 `div` 元素，该元素有两个子节点——一个标签和另一个 `div`，它们又有更多的子节点。

```
英雄

 输入英雄名称 

清单 4-1
DOM 树
```

![../images/475625_1_En_4_Chapter/475625_1_En_4_Fig1_HTML.jpg](img/475625_1_En_4_Fig1_HTML.jpg)

图 4-1 DOM 树

图 4-1 是可视化表示。

一个 Angular 组件是一个自定义元素——一个自定义的 DOM 节点。它可以与 HTML 节点混合使用。考虑超级英雄档案组件。它显示英雄的名称、超能力和其他信息。清单 4-2 在 HTML 元素中包含 `superhero-profile`（参见第 2 行）。`superhero-profile` 组件可能包含更多的元素和子组件。

```
1\. 
2\.  
3\.  英雄
4\.    
5\.  
6\.  
7\.     输入英雄名称 
8\.  
9\. 
清单 4-2
组件与其他元素混用的 Angular HTML 模板
```

现在，让我们关注超级英雄档案组件。图 4-2 显示了一个档案组件（或视图），其中包含标题、描述和超能力，这些可以在整个应用程序中重复使用。

![../images/475625_1_En_4_Chapter/475625_1_En_4_Fig2_HTML.jpg](img/475625_1_En_4_Fig2_HTML.jpg)

图 4-2 超级英雄档案组件

## 创建组件

让我们从使用 `Angular CLI` 创建一个新的 `superhero-profile` 组件开始。运行清单 4-3 中所示的命令来创建一个新组件。

```
ng generate component superheroes-material-design/superhero-profile
清单 4-3
用于创建新组件的 Angular CLI 命令
```

### 注意事项

指定路径 `superheroes-material-design/<component-name>` 会在 `superheroes-material-design` 文件夹下创建组件。它还会查找名为 `SuperheroesMaterialDesign.module` 的模块。如果没有此路径引用，组件将在根模块中创建。

该组件在模块中声明（见代码清单 4-4）。

```javascript
@NgModule({
/∗ 为简洁起见，省略了不相关的代码块 ∗/
imports: [ ],
declarations: [
SuperheroProfileComponent
]
/∗ 为简洁起见，省略了不相关的代码块 ∗/
})
export class AppModule { }
```

*代码清单 4-4* 包含新组件声明的 Angular 模块

它还会在一个新文件夹中创建以下文件。

* 一个 TypeScript 类文件（组件）

* 一个模板 HTML 文件

* 一个样式表/CSS 文件

* 一个单元测试文件

让我们看看新组件的 TypeScript 类文件。在代码清单 4-5 中，`@Component` 装饰器位于类文件的顶部。这使 TypeScript 类成为一个 Angular 组件。该装饰器将一个 JSON 对象作为参数。该对象中的字段定义了组件的元数据。它定义了组件的各个方面，例如 HTML 标记中的组件名称、对 HTML 模板文件的引用、对 CSS 文件的引用等。

```typescript
@Component({
selector: 'superhero-profile',
templateUrl: './superhero-profile.component.html',
styleUrls: ['./superhero-profile.component.css']
})
export class SuperheroProfileComponent implements OnInit {
constructor() { }
ngOnInit() { }
}
```

*代码清单 4-5* TypeScript 中的组件类

以下是组件中常用的元数据属性。

### selector

我们使用选择器值来引用一个组件。在此示例中，我们提供了一个值：`superhero-profile`。要在应用程序的另一个组件中使用此组件，模板（HTML 文件）将创建一个 `<superhero-profile></superhero-profile>` 元素（见代码清单 4-5）。

### 注意事项

此属性继承自另一个装饰器 `Directive`。组件是一种指令。指令将在后续章节讨论。

### templateUrl

模板定义了组件的视图。它是混合了 Angular 绑定和语法的 HTML。`templateUrl` 引用组件的 HTML 模板。`Angular CLI` 将模板放置在 TypeScript 类文件所在的同一目录中。

代码清单 4-6 是超级英雄档案组件的 HTML 模板。结果如图 4-3 所示。

```
蜘蛛侠

居住在纽约。他是一位友好的邻家超级英雄。

超能力

蜘蛛侠可以喷射蛛网

他可以借助蛛网飞行。

他很强壮
```

*代码清单 4-6* 示例超级英雄档案的 HTML 模板

### template

通常，HTML 模板代码被分离到另一个文件中；但是，如果你希望将模板和 TypeScript 代码放在同一个文件中，请使用 `template` 属性（而不是 `templateUrl`）。对于少量代码行（可能四到六行模板代码），使用 `template` 属性可能是一个好主意；否则，将 `template` 和 TypeScript 放在同一文件中可能会变得复杂。

### styleUrls

样式表或 CSS 管理组件的外观和感觉。它负责颜色、字体、大小、边距宽度和高度等。样式最好分离到一个或多个文件中。在此处指定样式的相对路径。

### style

`style` 属性用于内联样式；它与 TypeScript 组件位于同一文件中。

### encapsulation

传统上，在网页中限定 CSS 的作用域是很困难的。随着时间的推移，应用程序的复杂性增加，大量表示和样式代码不断累积。网页在 HTML 页面级别导入样式。考虑到 SPA（单页应用程序）在启动时会加载单个 HTML 页面，这可能意味着样式表文件会被整个应用程序使用。在任何一个典型团队中，如果有多个开发人员，很容易互相干扰。更改一个功能中的样式可能会对应用程序的其余部分产生负面影响。

`encapsulation` 属性有助于限定 Angular 组件的 CSS 作用域。Angular 提供了三个选项。

* **emulated**（模拟）：默认选项。Angular 确保组件中使用的 CSS 不会干扰其他组件。这是通过向宿主元素添加一个代理 ID 来实现的。该宿主元素被添加到所有使用样式和元素的 CSS 选择器中。

* **shadowDom**：一种由 Web Components 推广的新 Web 标准。它有助于在网页中为原生支持的组件限定样式作用域。此选项适用于所有支持 Web Components 及该标准的浏览器。

* **none**（无）：样式是全局的。

### providers

`providers` 属性接受一个令牌数组。通过 Angular 中的 DI（依赖注入），注入器使用提供器来创建实例并将对象提供给装饰的类。

让我们简化这个解释。装饰的类是组件。它是一个 TypeScript 类。Angular 中的组件通常使用可重用的类实例（Angular 服务）。需要“提供”它——即为注入器提供元数据以创建实例。一旦注入器创建了实例，组件就可以直接使用它。

请注意，`providers` 是第 3 章中提到的 `ngModule` 装饰器中的一个字段。Angular 服务（可重用的 TypeScript 类）可以在根、模块或组件级别提供。

一个 TypeScript 类可以维护状态。状态是类级别的变量或包含数据的对象。如果在根级别提供，则状态在整个应用程序中共享。它充当应用程序的单例。如果在模块级别提供，则状态在模块内共享，这意味着它将在整个模块中提供单个实例。

如果在组件级别提供，它就像一个本地实例，并且不与任何组件共享值；但是，该实例会在子组件中共享。

## 注意事项

Angular 1.x 有服务和工厂。服务或工厂的状态在整个应用程序中维护。对象和数据在控制器（Angular 1.x 中）之间共享。Angular 2+ 依赖于提供器。默认情况下，作为服务的 TypeScript 类是瞬态的。提供器定义了数据在应用程序中的共享方式。

提供依赖注入的服务将在第 7 章中进一步讨论。

## viewProviders

`viewProviders` 与 `providers` 非常相似，但有一个主要区别：它们不为投影内容提供。投影内容是指在组件的开始和结束元素内提供的 DOM 和组件（见代码清单 4-7）。

```
```

*代码清单 4-7* 投影内容

这对于允许“即时”提供组件的内容很有用。组件可以在开始和结束元素之间投影的任何内容上应用其功能。组件库可能会广泛使用内容投影。然而，缺点是组件的作者无法控制投影哪些内容。它由组件的使用者来编码。

如果你需要限制提供的类仅供真实的子组件使用，而不被投影内容使用，则可以使用 `viewProviders`。

### 注意

使用`<ng-content>`（Angular 中的内置指令）进行内容投影。

## 展示 Angular 中内容投影的示例

在讨论`viewProviders`之前，我们先通过一个示例来了解投影内容。回顾一下目前已构建的组件树：应用根节点是`AppComponent`，其模板使用了`SuperheroProfile`组件。为了更好地理解投影内容，我们为`SuperheroProfile`创建一个子组件，命名为`SuperheroProfileFooter`，并将其包含在`SuperheroProfile`模板中。图 4-3 展示了该组件树的结构。

![../images/475625_1_En_4_Chapter/475625_1_En_4_Fig3_HTML.jpg](img/475625_1_En_4_Fig3_HTML.jpg)

**图 4-3：** 组件树

代码清单 4-8 是`superhero-profile`组件的 HTML 模板，它直接将`superhero-profile-footer`作为子组件使用。

```
Listing 4-8
superhero-profile-footer in SuperheroProfile Component Template
```

另一方面，我们可以让`superhero-profile`的使用者决定页脚中显示的内容。为此，我们需要使用投影页脚，而不是始终使用相同的子组件（如代码清单 4-9 中硬编码在组件中的方式）。在页脚组件的位置使用`ng-content`（见第 4 行）。

```
1\. 
2\.  Superhero profile.
3\.  
4\.  
5\. 
Listing 4-9
SuperheroProfile Template with Support to Projected Content
```

在使用`SuperheroProfile`组件时，提供页脚组件。`ng-content`会投影（替换）由`superhero-profile`用户提供的子组件。代码清单 4-10 是`AppComponent` HTML 模板中的代码。

```
Listing 4-10
SuperheroProfile with Projected Content
```

在这个示例中，两种方法最终呈现的视图相同，因为我们使用了相同的子组件和投影内容：`superhero-profile-footer`。文本“A superhero made in Hollywood!”来自页脚（见图 4-4）；然而，后一种方法（内容投影）允许使用任何组件或 DOM 元素作为页脚，不限于`superheroProfileFooter`。页脚是从组件外部提供的。

### 注意

为简化起见，本节不描述`<mat-card>`的特性。将内容定位在卡片底部使其看起来像页脚；但在后续章节中，我会讨论更好地使用 Material Design 卡片的方式。

![../images/475625_1_En_4_Chapter/475625_1_En_4_Fig4_HTML.jpg](img/475625_1_En_4_Fig4_HTML.jpg)

**图 4-4：** `SuperheroProfile`和`SuperheroProfileFooter`组件组合后的视图

## 使用`viewProvider`

假设子组件`superhero-profile-footer`的内容由可复用的 TypeScript 类返回，且该类是所有超级英雄数据的单一来源。最终，我们可能使用远程服务从数据库获取这些数据。现在，请参考代码清单 4-11，它从类变量中返回一个字符串。

```
export default class SuperheroText {
private _footerText: string = "A superhero, made in Hollywood";
get footerText(): string {
return this._footerText;
}
}
Listing 4-11
A Reusable Class Providing Contents for the Superhero Components
```

如果不希望此服务被投影内容使用，而仅由直接子组件使用，请在`viewProviders`中提供它。在代码清单 4-12 中，`SuperheroText`通过`viewProviders`提供（第 6 行），但并未被注入（第 9 行的构造函数未注入任何内容）。

```
1\. import SuperheroText from '../utilities/superhero-text';
2\. @Component({
3\. selector: 'app-superhero-profile',
4\. templateUrl: './superhero-profile.component.html',
5\. styleUrls: ['./superhero-profile.component.css'],
6\. viewProviders: [ SuperheroText ]
7\. })
8\. export class SuperheroProfileComponent {
9\. constructor() {
10\.  }
11\. }
Listing 4-12
SuperheroText Provided at Parent Component
```

`SuperheroProfile`的子组件（即`SuperheroProfileFooter`）会注入`SuperheroText`（见代码清单 4-13）。

```
import SuperheroText from '../utilities/superhero-text';
@Component({
selector: 'superhero-profile-footer',
templateUrl: './superhero-profile-footer.component.html'
})
export class SuperheroProfileFooterComponent {
constructor(private superheroText: SuperheroText) { }
}
Listing 4-13
A Child Component Injecting a Class Provided by Parent
```

直接子组件（在 profile 组件中通过`viewProvider`引用）使用的`superheroText`对象运行无误（见代码清单 4-14）。

```
---- superhero-profile.component.html ---

Listing 4-14
Direct Child Component Using superheroText Works Well
```

如果`superhero-profile-footer`被投影，并且它尝试注入`superheroText`，则会返回以下错误。因此，它让`superhero-profile`组件的作者能够控制是否允许投影组件注入服务。

```
NullInjectorError: No provider for SuperheroText!
```