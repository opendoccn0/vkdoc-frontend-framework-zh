# 数据库与集合的创建

我们需要定义数据库的名称和一个集合的名称。人们很容易将集合的概念类比为表，但集合是一组文档。集合中的文档可以拥有不同数量的字段（图 7-7）。

![](img/600184_1_En_7_Fig7_HTML.jpg)

一张创建数据库页面的截图，其中包含数据库和集合名称字段。底部有一个创建数据库的按钮。

**图 7-7** 创建数据库

继续操作，输入 `blog` 作为数据库名称，`user` 作为集合名称，然后点击**创建数据库**。

请注意，我们无需为集合指定任何结构类型，事实上我们也无需这样做。我们可以看到新添加的数据库（图 7-8）。

![](img/600184_1_En_7_Fig8_HTML.jpg)

一张包含两个矩形框的截图，分别是 admin 和 blog，并显示了它们的存储大小、集合和索引。

**图 7-8** 新数据库

点击数据库的名称，我们将看到唯一的集合（图 7-9）。

![](img/600184_1_En_7_Fig9_HTML.jpg)

一张 User 集合创建框的截图，带有视图切换选项。下方显示存储大小和文档数量。存储大小为 4.10 kB，文档数量为 0。

**图 7-9** 新集合

点击该集合。然后从 **ADD DATA** 列表中选择 **Insert Document** 选项（图 7-10）。

![](img/600184_1_En_7_Fig10_HTML.jpg)

一张标题为“blog dot user”的页面截图。下方选中了文档选项卡，并提供了过滤选项和添加数据菜单。

**图 7-10** 插入文档

我们将看到一个弹出窗口。将内容替换为以下内容：

```json
{
  "name": "Administrator",
  "username": "Admin",
  "password": "1234"
}
```

然后点击插入。我们可以看到新添加的文档（图 7-11）。

![](img/600184_1_En_7_Fig11_HTML.jpg)

一张页面截图，包含添加数据菜单、视图切换按钮以及下方行中显示的用户信息。下方给出了 id、name、username 和 password。

**图 7-11** 用户已插入

通过这种方式，我们就有了一个可以用来测试登录的用户，但我们仍然需要采取一些步骤来连接前端和后端。

## 前端配置

让我们进入前端目录，然后进入其中的 `src` 目录。让我们添加一个名为 `proxy.json` 的文件，内容如下：

```json
{
  "/api/*": {
    "target": "http://localhost:3000",
    "secure": "false"
  }
}
```

现在，让我们打开 `angular.json` 文件。在其中，我们将找到以下部分：

```json
"serve": {
  "builder": "@angular-devkit/build-angular:dev-server",
  "configurations": {
    "production": {
      "browserTarget": "frontend:build:production"
    },
    "development": {
      "browserTarget": "frontend:build:development"
    }
  },
  "defaultConfiguration": "development"
},
```

将其替换为：

```json
"serve": {
  "builder": "@angular-devkit/build-angular:dev-server",
  "configurations": {
    "production": {
      "browserTarget": "frontend:build:production"
    },
    "development": {
      "browserTarget": "frontend:build:development",
      "proxyConfig": "src/proxy.json"
    }
  },
  "defaultConfiguration": "development"
},
```

我们刚刚添加了一行：

```json
"proxyConfig": "src/proxy.json"
```

这一步是必需的，因为我们正在同一个父目录中托管客户端应用程序和服务器。

如果我们之前已经执行过：

```bash
ng serve -o
```

则必须使用 `Ctrl+C` 停止 Angular 服务器，然后重新启动它。

## 后端模型与路由

让我们再次回到后端文件夹，在那里创建一个名为 `models` 的目录。让我们添加一个名为 `user.js` 的文件，内容如下：

```javascript
const mongoose = require('mongoose');
const Schema = mongoose.Schema;
// 创建一个 schema
const userSchema = new Schema({
  username: { type: String, required: true, unique: true },
  password: { type: String, required: true },
  name: { type: String }
}, { collection: 'user' });
const User = mongoose.model('User', userSchema);
module.exports = User;
```

现在我们按以下方式重写 `index.js` 的内容：

```javascript
const express = require('express');
const bodyParser = require('body-parser');
const app = express();
const mongoose = require('mongoose');
const url = 'mongodb://localhost/blog';
const User = require('./models/user');
mongoose.set('strictQuery', true);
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
app.listen(3000, () => console.log('Listening on port 3000'));
```

我们来分析一下这些更改：

```javascript
const bodyParser = require('body-parser');
const mongoose = require('mongoose');
const url = 'mongodb://localhost/blog';
const User = require('./model/user');
```

我们需要引入 `body-parser` 模块来获取发送到服务器的请求中的参数。然后我们需要引入 `mongoose`，因为我们将使用 MongoDB 数据库。我们还定义了一个常量，它将引用我们数据库的 url，最后我们引入用户模型以与同名的集合进行交互。

我们不会详细分析其余代码，但它所做的是在用户集合中搜索用户名和密码与接收到的匹配的用户。

如果我们之前已使用以下命令启动了服务器：

```bash
node index.js
```

我们需要终止执行并重新启动服务器。

如果现在我们尝试登录，并假设我们输入用户 `Admin` 和密码 `1234`，我们将看到控制台输出（图 7-12）。

![](img/600184_1_En_7_Fig12_HTML.jpg)

一张页面截图，显示文本“Angular is running in the development mode。”下方有一条成功状态消息。

`图 7-12` 登录成功

这是意料之中的，因为在我们的登录组件中，我们只是将从服务器接收到的结果发送到控制台。接下来我们应该做的是将用户重定向到主页，而我们现在还没有主页。

## Home 组件

继续操作，创建一个名为`home`的组件；我们已经做过很多次了。

让我们将`home.component.xhtml`的内容替换为以下内容。内容很多，所以最好使用这个文件：

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-07/01-home.component-v1.xhtml`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-07/01-home.component-v1.xhtml)

```
Subscribe

Large

Search

Sign up

World
US
Technology
Design
Culture
Business
Politics
Opinion
Science
Health
Style
Travel

Title of a longer featured blog post

Multiple lines of text that form the
lede, informing new readers quickly and about what's
most interesting in this post's contents.

Continue reading ...

World
Featured post
Nov 12

This is a larger card with supporting text below
as a natural lead-in to additional content.

Continue reading

Placeholder

Thumbnail

Design
Post title
Nov 11
This is a larger card with
supporting text below as a natural lead-in to additional content.
Continue reading

Placeholder

Thumbnail

From the Firehose

Sample blog post
January 1, 2014 by Mark 
This blog post shows a few different types of
content that is supported and styled with Bootstrap.
Basic typography, images, and code are all supported.
```