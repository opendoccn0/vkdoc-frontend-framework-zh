# 3. 模块

本章将介绍 JavaScript 和 Angular 中的模块系统。模块对于 Angular 代码的组织和代码的逻辑分组至关重要，同时也负责管理依赖关系。一个应用程序包含众多文件、类、函数等。没有任何代码是孤立运行或无需与其他代码单元集成的。类中的方法会调用另一个方法，从而产生依赖关系。模块系统正是用于管理这个依赖树的。

所有现代 JavaScript 应用程序都使用 ES6（也称为 ES2015）中引入的模块系统。Angular 应用程序也使用它；然而，Angular 也使用其自身的模块系统。本章将对这两种模块进行说明。

- **JavaScript 模块系统** 用于对 JavaScript 函数、类、常量等进行分组。
- **Angular 模块** 是 Angular 组件、指令、服务等的容器。你可以在模块中创建代码单元的逻辑分组，并通过 Angular 的依赖注入来使用它们。Angular 模块系统是在 JavaScript 模块的基础上额外使用的。

图 3-1 是模块的直观示意图。

### 注意

JavaScript 从 ECMA Script 2015 (ES6) 开始拥有自己的模块系统。早期，JavaScript 使用像 `RequireJS` 这样的自定义库来实现模块。然而，在本书中，我们将使用 TypeScript。它沿用了 ES6 中引入的模块概念。为了本章的目的，我们将它们称为 JavaScript 模块。

![../images/475625_1_En_3_Chapter/475625_1_En_3_Fig1_HTML.jpg](img/475625_1_En_3_Fig1_HTML.jpg)

**图 3-1** 模块系统

## JavaScript 模块

JavaScript 模块创建了 JavaScript/TypeScript 类、函数、常量等的逻辑分组。代码清单 3-1 来自超级英雄示例应用程序。它从几个模块中导入了类。

```
-- app.module.ts --
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
```

**代码清单 3-1** 从模块导入 JavaScript

### 注意

`@angular` 前缀用于 Angular 代码组件、指令、服务等。该前缀与 Angular npm monorepo 相匹配。例如，你可以使用代码清单 3-2 中所示的命令安装 Angular CDK 库。

```
npm install @angular/cdk
```

**代码清单 3-2** 从 npm monorepo 安装

或者

```
yarn add @angular/cdk
```

`app.module.ts` 文件导出了一个类（参见代码清单 3-3）。

```
-- app.module.ts 续 --
@NgModule({
// 为简洁起见，删除了代码。
})
export class AppModule { }
```

**代码清单 3-3** JavaScript 导出

`ts` 文件（TypeScript 文件）充当模块。你可以在一个文件中定义多个类或函数。请确保导出类或函数，以便它们可以在模块外部使用。

这些信息足以理解本书涉及的 Angular 概念。要了解更多关于 JavaScript 模块的信息，请参阅本章后面的“更多关于 JavaScript 模块”部分。

## Angular 模块

Angular 模块的功能与 JavaScript 模块不同。它们充当 Angular 代码的容器。Angular 模块创建组件、指令、管道、服务等的逻辑分组。一个典型的 Angular 应用程序包含许多模块。

继续以 `app.module.ts` 为例，代码清单 3-3 使用 `@NgModule` 装饰器创建了一个 Angular 模块，该装饰器包含用于创建 Angular 模块的元数据。示例应用程序（由 Angular CLI 创建）中的 `AppModule` 是整个应用程序的根模块。`AppModule` 是一个类（参见代码清单 3-4）。

```
--- app.module.ts ----
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
@NgModule({
declarations: [
AppComponent
],
imports: [BrowserModule],
bootstrap: [AppComponent]
})
export class AppModule { }
```

**代码清单 3-4** 根模块 `app.module.ts`

JavaScript 模块在文件开头导入了 `BrowserModule` 和 `NgModule`。

- **`NgModule`** 是在 Angular 应用程序中创建新模块所需的装饰器。你在 `AppModule` 模块类的顶部使用该装饰器进行注解。它捕获模块的元数据。装饰器是 JavaScript 和 TypeScript 中的一项新特性。在编写本章内容时，它是 JavaScript 中的一项“提案”特性。
- **`BrowserModule`** 是 Angular 库中提供的一个必需的 Angular 基础设施模块。对于在 Google Chrome 或 Firefox 等浏览器上运行的 Angular 应用程序来说，它是必需的。Angular 应用程序也可以在客户端浏览器上下文之外，在 Node.js 服务器应用程序上运行。这些应用程序不需要使用 `BrowserModule`。

你还可以导入整个应用程序的根组件，通常称为 `AppComponent`。这是 Angular CLI 创建的第一个组件。

`ngModule` 装饰器包含以下元数字段。

- **`declarations`**：一个数组，用于声明属于该模块的组件和其他 Angular 代码（参见代码清单 3-5）。`AppComponent` 在根模块上声明。它是到目前为止在应用程序中创建的唯一组件。当我们在本书过程中创建其他组件时，我们会将它们添加到 `declarations` 中。Angular CLI 在创建新组件时会自动添加声明。代码清单 3-5 展示了如何使用 Angular CLI 创建一个新组件。
- **`bootstrap`**：在此指定 Angular 应用程序的根组件。一个应用程序只能有一个模块使用 `bootstrap` 字段。当我们创建应用程序时，`AppModule` 是根模块；它与第一个组件 `AppComponent` 一起启动。
- **`imports`**：如前所述，一个 Angular 应用程序包含许多 Angular 模块。要使用其他模块的功能，请通过将模块类引用包含在 `imports` 数组中来将其导入到 Angular 模块。目前，我们导入了 `BrowserModule` 平台模块。

有关元数字段的完整列表，请参见“`NgModule` 装饰器字段完整列表”部分。

### 注意

装饰器模式在不修改类定义的情况下，为类增加了额外的功能。在这种情况下，额外功能包括模块类将携带的元数字段和函数。

要使用 Angular CLI 生成一个新组件，请运行代码清单 3-5 中的命令。

```
ng generate component my-sample-component
```

**代码清单 3-5** 使用 Angular CLI 创建一个组件



### 模块化方案

模块是 Angular 代码的容器。它们是类、函数、组件、指令等的逻辑分组。虽然逻辑分组没有唯一方案，但在超级英雄代码示例中，我们将所有 Material Design 组件和其他代码单元归入一个模块（见图 3-2）。

![../images/475625_1_En_3_Chapter/475625_1_En_3_Fig2_HTML.jpg](img/475625_1_En_3_Fig2_HTML.jpg)

图 3-2

Angular 模块及其依赖关系

图 3-2 描述了 Angular 模块之间的依赖关系。`AppModule` 是根模块。*它依赖于* Angular 平台模块，如 `BrowserModule`。换句话说，`AppModule` *导入*了 `BrowserModule` 和其他平台级模块。请注意图 3-2 中灰色方框表示的依赖关系。

让我们创建一个新模块：`SuperheroesMaterialDesignModule`。在超级英雄示例应用程序中，考虑将所有 Material Design（Angular Material）组件归入此模块。在迄今为止的代码示例中，你已经见过卡片和工具栏。要使这些组件正常运行，我们需要导入 `MatCardModule` 和 `MatToolbarModule`。随着我们使用更多的 Angular Material 组件，我们将导入更多的模块。

简而言之，`AppModule` 依赖于 `SuperheroesMaterialDesignModule` 和 Angular 平台模块。而 `SuperheroesMaterialDesignModule` 又依赖于更多的 Angular Material 模块。请注意图 3-2 中的深色方框。

### 创建 Angular 模块

使用清单 3-6 中的 Angular CLI 命令来创建一个新模块。

```
ng generate module superheroes-material-design
```

清单 3-6
创建 Angular 模块

如果你不使用 Angular CLI，请创建一个模块 TypeScript 类（最好放在单独的文件和文件夹中）并用 `@NgModule` 装饰它。

Angular CLI 会创建一个新文件夹 `app/superheroes-material-design` 并将模块文件创建在其中。文件名与文件夹名一致：`superheroes-material-design.module.ts`。模块类采用 Pascal 命名法：`SuperheroesMaterialDesignModule`。

请注意所有 Angular Material 模块、组件等上的 “Mat” 前缀。将 `Mat*`（Angular Material）模块导入到新创建的 `SuperheroesMaterialDesignModule` 中（见清单 3-7）。

```
-- superheroes-material-design.module.ts --
import { BrowserAnimationsModule } from '@angular/platform-browser/animations';
import { MatToolbarModule } from '@angular/material/toolbar';
import { MatCardModule } from '@angular/material/card';
@NgModule({
imports: [
BrowserAnimationsModule,
MatCardModule,
MatToolbarModule
]
, // ** 为简洁起见，省略了其他元数据对象。
// ** 此模块定义尚未完成。我们将创建模块并进行引用。
})
export class SuperheroesMaterialDesignModule { }
```

清单 3-7
超级英雄 Material Design 模块

从 Angular Material 库中导入 `MatToolbarModule` 和 `MatCardModule`，它们分别位于 `@angular/material/toolbar` 和 `@angular/material/card`。包含 `Mat*` 模块的 `imports` 数组允许新创建的模块使用所有从这些 `Mat*` 模块导出的 Angular 代码。你可以在 `SuperheroesMaterialDesignModule` 的组件和服务中引用并使用这些组件、服务等。创建和使用组件和服务将在本书的其他章节中讨论。

### 注意

我们还导入了 `BrowserAnimationsModule`，因为 Angular Material 使用了动画。如果你需要跳过动画，则应导入 `NoopAnimationsModule`，以避免在使用 Material Design 组件时因缺少动画 API 而报错。

假设应用程序中已经准备好了在卡片和工具栏上渲染超级英雄个人资料的组件。通过导入组件类并在 `@NgModule` 上声明它们，将它们包含在 `SuperheroesMaterialDesignModule` 中（见清单 3-8）。

```
import { SuperheroProfileComponent } from "./superhero-profile/superhero-profile.component";
import { SuperheroToolbarComponent } from "./superhero-profile/superhero-toolbar.component";
@NgModule({
declarations: [
SuperheroProfileComponent,
SuperheroToolbarComponent
],
imports: [
BrowserAnimationsModule,
MatCardModule,
MatToolbarModule
],
exports: [
SuperheroProfileComponent,
SuperheroToolbarComponent
]
})
export class SuperheroesMaterialDesignModule { }
```

清单 3-8
导入并导出个人资料和工具栏组件

将 `SuperheroProfileComponent` 和 `SuperheroToolbarComponent` 组件包含在 `declarations` 数组中，可以使它们成为模块的一部分。

要使这些组件在 `SuperheroesMaterialDesignModule` 模块外部可访问，你还需要导出它们。请注意 `@NgModule` 元数据中的 `exports` 数组。

现在，让我们将新的 `SuperheroesMaterialDesignModule` 导入到 `AppModule` 中，以便该模块导出的 Angular 代码可以在根模块和应用程序的其余部分中使用（见清单 3-9）。再次查看图 3-2 以更好地理解模块依赖关系。

```
-- app.module.ts --
import { SuperheroesMaterialDesignModule } from './superheroes-material-design/superheroes-material-design.module';
import { AppRoutingModule } from './app-routing.module';
@NgModule({
declarations: [
// ** 为简洁起见，省略了其他元数据对象。
],
imports: [
BrowserModule,
AppRoutingModule,
SuperheroesMaterialDesignModule
],
})
export class AppModule { }
```

清单 3-9
App 模块导入 SuperheroesMaterialDesignModule

### `@NgModule` 装饰器完整字段列表

以下是创建模块时使用的元数据字段列表。

#### Declarations

Declarations 是属于某个模块的 Angular 组件、指令和管道。我们在这里不包含提供者服务。在清单 3-9 中，我们声明了两个组件：`SuperheroesProfileComponent` 和 `SuperheroesToolbarComponent`。

#### Imports

Imports 提供一个模块数组，以便当前模块可以访问这些模块。在示例中，我们包含了 `MatCardModule`。它包含一个 `mat-card` 组件。现在，`SuperheroesMaterialDesignModule` 的组件可以使用 `mat-card` 组件了。

#### Exports

并非 Angular 模块中定义的所有内容都需要对外公开。`exports` 数组提供了一个组件、管道或指令的列表，这些内容可供导入当前模块的其他模块使用。

#### Providers

Providers 是一个 Angular 服务数组。Angular 服务是可注入到组件或其他服务中的可重用类。本书的单独章节将详细阐述在 Angular 中创建和使用服务；不过，目前请先理解，服务需要被提供或实例化。这可以在应用程序级别、模块级别或组件级别完成。

在模块级别提供的服务会为该整个模块实例化一次。因此，服务状态或服务中的值在模块内的多个组件之间是保持不变的。这类似于在全局或模块级别维护数据。

第 7 章将详细介绍服务。

#### Bootstrap

在清单 3-10 中，请注意 `app.module.ts`。`AppModule` 作为根模块，即应用程序的第一个主模块，通过 `AppComponent` 进行启动。一个应用程序中只能有一个模块可以使用 `bootstrap` 字段。

```
@NgModule({
declarations: [
AppComponent
],
imports: [
BrowserModule,
AppRoutingModule,
SuperheroesMaterialDesignModule
],
providers: [],
bootstrap: [AppComponent]
})
export class AppModule { }
```

清单 3-10
App 模块启动 AppComponent



