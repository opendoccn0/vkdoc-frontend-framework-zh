# Material Design：附加表单字段

在前面的章节中，你使用了 Material 表单字段，例如文本字段、文本区域、单选和多选下拉菜单。你探索了 Angular 表单，如模板驱动表单和响应式表单。在构建表单时，除了基本的文本字段、下拉菜单等控件之外，我们还需要其他控件。本章将介绍其他常用的 Angular Material 表单字段：日期选择器、滑块（用于在范围内选择值）、开关和复选框。它们是 Angular 组件的 Material Design 实现。

本章将介绍如何导入 Angular Material 组件，并借助超级英雄示例应用程序讨论其常见用法。

## Material Design 日期选择器控件

日期是表单中常用的输入字段。Angular Material 库提供了一个符合 Material Design 外观和感觉的日期组件。该组件提供了轻松选择日期或在前后月份和年份之间切换的功能。供参考，请参见图 10-1、图 10-2 和图 10-3。

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig1_HTML.jpg](img/475625_1_En_10_Fig1_HTML.jpg)

图 10-1 Angular Material 日期选择器

### 入门指南

与其他 Angular Material 组件类似，要使用 Angular Material 的日期选择器，需要导入包含该组件的模块（请参见清单 10-1）。在超级英雄代码示例中，所有 Material Design 组件都封装在 `superheroes-material-design.module.ts` 中。

```typescript
import { MatDatepickerModule } from '@angular/material/datepicker';
import { MatNativeDateModule } from '@angular/material/core';
@NgModule({
declarations: [
// 为简洁起见，省略了代码
],
imports: [
// 为简洁起见，省略了代码
MatDatepickerModule,
MatNativeDateModule,
],
exports: [
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
```

清单 10-1 为日期选择器导入模块

我们导入了两个模块。

- `MatDatepickerModule`：包含用于 Material Design 的 Angular Material 组件和指令。
- `MatNativeDateModule`：包含日期实现。`MatDatepickerModule` 中的组件提供 UI 控件。它与底层的日期实现无关。首先，你可以使用 `MatNativeDateModule`。

它从 `@angular/material/core` 导入。它使用 JavaScript 的 `Date` 对象实现。

#### MatNativeDateModule 的替代方案

JavaScript 的默认实现并未包含全球所有区域设置。因此，推荐使用基于 Moment.js 的实现，名为 `MatMomentDateModule`。Moment.js 是一个用于在 JavaScript 中处理日期和时间的流行库。

要使用 `MatMomentDateModule`，请使用以下命令安装两个包——`moment` 和 `@angular/material-moment-adapter`。

```bash
npm install --save moment @angular/material/moment-adapter
```

或

```bash
yarn add moment @angular/material/moment-adapter
```

接下来，修改 `superheroes-material-design.module.ts` 中 Angular 模块的导入。请参见清单 10-2。

```typescript
import { MatDatepickerModule } from '@angular/material/datepicker';
// 保留注释掉的导入以便发现差异
// import { MatNativeDateModule } from '@angular/material/core';
import { MatMomentDateModule } from '@angular/material-moment-adapter'
@NgModule({
declarations: [
// 为简洁起见，省略了代码
],
imports: [
// 为简洁起见，省略了代码
MatDatepickerModule,
// MatNativeDateModule, -- 保留注释掉的导入以便发现差异
MatMomentDateModule,
],
exports: [
],
providers:[HitCounter]
})
export class SuperheroesMaterialDesignModule { }
```

清单 10-2 导入 `MatMomentDateModule` 替代 `MatNativeDateModule`

### 日期选择器组件

使用 Angular Material 的 `mat-datepicker` 组件作为日期选择器。图 10-2 显示了典型日期选择器的外观和感觉。在表单中使用日期选择器时，我们需要一个输入字段来显示所选日期。图 10-2 中看到的日期选择器控件允许您选择日期。所选日期需要一个占位符表单字段来展示该日期。为此，我们使用一个输入字段。

清单 10-3 的结果是表单中的日期选择器。

```html
<mat-form-field>
  <mat-label>出生日期</mat-label>
  <input matInput [matDatepicker]="dateOfBirth">
  <mat-datepicker #dateOfBirth opened></mat-datepicker>
</mat-form-field>
```

清单 10-3 `mat-datepicker` 作为表单字段

创建新英雄时，出生日期是表单输入项之一。`mat-datepicker` 显示 Material Design 日期控件（请参见图 10-2）。输入字段用于显示所选日期。它还充当启动日期选择器的占位符。

日期选择器被包含在 `mat-form-field` 中。与表单中的文本字段类似，我们使用 `mat-label` 显示出生日期表单字段的标签，并使用 `matInput`（在 input 元素上）显示所选日期。

### 注意

位于 `mat-datepicker` 组件上的“opened”输入元素。由于其值为 true，日期选择器在页面加载时即处于打开状态。

要将输入字段绑定到日期选择器，请使用模板引用变量。清单 10-3 在日期选择器中使用了 `#dateOfBirth`。使用值设置为 `dateOfBirth` 模板引用变量的 `matDatePicker` 输入属性，将日期选择器与输入字段关联起来。

图 10-2 展示了日期选择器的三种视图：默认视图、年份视图和多年度视图。要在日期选择器加载时显示年份或多年度视图，请在 `mat-datepicker` 组件上使用输入属性 `startView`。请参见清单 10-4。

```html
<mat-datepicker #dateOfBirth startView="year"></mat-datepicker>
```

清单 10-4 在年份视图中显示日期选择器

```html
<mat-datepicker #dateOfBirth startView="multi-year"></mat-datepicker>
```

清单 10-5 在多年度视图中显示日期选择器

使用响应式表单（在第 9 章中解释）时，`formControlName` 将出生日期映射到表单组中的表单控件对象。TypeScript 类组件中的模型对象显示所选的出生日期。

要使用默认值进行初始化，我们可以使用日期值初始化表单控件。请参见清单 10-6。

```typescript
this.superheroFormGroup = new FormGroup( {
name: new FormControl("", Validators.required),
// 为简洁起见，省略了其余表单组
dob: new FormControl(new Date('05/20/2019'))
});
```

清单 10-6 使用日期值初始化 `formControl`

清单 10-7 打印出生日期表单控件的值。

```typescript
console.log("所选日期值 ", moment(this.superheroFormGroup.value.dob).toDate());
```

清单 10-7 从表单组返回所选的日期值

如果我们不使用表单控件或表单组，我们使用指令上的输入属性来提供值（请参见清单 10-8）。

```
### Note

在模板驱动的表单中，你可以在输入字段上使用数据绑定功能和`ngModel`来读取选定的日期值。

#### 点击切换日期选择器

要在点击后显示日期选择器，请使用`mat-datepicker-toggle`组件。请参考清单 10-9。

```
Date of birth

Listing 10-9

Toggle the Date Picker
```

请注意输入`[for]`。模板引用变量现在也与切换按钮相关联（除了文本字段之外）。

`mat-datepicker-toggle`组件会显示一个日历图标，该图标位于文本字段的前面或后面。清单 10-8 使用`matSuffix`属性将其显示在末尾。我们使用`matPrefix`将其显示在文本字段的开头。请参见图 10-2。

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig2_HTML.jpg](img/475625_1_En_10_Fig2_HTML.jpg)

图 10-2
使用日期选择器切换按钮显示前缀/后缀日历图标

点击日历图标即可打开日期选择器。

我们可以使用自定义图标代替日历图标。在`mat-icon`组件上使用`matDatepickerToggleIcon`指令。清单 10-10 和图 10-3 使用了`child_care`图标来表示出生日期。

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig3_HTML.jpg](img/475625_1_En_10_Fig3_HTML.jpg)

图 10-3
日期选择器的自定义图标

```
Date of birth

child_care

Listing 10-10

Custom Icon for date picker with matDatepickertoggleIcon
```

### Note

使用 Angular Material 图标需要在`SuperheroesMaterialDesignModule`中从`@angular/material/icon`导入`MatIconModule`。我们已经导入了它。如果尚未添加，请将其添加到`@NgModule()`装饰器的`imports`中。

### 过滤日期

为了确保表单中日期字段的正确性，请考虑以下选项来过滤表单上不需要的日期。

#### 最小值和最大值

在`MatDatePicker`上使用`min`和`max`输入来禁用给定日期之前和之后的日期。举一个最小日期值的实际例子，考虑出生日期。我们可能需要禁用所有未来的日期。作为另一个例子，在安排预约时，我们可能需要禁用所有过去的日期。

清单 10-11 演示了在`matDatePicker`上设置`max`（参见第 4 行）。

```
1\. 

2\.  

3\.      Date of birth

4\.      

5\.      

6\.        child_care

7\.      

8\.      

9\.    

10\.  

Listing 10-11

Set Max Date
```

请注意，变量`dobMaxDate`是今天的日期，定义在 TypeScript 类组件中。请参见清单 10-12。

```
export class CreateSuperheroReactiveFormComponent implements OnInit {

// new Date() initializes to today’s date.

dobMaxDate = new Date();

// Deleted remaining code for brevity

}

Listing 10-12

dobMaxDate is Assigned to a Date Object
```

图 10-4 显示了所有未来的日期都被禁用了。

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig4_HTML.jpg](img/475625_1_En_10_Fig4_HTML.jpg)

图 10-4
出生日期字段，禁用了所有未来日期

设置最小日期会禁用所有过去的日期。请参见清单 10-13 和图 10-5。

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig5_HTML.jpg](img/475625_1_En_10_Fig5_HTML.jpg)

图 10-5
设置了最小日期后，所有之前的日期均被禁用

```
Listing 10-13

Set min date
```

#### 自定义过滤器

考虑基于自定义逻辑过滤日期的场景。例如，不允许选择周末或节假日的日期。为实现此目的，请在`MatDatepickerInput`指令上使用`MatDatepickerFilter`。

清单 10-14 过滤了周末。它是 TypeScript 类组件上的一个方法。请注意，参数`date`是日期选择器中的每个日期。在日期对象上，`day()`函数返回一个从零开始的索引。值 0 代表一周的第一天——星期日，值 6 代表一周的最后一天——星期六。

```
filterWeekends(date: Date){

// day 0 is Sunday and day 6 is Saturday.

if(date.day() !== 0 && date.day() !== 6){

return true;

}

return false;

}

Listing 10-14

Custom Date Filter Function
```

在模板中使用`MatDatepickerFilter`。请参见清单 10-15 和图 10-6。

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig6_HTML.jpg](img/475625_1_En_10_Fig6_HTML.jpg)

图 10-6
一个使用自定义逻辑过滤周末的日期选择器

```
Listing 10-15

Using Custom Filter Defined as filterWeekends
```

## Slider

滑块是一个 Material Design 控件，用于在范围内选择数字或值；例如，在 1 到 10 的范围内。使用 Angular Material 的`matSlider`组件来实现该控件。图 10-7 描绘了一个滑块。

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig7_HTML.jpg](img/475625_1_En_10_Fig7_HTML.jpg)

图 10-7
用于选择范围内值的滑块

## 开始使用

要使用 Angular Material 的`matSlider`，请导入包含该组件的模块。请参见清单 10-16。在 Superheroes 代码示例中，所有 Material Design 组件都包含在`superheroes-material-design.module.ts`中。

```
import { MatSliderModule } from '@angular/material/slider';

@NgModule({

declarations: [

// Removed code for brevity

],

imports: [

// Removed code for brevity

MatSliderModule,

],

exports: [

],

providers:[]

})

export class SuperheroesMaterialDesignModule { }

Listing 10-16

Import Modules for Slider
```

### 输入表单中的滑块

需要在一个数字范围内选择值的表单字段，例如反馈评级，可以使用滑块。在“创建超级英雄”表单中，让我们添加一个评级字段（请参见清单 10-17）。

```
Rate Superhero

 {{ minRating }} 

 {{ maxRating }} 

Listing 10-17

Superhero Ratings with Slider
```

以下是滑块组件上的输入元素。

*   `min`：滑块范围的起始值。
*   `max`：滑块范围的结束值。
*   `step`：当用户拖动滑块时，评级应增加或减少的增量。
*   `thumbLabel`：显示选定值的标签；在移动屏幕上用指头拖动滑块时尤其有用。请注意图 10-7 中值为 8 的缩略标签。

### 注

你可以在所有输入值上使用数据绑定。在清单 10-17 中，我们绑定了 TypeScript 类组件中定义的 `minRating` 和 `maxRating`。我们在 HTML 模板中硬编码了这一步。如有需要，我们也可以对 `step` 应用输入绑定。

如果我们使用响应式表单，并且 `rating` 是表单组中的一个字段，我们可以使用 `formControlName`。当用户在屏幕上更改值时，该值会被初始化并更新。

清单 10-18 的第 6 行展示了一个名为 "rating" 的表单控件的 TypeScript 文件组件。该表单控件在 HTML 模板中通过 `formControlName` 进行映射。请参见清单 10-19 的第 4 行。注意第 2 行表单元素上的表单组。

```
1. // TypeScript 组件在 FormGroup 上使用表单控件来处理 rating。
2.  ngOnInit() {
3.    this.superheroFormGroup = new FormGroup( {
4.      name: new FormControl(", Validators.required),
5. // 为简洁起见，移除了其他 FormControl 对象
6.      rating: new FormControl(8)
7.  });
8. }
清单 10-19
使用带有 formGroup 和 formControl 的滑块的 TypeScript 文件组件
```

```
1. 
2. 
3.         
4.      
5. 
清单 10-18
包含表单控件滑块的 HTML 模板
```

如果滑块不是用于数据绑定的响应式表单的一部分，我们可以使用 `value` 属性来设置滑块的值。请参见清单 10-20。

```
清单 10-20
使用带有 Value 属性的滑块
```

变量 `rating` 定义在 TypeScript 类组件中。当用户拖动滑块时，我们可以使用名为 `input` 的事件来捕获更改后的值。请参见清单 10-21。

```
--- CreateSuperhero.component.html ---

--- CreateSuperhero.component.ts ---
onSliderChange(event: MatSliderChange){
console.log(event.value );
}
清单 10-21
捕获用户输入
```

我们将事件传递给 TypeScript 类组件中的 `onSliderChange` 函数。使用事件对象上的 `value` 对象来检索用户选择的值。要定义事件或函数参数的数据类型，请从 `@angular/material/slider` 模块中导入 `MatSliderChange`。

### 注

在模板驱动表单中，我们可以在 `mat-slider` 上使用数据绑定功能和 `ngModel` 来读取选定的值或设置新值。

滑块组件可以垂直定向。用拇指上下拖动很自然，在移动端屏幕上很有用。以移动设备上的音量键为例。

使用 `vertical` 输入属性，设置为 `true`，以实现垂直方向。

## 开关和复选框

我们可以使用开关或复选框来开启或关闭某个功能；从可用选项中进行选择，或用于任何类似的用例。这两个组件用途相似。我们可以选择其中一个组件，并在整个应用程序中一致地使用。

开关提供了相对现代的外观、颜色和动画。图 10-8 展示了开关。

在 Angular Material 中使用 `matSlideToggle` 组件来实现开关。

复选框是传统组件。我们可以使用 Angular Material 组件来实现 Material Design 的外观，包括颜色和动画（在选择和取消选择时）。图 10-9 展示了复选框。

在 Angular Material 中使用 `matCheckbox` 组件来实现复选框。

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig9_HTML.jpg](img/475625_1_En_10_Fig9_HTML.jpg)

图 10-9

用于从可用列表中选择一个或多个值的复选框

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig8_HTML.jpg](img/475625_1_En_10_Fig8_HTML.jpg)

图 10-8

用于从可用列表中选择一个或多个值的滑块开关

### 开关入门

要使用 Angular Material 的 `matSlideToggle`，请导入名为 `MatSlideToggleModule` 的模块，该模块包含该组件。考虑清单 10-22。在 `Superheroes` 代码示例中，所有 Material Design 组件都包含在 `superheroes-material-design.module.ts` 中。

```
import { MatSlideToggleModule } from '@angular/material/slide-toggle'
@NgModule({
declarations: [
// 为简洁起见，移除了代码
],
imports: [
// 为简洁起见，移除了代码
MatSlideToggleModule,
],
exports: [
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
清单 10-22
为开关导入模块
```

### 复选框入门

要使用 Angular Material 的 `matCheckbox`，请导入名为 `MatCheckboxModule` 的模块，该模块包含该组件。参见清单 10-23。在 `Superheroes` 代码示例中，所有 Material Design 组件都包含在 `superheroes-material-design.module.ts` 中。

```
import { MatCheckboxModule } from '@angular/material/checkbox';
@NgModule({
declarations: [
// 为简洁起见，移除了代码
],
imports: [
// 为简洁起见，移除了代码
MatCheckboxModule,
],
exports: [
],
providers:[]
})
export class SuperheroesMaterialDesignModule { }
清单 10-23
为复选框导入模块
```

### 输入表单中的开关

开关允许用户选择或取消选择一个值。该值可以是组的一部分，例如城市列表，也可以是独立的值。

清单 10-24 用于切换某个功能。

```
为英雄添加披风？

清单 10-24
显示一个开关，未分组
```

组件上使用了以下属性。

*   `checked`：如果为 `true`，则显示开关已选中。我们可以使用此属性来设置默认值。

*   `labelPosition`：默认设置为 "after"。我们可以使用 "before" 来先显示标签，再显示开关。

*   `disableRipple`：如果为 `true`，则禁用 Material Design 组件上的涟漪动画。

*   `checked`：发出类型为 `MatSlideToggleChange` 的事件。清单 10-25 打印 `checked` 属性，该属性指示开关是否被选中。

```
onToggleChange(event: MatSlideToggleChange){
console.log(event.checked );
}
清单 10-25
开关的更改处理程序
```

### 注意

导入 `@angular/material/slide-toggle` 模块中的 `MatSlideToggleChange` 事件。我们将其用作 `onToggleChange` 函数的一个参数。它有助于为 TypeScript 类中的事件对象提供数据类型。

清单 10-25 展示了表单组中的开关控件。其结果是以开关的形式显示城市列表，如图 10-10 所示。在代码示例中，组件 TypeScript 文件包含一个城市列表的数组。参见清单 10-26。HTML 模板使用 `*ngFor` 遍历该数组，以显示可被切换开关的城市。参见清单 10-27。

```
{{cities[i].name}}
```

清单 10-27：在表单中显示带开关的城市列表

# Angular Material 表单控件：复选框与开关

```typescript
cities = [ {
name: "New York",
selectedByDefault: true
},{
name: "Boston",
selectedByDefault: false
},{
name: "Hyderabad",
selectedByDefault: false
}, {
name: "Bengaluru",
selectedByDefault: true
}];
```

清单 10-26：TypeScript 类文件组件中的城市列表

注意清单 10-27 中的 `formArrayName`。在此示例中，我们使用了响应式表单和表单组。开关控件是表单组的一部分。参见清单 10-28。

```typescript
ngOnInit() {
  // Create form controls array based on the list of cities
  let j = this.cities.map( i => new FormControl(i.selectedByDefault));
  this.superheroFormGroup = new FormGroup( {
    name: new FormControl("", Validators.required),
    // removed other controls for brevity
    jurisdiction: new FormArray(j)
  });
}
```

清单 10-28：基于城市列表创建 `formArray`

注意第 3 行和第 7 行的语句。首先，使用城市列表（我们也用它在 HTML 模板上显示开关控件），我们创建了一个表单控件数组。在表单组中，我们创建了一个名为 `jurisdiction` 的表单数组，该数组使用了这个表单控件数组。

表单控件使用城市对象上的 `selectedByDefault` 字段进行初始化。参见清单 10-28 中的第 3 行。该字段在清单 10-27 的每个城市对象中定义。默认选中的值因情况而异。我们任意地将一些城市设置为 `true`，其余设置为 `false`。

当用户更改表单上的值时，包括选择一个城市作为超级英雄的管辖区域，表单组中的表单控件会随之更新。我们在提交表单时使用这些数据。为了演示数据已被更新，清单 10-29 订阅了表单组的 `valueChanges` 可观察对象。有关可观察对象的更多信息，请参阅第 9 章。

```typescript
this.superheroFormGroup
.valueChanges
.subscribe(data => {
data.jurisdiction.map( (value, it)=> console.log(this.cities[it].name, value));
});
```

清单 10-29：控制台记录用户对表单所做的更改

使用 `subscribe()`，我们会收到一个代表表单控件的数据和模型对象。在数据中，我们遍历 `jurisdiction` 数组。由于我们有四个城市，它会根据城市是否被选中返回四个 `true` 或 `false` 值。打印调试日志时，我们选择城市名称和用户选中的值。结果如图 10-10 所示。

![../images/475625_1_En_10_Chapter/475625_1_En_10_Fig10_HTML.jpg](img/475625_1_En_10_Fig10_HTML.jpg)

图 10-10：在表单上控制台记录选中的城市

### 注意

在模板驱动表单中，我们可以在 `mat-slide-toggle` 上使用数据绑定特性和 `ngModel` 来读取某个选项是否被选中，或者进行 true/false 的切换。

### 输入表单中的复选框

与开关控件类似，复选框也可以是组的一部分或作为一个独立的值。如前所述，`matCheckbox` 组件用于在复选框上实现 Material Design 的外观和功能。参见清单 10-30。

```html
<mat-checkbox>Add a cape to the hero?</mat-checkbox>
```

清单 10-30：显示一个未分组的复选框

以下属性用于该组件。

- `checked`：如果为 `true`，则复选框被选中。你可以使用此属性设置默认值。
- `labelPosition`：默认设置为 `"after"`。你可以使用 `"before"` 来先显示标签，再显示复选框。
- `disableRipple`：如果为 `true`，则禁用 Material Design 组件中的涟漪动画效果。
- `change`：发出 `MatCheckboxChange` 类型的事件。清单 10-31 打印了 `checked` 属性，该属性指示开关是否被选中。

```typescript
onToggleCheckboxChange(event: MatCheckboxChange){
console.log(event.checked );
}
```

清单 10-31：复选框的更改处理程序

### 注意

从 `@angular/material/checkbox` 模块导入 `MatCheckboxChange`。我们在 `onToggleCheckboxChange` 函数中将其用作参数，它有助于为 TypeScript 类中的事件对象提供数据类型。

清单 10-31 是关于表单组中的复选框。它会显示一个城市列表及其对应的复选框，如图 10-10 所示。在代码示例中，TypeScript 文件组件有一个包含城市列表的数组。参见清单 10-32。HTML 模板会遍历该数组以显示复选框。

```html
<mat-checkbox *ngFor="let city of cities; let i = index"
              [formControlName]="i">
  {{cities[i].name}}
</mat-checkbox>
```

清单 10-32 在表单中显示带复选框的城市列表

注意 `formArrayName`。在此示例中，我们使用响应式表单和表单组。该复选框是表单组的一部分。参见清单 10-33。

```typescript
ngOnInit() {
  // 基于城市列表创建表单控件数组
  let j = this.cities.map( i => new FormControl(i.selectedByDefault));
  this.superheroFormGroup = new FormGroup( {
    name: new FormControl("", Validators.required),
    // 为简洁起见移除了其他控件
    jurisdiction: new FormArray(j)
  });
}
```

清单 10-33 基于城市列表创建 `formArray`

注意清单 10-33 中的两个语句。首先，使用城市列表（我们也用该列表在 HTML 模板中显示复选框）创建一个表单控件数组。然后使用这些表单控件创建一个表单数组，命名为 `jurisdiction`。注意，表单数组 `jurisdiction` 是超级英雄表单组的一部分。

表单控件使用城市对象上的 `selectedByDefault` 字段进行初始化。它是城市对象上的字段之一（在清单 10-32 中定义）。我们任意地将此值设为对某些城市为 `true`，对其他城市为 `false`。

当用户更改表单上的值时（包括选择一个城市作为超级英雄的管辖区域），表单组中的表单控件会更新。我们在提交表单时使用这些数据。为了演示数据已被更新，请考虑清单 10-34，它订阅了表单组的 `valueChanges` 可观察对象。有关可观察对象的更多信息，请阅读第 9 章。

```typescript
this.superheroFormGroup
  .valueChanges
  .subscribe(data => {
    data.jurisdiction.map( (value, it)=> console.log(this.cities[it].name, value));
  });
```

清单 10-34 将用户对表单所做的更改记录到控制台

在订阅中，我们接收到 `data`，它是一个表示表单控件的模型对象。在 `data` 中，我们遍历 `jurisdiction` 数组。由于我们有四个城市，它会根据城市是否被选中返回四个 `true` 或 `false` 值。当打印调试日志时，我们选择城市名称和用户选择的值。图 10-11 显示了结果。

![../images/475625_1_En_10_Fig11_HTML.jpg](img/475625_1_En_10_Fig11_HTML.jpg)

图 10-11 在控制台中记录表单上选中的城市

### 注意

在模板驱动表单中，我们可以在 `mat-checkbox` 上使用数据绑定功能和 `ngModel` 来读取某个选项是否被选中，或者切换 `true`/`false`。

## 结论

本章探讨了日期选择器组件。我们还使用了 `mat-slider` 组件，该组件提供了 Material Design 的滑块控件。

本章涵盖了切换开关的使用，这是一种在表单上启用或禁用功能的现代方法。讨论了如何将组件与响应式表单结合使用，并且涵盖了使用复选框在数据表单上选择或取消选择功能的传统方法。

## 练习

在恐龙表单中，提供选项来选择发现给定恐龙的洲。使用以下切换按钮选项创建表单。至少选择一个洲是必填项。

*   北美洲
*   南美洲
*   大印度
*   欧洲
*   阿拉伯
*   劳亚大陆
*   冈瓦纳大陆

提供一个发现日期选项。不允许日期早于 1900 年。日期不能晚于今天（当前系统日期）。

## 参考

*   Angular Material 文档 (`https://material.angular.io/`)

# 11. Angular：路由

大多数 Angular 应用程序都是 SPA（单页应用程序）。在页面之间切换时，SPA 不会重新加载整个页面；只会刷新页面中带有新内容的部分。一般来说，页眉、左侧导航、页脚等仅在需要时才会重新加载。

SPA 既高效又能提供更好的用户体验。使用 SPA，用户不会丢失上下文，并且页面切换十分干净利落。

本章解释了 Angular 中的路由。它首先描述了路由、指令和路由配置的必要性。还描述了如何链接到各种应用程序路由。

为什么需要路由？一个 Angular 应用程序包含许多视图、组件和屏幕。用户会使用并导航这些视图。浏览器使用 URL 和历史数据来实现前进/后退按钮的功能。浏览器允许借助 URL 为页面添加书签。因此，SPA 需要维护映射到每个视图的 URL。Angular 路由使用配置，将 URL 映射到组件，并渲染视图。

### 入门指南

当我们开始开发超级英雄示例应用时，使用 Angular CLI 生成了一个新的应用。`--routing` 选项允许我们创建一个包含空路由配置的路由模块。回顾一下我们在创建示例应用时使用的完整命令。

```
ng new superheroes --routing
```

代码片段-1：使用路由器创建新的 Angular 应用。

CLI 创建了一个单独的路由模块，并将其导入到主模块中。参考清单 11-1 和清单 11-2。

如果你在创建项目时没有包含路由，请按照以下步骤添加。

```
yarn add @angular/router
```

清单 11-1 为 Angular 应用添加路由

或

```
npm install -S @angular/router
```

现在，路由包已经可供 Angular 应用使用。接下来，从 `@angular/router` 中导入 `RouterModule` 和 `Routes` 配置对象。

请记住，我们将 Angular Material 的实现和代码封装在了一个独立的 Angular 模块中。对于路由的实现，我们也将采用同样的方式。如果你使用了 Angular CLI，`app-routing.module.ts` 文件已被自动创建。如果你手动添加了路由器，请创建清单 11-2 中所示的 TypeScript 类文件。

```
--- app-routing.module.ts ---
1. import { NgModule } from '@angular/core';
2. import { Routes, RouterModule } from '@angular/router';
3. const routes: Routes = [];
4. @NgModule({
5.  imports: [RouterModule.forRoot(routes)],
6.  exports: [RouterModule]
7. })
8. export class AppRoutingModule { }
```

清单 11-2 路由模块

注意清单 11-2 中的第 3 行。`routes` 数组的类型是 `Routes`。它将包含路由配置。本章后面的部分会讨论路由配置。目前，只需记住路由配置完全包含在这个 `routes` 变量中。我们在 `RouteModule` 上调用静态的 `forRoot()` 函数，并将路由配置作为参数传入。我们将结果导入到 `AppRoutingModule` 中。

接下来，我们将 `AppRoutingModule` 导入到主模块中。Angular CLI 会自动添加以下路由模块引用。如果你手动添加了路由器，请按清单 11-2 所示更新主模块。

导入在清单 11-3 中创建的 `AppRoutingModule`，并将其添加到 `@NgModule` 装饰器的 `imports` 数组中。

```
import { AppRoutingModule } from './app-routing.module';
// 为简洁起见，删除了部分代码
@NgModule({
// 为简洁起见，删除了部分代码
imports: [
AppRoutingModule,
]
})
export class AppModule { }
```

清单 11-3 主模块导入路由模块

## 路由配置

我们使用路由将视图与 URL 关联起来。它也是页面的 URL。路由配置定义了路由模式（或 URL 模式）。在示例应用的语境中，页面是一个 Angular 组件。该组件负责渲染视图。因此，路由配置还将一个组件与给定的路由模式关联起来。

根据上述解释，配置中需要两个基本字段。

- **url**：URL 或路由模式

- **component**：引用在路由模式匹配时要加载的组件

清单 11-4 包含两个路由。注意第 3 行到第 12 行之间的代码。数组中的每个对象代表一个与组件或页面关联的路由。注意配置中引用的导入组件（这些组件是在前面的章节中创建的）。

```
1. import { SuperheroListComponent } from './superheroes-material-design/superhero-list/superhero-list.component';
2. import { CreateSuperheroReactiveFormComponent } from './superheroes-material-design/create-superhero-reactive-form/create-superhero-reactive-form.component';
3. const routes: Routes = [
4.  {
5.    path: "heroes",
6.    component: SuperheroListComponent
7.  },
8.  {
9.    path: "create-hero",
10.    component: CreateSuperheroReactiveFormComponent
11.  }
12. ];
13. @NgModule({
14.  imports: [RouterModule.forRoot(routes)],
15.  exports: [RouterModule]
16. })
17. export class AppRoutingModule { }
```

清单 11-4 在 `app-routing.module.ts` 中添加的路由配置

当 URL 为 `heroes` 时，加载 `SuperheroListComponent`；当 URL 为 `create-hero` 时，加载 `CreateSuperheroReactiveFormComponent`。在图 11-1 中，它使用 URL 中的 `create-hero` 路由加载了 `CreateSuperheroReactiveFormComponent`。

![../images/475625_1_En_11_Chapter/475625_1_En_11_Fig1_HTML.jpg](img/475625_1_En_11_Fig1_HTML.jpg)

图 11-1 `create-hero` 路由加载引用的组件

## 路由器插座

现在，我们来探讨 `CreateSuperheroReactiveFormComponent` 在页面上的哪个位置加载，以及我们如何只更新页面的某一区域，而不是在每次页面导航时重新加载整个页面。

Angular 路由器使用 `router-outlet` 组件作为占位符。它加载为给定路由或 URL 配置的组件。在代码示例中，为了获得图 11-1 所示的结果，我们对 `AppComponent` 进行了更新。它是应用的根组件。参考清单 11-5。

```
{{title}}
 -->

清单 11-5
带有路由器插座的 App 组件
```

第一行是 `app-superhero-toolbar` 组件。在之前的章节中，我们使用此组件来显示应用的工具栏。我们临时更新了 `AppComponent`，以便加载我们创建的任何新组件。现在，它被替换为 `router-outlet`。注意上一章用于加载“创建超级英雄”页面的被注释掉的行。

总之，`router-outlet` 用于 `AppComponent`（应用的根组件）中。随着路由的变化，根组件在给定的 URL 处加载相应的组件。在本例中，它加载的是 `CreateSuperheroReactiveFormComponent`。除了 `router-outlet` 之外，`AppComponent` 还显示一个工具栏。当我们更改 URL 时，`router-outlet` 被路由对应的组件替换。但是，`app-superhero-toolbar` 保持不变，不会重新加载。我们可能会更改工具栏组件中的内容（如果需要），但整个组件和页面不会重新加载。

在图 11-2 中，`/heroes` 在给定的路由处加载了一个不同的组件。

![../images/475625_1_En_11_Chapter/475625_1_En_11_Fig2_HTML.jpg](img/475625_1_En_11_Fig2_HTML.jpg)

图 11-2

路由 heroes 加载 superherolist 组件

图 11-2 只显示了一个公共的工具栏；在页面加载之间它不会重新加载。在其他场景中，可能不止一个工具栏组件。我们可以创建一个应用骨架，其中包含在页面切换时不重新加载的工具栏、左侧导航、右侧导航和页脚。

## 链接到路由

到目前为止，我们已经在应用中创建了路由。本节将介绍如何链接到路由，以便用户可以导航到该路由。在代码示例中，让我们在工具栏中创建一个链接到 `create-hero` 路由的按钮或链接。

传统的超链接会尝试重新加载整个页面。它们可能会尝试在服务器端加载链接。请使用 `routerLink` 指令，它允许在浏览器中链接到 Angular 应用中的路由。

在清单 11-6 中，我们更新了 `app.component.ts` 中的工具栏。

```
{{title}}

创建英雄

清单 11-6
用于链接路由的路由器链接指令
```

当用户点击“创建英雄”链接时，路由器链接会更新路由器插座，使其显示路由对应的组件。这不会刷新整个页面。

## 导航操作

清单 11-7 通过 HTML 模板中的链接管理导航。有时，导航可能是某个操作的结果。通常，我们将操作编码为按钮。我们可以使用在点击按钮或链接时调用的 TypeScript 函数进行导航。当导航中包含自定义逻辑时，这种方法非常有用。

为简单起见，我们通过点击时调用的 TypeScript 方法导航到 `/create-hero`。在清单 11-7 中，`(click)` 事件调用了 TypeScript 文件组件中的 `navigateToCreate()` 函数。

```
--- app.component.html ---

<a (click)="navigateToCreate()">Create</a>

--- app.component.ts ---
1. import { Router } from '@angular/router';
2. @Component({
3.        // 为简洁起见，代码已省略
4. })
5. export class AppComponent {
6.  title: string = "Superheroes";
7.   constructor(private router: Router){
8.  }
9.  navigateToCreate(){
10.    this.router.navigate(['/create-hero']);
11.  }
12. }
清单 11-7
router.navigate 链接到路由
```

在第 10 行，`router` 是从 `@angular/Router` 导入的 `Router` 服务的一个对象（构造函数中第 7 行）。它作为私有字段注入到组件类中。路由器服务实例上的 `navigate()` API 会重定向到指定的路由。

## 路由参数

在前面的示例中，路由是静态的。考虑一个展示超级英雄个人资料的例子。显示个人资料的组件使用 URL 中的*超级英雄名字*作为输入。这个名字可以动态更改。

我们可以用名字参数配置此路由。考虑清单 11-8 中的路由配置。`:superheroName` 是一个路由段。它是一个变量，我们可以在 URL 中动态为其提供值。我们在导航到此路由时这样做。请记住，在我们创建的示例应用程序中，路由配置位于 `app-routing.module.ts` 中。

```
import { SuperheroComponent } from './superheroes-material-design/superhero/superhero.component';
const routes: Routes = [
// 为简洁起见，其他路由已省略
{
path: "hero/:superheroName ",
component: SuperheroComponent
}
];
清单 11-8
带参数的路由配置
```

例如，`http://localhost:4200/hero/spiderman` 是一个匹配该模式的路由。对于 `superheroName` 变量，Spiderman 是其值。注意 `SuperheroComponent` 的配置方式。当路由匹配时，路由器会加载此组件。

在 Superheroes 示例应用程序中，我们构建了 `SuperheroProfileComponent`，它展示特定超级英雄的数据。它不能选择超级英雄，而是显示作为输入提供的任何超级英雄的数据。

让我们在清单 11-9 中构建 `SuperheroComponent` 来读取路由参数，从可用集合中选择给定的超级英雄，并将其作为输入传递给 `SuperheroProfileComponent`。

使用以下 Angular CLI 命令创建一个新组件（参见清单 11-9）。

```
ng g component superheroes-material-design/superhero
清单 11-9
创建用于使用路由参数的新组件
```

接下来，修改组件以从 Angular 路由器包导入 `ActivatedRoute` 服务。该服务具有读取路由参数的 API。在组件中注入 `ActivatedRoute` 服务。参见清单 11-10 的第 8 行。

```
1. // 导入
import { Superhero } from '../models/superhero';
import { ActivatedRoute } from '@angular/router';
2. // 为简洁起见，代码已省略
3. @Component({
4.  // 为简洁起见，代码已省略
5. })
6. export class SuperheroComponent implements OnInit {
7.  hero: Superhero;
8.  constructor(private route: ActivatedRoute) {
9.  }
10.  ngOnInit() {
11.  }
12. }
清单 11-10
在超级英雄组件中使用激活路由服务
```

### 使用快照读取路由参数

有两种方法可以访问路由或 URL 中的值。我们先介绍一种更简单的方法，即使用快照，它可以立即访问路由参数。我们读取该时刻 URL 中的值。考虑清单 11-11。

```
1.  ngOnInit() {
2.    const heroNameParam = this.route.snapshot.params.heroName;
3.  }
清单 11-11
读取路由参数 heroName
```

让我们解读清单 11-11 中的第二行，特别是 `this.route.snapshot.params.heroName`。`route` 变量是 `ActivatedRoute` 类型的对象。如前所述，它被注入到组件类中（参考清单 11-11 中的构造函数）。

所有动态路由参数都以键/值对的形式提供。在组件初始化时，在 `ngOnInit()` 生命周期方法中，我们通过 `snapshot` 字段访问路由的快照。在其子属性 `params` 中，访问键/值对。

请记住，我们在路由配置中将令牌命名为 `heroName`。因此，URL 中的值可以通过 `heroName` 变量名访问。

接下来，在可用的英雄名字中搜索给定的英雄名字。在典型的应用程序中，我们可能从服务器端 API 检索此数据。为简单起见，在此示例中，数据存储在一个数组中。清单 11-12 在名为 `heroes` 的数组中查找此英雄。

## 注意

数组对象中的 `find` API 接受一个谓词，该谓词将数组中的每个对象作为参数。在英雄列表中，每个英雄对象由输入参数 `i` 表示。要忽略大小写，我们可以使用 `toLowerCase()` 函数。

```typescript
// hero 是 superhero 类型的对象，一个数据模型类。
hero: Superhero;
ngOnInit() {
const heroNameParam = this.route.snapshot.params.heroName || "";
// 在英雄列表中查找英雄。
this.hero = this.heroes.find( hero => hero.name.toLowerCase() === heroNameParam.toLowerCase());
}
private heroes: Array = [
{
name: "Chhotta Bheem",
email: "ChhottaBheem@angularsample.com",
details: "A hero in Dholakpur village",
country: "India",
specialPowers: ["Strong"],
favFood: ["Laddu"]
},
{
name: "Spiderman",
email: "spiderman@angularsample.com",
details: "A hero in New York city",
country: "United States",
specialPowers: ["Shoots web"],
favFood: ["Cheese burger"]
},
{
name: "Batman",
email: "batman@angularsample.com",
details: "A hero in Gotham city",
country: "United Kingdom",
specialPowers: ["Martial Arts"],
favFood: ["Spaghetti"]
}
];
// 清单 11-12
// 通过路由参数查找英雄输入
```

`find()` 方法将从列表中返回单个对象。在 HTML 模板中使用此对象来显示超级英雄的个人资料。请记住，`SuperheroProfileComponent`（带有 `app-superhero-profile` 选择器）用于使用输入属性中提供的数据显示超级英雄的个人资料。清单 11-13 是使用 `app-superhero-profile` 组件的 HTML 模板。

```html
<app-superhero-profile [hero]="hero"></app-superhero-profile>
<!-- 清单 11-13 -->
<!-- 渲染超级英雄个人资料的模板 -->
```

图 11-3 显示了结果。

![../images/475625_1_En_11_Chapter/475625_1_En_11_Fig3_HTML.jpg](img/475625_1_En_11_Fig3_HTML.jpg)

图 11-3 基于路由参数显示超级英雄个人资料

## 使用 `Observable` 读取路由参数

上述方法有一个缺点。快照是某个时间点的值。如果组件重新渲染，我们需要编写代码来识别路由参数是否有变化，然后再次读取该值。它不会自动检索新值。

另一方面，可观察对象会监测路由参数的变化并更新值。

清单 11-14 被修改为使用可观察对象而不是快照。

```typescript
this.route
.params
.subscribe ( r => {
this.hero = this.heroes.find( i => i.name.toLowerCase() === r.heroName);
});
// 清单 11-14
// 使用可观察对象而非快照来读取路由参数
```

`params` 是一个可观察对象。清单 11-14 订阅了该可观察对象的值变化。谓词接受一个输入变量 `r`。当路由参数的值发生改变时，谓词就会执行。我们找到与 `r` 变量中的路由参数相匹配的英雄对象。

结果值存储在与清单 11-14 中相同的对象中。该对象在 HTML 模板中被用于渲染超级英雄的个人资料。

### 注意

我们也可以使用 `paramsMap` 来代替 `params`。这在发起服务端 API 调用（会返回另一个包含结果的可观察对象）时非常有用。我们将结果通过管道传递给 `switchMap` 操作符，该操作符可以展平结果。

### 链接带参数的路由

“链接到路由”部分描述了如何链接静态路由。现在让我们扩展该示例，使其在链接时包含动态参数。图 11-4 显示了一个超级英雄列表。让我们将列表中的每个卡片链接到一个信息屏幕。当用户点击卡片时，它会导航到信息屏幕，并用信息卡更新工作区（`router-outlet`）。

在清单 11-15 中，`routerLink` 包含一个值数组。数组中的第一项是路由的静态部分。其余的是参数列表。在此示例中，我们只有一个参数：超级英雄的名字。

```html
<!-- 清单 11-15 -->
<!-- 具有动态值的路由链接也是参数 -->
```

`hero` 是 `heroes` 数组中的一个对象。`ngFor` 指令正在遍历该数组。我们将当前对象的名称作为路由参数传递。图 11-4 显示了结果。路由参数决定了 `<a />` 元素的 `href` 值。

![../images/475625_1_En_11_Chapter/475625_1_En_11_Fig4_HTML.jpg](img/475625_1_En_11_Fig4_HTML.jpg)

图 11-4 动态路由参数

### 使用路由参数进行导航以执行操作

如您在清单 11-16 中所见，我们可以在 TypeScript 函数中链接到路由。我们使用注入到组件中的路由器服务对象。这与“导航以执行操作”部分中的解释非常相似。但是，它提供了动态路由参数。

清单 11-16 的第 1 行调用了 TypeScript 类组件中的 `navigateToHeroDetails()` 方法，而不是直接链接。

```html
<!-- --- superhero-list.component.html --- -->
<!-- 1.  -->
<!-- 2.  -->
<!-- 3.      {{hero.name}} -->
<!-- 4.      居住在 {{hero.livesIn}} -->
<!-- 5.      特长是 {{hero.power}} -->
<!-- 6.     -->
<!-- 清单 11-16 -->
<!-- 调用方法以链接到详情屏幕 -->
```

清单 11-17 使用路由器服务上的 `navigate()` API 在链接到路由时传递参数。`navigate()` 函数的参数是一个数组。第一个参数是 URL。接下来提供所有路由参数。在代码示例中，我们提供了 `heroName` 路由参数（见第 2 行）。

```typescript
navigateToHeroDetails(heroName: string){
this.router.navigate(["/hero", heroName]);
}
// 清单 11-17
// 使用路由器服务实例进行导航
```

## 可选路由参数

清单 11-17 中的路由器配置将路由参数设为必填。例如，不带英雄名称的 `/hero/` 不符合该模式。因此，该路由和组件不会被调用。

有些情况下，路由参数是可选的。例如，考虑列表屏幕上的排序顺序。我们可以使用默认的升序（按名称）排序。如果 URL 明确指定了降序，则以降序显示列表。顺序字段在 URL 中可能存在，也可能不存在。

在 URL 中，可选参数通常使用查询字符串指定。决定排序顺序（参见 `http://localhost:4200/heroes?sortOrder=descending`）。

要访问可选的查询字符串参数，我们继续使用 `ActivatedRoute` 对象。在该对象上，使用 `queryParams` 可观察对象而不是 `params` 可观察对象。清单 11-18 从查询字符串中检索可选的排序顺序。

```
考虑清单 11-18 中第 4 到 13 行之间的代码。条件逻辑检查 `sortOrder` 字段是否已定义且其值是否为降序（第 6 行）。由于这是一个可选参数，如果未定义（或明确指定为升序），我们将按升序显示超级英雄列表。

#### 注意

我们使用 `_.sortBy` 函数。它是一个 lodash 实用工具 API。要从 lodash 导入并使用此类工具，请在文件顶部使用以下导入语句。

```javascript
import * as _ from 'lodash';
```

我们也可以在快照上使用 `queryParams`。再次重申，快照是某一时间点的值。`Observable` 会订阅 URL 的更改，因此是首选方案。除非我们在 URL 更改时显式调用代码来更新值，否则快照不会更新。在`代码清单 11-19`中，我们简化了`代码清单 11-18`以使用快照。如果无需担心在给定路由配置下 URL 和参数会发生变化，这种方法非常有用。

```typescript
ngOnInit() {
const sortOrder = this.route.snapshot.queryParams.sortOrder;
if (sortOrder && sortOrder === "descending"){
this.heroes= _.sortBy(this.heroes, 'name').reverse()
} else {
this.heroes= _.sortBy(this.heroes, 'name');
}
}
// 代码清单 11-19：使用快照而非 Observable 来检索可选查询参数
```

`图 11-5` 显示了结果。按名称降序排列为：Spiderman、Chhota Bheem 和 Batman。

![../images/475625_1_En_11_Chapter/475625_1_En_11_Fig5_HTML.jpg](img/475625_1_En_11_Fig5_HTML.jpg)

`图 11-5`：使用可选查询字符串按超级英雄名称降序排列

## 使用可选路由参数进行链接

为了演示如何使用可选路由参数进行链接，让我们更新代码示例。在头部创建两个按钮，分别用于按升序和降序排列列表。在`图 11-6`中，`List (Descending)` 按钮链接到 `/heroes?sortOrder=descending`，`List (Ascending)` 按钮链接到 `/heroes?sortOrder=ascending`。

![../images/475625_1_En_11_Chapter/475625_1_En_11_Fig6_HTML.jpg](img/475625_1_En_11_Fig6_HTML.jpg)

`图 11-6`：通过可选路由参数链接重新排列超级英雄列表

`代码清单 11-20` 使用了 `routerLink` 指令和 `queryParams` 来定义可选参数。可选参数以 JSON 对象的形式传递，该指令会将其转换为 URL 中的查询字符串。`图 11-7` 显示了由 `queryParams` 生成的查询字符串。

![../images/475625_1_En_11_Chapter/475625_1_En_11_Fig7_HTML.jpg](img/475625_1_En_11_Fig7_HTML.jpg)

`图 11-7`：由 Router Link 指令生成的可选查询字符串参数

```html
List (Order Descending)
List (Order Ascending)
// 代码清单 11-20：`queryParams` 与 `routerLink` 结合使用
```

如你在`代码清单 11-19`和`代码清单 11-20`中所见，我们可以使用路由服务实例并调用其 API。这可以在 TypeScript 文件组件中的按钮点击事件中使用。`代码清单 11-21` 使用了 TypeScript 文件组件中处理点击事件的方法。我们向路由服务的 `navigate` 方法传递了一个额外的 `queryParams` 对象。

```typescript
getHeroListDescending(){
this.router.navigate(['/heroes'], {queryParams:{sortOrder: 'descending'}});
}
// 代码清单 11-21：`queryParams` 与路由服务实例及 Navigate API 结合使用
```

在`代码清单 11-22`中，`getHeroListDescending` 在按钮点击时被调用。

```html
List (Order Descending)
// 代码清单 11-22：通过 TypeScript 文件组件中的处理程序创建带（降序）链接的列表
```

## 默认路由

考虑`代码清单 11-22`和`代码清单 11-23`中的路由配置。如果用户没有指定路径，应用程序需要一个默认路径。假设我们决定将列表页面设为默认页面。我们可以按如下方式定义一个新路由。当我们尝试通过 `http://localhost:4200/` 访问应用程序时，它会自动重定向到 `http://localhost:4200/heroes`。

```typescript
const routes: Routes = [
// 为简洁起见，移除了其他路由
{
path: "",
redirectTo: "/heroes",
pathMatch: "full"
}
];
@NgModule({
imports: [RouterModule.forRoot(routes)],
exports: [RouterModule]
})
export class AppRoutingModule { }
// 代码清单 11-23：配置的默认路由
```

注意 `pathMatch`。值 `full` 表示路径必须完全匹配。在本例中，它是一个空字符串。它可以是任何值，但不能是空字符串。

## 指向一个组件或页面的多个路由

想象一个场景，我们需要使用多个路径指向同一个页面。以 `/heroes` 路由为例。我们借助 `SuperheroListComponent` 展示一个超级英雄列表。假设我们也需要通过 `/list` 路由访问同一页面。使用`代码清单 11-24`中的路由配置。使用 `redirectTo` 字段配合新路径 `list`。它会将 `http://localhost:4200/list` 重定向到 `http://localhost:4200/heroes`。

```typescript
{
path: "list",
redirectTo: "/destinations",
}
// 代码清单 11-24：指向一个组件或页面的附加路由
```

我们可以使用一个附加字段：`pathMatch`。`代码清单 11-25`中的值 `prefix` 更新了配置，使得任何以 `list` 开头的 URL 路径都会重定向到英雄页面。

```typescript
{
path: "list",
redirectTo: "/heroes",
pathMatch: "prefix"
}
// 代码清单 11-25：使用 pathMatch
```

新的配置会将 `http://localhost:4200/list/test` 或 `http://localhost:4200/list/heroes` 重定向到 `http://localhost:4200/heroes`。但是，如果列表不在开头，则重定向会失败。例如，`http://localhost:4200/test/list/heroes` 将无法重定向。

## 未定义路由

如果用户试图加载一个未在应用程序和路由配置中定义的路径，应用程序可以决定重定向到默认路由或错误页面。考虑`代码清单 11-26`中的路由配置来处理未定义路由。注意第 12 行到第 15 行的最后一个路由配置对象。路径配置使用通配符（`**`）。如果试图访问一个未定义的路由（例如，`localhost:4200/dummy`），它会重定向到 `/heroes`。

```typescript
1\.  ngOnInit() {
2\.    this.route
3\.      .queryParams
4\.      .subscribe( (p) => {
5\.      // 是否定义了排序顺序且其值为降序。
6\.        if (p.sortOrder && p.sortOrder === "descending"){
7\.        // reverse() 函数对数组中的项目进行降序排列。
8\.          this.heroes = _.sortBy(this.heroes, 'name').reverse();
9\.        } else {
10\.       // 数组按升序排序
11\.          this.heroes = _.sortBy(this.heroes, 'name');
12\.        }
13\.      });
14\.  }
// 清单 11-18
// 访问 queryParams 可观察对象
```

```
1\. const `routes`: `Routes` = [
2\.  {
3\.    `path`: "heroes",
4\.    `component`: `SuperheroListComponent`
5\.  },
6\.  // 为简洁起见，移除了其他路由
7\.  {
8\.    `path`: "",
9\.    `redirectTo`: "/heroes",
10\.    `pathMatch`: "full"
11\.  },
12\.  {
13\.    `path`: "**",
14\.    `redirectTo`: "/heroes"
15\.  }
16.];
// 代码清单 11-26：如果尝试访问未定义路由，则重定向到默认路由 /heroes
```

我们也可以显示一个错误页面，提示用户尝试访问了不存在的路由。考虑代码清单 11-27和图 11-8。代码清单 11-27 使用了组件而非 `redirectTo`（与使用通配符路由路径的代码清单 11-26 不同）。注意最后一个路由配置对象（第 13 到 16 行）中的路由路径通配符。

![../images/475625_1_En_11_Chapter/475625_1_En_11_Fig8_HTML.jpg](img/475625_1_En_11_Fig8_HTML.jpg)

图 11-8：未定义路由的错误组件

```
1\. import { `ErrorPageComponent` } from './superheroes-material-design/error-page/error-page.component';
2\. const `routes`: `Routes` = [
3\.  // 为简洁起见，移除了其他路由
4\.  {
5\.    `path`: "list",
6\.    `redirectTo`: "/heroes"
7\.  },
8\.  {
9\.    `path`: "",
10\.    `redirectTo`: "/heroes",
11\.    `pathMatch`: "full"
12\.  },
13\.  {
14\.    `path`: "**",
15\.    `component`: `ErrorPageComponent`
16\.  }
17\. ];
// 代码清单 11-27：未定义路由的错误页面
```

### 注意

通配符路由必须位于配置中的最后一个路由。该对象在整个路由配置中的顺序非常重要。通配符配置会匹配所有路由（`**`）。如果它位于开头，则会始终加载错误页面或重定向到默认路由。如果将其放在路由配置的开头，它将阻塞整个应用程序。

### 总结

路由是构建单页应用（SPA）的必备功能。Angular 开箱即用地提供了路由功能。本章首先介绍了如何导入和使用路由包、服务、指令和组件等内容。

本章描述了路由配置，并解释了额外的路由配置，包括创建默认路由、管理多路由（或 URL）对应的单一视图，以及处理未定义的路由。

本章还介绍了 `RouterOutlet` 组件，它是一个用于加载指定路由视图、路由参数（`params`）和链接到特定路由的占位符。路由参数可以通过两种方式读取：使用可观察对象（Observable）或使用时间点快照（Snapshot）。

### 练习

为恐龙应用添加路由。创建一个显示恐龙列表的新组件。使用 Material Design 卡片来显示列表中的每只恐龙。使用名为 `/dino-list` 的路由绑定到列表视图和该组件。

在 `/dinosaur/:dinosaurName` 路由下创建另一个组件，用于显示特定恐龙的信息。

将 `dino-list` 与 `/dinosaur/:dinosaurName` 路由链接起来。当用户在列表界面中点击某只恐龙时，会传递选中的恐龙名称或 ID。该名称或 ID 用于查询并显示该恐龙的所有信息。

将恐龙列表页面设为默认路由。如果用户尝试访问未定义的路由，则重定向到恐龙列表页面。