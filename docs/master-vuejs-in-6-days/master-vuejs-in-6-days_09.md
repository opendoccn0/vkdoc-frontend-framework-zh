# 3. 第三天：掌握 Vue.js 中的事件

在 Vue.js 学习的第三天，我们将聚焦于事件处理，这是使用 Vue.js 创建交互式应用的关键要素。你将学习如何拦截与 HTML 页面中用户操作相关的事件，并利用这些事件使组件能够交换信息。这项技能对于提升 Vue.js 应用的响应性和交互性至关重要。

## 拦截事件

Vue.js 允许你使用 `v-on` 指令在事件发生时执行某个过程。要指定你想要处理的事件，在 `v-on` 后面跟上事件名称，并用 `:` 分隔。例如，编写 `v-on:click` 表示你想要处理 `click` 事件。要处理按钮的点击事件，你可以编写如下代码：

**点击按钮时激活 `increment()` 方法**

```
增加
```

`v-on` 指令的值对应于事件发生时要执行的操作，在本例中是调用 `increment()` 函数。由于 `v-on` 指令的使用非常普遍，Vue.js 允许使用 `@click` 代替 `v-on:click` 来简化其语法。因此，你也可以编写如下代码：

**点击按钮时激活 `increment()` 方法**

```
增加
```

在 `MyCounter` 组件中处理按钮点击以递增响应式变量的示例如下：

**App 组件（文件 `src/App.vue`）**

```
import MyCounter from "./components/MyCounter.vue"
```

`MyCounter` 组件的文件内容如下：

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```
import { ref } from "vue"
const count = ref(0);
const increment = () => {
count.value++;
}

MyCounter 组件
响应式变量 count : {{count}}

count+1
```

点击按钮数次后，响应式变量 `count` 已递增：

![](img/616467_1_En_3_Fig1_HTML.jpg)

Vue 应用窗口截图。一个工具栏包含文件、编辑、视图、历史记录、书签、工具和帮助等工具。其中显示文本：我的计数器组件，响应式变量 count 为 6。

**图 3-1** 处理按钮点击

### 写作形式："`increment()`" 还是 "`increment`"？

在编写事件处理函数时，你可以使用 `@click="increment()"` 或者简单地使用 `@click="increment"`。写作 "`increment()`" 的形式允许指定潜在参数，例如递增值。那么你可以编写 `@click="increment(2)"` 来使每次点击递增 2。带参数的 increment 函数如下所示：

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```
import { ref } from "vue"
const count = ref(0);
const increment = (value) => {
count.value += value;
}

MyCounter 组件
响应式变量 count : {{count}}

count+1
```

每次点击将使计数器递增 2，而不是 1。

![](img/616467_1_En_3_Fig2_HTML.jpg)

Vue 应用窗口截图。一个工具栏包含文件、编辑、视图、历史记录、书签、工具和帮助等工具。其中显示文本：我的计数器组件，响应式变量 count 为 2。

**图 3-2** 递增 2 而不是 1

因此，在需要指明参数的情况下，应写作 "`increment(2)`"。在其他情况下，可以互换使用 "`increment()`" 或 "`increment`"。

### 使用事件对象

有时，事件处理函数了解该事件的参数会很有用。例如：

-   对于鼠标点击，使用了哪个鼠标按钮，以及点击时鼠标指针的坐标
-   对于键盘按键，按下了哪个键

这些信息可以通过在事件处理函数中使用 `event` 对象（由 Vue.js 处理）来获取。`event` 对象在所有的 Vue.js 事件处理函数中都是可用的。

让我们看几个如何在事件处理函数中使用 `event` 对象的示例。



### 步骤 1：过滤按下的按键

先看第一个示例。我们利用`event`对象过滤输入框中允许的按键，仅保留 0-9 的数字键以及用于移动或修改输入框的按键。为此我们将使用`keydown`事件。`keydown`事件会在按键被处理并显示到输入框之前，在每次敲击键盘时触发。`keyup`事件则在按键处理之后触发，如果在此事件中处理，将无法过滤允许的按键。

因此，我们按如下方式编写`MyCounter`组件：

**过滤键盘按键（文件 `src/components/MyCounter.vue`）**

```
import { ref } from "vue"
const count = ref();
const verifyKey = () => {
const numbers = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"];
const moves = ["Backspace", "ArrowLeft", "ArrowRight",
"Delete", "Tab", "Home", "End"];
let authorized;  // 输入框中允许的按键
authorized = [...numbers, ...moves];
// 如果按键不被允许，则忽略该按键。
// 此处可访问事件对象。
if (!authorized.includes(event.key)) event.preventDefault();
}

MyCounter 组件
响应式变量 count：

输入的值：{{count}}

```

事件处理函数 `verifyKey()` 使用`event`对象判断按下的按键。`event`对象的`key`属性以字符串形式获取按下按键的编码：

- `Backspace`：表示退格键的编码
- `ArrowLeft` 和 `ArrowRight`：表示左箭头键和右箭头键的编码
- `Delete`：表示删除键的编码
- `Tab`：表示制表键的编码（如果存在下一个输入框，则跳转到该框）
- `Home` 和 `End`：表示跳转到输入框开头或结尾的按键编码

数字 0 到 9 则由编码 `"0"` 到 `"9"` 表示。

主要处理逻辑是拒绝所有非前述允许按键的输入。对于不允许的按键，调用 JavaScript 的 `event.preventDefault()` 方法，阻止事件的默认处理，从而忽略该事件。对于所有其他允许的按键，则执行默认处理（即处理相应的按键）。

您可以验证，只有数字 0 到 9、箭头键以及输入框修改键能被接受。

![](img/616467_1_En_3_Fig3_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中显示文字“My Counter Component”，包含一个响应式变量 count 和输入的值 1546320。

**图 3-3** 输入框仅接受数字

### 步骤 2：处理输入框的内容

我们来增强这个程序：如果输入框中输入的值大于 100，则显示一条错误消息。为此我们使用`input`事件，该事件在按键被处理之后触发。如果输入框中的值大于 100，我们使用一个初始化为`""`的响应式变量`message`来显示错误消息。

**输入框的值不得超过 100（文件 `src/components/MyCounter.vue`）**

```
import { ref } from "vue"
const count = ref();
const message = ref("");
const verifyKey = () => {
const numbers = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"];
const moves = ["Backspace", "ArrowLeft", "ArrowRight",
"Delete", "Tab", "Home", "End"];
let authorized;  // 输入框中允许的按键
authorized = [...numbers, ...moves];
// 如果按键不被允许，则忽略该按键。
// 此处可访问事件对象。
if (!authorized.includes(event.key)) event.preventDefault();
}
const verifyMax100 = () => {
message.value = "";
// 此处可访问事件对象。
if (parseInt(event.target.value) > 100) message.value = "不得超过 100!";
}

MyCounter 组件
响应式变量 count：

输入的值：{{count}}

消息：{{message}}

```

在`input`事件期间，变量 `event.target.value` 中保存了输入框内当前输入的值。如果该值大于 100，响应式变量`message`会被设置为要显示的错误消息文本；否则，清除该消息。

例如，如果在输入框中输入值 101，您将看到如图 3-4 所示的错误消息。

![](img/616467_1_En_3_Fig4_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中显示文字“My Counter Component”，包含一个响应式变量 count、输入的值 101 以及一条消息。

**图 3-4** 超过 100 时显示的错误消息

### 步骤 3：点击时清除输入框内容

目前，点击输入框时，当前值会保留。现在，我们希望点击输入框时清除其内容，以便直接输入新值。为此，需要处理输入框的`focus`事件。

**获取焦点时清除输入框内容（文件 `src/components/MyCounter.vue`）**

```
import { ref } from "vue"
const count = ref();
const message = ref("");
const verifyKey = () => {
const numbers = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"];
const moves = ["Backspace", "ArrowLeft", "ArrowRight",
"Delete", "Tab", "Home", "End"];
let authorized;  // 输入框中允许的按键
authorized = [...numbers, ...moves];
// 如果按键不被允许，则忽略该按键。
// 此处可访问事件对象。
if (!authorized.includes(event.key)) event.preventDefault();
}
const verifyMax100 = () => {
message.value = "";
// 此处可访问事件对象。
if (parseInt(event.target.value) > 100) message.value = "不得超过 100!";
}
const eraseField = () => {
event.target.value = "";
count.value = "";
message.value = "";
}

MyCounter 组件
响应式变量 count：

输入的值：{{count}}

消息：{{message}}

```

现在点击输入框时，其内容会被清除：

![](img/616467_1_En_3_Fig5_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中显示文字“My Counter Component”，包含一个响应式变量 count、输入的值以及一条消息。

**图 3-5** 点击时输入框内容被清除

---

## 子组件与父组件之间的通信

创建应用程序时，通常需要向子组件传递信息，或将信息发送回其父组件。

Vue.js 通过以下方式实现：

- **Props**（或属性）：用于将信息从父组件传递到子组件
- **事件**：用于将信息从子组件发送到父组件

让我们通过一个示例来探索这两种通信方式。

### 步骤 1：与子组件通信

父组件到子组件的通信是通过传递给子组件的属性来完成的。我们已经使用过这种通信方式，例如，`<MyCounters :nb="3" />` 形式的 `MyCounters` 组件。

**App 组件（文件 `src/App.vue`）**

```
import MyCounters from "./components/MyCounters.vue"

```

这里的 `App` 组件（`MyCounters` 组件的父组件）在显示时传递所需的计数器数量。注意这里使用了 `:nb` 而非 `nb`。如果没有冒号，字符串 `"3"` 将被传递给 `MyCounters` 组件，而不是引号内的 JavaScript 数值 3。

`MyCounters` 组件接收这个新属性，并通过 `v-for` 指令进行处理。

**MyCounters 组件（文件 `src/components/MyCounters.vue`）**

```
import MyCounter from "./MyCounter.vue";
import { defineProps } from "vue";
const props = defineProps(["nb"]);
const nb = props.nb || 1;   // 如果未指定 nb 属性，则默认为 1。
```


如果在 `App` 组件中传递 `nb="3"` 而不是 `:nb="3"`，你需要将 `v-for` 指令写成 `v-for="i in parseInt(nb)"`，才能将 `nb` 属性的值作为整数来获取。

`MyCounter` 组件会在点击“count+1”按钮时递增响应式变量 `count`。

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```
import { ref, defineProps } from "vue"
const count = ref(0);
const props = defineProps(["index"]);
const index = props.index || 1;
const increment = () => {
count.value++;
}
```

```
{{index}} - MyCounter 组件
响应式变量 count : {{count}}

count+1
```

在图 3-6 中，你可以看到三个计数器的显示效果。

![vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史记录、书签、工具和帮助。窗口中显示文本“my counter component”，以及三个响应式变量 count 的值：3、4 和 5。](img/616467_1_En_3_Fig6_HTML.jpg)

**图 3-6** 三个计数器的显示

每个计数器彼此独立。因此，目前计算计数器的总和具有一定的挑战性。接下来，我们看看如何使用事件与父组件通信。

### 步骤 2：与父组件通信

计数器的总和是一个变量，它将存储在 `MyCounters` 组件中，该组件汇集了所有计数器。每当某个计数器发生递增时，每个 `MyCounter` 组件都必须通知父组件 `MyCounters`。为此，`MyCounter` 子组件使用一个事件，由父组件 `MyCounters` 接收并处理。

首先，让我们看看 `MyCounters` 父组件如何接收并处理一个表示其总计数值应递增的事件。

**MyCounters 组件（文件 `src/components/MyCounters.vue`）**

```
import MyCounter from "./MyCounter.vue";
import { ref, defineProps } from "vue";
const props = defineProps(["nb"]);
const nb = props.nb || 1;
const total = ref(0);
const increment = (value) => {
total.value += value;
}
```

```
总计 : {{total}}
```

我们在 `MyCounters` 组件中添加了一个名为 `total` 的响应式变量，它将在接收到 `incr` 事件时递增。请注意 `@incr="increment"` 而不是 `@incr="increment()"` 的写法。使用 `"increment()"` 会假定 `increment()` 函数不接受任何参数。然而，在此例中，我们想要传递代表递增值的 `value` 参数。现在，让我们看看子组件 `MyCounter` 在向父组件触发事件（本例中为 `incr` 事件）时，如何传递一个值。

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```
import { ref, defineProps, defineEmits } from "vue"
const count = ref(0);
const props = defineProps(["index"]);
const index = props.index || 1;
// 定义向父组件使用的 "incr" 事件
const emit = defineEmits(["incr"]);
const increment = () => {
count.value++;
emit("incr", 1);   // 发送 "incr" 事件，并携带值 1
}
```

```
{{index}} - MyCounter 组件
响应式变量 count : {{count}}

count+1
```

`defineEmits()` 方法允许我们定义一个或多个组件中可用的事件。事件以字符串数组的形式描述，在本例中为 `["incr"]`。由于子组件在 `incr` 事件期间传递了一个值，因此有必要在父组件中使用 `@incr="increment"` 的语法来接收 `incr` 事件，而不能用 `@incr="increment()"`，后者无法让我们获取到传递过来的值。

让我们点击每个按钮来验证总和是否正确更新：

![vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史记录、书签、工具和帮助。窗口中显示文本“my counter component”，以及三个响应式变量 count 的值：4、3 和 2，并且有一个总计为 9。](img/616467_1_En_3_Fig7_HTML.jpg)

**图 3-7** 显示计数器的总和

## 使用 `provide()` 和 `inject()` 进行组件间通信

我们之前学习的这种使用事件与父组件通信，或使用 Props 与子组件通信的机制，是 Vue.js 提供的基本机制。然而，有时我们想要采用不同的方法，特别是当一个组件需要与并非其直接父组件的更上层父级通信时。当您希望向比直接子组件更远的后代组件传递 Props 时，情况也是如此。

当然，这可以通过在子组件间逐层传递事件或属性来实现。然而，中间组件将会被卷入与其无关的操作中。

Vue.js 提供了一个替代系统，使用 `provide()` 和 `inject()` 方法：

*   `provide(name, value)` 用于描述一个组件将什么内容以 `name` 为名提供给它的子组件（直接的或更下层的后代）。这可以包括响应式变量、属性（Props）、方法等。
*   `inject(name)` 允许后代树中的某个组件指定它想要使用由父组件通过 `provide(name)` 提供的内容。

由 `provide()` 提供的元素可以被那些通过 `inject()` 请求它们的子组件访问。

为了说明这一点，我们重新审视之前的例子。我们修改 `App` 组件，将响应式变量 `total` 集成进来，并将其从 `MyCounters` 组件中移除。现在，每次在 `MyCounter` 组件中点击“count+1”按钮，都需要更新位于根级 `App` 组件（而非 `MyCounters` 父组件）中的 `total` 变量。

### 步骤 1：使用 `provide()` 方法

我们使用 `provide(name, value)` 方法将 `total` 变量提供给后代组件使用。该值对后代组件树中的所有组件变为可访问。

`App` 组件可以编写如下：

**App 组件（`src/App.vue` 文件）**

```
import MyCounters from "./components/MyCounters.vue"
import { ref, provide } from "vue";
const total = ref(0);
// total 变量以 "total" 为名提供给后代组件使用
provide("total", total);
```

```
总计: {{total}}
```

现在，所提供的 `"total"` 功能可以在 `App` 组件的后代组件中使用，包括 `MyCounter` 组件。`inject()` 方法用于在将要使用这些功能的组件中获取它们。

### 步骤 2：使用 `inject()` 方法

现在让我们看看如何使用由 `provide()` 提供的功能。`inject()` 方法允许我们在将要使用这些功能的组件中获取它们。本例中，我们在 `MyCounter` 组件中使用它们。

`MyCounters` 组件不受影响，保持尽可能简单，仅展示所需的 `MyCounter` 组件。

**MyCounters 组件（文件 `src/components/MyCounters.vue`）**

```
import MyCounter from "./MyCounter.vue";
import { defineProps } from "vue";
const props = defineProps(["nb"]);
const nb = props.nb || 1;
```

`MyCounter` 组件被修改，以使用由 `App` 组件提供的 `"total"` 功能。这个 `"total"` 功能是一个在 `App` 组件中提供的响应式变量，用于在 `MyCounter` 组件中更新它。

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```
import { ref, defineProps, inject } from "vue"
const count = ref(0);
const props = defineProps(["index"]);
const index = props.index || 1;
// 访问 "total" 功能（它是一个响应式变量）
const total = inject("total");
const increment = () => {
count.value++;
total.value++;
}
```

```
{{index}} - MyCounter 组件
响应式变量 count: {{count}}

count+1
```

让我们验证其是否正常工作：

![vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史记录、书签、工具和帮助。](img/616467_1_En_3_Fig8_HTML.jpg)



### Vue 应用窗口截图

Vue 应用窗口的截图。工具栏包含以下工具：`文件`、`编辑`、`视图`、`历史`、`书签`、`工具`以及`帮助`。窗口中显示“我的计数器组件”文本，包含三个响应式变量值 5、4 和 1，以及总计值 10。

**图 3-8**  
使用 `provide()` 和 `inject()` 实现组件通信

### 本章小结

至此，你已经牢固掌握了 Vue.js 的基础知识，包括状态与事件管理、指令以及组件。然而，现代 Web 应用通常并非孤立运行；它们经常需要与远程服务器交互以获取或发送数据。

在下一章中，我们将向前迈出关键一步，探索如何通过 HTTP 请求与远程服务器通信。我们将通过构建一个实际应用来实践这些知识：该应用利用一个 REST API 检索并展示全球所有国家列表。你还将学习如何根据用户输入过滤这些数据。

---

