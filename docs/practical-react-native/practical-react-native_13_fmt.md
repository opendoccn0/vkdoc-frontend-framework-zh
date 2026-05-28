# 接下来，我们必须进行两项“傻瓜检查”。首先，如果游戏未在进行中，则通过发出`adminMessage`消息，向客户端发送一条合适的消息。同样，如果没有更多问题可问，也会通知管理员。预计管理员会在第一种情况下发出`adminNewGame`消息，在第二种情况下发出`adminEndGame`消息，但这完全取决于管理员。

接下来，所有玩家的`wrong`计数都会增加。如您之前所见，我们首先假定每位玩家都答错了问题，直到服务器另行判定。如果玩家答对了，这个计数会减少；但这种默认设置允许服务器将没有回答视为答错。

接着，从`questions`数组中随机选择一个`question`。然后，将该问题从数组中移除。这样，我们就不需要任何特殊的代码来追踪哪些问题已经问过，哪些还没问——如果它还在数组中，就表示还没被问到。就是这么简单。因为每次游戏开始时都会重新读取`questions.json`文件，所以`questions`数组届时会被重新构建，因此也无需为下一场游戏担心任何特定的重置功能。作为选择过程的一部分，会构建一个新的`questionForPlayers`对象。这是因为`questions`数组中的对象包含的信息比客户端应用所需的要多（其中关键地包括了正确答案）。毕竟，我们不希望任何人尝试监控客户端和服务器之间的流量，并通过查看正确答案来作弊。因此，我们将构建一个仅包含客户端真正需要的新对象，而不是采取直接返回现有问题对象这条懒路。（我本可以从现有对象中删除不需要的部分再发送出去——我想，这不过是半斤八两罢了。）

下一个任务是从十个干扰答案中选择五个。我们将使用同样的“选择一个然后移除它”的逻辑，但这次，我不想修改原始数组，所以首先通过`slice(0)`调用将其克隆。然后，进行六次随机选择，每次从克隆数组中移除选中的干扰答案。

在将干扰答案添加到`questionForPlayers`之后，我们还必须添加正确答案。否则，这个游戏将无法进行。然而，在通过`push()`将其添加到`questionForPlayers.answers`数组后，它自然是最后一个答案，并且将永远是最后一个，这样玩家就很容易猜出来。因此，之后我们使用了开头提到需要的那个 lodash 函数：`shuffle()`。这个函数会随机打乱数组，所以可以说，正确答案就不会总在同一个位置了。

现在，我们还有一些内务处理任务需要完成。首先，增加`numberAsked`变量，因为仅凭`questions`数组的长度来判定这个值有点棘手（我们需要记录最初有多少个问题，但我觉得每次选择一个新问题时逐个计数更自然）。然后，存储当前时间，这样我们就可以确定每位玩家回答问题花了多长时间。

最后一步是发出两条消息，一条给玩家，一条给管理员。`nextQuestion`消息发送给玩家，触发客户端应用显示问题屏幕。`adminMessage`消息显然发送给管理员，并向他们确认有活动的问题正在进行中。

## `adminEndGame`

最后一个需要检查的服务器端消息处理器，实际上也是`server.js`中的最后一段代码，用于处理管理员用户为结束当前游戏而发出的`adminEndGame`消息。

```javascript
io.on("adminEndGame", () => {
try {
if (!inProgress) {
io.emit("adminMessage", { msg : "There is no game in progress" });
return;
}
const leaderboard = calculateLeaderboard();
io.broadcast.emit("endGame", { leaderboard : leaderboard });
inProgress = false;
questions = null;
question = null;
questionForPlayers = null;
questionStartTime = null;
numberAsked = 0;
for (const playerID in players) {
if (players.hasOwnProperty(playerID)) {
const playerName = players[playerID].playerName;
players[playerID] = newGameData();
players[playerID].playerName = playerName;
}
}
io.emit("adminMessage", { msg : "Game ended" });
} catch (inException) {
console.log(`${inException}`);
}
});
```

首先，进行一项傻瓜检查。游戏是否真的在进行中？如果没有，则发出`adminMessage`通知管理员用户。接下来，通过调用`calculateLeaderboard()`重新计算排行榜。这代表了游戏的最终排名，因此作为紧接着发出的`endGame`消息的有效载荷发送给所有玩家。

之后，所有与服务器端游戏状态相关的变量都被重置。这大部分是多余的（而且很大程度上是不必要的），因为如果新游戏开始，这些操作大部分都会再次进行。但在此处这样做主要是为了：如果管理员用户试图发送新问题或再次结束游戏，处理器能够正确地告知他们。（我也喜欢始终拥有一个已知状态，所以我不介意对事物进行一些双重重置，以确保这一点。）其中一部分工作也包括重置所有玩家的`gameData`，这就是循环发挥作用的地方。

最后，发出`adminMessage`，告知管理员游戏已结束，作为确认。

至此，服务器端就完成了！

## 总结

在本章中，我们开始一起构建 RNTrivia 应用。具体来说，我们开发了等式中的服务器端。在这个过程中，您接触到了 Node，并了解了 Web Socket 和`socket.io`。在下一章中，我们将处理基于 React Native 的 RNTrivia 客户端，将其连接到服务器，并使这个应用从始至终完成它应该做的事情。