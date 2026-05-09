# 组件的输入

组件是 Angular 应用的基本构建块，是可复用的代码单元。组件设计应遵循单一职责原则，即一个组件应负责应用中特定的视图。

到目前为止，我们已构建了一个用于显示超级英雄个人资料的组件。该组件可被系统中的任何超级英雄使用，这意味着它需要接收输入。组件以统一的方式处理并呈现数据。

为了让组件接受输入，Angular 遵循 HTML 的自然方式：元素属性。你可能已经注意到，`<div>`标签可以通过`class`属性接受附加输入（如 CSS 类），通过`id`属性接受唯一标识符。类似地，文本字段通过`value`属性接受文本，等等。

在使用 Angular 构建自定义元素时，可以添加一个或多个属性。TypeScript 代码中拥有对该变量的引用，你还可以在模板中使用它进行展示。

使用`@Input`装饰器将组件类字段标记为输入。从 Angular 核心库中导入`Input`装饰器（见代码清单 4-15）。

```
import { Component, OnInit, Input, OnChanges } from '@angular/core';
export class SuperheroProfileComponent {
@Input() name: string;
@Input() firstAppearance: string;
@Input("lives-in") livesIn: string;
}
Listing 4-15
Component Class with Input Elements
```

注意`livesIn`字段中装饰器的输入参数，它允许重命名组件元素的属性。在本例中，我们可以在模板中使用`lives-in`代替`livesIn`。

在 HTML 模板中调用组件时提供输入（见代码清单 4-16）。

```
Listing 4-16
Input in the Template
```



### 使用 Setter 验证输入

我们可以通过在 setter 函数上使用 `@Input` 装饰器（而非类字段）来验证输入。在代码清单 4-17 中，我们验证了首次出场年份是否晚于 1950 年。使用 `@Input` 装饰该 setter。请注意，我们在组件类中使用了一个私有字段。Getter 和 setter 允许你访问该私有字段，并通过输入为其设置值。

```
// 创建一个私有字段
private _firstAppearance: number;
// 使用一个公共 setter
@Input()
set firstAppearance(val: number) {
if (val > 1950){
this._firstAppearance = val;
} else {
console.error("超级英雄太老了");
}
}
// 供模板使用的 getter。
get firstAppearance() {
return this._firstAppearance;
}
代码清单 4-17
使用 Setter 验证输入
```

### 使用 ngOnChanges 生命周期钩子验证输入

当输入属性的数量较少时，Setter 能有效地进行输入验证。这种方法的一个缺点是我们需要为每个属性编写一个单独的函数。我们可以使用 `ngOnChanges` 将所有验证合并到一个函数中。

要使用 `ngOnChanges`，需要导入并实现 `OnChanges` 接口。重写 `ngOnChanges` 函数（见代码清单 4-18）。注意 `SimpleChanges` 参数。该对象在每个字段中都会包含一个旧值和一个新值。

生命周期钩子将在本章后续部分讨论。

```
import { Component, OnInit, Input, OnChanges, SimpleChanges } from '@angular/core';
export class SuperheroProfileComponent implements OnChanges {
ngOnChanges(changes: SimpleChanges) {
console.log(changes);
}
}
代码清单 4-18
重写 ngOnChanges
```

![../images/475625_1_En_4_Chapter/475625_1_En_4_Fig5_HTML.jpg](img/475625_1_En_4_Fig5_HTML.jpg)

图 4-5  
*包含值的 SimpleChange 对象*

### 组件的输出

一个组件可以发出事件，这些事件可以被消费组件捕获。为了演示输出事件，我们考虑增强超级英雄资料组件。让我们添加一个按钮，该按钮将完整的超级英雄对象发送给消费组件。

使用 `SuperheroProfile` 的组件将添加一个事件处理器来访问数据。本例中的事件被命名为 `flyWithSuperhero`。在代码清单 4-19 中，该事件被传递给了处理器函数。从超级英雄资料组件接收到的对象作为输出，在应用组件中被访问。

```
--- app.component.html ---

--- app.component.ts ---
printSuperhero(hero: Superhero) {
console.log(hero); // 打印接收到的事件对象。
}
代码清单 4-19
AppComponent 访问 flyWithSuperhero 新事件
```

让我们为 `SuperheroProfile` 组件创建一个 `Superhero` 数据类型，以帮助为输出对象定义严格的类型（见代码清单 4-20）。

```
--- superhero-profile.component.ts ---
// 创建一个表示超级英雄的类型
export type Superhero = {
name: string;
firstAppearance: number;
livesIn: string;
}
代码清单 4-20
表示输出的类型
```

接下来，让我们创建一个事件发射器，并在用户点击组件中的按钮时发出对象。事件发射器使用 `Output` 装饰。在代码清单 4-21 中，事件发射器和 `Output` 从 `@angular/core` 中导入。

```
import { Component, OnInit, Input, OnChanges, SimpleChanges, Output, EventEmitter } from '@angular/core';
export class SuperheroProfileComponent implements OnInit, OnChanges {
@Input() name: string;
@Input("lives-in") livesIn: string;
@Output() flyWithSuperhero = new EventEmitter();
// … 组件的其余部分
}
代码清单 4-21
创建事件发射器并添加装饰
```

`EventEmitter` 实例是泛型类型 `Superhero`。因此，该事件严格类型化为发出 `Superhero` 类型。点击按钮时，`Superhero` 类型的对象即被发出。

```
--- superhero-profile.component.html ---
 与超级英雄一起飞翔
--- superhero-profile.component.ts
returnSuperheroData(){
let hero = {
name: this.name,
livesIn: this.livesIn,
firstAppearance: this._firstAppearance
};
this.flyWithSuperhero.emit(hero);
}
代码清单 4-22
在组件中发出按钮的点击事件
```



