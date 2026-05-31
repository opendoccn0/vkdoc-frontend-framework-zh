# 排版后的文本

你在这里看到的大部分内容应该都已经不新鲜了，因为你在 Restaurant Chooser 中已经见过一些模态框。不过，真正有趣的地方在于包裹 `Input` 组件的 `Item` 组件。这些组件你在 Restaurant Chooser 中都见过，但新增的是 `Item` 组件上的 `floatingLabel` 属性，以及与之相关的、作为 `Item` 子组件的 `Label` 组件。它们共同的作用是在 `Input` 组件内部提供一个标签，当 `Input` 获得焦点时，该标签会缩小并移开。这是一种出色的机制，既能有效利用空间，又能为用户提供信息。

这里另一个新组件来自 React Native 本身，即 `Switch`。它允许用户指定自己是管理员，一旦点击按钮，用户将被导航到 `AdminModal`。`Switch` 是一个很合适的小部件，用于进行这种是/否的选择。我也需要为这个组件添加一个标签，让用户知道它是什么，因此包含 `Switch` 和标签 `Text` 组件的 `View` 通过 `switchContainer` 样式使用了 `flexDirection:row`，以便它们能够并排显示。在包含 `Text` 的 `View` 左侧添加一点内边距，确保标签不会紧贴着 `Switch`。

这里另一个非常有趣的地方是，这是你第一次看到 Redux 与 React Native 组件相结合，其工作原理要追溯到 `App.js` 文件中的 `Provider` 组件。正是这个组件让我们能够将 Redux 与其余代码连接起来。这个组件来自一个新的包：`react-redux`。这个包提供了专门针对 React（以及扩展的 React Native）的 Redux 钩子，而这个 `Provider` 组件是其中的关键。它的作用是让存储（store）对任何作为 `Provider` 子组件的“已连接”组件可用。

你可能会问，成为一个“已连接”组件意味着什么？嗯，这就是下一段代码发挥作用的地方。

```
const mapStateToProps = (inState) => {
return {
isVisible : inState.modals.namePromptVisible,
isAdmin : inState.modals.isAdmin
};
};
```

将状态引入组件是通过组件的属性（props）完成的。为此，我们必须提供一个函数，该函数接收状态（更准确地说，是状态树中的某个分支）并从中将数据映射到属性中。然后，你将该组件包裹在一个 `connect()` 函数调用中，这是 `react-redux` 包提供的另一个功能，如下所示：

```
export default connect(mapStateToProps)(NamePromptModal);
```

结果是，这个我们现在认为已连接的组件将拥有两个新的属性：`isVisible` 和 `isAdmin`，它们分别对应于状态属性 `modals.namePromptVisible` 和 `modals.isAdmin`。然后你就可以像使用其他任何属性一样使用这些属性，例如，正如你所看到的，作为 `Switch` 的 `value` 属性，或者作为模态框本身的 `visible` 属性的值。在渲染组件时使用状态中的值，这与使用非 Redux 管理的 JavaScript 变量并无不同。然后，组件中的任何变更都会传回状态存储。更准确地说，*如果*你在事件处理器中编写了适当的代码来 `dispatch()` 一个动作，那么它*可以*传回状态，正如你在 `Input` 组件的 `onTextChange` 属性和 `Switch` 的 `onValueChange` 属性上看到的那样。

这样你就得到了本章前面一个问题的答案：模态框如何显示或隐藏。实际上，所有三个模态框始终存在（因为它们都是 `MainLayout*` 文件中顶层组件的子组件），它们之所以显示，是因为状态树中 `modals` 分支的相应属性被设置为 `true`；当它们被设置为 `false` 时（你接下来会注意到，这是 `initialState.js` 中的默认值），则被隐藏。这仅仅涉及分发一个适当的 `SHOW_HIDE_MODAL` 动作，传入我们想要显示或隐藏的模态框名称，当然，还要指明是显示还是隐藏。当 Redux 更新状态树时，模态框的可见性也会随之更新，我们无需再做其他任何事情，因为该模态框是一个已连接的组件。

很酷，对吧？

最后，请注意 `Button` 的 `onPress` 处理器引用了某个名为 `CoreCode` 对象的 `startup()` 方法。这是我们将在查看完所有组件代码后才会研究的代码，但有趣的是，`onPress` 属性的值并不是一个包含内联代码的匿名函数。相反，它是一个对现有函数的引用，在这个例子中，是对一个对象方法的引用。这是你之前没见过的东西，但可以说是编写 React Native 代码的一种更好的方式。一些开发者主张永远不要在组件中内联代码。例如，与其像你在这里看到的这样，在 `Input` 组件内嵌一个直接调用 `dispatch()` 的匿名函数，他们认为你应该引用某个函数，也许是 `updateInputValue()`，放在某处（无论是作为方法还是对象），并将其作为 `onTextChange` 属性的值。其思路是将执行动作的代码与定义组件的代码分离开来。然而，另一些开发者则认为，组件本身已经是独立、封装的东西，因此将代码内嵌于其中是正确且恰当的。我将这个架构/哲学上的决定留给你，但我无论如何都想展示这两种方法。

### `EndGameModal.js`

`EndGameModal` 位于 `EndGameModal.js` 文件中，当然是游戏结束时用户看到的界面。它是一个简单的模态框，告知玩家游戏结果。该组件使用了以下 `StyleSheet`：

```
const styles = StyleSheet.create({
outerContainer : { flex : 1, alignItems : "center", justifyContent : "center", margin : 20 },
headingContainer : { height : 100, justifyContent : "center" },
headingText : { fontSize : 20, fontWeight : "bold" },
messageContainer : { flex : 1, alignSelf : "center", justifyContent : "center" },
buttonContainer : { height : 80, alignSelf : "stretch", justifyContent : "center" },
buttonText : { fontWeight : "bold", color : "white" }
});
```

该组件的代码如下：

```
class EndGameModal extends React.Component {
constructor(inProps) {
super(inProps);
}
render() {
return (
 { } }
>

Game over

>
{this.props.message}

{ } }>
Ok

);
}
}
```



