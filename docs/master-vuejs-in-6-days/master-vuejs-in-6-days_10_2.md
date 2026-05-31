# 6. 第 6 天：掌握在 Vue.js 中创建组合式函数

正如上一章所见，创建新指令可以简化指令所作用的 HTML 元素的操作。在本章中，我们将探讨组合式函数。组合式函数也称为组合函数。在 Vue.js 组件中定义的组合式函数用于将应用逻辑封装为可复用的函数。因此，它们更侧重于组件内部逻辑和数据管理。

## 为什么创建组合式函数？

在 Vue.js 应用中创建组合式函数具有多种优势，具体如下：

1.  **代码复用性**：组合式函数允许将功能分组为可复用模块。这意味着只需编写一次功能，即可在应用的多个组件中使用，无需重复编写。
2.  **状态管理**：组合式函数对于管理应用状态特别有用。状态管理被封装在一个组合函数中，使数据管理更加一致和可预测。这也有助于处理应用的全局状态。
3.  **易于测试**：组合式函数易于隔离测试。
4.  **可扩展性**：组合式函数促进了应用的可扩展性。在组合函数中添加新功能或修改现有逻辑，而无需修改众多组件。

组合式函数是提升 Vue.js 应用结构、可维护性和代码复用的强大工具。

## 组合式函数与指令的区别

创建组合式函数能让我们更好地编写 Vue.js 组件代码，这与指令的作用类似。然而，指令和组合式函数的使用方式不同。指令有助于在组件的`<template>`部分编写 HTML 代码，最大限度地简化这部分代码。组合式函数则有助于在组件的`<script setup>`部分编写 JavaScript 代码，从而能够使用在名为组合式函数的函数中定义的功能。因此，凭借创建新指令和创建组合式函数的能力，Vue.js 使我们能够更有效地编写构建 Vue.js 组件的全部代码。

## 创建一个 Vue.js 组合式函数

一个 Vue.js 组合式函数就是一个 JavaScript 函数。与任何函数一样，它可能有可选输入参数，也可能返回一个结果。组合式函数旨在提供服务。当我们确定需要在组件中提供某项服务时，就会创建一个组合式函数。该服务也可能在其他组件中使用，从而使我们的组合式函数更加有用。由于组合式函数旨在提供服务，习惯上其名称以单词`use`开头，后跟赋予组合式函数的名称。

例如：

1.  `useCounter()`：此组合式函数管理`MyCounter`组件中的动作（计数器递增、递减）。
2.  `useFetch()`：此组合式函数执行 HTTP 请求并从远程服务器检索信息。

因此，要创建一个组合式函数，必须先问以下几个问题：
1.  它的参数是什么？
2.  它返回哪些数据或功能？

这些问题有助于确定与组合式函数关联的 JavaScript 函数的参数和返回值。每当你想创建新的组合式函数时，都需要问这些问题。由于一个组合式函数可以在多个组件中使用，传统做法是将组合式函数归类到`src`目录下的`composables`目录中。让我们通过一个简单的例子，看看如何创建`useCounter()`组合式函数来管理`MyCounter`组件。

### 第一步：创建 `useCounter()` 组合式函数

`useCounter()` 组合式函数管理与`MyCounter`组件关联的计数器的增减。如果不使用组合式函数，我们在第 1 章编写的`MyCounter`组件如下：

**MyCounter 组件 (文件 `src/components/MyCounter.vue`)**

```javascript
import { ref } from 'vue';

const count = ref(0);
const increment = () => {
  count.value++;
};
const decrement = () => {
  count.value--;
};
```

计数器的 `increment()` 和 `decrement()` 函数是在组件的 `<script setup>` 部分中定义的。然后在组件的 `<template>` 部分中使用它们。组合式函数背后的理念是将数据管理外部化为称为组合式函数的外部函数。这些组合式函数随后将可供需要它们的组件使用。

在 `MyCounter` 组件的情况下，我们将 `count` 变量的管理（包括其增减操作）外部化为一个名为 `useCounter()` 的组合式函数。让我们检查一下 `useCounter()` 组合式函数的参数和可能的返回值。因此，`useCounter()` 组合式函数：

1.  将有一个 `init` 参数，它是计数器的初始化值。


2.  `useCounter()` 会返回当前计数器值 `count`（在可组合函数中管理，因此作为返回值提供），以及允许递增或递减计数器值的函数 `increment()` 和 `decrement()`。这些元素在使用了该可组合函数的组件中可被访问。

我们来编写使用 `useCounter()` 可组合函数的 `MyCounter` 组件。

**在 `MyCounter` 组件中使用 `useCounter()` 可组合函数（文件 `src/components/MyCounter.vue`）**

```vue
import useCounter from "../composables/useCounter.js"
const [count, increment, decrement] = useCounter(0);  // 0 = 计数器的初始值

MyCounter Component
Reactive variable count : {{ count }}

count+1
&nbsp;
count-1
```

得益于使用了 `useCounter()` 可组合函数，`MyCounter` 组件的 `<script setup>` 部分现在变得更简洁：

1.  首先，将 `useCounter()` 可组合函数导入组件。
2.  调用可组合函数的 `useCounter(0)` 函数，传入初始值 0，并以数组形式返回值 `[count, increment, decrement]`，这些值分别对应计数器的当前值、计数器的 `increment()` 和 `decrement()` 函数。

随后，`count` 变量以及 `increment()` 和 `decrement()` 函数被用于组件模板中。当点击组件的“count+1”或“count-1”按钮时，会调用这些函数。
`useCounter()` 可组合函数创建在 `src/composables` 目录下的 `useCounter.js` 文件中。其内容如下：

**`useCounter()` 可组合函数（文件 `src/composables/useCounter.js`）**

```javascript
import { ref } from "vue";
const useCounter = (init) => {
const count = ref(init);
const increment = () => {
count.value++;
}
const decrement = () => {
count.value--;
}
return [count, increment, decrement];
}
export default useCounter;
```

显然，响应式变量 `count` 的完整管理都集成在了可组合函数中，这简化了 `MyCounter` 组件的代码。
我们来验证组件是否正常工作：

![](img/616467_1_En_6_Fig1_HTML.jpg)

**图 6-1** `useCounter()` 可组合函数

**步骤 2：将可组合函数的数据作为数组还是对象返回？**
在前面的例子中，我们看到 `useCounter()` 可组合函数返回了一个数组 `[count, increment, decrement]`。或者，我们也可以返回一个对象 `{count, increment, decrement}`。

**作为数组使用**
如果在可组合函数中使用 `return [count, increment, decrement]`，我们就规定了返回数组元素的顺序。在使用该可组合函数的组件中，必须按照相同的顺序使用这些元素，但可以不在同一名称下使用。

因此，在 `MyCounter` 组件中，我们可以这样写：

```javascript
const [count1, increment1, decrement1] = useCounter(0);
```

然后，`count1` 变量以及 `increment1()` 和 `decrement1()` 函数就可以在组件中使用了。
此外，如果组件不使用可组合函数返回的某个元素，可以这样写：

如果 `MyCounter` 组件不使用可组合函数返回的 `increment()` 函数：

```javascript
const [count, , decrement] = useCounter(0);  // increment 未被使用
```

**作为对象使用**
如果在可组合函数中使用 `return {count, increment, decrement}`，那么返回对象中使用的名称在使用时不能被更改。但是，对象中属性的顺序不再重要。

因此，在 `MyCounter` 组件中，我们可以这样写：

```javascript
const {decrement, increment, count} = useCounter(0);
```

返回元素的顺序改变了，但它们的名称没有改变，因为对象属性的名称是不可修改的，而它们的出现顺序无关紧要。因此，对象 `{key1, key2}` 等同于对象 `{key2, key1}`。
因此，可组合函数可以以数组或对象的形式返回数据，并带有上述提到的约束。然而，在接下来的例子中，我们会看到以数组形式返回数据比以对象形式返回数据更为明智。

**改进 Vue.js 可组合函数**
我们现在将看到，如何基于之前的可组合函数，对其进行增强以提供新功能。

我们将从 `useCounter()` 可组合函数开始，创建两个新的、将在 `MyCounter` 组件中使用的可组合函数。它们是以下可组合函数：

1.  `useCounterMax()`：该可组合函数允许设置计数器的最大值，不得超过该值。
2.  `useCounterMaxWithError()`：该可组合函数与前一个类似，但如果试图超过最大值，则会显示一条错误消息。

让我们先创建 `useCounterMax()` 可组合函数。

**步骤 1：`useCounterMax()` 可组合函数**
该可组合函数以 `useCounterMax(init, max)` 的形式使用，并允许在计数器达到参数中指定的最大值时阻止其递增。
使用此可组合函数的 `MyCounter` 组件编写如下：

**在 `MyCounter` 组件中使用 `useCounterMax()` 可组合函数（文件 `src/components/MyCounter.vue`）**

```vue
import useCounterMax from "../composables/useCounterMax"
const init = 1;
const max = 5;
const [count, increment, decrement] = useCounterMax(init, max);

MyCounter Component
Reactive variable count: {{ count }}

Maximum value: {{max}}

count+1
&nbsp;
count-1
```

`MyCounter` 组件的代码与前一个几乎相同。我们只是导入了新的 `useCounterMax()` 可组合函数，并在模板中显示了不应超过的最大值。

`useCounterMax()` 可组合函数返回与之前的 `useCounter()` 可组合函数相同的信息：

*   `count` 变量对应响应式变量的值。
*   `increment()` 函数在可能的情况下递增变量（即，如果未达到最大值）。
*   `decrement()` 函数递减变量。

我们来编写新的 `useCounterMax(init, max)` 可组合函数。它利用了之前编写的 `useCounter(init)` 可组合函数。

**`useCounterMax()` 可组合函数（文件 `src/composables/useCounterMax.js`）**

```javascript
import useCounter from "../composables/useCounter";
const useCounterMax = (init, max) => {
const [count, increment, decrement] = useCounter(init);
const incrementMax = () => {
if (count.value >= max) {
return;  // 避免递增
}
else {
increment();  // 递增
}
}
return [count, incrementMax, decrement];
}
export default useCounterMax;
```

新的 `useCounterMax()` 可组合函数使用了旧的 `useCounter()` 可组合函数。只有 `increment()` 函数被修改了，这里命名为 `incrementMax()` 以作区分。如果达到最大值，我们不进行递增；否则，我们通过调用旧的 `useCounter()` 可组合函数中可用的 `increment()` 函数来进行递增。
因为我们以数组形式返回可组合函数的数据，所以在新可组合函数中只需要遵守返回数据的顺序即可，即使它们的名称不同。因此，我们返回 `incrementMax()`，但在使用它的组件中可以使用名称 `increment()`，这避免了修改 `MyCounter` 组件（除了所使用的可组合函数的名称之外）。
让我们验证一下这是否有效：

![](img/616467_1_En_6_Fig2_HTML.jpg)

**图 6-2** 使用 `useCounterMax()` 可组合函数



# 计数器被限制在最大值，无法超出

## 步骤 2：`useCounterMaxWithError()` 组合式函数

我们来增强 `useCounterMax()` 组合式函数，使其在尝试超出最大值时能够显示错误信息。

这将是新的 `useCounterMaxWithError()` 组合式函数的作用，它会在这种情况下显示错误信息。

- 输入参数为 `init` 和 `max`。
- 返回的数据是一个数组 `[count, increment, decrement, error]`，其中 `error` 对应一个用于显示错误信息的响应式变量。

`MyCounter` 组件的编写方式如下：

**`useCounterMaxWithError` 组合式函数的使用（文件 `src/components/MyCounter.vue`）**

```vue
import useCounterMaxWithError from "../composables/useCounterMaxWithError"
const init = 1;
const max = 5;
const [count, increment, decrement, error] = useCounterMaxWithError(init, max);

MyCounter 组件
响应式变量 count: {{ count }}

最大值: {{max}}

错误信息: {{error}}

count+1
&nbsp;
count-1
```

`useCounterMaxWithError()` 组合式函数的编写方式如下：

**`useCounterMaxWithError()` 组合式函数（文件 `src/composables/useCounterMaxWithError.js`）**

```javascript
import useCounter from "../composables/useCounter";
import { ref } from "vue";
const useCounterMaxWithError = (init, max) => {
const [count, increment, decrement] = useCounter(init);
const error = ref("");
const incrementMax = () => {
if (count.value >= max) {
error.value = "已达到最大值！";
}
else {
increment();
error.value = "";
}
}
const decrementMax = () => {
decrement();
if (count.value <= max) {
error.value = "";
}
}
return [count, incrementMax, decrementMax, error];
}
export default useCounterMaxWithError;
```

使用响应式变量（定义为 `const error = ref("")`）对于显示错误信息至关重要，因为它允许在用户界面中实现响应式。Vue.js 利用响应式特性，在底层数据发生变化时高效地更新 DOM。如果使用普通变量（例如 `let error`），程序中对该变量的更改可能无法在屏幕上反映出来。

让我们验证一下这是否有效：

![](img/616467_1_En_6_Fig3_HTML.jpg)

Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。其中包含文本“My Counter Component”，以及响应式变量 count、最大值和错误信息。

**图 6-3** 组合式函数中错误信息的显示

一旦超出最大值，就会显示错误信息。

## 步骤 3：改进的 `useCounterMaxWithError()` 组合式函数

之前的组合式函数功能正常。但是，如果初始值设置为高于 `max` 值，则不会显示错误信息。

让我们在 `MyCounter` 组件中写入这些值：

**初始化（文件 `src/components/MyCounter.vue`）**

```javascript
const init = 10;
const max = 5;  // init > max
```

这将显示以下结果：

![](img/616467_1_En_6_Fig4_HTML.jpg)

Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。其中包含文本“My Counter Component”，以及值为 10 的响应式变量 count 和最大值为 5。

**图 6-4** 计数器初始值高于最大值：未显示错误

为了解决这个问题，组合式函数应测试组件在其初始化时传递的值。组合式函数可以访问组件的所有功能，特别是通过 `onMounted()`、`onUpdated()` 等方法访问其生命周期。这些是第 1 章中描述的 Vue.js 组件的生命周期方法。

让我们使用 `onMounted()` 方法，它允许在组件挂载到 DOM 时进行处理。

`useCounterMaxWithError()` 组合式函数变为如下形式：

**在组合式函数中使用 `onMounted()` 方法（文件 `src/composables/useCounterMaxWithError.js`）**



```vue
import useCounter from "../composables/useCounter";
import { ref, onMounted } from "vue";
const useCounterMaxWithError = (init, max) => {
const [count, increment, decrement] = useCounter(init);
const error = ref("");
const incrementMax = () => {
if (count.value >= max) {
error.value = "已达到最大值！";
}
else {
increment();
error.value = "";
}
}
const decrementMax = () => {
decrement();
if (count.value < 0) {
error.value = "计数不能为负数";
}
return [count, incrementMax, decrementMax, error];
}
export default useCounterMaxWithError;
```

下面来验证当计数器的初始值超过最大值时，是否会显示错误信息：

![](img/616467_1_En_6_Fig5_HTML.jpg)

Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中显示文本为“我的计数器组件”，包含响应式变量 count、最大值和错误信息。

**图 6-5** 初始化期间显示的错误信息

### 工具类组合式函数

遵循与 `useCounter()` 组合式函数（及其衍生组合式函数）相同的原则，我们来编写其他可作为工具类组合式函数使用的组合式函数，因为它们可以应用于各种应用场景。这些函数包括：

1.  `useFetch()`：执行 HTTP 请求。
2.  `useWindowSize()`：确定窗口大小。
3.  `useGeolocation()`：确定当前地理位置。

我们先从第一个提议的组合式函数 `useFetch()` 开始。

### 用于执行 HTTP 请求的 `useFetch()` 组合式函数

`useFetch(url)` 组合式函数允许使用 JavaScript 中定义的 `fetch(url)` 方法向指定 URL（`url` 参数）发起 HTTP 请求。该组合式函数返回一个 `startFetch()` 方法，用于启动 HTTP 请求，异步结果将由 `startFetch()` 方法返回。

接下来创建使用 `useFetch()` 组合式函数来获取结果的 `MyCountries` 组件。我们将使用第 4 章中用于获取全球国家列表的 URL `https://restcountries.com/v3.1/all`。

**使用 `useFetch()` 组合式函数的 MyCountries 组件 （文件 `src/components/MyCountries.vue`）**

```vue
import useFetch from "../composables/useFetch"
import { ref } from "vue";
const data = ref();
const url = "https://restcountries.com/v3.1/all";
const [startFetch] = useFetch(url);
const initData = async () => {
data.value = await startFetch();
}
```

```html
<template>
  <div>
    <button @click="initData">开始获取</button>
    <p>数据 : {{data}}</p>
  </div>
</template>
```

`MyCountries` 组件使用了 `useFetch()` 组合式函数，因此需要 `import useFetch` 导入语句。`useFetch()` 组合式函数返回 `startFetch()` 方法，允许使用 `useFetch(url)` 中提供的 URL 从服务器启动数据检索。页面上的“开始获取”按钮触发数据检索，检索到的数据将显示在响应式变量 `data` 中。为此，我们创建了 `initData()` 方法，该方法在点击按钮时被调用。此方法调用从组合式函数获取的 `startFetch()` 方法，而 `startFetch()` 方法返回从服务器读取的数据。为了处理客户端与服务器之间异步通信的特性，该方法中使用了 JavaScript 的 `async` 和 `await` 关键字。

现在我们来编写 `MyCountries` 组件中使用的 `useFetch()` 组合式函数。如前所述，它应返回一个异步的 `startFetch()` 函数，该函数以 JSON 格式从服务器获取数据。

**`useFetch()` 组合式函数 （文件 `src/composables/useFetch.js`）**

```javascript
const useFetch = (url) => {
const startFetch = async () => {
const res = await fetch(url);
const d = await res.text();
return JSON.parse(d);  // 以 JSON 格式返回从服务器读取的数据
}
return [startFetch];
}
export default useFetch;
```

当然，`App` 组件也需要修改以集成 `MyCountries` 组件：

**App 组件 （文件 `src/App.vue`）**

```vue
import MyCountries from './components/MyCountries.vue'
```

我们来运行程序。`MyCountries` 组件将显示并带有一个“开始获取”按钮：

![](img/616467_1_En_6_Fig6_HTML.jpg)

Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中显示文本为“开始获取”以及数据。

**图 6-6** MyCountries 组件

点击“开始获取”按钮将从服务器检索国家列表，并以表格形式显示在响应式 `data` 变量中。

![](img/616467_1_En_6_Fig7_HTML.jpg)

Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中显示文本为“开始获取”以及变量列表的数据。

**图 6-7** `useFetch()` 组合式函数显示检索到的国家列表

### 从 `useFetch()` 派生的 `useFetchCountries()` 组合式函数

之前的 `useFetch()` 组合式函数可以作为起点，创建另一个专门用于仅显示国家名称的组合式函数，这些名称位于每个数组元素的 `name.common` 属性中。

这个新的组合式函数名为 `useFetchCountries(url)`。它使用之前的 `url` 参数，并返回一个 `fetchCountries()` 函数，该函数获取一个包含按字母顺序排序的国家名称数组。

`MyCountries` 组件被修改以适应新使用的组合式函数：

**MyCountries 组件 （文件 `src/components/MyCountries.vue`）**

```vue
import useFetchCountries from "../composables/useFetchCountries"
import { ref } from "vue";
const data = ref();
const url = "https://restcountries.com/v3.1/all";
const [startFetch] = useFetchCountries(url);
const initData = async () => {
data.value = await startFetch();
}
```

```html
<template>
  <div>
    <button @click="initData">开始获取</button>
    <p>数据 : {{data}}</p>
  </div>
</template>
```

请注意，组合式函数返回的函数名称可以保持不变，因为正如我们之前所解释的，只有返回数组中的位置是相关的。

新的 `useFetchCountries(url)` 组合式函数编写如下：

**`useFetchCountries` 组合式函数 （文件 `src/composables/useFetchCountries.js`）**

```javascript
import useFetch from "./useFetch";
const useFetchCountries = (url) => {
const [startFetch] = useFetch(url);
let countries;
const startFetchCountries = async () => {
const data = await startFetch();
countries = data.map(function(elem) {
return elem.name.common;  // 只保留 common.name 属性
});
// 按字母升序排列
countries = countries.sort((n1, n2) => {
if (n1 > n2) return 1;
if (n1 < n2) return -1;
return 0;
});
return countries;
}
return [startFetchCountries];
}
export default useFetchCountries;
```

`useFetchCountries()` 组合式函数使用了 `useFetch()` 组合式函数。该组合式函数提供的新函数 `startFetchCountries()` 返回一个包含所有国家名称的数组，并按字母升序排列。

点击“开始获取”按钮后，我们来测试一下效果：

![](img/616467_1_En_6_Fig8_HTML.jpg)

Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中显示文本为“开始获取”以及国家名称列表的数据。

**图 6-8** 以数组形式显示检索到的国家名称列表

现在 `useFetchCountries()` 组合式函数提供了一个返回 JavaScript 数组（包含国家名称）的函数，我们可以修改 `MyCountries` 组件，将国家列表显示为 HTML 列表。Vue.js 中的 `v-for` 指令将帮助我们实现这一点。

因此，`MyCountries` 组件被修改如下：

**以 HTML 列表形式显示国家 （文件 `src/components/MyCountries.vue`）**



```vue
import useFetchCountries from "../composables/useFetchCountries"
import { ref } from "vue";
const data = ref();
const url = "https://restcountries.com/v3.1/all";
const [startFetch] = useFetchCountries(url);
const initData = async () => {
data.value = await startFetch();
}

开始获取

数据：

{{country}}

```

国家/地区列表现在以 HTML 格式显示：

![](img/616467_1_En_6_Fig9_HTML.jpg)

图 6-9  
以 HTML 格式显示的国家/地区列表

## 用于实时窗口大小信息的 `useWindowSize()` 组合式函数

`useWindowSize()` 组合式函数返回一个响应式变量 `windowSize`，该变量由对象 `{ width, height }` 表示，分别表示应用程序运行窗口的宽度和高度。如果调整窗口大小，响应式变量 `windowSize` 会实时更新。`useWindowSize()` 组合式函数创建在 `src/composables` 目录中。

**`useWindowSize()` 组合式函数（文件 `src/composables/useWindowSize.js`）**

```js
import { ref, onMounted, onBeforeUnmount } from "vue";
const useWindowSize = () => {
const windowSize = ref({
width: window.innerWidth,
height: window.innerHeight,
});
const updateWindowSize = () => {
windowSize.value = {
width: window.innerWidth,
height: window.innerHeight,
};
};
onMounted(() => {
window.addEventListener('resize', updateWindowSize);
});
onBeforeUnmount(() => {
window.removeEventListener('resize', updateWindowSize);
});
return windowSize;
}
export default useWindowSize;
```

`useWindowSize()` 组合式函数返回响应式变量 `windowSize`。由于它是组合式函数返回的唯一值，因此没有放在数组中。该组合式函数在 `MyCounter` 组件中使用。

**`useWindowSize()` 组合式函数的用法（文件 `src/components/MyCounter.vue`）**

```vue
import useWindowSize from '../composables/useWindowSize';
const windowSize = useWindowSize();

MyCounter 组件
窗口大小：{{windowSize}}

```

`App` 组件显示 `MyCounter` 组件：

**App 组件（文件 `src/App.vue`）**

```vue
import MyCounter from './components/MyCounter.vue'

```

随着窗口大小调整，新的尺寸会实时显示在窗口中：

![](img/616467_1_En_6_Fig10_HTML.jpg)

图 6-10  
`useWindowSize()` 组合式函数的用法

`useWindowSize()` 组合式函数是创建响应式布局以及判断是否在手机端或传统网站上显示应用程序的起点。

## 用于获取用户经纬度的 `useGeolocation()` 组合式函数

`useGeolocation()` 组合式函数对于确定用户的地理位置非常有用。

**`useGeolocation()` 组合式函数（文件 `src/composables/useGeolocation.js`）**

```js
import { ref, onMounted } from "vue";
const useGeolocation = () => {
const latitude = ref(null);
const longitude = ref(null);
const handleGeolocation = (position) => {
latitude.value = position.coords.latitude;
longitude.value = position.coords.longitude;
};
const errorGeolocation = (error) => {
console.log("地理定位错误:", error.message);
};
onMounted(() => {
if (navigator.geolocation) {
navigator.geolocation.getCurrentPosition(handleGeolocation, errorGeolocation);
} else {
console.log("此浏览器不支持地理定位。");
}
});
return [latitude, longitude];
}
export default useGeolocation;
```

我们定义了两个响应式变量 `latitude` 和 `longitude`，它们将由组合式函数返回。利用浏览器的地理定位 API 来获取用户的 GPS 坐标。为了在程序启动时开始地理定位，我们使用了组合式函数的 `onMounted()` 方法，在此方法中执行处理。使用该组合式函数并显示返回数据的 `MyCounter` 组件如下：

**`useGeolocation()` 组合式函数的用法（文件 `src/components/MyCounter.vue`）**

```vue
import useGeolocation from '../composables/useGeolocation';
const [latitude, longitude] = useGeolocation();

MyCounter 组件
纬度：{{latitude}}

经度：{{longitude}}

```

让我们运行程序。授予浏览器地理定位访问权限后，我们得到以下结果：

![](img/616467_1_En_6_Fig11_HTML.jpg)

图 6-11  
`useGeolocation()` 组合式函数的用法

纬度和经度已在组件中更新。

## 从 `useGeolocation()` 派生的 `useGeolocationWithDetails()` 组合式函数

让我们改进之前的 `useGeolocation()` 组合式函数，使其不仅提供纬度和经度，还能提供对应的国家和城市。为此，我们创建新的组合式函数 `useGeolocationWithDetails()`。为了达成此目标，我们使用来自网站 `https://nominatim.openstreetmap.org/reverse` 的新 API。通过在 URL 中指定纬度和经度，它将返回一个 JSON 对象，其中包含对应的国家和城市等信息。例如，在浏览器中使用以下 URL：`https://nominatim.openstreetmap.org/reverse?format=json&lat=30.267153&lon=-97.7430608`。

![](img/616467_1_En_6_Fig12_HTML.jpg)

图 6-12  
API `https://nominatim.openstreetmap.org/reverse` 的用法

前一个位置表明我们位于美国德克萨斯州的奥斯汀市。为了实现这个新的组合式函数，我们将使用之前的 `useGeolocation()` 组合式函数，它提供了当前的纬度和经度。然后，通过将这两个值传递给 URL `https://nominatim.openstreetmap.org/reverse`，我们会收到对应 GPS 坐标的国家、城市等信息。`MyCounter` 组件已被修改，以使用新的组合式函数 `useGeolocationWithDetails()` 并显示国家和城市。

**显示国家和城市（文件 `src/components/MyCounter.vue`）**

```vue
import useGeolocationWithDetails from '../composables/useGeolocationWithDetails';
const [latitude, longitude, country, city] = useGeolocationWithDetails();

MyCounter 组件
纬度：{{latitude}}

经度：{{longitude}}

国家：{{country}}

城市：{{city}}

```

新的 `useGeolocationWithDetails()` 组合式函数返回一个数组 `[latitude, longitude, country, city]`。数组中的每个值对应一个在组件中显示的响应式变量。现在我们来编写 `useGeolocationWithDetails()` 组合式函数。它利用之前的 `useGeolocation()` 组合式函数来获取纬度和经度，以用于确定对应的国家和城市。

**`useGeolocationWithDetails()` 组合式函数（文件 `src/composables/useGeolocationWithDetails.js`）**



```javascript
import { ref, watchEffect } from "vue";
import useGeolocation from '../composables/useGeolocation';

const useGeolocationWithDetails = () => {
  const [latitude, longitude] = useGeolocation();
  const country = ref("");
  const city = ref("");

  // 查找经纬度对应的国家和城市
  watchEffect(async () => {
    if (latitude.value && longitude.value) {
      const response = await fetch(
        `https://nominatim.openstreetmap.org/reverse?format=json&lat=${latitude.value}&lon=${longitude.value}`
      );
      const data = await response.json();
      if (data && data.address && data.address.country) {
        country.value = data.address.country;
      }
      if (data && data.address) {
        city.value = data.address.city || data.address.town;
      }
    }
  });

  return [latitude, longitude, country, city];
};

export default useGeolocationWithDetails;
```

这个组合式函数的有趣之处在于使用了 `watchEffect()` 方法。当你写下 `const [latitude, longitude] = useGeolocation();` 这条语句时，并不意味着变量 `latitude` 和 `longitude` 会立即被初始化。我们需要等待 `useGeolocation()` 组合式函数完成地理定位。

**我们如何知道 `latitude` 和 `longitude` 这两个变量何时被初始化？** 由于它们是响应式的，我们可以使用 `watchEffect(callback)` 方法来观察它们值的变化。作为参数传入的 `callback` 函数会在 `watchEffect()` 首次调用时被执行。这使得 Vue.js 能够确定回调函数中使用的响应式变量，而这些变量正是需要被观察的。

在 `watchEffect()` 中使用 `if (latitude.value && longitude.value)` 语句，表明我们正在观察 `latitude` 和 `longitude` 这两个响应式变量。后续的处理就很简单了。当这些变量发生变化时，我们从 `address.country` 字段中获取国家名称，类似地，我们也可以从 `address.city` 或 `address.town` 字段中获取城市名称。

结果如下所示：

![](img/616467_1_En_6_Fig13_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史记录、书签、工具和帮助。窗口中显示文本“我的计数器组件”，以及纬度、经度、国家和城市。

**图 6-13** 使用 `useGeolocationWithDetails()` 组合式函数

国家和城市名称也显示在组件中。

## 用于显示 GPS 定位地图的 `useMap()` 组合式函数

创建 `useGeolocationWithDetails()` 组合式函数让我们想到可以创建一个新的组合式函数来显示 GPS 坐标所指示位置的地图。我们把这个新的组合式函数命名为 `useMap()`。要显示地图，我们可以使用各种 API。其中，我们选择了 Leaflet，因为它不需要 API 密钥即可使用。

### 第一步：安装 Leaflet API

要使用 Leaflet，只需使用 `npm install leaflet` 命令安装即可。此命令在 Vue.js 应用程序的目录下执行（在本例中为 `vueapp` 目录）。

![](img/616467_1_En_6_Fig14_HTML.jpg)

终端窗口截图。显示“已添加 1 个包并审计了 964 个包，发现 5 个漏洞”以及相关问题。包含命令行 `npm audit fix`。

**图 6-14** 在 Vue.js 应用程序中安装 Leaflet API

### 第二步：使用 Leaflet API

Leaflet 使用 JavaScript API 和 CSS 样式文件来运行。

1.  要使用 JavaScript API，通过语句 `import L from "leaflet"` 将 Leaflet 导入到我们的程序中。Leaflet API 的方法可以通过 `L` 对象访问。

2.  要使用 Leaflet 的 CSS 文件，需要将它们导入到应用程序的主 `index.html` 文件中。使用 Leaflet CSS 文件的 `index.html` 文件如下所示：

**在 Vue.js 应用程序中使用 Leaflet 样式（文件 `src/public/index.html`）**

```html
<!DOCTYPE html>
<html>
<head>
  ...
  <link rel="stylesheet" href="https://unpkg.com/leaflet@1.7.1/dist/leaflet.css" />
  ...
</head>
<body>
  <div id="app"></div>
  <!-- 构建文件将自动注入 -->
</body>
</html>
```

要引入 Leaflet 的 CSS 样式，可以在应用程序中使用 `<link>` 标签。

现在，让我们探讨如何在 `useMap()` 组合式函数中使用 Leaflet。

### 第三步：编写 `useMap()` 组合式函数

要显示地图，Leaflet 需要以下内容：

1.  要显示位置的纬度和经度
2.  用于显示地图的 DOM 元素的 ID
3.  显示地图所需的缩放级别

`useMap(latitude, longitude, idMap)` 组合式函数会在指定 `idMap` 的 DOM 元素中显示所需的地图。默认情况下，我们将使用缩放级别 13。

作为返回，该组合式函数会提供由 Leaflet 创建的 `map` 对象。利用这个对象，例如，可以使用 `map.remove()` 语句来移除指定 DOM 元素中先前显示的任何地图。

`useMap()` 组合式函数可以编写如下：

**`useMap` 组合式函数（文件 `src/composables/useMap.js`）**

```javascript
import L from "leaflet"

const useMap = (latitude, longitude, idMap) => {
  const zoom = 13;
  // 将地图定位到指定位置
  const map = L.map(idMap).setView([latitude, longitude], zoom);
  // 显示对应的地图
  L.tileLayer("https://a.tile.openstreetmap.org/{z}/{x}/{y}.png", {
    maxZoom: 20,
  }).addTo(map);
  // 在地图上放置标记以指示指定位置
  L.marker([latitude, longitude]).addTo(map);
  // 返回由 Leaflet 创建的地图对象
  return map;
}

export default useMap;
```

我们修改 `MyCounter` 组件以使用 `useMap()` 组合式函数：

**使用 `useMap()` 组合式函数（文件 `src/components/MyCounter.vue`）**

```vue
<template>
  <div>
    <button @click="count++">点击了 {{ count }} 次</button>
    <div id="map"></div>
    城市周边地图：{{ city }} - {{ country }}
  </div>
</template>

<script>
import useGeolocationWithDetails from "../composables/useGeolocationWithDetails.js"
import useMap from "../composables/useMap.js"
import { onMounted, watchEffect } from "vue";

export default {
  setup() {
    const [latitude, longitude, country, city] = useGeolocationWithDetails();

    onMounted(() => {
      // onMounted() 方法确保 "map" DOM 元素已正确插入到 DOM 中。
      // watchEffect() 方法等待纬度和经度被正确初始化。
      watchEffect(() => {
        if (latitude.value && longitude.value) {
          useMap(latitude.value, longitude.value, "map");
        }
      });
    });
  }
};
</script>

<style scoped>
#map {
  height: 300px;
  width: 100%;
}
</style>
```

我们使用了以下两个组合式函数：

1.  `useGeolocationWithDetails()` 组合式函数用于检索我们所在位置的纬度、经度、城市和国家。
2.  `useMap()` 组合式函数用于显示由前一个组合式函数获得的位置的地图。

此外，我们还使用了 Vue.js 的 `onMounted()` 和 `watchEffect()` 方法：

1.  `onMounted()` 方法确保与地图关联的 DOM 元素（由 `<div id="map" />` 定义）已正确插入到 DOM 中，因为如果该元素不存在，Leaflet 将无法开始显示地图。
2.  `watchEffect(callback)` 方法观察关联回调函数中使用的响应式变量的值的变化。由于 `useGeolocationWithDetails()` 获取的 `latitude` 和 `longitude` 不是按顺序获取的，因此我们需要观察相关的响应式变量。

让我们验证程序的功能：

![](img/616467_1_En_6_Fig15_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史记录、书签、工具和帮助。窗口中显示了一张美国奥斯汀的谷歌地图。

**图 6-15** 使用 `useMap()` 组合式函数显示位置地图

现在，让我们看看如何通过创建一个内部使用 `useMap()` 组合式函数的 `v-map` 指令来增强程序。



# 步骤 4：使用 `useMap()` 可组合函数的 `v-map` 指令

之前的程序是能正常运行的，但需要在`onMounted()`或`watchEffect()`中编写类似前文那样的指令代码，这些指令逻辑本可以放在独立指令中，而非组件内部。这正是新指令 `v-map` 的设计初衷。

你可以在 `MyCounter` 组件中这样使用该指令：

**使用 `v-map` 指令（文件 `src/components/MyCounter.vue`）**

```javascript
import useGeolocationWithDetails from "../composables/useGeolocationWithDetails.js"
const [latitude, longitude, country, city] = useGeolocationWithDetails();

MyCounter Component
Map around the city: {{city}} - {{country}}

#map {
height: 300px;
width: 100%;
}
```

之前的 `<div id="map" />` 元素现在写作：

```
此 `<div>` 元素现在使用了 `v-map` 指令，我们将 `useGeolocationWithDetails()` 返回的纬度和经度作为其值传递。`v-map` 指令内部通过 `binding` 参数，即 `binding.value.latitude` 和 `binding.value.longitude`，来获取这些值。
```

值得注意的是，当`v-map`指令的值发生变化时，得益于响应式变量，组件会自动刷新。因此，当地图通过`useGeolocationWithDetails()`可组合函数获取到最终的经纬度值时，地图会以这些最终值显示。

`v-map`指令使用了`useMap()`可组合函数。其实现如下：

**`v-map` 指令（文件 `src/directives/map.js`）**

```javascript
import useMap from "../composables/useMap.js"
const map = {
updated(el, binding) {
const latitude = binding.value.latitude;
const longitude = binding.value.longitude;
if (latitude && longitude) {
if (el._map) el._map.remove();
el._map = useMap(latitude, longitude, el.id);
}
else if (el._map) {
el._map.remove();
el._map = null;
}
}
}
export default map;
```

我们使用了指令生命周期的`updated()`方法。首先检查`latitude`和`longitude`是否已知，如果已知则通过`useMap()`可组合函数显示地图。将`useMap()`返回的`map`对象作为 DOM 元素的属性（存储在`el._map`中），以便清除该元素中先前可能显示过的地图（否则 Leaflet 会报错）。

要使该指令可用，需要按照前一章所述，将其引入到`directives.js`文件中：

**添加 `v-map` 指令（文件 `src/directives.js`）**

```javascript
import focus from "./directives/focus";
import integersOnly from "./directives/integers-only";
import maxValue from "./directives/max-value";
import clearable from "./directives/clearable";
import timer from "./directives/timer";
import map from "./directives/map";
export default {
focus,
integersOnly,
maxValue,
clearable,
timer,
map,
}
```

让我们验证整个系统的正常运行：

![](img/616467_1_En_6_Fig16_HTML.jpg)

Vue 应用窗口截图。工具栏提供了以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口内包含一张美国奥斯汀的谷歌地图。

**图 6-16** `v-map` 指令的使用

# 结论

在本章中，我们详细探讨了 Vue.js 中可组合函数的创建与使用。我们讨论了可组合函数为何有价值，以及它们与指令的区别和互补关系。接着，我们通过具体示例，逐步介绍了创建和增强 Vue.js 可组合函数的步骤。

我们还发现了一些实用可组合函数，它们能简化常见任务的管理，如 HTTP 请求、窗口尺寸监听、地理定位和地图显示。

最有趣的示例之一是利用 Leaflet API 创建`useMap()`可组合函数，用于基于 GPS 位置显示地图。我们遵循分步流程创建了该可组合函数，深入了解了如何将第三方库集成到 Vue.js 中。

最后，我们展示了如何将创建的可组合函数集成到自定义指令（例如`v-map`）中，使其使用更加便捷。

总而言之，可组合函数是抽象可复用逻辑、简化 Vue.js 应用开发的强大工具。它们提供了一种优雅的方式来处理复杂性，同时保持代码的整洁与模块化。掌握可组合函数的创建与使用，能显著提升你在 Vue.js 开发中的生产力。现在，就看你的了！

# 7. JavaScript 要点回顾

在深入 Vue.js 的世界之前，回顾 JavaScript 的基础知识至关重要。本节旨在帮助你重温记忆，并掌握本书中使用的 JavaScript 关键概念。

我们将涵盖变量、数组、对象、箭头函数和模块等基本概念，同时还会探索异步函数等更高级的概念。

-   如果你已经熟悉 JavaScript，本节将帮助你回顾并确保掌握理解 Vue.js 代码示例所需的基础知识。
-   如果你是 JavaScript 新手，本节将为你提供坚实的基础，帮助你理解全书所涉及的概念。

准备好巩固你的 JavaScript 知识了吗？让我们开始吧！

## 在 JavaScript 中使用关键字 `let` 和 `var`

在 JavaScript 中，`let` 和 `var` 是用于声明变量的两个关键字。它们的主要区别在于变量的作用域。

`var` 关键字具有函数作用域，意味着变量在声明它的函数内部，以及该函数内的任何位置都是可访问的。

例如：

**使用 `var` 定义变量**

```javascript
function example() {
var x = 10;
if (true) {
var x = 20; // 变量 x 在函数 example() 内部可访问
}
console.log(x); // 显示 20
}
```

在此示例中，变量`x`在函数`example()`内部声明，但在`if`代码块内也可访问，因为`var`具有函数作用域。因此，编写`var x = 20;`并不会创建新变量，因为变量`x`之前已声明，且可在`if`代码块内直接访问。编写`var x = 20;`仅仅是修改了之前创建的变量的值。

另一方面，`let` 关键字具有块作用域，这意味着变量仅在声明它的代码块及其内部的所有嵌套代码块中可访问。

例如：

**使用 `let` 定义变量**

```javascript
function example() {
let x = 10;
if (true) {
let x = 20; // 变量 x 仅在 "if" 代码块内可访问
}
console.log(x); // 显示 10
}
```


好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，对以下英文文本进行翻译。


在这个例子中，变量 `x` 在函数 `example()` 内部被声明。然而，`if` 块内对 `x` 的第二次声明创建了一个新的变量 `x`，该变量只能在该代码块内访问。`if` 块外部的变量 `x` 保留其初始值 `10`。总之，`let` 和 `var` 之间的主要区别在于变量的作用域：`var` 具有函数作用域，而 `let` 具有块级作用域。通常建议在 JavaScript 代码中使用 `let` 而非 `var`，因为它能更好地控制变量作用域，并有助于避免跨不同代码块意外重用变量。

## 在 JavaScript 中使用 `const` 关键字

在 JavaScript 中，`const` 关键字用于声明一个在初始值赋值后无法重新赋值的变量。它创建了一个具有常量、不可变引用的变量。这意味着一旦给 `const` 变量赋值，就不能在后面的代码中将其重新赋值为不同的值。以下是对 `const` 关键字工作原理及其关键特性的解释。使用 `const` 声明变量时，必须立即为其赋值。与 `var` 或 `let` 关键字不同，你不能声明一个 `const` 变量而不进行初始化。

### 声明与初始化

```
const pi = 3.14159;
```

一旦给 `const` 变量赋值，其值便无法更改。尝试重新给 `const` 变量赋值会导致错误。

### 值不可变性

```
const pi = 3.14159;
pi = 3.14; // 这将导致一个错误
```

与使用 `let` 声明的变量一样，`const` 变量也具有块级作用域。它们只能在定义它们的代码块（由花括号括起来）内被访问。

### 块级作用域

```
if (true) {
  const message = "Hello";
  console.log(message); // 正常
}
console.log(message); // 错误：'message' 未被定义
```

如果你已经使用 `const` 声明了一个变量，就不能在相同的作用域内再次声明另一个同名的变量。

### 不可重复声明

```
const value = 42;
const value = 100; // 错误：标识符 'value' 已被声明
```

当将 `const` 用于对象和数组时，对该对象或数组本身的引用是不可变的，但对象内部的属性或数组内部的元素仍然可以被修改。

### 修改对象的属性与数组的元素

```
const person = { name: "Alice", age: 30 };
person.age = 31; // 有效，修改了对象内部的属性

const numbers = [1, 2, 3];
numbers.push(4); // 有效，向数组添加了一个元素
```

总之，`const` 关键字用于声明那些在初始赋值后应保持不变的变量。它确保了变量引用的不变性，但使用 `const` 声明的对象和数组内部的属性或元素仍然可以被修改。对于在变量的整个作用域内不应更改的值，请使用 `const`。

## 在 JavaScript 中操作对象

在 JavaScript 中，对象的结构化和解构是允许高效数据操作的技术。

### 第 1 步：构建一个对象

构建一个对象涉及为该对象定义一个数据结构。你可以使用一系列属性及其对应的值来创建一个对象。例如，你可以创建一个 `person` 对象，其中包含 `name`、`age` 和 `city` 等属性，如下所示：

#### 创建 `person` 对象

```
const person = {
  name: "Gaby",
  age: 40,
  city: "Austin"
};
```

这允许我们访问值 `person.name`（即 “Gaby”）、`person.age`（即 `40`）和 `person.city`（即 “Austin”）。

### 第 2 步：对象解构

另一方面，对象解构允许你提取对象属性并独立使用它们。例如，你可以像这样从 `person` 对象中提取 `name` 和 `age` 属性：

#### 解构 `person` 对象

```
const { name, age } = person;
```

在这个例子中，我们创建了两个变量 `name` 和 `age`，它们对应于 `person` 对象中同名的属性。我们现在可以独立于对象的其余部分来使用这些变量。解构还可以用于以更简洁的方式向函数传递参数。例如，你可以创建一个接受 `person` 对象作为参数并显示该人的 `name` 和 `age` 的函数：

#### 在函数定义中使用解构

```
function displayNameAge({ name, age }) {
  console.log(`名字是 ${name}，年龄是 ${age}`);
}
```

在这个例子中，我们使用解构从作为参数传递的 `person` 对象中提取属性 `name` 和 `age`。我们现在可以像这样使用 `person` 对象调用此函数：

#### 使用该函数

```
displayNameAge(person);
```

这将在控制台中显示 “名字是 Gaby，年龄是 40”。总之，JavaScript 中的对象结构化和解构是强大且高效简洁的数据操作技术。

### 第 3 步：将对象作为函数参数传递

在 JavaScript 中，函数参数中使用 `{ key1, key2 }` 标记来执行对象解构。此标记允许你通过提取与指定属性关联的值，并将它们分配给与属性同名的变量，来解构一个字面量对象。以下是一个示例来说明其用法：

#### 对象作为函数参数

```
function displayDetails({ name, age }) {
  console.log(`姓名：${name}`);
  console.log(`年龄：${age}`);
}

const person = {
  name: "Gaby",
  age: 40,
  city: "Austin",
  profession: "Developer",
};

displayDetails(person);    // 显示 "姓名：Gaby" 和 "年龄：40"
```

在这个例子中，`displayDetails()` 函数接受一个对象作为参数，并解构该对象以提取与 `name` 和 `age` 属性关联的值。然后使用提取的值来显示该人的详细信息。值得注意的是，如果解构表示法中指定的属性在对象中不存在，那么它的值将是 `undefined`。此外，可以使用语法 `{ property: newVariable }` 来重命名提取的变量。总之，函数参数中的 `{ key1, key2 }` 标记允许进行对象解构，提取与指定属性关联的值。这使得代码更加简洁易读，避免了在函数体内直接访问属性。

### 第 4 步：对对象使用 “...” 标记

现在让我们解释一下在对象中使用的 `"..."`（三个连续的点）标记。JavaScript 中的 `"..."` 标记，也称为展开运算符或剩余运算符，用于展开或收集数组或对象的元素。当与对象一起使用时，`"..."` 标记会创建原始对象的浅拷贝，包括其所有属性及其值。例如：

#### 对对象使用 “...” 标记

```
const object1 = { x: 1, y: 2 };
const object2 = { ...object1 };
console.log(object2);     // { x: 1, y: 2 }
```

在此示例中，`"..."` 标记用于将 `object1` 的属性展开到 `object2` 中。这会创建 `object1` 的浅拷贝，具有相同的属性和值。如果你写 `const object2 = object1;`，那完全是两码事！该语句创建了一个与 `object1` 具有相同内存引用的变量 `object2`，因此引用了与 `object1` 相同的内容。如果你修改 `object1` 或 `object2` 的内容，另一个对象也会以相同的方式被修改。`"..."` 标记也可用于将多个对象合并为一个。例如：

#### 使用 “...” 合并对象

```
const object1 = { x: 1, y: 2 };
const object2 = { z: 3 };
const object3 = { ...object1, ...object2 };
console.log(object3);    // { x: 1, y: 2, z: 3 }
```


## 使用 Spread 语法、Modules 和数组操作

在本例中，`...` 语法用于将 `object1` 和 `object2` 对象的属性合并到一个名为 `object3` 的新对象中。请注意，`...` 语法仅创建原始对象的**浅拷贝**。如果对象包含自身为对象或数组的属性，这些属性不会被深度复制，并且在原始对象和副本之间仍然共享（因为复制的是对象或数组的引用，因此在原始对象和新对象之间共享）。

## 操作 JavaScript 数组

在 JavaScript 中，数组是一种数据结构，允许你以有序列表的形式存储和访问多个元素。

### 第 1 步：构建数组

在 JavaScript 中构建数组是指创建、初始化和操作数组以存储和组织数据。在 JavaScript 中有多种创建数组的方法。最常见的方法是声明一个空数组 `[]`，并使用 `push()` 方法添加元素。例如：

**使用 `push()` 方法创建数组**

```javascript
let array = [];
array.push(1);
array.push(2);
array.push(3);
console.log(array);    // [1, 2, 3]
```

另一种创建数组的常见方法是使用数组字面量表示法，它允许你一步完成数组的声明和初始化。例如：

**使用 `[]` 创建数组**

```javascript
let array = [1, 2, 3];
console.log(array);    // [1, 2, 3]
```

### 第 2 步：数组解构

JavaScript 中的数组解构是指将数组中的元素提取到单独的变量中。此功能有助于以更简洁和可读的方式操作数组。例如：

**将数组解构到单独的变量中**

```javascript
let array = [1, 2, 3];
let [firstElement, secondElement, thirdElement] = array;
console.log(firstElement);   // 1
console.log(secondElement);  // 2
console.log(thirdElement);   // 3
```

### 第 3 步：在数组中使用 `...` 语法

解构还允许你使用 `...` 语法检索数组的一部分。例如：

**使用 `...` 语法解构数组**

```javascript
let array = [1, 2, 3, 4, 5];
let [a, b, ...rest] = array;
console.log(a);     // 1
console.log(b);     // 2
console.log(rest);  // [3, 4, 5]
```

在本例中，`...` 语法用于在将前两个元素分配给变量 `a` 和 `b` 之后，检索数组的剩余元素。变量 `rest` 将包含元素 3、4 和 5 作为一个数组，即 `[3, 4, 5]`。

## 导入和导出 JavaScript 模块

在 JavaScript 中，模块是可以包含函数、变量和类的代码文件，它们可以被导入并在其他代码文件中使用。模块允许结构化和组织 JavaScript 代码，使其更加模块化且易于维护。

JavaScript 中有多种定义和导入模块的方法，但最常见的方法是使用 `import` 和 `export` 语法。模块可以使用 `export` 和 `export default` 关键字导出，并使用 `import` 关键字导入。

以下是一个简单的示例，说明如何在 JavaScript 中创建和使用模块：

在文件 `myModule.js` 中：

**文件：`myModule.js`**

```javascript
export const myVariable = "Hello world";
export function myFunction() {
console.log("This is my function");
}
export default class MyClass {
constructor() {
console.log("This is my class");
}
}
```

我们在模块 `myModule.js` 中导出了变量 `myVariable`、函数 `myFunction()` 和 JavaScript 类 `MyClass`。

在另一个 JavaScript 文件（例如 `test.js`）中，我们导入这些先前导出的元素：

**文件：`test.js`**

```javascript
import { myVariable, myFunction } from './myModule.js';
import MyClass from './myModule.js';
console.log(myVariable);
myFunction();
const myInstance = new MyClass();
```

你也可以将 `import` 语句写在一行中，如下所示：

**文件：`test.js`**

```javascript
import MyClass, { myVariable, myFunction } from './myModule.js';
console.log(myVariable);
myFunction();
const myInstance = new MyClass();
```

这样，我们就可以访问来自 `myModule.js` 文件的导出元素。

### 第 1 步：在 HTML 文件中使用模块

要在 HTML 文件中使用 JavaScript 模块，我们使用 `<script>` 标签，并将 `type` 属性设置为 `"module"`。以下是一个导入名为 `myModule.js` 模块的 HTML 代码示例：

**文件：`index.html`**

```html
<!DOCTYPE html>
<html>
<head>
    <title>Example of Using Modules in HTML</title>
</head>
<body>
    <h1>Example of Using Modules in HTML</h1>
    <script type="module">
        import { myFunction } from './myModule.js';
        myFunction();
    </script>
</body>
</html>
```

消息" This is my function" 会显示在浏览器控制台中，这证明 `myFunction()` 在 HTML 文件的 JavaScript 代码中成功可访问。

### 第 2 步：使用 `import` 语句

`import` 语句用于在 JavaScript 中将一个模块的代码导入到另一个 JavaScript 文件中。导入模块的基本语法如下：

**从模块导入数据**

```javascript
import { variableName, functionName } from './path/to/module';
```

此语法允许你从模块中导入特定的变量或函数。模块的路径应该是相对于当前 JavaScript 文件的。

以下是一些在 JavaScript 中使用 `import` 语句的示例：

**在模块中使用 `import`**

```javascript
// 导入特定变量
import { myVariable } from './myModule.js';
console.log(myVariable);

// 导入多个变量和一个函数
import { myVar1, myVar2, myFunction } from './myModule.js';
console.log(myVar1);
console.log(myVar2);
myFunction();

// 导入所有导出的变量和函数
import * as myModule from './myModule.js';
console.log(myModule.myVar1);
console.log(myModule.myVar2);
myModule.myFunction();
```

在这些示例中，`import` 语句用于从模块中导入特定的变量和函数。在最后一个示例中，使用 `*` 运算符导入了所有导出的变量和函数，并创建了一个别名 `myModule` 来访问这些导出元素。

需要注意的是，`import` 语句只能在模块上下文中使用。JavaScript 文件必须通过在调用 HTML 文件的 `<script>` 标签中使用 `type="module"` 指令显式标记为模块。

### 第 3 步：使用 `export` 语句

JavaScript 中的 `export` 语句用于将变量、函数、类或其他元素从一个 JavaScript 文件导出到另一个文件。导出的元素可以在其他文件中通过导入包含它们的模块来使用。

在 JavaScript 中导出元素有两种主要方法：使用 `export` 语法或 `export default` 语法。

`export` 语法用于导出命名元素。例如，要从文件 `myModule.js` 导出一个命名变量 `myVariable` 和一个命名函数 `myFunction`，你可以使用以下语法：

**导出变量（文件 `myModule.js`）**

```javascript
export const myVariable = "Hello world";
export function myFunction() {
console.log("This is my function");
}
```

导出的元素然后可以使用 `import` 语句导入到另一个文件中。示例如下：

**在另一个模块中导入变量**

```javascript
import { myVariable, myFunction } from './myModule.js';
console.log(myVariable); // 显示 "Hello world"
myFunction(); // 显示 "This is my function"
```

### 第 4 步：使用 `export default` 语句

`export default` 语法用于从模块中导出一个默认元素。例如，要从文件 `myModule.js` 导出一个默认类，你可以使用以下语法：

**使用 `export default`（文件 `myModule.js`）**

```javascript
export default class MyClass {
constructor() {
console.log("This is my class");
}
}
```

在此示例中，`MyClass` 类被导出为默认值。它可以使用以下语法导入到另一个文件中：

**在另一个模块中导入变量**

```javascript
import MyClass from './myModule.js';
const myInstance = new MyClass(); // 创建 MyClass 类的一个新实例
```

```


# JavaScript 中的 `export` 语句与箭头函数

## `export` 语句概述

简而言之，JavaScript 中的 `export` 语句允许你从模块中导出元素，使其在其他 JavaScript 文件中可用。它可以用于导出变量、函数、类或其他元素，并且可以与 `import` 语句结合使用，以创建模块化和可重用的 JavaScript 应用程序。

## 步骤 5：`export` 与 `export default` 的区别

在 JavaScript 中使用 `export` 还是 `export default`，取决于你希望如何暴露模块元素以及后续如何导入它们。

`export` 语法用于从模块中导出多个**具名元素**。这意味着当导入一个模块时，导出的元素必须使用其原始名称导入，并用花括号括起来。

例如：

**使用 `export` 然后 `import`**

```
// In the file "myModule.js"
export const myVar1 = "Hello";
export const myVar2 = "World";
export function myFunction() {
console.log("This is my function");
}
// In the file that imports the module
import { myVar1, myVar2, myFunction } from './myModule.js';  // with curly braces
```

在此示例中，导出的元素必须使用其原始名称导入，并用花括号括起来。如果尝试使用与 `export` 中指定的名称不同的名称导入元素，则会生成错误。

`export default` 语法用于从模块中导出一个**默认元素**。这意味着作为默认导出的元素可以在后续导入时使用我们自己选择的名称。为避免混淆，一个模块中只能将唯一一个元素作为默认导出。JavaScript 会理解我们要导入模块中默认导出的元素，因为我们导入时没有使用花括号表示法，这与使用 `export` 语句导出的元素（导入时需使用花括号）不同。

例如：

**使用 `export default` 然后 `import`**

```
// In the file "myModule.js"
export default class MyClass {
constructor() {
console.log("This is my class");
}
}
// In the file that imports the module
import MyCustomName from './myModule.js';   // without using curly braces
const myInstance = new MyCustomName();
```

在此示例中，默认导出的元素（`MyClass` 类）可以使用我们选择的名称（此处为 `MyCustomName`）导入。如果我们希望为导入的元素赋予更有意义的名称或避免命名冲突，这会非常有用。

总之，`export` 用于从模块中导出多个具名元素，而 `export default` 用于导出一个在导入时将被视为默认值的元素。选择使用哪一个取决于我们希望如何暴露模块元素以及如何在其他文件中导入它们。

## 在 JavaScript 中使用箭头函数

箭头函数是 ECMAScript 6（ES6）中引入的一种新函数语法，用于以更简洁易读的方式编写函数。以下是箭头函数与传统函数的主要区别：

- **更简洁的语法：** 箭头函数比传统函数具有更简洁的语法。与传统的 `function() {function body}` 不同，箭头函数的写法如下：`() => {function body}`。
- **没有绑定的 `this` 关键字：** 在传统函数中，`this` 关键字绑定到调用该函数的对象。在箭头函数中，`this` 绑定到函数定义时的词法上下文。这意味着箭头函数中的 `this` 指向父作用域中的 `this`（箭头函数中 `this` 的值将与父作用域的 `this` 值相同）。

除了箭头函数书写简洁的特点之外，在 JavaScript 代码中使用它们的决定性因素主要是对 `this` 变量值的预期。现在让我们来看看这些函数的语法，然后解释每个用例中 `this` 的值。

### 步骤 1：使用箭头函数语法

让我们首先来看看这些函数的书写语法。以下是一个示例：

**使用传统函数和箭头函数**

```
// Traditional function to calculate the square of a number
function square(x) {
return x * x;
}
// Arrow function to calculate the square of a number
const square2 = (x) => x * x;
// Using the function
console.log(square2(5)); // Result: 25
```

在此示例中，第一个函数是计算数字平方的传统函数。第二个函数是同一个函数的箭头版本，它使用了更简洁的语法。两个函数具有相同的功能，但箭头版本更简洁且更易读。

请注意，箭头函数语法包括包裹参数的圆括号（本例中为 `x`），后跟箭头 `=>`，然后是函数体（本例中为 `x * x`）。箭头版本此处不需要 `return` 关键字，因为它会自动返回计算后的值。

以下是一个在 JavaScript 中使用 `return` 语句的箭头函数示例：

**使用 `return` 关键字的函数**

```
// Traditional function to find the largest number in an array
function findLargest(array) {
let largest = 0;
for (let i = 0; i < array.length; i++) {
if (array[i] > largest) {
largest = array[i];
}
}
return largest;
}
// Arrow function to find the largest number in an array
const findLargest2 = (array) => {
let largest = 0;
for (let i = 0; i < array.length; i++) {
if (array[i] > largest) {
largest = array[i];
}
}
return largest;
}
// Using the function
console.log(findLargest2([4, 8, 2, 10, 5])); // Result: 10
```

在此示例中，第一个函数是查找数组中最大数字的传统函数。第二个函数是同一函数的箭头版本，它使用了更简洁的语法。两个函数具有相同的功能，箭头版本也使用了 `return` 语句来返回计算后的值。

请注意，箭头函数语法仍然包括包裹参数的圆括号和 `=>` 箭头，但这次还有用于界定函数体的花括号。使用 `return` 语句来返回计算后的值。

### 步骤 2：理解箭头函数中 `this` 的值

箭头函数中 `this` 的值由函数定义时的词法上下文决定，这与传统函数不同，传统函数中 `this` 由函数的调用方式决定。

在箭头函数中，`this` 指向父作用域中 `this` 的值。这意味着，例如，如果箭头函数是在一个对象内部定义的，那么箭头函数中的 `this` 指向父对象，而不是调用该函数的对象。

以下是一个解释此概念的示例：

**传统函数和箭头函数中 `this` 的值**

```
const obj = {
name: "John",
sayHello: function() {
console.log(`Hello, my name is ${this.name}`);  // "John" (this refers to obj)
},
sayHelloArrow: () => {
console.log(`Hello, my name is ${this.name}`);  // undefined (this refers to the parent of obj)
}
}
obj.sayHello();       // Result: "Hello, my name is John"
obj.sayHelloArrow();  // Result: "Hello, my name is undefined"
```

在此示例中，对象 `obj` 包含两个函数：`sayHello()` 和 `sayHelloArrow()`。`sayHello()` 是一个常规函数，它使用 `this` 来访问对象的 `name` 属性，而 `sayHelloArrow()` 是一个箭头函数，它同样使用 `this` 来访问 `name` 属性。

当调用 `sayHello()` 函数时，`this` 指向 `obj` 对象，从而允许访问 `name` 属性并在控制台中显示它。然而，当调用 `sayHelloArrow()` 函数时，`this` 指向函数定义时的词法上下文，在此情况下是全局上下文。因此，在箭头函数中 `this.name` 是 `undefined`，并且控制台会显示 `undefined`。

根据我们想要访问的 `this` 值，我们将选择使用常规函数或箭头函数。



### 使用 JavaScript 数组类的 `map()` 和 `filter()` 方法

`map(callback)` 和 `filter(callback)` 方法是 JavaScript 中两个常用的高阶函数，用于操作数组（或对象集合）。以下是每个方法的说明：

#### 第一步：使用 `map()` 方法

`map(callback)` 方法通过将给定的函数（此处命名为 `callback()`）应用于原始数组的每个元素，从而创建一个新数组。`map()` 方法接受一个 `callback()` 函数作为参数。

`callback(element, index, array)` 函数随后会被应用于原始数组的每个元素。该函数最多可以接受三个参数：

1.  `element`：当前正在处理的元素
2.  `index`（可选）：当前正在处理的元素在数组中的索引
3.  `array`（可选）：我们正在应用该函数的原始数组

然后，`map()` 方法返回一个新数组，其中包含将 `callback()` 函数应用于每个原始元素后的结果。生成的数组长度将与原始数组相同。

以下是一个简单示例，以便更好地理解：

**使用 `map()` 方法**

```
const array = [1, 2, 3, 4, 5];
const doubledArray = array.map(function(element) {
return element * 2;
});
console.log(doubledArray); // [2, 4, 6, 8, 10]
```

在这里，我们创建了一个包含数字的数组，然后使用 `map()` 方法创建了一个新数组，其中包含相同的数字，但每个数字都乘以了 2。`map()` 方法返回一个由原始数组元素构建的新数组。结果数组的元素数量与原始数组相同。

为了减少结果数组中的元素数量，我们将使用 `filter()` 方法，它允许我们选择要包含在结果数组中的元素（但不修改它们）。现在，让我们看看 `filter()` 方法。

#### 第二步：使用 `filter()` 方法

`filter(callback)` 方法同样会创建一个新数组，但它会筛选出原始数组中满足指定条件的元素。该方法也接受一个 `callback()` 函数作为参数，该函数将应用于原始数组的每个元素。这个 `callback()` 函数必须返回一个布尔值：如果要保留该元素在 `filter()` 方法返回的结果数组中，则返回 `true`，否则返回 `false`。

`callback(element, index, array)` 筛选函数也最多接受三个参数：

1.  `element`：当前正在处理的元素
2.  `index`（可选）：当前正在处理的元素在数组中的索引
3.  `array`（可选）：正在应用该函数的原始数组

然后，`filter()` 方法返回一个新数组，其中包含原始数组中满足指定条件的所有元素。

以下是一个简单示例，以便更好地理解：

**使用 `filter()` 方法**

```
const array = [1, 2, 3, 4, 5];
const filteredArray = array.filter(function(element) {
return element % 2 === 0;  // 如果元素是偶数则返回 true（元素被保留），否则返回 false
});
console.log(filteredArray); // [2, 4]
```

在这里，我们创建了一个包含数字的数组，然后使用 `filter()` 方法创建了一个仅包含偶数的数组。

---

### 在 JavaScript 中使用 Promise 对象

JavaScript 中的 `Promise` 对象用于处理异步任务，即那些无法立即完成的任务。一个 `Promise` 对象表示一个可能无法立即获得，但在未来某个时刻会被 resolved（即可用）的值。

#### 第一步：Promise 对象定义

`Promise` 对象通常作为函数的返回值被创建，因为它们提供了一种更清晰、更有结构的方式来处理异步任务。

当执行异步任务时，它不会立即返回结果，因为它需要执行一个可能需要时间的操作（例如 HTTP 请求或文件读取）。在等待此操作完成期间，后续的代码会继续执行，这可能会导致同步和阻塞问题。

`Promise` 对象用于解决此问题。它们通过返回一个表示未来结果承诺的对象，提供了一种清晰且有结构的方式来处理异步任务。此对象可用于附加回调函数，这些回调函数将在异步任务完成且结果可用时被调用。

例如，一个执行 HTTP 请求的函数可以返回一个 `Promise` 对象，该对象代表了对请求结果的承诺。然后，可以使用 `then()` 和 `catch()` 方法将回调函数附加到此 `Promise` 对象上，以处理成功的结果（使用 `then()`）或在异步任务执行期间可能发生的错误（使用 `catch()`）。

总之，`Promise` 对象作为函数的返回值被创建，以结构化的方式处理异步任务，具体做法是返回一个表示未来结果承诺的对象，并附加回调来处理结果或错误。

一个 `Promise` 对象可以处于以下三种状态之一：

1.  "pending"（等待中）：`Promise` 对象的初始状态，表示异步任务当前正在执行
2.  "resolved"（已解决）：`Promise` 对象以一个值被解决（resolved）的状态
3.  "rejected"（已拒绝）：`Promise` 对象以一个错误原因被拒绝（rejected）的状态

`Promise` 对象提供了两个用于处理异步任务结果的方法：

1.  **`then()` 方法**：用于处理任务成功解决（resolved）时的结果
2.  **`catch()` 方法**：用于处理任务被拒绝（rejected）时发生的错误

通过使用 `Promise` 对象，可以在 JavaScript 中更高效、更易读且更易维护的方式执行异步任务。

为了理解 `Promise` 对象的用途，我们来看一个不使用它们的例子，然后再看一个使用它们的相同例子。

#### 第二步：不使用 Promise 对象

以下是一个不使用 `Promise` 对象的例子。假设我们要从服务器加载图片并在应用中显示它们。如果不使用 `Promise` 对象，我们必须使用回调函数来处理异步：

**不使用 Promise 对象**

```
function loadImage(url, callback) {
const img = new Image();
img.onload = function() {
// 没有错误
callback(null, img);
};
img.onerror = function() {
// 有错误
callback("无法加载图片。", null);
};
img.src = url;  // 加载图片
}
loadImage("https://example.com/image.jpg", function(error, img) {
if (error) {
console.error(error);
} else {
document.body.appendChild(img);
}
});
```

此示例使用 `Image` 对象从服务器加载图片。`loadImage()` 函数接受图片 URL 和一个回调函数作为参数。此回调将在图片加载完成后被调用。图片加载后，可以在回调函数内进行进一步处理，从而处理异步问题。回调函数有两个参数：可能的 `error`（错误）和加载的 `img`（图片）本身。

#### 第三步：使用 Promise 对象

现在，是使用 `Promise` 对象的相同示例：

**使用 Promise 对象**


```javascript
function loadImage(url) {
  return new Promise(function(resolve, reject) {
    const img = new Image();
    img.onload = function() {
      // 没有错误
      resolve(img);
    };
    img.onerror = function() {
      // 发生错误
      reject("无法加载图片。");
    };
    img.src = url;  // 图片加载
  });
}
loadImage("https://example.com/image.jpg")
  .then(function(img) {
    document.body.appendChild(img);
  })
  .catch(function(error) {
    console.error(error);
  });
```

在这里，`loadImage()` 函数返回一个 `Promise` 对象：如果图片加载成功，则通过 `resolve` 返回图片；如果加载失败，则通过 `reject` 返回错误信息。通过使用 `then()` 方法，我们可以在图片加载完毕后对其进行处理；而使用 `catch()` 方法，则可以处理发生的错误。此示例中 `Promise` 对象的使用使得代码更易读、易懂，并简化了错误处理。

## 在 JavaScript 中使用 async 和 await 语句

`async` 和 `await` 语句是 JavaScript 的特性，它们能让处理异步任务时的 `Promise` 对象代码更具可读性和可理解性。通过使用 `async` 和 `await` 语句，代码可以按同步方式（即指令顺序执行）编写，同时依然能有效管理异步任务。`async` 语句用于将函数标记为异步，从而允许在该函数内部使用 `await` 语句。`await` 语句用于等待 `Promise` 对象完成解析，然后再继续执行代码。这避免了使用回调函数，使代码更易于阅读和理解。

例如，下面是一个使用 `Promise` 对象发起 HTTP 请求的示例。接着我们将看到如何使用 `async` 和 `await` 语句来编写同样的代码。

### 使用 Promise 对象发起 HTTP 请求

```javascript
fetch("https://api.example.com/data")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

JavaScript 中的 `fetch()` 和 `json()` 方法各自返回一个 `Promise` 对象，因此可以在这些方法上使用 `then()` 和 `catch()` 方法。

现在，我们来看看如何用 `async` 和 `await` 语句重写这段代码：

### 使用 async 和 await 语句发起 HTTP 请求

```javascript
async function getData() {
  try {
    const response = await fetch("https://api.example.com/data");
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
getData();
```

在这里，`getData()` 函数被标记为 `async`，这使得（在 `getData()` 函数内部）可以使用 `await` 语句来等待 `fetch()` 函数和 `json()` 方法返回的 `Promise` 对象完成解析。使用 `async` 和 `await` 语句能够编写出更易读、易懂的代码，同时高效地管理异步任务。

总之，使用 `async` 和 `await` 语句提供了一种更简单、更易读的方式来利用 `Promise` 对象处理异步任务。这有助于避免使用回调函数，并降低代码复杂性。

## 创建能够使用 JavaScript 的 await 语句的异步函数

现在，让我们看看如何创建一个能够使用 `await` 语句的异步函数。为此，使用 `await` 的函数应满足以下两种情况之一：

1.  函数返回一个 `Promise` 对象。例如，之前的 `fetch()` 和 `json()` 方法就是这种情况。
2.  函数使用 `async` 关键字声明。在这种情况下，函数的返回值始终被视为一个 `Promise` 对象（即使函数返回其他值）。

现在我们来分别探讨这两种情况。

### 步骤 1：在返回 Promise 对象的函数中使用 await

要使函数能使用 `await`，该函数必须返回一个 `Promise` 对象，或者使用 `async` 关键字声明。以下是一个返回 `Promise` 对象的函数示例：

#### 返回 Promise 对象的函数

```javascript
function wait(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

`wait(ms)` 函数接收一个毫秒数作为输入，并返回一个 `Promise` 对象，该对象将在指定的毫秒数之后完成解析。该函数利用 `setTimeout()` 函数，在指定延迟后触发 `Promise` 对象的解析。

要配合 `await` 语句使用 `wait(ms)` 函数，只需在一个标记为 `async` 的函数内调用它，如下所示：

#### 在 async 函数中使用 await

```javascript
async function myFunction() {
  console.log("开始");   // 显示 "开始"
  await wait(2000);       // 等待 2 秒
  console.log("结束");    // 然后显示 "结束"（2 秒后）
}
myFunction();
```

这个 `myFunction()` 函数使用 `await` 语句来等待 `wait()` 函数返回的 `Promise` 对象完成解析。该函数会在控制台打印 "开始"，然后通过 `await wait(2000)` 等待两秒，最后在控制台打印 "结束"。

如果 `wait(ms)` 函数想要返回一个值，你只需将该值（"value"）作为参数传递给 `resolve(value)` 函数调用即可。`wait(ms)` 函数将变成如下形式：

#### 返回值的 wait(ms) 函数

```javascript
function wait(ms) {
  return new Promise(resolve => setTimeout(() => resolve("等待了 " + ms + " 毫秒"), ms));
}
```

我们不能再像之前那样简单地写成 `setTimeout(resolve, ms)`，因为现在我们需要显式调用 `resolve()` 函数并将返回值作为参数传递进去。因此，新的语法写成 `setTimeout(() => resolve(value), ms)`。

我们按如下方式使用 `wait(ms)` 函数返回的值：

#### 使用 wait(ms) 函数返回的值

```javascript
async function myFunction() {
  console.log("开始");           // 显示 "开始"
  const result = await wait(2000); // 等待 2 秒
  console.log(result);            // 显示 wait() 函数返回的结果
  console.log("结束");            // 然后显示 "结束"
}
myFunction();
```

### 步骤 2：在使用 async 声明的函数中使用 await

这是调用函数时使用 `await` 语句的第二种方式。该函数在定义时必须使用 `async` 关键字声明。使用 `async` 关键字声明的函数被认为会返回一个 `Promise` 对象。因此，当调用它时，它可以配合 `then()` 和 `catch()` 方法使用，也可以与 `await` 关键字一起使用。

#### 配合 "await" 使用 myFunction() 函数

```javascript
function wait(ms) {
  return new Promise(resolve => setTimeout(() => resolve("等待了 " + ms + " 毫秒"), ms));
}
async function myFunction() {
  console.log("开始");             // 显示 "开始"
  const result = await wait(2000);  // 等待 2 秒
  console.log(result);              // 显示 wait() 函数返回的结果
  console.log("结束");              // 然后显示 "结束"
  return "myFunction(): 等待了 2000 毫秒";
}
async function myMainFunction() {
  const result = await myFunction();
  console.log("result =", result);
}
myMainFunction();
```

由于 `myFunction()` 是用 `async` 声明的，它可以在一个名为 `myMainFunction()` 的新函数内部配合 `await` 关键字使用。`myFunction()` 返回的结果将作为 `myMainFunction()` 中的返回值被异步使用（在等待两秒之后）。

同样的过程也可以使用 promises 以及 `then()` 和 `catch()` 方法来编写：

```javascript
function wait(ms) {
console.log("wait(" + ms + ")");
return new Promise(resolve => setTimeout(() => resolve("Waiting for " + ms + " ms"), ms));
}
async function myFunction() {
console.log("Start");             // 显示 "Start"
const result = await wait(2000);  // 等待 2 秒
console.log(result);              // 显示 wait() 函数返回的结果
console.log("End");               // 然后显示 "End"
return "myFunction(): Waiting for 2000ms";
}
myFunction().then((res) => { console.log(res) });
```

`then(res)` 方法用于 `myFunction()` 返回的 Promise，使其能够在参数 `res` 中获取 Promise 的结果（即字符串 `“myFunction(): Waiting for 2000ms”`）。

# 结论

本章涵盖了 JavaScript 的基础知识，这些知识正是使用 Vue.js 编写程序时所应用的基础内容。掌握这些知识对于在我们的应用中充分发挥 Vue.js 的强大功能至关重要。

# 索引

## A

- `addEventListener()` 方法
- App 组件
  - HelloWorld
  - import 语句
  - MyCounter 组件
  - 版本
- `app.directive(name, callback)` 方法
- 应用
  - App 组件
  - `inject()` 方法
  - 国家筛选列表
  - 输入框聚焦
  - MyCountries 组件
  - `provide()` 方法
  - REST API
  - 国家列表获取
  - 屏幕，国家列表
  - `watchEffect()` 方法
  - `watch()` 方法
- 数组
  - “...” 扩展运算符
  - 解构
  - 结构
- 箭头函数
  - 语法
  - *vs.* 传统函数
  - `this` 的值
- 异步函数
  - `await` 语句
  - `async` 关键字
  - Promise 对象
  - 使用场景

## B

- Backgroundcolor 参数
- Bold 修饰符

## C

- `callback()` 函数
- `catch()` 方法
- 组件
  - 前述方法
  - App 组件
    - 另请参阅 App 组件
  - Composition API 语法
  - 计算属性
  - `increment()` 函数
  - 生命周期方法
  - MyCounter 组件
  - `onBeforeUpdate()`/`onUpdated()` 方法
  - `onMounted()` 方法
  - `setInterval()` 方法
  - `start()`/`stop()` 方法
  - `<script>` 部分
  - `<style>` 标签
  - 方法
  - MyCounter 组件
    - 另请参阅 MyCounter 组件
  - MyCounter.vue 组件
  - 命名规范
  - Options API 语法
  - scoped 属性
  - setup 属性
  - 样式
  - 更新
  - `.vue` 扩展文件
- 组合式函数 (Composables)
  - 创建
  - 命名
  - 问题
  - 服务
  - 日期格式
  - 开发
  - 返回数据
    - 数组
    - 对象
  - `useCounter()`
    - 组件函数
    - `count` 变量
    - 创建
    - 数据管理
    - `increment()`/`decrement()` 函数
    - MyCounter 组件
    - 参数/可能的返回值
    - `<script setup>` 部分
  - `useCounterMax()`
    - `increment()` 函数
    - 信息
    - MyCounter 组件
    - 返回数据，数组
    - 使用
  - `useCounterMaxWithError()`
    - 错误信息
    - 方法
    - MyCounter 组件
    - 结果
    - 值
    - 变量
  - `useFetch()`
    - HTTP 请求
    - MyCountries 组件
    - 获取到的国家
    - `startFetch()` 方法
  - `useFetchCountries()`
    - 国家，HTML 格式
    - `fetchCountries()` 函数
    - JavaScript 数组
    - MyCountries 组件
    - 获取到的国家
    - `useFetch`
  - `useFormatDate()`
    - 格式
    - MyCounter 组件
    - useFormatDate.js 文件
  - `useGeolocation()`
    - MyCounter 组件
    - `onMounted()` 方法
    - 使用
    - 变量
  - `useGeolocationWithDetails()`
    - API
    - 数组
    - if 语句
    - 纬度/经度
    - MyCounter 组件
    - URL
    - 使用
    - `watchEffect()` 方法
  - `useMap()` 组合式函数
    - 请参阅 `useMap()` 组合式函数
  - `useMaximum()`
    - `count` 变量
    - 创建
    - MyCounter 组件
    - useMaximum.js 文件
    - 使用
  - `useUpperCase()`
    - MyCounter 组件
    - useUpperCase.js 文件
    - 应用
  - `useWindowSize()`
    - App 组件
    - 创建
    - MyCounter 组件
    - 使用
    - 工具
  - *vs.* 指令
- `createApp(App)` 方法
- 自定义指令的创建
  - 在指令文件中
  - 生命周期，DOM 元素
    - `beforeMount(el, binding)`
    - `beforeUnmount(el, binding)`
    - `beforeUpdate(el, binding)`
    - `binding.arg`
    - `binding.dir`
    - `binding.instance`
    - `binding.modifiers`
    - `binding.value`
    - `mounted()` 方法
    - `mounted(el, binding)`
    - `unmounted(el, binding)`
    - `updated(el, binding)`
    - `v-focus:backcolor="bcolor"`
    - `v-focus:color="color"`
    - `v-focus:colors="colors"`
    - `v-integers-only`
    - `v-integers-only.hexa.upper`
    - `v-max-value`
    - `v-max-value="max"`
    - `v-max-value.bold="max"`
    - `v-timer`
    - `v-timer.chrono`
    - `v-timer.ms`
- 自定义指令的创建
  - `app.directive(name, callback)` 方法
  - 参数
  - 优势
    - 清晰性与可读性
    - 代码复用性
    - 可扩展性
    - 可测试性
  - 生命周期，DOM 元素
  - 在单独文件中
  - 在 `src/main.js` 文件中
  - `v-clearable` 指令
  - `v-focus:backcolor="bcolor"`
  - `v-focus:color="color"`
  - `v-focus:colors="colors"`
  - `v-focus` 指令
  - `v-integers-only` 指令
  - `v-integers-only.hexa`


### v-integers-only.hexa.upper 指令

### v-max-value

- `v-max-value`
- `v-max-value="max"`
- `v-max-value.bold="max"`

### 自定义指令

- `customRef()` 方法
- 回调函数
- `count` 变量
- 日期格式化
- 电子邮件验证
- 字段输入
- 密码格式化
- `get()` 函数
- `get()` 方法
- `increment()`
- 最大值
- 参数
- 响应式变量
- `ref()` 方法
- `set()` 函数
- `set()` 方法
- 文本，大写
- `useFormatDate()` 可组合函数
- `useMaximum()` 可组合函数

## D

- `defineEmits()` 方法
- `defineProps()` 方法
- `defineProps(["count", "doubleCount"])` 方法
- `defineProps(["index"])` 方法
- DevTools 开发者工具
- 控制台窗口
- 扩展
- 安装，Firefox

### 指令

- 属性
- end 属性
- init 属性
- limits 属性
- 对象作为属性
- HTML 元素
- `v-bind`
- 参见 `v-bind` 指令
- `v-for`
- 参见 `v-for` 指令
- `v-if` 和 `v-else`
- 参见 `v-if` 和 `v-else` 指令
- `v-model`
- 参见 `v-model` 指令
- `v-show` 指令
- `directives.js` 文件

### 文档对象模型（DOM）

## E

- `elem.name.common`
- 事件处理函数
- 事件对象
- 在事件处理函数中
- 点击时清除字段内容
- 过滤按下的键
- 处理字段内容
- `event.preventDefault()` 方法

### 事件

- App 组件
- 通信
- 与子组件通信
- 与父组件通信
- 表单 "increment()"/"increment"
- `increment()` 方法
- `inject()` 方法
- MyCounter 组件
- `provide()` 方法
- `v-on` 指令
- `event.target.value`

## F

- `fetch(url)` 方法
- `filter()` 方法
- `focus()` 方法

## G

- `getCountries()`
- `getCurrentTime()` 函数
- `getCurrentTime()` 方法

## H

- hexa 修饰符

## I

- `increment()` 函数
- Index 属性
- `init` 变量
- `inject()` 方法

## J

- JavaScript
  - 数组
  - 参见 数组
  - 箭头函数
  - 参见 箭头函数
  - `async` 语句
  - 异步函数
  - 参见 异步函数
  - `await` 语句
  - `const` 关键字
  - `filter()` 方法
  - `let` 关键字
  - `map()` 方法
  - 模块
  - 参见 模块
  - 对象
  - 参见 对象
  - Promise 对象
  - 参见 Promise 对象
  - `var` 关键字

## K

- `key` 属性
- `keydown` 事件

## L

- Lazy 修饰符
- `limits` 数组

## M

- `main.js` 文件
- `map()` 方法

### 修饰符

- lazy
- trim

### 模块

- 定义
- `export` 语句
- `export default` 语法
- HTML 文件
- `import` 语句
- 关键字
- `myModule.js` 文件
- `test.js` 文件

- `mounted()` 方法
- `mounted(el)` 方法

### MyCounter 组件

- App 组件
- 代码
- 可组合函数
- 字体样式
- 表单
- `<h1>` 标签
- `<script setup>` 部分
- 方法
- `useCounter()` 可组合函数
- `useCounterMax()` 可组合函数
- `useGeolocation()` 可组合函数
- `useGeolocationWithDetails()`
- `useMap()`
- `useUpperCase()` 可组合函数
- `useWindowSize()` 可组合函数
- `v-map` 指令

- `myFunction()` 函数

## N

- `node_modules` 目录

## O

- 对象
  - "..." 扩展运算符
  - 解构
  - 函数参数
  - 构建

- `onMounted()` 方法
- `onUpdated()` 生命周期方法
- `onUpdated()` 方法

## P, Q

- Promise 对象
  - 异步任务
  - 回调函数
  - 创建
  - HTTP 请求
  - Image 对象
  - `loadImage()` 函数
  - 方法
  - 状态
  - 用途

- `props.count`
- `provide()` 方法
- `public` 目录

## R

- 响应式
  - App 组件
  - 组合式 API
  - `count` 变量
  - MyCounter 组件
  - 响应式变量
  - `ref()` 方法
  - `ref()` 方法

## S

- `sayHello()` 函数
- `sayHelloArrow()` 函数
- 服务端渲染（SSR）
- `setInterval(callback)` 方法
- `src` 目录
- `src/App.vue` 文件
- `src/assets` 目录
- `src/components` 目录
- `src/directives/max-value.js`
- `startFetch()` 方法

## T

- `then()` 方法
- 传统函数
- Trim 修饰符

## U

- Upper 修饰符

### `useMap()` 可组合函数

- MyCounter 组件
- `onMounted()` 方法
- `useGeolocationWithDetails()`
- 用途
- `v-map` 指令
  - `directives.js` 文件
  - 纬度/经度
  - `<div>` 元素
  - MyCounter 组件

- `updated()` 方法
- 用途
- `watchEffect()` 方法
- `useMap()` 可组合函数
  - DOM 元素
  - leaflet API
    - 安装
    - JavaScript/CSS 文件
  - 地图对象
  - 需求
  - MyCounter 组件
- `v-map` 指令
  - `directives.js` 文件
  - MyCounter 组件

## V

- `v-bind` 指令
  - App 组件
  - `<input v-bind:value="count" />` 更新
  - MyCounter 组件
  - 响应式变量
  - `{{count}}` 的使用
  - 使用属性
  - 在 `<script setup>` 部分中，MyCounter 组件
  - 在 `<template>` 部分中，MyCounter 组件

- `v-bind:key="i"` 指令
- `v-bind:key` 指令
- `v-clearable` 指令
- `v-else` 指令
- `verifyKey()` 方法
- `v-focus:backcolor="bcolor"` 指令
- `v-focus:color="color"` 指令
- `v-focus:colors="colors"` 指令
- `v-focus` 指令

- `v-for` 指令
  - 格式 `v-for="i in n"`
  - index 属性
  - 关于 `key` 属性的规则
  - 使用 `key` 属性
  - `v-for="item, i in items"`

- `v-if` and `v-else` 指令
  - App 组件
  - MyCounter 组件
  - 开始和停止按钮
  - timer 变量
  - 开始/停止按钮

- `v-integers-only` 指令
- `v-integers-only.hexa` 指令
- `v-integers-only.hexa.upper` 指令

### 虚拟 DOM

- 贡献
- 计数器值
- 定义
- MyCounter 组件
- 操作
- 响应性/用户体验
- 更新

- `v-max-value="max"` 指令
- `v-max-value.bold="max"` 指令
- `v-max-value` 指令

- `v-model` 指令
  - 表单中的复选框
  - 在表单中
  - MyForm 组件中的输入字段
  - 表单中的单选按钮
  - 响应式变量
  - 选择列表
  - *对比* `v-bind`

- `v-on`
- `v-show` 指令
- `v-timer` 指令
- `v-timer.chrono`
- `v-timer.ms`
- `vueapp` 目录

### Vue.js 应用

- 组合式 API
- 配置文件
- `npm run start` 命令
- `package.json` 文件
  - `scripts` 键
  - start 脚本

- 创建
- 分解为组件
- 生态系统
- 启动
- 学习/实现
- `main.js` 文件
- Node.js
- `node_modules` 目录
- 性能/大小
- `public` 目录
- 响应性
- `src` 目录
- `src/App.vue` 文件
- `src/assets` 目录
- `src/components` 目录

- 另请参见 应用程序
  - TaskList
  - TaskItem 组件
  - TaskListHeader/TaskListFilter/TaskListFooter 组件
  - TaskName/TaskCheckbox/TaskDueDate 组件

- URL
- `vueapp` 目录
- Vue CLI

### Vue.js 指令

- 参见 指令

## W, X, Y, Z

- `watch()` 方法
- `watchEffect()` 方法
