# 1. 开始以 React 的方式思考

![](img/510729_1_En_1_Fig1_HTML.png)

图 1-1 一种分形拓扑结构

`React` 体现了分形拓扑结构（图 1-1），其中整个系统及其每个部分都共享相同的几何形态。这种拓扑结构是一种普遍现象，从一片雪花到整个星系，跨越不同尺度都存在。从这个意义上说，每个 `React` `组件`都共享相同的编程形态。在作者看来，这种拓扑结构正是持续推动基于 `React` 的系统和生态以一种有机方式成长的关键因素。

对于经验丰富的 `React` 开发者来说，在样式化的 `组件`树与最终的可视化结果之间建立映射几乎是直觉性的。这种能力可以极大提升效率。帮助您成为这样的 `React Native` 开发者，正是本书的目标。让我们从 `React` 的基本构建块——`组件`开始。

> **注**：另一方面，“拖放式”UI 构建器提供了一种诱人的、类似绘画的开发体验，理想情况下是在固定大小的画布上。然而，在处理现实世界的复杂性时，程序化的 UI 方法已被证明是当之无愧的赢家。更具体地说，我们需要逻辑来控制各种尺寸的适配和用户交互，这正是现代应用所渴望的。我们可以在代码中自然地表达逻辑。但当同样的逻辑在 UI 构建器中呈现时，很快就会变得笨拙。我认为这源于工程与艺术之间的学科界限。

## 1.1 组件

`Component`是所有视图的基本构建块。从技术上讲，它们是代表各种 UI 元素的 XML 标签的基础。例如，`<Text/>`代表一个渲染文本的视图，`<Image/>`是渲染图形的视图，而`<View/>`代表一个普通的矩形区域。这些标签由各自封装了展示和业务逻辑的`Component`支持。

一个`Component`接收`props`（第 1.2.3 节）作为输入。例如，`<Text/>`接受`fontFamily`、`fontSize`、`fontWeight`、`color`等属性；`<View/>`接受`width`、`height`和`borderRadius`；而`<Image/>`接受指示图片位置的`source`属性。大多数表示性的`props`被归类为`style`，这是一种由`React`（第 1.2.3.1 节）保留的特殊类型的`props`。

当`Component`作为`flex container`（下文简称为`container`）工作时，它会接受某些处理其`children`（第 1.2.3.2 节）布局的`styles`。我们使用一种称为`flexbox`的技术来定义自适应布局。由于`flexbox`是表示性的，`flexbox`相关的属性也是`styles`。我们将在第 2.1 节介绍`flexbox`的基础知识以及一些实用技巧。正如我们将很快看到的，结构化的`component tree`与`flexbox`结合，产生了一种声明式的、现代化的语义，使得 UI 布局变得轻而易举。这种语义称为`JSX`（第 1.2.2 节）。

`React Native`核心团队和第三方的开发者已经创建了足够多的标准`Component`，以解决移动应用几乎所有的困难和需求。尽管如此，了解如何创建自定义`Component`来封装适合我们自己业务需求的 UI 和逻辑单元是至关重要的，而这些需求可能非常具体和专门化。

让我们开始思考一个拥有十亿用户的社交网络；我们称之为 *Manyface*。*Manyface* 的一个新颖功能允许用户通过发布带有照片的短文与朋友分享他们生活中发生的事情，我们将这种帖子称为 *Feed*。另一方面，用户也可以通过浏览一个列表来了解朋友的日常生活，该列表包含他们最近发布的、混合并排序后的 *Feeds*，我们决定将这个功能称为 *Moment*。对于 *Moment* 列表来说，将一个 *Feed* 封装为一个`Component`是很好的做法。清单 1-1 和 1-2 展示了一个 *Feed* `Component` 的样子以及它如何被 *Moment* 使用。

```
class Moment extends React.Component {
...
render() {
return (
...

...
);
}
...
};
Listing 1-2
How Feed component is used
```

```
class Feed extends React.Component {
...
render() {
return (
 // ----------------------------------------------> 1)
... // -------------------------------> 3)
 2)
source={{uri: 'https://xxx.xx'}} />

);
}
...
};
Listing 1-1
A sample component
```

注意

这里给出的示例是为了简单起见。在实践中，`map()`通常用于渲染一组相似的`Component`。这种技术将在第 2.2 节的案例研究中用到。

从顶层开始，每个`Component`都必须继承自`React.Component`，这是一个模板类，它指导`React`如何构造、渲染和释放自身。有了这些信息，`React`可以将该`Component`纳入`component tree`中并构建整个应用。

接下来，让我们通过关注`render()`方法来了解`Component`的一些基础知识：

1.  `<View>`是`React`中最基本的库`Component`，它简单地在用户界面中表示一个矩形。它定义了矩形的属性，如背景颜色、圆角和阴影。由于`<View>`不渲染任何特殊内容，一个普通的`<View>` `Component`通常用作容器来布局其子`Component`。如前所述，`React`中的布局引擎是`flexbox`（第 2.1 节）。现在，我们可以看到`flexbox`相关的属性是`flexDirection`和`justifyContent`。

2.  作为一个更高级的`Component`，`<Image>`渲染图形。这里，图形是从由`source`属性指定的`'https:// xxx.xx'`获取的。

3.  如前所述，`<Text>`渲染文本。

`Component`的`render()`返回的只不过是一个由其他`Component`组成的树。在前面的案例中，树的根节点是`<View>`。`render()`内部的那些`Component`被称为`subcomponent`。每个`subcomponent`递归地调用它们的`render()`并渲染它们的`subcomponent`以完成一个子树。让我们现在从一个更高的视角来看；整个应用是一个从名为`<App>`的`Component`开始的级联`Component`树，现在我们就能看到开头提到的分形拓扑的完整图景了。

现在让我们通过观察树的叶子来放大这棵树。那些叶子`Component`直接由原生 UI 实体支持。它们是`UIKit`中的具体`UIView`，以及`Android UI`中的一种`View`或`ViewGroup`。将`Component`转换为原生 UI 对象是`React`和`Native`之间的切分点；我们将在第 4 章中检查这个机制。

`Component`的一个重要属性是其生命周期（图 1-2）。预定义的生命周期方法有`constructor()`、`componentDidMount()`、`componentDidUpdate()`、`componentWillUnmount()`和`shouldComponentUpdate()`。它们由`React`运行时在`Component`生命周期的适当时刻调用，这为我们提供了执行额外工作的机会。例如，我们可能需要在`componentDidMount()`中从网络（第 5 章）获取数据，并在`componentWillUnmount()`中执行清理和释放。

![](img/510729_1_En_1_Fig2_HTML.png)

Figure 1-2

Life cycle methods

注意

`shouldComponentUpdate()`是一个主要用于性能优化的方法。我们将在第 6 章讨论它的用法。

### 1.1.1 关键要点

在本节中，我们通过观察`Component`的大致样貌介绍了一些`React`基础知识。我们注意到了`Component`的一些关键概念，例如 (a) `props`、(b) `component tree` 和 (c) `subcomponent`，这些将在后续的学习中反复使用。我们还介绍了名为`flexbox`的独特布局系统和声明式语法`JSX`，但并未深入探讨。最重要的是，我们现在有了一个目标，即 *Manyface* 作为正在进行中的项目。我们将把它作为媒介，在整个本书中详细学习所有提到的概念和技术。

## 1.2 “Hello World” 应用的剖析

# React Native 应用结构与开发环境

## 1.2.1 React Native 开发环境

我们已经粗略了解了`Component`的样子以及应用从高层视角是如何构建的。但在面对真实项目时，这种程度的理解帮助不大。为了完成 *Manyface*，我们需要更深入和更广泛的知识。建立此类知识的一个好方法是检查另一个真实应用的自主性。我们将要检查的是所有`React Native`项目自带的“Hello world”应用。它在保持最小化的同时，包含了可运行应用所需的几乎所有内容。现在，我们先忘掉 *Manyface*，绕道看看这个每个`React Native`项目都自带的“Hello world”应用。

React Native 开发环境是一个 NodeJS 项目，其中包含多个针对 iOS、Android 和桌面等原生平台的子项目。这些子项目代表了主项目的原生层面。React Native 支持大多数主流操作系统（例如 Windows、Linux 和 macOS）作为开发主机。然而，如果目标是 iOS 平台，我们就需要 macOS。

大多数情况下，我们应该只处理包含 JavaScript 业务逻辑和 UI 逻辑的主 NodeJS 项目。另一方面，原生项目是符合平台 IDE 结构的应用程序项目。原生项目还包含加载并执行主项目中 JavaScript 代码的 React Native 运行时。自定义的原生模块和原生组件（第 4 章）也包含在原生项目中。

React Native 采用 `npm` 来管理依赖。因此，npm 生态系统中的大部分优秀工具，如 TypeScript、Jest 和代码检查工具，都得到了原生支持。此外，这种配置使得 React Native 项目能够很好地与 Visual Studio Code 配合使用。

React Native 应用应该能够在各种平台上无缝运行，其依赖项也应如此。就像在主项目中一样，大多数依赖项都包含由 iOS CocoaPods 和 Android Gradle 管理的原生层面。更具体地说，`npm` 将所有必需的源代码和二进制文件加载到主机的本地存储中，而各个原生项目上的依赖管理器则将原生部分加载到原生 IDE 中，以便编译和链接到特定平台的可执行文件。

**注意**

也有一些纯 JavaScript 实现的 React Native 库。有时我们也可以使用为 Web 实现的库。这些项目没有原生层面。

在生产模式下，主项目会生成一个 JavaScript 包，该包作为纯资源文件嵌入到原生项目中。当应用被加载时，React Native 运行时会加载这个包文件来执行业务逻辑和 UI 逻辑。

在开发模式下，代码是从运行在开发主机上的 Metro 服务器加载的，并且每当本地代码发生更改时都会重新加载（即热重载）。![](img/510729_1_En_1_Figf_HTML.gif) 热重载是 React Native 配备的一项杀手级功能。它实现了近乎零的编译周转，不仅提高了开发效率，还开创了在移动开发中极为奢华的开发者体验。例如，我们可以使用十部操作系统和屏幕尺寸各异的手机，在编写自适应布局和兼容性功能时，同时将代码热重载到所有这些设备上；我们还可以与设计师和产品经理并肩工作，针对需要跨学科协作的功能（如 UI 和数据验证与校验）实时共同微调参数。

在开发模式下，我们还可以通过摇晃设备（或向模拟器发送摇晃命令）来访问各种调试工具。例如，我们可以通过 Chrome 设置断点或单步执行代码；我们可以检查屏幕上显示的组件的布局和元数据；并且当状态损坏时，我们可以发送命令来重新加载整个应用。

最后，所使用的 React Native 版本是 0.63.4。

**注意**

减少编译周转是移动开发的主要需求之一。在 iOS 上，我们需要借助高级的 lldb 命令来改变应用的某些行为，而无需重新编译代码库。在 React Native 中，我们可以改变我们编写的所有内容并进行热重载。这一切都是自然而然且无需额外成本的。

现在，让我们通过执行以下命令从头开始创建一个 React Native 项目：

```
npx react-native init Manyface
```

然后，我们可以执行 `npm start` 来启动 Metro 服务器。

**注意**

“Hello world”项目的原始代码已为演示目的进行了修改。

让我们从作为入口点的 `index.js` 开始阅读（列表 1-3）。

```
import {AppRegistry} from 'react-native';
import App from './App';
import {name as appName} from './app.json';
AppRegistry.registerComponent(appName, () => App);
```

列表 1-3 Hello world 应用 – index.js

这唯一的一行逻辑将一个组件 `App` 注册为整个应用的根。这里，`App` 只是一个命名惯例；可以随意将其重命名，例如改为 `MyAwesomeAppCreatedByAwesomeMe`。

接下来，我们看看 `App` 的主体部分（列表 1-4）。

```
class Section extends Component { // -------------------> 8)
render() {
return (
 // ----------> 1)
 // ------------> 1)
{props.title} // -------------------------------> 1)

// ------> 1)
{props.children}

);
}
}
export default class App extends Component {
render() {
return (

// -------> 3) 7)
 // ---------------------------------> 7)
 7)
contentInsetAdjustmentBehavior="automatic" // -> 3)
style={styles.scrollView}> // -----------------> 1)

{global.HermesInternal == null ? null : ( // --> 6)
 // -------------> 1)
 // -----------> 1)
Engine: Hermes // -----------------------> 4)

)}

// ----------> 2) 8)
Edit  // > 1)
App.js // -----------------------> 4) 5)
 to change this // ---------> 4) 5)
screen and then come back to see your edits.

// --> 2) 8)

// -------------> 2) 8)

// --------> 2) 8)
Read the docs to discover what to do next:

);
}
};
const styles = StyleSheet.create({
...
});
```

列表 1-4 Hello world 应用 – 骨架

## 1.2.2 JSX

现在是时候仔细了解一下`JSX`了。正如我们之前所见，**组件**在 `render()` 方法中是以名为`JSX`的 XML 标签形式使用的。这种声明式的“页面”定义方式与使用 HTML 非常相似。`JSX`相对于静态 HTML 的主要优势在于，`JSX`支持内联的 *JavaScript* 代码，可以在运行时控制视觉输出。它的名称也暗示了这一优势：`JSX = 内联 JS + XML 标签`。将内联 *JavaScript* 嵌入`JSX`非常简单，只需将表达式包裹在花括号 `{}` 中即可。接下来，我们看看“Hello world”应用中的`JSX`:

1. `<Text>`是一个功能非常丰富的**组件**，它可以被嵌套，并且每个嵌套的子元素都可以应用不同的**样式**。因此，通过`<Text>`可以支持富文本框。

   注意

   一般来说，UI 层不应包含任何通常属于其他软件层的复杂逻辑。在一些大型工业应用中，业务逻辑完全由服务器端执行，以提供最大的灵活性。因此，每个*表达式*只能包含一行代码是合理的。

2. 由于存在这种单行限制，我们使用三元表达式来替代`if...else...`：

   ```
   {global.HermesInternal == null ? null : ... }
   ```

   这被称为*条件渲染*。这里，如果条件为假（即未检测到 *Hermes*），表达式返回`null`，该值会被忽略，因此不会渲染任何内容。否则，它会返回一个包含 *Hermes* 相关信息的`<View>`。

   注意

   `null`（而非`undefined`）是推荐用于渲染空内容的返回值。稍后，我们将看到比`if...else`等价形式更有趣的表达式。例如，你将使用`map()`基于一个数组渲染一组**组件**，或者使用**组件**状态来驱动动画。

3. 一些实用的内置`组件`，其名称不言自明：`<StatusBar>` 占据手机状态栏区域并定义该区域的属性；`<SafeAreaView>` 放置底部和顶部边距，以避免应用内容与系统元素（如屏幕圆角、传感器外壳和主屏幕指示器区域）重叠。其所有`子元素`都可以被定位，以避开这些区域，防止遮挡或裁剪；`<ScrollView>` 使得`<View>`在其尺寸大于屏幕大小时能够滚动。

4. 最后，我们定义了一个`<Section/>`组件，并在多个地方重用它。这是我们遇到的第一个自定义`组件`。为了更好地理解它的工作方式，让我们快速进入下一节。

1. 此外，如果静态字符串位于标签内，双引号也可以省略。请看这个例子：

   ```
   Edit screen and then come back to see your edits.
   ```

   这里一个有趣的点是，字符串和`<Text>`（Edit ... your edits）的完整组合作为`props.children`传递给了`<Section>`。实际的渲染点实际上是`<Section>`中的`<Text>`：

   ```
   ... {props.children} ...
   ```

   这里，`children` 是另一个重要概念，我们将在下一节很快讨论到。

2. 最常见的内嵌表达式会返回一个单一的变量对象。例如，表达式`{props.title}`返回`props.title`的值，并将其设置为包裹它的`<Text>``组件`的内容。`{styles.engine}`返回`styles.engine`的值，并将其设置为`View`的`style`属性。我们将在 1.2.3 节中讨论`props`；目前我们只需要知道`props`定义了`组件`的输入，而`style`属性定义了其视觉样式。

3. 你也可以在表达式中使用常量字符串，例如：`<Section title={'Learn More'}>`。

4. 在上述情况（2）中，如果属性值是一个字符串，花括号可以省略，例如：

### 1.2.3 props

`props` 定义了`组件`的输入。由于 *React* 是数据驱动的，因此对公共方法和属性的需求非常有限。一个`组件`的所有接口和潜在的交互都以`props`的形式暴露出来。因此，当你对某个`组件`的用法不确定时，可以查看它的`props`。

注意

*React* 对 *TypeScript* 的支持非常好。事实上，*React* 中的所有代码都可以用 *TypeScript* 编写，以便在打包时提供显式类型和类型检查，这对于大型项目来说更加安全。*TypeScript* 的一个附带好处是，它通过显式类型的`props`，使`组件`的接口变得非常清晰。

例如，一个`<Image>`或`<video>`可能会暴露一个`source`属性来指示获取内容的位置，而一个`<Button>`可能会暴露一个`onPress()`方法来定义按下时发生的行为。

还有一些预定义的`props`是专为特殊情况保留的。接下来，我们将研究两个最常见的预定义`props`：`style` 和 `children`。

### 1.2.3.1 样式

`Style`（样式）正如其名，定义了组件的视觉风格和布局。`style prop`（样式属性）在使用上与普通的 `prop`（属性）并无二致。在清单 1-5 中，我们包含了"Hello world"应用的 `style prop`。

```
const styles = StyleSheet.create({
scrollView: {
backgroundColor: Colors.lighter,
},
engine: {
position: 'absolute', // ------------------------------> 1)
right: 0,
},
body: {
backgroundColor: Colors.white,
},
sectionContainer: {
marginTop: 32, // -------------------------------------> 2)
paddingHorizontal: 24, // -----------------------------> 2)
},
sectionTitle: {
fontSize: 24,
fontWeight: '600',
color: Colors.black,
},
sectionDescription: {
marginTop: 8, // --------------------------------------> 2)
fontSize: 18,
fontWeight: '400',
color: Colors.dark,
},
highlight: {
fontWeight: '700',
},
footer: {
color: Colors.dark,
fontSize: 12,
fontWeight: '600',
padding: 4, // ----------------------------------------> 2)
paddingRight: 12, // ----------------------------------> 2)
textAlign: 'right',
},
});
清单 1-5
Hello world 应用 – 样式
```

大多数 `styles` 都是针对单个属性的，不言自明；图 1-3 展示了组件在屏幕上的对应位置，以演示这些 `styles` 的视觉效果。

![](img/510729_1_En_1_Fig3_HTML.png)

图 1-3

应用样式后的视觉效果

> **注意**

> 在定义自己的组件时，你完全可以自由地将所有相关的 `styles` 公开为自定义的一级 `props`。将所有与视觉和布局相关的 `props` 归入 `style` 是一种很好的做法。将自定义的一级 `props` 用于 `styles` 的一个特殊情况是，当为`子组件`（第 1.2.3.2 节）的 `children`（子元素）设置样式时。![](img/510729_1_En_1_Figg_HTML.gif) 最好将它们的 `styles` 定义为自定义的一级 `props`，以便与组件自身的 `styles` 区分开来。

除了单独的视觉效果，`styles` 还可以用来定义布局：

1.  `position: 'absolute'` 用于放弃默认的 flexbox 布局。相反，你可以在组件的容器内指定绝对位置。例如：

```
    {
    position: 'absolute',
    top: 0,
    left: 0
    }
```

将组件布局到左上角：

![](img/510729_1_En_1_Figa_HTML.png)

绝对位置的一个用例是覆盖层：

![](img/510729_1_En_1_Figb_HTML.png)

```
{
position: 'absolute',
top: 0,
left: 0,
+  width: '100%',
+  height: '100%',
}
```

2.  `margin` 在组件边框外部添加空间，因此通常用于调整组件自身的位置：

![](img/510729_1_En_1_Figc_HTML.png)

而 `padding` 在内部添加空间；因此，它用于调整其子组件的位置：

![](img/510729_1_En_1_Figd_HTML.png)

你可能会在生产环境的源码中看到的另一种常见样式是 `style={{xxx1: yy1, xxx2: yy2}}`。这里，外层的一对大括号用于 JSX，内层的一对大括号是 JavaScript 对象的一部分。❄ 这种方式称为内联样式，其性能略低，因为每次调用 `render()` 时都会创建新的匿名对象。![](img/510729_1_En_1_Figk_HTML.gif) 因此，前面使用的静态 `styles` 变量是最佳实践。

除了单个对象，你也可以为 `style` 分配一个对象数组，例如 `style={[{xxx1: yy1, xxx2: yy2}, {xxx3: yy3}]}`。当你希望某些样式属性由状态动态定义时，通常会使用样式数组。这些 `styles` 的变化由 `setState()` 调用驱动（第 1.2.5 节）。

> **注意**

> ❄ 表示性能问题；![](img/510729_1_En_1_Figl_HTML.gif) 是解决该问题的提示。

### 1.2.3.2 子元素

`Children`（子元素）是被包裹在另一个组件内部的组件。`Children` 作为特殊的 `prop`（属性）传递给容器，用于实现容器内的自定义布局。清单 1-6 演示了它们之间的关系。

```
...
render() {// 某个组件的 render 方法
...
 // 包裹标签是一个容器
 // 低层级标签是子元素

...
}
...
清单 1-6
容器与子元素
```

另一个与 `children` 类似的概念是 `subcomponent`（子组件），这在第 1.1.1 节中讨论过。提醒一下，如果 `children` 是地理位置上位于容器下的组件，那么 `subcomponent` 在逻辑上属于其父组件本身。在"Hello world"中，`<View>` 和 `<Text>` 是 `Section` 的子组件。

让我们继续"Hello world"示例，看看 `Section` 的 `children`（清单 1-7）。

```
...

Edit  1)
App.js
 to change this
screen and then come back to see your edits.

 // ------------------> 2)

 // -------------------> 3)

Read the docs to discover what to do next: // 4)

...
清单 1-7
Hello world 应用 – Section 的子元素
```

它们分别是：

1.  `<ReloadInstructions />`

2.  `<DebugInstructions />`

3.  纯文本“Read the docs to discover what to do next:”

4.  嵌套的 `<Text>`

```
    Edit  to change this
    screen and then come back to see your edits.
```

我们已经探索了 `children` 是什么样的。现在该解释 `props.children` 及其来源了。与 `styles` 类似，`props.children` 是另一个预定义的 `prop`，它指向组件实例当前的 `children`。这个 `prop` 为当前组件提供了布局其潜在 `children` 的机会。

> **注意**
>
> 下一节（第 1.2.4 节）中的图 1-5 是一个很好的参考资料，它说明了 `props.children` 在整体架构中是如何工作的。

如果一个组件忽略传递进来的 `props.children`，它根本就不能作为容器使用，因为它的所有子元素都不会被渲染。相反，![](img/510729_1_En_1_Figh_HTML.gif) 在设计一个组件作为容器时，必须要在 `render()` 中处理 `props.children`。

> **注意**
>
> ![](img/510729_1_En_1_Figi_HTML.gif) 代表架构和设计原则。

回到源码（清单 1-8）。

1.  `Section` 显式地渲染其 `children`（在其一个 `<Text>` 子组件下）。因此，每当它被用作容器时，其子元素都会正确显示。

```
class Section extends Component {
render() {
return (

{props.title}

{props.children} // -----------------------------> 1)

);
}
}
清单 1-8
Hello world 应用 – 布局 Section 的子组件
```

好了，我们可以说 `Section` 在设计上是一个容器，因为 `render()` 处理了 `children` 的位置。但如果没有处理呢？最后，让我们快速看一个反例，其中 `children` 被忽略：

```
{props.children} // 
```

正如所料，它的所有 `children`（各个 section 的内容体）都被忽略了，因为 `Section` 不知道如何布局它们（图 1-4）。

![](img/510729_1_En_1_Fig4_HTML.jpg)

图 1-4

未处理 `props.children` 的 `Section`

### 1.2.4 JSX 内部机制

**注意**

理解 `JSX` 的内部工作机制不仅能满足我们作为开发人员的好奇心，还能让我们深入了解 UI 更新的运作方式，而这正是 **React Native** 性能的关键点之一。

如果把 `JSX` 看作硬币的一面，那么另一面就是 `React.createElement(type, config, children)`，它是 `JSX` 的内部实现。这些参数直接取自你在 `JSX` 中声明的内容。`type` 是标签名，`config` 是你作为 **props** 传递的内容，而 `children` 则是所有**子**组件，它们本身又表现为一组 `createElement()` 调用。我们可以通过查看“Hello world”应用中 `Section` **组件**的转换版本来直观地了解 `JSX` 如何映射到 `createElement()` 的参数，如清单 1-9 所示。

```
function Section(props) {
return React.createElement(
View, // ---------------------------------> type
{ style: styles.sectionContainer }, // ---> config
React.createElement( // ------------------> children 1
Text,
{ style: styles.sectionTitle },
props.title
),
React.createElement(// -------------------> children 2
Text,
{ style: styles.sectionDescription },
props.children
)
);
}
清单 1-9
Hello world 应用 – Section 的真实形式
```

如清单 1-9 所示，级联的 `createElement()` 实际上是一行代码，其中**子组件**（也由 `createElement()` 创建）作为容器的最后一个参数传递。类似地，更深层嵌套的**组件**也以类似的方式传递给它们对应的容器。

这种转换由 **babel** 执行。我们将使用以下命令揭开 **JSX** 的薄纱，查看 `App` 的真实形式。或者，我们也可以使用 [`https://babeljs.io/repl`](https://babeljs.io/repl) 达到同样的效果。

```
./node_modules/.bin/babel --plugins transform-react-jsx App.js
```

**注意**

如果你尚未安装 `bable-cli` 和 `babel-plugin-transform-react-jsx`，可能需要先进行安装。

现在让我们看看整个 `App` **组件**（清单 1-10）。

## 1.2.5 状态（States）

与 `props` 类似，`states` 是驱动行为（更具体地说，是驱动 `组件` 的 UI 行为）的数据。与从外部传递的 `props` 不同，`states` 是内部固有的。换句话说，UI 中所有可变的部分都聚合为 `states` 组合的形式。得益于 `React` 的数据驱动设计，所有视觉变化都由一个函数 `setState()` 驱动。对于所有来源或形式的变更（如文本编辑、按钮按下、设备旋转等）皆是如此。当你调用某个组件的 `setState()` 时，你基本上是在告诉 `React` 要做两件事：(1) 更新该 `组件` 的 `state`，以及 (2) 调用其 `render()` 方法来刷新 UI。接下来，我们对“Hello world”进行一些修改，以演示其工作原理。

### 1.2.5.1 当前组件上的状态变更

我希望你仍然记得“Hello world”应用中缺失的与 `Hermes` 相关的信息。这一次，我们使用一个 `state`（而非静态全局变量）来控制其可见性（清单 1-11）。

1.  `state` 只是一个普通的 `JavaScript` 对象。一个 `组件` 的所有 `states` 都需要在其构造函数中声明。 ![](img/510729_1_En_1_Figs_HTML.gif) 否则，`setState()` 会抛出异常，并可能导致应用崩溃。 ![](img/510729_1_En_1_Figv_HTML.gif) 再次提醒，`TypeScript` 在避免此类崩溃方面非常有帮助，因为它能在编译早期就强制 `state` 结构。

    **注意**

    这里，![](img/510729_1_En_1_Figw_HTML.gif) 表示崩溃点，![](img/510729_1_En_1_Figx_HTML.gif) 是其应对措施。对所有类型崩溃的持续警惕是实现 **0 崩溃**的关键之一。

2.  我们将 `global.HermesInternal` 替换为新增的 `state`，用于控制 `Hermes` 信息的可见性。

3.  我们添加了一个 `TouchableOpacity`，它可以将任何 `组件` 变成可点击的按钮。`onPress` `prop` 接受一个实例方法，当 `TouchableOpacity` 被按下时将回调该方法。

4.  调用 `setState()` 来更新 UI。 ![](img/510729_1_En_1_Figm_HTML.gif) 注意，如果键名和值相同，我们可以使用快捷方式 `setState({name})` 代替 `setState({name: name})`。

```
...
export default class App extends Component {
+ constructor(props) {
+   super(props);
+
+   this.state = {
+     displayHermes: false // ----------------------------> 1)
+   };
+}
+ headerTouched() {
+   let display = !this.state. displayHermes;
+   this.setState({displayHermes}); // -------------------> 4)
+ }
render() {
return (

+        3)
+       >
+         
+       
+-      {this.state.displayHermes === false ? null : ( // -> 2)

Engine: Hermes

)}

Edit  to change this
screen and then come back to see your edits.

Read the docs to discover what to do next:

);
}
};
...
清单 1-11
带有状态变化的 Hello world 应用
```

除了实例方法，我们也可以向该 `prop` 传递一个箭头函数，例如 `onPress={() => {...}}`。 ❄ 与内联样式类似，内联回调会有性能损失，因为每次渲染都要创建一个新的方法实例。 ![](img/510729_1_En_1_Fign_HTML.gif) 我们最好使用前面所示的实例方法。

### 1.2.5.2 级联状态变更

仅更改当前 `component` 的可视化效果并不太引人关注。更多时候，我们需要以级联方式，同时对嵌套的 `subcomponent` 或不止一个 `subcomponent` 进行更改。

级联变更通过将 `setState()` 与 `prop` 结合使用来实现。`prop` 是连接 `component` 与外部（即其调用者 `component`）的唯一桥梁。更具体地说，当一个 `component` 的 `prop` 被设置为某个 `state` 的引用时，该 `state` 的变更就可以重放到其 `subcomponent` 中。

回到“Hello world”示例。现在，我们希望在按下 `TouchableOpacity` 时，将第一个部分的标题变为蓝色（列表 1-12）。

1.  我们根据本次目的，调整了状态的名称。

2.  我们将 `App` 的 `state` 关联到 `Section` 的 `prop`，为级联变更做准备。

你可能听说过 `虚拟 DOM 树（VDOM 树）`。这是 `React` 用于渲染 UI 并驱动其更新的核心数据结构。然而，`createElement()` 并不创建 `虚拟 DOM`。相反，它返回一个 `蓝图`，`React` 可以使用该蓝图来创建最终的 `VDOM`。`createElement()` 的蓝图的也是 `render()` 方法返回的内容。

**注意**

因此，你的 `render()` 方法实际上并不渲染任何东西。它只是启动了整个渲染过程。

回到“Hello world”应用，`React` 根据我们的 `render()` 方法生成的内容如图 1-5 所示。

![](img/510729_1_En_1_Fig5_HTML.png)

图 1-5

应用的 DOM 树

```
export default class App extends Component {
render() {
return React.createElement(
View,
null,
React.createElement(StatusBar,
{ barStyle: 'dark-content' }),
React.createElement(
SafeAreaView,
null,
React.createElement(
ScrollView,
{
contentInsetAdjustmentBehavior: 'automatic',
style: styles.scrollView },
React.createElement(Header, null),
global.HermesInternal == null ? null : React.createElement(
View,
{ style: styles.engine },
React.createElement(
Text,
{ style: styles.footer },
'Engine: Hermes'
)
),
React.createElement(
View,
{ style: styles.body },
React.createElement(
Section,
{ title: 'Step One' },
'Edit ',
React.createElement(
Text,
{
style: styles.highlight
},
'App.js'
),
'to change this screen and then come back to see your edits.'
),
React.createElement(
Section,
{ title: 'See Your Changes' },
React.createElement(ReloadInstructions, null)
),
React.createElement(
Section,
{ title: 'Debug' },
React.createElement(DebugInstructions, null)
),
React.createElement(
Section,
{ title: 'Learn More' },
'Read the docs to discover what to do next:'
),
React.createElement(LearnMoreLinks, null)
)
)
)
)
);
}
};
清单 1-10
Hello world 应用 – App 的真实形式
```

3.  我们使用指定的 `prop`，即 `this.props.redTitle`，来控制标题的文本颜色。

```javascript
class Section extends Component {
  render() {
    return (
      <View>
        <Text style={{color: this.props.redTitle ? 'red' : 'black'}}>
          {this.props.title}
        </Text>
        {this.props.children}
      </View>
    );
  }
}

export default class App extends Component {
  constructor(props) {
    super(props);
    this.state = {
      redTitle: false // -------------------------------> 1)
    };
  }

  headerTouched() {
    let redTitle = !this.state.redTitle;
    this.setState({redTitle}); // ----------------------> 1)
  }

  render() {
    return (
      <View>
        {this.state.displayHermes === false ? null : (
          <Text>Engine: Hermes</Text>
        )}
        <Section redTitle={this.state.redTitle} title="Hello World">
          <Text>2)</Text>
          <Text>Edit `App.js` to change this screen and then come back to see your edits.</Text>
          <Text>Read the docs to discover what to do next:</Text>
        </Section>
      </View>
    );
  }
};
```

列表 1-12
一个带有状态级联变更的 hello world 应用

### 1.2.6 `setState()` 内部原理

`setState()` 会使用新设置的 `state` 来调用 `component` 的 `render()` 方法，从而更新 UI。但这并未解答级联状态变更如何执行的问题。要理解这一点，我们需要深入探究。

实际上，`setState()` 不仅会触发当前组件的 `render()` 方法，还会触发以当前 `component` 为根节点的整个子树的所有 `render()` 方法。然后，收集子树中发生的所有变更，并基于这些变更派生出一个 `VDOM tree`。最后，将新的 `VDOM tree` 与现有的 `VDOM tree` 进行比较，并对发生变更的组件执行实际的更新。

这个操作开销很大。其时间复杂度与 `component tree` 的规模呈线性相关。我们在图 1-5 中展示了一个示例。在实际应用中，这个树要大得多，❄ `setState()` 会变得非常沉重。在这种情况下，用户将体验到无响应的用户体验。这是因为大多数用户交互与 `setState()` 发生在同一线程上（第 6 章）。因此，`setState()` 成为 `React Native` 中最关键的性能瓶颈之一。

如何应对呢？ ![](img/510729_1_En_1_Figo_HTML.gif) 最简单的技巧是通过不懈地精简来保持 `component tree` 的规模较小。简单但不易。在下一章（第 2.1 节）中，我们将提供一些消除多余层或节点的技巧。 ![](img/510729_1_En_1_Figp_HTML.gif) 避免在具有大型子树（换句话说，非常靠近根节点）的节点上调用 `setState()` 也至关重要。在这方面，`Redux`（第 6 章）是我们的好帮手。更多信息请参阅第 6 章。Fabric 引入的 `View flattening` 是一种“锦上添花”的优化，可以精简 `component tree`。作为应用开发者，我们仍然建议注意树的大小，因为始终关注性能是打造五星级应用的关键。

最后，值得指出的是，多次调用 `setState()` 是一种典型的反模式。❄ 它会加剧渲染过程，因为每次调用 `setState()` 时，`React` 运行时都需要重复进行繁重的工作。 ![](img/510729_1_En_1_Figq_HTML.gif) 在 React 18 中，`automatic batching` 可以缓解上述问题。尽管如此，在 `automatic batching` 无法覆盖的场景（例如 promise、来自超时的回调等）中，仍然强烈建议合并状态更新。因此，我们必须密切关注这一点。

### 1.2.7 要点总结

在本节中，我们研究了 `React Native` 项目自带的“Hello world”应用。第 1.1 节中提出的所有术语都通过具体代码进行了检验。我们学习了如何使用 `JSX` 语法组合和聚合 `components`，如何使用 `props` 定义 `component` 的外部输入，如何使用 `state` 定义 `component` 的内部视觉状态，以及如何使用 `styles` 和 `flexbox` 定义视觉效果并进行基本布局。然后，我们修改了“Hello world”应用，以演示 `component` 如何通过利用 `setState()` 在运行时改变其视觉效果。`setState()` 是更新 UI 并推进 UX 的关键方法。我们还窥探了 `VDOM tree`——`JSX` 和 `setState()` 背后的机制，它驱动着所有基于 `React` 的应用的 UI。此外，我们还学习了 `children` 和 `subcomponents` 这两个有时会混淆的概念。我们并未停留在概念层面；而是更进一步，说明了 `children` 在 `subcomponents` 中的实际布局方式。

## 1.3 本章小结

在本章中，我们掌握了一些关于 `React` 的通用知识。我们在开头提出了这些关键概念，并借助 `React Native` 自带的“Hello world”应用中的实际代码进行了说明。通过“学习”和“阅读”获得的知识既不足以也不够快地去构建一个真正的应用，但它们足以帮助我们在本书的后续部分继续前进，而本书将侧重于“实践”。

我们将 `Manyface` 设定为主要任务，以巩固我们的学习成果。随着我们的进展，`Manyface` 将与我们一同成长。每当我们学习新技能、掌握新知识并获得匹配的信心时，`Manyface` 就会迭代到更好的下一个版本。

我们开始使用符号来突出关键点，总结如下：

1.  ❄ 代表性能问题。

2.  ![](img/510729_1_En_1_Figr_HTML.gif) 代表提升效率的技巧。

3.  ![](img/510729_1_En_1_Figu_HTML.gif) 代表崩溃点、反模式或陷阱。

4.  ![](img/510729_1_En_1_Figy_HTML.gif) 代表防御崩溃或规避陷阱的方法。

5.  ![](img/510729_1_En_1_Figj_HTML.gif) 代表对应用架构、原则、哲学或模式的提示。