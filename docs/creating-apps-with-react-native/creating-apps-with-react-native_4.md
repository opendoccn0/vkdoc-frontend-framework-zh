# 2. React 基础

`React` 建立在非常少的理论概念之上，我们在上一章中已经涵盖了几乎所有内容。然而，要完成实际工作，我们需要了解细致的技术细节、各种框架特性以及实用的工厂技巧。其中一些是清晰、抽象性强的原则，不仅适用于基于 `React` 的应用，还可以应用于编程世界的其他任何地方；而另一些则是未公开的 Konami 代码。

从本章开始，我们将学习这些技巧，无论是文档完善的还是未公开的。本章将继续聚焦于 `React` 部分；因此，它将侧重于实践中的用户界面。在本章结束时，我们将完成 `Manyface` 当前屏幕的基本界面。



## Flexbox 实用指南

基本上，`flexbox` 用于帮助将一组 `components` 排列在一个表示矩形区域（或盒子）的 `container` 内。对于每个盒子，`style` 的 `flexDirection` 是通用指导，表明 `children` 应该水平流动（`'row'`）还是垂直流动（`'column'`）。然后，我们可以使用 `justifyContent` 和 `alignItems` 等 `styles` 来布局这些 `children`。类似地，这些具有不同布局设置的盒子依次组合起来填充更大的盒子，最终填满整个屏幕。

最常用的两种布局 `styles` 是 `justifyContent` 和 `alignItems`。此处，`justifyContent` 决定了 `children` 沿上述流动方向（主轴）占据可用空间的顺序，而 `alignItems` 则交叉方向对齐 `children`。例如，组合使用 `flexDirection: 'column'`、`justifyContent: 'flex-start'` 和 `alignItems: 'center'` 来布局 `children`，如图 2-1 所示。

![](img/510729_1_En_2_Fig1_HTML.png)

图 2-1

`justifyContent: 'flex-start'`

如果我们把 `justifyContent` 改为 `'flex-end'`，图 2-2 给出了视觉结果。

![](img/510729_1_En_2_Fig2_HTML.png)

图 2-2

`justifyContent: 'flex-end'`

图 2-3 给出了 `justifyContent` 设置为 `'space-between'` 的结果。

![](img/510729_1_En_2_Fig3_HTML.png)

图 2-3

`justifyContent: 'space-between'`

`alignItems` 是 `justifyContent` 的补充手段。它在主流动方向确定后，在交叉轴上应用对齐方式。由于这种差异，`justifyContent` 的某些值（例如 `'space-between'`）在 `alignItems` 中并不存在。图 2-4 分别展示了在 `flexDirection: 'column'` 和 `flexDirection: 'row'` 下 `alignItems: 'center'` 的效果。

![](img/510729_1_En_2_Fig4_HTML.png)

图 2-4

不同流动方向上的 `alignItem: 'center'`

除了 `'center'` 之外，`alignItems` 另一个常见的值是 `'flex-start'`，如图 2-5 所示。

![](img/510729_1_En_2_Fig5_HTML.png)

图 2-5

不同流动方向上的 `alignItem: 'flex-start'`

最后，图 2-6 展示了 `'flex-end'` 的布局。

![](img/510729_1_En_2_Fig6_HTML.png)

图 2-6

不同流动方向上的 `alignItem: 'flex-end'`

### 组件大小

`component` 的大小由三种方式决定：*固有大小*、*指定大小* 和 *弹性大小*。

*固有大小* 由 `component` 的内容大小决定。例如，一个 `Text` 的*固有大小*由字体大小和文本长度共同决定；一个 `Image` 的*固有大小*则是所使用的图形资源的尺寸。一个更复杂的例子是 `container component`，其*固有大小*是其所有 `children` 的*固有大小*之和，再加上它们之间的间距/外边距。只有当未显式设置大小时，*固有大小*才会生效。

> 注意
>
> ![](img/510729_1_En_2_Figa_HTML.gif) 图像的固有大小仅在它是本地资源并在打包阶段加载时（`source={require('本地目录到资源路径')}`）才能自动推断。当图形从网络加载时，我们必须使用给定的*大小*来表示资源的*固有大小*，因为在大多数情况下，其尺寸应该是固定且已知的。更实用的方法是实现媒体选择以适应各种像素密度。

我们知道，显式设置大小的一种方法是使用 `style.width` 和 `style.height`（第 1.2.3.1 节）。我们可以将这类大小称为*指定大小*。这些 `props` 的值可以是 `points` 中的绝对值，也可以是相对于容器的百分比，例如 `width: '80%'`。`point` 的概念对于非前端背景的开发者来说可能不熟悉。简单来说，`points` 描述了逻辑大小，与像素密度无关。因此，如果两个对象的大小在 `points` 上相同，你会看到它们在手持设备上的大小大致相同。

*弹性大小* 是另一种显式大小。*弹性大小* 通过 `style.flex` 来表示，它决定了相对于同级 `components` 的尺寸比例。换句话说，它决定了容器总空间如何在 `children` 之间分配。图 2-7 展示了三个 `components`（a、b、c）的 `style.flex` 分别设置为 1、1、2 时的效果。

![](img/510729_1_En_2_Fig7_HTML.png)

图 2-7

弹性大小

掌握了前面解释的基础知识后，我们现在能够实现非常复杂的布局。让我们回到 *Manyface* 应用。这次，我们将更认真地对待它，通过构建其核心组件 *Feed*。



### 2.1.2 案例研究：`Feed`

我们首先看一下需求：

1.  我们希望用户头像的缩略图显示在每个`Feed`的左上角，并且图像要有圆角。
2.  我们希望用户昵称位于头像右侧，顶部对齐，并且两者之间有合理的间距。
3.  我们希望时间显示在昵称正下方。它与昵称左对齐，并与缩略图底部对齐。
4.  随后是文本和图像。
5.  如果`Feed`被点赞，我们希望显示点赞数、评论数和分享数。我们还为用户提供控制，以便他们可以点赞、评论或分享`Feed`。在视觉上，我们希望将控制按钮和数字显示在同一行。
6.  最后，`Feed`应能适应任意长度的内容。

图 2-8 展示了最终效果。

![](img/510729_1_En_2_Fig8_HTML.jpg)

**图 2-8** Feed 的视觉表现

我们的第一印象是，这个视图的主要流向是垂直方向。沿着这个方向，我们可以采用自上而下的方法将视图划分为三个主要区域：（1）元数据区域，（2）`Feed`内容区域，以及（3）控制面板区域。现在我们可以分别攻克它们（图 2-9）。

在此阶段，所有资源都是硬编码的。随着项目的推进，它们将被整合到一个模型层中，并最终通过网络获取（第 5 章）。

![](img/510729_1_En_2_Fig9_HTML.png)

**图 2-9** 划分后的设计图

我们先来看元数据区域的代码（代码清单 2-1）。

1.  我们注意到元数据区域的高度可以由图像的高度决定；因此，我们避免显式指定高度，以使此视图更具适应性。
2.  如前所述，只有在使用`require(...)`表达式本地加载图像时，`Image`才能推断其固有尺寸。因此，我们为组件指定了显式尺寸。
3.  创建了一个子容器来为文本提供垂直布局。

> **注意：** `React Native`没有外边距折叠。因此，我们需要在适当时对所有容器显式应用`marginBottom`。

```
...
 // ----------------> 1)
 // -------------------------> 2)
 // ----------------> 3)
{'Marina'}
{'July 17'}

...
metaContainer: { // -------------------------------------> 1)
width: '100%',
flexDirection: 'row',
marginBottom: 20,},
avatar: { // --------------------------------------------> 2)
width: 60,
height: 60,
borderRadius: 5,
marginRight: 20,
},
infoContainer: { // -------------------------------------> 3)
flexDirection: 'column',
justifyContent: 'space-between'
},
userName: {
fontWeight: 'bold',
fontSize: 18,
},
date: {
fontSize: 18,
},
...
```
**代码清单 2-1** 元数据区域

接下来，我们来看相对简单的`Feed`内容区域（代码清单 2-2）。

1.  由于没有像元数据区域（`infoContainer`）那样改变 flex 方向，我们决定不添加容器来包裹`Feed`内容。相反，我们让`Feed`内容沿着主 flex 方向流动。

> **注意：** 更少的组件可以减少内存和 CPU 开销，从长远来看，更少的代码也能为开发者节省时间和精力。这里有一个方法：只在 flex 方向改变时引入新的一层。虽然有一些特殊情况，但这种方法可以让我们有意识地使用更少的层，从而保持警惕。

2.  我们需要应用`marginBottom`来保持布局一致。
3.  `width: '100%'`和`aspectRatio`是应用于`Image`的黄金组合样式。

```
// ----------------------------------------------------> 1)
 // -------------------------> 2)
Meet Joy!

// ----------> 3)
...
textPost: { // ------------------------------------------> 2)
fontSize: 22,
marginBottom: 20,
},
imagePost: { // -----------------------------------------> 3)
width: '100%',
aspectRatio: 4/3,
marginRight: 20,
},
...
```
**代码清单 2-2** Feed 内容区域

我们继续沿着流向方向，分析控制面板的布局（代码清单 2-3）。

1.  我们遇到了另一个 flex 方向的改变。因此，我们在这里添加了另一个容器。
2.  通过分析视觉需求，我们很容易想用两个容器将控制面板分成两个主要部分，就像这样：

```
...
 // -----------------> 1)
 // ------------------------------------------> 2)
 // -------------------------------------------> 2)
 // -------------------------------------------> 2)
 // -------------------> 2)

...
controlContainer: {
flexDirection: 'row',
justifyContent: 'space-between',
},
...
```
**代码清单 2-3** 控制面板区域

但由于没有 flex 方向的改变，我们找到了一个方法，对各个控制按钮应用 flex，以减少另一层容器。

接着，我们来看一个小部件的实现方式（代码清单 2-4）。

1.  `NumberedWidget` 是 `Widget` 和 `Text` 的组合。我们很快就会看到，对于代码封装和复用来说，组合优于继承（2.2 节）。
2.  `NumberedWidget` 的样式分为两部分。子组件的布局是 `NumberedWidget` 固有的；因此，它被定义为一个常量样式。另一方面，`NumberedWidget` 本身的布局应由其容器定义。因此，传入的样式会按原样展开。
3.  `Widget` 是一个工厂组件，能够按需返回一个`Icon`。

```
...
const widgetTypes = {
LIKE: 'like',
COMMENT: 'commnet',
SHARE: 'share',
MORE: 'more',
}
function Widget(props) { // ------------------------------> 3)
let iconName = 'thumb-up-outline';
switch (props.type) {
case widgetTypes.LIKE:
iconName = 'thumb-up-outline';
break;
case widgetTypes.COMMENT:
iconName = 'comment-text-outline';
break;
case widgetTypes.SHARE:
iconName = 'launch';
break;
case widgetTypes.MORE:
iconName = 'dots-horizontal';
break;
}
return (

);
}
function NumberedWidget(props) { // -----------------------> 1)
return (
 // ----> 2)

{props.number}

);
}
...
widget: { // ----------------------------------------------> 2)
flexDirection: 'row',
alignItems: 'center',
justifyContent: 'flex-start',
},
widgetText: {
marginLeft: 3,
fontSize: 16,
color: 'grey',
},
...
```
**代码清单 2-4** 小部件

最后，我们来看一下如何将组件组合起来实现`Feed`（代码清单 2-5）。

```
class Feed extends React.Component {
render() {
return (

{'Marina'}
{'July 17'}

Meet Joy!

)
}
}
```
**代码清单 2-5** Feed

### 2.1.3 关键要点

在本节中，我们学习了 flexbox 的使用方法，即如何进行布局和设置尺寸。然后，我们通过组合`Feed`（`Manyface`核心用户体验的基础构建块）将其付诸实践。本节内容为处理大多数基本布局任务奠定了基础。对于更复杂的场景，我们将在第 6 章学习一些高级布局原则和技巧。什么？你希望拥有一个完整的垂直功能？你会的！请继续阅读。



## 2.2 组合模式与继承、高阶组件

> *我想，如果你唯一的工具是一把锤子，那么你会倾向于把所有东西都当作钉子来对待。*
> 
> ——亚伯拉罕·哈罗德·马斯洛

如果出身于传统的面向对象编程背景，你可能会倾向于使用继承来实现代码复用和逻辑封装。但在采用声明式范式的 ***React*** 中，这并不合适。为了理解原因，让我们更深入地审视工具与对象。

在传统面向对象编程中，类以机械逻辑为中心，所有逻辑和属性都可以被子类直接访问或重写。这使得继承成为代码复用和逻辑封装的有效工具。

另一方面，**组件**以呈现为中心，其中最值得继承的方法可能就是 `render()` 方法。这正是继承显得笨拙的原因。针对**组件**的继承通常有三种选择：完全重写、直接继承、以及在重写的 `render()` 中调用 `super.render()`。我们来逐一分析，理解为何它们都不是最佳方案。

首先，完全重写 `render()` 毫无意义——如果一个**组件**有自己的 `render()` 实现，它最好独立存在，而不是作为某个父类**组件**的子类。此外，完全重写 `render()` 可能会使围绕原始方法构建的所有辅助方法和状态失效。

其次，直接继承 `super.render()` 而不进行重写也非最优，因为子类中引入的任何特殊化（控制父类 `render()` 行为的逻辑）都可以用更简单、更标准的形式——即父类中的 **props**——来实现。

第三，我们还可以重写 `render()` 并调用 `super.render()` 来复用父类的 `render()` 方法。这会导致一种称为代码碎片化的弊端，使 `render()` 方法难以推理，或者说，不具备可扩展性。在处理复杂布局和动画时，确保所有相关元素集中在一个中心位置至关重要。

从更根本的层面来看，继承不适用于**组件**，因为继承链的*特殊化顺序*（在面向对象编程中）与 `render()` 方法中 **JSX** 结构的顺序是相反的。在继承中，类在继承链中位置越靠下，其特殊化程度越高。另一方面，在 **JSX** 结构中，**组件**嵌套得越深，它代表的特征和布局就越特殊或越细致。当两者结合时，它们互不兼容，因为将某个**组件**的子类放入 `render()` 方法中父级**组件**的 **children** 位置，要么不可能实现，要么过于复杂。

因此，基于组合模式的技术——高阶组件 (**HOC**)——更受青睐，用以实现与继承相同的最终效果。**HOC** 就像一个符合前面讨论过的**组件**特殊化顺序的父类。下面是一个典型的 **HOC** 示例。

```javascript
function HOC(Subcomponent) {
  return class extends React.Component {
    constructor(props) {
      super(props);
      ...
    }
    Render() {
      
    }
  }
}
```

接下来，我们看看 **HOC** 在实际项目中是如何应用的。



### 2.2.1 案例研究：多照片动态

这次，我们将增加更多类型的*动态*（图 2-10）。首先来看看需求：

![](img/510729_1_En_2_Fig10_HTML.jpg)

图 2-10 多照片动态

1.  我们允许用户在其一条*动态*中发布多张照片。
2.  如果用户发布超过一张但少于四张照片，我们希望照片以 2 x 2 网格显示。
3.  如果用户发布超过四张但少于九张照片，我们希望照片以 3 x 3 网格显示。

我们可以使用工厂组件（如我们在 1.3.2 节中对 `Widget` 所做的）实现*动态*的三种变体，该组件根据照片数量返回正确的版本。我们很快发现，每个*动态*的控制面板和元数据区域代码都必须重复。此外，其他与动态相关的功能（如评论）也可能出现类似的重复。因此，我们不应采用短期的临时解决方案，而应更进一步，以正确的方式解决问题。

首先，我们需要一个工厂组件来满足新需求（代码清单 2-7）。

1.  该工厂组件仅根据从 `props` 派生的条件返回另一个组件。
2.  它还诚实地传递了所有接收到的 `props`。这是通过展开运算符实现的。

    注意

    ![](img/510729_1_En_2_Fige_HTML.gif) 正如我们在本节开头提到的，为了便于布局（以及很快将在第 3 章中看到的动画），`render()` 方法最好返回一个尽可能不含逻辑的单一 JSX 布局。但有一个例外：当组件作为工厂并原样返回一组同质组件时，像 `if else` 或 `switch case` 这样的逻辑是可以接受的，并且不会给后续的布局和动画工作带来麻烦。

```
export default function FeedFactory(props) { // -----------> 1)
let numOfImages = props.item.feed.images.length;
if (numOfImages > 4 && numOfImages ; // ----------------------> 2)
} else if (numOfImages > 1 && numOfImages ; // ----------------------> 2)
} else if (numOfImages === 1) {
return ; // -------------------------> 2)
}
return ; // ------------------------> 2)
}
代码清单 2-7
Feed 工厂
```

接下来，我们实现高阶组件（HOC），为普通*动态*添加元数据和控制面板（代码清单 2-8）。

1.  HOC 返回传入组件的一个增强类。
2.  我们开始将所有硬编码值替换为适当的 `props`，这些 `props` 可由调用者动态定制。
3.  HOC 负责将 `props` 传递给被包装的目标组件。这是通过展开运算符实现的。

```
export default function withMetaAndControls(Feed) {
return class extends React.Component { // ---------------> 1)
render() {
return (

 2)
}}
/>

{this.props.item.meta.name} // ------------> 2)

{this.props.item.meta.date} // ------------> 2)

 // ----------------------> 3)

 2)
/>
 2)
/>
 2)
/>

)
}
}
}
代码清单 2-8
为动态添加元数据的 HOC
```

接下来，我们实现三种类型的*动态*。代码清单 2-9 展示了原始单张照片*动态*在部分功能被提取到 HOC 后的样子。

1.  这是 HOC 的用法。这里，我们导出 HOC 返回的增强类，而不是*动态*本身。
2.  对数组元素进行无保护访问容易出错。更安全的方法及处理潜在异常的方式将在第 2.4 节介绍。

```
class Feed extends React.Component {
render() {
return (

{ this.props.item.feed.text }

 2)
/>

)
}
}
export default withMetaAndControls(Feed); // --------------> 1)
代码清单 2-9
原始 Feed
```

两种新类型的*动态*的实现方式如代码清单 2-10 和 2-11 所示。

1.  我们使用 `'33%'` 将网格设置为 3 x N。
2.  `slice(0, 9)` 使得网格为 3 x 3。
3.  我们将间距值减小为三，以适应更密集的网格。

1.  我们在容器上使用 `flexWrap: 'wrap'` 来启用网格布局。网格的每一行将包含两个单元格，因为子元素的宽度被设置为容器的 `'50%'`。
2.  我们使用 `map()` 作为 JSX 表达式，将 props 中的图片 URL 转换为网格中的单元格列表。我们还使用 `slice(0, 4)` 确保网格中单元格数量少于四个；因此，行数将始终少于两行。
3.  我们结合使用多种样式来保持单元格之间水平和垂直边距的一致性。首先，我们将图形的宽度设置为 `'100%'`，这将由单元格的 padding（12）进行偏移。然后，相应地给单元格设置相同的边距。
4.  我们将单元格的 `aspectRatio` 设置为与之前相同。
5.  HOC 以与应用于*Feed*相同的方式应用于 `Feed2x2`。

```
class Feed3x3 extends React.Component {
render() {
return (

{ this.props.item.feed.text }

{this.props.item.feed.images.slice(0, 9).map(e =>//> 2)

)}

)
}
}
const styles = StyleSheet.create({
textPost: {
fontSize: 22,
marginBottom: 20,
},
gridContainer: {
flexDirection: 'row',
flexWrap: 'wrap',
},
cell: {
width: '33%', // --------------------------------------> 1)
paddingRight: 3, // ---------------------------------------> 3)
marginBottom: 3,
justifyContent: 'center',
alignItems: 'flex-start'
},
imagePost: {
width: '100%', // -------------------------------------> 3)
aspectRatio: 4/3,
},
});
export default withMetaAndControls(Feed3x3);
代码清单 2-11
Feed3x3
```

```
class Feed2x2 extends React.Component {
render() {
return (

{ this.props.item.feed.text }

 // ------------> 1)
{this.props.item.feed.images.slice(0, 4).map(e =>//> 2)
 // -------------------> 1)
 3)
style={styles.imagePost}
source={{uri: e}}
/>

)}

)
}
}
const styles = StyleSheet.create({
textPost: {
fontSize: 22,
marginBottom: 20,
},
gridContainer: {
flexDirection: 'row',
flexWrap: 'wrap', // ----------------------------------> 1)
},
cell: {
width: '50%', // --------------------------------------> 1)
paddingRight: 12, // ----------------------------------> 3)
marginBottom: 12, // ----------------------------------> 3)
justifyContent: 'center',
alignItems: 'flex-start'
},
imagePost: {
width: '100%', // -------------------------------------> 3)
aspectRatio: 4/3, // ----------------------------------> 4)
},
});
export default withMetaAndControls(Feed2x2); // -----------> 5)
代码清单 2-10
Feed2x2
```

### 2.2.2 关键要点

在本节中，我们学习了 React 组件与传统面向对象编程范式中的普通类之间的根本区别。



## 2.3 ScrollView 与 FlatList

移动端体验区别于桌面端的关键之一在于滑动手势。滑动是否流畅，在很大程度上决定了应用用户体验的成败。这正是 `ScrollView` 发挥作用的地方。`ScrollView` 由原生滚动视图驱动，继承了为移动平台优化的所有平滑性和流畅性。此外，那些模拟真实世界物理效果的精细调校的吸附和惯性滚动，也在 React Native 中得到了忠实的再现。因此，`ScrollView` 是开启高度用户交互式动画体验（第 3 章）的关键要素之一。

`FlatList` 扩展了 `ScrollView`，以满足长列表的需求。除了超长的长度，长列表还需要能够动态增长。当某些用户交互（例如滚动到底部）被触发时，可以添加额外的行。对于大多数长列表的使用场景，一次性渲染所有内容并非最佳选择或不可行，此时 `FlatList` 更为合适。`FlatList` 实现了一种*虚拟列表*的概念，它只会在任何时间点渲染列表的必要部分。用户会觉得自己始终在浏览一个完整填充的列表，因为该组件确保列表的可视区域始终被已渲染的部分所覆盖。如前所述，`FlatList`，或者更具体地说，`FlatList` 的滚动机制是基于 `ScrollView` 的；因此，`FlatList` 也自然地继承了所有原生级别的性能和用户体验优势。

你或许已经想到，`FlatList` 更适合 *Manyface* 中的 `Moment`。这正是我们接下来要做的。

> **注意：** 在虚拟列表的术语中，可视区域被称为*视口（viewport）*，而渲染区域被称为*窗口（window）*。默认情况下，`FlatList` 能够应对大多数长列表场景。然而，在极端情况下，通过调整窗口和预期视口的大小来深度挖掘组件的性能是很有必要的。此类启发式方法将在第 6 章中详细探讨。

### 2.3.1 案例研究：Moment

这次，我们将完成 *Moment* 的布局。*Moment* 的需求很简单：一个可滚动的 *Feeds* 列表（图 2-11）。

![](img/510729_1_En_2_Fig11_HTML.jpg)

**图 2-11** Moment

首先，让我们将硬编码的 *Feeds* 内容迁移到一个可以被 `FlatList` 读取的模型层（列表 2-12）。随着我们的进展，我们将逐步移除硬编码的内容，并从一个 Web API 获取所有数据。

1.  创建一个模型层来捕获应用运行的底层数据结构是很常见的做法。实践中，此处使用 TypeScript 比使用普通 JavaScript 更受青睐。

```typescript
class Meta {
constructor(
avatarUri,
name,
date,
numOfLikes,
numOfComments,
numOfShares
) {
this.avatarUri = avatarUri;
this.name = name;
this.date = date;
this.numOfLikes = numOfLikes;
this.numOfComments = numOfComments;
this.numOfShares = numOfShares;
}
}
class Feed {
constructor(text, images) {
this.text = text;
this.images = images;
}
}
class FeedModel { // --------------------------------------> 1)
constructor(obj) {
this.meta = new Meta(
obj.avatarUri,
obj.name,
obj.date,
obj.numOfLikes,
obj.numOfComments,
obj.numOfShares
);
this.feed = new Feed(obj.text, obj.images);
}
}
```

**列表 2-12** `FeedModel`

接下来，我们用一些模拟数据填充模型（列表 2-13）。

```javascript
const mockData = [{
avatarUri: 'https://holmeshe.me/05apps/avatar08.jpeg',
name: 'Kath',
date: 'Oct 10',
numOfLikes: 8,
numOfComments: 1,
numOfShares: 1,
text: 'My diet plan to loss 12 Kg.',
images: [
'https://holmeshe.me/05apps/hoc-2x2-1.jpg',
'https://holmeshe.me/05apps/hoc-2x2-2.jpg',
'https://holmeshe.me/05apps/hoc-2x2-3.jpg',
]
}, {
avatarUri: 'https://holmeshe.me/05apps/avatar02.jpeg',
name: 'Deepthie',
date: 'Jan 12',
numOfLikes: 11,
numOfComments: 2,
numOfShares: 5,
text: 'Exciting new jorney!',
images: [
'https://holmeshe.me/05apps/hoc-3x3-1.jpg',
'https://holmeshe.me/05apps/hoc-3x3-2.jpg',
'https://holmeshe.me/05apps/hoc-3x3-3.jpg',
'https://holmeshe.me/05apps/hoc-3x3-4.jpg',
'https://holmeshe.me/05apps/hoc-3x3-5.jpg',
'https://holmeshe.me/05apps/hoc-3x3-6.jpg',
'https://holmeshe.me/05apps/hoc-3x3-7.jpg',
'https://holmeshe.me/05apps/hoc-3x3-8.jpg',
'https://holmeshe.me/05apps/hoc-3x3-9.jpg',
]
}, {
avatarUri: 'https://holmeshe.me/05apps/avatar08.jpeg',
name: 'Kath',
date: 'Jan 10',
numOfLikes: 3,
numOfComments: 1,
numOfShares: 0,
text: 'Meet joy.',
images: [
'https://holmeshe.me/05apps/post01.png',
]
}];
let mockModel = mockData.map((obj) => { return new FeedModel(obj); });
export default mockModel;
```

**列表 2-13** 模拟数据

最后，我们封装 `Moment` 组件（列表 2-14）。

1.  `FlatList` 需要的两个基本属性是 (a) 定义其数据源的 `data` 和 (b) 定义如何以条目粒度渲染数据的 `renderItem()`。只要这两个属性设置正确，`FlatList` 就能直接运行。
2.  `FeedFactory` 与我们上一个案例研究（第 2.2.1 节）中使用的是同一个。
3.  我们使用 `FlatList` 来渲染整个列表。

```jsx
import React from 'react';
import { FlatList } from 'react-native';
import FeedFactory from './feeds/FeedFactory';
import data from '../models/FeedModel';
const Moment = () => {
const renderItem = (entry) => // ------------------------> 1)
 2)
feed={entry.item.feed}
/>
return (
 3)
data={data} // --------------------------------------> 1)
renderItem={renderItem} // --------------------------> 1)
/>
);
};
export default Moment;
```

**列表 2-14** `Moment`

### 2.3.2 要点总结

本节介绍了基本的 `ScrollView` 及其增强版本 `FlatList`，它们为长列表体验提供了支持。由于滚动直接由相应的原生组件驱动，其性能表现与原生体验无异。然后，我们使用了 `FlatList` 的最小配置来完成 *Manyface* 的核心用户体验。如前所述，当涉及到极端场景时，`FlatList` 值得进行一些衍生优化。我们将在第 6 章中回顾 `FlatList` 的一些关键性能方面及常见的优化方法。此外，正如我们将在第 3 章中看到的，`ScrollView` 也是实现用户交互式动画的关键。



## 2.4 错误处理

在设计任何类型的系统时，了解每个组件都可能出现故障至关重要。一个健壮的系统并非没有任何故障，而是能够始终容忍挫折，并在故障发生时逐步降级到下一个可接受状态的系统。底线是，所设计的系统绝不应因为崩溃或任何其他类型的未定义行为（例如空白屏幕）而退出游戏，除非在设计上故意如此。要构建一个永不崩溃的系统，第一步就是定义异常的边界，以便将异常限制在导致它们的那个逻辑单元内部。正如你很快将在本节中看到的，清晰的边界不仅使异常行为更易于定义，也使潜在问题更易于调试。这种技术恰如其分地被称为`错误边界`。

`错误边界`与`try-catch`语义非常相似，它定义了异常流程以及正常的逻辑流程。与传统的命令式编程范式（其中逻辑流程被分组为函数）不同，`React`是声明式的，逻辑单元由面向展示的组件构成。`错误边界`是一种针对此范式设计的错误处理机制，它本身就是一个组件。更具体地说，`错误边界`是一个容器组件，其展示和行为是为子组件可能抛出的各类异常而设计的。![](img/510729_1_En_2_Figf_HTML.gif) 在实践中，`错误边界`会被策略性地放置在领域逻辑单元的切分点上，其目的同样是，将异常限制在导致它们的那个逻辑单元内部。

正如你现在可能正在想的，`HOC` 是应用`错误边界`的合适技术。具体来说，`HOC`是封装一些通用错误处理逻辑（例如日志记录、异常过滤）并执行设计中特定组件的自定义异常展示或行为的理想场所。反过来，那些启用了`错误边界`的组件，就被确定为所述的策略性切分点，它们自身以及所有子组件和下级组件都嵌入了异常处理流程。

> **注意**  
> 独立的`错误边界`也是社区建议的一种常见实践。我们采用使用`HOC`来实现`错误边界`的方法，是因为我们看到这种实践有更多优点。

如何识别上面提到的那些策略性切分点？幸运的是，我们正在实现`Manyface`的过程中。我们通过实际的例子来一起发现。

### 2.4.1 案例研究：Moment（增强版）

在继续之前，让我们先慢下来思考一个问题：`Moment`组件准备好投入生产了吗？还没有。因为它缺少异常处理流程，尽管功能完整且看似没有漏洞。因此，组件逻辑中的任何隐藏缺陷或来自模型层的数据问题都可能导致应用崩溃。图 2-12 展示了当某个元数据未定义时，`Manyface`在调试模式下的表现。在生产环境中，这将导致立即崩溃。

![](img/510729_1_En_2_Fig12_HTML.jpg)

**图 2-12**  
一次崩溃

在实践中，缺陷可能来自故障端点、我们某个程序员引入的错误，或者远程开启的一个过早的配置标志。尽管如此，在上述任何一种情况下发生崩溃都是不可接受的。我们知道`错误边界`是我们的朋友。但如何有效地使用它呢？为了回答这个问题，我们首先要看看异常流程的本质。

与正常逻辑流程（每个分支都指向一个特定的预期逻辑情况）不同，异常流程针对的是一系列不确定的、异常的且无法事先预见的各种情况。对异常流程的一个常见描述是：“当一类意想不到的事情发生时，无论是什么，你会怎么做？”有时，甚至连错误类别本身都是未知的。为了应对这种不确定性，异常流程被策略性地部署为多道防线。

我们将采用自上而下的方法来识别放置`错误边界`的策略性切分点，从`Moment`开始。如果在`Moment`内部发生任何意外情况，我们应该渲染什么？对，一个像 404 这样的错误页面。再往下走一步；如果意外异常发生在某个`Feed`内部，我们是否应该用 404 错误页面来阻断用户在`Moment`中的体验？不应该，对吧？我们可以简单地让出问题的`Feed`不可见。这样问题就不会让用户感到惊讶。另一方面，我们应该在异常流程中预定义的所有上下文中记录此事件。我们称这种技术为*静默日志*。我们现在有了两道防线来让我们的组件变得健壮，使得在任何意外异常的情况下，它都能够逐步降级到下一个可接受的状态。瞧，我们刚刚定义了这个案例研究的需求：

1.  当`Feed`内部发生异常时，该`Feed`应该不可见。
2.  当`Moment`内部发生异常时，应该用一个错误页面替换它。

首先，让我们实现这个能让我们的生活更美好的工具组件。正如讨论过的，我们将再次依靠我们的老朋友`HOC`（清单 2-15）。

1.  (a) 为了实现前面定义的两个需求，我们让受保护的组件有机会定义其异常时的错误页面。如果此页面作为空值传入，则不会渲染任何内容。(b) 受保护的组件也可以定义其在异常发生时的行为。通常，该行为可以驱动组件外部的更改（例如，前进和后退导航、使全局横幅（无网络）可见等）。

> **注意**  
> ![](img/510729_1_En_2_Figg_HTML.gif) 为了避免双重故障（异常处理程序内部的故障），设计异常流程时的经验法则就是遵循极简主义。

2.  `Error`组件是一个`错误边界`，它可以捕获其子组件抛出的异常。在正常执行期间，它直接返回其子组件。另一方面，当此类异常发生时，`React`运行时会调用`componentDidCatch`，并渲染步骤 1 中定义的`ErrorPage`。
3.  处于所有异常流程的漏斗位置，`componentDidCatch`也是执行其他常见操作（如日志记录、报告和调试对话框）的理想地点。


好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


4. `WithError` 是实际的**高阶组件**，它将受保护的**组件**包裹在第 2 步定义的`Error`内部。

5. 最后，**高阶组件**被返回以替换原始**组件**。

```javascript
export default function withErrorBoundary(Comp, ErrorPage, ErrorHandler) { // ----------------------------------------> 1)
  class Error extends React.Component { // ----------------> 2)
    constructor() {
      super()
      this.state = {
        error: undefined,
        info: undefined
      }
    }
    componentDidCatch (error, info) { // ------------------> 2)
      this.setState({ error, info })
      // Common exception related logic comes here // -----> 3)
      // e.g., log, report, etc.,
      if (ErrorHandler) { ErrorHandler(error, info); } // --> 1b)
    }
    render() {
      if (undefined !== this.state.error) {
        const { error, info } = this.state
        if (!ErrorPage) { // -----------------------------> 1a)
          return ;
        }
        return (
          <ErrorPage // ----------------------------------> 1a)
            error={error}
            info={info}
          />
        )
      }
      return this.props.children; // ----------------------> 2)
    }
  }
  class WithError extends React.Component { // ------------> 4)
    constructor() {
      super()
    }
    render() {
      return <Error /> // ----> 2)
    }
  }
  return WithError; // ------------------------------------> 5)
}
```
清单 2-15
`withErrorBoundary`

现在，我们可以使用之前定义的**高阶组件**（清单 2-16）来增强`Feeds`。

1.  根据需求，当`Feed`内部发生任何异常时，我们简单地返回一个空视图并完全省略该**组件**。

```javascript
class Feed extends React.Component {
  render() {
    return (
      <View>
        <Text>{ this.props.item.feed.text }</Text>
      </View>
    )
  }
}
const styles = StyleSheet.create({
  textPost: {
    fontSize: 22,
    marginBottom: 20,
  },
  imagePost: {
    width: '100%',
    aspectRatio: 4/3,
    marginBottom: 20,
  },
});
export default withErrorBoundary(withMetaAndControls(Feed), undefined, undefined); // ---------------------------------> 1)
...// Feed2x2 definition
export default withErrorBoundary(withMetaAndControls(Feed2x2), undefined, undefined); // ---------------------------------> 1)
...// Feed3x3 definition
export default withErrorBoundary(withMetaAndControls(Feed3x3), undefined, undefined); // ---------------------------------> 1)
```
清单 2-16
增强后的 `Feeds`

接下来，我们增强`Moment`，它比`Feed`复杂一些，因为它需要一个默认的错误页面（清单 2-17）。

1.  这是我们为`Moment`专门定义的错误页面。稍后，我们会将其移动到我们认为合适的全局位置。该页面以最基本的方式编写，以避免前面提到的双重故障。
2.  再次，我们使用`withErrorBoundary`**高阶组件**保护`Moment`。这一次，我们将错误页面传递给它。

```javascript
const ErrorPage = () => { // ------------------------------> 1)
  return (
    <View>
      <Text>Oops but no worries!</Text>
      <Text>Our engineers are working hard at the moment. So please give another try soon later!</Text>
    </View>
  );
}
const Moment = () => {
  const renderItem = (entry) => <Text>{entry.text}</Text>
  return (
    <View>
      <FlatList renderItem={renderItem} />
    </View>
  );
};
export default withErrorBoundary(Moment, ErrorPage, undefined);// ---------------------------------------------> 2)
```
清单 2-17
增强后的 `Moment`

最后，让我们看看整个**错误边界**机制是否正常工作。常识告诉我们，安全测试的首要前提是假设它是不安全的。因此，让我们向那些受保护的**组件**注入一些随机错误，从`Feed3x3`开始（清单 2-18）。

**图 2-13** 将有问题的 `Feed` 隐藏

1.  这行代码抛出异常。根据讨论，在`Feed`中抛出的异常只会影响`Feed`本身。因此，用户不会察觉到它。而另一方面，开发团队将通过异常报告知道它（图 2-13）。

> **注意**：我们将这种技术称为*静默日志*，它（1）从用户的角度使异常透明化，同时（2）通过细致的日志记录让开发者明确知晓。

```javascript
class Feed3x3 extends React.Component {
  render() {
    const errorObj = undefined;
    errorObj.error(); // ----------------------------------> 1)
    return (
      <View>
        <Text>{ this.props.item.feed.text }</Text>
        <View>{this.props.item.feed.images.slice(0, 9).map(e => <Image source={e} />)}</View>
      </View>
    )
  }
}
...// styles
export default withErrorBoundary(withMetaAndControls(Feed3x3), undefined, undefined);
```
清单 2-18
有问题的 `Feed`

接下来，我们给`Moment`制造一些问题（清单 2-19）。

**图 2-14** 当 `Moment` 出现问题时显示错误页面

1.  我们在`Moment`中抛出相同的异常。在现实中，异常可以是任何类型的。发生异常的`Moment`会显示错误页面（图 2-14）。

```javascript
// ErrorPage is defined here
const Moment = () => {
  const errorObj = undefined; // --------------------------> 1)
  errorObj.error();
  const renderItem = (entry) => <Text>{entry.text}</Text>
  return (
    <View>
      <FlatList renderItem={renderItem} />
    </View>
  );
};
//export default Moment;
export default withErrorBoundary(Moment, ErrorPage, undefined);
```
清单 2-19
有问题的 `Moment`

### 2.4.2 关键要点

在本节中，我们完成了构成`Manyface`核心用户体验的`Feed`和`Moment`**组件**。我们首先回顾了异常流的一般性质。然后，我们介绍了**错误边界**以及在***React***中处理异常的方式。我们更进一步，使用**高阶组件**作为实现错误边界的手段，并将其应用于`Moment`和`Feed`**组件**。

本节最有价值的部分是定义项目中关键点的方法论。通过实践，我们知道这里的一般原则是“最小惊讶用户”，即使在异常情况下也是如此。更具体地说，我们隐藏有问题的**组件**，并在可能的情况下进行*静默日志*；或者，在别无选择时，显示一个错误页面，让用户了解正在发生的事情。在实际场景中，导航、警告框、提示框和状态横幅都在你的工具集中。当在你的特定案例中应用该方法论时，你也可以采用本节中进行的实用推理方法。

***React Native*** 应用中异常流的范围比我们在本节中看到的要更广泛。特别是，本节未涵盖另外两种场景：（1）在包含异步操作的服务中抛出的异常，以及（2）在**原生模块和原生组件**中抛出的异常。这两种场景的错误处理将在各自的章节（即第 4 章和第 5 章）中介绍。我们将在第 6 章中通过抽象出更通用的异常处理方法论来提升我们的观点。

## 2.5 总结

在本章中，我们为***React***开发奠定了坚如磐石的基础。我们从`Feed`**组件**开始我们的开发之旅，掌握了**flexbox**的基本理解和技能。我们使用一种称为**高阶组件**（**HOC**）的技术来多样化`Feed`。然后，我们使用`FlatList`将多样化的`Feeds`放入一个可滚动的列表中。最后，我们为所有**组件**（包括`Feed`和`Moment`的类别）设置了异常流，以便核心用户体验能够在即将到来的迭代中承受错误和异常。

本章讨论的知识和技能足以让你负责一个具有合理复杂度的用户界面模块。要将范围扩展到***React Native*** 应用的其他方面，请继续阅读。



