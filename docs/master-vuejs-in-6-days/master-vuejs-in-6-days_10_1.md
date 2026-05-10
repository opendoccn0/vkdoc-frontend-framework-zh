# 5. 第 5 天：掌握在 Vue.js 中创建指令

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

