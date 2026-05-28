# 生命周期钩子

组件的生命周期由框架（Angular）管理。框架会创建组件实例、按需更新数据，并最终销毁组件。框架提供了在生命周期的各个不同时刻介入并执行额外操作的能力。这些在生命周期不同阶段被调用的函数被称为*钩子*，或*生命周期钩子*。

请参考以下生命周期钩子列表。你可以根据需求和用例在组件中定义一个或多个生命周期钩子。每个生命周期钩子都有一个 TypeScript 接口，该接口定义了生命周期钩子函数的契约和签名。在组件类上实现该接口，可以强制要求定义相应的函数。

- **`ngOnInit()`**：在组件初始化时被调用。它是构造函数的补充。构造函数用于简单的初始化，例如为类变量设置默认值。对于更复杂的任务，例如调用远程 API 以获取组件数据，应使用 `ngOnInit()`。要定义 `ngOnInit()` 生命周期钩子，需要实现 `OnInit` 接口，该接口是 `@angular/core` 的一部分（参见清单 4-22）。

- **`ngOnDestroy()`**：在组件实例被销毁时调用。在此函数中执行清理操作。要定义 `ngOnDestroy()` 生命周期钩子，需要实现 `OnDestroy` 接口，该接口是 `@angular/core` 的一部分（参见清单 4-22）。

- **`ngOnChanges()`**：当输入属性的值发生变化时被调用。如果输入值满足某些条件，这使开发者能够控制并执行额外的操作。

使用此生命周期钩子时需谨慎。此生命周期钩子被调用的次数可能非常频繁。在典型的组件中，数据绑定的输入属性经常变化。如果每次变化都需要执行额外的操作，可能会影响应用程序的性能。

要定义 `ngOnChanges()` 生命周期钩子，需要实现 `OnChanges` 接口，该接口是 `@angular/core` 的一部分。

- **`ngDoCheck()`**：并非所有对输入属性的更改都能被框架捕获。使用 `ngDoCheck()` 对组件上的所有输入属性（或感兴趣的变量）进行手动检查。

使用此生命周期钩子时需格外谨慎。只要应用程序中发生任何变化，此钩子就会被调用。因此，使用此生命周期钩子会给应用程序带来很高的性能开销。

- **`ngAfterViewInit()`** 和 **`ngAfterViewChecked()`**：Angular 应用程序是一个由父/子组件（或视图）组成的树。`ngAfterViewInit()` 生命周期钩子在给定组件的子视图初始化后被调用。

`ngAfterViewChecked()` 生命周期钩子在子视图或组件的数据发生变化（更新）后被调用。此生命周期钩子在父组件中被调用。子组件可以使用它们自己的 `ngOnChanges()` 或 `ngDoCheck()`。

要定义 `ngAfterViewInit()` 或 `ngAfterViewChecked()` 生命周期钩子，需要分别实现 `AfterViewInit` 和 `AfterViewChecked` 接口。这些接口是 `@angular/core` 的一部分。

- **`ngAfterContentInit()`** 和 **`ngAfterContentChecked()`**：这些生命周期钩子作用于投影内容，即放置在组件开始和结束标签之间的标记。有关投影内容的更多信息，请参阅“Angular 中展示内容投影的示例”部分。`ngAfterContentInit()` 生命周期钩子在投影内容初始化后被调用。`ngAfterContentChecked()` 生命周期钩子在投影内容数据发生更改（更新）后被调用。

要定义 `ngAfterContentInit()` 或 `ngAfterContentChecked()` 生命周期钩子，需要分别实现 `AfterContentInit` 和 `AfterContentChecked` 接口。这些接口是 `@angular/core` 的一部分。

清单 4-23 定义了 `ngOnInit()` 和 `ngOnDestroy()` 生命周期钩子。

```
import { Component, OnInit, OnDestroy, } from '@angular/core';
@Component({
selector: 'app-superhero',
templateUrl: './superhero.component.html',
styleUrls: ['./superhero.component.css']
})
export class SuperheroComponent implements OnInit, OnDestroy {
constructor(private route: ActivatedRoute) {
// 构造函数用于变量的基本初始化或分配默认值。
}
ngOnInit() {
console.log("ngOnInit Called");
// 在此处执行组件初始化，例如调用 API。
}
ngOnDestroy(){
console.log("ngOnDestory called");
// 在此处执行组件清理。
}
}
```

### 注意

为生命周期钩子实现接口是一种良好的实践，但并非强制要求。我们可以在不使用接口的情况下定义生命周期钩子函数。框架仍然会调用它。但是，如果你在函数签名或函数名上犯了错误，由于没有使用接口，IDE 和编译器无法高亮显示该错误。

## 结论

Angular 组件是该库的基础。在本章中，我们首先提供了网页上 DOM 树的上下文。介绍了组织成树的 HTML 元素。

接下来，我讨论了组件以及如何使用 Angular CLI 创建它们。使用 `ng generate` 命令来创建组件。列出了构建组件所需的文件及其用途。

接着，我详细阐述了组件的各种字段和配置。解释了 `@Component` TypeScript 装饰器。该装饰器将 HTML 模板和 CSS 样式表作为参数进行配置。TypeScript 类封装了用 TypeScript 语言编写的表示逻辑。

然后，我们介绍了依赖注入以及向组件提供 TypeScript 类或服务。组件使用并依赖于 TypeScript 类或服务。可以将没有视图的可重用代码块封装在服务中。

本章最后讨论了组件如何接受输入（使用 `@Input` 装饰器）、如何向环境提供输出（使用 `@Output` 装饰器配合事件发射器）。

## 练习

创建一个显示以下四种恐龙信息的组件。使用 Material Design 卡片组件作为该组件的容器。显示一个“点赞”按钮，每次用户点击它时，计数器增加。

- **恐龙 1**

  - 赫雷拉龙

  - 大型掠食者

  - 赫雷拉龙科

- **恐龙 2**

  - 三角龙

  - 一种草食性恐龙

  - 角龙科

- **恐龙 3**

  - 霸王龙

  - 雷克斯暴龙简称霸王龙。

  - 暴龙科

- **恐龙 4**

  - 板龙

  - 名字意为宽大的蜥蜴。

  - 板龙科

- 展示恐龙的图片。