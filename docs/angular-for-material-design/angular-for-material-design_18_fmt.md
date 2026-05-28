# 13. Material Design：布局

Angular Material 提供了有助于定位和布局内容的组件和指令。这些组件遵循 Material Design 规范，并提供了开箱即用的功能。

本章介绍了三个常用的组件，它们封装了内容、卡片、选项卡和一个带有可展开面板的折叠控件。卡片为单个实体提供视图。该实体可以是一个订单或客户。选项卡允许在实体之间进行切换，每个选项卡代表一个实体。带有展开面板的折叠控件用于显示项目列表。

## Material Design：卡片

卡片是一种 Material Design 结构，用于在视觉上将系统中一个实体的内容和操作整合在一起。

在示例应用中，我们使用了卡片，超级英雄就是一个实体。我们在卡片中显示关于超级英雄的信息。创建超级英雄的表单可以放在卡片上。图 13-1 展示了一张用于创建超级英雄的卡片。

一张卡片可以包含以下部分。

- **卡片标题**：卡片的页眉或标题。图 13-1 显示了标题 *Create a new superhero form.*（创建一个新的超级英雄表单）。

- **卡片副标题**：副标题提供关于卡片用途的简要描述性信息。图 13-1 描述了该页面的表单和用途。

- **内容**：视图或卡片的功能。

- **操作**：卡片内容的可能操作。此部分位于卡片底部。在示例中，操作包括创建超级英雄或重置表单。

- **页脚**：描述性文本、信息或警告消息可以放置在页脚。页脚是卡片底部的最后一个部分。

- **卡片图片**：图片和视频；提供有关卡片内容的信息。

![../images/475625_1_En_13_Chapter/475625_1_En_13_Fig1_HTML.jpg](img/475625_1_En_13_Fig1_HTML.jpg)

**图 13-1** 卡片上的创建超级英雄表单

## 开始使用

要使用 Angular Material 的卡片组件，需要导入包含该组件的模块。在清单 13-1 中，所有 Material Design 组件都包含在 `superheroes-material-design.module.ts` 中。

从 Angular Material 仓库中导入 `MatCardModule`。将其导入到包含示例应用程序中所有 Material Design 代码的 `NgModule`（Angular 模块）中。

```
import { MatCardModule } from '@angular/material/card';
// 为简洁起见，已删除部分代码
@NgModule({
declarations: [
// 为简洁起见，已删除部分代码
],
imports: [
MatCardModule,
],
exports: [
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
清单 13-1
导入 Angular Material 卡片模块
```

### 使用 Angular Material 卡片

现在我们已经导入了 Angular Material 卡片模块，用于提供卡片、卡片标题、内容和页脚的组件均可使用了。

在示例应用程序中，我们已经创建了一个包含表单的组件，用于创建新超级英雄。我们可以将此表单封装到一张卡片中。请参考清单 13-2。

```
1\. 
2\.  
3\.    
4\.      创建新超级英雄
5\.    
6\.    
7\.      系统中诞生了一位新的超级英雄
8\.    
9\.  
10\.  
11\.    
12\.      
13\.    
14\.  
15\.  
16\.     取消 
17\.     保存 
18\.  
19\.  
20\.    ∗ 所有超级英雄都会飞
21\. 
22\. 
清单 13-2
在卡片中创建超级英雄表单
```

以下是用于创建卡片的组件和指令。

- `<mat-card>` 是所有卡片内容的根组件。它包含子组件。

- `<mat-card-header>` 是卡片的顶部区域。它可以包含以下两个组件：标题和副标题。

- `<mat-card-title>` 是卡片或超级英雄表单的标题。

- `<mat-card-subtitle>` 是卡片或超级英雄表单的副标题/描述。

- `<mat-card-content>` 是卡片内容或超级英雄表单元素。

- `<mat-card-actions>` 是允许用户创建超级英雄或重置表单的按钮。

- `<mat-card-footer>` 是卡片底部的页脚文本。

`<mat-card-footer>` 有一个 `align` 属性。该值设置为 `"end"`。请参阅清单 13-2 中的第 19 行。操作按钮位于卡片的右侧。默认值为 `"start"`，即左对齐。图 13-2 显示了最终效果。

### 带图片的 Angular Material 卡片

卡片上的图片是向用户展示内容的一种有效方式。在图 13-2 中，超级英雄的个人资料以视觉冲击力强的方式呈现。我们在代码示例中修改了 `superhero-profile.component.html`，以卡片形式展示数据。类似于清单 13-3，我们在个人资料组件中添加了 `<mat-card>`、头部和标题。

使用以下指令在卡片上显示头像和图片。

- `mat-card-avatar`：该指令将头像定位在头部。在 `<mat-card-header>` 中添加一个图像元素和 `mat-card-avatar` 指令。

    在图 13-2 和清单 13-3 中，我们在图像元素上使用了 `mat-card-avatar` 指令。它被添加到 `<mat-card-header>` 中，以便在卡片头部显示头像，以及卡片标题和副标题。

    请参阅卡片头部中的第 2 到 6 行。有关 `mat-card-avatar` 指令的用法，请参见第 3 行。

- `mat-card-image`：该指令在卡片上放置一张大图，以提供内容的视觉描述。

    请参考清单 13-3（第 7 行）和图 13-2。我们在 `<img>` 元素上使用了 `mat-card-image` 指令，该元素位于卡片头部和卡片内容之间。这些指令会相应地定位和调整图像大小。它能完美地适配卡片内容。

    ![../images/475625_1_En_13_Chapter/475625_1_En_13_Fig2_HTML.jpg](img/475625_1_En_13_Fig2_HTML.jpg)

    图 13-2

    卡片上的蜘蛛侠个人资料

```
1\. 
2\.  
3\.    
4\.    {{ name }}
5\.    一位超级英雄，居住在{{ livesIn }}。 
6\.  
7\.  
8\.  
9\.    首次出现于 {{ firstAppearance }} 年
10\.    居住在 {{ livesIn }}
11\.    
12\.      {{ power }}
13\.    
14\.    
15\.      与超级英雄会面地址
16\.      
17\.        {{ address.firstLine }}
18\.      
19\.      
20\.        {{ address.city }}
21\.    
22\.    
23\.  
24\. 
清单 13-3
在超级英雄个人资料中使用 Material Design 卡片组件和指令
```

### 注意

为简单起见，图片 URL 是硬编码的。这些 URL 可以从 `superhero-profile.component.ts` 文件中的模型对象获取。

## Material Design：选项卡

选项卡通常用于组织页面上的多个视图。选项卡标题可以是文本、图标或两者兼有。选项卡一次仅显示一个活动视图（参见图 13-3）。

用于选项卡的 Angular Material 组件遵循控件的 Material Design 规范。它会用墨水条高亮显示当前活动选项卡。图 13-3 中的*超级英雄列表*在我们切换选项卡时带有动画效果。

### 注意

请记住，`BrowserAnimationsModule` 已导入到 `SuperheroesMaterialDesignModule` 中。我们可以通过切换到 `NoopAnimationModule` 来限制动画效果。

![../images/475625_1_En_13_Chapter/475625_1_En_13_Fig3_HTML.jpg](img/475625_1_En_13_Fig3_HTML.jpg)

图 13-3

Material Design 选项卡

## 开始使用

要使用 Angular Material 的标签页，需要导入包含该组件的模块。在清单 13-4 中，所有 Material Design 组件都封装在 `superheroes-material-design.module.ts` 中。

将 `MatTabsModule` 从 Angular Material 仓库导入到 `NgModule`（Angular 模块）中，该模块包含示例应用程序中的所有 Material Design 代码。

```typescript
import { MatTabsModule } from '@angular/material/tabs';
// 为简洁起见，已删除部分代码
@NgModule({
declarations: [
],
imports: [
// 为简洁起见，已删除部分代码
MatTabsModule,
],
exports: [],
providers: [HitCounter]
})
export class SuperheroesMaterialDesignModule { }
```
清单 13-4 导入标签页模块

要向示例应用程序添加标签页，可以考虑创建一个新组件。运行清单 13-5 中的 Angular CLI 命令，在 `Superheroes-material-design` 模块中创建一个组件。

```bash
ng g component superheroes-material-design/tab-sample
```
清单 13-5 为标签页创建新组件

清单 13-5 中的 Angular CLI 命令会更新 `superheroes-material-design` 模块中的 `declarations` 数组。该组件可在 `SuperheroesMaterialDesignModule` 中使用。我们利用 Angular CLI 自动生成的脚手架导入了许多组件。

然而，有时我们希望在 `SuperheroesMaterialDesignModule` 之外使用该组件。在标签页的场景中，我们在根组件 `AppComponent` 中引用了它，而根组件位于另一个模块——`AppModule` 中；因此，我们需要从 `SuperheroesMaterialDesign` 模块中导出它，这样我们就可以在当前模块之外使用该组件。清单 13-6 中的第 12 至 14 行从该模块中导出了一个或多个组件。第 2 行和第 5 至 7 行是在创建组件时由 Angular CLI 更新的。

```typescript
1\. import { MatTabsModule } from '@angular/material/tabs';
2\.    import { TabSampleComponent } from './tab-sample/tab-sample.component';
3\. // 为简洁起见，已删除部分代码
4\. @NgModule({
5\.  declarations: [
6\.             TabSampleComponent,
7\. ],
8\.  imports: [
9\.    // 为简洁起见，已删除部分代码
10\.    MatTabsModule,
11\.  ],
12\.  exports: [
13\.    // 为简洁起见，已删除部分代码
14\.          ,TabSampleComponent
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```
清单 13-6 导入标签页模块

### 使用 Angular Material 标签页

到目前为止，我们已经导入了使用标签页所需的模块，并创建了一个新组件（`TabSampleComponent`），可以在其中编写标签页代码。

接下来创建标签页。在 `tab-sample.component.html`（`TabSampleComponent` 的模板文件）中，使用 `<mat-tab-group>` 和 `<mat-tab>` 组件。`<mat-tab-group>` 组件封装了多个标签页。它是所有标签页的父组件。每个标签页由 `<mat-tab>` 表示。

清单 13-7 中的代码是 `tab-sample.component.html` 的内容。我们使用 `<mat-tab>` 组件创建了两个标签页，并将其作为 `<mat-tab-group>` 的子元素。

```
清单 13-7 使用标签页
```

列出超级英雄和创建超级英雄的组件是每个 `<mat-tab>` 内的子元素。第一个标签页显示超级英雄列表，第二个标签页显示创建超级英雄的组件。

注意 `<mat-tab>` 上的 `*label*` 属性。输入到标签中的文本即为标签页标题（见图 13-3）。

到目前为止，在示例应用程序中，我们为标签页示例创建了一个新组件，并在其下创建了两个标签页。该组件已从 `superhero-material-design` 模块中导出。但它还未在任何地方被使用。考虑在根组件 `app.component.html` 中使用它（见清单 13-8）。

```
清单 13-8 根组件 AppComponent 引用标签页
```

### 注意

在此示例中，我们使用标签页代替左侧导航和工作区。`app-tab-sample` 是 `TabSampleComponent` 的选择器，因此在 HTML 模板中使用它。

虽然我们使用 `label` 属性作为文本标签（见清单 13-9），但如果要在标签页标题中包含图标等富文本，请考虑使用 `mat-tab-label` 指令。清单 13-9 使用了带有 `<mat-icon>` 的 `<ng-template>`。请参见第 3 至 6 行和第 9 至 11 行。

```html
1\.  
2\.    
3\.      
4\.             list Superheroes
5\.          
6\.      
7\.    
8\.    
9\.        
10\.                         create Add Superhero
11\.                   
12\.        
13\.    
14\.  
```
清单 13-9 带有富文本的标签页标题

图 13-4 显示了结果。

![../images/475625_1_En_13_Chapter/475625_1_En_13_Fig4_HTML.jpg](img/475625_1_En_13_Fig4_HTML.jpg)

图 13-4 标签页标题的富文本

### 标签页与路由集成

我们创建了两个标签页。它们加载两个不同的组件或视图，但不会更新路由。当用户切换标签页时，URL 不会改变。然而，我们可能需要路由集成，让用户能够为某个标签页添加书签。此外，如果标签页数量很大，将每个标签页映射到一个路由是一个好做法。

对于 Angular 路由集成，请参考清单 13-10，我们修改了 `TabSampleComponent` 模板以使用以下指令。

- `mat-tab-nav-bar`：创建一个包含路由链接的标签组。用于封装作为路由链接的标签页的父组件上。

- `mat-tab-link`：一个带有标签页视图的路由链接。将 `mat-tab-link` 与 `routerLink` 一起使用。

```
Create

List (Order Descending)

List (Order Ascending)
```
清单 13-10 标签页与路由集成

注意锚元素上的 `routerLink` 指令。当用户切换标签页时，它会更新 `AppComponent` 中的 `<router-outlet>`。图 13-5 显示了结果。注意 URL 反映了所选中的标签页。

![../images/475625_1_En_13_Chapter/475625_1_En_13_Fig5_HTML.jpg](img/475625_1_En_13_Fig5_HTML.jpg)

图 13-5 与路由集成的标签页

要使路由工作，需要导入来自 `@angular/router` 的 `RouterModule`。请记住，在第 11 章中，我们使用 `app-routing.module` 来处理路由逻辑。

清单 13-11 使用了路由。从 `app-routing.module.ts` 中导入 `AppRoutingModule`。在 `SuperheroesMaterialDesignModule` 的 `imports` 列表中，添加 `AppRoutingModule`。

# 扩展面板

带有手风琴效果的 Angular Material 扩展面板允许以简洁的方式显示长列表实体。在大型列表中，用户可以折叠许多项目，只展开她希望聚焦的实体。其余的数据元素被折叠并隐藏，使视图易于理解。

图 13-6 显示了手风琴和扩展面板的各个方面。手风琴包含一个扩展面板列表。

![../images/475625_1_En_13_Chapter/475625_1_En_13_Fig6_HTML.jpg](img/475625_1_En_13_Fig6_HTML.jpg)

图 13-6 扩展面板

## 开始使用

要使用 Angular Material 的可折叠面板，需导入包含该组件的模块。在代码清单 13-12 中，所有 Material Design 组件都封装在 `superheroes-material-design.module.ts` 中。

从 Angular Material 仓库中导入 `MatCardModule` 到 `NgModule`（Angular 模块）中，该模块包含了示例应用中所有 Material Design 代码。

```typescript
import { AppRoutingModule } from '../app-routing.module';
// 为简洁起见，已删除部分代码
@NgModule({
declarations: [
// 为简洁起见，已删除部分代码
],
imports: [
AppRoutingModule,
],
exports: [/∗ 为简洁起见，已删除部分代码 ∗/ ],
providers:[ /∗ 为简洁起见，已删除部分代码 ∗/],
entryComponents: [/∗ 为简洁起见，已删除部分代码 ∗/]
})
export class SuperheroesMaterialDesignModule { }
```

清单 13-11 为标签页与路由集成导入应用程序路由模块

```typescript
import { MatExpansionModule } from '@angular/material/expansion';
// 为简洁起见，省略部分代码
@NgModule({
declarations: [
// 为简洁起见，省略部分代码
],
imports: [
MatExpansionModule,
],
exports: [
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```

代码清单 13-12 导入 Angular Material 可折叠面板

要向示例应用添加可折叠面板，请考虑创建一个新组件。运行代码清单 13-13 中的 Angular CLI 命令，在 `Superheroes-material-design` 模块中创建一个组件。

```bash
ng g component superheroes-material-design/superheroes-expandable-list
```

代码清单 13-13 为可折叠面板创建新组件

Angular CLI 会更新 `superheroes-material-design` 模块中的 `declarations` 数组。我们需要它来引用路由器模块（`app-routing.module.ts`）。我们预计会在创建并声明该组件的 `SuperheroesMaterialDesignModule` 模块外部使用它，因此将其从模块中导出（参见代码清单 13-14）。

```typescript
import { MatExpansionModule } from '@angular/material/expansion';
import { SuperheroesExpandableListComponent } from './superheroes-expandable-list/superheroes-expandable-list.component';
// 为简洁起见，省略部分代码
@NgModule({
declarations: [
SuperheroesExpandableListComponent
// 为简洁起见，省略部分代码
],
imports: [
MatExpansionModule,
],
exports: [
SuperheroesExpandableListComponent
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```

代码清单 13-14 导入 Angular Material 可折叠面板

要通过路由显示该组件，请更新路由器配置。在代码清单 13-15 中，该配置位于 `app-routing.module.ts` 中。

```typescript
import { SuperheroesExpandableListComponent } from './superheroes-material-design/superheroes-expandable-list/superheroes-expandable-list.component';
const routes: Routes = [
{
path: "heroes-accordion",
component: SuperheroesExpandableListComponent
},
// 为简洁起见，省略部分代码
];
@NgModule({
imports: [RouterModule.forRoot(routes)],
exports: [RouterModule]
})
export class AppRoutingModule { }
```

代码清单 13-15 可折叠面板的路由器配置

要查看组件的实际效果，请导航到新配置的 URL `/heroes-accordion`。

### 使用可折叠面板

现在，所需模块已导入，示例应用也已设置好。要使用可折叠面板，请考虑以下指令。

*   `mat-accordion`：使用手风琴作为可折叠面板列表的根组件。

*   `mat-expansion-panel`：手风琴下的每个可展开区域都是一个可折叠面板。它是手风琴的子组件。面板可以处于两种状态之一：展开或折叠。

*   `mat-expansion-panel-header`：头部是可折叠面板的标题部分。即使在折叠状态下，此部分也始终显示有关该面板的最少信息。通常，单击头部区域会展开以显示有关该面板的更多信息。它是 `mat-expansion-panel` 的子组件（参见图 13-6）。

*   `mat-panel-title`：面板的标题文本或部分。它是 `mat-expansion-panel-header` 的子组件。参见图 13-6。

*   `mat-panel-description`：提供关于该面板的描述性信息。它是 `mat-expansion-panel-header` 的子组件（参见图 13-6）。

*   `mat-action-row`：操作通常是按钮或链接，用于对面板或面板中的实体执行操作。按钮在展开状态下显示，在面板折叠时隐藏。它是 `mat-expansion-panel` 的子组件。

*   `MatExpansionPanelContent`：通常，手风琴下的整个面板列表会预先加载。要在 *点击展开* 时才延迟加载面板，请使用 `MatExpansionPanelContent` 指令。

代码清单 13-16 是新建的 `superheroes-expandable-list.component` 中使用的模板。

```html
1\. 
2\.  
3\.    
4\.      
5\.        {{ hero.name }}
6\.      
7\.      
8\.        {{ hero.details }}
9\.      
10\.    
11\.    Lives in {{hero.country}}
12\.    
13\.      Superhero
14\.      
15\.        {{ power }}&nbsp;
16\.      
17\.    
18\.    
19\.        Likes to eat
20\.        
21\.          {{ food }}
22\.        
23\.      
24\.    
25\.         Fly 
26\.         Shoot lazers 
27\.    
28\.  
29\. 
```

代码清单 13-16 使用 Material Design 可折叠面板

请注意第 2 行可折叠面板中的 `*ngFor`。我们遍历超级英雄列表。代码清单 13-17 是 TypeScript 文件组件，其中包含一个模拟英雄对象列表。

```
### 代码清单 13-17 包含已定义英雄对象的 TypeScript 文件组件

```typescript
import { Superhero } from '../models/superhero';
@Component({ /* 为简洁起见，省略部分代码 */ })
export class SuperheroesExpandableListComponent implements OnInit {
private heroes: Array = [
{
name: "Chhotta Bheem",
email: "ChhottaBheem@angularsample.com",
details: "A hero in Dholakpur village",
country: "India",
cardImage: "spiderman.jpg",
specialPowers: ["is strong"],
favFood: ["Laddu"],
isExpanded: true,
},
// 为简洁起见，省略部分代码
];
constructor() { }
ngOnInit() {}
}
```

每个超级英雄都显示在一个单独的 `mat-expansion-panel` 元素中。这与早期示例中的列表屏幕类似，区别在于可折叠面板允许用户专注于其中一行以获取更多信息（通过仅展开一个项目）。

通常，用户单击面板即可展开。要默认显示已展开的面板之一，请使用 `expanded` 输入属性并将其值设置为 `true`（参见代码清单 13-18 的第 2 行）。

### 代码清单 13-18 默认展开面板

```
1\. 
2\.   
3\.    
4\.      
5\.    
6\.      
7\.      
8\.      
9\.      
10\. 
```

我们使用数据绑定在加载时展开面板。手风琴只允许其中一个打开。当另一个面板展开时，已打开的项目会折叠。

在代码清单 13-19 中，预期只有一个项目的 `isExpanded` 为 `true`。它是英雄对象的一部分，该对象是 `heroes` 数组中的一个项目。如果有多个对象的 `isExpanded` 为 `true`，则以最后一个值为准。

要允许一次展开多个项目，请在 `mat-accordion` 上使用 `multi` 输入属性。代码清单 13-19 显示加载时所有面板都处于打开状态。请参见第 1 行和第 2 行中突出显示的代码。

### 代码清单 13-19 所有面板均已展开

```
1\. 
2\.   
3\.    
4\.      
5\.    
6\.      
7\.      
8\.      
9\.      
10\. 
```

## 结论

本章讨论了三个 Angular Material 组件：卡片、选项卡以及带有可折叠面板的手风琴。Angular Material 卡片展示一个实体，通过标题（位于页眉内）、内容、页脚和操作进行分类。

本章还介绍了导入 Angular Material 选项卡模块的方法。我们使用 `Angular CLI` 创建了一个单独的组件，该组件为创建组件和超级英雄列表显示了选项卡。对可折叠面板和手风琴进行了解释。该组件显示了一个可折叠或可展开的超级英雄列表，具体取决于用户的点击操作。

## 练习

在恐龙应用中，创建一个新组件来展示恐龙列表。使用展开面板作为列表容器，并在加载时展开列表中的第一个项目。

创建一个新的标签页组件。将新创建的恐龙列表作为第一个标签页。另外创建显示添加恐龙和恐龙详情组件的标签页。
```