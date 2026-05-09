# Vue.js 组件中的生命周期

当一个 Vue.js 组件在内存中创建时，它会遵循一个内部生命周期，对应其演化的不同阶段：

1.  它在内存中被创建，然后附加到当前 HTML 页面的 DOM 树中。
2.  接下来，如有必要（先在虚拟 DOM 中，然后在真实 DOM 中），它可能会被更新。
3.  最后，如有必要（从虚拟 DOM 和真实 DOM 中），它可能会被移除。

上述每个步骤都与 Vue.js 组件中的一个内部方法相关联。这些内部方法被称为生命周期方法，并且可以在每个 Vue.js 组件中使用。然后，你可以在每个方法中编写特定的处理逻辑。

以下是可以在 Vue.js 组件中使用的不同生命周期方法。它们都使用一个 `callback` 参数，这是一个函数，描述了在生命周期方法被触发时要执行的处理。这些方法由 Vue.js 按照这里列出的顺序执行：

1.  `setup`：setup 不与某个方法关联，而是对应写在 `<script setup>` 部分中的代码。它仅在组件在内存中创建时执行一次。
2.  `onMounted(callback)`：此方法仅在组件已插入到 HTML 页面后执行一次。此时，与该组件关联的 HTML 元素已经在 DOM 中。
3.  `onUpdated(callback)`：此方法在组件被更新后（在内存中和 DOM 中）执行。每次更新都会执行它。
4.  `onUnmounted(callback)`：此方法仅在组件从内存中移除时执行一次。

上述方法允许在组件插入、更新或销毁之后进行处理。还存在其他方法用于在执行这些操作之前进行处理。它们是以下方法：

1.  `onBeforeMount(callback)`：此方法仅在组件插入到 HTML 页面之前执行一次。
2.  `onBeforeUpdate(callback)`：此方法在组件更新之前执行，每次更新都会执行。
3.  `onBeforeUnmount(callback)`：此方法仅在组件被移除之前执行一次。

让我们在 `MyCounter` 组件中编写这些方法，并用它们在控制台中显示追踪信息。

**使用生命周期方法（文件 `src/components/MyCounter.vue`）**

```
import { ref, computed, onBeforeMount, onMounted, onBeforeUpdate, onUpdated, onBeforeUnmount, onUnmounted } from "vue";
console.log("setup: 组件已创建在内存中。");
// 使用 ref() 创建一个响应式变量
const count = ref(0);
// 使用 computed() 创建一个计算属性变量
const doubleCount = computed(function() {
return count.value * 2;
});
const increment = () => {
count.value++;
};
// 生命周期方法
onBeforeMount(() => {
console.log("onBeforeMount: 组件即将被挂载到 DOM 中。");
});
onMounted(() => {
console.log("onMounted: 组件已被挂载到 DOM 中。");
});
onBeforeUpdate(() => {
console.log("onBeforeUpdate: 组件即将被更新。");
});
onUpdated(() => {
console.log("onUpdated: 组件已被更新。");
});
onBeforeUnmount(() => {
console.log("onBeforeUnmount: 组件即将被卸载。");
});
onUnmounted(() => {
console.log("onUnmounted: 组件已被卸载。");
});

MyCounter 组件
响应式变量 count: {{ count }}

计算属性变量 doubleCount : {{ doubleCount }}

count+1
```

让我们运行前面的程序，并观察控制台中显示的追踪信息：

![](img/616467_1_En_1_Fig26_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含文本“my counter component”，以及响应式变量 count 0 和计算属性变量 double count 0。

图 1-26

生命周期方法

我们可以看到，组件首先在内存中创建，然后挂载到 DOM 中。

让我们点击“count+1”按钮。这将通过递增响应式变量 `count` 来更新组件：

![](img/616467_1_En_1_Fig27_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含文本“my counter component”，以及响应式变量 count 1 和计算属性变量 double count 2。

图 1-27

组件已更新

`onBeforeUpdate()` 和 `onUpdated()` 方法在响应式变量更新期间被执行。

如果我们再次点击“count+1”按钮，这些方法会再次执行：

![](img/616467_1_En_1_Fig28_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含文本“my counter component”，以及响应式变量 count 2 和计算属性变量 double count 4。

图 1-28

组件的新更新

## 在 Vue.js 组件中使用生命周期方法的示例

我们已经了解了生命周期方法何时被触发。

让我们看看如何使用这些生命周期方法，以便 `MyCounter` 组件能显示一个每秒递增的计数器（而不是像之前那样使用按钮点击）。为了实现这一点，我们需要使用 JavaScript 的 `setInterval()` 方法来设置一个定时器。定时器将在指示组件创建的方法之一中启动（例如 `onMounted()` 方法），并在指示组件移除的方法之一中停止（例如 `onUnmounted()` 方法）。

我们在 `MyCounter` 组件中定义两个新方法，即 `start()` 和 `stop()` 方法：

1.  `start()` 方法启动定时器，将在 `onMounted()` 方法中被调用。
2.  `stop()` 方法停止定时器，将在 `onUnmounted()` 方法中被调用。

**自动启动计数器（文件 `src/components/MyCounter.vue`）**

```
import { ref, computed, onMounted, onUnmounted } from "vue";
let timer;
const count = ref(0);
const doubleCount = computed(() => count.value * 2);
const increment = () => {
count.value++;
};
const start = () => {
timer = setInterval(function() {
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

MyCounter 组件
响应式变量 count: {{ count }}

计算属性变量 doubleCount : {{ doubleCount }}
```

由于计数器是自动启动的，“count+1”按钮已从组件中删除。`start()` 方法在 `onMounted()` 方法中被调用，但也可以直接从 `<script setup>` 部分调用。让我们验证一下，现在无需点击按钮，计数器就能自动启动：

![](img/616467_1_En_1_Fig29_HTML.jpg)

Vue 应用窗口截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。窗口中包含文本“my counter component”，以及响应式变量 count 17 和计算属性变量 double count 34。

图 1-29

计数器自动启动

现在，当组件显示时，计数器会自动启动。



## 用 `customRef()` 方法自行管理响应性

在我们之前讲解的所有内容中，每当响应式变量更新时，它的新值都会自动反映到显示它的组件中。这一操作归功于 Vue.js 内部响应性机制的运作，它为我们自动完成了这一切。在大多数情况下，这正是我们所期望的行为。

然而，我们也可以创建自己的响应性机制。这使我们能够在响应式变量被显示之前或修改之前执行某些处理。

以下是使用这种机制的一些示例：

- **日期格式化**：在显示日期之前，我们根据使用该日期所在国家的格式对其进行格式化。日期在内部以 `YYYYMMDD` 格式存储，但显示时可能会采用 `DD/MM/YYYY` 格式以提升显示体验，或者遵循 `MM-DD-YYYY` 格式。
- **电子邮件验证**：一旦输入了电子邮件，我们先检查其格式是否正确，然后再进行存储。
- **字段输入时的处理**：我们不会对输入的每个字符都进行处理，而是等待输入达到最少字符数后再执行处理。这样可以避免向服务器发出过于频繁的请求。
- **检查密码格式**：有时需要检查所选密码是否具备某些特征，例如至少十个字符、至少一个数字、至少一个大写字母、至少一个小写字母等。

这一操作得以实现，要归功于 `customRef()` 方法，它允许创建具有特定行为的响应式变量。下面我们来研究 `customRef()` 方法如何工作，以定义新的响应式变量。

### 第一步：`customRef()` 的操作与使用

使用 `customRef()` 定义的响应式变量，其工作方式与使用 `ref()` 定义的变量相同。因此，变量的 `value` 属性允许对其进行读写访问。

然而，我们需要自行定义当读取变量时应返回什么内容，以及在变量值被初始化或修改时最终应包含什么内容。这就是使用 `customRef()` 而非 `ref()` 定义这种响应式变量的优势所在，因为我们可以修改变量的**读取结果**和/或**写入结果**，并且这种修改是集中式的（在 `customRef()` 方法内部完成）。

与 `ref()` 方法的区别在于，读取使用 `ref()` 定义的变量会返回变量内容的精确值，而写入操作则会将 `value` 属性中指定的值精确地写入变量。

使用 `customRef()` 创建变量时需要思考以下问题：

- 读取变量时，我们希望得到什么？
- 当变量被修改时，我们希望变量内容中得到什么？

如果这两个问题的答案都是保留当前值，那么直接使用 `ref()` 方法来创建响应式变量即可。在这种情况下，`customRef()` 方法不会带来任何额外的好处。

`customRef(callback)` 方法使用 `callback(track, trigger)` 函数，该函数返回一个具有 `{ get, set }` 属性的对象，这两个属性分别是定义变量读取（通过 `get()` 函数）和变量修改（通过 `set()` 函数）的函数。

- `get()` 函数必须返回访问变量时（读取时）想要读取的值。
- `set(newValue)` 函数必须设置变量的新值（写入时）。`newValue` 参数是想要写入的值，但它可以在 `set()` 方法中被修改。

回调函数的 `track()` 和 `trigger()` 参数是需要在触发读取（通过 `track()`）或更新（通过 `trigger()`）时调用的函数。

为了理解这些解释，最简单的方法是编写一个完成此工作的最小化程序。程序中写入的跟踪信息将有助于理解其工作方式。

我们创建一个由 `customRef()` 定义的 `count` 变量，每次点击 "count+1" 按钮，该变量就递增 `1`。

**递增由 `customRef()` 定义的计数变量（文件 `src/components/MyCounter.vue`）**

```
import { customRef } from 'vue';
// 创建一个自定义引用（customRef）
const count = customRef((track, trigger) => {
let value = 0;  // value 将是正在被追踪的变量，此处初始化为 0。
return {
get() {
// 当读取值时，追踪该依赖。
track();
console.log("get value =", value);
return value;
},
set(newValue) {
// 更新值并触发响应性。
value = newValue;
trigger();
console.log("set value =", value);
}
};
});
function increment() {
console.log("before increment value");
count.value += 1;  // 将变量的值增加 1。
console.log("after increment value");
}
```

`count` 变量是在调用 `customRef(callback)` 方法时创建的。创建 `count` 变量后，可以通过编写诸如 `count.value += 1` 这样的指令来使用它，此处将值递增 `1`。其使用原理与通过 `ref()` 创建的变量相同。

`customRef(callback)` 中使用的回调函数形式为 `callback(track, trigger)`，其中 `track()` 将在 `get()` 方法中使用，`trigger()` 将在 `set()` 方法中使用。

回调函数首先创建一个变量（此处为 `value`），该变量将是内部操作的变量，并对应于 `count` 变量的值。该变量在此处初始化为 `0`。

然后，回调函数返回一个定义了 `get()` 和 `set()` 方法的对象 `{ get, set }`：

- `get()` 方法调用 `track()` 方法，表明我们想要追踪下一个提到的变量，并且 `get()` 返回其值。
- 在此，我们想要返回读取 `count` 变量时将使用的变量的精确值，但我们也可以返回其他值。
- `set(newValue)` 方法调用 `trigger()` 方法，以表明我们将要修改变量的值，并且这个新值必须被纳入考虑。在此，我们将 `newValue` 赋值给 `value`，但我们也可以赋值其他值。

这里实现的功能与使用 `ref()` 方法的功能相对应。但是，通过在方法中执行的跟踪操作，可以观察到 `customRef()` 方法提供的内部运行机制。

让我们执行之前的程序，在控制台（按 F12 键）中显示跟踪信息：

![图 1-30](img/616467_1_En_1_Fig30_HTML.jpg)  
*图 1-30 – 使用由 `customRef()` 定义的变量*

我们可以看到，在程序启动时，会调用 `get()` 方法来获取变量的值并将其显示在组件中。

接下来，让我们点击 "count+1" 按钮。

![图 1-31](img/616467_1_En_1_Fig31_HTML.jpg)  
*图 1-31 – 递增由 `customRef()` 定义的变量*

点击 "count+1" 按钮时，会执行点击处理函数 `increment()`。我们从跟踪信息中可以看到，为了执行 `count.value += 1;` 指令，首先读取了值（通过 `get()`），然后更新了值（通过 `set()`）。之后，还会执行一次最终的读取（通过 `get()`），这对应于在组件中显示新值。

现在我们已经了解了 `customRef()` 的内部运行机制，接下来就使用它来产生一些更有趣的结果吧。



#### 第 2 步：限制变量的增量

在变量更新（`set()`方法）过程中，可以决定最终赋给变量的值。例如，我们可以创建一个计数器，使其在数值达到 10 时停止，无法继续增加。

在这个例子中，我们使用一个“count + 1”按钮来增加计数器，以及一个“count - 1”按钮来减少计数器。一旦达到最大值，我们只能减少计数器，之后可以再次增加。

**使用最大值（文件 `src/components/MyCounter.vue`）**

```
import { customRef } from 'vue';
// 不能超过的最大值
const maximum = 10;
// 创建自定义引用 (customRef)
const count = customRef((track, trigger) => {
  let value = 0;  // value 将是正在被追踪的变量，此处初始化为 0。
  return {
    get() {
      // 在读取值时追踪依赖。
      track();
      return value;
    },
    set(newValue) {
      // 更新值并触发响应性。
      if (newValue <= maximum) value = newValue;
      trigger();
    }
  };
});
function increment() {
  count.value += 1;  // 增加计数器的值。
}
function decrement() {
  count.value -= 1;  // 减少计数器的值。
}
```

```
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count: {{ count }}</p>
    <p>最大值: {{ maximum }}</p>
    <button @click="increment">count + 1</button>
    &nbsp;
    <button @click="decrement">count - 1</button>
  </div>
</template>
```

我们使用一个名为`maximum`的变量，其值为 10. 由于这个变量不会被修改，因此无需使其成为响应式变量。`count`变量由`customRef()`管理。只有当新值小于最大值时，`customRef()`管理的变量值才会被修改。当达到最大值（此处为 10）时，计数器被锁定：

![](img/616467_1_En_1_Fig32_HTML.jpg)

Vue 应用窗口的截图。工具栏包含以下工具：文件、编辑、查看、历史、书签、工具和帮助。其中包含文字“响应式变量 count 10”和“最大值 10”。

**图 1-32** 将计数器锁定在最大值

我们已经阻止了增加`count`变量值的可能性。让我们通过创建一个名为“composable”的函数来深入探讨程序结构，该函数可以轻松创建具有限制其值至最大值的特性的响应式变量。

#### 第 3 步：创建可组合函数 `useMaximum()` 以限制数值

我们不通过在组件代码中定义来创建`count`变量，而是创建一个生成所需变量的函数。这允许我们在程序的不同部分（如有必要）重用该函数。

这种方法将在第 6 章中探讨，对应的就是创建可组合函数（composables）。可组合函数是可以在程序的其他部分甚至在其他项目中使用的工具函数。

在这里，我们将创建`useMaximum()`可组合函数，它将响应式变量的值限制为指定的`max`值。

**创建并使用 `useMaximum(max)` 可组合函数（文件 `src/components/MyCounter.vue`）**

```
import { customRef } from 'vue';
// 不能超过的最大值
const maximum = 10;
const useMaximum = (max) => {
  // 创建自定义引用 (customRef)
  return customRef((track, trigger) => {
    let value = 0;  // value 将是正在被追踪的变量，此处初始化为 0。
    return {
      get() {
        // 在读取值时追踪依赖。
        track();
        return value;
      },
      set(newValue) {
        // 更新值并触发响应性。
        if (newValue <= max) value = newValue;
        trigger();
      }
    };
  });
}
const count = useMaximum(maximum);
function increment() {
  count.value += 1;  // 增加变量的值。
}
function decrement() {
  count.value -= 1;  // 减少变量的值。
}
```

```
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count: {{ count }}</p>
    <p>最大值: {{ maximum }}</p>
    <button @click="increment">count + 1</button>
    &nbsp;
    <button @click="decrement">count - 1</button>
  </div>
</template>
```

`count`变量现在是在调用`useMaximum()`方法时创建的。这种方法允许我们轻松创建多个此类变量。

通常，可组合函数会被放在一个单独的文件中。因此，我们创建`useMaximum.js`文件，它对应于`useMaximum()`可组合函数的源代码。该文件放置于`src/composables`目录下，如果该目录不存在，则需要创建。

**可组合函数 `useMaximum()`（文件 `src/composables/useMaximum.js`）**

```
import { customRef } from "vue";
const useMaximum = (max) => {
  // 创建自定义引用 (customRef)
  return customRef((track, trigger) => {
    let value = 0;  // value 将是正在被追踪的变量，此处初始化为 0。
    return {
      get() {
        // 在读取值时追踪依赖。
        track();
        return value;
      },
      set(newValue) {
        // 更新值并触发响应性。
        if (newValue <= max) value = newValue;
        trigger();
      }
    };
  });
}
export default useMaximum;
```

随后，`MyCounter`组件的代码可以简化。只需将可组合函数`useMaximum()`文件导入到组件中即可：

**使用 `useMaximum()` 可组合函数的 MyCounter 组件（文件 `src/components/MyCounter.vue`）**

```
import useMaximum from "../composables/useMaximum.js"
// 不能超过的最大值
const maximum = 10;
const count = useMaximum(maximum);
function increment() {
  count.value += 1;  // 增加变量的值。
}
function decrement() {
  count.value -= 1;  // 减少变量的值。
}
```

```
<template>
  <div>
    <h1>MyCounter 组件</h1>
    <p>响应式变量 count: {{ count }}</p>
    <p>最大值: {{ maximum }}</p>
    <button @click="increment">count + 1</button>
    &nbsp;
    <button @click="decrement">count - 1</button>
  </div>
</template>
```

组件的代码得到了简化。其功能保持不变。



### 第四步：创建可组合函数 `useFormatDate()` 来格式化日期

使用 `customRef()` 的最后一个示例是创建一个可组合函数，用于根据所需格式显示日期：

-   `MM-DD-YYYY`（内部格式 `en-US`）
-   `DD-MM-YYYY`（内部格式 `en-GB`）
-   `MM/DD/YYYY`（内部格式 `en-US`）
-   `DD/MM/YYYY`（内部格式 `en-GB`）

`useFormatDate()` 可组合函数返回一个具有所需格式的响应式变量。

**可组合函数 `useFormatDate(date, format)`（文件 `src/components/MyCounter.vue`）**

```
import { customRef } from "vue";
const formatDate = (date, format) => {
const options = { year: 'numeric', month: '2-digit', day: '2-digit' };
if (format == "MM-DD-YYYY")
return date.toLocaleDateString('en-US', options).replace(/\//g, '-');
else if (format == "DD-MM-YYYY")
return date.toLocaleDateString('en-GB', options).replace(/\//g, '-');
else if (format == "MM/DD/YYYY")
return date.toLocaleDateString('en-US', options);
else if (format == "DD/MM/YYYY")
return date.toLocaleDateString('en-GB', options);
}
const useFormatDate = (date, format) => {
return customRef((track, trigger) => {
let value = date;  // value 将是被追踪的变量
return {
get() {
// 在读取值时追踪依赖关系
track();
return formatDate(value, format);
},
set(newValue) {
// 更新值并触发响应性
value = newValue;
trigger();
}
};
});
};
const date= new Date();  // 当前日期
const dateMMDDYYYY = useFormatDate(date, "MM-DD-YYYY");
const dateDDMMYYYY = useFormatDate(date, "DD-MM-YYYY");
const dateMMDDYYYY_slash = useFormatDate(date, "MM/DD/YYYY");
const dateDDMMYYYY_slash = useFormatDate(date, "DD/MM/YYYY");

MyCounter Component

Current date : {{date}}

Date (MM-DD-YYYY) : {{ dateMMDDYYYY }}

Date (DD-MM-YYYY) : {{ dateDDMMYYYY }}

Date (MM/DD/YYYY) : {{ dateMMDDYYYY_slash }}

Date (DD/M/YYYY) : {{ dateDDMMYYYY_slash }}
```

我们用不同的格式显示了今天的日期。获得的结果显示如下：

![Vue 应用程序窗口截图。](img/616467_1_En_1_Fig33_HTML.jpg)

**图 1-33** – 以不同格式显示日期

与之前的示例一样，最好创建一个单独的文件来存放可组合函数的代码。这简化了组件的编写，并允许在其他组件中使用该可组合函数。

`useFormatDate()` 可组合函数的文件将被注册在一个名为 `useFormatDate.js` 的文件中，该文件位于 `src/composables` 目录下。

**可组合函数 `useFormatDate()`（文件 `src/composables/useFormatDate.js`）**

```
import { customRef } from "vue";
const formatDate = (date, format) => {
const options = { year: 'numeric', month: '2-digit', day: '2-digit' };
if (format == "MM-DD-YYYY")
return date.toLocaleDateString('en-US', options).replace(/\//g, '-');
else if (format == "DD-MM-YYYY")
return date.toLocaleDateString('en-GB', options).replace(/\//g, '-');
else if (format == "MM/DD/YYYY")
return date.toLocaleDateString('en-US', options);
else if (format == "DD/MM/YYYY")
return date.toLocaleDateString('en-GB', options);
}
const useFormatDate = (date, format) => {
return customRef((track, trigger) => {
let value = date;  // value 将是被追踪的变量
return {
get() {
// 在读取值时追踪依赖关系
track();
return formatDate(value, format);
},
set(newValue) {
// 更新值并触发响应性
value = newValue;
trigger();
}
};
});
};
export default useFormatDate;
```

`MyCounter` 组件的代码如下所示：

**使用 `useFormatDate()` 可组合函数的 `MyCounter` 组件（文件 `src/components/MyCounter.vue`）**

```
import useFormatDate from "../composables/useFormatDate.js"
const date= new Date();  // 当前日期
const dateMMDDYYYY = useFormatDate(date, "MM-DD-YYYY");
const dateDDMMYYYY = useFormatDate(date, "DD-MM-YYYY");
const dateMMDDYYYY_slash = useFormatDate(date, "MM/DD/YYYY");
const dateDDMMYYYY_slash = useFormatDate(date, "DD/MM/YYYY");

MyCounter Component

Current date : {{date}}

Date (MM-DD-YYYY) : {{ dateMMDDYYYY }}

Date (DD-MM-YYYY) : {{ dateDDMMYYYY }}

Date (MM/DD/YYYY) : {{ dateMMDDYYYY_slash }}

Date (DD/M/YYYY) : {{ dateDDMMYYYY_slash }}
```

### 第五步：输入大写文本

此机制的另一个用途是，例如，输入大写文本，这可以使应用程序中的姓名输入标准化。当字符输入到字段中时，该字段会被转换为大写。

我们仍然使用 `MyCounter` 组件，其中显示了一个对应于输入字段的变量 `name`。为了实现这一点，我们使用了 `v-model` 指令，该指令将在下一章中解释。

无论输入的字母是什么，字段中的输入都会以大写字母显示。

**输入大写文本（文件 `src/components/MyCounter.vue`）**

```
import { customRef } from 'vue';
const name = customRef((track, trigger) => {
let value = "";  // value 将是被追踪的变量
return {
get() {
// 在读取值时追踪依赖关系
track();
return value.toUpperCase();
},
set(newValue) {
// 更新值并触发响应性
value = newValue;
trigger();
}
};
});

 MyCounter Component 
Uppercase Input:

Variable name: 

Variable name: {{ name }}
```

如前所述，只需将要从变量中读取的值替换为其大写表示形式即可。这是在 `get()` 方法中完成的。

![Vue 应用程序窗口截图。](img/616467_1_En_1_Fig34_HTML.jpg)

**图 1-34** – 大写姓名输入

也可以创建一个单独的文件，定义带有 `initialValue` 参数的 `useUpperCase(initialValue)` 可组合函数。文件 `useUpperCase.js` 将放置在 `src/composables` 目录中。

**可组合函数 `useUpperCase(initialValue)`（文件 `src/composables/useUpperCase.js`）**

```
import { customRef } from 'vue';
const useUpperCase = (initValue) => {
return customRef((track, trigger) => {
let value = initValue;  // value 将是被追踪的变量
return {
get() {
// 在读取值时追踪依赖关系
track();
return value.toUpperCase();
},
set(newValue) {
// 更新值并触发响应性
value = newValue;
trigger();
}
};
});
};
export default useUpperCase;
```

在 `MyCounter` 组件中使用 `useUpperCase()` 可组合函数的方式如下：

**使用 `useUpperCase()` 可组合函数的 `MyCounter` 组件（文件 `src/components/MyCounter.vue`）**

```
import useUpperCase from "../composables/useUpperCase.js"
const name = useUpperCase("eric");

 MyCounter Component 
Uppercase Input:

Variable name: 

Variable name: {{ name }}
```

该组件被初始化，变量 `name` 设置为值 `eric`，该值会立即以大写形式显示在输入字段和随后的文本中。

![Vue 应用程序窗口截图。](img/616467_1_En_1_Fig35_HTML.jpg)

**图 1-35** – 使用 `useUpperCase()` 可组合函数



