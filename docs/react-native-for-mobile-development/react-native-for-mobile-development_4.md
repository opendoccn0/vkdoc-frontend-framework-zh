# 6. 与服务器通信

*沟通是解决一切问题的万能药。*

——汤姆·彼得斯

在通过许多示例学习了设备功能的强大之处后，是时候回到我们的 SmartHouse 应用了。到目前为止，你一直在应用本地填充一些虚拟数据，但没有应用能在不与服务器通信的情况下生存。本章介绍如何与网络 API 交互。你将探讨以下主题：

- `XMLHttpRequest`
- `WebSocket`
- `Fetch`
- 从服务器获取数据
- 向服务器发送数据

之前，你都是从应用内静态的虚拟数据对象中获取所有数据。任何生产级应用完全依赖静态数据工作的情况都非常罕见。幸运的是，React Native 提供了多种与网络 API 交互的方式。以下章节将介绍 React Native 中支持网络栈的方式。

## XMLHttpRequest

`XMLHttpRequest` 是一个提供在客户端和服务器之间传输数据能力的 API。它提供了一种无需完全刷新页面即可从 URL 检索数据的简便方法。在 React Native 中，`XMLHttpRequest` API 应用在 iOS 网络 API 之上。以下是使用 `XMLHttpRequest` 的代码片段。

```
var request = new XMLHttpRequest();
request.onreadystatechange = (e) => {
if (request.readyState !== 4) {
return;
}
if (request.status === 200) {
console.log('success', request.responseText);
} else {
console.warn('error');
}
};
request.open('GET', 'https://backendwebsite.com/endpointapi/');
request.send();
```



使用 `XMLHttpRequest` 相当繁琐。然而，由于它与浏览器 API 兼容，因此你可以直接从 `npm`（例如，Parse）使用第三方库。有关此 API 的更多信息，请参阅其文档 [`https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest`](https://developer.mozilla.org/en-US/docs/Web/API/XMLHttpRequest)。

## WebSocket

`WebSocket` 是一种协议，它通过单个传输控制协议（TCP）连接提供全双工通信通道。借助 `WebSocket` API，可以打开双向交互式通信。使用此 API，你可以向服务器发送消息并接收事件驱动的响应，而无需反复轮询服务器以获取回复。以下是 `WebSocket` 的代码示例：

```
var ws = new WebSocket('ws://example.com/path');
ws.on('open', function() {
// connection opened
ws.send('example data');
});
ws.on('message', function(e) {
// a message received
console.log(e.data);
});
ws.on('error', function(e) {
// an error occurred
console.log(e.message);
});
ws.on('close', function(e) {
// connection closed
console.log(e.code, e.reason);
});
```

## Fetch

`Fetch` 是一种流行的网络 API。它由标准委员会创建，具有明确定义的请求、响应以及将它们绑定的过程。以下是使用 `fetch` 发送 `post` 请求的示例：

```
fetch('https://example.com/endpoint/', {
method: 'POST',
headers: {
'Accept': 'application/json',
'Content-Type': 'application/json',
},
body: JSON.stringify({
firstParam: 'yourValue',
secondParam: 'otherValue',
})
})
```

`Fetch` 返回一个 promise，因为网络操作是异步的，这意味着它不会等待执行，因此我们可以使用 `then` 和 `catch` 块来解决。我们可以像这样获取响应和错误：

```
fetch('https:// example.com/endpoint')
.then((response) => response.text())
.then((responseText) => {
console.log(responseText);
})
.catch((error) => {
console.warn(error);
});
```

现在你已了解如何与网络 API 交互，让我们使用其中一种选项 `fetch` 来向服务器获取和发布数据。为简单起见，我们托管了一个简单的后端服务器，其中包含可供你的应用程序使用的 restful API。我们将使用以下 URL 来向后端服务器获取和发布数据。如需快速测试，你可以使用 [`curl`](https://github.com/curl/curl) 来查看向这些 URL 发出请求后得到的响应。

使用此代码获取初始种子属性列表：

```
$curl 'http://www.akshatpaul.com/list-all-properties'
[
{
name: "Mr. Johns Conch house",
address: "12th Street, Neverland",
images: {
thumbnail: "http://hmp.me/ol5"
}
},
{
name: "Mr. Pauls Mansion",
address: "625, Sec-5, Ingsoc",
images: {
thumbnail: "http://hmp.me/ol6"
}
},
{
name: "Mr. Nalwayas Villa",
address: "11, Heights, Oceania",
images: {
thumbnail: "http://hmp.me/ol7"
}
}
]
```

要获取用户已保存的属性列表，请运行：

```
$curl 'http://www.akshatpaul.com/list-properties'
```

你可能会看到一些由本书其他读者创建的结果。

要发布数据到服务器以保存属性，我们使用以下 API：

```
url: 'http://www.akshatpaul.com/properties'
```

### 从服务器获取数据

首先，让我们从后端服务器获取一些数据，这些数据用于填充我们已添加到后端服务器中的属性列表。到目前为止，这些数据是从我们存储在客户端应用程序本身的 JavaScript 对象表示法（JSON）中获取的。将以下代码插入到 `HomeListScreen.js` 组件中：

```
import React from 'react';
import { FlatList }  from 'react-native';
import HouseItem from '../components/HouseItem';
export default class HomeListScreen extends React.Component {
constructor(props) {
super(props);
this.state = {
dataSource: null,
}
}
componentDidMount() {
return fetch("https://www.akshatpaul.com/list-properties")
.then ((response) => response.json() )
.then ((responseJson) => {
this.setState({
dataSource: responseJson,
})
})
.catch((error) => {
console.log(error)
});
}
render(){
return (
<FlatList
data={this.state.dataSource}
renderItem={({item}) => <HouseItem house={item} />}
keyExtractor={(item, index) => index.toString()}
/>
);
}
}
```

现在，构建或刷新应用程序，并导航到所有属性列表。图 6-1 显示了它在 iOS 模拟器上加载的情况。

![../images/346704_2_En_6_Chapter/346704_2_En_6_Fig1_HTML.jpg](img/346704_2_En_6_Fig1_HTML.jpg)

**图 6-1.** 使用从服务器获取的静态数据填充应用程序

所有这些数据都来自后端服务器。让我们通读这段代码。在这里，我们首先移除了不再需要的 `MOCK_DATA`。然后我们修改了组件类型：

```
export default HomeListScreen = () => {
...
}
到
export default class HomeListScreen extends React.Component {
...
}
```

之前我们创建了一个无状态组件，但由于我们希望使用生命周期方法并维护状态，因此我们将无状态组件修改为有状态组件。

接下来，我们在 `HomeListScreen` 有状态组件中添加了以下代码：

```
constructor(props) {
super(props);
this.state = {
dataSource: null,
}
}
componentDidMount() {
return fetch("https://www.akshatpaul.com/list-properties")
.then ((response) => response.json() )
.then ((responseJson) => {
this.setState({
dataSource: responseJson,
})
})
.catch((error) => {
console.log(error)
});
}
```

在这里，我们创建了一个 `constructor`，将 `dataSource` 属性的初始状态设置为 `null`。这个属性将存储我们从后端服务器拉取的数据。接下来，我们使用了一个生命周期方法 `componentDidMount()`。我们使用这个生命周期方法是因为我们假设只需要对后端 API 进行一次 `get` 调用来获取属性列表。这个请求的结构很简单：我们使用 `fetch` 进行调用，它返回一个 promise。然后这个 promise 被解决，我们使用 `setState` 对象将响应 JSON 传递给 `dataSource`。最后，我们放置了 `catch()` 方法来记录任何错误。为了加载从后端服务器接收到的数据，除了将 `MOCK_DATA` 替换为 `this.state.dataSource` 之外，我们没有对之前的组件做任何更改。

```
render(){
return (
<FlatList
data={this.state.dataSource}
renderItem={({item}) => <HouseItem house={item} />}
keyExtractor={(item, index) => index.toString()}
/>
);
}
```

### 将数据保存到服务器

在你的住房应用程序中，到目前为止，你能够从后端服务器获取数据。本节将向你展示如何将数据保存到后端 API。为此，我们将创建一个组件来添加新属性，并向后端 API 发出请求以保存数据。为此，我们已经有一个可用的后端 API：

```
URL: http://www.akshatpaul.com/properties
```

让我们首先在 `HomeScreen` 中添加一个按钮，该按钮将导航到 `Addproperty` 页面。添加以下代码以及样式：

```
import React from 'react';
import { StyleSheet, Text, View, Image, TouchableHighlight } from 'react-native';
export default class HomeScreen extends React.Component {
static navigationOptions = {
title: 'House Share',
};
render() {
const { navigate } = this.props.navigation;
return (
<View style={styles.container}>
<TouchableHighlight onPress={() => navigate('HomeListScreen')}>
<Text>List All Properties</Text>
</TouchableHighlight>
<TouchableHighlight onPress={() => navigate('AddNewProperty')}
underlayColor='#99d9f4'>
<Text>Add New Property</Text>
</TouchableHighlight>
</View>
);
}
}
```


```javascript
const styles = StyleSheet.create({
  container: {
    flex: 1,
    flexDirection: 'column'
  },
  topBox: {
    flex: 1,
    backgroundColor: '#C0C0C0'
  },
  bottomBox: {
    flex: 2,
    backgroundColor: '#fff'
  },
  homeBanner: {
    bottom: 0,
    flex: 1,
    alignSelf: 'stretch',
    width: undefined,
    height: undefined,
  },
  button: {
    flex: 1,
    backgroundColor: '#48BBEC',
    borderColor: '#48BBEC',
    borderWidth: 1,
    borderRadius: 8,
    alignSelf: 'stretch',
    justifyContent: 'center',
    margin: 10
  },
  buttonText: {
    fontSize: 18,
    color: 'white',
    alignSelf: 'center'
  }
});
```

此处，我们使用以下代码及其样式添加了一个新按钮：

```
 navigate('AddNewProperty')}
underlayColor='#99d9f4'>
添加新房产

button: {
flex: 1,
backgroundColor: '#48BBEC',
borderColor: '#48BBEC',
borderWidth: 1,
borderRadius: 8,
alignSelf: 'stretch',
justifyContent: 'center',
margin: 10
},
buttonText: {
fontSize: 18,
color: 'white',
alignSelf: 'center'
}
```

我们还必须在 `App.js createStackNavigator` 中添加相应的导航路由：

```
const AppNavigator = createStackNavigator({
.
.
.
AddNewProperty: {
screen: AddNewProperty
}
.
.
};
```

让我们刷新页面，查看主页上的变化（图 6-2）。

![../images/346704_2_En_6_Chapter/346704_2_En_6_Fig2_HTML.jpg](img/346704_2_En_6_Fig2_HTML.jpg)

图 6-2. 主页上显示的"添加新房产"按钮

如果点击"添加新房产"，它会跳转到一个空白的新页面。让我们在 `screens` 文件夹中创建一个新文件 `AddNewProperty.js`，并在其中添加以下代码：

```
import React from 'react';
import { StyleSheet, Text, View, TouchableHighlight, TextInput, AlertIOS } from 'react-native';
import HouseItem from '../components/HouseItem';
export default class AddNewProperty extends React.Component {
constructor(props) {
super(props);
this.state = {
name: "",
address: ""
}
}
onPressButtonPOST() {
fetch('https://www.akshatpaul.com/properties', {
method: 'POST',
headers: {
Accept: 'application/json',
'Content-Type': 'application/json',
},
body: JSON.stringify({
property: {
name: this.state.name,
address: this.state.address,
}
}),
})
.then((responseData) => {
AlertIOS.alert(
"已创建"
)
})
.done();
}
render(){
return (

this.setState({name})} value={this.state.name}  />
 this.setState({address})} value={this.state.address} />

添加房屋

);
}
}
var styles = StyleSheet.create({
container: {
flex: 1,
flexDirection: 'column',
justifyContent: 'center',
alignItems: 'center',
backgroundColor: '#F5FCFF',
},
textBox: {
width:300,
height:60,
borderColor: 'gray',
borderWidth: 1,
alignSelf: 'center',
marginTop: 10,
},
button: {
height: 60,
backgroundColor: '#48BBEC',
borderColor: '#48BBEC',
borderWidth: 1,
borderRadius: 8,
alignSelf: 'stretch',
justifyContent: 'center',
margin: 10
},
buttonText: {
fontSize: 18,
color: 'white',
alignSelf: 'center'
}
});
```

让我们逐步解析这段代码。我们创建了一个新组件 `AddNewProperty`，并添加了一个 `constructor`，其中包含两个初始化为空字符串的属性 `name` 和 `address`：

```
constructor(props) {
super(props);
this.state = {
name: "",
address: ""
}
}
```

接下来，我们创建了以下组件：

```
 this.setState({name})} value={this.state.name}  />
 this.setState({address})} value={this.state.address} />

添加房屋

```

这是一个包含两个输入字段（`name` 和 `address`）的简单表单，以及我们在末尾添加的样式。与 `constructor` 中一样，这两个属性的 `state` 被设置为空字符串。当用户填写表单时，我们通过 `setState` 更新 `state`，并将其传递给 `onPressButtonPost` 函数。请注意，我们在 render 中添加了 `bind`。因为在声明 React 组件时使用了 ES6，React 不再自动绑定。因此，我们必须通过在 render 中显式调用 `bind` 来解决这个问题。

> **注意**  
> 还有其他处理绑定问题的方式。以下是一些 React 中常用的方式：  
> 1. 在 render 中绑定（我们在应用中使用的）：`onChange={this.handleChange.bind(this)}`  
> 2. 在 render 中使用箭头函数：`onPress={e => this.handleChange(e)}`  
> 3. 在 `constructor` 中绑定：`constructor(props) { super(props); this.handleChange = this.handleChange.bind(this); }`  
> 4. 在调用属性中使用箭头函数：`handleChange = () => { // 在 render 中调用此函数 // 此处的 this.whatever 可以正常工作 };`

接着，我们创建了 `onPressButtonPost` 方法，该方法向后端 POST API 发送 `post` 请求。

```
onPressButtonPOST() {
fetch('https://www.akshatpaul.com/properties', {
method: 'POST',
headers: {
Accept: 'application/json',
'Content-Type': 'application/json',
},
body: JSON.stringify({
property: {
name: this.state.name,
address: this.state.address,
}
}),
})
.then((responseData) => {
AlertIOS.alert(
"已创建"
)
})
.done();
}
```

这里，我们使用了已更新的 `name` 和 `address` 属性的值，并通过 `fetch` 发起了一个 `post` 请求。请求完成后，会弹出一个包含"已创建"消息的提示框。

这个实现很简单。现在让我们在模拟器上测试代码。当从主页导航到添加新房产页面时，会看到如图 6-3 所示的表单。

![../images/346704_2_En_6_Chapter/346704_2_En_6_Fig3_HTML.jpg](img/346704_2_En_6_Fig3_HTML.jpg)

图 6-3. 提交记录的表单

让我们填写一些值，提交到后端 API（图 6-4）。

![../images/346704_2_En_6_Chapter/346704_2_En_6_Fig4_HTML.jpg](img/346704_2_En_6_Fig4_HTML.jpg)

图 6-4. 添加新房屋的页面

将数据提交到后端 API 后，会弹出一个包含"已创建"消息的提示框（图 6-5）。

![../images/346704_2_En_6_Chapter/346704_2_En_6_Fig5_HTML.jpg](img/346704_2_En_6_Fig5_HTML.jpg)

图 6-5. 提交成功后的提示

如果你通过 `curl` 访问此 URL，将获得类似如下的用户添加属性 JSON 数据：

```
$curl 'http://www.akshatpaul.com/list-properties'
[
{
name: "保罗先生的豪宅",
address: "11, 金景, 旧金山",
images: {
thumbnail: "http://hmp.me/ol7"
}
}
]
```

> **注意**  
> 此 API 展示的是本书各位读者提交的数据。你的数据集可能有所不同。

刷新应用，进入"属性列表"部分（图 6-6）。

![../images/346704_2_En_6_Chapter/346704_2_En_6_Fig6_HTML.jpg](img/346704_2_En_6_Fig6_HTML.jpg)

图 6-6. 显示保罗先生豪宅地址的输出结果

> **注意**  
> 默认情况下，iOS 会阻止任何未使用安全套接层（SSL）加密的请求。如果需要从明文 URL（以 `http` 开头的 URL）获取数据，则必须首先添加应用传输安全（ATS）例外。如果提前知道需要访问的域名，更安全的做法是仅为这些域名添加例外；如果域名在运行时才能确定，则可以完全禁用 ATS。但请注意，自 2017 年 1 月起，Apple 的 App Store 审核要求对禁用 ATS 的行为提供合理理由。

## 总结

本章涵盖了 React Native 团队从零开始重新实现的各种网络 API。你还了解了 `XMLHttpRequest`、`WebSocket` 和 `Fetch` 等不同选项。由于没有服务器调用的应用是不完整的，因此你将此功能集成到房屋应用中，并学习了如何从服务器获取数据、添加新记录以及将其保存到服务器。在第 7 章中，我们将探索 iOS 和 Android 的原生桥接。通过使用原生桥接，我们可以从 JavaScript 访问原生 iOS 或 Android API。

## 7. React Native 中的原生桥接


## 掌握 React Native 原生模块

*像专家一样学习规则，才能像艺术家一样打破它们。*

——巴勃罗·毕加索

到目前为止，您已经学会了如何使用 React Native 开箱即用的模块和 API 来构建应用程序。然而，有时应用程序需要访问原生的 iOS 或 Android API，但对应的 React Native 模块尚不可用。或者，您可能需要在 React Native 应用程序中重用一些现有的定制 Swift、Kotlin 或 Objective-C 代码。在这种情况下，我们需要创建所谓的**原生模块**，它可以让我们用平台的原生语言编写代码。本章将涵盖以下主题：

*   什么是原生桥接
*   原生桥接的前置条件
*   iOS 的原生桥接
*   Android 的原生桥接

原生模块的概念有些高级，但根据我们的经验，每个达到生产质量的应用程序在某个阶段都需要您进行一些原生编程。因此，我们认为这是在您成为 React Native 大师的旅程中需要掌握的一项基本技能。

## 原生桥接

为了更好地理解原生模块，我们将为 iOS 创建一个基于 Swift 的 `Counter` 示例，为 Android 创建一个基于 Java 的 `Counter` 示例，并在我们的 React 应用中使用它。这将是一个跨平台的示例，因此相同的 React 代码将在 iOS 和 Android 上都能运行。

由于本书的许多读者可能没有使用过 Swift 或 Java，我们尽量使这两种语言的使用保持基础，以便于理解。

### 示例前置条件

由于我们要用原生语言编写代码，您的计算机上应安装以下开发环境。

*   用于在 iOS 上运行应用程序的 **Xcode**
*   用于在 Android 上运行应用程序的 **Android Studio**
*   **React Native**

我们将首先使用 React Native CLI 创建一个 React Native 应用。我们也可以使用 Expo CLI，但那样的话，我们必须先弹出（eject）才能构建原生桥接。

```
$ react-native init CounterNativeModuleApp
$ cd CounterNativeModuleApp
```

这将创建 React Native 应用的基本结构。它还包含两个文件夹：`iOS` 和 `android`，分别包含 Objective-C 和 Java 的原生代码。我们首先学习 iOS 中的桥接，然后使用同一个仓库为 Android 构建。

## iOS 原生桥接

我们将用 Swift 创建一个 `Counter` 类，它将有一个静态类变量 `count` 和两个方法：一个用于递增计数，另一个用于获取计数值。然后，我们将从 JavaScript 访问这个 Swift 类。让我们从打开 `ios` 文件夹中的 `CounterNativeModuleApp.xcodeproj` 文件开始。它应该会在 Xcode 中打开您的 iOS 代码。

通过导航到 **File** ➤ **New** ➤ **File** 并选择 **Swift** 来创建一个新文件，如图 7-1 所示。

![在 Swift 中创建新文件](img/346704_2_En_7_Fig1_HTML.jpg)

**图 7-1** 在 Swift 中创建新文件

现在，将文件命名为 `Counter`，并记得在 **Group** 设置中选择 `CounterNativeModuleApp`，如图 7-2 所示。

![在 Xcode 中选择正确的组](img/346704_2_En_7_Fig2_HTML.jpg)

**图 7-2** 在 Xcode 中选择正确的组

由于我们用 Swift 编写代码，而仓库是用 Objective-C 生成的，因此我们需要一个桥接头文件（Bridging Header）来让它们相互通信。点击 **Create Bridging Header**（图 7-3）。

![创建桥接头文件](img/346704_2_En_7_Fig3_HTML.jpg)

**图 7-3** 创建桥接头文件

我们可以看到，Xcode 创建了两个文件：`Counter.swift` 和 `CounterNativeModuleApp-Bridging-Header.h`。

我们将在 `Counter.swift` 中编写 `Counter` 类，而 `CounterNativeModuleApp-Bridging-Header.h` 将包含头文件详细信息。请记住，在一个项目中我们只有一个桥接头文件，所以如果添加新文件，我们可以重用这个文件。

在 `CounterNativeModuleApp-Bridging-Header.h` 文件中更新以下代码：

```
#import "React/RCTBridgeModule.h"
```

现在让我们添加一个 Swift 类：

```
import Foundation
@objc(Counter)
class Counter: NSObject {
    @objc
    static var count = 0
    @objc
    func increment() {
        Counter.count += 1
        print("count is \(Counter.count)")
    }
}
```

在上面的代码中，我们创建了继承自 `NSObject` 的 `Counter` 类。大多数 Objective-C 类层次结构的根类是 `NSObject`，子类从它继承基本的运行时系统接口，并能像 Objective-C 对象那样运作。

您可以看到我们在函数和类前面使用了 `@objc`。这将使该类、函数或对象对 Objective-C 可用。

> **注意：** `@objc` 属性使您的 Swift API 在 Objective-C 和 Objective-C 运行时中可用。

现在通过 **File** ➤ **New** ➤ **File** 创建另一个新文件，并选择 **Objective-C File**。将文件命名为 `Counter`（图 7-4）。

![创建 Objective-C 文件](img/346704_2_En_7_Fig4_HTML.jpg)

**图 7-4** 创建 Objective-C 文件

这将创建一个 `Counter.m` 文件，它将 Swift 类暴露给 React Native：

```
#import "React/RCTBridgeModule.h"
@interface RCT_EXTERN_MODULE(Counter, NSObject)
RCT_EXTERN_METHOD(increment)
@end
```

除非显式执行，否则 React Native 不会将 `Counter` 的任何函数暴露给 React JavaScript。为此，我们可以使用 `RCT_EXPORT_METHOD()` 宏。因此，我们必须将 `Counter` 类和 `increment` 方法暴露给我们的 JavaScript 代码。由于 Swift 对象会被转换为 JSON，因此存在类型转换。`RCT_EXPORT_METHOD` 支持所有标准的 JSON 对象类型：

*   `字符串 (NSString)`
*   `数字 (NSInteger, float, double, CGFloat, NSNumber)`
*   `布尔值 (BOOL, NSNumber)`
*   `数组 (NSArray)`，包含此列表中的任何类型
*   `对象 (NSDictionary)`，包含字符串键和此列表中任何类型的值
*   `函数 (RCTResponseSenderBlock)`

现在让我们更新 JavaScript 代码，从 React 组件中访问这个 `Counter` 类。为此，打开 `App.js` 并用以下代码更新它：

```
import React, {Component} from 'react';
import {StyleSheet, Text, View, NativeModules, Button} from 'react-native';

export default class App extends Component {
    increment = () => {
        NativeModules.Counter.increment();
    }

    render() {
        return (
            <View style={styles.container}>
                <Button title="递增" onPress={this.increment} />
            </View>
        );
    }
}

const styles = StyleSheet.create({
    container: {
        flex: 1,
        justifyContent: 'center',
        alignItems: 'center',
        backgroundColor: '#F5FCFF',
    }
});
```

我们需要从 `react-native` 导入 `NativeModule`。可以使用 `NativeModules.Counter.increment()` 访问 `Counter` 的 `increment` 方法。我们创建了一个 `Button`，点击该按钮会调用 `increment` 方法。

现在让我们从 Xcode 中按 **Command + R** 运行应用程序。确保 React Native 代码正在运行。如果没有运行，则运行 `npm start`。

我们可以看到图 7-5 所示的递增按钮和底部的警告消息。暂时忽略该警告消息。我们将在本章后面讨论它。

![在模拟器中运行的应用程序](img/346704_2_En_7_Fig5_HTML.jpg)

**图 7-5** 在模拟器中运行的应用程序

现在打开 Xcode 并检查控制台日志。尝试点击“递增”按钮三次，您将看到如图 7-6 所示的日志输出。

![控制台日志中显示的递增](img/346704_2_En_7_Fig6_HTML.jpg)

**图 7-6** 控制台日志中显示的递增



我们可以看到，我们已经从 JavaScript React 组件中调用了一个 Swift 类方法。

**注意：** 请记住，如果你修改了 iOS Swift 或 Objective-C 或 Android Java 中的任何代码，都需要重新构建项目。只有这样，更改才会生效。

现在，让我们修复模拟器底部和浏览器控制台中显示的警告：

```
Module Counter requires main queue setup since it overrides 'init' but doesn't implement 'requiresMainQueueSetup'. In a future release React Native will default to initializing all native modules on a background thread unless explicitly opted-out of.
```

为了更好地理解这一点，让我们先了解 React Native 运行的线程：

- **主线程：** UIKit 工作的线程。
- **Shadow 队列：** 布局发生的队列。
- **JavaScript 线程：** 你的 JavaScript 代码实际运行的线程。
- 每个原生模块都有自己的 GCD（Grand Central Dispatch）队列，除非另有指定。

现在，由于这个原生模块将在不同的线程上运行，而我们的主线程依赖于它，因此它显示了这个警告。要使此代码在 `MainQueue` 上运行，请打开 `Counter.swift` 并添加以下函数：

```
@objc
static func requiresMainQueueSetup() -> Bool {
return true
}
```

现在重新运行应用程序。请记住，因为我们修改了 Swift 类，所以需要重新构建代码。你会看到应用程序现在运行时没有警告了，如图 7-7 所示。

![../images/346704_2_En_7_Chapter/346704_2_En_7_Fig7_HTML.jpg](img/346704_2_En_7_Fig7_HTML.jpg)

图 7-7 应用程序运行无警告

现在，让我们将计数值添加到 React 屏幕中。为此，我们将在 `counter.swift` 中添加 `getCount` 函数，并从 JavaScript 代码中调用该方法。我们将把这个方法创建为一个回调函数。

**注意：** React Native 桥接是异步的，因此将结果传递给 JavaScript 的唯一方法是使用回调或发出事件。

打开 `counter.swift` 并添加 `getCount` 方法：

```
import Foundation
@objc(Counter)
class Counter: NSObject {
@objc
static var count = 0
@objc
func increment() {
Counter.count += 1
print("count is \(Counter.count)")
}
@objc
func getCount(_ callback: RCTResponseSenderBlock) {
callback([NSNull(), Counter.count])
}
@objc
static func requiresMainQueueSetup() -> Bool {
return true
}
```

`getCount()` 方法接收一个回调参数，我们将从 JavaScript 代码中传递它。我们使用一个值数组调用了 `callback`，这些值将在 JavaScript 中暴露。我们传递了 `NSNull()` 作为第一个元素，在回调中我们将其视为错误。

我们需要将此方法暴露给 `counter.m`：

```
#import "React/RCTBridgeModule.h"
@interface RCT_EXTERN_MODULE(Counter, NSObject)
RCT_EXTERN_METHOD(increment)
RCT_EXTERN_METHOD(getCount: (RCTResponseSenderBlock)callback)
@end
```

让我们更新 React 代码，从刚刚创建的 `getCount` 方法中获取计数值。用以下代码更新 `App.js`：

```
import React, {Component} from 'react';
import {StyleSheet, Text, View, NativeModules, Button} from 'react-native';
export default class App extends Component {
constructor(props) {
super(props);
this.state = { count: 0 };
this.updateCount();
}
increment = () => {
NativeModules.Counter.increment();
this.updateCount();
}
updateCount = () => {
NativeModules.Counter.getCount( (error, count)=>{
this.setState({ count: count});
})
}
render() {
return (

Counter from Native Code:
{this.state.count}

);
}
}
const styles = StyleSheet.create({
container: {
flex: 1,
justifyContent: 'center',
alignItems: 'center',
backgroundColor: '#F5FCFF',
}
});
```

重新构建源代码并运行应用程序。然后你可以看到计数器值，当你点击“递增”时，它会增加计数，如图 7-8 所示。

![../images/346704_2_En_7_Chapter/346704_2_En_7_Fig8_HTML.jpg](img/346704_2_En_7_Fig8_HTML.jpg)

图 7-8 模拟器中的应用程序演示

尝试通过按 `Command + R` 刷新页面。计数值将保持不变，不会重置为 0。但是，如果你重新构建代码，则该值将重置为 0。

## Android 的原生桥接

在本节中，我们将使相同的 JavaScript 代码适用于 Android。这次我们将用 Java 创建一个 `Counter` 类，并向 JavaScript 暴露相同的函数 `increment` 和 `getCount`。

打开 Android Studio（图 7-9），选择“打开一个现有的 Android Studio 项目”，然后选择 `CounterNativeModuleApp` 文件夹内的 `android` 文件夹。

![../images/346704_2_En_7_Chapter/346704_2_En_7_Fig9_HTML.jpg](img/346704_2_En_7_Fig9_HTML.jpg)

图 7-9 在 Android Studio 中打开 React Native 应用

项目打开并下载完所有 gradle 依赖项（gradle 是 Java 的依赖管理器）后，我们将创建一个类 `Counter`。点击“菜单”→“文件”→“新建”→“Java 类”。将文件命名为 `Counter`，然后点击“确定”（图 7-10）。

![../images/346704_2_En_7_Chapter/346704_2_En_7_Fig10_HTML.jpg](img/346704_2_En_7_Fig10_HTML.jpg)

图 7-10 创建 Counter 类

在 `Counter.java` 文件中添加以下代码：

```
package com.counternativemoduleapp;
import com.facebook.react.bridge.NativeModule;
import com.facebook.react.bridge.ReactApplicationContext;
import com.facebook.react.bridge.ReactContext;
import com.facebook.react.bridge.ReactContextBaseJavaModule;
import com.facebook.react.bridge.ReactMethod;
import com.facebook.react.bridge.Callback;
public class Counter extends ReactContextBaseJavaModule {
private static Integer count = 0;
public Counter(ReactApplicationContext reactContext) {
super(reactContext);
}
@ReactMethod
public void increment() {
count++;
System.out.println(count);
}
@ReactMethod
public void getCount(
Callback successCallback) {
successCallback.invoke(null, count);
}
@Override
public String getName() {
return "Counter";
}
}
```

我们创建了原生模块 `Counter`，它是一个继承自 `ReactContextBaseJavaModule` 的 Java 类。`ReactContextBaseJavaModule` 要求必须调用 `getName` 函数；这一点始终应该实现。这个方法的目的是返回原生模块的字符串名称，该名称在 JavaScript 中代表这个类。这里我们将其命名为 `Counter`，这样我们就可以通过 JavaScript 中的 `React.NativeModules.Counter` 来访问它。你也可以使用其他名称，而不是 `Counter`。

并非所有函数都会暴露给 JavaScript。要将函数暴露给 JavaScript，必须使用 `@ReactMethod` 注解 Java 方法。桥接方法的返回类型始终是 `void`，因此我们创建了一个带有 `@ReactMethod` 的 `increment` 函数，在该函数中，我们需要增加静态变量 `count` 的值，然后将该值打印到控制台：

```
@ReactMethod
public void increment() {
count++;
System.out.println(count);
}
```

我们还创建了一个 `getCount` 函数，它有一个 `callback` 参数。它返回一个 `callback` 并传递 `count` 的值。

```
@ReactMethod
public void getCount(
Callback successCallback) {
successCallback.invoke(null, count);
}
```

下一步是注册模块，因为如果模块未注册，它将无法从 JavaScript 中使用。要创建文件，请点击“菜单”→“文件”→“新建”→“Java 类”。将文件命名为 `CustomCounterPackage`，然后点击“确定”（图 7-11）。

![../images/346704_2_En_7_Chapter/346704_2_En_7_Fig11_HTML.jpg](img/346704_2_En_7_Fig11_HTML.jpg)

图 7-11 创建新的 Java 类

现在在 `CustomCounterPackage` 中添加以下代码：



```java
package com.counternativemoduleapp;
import com.facebook.react.ReactPackage;
import com.facebook.react.bridge.NativeModule;
import com.facebook.react.bridge.ReactApplicationContext;
import com.facebook.react.uimanager.ViewManager;
import java.util.ArrayList;
import java.util.Collections;
import java.util.List;
public class CustomCounterPackage implements ReactPackage  {
@Override
public List createViewManagers(ReactApplicationContext reactContext) {
return Collections.emptyList();
}
@Override
public List createNativeModules(
ReactApplicationContext reactContext) {
List modules = new ArrayList();
modules.add(new Counter(reactContext));
return modules;
}
}
```

我们需要重写 `createNativeModules` 函数，并将 `Counter` 对象添加到 modules 数组中。如果未在此处添加，则它将在 JavaScript 中不可用。

需要在 `MainApplication.java` 文件的 `getPackages` 方法中提供一个 `CustomCounterPackage` 包。此文件位于 React Native 应用目录的 `android` 文件夹中。请更新 `android/app/src/main/java/com/CounterNativeModuleApp /MainApplication.java` 中的以下代码：

```java
package com.counternativemoduleapp;
import android.app.Application;
import com.facebook.react.ReactApplication;
import com.facebook.react.ReactNativeHost;
import com.facebook.react.ReactPackage;
import com.facebook.react.shell.MainReactPackage;
import com.facebook.soloader.SoLoader;
import java.util.Arrays;
import java.util.List;
import com.counternativemoduleapp.CustomCounterPackage;
public class MainApplication extends Application implements ReactApplication {
private final ReactNativeHost mReactNativeHost = new ReactNativeHost(this) {
@Override
public boolean getUseDeveloperSupport() {
return BuildConfig.DEBUG;
}
@Override
protected List getPackages() {
return Arrays.asList(
new MainReactPackage(),
new CustomCounterPackage()
);
}
@Override
protected String getJSMainModuleName() {
return "index";
}
};
@Override
public ReactNativeHost getReactNativeHost() {
return mReactNativeHost;
}
@Override
public void onCreate() {
super.onCreate();
SoLoader.init(this, /* native exopackage */ false);
}
}
```

我们不需要更改在 iOS 中编写的任何 JavaScript 代码，因为我们已经暴露了相同的类名和函数。如果您之前跳过了 iOS 部分，则需要从 `App.js` 复制 React JavaScript 代码。

现在，通过 Android Studio 或 `react-native run-android` 命令（图 7-12）运行应用。

![../images/346704_2_En_7_Chapter/346704_2_En_7_Fig12_HTML.jpg](img/346704_2_En_7_Fig12_HTML.jpg)

图 7-12
从 Android Studio 运行应用程序

这将启动 Android 模拟器并运行应用（图 7-13）。如果列表中没有模拟器，则需要点击“创建新虚拟设备”来下载一些。

![../images/346704_2_En_7_Chapter/346704_2_En_7_Fig13_HTML.jpg](img/346704_2_En_7_Fig13_HTML.jpg)

图 7-13
在 Android 模拟器中运行的应用

当我们点击“增加”按钮时，可以看到计数器发生变化，因为 JavaScript 代码正在调用 Java 代码。

## 总结

本章涵盖了 iOS 和 Android 的原生桥接。您在 Swift 和 Java 中创建了一个类，并通过 NativeBridge 在 JavaScript 代码中访问了这些类。

在第 8 章中，您将学习 React Native 中的测试，包括使用 Flow 进行类型检查、将 Jest 与 React Native 结合使用，以及了解如何使用快照测试。

## 8. 测试

*测试不是目的，目的是责任。*

—Kent Beck

我们认同 Kent Beck 的观点，即测试代码是你的责任。然而，与传统的 iOS 和 Android 原生代码相比，React Native 使得为你的应用编写测试变得非常简单。本章涵盖以下主题：

*   使用 Flow 进行静态类型检查
*   Jest 与 React Native
*   快照测试

#### Flow

Flow 是一个 JavaScript 静态类型检查器。使用 Flow 并非必须，但它确实可以提高你的开发效率。类型检查允许你通过对项目代码库运行测试来尽早发现潜在问题。简而言之，我们认为 Flow 是开发者的生产力模块。

要为 React Native 应用设置 Flow，首先打开终端并安装以下 `npm` 模块：

```bash
$ npm install -g flow-bin
```

这将全局安装 `flow` 模块。导航到你的 React Native 应用文件夹，并从根目录执行以下命令：

```bash
$ flow init
```

这将创建一个 `.flowconfig` 文件，该文件将存放所有 Flow 配置。

现在，使用以下命令检查您的应用是否有任何错误：

```bash
$ flow check
Found 0 errors
```

通常，在任何项目开始时，您都不会发现错误。然而，随着日常开发的进行，您可以立即发现问题并解决它们。

### 使用 Flow 的好处

尽管 Flow 是任何 React Native 应用的一个很好的补充，但它并不是强制性的。然而，我们建议您将其包含在您的 React Native 项目中，以体验以下好处：

*   您可以更快地编码，无需每次运行源代码来查找问题或错误。
*   它对于多个团队成员并行工作的大型项目尤其有帮助。重构可能变得非常棘手，而 Flow 帮助您只专注于您的更改，并消除了破坏源代码其他部分的后顾之忧。
*   Flow 帮助开发人员理解地道的 JavaScript。它理解常见 JavaScript 模式并提供反馈，这有助于开发人员创建优雅的解决方案。
*   Flow 提供实时反馈，从而节省大量时间并提高代码质量。
*   Flow 提供简单的集成。如之前所见，将 Flow 集成到您的项目中只需几分钟。

#### Jest

Jest 是一个基于 Jasmine 构建的单元测试框架。React Native 支持使用 Jest 测试组件（它也是 Facebook 用于 React Native 的推荐框架）。除了 React Native，您还可以将 Jest 用于使用 TypeScript、Node、Angular、Web React、Vue 等构建的其他 JavaScript 项目。

Jest 测试框架的主要特性包括：

*   *快照测试*：Jest 允许您创建跟踪大型对象的测试。这有助于您编写更好的 UI 元素测试用例。
*   *零配置*：Jest 开箱即用，无需配置。
*   *快速且隔离*：测试通过在其自己的进程中运行来实现并行化，这有助于最大化性能。Jest 会先运行之前失败的测试，并根据测试执行所花费的时间重新组织运行顺序。
*   *简单的 API*：Jest 利用开发人员熟悉的简单约定。Jest 涵盖了整个工具包，并提供了维护良好的更新文档。
*   *代码覆盖率*：无需额外设置即可获取内置的代码覆盖率报告。

### Jest 与 React Native

从 0.38 版本开始，Jest 已包含在 React Native 框架中。不过，您并非必须使用 Jest。相反，您也可以使用 Mocha 测试框架。当您最初设置项目时，可以使用以下命令创建一个新项目：

```bash
$ react-native init jestBasics
```

您将获得预加载的 Jest，并且已经存在以下 `package.json` 代码：

```json
"scripts": {
...
"test": "jest"
...
},
"devDependencies": {
...
"jest": "24.1.0",
"react-test-renderer": "16.6.3"
...
},
"jest": {
...
"preset": "react-native"
...
}
```

将创建一个文件夹 `__tests__`，目前该文件夹只包含一个文件 `App.js`。



```  
/**  
 * @format  
 * @lint-ignore-every XPLATJSCOPYRIGHT1  
 */  
import 'react-native';  
import React from 'react';  
import App from '../App';  
// 注意：测试渲染器必须在 react-native 之后引入。  
import renderer from 'react-test-renderer';  
it('正确渲染', () => {  
renderer.create();  
});  
```  

如果运行 `yarn test` 或 `npm test`，你的测试就会执行。由于目前还没有太多内容，你应该会得到以下结果：

```  
$ yarn test  
yarn run v1.9.4  
$ jest  
PASS  __tests__/App.js  
✓ 正确渲染 (2650ms)  
测试套件: 1 个通过，共 1 个  
测试用例: 1 个通过，共 1 个  
快照: 0 个总计  
用时: 5.756s  
已运行所有测试套件。  
```  

如果你使用 React Native CLI 生成项目，情况是这样的，但 Expo 呢？在之前的章节中，我们使用 Expo 来加速开发流程。使用 Expo 时，设置过程略有不同，因为 Expo CLI 并未内置 Jest。为此，你需要手动设置 Jest，并添加 `include jest-expo`，但这并不复杂。你可以在之前章节创建的现有 Expo 应用中尝试，或者创建一个新的。

导航到你的项目文件夹，并使用以下命令将 `jest-expo` 添加到你的项目中：

```  
$ yarn add jest-expo --dev 或 $ npm i jest-expo --save-dev  
```  

打开 `package.json` 并添加以下代码：

```  
"scripts": {  
"test": "node_modules/.bin/jest"  
},  
"jest": {  
"preset": "jest-expo"  
}  
```  

另外，创建一个 `__test__` 文件夹，并添加至少一个包含以下示例测试的测试文件：

```  
it('工作正常', () => {  
expect(1).toBe(1);  
});  
```  

打开终端并运行以下代码：

```  
$ yarn test OR npm test  
yarn test  
yarn run v1.9.4  
$ node_modules/.bin/jest  
PASS  __tests__/Example-test.js  
✓ 工作正常 (3ms)  
测试套件: 1 个通过，共 1 个  
测试用例: 1 个通过，共 1 个  
快照: 0 个总计  
用时: 2.288s  
已运行所有测试套件。  
完成时间 3.75s。  
```  

## 使用 Jest 进行快照测试  

快照是 UI 开发中一个非常有用的技术，有助于确保在开发过程中 UI 不会发生意外更改。使用 Jest，我们可以捕获 React 树的快照，这有助于我们比较后续更改中是否出现了重大变更。移动应用的快照测试用例会渲染一个 UI 组件，拍摄快照，然后通过将快照与测试用例一起存储，与过去的参考点进行比较。如果测试失败，则意味着两个快照因 UI 出现意外更改而不匹配。当满意的 UI 组件就绪时，应更新快照至新版本。

让我们添加第一个快照测试并检查报告。在相同的 `App.js` 文件中添加以下测试。为便于理解，我们使用一个名为 `jestBasics` 的 React Native CLI 创建的项目。

```  
test("组件正确渲染", () => {  
const tree = renderer.create().toJSON();  
expect(tree).toMatchSnapshot();  
});  
```  

使用以下命令再次运行 Jest 报告：

```  
npm test  
> jestBasics@0.0.1 test /Users/akshatpaul/myapps/react-native-second-edition/chapter8/jestBasics  
> jest  
PASS  __tests__/App.js  
✓ 正确渲染 (132ms)  
✓ 组件正确渲染 (5ms)  
› 已写入 1 个快照。  
快照摘要  
› 从 1 个测试套件写入 1 个快照。  
测试套件: 1 个通过，共 1 个  
测试用例: 2 个通过，共 2 个  
快照: 1 个已写入，共 1 个  
用时: 1.114s，估计 2s  
已运行所有测试套件。  
```  

太棒了！我们的测试通过了，并为组件的渲染输出创建了一个快照。该快照保存在 `__test__` 文件夹内的一个新文件夹 `__snapshots__` 中。你会找到一个快照文件 `App.js.snap`。如果你想查看快照内容，可以打开该文件。

```  
// Jest 快照 v1, https://goo.gl/fbAQLP  
exports['组件正确渲染 1'] = '  

欢迎使用 React Native！  

首先，编辑 App.js  

按 Cmd+R 重新加载，  
按 Cmd+D 或摇动设备打开开发者菜单  

';  
```  

不要修改此快照。相反，对你的 `App.js` 组件做一些更改，观察快照如何变化以及报告如何失败。让我们对样式进行以下更改：

```  
const styles = StyleSheet.create({  
container: {  
flex: 1,  
justifyContent: 'center',  
alignItems: 'flex-start',  
backgroundColor: '#F5FCFF',  
},  
welcome: {  
fontSize: 10,  
textAlign: 'center',  
margin: 10,  
},  
instructions: {  
textAlign: 'center',  
color: '#333333',  
marginBottom: 5,  
},  
});  
```  

这里我们只对 `alignItems` 做了一个小改动，将其设置从 `center` 改为 `flex-start`。再次运行报告，看测试是否失败：

```  
npm test  
> jestBasics@0.0.1 test /Users/akshatpaul/myapps/react-native-second-edition/chapter8/jestBasics  
> jest  
FAIL  __tests__/App.js  
✓ 正确渲染 (135ms)  
× 组件正确渲染 (9ms)  
● 组件正确渲染  

expect(value).toMatchSnapshot()  

接收到的值与存储的快照 "组件正确渲染 1" 不匹配。  

# - 快照  
+ 接收到的值  

@@ -1,9 +1,9 @@  
).toJSON();  

19 |  
> 20 |   expect(tree).toMatchSnapshot();  
|                ^  
21 | });  
22 |  

在 Object.toMatchSnapshot (__tests__/App.js:20:16)  

› 1 个快照失败。  
快照摘要  
› 从 1 个测试套件中有 1 个快照失败。检查你的代码更改或运行 'npm test -#- -u' 来更新它们。  
测试套件: 1 个失败，共 1 个  
测试用例: 1 个失败，1 个通过，共 2 个  
快照: 1 个失败，共 1 个  
用时: 0.886s，估计 1s  
已运行所有测试套件。  
npm 错误！测试失败。详情请参见上文。  
```  

完美！我们的测试失败了，这表明如果某个开发人员进行了更改（例如，可能妨碍其他人构建 UI），那么在开发大型 React Native 应用程序时，使用 Jest 进行快照测试确实很有帮助。

## 总结  

测试是任何移动应用开发中的关键组成部分。在本章中，你学习了如何使用 Flow 来保持代码类型检查，以帮助及早发现代码问题并在它们变成错误之前解决。接下来，你学习了如何使用 Jest 进行测试，以及如何为 React Native CLI 应用和使用 Expo CLI 生成的应用进行设置。最后，我们介绍了使用 Jest 进行快照测试的强大技术，这使得构建和维护 UI 变得更加容易。

第 9 章分别涵盖了 iOS 和 Android 应用提交至 Apple App Store 和 Google Play Store 的内容。

---

