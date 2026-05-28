# 第 2 章 学习 React 前的 JavaScript

从前，程序员仅使用 JavaScript（JS）为网页添加交互功能。那些日子早已过去。如今，JavaScript 甚至被用于开发游戏。JavaScript 无疑是世界上最流行的编程语言。

在第一章中，我强调了在学习 React 之前学习 JS 的重要性。本章将用几页篇幅帮助你获得对 JS 的基本理解。我并非打算用本章涵盖所有 JS 概念，而是为你提供在继续学习 React 之前所需的知识。

本章介绍了 Visual Studio Code（`VS Code`）作为一个代码编辑器。本章重点介绍 JS 的基础知识以及 ECMAScript 2015（`ES6`）及更高版本的特性。`ECMAScript`是一个规范，而`JavaScript`是一种遵循此规范的编程语言。`ECMA`是一个负责定义标准和维护这些规范的组织。`ES6`及更高版本是这些规范中的最新版本。

在本章中，我们将涵盖大部分 JavaScript 概念，以便你在继续学习 React 之前熟悉这门语言。你可以跳过你已经熟悉的部分。

## 开始

我们需要一个代码编辑器来处理 JavaScript。让我们使用 Visual Studio Code。`VS Code`是一个轻量级代码编辑器，与 JavaScript 和 React 配合良好。你可以从[`code.visualstudio.com/`](https://code.visualstudio.com/)下载`VS Code`并安装到你的机器上。安装完成后，转到左侧的扩展，安装一个名为“Live Server”的扩展。请参考图 2-1.

© Hari Narayn 2022
H. Narayn, *Just React!*[, https://doi.org/10.1007/978-1-4842-8294-6_2](https://doi.org/10.1007/978-1-4842-8294-6_2#DOI)

![Figure 2-1](img/index-31_1.jpg)

**图 2-1.** 在 VS Code 中安装扩展

通过使用此扩展，你可以在浏览器中查看代码，而无需复制并粘贴链接到浏览器。你将在浏览器中自动看到更改，而无需刷新页面。

点击“文件” ➤ “新建文件”。`VS Code`会显示一条消息，要求你选择一种语言开始。点击它，搜索“HTML”并选择它。复制并粘贴清单 2-1 中的代码，并将其保存为`Listing 2-1.html`。

**清单 2-1.** 带有 JavaScript 的 HTML

```
<!DOCTYPE html>
<html>
<body>
<div id="app"></div>
<script>
  const childDiv = document.createElement("div");
  childDiv.textContent = new Date();
  document.getElementById("app").append(childDiv);
</script>
</body>
</html>
```

![Figure 2-2](img/index-32_1.jpg)

保存文件后，点击资源管理器左侧的“打开文件夹”按钮。打开你保存上述 HTML 文件的文件夹。将出现一个提示，询问你：“是否信任此文件夹中的文件作者？”点击复选框以信任所有文件，然后点击“是，我信任作者”。现在，你可以在资源管理器左侧查看该文件夹的所有文件。

接下来，右键单击`Listing 2-1.html`文件，然后选择“用 Live Server 打开”。请参考图 2-2.

**图 2-2.** 在浏览器中查看 HTML

HTML 文件在浏览器中打开，其 URL 类似于`http://127.0.0.1:5500/Listing%202-1.html`。你可以在浏览器中查看当前日期和时间。

在这个简单的脚本中，我们创建了一个`div`元素并为其分配了内容。我们使用其`id`属性访问了根`div`，并将创建的`div`追加到根`div`中。

正如你可能注意到的，我们将`script`标签放在了 HTML 元素的下方。这是为了确保浏览器先加载父`div`，然后再在 JS 中执行追加操作。如果我们把`script`标签放在上面，浏览器会等待 JS 加载完毕后才显示现有的 HTML 内容。你应该知道 JS 的加载取决于你将`script`标签放在哪里。通常，最好将`script`标签放在当前 HTML 的下面。但是，在某些情况下，我们会将`script`标签放在`<head>`标签上方或内部。

在前面的示例中，我们使用 JS 更新了 HTML 的内容。我们在浏览器中执行了该 HTML。这是一个展示 JS 如何与 HTML 元素交互的简单示例。在下一节中，让我们来看看一些基本的 JS 概念。

**注意**：本章中提到的每个代码块都可以在 Github 仓库的第[2](https://doi.org/10.1007/978-1-4842-8294-6_2)章文件夹中找到。你可以通过本书的产品页面访问它：[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)。

## 变量

在清单 2-1 中，你使用了`const`关键字来声明变量`childDiv`。这意味着什么？你创建了一个元素并将其值存储在一个名为`childDiv`的变量中。你在第二行和第三行使用了这个值。因此，变量是一个容器，你可以在其中存储值以便稍后使用。例如，在我们的示例中，变量`childDiv`保存了对一个 HTML 元素对象的引用。然后，你使用该变量为其设置文本内容，然后将其追加到父元素。

我们必须在能够使用变量之前创建它。`const`关键字就是用来做这个的，这就是我们所说的变量的声明。在现代 JS 中，我们使用`let`和`const`来声明变量。让我们来识别这两个关键字之间的区别。

**注意**：你可以使用[jsfiddle.net](http://jsfiddle.net)运行本章中的代码示例。

以下是将字符串值赋值给变量的示例。让我们看看`let`和`const`在处理这个问题时有何不同：

```
let bookname = "Just React";
bookname = "No, it is JavaScript";
```

这段代码运行良好。第二行覆盖了你第一行赋值的值。在第一行，我们在声明变量`bookname`的同时对其进行了初始化。声明变量意味着我们正在创建一个变量。初始化意味着你在声明变量时为其赋予一个初始值。在第二行，我们为变量`bookname`赋予了一个新值。

如果你使用`const`而不是`let`，会发生什么？

```
const bookname = "Just React";
bookname = "No, it is JavaScript";
```

你会在第二行得到一个错误，提示我们已经声明了变量`bookname`。你必须在声明`const`变量时为其赋值，并且之后不能像使用`let`那样更改它。

在 JavaScript 中，根据我们赋值的值，变量值可以有不同的数据类型。例如，变量`bookname`保存了一个字符串类型的值。如果你给`bookname`赋值一个数字，那么该变量现在保存的是数字类型的值。请参见以下示例：

```
const bookname = 8;
```

让我们探讨一种 JavaScript 数据类型：`object`。`object` 是一种可以容纳数据集合的复杂数据类型。我们可以通过如下方式初始化一个对象：`const book = { bookname: "Just React", publisher: "Apress", year: 2022}`

对象包含属性。每个属性都有一个键和一个值。在前面的示例中，对象 `book` 包含三个属性。我们将每个属性定义为一个键值对。例如，`bookname: "Just React"` 是对象的一个属性。其中 `bookname` 是键，而 `Just React` 是该属性的值。一个对象可以包含任意类型的属性。本例中对象的属性同时包含字符串类型和数字类型。

你可以像这样访问对象的某个属性：

`book.publisher`

这会返回字符串值 `Apress`。

假设你想修改对象中的某个属性值。例如，你想为对象 `book` 的 `bookname` 赋一个新值。我们可以这样做：`book.bookname = "No, it is JavaScript";`

你可能会认为这行代码会抛出错误，因为我们将对象声明为 `const`。

然而，对于对象而言，即使我们将其声明为 `const`，你仍然可以修改它的属性。因此上述代码可以正常运行。这是因为你并没有更新对象本身，而只是更新了它的属性。如果你试图像下面这样更改对象本身，就会抛出一个重复声明错误。此处你正在尝试更改对象本身，而非其属性：

`book = { bookname: "No, it is JavaScript", publisher: "Apress"}`

**注意** 如果后续不需要更改变量的值，使用 `const` 始终是更好的选择。仅在必要时使用 `let`。

JavaScript 中有多种可用的数据类型，例如 `number`、`string`、`Boolean`、`array` 和 `object`。在 JS 中，你不能在声明或初始化变量时指定其类型。例如，你可以这样初始化一个变量：

`let bookname = "Just React";`

根据上面这行代码，浏览器会将 `bookname` 识别为字符串。如果你用一个字符串作为初始值来声明变量，浏览器就会将其识别为字符串变量。类似地，如果你用一个数字作为初始值来声明变量，浏览器就会将其识别为数字变量。通过这种方式，浏览器会根据赋给变量的值自动识别数据类型。因此我们称 JavaScript 为动态类型语言。如果值是字符串，请始终为其加上引号。如果值是数字或布尔值，则不要加引号。请参考以下示例：

```
let currentYear = 2022; //此变量保存一个 number 类型的值
let isPandemicOver = true; //此变量保存一个 Boolean 类型的值
let vaccines= ['Pfizer', 'Moderna', 'AstraZeneca']; /*此变量保存一个 string 数组类型的值*/
let book = { bookname: "Just React", publisher: "Apress", year: 2022}; /*此变量保存一个 object 类型的值*/
```

**注意** 要在 JS 中注释单行或多行代码，我们可以将注释文本包裹在 `/*` 和 `*/` 之间。或者，我们可以使用双斜杠（`//`）注释单行代码。注释不是可执行代码，它们只是让你以后能回忆起代码的用途，并帮助他人理解你的代码。

## 引用类型

在前面的章节中，你学习了 JS 中不同的数据类型，例如 `number`、`string`、`Boolean`、`object` 和 `array`。我们将 `object` 和 `array` 称为引用类型，而将其他数据类型称为基本类型（原始类型）。

基本类型存储的是变量的值。当你将一个存储基本类型值的变量赋值给另一个变量时，原变量中存储的值会被复制到新变量中。我们可以看下面的例子：

```
let bookName = "Just React";
let newBookName = bookName;
```

在此，JS 引擎将变量 `bookName` 中存储的值复制给了变量 `newBookName`。再加上下面这样一行代码：

```
bookName = "Just JS";
```

`bookName`变量现在有了一个新值 `Just JS`。然而，这不会对 `newBookName` 变量产生任何影响。`newBookName` 仍然会保存值 `Just React`。这意味着 `newBookName` 变量只是从 `bookName` 变量复制了一个值，它的存在独立于 `bookName`。让我们在`jsfiddle`中验证这一点。在本节中，我们将使用`jsfiddle`来测试 JS 代码。

访问 [`jsfiddle.net/`](https://jsfiddle.net/)。你无需注册，可以直接开始编码。不过，如果你注册并登录，还可以保存你的工作。

将以下代码复制到 JS 框中：

```js
console.log(bookName);
console.log(newBookName);
```

你会看到控制台分别输出了`Just JS`和`Just React`。这证明了`newBookName`的值没有改变。具体步骤请参考图 2-3。

![](img/index-37_1.png)

***图 2-3.** 值类型（步骤：1、将代码复制到 JS 框；2、运行代码；3、查看控制台日志）*

接下来让我们看看引用类型。引用类型存储的是指向值所在内存的引用。当你将一个存储了引用值的变量赋值给另一个变量时，它只会将引用复制到新变量中。我们来看一个例子：

```js
const book = {
  name: "Just React",
  year: 2022
}

const nextBook = book;
book.year = 2023;
console.log(nextBook);
```

在`jsfiddle`中运行这段代码，检查控制台输出。你将看到以下结果（参考图 2-4）：

```json
{
  name: "Just React",
  year: 2023
}
```

![](img/index-38_1.png)

***图 2-4.** 引用类型*

请注意，`year`的值已更新为`2023`。你更新了`book`对象的`year`属性，而`nextBook`对象的`year`属性也随之更新。这证实了当你复制`book`对象时，仅仅复制了引用。无论你何时更新属性值，它都会更新内存中的值。从哪个引用访问该值并不重要；更新后的值始终会从内存中呈现。这对于数组元素同样适用。

让我们看看如何从引用类型变量（如对象和数组）复制值，而不是复制引用。要复制值，你必须复制对象的属性。按如下方式更新你的代码：

```js
const book = {
  name: "Just React",
  year: 2022
}

const nextBook = {...book};
book.year = 2023;
console.log(nextBook);
```

在`jsfiddle`中查看结果。它看起来像这样：

```json
{
  name: "Just React",
  year: 2022
}
```

对`book`对象的更新对`nextBook`对象没有影响。在代码行`const nextBook = {...book}`中，我们复制了对象的属性。因此，这里没有像前一个示例那样复制对象引用。此示例使用了展开运算符（`...`）。展开运算符接收一个数组或对象，并将其展开为单个元素。在这里，我们使用展开运算符将`book`对象的属性展开到`nextBook`对象中。你还可以使用展开运算符向数组添加额外元素，或向对象添加新属性。请参见以下示例：

```js
const book = {
  name: "Just React",
  year: 2022
}

const nextBook = {...book, publisher: "Apress"};
console.log(nextBook);
```

在这个例子中，我们像之前一样使用展开运算符（`...`）创建了`nextBook`对象。然后，我们向它添加了一个新属性`publisher`。

尝试在`jsfiddle`中执行这段代码，你将得到如下输出：

```json
{
  name: "Just React",
  year: 2022,
  publisher: "Apress"
}
```

这也适用于数组。示例如下：

```js
const yearArray = [2019, 2020, 2021];
const newYearsArray = [...yearArray, 2022, 2023];
console.log(newYearsArray);
```

输出将如下所示：

```json
[2019, 2020, 2021, 2022, 2023]
```

在编写 React 项目时，你可能会发现展开运算符非常有用。

## 条件语句和循环

使用`if/else`语句，你可以根据条件进行判断。例如，以下代码检查一个布尔变量是`true`还是`false`。如果为`true`，则将第二个变量的值设置为`3500`，否则设置为`200`：

```
let isNormalTravelResumed = false;
let ticketsAvailable;

if(isTravelResumed === true) {
    ticketsAvailable = 3500;
} else {
    ticketsAvailable = 200;
}
```

在 JavaScript 中，有少数几个值被认为为假值（`falsy`）。当这些值进行布尔求值时，它们会求得布尔值`false`。值`false`、`0`、`-0`、`""`、`null`、`undefined`和`NaN`被认为是假值。所有其他值都会求得`true`，这些被称为真值（`truthy`）。

因此，在上面的代码中，你可以将`if(isTravelResumed === true)`简化为如下`if`语句：

```
if(isTravelResumed)
```

类似地，`if(!isTravelResumed)`等价于`if(isTravelResumed === false)`。

接下来我们看看循环。

循环用于执行重复操作。JS 中有不同的循环。让我们看看如何使用`for`循环来转换以下代码：

## 循环

```javascript
let yearArray = [2018, 2019, 2020, 2021, 2022];

console.log(yearArray[0]);
console.log(yearArray[1]);
console.log(yearArray[2]);
console.log(yearArray[3]);
console.log(yearArray[4]);
```

这段代码会将数组中的每个年份输出到控制台。我们可以使用`for`循环将代码重写如下：

```javascript
for(let i=0; i< yearArray.length; i++) {
    console.log(yearArray[i]);
}
```

在这个`for`循环中，我们初始化变量`i`的值为`0`。在下一行，退出条件`i< yearArray.length`被求值。因为`0`小于数组的长度，所以执行循环内的`console.log`。接着，执行更新表达式`i++`，将`i`的值增加到`1`。然后，这个过程会重复，直到`i`的值不小于数组长度，循环在此结束执行。

当你需要重复执行一行代码时，`for`循环能简化代码。让我们看看如何使用`for/in`和`for/of`循环来重写同样的代码：

```javascript
for (let i in yearArray) {
    console.log(yearArray[i]);
}
```

`for/in`循环与`for`循环类似。区别在于它没有计数逻辑（`i++`）和退出条件（`i< yearArray.length`）。`for/in`循环不保证数据访问的顺序。在这个例子中，`2018`可能会在`2021`之前被输出。

`for/of`循环是进行迭代的最佳选择。`for/of`循环遵循顺序。它像`for`循环一样遍历对象的值：

```javascript
for (let i of yearArray) {
    console.log(yearArray[i]);
}
```

`while`是另一种 JS 循环类型，只要指定条件为真，语句就会执行。请看以下示例：

```javascript
let count = 0;
while(count < 5) {
    console.log('hello JS');
    count++;
}
```

这里，`hello JS`会被输出到控制台五次。

在 JS 中，还有其他多种遍历集合（例如数组或对象）的方法。我们将在接下来的章节中，在 React 项目中遇到使用场景时再深入探讨。本节只是对 JS 中条件语句和循环的概述。

## 函数

与大多数编程语言一样，JS 也有函数。函数是一组执行特定任务的代码。你可以在代码中通过单行代码根据需要多次调用函数。这避免了在多处编写相同的代码。

在 JS 中，你可以使用内置的浏览器函数，或者创建自己的自定义函数。

顾名思义，内置函数是预先构建好的，你只需要在需要时调用它们即可。自定义函数则是你在代码中从头开始构建的。

在本练习中，让我们创建一个包含 JS 代码的 HTML 文件来说明函数如何工作。将以下代码复制到 VS Code 中并保存为`functions.html`。参考**清单 2-2**。

***清单 2-2.*** 大小写转换函数

```html
<!DOCTYPE html>
<html>
<body>
<input type="text" id="inputName" />
<button onclick="swapCase()">Swap Case</button>
```

<span id="outputName"></span>

```html
<script>
function swapCase() {
  const name = document.getElementById("inputName").value;
  const characters = name.split("");
  const changedCharacters = characters.map(
    function(c){
```

![](img/index-43_1.jpg)