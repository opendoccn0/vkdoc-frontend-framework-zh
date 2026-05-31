# 11. 博客应用第 6 部分：编辑帖子

在本章中，我们将专注于编辑帖子，离完成应用的基本功能更近一步，尽管当然还会有一些细节需要我们稍后处理。

## 前端帖子模型

作为第一步，我们将为 `Post` 模型添加三个新方法。在文件 `post.model.ts` 中，添加：

```
setTitle(title: string) {
this.title = title;
}
setText(text: string) {
this.text = text;
}
setId(id: string) {
this.id = id;
}
```

这是三个设置器，为了确保无误，以下是模型的完整代码：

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
getId() {
return this.id;
}
setTitle(title: string) {
this.title = title;
}
setText(text: string) {
this.text = text;
}
setId(id: string) {
this.id = id;
}
}
```

接下来的修改将在我们的 `common.service.ts` 中进行。

## 通用服务

让我们添加两个新属性：

```
public postToEdit_Observable = new Subject();
postToEdit: Post = new Post('', '');
```

首先，添加一个新的可观察对象，我们将用它来通知某个帖子已被选中进行编辑。然后，声明一个变量来存储该帖子。

当然，我们需要引入语句：

```
import { Post } from '../models/post.model';
```

接下来，添加两个新方法：

```
notifyPostEdit(msg: string) {
this.postToEdit_Observable.next(msg);
}
setPostToEdit(post: any) {
this.postToEdit = new Post(post.title, post.text);
this.postToEdit.setId(post._id);
this.notifyPostEdit('');
}
```

第一个方法将发出通知，所有该可观察对象的订阅者都可以订阅它。在第二个方法中，我们首先根据用户的选择创建一个新帖子。请记住，在帖子组件中，显示的帖子*并非*帖子对象。它们只是普通对象，不符合我们 `Post` 模型的接口。这就是为什么我们根据用户选中的通用对象的标题和文本，创建了一个 `Post` 模型的新实例。然后，我们使用新的设置器为新帖子分配用户希望编辑的帖子的 ID。最后，发出通知。

让我们进一步澄清这一点。无论是在首页还是仪表盘，从后端接收到的帖子格式如下：

```
{
_id: " 5d05211736b99b35d4f9d458 ",
title: " Angular ",
text: " It's great ",
author_id: " 5ce9c7811b5fc391a55cbcfb "
}
```



## 排版后的文档

这是一个通用对象，当选择编辑时，它会实例化一个`Post`类型的对象，结构如下：

```
{
id: "5d05211736b99b35d4f9d458",
author_id: "",
title: "Angular ",
text:" It's great "
}
```

有些人可能会指出这很繁琐，他们说得对。更好的做法是，能够将从后端接收的对象根据前端需求转换为`Post`类型的对象。幸运的是，存在这样的方法，我们可以在发起请求的服务中实现它。但我们会将这个优化留到以后再做。

## Post Component

在`post.component.xhtml`中，我们将修改显示编辑图标的行，使其响应鼠标点击事件：

严格来说，我们只添加了以下部分：

```
(click)="setPostToEdit(post)"
```

现在在`post.component.ts`中添加方法：

```
setPostToEdit(post) {
this.commonService.setPostToEdit(post);
}
```

我们只是调用了`Common Service`的方法。如您所知，在使用它之前，我们必须添加必要的导入：

```
import { CommonService } from '../../services/common.service';
```

并修改构造函数以声明一个属性：

```
constructor( private commonService: CommonService ) {}
```

通过这些更改，当用户选择要编辑的帖子时，将发出通知，但我们还没有对该通知做出反应。我们将对此进行更改。

## Dashboard Component

首先，修改`dashboard.component.xhtml`，为**Add Post**按钮分配一个 ID：

```
<button #addPost>Add Post</button>
```

在`dashboard.component.ts`中的更改更多。

首先，添加一个属性来操作我们标识为`#addPost`的按钮：

```
@ViewChild('addPost') addBtn!: ElementRef;
```

当然，我们需要更改导入：

```
import { Component, OnInit } from '@angular/core';
```

改为：

```
import { Component, OnInit, ViewChild, ElementRef } from '@angular/core';
```

然后，按如下方式重写构造函数：

```
constructor(
private postService: PostService,
private auth: AuthService,
private router: Router,
private commonService: CommonService
) {
this.commonService.postToEdit_Observable.subscribe(res => {
this.addBtn.nativeElement.click();
});
}
```

在构造函数中，我们订阅了当帖子被选中编辑时发送的通知。作为对该事件的响应，子组件`AddPost`的**Add Post**按钮的点击事件将被调用。

最后，我们必须修改`AddPost Component`，以便在模态窗口中显示所选帖子的数据。

首先，添加构造函数：

```
constructor(
private formBuilder: FormBuilder,
private addPostService: AddPostService,
private commonService: CommonService
) {
this.postForm = this.formBuilder.group({
title: ['', Validators.required],
text: ['', Validators.required]
});
this.commonService.postToEdit_Observable.subscribe(res => {
this.post = this.commonService.postToEdit;
this.postForm = this.FormBuilder.group({
title: [this.post.getTitle(), Validators.required],
text: [this.post.getText(), Validators.required]
});
});
}
```

与之前版本的构造函数相比，更改如下：

```
this.commonService.postToEdit_Observable.subscribe(res => {
this.post = this.commonService.postToEdit;
this.postForm = this.FormBuilder.group({
title: [this.post.getTitle(), Validators.required],
text: [this.post.getText(), Validators.required]
});
});
```

在方法体中，我们订阅了通知选择要编辑帖子的可观察对象。当收到通知时，本地变量`post`存储要通过服务提供的要修改的帖子。然后，创建表单的控制组，将帖子的标题和文本作为值传入。

下一个更改在`onSubmit`方法中。让我们替换以下行：

```
this.post = new Post(this.f['title'].value, this.f['text'].value);
```

改为：

```
this.post.setText(this.f['title'].value);
this.post.setText(this.f['text'].value);
```

我们使用`Post`模型的设置器根据表单值更改标题和文本。

此时，如果我们选择一个帖子进行编辑，我们将看到表单有效地显示了所选帖子的值。然而，我们遇到了一个问题。如果我们选择帖子编辑，关闭模态窗口，然后点击**Add Post**按钮，我们会发现表单中显示了上一个选定帖子的值。让我们处理这个问题。

问题在于，我们无法区分模态窗口是由`dashboard.component.xhtml`中的**Add Post**按钮调用的，还是由`Post Component`实例的任何编辑按钮调用的。

首先，按如下方式修改`Common Service`。我们添加一个新的可观察对象：

```
public postToAdd_Observable = new Subject();
```

一个新的通知：

```
notifyPostToAdd(msg: string) {
this.postToAdd_Observable.next(msg);
}
```

以及一个触发通知的新方法：

```
setPostToAdd() {
this.postToEdit = new Post('', '');
this.postToEdit.setId('');
this.notifyPostToAdd();
}
```

为确保无误，这里是文件的链接：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/03-common.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/03-common.service.ts)。

现在，在`dashboard.component.xhtml`中，在**Add Post**按钮下方添加以下按钮：

```
<button #editPost>Edit Post</button>
```

在`dashboard.component.ts`文件中，添加对新按钮的引用：

```
@ViewChild('editPost') editBtn: ElementRef;
```

现在在构造函数中，将以下行：

```
this.addBtn.nativeElement.click();
```

改为：

```
this.editBtn.nativeElement.click();
```

此外，添加一个新方法：

```
resetPost() {
this.commonService.setPostToAdd();
}
```

此方法调用`setPostToAdd`方法，正如我们所看到的，该方法为`postToEdit`变量分配一个新的空`Post`，并发出相应的通知：

```
this.postToEdit = new Post('', '');
this.postToEdit.setId('');
this.notifyPostToAdd();
```

`resetPost`方法将通过点击**Add Post**按钮来调用。按如下方式修改它：

```
<button (click)="resetPost()">Add Post</button>
```

总结一下到目前为止的内容：当用户点击 Dashboard Component 的**Add Post**按钮时，会调用一个 Common Service 方法，该方法生成一个新的空帖子并发出通知。

现在，我们必须更改`AddPost Component`以响应通知。

## AddPost Component

按如下方式替换构造函数：

```
constructor(
private formBuilder: FormBuilder,
private addPostService: AddPostService,
private commonService: CommonService
) {
this.postForm = this.formBuilder.group({
title: ['', Validators.required],
text: ['', Validators.required]
});
this.commonService.postToEdit_Observable.subscribe(res => {
this.post = this.commonService.postToEdit;
this.postForm = this.formBuilder.group({
title: [this.post.getTitle(), Validators.required],
text: [this.post.getText(), Validators.required]
});
});
this.commonService.postToAdd_Observable.subscribe(res => {
this.post = this.commonService.postToEdit;
this.postForm = this.formBuilder.group({
title: [this.post.getTitle(), Validators.required],
text: [this.post.getText(), Validators.required]
});
});
}
```

您可能已经注意到，我们正在订阅由新可观察对象发出的新通知。但是，在两个订阅上运行的代码是相同的。让我们解决这个问题。

让我们添加一个新方法：

```
setPostToEdit() {
this.post = this.commonService.postToEdit;
this.postForm = this.formBuilder.group({
title: [this.post.getTitle(), Validators.required],
text: [this.post.getText(), Validators.required]
});
}
```

通过它，我们可以按如下方式重写构造函数：



```typescript
constructor(
private formBuilder: FormBuilder,
private addPostService: AddPostService,
private commonService: CommonService
) {
this.commonService.postToEdit_Observable.subscribe(res => {
this.setPostToEdit();
});
this.commonService.postToAdd_Observable.subscribe(res => {
this.setPostToEdit();
});
}
```

现在，如果选择一篇帖子进行编辑，关闭窗口，然后点击**添加帖子**按钮，我们会看到字段显示为空白——这是预期的行为。此时，如果我们尝试添加新帖子，可以顺利完成；但如果尝试编辑特定帖子，则只会得到一篇重复的帖子。

我们需要在 `onSubmit` 方法中修改帖子的提交逻辑。在以下代码行之后：

```typescript
this.post.setTitle(this.f.title.value);
this.post.setText(this.f.text.value);
```

立即添加如下代码：

```typescript
if (this.post.getId() === '') {
this.addPostService.addPost( this.post ).subscribe({
next: (result: any) => {
if (result ['status'] === 'success') {
this.closeBtn.nativeElement.click();
this.commonService.notifyPostAddition('');
} else {
console.log ( 'Error adding post' );
}
},
error: (e: any) => {},
complete: () => { console.info('complete') }
});
} else {
this.addPostService.updatePost( this.post ).subscribe({
next: (result: any) => {
if (result ['status'] === 'success') {
this.closeBtn.nativeElement.click();
this.commonService.notifyPostAddition('');
} else {
console.log( 'Error updating post' );
}
},
error: (e: any) => {},
complete: () => { console.info('complete') }
});
}
}
```

以下是 `onSubmit` 方法的完整代码：

```typescript
onSubmit() {
this.submitted = true;
// stop here if form is invalid
if (this.postForm.invalid) {
return;
}
this.post.setText(this.f['title'].value);
this.post.setText(this.f['text'].value);
if (this.post.getId() === '') {
this.addPostService.addPost( this.post ).subscribe({
next: (result: any) => {
if (result ['status'] === 'success') {
this.closeBtn.nativeElement.click();
this.commonService.notifyPostAddition('');
} else {
console.log ( 'Error adding post' );
}
},
error: (e: any) => {},
complete: () => { console.info('complete') }
});
} else {
this.addPostService.updatePost( this.post ).subscribe({
next: (result: any) => {
if (result ['status'] === 'success') {
this.closeBtn.nativeElement.click();
this.commonService.notifyPostAddition('');
} else {
console.log( 'Error updating post' );
}
},
error: (e: any) => {},
complete: () => { console.info('complete') }
});
}
}
```

不过您可能已经注意到这个方法的新版本存在一些问题。首先来分析一下被求值的条件：

```typescript
if (this.post.getId() === '')
```

集成开发环境可能会警告我们，`Post` 类中没有 `getId` 方法。我们现在就来添加它。在 `post.model.ts` 中添加：

```typescript
getId() {
return this.id;
}
```

下一个问题是，`AddPostService` 中没有 `updatePost` 方法。我们来添加它。

### 添加帖子的服务

在 `add-post.service.ts` 中添加：

```typescript
updatePost(post: Post) {
console.log(post);
const user = JSON.parse(localStorage.getItem('currentUser') as string);
return this.http.post('/api/post/updatePost', {
id: post.getId(),
title : post.getTitle(),
text : post.getText(),
author_id: user.id
});
}
```

太棒了。前端的部分已经全部完成。接下来我们需要在 API 中添加对应的端点。

### 更新帖子的方法

在 `index.js` 中添加如下代码：

```javascript
app.post('/api/post/updatePost', (req, res) => {
mongoose.connect(url, { }, function(err) {
if (err) throw err;
Post.update(
{ _id: req.body.id },
{ title: req.body.title, text: req.body.text },
(err, Doc) => {
if (err) throw err;
return res.status(200).json({
status: 'success',
data: Doc
})
})
});
});
```

端点就绪后，我们就可以编辑帖子了（图 11-1 至 11-3）。

![](img/600184_1_En_11_Fig3_HTML.jpg)

标题为“angular January 1, 2014 by Mark”的窗口。下方文字显示：“It's great. Yeah!”

**图 11-3** 编辑帖子



![](img/600184_1_En_11_Fig2_HTML.jpg)

一个弹出窗口，标题为模态标题。它包含两个字段，标签分别为"Angular"和"It's Great"，底部有添加按钮。

**图 11-2**  
编辑帖子

![](img/600184_1_En_11_Fig1_HTML.jpg)

一个弹出窗口，标题为模态标题。它包含两个字段，标签分别为"Angular"和"It's Great"，底部有添加按钮。

**图 11-1**  
编辑帖子

与往常一样，我们在本章末尾提供相关代码的链接，以确保一切功能正常。

**后端源代码**  
`index.js`  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/02-index.js`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/02-index.js)

**前端源代码**  
**通用服务**  
`common.service.ts`  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/03-common.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/03-common.service.ts)

**仪表盘组件**  
`dashboard.component.xhtml`  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/04-dashboard.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/04-dashboard.component.xhtml)  
`dashboard.component.ts`  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/05-dashboard.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/05-dashboard.component.ts)

**帖子组件**  
`post.component.xhtml`  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/06-post.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/06-post.component.xhtml)  
`post.component.ts`  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/07-post.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/07-post.component.ts)

**添加帖子组件**  
`add-post.component.ts`  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/08-add-post.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/08-add-post.component.ts)

**添加帖子服务**  
`add-post-service.ts`  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/09-add-post.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-11/09-add-post.service.ts)

我们的应用功能已接近完善。我们只需要处理帖子删除功能，即可完成所有 CRUD 操作。

## 总结

在这一简短的章节中，我们再次利用可观察对象（observables），添加了编辑帖子的功能。下一章将处理删除功能，篇幅也同样简短。待基本功能完善后，我们将致力于打磨应用的细节，以提升其效率和外观。

