# 4. 第 4 天：在 Vue.js 中构建应用

在本章中，我们将深入探讨现代 Web 开发的一个基本方面：客户端与服务器之间通过 HTTP 请求进行通信。你将学习如何向远程服务器发送请求以获取数据，并在你的 Vue.js 应用中使用这些数据。

我们将构建一个实际应用来实现这些概念。该应用将显示全球所有国家的列表，允许用户根据在搜索字段中输入的内容来过滤此列表。为了实现这一点，我们将使用以下 URL 提供的 REST API：[`https://restcountries.com/v3.1/all`](https://restcountries.com/v3.1/all)。

因此，你不仅会巩固 Vue.js 技能，还将获得处理 JSON 数据以及与 REST API 交互的新技能。

### REST API 简介

国家列表从以下 URL 获取：[`https://restcountries.com/v3.1/all`](https://restcountries.com/v3.1/all)。
如果你在浏览器中输入此 URL，将会收到如下 JSON 格式的响应：

![](img/616467_1_En_4_Fig1_HTML.jpg)

窗口截图。它列出了原始数据下的选项，包括巴巴多斯的官方名称和通用名称，及其相应的状态、货币、首都、大洲、次区域和语言。

**图 4-1**  
来自 URL [`https://restcountries.com/v3.1/all`](https://restcountries.com/v3.1/all) 的响应

显示的响应表明，提供的数据对应一个 JavaScript 对象数组，其中包含每个国家的详细信息。

本示例的目标是向该服务器发送一个 HTTP 请求，然后将响应以列表形式显示在浏览器中。

### 应用界面

此处，我们将根据用户操作描述应用的所有界面。

启动应用后，会获取国家列表（图 4-2）并进行显示（图 4-3）：

![](img/616467_1_En_4_Fig3_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：`文件`、`编辑`、`视图`、`历史`、`书签`、`工具`以及`帮助`。其中包含一个国家字段，列出了多个国家，例如：阿富汗、阿尔巴尼亚、阿尔及利亚、美属萨摩亚、安道尔、安哥拉、安圭拉和南极洲。

**图 4-3**  
检索并显示国家列表

![](img/616467_1_En_4_Fig2_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：`文件`、`编辑`、`视图`、`历史`、`书签`、`工具`以及`帮助`。其中包含国家字段，显示国家列表并正在获取数据。

**图 4-2**  
正在获取国家列表

“国家”输入字段允许输入国家名称的开头部分。在图 4-4 中显示的国家将是以输入字母开头的那些国家。

如果在字段中输入“e”，则只会显示名称以“e”开头的国家：

![](img/616467_1_En_4_Fig4_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：`文件`、`编辑`、`视图`、`历史`、`书签`、`工具`以及`帮助`。其中包含国家字段，列出了以下国家：厄瓜多尔、埃及、萨尔瓦多、赤道几内亚、厄立特里亚、爱沙尼亚、斯威士兰和埃塞俄比亚。

**图 4-4**  
根据输入的国家名称开头部分过滤列表

列表会随着输入内容的输入而更新。
接下来看看如何用 Vue.js 实现这个应用。我们将从把应用分解为组件开始。

### 将应用分解为组件

该应用将由两个组件组成：

1.  `App` 组件，包含整个应用。它将包含一个国家名称的输入字段和一个包含国家列表的 `MyCountries` 组件。

2.  `MyCountries` 组件，包含国家列表，并显示那些名称以（来自 `App` 组件的）国家名称字段中输入字母开头的国家。

为了实现这一点，`MyCountries` 组件应有一个代表 `App` 组件中输入的国家名称的属性。只要在输入字段中修改了国家名称，`MyCountries` 组件就会自动刷新。

我们可以如下开始编写 `App` 和 `MyCountries` 组件：

**App 组件（`src/App.vue` 文件）**

```
import MyCountries from './components/MyCountries.vue'
import { ref } from "vue";
const name = ref("");

Country: <input v-model="name" />
```

国家名称输入字段与一个响应式变量 `name` 相关联，该变量通过 `v-model` 指令随输入过程更新。此响应式变量 `name` 作为属性传递给 `MyCountries` 组件，当属性值发生变化时，该组件将自动更新。

以下简洁地勾勒了 `MyCountries` 组件。目前，它仅显示传递给它的 `name` 属性的值，以及在检索到国家列表之前显示的“正在检索国家...”消息。

**MyCountries 组件（`src/components/MyCountries.vue` 文件）**

```
import { defineProps, ref } from "vue";
defineProps(["name"]);
const names = ref([]);   // 列表中显示的国家名称
let countries = [];       // 所有国家名称（仅在启动时检索一次）

<div v-show="!countries.length">Fetching countries in progress...</div>
Country List
Entered Country: {{name}}

<li v-for="n in names">{{n}}</li>
```

让我们对 `MyCountries` 组件的代码做一些观察：

1.  `name` 属性通过 `defineProps(["name"])` 获取，然后在 `<template>` 中用 `{{name}}` 显示。确实，这确保了 `App` 组件和 `MyCountries` 组件之间的通信已建立。

2.  “正在获取国家列表...”等待文本仅在尚未检索到国家列表时显示。这是通过 `v-show` 指令实现的，条件为 `"!countries.length"`，这意味着只有当检索到的国家列表为空时，关联的 `<div>` 才会显示。

3.  响应式变量 `names` 包含所有检索到的国家列表，并根据传递的 `name` 属性值进行更新。它使用 `v-for` 指令以列表 `<li>` 形式显示。

4.  `countries` 变量代表所有国家名称的列表，仅在应用启动时检索一次。

让我们看看这两个组件实现后产生的结果：

![](img/616467_1_En_4_Fig5_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：`文件`、`编辑`、`视图`、`历史`、`书签`、`工具`以及`帮助`。其中包含国家字段，显示国家列表并正在获取数据。

**图 4-5**  
应用启动（临时状态）



如果在输入字段中键入国家名称的开头部分，该名称应显示在`MyCountries`组件中。这证明了`App`组件与`MyCountries`组件之间基于属性的通信正在生效：

![](img/616467_1_En_4_Fig6_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中包含国家字段，显示国家列表和已输入的国家“美国”。

**图 4-6** 输入国家名称

基础组件已经创建完成。现在，让我们对其进行增强以完成应用程序的最终开发。

## 获取国家列表

首先，我们获取并显示国家列表。此列表仅在应用程序启动时检索一次。我们在`MyCountries`组件中执行此操作。为确保该操作仅在启动时执行一次，我们决定在`onMounted()`方法中完成，该方法在组件挂载到 DOM 时被调用。

**获取国家名称列表（`src/components/MyCountries.vue`文件）**

```vue
import { defineProps, ref, onMounted } from "vue";
defineProps(["name"]);
const names = ref([]);   // 列表中显示的国家名称
let countries= [];       // 所有国家名称（仅在启动时检索一次）
onMounted(() => {
  var url = "https://restcountries.com/v3.1/all";
  fetch(url)
    .then((res) => res.text())
    .then((data) => {
      countries = JSON.parse(data).map(function(elem) {
        return elem.name.common;
      });
      // 按字母升序排序
      countries = countries.sort((n1, n2) => {
        if (n1 > n2) return 1;
        if (n1 < n2) return -1;
        return 0;
      });
      names.value = countries;
    })
    .catch((err) => names.value = [err.toString()]);
});
```

```html
<template>
  <div>
    <h3>国家列表：</h3>
    <p v-if="countries.length === 0">正在获取国家列表...</p>
    <ul>
      <li v-for="n in names" v-bind:key="n">{{n}}</li>
    </ul>
  </div>
</template>
```

我们使用 JavaScript 的`fetch(url)`方法向服务器发起请求。服务器的响应随后被转换并放入一个按字母排序的数组`countries`中。请注意，我们使用`elem.name.common`来获取国家名称。您可以查看图 4-1 来了解完整的 JSON 响应。该数组随后被传递给响应式变量`names`，并通过组件`<template>`部分中的`v-for`指令以列表形式显示。此外，由于`countries`数组将被填充至少一个元素，因此“正在获取国家列表...”等待文本将被隐藏，国家列表将会显示。

在此上下文中，我们使用了 JavaScript 的 Promise，通过`then()`和`catch()`方法实现。此程序的另一个版本则使用了 JavaScript 的`async`和`await`指令。

**使用`async`和`await`指令 (`src/components/MyCountries.vue`文件)**

```vue
import { defineProps, ref, onMounted } from "vue";
defineProps(["name"]);
const names = ref([]);   // 列表中显示的国家名称
let countries= [];       // 所有国家名称（仅在启动时检索一次）
async function getCountries() {
  var url = "https://restcountries.com/v3.1/all";
  var response = await fetch(url);
  var data = await response.text();
  countries = JSON.parse(data).map(function(elem) {
    return elem.name.common;
  });
  // 按字母升序排序
  countries = countries.sort((n1, n2) => {
    if (n1 > n2) return 1;
    if (n1 < n2) return -1;
    return 0;
  });
  return countries;
}
onMounted(async () => {
  names.value = await getCountries();
});
```

```html
<template>
  <div>
    <h3>国家列表：</h3>
    <p v-if="countries.length === 0">正在获取国家列表...</p>
    <ul>
      <li v-for="n in names" v-bind:key="n">{{n}}</li>
    </ul>
  </div>
</template>
```

我们创建了`getCountries()`函数作为异步函数，在`onMounted()`方法中直接通过`async`和`await`指令调用。无论使用哪个程序版本，国家列表都会被检索并显示：

![](img/616467_1_En_4_Fig7_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中包含国家字段，列出了几个国家，包括阿富汗、阿尔巴尼亚、阿尔及利亚、美属萨摩亚、安道尔、安哥拉、安圭拉和南极洲。

**图 4-7** 检索并显示的国家列表

国家列表现已成功检索并显示。接下来，让我们探讨如何根据在国家字段中输入的国家名称开头部分来过滤列表。

## 根据输入的名称过滤国家列表

目前，在国家名称字段中输入字符不会对显示的列表产生任何变化。这是预料之中的，因为`MyCountries`组件尚未考虑传递给它`name`属性。要根据输入的名称过滤国家列表，您需要执行以下代码块：

**根据输入的名称过滤列表**

```javascript
let countriesFiltered = countries.filter((n) => {
  // 构建正则表达式
  const reg = new RegExp("^" + props.name, "i");
  if (n.match(reg)) return true;   // 保留该国家名称在列表中
  else return false;               // 不保留该国家名称在列表中
});
names.value = countriesFiltered;   // 更新显示的列表
```

让我们对这个代码块做一些解释：

1.  变量`countriesFiltered`包含一个由初始数组`countries`构建的国家名称数组。例如，如果我们想在列表中保留以`"fr"`开头的国家名称，我们就使用正则表达式`"^fr"`，其中`"fr"`是通过`name`属性传递并包含在`props.name`中的单词。
2.  在`RegExp`类中用作第二个参数的`"i"`表示不区分大小写，意味着忽略国家名称中的大写或小写区别。
3.  `filter()`方法返回一个新数组，指示是否保留（`return true`）或拒绝（`return false`）初始元素。
4.  然后，只需要用这个新的国家名称列表更新响应式变量`names`，通过编写`names.value = countriesFiltered`即可完成。

现在，问题来了：这个代码块应该放在哪里？有人可能会想把它放在组件的`onUpdated()`方法中，该方法在组件更新时被调用，但这不是一个好主意。在这部分代码中更新响应式变量`names`会导致无限循环，因为它会触发组件的再次更新，进而导致`onUpdated()`方法被再次调用。为了避免此类问题，Vue.js 创建了`watch()`方法，它允许你在变量更新时执行任务。这里要观察的变量是`props.name`，即`MyCountries`组件中`name`属性的值。

### 使用`watch()`方法

`watch(name, callback)`方法用于观察名为`name`的响应式变量所发生的变化，并在发生变化时调用处理函数`callback(newValue, oldValue)`：

*   `newValue`参数对应于被观察响应式变量的新值。
*   `oldValue`参数对应于被观察响应式变量的旧值。

`watch()`方法通常用于监控响应式变量的变化，但接下来将展示使用`watch()`方法观察非响应式变量（如`props.name`）也是可行的。让我们使用`watch()`方法，将前面的代码块写入一个针对`props.name`的`watch()`函数中：

**`MyCountries`组件 (`src/components/MyCountries.vue`文件)**


```vue
import { defineProps, ref, onMounted, watch } from "vue";
const props = defineProps(["name"]);
const names = ref([]);   // 列表中显示的国家名称
let countries= [];       // 所有国家名称（仅在启动时获取一次）
onMounted(() => {
var url = "https://restcountries.com/v3.1/all";
fetch(url)
.then((res) => res.text())
.then((data) => {
countries = JSON.parse(data).map(function(elem) {
return elem.name.common;
});
// 按字母升序排列
countries = countries.sort((n1, n2) => {
if (n1 > n2) return 1;
if (n1 < n2) return -1;
return 0;
});
})
.catch((err) => names.value = [err.toString()]);
});
watch(props.name, (newName) => {
let countriesFiltered = countries.filter((n) => {
const reg = new RegExp("^" + newName, "i");
if (n.match(reg)) return true;
else return false;
});
names.value = countriesFiltered;
});
```

国家列表：
正在获取国家列表...

{{n}}

确实，测试功能至关重要。让我们运行程序并在输入字段中输入字符，以验证其运行情况。

![](img/616467_1_En_4_Fig8_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、视图、历史记录、书签、工具和帮助。窗口内包含一个国家字段，列出了多个国家。其中一些国家是阿富汗、阿尔巴尼亚和阿尔及利亚。高亮显示的国家字段中写着“法国”。

**图 4-8** — 国家列表未更新

看来筛选功能并未生效。解释如下：当我们编写`watch(props.name, callback)`时，我们观察的是在编写`watch()`函数那一刻（即初始化或设置期间）变量`props.name`的值。然而，由于变量`props.name`并非响应式，因此需要根据输入字段中输入的内容来更新`props.name`的值。为了实现这一点，我们需要创建一个“getter”函数来检索`props.name`的当前值。这可以简单地写成`()=>props.name`。因此，我们编写如下代码：

**MyCountries 组件（`src/components/MyCountries.vue`文件）**

```vue
import { defineProps, ref, onMounted, watch } from "vue";
const props = defineProps(["name"]);
const names = ref([]);   // 列表中显示的国家名称
let countries= [];       // 所有国家名称（仅在启动时获取一次）
onMounted(() => {
var url = "https://restcountries.com/v3.1/all";
fetch(url)
.then((res) => res.text())
.then((data) => {
countries = JSON.parse(data).map(function(elem) {
return elem.name.common;
});
// 按字母升序排列
countries = countries.sort((n1, n2) => {
if (n1 > n2) return 1;
if (n1 < n2) return -1;
return 0;
});
})
.catch((err) => names.value = [err.toString()]);
});
watch(()=>props.name, (newName) => {
let countriesFiltered = countries.filter((n) => {
const reg = new RegExp("^" + newName, "i");
if (n.match(reg)) return true;
else return false;
});
names.value = countriesFiltered;
});
```

国家列表：
正在获取国家列表...

{{n}}

确实，使用`()=>props.name`这种表示法会返回`props.name`的当前值，从而允许对其进行观察并与先前值进行比较。让我们验证这是否有效：

![](img/616467_1_En_4_Fig9_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、视图、历史记录、书签、工具和帮助。它包含一个国家字段，列出了以下国家：法国、法属几内亚、法属波利尼西亚以及法属南半球和南极领地。

**图 4-9** — 功能正常的国家筛选器

我们已成功根据用户在输入字段中输入字符来筛选列表。`watch()`方法帮助我们实现了这一点。Vue.js 还提供了另一种过滤方法，即`watchEffect()`方法。让我们看看如何使用它进行列表过滤。

## 使用 `watchEffect()` 方法

`watchEffect(callback)`方法与我们之前讨论的`watch(name, callback)`方法类似，但存在一些差异。其并非在参数中指定被观察变量的名称，被观察的变量（*无论是否为响应式*）将是回调函数中使用到的那些变量。Vue.js 在每次组件初始化时执行回调函数，以确定将要被观察的变量。如果变量出现在回调函数中未在启动时执行的部分，那么这些变量将不会被观察，也就不会触发回调函数的后续执行。

`watchEffect()`方法可以总结为三点：

1.  **自动依赖检测**：与需要显式指定要观察的变量的`watch()`不同，`watchEffect(callback)`会自动检测回调函数中访问到的变量。
2.  **初始执行**：`watchEffect(callback)`在组件初始化期间执行一次回调函数，以识别要观察的变量。
3.  **未执行的部分**：如果变量存在于初始化期间未执行的代码部分中（例如，在未被执行的条件下分支中），则这些变量不会作为依赖项被记录，也不会触发回调函数的后续执行。

让我们使用`watchEffect()`方法来替代之前的`watch()`方法。我们希望在`watchEffect()`中观察`props.name`变量，以便根据输入的国家名称修改列表。为此，该变量必须在回调函数的首次执行（发生在`MyCountries`组件初始化时）中被使用。如果我们将对`watch()`方法的直接调用替换为对`watchEffect()`方法的调用，则编写如下：

**使用 `watchEffect()` 方法（文件 `src/components/MyCountries.vue`）**

```vue
import { defineProps, ref, onMounted, watchEffect } from "vue";
const props = defineProps(["name"]);
const names = ref([]);   // 列表中显示的国家名称
let countries= [];       // 所有国家名称（仅在启动时获取一次）
onMounted(() => {
var url = "https://restcountries.com/v3.1/all";
fetch(url)
.then((res) => res.text())
.then((data) => {
countries = JSON.parse(data).map(function(elem) {
return elem.name.common;
});
// 按字母升序排列
countries = countries.sort((n1, n2) => {
if (n1 > n2) return 1;
if (n1 < n2) return -1;
return 0;
});
})
.catch((err) => names.value = [err.toString()]);
});
watchEffect(() => {
let countriesFiltered = countries.filter((n) => {
const reg = new RegExp("^" + props.name, "i");
if (n.match(reg)) return true;
else return false;
});
names.value = countriesFiltered;
});
```

国家列表：
正在获取国家列表...

{{n}}

可以验证这并不起作用，这也是意料之中的，因为要使变量`props.name`位于组件初始化期间执行的代码块内，就需要执行`filter()`方法，但这里并非如此，因为`countries`数组最初是空的。一种解决方法是包含语句`console.log(props.name)`，从而有效利用变量`props.name`供后续观察。对`watchEffect()`方法的修改如下：

**在 `watchEffect()` 中使用 `console.log(props.name)`**

```vue
watchEffect(() => {
console.log(props.name); // 请勿删除：允许观察 props.name
let countriesFiltered = countries.filter((n) => {
const reg = new RegExp("^" + props.name, "i");
if (n.match(reg)) return true;
else return false;
});
names.value = countriesFiltered;
});
```

让我们验证变量 `props.name` 现在是否正在被观察：

![](img/616467_1_En_4_Fig10_HTML.jpg)
```


# 排版后的文档

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中国家字段包含以下国家：法国、法属圭亚那、法属波利尼西亚和南极领地。窗口底部有一个控制台。

**图 4-10**

`props.name` 变量由 `watchEffect()` 观察

为了提供全面的解释，还可以提供另一种过滤列表的方法，即使用 `provide()` 和 `inject()` 方法，这两个方法支持在多个组件之间共享数据。接下来我们就探讨一下如何使用它们。

## 使用 `provide()` 和 `inject()` 方法

通过使用 `provide()` 和 `inject()` 方法，可以实现另一种程序结构。响应式变量 `name` 不再作为属性传递给 `MyCountries`，而是通过 `App` 组件中的 `provide()` 方法进行传递，并在 `MyCountries` 组件中使用 `inject()` 方法来获取。`App` 组件变为以下形式：

**App 组件（文件 `src/App.vue`）**

```vue
import MyCountries from './components/MyCountries.vue'
import { ref, provide } from "vue";
const name = ref("");
provide("name", name);

Country:
```

现在，`MyCountries` 组件不再使用 `name` 属性。然而，这个响应式变量是通过 `provide("name", name)` 方法传递给子组件的，并将在 `MyCountries` 组件中通过 `inject("name")` 方法来获取。`MyCountries` 组件修改如下：

**MyCountries 组件（文件 `src/components/MyCountries.vue`）**

```vue
import { ref, onMounted, watch, inject } from "vue";
const names = ref([]);   // 列表中显示的国家名称
let countries = [];       // 所有国家名称（仅在启动时获取一次）
const name = inject("name");   // 获取响应式变量 name
onMounted(() => {
  var url = "https://restcountries.com/v3.1/all";
  fetch(url)
    .then((res) => res.text())
    .then((data) => {
      countries = JSON.parse(data).map(function(elem) {
        return elem.name.common;
      });
      // 按字母升序排列
      countries = countries.sort((n1, n2) => {
        if (n1 > n2) return 1;
        if (n1 < n2) return -1;
        return 0;
      });
    })
    .catch((err) => names.value = [err.toString()]);
});
watch(name, () => {
  let countriesFiltered = countries.filter((n) => {
    const reg = new RegExp("^" + name.value, "i");
    if (n.match(reg)) return true;
    else return false;
  });
  names.value = countriesFiltered;
});

Country List:
  Fetching countries in progress...

  {{n}}
```

响应式变量 `name` 可以直接使用 `watch(name, callback)` 方法进行观察，因为这里观察的正是响应式变量 `name` 本身，而不是像之前那样通过 `props.name` 传递的属性。让我们验证一下这是否有效：

![](img/616467_1_En_4_Fig11_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中国家字段包含多个国家，其中包括福克兰群岛、法罗群岛、斐济、芬兰和法国。

**图 4-11**
使用 `provide()` 和 `inject()`

## 为输入字段设置焦点

可以通过在页面显示时立即将焦点设置到输入字段来进一步优化程序。为此，将使用 DOM API 提供的 `focus()` 方法。我们需要修改包含要聚焦的输入字段的 `App` 组件。使用 `onMounted()` 方法来访问与该输入字段对应的 DOM 元素。

**为输入字段设置焦点（文件 `src/App.vue`）**

```vue
import MyCountries from './components/MyCountries.vue'
import { ref, provide, onMounted } from "vue";
const name = ref("");
provide("name", name);
onMounted(() => document.querySelector("input[type=text]").focus());

Country:
```

通过 DOM API 访问输入字段，例如使用 `document.querySelector(selector)`。剩下的就是在此元素上使用 DOM API 的 `focus()` 方法来为其设置焦点。

![](img/616467_1_En_4_Fig12_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中国家字段包含多个国家，其中包括阿富汗、阿尔巴尼亚、阿尔及利亚、美属萨摩亚、安道尔、安哥拉和安圭拉。

**图 4-12**
输入字段直接获得焦点

在下一章中，我们将探讨创建一个新的指令来直接为输入字段设置焦点，这将提供一种更优化的方法。

# 结论

您现在已经全面了解了如何在 Vue.js 应用程序中执行 HTTP 请求。您已学会从远程服务器检索数据并将其无缝集成到您的应用程序中。国家列表的示例让您实践了这些概念，为您提供了实用且具体的经验。

虽然我们已经探讨了如何利用外部数据源，但下一章将进一步带您深入了解如何自定义和优化 Vue.js 应用程序。我们将深入探讨创建新指令和组合式函数，这些强大的工具使您能够构建高级功能并高效地重用应用程序逻辑。这些技术将使您的代码更简洁，功能更强大。

# 第 5 天：掌握在 Vue.js 中创建指令

我们已经介绍了 Vue.js 的主要功能。现在，让我们探讨如何通过创建新指令来扩展这些功能。Vue.js 提供了标准指令，例如 `v-show`、`v-if`、`v-for`、`v-bind` 或 `v-on`。我们可以创建专用于我们应用程序组件的自定义指令。

## 为什么创建新指令？

创建自定义指令具有多项优势，可以显著提高代码质量和可维护性。其中一些好处包括：

1. **代码可重用性**：将常用的行为封装到指令中，并在多个组件中重用。
2. **清晰度和可读性**：使用命名良好的指令可以使模板更具可读性和表现力。
3. **可测试性**：指令可以独立进行测试，便于验证其功能是否正确。
4. **可扩展性**：可以轻松扩展现有指令的功能，或为自定义行为创建新指令。

创建自定义指令的能力有助于实现良好的代码组织、可重用性和可读性。

现在我们已经了解了编写自定义指令的用途，接下来让我们深入研究如何组织指令使用时将要执行的代码。

## 指令的生命周期

Vue.js 指令是一个 JavaScript 对象，它可以拥有以下一个或多个生命周期属性。每个属性都是一个方法，在指令所应用的 DOM 元素生命周期的不同阶段被调用。这允许我们在每个阶段执行特定的操作：

1. `beforeMount(el, binding)`：在元素 `el` 被插入到 DOM 之前调用
2. `mounted(el, binding)`：在元素 `el` 刚被添加到 DOM 后调用
3. `beforeUpdate(el, binding)`：在元素 `el` 更新之前调用，例如，当响应式变量发生变化时
4. `updated(el, binding)`：在元素 `el` 更新之后调用
5. `beforeUnmount(el, binding)`：在元素 `el` 即将从 DOM 中移除之前调用
6. `unmounted(el, binding)`：在元素 `el` 已从 DOM 中移除之后调用

在上述方法中，最常使用的是 `mounted()` 方法。当 `el` 元素被附加到 DOM 时，它会执行一次。

通过使用这些方法，您可以在指令所应用的元素生命周期的不同时刻执行特定的操作。

这些方法中的每一个都接受两个参数：`el` 和 `binding`：
- `el`：与指令关联的 DOM 元素（指令所在的那个元素）。



`binding`: 一个包含指令附加信息的对象。该对象可以拥有以下几个属性：

-   `binding.value`: 传递给指令的值（如果指令后带有“=”号，则该值在“=”号之后指定）。
-   `binding.arg`: 传递给指令的参数（如果使用了的话）。参数通过“:”字符与指令分隔。只能指定一个参数。例如，对于`v-bind:value`指令，`binding.arg`的值为`"value"`。
-   `binding.modifiers`: 一个对象，表示应用于指令的修饰符。可以指定多个修饰符，用“.”分隔。
-   `binding.instance`: 使用指令的组件实例。
-   `binding.dir`: 一个包含指令本身信息的对象。

有人可能会问：应该把指令放在哪里？
根据 Vue.js 官方文档，指令主要设计用于应用于 DOM 节点，即 HTML 元素。虽然可以将指令应用于 Vue.js 组件，但 Vue.js 并不明确鼓励或推荐这种用法。

## 创建新指令

要创建一个新指令，我们使用`app.directive(name, callback)`方法。`app`对象由`createApp(App)`方法返回。`createApp(App)`方法在应用的`src/main.js`文件中使用，用于创建 Vue.js 应用程序。
新创建的指令将从`src/main.js`文件中集中管理。它们可以直接在此文件中指定，也可以从包含它们的文件中导入。让我们通过创建一个`focus`指令来探索这两种可能性，该指令将在组件模板中以`v-focus`的形式使用。这个`v-focus`指令旨在为它所应用到的 HTML 元素（例如输入字段）提供焦点。
请注意，我们在 JavaScript 程序中以名称`focus`定义指令，但在模板中以名称`v-focus`使用它。

### 步骤 1：在 src/main.js 文件中创建指令

我们从最简单的情况开始，将`focus`指令直接插入到`src/main.js`文件中。`src/main.js`文件内容如下：

**Focus 指令（文件 src/main.js）**

```
import { createApp } from 'vue';
import App from './App.vue';
const focusDirective = {
mounted(el) {
el.focus();
}
};
const app = createApp(App);
// 在应用程序中创建指令
app.directive("focus", focusDirective);
app.mount('#app');
```

`main.js`文件被修改，以获取由`createApp(App)`方法返回的`app`变量的值。
随后，使用`app.directive()`方法来创建一个可在应用程序中使用的指令。
`mounted(el)`方法用于定义指令。当关联的 DOM 元素`el`被插入到 DOM 中时，此方法会在指令的生命周期中被调用。
然后，该指令被用于`MyCounter`组件，该组件显示一个应用了`v-focus`指令的输入字段。

**MyCounter 组件（文件 src/components/MyCounter.vue）**

```

MyCounter 组件
计数器值：

```

`App`组件显示了`MyCounter`组件：

**App 组件（文件 src/App.vue）**

```
import MyCounter from './components/MyCounter.vue'

```

让我们启动应用程序。输入字段会自动获得焦点，无需点击。

![](img/616467_1_En_5_Fig1_HTML.jpg)

一个 Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含了显示“我的计数器组件”以及计数器值字段的文本。

**图 5-1** 指令 `v-focus`

我们已经了解了如何将新指令直接插入到`src/main.js`文件中。然而，为了避免为每个添加的指令修改这个对应用程序运行至关重要的文件，使用另一个文件更为实用。

### 步骤 2：在指令文件中创建指令

现在让我们探索另一种定义指令的方法，而无需像之前那样为每个新添加的指令修改`src/main.js`文件。
创建`src/directives.js`文件，该文件将包含我们的新指令。这个文件将被导入到`src/main.js`文件中。
修改`src/main.js`文件以考虑在`src/directives.js`文件中定义的指令。
`src/directives.js`文件内容如下，其中包含了 focus 指令：

**Focus 指令（文件 src/directives.js）**

```
const focusDirective = {
mounted(el) {
el.focus();
}
};
export default {
focus : focusDirective,
}
```

该指令被定义为一个对象`focusDirective`，如前所述。`export default`语句用于将此功能传递给使用它的文件。在这里，是`src/main.js`文件利用了`src/directives.js`的内容。
下面是这个文件的描述：

**创建在 src/directives.js 中定义的指令（文件 src/main.js）**

```
import { createApp } from 'vue';
import App from './App.vue';
import directives from "./directives.js"
const app = createApp(App);
for (let name in directives) {
// 在应用程序中创建名为 name 的指令
app.directive(name, directives[name]);
}
app.mount('#app');
```

`directives.js`文件被导入，得到的`directives`变量是一个形式为`{ focus, ... }`的对象。我们遍历这个对象的属性，并对每个属性`name`使用`app.directive(name)`方法。
这样，以后添加新指令时，只需修改`src/directives.js`文件即可。添加新指令时，`src/main.js`文件不再需要修改。
然而，更好的做法是将每个指令放在单独的文件中，如下所述。

### 步骤 3：在单独的文件中创建指令

之前创建的指令文件的一种变体是将每个指令外部化到单独的文件中。`src/directives.js`文件则只需导入与每个指令关联的外部文件。
让我们创建与`v-focus`指令关联的`focus.js`文件。
同时，创建`src/directives`目录，该目录将包含每个指令的文件，每个指令都在单独的文件中创建。

**Focus 指令（文件 src/directives/focus.js）**

```
const focusDirective = {
mounted(el) {
el.focus();
}
};
export default focusDirective;
```

指令文件必须被导入到`src/directives.js`文件中：

**导入 focus 指令（文件 src/directives.js）**

```
import focus from "./directives/focus";
export default {
focus,
}
```

如果你想要导入其他指令，只需以相同的方式将它们添加到`src/directives.js`文件中。其他文件，如`App.vue`和`MyCounter.vue`，与之前的版本保持一致。功能保持不变。

![](img/616467_1_En_5_Fig2_HTML.jpg)

一个 Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含了显示“我的计数器组件”以及计数器值字段的文本。

**图 5-2** 单独文件中的指令 `v-focus`

为了确保 Vue.js 应用程序具有更好的可维护性，后一种将指令写在单独文件中的解决方案为发展提供了更好的前景。现在让我们探讨一些使用 Vue.js 提供的各种可能性来编写指令的示例。

## 仅允许数字输入的指令 v-integers-only

让我们通过创建一个新指令来说明我们的示例，该指令只允许在输入字段中输入数字。我们将此指令命名为`v-integers-only`。

我们将以不同形式使用此指令：

1.  `v-integers-only`: 这是指令最简单的形式。以这种方式使用时，该指令表示输入字段中只能使用 0 到 9 的数字。



2.  `v-integers-only.hexa`：当使用`hexa`修饰符时，它意味着修改指令的基本行为，以也允许十六进制字符，即字母“a”到“f”或“A”到“F”。

3.  `v-integers-only.hexa.upper`：`upper`修饰符与`hexa`修饰符一起使用。它意味着在输入过程中，将字符“a”到“f”替换为字符“A”到“F”。因此，输入“123abc”会变成“123ABC”。

让我们看看如何编写使用`v-integers-only`指令的这些不同形式。

### 第一步：形式为`v-integers-only`的指令

让我们从编写指令的最简单形式开始。当此指令存在于输入字段时，它只允许在该字段中输入数字 0 到 9。任何其他字符（移动箭头键除外）都不会被接受。

请注意，我们之前已经创建了一个只允许在输入字段中输入数字的组件（参见第 3 章）。然而，我们使用了事件来管理输入字段，这使组件的编写变得复杂。在这里，我们提议将事件处理逻辑移到指令中，而不是组件中。

提醒一下，`MyCounter`组件如下所示：

**MyCounter 组件 (文件`src/components/MyCounter.vue`)**

```
import { ref } from "vue"
const count = ref();
const verifyKey = () => {
const numbers = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"];
const moves = ["Backspace", "ArrowLeft", "ArrowRight",
"Delete", "Tab", "Home", "End"];
let authorized;  // 输入字段中允许的键
authorized = [...numbers, ...moves];
// 如果键不被允许，则不进行处理。
// 事件对象在此处可用。
if (!authorized.includes(event.key)) event.preventDefault();
}

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```

放置在`<input>`元素上的`verifyKey()`方法，过滤键盘按键，只允许数字键或移动和删除键。

让我们创建一个执行相同处理的指令。为此，我们创建指令文件`src/directives/integers-only.js`，然后将其包含在全局文件`src/directives.js`中。

**指令`v-integers-only` (文件`src/directives/integers-only.js`)**

```
const integersOnly = {
mounted(el) {
el.addEventListener("keydown", (event) => {
const numbers = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"];
const moves = ["Backspace", "ArrowLeft", "ArrowRight",
"Delete", "Tab", "Home", "End"];
let authorized;  // 输入字段中允许的键
authorized = [...numbers, ...moves];
// 如果键不被允许，则不进行处理。
// 事件对象在此处可用。
if (!authorized.includes(event.key)) event.preventDefault();
});
},
}
export default integersOnly;
```

我们使用 DOM 中定义的`addEventListener()`方法来监听传递给`mounted(el)`方法的 DOM 元素`el`上的`keydown`事件。指令程序的其余部分与编写`MyCounter`组件时所做的类似。

该指令被集成到指令文件`src/directives.js`中：

**将指令添加到指令文件 (文件`src/directives.js`)**

```
import focus from "./directives/focus";
import integersOnly from "./directives/integers-only";
export default {
focus,
integersOnly,  // 它将以 v-integers-only 的形式使用
}
```

该指令被导出为`integersOnly`，但将以`v-integers-only`的形式使用。请注意，以`v-integersOnly`的形式使用也是可行的，但不推荐。

我们在`MyCounter`组件中使用此指令，该组件变得比以前更简单：

**使用`v-integers-only`指令 (文件`src/components/MyCounter.vue`)**

```
import { ref } from "vue"
const count = ref();

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```

我们同时使用了两个新创建的指令：`v-focus`和`v-integers-only`。

![](img/616467_1_En_5_Fig3_HTML.jpg)

一个 vue 应用程序窗口的截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。它包含文本："my counter component"，带有响应式变量`count`和输入值"123"。

**图 5-3** 使用`v-integers-only`指令

现在，输入字段中只允许数字字符和移动箭头键。

### 第二步：形式为`v-integers-only.hexa`的指令

对`v-integers-only`指令的一种改进是允许在字段中输入十六进制字符。不是编写一个新的指令（使用新名称，例如`v-integers-hexa-only`），Vue.js 允许通过关联所谓的修饰符来使用相同的指令名称。只需在指令名称后，用“.”分隔，指明所使用的修饰符名称即可。

以`v-integers-only.hexa`形式使用的`hexa`修饰符，允许修改`v-integers-only`指令的行为，以在字段中除了数字 0-9 之外，还允许输入十六进制字符。

让我们看看如何修改`v-integers-only`指令，以在使用时考虑到`hexa`修饰符。

指令的每个生命周期方法都接受`binding`参数作为第二个参数，例如`mounted(el, binding)`。`binding`参数包含关于指令的附加信息，例如`binding.modifiers`，它是一个指示指令编写中使用的修饰符的对象。

因此，如果`binding.modifiers.hexa`为`true`，则意味着在指令中使用了`hexa`修饰符。

`v-integers-only`指令被修改以考虑这个`hexa`修饰符：

**在`v-integers-only`指令中考虑`hexa`修饰符 (文件`src/directives/integers-only.js`)**

```
const integersOnly = {
mounted(el, binding) {
el.addEventListener("keydown", (event) => {
const numbers = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"];
const moves = ["Backspace", "ArrowLeft", "ArrowRight",
"Delete", "Tab", "Home", "End"];
const letters = ["a", "b", "c", "d", "e", "f", "A", "B", "C", "D", "E", "F"];
let authorized;  // 输入字段中允许的键
// 如果存在 hexa 修饰符，则允许十六进制字符
if (binding.modifiers.hexa) authorized = [...numbers, ...letters, ...moves];
else authorized = [...numbers, ...moves];
// 如果键不被允许，则不进行处理。
// 事件对象在此处可用。
if (!authorized.includes(event.key)) event.preventDefault();
});
},
}
export default integersOnly;
```

`MyCounter`组件使用这种新形式的指令：

**使用`v-integers-only.hexa`指令 (文件`src/components/MyCounter.vue`)**

```
import { ref } from "vue"
const count = ref("");

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```

我们验证输入字段现在除了数字 0-9 之外，还接受十六进制字符：

![](img/616467_1_En_5_Fig4_HTML.jpg)

一个 vue 应用程序窗口的截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。它包含文本："my counter component"，带有响应式变量`count`和输入值"123 A B C D E F"。

**图 5-4** 在`v-integers-only`指令中考虑`hexa`修饰符

### 第三步：形式为`v-integers-only.hexa.upper`的指令

`upper`修饰符允许输入以大写形式显示的字符。因此，十六进制字符“a”到“f”将被转换并显示为“A”到“F”。

让我们修改`MyCounter`组件以使用`upper`修饰符。

**带有`upper`修饰符的`MyCounter`组件 (文件`src/components/MyCounter.vue`)**

```
import { ref } from "vue"
const count = ref("123abcDEF");

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```



# 注意指令顺序

请注意，我们在输入字段中首先放置了 `v-model` 指令。实际上，Vue.js 会按照指令在元素中出现的顺序处理它们。首先，`v-model` 允许用关联的响应式变量的值初始化字段内容。然后，字段内容可以被后续指令使用，如果将 `v-model` 指令写在末尾，这是不可能的。

`v-integers-only` 指令已修改为考虑 `upper` 修饰符。

## 在指令中考虑 `upper` 修饰符（文件 `src/directives/integers-only.js`）

```javascript
const integersOnly = {
  mounted(el, binding) {
    if (binding.modifiers.upper) {
      // Convert the displayed field to uppercase with an initial value
      // (for this to work, the v-model directive must be written before this one in the input field)
      el.value = el.value.toUpperCase();
      // Simulate an input event to mimic a keyboard keypress
      // (necessary for the reactive variable linked to the field to be updated)
      el.dispatchEvent(new Event("input"));
    }
    el.addEventListener("keydown", (event) => {
      const numbers = ["0", "1", "2", "3", "4", "5", "6", "7", "8", "9"];
      const letters = ["a", "b", "c", "d", "e", "f", "A", "B", "C", "D", "E", "F"];
      const moves = ["Backspace", "ArrowLeft", "ArrowRight",
        "Delete", "Tab", "Home", "End"];
      let authorized;  // Allowed keys in the input field
      // Allow hexadecimal characters if the hexa modifier is present
      if (binding.modifiers.hexa) authorized = [...numbers, ...letters, ...moves];
      else authorized = [...numbers, ...moves];
      // If the key is not allowed, do not take it into account
      if (!authorized.includes(event.key)) event.preventDefault();
      // Handle the upper modifier
      if (binding.modifiers.upper) {
        // If the key is a hexadecimal letter, convert it to uppercase
        if (letters.includes(event.key)) {
          const start = el.selectionStart;
          const end = el.selectionEnd;
          const text = el.value;
          // Insert the character at the cursor position
          const newText = text.substring(0, start) + event.key + text.substring(end);
          // Update the value of the input field (in uppercase)
          el.value = newText.toUpperCase();
          // Move the cursor after the inserted character
          el.setSelectionRange(start + 1, start + 1);
          // Prevent further processing of the key (as it has already been handled above)
          event.preventDefault();
          // Simulate an input event to mimic a keyboard keypress
          // (necessary for the reactive variable linked to the field to be updated)
          el.dispatchEvent(new Event("input"));
        }
      }
    });
  },
}
export default integersOnly;
```

`upper` 修饰符使指令的编写变得复杂！实际上，我们必须自行处理按键插入字段的操作，以便将其显示为大写。

# 指令 `v-max-value`：限制输入字段的最大值

我们希望改进对先前输入字段的管理，通过使用名为 `v-max-value` 的指令来限制字段中输入的值。

我们将以下列形式之一使用此指令：

1. `v-max-value`：以这种形式使用时，最大值被视为 100。超过该值，输入字段变为红色。
2. `v-max-value="max"`：`max` 值引用程序中定义的 `max` 变量（响应式或非响应式）。如果超过此值，输入字段变为红色。
3. `v-max-value.bold="max"`：当指令中存在 `bold` 修饰符时，如果超过 `max` 值，它还会使输入字段中输入的值变为粗体。

让我们看看如何编写 `v-max-value` 指令的这些不同使用形式。

## 步骤 1：`v-max-value` 形式的指令

指令的第一种形式最简单。它假定字段的最大值是固定值 100。
使用此指令的 `MyCounter` 组件如下：

### 使用 `v-max-value` 指令（文件 `src/components/MyCounter.vue`）

```vue
import { ref } from "vue"
const count = ref("");

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```

指令的使用顺序至关重要。`v-max-value` 指令放置在 `v-model` 指令之后：实际上，`v-model` 指令初始化输入字段，然后 `v-max-value` 指令才能读取它。
`v-max-value` 指令的文件是 `src/directives/max-value.js`。

### `v-max-value` 指令（文件 `src/directives/max-value.js`）

```javascript
const maxValue = {
  mounted(el) {
    const value = el.value || 0;  // Value in the field
    if (value > 100) el.style.color = "red";
    else el.style.color = "";
  },
  updated(el) {
    const value = el.value || 0;  // Value in the field
    if (value > 100) el.style.color = "red";
    else el.style.color = "";
  },
}
export default maxValue;
```

我们正在利用 `mounted()` 和 `updated()` 生命周期方法。具体来说，在 `mounted()` 阶段，必须验证为输入字段初始化传递的值是否不超过 100。此验证还必须在字段的每次更新期间（在 `updated()` 方法中）进行。这两个方法中的过程是相同的。因此，可以将处理合并到一个名为 `treatment()` 的函数中，并在 `mounted()` 和 `updated()` 中调用。

### 指令的另一种形式（文件 `src/directives/max-value.js`）

```javascript
const treatment = (el) => {
  const value = el.value || 0;  // Value in the field
  if (value > 100) el.style.color = "red";
  else el.style.color = "";
}
const maxValue = {
  mounted(el) {
    treatment(el);
  },
  updated(el) {
    treatment(el);
  },
}
export default maxValue;
```

`v-max-value` 指令被插入到 `src/directives.js` 文件中：

### 文件 `src/directives.js`

```javascript
import focus from "./directives/focus";
import integersOnly from "./directives/integers-only";
import maxValue from "./directives/max-value";
export default {
  focus,
  integersOnly,
  maxValue,
}
```

让我们验证一下这是否有效。一旦输入值超过 100，输入字段的颜色应变为红色。

![](img/616467_1_En_5_Fig5_HTML.jpg)

一个 Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。它包含显示“My Counter Component”以及响应式变量 count 和输入的值为 101 的文本。

**图 5-5** `v-max-value` 指令

## 步骤 2：`v-max-value="max"` 形式的指令

不是将字段的限制设置为固定值（此处为 100），也可以将此值传递给指令（在“=”符号之后）。
此处指示的 `max` 值对应于程序中较早初始化的变量（响应式或非响应式）的值。
使用此形式指令的 `MyCounter` 组件变为如下：

### MyCounter 组件（文件 `src/components/MyCounter.vue`）

```vue
import { ref } from "vue"
const count = ref("201");
const max = 200;

MyCounter Component
Reactive variable count:

Max value: {{max}}

Entered value: {{count}}
```

此处字段的最大值初始化为 200。`v-max-value` 指令已修改为处理分配给它的值。

### `v-max-value` 指令（文件 `src/directives/max-value.js`）

```javascript
const treatment = (el, binding) => {
  const maxValue = binding.value || 100;  // 100 by default
  const value = el.value || 0;  // Value in the field
  if (value > maxValue) el.style.color = "red";
  else el.style.color = "";
}
const maxValue = {
  mounted(el, binding) {
    treatment(el, binding);
  },
  updated(el, binding) {
    treatment(el, binding);
  },
}
export default maxValue;
```

使用 `binding.value` 检索模板中分配给指令的值。如果未指定值，则默认值为 100，与之前一样。
一旦输入字段中的值超过 200（此处，当它达到 201 时），输入字段将变为红色：

![](img/616467_1_En_5_Fig6_HTML.jpg)



# Vue 指令使用示例

## 图 5-6：`v-max-value="max"` 指令

### 步骤 3：表单中的指令 `v-max-value.bold="max"`

此形式的指令与前一个类似，但我们集成了`bold`修饰符，当字段值超过最大允许值时，它会改变输入字段的外观（使其变为粗体）：

*   如果指令中缺少`bold`修饰符，其行为与之前的示例类似。
*   如果指令中存在`bold`修饰符，当超过最大值时，输入字段会变为粗体。同时保留指令的先前行为（如果超过值，输入字段会变红）。

让我们看看如何在`MyCounter`组件中使用这种新形式的指令：

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```vue
import { ref } from "vue"
const count = ref("201");
const max = 200;

MyCounter Component
Reactive variable count:

Max value: {{max}}

Entered value: {{count}}
```

该指令经过修改，加入了对`bold`修饰符的考量：

**`v-max-value` 指令中的粗体修饰符（文件 `src/directives/max-value.js`）**

```javascript
const treatment = (el, binding) => {
const maxValue = binding.value || 100;  // 100 by default
const value = el.value || 0;  // Value in the field
const bold = binding.modifiers.bold;
if (value > maxValue) {
el.style.color = "red";
if (bold) {
el.style.fontWeight = "bold";
el.style.fontFamily = "arial";
}
}
else {
el.style.color = "";
el.style.fontWeight = "";  // Removal of "bold"
el.style.fontFamily = "";  // Removal of "arial"
}
}
const maxValue = {
mounted(el, binding) {
treatment(el, binding);
},
updated(el, binding) {
treatment(el, binding);
},
}
export default maxValue;
```

当超过最大值时，我们将字体设置为“粗体”，并将其修改为“Arial”，以使屏幕上的变化更加明显。

![](img/616467_1_En_5_Fig7_HTML.jpg)

## 图 5-7：在指令中使用“粗体”修饰符

由于超过了 200 的最大值，输入字段已变为红色且为粗体。

---

## `v-focus` 指令：用于给予焦点

我们之前已在前面几页中创建了此指令，当时使用的是`v-focus`形式。我们将以以下形式之一使用`v-focus`指令：

1.  `v-focus`：这是指令的最简单形式，用于将焦点给予应用了指令的输入字段。我们之前已使用过此形式。
2.  `v-focus:color="color"`：此形式的指令允许为指令的`color`参数指定一个值。输入字段获得焦点，并且文本颜色变为`color`变量中指示的颜色。
3.  `v-focus:backcolor="bcolor"`：此形式的指令允许为指令的`backcolor`参数指示一个值。输入字段获得焦点，并且文本的背景颜色变为`bcolor`变量中指示的颜色。
4.  `v-focus:colors="colors"`：此形式的指令允许在`colors`变量中以`{ color, backgroundcolor }`的形式指定输入字段在获得焦点时的文本和背景颜色。

为了让我们了解指令的更多方面，我们在此处讲解指令中参数（argument）的使用。

### 步骤 1：什么是指令中的参数（Argument）？

参数位于指令名称之后，通过“:”符号分隔。例如，我们编写`v-focus:color="'blue'"`，表示当元素获得焦点时，文本颜色应为蓝色。

在这种情况下，我们说`v-focus`指令有一个名为`color`的参数，其值设置为`"blue"`。

**`"'blue'"` 与 `"blue"` 有什么区别？**

请注意，这里我们将值指定为`"'blue'"`，而不仅仅是`"blue"`。实际上，如果我们写成`"blue"`，它指的是一个名为`blue`的变量（响应式或非响应式），而我们的意图是分配字符串`"blue"`，因此使用`"'blue'"`这种写法。在双引号 `""` 内写的内容必须是一个 JavaScript 表达式，而`'blue'`正是这种情况。

**为什么要在指令中使用参数？** 人们可能会认为，我们可以简单地将指令写成`v-focus="'blue'"`。然而，这不如写成`v-focus:color="'blue'"`精确，因为可能我们还想要写成`v-focus:backgroundcolor="'yellow'"`来更改背景颜色。参数的名称（`color`、`backgroundcolor`）有助于指定指令中指示的值的类型，尤其是在可能涉及多种类型的值（颜色、背景颜色）时。

**修饰符（Modifier）和参数（Argument）有什么区别？** 修饰符指定指令中的一种行为，而参数则提供（针对该参数的）一个值。我们使用参数来指示一个值，使用修饰符来指定一个特定的行为（例如，使其变粗体、大写等）。

**参数是必需的吗？** 如果指令的值类型是唯一的（例如，始终是一个最大值、一种颜色等），则无需使用参数。在这种情况下，在指令中指示一个值就足够了，而无需指定该值对应哪个参数。指令中的参数仅用于指定该值对应什么（颜色、背景颜色）。

现在我们已经澄清了这一点，让我们利用这些信息来增强`v-focus`指令，为其添加新功能。

### 步骤 2：`v-focus` 形式的指令

这种形式的指令是我们之前编写的。我们在这里重写它，以展示它将如何根据后面使用的参数进行演变。

`MyCounter`组件使用了`v-focus`指令：

**在 MyCounter 组件中使用 `v-focus` 指令（文件 `src/components/MyCounter.vue`）**

```vue
import { ref } from "vue"
const count = ref("12345");

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```

`v-focus`指令描述如下：

**`v-focus` 指令（文件 `src/directives/focus.js`）**

```javascript
const focusDirective = {
mounted(el) {
el.focus();
},
};
export default focusDirective;
```

当显示`MyCounter`组件时，输入字段会立即获得焦点。

![](img/616467_1_En_5_Fig8_HTML.jpg)

## 图 5-8：输入字段获得焦点

### 步骤 3：`v-focus:color="color"` 形式的指令

此形式的指令允许为指令指定一个值。由于此值是一种颜色，因此使用一个额外的`color`参数来指定值的类型。稍后我们将看到，我们也可以使用`backgroundcolor`和`colors`参数来指示其他类型的值，因此使用参数来指定所用值的类型。

使用此形式指令的`MyCounter`组件如下：

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```vue
import { ref } from "vue"
const count = ref("12345");
const color = "cyan";

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```



指令在此处以 `v-focus:color="color"` 的形式指定，因为 `color` 是程序中定义的变量。若要直接在指令中指定值（不使用变量名），则应采用 `v-focus:color="'cyan'"` 的形式，如前所述。

指令文件已相应修改以适应这一新参数：

**带 `color` 参数的 `v-focus` 指令（文件 `src/directives/focus.js`）**

```javascript
const focusDirective = {
  mounted(el, binding) {
    el.focus();
    const arg = binding.arg;
    const value = binding.value;
    if (arg == "color") el.style.color = value;
  }
};
export default focusDirective;
```

输入框获得焦点，其字体颜色变为“青色”。

![](img/616467_1_En_5_Fig9_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。窗口中显示文字“my counter component”，并高亮显示响应式变量 `count` 及输入的值 `12345`。

**图 5-9** 获得焦点并显示青色的输入框

请注意，此例中即使输入框失去焦点，其新颜色也会保留。当输入框失去焦点时，需要恢复其原先的颜色。

为此，我们需要处理输入框的 `focus` 和 `blur` 事件。下面我们据此修改指令。

**在 `v-focus` 指令中处理 `focus` 和 `blur` 事件（文件 `src/directives/focus.js`）**

```javascript
const focusDirective = {
  mounted(el, binding) {
    const arg = binding.arg;
    const value = binding.value;
    // 预先放置 focus 和 blur 事件的处理逻辑
    el.addEventListener("focus", () => {
      if (arg == "color") el.style.color = value;
    });
    el.addEventListener("blur", () => {
      if (arg == "color") el.style.color = "";
    });
    // 然后让输入框获得焦点
    el.focus();
  }
};
export default focusDirective;
```

我们在进入输入框时修改其颜色（`focus` 事件），在离开输入框时恢复初始颜色（`blur` 事件）。此外，我们只在放置事件处理器之后才让输入框获得焦点；否则，在组件初始显示时这些事件处理器将不会被考虑。

让我们验证一下功能是否正常。启动程序后，输入框获得焦点，其颜色被修改：

![](img/616467_1_En_5_Fig10_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。窗口中显示文字“my counter component”，并显示响应式变量 `count` 及输入的值 `12345`。

**图 5-10** 输入框获得焦点

然后在输入框外部点击。输入框的颜色消失。

![](img/616467_1_En_5_Fig11_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。窗口中显示文字“my counter component”，并显示响应式变量 `count` 及输入的值 `12345`。

**图 5-11** 输入框失去焦点

这种使用 `focus` 和 `blur` 事件的 `v-focus` 指令形式将在后续示例中保留。

### 步骤 4：采用 `v-focus:backgroundcolor="bcolor"` 形式的指令

`v-focus` 指令的另一种形式使用 `backgroundcolor` 参数来指定指令中的背景颜色。`MyCounter` 组件和指令的修改与先前为使用 `color` 参数所做的修改类似。

在 `v-focus` 指令中使用 `backgroundcolor` 参数的 `MyCounter` 组件如下所示：

**`MyCounter` 组件（文件 `src/components/MyCounter.vue`）**

```vue
import { ref } from "vue"
const count = ref("12345");
const color = "cyan";

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```

实现 `backgroundcolor` 参数的 `v-focus` 指令如下所示：



#### 使用 `backgroundcolor` 参数的 `v-focus` 指令（文件 `src/directives/focus.js`）

```javascript
const focusDirective = {
mounted(el, binding) {
const arg = binding.arg;
const value = binding.value;
// 定位焦点和失焦事件的处理
el.addEventListener("focus", () => {
if (arg == "color") el.style.color = value;
if (arg == "backgroundcolor") el.style.backgroundColor = value;
});
el.addEventListener("blur", () => {
if (arg == "color") el.style.color = "";
if (arg == "backgroundcolor") el.style.backgroundColor = "";
});
// 然后使输入框获得焦点
el.focus();
}
};
export default focusDirective;
```

我们以与 `color` 参数类似的方式，简单添加了对 `backgroundcolor` 参数的处理。现在，`MyCounter` 组件显示如下：

![](img/616467_1_En_5_Fig12_HTML.jpg)

Vue 应用程序窗口的屏幕截图。一个工具栏包含以下工具：File、Edit、View、History、Bookmarks、Tools 和 Help。其中包含文本“My Counter Component”，并高亮显示了响应式变量 `count` 及其输入值 `12345`。

**图 5-12** 在 `v-focus` 指令中使用 `backgroundcolor` 参数

### 步骤 5：格式为 `v-focus:colors=“colors”` 的指令

`v-focus` 指令现在同时拥有 `color` 和 `backgroundcolor` 这两个参数。但是，在使用该指令时，只能指定两者之一。因此，我们创建了新的 `colors` 参数，它允许以对象 `{ color, backgroundcolor }` 的形式同时指定这两个参数的值。`MyCounter` 组件变为如下形式：

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```vue
import { ref } from "vue"
const count = ref("12345");
const colors = { color:"cyan", backgroundcolor:"black" };

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```

`v-focus` 指令被修改为除了原有的两个参数外，还使用这个新参数：

**`v-focus` 指令（文件 `src/directives/focus.js`）**

```javascript
const focusDirective = {
mounted(el, binding) {
const arg = binding.arg;
const value = binding.value;
// 定位焦点和失焦事件的处理
el.addEventListener("focus", () => {
if (arg == "color") el.style.color = value;
if (arg == "backgroundcolor") el.style.backgroundColor = value;
if (arg == "colors") {
el.style.color = value.color;
el.style.backgroundColor = value.backgroundcolor;
}
});
el.addEventListener("blur", () => {
if (arg == "color") el.style.color = "";
if (arg == "backgroundcolor") el.style.backgroundColor = "";
if (arg == "colors") {
el.style.color = "";
el.style.backgroundColor = "";
}
});
// 然后使输入框获得焦点
el.focus();
}
};
export default focusDirective;
```

现在，`MyCounter` 组件为输入框采用了新的文本颜色和背景颜色：

![](img/616467_1_En_5_Fig13_HTML.jpg)

Vue 应用程序窗口的屏幕截图。一个工具栏包含以下工具：File、Edit、View、History、Bookmarks、Tools 和 Help。其中包含文本“My Counter Component”，并深色高亮显示了响应式变量 `count` 及其输入值 `12345`。

**图 5-13** 在 `v-focus` 指令中使用 `colors` 参数

### 用于在输入框内添加清除按钮的 `v-clearable` 指令

现在，让我们演示一个新的指令，该指令会在输入框后添加一个“清除”按钮，允许用户清除输入框的内容。`v-clearable` 指令直接将按钮插入到输入框后方。使用该指令的 `MyCounter` 组件如下所示：

**使用 `v-clearable` 指令的 MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```vue
import { ref } from "vue"
const count = ref("Text to be cleared");

MyCounter Component
Reactive variable count:

Entered value: {{count}}
```

我们在模板中显示一个带有 `v-clearable` 指令的输入框。当编写了 `v-clearable` 指令后，组件将显示如下：



# 指令实现

## v-clearable 指令用于清除输入字段

![](img/616467_1_En_5_Fig14_HTML.jpg)

*图 5-14 带清除按钮的输入字段*

单击`Clear`按钮将清除输入字段的内容：

![](img/616467_1_En_5_Fig15_HTML.jpg)

*图 5-15 输入字段已被清除*

`v-clearable`指令写在文件`src/directives/clearable.js`中：

**v-clearable 指令（文件 `src/directives/clearable.js`）**

```javascript
const clearable = {
mounted(el) {
const clearButton = document.createElement("button");
clearButton.innerHTML = "Clear";
clearButton.style = "position:relative; left:10px;";
// Handle the click on the button (clear the content of the input field).
clearButton.addEventListener("click", () => {
// Clear the content of the input field.
el.value = "";
// Simulate an input event to mimic a keyboard key press
// (mandatory to ensure that the reactive variable linked to the input field is updated)
el.dispatchEvent(new Event("input"));
// Give focus to the input field
el.focus();
});
// Insert the button after the input field
el.parentNode.insertBefore(clearButton, el.nextSibling);
}
};
export default clearable;
```

`v-clearable`指令随后被插入到文件`src/directives.js`中：

**文件 `src/directives.js`**

```javascript
import focus from "./directives/focus";
import integersOnly from "./directives/integers-only";
import maxValue from "./directives/max-value";
import clearable from "./directives/clearable";
export default {
focus,
integersOnly,
maxValue,
clearable,
}
```

`v-clearable`指令现在已准备好被使用。

## v-timer 指令用于显示实时时钟

`v-timer`指令将应用它的元素内容替换为当前时间，格式为`HH:MM:SS`。它有几种派生形式：

1.  `v-timer`：这是指令的最简形式。它实时显示当前时间，格式为`HH:MM:SS`。

2.  `v-timer.ms`：指令的`ms`修饰符允许在秒后显示十分之一秒。

3.  `v-timer.chrono`：`chrono`修饰符从`00:00:00`开始启动一个格式为`HH:MM:SS`的秒表。如果`ms`修饰符存在，则每秒或每十分之一秒递增。

让我们看看如何实现`v-timer`指令的这些不同形式。

### 第 1 步：`v-timer` 形式的指令

使用此指令的`MyCounter`组件可以编写如下：

**`v-timer` 指令的使用（文件 `src/components/MyCounter.vue`）**

```vue
<template>
  <span v-timer></span>
</template>
```

`<span v-timer>`元素的内容将被替换为当前时间，格式为`HH:MM:SS`。`v-timer`指令在文件`src/directives/timer.js`中创建：

**v-timer 指令（文件 `src/directives/timer.js`）**

```javascript
const timer = {
mounted(el) {
// Initialization of the displayed time
// (allows it to be displayed immediately without waiting for a second)
let time = getCurrentTime();
el.innerHTML = time;
setInterval(()=>{
// Then incrementing the time every second
let time = getCurrentTime();
el.innerHTML = time;
}, 1000);  // Every 1000 milliseconds (1 second).
},
}
function getCurrentTime() {
// Return the current time in the format HH:MM:SS
const now = new Date();
const hours = now.getHours().toString().padStart(2, '0');
const minutes = now.getMinutes().toString().padStart(2, '0');
const seconds = now.getSeconds().toString().padStart(2, '0');
return `${hours}:${minutes}:${seconds}`;
}
export default timer;
```

`getCurrentTime()`方法返回格式为`HH:MM:SS`的当前时间。然后使用`v-timer`指令在`el`元素中显示此时间。`setInterval(callback)`方法每隔一秒（1000 毫秒）调用处理函数，刷新显示的时间。

指令必须包含在`src/directives.js`文件中才能运行：

**指令的插入（文件 `src/directives.js`）**

```javascript
import focus from "./directives/focus";
import integersOnly from "./directives/integers-only";
import maxValue from "./directives/max-value";
import clearable from "./directives/clearable";
import timer from "./directives/timer";
export default {
focus,
integersOnly,
maxValue,
clearable,
timer,
}
```

让我们验证时间是否每秒递增：

![](img/616467_1_En_5_Fig16_HTML.jpg)

*图 5-16 使用`v-timer`指令显示时间*

### 第 2 步：`v-timer.ms` 形式的指令

指令的另一种形式允许更高的精度，同时显示十分之一秒。为此，在`v-timer`指令之后使用`ms`修饰符。`v-timer`指令被修改：

**在 `v-timer` 指令中使用 `ms` 修饰符（文件 `src/directives/timer.js`）**

```javascript
const timer = {
mounted(el, binding) {
const ms = binding.modifiers.ms;
let time = getCurrentTime(ms);
el.innerHTML = time;
setInterval(()=>{
let time = getCurrentTime(ms);
el.innerHTML = time;
}, 100);
},
}
function getCurrentTime(ms = false) {
const now = new Date();
const hours = now.getHours().toString().padStart(2, '0');
const minutes = now.getMinutes().toString().padStart(2, '0');
const seconds = now.getSeconds().toString().padStart(2, '0');
let formattedTime = `${hours}:${minutes}:${seconds}`;
if (ms) {
const milliseconds = now.getMilliseconds().toString().slice(0, 1); // Obtaining tenths of a second
formattedTime += `.${milliseconds}`;
}
return formattedTime;
}
export default timer;
```

`getCurrentTime()`函数被修改，以考虑可选的`ms`参数，指示通过在末尾添加十分之一秒来格式化时间。`ms`修饰符通过`binding.modifiers.ms`在`v-timer`指令中被考虑，如果存在`ms`修饰符，则为`true`，否则为`false`。

让我们在`MyCounter`组件中使用`v-timer`指令的两种形式：

**MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```vue
<template>
  <div>
    <span v-timer></span>
    <span v-timer.ms></span>
  </div>
</template>
```

显示结果如下：

![](img/616467_1_En_5_Fig17_HTML.jpg)

*图 5-17 使用`v-timer`指令的两种形式*

第一个计时器每秒显示时间，而第二个计时器每十分之一秒显示时间。

### 第 3 步：`v-timer.chrono` 形式的指令

`v-timer`指令中的`chrono`修饰符允许立即启动秒表。`MyCounter`组件文件被修改以显示它：

**显示秒表（文件 `src/components/MyCounter.vue`）**

```vue
<template>
  <div>
    <span v-timer.chrono></span>
    <span v-timer.chrono.ms></span>
  </div>
</template>
```

`ms`修饰符可以与`chrono`修饰符一起使用，以增加流逝时间的精度。`chrono`修饰符的处理被插入到`v-timer`指令文件中：

**在 `v-timer` 指令中使用 `chrono` 修饰符（文件 `src/directives/timer.js`）**

```javascript
const timer = {
mounted(el, binding) {
const ms = binding.modifiers.ms;
const chrono = binding.modifiers.chrono;
let time;
if (chrono) {
// Start the chrono at 00:00:00
time = "00:00:00";
startTime = new Date();
}
else {
time = getCurrentTime(ms);
}
el.innerHTML = time;
setInterval(()=>{
if (chrono) {
const now = new Date();
const diff = now - startTime;
time = formatChrono(diff, ms);
}
else {
time = getCurrentTime(ms);
}
el.innerHTML = time;
}, 100);
},
}
function formatChrono(diff, ms) {
let totalSeconds = Math.floor(diff / 1000);
let hours = Math.floor(totalSeconds / 3600);
let minutes = Math.floor((totalSeconds % 3600) / 60);
let seconds = totalSeconds % 60;
let formattedTime = `${hours.toString().padStart(2, '0')}:${minutes.toString().padStart(2, '0')}:${seconds.toString().padStart(2, '0')}`;
if (ms) {
formattedTime += `.${Math.floor((diff % 1000) / 100)}`;
}
return formattedTime;
}
export default timer;
```


```javascript
const timer = {
  mounted(el, binding) {
    const ms = binding.modifiers.ms;
    const chrono = binding.modifiers.chrono;
    // 时钟或秒表的初始化。
    if (!chrono) {
      let time = getCurrentTime(ms);
      el.innerHTML = time;
    } else {
      if (!ms) el.innerHTML = "00:00:00";
      else el.innerHTML = "00:00:00.0";
    }
    setInterval(() => {
      if (!chrono) {
        let time = getCurrentTime(ms);
        el.innerHTML = time;
      } else {
        const chronoTime = getChronoTime(ms);
        el.innerHTML = chronoTime;
      }
    }, 100);
  },
};
function getCurrentTime(ms = false) {
  const now = new Date();
  const hours = now.getHours().toString().padStart(2, "0");
  const minutes = now.getMinutes().toString().padStart(2, "0");
  const seconds = now.getSeconds().toString().padStart(2, "0");
  let formattedTime = `${hours}:${minutes}:${seconds}`;
  if (ms) {
    const milliseconds = now.getMilliseconds().toString().slice(0, 1); // 获取十分之一秒
    formattedTime += `.${milliseconds}`;
  }
  return formattedTime;
}
let startChronoTime = new Date(); // 秒表的起始时间
function getChronoTime(ms = false) {
  const now = new Date();
  const elapsedMilliseconds = now.getTime() - startChronoTime.getTime();
  const hours = Math.floor(elapsedMilliseconds / (3600 * 1000));
  const remainingMilliseconds1 = elapsedMilliseconds % (3600 * 1000);
  const minutes = Math.floor(remainingMilliseconds1 / (60 * 1000));
  const remainingMilliseconds2 = remainingMilliseconds1 % (60 * 1000);
  const seconds = Math.floor(remainingMilliseconds2 / 1000);
  let formattedTime = `${hours.toString().padStart(2, "0")}:${minutes.toString().padStart(2, "0")}:${seconds.toString().padStart(2, "0")}`;
  if (ms) {
    const milliseconds = Math.floor(remainingMilliseconds2 % 1000);
    const tenthsOfSecond = Math.floor((milliseconds % 1000) / 100);
    formattedTime += `.${tenthsOfSecond.toString()}`;
  }
  return formattedTime;
}
export default timer;
```

与 `getCurrentTime()` 函数遵循相同原理，我们创建了 `getChronoTime()` 函数，用于以 `HH:MM:SS` 格式检索已用时间。经过一定时间后，显示效果如下图所示：

![](img/616467_1_En_5_Fig18_HTML.jpg)

一张 Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、视图、历史、书签、工具和帮助。其中显示“my counter component”文本，并同时以两种格式显示`v-timer`指令和已用时间。

**图 5-18** `v-timer` 指令的显示效果

# 结论

我们已经解释了如何在 Vue.js 中创建新指令，以简化 Vue.js 组件的代码。借助参数和修饰符，Vue.js 指令提供了强大的功能，使其在组件中的使用简单且直观。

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


```markdown

