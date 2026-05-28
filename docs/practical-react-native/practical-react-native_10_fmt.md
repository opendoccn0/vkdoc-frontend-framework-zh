# 4. 餐厅选择器，第二部分

在上一章中，我们开始剖析餐厅选择器应用程序，看看它是如何运作的。你从宏观层面了解了代码的基本结构、主入口点代码以及餐馆界面（顺带一提，这部分实际上也展示了人物界面，因为代码几乎与餐馆界面完全相同）。

这样，还剩下一大块代码需要研究，实际上就是决策界面中的主要代码。这个界面实际上是一组界面（或者像我之前称呼它们的子界面）：决策时刻、谁去、预筛选、选择和后选择。用户使用应用程序决定餐厅时会依次看到这些界面。（还有否决界面，可能出现在选择界面之后，也可能不出现。）这就是我们本章要研究的内容。

不过，在开始剖析代码之前，我会先谈谈我答应本章要讲的内容，因为我不想让你再等太久：布局和 flexbox。

## 兑现承诺：谈谈布局和 Flexbox

在上一章以及前两章中，你其实已经看到了一些 React Native 布局的例子。你见过像 `flex`、`justifyContent` 和 `alignItems` 这样的样式属性。我曾说过，你看到的这些已经足以创建自己的布局了，确实如此。本质上，React Native 使用与 Web 上相同的（大部分）Flexbox CSS，只需少量属性就能提供创建绝大多数布局所需的大部分能力，无论是简单还是复杂布局。

但这并不是解释，你值得了解更多。所以，我现在要更详细地谈谈布局和 flexbox。

Flexbox 是一种布局算法，几年前才被引入 CSS。它是根据现代实践设计的，意味着诸如响应式设计和基于被布局组件大小（即使这些大小未知或动态）的布局“弹性伸缩”（因此得名）等功能。处理 flexbox 时，你需要关注某个父容器元素（在 React Native 中即组件）及其直接子元素，以及它们如何沿一个方向或另一个方向排列。使用 flexbox 来布局其子元素的组件，其子元素本身也可以使用 flexbox 来布局*它们*的子元素，如此类推，直到你需要的层级。通过嵌套使用 flexbox 的组件，你几乎可以实现任何你能想象的布局。

使用 flexbox 进行布局所需的全部操作就是在组件上指定一些样式属性。如前所述，最常用的属性是 `flex`、`justifyContent`、`alignItems` 和 `flexDirection`。还有一些重要的但不太常用的属性，包括 `alignSelf`、`flexWrap`、`alignContent`、`position` 和 `zIndex`。

总的来说，如果你在网上找到关于 flexbox 的参考资料，它们也适用于 React Native，不过有一些你应该注意的差异。首先，React Native 中的默认值略有不同。在 Web 上的 flexbox 中，`flexDirection` 的默认值是 `row`，但在 React Native 中，默认值是 `column`。其次，`flex` 参数只支持单个数字。

好了，这些都不错，但这些属性具体做什么呢？现在让我们逐一看看。

第一个属性是 `flexDirection`（有效值：`row`、`column`、`column-reverse` 和 `row-reverse`，默认值为 `column`）。这定义了主轴（即主要布局轴）的方向。换句话说，它决定容器的子元素是水平布局（当 `flexDirection` 设为 `row` 时）还是垂直布局（当设为 `column` 时）。修改后的默认值（相对于 Web 上的 flexbox）在此上下文中是合理的，因为移动设备上的大多数组件都是垂直向下布局的。

接下来是 `flex`。这个属性告诉 flexbox 如何将主轴上的可用空间分配给子元素。这可能会有点复杂，但我们从简单的部分开始：你的主容器几乎总是有一个 `flex` 值为 `1`，这意味着它将占据屏幕的整个高度（或整个宽度，如果你是在 `row` 模式下布局）。然后，容器内的子元素会根据它们的 `flex` 值来分割可用空间。

假设你有以下代码：

```javascript
import React from "react";
import { View } from "react-native";

export default class App extends React.Component {
  render() {
    return (

    );
  }
}
```

第一个 `View` 的 `flex` 值为 `1`，因此它将填满屏幕。它包含三个子 `View`，每个子 `View` 的 `flex` 值不同。这些子 `View` 将占据多少空间呢？这三个子 `View` *组合在一起*会填满父 `View`，这意味着它们会填满屏幕，因为如果你没有为组件指定高度，`View` 会根据其 `flex` 值默认拉伸以填充空间。但是，每个子 `View` 会占据屏幕高度的多少呢？要知道这个，你需要将所有 `flex` 值相加，这里是 `10`，然后每个子 `View` 的 `flex` 值形成一个分数，以总和作为分母。换句话说，第一个（红色）子 `View` 占据屏幕的 `5/10`，即 `1/2`（像数学中一样约分即可）。第二个（绿色）子 `View` 占据屏幕的 `2/10`，即 `1/5`。第三个（蓝色）子 `View` 占据屏幕的 `3/10`。

假设现在我们将子元素的 `flex` 值分别改为 `1`、`2` 和 `3`。将它们相加得到 `6`，因此第一个子元素占据屏幕的 `1/5`，第二个占据 `2/5`，第三个占据 `3/5`。如果改为 `4`、`2`、`4`，它们则分别占据 `2/5`、`1/5` 和 `2/5`。明白了吗？

你也可以将 `flex` 值与静态值混用。例如，将第一个子 `View` 的 `flex` 属性替换为 `height:100`，并将另外两个子元素的 `flex` 值改为 `1`，你会得到一个高度为 `100` 像素的红色框，其余两个子元素会平分剩余空间。在这种情况下，实际使用的 `flex` 值并不重要，重要的是它们相等。希望你能理解原因。

继续这个话题，接下来我们介绍 `justifyContent`（有效值：`flex-start`、`flex-end`、`center`、`space-between` 和 `space-around`，默认值为 `flex-start`）。这个属性告诉 flexbox 子元素如何沿主轴分布。值为 `flex-start` 意味着子元素会在父元素的顶部（或左侧，取决于主轴方向）“聚集”在一起（即它们之间没有间距）。值为 `flex-end` 则完全相反：它们会聚集在右侧或底部。值为 `center` 意味着它们会聚集在容器的中间，子元素上下（或左右）会有未使用的空间。值为 `space-between` 确保所有未使用的空间均匀分布在子元素之间（第一个子元素之前和最后一个子元素之后没有未使用空间），而 `space-around` 确保可用空间分配在所有子元素之间，包括第一个子元素之前和最后一个子元素之后。

俗话说一图胜千言，请查看图 4-1，了解这些设置的实际效果（此处使用的是默认的 `flexDirection` 值 `column`）。

![../images/467426_1_En_4_Chapter/467426_1_En_4_Fig1_HTML.jpg](img/467426_1_En_4_Fig1_HTML.jpg)

图 4-1 `justifyContent` 的各种设置

接下来是 `alignItems` 属性（有效值：`flex-start`、`flex-end`、`center` 和 `stretch`，默认值为 `stretch`）。这决定了子元素如何沿次要轴（或“交叉轴”）对齐。这意味着，在默认的 `column` 布局中，`alignItems` 决定了子元素如何在水平方向上对齐。同样，我们来看图 4-2，以明确这些设置。

![../images/467426_1_En_4_Chapter/467426_1_En_4_Fig2_HTML.jpg](img/467426_1_En_4_Fig2_HTML.jpg)

图 4-2 `alignItems` 的各种设置

一个重要注意事项是：要使 `flex-start`、`center` 和 `flex-end` 生效，子元素必须有特定的宽度。相反，如果你想使用 `stretch`，子元素*不能*有固定宽度。

`alignSelf` 属性（有效值：`auto`、`flex-start`、`flex-end`、`center`、`stretch` 或 `baseline`，默认值为 `auto`）允许子元素单独定义自己的 `alignItems` 值，覆盖父元素的 `alignItems` 值。这是一个较少使用的属性，但如果你需要，它就在那里。

`flexWrap` 属性（有效值：`wrap` 或 `nowrap`，默认值为 `nowrap`）告诉 flexbox 子元素是否强制排成一行，即使这意味着它们会溢出屏幕（`nowrap`），或者它们可以换行到第二行（`wrap`）。当然，主轴是水平还是垂直决定了你会得到第二行子元素还是第二列子元素。

`alignContent`属性（有效值：`flex-start`、`center`、`flex-end`、`stretch`、`space-between`、`space-around`，默认值为`flex-start`）允许你在`flexWrap`设置为`wrap`并且最终出现多行或多列时对齐这些子元素行。例如，如果你的布局流式排出了两列子元素，将`alignContent`设置为`center`可以确保两列都对齐到父容器的中心。

最后两个属性`position`和`zIndex`的工作方式与在 Web 上相同：`position`可以是`relative`或`absolute`，它控制项目是相对于前一个兄弟元素（如果有）定位，还是基于相对于父元素原点的绝对 x/y 坐标定位。`zIndex`属性允许你将子元素堆叠在其他元素之上（当`position`设置为`absolute`时；否则，当`position`为`relative`时不会发生重叠）。默认情况下，`position`为`relative`，与 Web 上一样。

有了这些信息，你应该能够实现 React Native 中所需的大部分布局。但请注意，还有更多与布局相关的样式属性可供使用。你可以在这里查看（但请注意，React Native 文档将这些称为“布局属性”，尽管它们最终仍是样式属性）：[`https://facebook.github.io/react-native/docs/layout-props.html`](https://facebook.github.io/react-native/docs/layout-props.html)。

注意
虽然掌握 flexbox 和 React Native 的布局能力很重要，但术语“justify”源自印刷领域（谁说印刷已死？）。它指的是报纸文章的行如何均匀填充可用空间，这在计算机出现之前一度很难做到，而计算机使之变得轻而易举。这会使内容的左右边缘形成直线，据说能让内容的布局更有条理，使读者更容易在文本行之间移动。

## 核心问题：`DecisionScreen.js`

好了，介绍性内容到此结束，接下来我们进入`DecisionScreen.js`文件中的代码，该文件构成了餐馆选择器的大部分代码，也是大部分操作发生的地方。请记住，这个文件实际上包含了五个屏幕（或者按我的叫法，子屏幕），但在这些之前，还有你熟悉和喜爱的标准样板代码。

```javascript
import React from "react";
import CustomButton from "../components/CustomButton";
import { Alert, AsyncStorage, BackHandler, Button, FlatList, Image, Modal, Picker,
ssPlatform, ScrollView, StyleSheet, Text, TouchableOpacity, View } from "react-native";
import { StackNavigator } from "react-navigation";
import { CheckBox } from "native-base";
import { Constants } from "expo";
```

我们不会在代码的任何地方使用`CustomTextInput`组件，但我们会使用`CustomButton`，因此需要导入它。所有 React Native 组件都是你已经以某种形式见过的，因此你应该能够识别它们。你在餐馆屏幕上见过的来自 React Navigation 的`StackNavigator`将用于在各个子屏幕之间切换。接下来导入的是来自 NativeBase 的`CheckBox`组件，这个组件将用在“谁去”屏幕上，用于选择要去吃饭的人。最后，来自 Expo 的`Constants`将像之前一样使用，即获取头部尺寸信息，以便在适当的地方添加一些内边距，稍后你会看到。

在导入之后，有三个变量将在这个源文件中使用。它们当然在这个模块中是全局的，这意味着所有子屏幕代码都能访问它们，这正是为什么它们在这里定义。当你在单个模块内需要共享数据时，这是一种极好的方式。

**提示**
虽然真正的全局作用域（可以从任何模块访问）通常不被推荐，但在 React Native 中，如果必须这么做，你是可以实现的。有一个名为`global`的变量，你可以随时从任何模块访问它，并且可以像喜欢的那样将自己的数据附加到它上面（它只是一个 JavaScript 对象，所以像附加属性到任何其他对象一样附加属性即可）。然而，我建议你将此作为最后的手段，不要滥用它。如果必须使用，请谨慎为之，例如附加一个你可以确信是唯一的名称的对象（比如`globalData_<你的应用名称>`），以避免任何冲突和问题。

```javascript
let participants = null;
let filteredRestaurants = null;
let chosenRestaurant = { };
```

`participants`变量将包含一个对象数组，每个对象代表一位将参与决策的人。`filteredRestaurants`变量将是一个对象数组，每个对象代表一个应用可能随机选择的餐馆。顾名思义，这个列表只包含通过用户预先筛选条件的餐馆。最后，`chosenRestaurant`正好就是那个：一个包含随机选中的餐馆数据的对象。

在开始讨论屏幕本身之前，还有一小段代码，这是一个用于选择随机数的辅助函数。

```javascript
const getRandom = (inMin, inMax) => {
inMin = Math.ceil(inMin);
inMax = Math.floor(inMax);
return Math.floor(Math.random() * (inMax - inMin + 1)) + inMin;
};
```

这是相当模板化的代码——只是一个典型的随机数生成器，接受最小值和最大值，并返回该范围内的随机数（包括边界值）。因为之后可能在循环内多次调用它，所以将这段代码提取成一个独立的函数是合理的。

现在，我们来看屏幕！

### `DecisionTimeScreen` 组件

首先看的是`DecisionTimeScreen`组件，用户启动应用时就会进入这个屏幕。它只是一个 logo 和一些文本，所有这些都可以点击以启动决策过程。请看下面的代码（是的，这就是全部代码）。

```javascript
class DecisionTimeScreen extends React.Component {
render() { return (

{
AsyncStorage.getItem("people",
function(inError, inPeople) {
if (inPeople === null) {
inPeople = [ ];
} else {
inPeople = JSON.parse(inPeople);
}
if (inPeople.length === 0) {
Alert.alert("那行不通，老大",
"你还没有添加任何人。 " +
"你可能应该先做这件事，对吧？",
[ { text : "OK" } ], { cancelable : false }
);
} else {
AsyncStorage.getItem("restaurants",
function(inError, inRestaurants) {
if (inRestaurants === null) {
inRestaurants = [ ];
} else {
inRestaurants = JSON.parse(inRestaurants);
}
if (inRestaurants.length === 0) {
Alert.alert("那行不通，老大",
"你还没有添加任何餐馆。 " +
"你可能应该先做这件事，对吧？",
[ { text : "OK" } ], { cancelable : false }
);
} else {
this.props.navigation.navigate("WhosGoingScreen");
}
}.bind(this)
);
}
}.bind(this)
);
} }
>

(点击食物开始)

); }
```

我们从包含容器`View`开始，这是 React Native 中的典型模式，然后在这个`View`上应用了`decisionTimeScreenContainer`样式。

```javascript
decisionTimeScreenContainer : { flex : 1, alignItems : "center", justifyContent : "center" }
```

根据本章开头的讨论，你现在知道这是怎么回事了。这是一个简单的 flexbox 布局，使这个`View`填满整个屏幕，并将其子组件在垂直和水平方向居中。

在这个`View`中，首先是一个`TouchableOpacity`组件。你会记得，这个组件是一个通用的容器，类似于`View`，但它能响应触摸事件，并允许我们将代码挂钩到这些事件中。这个组件也附带了一个样式。

```
decisionTimeScreenTouchable : { alignItems : "center", justifyContent : "center" }
```

这种配置是必要的，因为父级`View`上的样式将这个`TouchableOpacity`组件在其内部居中，但然后`TouchableOpacity`内部的子组件也需要居中。否则，`Image`和`Text`就不会像我们期望的那样居中。

最重要的是，这个`TouchableOpacity`有一个`onPress`属性，但我稍后会再回到这一点，现在先往下看作为其第一个子组件的`Image`组件。`Image`组件使用相对路径引用了`its-decision-time.png`图片，因为它位于`images`目录中，而当前这个文件的执行上下文是`screens`目录。换句话说，如果我们只是

```markdown
那么 React Native 会在 screens 目录中寻找该文件，当然找不到，我们就遇到了问题。在引用代码库中的资源时，你必须始终考虑代码所在源文件的执行上下文。就在那个 `Image` 组件之后，是一个 `Text` 组件，为用户提供操作提示。为了将 `Image` 与 `Text` 分隔开，我们以内联样式的方式添加了一些内边距。我将其保留为内联样式，首先是为了提醒你确实可以这样做，但也是因为你始终需要判断将样式提取到独立对象中是否合理。*通常*来说，这样做是合理的，但有时样式太细微，从概念上感觉它应该属于被样式化对象的一部分（而且你完全不想改变它，或者不想全局改变它）。在这种情况下，对我来说添加一个新样式显得有些多余，所以我没有这样做。

现在，回到 `TouchableOpacity` 组件的那个 `onPress` 处理函数。这里自然是此屏幕的核心工作所在，它首先使用你现在已经相当熟悉的 `AsyncStorage` API 来检索应用已知的人员列表。如果没有人员，则告知用户他/她还无法做出决定。毕竟，如果*你独自一人*无法决定去哪里吃饭，那么世界上任何应用都帮不了你！不，这个应用是为了帮助*一群人*做出决定，因此显然必须要有可供选择的人员。

同理，如果用户尚未创建任何餐厅，应用也无能为力，所以接下来会从存储中检索餐厅，如果没有，也会告知用户。

最后，如果至少有一个人员和一个餐厅，我们调用 React Navigation 的 `this.props.navigation.navigate()` 方法，传入 `WhosGoingScreen` 参数，导航到下一个屏幕，用户可以在该屏幕选择谁将参与决策。

> `注意`
> 此屏幕在创建时无需执行任何工作，这就是为什么这里没有 `componentDidMount()` 方法。事实上，`DecisionScreen.js` 文件中的大部分子屏幕都是这样。请记住，它毕竟是一个可选方法。但这是一个非常实用的可选方法，可以用来进行初始远程 API 调用以获取填充屏幕的初始值，或执行任何可能必要的设置任务。你将在本书中看到许多这样的例子，但这是你在工作中可能会大量使用的方法，请务必牢记。

### `WhosGoingScreen` 组件

用户在“决策时刻”屏幕上点击巨大的图形后（如需回顾，请参见第 3 章的图 3-2），接下来看到的屏幕就是“谁要去”屏幕，在此屏幕选择相关人员。此屏幕包含在 `WhosGoingScreen` 组件中（该组件仍然是 `DecisionScreen.js` 文件的一部分），其开头与其他任何 React Native 组件无异。

```javascript
class WhosGoingScreen extends React.Component {

  constructor(inProps) {

    super(inProps);

    this.state = { people: [], selected: {} };

  }
```

`props` 被传递给父类构造函数，然后附加一个 `state` 对象，用于保存构成此屏幕的组件的状态。我们需要跟踪两条信息：用户可以选择的 `people`（人员）以及用于记录哪些人被 `selected`（选中）的数组。本可以将 `selected` 状态直接存储在 `people` 数组中的对象内部，但我觉得不修改这些对象会更清晰，因为是否被选中只是此屏幕的临时状态，因此将这两方面关注点分离是合适的。`people` 数组将在 `componentDidMount()` 方法中填充，但我将在 `render()` 方法之后介绍它。说到 `render()` 方法，现在来了：

```javascript
render() {

  return (

    <View style={styles.listScreenContainer}>

      <Text style={styles.whosGoingHeadline}>Who's Going?</Text>

      <FlatList

        style={{ width: '94%' }}

        data={this.state.people}

        renderItem={({ item }) => (

          <TouchableOpacity style={styles.whosGoingItemTouchable}>

            <CheckBox

              checked={this.state.selected[item.id]}

              onPress={() => {

                const selected = { ...this.state.selected };

                if (selected[item.id]) {

                  delete selected[item.id];

                } else {

                  selected[item.id] = true;

                }

                this.setState({ selected });

              }}

            />

            <Text>

              {item.firstName} {item.lastName} ({item.relationship})

            </Text>

          </TouchableOpacity>

        )}

        keyExtractor={item => item.id}

      />

    </View>

  );

}
```

我将把这段讨论分成两部分。第一部分从一个包含整个屏幕的 `View` 开始，它应用了以下样式：

```javascript
listScreenContainer: {

  flex: 1,

  alignItems: "center",

  justifyContent: "center",

  ...Platform.select({

    ios: { paddingTop: Constants.statusBarHeight },

    android: {}

  })

}
```

根据之前关于 flexbox 的讨论，你现在知道 `flex`、`alignItems` 和 `justifyContent` 属性负责确保 `View` 填满屏幕，并且其子元素在垂直和水平方向上居中。还需要在顶部添加一些内边距，以免 `View` 与状态栏重叠，这时就需要使用 `Platform.select()` 方法，因为这种内边距仅在 iOS 上需要，Android 则不需要。状态栏的高度通过你之前见过的 `Constants.statusBarHeight` 获取，该值成为 `paddingTop` 的值。

第一个子元素是一个 `Text` 组件，作为屏幕的标题或大标题。这是你今后会看到的常见模式，为了让文本看起来像标题，需要应用以下样式：

```javascript
whosGoingHeadline: {

  fontSize: 30,

  marginTop: 20,

  marginBottom: 20

}
```

增大字体大小可使文本看起来像标题，顶部和底部的边距确保当更多组件添加到外部容器 `View` 时，周围有空间。事实上，这里只有另外两个子元素，第一个是你看到的 `FlatList`，当然，这就是人员列表的显示方式。`FlatList` 本身的宽度设为 94%，这样就不会紧贴屏幕边缘，其 `data` 属性指向 `state` 中的 `people` 数组。对于每个列表项，我们提供一个 `renderItem` 属性，它是一个用于渲染每个列表项的函数。这里渲染的是一个 `TouchableOpacity` 组件，其中包含一个来自 NativeBase 的 `CheckBox` 组件和一个用于显示姓名的 `Text` 组件。它们都嵌套在 `TouchableOpacity` 内部，这样点击文本也可以选中复选框。否则，用户就必须专门点击 `CheckBox`，使用起来会有些不便。

由于 `TouchableOpacity` 是 `CheckBox` 和 `Text` 组件的容器，我们需要在其内部对它们进行布局，因此使用了以下样式：

```
whosGoingItemTouchable: {
  flexDirection: "row",
  marginTop: 10,
  marginBottom: 10
}
```