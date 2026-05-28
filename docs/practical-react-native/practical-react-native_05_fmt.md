# 动画与状态管理

是的，就是这样！`timing()`方法是`Animated` API 中最常用的方法之一，因为它允许你在给定的时间段内改变某个变量的值，可以选择使用定义的`easing`曲线，指示值随时间如何变化——无论是通过简单的线性变化，还是从慢速开始、加速、然后在末尾减速。第一个参数是要随时间变化的值，第二个参数是一个配置对象。该对象中的大多数属性都是可选的，但这里我定义了表示动画结束的最终值`toValue`（实际上，这个属性是必需的）。我还指定了动画的`duration`（这里是一秒，即 1000 毫秒），以及使用`Easing` API 中预定义曲线之一的`easing`曲线（该 API 仅包含一些静态成员的集合，这些成员是您可能使用的各种缓动函数）。请注意，这里显示的缓动函数实际上是默认值，因此指定它并不是必需的。还有`delay`，它可选地告诉`Animated` API 在启动动画之前等待多长时间。

## 注意

尽管`Animated` API 非常强大，但重要的是要知道，它只能用于允许动画的组件，即编写本文时的`View`、`Text`、`Image`和`ScrollView`。您还可以使用`Animated.createAnimatedComponent()`方法创建自己的动画组件。您一定需要查阅此 API 的文档以获取更多信息，特别是考虑到随着时间的推移，可动画化的内容很可能会扩展。

### `AppState`

`AppState` API 可用于确定您的应用是在前台还是后台，并可选择在该状态发生变化时通知您的代码。此信息最常用于确定您的应用应如何响应推送通知。

应用可以处于以下三种状态之一：

- `Active`（活跃）：应用正在前台运行。
- `Background`（后台）：应用在后台运行（这意味着用户正在使用另一个应用、在主屏幕上，或者对于 Android 而言，在另一个活动中，即使该活动是从同一个应用启动的）。
- `Inactive`（非活跃）：应用正在前两种状态之间过渡，或者经过长时间的不活动（正如您可能想象的，这以及另外两种状态在某种程度上是平台相关的，但 React Native 试图将它们标准化，因此出于大多数意图和目的，您可以跨平台以相同的方式对待它们）。

要使用此 API，您可以读取`AppState.currentState`属性，或者使用您在查看`AccessibilityInfo`时看到的相同`addEventListener()`和`removeEventListener()`逻辑，以便在应用状态发生任何变化时执行您指定的代码。

### `BackHandler`

`BackHandler` API 仅适用于 Android，并且非常简单。它只提供`addEventListener()`和`removeEventListener()`方法（还有一个`exitApp()`方法，猜测它会强制退出应用，但仅仅是猜测，因为我找不到它的文档）。您调用`addEventListener()`，为`hardwareBackPress`事件请求一个回调，并实现按下返回按钮时的任何适当逻辑（如果有的话）。需要注意的是，一个事件可以有多个订阅，并且处理程序按相反顺序调用，即最后注册的处理程序首先被调用。除非某个处理程序返回`true`（在这种情况下序列结束），否则它们将继续按相反顺序调用。

### `Clipboard`

`Clipboard` API 是一个直接的 API，它使用`getString()`和`setString()`方法让您访问设备的剪贴板。因此，要将字符串保存到剪贴板，请执行以下操作：

```
Clipboard.setString("My string");
```

要从剪贴板检索字符串，请使用：

```
let s = await Clipboard.getString();
```

因为`getString()`返回一个 promise，使用`await`是处理它的好方法。请记住，要使`await`工作，包含此代码的函数必须加上`async`前缀（或者您也可以以其他方式处理 promise，这取决于您的选择）。请注意，仅使用此 API 无法将除字符串以外的任何内容存储到剪贴板，至少不向您的项目引入一些额外的本地代码是无法做到的。但是，如果您可以将对象序列化为字符串，则可以将其存储在剪贴板上，因此，例如，将图像进行 Base64 编码并保存到剪贴板是可行的。

### `Dimensions`

`Dimensions` API 是一个简单的 API，提供获取设备屏幕尺寸的方法。调用其`get()`方法，并向其传递您需要尺寸的内容（目前`window`是唯一有文档记录的值），将返回一个包含各种属性的对象，如下所示：

```
{ "fontScale": 0.8999999761581421, "scale": 3.5,
"width": 411.42857142857144, "height": 731.4285714285714 }
```

`width`和`height`属性可能是您最感兴趣的，但我有什么资格评判呢？此外，此 API 提供了一对`addEventListener()`和`removeEventListener()`方法，以及一个事件类型`change`，该事件会在尺寸发生任何变化时触发。屏幕尺寸可以变化可能看起来很奇怪，但有一个关键实例会导致变化：屏幕旋转时。宽度和高度当然会互换，您很可能希望拥有当从横屏切换到竖屏或反之亦然时改变布局的代码，而此 API 提供了一种实现方式。

### 地理定位

`Geolocation` API 有点特别，因为它是你遇到的第一个无需显式导入的组件或 API。这是因为该 API 是一个浏览器 polyfill，它扩展了 `Geolocation` 网络规范，因此可以自动在全局对象 `navigator.geolocation` 上使用。我之前没有提及全局作用域，主要是因为你在代码中通常不会直接使用它，但在某些情况下你会用到，而这个 API 就是其中之一。全局作用域中有很多内容，你可以通过在代码中添加一行 `console.log(global);` 来查看控制台输出了什么。`global` 变量是一个代表全局作用域的特殊变量，这意味着你可以使用 `global.navigator.geolocation`，它同样有效。但 React Native 在幕后做了一些魔法，使你不必像那样引用 `global` 的属性。你可以直接访问像 `navigator` 这样的东西。

抛开全局作用域不谈，这个 API 很简单。有一个可选的方法 `setRNConfiguration()`，允许你为位置请求设置配置（目前只有一个仅适用于 iOS 的选项 `skipPermissionRequests`，当设置为 `true` 时，会强制用户确认位置请求）。然后是你最可能感兴趣的方法：`getCurrentPosition()`。该方法接受一个成功获取位置时调用的函数、一个出错时调用的函数以及一些选项。选项包括 `timeout`（设置等待位置的时限）、`maximumAge`（决定缓存位置的有效期）以及 `enableHighAccuracy`（在 Android 上启用比通常更高精度的定位）。

或者，你也可以使用 `watchLocation()` 方法，在位置发生变化时调用你提供的函数。该方法与 `getCurrentPosition()` 拥有相同的成功处理函数、错误处理函数和选项参数列表，但它还有几个额外的选项。这些选项是 `distanceFilter` 和 `useSignificantChanges`，坦率地说，我在任何地方都找不到关于它们的文档，所以我不能确切地说它们有什么用。但我认为它们的名字已经提供了合理的猜测，这我就留给你了。还有一个对应的 `clearWatch()` 方法，用于停止监听位置变化，以及一个 `stopObserving()` 方法，它似乎与 `clearWatch()` 功能类似，但不同的是它会自动移除所有添加的监听器并让 API 本身停止监听位置变化，无论你的代码是否在监听（作为一种省电措施）。

例如，`Geolocation` API 可以这样使用：

```
navigator.geolocation.getCurrentPosition(
  (position) => { console.log("getCurrentPosition()", position); },
  (error) => { console.log("getCurrentPosition() error", error); },
  { enableHighAccuracy: true, timeout: 20000, maximumAge: 1000 }
);
```

其输出结果如下：

```
getCurrentPosition() Object {
  "coords": Object {
    "accuracy": 65,
    "altitude": 41.38749748738746,
    "altitudeAccuracy": 10,
    "heading": -1,
    "latitude": 32.38729736476293,
    "longitude": -22.192837464023,
    "speed": -1,
  },
  "timestamp": 1527607301269.7148,
}
```

## 交互管理器

`InteractionManager` API 允许你调度长时间运行的任务，使其仅在用户触摸交互和/或动画完成后执行，从而保持一切流畅运行。它只包含少量方法。

- `runAfterInteractions`：在所有交互完成后调度一个函数执行
- `createInteractionHandle`：通知管理器一个交互已开始
- `clearInteractionHandle`：通知管理器一个交互已结束
- `setDeadline`：指定一个超时值，当 `eventLoopRunningTime` 达到该值时调度任务；否则，所有任务将在同一个 `setImmediate` 批次中执行（这是默认行为）

如果这看起来有点复杂，也许一个例子能帮助理清思路：

```
InteractionManager.runAfterInteractions(() => {
  // 在这里执行一些长时间运行的任务
});

const handle = InteractionManager.createInteractionHandle();
// 现在运行你需要的任何动画
InteractionManager.clearInteractionHandle(handle);
// 所有通过 runAfterInteractions() 排入队列的任务现在都将被执行
```

## 键盘

`Keyboard` API 允许你的代码监听感兴趣的原生键盘事件并以某种特定于应用的方式做出响应，同时还提供了一些对键盘的控制，例如关闭键盘。

首先，有一个 `addListener()` 方法，允许你监听以下任何事件，我认为这些事件名称已经很好地说明了它们的含义：

> 注意：我无法确定 `keyboardWillChangeFrame` 和 `keyboardDidChangeFrame` 究竟是做什么的，但它们似乎是 iOS 特有的。React Native 文档写得不错，但本章证明了确实存在一些缺口，而这就是其中之一。

- `keyboardWillShow`
- `keyboardDidShow`
- `keyboardWillHide`
- `keyboardDidHide`
- `keyboardWillChangeFrame`
- `keyboardDidChangeFrame`

当然，还有一个对应的 `removeListener()`，与之前多次出现的模式一致。不过，这次还有一个 `removeAllListeners()` 方法，如果你喜欢简洁的话。最后，`dismiss()` 方法的作用正如其名：关闭键盘。

这是一个简单的 API，但话说回来，我们谈论的是一个键盘，并不是人类智慧的巅峰，所以我猜它也不需要太复杂。

## 布局动画

`LayoutAnimation` API 允许你告诉 React Native，在下一次布局发生时，当视图移动时自动将其动画化到新位置。一个常见的用例是在调用 `setState()` 之前调用此 API，这样如果状态变化导致任何视图移动，它们就可以在移动过程中实现动画效果。

虽然这个 API 中有三个方法，但其中两个（`create()` 和 `checkConfig()`）是可选的辅助方法（恰好文档不太完善）。唯一必不可少的方法是 `configureNext()`。它接受两个参数：一个配置对象（可以使用 `create()` 方法创建，但并非必须）以及一个可选的动画结束时调用的函数（仅支持 iOS）。配置对象包含三个属性。第一个是 `duration`，指定动画持续时间的毫秒数。第二个是 `create`，是一个 `Anim` 类型，定义了用于进入视野的视图的动画。最后是 `update`，同样是一个 `Anim` 类型，但描述了用于已经可见但已更新的视图的动画。

## 网络信息

`NetInfo` API 提供了一些方法和一个属性，允许你确定设备的连接状态。使用此 API 的第一种方法是通过其 `getConnectionInfo()` 方法。

```
NetInfo.getConnectionInfo().then((inConnectionInfo) => {
  console.log("getConnectionInfo()", inConnectionInfo);
});
```

此方法返回一个 Promise，该 Promise 解析为一个包含 `type` 和 `effectiveType` 两个属性的对象。`type` 属性的类型为 `NetInfo.ConnectionType`，这是一个枚举类型，包含值 `none`、`wifi`、`cellular` 和 `unknown`，以及三个仅限 Android 的类型：`bluetooth`、`ethernet` 或 `wimax`。`effectiveType` 的类型为 `NetInfo.EffectiveConnectionType`，也是一个枚举类型，当连接类型为蜂窝网络时，它会进一步定义连接类型，包含值 `2g`、`3g`、`4g` 和 `unknown`。

你还可以通过使用 `addEventListener()` 方法（当然，还有对应的 `removeEventListener()` 方法）来监听网络状态，以监听 `connectionChange` 事件，该事件在网络状态发生变化时触发。

此外，还有一个 `isConnected` 属性，它可以异步地获取一个布尔值，以确定当前互联网连接是否可用。要使用它，你可以编写以下代码：

```
NetInfo.isConnected.fetch().then(isConnected => {
  console.log(`We are currently ${isConnected ? "Online" : "Offline"}`);
});
```

最后，此方法（仅限 Android）提供了一个 `isConnectionExpensive()` 方法，用于告知你连接是否按流量计费。示例用法与使用 `isConnected()` 类似：

```
NetInfo.isConnectionExpensive()
  .then(isConnectionExpensive => {
    console.log(`Connection is ${(isConnectionExpensive ? "Metered" : "Not Metered")}`);
  })
  .catch(error => { console.log("isConnectionExpensive() not supported on iOS"); });
```

当然，为了保持代码的跨平台性，此处应使用错误处理器，以避免在 iOS 设备上出现问题，这也是此代码与 `isConnected()` 代码略有不同的原因。

**注意**

除了 `isConnectionExpensive()` 之外，Android 比 iOS 提供了更多关于网络连接的信息，包括设备是否通过蓝牙连接、是否通过以太网连接，或者是否通过 WiMAX 连接。你务必要查阅此 API 的文档，以确保你编写的代码是跨平台的，或者能在 iOS 与 Android 中正常工作。

## PixelRatio

`PixelRatio` API 让你能够获取关于设备像素密度的信息。这很有用，因为现代应用期望在高密度显示屏的设备上使用更高分辨率的图片，因此在代码中能够判断这一点至关重要。

此 API 提供的方法如下：

- `get()`: 返回设备的像素密度，部分示例值包括 1（160 dpi 的 mdpi Android 设备）、1.5（240 dpi 的 hdpi Android 设备）、2（iPhone 4/4S/5/5c/5s/6）、3（iPhone 6 Plus）等等。
- `getFontScale()`: 返回字体大小的缩放因子，即用于计算绝对字体大小的比率（如果未明确设置字体缩放，则为设备像素比）。此方法仅适用于 Android。（它反映了用户的偏好设置 设置 ➤ 显示 ➤ 字体大小，而在 iOS 上，它将始终返回默认的像素比。）
- `getPixelSizeForLayoutSize()`: 将布局大小（dp）转换为像素大小（px）（保证返回一个整数）。
- `roundToNearestPixel()`: 将布局大小（dp）四舍五入到最接近的、与整数像素数对应的布局大小。

从此处显示的值类型你可能可以猜到，你绝对必须参考文档来确定在特定设备上实际能获取到哪些值，以及如何处理它们。事实上，这次我将直接引用 React Native 文档中的内容，因为我认为我无法解释得更好。

## 获取正确尺寸的图片

如果你使用的是高像素密度设备，你应该获取更高分辨率的图片。一个好的经验法则是，将你显示的图片尺寸乘以像素比。

```javascript
var image = getImage({
width: PixelRatio.getPixelSizeForLayoutSize(200),
height: PixelRatio.getPixelSizeForLayoutSize(100),
});
<Image source={image} style={{width: 200, height: 100}} />
```

## 像素网格对齐

在 iOS 中，你可以为元素指定任意精度的位置和尺寸，例如 29.674825。但是，物理显示器最终只有固定数量的像素，例如 iPhone 4 的 640×960 或 iPhone 6 的 750×1334。iOS 试图尽可能忠实地呈现用户的值，通过将一个原始像素扩散成多个像素来迷惑人眼。这种技术的缺点是会使生成的元素看起来模糊。

在实践中，我们发现开发者并不想要这个特性，他们不得不通过手动四舍五入来绕开它，以避免出现模糊的元素。在 React Native 中，我们自动对所有像素进行四舍五入。

我们在进行四舍五入时必须小心。你永远不应该同时处理四舍五入的数值和未四舍五入的数值，因为你会累积舍入误差。哪怕只有一个舍入误差也极其致命，因为一个像素宽的边框可能会消失，或者变成两倍宽。

在 React Native 中，JavaScript 和布局引擎内部的所有内容都使用任意精度的数字。只有在主线程上设置原生元素的位置和尺寸时，我们才会进行四舍五入。此外，四舍五入是相对于根节点而非父节点进行的，这同样是为了避免累积舍入误差。

### `Platform`

`Platform` API 是你将在某些需要根据代码运行平台进行分支处理的地方频繁使用到的。这个 API 很简单，主要提供三个功能。

首先，是一个名为 `OS` 的静态成员，它告诉你平台的名称（一个字符串，值为 `ios` 或 `android`）。还有一个 `Version` 属性，提供关于平台版本的信息（对于 Android，它是 API 级别；对于 iOS，它是一个格式为主版本号.次版本号的字符串，例如 10.3）。当然，你可以根据需要使用这些值编写任何类型的分支逻辑。例如，你可能需要根据平台调整样式的高度。

```javascript
const styles = StyleSheet.create({
height : Platform.OS === "ios" ? 250 : 125,
});
```

或者，你可能需要使用仅适用于特定 Android 版本的 API：

```javascript
if (Platform.Version === 25) {
// 在此处进行版本相关的调用
}
```

此 API 提供的另一个功能是 `select()` 方法。这在样式定义中经常使用，例如前面的示例，但略有不同。

```javascript
const styles = StyleSheet.create({
container : {
flex : 1,
...Platform.select({
ios : { backgroundColor : "#ff0000" },
android: { backgroundColor : "#00ff00" }
})
}
});
```

其结果将是一个 `StyleSheet`（我们接下来要看的 API），它在 iOS 上 flex 为 1 且背景为红色，在 Android 上则为绿色。使用哪种分支方法实际上取决于个人偏好。

最后一种使用此 API 的方式是选择平台相关的组件。

```javascript
const Component = Platform.select({
ios: () => require("ComponentIOS"),
android: () => require("ComponentAndroid"),
})();
```

通过这种方式，你可以根据应用运行的平台来改变布局和组件层次结构。我相信你能猜到，在后续章节中你会看到更多关于此 API 的实际应用，因为它对于构建一个能在多个平台上正常工作的应用至关重要。

### 样式表

你已经通过 `StyleSheet.create()` 方法见识了 `StyleSheet` API 的实际应用，因此你已经知道它接收一个 JavaScript 对象并返回一个新的 `StyleSheet` 对象。

我们为什么要这样做呢？原因有几个。

首先，就像 Web 上的 CSS 一样，通过避免将所有样式内联在 `render()` 方法中，你可以使代码更易于理解。这种做法还提供了更为普遍接受的关注点分离和组织方式。此外，通过为样式命名，你有助于为 `render()` 方法中的底层组件增添意义。

其次，当你内联样式时，系统会在后台自动创建一个新的 `StyleSheet` 对象，这意味着每当调用 `render()` 方法时（也就是每当布局发生变化时），这些操作会频繁发生！这对性能不利。最后，当以这种方式定义样式时，它们只会通过渲染桥传输一次，并在后续使用时通过 ID 进行缓存。（话虽如此，根据编写本文时的文档，这似乎是一个尚未完全实现的功能。）

除了 `create()` 之外，还有一个 `flatten()` 方法，它接收一个样式数组并返回一个包含所有样式的单一对象。例如：

```javascript
const stylesAPITest = StyleSheet.create({
  style1 : { flex : 1, fontSize : 12, color : "red" },
  style2 : { color : "blue" },
});
const stylesAPITestNew =
  StyleSheet.flatten([stylesAPITest.style1, stylesAPITest.style2]);
console.log("stylesAPITestNew", stylesAPITestNew);
```

这将显示：

```
stylesAPITestNew Object {
  "flex": 1,
  "fontSize": 12,
  "color": "blue"
}
```

请注意颜色属性如何取值为数组中最后一项的值。

### `ToastAndroid`

顾名思义，此 API 仅适用于 Android，并提供对该平台提供的 toast 消息功能的访问。这些是简短的弹出消息，通常用于提醒用户某些操作已完成。使用以下 API 显示它们非常简单：

```javascript
{
  ToastAndroid.show("我是一个短消息", ToastAndroid.SHORT);
  ToastAndroid.showWithGravity(
    "我是一个带重力设置、居中的消息",
    ToastAndroid.SHORT, ToastAndroid.CENTER
  );
  ToastAndroid.showWithGravityAndOffset(
    "我是一个带重力设置、从底部偏移的消息",
    ToastAndroid.LONG, ToastAndroid.TOP,
    -75, Dimensions.get("window").height / 2
  );
}
```

这里显示了三则不同的 toast 消息。API 会自动将它们加入队列，因此第二条消息会在第一条消息消失后（无论是自动在一段时间后消失，还是用户点击后消失）才会显示，同样，第三条消息会在第二条消息消失后才会显示。

你可以看到有三种不同的方法可用。第一种是你最可能经常使用的 `show()`。它仅在屏幕底部附近显示指定消息（这是 toast 消息最常出现的位置），并持续指定的毫秒数（你可以使用 `ToastAndroid` 定义的常量 `SHORT` 或 `LONG`，也可以自己指定一个值）。

还有 `showWithGravity()`，它允许你确定布局重力——这是一种复杂的说法，实际上是指消息将出现的位置（有两个常量 `CENTER` 和 `BOTTOM`，含义自明。注意，`TOP` 也能工作，尽管文档中未提及）。

最后是 `showWithGravityAndOffset()`，其功能与 `showWithGravity()` 相同，但额外允许你指定 X 和 Y 轴的偏移值。在此示例中，我让第三条消息出现在顶部附近，然后将其向左移动 75 像素，并向下移动窗口高度的一半（这是使用之前讨论过的 `Dimensions` API 确定的）。

### 振动

# Vibration API

最后一个要介绍的 API 是 `Vibration` API。这是一个非常简单的 API，总共包含两个方法：`vibrate()` 和 `cancel()`，用于处理触觉反馈。对于不支持振动的设备，对此 API 的任何调用都会被安全忽略，因此你无需将这些调用包装在任何平台判断逻辑中。

要使用此 API，你只需调用 `vibrate()` 方法。

```javascript
Vibration.vibrate([ 250, 2000, 250, 1500, 250, 1000, 250, 500 ]);
```

该方法接受一个单一数值作为第一个参数，该数值表示振动的持续时间（这仅在 `Android` 上有意义；`iOS` 不允许你配置持续时间，无论你传入什么值，它都会振动约 500 毫秒）；或者可以接受一个数组值。当传入数组时，如示例所示，这些值会交替表示等待的毫秒数和振动的毫秒数。

因此，在 `Android` 上，此示例会等待 250 毫秒，然后振动 2000 毫秒，再等待 250 毫秒，接着振动 1500 毫秒，以此类推。你还可以选择性地传入一个布尔值作为第二个参数，如果为 `true`，则模式会重复，直到调用 `cancel()` 方法。

## 总结

唷，这一章真是旋风般的旅程！在本章中，你畅游了 React Native 的世界，逐一了解了它默认提供的（即无需额外添加任何库）各个组件和 API。这为你继续前进并构建应用奠定了良好的基础。

在下一章中，我们将开始构建这样一个应用，在此过程中，你将学习关于 React Native 的新概念，例如如何构建 React Native 应用的结构以及应用各部分之间的导航。当然，你也会开始获得使用本章中简要介绍过的组件和 API 的实际经验。

系好安全带，这将是一段激动人心的旅程！