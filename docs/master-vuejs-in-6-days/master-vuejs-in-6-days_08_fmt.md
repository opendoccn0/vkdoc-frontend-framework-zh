# 2. 第二天：掌握 Vue.js 中的指令

在本章中，我们将深入探讨 Vue.js 中的指令，这是掌握这个前端库的关键元素。指令允许我们为页面上的 HTML 元素添加新功能。

我们将探索几个基本指令，例如 `v-bind`、`v-if`、`v-else`、`v-show` 和 `v-for`，并提供详细的步骤来理解它们的工作方式。

接下来，我们将重点介绍 `v-model` 指令，它对于表单中的双向数据绑定特别有用。

最后，我们将讨论 Vue.js 中修饰符的使用，修饰符允许我们修改指令的行为。

## 在 Vue.js 组件中使用属性

组件类似于 HTML 元素，并且可以拥有属性（也称为 props，即 properties 的缩写）。

让我们在 `MyCounter` 组件中使用两个新属性，分别命名为 `init` 和 `end`：

- `init` 属性指示计数器的初始值。如果未指定此属性，则其起始值视为 0。

- `end` 属性指示计数器的最终值。如果未指定此属性，则计数器不会停止。

只要计数器值（每秒递增一次）介于 `init` 和 `end` 值之间，计数器就会继续递增。一旦达到 `end` 值（如果在属性中指定了），计数器就会停止。

### 步骤 1：在 MyCounter 组件中使用 init 和 end 属性

使用带有 `init` 和 `end` 属性的 `MyCounter` 组件的示例如下：

从 10 数到 20 的计数器

```
如果像前面那样，属性值写在引号内（以字符串形式，"10" 和 "20"），
则它们是传递给 `MyCounter` 组件的字符串字面量。
为了在 `MyCounter` 组件中将属性值用作数值，
它将使用 JavaScript 函数 `parseInt(value)`，
如果该值本身不是数值，该函数会返回其数值表示。
我们将在下一节演示如何编写 `MyCounter` 组件的内容。
或者，也可以使用以下形式的 `MyCounter` 组件，
而不将属性表示为字符串：
```

从 10 数到 20 的计数器

```
在这种情况，数值 10 和 20 被传递给了 `MyCounter` 组件。
要表示一个从 10 开始但永不停止的计数器，则在 `MyCounter`
组件的定义中省略 `end` 属性：
```

从 10 数到无穷大的计数器

```
最后，要表示一个从 0 数到无穷大的计数器，则在 `MyCounter`
组件中不指定任何属性：
```

从 0 数到无穷大的计数器

```
还可以根据程序中初始化的变量的值来设置属性的值。例如，
如果我们定义了变量 `init` 并初始化为
值 10，我们可以在 `src/App.vue` 文件中编写：
```

从 `init` 变量初始化的计数器（文件 `src/App.vue`）

```
import MyCounter from './components/MyCounter.vue'
const init = 10;  // 变量 init 等于 10
```

`init` 变量在组件的 `<script>` 部分定义。通过在 `<template>` 部分编写 `:init="init"`，它可以在组件的 `<template>` 部分访问。语法 `:init="init"` 表示 `init` 属性（以 `:init` 表示）使用 `init` 变量（以 `"init"` 表示）的值进行初始化。属性名前的 “:” 符号表示将其后的值解释为 JavaScript 表达式。你也可以编写 `<MyCounter :init="init+3" />` 来使计数器从 13 开始计数，而不是 10，因为 `"init+3"` 是一个有效的 JavaScript 表达式。如果 JavaScript 表达式包含空格，则其值周围的引号是必需的。因此，编写 `="init"` 或 `=init` 是等价的表达式。

若要使用数值 10 初始化计数器，也可以编写以下内容：

将 `init` 属性初始化为数值 10

```
确实，为属性名指定 `:init` 而不是仅 `init`，
表示后面的值是一个 JavaScript 表达式，具体来说是数值 10 而不是字符串
"10"。
```

我们已经了解了如何以各种形式使用 `init` 和 `end` 属性来编写和使用 `MyCounter` 组件。现在，让我们探讨如何编写 `MyCounter` 组件以使其能够利用这些属性。

### 步骤 2：编写利用 init 和 end 属性的 MyCounter 组件

与 `MyCounter` 组件关联的代码必须考虑编写属性的各种可能形式。属性将在组件的 `<script setup>` 部分中定义，使用 Vue.js 的 `defineProps()` 方法。

带有 `init` 和 `end` 属性的 `MyCounter` 组件（文件 `src/components/MyCounter.vue`）

```javascript
import { ref, computed, onMounted, onUnmounted, defineProps } from 'vue';
let timer;
const props = defineProps(["init", "end"]);  // 声明 "init" 和 "end" 属性
const init = props.init || 0;    // 0: 默认值
const end = props.end || 0;  // 0: 默认值
const count = ref(parseInt(init));
const doubleCount = computed(() => count.value * 2);
const increment = () => {
  if (!end || count.value < parseInt(end)) {
    count.value++;
  }
};
const start = () => {
  timer = setInterval(() => {
    increment();
  }, 1000);
};
const stop = () => {
  clearInterval(timer);
};
onMounted(() => {
  start();
});
onUnmounted(() => {
  stop();
});
```

### MyCounter 组件

`init` : `{{init}}` => `end` : `{{end}}`

响应式变量 `count` : `{{ count }}`

计算属性 `doubleCount` : `{{ doubleCount }}`

`defineProps()` 方法通过在数组中指定每个属性的名称来使用。通过编写 `const init = props.init` 来获取属性的值时，必须为该属性提供一个默认值（在这里，通过编写 `props.init || 0` 指定为 0）。否则，无法将值提取到变量中。在这种情况下，将被迫在整个程序中使用 `props.init` 形式的 `init` 属性，这很不方便。提取到变量 `init` 和 `end` 中的属性值，随后在模板中使用 `{{init}}` 和 `{{end}}` 显示。例如，假设 `MyCounter` 组件的使用方式如下：

从 10 数到 20 的计数器（文件 `src/App.vue`）

```
import MyCounter from "./components/MyCounter.vue"
```

计数器从值 10 开始，到值 20 结束。让我们运行程序：

![](img/616467_1_En_2_Fig1_HTML.jpg)

一张网页浏览器窗口的截图，显示了一个名为 my counter component 的 Vue 应用，地址为 localhost:8080。它展示了 `init`: 10 等于或大于 `end`: 20。响应式变量 `count`，13。计算属性 `doubleCount`，26。浏览器标签页和地址栏也可见。

**图 2-1** 使用 `init` 和 `end` 属性

计数器从值 10 开始，当达到值 20 时会停止。

## 将对象作为属性传递

除了将 `init` 和 `end` 属性单独传递给 `MyCounter` 组件之外，这些值也可以通过一个 JavaScript 对象来传递。我们将新属性命名为 `limits`，它将取代 `init` 和 `end` 属性。`limits` 属性的形式将为 `{init: 10, end: 20}`。让我们演示如何在 `MyCounter` 组件中使用此属性。使用 `MyCounter` 组件的 `App` 组件修改如下：

使用 `MyCounter` 组件及其 `limits` 属性的 `App` 组件（文件 `src/App.vue`）

# Vue.js 组件属性与指令

## 使用 `limits` 属性的 `MyCounter` 组件

`limits` 属性的值被指定为一个对象 `{init: 10, end: 20}`。如果后面的值不包含空格，则为对象添加引号是可选的（这里必须使用引号，因为 `end` 属性前有一个空格）。为确保 Vue.js 将指定的值解释为 JavaScript 值（此处为对象），必须通过编写 `:limits` 而不是 `limits` 来表示。让我们看看 `MyCounter` 组件的代码是如何修改以适应新的 `limits` 属性的。

**使用 `limits` 属性的 `MyCounter` 组件（文件 `src/components/MyCounter.vue`）**

```javascript
import { ref, computed, onMounted, onUnmounted, defineProps } from 'vue';
let timer;
const props = defineProps(["limits"]);
const init = props.limits.init || 0;
const end = props.limits.end || 0;
const count = ref(parseInt(init));
const doubleCount = computed(() => count.value * 2);
const increment = () => {
  if (!end || count.value < end) {
    count.value++;
  }
};
const start = () => {
  timer = setInterval(() => {
    increment();
  }, 1000);
};
const stop = () => {
  clearInterval(timer);
};
onMounted(() => {
  start();
});
onUnmounted(() => {
  stop();
});
```

```html
MyCounter Component
init : {{init}} => end : {{end}}

Reactive variable count : {{ count }}

Computed variable doubleCount : {{ doubleCount }}
```

`limits` 属性在 `defineProps()` 方法中被定义为 `["limits"]`。`init` 值从 `props.limits.init` 获取，`end` 值从 `props.limits.end` 获取。当达到 `end` 值时，计数器停止：

![图 2-2 使用 `limits` 属性](img/616467_1_En_2_Fig2_HTML.jpg)

一张网页浏览器窗口的截图，显示了一个名为 my counter component 的 Vue 应用，地址为 `localhost:8080`。它展示了 `init`: 10 等于或大于 `end`: 20。响应式变量 `count`，20。计算属性 `doubleCount`，40。浏览器标签页和地址栏也可见。

我们已经了解了如何为 Vue.js 组件定义属性。Vue.js 还允许使用另一种形式的属性，称为指令。这些是强大的工具。现在让我们探索如何使用 Vue.js 提供的标准指令。在第 5 章中，我们将学习如何创建自己的指令，以扩展 Vue.js 的能力。

## Vue.js 中指令与属性的区别

Vue.js 指令的使用方式类似于属性。那么两者之间的区别是什么呢？

1.  属性表示一个静态值，即传递给其所处的组件或 HTML 元素的信息。在前面的例子中，我们使用 `init` 和 `end` 属性来静态地指示计数器的起始值和结束值。这同样适用于与 HTML 元素关联的 HTML 属性。例如，`class` 属性允许为它所处的 HTML 元素指定一个 CSS 类。

2.  另一方面，Vue.js 指令用于向 HTML 元素或 Vue.js 组件添加动态逻辑，以响应数据的变化或执行特定操作来响应事件。指令允许将 HTML 元素绑定到 Vue.js 应用的状态，使得用户界面能够根据应用数据和逻辑做出响应并具有交互性。

下面将要解释的 `v-show` 指令是 Vue.js 指令的一个简单例子。它以 `v-show="condition"` 的形式使用。此指令根据条件中指定的值来显示或隐藏它所处的元素。如果条件计算结果为 `true`，则显示该元素；否则，将其隐藏。这展示了指令的动态特性，与静态属性形成对比。

为了区分 Vue.js 指令和常规属性（HTML 属性或我们在组件中创建的属性，如前文提到的 `init` 和 `end` 属性），所有 Vue.js 指令都以前缀 `"v-"` 开头。例如 `v-if`、`v-show`、`v-bind`、`v-on` 等，我们将在下文解释这些指令。

让我们从 `v-bind` 指令开始。

## `v-bind` 指令

`v-bind` 指令允许使用具有响应性的属性值，类似于 HTML 中使用的响应式变量。

例如，让我们使用之前的计数器，点击“count+1”按钮后数值会递增。假设我们想在一个输入字段中显示计数器的值。为此，我们希望编写类似 `<input type="text" value="{{count}}" />` 的代码。确实，希望借助 `count` 变量的响应性，当计数器递增时，输入字段的值会被更新。

让我们在 `MyCounter` 组件的模板中编写这个。`MyCounter` 组件修改如下：

**在输入字段的 `value` 属性中显示 `count` 变量（文件 `src/components/MyCounter.vue`）**

```javascript
import { ref, computed } from "vue"
const count = ref(0);
const doubleCount = computed(() => count.value * 2);
const increment = () => {
  count.value++;
};
```

```html
MyCounter Component
Reactive variable count : {{ count }}  
Computed variable doubleCount : {{ doubleCount }}  
Input :   
count+1
```

显示 `MyCounter` 组件的 `App` 组件如下：

**`App` 组件（文件 `src/App.vue`）**

```javascript
import MyCounter from "./components/MyCounter.vue"
```

多次点击“count+1”按钮后，显示的结果如下：

![图 2-3 响应式变量在 `value` 属性中](img/616467_1_En_2_Fig3_HTML.jpg)

一个网页浏览器窗口的截图显示了一个 Vue 应用，标题为 `my counter component`，位于 `localhost:8080`。它展示了响应式变量 `count`，值为 6。计算变量 `doubleCount`，值为 12。输入框：`{{ count }}`。按钮：`count+1`。浏览器标签页和地址栏也同时显示。

计数器会递增，但输入框中显示的值不会反映这一变化。在 `value` 属性中使用 `{{count}}` 不会更新输入框的内容，输入框始终保持字符串 `"{{count}}"` 不变。为了用响应式变量 `count` 的值来初始化并更新输入框的 `value` 属性，必须使用一个名为 `v-bind` 的指令。`v-bind` 指令允许将属性的值与响应式变量的值进行绑定。因此，可以编写 `<input type="text" v-bind:value="count" />`，这将输入框的 `value` 属性绑定到响应式变量（在本例中是 `count` 变量）的值上。

`MyCounter` 组件的模板变为如下所示：

**在输入框的 `value` 属性中显示 `count` 变量（文件 `src/components/MyCounter.vue`）**

# Vue.js 响应式与组件属性

```javascript
import { ref, computed } from "vue"
const count = ref(0);
const doubleCount = computed(() => count.value * 2);
const increment = () => {
  count.value++;
};
```

```html
<h2>MyCounter Component</h2>
<p>Reactive variable count : {{ count }}</p>
<p>Computed variable doubleCount : {{ doubleCount }}</p>
<p>Input : <input type="text" v-bind:value="count" /></p>
<button @click="increment">count+1</button>
```

现在，我们根据响应式变量 `count` 的变化，实现了输入框的正确初始化和更新。

![图 2-4：使用 `v-bind` 指令将响应式变量绑定到 `value` 属性](img/616467_1_En_2_Fig4_HTML.jpg)

*一个网页浏览器窗口的截图显示了一个 Vue 应用，标题为 `my counter component`，位于 `localhost:8080`。它展示了响应式变量 `count`，值为 0。计算变量 `doubleCount`，值为 0。输入框：0。按钮：`count+1`。浏览器标签页和地址栏也同时显示。*

**图 2-4**

**使用 `v-bind` 指令将响应式变量绑定到 `value` 属性**

现在，输入框被初始化为响应式变量 `count` 的值（即 0）。由于 `count` 变量是响应式的，递增它会导致其显示值在任何使用它的地方都得到更新，包括输入框。

让我们点击 `count+1` 按钮几次：

![图 2-5：修改响应式变量 `count`](img/616467_1_En_2_Fig5_HTML.jpg)

*一个网页浏览器窗口的截图显示了一个 Vue 应用，标题为 `my counter component`，位于 `localhost:8080`。它展示了响应式变量 `count`，值为 5。计算变量 `doubleCount`，值为 10。输入框：5。按钮：`count+1`。浏览器标签页和地址栏也同时显示。*

**图 2-5**

**修改响应式变量 `count`**

输入框中显示的值会更新，以反映响应式变量 `count` 的值。`v-bind` 指令在模板中经常使用。因此，Vue.js 允许简化语法，写作 `:value="count"` 而不是 `v-bind:value="count"`。我们之前在编写 `:init="10"` 或 `:init="init"` 时已经使用过这种 `v-bind` 指令的简化形式。你也可以编写 `v-bind:value="count+3"`，因为值 `"count+3"` 是一个由 `v-bind` 解释的 JavaScript 表达式。此外，可以编写其简写形式 `:value="count+3"`，它等同于 `v-bind:value="count+3"`。

## 通过修改组件属性来刷新组件

以下示例演示了如何通过向组件属性传递新值来更新组件。

在这个场景中，我们希望 `count+1` 按钮集成到 `App` 组件中，而不是 `MyCounter` 组件中。这意味着 `App` 组件应该处理计数器的递增操作，并将此计数器值通过属性传递给 `MyCounter` 组件。每当 `App` 组件中的计数器值递增时，`MyCounter` 组件都会刷新以显示新值。

`App` 组件变为如下所示：

**App 组件 (文件 `src/App.vue`)**

```vue
<script setup>
import { ref, computed } from 'vue';
import MyCounter from './components/MyCounter.vue';
const count = ref(0);
const doubleCount = computed(()=>count.value*2);
const increment = () => {
  count.value++;
};
</script>

<template>
  <MyCounter :count="count" :double-count="doubleCount" />
  <button @click="increment">count+1</button>
</template>
```

递增计数器的逻辑在 `App` 组件中实现。计数器值（`count` 和 `doubleCount`）通过 `MyCounter` 组件的属性传递给它，`MyCounter` 组件随后显示这些值。每当 `MyCounter` 组件的某个属性被修改时，该组件都会刷新。

### 步骤 1：在 MyCounter 组件的 `<template>` 部分使用属性

使用传递过来的属性的 `MyCounter` 组件变为如下所示：

**MyCounter 组件 (文件 `src/components/MyCounter.vue`)**

```vue
<script setup>
import { defineProps } from "vue"
// 启用对模板中 count 和 doubleCount 属性的访问
defineProps(["count", "doubleCount"]);
</script>

<template>
  <h2>MyCounter Component</h2>
  <p>Reactive variable count : {{ count }}</p>
  <p>Computed variable doubleCount : {{ doubleCount }}</p>
  <p>Input : <input type="text" :value="count" /></p>
</template>
```

`defineProps(["count", "doubleCount"])` 方法标识了属性 `count` 和 `doubleCount`，之后它们可以直接按名称在 `<template>` 部分中使用。请注意，这里通常不需要 `defineProps()` 返回的 `props` 变量。只有在你想在 `<script setup>` 部分中使用属性值时，它才会有用。

让我们验证一切正常：

![图 2-6：通过属性更新计数器](img/616467_1_En_2_Fig6_HTML.jpg)

*一个网页浏览器窗口的截图显示了一个 Vue 应用，标题为 `my counter component`，位于 `localhost:8080`。它展示了响应式变量 `count`，值为 6。计算变量 `doubleCount`，值为 12。输入框：6。按钮：`count+1`。浏览器标签页和地址栏也同时显示。*

**图 2-6**

**通过属性更新计数器**

### 步骤 2：在 MyCounter 组件的 `<script setup>` 部分使用属性

如果你想在 `MyCounter` 组件的 `<script setup>` 部分中使用传递过来的 `count` 和 `doubleCount` 属性，你需要通过 `props` 变量直接访问它们，形式为 `props.count` 和 `props.doubleCount`。对应于这些属性的变量 `count` 和 `doubleCount` 只能在 `<template>` 部分中以这些名称使用。

让我们在 `<script setup>` 部分中使用 `props.count`。由于这个值会在每次递增时更新，我们在 `onUpdated()` 生命周期方法中显示它的值。

**在 `<script setup>` 中使用 `props.count` (文件 `src/components/MyCounter.vue`)**

```vue
<script setup>
import { defineProps, onUpdated } from "vue"
const props = defineProps(["count", "doubleCount"]);
console.log("setup : count = ", props.count);
onUpdated(() => {
  console.log("updated : count = ", props.count);
})
</script>

<template>
  <h2>MyCounter Component</h2>
  <p>Reactive variable count : {{ count }}</p>
  <p>Computed variable doubleCount : {{ doubleCount }}</p>
  <p>Input : <input type="text" :value="count" /></p>
</template>
```

我们在组件的 `<script setup>` 部分（创建时）以及每次更新时在 `onUpdated()` 方法中，都显示 `props.count` 的值。

![](img/616467_1_En_2_Fig7_HTML.jpg)

一个网页浏览器窗口的截图显示了一个 Vue 应用，标题为 `my counter component`，位于 `localhost:8080`。它展示了响应式变量 `count`，值为 6。计算变量 `doubleCount`，值为 12。输入框：6。按钮：`count+1`。下方，浏览器的开发者控制台已打开，展示了从 0 到 6 的 `count` 更新日志。

`图 2-7`

`在 <script setup> 中使用属性`

通过这个示例，我们可以观察到，更新组件的至少一个属性会刷新整个组件。

## `v-if` 与 `v-else` 指令

`v-if` 和 `v-else` 指令可以轻松地在组件的模板中编写条件测试。让我们使用之前计数器的例子，添加一个“开始”按钮来启动计数器。一旦通过点击“开始”按钮启动计数器，“开始”按钮就会被“停止”按钮取代，该按钮可以停止计数器。因此，通过交替点击显示的“开始”或“停止”按钮，计数器会根据其状态启动或停止。

`v-if` 和 `v-else` 指令将允许我们交替显示“开始”按钮或“停止”按钮：

- `v-if` 指令的使用方式是指定一个代表布尔值的 JavaScript 表达式。如果该表达式的值为 `true`，则使用了此指令的元素会被插入页面；否则不会。

- `v-else` 指令用于紧随其后的元素（在同一层级）。如果使用了 `v-if` 的元素没有被插入，那么使用了 `v-else` 指令的元素将被插入页面。

如果使用了 `v-else` 指令，它必须跟在带有 `v-if` 指令的元素后面。下面，`App` 组件被恢复为其初始状态：

**App 组件** **（文件 `src/App.vue` ）**

```vue
import MyCounter from './components/MyCounter.vue'
```

现在我们来编写 `MyCounter` 组件，它会交替显示“开始”和“停止”按钮。我们将首先以一种直观的方式编写代码，但这种方式行不通。然后，我们将看到为达到预期结果需要进行的修改。

### 第一步：以直观（但无法运行……）的方式编写 `MyCounter` 组件

基于我们先前的解释，很自然地会如下编写 `MyCounter` 组件：

**带有交替“开始”和“停止”按钮的 MyCounter 组件（文件 `src/components/MyCounter.vue` ）**

```vue
import { ref, computed } from "vue"
let timer = null;
const count = ref(0);
const doubleCount = computed(() => count.value * 2);
const increment = () => {
  count.value++;
};
const start= () => {
  timer = setInterval(() => increment(), 1000);
}
const stop = () => {
  clearInterval(timer);
  timer = null;
}

<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count : {{ count }}</p>
    <p>计算属性 doubleCount : {{ doubleCount }}</p>
    <button v-if="timer == null" @click="start">开始</button>
    <button v-else @click="stop">停止</button>
  </div>
</template>
```

有趣的部分是使用 `v-if` 和 `v-else` 指令编写的代码：

- 如果 `timer` 变量的值为 `null`，`v-if` 指令会显示“开始”按钮；当 HTML 页面初始显示时就是这样，因为 `timer` 变量被初始化为 `null`。

- 如果 `timer` 变量具有不同的值（即不是 `null`），`v-else` 指令会显示“停止”按钮。

这段代码看起来逻辑清晰且功能完整。让我们尝试查看得到的结果。当程序启动时，计数器为 0，并显示“开始”按钮。这对应了 `v-if` 指令的执行。

![](img/616467_1_En_2_Fig8_HTML.jpg)

一个网页浏览器窗口的截图，显示了一个标题为 my counter component 的 Vue 应用，地址为 localhost 8080。它显示了响应式变量 `count` 0，计算属性 `doubleCount` 0，以及一个开始按钮。浏览器标签页和地址栏也可见。

`图 2-8` 显示“开始”按钮

让我们点击“开始”按钮。计数器启动，并显示“停止”按钮：

![](img/616467_1_En_2_Fig9_HTML.jpg)

一个网页浏览器窗口的截图，显示了一个标题为 my counter component 的 Vue 应用，地址为 localhost 8080。它显示了响应式变量 `count` 3，计算属性 `doubleCount` 6，以及一个停止按钮。浏览器标签页和地址栏也可见。

`图 2-9` 计数器已启动

“停止”按钮被显示，对应 `v-else` 指令的执行。一切似乎都在正常工作。让我们点击“停止”按钮来停止计数器：

![](img/616467_1_En_2_Fig10_HTML.jpg)

一个网页浏览器窗口的截图，显示了一个标题为 my counter component 的 Vue 应用，地址为 localhost 8080。它显示了响应式变量 `count` 8，计算属性 `doubleCount` 16，以及一个停止按钮。浏览器标签页和地址栏也可见。

`图 2-10` 计数器已停止

点击“停止”按钮已经停止了计数器。然而，按钮标签仍然是“停止”，而它本应是“开始”。此外，再次点击按钮并不会重新启动计数器，计数器仍停留在停止时的值。所以这里有一个问题。让我们解释其原因并解决它。

### 第二步：修正后编写 `MyCounter` 组件（且功能正常！）

一个常见的错误是在指令中使用非响应式变量，就像我们看到的 `timer` 变量一样，它不是响应式的，但却在 `v-if` 指令中使用。由于 `timer` 变量不是响应式的，它的修改不会被 `v-if` 指令感知到，该指令只观察响应式变量的变化。我们只需要将 `timer` 变量转换为一个响应式变量，并修改使用它的代码，使用 `timer.value` 而不是 `timer`。

**将 `timer` 变量定义为响应式（文件 `src/components/MyCounter.vue` ）**

```vue
import { ref, computed } from "vue"
const timer = ref(null);
const count = ref(0);
const doubleCount = computed(() => count.value * 2);
const increment = () => {
  count.value++;
};
const start= () => {
  timer.value = setInterval(() => increment(), 1000);
}
const stop = () => {
  clearInterval(timer.value);
  timer.value = null;
}

<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count : {{ count }}</p>
    <p>计算属性 doubleCount : {{ doubleCount }}</p>
    <button v-if="timer == null" @click="start">开始</button>
    <button v-else @click="stop">停止</button>
  </div>
</template>
```

停止计数器后，“开始”按钮现在可见，并且计数器可以重新启动：

![](img/616467_1_En_2_Fig11_HTML.jpg)

一个网页浏览器窗口的截图，显示了一个标题为 my counter component 的 Vue 应用，地址为 localhost 8080。它显示了响应式变量 `count` 7，计算属性 `doubleCount` 14，以及一个开始按钮。浏览器标签页和地址栏也可见。

`图 2-11` 计数器可以重新启动

点击“开始”按钮会重新启动计数器：

![](img/616467_1_En_2_Fig12_HTML.jpg)

一个网页浏览器窗口的截图，显示了一个标题为`my counter component`的Vue应用，地址为`localhost 8080`。它显示了响应式变量`count` 12，计算属性`doubleCount` 24，以及一个停止按钮。浏览器标签页和地址栏也可见。

**图 2-12** 计数器已重新启动

## `v-show` 指令

`v-show` 指令与 `v-if` 指令类似。区别在于，`v-if` 仅在指令中指定的条件为 `true` 时才将元素插入页面，而 `v-show` 在所有情况下都会插入元素，但仅当条件为 `true` 时才显示它（`v-show` 指令使用元素的样式根据需要隐藏或显示它）。在上一个模板中使用 `v-show` 指令，我们可以这样编写：

**使用 `v-show` 指令（文件 `src/components/MyCounter.vue` ）**

```vue
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count : {{ count }}</p>
    <p>计算属性 doubleCount : {{ doubleCount }}</p>
    <button v-show="timer == null" @click="start">开始</button>
    <button v-show="timer != null" @click="stop">停止</button>
  </div>
</template>
```

`v-show` 指令与条件一起使用时，需要在第二个 `v-show` 指令中编写第一个条件的否定。使用 `v-if` 和 `v-else` 可以避免编写两个条件（只需在 `v-if` 指令中编写一个条件）。获得的结果与之前相同。

## `v-for` 指令

`v-for` 指令允许循环，从而可以将包含该指令的元素多次插入 HTML 页面。

`v-for` 指令的值可以根据需要以多种方式编写：

1. **第一种编写形式：** `v-for="i in n"`。这种编写形式允许从 1 循环到值 `n`。

2. **第二种编写形式：** `v-for="item, i in items"`。这种编写形式允许遍历 `items` 数组，并为数组中的每个元素 `item` 执行一个操作。

### 让我们首先研究 `v-for="i in n"` 这种写法，它允许从 1 循环到值 `n`。

#### 步骤 1：`v-for` 指令的 `v-for="i in n"` 形式

变量 `i` 对应循环中的索引（从 1 开始），而变量 `n` 对应循环中索引的最终值。

要使用这种形式的 `v-for` 指令，假设我们想像之前一样显示多个计数器。那么我们将创建一个新的 `MyCounters` 组件，该组件使用 `v-for` 指令集成多个 `MyCounter` 组件。例如，我们将编写 `<MyCounters :nb="3" />` 来表示我们希望在页面上显示三个 `MyCounter` 组件。`nb` 属性指示我们希望在 HTML 页面中显示多少个 `MyCounter` 组件。

`App` 组件被修改以显示 `MyCounters` 组件：

**显示 `MyCounters` 组件的 App 组件（文件 `src/App.vue`）**

```
import MyCounters from "./components/MyCounters.vue"
```

注意，如果我们指定 `:nb="3"` 而不是 `nb="3"`，这将允许将数字值 `3` 传递给 `MyCounters` 组件，而不是字符串 `"3"`。实际上，如果一个属性前面带有 ":" 符号，这意味着我们应该将（引号内外的）后续值解释为一个 JavaScript 表达式。

`MyCounters` 组件使用 `v-for` 指令来显示 `MyCounter` 组件：

**`MyCounters` 组件（文件 `src/components/MyCounters.vue`）**

```
import MyCounter from "./MyCounter.vue";
import { defineProps } from 'vue';
defineProps(["nb"]);
```

放置在元素上的 `v-for` 指令允许将该元素显示指令值中指定的次数（此处是从 1 到 `nb` 变量的值）。

`MyCounter` 组件与之前相同：

**`MyCounter` 组件（文件 `src/components/MyCounter.vue`）**

```
import { ref, computed } from "vue"
const timer = ref(null);
const count = ref(0);
const doubleCount = computed(() => count.value * 2);
const increment = () => {
  count.value++;
};
const start = () => {
  timer.value = setInterval(() => increment(), 1000);
}
const stop = () => {
  clearInterval(timer.value);
  timer.value = null;
}
```

`MyCounter` 组件

响应式变量 count : {{ count }}

计算属性变量 doubleCount : {{ doubleCount }}

开始

停止

让我们看看得到的结果：

![](img/616467_1_En_2_Fig13_HTML.jpg)

一个浏览器窗口的截图显示了一个带有编译错误的Vue应用。消息“compiled with problems”被突出显示，随后是来自文件 `my counters dot vue` 的两个 ESLint 错误的详细信息，包括缺少 `v-bind` 和一个未使用的变量 `i`。

**图 2-13** `v-for` 指令的误用

我们遇到了两个错误：

1.  使用 `v-for` 指令时，必须使用 `v-bind:key` 指令。

2.  在 `v-for="i in nb"` 指令中使用的变量 `i` 已被定义但未使用。

这些错误在开始开发 Vue.js 应用程序时相当常见。我们将在下一节中解释如何解决这些错误。在 `v-for` 指令中使用一个名为 `key` 的属性就足够了。

#### 步骤 2：在 `v-for` 指令中使用 Key 属性

之前的错误表明，使用 `v-for` 指令必须同时使用 `v-bind:key` 指令。此 `v-bind:key` 指令允许定义一个专用于 Vue.js 的特殊属性（`key` 属性），该属性为每个重复插入的元素提供一个唯一的键。

`key` 属性是 Vue.js 内部使用的属性，我们不能在它所定位的组件中使用它。

要解决之前的错误，只需指定一个 `key` 属性，其值为变量 `i`。由于变量 `i` 从 1 变化到 `nb`，每个插入的 `MyCounter` 组件的 `key` 属性将因此具有不同的值，这正是我们想要的。

通过这种方式使用 `key` 属性，我们同时解决了之前的两个错误。

**使用 `key` 属性（文件 `src/components/MyCounters.vue`）**

```
import MyCounter from "./MyCounter.vue";
import { defineProps } from 'vue';
defineProps(["nb"]);
```

`v-bind:key="i"` 指令可以简化写成 `:key="i"`。我们之前在解释 `v-bind` 指令时就已经说明了这种写法上的简化。

现在我们得到了以下结果：

![](img/616467_1_En_2_Fig14_HTML.jpg)

一个浏览器窗口的截图展示了一个Vue应用，其中有三个 `my counter` 组件的实例。每个实例都显示响应式变量 count 0、计算属性变量 double count 0 和一个开始按钮。地址栏中的URL是 `localhost 8080`。

**图 2-14** 在 `MyCounters` 组件中显示三个计数器

#### 步骤 3：关于 Key 属性的规则

无论指令的形式如何，使用 `v-for` 指令时 `key` 属性是必需的。以下是关于此属性的两条规则：

1.  `key` 属性的值在列表中必须是唯一的。

2.  并且这个值永远不应被修改（在列表更新的情况下）。

实际上，如果一个 `key` 属性的值被分配给了某个列表项，那么这个值必须始终为该列表项保留。Vue.js 使用这个值来确定某个列表项是否仍然存在于列表中，以便正确地刷新列表（在列表中添加和删除项目的情况下）。因此，如果像我们之前的例子那样，将列表项的索引用于 `key` 属性，那么这只在列表是静态的情况下有效（就像我们的例子中的情况）。

为了构建动态列表，通常建议使用与每个列表项关联的唯一 ID 标识符。

## 步骤 4：在使用 `v-for` 的组件中使用索引

假设我们想给之前的计数器编号，这里是从 1 到 3。`key` 属性包含了从 1 到 3 的值，但不能直接在组件中使用，因为 Vue.js 禁止这样做并会产生错误。`key` 属性确实仅供 Vue.js 内部使用。

为了解决这个问题，只需创建一个新的属性，例如命名为 `index`，它将具有相同的值。`index` 属性可以直接在 `MyCounter` 组件中使用。

`MyCounters` 组件被修改，以便在 `v-for` 指令之后设置 `index` 属性：

**在 `v-for` 指令之后设置的 `index` 属性（文件 `src/components/MyCounters.vue`）**

```
import MyCounter from "./MyCounter.vue";
import { defineProps } from 'vue';
defineProps(["nb"]);
```

`index` 属性被设置在 `MyCounter` 组件上，位于 `v-for` 指令之后。它的值将是变量 `i` 的值，因此分别是 1、2，最后是 3。

`index` 属性在 `MyCounter` 组件内部是可用。只需使用 `defineProps(["index"])` 方法检索此属性即可。

请注意，如果你编写 `defineProps(["key"])`，将导致错误，如前所述。

**在 `MyCounter` 组件中使用 `index` 属性（文件 `src/components/MyCounter.vue`）**

```
import { ref, computed, defineProps } from "vue"
const timer = ref(null);
const count = ref(0);
const doubleCount = computed(() => count.value * 2);
defineProps(["index"]);
const increment = () => {
  count.value++;
};
const start = () => {
  timer.value = setInterval(() => increment(), 1000);
}
const stop = () => {
  clearInterval(timer.value);
  timer.value = null;
}
```

`{{index}}` - MyCounter 组件

响应式变量 `count` : `{{ count }}`

计算属性变量 `doubleCount` : `{{ doubleCount }}`

开始

停止

计数器现在已编号：

![img/616467_1_En_2_Fig15_HTML.jpg](img/616467_1_En_2_Fig15_HTML.jpg)

一个浏览器窗口的截图展示了一个 Vue 应用，其中有三个 `my counter` 组件的实例，每个实例前面标有 1、2 和 3。每个实例都显示响应式变量 `count` 0、计算属性变量 `double count` 0 和一个开始按钮。地址栏中的 URL 是 `localhost 8080`。

**图 2-15** 计数器编号

好的，作为一名高级文档工程师和翻译员，我将严格遵循您的注意事项，将给定的英文文本翻译成中文。

### 带有显示 `init` 和 `end` 属性的计数器

计数器现在从 1 开始编号。当然，每个计数器独立启动和停止。例如，让我们启动第二个计数器：

![img/616467_1_En_2_Fig16_HTML.jpg](img/616467_1_En_2_Fig16_HTML.jpg)

一个浏览器窗口的截图展示了一个 Vue 应用，其中包含三个 `MyCounter` 组件实例，每个实例分别以 1、2、3 为前缀。实例 1 和实例 3 显示响应式变量 `count` 为 0，计算属性 `doubleCount` 为 0，以及一个启动按钮。实例 2 显示响应式变量 `count` 为 4，计算属性 `doubleCount` 为 8，以及一个停止按钮。

**图 2-16** 计数器 2 已启动

我们之前已经了解了如何使用 `v-for="i in n"` 形式的 `v-for` 指令，它允许从 1 循环到 `n`。现在，让我们探索如何使用另一种形式的 `v-for` 指令（即 `v-for="(item, i) in items"`）来遍历元素数组。

## 步骤 5：`v-for` 指令的形式 `v-for="(item, i) in items"`

`v-for` 指令的第二种形式允许遍历由变量 `items` 表示的数组。数组中的每个元素由变量 `item` 表示。变量 `i` 对应元素在数组中的索引，从 0 开始（不同于之前从 1 开始的形式）。可以省略括号，将指令写成 `v-for="item, i in items"`，如果未使用索引 `i`，也可以写成 `v-for="item in items"`。

假设变量 `items` 是一个数组，它为每个计数器指示了起始值（`init` 属性）和结束值（`end` 属性）。在以下组件代码中，变量 `items` 被引用为 `limits`：

`App` 组件如下：

**App 组件（文件 `src/App.vue`）**

```
import MyCounters from './components/MyCounters.vue'
const limits = [
  {init: 0, end: 10},
  {init: 5},
  {end: 10}
];
```

`limits` 数组是一个对象 `{ init, end }` 的数组，为每个计数器指示其初始值（`init`）和终结值（`end`）：

-   如果未指定初始值 `init`，则视为 0。

-   如果未指定终结值 `end`，则视为无限（计数器没有结束限制）。

`App` 组件以 `<MyCounters :limits="limits" />` 的形式整合了 `MyCounters` 组件。这样，`limits` 数组作为 `limits` 属性传递给 `MyCounters` 组件，并在该组件内部使用。

`MyCounters` 组件根据 `limits` 数组的内容显示 `MyCounter` 组件：

**MyCounters 组件（文件 `src/components/MyCounters.vue`）**

```
import MyCounter from "./MyCounter.vue";
import { defineProps } from 'vue';
defineProps(["limits"]);
```

`MyCounter` 组件接收 `index` 和 `limit` 属性：

-   `index` 属性表示元素在列表中的索引，从 0 开始。

-   `limit` 属性对应于 `limits` 数组中定义的对象 `{ init, end }`。

`MyCounter` 组件被稍作修改，以显示通过 `limit` 属性接收到的 `init` 和 `end` 参数。如果未传递初始值（`init`），则显示为 0。如果未传递终结值（`end`），则显示“infinity”。

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```
import { ref, computed, defineProps } from "vue"
const props = defineProps(["limit", "index"]);
const init = props.limit.init || 0;        // 0 if no init indicated
const end = props.limit.end || undefined;  // undefined if no end indicated
const timer = ref(null);
const count = ref(init);
const doubleCount = computed(() => count.value * 2);
const increment = () => {
  if (end == undefined || count.value < end) {
    count.value++;
  } else {
    stop();
  }
}
const start = () => {
  if (timer.value == null) {
    timer.value = setInterval(() => increment(), 1000);
  }
}
const stop = () => {
  clearInterval(timer.value);
  timer.value = null;
}
```

此处显示了三个计数器：

![img/616467_1_En_2_Fig17_HTML.jpg](img/616467_1_En_2_Fig17_HTML.jpg)

一个浏览器窗口的截图展示了一个 Vue 应用，其中有 3 个`MyCounter`组件实例，分别以 0、1、2 为前缀。实例 0，`init = 0`，`end = 10`，计数为 0，并有一个启动按钮。实例 1，`init = 5`，`end = infinity`，计数为 5 和 10，并有一个启动按钮。实例 2，`init = 0`，`end = 10`，计数为 0，并有一个启动按钮。

图 2-17 带有显示 `init` 和 `end` 属性的计数器

每个计数器现在都显示了 `init` 和 `end` 属性，这些属性是从 `MyCounter` 组件的 `limit` 属性中获取的。

## `v-model` 指令

我们之前学习的 `v-bind` 指令允许在与该变量关联的响应式变量被修改时，更新与该变量关联的属性。例如，指令 `<input v-bind:value="count" />` 会在响应式变量 `count` 改变时更新输入字段的 `value` 属性。因此，输入字段的内容会自动更新。相反，修改输入字段的 `value` 属性并不会更新关联的响应式变量 `count`。为了实现这一点，需要使用 `v-model` 指令。

`v-model` 指令支持双向绑定（属性到变量和变量到属性），而 `v-bind` 指令只允许单向修改（变量到属性）。

### 步骤 1：`v-bind` 和 `v-model` 指令的区别

为了观察 `v-bind` 和 `v-model` 指令之间的行为差异，让我们使用 `MyCounter` 组件，它显示响应式变量 `count` 和两个输入字段：

-   第一个输入字段由 `v-bind` 管理。

-   第二个输入字段由 `v-model` 管理。

`MyCounter` 组件直接插入到 `App` 组件中：

**App 组件（文件 `src/App.vue`）**

```javascript
import MyCounter from './components/MyCounter.vue'
```

`MyCounter` 组件如下所示：

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```javascript
import { ref, computed } from "vue"
const count = ref(0);
const doubleCount = computed(() => count.value * 2);
```

确实，要使用 `v-bind` 指令，您可以简化语法，用 `:value="count"` 代替 `v-bind:value="count"`。

在程序执行期间，响应式变量（此处为 0）的值会初始化两个输入字段的内容。这是通过 `v-bind` 指令的功能实现的，值得注意的是，`v-model` 指令也包含了 `v-bind` 的行为。

![](img/616467_1_En_2_Fig18_HTML.jpg)

一个网页浏览器窗口的截图显示了一个 Vue 应用，标题为 my counter component，地址为 localhost:8080。它展示了响应式变量 `count` 为 0，计算属性 `double count` 为 0。使用 `v-bind` 的 `count` 输入值为 0。使用 `v-model` 的 `count` 输入值为 0。浏览器标签页和地址栏也可见。

图 2-18 输入字段的初始化（`v-bind` 操作）

当修改输入字段中的值时，`v-bind` 和 `v-model` 指令之间的区别就变得明显了。如果您使用 `v-bind` 指令修改第一个输入字段，响应式变量 `count` 不会更新：

![](img/616467_1_En_2_Fig19_HTML.jpg)

一个网页浏览器窗口的截图显示了一个 Vue 应用，标题为 my counter component，地址为 localhost:8080。它展示了响应式变量 `count` 为 0，计算属性 `double count` 为 0。使用 `v-bind` 的 `count` 输入值为 12345。使用 `v-model` 的 `count` 输入值为 0。浏览器标签页和地址栏也可见。

图 2-19 使用 `v-bind` 修改输入字段

的确，由 `v-bind` 指令管理的属性在关联的响应式变量被修改时会更新，但反之则不然。因此，修改输入字段的 `value` 属性不会改变关联的响应式变量 `count`。另一方面，如果你使用 `v-model` 指令修改第二个输入字段，响应式变量 `count`（得益于 `v-model`）会更新，从而导致使用 `v-bind` 的第一个输入字段被修改（这是由于 `v-bind` 指令的行为）。

![](img/616467_1_En_2_Fig20_HTML.jpg)

浏览器窗口截图显示了一个 Vue 应用，标题为“my counter component”，地址为 localhost:8080。图中展示了响应式变量 `count` 为 123、计算变量 `double count` 为 246、使用 `v-bind` 的输入字段 `count` 为 123、使用 `v-model` 的输入字段 `count` 为 123。浏览器标签页和地址栏也可见。

图 2-20 使用 `v-model` 修改输入字段

### 步骤 2：在表单中使用 `v-model` 指令

我们已经看到了 `v-model` 指令在管理输入字段方面的实用性，它能自动将输入字段的内容捕获到响应式变量中。`v-model` 指令广泛用于输入表单，以轻松检索表单中输入/选中/选择的值。每个表单字段只需通过 `v-model` 指令连接到响应式变量。

让我们使用 `v-model` 指令来检索并显示表单中输入的信息，允许输入以多种形式展示的信息：

*   用于输入人名的文本字段

*   用于选择出生年份的选择列表

*   用于选择婚姻状况的单选按钮

*   最后，用于接受使用条款和一般销售条件的复选框

![](img/616467_1_En_2_Fig21_HTML.jpg)

浏览器窗口截图显示了一个带有输入表单的 Vue 应用。表单字段包括姓名、出生日期和婚姻状况。两个复选框用于接受使用条款和销售条件。下方名为“reactive variables”的部分列出了姓名、出生日期、婚姻状况和接受条件。URL 为 localhost:8080。

图 2-21 由 `v-model` 管理的输入表单

将 `v-model` 指令与表单中的字段结合使用的优势在于，修改每个字段会立即更新与该字段关联的响应式变量。与每个字段关联的响应式变量的值会显示在表单下方。

![](img/616467_1_En_2_Fig22_HTML.jpg)

浏览器窗口截图显示了一个带有输入表单的 Vue 应用，表单字段包括姓名、出生日期、婚姻状况以及使用条款的复选框。表单已填写，姓名为 Wilson，出生日期为 1985，婚姻状况为已婚，两个复选框均已勾选。下方名为“reactive variables”的部分显示输入的数据。

图 2-22 根据输入更新的响应式变量

每个表单字段通过 `v-model` 链接到响应式变量，从而可以检索表单中的当前输入或选择。让我们探讨如何根据字段类型（输入字段、选择列表、单选按钮或复选框）来管理每个表单字段。我们将使用一个名为 `MyForm` 的新组件，其中包含之前的显示内容。组件文件 `MyForm.vue` 创建在 `src/components` 目录中。`MyForm` 组件被插入到 `App` 组件中：

**使用 `MyForm` 组件的 App 组件（文件 `src/App.vue`）**

```javascript
import MyForm from "./components/MyForm.vue"
```

### 步骤 3：使用 `v-model` 管理输入字段

这种情况就是我们之前研究过的，它作为对 `v-model` 指令的介绍。`MyForm` 组件变成了以下形式：

**`MyForm` 组件中的输入字段（文件 `src/components/MyForm.vue`）**

```vue
import { ref } from "vue"
const name = ref("");

Input Form
Name:

Reactive Variables
name: {{name}}

h3 {
background-color: gainsboro;
padding: 5px;
}
```

在字段中输入数据后，你会得到：

## 管理表单输入与选项

![浏览器窗口截图显示了 localhost:8080 上的 Vue 应用，包含一个带有姓名字段的输入表单。输入的姓名为 Wilson。下方，一个名为“reactive variables”的部分显示了姓名 Wilson。浏览器标签页和地址栏也可见。](img/616467_1_En_2_Fig23_HTML.jpg)

图 2-23 在表单中输入姓名

### 步骤 4：使用 `v-model` 管理选择列表

现在，让我们看看如何获取列表中的选中值，例如出生年份。

**`MyForm` 组件中的选择列表（文件 `src/components/MyForm.vue`）**

```vue
import { ref } from "vue"
const name = ref("");
let dates = [];
for (let year=2023; year > 1900; year--) dates.push(year);
const birthdate = ref("");

Input Form
Name:

Date of Birth:

{{date}}

Reactive Variables
name: {{name}}

birthdate: {{birthdate}}

h3 {
background-color: gainsboro;
padding: 5px;
}
```

`v-model` 指令用于 `<select>` 元素。列表中的每一年都使用 `v-for` 指令显示，该指令迭代 `"date in dates"`。`dates` 数组先前已在组件的 `<script setup>` 部分中填充。如果从列表中选择了某个日期，则选中的日期会显示在响应式变量 `birthdate` 中：

![浏览器窗口截图显示了 localhost:8080 上的 Vue 应用，包含一个带有姓名和出生日期字段的输入表单。输入的姓名为 Wilson，出生日期为 1985。下方，一个名为“reactive variables”的部分显示了姓名 Wilson 和出生日期 1985。浏览器标签页和地址栏也可见。](img/616467_1_En_2_Fig24_HTML.jpg)

**图 2-24** 在表单中选择日期

### 步骤 5：使用 `v-model` 管理单选按钮

现在，让我们看看如何获取选中的单选按钮的值。这里，单选按钮用于选择婚姻状况：已婚、单身、离异、丧偶。列表中一次只能选中一个单选按钮。

**管理表单中的单选按钮（文件 `src/components/MyForm.vue`）**

```vue
import { ref } from "vue"
const name = ref("");
let dates = [];
for (let year=2023; year > 1900; year--) dates.push(year);
const birthdate = ref("");
const maritalStatus = ref("");

Input Form
Name:

Date of Birth:

{{date}}

Marital Status:

Married

Single

Divorced

Widowed

Reactive Variables
name: {{name}}

birthdate: {{birthdate}}

maritalStatus: {{maritalStatus}}

h3 {
background-color: gainsboro;
padding: 5px;
}
```

`v-model` 指令应用于每个 `<input type="radio">` 元素。相同的响应式变量 `maritalStatus` 与每个元素关联。

![浏览器窗口截图显示了 localhost:8080 上的 Vue 应用，包含一个带有姓名、出生日期和婚姻状况字段的输入表单。输入的姓名为 Wilson，出生日期为 1985，婚姻状况选择为单身。下方，一个名为“reactive variables”的部分显示了姓名 Wilson、出生日期 1985 和婚姻状况 S。](img/616467_1_En_2_Fig25_HTML.jpg)

**图 2-25** 管理表单中的单选按钮

### 步骤 6：使用 `v-model` 管理复选框

最后，让我们看看如何处理表单中的复选框。这里使用了两个复选框，它们可以独立选中：

*   第一个复选框表示已阅读使用条款。

*   第二个复选框表示已接受一般销售条款和条件。

**管理表单中的复选框（文件 `src/components/MyForm.vue`）**

```vue
import { ref } from "vue"
const name = ref("");
let dates = [];
for (let year=2023; year > 1900; year--) dates.push(year);
const birthdate = ref("");
const maritalStatus = ref("");
const acceptConditions = ref([]);

Input Form
Name:

Date of Birth:

{{date}}

Marital Status:

Married

Single

Divorced

Widowed

I have read the terms of use.

I accept the general terms and conditions of sale.

Reactive Variables
name: {{name}}

birthdate: {{birthdate}}

maritalStatus: {{maritalStatus}}

acceptConditions: {{acceptConditions}}

h3 {
background-color: gainsboro;
padding: 5px;
}
```

### 响应式变量 `acceptConditions`

响应式变量 `acceptConditions` 用于存储两个复选框的值，初始化为空数组 `[]`。根据被选中的复选框，其值会自动添加到 `acceptConditions` 数组中。

![](img/616467_1_En_2_Fig26_HTML.jpg)

浏览器窗口截图展示了一个 Vue 应用，其中包含一个输入表单，包括姓名、出生日期、婚姻状况字段以及使用条款复选框。表单已填写：姓名为 Wilson，出生日期为 1985，婚姻状况为单身。两个复选框均被勾选。下方标题为“响应式变量”的区域显示了输入的数据。

**图 2-26** 处理表单中的复选框

## 在 Vue.js 中使用修饰符

Vue.js 中的某些指令可以带有所谓的修饰符。这些修饰符允许修改指令的默认行为。

以上文提到的 `v-model` 指令为例。它有以下修饰符：

*   `lazy`：`lazy` 修饰符改变了与该指令关联的响应式变量的更新行为。它仅在离开输入字段时更新变量，而不是每输入一个字符就更新一次。使用 `lazy` 修饰符时，Vue.js 会考虑 `change` 事件（用于更新关联的响应式变量），而不是 `input` 事件。

*   `trim`：`trim` 修饰符在更新关联的响应式变量时，会移除输入字段前后的空格。

修饰符的使用方式是在关联指令名称之后，加上 `.` 字符前缀。例如，可以写成 `v-model.trim="count"` 或 `v-model.lazy="count"`。此外，还可以通过编写 `v-model.trim.lazy="count"` 来组合多个修饰符。

让我们在上一个例子的姓名输入字段中，为 `v-model` 指令使用 `lazy` 修饰符。`MyForm` 组件经过修改，以适配指令中的 `lazy` 修饰符。

**使用 `lazy` 修饰符（文件 `src/components/MyForm.vue`）**

```vue
import { ref } from "vue"
const name = ref("");

输入表单
姓名：

响应式变量
name: {{name}}

h3 {
background-color: gainsboro;
padding: 5px;
}
```

让我们在与 `v-model` 关联的输入字段中输入一个姓名：

![](img/616467_1_En_2_Fig27_HTML.jpg)

浏览器窗口截图展示了一个运行在 localhost 8080 上的 Vue 应用，其中包含一个带有姓名输入字段的表单。输入的姓名为 Wilson。下方标题为“响应式变量”的区域显示了一个没有附加信息的姓名字段。浏览器标签页和地址栏也可见。

**图 2-27** 使用 "lazy" 修饰符修改输入字段

现在，我们可以看到，响应式变量不再像 `v-model` 指令通常的行为那样随着我们输入而更新。然而，一旦我们离开输入字段，响应式变量 `name` 就会更新。

![](img/616467_1_En_2_Fig28_HTML.jpg)

浏览器窗口截图展示了一个运行在 localhost 8080 上的 Vue 应用，其中包含一个带有姓名输入字段的表单。输入的姓名为 Wilson。下方标题为“响应式变量”的区域显示了姓名 Wilson。浏览器标签页和地址栏也可见。

**图 2-28** 离开输入字段时更新响应式变量

根据所使用的指令，有许多可用的修饰符。也可以创建新的修饰符（参见第 5 章）。

### 本章小结

本章让我们深入理解了 Vue.js 中的指令，从使用属性到掌握 `v-bind`、`v-if` 和 `v-model` 等指令。这些技能是构建健壮且可维护的 Vue.js 应用的基础。下一章将引导我们学习处理 `DOM` 事件，这是增强 Vue.js 应用交互性的关键技能。