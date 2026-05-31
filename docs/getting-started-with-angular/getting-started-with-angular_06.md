# 7. 博客应用第 2 部分

在上一章中，我们开始定义应用程序的前端。我们创建了用于执行登录的组件，并定义了将与 API 通信的服务。在本章中，我们将专注于后端，使用 NodeJS、Express 和 MongoDB。我们将构建我们的主页组件，它将成为应用程序的中心屏幕。此外，我们还将建立持久化用户会话的机制。

## NodeJS

NodeJS 是一个面向异步事件的 JavaScript 执行环境。它允许我们构建可扩展的网络应用程序，支持多个并发连接。为此，它使用了独立的执行线程。NodeJS 本身无疑值得一书，但在此我们将学习足够的内容来创建一个简单但健壮的 API。为了进一步简化，我们将使用 Express。

## Express

Express 是一个在 Node 执行环境上运行的框架。它有助于简化应用程序的创建，缩短开发时间。

## MongoDB

我们已在上一章讨论过 MongoDB。在本章中，我们将使用 Mongoose 连接到一个 MongoDB 数据库。

## Mongoose

Mongoose 是一个用 JavaScript 编写的对象文档映射器，它允许我们以简单的方式在 MongoDB 数据库中定义和操作动态对象，并将这些对象映射到文档。这些工具将使我们能够构建一个健壮且高效的 API，作为我们应用程序出色的后端。

## 在服务器上启动项目

我们的项目中有两个文件夹：`frontend` 和 `backend`。`frontend` 文件夹承载着我们的 Angular 项目。

让我们在 `backend` 文件夹中打开控制台并执行以下命令：

```
npm init
```

执行此命令时，系统会询问一系列问题。我们可以简单地通过在每个选项上按 Enter 键来保留默认值。

作为该过程的结果，我们将获得一个名为 `package.json` 的文件，其内容如下：

```json
{
"name": "backend",
"version": "1.0.0",
"description": "",
"main": "index.js",
"scripts": {
"test": "echo \"Error: no test specified\" && exit 1"
},
"author": "",
"license": "ISC"
}
```

在此文件中，我们可以更改任何认为必要的选项。

现在运行以下命令安装 Express 框架：

```
npm install express --save
```

最后，我们将拥有一个新的目录 `node_modules`，其中包含所有框架包（图 7-1）。

![一个博客选项菜单的截图，列出了后端和前端选项。后端选项列出了带有花括号 package-lock dot json 和花括号 package dot json 的 node modules。](img/600184_1_En_7_Fig1_HTML.jpg)

**图 7-1** 安装 Express

在与该目录相同的级别，我们创建一个名为 `index.js` 的文件，内容如下：

```javascript
const express = require('express');
const app = express();
app.get('/api/user/login', (req, res) => {
  res.send('Hello World!')
});
app.listen(3000, () => console.log('Listening on port 3000'));
```

代码很简单。我们定义了一个路径：`/api/user/login`，它将接收一个 GET 请求，并且简单地返回一个文本消息。同时，我们指示请求将在端口 3000 上监听。只要端口未被占用，我们也可以使用其他端口。

现在，在控制台中，始终位于 `backend` 目录内，让我们运行命令：

```
node index.js
```

我们将看到一条消息，指示应用程序正在监听端口 3000（图 7-2）。

![一个 Ming W 64 窗口的截图，包含 3 行。1. victor at desktop dash J D 4 E 79 M MIN G W 64 tilde forward slash desktop forward slash angular forward slash blog forward slash backend。 2. dollar node index dot j s。 3. listing on port 3000。](img/600184_1_En_7_Fig2_HTML.jpg)

**图 7-2** `node index.js`

如果现在在浏览器中访问 `http://localhost:3000/api/user/login`，我们将看到欢迎消息（图 7-3）。

![一个输出页面的截图，上面显示文本：Hello World!](img/600184_1_En_7_Fig3_HTML.jpg)

**图 7-3** Hello World 后端

现在我们需要安装两个新包：

```
npm install body-parser --save
```

这个包允许我们从服务器接收的请求中提取参数。然后运行：

```
npm install mongoose --save
```

正如我们之前提到的，这个包允许我们轻松地与 MongoDB 数据库交互。

## 创建数据库

我们已经安装了这些包，但还没有数据库。首先，我们必须启动 MongoDB 服务器并进行连接。我们可以使用我们在上一章下载并安装的 MongoDB Compass 轻松完成此操作（图 7-4）。

![一个连接到主机信息页面的截图，要求输入主机名称、端口、身份验证和其他详细信息。下方提供了删除和保存收藏以及连接的按钮。](img/600184_1_En_7_Fig4_HTML.jpg)

**图 7-4** 连接到主机

如果我们愿意，可以将此连接保存为我们的收藏之一（图 7-5）。

![一个连接信息页面的截图，要求输入 SSL、SSH 隧道和收藏名称。底部有创建收藏和连接的按钮。](img/600184_1_En_7_Fig5_HTML.jpg)

**图 7-5** 创建收藏

这样，它就可以从左侧菜单轻松访问。连接后，我们将能够访问所有数据库，可以对它们执行操作，甚至创建新的数据库。

让我们创建一个新的数据库（图 7-6）。

![一个数据库菜单的截图，底部有创建数据库的按钮和视图切换按钮。](img/600184_1_En_7_Fig6_HTML.jpg)

**图 7-6** 创建数据库



