# 3. React Native 中的动画

> *帧率延迟即用户体验缺失。*
> 
> ——福尔摩斯

动画似乎并不属于任何应用的核心用户体验。事实并非如此。恰恰相反，正确实现动画至关重要。为什么？请继续阅读。

动画的第一个关键用途是避免突兀的界面变化。例如，当图片刚从网络加载完成时，渐显动画比突然弹出更优。这一原则也适用于其他一些界面变化，我们很快就会看到，在`Feeds`中，文本展开过渡正是通过一种名为*布局动画*的 React Native 动画技术来使其平滑的。

第二个用途是，在加载过程中保持应用响应灵敏的印象。实例包括：单个项目加载时的旋转指示器、应用初始化时的闪烁骨架屏，以及 AI 思考时的动画气泡。在这些情况下，动画向用户保证应用仍然活跃，尽管它实际上并未响应用户的任何交互。在上述场景中，缺少动画可能会导致不恰当或不完整的体验。

最后一个也是最有价值的动画用途是直觉化的触屏体验，这对移动端用户体验尤为关键。这类动画应通过反映其速度和惯性，并逐帧跟随用户的手势，来模拟现实世界中的物体。我们称此类动画为*手势驱动动画*，以区别于之前讨论的其他更简单的播放式动画。当 iPhone 引入多点触控，手指成为用户与应用交互的主要方式时，手势驱动动画便应运而生。在当今的移动生态中，用户已经习惯了流畅的触屏体验。因此，尽管做好这一点并非易事，但这也仅仅是最低基准线。

> **注意**
> 
> 如果你正在观看 iPhone 的主屏幕，请留意（1）当你拖动和滑动时，界面能跟随手指平滑滑动；（2）当你释放手指时，界面具备自然的惯性动效。

## 3.1 React Native 动画简介

React Native 包含三种针对不同场景的动画类型。第一种是*布局动画*。*布局动画*与`setState()`绑定。成功调用后，React Native 会通过比较由`setState()`引起的布局变化来“猜测”最合理的动画。这通常用于播放式动画，如视图飞入或区域展开。

*布局动画*无法处理复杂且组合的布局变化。当我们需要更精细的控制时，应使用*值动画*。从技术上讲，这些值与组件`props.style`中的`transform`或`opacity`相关联，并在运行时进行更改以实现播放式动画。

*手势驱动动画*与前两种实现播放式动画的方式有着根本的不同。这是最复杂的动画类型，因为每一帧都需要反映用户手指的当前位置，以提供流畅且直觉化的用户体验。

动画可以由原生或 JavaScript 驱动。JavaScript 并不慢。但异步操作和线程间通信是慢的。我们只介绍原生驱动的动画，因为由 JavaScript 驱动的动画往往无法达到生产级应用的质量标准。好消息是，我们不需要编写任何原生代码就能实现原生驱动的动画。所有功能都很好地封装在 React Native 核心中，并以纯 JavaScript 的形式优雅地暴露出来。

接下来，我们将逐一探讨每种动画类型。你知道流程的：每个学习部分之后都跟着一个或多个实践动手环节。并且，*Manyface*将在每次迭代中得到增强。我们开始吧！

## 3.2 布局动画

对于由`setState()`触发的每次重新布局，我们可以选择启用一种动画效果来平滑过渡。如前所述，*布局动画*通常用于启动一次性的播放式动画。在某些情况下，它也可以实现循环动画，例如脉冲效果。只有当`setState()`引入的布局变化足够简单，可以被运行时猜测时，*布局动画*才能工作。这意味着布局变化不应涉及关联状态或嵌套组件。

### 3.2.1 预设

调用*布局动画*最简单的方法是使用快捷方法，这些方法使用预定义的配置来触发线性或弹跳动画（清单 3-1）。由于与动画相关的属性，例如`velocity`、`springDamping`、`duration`、创建/更新/删除配置等，都被硬编码在这些快捷方法中，因此在发出*布局动画*的各种方法中，这些方法的灵活性最低。

```
LayoutAnimation.linear()
LayoutAnimation.easeInEaseOut()
LayoutAnimation.spring()
```

**清单 3-1** 快捷方法

> **注意**
> 
> 这里，创建/更新/删除配置的名称并非直观易懂，但别担心，我们很快会在介绍更高级的 API 时解释它们的含义。

*布局动画*是为代码执行顺序中的**下一个**`setState()`配置的。因此，一个抽象层次错误的方法层可能会因意外配置了*布局动画*而导致不受欢迎的动画。这种错误是上下文相关的，因此定位起来非常耗时。所以，不断审视方法层的职责至关重要。或者，我们应该使架构扁平化。无论如何，没有比过度抽象更好且成本更低的抽象了。

### 3.2.2 LayoutAnimation.create()

通常，预设的参数并非以最优的值设定。如果我们对动画的优雅程度有更高要求，就应该利用另外两个布局动画方法`LayoutAnimation.configureNext()`和`LayoutAnimation.create()`组合提供的更精细的控制。清单 3-2 给出了一个例子。

```
LayoutAnimation.configureNext(
  LayoutAnimation.create(
    300,
    LayoutAnimation.Types.linear,
    LayoutAnimation.Properties.opacity
  )
);
```

**清单 3-2** 使用`.configureNext()` + `.create()`自定义布局动画

`LayoutAnimation.create()`是一个便捷的实用方法，用于帮助创建`LayoutAnimation.configureNext()`的主要参数`config`。通常，我们无需理解`LayoutAnimation.configureNext()`所接受的原始动画配置的实际格式。因此，对于大多数用例来说，`LayoutAnimation.create()`提供的专门化程度已经足够。



### 3.2.3 原始动画配置

如果需要对动画效果进行更精细的调整，我们可以手动创建动画配置对象，并直接将其传递给 `LayoutAnimation.configureNext()`。清单 3-3 给出了 `LayoutAnimation.create()` 辅助方法，以帮助我们理解动画配置对象的确切格式。

```
function create(
duration: number,
type: Type,
property: Property,
): LayoutAnimationConfig {
return {
duration,
create: {type, property},
update: {type},
delete: {type, property},
};
}
清单 3-3
.create() 的实现
```

对于第 3.2.2 节中的示例，实际创建的配置对象如清单 3-4 所示。

1.  **create** 子配置定义了在调用 `setState()` 后新组件创建时的呈现动画。相反，**delete** 定义了当**组件**被移除时的消失动画。类似地，**update** 定义了同一**组件**在大小或位置发生变化时的动画。

2.  传递给 `LayoutAnimation.create()` 的 `duration` 和 `type` 参数将应用于所有子配置条目。

3.  而 `property` 参数仅应用于 **create** 和 **delete** 子配置。这是为了为相应**组件**的这两个相反操作定义对称的行为。具体来说，我们希望让新创建的**组件**淡入，并让被删除的组件淡出。

> **注意**
> 
> 布局动画虽然简单，但性能也非常出色。这是因为在声明动画之后，实际的动画计算和运行都在原生层完成。因此，这里仅适用 `setState()` 的标准性能开销。

```
{
duration: 300, // ---------------------------------------> 2)
create: { // --------------------------------------------> 1)
type: LayoutAnimation.Types.linear, // ----------------> 2)
property: LayoutAnimation.Properties.opacity // -------> 3)
},
update: {
type: LayoutAnimation.Types.linear // -----------------> 2)
},
delete: {
type: LayoutAnimation.Types.linear, // ----------------> 2)
property: LayoutAnimation.Properties.opacity // -------> 3)
}
}
清单 3-4
由 .create() 创建的结果配置对象
```

### 3.2.4 Android

最后，在动手实践之前，我们需要额外添加一行代码来启用 **Android** 上的布局动画（清单 3-5）。

```
UIManager.setLayoutAnimationEnabledExperimental?.(true);
清单 3-5
在 Android 上启用布局动画需额外添加的一行代码
```

### 3.2.5 案例研究，更多阅读

在 *Moment* 中，我们不希望过长的信息流占据屏幕。相反，如果信息流的文本超过一定长度，我们会折叠文本部分，以使体验更流畅。具体要求如下：

![](img/510729_1_En_3_Fig1_HTML.jpg)

图 3-1

可展开消息

1.  当字符数小于 180 时，我们显示完整消息，不做任何截断。

2.  如果字符数等于或大于 180，我们将文本截断为三行，并在下方添加一个三点符号。该符号在视觉上类似于摘要，同时也是一个按钮，点击后可展开消息。

3.  长消息展开后，我们将按钮切换为一个向上箭头，该箭头可以再次折叠消息（图 3-1）。

4.  我们希望用户体验流畅；因此，所有移动部分都需要动画。

首先，让我们实现能够实现可展开文本的核心**组件**（清单 3-6）。

1.  这里我们根据文本长度返回不同的布局。我们在第 2.2.1 节中已经见过了条件渲染。尽管 ![](img/510729_1_En_3_Figd_HTML.gif) `render()` 方法应避免碎片化的 **JSX**，因为整体式的 **JSX** 更容易布局和推理，但这种模式仅在 `render()` 需要根据特定条件返回不同、完整的**组件**时效果良好。

2.  这些属性是为可展开文本逻辑设置的。首先，`numberOfLines` 初始设置为三以截断文本。然后，我们将 `ellipsisMode` 设置为 `'clip'` 以隐藏省略号以便显示按钮。接下来，我们使用 `'dots-horizontal'` 来渲染按钮。

3.  将 `expand()` 方法绑定到 `TouchableOpacity` 以启用点击。在此方法中，我们 (a) 移除三行限制以完全显示消息，并 (b) 反转 `displayEllipsis` 的状态以隐藏按钮。

4.  仅当 `numberOfLines` 的状态设置为零且 `displayEllipsis` 设置为 `false` 时，才显示折叠按钮。该按钮链接到 `fold()`，该方法将反转前述两个**状态**，从而折叠回消息。

5.  应用了样式的实际文本嵌入在之前的逻辑中。

```
class ExpandableText extends React.Component {
constructor() {
super();
this.state = {
numberOfLines: 3, // --------------------------------> 2)
displayElipsis: true, // ----------------------------> 2)
};
}
render() {
if (this.props.text.length > 300) { // ----------------> 1)
return (

2)
ellipsizeMode={'clip'} // -----------------------> 2)
>
{ this.props.text } // ----------------------------> 5)

{this.state.displayElipsis &&
 // 3)
 2)
color={'grey'}
size={30}
/>

}
{!this.state.displayElipsis &&

4)
color={'grey'}
size={30}
/>

}

);
} else { // -------------------------------------------> 1)
return (

{ this.props.text } // ------------------------------> 5)

);
}
}
expand() { // -------------------------------------------> 3)
this.setState({numberOfLines: null, displayElipsis: false});
}
fold() { // ---------------------------------------------> 4)
this.setState({numberOfLines: 3, displayElipsis: true});
}
}
const styles = StyleSheet.create({ // ---------------------> 5)
textPost: {
fontSize: 22,
},
});
export default ExpandableText;
清单 3-6
可展开文本
```

接下来，我们将 `ExpandableText` 应用于现有的 `Feed` **组件**（清单 3-7 至 3-9）。

```
class Feed3x3 extends React.Component {
render() {
return (

{this.props.item.feed.images.slice(0, 9).map(e =>

)}

)
}
清单 3-9
将 ExpandableText 应用于 Feed3x3
```

```
class Feed2x2 extends React.Component {
render() {
return (

{this.props.item.feed.images.slice(0, 4).map(e =>

)}

)
}
}
清单 3-8
将 ExpandableText 应用于 Feed2x2
```

```
class Feed extends React.Component {
render() {
return (

)
}
}
清单 3-7
将 ExpandableText 应用于 Feed
```

拼图中仍然缺少一块，那就是在文本展开或折叠时实现平滑过渡。清单 3-10 给出了其实现。

1.  是的，这里我们简单地使用了第 3.2.3 节中的动画代码，它有效地将 `setState()` 调用转换为布局动画。

> **注意**
> 
> 动画结果正是我们所定义的。以 `expand()` 为例；在 `setState()` 之后，展开按钮通过 **delete** 动作淡出，而折叠按钮则通过 **create** 动作淡入。其余**组件**由于 **update** 动作而线性移动到其目标位置。

```
...
expand() {
LayoutAnimation.configureNext( // -----------------------> 1)
LayoutAnimation.create(
300,
LayoutAnimation.Types.linear,
LayoutAnimation.Properties.opacity
)
);
this.setState({numberOfLines: null, displayElipsis: false});
}
fold() {
LayoutAnimation.configureNext( // -----------------------> 1)
LayoutAnimation.create(
300,
LayoutAnimation.Types.linear,
LayoutAnimation.Properties.opacity
)
);
this.setState({numberOfLines: 3, displayElipsis: true});
}
清单 3-10
添加动画
```



### 3.2.6 关键要点

在本节中，我们学习了*布局动画*。它简单且性能良好，但无法处理复合变化。顾名思义，*布局动画*可以自动为下一次由`setState()`触发的布局变化添加动画效果。我们还介绍了调用*布局动画*的几种方式，从最简单的单一方法调用，到可以手动微调参数的更复杂方式。值得再次指出的是，*布局动画*无法处理复杂的动画任务，这类任务应使用后续章节中讨论的更高级技术来解决。

## 3.3 值动画

与影响整个用户界面布局的*布局动画*不同，*值动画*的目标是单个**组件**。要启用*值动画*，需要将**组件**与一个*动画值*（`Animated.Value`）绑定。更具体地说，当*动画值*绑定到指定的**组件属性**后，可以通过`Animated.timing()`或`Animated.spring()`等 API 改变其值来驱动动画。与*布局动画*提供的粗粒度控制相比，*值动画*能够驱动高度复杂和精细的动画行为。

*值动画*可以由原生线程或**JavaScript**线程驱动。从技术上讲，由**JavaScript**驱动的动画较慢，因为它需要**JavaScript**线程的持续参与以及异步线程间调用。原生驱动的动画则没有这些开销，因为计算完全交给原生线程处理，因此在性能上与纯原生动画无异。![](img/510729_1_En_3_Fige_HTML.gif) 由于**JavaScript**线程质量存在不确定性，![](img/510729_1_En_3_Figf_HTML.gif) 我们将重点讨论原生驱动的动画。在生产环境中，仅依赖原生驱动动画也是一种常见做法。

> **注意**
> 尽管性能较低，但**JavaScript**驱动的动画提供了更广泛的**属性**选项供*动画值*绑定。例如，![](img/510729_1_En_3_Figg_HTML.gif) *值动画*在原生层面上的一个限制是，`width`和`height`不能与*动画值*绑定。

接下来，让我们了解相关 API。如前所述，可作为*动画值*的变量应初始化为`Animated.Value()`。代码清单 3-11 声明了一个控制**组件**透明度的*动画值*。

```
let opacity = Animated.Value(0);
```

**代码清单 3-11** `Animated.Value` 示例

**组件**需要先启用动画功能，才能绑定*动画值*。这可以通过`Animated.createAnimatedComponent()`实现。可以猜到，这个方法基于传入的**组件**创建一个**高阶组件**。**React Native**动画已经使用`Animated.createAnimatedComponent()`封装了常见的标准组件，使其可直接使用，例如`View`对应的动画组件`Animated.View`。代码清单 3-12 给出了一个示例。

1. 建议将*动画值*直接作为实例变量而非**状态**。原因将在第 3.3.1.4 节中很快解释。

```
class SomeComponent extends React.Component {
    constructor() {
        this.opacity = Animated.Value(0); // ------------------> 1)
        ...
    }
    render() {
        return (
            <Animated.View style={{opacity: this.opacity}} />
        );
    }
}
```

**代码清单 3-12** `Animated.Value` 和 `Animated.View`

之后，可以通过多种方式改变该值来实现动画效果。

### 3.3.1 驱动动画

#### 3.3.1.1 `Animated.timing()`

`Animated.timing()`是启动*值动画*最直接的方式。它的第一个参数是*动画值*，第二个参数是一个配置对象，用于控制动画速度和样式。

`Animated.timing()`创建的是一个可操作对象，该对象通过调用`start()`来启动定义的动画。`start()`接受一个回调参数，该回调将在动画完成后被调用。![](img/510729_1_En_3_Figh_HTML.gif) 通常，此回调用于调用`setState()`以将布局过渡到动画后的下一个稳定状态。![](img/510729_1_En_3_Figi_HTML.gif) 一般来说，请避免在此回调中锁定/解锁触摸操作，因为流畅的用户交互应始终保持无锁状态。代码清单 3-13 展示了`Animated.timing()`的典型调用方式。

1. **组件**在 300 毫秒内淡入（透明度：1）。
2. `useNativeDrive`表示这是一个原生驱动的动画计算。如前所述，本书中我们始终将其设置为`true`。

```
Animated.timing(this.opacity, {
    toValue: 1,
    duration: 300, ------------------------------------------> 1)
    useNativeDrive: true, -----------------------------------> 2)
}).start(() => {
    this.setState({
        done: true
    })
});
```

**代码清单 3-13** `Animated.timing()`

`Animated.timing()`还提供了其他配置，例如缓动和延迟。当我们需要调整这些参数以达到期望效果时，[easings.net](http://easings.net/)是一个很好的参考资源。

#### 3.3.1.2 `Animated.spring()`

`Animated.spring()`用于启动弹跳动画。使用`Animated.spring()`时，我们无需在动画配置中提供持续时间（代码清单 3-14）。

```
Animated.spring(this.opacity, {
    toValue: 1,
    useNativeDrive: true
}).start();
```

**代码清单 3-14** `Animated.spring()`

`Animated.spring()`提供的配置包括`damping`、`friction`、`overshootClamping`等。同样，我们通过`useNativeDrive: true`启用原生驱动动画。

#### 3.3.1.3 动画组合

除了前面讨论的方法，我们还可以将多个动画组合在一起。相关 API 如下：

1. `Animated.parallel()` 组合多个使用`Animated.timing()`或`Animated.spring()`创建的动画对象，并通过`start()`同时启动它们。
2. 同样，`Animated.sequence()` 接收多个动画对象，但按顺序逐个启动。此方法只有在前一个动画完成后才会启动下一个动画。
3. `Animated.stagger()` 也按顺序启动多个动画。但是，此方法不会等待前一个动画完成再启动下一个动画，而是等待一个间隔时间后按顺序逐一启动它们。
4. `loop()` 接收一个使用`Animated.timing()`或`Animated.spring()`创建的动画对象，并反复播放它。
5. 所有动画对象都可以通过`stop()`取消。我们可以将上述方法（包括`Animated.timing()`和`Animated.spring()`）返回的动画对象保存为实例变量，并在适当时机调用其`stop()`方法。



### `setValue()`

*动画值*可以通过直接调用`setValue()`进行更新，例如 `this.opacity.setValue(100)`。赋予`setValue()`的值会在用户界面上更新，但这会产生突变而非动画效果。因此，与`setState()`类似，该方法用于将**组件**过渡到下一个稳定状态，通常是在动画转换完成后。![](img/510729_1_En_3_Figj_HTML.gif) 然而，你也可以非常快速地调用此方法（例如在手势回调中）来模拟动画。如前所述，由于在**JavaScript**层面必然导致低质量的动画效果（即掉帧、抖动），绝不推荐这样做。

此外，`setValue()`使用的是直接的*JavaScript 到原生*通信通道，该通道与常规的**React**渲染和布局流程分离。因此，它比`setState()`发出的常规更新更快。为了体现这一区别，![](img/510729_1_En_3_Figk_HTML.gif) 如前所述，对于*动画值*，使用实例变量比使用**状态**更受青睐。也就是说，你可以将*动画值*存储在任何你认为合理的地方。![](img/510729_1_En_3_Figl_HTML.gif) 为了获得更好的性能，当我们希望退出关联动画时，请始终依赖`setValue()`来更新动画值。

### 3.3.2 绑定动画值

#### `transform` `props.style`

`transform`是另一个常用的`props.style`。我们可以使用`transform`来对**组件**的形状、大小或位置进行动画处理。![](img/510729_1_En_3_Figm_HTML.gif) 值得注意的是，使用`transform`进行的变化不遵循**flex**布局。![](img/510729_1_En_3_Fign_HTML.gif) 因此，在某些情况下，我们可能需要并行添加额外的*布局动画*来适应**组件**的大小或位置，以使整体布局有序。

`transform`接受一个对象数组。数组的每个元素使用一个预定义的字符串作为键，并表示一个*变换属性*。通常，将*动画值*设置为相应的值以使这些属性可动画化。不过，我们也可以使用普通的**状态**甚至`const`变量作为这些值。

![](img/510729_1_En_3_Figo_HTML.gif) **锚点**是变换动画中一个重要但未文档化的属性。如图 3-2 所示，**锚点**是动画应执行的枢轴点。例如，`scaleX`和`scaleY`分别表示**组件**应沿 X 轴和 Y 轴扩展。**组件**应从哪个原点扩展则由**锚点**定义。

**图 3-2** 变换动画的锚点

![](img/510729_1_En_3_Fig2_HTML.png)

![](img/510729_1_En_3_Figp_HTML.gif) 在**React Native**中，锚点的位置是未文档化且模糊的，尽管是可预测的。锚点的位置并非通过显式参数确定，而是由动画中的**组件**如何附加到其**容器**来隐含决定。例如，**容器**中的 `justifyContent: 'center', alignItems: 'center'` 将锚点置于动画中心，而`justifyContent: 'flex-start', alignItems: 'flex-start'`则将**锚点**置于左上角。

`transform`常用的属性如下所示：

1.  `scaleX` 和 `scaleY`：如前所述，`width`和`height`在原生级动画中不可用。因此，通常使用`scaleX`和`scaleY`来达到类似效果。

2.  `translateX` 和 `translateY`：这两个属性定义了**组件**位置的变化。

3.  `rotateX`、`rotateY` 和 `rotateZ`：这些属性定义了**组件**翻转的角度。

我们很快将在案例研究部分（第 3.3.8 节）看到如何使用`transform`来实现旋转动画。接下来，我们开始第一次实践。

#### 值插值

有时，*动画值*无法直接映射到`transform`。这时就需要用到*值插值*。例如，`rotateZ`属性接受一个字符串，该字符串不能由*动画值*直接表示。因此，常见的做法是使用一个整数作为*动画值*，然后将其插值到目标字符串值。清单 3-15 展示了从整数动画值到旋转角度的插值。

```
this.rotate = new Animated.Value(0);
...
this.rotate.interpolate({
inputRange: [0, 1],
outputRange: ['0deg', '360deg']
})
```

**清单 3-15** 值插值

我们很快将在第 3.3.8 节实现需要`rotateZ`属性的加载指示器时使用此技术。

#### 值计算

有时，单独一个*动画值*无法表示目标的`transform`。相反，该属性可能需要由两个或更多*动画值*组合计算得出。正如我们将在第 3.4.2 节看到的，加载指示器的透明度取决于两个*动画值*：第一个用于表示用户是否正在拖拽，第二个表示滚动视图的当前位置。

这时就需要用到*值计算*。**React Native**提供了许多函数来计算*动画值*，例如`Animated.add()`。这些方法的返回值也是*动画值*；因此，这些方法可以以级联方式调用。请参见清单 3-16 中的示例。

```
Animated.add(new Animated.Value(6 / 7),
Animated.multiply(
new Animated.Value(1 / 7),
Animated.add(
Animated.subtract(
this.pivotValue,
new Animated.Value((someVal - 1) * someVal2)
).interpolate({
inputRange: [-bound, -threshold, 0, threshold, bound],
outputRange: [1, -threshold, 0, threshold, 1]
}),
new Animated.Value(threshold)
)
)
)
```

**清单 3-16** 动画值计算的级联调用

> **注**：上述代码仅为展示*动画值*计算的级联调用形式，无任何实际意义。

在清单 3-17 中，我们列出了值计算方法。

```
Animated.add()
Animated.subtract()
Animated.divide()
Animated.multiply()
Animated.modulo()
Animated.diffClamp()
```

**清单 3-17** 动画值计算方法

> **注**：对这些计算方法的合理性提出质疑是合理的。既然*动画值*本质上是普通数字，为什么还需要方法来计算它们的结果？要回答这个问题，重要的是要理解这些方法并非用于计算*动画值*；相反，它们用于以声明式方式表达一个枢轴*动画值*与目标*变换属性*之间的关系。我们将在第 3.4.1 节看到这一技术是如何实际运用的。

声明式并非万能灵药。它存在可调试性的问题。我们为何首先需要声明式动画的更深刻原因，以及值计算的底层机制，将在第 6 章讨论。



### 3.3.3 案例研究 1：图片加载的淡入动画

*Manyface* 中的信息流图片是从网络加载的，但图片加载时会出现突然弹出的现象，显得很突兀（图 3-3）。具体需求如下：

![图 3-3 图片加载前后的效果](img/510729_1_En_3_Fig3_HTML.jpg)

1.  为信息流图片添加加载动画。
2.  在图片加载完成前，显示浅灰色背景作为占位符，使加载过程更平滑。

首先，我们实现 `LoomingImage` 组件（代码清单 3-18）。

1.  如前所述，`this.opacity` 被初始化为一个 `Animated.Value`。
2.  我们需要使用 `Image` 的 `Animated` 版本；否则，我们应用的动画将不会生效。上一步创建的*动画值*被绑定到 `Animated.Image` 的 `opacity` 属性上。
3.  `onLoad` 是 `Image` 提供的一个回调属性，用于指示 `Image` 加载完成。我们利用此属性将 `this.opacity` 动画过渡到 `1`，从而使 `Image` 可见。
4.  我们在全文中都强调性能；因此，此处设置 `useNativeDriver: true` 正是出于此目的。
5.  使用附加了透明度属性的 `Animated.Image` 来实现加载动画（需求 2）。
6.  最后但同样重要的是，我们设计 `LoomingImage` 时使其尽可能兼容 `Image`；可能包含布局信息的 `props.styles` 被传递给容器，而 `source` 属性则被传递给 `Image`。稍后我们将看到此设计的好处。

```javascript
class LoomingImage extends React.Component {
constructor() {
super();
this.opacity = new Animated.Value(0); // --------------> 1)
}
render() {
return (
 6)
}, {
backgroundColor: 'lightgrey' // -------------------> 5)
}]}>
 2)
style={{
width: '100%',
height: '100%',
opacity: this.opacity // ----------------------> 2)
}}
source={this.props.source} // -------------------> 6)
onLoad={this.onLoad.bind(this)} // --------------> 3)
/>

);
}
onLoad() { // -------------------------------------------> 3)
Animated.timing(this.opacity, {
toValue: 1,
duration: 300,
useNativeDriver: true // ----------------------------> 4)
}).start();
}
}
export default LoomingImage;
```

然后，我们用 `LoomingImage` 替换各处使用的普通 `Image` 组件。首先是 `Feed` 中的 `Image`（代码清单 3-19 到 3-21）。

```javascript
class Feed3x3 extends React.Component {
render() {
return (

{this.props.item.feed.images.slice(0, 9).map(e =>

1)
style={styles.imagePost}
source={{uri: e}}
/>

)}

)
}
}
```

```javascript
class Feed2x2 extends React.Component {
render() {
return (

{this.props.item.feed.images.slice(0, 4).map(e =>

1)
style={styles.imagePost}
source={{uri: e}}
/>

)}

)
}
}
```

```javascript
class Feed extends React.Component {
render() {
return (

1)
style={styles.imagePost}
source={{uri: this.props.item.feed.images[0]}}
/>

)
}
}
```

`withMetaAndControls` 中的头像也使用了 `Image`。我们只需将 `Image` 替换为 `LoomingImage` 即可。为了简洁起见，此处省略了辅助组件和部分代码（代码清单 3-22）。

1.  我们在设计 `LoomingImage` 时考虑到了兼容性；因此，在重构中，我们只需替换组件名称，其余属性保持不变。这使得类似的重构任务更不容易出错。在第 6 章中，我们将讨论设计自定义组件时更通用、更具可操作性的原则。

```javascript
export default function withMetaAndControls(Feed) {
return class extends React.Component {
render() {
return (

1)
style={styles.avatar}
source={{
uri: this.props.item.meta.avatarUri
}}
/>

{this.props.item.meta.name}

{this.props.item.meta.date}

...

)
}
}
}
```



### 3.3.4 案例研究 2，加载指示器

在应用启动或加载额外资源时，加载指示器可用于多种场景。尽管 React Native 提供了默认的加载指示器，但我们需要一个更贴合 `Manyface` 风格的定制化版本。具体来说，我们需要三种加载指示器：

1.  旋转的四分之一圆：当单个 UI 元素加载时间较长时（例如视频），它可作为占位视图的一部分。在本节中，我们将把该加载指示器应用于图片。此变体与默认加载指示器最为相似。

2.  旋转的信封：这个特殊的加载指示器将用于下拉加载动画。

3.  任意大小的骨架屏：当一个视图（例如 `Image`）正在加载时，此加载指示器本身作为占位符使用。与加载指示器不同，这种加载样式应用于整个页面，以使整体加载体验更为完整。我们还需要一个微弱的闪烁动画，以确保用户知晓应用并未冻结。

注意

本练习中实现的某些组件不会立即投入使用。例如，旋转圆环主要在加载资源需要较长时间时才有用，比如视频；骨架屏通常需要在启动过程中使用，此时关键逻辑路径正被网络请求或其他启动步骤阻塞。本节实现的加载指示器的实际应用将在第 5 章讨论。

首先，我们实现最简单的变体——旋转的四分之一圆（列表 3-23）。

1.  我们初始化一个*动画值* `this.rotate`，并将其设置为以一秒为周期从零循环到一。请注意，我们设置了 `easing` 为 `Easing.linear`（默认值 `Easing.inOut` 在循环中使用时会产生跳跃感），以实现均匀的动画过渡。同样，我们将 `useNativeDriver` 设置为 `true` 以提升性能。

2.  我们没有直接使用 `react-native-vector-icon` 中的 `Icon`，而是创建了一个高阶组件（HOC），通过 `Animated.createAnimatedComponent` 使其支持动画。这样，设置在 `props.style` 中的 `transform` 属性才能生效。

3.  本节的主角登场了——`transform + interpolate()`。`interpolate()` 以一个*动画值*范围作为输入，并输出 `transform` 属性可接受的值范围。

4.  我们暴露两个属性作为此组件的接口，以便用户可以进一步定制：`size` 和 `color`。

5.  最后，我们应用另一层组件作为稳定器。此组件成为容器，因此它也能接受用户可能希望通过 `{...this.props.style}` 传递的布局信息。

```
import Icon from 'react-native-vector-icons/MaterialCommunityIcons';
const AnimatedIcon = Animated.createAnimatedComponent(Icon); // 2)
class RotatingCircle extends React.Component {
constructor() {
super();
this.rotate = new Animated.Value(0); // ---------------> 1)
}
componentDidMount() {
Animated.loop( // -------------------------------------> 1)
Animated.timing(this.rotate, {
toValue: 1,
duration: 1000,
easing: Easing.linear, // -------------------------> 1)
useNativeDriver: true // --------------------------> 1)
})
).start();
}
render() {
const size = this.props.size ?? 58;
const color = this.props.color ?? 'white';
return (
 5)
]}>
 2)
style={{
transform: [{rotateZ: this.rotate.interpolate({ // 3)
inputRange: [0, 1],
outputRange: ['0deg', '360deg']
})}]
}}
name={'loading'}
color={color} // --------------------------------> 4)
size={size} // ----------------------------------> 4)
/>
)
}
}
const styles = StyleSheet.create({
stablizer: { // -----------------------------------------> 5)
justifyContent: 'center',
alignItems: 'center'
},
});
export default RotatingCircle;
列表 3-23
加载指示器 – RotatingCircle
```

现在，我们可以将 `RotatingCircle` 作为 `LoomingImage` 的一部分来应用（列表 3-24）。

1.  我们使用 `position: 'absolute'` 放置一个覆盖层，用以承载加载指示器。

2.  将 `Image` 放在加载指示器之后，以确保渲染时图片位于其上方。

3.  当图形加载完成后，我们通过将状态（即 `loaded`）连同动画一起转发到下一阶段，从而完全移除加载指示器。

```
import RotatingCircle from './loadingIndicators/RotatingCircle'
class LoomingImage extends React.Component {
constructor() {
super();
this.opacity = new Animated.Value(0);
this.state = {loaded: false}; // ----------------------> 3)
}
render() {
return (

{this.state.loaded === false && // ----------------> 3}

}
 2)
style={{
width: '100%',
height: '100%',
opacity: this.opacity
}}
source={this.props.source}
onLoad={this.onLoad.bind(this)}
/>
);
}
onLoad() {
this.setState({loaded: true}); // ----------------------> 3)
Animated.timing(this.opacity, {
toValue: 1,
duration: 300,
useNativeDriver: true
}).start();
}
}
const backgroundColor = 'lightgrey';
const styles = StyleSheet.create({
overlay: { // -------------------------------------------> 1)
backgroundColor,
justifyContent: 'center',
alignItems: 'center',
position: 'absolute',
left: 0,
right: 0,
top: 0,
bottom: 0,
},
});
列表 3-24
带有加载指示器的 LoomingImage
```

接下来，我们使用类似 `RotatingCircle` 的技术来实现旋转的信封（列表 3-25）。

1.  此实现与 `RotatingCircle` 类似，区别在于：(a) 旋转是以 Y 轴为轴心而非 Z 轴；(b) 使用了信封图标。

注意

![](img/510729_1_En_3_Figs_HTML.gif) 既然两个组件如此相似，为什么不将旋转逻辑合并到一个通用的组件中？这是为了避免过度抽象。过度抽象可能导致代码库僵化，因为一处改动可能潜在地影响到其他地方。此外，你还需要测试与当前改动完全无关的特性。因此，适量的冗余可以使软件项目更灵活，从而更易于扩展。

```
import Icon from 'react-native-vector-icons/MaterialCommunityIcons';
const AnimatedIcon = Animated.createAnimatedComponent(Icon);
class SpinningEnvelope extends React.Component {
constructor() {
super();
this.rotate = new Animated.Value(0);
}
componentDidMount() {
Animated.loop(
Animated.timing(this.rotate, {
toValue: 1,
duration: 2000,
easing: Easing.linear,
useNativeDriver: true
})
).start();
}
render() {
const size = this.props.size ?? 58;
const color = this.props.color ?? 'white';
return (

1b)
color={color}
size={size}
/>
)
}
}
const styles = StyleSheet.create({
stablizer: {
justifyContent: 'center',
alignItems: 'center'
},
});
export default SpinningEnvelope;
列表 3-25
加载指示器 – SpinningEnvelope
```



## 骨架视图实现

最后，让我们开始实现骨架视图（图 3-4）。在实现时，人们很容易倾向于实现一个通用的`component`，它可以神奇地将任何布局转换为指定的动画骨架视图。然而，这个想法听起来不错，但并不实用。更具体地说，既不可能推导出一个`component`的完整布局，也无法协调可能分散在视图层次结构中的占位符`components`之间的动画。所以这次，我们再次抑制住设计一个辉煌的高级抽象的冲动，而是选择一种临时的、脚踏实地的实现方式（代码清单 3-26）。

**图 3-4** 骨架视图

> **注意**  
> 骨架视图的总体思路是让用户了解视图在完全加载后的样子。骨架视图中的块并非一对一的占位符，因此它们的位置不需要精确。相反，制作真实 UI 元素的精确占位符有时会产生奇怪的视觉效果。这也是从普通`component`布局推导骨架视图在实践中不可行的另一个原因。

1.  我们使用`Animated.loop()`来重复移动`this.lightPos`，该值决定了光线反射的位置。
2.  我们在此省略了`FakeFeed`的代码，因为它是一个与`Feed`类似的纯 Flexbox 布局。
3.  同样，我们将`this.lightPos`附加到一个`Animated.View`上，以使该位置可动画化。

```javascript
class Skeleton extends React.Component {
  constructor() {
    super();
    this.lightPos = new Animated.Value(0); // -------------> 1)
  }
  
  componentDidMount() {
    Animated.loop( // -------------------------------------> 1)
      Animated.timing(
        this.lightPos, {
          toValue: -Dimensions.get('window').width,
          duration: 1200,
          delay: 500,
          easing: Easing.linear,
          useNativeDriver: true
        }
      )
    ).start();
  }
  
  render() {
    return (
      // ------------------------------------> 2)
      <Animated.View style={[
        styles.light,
        {
          // 3)
          right: -50,
          width: 30,
          transform: [
            {translateX: this.lightPos},
          ],
        }
      ]}/>
    );
  }
}

const styles = StyleSheet.create({
  light: {
    position: 'absolute',
    top: 0,
    right: 0,
    width: 60,
    opacity: 0.3,
    height: 1500,
    backgroundColor: 'white',
    transform: [
      {translateX: this.lightPos},
    ],
  },
});

export default Skeleton;
```

**代码清单 3-26** 一个骨架视图

### 3.3.5 关键要点

我们研究了如何使用动画值创建各种类型的动画。首先，我们介绍了`timing()`和`spring()`，以方便针对特定`components`进行动画制作。然后，我们学习了如何使用动画编排技术将这些动画串行或并行地组合起来。我们还解释了为什么在涉及*动画值*时，`setValue()`比`setState()`更高效，并提供了使用它的一般实践指南。最后，我们涵盖了*值变换*的基础知识，它与值的*插值与计算*相结合，可用于表达用户手势与视觉结果之间非常复杂的关系。当我们使用*原生事件*实现*手势驱动动画*时，这项技术将特别有用。

我们专门用两个动手实践的章节，为*Manyface*实现了四个`components`，以便更全面地覆盖*动画值*用法的各个方面。其中一些已直接用于改善*Manyface*的用户体验。其余的将在时机成熟时最终集成。

在本节中，我们始终使用原生驱动的动画，以保持所有应用动画的质量水准。在真实项目中，这也是一个推荐的实践方法。

## 3.4 手势驱动动画

这是最难的一种动画类型，它使移动端体验变得独特。基本上，我们需要模拟现实世界中的物体，这些物体不仅对用户的触摸做出实时响应，还展示出阻力、质量和惯性等属性。目标是符合用户潜意识中对物理规律的期望，以避免我们不想分散的注意力。

> *我曾以为梦境空间主要关乎视觉，但其实更关乎感觉。*
> 
> ——《盗梦空间》

一般来说，*手势驱动动画*包含两个部分，对应于手势的两个阶段：(1) 手势动画和 (2) 释放动画。手势动画逐帧反映用户手势的当前位置。例如，一个平移动画应该能够使 UI 元素跟随用户的手指移动，并在用户释放手势时执行一个收尾动画。我们通常将在手势动画期间处于过渡阶段的用户界面称为过渡界面，而在释放动画完成后处于稳定阶段的用户界面称为稳定界面。释放动画应考虑滑动手势的当前速度。此外，当用户改变主意时，它应该是可重定向的。因此，释放动画作为这两个阶段之间的关键环节，至关重要且实现困难。幸运的是，***React Native*** 为我们提供了正确的工具——`ScrollView`，使整个过渡过程显得自然。

> **注意**  
> 我们并不将所有由用户手势触发的动画都归类为*手势驱动动画*。当由简单手势（如点击）触发时，涉及的仅仅是回放动画，可以使用*值动画*或*布局动画*来实现。这种类型的动画没有过渡状态，也不应该是可重定向的。

如前所述，释放动画会引导至下一个稳定阶段。因此，我们还需要一个阈值来确定下一个状态是什么：是前进还是回退。这个阈值是使手势过渡可重定向的关键。

从技术上讲，***React Native*** 提供了两种方式来执行*手势驱动动画*：*手势响应系统*和`ScrollView`。*手势响应系统*依赖于 ***JavaScript*** 线程，并且仅在确定手势后适用于回放动画。另一个常见选项由第三方库 *react-native-gesture-handler* 提供，它支持用于手势动画的*原生事件*（第 3.4.1 节）。然而，用它来实现释放动画会带来微妙的性能开销，目光敏锐的用户可能会察觉到。

> **注意**  
> *react-navigation* 是依赖 *react-native-gesture-handler* 的主流第三方库之一。由于 *react-native-gesture-handler* 仅负责手势动画，释放动画需要在 ***JavaScript*** 中（使用值动画）单独实现。尽管这两种动画都使用原生驱动并且性能良好，但我们需要将当前速度从原生侧传递到 ***JavaScript*** 线程。这种通信会在手势体验过程中产生一个非常微妙的停顿。

`ScrollView`，虽然听起来与动画无关，但在移动生态系统中，它是实现在各种场景下流畅的基于手势的体验的关键`components`之一。为了更好地理解原因，请继续阅读。


好的，作为一名高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。

译文如下：


### 3.4.1 原生事件

*原生事件*是为高性能*手势驱动动画*而设计的。为了启用纯原生的动画效果，这些事件首先以*动画值*的形式绑定到某个组件（*事件源*）上，例如 `ScrollView`。然后，从*动画值*派生出一个*值计算*（章节 3.3.2.3），用于定义动画行为，该行为随后可在原生层执行。*值计算*有效地形成了一个原生到原生的通信通道，我们将在第 6 章讨论。最后，位于通信通道另一端的（一个或多个）是*事件接收器*，它们是接受计算结果作为属性的组件。

理想情况下，手势动画必须完全卸载到原生层，才能达到可接受的帧率。其原理与*值动画*类似。由于*手势驱动动画*的高性能要求，*基于 JavaScript 的动画*无法胜任此类任务。如前所述，瓶颈在于线程间的异步通信机制。

由于在整个动画过程中应完全排除*JavaScript* 线程，因此*原生事件*的输出被设置为单个*动画值*，并且不会附加任何逻辑（或回调）。如前所述，由于此值无法直接使用，因此需要*值计算*和*插值*。更具体地说，*值插值与计算*通过声明*动画值*与目标 `transform` 之间的关系来定义动画行为。在一次性完整定义动画行为后，*React Native* 运行时便能够在原生层纯粹地执行动画。

### 3.4.2 案例研究：下拉加载体验

这次，我们将实现另一个涉及*手势驱动动画*的功能——下拉加载效果。现阶段，我们只实现下拉的动画效果，该效果将在第 5 章中用于实际内容的网络加载。让我们先看看需求：

1.  当用户下拉列表时，一个加载指示器（我们在章节 3.3.8 中实现的 `SpinningEnvelope`）会出现在顶部的空白区域。
2.  加载指示器的不透明度由下拉手势的位置决定，即用户下拉列表越多，加载指示器越不透明。
3.  当用户释放手势且当前位置未超过阈值时，列表回弹到起始位置。
4.  当用户释放手势且手势位置超过阈值时，列表开始回弹，并在某个位置锁定一秒钟，然后列表回弹到起始位置。
5.  当用户正在下拉时，我们希望最大不透明度为 50%。
6.  当用户释放手势时，我们希望在第 4 阶段不透明度为 100%，并在列表回弹期间逐渐淡出。

图 3-5 展示了其效果。

![](img/510729_1_En_3_Fig5_HTML.jpg)

图 3-5

下拉加载

代码清单 3-27 是调整 `Moment` 组件的代码片段。虽然结构上与旧的 `Moment` 相同，但添加了大量代码来实现下拉加载体验。这也暗示了实现适当的*手势驱动动画*需要付出多少努力。

1.  首先，我们将*动画值*绑定到 `FlatList` 的滚动位置。为了在原生级别启用绑定（`useNativeDriver: true`），我们需要使用 `Animated.FlatList` 而不是普通的 `FlatList`。
2.  这是核心逻辑，它将枢轴*动画值*转换为目标 `transform` **props.style**。我们使用两个标志来指示列表的当前状态：正在被拖动或正在自动滚动。(a) 我们使用 `Animated.multiply()` 来模拟“AND”运算符，因此当用户正在拖动（`this.userPulling`）时，我们使用 0 到 0.5 作为不透明度范围。(b) 同样，在用户释放手势（`this.autoScrolling`）后，我们使用 0 到 1 作为不透明度范围。这里再次使用 `Animated.multiply()` 来模拟“AND”运算符。最后，使用 `Animated.add()` 来模拟“OR”运算符，因为在任何给定时间，只有一个标志为 `true`。
3.  之前计算出的不透明度值被附加到 `LoomingSpinningEnvelope` 上。值得注意的是，虽然 `SpinningEnvelope` 包含动画效果，但其本身并不可动画化。因此，我们需要使用 `createAnimatedComponent` 来启用动画。
4.  我们在相应的事件中更新前面的标志，即用户开始拖动（`beginDrag`）、用户结束拖动（`endDrag`）以及 `FlatList` 回弹之后（`onReset`）。
5.  在用户结束拖动后，我们还希望 (a) 停留在一个位置一秒钟，(b) 回弹到起始位置，(c) 在列表回弹后，重置指示加载正在进行的状态（`loading`）。
6.  最后，我们在顶部留出一些空间来放置加载指示器。

```javascript
...
const LoomingSpinningEnvelope = Animated.createAnimatedComponent(SpinningEnvelope); // ------> 3)
...
class Moment extends React.Component {
constructor() {
super();
this.pullDownPos = new Animated.Value(0);
this.autoScrolling= new Animated.Value(0);
this.userPulling = new Animated.Value(0);
this.scrollViewRef = undefined;
this.state = {
loading: false,
}
}
renderItem(entry) {
return (

);
}
beginDrag() { // ----------------------------------------> 4)
this.userPulling.setValue(1);
this.autoScrolling.setValue(0);
}
endDrag(evt) { // ---------------------------------------> 4)
this.userPulling.setValue(0);
this.autoScrolling.setValue(1);
const y = evt.nativeEvent.contentOffset.y;
if (y  5)
this.setState({loading: true});
setTimeout(() => {
this.scrollViewRef.scrollToIndex({ // ------------> 5b)
index: 0,
animated: true
});
}, 1000); // ---------------------------------------> 5a)
}
}
onReset(evt) { // ---------------------------------------> 4)
if (evt.nativeEvent.contentOffset.y === 0) {
this.userPulling.setValue(0);
this.autoScrolling.setValue(0);
if (this.state.loading) {
this.setState({loading: false}); // --------------> 5c)
}
}
}
getScrollViewRef(ref) {
this.scrollViewRef = ref;
}
render() {
return (

1)
data={data}
renderItem={this.renderItem.bind(this)}
contentInset={{ // ------------------------------> 3)
top: this.state.loading ? 5: 0
}}
onScroll={ // -----------------------------------> 1)
Animated.event([{
nativeEvent: {
contentOffset: { y: this.pullDownPos } }
}], { useNativeDriver: true })
}
onScrollBeginDrag={this.beginDrag.bind(this)}
onScrollEndDrag={this.endDrag.bind(this)}
ref={this.getScrollViewRef.bind(this)}
onMomentumScrollEnd={this.onReset.bind(this)}
/>
 // ------------------> 6)
 3)
color={'#6291f0'}
size={45}
style={{
opacity:
Animated.add( // --------------------------> 2)
Animated.multiply( // ------------------> 2a)
this.userPulling,
this.pullDownPos.interpolate({
inputRange: [-loadingIndicatorOffset, 0],
outputRange: [0.5, 0]
})
),
Animated.multiply( // ------------------> 2b)
this.autoScrolling,
this.pullDownPos.interpolate({
inputRange: [-loadingIndicatorOffset, 0],
outputRange: [1, 0]
})
),
)
}}
/>

);
}
};
const loadingIndicatorOffset = 50;
const styles = StyleSheet.create({ // ---------------------> 6)
overlay: {
position: 'absolute',
top: 0,
left: 0,
width: '100%',
height: loadingIndicatorOffset,
justifyContent: 'center',
alignItems: 'center',
},
});
//export default Moment;
export default withErrorBoundary(Moment, ErrorPage, undefined);
代码清单 3-27
Moment
```



### 3.4.3 关键要点

在本节中，我们通过将*数值动画*与*原生事件*相结合，进一步深入探讨了*原生驱动动画*。这最终实现了*手势驱动动画*。要实现本节的任务，*原生驱动动画*变得更加关键，因为*手势驱动动画*对性能有极高的要求。我们还研究了为何在实践中会使用*动画插值与计算*技术，以及如何在实际操作中运用这些技巧。

就 *Manyface* 而言，我们为`Moment`实现了下拉加载效果，并使用了前几节开发的`SpinningEnvelope`组件。在这个案例研究中，我们将*手势驱动动画*的技术付诸实践。

## 3.5 本章小结

在本章中，我们全面了解了***React Native*** 提供的动画功能。特别地，我们仅使用了*原生驱动动画*来维持高质量标准。不过，如果质量的妥协是可以接受的（例如在原型阶段），那么***JavaScript**驱动动画*也可以以非常相似的方式使用——我们只需要在某些情况下将`useNativeDriver`设置为`false`。

在实践选择上，我们使用了实用的动画效果而非花哨的效果，并且始终强调性能。我们还深入研究了实际产品经理可能提出的详细需求，并运用所学的***React Native*** 动画技术出色地满足了这些需求。最终，我们将 *Manyface* 的体验提升到了一个新的水平。

本章并未涵盖***React Native*** 生态系统中的所有动画选项。例如，*lottie-react-native* 将现有的 ***iOS*** 和 ***Android*** 的 *Lottie* 功能引入到 ***React Native*** 中，该功能提供可控的、预定义的动画。*react-native-reanimated* 和 *react-native-gesture-handler* 通过广泛利用*原生事件*，改进了现有的***React Native*** 动画和*手势响应系统*。更多信息请参阅它们各自的 GitHub 页面。

要再三强调的是，性能在动画中至关重要。尽管我们介绍了一些利用***React Native*** 动画的技巧，但理解`useNativeDriver`和*原生事件*的底层机制将大有裨益，尤其是在您想要创建自定义的高性能可动画化`component`时。为此，我们将在第 6 章中分析原生级动画的机制及其对性能的影响。

