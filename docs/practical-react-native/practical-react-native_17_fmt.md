# 写书并非我的主业

我的日常工作是一家大型金融公司的架构师（庆幸的是，仍然能写大量代码），同时也会指导很多初级开发者。在这个角色中，经常有开发者问我如何提升技能。我的答案总是脱口而出：做个游戏！我发现，游戏编程是一项独特的挑战，因为它迫使你直面形形色色的问题，涉及众多计算机科学主题，其中许多问题会以你最初难以察觉的微妙方式呈现。我很少见到有其他类型的项目能像游戏编程一样提供如此优质的学习体验，这也是我认为所有开发者都应该尝试做游戏的原因。

此外，游戏本质上就是有趣的。毕竟，游戏的目标就是带来乐趣，而制作游戏的过程往往也充满乐趣（即使遇到功能不如预期的挫败感也在所难免）。在上一章中，我们确实也算制作了一个游戏。但我认为它严格来说并非一个游戏（我编写原始 Webix 版本时也并非以此为目标）；它更像是一个恰好带有趣味元素的应用程序。

不过，在本章和下一章中，我们将用 React Native 创建一个纯粹的游戏。在这个过程中，我们将不得不面对一些新问题，并寻找巧妙的解决方案，这些方案将为你提供对 React Native 的新见解，而这些见解可能是在开发更传统的应用时无法获得的。游戏编程的一部分就是寻找解决问题的新颖方法，让一切按你希望的方式运作，这在用 React Native 制作游戏时也不例外——它将为你提供与以往略有不同的视角。

那么，让我们直接开始，讨论一下我们要制作什么样的游戏。别误会，这不会是下一个《堡垒之夜》、《光环》或《愤怒的小鸟》。它不会让任何人在应用商店赚得盆满钵满，但作为一次学习体验，它足以达成目标。

## 我们要构建什么？

小时候，你玩过那种滑块拼图游戏吗？就是那种方形塑料板，上面有很多带数字的塑料方块可以滑动，目标是把方块按顺序排列好。没错，简单来说，这就是我们要构建的东西。在图 7-1 中，你可以看到它的样子。这确实不是一个复杂的概念，但无疑是一个正经的游戏。

![../images/467426_1_En_7_Chapter/467426_1_En_7_Fig1_HTML.jpg](img/467426_1_En_7_Fig1_HTML.jpg)

**图 7-1** FunTime 游戏

玩法极其简单：玩家点击一个方块，如果它紧邻空白区域，方块就会滑入空白处。游戏机制仅此而已。当玩家将所有方块排列成正确的顺序时，将获得奖励——比如，一些漂亮的色彩。稍后我们在查看代码时，会展示“你赢了！”的界面。当然，如果你在读实体书，就看不到那些色彩了，所以我建议你下载本书的配套资源包，构建这个应用，亲自玩上几分钟，亲眼看看（前提是你能解开拼图）。

此外，还会有一个“控制”菜单，为玩家提供一些选项，包括开始新游戏和控制棋盘上方块数量的能力。这将允许玩家通过增加方块数量来提高难度。稍后，我们在查看代码时也会展示这个界面。

正如我所说，这绝非一个复杂的游戏，但你会发现相关代码中包含一些新概念和有趣的方法。不过，在查看代码之前，我们先讨论一下整体结构和架构，因为这次的应用有点不同。

## 目录与代码结构

对于这个项目，我采用的方法与前两个应用略有不同。我不敢说这是更好还是更坏，只是有所不同。你在图 7-2 中看到的目录结构就暗示了这一点。

![../images/467426_1_En_7_Chapter/467426_1_En_7_Fig2_HTML.jpg](img/467426_1_En_7_Fig2_HTML.jpg)

**图 7-2** FunTime 目录结构

到现在，我希望我可以忽略 React Native 和 Expo 在搭建骨架应用时生成的样板文件、文件和目录，那么我们来谈谈这个应用特有的部分。

首先，你会看到两个目录，一个是新的，另一个你之前见过。`image` 目录依然是存放应用所需图片的地方。你可能有点意外，这个应用只需要一张图片：`won.png`。这是一张背景图，当玩家赢得游戏时会看到它。它就是一个大的渐变色图片，上面写着“你赢了！”几个字。我们稍后会再提到。

另一个目录名为 `functions`，顾名思义：一个存放 JavaScript 函数的目录。你在这个目录中看到的每个 JavaScript 文件都包含一个游戏所需的完整函数。它们分别是：

*   `alterMatrixSize.js`：当玩家想改变方块矩阵（也就是可供移动的方块数量）的大小时，会从控制菜单中调用此函数。
*   `buildMatrix.js`：包含负责在屏幕上绘制方块的函数。
*   `determineOutcome.js`：每次方块移动后，代码都需要检查方块是否按顺序排列、玩家是否获胜。该功能在此函数中。
*   `generateSolvableLayout.js`：正如你稍后会了解到的，滑块拼图游戏并非简单地随机放置方块就能开始。此函数确保起始的随机布局是可以解答的，不会导致游戏走入死胡同。
*   `tilePress.js`：我敢肯定你猜到了，这是一个当玩家点击方块时会被调用的函数，你猜对了。

我们将逐一查看这些函数，但为什么要这样拆分呢？为什么要将独立的函数放在各自独立的源文件中？原因在于，当我构建这个应用时，我意识到其中涉及的代码量并没有那么多。没错，这些代码确实有趣，但量并不多。你的第一反应可能是将所有代码都放在一个 `App.js` 文件中（当然，这个文件也在，因为它是我们的起点，也是构建高层应用结构的地方），但这样会导致源文件变得有点笨重。那么，是否要像之前那样将其拆分成组件呢？嗯，这个应用从某种意义上说，并不真正需要组件，或者至少不需要很多组件。而且，事实上，因为我想展示一些不用组件更容易演示的其他概念，将其组件化反而会适得其反。

所以，我的想法是：“好吧，这些函数每一个都代表一个独立的工作单元，是我可能想要隔离审视的东西”，因此有理由认为每个函数都应该放在自己的源文件中，于是我就这么做了。需要明确的是，我并非将此作为正确的方法来呈现，只是另一种方法。我认为接触不同的选择对开发者总是有益的。考虑到我之前提到，游戏常常让你跳出框架思考，我觉得这种结构也与这种思维相吻合。

关于整体结构，大致就是这些了。这是一个非常直接的应用。那么，现在就开始深入代码，看看 FunTime 是如何运作的吧。

### `package.json`

像我们通常开始的那样，从 `package.json` 文件开始，这里没有意外。

```json
{
  "name": "FunTime",
  "version": "0.1.0",
  "private": true,
  "devDependencies": {
    "jest-expo": "~27.0.0",
    "react-native-scripts": "1.14.0",
    "react-test-renderer": "¹⁶.4.1"
  },
  "main": "./node_modules/react-native-scripts/build/bin/crna-entry.js",
  "scripts": {
    "start": "react-native-scripts start",
    "eject": "react-native-scripts eject",
    "android": "react-native-scripts android",
    "ios": "react-native-scripts ios",
    "test": "jest"
  },
  "jest": {
    "preset": "jest-expo"
  },
  "dependencies": {
    "expo": "²⁷.1.0",
    "lodash": "*",
    "react": "16.3.1",
    "react-native": "~0.55.2",
    "prop-types": "latest"
  }
}
```

事实上，除了在依赖项中添加了 `lodash` 之外，其余都是样板代码。这个项目除了 `lodash`，完全是用纯 React Native 和 Expo 编写的——没有使用 `React Navigation`、`NativeBase` 或其他任何库。

### `app.json`

另一个配置文件，毫无疑问是 `app.json`，和之前的 `package.json` 一样，这里也没有任何意外之处。

```markdown
# 项目配置

```json
{
  "expo": {
    "name": "FunTime",
    "description": "一款 React Native 游戏",
    "icon": "images/appIcon.png",
    "splash": {
      "image": "images/splash.png",
      "resizeMode": "cover"
    },
    "version": "1.0.0",
    "slug": "funTime",
    "sdkVersion": "27.0.0",
    "ios": {
      "bundleIdentifier": "com.etherient.funTime"
    },
    "android": {
      "package": "com.etherient.funTime"
    }
  }
}
```

是的，同样，这些都是样板代码，都是你之前见过的内容。那么，我们开始看一些实际的代码吧。

## `App.js`

像往常一样，我们的主入口点是 `App.js` 文件，它的开头当然是我们熟悉的导入语句，但其中有一个是你之前没见过的。

```javascript
import React from "react";
import { Button, Image, Platform, Slider, Text, View } from "react-native";
import state from "./state";
import { Constants } from "expo";
```

## 应用状态 (`state.js`)

新导入的是 `state`。简单直接的解释是：我将顶级 React Native 组件的状态初始定义移到了一个单独的文件中。为什么？因为我可以！而且因为我需要在代码的不同地方多次使用它。回顾我们之前的项目，或者网络上的大多数示例，你会发现包含 `state` 的对象通常是在组件的构造函数中构建的。这种方法效果很好，因为你只需要在那一处定义该对象，所以将其从构造函数中外部化没有实际好处。然而，正如你将在这里看到的，有时你可能需要在代码的几个不同地方使用它。在这些情况下，将对象定义从构造函数中提取出来就很有意义。但随后你必须决定把它放在哪里。如果你需要它的多个地方恰好在同一个模块中，你可以将其设为模块内的全局变量。但如果它分布在多个模块中，你就需要考虑像全局作用域（或者可能是 `Redux`，但在我看来，在这种情况下这有点大材小用）这样的东西。不过，依我看来，一个更好的选择是将 `state` 做成一个独立的模块。在这里，位于 `state.js` 文件中的这个模块看起来是这样的：

```javascript
import { Dimensions } from "react-native";
```

我们稍后会需要屏幕的尺寸，所以先导入它。

```javascript
const controlAreaHeight = 80;
```

回顾游戏的截图，你会看到顶部的*控制菜单按钮*。`controlAreaHeight` 变量定义了该按钮所在区域的高度，我们稍后需要根据它进行一些尺寸计算，并且因为它会被多次用到，所以它必须是一个单独的变量（否则我们不得不在多个地方重复使用一个魔法值，而这两者都是非常糟糕的做法™️）。这在稍后构建拼图块时会用到。

```javascript
const { height, width } = Dimensions.get("window");
```

这里使用了解构赋值，将屏幕的宽度和高度获取到一些单独的变量中。

接下来，是时候定义并导出包含此应用状态的对象了。

```javascript
module.exports = {
  tiles: [],
  numberOfTilesAcross: 3,
  numberOfTilesDown: 3,
  screenUsableWidth: width,
  screenUsableHeight: height - controlAreaHeight,
  refs: {},
  virtualTiles: null,
  tileWidth: null,
  tileHeight: null,
  controlAreaHeight: controlAreaHeight,
  controlMenuVisible: false,
  controlMenuWidth: 380,
  controlMenuHeight: 480,
  controlMenuButtonDisabled: false,
  wonVisible: false,
  moveCount: 0,
  startTime: new Date().getTime()
};
```

正如我所说，这只是一个普通的 JavaScript 对象，非常类似于我们通常在组件构造函数中看到的内容。以下是每个状态属性的简要说明：

- `tiles`：拼图块 `View` 组件的数组。每个拼图块本身都是一个 React Native 的 `View` 组件，内部还包含其他组件，稍后你会看到。
- `numberOfTilesAcross`：矩阵横向的默认拼图块数量。用户可以更改此值。
- `numberOfTilesDown`：矩阵纵向的默认拼图块数量。用户可以更改此值。
- `screenUsableWidth`：屏幕横向可用于拼图块的空间。我们将用这个来计算每个拼图块的宽度。
- `screenUsableHeight`：屏幕纵向可用于拼图块的空间（这只是在*控制菜单按钮*顶部留出一些空间）。我们将用这个来确定每个拼图块的高度。
- `refs`：对各个拼图块 `View` 组件的引用。这稍后需要一些解释，因为表面上看来，考虑到已有 `tiles` 属性，这似乎是多余的，但是，请相信我，情况并非如此，我们很快就会讲到原因。
- `virtualTiles`：虚拟拼图块对象的数组。和 `refs` 一样，这需要一些解释，请稍安勿躁。
- `tileWidth`：单个拼图块的宽度。
- `tileHeight`：单个拼图块的高度（这个和 `tileWidth` 稍后在 `buildMatrix()` 方法中计算得出）。
- `controlAreaHeight`：*控制菜单按钮*占用的空间。显然，控制菜单是用户点击*控制菜单按钮*时看到的，用户可以在其中更改拼图块数量或开始新游戏。
- `controlMenuVisible`：`true` 表示显示控制菜单，`false` 表示隐藏。
- `controlMenuWidth`：控制菜单的宽度。
- `controlMenuHeight`：控制菜单的高度。
- `controlMenuButtonDisabled`：如果*控制菜单按钮*被禁用则为 `true`，如果启用则为 `false`。当控制菜单显示时，该按钮会被禁用。
- `wonVisible`：是否显示*你赢了！*屏幕？
- `moveCount`：玩家在本局游戏中的移动次数。
- `startTime`：当前游戏开始的时间。这将用于告知用户他/她花了多长时间获胜。

## “全局”导入

接下来，我们还有几个导入。

```javascript
global.alterMatrixSize = require("./functions/alterMatrixSize");
global.buildMatrix = require("./functions/buildMatrix");
global.determineOutcome = require("./functions/determineOutcome");
global.generateSolvableLayout = require("./functions/generateSolvableLayout");
global.tilePress = require("./functions/tilePress");
```

你尚未接触的一个概念是真正的全局作用域。通常，应避免使用全局作用域，以防命名冲突。同时，它也能让代码更规范，因为全局作用域中的内容可能在代码的意想不到的地方被修改，从而增加调试难度。但确实有些情况下，使用全局作用域完全合理。然而，在 React Native 应用中该如何实现呢？你加载的每个 JavaScript 文件都是一个独立模块，虽然你可以在模块中定义全局变量（该模块内的任何代码都能访问），但无法让某个内容在不同模块的代码中全局可用。当然，你可以创建一个模块来存放全局信息，然后在需要的地方导入该模块——之前的应用就是这样做的——但这并*不完全*等同于真正的全局作用域。

不过，React Native 提供了另一种方式：通过 `global` 对象实现。这只是一个 JavaScript 对象，所有模块的代码都能自动访问它。你可以将任何内容附加到该对象上，这些内容将在全局可用。这里我们有五个不同的函数，分别位于各自的模块中。我需要它们能在代码库的多个不同位置被访问。虽然我确实可以在每个需要它们的模块中导入它们，但我选择这种方式来演示 `global` 对象的使用。
```

然而，这种做法会带来一个小问题，不过它会在顶层 `App` 组件的构造函数中解决。代码如下：

```
export default class App extends React.Component {
constructor(inProps) {
super(inProps);
this.state = state;
global.alterMatrixSize = global.alterMatrixSize.bind(this);
global.buildMatrix = global.buildMatrix.bind(this);
global.determineOutcome = global.determineOutcome.bind(this);
global.generateSolvableLayout = global.generateSolvableLayout.bind(this);
global.tilePress = global.tilePress.bind(this);
}
}
```

这里有两个值得注意的地方。首先，组件的状态被设置为之前导入的 `state` 对象。除此之外，每个先前导入的函数都调用了 `bind()` 方法。这是因为前面提到的小问题：当这些函数执行时，它们必须在当前构造的顶层组件的上下文中执行；否则，`this` 关键字将无法指向正确的对象。我们可以编写不依赖 `this` 的函数代码，但这会使代码更复杂、不那么清晰简洁。因此，我选择确保它们拥有正确的上下文，即将它们绑定到正在构造的组件上。只要这些函数在组件构建前未被调用（事实确实如此），那么在构造函数中这样绑定就是完美的，能让一切井井有条，并在后续按预期工作。

## `render()`：控制菜单

现在，我们来讨论 `render()` 方法。这里确实有一些新内容，虽然概念上并不复杂，但代码量较大，所以我将分块讲解，首先看这部分：

```
render() {
let controlMenu = null;
if (this.state.controlMenuVisible) {
controlMenu = (

控制菜单

{
state.numberOfTilesAcross = this.state.numberOfTilesAcross;
state.numberOfTilesDown = this.state.numberOfTilesDown;
this.setState(state, buildMatrix);
}}
/>

横向格子数
 global.alterMatrixSize("across", inValue) }
/>
纵向格子数
 global.alterMatrixSize("down", inValue) }
/>

警告：更改网格大小将自动开始新游戏！

this.setState({
controlMenuVisible : false, controlMenuButtonDisabled : false
}) }
/>

);
}
}
```

如前所述，控制菜单是用户点击“控制菜单按钮”后看到的界面。最终效果如图 7-3 所示。

![../images/467426_1_En_7_Chapter/467426_1_En_7_Fig3_HTML.jpg](img/467426_1_En_7_Fig3_HTML.jpg)

`图 7-3`

控制菜单

首先要注意的是，这个界面实际上只是覆盖在主屏幕上方的内容。它不像其他应用那样跳转到新屏幕，你仍然能看到背后的格子。在解释实现方式之前，我们先聊聊代码的写法。

这里展示了一个条件渲染的示例，这在 React 和 React Native 应用中相当常见。我们要解决的问题是如何动态隐藏和显示元素，比如点击按钮时显示或隐藏控制菜单。在其他许多 UI 工具包中，你可以通过某个 `getComponent()` 函数获取对控制菜单的引用，然后调用 `hide()` 或 `show()` 方法。但在 React Native 世界中，这实际上是不可能的。（严格来说，*某种程度上*是可能的，后续你会看到，但通常这并不是标准做法；即使可行，也绝非*应该*采用的方式。）既然无法直接隐藏或显示组件，那该怎么办？显然，一定存在解决方案，否则 React Native 对我们而言就毫无用处了。

答案在于利用 React 本身的特性：当状态发生变化时，框架会智能地重新渲染需要更新的屏幕部分。更重要的是，这意味着组件的 `render()` 方法会再次被调用。基于这一原理，如果我们能改变渲染的内容，那么就可以选择不渲染部分组件层级。这实际上就实现了内容的隐藏。

事实上，我们正是这样做的。在 `if` 语句中检查了 `controlMenuVisible` 状态属性。如果为 `true`，变量 `controlMenu` 将包含要渲染的组件（请记住，这里的 JSX 会被解析，解析后的内容作为该变量的值）。如果 `controlMenuVisible` 属性为 `false`，则 `controlMenu` 变量值为 `null`。这意味着任何时候我们想显示控制菜单，只需执行：

```
this.setState({ controlMenuVisible : true });
```

### 隐藏与显示控制菜单

要隐藏它，我们执行相同的操作，但将其值设置为`false`。状态的变化将导致 React Native 调用`render()`方法，现在该方法会使用该逻辑，在隐藏时将`controlMenu`变量赋予`null`值，或在显示时赋予组件配置。你在之前的应用中使用 Redux 隐藏和显示模态对话框时已经看到了同样的概念，这在概念上没有区别，只是这里没有使用 Redux。

请暂时记住这一点，因为我们稍后会回到这里，了解使这一切工作的另一块拼图。不过，在此之前，让我们先讨论控制菜单的实际代码。基本结构是一个在屏幕上绝对定位的`View`组件。是的，你完全可以这样做。这是你第一次看到它，但实际上，整个应用都是基于绝对定位的，其工作方式与 CSS 中的绝对定位完全相同。宽度和高度取自`state.controlMenuWidth`和`state.controlMenuHeight`属性，而负责定位`View`的`left`和`top`样式属性则根据控制菜单自身的宽度和高度以及屏幕可用宽度和高度来计算（屏幕宽度减去菜单宽度再除以二，高度同理，这样可以使`View`居中）。控制菜单通过`borderRadius`样式属性设置为圆角，并使用`backgroundColor`属性和`rgba()`函数（指定颜色的红、绿、蓝、Alpha 分量）设置为半透明的紫色。其余样式设置了我们典型的 flex 布局，子元素在水平和垂直方向上都居中。

在父级`View`内部，我们首先找到另一个包含`Text`组件的`View`。这是控制菜单的标题文本，使用加粗、白色和更大的字号。

之后是另一个`View`，其中包含一个`Button`组件。这是“开始新游戏”按钮。点击时，首先将当前`numberOfTilesAcross`和`numberOfTilesDown`属性的值从当前`state`对象复制到规范的`state`对象中。如果不这样做，用户选择的拼图大小将在下一行代码执行时被覆盖，因为该行将状态设置为之前导入的`state`对象（记住，该对象包含默认的矩阵大小值）。

这里我们也有一个新的东西：注意`setState()`调用有两个参数？这是你以前从未见过的。以前，所有`setState()`调用都只有一个参数，即一个包含状态中应更改属性的对象。这里仍然如此。第一个参数确实是一个对象，恰好是起始的`state`对象（其中更新了 tiles across 和 tiles down 两个属性），但现在有了第二个参数。如果你注意到，它是之前导入的函数之一，即`buildMatrix()`函数。这是怎么回事？

实际上，对`setState()`的调用*始终*是异步的。它实质上是向 React Native 发出的一个请求，而不是直接的指令，要求其更新状态。这就像在说：“嘿，React Native，帮个忙，等你有空的时候更新一下状态，好吗？”但它可能不会立即发生，甚至可能在下一行代码执行时还未完成。大多数情况下，这无关紧要，因为它的执行速度非常快，很少会成为问题。但是，如果紧跟在`setState()`调用之后的代码依赖于状态更新，你就会遇到问题，因为`setState()`调用之后的代码可能会读取`state`并看到旧的值，而不是新的值。在这个特定的实例中，`buildMatrix()`函数（我们稍后会看到）非常依赖于`state`被更新。这就是第二个参数发挥作用的地方：它是一个函数，React Native 会在`setState()`调用完成后调用它。这确保了`buildMatrix()`在`setState()`完成之前不会执行，从而保证能看到新的值，正如我们所需要的那样。

之后是两组`Text`组件和`Slider`组件。`Text`组件只是`Slider`组件的标签，而`Slider`组件允许用户更改矩阵大小，即 tiles across 的数量（使用第一个`Slider`）和 tiles down 的数量（使用第二个`Slider`）。每个维度可以取值 3、4、5 或 6，由`minimumValue`、`maximumValue`和`step`属性定义。每个滑块初始值设为 3。我还使用`maximumTrackTintColor`将滑块轨道右侧的颜色设置为白色，使其更清晰可见。对于每个`Slider`，请记住，作为程序员，我们有责任更新状态，因此这项工作在`onSlidingComplete`处理程序属性中完成，该属性仅在用户手指离开滑块旋钮时触发（你也可以使用`onValueChange`，但它会在值每次变化时触发，在这种情况下其实没有必要）。然而，这不仅仅是更新状态属性那么简单，因为我希望每次更改时都能重新绘制拼图。因此，调用`alterMatrixSize()`，并传入被更改的方向（across 或 down）以及新值。我们稍后会查看该函数的作用，但简而言之，它会重新绘制拼图。

除了两个`Slider`和标签之外，还有一个包含子`Text`组件的`View`，它只是一个警告，提示更改`Slider`值将开始新游戏。

最后，我们还有另一个包含`Button`的`View`，用于关闭控制菜单。点击时，`controlMenuVisible`状态属性被设置为`false`，你应该记得，这将导致`render()`方法再次触发，并且由于条件渲染，这次将不再渲染控制菜单，从而将其隐藏。此时，控制菜单按钮将被禁用，因为你很快会看到，当控制菜单显示时，该按钮会被禁用，以防止用户重复触发它。因此，`controlMenuButtonDisabled`状态属性必须被重置为`false`，以重新启用该按钮。

## `render()`：你赢了！屏幕

解决了控制菜单之后，我们还需要考虑另一个伪覆盖层，即用户赢得游戏时（以及如果赢得的！）会看到的屏幕。同样，这里我们需要动态地隐藏和显示某些内容，因此我们将使用与控制菜单相同的条件渲染技巧。

```
let wonScreen = null;
if (this.state.wonVisible) {
  const elapsedTime = Math.round(
    (new Date().getTime() - this.state.startTime) / 1000
  );
  wonScreen = (
    <View>
      <Text>您用了 {this.state.moveCount} 步获胜</Text>
      <Text>游戏持续了 {elapsedTime} 秒</Text>
      <Button
        title="新游戏"
        onPress={() => {
          state.numberOfTilesAcross = this.state.numberOfTilesAcross;
          state.numberOfTilesDown = this.state.numberOfTilesDown;
          this.setState(state, buildMatrix);
        }}
      />
    </View>
  );
}
```

虽然在实际设备上看到这个“你赢了！”屏幕效果要好得多（因为颜色），但我还是在这里展示它，如图 7-4 所示。

![../images/467426_1_En_7_Chapter/467426_1_En_7_Fig4_HTML.jpg](img/467426_1_En_7_Fig4_HTML.jpg)

**图 7-4** “你赢了！”屏幕（在真实设备上，其五彩斑斓的视觉效果会更加出色）

在检查`wonVisible`状态属性值的`if`语句（记住，这就是条件渲染的工作方式）中，第一行代码决定了玩家赢得游戏所花费的时间。如你所见，游戏开始时，状态的`startTime`属性会被设置为当前时间，因此只需用当前时间减去该值即可得到经过的时间。

接下来是组件定义，首先是一个封闭的`View`组件，它与控制菜单一样，采用了绝对定位。因为我希望这个覆盖层出现在`Control Menu Button`下方，所以`top`样式属性使用了`controlAreaHeight`状态属性的值，因为这是避免遮挡按钮所需下移的距离。

在该`View`内部，首先是一个`Image`组件，用于展示`images`目录中的`won.png`图片。这里有三个值得注意的地方。首先，`resizeMode`属性被设置为`stretch`，这将确保无论设备屏幕的物理尺寸如何，图片都会在两个方向上拉伸以填满屏幕。其次，`fadeDuration`属性被设置为零。这样做是必要的，因为在安卓设备上，图片默认会淡入显示（但在 iOS 上不会）。这看起来很棒，但它带来了一个问题：告知玩家所用时间和步数的文本以及按钮并不会淡入。实际情况是，玩家会先看到这些元素，然后包含“You Won!”文字的渐变图像才会淡入。坦白说，这看起来很糟糕！有三种可能的解决方案。你可以让这些元素与`Image`一起淡入，或者等到淡入完成后再显示它们，又或者让`Image`完全不淡入。第一个选项实现起来很复杂，因为淡入效果是由 React Native 控制的，所以无法接入其淡入过程。你必须计算出淡入所需的时间，并同时运行一个并行的淡入动画，以便两者大致在同一时间完成。理论上可行，但操作棘手。第二个选项同样难以实现，因为没有`Image`淡入完成的回调钩子，所以我们的代码无法在淡入完成时被通知去显示那些元素。最终，将`fadeDuration`设置为零实现了第三个选项，并完全规避了这个问题。第三点需要注意的是，`width`和`height`样式属性被设置为屏幕的尺寸。这应该会使`resizeMode`设置变得无关紧要，但同时设置这两个属性可以绝对确保图片的尺寸正确。

在`Image`之后是外部`View`的另一个子元素，它本身也是一个`View`。这个`View`将包含用于显示移动步数和游戏时长的两个`Text`元素，以及“开始新游戏”按钮。这样做有一个特定的原因。看到`top`样式属性的设置了么？这个`View`的位置是相对于屏幕底部的。这确保了无论屏幕高度如何，该`View`与“You Won!”文本之间都能保持合理的距离。实际上，该文本与这个`View`之间的间距可以根据屏幕的物理尺寸灵活调整，但此`View`将始终位于距屏幕底部 240 像素的位置，这足以显示其内容，无论屏幕大小如何。

如前所述，在这个`View`内部有三个元素：两个`Text`组件和一个`Button`组件。我认为它们很直接明了，因此无需详细剖析，除了`Button`的`onPress`处理函数。在这种情况下，我们再次需要设置当前的行列拼块数量，否则它们会被覆盖，如之前所述。这里同样适用，所以我们在这里也必须处理好这一点。

最后，基本应用布局

到目前为止，你会发现我们还没有从这个`render()`方法中返回任何内容。我们有的只是两个变量——`controlMenu`和`wonScreen`，它们的值要么是`null`（如果当前不可见），要么是 React Native 组件。我们实际上还没有*使用*它们。我们还没有定义并返回主应用布局。这正是下一段代码要做的事情，在这里，你终于可以看到条件渲染这个拼图中缺失的那一块。

```
return (
  <View style={{flex: 1, alignItems: 'stretch', backgroundColor: 'black'}}>
    <View style={{position: 'absolute', width: '100%', top: StatusBar.currentHeight}}>
      <ControlMenuButton
        disabled={this.state.controlMenuButtonDisabled}
        onPress={() => {
          this.setState({
            controlMenuButtonDisabled : true,
            controlMenuVisible : true
          })
        }}
      />
    </View>
    {wonScreen}
    {controlMenu}
    {this.state.tiles}
  </View>
)
```

开头很简单：一个单一的`View`组件，这与 React Native 应用通常的情况一样，用于容纳我们的应用布局。同样像往常一样，它设置了`flex: 1`以确保填满屏幕。但这一次，`alignItems`被设置为`stretch`，以便子元素拉伸填满宽度。这是为了`Control Menu Button`而做的，使其横跨整个屏幕（拼块本身有定义的宽度，因此它们不会被拉伸；定义子元素的宽度将始终覆盖此类拉伸）。我还将`backgroundColor`设置为黑色，而不是默认的白色，因为在我看来这样更好看。

在父`View`内部是另一个`View`，它容纳了`Control Menu Button`。请注意，它采用了绝对定位，并设置为占屏幕宽度的 100%。`top`位置考虑了安卓设备上状态栏的高度，正如你之前所见。在`View`内部是`Control Menu Button`。它可以根据`controlMenuButtonDisabled`状态属性的值被禁用。你之前看到了它在何处被启用，现在你将看到它在何处被禁用——就是现在。`onPress`处理函数在做这件事的同时，还通过将状态中的`controlMenuVisible`设置为`true`来显示控制菜单。请记住，这两个状态更改都会触发重新渲染，这意味着`render()`方法将再次执行，而这一次，条件渲染将被启动以显示控制菜单（并且`Control Menu Button`将因其`disabled`属性被设置为状态中的`controlMenuButtonDisabled`值而被禁用）。

在内部`View`之后是三个 JSX 值，它们似乎凭空漂浮在那里。你应该一眼就能认出前两个——正是那两个条件渲染变量。这就是条件渲染生效的魔法：如果这些变量是`null`，React Native 就会简单地跳过它们，不执行任何操作。然而，如果它们是组件定义，它们就会被插入，就好像它们的代码就在那里一样，从而在本质上`有条件地`渲染它们。很巧妙，对吧？

最后一个“自由漂浮”的值是`this.state.tiles`，如果你猜想这就是拼块本身所在，那么你完全正确。不过，我们需要构建这些拼块，这是在恰当命名的`buildMatrix()`函数中完成的，接下来我们就要研究这个函数。实际上，你可以在`componentDidMount()`方法中看到它的调用位置。

```
componentDidMount() {
  this.setState(state, buildMatrix);
}
```

我们再次遇到了需要确保`setState()`调用在我们尝试构建拼块之前完成的情况，因此我们使用了`setState()`的回调函数，而回调函数就是`buildMatrix()`函数本身。

## 函数，第一部分

如前所述，我决定将这个应用中的代码分解成独立的函数，并让每个函数成为自己的模块。我认为这是一种逻辑清晰的结构方式，并且便于在编写代码时知道该加载哪个源文件。本章我将讨论两个函数，其余部分将在下一章介绍。那么，我们从上一节简要讨论过的`buildMatrix()`开始。

### `buildMatrix()`

我用术语`矩阵`来描述你在屏幕上看到的瓷砖网格以及生成该矩阵的代码。其中的瓷砖位于 `functions` 目录下的 `buildMatrix.js` 文件中。作为一个典型的 JavaScript 模块，它以几个导入语句开头。

```
import React from "react";
import { Animated, Text, TouchableWithoutFeedback, View } from "react-native";
```

要让这个功能运行起来，我们并不需要从 React 或 React Native 中引入太多东西，但考虑到瓷砖会在屏幕上滑动，我们需要用到 `Animated` API。当然，你之前已经见过其他组件了，所以这里没什么新鲜的。

之后，我们通过将 `module.exports` 设置为一个函数来开始编写代码，因为在这个案例中（实际上，在所有功能模块中），这就是我们想要导出的全部内容。

```
module.exports = function() {
const screenUsableWidth = this.state.screenUsableWidth;
const screenUsableHeight = this.state.screenUsableHeight;
const numberOfTilesAcross = this.state.numberOfTilesAcross;
const numberOfTilesDown = this.state.numberOfTilesDown;
```

为了构建瓷砖并将它们排列成网格，我们需要知道一些信息，也就是屏幕的宽度和高度，以及网格在横向和纵向上各有多少块瓷砖。幸运的是，这些信息都保存在状态中，所以我们只需把它们抓取到一些局部变量中以加快速度，就可以开始工作了。

接下来要确定每块瓷砖的宽度和高度。

```
const tileWidth = Math.floor(screenUsableWidth / numberOfTilesAcross);
const tileHeight = Math.floor(screenUsableHeight / numberOfTilesDown);
```

利用屏幕尺寸来设置瓷砖大小，这样它们就能填满屏幕。当然，如果瓷砖尺寸固定不变，事情会简单得多，但在大屏幕设备上，如果瓷砖太小，就会留下大量空白区域。因此，动态计算尺寸要合理得多。当然，可能会有一些剩余空间，我们需要知道这一点，以便让瓷砖居中。现在就来计算这些空间。

```
const spaceLeft =
Math.floor((screenUsableWidth - (numberOfTilesAcross * tileWidth)) / 2);
const spaceTop =
Math.floor((screenUsableHeight - (numberOfTilesDown * tileHeight)) / 2);
```

现在我们知道瓷砖左侧和上方有多少空间了，这也同时告诉我们右侧和下方的空间有多少，因为这是对称的，这样瓷砖在屏幕上看起来就会居中且美观。

接下来，我们必须确定瓷砖在屏幕上的随机顺序。如果我们有一个 3 × 3 的矩阵，那么当然，瓷砖编号为 1 到 8，外加一个空格。我们需要让这些瓷砖随机排列，但有一个问题。事实证明，并非所有随机排列的瓷砖布局都可解。有时，初始排序会导致游戏永远无法获胜。虽然我和大家一样喜欢有挑战性的游戏，但一个实际上无法获胜的游戏可没什么意思。所以，我们需要调用一个函数。

```
let tileNumbers = global.generateSolvableLayout();
```

等我们完成 `buildMatrix()` 之后，再来研究 `generateSolvableLayout()` 函数，但现在，我们只需要知道它正如其名：它返回一个随机排序的瓷砖编号数组，并且保证这个顺序是可解的。

拿到这个数组后，我们就可以开始构建瓷砖了。每块瓷砖最终都是一个采用绝对定位的 React Native `View` 组件。

```
const tiles = [];
const virtualTiles = [];
let tileCount = 0;
```

`tiles` 数组将包含这些 `View` 组件，而 `tileCount` 只是一个计数器变量，用来判断我们是否已经构建了所有瓷砖。剩下的就是空白瓷砖了，因为那块瓷砖需要稍微不同地处理。`virtualTiles` 数组才是关键所在。基本思路是，我们需要一种简单的方法来判断瓷砖是否处于正确的顺序，即玩家获胜。然而，如果我们创建 `View` 组件并将它们扔进 `tiles` 数组（这正是我们在这里要做的），这些瓷砖会在屏幕上实际移动，这意味着 `tiles[0]` 引用的 `View` 组件在屏幕上可能实际是第五块瓷砖。因此，我们不能仅仅检查 `tiles` 数组并确保瓷砖编号完美地按升序排列。不，我们需要一种方法来分别追踪瓷砖的*逻辑*位置和*物理*位置。这种逻辑位置在某种意义上是一种*虚拟*位置，这就是变量名的由来。当瓷砖在屏幕上移动时，我们要做的就是在 `virtualTiles` 数组中移动它们。所以，如果屏幕上的第一块瓷砖编号为 1，第二块瓷砖编号为 2，那就意味着 `virtualTiles[0]` 的瓷砖编号是 1，`virtualTiles[1]` 的瓷砖编号是 2。如果因为玩家的操作它们交换了位置，那么我们只需交换 `virtualTiles[0]` 和 `virtualTiles[1]` 中的指针即可。然后，我们可以在移动后遍历 `virtualTiles`，查看瓷砖编号是否为 1 到 8，如果是，则玩家获胜。当然，瓷砖不能像那样直接交换。它们只能移入空白区域，但概念是一样的。

> **注意：** 我最初的方法是在每个 `View` 组件上添加一个额外的属性来指定其瓷砖编号。这样，与其在单独的数组中交换指针，我只需在两个瓷砖变换位置时交换它们的编号即可。理论上，这样是可行的，但坦率地说，结果在概念化和管理上更困难，所以我选择了单独的数组。我从事游戏开发已有 40 年之久，但即便有这么多经验，有时你不真正动手尝试，就不知道什么方法有效或什么方法最好，我想，这在任何类型的编程中都是如此。

那么，由于我们正在构建一个瓷砖矩阵，这意味着我们在处理行和列，也就意味着我们的代码应该采用两个循环的形式，这正是你接下来看到的：

```
for (let row = 0; row < numberOfTilesDown; row++) {
const rowArray = [];
virtualTiles.push(rowArray);
```

实际上，`virtualTiles` 数组是一个数组的数组，每个元素都是矩阵中的一行，因此在外层 `row` 循环的每次迭代中，都会有一个新数组被推入 `virtualTiles`。

```
for (let col = 0; col < numberOfTilesAcross; col++) {
const tileNum = tileNumbers[tileCount];
const refID = `refID_${tileCount}`;
const left = spaceLeft + (col * tileWidth);
const top = this.state.controlAreaHeight + spaceTop + (row * tileHeight);
```

实际的方块是在内部的 `col` 循环中创建的。首先，我们从 `tileNumbers` 数组中获取下一个方块编号，该数组由 `generateSolvableLayout()` 提供。这告诉我们方块上的数字是什么。接下来，我们必须为方块构造一个唯一的 ID，至于为什么要这样做，稍后会解释，因此现在先跳过。我们还需要确定方块的物理位置，这意味着计算 `left` 和 `top` 样式属性。`left` 属性的计算方式是将列号乘以方块的宽度，然后加上之前确定的 `spaceLeft` 值。对于 `top`，稍微复杂一些，但也只是略微复杂：将行号乘以方块的高度，然后像 `spaceLeft` 一样加上 `spaceTop` 值，并且还要加上状态中的 `controlAreaHeight`，这样所有方块都会位于“控制菜单按钮”下方。

接下来，我们需要做一些逻辑判断：如果跟踪已构建方块数量的 `tileCount` 变量比矩阵中总方块数少 1，那么就该渲染空白方块了。为了实现这一功能，我们确实需要一个 `View` 组件，但它包含的内容会比普通方块少得多，我相信你也能合乎逻辑地推断出这一点。

```
if (tileCount === (numberOfTilesAcross * numberOfTilesDown) - 1) {
rowArray.push({ refID : refID, tileNum : 0 });
tiles.push(
 <View
 ref={(inRef) => {
 const refs = this.state.refs;
 refs[refID] = inRef;
 this.setState({ refs : refs });
 }}
/>
);
```

是的，确实没有太多内容。首先，一个新元素被推入 `rowArray` 数组中，该元素包含 `refID` 值以及文件的实际编号，可以说是它的“面值”。在这种情况下，由于这是我们的空白方块，它有一个特殊值 0。这一切都在构建我们的 `virtualTiles` 数组的数组。之后，我们必须创建一个实际的方块，这就是 `View` 组件被推入 `tiles` 数组发挥作用的地方。

然而，作为该组件定义的一部分，有一些新的且令人兴奋的东西，这又回到了你之前看到的 `refID`。正如你将在第 8 章中看到的，我通过按功能分解问题的方法把自己逼到了墙角。基本上，当单个方块被点击时，我需要能够访问它们，但我无法（嗯，至少不是轻易地）做到。我需要另一种方式来实现这一点，而 React Native 恰好提供了这样一个替代方案。在此之前，如果你一直有留意本书的内容，你会注意到你从未见过类似下面的代码：

```
document.getElementById("").doSomething();
```

换句话说，你从未见过先获取组件引用然后对其进行操作的代码。这是因为在大多数情况下，你无法做到！而且，这很大程度上是设计使然。在 React Native 以及一般的 React 中，你应该通过状态来完成所有事情。这就是你常听到的单向数据流。这意味着父组件包含自身及其所有子组件的状态，然后状态的元素仅通过 props 向下传递给子组件。如果子组件需要以某种方式与父组件通信，这必须严格通过状态更新来完成。换句话说，数据仅沿组件层次结构向下流动。（从父组件在子组件中设置状态值，数据是流动的，但只是单向的，因此有时被称为单向或单方向数据流。）这个概念甚至延伸到你如何处理组件的方式，也就是说，通常你只能通过 `this` 引用获得对它所在组件代码的引用，并且你通常不能轻易地通过 ID 获取层次结构中另一个组件的引用。考虑到单向数据流，这是有道理的。如果你可以轻松获取其他组件的引用并修改它们，那么数据就可能向各个方向流动，并且不会始终由 React 管理，这会让事情变得更复杂且容易出错。然而，有时候，你真的需要直接与某个组件交互，也就是在组件上触发函数、读取 prop 或执行其他操作。React Native 为此提供了一种称为 refs 的机制，refs 是“references”的缩写。它的工作原理非常简单，你可以在这里的 `if` 分支中创建的 `View` 中看到。`ref` 属性是一个函数，它会接收一个指向正在构建的组件的引用。然后你可以用它做任何想做的事，但开发人员最典型的行为是将该引用存储在某处以备后用。在这里，它被存储在 `state` 对象的 `refs` 属性中。`refs` 属性只是一个对象，其键是以 `refID_<tileCount>` 形式构建的 `refID` 值。这样，每个方块都有一个唯一的 ID，我们只需在 `refs` 对象中获取与给定键关联的值，就能获得对该 `View` 组件的引用。一旦添加了引用，只需调用 `setState()`，传入更新后的 `refs` 对象，就可以了。在第 8 章中，你将看到这些 refs 是如何以及为什么被使用的，但现在只需记住存在这些引用，并且它们允许我们通过 ID 访问方块，因为这一点很重要。

现在，刚才我们讲的是用于判断我们是在构建真正的方块还是特殊的空白方块的 `if` 分支。相信你已经猜到，`else` 分支是我们构建真正方块的地方。

```
} else {
rowArray.push({ refID : refID, tileNum : tileNum });
tiles.push(
 <View
 ref={(inRef) => {
 const refs = this.state.refs;
 refs[refID] = inRef;
 this.setState({ refs : refs });
 }}
 style={[
 {
 position : "absolute",
 backgroundColor : "#d08080",
 flex : 1,
 alignItems : "center",
 justifyContent : "center",
 borderWidth : 10,
 borderTopColor : "#80a080",
 borderLeftColor : "#80a080",
 borderBottomColor : "#c0f0c0",
 borderRightColor : "#c0f0c0",
 borderStyle : "solid",
 borderRadius : 20
 },
 {
 left : new Animated.Value(left),
 top : new Animated.Value(top),
 width : tileWidth - 4, height : tileHeight - 4
 }
 ]}
 >
 <TouchableOpacity onPress={() =>
 global.tilePress(refID) }>
 
 <Text style={{ fontSize: 32, fontWeight: "bold" }}>
 {tileNum}
 </Text>
 
 </TouchableOpacity>
 </View>
 );
}
```

```
tileCount = tileCount + 1;
}
}
```

首先，一个虚拟方块被推入 `rowArray`，就像 `if` 分支中一样，但这一次，方块编号通过 `tileNum` 变量从 `tileNumbers` 数组中动态获取，因此方块的牌面值由 `generateSolvableLayout()` 返回的顺序决定。

接下来，定义物理方块的`View`组件。因为我们希望方块在屏幕上滑动，所以需要用到`Animated` API。要使用此 API，被动画化的组件必须支持该 API。只有少数组件支持它，但最重要的是`View`组件本身，或者更具体地说，`Animated.View`组件。所以，这是这里定义的顶层组件。

由于这些方块是一个集合的一部分，React Native 会要求每个方块都有一个`key`属性，即使我们在这里不需要它，因此使用了`tileCount`的值，它只是一个计数器变量。

与空方块一样，我们必须在此方块的`state.refs`中捕获一个引用，因此照此操作，方法和之前一样。

`View`的`style`主要是一些视觉上的点缀，例如圆角和颜色，但关键的一点是方块是绝对定位的。当然，这是这一切的关键，因为我们需要能够自行移动单个方块。请注意，`width`和`height`属性都减少了四个像素，这为每个方块周围引入了几个像素的内边距。我认为这比让它们彼此紧挨着看起来更好。

使用`Animated` API 的另一个要求是，需要动画化的`style`属性必须使用“可动画化”的值。要使属性的值通过`Animated` API 可动画化，我们不能只设置“裸”值。相反，我们必须使用`Animated.value()`函数——更准确地说，是它返回的对象——来包装它们。在这里，`left`和`top`样式属性使用此函数包装了之前为它们计算的值。如果做不到这一点，我们的动画将无法正常工作。

然后，在这个`Animated.View`组件内部是一个`TouchableWithoutFeedback`组件。这只是一个响应触摸事件且不提供任何系统特定视觉反馈的包装器。在这种情况下，视觉反馈是方块移动，因此 Android 或 iOS 无需执行它们通常所做的任何事情。此组件的`onPress`属性调用`global`作用域中的`tilePress()`函数，并注意它将`refID`传递给它。我们将在下一章回到这一点，但这就是我们首先需要做所有这些引用相关工作的原因。（嗯，这样，并且它也给了我一个介绍引用概念的机会，我认为这和一个*真正的*技术原因一样好！）另外要注意，这个`TouchableWithoutFeedback`组件的`width`和`height`是先前计算的一个方块的尺寸。这样，触摸事件就会在方块的任何位置触发，而不仅仅是中间某个小区域。

最后，在`TouchableWithoutFeedback`内部是一个常规的`View`，它包含一个居中的常规`Text`组件，其中包含方块的牌面值。之后，`tileCount`递增，下一个循环迭代开始。

两个循环都结束后，剩下的唯一事情就是用我们刚才所做的一切来更新状态。

```
this.setState({
tiles : tiles, virtualTiles : virtualTiles,
tileWidth : tileWidth, tileHeight : tileHeight
});
```

现在，我们有了一个已填充的方块`View`对象集合（`tiles`），一个包含引用 ID 和方块编号（牌面值）的对象的`virtualTiles`集合，以及计算出的方块宽度和高度，这些信息我们稍后（在第 8 章）动画化方块移动时会用到。

至此，屏幕上已经有了一个方块网格！但是，等式中还缺少一部分，那就是我之前说过会回来讲的`generateSolvableLayout()`函数。好吧，它来了。

### `generateSolvableLayout()`

还记得我之前说过，如果你只是随机排列方块，有时会得到无法解开的排列吗？`generateSolvableLayout()`函数负责确保这种情况不会发生（从而确保没有愤怒的玩家因为我们无谓地让他们沮丧而找上门来）。在我们看代码之前，先更笼统地谈谈其背后的逻辑。

这些拼图之一是否能在当前排列下被解开，是基于*逆序*的概念。一个逆序仅指一对牌面值顺序与最终应有顺序相反的方块。换句话说，如果方块二挨着方块一，这就是一个逆序（方块一挨着方块二则*不是*逆序）。方块对指的是彼此紧挨着的方块，并且这包括考虑边缘。换句话说，如果你在一个 3×3 的矩阵中有一行编号为三、一、二的方块，你就有两个逆序：三和一，以及三和二。三和一的逆序是明显的，但三和二的逆序则不直观，但它确实是一个逆序，因为你必须考虑该行对面最远处的方块（换句话说，“考虑边缘”）。

有了这些信息，如果你推理一下，规则就变得简单了：如果当前方块排列的逆序总数是奇数，则此排列无法解开。如果是偶数，则可以解开。

现在我们知道了判断可解性的规则，让我们看看实现它的代码，从模块中的一个导入开始。

```
const lodash = require("lodash");
```

我们将使用`lodash`来随机化数组，因为它很擅长这个，并且可以节省我们一些时间和精力。导入之后，定义了一个变量：

```
const testWin = false;
```

问题是我现在玩这些滑块拼图不如小时候那么厉害了。我以前可以快速轻松地通关，但在开发这个应用时，我需要在开发“你赢了！”屏幕时多次解开拼图。为了不必每次都挣扎几分钟，我引入了这个变量。当设置为`true`时，`generateSolvableLayout()`函数返回的数组将立即为获胜顺序。这意味着要测试，我只需要将最后一个方块滑入空白区域然后再滑回，这会触发判定我获胜的逻辑。

现在，来看函数本身，我会将其分解以便于理解。

```
module.exports = function() {
const numberOfTilesAcross = this.state.numberOfTilesAcross;
const numberOfTilesDown = this.state.numberOfTilesDown;
```

自然，我们必须知道横向和纵向的方块数量。判断可解性的逻辑不基于方块数量而改变，但逻辑当然需要知道这个信息。

```
let tileNumbers = [];
for (let i = 1; i < numberOfTilesAcross * numberOfTilesDown; i++) {
tileNumbers.push(i);
}
```

第一步是生成一个有序的值数组。我们将打乱这个数组并测试结果数组是否可解，所有这些都在一个`while`循环内完成。

```
let isSolvable = false;
while (!isSolvable) {
tileNumbers = lodash.shuffle(tileNumbers);
if (testWin) {
tileNumbers = [ 1, 2, 3, 4, 5, 6, 7, 8, 0 ];
isSolvable = true;
continue;
}
```

在循环内部，我们打乱刚生成的数字数组，使用`lodash.shuffle()`函数，因为我们在这里应该生成随机排列。现在，如果`testWin`标志设置为`true`，意味着我们需要特殊的测试用例，那么`tileNumbers`会被覆盖为正确、已定义的顺序。请注意，这个测试仅适用于 3×3 矩阵，因为`tileNumbers`中有九个元素。（当然，你可以扩展数组来测试更大的矩阵大小，但这没有实际意义。如果所有胜利逻辑在 3×3 矩阵下正常工作，它将在任何大小的矩阵下正常工作。）最后，`isSolvable`标志设置为`true`，这样在`continue`之后就不会再进入循环迭代，从而有效结束循环。

然而，如果我们不是处理测试场景，就该开始计算逆序数了。

```
const numberOfTiles = numberOfTilesAcross * numberOfTilesDown;
let inversionCount = 0;
for (let i = 0; i < numberOfTiles; i++) {
    for (let j = i + 1; j < numberOfTiles; j++) {
        if (tileNumbers[i] > tileNumbers[j]) {
            inversionCount = inversionCount + 1;
        }
    }
}
isSolvable = (inversionCount % 2 === 0);
}
return tileNumbers;
};
```

我们需要遍历行和列，并检查每个图块旁边的图块（当旁边有图块时，因为记住，我们可能遇到每行开头和结尾的边缘情况，这会破坏逻辑）。每当我们遇到一个逆序，我们就递增`inversionCount`变量，最后，我们将`isSolvable`设置为检查`inversionCount`是奇数还是偶数的结果。如果它是奇数，我们生成另一个随机排列并重试。否则，`tileNumbers`返回给调用者，调用者现在知道它有一个可解的随机图块排列可供使用。

## 总结

在本章中，我们开始构建我们的 React Native FunTime 滑动拼图游戏。在这个过程中，你看到了一些新的有趣的东西，包括全局变量、refs、一种基于函数的代码组织方式、绝对布局，以及深入组件内部以满足我们的需求。

在本书的最后一章，第[8]章中，我们将完成对构成 FunTime 的代码的审视，并了解一些新的有用技巧，以使你的 React Native 开发更加灵活。我们将继续跳出框架思考，以便让你有机会拓展对 React Native 及其所能实现的功能的视野。

## 8. 是时候找点乐子了：一个 React Native 游戏，第二部分

在上一章中，我们开始了构建 FunTime 的过程，这是一个小巧的 React Native 滑动拼图游戏。你看到了整体架构、如何使用绝对定位布局界面，以及如何构建图块网格。

你`没有`看到的一件事是实际的游戏！我的意思是，了解图块是如何构建和显示在屏幕上的很棒，了解控制菜单如何工作也很棒，但这些都不能构成一个游戏。它们只是制作了一个，嗯，图块绘制应用。

因此，在本章中，我们将研究使这个游戏成为游戏的两个函数，以及使控制菜单正常工作所需的另一个函数。最后，你将全面了解这个游戏是如何工作的。

## 函数，第二部分

只剩下三个函数，两个使游戏工作（`tilePress()`和`determineOutcome()`函数）和一个（`alterMatrixSize()`函数）实现控制菜单更改矩阵大小的功能。前两个函数有点长，但并非难以忍受，而最后一个则非常简短。

让我们从可能是最长且最重要的一个开始——`tilePress()`。

### tilePress()

正如你在上一章中所记得的，每个图块作为其一部分，都有一个`TouchableWithoutFeedback`组件，这使得图块能够响应触摸事件。当被点击时，会调用`tilePress()`函数并传入图块的 ID。`tilePress()`函数自然位于`tilePress.js`文件中，开头如下：

```
import { Animated } from "react-native";
```

因为这段代码的主要任务本质上是在触摸时移动图块（假设一个图块紧挨着空白图块），所以我们需要`Animated` API。稍后你将看到如何使用它，但首先，我们必须开始实际的函数。

```
module.exports = function(inRefID) {
if (this.state.controlMenuVisible) { return; }
```

我们在这里导出一个单一函数，正如你在其他情况下所见，因此`module.exports`引用指向该函数。之后，我们有一些快速的“短路”逻辑：如果控制菜单可见，则图块不应响应触摸。没有这个，用户实际上可以在控制菜单可见时滑动图块，这看起来是错误的。更重要的是，它实际上可能导致一些破坏，或者至少是一些特殊的情况，因为如果用户在控制菜单可见时恰好赢了游戏，与该事件相关的逻辑就会启动，我们就会遇到一个真正不允许出现的情况。

接下来，我们有一个变量定义。

```
const tile = this.state.refs[inRefID];
```

图块的 ID 被传入函数，这样我们就可以获取到图块本身的引用，即包含的`Animated.View`组件，并且你将在第[7]章中回忆，我们使用了 refs 机制来捕获该引用并将其存储在`state`中的`refs`对象中，以 ID 为键。现在，我们可以直接操作图块对象，而无需将这个函数附加到每个图块实例所带来的困难。

现在的任务是在我们的虚拟图块对象集合中找到这个图块，并记录它在矩阵中的位置。这对于检查该图块周围的图块以查看是否有空白图块是必要的，因为只有这样才能移动图块。所以，首先，必须设置一些变量来完成后续工作。

```
const virtualTiles = this.state.virtualTiles;
let virtualTile = null;
let tileLoc = null;
const numberOfTilesAcross = this.state.numberOfTilesAcross;
const numberOfTilesDown = this.state.numberOfTilesDown;
```

获取对`state`中`virtualTiles`的引用，只是为了性能。特别是在游戏编程中，尤其是在循环中（这正是接下来的情况），避免扩展作用域查找总是一个好主意。因此，在局部作用域中获取引用会有所帮助，即使它不会带来巨大的差异。

`virtualTile`和`tileLoc`变量将用于在找到图块后引用它，并分别存储其在矩阵中的 x 和 y 位置。

最后，与`virtualTiles`一样，`numberOfTilesAcross`和`numberOfTilesDown`也被获取到局部作用域中，因为它们将在循环内部使用。

说到循环，我们遇到的第一个循环——实际上是前两个——用于查找图块：

```
for (let row = 0; row < numberOfTilesDown; row++) {
const rowArray = virtualTiles[row];
for (let col = 0; col < numberOfTilesAcross; col++) {
const vt = rowArray[col];
if (vt.refID === inRefID) {
virtualTile = vt;
tileLoc = { row : row, col : col };
break;
}
}
}
```

我们遍历`virtualTiles`数组（一个数组的数组）中的行和列，寻找`refID`与传入值匹配的图块。请记住，在此刻，虽然我们引用了包含所有图块内容的`Animated.View`，但我们在`virtualTiles`中没有该图块的引用，因为这并不是简单的映射结构，而是一个数组的数组。所以，为了找到它，我们必须去查找。我们必须要找到它，因为`virtualTiles`中包含了我们所需的信息：既要确定该图块是否可以移动（如果空白格就在其旁边），也要确定移动是否会导致胜利（因为`virtualTiles`中的每个对象都包含`tileNum`属性，用以指定图块的面值）。一旦找到图块，我们将其引用存储在`virtualTile`中，并创建一个由`tileLoc`引用的对象，该对象告诉我们图块所在的行（`row`）和列（`col`）。

接下来，我们必须获取该图块上、下、左、右四个方向图块的引用：

```javascript
let virtualTileLeft = null;
let virtualTileRight = null;
let virtualTileAbove = null;
let virtualTileBelow = null;
```

这四个变量将分别引用那些图块，获取引用的实际代码如下：

```javascript
try {
virtualTileLeft = virtualTiles[tileLoc.row][tileLoc.col - 1];
} catch (e) { }
try {
virtualTileRight = virtualTiles[tileLoc.row][tileLoc.col + 1];
} catch (e) { }
try {
virtualTileAbove = virtualTiles[tileLoc.row - 1][tileLoc.col];
} catch (e) { }
try {
virtualTileBelow = virtualTiles[tileLoc.row + 1][tileLoc.col];
} catch (e) { }
```

你可能会问，为什么要把它们包裹在`try...catch`中，尤其是`catch`块什么也没做？嗯，如果被点击的图块是第一个，位于第一行第一列，会发生什么？这意味着当我们尝试获取它上方和左侧图块的引用时，我们至少会在一个数组中出现越界，并抛出一个异常。在这里，抛出异常并不代表出现了问题，因为我们知道这些边缘情况可能发生，它仅仅意味着在那个方向上没有要检查的图块。所以，在这些情况下，关联的变量将是`null`，我们可以在稍后检查实际图块时对此进行判断。

但是，在检查实际图块之前，我们还需要其他一些信息。

```javascript
const tileWidth = this.state.tileWidth;
const tileHeight = this.state.tileHeight;
let moveTile = false;
```

当需要移动图块时（如果我们最终要移动它的话），我们必须知道一个图块的宽度和高度，碰巧这些信息保存在状态（state）中，因此我们获取了一些局部引用。`moveTile`变量也被声明并设置为`false`。接下来的逻辑很简单：除非空白图块就在其旁边，否则图块不会移动，这部分逻辑将在后面介绍，但在此之前还需要最后一个细节。

```javascript
let toLeftValue = tile.props.style[1].left.__getValue();
let toTopValue = tile.props.style[1].top.__getValue();
```

现在，我做了一件非常不合适的事情。注意`__getValue()`方法前面有两个下划线？这表明这是一个私有方法，你不应该直接使用。此外，注意我深入组件`props`的方式？你同样不应该那样做。这类内部机制通常仅供 React Native 内部使用，而非你的应用程序代码（通常，这些内容甚至不会出现在文档中；我不得不自己翻阅代码才找到它们）。你通常应该避免这样做，仅仅因为这些内部机制可能会在未来的版本中发生变化，你会突然发现自己的应用出现故障。但这毕竟是一本“实用”的书，意味着要不择手段地完成任务。了解规则也意味着知道何时以及如何打破规则。退一步说，这类做法能让你深入了解 React Native 的内部工作原理，这也不是坏事。尽管如此，亲爱的读者，我要告诉你我对我的孩子们常说的话：“照我说的做，别照我做的做。”

然而，继续往下，当前的情况是：为了移动图块，我们需要知道它在屏幕上的当前绝对 x 和 y 坐标（`left`和`top`样式属性）。因为这些信息并没有存储在别处（比如`virtualTiles`中），我们需要一种直接从组件获取它的方法。所以，我深入到了它的`props`和`style`属性中。

如果你回去查看图块`Animated.View`的定义（你会在`buildMatrix()`函数中找到它），你会看到它是一个样式对象的数组。你还会注意到`left`和`top`定义在第二个样式对象中，这就是为什么使用了`tile.props.style[1]`。这样我们就获得了对数组中第二个样式对象的引用。然而，我们不能直接读取`left`和`top`属性的值，因为还记得吗，它们的类型是`Animated.Value`。为了读取我们需要的底层值，必须使用私有的`__getValue()`函数。

现在，处理完所有这些令人不愉快的事情后，我们拥有了判断被点击的图块是否应该移动所需的所有信息。请记住，一个图块只能向上、向下、向左或向右移动，并且只能移入空白格，因此我们必须使用如下逻辑来检查相邻的四个图块：

```javascript
if (virtualTileLeft && parseInt(virtualTileLeft.tileNum) === 0) {
toLeftValue = toLeftValue - tileWidth;
moveTile = true;
virtualTiles[tileLoc.row][tileLoc.col] = virtualTileLeft;
virtualTiles[tileLoc.row][tileLoc.col - 1] = virtualTile;
}
```

如果被点击图块的左侧有一个图块（请记住，由于边缘条件，可能没有），并且该图块的面值是 0（表示空白图块），那么该图块就可以移动。为此，我们将设置`left`样式的动画，将其移动等于一个图块宽度（`width`）的像素数。`moveTile`标志被设置为`true`，以指示图块将要移动，最后，我们必须处理`virtualTiles`中的条目。我们所需要做的就是交换这两个图块——被点击的图块和空白图块。

对于其他三个方向的图块，逻辑完全相同，当然，需要从相应的变量中获取面值，并在适当的地方使用高度（`height`）替代宽度（`width`），以及在交换图块时使用不同的数组索引偏移量。

```javascript
if (virtualTileRight && parseInt(virtualTileRight.tileNum) === 0) {
toLeftValue = toLeftValue + tileWidth;
moveTile = true;
virtualTiles[tileLoc.row][tileLoc.col] = virtualTileRight;
virtualTiles[tileLoc.row][tileLoc.col + 1] = virtualTile;
}
if (virtualTileAbove && parseInt(virtualTileAbove.tileNum) === 0) {
toTopValue = toTopValue - tileHeight;
moveTile = true;
virtualTiles[tileLoc.row][tileLoc.col] = virtualTileAbove;
virtualTiles[tileLoc.row - 1][tileLoc.col] = virtualTile;
}
if (virtualTileBelow && parseInt(virtualTileBelow.tileNum) === 0) {
toTopValue = toTopValue + tileHeight;
moveTile = true;
virtualTiles[tileLoc.row][tileLoc.col] = virtualTileBelow;
virtualTiles[tileLoc.row + 1][tileLoc.col] = virtualTile;
}
```

你可能已经注意到，此时方块实际上并没有移动任何位置。我们只知道它`应该`移动，因为`moveTile`被设为`true`。通过交换操作，它在`virtualTiles`中已经发生了移动，但在屏幕上并未体现。这就是下一段代码要处理的内容。

```javascript
let moveCount = this.state.moveCount;
if (moveTile) {
moveCount = moveCount + 1;
const moveDuration = 250;
Animated.parallel([
Animated.timing(
tile.props.style[1].left,
{ toValue : toLeftValue, duration : moveDuration }
),
Animated.timing(
tile.props.style[1].top,
{ toValue : toTopValue, duration : moveDuration }
)
]).start(global.determineOutcome);
}
```

首先，从状态中取出当前游戏已完成的移动次数，并将其递增。注意，我们必须在`if`语句外部执行此操作，因为`moveCount`在`if`语句之后的代码行中会被使用。接下来，定义了方块移动动画的持续时间。采用这种独立数值的方式，不仅避免了使用魔法值（`magic values`）的良好实践，而且如果需要，我们可以在一处修改滑动所需的时间。然后，我们使用了`Animated` API 的`parallel()`方法。这允许我们同时运行多个动画。我选择这种方式是为了减少几行代码。目前，我们只知道方块应该移动，但不知道它应该朝哪个方向移动。在前面的逻辑块中，`left`和`top`值被修改并分别存储到`toLeftValue`和`toTopValue`中，但其中只有一个会与方块当前的`left`或`top`值不同，绝不会两个都不同（这就是为什么我们一开始需要获取当前的`left`和`top`值）。现在，我们可以通过`if`检查来找出哪个值发生了变化，然后只执行我们真正需要的那个动画；或者，我们可以省去一些代码，直接对两个样式属性都进行动画处理，无论值是否发生变化，因为这不会造成任何伤害。因此，我们触发两个`Animated.timing()`方法调用，它们在给定时间内对指定属性进行动画处理。传递给它的第一个参数是对我们要动画化的样式属性的引用，它再次深入方块的`props`，以获取第二个`StyleSheet`对象，最终获取`left`和`top`属性。然后，第二个参数是一个配置动画的对象。在这个例子中，我们只需要提供`toValue`（属性动画的目标值）和`duration`（动画持续时间）。`Animated.parallel()`方法返回的对象包含一个`start()`方法，我们调用它来启动两个动画。现在，当动画完成时，我们需要判断这次方块移动是否会导致玩家获胜。幸运的是，`start()`方法接受一个回调函数，在动画完成时调用。我们有一个名为`determineOutcome()`的函数需要执行（我们接下来会看到），因此将它作为参数传入。

动画开始运行后，`tilePress()`函数最后要完成的任务是更新状态。由于我们交换了`virtualTiles`，因此需要更新它以及`moveCount`。

```javascript
this.setState({ virtualTiles : virtualTiles, moveCount : moveCount });
```

这就处理了玩家按下方块时的所有逻辑。

### `determineOutcome()`

现在玩家可以移动方块了，这个游戏的一半功能已经完成。另一半功能是检查玩家是否获胜，这会在每次方块移动、动画完成后进行。位于`determineOutcome.js`文件中的`determineOutcome`函数，从引入一个模块开始。

```javascript
const lodash = require("lodash");
```

我们将再次用到 lodash 中的一个函数，但这次与之前不同，正如你在函数开头看到的：

```javascript
module.exports = function() {
const virtualTiles = lodash.flattenDeep(this.state.virtualTiles);
```

与其他文件中的函数一样，这个函数成为`module.exports`的值。在函数内部，需要完成的任务是查看所有方块，检查它们是否按正确顺序排列。`virtualTiles`数组包含我们需要的信息，即每个方块的面值。但你可能还记得，`virtualTiles`是一个多维数组，换句话说，是一个数组的数组。虽然用嵌套循环遍历方块（代码其他部分使用的模式）并不太难，但如果我们有一个普通的、一维的“扁平”数组，岂不是会简单得多？事实上确实如此。与其自己编写这样的代码，不如利用 lodash 的`flattenDeep()`方法。该方法递归地扁平化数组，意味着它会不断深入顶层数组的每个元素，然后深入那些自身也是数组的元素，依此类推，直到抓取出每个非数组元素并将其放入一个常规数组中。所以，如果你有：

```javascript
[ [ 1, 2, 3  ], [4, 5, 6] ]
```

`flattenDeep()`会返回：

```javascript
[ 1, 2, 3, 4, 5, 6 ]
```

接下来，我们需要生成一个长度合适、元素按正确顺序排列的数组。这样做的原因是基于基本的逻辑：给定一个包含正确获胜顺序数字（方块面值）作为元素的数组（称为“获胜”数组），确保另一个数组（我们刚刚创建的扁平化`virtualTile`对象数组）中的每个元素都与获胜数组中的对应值匹配。我相信还有其他方法可以实现，但对我来说这是最直接的方式。

因此，我们需要那个获胜数组。

```javascript
const numberOfTiles =
this.state.numberOfTilesAcross * this.state.numberOfTilesDown;
const winningArray =
Array.from({ length : numberOfTiles - 1 }, (v, k) => k + 1);
```

`numberOfTiles`提供了数组所需的长度，然后我们可以使用`Array.from()`方法用递增的数字填充数组。记住，空白方块在获胜位置时总是在末尾，这意味着数组的实际长度比方块数量*少*一个，并且数组中的值从 1 开始，而不是 0（因为`k`从 0 开始，所以第一个元素是`k + 1`）。

准备好这两个数组后，现在我们必须遍历其中一个数组，并将每个元素与另一个数组中的对应元素进行比较。

```javascript
let playerWon = true;
for (let i = 0; i < virtualTiles.length; i++) {
if (virtualTiles[i].tileNum !== 0 &&
virtualTiles[i].tileNum !== winningArray[i]
) {
playerWon = false;
break;
}
}
```