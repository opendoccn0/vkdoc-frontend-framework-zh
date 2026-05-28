# 七、MERN 栈：第二部分

在前一章中，您了解了如何构建 React 函数、类、组件和子组件。你被介绍给了 MERN 栈。您了解了反冲以及如何通过创建一个以 React 作为 MERN 栈前端的登录系统来构建一个会员专属区域。我们甚至创建了一个定制的前端 toast 消息组件来显示消息。

在本章中，我们将从上一章停止的地方开始，用 Node.js、Express 和 MongoDB——MERN 栈的其他部分——创建我们的后端。在这一章中，你将看到完整的开发周期，从编写前端代码到完成后端，这样你就有了一个可以工作的应用。这个应用不仅能够包括组件，而且能够登录到一个安全的会员专用区域并与数据库交互的实际功能。它甚至提供了连接到套接字以接收实时消息的基础。

在本章的第二部分，我们将添加一个注册组件，并通过加密和解密用户密码以及更新登录选择器来完成登录周期，这样我们就可以实际注册一个用户并登录到我们的专属会员区。

## 我们将会建造什么

在我们应用的这一点上，如果我们试图实际登录到我们在之前的练习中构建的会员专属区域，我们将会得到一个网络错误，如图 7-1 所示。

![img/503823_1_En_7_Fig1_HTML.jpg](img/503823_1_En_7_Fig1_HTML.jpg)

图 7-1

尝试登录我们的应用

那不是错误。在这一点上，这是正确的行为。我们收到这条消息是因为我们还没有设置后端服务。在本章中，我们将设置我们的后端逻辑，让登录系统工作，并通过添加一个注册组件和后端 API 来完成这个循环。

您可以从这里下载我们将创建的完整后端代码:

```
https://github.com/Apress/react-and-libraries/07/exercise-7-1
```

### 为什么是 Node.js？

Node.js 对你来说应该不陌生。事实上，我们已经安装了 Node.js，并且从第一章开始就一直使用 Node.js 包管理器 NPM。我们一直在安装和使用 NPM 的库。

Note

Node.js 是基于 Google 's V8 JS 引擎的单线程、非阻塞框架。

Node.js 使代码执行速度超快。Node.js 是一种非阻塞、事件驱动的输入/输出方法，允许大量快速并发连接。这是通过 JavaScript 事件循环完成的。

当我说很多时，我们可以创建多少个并发连接？这实际上取决于我们运行的服务器以及我们运行的服务器的内部配置设置。

事实上，Node.js 可以在一个标准的 Ubuntu 服务器上同时运行 1000 个 Node.js 的并发连接，而不会冻结 CPU，甚至可以通过 Posix ( [`https://github.com/ohmu/node-posix`](https://github.com/ohmu/node-posix) )等库来增加。对于中小型应用来说，这通常就足够了，无需设置复杂的服务器栈、负载平衡器等。

事实上，你知道 Node.js 正在被 PayPal、LinkedIn 和 Yahoo 等公司使用吗？

### 为什么要快递？

我们可以使用 Node.js HTTP 模块，从头开始编写我们的 web 服务器，那么为什么我们需要在 Node.js 之上使用 Express 呢？

Express 构建在 Node.js 之上，利用 Node.js HTTP/HTTPS 模块。有许多框架都是基于 Node.js 构建的。Express 是最古老、使用最广泛的 Node.js 框架之一，因为它提供了关注点的分离。Express 被 Myspace、Twitter、Stack 和 Accenture 等公司使用。

Note

Node.js 是一种快速的低级输入/输出机制，内置了 HTTP/HTTPS 模块。Express 是一个 web 应用框架，位于 Node.js 之上。Express 是轻量级的，有助于组织您的服务器端 web 应用。

### 为什么应该使用 MongoDB？

MongoDB 是一个面向文档的 NoSQL 数据库，用于大容量数据存储。MongoDB 提供了集合和文档，而不是使用传统的关系数据库将数据存储在表和行中。文档由键值对组成。这里有一个有趣的事实:据报道，超过 3000 家公司在他们的技术栈中使用 MongoDB，包括优步、Lyft 和送货服务 Hero。

## 构建后端

对于后端服务，我们将使用 Express 通过我创建的名为`rooms.js` ( [`https://github.com/EliEladElrom/roomsjs`](https://github.com/EliEladElrom/roomsjs) )的库与 MongoDB 进行交互。

旨在加速我们的开发工作。`rooms.js`提供了一种发送和接收消息并切换到不同传输器的方式，以创建房间并在用户之间传输数据，从数据库传输数据，甚至从第三方 CDN 传输数据。

在这个过程的最后，我们将能够调用我们将在本地主机上创建的服务文件。

```
http://localhost:8081/validate?email=youremail@gmail.com&password=isDebug
```

在下一章中，我们将把项目中的前端和后端发布到远程 Ubuntu 服务器上，这样我们就可以看到应用正在实时运行。

在本章中，我将这个过程分解为以下编码步骤:

*   数据库模式

*   验证服务 API

*   快速框架

*   MongoDB

您可以从这里下载后端代码的完整代码:

```
https://github.com/Apress/react-and-libraries/07/exercise-7-1
```

### 数据库模式

首先，如果你还记得我们上一章学习反冲的时候，我们的第一步是建立一个模型，然后是原子。我们的后端项目的第一步是相似的:在后端建立数据模型。继续创建一个`database.js`文件，我们将使用它来为我们的用户设置数据库模式。当我们稍后需要与 MongoDB 数据库进行交互时，这个模式将会派上用场。我们的用户对象有一个类型为`String`的电子邮件和密码。我们的数据库将包括其他变量，这些变量在我们想要注册用户时会很方便，比如加密哈希和 salt(本章后面会详细介绍加密)、用户上次登录的时间、注册日期、登录令牌、电话号码、用户名以及用户尝试登录但失败的次数。看一看:

```jsx
// models/database.js
let usersSchema = {
    username: 'String',
    email: 'String',
    passwordHash: 'String',
    passwordSalt: 'String',
    lastLoginDate: 'String',
    attempt: 'Number',
    signDate: 'String',
    emailEachLogin: 'Boolean',
    loginToken: 'String',
    phone: 'String'
};

if (typeof exports != 'undefined' ) {
    exports.usersSchema = usersSchema;
}
```

### 验证服务 API

接下来，我们需要创建一个服务 API 来验证我们的用户。它需要输入用户数据，并输出成功或失败的身份验证响应。我在这里没有展示注册服务 API 来设置用户注册，但是为了安全起见，登录系统通常需要包括加密和解密。部分代码已经实现，在本章的第二部分会派上用场。

此时，我允许用户通过内置的密码`isDebug`绕过所有的加密和解密逻辑。我还建立了一个机制来检查用户尝试登录系统的次数，这样我们就可以阻止用户，以防黑客在我们的登录系统上启动攻击机器人来试图破解用户密码。安全应该永远是你的第一要务。

为了开始使用我们的服务 API，我们将创建一个服务文件，并将其命名为`validate.js`。看一下代码:

```jsx
// src/services/validate.js
'use strict';
```

在文件的顶部，使用`use strict`来指示代码应该在严格模式下执行是一个很好的做法，这意味着我们不能，例如，使用未声明的变量。

接下来，我们将使用在上一步中为用户创建的数据库模式，并定义我们将使用的库和变量。

```jsx
let usersSchema = require("../models/database").usersSchema,
logger = require('../utils/log.js').logger,
moment = require("moment"),
CryptoJS = require('crypto-js'),
async = require('async'),
connector,
users,
isUserExists = false,
params,
user;
```

我们的主函数`validate`将从我们的服务器文件中获取数据，并连接到我们设置的数据库。

## validate 函数概述

```jsx
function validate(data, dbconnectorCallBackToRooms) {

    connector = this.getConnector();
    params = data.query || data.params;
    params.member_id = -1;
```

我们将使用异步系列逻辑。Node.js 是基于事件的循环，我们无法停止 node . js；然而，在某些情况下，我们需要构建基于异步调用的逻辑，有时每个操作都依赖于之前的一个或多个操作。

这可以通过使用 `async.series` 库（[`https://github.com/hughsk/async-series`](https://github.com/hughsk/async-series)）来完成。该库允许一个或多个操作一个接一个地执行。

在我们的例子中，我们只做了一个 `checkUserInfo` 操作，但是在未来的迭代中，我们可能会扩展这个操作并包含其他操作，比如向用户发送一封电子邮件，告诉他们已经登录到我们的系统或者其他需要的逻辑。

```jsx
    let operations = ;
    operations.push(checkUserInfo);

    async.series(operations, function (err, results) {

        let retData = {
            "exist_member_id": params.member_id,
            "isUserExists": isUserExists,
            "user": user
        };

        users = null;
        user = null;
        isUserExists = false;
        params = null;
```

一旦异步操作的结果传入，我们就可以将它们传递回输出端进行显示。

```jsx
        if (err) {
            dbconnectorCallBackToRooms(data, {status: 'error', error_message: JSON.stringify(err), params: []});
        } else {
            dbconnectorCallBackToRooms(data, {status: 'success', params: retData});
        }
    });
}
```

## checkUserInfo 操作

对于 `checkUserInfo` 操作，我们需要根据 MongoDB 数据库验证用户。

```jsx
function checkUserInfo(callback) {

    logger.info('validate.js :: checkUserInfo');

    if (connector.isModelExists('users')) {
        users = connector.getModel('users');
    } else {
        let schema = connector.setSchema(usersSchema);
        users = connector.setModel('users', schema);
    }

    let findObject = {
        email: (params.email).toLowerCase()
    };
```

使用 `Mongoose` 库对 MongoDB 文档进行排序，搜索任何包含我们定义的对象的文档。在我们的例子中，这是用户的电子邮件地址。

```jsx
    users.find(findObject)
        .then((doc) => {
            if (doc.length > 0) {
                user = doc[0]._doc;
                params.member_id = (user._id).toString();
```

一旦我们有了结果，我们就可以使用 `Hash` 和 `Salt` 来解密用户信息。

```jsx
                let passwordParam = (params.password).toString(),
                    password = user.passwordHash,
                    salt = user.passwordSalt,
                    attempt = user.attempt,
                    lastLoginDate = user.lastLoginDate;

                let databaseTime = moment(lastLoginDate),
                    now = moment().format(),
                    diff = moment(now).diff(databaseTime, 'minutes');
```

如果有三次尝试失败，我们会将用户锁定 60 秒。

```jsx
                // don't even attempt to login - 3 attempts
                if (diff < 60 && attempt >= 3) {
                    callback('three_attempts_wait_one_hour', null);
                } else {
                    let decryptedDatabasePassword = (CryptoJS.AES.decrypt(password, salt)).toString(CryptoJS.enc.Utf8),
                        decryptedURLParam = (CryptoJS.AES.decrypt(passwordParam, "SomeWordPhrase")).toString(CryptoJS.enc.Utf8),
                        loginSuccess = (decryptedDatabasePassword === decryptedURLParam && decryptedDatabasePassword !== ''),
                        new_attempt_count = (loginSuccess) ? 0 : attempt + 1;
```

现在，我在这里重写了整个加密和解密逻辑，所以我们可以使用密码 `isDebug,` 来测试服务，但是稍后我将扩展我们如何加密和解密。这是标准协议。我把它分成两步的原因是，首先我们只想看到我们的系统工作。然后我们实现安全性，这是确保我们的代码正常工作的良好实践。

# 验证服务API与快速框架设置

```jsx
if (params.password === 'isDebug') {
    loginSuccess = true;
}

users.updateOne({"email": params.email}, {
    $set: {
        attempt: new_attempt_count,
        lastLoginDate: now
    }
}).then((doc) => {
    if (loginSuccess) {
        isUserExists = true;
        callback(null, null);
    } else {
        isUserExists = false;
        callback('No login success', null);
    }
}).catch((err) => {
    logger.info(err);
    callback(err.message, null);
});
} else {
    callback('no user found', null);
}
})
.catch((err) => {
    logger.info(err);
    callback(err.message, null);
});
}

module.exports.validate = validate;
```

## 快速框架

既然我们已经准备好了验证服务 API，我们希望能够访问逻辑、发送数据并显示结果。

为此，我们将使用 Express，借助于我自己的库`roomsjs` ( [`https://github.com/EliEladElrom/roomsjs`](https://github.com/EliEladElrom/roomsjs) )。该库通过 SSL 或 HTTP 简化了服务的创建，并且该库可以连接到任何数据库(包括 MongoDB)。我们将设置 MongoDB 使用默认设置，但是我们可以很容易地将数据库更改为使用 MySQL 或任何其他数据源。

在 Node.js 中，我们可以使用一个`server.js`文件来设置我们的数据库和服务库，从而利用 Express 服务器。我们首先导入我们需要的库。

```jsx
// server.js
let os = require('os'),
    rooms = require('roomsjs'),
    roomdb = require('rooms.db'),
    bodyParser = require('body-parser'),
    port = (process.env.PORT || 8081),
    logger = require('./utils/log.js').logger,
    log = require('./utils/log.js'),
    isLocalHost = log.isLocalHost();
```

接下来，我们创建 Express 服务器。

```jsx
let express = require('express'),
    app = express().use(express.static(__dirname + '/public'));
```

我们需要允许跨域的逻辑。

```jsx
// will overcome the No Access-Control-Allow-Origin header error
let allowCrossDomain = function(req, res, next) {
    res.header("Access-Control-Allow-Origin", "*");
    res.header("Access-Control-Allow-Headers", "Origin, X-Requested-With, Content-Type, Accept");
    next();
};
app.use(allowCrossDomain);
Parse any ‘url’ encoded ‘params’;
app.use(bodyParser.urlencoded({ extended: false }));
app.use(bodyParser.json());
```

现在，我们只需要 HTTP 模块，因为我们将在本地机器上运行这个逻辑，但是在下一章，当我们发布到产品时，我们将为 HTTPS 添加逻辑。

```jsx
// create server
let server = require('http').createServer(app).listen(port, function () {
    logger.info('Listening on http://' + os.hostname() + ':' + port);
});
```

`roomdb` ( [`https://github.com/EliEladElrom/roomsdb`](https://github.com/EliEladElrom/roomsdb) )是`roomjs`的伴库。它设置一个到任何数据库的连接器，并遍历我们设置的任何服务文件。

```jsx
// services
roomdb.setServices('services/', app, 'get');

logger.info('hostname: ' + os.hostname());
let roomsSettingsJSON;

logger.info('*** Listening *** :: ' + os.hostname() + ', localhost: ' + isLocalHost);
roomsSettingsJSON = (isLocalHost) ? require('./roomsdb-local.json') : require('./roomsdb.json');

roomdb.connectToDatabase('mongodb', 'mongodb://' + roomsSettingsJSON.environment.host + '/YourSite', { useNewUrlParser: true, useUnifiedTopology: true });
```

该库使用套接字设置了一个传送器。在这一点上，我们不需要套接字，HTTP 在我们的逻辑中已经足够了，但是有它也很好。如果我们想创建一个需要实时消息的应用，例如聊天应用，可以使用套接字。

```jsx
// set rooms
rooms = new rooms({
    isdebug : true,
    transporter : {
        type: 'engine.io',
        server : server
    },
    roomdb : roomdb
});
```

这超出了本章的范围，但是我想让你知道什么是可能的。

最后，我们希望捕捉任何`uncaughtException`并显示它们，这样我们就可以解决代码中的任何问题。

```jsx
process.on('uncaughtException', function (err) {
    logger.error('uncaughtException: ' + err);
});
```

## 本地MongoDB

难题的最后一部分是在我们的本地机器上设置 MongoDB。在下一章中，我们将在远程服务器上创建我们的 MongoDB 并发布我们的代码，但是现在我们首先需要一个工作的本地版本。

我们可以在 Mac 上使用以下命令创建一个本地 MongoDB。首先，我们可以用自制软件安装 MongoDB。

> **Note**
> 家酿是开源软件包管理，以简化 macOS 和 Linux 上的软件安装。`brew`是家酿的核心命令。

先用 Ruby 安装 Brew，然后更新。

# 安装与配置 MongoDB

接下来，使用`brew`命令安装 MongoDB，并设置我们正在存储的 MongoDB 数据的位置和权限。

```bash
$ brew install mongodb
$ sudo mkdir /data
$ sudo mkdir /data/db
$ sudo chown -R `id -un` /data/db
$ cd /Locally run mongodb
```

就这样。我们已经安装了 MongoDB，可以随时使用了。

现在，我们可以运行`mongod`和`mongo`；见图 7-2 和图 7-3。

![img/503823_1_En_7_Fig2_HTML.jpg](img/503823_1_En_7_Fig2_HTML.jpg)

图 7-2 运行在 Mac 终端的`mongod`进程

```bash
$ mongod
```

```bash
$ mongo
```

![img/503823_1_En_7_Fig3_HTML.jpg](img/503823_1_En_7_Fig3_HTML.jpg)

图 7-3 `mongo` shell 命令

为什么是两个命令？这些命令是什么意思？

`mongod`将启动 MongoDB 进程，并在后台运行它。`mongo`会给我们一个命令行 shell，它连接到我们正在运行的`mongod`进程。在`mongo` shell 中，我们可以执行命令。

这取决于您安装的 MongoDB 版本。一些 MongoDB 版本在后台作为服务运行，终端不需要保持打开。

> **Note**
> `mongod`（“Mongo 守护进程”）是 MongoDB 的守护进程。`mongod`处理 MongoDB 数据请求，管理数据访问，并运行管理操作。`mongo`是连接`mongod`的命令行 shell。

现在，在`mongo` shell 终端窗口中，我们需要创建我们的数据库名称。

```bash
$ use YourDatabaseName
```

然后我们插入我们的用户。

```javascript
db.users.insert({"username": "user", "email":"youremail@gmail.com",  password:"123456", passwordHash: "someHash", passwordSalt: "someSalt", attempt: 0, lastLoginDate: "2020-01-15T12:10:00+00:00", "signDate":"2020-01-15T11:50:12+00:00" })
```

您可以使用以下命令来确认这一点：

```javascript
db.users.find();
```

该命令将返回我们插入的用户。虽然您可以在`mongo` shell 中键入所有命令，但是有许多图形用户界面（GUI）可以帮助管理 MongoDB 数据库。我推荐的两个可以提供帮助的好 GUI 是 Compass ([`https://www.mongodb.com/try/download/compass`](https://www.mongodb.com/try/download/compass)) 和 nosqlbooster ([`https://nosqlbooster.com/downloads`](https://nosqlbooster.com/downloads))。

这些工具可以帮助备份、导出、导入和运行命令。参见 MongoDB 团队提供的 MongoDB Compass 下载页面，如图 7-4。

![img/503823_1_En_7_Fig4_HTML.jpg](img/503823_1_En_7_Fig4_HTML.jpg)

图 7-4 MongoDB Compass GUI 下载页面

有许多工具，付费的和免费的，所以请随意做你自己的研究（DYOR）。每个工具根据订阅提供不同的功能集，并支持不同的平台。我不是在推荐任何工具，你也不必使用任何 GUI。`mongo`命令行 shell 可以满足您的所有需求。

要连接和设置这些 GUI 工具，过程是相同的：我们在本地或远程机器上连接到 MongoDB。由于我们没有更改默认的 MongoDB，所以 MongoDB 的端口应该是`27017`。

```text
GUI Client > local localhost:27017 > connect
```

许多 GUI 也支持在 URI 中粘贴。没有适当安全性的本地主机的 URI 将如下所示：

```text
uri:mongob://localhost:27017
```

> **Note**
> `URI`值表示创建 Mongo 实例的统一资源标识符（URI）。URI 描述了主机和选项。

现在我们已经设置了 MongoDB 数据库，创建了服务 API，并且有了利用 Express 的 Node.js 服务器文件，我们已经准备好运行后端服务了。在一个单独的窗口中，调用：

```bash
$ node server.js
```

如果一切顺利，您将在终端中得到以下输出：

```text
{"message":"Listening on http://Computer-name-or-ip:8081","level":"info"} type: master, masterPeerId: 548e09f70356a1237594fbe489e33684, channel: roomsjs, port: 56622
```

这意味着服务文件遍历我们的服务文件，并为我们建立一个套接字，以备将来需要。现在，如果您使用以下代码测试服务：

`http://localhost:8081/validate?email=youremail@gmail.com&password=isDebug`

您将在浏览器中获得以下结果：

```json
{"status":"success","params":{"exist_member_id":"5f58278c81cb4a742188d3cb","isUserExists":true,"user":{"_id":"5f58278c81cb4a742188d3cb","user": "user", "email":"YouEmail@gmail.com","password":"123456","passwordHash":"someHash","passwordSalt":"someSalt","attempt":0,"lastLoginDate":"2020-01-15T12:10:00+00:00","signDate":"2020-01-15T11:50:12+00:00"}}}
```

接下来，如果您检查您的前端代码，使用`isDebug`密码和您设置的电子邮件地址，您可以再次运行您的应用（`$yarn start`）。你会发现我们可以成功登录我们的安全会员区。图 7-5 显示了会员安全区域，现在只有我们在上一章创建的注销按钮。

![img/503823_1_En_7_Fig5_HTML.jpg](img/503823_1_En_7_Fig5_HTML.jpg)

图 7-5 用户成功登录后保护会员区

现在让我们打开浏览器开发人员控制台。例如，在 Chrome DevTools 中，从顶部菜单选择查看➤开发者➤开发者工具。

我们可以看到我们的应用在我们的本地存储中创建了`accessToken`，使用我们设置的值，如图 7-6 所示。我们的应用使用这些值来确定用户是否可以访问安全区域。

![img/503823_1_En_7_Fig6_HTML.jpg](img/503823_1_En_7_Fig6_HTML.jpg)

图 7-6 Chrome 开发者工具本地存储值

## 设置 MongoDB 身份验证

我们已经在本地机器上设置了 MongoDB，所以下一步是创建 MongoDB 身份验证。没有身份验证，任何未经授权的用户都可以连接到您的数据库，为所欲为。

要进行设置，在终端中，以管理员身份连接到 Mongo shell 终端（确保`mongod`正在运行）。一旦我们连接到数据库，我们就可以创建将要使用的用户，并设置读和写的角色。以下是命令：

```bash
$ mongo admin
$ use MyDatabase
switched to db MyDatabase

$ db.createUser({ user: "myuser", pwd: "YOUR_PASSWORD", roles: ["readWrite"] })
Successfully added user: { "user" : "myuser", "roles" : [ "readWrite" ] }
```

对于健全性检查，我们可以运行`getUsers`命令来确保我们的用户被正确添加。

```markdown
## 完全登录注册系统

到目前为止，我们已经完成了登录组件从前端到后端的一个完整周期，但是我们仍然没有完成代码。我们的代码没有读写我们的 MongoDB。

原因是在现实生活中，我们需要对用户的密码进行加密和解密，而不是仅仅传入烤入的数据。为此，我们需要添加一些注册逻辑，它可以获取用户的密码字符串，加密该字符串，然后将其存储在我们的数据库中。当用户想要登录时，我们希望解密用户的密码，并将其与用户在登录输入框中提供的密码进行匹配。所有这些都是安全登录注册系统的常规安全协议。

在本章的这一部分，我们将这样做。我们将创建一个加密用户密码的注册组件和一个将数据写入 MongoDB 的服务 API。最后，我们将重构反冲登录选择器，在发送密码之前对其进行加密，这样我们就可以测试读取用户的密码并比较结果。

您可以从这里下载我们将要编写的完整前端代码：

[`https://github.com/Apress/react-and-libraries/07/exercise-7-2`](https://github.com/Apress/react-and-libraries/07/exercise-7-2)

我们开始吧。

### 注册模型

我们可以从模型对象开始，采用与登录组件相同的方式。用我们想要捕获的寄存器信息创建一个`registerObject.ts`。

在我们的例子中，我们的表单将捕获用户名、电子邮件和密码，并确保在重复输入密码的情况下正确插入密码。这可以扩展到您想要捕捉的任何其他信息。我们还将设置`initRegister`方法来设置我们的默认值。

```jsx
export interface registerObject {
  username: string
  email: string
  password: string
  repeat_password: string
}

export const initRegister = (): registerObject => ({
  username: '',
  email: '',
  password: '',
  repeat_password: '',
})
```

记住还要将寄存器模型添加到`src/model/index.ts`文件中，以便于访问。

```jsx
// src/model/index.ts
export * from './registerObject'
```

### 注册原子

接下来是设置我们的反冲原子。创建一个新文件，并将其命名为`registerAtoms.ts`。该文件将使用`initRegister`来设置默认值。

```jsx
// src/recoil/atoms/regsiterAtoms.ts
import { atom } from 'recoil'
import { initRegister } from '../../model'

export const registerState = atom({
  key: 'RegisterState',
  default: initRegister(),
})
```

现在我们已经准备好了 atom，我们可以继续创建我们的寄存器选择器。

### 寄存器选择器

为了加密和解密用户的密码，我们将使用一个名为`crypto-js` ( [`https://github.com/brix/crypto-js`](https://github.com/brix/crypto-js) )的库。这是一个包含加密标准的 JavaScript 库。

我们将需要安装的库和类型。

```jsx
$ yarn add crypto-js @types/crypto-js
```

我们的`registerSelectors.ts`将类似于我们的登录选择器。

```jsx
$ db.getUsers()

[
     {
          "_id" : "MyDatabase.myuser",
          "user" : "myuser",
          "db" : "MyDatabase",
          "roles" : [
               {

                    "role" : "readWrite",
                    "db" : "MyDatabase"
               }
          ],
          "mechanisms" : [
               "SCRAM-SHA-1",
               "SCRAM-SHA-256"
          ]
     }
]
```

接下来，断开与 Mongo shell 的连接(`Cmd+C`)。

我们的用户有一个安全密码。接下来，我们可以在 Mongod 配置文件中启用身份验证。启用安全性，如果还没有启用的话。

```jsx
$ vim /usr/local/etc/mongod.conf
security: authorization: enabled
```

太好了。现在用用户名和密码连接到 MongoDB。

```jsx
$ mongo MyDatabase -u myuser -p YOUR_PASSWORD
```

太棒了。现在我们的数据库有密码保护。在 Mongo shell 或 GUI 中，如果你试图在没有凭证的情况下连接，你会得到一个错误，如图 7-7 所示。

![img/503823_1_En_7_Fig7_HTML.jpg](img/503823_1_En_7_Fig7_HTML.jpg)

图 7-7

MongoDB Compass 上的验证错误

为了解决这个认证错误，我们需要使用我们的凭证进行连接，如图 7-8 所示。

![img/503823_1_En_7_Fig8_HTML.jpg](img/503823_1_En_7_Fig8_HTML.jpg)

图 7-8

在 MongoDB Compass 中设置身份验证

最后一部分是设置我们的代码使用身份验证进行连接。如果你看一下`server.js`的代码级别，我们正在连接`roomdb`，它使用 Mongoose 库( [`https://github.com/Automattic/mongoose`](https://github.com/Automattic/mongoose) )进行连接。

```jsx
roomdb.connectToDatabase('mongodb', 'mongodb://' + roomsSettingsJSON.environment.host + '/YourSite', { useNewUrlParser: true, useUnifiedTopology: true });
```

代码被设置为使用本地机器上的本地文件(`roomsdb-local.json`)和远程机器上的`roomsdb.json`(我们将在下一章中设置)。

如果我们在我们的`roomsdb-local.json`文件中设置新的认证信息，我们会得到:

```jsx
{
  "name": "db-config",
  "version": "1.0",
  "environment": {
    "host":"localhost",
    "user":"myuser",
    "password":"YOUR_PASSWORD",
    "dsn": "YourSite"
  }
}
```

我们现在可以按照以下语法重构连接:

```jsx
mongoose.connect('mongodb://username:password@host:port/database')
```

看一看:

```jsx
let db_host = 'mongodb://' + roomsSettingsJSON.environment.user + ':' + roomsSettingsJSON.environment.password + '@' + roomsSettingsJSON.environment.host + '/' + roomsSettingsJSON.environment.dsn;

roomdb.connectToDatabase('mongodb', db_host, { useNewUrlParser: true, useUnifiedTopology: true });
```

来吧，试一试:

```jsx
$ node server.js
```

这个设计为我们的生产做好了准备，因为我们有两个用于开发和生产的文件(`roomsdb-local.json`和`roomsdb.json`)，它们保存数据库信息和基于代码运行位置的代码切换。
```

# 注册选择器实现

```jsx
// src/recoil/selectors/registerSelectors.ts

import { selector } from 'recoil'
import axios from 'axios'
import { registerState } from '../atoms/registerAtoms'
import * as CryptoJS from 'crypto-js'

export const registerUserSelector = selector({
  key: 'RegisterUserSelector',
  get: async ({ get }) => {
    const payload = get(registerState)
    if (
      payload.email === '' ||
      payload.password === '' ||
      payload.repeat_password === '' ||
      payload.username === '' ||
      payload.repeat_password !== payload.password
    ) {
      // eslint-disable-next-line no-console
      console.log(
        'registerSelectors.ts :: registerUserSelector :: ERROR incomplete form :: ' +
          JSON.stringify(payload)
      )
      return 'Error: Please complete form'
    }
    try {
      // console.log('registerSelectors.ts :: registerUserSelector :: start encrypt')
```

但是我们会添加加密。为了加密，我们可以创建一个我们可以决定的秘密密码短语，然后使用`CryptoJS.AES.encrypt`方法来加密我们的密码。看一看:

```jsx
      const secretPassphrase = 'mySecretPassphrase'
      const passwordEncrypt = CryptoJS.AES.encrypt(payload.password, secretPassphrase)
      const passwordEncryptEncodeURI = encodeURIComponent(passwordEncrypt.toString())
      // console.log('passwordEncryptEncodeURI: ' + passwordEncryptEncodeURI)
```

此外，我们可以为发布产品代码做准备，这将在下一章中进行。CRA 接受添加环境变量( [`https://create-react-app.dev/docs/adding-custom-environment-variables/`](https://create-react-app.dev/docs/adding-custom-environment-variables/) )。事实上，`process.env.NODE_ENV`已经和`development`或`production`一起被植入我们的应用中。我们可以用它来设置我们的服务 API URL，我们可以在我们的代码中设置它。

```jsx
      const host = process.env.NODE_ENV === 'development' ? 'http://localhost:8081' : ''
      // console.log(
        `userSelectors.ts :: submitUserLoginSelector :: process.env.NODE_ENV: ${process.env.NODE_ENV}`
      )
      const urlWithString =
        host +
        '/register?name=' +
        payload.username.toLowerCase() +
        '&email=' +
        payload.email.toLowerCase() +
        '&password=' +
        passwordEncryptEncodeURI
      // eslint-disable-next-line no-console
      console.log('registerSelectors.ts :: registerUserSelector :: url: ' + urlWithString)
      const res = await axios({
        url: urlWithString,
        method: 'get',
      })
      // const status = `${res.data.status}`
      // console.log(`userSelectors.ts :: registerUserSelector :: results: ${JSON.stringify(status)}`)
      return res?.data?.status
    } catch (err) {
      // console.warn(err)
      return `Error: ${err}`
    }
  },
})
```

我们的寄存器选择器已经完成，可以使用了。然而，在我们继续构建我们的视图表示层之前，为了安全起见，我们还可以调整登录选择器来发送密码的加密字符串。让我们来看看。

### 重构登录

在这一节中，我们将重构我们的登录，这样它将调整我们的`userSelectors.ts`逻辑，以便发送我们用户密码的加密版本。

通过传递用户名和密码，我们得到了:

```jsx
const urlWithString = `http://localhost:8081/validate?email=${payload.email}&password=${payload.password}`
```

要在`crypto-js`库(`yarn add crypto-js`)的帮助下加密用户名和密码，请使用:

```jsx
// src/recoil/selectors/userSelectors.ts

import * as CryptoJS from 'crypto-js'

const secretPassphrase = 'mySecretPassphrase'
const passwordEncrypt = CryptoJS.AES.encrypt(payload.password, secretPassphrase)
const passwordEncryptEncodeURI = encodeURIComponent(passwordEncrypt.toString())
// console.log('passwordEncryptEncodeURI: ' + passwordEncryptEncodeURI)
const urlWithString = `${host}/validate?email=${payload.email}&password=${passwordEncryptEncodeURI}`
```

太好了！现在，我们的登录和注册选择器已经准备好将用户的加密密码传递给我们的服务 API。

在下一章中，我们将把我们的应用发布到产品中，并设置在 SSL 服务器上，这样数据不仅被加密，还能防止黑客窃取我们的用户信息。正如您所记得的，我们还放置了一些逻辑来检查用户尝试登录的次数，以获得额外的安全性。

### 注册视图层

对于注册视图层，我们将使用与登录视图层相同的方法。我们将创建以下内容:

*   `RegisterForm.tsx`和`RegisterForm.styles.ts`
*   `RegisterPage.tsx`，包括子组件`RegisterPageInner`、`SubmitUserFormComponent`和`onFailRegister`

看看寄存器组件的层次结构，如图 7-9 所示。

![img/503823_1_En_7_Fig9_HTML.jpg](img/503823_1_En_7_Fig9_HTML.jpg)

图 7-9

注册视图层组件层次线框

## 在`RegisterForm.tsx`中，我们的`RegisterPage`将包装`RegisterPageInner`纯子组件，以便 React 挂钩工作。一旦用户提交了 `atom`，表单就会被更新，并且这些变化会反映在`SubmitUserFormComponent`中，就像我们对 login 组件所做的那样。`onSuccessRegister`和`onFailRegister`方法处理成功和失败的登录尝试。这与我们在前一章中用于`Login`视图层的过程相同。参见图 7-10 ，该图显示了该流程的活动流程图。

![img/503823_1_En_7_Fig10_HTML.jpg](img/503823_1_En_7_Fig10_HTML.jpg)

图 7-10

注册活动流程图

## 登记表

我们的注册表单是保存注册表单元素的子组件。我们将从显示导入的库开始。

```jsx
// src/components/Register/RegisterForm.tsx
import * as React from 'react'
import TextField from '@material-ui/core/TextField'
import Button from '@material-ui/core/Button'
import { withStyles, WithStyles } from '@material-ui/core/styles'
import CircularProgress from '@material-ui/core/CircularProgress'
import styles from './RegisterForm.styles'
import { registerObject } from '../../model/registerObject'
```

`RegisterFormInner`是我们包装的 React 函数组件，我们将使用它来传递样式和`props`。

```jsx
const RegisterFormInner: React.FunctionComponent<IRegisterFormProps> = (
  props: IRegisterFormProps
) => {
  const onTextFieldChangeHandler = (fieldId: any) => (e: any) => {
    props.onUpdateRegisterField(fieldId, e.target.value)
  }
```

为了简单起见，代码采用了与我们在前一章中创建的`Login`表单组件相同的方法。我们将对`onUpdateRegisterField`和`onRegister`方法的更改传递给父组件。

```jsx
  return (
    <div className={props.classes.container}>
      <TextField
        label="username"
        margin="normal"
        value={props.registerInfo.username}
        onChange={onTextFieldChangeHandler('username')}
      />
      <TextField
        label="email address"
        margin="normal"
        value={props.registerInfo.email}
        onChange={onTextFieldChangeHandler('email')}
      />
      <TextField
        label="password"
        type="password"
        margin="normal"
        value={props.registerInfo.password}
        onChange={onTextFieldChangeHandler('password')}
      />
      <TextField
        label="repeat password"
        type="password"
        margin="normal"
        value={props.registerInfo.repeat_password}
        onChange={onTextFieldChangeHandler('repeat_password')}
      />
      <Button
        variant="contained"
        color="primary"
        disabled={props.loading}
        onClick={props.onRegister}
      >
        Register
        {props.loading && <CircularProgress size={30} color="secondary" />}
      </Button>
    </div>
  )
}
```

我们的接口可以绑定到我们的`registerObject`来设置默认值。

```jsx
interface IRegisterFormProps extends WithStyles<typeof styles> {
  onRegister: () => void
  onUpdateRegisterField: (name: string, value: any) => void
  registerInfo: registerObject
  loading: boolean
}
```

最后，我们的`Form`子组件绑定了样式对象。

```jsx
export const RegisterForm = withStyles(styles)(RegisterFormInner)
```

## 注册表单样式

在我们的`RegisterForm.styles.ts`文件中，我们设置了容器样式，以 flex 列样式对齐我们的容器。

```jsx
// src/components/Register/RegisterForm.styles.ts
import { createStyles, Theme } from '@material-ui/core/styles'

export default (theme: Theme) =>
  createStyles({
    container: {
      display: 'flex',
      flexDirection: 'column',
      justifyContent: 'center',
    },
  })
```

现在我们已经有了带有样式集的`Form`子组件，我们可以创建我们的父组件，也就是注册页面。

## 注册页面

我们还没有创建`RegisterPage`组件。您可以使用`generate-react-cli`创建注册页面。

```jsx
$ npx generate-react-cli component RegisterPage --type=page
```

在我们的`RegisterPage.tsx`组件中，让我们更新代码。首先设置`import`报表。

```markdown
# 注册页面实现

## 概述

接下来，我们设置我们的`RegisterPage`来包装 React 挂钩的`RegisterPageInner`子组件。

```jsx
const RegisterPage = () => {
  return <RegisterPageInner />
}
```

在`RegisterPageInner`中，我们传递`props`并获取寄存器状态对象。

```jsx
function RegisterPageInner(props: IRegisterPageProps) {
  const [userRegisterPageState, setUserRegisterPageState] = useState(initRegister)
  const [loading, setLoading] = useState(false)
  const [user, setUser] = useRecoilState(registerState)
  const onRegister = () => {
    setLoading(true)
    setUser(userRegisterPageState)
  }
```

一旦从表单中调用了`onUpdateRegisterFieldHandler`，我们就更新状态。

```jsx
  const onUpdateRegisterFieldHandler = (name: string, value: string) => {
    setUserRegisterPageState({
      ...userRegisterPageState,
      [name]: value,
    })
  }
```

在 JSX 端，我们设置`SubmitUserFormComponent`以防表单被提交或显示表单。

```jsx
  return (
    <Centered>
      {loading ? (
        <SubmitUserFormComponent />
      ) : (
        <Card>
          <CardHeader title="Register Form" />
          <CardContent>
            <RegisterForm
              onRegister={onRegister}
              onUpdateRegisterField={onUpdateRegisterFieldHandler}
              registerInfo={userRegisterPageState}
              loading={loading}
            />
          </CardContent>
        </Card>
      )}
    </Centered>
  )
}
interface IRegisterPageProps {
  // TODO
}
export default RegisterPage
```

在`SubmitUserFormComponent`子组件中，我们使用选择器进行服务调用并显示结果。

```jsx
function SubmitUserFormComponent() {
  console.log(`RegisterPage.tsx :: SubmitUserFormComponent`)
  const results = useRecoilValue(registerUserSelector)
  const setSessionState = useSetRecoilState(sessionState)
  const setToastState = useSetRecoilState(toastState)
```

`onSuccessRegister`和`onFailRegister`方法处理成功的登录尝试和失败的登录尝试。在这一点上，我们只是将它与我们创建的内置令牌联系起来，但稍后我们可以实现一个逻辑，让我们的后端系统生成唯一的令牌，并让这些令牌由我们的前端代码解释；例如，我们可以让它们在 24 小时内过期。

```jsx
  const onSuccessRegister = () => {
    localStorage.setItem('accessToken', 'myUniqueToken')
    setSessionState('myUniqueToken')
  }
  const onFailRegister = () => {
    setToastState(initToast(randomToastId(), notificationTypesEnums.Fail, results))
    localStorage.removeItem('accessToken')
    setSessionState('')
  }
  results === 'success' ? onSuccessRegister() : onFailRegister()
  return (
    <div className="RegisterPage">
      {results === 'success' ? (
        Success
      ) : (
        We were unable to register you in please try again. Message: `{results}`
      )}
    </div>
  )
}
```

对于样式 SCSS，我们可以在按钮上设置一些填充，这样页面的格式就很好，因为除了注销按钮，我们没有其他内容。

```scss
.RegisterPage {
  padding-bottom: 350px;
}
```

我们已经完成了注册组件的前端视图。

## 重构逼近器

为了显示我们创建的`RegisterPage`页面，我们需要在我们的`AppRouter`组件中包含页面组件。看一看：
```

# 用户注册服务实现

## 注册用户服务 API

现在我们已经完成了前端代码，我们可以在 Node.js 应用中创建我们的`register.js`服务文件。服务类似于`validate.js`。

让我们来看看。我们的`imports`语句包括`crypto-js`库，因此我们可以使用 React 应用中使用的相同库来解密密码。

```jsx
// src/services/register.js
'use strict';

let usersSchema = require("../models/database").usersSchema,
    logger = require('../utils/log.js').logger,
    moment = require("moment"),
    async = require('async'),
    CryptoJS = require('crypto-js'),
    params,
    user,
    isUserExists = false,
    connector,
    users;
```

我们的主函数`register`包括三个操作：`readUserInfoFromDB`、`insertUser`和`getUserId`。

```jsx
function register(data, dbconnectorCallBackToRooms) {

    logger.info('---------- register ----------');
    connector = this.getConnector();
    params = data.query || data.params;
    params.member_id = -1;

    let operations = [];
    operations.push(readUserInfoFromDB);
    operations.push(insertUser);
    operations.push(getUserId);

    async.series(operations, function (err, results) {

        let retData = {

            "exist_member_id": params.member_id,
            "isUserExists": isUserExists,
            "user": user
        };

        user = null;
        users = null;
        isUserExists = false;
        params = null;

        if (err) {
            logger.info(err);
            dbconnectorCallBackToRooms(data, {status: 'error', error_message: err, params: retData});
        } else {
            dbconnectorCallBackToRooms(data, {status: 'success', params: retData});
        }
    });
}
```

`readUserInfoFromDB`操作将检查用户是否已经存在于数据库中，因为我们不希望多个用户使用相同的电子邮件地址。

```jsx
function readUserInfoFromDB(callback) {
    logger.info('---------- register :: readUserInfoFromDB ----------');
    if (connector.isModelExists('users')) {
        users = connector.getModel('users');
    } else {
        let schema = connector.setSchema(usersSchema);
        users = connector.setModel('users', schema);
    }
    let findObject = {
        username: params.name,
    };
    users.find(findObject)
        .then((doc) => {
            if (doc.length > 0) {
                isUserExists = true;
                params.member_id = doc[0]._id;
                logger.info('isUserExists');
            } else {
                isUserExists = false;
            }
            callback(null, doc);
        })
        .catch((err) => {
            logger.info(err);
            params.member_id = -1;
            callback(err.message, null);
        });
}
```

我们的`insertUser`操作将使用我们在 React 前端代码上创建的相同秘密字符串来解密密码。我们添加了一个随机的`salt`和`hash`，以确保我们用户的密码安全地存储在我们的数据库中。

原因是我们不想对所有密码使用相同的密码秘密，而是对每个密码使用唯一的密钥。这是一个常见的安全协议，以确保我们的用户的个人信息受到保护。

```jsx
function insertUser(callback) {
    logger.info('---------- register :: insertUser isUserExists :: ' + isUserExists + ', member_id: ' + params.member_id);
    if (isUserExists) {
        callback('error', 'user_exists_already');
    } else {
        let passwordEncrypt;
        let secretPassphrase = 'mySecretPassphrase';
```

有了所有的安全措施，我将设置一个覆盖密码`isDebug`，它仅用于测试目的，应该在生产构建中删除。

## 注册功能实现

### 代码实现

```jsx
if (params.password === 'isDebug') {
    passwordEncrypt = CryptoJS.AES.encrypt("123456", secretPassphrase);
    let passwordEncryptEncodeURI = encodeURIComponent(passwordEncrypt);
    logger.info('debug passwordEncryptEncodeURI: ' + passwordEncryptEncodeURI);
} else {
    passwordEncrypt = params.password;
}

let user_password = (CryptoJS.AES.decrypt(passwordEncrypt, secretPassphrase)).toString(CryptoJS.enc.Utf8),
    pass_salt = Math.random().toString(36).slice(-8),
    encryptedPassword = CryptoJS.AES.encrypt(user_password, pass_salt),
    now = moment().format();

logger.info('---------- register :: insertUser :: user_password : ' + user_password);

let newUsers = new users({
    username: (params.name).toLowerCase(),
    email: (params.email).toLowerCase(),
    passwordHash: encryptedPassword,
    passwordSalt: pass_salt,
    lastLoginDate: now,
    attempt: 0,
    signDate: now,
    emailEachLogin: true,
    loginToken: '',
    phone: ''
});

newUsers.save(function (err) {
    if (err) {
        logger.info('Error' + err.message);
        callback(err.message, null);
    } else {
        callback(null, 'success');
    }
});
}
}
```

最后，`getUserId`操作将检索`userId`，这样我们可以将它传递给我们的应用，并确保我们的数据被正确插入。

```jsx
function getUserId(callback) {
    if (isUserExists) {
        callback('error', 'user_exists_already');
    } else {
        logger.info('register :: getUserId');

        users.find({

            username: params.name,
        })
        .then((doc) => {
            if (doc.length > 0) {
                params.member_id = doc[0]._id;
                callback(null, doc);
            } else {
                callback('error username return no results');
            }
        })
        .catch((err) => {
            logger.info(err);
            callback(err.message, null);
        });
    }
}

module.exports.register = register;
```

**Tip**

我在代码中留下了大量日志注释，以帮助您在前端和后端代码中更好地调试和理解代码。

### 运行与验证

现在在两个终端窗口中运行 `Node.js` 和 `Mongo`。

```jsx
$ node server.js
$ mongod
```

如果您在 `http://localhost:3000/Register` 导航到注册页面，您将看到图 7-11 中的屏幕。您现在可以注册新用户了。

![img/503823_1_En_7_Fig11_HTML.jpg](img/503823_1_En_7_Fig11_HTML.jpg)

图 7-11

注册页面

如果一切顺利，您可以使用 `Mongo` shell 或您喜欢的其他 GUI 来查看数据库，并看到我们刚刚输入的用户。参见图 7-12 。

![img/503823_1_En_7_Fig12_HTML.jpg](img/503823_1_En_7_Fig12_HTML.jpg)

图 7-12

进入 MongoDB 数据库的用户的 GUI 视图

## 摘要

在本章中，我们在 `Node.js`、`Express` 和 `MongoDB` 的帮助下创建了我们的后端。我们首先创建数据库模式，然后创建验证服务。我们使用了 `roomsjs` 和 `roomdb` 库来加速 `Express` 和 `Node.js` 的开发。我们为后端设置了本地环境，包括创建身份验证。在本章的第二部分，我们添加了一个注册组件，并通过加密和解密用户密码以及更新登录选择器来完成登录周期。

这一章是令人兴奋的，因为所有以前的章节现在都聚集在一起，创造一个循环。我们能够创建一个完整的工作网站/应用，允许用户不仅可以查看 `React` 组件制作的页面，还可以拥有注册和登录等常见功能。我们甚至实施了安全措施。在这个过程中，您能够了解 `React`、状态管理、浏览器本地存储、数据处理以及如何构建 `React` 组件和子组件。

在下一章中，您将学习如何将您的工作发布到部署服务器。