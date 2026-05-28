# 12. 博客应用第七部分：删除帖子

我们用于删除帖子的逻辑与编辑组件的逻辑非常相似。在负责展示用户创建的每个帖子的帖子组件中，当点击删除图标时，将触发一个事件。该事件将导致组件类中执行一个方法，将选中的帖子发送给通用服务。通用服务将对该帖子执行一些操作并发出通知。在仪表盘组件中，我们将订阅此通知，以弹出一个模态窗口，请求确认删除操作。

## 通用服务

我们将首先定义一个新的可观察对象：

```
public postToDelete_Observable = new Subject();
```

以及一个类型为 `Post` 的新属性：

```
postToDelete: Post = new Post('', '');
```

请确保已进行相应的导入：

```
import { Post } from '../../models/post.model';
```

然后添加通知方法：

```
notifyPostDelete(msg: string) {
  this.postToDelete_Observable.next(msg);
}
```

最后，添加接收待删除帖子、对其进行操作并发送通知的方法：

```
setPostToDelete(post: any) {
  this.postToDelete = new Post('', '');
  this.postToDelete.setId(post._id);
  this.notifyPostDelete('');
}
```

在 `Common Service` 端的操作就完成了，都是我们已经见过的方法。

## Dashboard 组件

首先修改 `dashboard.component.xhtml` 文件。首先添加一个模态窗口，当我们在每篇帖子的编辑图标旁边点击删除图标时，该窗口会显示一条确认信息。

在以下代码行后：

复制以下内容：

```
Delete Post

& times;

Are you sure you want to delete this post?

Cancel
Delete

```

以下是包含代码片段的文件链接：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/01-dashboard.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/01-dashboard.component.xhtml)。要使此窗口显示，需要添加一个按钮，该按钮本身不会显示，但会用于触发调用该窗口的事件。

在以下代码行旁：

```
Edit Post
```

添加：

```
Delete Post
```

我们现在有了一个 id 为 `deletePost` 的按钮。接下来，在 `dashboard.component.ts` 文件中，我们需要添加一个引用新按钮的属性：

```
@ViewChild('deletePost') deleteBtn!: ElementRef;
```

同时，添加一个用于存储待删除帖子的属性：

```
postToDelete: Post = new Post('', '');
```

那么，何时会将选中的待删除帖子赋值给该变量呢？

当我们响应 `Common Service` 将要发送的通知时（我们必须在构造函数中订阅该通知），该方法如下所示：

```
builder(
  private postService: PostService,
  private auth: AuthService,
  private router: Router,
  private commonService: CommonService
) {
  this.commonService.postToEdit_Observable.subscribe(res => {
    this.editBtn.nativeElement.click();
  });
  this.commonService.postToDelete_Observable.subscribe(res => {
    this.postToDelete = this.commonService.postToDelete;
    this.deleteBtn.nativeElement.click();
  });
}
```

另外请注意，在模态确认窗口的**删除**按钮上，我们定义了以下内容：

```
(click)="delete()"
```

我们将监听 `click` 事件以触发一个名为 `delete` 的事件，目前可以先这样定义：

```
delete() {
  console.log(this.postToDelete);
}
```

## Post 组件

第一个更改将在 `post.component.xhtml` 文件中进行。将显示删除图标的代码行替换为以下内容：

实际上，我们只添加了：

```
(click)="setPostToDelete(post)"
```

逻辑上，`setPostToDelete` 方法尚不存在。下一步是在 `post.component.ts` 中创建它：

```
setPostToDelete(post: any) {
  this.commonService.setPostToDelete(post);
}
```

该方法接收选中的帖子，并将其传递给 `Common Service` 的 `setPostToDelete` 方法，从而启动我们开头提到的循环。

完成这些更改后，当点击帖子的删除图标时，我们应该会看到类似图 12-1 的内容。

![](img/600184_1_En_12_Fig1_HTML.jpg)

一个标题为"删除帖子"的对话框。下方文字为：您确定要删除此帖子吗？底部有"取消"和"删除"按钮。"删除"按钮被选中。

**图 12-1** 删除帖子

当我们点击`删除`时，控制台会显示类似图 12-2 的内容。

![](img/600184_1_En_12_Fig2_HTML.jpg)

控制台窗口有两行代码。点击`删除`后，控制台窗口将显示帖子、作者 ID 和已被删除的文本。

**图 12-2** 删除帖子的控制台输出

我们只保留了待删除帖子的 id，这是唯一我们需要的信息。现在我们来编写调用 API 删除帖子的方法，并将选中帖子的 id 作为参数发送。

在 `add-post.service.ts` 中，添加：

```
deletePost(post: Post) {
  return this.http.post('/api/post/deletePost', {
    id: post.getId()
  });
}
```

这是一个非常简单的方法。

现在回到我们的 Dashboard 组件，重写 `delete` 方法。但在那之前，必须在构造函数中声明一个 `AddPostService` 类型的属性：

```
builder(
  private postService: PostService,
  private auth: AuthService,
  private router: Router,
  private commonService: CommonService,
  private addPostService: AddPostService
)
```

当然，必须包含导入语句：

```
import { AddPostService } from '../../services/add-post.service';
```

现在，我们可以重写 `delete` 方法了：

```
delete() {
  this.addPostService.deletePost( this.postToDelete ).subscribe(
    (res) => {
      this.getPosts();
    });
}
```

至此，前端部分已完成；现在轮到处理我们的 API 了。

## index.js

在 `index.js` 文件中，我们创建以下方法：

```
app.post('/api/post/deletePost', (req, res) => {
  mongoose.connect(url, { },
    function(err) {
      if (err) throw err;
      Post.findByIdAndRemove(req.body.id,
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

以下是包含相应代码片段的文件：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/02-index.js`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/02-index.js)。完成这些更改后，删除功能将正常工作。我们来试一下，添加一篇帖子然后尝试删除它。可以工作，但有一个问题：模态确认窗口仍然会显示。有些人可能已经想到如何解决这个问题了。没错，我们将在**取消**按钮上添加一个 id，并在 `Dashboard` 组件中添加相应的引用，以便以编程方式调用其 click 方法。

首先，在 `dashboard.component.xhtml` 中修改**取消**按钮的定义：

```
Cancel
```

现在我们可以添加一个属性：

```
@ViewChild('cancelBtn') cancelBtn!: ElementRef;
```

并得到 `delete` 方法的最终版本：

```
delete() {
this.addPostService.deletePost( this.postToDelete ).subscribe(
(res) => {
this.getPosts();
this.cancelBtn.nativeElement.click();
});
}
```

至此，我们完成了删除功能。和往常一样，我会包含所有修改过的文件代码。

## 前端源代码

### 公共服务

- `common.service.ts`

- [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/03-common.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/03-common.service.ts)

### 仪表盘组件

- `dashboard.component.xhtml`

- [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/04-dashboard.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/04-dashboard.component.xhtml)

- `dashboard.component.ts`

- [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/05-dashboard.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/05-dashboard.component.ts)

### 帖子组件

- `post.component.xhtml`

- [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/06-post.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/06-post.component.xhtml)

- `post.component.ts`

- [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/07-post.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/07-post.component.ts)

### AddPost 服务

- `add-post.service.ts`

- [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/08-add-post.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/08-add-post.component.ts)

## 后端源代码

- `index.js`

- [`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/09-index.js`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-12/09-index.js)

## 总结

在前几章中，我们构建了一个功能性的应用程序，展示了组件间通信以及使用服务与服务器上托管的 API 进行通信等概念。我们的博客对一种实体类型执行了基本的 CRUD 操作，从这个意义上说，它非常简单，但同时以它为指南，我们可以构建任意复杂的应用程序。其中还有一些细节需要完善，随着您为本书添加更多内容，我们将处理这些细节。