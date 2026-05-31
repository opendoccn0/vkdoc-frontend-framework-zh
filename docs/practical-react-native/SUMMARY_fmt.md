# React Native 实战指南

## 目录

+   [React Native 实战指南](README.md)
+   [引言](practical-react-native_00.md)
+   [第 1 章：React Native：轻松入门](practical-react-native_01.md)
+   [关于状态与样式的讨论](practical-react-native_02.md)
+   [2. 认识 React Native](practical-react-native_03.md)
+   [排版后的 Markdown 文档](practical-react-native_04.md)
+   [动画与状态管理](practical-react-native_05.md)
+   [餐厅选择器，第一部分](practical-react-native_06.md)
+   [Markdown 排版结果](practical-react-native_07.md)
+   [文本排版](practical-react-native_08.md)
+   [这与我们创建组件时的基本思路相同：创建一个继承自某个组件（此处为 `Component` 类）的类，并构建一个 `render()` 方法。我们的 `CustomButton` 只是将一个 `y` 组件包裹在另一个 `y` 组件中。如你所见，我们对 `TouchableOpacity` 应用了一些样式，为其添加了内边距、固定高度和圆角。此外，按钮也具有固定宽度——至少我们的 `CustomButton` 实例是这样的——但你会注意到，`width` 样式属性的值取自变量 `width`。最后一个样式属性是 `backgroundColor`，这里我们使用了一些逻辑来判断按钮是应显示为灰色（当 `disabled` 为 `true` 时）还是蓝色（当 `active` 或 `disabled` 为 `false` 或未提供时）。类似的逻辑也应用于接下来的 `onPress` 属性，从而只有活动按钮才能响应触摸事件。](practical-react-native_09.md)
+   [4. 餐厅选择器，第二部分](practical-react-native_10.md)
+   [文本排版](practical-react-native_11.md)
+   [我希望，在读完前四章并构建了一个真实应用之后，你已经开始感受到 React Native 的强大之处。毫无疑问，仅凭一台移动设备，你就能用它做很多事情。](practical-react-native_12.md)
+   [接下来，我们必须进行两项“傻瓜检查”。首先，如果游戏未在进行中，则通过发出`adminMessage`消息，向客户端发送一条合适的消息。同样，如果没有更多问题可问，也会通知管理员。预计管理员会在第一种情况下发出`adminNewGame`消息，在第二种情况下发出`adminEndGame`消息，但这完全取决于管理员。](practical-react-native_13.md)
+   [6. React Native 问答游戏，第二部分](practical-react-native_14.md)
+   [排版后的文本](practical-react-native_15.md)
+   [文档排版](practical-react-native_16.md)
+   [写书并非我的主业](practical-react-native_17.md)
+   [排版后的文本](practical-react-native_18.md)
+   [索引](practical-react-native_19.md)

## 文本内容

这与我们创建组件时的基本思路相同：创建一个继承自某个组件（此处为 `Component` 类）的类，并构建一个 `render()` 方法。我们的 `CustomButton` 只是将一个 `y` 组件包裹在另一个 `y` 组件中。如你所见，我们对 `TouchableOpacity` 应用了一些样式，为其添加了内边距、固定高度和圆角。此外，按钮也具有固定宽度——至少我们的 `CustomButton` 实例是这样的——但你会注意到，`width` 样式属性的值取自变量 `width`。最后一个样式属性是 `backgroundColor`，这里我们使用了一些逻辑来判断按钮是应显示为灰色（当 `disabled` 为 `true` 时）还是蓝色（当 `active` 或 `disabled` 为 `false` 或未提供时）。类似的逻辑也应用于接下来的 `onPress` 属性，从而只有活动按钮才能响应触摸事件。

我希望，在读完前四章并构建了一个真实应用之后，你已经开始感受到 React Native 的强大之处。毫无疑问，仅凭一台移动设备，你就能用它做很多事情。

接下来，我们必须进行两项“傻瓜检查”。首先，如果游戏未在进行中，则通过发出 `adminMessage` 消息，向客户端发送一条合适的消息。同样，如果没有更多问题可问，也会通知管理员。预计管理员会在第一种情况下发出 `adminNewGame` 消息，在第二种情况下发出 `adminEndGame` 消息，但这完全取决于管理员。

```javascript
if (condVar > someVal) {console.log("xxx")}
```