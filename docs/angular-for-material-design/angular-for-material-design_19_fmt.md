# 14. Material Design：使用列表

在用户界面中展示数据集合是常见场景，例如用户列表、订单列表或系统中其他实体列表。在我们构建的示例应用中，这是一个超级英雄列表。本章将介绍如何使用 Angular Material 列表和网格列表来展示数据集合。

本章从 Material Design 列表开始，提供关于导入所需模块、指令和组件的说明，并讨论如何使用 Angular Material 组件构建不同变体。

接下来，本章介绍 Material Design 网格列表，从不同视角展示数据集合。它将内容放置于二维列表排列的磁贴中，并描述如何使用 Angular Material 指令和组件构建网格列表。

与前面章节类似，我们将对示例应用进行增强。

## Material Design 列表

我们首先介绍 Angular Material 列表指令和组件。列表可以展示详细信息，也可以保持简约风格。本章本节将解释如何构建列表界面，包括展示整体信息或仅显示可导航至详情页面的标题等变体。

我们将从入门指导开始，更新示例应用为创建列表界面做准备。接着构建显示超级英雄列表的界面（见图 14-1）。然后修改组件，将列表项变为可导航至详情页的按钮。当需要展示大量数据时，这种方法非常有用。在章节末尾，我们将展示允许用户选择列表中多个项目的示例，可对选中项执行批量操作（如编辑或删除）。

图 14-1 是一个示例列表。

![../images/475625_1_En_14_Chapter/475625_1_En_14_Fig1_HTML.jpg](img/475625_1_En_14_Fig1_HTML.jpg)

图 14-1 Material Design 列表

### 入门

要使用 Angular Material 的列表功能，需要导入包含组件和指令的模块。在代码清单 14-1 中，所有 Material Design 组件都封装在`superheroes-material-design.module.ts`中。

从 Angular Material 仓库导入`MatListModule`。将其导入到`NgModule`（Angular 模块）中，涵盖示例应用中所有 Material Design 代码。

```
import { MatListModule } from '@angular/material/list';
// 为简洁起见，省略了部分代码
@NgModule({
declarations: [
// 为简洁起见，省略了部分代码
],
imports: [
MatListModule,
],
exports: [
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```

**代码清单 14-1** 导入 Angular Material 列表模块

导入 Material Design 列表模块后，即可使用列表组件。为了展示列表组件，创建一个新的示例组件来显示超级英雄列表。我们在前面章节中已经创建过一个列表组件，但当时使用的是卡片列表来展示超级英雄。为了真正使用列表功能，我们将创建另一个组件，在本示例中命名为`superheroes-new-list`。

#### 更新超级英雄示例应用

要使用 Angular CLI 创建新组件，请运行代码清单 14-2 中的命令。

```
ng g component superheroes-material-design/superhero-new-list
```

**代码清单 14-2** 为 Angular Material 列表创建超级英雄列表组件

该命令会更新`superheroes-material-design-module`。在组件名称前，我们使用了模块文件夹名称：`superheroes-material-design`。该命令会生成指定名称的新组件并添加声明。我们需要在超级英雄 Material Design 模块外部使用此组件，因此将其添加到`export`数组中，如代码清单 14-3 所示。

```
import { MatListModule } from '@angular/material/list';
import { SuperheroNewListComponent } from './superhero-new-list/superhero-new-list.component';
// 为简洁起见，省略了部分代码
@NgModule({
declarations: [
SuperheroNewListComponent
// 为简洁起见，省略了部分代码
],
imports: [
MatListModule,
],
exports: [
SuperheroNewListComponent,
// 为简洁起见，省略了部分代码
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```

**代码清单 14-3** 声明并导出列表的新示例组件

生成组件时，可以考虑使用 Angular CLI 的`--export`选项。它会生成声明并从`SuperheroesMaterialDesignModule`导出组件的代码。代码清单 14-3 包含了`export`选项。两种方式都会得到代码清单 14-4 的结果。

```
ng g component superheroes-material-design/superhero-new-list --export
```

**代码清单 14-4** 创建从模块导出的超级英雄列表组件

要在特定路由下显示新创建的组件，请考虑创建新路由。路由配置位于`app-routing.module.ts`中。更新配置以使用超级英雄 Material Design 模块中新导出的组件，参见代码清单 14-5 的第 7 和 8 行。

```
1\. import { SuperheroNewListComponent } from './superheroes-material-design/superhero-new-list/superhero-new-list.component';
2\. const routes: Routes = [
3\.  {
4\.    path: "heroes-accordion",
5\.    component: SuperheroesExpandableListComponent
6\.  },{
7\.    path: "hero-list",
8\.    component: SuperheroNewListComponent
9\.   },// 为简洁起见，省略了其余路由配置
10\. ];
11\. @NgModule({
12\.  imports: [RouterModule.forRoot(routes)],
13\.  exports: [RouterModule]
14\. })
15\. export class AppRoutingModule { }
```

**代码清单 14-5** 显示新列表组件的路由配置

### 说明

`App-routing`模块并未直接导入超级英雄 Material Design 模块。在示例应用中，`AppModule`导入了`App-Routing`模块和超级英雄 Material Design 模块。因此，即使未直接导入组件，导出的模块也可用于路由配置。

导航到新路由即可看到空组件（如图 14-2 所示）。代码清单 14-5 中配置的路径（路由）是`hero-list`。我们将使用此组件，配合 Material Design 列表组件来构建超级英雄列表。

![../images/475625_1_En_14_Chapter/475625_1_En_14_Fig2_HTML.jpg](img/475625_1_En_14_Fig2_HTML.jpg)

图 14-2 空的超级英雄列表组件

### 使用 Material Design 列表组件

现在，我们更新组件，创建一个超级英雄列表。请参考以下 Angular Material 组件和指令列表，来创建一个 Material Design 列表。

- `mat-list`：`mat-list` 组件是列表中所有项目的容器。

- `mat-list-item`：为每个列表项使用 `mat-list-item`。在我们的示例（见图 14-1）中，每个列表项代表一位超级英雄。

- `matLine`：当列表中有多个项目时，使用 `MatLine` 指令将 HTML 元素分割成单独的行。如果每个列表项的信息只显示在一行中，则不需要此指令。

- 在图 14-1 中，每位超级英雄（一个列表项）包含五行信息，包括姓名、英雄的家乡、喜爱的食物等等。因此，我们在清单 14-5 中使用了该指令。

- `matListAvatar`：使用该指令在列表中显示一个头像图片来代表该行项目。通常，该指令用于图像元素。在清单 14-5 中，该指令将图像适配到行项目中，并将其渲染为头像（圆形图片），如图 14-1 所示。

### 注意

所有这些组件和指令都属于我们之前导入的 `MatListModule` Angular 模块。

在清单 14-5 中，`mat-list-item` 正在遍历英雄列表。请参见清单 14-7 中的第四行。它创建的项目数量与 `heroes` 数组中的项目数量相同。`heroes` 数组中包含模拟数据。请注意，清单 14-6 中也相同。

```
{{ hero.name }}
{{ hero.details }}
专长是 {{ hero.specialPowers[0] }}
超级英雄喜欢吃 {{ f }}
居住在 {{ hero.country }}。联系超级英雄请发邮件至 {{ hero.email }}
```

清单 14-6

使用 Material Design 列表组件显示英雄列表

清单 14-7 是 TypeScript 类组件，其中包含了超级英雄的模拟数据。`Superhero` 是一个从 `models/superhero` 文件夹导入的类。`heroes` 类属性在 HTML 模板的 `ngFor` 迭代器中使用。

```
@Component({
  // 为简洁起见，已删除代码
})
export class SuperheroNewListComponent implements OnInit {
  public heroes: Array = [
    {
      name: '小贝汉',
      email: 'ChhottaBheem@angularsample.com',
      details: '多拉克普尔村的一位英雄',
      country: '印度',
      cardImage: '/assets/chhottabheem.png',
      specialPowers: ['强壮'],
      favFood: ['拉杜']
    },
    {
      name: '蜘蛛侠',
      // 为简洁起见，已删除代码
    },
    {
      name: '蝙蝠侠',
      // 为简洁起见，已删除代码
    }
  ];
  constructor() { }
  ngOnInit() { }
}
```

清单 14-7

包含超级英雄模拟数据的 TypeScript 代码组件

## 点击超级英雄后导航到详细信息

一种用户体验范式是在 Material Design 列表中显示项目列表。用户通过点击，可以导航到一个信息屏幕，该屏幕显示所选项目的更多信息。让我们修改上一节构建的列表组件。

使用 `mat-nav-list` 组件，该组件将项目的视图更新为链接。在图 14-3 中，鼠标悬停在其上的列表项会被高亮显示。一旦用户点击它，Material Design 的涟漪效果类似于 Material Design 按钮的效果。

![../images/475625_1_En_14_Chapter/475625_1_En_14_Fig3_HTML.jpg](img/475625_1_En_14_Fig3_HTML.jpg)

图 14-3

Material Design 导航列表

清单 14-8 是一个导航到信息屏幕的列表。我们可以在每个行项目中显示部分信息。最好不要显示太多行数据。在本示例中，我们只包含超级英雄的名字。

```
<a mat-list-item routerLink="/hero/{{ hero.name }}">
  {{ hero.name }}
</a>
```

清单 14-8

导航列表

与清单 14-7 不同，这里我们使用锚点元素而不是 `div`。`<a>` 元素允许您使用 `routerLink` 导航到信息屏幕。导航构建的 URL 路径为：`/hero/hero-name`。例如，用户点击后会导航到 `/hero/spiderman`。

### 注意

在 `<a>` 元素上添加 `mat-list-item` 指令是为了更好的对齐和间距。它有助于正确定位两个元素：头像和链接文本（超级英雄姓名）。

## 使用 Material Design 的操作列表

如前所述，此示例中的每个列表项的行为都像一个按钮。在示例中，我们将其用于导航。根据用例，我们可以将点击处理器用于任何其他操作。例如，如果信息面板与列表屏幕在同一页面上，我们可以使用所选超级英雄的数据更新该面板。这不需要导航到新的路由。

对于操作列表，最好使用 `mat-action-list` 组件（而不是 `mat-nav-list`）。清单 14-9 使用点击事件调用 TypeScript 类组件上的一个函数。它将选中的英雄对象作为输入参数传递给该函数。

```
<a mat-list-item (click)="listItemSelected(hero)">
  {{ hero.name }}
</a>
```

清单 14-9

带点击处理器的列表

清单 14-10 记录选中的英雄对象。如果信息面板存在于同一页面，我们可以使用该对象来更新其数据绑定。

```
listItemSelected(hero) {
  console.log(hero);
  // 用于更新数据绑定和详细信息视图的代码写在这里。
}
```

清单 14-10

导航列表处理器函数

结果如图 14-4 所示。

![../images/475625_1_En_14_Chapter/475625_1_En_14_Fig4_HTML.jpg](img/475625_1_En_14_Fig4_HTML.jpg)

图 14-4

处理器函数将选中的英雄对象记录到控制台

## 使用 Material Design 的选择列表

选择列表允许用户选择一个或多个元素。这在需要对多个项目执行批量操作时非常有用。批量操作可以是删除、移动到不同类别（批量更新）等（参见图 14-5）。

![../images/475625_1_En_14_Chapter/475625_1_En_14_Fig5_HTML.jpg](img/475625_1_En_14_Fig5_HTML.jpg)

图 14-5

选择列表

使用以下组件构建选择列表。

- 请参考清单 14-11。

- `mat-selection-list`：`mat-selection-list` 组件是所有列表选项的容器。

- `mat-list-option`：为每个列表选项（列表中的一行）使用 `mat-list-option`。

```
<mat-selection-list [(ngModel)]="selectedOptions">
  <mat-list-option *ngFor="let hero of heroes" [value]="hero.name">
    {{ hero.name }}
  </mat-list-option>
</mat-selection-list>
```

清单 14-11

使用 Material Design 的选择列表

`mat-selection-list` 包含所有选项（行）。`mat-list-option` 组件渲染每个列表选项。

`mat-selection-list` 使用 `selectionChange` 输出事件处理器，因为选项的选中或取消选中状态会发生变化。它有助于跟踪选中和未选中的项目（参见清单 14-12）。

```
<mat-selection-list (selectionChange)="selectionChangeHandler($event)" [(ngModel)]="selectedOptions">
</mat-selection-list>
```

清单 14-12

用于变更的输出事件处理器

请参考清单 14-13 中的 `selectionChangeHandler`。

```
selectionChangeHandler(event: MatSelectionListChange) {
  console.log(event.option.value, event.option.selected);
}
```

清单 14-13

输出事件处理器定义

这里记录了选中项目的值以及选中状态（选中或未选中）。结果如图 14-6 所示。控制台日志显示，小贝汉首先被选中，最后又被取消选中。

![../images/475625_1_En_14_Chapter/475625_1_En_14_Fig6_HTML.jpg](img/475625_1_En_14_Fig6_HTML.jpg)

图 14-6

控制台上记录的选中状态

## 网格列表

我们目前所见的列表仅是数据集合的简单表示形式。而网格列表则更进一步，它将磁贴排列在二维矩阵中（见图 14-7）。每个磁贴都包含内容，可以是图片、系统实体的信息、用户、订单或超级英雄。在示例应用中，我们展示了采用网格列表布局的 Material Design 卡片。

下一节将从入门指南开始，并更新示例应用以创建一个新的组件，该组件以网格列表形式展示超级英雄卡片。随后，将介绍用于构建网格列表的组件和指令。

![../images/475625_1_En_14_Chapter/475625_1_En_14_Fig7_HTML.jpg](img/475625_1_En_14_Fig7_HTML.jpg)

**图 14-7** 一个示例网格列表

## 入门指南

要使用 Angular Material 的网格列表，需要导入包含相关组件和指令的模块。在代码清单 14-14 中，`superheroes-material-design.module.ts` 包含了所有 Material Design 组件。

从 Angular Material 仓库中导入 `MatGridListModule`，并将其导入 `NgModule`（Angular 模块），该模块包含了示例应用中的所有 Material Design 代码。

```typescript
import { MatGridListModule } from '@angular/material/list';
// 为简洁起见省略了部分代码
@NgModule({
declarations: [
// 为简洁起见省略了部分代码
],
imports: [
MatGridListModule,
],
exports: [
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```

**代码清单 14-14** 导入 Angular Material 网格列表模块

现在 Material Design 网格列表模块已导入，我们就可以使用网格列表组件了。为了展示该组件，创建一个新的示例组件，用于显示超级英雄列表。

### 更新超级英雄示例应用

要使用 Angular CLI 创建新组件，请运行代码清单 14-15 中的命令。

```bash
ng g component superheroes-material-design/superhero-grid-list
```

**代码清单 14-15** 创建超级英雄网格列表组件

该命令会更新 `superheroes-material-design-module`。在组件名称前，我们使用了模块文件夹名称 `superheroes-material-design`。该命令会生成一个指定名称的新组件，并添加声明。我们需要在超级英雄 Material Design 模块外部使用此组件，因此需要将其添加到导出数组中（见代码清单 14-16）。

```typescript
import { MatGridListModule } from '@angular/material/list';
import { SuperheroGridListComponent } from './superhero-grid-list/superhero-grid-list.component';
// 为简洁起见省略了部分代码
@NgModule({
declarations: [
SuperheroGridListComponent
// 为简洁起见省略了部分代码
],
imports: [
MatListModule,
],
exports: [
SuperheroGridListComponent,
// 为简洁起见省略了部分代码
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```

**代码清单 14-16** 声明并导出用于列表的新示例组件

在生成组件时，建议使用 Angular CLI 的 `--export` 选项。它会生成从 `SuperheroesMaterialDesignModule` 声明并导出该组件的代码。代码清单 14-17 包含了此导出选项。

```bash
ng g component superheroes-material-design/superhero-grid-list --export
```

**代码清单 14-17** 创建并导出超级英雄网格列表组件

要在特定路由下展示新创建的组件，可以考虑创建一条新路由。路由配置在 `app-routing.module.ts` 中。请更新配置，以使用从超级英雄 Material Design 模块中新导出的组件（见代码清单 14-18）。

> **注意：** `App-routing.module` 不会直接导入 `SuperheroMaterialDesignModule`。在示例应用中，`AppModule` 导入了 `App-Routing.module` 和 `SuperheroMaterialDesignModule`。因此，导出的模块即使在路由配置中未直接导入该组件，也可供路由配置使用。

```typescript
import { SuperheroGridListComponent } from './superheroes-material-design/superhero-grid-list/superhero-grid-list.component';
const routes: Routes = [
{
path: "heroes-accordion",
component: SuperheroesExpandableListComponent
},
{
path: "hero-grid-list",
component: SuperheroGridListComponent
}, // 为简洁起见省略了其余路由配置
];
@NgModule({
imports: [RouterModule.forRoot(routes)],
exports: [RouterModule]
})
export class AppRoutingModule { }
```

**代码清单 14-18** 用于显示网格列表组件的路由配置

导航到新路由后，会看到一个空组件。在代码清单 14-18 中，配置的路径（路由）是 `hero-list`。其 URL 如图 14-8 所示。

我们将使用此组件，结合 Material Design 网格列表功能，构建一个超级英雄网格列表。

![../images/475625_1_En_14_Chapter/475625_1_En_14_Fig8_HTML.jpg](img/475625_1_En_14_Fig8_HTML.jpg)

**图 14-8** 空的超级英雄列表组件

## 使用 Material Design 网格列表组件

现在让我们创建一个类似于图 14-8 的网格列表。使用以下组件和指令列表来构建 Material Design 网格列表。

- **`mat-grid-list`**：用于封装磁贴（网格中的项目）。该组件根据输入的参数提供布局。请考虑以下输入属性。
    - **`cols`**：设置网格列表的列数。
    - **`rowHeight` – 比例**：设置行高。可以按比例提供值（例如 `4:3`、`16:9`、`4:5`）。
    - **`rowHeight` – 固定值**：使用 `px`、`em` 或 `rem` 设置固定的行高。默认使用像素单位。
    - **`rowHeight` – 自适应**：根据网格行之间可用的空间自动调整网格高度。
    - **`gutterSize`**：间距指磁贴之间的空间。默认情况下，磁贴之间的间距为 `1px`。你可以配置其他值。

### 注意

网格列表中的列通过 `cols` 进行配置；而行则取决于数据和列表中的项目数量。这一点不可配置。

- `mat-grid-tile`：网格中的每一项都由 `mat-grid-tile` 组件定义。你可以为每个磁贴添加额外的输入参数。
- `colspan`：网格在行列矩阵中均匀分布。你可以选择一个磁贴使其跨越多列。使用 `colspan` 属性来设置值。该值应小于或等于总列数。
- `rowspan`：你可以选择一个磁贴使其跨越多行。使用 `rowspan` 属性来设置值。与列跨度不同，磁贴可跨越的行数没有限制。
- `mat-grid-tile-header`：每个网格磁贴可以拥有可选的标题文本和内容，这些内容封装在 `mat-grid-tile-header` 中。
- `mat-grid-tile-footer`：每个网格磁贴可以拥有可选的页脚文本和内容，这些内容封装在 `mat-grid-tile-footer` 中。

清单 14-19 展示了作为磁贴的超级英雄资料卡片。每个磁贴显示一张超级英雄卡片。这些卡片根据网格列表的配置进行布局。

```
1.  
2.  
3.     
10.    
11.  
12. 
清单 14-19
超级英雄的示例网格列表
```

清单 14-19 创建了一个包含三列的网格。参见第 1 行，`cols` 属性的值为 3。它会根据磁贴数量动态创建行。如果有 12 个超级英雄，每行放置三个磁贴，则会有四行。第 2 行使用 `*ngFor` 遍历数组以渲染多个 `mat-grid-tile` 组件。

我们配置了 4:3 的行高（参见第 1 行的 `rowHeight` 属性）。通常，这取决于磁贴中的内容。图 14-9 展示了磁贴中的卡片。因此，行高比例取决于卡片的宽度和高度。

我们将网格间距设置为任意值 3px。如前所述，这是一个可选值。默认情况下，该值设置为 1px。

迭代器 `ngFor` 会遍历所有超级英雄。它会渲染与超级英雄数量相同的 `mat-grid-tiles`。第 2 行中用于行跨度与列跨度属性的表达式 `"i === 0 ? 2 : 1"` 仅作演示之用。对于第一个磁贴，我们将行跨度和列跨度均设置为 2。第一个磁贴跨越两列和两行。

在每个 `grid-list-tile` 内部，我们展示一张超级英雄卡片。该示例使用了 `app-superhero-profile` 组件，该组件以 Material Design 卡片的形式展示超级英雄数据。参见清单 14-19 的第 3 至 10 行。

结果如图 14-9 所示。

![`../images/475625_1_En_14_Chapter/475625_1_En_14_Fig9_HTML.jpg`](img/475625_1_En_14_Fig9_HTML.jpg)

`图 14-9` 超级英雄网格列表

## 结论

本章讲述了如何在视图中展示成组的项目和数据。它使用了两个 Angular Material 概念：列表和网格列表。

列表是集合的一种简化表现形式。本章更新了超级英雄示例应用程序，并使用 Angular Material 组件和指令构建了一个列表。它展示了列表的三种变体：包含多行数据的超级英雄（或系统中任何实体）详细视图、允许单击导航到不同屏幕的简约视图，以及允许选择列表中一个或多个项目以执行批量操作（如编辑或删除）的第三种变体。编辑或删除操作不在本章讨论范围内。

本章还涵盖了网格列表，更新了超级英雄示例应用程序以使用该新组件。

## 练习

在恐龙应用程序中，创建一个新组件，以网格列表形式展示一组恐龙。收集八种恐龙的图片和数据。在网格列表的每个磁贴中显示恐龙信息。你也可以选择性地使用另一个组件（例如卡片）来显示恐龙数据。根据恐龙图片大小和数据，增减每个网格磁贴的行跨度和列跨度。