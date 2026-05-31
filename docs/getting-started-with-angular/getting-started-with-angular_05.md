# 4. RestApp 第二部分

在上一章中，我们以最快的方式（即使用 CDN）将优秀的 Bootstrap 框架集成到了我们的应用程序中。然而，我们还有另一种选择，即使用 Node 包管理器来安装 Bootstrap。在本章中，我们将学习如何使用 npm 安装 Bootstrap。我们还将构建一个简单的联系表单、实现用户 CRUD（增删改查）操作的逻辑、创建一个加载组件以改善用户体验，以及一个用于处理用户头像缺失情况的管道。然后，您可以决定这两种方案中哪一种最方便。

让我们开始吧。

## Bootstrap

目前，我们的 `index.xhtml` 文件内容如下：

```
Rest
```

让我们移除对 bootstrap、popper 和 jQuery 的引用：

```
Rest
```

我们的应用程序现在将如图 4-1 所示。

![RestApp 概览截图。包含三个菜单选项：首页、关于、联系我们。搜索栏位于菜单选项下方。屏幕上有三个用户资料：Eve Holt、Charles Morris 和 Tracy Ramos。添加用户按钮位于搜索栏下方。](img/600184_1_En_4_Fig1_HTML.jpg)

**图 4-1** 无样式状态

现在，打开一个新的终端实例，或使用您 IDE 的终端，并输入以下命令：

```
npm install bootstrap@4.6.0 --save
```

这将产生如图 4-2 所示的输出。

![Bootstrap 安装过程的截图。包含四个菜单选项：问题、输出、调试控制台和终端。终端选项显示了路径、版权信息等内容。](img/600184_1_En_4_Fig2_HTML.jpg)

**图 4-2** 安装 Bootstrap

安装完 Bootstrap 之后，轮到 jQuery：

```
npm install jquery --save
```

最后是 Popper：

```
npm install popper.js --save
```

现在，我们必须编辑名为 `angular.json` 的文件（图 4-3）。

![angular dot json 文件的菜单栏。截图显示的选项列表包括：tslint dot json、.editorconfig、.gitignore、大括号 angular dot json、package-lock dot json 和 package dot json。列表中选中了“大括号 Angular dot json”。](img/600184_1_En_4_Fig3_HTML.jpg)

**图 4-3** `angular.json`

在此文件中，有两处需要修改：styles 和 scripts（图 4-4）。

![一段 4 行代码的截图。1. 双引号 styles 双引号 冒号 左方括号。2. 双引号 src 斜杠 .css。3. 右方括号 逗号。4. 双引号 scripts 双引号 冒号 左方括号 逗号。](img/600184_1_En_4_Fig4_HTML.jpg)

**图 4-4** Styles 和 Scripts

让我们修改这两个数组：

```
"styles": [
"src/styles.css",
"node_modules/bootstrap/dist/css/bootstrap.min.css"
],
"scripts": [
"node_modules/popper.js/dist/umd/popper.min.js",
"node_modules/jquery/dist/jquery.slim.min.js",
"node_modules/bootstrap/dist/js/bootstrap.min.js"
],
```

现在，我们可能还看不到应用程序显示方式的任何变化。我们必须通过 `Ctrl+C` 停止当前运行 Angular 开发服务器的终端，然后使用 `ng serve` 重新启动它。此时，我们将恢复应用程序的样式。

## AboutComponent

对于我们的“关于”页面，我们简单地使用 Lorem Ipsum 生成器来生成两段文字。此外，我们用一个容器将这些段落包裹起来。在 `about.component.xhtml` 中，添加：



```lorem ipsum
Lorem ipsum dolor sit amet, consectetur adipiscing elit. Nulla mollis metus vel velit cursus porta. Ut id enim mollis orci tempus euismod. Praesent tristique augue sit amet dolor ullamcorper auctor. Pellentesque at nulla ut nulla dapibus dignissim nec non nisi. Curabitur bibendum velit a erat iaculis, blandit congue sapien ornare. In thirsty fringilla elit. Sed quis aliquet orci. Mauris massa augue, consectetur ut cursus sit amet, dictum in eros. Nam mauris hate, condimentum vel pulvinar nec, egestas tincidunt nulla. Quisque a massa facilisis, lacinia purus et, dapibus ante.
Aliquam erat volutpat. Cras cursus accumsan mauris, eget lacinia ex iaculis id. Sed sodales nisl ac venenatis porta. Nullam posuere quis quam in porta. Nunc unfortunate pulvinar urn, vitae lobortis ex annoying non. Nullam vestibulum, lectus in luctus fringilla, dui neque pretium diam, vel ullamcorper lectus felis vitae magna. Fusce vitae ligula faucibus, mattis erat eleifend, pretium felis. In hac habitasse platea dictumst. Cras vitae sapien faucibus, posuere erat sed, congue erat. Aliquam ornare ullamcorper just eget mollis. Aliquam eu bibendum enim, vel faucibus diam. Maecenas felis nibh, tempus pretium est in, suscipit semper neque. Fusce felis arcu, venenatis ac mauris sed, vehicula egestas tortor. Aenean eu enim ulcorcorper, condimentum lectus sit amet, lobortis erat. Vestibulum rhoncus magna mi, vel posuere orci vehicula sit amet.
```

这将给我们一个非常简单的页面（图 4-5）。

![](img/600184_1_En_4_Fig5_HTML.jpg)

关于该组件的文本截图。屏幕上有两个菜单选项：“关于”和“联系我们”。在选项下方，是以外语显示的两段文字。

图 4-5 AboutComponent

表单：ContactComponent

第一步，在 `app.module.ts` 中添加以下导入：

```typescript
import { ReactiveFormsModule, FormsModule } from '@angular/forms';
```

这些模块将使我们能够轻松构建表单。但要能够使用它们，我们必须将它们添加到 `imports` 数组中：

```typescript
imports: [
BrowserModule,
AppRoutingModule,
HttpClientModule,
HttpClientInMemoryWebApiModule.forRoot(
InMemoryDataService, { dataEncapsulation: false, delay: 1500 }
),
ReactiveFormsModule,
FormsModule
],
```

我们接着处理 `contact.component.ts`。目前，它包含以下内容：

```typescript
import { Component, OnInit } from '@angular/core';
@Component({
selector: 'app-contact',
templateUrl: './contact.component.xhtml',
styleUrls: ['./contact.component.css']
})
export class ContactComponent implements OnInit {
constructor() {}
ngOnInit() {
}
}
```

让我们添加以下导入：

```typescript
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
```

现在，我们需要添加三个属性：

```typescript
messageForm: FormGroup;
submitted = false;
success = false;
```

第一个属性将代表整个表单，后面的属性用于指示表单是否已提交以及验证是否成功。

然后，我们必须在构造函数中注入一个 `FormBuilder` 类型的变量：

```typescript
constructor( private formBuilder: FormBuilder ) {}
```

我们将使用此属性来定义表单的属性：

```typescript
constructor( private formBuilder: FormBuilder ) {
this.messageForm = this.formBuilder.group({
name: ['', Validators.required],
message: ['', Validators.required]
});
}
```

最后，我们需要一个在表单提交时执行的方法：

```typescript
onSubmit() {
this.submitted = true;
if (this.messageForm.invalid) {
return;
}
this.success = true;
}
```

目前，我们的函数只是将 `submitted` 属性的值更改为 `true`。然后，如果验证未通过，该方法返回；否则，`success` 变量被赋值为 `true`。

现在让我们定义表单。在 `contact.component.xhtml` 中，添加：

```html
<form [formGroup]="messageForm" (ngSubmit)="onSubmit()">
<div *ngIf="success" class="alert alert-success">
您的表单有效！
</div>
<div>
<label>姓名：</label>
<input type="text" formControlName="name" class="form-control" [ngClass]="{ 'is-invalid': submitted && messageForm.controls['name'].errors }" />
<div *ngIf="submitted && messageForm.controls['name'].errors" class="invalid-feedback">
<div *ngIf="messageForm.controls['name'].errors.required">请填写姓名</div>
</div>
</div>
<div>
<label>消息：</label>
<textarea formControlName="message" class="form-control" [ngClass]="{ 'is-invalid': submitted && messageForm.controls['message'].errors }"></textarea>
<div *ngIf="submitted && messageForm.controls['message'].errors" class="invalid-feedback">
<div *ngIf="messageForm.controls['message'].errors.required">请填写消息</div>
</div>
</div>
<button type="submit" class="btn btn-primary">发送消息</button>
<hr>
<div *ngIf="submitted && success">
<p>姓名：{{messageForm.controls['name'].value}}</p>
<p>消息：{{messageForm.controls['message'].value}}</p>
</div>
</form>
```

最后，在 `contact.component.css` 中添加以下样式：

```css
.error {
margin-top: -10px;
color: network;
padding: .5em;
display: inline-block;
font-size: .9em;
margin-bottom: 10px;
}
```

这将产生如图 4-6 所示的输出。

![](img/600184_1_En_4_Fig6_HTML.jpg)

剩余应用的截图显示有三个菜单选项：“主页”、“关于”和“联系我们”。搜索栏和按钮位于右上角。“联系我们”选项包含两个文本框，用于输入姓名和消息。“发送消息”按钮位于左下角。

图 4-6 表单

如果我们尝试在不填写必填字段的情况下发送表单，将会出现如图 4-7 所示的错误。

![](img/600184_1_En_4_Fig7_HTML.jpg)

剩余应用的错误表单截图显示有三个菜单选项：“主页”、“关于”和“联系我们”。搜索栏和按钮位于右上角。“联系我们”选项包含两个带有错误消息的文本框，用于输入姓名和消息。错误消息提示“请填写姓名”和“请填写消息”。“发送消息”按钮位于左下角。

图 4-7 表单错误

让我们做一点美观上的小改动。给容器添加一个小外边距：

至此，我们已经完成了大部分的美化工作，因此现在可以专注于提高应用的可靠性。

## 错误处理

到目前为止，我们在数据可用性方面一直相当乐观。但是，当我们使用远程服务器时，有可能因为各种原因导致数据无法到达。由于我们的 `ReqRes` 服务负责与服务器通信，因此我们应该在此处包含错误处理。

我们获取所有用户的方法目前如下所示：

```typescript
getUsers(): Observable {
return this.http.get(this.url);
}
```

它返回一个 `Observable`，即一个数据流，当有人订阅它时会被激活。有一个名为 `RxJs` 的库，它提供了一系列非常有用的操作符，用于在数据发送给订阅者之前操纵来自 `Observable` 的数据流。其中一个操作符是 `pipe` 操作符，它允许我们通过链式连接的不同操作符来处理数据，以操纵输出结果。另一个操作符是 `catchError`，它在 `Observable` 输出失败时触发。

让我们在服务中添加以下导入：

```typescript
import { catchError, map } from 'rxjs/operators';
```

现在，让我们重写 `getUsers` 方法，如下所示：

```typescript
getUsers(): Observable {
return this.http.get(this.url)
.pipe(
catchError(this.handleError('getUsers', []))
);
}
```

我们使用 `pipe` 操作符将输出通过其他操作符进行链式处理，本例中使用了 `catchError`。当 `Observable` 失败时，`catchError` 将捕获该失败，并将错误发送到我们在操作符内定义的函数——本例中是一个我们尚未定义的 `handleError` 函数，但我们将在下一步进行定义。在此之前，我们必须修改导入：

将：

```typescript
import { Observable } from 'rxjs';
```

替换为：

```typescript
import { Observable, of } from 'rxjs';
```

现在定义我们的函数：

```typescript
private handleError(operation = 'operation', result?: T): any {
return (error: any): Observable => {
// TODO: 将错误发送到远程日志记录基础设施
console.error(error); // 改为记录到控制台
// 通过返回空结果让应用继续运行。
return of(result as T);
};
}
```

该方法接收两个参数：失败的操作名称，以及一个可选的结果，该结果将替代预期的输出返回。操作本身未受影响，但在处理远程数据时，我们的服务已准备好应对可能出现的问题。

现在，让我们重写根据用户 ID 获取用户的方法：

```typescript
getUser( id: number ): Observable {
const url = `${this.url}/${id}`;
return this.http.get(url)
.pipe(
catchError(this.handleError(`getUser id=${id}`))
);
}
```



## 更新用户

使用内存 Web API 模块的优势之一，是我们能够对我们定义的数据集合模拟 CRUD 操作。我们将通过添加编辑用户姓名的功能来对此进行测试。

为了确保无误，此时我们的 `user-detail.component.ts` 文件应如下所示：

```
import { Component, OnInit } from '@angular/core';
import { ActivatedRoute } from '@angular/router';
import { ReqresService } from '../../services/reqres.service';
import { User } from '../../user';
@Component({
selector: 'app-user-detail',
templateUrl: './user-detail.component.xhtml',
styleUrls: ['./user-detail.component.css']
})
export class UserDetailComponent implements OnInit {
user: User = {
id: 0,
first_name: '',
last_name: '',
avatar: ''
};
constructor(
private activatedRoute: ActivatedRoute,
private reqresService: ReqresService
) {
this.activatedRoute.params.subscribe((params) => {
reqresService.getUser(params ['id'])
.subscribe((res: User) => this.user = res);
});
}
ngOnInit() {
}
}
```

现在，我们按如下方式修改用户详情视图（`user-detail.component.xhtml`）：

```
{{user.first_name}}
Name:
Save
Lorem ipsum pain sit amet, consectetur
adipiscing elit. Maecenas convallis sed elit ac sagittis.
Integer facilisis scelerisque erat quis finibus. Nunc euismod molesie eros,
id semper lacus euismod tempus.
Nulla at just id felis venenatis
varius. Morbi eu rutrum nibh, at tempor quam. Aenean
interdum eu sapien ac sodales. Aenean ut gravida eros, id tincidunt massa.
Vivamus accumsan pain nec malaise sagittis. Sed lobortis sit amet Ligula eu
molestie. Nulla
facilisi.
Nam elit dui, rutrum nec massa nec, volutpat
gravida ante. Nulla tempus hate et interdum tincidunt. Aliquam lacinia
ulcers pretium.
Phasellus convallis consequat lacus sed suscipit. Fusce annoy lobortis
lorem nec convallis.
User List
```

这是文件链接：  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-04/01-user-detail.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-04/01-user-detail.component.xhtml)

该视图应如图 4-8 所示。

![](img/600184_1_En_4_Fig8_HTML.jpg)

*用户更新截图。图中显示用户 Charles 的个人资料图片，图片下方是姓名文本框。右侧是以外语显示的文本形式的用户信息。*

**图 4-8** 用户更新

我们现在可以修改用户的姓名。保存按钮暂时会调用组件中一个不存在的方法。接下来我们将编写这个方法：

```
save(): void {
this.reqresService.updateUser(this.user)
.subscribe(() => this.router.navigate( ['users'] ));
}
```

我们需要在 `UserDetailComponent` 的构造函数中注入一个路由变量：

```
private router: Router
```

如果我们的集成开发环境（IDE）没有自动添加，则需添加相应的导入：

```
import { ActivatedRoute, Router } from '@angular/router';
```

现在让我们回到服务文件中。在 `reqres.service.ts` 中，首先修改导入：

```
import { HttpClient } from '@angular/common/http';
```

改为

```
import { HttpClient, HttpHeaders } from '@angular/common/http';
```

然后添加以下属性：

```
httpOptions = {
headers: new HttpHeaders({ 'Content-Type': 'application/json' })
};
```

现在我们可以添加 `updateUser` 方法：

```
updateUser(user: User): any {
return this.http.put(this.url, user, this.httpOptions)
.pipe(
catchError(this.handleError('updateUser'))
);
}
```

我们这样定义 `httpOptions` 变量：

```
httpOptions = {
headers: new HttpHeaders({ 'Content-Type': 'application/json' })
};
```

如果我们现在修改用户姓名并点击保存，我们将看到数据如何被更新（图 4-9 和图 4-10），并且应用程序会返回到用户列表。

![](img/600184_1_En_4_Fig10_HTML.jpg)



## 排版后的文档

用户更新的截图。它展示了用户个人资料图片，名字是`Gus Morris`。详情按钮位于个人资料图片底部。

**图 4-10**  
用户已更新

![](img/600184_1_En_4_Fig9_HTML.jpg)

用户更新的截图。它包含用户`Gus`的个人资料图片。名字文本框位于图片底部，旁边是保存按钮。

**图 4-9**  
用户更新

## 添加新用户

现在我们来处理添加新用户的逻辑。首先，我们将在用户列表中添加一个按钮，该按钮指向一个表单，我们将在其中输入新用户的数据。

让我们像下面这样重写首页组件视图：

```
添加用户

{{ user.first_name }} {{ user.last_name }}

详情

```

这将为我们提供顶部的按钮。注意，我们引用了一个尚不存在的`addUser`方法。我们现在就来定义它：

```
addUser(): void {
this.router.navigate( ['add'] );
}
```

路由和当该路由被调用时将激活的组件都还不存在。让我们首先创建新组件：

```
ng g c components/user/user-add --flat
```

我们必须在`app.routes.ts`中添加新路由：

```
{ path: 'add', component: UserAddComponent },
```

不要忘记相应的导入：

```
import { UserAddComponent } from './components/user/user-add.component';
```

在之前设计联系人页面的部分，我们了解了如何定义一个表单，因此我们不再过多评论，直接复制代码来替换`user-add.component.xhtml`的内容：

```
名字：

名字是必填项

姓氏：

姓氏是必填项

保存

```

这是文件链接：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-04/02-user-add.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-04/02-user-add.component.xhtml)

我们有一个包含两个输入框的简单表单。提交表单会调用一个`onSubmit`方法，当然这个方法我们还没创建。

现在我们将开始编写类的代码。首先，添加必要的导入：

```
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { Router } from '@angular/router';
import { ReqresService } from '../../services/reqres.service';
import { User } from '../../user';
```

然后添加几个属性：

```
userForm: FormGroup;
submitted = false;
```

接着重新定义构造函数：

```
constructor(
  private formBuilder: FormBuilder,
  private reqresService: ReqresService,
  private router: Router
) {
  this.userForm = this.formBuilder.group({
    first_name: ['', Validators.required],
    last_name: ['', Validators.required]
  });
}
```

然后添加一个简短的`get`方法来访问表单控件：

```
get f(): any { return this.userForm.controls; }
```

最后添加我们的`onSubmit`方法：

```
onSubmit(): void {
  this.submitted = true;
  if (this.userForm.invalid) {
    return;
  }
  const avatar = 'assets/img/user.jpg';
  const first_name: string = this.f.first_name.value;
  const last_name: string = this.f.last_name.value;
  this.reqresService.addUser( { first_name, last_name, avatar } as User )
    .subscribe(() => this.router.navigate( ['users'] ));
}
```

我们验证表单是否有效，如果有效，则继续调用服务中的`addUser`方法，当然这个方法目前还不存在。

让我们转到服务文件并编写该方法，这部分代码我们已非常熟悉：

```
addUser( user: User ): Observable {
  return this.http.post(this.url, user, this.httpOptions)
    .pipe(
      catchError(this.handleError('addUser'))
    );
}
```

如果一切顺利，我们就可以添加新用户（图 4-11 和 4-12），并在列表中看到它。

![](img/600184_1_En_4_Fig12_HTML.jpg)

添加用户的窗口展示了用户个人资料图片，名字是`daniel goodman`。详情按钮位于个人资料图片底部。

**图 4-12**  
添加用户



### 添加用户

![](img/600184_1_En_4_Fig11_HTML.jpg)

一个窗口显示创建新用户，参数包括名和姓。

**图 4-11** – 添加用户

我们未包含上传图片的功能，因为我们模拟的是内存中的服务器数据，因此仅对头像进行了编码。

### 删除用户

首先，我们将在主页组件中添加一个按钮，用于删除用户。我们将该按钮放在调用详情视图的按钮下方：

```
X
```

效果将如图 4-13 所示。

![](img/600184_1_En_4_Fig13_HTML.jpg)

一个用户删除窗口，显示名为 Eve Holt 的头像和姓名。详情按钮位于图片底部，详情按钮旁有一个叉号标记。

**图 4-13** – 删除用户

接下来，我们需要在 `HomeComponent` 中添加 `deleteUser` 方法：

```
deleteUser(user: any) {
  this.users = this.users.filter( u => u !== user );
  this.reqresService.deleteUser(user).subscribe();
}
```

这里需要注意的是，尽管我们调用了服务的 `deleteUser` 方法负责删除操作，但更新组件自身用户列表的责任仍在组件本身。

现在，我们在 `ReqresService` 中添加负责删除的方法：

```
deleteUser( user: User ): Observable {
  const url = `${this.url}/${user.id}`;
  return this.http.delete(url, this.httpOptions)
    .pipe(
      catchError(this.handleError('deleteUser id=${user.id}'))
    );
}
```

现在我们可以选择任意用户并将其删除。

### 加载中

默认情况下，我们的 API 会延迟 500 毫秒返回数据以模拟网络延迟，但在实际场景中，这个时间可能会更长。让我们通过修改 `AppModule` 中的设置来模拟更慢的响应，如下所示：

```
HttpClientInMemoryWebApiModule.forRoot(
  InMemoryDataService, { dataEncapsulation: false, delay: 1500 }
),
```

我们引入了一秒半的延迟，因此很可能会遇到空白屏幕（图 4-14）。

![](img/600184_1_En_4_Fig14_HTML.jpg)

一个 REST 应用的截图，包含“首页”、“关于”和“联系我们”三个选项。菜单栏底部有“添加用户”按钮。

**图 4-14** – 白屏

从界面设计的角度来看，在进程进行中显示空闲屏幕并不理想。最好能显示一个加载指示器，为用户提供反馈。我们将实现这一点，为此会使用一个优秀的图标集，例如 Font Awesome。

打开控制台，输入以下命令：

```
npm install --save-dev @fortawesome/fontawesome-free
```

我们使用 `npm` 安装该包，就像之前安装 Bootstrap 一样。

如你所记，必须修改 `angular.json` 文件，添加以下内容：

```
"node_modules/@fortawesome/fontawesome-free/css/all.css"
```

放在以下内容之后：

```
"node_modules/bootstrap/dist/css/bootstrap.min.css",
```

我们需要停止 angular-cli 的实时服务器，按 `Ctrl+C`，然后重新启动以使更改生效。

为了验证 Font Awesome 是否安装成功，让我们按如下方式修改 `home.component.xhtml`：

```html
添加用户

{{ user.first_name }} {{ user.last_name }}

详情

X
```

相关片段如下：

结果应如图 4-15 所示。

![](img/600184_1_En_4_Fig15_HTML.jpg)

一个加载窗口的截图。屏幕显示两个用户的名字、头像和详情按钮。“添加用户”按钮位于左上角，加载图标位于顶部中央。

**图 4-15** – 加载中

我们得到了一个小型动画图标。

既然确认安装成功，让我们创建一个组件，在等待数据加载时显示该组件：

```
ng g c components/shared/loading --style none
```

`--style none` 标志告诉 angular-cli 不为该组件创建样式文件。

让我们将 `loading.component.xhtml` 的内容替换为：



我们可以在 `home.component.xhtml` 中引入该组件：

```xhtml
{{user.first_name}} {{user.last_name}}

详细信息
```

当然，其理念是组件仅在数据接收期间显示。为此，我们将在 `HomeComponent` 中添加一个 `loading` 属性。

在 `home.component.ts` 中，添加：
```typescript
loading: boolean = false;
```

然后在我们的 `getUsers` 方法中，添加：
```typescript
getUsers() {
this.loading = true;
this.reqresService.getUsers().subscribe(
  (res: User[]) => {
    this.users = res;
    this.loading = false;
  },
  (err) => {
    console.error(err);
  }
);
}
```

当函数进入时，`loading` 取值为 `true`；当数据可用时，变为 `false`。现在，为了操控组件的可见性，我们修改一行代码：

```xhtml

```

该组件只在数据尚未收到时显示。类似地，我们页面的其余部分应反向操作。我们将剩余代码包裹在一个容器中：

```xhtml
添加用户

{{ user.first_name }} {{ user.last_name }}

详细信息

X
```

这样，在接收数据时，我们将有一个加载指示器。

## 管道（Pipes）

每个重要的应用程序在某个时刻都会收到需要呈现给用户的数据，而这些数据很难恰好以最适合展示的方式到达。我们需要以一种对应用程序有意义的方式格式化数据。并且，这些格式很可能会在不同的地方重复出现。

为此，Angular 提供了一个名为“管道（pipes）”的工具。管道允许我们转换数据在用户界面中的呈现方式。Angular 拥有大量默认管道，其列表可在 [`https://angular.io/api?type=pipe`](https://angular.io/api%253Ftype%253Dpipe) 中找到。

管道的基本语法如下：
```
data | pipe:params
```

也就是说，数据通过 `|` 发送给管道，同时管道可以接收通过 `:` 传入的参数。

但除了默认管道，Angular 还允许我们定义自己的管道。我们甚至有一个命令可以生成构建管道所需的骨架代码。

我们将要构建的管道将帮助我们处理用户没有头像的情况。与其在控制台中收到指示资源不可用的错误，不如显示一张替代图片。你可以从此处下载该图片 ([`https://drive.google.com/open?id=1yEuXM4iOnZj7dgNCE2DmUsoCx9buU9QO`](https://drive.google.com/open%253Fid%253D1yEuXM4iOnZj7dgNCE2DmUsoCx9buU9QO))。

在我们的项目中，有一个 `assets` 目录。让我们在其中创建一个名为 `img` 的新目录，并将图片复制进去（图 4-16）。

![](img/600184_1_En_4_Fig16_HTML.jpg)
无图片选项的截图。src 列出了 app 和 assets。assets 列出了 img。Img 包含 no image dot p n g。

**图 4-16** 无图片

现在，我们将使用以下命令创建管道：
```
ng g p pipes/noimage
```

这将会在与 `components` 目录同级的层级创建一个 `pipes` 目录。在这个文件夹内，我们将有一个 `noimage.pipe.ts` 文件，内容如下：

```typescript
import { Pipe, PipeTransform } from '@angular/core';
@Pipe({
  name: 'noimage'
})
export class NoimagePipe implements PipeTransform {
  transform(value: any, args?: any): any {
    return null;
  }
}
```

`value` 参数代表被发送到管道进行转换的数据。我们还有一个可选的参数 `args`。

让我们这样修改管道：

```typescript
import { Pipe, PipeTransform } from '@angular/core';
@Pipe({
  name: 'noimage'
})
export class NoimagePipe implements PipeTransform {
  transform(image: any, args?: any): string {
    if (!image) {
      return 'assets/img/noimage.png';
    }
    return image;
  }
}
```

这个管道的作用是检查图片是否存在。如果不存在，则返回一个指向我们默认图片地址的字符串。

现在，在 `user-detail.component.xhtml` 中，我们可以用以下代码替换用户图片所在的行：

```xhtml

```

我们可以通过故意向管道传递一个 `null` 值来验证管道是否工作：

```xhtml

```

这将产生如图 4-17 所示的输出。

![](img/600184_1_En_4_Fig17_HTML.jpg)
管道的截图。没有用户 George 的头像以及一些外语的用户信息文本。

**图 4-17** 管道

确认其工作正常后，让我们将该行代码恢复为之前的值：

```xhtml

```

现在我们也可以在用户列表中使用我们的管道。在 `home.component.xhtml` 中，添加：

```xhtml

```

如果用户没有头像，列表将如图 4-18 所示。

![](img/600184_1_En_4_Fig18_HTML.jpg)
在 rest 应用中没有图片的截图。屏幕上有三个没有头像的用户名。用户分别是 George Bluth、Janet Weaver 和 Emma Wong。

**图 4-18** 无图片

## 总结

在本章中，我们学习了如何使用 `npm` 安装 Bootstrap。我们还构建了一个简单的联系表单、执行 CRUD 操作的用户逻辑、一个用于改善用户体验的加载组件，以及一个用于处理用户头像缺失情况的管道。所有这些知识都是有价值的，可以融入到任何复杂程度的项目中。而这仅仅是冰山一角。在下一章中，我们将开始构建一个更为复杂的应用程序。

## 5. AuthApp

在我们开发的所有应用程序中，几乎都必须提供用户注册和登录功能。这涉及到两个概念：身份验证（authentication）和授权（authorization）。**身份验证**是指识别尝试进入应用程序的用户是否是其声称的那个人。**授权**是指根据用户的权限级别，限制其对应用程序某些部分的访问。

而且，通过社交网络进行登录和用户注册也越来越普遍——我甚至可以说是无处不在。如果从头开始实现，应用程序的这一功能会耗费大量时间和精力。并且，考虑到每个应用程序的代码几乎相同，一切都会变得更加繁琐。

因此，有一种统一用户身份验证和授权的方法是一个巨大的优势。幸运的是，我们有提供此类服务的平台。其中，Auth0 ([`https://auth0.com/`](https://auth0.com/)) 可能是使用最广泛的。

### Auth0

根据其官方网站，Auth0 为应用程序、Web、移动端和遗留系统提供了一个通用的身份验证和授权平台。使用该平台需要付费，但它有一个免费方案，最多支持 7000 名活跃用户且登录次数不限。

#### 创建账户

我们点击“注册”（SIGN UP）开始创建账户（图 5-1）。

![](img/600184_1_En_5_Fig1_HTML.jpg)
Auth0 的网页截图。Auth0 屏幕有 8 个选项。平台、解决方案、为什么选择 Auth0、开发者、定价、联系销售、登录和注册选项。中央文本显示：永远不要在身份上妥协。底部的两个按钮是“免费使用 Auth0”和“观看视频”。

**图 5-1.** 注册

点击“注册”后，我们将进入如图 5-2 所示的界面。

![](img/600184_1_En_5_Fig2_HTML.jpg)
一个指示 Auth 0 注册页面的窗口。Auth0 注册页面的截图，包含两个面板。左侧是关于应用安全性、用户数量等信息。右侧是一个注册页面，要求输入电子邮件和密码，或者通过 GitHub、Google 等进行注册。

**图 5-2** 注册

我们可以使用电子邮件注册，然后选择密码，或者通过其中一个社交网络进行注册。



接下来的屏幕会建议一个域名，该域名将用作我们应用客户端的 API 端点。我们可以保留默认显示的域名，也可以输入自己的域名（图 5-3）。

![图 5-3：欢迎](img/600184_1_En_5_Fig3_HTML.jpg)

**图 5-3** 欢迎

下一步会要求我们提供一些关于账户类型的信息。我们可以保留如图 5-4 所示的选项。

![图 5-4：配置](img/600184_1_En_5_Fig4_HTML.jpg)

**图 5-4** 配置

最后，我们将进入控制面板（图 5-5）。

![图 5-5：控制面板](img/600184_1_En_5_Fig5_HTML.jpg)

**图 5-5** 控制面板

我们点击 `NEW APPLICATION`，进入下一个屏幕（图 5-6）。

![图 5-6：新建应用](img/600184_1_En_5_Fig6_HTML.jpg)

**图 5-6** 新建应用

为我们的应用输入一个名称。名称并不重要，以后可以更改。我们选择 `CREATE`，然后会看到以下屏幕。系统会询问我们将为应用使用哪种技术，以便向我们展示与所选技术对应的快速指南——在本例中，我们选择 Angular（图 5-7）。

![图 5-7：技术](img/600184_1_En_5_Fig7_HTML.jpg)

**图 5-7** 技术

下一个屏幕将显示快速指南。在这里，我们可以下载一个示例应用，但在本例中，我们将自己构建应用（图 5-8）。

![图 5-8：快速入门](img/600184_1_En_5_Fig8_HTML.jpg)

**图 5-8** 快速入门

## 我们的新应用

现在，我们开始使用 `angular-cli` 创建新应用。之前已经演示过如何操作，应该没有问题。将应用名称设为 `authapp`。下一步是安装 `bootstrap`、`jQuery` 和 `popper`。这些在之前的章节中已经介绍过，此处不再赘述。

然后，我们将使用以下命令安装 `auth0`：

```bash
npm install --save auth0-js
```

与 `bootstrap`、`jQuery` 和 `popper` 一样，安装完库之后，我们需要在 `angular.json` 文件的 `scripts` 数组中添加相应的引用：

```json
"scripts": [
"node_modules/popper.js/dist/umd/popper.min.js",
"node_modules/jquery/dist/jquery.slim.min.js",
"node_modules/bootstrap/dist/js/bootstrap.min.js",
"node_modules/auth0-js/dist/auth0.js"
]
```

或者，我们也可以简单地在 `index.xhtml` 中包含对该库的引用，或者通过 CDN 加载该库。不过，我个人推荐使用 `npm` 安装并在 `angular.json` 文件中添加引用的方式。

## AuthService

下一步，我们将创建一个名为 `auth` 的服务：

```bash
ng g s services/auth
```

每次我们回到 `auth0.com`，都会看到控制面板（图 5-9）。

![图 5-9：控制面板](img/600184_1_En_5_Fig9_HTML.jpg)

**图 5-9** 控制面板

在左侧菜单中，我们可以访问 `Applications` 选项（图 5-10）。

![图 5-10：应用菜单](img/600184_1_En_5_Fig10_HTML.jpg)

**图 5-10** 应用菜单

在这里，我们将看到所有已创建的应用列表（图 5-11）。

![图 5-11：应用](img/600184_1_En_5_Fig11_HTML.jpg)

**图 5-11** 应用

在本例中，我们可以看到新创建的 `authapp` 应用。点击它，即可访问其详细信息（图 5-12）。

![图 5-12：技术](img/600184_1_En_5_Fig12_HTML.jpg)

**图 5-12** 技术

在快速入门选项卡中，我们总是会看到创建应用时出现的技术选择选项。选择 `Angular` 后，我们将看到针对该框架的自定义信息。

在 **Create an Authentication Service** 部分，显示了以下代码，可用于我们刚刚用 `angular-cli` 创建的服务中：

```typescript
// src/app/auth/auth.service.ts
import { Injectable } from '@angular/core';
import { Router } from '@angular/router';
import * as auth0 from 'auth0-js';
@Injectable()
export class AuthService {
private _idToken: string;
private _accessToken: string;
private _expiresAt: number;
auth0 = new auth0.WebAuth({
clientID: '[your-client-id]',
domain: '[your-domain]',
responseType: 'token id_token',
redirectUri: 'http://localhost:3000/callback',
scope: 'openid'
});
constructor(public router: Router) {
this._idToken = '';
this._accessToken = '';
this._expiresAt = 0;
}
get accessToken(): string {
return this._accessToken;
}
get idToken(): string {
return this._idToken;
}
public login(): void {
this.auth0.authorize();
}
}
```

我们将其复制到 `auth.service.ts` 文件中，但稍作修改。将这一行

```typescript
redirectUri: 'http://localhost:3000/callback',
```

替换为

```typescript
redirectUri: 'http://localhost:4200/callback',
```

你可能已经猜到，这是因为我们的服务器运行在端口 `4200` 上。你可能也注意到，我们还没有路由或回调组件，不过我们稍后会处理。

按照快速入门文档，我们用以下方法完善服务。在 `auth.service.ts` 中添加：


```typescript
public handleAuthentication(): void {
this.auth0.parseHash((err: any, authResult: any) => {
if (authResult && authResult.accessToken && authResult.idToken) {
window.location.hash = '';
this.localLogin(authResult);
this.router.navigate(['/home']);
} else if (err) {
this.router.navigate(['/home']);
console.log(err);
}
});
}
private localLogin(authResult: any): void {
// 设置访问令牌的过期时间
const expiresAt = (authResult.expiresIn * 1000) + Date.now();
this._accessToken = authResult.accessToken;
this._idToken = authResult.idToken;
this._expiresAt = expiresAt;
}
public renewTokens(): void {
this.auth0.checkSession({}, (err, authResult) => {
if (authResult && authResult.accessToken && authResult.idToken) {
this.localLogin(authResult);
} else if (err) {
alert(`无法获取新令牌 (${err.error}: ${err.error_description}) 。`);
this.logout();
}
});
}
public logout(): void {
// 移除令牌和过期时间
this._accessToken = '';
this._idToken = '';
this._expiresAt = 0;
// 返回首页路由
this.router.navigate(['/']);
}
public isAuthenticated(): boolean {
// 检查当前时间是否已超过访问令牌的过期时间
return this._accessToken && new Date.now() < this._expiresAt;
}
```

如果遇到错误 "Could not find a declaration file for module 'auth0-js'"，则需要在终端中输入以下命令：

```
npm install --save @types/auth0-js
```

虽然我们已经创建了服务，但在`app.module.ts`中添加相应的引用之前，该服务将不可用：

```
providers: [
AuthService
],
```

当然还要添加相应的导入语句：

```
import { AuthService } from './services/auth.service';
```

至此，我们可以检查一下到目前为止一切是否顺利。但在此之前，我们先安装 bootstrap、jQuery 和 popper。我们之前已经演示过如何安装，因此这一步我将跳过，并假设这些库已经正确安装。

为此，我们需要添加几个用于处理登录和注销的按钮。这些按钮将放在一个导航栏组件中，接下来我们将创建这个组件。

## 导航栏组件

让我们输入命令：

```
ng g c components/navbar
```

在`navbar.component.xhtml`中添加以下内容：

```
AuthApp

Home (current)

Features

Pricing

Navbar text with an inline element

```

我们将把最后一个 span 的文本替换为两个按钮：

```
Log In

Log Out

```

请注意，这里引用了一个尚未定义的属性`auth`。我们还调用了两个方法：`login()`和`logout()`，这两个方法也尚未存在。

让我们将`navbar.component.ts`的内容替换为以下代码：

```
import { Component, OnInit } from '@angular/core';
import { AuthService } from 'src/app/services/auth.service';
@Component({
selector: 'app-navbar',
templateUrl: './navbar.component.xhtml',
styleUrls: ['./navbar.component.css']
})
export class NavbarComponent implements OnInit {
constructor( public auth: AuthService ) {}
ngOnInit() {
}
login() {
this.auth.login();
}
logout() {
this.auth.logout();
}
}
```

在浏览器中运行应用程序之前，我们需要先创建其他几个组件：`home`、`about`和`private`，它们都位于`components`目录中。

## 路由配置

下一步是创建路由文件`app.routes.ts`，并修改导航栏以添加对新组件的导航。这是之前我们已经演示过的操作。

`app.routes.ts`的代码如下：

```
import { NgModule } from '@angular/core';
import { RouterModule, Routes } from '@angular/router';
import { HomeComponent } from './components/home/home.component';
import { AboutComponent } from './components/about/about.component';
import { PrivateComponent } from './components/private/private.component';
const routes: Routes = [
{ path: '', component: HomeComponent },
{ path: 'home', component: HomeComponent },
{ path: 'about', component: AboutComponent },
{ path: 'private', component: PrivateComponent },
{ path: '**', component: HomeComponent },
];
@NgModule({
imports: [RouterModule.forRoot(routes)],
exports: [RouterModule]
})
export class AppRoutingModule {}
```

请记住，我们必须在`app.module.ts`中添加新模块才能使用：

```
imports: [
BrowserModule,
AppRoutingModule
],
```

以及对应的导入语句：

```
import { AppRoutingModule } from './app.routes';
```

导航栏将如下所示：

```
AuthApp

Home (current)

About

Private

Log In

Log Out

```

以下是相应的文件：
`navbar.component.xhtml`
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/03-navbar.component-v2.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/03-navbar.component-v2.xhtml)

现在让我们修改应用组件：

太棒了！现在在浏览器中打开我们的应用，应该会看到类似图 5-13 的内容。

![一张认证应用首页的截图，包含主页、关于和私密三个选项。底部文本显示"Home works"。右上角是登录选项。](img/600184_1_En_5_Fig13_HTML.jpg)

**图 5-13** 主页

先不要点击登录按钮。让我们回到 auth0 网站上应用的仪表盘，访问设置选项卡（图 5-14）。

![一张认证应用中设置选项的截图。屏幕显示"auth app single page application"并列出四个选项：快速开始、设置、附加组件和连接。](img/600184_1_En_5_Fig14_HTML.jpg)

**图 5-14** 设置

### Auth0 设置

我们需要填写两项信息，如图 5-15 所示。

![一张认证应用设置菜单的截图。它展示了允许的回调 URL、应用登录 URI 和允许的 Web 源。](img/600184_1_En_5_Fig15_HTML.jpg)

**图 5-15** 设置

很好。现在点击登录按钮，将会看到如图 5-16 所示的界面。

![一张认证应用登录页面的截图。页面有两个选项：登录和注册。可以通过 Google 账户登录，或输入电子邮件地址和密码。底部是登录选项。](img/600184_1_En_5_Fig16_HTML.jpg)

**图 5-16** 登录

但在尝试登录之前，我们还需要做一些额外步骤。

在我们的服务中，有以下这行代码：

```
redirectUri: 'http://localhost:4200/callback',
```

当用户通过 Auth0 登录时，他们会被带出应用。用户认证成功后，会被重定向回应用。你可以定义用户返回时的任何路由。不过，auth0 文档建议创建一个专用路径。

我们将创建一个名为`callback`的新组件，在其模板中包含以下内容：

```
Loading

```

这样就够了。我们可以使用其他指示器（例如 Font Awesome 图标或矢量图形）来代替文本"Loading"，但现阶段这样已经足够。

最后，我们必须按以下方式修改`app.component.ts`的代码：


```typescript
import { Component, OnInit } from '@angular/core';
import { AuthService } from './services/auth.service';

@Component({
  selector: 'app-root',
  templateUrl: './app.component.xhtml',
  styleUrls: ['./app.component.css']
})
export class AppComponent implements OnInit {
  title = 'authapp';

  constructor(public auth: AuthService) {
    auth.handleAuthentication();
  }

  ngOnInit() {
    if (this.auth.isAuthenticated()) {
      // this.auth.renewTokens();
    }
  }
}
```

`this.auth.renewTokens()`这行代码被注释掉的原因如下：如果我们通过社交网络（例如 Google）登录，而该行未被注释，则会报错。这是因为我们使用 Auth0 的开发密钥来快速测试应用程序。但使用这些开发密钥存在重要限制，详见此处：[Auth0 Devkeys](https://auth0.com/docs/authenticate/identity-providers/social-identity-providers/devkeys)

如果我们想使用社交登录，必须按照[此说明](https://auth0.com/docs/authenticate/identity-providers#social)向选定的社交提供商注册应用程序。例如，对于 Google，必须遵循[此处](https://marketplace.auth0.com/integrations/google-social-connection)的步骤进行操作。

目前，我们暂且保留注释掉的这行代码。或者，我们也可以使用电子邮件账户进行注册（图 5-17）。

![认证应用注册页面截图。页面有两个选项：登录和注册。可通过 Google 账户或电子邮件地址和密码注册。注册选项位于页面底部。](img/600184_1_En_5_Fig17_HTML.jpg)

**图 5-17** 注册

系统会要求我们授权（图 5-18）。

![注册截图。文本显示：“授权应用 auth app。您好，Vihugarcia hot mail dot com，auth app 正在请求访问您的 dev v h g 0 1 租户。”对勾和叉号位于底部。](img/600184_1_En_5_Fig18_HTML.jpg)

**图 5-18** 授权

接受后，我们将自动登录。

**重要提示**  
如果使用此方法（通过用户名和密码注册和登录），必须取消注释`this.auth.renewTokens();`这行代码。但如果通过 Google 或其他社交提供商启动会话，除非已在社交提供商处注册了应用程序，否则必须将其注释掉。

如果我们现在执行登录，会看到“登录”按钮被隐藏，“注销”按钮显示出来（图 5-19）。

![认证应用主页截图，包含三个选项：首页、关于和私有。底部文本显示：“首页正常运行！”登录选项位于右上角。](img/600184_1_En_5_Fig19_HTML.jpg)

**图 5-19** 注销

我们可以在应用中导航，注销按钮也能正常工作。非常好，我们离成功更近了。然而，有一个重要细节可能有些人已经注意到了。到目前为止，我们完全按照快速入门文档进行了操作。我们可以登录并浏览应用。但问题是，登录后刷新页面会发生什么？我们会看到注销按钮消失，登录按钮再次出现。这是怎么回事呢？

## 本地存储

目前`auth.service.ts`中的`localLogin`函数形式如下：

```typescript
private localLogin(authResult: any): void {
  // 设置访问令牌的过期时间
  const expiresAt = (authResult.expiresIn * 1000) + Date.now();
  this._accessToken = authResult.accessToken;
  this._idToken = authResult.idToken;
  this._expiresAt = expiresAt;
}
```

如我们所见，数据存储在内存变量中，因此当重新加载应用时，这些变量的值会丢失。

让我们按以下方式替换该函数的代码：

```typescript
private localLogin(authResult: any): void {
  const expiresAt = JSON.stringify(
    authResult.expiresIn * 1000 + new Date().getTime()
  );
  localStorage.setItem('access_token', authResult.accessToken);
  localStorage.setItem('id_token', authResult.idToken);
  localStorage.setItem('expires_at', expiresAt);
}
```

我们正在做的是将变量值保存到本地存储中。

我们还必须按如下方式修改`isAuthenticated`和`logout`方法。在`auth.service.ts`中添加：

```typescript
public logout(): void {
  // 从 localStorage 中移除令牌和过期时间
  localStorage.removeItem('access_token');
  localStorage.removeItem('id_token');
  localStorage.removeItem('expires_at');
  // 移除服务器 SSO 会话
  this.router.navigate(['/']);
}

public isAuthenticated(): boolean {
  const expiresAt = JSON.parse(localStorage.getItem('expires_at') || '{}');
  return new Date().getTime() < expiresAt;
}
```

登录后，我们可以通过 Google 开发者工具查看变量如何存储在`localStorage`中（图 5-20）。

![本地设置截图，包含五个选项：元素、控制台、源代码、网络和应用。左侧存储选项列出了本地存储地址。应用列出了键和值。](img/600184_1_En_5_Fig20_HTML.jpg)

**图 5-20** 本地存储

这些变量会在我们执行注销时被移除。完成这些修改后，即使刷新页面，我们的应用也能保持会话状态。将变量存储在`localStorage`中是否为良好实践尚有争议。更安全的替代方案是在后端进行会话管理，例如通过 NodeJS 开发的服务。在后续版本中，我们将介绍如何实现这一点，但目前我们已经取得了很大进展，尽管还有更多内容需要了解。

## 保护路由

我们的应用运行正常。您可以启动和结束会话。然而，应用中的`private`页面无论用户是否已登录都会显示（图 5-21）。

![认证应用主页截图，包含三个选项：首页、关于和私有。底部文本显示：“首页正常运行！”登录选项位于右上角。“私有”选项标有圆圈。](img/600184_1_En_5_Fig21_HTML.jpg)

**图 5-21** 受保护的路由

我们的目标是保护该路由。第一步，我们可以在`NavbarComponent`中做出修改，更确切地说是在`navbar.component.xhtml`中。

将以下行：

```html
<li><a routerLink="/private">私有</a></li>
```

修改为：

```html
<li *ngIf="auth.isAuthenticated()"><a routerLink="/private">私有</a></li>
```

现在我们可以看到，如果用户未登录，该链接将不可见（图 5-22）。

![网页截图，认证应用主页包含两个选项：首页和关于。底部文本显示：“首页正常运行！”登录选项位于右上角。](img/600184_1_En_5_Fig22_HTML.jpg)

**图 5-22** 已登录用户

然而，这并不能提供稳健的保护，因为如果用户知道该路由，仍然可以通过在浏览器中输入地址来访问（图 5-23）。

![网页截图，认证应用主页包含两个选项：首页和关于。底部文本显示：“私有页面正常运行！”登录选项位于右上角。](img/600184_1_En_5_Fig23_HTML.jpg)

**图 5-23** 私有路由

我们需要一种方法来防止用户访问其未被授权的路由，幸运的是，有一种简单的方法可以实现。

### AuthGuard

让我们使用以下命令：

```bash
ng g guard services/auth
```



通过这个命令，我们生成了一个路由守卫。这是一种机制，允许我们保护特定路由不被未经授权的用户查看。该命令将生成以下内容：

```
import { Injectable } from '@angular/core';
import {
CanActivate,
ActivatedRouteSnapshot,
RouterStateSnapshot
} from '@angular/router';
import { Observable } from 'rxjs';
@Injectable({
providedIn: 'root'
})
export class AuthGuard implements CanActivate {
canActivate(
next: ActivatedRouteSnapshot,
state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
return true;
}
}
```

这是一个简单的类，包含一个方法：`canActivate`。我们稍后会处理它接收的参数，但重要的是要知道这个方法返回 `true` 或 `false`，从而允许或拒绝访问某个特定路由。当然，在这个例子中，我们只是简单地返回了 `true`，所以它并没有太大用处。而且，我们还没有将其应用到任何路由上。

接下来我们来做这件事。在 `app.routes.ts` 文件中，将这一行：

```
{ path: 'private', component: PrivateComponent },
```

改为：

```
{
path: 'private',
component: PrivateComponent,
canActivate: [ AuthGuard ]
},
```

别忘了添加相应的导入：

```
import { AuthGuard } from './services/auth.guard';
```

这样就完成了。然而，由于 `canActivate` 方法总是返回 `true`，所以看不到任何变化。

我们可以通过将返回值 `true` 改为 `false` 来验证这一点：

```
canActivate(
next: ActivatedRouteSnapshot,
state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
return false;
}
```

现在用户无法访问该路由。但是，一个没有决策能力的方法是没有用的。让我们来修复这个问题：

```
export class AuthGuard implements CanActivate {
constructor( private auth: AuthService) {}
canActivate(
next: ActivatedRouteSnapshot,
state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
if ( this.auth.isAuthenticated()) {
return true;
}
return false;
}
}
```

我们还需要以下导入：

```
import { AuthService } from './auth.service';
```

通过这些更改，该路由现在只会在用户通过身份验证时才可访问。

> **注意**：路由守卫仅用于前端界面。它们不能提供对 API 的访问保护。我们必须在 API 中始终强制执行身份验证和授权。然而，路由守卫方法在防止未经授权的导航方面确实有其用处。

为了确保一切正常工作，我将提供所有组件和服务的代码。

## `CallbackComponent`

### callback.component.xhtml

```
正在加载
```

### callback.component.ts

```
import { Component, OnInit } from '@angular/core';
@Component({
selector: 'app-callback',
templateUrl: './callback.component.xhtml',
styleUrls: ['./callback.component.css']
})
export class CallbackComponent implements OnInit {
constructor() {}
ngOnInit() {
}
}
```

文件 [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/02-callback.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/02-callback.component.ts)

## `NavbarComponent`

### navbar.component.xhtml

```
AuthApp

首页 (当前)

关于

私有页面

登录

退出登录
```

文件 [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/03-navbar.component-v2.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/03-navbar.component-v2.xhtml)

### navbar.component.ts

```
import { Component, OnInit } from '@angular/core';
import { AuthService } from 'src/app/services/auth.service';
@Component({
selector: 'app-navbar',
templateUrl: './navbar.component.xhtml',
styleUrls: ['./navbar.component.css']
})
export class NavbarComponent implements OnInit {
constructor( public auth: AuthService ) {}
ngOnInit() {
}
login() {
this.auth.login();
}
logout() {
this.auth.logout();
}
}
```

文件 [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/04-navbar.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/04-navbar.component.ts)

## `AuthService`

### auth.service.ts

```
// src/app/auth/auth.service.ts
import { Injectable } from '@angular/core';
import { Router } from '@angular/router';
import * as auth0 from 'auth0-js';
@Injectable()
export class AuthService {
private _idToken: string;
private _accessToken: string;
private _expiresAt: number;
auth0 = new auth0.WebAuth({
clientID: '7OIVuqfzd91W87yjtOVm7UXNinL8BPbA',
domain: 'dev-vhg01.auth0.com',
responseType: 'token id_token',
redirectUri: 'http://localhost:4200/callback',
scope: 'openid'
});
constructor(public router: Router) {
this._idToken = '';
this._accessToken = '';
this._expiresAt = 0;
}
get accessToken(): string {
return this._accessToken;
}
get idToken(): string {
return this._idToken;
}
public login(): void {
this.auth0.authorize();
}
public handleAuthentication(): void {
this.auth0.parseHash((err: any, authResult: any) => {
if (authResult && authResult.accessToken && authResult.idToken) {
this.localLogin(authResult);
this.router.navigate(['/home']);
} else if (err) {
this.router.navigate(['/home']);
console.log(err);
alert(`错误：${err.error}。请查看控制台了解更多详情。`);
}
});
}
private localLogin(authResult: any): void {
const expiresAt = JSON.stringify(
authResult.expiresIn * 1000 + new Date().getTime()
);
localStorage.setItem('access_token', authResult.accessToken);
localStorage.setItem('id_token', authResult.idToken);
localStorage.setItem('expires_at', expiresAt);
}
public renewTokens(): void {
this.auth0.checkSession({}, (err, authResult) => {
if (authResult && authResult.accessToken && authResult.idToken) {
this.localLogin(authResult);
} else if (err) {
alert(`无法获取新令牌 (${err.error}: ${err.error_description})。`);
this.logout();
}
});
}
public logout(): void {
// 从 localStorage 中移除令牌和过期时间
localStorage.removeItem('access_token');
localStorage.removeItem('id_token');
localStorage.removeItem('expires_at');
// 移除服务器 SSO 会话
this.router.navigate(['/']);
}
public isAuthenticated(): boolean {
const expiresAt = JSON.parse(localStorage.getItem('expires_at') || '{}');
return new Date().getTime() < expiresAt;
}
}
```

文件 [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/05-auth.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/05-auth.service.ts)

## `AuthGuard`

### auth.guard.ts

```
import { Injectable } from '@angular/core';
import { CanActivate, ActivatedRouteSnapshot, RouterStateSnapshot }
from '@angular/router';
import { Observable } from 'rxjs';
import { AuthService } from './auth.service';
@Injectable({
providedIn: 'root'
})
export class AuthGuard implements CanActivate {
constructor( private auth: AuthService) {}
canActivate(
next: ActivatedRouteSnapshot,
state: RouterStateSnapshot): Observable<boolean> | Promise<boolean> | boolean {
if ( this.auth.isAuthenticated() ) {
return true;
}
return false;
}
}
```

文件 [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/06-auth.guard.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/06-auth.guard.ts)

## 获取用户配置文件

我们将通过添加获取用户配置文件的功能来结束本章。

让我们登录到 Auth0 账户。登录后，进入我们的控制面板，在左侧菜单中选择 **Applications** 选项（图 5-24）。

![](img/600184_1_En_5_Fig24_HTML.jpg)



一张 Auth0 开发版 `VHG01` 用户仪表盘的截图。左侧是应用程序选项。仪表盘展示了从六月到五月的登录活动。它列出用户数为 1，登录次数为 4，以及新注册用户数。右上角是帮助与支持、文档和联系销售选项。

**图 5-24**  
仪表盘

在应用程序列表中，我们将选择我们的应用程序 `authapp`（图 5-25）。

![](img/600184_1_En_5_Fig25_HTML.jpg)

一张应用程序页面的截图。创建应用程序按钮位于右上角。屏幕列出了 `autho app` 和 `default app`，并附带客户端 ID、设置和共享选项。

**图 5-25**  
应用程序

然后，在“快速入门”选项卡中，我们将再次被要求选择技术类型（图 5-26）。

![](img/600184_1_En_5_Fig26_HTML.jpg)

一张技术页面的截图。文本提示“你的 Web 应用程序正在使用哪种技术？”，中间有一个搜索栏。该页面包含 Angular、AngularJS、JavaScript、React 和 Vue 应用程序。

**图 5-26**  
技术

像往常一样，选择 Angular。我们将访问帮助我们配置服务的指南。在屏幕底部，我们可以看到新教程的链接（图 5-27）。

![](img/600184_1_En_5_Fig27_HTML.jpg)

一张 Angular 教程的截图。该页面包含用户个人资料、授权、调用 API 和令牌续期。底部的问题是“它工作了吗？”，有两个选项：“是”和“否”。

**图 5-27**  
教程

选择“用户个人资料”。那里我们可以看到恢复和显示用户个人资料的步骤。让我们开始吧。

我们将对 `AuthService` 进行第一次修改。在那里，我们有以下几行代码来初始化我们的 `auth` 对象：

```
auth0 = new auth0.WebAuth({
clientID: '[your-client-id]',
domain: '[your-domain]',
responseType: 'token id_token',
redirectUri: 'http://localhost:4200/callback',
scope: 'openid'
});
```

我们必须将这一行：

```
scope: 'openid'
```

替换为：

```
scope: 'openid profile'
```

这将使我们能够访问已登录用户的个人资料。

接下来，让我们添加以下属性：

```
userProfile: any;
```

最后添加以下方法：

```
public getProfile(cb: any): void {
this._accessToken = localStorage.getItem('access_token') ?? '';
if (!this._accessToken) {
throw new Error('Access Token must exist to fetch profile');
}
const self = this;
this.auth0.client.userInfo(this._accessToken, (err, profile) => {
if (profile) {
self.userProfile = profile;
}
cb(err, profile);
});
}
```

这个方法允许我们捕获个人资料信息并将其保存在 `userProfile` 属性中。但是，这些信息来自哪里？答案来自用户用于登录的社交提供商。

现在，定位到我们的 `PrivateComponent`，在 `private.component.ts` 文件中，并按如下方式修改它：

```
import { Component, OnInit } from '@angular/core';
import { AuthService } from '../../services/auth.service';
@Component({
selector: 'app-private',
templateUrl: './private.component.xhtml',
styleUrls: ['./private.component.css']
})
export class PrivateComponent implements OnInit {
profile: any;
constructor(public auth: AuthService) {}
ngOnInit() {
if (this.auth.userProfile) {
this.profile = this.auth.userProfile;
} else {
this.auth.getProfile((err: any, profile: any) => {
this.profile = profile;
});
}
}
}
```

让我们按照快速指南中的说明，更改 `private.component.xhtml` 的代码：

```
<div>
  <h1>Profile</h1>
  <div>
    Nickname {{profile?.nickname}}
  </div>
  <div>
    {{profile | json}}
  </div>
</div>
```

这将得到类似图 5-28 所示的结果。

![](img/600184_1_En_5_Fig28_HTML.jpg)

一张个人资料概览的插图。它有一张个人资料图片和昵称 Vihugarcia。下面是一个九行代码片段。

**图 5-28**  
个人资料

我们可以看到提供商（此处是 Google）提供的所有个人资料信息。它能工作，但看起来相当糟糕。

让我们将内容更改为以下内容：

```
<div>
  <h1>{{profile?.nickname}}</h1>
  <div>{{profile?.name}}</div>
  <a href="#">Home</a>
</div>
```

这将得到图 5-29 所示的结果。

![](img/600184_1_En_5_Fig29_HTML.jpg)

一张维克多·雨果·加西亚的个人资料概览，带有一个主页按钮和用户名 Vihugarcia。

**图 5-29**  
个人资料

至此，我们完成了 Auth0 的基础内容。关于这个工具还有很多东西需要探索，但我们已经掌握了必要的知识，可以为我们的应用程序添加强大的身份验证和授权功能。为了确保无误，以下是我们的最终版 `AuthService`：

`auth.service.ts`

```
// src/app/auth/auth.service.ts
import { Injectable } from '@angular/core';
import { Router } from '@angular/router';
import * as auth0 from 'auth0-js';
@Injectable()
export class AuthService {
private _idToken: string;
private _accessToken: string;
private _expiresAt: number;
userProfile: any;
auth0 = new auth0.WebAuth({
clientID: '[your-client-id]',
domain: '[your-domain]',
responseType: 'token id_token',
redirectUri: 'http://localhost:4200/callback',
scope: 'openid profile'
});
constructor(public router: Router) {
this._idToken = '';
this._accessToken = '';
this._expiresAt = 0;
}
get accessToken(): string {
return this._accessToken;
}
get idToken(): string {
return this._idToken;
}
public login(): void {
this.auth0.authorize();
}
public handleAuthentication(): void {
this.auth0.parseHash((err: any, authResult: any) => {
if (authResult && authResult.accessToken && authResult.idToken) {
this.localLogin(authResult);
this.router.navigate(['/home']);
} else if (err) {
this.router.navigate(['/home']);
console.log(err);
alert(`Error: ${err.error}. Check the console for further details.`);
}
});
}
private localLogin(authResult: any): void {
const expiresAt = JSON.stringify(
authResult.expiresIn * 1000 + new Date().getTime()
);
localStorage.setItem('access_token', authResult.accessToken);
localStorage.setItem('id_token', authResult.idToken);
localStorage.setItem('expires_at', expiresAt);
}
public renewTokens(): void {
this.auth0.checkSession({}, (err, authResult) => {
if (authResult && authResult.accessToken && authResult.idToken) {
this.localLogin(authResult);
} else if (err) {
alert(`Could not get a new token (${err.error}: ${err.error_description}).`);
this.logout();
}
});
}
public logout(): void {
// Remove tokens and expiry time from localStorage
localStorage.removeItem('access_token');
localStorage.removeItem('id_token');
localStorage.removeItem('expires_at');
// Remove server SSO session
this.router.navigate(['/']);
}
public isAuthenticated(): boolean {
const expiresAt = JSON.parse(localStorage.getItem('expires_at') || '{}');
return new Date().getTime() < expiresAt;
}
public getProfile(cb: any): void {
this._accessToken = localStorage.getItem('access_token') ?? '';
if (!this._accessToken) {
throw new Error('Access Token must exist to fetch profile');
}
const self = this;
this.auth0.client.userInfo(this._accessToken, (err, profile) => {
if (profile) {
self.userProfile = profile;
}
cb(err, profile);
});
}
}
```

文件：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/07-auth.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-05/07-auth.service.ts)

**练习**  
作为实践的一部分，你可以为第 4 章中的 Rest 应用程序添加 Auth0 登录功能。

**总结**  
在本章中，我们了解了如何使用 Auth0 为我们的应用程序添加身份验证和授权功能。尽管 Auth0 需要付费，但考虑到其健壮性和安全性，以及无需编写大量代码而节省的时间，它非常值得。此外，我们还获得了其他工具，如沙箱、管理面板等。因此，我们为开发者的武器库增添了一个强大的工具。而我们尚未见识其全部潜力。在接下来的章节中，我们将开发具有复杂布局的应用程序，这些应用将与 API 交互以执行 CRUD 操作。

## 6. 博客应用第 1 部分



## MongoDB 集成

在本章中，我们将进一步构建一个通过后端与数据库交互的应用程序。我们将使用`MongoDB`作为数据库，后端 API 将使用`NodeJS`开发。本书专注于`Angular`，因此我们不会深入探讨`Node`的学习细节；但我们会学习足够的知识，以便不会感到困惑。

## MongoDB

`MongoDB`是一个可扩展且灵活的 NoSQL 文档数据库。与以记录形式保存数据不同，`MongoDB`以 BSON 格式（类似于`JSON`）将数据保存在文档中，这使得数据更容易集成到不同的应用程序中。

首先，我们将从此链接下载安装程序：[`www.mongodb.com/try/download/community`](http://www.mongodb.com/try/download/community)（图 6-1）。

![](img/600184_1_En_6_Fig1_HTML.jpg)

MongoDB 服务器下载页面的截图。页面标题为“Get started with MongoDB Atlas”。提供了选择版本和操作系统的选项，以及一个下载按钮。

**图 6-1** MongoDB 下载

这将安装`MongoDB`服务，但我们需要一个 GUI 工具来浏览我们的文档。因此，我们还需要下载`MongoDB Compass`，它是`MongoDB`的图形界面工具。

下载并安装后，我们可以运行`MongoDB Compass`。首次打开时，屏幕将类似于图 6-2。

![](img/600184_1_En_6_Fig2_HTML.jpg)

MongoDB 连接页面的截图。顶部有一个收藏图标，底部提供了保存并连接或直接连接的选项。`URI`显示在文本字段中。

**图 6-2** 连接 MongoDB

在此屏幕中，我们可以建立一个新的连接，这里保留默认值即可。请注意，服务器将在端口`27017`上监听。另一点需要记住的是，在此示例中，我们不会使用任何类型的数据库身份验证，这在实际环境中当然是不推荐的。

不过，如果您愿意，可以在“高级连接选项”中的“身份验证”选项卡中选择基于用户的身份验证和密码。您可以通过点击上一个屏幕（图 6-3）中的“高级连接选项”来访问这些选项卡。

![](img/600184_1_En_6_Fig3_HTML.jpg)

高级连接选项窗口的截图。身份验证选项卡已被选中，在该选项卡下，用户名/密码身份验证方法被高亮显示。底部选中了“默认”按钮。

**图 6-3** 身份验证

此时，如果我们尝试连接，可能会收到如图 6-4 所示的错误。

![](img/600184_1_En_6_Fig4_HTML.jpg)

新建连接窗口的截图。页面右上角有一个收藏图标。下方提供了一个`URI`字段，其中包含本地主机地址。底部有“保存”、“保存并连接”和“连接”按钮。

**图 6-4** 连接被拒绝

这是因为我们需要确保`MongoDB`服务正在运行。启动服务的方法因操作系统而异。在 Windows 中，您可以通过输入`Services`来访问服务，然后查找`MongoDB Server`（图 6-5）。

![](img/600184_1_En_6_Fig5_HTML.jpg)

服务窗口的截图，列出了所有正在运行和可用的服务。`MongoDB Server`在列表中被选中。

**图 6-5** MongoDB 服务器

启动服务后，我们应该能够成功连接。

连接后，我们将可以访问服务器的默认数据库（图 6-6）。

![](img/600184_1_En_6_Fig6_HTML.jpg)

MongoDB Compass Community 窗口的截图，“数据库”选项卡处于活动状态。该选项卡列出了数据库名称、存储大小、集合和索引。

**图 6-6** 数据库



我们不会使用这个接口来创建新数据库，尽管我们可以这样做。我们只需让服务器保持运行即可。每次应用程序与后端交换数据时，我们都得启动它。

## 我们接下来要做什么

我们的应用程序将代表一个博客，这将让我们能够展示如何在后端执行 CRUD 操作。对于图形界面，我们不会从零开始，而是使用 `bootstrap` 提供的基础框架，特别是该框架的 `4.6` 版本。

在网站中，我们会在这个链接里找到一个名为“示例”的链接：[`https://getbootstrap.com/docs/4.6/examples/`](https://getbootstrap.com/docs/4.6/examples/)（图 6-7）。

![](img/600184_1_En_6_Fig7_HTML.jpg)

> 一个菜单截图列出了以下选项：文档、示例、主题、博览会和博客。其中“示例”选项被高亮显示。

**图 6-7** 示例

这将把我们带到一个包含大量模板的网格页面，这些模板展示了 `bootstrap` 的功能（图 6-8）。

![](img/600184_1_En_6_Fig8_HTML.jpg)

> 一个包含 6 个窗口的截图，标签分别为：封面、旋转木马、博客、登录、固定页脚和固定页脚导航栏。其中“博客”和“登录”窗口被高亮显示。

**图 6-8** 登录

我们既有适合我们博客的模板，也有将用于登录的模板。

所有这些示例都可以下载，以便我们使用（图 6-9）。

![](img/600184_1_En_6_Fig9_HTML.jpg)

> 一个页面示例部分的截图及其描述。下方给出了“下载源代码”按钮。

**图 6-9** 示例的源代码

解压文件后，我们会得到一个名为 `bootstrap.4.xx` 的目录，其中 `xx` 代表补丁和次要版本的编号，在你下载代码时可能有所不同。在这个主目录内，我们有一个名为 `site` 的目录，其中又有一个名为 `docs` 的目录。在这里，会有一个形如 `4.x` 的新目录，它对应于下载时文档的版本。最后，在内部，你会找到 `samples` 目录。在我的特定情况下，路径如下：`bootstrap-4.6.2\site\content\docs\4.6\examples`

这里包含了所有展示 `bootstrap4` 最重要功能的示例，包括 `blog` 和 `sign in`，这些将作为我们的起点（图 6-10）。

![](img/600184_1_En_6_Fig10_HTML.jpg)

> 一个文件夹列表截图，包含 album、blog、cover、checkout、grid 等。同时还提供了创建日期、时间和文件夹类型。

**图 6-10** 示例目录

## 启动项目

现在我们创建一个名为 `blog` 的新文件夹。进入 `blog` 文件夹内部，让我们创建新的 Angular 项目：

```
ng new frontend
```

在与 `frontend` 目录相同的层级下，我们再添加一个名为 `backend` 的新目录，它将包含对应我们 API 的 `Node.js` 代码。

最终我们将拥有这两个目录（图 6-11）。

![](img/600184_1_En_6_Fig11_HTML.jpg)

> 两个文件夹的截图：`backend` 和 `frontend`。其中 `frontend` 文件夹被选中。

**图 6-11** 项目结构

让我们在 IDE 中打开 `frontend` 文件夹目录。我们会看到类似图 6-12 的内容。

![](img/600184_1_En_6_Fig12_HTML.jpg)

> 一个 Microsoft VS Code 窗口的截图，展示了资源管理器菜单，其中 `frontend` 选项被选中。下面列出了 `frontend` 中的一系列选项。

**图 6-12** 项目结构

## 安装 Bootstrap

接下来，让我们将 `bootstrap` 添加到我们的应用程序中。我们已经在之前的章节中看到如何执行此操作，因此如有必要，可以参阅相关章节。此外，我们还需要安装 `jQuery` 和 `popper.js`，这部分内容之前也已经介绍过了。



现在让我们在 `frontend` 目录下打开控制台，运行 Angular 服务器：

```  
ng serve -o  
```

我们将看到我们已经熟悉的界面（图 6-13）。

![](img/600184_1_En_6_Fig13_HTML.jpg)

一张"欢迎使用前端"界面的截图。底部给出了三个链接：英雄之旅、CLI 文档和 Angular 块。

**图 6-13** 欢迎界面

## 登录组件

现在，我们来处理将用于登录的组件。首先，通过命令行生成它：

```  
ng g c components/login  
```

将 `login.component.xhtml` 的内容替换为以下内容：

```  
请登录  
电子邮件地址  

密码  

记住我  

登录  

& copy; 2017 - {{date | date: "yyyy"}}  
```

以上代码来自我们之前下载的 Bootstrap 登录示例，并做了一些修改。

我们需要在 `login.component.ts` 中添加 `date` 变量：

```  
date = new Date();  
```

现在，在 `login.component.css` 中添加样式：

```  
.main {  
text-align: center! important;  
display: -ms-flexbox;  
display: flex;  
-ms-flex-align: center;  
align-items: center;  
padding-top: 40px;  
padding-bottom: 40px;  
}  
.form-signin {  
width: 100%;  
max-width: 330px;  
padding: 15px;  
margin: auto;  
}  
.form-signin .checkbox {  
font-weight: 400;  
}  
.form-signin .form-control {  
position: relative;  
box-sizing: border-box;  
height: auto;  
padding: 10px;  
font-size: 16px;  
}  
.form-signin .form-control: focus {  
z-index: 2;  
}  
.form-signin input[type="email"] {  
margin-bottom: -1px;  
border-bottom-right-radius: 0;  
border-bottom-left-radius: 0;  
}  
.form-signin input[type="password"] {  
margin-bottom: 10px;  
border-top-left-radius: 0;  
border-top-right-radius: 0;  
}  
```

为了验证它是否生效，我们替换 `app.component.xhtml` 的内容以包含我们的新组件。

输出结果将如图 6-14 所示。

![](img/600184_1_En_6_Fig14_HTML.jpg)

一张登录界面页面的截图，包含电子邮件地址和密码字段。下方有一个"记住我"选项的复选框和一个登录按钮。

**图 6-14** 登录组件

为确保一切正确，我为你提供登录组件源代码的链接：  
- `login.component.xhtml`：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/01-login.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/01-login.component.xhtml)  
- `login.component.css`：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/02-login.component.css`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/02-login.component.css)  
- `login.component.ts`：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/03-login.component-v1.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/03-login.component-v1.ts)

## 应用的路由

到目前为止，我们已经成功在应用中显示了登录界面；但是，我们还没有定义任何路由。回顾前几章，我们将采用使用模块定义应用路由的方式。

在与 `app.module.ts` 文件相同的层级上，定义一个名为 `app.routes.ts` 的文件，内容如下：

```  
import { NgModule } from '@angular/core';  
import { RouterModule, Routes } from '@angular/router';  
import { LoginComponent } from './components/login/login.component';  

const routes: Routes = [  
{ path: '', component: LoginComponent },  
];  

@NgModule({  
imports: [RouterModule.forRoot(routes)],  
exports: [RouterModule]  
})  
export class AppRoutingModule {}  
```

为了使我们的模块可用，必须将其添加到 `app.module.ts` 的 `imports` 数组：

```  
imports: [  
BrowserModule,  
AppRoutingModule  
],  
```

因此，我们还应该添加以下这行：

```  
import { AppRoutingModule } from './app.routes';  
```

现在，我们可以将 `app.component.xhtml` 的内容替换如下。

### 用户模型

我们的登录界面已经显示出来，但还不可用。我们的想法是，通过它发送用户名和密码，并在服务器端验证该用户和密码，然后服务器返回响应，判断该用户是否可以被允许进入应用。现在，我们专注于创建一个用户模型，这个简单的类负责保存将要发送的用户名和密码。

在 `app` 文件夹下创建一个名为 `models` 的目录，然后在这个 `models` 目录中创建一个 `user.model.ts` 文件，内容如下：

```  
export class User {  
private username = '';  
private password = '';  

constructor(username: string, password: string) {  
this.username = username;  
this.password = password;  
}  
}  
```

正如我们所说，这是一个非常简单的类，包含两个属性：`username` 和 `password`。我们甚至可以更简化它：

```  
export class User {  
public username = '';  
public password = '';  

constructor() {}  
}  
```

这样，通过将 `username` 和 `password` 声明为公共属性，我们可以直接从类外部操作它们。但正如我们在介绍类的章节中所提到的，对象的属性不应该能够被对象外部的代码直接操作，因此我们将保留第一种方案。

## 登录服务

我们需要一个向后端（目前还没有）发送请求的服务，将要验证的用户名和密码发送过去。我们使用以下命令：

```  
ng g s services/login  
```

执行此命令后，我们会得到一个 `services` 目录和一个 `login.service.ts` 文件，内容如下：

```  
import { Injectable } from '@angular/core';  

@Injectable({  
providedIn: 'root'  
})  
export class LoginService {  

constructor() {}  
}  
```

作为第一步，添加一个 `login` 方法，它将接收一个 `User` 类型的对象，以及一个 `logout` 方法。我们暂时不实现这些方法的逻辑：

```  
login(user: User) {  
}  

logout() {}  
```

当然，我们必须有对应用户模型的导入语句：

```  
import { User } from '../models/user.model';  
```

目前，这就足够了。现在，我们将在登录组件中进行必要的更改，以便能够使用该服务。

## 添加表单逻辑

在此，我们将修改表单以捕获用户输入的数据。我们将使用 Angular 中所谓的**响应式表单**。这是 Angular 在处理表单时允许的两种方法之一。通过响应式表单，我们可以轻松跟踪模型的变化。目前我们只需要了解这些。

按以下方式修改 `login.component.ts` 的内容：

```  
import { Component, OnInit } from '@angular/core';  
import { FormBuilder, FormGroup, Validators } from '@angular/forms';  
import { LoginService } from '../../services/login.service';  
import { User } from '../../models/user.model';  

@Component({  
selector: 'app-login',  
templateUrl: './login.component.xhtml',  
styleUrls: ['./login.component.css']  
})  
export class LoginComponent implements OnInit {  
date = new Date();  
loginForm: FormGroup;  
submitted = false;  
loading = false;  
user: User = new User('', '');  
error: string = '';  

constructor(  
private formBuilder: FormBuilder,  
private loginService: LoginService  
) {  
this.loginForm = this.formBuilder.group({  
username: ['', Validators.required],  
password: ['', Validators.required]  
});  
}  

ngOnInit() {}  

get f() { return this.loginForm.controls; }  

onSubmit() {  
this.submitted = true;  
// 如果表单无效，则在此停止  
if (this.loginForm.invalid) {  
return;  
}  
this.loading = true;  
this.user = new User(this.f['username'].value, this.f['password'].value);  
console.log( this.user );  
}  
}  
```

有很多变化，但我们将逐一分析。首先，我们有以下新的导入语句：



```typescript
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { LoginService } from '../../services/login.service';
import { User } from '../../models/user.model';
```

前三项允许我们以编程方式定义表单，并对表单字段执行验证。更具体地说，`FormBuilder`使创建`FormGroup`更容易，`FormGroup`代表分组后的表单对象。然后我们导入服务（`LoginService`）和用户模型（`User`），这将用于与 API 进行通信。

接着我们定义了以下属性：

```typescript
loginForm: FormGroup;
submitted = false;
loading = false;
user: User = new User('', '');
error: string = '';
```

`loginForm`将是我们标识表单中控件组的变量。在更复杂的表单中，我们会有多个控件组，但在此例中，由于只有两个字段，因此不需要这样做。

变量`submitted`是一个标志，当表单提交时设为`true`；`loading`在等待服务器响应时设为`true`。接着我们有模型（`user`），而`error`将显示 API 返回的任何错误。

```typescript
constructor(
private formBuilder: FormBuilder,
private loginService: LoginService
) {}
ngOnInit() {
this.loginForm = this.formBuilder.group({
username: ['', Validators.required],
password: ['', Validators.required]
});
}
```

我们必须在构造函数中声明两个属性，一个用于`FormBuilder`，一个用于`LoginService`。然后，在`ngOnInit`函数中，我们实例化`FormBuilder`，并向其传递两个必填字段作为参数。

接着我们有一个 getter：

```typescript
get f() { return this.loginForm.controls; }
```

这个函数的目的在于允许我们通过标识符`f`来引用表单的控件。

最后，`onSubmit`函数在点击表单按钮时执行。在此函数中，会对必填字段进行验证，如果验证失败，流程将停止。否则，在此例中，我们只是将值输出到控制台。

在我们的`app.module.ts`中，必须进行以下重要修改。首先，添加如下导入：

```typescript
import { ReactiveFormsModule, FormsModule } from '@angular/forms';
```

然后，在`imports`数组中，我们必须添加这些导入的模块：

```typescript
imports: [
BrowserModule,
FormsModule,
ReactiveFormsModule,
AppRoutingModule
]
```

如果不做这些修改，我们将遇到错误。

现在让我们修改`login.component.xhtml`的内容，如下所示：

```html
{{error}}

<div>
  <h1>Please sign in</h1>
  <div>
    <label>Username</label>
    <input formControlName="username" required />

    <div *ngIf="submitted && f.username.errors?.required">
      Username is required
    </div>
  </div>
  <div>
    <label>Password</label>
    <input formControlName="password" required />

    <div *ngIf="submitted && f.password.errors?.required">
      Password is required
    </div>
  </div>
  <button type="submit">Sign in</button>
</div>
```

请注意第一个文本框中的内容：

```html
formControlName="username"
```

我们将文本框与`FormGroup`中的`username`控件进行了绑定。如果我们没有使用响应式表单（Reactive Forms）方法，而是使用了模板驱动方法，则会得到类似以下的内容：

```html
[(ngModel)] ="username"
```

其中`username`将引用`login.component.ts`中的一个属性。

有了这些修改，现在我们的登录页面看起来和之前几乎一样（图 6-15）。

![](img/600184_1_En_6_Fig15_HTML.jpg)

一张登录屏幕页面的截图，底部有电子邮件地址和密码字段以及登录按钮。

**图 6-15** 登录表单

但如果我们尝试在不输入用户名或密码的情况下登录，我们将会看到相应的错误信息（图 6-16）。

![](img/600184_1_En_6_Fig16_HTML.jpg)

一张登录屏幕页面的截图，底部有电子邮件地址和密码字段以及登录按钮。有两条错误消息分别显示“需要用户名”和“需要密码”。

**图 6-16** 必填字段

相反，如果我们输入了用户名和密码，我们将得到预期的控制台输出（图 6-17）。

![](img/600184_1_En_6_Fig17_HTML.jpg)

一张登录页面的截图，提供了用户名和密码并带有登录选项。右侧窗格显示检测控制台窗口。

**图 6-17** 控制台输出

也就是说，到目前为止一切正常。

现在我们在用户模型（`User`）中添加两个方法：

```typescript
getUserName() {
return this.username;
}
getPassword() {
return this.password;
}
```

现在我们可以完成`login.service.ts`中`login`方法的定义。但在此之前，我们需要在构造函数方法中声明一个私有属性：

```typescript
constructor( private http: HttpClient ) { }
```

当然，还需要相应的导入：

```typescript
import { HttpClient } from '@angular/common/http';
```

最后，我们可以按如下方式修改`login`方法：

```typescript
login(user: User) {
return this.http.post('/api/user/login', {
username : user.getUserName(),
password : user.getPassword()
});
}
```

当然，我们还没有编写 API，但很快会完成。`login`方法将返回一个可观察对象（observable），我们可以从登录组件（`login.component.ts`）中订阅它。以下是`login.component.ts`的`onSubmit`方法：

```typescript
onSubmit() {
this.submitted = true;
// stop here if form is invalid
if (this.loginForm.invalid) {
return;
}
this.loading = true;
this.user = new User(this.f.username.value, this.f.password.value);
this.loginService.login( this.user ).subscribe({
next: (result) => console.log(result),
error: (e) => console.error(e),
complete: () => console.info('complete')
});
}
```

然而，我们还需要在`app.module.ts`的`imports`数组中添加一个新的导入：

```
HttpClientModule
```

以及相应的代码行：

```typescript
import { HttpClientModule } from '@angular/common/http';
```

如果不这样做，我们将遇到图 6-18 所示的错误。

![](img/600184_1_En_6_Fig18_HTML.jpg)

一张错误页面的截图。顶部文字显示“Angular 正在以开发模式运行。”错误类型包括静态注入错误和空注入错误。

**图 6-18** 未导入`HttpClientModule`

如果一切正确，我们将看到登录屏幕。如果我们输入用户名和密码，我们会得到图 6-19 所示的错误。

![](img/600184_1_En_6_Fig19_HTML.jpg)

一张控制台选项卡的截图。下方文字显示“Angular 正在以开发模式运行。”下面显示了一条错误，消息为“404 路径未找到”。

**图 6-19** 路径未找到

然而，这是预期的错误，因为`api/user/login`路径尚不存在。但这告诉我们请求正在被发出。

为了完成第一部分，我将提供我们的组件、模型、服务和模块的代码链接，以确保一切工作正常。



## 应用程序代码

### `LoginComponent`

- `login.component.ts`
  - [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/04-login.component-v2.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/04-login.component-v2.ts)
- `login.component.xhtml`
  - [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/05-login.component-v2.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/05-login.component-v2.xhtml)

### 用户模型

- `user.model.ts`
  - [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/06-user.model.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/06-user.model.ts)

### `LoginService`

- `login.service.ts`
  - [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/07-login.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/07-login.service.ts)

### 路由

- `app.routes.ts`
  - [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/08-app.routes.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/08-app.routes.ts)

### `AppModule`

- `app.module.ts`
  - [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/09-app.module.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-06/09-app.module.ts)

## 总结

在本章中，我们为应用程序打下了基础。到目前为止，这将是迄今为止我们构建的最复杂的应用程序，但它无疑将帮助我们整合目前所学的所有概念。在下一章中，我们将通过编写用于验证用户身份的 API 来与后端进行协作。该 API 将使用 NodeJS 开发，并与 MongoDB 数据库进行通信。

