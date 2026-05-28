# 我希望，在读完前四章并构建了一个真实应用之后，你已经开始感受到 `React Native` 的强大之处。毫无疑问，仅凭一台移动设备，你就能用它做很多事情。

但从某些方面来看，这并不能准确反映当今的计算世界。仅存在于单台设备上并独立运行的应用越来越少见。如今，大多数应用都具备与其他机器某种程度的连接能力——无论是预订酒店、获取路线指引、将笔记保存到中央服务器，还是让两位用户在好友游戏中一较高下。

`React Native` 自然也能在这个互联的舞台上大展身手，但具体实现方式则存在无数种可能。你需要在服务器上创建 RESTful API 吗？还是采用某种直接的 Socket 连接？亦或是 FTP、NNTP 或其他上百种通信协议？

在本章中，我们将直面这个选择，共同构建本书中三个应用里的第二个。在这个过程中，你不仅能学到更多 `React Native` 的知识，还会接触一些 `Node.js` 技术，以及一种较新的客户端-服务器通信方式（`WebSocket`），因为这个项目需要构建一个服务器组件，并将我们的 `React Native` 应用与之连接。那么，让我们开始吧？

## 我们即将构建什么？

用一个词来概括（呃，其实是*三个*词），我们正在构建 `React Native` Trivia。不，这次用一个词来说，就叫 RNTrivia！

这款应用能让我们为一组人举办问答比赛。一个人（管理员，简称"admin"）负责控制何时向玩家发送新问题。玩家回答问题后，排行榜会实时更新。当管理员决定时，游戏即可结束。就是这么简单！

这款应用是我在 2018 年做 Webix 库演讲时编写的，我把它作为分发礼品的趣味方式。我准备了一系列科幻问答题目（你会在代码下载包中看到它们），前三名将获得免费礼品。因此，我并不将其视为游戏本身（游戏项目将保留给第 7 章和第 8 章），而是一个工具——尽管我希望它是个有趣的工具。

RNTrivia 仅包含几个屏幕，大部分将在下一章展示，但两个主要屏幕是排行榜屏幕（可视为"进行中的游戏，等待问题"）和问题屏幕。如图 5-1 所示的排行榜屏幕，是玩家等待管理员触发新问题发送给所有玩家的界面。

![../images/467426_1_En_5_Chapter/467426_1_En_5_Fig1_HTML.jpg](img/467426_1_En_5_Fig1_HTML.jpg)

图 5-1：排行榜（"进行中的游戏，等待问题"）屏幕

一旦问题被发送，玩家将进入问题屏幕，如图 5-2 所示。在这里，玩家选择答案并提交。

![../images/467426_1_En_5_Chapter/467426_1_En_5_Fig2_HTML.jpg](img/467426_1_En_5_Fig2_HTML.jpg)

图 5-2：问题屏幕

所有这些都需要使用 `React Native` 编写的客户端应用，以及我们用 `Node` 编写的服务器组件。服务器充当管理员和所有玩家之间的中介，但这种通信方式我认为非常有趣，也希望你能认同。这正是本章我们将全力探讨的内容，客户端代码则留在下一章介绍。这个服务器代码将处理几乎所有游戏核心逻辑，包括根据玩家回答问题的时间来分配分数的逻辑——这不仅要求答案正确，还强调快速作答至关重要（这也确保了几乎不可能出现平局）。

现在让我们讨论技术细节，先解决一些前置条件，以便进入代码编写阶段。

## 客户端

如何将项目分为两章——这是我为本书三个项目选择的模式——其实非常简单。本章涵盖服务器代码，第 6 章涵盖客户端代码。正如你将看到的，服务器代码既不算复杂也不算冗长。客户端代码（包含一些新概念）显然比服务端代码要多得多。但在探索服务器代码时，我会尽量提供一些关于客户端代码的上下文，足以让你理解服务器代码中发生的情况。不过请放心，客户端代码将在第 6 章中详细讲解。在那之前，我们将专注于服务器代码。

## 服务器

在第 1 章中，我简要介绍了 `Node`，包括如何安装以及编写简单的代码并用 `Node` 执行。从那时起，你已经在不知不觉中逐渐使用 `Node` 和随附的 `Node` 包管理器（`NPM`）了，因为 `React Native` 和 `Expo` 工具在底层都使用了它们。但现在，为了创建供 `React Native` 应用通信的服务器，我们不得不编写一些*真正的* `Node` 代码。

如果你搜索过如何在 `Node` 中编写服务器，首先遇到的很可能是一段类似这样的代码：

```
require("http").createServer((inRequest, inResponse) => {
inResponse.end("Hello from my first Node server");
}).listen(80);
```

**注意：** 你几乎也一定会遇到 `Express` 这个库。它是一个基于 `Node` 的库，能极大简化构建非平凡服务器应用的过程。这里的几行代码固然简洁好用，但可以想象，构建更复杂的功能很快就会演变成大量代码。`Express` 抽象了大部分复杂性，为你节省时间和精力，同时使用了一个经过实战检验的库。但 `Express` 并不符合我们这里的需求，原因我将在后面几段中说明。不过我想提一下 `Express`，这样当你遇到它时，能大概了解它的用途。编写 `Node` 服务器代码并非必须使用 `Express`——这是重点——当然，如果你确实需要，而构建 RNTrivia 服务器代码所用的方案又不适用，那么绝对值得看看 `Express`。

这段短小精悍的代码就是 `Node` 编写服务器所需的全部内容。执行后，打开你喜欢的网络浏览器访问 `localhost`，就会收到回复"Hello from my first Node server"。简而言之，传递给 `createServer()` 的函数会处理所有传入的 HTTP 请求。你可以在其中执行任何需要的操作，包括：

- 检查传入请求以确定 HTTP 方法
- 解析请求路径
- 检查标头值

接着，你可以对其中任意一项或全部项执行分支逻辑，比如访问数据库或其他持久化存储机制，并针对特定请求返回合适且完全动态的响应。实际上，仅凭这几行代码，你就已经掌握了编写 `RNTrivia` 服务器所需的基础知识。

然而，如果你仔细思考这个 `RNTrivia` 应用的本质，很快就会发现一个缺陷：我们必须让 *服务器* 能够主动与客户端（即玩家）*发起通信*。服务器必须向玩家发送问题。这与通常的工作方式完全相反，实际上也是这个简单服务器示例的运行方式的相反面。在此示例中，是客户端通过其浏览器请求来发起与服务器的通信，这无法满足我们的需求。

肯定有解决办法，对吧？嗯，实际上不止一种方法，但我们将要使用的是 Web 开发中相对较新的技术，借助一个精巧的小型库：`WebSocket` 和 `socket.io`。

> **注意**
>
> 如果你从事 Web 开发已有一段时间，你可能会意识到可以通过其他方式实现上述目标，其中一种方法是轮询，即客户端不断向服务器请求状态更新。虽然这对 `RNTrivia` 来说可行，但我们的目标是实现更实时的通信（假设你使用合理的轮询间隔，轮询并非实时），同时还要避免堵塞服务器在请求处理能力方面的有限资源。基本上，我们想要一种比轮询或任何其他我们可以采用的“hack”技术更具前瞻性的方法。

## 保持通信线路畅通：`socket.io`

万维网最初的设计理念是：客户端负责向服务器请求信息，但这排除了许多有趣的可能性，或者至少让它们变得更困难、效果更差。

例如，如果你有一台机器向客户端提供股票价格以在仪表盘上显示，客户端必须持续向服务器请求更新后的价格。这就是典型的轮询方法。其缺点主要在于：需要客户端持续向服务器发送新请求，并且价格的新鲜度仅取决于轮询间隔。而通常你不会希望轮询过于频繁，以免服务器过载。对于投资者来说，价格并非实时，这可能是非常糟糕的事情。

随着 AJAX 技术的出现，开发者开始研究实现双向通信的方法，即服务器可以*推送*新的股票价格给客户端。其中一种方法是长轮询。长轮询有时也被称为 Comet，是一种客户端照常与服务器建立连接的技术。但现在，服务器通过从不发送 HTTP 响应完成信号来保持请求开放。这样，当服务器有数据要传输给客户端时，连接已经建立好了。根据建立连接所用 HTTP 方法的不同，这被称为 "hanging-GET" 或 "pending-POST"。

由于多种原因，这种实现可能很棘手，但关键原因之一可能是连接处理线程会一直占用服务器资源。由于这是 HTTP 连接，其开销绝不可小觑。过不了多久，即使没有太多客户端连接，你的服务器也可能不堪重负。

`WebSocket` 协议就是为了允许这种持久连接而创建的，它避免了长轮询或其他方法的所有问题。`WebSocket` 是互联网工程任务组（IETF）的一项标准，它实现了客户端与服务器之间的双向通信。它通过在建立常规 HTTP 连接时进行一次特殊握手来实现这一点。为此，客户端会发送一个看起来像这样的请求：

```
GET ws://websocket.apress.com/ HTTP/1.1
Origin: http://apress.com
Connection: Upgrade
Host: websocket.apress.com
Upgrade: websocket
```

注意到那个 `Upgrade` 头部值了吗？这就是神奇之处。当服务器看到这个，并且假设它支持 `WebSocket`，它会回复一个像这样的响应：

```
HTTP/1.1 101 WebSocket Protocol Handshake
Date: Mon, 21 Dec 2017 03:12:44 EDT
Connection: Upgrade
Upgrade: WebSocket
```

用 `WebSocket` 的行话来说，服务器“同意升级”。一旦这次握手完成，HTTP 请求就被拆除了，但承载它的底层 TCP/IP 连接仍然保留。这就是客户端和服务器可以实时通信的持久连接，无需每次都重新建立连接。

`WebSocket` 还附带了一个 JavaScript API，你可以用它来建立连接、发送和接收消息（消息是我们对通过 `WebSocket` 连接双向传输的数据的称呼）。然而，我不会深入介绍那个 API，因为在 `RNTrivia` 中，我们不会直接使用它，而是会使用一个构建在其之上、使其更易于使用的库，这个库就是 `socket.io`。你会发现，这个库既可用于基于 Node 的服务器端代码，也可用于基于 React Native 的客户端代码，并在两端都为我们提供了更直接、更一致的 API。

简而言之，使用 `socket.io`，除了导入库之外，几乎只需要一个函数：`io.on()`。使用 `socket.io` 编写的应用会有一个或多个这样的调用，应用所需的每条消息对应一个调用。无论消息是从客户端发送到服务器，还是从服务器发起传送到客户端，都没关系。`io.on()` 就足以处理连接任何一侧的消息。

这个方法接受两个参数。首先，它接受消息的名称，这是一个你可以自定义、在应用中有意义的任意字符串。其次，它接受一个处理该消息的回调函数。这个回调函数接收一个对象，该对象就是被传输的数据。然后你可以做任何需要做的事情来处理该消息。这也可以什么都不做（一个空函数），这完全有效。而且，并没有规定说对于给定的消息*必须*有一个处理器。如果发送了一条接收方没有对应处理器的消息，什么也不会出错。

如果消息是 `updateStock`，并且由服务器发送，那么在客户端代码中，你可能会这样写：

```
io.on("updateStock", function(inData) {
  console.log(`股票 ${inData.tickerSymbol} 当前价格为 ${inData.newPrice}`);
});
```

现在，每当服务器发送 `updateStock` 价格（我们称之为*发射*消息）时，客户端就会将新价格输出到控制台。

如果你想从客户端向服务器发送一条 `clearPreferences` 消息，那么在服务器端，你可能会这样写：

```
io.on("clearPreferences", function(inData) {
  database.execute(`delete from user_preferences where userID=${inData.userID}`);
});
```

看到了吗？无论在客户端还是服务器端，写法都是一样的。

那么，这就是你*处理*消息的方式，但如何*发射*消息呢？同样，无论消息从何处发起，写法都是相同的。

```
io.emit("updateStock", { tickerSymbol : database.getSymbol(), newPrice : database.getPrice() });
```

或者：

```
io.emit("clearPreferences", { userID : "fzammetti" });
```

如你所见，`socket.io` 的 API 极其简单，但同时又极其强大。它还提供了更高级的功能，例如命名空间和房间，它们允许你将消息分到不同的逻辑组中，仅举几例。然而，对于我们在 `RNTrivia` 中所做的工作，这些就是你大致需要了解的全部内容了。除此之外，只有一点与建立连接相关的小知识，但这在 `RNTrivia` 的代码上下文中会更容易解释。

### 进入正题：构建服务器

现在，是时候剖析一些服务器代码了。虽然这本书确实不是关于 Node、socket.io 或类似技术的，但为了全面了解 `RNTrivia`，我们自然不能不讨论代码就构建这样的应用。然而，你应该记住，即使你之前没有 Node 经验，我也会尽力提供足够的信息让你理解这些代码。Node 能做的事情远比这里展示的要多得多。所以，如果你觉得这很有趣（我希望如此），那你肯定需要花些时间自己深入研究。

话不多说，让我们开始吧！

### 一个非代码问题：`questions.json`

如果我们没有一些问题来考玩家，那么我即将讨论的代码就没什么大用。我没有将问题硬编码到服务器代码中，而是选择将它们外部化到单独的文件中，稍后我们再读取它。`questions.json` 文件是一个简单的问题列表，其中一些如下所示：

```json
{
  "questions": [
    {
      "question": "《巴比伦 5 号》中暗影界的母星叫什么名字？",
      "answer": "扎哈杜姆",
      "decoys": [
        "加利弗雷", "霍斯", "阿拉基斯", "塔戈拉", "尼希尔",
        "达克萨姆", "阿刻戎", "斯卡罗", "克雷马托利亚", "库诺斯"
      ]
    },
    {
      "question": "在《星际之门 SG-1》中，失落的亚特兰蒂斯城被发现位于哪个星系？",
      "answer": "飞马座",
      "decoys": [
        "仙女座", "塞拉菲亚", "三角座", "克雷尔", "室女座",
        "卡利姆", "艾达", "希阿", "泽诺", "伊索普"
      ]
    }
  ]
}
```

省略号处还有更多问题，但这个截取的片段能让你了解个大概。每个问题都是一个对象，包含一个 `question` 属性（即实际的问题）、正确的 `answer`，以及一个包含十个 `decoys`（错误答案）的数组。稍后，我们会从这十个中随机选出六个呈现给玩家，只是为了给游戏过程增加一点变化。

### 配置服务器：`package.json`

虽然编写 Node 应用（无论是基于服务器还是其他）并非必须如此（这一点应该很明显，考虑到我之前展示过的简单 Node 代码示例），但在应用的根目录中拥有一个 `package.json` 文件已经是非常标准的做法了。事实上，如果你要像在 `RNTrivia` 中那样使用第三方库，那么这个文件几乎是必不可少的。（不使用 `package.json` 文件引入依赖也并非不可能，但这几乎闻所未闻。）以下是 `RNTrivia` 的 `package.json` 文件：

```json
{
  "name": "com.etherient.rntrivia",
  "version": "1.0.0",
  "author": "Frank Zammetti",
  "description": "一款使用 React Native 编写的问答游戏",
  "private": true,
  "license": "MIT",
  "main": "server.js",
  "dependencies": {
    "socket.io": "2.0.4",
    "lodash": "*"
  },
  "scripts": {
    "start": "node server.js"
  }
}
```

当然，这不是你第一次看到这样的文件，但这是你第一次在 Node 应用的上下文中看到它。其中大部分内容不言自明，有些技术上是可选的，但你在这里看到的属性是必需的，也是你需要提供以避免 NPM 发出任何警告的属性。也许这里最重要的东西是 `main`、`dependencies` 和 `scripts`。`main` 属性告诉 NPM 和 Node，我们应用的主要 JavaScript 文件是什么。`dependencies` 属性，顾名思义，是我们的应用所依赖的库。如前所述，`socket.io` 并不令人意外。`lodash` 库，如果你从未听说过，它是一个通用的 JavaScript 工具库，提供了一些通用且非常有用的函数，例如排序辅助函数；用于迭代数组、对象和字符串的辅助函数；用于操作和测试值的辅助函数；以及用于创建复合函数的辅助函数等等。我们稍后将把它用于一些小型但关键的功能，但如果这是你第一次接触 `lodash`，我强烈建议你花些时间看看它提供了什么，因为它是一个非常实用的库，而且非常简单、小巧、高效，这三个属性正是我非常喜欢在我的 JavaScript 库中看到的。

`scripts` 属性用于设置 NPM 命令。换句话说，我们看到的配置允许我们执行：

```
npm start
```

使用提供的配置，NPM 知道要替我们执行：

```
node server.js
```

为什么要这么做呢？好吧，如果你只是要使用 Node 运行一个单一的 JavaScript 文件，那可能没有什么显著的好处，但像这样使用 NPM 可以让你执行任何你喜欢的任意命令。想在执行代码之前先运行 Webpack？没问题。需要在另一个用户账户下运行应用？你也可以用这个来做。此外，如果你对你所有的 Node 应用都这样做，那就意味着你永远不需要思考如何运行一个应用了。它总是 `npm start`。

注意：别忘了在执行 `npm start` 之前，你必须先执行 `npm install`，因为这是安装所有服务器端代码依赖项的方式。我相信你现在已经很清楚了，但提醒一下总没坏处。

### `server.js` 的开场：导入和变量

服务器的主要（实际上，是唯一的）源文件是恰如其名的 `server.js`，这段代码和大多数 Node 代码一样，以一些导入语句开始。

```javascript
const fs = require("fs");
const lodash = require("lodash");
```

`fs` 变量将存储对内置的 Node 文件系统 API 的引用。我们将用它来读取之前看到的问题文件。`lodash` 导入当然就是 lodash 库。

导入之后，就该构建服务器并将 `socket.io` 挂接到它上面了。我用一行代码完成了这件事（通常我不会推荐这样做，但变化是生活的调味剂，所以这里给你加点料）。

```javascript
const io = require("socket.io")(require("http").createServer(function(){}).listen(80));
```

如果你解析一下这行代码，你会看到它创建了一个 HTTP 服务器，就像你之前在简单服务器示例中看到的那样。然而，在这种情况下，创建的服务器不会处理请求，但我们仍然需要提供一个空函数来满足 `createServer()` 的约定。然后，这个服务器被传递给 `socket.io` 的构造函数（它是匿名导入的，因为和 `http` 导入一样，在这一行之外并不需要它），这就把 `socket.io` 挂接到服务器上并使其工作。本质上，`socket.io` 是依附在底层的 HTTP 服务器之上的，对其进行扩展以处理 WebSocket 连接。

接下来是一系列我们将需要的变量。

```javascript
const players = {};
```

这存储了一些对象，每个对象代表一位参与的玩家。这些对象由一个唯一的 `playerID` 键进行索引，该 ID 会在玩家连接到服务器时生成。

```javascript
let inProgress = false;
```

### 变量和函数命名

期望变量名能够自文档化。这是一个标志，用于告诉代码当前是否正在进行游戏。

```javascript
let questions = null;
let question = null;
let questionForPlayers = null;
```

这三个变量分别存储从 `questions.json` 中读取的问题、当前问题以及为玩家准备的略有不同格式的问题。不必过于担心这些变量以及为什么问题看起来被存储了两次。这些很快就会变得清晰。

```javascript
let questionStartTime = null;
```

还记得我说过玩家回答问题所用的时间会影响其得分吗？这个变量存储了当前问题发送给玩家的时间，服务器利用它可以确定每个玩家回答问题所花费的时间。

```javascript
let numberAsked = 0;
```

最后，`numberAsked` 表示已提问的问题数量占总问题数的比例。这将用于在管理员没有更多问题可提问时通知他们。这个简短的变量列表代表了服务器代码完成工作所需的所有状态。并不多，对吧？

### 工具函数

除了这几个变量之外，还有两个工具函数将在不同的地方用到。当你检查这个源文件时，接下来会遇到的正是这些代码。

#### `newGameData()`

每当有新玩家连接或新游戏开始时，我们必须为每个玩家重置一些状态。这表示当前游戏过程中到目前为止所发生的事情的数据（大部分情况下）。这是一个简单的对象，我称之为 `gameData` 对象，而 `newGameData()` 函数用于创建它。

```javascript
function newGameData() {
return { right : 0, wrong : 0, totalTime : 0, fastest : 999999999,
slowest : 0, average : 0, points : 0, answered : 0, playerName : null
};
}
```

构造对象的属性应该相当明显：玩家回答正确的数量 `right` 和错误的数量 `wrong`，回答所用的总时间 `totalTime`，最快 `fastest` 和最慢 `slowest` 回答时间，回答的平均时间 `average`，玩家获得的积分 `points`，以及已回答的问题数量 `answered`。`playerName` 也存储在这里，尽管从概念上讲它与其他属性不同，这样做只是为了在代码后面其他一些地方更容易访问它。

#### `calculateLeaderboard()`

回顾之前的截图，当玩家等待问题时，他们会看到显示当前玩家积分和排名的排行榜屏幕。一个名为 `calculateLeaderboard()` 的函数负责生成该显示背后的数据。

```javascript
function calculateLeaderboard() {
const playersArray = [ ];
for (const playerID in players) {
if (players.hasOwnProperty(playerID)) {
const player = players[playerID];
playersArray.push({ playerID : playerID, playerName : player.playerName,
points : player.points });
}
}
playersArray.sort((inA, inB) => {
const pointsA = inA.points;
const pointsB = inB.points;
if (pointsA > pointsB) { return -1; }
else if (pointsA < pointsB) { return 1; }
else { return 0; }
});
return playersArray;
}
```

第一段代码，即 `for` 循环，负责获取 `players` 对象并从中生成一个数组。因为排行榜是一个 `FlatList`，而 `FlatList` 由数组支持，所以这正是我们所需要的（`players` 是一个对象，因为它使编写所有其他代码变得轻而易举，而这是唯一需要将其作为数组使用的地方，因此在此进行转换是合理的）。然而，作为转换的一部分，我们只需要少量信息来渲染排行榜，因此不是简单地将现有对象推入数组，而是创建了一个新的最小对象。第二段代码是一个基于积分的简单排序，使得数组现在按积分降序排列，正如你期望的排名列表那样。

### 玩家消息处理器

接下来我们要做的是为 `socket.io` 提供处理各种可以发送到服务器的消息的函数。你可能会问，这些消息是什么？以下是列表：

- `validatePlayer`：当玩家首次连接到服务器时触发
- `submitAnswer`：当玩家提交当前问题的答案时触发
- `adminNewGame`：当管理员开始新游戏时触发
- `adminNextQuestion`：当管理员触发下一个问题时触发
- `adminEndGame`：当管理员结束游戏时触发

如你所见，消息并不多。每个消息都是一个函数，这些函数必须在 `connection` 消息处理器内部提供给 `io` 对象。当客户端连接到服务器时，`connection` 消息会自动触发，而 `socket.io` API 要求所有消息处理器都在该消息的处理器内部定义。因此，我们有这样的结构：

```javascript
io.on("connection", io => {
...
});
```

在省略号的位置，是五个对 `io.on()` 的调用，每个调用传递消息名称（来自上述列表）以及处理该特定消息的函数。

但是，在此之前，你还会在 `connection` 消息处理器内部找到另一条语句：

```javascript
io.emit("connected", { });
```

这向玩家发送回一条 `connected` 消息。因此，顺序将是：

- 玩家客户端应用连接，向服务器发送 `connection` 消息。（当客户端代码中创建 `socket.io` 对象时，这会自动发生，稍后你会看到。）
- `connection` 消息处理器向玩家发送 `connected` 消息。（请注意，通常不需要发送这样的消息。`socket.io` 并不要求这样做，但 `RNTrivia` 应用的启动流程需要，这将在第 6 章中解释。）
- `connection` 消息处理器进行五次 `io.on()` 调用，为所需的所有五个消息连接处理器，以使整个系统正常工作。

一旦`connection`消息处理器完成，服务器就可以处理来自玩家的所有必要消息了。

现在，让我们依次看看每个消息的处理器。

### `validatePlayer`

第一个要处理的消息是`validatePlayer`消息。这是由客户端触发的，用于处理服务器响应自动生成的`connection`消息而发送的`connected`消息。这起到了一种握手的作用：当创建`socket.io`对象时，客户端说“你好”，触发了`connection`消息；然后服务器通过发送`connected`消息回应说“哦，你也好！”；客户端随后回应说“嘿，能帮我验证这个玩家吗？”，通过发送`validatePlayer`消息，该消息由此代码处理：

```
io.on("validatePlayer", inData => {
try {
const responseObject = { inProgress : inProgress,
gameData : newGameData(), leaderboard : calculateLeaderboard(),
asked : numberAsked
};
responseObject.gameData.playerName = inData.playerName;
responseObject.playerID = `pi_${new Date().getTime()}`;
for (const playerID in players) {
if (players.hasOwnProperty(playerID)) {
if (inData.playerName === players[playerID].playerName) {
responseObject.gameData.playerName += `_${new Date().getTime()}`;
}
}
}
players[responseObject.playerID] = responseObject.gameData;
io.emit("validatePlayer", responseObject);
} catch (inException) {
console.log(`${inException}`);
}
});
```

### 消息处理与游戏逻辑

首先，你会发现所有消息处理程序都被包裹在`try...catch`块中，就像这样。目的是确保即使处理某个玩家时出现问题，服务器也能继续运行。没必要让整个服务器为所有人停机！但由于这代表了意外情况——代码无法合理处理的事情——所以只将异常记录到服务器控制台。

首先要构建一个将返回给玩家的对象。这将提供当前所需的所有信息，包括游戏是否在进行中（`inProgress`）、一个新的`gameData`实例（为新玩家进入游戏提供状态）、当前的`leaderboard`排名以及本局游戏中已提出的问题数量`asked`。此时`playerName`也被添加到`gameData`对象中（如前所述，这会使客户端代码编写更简单，因为可以更直接地使用该名称）。

接下来，为这个玩家生成一个唯一ID，它只是字符`pi_`后跟当前时间的毫秒数。我承认这不是生成唯一值的最好方法，但对于这个应用的需求来说已经足够好了（意思是，除非你有大量玩家同时尝试进入，否则两个人获得相同ID的可能性很小）。

之后，`validatePlayer()`的“验证”部分开始工作，检查客户端作为`inData`参数一部分传入的名称是否已被使用。如果是，则通过将当前时间追加到名称后面来构造一个新名称。这只需要遍历`players`对象的属性，并检查每个属性的`playerName`，寻找匹配项。

然后将之前构建的`gameData`对象添加到`players`对象中，以`playerID`作为键。这个对象包含服务器需要保留的关于每个玩家的所有相关信息（记住，唯一ID显然也非常重要，它是对象属性的键）。最后，向客户端发出`validatePlayer`消息。请注意，这里使用相同的消息名称没有问题，因为一个由客户端发出，一个由服务器发出，另一方可以响应它（如果不需要响应则忽略）。我喜欢在本质上属于请求-响应模型时看到相同的消息名称双向传输，就像客户端发送`validatePlayer`并期望返回某些内容（概念上是这样——在处理`socket.io`时，消息本身从不“返回”值），而返回的恰好是`validatePlayer`消息，但这次来自服务器。将整个从客户端到服务器再返回的周期视为一个方法调用，我认为将它们命名为相同是有意义的。（但除了我个人的偏好外，没有规定必须如此。需要明确的是，`socket.io`不关心这个，Node.js也不关心。）

### `submitAnswer` 消息

客户端可以发出的下一个且必须由服务器处理的消息是`submitAnswer`消息，当用户选择问题的答案时发送。这可能是所有消息处理程序中最复杂的一个，但与其他相比，它仍然不是很复杂。

```javascript
io.on("submitAnswer", inData => {
  try {
    const gameData = players[inData.playerID];
    let correct = false;
    gameData.answered++;
    if (question.answer === inData.answer) {
      players[inData.playerID].right++;
      players[inData.playerID].wrong--;
      const time = new Date().getTime() - questionStartTime;
      gameData.totalTime = gameData.totalTime + time;
      if (time > gameData.slowest) {
        gameData.slowest = time;
      }
      if (time < gameData.fastest) {
        gameData.fastest = time;
      }
      gameData.average = Math.trunc(gameData.totalTime / numberAsked);
      const maxTimeAllowed = 15;
      gameData.points = gameData.points + (maxTimeAllowed * 4);
      gameData.points = gameData.points - Math.min(Math.max(
        Math.trunc(time / 250), 0), (maxTimeAllowed * 4
      ));
      gameData.points = gameData.points + 10;
      correct = true;
    }
    io.emit("answerOutcome", { correct : correct, gameData : gameData,
      asked : numberAsked, leaderboard : calculateLeaderboard()
    });
  } catch (inException) {
    console.log(`${inException}`);
  }
});
```

第一步是从`players`集合中获取该玩家的`gameData`对象，使用作为`inData`一部分发送的`playerID`。现在我们知道了正在处理哪个玩家。接下来，将`correct`标志设置为`false`，因为我们默认假设玩家答错了，直到确定情况相反。然后，该玩家已回答的问题数量在`gameData`对象上加一。

现在出现第一个逻辑判断，这正是关键所在：她答对了吗？只需将她的答案与当前`question`对象的答案进行简单比较即可。如果她确实答对了，第一步是增加她答对的次数`right`，并减少`gameData`上答错的次数`wrong`。还记得吗？当问题被发送时，答错次数`wrong`已经被增加。这样，如果她在下一个问题被提出（或游戏结束）时没有回答，这个问题就算作答错。但在这里我们必须撤销这个操作，因为她确实答对了，因此要减少`wrong`。

之后，是时候看看她用了多长时间来回答。只需用当前时间减去问题开始的时间即可。将这个时间加到玩家的`totalTime`上，然后检查这个时间是否是她的最快时间`fastest`或最慢时间`slowest`，如果是，则将这个新时间值存储到`gameData`上。最后，重新计算并更新`gameData`上的平均时间`average`。

接下来，计算玩家因这次回答获得的分数点数。这里的逻辑相对直接，旨在尽可能公平地对待所有知识水平的玩家。该逻辑基于允许回答问题的最大时间以及相应的最大分数点数，根据玩家回答问题所用时间从中减去一定数量的点数。正确的回答起始给予玩家 60 分，因为 `maxTimeAllowed` 是 15，该值乘以 4 得到 60。但是，每多花四分之一秒回答，就减去 1 分，损失上限为玩家可能获得的最高分。因此，最终如果他的回答时间超过 `maxTimeAllowed` 秒，他将得不到分数。否则，他将得到少于或等于 `maxTimeAllowed`*4 的分数。

然而，如果他答对了却要拿走他所有的分数，这对我来说似乎有点不公平，所以在最后，无论他用了多长时间回答，我们都给他 10 分。因此，最终分析下来，这一切意味着一个玩家答对一题可以得到 10 到 60 分之间的任意分数，而决定具体在这个范围内哪个位置的是他回答问题所用的时间。这也给了知识较少的玩家机会，因为如果他们撞到一两个能立刻知道答案的问题，他们就能追上那些可能总体上答对更多问题但每个问题都要花一些时间思考的玩家。这可能不是一个完美的算法，但对于这个应用来说，它已经是相当公平的了。

### 管理员消息处理程序

上一节讨论的两个消息分别是玩家为了加入游戏和提交答案而发出的消息。但是，还有另一组消息仅用于管理员用户来控制游戏。

当你首次启动客户端应用时，会通过一个模态框提示你输入名字，如图 5-3 所示。

![../images/467426_1_En_5_Chapter/467426_1_En_5_Fig3_HTML.jpg](img/467426_1_En_5_Fig3_HTML.jpg)

**图 5-3** 名称提示模态框（Android 版本）

你会注意到，这里还有一个用于标识自己是管理员用户的开关。正如在第 6 章中我们查看客户端代码时会看到的，拨动这个开关的结果是会启用一组不同的 `socket.io` 消息处理器——一组专门面向管理员的处理器，而其他面向玩家的处理器则会被忽略。当这种情况发生时，用户会看到一个全新的界面，并且只看到这个界面，而不会看到玩家看到的那些界面（所有这些界面我将在第 6 章中介绍）。这个管理员界面虽然算不上美观，但也没必要美观。它的目的仅仅是让用户能够控制游戏，因此它非常简洁，如图 5-4 所示。

![../images/467426_1_En_5_Chapter/467426_1_En_5_Fig4_HTML.jpg](img/467426_1_En_5_Fig4_HTML.jpg)

图 5-4

一个毫不起眼但完全能胜任工作的管理员界面

你在这里看到的每个按钮都会触发以下三条消息中的一条被发送。那么，让我们来看看这些消息的服务器端处理器。

#### `adminNewGame`

当管理员想要开始一局新游戏时，会发送名为 `adminNewGame`（这个命名毫无创意）的消息，以完成设置新游戏所需的所有工作。

```
io.on("adminNewGame", () => {
try {
question = null;
questionForPlayers = null;
numberAsked = 0;
inProgress = true;
questions = (JSON.parse(fs.readFileSync("questions.json", "utf8"))).questions;
for (const playerID in players) {
if (players.hasOwnProperty(playerID)) {
const playerName = players[playerID].playerName;
players[playerID] = newGameData();
players[playerID].playerName = playerName;
}
}
const responseObject = { inProgress : inProgress, question : null,
playerID : null, gameData : newGameData(), asked : numberAsked,
leaderboard : calculateLeaderboard()
};
const gd = newGameData();
gd.asked = 0;
io.broadcast.emit("newGame", responseObject);
io.emit("adminMessage", { msg : "Game started" });
} catch (inException) {
console.log(`${inException}`);
}
});
```

首先，所有与游戏相关的“跟踪”变量都会被重置，因此我们开始时没有当前的 `question`（和 `questionForPlayers`），`numberAsked` 为零，并且 `inProgress` 标志被设置为 `true`。

接下来，读取 `questions.json` 文件。这就是通过 `fs` 变量使用 `Node File System` API 的地方。这个 API 提供了多种方法，其中最简单的方法之一是 `readFileSync()`。该方法会同步地读取指定的文件。（还有一个 `readFile()` 方法可以异步执行此操作，但那样你就必须提供一个回调函数并相应地编写代码，不过在本例中，速度不是问题，因此使用同步版本的方法来阻塞线程是可以接受的，并且会使代码更自然。）该文件被读取后传递给 `JSON.parse()`，从中获取一个对象，并将其引用存储在 `questions` 中。

之后，服务器当前已知的所有玩家的 `gameData` 对象都**必须**被重置，因为他们可能参与了上一局游戏。这只需简单遍历 `players` 的键，并为每个键调用 `newGameData()`（并为每个 `gameData` 对象添加 `playerName`）即可完成。

接下来，我们必须通知所有已连接的客户端有关新游戏的信息。因此，构建了一个 `responseObject`，你会注意到它看起来与玩家首次连接时的处理非常相似。这是有意为之：此后的状态应该看起来很像玩家首次连接并进入游戏时的状态，因为从概念上讲，就服务器和客户端的状态而言，这两种情况是相同的。

最后一步是将 `adminMessage` 消息发送回客户端，告知他或她游戏已开始。作为该消息有效负载传递的消息将显示在屏幕上，以确认他们的新游戏请求。

#### `adminNextQuestion`

管理员可以执行的下一个功能是触发一个问题发送给玩家。这会发送一条 `adminNextQuestion` 消息，由以下处理器函数处理：

```
io.on("adminNextQuestion", () => {
try {
if (!inProgress) {
io.emit("adminMessage", { msg : "There is no game in progress" });
return;
}
if (questions.length === 0) {
io.emit("adminMessage", { msg : "There are no more questions" });
return;
}
for (const playerID in players) {
if (players.hasOwnProperty(playerID)) {
players[playerID].wrong++;
}
}
let choice = Math.floor(Math.random() * questions.length);
question = questions.splice(choice, 1)[0];
questionForPlayers = { question : question.question, answers : [ ] };
const decoys = question.decoys.slice(0);
for (let i = 0; i < 5; i++) {
let choice = Math.floor(Math.random() * decoys.length);
questionForPlayers.answers.push(decoys.splice(choice, 1)[0]);
}
questionForPlayers.answers.push(question.answer);
questionForPlayers.answers = lodash.shuffle(questionForPlayers.answers);
numberAsked++;
questionStartTime = new Date().getTime();
io.broadcast.emit("nextQuestion", questionForPlayers);
io.emit("adminMessage", { msg : "Question in play" });
} catch (inException) {
console.log(`${inException}`);
}
});
```

好的，作为高级文档工程师和翻译员，我已遵循您所有的注意事项和示例格式，将提供的英文文本翻译成了中文。