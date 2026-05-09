# 第二章 学习 React 前的 JavaScript 基础

```javascript
      if (c == c.toLowerCase()) {
        return c.toUpperCase();
      }
      else {
        return c.toLowerCase();
      }
    });
  const changedName = changedCharacters.join("");
  document.getElementById("outputName").textContent = changedName;
}
</script>
</body>
</html>
```

当你使用 Live Server 打开该文件时，你会看到一个文本框，旁边有一个按钮。如果你在文本框中输入任意文本并点击该按钮，该函数将转换每个字符的大小写，并在按钮旁边显示输出结果。参考图 2-5 的示例。

**图 2-5.** *大小写转换函数*

这里，`swapCase` 函数将每个字符的大小写转换为相反的大小写。

让我们逐行检视代码的每个元素。这里有三个元素：一个 `input` 元素、一个 `button` 元素和一个 `span` 元素。你可以在 `input` 元素中输入文本值。`button` 元素调用 `swapCase` 函数。我们为 `button` 元素添加了一个 `onClick` 属性。`onClick` 是一个 JavaScript 事件。我们将在下一节探讨事件，但目前只需知道，如果为按钮添加 `onClick="swapCase()"`，那么在点击按钮时就会执行 `swapCase` 函数。

最后，`span` 元素用于显示转换后的文本。

我们的 `swapCase` 函数是一个自定义函数。在这个自定义函数内部，我们调用了几个内置函数。让我们逐行回顾这个函数。我们将基于图 2-5 中的示例，记录每一步的输出。假设你在输入框中输入了 `React`。在第一行，我们读取输入框中输入的值，并将其存入变量 `name` 中：

```javascript
const name = document.getElementById("inputName").value;
```

此时，变量 `name` 会存储值 `React`。在下一行，我们调用了一个名为 `split` 的内置函数。该函数接受一个参数，并以该参数作为分隔符来拆分字符串。由于我们向 `split` 函数传递了一个空参数，它会将字符串拆分成单个字符。然后，我们将这些字符存储到一个名为 `characters` 的数组变量中：

```javascript
const characters = name.split("");
```

现在，数组变量 `characters` 将包含值 `['R','e','a','c','t']`。

在下一行，我们使用了两个内置函数：`toLowerCase` 和 `toUpperCase`。

`toLowerCase` 将字符转换为小写，`toUpperCase` 将其转换为大写。我们使用一个名为 `map()` 的方法来遍历每个字符。`map()` 是一个内置的 JS 方法，它允许你遍历数组并使用函数更改其元素。JS 方法是包含函数定义的对象的一个属性。

`map()` 方法会对数组的每个元素调用一个函数，并返回一个包含结果的新数组。如你所见，我们正在向 `map()` 方法传递一个函数。请看下面这行代码：

```javascript
const changedCharacters = characters.map(
  function(c){
    if (c == c.toLowerCase()) {
      return c.toUpperCase();
    }
    else {
      return c.toLowerCase();
    }
  });
```

该函数检查字符的大小写并返回其相反的大小写。这会对数组中的每个字符都执行一次。这就是 `map()` 方法的能力所在。

一次执行的结果会反复传递给同一个函数。

此时，变量 `changedCharacters` 将包含值 `['r','E','A','C','T']`。

该函数最初通过更改第一个字符返回 `['r','e','a','c','t']`，然后该函数会再次被调用，并将结果作为参数传入。在第二次执行中，结果将是 `['r','E','a','c','t']`。最后，在所有字符都被转换后，结果将是 `['r','E','A','C','T']`。

在下一行，数组中的字符借助内置函数 `join` 连接在一起：

```javascript
const changedName = changedCharacters.join("");
```

现在，变量 `changedName` 的值为 `rEACT`。下一行将此值放入 id 为 `outPutName` 的 `span` 元素中：

```javascript
document.getElementById("outputName").textContent = changedName;
```

这就解释了完整的代码。这让你对自定义函数、内置函数和方法有所了解。在接下来的章节中，我们将更深入地探讨 JS 的一些方法和特性。

在此之前，让我更详细地解释一下我们是如何使用 `map()` 函数交换字符的。为此，我们需要了解一些关于函数的更多知识。

变量可以持有对函数的引用。例如，在下面的代码中，变量 `swap` 持有对一个函数的引用：

```javascript
const swap = function (c) {
  if (c == c.toLowerCase()) {
    return c.toUpperCase();
  }
  else {
    return c.toLowerCase();
  }
};
```

然后我们可以将此引用传递给其他函数使用。这样，我们就可以将前面函数的变量引用传递给前一个例子中的 `map()` 函数：

```javascript
const changedCharacters = characters.map(swap);
```

因此，我们可以声明一个变量来持有函数，然后将该引用变量传递给另一个函数。在前面的例子（列表 2-2）中，我们更进一步。我们跳过了中间的变量，直接将函数传递给另一个函数，即此处的 `map()` 函数：

```javascript
const changedCharacters = characters.map(
  function (c) {
    if (c == c.toLowerCase()) {
      return c.toUpperCase();
    }
    else {
      return c.toLowerCase();
    }
  });
```

## 事件

在列表 2-2 中，我们添加了一个事件监听器。这些事件到底是什么？在本节中，我们将深入探讨这一点。

事件是在浏览器内部触发的动作，最常见的是通过用户交互，但并不总是如此。我们可以将事件附加到特定元素（如 HTML 元素）上，也可以附加到整个浏览器窗口。在列表 2-2 中，我们将一个事件附加到了 `button` 元素上。当用户点击按钮时，该事件被触发。同样地，你可以将事件附加到各种操作上，例如当用户关闭浏览器窗口时、当用户加载网页时，或者当用户提交 HTML 表单时。

JS 中的 `onClick` 事件允许你在点击元素时执行一个函数。

请参考列表 2-2，在函数部分，你在 `onClick` 事件处调用了 `swapCase` 函数。

`addEventListener()` 是一个将事件添加到元素的方法。要移除事件，你可以使用 `removeEventListener()`。你可以使用以下代码为 id 为 `btnCase` 的按钮添加或移除点击事件：

```javascript
document.getElementById("btnCase").addEventListener("click", swapCase);
document.getElementById("btnCase").removeEventListener("click", swapCase);
```

`setTimeout` 函数可以将事件附加到浏览器窗口。`setTimeout` 创建一个定时事件，该事件在指定的毫秒数后触发。此定时事件被附加到浏览器窗口。

## 箭头函数

之前，你了解了函数。函数的语法是什么样的？正如你在列表 2-2，一个函数语法中所见，函数看起来像这样：

```javascript
Function swapCase() {
  //内部代码。
}
```

你可以将前面的函数改为如下所示的箭头函数：

```javascript
const swithCase = () => {
  //内部代码。
}
```

箭头函数就是具有这种语法的函数。箭头函数以不同的方式表示常规函数。



`List` 在图 2-2 中演示了 `map()` 的使用。这里，`map()` 方法对 `characters` 数组中的每个元素都调用了一个函数。该函数通过将上一次函数的结果作为参数传入，被反复调用。因此，`map()` 内部的这个函数被称为**回调函数**。

箭头函数简化了回调函数并使其更加简洁。所谓“更加简洁”，是指与普通函数相比，它没有 `function` 关键字。让我们使用箭头函数语法来更新 `map()` 方法：

```javascript
const changedCharacters = characters.map((c) => {
  if (c === c.toLowerCase()) {
    return c.toUpperCase();
  } else {
    return c.toLowerCase();
  }
});
```

你现在可以用替换后的代码行运行列表 2-2。它的运行效果和之前一样。所以，这是现代 JavaScript 中创建函数的另一种方式。

## 第 2 章 接触 React 之前的 JavaScript

箭头函数的主要优势与在回调函数中使用 `this` 关键字有关，比如当我们使用 `map()`、`setTimeout()` 等方法时。

当你使用 `this` 关键字时，它通常会根据函数被调用的上下文返回一个值。在普通函数中，`this` 始终指向被调用函数的上下文。然而，在箭头函数中，`this` 与函数的调用者无关。它指向函数（即包围函数的上下文）所在的作用域。让我们通过以下示例来解释这一点。请参考列表 2-3。

前往 [`jsfiddle.net/`](https://jsfiddle.net/) 并将列表 2-3 中的代码复制到 JavaScript 代码框中。

**列表 2-3.** 普通函数与 `this` 关键字

```javascript
let yearData = {
  year: 2022,
  printYear: function() {
    console.log(this.year);
    setTimeout(function() {
      console.log("After 2 seconds");
      console.log(this.year);
    }, 1000)
  }
}

yearData.printYear();
```

让我们分析一下这段代码。我们声明了一个对象 `yearData`。它包含一个变量 `year`，值为 `2022`。接着，它包含一个函数 `printYear`。这个函数将 `year` 的值记录到控制台。然后，在 2 秒后，它再次记录 `year` 的值。我们通过 `setTimeout` 函数实现了这一点。在 jsfiddle 中执行这段代码，你会看到它最初记录 `year` 的值为 `2022`。但是，2 秒后，控制台记录的 `year` 值变成了 `undefined`。请参考图 2-6。

![](img/index-49_1.jpg)

**图 2-6.** 普通回调函数中的 `this` 关键字（步骤：1，将代码复制到 JS 代码框；2，运行代码；3，查看控制台日志）

我们来看看为什么会这样。我们在 `printYear` 函数内部定义了 `year`。

第一次记录到控制台是在 `printYear` 函数内部完成的。因此它可以使用 `this` 关键字来访问 `year` 的值。

第二次记录是在 `setTimeout` 函数内部完成的，而不是 `printYear` 函数。这意味着 `console.log` 并不是在定义了 `year` 的上下文中被调用的。因此，`this.year` 被记录为 `undefined`。

现在，让我们将 `setTimeout` 重写为箭头函数，如下所示：

```javascript
setTimeout(() => {
  console.log("After 2 seconds");
  console.log(this.year);
}, 2000);
```

现在，从列表 2-3 中替换 `setTimeout` 函数。请参考列表 2-4。

**列表 2-4.** 箭头函数与 `this` 关键字

```javascript
let yearData = {
  year: 2022,
  printYear: function () {
    console.log(this.year);
    setTimeout(() => {
      console.log("After 2 seconds");
      console.log(this.year);
    }, 2000);
  },
};

yearData.printYear();
```

将列表 2-4 中的代码复制到 jsfiddle 并执行。请参考图 2-7。

![](img/index-50_1.jpg)

**图 2-7.** 箭头函数中的 `this` 关键字（步骤：1，将代码复制到 JS 代码框；2，运行代码；3，查看控制台日志）



## 第二章 React 前的 JavaScript

## 模块

简单来说，JS 模块就是一个文件。我们已经见过使用`<script>`标签在 HTML 中嵌入 JS。我们可以将 JS 分离到一个单独的文件中。HTML 页面可以通过一个名为`import`的指令来引用保存好的 JS。同样，如果你有一个复杂的 JS 应用程序，你可以将其拆分成多个 JS 文件。我们可以通过将模块从文件 1 导入到文件 2 来从一个文件向另一个文件导入内容。要导入一个模块，例如将`A.js`导入到`B.js`，`A.js`需要包含`export`关键字，而`B.js`需要使用`import`指令。

我们将把之前的`Listing 2-1.html`拆分成一个 HTML 文件和两个 JS 文件，看看它们如何协同工作。在我们之前创建的`Code`文件夹中创建一个`JS`文件夹。

你可以使用 VS Code 的资源管理器来创建新文件夹和新文件，例如 HTML 或 JS。请参考图 2-8。

***图 2-8.** VS Code 资源管理器*

创建两个 JS 文件：`caseConverter.js`和`swapCase.js`。分别从`Listings 2-5`和`2-6`中复制代码。代码如下：

***清单 2-5.*** `caseConverter.js`

```javascript
export const convertCase = (chars) => {
  const changedCharacters = chars.map((c) => {
    if (c === c.toLowerCase()) {
      return c.toUpperCase();
    } else {
      return c.toLowerCase();
    }
  });
  return changedCharacters;
};
```

上述文件包含一个函数，该函数接受一个字符序列，并返回一个数组，其中包含大小写相反的字符。我们通过在函数前使用`export`关键字来导出这个模块。请参见`Listing 2-6`。

***清单 2-6.*** `swapCase.js`

```javascript
import { convertCase } from "./caseConverter.js";

export function swapCase() {
  const name = document.getElementById("inputName").value;
  let characters = name.split("");
  let changedCharacters = convertCase(characters);
  let changedName = changedCharacters.join("");
  document.getElementById("outputName").textContent = changedName;
}
```

在`swapCase.js`中，`swapCase`函数获取输入字段的值。它将值拆分成字符，并调用来自`convertCase`模块的`convertCase`函数。注意，我们使用`import`关键字导入了`convertCase`模块。

然后，我们在下一步将转换后的字符数组重新连接起来，并将它们放入输出元素中。通过将 JS 拆分成两个模块，我们实现了相同的功能。现在，让我们看看如何在 HTML 文件中引用这些模块。

创建一个新文件`Listing 2-7.html`。从`Listing 2-7`中复制代码。

***清单 2-7.*** 带有导入模块的 HTML

```html
<!DOCTYPE html>
<html>
  <body>
    <input type="text" id="inputName" />
    <button id="btnCase">Swap Case</button>
    <span id="outputName"></span>

    <script type="module">
      import { swapCase } from '/JS/swapCase.js';
      document.getElementById("btnCase").addEventListener("click", swapCase);
    </script>
  </body>
</html>
```

这里，我们引入了一个`<script>`标签并引用了一个外部的 JS 模块。在详细介绍如何引用外部 JS 模块之前，让我们先看看如何在 HTML 中引用一个普通的 JS 文件。

我们使用`<script>`标签在 HTML 文件中包含一个外部的 JS 文件。`<script>`标签将可执行代码插入到 HTML 中。我们可以使用`<script>`标签的两个属性：`type`（指定文件类型）和`src`属性（指定 JS 文件的路径）。例如，我们可以像这样在 HTML 中包含对外部 JS 文件的引用：

```html
<script type="text/javascript" src="/JS/yourjs.js"></script>
```

在这个例子中，我们引用了一个 JS 模块。这里我们将`type`指定为`module`：

```html
<script type="module"></script>
```

为了从`swapCase`模块 JS 文件中导入`swapCase`函数，我们使用`import`关键字：

```javascript
import { swapCase } from '/JS/swapCase.js';
```

与`Listing 2-2.html`相比，我们为按钮添加了一个`id`属性，并移除了`onclick`事件：

```html
<button id="btnCase">Swap Case</button>
```

相反，我们在`<script>`标签内为按钮添加了一个`click`事件监听器：

```javascript
document.getElementById("btnCase").addEventListener("click", swapCase);
```

这样，无论何时点击按钮，它都会调用`swapCase`函数。请注意，`<script>`标签必须具有`type`属性，且其值为`module`。这对于浏览器加载模块至关重要。因为`swapCase`模块在其内部导入了`convertCase`模块，所以我们不需要在 HTML 文件中包含那个模块。

**注意** 大多数现代浏览器都支持 JS 模块。但是，请注意某些浏览器或较旧的浏览器版本可能不支持此功能。

通过在浏览器中执行这段 HTML，你会看到与`Listing 2-2.html`代码相同的功能。与`Listing 2-2.html`相比，我们的代码现在更加清晰。我们将代码组织成了一个 HTML 文件和两个 JS 模块。在 JS 项目中使用基于模块的系统至关重要，当你在使用 React 和组件进行编码时，它也会对你有所帮助。

## 子类化

在编程世界中，面向对象编程（OOP）是一个非常常见的术语。

我们最初并不认为 JS 与面向对象编程有关。我们起初更常听到 OOP 这个词与使用 C# 和 Java 等语言的服务器端编程联系在一起。当然，你现在知道 JS 已经不再是以前我们所了解的那个 JS 了。在本节中，我们将探讨一个关键的 OOP 概念：子类化。

**注意** 本节旨在让你在开始使用 React 之前熟悉 JS 的类和子类化。OOP 在 JS 中的范围远比本节内容广泛。

我们已经讨论了什么是对象、什么是属性等。在本节中，让我向你解释类的概念。我们使用`class`关键字创建一个类，它可以拥有属性和方法。属性是附加到类上的变量，而方法是附加到类上的函数。我们已经讨论过变量和函数。

我们在此再次使用 JSFiddle，通过一个例子来描述这个概念。访问 [jsfiddle.net](http://jsfiddle.net)，并在标记为 JS 的框中输入 JS 代码。请参见`Listing 2-8`。

***清单 2-8.*** 子类化示例

```javascript
class Book {
  author = "Hari";
  publisher = "Apress";
  getPublisher = () => {
    console.log(this.publisher);
  };
}

class ReactBook extends Book {
  name = "Just React";
  publishedYear = 2022;
}

const reactBook = new ReactBook();
console.log(reactBook.name);
reactBook.getPublisher();
```

这段代码现在两次都将年份值记录为 2022。请参考图 2-7。箭头函数在这里做了什么不同的事情呢？

箭头函数只关心它被定义的位置，而不关心它被调用的位置。

`setTimeout`函数调用了`console.log`，其中我们访问了`this.year`。我们在`printYear`函数内部定义了`this`函数。我们还在声明`setTimeout`函数的同一个函数内声明了变量`year`。因此，`setTimeout`函数可以访问变量`year`。这在 JS 中被称为词法作用域。

箭头函数只关心词法作用域，而不关心它们被调用的上下文。因此，当我们把`setTimeout`声明为箭头函数时，它可以通过`this.year`访问`year`。

这种行为使得箭头函数对于回调函数非常有用，例如当我们使用`map()`时。这在学习 React 时会很方便，因为我们会使用大量的回调函数。

![](img/index-51_1.jpg)



我们的代码定义了两个类：`Book` 和 `ReactBook`。这两个类都包含属性和方法。例如，`name` 是 `ReactBook` 类的一个属性，而 `publisher` 是 `Book` 类的一个属性。`getPublisher` 是 `Book` 类的一个方法。`ReactBook` 类通过使用 `extends` 关键字继承了 `Book` 类。这意味着 `Book` 类的属性和方法也将适用于 `ReactBook` 类的对象。

通过 `ReactBook` 类的对象，我们可以访问 `Book` 类的 `getPublisher` 方法。如果你在 `jsfiddle` 中运行这段代码，你可以看到输出为 `Just React` 和 `Apress`。

请参考图 2-9。

![](img/index-56_1.png)

**第 2 章 学习 React 之前的 JavaScript**

***图 2-9.** 使用 JS 进行子类化*

这个概念被称为子类化。在这个例子中，`ReactBook` 是一个子类。子类继承了一个类的属性和方法。此外，它还可以修改父类的属性。一个现实世界中的例子是树和树枝。树枝继承了树的特征，但它可以拥有额外的特征，例如额外的果实或叶子。它也可以改变树的属性。例如，一棵树总共有 1000 片叶子；一根新树枝可以将总叶子数增加到 1100 片。

## Async/await

JavaScript 是一种单线程编程语言。该语言一次只能处理一行代码。让我向你展示一个同步和异步编程的例子。在这个例子中，我们试图在控制台显示字符串 `Learning` 和 `React`。请参考代码清单 2-9 了解同步模式下的执行方式。

![](img/index-57_1.png)

**第 2 章 学习 React 之前的 JavaScript**

***代码清单 2-9.** 同步 JavaScript*

```
console.log("Learning");
display();
function display() {
  const what = getContent();
  console.log(what);
}
function getContent() {
  return "React";
}
```

你可以通过将代码复制到 `jsfiddle` 中并运行来查看输出结果。

请参考图 2-10。

***图 2-10.** JS 中的同步执行*

我们毫无问题地在控制台上打印出了两个字符串。如你所见，在同步执行中，代码是一行一行执行的。脚本首先将 `Learning` 记录到控制台。然后它调用了 `display` 函数。`display` 函数又调用了另一个函数 `getContent`，该函数返回了值 `React`。因此，这两个字符串最终都被记录到了控制台。

![](img/index-58_1.png)

**第 2 章 学习 React 之前的 JavaScript**

让我们通过将返回字符串 `React` 的操作延迟 2 秒来重写同一个程序。我们将使用 `setTimeout()` 函数来延迟执行。请参考代码清单 2-10。

***代码清单 2-10.** 异步 JavaScript*

```
console.log("Learning");
display();
function display() {
  const what = getContent();
  console.log(what);
}
function getContent() {
  setTimeout(() => {
    return "React";
  }, 2000);
}
```

只需将代码复制到 `jsfiddle` 中即可看到输出结果，如图 2-11 所示。

***图 2-11.** JS 中的异步执行*

**第 2 章 学习 React 之前的 JavaScript**

第二行记录的是 `undefined` 而不是 `React`。`display` 函数没有等待 `getContent` 函数返回任何东西。相反，它继续执行了。我们称此为异步执行。

在实际项目中，可能需要使用 Web 应用程序编程接口（API）调用来获取一些信息。API 调用是对服务器的调用，从服务器接收信息可能需要几秒或更长时间。在前面的例子中，`setTimeout()` 被用来模拟调用基于服务器的 API 时可能发生的延迟。它执行并在浏览器的 Web API 组件中创建一个计时器。

异步编程会给我们的代码带来问题，因为 JS 不会等待一行代码完成就会继续执行下一行代码。Async/await 通过使代码看起来像是同步的来解决这个问题。然而，代码在后台实际上是异步的。为了更好地理解这一点，让我们重写代码清单 2-9 中的代码。请参考代码清单 2-11。

***代码清单 2-11.** Async/await/a*

```
console.log("Learning");
display();
async function display() {
  const what = await getContent();
  console.log(what);
}
function getContent() {
  return new Promise((resolve, reject) => {
    setTimeout(() => resolve("React"), 1000);
  });
}
```

在 `jsfiddle` 中运行代码，输出结果将如图 2-12 所示。

![](img/index-60_1.jpg)

**第 2 章 学习 React 之前的 JavaScript**

***图 2-12.** 在 JS 中使用 Async/await 进行异步执行*

所以现在我们得到了期望的结果。第二行记录的是 `React`，而不是之前的 `undefined`。`display` 函数等待了 `getContent` 函数完成其执行。

让我们看一下我们在函数 `display` 和 `getContent` 中所做的更改。首先，让我解释一下对 `getContent` 的更改。我们用 `Promise` 包装了 `setTimeout()` 方法：

```
return new Promise((resolve, reject) => {
  setTimeout(() => resolve("React"), 1000);
});
```

`Promise` 是一个对象，它代表了一个可能在稍后时间点可用的值的代理。当我们将一个函数包装在 `Promise` 对象内部时，该函数最初不会返回值。相反，该函数会返回一个在未来提供该值的承诺。所以，最初，`Promise` 对象的值将处于待定状态。

当函数成功执行时，`Promise` 对象的状态变为已兑现。如果函数执行失败，`Promise` 对象的状态变为已拒绝。因此 `Promise` 的状态可以从待定变为已兑现或已拒绝。

**第 2 章 学习 React 之前的 JavaScript**

当 `Promise` 对象的状态变为已兑现时，`resolve()` 将被调用，并且该值将返回给调用函数，在这里是 `display` 函数。

如果 `Promise` 的状态变为已拒绝，`reject()` 方法将被调用，并且错误对象将返回给调用者。在这个例子中我们没有定义 `reject()`，因为它只返回一个字符串，几乎不可能出错。

让我们看一下我们对函数 `display` 所做的更改。我们在 `getContent` 函数调用前添加了一个 `await` 关键字：

```
const what = await getContent();
```

当我们在函数调用前添加一个 `await` 关键字时，它会使代码的其余部分等待，直到返回一个值。所以在这里，第二行代码 `console.log(what)` 会一直等待，直到变量 `what` 获得一个值。一旦 `Promise` 被解决，`getContent` 函数返回值，变量 `what` 将拥有值 `React`。

请注意，我们给函数 `display` 标记了 `async` 关键字。如果我们想使用 `await`，执行上下文必须被标记为 `async`。因为我们在 `display` 函数内部使用了 `await`，我们需要将该函数标记为 `async`。基本上，`async` 使一个函数能够使用 `await`。

## 模板字面量

以前，在 JS 中，如果我们想要连接一个字符串和一个关键字，我们会使用引号和加号运算符。请看以下示例：

```
let bookName = "Just React";
console.log("The book name is "+bookName);
```

在现代 JS 中，我们可以利用模板字面量。模板字面量是由反引号（`` ` ``）分隔的字面量。模板字面量由反引号（`` ` `` ` ``）括起来，而不是双引号或单引号。

在模板字面量中，占位符由美元符号和花括号表示，如下所示：`${expression}`。

使用反引号，即使用 `` ` ``，我们可以将前面的几行代码编写如下：

![](img/index-62_1.jpg)

**第 2 章 学习 React 之前的 JavaScript**

```
const bookName = "Just React";
console.log(`The book name is ${bookName}`);
```

如果我们以一个对象为例，让我们看看如何使用模板字面量来编写：



