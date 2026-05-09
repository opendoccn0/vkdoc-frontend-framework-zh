# 文本排版

现在这些信息不再用于定义单个屏幕，而是用于配置 `TabNavigator` 本身。

首先，`initialRouteName "DecisionScreen"` 是优先展示的屏幕名称（在此上下文中，*路由*一词与*屏幕*同义，在其他导航器中也是如此，无论是 React Navigation 的导航器还是其他导航器）。

`animationEnabled : true` 设置决定了 `TabNavigator` 在切换屏幕时是否使用动画效果，或者屏幕是否只是简单地“弹出”显示。

`swipeEnabled : true` 选项允许或禁止用户通过左右滑动在屏幕间导航（如果禁止，用户必须直接点击图标，即使启用了滑动，点击功能仍然有效）。

`backBehavior : "none"` 选项决定了当按下 Android 设备的硬件返回按钮时会发生什么。设置为 `none` 表示返回按钮不会起任何作用。这正是我在这个应用中想要的；否则，当用户在屏幕间导航时，会创建一个堆栈，用户按下返回按钮时，即使导航逻辑上不合理，他们也会在该堆栈中回溯。

`lazy : true` 属性告诉 `TabNavigator` 在每个屏幕变为可见之前不要构建它，这有助于提升性能。

`tabBarPosition` 属性告诉 `TabNavigator` 将标签栏放在顶部还是底部。这里，我使用了之前定义的 `platformOS` 变量，以确保标签栏放在符合平台习惯的位置：Android 上位于顶部，iOS 上位于底部。

最后，`tabBarOptions` 属性是一个定义标签外观的对象。其中的 `activeTintColor : "#ff0000"` 决定了图标在当前选中时将被渲染的颜色，这里设置为红色（这个值会被传入之前用来包裹 `Image` 组件的那个函数中，现在你知道为什么那样做了吧）。`showIcon : true` 属性必须设置为 `true`，图标才会显示；否则仅显示文本。`style` 属性在 Android 上为顶部添加了一些内边距，以防止标签与系统状态栏重叠（iOS 不需要这样的内边距，因此三元表达式中为零）。

以上就是使 `TabNavigator` 正常工作所需的所有配置，当然还有更多可用的选项，多到无法在此一一列举，但这已经让你对 `TabNavigator` 的功能有了一个良好的基础认识。

在 `TabNavigator` 配置代码之后，这个源文件中还有最后一行至关重要的代码：

```
export default tabs;
```

如果没有这行代码，React Native 在应用启动时就不会知道要创建什么组件，最终你会得到一个空白屏幕。我听说这对用户体验不太好，所以我们应该通过 `tabs` 变量导出我们创建的 `TabNavigator`。

## 自定义组件时间！

回顾本章前面展示的 Restaurant Chooser 截图，你会发现这些按钮看起来与第 2 章组件项目中的按钮略有不同。在那个项目中，按钮是 React Native 提供的 `Button` 组件，在渲染时会呈现为平台特定的按钮。也许可以通过简单的样式设置让那些按钮看起来像 Restaurant Chooser 中的样子，但有一种更简单且在很多方面更好的方法，那就是创建一个自定义组件，可以在任何需要的地方重复使用。

### CustomButton.js

这个自定义按钮位于组件目录下的 `CustomButton.js` 文件中。通过这样做，我们可以在任何需要这些特殊按钮的地方使用 `<CustomButton>` 标签。

```
import React, { Component } from "react";
import PropTypes from "prop-types";
import { TouchableOpacity, Text } from "react-native";
```

首先，像往常一样，我们必须导入 `React`，同时也要导入 `Component`，因为我们将继承它来创建新组件。我们需要 `PropTypes` 模块，以便让我们的 `CustomButton` 能够拥有自定义属性。最后，为了构建按钮，我们将使用另外两个 React Native 组件：`TouchableOpacity` 和 `Text`。你之前见过 `Text`，它只是用来在屏幕上显示文本，但 `TouchableOpacity` 是新的。简而言之，它允许我们创建一个响应触摸事件的屏幕区域，并在触摸发生时通过逐渐改变透明度来提供视觉反馈。这听起来像是按钮应该具备的功能，对吧？

```
class CustomButton extends Component {
render() {
const { text, onPress, buttonStyle, textStyle, width, disabled } = this.props;
```

这个解构赋值用于获取该组件可能拥有的几个属性的值（这些属性并非通过继承 `Component` 获得的），并将它们放入一些变量中，以便在后续代码中使用。

关键在于：你可以向创建的组件附加任意属性而不会产生不良影响，组件内部的代码可以通过 `this.props` 访问它们。然而，这容易出错，因为组件的使用者不会知道某个属性期望什么类型。这时就需要用到 `propTypes`。下面是在 `render()` 方法之后的一段代码：

```
CustomButton.propTypes = {
text : PropTypes.string.isRequired, onPress : PropTypes.func.isRequired,
buttonStyle : PropTypes.object, textStyle : PropTypes.object,
width : PropTypes.string, disabled : PropTypes.string
};
```

你将 `propTypes` 属性附加到自定义组件上，并在其中定义组件支持的每个额外属性，同时为每个属性指定一个用于验证属性的函数。这里，我使用了 `PropTypes` 模块提供的一些现有验证器。该模块提供了相当多的验证器，例如 `string`、`array`、`bool` 和 `number` 等。此外，一些变体还包含 `isRequired`，例如你看到的 `string.isRequired`，它告诉 React Native `text` 属性必须存在且必须是字符串。如果任何属性验证失败，我们会得到一个非常有用的错误提示，从而更容易发现问题。这同时也作为一种自我文档化的形式，因为自定义组件 API 所代表的属性无需猜测；得益于 `propTypes`，它们被明确定义。

现在，是时候定义组件了。

```
return (
 <TouchableOpacity
   onPress={ () => { if (disabled == null || disabled === "false") { onPress() } } }
   style={[ buttonStyle, { width: width } ]}
   disabled={disabled}
 >
   <Text style={textStyle}>{text}</Text>
 </TouchableOpacity>
);
}
}
```



