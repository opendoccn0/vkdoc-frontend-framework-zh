# 文本排版

`flexDirection`属性被设置为`row`，这样两个组件会并排放置，而`marginTop`和`marginBottom`则用于在列表中的每个人之间留出一些空间。

看看`TouchableOpacity`和`CheckBox`的`onPress`属性。发现什么了吗？是的，它们完全相同。除了是否应该将其提取到单独函数中的问题（可能应该，但对于如此琐碎的事情，我不认为这是必要的），它们完全相同，因为如果不是这样，你会发现触摸`CheckBox`不会导致`CheckBox`状态改变。

从概念上讲，你会认为`TouchableOpacity`的`onPress`是在触摸事件时触发的。如果用物理术语来设想，这是有道理的。想象一下`TouchableOpacity`是一个透明的塑料盒，里面有一个`CheckBox`（也许你 3D 打印了一个实际的复选框）。如果你试图按下`CheckBox`，你的手指实际上会先接触`TouchableOpacity`（而且实际上*根本无法*触摸到复选框）。因此，你会将`onPress`处理程序放在`TouchableOpacity`上，事情就会按预期工作。

但是，事实并非如此。

实际发生的情况，或者至少是其行为方式，就像是`TouchableOpacity`以某种方式*知道*它下面有一个复选框，并将触摸事件委托给其`onPress`处理程序。在我们的物理版本中，就好像塑料盒神奇地允许你的手指穿过它触摸下面的复选框，但仅限于复选框所在的位置。如果你在盒子的其他任何地方（或在`TouchableOpacity`上）按下，你的手指不会穿过，并且`TouchableOpacity`的`onPress`会触发。

老实说，我不确定为什么它会这样工作。我无法确定答案。但最终，问题的解决方案就是简单地将相同的处理程序附加到`TouchableOpacity`和`CheckBox`上。这样，用户可以在项目上的任何位置点击并获得所需的效果：切换复选框。

处理程序本身很简单。获取`state`中`selected`数组的引用（你很快就会看到初始填充的内容），根据用户点击的项目的`key`属性切换数组中对应的项目，然后执行`setState()`以反映更新。因为`CheckBox`的`checked`属性与该人在`selected`数组中的条目相关联，所以`CheckBox`的视觉状态会自动更新。另外，说到这个`CheckBox`，它应用了简单的样式。

```
whosGoingCheckbox : { marginRight : 20 }
```

这是为了确保`CheckBox`和人的姓名之间有一些空间，姓名位于`CheckBox`组件之后的`Text`组件中，并应用了此样式：

```
whosGoingName : { flex : 1 }
```

这将强制`Text`组件填充该行上的剩余水平空间。`Text`组件的值只是`people`数组中对象的`firstName`、`lastName`和`relationship`属性的简单拼接。

我忽略了一件事，就是为什么有时对事件处理程序使用`bind()`，而有时不用的原因。简单的答案是，我在不同的地方两种方式都使用了，以向你展示事实上你可以任选其一。然而，你会发现有些情况下你*不能*使用胖箭头表示法，否则你将无法在函数内部通过`this`获得对组件的正确引用。在这些情况下，你必须使用传统的函数表示法，就像这些`onPress`处理程序所做的那样，然后通过`this`将该函数`bind()`到组件。

这样就完成了`FlatList`代码。接下来是该列表下方的按钮。

```
{
    participants = [ ];
    for (const person of this.state.people) {
        if (this.state.selected[person.key]) {
            const participant = Object.assign({}, person);
            participant.vetoed = "no";
            participants.push(participant);
        }
    }
    if (participants.length === 0) {
        Alert.alert("呃，你醒着吗？",
            "你没有选择任何人参加。想再试一次吗？",
            [ { text : "确定" } ], { cancelable : false }
        );
    } else {
        this.props.navigation.navigate("PreFiltersScreen");
    }
} }
/>

); }
```

我们真正关心的是`onPress`属性，它负责创建一个将参与此活动的人员数组，因此变量名为`participants`。这很简单，只需遍历`state`中的`people`数组，对于每个人，在`selected`数组中查找该人的条目是否为`true`。如果是，则将此人复制到`participants`数组中，并添加一个设置为`no`的`vetoed`属性（这将在后续屏幕中变得相关）。现在，如果我们这样做并发现`participants`数组中没有条目，那么自然用户没有选择任何人，因此会弹出一个警告告知他们。否则，我们使用通常的 React Navigation 方法将用户转移到 Pre-Filters 屏幕，这是我们接下来要看的。

在此之前，我们还有最后一段代码需要为这个屏幕查看，那就是我之前答应你很快就能看到的`componentDidMount()`方法。这是它的代码。

```
componentDidMount() {
    BackHandler.addEventListener("hardwareBackPress", () => { return true; });
    AsyncStorage.getItem("people",
        function(inError, inPeople) {
            if (inPeople === null) {
                inPeople = [ ];
            } else {
                inPeople = JSON.parse(inPeople);
            }
            const selected = { };
            for (const person of inPeople) { selected[person.key] = false; }
            this.setState({ people : inPeople, selected : selected });
        }.bind(this)
    );
};
```

这里的任务，因为此方法在组件创建时触发（即屏幕显示时），是填充`state`中的`people`列表，从`AsyncStorage`中拉取数据。你在 Restaurants 屏幕中看到过相同的代码，不过我们当时加载的是餐馆，所以它应该看起来很熟悉。一旦生成了该数组，就会创建`selected`数组，为`inPeople`数组中的每个人设置一个条目，值设置为`false`，以表明他们尚未被选中。最后，两者都被设置到`state`中，这个屏幕就准备好了！

## PreFiltersScreen 组件

Pre-Filters 屏幕（即`PreFiltersScreen`组件）是用户选择谁要去之后看到的屏幕，它允许用户将某些餐馆从考虑列表中过滤掉。我将为你把代码分解成块，使其更易于理解，从构造函数开始。

```
class PreFiltersScreen extends React.Component {
    constructor(inProps) {
        super(inProps);
        this.state = { cuisine : "", price : "", rating : "", delivery : "" };
    }
```

没有任何意外。只是快速调用父类构造函数并定义了一个状态对象。根据四个条件可以对餐馆进行过滤：`cuisine`类型、`price`（小于或等于）、`rating`（大于或等于）以及是否提供`delivery`服务。这些值在状态对象中表示，并且当然会随着用户的修改而由数据输入字段设置。

接下来是`render()`方法。

```
render() { return (

    Pre-Filters

```

首先，像往常一样，我们有一个容器元素，在这种情况下是`ScrollView`。这是为了我们有一个可滚动的组件，因为渲染出的组件将比当今市场上任何设备的屏幕都要长，如果没有这个，用户将无法向下滚动查看更多内容。应用于此组件的样式很简单。

```
preFiltersContainer : { marginTop : Constants.statusBarHeight }
```

正如你在上一个屏幕中所见，顶部需要留出一点空间，以避免与状态栏重叠。然后，在该空间内部嵌套一个 `View`，我们可以用它来引入一些布局。虽然可以直接将必要的样式应用到 `ScrollView` 本身，但将其作为 `ScrollView` 的子元素来处理，可以让我们有机会将两者的样式分开，如果这个屏幕将来需要扩展，这将提供更大的灵活性。应用到这个子 `View` 的样式也相当基础。

```
preFiltersInnerContainer : { flex : 1, alignItems : "center", paddingTop : 20, width : "100%" }
```

通过 `flex:1`，它将填充其父容器，并且由于 `alignItems` 设置，其子元素将居中对齐。这里添加了一些内边距。这是必要的，因为当用户滚动时，`ScrollView` 上的内边距会滚出视野，导致项目覆盖状态栏。在此处添加内边距可以确保这种情况不会发生。最后，让这个 `View` 占据显示器的整个宽度，确保我们有最大的可用空间来开始工作。

在这个 `View` 内部还有另一个 `View`，它是数据输入控件（可以看作是我们的预过滤“表单”）的容器。这样做的目的是为了应用以下样式，从而在屏幕的两侧提供内边距。

```
preFiltersScreenFormContainer : { width : "96%" }
```

在这个第三层 `View` 内部，还有另一个 `View`，其中包含一个 `Text` 组件。这为屏幕提供了一个标题，与上一个屏幕类似。这个 `View` 和 `Text` 组件的样式分别如下：

```
preFiltersHeadlineContainer : { flex : 1, alignItems : "center", justifyContent : "center" }
preFiltersHeadline : { fontSize : 30, marginTop : 20, marginBottom : 20 }
```

`View` 的样式是必要的，因为默认情况下，其父容器（样式为 `preFiltersScreenFormContainer`）会左对齐（记住，`flex-start` 是默认值），但我们希望它居中对齐，因此将 `Text` 组件包裹在一个 `View` 中，并为其添加了居中对齐。`Text` 组件的样式与上一个屏幕的标题相同。

到目前为止，一切顺利。现在，我们可以开始放入用于过滤的数据输入组件，首先从菜系类型开始。

```
Cuisine

this.setState({ cuisine : inItemValue }) } >

...

...

```

实际上，每个过滤字段都由一个作为字段标签的 `Text` 组件和一个数据输入组件本身（此处为 `Picker`）组合而成。应用于标签（所有标签，不仅仅是这一个）的样式是：

```
fieldLabel : { marginLeft : 10 }
```

这用于在左侧留出一点空间，以便标签与 `Picker` 框的边缘对齐，就像在“添加餐厅”屏幕上看到的那样。

`Picker` 本身与 `state` 对象中的 `cuisine` 属性绑定，并包裹在一个应用了以下样式的 `View` 中：

```
pickerContainer : {
...Platform.select({
ios : { },
android : { width : "96%", borderRadius : 8, borderColor : "#c0c0c0", borderWidth : 2,
marginLeft : 10, marginBottom : 20, marginTop : 4 }
})
}
```

你在之前的“添加餐厅”屏幕上也看到过相同的样式，所以这里无需赘述。同样，应用于 `Picker` 本身的 `picker` 样式也与在“添加餐厅”屏幕上一瞥而过的相同，但这里再次列出，免得你只听我的一面之词。

```
picker : {
...Platform.select({
ios : { width : "96%", borderRadius : 8, borderColor : "#c0c0c0", borderWidth : 2,
marginLeft : 10, marginBottom : 20, marginTop : 4 }, android : { }
})
}
```

请注意，我为了节省一点空间而缩减了 `Picker.Item` 子元素的列表，但像你期望的那样，它们都在那里。`onChange` 处理程序的作用只是将 `Picker` 的新值设置到 state 对象中。

在菜系类型 `Picker` 之后，是用于价格、评分和配送的 `Picker`。但是，考虑到它们除了分别获取和设置 `state` 对象的 `price`、`rating` 和 `delivery` 属性之外，与菜系类型的 `Picker` 完全相同，我们就跳过它们吧。（不过，请务必获取下载代码包并查看一下，只是为了确认。）这就引出了屏幕底部的“下一步”按钮，当用户做出预过滤选择后会点击它。这个按钮是此屏幕所有实际操作发生的地方。

```
 {
AsyncStorage.getItem("restaurants",
function(inError, inRestaurants) {
if (inRestaurants === null) {
inRestaurants = [ ];
} else {
inRestaurants = JSON.parse(inRestaurants);
}
filteredRestaurants = [ ];
for (const restaurant of inRestaurants) {
let passTests = true;
if (this.state.cuisine !== "") {
if (Object.keys(this.state.cuisine).length > 0) {
if (restaurant.cuisine !== this.state.cuisine) {
passTests = false;
}
}
}
if (this.state.price !== "") {
if (restaurant.price > this.state.price) { passTests = false; }
}
if (this.state.rating !== "") {
if (restaurant.rating

); }
```

当然，`onPress` 处理程序是核心所在，它的工作首先是从 `AsyncStorage` 中获取餐厅列表，就像你在前面不同地方看到过几次的那样。一旦我们将它们放入 `inRestaurants` 数组，下一步就是创建一个空的 `filteredRestaurants` 数组。回想一下，这是一个模块级全局变量，所以我们只是确保此时它是一个空数组。（确实不应该有任何办法让它不是空的，但一点防御性编程总是无害的。）接下来，我们遍历检索到的餐厅列表。对于每个餐厅，`passTests` 标志被设置为 `true`，所以我们一开始假设每个餐厅都会被包含在最终数组中。然后，基于选定的过滤条件（如果有的话）执行测试。每个条件都会检查是否为空，为空表示用户没有为该条件设置值；对于任何非空的条件，会执行相应的逻辑，任何未通过测试的餐厅，其 `passTests` 会被设置为 `false`。最后，如果遍历之后数组仍为空，我们会告知用户应用无事可做，并建议他们更改预过滤条件。如果至少有一个餐厅，则导航用户到 `ChoiceScreen`（选择屏幕），这是我们接下来要查看的代码块。

## ChoiceScreen 组件

接下来要亮相的代码是 `ChoiceScreen` 组件。这是应用选择一个餐厅并展示给用户的界面。该屏幕使用一个 `Modal` 组件（一个弹出对话框窗口）来显示选定的餐厅。当团体中有人决定否决这个选择时，它也会使用一个 `Modal`，这两个 `Modal` 都是这段代码的一部分。在讨论这些之前，让我们先看看组件是如何开始的。到现在为止，这已不是什么新鲜事了。

```
class ChoiceScreen extends React.Component {
constructor(inProps) {
super(inProps);
this.state = { participantsList : participants, participantsListRefresh : false,
selectedVisible : false, vetoVisible : false, vetoDisabled : false, vetoText : "Veto"
};
}
```

是的，就是调用父类构造函数和一个 state 对象。这个 state 对象的属性如下：

*   `participantsList`：参与决策的人员列表。用于在主屏幕（不在 `Modal` 中的部分）上列出人员，并指示是否有任何人行使了否决权。

*   `participantsListRefresh`：一个布尔标志，用于在否决后更新人员列表。（别担心，我会在讨论列表代码时解释这一点。）

*   `selectedVisible`：一个布尔值，告诉 React Native 显示所选餐厅的 `Modal` 是否可见。

*   `vetoVisible`：一个布尔值，与 `selectedVisible` 类似，用于告知 React Native 用户选择否决者的 `Modal` 是否可见。

# 属性说明

- `vetoDisabled`：一个`Boolean`值，用于确定所选餐厅`Modal`上的“否决”按钮是否禁用。（如果没有剩余可否决的人，则应禁用该按钮。）
- `vetoText`：包含“否决”按钮的文本，当没有剩余可否决的人时，文本将变为“No Vetoes Left”。（这比仅禁用按钮更好，因为这样用户不会疑惑按钮为何被禁用。）

# render() 方法解析

现在，我们来看`render()`方法。为了方便你消化代码，我将分块讲解，先从以下片段开始：

```
render() { return (
```

和往常一样，我们有一个容器元素，它通常是一个`View`组件。其样式与“Who's Going”界面中的容器`View`相同，如果你不记得了，可以参阅相关部分。

# Modal 组件详解

接下来是第一个`Modal`组件。它用于显示随机选择的餐厅的信息：

```
  { } } >

    {chosenRestaurant.name}

    This is a {"\u2605".repeat(chosenRestaurant.rating)} star

    {chosenRestaurant.cuisine} restaurant

    with a price rating of {"$".repeat(chosenRestaurant.price)}

    that {chosenRestaurant.delivery === "Yes" ? "DOES" : "DOES NOT"} deliver.

  {
    this.setState({ selectedVisible : false, vetoVisible : false });
    this.props.navigation.navigate("PostChoiceScreen");
  } />
  {
    this.setState({ selectedVisible : false, vetoVisible : true });
  } />
```

## 属性详解

`presentationStyle`属性用于控制`Modal`的显示方式。在大多数情况下，这仅会在大屏设备（如 iPad）上产生明显效果，因为在其他设备上，无论设置如何（或只有细微视觉差异），它都会全屏显示。`formSheet`设置是四种显示方式之一，它将`Modal`显示为居中于屏幕的窄宽度视图。其他设置包括：
- `fullScreen`：我认为其含义显而易见。
- `pageSheet`：部分覆盖底层视图并居中显示。
- `overFullScreen`：与`fullScreen`相同，但允许透明效果。

此`Modal`的`visible`属性与`state`对象中的`selectedVisible`属性绑定，因此显示`Modal`的方式是更改`state`中的该值。另一个`Modal`也会采用类似方式，使用`vetoVisible`属性。

`animationType`属性决定了用于显示`Modal`的动画类型。值为`slide`会使`Modal`从底部滑入（值为`fade`则淡入视图，值为`none`则无动画显示，此为默认值）。`onRequestClose`属性允许你在`Modal`关闭时执行一些代码。在本例中，我们不需要执行任何操作；然而，此属性是必需的，如果不提供，我们会收到一个`YellowBox`警告，因此传入了一个空函数。（错误和警告将在本章的“调试与故障排除”部分讨论，届时会介绍`YellowBox warning`这一术语。简而言之，它是运行应用时出现在屏幕上的警告，形式是一个黄色框。）

## 内部布局与样式

在`Modal`内部，我们以一个`View`开始其内容，并应用以下样式：

```
selectedContainer : { flex : 1, justifyContent : "center" }
```

`Modal`就像你在 React Native 中做的其他事情一样，你需要提供一个单一组件，该组件当然可以包含子组件，所以这就是那个顶层组件。它将填满`Modal`并使其子元素水平居中。主要布局轴是垂直的，因为默认布局是`column`，请记住。在这个顶层`View`内部是另一个`View`，我们在此应用一个样式来垂直居中其子元素。

```
selectedInnerContainer: { alignItems : "center" }
```

这个 `View` 内部首先是一个 `Text` 组件，其值为 `chosenRestaurant` 对象的 `name` 属性。我们希望它以大号字体显示，因此使用了以下样式：

```
selectedName : { fontSize : 32 }
```

接下来是另一个 `View` 组件，应用了以下样式：

```
selectedDetails : { paddingTop : 80, paddingBottom : 80, alignItems : "center" }
```

这样可以确保餐厅详情上方和下方都有较大的间距，而这些详情正是该 `View` 中居中的子元素。每一行详情都是一个独立的 `Text` 组件，由于我希望文字比常规大一些，但又不必像餐厅名称那样大，因此每个组件都应用了以下样式：

```
selectedDetailsLine : { fontSize : 18 }
```

## 文本内容与逻辑

四个 `Text` 组件中包含了一些有趣的内容。第一个 `Text` 组件的值如下：

```
This is a {"\u2605".repeat(chosenRestaurant.rating)} star
```

首先，可以看到你可以在字符串中使用 Unicode 字符编码（正如我所做的那样）来显示星形字符。由于 JavaScript 中的字符串具有 `repeat()` 方法，我利用它根据 `chosenRestaurant.rating` 属性显示相应数量的星形字符。第三个 `Text` 组件对餐厅的价格做了类似处理，但这里无需使用 Unicode 值，因为美元符号 `$` 可以直接使用（不过，如果这个应用做了合适的国际化处理，我们很可能需要用 Unicode 来显示设备所在国家对应的货币符号）。第四个 `Text` 组件包含了一点三元逻辑，根据 `chosenRestaurant.delivery` 属性的值显示“可以配送”或“不能配送”。

## 按钮与状态管理

这个 `Modal` 包含两个 `CustomButton` 组件，第一个用于用户接受该餐厅时，第二个用于有人想要否决该选择时。对于“接受”按钮，`onPress` 事件处理器将 `state` 对象中的 `selectedVisible` 和 `vetoVisible` 属性更新为 `false`，这会促使 React Native 隐藏这两个 `Modal`。（请记住，无论它们当前是否可见，它们始终存在。）然后，它会将应用导航到“选择后”屏幕，本章后面会介绍该屏幕。

第二个 `CustomButton` 从 `state` 对象的 `vetoText` 属性获取标签文本，并从 `state` 中的 `vetoDisabled` 属性接收其 `disabled` 属性的值。设置这些值的代码稍后将会看到，但关键在于它们必须是动态的，因此需要与状态属性绑定。`onPress` 处理器则通过改变状态来隐藏当前 `Modal` 并显示下一个（用于执行否决操作）。

# 第二个 Modal

第二个 `Modal` 稍微复杂一些，其代码如下：

```javascript
{ } } >

谁在否决？

{ participants.map((inValue) => {
if (inValue.vetoed === "no") {
return  {
for (const participant of participants) {
if (participant.key === inValue.key) {
participant.vetoed = "yes";
break;
}
}
let vetoStillAvailable = false;
let buttonLabel = "无否决权剩余";
for (const participant of participants) {
if (participant.vetoed === "no") {
vetoStillAvailable = true;
buttonLabel = "否决";
break;
}
}
for (let i = 0; i

{inValue.firstName + " " + inValue.lastName}

;
}
})
}

{
this.setState({ selectedVisible : true, vetoVisible : false });
} }
/>
```

`Modal` 本身的定义与前一个相同，因此这里没有什么新内容。它的子元素也与另一个 `Modal` 类似，以一个作为容器的顶级 `View` 开始，并应用了以下样式：

```
vetoContainer: { flex : 1, justifyContent : "center" }
```

# 否决模态框

## 布局与样式

这与前一个 `Modal` 的顶级子元素作用相同，即填满 `Modal` 并使其子元素沿主轴方向居中。同样地，与前一个 `Modal` 一样，第一个 `View` 内部嵌套了第二个 `View`，以便应用进一步的布局配置，如以下样式所示：

```
vetoContainerInner: { justifyContent : "center", alignItems : "center", alignContent : "center" }
```

这次我们希望子元素在两个轴上都居中，因此使用了你看到的弹性盒（flexbox）设置。这些子元素以一个标题 `Text` 组件开头，使用了以下样式定义：

```
vetoHeadline : { fontSize : 32, fontWeight : "bold" }
```

没错，这也与第一个 `Modal` 相同。到目前为止，差异不大，但下一个子组件就不同了，它是一个 `ScrollView`。这里的目标是显示一个人物列表，与主屏幕该 `Modal` 下方显示的列表相同，即参与人员的列表，然后允许用户点击其中一人来表明他们正在行使否决权。由于这个列表可能任意长，我们需要一个可滚动的区域，简单的 `ScrollView` 就能满足要求。这个 `ScrollView` 使用了以下样式：

```
vetoScrollViewContainer : { height : "50%" }
```

这只是我通过反复试验确定的一个任意高度，它最终能大致占满 `Modal` 中可用的区域（在考虑了标题和按钮之后）。

## 动态生成列表

现在有趣的部分来了：`ScrollView` 自然需要有子元素，但如何获取一个数组（本例中是 `participants`）并动态生成子元素列表呢？一种方法是使用 JavaScript 数组提供的 `map()` 方法。这个方法允许你遍历数组的每个元素，通过一个函数处理它，并返回某个结果。在本例中，我们要返回的是 React Native 组件的配置。通过将 `map()` 调用包裹在花括号中，JSX 知道这是一个表达式，表达式的输出将替换该表达式的位置。在这种场景下，表达式就是针对数组中的每个成员执行所提供的函数的结果。因此，我们最终为 `ScrollView` 生成了一个或多个子元素。

`map()` 为数组中每个元素执行的函数返回什么？作为顶级元素，它返回一个你之前见过的 `TouchableOpacity`。不过，这里你会注意到它有一个 `key` 属性，其值取自 `inValue`（即 `participants` 数组中下一个人对象的 `key` 属性）。实际上，在这个 `Modal` 中并不需要这个 `key` 值来实现功能，但没有它，你会收到一个警告，提示迭代器中的每个元素都必须有一个 key。因此，即使它不是必需的，我们也设置了 `key` 属性。

对于 `participants` 数组中的每一项，我们检查其 `vetoed` 属性。如果它为 `no`，表示此人仍然拥有否决权，因此会被包含在列表中。否则，他/她就不会被列入。一旦确定某人要被包含，我们会定义 `TouchableOpacity`，并指定 `key` 和以下样式：

```
vetoParticipantContainer : {paddingTop : 20, paddingBottom : 20 }
```

这会在列表中每个人的姓名上下方增加一些间距。这也意味着用户的触摸目标高度是舒适的 40 像素，因此大多数用户能轻松点中正确的姓名而不会误触其他人。

## 处理否决操作

`TouchableOpacity` 的 `onPress` 才是真正执行操作的地方，首先将点中的人标记为已否决。这需要遍历 `participants` 数组，直到找到 `key` 与点中项匹配的元素，并将其 `vetoed` 属性设置为 `yes`。注意，该属性被设置为 `yes` 或 `no`，而不是布尔值 `true` 或 `false`——你可能会理所当然地认为应该用布尔值——但这样设置有一个很好的理由，这个理由很快就会明了。

完成这一步后，我们必须检查是否还有人可以行使否决权。这样做是为了在无人可否决时禁用“否决”按钮，同时将其标签文本更改为更贴切的 `No Vetoes Left`（无剩余否决权）字符串。之后，就该将已被否决的餐厅从候选列表中移除。回想一下，我们在“预筛选”界面之后，将餐厅对象复制到了一个新的 `filteredRestaurants` 数组中，因此我们可以直接使用 `splice()` 方法从该数组中删除，无需担心破坏任何永久数据。这个数组及其数据仅用于决策过程，所以不用担心。

作为倒数第二步，我们必须更新 `state` 对象以反映所有这些操作。这意味着将 `selectedVisible` 设置为 `false`，以确保 `Modal` 被隐藏（它本应已被隐藏，但再次强调，多做一点防御性编程并非坏事），同样地，也要设置 `vetoVisible` 属性。否决按钮的标签通过 `vetoText` 属性设置为先前确定的 `buttonLabel` 值。`vetoDisabled` 属性是 `vetoStillAvailable` 变量值的取反，该变量也在上一步中确定。最后，我们切换了 `participantsListRefresh` 属性的值。这是怎么回事呢？要解释这一点，我们需要查看主“选择”界面上的参与者列表，但我们还没有讲到那里，所以先放一放。不过请记住，无论发生什么，这个值都会被切换。它正在变化，这才是最重要的。

在讨论那一点之前，我们先来看一下作为 `TouchableOpacity` 子元素的 `Text` 组件，它应用了以下样式：

```
vetoParticipantName : { fontSize : 24 }
```

显示的值是当前正在渲染的参与者的 `firstName` 和 `lastName` 属性的拼接结果（通过 `inValue` 参数传递给 `map()` 函数）。这个 `Text` 组件结束了 `ScrollView`，接下来只需处理一个 `CustomButton`，即“算了”按钮，它允许用户在误触“选定模态框”上的“否决”按钮时中止否决操作。这需要将 `state` 中的 `selectedVisible` 设置为 `true`，`vetoVisible` 设置为 `false`，以重新显示“选定”模态框并隐藏“否决”模态框。顺便提一下，这个 `CustomButton` 应该居中显示，并且（几乎）占据 `Modal` 的整个宽度，因此其包含的 `View` 应用了以下样式：

```
vetoButtonContainer : { width : "100%", alignItems : "center", paddingTop : 40 }
```

## 取消按钮

现在，解决了第二个“模态框”之后，我们可以来谈谈“选择”界面了。这个界面是在没有任何模态框显示时看到的（当模态框显示时也能看到它的一部分，不过在大屏设备上只能看到一部分）。

# 选择界面

首先，我们还有另一个标题 `Text`，就像你之前多次见到的那样，它的样式也和之前一样，所以我们直接来看更有趣的部分，也就是紧随其后的 `FlatList` 组件。

```
{item.firstName} {item.lastName} ({item.relationship})

Vetoed: {item.vetoed}

}
/>
```

当然，这个组件负责列出本次决策的参与者。`data` 属性绑定到了 `state` 对象的 `participantsList` 属性，并应用了以下样式：

```
choiceScreenListContainer : { width : "94%" }
```

你应该已经熟悉了：使用 94% 宽度可以在两侧留出一些间距，因为父容器的子元素是居中的。然后，`renderItem` 属性是一个函数，它为 `data` 数组中的每一项返回一个组件。该函数返回的顶层组件是一个 `View`，应用了以下样式：

```
choiceScreenListItem : { flexDirection : "row", marginTop : 4, marginBottom : 4,
borderColor : "#e0e0e0", borderBottomWidth : 2, alignItems : "center" }
```

在这里，`FlatList` 中的每一行都由两个 `Text` 组件组成，因此我们必须使用 `flexDirection: "row"` 来将它们并排放置。顶部和底部留有一些间距，这样 `FlatList` 中的项目就不会靠得太近（这是一种审美选择），然后在每个项目的底部添加了浅灰色边框（同样是一种审美选择）。两个 `Text` 组件：第一个显示人物的姓名和关系，第二个显示他们是否已否决。第一个 `Text` 组件使用了以下样式：

```
choiceScreenListItemName : { flex : 1 }
```

这是为了确保姓名能够填满所有可用空间（这将是行的大部分空间，因为第二个 `Text` 组件的宽度通常很小）。说到第二个 `Text` 组件，它回答了之前关于为什么 `vetoed` 属性设置为 `yes` 或 `no` 而不是 `true` 或 `false` 的问题：因为这里会原样显示，而 `yes` 或 `no` 对用户更友好（这也是为什么它总是宽度很小的原因）。

如果你一直很留心，肯定会问：“嘿，等等，那个`extraData`属性是干什么用的？” 这正是我之前跳过的`participantsListRefresh`状态属性发挥作用的地方。事情是这样的：当 React Native 检测到这个属性的值发生变化时，无论数据是否改变，它都会重新渲染列表。这一点很重要，因为当有人否决了一个餐厅选项时，我们会更新`state`对象中`participantsList`数组里对象的`vetoed`属性，但有时当对象的属性被修改时，React Native 可能无法察觉到`state`中数据的这种变化。如果你回去看看“否决”按钮的代码，你会注意到`setState()`的调用并没有包含设置`participantsList`。即使这样做了，也不会让 React Native 察觉到`vetoed`属性的变化。可以这样理解：React Native 非常擅长检测`state`的`直接`属性的变化，但它并不总是能很好地检测到作为`state`直接属性的集合中对象属性的变化。在“否决”按钮的`onPress`处理代码中，将`state.participantsList`指向一个全新的数组？React Native 会注意到并重新渲染列表。修改`state.participantsList`已指向的数组内部对象的属性？React Native 不会注意到。所以，你需要通过`extraData`属性给它一点“推动”。只要该属性的值发生变化，存储什么内容并不重要。这足以强制 React Native 重新渲染列表，而这正是我们需要的。

最后，在`FlatList`之后，我们有一个简单的`CustomButton`，它触发应用随机选择一家餐厅。

```
{
  const selectedNumber = getRandom(0, filteredRestaurants.length - 1);
  chosenRestaurant = filteredRestaurants[selectedNumber];
  this.setState({ selectedVisible : true });
} }
/>
```

最后，我们终于可以看到第三章开头提到的`getRandom()`函数是如何起作用的了。选择一个随机数后，`filteredRestaurants`数组中该索引对应的对象被存入`chosenRestaurant`（还记得吗，这是之前定义的模块级全局变量之一），然后调用`setState()`，将`selectedVisible`设置为`true`，以显示`Modal`。这就是“选择”屏幕及其关联的`Modal`的全部内容！我们只剩一个屏幕需要介绍，当然，它就是用户在做出选择后看到的界面。

## `PostChoiceScreen`组件

最后一个屏幕是“选择后”屏幕，即用户在做出选择后看到的界面。这个屏幕除了最初的“决策时间”屏幕外，结构简单，不包含任何你之前未遇到过多次的内容。以下是该屏幕的代码：

```
class PostChoiceScreen extends React.Component {
  constructor(inProps) { super(inProps); }
```

构造函数只是调用父类构造函数，并将传入的`props`传递给它。如果你回头看看“决策时间”屏幕，会注意到那里没有构造函数。我故意这样做，是为了演示严格来说你并不`必须`有构造函数，也不`必须`将`props`传递给父类构造函数。但需要明确的是，你几乎总是`应该`这样做。“决策时间”屏幕的代码之所以能工作（而且它本身是一个非常简单的屏幕），只是因为不涉及`props`，这里也是如此。请注意，两个自定义组件是相同的；它们都没有构造函数来将`props`传递给父类构造函数，但一切仍然按预期运行。但由于`React Native`会替你处理一些你可能甚至没有意识到的事情，并且考虑到将来你可能会尝试使用某个`prop`却发现事情不如预期，因此始终使用构造函数并至少将`props`传递给父类构造函数是更安全的做法。虽然你通常可以跳过这一步，但以后可能会遇到难以解决的问题，所以我建议养成始终执行上述操作的习惯。

构造函数之后是`render()`方法。

```
render() { return (
  <View style={styles.postChoiceScreenContainer}>
    <Text style={styles.postChoiceHeadline}>Enjoy your meal!</Text>
    <View style={styles.postChoiceDetailsContainer}>
      <View style={styles.postChoiceDetailsRowContainer}>
        <Text style={styles.postChoiceDetailsLabel}>Name:</Text>
        <Text style={styles.postChoiceDetailsValue}>{chosenRestaurant.name}</Text>
      </View>
      <View style={styles.postChoiceDetailsRowContainer}>
        <Text style={styles.postChoiceDetailsLabel}>Cuisine:</Text>
        <Text style={styles.postChoiceDetailsValue}>{chosenRestaurant.cuisine}</Text>
      </View>
      <View style={styles.postChoiceDetailsRowContainer}>
        <Text style={styles.postChoiceDetailsLabel}>Price:</Text>
        <Text style={styles.postChoiceDetailsValue}>{"$".repeat(chosenRestaurant.price)}</Text>
      </View>
      <View style={styles.postChoiceDetailsRowContainer}>
        <Text style={styles.postChoiceDetailsLabel}>Rating:</Text>
        <Text style={styles.postChoiceDetailsValue}>{"\u2605".repeat(chosenRestaurant.rating)}</Text>
      </View>
      <View style={styles.postChoiceDetailsRowContainer}>
        <Text style={styles.postChoiceDetailsLabel}>Phone:</Text>
        <Text style={styles.postChoiceDetailsValue}>{chosenRestaurant.phone}</Text>
      </View>
      <View style={styles.postChoiceDetailsRowContainer}>
        <Text style={styles.postChoiceDetailsLabel}>Address:</Text>
        <Text style={styles.postChoiceDetailsValue}>{chosenRestaurant.address}</Text>
      </View>
      <View style={styles.postChoiceDetailsRowContainer}>
        <Text style={styles.postChoiceDetailsLabel}>Web Site:</Text>
        <Text style={styles.postChoiceDetailsValue}>{chosenRestaurant.webSite}</Text>
      </View>
      <View style={styles.postChoiceDetailsRowContainer}>
        <Text style={styles.postChoiceDetailsLabel}>Delivery:</Text>
        <Text style={styles.postChoiceDetailsValue}>{chosenRestaurant.delivery}</Text>
      </View>
    </View>
    <CustomButton text="OK" onPress={ () => this.props.navigation.navigate("DecisionTimeScreen") } />
  </View>
); }
```

是的，整个屏幕基本上只是一系列用于显示餐厅详细信息的`Text`组件。它以一个容器`View`开始（几乎每个`React Native`组件都是这样），并应用了以下样式：

```
postChoiceScreenContainer : { flex : 1, justifyContent : "center", alignItems : "center",
  alignContent : "center" }
```

现在你应该对这个样式非常熟悉了，因为它与“决策时间”屏幕中使用的样式相同，且目的相同：填满整个屏幕（`flex:1`）并使所有子元素在水平和垂直方向上居中。

这个`View`的第一个子元素是一个用作屏幕标题或大标题的`Text`组件，它使用了以下样式：

```
postChoiceHeadline : { fontSize : 32, paddingBottom : 80 }
```

显然，这里的目的是让文本更大，并确保标题下方与包含餐厅详细信息的框之间有一定间距。

说到那个框，它就是标题后面的下一个`View`组件的作用，该组件应用了以下样式：

```
postChoiceDetailsContainer : { borderWidth : 2, borderColor : "#000000", padding : 10,
  width : "96%" }
```

## 样式与布局详解

这给了我们一个两像素的实心黑色侧边框，并确保边框与盒子内部内容之间有十像素的内边距。我还将宽度设置为略小于 100%，以确保屏幕边缘与盒子之间留有空间，只是因为我个人认为这样看起来更好。

在该`View`内部包含一系列其他`View`，每个都包含关于餐厅的一些信息。此处的目标是确保字段标签所占用的空间保持一致，无论标签本身是什么。这听起来很像一种多列布局，准确来说是两列，第一列包含标签，第二列包含实际数据。为了实现这一点，每个`View`组件都应用了以下样式：

```
postChoiceDetailsRowContainer : { flexDirection : "row", justifyContent : "flex-start",
  alignItems : "flex-start", alignContent : "flex-start" }
```

将`flexDirection`设置为`row`可以让子元素按行排列，从而实现了目标。这里，我们希望每个子元素的内容都左对齐，这样所有标签都能对齐（如果居中对齐，它们会“浮动”，看起来像没有对齐一样），这就是为什么`justifyContent`、`alignItems`和`alignContent`都使用了`flex-start`。

现在，在每个`View`组件内部，有两个`Text`组件，一个用于标签，一个用于字段的数据（餐厅名称、菜系类型等）。第一个`Text`组件应用了以下样式：

```
postChoiceDetailsLabel : { width : 70, fontWeight : "bold", color : "#ff0000" }
```

这使得标签列的宽度固定为 70 像素，并且标签显示为红色粗体。这样设置宽度是为了确保无论实际标签文本的宽度如何，标签后面的数据组件都能正确对齐。（如果允许标签动态调整大小，数据会左右移动，无法正确对齐。）

最后，我们拥有实际的数据`Text`组件，每个组件引用先前填充的`chosenRestaurant`对象的某个属性来提供要显示的值。这些组件应用了简单的样式。

```
postChoiceDetailsValue : { width : 300 }
```

这避免了可能出现的较长值自动换行。它们现在会被截断。但这个宽度足以容纳我能想到的任何“现实”值。

该源文件中仅剩最后一段代码，即`StackNavigator`的配置。

## DecisionScreen 组件

```javascript
const DecisionScreen = StackNavigator(
{ DecisionTimeScreen : { screen : DecisionTimeScreen },
WhosGoingScreen : { screen : WhosGoingScreen },
PreFiltersScreen : { screen : PreFiltersScreen },
ChoiceScreen : { screen : ChoiceScreen },
PostChoiceScreen : { screen : PostChoiceScreen }
},
{ headerMode : "none" }
);
```

正如你在 Restaurants 屏幕代码中看到的那样，我们必须告诉`StackNavigator`该栈控制哪些屏幕，并为其提供组件的引用。同样，与 Restaurants 屏幕一样，我们不希望显示标题栏，因此再次将`headerMode`设置为`none`。

之后，我们必须导出`StackNavigator`，因为它是顶层组件。

```javascript
exports.DecisionScreen = DecisionScreen;
```

至此完成！这个屏幕也不需要`componentDidMount()`方法。至此，Restaurant Chooser 已是一个完整的应用，你已经探索了构成它的所有代码。是不是很有趣？

## 调试与故障排除

编写代码当然只是工作的一部分。调试代码是另一个重要部分，而这部分我还没有详细讨论。当然，你已经看到可以使用`console.*`方法将消息输出到运行 Expo 服务器的控制台（你在 Web 开发中熟悉的大多数方法在 React Native 中同样适用），这确实很有帮助。但在使用 React Native 和 Expo 时，这并非调试工具的全部。

React Native 会在你的应用内自动提供一个开发者菜单。默认情况下，通过摇晃设备来访问此菜单——但要小心！我可不想听到有读者因为摇晃得太剧烈，把昂贵的智能手机撞到砖墙上。你可以在 Expo 客户端的应用中更改触发菜单的方式，但默认是摇晃设备。当你摇晃设备时，将会看到如图 4-3 所示的菜单。

![../images/467426_1_En_4_Chapter/467426_1_En_4_Fig3_HTML.jpg](img/467426_1_En_4_Fig3_HTML.jpg)

图 4-3 开发者菜单

这里有几个选项。首先，你可以从 Expo 服务器重新加载应用。我们先跳过“远程调试 JS”选项，直接跳到“禁用实时重新加载”。当你更改代码时，假设你在设备上打开了应用，它会自动重新加载（有时需要一两秒），这个选项允许你禁用此功能（如果禁用了，它会变为“启用实时重新加载”，因此它是一个开关）。与实时重新加载类似但又有所不同的是“启用热重新加载”。热重新加载允许你在新版本的文件自动注入到 JavaScript 包时，保持应用运行。这使你能够在重新加载时保持应用的状态。

下一个选项是“切换检查器”，点击它会进入图 4-4 所示的屏幕（首先你会看到左侧的屏幕，然后当你进行选择时，会看到右侧的屏幕）。

![../images/467426_1_En_4_Chapter/467426_1_En_4_Fig4_HTML.jpg](img/467426_1_En_4_Fig4_HTML.jpg)

图 4-4 检查器工具

选择此选项后，你将能够选择应用中的一个元素，就像我在这里对起始页面上可点击图片所做的操作一样，该元素会被高亮显示。你会在顶部看到关于它的一系列信息，包括它在组件层级中的位置（被选中的元素带有边框）。你可以看到诸如它的盒子模型以及代码所在文件等信息。你还可以选择选项卡（检查、性能、网络和可触摸对象），以查看关于应用的更多信息，包括应用性能统计数据（性能）、设备上 Expo 应用与开发机器上 Expo 服务器之间的请求（网络）以及当前可用的可触摸对象（可触摸对象）。请注意，你也可以点击顶部层级结构中的组件名称，根据需要向上或向下移动层级。

另一个可用的工具是“性能监视器”，用于监控应用的性能。你可以在图 4-5 中看到它。

![../images/467426_1_En_4_Chapter/467426_1_En_4_Fig5_HTML.jpg](img/467426_1_En_4_Fig5_HTML.jpg)

图 4-5 性能监视器工具

此工具显示你应用的帧率、视觉卡顿次数等信息。这是实时更新的，因此你可以在导航应用时对其进行监控，并找出问题点进行进一步调查。

了解这些工具固然很好，但当代码中出现错误时会发生什么？在这种情况下，React Native 有两种方式来报告问题：RedBox 错误页面和 YellowBox 警告。请参见图 4-6 了解 RedBox 错误页面的示例。

![../images/467426_1_En_4_Chapter/467426_1_En_4_Fig6_HTML.jpg](img/467426_1_En_4_Fig6_HTML.jpg)

图 4-6 RedBox 错误页面

在页面顶部，你可以看到触发错误的原因（本例中，我尝试调用了`AsyncStorage` API 的一个不存在的方法），同时也能看到堆栈跟踪信息，帮助你定位问题。在底部，有几个选项：你可以完全忽略该错误（当然，这可能导致应用功能异常或正常），也可以重新加载应用。如果需要将错误信息用于其他地方（比如发到`StackOverflow`上），你还可以复制它。

相比之下，警告通常不至于严重到让应用崩溃，但你仍需要留意。图 4-7 展示了警告的样式。

![../images/467426_1_En_4_Chapter/467426_1_En_4_Fig7_HTML.jpg](img/467426_1_En_4_Fig7_HTML.jpg)

图 4-7 一个`YellowBox`警告

点击某个警告后，会以全屏`YellowBox`形式显示完整信息，同时你还能看到堆栈跟踪。此外，你会看到三个按钮：**最小化**（返回原屏幕，警告显示在底部）、**忽略**该警告（使其消失），以及**全部忽略**（如果存在多个警告，就像本例这样）。请注意，`RedBox`和`YellowBox`界面在发布版本中会被禁用（我将在下一节讨论这一点）。

我想讨论的最后一个与调试相关的话题，是之前讨论开发者菜单时跳过的选项：**远程调试 JS**。这个功能非常酷！如果你点击该选项，并且开发机上已安装 Google Chrome，浏览器中会打开一个新标签页（Expo 会自动完成所有必要的配置）。在此标签页中，你可以打开 Chrome 开发者工具，并用于调试运行在设备上的应用。你可以设置断点、检查变量等，就像在 Chrome 中调试其他 JavaScript 代码一样。这是开发过程中排查问题的优雅方式，能为你提供很大帮助。关于此功能的更多细节，可参见第 8 章。

> **提示：** 作为 React Native 开发者，你还可以使用其他一些调试功能，但我认为此处介绍的这些是主要手段。如果你想了解其他功能，请查阅 React Native 文档：[`https://facebook.github.io/react-native/docs/debugging.html`](https://facebook.github.io/react-native/docs/debugging.html)。

## 打包发布

在第 1 章中，我介绍了如何使用 Expo 开发应用：在开发机上启动 Expo 服务器，然后通过 Expo 客户端测试应用。希望你对第 2 章的 Components 应用和 Restaurant Chooser 应用也做了同样的操作。这在开发阶段非常棒——能如此轻松地在真实设备上运行应用，对于代码调试来说堪称神器。但如果你想向他人展示应用呢？如果仅使用 Expo 服务器，他们需要能访问到你的开发机，这并不太方便，因为你必须一直保持 Expo 服务器运行。

> **注意：** 有趣的是，理论上人们可以访问你的 Expo 服务器，即使他们不在你的局域网内。Expo 使用一个独特的域名 `exp.direct` 进行隧道传输。这样，任何知道应用 URL（启动 Expo 服务器时会在控制台显示）的人都能访问到你，即使你位于防火墙后的虚拟专用网络中。我之所以说“理论上”，是因为如果你需要像第 1 章讨论的那样手动指定打包工具 URL，这种隧道传输将无法工作。此外，其他问题也可能导致你的机器无法访问。如果能用，效果确实很好，但我建议不要完全依赖它，而是在需要与他人共享应用时，直接选择发布。

这还没考虑下一步：将应用发布到 Google Play 商店或 Apple App Store。

要让应用运行在别人的设备上，有两条路径可供选择。首先，你可以通过 Expo 发布应用；或者，你可以为 iOS 和/或 Android 构建原生包，然后自行分发（或提交到商店）。我们先讨论发布。

在此语境下，“发布”是指通过 `expo.io` 网站公开应用，从而供其他人使用。发布过程非常简单，但首先，你需要在 `expo.io` 创建一个账户，并通过输入以下命令登录：

```bash
exp login
```

完成后，你只需在应用目录中运行以下命令即可发布（就像启动应用时一样）：

```
exp publish
```

这会触发一个过程（需要一些时间，请耐心等待），它将获取你的源代码，进行必要的压缩和操作，生成两个版本：一个用于 iOS，一个用于 Android。过程结束时，你会获得一个 URL。之后，无论你的机器上是否运行着 Expo 服务器，都可以在 Expo 客户端应用中使用该 URL 启动你的应用。

但是，此时你的应用并非公开状态，这意味着其他人必须知道这个 URL 才能访问。如果你想向全世界开放，请在浏览器中登录 `expo.io` 上的 Expo 账户，点击 `查看个人资料` 链接。在那里，你会看到已发布的项目列表，以及一些操作选项，包括将项目设为公开。

发布对于让他人查看你的作品很有用，但这要求他们必须安装 Expo 客户端应用。这在开发和测试阶段可能没问题，但显然，你不会希望强迫真实用户必须安装该客户端才能使用你的应用。你几乎肯定希望他们能像独立应用一样，通过 iOS 和 Android 的应用商店获取。得益于 Expo，这一点也极其简单！

首先，你需要确保 `app.json` 中的值适合构建应用，这包括确保 `bundleIdentifier`、`name`、`icon`、`version`、`slug` 和 `sdkVersion` 都有值。其他可用选项是可选的，但如第 3 章所述，这些是必填项。如果你已配置好该文件（就像 Restaurant Chooser 那样），只需根据目标平台执行以下两个命令之一即可：

```
exp build:android
```

或

```
exp build:ios
```

系统会询问一两个问题，具体问题因目标平台而异。对于 Android，系统会询问你是想上传自己的密钥库，还是使用 Expo 提供的密钥库（用于对最终应用包进行数字签名）。除非你明确知道自己在做什么，否则我建议让 Expo 为你处理。别担心，如果后续改变主意，你可以通过执行以下命令清除当前密钥库：

```
exp build:android --clear-credentials
```

如果你愿意，之后也可以上传你自己的文件。

在 iOS 上，系统会询问你类似的问题，涉及证书和发布证书（其作用与 Android 密钥库基本相同），你同样可以选择自行处理或让 Expo 代劳。之后，你的代码将会上传至 Expo 云端基础设施，其中包含构建应用所需的所有工具。你有没有注意到，我始终未提及需要安装任何 iOS 或 Android SDK、不需要 Xcode 或 Android Studio 这样的 IDE，也不需要你针对某个操作系统做额外操作？使用 Expo 为你构建应用时，所有这些都不再必要。这正是 Expo 让开发者工作更轻松的方式之一。

现在，这个构建过程会耗费相当长的时间——根据我的经验，15 分钟并不罕见，但通常只需要 5 分钟左右。无论耗时多久，构建完成后，你都会看到一个对应 iOS IPA 文件或 Android APK 文件的 URL，你可以通过这些 URL 下载文件。或者，如果你在浏览器中登录 Expo 账户，会发现一个 `查看` IPA/APK 构建的链接，你可以从这里下载文件（这样就不用记住那些 URL 了）。

**注意**

对于 Windows 用户，必须安装 Windows Subsystem for Linux (WSL) 才能进行构建。建议从 Windows 商店安装 Ubuntu。此外，在尝试构建之前，你必须至少启动一次 Ubuntu。

现在，下载文件只是第一步。之后，你需要将它们安装到设备上（或者开发机上的模拟器或仿真器——如果你愿意，这完全可行）。对于 Android，这很简单：你可以用平时复制文件的任何方式，将 APK 文件复制到设备或模拟器上。这可能包括将 APK 复制到网络共享，然后从设备上的文件管理器访问该共享，或者通过蓝牙发送，或者使用 ADB（Android 调试桥）命令来安装或推送它。（不过，ADB 是 Android SDK 的一部分，因此你必须安装它才能使用这种方法。）当然，你也可以直接访问相应 URL 并直接下载，或者用传统方式，通过电子邮件将文件发送给自己。无论采用何种方法，一旦 APK 文件到达设备，你都需要确保已开启允许安装来自未知来源的应用的开发者选项。该选项的位置因设备而异，但通常位于设置的安全选项下——当然，谷歌是你的好帮手。找到并设置该选项后，你就可以“运行”该文件了。这将触发标准的 Android 安装流程，很快应用就可以使用了。

**注意**

如果你已设置 Android 模拟器，安装应用会非常简单，只需将 APK 文件拖放到模拟器上即可。如果不行，你始终可以使用 `ADB install` 命令（如果你已经设置了模拟器，那么很可能已经安装了 Android 开发工具和 ADB）。

对于 iOS，情况则稍复杂一些。如果你恰好安装了 Xcode，那就意味着你有一个现成的 iOS 模拟器。为了在 iOS 模拟器上运行，你需要通过在构建命令中添加一个标志来构建应用，如下所示：

```
exp build:ios -t simulator
```

然后执行以下命令：

```
exp build:status
```

事实上，你可以随时运行此命令，次数不限，以查看你提交的任何构建的状态。在此情况下，最重要的是，最终此命令的输出会显示一个可用的 tarball 及其下载链接。下载后，通过执行以下命令解压 `tar.gz` 文件：

```
tar -xvzf your-app.tar.gz
```

然后，启动一个 iOS 模拟器实例，并执行以下命令来运行它：

```
xcrun simctl install booted 
```

接着是

```
xcrun simctl launch booted .
```

另一个选项（你需要研究一下才能在实际设备上运行）是苹果的 TestFlight (`https://developer.apple.com/testflight`)。这在概念上类似于 Expo 客户端，但略有不同（你不必像启动 Expo 客户端那样，先启动它再启动已安装的应用），也更复杂一些（而且成本更高，因为你需要一个苹果开发者账户才能使用）。基本思路是，你下载 Expo 为你构建的 IPA 文件，将其上传到 TestFlight，添加可以访问该应用的团队成员，然后他们就可以使用了。

**注意**

遗憾的是，虽然在 Android 上安装和运行应用非常容易且无需特殊账户，但 iOS 完全是另一回事。如前所述，你需要一个苹果开发者账户（每年 99 美元）；你还需要设置该账户；并且需要在 TestFlight 上进行设置。这个过程可能很繁琐，因此此处不详细说明。除了 TestFlight 链接，如果你打算在 iOS 上运行应用，你还需要访问 `https://developer.apple.com`。

一旦你准备好将应用提交到 iOS 或 Android 应用商店，就需要遵循谷歌和苹果为应用提交制定的流程。这留给读者作为练习，因为它已超出本书的范围。不过，我想指出 Expo 文档中的这一页：`https://docs.expo.io/versions/latest/distribution/app-stores.html`。在这里，你会找到一些有益的信息，这些信息应该能作为你顺利上路的起点。阅读这些信息并准备好之后，你需要如前所述注册一个苹果开发者账户，和/或一个谷歌开发者账户（一次性费用 25 美元），然后你就可以大展拳脚了！

## 总结

呼，这可是一段漫长的旅程，对吧？在本章中，结合第 3 章的内容，你深入探索了“餐厅选择器”应用背后的代码。我希望这个应用既能提供良好的学习体验，*又*具备实用价值。你学习了许多 React Native 的概念，包括应用结构、第三方组件、布局、打包、测试和调试、Expo，当然，在此过程中你还接触到了大量优秀的 React Native 组件和 API。

如果本书仅提供这些内容，你已经有足够的基础来构建自己的应用了。但这并不是全部。还有很多内容等待着你。

在下一章中，我们将构建另一个完整的应用。这个应用将继续利用你目前学到的知识，但我们也会在此基础上进行扩展，我将向你介绍更多 React Native 的内容。所以，先去吃点东西（别忘了喝水，因为保持水分很重要），然后马上回来，我们将一起用 React Native 构建另一个应用。

### 5. React Native 冷知识，第一部分