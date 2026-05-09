# 排版后的 Markdown 文档

你可以像此处所示，以内联方式为 `FlatList` 提供数据，当然也可以引用现有的数据结构。你需要提供一个 `renderItem` 属性，该属性会以适合你应用的任何方式渲染每个列表项。这里，它只是一个普通的旧 `Text` 组件，但也可以是任何 React Native 组件或组件的层级结构。

`FlatList` 拥有一个相对较长的可用属性列表，而且这个列表还会更长，因为它是 `VirtualizedList` 组件的子类。`VirtualizedList` 是一个你很少直接使用的组件（因此我没有单独列出它），而它本身又是你之前见过的 `ScrollView` 组件的子类。所有这些都意味着，这两个组件可用的所有属性同样也适用于 `FlatList`。

**提示**  
所有 React Native 组件都会继承它们所扩展的组件的属性，这是事实。许多组件会直接从基础组件扩展，这就是为什么所有组件都可以使用诸如 `disabled` 和 `style` 之类的属性。但任何组件可用的属性总数，是其所有父组件属性的总和。因此，有时你需要在文档中稍微挖掘一下才能找到所需内容，因为，例如，`FlatList` 的文档并未列出 `VirtualizedList` 和 `ScrollView`（或 `ScrollView` 扩展自的 `View`）的所有属性，所以你无法在一个地方看到所有内容。这有点不方便，但既然你已经知道了，应该就能应付自如了。

默认情况下，`FlatList` 必须为每个数据项找到一个 `key` 属性。这个键可以是任何你觉得对数据有意义的唯一值。然而，有时你可能希望通过拼接数据的各个部分来生成键，或者可能希望基于某种算法动态生成键。对于这些情况，你可以通过 `keyExtractor` 函数提供一个函数。该函数会为每个数据项调用，其返回值将成为该数据项的键。这是你在许多 React Native 代码中会看到的一种典型模式，尤其是当数据项上没有显式键时，因为 `FlatList` 仍然必须找到一个键，所以你可能会从数据中提取一些元素并将其设为键，以满足 `FlatList` 的要求。举一个具体的例子，假设你有一组这样的数据：

```
[ { firstName : "Steve", lastName : "Rogers"}, { firstName : "Tony", lastName : "Stark" } ]
```

要将其与 `FlatList` 一起使用，数组中的这两个对象都必须有一个 `key` 属性。但目前它们没有，所以你可以显式添加它们，或者通过 `keyExtractor` 提供一个函数。也许这个函数是：

```
(item, index) => `avenger_${item.firstName}_${lastName}`
```

或者，也许只是：

```
(item, index) => recordNumber++
```

假设 `recordNumber` 是该函数可访问的一个变量，且初始值为 0，那么数组中成为 `FlatList` 列表项的每一项都会有一个数字作为其键，每个项的键比前一项大 1。

如果你将 `horizontal` 属性设置为 `true`，列表项会在屏幕上横向排列，而不是默认的垂直堆叠。你还可以通过将 `inverted` 属性设置为 `true` 来反转滚动方向。你可以通过诸如 `onEndReached`（当用户滚动到列表末尾时）或 `onRefresh`（当检索更多数据的调用完成时）等属性来挂钩某些事件。

`FlatList` 是你最可能经常使用的列表组件，但它并不是唯一一个。如果你需要——注意了——*分段（sections）*！那么还有 `SectionList` 组件。

### SectionList

`SectionList`（图 2-7）与 `FlatList` 几乎相同，区别在于你可以使用更有趣的数据结构。以下是 `SectionList` 的代码：

![../images/467426_1_En_2_Chapter/467426_1_En_2_Fig7_HTML.jpg](img/467426_1_En_2_Fig7_HTML.jpg)

**图 2-7**  
*SectionList* 组件（左侧为 iOS 版本，右侧为 Android 版本）

```
<SafeAreaView>
  <SectionList
    renderItem={({item}) => <Text>{item}</Text>}
    renderSectionHeader={({section: {title}}) => (
      <Text style={{backgroundColor: 'gray'}}>{title}</Text>
    )}
    sections={sciFiCharacters}
    keyExtractor={(inItem, inIndex) => inItem + inIndex}
  />
</SafeAreaView>
```

然后是可供其使用的数据。（在这里，你可以看到一个*非内联*数据的示例。该数据只是一个 JavaScript 变量，定义在组件可以访问到的任何位置。在示例项目中，它只是一个模块作用域的变量。）

```
const sciFiCharacters = [
  {
    title: "Babylon 5",
    data: ["John Sheridan", "Michael Garibaldi", "Stephen Franklin", "Jeffrey Sinclair"]
  },
  {
    title: "Star Trek",
    data: ["James Kirk", "Leonard McCoy", "Hikaru Sulu", "Pavel Chekov"]
  },
  {
    title: "Star Wars",
    data: ["Han Solo", "Luke Skywalker", "Leia Organa"]
  },
  {
    title: "Battlestar Galactica",
    data: ["Kara Thrace", "Gaius Baltar", "William Adama", "Laura Roslin"]
  }
];
```

如你所见，数据中的顶层元素是电视剧，它们成为 `SectionList` 中的分段，而每个电视节目下的数据则是角色，成为 `SectionList` 中的常规列表项。请注意，除了你在 `FlatList` 中看到的 `renderItem` 属性外，我们现在还有一个 `renderSectionHeader` 属性，它负责渲染这些顶层数据项。在这里，我只是为它们设置了灰色背景色，使它们与常规数据项明显区分开来。实际上，除了这个额外的 `renderSectionHeader` 属性之外，就属性和方法而言，它与 `FlatList` 组件几乎没有什么不同。

## 其他组件

六大组件组我们已经讲到一半了，这一组是经典的其他组件组。虽然我之前提到基础组件组有点像个“万能筐”，但这一组不同的组件*真的*是“万能筐”（区别在于基础组件更为基础，而从概念上讲，其他组件组中的组件在层次上更高一些）。React Native 文档本身将这些组件称为“其他”，但这似乎甚至比“其他组件”还要泛泛，不过如果你在文档中查找它们，它们就在那里。

### ActivityIndicator

当你的应用有长时间运行的活动时，例如从网络获取数据，通常为了体贴用户，会给出一些活动正在进行的提示。这正是 `ActivityIndicator` 组件（图 2-8）的用途。使用它再简单不过了。

![../images/467426_1_En_2_Chapter/467426_1_En_2_Fig8_HTML.jpg](img/467426_1_En_2_Fig8_HTML.jpg)

**图 2-8**  
*ActivityIndicator* 组件（左侧为 iOS 版本，右侧为 Android 版本）

```
<ActivityIndicator size="large" color="red" />
```

这会显示一个圆形动画“加载中”指示器。该组件支持的所有属性都不是必需的，但你通常会为 `size` 提供一个值，该值可以是支持的 `"small"` 或 `"large"` 之一，其中 `"large"` 是默认值。通常，你还会指定 `color`。如果没有指定，默认颜色是灰色。此外，`animating` 属性（你可以随时更改）决定了 `ActivityIndicator` 是否显示（`true`）或不显示（`false`）。另外，由于 React Native 组件的面向对象特性，`View` 支持的所有属性在这里也可用。

### Modal

有时，当用户正在查看应用中的某个特定屏幕时，你需要在其当前内容“之上”呈现一些信息。实现此目的的理想组件是 `Modal`（图 2-9），它在其他库中有时被称为窗口。它的用法相当简单但非常灵活。



![../images/467426_1_En_2_Chapter/467426_1_En_2_Fig9_HTML.jpg](img/467426_1_En_2_Fig9_HTML.jpg)

**图 2-9**  
`Modal` 组件（左侧为 iOS 版本，右侧为 Android 版本）

```
 { console.log("onRequestClose"); } }
>

I am a modal. Ain't I cool??
 { this.setState({ modalVisible : false }); }}
>
Tap me to hide modal

```

这里，你有一个 `Modal` 组件，通过为 `animationType` 属性设置值（支持的值有 `slide`、`fade` 和 `none`，其中 `none` 为默认值），可以使其以动画形式进入或退出视图。`transparent` 属性在设为 `true` 时，会使背景变为透明。使用此属性时需要格外小心，因为当它设为 `true` 时，如果你的 `Modal` 内容设计不当，你会发现它几乎与背后的内容融为一体，从而失去作用。你可以在这个章节的示例应用中尝试一下，很快就能明白我的意思。

`visible` 属性当然用于决定 `Modal` 是否可见。在这里，它绑定到状态对象的 `modalVisible` 属性，这意味着你可以通过调用 `setState()` 来隐藏和显示 `Modal`。你可以在自定义按钮中看到这一点，它使用了 `TouchableHighlight` 组件（还记得我说过可以这样做吗？看，我没骗你吧）。示例应用中也有一个类似的 `TouchableHighlight` 来显示 `Modal`。

`onRequestClose` 属性似乎在 Android 上是必需的，但在 iOS 上则不是，因此为了避免底部出现警告横幅，我在这里提供了一个版本，用于向控制台记录一条消息。

最后，`presentationStyle` 决定了 `Modal` 的外观。这里，`formSheet` 值告诉 React Native 以覆盖窄宽度视图并居中的方式显示它。这意味着在较大屏幕的设备上，它不会遮蔽整个屏幕，而默认情况（准确地说，是 `fullScreen` 或 `overFullScreen`，具体取决于 `transparent` 的设置，因为只有 `overFullScreen` 允许透明）则是全屏显示。请注意，`presentationStyle` 是仅用于 iOS 的属性，在 Android 上会被忽略。

在 `Modal` 内部，你可以放置任何你想要的合法内容，UI 可以像你需要的那么简单或复杂。这里，内容只是一个 `Text` 组件和前面提到的 `TouchableHighlight` 组件（以及嵌套在其中的另一个 `Text` 组件），所有这些都被包裹在两个 `View` 组件中，用于提供基本布局并确保 `Modal` 内部内容顶部有一些空间。

除了这里看到的属性之外，还有一些你可以使用的回调处理程序。当用户在 Android 设备上点击硬件返回键或在 Apple TV 设备上点击菜单按钮时，会调用 `onRequestClose` 属性。当用户关闭 `Modal` 时，会调用 `onDismiss` 属性。相应地，`onShow` 会在 `Modal` 显示后立即被调用。

### WebView

`WebView` 组件在本机 Web `View` 组件中渲染 HTML 内容。请注意，这包括 CSS、JavaScript 以及你通常可以在 Web 浏览器中显示的任何其他内容（受限于特定平台可能存在的任何限制）。有趣的是，该组件没有必需的属性，因为可以先创建一个空的 `WebView`，然后向其中写入动态内容，这样就不需要一开始就提供属性。然而，典型的用法至少需要 `source` 属性，如下所示：

```
但 `source` 不一定是网络地址。它也可以是应用中包含的静态文件。此外，`source` 属性可以是一个对象而不是字符串，在这种情况下，你不仅可以提供 `uri`，还可以提供请求的 `headers`，以及要使用的 HTTP `method` 和请求的 `body` 内容。所以，如果你想进行 REST 调用并将响应显示在 `WebView` 中，你完全可以这么做！或者，你可以通过对象上的 `html` 属性直接在对象中提供 HTML 内容，这些内容将被渲染到 `WebView` 中。
```

该组件的属性列表相当长，但你可能对其中几个最感兴趣。首先是 `injectJavaScript`，它是一个字符串，会被传入 `WebView` 并立即作为 JavaScript 执行。接下来是 `mediaPlaybackRequiresUserAction`，它决定 HTML5 音频和视频内容是否需要用户点击 `WebView` 中渲染的播放器控件才能开始播放。`onLoadStart` / `onLoad` / `onLoadEnd` / `onError` 属性允许你挂接到 `WebView` 的生命周期（分别对应 `WebView` 开始加载时；加载成功完成时；无论成功与否加载完成时；以及如果发生错误时）。最后，`initialScale` 仅适用于 Android，它告诉 `WebView` 内容缩放的初始百分比。

## iOS 专用组件

前面四组至少有一个共同点：它们中的所有组件都是跨平台的。当然，这也是 React Native 的一大吸引力所在：你编写的内容可以在多个移动平台上运行。然而，在某些情况下，你想要实现的功能确实需要平台特定的支持，而这正是第五组（以及最后的第六组）组件的作用所在。React Native 提供了一些专用于 iOS 的组件，它们封装了 UIKit 类。我敢肯定你能猜到，也有专用于 Android 的组件，但这先卖个关子。我们现在来看看 iOS 专用组件，下一节再介绍 Android 专用组件。

### ActionSheetIOS

`ActionSheetIOS`（图 2-10）组件是你看到的第一个仅提供方法的组件。用 React Native 的术语来说，它只有命令式 UI。这意味着任何时候都没有 `<ActionSheetIOS>` 标签。相反，你需要响应某个操作来请求使用此组件，如下所示：

![../images/467426_1_En_2_Chapter/467426_1_En_2_Fig10_HTML.jpg](img/467426_1_En_2_Fig10_HTML.jpg)

**图 2-10**  
`ActionSheetIOS` 组件

```
 {
ActionSheetIOS.showActionSheetWithOptions(
{ title : "My Favorite Muppet", message : "Pick one, human!",
options: [ "Fozzy", "Gonzo", "Kermit", "Piggie" ]
},
(buttonIndex) => { console.log(buttonIndex); }
);
}}
/>
```

在 `Button` 组件的 `onPress` 处理程序中，调用了 `ActionSheetIOS` 组件的 `showActionSheetWithOptions()` 方法，并向其传递了两个参数：一个配置对象和一个回调函数。配置对象可以包含多个选项。在这个例子中，它包含一个显示在选项上方的 `title` 和一段显示在标题文本下方、字号较小的 `message` 文本。然后，提供了一个要显示的 `options` 数组。回调函数当然可以做任何你喜欢的事情；在这个例子中，我只是将所选选项的索引输出到控制台。

### DatePickerIOS

`DatePickerIOS`（图 2-11）组件在 iOS 设备上渲染一个日期/时间选择器。以下是一个基本用法：

![../images/467426_1_En_2_Chapter/467426_1_En_2_Fig11_HTML.jpg](img/467426_1_En_2_Fig11_HTML.jpg)

**图 2-11**  
`DatePickerIOS` 组件

```
 this.setState({ chosenDate : inDate }) }
/>
```



`date`和`onDateChange`这两个属性是您必须提供的唯一两个属性。`onDateChange`回调非常重要，因为它必须更新状态或`date`属性所引用的任何变量；否则，组件将恢复为最初由`date`属性指定的任何值。

您可以选择指定`minimumDate`和`maximumDate`来限制日期/时间值的范围，还可以指定一个`mode`属性，其值为`date`、`time`或`datetime`（默认为`date`），以确定用户将选择什么信息。

### SegmentedControlIOS

`SegmentedControlIOS`组件（图 2-12）是另一种向用户提供一系列互斥选项以供选择的方式。您可以将其视为 HTML 中常见的单选按钮的变体。要显示此组件，您可以执行如下操作：

![../images/467426_1_En_2_Chapter/467426_1_En_2_Fig12_HTML.jpg](img/467426_1_En_2_Fig12_HTML.jpg)

*图 2-12* *SegmentedControlIOS* *组件*

```
<SegmentedControlIOS
  values={['Option 1', 'Option 2']}
  selectedIndex={this.state.segmentedIndex}
  onChange={(inEvent) => {
    this.setState({
      segmentedIndex: inEvent.nativeEvent.selectedSegmentIndex
    });
  }}
/>
```

只有`options`属性是必需的，尽管如果没有`onChange`属性，这个组件也不会有太大用处，因此您很可能总是会提供它。您可以通过指定`selectedIndex`属性来预先设置一个默认选项。默认情况下，选中的项目会保持可见的选中状态，但如果您只想实现瞬间的视觉变化，让分段更像按钮，您可以指定`momentary`属性并将其设置为`true`。`tintColor`属性允许您指定选中项目、文本和边框的颜色。最后，如果您需要以编程方式更改`selectedIndex`，只需更新绑定到此组件的`state`变量即可。React Native 会检测到更改并为您更新组件（顺便说一句，这就是您在适用情况下以编程方式更改大多数组件属性的方式）。

## 特定于 Android 的组件

最后一组组件是特定于 Android 平台的集合。这些组件封装了几个常用的原生 Android 类，这些类通常是仅在 Android 上可见的。

### DatePickerAndroid

在上一节中，您看到了`DatePickerIOS`组件，它允许用户在 iOS 上输入日期/时间。事实证明，Android 有自己的版本，毫不奇怪，它被命名为`DatePickerAndroid`（图 2-13）。与 iOS 版本不同，Android 上的这个组件仅通过其命令式 UI 激活，这意味着就像之前的`ActionSheetIOS`一样，必须有东西触发它的创建。例如，您可以有一个按钮来执行此操作。

![../images/467426_1_En_2_Chapter/467426_1_En_2_Fig13_HTML.jpg](img/467426_1_En_2_Fig13_HTML.jpg)

*图 2-13* *DatePickerAndroid* *组件*

```
<TouchableOpacity
  onPress={async () => {
    const { action, year, month, day } = await DatePickerAndroid.open({
      date: new Date()
    });
  }}
/>
```

由于获取日期是一个异步操作，`open()`调用返回一个 Promise，因此编写使用它的代码的最佳方式可能是使用`async`/`await`关键字。这样，执行会在`onPress`属性指向的匿名函数中暂停，直到选择了日期（换句话说，直到 Promise 解析）。

此组件的属性很少，在`open()`方法之上只有两个子类型。第一个子类型是`dateSetAction`，用于确定用户何时选择了日期。另一个类型是`dismissedAction`，当对话框被关闭（取消，未选择日期）时发生。使用它们的方式是通过`open()`调用返回的`action`值。您只需在包含`open()`调用的行之后立即添加一些代码，如下所示：

```
if (action === DatePickerAndroid.dateSetAction) {
  console.log(year + " " + month + " " + day);
}
```

由于使用了`async`/`await`，这个`if`语句只会在选择日期后执行，当然，它会记录选定的日期。类似地，如果您想知道用户何时没有选择日期，您可以使用`dismissedAction`，方式相同。

```
if (action === DatePickerAndroid.dismissedAction) {
  console.log("Dismissed");
}
```

这就是这个组件的全部内容。请注意，与`DatePickerIOS`不同，`DatePickerAndroid`只允许您选择日期，不能选择时间。但是，时间对我们来说都很重要，不是吗？正因为如此，下一个组件就是为此而生的。

### TimePickerAndroid

在 Android 上选择时间需要使用`TimePickerAndroid`（图 2-14），在 iOS 端没有直接类似物，因为在 iOS 上，`DatePickerIOS`允许同时输入日期和时间。但这没关系。现在，我只讨论输入时间，它的工作方式与使用`DatePickerAndroid`相同。

![../images/467426_1_En_2_Chapter/467426_1_En_2_Fig14_HTML.jpg](img/467426_1_En_2_Fig14_HTML.jpg)

*图 2-14* *TimePickerAndroid* *组件*

```
<TouchableOpacity
  onPress={async () => {
    const { action, hour, minute } = await TimePickerAndroid.open({
      hour: 16, minute: 30, is24Hour: false
    });
    if (action === TimePickerAndroid.timeSetAction) {
      console.log(hour + ":" + minute);
    }
    if (action === TimePickerAndroid.dismissedAction) {
      console.log("Dismissed");
    }
  }}
/>
```

在这里，我们没有向`open()`方法传递日期，而是给它一个`hour`和`minute`作为初始选择的时间（或者如果您愿意，也可以不传递这些值，在这种情况下，您将获得当前时间）。我们还可以告诉选择器我们是否想使用 AM/PM 选择器，通过将`is24Hour`设置为`false`来获得，或者设置为`true`（默认值）来获得 24 小时选择器。`is24Hour`是可选的，如果未指定，将使用当前语言环境的默认值。我们还可以传递一个`mode`属性。默认值是`clock`，它会显示一个模拟时钟表盘来选择时间。另一个选择是`spinner`，它会在微调模式下显示时间选择器。无论这些设置如何，`hour`和`minute`中的值都会以 24 小时制的值返回，因此下午 4:30 会返回小时为 16，分钟为 30。

### ViewPagerAndroid

本章中我们将要介绍的最后一个组件是`ViewPagerAndroid`组件。它是一个简单的组件，允许用户在多个内容块之间滑动。它的用法如下所示：

```
<ViewPagerAndroid
  style={{flex: 1}}
  initialPage={0}>
  <View style={{backgroundColor: 'red'}}>
    <Text>Page{"\n"}Number{"\n"}1</Text>
  </View>
  <View style={{backgroundColor: 'green'}}>
    <Text>Page{"\n"}Number{"\n"}2</Text>
  </View>
</ViewPagerAndroid>
```

该组件包裹了一定数量的`View`组件，这些组件可以包含您想要的任何内容。显示的是`initialPage`属性指定的其中一个`View`（如果您不包含此属性，则显示子元素数组中的第一个）。然后用户可以左右滑动以访问其他页面。

除了`initialPage`之外，此组件还具有以下属性：

*   `keyboardDismissMode`：决定是否在拖动时关闭键盘（默认为`none`，您也可以指定`on-drag`，在开始拖动时关闭键盘）。
*   `pageMargin`：页面滚动时，页面之间显示的间距（如果有）（不滚动时，页面仍然是边缘到边缘的）。
*   `peekEnabled`：当为`true`（默认为`false`）时，拖动时会显示下一页和上一页的一部分。
*   `scrollEnabled`：当为`true`（默认）时，内容不会滚动。
*   `onPageScroll`：页面切换时执行的回调。
*   `onPageScrollStateChanged`：页面滚动状态改变时执行的回调。状态可以是 idle，表示当前没有交互发生；dragging，表示当前正在发生拖拽交互；或 settling，表示发生了拖拽交互，并且页面打开和关闭动画正在完成。



-   `onPageSelected`：一个回调，在组件完成导航到选定页面后执行。

## API
现在我已经概述了所有组件，让我们来看本章的下一个主题：API。API 当然是你可以在应用程序代码中调用以执行各种功能的函数集合。这些 API 为你提供了访问许多原生设备功能以及许多应用所需的常见功能的途径。每个 API 都有特定的用途，正如你将会看到的。

与组件类似，有些 API 是跨平台的，有些则特定于 iOS 或 Android。API 的名称（如同组件一样）会告诉你它们属于哪种情况：如果名称末尾带有 `IOS`，则表示是 iOS 专用的；如果带有 `Android`，则表示是 Android 专用的；如果两者都不带，则是跨平台的。同样，与组件一样，你导入 API 的方式与导入组件相同，因为归根结底，它们都是 JavaScript 模块。

### `AccessibilityInfo`
`AccessibilityInfo` API 提供了与无障碍功能相关的函数，例如判断设备当前是否连接了活跃的屏幕阅读器。你可以通过调用 `fetch()` 方法来查询屏幕阅读器的当前状态。或者，你可以通过调用 `addEventListener()` 方法并指定一个支持的事件（`change`，当屏幕阅读器状态改变时触发；或 `announcementfinished`，仅限 iOS 设备，当屏幕阅读器完成播报时触发）来请求在状态变化时执行你提供的代码。

还有一个 `removeEventListener()` 方法，通常与对应的 `addEventListener()` 调用配合使用。一个典型的用法是在组件的 `componentDidMount()` 方法中使用 `addEventListener()` 注册一些代码，然后在 `componentWillUnmount()` 中调用 `removeEventListener()`。这确保了不会发生内存泄漏，这在事件监听器中是很容易出现的问题。

举例来说，以下是使用此 API 的方法：

```
class ScreenReaderStatusExample extends React.Component {
state = { isEnabled : false, };
componentDidMount() {
AccessibilityInfo.addEventListener("change", this.toggleState);
AccessibilityInfo.fetch().done((isEnabled) => {
this.setState({ isEnabled : isEnabled, });
});
}
componentWillUnmount() {
AccessibilityInfo.removeEventListener("change", this.toggleState);
}
toggleState = (isEnabled) => {
this.setState({ isEnabled : isEnabled });
};
render() {
return (

The screen reader is{" "}
{ this.state.isEnabled ? "enabled" : "disabled" }.

);
}
}
```

> **提示**
> 这也是一个极好的例子，展示了在 `Text` 组件中空白符是如何被忽略的。看到第一行后面的 `{" "}` 表达式了吗？它是必需的，因为如果没有它，单词 *is* 与 *enabled* 或 *disabled* 之间就不会有空格，因为在 `Text` 组件内部内容的开头和结尾的空白符会被忽略。这是一个值得记住的实用技巧。

### `Alert` 和 `AlertIOS`
`Alert` API 有一个单一的 `alert()` 方法，它会启动一个适用于当前平台的、带有标题和消息的警告对话框。对话框可以有一个或多个按钮，你可以自己指定，也可以允许显示默认的“确定”按钮。

一个简单的示例如下代码段：

```
Alert.alert("Greetings, human!",
"You know just how to push my buttons!",
[ { text : "OK" } ], { cancelable : false }
)
```

这里，警告的标题是第一个参数，可选的消息是第二个参数。虽然是默认行为，但我还是明确将“确定”按钮指定为第三个参数，这样做是完全允许的，尽管有些多余。

尽管这个 API 是跨平台的，但仍有一些特定于平台的细节需要注意。首先，在 iOS 上，你可以指定任意数量的按钮，每个按钮可以定义一种样式（必须为 `default`、`cancel` 或 `destructive` 中的一种）。`destructive` 按钮是红色的，`cancel` 按钮是粗体的。然而，在 Android 上，最多只能指定三个按钮，并且 Android 有中立按钮、否定按钮和肯定按钮的概念。如果只指定了一个按钮，它会被自动视为肯定按钮。如果提供了两个按钮，例如“取消”和“确定”，则一个是否定按钮，一个是肯定按钮。对于三个按钮，每种类型将由一个按钮代表。

同样对于 Android，默认情况下，可以通过点击警告框外部来关闭它。你可以通过为 `alert()` 提供第四个参数（其值是一个包含选项的对象）来提供一个回调处理程序。如果你在该对象上提供了一个 `onDismiss` 属性作为函数，那么当警告以此方式被关闭时，该函数将被执行。或者，你可以完全禁用关闭行为，如示例中所示，通过提供 `cancelable` 属性并设置为 `false`。

虽然在警告中显示静态信息是一种常见的用例，但也有需要用户输入的场景。然而，这并非两个平台都支持的功能。只有 iOS 具备此功能，因此，除了 `Alert` API 之外，还有一个 `AlertIOS` API。此 API 除了有一个像 `Alert` API 那样用于显示静态信息的 `alert()` 方法外，还提供了一个 `prompt()` 方法。`prompt()` 方法传递标题和文本作为前两个参数，与 `alert()` 方法一样，但第三个参数可以是一个回调函数，该函数将接收用户在警告中输入的内容。如果需要，你仍然可以提供自定义按钮，并且如果提示输入的是敏感信息（例如密码），还有一些配置选项可用，这样为了安全起见，输入的内容会被隐藏。

例如，以下是一个用于输入密码的提示警告：

```
AlertIOS.prompt(
"Password", "Please enter your password",
(inPassword) => console.log("Your password is " + inPassword),
"login-password", "???"
);
```

### `Animated`
`Animated` API 是一个相当广泛的 API，旨在使动画流畅、强大、易于构建和维护。这是一个可以专门用一整章来讲的 API。React Native 中的许多组件在后台都使用了这个 API，尽管你完全可以直接使用它。此 API 的基本思想是：定义一个动画的起始点和结束点，并在这两点之间进行一些可配置的变换，这些变换在给定的时间段内运行。换句话说，你定义某事物的起始状态（例如，某些文本的颜色），以及结束状态（例如，如果你想让文本从红色逐渐过渡到绿色）。你告诉 API 这些信息，并让它在一个指定的时间段内将红色文本变换为绿色文本，它会很愉快地为你完成，而你无需弄清楚其中的细节。

由于这个 API 非常广泛，我知道我无法在一个简短的章节中充分展示它，因此我将其留给你自己去进一步探索。话虽如此，我还是会给你一个快速示例，让你对代码的样子有一个基本概念。

```
Animated.timing(this.state.fadeAnim, {
toValue : 1, duration : 1000, easing : Easing.inOut(Easing.ease), delay : 1000
}).start();
```



