# 4. 原生模块与组件

> *React Native 对于应用开发者的重要性，就如同船只对于水手。尽管水手不必全程游泳伴随船只，但他们仍然需要掌握游泳技能以应对关键时刻。*
> —福尔摩斯

在本章中，我们将主要使用原生平台的语言在原生层进行编程。等等，`React Native` 不是一个消除了所有原生开发需求的跨平台框架吗？这个说法对，也不对。的确，`React Native` 核心桥接了原生渲染系统，因此 UI 布局可以在 `JavaScript` 层完成，就像我们在前几章中所实现的那样。当我们的应用需要访问高级功能（例如地理定位）或需要专门的渲染系统（例如 SVG）时，原生层编程就开始发挥作用了。为此，`React Native` 提供了两种方式——`原生模块`和`原生组件`。大量的第三方项目已经创建了`原生模块`和`原生组件`，以满足大多数常用功能的需求。因此，在大多数情况下，我们只需将它们作为依赖项导入即可满足需求，而且是免费的。然而，对于 `React Native` 开发者来说，掌握一定程度的原生编程技能是理想的，以便应对尚未解决的、高度专业化的需求和挑战。在本章中，我们将通过在 `iOS` 和 `Android` 两个平台上全面审视和讨论原生编程，为你传授这项技术。

如前所述，`React Native` 为我们提供了两种访问底层原生系统的方式：`原生模块`和`原生组件`。`原生模块`向 `JavaScript` 层暴露函数，因此适用于与 UI 无关的功能。例如地理定位、文件下载和蓝牙。在正确初始化之后，`原生模块`暴露的函数可以像普通的 `JavaScript` 函数一样使用。另一方面，`原生组件`以`组件`的形式向 `JavaScript` 暴露 UI 元素，这些组件被集成到 `React` 的生命周期和渲染流程中。因此，它们更适合 UI 功能。例如视频播放器、缓存图片以及专门的渲染器（如 SVG 和 Lottie）。`原生模块`也可以借助外部事件（例如新的蓝牙连接或推送通知）主动向 `JavaScript` 层推送事件。

**注意**
在实践中，某些情况下`原生模块`和`原生组件`的界限并不那么清晰。以触觉反馈为例。在 `iOS` 上，触觉反馈是作为一个 API 方法暴露的；而在 `Android` 上，触觉反馈则附加到某个视图上以确定触觉位置。因此，为了适应平台差异，将该功能同时作为`原生模块`和`原生组件`暴露出来可能是合理的。

顾名思义，`原生模块`和`原生组件`是使用原生语言进行编程的。不可避免地，它们需要在 `iOS` 和 `Android` 上分别开发两次。因此，保持两个平台的接口一致至关重要，这样`原生模块`或`原生组件`才能以统一的方式在 `JavaScript` 层中使用。这意味着原生方法的签名和`原生组件`的`props`应该在两个平台上以完全相同的方式实现。在大多数情况下，这完全可以实现。但是，如果由于两个底层平台的实现不同而无法做到这一点，我们将需要在 `JavaScript` 层编写特定于平台的逻辑。我们称这种逻辑为“硬分叉”，它应该是我们的最后手段，并且应尽可能避免。

接下来，我们来看看如何编写`原生模块`和`原生组件`。在本章中，我们将分别使用 `Swift` 和 `Kotlin` 作为 **iOS** 和 **Android** 的主要编程语言。

## 4.1 原生模块

**原生模块**用于将原生 API 桥接到`JavaScript`层。这与 JNI 等跨语言通信技术非常相似。与之更接近的技术是`WebView`，它支持将原生 API 和对象注册为`JavaScript`函数和变量。

**注意**
`Cordova`和`Ionic`是基于`WebView`的`JavaScript`与原生通信能力实现的。

与其他跨语言通信一样，函数参数的原生类型需要映射到`JavaScript`类型。如果未能在桥接中传递正确的类型，就会引发异常，从而导致崩溃。在`JavaScript`层调用普通原生函数，技术上属于跨线程通信，因此是异步的。更具体地说，所有`JavaScript`代码都在一个`JavaScript`线程上运行，而**原生模块**则在另一个专用线程上运行。函数调用最终会被转换为通过线程间通信队列发送的消息。因此，在**原生模块**函数中直接操作 UI 或向 UI 控制器发送通知是不安全的。

**注意**
`Turbo module`通过在`JavaScript`线程上直接同步调用原生方法，提升了原生方法调用的性能。

**原生模块**的一个缺点是单例模式。正如你很快会看到的，所有**原生模块**在`iOS`和`Android`中都是单例的，这在设计模式方面远非理想。更具体地说，单例类存在固有的并发和生命周期问题，特别是在涉及异步操作以及设计为有状态的情况下。更具体地说，单例的状态很容易因不必要的重入调用和来自异步操作的重叠响应而变得混乱。因此，我们应该避免将**原生模块**用于桥接之外的其他目的。在设计你自己的**原生模块**时，建议避免在**原生模块**内部直接处理异步操作，并尽可能使**原生模块**保持无状态。如果异步操作和原生层状态不可避免，最好将其委托给其他能够处理更复杂逻辑和状态的模块或框架。

现在让我们看一些代码。我们需要创建一个**原生模块**类，并将其以及所有需要使用`React Native`运行时导出的方法注册。此**原生模块**将对`JavaScript`端可用，并且可以通过与平台无关的方式导入（如代码清单 4-1 所示）。

```
import { NativeModules } from 'react-native';
const { OurAwsomeNativeModule } = NativeModules;
```
代码清单 4-1：JavaScript 端的原生模块

再次强烈建议保持**原生模块**导出的函数签名一致。正是这种魔法，让使用**原生模块**的`JavaScript`逻辑能够实现完全跨平台。然而，由于平台的差异和特殊性，这可能会很棘手。我们将在实战中介绍一些实用的技术来贯彻这一原则。

### 4.1.1 iOS 原生模块

#### 4.1.1.1 设置

要创建**原生模块**，我们首先在`Xcode`中打开`React Native`项目（图 4-1）。项目文件（`.xcworkspace`）位于`ios/`子目录下。

![图 4-1](img/510729_1_En_4_Fig1_HTML.jpg)
图 4-1：在 Xcode 中打开 .xcworkspace

右键点击`iOS`项目根组，然后点击新建文件（图 4-2）。

![图 4-2](img/510729_1_En_4_Fig2_HTML.jpg)
图 4-2：向项目添加新的 Swift 文件

选择`Swift`，如前所述，它是`iOS`上的主要编程语言（图 4-3）。

![图 4-3](img/510729_1_En_4_Fig3_HTML.jpg)
图 4-3：添加 HelloWorldManager

然后我们将名称改为`HelloWorldManager`。这里，`xxxManager`是`iOS`和`Android`上**原生模块**的命名约定。

随后`Xcode`会弹出一个消息框，询问是否创建桥接头文件；选择“创建桥接头文件”（图 4-4）。

![图 4-4](img/510729_1_En_4_Fig4_HTML.jpg)
图 4-4：自动创建桥接头文件

然后`Xcode`会自动创建一个名为“`ProjectName-Bridging-Header`”的文件，并同时配置构建设置 → Objective-C Bridging Header。此配置项激活了桥接`Objective-C`到`Swift`的头文件。有了这个文件，`Swift`就可以使用用`Objective-C`编写的`React Native`核心中的类。

我们需要创建的最后一个文件是一个`Objective-C`文件，它负责创建`JavaScript`与用`Swift`编写的**原生模块**之间的桥接（图 4-5）。

![图 4-5](img/510729_1_En_4_Fig5_HTML.jpg)
图 4-5：向项目添加新的 Objective-C 文件

这次，我们将其命名为`HelloWorldManagerBridge`（图 4-6）。

![图 4-6](img/510729_1_En_4_Fig6_HTML.jpg)
图 4-6：添加 HelloWorldManagerBridge

简而言之，我们需要为**原生模块**创建三个文件：一个`Swift`文件（主要实现），一个用`Objective-C`编写的`JavaScript`桥接文件（负责将`Swift`实现通过`React Native`运行时注册到`JavaScript`层），以及一个由`Xcode`自动创建的`Objective-C`到`Swift`的桥接头文件（用于将`Objective-C`编写的类导出给`Swift`）。图 4-7 展示了这种关系。该架构同时适用于**原生模块**和**原生组件**。

![图 4-7](img/510729_1_En_4_Fig7_HTML.png)

图 4-7：JavaScript 与原生通信

> **注意**
>
> `React Native`核心是用纯`Objective-C`编写的。这种语言的动态特性对于注重性能和灵活性的框架代码至关重要。然而，`Swift`通过提供更好的代码质量和可读性，更适用于应用逻辑。为了权衡利弊，我们需要额外的桥接头文件，以便能够使用`Swift`来获得更好的效果。

### 4.1.1 iOS 原生模块

#### 4.1.1.2 实现原生模块

首先，我们来看 Swift 中原生模块的主要逻辑（列表 4-1a）。

1.  要将 Swift 类导出到 Objective-C，我们需要将类继承自 `NSObject`，并使用 `@objc` 修饰。
2.  要将 Swift 函数导出到 Objective-C，我们需要使用 `@objc`。

```swift
@objc(HelloWorldManager) // -------------------------------> 1)
class HelloWorldManager: NSObject { // --------------------> 1)
    @objc(hello) // -----------------------------------------> 2)
    func hello() -> Void {
        print("Hello World!")
    }
}
```
列表 4-1a `HelloWorldManager.swift`

接着，我们来看 JavaScript 桥接层（列表 4-2）。

1.  使用宏 `RCT_EXTERN_MODULE` 将类导出到 JavaScript。
2.  使用宏 `RCT_EXTERN_METHOD` 将函数导出到 JavaScript。

```objc
#import <React/RCTBridgeModule.h>

@interface RCT_EXTERN_MODULE(HelloWorldManager, NSObject) // > 1)
RCT_EXTERN_METHOD(hello) // -------------------------------> 2)
@end
```
列表 4-2 `HelloWorldManagerBridge.m`

接下来，让我们看看 Android 上的原生模块是什么样的。

#### 4.1.1.3 异步调用

本节讨论的原生方法调用都是异步的。因此，当调用完成时，我们需要一种通信返回（结果）的方式。一种方式是回调。通过传入一个类型为 `RCTResponseSenderBlock` 的参数，我们可以在操作完成时在原生层调用这个回调。`RCTResponseSenderBlock` 接收一个字符串数组作为其参数。这个数组将被按顺序转换为 JavaScript 层回调的参数。根据经验法则，回调的第一个参数用于填充本次调用的错误，其中空字符串表示成功。参见列表 4-3。

```swift
RCT_EXTERN_METHOD(someWork:(RCTResponseSenderBlock *) cb)
...
@objc(someWork:)
func someWork(_ cb: RCTResponseSenderBlock) -> Void {
    print("Done some work")
    cb(["", "result data"])
}
```
列表 4-3 使用回调完成原生方法调用

回调难以管理，尤其是在深度嵌套时。这种情况通常被称为回调地狱。Promise 被认为是一种更优雅的方式。要使原生方法兼容 Promise 链（或其 `await` 对应物），我们需要将 `RCTPromiseResolveBlock` 和 `RCTPromiseRejectBlock` 作为最后两个参数传递。列表 4-4 给出了这种转换的实现。我们将在第 5 章详细讨论 promise 和 await。

```swift
RCT_EXTERN_METHOD(someWork:(RCTPromiseResolveBlock *) resolve
                  rejecter:(RCTPromiseRejectBlock *) reject)
...
@objc(someWorkWithPromise:rejecter:)
func someWorkWithPromise(_ resolve: RCTPromiseResolveBlock, rejecter reject: RCTPromiseRejectBlock) -> Void {
    print("Done some work")
    resolve(["result data"])
}
```
列表 4-4 使原生方法兼容 Promise

并且确保这两个方法都在桥接层中注册了（列表 4-5）。

```objc
RCT_EXTERN_METHOD(someWork:(RCTResponseSenderBlock *) cb)
RCT_EXTERN_METHOD(
    someWorkWithPromise:(RCTPromiseResolveBlock *) resolve
    rejecter:(RCTPromiseRejectBlock *) reject)
```
列表 4-5 使原生方法可通过桥接层使用

> **注意**
>
> 请尽量使方法名对桥接层明确。请避免重载方法，这会使桥接层混淆，并在方法被调用时给出未定义的错误。

### 4.1.2 Android 原生模块

现在让我们实现 `HelloWorldManager` 的 Android 版本。

#### 4.1.2.1 设置

首先，我们在 Android Studio 中打开 Android 项目。子目录是 `android`（图 4-8）。

![](img/510729_1_En_4_Fig8_HTML.jpg)

图 4-8 在 Android Studio 中打开 Android 项目

接下来，在项目下右键点击源代码目录；选择新建 `Kotlin Class/File`（图 4-9）。

![](img/510729_1_En_4_Fig9_HTML.jpg)

图 4-9 创建一个新的 Kotlin 类

同样地，我们将类名输入为 `HelloWorldManager`（图 4-10）。

![](img/510729_1_En_4_Fig10_HTML.jpg)

图 4-10 添加 HelloWorldManager

接下来，我们创建一个包类，用于注册所有原生模块。这个包类是 Android 特有的。我们将包命名为 `MomendCardPackage`（图 4-11）。

![](img/510729_1_En_4_Fig11_HTML.jpg)

图 4-11 添加 ManyfacePackage

#### 4.1.2.2 实现原生模块

首先，我们需要将模块导出到 JavaScript 层。这与 iOS 中 `RCT_EXTERN_MODULE` 宏的步骤相同（列表 4-6）。

```kotlin
override fun getName(): String {
    return "HelloWorldManager"
}
```
列表 4-6 将模块导出到 JavaScript 层

接下来，我们可以继续实现像 iOS 中那样的 `hello` 方法（列表 4-7）。

```kotlin
@ReactMethod
fun hello() {
    Log.d("HelloWorldManager", "Hello World!")
}
```
列表 4-7 实现 `hello()`

#### 4.1.2.3 注册原生模块

接下来，我们需要将新创建的原生模块注册到 `ManyfacePackage` 中，然后将 `ManyfacePackage` 注册到应用程序中（列表 4-8 和 4-9）。

1.  我们为 `createViewManagers` 返回一个空列表。该列表将在 4.2.2 节中很快被填充。
2.  `createNativeModules` 是用于注册原生模块的方法。
3.  我们实例化原生模块 `HelloWorldManager` 并将其添加到列表中。

```kotlin
class ManyfacePackage : ReactPackage {
    override fun createViewManagers( // ---------------------> 1)
        reactContext: ReactApplicationContext
    ): MutableList<ViewManager<out View, out ViewManager.CreateParams>> {
        return mutableListOf()
    }

    override fun createNativeModules( // --------------------> 2)
        reactContext: ReactApplicationContext
    ): MutableList<NativeModule> {
        return mutableListOf(HelloWorldManager(reactContext)) // > 3)
    }
}
```
列表 4-8 将原生模块注册到 `ManyfacePackage`

```kotlin
// 在 MainApplication 或类似位置
...
override fun getPackages(): List<ReactPackage> {
    return listOf(
        MainReactPackage(),
        ManyfacePackage() // 注册我们的包
    )
}
```

val packages = `PackageList(this).packages`

packages.add(`ManyfacePackage()`)

return packages

}

...

列表 4-9

将 `ManyfacePackage` 注册到应用程序

#### 4.1.2.4 异步调用

与 iOS（章节 4.1.1.3）相同，我们可以使用回调或 `Promise` 来解决异步原生调用。首先，让我们通过实现 `someWork()` 的 Android 对应版本来看看如何使用回调（列表 4-10）。

```kotlin
@ReactMethod
fun someWork(cb: Callback) {
    Log.d("HelloWorldManager", "Done some work");
    cb.invoke("", "success")
}
```

列表 4-10

使用回调完成原生方法调用（Android 版本）

接下来是使用 `Promise` 的方法（列表 4-11）。

```kotlin
@ReactMethod
fun someWorkWithPromise(promise: Promise) {
    Log.d("HelloWorldManager", "Done some work");
    promise.resolve("result data")
}
```

列表 4-11

使原生方法兼容 `Promise`（Android 版本）

### 4.1.3 在 JavaScript 中使用原生模块

由于我们特意使从 **iOS** 和 **Android** 导出的方法签名保持一致，因此可以按照清单 4-12 所示的方式，统一调用这些方法。

1.  原生模块的名称将与 Swift 中的类名相同。这由 `RCT_EXTERN_MODULE` 宏来保证。
2.  这将调用相同方法的 **Swift** 实现。
3.  回调参数可以是箭头函数的形式，也可以是普通的 **JavaScript** 函数形式。
4.  如前所述，原生方法可以被设计为普通 `Promise` 链的一部分。

```javascript
import { ..., NativeModules } from 'react-native';

const HelloWorld = NativeModules.HelloWorldManager; // ----> 1)

HelloWorld.hello(); // ------------------------------------> 2)

NativeModules.HelloWorldManager.someWork((err, res) => { // -> 3)
  console.log('Result of the callback:' + res);
});

NativeModules.HelloWorldManager.someWorkWithPromise() // --> 4)
.then((res) => {
  console.log('Result of the promise:' + res);
});
```

**清单 4-12** 在 JavaScript 中使用原生模块

### 4.1.4 关键要点

在本节中，我们探讨了如何实现将原生方法导出到 **JavaScript** 层的原生模块。我们首先列出了为构建一个功能完备的原生模块，**iOS** 和 **Android** 所需的文件。然后，我们制作了一个虚拟的原生模块，以演示具体如何从两个平台暴露方法。最后，我们讨论了原生方法调用的异步特性。尽管我们同时采用了回调和 `Promise` 两种方式来实现异步方法调用，但在实践中 `Promise` 始终是首选方法。

我们还整理了创建**原生模块**所需文件的检查清单如下：

**iOS**

```
HelloWorldManager.swift
ProjectName-Bridging-Header.h
HelloWorldManagerBridge.m
```

**Android**

```
HelloWorldManager.kt
MomendCardPackage.kt
```

## 4.2 原生组件

涉及 UI 的**原生组件**比**原生模块**更复杂。**原生组件**将现有的原生 UI 元素转化为普通的**组件**。例如，你可能希望将系统 AirPlay 按钮暴露给 **JavaScript** 层。对于希望将 **React Native** 集成到现有应用的团队来说，将经过实战检验的现有原生 UI 元素以**原生组件**的形式暴露出来，以便复用现有成果，也是一个很好的实践。

**原生组件**也是 **React Native** 社区创建各种第三方库所采用的技术。其中一些库是其特定任务的首选组件。`react-native-fast-image` 是目前基于 `SDWebImage` 和 `Glide` 的最佳图片缓存库；`react-native-video` 是最常用的视频库；而 `react-native-vector-icons` 允许在移动应用中使用矢量图标，这极大地提升了开发速度，尤其在概念验证阶段。有了这些库，在大多数情况下，你无需深入原生层，因为工作已经为你完成了。

从技术上讲，**原生组件**由两部分组成：一个**视图管理器**和一个自定义原生视图。**视图管理器**充当**原生组件**的代理。它定义了 **props** 和方法，并代表原生视图将它们暴露给 **JavaScript** 层。**JavaScript** 层只能通过对应的**视图管理器**来访问原生视图。在正确导出后，**原生组件**与普通**组件**无异；它们可以被设置背景色和边框半径，并通过 **flexbox** 融入布局中。它们也可以被分配**子元素**，这些子元素会作为该**组件**底层原生视图的子视图填充进来。

自定义视图（例如背景色）的布局和其他样式由 **React Native** 管理。值得注意的是，**视图管理器**返回的原生视图仅仅是一个蓝图，并不是实际渲染的视图。![](img/510729_1_En_4_Figk_HTML.gif) 因此，请避免保留**原生视图**的引用以进行后续操作。同样地，为原生视图附加手势处理器也是没有意义的。![](img/510729_1_En_4_Figs_HTML.gif) 请使用 **react 标签**（章节 4.3.2）来获取正确的**组件**实例以进行此类操作。

最后，**视图管理器**不能与**原生模块**互换使用。例如，![](img/510729_1_En_4_Figl_HTML.gif) 在 **iOS** 上，**视图管理器**不能用于发送事件（章节 4.3.1），而在 **Android** 上，**视图管理器**不能暴露原生方法。

### 4.2.1 iOS 原生组件

#### 4.2.1.1 设置

**原生组件**所需的文件与**原生模块**相似。首先，我们需要一个能将视图导出到 **JavaScript** 层的管理器。同样，右键点击项目根组，选择新建文件。这次，将其名称更改为 `HelloViewManager` **Swift**（图 4-12）。

![](img/510729_1_En_4_Fig12_HTML.jpg)

**图 4-12** 添加 `HelloViewManager`

我们省略了 **Objective-C** 到 **Swift** 的桥接文件，因为在创建原生模块时已经创建过了。接下来，我们继续为管理器创建必须使用 **Objective-C** 编写的 **JavaScript** 桥接文件。

这一次，文件名应为 `HelloViewManagerBridge`（图 4-13）。

![](img/510729_1_En_4_Fig13_HTML.jpg)

**图 4-13** 添加 `HelloViewManagerBridge`

与**原生模块**类似，我们需要三个文件来实现一个**原生组件**：一个 **Swift** 实现文件和两个桥接头文件。

#### 4.2.1.2 实现视图管理器

与往常一样，首先，我们来看一下 `HelloViewManager` 在 **Swift** 中的主要逻辑（清单 4-13）。

1.  继承 `RCTViewManager`。
2.  重写其 `view()` 方法。
3.  使用视图管理器创建一个自定义视图。

**注意：** 虽然在 `view()` 中直接返回一个库的原生视图看似诱人，但这会*在跨平台上下文中引起混乱*。这是因为原生视图在不同平台上总是有不同的接口（即属性和方法）。因此，在 **iOS** 上，最佳实践是始终将自定义原生视图与视图管理器一起创建，作为另一层抽象，从而保持与 **JavaScript** 层的接口一致。我们将在第 4.2.1.3 节中很快看到这一点。

```swift
@objc(HelloViewManager)
class HelloViewManager: RCTViewManager { // ---------------> 1)
    @objc(view)
```

# 4.2 原生组件

## 4.2.1 iOS 原生组件

### 4.2.1.1 设置

```swift
override func view() -> UIView { // ---------------------> 2)
    return UIView() // ------------------------------------> 3)
    let view = HelloView()
    view.backgroundColor = UIColor.purple
    return view
}
}

class HelloView: UIView { // ------------------------------> 3)
}
```

*清单 4-13*
*HelloViewManager.swift*

直接编译上述源代码会报错，提示 `RCTViewManager` 在 Swift 领域中不存在。这里再次需要用到 Objective-C 到 Swift 的桥接头文件（`ProjectName-Bridging-Header`）。我们需要将清单 4-14 中所示的代码行添加到桥接头文件中，以将所需的 React Native 类（`RCTViewManager`）暴露给 Swift。

```objectivec
#import <React/RCTViewManager.h>
```

*清单 4-14*
*将 `RCTViewManager` 暴露给 Swift*

最后，我们在 `HelloViewManagerBridge` 中将该组件桥接到 JavaScript 层（清单 4-15）。

1. 这里，我们需要将模块导出为 `RCTViewManager`。

```objectivec
#import <React/RCTBridgeModule.h>
#import <React/RCTViewManager.h>

@interface RCT_EXTERN_MODULE(HelloViewManager, RCTViewManager)//1)
@end
```

*清单 4-15*
*HelloViewManagerBridge.m*

### 4.2.1.3 视图属性

视图管理器负责将原生视图的视图属性导出到 JavaScript 层。更具体地说，通过宏 `RCT_EXPORT_VIEW_PROPERTY` 使属性对 JavaScript 层可用。导出后，原生视图的属性可以像普通的 prop 一样传入值。最后，导出的 prop 名称与相应视图属性的名称相同。

现在，我们对视图管理器稍作修改，将一个名为 `bgColor` 的视图属性暴露给 JavaScript 层（清单 4-16）。

```objectivec
@interface RCT_EXTERN_MODULE(HelloViewManager, RCTViewManager)
RCT_EXPORT_VIEW_PROPERTY(bgColor, int) // -----------------> 1)
@end
```

*清单 4-16*
*在视图管理器中导出视图属性*

接下来，我们创建一个自定义的原生视图来响应属性的变化（清单 4-17）。

1. 这里，我们将 `bgColor` 导出为 `int` 而不是 `UIColor`，以便使接口与 Android 保持一致。你将在本书中反复看到，通过寻找共同因素来保持接口一致是跨平台上下文中的良好实践。
2. 因此，我们需要另一个原生方法将 `int` 转换为 `UIColor`。从结构上看，它从 int 值的不同部分提取 RGB 值，并将它们分配给 `UIColor`。但目前，我们不需要理解其实现细节。
3. 最后，我们可以使用前面的方法将 `int` 类型的视图属性转换为 `backgroundColor` 所需的 `UIColor`。

```swift
...

class HelloView: UIView {
    func setBgColor (color: int) { // -----------------------> 1)
        self.backgroundColor = UIColorFromInt(color) //--------> 3)
    }

    func UIColorFromInt(_ rgbValue: Int) -> UIColor { // ----> 2)
        let red =   CGFloat((rgbValue & 0xFF0000) >> 16) / 0xFF
        let green = CGFloat((rgbValue & 0x00FF00) >> 8) / 0xFF
        let blue =  CGFloat(rgbValue & 0x0000FF) / 0xFF
        let alpha = CGFloat(1.0)
        return UIColor(red: red,
                       green: green,
                       blue: blue,
                       alpha: alpha)
    }
}
```

*清单 4-17*
*在原生视图中导出视图属性*

**注意：** 导出后，原生视图会被 React Native 运行时转换为一个普通的组件。因此，背景颜色可以通过 style props 来设置。所以这里的 `bgColor` 仅用于演示目的。实践中，我们不需要为背景颜色导出一个独立的视图属性。

如前所述，设计一个具有相同属性的自定义原生视图，始终比直接导出原始的原生视图更可取。这对于为不同平台提供统一的 JavaScript 接口至关重要。一个例子是 AirPlay 和 Chromecast。这两个原生视图的属性完全不同。在我们的示例中，我们使用一个包裹视图来调和这些差异。另一种方法是使用 `RCT_REMAP_VIEW_PROPERTY` 宏来实现相同的目的。

视图属性中有一个特殊类型是回调。导出后，此属性接受一个 JavaScript 函数或闭包作为输入的 props。然后，该回调存储在原生视图中，并在满足特定条件时被调用。例如，一个视频原生视图可能需要通知 JavaScript 层的消费者发生异常。我们可以使用 `RCTBubblingEventBlock`（而非原生模块中使用的 `RCTResponseSenderBlock`）作为属性类型，使该属性可调用。

## 4.2.2 Android 原生组件

### 4.2.2.1 设置

Android 上的原生组件所需的文件与原生模块类似。这里，我们只需要为视图管理器额外添加一个文件 `HelloViewManager.kt`。我们可以复用之前创建的 `ManyfacePackage.kt` 来注册视图管理器（图 4-14）。

*图 4-14*
*添加 HelloViewManager*

### 4.2.2.2 实现视图管理器

`view manager`的实现方式与 iOS 中有很大不同，但关键点是一致的。回顾一下，我们需要：（1）将一个已命名的模块导出到 JavaScript 层，（2）为统一 API 创建一个自定义`native view`，（3）在`view manager`中实例化`native view`。参见代码清单 4-18。

**注意**

我们创建了一个与 iOS 中相同的自定义`native view`，以使这两个示例更具可比性。然而，在实际操作中并不容易实现。如果遇到这种情况，我们可以在视图属性的设置器上添加抽象层来保持 API 的统一。

```kotlin
class HelloViewManager: SimpleViewManager() {
    companion object {
        val REACT_CLASS = "HelloView" // ---------------------> 1)
    }

    var mCallerContext: ReactApplicationContext? = null

    fun HelloViewManager(reactContext: ReactApplicationContext?) {
        mCallerContext = reactContext
    }

    override fun getName(): String { // --------------------> 1)
        return REACT_CLASS
    }

    override fun createViewInstance( // --------------------> 3)
        reactContext:ThemedReactContext
    ): HelloView {
        return HelloView(mCallerContext)
    }
}

class HelloView: View { // -------------------------------> 2)
    constructor(context: ReactApplicationContext?): super(context)
    {
    }
}
```

代码清单 4-18
HelloViewManager.kt (Android 版本)

与`native module`类似，我们还需要在`ManyfacePackage`中注册`native component`。这一次，我们在`ManyfacePackage`中填充由`createViewManagers`返回的列表（代码清单 4-19）。

```kotlin
override fun createViewManagers(
    reactContext: ReactApplicationContext
): MutableList<ViewManager<out View, out ReactShadowNode<*>>> {
    return mutableListOf(HelloViewManager(reactContext))
}
```

代码清单 4-19 注册原生组件

我们已经将`ManyfacePackage`注册到`MainApplication`中，因此这里可以省略此步骤。

**注意**

这里我们需要将模板变量`View`和`ReactShadowNode`声明为`out`。因此，`ViewManager<out View, out ReactShadowNode<*>>`可以兼容返回的`SimpleViewManager<HelloView>`。

#### 4.2.2.3 视图属性

接下来，我们为 Android 版本的`HelloView`导出相同的`bgColor`属性。首先，在`view manager`中，我们导出`view property`并为其分配设置器（代码清单 4-20）。

```kotlin
@ReactProp(name = "bgColor")
fun setBgColor(view: HelloView, color: Int) {
    view.setBgColor(color)
}
```

代码清单 4-20 在视图管理器中导出视图属性 (Android)

接着，我们在自定义原生视图中实现`setBgColor`（代码清单 4-21）。

```kotlin
class HelloView: View {
    constructor(context: ReactApplicationContext?): super(context) {}
    public fun setBgColor(color: Int) {
        this.setBackgroundColor(color)
    }
}
```

代码清单 4-21 在原生视图中导出视图属性 (Android)

与 iOS 不同，我们不能简单地将类型指定为`Callback`来在 Android 上创建回调`view property`。相反，我们需要使用事件系统来模拟回调（第 4.3.1 节）。例如，如果我们要实现一个`onComplete`回调视图属性，就需要在`view manager`中定义一个同名的**事件**（代码清单 4-22）。

1.  这是事件名称，将在原生层用于调用回调`view property`。
2.  这是与事件名称映射的视图属性名称。

```kotlin
override fun getExportedCustomBubblingEventTypeConstants() =
    mapOf(
        "onChange" to // —------------------------------------> 2)
            mapOf(
                "phasedRegistrationNames" to // —----------------> 1)
                    mapOf("bubbled" to "onChange")
            )
    )
```

代码清单 4-22 原生视图中的回调视图属性 (Android)

通过这样的设置，原生端可以使用代码清单 4-23 中的代码来调用回调`view property`。

1.  这是在步骤 1 中注册的事件名称。
2.  这里我们也可以放置该回调的参数。
3.  调用 JavaScript 层的`receiveEvent`，意味着从原生层发送事件。

```kotlin
val event: WritableMap = Arguments.createMap()
event.putString("data ", "Data content") // --------------> 4)
reactContext?.getJSModule(
    RCTEventEmitter::class.java
)?.receiveEvent( // --------------------------------------> 5)
    id,
    " onChange", // ----------------------------------------> 3)
    event
)
```

代码清单 4-23 调用回调视图属性 (Android)

如前所述，我们将在 4.5 节实现视频`native component`时利用回调`view property`。届时会看到一些真实可用的代码。

### 4.2.3 在 JavaScript 中使用原生组件

让我们看看我们创建的原生组件如何在 JavaScript 层中使用。接下来看看它的使用方式。

#### 4.2.3.1 简单方法

`requireNativeComponent`是 React Native 提供的用于“导入”原生组件的方法。`requireNativeComponent`的返回值是一个普通的`component`，可以直接在`render()`方法中使用。参见代码清单 4-24。

1.  直接从原生组件导入。
2.  这里我们使用`processColor`将 CSS 样式颜色值转换为视图属性定义的`int`类型。

```javascript
import { requireNativeComponent } from 'react-native';

let HelloView = requireNativeComponent('HelloView'); // --> 1)

const App: () => React$Node = () => {
  return (
    <HelloView
      bgColor={processColor('#ff0000')} // --> 2)
      style={{width: '100%', height: 50}}
    />
  );
};

export default App;
```

代码清单 4-24 修改后的 App.js 版本

#### 4.2.3.2 正确方法：在 JavaScript 层进行抽象

然而在实践中，直接在用户组件中使用`requireNativeComponent`会在调试时造成混淆。更具体地说，在启用*快速刷新*的情况下，每当用户代码发生变化时都会调用`requireNativeComponent`，最终会导致“试图注册两个同名视图”的错误。

为了缓解这个问题，更好的做法是将原生组件封装在单独的文件中，该文件在正常创建后通常不会被修改。

这个封装层还可以作为另一层抽象，必要时能够消除两个移动平台之间潜在的区别（代码清单 4-25）。

```javascript
import React from 'react';
import { requireNativeComponent } from 'react-native';

let HelloView = requireNativeComponent('HelloView');

export default HelloView;
```

代码清单 4-25 封装在单独文件中的原生组件

然后视图可以像之前一样使用。唯一的区别是组件应该从该文件中导入（代码清单 4-26）。

```javascript
// 之前
let HelloView = requireNativeComponent('HelloView');

// 之后
import HelloView from './HellowView';
```

代码清单 4-26 从独立文件中导入

### 4.2.4 原生组件的子组件

**原生组件**也可以添加**子组件**（清单 4-27）。

1.  我们使用 `bgColor` 为**容器**组件染色，使其在视图检查器中更突出。
2.  我们向**容器**（本质上是**原生组件**）添加三个**子组件**。

```jsx
<HelloView
  bgColor={processColor('#ff0000')} // 1)
  style={{width: '100%', height: 200}}
>
  <Text>Child 1</Text>
  <Text>Child 2</Text>
  <Text>Child 3</Text> // --> 2)
</HelloView>
```

清单 4-27 带有子组件的原生组件

# 4.2.5 关键要点

在本节中，我们探讨了**原生组件**。每个**原生组件**的核心是**视图管理器**。我们了解到，一个**视图管理器**需要三个关键步骤才能完全发挥作用：(1) 声明一个要导出的名称，(2) 声明一个自定义原生视图，以及 (3) 实例化并返回该**原生视图**。此外，我们可以定义在 `JavaScript` 层使用的**视图属性**。

我们还了解了自定义原生视图如何与其他普通**组件**互换使用；它们可以作为**子组件**嵌套在**组件**内，反之亦然。此外，要在 `Android` 上享受这一便利，我们需要使用 `ViewGroup` 和 `ViewGroupManager`。值得再次指出的是，为了与 `React Native` 内置**组件**保持一致，`ViewGroup` 和 `ViewGroupManager` 始终是更优的选择。

表 4-1 提供了一个在两个平台上实现**原生组件**的快速总结。

**表 4-1**：原生组件总结

| | iOS | Android |
|---|---|---|
| 导出模块名称 | `RCT_EXTERN_MODULE` | `override fun getName(): String` |
| 自定义原生视图 | `extends UIView` | `extends View` |
| 实例化 | `override func view() -> UIView` | `Override fun createViewInstance( reactContext: ThemedReactContext): View` |
| 视图属性 | `RCT_EXPORT_VIEW_PROPERTY` | `@ReactProp` |
| 回调视图属性 | `RCTResponseSenderBlock` | `getExportedCustomBubblingEventTypeConstants` |
| 作为容器使用 | `天然支持` | `extends ViewGroupManager` |

我们已经讨论了**原生模块**和**原生组件**中的所有基础知识。接下来，让我们来看一些高级技术。

# 4.3 高级技术

## 4.3.1 事件

我们在前面章节中看到的 `JavaScript` 到原生的通信都是从 `JavaScript` 层发起的请求，或者说是“拉取”。**事件**允许从**原生模块**向 `JavaScript` 层进行“推送”。还有其他方式，例如保留的回调和设置属性，**原生模块**可以通过它们主动向 `JavaScript` 层发送更新。例如，一个**原生模块**可以保留一个回调参数，并在感兴趣的事件发生时调用它。尽管如此，使用显式事件是最直观的方式。

**注意：** 如第 3 章所述，`JavaScript` 与原生之间的频繁通信（例如逐帧通信）远非理想情况，应始终避免。同样的原则也适用于回调 **props**（第 4.2.1.3 节和第 4.2.2.3 节），它们实际上是从**原生组件**“推送”事件。快速提醒一下，对于此类场景，我们应求助于原生间的通信。

### 4.3.1.1 从 iOS 发送事件

如前所述，只有**原生模块**可以向 `JavaScript` 层发送事件。在 `iOS` 上，**原生模块**需要继承 `RCTEventEmitter`。**原生组件**无法发送事件，因为它必须继承 `RCTViewManager`。

要发送事件到 `JavaScript` 层，**原生模块**调用从基类 `RCTEventEmitter` 继承的 `[self sendEventWithName:body:]` 方法。接下来，让我们修改 `HelloWorldManager`，使其回传一个事件（清单 4-29）。

1.  `RCTEventEmitter` 是一个特殊的原生模块，可以发出事件。
2.  我们在原生方法的末尾发送该事件。
3.  我们将事件命名为 `HELLO_EVENT`。`JavaScript` 层可以反过来使用此标识符为该事件注册监听器。
4.  我们还提供了一些有效载荷作为事件体。

```swift
@objc(HelloWorldManager)
class HelloWorldManager: RCTEventEmitter { // -------------> 1)
    @objc(hello)
    func hello() -> Void {
        print("Hello World")
        self.sendEvent( // ------------------------------------> 2)
            withName: "HELLO_EVENT", // -------------------------> 3)
            body: ["data": "hello() got called"] // -------------> 4)
        )
    }
    ...
}
```

清单 4-29
在 `hello()` 中发送事件

在 `iOS` 上，**子组件**会作为子视图添加。这一有用的特性可以通过自定义的**原生组件**，为任何普通**组件**实现渐变、遮罩等高级视觉效果（图 4-15）。

![img/510729_1_En_4_Fig15_HTML.jpg](img/510729_1_En_4_Fig15_HTML.jpg)

图 4-15
带有子视图的原生视图

在 `Android` 上，我们需要调整**视图管理器**以支持**原生组件**下的**子组件**。这是因为 `Android` 区分了 `View` 和 `ViewGroup`，只有后者才能包含子视图。以下是新版**视图管理器**为了支持**子组件**而呈现的样子（清单 4-28）。

1.  视图管理器需要继承自 `ViewGroupManager` 而非 `SimpleViewManager`。
2.  **自定义原生视图**需要继承自 `ViewGroup`。
3.  **自定义原生视图**需要重写 `ViewGroup` 的 `onLayout` 方法。对于此方法我们无需进行任何操作，因为 `React Native` 会为我们处理所有布局。

```kotlin
class HelloViewManager: ViewGroupManager { // --> 1)
    companion object {
        val REACT_CLASS = "HelloView"
    }
    var mCallerContext: ReactApplicationContext? = null
    constructor(reactContext: ReactApplicationContext?):
        super() {
            mCallerContext = reactContext
        }
    override fun getName(): String {
        return REACT_CLASS
    }
    override fun createViewInstance(
        reactContext: ThemedReactContext
    ): HelloView {
        return HelloView(mCallerContext)
    }
    @ReactProp(name = "bgColor")
    fun setBgColor(view: HelloView, @ColorInt color: Int) {
        view.setBgColor(color)
    }
}
class HelloView: ViewGroup { // ---------------------------> 2)
    constructor(context: ReactApplicationContext?):
        super(context)
    {}
    override fun onLayout(changed: Boolean, // ----------------> 3)
        l: Int,
        t: Int,
        r: Int,
        b: Int) {
    }
    public fun setBgColor(@ColorInt color: Int) {
        this.setBackgroundColor(color)
    }
}
```

清单 4-28
支持 `ViewGroup`

**注意：** 请始终优先考虑使用 `ViewGroupManager` 而非 `SimpleViewManager`，因为让**组件**能够作为**容器**使用通常是更优的选择。在实践中，由于 `Android` 上某些内置视图派生自 `View` 或 `SurfaceView`，这并不总是可行的。在这种情况下，如果需要该组件作为**容器**，我们可以在 `JavaScript` 中设计一个包装**组件**（第 4.2.3.2 节）。

这样，我们就能实现与 `iOS` 相同的视图层级结构（图 4-16）。

![img/510729_1_En_4_Fig16_HTML.jpg](img/510729_1_En_4_Fig16_HTML.jpg)

图 4-16
带有子视图的原生视图（Android 版本）

#### 4.3.1.2 从 Android 发送事件

在 `Android` 上，我们使用类似的方法向 `JavaScript` 层发送事件。我们可以使用下面这行代码从任何地方发送事件，并且它不需要原生模块继承自特定的超类。

接下来，我们像 `iOS` 上一样修改 `hello()` 方法的 `Android` 版本（列表 4-30）。

1.  构造事件的参数。这相当于 `iOS` 端的事件体。
2.  像在 `iOS` 上一样指定事件名称 `HELLO_EVENT`。并将之前构造的参数作为负载传递进去。这一行可以在任何地方用于从原生端发送事件。

```kotlin
@ReactMethod
fun hello() {
    Log.d("HelloWorldManager", "Hello World");
    val params = Arguments.createMap() // -------------------> 1)
    params.putString("data", "hello() got called")
    mCallerContext?.getJSModule(
        DeviceEventManagerModule.RCTDeviceEventEmitter::class.java
    )?.emit("HELLO_EVENT", params) // -----------------------> 2)
}
```
*列表 4-30：在 `hello()` 中发送事件（Android 版本）*

#### 4.3.1.3 在 JavaScript 中接收事件

为了在 `JavaScript` 层接收事件，我们需要从**原生模块**实例化一个 `NativeEventEmitter`。并使用感兴趣的事件名称注册一个回调（列表 4-31）。

1.  这里，我们基于 `HelloWorldManager` 实例化一个 `NativeEventEmitter`。
2.  然后我们为 `HELLO_EVENT` 向 `NativeEventEmitter` 添加一个监听器。
3.  当事件到达时，我们处理事件负载。

```javascript
const receiver = new NativeEventEmitter(NativeModules.HelloWorldManager); // ---> 1)
receiver.addListener('HELLO_EVENT', (params) => { // ------> 2)
    if (params['data'] !== undefined) { // ------------------> 3)
        console.log("received event from native: " + params['data']);
    }
})
```
*列表 4-31：在 JavaScript 层接收事件*

这里，`HELLO_EVENT` 和 `params` 分别是 `iOS` 和 `Android` 上 `[self sendEventWithName:body:]` 和 `emit()` 方法的第一个和第二个参数。

### 4.3.2 React 标签

如前所述，**原生组件**返回的视图并非渲染后的 `UIView`。虽然很诱人尝试用**原生组件**实例变量持有 `UIView` 实例，但无论是改变其属性还是对其进行操作（例如，更改其背景颜色）都是徒劳的。为了操作实际的 `UIView` 实例，我们必须借助于 **React 标签**，它是 `React Native` 运行时分配的唯一标识符，用于标识特定的 `UIView`。我们需要先获取一个 **React 引用**，然后才能获取 **React 标签**。那么我们就从这里开始。

#### 4.3.2.1 React 引用

**React** 的美妙之处在于它广泛采用了组合模式以及与**组件**交互的统一方式。然而，在极少数情况下，我们需要回归到传统的*面向对象*范式并调用实例方法。其中一个例子是 `ScrollView.scrollTo()`。

由于**组件**的实例化和生命周期由 `React Native` 管理，直接获取其引用并不简单。但我们可以通过在 `render()` 方法中使用 `ref`（一个特殊的**回调属性**）从 **VDOM 树**中检索到**组件**实例。

> **注意：** *函数式组件*不支持 **ref**。

在我们深入了解之前，先以 `ScrollView` 为例。列表 4-32 演示了如何检索 `ScrollView` 的 **React 引用**。

```jsx
<ScrollView ref={(ref) => {
    this._scrollViewRef = findNodeHandle(ref)
}}>
```
*列表 4-32：检索引用*

然后，`scrollTo()` 就可以像列表 4-33 中那样使用了。

```javascript
this._scrollViewRef.scrollTo({ x: 0, y: 0, animated: true });
```
*列表 4-33：调用 ScrollView 的实例方法*

`ScrollView` 是一个内置**组件**。最终，`scrollTo()` 需要调用原生函数来完成该操作。这一步被封装在 `ScrollView` 内部，其底层采用了一种称为 **React 标签**的技术来实现。

> **注意：** 有时，一个**组件**被包裹在多层**HOC**（高阶组件）中。这会使 **React 标签**的获取变得模糊，因为使用者获得的 ref 将是 **HOC** 的 **React 引用**，而不是语义上正在使用的真实组件。这个问题可以通过**引用转发**来解决，我们将在第 4.5.3.4 节中应用此方法。

#### 4.3.2.2 React 标签

在原生层，组件实例以具体的 `UIView` 形式存在。同样，原生视图的实例化和生命周期由 `React Native` 管理。如代码清单 4-34 所示，本次我们使用 `react tag`（一个与特定 `UIView` 关联的唯一标识符）来获取实例。在 JavaScript 层，可以通过 `findNodeHandle` 传入上一节获取的 `react ref` 来检索 `react tag`。

```javascript
import { NativeModules, findNodeHandle } from 'react-native'
// ...
<SomeComponent ref={(ref) => {
    this._viewTag = findNodeHandle(ref)
}}>
```
*代码清单 4-34：获取 react 标签*

现在，在原生 `view manager`（或 `native module`）中，我们可以使用此 `react tag` 来检索 `UIView` 实例以进行进一步操作。代码清单 4-35 至 4-37 给出了 `iOS` 上的实现。

1.  使用 `[RCTUIManager addUIBlock]` 在主线程上执行逻辑。
2.  从存储所有正在使用 `UIView` 的 `viewRegistry` 中检索 `UIView`。
3.  对 `UIView` 执行 UI 操作，例如设置其背景颜色。

```swift
@objc(setBlue:)
func setBlue(_ reactTag: Int) {
    self.bridge.uiManager.addUIBlock({ // -------------------> 1)
        (uiManager: RCTUIManager?,
         viewRegistry: [NSNumber: UIView]?) in
        let view = viewRegistry?[NSNumber.init(value: reactTag)] //2)
        view?.backgroundColor = UIColor.blue // ---------------> 3)
    })
}
```
*代码清单 4-35：使用 react 标签操作 UIView*

接下来，我们在 `HelloViewManagerBridge.m` 中桥接出 `setBlue` 方法。

```objective-c
RCT_EXTERN_METHOD(setBlue:(int)reactTag)
```
*代码清单 4-36：在 HelloViewManagerBridge.m 中添加 setBlue*

最后，我们在 `ProjectName-Bridging-Header.h` 中桥接缺少的依赖项 Objective-C 类 `RCTUIManager`。

```objective-c
#import <React/RCTUIManager.h>
```
*代码清单 4-37：在 ProjectName-Bridging-Header.h 中添加 Objective-C 依赖项*

![](img/510729_1_En_4_Fign_HTML.gif) 在 Android 上操作原生视图需要完全不同的实现。与 iOS 不同，我们没有暴露保存原生视图实例及其对应 `react tag` 记录的 `viewRegistry`。此外，原生组件缺乏向 JavaScript 层导出方法的能力。相反，我们需要利用 Android 上设计的 `command system`。尽管 `command system` 仍然隐式依赖 `react tag`，但在实现相同最终目的时，该系统的使用方式与 iOS 完全不同且不够优雅。

我们来解释一下 `command system`。基本上，命令是在原生组件中定义的字符串及其关联的过程。这些预定义的命令可以从 JavaScript 层发送。命令需要附带一个 `react tag`，以指示它针对哪个原生视图。然后 `command system` 将 `react tag` 转换为视图实例，并将该实例传递给所述过程。

接下来，我们在 Android 上实现相同的“设置蓝色”功能，以了解此命令系统的运作方式（代码清单 4-38）。

1. 声明常量命令字符串。
2. 向 React Native 导出命令。
3. 为每个导出的命令声明过程。这里我们只有一个命令 `COMMAND_SET_BLUE`。
4. 命令系统将 react 标签转换为原生视图实例并传入。
5. 有了原生视图的实例，我们就可以对其进行操作。

```kotlin
class HelloViewManager: ViewGroupManager {

companion object {

val REACT_CLASS = "HelloView"

private const val COMMAND_SET_BLUE = "setBlue" // -----> 1)

private const val COMMAND_SET_BLUE_VAL = 1

}

...

override fun getCommandsMap() = mapOf( // ---------------> 2)

COMMAND_SET_BLUE to COMMAND_SET_BLUE_VAL

)

override fun receiveCommand( // -------------------------> 3)

view: HelloView, // ----------------------------------> 4)

commandId: String, args: ReadableArray?)

{

when (commandId) {

COMMAND_SET_BLUE -> {

view.setBlue() // ---------------------------------> 5)

}

}

}

...

}

class HelloView: ViewGroup {

...

public fun setBlue() { // -----------------------------> 5)

this.setBackgroundColor(Color.BLUE)

}

...

}
```

代码清单 4-38 在 `HelloViewManager` 中将 `setBlue` 添加为命令

#### 4.3.2.3 在 JavaScript 上统一 React 标签实现

我们之前看到的实现差异并不一致。为了统一平台差异，我们为原生组件添加了一个 JavaScript 抽象层。如前所述，iOS 和 Android 之间共有的关键信息是 `react tag`；因此，两个平台接受的参数可以保持一致。代码清单 4-39 和 4-40 给出了这种统一实现的示例。

1. 当平台为 iOS 时，以常规方式调用原生方法 `setBlue`。
2. 当平台为 Android 时，发送相应命令并附带 `react tag`。

```javascript
class HelloViewManager {

static setBlue(reactTag) {

if (Platform.OS === 'ios') {

NativeModules.HelloViewManager.setBlue(reactTag); // --> 1)

} else {

UIManager.dispatchViewManagerCommand( // ------------> 2)

reactTag, 'setBlue', []

);

}

}

};

export default HelloViewManager;
```

代码清单 4-39 创建原生模块的包装器

1. 如前所述，使用 `findNodeHandle` 和 `react ref` 获取 `react tag`。
2. 调用 `HelloViewManager` 暴露的 `setBlue()` 方法，该方法最终会调用对应的原生方法。

```javascript
class App extends React.Component {

constructor() {

super();

}

componentDidMount() {

setInterval(() => {

if (this._viewTag) {

HelloViewManager.setBlue(this._viewTag); // -------> 2)

}

}, 1000);

}

render() {

return (

<HelloView

ref={(ref) => {

this._viewTag = findNodeHandle(ref) // -> 1)

}}

bgColor={processColor('red')}

style={{width: '100%', height: 50}}

/>

...

);

}

};

export default App;
```

代码清单 4-40 使用 react 标签调用原生方法

### 4.3.3 直接操作

当执行超出 React 渲染流程范围的 UI 操作时，我们希望避免组件树的重新渲染。这在以下用例中很有帮助：(1) 大部分 UI 逻辑被卸载到原生层，以及 (2) 涉及流畅的连续动画。更具体地说，动画组件的 `props` 更新、纯原生视频播放器的视频状态（例如暂停/播放）以及 `TextInput` 的内容都属于前述情况。这正是直接操作发挥作用的地方。

要执行此类操作，我们首先需要像上一节所述获取组件的 `react ref`。然后，我们可以使用该 `react ref` 调用组件实例的 `setNativeProps()`。

**注意**

尽管直接操作比触发重新渲染的普通 props 更新更轻量，但它仍然会增加 JavaScript 到原生通信的开销。请避免将其用于频繁更新，此类更新最好使用第 3 章讨论的技术来实现。

### 4.3.4 同步方法调用

从 JavaScript 对原生方法进行调用可以是同步的。更具体地说，此类方法调用的二进制执行直接在 JavaScript 线程上进行。当涉及多个异步事件源（例如用户交互和网络事件），且所有事件的结果对后续逻辑流程至关重要时，此技术非常有用。使用同步方法调用可以显著降低复杂性，并使整体逻辑更不易出错。

同步方法调用的优势在于：(1) 它直接在 JavaScript 线程上执行；(2) 所有用于原生层与 JavaScript 层之间数据传递的线程间通信和序列化操作都被消除了。正如我们将在第 6 章 中看到的，所有同步调用实际上都是通过一个 C++ 方法 `nativeCallSyncHook` 来实现的。

使用它有一些注意事项。首先，它不支持在 Chrome 上进行远程调试。其次，由于同步方法在 JavaScript 线程上执行，当它们需要与在原生线程上运行的其他原生方法共享资源时，我们需要考虑竞态条件。除此之外，同步方法比异步方法具有更低的延迟。

在 iOS 上，我们使用 `RCT_EXPORT_BLOCKING_SYNCHRONOUS_METHOD` 来导出同步方法。

在 Android 上，我们使用 `@ReactMethod(isBlockingSynchronousMethod = true)` 来导出此类方法。

在 JavaScript 层，我们可以像使用从原生模块导出的普通方法一样使用这些方法。

### 4.3.5 导出常量

当我们想要将一些原生层配置传递给 JavaScript 层时，可以通过导出常量来实现。这些常量在引导阶段被确定，并且在应用整个生命周期内无法更改。正如我们将在第 6 章 中看到的，常量最初存储在 `RCTModuleData` 中，并在第一次引用原生模块时被收集。![](img/510729_1_En_4_Figg_HTML.gif) 常量的作用域是模块，因此它们更适合定义模块特定的值。

![](img/510729_1_En_4_Figo_HTML.gif) 导出常量的缺点是它们不能用于反映只能在运行时确定的配置，例如从远程获取的配置。在下一节中，![](img/510729_1_En_4_Figt_HTML.gif) 我们将使用初始属性来处理此类用例。

#### 4.3.5.1 iOS

要从原生模块或视图管理器导出常量，我们只需重写 `constantsToExport` 方法（清单 4-41 和 4-42）。

```swift
@objc(constantsToExport)
override func constantsToExport() -> [AnyHashable : Any]? {
    return ["Version": "0.0.1"]
}
```

清单 4-41 通过重写 `constantsToExport` 导出常量

#### 4.3.5.2 Android

```kotlin
override fun getConstants(): Map? {
    return mapOf("Version" to "0.0.1")
}
```

清单 4-42 通过重写 `getConstants` 导出常量

#### 4.3.5.3 在 JavaScript 中访问常量

在两个平台上导出的常量都可以使用原生模块的 `getConstants()` 方法来访问（清单 4-43）。

```javascript
const { Version } = NativeModules.HelloWorldManager.getConstants();
console.log('Version is: ' + Version);
```

清单 4-43 访问导出的常量

### 4.3.6 初始属性

如前所述，常量一旦在引导阶段确定就无法更改。当我们需要只有运行时才能确定的值时，初始属性就派上用场了，例如从远程获取的功能标志、速度测试后确定的端点以及域配置。![](img/510729_1_En_4_Figh_HTML.gif) 与常量不同，初始属性的作用域是应用，这使得它更适合上述任务。

在 iOS 上，初始属性在初始化期间从原生层传递到 `RCTRootView`（清单 4-44）。

```swift
...
let params = ["endpoint": "holmeshe.me/debug"]
let rootView = RCTRootView(bridge: self.bridge, moduleName: "ManyFaces", initialProperties: params)
...
```

清单 4-44 将初始属性传递给 `RCTRootView` 的 init 方法

在 Android 上，我们可以用类似的方式传递初始属性。这里的一个特点是这次我们使用 `Bundle` 来填充键和值，并且需要在 `MainActivity` 中执行初始属性的设置。接下来，我们传递与 iOS 相同的属性（清单 4-45）。

```kotlin
class MainActivity: ReactActivity() {
    override fun getMainComponentName(): String? {
        return "ManyFaces"
    }

    override fun createReactActivityDelegate()
        : ReactActivityDelegate? {
        return object : ReactActivityDelegate(
            this, getMainComponentName()
        ) {
            override fun getLaunchOptions(): Bundle? {
                val bundle = Bundle()
                bundle.putString("endpoint", "holmeshe.me/debug")
                return bundle
            }
        }
    }
}
```

清单 4-45 将初始属性传递给主活动的 init 方法（Android 版本）

在 JavaScript 层，初始属性作为注册到 `AppRegistry` 的顶层组件（通常是 `App`）的 props 被接收。因此，在原生层使用 `setProperties` 来更新这些属性会被视为一次 props 更新，从而触发重新渲染（清单 4-46）。

```javascript
componentDidMount() {
    console.log('initial properties:', this.props);
    ...
}
```

清单 4-46 在 JavaScript 层访问初始属性

### 4.3.7 依赖注入

我们都知道依赖注入是一种价值百万的设计模式。它有助于解耦软件模块，并使测试变得更加容易。本节并非为了解释依赖注入，而是探讨如何在 iOS 平台上实现对**原生模块**和**原生组件**的依赖注入支持。

**原生模块**和**原生组件**的实例化是使用 `RCT_EXTERN_MODULE` 隐式执行的，并且从那时起，其生命周期就由 React Native 运行时管理。这使得依赖注入不可行。

> **注意**
>
> 在 Android 平台上，我们总是手动实例化**原生模块**和**原生组件**；因此，这个难点仅存在于 iOS 平台。

幸运的是，React Native 提供了一种在 iOS 上手动控制**原生模块**和**原生组件**生命周期的方法。为此，我们需要依赖初始化 Bridge 的第二种方式，即不直接初始化 Bridge，而是向 Bridge 初始化方法传入一个 `RCTBridgeDelegate` 实例。这个委托提供了必要的信息，例如 JavaScript 包的位置。在这里，如果我们实现了 `RCTBridgeDelegate` 的 `extraModulesForBridge()` 方法，该委托将负责提供额外的**原生模块**和**原生组件**。此时，我们应该执行适当的依赖注入。

让我们查看实现细节以更好地理解。`RCT_EXTERN_MODULE` (1) 将一个普通类转变为**原生模块**，并且 (2) 将其注册到 React Native。这里，我们只需要步骤 1。如代码清单 4-47 所示，我们实现一个宏来完成这个目标。

> **注意**
>
> `RCT_EXTERN_MODULE` 的内部机制将在第 6 章中全面剖析。

```
#define CREATE_MODULE(objc_name, objc_supername)             \
objc_name:                                                 \
objc_supername @                                           \
end @interface objc_name(RCTExternModule) \
@end                                                       \
@implementation objc_name (RCTExternModule)                \
RCT_EXTERN void RCTRegisterModule(Class);                  \
+(NSString *)moduleName                                    \
{                                                          \
return @ #objc_name;                                     \
}
```

代码清单 4-47 用于创建模块的自定义宏

接下来，在代码清单 4-48 中，我们对 `HelloWorldModule` 使用 `CREATE_MODULE` 替代 `RCT_EXTERN_MODULE`。

```
@interface RCT_EXTERN_MODULE(HelloViewManager, RCTViewManager)
RCT_EXTERN_METHOD(hello)
RCT_EXTERN_METHOD(setBlue:(int)reactTag)
RCT_EXPORT_VIEW_PROPERTY(bgColor, int)
@end
```

代码清单 4-48 使用新的 `CREATE_MODULE`

最后，我们需要在我们的 `AppDelegate`（它也是一个 `RCTBridgeDelegate`）中实现 `extraModulesForBridge`（代码清单 4-49）。

```
@objc
func extraModulesForBridge(_ bridge: RCTBridge!) -> NSArray! {
    return [HelloWorldManager()]
}
```

代码清单 4-49 使用新的 `CREATE_MODULE`

这就是我们通过自己实例化 `HelloWorldModule` 来获得对其完全控制的方法。

### 4.3.8 关键要点

在本节中，我们介绍了一些**原生模块**和**原生组件**的高级技术。首先，我们介绍了事件系统，这是一种*原生到 JavaScript* 的通信机制。然后，我们揭开了如何使用 **react 标签**来操纵特定**组件**的神秘面纱，这在设计高级**原生组件**时是必需的。我们还介绍了一些不太常见的实践，例如直接操作和同步方法调用，它们被设计成一种逃生舱，仅在特定情况下有用。此外，我们研究了向 JavaScript 层传递配置的两种方式：常量和初始属性。前者很简单，而当配置可以在运行时确定或需要更改时，后者则更为通用。最后，我们介绍了如何专门在 iOS 上手动管理**原生模块**和**原生组件**的生命周期，这对于在原生层实现依赖注入至关重要。

尽管这两个平台对这些特性的支持程度不同，但我们看到，始终有可能在 JavaScript 层实现统一的逻辑，这是实现跨平台的关键。在每个小节中，我们都强调了实现中的这些差异以及缓解它们的最佳实践。表 4-2 是作为提醒的总结。

**表 4-2** 高级原生技术总结

|                     | 原生模块 (iOS)                                   | 原生模块 (Android)                         | 原生组件 (iOS)                        | 原生组件 (Android)                     |
|---------------------|------------------------------------------------------|------------------------------------------------|---------------------------------------------|------------------------------------------------|
| 事件              | 继承自 `RCTEventEmitter`                        | `getJSModule<>()?.emit()`                        | 不支持                               | `getJSModule<>()?.emit()`                       |
| React 标签           | 不适用                                                  | 不适用                                            | 普通原生方法                      | 指令系统                                |
| 直接操作 | 不适用                                                  | 不适用                                            | 视图属性 + react ref                   | 视图属性 + react ref                     |
| 同步方法调用 | `RCT_EXPORT_BLOCKING_SYNCHRONOUS_METHOD`               | `@ReactMethod(isBlockingSynchronousMethod = true)` | `RCT_EXPORT_BLOCKING_SYNCHRONOUS_METHOD`      | 不适用                                          |
| 导出常量    | 重写 `constantsToExport`                           | 重写 `getConstants`                          | 重写 `constantsToExport`                 | 重写 `getConstants`                        |
| 初始属性 |                                                    |                                                |                                             |                                                |
| 依赖注入 | 重写 `extraModulesForBridge`                       | 天生支持                            | 重写 `extraModulesForBridge`             | 天生支持                          |

在我们进入动手实践之前，最后缺失的部分是原生层中的异常处理。让我们直接开始吧。

## 4.4 异常处理

与 `JavaScript` 层将所有错误转化为需谨慎捕获的异常类似，原生层也存在一系列不同的异常。在 `iOS` 上，其中某些异常（如 `BAD_ACCESS`）根本无法在本地捕获。一旦发生，它们就会导致应用崩溃，因而风险大得多。如果我们通过 `JNI` 等技术引入 C 层，还会带来另一层异常流。既然我们知道每一层（即 `JavaScript`、原生层、`C` 层）发生的异常都无法被另一层捕获，我们就需要分别处理这些异常，并尽可能通知上层。事实上，原生层异常处理不当是导致崩溃的主要原因之一。

`react-native-exception-handler` 提供了一种解决方案。它主要提供了可安装可替换的全局异常处理程序的函数，该处理程序负责处理所有原生异常。然而，全局异常处理程序不如局部处理程序受欢迎，因为只有后者才能维护当前应用状态，并更好地提供优雅降级或恢复（异常处理原则将在第 6 章全面讨论）。

注意

`react-native-exception-handler` 属于出色的第三方库，但未在我们的案例研究中使用。出于教学目的，我们重新实现了一些轮子。例如，我们没有直接使用 `react-native-video`，而是创建了一个简化版的视频组件，以更好地说明原生组件的关键部分。在此，我们决定实现自己的异常处理方案，以提供细粒度的异常边界。

在这里，我们提升了 `ErrorBoundary` 的职责，使其不仅能捕获 UI 异常，还能捕获来自原生层的异常。要理解这一设计，让我们考虑一下最终演变为超级应用的 *Manyface*。在其终极形态中，*Manyface* 不仅包含“动态”，还包含支付、小程序、即时通讯和二维码发现。每个功能都位于独立的标签页中。每个标签页背后都有一个完整的团队，由专门负责该功能的前端、后端、产品经理和测试人员组成。我们最不希望看到的就是一个功能的异常传播到另一个功能。而 `ErrorBoundary` 应被视为避免此类跨模块入侵的关键。如果对应模块知道如何处理原生层内的所有异常，我们希望将其全部捕获。

另一种理解这一设计的方式是参考即时战略游戏，例如《星际争霸》（图 4-17）。一种有效的防御策略被称为“堵口” (wall-in)，即将防御设施放置在狭窄的通道上，也就是所谓的“关键点”。这样，无论进攻来自哪个方向或维度，这些经过加固和密集化的防线（或点）都能发挥作用。在此，我们将 `ErrorBoundary` 定义为这些战略点，而异常可能来自 `JavaScript` 层的 UI 渲染，也可能来自原生层。

![](img/510729_1_En_4_Fig17_HTML.jpg)

**图 4-17** 《星际争霸》中的堵口策略

注意

在下一章中，我们将看到异常也可能来自网络请求等慢操作的异步调用。我们还将介绍在 `ErrorBoundary` 中捕获这些异常的模式。

在下一节中，我们将把上述设计应用于视频组件的实现。

## 4.5 案例研究——视频组件

我们已经涵盖了关于原生模块和原生组件所需了解的几乎所有内容。现在正是回到 *Manyface* 的好时机。这次，我们将要支持多媒体动态或视频动态。首先，让我们看看需求（图 4-18）：

![](img/510729_1_En_4_Fig18_HTML.jpg)

**图 4-18** 视频信息流

1. 视频剪辑可在动态流中播放。
2. 当视频卡片进入视口时，视频自动开始播放。反之，当视频卡片离开视口时，视频暂停。

我们采取自底向上的方法，首先实现原生组件。对于第二个需求，我们依赖 react 标记（第 4.3.2 节）来控制视频组件。

### 4.5.1 iOS 视频组件的实现

首先，我们来看一下 iOS 端的实现（列表 4-50）。

1.  像第 4.3.2.3 节中那样，实现两个接收 `reactTag` 的方法，这些方法进而调用自定义视图的相应方法。

2.  按照第 4.1.1.2 节的讨论，返回一个包裹了原生视图的自定义视图。我们将在 Android 上做同样的处理，并保持接口和属性一致。

3.  实现 `src` 属性。

4.  当首次设置 `src` 时，初始化 `AVPlayer` 及其对应的 `AVPlayerLayer`。

5.  实例化新的 `AVPlayer` 及其 `AVPlayerLayer`，并用它们替换旧的。

6.  实现自定义视图的 `play()` 和 `pause()` 方法。

7.  当 React Native 引擎完成原生视图的布局时，会调用 `layoutSubviews()`。我们利用这个回调来布局不感知 React Native 的 `AVPlayerLayer`。

8.  目前我们仅将异常处理简化为日志记录。稍后，它们将被真正的处理机制所取代。

```

# React Native 视频组件原生实现

## iOS 端实现

```swift
@objc(VideoViewManager)
class VideoViewManager: RCTViewManager {

    @objc(play:)
    func play(reactTag: Int) -> Void { // -------------------> 1)
        self.bridge.uiManager.addUIBlock(
            {(uiManager: RCTUIManager?,
              viewRegistry: [NSNumber: UIView]?) in
                guard let view =
                    viewRegistry?[NSNumber.init(value: reactTag)]
                    as? VideoView else {
                        print("VideoView is nil in VideoViewManager::play()")//8)
                        return
                }
                view.play()
        })
    }

    @objc(pause:)
    func pause(reactTag: Int) -> Void { // -----------------> 1)
        self.bridge.uiManager.addUIBlock(
            {(uiManager: RCTUIManager?,
              viewRegistry: [NSNumber: UIView]?) in
                guard let view =
                    viewRegistry?[NSNumber.init(value: reactTag)]
                    as? VideoView else {
                        print(
                            "VideoView is nil in VideoViewManager::pause()"
                        ) // —---------------------------------------------> 8)
                        return
                }
                view.pause()
        })
    }

    @objc(view)
    override func view() -> UIView {
        let view = VideoView(); // ----------------------------> 2)
        return view
    }
}

class VideoView: UIView {
    var player: AVPlayer?
    var playerLayer: AVPlayerLayer?

    @objc(setSrc:)
    func setSrc(_ src: String) { // -------------------------> 3)
        guard let url = URL.init(string: src) else {
            print("url is nil in VideoView::setSrc()") // -------> 8)
            return
        }
        if player == nil { // ---------------------------------> 4)
            player = AVPlayer(url: url)
            assert(playerLayer == nil)
            playerLayer = AVPlayerLayer(player: player)
            playerLayer!.masksToBounds = true
            self.layer.addSublayer(playerLayer!)
        } else { // -------------------------------------------> 5)
            assert(playerLayer != nil)
            playerLayer?.removeFromSuperlayer()
            player = AVPlayer(url: url)
            playerLayer = AVPlayerLayer(player: player)
            playerLayer!.masksToBounds = true
            self.layer.addSublayer(playerLayer!)
        }
    }

    func play() { // ----------------------------------------> 6)
        guard let player = player else {
            print("player is nil in VideoView::play()") // ------> 8)
            return
        }
        player.play()
    }

    func pause() { // ---------------------------------------> 6)
        guard let player = player else {
            print("player is nil in VideoView::pause()") // -----> 8)
            return
        }
        player.pause()
    }

    override func layoutSubviews() { // ---------------------> 7)
        super.layoutSubviews()
        guard let layer = playerLayer else {
            print("layer is nil in VideoView::layoutSubviews()") //> 8)
            return
        }
        layer.frame = self.bounds;
    }
}
```

列表 4-50 视频组件

我们还需要记得从桥接文件（列表 4-51）中导出该原生组件及其属性。

```objc
@interface RCT_EXTERN_MODULE(VideoViewManager, RCTViewManager)

RCT_EXPORT_VIEW_PROPERTY(src, NSString)

RCT_EXTERN_METHOD(play:(int)reactTag)

RCT_EXTERN_METHOD(pause:(int)reactTag)

@end
```

列表 4-51 导出视频组件

## 4.5.2 Android 视频组件的实现

接下来，我们继续实现 Android 端的对应部分（列表 4-52）。

1.  导出名为 `VideoView` 的视图，与 iOS 端保持一致。
2.  声明原生组件支持的所有命令。这相当于 iOS 端的原生方法。
3.  将命令应用于具体的自定义原生视图。
4.  导出 `src` 视图属性，与 iOS 端保持一致。
5.  创建自定义原生视图。我们将类命名为 `Video`，因为 `VideoView` 已经被我们希望继承的 Android 原生视图所占用了。注意，在第 1 步中导出到 JavaScript 层的名称仍然是 `VideoView`。
6.  为自定义原生视图实现原生方法和视图属性，与 iOS 端保持一致。

```kotlin
class VideoViewManager: SimpleViewManager<Video>() {
    companion object {
        val REACT_CLASS = "VideoView" // ----------------------> 1)
        private const val COMMAND_PLAY = "play" // ------------> 2)
        private const val COMMAND_PLAY_VAL = 1
        private const val COMMAND_PAUSE = "pause" // ----------> 2)
        private const val COMMAND_PAUSE_VAL = 2
    }

    private var mCallerContext: ReactApplicationContext? = null

    constructor(reactContext: ReactApplicationContext?): super() {
        mCallerContext = reactContext
    }

    override fun getName(): String {
        return REACT_CLASS // ---------------------------------> 1)
    }

    override fun createViewInstance(
        reactContext:ThemedReactContext
    ): Video {
        return Video(mCallerContext)
    }

    override fun getCommandsMap() = mapOf( // ---------------> 2)
        COMMAND_PLAY to COMMAND_PLAY_VAL,
        COMMAND_PAUSE to COMMAND_PAUSE_VAL
    )

    override fun receiveCommand(
        view: Video, commandId: String, args: ReadableArray?
    ) {
        when (commandId) { // ---------------------------------> 3)
            COMMAND_PLAY -> {
```

view.play()

}

COMMAND_PAUSE -> {

view.pause()

}

}

}

@ReactProp(name = "src") // -----------------------------> 4)

fun setSrc(view: Video, src: String) {

view.setSrc(src)

}

}

class Video: VideoView { // -------------------------------> 5)

private var mCallerContext: ReactApplicationContext? = null

constructor(context: ReactApplicationContext?)

: super(context) {

mCallerContext = context

}

override fun onLayout(

changed: Boolean,

l: Int,

t: Int,

r: Int,

b: Int

) {}

fun play() { // -----------------------------------------> 6)

this.start()

}

override fun pause() { // -------------------------------> 6)

super.pause()

}

public fun setSrc(src: String) { // ---------------------> 6)

val uri: Uri = Uri.parse(src)

this.setVideoURI(uri)

}

}

## 列表 4-52 视频组件（Android 版本）

你可能已经注意到，这里的视图管理器继承自 `SimpleViewManager`；因此，由导出的原生视图支持的组件不能作为容器工作。这个限制是因为 Android 的 `VideoView` 是一个 `SurfaceView` 而不是 `ViewGroup`。我们将在 JavaScript 层（第 4.2.3.2 节）通过抽象处理来缓解这个问题。这将是我们实现该特性 JavaScript 层时的首要任务。

## 4.5.3 JavaScript 层

### 4.5.3.1 原生组件包装器

提醒一下，建议使用原生组件的 JavaScript 包装器（第 4.2.3.2 节）来缓解平台差异（如清单 4-53 所示）。

1. 容器接受从外部传入的样式。这样消费者就可以按照设计来布局组件。
2. `VideoView` 接收专门的属性，例如 `src`，以使其正常工作。
3. `VideoView` 使用 `StyleSheet.absoluteFill` 覆盖任何意外通过属性传入的样式。这使得该组件成为设计中的组件的背景层。
4. 转发任何通过 `videoRef` 传入的 `ref`。
5. 照常布局子元素。

```javascript
let VideoView = requireNativeComponent('VideoView');

class Video extends React.Component {

constructor() {

super();

}

render() {

return (

 // ------------------> 1)

 2)

style={StyleSheet.absoluteFill} // --------------> 3)

ref={this.props.videoRef} // --------------------> 4)

/>

{this.props.children} // --------------------------> 5)

);

}

};

export default Video;
```

**清单 4-53 原生组件的 JavaScript 包装器**

### 4.5.3.2 视图管理器包装器

接下来，我们封装视图管理器（清单 4-54）。

```javascript
class VideoViewManager {

static play(reactTag) {

if (Platform.OS === 'ios') {

NativeModules.VideoViewManager.play(reactTag);

} else {

UIManager.dispatchViewManagerCommand(reactTag, 'play', []);

}

}

static pause(reactTag) {

if (Platform.OS === 'ios') {

NativeModules.VideoViewManager.pause(reactTag);

} else {

UIManager.dispatchViewManagerCommand(reactTag, 'pause', []);

}

}

};

export default VideoViewManager;
```

**清单 4-54 视图管理器的 JavaScript 包装器**

### 4.5.3.3 视频 Feed

接下来，我们添加一个新的 Feed 类别，旨在填充视频内容。让我们先创建 Feed 组件（清单 4-55）。

1. 使用前面步骤中创建的视频组件。
2. 应用一组不同的属性，因为我们正在创建另一个抽象层。
3. 隐藏 `videoRef` 并在这一层执行实际的本地方法调用。
4. 在此处封装原生方法调用。这个抽象层将关注点从 play/pause 转移到了与 Feed 更相关的 onVisible/onHidden 上。实际上，其他 Feed 在需要时也可以实现这些相同的方法。最终，这两个方法由 `Moment` 在适当的时候调用。
5. 其余的代码与普通的 Feed 相同。

```javascript
class FeedVideo extends React.Component {

constructor() {

super();

this.videoTag = undefined;

}

render() {

return (

 1)

src={this.props.item.feed.videoUri} // ----------> 2)

videoRef={(ref) => { // -------------------------> 3)

this.videoTag = findNodeHandle(ref); // -------> 3)

}}

/>

)

}

onVisible() { // ----------------------------------------> 4)

if (this.videoTag) {

VideoViewManager.play(this.videoTag);

}

}

onHidden() { // -----------------------------------------> 4)

if (this.videoTag) {

VideoViewManager.pause(this.videoTag);

}

}

}

const styles = StyleSheet.create({ // ---------------------> 5)

textPost: {

marginBottom: 20,

},

videoPost: {

width: '100%',

aspectRatio: 4/3,

marginBottom: 20,

},

});

export default withErrorBoundary(

withMetaAndControls(FeedVideo), undefined, undefined

);
```

**清单 4-55 原生组件的 JavaScript 包装器**

**注意**

再次强调，我们认为错误的抽象比没有抽象代价更高。因此，我们只在绝对必要时才引入抽象层。

我们在 `FeedFactory`（清单 4-56）中添加了新创建的 Feed 类型的供应逻辑。

1. 使用 `videoUri` 的存在作为视频 Feed 的指示器。
2. `FeedFactory` 中的其余逻辑保持不变。

```javascript
export default function FeedFactory(props) {

let numOfImages = props.item?.feed?.images?.length;

+ if (props.item?.feed?.videoUri) { // --------------------> 1)

+   return 

+ }

if (numOfImages > 4 && numOfImages  2)

return ;

} else if (numOfImages > 1 && numOfImages ;

} else if (numOfImages === 1) {

return ;

}

return null;

}
```

**清单 4-56**

视频 Feed 的供应

#### 4.5.3.4 Ref 转发

我们将 `Video` 组件及其对应的原生模块隐藏在 `FeedVideo` 内部。这是正确的抽象层。然而，这种设计带来了一个挑战；无法在 `Moment` 中直接调用 `Video` 的方法。这是因为存在多个中间代理，例如 `FeedFactory` 和 HOC（第 2.2 节），它们隐藏了我们想要获取的实际 React ref。

我们需要对所有中间代理应用一种称为 *ref 转发* 的技术来解决这个问题。使用的方法是 `React.forwardRef`。值得注意的是，*ref 转发* 的实现细节对于作为中间代理的类组件和函数组件略有不同。我们先看看作为函数组件的 `FeedFactory`（清单 4-57）。

1. 函数组件直接从 `React.forwardRef` 接收 `ref`。
2. 将 `ref` 向下传递给产品组件。

```
const FeedFactory = React.forwardRef((props, ref) => { // -> 1)
  let numOfImages = props.item?.feed?.images?.length;
  if (props.item?.feed?.videoUri) {
    return <FeedVideo ref={ref} item={props.item} />  // --------> 2)
  }
  if (numOfImages > 4 && numOfImages <= 9) {
    return <FeedGrid4 item={props.item} />;
  } else if (numOfImages > 1 && numOfImages <= 4) {
    return <FeedGrid2 item={props.item} />;
  } else if (numOfImages === 1) {
    return <FeedSingle item={props.item} />;
  }
  return null;
});
export default FeedFactory;
```

清单 4-57 使用 ref 转发增强 `FeedFactory`

接下来，我们看看 `withMetaAndControls`，这是一个基于类组件的 HOC（清单 4-58）。

1. 使用 `innerRef` 避免与类组件的 `ref` 属性冲突。
2. 将 `innerRef` 作为 `ref` 向下传递给指定的组件。

```
export default function withMetaAndControls(Feed) {
  class ElemComponent extends React.Component {
    render() {
      return (
        <View>
          <Text>{this.props.item.meta.name}</Text>
          <Text>{this.props.item.meta.date}</Text>
          <Feed ref={this.props.innerRef} item={this.props.item} /> //>2)
        </View>
      );
    }
  }
  return React.forwardRef((props, ref) => <ElemComponent {...props} innerRef={ref} />);  // 1)
}
```

清单 4-58 使用 ref 转发增强 `withMetaAndControls`

`withErrorBoundary` 也以相同的方式启用了 ref 转发。因此，我们在此省略代码。

#### 4.5.3.5 Moment 中的视频 Feed

我们需要获取所有 Feed 的 React refs，以便能够根据它们的可见状态来控制它们，如第三个需求所述。借助上一节解释的 ref 转发，我们可以像没有中间代理一样简单地传递 React ref。从技术上讲，这是在 `Moment` 的 `renderItem` 方法中完成的，该方法随后作为 prop 传递给 `FlatList`（清单 4-59）。

```
class Moment extends React.Component {
  ...
  renderItem = (entry) => {
    return (
      <Feed
        ref={(ref) => {
          this.feedRefs[entry.index] = ref;
        }}
        item={entry.item}
      />
    );
  }
  ...
}
```

清单 4-59 获取所有 Feed 的 refs

我们使用 `FlatList` 的 `onViewableItemsChanged` 来获知每个 Feed 的可见性状态。让我们看看它的实现。逻辑很直接，因此不再进一步解释（清单 4-60）。

```
...
onViewableItemsChanged = (result) => {
  let {changed, viewableItems} = result;
  for (item of changed) {
    let visible = false;
    for (i of viewableItems) {
      if (item.index === i.index) {
        visible = true;
        break;
      }
    }
    if (visible){
      if (
        typeof this.feedRefs[item.index]?.onVisible ===
        'function'
      ) {
        this.feedRefs[item.index]?.onVisible();
      }
    } else {
      if (typeof this.feedRefs[item.index]?.onHidden ===
        'function'
      ) {
        this.feedRefs[item.index]?.onHidden();
      }
    }
  }
}
...
```

清单 4-60 视频 Feed 的供应

此方法作为同名的 prop 传递给 `FlatList`。

### 4.5.4 增强型视频组件

这是原生层异常处理理论部分（第 4.4 节）的后续实践。我们将使用回调`视图属性`（第 4.2.1.3 节和第 4.2.2.3 节）来实现跨`JavaScript`和原生层的异常流程。

按照惯例，既然所有可见的需求都已实现，我们需要继续处理隐性需求。再次回顾实现健壮异常流程的最重要原则之一：**清晰的边界**。

基于这一原则，我们现在可以推导出最终目标。当原生层中的`VideoView`发生异常时，我们希望它触发普通信息流的预定义异常流程，即隐藏该视图。更具体地说，这一设计决策是因为信息流中抛出的异常应由信息流捕获，并且在视觉和用户体验方面应得到同等对待。无论异常来自哪个层，都应如此。毕竟，信息流`组件`最了解该信息流的用户体验。因此，当其中发生异常时，它拥有向用户展示内容的最终决定权。

在定义需求之后，我们需要强制`原生组件`向`JavaScript`层抛出异常。最佳方式是向`组件`添加一个`onException`回调`视图属性`（第 4.2.1.3 节和第 4.2.2.3 节）。

**注意：** 现在，全章讨论的关键点似乎汇聚到了一起。

#### 4.5.4.1 保护 iOS 组件

让我们直接进入代码，看看一个受到良好保护的`视图管理器`是什么样子。

首先，我们添加一个工具函数，用于向`JavaScript`层抛出异常（代码清单 4-61）。

```
func throwToJS(_ e: Error) {
  if self.onException == nil {
    self.unThrownException = e
    return
  }
  self.onException?(["exception": "\(e)"])
}
```

代码清单 4-61 视频信息流的配置

如果`onException`尚未被设置，该方法会临时存储异常。否则，它直接使用`props`将异常触发到`JavaScript`层。在后续进一步实现`VideoViewManager`的第 5 步中，将使用存储的值。

然后，我们可以利用此方法来保护`VideoViewManager`（代码清单 4-62）。

1.  为此`视图管理器`定义`Error`类型。
2.  记录日志并且暂时不执行任何操作，因为即使是`原生视图`也不可用。在实践中，当无法使用`react 标签`检索视图时，这也是一种不可恢复的系统错误。此类错误可视为与使应用程序中止的`BAD_ACCESS`相同的错误。
3.  在`视图管理器`中包裹我们自有逻辑的每个入口点。
4.  每当发生异常时，调用相应原生视图的`throwToJS`。
5.  实现回调`视图属性`。如果在此点之前（例如，在其他`视图属性`的设置器中）发生了异常，则立即触发该异常。
6.  每当遇到意外条件时抛出异常。逻辑最终流向由`throwToJS`处理的第 4 步。

```
enum VideoViewManagerError: Error { // -------------------> 1)
    case runtimeError(String)
}

@objc(VideoViewManager)
class VideoViewManager: RCTViewManager {
  var player: AVPlayer?
  var playerLayer: AVPlayerLayer?

  @objc(play:)
  func play(reactTag: Int) -> Void {
    self.bridge.uiManager.addUIBlock(
```

## 代码清单 4-62 受保护的视图管理器

```swift
{(uiManager: RCTUIManager?,

viewRegistry: [NSNumber: UIView]?) in

guard let view =

viewRegistry?[NSNumber.init(value: reactTag)]

as? VideoView else { // -------------------> 2)

print("VideoView is nil in VideoViewManager::play()")

return

}

+       do { // -------------------------------------------> 3)

+-        try view.play()

+       } catch {

+         view.throwToJS(error) // ------------------------> 4)

+       }

})

}

@objc(pause:)

func pause(reactTag: Int) -> Void {

self.bridge.uiManager.addUIBlock(

{(uiManager: RCTUIManager?,

viewRegistry: [NSNumber: UIView]?) in

guard let view =

viewRegistry?[NSNumber.init(value: reactTag)]

as? VideoView else { // -------------------> 2)

print("VideoView is nil in VideoViewManager::pause()")

return

}

+       do { // -------------------------------------------> 3)

+-        try view.pause()

+       } catch {

+         view.throwToJS(error) // ------------------------> 4)

+       }

})

}

@objc(view)

override func view() -> UIView {

let view = VideoView();

return view

}

}

class VideoView: UIView {

var player: AVPlayer?

var playerLayer: AVPlayerLayer?

+ var onException: RCTBubblingEventBlock?

+ var unThrownException: Error?

+ @objc(setOnException:) // -------------------------------> 5)

+ func setOnException(

+   _ onException: @escaping RCTBubblingEventBlock

+ ) {

+   if let e = self.unThrownException {

+     onException(["exception": "\(e)"])

+     return

+   }

+

+   self.onException = onException

+ }

@objc(setSrc:)

func setSrc(_ src: String) {

do { // -----------------------------------------------> 6)

guard let url = URL.init(string: src) else {

+-      throw VideoViewManagerError.runtimeError("url is nil in VideoView::setSrc()")

}

if player == nil {

player = AVPlayer(url: url)

if (playerLayer != nil) {

+-        throw VideoViewManagerError.runtimeError("playerLayer is not nil while player is in VideoView::setSrc()") // ------> 6)

}

playerLayer = AVPlayerLayer(player: player)

playerLayer!.masksToBounds = true

self.layer.addSublayer(playerLayer!)

} else {

if (playerLayer == nil) {

+-        throw VideoViewManagerError.runtimeError("playerLayer is nil in VideoView::setSrc()") // --------------> 6)

}

playerLayer?.removeFromSuperlayer()

player = AVPlayer(url: url)

playerLayer = AVPlayerLayer(player: player)

playerLayer!.masksToBounds = true

self.layer.addSublayer(playerLayer!)

}

+   } catch {

+     self.throwToJS(error) // ----------------------------> 4)

+   }

}

+-func play() throws {

guard let player = player else {

+-    throw VideoViewManagerError.runtimeError("player is nil in VideoView::play()") // --------------------------> 6)

}

player.play()

}

+-func pause() throws {

guard let player = player else {

+-    throw VideoViewManagerError.runtimeError("player is nil in VideoView::pause()") // ----------------------> 6)

}

player.pause()

}

override func layoutSubviews() {

super.layoutSubviews()

guard let layer = playerLayer else {

+-    self.throwToJS(VideoViewManagerError.runtimeError("layer is nil in VideoView::layoutSubviews()")) // ---------> 4)

return

}

layer.frame = self.bounds;

}

...

}
```

### 4.5.4.2 保护 Android 组件

接下来，我们实现 **Android** 版本（代码清单 4-63）。

1.  声明 `onException` 回调**视图属性**（第 4.2.2.3 节）。
2.  使用 `try catch` 包裹**视图管理器**的每个入口点。调用相应**原生视图**的 `throwsToJs` 方法，通知 **JavaScript** 层出现了问题。
3.  在 **Android** 上使用命令系统实现 `throwsToJs`（第 4.2.2.3 节）。

```kotlin
class VideoViewManager : SimpleViewManager {

companion object {

val REACT_CLASS = "VideoView"

private const val COMMAND_PLAY = "play"

private const val COMMAND_PLAY_VAL = 1

private const val COMMAND_PAUSE = "pause"

private const val COMMAND_PAUSE_VAL = 2

}

private var mCallerContext: ReactApplicationContext? = null

constructor(reactContext: ReactApplicationContext?) : super() {

mCallerContext = reactContext

}

override fun getName(): String {

return REACT_CLASS

}
```

#### 代码清单 4-63

##### 受保护的视图管理器（Android 版本）

```kotlin
override fun createViewInstance(
    reactContext: ThemedReactContext
): Video {
    return Video(mCallerContext)
}

override fun getCommandsMap() = mapOf(
    COMMAND_PLAY to COMMAND_PLAY_VAL,
    COMMAND_PAUSE to COMMAND_PAUSE_VAL
)

override fun receiveCommand(
    view: Video, commandId: String, args: ReadableArray?
) {
    try { // ----------------------------------------------> 2)
        throw Exception()
        when (commandId) {
            COMMAND_PLAY -> {
                view.play()
            }
            COMMAND_PAUSE -> {
                view.pause()
            }
        }
    } catch (e: Exception) {
        view.throwsToJs(e) // -------------------------------> 3)
    }
}

override fun getExportedCustomBubblingEventTypeConstants() =
    mapOf( // ---------------------------------------------> 1)
        "onException" to
                mapOf(
                    "phasedRegistrationNames" to
                            mapOf("bubbled" to "onException")
                )
    )

@ReactProp(name = "src")
fun setSrc(view: Video, src: String) {
    try { // ----------------------------------------------> 3)
        view.setSrc(src)
    } catch (e: Exception) {
        view.throwsToJs(e) // -------------------------------> 3)
    }
}

class Video : VideoView {
    private var mCallerContext: ReactApplicationContext? = null

    constructor(context: ReactApplicationContext?):
    super(context) {
        mCallerContext = context
    }

    override fun onLayout(
        changed: Boolean, l: Int, t: Int, r: Int, b: Int
    ) {}

    fun play() {
        this.start()
    }

    override fun pause() {
        super.pause()
    }

    public fun setSrc(src: String) {
        val uri: Uri = Uri.parse(src)
        this.setVideoURI(uri)
        this.start()
    }

    public fun throwsToJs(e: Exception) { // ----------------> 3)
        val event: WritableMap = Arguments.createMap()
        event.putString("exception", e.localizedMessage)
        mCallerContext?.getJSModule(
            RCTEventEmitter::class.java)?.receiveEvent(
            id,
            "onException",
            event
        )
    }
}
```

#### 4.5.4.3 JavaScript 层

最后一部分是 **JavaScript** 层。在这里，我们简单地抛出一个异常，该异常可以被具有预定义行为的 `ErrorBoundary` 捕获（代码清单 4-64）。

1. 使用填充的消息重新抛出原生异常。

```javascript
let VideoView = requireNativeComponent('VideoView');

class Video extends React.Component {
    constructor() {
        super();
    }

    onException = (e) => {
        this.setState(() => { // ------------------------------> 1)
            throw {
                name: 'Video Error',
                description: e?.nativeEvent?.exception
            }
        });
    }

    render() {
        return (
            <VideoView
                onException={this.onException}
                style={styles.video}
            >
                {this.props.children}
            </VideoView>
        );
    }
};

export default Video;
```

##### 代码清单 4-64

将异常抛给 `ErrorBoundary`

现在，我们已经将异常流程从原生层连接到`JavaScript`层，`ErrorBoundary`所有精良的预定义行为现在都可以被激活，以同样处理原生异常。提醒一下，对于信息流来说，只要在其边界内发生异常，信息流卡片就会变得不可见，以免打扰用户，同时进行静默日志记录。

## 4.6 总结

我们已经涵盖了关于原生开发你需要了解的所有内容。虽然一个典型的`React Native`团队主要应该在`JavaScript`上处理业务逻辑和 UI（即流体部分），但你或你团队中的一些成员仍然需要掌握硬核的移动端开发，并清除通往`05 应用`道路上的技术障碍。

在本章中，我们讨论了从基础到相当高级的主题的各个离散点。我们首先学习了如何创建`原生模块`和`原生组件`，并了解了每个平台上的一些特性。在此基础上，我们继续研究了一些`原生模块`和`原生组件`的高级主题，以及`JavaScript`层和原生层之间的双向通信。然后，通过一个专门的章节，我们将原生层纳入考量，扩展了我们的异常处理模式，并给它起了一个很酷的名字：`双面夹击`。

哦，对了！`Manyface`现在支持视频信息流了。耶！！！

# 5. 网络编程

没有网络，大多数现代应用将毫无用处。对于`Manyface`和现实世界中的其他应用来说都是如此。然而，网络是复杂的，有时甚至是不稳定的。移动网络尤其如此，其连接甚至可能是不确定且间歇性的。这种弱连接的场景持续挑战着移动应用，并且其解决方案的逻辑流程很难被测试、验证或确认。网络也会给用户带来大量的等待时间和焦虑。这是因为网络延迟（广域网 RTT（往返时间）大约为几十到几百毫秒）在数量级上远大于逻辑或 UI 造成的延迟（约 16.6 毫秒）。没有从网络获取的内容，任何关于渲染时间优化的讨论都是徒劳的。为了与网络和平共处，我们需要了解其本质，这也是本章的目的。

> **备注**
>
> 始终使用网络调节器进行检查是一个好习惯，以确保应用在关键网络条件下运行良好。

网络编程是一个广泛的领域。涵盖该领域的所有内容既不符合本书的最佳利益，也不可行。同时，网络编程是复杂的。如果不理解其基本构建模块（即基础原理），就很难掌握实用技术的“原因”。为了充分利用本章内容，我们采取的方法只着重介绍与应用开发直接相关的网络编程关键点。在网络基础方面，我们将在整个讨论中强调两个协议：TCP 和 HTTP。

本章分为四个部分：(1) TCP/IP 101，(2) JavaScript 中的网络编程，(3) 原生层的网络编程，以及 (4) 现代互联网的新更新。

前几节从重温网络协议的基础知识开始。这些基础知识从过去的好日子起就存在了。在此基础上，我们将讨论一些旨在提高性能和/或通用性的网络协议和实践的新更新。同时，我们将使用诸如`tcpdump`、`tcptrace`和`mitmproxy`等诊断工具来武装自己。我们为该部分设定的另一个目标是帮助您充分理解各种技术讲座中常用但令人费解的网络术语，例如缓冲膨胀。

第二部分侧重于 JavaScript 层。特别是，我们将重点关注 JavaScript 中的异步操作及其一个实例`fetch`，它是用于获取网络资源的主要 JavaScript 方法。我们以将`Manyface`使用的所有数据迁移到线上的案例研究来结束第二部分。因此，从那时起，`Manyface`将需要从一个端点获取`feeds`。

第三部分是原生层。同样，对于诸如大文件下载和连接检测等关键任务，需要进行原生编程。对于后一项任务，我们将介绍并检验另一个第三方库`react-native-netinfo`。本部分以一个用于视频的跨平台下载模块作为结束。

让我们继续前进。

## 5.1 TCP/IP 极简介绍

> **备注**
>
> 正如 TCP/IP 名称所暗示的，网络工程有两个主要目的：(a) 标识网络上的节点 (IP) 和 (b) 传递数据 (TCP)。结合网络类型（即广域网和局域网），我们可以推导出当今互联网上正在使用的协议的度量标准。

从软件工程的意义上说，网络栈是一个软件模块，而协议是其子模块。从网络通信的角度来看，协议定义了一套规则，以便发送方和接收方可以相互通信。这就像你在某个字段中填入一个魔法数字，我就明白你的意思。因此，我们可以将协议视为网络世界中的“黑语”。

网络栈是分层设计的。网络层是一个抽象概念，每一层都被赋予一个通用目的。例如，第 4 层负责在广域网上传输数据；第 3 层负责在广域网上标识节点；而第 2 层则设计用于在局域网上标识节点和传输数据。以下是 TCP/IP 协议栈中的层级：

1. 物理层
2. 以太网层
3. IP 层
4. 传输层
5. 应用层

一个层级可能由一个或多个协议组成。一个协议定义了实现该协议所属层级“目的”的具体方式或“如何做”。例如，在第 2 层，ARP 负责节点标识，而以太网负责数据包传递。这两个协议都在局域网上工作。在第 3 层，我们有一个唯一的协议，即 IP，它用于广域网上的节点标识；在第 4 层，TCP 和 UDP 是广域网上数据包传递的两个主要协议。虽然属于同一层，但 TCP 和 UDP 以完全不同的方式实现数据传递的目的。TCP 尽力以流的形式按顺序传递数据包。同时，它会处理网络拥塞，并在发生数据包丢失时进行重传。另一方面，UDP 尽力发送数据包，然后 ¯\_(ツ)_/¯。

由于看似不可靠，UDP 经常被其更可靠的兄弟 TCP 所掩盖。然而，凡事都有两面性。这一次，反面是性能开销。多年来，工业界一直在探索将 UDP 用于可靠连接，同时要求比 TCP 更少的系统资源。我们将在本章稍后看到谷歌的此类举措。

第 2 到第 4 层都是通用层。在此基础上，第 5 层（也称为应用层）蓬勃发展，呈现出巨大的多样性。其中最重要的是 HTTP。基于 TCP，HTTP 旨在服务器和 Web 浏览器之间传输基于文本的数据。由于其简单性，HTTP 也是最常用的协议之一，它不仅为 Web 促进流量，也为许多像`Manyface`这样的应用促进流量。另一个重要的应用层协议是 DNS，它提供域名到 IP 地址的转换。DNS 基于 UDP。SSH 是另一个基于 TCP 的常用协议。它旨在为管理员操作网络服务器和设备提供安全的通信。

所有通过网络传输的数据都需要经过网络栈，或者更具体地说，经过各层协议。因此，网络栈也像一个管道，对从上一层接收或发送到下一层的数据进行封装和解封装。

每个协议都是该管道上的一个处理单元。从编程角度来看，协议定义在逐层附加到数据负载上的报头中。由于每个协议设计用于不同的任务，协议报头中嵌入的结构和信息差异很大。例如，需要一个 ID（MAC 地址）来识别局域网中的一台机器，因此该 ID 包含在第二层的 ARP 报头中。类似地，作为另一种 ID 的 IP 地址包含在第三层的 IP 报头中，用于识别广域网中的一台机器。与任何其他程序中的数据结构一样，协议报头字段可以反映数据包如何（在逻辑上和物理上）组织和传输，以及它如何被每个协议处理。

接下来，让我们跟随一个伪数据包的旅程。如图 5-1 所示，当一个出站数据包由应用程序发送时，它会向下进入网络协议栈。每次数据包到达一个层时，它会被某个协议选择性处理，并填充上该协议的报头。然后，该报头在数据包被推送到下一层之前附加到数据包上。所有涉及的协议在此过程中连接它们各自的报头，并形成最终发送到物理介质上的出站数据帧。总结一下，报头以自上而下的方式按照层的顺序附加到数据包的前面。这意味着第四层的报头最先附加，而第二层的报头最后附加。

当一个入站数据包到达时，它从网卡硬件向上穿过各个层。如图 5-1 所示，每一层的协议会：（1）读取由发送方同一协议填充的报头，（2）使用提取的信息处理它们，（3）剥离已处理过的报头，（4）将数据包向上推送到下一层。每一层都会发生这个过程，直到有效负载到达应用层。

![](img/510729_1_En_5_Fig1_HTML.png)

*图 5-1 协议报头的处理*

对于应用层以下的每一层，操作系统（或库）负责处理由主机发送或接收的数据包。因此，这些层中的 ID 用于标识主机本身（在不同的网络中）。然而，在应用层中，存在多个可执行实例（即，应用程序，例如`postfix`、`nginx`、`ssh server`、`Manyface`等），因此我们需要另一个 ID 来标识它们。

为了将数据包传递到特定的应用程序——例如，将传入的电子邮件传递给`postfix`，将 HTTP 请求传递给`Nginx`，将 SSH 提示消息传递给`Xshell`客户端，以及将订阅源传递给`Manyface`——我们使用客户端和服务器之间约定的端口号。由于网络协议栈需要在数据包到达应用层（第五层）之前知道其目标进程，因此端口号定义在第四层。

常见的服务器有默认的端口号，所有想要与这些服务器通信的客户端，在发送至远端主机上运行的服务器进程的出站数据包中，都会隐式地包含预定义的端口号（目标端口）。例如，`80`用于 HTTP，`22`用于 SSH，`25`用于 SMTP（电子邮件）。一个进程（无论是服务器还是客户端）可以监听任何端口号，只要该号码尚未被其他进程绑定。否则，端口绑定 API 会引发一个“端口冲突”异常，导致进程失败。

由于客户端具有临时性，应用程序使用临时端口号（通常是非常大的数字以避免端口冲突）。当客户端进程初始化时分配端口，当进程终止时释放端口。客户端在运行时，在其发送的第一个数据包（源端口）中告诉服务器其临时端口，因为所有网络会话总是由此类客户端初始化；否则，服务器无法知道客户端的端口号。

现在我们已经介绍了一些用于指示数据包目的地的 ID。总结一下，第二层的 MAC 地址和第三层的 IP 地址用于定位机器；第四层的端口号用于识别主机内的进程。这几乎就是我们所需了解的所有网络 ID。比想象的要简单，对吧？

接下来，我们将逐一详细介绍每个重要的协议。为了加深对核心概念的理解，我们还准备了一些通过检查数据包来进行的动手实验。强烈建议设置好网络检查工具并亲自进行这些实验。

### 5.1.1 TCP

TCP 的目的是在两个节点之间提供连续且可靠的数据传输。让我们举个例子：数据“abc”从一端发送（实际上，它是二进制数据而非 ASCII 码），但不知何故，另一端接收到了“bac”。这是乱序数据包的情况。另一个例子：数据发送为“abc”，但接收到了“abbccc”，这称为重复。最后一个例子：同样是“abc”，但只接收到了“ac”，这是丢包。更糟糕的是，由于网络不可预测的特性，所有上述情况可能会同时发生。无论出现何种情况，TCP 的目的就是恢复接收到的数据，使其还原为“abc”。

TCP 的解决方案很直接——给数据包打上标签。通过这样做，每个数据包都被标记了一个有序的唯一编号，即序列号。利用这些编号，TCP 可以通过对乱序包进行重新排序、对重复包进行去重，以及在丢包时请求重传，来恢复原始数据。为了就这些编号达成一致，会使用三次握手。序列号包含在附加到每个 TCP 段（`TCP segment`）的 TCP 报头中。

![](img/510729_1_En_5_Fig2_HTML.png)

*图 5-2 TCP 报头*

TCP 报头如图 5-2 所示。我们已经非常简要地介绍了（源端口和目的端口）是什么。其他值得关注的字段包括确认号（`acknowledgment number`）、`SYN`、`ACK`、`FIN`和窗口大小（`Window size`）。我们将在以下各节中介绍它们。

#### 5.1.1.1 三次握手（建立连接）

三次握手是所有 TCP 连接的前奏。如前所述，三次握手的主要目的是协商通信双方报文段的序列号。让我们观察一个真实的网络请求。在此过程中，我们还将对照`tcpdump`的输出结果与 TCP 头部中的相应字段。

首先，打开两个命令行窗口，分别执行`curl holmeshe.me`和`sudo tcpdump -ntS host holmeshe.me`。清单 5-1 展示了 tcpdump 的输出。

```
```

## 三次握手

```
IP 10.10.0.194.64608 > 104.248.189.33.80: Flags [S], seq 271799524, win 65535, options [mss 1360,nop,wscale 6,nop,nop,TS val 907211967 ecr 0,sackOK,eol], length 0 // ----------------> 1)

IP 104.248.189.33.80 > 10.10.0.194.64608: Flags [S.], seq 417121955, ack 271799525, win 65160, options [mss 1336,sackOK,TS val 4054341923 ecr 907211967,nop,wscale 7], length 0 // -----> 2)

IP 10.10.0.194.64608 > 104.248.189.33.80: Flags [.], ack 417121956, win 2048, options [nop,nop,TS val 907212224 ecr 4054341923], length 0 // ------------------------------------> 3)
```

前三个报文段就是三次握手的三个步骤：SYN、SYN-ACK 和 ACK。SYN 和 ACK 是 TCP 头部中用于标识报文段类型的标志位。下面我们详细解释每一步的工作原理。为了更具体地说明设置过程，我们涉及两个端点：一个是客户端（即编写本文的笔记本电脑），另一个是托管作者个人博客的服务器。

三次握手通常由客户端发起：

1.  第一步称为 SYN。由客户端发出此请求，通过宣告其初始序列号（即`seq 271799524`，对应 TCP 头部中的序号字段）来初始化连接。在`tcpdump`输出中，通过`Flags [S]`表示这一步，意味着 TCP 头部中的`SYN`标志已被置位。

2.  第二步称为 SYN-ACK，是服务器对第一个 SYN 的响应。这一步（a）通过将序号加 1（即`ack 271799525`）并发回响应来确认第一个 SYN 请求；（b）宣告服务器的序列号（即`seq 417121955`）。这里的`Flags [S.]`表示 TCP 头部中的`SYN`和`ACK`两个标志均已置位，表明这是一个 SYN-ACK 报文段。

3.  最后一步称为 ACK。由客户端再次发出，用于确认上一步的 SYN（来自服务器）。同样，通过将接收到的序号加 1（即`ack 417121956`）并发回确认来实现。这一次，只有`ACK`标志被置位（`Flags [.]`）。

完成序列号交换后，双方即可对后续到来的数据包设定预期，并据此对前述异常网络行为采取相应措施。这样一来，应用层就总能接收到按序排列的可靠数据包流。

计算机科学充满了权衡。TCP 便是其中之一，而可靠传输的代价就是延迟。数据包重排和去重操作需要耗时。由于互联网的 RTT（往返时间）通常为几十到几百毫秒，重传和三次握手会消耗更多时间。事实上，三次握手是影响性能最显著的因素之一，因为（1）它将 RTT 放大了三倍，（2）它会阻塞首屏体验。表 5-1 列出了一些经验值。

### 表 5-1 延迟及其影响

| 100–200 毫秒 | 可感知 |
| --- | --- |
| > 200 毫秒 且 < 1 秒 | 卡顿 |
| > 1 秒 | 接近失败 |

❄ 三次握手必须完成，之后其他一切才能开始。现在让我们来做一道简单的算术题；在同一大洲内，延迟可能在 30 到 100 毫秒之间。❄ 仅三次握手引入的延迟就超过了第一个阈值，用户在打开应用后会立即感到卡顿。不，并非立即，而是延迟约 90~300 毫秒之后，这并没有好到哪去。

通常有两种方式缓解这个性能瓶颈：（1）优化协议本身；（2）优化应用（例如使用离线内容）。我们将在第 5.1.5 节讨论一些协议启发式方法。离线模式将在第 5.3.1 节实现。

#### 5.1.1.2 滑动窗口

在`tcpdump`输出中，`win`被称为滑动窗口。基本上，滑动窗口是服务器负载的一个指标；该数值越大，表示负载越小，因而性能越好。`win`为 0 表示服务器已满载，所有客户端应停止发送任何数据包。

从技术上讲，滑动窗口是可用缓冲区的大小。该缓冲区作为一个中间位置，用于暂存到达的数据包。当服务器进程活动时，它会从缓冲区读取数据包并进行处理。这个动作会逐渐清空缓冲区。因此，如果服务器进程负载过高，无法及时从缓冲区取出数据包，可用缓冲区大小就会减小。这种情况继而反映为`win`值的减小，客户端在响应 TCP 头部中捕获到这个信号后，会减慢请求发送速度。

缓冲区膨胀是缓冲区大小常见的一种错误配置，可能发生在路径上的所有跳点和网络栈的所有层，其中就包括 TCP 缓冲区。有时，缓冲区膨胀是一种善意但错误的做法，即![](img/510729_1_En_5_Figa_HTML.gif)为了减少丢包、让性能数据看起来好看。缓冲区膨胀实际上夸大了处理能力，导致服务器过度承诺。这会造成延迟不稳定，有时更糟糕的是，会导致服务彻底崩溃。我们来稍微详细说明一下。

假设服务器进程此时正被一个“大象流”过载，因此无法及时响应任何新到达的数据包。在缓冲区膨胀的设置下，这种情况被夸大的缓冲区大小所掩盖；因此，客户端会继续发送请求。

> *网络编程中最棘手的一些挑战，源于客户端和服务器对同一状况感知不一致。*
> *——Holmes*

这会导致延迟尖峰。在最坏的情况下，当服务器处于极高负载时，缓冲区中的所有数据包会在某一时刻全部超时，后续客户端发送的所有请求也将如此，从而引发前述的服务崩溃——基本上就是零可用性，这与我们追求**零崩溃**的目标完全背道而驰。

![](img/510729_1_En_5_Figj_HTML.gif) 因此，如果你的应用出现了上述任何情况，请提醒你的运维人员首先检查是否存在缓冲区膨胀。

#### 5.1.1.3 拥塞控制

> *这就像倒车时，只有听到碰撞声才停下来。*
> ——霍姆斯

滑动窗口旨在限制客户端请求，以避免服务器过载；而拥塞控制则是限制客户端请求，以避免网络过载。从技术上讲，拥塞控制采用了另一个名为拥塞窗口（`CWND`）的窗口。与滑动窗口不同，拥塞窗口仅存在于算法中，其状态不会体现在 TCP 头部。基本上，该算法会 (1) 初始时非常缓慢地发送数据包，(2) 逐步提高请求速度，(3) 在收到诸如丢包等特定信号时减慢速度，然后从步骤 1 重复。这就是反复探测网络瓶颈的方式。

第一步称为慢启动。对于相对较大的有效载荷，❄ 慢启动会对最初的几个请求增加额外的 RTT。我们在图 5-3 中展示了拥塞控制。

![](img/510729_1_En_5_Fig3_HTML.jpg)

图 5-3 `initcwnd` 为 10 时的 TCP 流量

如果我们通过运行以下命令手动增加拥塞窗口：

```
sudo ip route change default via 104.248.176.1 dev eth0  proto static initcwnd 150
```

这会产生一条更陡峭的曲线，并在吞吐量方面提供更好的初始速度。相应的图表如图 5-4 所示。

![](img/510729_1_En_5_Fig4_HTML.jpg)

图 5-4 `initcwnd` 为 150 时的 TCP 流量

除了导致初始 RTT 增加的慢启动之外，❄ 拥塞控制的另一个性能损失源于其拥塞检测机制——丢包。这是因为丢包是已经发生的事件的信号，而不是即将发生的事件的信号。这就像倒车时，只有听到碰撞声才停下来。

#### 5.1.1.4 四次挥手（关闭连接）

四次挥手是三次握手的对应过程，用于断开 TCP 连接。在此过程中，一方 (a) 在完成数据发送后应发出一个 `FIN` 段，另一方 (b) 在收到后需要进行确认。然后，在某个时刻，(b) 在其发送也完成后发送 `FIN`，最后 (a) 需要进行确认以完全终结连接。列表 5-2 展示了四次挥手的过程。

```
IP 10.10.0.194.51255 > 104.248.189.33.80: Flags [F.], seq 1181238171, ack 331510598, win 2048, options [nop,nop,TS val 2437516076 ecr 4174449536], length 0

IP 104.248.189.33.80 > 10.10.0.194.51255: Flags [F.], seq 331510598, ack 1181238172, win 509, options [nop,nop,TS val 4174449792 ecr 2437516076], length 0

IP 10.10.0.194.51255 > 104.248.189.33.80: Flags [.], ack 331510599, win 2048, options [nop,nop,TS val 2437516325 ecr 4174449792], length 0
```

列表 5-2 四次挥手

首先，与 `SYN` 和 `ACK` 一样，`FIN` 也是 TCP 头部中用于指示数据包类型的标志之一。

如前所述，教科书中四次挥手的标准流程是 (1) FIN，(2) ACK，(3) FIN，(4) ACK。这保留了半关闭的选项，即被动关闭方即使在收到 FIN 后仍可以发送更多数据。然而，在现实世界中，`tcpdump` 的输出看起来就像前面给出的那样，其中 ACK 和 FIN 被合并在一起，使其实际上成为与用于建立连接的三次握手完全对称的三次握手。

#### 5.1.1.5 杂项

接下来，我们简要介绍其他一些头部标志：

1.  `PSH` 表示绕过缓冲区，将数据段直接传递给接收方（可以是服务器或客户端）的进程。
2.  `RST` 类似于 `FIN`。区别在于它代表连接的异常关闭。常见情况包括：没有进程监听指定的端口、向已关闭的连接发送数据包、重复的 FIN 等。
3.  数据偏移量表示 TCP 段的有效载荷从何处开始。

最后，我们来看 TCP 的“流”特性。如果你需要在应用中编写 socket，请注意 TCP 流量有时会聚合单个数据段，这意味着 ![](img/510729_1_En_5_Figb_HTML.gif) 每次 `read()` 返回的大小可能与 `send()` 发送的大小不同，这可能是由各种中间因素引起的。因此，所有基于 TCP 的应用层协议都需要指明其每个请求段的长度，就像 HTTP 有 `Content-length` 头部一样（HTTP 头部将在第 5.1.2.2 和 5.1.2.3 节讨论）。让我们来看图 5-5 中一个 TCP 聚合的例子。请注意，HTTP 将在下一节讨论。

![](img/510729_1_En_5_Fig5_HTML.png)

图 5-5 TCP 数据包聚合

在上述虚构的例子中，接收方应 (1) 在第一次 `read()` 时，根据 `Content-length` 头部读取 `HTTP request one`，(2) 将 `HTTP reques` 保存在应用缓冲区中并等待下一个数据段，(3) 当最后一个数据段到达时，将保存的值与 `t two` 拼接起来。

### 5.1.2 HTTP/1.1

> *简约制胜。就是这么简单。*
> —霍姆斯

HTTP/1.1 是构建在 TCP 之上的应用层协议（为简洁起见，后续章节将使用 HTTP 来指代）。它最初被设计为一种基于纯文本的协议，目的非常简单——超文本网页展示。因此，它是基于文本的，因此性能不如基于二进制的网络传输，例如原始 TCP 和 Protocol Buffers。然而，由于其极度的简单性和通用性，HTTP 及其衍生协议（HTTPS、HTTP 2.0 等）的使用已从其最初的领域——网站，扩展到当今互联网的几乎所有部分；视频流、各种移动和桌面应用都在使用它。

注意

`JavaScript` 是另一个虽然最初极为简单和灵活但却取得成功的技术范例。`React Native` 是另一个例子。

#### 5.1.2.1 HTTP 基于文本

在 `HTTP` 中，客户端向服务器发送请求以获取资源。通常，资源分为两种类型：**静态资源**和**动态资源**。文本和图像是静态资源的示例，可以通过资源标识符（即 `URI`）定位。另一方面，动态资源更为复杂，它们可能是服务器端渲染的 `HTML`，或由数据库组合而成的 `JSON` 响应。因此，客户端通常需要随请求附加额外信息，以便服务器能够应答所需数据。这些额外信息被称为**查询参数**。

让我们借助老朋友 `tcpdump` 来观察一个实际的 `HTTP` 请求。这次，我们添加 `-A` 参数来查看完整的负载（列表 `5-3`）。

1.  请求的 `HTTP` 头部起始处。我们可以看到这是一个 `HTTP 1.1` 协议下的 `GET` 请求。注意，TCP 头部中设置了 `PSH` 标志，这意味着该数据包需要绕过缓冲区并立即处理。
2.  `HTTP` 请求头部的结束处。在 `HTTP` 中，使用换行符标记头部的结束。我们将在 5.1.2.2 节中详细检视 `HTTP` 请求头部。
3.  `HTTP` 响应头部的起始处（5.1.2.3 节）。
4.  `HTTP` 响应头部的结束处，同样以换行符标记。
5.  `HTTP` 响应体。我们可以看到它是纯文本格式的 `HTML`。

```
... // 省略三次握手

IP 10.10.0.194.57805 > 104.248.189.33.80: Flags [P.], seq 2941389973:2941390048, ack 1652671737, win 2048, options [nop,nop,TS val 1347624543 ecr 3297846], length 75: HTTP: GET / HTTP/1.1

....E.....@.@.     .

..h..!...P.R..b.......K......

PS._.2R6GET / HTTP/1.1 // ---------------------------------> 1)

Host: holmeshe.me

User-Agent: curl/7.64.1

Accept: */*

// --------------------------------------------------------> 2)

IP 104.248.189.33.80 > 10.10.0.194.57805: Flags [.], ack 2941390048, win 509, options [nop,nop,TS val 3298098 ecr 1347624543], length 0

....E..4i.@.'..Dh..!

...P..b....R.............

.2S2PS._

IP 104.248.189.33.80 > 10.10.0.194.57805: Flags [P.], seq 1652671737:1652672135, ack 2941390048, win 509, options [nop,nop,TS val 3298098 ecr 1347624543], length 398: HTTP: HTTP/1.1 301 Moved Permanently

....E...i.@.'...h..!

...P..b....R.......s.....

.2S2PS._HTTP/1.1 301 Moved Permanently // -----------------> 3)

Server: nginx/1.14.0 (Ubuntu)

Date: Mon, 04 Oct 2021 11:18:48 GMT

Content-Type: text/html

Content-Length: 194

Connection: keep-alive

Location: https://holmeshe.me/// --------------------------> 4)

 // -------------------------------------------------> 5)

301 Moved Permanently

301 Moved Permanently

nginx/1.14.0 (Ubuntu)

... // 省略四次挥手
```

列表 5-3 一个 HTTP 请求

## 5.1.2 `HTTP`

如上例所示，最常见的 `HTTP` 请求方法称为 `GET`。在此方法中，参数直接附加在资源标识符（`URI`）之后。一个典型的 `HTTP` 动态请求示例如下：`https://holmeshe.me/05apps/feeds?count=5&by=lily`。

让我们剖析其组成部分：

1. `https://` 称为**协议**。
2. `holmeshe.me` 是**域名**。
3. `/05apps/feeds` 称为**路径**或 **API**。
4. `count` 和 `by` 是**查询参数**。

另一种方法是 `POST`。在 `POST` 中，参数附加在 `HTTP` 头部之后的请求体中。这可以有效避免参数过长而无法放入 `URI` 的情况。其他类型的 `HTTP` 请求包括 `PUT` 和 `DELETE`，用于修改服务器状态的请求。

`URI` 中的某些字符是保留字符。例如，换行符用作 `HTTP` 头部和主体之间的分隔符，`/` 用作路径中各组成部分的分隔符，`?` 是路径和参数之间的分隔符，`=` 是参数键与其值的连接符，`&` 是参数之间的分隔符，等等。因此，当这些字符作为普通字符串出现在参数值中时，我们需要一种方式来转义它们。在 `JavaScript` 中，我们可以使用 `encodeURIComponent` 来实现此目的。

也可以在请求中使用二进制数据。例如，在 `PUT` 请求中发送图像内容。一种更简单的方法是使用 `Base64` 算法，该算法可以将二进制数据块高效地转换为一段纯文本。除了 `Base64` 之外，`HTTP` 在设计上也支持将二进制数据作为其主体，这将在 5.1.2.3 节中简要讨论。我们也可以直接将二进制数据附加在 `HTTP` 头部之后，但这并不常见。

`HTTP` 头部同样是基于文本的，因此可以直接阅读。然而，通过 `tcpdump` 读取与二进制输出混合在一起的 `HTTP` 负载仍然有些不便。对于 Web 开发人员来说，调试 Web 应用程序时，浏览器就足以检查流量。对于我们应用开发者来说，可以使用 `Fiddler` 或 `Charles` 等工具来代理 `HTTP` 流量，以便方便地检查流量。在本书中，我们将使用 `mitmproxy`，这是一个开源的 `HTTP` 代理和检查工具。

让我们使用 `mitmproxy` 观察一个典型的 `HTTP` 请求，并借此讨论一些头部字段，以更好地理解该协议（图 `5-6` 至 `5-8`）。

![](img/510729_1_En_5_Fig8_HTML.jpg)

图 5-8：一个典型的 `HTTP` 响应（第二部分）

![](img/510729_1_En_5_Fig7_HTML.jpg)

图 5-7：一个典型的 `HTTP` 响应（第一部分）

![](img/510729_1_En_5_Fig6_HTML.jpg)

图 5-6：一个典型的 `HTTP` 请求

从检查的流量中，我们可以看到请求和响应中填充了键值对内容，例如 `Host: holmeshe.me`。这些就是 `HTTP` 头部。头部的值称为**指令**，它们定义了流量的某些属性或行为。

接下来，我们将介绍一些常见的头部及其关联的指令。

### 5.1.2.2 常见请求头

我们先来看一些常见的请求头：

1. 我们最应该关注的首要信息是 `200 OK`。这被称为 HTTP 状态码，200 表示成功。我们将在 5.1.2.4 节中进一步讨论更多关于状态码的内容。
2. `HTTP Version HTTP/1.1` 指明了当前的 HTTP 版本。我们将在 5.1.5 节中讨论这个版本的缺点，并简要介绍 HTTP 2.0。
3. `Host` 表示正在请求的主机名。
4. `User-agent` 是客户端（浏览器）的签名。
5. `Accept` 是此客户端期望的响应格式，例如 HTML 和 XML。
6. `Cookie` 用于存储跨请求数据。这些数据通过同一个请求头来回传递，因此实现了跨请求。在实践中，用户会话通常由客户端的 Cookie 来表示。
7. 另一个非常常见但本请求中未包含的请求头是 `X-Forwarded-For`，也称为 `XFF`。此请求头只能从服务端观察到，因为它是由非匿名 HTTP 代理（或反向负载均衡器）附加的，用于指示原始 IP 地址。
8. 另一个有趣的请求头是 `Connection: keep-alive`。在传统的 HTTP 模式下，每个请求都会发起一个新的 TCP 连接，如前所述，每个连接都需要三次握手，并受慢启动影响。通过指定 `Connection: keep-alive`，对同一主机名的所有请求将共享一个连接，从而为后续请求节省了几次往返时间。当然，服务器需要支持持久连接才能启用此优化。如图 5-7 所示，服务器通过在 HTTP 响应中包含相同的请求头来声明它可以接受持久连接。

**注意** 此时，如果同时运行 `tcpdump`，你会发现在最后一次响应结束后仍然观察不到 FIN。只有当关闭浏览器（或 Nginx 服务器）时，我们才能观察到 FIN。这是 `Connection: keep-alive` 的副作用。请注意，代表终止进程发送 FIN 是主流操作系统的行为。

### 5.1.2.3 常见响应头

接下来，我们来看 HTTP 响应：

1. `Server` 是提供响应的 Web 服务器签名。此处，我们使用的是 Nginx。
2. `Content-type` 是响应体的实际格式，它必须符合请求头 `Accept` 中的期望格式之一。这也被称为 MIME 类型。如前所述，HTTP 具有高度通用性。除了 `text/html`，如前文简要提及，它甚至支持二进制负载作为 HTTP 响应体。为了采用这种方式，我们首先将 `application/octet-stream` 设置为 `Content-type`。然后，我们可以使用自己偏好的二进制格式，例如 Protocol Buffer，作为负载。这样，我们既能享受 HTTP 服务器易于设置的优势，又能获得二进制数据传输的效率。可谓两全其美。
3. `Content-encoding` 表示内容已使用 gzip 压缩，因此客户端在读取响应体之前需要先解压。
4. 我们在上一节已经介绍过 `Connection: keep-alive`。
5. 另一个有趣的响应头是 `Transfer-Encoding: chunked`。这是 HTTP 1.1 中的一项优化，用于将单个大请求分块传输。因此，在处理请求时，双方所需的缓冲区都更小。在非分块的情况下，请求头中则需要包含前面提到的 `Content-Length`。

**注意** 对于分块传输的请求，每个数据块的大小都包含在 HTTP 请求中，因此可以省略表示整个请求大小的 `Content-length`。

### 5.1.2.4 HTTP 状态码

我们已经看到了表示成功的 `200` 状态码。然而，大多数状态码用于在出现问题时指明原因。我们将状态码分类如下。此处，我们只列举实践中常见的状态码，省略了与茶壶或咖啡机相关的内容。

**2xx 系列表示“一切正常”：**

1. `200 Ok`（前面已见过）。
2. `201 Created` 表示“已创建”，是 PUT 请求成功的结果。

**3xx 系列表示重定向：**

> **注意** 网页也可以返回一个 JavaScript 文件来执行重定向。因此，在观察到重定向时，并不一定总是期望 3xx 状态码。

1. `301 Moved Permanently` 表示请求的资源已被永久移动。所有后续请求都应使用响应头 `Location` 中指示的新 URL。`301` 可能是最常用的 3xx 系列状态码，用于统一域名、强制使用 HTTPS、将旧域名迁移到新域名等目的。
2. `302 Found` 不如 `301` 常见。它表示请求的资源已被临时移动。收到此状态码后，后续请求仍可使用旧 URL。
3. `304 Not Modified` 表示上次获取资源后，该资源未被修改；因此，客户端可以使用缓存的值。我们将在 5.1.2.5 节中详细讨论缓存控制。

**4xx 系列表示客户端错误：**

1. `400 Bad Request` 表示请求格式未通过健全性检查。
2. `401 Unauthorized` 表示未授权。
3. `403 Forbidden` 与 401 类似。它可能表示已授权的权限不足。
4. `404 Not Found`。
5. `429 Too Many Requests` 表示客户端发送的请求数量超过了阈值。

**5xx 系列表示服务器端错误：**

1. `500 Internal Server Error` 是一个通用状态（错误）码。服务器端任何层发生的所有未知异常都可能通过此状态码暴露出来。
2. `502 - 504` 这些错误与服务器端调试更相关。当代理服务器（nginx/caddy 等）后面的工作进程崩溃或过载时，会出现这些错误。对于应用端，在收到此状态码后，我们只能重试失败的请求。我们将在 5.4 节中研究重试机制。

### 5.1.2.5 缓存控制

`RTT` 是网络性能最关键的瓶颈。因此，最好将内容靠近用户，以减少或完全消除 `RTT`。缓存是实现此目的最有效的方法之一。

HTTP 通常引入两层缓存：本地缓存和远程缓存。本地缓存保存用户请求过的数据，因此同一用户对相同数据的后续请求可以直接从缓存中检索数据，从而受益。例如，浏览器缓存可能会保存之前请求过的图像，当同一网页或其他网页引用该图像时，直接显示它。

另一方面，远程缓存在通常部署在离用户非常近的服务器上运行。最突出的远程缓存是部署在边缘网络上的 CDN。每个 CDN 服务器负责同一地理邻近区域内的一组用户，并填充该组中任意用户请求的数据。因此，同一组中所有其他用户的后续请求都可以从中受益。除了 CDN，HTTP 代理也可以启用缓存，为使用同一代理的用户提供服务。一般来说，缓存可以缩短原本会命中远程服务器的请求。

**注意**

缓存同时带来两个好处：(1) 它通过将内容靠近用户来降低延迟；(2) 它通过缩短请求路径来减轻服务器负载。因此，利用缓存系统是服务端架构中最值得探讨的话题之一，因为服务器容量始终是一种稀缺资源。缓存的一个缺点是它只能提供静态内容。

缓存控制头部同时影响本地缓存和 CDN。它可以包含在请求和响应 HTTP 头部中。以下是缓存控制的一些常见指令：

1. `private` 表示内容应仅保存在本地缓存中，而不能保存在诸如 CDN 之类的中间缓存中。通常，这表示隐私敏感数据。
2. `public` 表示内容可以保存在任何地方。
3. `no-cache` 这个名称相当具有误导性。它并不意味着“禁止缓存”，而是“从缓存读取，但始终向服务器验证其有效性”。这意味着标记为 `no-cache` 的请求仍然会发送到服务器，如果内容没有改变，服务器可以返回 304 响应。这可以节省一些用于传输服务器响应负载的 RTT。其中一个缓存有效性标志是 `ETag`。
4. `ETag` 不是缓存控制指令，而是一个独立的 HTTP 头部。这个标签由源服务器在获取资源时给出。当资源更新时，它会随之改变。`ETag` 可用于验证缓存中的内容。更具体地说，只有当请求中嵌入的 `ETag` 与服务器上的 `ETag` 不匹配时，服务器才会返回包含内容的完整响应。
5. `no-store` 才是真正的“禁止缓存”标志。设置后，所有请求将始终命中源服务器。这个标志可能仅在调试阶段有用。
6. `max-age` 表示内容在多长时间内被视为有效，之后必须从源服务器重新获取。

### 5.1.2.6 HTTP API 设计

最终，网络技术栈会以 Web API 的形式呈现给应用程序开发者。从技术上讲，Web API 是预定义的 HTTP 请求和响应，应用程序通过它与服务器通信。提醒一下，HTTP 请求和响应由 URI、负载和 HTTP 头部组成。

`REST` 是一种构建基于 HTTP 的 API 的方法。`REST` 的理念是利用 HTTP 不同的构建块来进一步分离 HTTP 请求中的关注点：URI 用于指示资源（名词）；请求方法（第 5.1.2.1 节）用于指示动作（动词）。此外，HTTP 状态码（第 5.1.2.4 节）可以自然地指示结果。

就资源而言，我们需要使用 `https://holmeshe.me/05apps/feeds` 来指示资源。在 URI 中添加任何动词，例如 `https://holmeshe.me/05apps/getFeeds`，可能是不合适的。

另一方面，动作应该由 HTTP 方法来表示。在 `REST` 中，`GET` 用于指示获取请求，`POST` 用于创建条目请求。`DELETE` 和 `PATCH` 分别用于删除和更新请求。

`GraphQL` 没有对 HTTP 协议本身施加约束，而是仅对负载进行操作以优化 API 结构。`GraphQL` 定义了一种类似于 SQL 的图形查询语言。HTTP 查询被分类为 *query*、*mutation* 和 *subscription*，这些都在负载中标记。这些名称不言自明。`GraphQL` 相对于传统 API（无论是否为 REST）的主要改进在于其响应负载的动态粒度。在 `GraphQL` 中，数据响应是按需动态构建以适应该请求的。

`GraphQL` 引入了客户端和服务器之间另一个维度的划分，这种划分与服务的组合方式无关。这一层在工程灵活性和性能改进方面提供了巨大潜力。因为可以通过 `GraphQL` 以低成本满足频繁的需求，(1) 将多个请求聚合为一个以节省 RTT，或 (2) 移除应用程序中未使用的字段以节省带宽。

版本管理是 Web API 的另一个重要方面。HTTP 协议提供了三个可以放置版本信息的地方：HTTP 头部、URI 路径和参数。我们可以选择我们认为最酷的一个。版本管理中更重要的是两种场景，即发布时和弃用时。让我们逐一分析。

当从应用端发布新的 API 支持时，服务器端应该 100% 发布该 API。然后我们要做的是 (1) 在应用可执行文件中嵌入两个版本（当前版本和目标版本）的支持，(2) 使新版本处于非激活状态，以及 (3) 借助远程配置（例如 Firebase）逐步发布新版本。

当弃用一个旧 API 时，服务器可能同时运行多个版本来支持那些不愿升级的用户。当最旧 API 的用户数量减少到某个阈值时，服务器端决定释放该 API 的计算和运维资源。此时，我们 (1) 通过远程配置关闭该 API 的支持，以及 (2) 使用此 API 的用户将被强制升级。然后，我们就可以安全地从服务器端淘汰该 API。

## 5.1.3 `DNS`

`DNS` 是一种应用层协议。`DNS` 负责将易于记忆的域名翻译成实际的 IP 地址。让我们看看 `DNS` 查询的实际运作过程。

首先，我们需要清除 `DNS` 缓存：

```

# DNS 查询抓包分析

首先，刷新本地 DNS 缓存：

```
sudo dscacheutil -flushcache; sudo killall -HUP mDNSResponder
```

接下来，我们在端口 53 上运行 `tcpdump`：

```
sudo tcpdump -nt -s 502 port 53
```

在另一个终端上，使用 `curl` 访问 `holmeshe.me`：

```
curl holmeshe.me
```

然后，在运行 `tcpdump` 的终端上会输出以下内容（清单 5-4）：

```
IP6 2404:f801:10:102:8000::223.58923 > 2001:4898::1050:5050.53: 1001+ A? holmeshe.me. (29)
IP6 2404:f801:10:102:8000::223.56909 > 2001:4898::1050:5050.53: 60392+ AAAA? holmeshe.me. (29)
IP6 2001:4898::1050:5050.53 > 2404:f801:10:102:8000::223.58923: 1001 1/0/0 A 104.248.189.33 (45)
```

**清单 5-4：检查 DNS 查询结果**

`DNS` 遍布数据中心。这一特性使其在系统弹性设计方面相比其他协议更具优势。因此，它在基于地理位置分布进行灾难恢复时非常有用。基本上，我们可以为一个 `DNS` 记录设置多个值，并选择性地移除指向出现故障的数据中心的值。更具体地说，因施工活动或地震等事故导致专用电缆断裂的数据中心，可以通过 `DNS` 将其停用。借助这种机制，客户端可以自动故障转移到健康的数据中心，从而在这些意外事件中存活下来。

`DNS` 有三个主要缺点：❄ 与 `TCP` 三次握手类似的初始延迟、![](img/510729_1_En_5_Figd_HTML.gif) `DNS` 劫持，以及 ![](img/510729_1_En_5_Fige_HTML.gif) 单点（或极少数）故障。第三个缺点影响最为严重，因为 `DNS` 的故障可能导致大规模互联网服务中断。

![](img/510729_1_En_5_Figo_HTML.gif) 实践中的一种解决方案是，嗯，完全放弃 `DNS`，直接使用 IP 地址。这并非易事，因为我们需要：(1) 在应用包和远程端同时维护一个 IP 列表文件；(2) 根据特定规则同步应用缓存中的该列表版本与远程版本；(3) 应用一种针对可用数据中心的竞速算法，以便应用端能够选择连接到理想的数据中心，同时最小化对其他所有数据中心的负载。

我们将在第 5.1.5 节讨论一些针对 `DNS` 的现代改进。由于这些改进的大部分繁重工作是在系统层面完成的，因此它们比前面提到的自定义直接 IP 方案要简单得多。

### 5.1.4 `TLS`

`TLS` 位于应用层。`TLS` 的目的是加密数据传输，使得通信两端之间的任何中间代理都无法读取或修改数据。当与 `HTTP` 结合使用时，我们就得到了运行在 443 端口的 `HTTPS`。

`TLS` 运行在 `TCP` 之上，它需要更多的 `RTT`（往返时间）来完成握手，这些握手用于在两个端点之间建立安全的通信隧道，更具体地说，是用于协商一个密钥，该密钥将用于加密握手之后的所有数据传输。这些握手也被称为密钥交换。

出于性能考虑，快速对称密钥密码学用于加密数据本身（数据量大且是长期传输），而慢速非对称密钥密码学则用于在密钥交换过程中一次性加密对称密钥。简化的密钥交换过程（以往返次数表示）如下：

1.  客户端请求一个（非对称）公钥。
2.  服务器向客户端发送一个（非对称）公钥。
3.  客户端使用该（非对称）公钥加密一个（对称）会话密钥并发送给服务器，服务器使用（非对称）私钥解密该（对称）会话密钥。

之后所有连续的通信都可以使用协商好的（对称）会话密钥进行。

实际的 `TLS` 握手要稍微复杂一些，因此也更健壮和安全。例如，客户端和服务器不是在第三次往返中直接发送会话密钥，而是在第一次和第二次往返中交换一些随机数，然后基于这些随机数共同生成会话密钥。

简化版密钥交换中未包含的关键 `SSL` 步骤是身份验证。客户端需要确保服务器是其声称的身份；否则，重要信息可能会被发送到恶意实体。这通过第二次和第三次往返来实现。在第二次往返中，服务器除了发送上述公钥外，还会发送一个证书；在第三次往返中，客户端需要在执行后续任何步骤之前，使用内嵌在客户端（浏览器或操作系统）中的信息来验证该证书。

更具体地说，客户端内嵌的信息是一小部分根证书颁发机构（`CA`）的公钥。为了验证信息，客户端需要使用该公钥将从基本信息生成的签名进行比较。这个过程可以形成链式验证，因此由根证书颁发机构所信任的证书颁发机构的签名也可以被验证。

#### 5.1.4.1 证书固定

`CA` 固定是一种将服务器证书内嵌到客户端侧的做法。这样做之后，客户端将严格只信任该固定的证书。这并不是一种推荐的做法，因为 ![](img/510729_1_En_5_Figf_HTML.gif) 证书验证失败会导致服务完全不可用。无论是有意还是被动更新证书，我们都不希望这种情况因任何原因发生。

### 5.1.5 现代互联网

面对光速这一物理极限，互联网在延迟、弹性、连续性及多路复用能力等特性上持续演进，从而带来更优的用户体验。本节将聚焦这些改进，请善加利用，打造下一款卓越应用。

#### HTTP/2

`HTTP/2` 是 `HTTP/1.1` 的增强版本。多路复用是 `HTTP/2` 的主要优化点之一。

我们建议在请求头（第 5.1.2.2 节）中启用 `Connection: keep-alive`，以节省新请求握手的 RTT 时间。但这会牺牲并发性，因为 `keep-alive` 有一个固有缺陷——队头阻塞（HOL blocking）。例如，当客户端请求三个资源（一张 PNG 图片、一个 CSS 样式表和一个 HTML 文件）时，后两者的请求必须等待第一个请求完全完成。在网络系统设计中，等待往往意味着计算能力和带宽等资源的浪费。这些资源本可用于提供更具响应性的服务（图 5-9）。

![](img/510729_1_En_5_Fig9_HTML.png)

图 5-9  
HTTP/1.1 中的队头阻塞

> **注意**  
> 为了更好地理解此问题，试想你正在快餐店排队。前面有人花了很长时间思考午餐吃什么，这就造成了队头阻塞。

另一种方案是客户端可同时发起多个连接来缓解队头阻塞，但代价是：（1）额外握手的开销；（2）给服务器带来不必要的压力，因为增加了连接数量。

> **注意**  
> 解决上述队头问题的一种方法是增加更多收银窗口。这需要增加餐厅的运营成本，以及管理层雇佣更多员工带来的压力。这是一种常见的权衡场景，无时无刻不在发生。

`HTTP/2` 的多路复用技术支持在单个连接上并行处理网络请求。网络响应以交错方式服务，而非等待队头阻塞。这也为优先服务 HTML 文件等重要资源创造了条件，从而带来更好的整体感知性能（图 5-10）。

![](img/510729_1_En_5_Fig10_HTML.png)

图 5-10  
HTTP/2 中的多路复用

> **注意**  
> 让我们回到快餐店的例子。解决队头问题的另一种方法是使用在线点餐系统中的二维码。现在每个人都可以同时点餐，无需再等待前面的人。这是一种突破性场景，只有天才的头脑配合坚定的执行力才能实现。

`HTTP/2` 引入的其他优化包括头部压缩和二进制协议，这使得 `HTTP/2` 远优于 `HTTP/1.1`。

> **注意**  
> 人们常说计算机科学中万物皆需权衡。然而，总有一些例外能实现突破。像 `HTTP/2` 这样的优秀设计，既利用了 `keep-alive` 的低开销，又发挥了并行的高吞吐量。正如本书多次提到的，**React Native** 是此类突破的又一典范。

#### ECN（显式拥塞通知）

如前所述，现有的拥塞控制将丢包作为降低发送速度的信号。但丢包既是信号也是代价，因为它会导致重传，增加不必要的 RTT 和总体延迟。如果说拥塞控制就像倒车时听到碰撞声才停车，那么 ECN 就是倒车雷达。

在 ECN 中，瓶颈网关会通过在 IP 头部设置标志位，提前通知发送端。此外，启用 ECN 的网关将受益于更精细的队列算法，从而最大程度减少缓冲区膨胀。

#### IPV6

`IPV6` 是网络层上 `IPV4` 的替代方案。与 `IPV4` 不同，`IPV6` 拥有近乎无限的地址空间。它通过消除 NAT 带来更佳性能。事实上，苹果多年来一直在强制要求支持 `IPV6`。对于不支持 `IPV6` 的服务器，我们可以使用 `NAT64` 来测试客户端的 `IPV6` 能力。不过，最好让客户端和服务器都支持它。

#### 多路径 TCP

在移动网络世界中，网络缺失是常态而非例外。多路径 TCP 通过同时建立多个“子流”，并共享 Wi-Fi 与蜂窝网络的连接和带宽，来缓解此问题。这在 Wi-Fi 信号减弱（如用户离开 Wi-Fi 覆盖范围）的场景中非常有用。否则，上述提到的 DNS 查询、TCP 握手和 TLS 握手将因网络切换而重新执行，用户将体验到显著的延迟。

#### QUIC 与 HTTP/3

`QUIC` 是基于现有 TCP 协议栈之上所有优化的又一次升级。事实上，它有潜力完全取代现有的 `TCP/HTTP` 协议栈，使互联网响应更迅速：

1. `QUIC` 基于 UDP，可在用户空间实现。
2. `QUIC` 合并了传输层握手（原由 TCP 负责）和密钥交换（原由 TLS 负责）过程。这种聚合减少了所需的 RTT 次数，因此速度更快。
3. `QUIC` 还整合了前述优化，例如头部压缩、显式拥塞通知，以及更重要的——多路复用。

### 5.1.6 关键要点

在本节中，我们详细介绍了网络协议栈中与应用开发直接相关的关键路径。首先，我们简要介绍了 TCP/IP 的基本概念。然后，我们手动详细检查了网络协议栈中的核心协议，即 TCP、HTTP、DNS 和 TLS。在讨论过程中，我们还强调了每个协议的重要特性，例如拥塞控制、缓冲区膨胀、保活、缓存控制、队头阻塞等。最后，我们将这些教科书式的协议与当今网络工程的最新更新联系起来，实现了融会贯通。

你可能已经注意到，在讨论每个协议的性能方面时，我们强调了延迟和往返时间，而很少提及带宽。这是因为在大多数情况下，带宽并非瓶颈，除非你正在开发像流媒体这样对带宽有巨大需求的服务。尽管如此，在可能的情况下减少不必要的带宽消耗总是一个好习惯。

你可能还注意到，我们并未像其他章节那样强调具体实践。这是因为一些现代互联网特性，如 IPv6 和 HTTP/2，涉及到服务器端的设置，这并非本书的重点。此外，一些特性，如 QUIC，在本书编写时尚未投入生产。好消息是，iOS 和 Android 生态系统正在紧密跟进，并在客户端侧天然支持其中一些特性。例如，`NSURLSession` 开箱即用地支持多路径、HTTP/2 和 IPv6。你将很快看到（第 5.2.2 节），React Native 的 `fetch()` 也受益于这些特性，因为它是在 `NSURLSession` 之上实现的。

本节远非网络编程的完整指南。相反，我们实现了三个主要目标：(1) 了解网络协议栈的构建模块是什么，(2) 理解关键的网络瓶颈是什么，以及 (3) 在网络编程中利用新的互联网启发式方法。

网络编程是一个有趣的课题，其中充满了众多机遇和巨大潜力，使我们能够以更少的带宽消耗，让应用拥有更出色的性能和更快的响应速度。在互联网的大背景下，跨平台移动开发的最佳网络编程实践尚未明确。本节及后续章节的主要目的之一，就是为你探索这些最佳实践奠定基础。

让我们保持渴望，继续探索。

## 5.2 JavaScript 层的网络编程

### 5.2.1 异步操作

通常，异步有两个层面的含义：(1) 解除慢速操作的阻塞，以及 (2) 非线性地触发事件。在操作系统术语中，事件也被称为中断，它可以表示一个传入的网络数据包、一次时钟滴答，或者仅仅是一次鼠标点击。从技术上讲，事件中断当前进程，暂停下一条 CPU 指令的执行，并“异步地”调用一个预定义的代码块（也称为事件处理程序）。

在应用层面，这个概念本质上是相同的。

狭义上讲，异步解决了应用开发中的一个基本难题：UI 线程上的阻塞操作（主要是 I/O）。无论你正在开发什么类型的应用（带有 UI 的），如嵌入式系统、移动应用、游戏或网页，其底层都有一个用于计算屏幕渲染的“循环”。如果这个“循环”被一个慢速操作（例如网络交互）阻塞，UI 将会被冻结。因此，通常的做法是将等待操作卸载到其他线程。这正是异步操作的用武之地。

#### 5.2.1.1 Promise

在 JavaScript 中，异步操作是通过一个称为 **promise** 的对象来执行的，它字面上反映了一个对未来的承诺。

`Promise` 对象接受一个闭包作为参数，该闭包执行慢速操作，反过来，它接收两个闭包参数 `resolve` 和 `reject`。在操作结束时，根据操作成功或失败，分别调用 `resolve` 和 `reject`。清单 5-5 展示了 `Promise` 的一个典型用法。

1.  使用 `setTimeout` 模拟一个慢速操作。
2.  定时器的回调异步地调用 `resolve()`，这有效地解决了 **promise**。
3.  在 **promise** 解决后，`then` 块被调用并传入相同的参数。实际上，`then` 接收两个回调而非一个。第二个闭包与 `reject()` 关联，后者属于异步操作中的异常流程。因为我们在这个简单示例中使用了超时，所以暂时省略了异常流程。我们将在第 5.4 节中再次讨论这个话题。

```javascript
// 代码块内容
```

var theFuture = new Promise((resolve, reject) => {

  setTimeout(() => { // ---------------------------------> 1)

    resolve("The future is now"); // ------------------> 2)

  }, 250);

});

theFuture.then((message) => { // --------------------------> 3)

  console.log(message); // --------------------------------> 3)

});

## 清单 5-5 使用 Promise 对象

`promise` 提供了 `catch()` 作为 `then()` 中 `reject` 的快捷方式。`catch()` 通常附加在典型的 *promise 链* 的最后一步。

**注意**

传统的回调范式是出了名的糟糕。当逻辑变得越来越复杂时，它可能导致一种称为“回调地狱”的现象，代码几乎不可读，也难以调试。`promise` 无论其复杂性如何，都能保持逻辑的线性——因此总是可以自上而下地阅读。这种技术被称为 *promise 链*。

接下来，我们来看清单 5-6 中的 promise 链。

```javascript
let promiseA = ....

somePromise.then(() => {

  let promiseB = ...

  return promiseB

}).then(() => {

  let promiseC = ...

  return promiseC

})
```

## 清单 5-6 Promise 链

我们还可以使用 `Promise.all()` 将多个 `promise` 合并为一个，该合并后的 promise 只有在所有合并的 promise 都解决时才会被解决（清单 5-7）。

```javascript
let promiseA = ...

let promiseB = ...

Promise.all([promiseA, promiseB]).then(() => {

  ...

})
```

## 清单 5-7 `Promise.all()`

与 `Promise.all()` 类似，`Promise.race()` 接收多个 `Promise` 并将它们合并为一个。区别在于，`Promise.race()` 在其中一个 `Promise` 解决时就会解决（清单 5-8）。

```javascript
let promiseA = ...

let promiseB = ...

Promise.any([promiseA, promiseB]).then(() => {

  ...

})
```

## 清单 5-8 `Promise.any()`

### 5.2.1.2 `Await`

`Promise` 是迈向线性逻辑流的一步，相比于回调函数。`await` 则更进一步。

`await` 旨在模仿简单的线性编程风格，因此非常直观。甚至异常流也可以通过普通的 `try catch` 块实现。实际上，关键字 `await` 与 `async`（一种方法名称装饰器）一起使用。`async` 关键字使方法变得“可等待”。在底层，`await` 建立在 `Promise` 之上，因此它们完全兼容。在清单 5-9 中，我们在上一节创建的 `Promise` 对象上使用了 `await`。

1.  请记住，`await` 关键字后面的行是以异步方式执行的，换句话说，是在 *JavaScript* 运行循环的另一次迭代中执行的。

```javascript
await theFuture;

console.log(message); // ----------------------------------> 1)
```

## 清单 5-9 在 `await` 中使用 Promise 对象

如您所见，这个版本比基于 `Promise` 的版本简单得多。`await` 还可以接受高级的 `Promise` 组合作为输入，例如 `Promise.all()` 和 `Promise.race()`，我们将在后面的 5.4.1 节中看到。

**注意**

`async/await` 并非 *JavaScript* 独有。一种类似的编程范式称为 *协程*，已在服务器端广泛使用了很长时间。现在 *Swift* 中也提供了可比的 `async/await` 语法。

然而，`await` 也有缺点。其中之一是它太直观了，以至于程序员有时在使用它时会忘记自己正在处理异步块。另一个问题是取消操作不像 `NSOperation` 等技术那样明确。因此，当涉及多个竞争的 *Promise 链* 时，我们需要手动处理取消语义。

![](img/510729_1_En_5_Figm_HTML.gif) 使用 `await` 时，我们需要始终清楚异步操作是否处于关键路径中。只有关键路径上的操作才应该被“等待”。什么是关键路径，以及根据什么标准来区分操作？一个经验法则是，如果某个操作的结果对后续的用户体验至关重要，那么它就应该属于关键路径。例如，获取信息流列表属于关键路径，而重新获取图片（以加快用户体验）和遥测（与用户体验完全无关）则不属于。

**注意**

类似的理念可以在 *iOS* 开发规范中找到，其中定义了 *QoS* 来对 *GCD* 中的并发操作进行分类。

![](img/510729_1_En_5_Fign_HTML.gif) 同样的标准也应适用于异常流。我们只捕获关键路径的异常，并最终以某种形式将其反映给用户体验。如果异常发生在非关键路径（也称为 *孤儿操作*）中，则应应用 *静默日志记录*。

**注意**

我们可以将在关键路径之外的异步操作称为 *孤儿操作*（类似于操作系统术语中的孤儿进程）。它们只是被“释放”了；主逻辑流既不关心其返回值也不关心其异常。因此，*孤儿操作* 需要是自包含的，并自行处理包括异常在内的完整逻辑。

![](img/510729_1_En_5_Figh_HTML.gif) 使用 `await` 时，一个常见的错误是程序员没有意识到，在一个未被显式“等待”的异步方法中，异常将不会被捕获。这可能是由于 *孤儿操作*，或者程序员只是忘记了添加 `await` 关键字。请注意，异常流中的错误（也称为二次故障）需要大量的时间、精力和直觉来调试，因此 ![](img/510729_1_En_5_Figk_HTML.gif) 最好提前通过保持警惕来避免此类故障。

在下面的内容中，我们将主要使用 `await`，以便我们能够熟悉更高级的技术。

### 5.2.2 `fetch()`

现在是时候讨论 `fetch()` 了，这是在 *JavaScript* 中进行 HTTP 请求的标准方式。`fetch()` 接受两个参数：第一个是资源的 URI；第二个是一个对象，可以进一步自定义请求，例如更改查询方法、添加 HTTP 头、在请求中附加 HTTP 正文等。`fetch()` 的返回值是一个 `Promise` 对象。清单 5-10 给出了一个快速示例。

1.  我们从远程获取信息流。在下一节中，我们将集成 API 调用并替换所有本地数据文件。

2.  在 *JavaScript* 中，`response.json()` 也是一个异步操作。

    **注意** 虽然 `fetch()` 表面上看起来像是纯 *JavaScript*，但它实际上是底层生效的原生代码。我们在其他 *React Native* 组件中已经多次看到这种模式，所以并不意外。好处在于，只要平台支持，我们可以免费升级到所有现代网络改进（例如 HTTP 2.0）。

```javascript
let rsp = await fetch('https://holmeshe.me/05apps/feeds'); //> 1)

let feeds = await rsp.json(); // --------------------------> 2)

console.log(feeds);
```

## 清单 5-10 Fetch

### 5.2.3 案例研究：将所有功能迁移至网络

是时候为 *Manyface* 做点实际工作了。首先，以下是需求：

1.  所有 Feed 的 API 位于 [`https://holmeshe.me/05apps/feeds`](https://holmeshe.me/05apps/feeds)。
2.  加载首屏（即 Feed）时，显示加载页面。
3.  用户下拉时，重新加载数据。

代码清单 5-11 至 5-14 展示了对 `Moment` 的全面改造，以支持网络获取。

1.  首先，我们在构造函数中为 Feed 添加一个 **state**。现在它从远程 API 获取，因此成为影响 UI 的变量。

```javascript
class Moment extends React.Component {

  constructor() {

    super();

    this.pullDownPos = new Animated.Value(0);

    this.autoScrolling= new Animated.Value(0);

    this.userPulling = new Animated.Value(0);
```

this.scrollViewRef = undefined;

this.feedRefs = [];

this.state = {

loading: false,

data: [] // -----------------------------------------> 1)

}

}

代码清单 5-11

为组件添加状态

1. 为 Feed 获取添加一个新方法，并在方法名上添加 `async` 注解，以便可以 `await` 调用 `loadData()`。
2. 在 HTTP 头部添加 `no-cache`，以在调试时弃用过时的缓存条目。
3. 获取完成后，调用 `setState()` 并更新 UI。

```javascript
async loadData() { // -----------------------------------> 1)
  try {
    let rsp = await fetch('https://holmeshe.me/05apps/feeds',
    __DEV__ ? { // --------------------------------------> 2)
      headers: {
        'Cache-Control': 'no-cache'
      } : undefined
    });
    let feeds = await rsp.json();
    let feedsModel = feeds.map((obj) => {
      return new FeedModel(obj);
    });
    this.setState({data: feedsModel}); // ---------------> 3)
  } catch(e) {
    // 暂时不做任何处理
  }
}
```

代码清单 5-12

在 Moment 中获取 Feed 列表

1. 在 `componentDidMount()` 生命周期回调中调用 `loadData()`。这是初次获取。
2. 在 `endDrag()` 中调用 `loadData()`。此获取由用户下拉动作触发。注意 `endDrag()` 现在标记为 `async`，因为其语义继承自 `loadData()`。
3. 回弹动作现在由获取完成事件触发，通过 `await` 实现。

```javascript
componentDidMount() {
  this.loadData(); // -----------------------------------> 1)
}

renderItem = (entry) => {
  ... // 不相关
}

onViewableItemsChanged = (result) => {
  ... // 不相关
}

beginDrag = () => {
  ... // 不相关
}

endDrag = async (evt) => { // ---------------------------> 2)
  this.userPulling.setValue(0);
  this.autoScrolling.setValue(1);
  if (
    evt.nativeEvent.contentOffset.y < 0) {
    setTimeout(() => {
      this.scrollViewRef.scrollToIndex({
        index: 0,
        animated: true
      });
    }, 1000);
  }
}

onReset = (evt) => {
  ... // 不相关
}

getScrollViewRef = (ref) => {
  ... // 不相关
}
```

代码清单 5-13

使用 `loadData()`

1. 在初次获取进行时，简化 `render()` 并返回骨架视图（在第 3 章中创建）。
2. 在其他情况下，返回正常的 Feed 列表 UI。

**注意** 从在线获取数据并更新 UI 的操作也称为副作用。有时，为了节省几毫秒，人们会想在组件的构造函数中引入副作用，而不是在 `componentDidMount()` 中。然而，理论上这可能导致竞态条件，因为网络响应可能比 `componentDidMount()` 更快；在这种情况下，`setState()` 将不会生效。![](img/510729_1_En_5_Figi_HTML.gif) 因此，通常认为这种做法是一种反模式。

```javascript
render() {
  if (this.state.data.length === 0) { // ----------------> 1)
    return <SkeletonView />;
  }
  return ( // -------------------------------------------> 2)
    <FeedList data={this.state.data} />
  );
};
...// 样式
```

代码清单 5-14

改变条件渲染

## 5.3 原生层的网络编程

现在我们知道了如何使用 `fetch()` 获取网络资源。接下来，让我们针对用户体验的两个关键问题再进一步：(1) 如果应用离线怎么办？(2) 当应用冷启动时，我们能否显示本地缓存的内容，而不是等待初始的网络往返时间？本地缓存是回答这两个问题的关键。基本上，我们会在上述关键情况下直接从本地缓存读取数据。

HTTP 缓存只能部分回答这个问题，因为我们仅对 Feed 列表使用了 `fetch()`。视频和图片等多媒体是由各自的**组件**在其特定的逻辑流程中请求和渲染的，而不直接使用 HTTP `fetch()`。因此，我们需要为它们分别考虑不同的离线策略：

1. Feed 列表：HTTP 缓存。
2. 图片：利用 *react-native-fast-image*（*Fast Image*），这是迄今为止最好的 ***React Native*** 图片缓存系统。它分别基于 **iOS** 上的 *SDWebImage* 和 **Android** 上的 *Glide*。
3. 视频：通过启用下载功能，增强我们在上一章创建的 `VideoViewManager`。

**注意** 图片缓存的机制也是一个有趣且复杂的话题。实际上，*SDWebImage* 和 *Glide* 分别是各自平台上的优秀开源项目，值得一读。不过，我们不得不在此话题上做出妥协，以便更好地专注于我们的主要目标。

### 5.3.1 案例研究：启用本地缓存

以下是具体要求：

1. 当应用离线启动时，显示上次获取的用户内容，而不是空白骨架视图。
2. 当用户在有网络的情况下冷启动时，在重新获取数据期间，显示上次获取的用户内容，而不是空白骨架视图。

让我们从相对简单的图片缓存开始。如前所述，我们需要通过执行以下两条命令来安装 *Fast Image*：

```bash
npm i react-native-fast-image
./pod install
```

然后，我们需要将所有出现的 `<Image>` 替换为 `<FastImage>`。`FastImage` 提供了额外的**属性**用于缓存控制（第 5.1.2.5 节），因此我们应该提供这些**属性**。幸运的是，我们在 `LoomingImage` **组件**中对原始的 `<Image>` 进行了良好的封装，因此我们只需更改这一处，即可为动态和头像启用所有图片内容的离线缓存（清单 5-15）。

1. 使用 `Animated.createAnimatedComponent()` 为组件启用动画高阶组件（HOC）。
2. 将原始 `Image` 替换为 `FastImage`，属性无需更改。请注意，缓存控制将设置为默认值 `FastImage.cacheControl.immutable`，这正是我们离线缓存所需要的。
3. 添加缓存策略。与通用的 HTTP 缓存不同，此策略专门针对图片内容组件应用和管理。

**注意** 通过 *Xcode* 运行代码时，您可能无法离线浏览动态列表。这是因为开发环境下 HTTP 缓存控制设置为 `no-cache`。移除该缓存控制后，您将看到正确的行为。

```javascript
const AnimatedFastImage = Animated.createAnimatedComponent(FastImage); // -------------> 1)

class LoomingImage extends React.Component {
  constructor() {
    super();
    this.opacity = new Animated.Value(0);
    this.state = {loaded: false};
  }

  render() {
    return (
      <AnimatedFastImage // 2)
        style={{
          width: '100%',
          height: '100%',
          opacity: this.opacity
        }}
        source={{uri: this.props.uri, priority: FastImage.priority.normal}} // 3)
        onLoad={() => {
          this.setState({loaded: true});
          Animated.timing(this.opacity, {
            toValue: 1,
            duration: 500,
            useNativeDriver: true
          }).start();
        }}
      />
    );
  }
}
```

清单 5-15
=============

具备离线缓存的 LoomingImage

```swift
source={this.props.source} // -------------------> 3)

onLoad={this.onLoad.bind(this)}

/>

);

}

onLoad() {

this.setState({loaded: true});

Animated.timing(this.opacity, {

toValue: 1,

duration: 300,

useNativeDriver: true

}).start();

}

}
```

接下来，我们为视频启用离线缓存（清单 5-16）。这一次任务稍显复杂，因为我们需要再次在原生层进行编程。

**注意** 下载不属于关键路径；因此，异常被组件吞掉且与 JavaScript 层无关。因此我们在上一章节中设置的异常流程基本保持不变。我们将在第 5.4 节进一步讨论异常相关的问题。

1.  准备下载，步骤如下：(a) 获取文档目录；(b) 将 URL 字符串转换为 `URL` 对象；(c) 结合前两个信息获取缓存目录。
2.  如果存在已缓存的视频 URL，则使用该 URL 建立视频视图层级。
3.  否则，像上一章一样使用远程 URL 字符串建立视频层级，并开始下载。
4.  `setup()` 等同于旧版不含下载功能的 `setSrc()`。该逻辑已移至本方法中，以使 `setSrc()` 更加清晰。
5.  `download()` 是新创建的方法。它接收源 URL 和目标 URL 作为输入参数。源 URL 表示视频的在线位置；目标 URL 表示用于存储下载视频的本地文件。两个闭包参数分别在下载完成和失败时调用。
6.  准备下载任务所需组件并启动任务。
7.  发生错误时调用错误处理块。目前，我们在出错时仅打印日志。在生产代码中，可能需要上传这些日志以用于现场故障调试。
8.  将下载的文件从文件缓冲区复制到目标位置，并调用成功处理块。

**注意** 此下载模块虽然能正常运行，但并非最优方案。对于工业级的视频下载服务，我们需要采用更高级的流媒体技术，例如 HLS 或 Dash。

清单 5-16
=============

具备下载功能的 VideoView

```swift
class VideoView: UIView {

... // 未更改的代码

@objc(setSrc:)

func setSrc(_ src: String) {

guard let doc = FileManager.default.urls( // -------------> 1a)

for: .cachesDirectory, in: .userDomainMask

).last else {

print("doc is nil in setSrc")

self.setup(src)

return

}

guard let url = URL.init(string: src) else { // ------> 1b)

print("Parsed url is nil for \(src) in setSrc")

self.setup(src)

return

}

let dest = doc.appendingPathComponent(

url.lastPathComponent) // --------------------------------> 1c)

if FileManager.default.fileExists(

atPath: dest.relativePath

) {

self.setup(dest.absoluteString) // ------------------> 2)

} else {

self.setup(src) // ----------------------------------> 3)

self.download(url, dest, {dest in // ----------------> 5)

}, {dest in

// 在生产环境中，应该是真正上传的日志

print(dest) // ------------------------------------> 5)

})

}

}

... // 未更改的代码

private func setup(_ src: String) { // ------------------> 4)

do {

guard let url = URL.init(string: src) else {

throw VideoViewManagerError.runtimeError("url is nil in VideoView::setSrc()")

}

if player == nil {

player = AVPlayer(url: url)

if (playerLayer != nil) {

throw VideoViewManagerError.runtimeError("playerLayer is not nil while player is in VideoView::setSrc()")

}

playerLayer = AVPlayerLayer(player: player)

playerLayer!.masksToBounds = true

self.layer.addSublayer(playerLayer!)

} else {

if (playerLayer == nil) {

throw VideoViewManagerError.runtimeError("playerLayer is nil in VideoView::setSrc()")

}

playerLayer?.removeFromSuperlayer()

player = AVPlayer(url: url)

playerLayer = AVPlayerLayer(player: player)

playerLayer!.masksToBounds = true

self.layer.addSublayer(playerLayer!)

}

} catch {

self.throwToJS(error)

}

}

private func download( // -------------------------------> 5)

_ src: URL,

_ dest: URL,

_ onSuccess: @escaping (_ dest: String) -> Void,

_ onError: @escaping (_ desc: String) -> Void)

{

let request = URLRequest.init(url: src) // ------------> 6)

let session = URLSession.init(configuration: URLSessionConfiguration.default)

let task = session.downloadTask(with: request) {(source: URL?, _, error: Error?) -> Void in

guard error == nil, let source = source else {

onError("Download failed with error:\(String(describing: error)) source:\(String(describing: source))") // -----------> 7)

return

}

do {

try FileManager.default.copyItem(at: source, to: dest)//8)

} catch (let error) {

onError("Download failed when copying file: \(error)")//7)

return

}

onSuccess(dest.relativePath) // ---------------------> 8)

}

task.resume() // --------------------------------------> 6)

}
```

## 5.4 异常处理

总的来说，对于网络操作，我们仍将遵循之前讨论过的*围墙*策略（第 4.4 节）。简单回顾一下，该策略围绕错误边界展开，并仅将异常处理代码收敛到那些能够做出决策的关键节点上。通常，这些关键节点也是组件中子模块逻辑入口的起始点。与第 4.4 节相比，这次由于网络引入了巨大的复杂性，难度又提升了一个层级。在直接看代码之前，我们先来分析一下。

首先需要考虑的是作用范围。现在我们有两个网络请求来源：（1）从 JavaScript 层发送的获取动态列表请求，以及（2）从原生层发送的获取多媒体内容（即图片和视频）的请求。我们在第 5.3 节中提到过，图片和视频下载不属于关键路径。这是因为，即使缺失一两张图片，或者某个动态的视频无法加载，`Manyface` 仍然可以继续提供用户体验（尽管体验有所降级）。因此，我们认为对于原生层的当前异常流程来说已经足够了。

> **注意**
>
> 如前所述，这一点非常重要，值得重复强调：**具备降级能力（即灵活性）是实现 0 崩溃的关键**。

我们已经将范围缩小到 JavaScript 层。接下来需要考虑的是网络连接状况。更具体地说，当用户设备离线时，`Manyface` 应该如何响应？让我们看看潜在的设计方案有哪些：

1.  将离线状态视为普通异常，并向用户显示一个默认的错误页面。这不是最佳方案，因为移动网络本质上是不稳定的，我们不希望离线状态造成剧烈影响。此外，我们刚刚实现了离线缓存（第 5.3 节）来处理这种情况，这使得错误页面显得更不必要，因为 `Manyface` 在离线状态下也能良好运行。
2.  始终检查网络状态，并且只在确保连接可用时才启动 `fetch()`。这可以通过 `react-native-netinfo`（即 *Net Info*）来实现。但这实际上是一种反模式。因为我们检查连接状态的时刻比调用 `fetch()` 的时刻仅仅早了几毫秒，所以这个结果是无关紧要的，因为外部状态变化可能在这期间发生。
3.  不将 `Net Info` 和网络 `fetch()` 耦合。简单地使用 `Net Info` 来触发一个界面提示给用户。网络 `fetch()` 在离线时会抛出异常。然而，我们可以在内部捕获这个异常，并在网络恢复后稍后重试同一个请求。这看起来是目前最好的方案。

现在让我们来看看请求超时。超时可能是由弱网络连接或服务器过载无法及时响应引起的。在这种情况下，重试仍然是一个可行的选择。但是，由于服务器可能已经处于高负载状态，大量的重试可能会加剧问题。所以我们需要减慢重试速度并为其设置一个限制计数器。

最后，我们考虑一下 HTTP 状态码。对于异常的 HTTP 状态码，我们是否也应该重试？答案是“视情况而定”。只有代表可恢复错误的特定状态码才应该重试。例如，`429 Too Many Request`（请求过多）、`500 Internal Server Error`（服务器内部错误）以及其他 5xx 状态码就属于这一类。而我们肯定不想对 `400 Bad Request`（错误请求）或 `401 Unauthorized`（未授权）等状态码进行重试。对于那些不可恢复的异常状态码，我们会将其转换为异常并抛出到**错误边界**，由错误边界最终决定异常情况下的界面和逻辑处理。

### 5.4.1 案例实战：强化网络组件

让我们将前面的讨论以需求的形式抽象出来：

1.  对于离线时的 `fetch()`，我们保存请求，并在恢复在线后重试。
2.  对于请求超时（3 秒）、401 和 5xx 状态码，我们最多重试三次。我们将第一次重试设置在 3 秒后，第二次在 10 秒后，第三次在 30 秒后。我们认为 30 秒后用户无论如何都会离开 `Manyface`，所以如果所有重试都失败，我们就抛出异常。
3.  对于上面未列出的其他 HTTP 状态码，我们抛出代表相应错误的异常。

要开始这个案例实战，我们需要通过运行以下两条命令来安装 `Net Info` 包：

```
npm install --save @react-native-community/netinfo
./pod install
```

接下来，我们创建一个服务，将原生的 `fetch()` 与前面讨论的重试逻辑封装在一起（代码清单 5-17）。

1.  创建一个具有相同签名的健壮版本的 `fetch()`。
2.  `throttle()` 实现了重试逻辑。根据讨论，如果重试次数超过三次，整个 `fetch` 应该直接拒绝（reject）。
3.  根据重试次数获取节流间隔。并使用该数字执行节流。根据需求，每次重试的间隔分别是 3 秒、10 秒和 30 秒。
4.  设置超时，并使用 `Promise.race()` 执行 `fetch()`。如前所述，该方法接收一个 `Promise` 数组，并在任何一个 `Promise` 决议（resolve）或拒绝（reject）时做出相应处理。注意，超时会抛出一个带有相应消息的错误，稍后会在 catch 块中检查该消息。
5.  针对可恢复但异常的 HTTP 状态码进行重试。
6.  针对所有其他异常的 HTTP 状态码拒绝（reject）。
7.  离线时等待网络重新连接。然后立即重试。在这里，我们使用 `Net Info` 来监控连接状态的变化。
8.  为超时进行重试。
9.  抛出所有其他异常。它们可能是程序性异常或其他未明确处理的网络异常。

```javascript
export default class NetWorkService {

retryTimes = 0;

retryIntervals = [0, 3, 10, 30];

async robustFetch(url, config) { // ---------------------> 1)

await this.throttle(); // -----------------------------> 2)

try {

const controller = new AbortController();

let timer;

let timeout = new Promise((resolve, reject) => { // ---> 4)

timer = setTimeout(() => {

controller.abort();

reject({message: 'Timed out'});

}, 3000);

});

const response = await Promise.race([fetch(url, { // --> 4)

...config,

signal: controller.signal

}), timeout]);

if (!!timer) {

clearTimeout(timer);

}

if (!response.ok) {

if (response.status === 401 || response.status > 500) {

return this.robustFetch(url, config); // --------> 5)

}

reject({message: 'Netowrk failed with HTTP code:' + response.status}); // -----------------------------> 6)

}

return response;

} catch (e) {

if (e?.message?.includes?.('Network request failed')) { //7)

await this.waitForNetwork()

return this.robustFetch(url, config);

}

if (e?.message?.includes?.('Timed out')) { // -------> 8)

return this.robustFetch(url, config);

}

throw('Unkown network issue'); // -------------------> 9)

}

}

async throttle() {

return new Promise((resolve, reject) => {

if (this.retryTimes >= this.retryIntervals.length) { //> 2)

reject('Network Failed After 3 Retries');

}

const interval =

this.retryIntervals[this.retryTimes++]; // —---------> 3)

setTimeout(resolve, interval *1000); // -------------> 3)

});

}

async waitForNetwork() { // -----------------------------> 7)

return new Promise((resolve, reject) => {

const unsubscribe = NetInfo.addEventListener(state => {
```

if (state.isConnected) {

unsubscribe();

resolve();

}

});

});

}

}

代码清单 5-17

网络服务

最后，我们可以修改 `Moment`，将各个部分连接起来，完成异常处理流程（代码清单 5-18）。

1. 将原生的 `fetch()` 替换为我们自己的 `robustFetch()`。
2. 在 `setState()` 中抛出相同的异常，以便该异常能够被明确定义的**错误边界**捕获，该边界将最终决定 UI 和所有异常内部的行为。

```javascript
async loadData() {
    try {
        let service = new NetWorkService();
        let rsp = await
            service.robustFetch(
                'https://holmeshe.me/05apps/feeds', // —-> 1)
                true ? {
                    headers: {
                        'Cache-Control': 'no-cache'
                    }
                } : undefined
            );
        let feeds = await rsp.json();
        let feedsModel = feeds.map((obj) => { return new FeedModel(obj); });
        this.setState({data: feedsModel});
    } catch(e) {
        setState(() => { throw e }); // -----------------------> 2)
    }
}
```

Listing 5-18

Hook up the exception flow with Moment

### 5.4.2 案例研究：离线模式

我们使用 `Net Info` 作为触发重试失败请求的触发器。它也可以用于管理设备离线时用户的预期。基本上，我们会在屏幕顶部显示一个条，这样当某些功能无法正常运行时，用户就不会感到太意外（列表 5-19）。请注意，此功能不会影响网络请求的任何逻辑流程。

1. 添加一个新的**状态**来标记网络状态。
2. 使用 `Net Info` 监听网络状态。相应地切换之前创建的**状态**。
3. 当失去连接时，显示离线标签。

```javascript
class App extends React.Component {
    constructor(props) {
        super(props);
        this.state = {
            offline: false // -----------------------------------> 1)
        };
    }

    componentDidMount() {
        NetInfo.addEventListener(state => { // ----------------> 2)
            if (!state.isConnected) {
                this.setState({offline: true});
            } else {
                this.setState({offline: false});
            }
        });
    }

    render() {
        return (
            {this.state.offline && // -------------------------> 3)
                No Network
            }
        );
    }
}

export default App;
```

Listing 5-19

Offline indicator for the app

```
完成后的效果如下（图 5-11）。

![](img/510729_1_En_5_Fig11_HTML.jpg)

图 5-11
离线模式

## 5.5 总结

实现`05 apps`需要全面的技能和知识。其中一个关键要素是网络。在本章中，我们学习了与应用开发直接相关的核心网络知识和技术。

在理论部分，我们纵向穿越了网络协议栈，并探讨了一些关键点。在此过程中，我们还使用各种工具观察了网络流量。最后，我们介绍了现代互联网的一些启发式规则，以此结束理论部分。

在实践部分，我们首先介绍了`JavaScript`中的异步编程，随后介绍了`fetch()`方法的使用。然后，我们通过包括 API 调用、大文件下载、本地缓存以及离线模式在内的常见网络相关功能，增强了`Manyface`。

最后，我们基于`wall-in`模式实现了一个网络相关的异常处理流程。网络异常的难点在于它是外部触发的，我们需要通过以不同方式处理 HTTP 错误码、考虑重试策略以及定义离线模式下的行为，来应对各种场景。

# 6. 高级主题

> *相信这些点将来会连接起来，会给你信心去追随你的内心。*
> 
> —史蒂夫·乔布斯

这是本书的最后一章。在本章中，我们将主要通过回顾前几章学习的内容，来更好地充实我们的知识体系以及好奇心。

## 6.1 重新审视渲染

`React`使用**虚拟 DOM 树**来促进渲染（第 1.2.6 节）。**虚拟 DOM 树**是正在被渲染的**组件**的内存表示，其中每个`VDOM`代表一个**组件**。`render()`返回的是一个蓝图（一个元素），该蓝图随后被`React`运行时用来构建一个`VDOM`。`render()`的级联调用最终提供了用于完成应用**VDOM 树**的元素片段。当需要更新时，`React`会在**VDOM 树**上使用*diffing 算法*（协调）来收集变更，然后再进行实际的重渲染。*Diffing 算法*会逐层比较**虚拟 DOM 树**，并且（1）如果新旧版本的根节点类型不同，则卸载并重新挂载子树；（2）如果它们相同，则使用新的`props`更新节点。

注意

这意味着`setState()`是重量级的。如果使用不当，❄ 它可能会触发整个**VDOM 树**的过度重渲染。

当**VDOM 树**增长时，该算法的代价会很高。因此，`React`主要提供了三种方法使算法在大规模场景下更高效：（1） `shouldComponentUpdate()`，（2） **pure component**，以及（3） `Redux`。从技术上讲，这三种方法都减少了 diffing 算法需要比较的节点数量。 更具体地说，第一种和第二种方法通过阻止对整棵子树执行 diffing 算法来截断树，而第三种方法通过使 diffing 算法仅从某个子树开始来“上截”树（图 6-1）。在本节中，我们将介绍前两种方法。`Redux`将在第 6.2 节中介绍。

![](img/510729_1_En_6_Fig1_HTML.png)

图 6-1
限制重渲染

`shouldComponentUpdate()`让你有机会决定某个**组件**及其根子树是否应该在渲染事件中更新。同样，此事件可能由**虚拟 DOM 树**层级中上层某处发生的`setState()`触发。 通过此方法，你可以让**组件**只监听特定的`props`，从而有效减少*diffing 算法*涉及的节点数量。 需要注意的一点是，`shouldComponentUpdate()`可能会无意中阻止对**子组件**的有效更新。

为了使更新流程更明确和可预测， 一种通用做法是对传入的所有`props`进行浅比较——换句话说，（1）如果`props`是基本类型，则比较它们的值；（2）如果`props`是对象（引用类型），则比较它们的引用。这种做法已被概括成一个标准**组件**`PureComponent`。我们很快就会看到，`Redux`（第 6.2 节）的原理也是建立在相同的浅比较原则之上。

如前所述，*diffing 算法*会逐层比较`VDOM 树`。对于每一层，它只是从左到右比较节点。这对于使用`map()`或`FlatList`（第 6.3 节）渲染为列表的某一层来说，性能影响很大。更具体地说，当列表发生变化时，diffing 算法无法推断出新旧`VDOM 树`中需要比较的对应`组件`，从而导致不必要的重新渲染。为了解决这个问题，建议为列表中的每个`组件`附加键值（key）。

> **注意：** 使用列表索引作为键值是一种反模式。这是因为使用列表索引等同于无键值的情况，列表的变更可能会改变同一条目的键值。因此，请始终为列表条目使用显式的键值。

## 6.2 Redux

`Redux`是一个首选的全局状态管理框架。“状态”本质上是视图模型，本应是局部的。全局视图模型似乎有违直觉，并且存在过度设计的嫌疑。尽管如此，它是在长期的混乱、动荡和争论中诞生的一种完美解决方案。它解决了跨`VDOM 树`通信的一个根本性难题，即当一个事件来自树上的一个`组件`，而更新需要在另一个`组件`上执行时该如何处理。

为了理解这个难题，让我们考虑一个典型的视频播放器`组件`（图 6-2），其中，在播放/暂停按钮`组件`上的点击事件应该改变屏幕`组件`的状态，而该屏幕`组件`可能位于一个完全不同的子树中。

![图 6-2 一个视频播放器](img/510729_1_En_6_Fig2_HTML.png)

使用纯粹的`React`本地状态管理（完全依赖本地`状态`）时，我们需要从屏幕`组件`一路向下传递一些回调函数到播放按钮。当这样的回调函数很多时，就会遇到`VDOM 树`上下文中的回调地狱问题（图 6-3）。

![图 6-3 使用回调函数传播点击事件](img/510729_1_En_6_Fig3_HTML.png)

`Redux`提供了一种直接的方式，将某个`组件`中发生的事件传递到`VDOM 树`上其他正在监听该事件的任意`组件`。事件的成功传递可能引起`状态`改变并触发目标`组件`的重新渲染（图 6-4）。

![图 6-4 使用 Redux 传播点击事件](img/510729_1_En_6_Fig4_HTML.png)

除了前面提到的明显好处，`Redux`还带来了三个主要的附带优势：

1.  **Diffing 算法效率：** 使用`Redux`，变更总可以直接发送到特定的`组件`，因此只需在该子树上进行 diffing 比较。

2.  **单向数据变更流：** 这使得状态变更更加合理且可追踪，尤其是在状态的一部分（如点赞数）可能被多个来源（如从服务器网络获取和用户交互）改变的情况下。

3.  **它采用了一种称为*动作*的语义：** 这本质上是将无意义的、有时甚至是相互交织的各个属性的设置器，聚合成了有意义的、更易于管理的逻辑单元。

总结一下：

> *Redux 是一个与全局 UI 状态更新挂钩的事件系统。*

`Redux`引入了诸如`store`、`reducer`、`dispatcher`、`action`和`subscriber`等基本概念：

1.  全局状态由与一个`reducer`关联的`store`管理。
2.  我们使用`dispatcher`向`reducer`发送`actions`来修改`store`中的状态。
3.  `Actions`包含执行变更所需的所有信息（payload）。

`Redux`遵循不可变性原则，这意味着，我们不需要修改“全局状态”的内容，而是总是需要创建已变更`状态`的新实例，并将修改后的`状态`版本设置回`store`（很像写时复制，是吧 ☺）。例如，如果我们有一个三层嵌套的`状态`，并且最底层的字段发生了变更，那么我们需要沿着链自上而下地创建新的实例，并浅拷贝其余部分。这就是监听特定状态变更的`组件`得以更新的方式。最好保持`Redux`状态扁平化，并尽可能使状态能被 UI 直接使用。

> **注意：** `Redux`是一个用于管理全局`状态`的非常强大的工具包。尽管如此，局部`状态`仍然有其用武之地。对于特定于单个`组件`的 UI 和动画相关的`状态`来说尤其如此。因此，建议只在`Redux`中管理那些被多个实体变更/监听的状态，基本上就是全局`状态`。

`Redux`的一个误用是直接将业务模型或服务响应复制为`store`。本质上，`Redux`的`store`定义了视图模型，因此使用业务模型并不理想，因为它们是不同的关注点。更具体地说，这可能会导致渲染过程中出现复杂的计算。简而言之，UI 逻辑最好保持简单直接，因此最好将复杂逻辑推送到解析和反序列化过程或专门的适配器层中。

> **注意：** 话虽如此，如果客户端到服务端的协议定义方式完全尊重视图模型，即视图模型由服务端以端到端的方式直接返回，并且视图模型的抽象发生在服务端，那么前面的说法就不成立了。`GraphQL`可能是实现这一目标的一个很好的技术选择。

另一个误用是为整个`store`定义一个单一的`reducer`和对象，或者将状态直接绑定到根`组件`上。这会导致“惊群效应”问题，即所有琐碎的更新都会影响到监听根对象的整个`VDOM 树`。因此，最好根据不同的关注点来分散`reducers`及其关联的对象。除了直观的按 UI 和领域逻辑分离的方法外，这里还有一些通用原则：

1.  轻重分离
2.  主次分离
3.  频次分离

> *归根结底，（软件）架构关乎如何聚合与分离。*
>
> ——福尔摩斯

接下来，让我们看看如何实际使用`Redux`。

### 6.2.1 案例分析：点赞

这次，我们将实现社交网络中最重要的一项功能。为了专注于客户端，我们不会向网络发送任何请求来改变服务端状态。首先，这里是需求：

1.  当一条动态被点赞时，点赞数应增加 1。
2.  当一条动态被当前用户点赞时，点赞按钮的样式应变为实心填充。
3.  当一条动态被点赞后，无法再次点赞，并且按钮将被禁用。

在开始之前，我们需要安装`Redux`：

```bash
```

npm install redux

npm install react-redux

#### 6.2.1.1 `Reduxify` 数据源

我们需要通过创建三个提到的元素，即 `store` 和 `reducer`（列表 6-1），来对数据源相关的**状态**进行 `Reduxify` 处理。

1.  在 `store` 中定义 `reducer`（`feedsReducer`）及其根对象（`moment`）。
2.  一个 `reducer` 可以包含多个 `actions`。每个 `action` 以其自身方式修改 `store` 中的对象。在 `Redux` 范式中，一个 `action` 应包含两个重要方面：类型和负载。类型决定其在逻辑分支中的路径；负载则包含执行修改所需的信息。
3.  在 `Redux` 范式中，我们应该始终为 `store` 对象创建新实例，而不是直接修改它。

```javascript
import { createStore, combineReducers } from 'redux';

const INITIAL_STATE = {
  feeds: [], // -------------------------------------------> 1)
};

const feedsReducer = (state = INITIAL_STATE, action) => {
  let newState = state;

  switch (action.type) { // ------------------------------> 2a)
    case 'UPDATE_FEEDS': // ------------------------------> 2a)
      if (!action?.payload?.feeds) {
        console.error('action?.payload?.feeds is null in [UPDATE_FEEDS]');
        return state;
      }
      newState = { // -------------------------------------> 3)
        ...state,
        feeds: action?.payload?.feeds // -----------------> 2b)
      };
      break;
    case 'LIKE':
      ...
    default:
      break;
  }
  return newState;
};

export default createStore(combineReducers({
  moment: feedsReducer // ---------------------------------> 1)
}));
```

*列表 6-1* `Store` 和 `reducer`

接下来，我们定义更新 `store` 的 `actions`，并将这些 `actions` 以 **props** 形式与 `dispatch` 连接。同样，我们只实现列表更新，点赞功能留到下一节（第 6.2.1.2 节）实现。在 `Moment` 上做出以下更改，使其能够监听 `Redux`（列表 6-2）。

1.  使用内联闭包实现 `action`。如果这些 `actions` 会被其他**组件**复用，可以将它们提取到专门的文件或文件夹中，作为 `action creators`。

> **注意**
> ![](img/510729_1_En_6_Figag_HTML.gif) 使用 `action` 时需注意的一个陷阱是避免在其中产生副作用。原则上，`actions` 应该是纯函数。

```javascript
const mapDispatchToProps = dispatch => (
  bindActionCreators({
    updateFeeds: (feeds) => { // --------------------------> 1)
      return {
        type: 'UPDATE_FEEDS',
        payload: { feeds }
      }
    },
  }, dispatch)
);
```

*列表 6-2* `Actions` 和 `dispatch`

该 `dispatch` 可在同一**组件**的 `loadData()` 中使用，如列表 6-3 所示。

```javascript
async loadData() {
  ...
  --this.setState({data: feedsModel});
  ++this.props.updateFeeds(feedsModel);
  ...
}
```

*列表 6-3* 使用 `dispatch`

最后，我们将 `dispatch` 和 `store` 通过 `Moment` 的 **props** 连接起来，使其成为订阅者（列表 6-4）。

```javascript
const mapStateToProps = (state) => {
  const { moment } = state
  return { feeds: moment?.feeds }
};

const mapDispatchToProps = dispatch => (
  ...
);

export default withErrorBoundary(
  connect(mapStateToProps, mapDispatchToProps)
  (Moment), ErrorPage, undefined
);
```

*列表 6-4* 连接订阅者

#### 6.2.1.2 实现点赞功能

我们来看看 `reducer` 中针对点赞 `action` 的逻辑分支是什么样子的（列表 6-5）。

1.  正如第 6.2 节开头所讨论的，`Redux` 遵循不可变性原则。因此，我们需要为包含更改的每一层创建新实例。![](img/510729_1_En_6_Figah_HTML.gif) 如果没有这一步，渲染将根本不会被触发。
2.  修改相关字段，以便 UI 能正常使用。

```javascript
const feedsReducer = (state = INITIAL_STATE, action) => {
  let newState = state;

  switch (action.type) {
    case 'UPDATE_FEEDS':
      ...
    case 'LIKE':
      if (action?.payload?.feedIndex === undefined ||
          action?.payload?.feedIndex === null ||
          action?.payload?.feedIndex = state.feeds.length
        ) {
        console.error('action?.payload?.feedIndex is not valid in [LIKE]:' + action?.payload?.feedIndex);
        return state;
      }
      newState = { // -------------------------------------> 1)
        ...state,
        feeds: state.feeds.map((feed, index) => { // ------> 1)
          if (index === action.payload.feedIndex) {
            feed.meta.numOfLikes += 1; // -----------------> 2)
            feed.meta.liked = true; // --------------------> 2)
            feed.meta = Object.assign({}, feed.meta); // --> 1)
            return Object.assign({}, feed); // ------------> 1)
          } else {
            return feed;
          }
        })
      };
    default:
      break;
  }
  return newState;
};
```

# 列表 6-5 用于点赞的 Reducer

接下来，在完成所有 `Redux` 准备工作的基础上，我们实现点赞功能。更具体地说，我们将把 `dispatch` 连接到包含点赞按钮的 `HOC` `withMetaAndControls`。由于我们已经将 `subscriber` 绑定到了管理 feed 列表的 `Moment` 上，因此在 `reducer` 中执行的更改将自然地向下传播到每个 `Feed` 条目。因此，我们不需要再绑定任何其他的 `subscriber`。

列表 6-6 给出了 `withMetaAndControls` 的增强版本。

1.  如第 6.2.1.1 节所示，使用内联 `action` 建立 `dispatch`。
2.  在生产环境中将 `dispatch` 与 `HOC` `ElemComponent` 连接。
3.  用 `TouchableOpacity` 包裹点赞按钮，并将新创建的 `dispatch` 附加到其上。如前所述，步骤 4 和步骤 5 中的更改以及点赞计数将在 `reducer` 执行后自然发生。
4.  根据点赞状态更改按钮样式。
5.  点赞后禁用按钮。

```javascript
export default function withMetaAndControls(Feed) {

  class ElemComponent extends React.Component {

    render() {

      return (

        <View>

          <Text>{this.props.item.meta.name}</Text>

          <Text>{this.props.item.meta.date}</Text>

          <TouchableOpacity                     // 3)

            disabled={this.props.item.meta.liked} // ----> 5)

            style={{flex: 1}}

            onPress={ // --------------------------------> 3)

              this.props.like.bind(this, this.props.feedIndex)

            }

          >

            <Icon // ------------------------------------> 4)

              widgetTypes.LIKED :

              widgetTypes.LIKE

            }

            number={this.props.item.meta.numOfLikes}

            />

          </TouchableOpacity>

        </View>

      )

    }

  }

  const mapDispatchToProps = dispatch => ( // -------------> 1)

    bindActionCreators({

      like: (feedIndex) => {

        return {

          type: 'LIKE',

          payload: { feedIndex }

        }

      },

    }, dispatch)

  );

  const ConnectedElemComponent = connect( // --------------> 2)

    null, mapDispatchToProps)(ElemComponent

  );

  return React.forwardRef((props, ref) => <ConnectedElemComponent {...props} ref={ref} />);

}
```

# 列表 6-6 用于点赞的 Action 和 dispatcher

## 6.3 长列表

需要明确的是，长列表对于 `React Native` 来说早已不是问题。我们知道，官方用于长列表的组件是 `FlatList`，它相当于 `iOS` 的 `TableView` 和 `Android` 的 `RecyclerView`。如第 2.3 节所述，其基本思想是始终渲染一个比视口大、但显著小于整个列表的区域（*窗口*）。这给用户一种错觉，认为整个列表已经完全渲染，同时在内存占用方面仅需极小的开销。

从性能角度来看，大多数情况下使用默认配置就足够了。如果默认配置不能满足需求，`FlatList` 还提供了一些可进一步微调的参数，以实现更好的感知性能。官方文档在这方面做得非常出色；在此，我们总结这些优化要点，并将其分为基础优化和进阶优化两类。

**注意**
在 `FlatList` 最终无法满足性能要求的极端情况下，我们还可以借助第三方库，例如 `RecyclerListView`，其设计目标就是进一步提升性能潜力。

让我们从可以直接应用的基础优化要点开始：

1.  如第 6.1 节所述，为列表项添加 key 可以减少 diff 算法的开销。
2.  使用 `shouldComponentUpdate` 或 **纯组件**（pure component，第 6.1 节）来避免整个列表的重新渲染。
3.  使用 `getItemLayout` 预先计算列表项的高度，这样列表就不需要再进行计算。
4.  使用图片缓存库，例如 `react-native-fast-image`。

接下来是进阶优化点，需要对 `FlatList` 的渲染行为进行一些微调：

1.  `initialNumToRender` 定义了初始渲染的列表项数量。这些列表项在 `FlatList` 的整个生命周期中永远不会被卸载。
2.  `windowSize` 定义了需要渲染列表项的*窗口*区域。
3.  `maxToRenderPerBatch` 和 `updateCellsBatchingPeriod`：这两个参数用于控制渲染批次的体积和频率。较小的批次和较长的批次间隔可以带来更好的 *TTI*（首次可交互时间），而较大的批次和较短的批次间隔可以避免出现空白区域。因此，这是在一个 2 x 2 矩阵上的权衡。

### 6.3.1 案例研究：应用基础启发式优化

我们将对列表项应用基础优化：(1) 添加 key 和 (2) 应用 `shouldComponentUpdate`。

首先，让我们为列表项添加 key。在这里，我们可以简单地使用 `FlatList` 内置的 `keyExtractor` prop，将动态 ID 作为 key（代码清单 6-7）。

```
item.feed.id}

...

/>
```

代码清单 6-7 为 `FlatList` 列表项添加 key

这可以消除如下警告信息：

```
ManyFaces[19949:1694125] [javascript] Warning: Each child in a list should have a unique "key" prop.

Check the render method of `VirtualizedList`. See https://fb.me/react-warning-keys for more information.
```

接下来，我们看第二个优化点：`shouldComponentUpdate` 和 **纯组件**。更具体地说，我们将在所有 `Feed` 组件中实现 `shouldComponentUpdate`，以避免 *diff 算法* 进行不必要的运行。

**注意**
**纯组件**在这里无法应用，因为所有 `Feed` 都通过 `HOC` 进行了封装，引入了不受控制的 prop 变更。

我们知道所有 `Feed` 都在监听一个关键 prop：`item`。因此，`shouldComponentUpdate` 可以仅比较 `item` prop 来判断 `Feed` 是否有实际的更新请求。由于所有 `Feed` 都使用 `HOC` 进行封装，`withMetaAndControls` 提供了一个单一的变化点。让我们对 `HOC` 进行调整（代码清单 6-8）。

1.  仅当传入的 `item` 发生变更时才更新 `Feed`。这能带来性能提升。例如，当用户点赞某个 `Feed` 时，只有被点赞的那个组件的 `render()` 方法会被调用。否则，所有组件的 `render()` 方法都会被调用。

```javascript
export default function withMetaAndControls(Feed) {

class ElemComponent extends React.Component {
```

## 代码清单 6-8

### 将 `withMetaAndControls` 应用到 HOC

```javascript
shouldComponentUpdate(nextProps, nextState) {
  if (nextProps.item === this.props.item) { // --------> 1)
    return false;
  }
  return true; // -------------------------------------> 1)
}

render() {
  return (
    ...
  );
}

like = () => {
  this.props.like(this.props.feedIndex);
}
...
}
}
```

## 6.4 崩溃与设计异常流程

> 业余开发者与专业开发者之间的一个关键区别，在于系统性的降级处理方式。
>
> ——霍姆斯

解决问题的能力是优秀开发者最重要的素质之一。要定位并解决一个难以捉摸的 bug，需要技巧、直觉，有时甚至需要运气。即便对于王牌程序员来说，这有时也颇具挑战。异常流程在系统设计中至关重要。一个能帮助及早发现并处理 bug 的流程，即使你是王牌程序员，也绝对能让你的开发生活更轻松。不幸的是，异常流程常常被忽视。我曾几次听到“快速失败”这个说法，也见过异常被抛出却无人知晓去向的情况。对“快速失败”这个短语的理解方式有很多种。在我看来，“快速失败”体现了尽可能早地对 bug 做出反应的原则。例如，如果能在编译时就揭露潜在异常，就不要留到运行时；如果能在响应数据到达时就发现异常，就不要等到它在 UI 层引发问题。底线是我们绝不能让应用在用户面前崩溃。

在本节中，我们将重新审视目前已学过的底层异常处理技术，并从中推导出通用原则。

异常流程与功能流程的主要区别在于，异常流程的需求可能来自开发者。由于开发者比任何人都更清楚可能发生什么具体的错误，因此定义或提出异常体验是开发者的责任。更具体地说，我们需要明确我们想要什么和不想要什么：

1.  我们希望所有异常都能被正确地导向预定的位置。我们不希望异常被抛到调用栈的任意上层，或者根本未被捕获而导致应用崩溃。
2.  我们希望可恢复的异常能被静默处理，且对用户透明。
3.  我们希望不可恢复的异常能通过明确的行为和 UI 呈现来定义，并找到最佳方式向用户表达歉意。
4.  我们希望记录所有超出预期的逻辑流程。这包括可恢复和不可恢复异常。即使异常很小且不易察觉（就像无症状的新冠肺炎），也应被记录下来。日志记录反过来可以成为除漏洞挖掘之外的另一个 bug 报告来源。
5.  我们希望了解应用在现场发生崩溃时的确切情况，以便高效修复，并向上游准确报告。

带着这些需求，让我们更仔细地审视异常的类型，并思考分别处理它们的方法。异常可以从四个不同维度进行分类。

按严重程度划分，可分为可恢复异常和不可恢复异常。区别在于前者不会阻塞关键路径，而后者会。以 *Manyface* 为例；由某个 Feed 组件抛出的异常可以通过简单地隐藏该 *Feed* 来恢复，而由 *Moment* 抛出的异常则不然，因为它可能导致完全空白的屏幕。

从另一个维度看，可以分为可控异常和不可控异常。可控异常是指那些故意抛出的异常或带有错误指示器值的保护性提前返回。不可控异常则完全超出我们的预期，本质上是一种过于恶劣且明显的 bug，因此由运行时抛出。

我们还可以将异常分为外部异常和内部异常。例如，网络错误属于外部异常，而逻辑错误属于内部异常。

最后，还有全局异常和局部异常。全局异常只能通过全局处理器来处理；例如 `BAD_ACCESS` 和段错误。局部异常是那些可以在局部 catch 块或 `ErrorBoundary` 中捕获的异常。

下面，我们给出处理每种异常类别的基本原则：

1.  ![](img/510729_1_En_6_Figf_HTML.gif) 对于不可恢复异常，我们需要将它们一路抛到 UI 层，并向用户提供反馈，例如显示“出现问题”页面、弹出提示，或重置状态并跳转回登录页。
2.  ![](img/510729_1_En_6_Figg_HTML.gif) 对于可恢复异常，我们应用一种称为“静默日志”的技术。基本上，我们记录日志以便知晓，同时保持用户体验流程的连续性，使用户无从知晓。
3.  ![](img/510729_1_En_6_Figh_HTML.gif) 对于可控异常，我们记录所有需要的信息。
4.  ![](img/510729_1_En_6_Figi_HTML.gif) 我们通过尽力将不可控异常转化为可控异常来最小化它们。这同样通过细致的日志记录来实现。
5.  ![](img/510729_1_En_6_Figj_HTML.gif) 外部异常不完全在客户端逻辑的控制范围内，因此可以引入“重试”逻辑来缓解，而对于内部异常，我们通常不进行重试。
6.  ![](img/510729_1_En_6_Figk_HTML.gif) 全局异常在本质上不可恢复。因此，当所有局部异常处理器都失败时，它是最后的手段。

> 注意
>
> ![](img/510729_1_En_6_Figab_HTML.gif) 有意的、可控的、细致的日志记录通常比失控的崩溃转储更好。当发生失控的崩溃转储时，根本原因可能已经被掩盖。例如，Cocoa 中 `sendMsg` 的 `BAD_ACCESS` 可能由已释放的对象引起，而根据崩溃报告中的信息很难发现这一点。

JavaScript 有一个固有的优势。那就是，与大多数其他编程语言（如 C++ 和 Objective-C）不同，我们可以在 JavaScript 中使所有异常都成为局部异常。这意味着所有异常，包括空指针异常，都可以通过 catch 块或 `ErrorBoundary` 以异常的形式被捕获。让我们总结一下为让 *Manyface* 维持最低水平的无崩溃率所做的工作：

1.  ![](img/510729_1_En_6_Figl_HTML.gif) 始终应用一个顶层的错误边界，以捕获来自其内部的异常。
2.  ![](img/510729_1_En_6_Figm_HTML.gif) 始终在方法调用的入口点应用一个顶层的 catch 块。并可能将这些异常重定向到错误边界。

### 6.4.1 内置于软件架构的健壮性

为了正确设计异常处理机制，我们需要定义“气泡”（可以将其想象为新冠背景下的“气泡”概念）。更具体地说，我们需要定义两个关键点。（1）**入口点**基本上是“气泡”的边界，潜在有风险的原始数据由此进入，因此应被转换为完全合法且可预期的数据。（2）**崩溃点**代表“气泡”内特别需要关注的高风险部分。在程序层面，这些就是可能导致崩溃的代码行。

### 6.4.2 入口点

这是接收和处理外部数据的地方。在 `React Native` 中，我们有两个这样的位置，即（1）数据来自服务端时，以及（2）数据从原生层传递到 `JavaScript` 层时。从技术上讲，当涉及跨域通信时，我们需要将通用的、无类型的 JSON 反序列化为类型化的模型对象。此时，我们需要进行空值检查，以便优雅地回退，并在必要时抛出异常。

在此过程中，明确哪些字段是可选的、哪些是强制的、哪些是关键的，这一点非常重要。前两种类型是与服务端协商确定的，而最后一种类型完全由客户端决定。让我们看看分别处理它们的一种方式：

1.  可选字段中的空值：这属于逻辑流程而非异常流程，因为没有违反任何协议。因此，我们可以简单地为该字段提供一个默认值作为回退。
2.  强制字段中的空值：这次违反了协议。当识别到这种情况时，我们执行相同的回退操作，即为其设置一个默认值，并记录日志，以便我们知道某些事务已损坏，但我们会静默恢复，以免打扰用户。
3.  关键字段中的空值：此时，不仅协议被违反，而且缺失的字段属于关键路径，用户体验无法继续。在这种情况下，我们应在第一时间抛出异常。这是唯一一种我们会抛出异常的情况，该异常会有效中断整个模型处理过程，并应由 UI 层（一个 `component`）来处理。

> **注意**
> 95% 的崩溃源于不当处理来自服务器的非法响应，这是一个非官方的经验值。

### 6.4.3 崩溃点

让我们更具体一些；通过关注 `.` 和 `[]` 运算符，我们应当警惕**空指针异常**和**数组越界异常**。

> **注意**
> 在 `JavaScript` 中，越界访问并不会立即抛出异常。然而，在我看来，应该显式地处理它。这里，“尽早响应”的原则就派上了用场。

上述两种异常以及任何其他不常见的异常可能出现在三个地方：（1）`component` 内部，（2）全局函数内，以及（3）原生层内。我们已在 2.4 节中了解了如何使用**错误边界**来处理 `component` 中的异常，在 5.4 节中了解了如何将异步异常引导至**错误边界**，以及在 4.4 节中了解了如何将原生层异常引导至**错误边界**。我们将这种方法称为**筑墙隔离**。在处理异常时，我们还应该清楚哪些是可恢复的异常，哪些是不可恢复的异常。我们只在关键路径上为不可恢复的异常抛出异常，因为此时用户体验无法继续；其他发生在非必要逻辑流程中的异常被视为可恢复异常，应由各自的模块吞掉。再次强调，记录日志始终是必要的，尤其是在生产环境中发生问题时。

> **注意**
> 我们最不愿看到的是，一个微不足道的辅助子系统的异常危及到核心系统，就像音响系统的一个小故障导致汽车撞毁一样。

唯一尚未覆盖的地方是全局函数。一个好的实践是不要在全局函数中放置任何关键路径。这是因为在全局函数和 `component` 之间传递异常过于复杂，而 `component` 又需要在 UI 上相应地反映异常。通过仅应用可选路径（例如更新流程），所有异常都应按前述方法在内部吞掉。

### 6.4.4 最后手段：全局错误处理器

最后，即使有了完全防御性的代码，异常仍然可能发生。这些异常应被视为故障，只能由全局错误处理器来覆盖。执行全局错误处理主要有三种方式：

1.  一个包裹在应用根 `component` 外部的**错误边界**，用于显示“出现了一些问题”。
2.  安装一个 `RCTExceptionManager`，并为其绑定一个委托代理。
3.  使用 `react-native-exception-handler`。

在这些处理器中捕获的异常是不受控且不可恢复的异常。通常，它们是 `JavaScript` 层未被捕获的异常，或原生层的致命错误。全局处理器可用于执行诸如崩溃报告等任务，这可能直接从现场提供另一个宝贵的信息来源。尽管如此，更理想的做法是在开发和测试阶段尽早定位并解决这些问题。

> *就像悬崖边的扶手一样，最好还是不要依赖它们。*

### 6.4.5 总结

灾难是不可避免的。事实上，经历灾难（最好是规模较大的灾难）是培养一位顶尖程序员的关键要素之一。这是从功能实现者（第一级）和问题解决者（第二级）进阶到的新层次。当身处灾难不可避免的大规模系统中时，这些程序员在日常开发活动中展现出两个关键特质：

1.  愿意并有能力深入调查生产阶段出现的问题。
2.  愿意并有能力预先设计具有弹性的系统，并在灾难发生时提供尽可能多的信息以协助第 1 点。

优秀的榜样是内核程序员。在没有本书讨论的现代工具的情况下，他们可以设计并开发出一个主要使用纯 `goto` 语句来防御超复杂系统的异常流程。因此，在作者看来，培养这种思维方式可能比精通工具本身更重要。无论如何，追求一个零崩溃的应用程序符合我们最大的利益。

最后，请牢记，异常体验是用户体验的重要组成部分。我们需要与产品团队紧密合作，制定出一个良好的方案。

## 6.5 Native 模块深度解析

> *归根结底，一座桥就是跨平台所需的一切。*
>
> —福尔摩斯

在本节中，我们将引导你了解应用初始化之后发生的一系列过程。首先，我们将分别讲解 `React Native` 的 `Objective-C` 层和 `JavaScript` 层。然后，我们会深入探讨 `C++` 层。总的来说，这将帮助你理解 `React Native` 的各个部分是如何整合在一起，并作为一个稳固的整体运行的。

`Native 模块` 的目的是导出原生功能。从技术上讲，用原生代码编写的函数可以被注入到 `JavaScript` 运行时中，并直接被 `JavaScript` 代码使用。这是借助诸如 `JavaScriptCore` 之类的引擎实现的。原生方法的导出就是在此基础上，经过一些调整而构建的。

对 `Native 模块` 的调用并非具体的方法调用，而是被转换为通过桥接器发送的消息。在过去，参数在穿越桥接器时需要进行序列化和反序列化，这带来了性能开销。这是跨语言通信的代价。基于 `JSI` 的优化消除了这种序列化和反序列化的需求。

让我们先看一张全景图（图 6-5）。在此，我们需要关注同一流程的三个不同维度：(1) 调用层级维度，即图表的主流程；(2) 线程模型与锁的维度，用矩形和锁符号标记；(3) `Native 模块` 元数据的存储维度，用软盘符号标记。

**图 6-5** React Native 启动过程（阶段 0-1）

初始化流程大致分为三个阶段：预启动阶段、启动阶段，以及 `JavaScript` 层上的初始化阶段。这些阶段将在各自的章节中讨论。请注意，我们有一个专门的章节来解释线程和锁定机制，所以如果你在一开始对某些部分感到不清晰，请不要灰心。

好了，让我们开始这段旅程吧。

### 6.5.1 阶段 0：预启动

Native 模块的初始化始于宏 `RCT_EXTERN_MODULE`，该宏本身又应用了另外两个宏 `RCT_EXTERN_REMAP_MODULE` 和 `RCT_EXPORT_MODULE_NO_LOAD`（清单 6-9）。这些宏最终会在一个非常早期的阶段，将模块类填充到 `RCTModuleClasses` 中，这些类将在下一步用于实例化 `native 模块` 的实例。

1. 使用传入的模块名称定义 `@interface`。
2. 紧接着定义其 `@implementation`。
3. 实现 `moduleName`。这完全等同于 `Android` `native 模块` 实现中的 `getName()`。
4. 使用 `__attribute__((constructor))` 使其在所有其他操作之前注册模块。
5. 调用 `RCTRegisterModule` 来注册模块。

**注意：** `RCT_EXTERN_MODULE` 主要用于基于 `Swift` 的 native 模块，这些模块不允许使用 `load()` 方法。对于纯 `Objective-C`，我们可以使用更简单的版本 `RCT_EXPORT_MODULE` 达到相同效果。

```objective-c
```

#define `RCT_EXTERN_MODULE`(objc_name, objc_supername) `RCT_EXTERN_REMAP_MODULE`(, objc_name, objc_supername)

#define `RCT_EXTERN_REMAP_MODULE`( // -----------------------> 1)

js_name, objc_name, objc_supername)                \

objc_name:                                         \

objc_supername @                                   \

end @interface objc_name(`RCTExternModule`) \

@end                                               \

@implementation objc_name (`RCTExternModule`)        \

`RCT_EXPORT_MODULE_NO_LOAD`(js_name, objc_name) // --------> 2)

#define `RCT_EXPORT_MODULE_NO_LOAD`(js_name, objc_name)\

`RCT_EXTERN` void `RCTRegisterModule`(Class);          \

+(NSString *)moduleName                            \ // -> 3)

{                                                  \

return @ #js_name;                             \

}                                                  \

`__attribute__((constructor))`

static void `RCT_CONCAT`(initialize_,

objc_name)()                \ // -> 4)

{                                                  \

`RCTRegisterModule`([objc_name class]);          \ // -> 5)

}

```

**清单 6-9** 阶段 0-0：`RCT_EXTERN_MODULE` 的内部机制

在这个阶段结束时，让我们看看 `RCTRegisterModule` 是如何实现的（清单 6-10）。

1. 实例化单例实体 `RCTModuleClasses` 和 `RCTModuleClassesSyncQueue`。
2. 将类对象添加到 `RCTModuleClasses`。

```objective-c

void `RCTRegisterModule`(Class moduleClass)

{

static dispatch_once_t onceToken;

dispatch_once(&onceToken, ^{

`RCTModuleClasses` = [NSMutableArray new]; // ------> 1)

`RCTModuleClassesSyncQueue` = dispatch_queue_create(

"com.facebook.react.ModuleClassesSyncQueue",

DISPATCH_QUEUE_CONCURRENT

);

});

RCTAssert(

[moduleClass conformsToProtocol:@protocol(`RCTBridgeModule`)],

@"%@ does not conform to the `RCTBridgeModule` protocol",

moduleClass);

// Register module

dispatch_barrier_async(`RCTModuleClassesSyncQueue`, ^{

[`RCTModuleClasses` addObject:moduleClass]; // -----> 2)

});

}

```

**清单 6-10** 阶段 0-1：`RCTRegisterModule`@`RCTBridge`

在这个阶段结束时，**native 模块** 以其各自的类形式存在，并存储在 `RCTModuleClasses` 中。

### 6.5.2 阶段 1，引导启动

接下来，我们来看 **React Native** 应用的引导启动过程，更具体地说，是桥接器的初始化过程。

`RCTBridge` 提供了两种初始化方式：

1. 直接初始化：这种方式通过 `initWithBundleURL:moduleProvider:launchOptions:` 实现初始化，该方法直接将 Bundle URL 和**额外模块**（第 4.3.7 节）作为参数传入。
2. 委托初始化：这种方式通过 `initWithDelegate:launchOptions:` 实现初始化，其中 Bundle URL 和额外模块由委托提供。

我们将采用第二种方式，它更加灵活，也更符合 **iOS** 上的通用设计模式（代码清单 6-11）。

> **注意**
> 当同时通过指定初始化方法 `(initWithDelegate:bundleURL:moduleProvider: launchOptions:)` 提供了 Bundle URL 和委托时，后者（即委托）提供的信息将优先生效。

1. 初始化过程全部发生在 `application:didFinishLaunchingWithOptions:` 回调中。
2. 使用第二种方式初始化桥接器。这是关键的一行，我们可以从这里深入探索。
3. 使用桥接器初始化根视图。
4. 将根视图附加到 `window.rootViewController`，并使其可见。
5. 重写 `sourceURL(for bridge: RCTBridge!)` 以提供 Bundle。更具体地说，在调试模式下，使用 `RCTBundleURLProvider` 从 Metro 服务器加载 Bundle；否则，直接从 Assets 中读取 Bundle 文件。这里，`DEBUG` 宏定义在 `Build Settings ➤ Swift Compiler ➤ Custom Flags ➤ Other Swift Flags` 下。

```swift

@UIApplicationMain

class AppDelegate: UIResponder, UIApplicationDelegate, `RCTBridgeDelegate` {

    var window: UIWindow?

    var bridge: `RCTBridge`!

    func application(

        _ application: UIApplication,

        didFinishLaunchingWithOptions launchOptions: [UIApplication.LaunchOptionsKey: Any]?

    ) -> Bool { // ------------------------------------------> 1)

        self.bridge = `RCTBridge`( // ---------------------------> 2)

            delegate: self, launchOptions: launchOptions

        )

        let rootView = `RCTRootView`( // ------------------------> 3)

            bridge: self.bridge,

            moduleName: "ManyFaces",

            initialProperties: nil

        )

        self.window = UIWindow(frame: UIScreen.main.bounds)

        let rootViewController = UIViewController()

        rootViewController.view = rootView // -----------------> 4)

        self.window!.rootViewController = rootViewController; // > 4)

        self.window!.makeKeyAndVisible() // -------------------> 4)

        return true

    }

func sourceURL(for bridge: RCTBridge!) -> URL! { // -----> 5)

    #if DEBUG

        return RCTBundleURLProvider.sharedSettings().

            jsBundleURL(forBundleRoot:"index", fallbackResource: nil)

    #else

        return Bundle.main.url(

            forResource:"main", withExtension:"jsbundle"

        )

    #endif

}

}
```

*代码清单 6-11 阶段 1-0，AppDelegate 中的应用引导逻辑*

然后，我们来检查 `RCTBridge` 内部发生了什么（代码清单 6-12）。

1. 将步骤 0 中的委托（一个 `AppDelegate` 实例）设置到桥接器。
2. 继续执行。
3. 调用阶段 0 中实现的委托方法 `sourceURLForBridge`，以获取 Bundle URL。
4. 实例化 `RCTCxxBridge`，它是 `RCTBridge` 下方的另一层，直接与 **C++** 层交互。`RCTCxxBridge` 是我们在本节将要深入分析的层次。
5. 继续进入 `RCTCxxBridge`。

```objc
- (instancetype)initWithDelegate:(id)delegate

                  bundleURL:(NSURL *)bundleURL

              moduleProvider:(RCTBridgeModuleListProvider)block

               launchOptions:(NSDictionary *)launchOptions

{

    if (self = [super init]) {

        _delegate = delegate; // ------------------------------> 1)

        _bundleURL = bundleURL;

        _moduleProvider = block;

        _launchOptions = [launchOptions copy];

        [self setUp]; // --------------------------------------> 2)

    }

    return self;

}

...

- (void)setUp

{

    ... // 性能日志

    Class bridgeClass = self.bridgeClass;

    // 仅当委托的 Bundle URL 发生改变时，才从委托更新 Bundle URL

    NSURL *previousDelegateURL = _delegateBundleURL;

    _delegateBundleURL =

        [self.delegate sourceURLForBridge:self];// --------------> 3)

    if (_delegateBundleURL &&

        ![_delegateBundleURL isEqual:previousDelegateURL]) {

        _bundleURL = _delegateBundleURL; // -------------------> 3)

    }

    // 清理 Bundle URL

    _bundleURL = [RCTConvert NSURL:_bundleURL.absoluteString];//>3)

    // ... 调试模式相关

    self.batchedBridge = [[bridgeClass alloc] // ------------> 4)

        initWithParentBridge:self];

    [self.batchedBridge start]; // --------------------------> 5)

    // ... 性能相关

}
```

# 代码清单 6-12 阶段 1-1，设置 RCTBridge

如前所述，`RCTCxxBridge` 是 `Objective-C` 与 `C++` 之间的切分点。在 React Native 中，有四个主要的 C++ 实体：`Instance`、`JSIExecutor`、`JsToNativeBridge` 和 `NativeToJsBridge`。它们的名称本身就说明了各自的功能。`JSIExecutor` 执行以 Bundle 或字符串字面量形式加载的 `JavaScript`。`JsToNativeBridge` 和 `NativeToJsBridge` 负责 `JavaScript` 与**原生层**之间的双向通信。而 `Instance` 作为它们的容器，向上层提供接口。`RCTCxxBridge` 下一阶段的主要任务是初始化 `Instance` 及其关联实体（代码清单 6-13）。

1. 初始化 `JavaScript` 线程。所有 JavaScript 代码都将在此线程上执行。在 `runRunLoop` 内部，利用 `iOS` 运行循环技术来启动一个持久线程。
2. 使用委托提供的**原生模块**实例，初始化它们对应的 `RCTModuleData`，`RCTModuleData` 存储了**原生模块**的所有元数据（第 4.3.2 节）。如果委托实现了阶段 0 中的 `extraModulesForBridge`，则此步骤生效。更具体地说，此步骤可用于 `iOS` 上的依赖注入（第 4.3.7 节）。
3. 使用存储在 `RCTModuleClasses` 中的原生模块类，初始化它们对应的 `RCTModuleData`（第 4.3.2 节）。`RCTModuleClasses` 由我们之前章节中经常用于导出**原生模块**的 `RCT_EXTERN_MODULE` 宏填充。我们将在第 4.3.2.1 节中很快研究这一步。此步骤将引向下一个关键阶段（1-3）。
4. 此方法不用于生产环境。
5. 实例化 `Instance`。
6. 初始化 `JSCExecutorFactory`，它是 `JSIExecutor` 的提供者。
7. 初始化这四个实体。注意，此步骤在 `JavaScript` 线程上异步执行。
8. 加载 `JavaScript` Bundle。
9. 在步骤 3、7 和 8 完成后，执行加载的 `JavaScript` Bundle。注意，这是通过 `prepareBridge` 来保证的。

```objective-c
- (void)start
{
    ... // 性能分析
    // 提前设置 JS 线程
    _jsThread = [[NSThread alloc] initWithTarget:[self class]
                                        selector:@selector(runRunLoop) object:nil]; // ----------> 1)
    _jsThread.name = RCTJSThreadName;
    _jsThread.qualityOfService =
        NSOperationQualityOfServiceUserInteractive;
    #if RCT_DEBUG
        _jsThread.stackSize *= 2;
    #endif
    [_jsThread start];

    dispatch_group_t prepareBridge = dispatch_group_create();
    ... // 性能日志

    [self registerExtraModules]; // -------------------------> 2)
    // 初始化所有无法延迟加载的原生模块
    (void)[self _initializeModules:RCTGetModuleClasses()
           withDispatchGroup:prepareBridge lazilyDiscovered:NO]; // --> 3)
    [self registerExtraLazyModules]; // ---------------------> 4)

    ... // 性能日志

    // 此处实际上不执行任何操作。真正的工作在 initializeBridge 中完成。
    _reactInstance.reset(new Instance); // ------------------> 5)

    __weak RCTCxxBridge *weakSelf = self;
    // 准备执行器工厂（共享指针用于复制到 block 中）
    std::shared_ptr<JSExecutorFactory> executorFactory;
    if (!self.executorClass) {
        ...
        if (!executorFactory) {
            executorFactory =
                std::make_shared<JSExecutorFactory>(nullptr); // ---> 6)
        }
    } else {
        ...
    }

    // 在初始模块元数据收集完成后（参见 initModules），调度实例初始化
    dispatch_group_enter(prepareBridge); // -----------------> 7)
    [self ensureOnJavaScriptThread:^{
        [weakSelf _initializeBridge:executorFactory]; // ------> 7)
        dispatch_group_leave(prepareBridge);
    }];

    // 异步加载源代码，然后存储以供后续执行
    dispatch_group_enter(prepareBridge); // -----------------> 8)
    __block NSData *sourceCode;
    [self
        loadSource:^(NSError *error, RCTSource *source) { // --> 8)
            if (error) {
                [weakSelf handleError:error];
            }
            sourceCode = source.data;
            dispatch_group_leave(prepareBridge);
        }
        ... // 用于调试
    ];

    // 等待模块和源代码都加载完成
    dispatch_group_notify(prepareBridge, // -----------------> 9)
                         dispatch_get_global_queue(QOS_CLASS_USER_INTERACTIVE, 0),
                         ^{
                             RCTCxxBridge *strongSelf = weakSelf;
                             if (sourceCode && strongSelf.loading) {
                                 [strongSelf executeSourceCode:sourceCode sync:NO]; // –> 9)
                             }
                         });
    ...
}
```

## 清单 6-13 阶段 1-2，启动 `RCTCxxBridge`

接下来，我们检查步骤 3 中的 `initializeModules`。这实际上是与本章最相关的步骤，因为它是所有**原生模块**（以及**视图管理器**）被实例化的地方。同样，为了清晰起见，删除了所有不相关的代码（清单 6-14）。

1. 通过 `_registerModulesForClasses` 将原生模块的原始类转换为 `RCTModuleData`。此步骤类似于 `registerExtraModules`（阶段 1-2，步骤 2）。不同之处在于，**原生模块**在此步骤中不会被实例化。我们将在清单 6-15 中查看此方法的实现。

2. 对于不是通过 `registerAdditionalModuleClasses` 传入的普通**原生模块**，`lazilyDiscovered` 设置为 `NO`。

3. 初始化那些需要在主队列上设置且已被实例化的**原生模块**，即由 `registerExtraModules` 提供的**原生模块**实例属于此类（阶段 1-2，步骤 2）。

4. 初始化并实例化那些需要在主队列上设置但通过其他方式（使用 `RCT_EXTERN_MODULE` 宏）提供的**原生模块**。`_prepareModulesWithDispatchGroup` 的实现如清单 6-16 所示。

## 清单 6-14
### 阶段 1-3，初始化模块

```objective-c
- (NSArray *)

_initializeModules:(NSArray *)modules

   withDispatchGroup:(dispatch_group_t)dispatchGroup

   lazilyDiscovered:(BOOL)lazilyDiscovered

{

    // 为自动导出的模块设置 moduleData

    NSArray *moduleDataById =

        [self _registerModulesForClasses:modules

                     lazilyDiscovered:lazilyDiscovered]; // --> 1)

    if (lazilyDiscovered) {

        // --------------------------------------------------------> 2)

    } else {

        for (RCTModuleData *moduleData in _moduleDataByID) {

            if (moduleData.hasInstance &&

                (!moduleData.requiresMainQueueSetup || RCTIsMainQueue())

               ) {

                (void)[moduleData instance]; // -------------------> 3)

            }

        }

        ...

        _moduleSetupComplete = YES;

        [self _prepareModulesWithDispatchGroup:dispatchGroup]; //> 4)

    }

    // ... 性能分析

    return moduleDataById;

}
```

我们来看一下 `_registerModulesForClasses`（清单 6-15）。

1.  实例化 `RCTModuleData`。

2.  将其保存到相应的数据结构中。

## 清单 6-15
### 阶段 1-4，初始化模块（续）

```objective-c
- (NSArray *)

_registerModulesForClasses:(NSArray *)moduleClasses

        lazilyDiscovered:(BOOL)lazilyDiscovered

{

    ...

    NSArray *moduleClassesCopy = [moduleClasses copy];

    NSMutableArray *moduleDataByID =

        [NSMutableArray arrayWithCapacity:moduleClassesCopy.count];

    for (Class moduleClass in moduleClassesCopy) {

        if (RCTTurboModuleEnabled() &&

            [moduleClass conformsToProtocol:

                @protocol(RCTTurboModule)]

           ) {

            continue;

        }

        NSString *moduleName =

            RCTBridgeModuleNameForClass(moduleClass);

        // 检查模块名称冲突

        ...

        moduleData = [[RCTModuleData alloc]

            initWithModuleClass:moduleClass bridge:self]; // ------> 1)

        _moduleDataByName[moduleName] = moduleData; // --------> 2)

        [_moduleClassesByID addObject:moduleClass]; // --------> 2)

        [moduleDataByID addObject:moduleData]; // -------------> 2)

    }

    [_moduleDataByID addObjectsFromArray:moduleDataByID]; // --> 2)

    ...

    return moduleDataByID;

}
```

清单 6-16 给出了之前使用的 `_prepareModulesWithDispatchGroup` 的简化版本，其中删除了所有非关键逻辑。如您所见，这是另一个迭代，调用了 `RCTModuleData` 的 `instance`。请注意，这就是 `prepareBridge` 调度队列组（在阶段 1-3，步骤 2 中准备）被应用的地方。

1.  初始化并实例化原生模块。

2.  根据 `requiresMainQueueSetup` 的指示，在主队列上应用初始化。如前所述，此操作是 `prepareBridge` 调度队列组的一部分。

```objective-c
- (void)_prepareModulesWithDispatchGroup:

    (dispatch_group_t)dispatchGroup

{

    ...

    BOOL initializeImmediately = NO;

    if (dispatchGroup == NULL) {

        // ... 此处不应用条件

    }

    // ... 性能

    for (RCTModuleData *moduleData in _moduleDataByID) {

        if (moduleData.requiresMainQueueSetup) {

            dispatch_block_t block = ^{ // ----------------------> 2)

                if (self.valid &&

                    ![moduleData.moduleClass

                        isSubclassOfClass:[RCTCxxModule class]]

                   ) {

                    // ...

                    (void)[moduleData instance]; // -----------------> 1)

                    [moduleData gatherConstants]; // ----------------> 1)

                    // ...

                }

            };

            if (initializeImmediately && RCTIsMainQueue()) {

                // 此处不应用条件

            } else {

                if (dispatchGroup) {

                    dispatch_group_async( // ---------------------> 2)

                        dispatchGroup, dispatch_get_main_queue(), block

                    );

                }

            }

            _modulesInitializedOnMainQueue++;

        }

    }

    ...

}
```

# 清单 6-16
## 阶段 1-5，初始化模块（续）

此时，**原生模块**以 `RCTModuleData` 的形式存储在 `_moduleDataByID` 中。其中，那些需要在主队列上设置的**原生模块**已被初始化并提前实例化。其余的**原生模块**将在后续阶段运行时实例化。在进入这些阶段之前，我们先看一下 `requiresMainQueueSetup`。

### 6.5.2.1 `requiresMainQueueSetup`

`requiresMainQueueSetup` 是定义在 `RCTBridgeModule` 中的一个类方法，任何原生模块都可以重写它。当返回 `true` 时，表示该原生模块需要在主队列中进行设置，即需要在主队列中完成初始化。这是需要主队列设置的显式类型。正如我们刚才所见，需要主队列设置的模块会在引导阶段提前被实例化。

还有一些原生模块是隐式需要主队列设置的。更具体地说，如果一个原生模块拥有自定义的 `init` 方法或重写了 `constantsToExport`，它就会被判定为需要主队列设置。这种隐式需求在引导阶段也会通过以下警告消息被强调：

```
Module HelloWorldManager requires main queue setup since it overrides `constantsToExport` but doesn't implement `requiresMainQueueSetup`. In a future release React Native will default to initializing all native modules on a background thread unless explicitly opted-out of.
```

实际体现此逻辑的代码位于 `RCTModuleData` 的 `setUp` 方法中（清单 6-17）。实际上，这个方法的唯一目的就是判断原生模块是否需要主队列。

```
- (void)setUp
{
  // ... 无关逻辑
  _hasConstantsToExport =
    [_moduleClass instancesRespondToSelector:
      @selector(constantsToExport)
    ];

  const BOOL implementsRequireMainQueueSetup =
    [_moduleClass respondsToSelector:
      @selector(requiresMainQueueSetup)];

  if (implementsRequireMainQueueSetup) {
    _requiresMainQueueSetup =
      [_moduleClass requiresMainQueueSetup];
  } else {
    static IMP objectInitMethod;
    static dispatch_once_t onceToken;
    dispatch_once(&onceToken, ^{
      objectInitMethod =
        [NSObject instanceMethodForSelector:@selector(init)];
    });

    const BOOL hasCustomInit = !_instance &&
      [_moduleClass instanceMethodForSelector:@selector(init)] != objectInitMethod;

    _requiresMainQueueSetup =
      _hasConstantsToExport || hasCustomInit;

    if (_requiresMainQueueSetup) {
      const char *methodName = "";
      if (_hasConstantsToExport) {
        methodName = "constantsToExport";
      } else if (hasCustomInit) {
        methodName = "init";
      }
      RCTLogWarn(
        @"Module %@ requires main queue setup since it overrides `%s` but doesn't implement "
          "`requiresMainQueueSetup`. In a future release React Native will default to initializing all native modules "
          "on a background thread unless explicitly opted-out of.",
        _moduleClass,
        methodName);
    }
  }
}
```
**清单 6-17**
设置 `RCTModuleData`

我们知道 `RCTModuleData` 的初始化和实例化是在 `RCTCxxBridge` 的两个方法——`_registerModulesForClasses` 和 `registerExtraModules` 中完成的。而 `setUp` 方法最终会从那里被调用。

### 6.5.2.2 线程与锁

理解该流程（图 6-5）的一个难点在于线程模型和锁。有些锁在调用栈中嵌套，并作用于不同阶段，这掩盖了实际的运作机制。

我们遇到的第一个锁横跨阶段 0 和阶段 1。在 `RCTRegisterModule` 中将原生模块类添加到 `RCTModuleClasses` 时，会在调度队列 `RCTModuleClassesSyncQueue` 上应用一个调度屏障（清单 6-18）。

```
...
dispatch_barrier_async(RCTModuleClassesSyncQueue, ^{
  [RCTModuleClasses addObject:moduleClass];
});
...
```
**清单 6-18**
阶段 0 中的锁

这是为了确保在阶段 1 从 `RCTModuleClasses` 读取数据之前，所有模块类都已被成功存储（清单 6-19）。

```
- (void)start
{
  ...
  (void)[self _initializeModules:RCTGetModuleClasses()
              withDispatchGroup:prepareBridge lazilyDiscovered:NO];
  ...
}
```
**清单 6-19**
在阶段 1 等待锁

在 `RCTGetModuleClasses()` 内部，使用了 `dispatch_sync` 来等待所有调度屏障完成（清单 6-20）。

```
NSArray *RCTGetModuleClasses(void)
{
  __block NSArray *result;
  dispatch_sync(RCTModuleClassesSyncQueue, ^{
    result = [RCTModuleClasses copy];
  });
  return result;
}
```
**清单 6-20**
`RCTGetModuleClasses`

第二个锁位于阶段 1，它围绕着一个调度组 `prepareBridge` 生效。首先，该调度组被一路传递到 `_prepareModulesWithDispatchGroup`，在那里为每个原生模块创建代码块，并将其发送到主线程（清单 6-21）。

```
- (void)_prepareModulesWithDispatchGroup:(dispatch_group_t)dispatchGroup
{
  ...
  for (RCTModuleData *moduleData in _moduleDataByID) {
    if (moduleData.requiresMainQueueSetup) {
      dispatch_block_t block = ^{
        ...
      };
      ...
      if (dispatchGroup) {
        dispatch_group_async(
          dispatchGroup, dispatch_get_main_queue(), block
        );
      }
      _modulesInitializedOnMainQueue++;
    }
  }
  ...
}
```
**清单 6-21**
传递到 `_prepareModulesWithDispatchGroup`

接下来，调度组被用于：(1) 在 JavaScript 线程上初始化桥接，以及 (2) 加载 bundle（清单 6-22）。

```
- (void)start
{
  ...
  dispatch_group_enter(prepareBridge); // -----------------> 1)
  [self ensureOnJavaScriptThread:^{
    [weakSelf _initializeBridge:executorFactory];
    dispatch_group_leave(prepareBridge); // ---------------> 1)
```

}];

dispatch_group_enter(prepareBridge); // -----------------> 2)

__block NSData *sourceCode;

[self loadSource:^(NSError *error, RCTSource *source) {

if (error) {

[weakSelf handleError:error];

}

sourceCode = source.data;

dispatch_group_leave(prepareBridge); // ---------------> 2)

}

...

}

清单 6-22

初始化桥接并加载 bundle

最后，在所有前置条件都满足后，JavaScript 执行可以开始（清单 6-23）。

```
- (void)start
{
    ...
    dispatch_group_notify(
        prepareBridge,
        dispatch_get_global_queue(QOS_CLASS_USER_INTERACTIVE, 0),
        ^{
            RCTCxxBridge *strongSelf = weakSelf;
            if (sourceCode && strongSelf.loading) {
                [strongSelf executeSourceCode:sourceCode sync:NO];
            }
        }
    );
    ...
}
```

清单 6-23

在所有操作完成后执行 JavaScript

### 6.5.3 第二阶段，JavaScript 层的原生模块

`原生模块`初始化的最后一步发生在`JavaScript`层。

再次，让我们从全局视角（图 6-6）来看`JavaScript`执行开始后发生了什么。这一步涉及通过 `global` 对象直接在原生层与 JS 层之间进行通信。更具体地说，`JavaScript`层和原生层都会向 `global` 对象注入函数和类，供对方在特定阶段调用。

![](img/510729_1_En_6_Fig6_HTML.png)

**图 6-6** React Native 启动过程（第二阶段）

我们已经看到，要导入一个`原生模块`时，我们并不使用普通的 ES6 `require()`。相反，我们使用的是 `NativeModules.xxx`，这实际上是`JavaScript`层原生模块初始化的真正入口点。

让我们看看内部发生了什么（代码清单 6-24）。

> **注意**
> 在`JavaScript`层，所有相关的源代码文件都位于 `react-native/Libraries/BatchedBridge` 目录下。

```javascript
let NativeModules: {[moduleName: string]: Object, ...} = {};

if (global.nativeModuleProxy) {
  NativeModules = global.nativeModuleProxy;
} else if (!global.nativeExtensions) {
  // ... 无关的逻辑
}
```

**代码清单 6-24** 第二阶段-0，在 JavaScript 层引用 `NativeModules`

> **注意**
> 此处，我们只介绍生产环境下的逻辑流程，即当 JS 包从包文件加载，且原生层与 JavaScript 层共享同一运行时的情况。

在这里，原生的 `nativeModuleProxy` 被注入到`C++`层的 `global` 对象中，该对象由 `NativeModuleProxy` 支持。我们将在本主题的后半部分讨论其确切机制。现在，我们需要知道的是，`NativeModules.xxx` 会调用 `NativeModuleProxy` 的 getter 方法（代码清单 6-25）。

1. 这是当我们导入一个`原生模块`时会被调用的 getter 方法。
2. 继续下一步（代码清单 6-26）。

```cpp
class JSIExecutor::NativeModuleProxy : public jsi::HostObject {
public:
  NativeModuleProxy(
    std::shared_ptr<NativeModuleRegistry> nativeModules
  ) : weakNativeModules_(nativeModules) {}

  Value get(Runtime &rt, const PropNameID &name) override //-> 1)
  {
    if (name.utf8(rt) == "name") {
      return jsi::String::createFromAscii(rt, "NativeModules");
    }
    auto nativeModules = weakNativeModules_.lock();
    if (!nativeModules) {
      return nullptr;
    }
    return nativeModules->getModule(rt, name); // ---------> 2)
  }

  void set(Runtime &, const PropNameID &, const Value &) override
  {
    throw std::runtime_error(
      "Unable to put on NativeModules: Operation unsupported");
  }

private:
  std::weak_ptr<NativeModuleRegistry> weakNativeModules_;
};
```

**代码清单 6-25** 第二阶段-1，在原生层调用 `NativeModuleProxy@JSIExecutor` 的 `get` 方法

1. 检查`原生模块`的信息是否已经缓存在 `m_objects` 中。如果是，则返回缓存的值。
2. 进入下一步，创建`原生模块`的信息。此步骤最终会调用一个`JavaScript`方法来创建原生模块信息（代码清单 6-27）。
3. 将新创建的`原生模块`信息添加到缓存中。
4. 将新创建的`原生模块`信息返回给`JavaScript`层。

```cpp
Value JSINativeModules::getModule(Runtime &rt, const PropNameID &name) {
  if (!m_moduleRegistry) {
    return nullptr;
  }
  std::string moduleName = name.utf8(rt);
  const auto it = m_objects.find(moduleName); // ----------> 1)
  if (it != m_objects.end()) {
    return Value(rt, it->second); // ----------------------> 1)
  }
  auto module = createModule(rt, moduleName); // ----------> 2)
  if (!module.hasValue()) {
    // 允许查找继续在对象自身的属性中进行，这允许对 NativeModules 进行重写
    return nullptr;
  }
  auto result =
    m_objects.emplace(
      std::move(moduleName),std::move(*module)
    ).first; // -------------------------------------------> 3)
  return Value(rt, result->second); // --------------------> 4)
}
```

**代码清单 6-26** 第二阶段-2，原生层的 `getModule@JSINativeModules`

1. 从 `m_moduleRegistry` 获取原生模块的元数据，`m_moduleRegistry` 是存储 `RCTModuleData` 的数据结构的`C++`对应物。在此步骤中，所有方法和常量都是从第一阶段生成的 `RCTModuleData` 中的`原生模块`中提取的。
2. 使用相关信息调用 `__fbGenNativeModule`（代码清单 6-28）。
3. 返回 `__fbGenNativeModule` 的结果，该结果对象最终会返回给`JavaScript`层。

```cpp
folly::Optional<std::unique_ptr<jsi::HostObject>>
JSINativeModules::createModule(
  Runtime &rt,
  const std::string &name
) {
  ...
  if (!m_genNativeModuleJS) { // --------------------------> 2)
    m_genNativeModuleJS =
      rt.global().getPropertyAsFunction(rt, "__fbGenNativeModule");
  }
```

## 原生调用的本质

```cpp
auto result = m_moduleRegistry->getConfig(name); // -----> 1)

if (!result.hasValue()) {

return folly::none;

}

Value moduleInfo = m_genNativeModuleJS->call( // --------> 2)

rt,

valueFromDynamic(rt, result->config),

static_cast(result->index)

);

CHECK(!moduleInfo.isNull())

 module(

moduleInfo.asObject(rt).getPropertyAsObject(rt, "module"));

...

return module; // ---------------------------------------> 3)

}
```

### 代码清单 6-27 第二阶段-3，原生层的 `createModule@JSINativeModules`

1. 遍历这个**原生模块**的所有方法。
2. 为这些方法创建`JavaScript`层的对应物。
3. 将 `genModule` 注入为 `__fbGenNativeModule`，以便可以从原生层调用它。

```javascript
function genModule(

config: ?ModuleConfig,

moduleID: number,

): ?{

name: string,

module?: Object,

...

} {

if (!config) { return null; }

const [

moduleName,

constants,

methods,

promiseMethods,

syncMethods

] = config;

...

if (!constants && !methods) {

// 模块内容将在后续惰性填充

return {name: moduleName};

}

const module = {};

methods && methods.forEach((methodName, methodID) => { // -> 1)

const isPromise =

promiseMethods && arrayContains(promiseMethods, methodID);

const isSync =

syncMethods && arrayContains(syncMethods, methodID);

...

const methodType =

isPromise ? 'promise' : isSync ? 'sync' : 'async';

module[methodName] = genMethod(

moduleID, methodID, methodType

); // -------------------------------------------------> 2)

});

Object.assign(module, constants);

...

return {name: moduleName, module};

}

...

global.__fbGenNativeModule = genModule; // ----------------> 3)

...
```

### 代码清单 6-28 第二阶段-4，JavaScript 层的 `__fbGenNativeModule@NativeModules`

最后，我们来审视一下 `genMethod`。此时，原生调用的机制对我们来说应该已经非常清晰了（清单 6-29）。

1.  将 `Promise` 包裹在实际的原生调用周围。
2.  使用 `enqueueNativeCall` 并传入 `moduleID` 和 `methodID` 来执行异步原生调用。
3.  使用 `callNativeSyncHook` 并传入 `moduleID` 和 `methodID` 来执行同步原生调用。

```javascript
function genMethod (

moduleID: number, methodID: number, type: MethodType

) {

let fn = null;

if (type === 'promise') {

fn = function promiseMethodWrapper(...args: Array) {

// In case we reject, capture a useful stack trace here.

const enqueueingFrameError: ExtendedError = new Error();

return new Promise((resolve, reject) => { // --------> 1)

BatchedBridge.enqueueNativeCall( // ---------------> 2)

moduleID,

methodID,

args,

data => resolve(data), // -----------------------> 1)

errorData => reject(updateErrorWithErrorData( // --> 1)

errorData, enqueueingFrameError)

),

);

});

} else {

fn = function nonPromiseMethodWrapper(...args: Array) {

const lastArg =

args.length > 0 ? args[args.length - 1] : null;

const secondLastArg =

args.length > 1 ? args[args.length - 2] : null;

const hasSuccessCallback = typeof lastArg === 'function';

const hasErrorCallback =

typeof secondLastArg === 'function';

hasErrorCallback && invariant(hasSuccessCallback,

'Cannot have a non-function arg after a function arg.',

);

const onSuccess = hasSuccessCallback ? lastArg : null;

const onFail = hasErrorCallback ? secondLastArg : null;

const callbackCount =

hasSuccessCallback + hasErrorCallback;

args = args.slice(0, args.length - callbackCount);

if (type === 'sync') {

return BatchedBridge.callNativeSyncHook( // -------> 3)

moduleID,

methodID,

args,

onFail,

onSuccess,

);

} else {

BatchedBridge.enqueueNativeCall( // ---------------> 2)

moduleID,

methodID,

args,

onFail,

onSuccess,

);

}

};

}

fn.type = type;

return fn;

}
```

清单 6-29 阶段 2-5，JavaScript 层 `NativeModules` 中的 `genMethod`

我们到达了 `JavaScript` 层的最后一站——原生调用。如您所见，所有原生调用本质上都收敛为从原生层注入的两个方法（清单 6-30）。

1.  `nativeFlushQueueImmediate` 用于异步方法调用。
2.  `nativeCallSyncHook` 用于同步方法调用。上述两个调用都接收在前面步骤中通过 `NativeModuleProxy`（另一个从原生层注入的实体）获得的模块 ID 和方法 ID。
3.  一个队列，用于在五毫秒内聚合异步方法调用。

```javascript
enqueueNativeCall(

moduleID: number,

methodID: number,

params: any[],

onFail: ?Function,

onSucc: ?Function,

) {

this.processCallbacks(

moduleID, methodID, params, onFail, onSucc

);

...

this._queue[MODULE_IDS].push(moduleID);

this._queue[METHOD_IDS].push(methodID);
```

this._queue[PARAMS].push(params);

const now = Date.now();

if (

global.nativeFlushQueueImmediate &&

now - this._lastFlush >= MIN_TIME_BETWEEN_FLUSHES_MS // -> 3)

) {

const queue = this._queue;

this._queue = [[], [], [], this._callID];

this._lastFlush = now;

global.nativeFlushQueueImmediate(queue); // -----------> 1)

}

}

...

callNativeSyncHook(

moduleID: number,

methodID: number,

params: any[],

onFail: ?Function,

onSucc: ?Function,

): any {

this.processCallbacks(

moduleID, methodID, params, onFail, Succ

);

return global.nativeCallSyncHook(

moduleID, methodID, params

); // ---------------------------------------------------> 2)

}

清单 6-30

JavaScript 层 MessageQueue 中的 enqueueNativeCall

接下来，我们将探讨之前讨论的引导过程中缺失的部分——与 `JavaScriptCore` 直接交互的 `C++` 层。我们将回答三个尚未解决的具体问题：(1) 如何通过 `JavaScriptCore` 执行 bundle，(2) 如何在 `JavaScriptCore` 和 `React Native` 运行时之间实现双向通信，以及 (3) `原生模块`的元数据如何存储在 `C++` 层，这揭示了到 `Objective-C` 层的方法调用机制。

## 执行 Bundle

`JSCRuntime` 是 `JavaScript` 与原生通信的核心，它基本上是对 `JavaScriptCore` 的封装。让我们先熟悉一些 `JavaScriptCore` 的 API，然后直接深入其核心。

`JSEvaluateScript()` 以 `JSStringRef` 形式运行脚本，`JSStringRef` 可以通过 `JSStringCreateWithUTF8CString()` 从普通字符串创建。而 `JSStringRelease()` 用于释放 `JSStringRef`。这些函数是 `evaluateJavaScript` 的构建块，`evaluateJavaScript` 最终在 `React Native` 引导（第 4.3.2 节）的最后一步被调用以执行 bundle。接下来，我们看一下 `JSCRuntime` 的功能以了解其概貌（清单 6-31）。

1.  这是最终执行 bundle 的地方。

```cpp
jsi::Value JSCRuntime::evaluateJavaScript(
    const std::shared_ptr<Buffer> &buffer,
    const std::string &sourceURL) {
  std::string tmp(
      reinterpret_cast<const char *>(buffer->data()), buffer->size()
  );
  JSStringRef sourceRef =
      JSStringCreateWithUTF8CString(tmp.c_str());
  JSStringRef sourceURLRef = nullptr;
  if (!sourceURL.empty()) {
    sourceURLRef = JSStringCreateWithUTF8CString(
        sourceURL.c_str());
  }
  JSValueRef exc = nullptr;
  JSValueRef res =
      JSEvaluateScript( // --------------------------------> 1)
          ctx_, sourceRef, nullptr, sourceURLRef, 0, &exc);
  JSStringRelease(sourceRef);
  if (sourceURLRef) {
    JSStringRelease(sourceURLRef);
  }
  checkException(res, exc);
  return createValue(res);
}
```

清单 6-31

`JSCRuntime::evaluateJavaScript`

## 双向通信

同样，让我们先了解一些 `JavaScriptCore` 的 API。我们知道通信是围绕 `global` 对象展开的。我们使用 `JSContextGetGlobalObject()` 来获取该对象的 `C++` 表示形式。然后，我们可以将原生实例和函数注入到这个对象中，供 `JavaScript` 层调用。

原生实例通过三个步骤注入到 `JavaScript` 的 `global` 对象中：

1.  使用 `JSClassCreate()` 并通过 `JSClassDefinition` 将 `C++` 类映射到 `JavaScript`。
2.  使用 `JSObjectMake()` 实例化此类。
3.  使用 `JSObjectSetProperty()` 将该实例注入到 `global` 对象中。

接下来，我们看看将 `NativeModuleProxy` 注入到 global 对象的代码，该代码促成了在 `JavaScript` 层建立`原生模块`的双向通信（清单 6-32）。

1.  `global()` 是一个包装函数，它使用 `JSContextGetGlobalObject()` 获取 `global` 对象，并用 `jsi::Object` 将其包装后返回。
2.  `jsi::Object::setProperty()` 是 `JSObjectSetProperty()` 的包装。
3.  `jsi::Object::createFromHostObject` 是 `JSClassCreate()` 和 `JSObjectMake()` 的包装。

```cpp
void JSIExecutor::initializeRuntime() {
  SystraceSection s("JSIExecutor::initializeRuntime");
  runtime_->global().setProperty( // --------------------> 1,2)
      *runtime_,
      "nativeModuleProxy",
      Object::createFromHostObject( // ----------------------> 3)
          *runtime_, std::make_shared<NativeModuleProxy>(
              nativeModules_
          )
      )
  );
  ...
```

清单 6-32

注入 `nativeModuleProxy`

这就是对象 `nativeModuleProxy` 如何被提供给 `JavaScript` 层的方式。其他关键函数，例如 `nativeFlushQueueImmediate()` 和 `nativeCallSyncHook()`，也以类似的方式被注入到 global 对象中。

### 6.5.6 原生模块元数据

如前所述，元数据也存储在 `C++` 层。这是通过将 `RCTModuleData` 的引用保存到 `RCTNativeModule` 中实现的，而 `RCTNativeModule` 又依次存储在 `Instance::moduleRegistry_` 中。

`RCTNativeModule` 充当 `RCTModuleData` 的一个简单 `C++` 封装。我们以方法调用为例来看一下（列表 6-33）。

1. 从 `RCTModuleData` 获取方法对象。
2. 调用该方法。在内部，它使用 `NSInvocation` 动态调用该方法。

```cpp
static MethodCallResult
invokeInner(RCTBridge *bridge, RCTModuleData *moduleData, unsigned int methodId, const folly::dynamic &params)
{
  if (!bridge || !bridge.valid || !moduleData) {
    return folly::none;
  }
  id method = moduleData.methods[methodId];//>1)
  ...
  NSArray *objcParams = convertFollyDynamicToId(params);
```

### 6.5.7 小结

这是一个相当沉重的章节。编写它需要付出巨大努力，我猜想阅读它的难度也只会更大，甚至有过之而无不及。如果你足够细心，可能已经解答了几个文档中尚未明确记载的实际问题，例如：

1.  应用的启动引导过程是怎样的？启动渲染时间是衡量五级应用关键指标的核心要素之一。解答这个问题，我们就能知道原生模块的初始化可能会阻塞启动引导过程。因此，我们应该考虑将非必要或需要长时间加载的原生模块设置为懒加载。

2.  `requiresMainQueueSetup` 是什么意思？这实际上是前一个问题的后续。更具体地说，需要主队列设置的原生模块是指那些需要提前初始化并可能阻塞启动引导的模块。解答这个问题后，我们还知道 `requiresMainQueueSetup` 实际上有两种类型：显式和隐式。

3.  原生模块是在哪个时间点实例化的？我们知道，只有那些需要主队列设置的原生模块会提前实例化；其余的则保持类元数据形式，仅在需要时按需实例化。解答这个问题对多桥接设置可能很有帮助。这种设置常见于那些将 React Native 用于部分功能特性的应用中。在这里，懒加载可用于优化内存占用，因为它让每个桥接只加载所需的原生模块。

4.  懒加载到底是什么？我们还没有完全解答这个问题。我们知道，不需要主队列设置的原生模块会被懒加载。你可能已经注意到，`RCTBridge` 提供了一个 `registerAdditionalModuleClasses` 方法来启用懒加载。由于多桥接并非大多数读者会遇到的常见场景，我们把这个留给你自行探索。

5.  原生方法调用到底是什么？我们知道原生方法调用的本质是两个注入到全局对象中的 C++ 函数：`nativeFlushQueueImmediate` 和 `nativeCallSyncHook`。解答这个问题后，我们就知道当桥接出现性能瓶颈时应该关注哪里。

有时，理解底层逻辑对于修复棘手 Bug 或深度优化性能至关重要。此外，我发现洞悉内部机制对日常开发活动也大有裨益，例如决策制定、在 Stack Overflow 上筛选答案、在 GitHub 上筛选 Issue，以及评审拉取请求时的讨论。这就像建造摩天大楼前先了解土壤特性，或者制造飞机前先理解空气动力学。归根结底，扎实的理解才能带来扎实的产品——一个 **05 型应用**。

抛开所有实用目的不谈，由内而外的理解本身就充满乐趣。接下来，让我们通过理解动画机制来继续这段旅程。这将是另一个强度很高但也同样有趣的章节。

## 6.6 动画原理剖析

在本节中，我们将剖析*原生事件*、*动画值*和*值插值/计算*的底层机制，这三个要素是原生驱动实现高性能动画的三大核心组件。

其性能秘密在于完全摆脱了`JavaScript`线程干预的原生层间直接通信。事件源（用户手势）与接收者（`组件`）之间的关系构成了一个通过*动画节点*（稍后将详细讨论）连接的有向图。当该图在`JavaScript`层定义后，会被整体推送至`React Native`运行时的动画子系统进行记录。此后，所有动画都可在原生层纯粹执行。

在深入探讨之前，我们先通过图 6-7 鸟瞰全局。从技术角度看，前述所有动画实体均由数据结构*动画节点*表示。在 3.4.2 节中，我们曾使用*值计算*（第 3.3.2.3 节）技术从*原生事件*推导出动画中的`组件属性`。该技术创建的实际就是一个*动画节点图（ANG）*。这些*动画节点*（1）在*ANG*内相互连接，（2）同时关联到事件源（本例中的`ScrollView`）和事件接收者（`SpinningEnvelope` `组件`）。我们将在第 6.6.1.1 节重新审视这种关系，因此即使你无法回忆起案例中的实现细节也无需担心。最后，上述所有关系都在`JavaScript`层声明并传递至原生层。*ANG*是*原生层*无需`JavaScript`线程参与即可执行动画的关键信息。具体而言，动画可通过以下方式执行：（1）通过*ANG*将*原生事件*从源中继至接收者，（2）沿途推导出*值计算/插值*的结果。

![](img/510729_1_En_6_Fig7_HTML.png)

图 6-7
原生驱动器的内部架构

让我们从入口点`createAnimatedComponent()`（清单 6-34）开始追踪。这是所有动画元素的声明之处，即建立*ANG*（第 6.6.1 节）、绑定事件接收者（第 6.6.2 节）和关联事件源（第 6.6.3 节）。

注意

为了清晰起见，我们刻意移除了`JavaScript`驱动的动画代码。为简化说明，我们也移除了节点分离逻辑。

1.  `createAnimatedComponent`是所有动画相关逻辑的入口点，是一个标准的**高阶组件（HOC）**。它将传入的`组件`包装在`AnimatedComponent`中，该组件在其*生命周期方法*中设置与动画相关的元数据（事件、属性、值）。此处有两点值得注意：（a）不支持函数式组件，（b）它使用了我们在第 4.5.3.4 节介绍的*ref 转发*技术。

2.  将 ref（第 4.3.2.1 节）设置为`this._component`。

3.  以`_propsAnimated`为起点建立*ANG*。我们很快会了解到`_propsAnimated: AnimatedProps`也是*动画节点*的一种类型。此步骤将在第 6.6.1 节详细讨论。

4.  将`_propsAnimated`绑定到当前`组件`，从而将*ANG*连接到事件接收者。此步骤将在第 6.6.2 节讨论。

5.  将*原生事件*关联到当前`组件`，从而将*ANG*连接到事件源。请注意，原生`React Native`仅支持`ScrollView`，但这足以应对大多数涉及手势的场景。此步骤将在第 6.6.3 节讨论。

```javascript
function createAnimatedComponent(
  Component: React.AbstractComponent,
): AnimatedComponentType {
  invariant(
    typeof Component !== 'function' || // ----------------> 1a)
      (Component.prototype && Component.prototype.isReactComponent),
    '`createAnimatedComponent` does not support stateless functional components; ' +
      'use a class component instead.',
  );

  class AnimatedComponent extends React.Component {//> 1)
    _component: any;
    ...
    _propsAnimated: AnimatedProps;
    ...

    _attachNativeEvents() {
      // Make sure to get the scrollable node for components that implement
      // `ScrollResponder.Mixin`.
      const scrollableNode = this._component?.getScrollableNode
        ? this._component.getScrollableNode()
        : this._component;
      for (const key in this.props) {
        const prop = this.props[key];
        if (prop instanceof AnimatedEvent && prop.__isNative) {
          prop.__attach(scrollableNode, key); // ----------> 5)
          ...
        }
      }
    }
    ...

    _attachProps(nextProps) { // --------------------------> 3)
      const oldPropsAnimated = this._propsAnimated;
      this._propsAnimated = new AnimatedProps(
        nextProps,
        this._animatedPropsCallback,
      );
      ...
    }
  }
}
```

列表 6-33
来自 C++ 的方法调用

```objectivec
@try {

    id result =

        [method invokeWithBridge:bridge

                      module:moduleData.instance arguments:objcParams]; // -> 2)

    return convertIdToFollyDynamic(result);

} @catch (NSException *exception) {

    // 传递 JS 异常

    if ([exception.name hasPrefix:RCTFatalExceptionName]) {

        @throw exception;

    }

    ...

}

return folly::none;

}
```

### 6.6.1 建立动画节点图

让我们回顾一下在第 3.4.2 节中实现的下拉刷新动画。提醒一下，我们使用*值计算*来定义动画行为。清单 6-35 展示了原始代码。

```
...
```

清单 6-35

下拉刷新的值计算

从数据结构角度看，所有单独的*动画值*、*值计算*（例如`Animated.multiply()`）以及*值插值*都是*动画节点*的不同形式。调用动画相关函数本质上是实例化*动画节点*的对应子类。这些函数的级联调用将这些*动画节点*整合在一起，形成了前述的*ANG*。此类*值计算*的结果由树的根节点表示，并最终附加到**组件**的**属性**上，这一过程将在第 6.6.3 节中分析。

*ANG*的副本也保存在原生层中。这主要通过`RCTNativeAnimatedModule`中的两个方法`createAnimatedNode:`和`connectAnimatedNode:`实现。当*ANG*建立时，这两个方法作为副作用被调用，我们将在本节稍后部分进行分析。

从编程角度看，*ANG*通过两个关键的*动画节点*方法建立：`__attach()`和`__makeNative()`。`__attach()`用于在***JavaScript***层建立*ANG*，而`__makeNative()`则用于建立原生层的对应表示。

**注意**

由于关键方法存在于`AnimatedNode`继承层次结构中的不同类中，以下逻辑可能较难理解。而且这些方法用于建立具有另一种层次结构的*ANG*。

#### 6.6.1.1 `JavaScript` 传递

`JavaScript` 传递从 `createAnimatedComponent` 的第三步开始，在此处实例化一个 `AnimatedProps`，并且所有*动画节点*都会被附加。让我们从这一点出发，查看 `createAnimatedComponent` 中 `_attachProps` 的实现。基本上，该方法会实例化一个 `AnimatedProps` 并调用它的 `__attach()` 方法（清单 6-36）。

1.  延续自 `createAnimatedComponent` 中的第三步。
2.  调用 `AnimatedProps` 的 `__attach()` 并继续执行。
3.  调用所有被动画化的 `_props` 的 `__addChild()`。

```
...

_attachProps(nextProps) {

...

this._propsAnimated = new AnimatedProps( // -------------> 1)

nextProps,

this._animatedPropsCallback,

);

...

}

...

class AnimatedProps extends AnimatedNode {

_props: Object;

...

constructor(props: Object, callback: () => void) {

super();

...

this.__attach(); // -----------------------------------> 2)

}

__attach(): void {

for (const key in this._props) {

const value = this._props[key];

if (value instanceof AnimatedNode) {

value.__addChild(this); // ------------------------> 3)

}

}

}

...

}
```

清单 6-36

`__attachProps`

这里，`__attach()` 和 `addChild()` 是相互递归调用的一对方法。具体来说，`__attach()` 会调用所有父节点的 `addChild()`，而后者又会调用各自父节点的 `__attach()`，并遍历整个 *ANG*。

上述递归逻辑位于 `AnimatedWithChildren` 中，除了起始节点之外的所有节点都继承自该类（清单 6-37）。

1.  `__addChild` 由子节点的 `__attach` 调用。
2.  调用当前节点的 `__attach` 以递归方式向下附加树层级中的所有节点。
3.  原生传递（第 6.6.1.2 节）。

```
class AnimatedWithChildren extends AnimatedNode {

_children: Array;

constructor() {

super();

this._children = [];

}

__makeNative() { // -------------------------------------> 3)

if (!this.__isNative) {

this.__isNative = true;

for (const child of this._children) {

child.__makeNative();

NativeAnimatedHelper.API.connectAnimatedNodes(

this.__getNativeTag(),

child.__getNativeTag(),

);

}

}

super.__makeNative();

}

__addChild(child: AnimatedNode): void { // --------------> 1)

if (this._children.length === 0) {

this.__attach(); // ---------------------------------> 2)

}

this._children.push(child); // ------------------------> 1)

if (this.__isNative) {

... // ----------------------------------------------------> 3)

}

}

...

}
```

清单 6-37

`AnimatedWithChildren`

接下来，我们探究*ANG*如何在第 3 步的`UNSAFE_componentWillMount`入口点建立。将*ANG*连接到接收者端的第 4 步和连接到发送者端的第 5 步将分别在第 6.6.2 节和第 6.6.3 节中详细分析。然后在第 6.6.4 节中，我们将看到事件如何端到端传输。

清单 6-34

`createAnimatedComponent`

```
_setComponentRef = setAndForwardRef({

getForwardedRef: () => this.props.forwardedRef,

setLocalRef: ref => {

this._prevComponent = this._component;

this._component = ref; // -------------------------> 2)

...

},

});

render() {

const props = this._propsAnimated.__getValue();

return (

);

}

UNSAFE_componentWillMount() { // ----------------------> 3)

this._attachProps(this.props);

}

componentDidMount() {

...

this._propsAnimated.setNativeView(this._component); // > 4)

this._attachNativeEvents(); // ------------------------> 5)

}

}

return React.forwardRef( // --------------------------> 1b)

function AnimatedComponentWrapper(props, ref

) {

return (

);

});

}

module.exports = createAnimatedComponent;
```

图 6-8 显示了生成的动画节点图。

![](img/510729_1_En_6_Fig8_HTML.png)

图 6-8 动画节点图（ANG）

#### 6.6.1.2 原生传递

与组件类似，`动画节点`在原生层都有相同类型的对应表示。原生层的对应对象通过 `__makeNative` 创建，该方法会调用 `RCTNativeAnimatedModule` 中的两个原生方法：`createAnimatedNode()` 和 `connectAnimatedNode()`。

让我们从重新审视 `__makeNative()` 开始（清单 6-38）。

> **注意**
> 我们尚未看到原生传递的入口点，这将在第 6.6.3 节中介绍。

1.  将 `__isNative` 设置为 `true`，以标记此节点为原生节点，供后续逻辑使用。
2.  递归地将所有子节点设为原生节点。请注意，在各自的动画节点类中，也会调用父节点的 `makeNative()` 以遍历整个图。
3.  调用 `__getNativeTag()` 为当前`动画节点`生成标签，并调用关键原生方法之一 `createAnimatedNode()` 来注册当前节点。
4.  调用另一个关键原生方法 `connectAnimatedNode()`，用于在当前节点与其子节点之间建立连接。

```
__makeNative() {

if (!this.__isNative) {

this.__isNative = true; // ----------------------------> 1)

for (const child of this._children) {

child.__makeNative(); // ----------------------------> 2)

NativeAnimatedHelper.API.connectAnimatedNodes( // ---> 4)

this.__getNativeTag(), // -------------------------> 3)

child.__getNativeTag(),

);

}

}

super.__makeNative();

}
```

清单 6-38 `__makeNative`

接下来，我们查看 `__getNativeTag()`。此方法位于所有节点的超类 `AnimatedNode` 中（清单 6-39）。

1.  从 `__makeNative()` 的第三步调用 `createAnimatedNode()`。

```
__getNativeTag(): number {

...

const nativeTag =

this.__nativeTag ?? NativeAnimatedHelper.generateNewNodeTag();

if (this.__nativeTag == null) {

this.__nativeTag = nativeTag;

NativeAnimatedHelper.API.createAnimatedNode( // -------> 1)

nativeTag,

this.__getNativeConfig(),

);

this.__shouldUpdateListenersForNewNativeTag = true;

}

return nativeTag;

}
```

清单 6-39 `__getNativeTag`

最后，我们来看 `RCTNativeAnimatedModule` 中的两个关键原生方法。实际上，这两个方法是它们在 `RCTNativeAnimatedNodesManager` 中对应方法的简单封装。

在原生层，使用 `createAnimatedNode:config:` 创建 `AnimatedNode`（清单 6-40）。

```
RCT_EXPORT_METHOD(createAnimatedNode:(double)tag

config:(NSDictionary *)config)

{

[self addOperationBlock:^(RCTNativeAnimatedNodesManager *nodesManager) {

[nodesManager createAnimatedNode:[NSNumber numberWithDouble:tag] config:config];

}];

}
```

清单 6-40 `createAnimatedNode:config:`

繁重的工作由 `RCTNativeAnimatedNodesManager` 完成，它封装了所有`动画节点`的记录和操作（清单 6-41）。

1.  采用工厂模式，根据从 `JavaScript` 层传入的配置字符串创建对应的`动画节点`类。注意，原生类与 `JavaScript` 类之间的关系是 1:1 的。
2.  将创建的`动画节点`实例存储在一个映射表中。
3.  为新创建的节点设置“需要更新”标志。此标志将在第 6.6.4 节中使用。

```objc
- (void)createAnimatedNode:(nonnull NSNumber *)tag

config:(NSDictionary *)config

{

static NSDictionary *map;

static dispatch_once_t mapToken;

dispatch_once(&mapToken, ^{

map = @{@"style" : [RCTStyleAnimatedNode class],

@"value" : [RCTValueAnimatedNode class],

@"props" : [RCTPropsAnimatedNode class],

@"interpolation" : [RCTInterpolationAnimatedNode class],

@"addition" : [RCTAdditionAnimatedNode class],

@"diffclamp": [RCTDiffClampAnimatedNode class],

@"division" : [RCTDivisionAnimatedNode class],

@"multiplication" : [RCTMultiplicationAnimatedNode class],

@"modulus" : [RCTModuloAnimatedNode class],

@"subtraction" : [RCTSubtractionAnimatedNode class],

@"transform" : [RCTTransformAnimatedNode class],

@"tracking" : [RCTTrackingAnimatedNode class]};

});

NSString *nodeType = [RCTConvert NSString:config[@"type"]];

Class nodeClass = map[nodeType];

if (!nodeClass) {

RCTLogError(@"Animated node type %@ not supported natively", nodeType);

return;

}

RCTAnimatedNode *node = [[nodeClass alloc] initWithTag:tag config:config];

node.manager = self;

_animationNodes[tag] = node;

[node setNeedsUpdate];

}
```

清单 6-41 `createAnimatedNode:config:`（内部调用）

它们之间的关系已通过 `connectAnimatedNode:childTag`（清单 6-42）记录到原生层。

```objc
RCT_EXPORT_METHOD(connectAnimatedNodes:(double)parentTag

childTag:(double)childTag)

{

[self addOperationBlock:^(RCTNativeAnimatedNodesManager *nodesManager) {

[nodesManager connectAnimatedNodes:[NSNumber numberWithDouble:parentTag] childTag:[NSNumber numberWithDouble:childTag]];

}];

}
```

## 6.6.2 绑定事件接收器

清单 6-42 `connectAnimatedNode:childTag:`

再次强调，实际工作由`RCTNativeAnimatedNodesManager`执行，它在原生层建立了与`JavaScript`层相同的`ANG`（动画节点图）（清单 6-43）。

1. 建立与`JavaScript`层相同的父子节点关系。
2. 为子节点设置“需要更新”标志。该标志将在 6.6.4 节中使用。

```objc
- (void)connectAnimatedNodes:(nonnull NSNumber *)parentTag
                    childTag:(nonnull NSNumber *)childTag
{
  RCTAssertParam(parentTag);
  RCTAssertParam(childTag);

  RCTAnimatedNode *parentNode = _animationNodes[parentTag];
  RCTAnimatedNode *childNode = _animationNodes[childTag];

  RCTAssertParam(parentNode);
  RCTAssertParam(childNode);

  [parentNode addChild:childNode];
  [childNode setNeedsUpdate];
}
```

清单 6-43 `connectAnimatedNode:childTag:`（内部调用）

我们知道，图的起点依附于动画中的**组件**，即`AnimatedProps`（清单 6-44）。

1. `_animatedView`由`createAnimatedComponent`的第二步设置。
2. 这是`__makeNative()`中的关键代码行。虽然我们尚未遇到该方法的入口点，但已知它会在`ANG`的所有节点上递归调用。
3. 调用原生方法`connectAnimatedNodeToView()`来建立连接。

```javascript
class AnimatedProps extends AnimatedNode {
  ...
  __makeNative(): void {
    if (!this.__isNative) {
      this.__isNative = true;
      for (const key in this._props) {
        const value = this._props[key];
        if (value instanceof AnimatedNode) {
          value.__makeNative();
        }
      }
      if (this._animatedView) {
        this.__connectAnimatedView();
      }
    }
  }

  setNativeView(animatedView: any): void {
    if (this._animatedView === animatedView) {
      return;
    }
    this._animatedView = animatedView;
    if (this.__isNative) {
      this.__connectAnimatedView();
    }
  }

  __connectAnimatedView(): void {
    invariant(this.__isNative, 'Expected node to be marked as "native"');
    const nativeViewTag: ?number = ReactNative.findNodeHandle(
      this._animatedView,
    );
    ...
    NativeAnimatedHelper.API.connectAnimatedNodeToView(
      this.__getNativeTag(),
      nativeViewTag,
    );
  }
  ...
}
```

清单 6-44 `AnimatedProps`

接下来，我们查看原生层实现。同样，这里的**原生模块**`RCTNativeAnimatedModule`仅提供了对`RCTNativeAnimatedNodesManager`的一个轻量封装（清单 6-45）。

```objc
RCT_EXPORT_METHOD(connectAnimatedNodeToView:(double)nodeTag
                                    viewTag:(double)viewTag)
{
  NSString *viewName = [self.bridge.uiManager viewNameForReactTag:[NSNumber numberWithDouble:viewTag]];
  [self addOperationBlock:^(RCTNativeAnimatedNodesManager *nodesManager) {
    [nodesManager connectAnimatedNodeToView:[NSNumber numberWithDouble:nodeTag]
                                    viewTag:[NSNumber numberWithDouble:viewTag]
                                    viewName:viewName];
  }];
}
```

清单 6-45 `connectAnimatedNodeToView:viewTag:`

最后，我们查看`connectAnimatedNodeToView:viewTag:viewName:`的实际原生实现（清单 6-46）。

1. 将动画中的原生视图注册到`RCTPropsAnimatedNode`。
2. 为`RCTPropsAnimatedNode`设置“需要更新”标志。该标志将在 6.6.4 节中使用。

```objc
- (void)connectAnimatedNodeToView:(nonnull NSNumber *)nodeTag
                          viewTag:(nonnull NSNumber *)viewTag
                         viewName:(nonnull NSString *)viewName
{
  RCTAnimatedNode *node = _animationNodes[nodeTag];
  if ([node isKindOfClass:[RCTPropsAnimatedNode class]]) {
    [(RCTPropsAnimatedNode *)node connectToView:viewTag viewName:viewName bridge:_bridge];
  }
  [node setNeedsUpdate];
}
```

清单 6-46 `connectAnimatedNodeToView:viewTag:viewName:`（内部调用）

## 6.6.3 绑定事件源

照例，我们先回顾一下事件源绑定到`ScrollView`的实现层（代码清单 6-47）。

1. 与*动画节点*类似，`Animated.event()`基本上实例化了一个`AnimatedEvent`，我们很快会对其进行研究。
2. 通过指定`nativeEvent`和`useNativeDriver: true`，我们指示事件应发送到原生层。`JavaScript`层也会收到相同的事件，因此如果需要，我们还可以为其绑定额外的回调。该回调仍会受到`JavaScript`层性能开销的影响。

```
...
 1)
nativeEvent: { contentOffset: { y: this.pullDownPos } }
}], { useNativeDriver: true }) // ---------------------> 2)
}
onScrollBeginDrag={this.beginDrag}
onScrollEndDrag={this.endDrag}
ref={this.getScrollViewRef}
onMomentumScrollEnd={this.onReset}
/>
...
代码清单 6-47
基于 FlatList 重新审视 Moment
```

接下来，我们研究`createAnimatedComponent`中的相应逻辑。更具体地说，我们关注`nativeEvent`对象如何与`onScroll`属性组合，被转换为原生层可理解的元数据。此外，在此过程中，我们还会遇到`ANG`原生传递的入口点（6.6.1.2 节）。从`_attachNativeEvents`中的步骤 5 继续（代码清单 6-48）。

1. 如果遇到`AnimatedEvent`，则调用`__attach()`。`__attach()`是`attachNativeEvent()`方法的包装器。我们直接来看这两个方法（代码清单 6-49）。

### 原生事件绑定与传递

```
_attachNativeEvents() {
...
const scrollableNode = this._component?.getScrollableNode
? this._component.getScrollableNode()
: this._component;
for (const key in this.props) {
const prop = this.props[key];
if (prop instanceof AnimatedEvent && prop.__isNative) {
prop.__attach(scrollableNode, key); // ----------------> 1)
this._eventDetachers.push(() =>
prop.__detach(scrollableNode, key)
);
}
}
}
```
代码清单 6-48 `_attachNativeEvents`

1.  这里，我们需要关注传递的参数。`viewRef`是`ScrollView`的`react ref`；`eventName`是属性名称，即`onScroll`；`this._argMapping`是传递给`Animated.event()`的第一个参数，即`[{nativeEvent: {contentOffset:{ y: this.pullDownPos }}}]`。
2.  定义`traverse()`，使其能够提取路径并将其与动画值关联。此处提取的键路径为`'contentOffSet'`。
3.  调用绑定到事件的动画值的第一个`__makeNative()`。这会导致在整个*ANG*（6.6.1.2 节）中级联调用相同的方法。
4.  调用`traverse()`。![图示](img/510729_1_En_6_Figai_HTML.gif) 需要注意的一点是，`nativeEvent`应该是数组中的第一个元素。
5.  将事件路径到动画值的映射传递给原生层。

```
__attach(viewRef: any, eventName: string) {
...
this._attachedEvent = attachNativeEvent( // -------------> 1)
viewRef,
eventName,
this._argMapping,
);
}
...
function attachNativeEvent( // ----------------------------> 1)
viewRef: any,
eventName: string,
argMapping: $ReadOnlyArray,
): {detach: () => void} {
...
const traverse = (value, path) => { // ------------------> 2)
if (value instanceof AnimatedValue) {
value.__makeNative(); // ----------------------------> 3)
eventMappings.push({
nativeEventPath: path,
animatedValueTag: value.__getNativeTag(),
});
} else if (typeof value === 'object') {
for (const key in value) {
traverse(value[key], path.concat(key));
}
}
};
...
traverse(argMapping[0].nativeEvent, []); // -------------> 4)
const viewTag = ReactNative.findNodeHandle(viewRef);
if (viewTag != null) {
eventMappings.forEach(mapping => { // -----------------> 5)
NativeAnimatedHelper.API.addAnimatedEventToView(
viewTag,
eventName,
mapping,
);
});
}
return {
...
};
}
```
代码清单 6-49 `_attach`

对于事件绑定，我们来看原生层的实现。在这里，我们可以找到相同的模式：原生模块`RCTNativeAnimatedModule`作为一个薄层，将工作卸载给`RCTNativeAnimatedNodesManager`（代码清单 6-50）。
1.  重新组织从JavaScript层传入的参数。
2.  将其传递给`RCTNativeAnimatedNodesManager`（代码清单 6-51）。

```
RCT_EXPORT_METHOD(addAnimatedEventToView:(double)viewTag
eventName:(nonnull NSString *)eventName
eventMapping:(JS::NativeAnimatedModule::EventMapping &)eventMapping)
{
NSMutableDictionary *eventMappingDict = [NSMutableDictionary new];
eventMappingDict[@"nativeEventPath"] = RCTConvertVecToArray(eventMapping.nativeEventPath()); // ---------------------> 1)
if (eventMapping.animatedValueTag()) {
eventMappingDict[@"animatedValueTag"] = // ------------> 1)
@(*eventMapping.animatedValueTag());
}
[self addOperationBlock:^(RCTNativeAnimatedNodesManager *nodesManager) {
[nodesManager addAnimatedEventToView:[NSNumber numberWithDouble:viewTag] eventName:eventName eventMapping:eventMappingDict]; // --------------------> 2)
}];
}
```
代码清单 6-50 `addAnimatedEventToView:eventName`

1.  使用传入的`eventPath`创建`RCTEventAnimation`。我们将在研究事件传递过程时回到这个类。目前，我们只需要知道这个类记录了`eventPath`和关联的动画值（节点）。
2.  记录事件键，该键本质上是`eventPath`与react标签的拼接。

```
- (void)addAnimatedEventToView:(nonnull NSNumber *)viewTag
eventName:(nonnull NSString *)eventName
eventMapping:(NSDictionary *)eventMapping
{
NSNumber *nodeTag = [RCTConvert NSNumber:eventMapping[@"animatedValueTag"]];
RCTAnimatedNode *node = _animationNodes[nodeTag];
... // 错误检查
NSArray *eventPath =
[RCTConvert NSStringArray:eventMapping[@"nativeEventPath"]];
RCTEventAnimation *driver =
[[RCTEventAnimation alloc] initWithEventPath:eventPath valueNode:(RCTValueAnimatedNode *)node]; // -----------> 1)
NSString *key = [NSString stringWithFormat:@"%@%@", viewTag, RCTNormalizeAnimatedEventName(eventName)];
if (_eventDrivers[key] != nil) {
[_eventDrivers[key] addObject:driver]; // -------------> 2)
} else {
NSMutableArray *drivers = [NSMutableArray new];
[drivers addObject:driver]; // ------------------------> 2)
_eventDrivers[key] = drivers;
}
}
```
代码清单 6-51 `addAnimatedEventToView:eventName:eventMapping`（内部调用）

### 6.6.4 原生事件传递

现在是将所有环节串联起来的时候了。我们知道手势驱动的动画始于`RCTScrollView`上的手势；那就从这里开始（清单 6-52）。

1.  发送包含所有信息的事件。

2.  将节流阀设置为 17 毫秒。对于基于 JavaScript 的动画来说，这个节流值是合理的。对于原生驱动的动画，可以移除这个节流阀。

```objc
- (void)scrollViewDidScroll:(UIScrollView *)scrollView
{
    NSTimeInterval now = CACurrentMediaTime();
    [self updateClippedSubviews];
    if (_allowNextScrollNoMatterWhat ||
        (_scrollEventThrottle > 0 && _scrollEventThrottle < (now - _lastScrollDispatchTime))) {
        // ...
        RCT_SEND_SCROLL_EVENT(onScroll, nil); // ------------> 1)
        // ...
        _lastScrollDispatchTime = now;
        _allowNextScrollNoMatterWhat = NO;
    }
    RCT_FORWARD_SCROLL_EVENT(scrollViewDidScroll : scrollView);
}

#define RCT_SEND_SCROLL_EVENT(_eventName, _userData)     \
{                                                      \
    NSString *eventName = NSStringFromSelector(@selector(_eventName));             \
    [self sendScrollEventWithName:eventName scrollView:_scrollView userData:_userData];              \
}

// ...
- (void)sendScrollEventWithName:(NSString *)eventName
                     scrollView:(UIScrollView *)scrollView
                       userData:(NSDictionary *)userData
{
    if (![_lastEmittedEventName isEqualToString:eventName]) {
        _coalescingKey++;
        _lastEmittedEventName = [eventName copy];
    }
    RCTScrollEvent *scrollEvent = [[RCTScrollEvent alloc]
        initWithEventName:eventName
                reactTag:self.reactTag
    scrollViewContentOffset:scrollView.contentOffset
    scrollViewContentInset:scrollView.contentInset
    scrollViewContentSize:scrollView.contentSize
        scrollViewFrame:scrollView.frame
    scrollViewZoomScale:scrollView.zoomScale
                userData:userData
          coalescingKey:_coalescingKey];
    [_eventDispatcher sendEvent:scrollEvent]; // ------------> 1)
}
```

清单 6-52
`RCTScrollView` 的事件源

该事件最终被发送到 `RCTNativeAnimatedModule`，后者再次将其传递给 `RCTNativeAnimatedNodesManager` 来完成繁重的工作（清单 6-53）。通过注册事件传递所需的所有相关信息（第 6.6.2 和 6.6.3 节），`RCTNativeAnimatedNodesManager` 能够通过 *ANG* 将事件分发给目标动画节点。

1.  查找与该事件相关的动画驱动并遍历它们。这些信息在第 6.6.3 节中填充。

2.  `updateWithEvent` 深度优先搜索 *ANG* 以识别所有事件接收者（第 6.6.4.1 节）。

3.  `updateAnimations` 广度优先搜索 *ANG* 以更新所有关联的动画节点，并最终更新事件接收者，即一个组件（第 6.6.4.2 节）。

```objc
// # RCTNativeAnimatedModule
- (void)eventDispatcherWillDispatchEvent:(id)event
{
    // ...
    RCTExecuteOnMainQueue(^{
        [self->_nodesManager handleAnimatedEvent:event];
    });
}

// # RCTNativeAnimatedNodesManager
- (void)handleAnimatedEvent:(id)event
{
    if (_eventDrivers.count == 0) {
        return;
    }
    NSString *key = [NSString stringWithFormat:@"%@%@",
                     event.viewTag, RCTNormalizeAnimatedEventName(event.eventName)];
    NSMutableArray *driversForKey =
        _eventDrivers[key]; // > 1)
    if (driversForKey) {
        for (RCTEventAnimation *driver in driversForKey) { // ---> 1)
            [self stopAnimationsForNode:driver.valueNode];
            [driver updateWithEvent:event]; // ------------------> 2)
        }
        [self updateAnimations]; // ---------------------------> 3)
    }
}
```

清单 6-53
事件分发器

接下来，我们将通过更详细地研究步骤 2 和 3，来了解组件在此过程中是如何被更新的，这部分内容在接下来的两个小节中阐述。

### 6.6.4.1 识别接收者

深度优先搜索是通过遍历动画节点的子节点来执行的。如前所述，此搜索用于识别所有接收者（清单 6-54 和 6-55）。

1.  使用第 6.6.3 节中填充的 `_eventPath` 从事件中提取值。

2.  用提取的值更新动画节点。

3.  `setNeedsUpdate` 级联调用动画节点所有子节点的相同方法。请参阅下一个代码片段中的逻辑。

```objc
- (void)updateWithEvent:(id)event
{
    NSArray *args = event.arguments;
    id currentValue = args[2];
    for (NSString *key in _eventPath) { // ------------------> 1)
        currentValue = [currentValue valueForKey:key];
    }
    _valueNode.value = ((NSNumber *)currentValue).doubleValue;//>2)
    [_valueNode setNeedsUpdate]; // -------------------------> 3)
}
```

清单 6-54
深度优先搜索以标记接收者 (`updateWithEvent`)

![](img/510729_1_En_6_Fig9_HTML.png)

图 6-9

动画节点图 (ANG) 内的更新传递

1.  将自身标记为“需要更新”。

2.  级联将所有子节点标记为“需要更新”。以我们在第 6.6.1.1 节中使用的 *ANG* 示例为例；数据结构的最终状态如图 6-9 所示。

```objc
- (void)setNeedsUpdate
{
    _needsUpdate = YES; // ----------------------------------> 1)
    for (RCTAnimatedNode *child in _childNodes.objectEnumerator) {
        [child setNeedsUpdate]; // ----------------------------> 2)
    }
}
```

清单 6-55
深度优先搜索以标记接收者 (`setNeedsUpdate`)

### 6.6.4.2 更新

我们继续从 `handleAnimatedEvent`（列表 6-56）中的第三步开始。

1.  遍历已注册的*动画节点*，并对所有节点执行 `updateNodeIfNecessary()` 方法。

## 动画节点更新机制

2.  对`动画节点图(ANG)`的更新采用广度优先搜索（BFS）方式进行。这里，所有父节点都需要在当前节点更新之前先完成更新。BFS 的停止条件是 `needsUpdate` 为 `false`，这样已更新节点的值就可以直接使用。

3.  执行对`动画节点`的实际更新。

```
// # RCTNativeAnimatedNodesManager
- (void)updateAnimations
{
    [_animationNodes enumerateKeysAndObjectsUsingBlock:^(NSNumber *key, RCTAnimatedNode *node, BOOL *stop) {
        if (node.needsUpdate) {
            [node updateNodeIfNecessary]; // --------------------> 1)
        }
    }];
}
// # RCTAnimatedNode
- (void)updateNodeIfNecessary
{
    if (_needsUpdate) {
        for (RCTAnimatedNode *parent in _parentNodes.objectEnumerator) {
            [parent updateNodeIfNecessary]; // ------------------> 2)
        }
        [self performUpdate]; // ------------------------------> 3)
    }
}
```
列表 6-56
用于更新的广度优先搜索 (`updateAnimations`)

我们继续从第三步（列表 6-57）看看 `RCTAdditionAnimatedNode` 的 `performUpdate` 方法。

1.  在当前节点计算之前，通过 `RCTPropsAnimatedNode` 对相关节点执行搜索（列表 6-58）。

```
// # RCTAdditionAnimatedNode
- (void)performUpdate
{
    [super performUpdate]; // —------------------------------> 1)
    NSArray *inputNodes = self.config[@"input"];
    if (inputNodes.count > 1) {
        RCTValueAnimatedNode *parent1 = (RCTValueAnimatedNode *)
            [self.parentNodes objectForKey:inputNodes[0]];
        RCTValueAnimatedNode *parent2 = (RCTValueAnimatedNode *)
            [self.parentNodes objectForKey:inputNodes[1]];
        if ([parent1 isKindOfClass:[RCTValueAnimatedNode class]] &&
            [parent2 isKindOfClass:[RCTValueAnimatedNode class]]) {
            self.value = parent1.value + parent2.value;
        }
    }
}
```
列表 6-57
用于更新的广度优先搜索 (`performUpdate`)

1.  用发生变化的属性填充 `_propsDictionary`。

2.  使用 `_propsDictionary` 更新视图。`updateView` 的实现请参见列表 6-59。

```
- (void)performUpdate
{
    [super performUpdate];
    if (!_connectedViewTag) {
        return;
    }
    for (NSNumber *parentTag in self.parentNodes.keyEnumerator) {
        RCTAnimatedNode *parentNode =
            [self.parentNodes objectForKey:parentTag];
        if (
            [parentNode isKindOfClass:[RCTStyleAnimatedNode class]]
        ) {
            [self->_propsDictionary addEntriesFromDictionary:
             [(RCTStyleAnimatedNode *)parentNode propsDictionary]];// 1)
        } else if (
            [parentNode isKindOfClass:[RCTValueAnimatedNode class]]
        ) {
            NSString *property =
                [self propertyNameForParentTag:parentTag];
            id animatedObject =
                [(RCTValueAnimatedNode *)parentNode animatedObject];
            if (animatedObject) {
                self->_propsDictionary[property] = animatedObject;// > 1)
            } else {
                CGFloat value =
                    [(RCTValueAnimatedNode *)parentNode value];
                self->_propsDictionary[property] = @(value); // ---> 1)
            }
        }
    }
    if (_propsDictionary.count) {
        [self updateView]; // ---------------------------------> 2)
    }
}
```
列表 6-58
用于更新的广度优先搜索 (`RCTPropsAnimatedNode::performUpdate`)

```
- (void)updateView
{
    if (_managedByFabric) {
        ...
    } else {
        [_bridge.uiManager
            synchronouslyUpdateViewOnUIThread:_connectedViewTag
            viewName:_connectedViewName
            props:_propsDictionary];
    }
}
```
列表 6-59
`updateView`

## 6.7 适配所有屏幕，布局设计

根据作者的经验，手机宽度的差异很少引起问题，但高度则不同。不可滚动的垂直布局很容易搞乱用户界面，尤其是在小屏幕上。以下是一些从实战经验中总结出的、适用于任何屏幕的垂直布局设计提示：

1.  不要对高度使用绝对值。

2.  让所有组件都可布局，也就是说，组件的布局应该能够从其 `flex` 属性推导出来，且不能有意外。为此，所有自定义组件在设计上都应与原生组件的行为一致——它们既能维持自身的继承布局，也能遵守从上层传递下来的 `flex` 属性。在实际操作中，`style` 属性上的展开运算符是你的好帮手。

3.  不要过度抽象。尽量让组件层级扁平化，并将一个屏幕上的所有组件放在同一处。这样，它们可以在同一地方被编程、推理和调试。结合第二条提示，你会发现编写布局非常轻松。此外，动画代码也能从这种实践中受益。

4.  通过结合使用固有尺寸和 `flexGrow` 来充分利用可用空间。更具体地说，(a) 让具有固定固有尺寸的组件占据它们所需的空间（不可协商空间），(b) 利用 `flexGrow` 在这些组件之间分配剩余空间。在某些情况下，某些组件（如文字大小）的尺寸也是可协商的。如有这种情况，请与你的设计师讨论。

5.  将基于屏幕高度的原始计算作为最后手段。这种方式在扩展性（如添加新组件）和维护性方面表现不佳。

## 6.8 告别时刻

我们已经完成了 `React Native` 的学习之旅。从编程技术到内部机制，希望这段旅程对你而言也同样激动人心且收获颇丰。尽管如此，本书探讨的主题远不足以覆盖 `React Native` 庞大而完整的生态系统，该生态建立在一系列同样重要、精妙且复杂的 `JavaScript` 项目之上。它们分别是：让 flexbox 在移动开发中成为可能的 `Yoga`；实现 `JavaScript` 热重载与调试的 `Metro`；为大多数 `React Native` 项目奠定基础的 NodeJS 和 Webpack；支持 `JSX` 的 `Babel`；提供 `JavaScript` 运行时的 `JavaScriptCore` 和 `Hermes`；让 `JavaScript` 成为更安全语言的 `TypeScript`；用于编写 `JavaScript` 单元测试的框架 `Jest`；以及最后但同样重要的 `React`，它定义了结合协调/渲染机制的现代化编程范式。

还有大量优秀的第三方库尚未探讨。例如用于图像渲染和缓存的 `react-native-fast-image`、`react-native-vector-icons` 和 `react-native-svg`；扩展 `React Native` 动画能力的 `react-native-reanimated`、`react-native-gesture`、`react-native-gesture-handler` 和 `react-native-lottie`；提供声明式页面路由的 `react-navigation`；支持多媒体的 `react-native-video`；以及提升 `React Native` 长列表性能的 `recyclerlistview`，仅举几例。

`React Native` 及其生态系统一直在不断迭代。`Turbo modules` 和 `Fabric` 即将问世；卓越的前端实践（跨所有平台共享代码，包括桌面端和 Web）仍是大公司的壁垒；而优秀的开发者与团队正持续创建令人赞叹的新项目，几乎覆盖了每一个细微的需求与痛点。希望当你阅读本书时，这些新的架构优化和方法论已可供社区使用。

从第一方到第三方项目，从编码指南到高效方法论，无论我多么渴望，都无法覆盖这个不断前进的完整生态系统。前述所有未探索的领域，或许可以成为你未来的副线任务。你也可以根据项目目标选择下一个冒险方向，以发挥最大影响力。

值得注意的是，本书中的原则均源于我个人视角，也欢迎质疑。我曾参与过各种规模的项目，从仅有数千用户的初创应用，到服务数亿用户的成熟互联网系统。我相信，每个团队在特定情境下都存在一种“最佳实践”，而定义这种实践正是开发团队的任务。因此，在决策时，请将本书的指南视为权衡的砝码，而非刻板的规则。请牢记，这些仅是一个和你一样的技术开发者，基于多年从业经验所得出的观点。欢迎你根据自身情况，对某些观点进行修正、改进或质疑。如果你想与我探讨，也欢迎随时联系我（`holmeshe@hotmail.com`）。

我们已完成了 `Manyface` 的冒险之旅。在彻底探索之后，这片冒险之地如今已变成了一个拥有地图与指引的游乐场。一个不错的想法是：当你遇到技术难题、进行设计决策或试图理解平台/网络的特性时，将 `Manyface` 作为参考应用进行实验。在理解了应用领域与框架领域之后，你现在完全有能力做到这一点。

就此收尾吧。祝你编码愉快，凡人皆有一死 ( ͡° ͜ʖ ͡°)。