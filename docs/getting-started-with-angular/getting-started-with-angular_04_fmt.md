# 3. RestApp 第一部分

在本章中，我们将学习如何使用 `angular-cli` 生成一个新项目。我们将创建新的组件和一个用于与 REST API 通信的服务。在纯美学方面，我们将通过 CDN 在我们的应用程序中引入 bootstrap。

## 创建新项目

无论你是直接跳转到本章，还是已经阅读过前一章，现在都是时候用 Angular 创建我们的第一个应用程序了。

这个应用程序将为我们后续的所有应用程序奠定基础，从而帮助我们深入理解如何构建项目。

事不宜迟，打开终端，进入 Angular 文件夹，输入创建第一个应用程序的命令：

```
ng new rest
```

根据网络连接情况，这个过程可能需要几分钟，最终会输出如图 3-1 所示的结果。

![](img/600184_1_En_3_Fig1_HTML.jpg)

一张 MingW64 页面的截图，用于在 Angular 中创建新项目。图中展示了组件、环境及其大小。

图 3-1

新项目

当过程完成后，我们会得到一个名为 `rest` 的新目录。用我们的 IDE 打开它（如图 3-2 所示）。

![](img/600184_1_En_3_Fig2_HTML.jpg)

一张菜单截图，列出了资源管理器的选项。其中 `app` 选项被高亮显示。

图 3-2

目录结构

目录的数量可能看起来很庞大，但我们的工作主要局限在 `src` 目录中。

不过，我们先来看看 `angular-cli` 为我们创建的结构。在终端中，进入 `rest` 目录，并输入以下命令：

```
ng serve -o
```

`ng serve` 会启动 Angular 的内嵌服务器，使我们的应用程序在 `http://localhost:4200` 上可用。但如果使用了 `-o` 标志，默认浏览器会在新标签页中打开这个地址（如图 3-3 所示）。

![](img/600184_1_En_3_Fig3_HTML.jpg)

一张本地主机欢迎页面的截图。页面显示 "rest 应用正在运行" 的消息，并提供了资源和后续步骤。

图 3-3

初始界面

一个简单的界面，但它为我们提供了开始工作所需的一切。

让我们回到应用程序的代码中。我们可以注意到有五个文件：

- `app.component.css`
- `app.component.xhtml`
- `app.component.spec.ts`
- `app.component.ts`
- `app.module.ts`

我们可以在图 3-4 中看到这些文件。

![](img/600184_1_En_3_Fig4_HTML.jpg)

一张 VS Code 菜单栏的截图，列出了 `app` 部分下的选项。菜单包含 app 组件的 css、html、ts 文件以及一个 app 模块。

图 3-4

应用文件

暂时先忽略 `app.component.spec.ts` 文件。

让我们看看 `app.component.ts` 文件的内容：

```
import { Component } from '@angular/core';
@Component({
selector: 'app-root',
templateUrl: './app.component.xhtml',
styleUrls: ['./app.component.css']
})
export class AppComponent {
title = 'rest';
}
```

这个文件定义了一个基础组件的结构。在 Angular 中，我们使用组件来构建应用程序。可以将组件理解为可重用的代码块，它们定义了用户界面的一部分：例如，包含主菜单的导航栏、侧边栏等。

组件负责定义自身的内部逻辑和外观。

但从根本上讲，组件并非我们从未见过的东西——它们就是类（`Classes`）：

```
export class AppComponent {
title = 'rest';
}
```

这里有一个 `AppComponent` 类，其中定义了一个 `title` 属性。虽然没有指定变量的类型，但在赋值一个文本字符串时，编译器会推断出它是一个 `string` 类型的属性。

可能让人好奇的是 `class` 前面的 `export` 关键字。通过添加 `export` 修饰符，我们使这个类可以通过 `import` 语句在其他文件中使用。

例如，就像在文件的第一行：

```
import { Component } from '@angular/core';
```

这里导入了定义在 `@angular/core` 模块中的 `Component` 类。

然后我们会看到以下代码段：

```
@Component({
selector: 'app-root',
templateUrl: './app.component.xhtml',
styleUrls: ['./app.component.css']
})
```

如果你觉得它看起来像装饰器，那就对了。`@Component` 是一个装饰器，它将一个类标记为 Angular 组件，并提供配置元数据，这些元数据决定了组件应如何处理、实例化和使用。

其中包含三个配置选项：

- **`selector`**：选择器定义了一个新的 HTML 标签，用于告诉 Angular 在哪里插入该组件。也就是说，在页面中放置了 `<app-root> </app-root>` 标签的任何区域，都会渲染 `AppComponent` 组件。

打开 `index.xhtml` 文件就能看到这一点：

其中有一个标签指示渲染我们的组件。

- **`templateUrl`**：这指定了包含用于渲染组件的 HTML 代码的文件路径。如果 HTML 代码片段很小，也可以使用 `template` 选项，它接受模板字符串，就像我们在上一章中看到的那样。

- **`styleUrls`**：这指定了 CSS 文件的路径，其中定义了组件特定的样式。

现在，转到 `app.component.xhtml` 文件。我们将用以下代码替换其中所有的 HTML 代码：

```
{{title}}
```

就是这样。如果还记得我们的 `AppComponent` 类中定义了一个 `title` 属性。双大括号之间的所有内容都会被 Angular 作为表达式求值，因此会显示 `title` 属性的值。

### app.module.ts

每个 Angular 应用程序都是由模块构成的。当我们生成一个新的 Angular 项目时，会创建一个根模块，它负责启动我们的应用程序。虽然这个模块可以随意命名，但通常约定将其命名为 `AppModule`。我们来分析一下：

```
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import { AppComponent } from './app.component';
@NgModule({
declarations: [
AppComponent
],
imports: [
BrowserModule
],
providers: [],
bootstrap: [AppComponent]
})
export class AppModule {}
```

在 `declarations` 数组中，包含了所有属于该模块的组件。因此，我们创建的组件都应该包含在这个部分中。

`imports` 数组包含了应用程序所需的其他模块。当创建一个直接依赖于 `AppModule` 的新模块时，必须在此处添加。

## 我们将要构建的内容

最终结果如图 3-5 所示。

![](img/600184_1_En_3_Fig5_HTML.jpg)

一张 Rest 应用页面的截图。页面显示了用户姓名（如 Eve Holt 和 Charles Morris）以及他们的照片。页面顶部有一个添加用户的按钮和一个搜索栏。

图 3-5

最终结果

我们创建了一个包含用户信息的应用程序（为避免版权问题，我使用了个人照片）。用户数据来自一个 REST API，因此我们将使用服务来与该 API 通信。

当点击某个用户的详情时，我们将看到一个包含如图 3-6 所示信息的新页面。

![](img/600184_1_En_3_Fig6_HTML.jpg)

一张页面截图，显示了用户 Charles 的详细信息、他的照片，以及一个保存名字的选项。

图 3-6

用户详情

## Bootstrap 4

在真正开始编写代码之前，我们先为应用程序添加一些样式。

Bootstrap 是一个经过精美样式化的前端组件库，它使我们能够构建在任何设备上都能完美显示的应用程序。当然，它并非唯一的方案，未来我还会介绍如何与 Material Design 等进行集成。

我们访问 Bootstrap 官网（[`https://getbootstrap.com/`](https://getbootstrap.com/)），然后进入下载部分（图 3-7）。

![](img/600184_1_En_3_Fig7_HTML.jpg)

页面截图显示了 bootstrap 机制的详细信息，以及一个用于开始操作和下载信息的按钮。

**图 3-7** Bootstrap 下载

在下载部分，我们有多种方式来引入 bootstrap。我们先从最简单的方式开始，稍后会介绍一种更整洁有序的方法（图 3-8）。

![](img/600184_1_En_3_Fig8_HTML.jpg)

一个页面包含了 Bootstrap CDN 的详细信息，以及 CSS 和 JS 版本的代码，还有 JQuery 的 CDN 版本。

**图 3-8** Bootstrap CDN

在本节中，我们将找到通过 CDN 引入 bootstrap 的方法。

首先，我们将样式表引入到 `index.xhtml` 文件结束标签 `</head>` 之前：

```html
<link rel="stylesheet" href="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/css/bootstrap.min.css">
```

接下来，我们将依次引入 jQuery、Popper 和 Bootstrap 库，顺序如下：

```html
<script src="https://code.jquery.com/jquery-3.3.1.slim.min.js"></script>
<script src="https://cdnjs.cloudflare.com/ajax/libs/popper.js/1.14.7/umd/popper.min.js"></script>
<script src="https://stackpath.bootstrapcdn.com/bootstrap/4.3.1/js/bootstrap.min.js"></script>
```

为了确认，此时的 index 文件应如下所示：

`index.xhtml`

([`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/01-index.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/01-index.xhtml))

完美。我们已经成功将 bootstrap 集成到项目中。

## 我们的应用程序组件

我们需要创建四个新组件，分别命名为 `navbar`、`about`、`contact` 和 `home`。

要创建一个组件，我们必须执行以下命令，该命令可以直接在 VS Code 的内置终端中运行：

```bash
ng g c components/navbar
```

执行后会得到如图 3-9 所示的输出。

![](img/600184_1_En_3_Fig9_HTML.jpg)

显示 navbar 组件命令页面的截图。其中包含了创建和更新的命令，以及组件的字节大小。

**图 3-9** `NavbarComponent`

由于 `components` 目录不存在，`angular-cli` 会自动为我们创建它。

`navbar.component.xhtml` 的代码非常简单：

```html
<p>navbar works!</p>
```

我们将 `app.component.xhtml` 的代码替换为：

```html
<app-navbar></app-navbar>
```

然后在浏览器中会看到如图 3-10 所示的内容。

![](img/600184_1_En_3_Fig10_HTML.jpg)

一个本地主机输出页面的截图，页面上显示文字：navbar works!

**图 3-10** `NavbarComponent`

尽管目前功能有限，但我们的组件已经可以工作了。

## 导航栏组件

非常好。现在访问 bootstrap 网站，进入文档部分并查找导航栏组件（图 3-11）。

![](img/600184_1_En_3_Fig11_HTML.jpg)

文档标签页的截图，搜索栏中已输入 navbar。搜索窗口显示了导航栏组件、文档和迁移选项。

**图 3-11** 导航栏组件

让我们复制示例代码并将其粘贴到 `navbar.component.xhtml` 中：

```html
<nav class="navbar navbar-expand-lg navbar-light bg-light">
  <a class="navbar-brand" href="#">Navbar</a>
  <button class="navbar-toggler" type="button" data-toggle="collapse" data-target="#navbarNav" aria-controls="navbarNav" aria-expanded="false" aria-label="Toggle navigation">
    <span class="navbar-toggler-icon"></span>
  </button>
  <div class="collapse navbar-collapse" id="navbarNav">
    <ul class="navbar-nav">
      <li class="nav-item active">
        <a class="nav-link" href="#">Home <span class="sr-only">(current)</span></a>
      </li>
      <li class="nav-item">
        <a class="nav-link" href="#">Link</a>
      </li>
      <li class="nav-item dropdown">
        <a class="nav-link dropdown-toggle" href="#" id="navbarDropdown" role="button" data-toggle="dropdown" aria-haspopup="true" aria-expanded="false">
          Dropdown
        </a>
        <div class="dropdown-menu" aria-labelledby="navbarDropdown">
          <a class="dropdown-item" href="#">Action</a>
          <a class="dropdown-item" href="#">Another action</a>
          <div class="dropdown-divider"></div>
          <a class="dropdown-item" href="#">Something else here</a>
        </div>
      </li>
      <li class="nav-item">
        <a class="nav-link disabled" href="#">Disabled</a>
      </li>
    </ul>
    <form class="form-inline my-2 my-lg-0">
      <input class="form-control mr-sm-2" type="search" placeholder="Search" aria-label="Search">
      <button class="btn btn-outline-success my-2 my-sm-0" type="submit">Search</button>
    </form>
  </div>
</nav>
```

浏览器输出结果如图 3-12 所示。

![](img/600184_1_En_3_Fig12_HTML.jpg)

一个菜单栏的截图，包含 Navbar、Home、Link、Dropdown 和 Disabled 等选项。

**图 3-12** 导航栏链接

我们将进行几处修改。首先，替换以下代码行：

```html
<nav class="navbar navbar-expand-lg navbar-light bg-light">
```

替换为：

```html
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
```

这将为我们的导航栏带来漂亮的深色外观（图 3-13）。

![](img/600184_1_En_3_Fig13_HTML.jpg)

一张本地主机输出页面的截图，显示了一个菜单栏，其中包含导航栏、首页、链接、下拉菜单和禁用等选项。

**图 3-13** 深色导航栏

现在我们要删除以下几行：

```
下拉菜单

操作
另一操作

此处为其他内容

禁用

```

我们正在移除下拉菜单和禁用链接。接着必须再添加两个链接。以下是截至目前该文件的完整代码：

```
Rest App

Home

(current)

关于

联系我们

搜索

```

为了方便，对应的文件是：`navbar.component.xhtml`

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/02-navbar.component-v1.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/02-navbar.component-v1.xhtml)

目前这样就够了。我们将使用终端来创建三个新组件：`about`、`contact` 和 `home`。

我们本可以手动创建组件，但使用 `angular-cli` 的优势在于，该工具会自动在我们的 `app.module.ts` 文件中进行相应的导入。如果我们打开该文件，会看到已添加了以下几行：

```
import { AboutComponent } from './components/about/about.component';
import { ContactComponent } from './components/contact/contact.component';
import { HomeComponent } from './components/home/home.component';
```

在 `declarations` 部分，也会添加必要的代码行：

```
declarations: [
AppComponent,
NavbarComponent,
AboutComponent,
ContactComponent,
HomeComponent
],
```

### 路由

为了继续推进，我们现在来建立应用程序的导航。为此，我们将创建一个新文件 `app.routes.ts`，放在与 `app.module.ts` 文件相同的层级。

如果我们正在使用 VS Code，并且已经安装了相应的包，就可以利用 Angular 10 Snippets 包，只需开始输入 `ng-`，就会显示一系列建议（图 3-14）。

![](img/600184_1_En_3_Fig14_HTML.jpg)

一张 VS Code 编辑器窗口的截图，左侧是资源管理器的选项，右侧是 `app routes` 的代码。在搜索栏下方的选项列表中，`N g router app module` 被高亮显示。

**图 3-14** 路由器

我们感兴趣的选项是 `ng-router-appmodule`，它会提供以下骨架代码。需要注意的是，这个骨架会包含对我们不存在的两个组件 `FeatureComponent` 和 `PageNotFoundComponent` 的引用。我们不会使用这些组件，并且会相应地修改路径：

```
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';

const routes: Routes = [
{ path: '', component: HomeComponent },
{ path: 'path', component: FeatureComponent },
{ path: '**', component: PageNotFoundComponent },
];

@NgModule({
imports: [RouterModule.forRoot(routes)],
exports: [RouterModule]
})
export class AppRoutingModule {}
```

这是一个将处理我们应用程序路由的模块。

让我们关注以下片段：

```
const routes: Routes = [
{ path: '', component: HomeComponent },
{ path: 'path', component: FeatureComponent },
{ path: '**', component: PageNotFoundComponent },
];
```

常量 `routes` 是一个路由数组，每个路由主要由两个元素组成：一个路径和响应此路径的组件。

我们需要做一个小的改动。按照惯例，我们将常量 `routes` 改为大写：

```
const ROUTES: Routes = [
{ path: '', component: HomeComponent },
{ path: 'path', component: FeatureComponent },
{ path: '**', component: PageNotFoundComponent },
];
```

并且在以下位置也需要同步修改：

```
imports: [RouterModule.forRoot(ROUTES)],
```

我们有一个指向 `HomeComponent` 的路径。请定义两个分别指向 `about` 和 `contact` 的路径。

```typescript
const ROUTES: Routes = [
  { path: '', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'contact', component: ContactComponent },
  { path: '**', component: PageNotFoundComponent },
];
```

确保我们已经有相应的导入语句：

```typescript
import { HomeComponent } from './components/home/home.component';
import { AboutComponent } from './components/about/about.component';
import { ContactComponent } from './components/contact/contact.component';
```

数组中的最后一个路由使用了 `**` 路径。当某个路由未被找到时，会使用此路径。现在我们更改将由 `HomeComponent` 处理的组件：

```typescript
const ROUTES: Routes = [
  { path: '', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'contact', component: ContactComponent },
  { path: '**', component: HomeComponent },
];
```

完整的文件应包含以下内容：

```typescript
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { HomeComponent } from './components/home/home.component';
import { AboutComponent } from './components/about/about.component';
import { ContactComponent } from './components/contact/contact.component';

export const ROUTES: Routes = [
  { path: '', component: HomeComponent },
  { path: 'about', component: AboutComponent },
  { path: 'contact', component: ContactComponent },
  { path: '**', component: HomeComponent },
];

@NgModule({
  imports: [RouterModule.forRoot(ROUTES)],
  exports: [RouterModule]
})
export class AppRoutingModule {}
```

这是对应的文件以防万一：`app.routes.ts`

[`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/03-app.routes.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/03-app.routes.ts)

我们需要处理 `AppModule`，将我们的新模块添加到 `imports` 数组中：

```typescript
imports: [
  BrowserModule,
  AppRoutingModule
],
```

当然，为了实现这一点，必须存在相应的导入语句：

```typescript
import { AppRoutingModule } from './app.routes';
```

至此，我们已经定义了应用程序的路由。

现在回到 `navbar.component.xhtml` 文件。让我们找到以下片段：

```html
<a class="nav-link" href="#">Home <span class="sr-only">(current)</span></a>
```

并将其替换为以下内容：

```html
<a class="nav-link" [routerLink]="['/home']" routerLinkActive="active">Home <span class="sr-only">(current)</span></a>
```

最关键的是，我们移除了 `href` 并替换为：

```
[routerLink]="['/home']"
```

我们只是传递了一个路由 `"home"`，但我们也可以像这样传递参数：

```
[routerLink]="['/path', routeParam]"
```

其中 `routeParam` 应替换为实际要发送的参数。

我们还可以注意到，元素的 `active` 类已被移除。这个类的作用是当我们在该页面时，高亮显示菜单中的对应元素。`routerLinkActive` 与 `routerLink` 配合使用，当选中的路由与分配给 `routerLink` 的路由匹配时，它会将作为参数传递的类（本例中为 `"active"`）分配给所在元素。

对于菜单中的其余项目，我们也必须采用相同的方式处理。再次提供至此为止的完整导航栏代码：

```html
<nav class="navbar navbar-expand-md navbar-dark bg-dark fixed-top">
  <a class="navbar-brand" href="#">Rest App</a>
  <div class="collapse navbar-collapse" id="navbarsExampleDefault">
    <ul class="navbar-nav mr-auto">
      <li class="nav-item">
        <a class="nav-link" [routerLink]="['/home']" routerLinkActive="active">Home <span class="sr-only">(current)</span></a>
      </li>
      <li class="nav-item">
        <a class="nav-link" [routerLink]="['/about']" routerLinkActive="active">About</a>
      </li>
      <li class="nav-item">
        <a class="nav-link" [routerLink]="['/contact']" routerLinkActive="active">Contact Us</a>
      </li>
    </ul>
    <form class="form-inline my-2 my-lg-0">
      <input class="form-control mr-sm-2" type="text" placeholder="Search" aria-label="Search">
      <button class="btn btn-outline-success my-2 my-sm-0" type="submit">Search</button>
    </form>
  </div>
</nav>
```

这是对应的文件：`navbar.component.xhtml`

[`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/04-navbar.component-v2.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/04-navbar.component-v2.xhtml)

现在我们已经定义了应用程序的路由和菜单链接。如果你点击其中任一链接，你会发现 `"active"` 类被正确应用，但组件的模板并没有显示。让我们修复这个问题。

目前，`app.component.xhtml` 的内容只有这一行：

```html
<app-navbar></app-navbar>
```

在这一行之后，我们需要添加以下内容：

```html
<router-outlet></router-outlet>
```

这一行代表一个占位符，Angular 会动态地用被调用组件的输出填充它。现在链接应该能按预期工作了。

## 服务

服务负责与提供数据的端点进行通信。我们的服务将负责向 API 端点发送 `get`、`post`、`put` 或 `patch` 请求。与 API 通信的过程本质上是异步的。因此，我们必须有办法在数据可用时收到通知。

我们可以使用以下命令创建一个新服务：

```
ng g s services/reqres
```

由于 `services` 文件夹不存在，`angular-cli` 会为我们创建它。让我们执行该命令。

已创建了一个 `services` 文件夹，其中包含一个名为 `reqres.service.ts` 的文件：

```typescript
import { Injectable } from '@angular/core';

@Injectable({
  providedIn: 'root'
})
export class ReqresService {
  constructor() { }
}
```

这是服务的基本结构。与组件不同的是，`angular-cli` 不会在 `app.module.ts` 中添加必要的导入或声明，因此我们必须自己完成。

在 `app.module.ts` 中，我们有以下数组：

```typescript
imports: [
  BrowserModule,
  AppRoutingModule
],
```

我们必须将模块 `HttpClientModule` 添加到 `imports` 部分：

```typescript
imports: [
  BrowserModule,
  AppRoutingModule,
  HttpClientModule
],
```

如果我们使用像 VS Code 这样的 IDE，必要的导入语句会自动添加。如果没有，我们必须手动添加：

```typescript
import { HttpClientModule } from '@angular/common/http';
```

### 用户接口

为了便于控制类型，并在我们的应用程序与获取数据的端点之间交换数据，我们将使用之前用过的资源，即接口。

在 `app` 目录内，创建一个名为 `user.ts` 的文件，内容如下：

```typescript
export interface User {
  id: number;
  first_name: string;
  last_name: string;
  avatar: string;
}
```

# API

为了有数据可用，我们需要有人提供数据。在真实场景中，这个功能由外部 API 承担。但出于我们的目的，我们将使用内存 Web API 模块（一个第三方模块）来模拟与外部服务器的通信。在这里（[`https://github.com/angular/angular/tree/main/packages/misc/angular-in-memory-web-api`](https://github.com/angular/angular/tree/main/packages/misc/angular-in-memory-web-api)）可以找到该仓库。此模块的作用是拦截通过 `HttpClient` 发出的请求，从而模拟与服务器的通信。

要安装这个模块，我们使用以下命令：

```
npm install angular-in-memory-web-api@0.14.0 --save
```

**重要提示**

`@` 后面的部分指向包的特定版本，在撰写本文时，该版本与当前的 Angular 版本兼容。你需要使用的包版本可能不同。

安装完成后，我们将在 `AppModule` 中进行两次导入：新安装的模块和一个我们稍后要创建的类：

```
import { HttpClientInMemoryWebApiModule } from 'angular-in-memory-web-api';
import { InMemoryDataService } from './services/in-memory-data.service';
```

**重要提示**

我们正在导入一个尚未定义的服务，因此编译器会报错。我们稍后会修复这个问题。

然后，我们将以下内容添加到 `AppModule` 的 `imports` 数组中：

```
HttpClientInMemoryWebApiModule.forRoot(
  InMemoryDataService, { dataEncapsulation: false }
)
```

同样，我们会看到一个编译错误，因为该服务尚未定义。

为了保险起见，这里是完整的 `imports` 数组：

```
imports: [
  BrowserModule,
  AppRoutingModule,
  HttpClientModule,
  HttpClientInMemoryWebApiModule.forRoot(
    InMemoryDataService, { dataEncapsulation: false }
  )
]
```

在添加 `InMemoryDataService` 后，可能会因为尚未定义该类而出现编译器错误。这个错误稍后会消失。

下一步是定义 `InMemoryDataService` 类。为此，我们将使用以下命令：

```
ng g s services/InMemoryData
```

然后，将文件内容替换为以下内容：

```typescript
import { Injectable } from '@angular/core';
import { InMemoryDbService } from 'angular-in-memory-web-api';
import { User } from '../user';

@Injectable({
  providedIn: 'root',
})
export class InMemoryDataService implements InMemoryDbService {
  createDb() {
    const users = [
      { id: 11, first_name: 'Eve', last_name: 'Holt',
        avatar: 'assets/img/user.jpg' },
      { id: 12, first_name: 'Charles', last_name: 'Morris',
        avatar: 'assets/img/user.jpg' },
      { id: 13, first_name: 'Tracy', last_name: 'Ramos',
        avatar: 'assets/img/user.jpg' },
      { id: 14, first_name: 'Eve', last_name: 'Holt',
        avatar: 'assets/img/user.jpg' },
      { id: 15, first_name: 'Charles', last_name: 'Morris',
        avatar: 'assets/img/user.jpg' },
      { id: 16, first_name: 'Tracy', last_name: 'Ramos',
        avatar: 'assets/img/user.jpg' },
      { id: 17, first_name: 'Eve', last_name: 'Holt',
        avatar: 'assets/img/user.jpg' },
      { id: 18, first_name: 'Charles', last_name: 'Morris',
        avatar: 'assets/img/user.jpg' },
      { id: 19, first_name: 'Tracy', last_name: 'Ramos',
        avatar: 'assets/img/user.jpg' },
      { id: 20, first_name: 'Eve', last_name: 'Holt',
        avatar: 'assets/img/user.jpg' }
    ];
    return {users};
  }

  genId(users: User[]): number {
    return users.length > 0 ? Math.max(...users.map(user => user.id)) + 1 : 11;
  }
}
```

如您所见，为了使功能正常运行，我们使用了存储在本地系统中的一张图片。我们需要在 `assets` 文件夹内创建一个 `img` 文件夹，并将一张名为 `user.jpg` 的图片放入这个新文件夹中。您可以使用任意自己喜欢的图片，也可以从此处下载我的个人头像（[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/images/user.jpg`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/images/user.jpg)）。为确保无误，以下是相应文件的链接（[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/05-in-memory-data.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/05-in-memory-data.service.ts)）。我们接下来将着手编写服务，以向 API 端点发送请求。请记住，这就是我们之前创建的 ReqRes 服务。

作为第一步，我们必须向构造函数中注入一个类型为 `HttpClient` 的变量，该变量将允许我们执行请求：

```
constructor( private http: HttpClient ) { }
```

我们需要有相应的导入语句：

```
import { HttpClient } from '@angular/common/http';
```

关于属性声明，有一个细节需要注意。我们之前在构造函数中所做的操作等价于以下代码：

```
private http: HttpClient;
constructor(  ) { }
```

现在添加一个指向端点基地址的变量：

```
private url = 'api/users';
```

接下来，我们将定义一个非常基础的函数，用于返回用户列表：

```
getUsers(): Observable {
  return this.http.get(this.url);
}
```

为了使这段代码正常工作，您必须有以下导入语句：

```
import { Observable } from 'rxjs';
import { User } from '../user';
```

函数体只有一行代码。`http` 变量向 API 端点发送了一个 `get` 请求，以获取包含用户列表的数据。所有 `HttpClient` 方法都返回一个 `Observable`。可观察对象是一种通过消息进行通信的方式，通信双方分别是发送方（称为发布者）和接收方（称为订阅者）。可观察对象是处理异步通信的一种巧妙方式。通过定义一个返回可观察对象的函数，我们实际上是在声明一个发布数据的函数，但该函数只有在有人订阅这个可观察对象时才会执行。使用可观察对象的好处在于，它会持续监控数据流的变化，并且这些变化会通知给所有订阅者。这一点很快就会变得更清晰。另外，请注意该函数预期接收的是一个包含 `User` 类型元素的数组，这样一来，我们的接口就开始发挥实际作用了。

此时 `reqres.service.ts` 的代码应如下所示：

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { User } from '../user';
@Injectable({
providedIn: 'root'
})
export class ReqresService {
private url = 'api/users';
constructor( private http: HttpClient ) { }
getUsers(): Observable {
return this.http.get(this.url);
}
getUser( id: number ): Observable {
const url = `${this.url}/${id}`;
return this.http.get(url);
}
}
```

现在，我们从 `HomeComponent` 开始测试该服务。

首先，将服务注入构造函数：

```typescript
constructor( private reqresService: ReqresService ) { }
```

接着，添加一个使用该服务获取用户列表的方法：

```typescript
getUsers() {
this.reqresService.getUsers().subscribe(
(res: User[]) => {
console.log(res);
},
(err) => {
console.error(err);
}
);
}
```

我们需要导入接口：

```typescript
import { User } from '../../user';
```

在函数内部，我们通过 `subscribe` 订阅服务。该方法接受两个参数，均为箭头函数。第一个参数在服务发布数据时执行（本例中用变量 `res` 表示，虽然也可以用其他名称），第二个参数则在出现问题时执行。

此时，该函数尚未被调用。我们按如下方式修改构造函数：

```typescript
constructor( private reqresService: ReqresService ) {
this.getUsers();
}
```

如果使用开发者工具，我们可以在控制台中看到输出（图 3-15）。

![](img/600184_1_En_3_Fig15_HTML.jpg)

一个检查元素窗口，顶部选中了控制台选项卡。左侧勾选了“在控制台中分组相似消息”选项。右侧勾选了“渴望求值”、“从历史记录自动完成”和“评估时触发用户激活”选项。下方显示了一组代码。

**图 3-15** 服务输出

我们将定义一个变量来存储用户数据：

```typescript
users: User[] = [];
```

现在，我们可以重写 `HomeComponent` 中的 `getUsers` 函数：

```typescript
getUsers() {
this.reqresService.getUsers().subscribe(
(res: User[]) => {
this.users = res;
},
(err) => {
console.error(err);
}
);
}
```

接下来，我们修改 `home.component.xhtml` 的内容，以便快速查看输出：

```html
<ul>
  <li *ngFor="let user of users">
    {{ user.first_name}} {{ user.last_name }}
  </li>
</ul>
```

我们在 `li` 元素中使用了 `for` 循环。因此，此元素会为循环中的每个元素重复出现。在这个循环中，我们定义了一个 `user` 变量，它在每次循环中取 `users` 属性中对应元素的值。

然后，我们简单地生成一个显示用户名字和姓氏的 `h1` 标签。浏览器中的输出如图 3-16 所示。

![](img/600184_1_En_3_Fig16_HTML.jpg)

Rest 应用程序窗口的屏幕截图，列出了以下名称：George Bluth、Janet Weaver 和 Emma Wong。

**图 3-16** 用户列表

看起来相当简陋，但至少我们知道数据已被正确接收。

现在让我们为其添加一点样式。将以下内容复制到 `home.component.css` 文件中：

```css
ul {
list-style-type: none;
margin: 0;
padding: 0;
}
ul li {
background: rgb(238, 238, 238);
padding: 2em;
border-radius: 4px;
margin-bottom: 7px;
display: grid;
grid-template-columns: 60px auto;
}
ul li p {
font-weight: bold;
margin-left: 20px;
}
ul li img {
border-radius: 50%;
width: 100%;
}
```

需要特别注意的一点是，在主页组件关联的样式表中工作时，我们包含的样式只会影响组件模板中的元素。因此，在组件外部定义的任何无序列表都不会受到此处确定的样式的影响。如果要定义全局样式，必须在 `styles.css` 文件中进行。

现在，将用户头像添加到 `home.component.xhtml` 的列表中：

```html
<ul>
  <li *ngFor="let user of users">
    <img src="{{ user.avatar }}" alt="用户头像" />
    {{ user.first_name }} {{ user.last_name }}
  </li>
</ul>
```

浏览器输出现在如图[3-17]所示。

![用户列表截图](img/600184_1_En_3_Fig17_HTML.jpg)

一个 REST 应用窗口列出了 Eve Holt、Charles Morris 和 Tracy Ramos 等姓名及其照片。右上角有一个搜索栏。

**图 3-17** 用户列表

很好。我们已经有了一个漂亮的用户列表。现在需要一种查看单个用户详细信息的方法。我们用按钮来实现：

```html
{{ user.first_name }} {{ user.last_name }}

<button>Details</button>
```

请看以下代码片段：

```typescript
(click)="userDetails(user.id)"
```

这里我们告诉 Angular，它必须监听按钮元素上的 `click` 事件，并响应这个事件调用 `userDetails` 函数，该函数接收用户的 `id` 作为参数。不过，这个函数尚未定义，所以如果我们点击按钮，将会收到错误。现在我们将这个函数添加到 `home.component.ts` 中：

```typescript
userDetails( id: number ) {
  console.log( 'User id: ', id );
}
```

我们只是将收到的 `id` 值发送到控制台。让我们看看结果（图[3-18]）。

![用户列表带详情按钮截图](img/600184_1_En_3_Fig18_HTML.jpg)

一个 REST 应用窗口列出了 Eve Holt、Charles Morris 和 Tracy Ramos 等姓名及其照片。每张照片下方都有一个详情按钮，右上角有一个搜索栏。

**图 3-18** 用户列表

现在如果我们点击按钮，会看到函数被调用，并显示了用户 `id`（图[3-19]）。

![控制台输出用户 ID 截图](img/600184_1_En_3_Fig19_HTML.jpg)

一个检查元素窗口的截图，控制台标签被选中。下方文字显示：Angular 正在开发模式下运行。用户 ID 显示为 2。

**图 3-19** 用户 ID

不错，但按钮相对于照片可能太大了。我们来调整一下：

## 图 3-20 更小的按钮

我们做的是给按钮添加了`btn-sm`类（图[3-20]）。

![按钮缩小后的用户列表截图](img/600184_1_En_3_Fig20_HTML.jpg)

一个 REST 应用窗口列出了 Eve Holt、Charles Morris 和 Tracy Ramos 等姓名及其照片。每张照片下方都有一个详情按钮，右上角有一个搜索栏。

我觉得这样好看多了。

现在让我们在服务中添加一个函数，该函数负责根据用户`id`发送请求获取用户信息：

```typescript
getUser( id: number ): Observable {
  const url = `${this.url}/${id}`;
  return this.http.get(url);
}
```

它接收一个参数`id`（始终为数值类型），并发送相应的`GET`类型请求。

我们先暂停一下，考虑一些重构工作。目前服务中的两个函数如下所示：

在此，为了安全起见，我附上服务的完整代码：

```typescript
import { HttpClient } from '@angular/common/http';
import { Injectable } from '@angular/core';
import { Observable } from 'rxjs';
import { User } from '../user';

@Injectable({
  providedIn: 'root'
})
export class ReqresService {
  private url = 'api/users';

  constructor( private http: HttpClient ) { }

  getUsers(): Observable {
    return this.http.get(this.url);
  }

  getUser( id: number ): Observable {
    const url = `${this.url}/${id}`;
    return this.http.get(url);
  }
}
```

及其对应的文件（[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/06-reqres.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/06-reqres.service.ts)）：

接下来，我们将创建一个新组件，负责显示所选用户的详细信息。但这次我们会采用略微不同的方式。首先，在`components`目录下创建一个名为`user`的新文件夹。然后执行以下命令：

```bash
ng g c components/user/user-detail --flat
```

`--flat`标志告诉 angular-cli，我们不想创建一个新目录。这样做的原因是，我们将把所有与用户相关的组件分组到这个`user`目录中。

结果将如图 3-21 所示。

![Figure 3-21](img/600184_1_En_3_Fig21_HTML.jpg)

菜单栏列出了用户部分下的 4 个选项。该菜单包含用于 CSS、HTML 和 TS 的用户详情组件。

## Figure 3-21 `UserDetailComponent`

我们的`UserDetail`组件将用于显示单个用户的信息。

这是应用程序的一个新路由，因此我们必须修改`app.routes.ts`文件。目前，路径配置如下：

```typescript
const ROUTES: Routes = [
{ path: '', component: HomeComponent },
{ path: 'about', component: AboutComponent },
{ path: 'contact', component: ContactComponent },
{ path: '**', component: HomeComponent },
];
```

我们需要一条新路由，用于跳转到用户详情，并且该路由需要接收用户的`id`作为参数：

```typescript
const ROUTES: Routes = [
{ path: '', component: HomeComponent },
{ path: 'about', component: AboutComponent },
{ path: 'contact', component: ContactComponent },
{ path: 'user/:id', component: UserDetailComponent },
{ path: '**', component: HomeComponent },
];
```

请注意路径的格式：`'user/:id'`。其中的`:id`是一个占位符，稍后会被一个具体的值替换。

如果我们的 IDE 没有自动完成，我们必须手动导入相应的组件：

```typescript
import { UserDetailComponent } from './components/user/user-detail.component';
```

现在，我们将注意力集中在`UserDetail`组件上。我们需要访问`id`参数。为此，我们需要注入一个`ActivatedRoute`类型的变量。我们还将注入服务：

```typescript
constructor( private activatedRoute: ActivatedRoute,
private reqresService: ReqresService ) {}
```

完美。我们还需要一个变量来存放服务返回的用户数据：

```typescript
user: User = {
id: 0,
first_name: '',
last_name: '',
avatar: ''
};
```

以及相应的导入：

```typescript
import { User } from '../../user';
```

我们需要初始化这个属性，无论是在声明时还是在构造函数中。

现在让我们重写构造函数：

```typescript
constructor(
private activatedRoute: ActivatedRoute,
private reqresService: ReqresService
) {
this.activatedRoute.params.subscribe((params) => {
reqresService.getUser(params ['id'])
.subscribe((res: User) => this.user = res);
});
}
```

`ActivatedRoute`是一个接口，包含与组件关联的路由信息。`params`属性是一个`Observable`，因此我们可以订阅它。

如果执行成功，该可观察对象将返回一个函数，其参数是一个包含所有接收到的参数的数组。

然后，我们只需使用服务来获取所选用户的信息，并时刻记住我们的服务因为是异步执行的，所以总是返回一个`Observable`。

当然，我们必须确认有必要的导入：

```typescript
import { ActivatedRoute } from '@angular/router';
import { ReqresService } from '../../services/reqres.service';
```

我们已经定义了一个期望接收参数的路由以及处理该参数的逻辑。但现在我们需要编写从`HomeComponent`导航到`UserDetailComponent`的逻辑。目前，我们有一个定义如下的`userDetails`函数：

```typescript
userDetails( id: number ) {
console.log( 'User id: ', id );
}
```

要导航到一个新页面（及其关联的组件），首先需要注入一个`Router`类型的变量。在`home.component.ts`中，将构造函数重写如下：

```typescript
constructor( private reqresService: ReqresService, private router: Router ) {
this.getUsers();
}
```

以及导入：

```typescript
import { Router } from '@angular/router';
```

现在我们可以修改`userDetails`函数：

```markdown
## 处理组件模板

现在我们可以处理组件模板了。为此，我们将使用一个漂亮的 Bootstrap 组件——Card（图 3-22）。

![Figure 3-22](img/600184_1_En_3_Fig22_HTML.jpg)

页面截图：顶部有一个图片占位，下方是标题"Card title"、描述文本以及一个"Go somewhere"按钮。

**Figure 3-22** Card

让我们复制 Bootstrap 文档中的第一个示例：

```html
<div class="card" style="width: 18rem;">
  <img class="card-img-top" src="..." alt="Card image cap">
  <div class="card-body">
    <h5 class="card-title">Card title</h5>
    <p class="card-text">Some quick example text to build on the card title and make up the bulk of the card's content.</p>
    <a href="#" class="btn btn-primary">Go somewhere</a>
  </div>
</div>
```

## 修改代码

让我们修改这段代码以满足我们的需求：

```html
<div class="card" style="width: 18rem;">
    <img [src]="user.avatar" class="card-img-top" alt="...">
    <div class="card-body">
      <h5 class="card-title">{{user.first_name}}</h5>
      <p class="card-text">Some quick example text to build on the card title and make up the bulk of the card's content.</p>
      <a routerLink="/" class="btn btn-primary">User List</a>
    </div>
</div>
```

如果现在点击"Details"按钮，我们将看到类似图 3-23 的内容。

![Figure 3-23](img/600184_1_En_3_Fig23_HTML.jpg)

页面截图：显示用户 Eve 的详细信息，包括照片和底部的"User List"按钮。

**Figure 3-23** 用户详情

## 修复布局

它起作用了，但内容太靠近边缘了。让我们修复这个问题：

```html
<div class="container m-5">
    <div class="card" style="width: 18rem;">
        <img [src]="user.avatar" class="card-img-top" alt="...">
        <div class="card-body">
            <h5 class="card-title">{{user.first_name}}</h5>
            <p class="card-text">Some quick example text to build on the card title and make up the bulk of the card's content.</p>
            <a routerLink="/" class="btn btn-primary">User List</a>
        </div>
    </div>
</div>
```

我们将所有内容放在一个带有`container`和`m-5`类的`div`中。在 Bootstrap 中，容器是布局的基本元素，可以是固定宽度或流式。使用`container`类时，我们会得到一个固定宽度的元素，但其`max-width`属性值会随着每个断点（breakpoint）变化。然后我们添加一个上边距，使整体看起来更整洁（图 3-24）。

![Figure 3-24](img/600184_1_En_3_Fig24_HTML.jpg)

页面截图：显示用户 Eve 的详细信息，包括照片和一个创建用户列表的按钮。

**Figure 3-24** 用户详情

## 处理细节

现在让我们来处理一些细节。首先，我们将用户名字下方的文本替换为一些作为个人简介占位符的文本。在开发中的网站上，常见的是使用被称为"lorem ipsum"的占位文本。这种拉丁文本用于让客户专注于布局，而不会被可读的文本分散注意力（当然，除非他们懂拉丁语）。这引出了以下网站：[`www.lipsum.com/`](http://www.lipsum.com/)

我们可以在图 3-25 中找到 lorem ipsum 生成器。

![Figure 3-25](img/600184_1_En_3_Fig25_HTML.jpg)

描述 Lorem Ipsum 文本的段落截图。一个字段将文本大小设置为 5，并且勾选了"Start with Lorem Ipsum"选项。在多个选项中，选择了"Paragraphs"单选按钮。

**Figure 3-25** Lorem ipsum 生成器

让我们生成一段文本并在我们的卡片中使用它，如图 3-26 所示。

![Figure 3-26](img/600184_1_En_3_Fig26_HTML.jpg)

页面截图：显示用户 Eve 的名字、照片以及一段用外语写的 Lorem Ipsum 文本。

**Figure 3-26** 用户详情

我们现在有了一段看起来更真实的文本，但问题在于设计非常纵向。让我们更改用户详情页面的布局：

```html
<div class="container m-5">
    <div class="card mb-3" style="max-width: 540px;">
        <div class="row g-0">
            <div class="col-md-4">
                <img [src]="user.avatar" class="img-fluid rounded-start" alt="...">
            </div>
            <div class="col-md-8">
                <div class="card-body">
                    <h5 class="card-title">{{user.first_name}}</h5>
                    <p class="card-text">Some quick example text to build on the card title and make up the bulk of the card's content.</p>
                    <a routerLink="/" class="btn btn-primary">User List</a>
                </div>
            </div>
        </div>
    </div>
</div>
```

## 洛雷姆·伊普苏姆
```

`洛雷姆·伊普苏姆疼痛坐 amet, consectetur adipiscing elit. Maecenas convallis sed elit ac sagittis. Integer facilisis scelerisque erat quis finibus. Nunc euismod molesie eros, id semper lacus euismod tempus. Nulla at just id felis venenatis varius. Morbi eu rutrum nibh, at tempor quam. Aenean interdum eu sapien ac sodales. Aenean ut gravida eros, id tincidunt massa. Vivamus accumsan pain nec malaise sagittis. Sed lobortis sit amet Ligula eu molestie. Nulla facilisi. Nam elit dui, rutrum nec massa nec, volutpat gravida ante. Nulla tempus hate et interdum tincidunt. Aliquam lacinia ulcers pretium. Phasellus convallis consequat lacus sed suscipit. Fusce annoy lobortis lorem nec convallis.`

## 用户列表

主要变化是在 `card-body` 内部，我们添加了一行，并在其中添加了两列。具体如下：

```
...
```

`Bootstrap` 使用 12 列网格系统，我们将其中 4 列分配给左侧，8 列分配给右侧。结果应如图 3-27 所示。

![一张页面截图，显示了用户 Eve 的名字、照片以及一段用外语书写的 Lorem Ipsum 文本。底部有一个按钮，写着“用户列表”。](img/600184_1_En_3_Fig27_HTML.jpg)

**图 3-27** 用户详情

更好了。如果现在点击“用户列表”按钮，我们会回到首页，但这仅仅是因为它指向了一个不存在的路由 `#`，从而激活了路由器中的默认路由：

```
{ path: '**', component: HomeComponent },
```

因此，我们必须修改链接，使其具有期望的行为：

```
User List
```

现在，是的，它按预期工作了。然而，还有另一个问题需要处理。如果现在点击任何用户查看其信息，根据网络连接情况，我们可能会在控制台中看到类似图 3-28 的内容。

![一张检查元素页面的截图，顶部选中了控制台选项卡。下方显示了一个 Get 元素，并附带一条错误消息，内容为“404 not found”。](img/600184_1_En_3_Fig28_HTML.jpg)

**图 3-28** 空值错误

问题在于用户图像的可用性。稍后，我们将使用一个自定义管道来处理用户图像缺失等情况。但目前，我们先按如下方式修改显示图像的代码行：

```
```

我们添加了：

```
*ngIf="user.avatar"
```

`ngIf` 指令允许我们仅当传递给它的表达式计算结果为 `true` 时，才显示一个 DOM 元素——在本例中，即当用户图像存在时。

出于类似的原因，我们将添加一个条件，仅当我们有一个 `user` 时才显示整个 `div`：

```
```

我们将以包含用户屏幕完整代码的文件来结束本节：

-   `user-detail.component.xhtml` (`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/07-user-detail.component.xhtml`)

-   我们组件类的代码：

    `user-detail.component.ts` (`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-03/08-user-detail.component.ts`)

## 总结

在本章中，我们学习了如何使用 `angular-cli` 生成一个新项目。我们创建了新的组件和一个与服务通信的服务，以便与 REST API 交互。在纯粹的美学方面，我们了解了如何将 `Bootstrap` 包含到我们的应用程序中，尽管说实话，我们采用的方式（例如通过 CDN）可能并不适用于所有情况。在下一章中，我们将学习如何使用 Node 包管理器 `npm` 来包含 `Bootstrap`，并将继续为我们的应用程序添加功能。