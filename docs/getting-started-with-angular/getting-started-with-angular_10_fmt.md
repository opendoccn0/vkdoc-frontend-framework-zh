# 10. 博客应用第 5 部分：添加帖子

在本章中，我们将添加注册新帖子所需的功能。为此，我们将设计一个简单的表单，包含两个需要填写的字段：帖子的标题和正文。此外，作为发送到后端数据的一部分，我们将包含用户 ID，以便用户在进入其仪表盘时可以对帖子进行筛选。

## AddPost 组件

生成一个新组件：

```
ng g c components/addPost
```

将 `add-post.component.ts` 的内容替换为以下内容：

```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';

@Component({
  selector: 'app-add-post',
  templateUrl: './add-post.component.html',
  styleUrls: ['./add-post.component.css']
})
export class AddPostComponent implements OnInit {
  postForm: FormGroup;
  submitted = false;

  constructor( private formBuilder: FormBuilder ) {
    this.postForm = this.formBuilder.group({
      title: ['', Validators.required],
      text: ['', Validators.required]
    });
  }

  ngOnInit () {}

  get f() { return this.postForm.controls; }

  onSubmit() {
    this.submitted = true;

    // stop here if form is invalid
    if (this.postForm.invalid) {
      return;
    }
  }
}
```

鉴于我们处理登录表单的经验，这部分代码应该已经很熟悉了。

我们导入构建表单所需的模块：

```typescript
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
```

然后我们初始化一对属性：

```typescript
postForm: FormGroup;
submitted = false;
```

`postForm` 将引用我们的表单控件组。再次说明，对于这样一个简单的表单，我们只有一个控件组。`submitted` 将作为一个标志，用于指示表单何时被提交。

然后是构造函数：

```typescript
constructor( private formBuilder: FormBuilder ) {
  this.postForm = this.formBuilder.group({
    title: ['', Validators.required],
    text: ['', Validators.required]
  });
}
```

我们声明了一个私有属性来引用我们的表单并对其进行初始化。我们声明了两个控件：`title` 和 `text`，它们都是必填项。

目前，我们的 `onSubmit()` 方法仅在表单无效时返回，不执行其他操作。这里是该文件的链接：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/01-add-post.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/01-add-post.component.ts)

现在，让我们替换 `add-post.component.html` 的内容如下：

```html
<div class="modal-header">
  <h5 class="modal-title">Modal title</h5>
  <button type="button" class="close" data-dismiss="modal" aria-label="Close">
    <span aria-hidden="true">&times;</span>
  </button>
</div>
<div class="modal-body">
  <form [formGroup]="postForm" (ngSubmit)="onSubmit()">
    <div class="form-group">
      <label for="title">Title</label>
      <input type="text" formControlName="title" class="form-control" [ngClass]="{ 'is-invalid': submitted && f.title.errors }" />
      <div *ngIf="submitted && f.title.errors" class="invalid-feedback">
        <div *ngIf="f.title.errors.required">Title is required</div>
      </div>
    </div>
    <div class="form-group">
      <label for="text">Text</label>
      <textarea formControlName="text" class="form-control" [ngClass]="{ 'is-invalid': submitted && f.text.errors }"></textarea>
      <div *ngIf="submitted && f.text.errors" class="invalid-feedback">
        <div *ngIf="f.text.errors.required">Text is required</div>
      </div>
    </div>
    <div class="modal-footer">
      <button type="submit" class="btn btn-primary">Add</button>
    </div>
  </form>
</div>
```

下面是该文件对应的链接：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/02-add-post.component.html`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/02-add-post.component.html)

现在，我们可以在仪表盘中使用这个新组件了。在 `dashboard.component.html` 中：

```html
<div class="container">
  <h1>Dashboard</h1>
  <app-add-post></app-add-post>
  <a class="nav-link nav-item" routerLink="/add-post">Add Post</a>
  <a class="nav-link nav-item" routerLink="/my-posts">My Posts</a>
</div>
```

请注意组件标签添加的位置。

同时，请注意`添加帖子`按钮的定义发生了变化：

```html
<a class="nav-link nav-item" routerLink="/add-post">Add Post</a>
```

为了确保万无一失，这里是 `dashboard.component.html` 文件的链接：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/03-dashboard.component.html`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/03-dashboard.component.html)

现在，点击`添加帖子`按钮，我们应该会看到模态窗口出现，如图 10-1 所示。

![img/600184_1_En_10_Fig1_HTML.jpg](img/600184_1_En_10_Fig1_HTML.jpg)

一个弹出菜单的截图，标题为 “modal title”。它有两个字段：“titles” 和 “text”。底部有一个 “Add” 按钮。

**图 10-1**

添加模态框

如果我们尝试在没有填写字段的情况下提交表单，将会看到错误提示（图 10-2）。

![img/600184_1_En_10_Fig2_HTML.jpg](img/600184_1_En_10_Fig2_HTML.jpg)

一个弹出菜单的截图，标题为 “modal title”。它有两个字段：“titles” 和 “text”，并显示错误消息 “title is required” 和 “text is required”。底部有一个 “Add” 选项。

**图 10-2**

添加模态框错误提示

在前端部分基本完成后，现在让我们将注意力集中到我们的 API 上，我们将在其中添加一个负责将帖子插入数据库的端点。

在此，我想提一个建议。您可能已经注意到，每次我们更改 API（即修改后端的 `index.js` 文件）时，都必须使用 `Ctrl+C` 停止服务器，然后用 `node index.js` 重新启动，才能使更改生效。这可能会很繁琐，但幸运的是，我们有办法避免这种情况。我们可以安装一个名为 `nodemon` ([`https://nodemon.io/`](https://nodemon.io/)) 的实用工具，它会监控我们对源代码的更改并自动重启服务器。这样，我们只需启动一次服务器，然后就可以专注于编写代码，同时自动看到更改后的效果。这不是强制要求安装的工具，但非常方便。

要安装它，我们只需在终端中输入以下命令：

```
npm install -g nodemon
```

`-g` 标志表示我们希望全局安装此工具。现在，从我们的后端目录出发，只需使用 `nodemon` 命令而不是 `node` 命令来启动服务器即可（图 10-3）。

![img/600184_1_En_10_Fig3_HTML.jpg](img/600184_1_En_10_Fig3_HTML.jpg)

MINGW64 /c/Users/Victor/Desktop/Angular/blog/backend 的截图。底部是 Nodemon 命令，提示信息为 “starting node index dot j s”。

**图 10-3**

Nodemon

这并不是绝对必要的，但确实很方便。

现在，让我们继续开发我们的 API。

## createPost 方法

将以下方法添加到 `index.js` 中：

```
app.post('/api/post/createPost', (req, res) => {
mongoose.connect(url, { }, function(err) {
if (err) throw err;
const post = new Post({
title: req.body.title,
text: req.body.text,
author_id: mongoose.Types.ObjectId(req.body.author_id)
});
post.save((err, Doc) => {
if (err) throw err;
return res.status(200).json({
status: 'success',
data: Doc
})
})
});
});
```

这里是相应的代码片段链接：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/04-index.js`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/04-index.js)。

后端部分就这些了。现在让我们回到前端，从添加一个帖子模型开始。

## 帖子模型

在我们的 `models` 目录中，添加一个 `post.model.ts` 文件，内容如下：

```
export class Post {
private id = '';
private title;
private text;
private author_id = '';
constructor(title: string, text: string) {
this.title = title;
this.text = text;
}
getTitle() {
return this.title;
}
getText() {
return this.text;
}
}
```

这里是相应文件的链接：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/05-post.model-v1.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/05-post.model-v1.ts)。

这是一个简单的类。在构造函数中，我们设置了 `title` 和 `text` 的值，并添加了一对 getter 方法来获取这两个属性的值。此外，我们还有一个用于 `author_id` 的 setter。

我们现在创建一个名为 `addPost` 的服务：

```
ng g s services/addPost
```

这将为我们生成一个 `add-post.service.ts` 文件。让我们将其内容替换为以下内容：

```
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Post } from '../models/post.model';
@Injectable({
providedIn: 'root'
})
export class AddPostService {
constructor(private http: HttpClient) {}
addPost(post: Post) {
const user = JSON.parse(localStorage.getItem('currentUser') as string);
return this.http.post('/api/post/createPost', {
title : post.getTitle(),
text : post.getText(),
author_id: user.id
});
}
}
```

下一步，我们将修改 `add-post.component.ts` 文件以使用该服务。

我们添加必要的导入：

```typescript
import { AddPostService } from '../../services/add-post.service';
```

修改构造函数，添加对服务的引用：

```typescript
constructor(
private formBuilder: FormBuilder,
private addPostService: AddPostService
) {}
```

还需要导入帖子模型：

```typescript
import { Post } from '../../models/post.model';
```

并初始化一个属性：

```typescript
post: Post = new Post('', '');
```

现在我们可以修改 `onSubmit` 方法以使用该服务：

```typescript
onSubmit() {
this.submitted = true;
// stop here if form is invalid
if (this.postForm.invalid) {
return;
}
this.post = new Post(this.f['title'].value, this.f['text'].value);
this.addPostService.addPost( this.post ).subscribe({
next: (result: any) => {
if (result ['status'] === 'success') {
} else {
console.log( 'Error adding post' );
}
},
error: (e: any) => {},
complete: () => { console.info('complete') }
});
}
```

为了确保无误，这里是 `AddPostComponent` 的完整代码：

```typescript
import { Component, OnInit } from '@angular/core';
import { FormBuilder, FormGroup, Validators } from '@angular/forms';
import { AddPostService } from '../../services/add-post.service';
import { Post } from '../../models/post.model';
@Component({
selector: 'app-add-post',
templateUrl: './add-post.component.xhtml',
styleUrls: ['./add-post.component.css']
})
export class AddPostComponent implements OnInit {
postForm: FormGroup;
submitted = false;
post: Post = new Post('', '');
constructor(
private formBuilder: FormBuilder,
private addPostService: AddPostService
) {
this.postForm = this.formBuilder.group({
title: ['', Validators.required],
text: ['', Validators.required]
});
}
ngOnInit() {}
get f() { return this.postForm.controls; }
onSubmit() {
this.submitted = true;
// stop here if form is invalid
if (this.postForm.invalid) {
return;
}
this.post = new Post(this.f['title'].value, this.f['text'].value);
this.addPostService.addPost( this.post ).subscribe({
next: (result: any) => {
if (result ['status'] === 'success') {
} else {
console.log( 'Error adding post' );
}
},
error: (e: any) => {},
complete: () => { console.info('complete') }
});
}
}
```

应用这些更改后，我们可以尝试添加一个新帖子（图 10-4）。

![A screenshot titled, modal title has the following texts in 2 fields, angular, and it's great. Add button is at the bottom.](img/600184_1_En_10_Fig4_HTML.jpg)

图 10-4 添加帖子

我们可以使用`MongoDB Compass`查看已插入一个新文档，如图 10-5 所示（可能需要刷新界面）。

![A screenshot contains the new document. 5 lines of commands at the bottom is highlighted. Angular as subject and it's great as text, are between i d and author i d.](img/600184_1_En_10_Fig5_HTML.jpg)

图 10-5 数据库中的新帖子

但是，我们注意到模态窗口仍然存在。如果我们关闭并刷新页面，我们将看到新帖子（图 10-6）。

![A screenshot of dashboard contains the my posts section. It includes Angular with an entry of, it's great and Sample Post with an empty bar.](img/600184_1_En_10_Fig6_HTML.jpg)

图 10-6 新帖子已添加

从逻辑上讲，我们应避免让模态窗口保持打开状态。为此，我们将使用`viewChild`装饰器，它允许你使用一个属性来引用组件的元素。

在`add-post.component.xhtml`中，我们有以下按钮的定义：

```html
This is the button used to close the modal window, the x in the
upper-right corner.
```

我们可以通过`viewChild`属性来引用该按钮。在`add-post.component.ts`中，让我们按如下方式修改第一个导入语句：

```typescript
import { Component, OnInit, ViewChild, ElementRef } from '@angular/core';
```

然后添加以下属性：

```typescript
@ViewChild('closeBtn') closeBtn!: ElementRef;
```

这样，我们就可以按如下方式重写`onSubmit`方法：

```typescript
onSubmit() {
this.submitted = true;
// stop here if form is invalid
if (this.postForm.invalid) {
return;
}
this.post = new Post(this.f['title'].value, this.f['text'].value);
this.addPostService.addPost( this.post ).subscribe({
next: (result: any) => {
if (result ['status'] === 'success') {
this.closeBtn.nativeElement.click();
} else {
console.log( 'Error adding post' );
}
},
error: (e: any) => {},
complete: () => { console.info('complete') }
});
}
}
```

此处是代码片段：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/07-add-post.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/07-add-post.component.ts)。现在，添加新帖子后，模态窗口将关闭。这并不是`viewChild`的唯一用途。它还可以用于从父组件引用子组件，以便能够访问子组件的属性或方法。我们已经解决了一个问题，但仍存在添加新帖子后更新仪表板的问题。为此，我们将利用`Observables`的强大功能。

## Observables

`Observables`提供了一种在发送者与一个或多个订阅者之间进行基于消息通信的形式。作为对事件的响应，发送者发送一个通知，该通知由所有订阅者接收。应用示例包括检测用户何时注册，并将订阅信息传递给负责发送电子邮件的组件。

首先，我们添加一个新服务：

```bash
ng g s services/common
```

这将生成一个新的`common.service.ts`文件。让我们用以下内容替换其内容：

```typescript
import { Injectable } from '@angular/core';
import { Subject } from 'rxjs';
@Injectable({
providedIn: 'root'
})
export class CommonService {
public postAdded_Observable = new Subject();
constructor() {
}
notifyPostAddition(msg: string) {
this.postAdded_Observable.next(msg);
}
}
```

现在让我们再次修改`add-post.component.ts`。添加对新服务的导入：

```typescript
import { CommonService } from '../../services/common.service';
```

然后在构造函数中添加：

```typescript
builder(
private formBuilder: FormBuilder,
private addPostService: AddPostService,
private commonService: CommonService
) {}
```

最后，在`add-post.component.ts`的`onSubmit`方法中添加：

```typescript
onSubmit() {
this.submitted = true;
// stop here if form is invalid
if (this.postForm.invalid) {
return;
}
this.post = new Post(this.f['title'].value, this.f['text'].value);
this.addPostService.addPost( this.post ).subscribe({
next: (result: any) => {
if (result ['status'] === 'success') {
this.closeBtn.nativeElement.click();
this.commonService.notifyPostAddition('');
} else {
console.log( 'Error adding post' );
}
},
error: (e: any) => {},
complete: () => { console.info('complete') }
});
}
```

通知已发出，但我们的仪表板组件必须对此作出响应。

将以下导入添加到`dashboard.component.ts`：

```typescript
import { CommonService } from '../../services/common.service';
```

在构造函数中初始化一个新属性：

```typescript
constructor(
private postService: PostService,
private auth: AuthService,
private router: Router,
private commonService: CommonService
)
```

现在修改`ngOnInit`方法：

```typescript
ngOnInit() {
this.getPosts();
this.commonService.postAdded_Observable.subscribe((res) => {
this.getPosts();
});
}
```

通过这些修改，当添加新帖子时，我们将看到仪表板屏幕立即显示新添加的帖子。与往常一样，我们将以包含源代码的`gists`来结束本章，以确保一切正常。

## 后端源代码

`index.js`

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/08-index.js`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/08-index.js)

## 前端源代码

`add-post.component.ts`

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/09-add-post.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/09-add-post.component.ts)

`dashboard.component.ts`

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/10-dashboard.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/10-dashboard.component.ts)

`common.service.ts`

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/11-common.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/11-common.service.ts)

`post.model.ts`

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/12-post.model-v2.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-10/12-post.model-v2.ts)

## 小结

至此，我们已经完成了添加帖子所需的基本功能。当然，有些地方肯定还可以改进。例如，目前我们的帖子还不支持文本格式以外的内容。但我们正在完成基本的 CRUD 操作，将来会有时间进行必要的改进。在下一章中，我们将专注于编辑帖子。