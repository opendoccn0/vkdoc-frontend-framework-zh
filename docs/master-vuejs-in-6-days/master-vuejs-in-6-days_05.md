# 将 Vue.js 方法导入我们的程序

使用 `ref()` 方法需要编写语句 `import { ref } from "vue"`，其中的花括号内包含了在 JavaScript 代码中使用的方法列表。

或者，也可以全局导入所有 Vue.js 方法，而无需在列表中一一列举。这可以通过使用语句 `import * as vue from "vue"` 来实现。`"as"` 关键字后面使用的变量名是任意的，但必须在后续的 JavaScript 代码中使用。让我们按照这个原则重写之前的程序：

**使用 `import * as vue from "vue"`（文件 `src/components/MyCounter.vue`）**

```
import * as vue from "vue";
// 创建一个初始值为 0 的响应式变量 count
const count = vue.ref(0);

MyCounter 组件
响应式变量 count: {{ count }}

count+1
```

我们注意到，`ref(0)` 语句需要以变量 `"vue"` 为前缀，因此写为 `vue.ref(0)`。在这个例子中，我们选择了使用变量名 `"vue"`，但也可以是任何变量名。

## 在 Vue.js 组件中定义方法

我们已经了解了如何使用 `ref(value)` 方法在组件中创建响应式变量。同样地，也可以在组件中创建方法，这些方法可以在组件的 `<template>` 部分使用。

之前，我们将点击按钮后要执行的处理逻辑直接写在 `@click` 属性的值中。现在，我们可以不用指定 `count++` 指令，而是用一个方法调用来替换它，例如 `increment()`。因此，我们将编写 `@click="increment()"` 而不是 `@click="count++"`。

让我们探索如何使用组合式 API 语法来定义和使用方法。

**`increment()` 方法的定义（文件 `src/components/MyCounter.vue`）**

```
import { ref } from "vue";
// 创建一个初始值为 0 的响应式变量 count
const count = ref(0);
function increment() {
  count.value++;  // 通过 count.value 访问 count 的值
}

MyCounter 组件
响应式变量 count: {{ count }}

count+1
```

函数定义在组件的 `<script setup>` 部分。在此部分定义的函数随后可以在组件的 `<template>` 部分中访问。

通过 `count = ref(0)` 定义的响应式变量 `count`，其访问是通过响应式变量 `count` 的 `value` 属性完成的，即 `count.value`。

请注意，变量 `count` 可以使用 `const` 关键字定义，因为它保持不变（其值，即内存中对象的引用，不会改变）。被修改的是该对象的 `value` 属性。

让我们验证一切是否以相同方式工作：

![Vue 应用窗口的屏幕截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中显示文本“MyCounter 组件”和“响应式变量 count: 7”，以及一个高亮的“count + 1”按钮。](img/616467_1_En_1_Fig24_HTML.jpg)

**图 1-24** – 在组件中使用方法

请注意，`increment()` 函数也可以使用 ES6 语法定义。相比于：

**`increment()` 函数的传统定义**

```
function increment() {
  count.value++;  // 通过 count.value 访问 count 的值
}
```

也可以编写如下：

**使用 ES6 语法定义的 `increment()` 函数**

```
const increment = () => {
  count.value++;
};
```

现在我们已经知道如何在组件中定义方法，接下来让我们探讨如何定义和使用依赖于已创建变量的新响应式变量。这些新的响应式变量被称为计算属性。

## 在 Vue.js 组件中定义计算属性

计算属性允许基于已定义的响应式变量创建新的响应式变量。由于计算属性也是响应式的，因此如果它们所依赖的任何响应式变量被修改，它们将会被更新。

计算属性的优势在于，仅当其关联的响应式变量之一被修改时，才会计算结果。与调用传统方法（因为方法在每次使用时都会执行其处理逻辑）相比，这节省了处理时间。

为了说明这一点，让我们创建一个名为 `doubleCount` 的新响应式变量，用于计算响应式变量 `count` 的两倍值。变量 `doubleCount` 是一个计算属性，因为它依赖于一个或多个响应式变量。每当它所依赖的任何响应式变量被更新时，其值将自动更新。

要使用组合式 API 定义和使用计算属性，我们使用 Vue.js 中定义的 `computed(callback)` 方法。`callback()` 函数应返回计算属性的值。`computed()` 方法的返回值与计算属性的名称相关联，形式为 `const doubleCount = computed(callback)`，以创建计算属性 `doubleCount`。

**计算属性 `doubleCount` 的创建（文件 `src/components/MyCounter.vue`）**

```
import { ref, computed } from "vue";
// 使用 ref() 创建响应式变量
const count = ref(0);
// 使用 computed() 创建计算变量
const doubleCount = computed(function() {
  return count.value * 2;
});
const increment = () => {
  count.value++;
};

MyCounter 组件
响应式变量 count: {{ count }}

计算变量 doubleCount : {{ doubleCount }}

count+1
```

多次点击“count+1”按钮后：

![Vue 应用窗口的屏幕截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中显示文本“MyCounter 组件”和“响应式变量 count: 7”以及“计算变量 doubleCount: 14”。](img/616467_1_En_1_Fig25_HTML.jpg)

**图 1-25** – 计算属性 `doubleCount` 的创建

我们已经了解了如何使用按钮点击来递增响应式变量 `count`。但是，假设我们想让变量在组件显示后，每隔一秒自动递增。我们将需要使用一个新的概念，即使用 Vue.js 组件的生命周期方法。



