# 使用菜单按钮切换侧边导航

通常会切换 `sidenav`（侧边导航）：根据需要显示或隐藏。我们可以使用工具栏中超级英雄标题旁边的菜单按钮。当用户点击菜单按钮时，会触发一个事件，该事件将由 `sidenav` 组件处理。思考一种解决方案，即菜单按钮创建的事件如何被 `sidenav` 接收（见图 12-9）。

![../images/475625_1_En_12_Chapter/475625_1_En_12_Fig9_HTML.jpg](img/475625_1_En_12_Fig9_HTML.jpg)

**图 12-9** 点击菜单切换侧边导航

**首先，我们来看工具栏中的实现。** 清单 12-27 向工具栏（`superhero-toolbar-component.html`）中添加了一个菜单。请注意高亮部分，第 3 行，用于菜单。

```
1.
2.
3.      menu
4.    Superhero
5.
6.
7.    List of Superheroes
8.
9.
清单 12-27
带有菜单图标的工具栏
```

`toggleForMenuClick()` 方法触发一个事件。在图 12-9 中，请注意标记为 1 的事件。触发事件的代码位于清单 12-28 的第 11 行。

```
1. import { Component, OnInit, EventEmitter, Output } from '@angular/core';
2. @Component({
3.  selector: 'app-superhero-toolbar',
4.  templateUrl: './superhero-toolbar.component.html',
5.  styleUrls: ['./superhero-toolbar.component.css']
6. })
7. export class SuperheroToolbarComponent implements OnInit {
8.  @Output() menuClick: EventEmitter = new EventEmitter();
9.  toggleValue: boolean = true;
10.  toggleForMenuClick() {
11.    this.menuClick.emit(this.toggleValue);
12.    this.toggleValue = !this.toggleValue;
13.  }
14. }
清单 12-28
工具栏组件在点击菜单时触发事件
```

`menuClick` 输出事件的类型是 `EventEmitter`。`EventEmitter` 上的泛型类型是 `boolean`。工具栏组件在用户每次点击菜单时切换一个布尔变量，并发出该事件。

**接下来，`AppComponent`（`SuperheroToolbar` 的父组件）接收该事件。** 在清单 12-29 中，`App.component.html` 将 `menuClick` 输出事件绑定到一个处理函数。该处理函数命名为 `toggleSidenav()`。

```
清单 12-29
AppComponent 处理工具栏触发的事件
```

请注意代表 `sidenav` 的 `#sidenav` 模板引用变量。清单 12-30 展示了处理工具栏触发事件的 TypeScript 代码组件（`app.component.ts`）。

```
@ViewChild("sidenav") sidenav: SuperheroSidenavComponent;
toggleSidenav(evt: EventEmitter) {
  evt ? this.sidenav.open() : this.sidenav.close();
}
清单 12-30
处理事件的 AppComponent TypeScript 代码
```

`sidenav` 实例调用 `open()` 或 `close()` 函数来切换 `sidenav`。请注意表示模板引用变量 `sidenav` 的视图子元素 `sidenav`。调用 `open()` 或 `close()` 在图 12-9 中标记为 2。

**最后，超级英雄 `sidenav` 组件实现了打开和关闭 `sidenav`。** 清单 12-30 和清单 12-31 展示了 `SuperheroSidenavComponent` 中 `open()` 和 `close()` 的实现。请查看清单 12-31 中的模板代码。

```
清单 12-31
SuperheroSidenavComponent 模板
```

请注意清单 12-32 中代表 `mat-sidenav` 的模板引用变量 `#sidenav`，该变量用于切换 `mat-sidenav` 组件。TypeScript 文件组件中引用了视图子元素 `sidenav`。

```
1. @Component({
2.  // Removed code for brevity
3. })
4. export class SuperheroSidenavComponent implements OnInit {
5.  @ViewChild("sidenav") sidenav: MatSidenav;
6.  @Input("position") position: string = "start";
7.  open() {
8.    this.sidenav.open();
9.  }
10.  close() {
11.    this.sidenav.close();
12.  }
13. }
清单 12-32
使用代码切换 sidenav 的 SuperheroSidenavComponent
```

从 `app.component.ts` 中调用的 `open()` 和 `close()` 函数用于切换 `mat-sidenav`。它们调用 `mat-sidenav` 实例上的 API。清单 12-32 的第 7 到 9 行展示了 `open()` 函数的实现。第 10 到 12 行展示了 `close()` 函数的实现。

## 结论

本章介绍的 Angular Material 组件帮助你为 Angular 应用构建导航模式。它们使用了 Material Design 概念并提供了更好的用户体验。Angular Material 组件为应用提供了标题，并且是放置操作和指向应用中其他页面链接的绝佳位置。

本章描述了在工具栏上放置操作和链接。它涵盖了如何使用 Angular Material 主题和颜色与组件结合。它解释了 `sidenav`、示例布局、使用 Angular Material 组件实现布局，以及处理工具栏和 `sidenav` 之间跨组件的事件。

## 练习

在 Angular 路由练习中，我们向恐龙应用添加了路由。我们创建了两个路由：`/dino-list` 和 `/dinosaur/:dinosaurName`。

在右侧的 `sidenav` 位置提供导航到这些页面的链接。

添加一个标题为“Dinosaur App”的工具栏。在工具栏的右上角，添加一个切换 `sidenav` 的链接。点击该链接应能切换 `sidenav`。

## 参考

- Material Design 文档 (`https://material.angular.io/`)

