# Markdown 排版结果

该文件在顶层 `expo` 键下支持许多配置选项，但其中只有少数是必需的：`name`、`slug` 和 `sdkVersion`。`name` 属性就是应用的名称。`sdkVersion` 属性是项目所使用的 Expo 版本，该版本应与 `package.json` 中指定的版本一致（`create-react-native-app` 已为你创建了该文件）。`slug` 属性是应用的标识名称，用于通过 Expo 发布应用。Expo 生成的 URL 格式为 `expo.io/@<你的用户名>/<slug>`，因此 `slug` 属性的值必须适合插入 URL（即不允许包含空格）。

此处显示的其他所有属性都是可选的。`description` 属性只是对应用的描述，如果你发布了多个应用，该属性有助于告诉他人（以及你自己）这些应用是什么。`icon` 属性是 iOS 和 Android 应用启动器中用于代表应用的图标。`splash` 图片是应用加载期间显示的图像。该属性的值是图像文件的名称，而 `resizeMode` 属性则告诉 Expo 如何调整图像大小。如果你未指定此属性，默认值为 `contains`，这会导致启动画面完全包含在物理屏幕内，即在保持比例不变的前提下尽可能多地覆盖屏幕，其余屏幕区域则保持空白。若设置为 `cover`，则启动图片会被调整到足够大以填满整个屏幕，同时允许超出屏幕的部分“溢出”。

`version` 属性供你自行使用，表示应用的版本。`ios` 和 `android` 属性分别指定了 `bundleIdentifier` 和 `package` 名称，当你要求 Expo 构建真实的应用包时（下一章会介绍），这些标识就变得非常重要。此处的值应采用典型的反向域名格式。

`app.json` 中还支持许多其他属性——如果你希望在应用中包含不应嵌入代码的信息，甚至可以创建自定义属性——但此处列出的这些属性是你*必须*拥有以及*最可能*会拥有的属性，它们也是本应用所需的所有属性（你可以在以下地址查看更多可用属性：[`https://docs.expo.io/versions/latest/workflow/configuration`](https://docs.expo.io/versions/latest/workflow/configuration)）。

## 开始编写代码

创建好应用骨架并完成必要的配置后，终于到了编写实际代码的时候了。执行从 `App.js` 文件开始，因此这将是我们的第一站。

### App.js

我们要做的第一件事是导入代码将使用的所有模块，包括来自 React Native 本身的模块、Expo 在此基础上提供的内容，以及我们自己的应用代码。

```javascript
import React from "react";
import { Constants } from "expo";
import { Image, Platform } from "react-native";
import { TabNavigator } from "react-navigation";
import { PeopleScreen } from "./screens/PeopleScreen";
import { DecisionScreen } from "./screens/DecisionScreen";
import { RestaurantsScreen } from "./screens/RestaurantsScreen";
```

你总是需要导入 `React`，因为 React Native 自然是构建在它之上的。`Constants` 模块由 Expo 提供，它能让我们的代码获取到有关设备的附加信息，稍后你就会看到。你之前已经见过 `Image` 组件和 `Platform` 模块，尽管在第 2 章中只是简单提及。该模块与 `Constants` 类似，但由 React Native 本身提供，它同样为我们提供关于代码运行设备的附加信息（以及一些方法，如前一章所示）。最后三个导入的是应用的三个主屏幕。没有它们，应用可就没什么用了，对吧？

导入之后，会进行一些初步的日志输出。

```javascript
console.log("------------------------------------------------------------");
console.log(`RestaurantChooser 正在 ${Platform.OS} 上启动`);
```

这会在控制台中输出关于运行操作系统的一些信息，并表明应用已启动。

之后是一行简单的代码。

```javascript
const platformOS = Platform.OS.toLowerCase();
```

可以说这一行并非必须，但我认为它能让事情变得更简单。稍后，你会看到一些根据应用运行在 iOS 还是 Android 上进行分支判断的代码。我不想担心这些字符串的大小写问题，因此将它们转换为小写可以避免这种麻烦。（这样一来，即使 React Native 或 Expo 决定改变大小写，代码仍然能正常工作。当然，如果它们改变字符串本身，那就是另一回事了。）

接下来的代码要求我讨论一个之前未曾涉及的话题：在应用屏幕之间进行导航。那么，我现在就来介绍这一点。



### React Navigation

在移动应用中，由单一屏幕构成的应用并不常见。那么，作为应用开发者，如何在屏幕之间进行导航呢？实际上，由于屏幕本质上只是一个组件，你可以编写代码隐藏当前屏幕之外的所有屏幕组件，并在用户浏览应用时持续执行此操作。这种方法虽然可行，但需要编写大量代码，尤其是当考虑屏幕间的动画过渡时，要实现完美效果颇具挑战性，特别是在跨平台环境下。

在 React Native 领域乃至更广泛的移动开发领域中，存在一种称为*导航器*的概念，它可以为你处理所有这些细节。简而言之，你只需向导航器告知你的屏幕，然后指定要显示的屏幕，导航器便会处理过渡效果以及隐藏当前屏幕并显示新屏幕所需的所有逻辑。

这个概念并不复杂，尽管其实现细节可能较为繁琐，但从某种意义上说，React Native 的优势在于其丰富的选择。如果你在谷歌搜索"React Native 导航"，你会看到诸如 `React Navigation`、`NavigatorIOS`、`Ex-Navigation`、`Navigator`、`Native Navigation`、`React Native Router Flux`、`ExperimentalNavigation`、`React Router Native` 和 `React Native Navigation` 等选项（可能还有更多）。你该如何选择呢？又如何比较它们并做出决定呢？

首先需要明白的是，所有导航器大致可分为两类：**JavaScript 导航器**，即完全用 JavaScript 编写的导航器；以及**原生导航器**，当然是用平台原生代码编写的。JavaScript 导航器的性能可能稍逊一筹，但如果编写得当，它们在性能上与原生导航器几乎无法区分，而且通常具有更强的可定制性。另一个考量因素是每个选项的流行度，因为在遇到问题时，拥有广泛的支持总是件好事。

对于我们的“餐厅选择器”应用，选择很容易，因为我们可以直接排除原生导航器。这是因为当你使用 Expo 时，无法访问 React Native 生态系统中的许多原生代码部分。（虽然编写本文时情况正在发生变化，但从总体上看这仍然是事实。）一旦排除了这些选项，选择就变得非常简单了，因为有一种基于 JavaScript 的解决方案已经在开发者社区的舆论中胜出，那就是 **React Navigation**。

### React Navigation

React Navigation（[`reactnavigation.org`](https://reactnavigation.org)）是一个独立的库，与 React Native（和 Expo）分离。要将其添加到本项目，你需要执行以下命令：

```
pm install --save react-navigation
```

或者，你需要将其显式添加到 `package.json` 中，然后运行 `npm install`，以便将其安装到项目中。完成后，你的代码就可以使用 React Navigation 提供的任何导航器了。导航器有很多种，其中许多将出现在本项目及下一个项目中，你在这里看到的 `TabNavigator` 就是其中之一。

在 React Navigation 中，导航器就是 React Native 组件。在内置组件中，你会找到 `TabNavigator`（提供选项卡界面，如“餐厅选择器”截图所示）、`StackNavigator`（一种简单的导航器，多个屏幕“堆叠”，一次只显示一个），以及用于控制抽屉（通常在 Android 应用中见到）的抽屉式导航器。

你还可以创建自己的导航器或使用社区创建的其他导航器。所有这些导航器的优点在于，它们使用通用的 API 和通用的配置结构，该结构基于智能但可自定义的默认值，有助于减少需要编写的代码量。说到需要编写的代码，让我们看看“餐厅选择器”是如何使用 React Navigation 的。

```
const tabs = TabNavigator({
  PeopleScreen : { screen : PeopleScreen,
    navigationOptions : { tabBarLabel : "人员",
      tabBarIcon : ( { tintColor } ) => (

      )
    }
  },
  DecisionScreen : { screen : DecisionScreen,
    navigationOptions : { tabBarLabel : "决策",
      tabBarIcon : ( { tintColor } ) => (

      )
    }
  },
  RestaurantsScreen : { screen : RestaurantsScreen,
    navigationOptions : { tabBarLabel : "餐厅",
      tabBarIcon : ( { tintColor } ) => (

      )
    }
  }
})
```

我们首先创建了一个 `TabNavigator` 组件，并向其传递了描述应用三个顶层屏幕的配置对象。每个对象都有一个 `screen` 属性，它是包含该屏幕的顶层组件（碰巧也是该屏幕在 `TabNavigator` 内部使用的名称），以及一个 `navigationOptions` 属性，用于向 `TabNavigator` 描述该屏幕的选项卡，因为每个屏幕自然会由一个选项卡表示。这包括 `tabBarLabel`（即选项卡上显示的文本）和 `tabBarIcon`（该属性被包裹在一个函数中，以便我们可以在图标处于当前状态时更改其颜色，下一节将详细介绍）。每个指定的图标都是通过 `Image` 组件创建的，其来源通过引用相应图片文件的 `require()` 语句指定。请注意，`style` 属性引用了传入函数的 `tintColor`。在查看传递给 `TabNavigator` 构造函数的最后一个对象时，这一点将变得尤为重要。

```
{ initialRouteName : "DecisionScreen",animationEnabled : true, swipeEnabled : true,
  backBehavior : "none", lazy : true,
  tabBarPosition : platformOS === "android" ? "top" : "bottom",
  tabBarOptions : { activeTintColor : "#ff0000",showIcon : true,
    style : { paddingTop : platformOS === "android" ? Constants.statusBarHeight : 0 }
  }
}
```



