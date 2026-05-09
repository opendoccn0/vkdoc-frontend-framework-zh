# 15. Material Design：警报与对话框

警报和对话框一直是 UI 应用程序不可或缺的组成部分。它们以 UI 弹出层的形式显示需要用户关注的消息和信息。这些 UI 范式大多位于原始界面的上层。尽管在提示用户以及传达重要内容和消息时它们是必需的，但不应同时显示多个警报或弹出窗口。过度使用警报和对话框可能导致糟糕的用户体验。

本章描述的对话框和警报遵循 Material Design 规范。我们首先介绍 Material 对话框。本章提供了入门指南、在示例应用程序中的使用方法以及各种配置。

本章将介绍底部工作表。此控件通常用于显示菜单、选项和提示。本章将解释如何将底部工作表集成到 Angular 应用程序中，以及在集成其他 Angular Material 组件时所遵循的一致方法。

最后，本章讨论使用 snack bar 来显示警报和消息。

## Material 对话框

Angular Material 提供了一种符合 Material Design 原则的对话框实现。它在打开和关闭对话框时提供相同的外观和动画效果。Material 对话框的组件和指令是现成的且易于使用。

对话框可以包含详细的文本和图片。该 UI 范式支持复杂的内容和多个操作。在图 15-1 中，用户协议显示在一个 Material 对话框中。它允许用户选择同意或取消。

![../images/475625_1_En_15_Chapter/475625_1_En_15_Fig1_HTML.jpg](img/475625_1_En_15_Fig1_HTML.jpg)

**图 15-1** 示例 Material 对话框组件

### 入门指南

要使用 Angular Material 的模式对话框，请导入包含组件和指令的模块。在清单 15-1 中，所有 Material Design 组件都封装在 `superheroes-material-design.module.ts` 中。

从 Angular Material 仓库导入 `MatDialogModule`。将其导入到涵盖示例应用程序中所有 Material Design 代码的 `NgModule`（Angular 模块）中。

```
import { MatDialogModule } from '@angular/material/dialog';
@NgModule({
declarations: [
// 为简洁起见省略了代码
],
imports: [
MatDialogModule,
],
exports: [
// 为简洁起见省略了代码
],
entryComponents: []
})
export class SuperheroesMaterialDesignModule { }
清单 15-1
导入 Angular Material 对话框模块
```



### 示例：确认取消

在示例应用中，我们考虑这样一个场景：在创建新超级英雄时显示一条确认消息。我们通过 Material 对话框来实现。接下来，我们将编辑 `CreateSuperheroComponent`，使用模态对话框来显示确认消息。

我们将 Material 对话框的代码封装在一个新组件中。使用 Angular CLI 命令创建一个新组件。清单 15-2 在 `superheroes-material-design` 模块中创建了该组件。组件命名为 `CancelConfirmDialogComponent`。

```
ng g component superheroes-material-design/cancel-confirm-dialog
清单 15-2
创建模态对话框的组件
```

新创建的组件需要作为入口组件添加到 `SuperheroMaterialDesignModule` 中。这是 Angular 编译器所必需的。请参考清单 15-3。更新 `entryComponents` 数组以包含 `CancelConfirmDialogComponent`。第 1 行和第 5 行由 Angular CLI 添加。请参阅第 13 行，我们将该组件作为入口组件更新到模块中。

```
1\. // 导入
import { MatDialogModule } from '@angular/material/dialog';
import { CancelConfirmDialogComponent } from './cancel-confirm-dialog/cancel-confirm-dialog.component';
2\. @NgModule({
3\.  declarations: [
4\.    // 为简洁起见，省略了部分代码
5\.      CancelConfirmDialogComponent
6\.  ],
7\.  imports: [
8\.    MatDialogModule,
9\.  ],
10\.  exports: [
11\.    // 为简洁起见，省略了部分代码
12\.  ],
13\.  entryComponents: [CancelConfirmDialogComponent]
14\. })
15\. export class SuperheroesMaterialDesignModule { }
清单 15-3
在 Angular 模块中声明确认取消对话框
```

我们使用以下指令来创建 Material 对话框。清单 15-3 构建了一个 Material 对话框。它是该组件的 HTML 模板。图 15-2 展示了结果。

- `mat-dialog-title`：对话框的标题。即使对话框的内容或正文滚动，标题也会始终显示。请参阅清单 15-3 中的第 1、2 和 3 行。
- `mat-dialog-content`：对话框的工作区或主要内容。当内容超过对话框的预设高度时，会显示滚动条。请参阅清单 15-3 中的第 4、5 和 6 行。
- `mat-dialog-actions`：对话框的页脚部分。与标题一样，始终显示。通常包含“确认”、“取消”等操作按钮。请参阅清单 15-3 中的第 7 至 10 行。
- `mat-dialog-close`：该指令作用于操作或按钮。点击后会关闭对话框。在清单 15-4 中，请参阅第 8 和 9 行。注意指定的 JSON。其中的字段名和值是任意的。

它会将 JSON 结果返回给父组件。在示例中，我们通过提供“确定”或“取消”按钮的标题来标识点击的按钮。父组件接收此 JSON 并做出相应决策。

```
1\. 
2\.  你确定吗？
3\. 
4\. 
5\.  你确定要取消且不保存数据吗？
6\. 
7\. 
8\.   确定
9\.   取消
10\. 
清单 15-4
模态对话框 HTML 模板
```

图 15-2 展示了结果。

![../images/475625_1_En_15_Chapter/475625_1_En_15_Fig2_HTML.jpg](img/475625_1_En_15_Fig2_HTML.jpg)

图 15-2

创建超级英雄时点击取消弹出的 Material 对话框

### 启动 Material 对话框

到目前为止，我们已经创建了一个在点击“取消”按钮时显示的对话框。接下来，我们将从 `CreateSuperheroComponent` 启动清单 15-4 中的组件。它是 Material 对话框的父组件。请记住，`CreateSuperheroComponent` 有一个用于接收超级英雄信息的详细表单。如果用户选择放弃创建超级英雄，她可以点击“取消”按钮。应用程序会显示一个对话框来确认取消操作。

我们使用 `MatDialog` 服务来启动对话框。将该服务导入并注入到 `CreateSuperheroComponent` 中。在清单 15-5 中，请注意第 3 行的构造函数，它注入了该服务。

```
1\. // 导入
import { MatDialog, MatDialogRef } from '@angular/material/dialog';
import { CancelConfirmDialogComponent } from '../cancel-confirm-dialog/cancel-confirm-dialog.component';
2\. // 为简洁起见，省略了部分代码
3\. export class CreateSuperheroComponent implements OnInit {
4\.  constructor(private dialog: MatDialog) {
5\.  }
6\.  cancelHeroCreation() {
7\.    const ref: MatDialogRef = this.dialog.open(CancelConfirmDialogComponent);
8\.    ref.afterClosed().subscribe( (data) => {
9\.      if(data.clicked === "Ok"){
10\.        // 在此处重置表单
11\.      } else if(data.clicked === "Cancel"){
12\.        // 不执行任何操作。取消任何导致离开该组件的事件。
13\.      }
14\.    });
15\.  }
16.}
清单 15-5
启动 Material 对话框
```

取消操作会调用 `cancelHeroCreation()` 函数，该函数在第 6 行定义。接下来，要启动在清单 15-5 中创建的对话框组件，我们在服务实例（`this.dialog`）上调用 `open()` 函数。使用带有输入参数和对话框组件类引用的 `open()` 函数，该类引用在第 1 行中导入。

在第 7 行，`open` 函数返回对话框组件的引用。它被赋值给一个类型为 `ModelDialogRef` 的变量 `ref`。它还使用了一个泛型类型，我们为其指定了在清单 15-5 中创建的组件名称。

我们已经启动了模态对话框。接下来，我们需要编写根据用户选择进行操作的逻辑。她可以确认放弃创建超级英雄，也可以继续使用创建表单。无论哪种情况，只要用户做出选择，模态对话框就会关闭。

为此，我们调用 `afterClosed()`，它返回一个可观察对象。订阅它（参见第 8 至 14 行）。当用户完成与模态对话框的交互时，成功回调被调用。用户可以点击“确定”按钮或“取消”按钮。根据选择，父组件决定是重置表单还是什么都不做。

从清单 15-5（第 8 和 9 行）中的 Material 对话框返回的 JSON 对象，会在父组件的 `subscribe` 成功处理器中接收到（参见清单 15-5 中的第 8 行）。



### 将数据发送至 Material 对话框

在打开 Material 对话框时，我们可提供额外的参数。数据是父组件能够提供给 Material 对话框的信息之一。在清单 15-6 中，父组件提供了一条在 Material 对话框中显示的消息。参见第 3 到第 5 行。

```
--- create-superhero.component.ts ---
1.    let ref: MatDialogRef
2.        = this.dialog.open(CancelConfirmDialogComponent, {
3.          data: {
4.            message: "Create Superhero action attempted to be cancelled"
5.          }
6.        });
清单 15-6
向 Material 对话框提供数据
```

为了访问数据，需要将该对象注入模态对话框组件的构造函数中。使用 `MAT_DIALOG_DATA` 令牌来标识对话框数据。参见清单 15-7。

```
--- cancel-confirm-dialog.component.ts ---
1. import { MatDialogRef, MAT_DIALOG_DATA } from '@angular/material/dialog';
2. @Component({
3.     // 为简洁起见删除了代码
4. })
5. export class CancelConfirmDialogComponent implements OnInit {
6.  message: string;
7.  constructor(public dialogRef: MatDialogRef,
8.    @Inject(MAT_DIALOG_DATA) data: { message: string}) {
9.      this.message = data.message;
10.  }
11. }
清单 15-7
访问由父组件提供的数据
```

注意 在第 8 行中，我们为了简洁使用了匿名类型。也可以改用预定义的类。

`data` 对象和 `message` 字段是父组件在第 9 行提供的数据。我们在类属性中设置 `message`，该属性将在 HTML 模板中使用。它会在对话框中显示此消息。

在启动对话框时，我们可以设置以下参数（或配置）。清单 15-8 是一个示例，除了提供文本（或数据）之外，还设置了高度、宽度和背景遮罩。图 15-3 显示了结果。将其与未提供任何配置的图 15-2 进行比较。

- **id**：覆盖对话框默认的自动生成 ID
- **width**：对话框的预定义宽度，包含单位，如像素（px）、点（pt）等
- **minWidth**：对话框的预定义最小宽度，包含单位，如像素（px）、点（pt）等。如果内容不适合提供的宽度，对话框会增大。即使内容更小，也至少会以这个宽度显示。
- **height**：对话框的预定义高度，包含单位，如像素（px）、点（pt）等
- **minHeight**：对话框的预定义最小高度，包含单位，如像素（px）、点（pt）等。如果内容不适合提供的高度，对话框会增大。即使内容更小，也至少会以这个高度显示。
- **panelClass**：面板的 CSS 类。会覆盖默认值。
- **position**：设置对话框位置的值，可选 top、bottom、left 或 right。
- **autoFocus**：自动聚焦到对话框中的第一个元素。
- **disableClose**：如果为 true，则对话框不会通过键盘 Esc 键或点击对话框外部区域来关闭。
- **hasBackdrop**：如果为 false，则对话框不会添加一层变暗的背景幕布覆盖父组件。

```
let ref: MatDialogRef
= this.dialog.open(CancelConfirmDialogComponent, {
width: "800px",
height: "200px",
data: {
message: "Create Superhero action attempted to be cancelled"
},
hasBackdrop: true
});
清单 15-8
使用配置启动 Material 对话框
```

结果如图 15-3 所示。

![../images/475625_1_En_15_Chapter/475625_1_En_15_Fig3_HTML.jpg](img/475625_1_En_15_Fig3_HTML.jpg)

图 15-3

由父组件通过配置启动的 Material 对话框

### 为 Material 对话框提供默认配置

我们可以在模块级别提供默认配置。该配置适用于所有 Material 对话框实例。如果不想自定义每个模态对话框实例，这很有用。相反，在整个模块中使用这些参数（或配置）有助于保持外观、感觉和行为的一致性。

清单 15-9 使用了 `MAT_DIALOG_DEFAULT_OPTIONS` 提供者令牌。其类型为 `InjectionToken<MatDialogConfig<any>>`。此 Material 对话框配置由模块级别的提供者提供，因此适用于该模块的所有相关组件。

```
import { MatDialogModule, MAT_DIALOG_DEFAULT_OPTIONS } from '@angular/material/dialog';
@NgModule({
declarations: [
// 为简洁起见删除了代码
],
imports: [
// 为简洁起见删除了代码
],
exports: [
// 为简洁起见删除了代码
],
providers:[
{
provide: MAT_DIALOG_DEFAULT_OPTIONS,
useValue: {
minWidth: "1020px",
minHeight: "800px",
hasBackdrop: true,
disableClose:false
}
}
],
entryComponents: [CancelConfirmDialogComponent]
})
export class SuperheroesMaterialDesignModule { }
清单 15-9
Material 对话框默认配置
```



### 向父组件发送数据

回顾我们之前创建的 Material 对话框。清单 15-10 中的两行代码展示了“确认”和“取消”按钮。

```
Ok
Cancel
```
*清单 15-10（清单 15-9 的部分代码片段）Material 对话框中的“确定”和“取消”按钮*

我们使用 `mat-dialog-close` 指令向父组件发送数据。这些数据标识了用户在 Material 对话框中选择的按钮。父组件会根据用户的选择决定是清除表单还是不做任何操作。

另外，我们也可以使用 Material 对话框的引用来实现从对话框组件到父组件的通信。请参考图 15-4。我们在章节开头简要提到了这个用例。假设用户协议对话框是从工具栏启动的。在图 15-4 中，Material 对话框组件显示了用户协议的内容。当用户在文本字段中输入姓名并提交表单时，工具栏就会接收到这些数据。图 15-4 展示了用户名。

要访问对话框引用，需要将 `ModelDialogRef` 服务注入到 Material 对话框组件（即显示用户协议的组件）中。参见清单 15-10。我们在清单 15-11 中对 `CancelConfirmDialog` 也做了同样的操作。

```
export class SoftwareAgreementComponent implements OnInit {
constructor(public dialogRef: MatDialogRef) {
}
}
```
*清单 15-11：注入 Material 对话框引用*

![../images/475625_1_En_15_Chapter/475625_1_En_15_Fig4_HTML.jpg](img/475625_1_En_15_Fig4_HTML.jpg)

*图 15-4：从 Material 对话框向父组件传递数据*

考虑清单 15-12 中点击“同意”按钮时的函数。我们使用一个对话框引用变量并关闭模态对话框。传递两个信息字段：所选按钮的标题（同意/取消）以及用户输入的全名。

```
onAgree(){
this.dialogRef.close({
clicked: "agree",
fullName: this.fullName
});
}
```
*清单 15-12：关闭对话框并向父组件发送数据*

这实现了与 `mat-dialog-close` 类似的功能。但是，`mat-dialog-close` 是一个在 HTML 模板中使用的指令。它用于关闭模态对话框，提供了有限但常用且现成的功能。

`MatDialogRef` 提供了更精细的控制。我们可以选择有条件地关闭对话框、执行额外的操作等等。我们可以将复杂的内容或 JSON 对象发送回父组件，而这在 HTML 模板中直接使用指令是难以实现的。

父组件像之前一样访问对话框状态。清单 15-12（用户协议示例）与清单 15-13 中的第 8 到 13 行类似。我们展示了在组件上从模态对话框访问的姓名字段。

```
dialogRef.afterClosed()
.subscribe(
(data) => this.fullName = data.fullName
);
```
*清单 15-13：访问从对话框获取的数据*

## 底部操作面板（Bottom Sheet）

底部操作面板提供补充内容和警报。我们可以用它来显示可用选项列表、菜单项等。

顾名思义，它位于页面底部。考虑超级英雄应用程序中的一个示例。对于选定的记录，可以在底部操作面板中显示可执行操作的列表。图 15-5 显示了分享、打印、发送消息或删除选定超级英雄的选项。

与 Material 对话框类似，底部操作面板支持从多个可用操作中进行选择。它可能不会像对话框那样占用那么多屏幕空间。这种 UI 模式适用于那些不需要展示复杂信息的针对性操作。

![../images/475625_1_En_15_Chapter/475625_1_En_15_Fig5_HTML.jpg](img/475625_1_En_15_Fig5_HTML.jpg)

*图 15-5：Material Design 底部操作面板*

### 入门指南

要使用 Angular Material 的底部操作面板，需要导入包含组件和指令的 `MatBottomSheetModule`。在清单 15-14 中，所有 Material Design 组件都封装在 `superheroes-material-design.module.ts` 中。

将 `MatBottomSheetModule` 从 Angular Material 仓库导入到封装了示例应用程序中所有 Material Design 代码的 `NgModule`（Angular 模块）中。

```
import { MatBottomSheetModule } from '@angular/material/bottom-sheet';
@NgModule({
declarations: [
// 为简洁起见，省略了代码
],
imports: [
MatBottomSheetModule,
],
exports: [
// 为简洁起见，省略了代码
],
entryComponents: []
})
export class SuperheroesMaterialDesignModule { }
```
*清单 15-14：导入 Angular Material 底部操作面板模块*

让我们继续讨论与 Material 对话框相关的用例。在放弃创建新超级英雄时，我们会显示一条确认消息（点击“取消”按钮时）。我们可以使用底部操作面板（而不是 Material 对话框）来实现。让我们编辑“创建超级英雄组件”，使用底部操作面板来显示确认消息（见图 15-6）。

![../images/475625_1_En_15_Chapter/475625_1_En_15_Fig6_HTML.jpg](img/475625_1_En_15_Fig6_HTML.jpg)

*图 15-6：使用底部操作面板进行取消确认*

我们将底部操作面板的代码封装在一个新的组件中。使用 Angular CLI 命令创建一个新组件。清单 15-15 在 `superheroes-material-design` 模块中创建了该组件。该组件被命名为 `CancelConfirmBottomSheetComponent`。

```
ng g component superheroes-material-design/cancel-confirm-bottomsheet
```
*清单 15-15：创建一个用于创建模态对话框的组件*

与 Material 对话框一样，底部操作面板需要在 `superhero-material-design` 模块中注册为入口组件。这对于 Angular 编译器是必需的。清单 15-16 中的第 1 行导入了新创建的组件。第 12 行将该组件添加到了 Angular 模块的 `entryComponents` 数组中。

```
1\. import { CancelConfirmBottomSheetComponent } from './cancel-confirm-bottomsheet/cancel-confirm-bottomsheet.component';
2\. @NgModule({
3\.  declarations: [
4\.    // 为简洁起见，省略了代码
5\.  ],
6\.  imports: [
7\.    MatBottomSheetModule,
8\.  ],
9\.  exports: [
10\.   // 为简洁起见，省略了代码
11\.  ],
12\.  entryComponents: [CancelConfirmBottomSheetComponent]
13.})
export class SuperheroesMaterialDesignModule { }
```
*清单 15-16：导入 Angular Material 对话框模块*

接下来，编辑新创建的底部操作面板组件的 HTML 模板。我们在这里显示确认消息（见清单 15-17）。

```
1\. 
2\.  
3\.    确定吗？
4\.  
5\.  
6\.    您确定要取消而不保存数据吗？
7\.    {{ message }}
8\.  
9\.  
10\.  
11\.    确定
12\.    取消
13\.  
14\. 
```
*清单 15-17：底部操作面板中的表单取消确认消息*

注意 `mat-divider` 组件在第 9 行。它是消息和操作按钮之间的水平分隔线。

第 11 和 12 行（`onOkClick()` 和 `onCancelClick()`）显示了点击事件与 TypeScript 组件函数的数据绑定。请参考清单 15-17 中的相应代码。底部操作面板组件与父组件通信，并传递底部操作面板的状态。它会传递用户是点击了“确定”按钮还是“取消”按钮的信息。完整代码请参见清单 15-18。



```typescript
1. import { MatBottomSheetRef } from '@angular/material/bottom-sheet';
2. @Component({
3.  // removed code snippet for brevity
4. })
5. export class CancelConfirmBottomSheetComponent implements OnInit {
6.  constructor(private bottomSheetRef: MatBottomSheetRef) { }
7.  ngOnInit() {
8. }
9.  onOkClick(){
10.    this.bottomSheetRef.dismiss({ clicked: "Ok"});
11.  }
12.  onCancelClick(){
13.    this.bottomSheetRef.dismiss({ clicked: "Cancel"});
14.  }
15.}
```

（代码清单 15-18 底部操作表 TypeScript 文件组件）

在构造函数（第 6 行）中，我们注入了`MatBottomSheetRef`变量，它引用了底部操作表。我们使用此引用变量在点击事件处理函数和取消事件处理函数中关闭底部操作表。

当我们创建并显示底部操作表时（在父组件中），引用也会返回给父组件。父组件可以订阅`BottomSheetRef`中的可观察对象（`Observables`）。该订阅有助于接收来自子组件（底部操作表是子组件）的数据，并执行“关闭”等操作。这次，关闭操作可以从父组件执行。

在第 10 行和第 13 行中，`dismiss` API 接受一个 JSON 对象作为输入参数。在此示例中，我们传递了关于“OK”或“Cancel”按钮是否已被点击的信息。

在代码清单 15-19 中，父组件订阅了从底部操作表接收数据的可观察对象。该可观察对象由`afterDismissed()`函数返回，该函数仅在关闭底部操作表后流式传输事件（参见第 3 行）。

```typescript
1.  cancelCreate(){
2.      let ref = this.bottomSheet.open(CancelConfirmBottomSheetComponent);
3.      ref.afterDismissed().subscribe( data => {
4.        if(data.clicked === "Ok"){
5.          // Reset form here
6.        }else if(data.clicked === "Cancel"){
7.        // Do nothing. Cancel any events that navigate away from the component.
8.       }
9.     });
10. )
```

（代码清单 15-19 父组件订阅来自底部操作表的可观察对象）

### 发送数据到底部操作表

我们可以在打开底部操作表时提供额外的参数（或配置）。`Data`是父组件可以提供给底部操作表的信息之一。代码清单 15-20 提供了一条要在 Material 对话框中显示的消息（参见第 3 行至第 5 行）。

```typescript
1.      let ref = this.bottomSheet.open(CancelConfirmBottomSheetComponent,
2.        {
3.          data: {
4.          message: "Create Superhero action attempted to be cancelled"
5.        }
6.      });
```

（代码清单 15-20 向底部操作表提供数据）

要访问该数据，需要将对象注入到取消确认底部操作表组件的构造函数中。使用`MAT_BOTTOM_SHEET_DATA`令牌来标识底部操作表数据（参见代码清单 15-21）。

```typescript
1. import { MatBottomSheetRef, MAT_BOTTOM_SHEET_DATA } from '@angular/material/bottom-sheet';
2. export class CancelConfirmBottomSheetComponent implements OnInit {
3.  message: string;
4.  constructor(private bottomSheetRef: MatBottomSheetRef,
5.      @Inject(MAT_BOTTOM_SHEET_DATA) bottomsheetData:{ message:string}) {
6.        this.message = bottomsheetData.message;
7. }
```

（代码清单 15-21 访问父组件提供的数据）

> **注意**：在第 5 行中，为了简单起见，我们使用了匿名类型。我们可以改用预定义的类。

`bottomsheetData`对象和`message`字段是父组件提供的值。在第 6 行中，我们在类变量上设置了一个`message`，该变量用于 HTML 模板中。它会在底部操作表上显示消息。请参阅代码清单 15-22。

```html
Are you sure to cancel without saving the data?

{{message}}
```

（代码清单 15-22 HTML 模板显示消息（如果可用））

以下是我们可以在底部操作表上设置的其他配置：

- **`panelClass`**：面板的 CSS 类。覆盖默认值。
- **`autoFocus`**：自动聚焦到底部操作表中的第一个元素。
- **`disableClose`**：如果为`true`，则不会通过键盘退出键或点击底部操作表区域外部来关闭底部操作表。
- **`hasBackdrop`**：如果为`false`，则底部操作表不会添加一个使背景父组件变暗的层。

### 为底部操作表提供默认配置

我们可以在模块级别提供默认配置。它将被底部操作表的所有实例使用。这有助于在视觉风格和行为上保持一致。

代码清单 15-23 使用了`MAT_BOTTOM_SHEET_DEFAULT_OPTIONS`提供程序键。其类型为`InjectionToken<MatBottomSheetConfig<any>>`。

```typescript
import { MatBottomSheetModule, MAT_BOTTOM_SHEET_DEFAULT_OPTIONS } from '@angular/material/bottom-sheet';
@NgModule({
declarations: [
// Removed code for brevity
],
imports: [
MatBottomSheetModule,
// Removed code for brevity
],
exports: [
// Removed code for brevity
],
providers:[
{
provide: MAT_BOTTOM_SHEET_DEFAULT_OPTIONS,
useValue: {
hasBackdrop: false,
disableClose: true
}
}
],
entryComponents: [CancelConfirmBottomSheetComponent]
})
export class SuperheroesMaterialDesignModule { }
```

（代码清单 15-23 底部操作表默认配置）

## Snack-bar

Snack-bar 对于显示警报和消息非常有用。这些消息不会中断用户。根据配置，较不重要的消息会在规定的毫秒数后自动消失。这有助于用户不被所有消息和通知分散注意力。

典型的 snack-bar 消息显示在页面底部中央。但是，它可以重新定位到页面的任何角落。Snack-bar 可能有一个用于处理警报的操作。或者，它可能没有任何操作，并在几秒后自动关闭。

![../images/475625_1_En_15_Chapter/475625_1_En_15_Fig7_HTML.jpg](img/475625_1_En_15_Fig7_HTML.jpg)

（图 15-7 Material Design snack-bar）


好的，作为一名高级文档工程师和翻译员，我将严格遵循您的注意事项和示例格式，将给定的英文文本翻译成中文。


## 开始使用

要使用 Angular Material 的 snack-bar，需要导入包含组件和指令的 `MatSnackBarModule`。在清单 15-24 中，所有 Material Design 组件都包含在 `superheroes-material-design.module.ts` 文件中。

将 `MatSnackBarModule` 从 Angular Material 仓库导入到包含示例应用中所有 Material Design 代码的 `NgModule`（Angular 模块）中。

```typescript
import { MatSnackBarModule } from '@angular/material/snack-bar';
@NgModule({
declarations: [
// 为简洁起见，此处代码已省略
],
imports: [
MatSnackBarModule,
],
exports: [
// 为简洁起见，此处代码已省略
],
entryComponents: []
})
export class SuperheroesMaterialDesignModule { }
```

为了演示如何使用 snack-bar 显示警报，假设删除记录时发生了错误。为简化代码示例，当用户在超级英雄详情界面点击“删除”按钮时，会显示 snack-bar 警报。

现在，导入 snack-bar 所需的 Angular 模块后，将 `MatSnackBar` 服务注入到 `SuperheroProfileComponent` 中。我们使用此实例来显示 snack-bar 警报。请参阅清单 15-25。

```typescript
1\. import { MatSnackBar } from '@angular/material/snack-bar';
2\. @Component({
3\.  // 为简洁起见，此处代码已省略
4\. })
5\. export class SuperheroProfileComponent implements OnInit, OnChanges {
6\.   constructor(private matSnackBar: MatSnackBar) {
8\.   }
9\. }
```

使用注入的 snack-bar 服务按需显示警报。清单 15-26 显示了一条错误消息。`open()` 函数的第一个参数是显示在 snack-bar 中的消息。第二个参数是 snack-bar 中操作按钮的标题。图 15-8 显示了效果。

![../images/475625_1_En_15_Chapter/475625_1_En_15_Fig8_HTML.jpg](img/475625_1_En_15_Fig8_HTML.jpg)

**图 15-8** 删除操作失败后的 Snack-bar 警报

```typescript
showDeleteError(){ // 当删除操作出错时调用。
this.matSnackBar.open("尝试删除时出错", "好的！");
}
```

以下是在显示 snack-bar 时可以使用的其他配置。

- **duration**：以指定的毫秒数显示 snack-bar。超时后，如果指定了值，它会自动关闭。
- **horizontalPosition**：将 snack-bar 放置在屏幕的左侧、中间或右侧。可能的值为 `"start"` 或 `"left"`， `"center"`， `"end"` 或 `"right"`。
- **verticalPosition**：将 snack-bar 放置在顶部或底部。
- **panelClass**：可应用于 snack-bar 的 CSS 类列表。
- **direction**：指定 snack-bar 内内容的布局方向：从左到右或从右到左。使用值 `ltr` 或 `rtl`。

清单 15-27 在右上角显示消息；消息会在五秒后自动关闭。消息内容设置为从右到左对齐。图 15-9 显示了结果。

![../images/475625_1_En_15_Chapter/475625_1_En_15_Fig9_HTML.jpg](img/475625_1_En_15_Fig9_HTML.jpg)

**图 15-9** 位于右上角并带有其他配置的 Snack-bar

```typescript
this.matSnackBar.open("我的位置和样式不同", "好的！", {
duration: 5000,
horizontalPosition: "right",
verticalPosition: "top",
direction: "rtl"
});
```

## 总结

本章解释了对话框、弹出层和警报的用途和用法。我们从介绍 Material 对话框开始。

接着，我们介绍了导入和使用底部菜单。本章解释了当用户从底部菜单的可用选项中进行选择时，如何在组件之间共享信息。

最后，本章介绍了如何使用 snack-bar 来显示警报，包括 snack-bar 的配置和在页面上的定位。

## 练习

将恐龙信息界面修改为一个 Material 对话框组件。在对话框上显示恐龙名称和完整详细信息。提供删除、编辑和分享选项。将这些选项显示在底部菜单上。使用 snack-bar 显示成功和失败消息。

