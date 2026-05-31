# 8. 博客应用第 3 部分：显示帖子


## 构建单个帖子的组件

本章的目标是构建一个代表单个帖子的组件，该组件将显示在主页上。这也意味着我们需要在数据库中新增一个集合来存储这些帖子。

### 修改 `User` 类

目前，前端中的 `User` 类形式如下：

```
export class User {
    private username = '';
    private password = '';
    constructor(username: string, password: string) {
        this.username = username;
        this.password = password;
    }
    getUserName() {
        return this.username;
    }
    getPassword() {
        return this.password;
    }
}
```

在这个类中，我们有两个字段：`username` 和 `password`。然而，为了建立用户与其发布的帖子之间的关系，用户需要一个唯一标识符 `id`。

当文档被插入集合时，MongoDB 会负责分配 `id`，正如我们可以在用户登录后看到的那样（图 8-1）。

![](img/600184_1_En_8_Fig1_HTML.jpg)

**图 8-1** 用户 id

我们可以看到这些 id 以十六进制文本字符串的形式显示。严格来说，在 MongoDB 的语境中，`_id` 的类型是 `ObjectId`，但我们无需深入探讨过多细节。

基于此，让我们按如下方式修改 `User` 类：

```
export class User {
    private id = '';
    private username = '';
    private password = '';
    constructor(username: string, password: string) {
        this.username = username;
        this.password = password;
    }
    getUserName() {
        return this.username;
    }
    getPassword() {
        return this.password;
    }
    setId(id: string) {
        this.id = id;
    }
    getId() {
        return this.id;
    }
}
```

现在，在 `login.component.ts` 中，我们在调用 `AuthService` 的 Login 方法时添加一行代码：

```
this.authService.login(this.user).subscribe({
    next: (result: any) => {
        if (result['status'] === 'success') {
            this.user.setId(result['data'][0]._id);
            this.authService.setCurrentUser(this.user);
            this.router.navigate(['/home']);
        } else {
            this.error = '用户名或密码错误';
        }
    },
    error: (e: any) => {
        this.error = e;
        this.loading = false;
    },
    complete: () => console.info('complete')
});
```

相关代码如下：

```
this.user.setId(result['data'][0]._id);
```

接下来，修改 `AuthService` 中的两个方法：

```
setCurrentUser(user: User) {
    const loggedInUser = {
        id: user.getId(),
        username: user.getUserName()
    };
    localStorage.setItem('currentUser', JSON.stringify(loggedInUser));
}
isAuthenticated() {
    const currentUser = JSON.parse(localStorage.getItem('currentUser') as string);
    if (currentUser) {
        return true;
    }
    return false;
}
```

我们使用 `JSON.stringify` 方法将 `loggedInUser` 对象转换为 JSON 文本字符串。相反地，`JSON.parse` 方法则允许将 JSON 文本字符串转换回对象。

## Post 组件

在命令行中，创建一个名为 `post` 的新组件：

```
ng g c components/post
```

该组件将代表我们应用程序中的单个帖子。我们从模板开始。代码将从 `home.component.xhtml` 中提取。修改 `post.component.xhtml` 代码：

```
示例博客文章
2014 年 1 月 1 日，作者：马克
这篇博客文章展示了 Bootstrap 支持并样式化的几种不同类型的内容。支持基本排版、图像和代码。

与纳托克人、佩纳提布斯人和马格尼斯人结盟
离散部分山脉，诞生
里迪库鲁斯·穆斯。阿内安·尤·里奥·夸姆。佩伦特斯克·奥尔纳尔
塞姆·拉辛尼亚·夸姆·维内纳蒂斯·维斯蒂布卢姆。塞德·波苏埃雷
康塞克特图尔·埃斯特·阿特·洛博蒂斯。克拉斯·马蒂斯·康塞克特图尔·普鲁斯
西特·阿梅特·费门图姆。

库拉比图尔·布兰迪特·坦普斯·波特蒂托尔。
NULLAM·奎斯·里苏斯·埃格特·乌尔纳·莫利斯
奥尔纳雷·维尔·尤·里奥。NULLAM·ID·佩因·ID·尼布·乌尔特里西斯
维基库拉·乌特·ID·埃利特。

埃蒂安·卡里斯·塞姆·恩巴拉斯门特·马格纳
莫利斯·尤斯莫德。克拉斯·马蒂斯·康塞克特图尔·普鲁斯·西特·阿梅特·费门图姆。
阿内安·拉辛尼亚·比本杜姆·NULLA·塞德·康塞克特图尔。
标题
维瓦穆斯·萨吉蒂斯·拉库斯·维尔·奥格埃·拉奥雷特·鲁特鲁姆·福西布斯·多洛
奥克托尔。杜伊斯·莫利斯，埃斯特·农·康莫多·卢克图斯，尼西·埃拉特·波特蒂托尔
利古拉，埃格特·拉辛尼亚·哈特·塞姆·内克·埃利特。莫尔比·里奥·里苏斯，波尔塔
AC·康塞克特图尔·AC，维斯蒂布卢姆·AT·埃罗斯。
子标题
与纳托克人、佩纳提布斯人和马格尼斯人离散部分
山脉，诞生里迪库鲁斯·穆斯。
示例代码块
阿内安·拉辛尼亚·比本杜姆·NULLA·塞德·康塞克特图尔。
埃蒂安·卡里斯·塞姆·恩巴拉斯门特·马格纳·莫利斯·尤斯莫德。
福斯·达皮布斯，泰卢斯·AC·库尔苏斯·康莫多，托尔托尔·马里斯
康迪门图姆·尼布，乌特·费门图姆·马萨。
子标题
与纳托克人、佩纳提布斯人和马格尼斯人离散部分
山脉，诞生里迪库鲁斯·穆斯。阿内安·拉辛尼亚·比本杜姆·NULLA·塞德
康塞克特图尔。埃蒂安·卡里斯·塞姆·恩巴拉斯门特·马格纳·莫利斯·尤斯莫德。
福斯·达皮布斯，泰卢斯·AC·库尔苏斯·康莫多，托尔托尔·马里斯
康迪门图姆·尼布，乌特·费门图姆·马萨·贾斯特·西特·阿梅特·里苏斯。

普拉埃森特·康莫多·库尔苏斯·马格纳，维尔·斯凯勒里斯克·尼斯拉
康塞克特图尔·埃特。
多内克·ID·埃利特·农·米·格拉维达·AT·埃格特·梅图斯。
NULLA·维塔埃·埃利特·利贝罗，A·法雷特拉·奥格埃。

多内克·乌拉姆科尔佩尔·NULLA·农·梅图斯·奥克托尔·弗林吉拉。
NULLA·维塔埃·埃利特·利贝罗，TO·法雷特拉·奥格埃。

维斯蒂布卢姆·ID·利古拉·波尔塔·费利斯·尤斯莫德·森佩尔。
与纳托克人、佩纳提布斯人和马格尼斯人离散部分
山脉，诞生里迪库鲁斯·穆斯。
马埃塞纳斯·塞德·迪亚姆·埃格特·里苏斯·瓦里乌斯·布兰迪特·西特·阿梅特
农·马格纳。

克拉斯·马蒂斯·康塞克特图尔·普鲁斯·西特·阿梅特·费门图姆。塞德·波苏埃雷
康塞克特图尔·埃斯特·AT·洛博蒂斯。
```

这是对应的文件：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/01-post.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/01-post.component.xhtml)

现在，在我们的主页组件中，我们可以用组件调用来替换一系列示例帖子：

由于代码量较大，我将提供文件（[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/02-home.component-v1.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/02-home.component-v1.xhtml)）而不是在此处展示代码。我们的主页没有发生根本性变化，只是现在只显示单个帖子。

## 创建帖子集合

现在是时候创建我们的帖子集合了，我们在上一章已经看到了如何操作。

然后，我们将插入一个文档。将以下代码粘贴到弹出窗口中：

```
{
    "title": "示例帖子",
    "text": "这是一段示例文本。杜伊斯·埃特·托尔托尔·康迪门图姆，阿库姆桑·梅图斯·AT，亨德里特·梅图斯。洛雷姆·伊普苏姆·多洛尔·西特·阿梅特，康塞克特图尔·阿迪皮斯辛·埃利特。多内克·迪克图姆·埃罗斯·维塔埃·埃罗斯·武尔普塔特，因·马克西姆斯·塞姆·埃格斯塔斯。马埃塞纳斯·埃格斯塔斯·法雷特拉·格拉维达。维斯蒂布卢姆·内克·莱克图斯·费吉亚特，菲尼布斯·安特·埃格特，康瓦利斯·阿尔库。纳姆·利古拉·埃拉特，费门图姆·AC·托尔托尔·内克，埃菲西努尔·法西利西斯·埃罗斯。NULLA·埃莱门图姆·费利斯·乌特·米·康塞夸特·萨吉蒂斯。克拉斯·维维拉·埃尼姆·米，维尔·康迪门图姆·埃斯特·迪格尼西姆·奎斯。佩伦特斯克·乌特·利贝罗·洛博蒂斯，波尔塔·马里斯·农，布兰迪特·维利特。阿内安·库尔苏斯·布兰迪特·斯凯勒里斯克。多内克·比本杜姆·马萨·乌特·泰卢斯·尤斯莫德，乌特·尤斯莫德·阿尔库·格拉维达。因特格尔·迪格尼西姆·塞姆·哈雷，维尔·苏斯奇比特·塞姆·福西布斯·ID。NULLA·内克·尼布·埃斯特。维斯蒂布卢姆·康瓦利斯·马格纳·维塔埃·普拉塞拉特·埃莱芬德。杜伊斯·拉辛尼亚·龙库斯·埃利特，A·索达莱斯·马里斯·索利西图丁·尤。普罗因·廷奇登特·菲尼布斯·库尔苏斯。",
    "author_id": {
        "$oid": "6345f87e429dc42f97964406"
    }
}
```

最好使用这个文件：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/03-post-insert.txt`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/03-post-insert.txt)

需要注意的是这一行：

```
author_id: ObjectId ('5ce9c7811b5fc391a55cbcfb')
```



`author_id`字段是`ObjectId`类型，因为它将包含对`user`集合中用户的引用。因此，作为参数传递的文本字符串必须对应`user`集合中文档的 ID。

目前，我们只有一个标识为`admin`的用户，对应的 ID 是用户登录后存储在本地存储中的那个（图 8-2）。

![图 8-2 用户 ID](img/600184_1_En_8_Fig2_HTML.jpg)

*一个包含 3 个面板的截图。1. 一个从 200 毫秒到 1200 毫秒的刻度尺。2. 名称面板下的登录复选框。3. 一个包含 4 个选项的面板：标头、预览、响应和时间。4 个选项下方是一行代码，内容为：`access, data, underscore id colon 5ce9c7811b5fc391a55cbcfb`。*

你必须使用那里显示的值。要获取更多数据，重复相同的过程插入另一对记录。

使用 MongoDB Compass，插入后我们可以看到类似图 8-3 所示的内容。

![图 8-3 文档](img/600184_1_En_8_Fig3_HTML.jpg)

*一个 MongoDB Compass 社区的截图，菜单下有 4 个选项：连接、视图、集合和帮助。左侧是筛选选项。右侧是`blog.post`，有 4 个选项：文档、聚合、解释计划、索引。文档下方是`id`、`title`、`text`和`author_id`。*

现在我们将定义一个`Post`模型。创建一个名为`post.js`的文件，代码如下：

```javascript
const mongoose = require('mongoose');
const Schema = mongoose.Schema;
// create a schema
const postSchema = new Schema({
  title: { type: String, required: true },
  text: { type: String, required: true },
  author_id: { type: Schema.Types.ObjectId, ref: 'User' }
}, { collection: 'post' });
const Post = mongoose.model('Post', postSchema);
module.exports = Post;
```

下面这行代码：

```javascript
author_id: { type: Schema.Types.ObjectId, ref: 'User' }
```

决定了“`Post`”模式和“`User`”模式之间存在关系。这使得在进行查询时可以检索相关文档的数据。

我们的下一步是在`index.js`中添加用于获取帖子的端点：

```javascript
app.post('/api/post/getAllPost', (req, res) => {
  mongoose.connect(url, { }, function(err) {
    if (err) throw err;
    Post.find({}, [], { sort: { _id: -1 } }, (err, Doc) => {
      if (err) throw err;
      return res.status(200).json({
        status: 'success',
        data: Doc
      })
    })
  });
});
```

要使其工作，我们需要导入模型。在下面这行之后添加：

```javascript
const Post = require('./models/post');
```

这一行：

```javascript
const User = require('./models/user');
```

到目前为止，完整的`index.js`应该如下所示：

```javascript
const express = require('express');
const bodyParser = require('body-parser');
const app = express();
const mongoose = require('mongoose');
const url = 'mongodb://localhost/blog';
const User = require('./models/user');
const Post = require('./models/post');
mongoose.set ('strictQuery', true);
app.use(bodyParser.json());
app.use(bodyParser.urlencoded({ extended: false }));
app.post('/api/user/login', (req, res) => {
  mongoose.connect(url, { },
    function(err) {
      if (err) throw err;
      User.find({
        username: req.body.username,
        password: req.body.password
      }, function(err, user) {
        if (err) throw err;
        if (user.length === 1) {
          return res.status(200).json({
            status: 'success',
            data: user
          })
        } else {
          return res.status(200).json({
            status: 'fail',
            message: 'Login Failed'
          })
        }
      })
    });
});
app.post('/api/post/getAllPost', (req, res) => {
  mongoose.connect(url, { }, function(err) {
    if (err) throw err;
    Post.find({}, [], { sort: { _id: -1 } }, (err, Doc) => {
      if (err) throw err;
      return res.status(200).json({
        status: 'success',
        data: Doc
      })
    })
  });
});
app.listen(3000, () => console.log('Listening on port 3000'));
```

为了确保一切正常，这里是我们的 `index.js` 文件：  
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/04-index-v1.js`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/04-index-v1.js)

> **重要提示**  
> 请记住，要使新的端点工作，你需要停止服务器并重新启动它。

后端部分到此结束。现在我们可以回到前端，创建一个新的服务来获取帖子。

## 帖子服务（Post Service）

创建一个名为 `post` 的新服务：

```bash
ng g s services/post
```

在 `post.service.ts` 文件中，复制以下内容：

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class PostService {
  constructor( private http: HttpClient ) {}

  getAllPost() {
    return this.http.post('/api/post/getAllPost', {});
  }
}
```

这个服务将由我们的 `home` 组件使用，因为我们将在那里显示帖子。

首先，我们需要导入服务：

```typescript
import { PostService } from '../../services/post.service';
```

然后，定义一个属性来存储从 API 接收到的帖子：

```typescript
posts: any[] = [];
```

接着，我们必须修改构造函数：

```typescript
constructor(
  private authService: AuthService,
  private router: Router,
  private postService: PostService
) {}
```

添加一个方法来获取帖子：

```typescript
getPosts() {
  this.postService.getAllPost().subscribe({
    next: (result: any) => {
      this.posts = result['data'];
      console.log( this.posts );
    }
  });
}
```

最后，我们可以在 `OnInit` 方法中调用 `getPosts` 方法：

```typescript
ngOnInit() {
  this.getPosts();
}
```

## 帖子组件（Post Component）

现在是时候处理我们的帖子组件了。

按如下方式修改 `post.component.ts`：

```typescript
import { Component, OnInit, Input } from '@angular/core';

@Component({
  selector: 'app-post',
  templateUrl: './post.component.xhtml',
  styleUrls: ['./post.component.css']
})
export class PostComponent implements OnInit {
  @Input() post: any = {};
  constructor() {}
  ngOnInit() {
  }
}
```

我们已经见过如何使用 `@Input` 来接收来自父组件的数据。现在，如下修改 `post.component.xhtml` 文件：

```html
<div class="post">
  <h2>{{post.title}}</h2>
  <p>January 1, 2014 by Mark</p>
  <p>{{post.text}}</p>
</div>
```

现在，在 `home.component.xhtml` 中，我们可以重写对组件的调用，如下所示：

```html
<app-post *ngFor="let post of posts" [post]="post"></app-post>
```

这里没有新内容，只是一个用于显示帖子的循环，每个帖子都作为参数传递给子组件。

输出将如图 8-4 所示。

![图 8-4 帖子](img/600184_1_En_8_Fig4_HTML.jpg)

*一个示例帖子的截图，日期为 2014 年 1 月 1 日，作者是 Mark。文本是外语。归档文件从 2013 年 4 月到 2014 年 3 月。*

看起来还不错，但一个问题是我们在显示帖子的完整文本。让我们修复这个问题：

```html
<div class="post">
  <h2>{{post.title}}</h2>
  <p>January 1, 2014 by Mark</p>
  <p>{{(post.text.length> 300) ? (post.text | slice:0:300) + '...' : ( post.text)}}</p>
</div>
```

我们使用了管道`slice`来将显示的文本长度限制为 300 个字符。现在，主页将如图 8-5 所示。

![图 8-5 帖子](img/600184_1_En_8_Fig5_HTML.jpg)

*一个示例帖子的截图，日期为 2014 年 1 月 1 日，作者是 Mark，来自 Firehose。文本是外语。归档文件从 2013 年 4 月到 2014 年 3 月。*

好多了。当然，我们可以使用一个自定义管道，让截断总是在一个完整单词的末尾发生，但现在这样就够了。

我们最后再做一点修饰，添加一个阅读完整帖子的链接：

```html
<div class="post">
  <h2>{{post.title}}</h2>
  <p>January 1, 2014 by Mark</p>
  <p>{{(post.text.length> 300) ? (post.text | slice:0:300) + '...' : ( post.text)}}</p>
  <a [routerLink]="['/post', post._id]">继续阅读...</a>
</div>
```

这样，我们将获得如图 8-6 所示的结果。

![图 8-6 帖子](img/600184_1_En_8_Fig6_HTML.jpg)



这是由`mark`在 2014 年 1 月 1 日发布的示例帖子截图。文本内容为外语。存档时间跨度为 2013 年 4 月至 2014 年 3 月。在“其他链接”列表下，包含`Github`、`Twitter`和`Facebook`。

**图 8-6** 帖子

我们有许多需要改进的地方，但就目前而言，我们已经实现了既定目标。和往常一样，为了确保一切正常运行，我将提供每个组件和服务的要点。

## 后端源代码

**文章模型（位于 `backend/models`）**

- `post.js` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/05-post.js)

**API**

- `index.js` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/06-index-v2.js)

## 前端源代码

**首页组件**

- `home.component.xhtml` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/07-home.component-v2.xhtml)
- `home.component.ts` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/08-home.component.ts)
- `home.component.css` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/09-home.component.css)

**登录组件**

- `login.component.xhtml` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/10-login.component.xhtml)
- `login.component.ts` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/11-login.component.ts)
- `login.component.css` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/12-login.component.css)

**帖子组件**

- `post.component.xhtml` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/13-post.component.xhtml)
- `post.component.ts` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/14-post.component.ts)

**用户模型**

- `user.model.ts` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/15-user.model.ts)

**授权服务**

- `auth.service.ts` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/16-auth.service.ts)

**帖子服务**

- `post.service.ts` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/17-post.service.ts)

**应用模块**

- `app.module.ts` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/18-app.module.ts)

**路由**

- `app.routes.ts` - [GitHub 链接](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-08/19-app.routes.ts)

## 总结

在本章中，我们学习了如何从数据库集合中恢复存储的帖子。通过引入一个新组件，我们修改了首页以展示这些帖子。如果对我们迄今为止开发的应用程序进行分析，会发现它存在一系列问题，相信各位读者已经注意到了其中不少问题。其中一个不容忽视的问题便是安全性：用户密码以纯文本形式保存在`user`集合中。这不仅是一种糟糕的做法，更是不可接受的。在后续章节中，我们将解决这个问题以及其他问题，但眼下我们会继续推进，直到应用程序能够对帖子执行所有 CRUD 操作。



## 9\. 博客应用第 4 部分：筛选文章

在本章中，我们将专注于构建一个面板，已登录的用户将能够通过它管理自己的文章。我们还会进行一些修改以改善界面。

### 仪表盘组件

让我们创建一个名为 `dashboard` 的新组件：

```bash
ng g c components/dashboard
```

让我们将 `dashboard.component.xhtml` 的内容替换为以下内容：

```html
公司名称

退出

仪表盘（当前）

文章

评论

仪表盘

添加文章

本周

我的文章
```

以下是 `dashboard.component.xhtml` 文件的链接：[`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/01-dashboard.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/10-post.service.ts)。

现在，让我们更改 `dashboard.component.ts` 的内容：

```typescript
import { Component, OnInit } from '@angular/core';
import { PostService } from '../../services/post.service';

@Component({
  selector: 'app-dashboard',
  templateUrl: './dashboard.component.xhtml',
  styleUrls: ['./dashboard.component.css']
})

export class DashboardComponent implements OnInit {
  posts: any[] = [];

  constructor( private postService: PostService ) { }

  ngOnInit() {
    this.getPosts();
  }

  getPosts() {
    this.postService.getAllPost().subscribe({
      next: (result: any) => {
        this.posts = result['data'];
        console.log( this.posts );
      }
    });
  }
}
```

接下来，我们需要在 `app.routes.ts` 中添加路由：

```typescript
{ path: 'dashboard', component: DashboardComponent }
```

不要忘记导入语句：

```typescript
import { DashboardComponent } from './components/dashboard/dashboard.component';
```

如果我们现在访问 `http://localhost:4200/dashboard`，应该会看到类似图 9-1 的内容。

![仪表盘](img/600184_1_En_9_Fig1_HTML.jpg)

一个仪表盘窗口显示了一篇示例文章。该文章是用外语写的。

**图 9-1** 仪表盘

即使我们未登录，该路由也是可见的，这是我们必须改变的地方。在之前处理 Auth0 的章节中，我们了解了路由守卫的概念，我们将使用这个资源来保护此路由免受未经授权的访问。

让我们执行以下命令：

```bash
ng g g services/auth
```

如果出现提示，只需保持选中 `CanActivate`。这将在 `services` 目录内创建一个名为 `auth.guard.ts` 的文件。让我们将文件内容替换为以下内容：

```typescript
import { Injectable } from '@angular/core';
import {
  CanActivate,
  ActivatedRouteSnapshot,
  RouterStateSnapshot
} from '@angular/router';
import { Observable } from 'rxjs';
import { AuthService } from './auth.service';

@Injectable({
  providedIn: 'root'
})
export class AuthGuard implements CanActivate {
  constructor( private auth: AuthService ) {}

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

以下是 `auth.guard.ts` 文件的链接：[`github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/02-auth.guard.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/02-auth.guard.ts)。

为了确保无误，以下是守卫中导入的 `AuthService` 的代码：

```typescript
import { Injectable } from '@angular/core';
import { User } from '../models/user.model';
import { HttpClient } from '@angular/common/http';

@Injectable({
  providedIn: 'root'
})
export class AuthService {

  constructor(private http: HttpClient) { }

  login(user: User) {
    return this.http.post('/api/user/login', {
      username : user.getUserName(),
      password : user.getPassword()
    });
  }

  logout() {
    localStorage.removeItem('currentUser');
  }

  setCurrentUser(user: User) {
    const loggedInUser = {
      id: user.getId(),
      username: user.getUserName()
    };
    localStorage.setItem('currentUser', JSON.stringify(loggedInUser));
  }

  isAuthenticated() {
    const currentUser = JSON.parse(localStorage.getItem('currentUser') as string);
    if (currentUser) {
      return true;
    }
    return false;
  }
}
```

请记住，守卫的目的是保护我们应用的路由，以便只有授权人员才能访问它们。想象一下用于管理用户的路由，例如，你不会希望每个人都能更改其他用户的数据。`canActivate` 方法返回 `true` 或 `false` 来表示你是否有权访问某个路由。我们负责指定导致返回 `true` 值并因此授权访问路由的条件。在这种情况下，用户已被识别就足够了。

为了使守卫对我们的路由生效，我们必须按以下方式更改 `app.routes.ts` 中的路由定义：

```typescript
{
  path: 'dashboard',
  component: DashboardComponent,
  canActivate: [AuthGuard]
}
```

当然，我们需要导入我们的 `AuthGuard`：

```typescript
import { AuthGuard } from './services/auth.guard';
```

如果我们现在尝试访问仪表盘路由，将会看到一个空白页面。

如果用户未通过身份验证，与其返回 `false`，我们可以将其重定向到登录页面。让我们来实现这个功能：

```typescript
import { Injectable } from '@angular/core';
import {
  CanActivate,
  ActivatedRouteSnapshot,
  RouterStateSnapshot,
  Router,
  UrlTree
} from '@angular/router';
import { Observable } from 'rxjs';
import { AuthService } from './auth.service';

@Injectable({
  providedIn: 'root'
})
export class AuthGuard implements CanActivate {

  constructor(
    private auth: AuthService,
    private router: Router
  ) {}

  canActivate(
    next: ActivatedRouteSnapshot,
    state: RouterStateSnapshot
  ): Observable<boolean | UrlTree> | Promise<boolean | UrlTree> | boolean | UrlTree {
    if ( this.auth.isAuthenticated() ) {
      return true;
    }
    return this.router.parseUrl('');
  }
}
```

现在，在尝试访问未登录的路由之前，我们会被重定向到登录页面。

### 文章组件

文章已显示在我们的仪表盘上，但我们需要做一些修改。例如，“阅读全文”链接在我们的文章管理页面上没有意义。

在我们的 `Post` 类中，让我们添加以下属性：

```typescript
@Input() read = true;
```

现在让我们像这样修改 `post.component.xhtml` 中的链接：

```html
<a *ngIf="read" [routerLink]="['/post', post.id]">阅读全文...</a>
```

现在让我们像这样修改 `dashboard.component.xhtml` 中的链接：

```html
<app-post [post]="post" [read]="false"></app-post>
```

这样，链接就会在仪表盘中消失（图 9-2）。

![仪表盘文章](img/600184_1_En_9_Fig2_HTML.jpg)

一个仪表盘窗口显示了一篇示例文章。该文章是用外语写的。

**图 9-2** 仪表盘文章

我们现在将进行其他修改，例如在仪表盘的每篇文章中显示编辑和删除按钮。

让我们从安装 Font Awesome 开始。在控制台中执行：

```bash
npm install --save-dev @fortawesome/fontawesome-free
```

然后我们必须将该文件包含在 `angular.json` 文件中：

```json
"styles": [
  "src/styles.css",
  "node_modules/bootstrap/dist/css/bootstrap.min.css",
  "node_modules/@fortawesome/fontawesome-free/css/all.css"
]
```

为了使更改生效，我们必须通过按 `Ctrl+C` 停止 `angular-cli` 服务器，然后重新启动它。

让我们对 `post.component.xhtml` 进行以下更改：

```html
<div class="card mb-3">
  <div class="card-header">
    <h4>{{ post.title }}</h4>
    <small>2014 年 1 月 1 日 由 Mark 发表</small>
  </div>
  <div class="card-body">
    <p>{{ (post.text.length>300)? (post.text | slice:0:300)+'...':(post.text) }}</p>
    <a *ngIf="read" [routerLink]="['/post', post.id]" class="btn btn-primary">阅读全文...</a>
  </div>
</div>
```



现在我们在图 9-3 中可以看到结果。

![](img/600184_1_En_9_Fig3_HTML.jpg)

仪表盘窗口展示了一篇示例帖子。该帖子是用外语撰写的。右侧每篇帖子旁都有编辑和删除图标。

**图 9-3** 编辑和删除图标

然而，如果我们现在前往首页，编辑和删除帖子的按钮会可见。我们将通过使用一个新属性来解决这个问题：

```
@Input() admin = false;
```

现在我们可以按如下方式控制包含这些按钮的 `div` 的可见性：

在 `dashboard.component.xhtml` 中，我们需要修改这一行：

```

改为

```

## 筛选帖子

你肯定已经注意到，我们不加区分地显示了仪表盘中的所有帖子，而应该只显示由登录用户创建的帖子。我们来解决这个问题。

首先，在后端添加一个新端点。在 `index.js` 中，添加：

```
app.post('/api/post/getPostsByAuthor', (req, res) => {
  mongoose.connect(url, { }, function(err) {
    if (err) throw err;
    Post.find(
      { author_id: req.body.author_id },
      [], { sort: { _id: -1 } }, (err, doc) => {
        if (err) throw err;
        return res.status(200).json({
          status: 'success',
          data: doc
        })
      })
  });
});
```

为了让对 `index.js` 所做的更改生效，我们需要停止服务器并使用 `node index.js` 重新启动它。这段代码与 `getAllPost` 方法非常相似。不过重构的事我们稍后再处理。

现在，让我们回到前端，在 `post.service.ts` 中添加以下方法：

```
getPostsByAuthor() {
  const currentUser = JSON.parse(
    localStorage.getItem('currentUser') as string
  );
  return this.http.post('/api/post/getPostsByAuthor',
    { author_id: currentUser.id });
}
```

然后，让我们按如下方式修改 `dashboard.component.ts` 中的 `getPosts` 方法：

```
getPosts() {
  this.postService.getPostsByAuthor().subscribe({
    next: (result: any) => {
      this.posts = result['data'];
      console.log( this.posts );
    }
  });
}
```

我们在前端不会看到任何变化，但这没关系，因为我们还没有注册其他用户。

我们可以使用 MongoDB Compass 快速录入一个新用户（图 9-4 和图 9-5）。

![](img/600184_1_En_9_Fig5_HTML.jpg)

一个插入文档的窗口，包含对象 ID、名称、用户名和密码，右下角点击插入按钮。

**图 9-5** 插入用户

![](img/600184_1_En_9_Fig4_HTML.jpg)

blog.user 接口窗口，选择文档菜单，可点击插入文档。

**图 9-4** 插入文档

现在，我们可以查看帖子集合，并使用克隆功能插入一个新文档，将作者 ID 替换为新用户的 ID（图 9-6 和图 9-7）。

![](img/600184_1_En_9_Fig7_HTML.jpg)

帖子集合窗口，使用克隆功能插入一个新文档，将作者 ID 替换为新用户的 ID。

**图 9-7** 克隆文档

![](img/600184_1_En_9_Fig6_HTML.jpg)

帖子集合窗口，使用克隆功能插入一个新文档。

**图 9-6** 克隆文档

如果我们回到首页，关闭会话，用新用户的数据重新登录，再次进入仪表盘，我们将只能看到一篇帖子。

## 精雕细琢

我们将做一些小改动。首先，我们将仪表盘中的 **Sign Out** 链接替换为显示文本 **Logout** 的链接，用于有效关闭会话。

这是我们之前见过的东西，所以我们会快速完成。首先，替换这一行：

```
Sign out
```

改为：

```
Logout
```

现在屏幕应该如图 9-8 所示。

![](img/600184_1_En_9_Fig8_HTML.jpg)

一个带有注销按钮的空白屏幕窗口。

**图 9-8** 注销按钮

我们需要重写仪表板组件的构造函数：

```
constructor( private postService: PostService,
  private auth: AuthService,
  private router: Router ) { }
```

别忘了导入：

```
import { AuthService } from '../../services/auth.service';
import { Router } from '@angular/router';
```

然后添加注销方法：

```
logout() {
  this.auth.logout();
  this.router.navigate(['']);
}
```

现在我们可以从仪表盘关闭会话了。

下一步，我们将移除 **This week** 按钮。也就是删除以下几行：

```

This week

```

做了这些小改动后，我们的仪表盘更接近完成了。在下一章中，我们将专注于添加帖子所需的功能。但现在，像往常一样，我会提供代码要点，以确保一切正常运行。

## 后端源代码

**index.js**
[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/03-index.js`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/03-index.js)

## 前端源代码

**首页组件**
- `home.component.xhtml`: [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/04-home.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/04-home.component.xhtml)
- `home.component.ts`: [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/05-home.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/05-home.component.ts)

**仪表盘组件**
- `dashboard.component.xhtml`: [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/06-dashboard.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/06-dashboard.component.xhtml)
- `dashboard.component.ts`: [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/07-dashboard.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/07-dashboard.component.ts)

**帖子组件**
- `post.component.xhtml`: [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/08-post.component.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/08-post.component.xhtml)
- `post.component.ts`: [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/09-post.component.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/09-post.component.ts)

**帖子服务**
- `post.service.ts`: [`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/10-post.service.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-09/10-post.service.ts)

## 本章小结

在本章中，我们修改了仪表盘的逻辑，使其只显示已登录用户发布的帖子。我们还做了一些改进界面的改动。我们的应用程序更接近完成了。在下一章中，我们将添加注册帖子的必要功能。

