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

