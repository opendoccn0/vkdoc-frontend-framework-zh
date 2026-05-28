# 文档排版

## Top-Level View 组件

在顶层 `View` 组件中（它有一些 margin 样式用于在四周留出空间），有一个包含标题的 `View`。这个 `View` 具有固定的高度，以帮助确保适当的间距。之后是另一个 `View`，其中包含一个 `Text` 组件。那里显示的文本来自 `message` 属性，该属性来自 Redux 控制的状态。最后，一个包含 `Button` 组件的 `View` 完成了整个布局。请注意，`onPress` 属性是一个空函数。React Native 要求提供 `onPress` 属性，但实际上无需执行任何操作；当 `Button` 被点击时，模态框会自动关闭，因此使用空函数。

这个组件也是已连接的，所以它有一个 `mapStateToProps()` 函数，并使用了 `connect()` 函数。属性映射为：`isVisible` 映射到 `modals.endGameVisible`，`message` 映射到 `modals.endGameMessage`。

## AdminModal.js

与 `EndGameModal` 类似，`AdminModal` 也非常简单，但由于有一些交互元素，所以需要多了解一些。从 `AdminModal.js` 文件中的 `StyleSheet` 开始，我们有：

```js
const styles = StyleSheet.create({
  outerContainer: { flex: 1, margin: 50, justifyContent: "center", alignItems: "center" },
  headingText: { fontSize: 40, fontWeight: "bold", margin: 50 },
  buttonContainer: { margin: 50 },
  currentStatusContainer: { margin: 50 },
  currentStatusText: { fontSize: 20, fontWeight: "bold", color: "red" }
});
```

与 `EndGameModal` 一样，这些都是简单的基础样式。之后是组件的实际代码，如下所示：

```js
class AdminModal extends React.Component {
  constructor(inProps) {
    super(inProps);
  }
  render() {
    return (
      <View>
        <View>
          <Text>Admin</Text>
        </View>
        <View>
          <Button onPress={() => { CoreCode.io.emit("adminNewGame", {}); }} />
        </View>
        <View>
          <Button onPress={() => { CoreCode.io.emit("adminNextQuestion", {}); }} />
        </View>
        <View>
          <Button onPress={() => { CoreCode.io.emit("adminEndGame", {}); }} />
        </View>
        <View>
          <Text>Current Status: {this.props.currentStatus}</Text>
        </View>
      </View>
    );
  }
}
```

本质上，这个模态框只是一个用于标题的 `Text` 组件，后面跟着三个 `Button`，每个按钮都位于 `View` 内，并通过样式确保它们之间有均匀的间距。（我们可不想因为按钮靠得太近而导致意外点击。）每个按钮都会向服务器发送一条 `socket.io` 消息，这些消息都不需要任何负载。按钮之后是另一个包含 `Text` 组件的 `View`。这里将显示服务器返回的任何消息。你可以在这里看到另一个示例，说明 `Text` 组件如何通过 `this.props.currentStatus` 引用从状态中获取值，这一切都归功于 `redux-react` 包将状态与 store 连接起来。

这个组件也是已连接的，所以它有一个 `mapStateToProps()` 函数，并使用了 `connect()` 函数。属性映射为：`isVisible` 映射到 `modals.adminVisible`，`currentStatus` 映射到 `modals.currentStatus`。

## AboutScreen.js

讨论了三个模态框之后，现在我们来介绍应用的屏幕，从最简单的 `AboutScreen` 开始。与模态框一样，我们先查看 `AboutScreen.js` 文件中的 `StyleSheet`。

```js
const styles = StyleSheet.create({
  outerContainer: { flex: 1, alignItems: "center", justifyContent: "center" },
  spacer: { flex: .2 },
  textContainer: { flex: .15, justifyContent: "center", alignItems: "center" },
  textTitle: { fontWeight: "bold", fontSize: 20 },
  textVersion: { fontWeight: "bold", fontSize: 18 },
  textSource: { fontWeight: "bold", fontSize: 16 },
  textAuthor: { fontWeight: "bold", fontSize: 14 }
});
```

这里有一点需要注意：在查看组件代码时，你会发现有六个 `View` 组件是应用了 `outerContainer` 样式的 `View` 的子组件。其中四个用于显示信息（标题、版本、来源和作者），另外两个不包含任何内容。你会发现这两个应用了 `spacer` 样式。当你将这六个 `View` 的 `flex` 值相加时（.2 + .15 + .15 + .15 + .15 + .2），你会发现总和为 1，正如预期的那样。使用 `flex` 这种方式，而不是使用 `padding`、`margin` 或固定高度，意味着此屏幕的内容会根据屏幕尺寸拉伸或收缩。诚然，你在 Restaurant Chooser 或此应用中看到的大多数其他屏幕也会在一定程度上做到这一点，但这是你第一次看到屏幕内容会根据屏幕尺寸*完全*扩展或收缩。换句话说，这是一个完全响应式的布局。并非总是可行或建议采用这样的布局。通常情况下，你会使用弹性项目和固定大小项目的某种组合，但当你能够做到这一点时（就像这个屏幕一样），这并非坏事。

接下来，让我们看看代码。

```js
export default class AboutScreen extends React.Component {
  constructor(inProps) {
    super(inProps);
  }
  render() {
    return (
      <View>
        <View style={styles.spacer}></View>
        <View><Text style={styles.textTitle}>RNTrivia (React Native Trivia)</Text></View>
        <View><Text style={styles.textVersion}>v1.0</Text></View>
        <View><Text style={styles.textSource}>Published in the Apress book Practical React Native Projects in 2018</Text></View>
        <View><Text style={styles.textAuthor}>By Frank W. Zammetti</Text></View>
        <View style={styles.spacer}></View>
      </View>
    );
  }
}
```

没错，正如所说，它只是一个包含六个子 `View` 组件的外部容器 `View`。除了第一个和最后一个（它们是间距 `View`）之外，每个都包含一个或多个组件。所有显示的信息都是硬编码的。这里不需要在状态中存储任何内容，所以它尽可能简洁明了。这个屏幕甚至不需要连接，所以这就是这次代码的全部内容。

## InfoScreen.js

接下来是 `InfoScreen`，如图 6-4 所示，位于 `InfoScreen.js` 文件中。

![images/467426_1_En_6_Chapter/467426_1_En_6_Fig4_HTML.jpg](img/467426_1_En_6_Fig4_HTML.jpg)

**图 6-4** 游戏信息屏幕

这又是一个相当简单的屏幕，就像 `AboutScreen` 一样，从 `StyleSheet` 开始。

```js
const styles = StyleSheet.create({
  outerContainer:
    { justifyContent: "center", marginTop: 50, marginLeft: 20, marginRight: 20 },
  identificationCardContainer: { height: 150, marginBottom: 20 },
  currentGameCardContainer: { height: 360 },
  headerText: { fontWeight: "bold", fontSize: 20, color: "red" },
  fieldContainer: { flexDirection: "row" },
  fieldLabel: { width: 100, fontWeight: "bold" },
  fieldSpacing: { marginBottom: 12 }
});
```

为了了解这些样式的用法，我们必须检查组件代码（即使样式没有太多新内容，代码中也有一些新东西）。

```js
class InfoScreen extends React.Component {
  constructor(inProps) {
    super(inProps);
  }
  render() {
    return (
      <View>
        <View>
          <Text>Identification</Text>
          <View><Text>Player Name</Text><Text>{this.props.playerName}</Text></View>
          <View><Text>Player ID</Text><Text>{this.props.playerID}</Text></View>
        </View>
      </View>
    );
  }
}
```

与其将代码全部堆在一个大清单里，我选择将其分段展示，在此稍作停顿，以便讨论其中的新内容。如你所见，`NativeBase` 在 React Native 原生功能的基础上提供了许多精美的组件。其中一些组件借鉴了某个移动平台的灵感，但它们在所有平台上都能正常工作。在这个模态框中，我们采用了一个源自 Android 的设计元素：`Card` 组件。

`Card` 这种隐喻在 Android 上很常见，用于区分不同的内容区块。本质上，它只是一个健壮的内容容器，本身不执行任何操作。NativeBase 的 `Card` 组件是一个灵活且可扩展的内容容器，支持页眉和页脚选项、各种类型的内容（实际上几乎任何内容都可以）、可选的上下文相关背景颜色以及丰富的显示选项。

不过，话虽如此，它最纯粹的形式主要就是一个带有阴影的盒子，使其在屏幕上略微凸起，并且能确保与其他卡片（如果有的话）之间保持适当的间距，无需你手动处理。这一切都不需要用到它的任何可选配置——这正是它在 RNTrivia 当前屏幕上的使用方式。

它从 `Card` 组件开始，嵌套在其中的至少有一个 `CardItem` 组件。如果只有一个 `CardItem`，那么它就是 `Card` 的内容。如果有多个 `CardItem`，则其中一个应带有 `header` 属性，使其成为页眉元素。同样，你也可以让一个 `CardItem` 带有 `footer` 属性，使其成为页脚。你仍然可以在页眉或页脚 `CardItem` 中放置几乎任何你喜欢的内容，但卡片组件会分别将它们渲染在顶部和底部，以符合其名称。

从第一个 `Card`（即身份卡）可以看出，我们包含了标识玩家的信息：他的/她的 `playerName` 和 `playerID`。每个信息都包含在一个应用了 `fieldContainer` 样式的 `View` 中，该样式启用了基于行的弹性布局，这样两个 `Text` 组件（一个用于字段标签，一个用于值）就能并排显示。值 `Text` 组件引用了某些属性（`playerName` 和 `playerID`），这些属性通过 `mapStateToProps()` 函数添加到组件中，因此 Redux 状态存储中的值会显示在其中。

现在，我可以讨论剩下的代码了，这部分其实只是对刚刚解释过的内容进行重复，只是多了几个字段。

```
Current Game

Asked
{this.props.asked}

Answered
{this.props.answered}

Points
{this.props.points}

Right
{this.props.right}

Wrong
{this.props.wrong}

Total Time
{this.props.totalTime}

Slowest
{this.props.slowest}

Fastest
{this.props.fastest}

Average
{this.props.average}

);
}
}
```

看到了吗？这仅仅是另一个 `Card`，这次包含九个字段，所有数据都来自状态树的 `gameData` 分支，并向用户传达有关当前游戏的信息。

请注意，字段容器上应用了多种样式：正如所料，应用了 `fieldContainer` 样式，并且除最后一个字段外，所有字段都应用了 `fieldSpacing` 样式。看看 `fieldSpacing` 样式，它只包含一个 `marginBottom` 属性。因此，将其应用到每个字段上，可以在字段之间留出一些空间，当然，最后一个字段不需要这样做。

这个组件也是连接（connected）的，因此它有一个 `mapStateToProps()` 函数，并使用了 `connect()` 函数。属性映射关系为：`playerName` 映射到 `playerInfo.name`，`playerID` 映射到 `playerInfo.id`，`asked` 映射到 `gameData.asked`，`answered` 映射到 `gameData.answered`，`points` 映射到 `gameData.points`，`right` 映射到 `gameData.right`，`wrong` 映射到 `gameData.wrong`，`totalTime` 映射到 `gameData.totalTime`，`slowest` 映射到 `gameData.slowest`，`fastest` 映射到 `gameData.fastest`，`average` 映射到 `gameData.average`。

## GameScreen.js

现在，我们继续看这三个屏幕中的最后一个，你知道的，这个屏幕实际上由三个子屏幕组成。不过，`GameScreen.js` 是这三个子屏幕的父组件，其源代码非常简短。

```js
export default createSwitchNavigator(
{
GameHomeScreen : { screen : GameHomeScreen },
GameLeaderboardScreen : { screen : GameLeaderboardScreen },
GameQuestionScreen : { screen : GameQuestionScreen }
},
{ headerMode : "none", initialRouteName : "GameHomeScreen" }
);
```

这里，我们遇到了一个新的 React Navigation 导航器。`SwitchNavigator` 在大多数方面与 `StackNavigator` 类似，因为它也用于管理一组屏幕，且一次只显示一个屏幕。两者主要区别在于，使用 `StackNavigator` 时，每次导航到新屏幕都会将该屏幕置于栈顶，但用户浏览屏幕的历史记录会被保留。这样，用户可以通过 `StackNavigator` 内部机制轻松返回，只需将每个屏幕从栈中弹出即可。当然，如果你像我之前在 Restaurant Chooser 中那样禁用返回按钮，那么两者之间的区别基本上可以忽略不计。`SwitchNavigator` 不维护这样的栈，因此没有可供回溯的导航历史。

除了这个区别，它们的功能相同，更重要的是，配置方式也相同，正如这里的代码所示，因为它与 Restaurant Chooser 中 `StackNavigator` 的配置几乎一模一样。注意，`initialRouteName` 指定了 `GameHomeScreen`（三个子屏幕之一）为初始显示的屏幕，接下来我们将审查这部分代码。

## GameScreen-Home.js

## GameScreen-Home.js

`GameScreen-Home.js` 文件中的 `GameHomeScreen` 是一个非常简单的屏幕，仅包含一个徽标，可以说是用户启动应用时的“着陆点”（但如果游戏正在进行中，用户会立即被导航到排行榜屏幕，不过那是稍后的事情）。代码从一个单独的样式定义开始。

```javascript
const styles = StyleSheet.create({
outerContainer : { flex : 1, alignItems : "center", justifyContent : "center" }
});
```

唯一的目标是确保应用了此样式的容器内的子元素在垂直和水平方向上都居中，并且按照我们的惯例，这个容器要填满整个屏幕。

之后的组件代码非常直观。

```jsx
export default class GameHomeScreen extends React.Component {
constructor(inProps) {
super(inProps);
CoreCode.mainNavigator = inProps.navigation;
}
render() {
return (

);
}
}
```

在构造函数中，除了常规的 `super()` 调用，我们还设置了一个稍后会用到的内容：即存储一个指向管理此屏幕的导航器的引用。当代码需要自动从一个屏幕导航到另一个屏幕时，这将变得非常重要。只有当你拥有导航器的引用时才能实现自动导航，而你在组件代码内部就能获得该引用，因为它由 React Navigation 自动作为 `navigation` 属性传递。因此，我们将这个引用存储在 `CoreCode` 对象上（这将是我们在本章中查看的最后一点代码），从而使它能在组件代码外部使用，这正是它所需要的——你很快就会明白。

除此之外，如前所述，这个屏幕只是 `View` 容器内的一个徽标，并应用了 `outerContainer` 样式。当代码 *确实* 像解释的那样简单时，你难道不喜欢这种感觉吗？反正我知道我喜欢。

## GameScreen-Leaderboard.js

排行榜屏幕位于 `GameScreen-Leaderboard.js` 文件中，是三个游戏子屏幕中的第二个。和往常一样，它从一个 `StyleSheet` 定义开始。

```javascript
const styles = StyleSheet.create({
  outerContainer: {
    flex: 1,
    alignItems: "stretch",
    justifyContent: "center",
    marginTop: 50,
  },
  headingContainer: {
    height: 150,
    justifyContent: "center",
    alignSelf: "center",
  },
  headingText: { fontSize: 34, fontWeight: "bold" },
  listContainer: {
    flex: 0.6,
    marginLeft: 20,
    marginRight: 20,
    marginBottom: 40,
    borderColor: "silver",
    borderWidth: 2,
    padding: 10,
  },
  awaitingQuestionContainer: { flex: 0.4 },
  awaitingQuestionWebView: { backgroundColor: "transparent" },
});
```

这个屏幕的整体结构包含三个主要部分：头部区域、列表区域（显示排行榜本身），以及一段提示玩家等待问题的文本区域。这就是 `headingContainer`、`listContainer` 和 `awaitingQuestionContainer` 样式发挥作用的地方，因为这些样式对应着这三个部分的容器 `View` 组件，你可以看到它们的 `flex` 值加起来正好等于 1（其中 `headingContainer` 使用了固定的高度）。至于设置了 `backgroundColor` 为 `transparent` 的 `awaitingQuestionWebView`，我会在看过组件代码之后再回来讨论（同样，我认为按这个顺序讲解会更容易理解）。

在 `StyleSheet` 和组件代码之间还有一段代码，但我打算先跳过它，因为我认为先看到组件代码会更容易理解。

```jsx
class GameLeaderboardScreen extends React.Component {
  constructor(inProps) {
    super(inProps);
  }
  render() {
    return (
      <View style={styles.outerContainer}>
        <View style={styles.headingContainer}>
          <Text style={styles.headingText}>当前排行榜</Text>
        </View>
        <View style={styles.listContainer}>
          <FlatList
            data={this.props.listData}
            keyExtractor={(inItem) => inItem.playerID}
            renderItem={({ item }) => {
              return (
                <View>
                  <View>
                    <Text>
                      {item.playerName}
                      {store.getState().playerInfo.id === item.playerID
                        ? " (你)"
                        : ""}
                    </Text>
                  </View>
                  <View>
                    <Text>{item.points} 分</Text>
                  </View>
                </View>
              );
            }}
          />
        </View>
        <View style={styles.awaitingQuestionContainer}>
          <WebView
            style={styles.awaitingQuestionWebView}
            source={{ html: awaitingQuestionHTML }}
          />
        </View>
      </View>
    );
  }
}
```

好的，我们看到了外层 `View` 使用了 `outerContainer` 样式，和往常一样。接下来是一个应用了 `headingContainer` 样式的 `View`，这是三个部分中的第一个，里面是一个使用了 `headingText` 样式的 `Text` 组件。到目前为止都很简单。

接着是一个用于容纳 `FlatList`（即排行榜本身）的 `View` 容器。数据来自我们的 Redux 存储，通过稍后定义的 `mapStateToProps()` 函数传递到 `listData` 属性中。请注意，这里使用了 `keyExtractor` 属性，并将 `playerID` 作为列表中每个项目的唯一键，这避免了 React Native 关于缺少键的警告，尽管在这里我们并不需要键。`renderItem` 属性渲染了一个 `View`，该 `View` 横跨屏幕宽度，用于列表中的每一个项目，而在这个 `View` 内部还有两个 `View` 组件，一个用于显示玩家姓名，另一个用于显示其当前得分。如果该玩家恰好是用户本人（显然其中一位会是），则在玩家姓名后附加“（你）”文本。请注意，这里直接引用了 `store.getState().playerInfo.id` 来进行检查。我这样做只是为了展示这种可能性，但在实践中，更好的做法是先将其映射到一个属性，然后再通过属性访问。

### WebView 组件与 HTML 内容

在列表之后，是第三个 `View` 容器，其中包含一个 `WebView` 组件。我们可以用这个组件来显示任意的 HTML。这里使用它的原因是，我可以向用户显示一条消息，告诉她正在等待问题，并让它带有旋转动画。通过 `WebView`，你可以从网络加载内容，或者从文件系统加载，也可以像这里这样直接传入 HTML，而这里传入的 HTML 如下：

```javascript
const awaitingQuestionHTML = `
  ${awaitingQuestionSpinStyles}
  <div class="spinText">正在等待问题</div>
`;
```

如你所见，这其实只是一个 HTML 片段：一个 `<style>` 部分，通过字符串插值将 `awaitingQuestionSpinStyles` 插入其中，然后是一个包含实际文本并应用了 `spinText` 样式类的 `<div>`。这个样式类的内容如下：

```javascript
const awaitingQuestionSpinStyles = `
  .spinText {
    animation-name: spin, depth;
    animation-timing-function: linear;
    animation-iteration-count: infinite;
    animation-duration: 3s;
    text-align: center;
    font-weight: bold;
    color: red;
    font-size: 24pt;
    padding-top: 100px;
  }
  @keyframes spin {
    from { transform: rotateY(0deg); }
    to { transform: rotateY(-360deg); }
  }
  @keyframes depth {
    0 { text-shadow: 0 0 black; }
    25% { text-shadow: 1px 0 black, 2px 0 black, 3px 0 black, 4px 0 black, 5px 0 black; }
    50% { text-shadow: 0 0 black; }
    75% { text-shadow: -1px 0 black, -2px 0 black, -3px 0 black, -4px 0 black, -5px 0 black; }
    100% { text-shadow: 0 0 black; }
  }
`;
```

所有这些的结果是，你有一个应用了 `awaitingQuestionWebView` 样式的 `WebView`，这使得它的背景透明，这实际上意味着你只能看到它内部的内容。（如果不应用这个样式，`WebView` 会遮挡住它底下的内容，看起来又丑又不连贯。）然后，其中显示的 HTML 利用一些 CSS 动画和变换来使文本旋转。这可能不是实现此功能的唯一方法，甚至可能不是最好的方法，但它确实展示了如何以一种有趣的方式使用 `WebView` 组件。如果你在使用 React Native 时遇到困难，感觉想实现的功能很麻烦，但用纯 HTML 却很容易实现，那么这就是一种方法——你可以直接将纯 HTML 混入你的应用程序，并释放 HTML 和 CSS 的全部威力。当然，你必须记住，你在那里做的任何操作本质上都是一个独立的视图，有点像 HTML 里的 `<iframe>` 标签，所以你必须认识到它的局限性（比如 `WebView` 内部的内容无法感知 React Native，反之亦然），以及始终要考虑的性能问题。不过，对于像这样的情况，它运行得很好。

这个组件也是经过连接的，因此它有一个 `mapStateToProps()` 函数，并使用了 `connect()` 函数。属性映射是 `listData` 映射到 `leaderboard.listData`，实际上，这个组件就这些。

### GameScreen-Question.js

三个游戏子屏幕中的最后一个是问题屏幕，玩家在这里看到当前问题并进行回答。这段代码位于 `GameScreen-Question.js` 文件中，并以一个 `StyleSheet` 定义开始。

```javascript
const styles = StyleSheet.create({
  outerContainer: {
    flex: 1,
    alignItems: "stretch",
    justifyContent: "center",
    marginTop: 50,
    marginLeft: 20,
    marginRight: 20,
  },
  questionContainer: {
    flex: 0.2,
    justifyContent: "center",
    alignSelf: "center",
  },
  answerButtonsContainer: {
    flex: 0.8,
    alignItems: "center",
    justifyContent: "center",
  },
  submitButtonContainer: {
    justifyContent: "center",
    height: 140,
  },
  question: {
    fontWeight: "bold",
    fontSize: 26,
    color: "red",
    textAlign: "center",
  },
  answerButton: { marginTop: 20 },
  buttonText: { fontWeight: "bold", color: "white" },
});
```

在这个屏幕上，我们有三个主要部分：显示问题的 `View`（使用 `questionContainer` 样式）、放置六个答案按钮的 `View`（使用 `answerButtonsContainer` 样式），以及底部的“提交答案”按钮（使用 `submitButtonContainer` 样式）。前两个 `View` 容器分别使用了 0.2 和 0.8 的 flex 值，而按钮所在的容器使用了固定的高度。

接下来是组件代码，为了更清楚地解释，我会将其分成几部分，首先看这部分：

```jsx
class GameQuestionScreen extends React.Component {
  constructor(inProps) {
    super(inProps);
  }
  render() {
    return (
      <View style={styles.outerContainer}>
        <View style={styles.questionContainer}>
          <Text style={styles.question}>{this.props.question}</Text>
        </View>
        <View style={styles.answerButtonsContainer}>
          <TouchableOpacity
            style={styles.answerButton}
            onPress={() => {
              store.dispatch(answerButtonHighlight(0));
            }}
          >
            <Text style={styles.buttonText}>
              {this.props.answerButtonLabels[0]}
            </Text>
          </TouchableOpacity>
          {/* ... */}
```

首先介绍的是应用了 `outerContainer` 样式的 `View` 组件，一如既往。其内部是用于显示问题的 `View` 组件。请注意这里使用了 `RNText`。如前所述，这只是一个 `React Native Text` 组件，但由于该组件也将使用 NativeBase 的 `Text` 组件，如果不进行别名处理就会产生命名冲突，所以我选择将 React Native 版本进行别名处理，具体原因并无特殊之处。问题内容当然是通过 `question` 属性从状态仓库中映射而来的。

# 问答应用组件与核心代码解析

## 问题View之后的组件结构

问题`View`之后，是包含六个答案按钮的`View`组件。我省略了其余五个按钮，因为它们与第一个按钮完全相同，只是使用的数组索引不同（每个按钮的索引依次递增），以及传递给`answerButtonHighlight()`动作函数的参数不同。每个按钮都是 NativeBase 的`Button`组件，而非 React Native 的`Button`（因为 NativeBase 版本提供了一些有用的额外特性）。按钮使用了`full`属性，确保其能横向撑满父容器，在此场景下即占满整个屏幕宽度。每个按钮都应用了`answerButtonStyle`样式，该样式为每个按钮上方添加了间距，使其能整齐分隔。

现在进入有趣的部分。每个按钮都有`primary`和`danger`这两个属性，它们决定了按钮的外观。当`primary`为`true`时，按钮背景为蓝色。当`danger`为`true`时，按钮背景为红色。请注意，这些属性的值来源于`answerButtonPrimary`和`answerButtonDanger`属性，而您已经看到这些属性在状态中是数组，这些属性正是映射到这些数组的。这样做的原因是：当用户点击其中一个按钮时，我们希望该按钮变为红色，而其他所有按钮保持蓝色。这意味着，我们希望`answerButtonPrimary`数组中的所有元素都为`true`，而在`answerButtonDanger`数组中，除了与点击按钮对应的元素外，其他所有元素都为`false`。由于这些属性与状态绑定，当我们改变状态中的值时，屏幕上按钮的外观也会随之改变。您可以看到`onPress`属性触发了一条消息，可以推断该消息会按照上述逻辑修改数组，您将在后续关于`CoreCode`的章节中看到这一点。`Button`组件内部的`Text`组件这次是 NativeBase 的`Text`组件。之所以使用它们而非 React Native 的`Text`组件，是因为 NativeBase 文档建议我们始终将`Text`组件与`Button`组件搭配使用。（文档中并未给出这样做的理由，但我何必质疑呢？）

六个按钮之后是“提交答案”（Submit Answer）按钮。

```jsx
{
  if (store.getState().question.selectedAnswer === -1) {
    Alert.alert("D'oh!", "Please select an answer",
      [{ text: "OK" }], { cancelable: false }
    );
  } else {
    CoreCode.io.emit("submitAnswer", {
      playerID: store.getState().playerInfo.id,
      answer: store.getState().question.answerButtonLabels[
        store.getState().question.selectedAnswer
      ]
    });
  }
}
>
Submit Answer
```

对于这个按钮，我使用了`block`属性，使其外观与答案按钮略有不同，并使用`success`属性，使按钮变为绿色。`onPress`处理函数首先检查`question.selectedAnswer`状态属性（该属性由答案按钮的`onPress`处理函数中的`dispatch()`调用设置）是否不等于 -1（这是我们定义的“未选择答案”的值）。如果是，则显示一个`Alert`消息。否则，向服务器发送`submitAnswer`消息，以指示所选答案。`playerID`与所选答案一起发送给服务器。请注意，发送的是文本形式的答案本身，而不是存储在`selectedAnswer`中的数字，因此我们通过状态中的`question.answerButtonLabels`数组来获取它。

该组件也是连接的，因此它有一个`mapStateToProps()`函数，并使用了`connect()`函数。属性映射如下：`answerButtonPrimary`映射到`question.answerButtonPrimary`，`answerButtonDanger`映射到`question.answerButtonDanger`，`answerButtonLabels`映射到`question.answerButtonLabel`，`question`映射到`question.currentQuestion`。

## 深入核心：CoreCode.js

### 架构设计思考

让我们先谈谈架构。当我开始编写这个应用时，很快就发现有些代码不应该（甚至可能无法）存在于单个 React Native 组件内部。我面临一个选择：是把所有代码都放在某个公共位置，让组件直接调用，还是稍微分散一下，一部分放在中心位置，一部分放在组件中？

例如，当我有一个`Button`组件时，它自然会有一个`onPress`事件处理函数（否则它就不能算是一个真正的`Button`，对吧？）。响应该事件而执行的代码应该放在哪里？到目前为止，您看到它们被直接“内联”在`onPress`属性中。一些开发者认为这恰恰是正确的做法，因为 React Native（和 React 一样）是基于组件的，组件应该是自包含、独立的。另一些开发者则认为应该尝试将展示代码与动作代码分离，因此应该有一个包含方法的对象，然后让`onPress`属性引用那个方法。

还有一种折中方案认为，由于组件本身就是一个 JavaScript 模块，您可以将一个“裸”函数放在同一个源文件中，但不内联在组件标记中，然后在组件标记中引用它。关键是所有这些方法都可行，且各有优劣。一个中心位置提供了清晰的分离，这在组件化时代之前曾是努力追求的目标。既然我们现在身处组件化世界，这个目标或许已不再有效。架构是不是很有趣？

最终，我组织代码的方式基于这样一个理解：从概念上讲，代码分为两种类型：响应用户交互的代码和不响应用户交互的代码。这当然有些过度简化，有些情况会模棱两可，但作为总体设计原则，它是有效的。基于这一原则，决策就变得相对容易了。任何代表用户交互的代码都放在组件代码中（并且，作为惯例，我倾向于将其内联在组件标记中，除非我知道它会是被共享的代码，在这种情况下，我会在模块内将其做成一个独立函数）。任何我无法归类为用户交互的代码都会放在一个我称之为`CoreCode`的中心对象中。

### CoreCode对象定义

这个`CoreCode`对象只是一个普通的 JavaScript 对象。由于我知道它始终只有一个规范的实例，所以我采用了单例模式，而不是将其定义为一个类。它开始时只是简单地定义了一些属性。

```javascript
const CoreCode = {
  serverIP: "127.0.0.1",
  io: null,
  mainNavigator: null,
```

`serverIP`是服务器的 IP 地址。你需要根据环境适当更新这个值（`127.0.0.1` 回环地址是不行的，除非你能让 React Native 应用在相同机器上原生运行——如果你找到方法，请告诉我，因为那会非常棒）。`io`属性是对 `socket.io` 客户端的引用，它会在稍后创建。`mainNavigator`是对应用主导航器的引用，你已经在游戏屏幕主页子屏幕的构造函数中看到这个引用的赋值。

该对象中第一个遇到的函数是 `startup()`，正如你记得的那样，它是 `NamePromptModal` 上 `Button` 的 `onPress` 属性所引用的函数。（所以，这里有一个例子，我在某种程度上打破了自己的组织规则，但这只是因为这段代码确实越界了。）

```javascript
startup : () => {
if (!store.getState().modals.isAdmin &&
(store.getState().playerInfo.name == null ||
store.getState().playerInfo.name.trim() === "" ||
store.getState().playerInfo.name.length === 1)
) {
return;
}
store.dispatch(showHideModal("namePrompt", false));
CoreCode.io = io(`http://${CoreCode.serverIP}`);
if (store.getState().modals.isAdmin) {
CoreCode.io.on("connected", function() { console.log("ADMIN CONNECTED"); });
CoreCode.io.on("adminMessage", CoreCode.adminMessage);
store.dispatch(showHideModal("admin", true));
} else {
CoreCode.io.on("connected", CoreCode.connected);
CoreCode.io.on("validatePlayer", CoreCode.validatePlayer);
CoreCode.io.on("newGame", CoreCode.newGame);
CoreCode.io.on("nextQuestion", CoreCode.nextQuestion);
CoreCode.io.on("answerOutcome", CoreCode.answerOutcome);
CoreCode.io.on("endGame", CoreCode.endGame);
}
},
```

这里的任务首先是确保：如果用户未声明自己是管理员，则必须输入一个名称，且该名称长度超过一个字符。`Ed` 是我能想到的最短真实姓名，所以如果有人恰好名字只有一个字母，我深表歉意，但在相信之前，我得看看你的出生证明。

确认完成后，通过派发 `showHideModal()` 动作函数返回的消息，隐藏 `NamePromptModal`。

完成这些后，就该创建由 `io` 属性引用的 `socket.io` 对象了。这需要之前的 `serverIP` 地址，并且请注意，你必须同时指定协议，使其成为一个合法的 URL，否则连接将无法工作。对象创建后，就该连接消息处理函数了，但具体连接哪些函数取决于用户是否是管理员。如果是管理员，只需关注 `connected` 消息和 `adminMessage`。对于玩家，代码需要响应 `connected`、`validatePlayer`、`newGame`、`nextQuestion`、`answerOutcome` 和 `endGame` 消息。所有处理函数都是 `CoreCode` 对象的方法，因此本节剩余内容将查看这些函数，从 `connected` 开始。

```javascript
connected : function(inData) {
CoreCode.io.emit("validatePlayer", {
playerName : store.getState().playerInfo.name
});
},
```

一旦客户端与服务器连接成功，服务器会发出 `connected` 消息，此时客户端发出 `validatePlayer` 消息，将玩家名称传给服务器。然后服务器进行验证（正如你在上一章所见），并向客户端发出 `validatePlayer` 消息，处理方式如下：

```javascript
validatePlayer : function(inData) {
store.dispatch(setPlayerID(inData.playerID));
if (inData.inProgress) {
inData.gameData.asked = inData.asked;
store.dispatch(setGameData(inData.gameData));
store.dispatch(updateLeadboard(inData.leaderboard));
CoreCode.mainNavigator.navigate("GameLeaderboardScreen");
}
},
```

首先，将服务器返回的 `playerID` 存储到状态中，然后检查游戏是否正在进行。如果没有游戏在进行，用户当前应该看到游戏 ➤ 主页屏幕，等待新游戏开始。（记住：这是 `SwitchNavigator` 的默认路由，所以此时它是可见的。）如果游戏在进行，则将已提问问题的计数转移到 `inData` 对象上的 `gameData` 对象中，因为后续在信息屏幕上显示时需要它，但此时它还不存在。同时，将游戏数据派发到 store，服务器发送的当前排行榜数据也是如此。最后，你可以看到为什么需要获取主导航器的引用：以便可以调用 `navigate()`，将用户导航到游戏 ➤ 排行榜屏幕。

此时，应用已经处于所需的任意初始状态。其余消息处理函数处理其他可能随时到达的消息，从 `newGame` 消息处理函数开始。

```javascript
newGame : function(inData) {
store.dispatch(showHideModal("endGame", false));
inData.gameData.asked = inData.asked;
store.dispatch(setGameData(inData.gameData));
store.dispatch(updateLeadboard(inData.leaderboard));
CoreCode.mainNavigator.navigate("GameLeaderboardScreen");
},
```

当新游戏开始时，我们知道用户要么在游戏 ➤ 主页屏幕，要么在游戏 ➤ 排行榜屏幕；如果用户在后者，则可能正显示游戏结束弹窗。因此，我们首先派发一个状态更新来隐藏该弹窗。接下来，像在 `validatePlayer` 中那样转移 `asked` 计数（尽管我们知道此时它将是 0）。然后，我们需要在 store 中设置游戏数据和初始排行榜数据，因此两次 `dispatch()` 调用处理了这些。最后，必须显示游戏 ➤ 排行榜屏幕。对 `mainNavigator` 引用调用 `navigate()` 来完成此操作。现在用户已经到了需要的位置，状态完好且崭新，等待问题出现。

当管理员指示该出下一道题时，服务器发出 `nextQuestion` 消息，由以下方法处理：

```javascript
nextQuestion : function(inData) {
store.dispatch(answerButtonHighlight(-1));
store.dispatch(setQuestion(inData.question));
for (let i = 0; i < 6; i++) {
store.dispatch(updateAnswerButtonLabel(i, inData.answers[i]));
}
store.dispatch(resetAllButtons());
CoreCode.mainNavigator.navigate("GameQuestionScreen");
},
```

当收到此消息时，应用需要显示题目和六个可能的答案，同时确保按钮状态设置正确（即没有任何按钮被高亮）。随后需显示游戏➤题目界面。因此，我们首先向状态派发两个更新：第一个使用 `answerButtonHighlight()` 动作函数，并传入值 `-1`。如您之前所见，这是一个特殊值，通知 reducer 不需要高亮任何按钮，因此它会将 `answerButtonPrimary` 数组的所有元素设为 `true`，并将 `answerButtonDanger` 数组的所有元素设为 `false`。

接下来需要更新每个按钮的标签。这需要派发 `updateAnswerButtonLabel()` 动作，传入要更新的按钮索引及其标签。之后派发 `resetAllButtons()` 动作。如果您仔细观察，会发现这很奇怪，因为比较这两个动作对应的 reducer 所执行的操作时，会发现它们本质上是相同的。我遇到的问题是，除非我第二次更新所有按钮的类型，否则按钮标签不会在屏幕上更新。老实说，我不确定原因，这很可能只是 `NativeBase` 的一个 bug。简单的做法是执行两次，但我不想再次使用 `answerButtonHighlight()`，而是认为为其创建一个独立动作更合理。这样一来，如果后续更新使其按预期工作，我可以直接删除这个 hack 式的派发动作及其在 reducer 中的对应 case，而不影响其他代码。

无论如何，代码需要处理的下一个消息是 `answerOutcome`（答案结果）消息，该消息由服务器在客户端发送当前题目的答案后发出。

```
answerOutcome : function(inData) {
let msg = "抱歉！答案不正确 :(";
let type = "danger";
if (inData.correct) {
msg = "太棒了！你答对了 :)";
type = "success";
}
inData.gameData.asked = inData.asked;
store.dispatch(setGameData(inData.gameData));
store.dispatch(updateLeadboard(inData.leaderboard));
CoreCode.mainNavigator.navigate("GameLeaderboardScreen");
Toast.show({ text: msg, buttonText : "确定", type : type, duration : 3000 });
Vibration.vibrate(1000);
},
```

代码首先假设用户答错了，因为好的代码往往持悲观态度。但如果服务器返回的 `inData.correct` 为 `true`，则消息和 `type` 会相应改变。与所有其他消息一样，`asked` 被复制到 `gameData` 中，游戏数据（显示在信息界面上）和排行榜数据（显示在游戏➤排行榜界面上）被派发到 `store`。然后导航到游戏➤排行榜界面。接着使用 NativeBase 的 `Toast` 组件，显示一条用于提示正确或错误的 toast 消息，并利用 `type` 使其显示为绿色（正确）或红色（错误）。最后，使用 `React Native Vibration` API 让设备震动。

我们只剩下两个方法需要检查，并且只有一个与玩家相关的方法，即下一个方法，它与 `endGame` 消息关联。

```
endGame : function(inData) {
inData.gameData.asked = inData.asked;
store.dispatch(setGameData(inData.gameData));
store.dispatch(updateLeadboard(inData.leaderboard));
CoreCode.mainNavigator.navigate("GameLeaderboardScreen");
if (inData.leaderboard[0].playerID === store.getState().playerInfo.id) {
store.dispatch(setEndGameMessage("恭喜！你是赢家！"));
store.dispatch(showHideModal("endGame", true));
} else {
let place = "";
let index = inData.leaderboard.findIndex((inPlayer) =>
inPlayer.playerID === CoreCode.playerID);
index++;
const j = index % 10;
const k = index % 100;
if (j === 1 && k !== 11) {
place = `${index}st`;
} else if (j === 2 && k !== 12) {
place = `${index}nd`;
} else if (j === 3 && k !== 13) {
place = `${index}rd`;
} else {
place = `${index}th`;
}
store.dispatch(setEndGameMessage(
`抱歉，你没有获胜。你最终排名第${place}位。`)
);
store.dispatch(showHideModal("endGame", true));
}
},
```

游戏结束时，我们有两个主要任务：显示最终的游戏数据和排行榜，并告知用户是否获胜（若未获胜，则显示其最终名次）。前四行代码与之前看到的处理程序类似，最终将用户导航到游戏➤排行榜界面，并显示最终的排行榜数据。之后，我们根据 ID 判断排行榜中的第一位玩家是否为当前玩家。如果是，则显示 `EndGameModal`（结束游戏模态框），并附带适当的祝贺消息。如果玩家未获胜，则需要显示一条消息告知其最终名次。他在数组中的索引即为他的最终排名，基于此，我们需要附加合适后缀：“st”、“nd”、“rd”或“th”，以适合该数值。确定后，显示 `EndGameModal`，但这次带有“抱歉”消息。

检查完所有与玩家相关的消息处理程序后，`CoreCode` 对象上只剩下一个方法，用于处理 `adminMessage` 消息。

```
adminMessage : function(inData) {
store.dispatch(setCurrentStatus(inData.msg));
}
```

没错，仅此而已！服务器返回的消息被派发到 `store`，用作 `AdminModal` 底部 `Text` 组件的值。至此，我们完成了对三个应用中的第二个应用的剖析。希望您从中学到了很多，并乐在其中。

## 总结

在本章和第 5 章中，我们共同构建了一个精巧的小应用，它展示了几个新概念，包括平台切换、React Native、NativeBase 和 React Navigation 中的几个新组件、使用 Redux 进行状态管理，当然还有与服务器的实时通信。虽然在这两章中我大量使用了“游戏”这个词，但我并不认为这个应用本身是一个游戏，尽管它应该很有趣。话虽如此，React Native 非常适合编写真正的游戏，这正是接下来的两章将涵盖的内容。准备好，因为欢乐时光即将到来！

7. 欢乐时刻：一个 React Native 游戏，第 1 部分