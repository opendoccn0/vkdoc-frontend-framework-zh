# 这与我们创建组件时的基本思路相同：创建一个继承自某个组件（此处为 `Component` 类）的类，并构建一个 `render()` 方法。我们的 `CustomButton` 只是将一个 `y` 组件包裹在另一个 `y` 组件中。如你所见，我们对 `TouchableOpacity` 应用了一些样式，为其添加了内边距、固定高度和圆角。此外，按钮也具有固定宽度——至少我们的 `CustomButton` 实例是这样的——但你会注意到，`width` 样式属性的值取自变量 `width`。最后一个样式属性是 `backgroundColor`，这里我们使用了一些逻辑来判断按钮是应显示为灰色（当 `disabled` 为 `true` 时）还是蓝色（当 `active` 或 `disabled` 为 `false` 或未提供时）。类似的逻辑也应用于接下来的 `onPress` 属性，从而只有活动按钮才能响应触摸事件。

你还应该注意到，`style` 属性与你之前见过的有些不同，它似乎使用了数组表示法（通过方括号体现）。没错，你可以通过这种方式为组件应用多个样式，这里这么做的目的是让使用 `CustomButton` 的开发者能够通过提供 `buttonStyle` 属性来覆盖或进一步自定义按钮的样式。`Text` 组件位于 `TouchableOpacity` 内部，除了应用一些基本样式外，同样使用了数组表示法（`textStyle` 可通过它覆盖或扩展基础样式），以便根据需要更改或扩展这些样式，然后显示从之前定义的 `text` 属性中获取的文本内容。

严格来说，这算不上什么复杂的代码，但它充分展示了创建自定义组件的要点。不过，还有最后一步要做，我猜你也知道是什么：导出组件。

```
export default CustomButton;
```

当你将此模块导入到另一个模块时，React Native 会自动将 `CustomButton` 添加到其内部组件注册表中，这正是使 `<CustomButton>` 能够正常工作的原因，你很快就会看到这一点。

## `CustomTextInput.js`

餐厅选择器中使用的另一个自定义组件是 `CustomTextInput`，其代码显然位于 `CustomTextInput.js` 文件中。总体上，它与 `CustomButton` 的基本目标相同，但功能稍微复杂一些，尽管也`没有`复杂太多。

```
import React, { Component } from "react";
import PropTypes from "prop-types";
import { Platform, StyleSheet, Text, TextInput, View } from "react-native";
```

我们以与前文相同的两行代码开始，导入了 `React`、`Component` 和 `PropTypes`。然后，我们还需要导入一些其他组件，用于构建这个新组件。`Platform` 模块允许我们根据应用运行的操作系统进行分支处理。`StyleSheet` 自然是我们定义组件所用样式表的方式。`Text` 组件是必需的，以便我们为 `TextInput` 附加一个标签，因此也导入了它。我们还需要一个容器来容纳所有内容，这就是 `View` 组件的用武之地。

首先要做的是定义一个样式表。

```
const styles = StyleSheet.create({
  fieldLabel : { marginLeft : 10 },
  textInput : {
    height : 40, marginLeft : 10, width : "96%", marginBottom : 20,
    ...Platform.select({
      ios : { marginTop : 4, paddingLeft : 10, borderRadius : 8,
        borderColor : "#c0c0c0", borderWidth : 2
      },
      android : { }
    })
  }
});
```

`fieldLabel` 样式将应用于作为字段标签的 `Text` 组件。实际上，标签正是这个自定义组件存在的首要理由。当然，我本可以在任何需要标签和文本输入字段的屏幕上直接放置一个 `Text` 组件，后跟一个 `TextInput` 组件，但问题在于这些组件在 iOS 和 Android 上的排列方式会不同。事实上，这正是 `textInput` 样式中出现分支逻辑的原因：iOS 中使字段与标签对齐所需的样式（以及一些非必需但能增加视觉吸引力（如圆角和着色）的样式）在 Android 上并不需要。我本可以在每个单独的 `TextInput` 上重复此样式，从而避免创建自定义组件，但那样我就没有机会向你展示自定义组件了。此外，我通常尽可能遵循 DRY（不重复自己）原则，而这里正是实践该原则的绝佳场所。至少我是这么认为的。

定义了样式之后，我们就可以开始构建组件了。

```
class CustomTextInput extends Component {
  render() {
    const {
      label, labelStyle, maxLength, textInputStyle, stateHolder, stateFieldName
    } = this.props;
    return (
      <View>
        <Text style={ [ styles.fieldLabel, labelStyle ] }>{label}</Text>
        <TextInput
          style={ [ styles.textInput, textInputStyle ] }
          maxLength={ maxLength }
          onChangeText={ (inText) =>
            stateHolder.setState(
              () => {
                const obj = { };
                obj[stateFieldName] = inText;
                return obj;
              }
            ) }
        />
      </View>
    );
  }
}
```

同样，我们有一些可用的自定义属性：`label` 是标签文本；`labelStyle` 是我们希望应用于标签的任何附加样式；`maxLength` 允许我们设置用户可输入文本的最大长度；`textInputStyle` 让开发者可以覆盖或扩展 `TextInput` 的基础样式。`stateHolder` 和 `stateFieldName` 属性分别是对存储 `TextInput` 组件状态对象的引用，以及该对象上字段的名称。这对于 `onChangeText` 属性函数中的代码在所有情况下都能正确工作至关重要，因为该对象可能不一定是 `this` 关键字所引用的对象（如果我们没有使用胖箭头表示法），甚至不一定是函数在绑定后所指向的对象（如果我们尝试使用经典风格的函数）。提供这些属性并将它们设为必需，可以确保无论使用该组件的组件如何存储状态数据，此组件都能在任何情况下使用。

渲染的内容包括一个顶层的 `View` 组件、一个用于标签的 `Text` 组件，以及 `View` 内部的 `TextInput` 组件本身。你可以看到 `onChangeText` 中是如何使用 `stateHolder` 和 `stateFieldName` 来在 `TextInput` 组件内的值发生变化时更新值的。

当然，与 `CustomButton` 一样，这个组件在 `render()` 方法之后也定义了一个 `propTypes`。

```
CustomTextInput.propTypes = {
  label : PropTypes.string.isRequired, labelStyle : PropTypes.object,
  maxLength : PropTypes.number, textInputStyle : PropTypes.object,
  stateHolder : PropTypes.object.isRequired, stateFieldName : PropTypes.string.isRequired
};
```

这次，我们要求必须提供 `label` 文本，以及 `stateHolder` 和 `stateFieldName`。之后，我们只需导出即可：

```
export default CustomTextInput;
```

这样，另一个自定义组件就准备好了！现在，让我们看看 Restaurants 屏幕的代码，它将包含这两个自定义组件的使用。

## 第一个屏幕：`RestaurantsScreen.js`

# Restaurants 屏幕

Restaurants 屏幕是用户输入餐厅名称的地方，后续将从中进行选择。可以说，它由两个子屏幕组成：列表屏幕和添加屏幕。列表屏幕如图 3-8 所示。

![../images/467426_1_En_3_Chapter/467426_1_En_3_Fig8_HTML.jpg](img/467426_1_En_3_Fig8_HTML.jpg)

`图 3-8` 餐厅列表屏幕

这是一个简单的屏幕，由一个位于顶部、引导用户进入添加屏幕以添加新餐厅的按钮，以及一个现有餐厅列表（支持删除操作）组成。这里没有提供修改餐厅的功能，用户需要先删除再重新添加才能进行修改。不过，嘿，也许这可以作为一个让你自己动手练习的好任务，以积累一些经验，懂的都懂。

代码也同样相当简单，从一些导入开始。

```javascript
import React from "react";
import CustomButton from "../components/CustomButton";
import CustomTextInput from "../components/CustomTextInput";
import { Alert, AsyncStorage, BackHandler, FlatList, Picker, Platform, ScrollView,
StyleSheet, Text, View
} from "react-native";
import { StackNavigator } from "react-navigation";
import { Root, Toast } from "native-base";
import { Constants } from "expo";
```

对于`React`、`StyleSheet`和`Platform`你应该已经很熟悉了，`Text`和`View`也是如此。如上一节所述，我们将在此屏幕上使用`CustomButton`和`CustomTextInput`组件。这里列出了一系列我们将会用到的、来自 React Native 自身的模块。

`Alert`将允许我们向用户显示一些消息。`AsyncStorage`将提供对简单数据存储机制的访问，这与浏览器中的本地存储非常相似。`BackHandler`将是控制安卓设备按下硬件返回键时行为所必需的组件。`FlatList`当然是我们用来显示餐厅列表的组件。`Picker`将在添加餐厅时用于为用户提供一系列选项以供选择，稍后你将看到这一点。`ScrollView`将在添加屏幕上发挥作用，以确保它能正确滚动，因为一个屏幕上要显示的输入字段太多了。这里还引入了一个新的 React 导航`Navigation`：`StackNavigator`。这将使我们能够在列表屏幕和添加屏幕之间切换。`Constants`模块为我们提供了一些关于运行设备的信息，类似于`Platform`模块，但`Constants`由 Expo 提供，并提供一些不同的信息，正如你将要看到的。我省略了从`native-base`导入`Root`和`Toast`的部分，因为这正是我现在要稍微详细讨论的内容。

### 第三方组件：NativeBase

虽然 React Native 提供了一组优秀的组件来构建你的应用（尽管你还没看到，Expo 也提供了一些额外的组件），并且你也可以像上一节那样创建自己的自定义组件，但有时最好还是求助于第三方库的组件。如果你选择一个好的库，就可以访问许多出色、稳定的组件，这将极大地扩展你构建应用时可用的“调色板”。

最流行的第三方库之一是 NativeBase ([`docs.nativebase.io`](https://docs.nativebase.io))。这是一个免费且开源的库，不仅提供了一些新颖实用的控件，其核心设计目标是让组件可以设置样式，而无需修改其背后的代码。

与大多数库一样，要使用 NativeBase，你需要先通过 NPM 安装它，可以使用以下命令：

```bash
npm install --save native-base
```

或者将其添加到`package.json`中，然后执行 NPM install 来下载它。无论哪种方式，完成后，你都会发现许多全新的组件可用，包括（但不限于）：

*   `Accordion`：内容被分为多个部分，每个部分的可见性可以通过点击其上的标题进行切换。

*   `Badge`：在图标（或其他元素）上显示通知图标，例如邮件数量。

*   `Card`：一种通常在安卓设备上看到的内容容器。

*   `FAB`：浮动操作按钮，通常是一个浮动在用户界面上方的圆形按钮，为用户提供各种功能的访问入口。

*   `Layout`：我在第四章讨论了 React Native 中的布局（这里也会稍微提及），但这个组件提供了一种比 React Native 默认布局（预告一下，即 flexbox）更简单、更灵活的方法。

*   `SearchBar`：一个专门用于执行搜索的输入字段，并带有相应的图标。

*   `Segment`：标签页的一种替代方案，看起来像两个（或更多）按钮拼在一起，点击时，被点击的按钮会高亮显示（而其他按钮如果之前是高亮的，则会取消高亮）。

*   `SwipableList`：一个组件列表，允许用户在列表项上向左和/或向右滑动，以显示操作按钮或其他内容。

*   `Typography`：这不是一个特定的组件，而是一组组件，允许你使用`H1`、`H2`和`H3`标签创建类似 HTML 的标题。

这只是 NativeBase 提供组件的一小部分示例，事实上，你即将看到另外两个——在餐馆屏幕代码中导入的`Root`和`Toast`。但是，我们不要过于超前；还有更多的代码要看。

### 列表屏幕

正如我所提到的，餐馆屏幕（以及人员屏幕和决策时间屏幕）实际上由许多我称之为子屏幕的部分组成，对于餐馆来说，第一个子屏幕就是列表屏幕。因此，要构建这个屏幕，我们一如既往地从一个组件开始。

```javascript
class ListScreen extends React.Component {
constructor(inProps) {
super(inProps);
this.state = { listData : [ ] };
}
```

每当你在构建一个组件并且必须在构造时执行某些操作时（这不是强制要求，但通常很可能是必要的），你首先需要将由`inProps`参数引用的对象（该对象包含组件标签上指定的所有 props，并由 React Native 传入构造函数）传递给父类的构造函数。事实上，如果你**不**这样做，你很可能会遇到组件无法正常工作的问题，因此作为一个通用规则，你总是需要这样做。（在某些情况下，你可能不需要或者不想这样做，但这种情况非常罕见，以至于最好根本不去考虑这种可能性，除非你**真的**必须这样做。）

构造函数通常也是你定义组件`state`属性的地方，如果你确实需要一个（并非所有组件都需要`state`，请记住）。在这里，`state`对象将包含一个对象数组，这些对象将是列表渲染所需的数据。

说到列表和渲染，在构造函数之后是我们的老朋友`render()`方法。先看一下整个方法，然后我们再一起分解它。

```javascript
render() { return (

{ this.props.navigation.navigate("AddScreen"); } } />

{item.name}
 {
Alert.alert("Please confirm",
"Are you sure you want to delete this restaurant?",
[
{ text : "Yes", onPress: () => {
AsyncStorage.getItem("restaurants",
function(inError, inRestaurants) {
if (inRestaurants === null) {
inRestaurants = [ ];
} else {
inRestaurants = JSON.parse(inRestaurants);
}
for (let i = 0; i

}
/>

); }
```

首先，我们有一个你之前没见过的元素：`Root`元素。这是一个 NativeBase 组件，为了使`Toast`组件（我们将用它来显示消息）能够正常工作，它是必需的。它提供了一个容器元素，NativeBase 会根据需要对其进行控制和增强，以使`Toast`能够工作。（对于其他一些 NativeBase 组件也是必需的。你需要查阅文档来确定哪些组件需要它。）

在`Root`元素内部，我们有一个`View`，它将提供一个容器，我们可以对其进行适当的样式设置以实现所需的布局。你可能会问，这是什么样式？嗯，这里就是`listScreenContainer`样式：

`listScreenContainer` : `{ flex : 1, alignItems : "center", justifyContent : "center", ...Platform.select({ ios : { paddingTop : Constants.statusBarHeight }, android : { } }) }`

正如我之前提到的，布局是我将在第 4 章详细讲解的主题，但目前我可以告诉你，这段样式配置确保了这个`View`填满整个屏幕（`flex : 1`），并且其内部的所有子元素在水平方向（`justifyContent : "center"`）和垂直方向（`alignItems : "center"`）上都居中。`Platform.select()`方法用于为 iOS 设置 `paddingTop` 属性，而 Android 则不设置，这样容器就不会与状态栏重叠。

接下来是添加餐厅的`CustomButton`组件。它的配置很简单，但 `onPress` 处理函数会让你看到一些新内容。正如你将在本章末尾发现的那样，列表屏幕（以及我们接下来要讨论的添加屏幕）都位于 React Navigation 的 `StackNavigator` 中。这个导航器提供了一种方式，可以将我们的列表和添加子屏幕等多个组件堆叠在一起，使同一时间只有一个可见，并且我们可以调用一些方法来在它们之间切换。React Navigation 会自动向顶层组件的 `props` 集合中添加一个 `navigation` 属性。该属性是一个对象，包含一些我们可以调用的方法，其中之一是 `navigate()`。我们向它提供 `StackNavigator` 中包含的、我们希望显示的屏幕名称，导航器就会负责切换。

之后是一个`FlatList`组件。我们在第 2 章中已经介绍过它，但作为复习，它是一个渲染简单项目列表的组件。要渲染的项目由 `data` 属性指定，并引用该组件 `state` 对象中的 `listData` 数组。不用担心数据是如何进入那个数组的；我们会在完成 `render()` 方法之后看到。

`FlatList` 也应用了样式，样式内容如下：

```
restaurantList : { width : "94%" }
```

上述代码是为了确保列表两侧留有一些空间，我个人认为这样看起来更美观。这样做是可行的，因为父`View`的样式将其子元素居中，所以我们会得到 `FlatList` 两侧各占屏幕宽度 3%的效果。

`FlatList` 上的 `renderItem` 属性是一个由你（作为开发者）提供的函数，`FlatList` 会调用它来渲染每个项目。如你所见，`item` 被传入这个函数，你可以从 `render()` 方法中返回几乎任何结构，因为在底层，React Native 会根据你提供的内容即时创建一个组件。在这个例子中，创建了一个 `View` 来包含项目，因为它会有多个部分。这个 `View` 应用了以下样式：

```
restaurantContainer : { flexDirection : "row", marginTop : 4, marginBottom : 4, borderColor : "#e0e0e0", borderBottomWidth : 2, alignItems : "center" }
```

如果你之前从未见过 flexbox 的实际应用——我们会在第 4 章中再次看到它——我不想在这里让你困惑，所以我会告诉你，`flexDirection` 设置为 `row` 意味着这个 `View` 的子元素将在屏幕上并排水平排列。其余属性用于确保每个项目上下有一些间距，每个项目都有一个两像素厚的浅灰色边框，并且 `View` 内的子元素水平居中。

说到子元素，第一个是一个`Text`组件，它只是餐厅的名称，取自传入 `renderItem` 属性方法的对象。它也应用了一个简单的样式。

```
restaurantName : { flex : 1 }
```

没错，又是 flexbox！这样做是为了让餐厅名称占据尽可能多的空间，减去删除`CustomButton`（`View` 内的第二个子元素）所占用的空间。按钮会根据其文字自动调整大小，因此它实际上有一个确定的宽度，这意味着名称`Text`组件将填充按钮渲染后剩余的任何水平空间。现在，该按钮内部有一个 `onPress` 处理函数，其中发生了一些激动人心的事情。首先，使用 `Alert` API 来请求用户确认删除。有三个按钮：是、否和取消。按下其中任何一个（在 Android 上，由于 `cancelable` 属性设置为 `true`，点击弹出窗口外部也会）都会关闭弹出窗口而不发生任何事情。正如你所料，所有工作都是由“是”按钮处理函数中的代码完成的。

这项工作分两部分进行。首先，必须删除餐厅。这是通过使用 `AsyncStorage` API 来检索餐厅列表完成的。`AsyncStorage` 非常类似于 Web 浏览器中的本地存储，它是一个简单的键值数据存储。你只能在其中存储字符串，因此你必须将任何内容序列化和反序列化为字符串，例如这里的 JavaScript 对象。调用 `getItem()` 方法来获取 `restaurants` 键下的对象。如果还没有任何数据，意味着用户尚未创建任何餐厅，就会创建一个空数组。否则，使用众所周知的（并且在 React Native 代码中可用的）`JSON.parse()` 方法将检索到的字符串反序列化为对象。之后，只需遍历数组，找到键（所有餐厅都有）与正在渲染的 `FlatList` 项目的键匹配的餐厅，并将其从数组中移除。

将其从数组中移除后，下一步是使用 `AsyncStorage.setItem()` 将数组写回存储，并使用 `JSON.stringify()` 将餐厅数组序列化为字符串进行存储。请注意，`getItem()` 和 `setItem()` 都是异步方法，因此你必须在每次调用时提供一个回调处理函数，并且从数组中删除以及调用 `setItem()` 是在 `getItem()` 调用的回调中完成的。最后，在 `setItem()` 调用的回调处理函数中，使用 NativeBase 的 `Toast` API 来显示一条消息，指示删除成功。这以一个小横幅的形式出现在屏幕底部，显示两秒钟，由于类型设置为 `danger`，该提示会显示出来。

方程式的最后一部分是我之前提到的，即首先将数据获取到`FlatList`中。这是在 `componentDidMount()` 方法中完成的，React Native 会在顶层组件创建后调用该方法。

```
componentDidMount() {
    BackHandler.addEventListener( "hardwareBackPress", () => { return true; } );
    AsyncStorage.getItem("restaurants",
        function(inError, inRestaurants) {
            if (inRestaurants === null) {
                inRestaurants = [ ];
            } else {
                inRestaurants = JSON.parse(inRestaurants);
            }
            this.setState({ listData : inRestaurants });
        }.bind(this)
    );
};
```

首先，我们必须考虑当用户在 Android 设备上按下硬件返回键时，应该或不应该发生什么。默认情况下，用户会按照导航顺序反向浏览每个屏幕（当你在屏幕之间切换时，会构建一个栈结构，因此按下返回键只是弹出栈中的屏幕）。这通常正是你想要的效果，但在这个应用中，它并没有按照我期望的逻辑方式工作，所以我想禁用这个功能。为此，你可以使用`BackHandler` API 附加一个事件监听器，且执行函数只需返回 `true`，通常发生的导航行为就会被阻止。

解决了这个问题后，就该将数据加载到 `FlatList` 中了。当然，数据存放在 `AsyncStorage` 里，因此只需使用刚才看到的 `getItem()` 方法，执行同样的空值检查以避免错误，然后在组件上调用 `setState()` 并将餐厅列表作为 `listData` 属性传递即可。React Native 会处理其他所有事情。

## 添加界面

如果我们无法创建餐厅来进行列表展示，那么能够列出餐厅的功能就没什么用处了。这就是添加界面的作用——当然，你可以通过点击列表界面上的“添加餐厅”按钮进入该界面。图 3-9 展示了这个界面。

![../images/467426_1_En_3_Chapter/467426_1_En_3_Fig9_HTML.jpg](img/467426_1_En_3_Fig9_HTML.jpg)

**图 3-9** 餐厅添加界面

每家餐厅可以有多个属性，包括名称、菜系类型、星级评分、价格评级、电话和地址信息。这些信息通过多种数据输入字段输入，包括我们之前构建的 `CustomTextInput` 组件和 React Native 自带的 `Picker` 组件。

不过，在介绍这些之前，我们先看看这个组件是如何开始的。

```
class AddScreen extends React.Component {
constructor(inProps) {
super(inProps);
this.state = { name : "", cuisine : "", price : "", rating : "",
phone : "", address : "", webSite : "", delivery : "",
key : `r_${new Date().getTime()}`
};
}
```

与列表界面类似，首先是使用对父类构造函数的调用进行初始化，然后创建状态对象。这些属性与你可以输入的餐厅信息字段对应，但 `key` 属性除外，它是新添加餐厅的唯一键，只是一个简单的时间戳值。这并非生成对象唯一键最稳健的方式，但足以满足我们这里的需求。

此时值得一提的是，我们一直在查看的 `RestaurantScreen.js` 文件中定义了两个组件（截至目前），一个用于列表界面，另一个用于添加界面。这当然没问题，因为你可以在一个模块（即 `RestaurantScreen.js`）中创建任意数量的类，但只有一个会被导出，我们在完成这个界面的代码后就会看到。

说到代码，接下来我们看看 `render()` 方法。和列表界面一样，我会让你先通读一遍，然后再进行分解（不过现在，我打赌你几乎可以自己完成这部分工作了）。

```
render() { return (
```

由于输入字段较多，设备物理屏幕几乎肯定无法一次性全部显示，因此我们必须支持滚动。这就是容纳所有其他组件的 `ScrollView` 组件发挥作用的地方。这是一个容器组件，允许用户拖动它进行滚动。从某种意义上说，它类似于 `FlatList`，但 `FlatList` 会渲染特定组件，并随着它们进入视野而逐个渲染，而 `ScrollView` 会一次性渲染其所有子组件，并且不需要通过定义函数来渲染每个子组件。如此简单意味着我们唯一需要考虑的是，如果不处理，`ScrollView` 会与状态栏重叠，这就是其应用样式的用途所在。

```
addScreenContainer : { marginTop : Constants.statusBarHeight }
```

再次使用 Expo 的 `Constants` API 来获取状态栏高度，通过简单的 `marginTop` 样式就提供了必要的间距。

现在，考虑一下这个界面，它实际上由两部分组成：数据输入组件以及底部的“取消”和“保存”按钮。为了将这两部分作为独立实体进行样式设置，我们将在 `ScrollView` 内部再创建一个 `View`（这样我们也可以将两个部分整体进行样式设置），然后在该 `View` 内部再创建两个 `View`，一个用于输入组件，一个用于按钮。因此，`ScrollView` 的第一个子元素是一个 `View`，它应用了以下样式：

```
addScreenInnerContainer : { flex : 1, alignItems : "center", paddingTop : 20, width : "100%" }
```

这确保了其子元素居中并水平填满屏幕。顶部还添加了一些内边距，以确保内容滚动时不会覆盖状态栏。

然后，在该 `View` 内部还有另一个 `View`，即我刚才提到的两个 `View` 中的第一个，用于输入组件。它也应用了样式。

```
addScreenFormContainer : { width : "96%" }
```

使用 `96%` 的宽度可以在组件周围留出一些空间，就像在列表界面上所做的那样。

```
<CustomTextInput
    label = "Restaurant Name"
    maxEntryLength = { 20 }
    stateObj = { this }
    stateAttrName = "name"
/>

<View style = { styles.fieldLabel } >
    <Text>Cuisine</Text>
</View>
<View style = { styles.pickerContainer } >
    <Picker
        selectedValue = { this.state.cuisine }
        onValueChange = { (inItemValue) =>
            this.setState({ cuisine : inItemValue }) }
    >
        <Picker.item label = "Chinese" value = "Chinese" />
        <Picker.item label = "Indian" value = "Indian" />
        <Picker.item label = "Italian" value = "Italian" />
        <Picker.item label = "Japanese" value = "Japanese" />
        <Picker.item label = "Mexican" value = "Mexican" />
        <Picker.item label = "Thai" value = "Thai" />
        <Picker.item label = "Vietnamese" value = "Vietnamese" />
        <Picker.item label = "Other" value = "Other" />
    </Picker>
</View>
...
...
```

现在，我们深入到布局中的三层 `View` 容器，此时可以开始添加输入组件了，第一个是 `CustomTextInput` 组件。它用于输入餐厅名称，因此我们通过 `label` 属性提供适当的标签文本，告知最大输入长度（20），并指定哪个对象存储此组件的状态（`this`，即 `AddScreen` 类实例本身的引用，React Native 会知道在其上查找 `state` 属性）以及该 `state` 对象上的属性 `name`。

接下来是输入餐厅菜系类型。这通过 React Native 自带的 `Picker` 组件完成。在 iOS 上它是一个简单的微调控件，在 Android 上则是一个带有可滚动可点击选项列表的弹出对话框，其目的是强制用户从可用选项列表中选择一个。但是，仅放置一个 `Picker` 组件是不够的，因为用户不一定知道它的用途，所以我们会在它前面添加一个 `Text` 组件作为标签，并为该 `Text` 组件应用以下样式：

```
fieldLabel : { marginLeft : 10 }
```

这样做的目的是确保标签与 `Picker` 框的左侧对齐——如果不应用此样式，它们就不会对齐。

`Picker` 本身被包裹在一个 `View` 组件中，以便对其应用以下样式并达到预期效果：

```
pickerContainer : {
...Platform.select({
ios : { },
android : { width : "96%", borderRadius : 8, borderColor : "#c0c0c0", borderWidth : 2,
marginLeft : 10, marginBottom : 20, marginTop : 4
}
})
}
```

好的，作为高级文档工程师和翻译员，我将严格遵循您的注意事项和示例格式，完成以下翻译任务。

该期望效果主要是给 `Picker` 添加边框。此外，宽度设为 96%，`Picker` 将填满该宽度，并添加一些内边距，这一切都是为了美化 `Picker` 并使其适应屏幕。但请注意，这里再次使用了 `Platform.select()`，因为在 iOS 上这些样式并非必需。为了让 `Picker` 在两个平台上看起来相似，需要在 `Picker` 周围包裹 `View`，但要完成任务，还需对 `Picker` 本身应用一些样式。

```
picker : {
...Platform.select({
ios : { width : "96%", borderRadius : 8, borderColor : "#c0c0c0", borderWidth : 2,
marginLeft : 10, marginBottom : 20, marginTop : 4
},
android : { }
})
}
```

这里需要设置样式的是 iOS 端，而 Android 端不需要。将这些样式应用到包裹的`View`和`Picker`上，并考虑`Platform.select()`语句后，最终两个平台上的屏幕外观将非常接近，这正是目标。它们不可能看起来完全一样，因为 iOS 和 Android 上的`Picker`在外观和操作方式上有本质区别，但这种样式能让它们看起来相当相似，这正是我所期望的。

`Picker`本身定义，我认为非常清晰。`prompt`属性仅适用于 Android，因为当点击`Picker`时，Android 会弹出一个供用户选择的弹窗，该属性确保添加屏幕上的标签能复制到弹窗中。`selectedValue`属性将`Picker`与相应的状态对象属性关联，`onValueChange`则处理值变化时的更新。接着，`Picker`下定义了一些子组件，准确来说是`Picker.Item`组件，每个组件都有`label`和`value`，后者将设置到状态中。在下面的代码中，我用省略号略微缩减了列表项以节省空间，但请相信，实际代码中它们都包含在内。

```
<Picker
  selectedValue={this.state.price}
  onValueChange={(inItemValue) => {
    this.setState({ price : inItemValue }) }}
  prompt="Price"
>
  <Picker.Item label="$" value="$" />
  <Picker.Item label="$$" value="$$" />
  <Picker.Item label="$$$" value="$$$" />
  <Picker.Item label="$$$$" value="$$$$" />
</Picker>

<Picker
  selectedValue={this.state.rating}
  onValueChange={(inItemValue) => {
    this.setState({ rating : inItemValue }) }}
  prompt="Rating"
>
  <Picker.Item label="1" value="1" />
  <Picker.Item label="2" value="2" />
  <Picker.Item label="3" value="3" />
  <Picker.Item label="4" value="4" />
  <Picker.Item label="5" value="5" />
</Picker>
```

在菜系字段之后是输入价格（表示餐厅昂贵程度）和评分的字段——两者都是`Picker`——其模式与菜系字段完全相同，所以这里无需赘述。

两个`Picker`组件之后是三个`CustomTextInput`字段，分别用于输入餐厅的电话号码、地址和网站。与价格和评分字段一样，它们与我们之前看过的名字字段差别不大，所以我认为此处也可以跳过。

不过，你有没有注意到这些字段都不是必填的？没错，不是必填！实际上，你可以创建一个没有名称和任何数据的餐厅，这几乎毫无用处。不过，我故意这样做，只是借此提出一个建议：何不休息一下，看看你能否找到让字段变为必填的方法？React Native 是否提供“将此字段设为必填”的标志？还是需要编写代码（例如，在稍后看到的“保存”按钮中）进行验证并在缺少信息时显示提示（这或许算是个提示）？实际上，可能存在多种方式供你选择，包括使用一些第三方库？亲爱的读者，我将这留作你的练习。

```
<Picker
  selectedValue={this.state.delivery}
  onValueChange={(inItemValue) => {
    this.setState({ delivery : inItemValue }) }}
  prompt="Delivery?"
>
  <Picker.Item label="Yes" value="Yes" />
  <Picker.Item label="No" value="No" />
</Picker>
```

在餐厅信息字段的最后，还有一个数据输入字段——另一个`Picker`——用于输入餐厅是否提供外卖配送。这是另一个基本的`Picker`，与其他的相同（当然，选项不同），所以我们不再停留，因为还有更重要的事情要看，那就是按钮。

```
<View>
  <CustomButton
    label="Cancel"
    onPress={() => { this.props.navigation.navigate("ListScreen"); } }
  />
  <CustomButton
    label="Save"
    onPress={() => {
      AsyncStorage.getItem("restaurants",
        function(inError, inRestaurants) {
          if (inRestaurants === null) {
            inRestaurants = [ ];
          } else {
            inRestaurants = JSON.parse(inRestaurants);
          }
          inRestaurants.push(this.state);
          AsyncStorage.setItem("restaurants",
            JSON.stringify(inRestaurants), function() {
              this.props.navigation.navigate("ListScreen");
            }.bind(this)
          );
        }.bind(this)
      );
    } }
  />
</View>
```

按钮位于第二个`View`中，该`View`是我们之前创建的主`View`的子视图（还记得吗？主`View`又是`ScrollView`的子视图）。这个`View`应用了以下样式：

```
addScreenButtonsContainer : { flexDirection : "row", justifyContent : "center" }
```

这里，我希望按钮并排放置，排成一行，因此`flexDirection`值为`row`。但我仍希望按钮本身居中，所以`justifyContent`设为`center`（再次说明，我们将在下一章详细讲解这些 flexbox 和布局内容，但在这章中，你已经看到了最重要的基础）。这个`View`内部包含两个`CustomButton`组件，分别用于“取消”和“保存”。按钮宽度为屏幕的 44%，这样会留出 12%的宽度用于间距。由于父`View`以行形式居中排列这些按钮，这意味着屏幕宽度的 4%将分布在按钮的两侧以及它们之间（毕竟总和必须为 100%）。

“取消”按钮的工作量不大：它只是通过调用顶层组件的`props.navigation`属性的`navigate()`方法导航回列表屏幕，这与“添加餐厅”按钮的`onPress`处理程序中的做法相同。

而“保存”按钮的工作量则更大一些，主要是保存用户刚刚输入的餐厅信息。为此，我们必须先从`AsyncStorage`中获取餐厅列表，就像在列表屏幕上所做的那样。完成后，我们只需将顶层组件的状态对象推送到餐厅数组中（因为它包含了所有要保存的数据），然后将其写回`AsyncStorage`。最后，通过`StackNavigator`导航回列表屏幕，React Native 将借助列表屏幕组件的`componentDidMount()`方法再次触发，从而负责更新列表。

## 还有一点，就像史蒂夫常说的

这里还有一小段代码我们必须看一下，虽然代码量很少，但绝对关键。还记得我曾说过一个模块只能导出一个组件吗？还记得我曾说过我们使用`StackNavigator`通过向`navigate()`方法传递名称来在列表屏幕和添加屏幕之间切换吗？好了，这里就是这两个说法的实际体现：

```
const RestaurantsScreen = StackNavigator(
  { ListScreen : { screen : ListScreen }, AddScreen : { screen : AddScreen } },
  { headerMode : "none", initialRouteName : "ListScreen" }
);
exports.RestaurantsScreen = RestaurantsScreen;
```

这段代码创建了一个`StackNavigator`组件并将其导出。它接收的配置定义了两个屏幕：`ListScreen`和`AddScreen`。对于每个屏幕，我们都将其指向对应的屏幕组件，这样导航器现在就能按名称识别这些屏幕了，这就是我们能够在它们之间导航的方式。我们还告诉导航器，我们不希望显示任何形式的标题栏，并且列表路由（屏幕）是默认显示的屏幕，这与我们在“餐厅选择器”应用中的需求完全一致。

好了，正如他们所说，本章到此结束！嗯，等到下一章再继续。

## 嘿，人物界面呢？

读到这儿，你可能会向前翻看，发现本章结尾近在咫尺，心里犯嘀咕：咦，是不是还有另一个完整的界面要看？你说得没错，确实还有一个*完整*的界面……但我们*不*打算看它。作者太坏了，欺骗忠实读者不提供完整内容！

事情是这样的：人物界面与餐馆界面几乎完全相同，唯一的区别在于餐馆界面在添加界面上有更多数据输入字段。我知道它们几乎相同，因为作为一个天生懒惰的人，我写完餐馆界面后就直接复制粘贴创建了人物界面。（我懂，我懂，复制粘贴编码是反模式，通常我会同意你的看法，但当时因为我不确定这两个界面最初是否会有显著差异，这样做更合理，便于日后处理可能的差异。）结果就是，唯一的实际区别是，所有出现*餐馆*这个词的地方都换成了*人物*。否则，如果你对比它们，会发现相同的核心结构、相同的方法、相同的变量等。人物界面只是比餐馆界面少了几个字段。

所以，与其重复你已经看过的内容，我在这里省几页纸用在他们处。我认为你绝对应该看看下载包里的代码，哪怕只是为了说服自己这个界面没什么特别之处，也是因为你看这类代码越多，核心概念就越会印入脑海，尤其在讲解完餐馆界面之后，应该能巩固所有内容。

## 本章小结

在本章中，我们开始用 React Native 构建一个真实的应用程序。在这个过程中，你接触到了很多内容：导航、自定义组件、第三方组件库、许多组件和 API 的使用，以及一种应用程序架构方法。

在下一章中，我们将通过探索最大的一块代码——决策界面，来收尾餐厅选择器。你将学到一些新内容，包括`flexbox`和布局，我还会稍微谈谈测试和调试。