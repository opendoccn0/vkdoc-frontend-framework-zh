# 12. Material Design：导航

上一章介绍了如何实现单页应用（SPA）以及在页面间导航的路由技术。本章将介绍用于导航的 Material Design 组件。

本章讨论两个 Angular Material 组件：工具栏（Toolbar）和侧边栏（Sidenav）。这些组件最常见的用途是实现页面间的应用级导航。它们易于实现，并通过经过验证的 Material Design 模式提供出色的用户体验。

## 工具栏

工具栏通常放置在网页顶部。它提供一个标题和用户可在页面上执行的操作列表。工具栏包含了页面的顶部导航区域。

### 入门指南

要使用 Angular Material 的工具栏，需要导入包含该组件的模块。在清单 12-1 中，所有 Material Design 组件都封装在 `superheroes-material-design.module.ts` 中。

从 Angular Material 仓库中导入 `MatToolbarModule`。在示例应用中，将其导入到包含所有 Material Design 代码的 `NgModule`（Angular 模块）中。

```typescript
import { MatToolbarModule } from '@angular/material/toolbar';
@NgModule({
declarations: [
// 为简洁起见，此处省略了代码
],
imports: [
MatToolbarModule,
],
exports: [],
providers:[HitCounter]
})
export class SuperheroesMaterialDesignModule { }
```

`清单 12-1 — 导入工具栏模块`

现在，`<mat-toolbar>` 组件可供应用程序使用。通常，工具栏包含页面的顶部导航。

在示例应用中，我们按如下方式组织工具栏。我们将工具栏放在与 `<router-outlet>` 相同层级的位置。路由器出口会根据路由或 URL 更新内容和组件。关于 `<router-outlet>` 的更多信息，请参阅第 11 章。

在图 12-1 中，路由器更新了页面的底部区域。工具栏不会发生变化，因为它位于 Angular 路由器的作用域之外。

![../images/475625_1_En_12_Chapter/475625_1_En_12_Fig1_HTML.jpg](img/475625_1_En_12_Fig1_HTML.jpg)

`图 12-1 — 包含工具栏的页面布局`

在示例应用的 `SuperheroesMaterialDesign` 模块中，让我们创建一个封装 Angular Material 工具栏的组件。当需要引用工具栏时，我们会使用此组件。创建一个单独的组件允许我们自定义应用的工具栏。我们将在整个应用中重用此组件。

要创建新组件，请运行清单 12-2 中所示的 Angular CLI 命令。

```bash
ng g component superheroes-material-design/superhero-toolbar
```

`清单 12-2 — 为工具栏创建组件`

在新创建的组件中，添加一个 Angular Material 工具栏。使用 `<mat-toolbar>` 组件。清单 12-3 展示了该组件的基本用法，工具栏上仅包含一个标题。

```html
<mat-toolbar>
  <span>欢迎使用超级英雄应用</span>
</mat-toolbar>
```

`清单 12-3 — 带欢迎标题的工具栏`

考虑清单 12-4 中的 TypeScript 代码组件。注意第 3 行。要在应用的其余部分引用此组件，请使用 `app-superhero-toolbar` 选择器。有关使用组件的信息，请参阅第 4 章。

```typescript
1. import { Component, OnInit } from '@angular/core';
2. @Component({
3.     selector: 'app-superhero-toolbar',
4.  templateUrl: './superhero-toolbar.component.html',
5.  styleUrls: ['./superhero-toolbar.component.css']
6. })
7. export class SuperheroToolbarComponent implements OnInit {
8.  constructor() { }
9.  ngOnInit() {
10.  }
11. }
```

`清单 12-4 — 工具栏 TypeScript 文件组件`

我们创建了此组件作为 `SuperheroMaterialDesign` 模块的一部分。除了创建新文件，Angular CLI 还会更新 Angular 模块文件（参见第 2 行和第 6 行）。清单 12-5 是 `superheroes-material-design.module.ts` 文件。Angular CLI 导入了新组件 `SuperheroToolbarComponent`，并将其包含在声明数组中。

图 12-2 描绘了工具栏位于 `<router-outlet>` 旁边，后者位于 `<app-component>` 中。它位于 `SuperheroesMaterialDesignModule` 外部。因此，为了在 `AppModule`（包含 `<app-component>`）中使用它，我们需要导出该组件。在清单 12-5 中，请参见第 12 行。它从模块中导出该组件。

好的，作为一名高级文档工程师和翻译员，我将严格遵循您给出的注意事项和示例格式，将给定的英文文本翻译成中文。

### 注意事项

在生成组件时，建议使用带有 `--export` 选项的 Angular CLI。这会生成从 `SuperheroesMaterialDesignModule` 中声明和导出组件的代码。请参阅清单 12-6 中的导出选项。如果在创建组件时没有使用此选项，我们可以编辑 `superhero-material-design.module.ts` 文件，将组件添加到 `exports` 中。

```typescript
1. import { MatToolbarModule } from '@angular/material/toolbar';
2. import { SuperheroToolbarComponent } from './superhero-toolbar/superhero-toolbar.component';
3. // 为简洁起见，部分代码已删除
4. @NgModule({
5.  declarations: [
6.    SuperheroToolbarComponent,
7.  ],
8.  imports: [
9.      // 为简洁起见，部分代码已删除
10.  ],
11.  exports: [
12.    SuperheroToolbarComponent,
13.  ],
14.  providers:[]
15. })
16. export class SuperheroesMaterialDesignModule { }
```

`清单 12-6 从 SuperheroMaterialDesignModule 导出工具栏组件`

```bash
ng g component superheroes-material-design/superhero-toolbar --export
```

`清单 12-5 使用 --export 选项创建工具栏组件`

接下来，我们在应用的根组件 `AppComponent` 中使用 `SuperheroToolbarComponent`。在示例应用中，`AppModule` 已经导入了 `SuperheroesMaterialDesignModule`。请参见清单 12-7 的第 9 行。

```typescript
1. import {SuperheroesMaterialDesignModule} from './superheroes-material-design/superheroes-material-design.module';
2. // 为简洁起见，部分代码已删除
3. @NgModule({
4.  declarations: [
5.  AppComponent
6. ],
7. imports: [
8.  AppRoutingModule,
9.  SuperheroesMaterialDesignModule
10. ],
11. bootstrap: [AppComponent]
12. })
13. export class AppModule { }
```

`清单 12-7 导入 SuperheroesMaterialDesignModule 的 App Module`

`<app-superhero-toolbar>` 组件与 `<router-outlet>` 一起在根组件 `AppComponent` 中使用。请参见清单 12-8。

# Angular Material 工具栏与侧边导航

清单 12-8 展示了使用了超级英雄工具栏和 `router-outlet` 的 App Component。

```html
--- app.component.html ---
```

这样就实现了图 12-2 中指定的应用程序结构和组织。

## 工具栏上的操作

我们已经创建了一个只有标题的基本工具栏。它可以包含更多元素。工具栏是放置页面级别操作的自然位置。一个操作可以是一个功能，比如保存内容，或者一个导航触发器。工具栏通常包含将用户带到新模块或功能的高级导航操作。

考虑到页面标题已在工具栏上并左对齐，我们将操作放在右侧对齐。

Angular Material 工具栏不控制元素的位置。样式表管理位置和对齐。在清单 12-9 中，我们使用 CSS Flexbox 来定位控件。我们在右下角放置了两个任意操作——View 和 Create——（表示查看超级英雄和创建超级英雄）。

```html
1. 
2.  Welcome to Superheroes application
3.  
4.  View
5.  Create
6. 
```

清单 12-9：在工具栏上放置操作

`"central-stretchable-space"` CSS 类在第 3 行。它应用于标题和操作之间的中央跨度。由于这个 CSS 类，它会根据工具栏的宽度（取决于浏览器窗口的宽度）进行拉伸。清单 12-10 是用于折叠或拉伸可用空间的 CSS。

```css
--- superhero-toolbar.component.css ---
.central-stretchable-space {
flex: 1 1 auto;
}
```

清单 12-10：让元素伸缩以占据剩余空间

在清单 12-10 中，`flex` 是以下属性的简写。

*   `flex-grow`：清单 12-10 中的第一个值代表 `flex-grow`。该值是一个数字，表示给定元素相对于其周围的其它 flex 元素应增长（或拉伸）多少。值为 1 时，它会在可用空间中增长。

*   `flex-shrink`：清单 12-10 中的第二个值代表 `flex-shrink`。该值是一个数字，表示给定元素相对于其周围的其它 flex 元素应收缩（或折叠）多少。

*   `flex-basis`：清单 12-10 中的第三个值代表 `flex-basis`。它是项目的长度。可能的值是 `auto`、`inherit`、百分比或像素值。

图 12-2 显示了结果。

![../images/475625_1_En_12_Chapter/475625_1_En_12_Fig2_HTML.jpg](img/475625_1_En_12_Fig2_HTML.jpg)

图 12-2：页面右上方的操作

## 工具栏中的多行

一个工具栏可以有多个行。使用 `mat-toolbar-row` 来创建一行工具栏。清单 12-11 展示了附加行中的一个子标题。例如，我们可以将第一行用作应用程序标题，第二行用作屏幕级标题。

要在工具栏中创建新行，请使用 `<mat-toolbar-row>` 组件。

```html
<mat-toolbar>
  <span>Welcome to Superheroes application</span>
</mat-toolbar>
<mat-toolbar-row>
  <span>List of Superheroes</span>
  <span class="central-stretchable-space"></span>
  <button mat-button>View</button>
  <button mat-button>Create</button>
</mat-toolbar-row>
```

清单 12-11：工具栏中的多行

我们将操作移到了第二行工具栏。结果如图 12-3 所示。

![../images/475625_1_En_12_Chapter/475625_1_En_12_Fig3_HTML.jpg](img/475625_1_En_12_Fig3_HTML.jpg)

图 12-3：在工具栏中使用行

## 工具栏主题

Angular Material 组件支持以下颜色主题。

*   `Primary`：页面上使用最多的主色。

*   `Accent`：页面上的次要、可选颜色。使用该颜色有助于区分应用程序。

*   `Warn`：当组件需要注意时使用的颜色；例如，删除操作、未保存的取消操作等。

在 `mat-toolbar` 上使用 `color` 属性来指定工具栏的颜色（请参见清单 12-12）。

```html
<mat-toolbar color="primary">
  <span>Primary Toolbar</span>
</mat-toolbar>
```

清单 12-12：工具栏上的颜色

颜色取决于所使用的 Material Design 主题。图 12-4 显示了默认主题下的颜色。

![../images/475625_1_En_12_Chapter/475625_1_En_12_Fig4_HTML.jpg](img/475625_1_En_12_Fig4_HTML.jpg)

图 12-4：默认主题下的颜色

## 与 Angular 路由器集成

到目前为止，我们已经创建了一个工具栏，并在其上添加和定位了链接（或按钮）。我们创建了一个“查看”链接和一个“创建”链接。这些链接与路由器集成，用于导航到应用程序中的各个路由。

在示例应用程序中，假设我们点击“创建”链接时前往 `/create-hero` 路由，点击“查看”链接时导航到 `/heroes` 路由。我们可以使用 `routerLink` 指令，它有助于在 Angular 应用中实现重定向，而无需尝试重新加载整个页面。第 11 章将更详细地讨论路由和 `routerLink` 指令。清单 12-13 是超级英雄工具栏模板的代码。第 7 到 12 行添加了 `routerLink` 属性。

```html
1\. <mat-toolbar>
2\.   <span>欢迎使用超级英雄应用程序</span>
3\. </mat-toolbar>
4\. <mat-toolbar-row>
5\.   <span>超级英雄列表</span>
6\.   <span class="central-stretchable-space"></span>
7\.   <a mat-button routerLink="/create-hero">
8\.     创建
9\.   </a>
10\.   <a mat-button routerLink="/heroes">
11\.     查看
12\.   </a>
13\. </mat-toolbar-row>
14\. 
```

清单 12-13：路由器与工具栏集成

请记住，我们将路由逻辑封装到了它自己的模块中，名为 `AppRoutingModule`。该模块从 `@angular/router` 导入了 `RouterModule`，其中包含了 `routerLink` 指令。因此，我们需要将 `AppRoutingModule` 导入到 `SuperheroesMaterialDesignModule` 中，以便 `routerLink` 指令能够正常工作。参考清单 12-14。

```typescript
import { AppRoutingModule } from '../app-routing.module';
@NgModule({
declarations: [
// 为简洁起见，代码已移除
],
imports: [
AppRoutingModule,
],
exports: [
// 为简洁起见，代码已移除。
],
providers:[  ],
entryComponents: [  ]
})
export class SuperheroesMaterialDesignModule { }
```

清单 12-14：将路由器模块导入到 Superheroes Material Design 模块中

如果我们希望将 `routerLink` 和路由逻辑排除在“超级英雄 Material Design”模块之外，还有一种替代方法。考虑到该模块旨在纯粹为应用程序提供 Material Design 的外观、感觉和行为，我们可以将 `routerLink` 指令的实现从模块和组件中移出。

不过，我们仍然拥有用于顶部导航的工具栏。当用户尝试导航时，它需要路由变更。我们可以使用带有 `ng-content` 的内容投影。将包括 `routerLink` 集成在内的导航链接提供给工具栏组件。工具栏的父组件（`AppComponent`）可以提供这些链接。

> **注意**：请参阅第 4 章以了解更多关于 `ng-content` 的信息。

要切换到这种方法，请修改 `SuperheroToolbarComponent` 以显示由 `AppComponent` 提供的动态内容。使用 `ng-content` 在工具栏的第二行显示动态内容。参见清单 12-15 中的第 7 行。

```html
1\. <mat-toolbar color="warn">
2\.   <span>超级英雄 - 警告颜色</span>
3\. </mat-toolbar>
4\. <mat-toolbar-row>
5\.   <span>超级英雄列表</span>
6\.   <span class="central-stretchable-space"></span>
7\.   <ng-content></ng-content>
8\. </mat-toolbar-row>
9\. 
```

清单 12-15：使用 `ng-content` 显示来自 AppComponent 的动态内容

我们不再在工具栏组件中包含“查看”和“创建”链接。清单 12-16 是 `app.component.html` 的代码，它以子元素的形式将链接提供给工具栏。这些链接会显示在第 7 行的 `ng-content` 所在位置。

```html
<app-superhero-toolbar>
  <a mat-button routerLink="/create-hero">创建</a>
  <a mat-button routerLink="/heroes">查看</a>
</app-superhero-toolbar>
```

清单 12-16：在 AppComponent 中提供的路由器链接

通过这种方法，我们将路由逻辑和模块与 Angular Material 组件的实现分离开来。

## 侧边导航

`Sidenav` 通常用作导航控件。它可以从页面的右侧或左侧拉出。它可以包含应用程序级别或上下文相关的页面级别操作。这些操作可以将用户带到不同的路由或页面。我们也可以将它们用作对页面上数据的操作。

> **注意**：`Sidenav` 通常用于导航元素；但并非必须如此。它可以用作一个容器，包含根据需要显示或隐藏的表单或内容。

图 12-5 是 `sidenav` 的示例实现。

# Angular Material Sidenav 入门指南

![../images/475625_1_En_12_Chapter/475625_1_En_12_Fig5_HTML.jpg](img/475625_1_En_12_Fig5_HTML.jpg)

图 12-5 一个 `sidenav` 示例

## 入门指南

要使用 Angular Material 的 `sidenav`，请导入包含组件和指令的模块。在清单 12-17 中，所有 Material Design 组件都包含在 `superheroes-material-design.module.ts` 中。

从 Angular Material 仓库中导入 `MatSidenavModule`。将其导入到包含示例应用程序中所有 Material Design 代码的 `NgModule`（Angular 模块）中。

```typescript
import { MatSidenavModule } from '@angular/material/sidenav';
@NgModule({
declarations: [
// 为简洁起见，代码已移除
],
imports: [
MatSidenavModule,
],
exports: [
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```

清单 12-17 导入 Sidenav 模块

现在，`sidenav` 所需的模块已导入完毕，我们可以在 `SuperheroesMaterialDesignModule` 中创建一个组件来使用 `sidenav`。运行清单 12-18 中的 Angular CLI 命令。

```bash
ng g component superheroes-material-design/superhero-sidenav
```

清单 12-18 为超级英雄应用创建 sidenav 组件

该命令会创建 `SuperheroSidenavComponent`。它还会将该组件导入到 `SuperheroMaterialDesignModule` 并添加到 `declarations`（声明）中。该组件旨在用于 `SuperheroMaterialDesignModule`（Angular 模块）外部。因此，也要将该组件添加到 `exports`（导出）数组列表中。参考清单 12-19。

```typescript
import { MatSidenavModule } from '@angular/material/sidenav';
import { SuperheroSidenavComponent } from './superhero-sidenav/superhero-sidenav.component';
@NgModule({
declarations: [
SuperheroSidenavComponent,
// 为简洁起见，代码已移除
],
imports: [
MatSidenavModule,
],
exports: [
SuperheroSidenavComponent
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```

清单 12-19 从 `SuperheroesMaterialDesignModule` 导出 sidenav 组件

## 注意

考虑在生成组件时使用 Angular CLI 的 `--export` 选项。它会生成从 `SuperheroesMaterialDesignModule` 中声明并导出该组件的代码。参见清单 12-20 以了解包含的导出选项。如果在创建组件时未使用此选项，我们可以编辑 `superhero-material-design.module.ts` 将该组件添加到 `exports` 中。

```bash
ng g component superheroes-material-design/superhero-sidenav --export
```

清单 12-20 为超级英雄应用创建并导出 sidenav 组件

如图 12-5 所示，我们将在侧边导航栏中显示导航链接。在新创建的 `SuperheroSidenavComponent` 中，我们将导入并使用 `mat-sidenav` 组件。清单 12-21 将链接封装在 `mat-sidenav` 组件中。`<a>` 链接和 `<div>` 元素是侧边导航栏的内容。

```html
<!-- 清单 12-21 Sidenav Content -->
```

借助侧边导航栏，我们可以将清单 12-21 中的配置用作 `<mat-sidenav>` 组件的输入属性。

*   **`position`**：可选值为 `"start"` 和 `"end"`。默认值为 `"start"`，指页面左侧。我们可以将其更改为 `"end"`，用于页面右侧。图 12-5 显示侧边导航栏在右侧（`end`）。
*   **`mode`**：可选值为 `"over"`、`"push"` 和 `"side"`。图 12-x 中展示了 `"over"` 值的效果。图 12-x 还显示了 `"side"` 模式的侧边导航栏。
*   **`opened`**：我们可以将其值设置为 `true` 或 `false`。如果为 `true`，应用程序加载时侧边导航栏将处于打开状态。
*   **`open()`**：在组件上调用的函数，用于打开或隐藏侧边导航栏。
*   **`close()`**：在组件上调用的函数，用于关闭或隐藏侧边导航栏。

```html
<!-- 清单 12-22 Sidenav with Additional Configurations -->
```

图 12-6 显示了结果。我们还没有完成。仅添加清单 12-22 中的代码并不会显示该组件。我们需要将新创建的超级英雄侧边导航栏组件集成到应用程序中。

![../images/475625_1_En_12_Chapter/475625_1_En_12_Fig6_HTML.jpg](img/475625_1_En_12_Fig6_HTML.jpg)

图 12-6 右侧的侧边导航栏

## 为侧边导航栏组织示例应用程序

到目前为止，我们已经在 `SuperheroesMaterialDesignModule` 中创建了一个组件（`SuperheroSidenavComponent`）并使用了 `mat-sidenav` 组件。我们还没有在应用程序中使用新创建的组件。请记住，我们在清单 12-22 中导出了 `SuperheroSidenavComponent`。现在它可以供引用 `SuperheroesMaterialDesignModule` 的模块使用，即示例应用程序中的主模块（`AppModule`）。

`mat-sidenav` 是一个 Angular Material 组件，它必须是 `mat-sidenav-container` 的子组件。容器可以有两个子组件：侧边导航栏（`mat-sidenav`）和内容（`mat-sidenav-content`）。图 12-7 显示了根组件中应用程序级别的布局。

![../images/475625_1_En_12_Chapter/475625_1_En_12_Fig7_HTML.jpg](img/475625_1_En_12_Fig7_HTML.jpg)

图 12-7 组织侧边导航栏容器、内容和侧边导航栏

侧边导航栏容器是侧边导航栏实现的所有内容的父组件。用于 HTML 模板的组件选择器是 `mat-sidenav-container`。对于侧边导航栏内容组件，选择器是 `mat-sidenav-content`。对于侧边导航栏组件，选择器是 `mat-sidenav`。

## 注意

一个应用程序中只能有一个侧边导航栏。

*侧边导航栏内容*是应用程序的工作区。第 11 章描述了 `<router-outlet>` 如何在给定路由下加载应用程序的内容。对于大多数应用程序来说，它就是工作区。如果应用程序使用侧边导航栏，一种实现方法是将 `<router-outlet>` 封装在侧边导航栏内容中。

请记住，`<router-outlet>` 位于 `AppComponent` 上。我们可以在 `AppComponent` 中使用 `mat-sidenav-container`（父组件）和 `mat-sidenav-content`。然而，到目前为止，我们已经将所有 Angular Material 实现打包在 `SuperheroesMaterialDesignModule` 中。继续采用这种方法，我们可能希望避免直接在属于 `AppModule` 的 `AppComponent` 中使用 Angular Material 组件（`mat-sidenav-container` 和 `mat-sidenav-component`）。

## 背景与组件创建

`mat-sidenav` 在 `SuperheroSidenavComponent` 中被引用，而该组件是 `SuperheroesMaterialDesignModule` 的一部分。它已经是所需模块的一部分。

因此，让我们在 `SuperheroesMaterialDesignModule` 中创建两个新组件，它们直接引用侧边导航栏容器和侧边导航栏内容。使用清单 12-23 中的 Angular CLI 命令。

```
ng g component superheroes-material-design/superhero-sidenav-container
ng g component superheroes-material-design/superhero-sidenav-content
Listing 12-23
Generate Components for Sidenav Container and Content
```

## 使用容器组件

使用 `mat-sidenav-container` 包含在通过清单 12-24 中的命令创建的 `app-superhero-sidenav-container` 中。

```
Listing 12-24
Sidenav Container in app-superhero-sidenav-container
```

`<ng-content>` 包含子组件和 `app-superhero-sidenav-container` 的内容。`app-superhero-sidenav-container` 的所有内容都被转译到 `mat-sidenav-container` 下。

## 使用内容组件

`app-superhero-sidenav-content` 也采用类似的方法。参考清单 12-25。

```
Listing 12-25
Sidenav Content in app-superhero-sidenav-content
```

`mat-sidenav-content` 组件需要容器作为其直接父级。因此，我们添加了另一个 `mat-sidenav-container`。`app-superhero-content` 的子组件和内容被转译到清单 12-26 中的 `<ng-content>` 中。

## 最终布局

现在，我们已经准备好了所有组件来创建图 12-7 中演示的布局。参见 `app.component.html` 中的代码。参考清单 12-26。

```
Listing 12-26
AppComponent Code Resulting in Sidenav Layout
```

图 12-8 是布局中组件的表示。

![../images/475625_1_En_12_Chapter/475625_1_En_12_Fig8_HTML.jpg](img/475625_1_En_12_Fig8_HTML.jpg)

**Figure 12-8**

组织侧边导航栏容器、内容和侧边导航栏