# 将 Vue.js 应用分解为组件

正如 Vue.js 所倡导的，将应用分解为组件是软件开发中的常见做法。这种方法论有助于创建模块化结构，从而简化代码的维护、复用和清晰度。

下面是一个将应用分解为组件的简单示例。

假设我们要设计一个应用，用于显示待办任务列表，每个任务旁都有一个复选框来表示其状态（已完成或未完成）。为此，我们首先要将应用分割成两个主要组件：一个名为 `TaskList` 的父组件和一个名为 `TaskItem` 的子组件。

父组件 `TaskList` 负责管理完整的待办任务列表。其职责包括从数据源（如 API 或数据库）检索列表数据、执行排序和过滤操作，然后将这些数据传递给子组件 `TaskItem`。

![](img/616467_1_En_1_Fig14_HTML.jpg)

任务列表截图。其中包含了任务项组件。

图 1-14

`TaskList` 和 `TaskItem` 组件

另一方面，子组件 `TaskItem` 负责显示单个任务。它会展示任务的名称和一个用于指示其状态（已完成或未完成）的复选框。该组件是可复用的，每当被父组件 `TaskList` 调用时，它就会显示相应的任务。

接下来，我们可以进一步将 `TaskList` 组件细分为子组件。例如，`TaskListHeader` 可以处理列表的头部，`TaskListFooter` 处理列表的底部，而 `TaskListFilter` 则负责管理列表内的筛选功能。每个子组件都负责任务列表的一个特定部分，这有助于代码的清晰性和可复用性。

![](img/616467_1_En_1_Fig15_HTML.jpg)

任务列表截图。其中包含了以下组件：任务列表头部、任务列表筛选器、以及任务列表底部。

图 1-15

`TaskList`、`TaskListHeader`、`TaskListFilter` 和 `TaskListFooter` 组件

最后，我们还可以将 `TaskItem` 组件进一步细分为更多的子组件。例如，`TaskName` 可以专注于显示任务的名称，`TaskCheckbox` 负责显示复选框，而 `TaskDueDate` 则用于显示任务的截止日期。这些子组件各自在显示单个任务中扮演特定角色，为设计带来更高的模块化程度，并简化代码管理。

![](img/616467_1_En_1_Fig16_HTML.jpg)

任务列表截图。其中包含了以下组件：任务名称、任务复选框、以及任务截止日期。

图 1-16

`TaskItem`、`TaskName`、`TaskCheckbox` 和 `TaskDueDate` 组件

通过将应用分解为组件，我们建立了一个模块化架构，简化了代码的可读性、更新管理和复用潜力。此外，由于每个组件负责一个明确定义的任务，调试过程也大大简化，因为每个组件都可以独立处理。

## Vue.js 组件的命名规范

Vue.js 组件名称采用 PascalCase 命名法，即组件名称中每个单词的首字母大写。为了避免指定可能与 HTML 元素关联的组件名称，Vue.js 组件名称必须至少由两个单词定义。所有 HTML 元素都只有一个单词，例如 `<img>`、`<p>`、`<span>` 等。因此，如果 Vue.js 组件名称至少由两个单词定义，就不会与 HTML 标签名混淆。

因此，你可以在 Vue.js 中创建 `MyCounter` 组件，但不能创建 `Counter` 组件，因为它只包含一个单词，而 `MyCounter` 包含两个单词。

此规则的唯一例外是 `App` 组件，它是唯一使用单个单词编写的组件。

一旦创建了 `MyCounter` 组件，它就可以在 `<template>` 部分中以 `<MyCounter>` 或 `<my-counter>` 的形式使用。这两种写法在 Vue.js 中是等价的，但推荐使用 `<MyCounter>` 语法。

## 使用 Vue.js 创建第一个组件

组件使用 `.vue` 扩展名的文件定义，并且必须采用类似 `App` 和 `HelloWorld` 组件的格式，这些组件定义在之前描述的 `App.vue` 和 `HelloWorld.vue` 文件中。因此，它包含 `<script>`、`<template>` 和 `<style>` 部分，这些部分将根据组件的需要进行填充。如果某个部分没有内容，则可以省略。`<style>` 部分经常出现这种情况。

下面是 `MyCounter.vue` 组件的一个示例，它简单地在一个 `<h1>` 标签中显示文本“MyCounter Component”。`MyCounter.vue` 文件将位于应用的 `src` 目录下的 `components` 目录中。

**文件 `src/components/MyCounter.vue`**

```
<template>
  <h1>MyCounter Component</h1>
</template>
<script>
</script>
<style>
</style>
```

`<script>` 和 `<style>` 部分并非必需，但此处保留是因为后续可能会添加指令。`MyCounter` 组件需要插入到 `App` 组件中才能在其中显示。实际上，`App` 组件当前使用的是之前看到的 `HelloWorld` 组件。让我们修改 `App` 组件以纳入 `MyCounter` 组件。

`App` 组件可以通过两种方式编写，具体取决于你希望使用的 Vue.js 语法：

- 选项式 API 语法（从 Vue.js 第 2 版开始可用）
- 组合式 API 语法（从 Vue.js 第 3 版开始可用）

使用选项式 API 语法，`App.vue` 文件将变为以下内容：

**使用选项式 API 语法（文件 `src/App.vue`）**

```
<script>
import MyCounter from './components/MyCounter.vue'
export default {
  components : {
    MyCounter : MyCounter
    // 由于键和值相同，我们也可以更简单地写为：
    // MyCounter
  }
}
</script>
<template>
  <MyCounter />
</template>
```

`MyCounter.vue` 文件通过 `import` 语句被导入到 `App` 组件的 `<script>` 部分。然后，`MyCounter` 组件在 `<template>` 部分中使用 `<MyCounter />` 标签进行显示。

在 `<script>` 部分，我们添加了 `export default` 语句，导出一个带有 `components` 选项的对象，该选项描述了在 `App` 组件中使用的组件。这是在 Vue.js 第 2 版中提出的使用选项语法的传统方式。它被称为选项式 API 语法。

从 Vue.js 第 3 版开始引入了另一种语法。它被称为组合式 API 语法。

现在让我们使用组合式 API 语法在 `App.vue` 文件中编写 `App` 组件：

**使用组合式 API 语法（文件 `src/App.vue`）**

```
<script setup>
import MyCounter from './components/MyCounter.vue'
</script>
<template>
  <MyCounter />
</template>
```

这里，请注意添加到 `<script>` 元素上的 `setup` 属性。`<script>` 标签中的这个属性允许导入 `MyCounter.vue` 文件，而无需在 `App` 组件中显式声明 `MyCounter` 组件。这是 Vue.js 第 3 版中新增的便利功能，被称为组合式 API 语法。

让我们通过访问 URL `http://localhost:8080` 来验证这两个版本的 `App` 组件是否都能工作。

![](img/616467_1_En_1_Fig17_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。窗口中显示文本“my counter component”。

图 1-17

`MyCounter` 组件

编写 Vue.js 组件应该使用哪种语法，是选项式 API 还是组合式 API？我们在这里将使用组合式 API 语法，因为它更新且编写组件更简单。



## 在 Vue.js 组件中定义样式

让我们修改 `MyCounter` 组件中 `<h1>` 元素的样式。要执行此操作，只需在 `MyCounter` 组件的 `<style>` 部分添加一个 CSS 样式即可。

**`<h1>` 元素的样式（文件 `src/components/MyCounter.vue`）**

```
 MyCounter 组件 

h1 {
font-family:papyrus;
font-size:20px;
}
```

现在，`MyCounter` 组件将以新的字体样式显示。

![](img/616467_1_En_1_Fig18_HTML.jpg)

Vue 应用窗口截图。一个工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。它包含文本“My Counter Component”，并以不同的字体样式显示。

**图 1-18** 具有新字体样式的 `MyCounter` 组件

现在，我们来解释 `<style>` 标签中 `scoped` 属性的用法。

### 在 `<style>` 标签中使用 Scoped 属性

Vue.js 中 `<style>` 标签的 `scoped` 属性用于将 CSS 样式的作用域限制在特定组件内。这意味着，在 `<style scoped>` 标签内定义的样式将仅应用于当前 Vue 组件中的元素，而不会传播到其他组件中的元素。

以下示例说明了使用 `scoped` 和不使用 `scoped` 的区别：

**不带 `scoped` 属性（文件 `src/components/MyCounter.vue`）**

```
MyCounter 组件

.red-text {
color: red;
}
```

在此示例中，CSS 类 `.red-text` 是在组件的全局样式中定义的。如果该 class 在应用程序的其他地方使用，则可能会影响其他组件。

**带有 `scoped` 属性（文件 `src/components/MyCounter.vue`）**

```
MyCounter 组件

.red-text {
color: red;
}
```

在此示例中，`.red-text` 类是在 `<style scoped>` 标签内定义的，表明它仅应用于当前组件内的元素。此处定义的样式不会对其他组件产生任何影响。

`scoped` 属性对于避免组件之间的样式冲突和保持样式隔离特别有用。它有助于创建可复用的组件，并简化 Vue.js 应用程序中的样式管理。每个组件都可以定义自己的样式，而无需担心其他组件中定义的样式，这有助于实现更好的代码组织和可维护性。

## 使用 Vue.js DevTools

Vue.js DevTools 是一款浏览器扩展，用于调试使用 Vue.js 构建的应用程序。只需在 Google 上搜索“Vue.js DevTools”，即可为您的浏览器下载。

例如，以下是 Firefox 的链接：

![](img/616467_1_En_1_Fig19_HTML.jpg)

浏览器窗口截图。它展示了附加组件，并列出了扩展下的选项，包括“Vue.js DevTools”和一个高亮的“添加到 Firefox”按钮。

**图 1-19** 在 Firefox 上安装 Vue DevTools 扩展

点击“添加到 Firefox”按钮。接下来，按下键盘上的 `F12` 键显示控制台。然后，点击 `>>` 选择 `Vue` 菜单。

![](img/616467_1_En_1_Fig20_HTML.jpg)

浏览器窗口截图。它包含文本“My Counter Component”。它包含调试器的下拉列表，其中包含以下选项：网络、样式编辑器、性能、内存、存储、辅助功能、应用程序和 Vue。

**图 1-20** 选择 Vue DevTools 扩展

控制台窗口刷新，显示应用程序中使用的组件：

![](img/616467_1_En_1_Fig21_HTML.jpg)

浏览器窗口截图。它包含文本“My Counter Component”。它包含 Vue 应用程序的设置和“My Counter”命令行。

**图 1-21** Vue DevTools 中显示的应用程序组件

## 使用 `ref()` 方法实现 Vue.js 响应性

响应性是使用 Vue.js 开发应用程序时的一个关键概念。这个概念允许在程序中修改所谓的响应式变量时，自动更新 HTML 页面的显示。

如果程序修改了一个响应式变量，那么无论在组件显示中使用该响应式变量的任何地方，都会看到此修改。

此概念实现了程序变量与其显示位置的分离，因为 Vue.js 负责管理显示的修改。

响应式变量在组件内定义，并与其定义的组件相关联。我们使用 Vue.js 中定义的 `ref()` 方法来创建一个响应式变量。让我们演示如何使用 `ref()` 方法定义和修改一个响应式变量。我们将使用一个名为 `MyCounter` 的组件，它显示一个响应式变量 `count`，该变量在点击按钮时递增。

在以下所有示例中，包含 `MyCounter` 组件的 `App` 组件描述如下：

**App 组件（文件 `src/App.vue`）**

```vue
import MyCounter from './components/MyCounter.vue'
```

我们使用组合式 API 语法来定义和使用一个响应式变量 `count`，该变量在点击标签为“count+1”的按钮时递增。Vue.js 的组合式 API 定义了 `ref()` 方法，我们将使用它。

`MyCounter` 组件的编写如下：

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```vue
import { ref } from "vue";
// 创建一个初始值为 0 的响应式变量 count
const count = ref(0);

MyCounter 组件
响应式变量 count: {{ count }}

count+1
```

这里使用了 `<script setup>` 语法中的组合式 API。`ref()` 方法在 Vue.js 中定义，可以通过 `import { ref } from "vue"` 语句导入后使用。我们程序中使用的所有 Vue.js 方法都必须以这种方式导入之后才能使用。此语法的一种次要变体将在下一节中解释。

响应式变量 `count` 通过语句 `count = ref(value)` 创建并初始化。随后，`count` 变量可以在 `<template>` 部分中使用，如前所述。让我们在浏览器中显示 URL `http://localhost:8080`：

![](img/616467_1_En_1_Fig22_HTML.jpg)

Vue 应用窗口截图。一个工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。它包含文本“My Counter Component”和“Reactive variable count: 0”，以及一个高亮的“count+1”按钮。

**图 1-22** 使用响应式变量 `count`

让我们多次点击“count+1”按钮：

![](img/616467_1_En_1_Fig23_HTML.jpg)

Vue 应用窗口截图。一个工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。它包含文本“My Counter Component”和“Reactive variable count: 5”，以及一个高亮的“count+1”按钮。

**图 1-23** 增加响应式变量 `count`

变量 `count` 确实是响应式的，因为它随着每次点击“count+1”按钮而被修改。

请注意，`count` 变量的递增操作是通过如下方式在 `<template>` 部分直接编写 `<button>` 元素来完成的：

**响应式变量 `count` 的递增（文件 `src/components/MyCounter.vue`）**

```html
count+1
```

这里执行的操作很简单，对应于 `"count++"` 指令。然而，在更复杂的场景中，使用函数调用来执行相应的处理会更合适。


好的，作为一名高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


