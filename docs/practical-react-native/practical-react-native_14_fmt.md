# 6. React Native 问答游戏，第二部分

在上一章中，我们构建了 RNTrivia 的服务器端。那项任务甚至没有涉及 React Native，但这种情况即将改变。现在是时候构建等式的客户端部分了，也就是我们的 React Native RNTrivia 应用。

虽然应用本身的代码比服务器端要多，但都没有什么复杂性。这是因为服务器承担了大部分繁重的工作。然而，相对简单的好处之一是，它让我有机会介绍一些新概念，而不会让您感到不知所措。

不过，在进入实际代码之前，让我们先看看这个应用是如何为 React Native 和 Expo 配置的。

## 应用结构和整体设计

首先，我们来谈谈 RNTrivia 的整体结构。这包含两种形式：文件系统上源代码的布局（主要是目录结构）以及应用在屏幕等方面的设计。我先讨论前者。

### 源码布局

服务器端代码的结构很简单：在单个目录中只有单个源文件（不包括“支持”文件，如`package.json`）。然而，客户端代码的结构要复杂一些，如图 6-1 所示。

![../images/467426_1_En_6_Chapter/467426_1_En_6_Fig1_HTML.jpg](img/467426_1_En_6_Fig1_HTML.jpg)

**图 6-1** RNTrivia 客户端应用目录结构

在根目录中，你会看到一些常见的文件：`App.js`作为主要入口点，`app.json`用于向 Expo 描述应用，`package.json`（及其配套的`package-lock.json`）用于依赖管理（以及 NPM 和打包的配置），`README.md`（由`react-native-create-app`生成，虽然对我们这里的目的并不重要），以及一些隐藏文件，它们包含 Expo 和 React Native 使用的各种工具的配置。你还会注意到一个`CoreCode.js`文件，顾名思义，这就是应用程序“核心”代码所在的地方（正如你很快会看到的，在这个应用中，`App.js`非常精简，甚至比 Restaurant Chooser 还要精简）。

在根目录之外，你会看到一些子目录。`images`目录，就像在 Restaurant Chooser 中一样，是存储应用所需任何图像的地方。对于这个应用，我把所有图像都放在那里，包括应用的图标和启动屏幕图像。我建议尽量保持根目录的整洁，所以在我看来，这种布局比 Restaurant Chooser 的布局更好，后者将图标和启动屏幕图像都放在了根目录。你还会在那里找到三个图标图像，用于作为我们主要导航模型的标签（至少对于 iOS 是这样，不过我先不展开说了）。

然后有一个`components`目录，同样与 Restaurant Chooser 类似，所有 React Native 组件代码都放在这里。然而，与 Restaurant Chooser 不同的是，所有代码都在这里。屏幕组件并没有拆分到它们自己的目录中，但这里有一个更深的目录结构，我们现在需要讨论一下。

在 Restaurant Chooser 中，你会记得 iOS 和 Android 之间没有太多区别——没有太多针对任一平台的代码——而那些存在的差异则通过`Platform` API 以及 React Native 和 Expo 提供的一些设备信息值来处理。对于一个简单的应用来说，这通常就足够了，因为它在两个平台上的外观、感觉和功能几乎完全相同，所以没有必要分支任何代码。但是，如果你希望应用的布局，甚至可能其功能，在两个平台之间出现更显著的不同呢？如果你觉得使用`Platform` API 在代码路径之间进行分支会需要一大堆条件逻辑，这会变得单调乏味，那你完全正确。尤其是在应用需要在两个平台之间采用不同导航模型的情况下（通常是为了遵循每个平台的应用设计指南），你可能想要一个更好的方法，而事实证明确实存在。

假设你有一个组件，叫它`MyComponent`，它位于文件`MyComponent.js`中。那么，你在某个源文件中使用它时，会这样：

```javascript
import MyComponent from "./MyComponent";
```

现在，假设你必须让`MyComponent`在 iOS 上的外观与在 Android 上截然不同。与其在该代码中引入任何分支逻辑，不如创建一个`MyComponent.js`的副本，命名为`MyComponent.android.js`，然后将原始文件重命名为`MyComponent.ios.js`，你猜会发生什么？当 React Native 打包器为你的应用创建 JavaScript 包时，它会根据你的应用运行在哪个平台，自动选择合适的文件。现在，在这两个文件中，你不需要做任何特殊处理，只需像编写任何其他组件那样编写一个组件，但针对每个平台进行了特定化。当应用构建时，将会使用正确的版本。很酷，对吧？

对于 RNTrivia，我很早就决定，我想要使用与 Restaurant Chooser 相同的标签导航模型，但仅限 iOS。对于 Android，我想使用导航抽屉（就是从屏幕侧面滑动以显示导航菜单的那种），因为这在 Android 上更常见。虽然两种导航模型都可以在任何操作系统上工作，但在每个平台上使用更常见的模型能为用户提供更原生的体验，而这种自动选择源文件的方法正是干净地实现这一点的妙招。

因此，你会发现`components`目录中有四个相关的文件：`MainLayout.android.js`、`MainLayout.ios.js`、`MainNav.android.js`和`MainNav.ios.js`。我们稍后会看到这些文件，但作为预览，`MainLayout*`文件将是应用的顶级组件，每个平台之间会有一些差异，并且它们会使用`MainNav*`文件，打包器会确保每个文件使用正确的版本，我们除了正确命名文件之外，无需做任何其他事情。你可以根据需要使用这种切换机制，它唯一的“成本”就是使用特定的文件名（请注意，导入语句不指定平台；这是它的另一个关键部分）。

一旦你引入了针对不同平台使用不同组件的概念，你可能就会想将两个平台共享的组件分开，这就是我所做的，通过引入`shared`目录。React Native 和 Expo 都没有要求这样做，但这合乎情理。在 RNTrivia 的例子中，除了`MainLayout*`和`MainNav*`文件之外的所有内容实际上都是共享的，所以应用的其余代码都在那里。然后，在这个`shared`目录内，我主要有两种东西：屏幕组件和模态对话框组件，所以我创建了一个`modals`子目录，模态对话框的代码就在里面，而不在该目录中的一切都是用于特定屏幕的，正如你所看到的文件名所暗示的那样。

你从根目录看到的最后一个目录是`state`，这里你可以找到一些代码，分布在四个文件中，与应用程序状态相关。不过，这是一个更广泛的讨论，我们将在几个章节之后进行。现在，让我们大致先看一下第一个源代码段。

## 应用导航

上一节中强烈暗示的另一个考虑因素是用户将如何导航应用。简而言之，在 iOS 上，用户将使用标签界面进行导航，如图 6-2 所示。

![../images/467426_1_En_6_Chapter/467426_1_En_6_Fig2_HTML.jpg](img/467426_1_En_6_Fig2_HTML.jpg)

**图 6-2** iOS 中的应用导航

然而，在 Android 上，我们将使用应用抽屉进行导航，这是一种只有当从屏幕左侧滑动时才可见的 UI 元素，如图 6-3 所示。

![../images/467426_1_En_6_Chapter/467426_1_En_6_Fig3_HTML.jpg](img/467426_1_En_6_Fig3_HTML.jpg)

**图 6-3** Android 中的应用导航

无论哪种情况，该应用均由三个主屏幕组成：关于屏幕、信息屏幕和游戏屏幕。游戏屏幕进一步分为三个子屏幕：主屏幕、排行榜屏幕和问题屏幕。待后续查看代码时你会逐一见到这些屏幕，但先概览如下：

- 关于屏幕是典型的应用介绍屏，提供应用相关信息。

- 信息屏幕显示玩家当前参与的游戏中诸如得分、正确与错误答案数量等信息。

- 游戏 ➤ 主屏幕是用户启动应用时最初看到的屏幕（假设没有正在进行的游戏，否则用户将直接看到游戏 ➤ 排行榜屏幕）。该主屏幕仅显示应用标志。

- 游戏 ➤ 排行榜屏幕是用户在游戏进行中等待下一题时看到的界面，显示当前游戏的排名情况。

- 游戏 ➤ 问题屏幕用于显示当前问题，用户在此提交答案。请注意，这是用户唯一可交互的屏幕，其他所有屏幕均为只读。

除上述屏幕和子屏幕外，应用中还可显示三个弹窗。

- `NamePromptModal` 在应用启动时显示，用于获取用户姓名。该弹窗还包含一个允许管理员用户切换到管理员模式的元素。

- `EndGameModal` 在游戏结束时显示，用于告知玩家游戏结果（即最终排名）。

- `AdminModal` 自然是管理员控制区，仅管理员用户可见。

用户可通过（iOS 的标签栏或 Android 的托盘导航链接）自由切换关于、信息和游戏屏幕，但游戏子屏幕间的切换及弹窗的显示完全由应用逻辑和事件控制。

## 配置应用

我们不会在 `package.json` 和 `app.json` 这两个配置文件上花费过多时间，因为你已见过它们，且内容差异不大，大部分是自动生成的，但我不想完全跳过，因此快速浏览一下。

## 配置文件概览

### `package.json`

如你所知，`package.json` 为 NPM 提供信息，对开发者而言最重要的部分是依赖项列表。

```json
{
"name": "rntrivia", "version": "0.1.0", "private": true,
"devDependencies": {
"react-native-scripts": "1.14.0",
"jest-expo": "~27.0.0",
"react-test-renderer": "16.3.1"
},
"main": "./node_modules/react-native-scripts/build/bin/crna-entry.js",
"scripts": {
"start": "react-native-scripts start",
"eject": "react-native-scripts eject",
"android": "react-native-scripts android",
"ios": "react-native-scripts ios",
"test": "jest"
},
"jest": { "preset": "jest-expo" },
"dependencies": {
"expo": "²⁷.0.1",
"react": "16.3.1",
"react-native": "~0.55.2",
"react-navigation": "².5.5",
"react-redux": "⁵.0.7",
"redux": "⁴.0.0",
"socket.io-client": "².1.1",
"native-base": "².6.1"
}
}
```

在此应用中，除执行 `create-react-native-app` 时自动添加的默认依赖项外，还需添加多个依赖项。我们必须添加 `react-navigation`、`react-redux`、`redux` 和 `socket.io-client`。你已了解 `react-navigation`。`react-redux` 和 `redux` 将在后文简要讨论。`socket.io-client` 即第 5 章讨论过的 `socket.io` 的客户端版本，正如我们编写客户端应用所需。

> **注意**
> 你所安装的 React Native、Expo 和 NPM/Node 的版本会影响运行 `create-react-native-app` 时的输出。鉴于这些内容大多是开发者通常无需关注的模板代码，且生成应用时的输出可能不同，此处不逐一详解。我仅讨论本书语境下的关键项，其余内容留待你在实际开发中自行探索。

### `app.json`

`app.json` 文件内容与你在 Restaurant Chooser 中见过的几乎相同，主要只有名称变化。

```json
{
"expo": {
"name": "RNTrivia", "description": "React Native Trivia",
"icon": "images/appIcon.png",
"splash" : { "image": "images/splash.png", "resizeMode": "cover" },
"version": "1.0.0", "slug": "rntrivia", "sdkVersion": "27.0.0",
"ios": { "bundleIdentifier": "com.etherient.rntrivia" },
"android": { "package": "com.etherient.rntrivia" }
}
}
```

注意，`icon` 和 `splash` 属性现在使用相对路径指向 `images` 目录中的图片，如前文所述。

## 开始前，关于导入的说明

为控制本章篇幅以节省空间，我已从各源文件中移除导入语句。你已见过其中许多内容，且多数仅为应用本身的代码文件。但我不想让你困惑，因此列出各文件中将出现的导入内容及其类说明（当然，遇到未见过的新内容时会进行解释）：

- 从 `react` 导入：`React`
- 从 `react-native` 导入：`Alert`, `Button`, `FlatList`, `Image`, `Modal`, `StyleSheet`, `Text`, `Vibration`, `View`, `WebView`。注意，`Text` 在一个文件（`/components/shared/GameScreen-Question.js`）中被别名为 `RNText` 以避免命名冲突，但它仍是 React Native Text 组件。
- 从 `native-base` 导入：`Body`, `Button`, `Card`, `CardItem`, `Input`, `Item`, `Label`, `Root`, `Switch`, `Text`, `Toast`
- 从 `react-navigation` 导入：`createBottomTabNavigator`, `createDrawerNavigator`, `createSwitchNavigator`
- 从 `redux` 导入：`combineReducers`, `createStore`
- 从 `react-redux` 导入：`connect`, `Provider`
- 从 `socket.io-client` 导入：`io`
- 从 `/CoreCode.js` 导入：`CoreCode`
- 从 `/state/store.js` 导入：`store`
- 从 `/state/actions.js` 导入：`answerButtonHighlight`, `resetAllButtons`, `setCurrentStatus`, `setEndGameMessage`, `setGameData`, `setIsAdmin`, `setPlayerID`, `setPlayerName`, `setQuestion`, `showHideModal`, `updateAnswerButtonLabel`, `updateLeaderboard`, `ANSWER_BUTTON_HIGHLIGHT`, `RESET_ALL_BUTTONS`, `SET_CURRENT_STATUS`, `SET_END_GAME_MESSAGE`, `SET_GAME_DATA`, `SET_IS_ADMIN`, `SET_PLAYER_ID`, `SET_PLAYER_NAME`, `SET_QUESTION`, `SHOW_HIDE_MODAL`, `UPDATE_ANSWER_BUTTON_LABEL`, `UPDATE_LEADERBOARD`
- 从 `/state/initialState.js` 导入：`initialState`
- 从 `/state/reducers.js` 导入：`gameDataReducer`, `leaderboardReducer`, `modalsReducer`, `playerInfoReducer`, `questionReducer`
- 从 `/components/shared/modals/NamePromptModal.js` 导入：`NamePromptModal`
- 从 `/components/shared/modals/EndGameModal.js` 导入：`EndGameModal`
- 从 `/components/shared/modals/AdminModal.js` 导入：`AdminModal`
- 从 `/components/shared/MainLayout.<android|ios>.js` 导入：`MainLayout`
- 从 `/components/shared/MainNav.ios.js` 导入：`Tabs`
- 从 `/components/shared/MainNav.android.js` 导入：`Drawer`
- 从 `/components/shared/GameScreen.js` 导入：`GameScreen`
- 从 `/components/shared/GameScreen-Home.js` 导入：`GameHomeScreen`
- 从 `/components/shared/GameScreen-Leaderboard.js` 导入：`GameLeaderboardScreen`

*   从`/components/shared/GameScreen-Question.js`导入：

    `GameQuestionScreen`

*   从`/components/shared/AboutScreen.js`导入：

    `AboutScreen`

*   从`/components/shared/InfoScreen.js`导入：

    `InfoScreen`

## 起点（或者没有起点？）：App.js

与任何使用 Expo 的 React Native 应用一样，我们的起点是`App.js`文件。但是，对于 RNTrivia 来说，你在该文件中找到的内容，嗯，并不令人印象深刻。

```
export default class App extends React.Component {
constructor(inProps) {
super(inProps);
}
render() {
return ();
}
componentDidMount() {
store.dispatch(showHideModal("namePrompt", true));
};
}
```

除了导入的内容，此处为应用定义的顶级组件渲染的内容很少，因为大部分工作都委托给了其他组件。正如你在《餐馆选择器》中看到的，`Root`组件是我们必须包裹其他某个组件才能渲染`Toast`消息的`NativeBase`组件，我们稍后将通过它来告知用户他/她回答问题的对错。将其放在此处（最高层级），意味着我们可以在应用的任何地方使用这些`Toast`消息，而不必记得将某个子组件包裹在`Root`组件中。

但是那个`Provider`组件是怎么回事？那是你之前没见过的东西。要解释这个，我必须先谈谈一个叫做Redux的东西，这将在下一节介绍，所以现在我们暂且跳过它。

正如我不久前所谈到的，`MainLayout`组件将是根据平台在`MainLayout.android.js`或`MainLayout.ios.js`文件中定义的组件之一。冒着自卖自夸的风险，你很快就会知道，两者的唯一区别在于使用了哪个`MainNav*`文件。除此之外，它们是一样的。但是，因为采用了这种按平台拆分的方式，以后扩展应用以处理可能出现的任何特定平台问题就会变得很容易。这就是这样做的原因。当然，这样做也是为了能向你展示这种平台切换机制。

在`componentDidMount()`事件处理程序中，`NamePromptModal`被显示出来。然而，它的显示方式以及我在`render()`方法中可疑地（但有意地）跳过未提的`Provider`组件，都是全新的。这两件事都与我之前提到将要讨论的话题有关，即应用状态，而这正是我现在要深入探讨的内容。

## 状态之事：Redux

如果你花过任何时间在网上研究 React 或 React Native，你无疑会遇到一个叫做 Redux 的东西。事实上，你很可能多次看到“React+Redux”这个组合，仿佛你*必须*在 React 和 React Native（无论它是什么）中使用 Redux 一样。在告诉你 Redux 是什么之前，我要让你知道，在使用 React、React Native（或 Expo）时，它绝非必需。然而，确实很多开发者发现它们配合得很好，好到有时你都找不到*不*用 Redux 的教程和文章！但归根结底，Redux 只是一个你可能想用也可能不想用的库（而且 Redux 也远非唯一能做到这一点的选择，但至少在撰写本文时，它很可能是最受欢迎的那个）。事实上，你甚至可以单独使用 Redux，无论是与另一个框架完全集成还是单独使用，不过这里我就不展开了。

那么 Redux *究竟是什么*，它有什么作用？要回答这个问题，我们就得进入应用状态的概念。当然，你已经看到，`React`组件在需要时可以有它们自己的内部状态，例如，为`FlatList`提供要显示的数据。并非所有组件都需要状态，但很多组件确实需要。然而，当状态被包含在组件自身内部时，你有时会发现编写应用变得棘手，因为有时组件必须与其他组件的状态或某些外部代码协作。

在《餐馆选择器》中，你看到了一种处理这个问题的方法：将代表组件状态的数据保留在组件外部，但通过使用`data`属性将其“注入组件”。还记得那个参与者列表吗？它存储在任何单个组件之外的一个数组中，但随后几个不同的组件通过引用组件状态中的该数组（通过构造函数将数组的引用复制到组件内部），然后使用那个`data`属性，从而在组件（或子组件）中使用了它。这是一种可行的方法，如果应用较小且不复杂，它运行得足够好，因为管理起来并不那么困难。

但是，当应用开始变得庞大且复杂时，情况就开始发生变化了。考虑一下，状态不仅仅意味着你的组件当前正在显示的数据。它还可能意味着诸如服务器响应和各种缓存之类的东西。还需要考虑随时确保应用状态的完整性（如果状态只是放在一些任何代码都可以修改的 JavaScript 变量中，你就不一定能做到这一点）。当应用变得庞大而复杂时，存在太多可以修改状态的代码路径，以至于要理清正在发生什么变得很有挑战性，你可能会发现你的状态在那些甚至不清楚如何发生或为何发生的情况下发生变化。这不利于调试！

不过，话虽如此，你很可能希望你的状态可以从代码的几乎任何地方访问，但又要安全地做到这一点。为了实现所有这些目标，你需要一个比普通 JavaScript 变量更健壮的机制（不过，嘿，如果能拥有那种简单性也不错），而这正是 Redux 大显身手的舞台。

Redux 建立在三个基本原则之上。

*   应用状态存在一个规范的“单一数据源”。这意味着所有应用内容、组件和代码都只与一个数据存储交互。它不会分散在各处，也不会存在于任何代码随时可能修改的“不受管理”的 JavaScript 变量中。这有很多好处，其中一些可能不会立即显现。例如，保存应用当前完整状态并在之后用相同状态“恢复”会变得非常简单。（只需保存当前状态，可能保存到`Local Storage`，然后重新加载并将其作为创建`store`时的初始状态，我稍后会讨论这一点。）

*   状态是只读的。这个原则有点用词不当，因为显然如果你**完全**不能更改状态，状态就无法工作。想象一个`TextInput`组件。如果我想要它的状态由`Redux`管理，但它无法以某种方式更新状态，那么`Redux`对我毫无用处。不，这个原则的真正含义是，只有一种方法可以修改状态，并且这种方法受到高度控制。正如你将看到的，在`Redux`中，这意味着分发（dispatch）一个称为`action`的东西。

*   使用纯函数在`store`中执行更改。这意味着你永远不能直接修改状态数据。相反，一个函数（在`Redux`中称为`reducer`）会查看先前的状态，执行某些操作，然后返回新的状态。

好了，这就是`Redux`背后的所有理论，但它在实践中是什么样子的呢？嗯，一切从创建一个`store`开始。

```
const store = createStore(function(){}, {});
```

`createStore()`函数的两个参数是一个`reducer`函数和一个初始状态，顺序如此。初始状态是一个普通的 JavaScript 对象，提供初始存放在`store`中的数据。一个空对象作为初始状态没什么用，所以让我们给它一些更有趣的内容。

```
const initialState = {
kid : { firstName : "Bart", lastName : "Simpson" }
};
const store = createStore(function(){}, initialState);
```

如果你执行这段代码，然后执行`console.log(store)`，你会看到`store`已创建，但你不会在其中找到数据。要获取数据，请使用`getState()`方法。

```
console.log(store.getstate());
```

然而，即使你这样做了，你仍然看不到数据；你会看到`undefined`。怎么回事？要修复这个问题，当前为空的`reducer`函数必须返回一些东西。这是因为在创建`store`时，`Redux`会调用`reducer`，由于它现在什么都不返回，`Redux`会认为没有初始状态，即使我们将其传递给了`createStore()`。

幸运的是，修复起来很容易。

```
const store = createStore(function(inState) { return inState; }, initialState);
```

如果你现在尝试这段代码，你会看到`initialState`中的数据被打印到控制台。到目前为止，一切顺利！我们有了一个`store`，并且里面有数据。我们还不能用这个`store`**做**任何事情，但它存在了。

现在，我们来谈谈那个`reducer`函数。这个函数的最终任务是让下面这行代码做些什么。

```
store.dispatch({ type : "update", payload : { firstName : "Lisa" } });
```

`dispatch()` 方法是修改 `store` 中数据的唯一途径。这个方法接受一个参数：一个被称为 `action` 的对象。这个对象有一个 `type` 属性，告诉 `reducer` 要执行什么类型的操作，以及一个 `payload` 属性，它是一个包含要更新的数据的对象。

通常，你会看到使用 `action` 函数，它们只是创建 `action` 对象的函数。这提供了一定程度的抽象，以及一种更好地组织代码的方式，并使 `action` 的使用更加健壮。因此，这里我们会写类似这样的代码：

```javascript
const updateAction = function(inFirstName) {
return { type : "update", payload : { firstName : inFirstName }};
};
```

然后，`dispatch()` 调用会改为使用它。

```javascript
store.dispatch(updateAction("Lisa"));
```

这很好。现在我们告诉 `store` 我们想要执行一个 `update` 操作。不过，如果我们现在这样做，什么也不会发生，因为我们还需要提供一个实际做些什么的 `reducer` 函数。

```javascript
const reducer = function(inState, inAction) {
if (inAction.type === "update") {
return inState.kid.firstName = inAction.payload.firstName;
}
}
```

`inState` 参数将是当前的状态数据，而 `inAction` 参数是传递给 `dispatch()` 方法的 `action` 对象（由 `updateAction()` 函数创建）。现在，除了函数的输出必须是新的状态之外，函数内部做什么没有真正的规则。如何达到那个新状态取决于你。

然而，这段代码中存在一个重大问题：关于 `reducer`，需要牢记的关键一点是，你永远不能触碰现有的状态。绝不能像这里这样直接修改当前状态（`inState`）！记住：`Reducer` 应该是“纯”函数，意味着它们不能改变其参数或产生任何副作用。

相反，你必须以某种方式克隆 `inState`，也许像这样：

```javascript
const reducer = function(inState, inAction) {
const state = Object.assign({}, inState);
state.kid.firstName = inAction.payload.firstName;
return state;
}
```

这样会奏效。然而，一种更现代的方法是使用展开运算符，将 `Object.assign()` 调用替换为：

```javascript
const state = { ...inState };
```

这会将 `inState` 中的所有属性“展开”到一个被 `state` 引用的新对象中。或者，如果 `payload` 包含了你需要的所有数据，你可以直接创建一个全新的对象。这也没问题，并且有时正是你想要做的。无论哪种方式，都永远不要触碰现有状态；这是要记住的事情。

同样重要的是要注意，`reducer` 可以（并且通常会，正如你稍后将看到的）处理多种 `action` 类型。尽管我们这里只定义了一个 `update` 操作类型，但我们仍然需要那个 `if` 语句，因为当 `Redux` 第一次调用 `reducer` 时，它会传递一个我们代码不知道如何处理的内置 `action` 类型。在这种情况下，我们希望返回现有的状态（`Redux` 将使用 `initialState` 设置它），所以我们仍然需要那里的逻辑，因为没有它，代码会覆盖那个初始状态数据，试图用空的 `payload` 更新它，那将是一件非常糟糕的事情™。

简而言之，这就是 `Redux` 的全部内容。`Store`、`action` 和 `reducer`，一个只能通过 `dispatch()` 方法修改的单一数据源。这就是它的全部。当需要将 `React Native` 连接到 `Redux store` 时，还有更多内容，但这将在后面介绍。现在，让我们看看 `RNTrivia` 中处理 `Redux` 的实际代码，你会看到，它基本上只是建立在刚刚解释的概念之上，而且老实说，甚至没有在这些概念上增加太多东西。

注意

源代码包中包含此示例的 HTML 文件，因此你只需在浏览器（相对现代的浏览器）中加载它，就能看到实际操作。

## `initialState.js`

因此，在讨论了 `Redux` 是什么之后，现在我们可以看看它在 `RNTrivia` 中是如何使用的。首先要考虑的是应用的初始状态是什么，而 `initialState.js` 文件就提供了这个。

```javascript
export default initialState = {
leaderboard : { listData : [ ] },
gameData : {
asked : "?????", answered : "?????", points : "?????", right : "?????", wrong : "?????",
totalTime : "?????", fastest : "?????", slowest : "?????", average : "?????"
},
question : {
answerButtonPrimary : [ true, true, true, true, true ],
answerButtonDanger : [ false, false, false, false, false ],
answerButtonLabels : [ null, null, null, null, null, null ],
currentQuestion : null, selectedAnswer : -1
},
modals : {
namePromptVisible : false, endGameVisible : false, adminVisible : false,
endGameMessage : null, isAdmin : false, currentStatus : ""
},
playerInfo : { id : null, name : null }
};
```

如你所见，这不过是一个 JavaScript 对象。这些数据由五个“分支”构成：

- `Leaderboard`：包含排行榜屏幕上的 `FlatList` 组件所展示的数据（`listData`）。

- `gameData`：包含当前游戏中和该玩家相关的信息，例如她的 `points`（得分）、回答 `right`（正确）和 `wrong`（错误）的数量，以及回答速度的统计数据。

- `Question`：包含游戏 ➤ 问题屏幕上使用的数据。其中包括两个数组（`answerButtonPrimary` 和 `answerButtonDanger`），后续你会看到，它们用于跟踪和操作按钮的状态（是否被选中）、按钮的标签（`answerButtonLabels`）、`currentQuestion`（当前问题），以及用户选择了哪个按钮（`selectedAnswer`）。

- `modals`：包含用于判断显示哪个弹窗的标志位。啊哈！还记得 `App.js` 中 `componentDidMount()` 里的那行代码吗？别担心，我们稍后会回来讨论它，但它显然与此相关。

- `playerInfo`：保存玩家的信息，即其 `id` 和 `name`。

每个分支都将由一个 reducer 控制。与之前简单示例中的 reducer 不同，reducer 并不需要总是处理整个状态树；事实上，reducer 几乎从不这样处理整个状态树。相反，你会编写多个 reducer，每个负责状态数据的一个逻辑块。每个 reducer 都会有一个或多个相关联的 action。当这个 `initialState` 对象被使用时，你将在下一节中看到这一切是如何整合的。

> **提示**  

> 如果你在 React 之外使用 Redux，你会发现该对象的属性不必像本例中那样是对象。例如，如果你想让 `playerInfo` 是一个布尔值（虽然这不合逻辑，但先顺着我的思路来），那也是可以的。然而，在 React Native 中这样做时，你会收到一个错误，提示 state 的所有属性都必须是对象。虽然这不会改变任何事情，因为当前这种结构本身就是理想的，但我确实遇到过这个问题，所以想让你知道。

## `store.js`

定义了初始状态对象后，下一步就是创建 store 本身，这是在 `store.js` 文件中完成的。创建过程中的一部分工作就是告诉它要使用哪个 reducer。然而，如前所述，在一个应用中拥有多个 reducer 是很常见的。鉴于 `createStore()` 方法只接受一个 reducer 函数，我们该如何处理这种情况呢？嗯，Redux 提供了一个非常方便的 `combineReducers()` 函数，你可以像这样使用它：

```markdown
## actions.js

`actions.js` 文件中包含了 RNTrivia 应用所需的所有 action。通常，开发者会将每个 action（以及每个 reducer，我将在下一节中介绍）放在单独的源文件中，但这方面没有硬性规定。使用你认为最有组织的结构即可。对我来说，一个文件就够了，所以我采用了这种方式。该文件的第一段代码是定义一些伪常量，这些常量用于定义 action 的类型。

```javascript
exports.ANSWER_BUTTON_HIGHLIGHT = "abh";
exports.RESET_ALL_BUTTONS = "rab";
exports.SET_CURRENT_STATUS = "scs";
exports.SET_END_GAME_MESSAGE = "segm";
exports.SET_GAME_DATA = "sgd";
exports.SET_IS_ADMIN = "sia";
exports.SET_PLAYER_ID = "spi";
exports.SET_PLAYER_NAME = "spn";
exports.SET_QUESTION = "scq";
exports.SHOW_HIDE_MODAL = "shm";
exports.UPDATE_ANSWER_BUTTON_LABEL = "uabl";
exports.UPDATE_LEADERBOARD = "ul";
```

这些字段的值完全是任意的；它们只需要是唯一的。我简单地取了每个 action 类型名的首字母作为值。我敢打赌，这些 action 类型都是不言自明的，但当我们现在来看具体的 action 时，你会明白每个的含义。并且，为了帮助你理解这些 action 的作用，我将它们按逻辑分组，根据 action 高层级的目的进行了组织。

### 弹窗相关的 Action

首先，我们来看与操作弹窗相关的 action。在本例中，实际上只有一个 action。

```javascript
exports.showHideModal = (inModalName, inVisible) => {
return { type : exports.SHOW_HIDE_MODAL,
payload : { modalName : inModalName, visible : inVisible }
};
};
```

这个 action 用于隐藏或显示某个弹窗。如你所见，它接收弹窗的名称和一个标识是否可见的标志，这些信息构成了 `payload`，而 `type` 则是前面定义的伪常量之一 `SHOW_HIDE_MODAL`。这是所有 action 函数的一般形式：接收一些参数（或者没有参数，就像某个 action 那样），然后返回一个对象，该对象包含一个 `type` 属性（其值为某个伪常量）和一个 `payload` 属性（可能是空对象）。没有什么规定禁止你根据需要在其中加入额外的逻辑，也没有规定禁止你创建一个单一的 action 函数，并在函数内部通过分支来返回适当的对象。然而，底线是：这个函数必须返回一个包含这两个属性的对象；这是 Redux 所要求的（作为 `dispatch()` 调用的一部分）。实际上，鉴于这种形式非常普遍，我不会再展示其余 action 的代码；我只会描述这些函数。（我会说明函数名称、它接收的参数、关联的 `type`，当然还有它的用途，尽管我认为它们都非常显而易见。）我认为这样可以减少对话中的一些冗余内容。

现在，如果你回到 `App.js` 顶层组件中的 `componentDidMount()` 方法，你会看到这一行代码：
```

# Redux 状态管理与操作函数

## 玩家信息操作

存在两个用于修改 `playerInfo` 状态分支数据的操作函数。

- `setPlayerID(inID): SET_PLAYER_ID`：仅用于修改 `id` 字段
- `setPlayerName(inName): SET_PLAYER_NAME`：仅用于修改 `name` 字段

请注意，在此示例中，我使用两个操作来分别修改这一数据分支中的两段信息。你将在后续看到一次性修改整个分支的其他情况。这完全取决于你的使用场景以及你所采用的方式，没有对错或优劣之分。我之所以这样做，并非出于特定原因，只是为了让代码更直观一些；但主要目的是为了向你展示，你可以采用这种分步处理的方式，而不是后续操作函数中那种一次性处理的方式。

## 游戏数据操作

仅存在一个用于修改 `gameData` 状态分支数据的操作函数。

- `gameData(inGameData): SET_GAME_DATA`：用于修改整个 `gameData` 字段

## 问题数据操作

我们有四个操作函数用于处理 `question` 分支的数据。

- `answerButtonHighlight(inButtonNumber): ANSWER_BUTTON_HIGHLIGHT`：当用户点击按钮时高亮该按钮（修改 `answerButtonPrimary`、`answerButtonDanger` 和 `selectedAnswer` 字段）
- `updateAnswerButtonLabel(inButtonNumber, inLabel): UPDATE_ANSWER_BUTTON_LABEL`：更改指定按钮（按编号 0-5）的标签，用于向用户显示可能的答案（修改 `answerButtonLabels` 字段）
- `resetAllButtons(): RESET_ALL_BUTTONS`：将所有按钮重置为默认的非选中状态，在首次显示问题时执行此操作（修改 `answerButtonPrimary` 和 `answerButtonDanger` 字段）
- `setQuestion(inQuestion): SET_QUESTION`：用于修改 `currentQuestion` 字段

## 排行榜数据操作

存在两个用于处理 `leaderboard` 分支数据的函数。

- `setEndGameMessage(inMessage): SET_END_GAME_MESSAGE`：用于在游戏结束时向玩家显示一条消息（修改 `modals` 分支的 `endGameMessage` 字段。等等，什么？别担心，我会解释的。）
- `updateLeaderboard(inListData): UPDATE_LEADERBOARD`：用于更新游戏 ➤ 排行榜屏幕上 `FlatList` 组件所显示的数据（修改 `listData` 字段）

现在，让我们来讨论一下 `setEndGameMessage()` 中的那个奇怪之处，即它为何会触及状态数据中 `leaderboard` 分支以外的内容。确实，通常来说，操作函数（以及后面的 reducer）在某种意义上都与状态的特定分支“绑定”。然而，并没有规定说它们不能修改其他数据。这纯粹是逻辑上的划分。在此例中，要显示给用户的消息是在 `EndGameModal` 上显示的，所以从逻辑上讲，这个函数可能应该属于模态框组。但另一方面，`EndGameModal` 只在游戏结束、位于游戏 ➤ 排行榜屏幕时才会显示，所以将其归入排行榜组也说得通。如何抉择？与 React Native 世界中的许多其他事情一样，答案是你觉得怎么合理就怎么来。不过，我要提一下，有一个普遍接受的最佳实践是尽量不要将状态与 UI 绑定。换句话说，尽量避免创建针对特定屏幕的操作和 reducer。相反，你应该将状态设计与 UI 本身解耦。话虽如此，这并非总是切实可行，也未必总是最佳设计，有时，如果状态和 UI 不那么复杂，两种方式其实差别不大。我认为这是一个没有对错甚至“最佳”答案的情况之一。但至少你现在知道了我的思考依据。

## 管理员数据操作

最后一组操作函数专门针对管理员屏幕（当然，这违背了我在上一节中提到的最佳实践！），实际上它们修改的是 `modals` 分支中的数据（原因与上一节解释的基本相同，即这些函数仅用于特定的模态框）。

- `setIsAdmin(inIsAdmin): SET_IS_ADMIN`：当用户在 `NamePromptModal` 上切换开关时使用（修改 `isAdmin` 字段）
- `setCurrentStatus(inCurrentStatus): SET_CURRENT_STATUS`：用于向管理员显示来自服务器的消息（修改 `currentStatus` 字段）

# reducers.js

Reducer 是 Redux 的主力，因为它们会对操作函数创建的对象做出反应并修改状态。更准确地说，它们返回新的状态，而不是修改现有状态。再进一步准确地说，它们返回一个新的状态片段，然后 Redux 会将其合并到现有的状态对象中。无论你如何看待，关键是它们负责完成实际工作，至少就你自己的代码而言是这样。对于 RNTrivia，我采用了与操作函数相同的整体组织结构来组织 reducer，即根据它们所处理的状态分支进行分组，并且都位于同一个 `reducers.js` 文件中。

## 模态框的 Reducer

第一个 reducer 用于 `modals` 状态分支。

```javascript
exports.modalsReducer = function(inState = {}, inAction) {
  switch (inAction.type) {
    case SET_CURRENT_STATUS : {
      const modalsNode = { ...inState };
      modalsNode.currentStatus = inAction.payload.currentStatus;
      return { ... inState, ...modalsNode };
    }
    case SET_END_GAME_MESSAGE : {
      const modalsNode = { ...inState };
      modalsNode.endGameMessage = inAction.payload.message;
      return { ... inState, ...modalsNode };
    }
    case SET_IS_ADMIN : {
      const modalsNode = { ...inState };
      modalsNode.isAdmin = inAction.payload.isAdmin;
      return { ... inState, ...modalsNode };
    }
    case SHOW_HIDE_MODAL : {
      const modalsNode = { ...inState };
      modalsNode[`${inAction.payload.modalName}Visible`] =
        inAction.payload.visible;
      return { ... inState, ...modalsNode };
    }
    default : { return inState; }
  }
};
```

# 编写 Reducer 的典型做法

编写 reducer 其实并没有标准化的方法，对于如何拆分 reducer 也没有硬性规定，但你在这里看到的是一种典型的做法。每个 reducer（通常期望它能够处理多个 action 类型，假设你*需要*多个 action 类型来完成应用的工作）都包含一个 `switch` 语句，这个 `switch` 的每个 `case` 对应于 `actions.js` 中定义的一个类型。每个 `case` 做的事情大同小异：它通过克隆（使用展开运算符）获取指定分支（或者节点，看你喜欢用哪个术语）的当前对象，然后在其中设置任何需要更改的值。这样，我们就能保留其中已有的所有值，只改变需要改动的部分。有时候，我们可能会替换整个分支，有时候，则只替换特定的属性，就像这里做的一样。两种方式都可以。例如，对于 `SET_CURRENT_STATUS` 类型，`modals` 节点上只更新了 `currentStatus` 属性。稍后你会看到两个替换整个分支的 reducer，但这完全取决于在你的特定用例中哪种方式更有意义。

**注意：** 当你只有一个 reducer 时（就像之前那个简单的例子），该 reducer 会接收整个状态树。但当像这样组合多个 reducer 时，每个 reducer 只会接收它负责的那部分状态树，这是根据传递给 `combineReducers()` 的对象中的键来决定的。

无论哪种方式，reducer 返回的都是新的状态，具体来说，就是该 reducer 处理的那个分支。在所有的 case 中，都使用了展开运算符来克隆传入的 `inState` 对象（记住，这只是该 reducer 处理的那部分状态，而不是整个状态对象），并将其与每个分支代码创建的状态对象合并。请注意，为了避免错误，我们需要给 `inState` 设置一个默认值，一个空对象就可以了。你也可以不将初始状态传递给 `createStore()` 调用，而是通过这种方式指定默认值来逐步构建你的状态树。类似的，`default case` 用于处理 reducer 的 `switch` 块可能未覆盖的任何情况。和 action 函数的情况一样，我不打算在这里列出每一个 reducer，因为看过了 `modals` 的 reducer，本质上你也就看完了所有类似的 reducer。我将只列出 reducer 有哪些，它们处理哪些类型，以及任何可能与 `modals` 的 reducer 有不同的地方。

## 玩家信息（Player Info）的 Reducer

对于 `playerInfo` 分支，我们有一个对应的 `playerInfoReducer()` 函数。这个函数处理两种类型：`SET_PLAYER_ID` 和 `SET_PLAYER_NAME`。它的代码与 `modalsReducer()` 几乎完全相同，所以这里没什么可看的。

## 游戏数据（Game Data）的 Reducer

`gameData` 分支的 reducer 则有点不同。请看：

```javascript
exports.gameDataReducer = function(inState = {}, inAction) {
    switch (inAction.type) {
        case SET_GAME_DATA : {
            return { ...inState, ...inAction.payload.gameData };
        }
        default : { return inState; }
    }
};
```

是的，这是整个分支被修改的情况之一。`inAction.payload.gameData` 对象包含了该分支携带的所有数据，因此，虽然也可以克隆该分支，然后将每个单独的属性复制进去，但像这样使用展开运算符进行简单的合并则更简洁，然后我们就可以继续做其他事了。

## 问题数据（Question Data）的 Reducer

在处理状态的 `question` 分支时，我们需要做一些稍微不同的事情。在所有情况下，我们仍然只是克隆现有分支，进行修改，然后合并回去，但所做的修改（至少在某些情况下）比其他 reducer 稍微复杂一些，你可以亲自看看。

```javascript
exports.questionReducer = function(inState = {}, inAction) {
    switch (inAction.type) {
        case ANSWER_BUTTON_HIGHLIGHT : {
            const questionNode = { ...inState };
            questionNode.answerButtonPrimary = [ true, true, true, true, true ];
            questionNode.answerButtonDanger = [ false, false, false, false, false ];
            questionNode.selectedAnswer = inAction.payload.buttonNumber;
            if (inAction.payload.buttonNumber !== -1) {
                questionNode.answerButtonDanger[inAction.payload.buttonNumber] = true;
            }
            return { ...inState, ...questionNode };
        }
        case UPDATE_ANSWER_BUTTON_LABEL : {
            const questionNode = { ...inState };
            questionNode.answerButtonLabels[inAction.payload.buttonNumber] =
                inAction.payload.label;
            return { ...inState, ...questionNode };
        }
        case RESET_ALL_BUTTONS : {
            const questionNode = { ...inState };
            questionNode.answerButtonPrimary = [ true, true, true, true, true ];
            questionNode.answerButtonDanger = [ false, false, false, false, false ];
            return { ...inState, ...questionNode };
        }
        case SET_QUESTION : {
            const questionNode = { ...inState };
            questionNode.currentQuestion = inAction.payload.question;
            return { ...inState, ...questionNode };
        }
        default : { return inState; }
    }
};
```

`ANSWER_BUTTON_HIGHLIGHT` 是第一个不同之处。首先，`answerButtonPrimary` 和 `answerButtonDanger` 数组被重置为初始值。稍后你会看到，它们用于决定按钮的样式（主要是颜色），并在用户点击选择一个按钮时用于高亮该按钮。当一个按钮被点击时，会分发此 action 类型，并传入被点击按钮的编号。因此，在重置这些数组并将被点击的按钮存储在 `selectedAnswer` 属性中之后，我们必须高亮指定的按钮。如果传入的是 -1，我们就不做高亮操作，否则，`answerButtonDanger` 数组中对应按钮的那个元素必须被翻转为 `true`。之后，再次只是简单地合并，以完成对该类型的处理。

对于 `UPDATE_ANSWER_BUTTON_LABEL` 类型，我们只需要更新指定按钮的标签，所以只需要更新 `answerButtonLabels` 数组，因为 `inAction.payload.buttonNumber` 值就是该按钮在数组中的索引。

`RESET_ALL_BUTTONS` 类型执行与 `ANSWER_BUTTON_HIGHLIGHT` 相同的操作，即重置那两个与按钮高亮相关的数组，但仅此而已。不需要处理选中的答案。当一个问题显示时，会分发此类型，以确保所有按钮都处于正确的起始状态。

最后，`SET_QUESTION` 类型在显示一个问题时分发，用于在状态中记录该问题，这种情况没什么新意。

## 排行榜数据（Leaderboard Data）的 Reducer

`leaderboard` 分支的 reducer 基本上与 `gameData` 分支的相同，因为它会用 `UPDATE_LEADERBOARD` action 类型来替换整个分支。所以，这里就不需要检查了。让我们进入一个全新的主题：处理多平台开发的更好方法。

## 更清晰的多平台开发

当我们查看整体应用结构时，我向你介绍了平台切换机制。现在，是时候看看使用此机制的文件的特定版本了，从 `MainLayout*` 文件开始。

### Android 版本

主布局定义了应用程序的整体布局，Android 版本的文件名自然是 `MainLayout.android.js`，以利用平台切换机制。

#### MainLayout.android.js

我们从（在未显示的导入之后）一个非常简洁的 `StyleSheet` 定义开始。

```javascript
const styles = StyleSheet.create({
  outerContainer : { flex : 1 }
});
```

是的，就这些。当你查看后续的组件定义时，这种样式存在的原因就显而易见了。

```javascript
export default class MainLayout extends React.Component {
  constructor(inProps) {
    super(inProps);
  }
  render() {
    return (
      // ... 组件内容 ...
    );
  }
}
```

一个使用了带有 `flex:1` 属性的顶级 `View` 组件能够确保整个 UI 填满屏幕。在这个 `View` 内部，有四个自定义组件：三个模态框（其代码我将在后面介绍）和一个 `Drawer` 组件。`Drawer` 组件代表了应用的整体导航模式，这也是我们接下来要重点讨论的内容。

### `MainNav.android.js`

与 `MainLayout.android.js` 文件类似，Android 平台的整体导航在 `MainNav.android.js` 文件中定义。如前所述，我们将为此使用一个 `Drawer`。

```javascript
export default createDrawerNavigator(
  {
    GameScreen : {
      screen : GameScreen, navigationOptions: () => ({ title : "Game" }),
    },
    InfoScreen : {
      screen : InfoScreen, navigationOptions: () => ({ title : "Info" }),
    },
    AboutScreen : {
      screen : AboutScreen, navigationOptions: () => ({ title : "About" }),
    }
  },
  { initialRouteName : "GameScreen", backBehavior : "none" }
);
```

NativeBase 通过 `createDrawerNavigation()` 函数提供了 `Drawer` 组件。作为第一个参数传递给它配置看起来应该很熟悉，因为它与 Restaurant Chooser 中使用的 `TabNavigator` 非常相似。每个屏幕（路由）都是这个配置对象中的一个条目，其类由 `screen` 属性指定。对于 `navigationOptions`，我们只需要提供一个 `title`，因为 `Drawer` 上没有图标（虽然可以有，但我选择不在这里使用它们，除了尽可能简化配置之外没有特别的原因）。`createDrawerNavigation()` 的第二个参数是导航器本身的选项。与 `TabNavigator` 一样，`initialRouteName` 默认将用户置于 `GameScreen`，而 `backBehavior` 选项则指示导航器在按下硬件返回键时不执行任何操作。

### iOS 版本

现在我们来看 iOS 方面的情况，实际上只有一个文件需要研究，而且它不包含新概念，所以不会花太多时间。

### `MainLayout.ios.js`

看，关于 `MainLayout.ios.js` 文件的 iOS 版本，关键在于：除了两个细微差别外，它实际上与 Android 版本相同。

*   此版本没有从 `MainNav` 导入 `Drawer`，而是从 `MainNav` 导入 `Tabs`（注意 `MainNav` 没有指定平台——React Native 打包器会为我们处理）。
*   在 `render()` 方法中，`Drawer` 组件被替换为 `Tabs` 组件。

确切地说，这就是所有必要的更改。所以，我们不要停留。让我们继续看确实与 Android 的 `MainNav` 文件不同的 `MainNav.ios.js` 文件。

### `MainNav.ios.js`

对于 iOS，我们将使用与你在 Restaurant Chooser 中看到的相同的 `TabNavigator`，而不是 `Drawer`。以下是 `MainNav.ios.js` 文件中的代码：

```javascript
export default createBottomTabNavigator(
  {
    GameScreen : {
      screen : GameScreen,
      navigationOptions : {
        tabBarLabel : "Game",
        tabBarIcon : ( {tintColor}) => (
          // ... 图标组件 ...
        )
      }
    },
    InfoScreen : {
      screen : InfoScreen,
      navigationOptions : {
        tabBarLabel : "Info",
        tabBarIcon : ( {tintColor}) => (
          // ... 图标组件 ...
        )
      }
    },
    AboutScreen : {
      screen : AboutScreen,
      navigationOptions : {
        tabBarLabel : "About",
        tabBarIcon : ( {tintColor} ) => (
          // ... 图标组件 ...
        )
      }
    }
  },
  {
    initialRouteName : "GameScreen", animationEnabled : true, swipeEnabled : true,
    backBehavior : "none", lazy : false, tabBarPosition : "bottom",
    tabBarOptions : { activeTintColor : "#ff0000", showIcon : true }
  }
);
```

鉴于这段代码与你分析 Restaurant Chooser 时已经解析过的代码几乎相同，可能没有必要重复讨论。当然，如果你不记得那个讨论，那么你可能需要现在重新回顾一下，然后将它与这段代码进行比较，看看除了屏幕名称之外，没有实质性的变化。我们可以把时间花在检查特定于该应用程序的组件和代码上。

## 共享组件

在组件目录中，你可以找到利用平台切换机制定义应用高级布局和导航的源文件。不过，应用中其他所有内容都在两个平台之间共享，因此所有这些代码都位于 `/components/shared` 目录中（同样，没有规定必须如此；这只是我认为合理的结构）。我们将通过查看三个模态框来开始探索这些代码。

### `NamePromptModal.js`

我们要看的第一个模态框恰好也是用户看到的第一个模态框，并且当应用启动时用户总会看到它：`NamePrompt Modal`。这是用户输入其姓名或表明其是管理员的模态框。

> **注意**

## 关于管理员权限的设计考量

你可能会注意到，对于谁声称自己是管理员并没有设置控制。任何人都可以（而且可以有多个人）自称是管理员。这是我深思熟虑后的决定，基于两个原因。第一，这降低了复杂性，并有助于防止已经很长的一章变得更长。第二，这为你留下了一个很好的增强机会，以测试你所学到的知识。也许，如果用户说自己是管理员，你应该要求输入密码并在服务器上进行验证。或者，也许可以这样设计：一旦某个用户说自己是管理员，服务器就不允许其他人再切换这个开关（实际上，也许可以完全隐藏这个开关）。这两种方法都可行，尽管后者需要更重大的改变，而且这些并非唯一的可能性。无论你选择哪个方向，堵住这个漏洞都是一项极好的练习。

## `NamePromptModal.js` 文件解析

在`NamePromptModal.js`文件中，导入之后的第一个代码段是`StyleSheet`定义。为了节省篇幅，我将在这里展示这段代码，而不是反复地说“然后将这个样式应用于……”，当你看到组件代码中使用这些样式之一时，应参考此处以了解样式是如何使用的。如果有任何我认为不显而易见或你之前见过的样式，我会特别指出，但其中绝大部分都是基本的 flexbox 和简单的字体样式，所以到目前为止你解析它应该没有任何困难，因为大部分都非常熟悉。

```javascript
const styles = StyleSheet.create({
outerContainer : { flex : 1, alignItems : "center", justifyContent : "center", margin : 20 },
headingContainer : { height : 100, justifyContent : "center" },
headingText : { fontSize : 20, fontWeight : "bold" },
inputFieldContainer : { flex : 1, alignSelf : "stretch", justifyContent : "center" },
switchContainer : { marginTop : 40, justifyContent : "center", flexDirection : "row" },
buttonContainer : { height : 80, alignSelf : "stretch", justifyContent : "center" }
});
```

这里一个有趣的地方是`inputFieldContainer`上的`alignSelf`设置为`stretch`，这是用户输入姓名字段的容器。这是为了确保该字段跨越模态框的整个宽度所必需的。`alignSelf`会覆盖父元素的`alignItems`，这里父元素是`outerContainer`及其`center`设置。如果该设置生效，输入字段会居中，但在没有指定明确宽度的情况下，它会使用一个默认值，大约是模态框宽度的一半。像这样使用`alignSelf`允许它扩展以填充其可用空间，同时不影响该容器内任何其他项的对齐。

## 组件代码

现在我们可以看一下这个组件的代码，其中有一两个新的、令人兴奋的东西。

```javascript
class NamePromptModal extends React.Component {
constructor(inProps) {
super(inProps);
}
render() {
return (
 { } }>

Hello, new player!

Please enter your name
 store.dispatch(setPlayerName(inText))
}
/>

store.dispatch(setIsAdmin(inValue))
}
/>

I am the admin

Ok

);
}
}
```