# 2. TypeScript 与 ES6 简介

在本章中，我们将讨论 TypeScript 的基础知识：数据类型、`let` 和 `const`、函数、箭头函数、类和接口。本指南虽然不全面，但已足够完整，能让你理解我们将要构建的每一段代码，并在你今后作为开发者的旅途中需要查找其他内容时，能理解来自其他来源的代码片段。

## 开始

我们已经准备好开始工作。首先，我们将创建一个名为 `Angular` 的文件夹，用于保存我们在本书中构建的所有应用程序的代码。

你可以将此目录放在任何你想要的位置。在此文件夹内，我们将新建一个名为 `typescript` 的文件夹。

现在，用我们的 IDE 或文本编辑器打开这个文件夹；我们应该会看到类似图 2-1 的画面。

![](img/600184_1_En_2_Fig1_HTML.jpg)

一个窗口展示了 TypeScript 的主要方面。

**图 2-1** TypeScript

有了这个文件夹，我们就可以开始学习 TypeScript 的主要特性了。我们将从学习如何声明变量和常量，以及何时使用哪种开始。

## `let` 和 `const`

正如我们在上一章所说，TypeScript 是 JavaScript 的超集。因此，JavaScript 的所有功能都将在 TypeScript 中可用，此外还有简化代码编写的新特性。

### 第一个文件

1.  在 IDE 中，让我们创建一个名为 `01-let-const.ts` 的新文件，内容如下：

```
var i = 1;
for (var i = 1; i <= 5; i ++ ) {
// 执行某些操作
}
console.log( i );
```

2.  现在创建一个名为 `index.xhtml` 的文件，内容如下：

```
<!DOCTYPE html>
<html>
<head>
    <script src="01-let-const.js"></script>
</head>
<body>
    <h2>var let 和 const</h2>
</body>
</html>
```

对于使用 VS Code 的用户，您可能默认已经安装了（否则，建议安装）一个名为 `HTML Snippets` 的包。如果是这样，您会看到只需输入“doc”并按下回车，就能得到一个简单的页面骨架（图 2-2）。

![](img/600184_1_En_2_Fig2_HTML.jpg)

一个窗口展示了 doc 的页面骨架。

**图 2-2** Snippets

![](img/600184_1_En_2_Fig3_HTML.jpg)

一个菜单展示了包含已选开发者工具的多个选项列表。

**图 2-3** Chrome 工具

1.  现在我们用浏览器打开 `index.xhtml` 文件，会得到一个空白页面。可能你们中的一些人已经发现了发生了什么，但我们还是来使用一下 `Chrome` 开发者工具（图 2-3）。

开发者工具默认会出现在浏览器右侧，不过我们可以根据自己的方便更改此位置（图 2-4）。

![](img/600184_1_En_2_Fig4_HTML.jpg)

一个控制台窗口展示了加载源文件失败。

**图 2-4** 控制台错误

![](img/600184_1_En_2_Fig5_HTML.jpg)

一个视图标签页展示了包含已选终端选项的多个选项列表。

**图 2-5** VS Code 终端

1.  在控制台标签页中，我们可以看到它引用了一个名为 `01-let-const.js` 的文件，我们还没有这个文件。现在让我们打开命令行，进入我们存放工作文件的 `typescript` 目录。或者，如果使用 VS Code，我们可以使用界面内置的终端，这是一个很大的优势（图 2-5）。

1.  在终端中，输入以下命令：

```
tsc 01-let-const
```

然后按回车。

通过这个命令，我们调用了 `TypeScript` 编译器，并将一个文件名作为参数传入——此处是 `01-let-const.ts`——编译器将根据它生成对应的 `.js` 文件。请注意，不需要指明 `.ts` 扩展名，当然，如果需要也可以加上。

现在，如果我们刷新浏览器，错误就会消失。但让我们先不刷新。让我们再次分析代码：

```
var i = 1;
for (var i = 1; i <= 5; i ++ ) {
// 执行某些操作
}
console.log( i );
```

我们声明了一个变量 `i` 并将其初始化为 1。然后我们有一个循环，在其中重新声明了该变量，最后我们在控制台输出了它的值。你认为变量 `i` 的值会是多少？让我们看看。刷新浏览器；你应该会看到如图 2-6 所示的输出。

![](img/600184_1_En_2_Fig6_HTML.jpg)

一个控制台输出窗口显示输出为 6。

**图 2-6** 控制台输出

输出是 6。现在让我们对代码做一些小改动：

```
let i = 1;
for (let i = 1; i <= 5; i ++ ) {
// 执行某些操作
}
console.log( i );
```

唯一的改动是将 `var` 替换成了 `let`。现在，你认为输出会是多少？如果你提前试过了，你会看到结果仍然是 6。但这是因为我们还没有重新编译 `01-let-const.ts` 文件。

如果我们打开 `01-let-const.js` 文件，我们会看到其内容如下：

![](img/600184_1_En_2_Fig7_HTML.jpg)

一个控制台输出窗口显示结果为 1。

**图 2-7** 控制台输出

1.  再次输入 `tsc 01-let-const` 重新编译文件。如果我们现在刷新浏览器，将会得到如图 2-7 所示的输出。

```
var i = 1;
for (var i = 1; i <= 5; i++) {
// 执行某些操作
}
console.log(i);
```

结果`1`。要获得有关此行为的更多线索，请再次打开生成的`01-let-const.js`文件：

```
var i = 1;
for (var i_1 = 1; i_1 <= 5; i_1++) {
// do something
}
console.log(i);
```

你能看出区别吗？现在在循环中，不再引用同一个变量`i`，而是`tsc`创建了一个新变量`i_1`。这就是`var`和`let`之间的区别。`let`允许我们声明同名的变量，只要它们的作用域不同即可。那么什么是变量的作用域？我们可以将其定义为变量所在的代码片段。

回到`01-let-const`文件，如果在`console.log(i)`语句之前添加`let i = 2`，编辑器将显示如图 2-8 所示的代码。

![](img/600184_1_En_2_Fig8_HTML.jpg)

一个索引 HTML 窗口指示变量`i`的声明。

**图 2-8** 重新声明变量

这种情况很自然，因为`let i = 1`和`let i = 2`这两个语句位于同一个作用域，而循环则决定了不同的作用域。让我们删除这个有问题的语句，让文件保持原样。

你可能已经注意到，当我们对`.ts`文件进行更改时，必须重新编译它以生成新的`.js`文件，并且输出结果会在浏览器中体现。如果你认为应该有某种方法可以自动化这个过程，那么你是对的。

1.  打开控制台，这次输入以下命令：

```
tsc 01-let-const -w
```

唯一的区别是`-w`标志，它告诉`tsc`监视文件中发生的任何更改。例如，VS Code 终端会在该命令之前产生输出（如图 2-9 所示）。

![](img/600184_1_En_2_Fig9_HTML.jpg)

一个 VS Code 终端显示：第一行正在启动监视模式的编译，下一行找到 0 个错误。

**图 2-9** VS Code 终端

我们来测试一下。将以下行添加到`.ts`文件中：

![](img/600184_1_En_2_Fig10_HTML.jpg)

一个控制台输出窗口显示数字 1 和 10，并自动生成`.js`文件。

**图 2-10** 控制台输出

1.  如果我们现在简单地刷新浏览器，将会看到如图 2-10 所示的输出。

```
const START = 10;
console.log(START);
```

我们不必重新编译文件，因为`tsc`正在监视更改并自动生成`js`文件。太棒了。

现在，如果我们在最后一次调用`console`之后添加下面一行，会发生什么？

```
START = 20;
```

好吧，我们会得到如图 2-11 所示的错误。

![](img/600184_1_En_2_Fig11_HTML.jpg)

一个四行代码指示无法分配给`START`，因为它是一个常量。

**图 2-11** 赋值错误

这是合乎逻辑的，因为一个常量（我们使用`const`声明）的值是不应该改变的。

这也是我们不能只写以下代码的原因：

```
const START;
```

任何常量都必须在声明时进行初始化。

与此同时，`tsc`继续监视更改。如何让它停止？只需在终端中使用`Ctrl+C`组合键即可。

以上就是`var`、`let`和`const`之间的区别。在我们开发应用程序时，永远不会使用`var`。现在我们可以继续学习语言的不同的数据类型。

## 数据类型

始终在`typescript`目录下，我们创建一个名为`02-data-types.ts`的文件。正如我们之前提到的，TypeScript 是 JavaScript 的类型化超集。这意味着我们可以定义声明的变量的类型。这一事实使我们能够在程序执行之前检测错误，这是一个巨大的优势。

### 布尔型

布尔型变量可以包含`true`或`false`值。在我们的新文件中，添加以下代码行：

```typescript
let taskCompleted: boolean = false;
```

由于我们已经将`taskCompleted`变量声明为布尔型，如果我们尝试为其分配另一种类型的数据，将会得到如图 2-12 所示的错误。

![](img/600184_1_En_2_Fig12_HTML.jpg)

一个四行代码指示布尔变量，该变量可以是`true`或`false`。

**图 2-12** 赋值错误

### 数字型

与 JavaScript 一样，TypeScript 中的所有数字都是浮点数。添加以下语句：

```typescript
let decimal: number = 6;
let hex: number = 0xf00d;
let binary: number = 0b1010;
let octal: number = 0o744;
```

### 字符串型

字符串基本上是一个字符链。通常，您可以使用它向用户显示消息或任何类型的信息。几乎每种语言都有操作字符串的工具，TypeScript 也不例外。

```typescript
let plan: string = "basic";
```

### 数组型

数组是一组元素。数组中的每个元素都由一个称为索引的位置标识。在 TypeScript 中，数组从 0（零）开始。我们有两种写法。第一种是

```typescript
let statuses: number[] = [0, 10, 20, 30];
```

以及

```typescript
let statuses2: Array<number> = [0, 10, 20, 30];
```

### 任意类型

`any`类型的变量可以包含任何类型的数据。虽然这看起来有些矛盾，但当我们不确定从用户输入或第三方库接收到的特定数据的类型时，这种类型的变量非常有用。

```typescript
let list: any[] = [decimal, plan, taskCompleted];
```

还有其他数据类型，但我们将根据需要开发的应用程序来了解它们。作为参考，以下是完整文件的内容：

```typescript
let taskCompleted: boolean = false;
let decimal: number = 6;
let hex: number = 0xf00d;
let binary: number = 0b1010;
let octal: number = 0o744;
let plan: string = "basic";
let statuses: number[] = [0, 10, 20, 30];
let statuses2: Array<number> = [0, 10, 20, 30];
let list: any[] = [decimal, plan, taskCompleted];
```

现在让我们在`typescript`文件夹中创建一个新目录，命名为`template-strings`。

## 模板字符串

### 操作字符串

现在我们来创建一个名为`app.ts`的文件。设想如下场景：我们有若干变量的声明，希望将它们拼接成一个文本字符串：

```typescript
let firstName = 'Peter';
let lastName = 'Parker';
let age = 18;
let text = firstName + '\n' + lastName + '\n' + age;
```

然后将其发送到控制台：

接下来，我们将生成一个`index.xhtml`文件来测试我们编写的内容：

```html
Template String
```

```typescript
console.log( text );
```

我们已经知道，如果在浏览器中打开这个文件并访问控制台，将会收到错误提示，因为`app.js`文件尚不存在。

当然，我们可以通过以下命令生成`app.js`文件：

```bash
tsc app
```

此外，我们还知道，如果希望每次修改`app.ts`后无需重复执行此命令，可以使用`-w`标志：

```bash
tsc app -w
```

可能产生的一个疑问是：如果存在多个`.ts`文件该怎么办？实际上，可能会有几十个文件。我们是否需要手动编译每一个？幸好不需要。

在终端中执行以下命令（始终位于`template-strings`目录内）：

```bash
tsc -init
```

此命令应当生成了一个`tsconfig.json`文件（图 2-13），这表明我们的目录是一个 TypeScript 项目，并定义了编译器的配置选项。

![资源管理器目录，显示"打开编辑器"、"模板字符串"等多个选项。](img/600184_1_En_2_Fig13_HTML.jpg)

**图 2-13** `tsconfig.json`

这个文件的内容很长，尽管大部分行都是注释，但让我们特别关注其中一行：

```json
"target": "es5",
```

这表示文件将被编译成何种标准，本例中是 ECMAScript 5，这是各浏览器支持最广泛的版本。

现在，在终端中，我们只需输入：

```bash
tsc -w
```

![控制台输出窗口显示结果：第一行 Peter，第二行 Parker，第三行 18。](img/600184_1_En_2_Fig14_HTML.jpg)

**图 2-14** 控制台输出

如果在浏览器中打开`index.xhtml`文件，我们将在控制台中看到输出结果（图 2-14）。

输出结果符合预期。然而，有一种更简洁、更好的方式——使用反引号字符。

让我们修改字符串拼接的那一行，然后写入以下内容：

保存更改并刷新浏览器。输出结果完全相同。

```typescript
let text = `${firstName}
${lastName}
${age}`;
```

`${}`之间的所有内容都将被评估为表达式，这些表达式可以是变量、运算或函数调用。

![输出窗口显示：Hello, World。](img/600184_1_En_2_Fig15_HTML.jpg)

**图 2-15** 控制台输出

通过模板字符串，我们不仅可以呈现普通文本，还可以呈现 HTML 标签。让我们添加以下行：

```typescript
let hi = `Hello
World`;
document.write( hi );
```

刷新浏览器，我们将得到图 2-15 所示的输出。

我们还可以用模板做其他事情。修改文件，添加以下行：

```typescript
let message = `The square root of 2000 is ${ Math.sqrt( 2000 )}`;
console.log( message );
```

如你所见，我们在`${}`中包含了一个函数调用。实际上，这些符号括起来的所有内容都会被评估为表达式。输出结果如图 2-16 所示。

![控制台输出窗口显示：Peter, Parker, 18 and the square root of 2000 is 44.72135。](img/600184_1_En_2_Fig16_HTML.jpg)

**图 2-16** 控制台输出

了解不同的数据类型是重要的一步，但我们还需要一种无需重复代码即可调用一组语句的方法。是时候学习函数了。

## 函数

函数是任何编程语言的基本组成部分。就 JavaScript 而言，函数具有极其重要的地位，因为它们不仅用于描述过程，例如还用于模拟类。

在 TypeScript 中，我们有专门的类，但即便如此，在类内部，方法也只是一个函数，因此其重要性依然巨大。

1.  创建一个名为`functions`的新目录，与`template-strings`目录同级。将该目录初始化为一个 TypeScript 项目。回想一下，命令是`tsc -init`。

2.  现在，让我们创建一个名为`functions.ts`的文件。定义一个计算折扣价格的函数：

```typescript
function calculateDiscount(price) {
  return price * 0.50;
}
```

3.  让我们在控制台中测试这个函数：

```typescript
console.log( calculateDiscount( 25 ) );
```

4.  我们必须添加相应的索引文件：

```html
Functions
```

5.  并且，如我们所知，需要编译该文件：

```bash
tsc -w
```

控制台输出如我们所料（图 2-17）。

![图 2-17](img/600184_1_En_2_Fig17_HTML.jpg)

一个控制台输出窗口显示 12.5。

**图 2-17** 函数

然而，我们的函数还有很多改进空间。观察我们集成开发环境（IDE）中的消息（图 2-18）。

![图 2-18](img/600184_1_En_2_Fig18_HTML.jpg)

一个索引 HTML 窗口提示参数 `price` 隐式具有 `any` 类型。

**图 2-18** 函数

我们没有为 `price` 参数定义类型，因此它具有隐式的 `any` 类型。

6. 让我们首先将类型限制为数值：

```typescript
function calculateDiscount( price: number ) {
  return price * 0.50;
}
```

这不仅仅是一个美观上的细节，因为它可以防止错误。如果我们现在修改函数的调用方式如下：

```typescript
console.log( calculateDiscount( "somevalue" ) );
```

我们将从编译器得到一个清晰的消息（图 2-19）。

![图 2-19](img/600184_1_En_2_Fig19_HTML.jpg)

一个索引 HTML 窗口指示用于计算折扣的函数。

**图 2-19** 赋值错误

让我们把这一行改回原来的样子。

7. 除了定义参数的类型，我们还可以定义函数预期返回的数据类型。在我们的例子中，返回值同样是一个数字：

```typescript
function calculateDiscount( price: number ): number {
  return price * 0.50;
}
```

8. 好多了，但我们仍然有一个问题，相信你们中的很多人都已经注意到了。我们硬性设定了 50% 的折扣。如果应用的折扣能作为另一个参数接收，岂不是更好？我们这就来实现：

```typescript
function calculateDiscount( price: number, discount: number ): number {
  return price * discount;
}
```

完美，但现在函数的调用出现了一个错误（图 2-20）。

![图 2-20](img/600184_1_En_2_Fig20_HTML.jpg)

一个索引 HTML 窗口显示一个弹出菜单，提示未提供折扣参数。

**图 2-20** 函数

9. 定义一个默认折扣值可能是个好主意。我们这就来实现：

```typescript
function calculateDiscount( price: number, discount: number = 0.50 ): number {
  return price * discount;
}
```

现在错误将会消失。让我们尝试添加一个新的函数调用并将其输出到控制台：

```typescript
console.log( calculateDiscount( 25, 0.30 ) );
```

如果我们刷新浏览器，将会看到函数按预期工作（图 2-21）。

![图 2-21](img/600184_1_En_2_Fig21_HTML.jpg)

一个控制台输出窗口显示函数结果，内容为 12.5, 7.5。

**图 2-21** 函数

10. 除了带默认值的参数，我们还可以定义可选参数。定义一个新函数：

```typescript
function displayName( firstName: string, lastName: string, prefix?: string) {
  return (prefix) ? `${prefix} ${firstName} ${lastName}` : `${firstName} ${lastName}`
}
```

11. 并在控制台中显示以下内容：

```typescript
console.log( displayName("Jhon", "Smith", "Dr") );
```

刷新浏览器后，我们得到图 2-22 中的输出。

![图 2-22](img/600184_1_En_2_Fig22_HTML.jpg)

一个控制台输出窗口显示函数结果，内容为 12.5, 7.5 和 Dr Jhon Smith。

**图 2-22** 函数

12. 而下一个调用将省略前缀：

```typescript
console.log( displayName("Jhon", "Smith") );
```

### 箭头函数

为了理解箭头函数，我们先来回顾一些之前的概念。

JavaScript 拥有**头等函数**的特性。也就是说，函数可以像其他参数一样被传递。

例如：

```javascript
setTimeout(function() {
console.log("Hi");
}, 3000);
```

这里有一个函数，它作为参数被传递给了 `setTimeout` 函数。这个没有正式名称的函数被称为**匿名函数**。

ES6 标准引入了一种定义匿名函数的新方式：

```javascript
setTimeout(() => {
console.log("Hi");
}, 3000);
```

考虑到匿名函数体只有一行代码，可以进一步简写为：

```javascript
setTimeout(() => console.log("Hi"), 3000);
```

再看几个例子。我们新建一个名为 `arrow-functions` 的目录，并在其中创建一个 `arrow-functions.ts` 文件。同时，添加相应的 `index.xhtml` 文件。

定义一个简单的函数并赋值给一个变量：

```typescript
let add = function( a: number, b: number ) {
return to + b;
}
```

我们可以写出它的箭头函数版本：

```typescript
let addF = ( a: number, b: number ) => a + b;
```

可以看到，由于只有一行代码，可以省略花括号和关键字 `return`。

以上介绍了箭头函数的第一个优点：它们允许更紧凑的写法。但箭头函数还有一个更重要的用途。

假设有以下代码：

```javascript
let speed = 100;
let car = {
speed: 10
Accelerate: function() {
this.speed + = 10;
console.log( this.speed );
}
}
car.accelerate();
```

编译文件并在浏览器中查看输出，会得到如图 2-23 所示的结果。

![](img/600184_1_En_2_Fig23_HTML.jpg)

一个控制台输出窗口显示了用于 JS 11 的箭头函数。

图 2-23：箭头函数

结果是正确的，但我们再定义一个对象：

```javascript
let car2 = {
speed: 10
Accelerate: function() {
setTimeout( function() {
this.speed + = 10;
console.log( this.speed );
}, 3000)
}
}
```

并调用它：

```javascript
car2.accelerate();
```

现在输出是什么？刷新浏览器，等待定时器的三秒时间，我们将看到如图 2-24 所示的输出。

![](img/600184_1_En_2_Fig24_HTML.jpg)

一个控制台输出窗口显示了用于 JS 11 和 20 的箭头函数。

图 2-24：箭头函数

这次输出的是 `110`，这是错误的。发生了什么？嗯，输出结果的差异与上下文有关。

问题在于，函数中 `this` 的值取决于调用的方式。对于第一个对象，当执行 `car.accelerate()` 调用时，`this` 指向 `car` 对象；这就是调用上下文。

但是在这个例子中：

```javascript
setTimeout( function() {
this.speed + = 10;
console.log( this.speed );
}, 3000)
```

调用上下文不是 `car2` 对象，而是全局对象。在之前我们使用 `let speed = 100` 定义了变量 `speed`，因此输出是 `100`。

我们可以通过使用箭头函数来解决这个问题：

```javascript
let car3 = {
speed: 10
Accelerate: function() {
setTimeout( () => {
this.speed + = 10;
console.log( this.speed );
}, 3000)
}
}
```

然后，如果我们调用 `car3` 的 `accelerate` 方法：

```javascript
car3.accelerate();
```

输出将如图 2-25 所示。

![](img/600184_1_En_2_Fig25_HTML.jpg)

一个控制台输出窗口显示了用于 JS 11、20 和 31 的箭头函数。

图 2-25：箭头函数

我们看到获得的值是正确的。这引出了箭头函数的第二个优点：**箭头函数能正确地捕获 `this` 的上下文。**

如果你想知道，是的，我们也可以不借助箭头函数来解决这个问题，方法如下：

# JavaScript 中的 `this` 与解构

```javascript
let car4 = {
    speed: 10,
    Accelerate: function() {
        let _this = this;
        setTimeout( function() {
            _this.speed += 10;
            console.log( _this.speed );
        }, 3000)
    }
}
car4.accelerate();
```

关键在于下面这一行：

```javascript
let _this = this;
```

在调用匿名函数之前，必须捕获对 `this` 的引用。而箭头函数使这一步骤变得不再必要。

该语言的另一个强大特性是能够将对象属性和数组元素赋值给变量。这个过程称为解构，我们将在下一节中学习。

## 解构对象与数组

解构对象和数组能让我们编写更易读、更易维护的代码。我们先创建一个名为 `destructuring` 的新目录，并在其中添加一个 `destructuring.ts` 文件。我们已经知道如何创建 `index.xhtml` 文件来获取输出结果。

定义一个包含四个属性的对象：

```javascript
let rect = {
    x: 5,
    y: 10,
    width: 20,
    height: 25
};
```

我们可以通过一条语句来访问对象的属性值并将其赋值给变量，如下所示：

```javascript
let {x, y, width, height} = rect;
```

现在我们可以使用这些变量：

```javascript
console.log(x, y, width, height);
```

我们可以在浏览器中看到结果（图 2-26）。

![图 2-26：控制台输出窗口显示了 JS 9 的解构结果。](img/600184_1_En_2_Fig26_HTML.jpg)

请注意，这些变量的名称与对象的属性名一致。如果你想重命名某些变量，可以通过以下方式实现。

首先，注释掉这几行代码：

```javascript
/* let {x, y, width, height} = rect;
console.log (x, y, width, height); */
```

然后添加以下代码行：

```javascript
let {x, y, width: w, height: h} = rect;
console.log( x, y, w, h );
```

输出结果完全相同。

很好，但如果我们想忽略某些值，该怎么办呢？

现在注释掉以下代码行：

```javascript
/* let {x, y, width: w, height: h} = rect;
console.log (x, y, w, h); */
let { x, y, ...remaining } = rect;
console.log( x, y );
console.log( remaining );
```

输出结果如图 2-27 所示。

![图 2-27：控制台输出窗口显示了 JS 24 和 25 的解构结果。](img/600184_1_En_2_Fig27_HTML.jpg)

解构也可以用于接收参数时：

```javascript
let person = {
    firstName: "George",
    lastName: "Martin",
    prefix: "Dr"
}
function sayHi({ firstName, lastName, prefix }) {
    return `${prefix} ${firstName} ${lastName}`;
}
console.log( sayHi(person) );
```

我们会看到图 2-28 所示的输出结果。

![图 2-28：控制台输出窗口显示了 JS 24、25 和 35 的解构结果。](img/600184_1_En_2_Fig28_HTML.jpg)

解构也可以用于数组。添加以下代码行：

```javascript
let [p, q] = [ 3, 4 ];
```

在控制台中显示这些值：

```javascript
console.log( p, q );
```

数组解构的一个应用示例是解决交换两个变量值的问题，而无需使用第三个变量：

```javascript
[p, q] = [q, p];
```

如果我们再次在控制台中输出 `p` 和 `q`，我们会发现它们的值已经被交换了，如图 2-29 所示。

![图 2-29：控制台输出窗口显示了 JS 25、26、36、38 和 40 的解构结果。](img/600184_1_En_2_Fig29_HTML.jpg)

在本节结束之前，我为您提供该文件的完整代码：

```javascript
let rect = {
    x: 5,
    y: 10,
    width: 20,
    height: 25
};
/* let {x, y, width, height} = rect;
console.log (x, y, width, height); */
/* let {x, y, width: w, height: h} = rect;
console.log (x, y, w, h); */
let { x, y, ...remaining } = rect;
console.log( x, y );
console.log( remaining );
let person = {
    firstName: "George",
    lastName: "Martin",
    prefix: "Dr"
}
function sayHi({ firstName, lastName, prefix }) {
    return `${prefix} ${firstName} ${lastName}`;
}
console.log( sayHi(person) );
let [p, q] = [ 3, 4 ];
console.log( p, q );
[p, q] = [q, p];
console.log( p, q );
```

现在，我们将进入一个对产品质量有重要影响的概念，尤其是在多人参与的复杂应用开发中。这个概念就是**接口**。

## 接口

接口不仅在 TypeScript 中，在许多编程语言中都扮演着非常重要的角色。将接口视为一种**契约**是一种很有用的理解方式。这个契约允许我们定义一种数据类型并为其命名。所有声明为该类型的变量都必须实现该接口，也就是说，它们必须呈现接口中所定义的结构。

让我们来看一个例子。我们的新目录将命名为 `interfaces`。在该目录中，我们将创建文件 `interfaces.ts` 和 `index.xhtml`。

定义以下接口：

```typescript
interface Employee {
    firstName: string,
    lastName: string,
    birthDate: Date
}
```

这就是我们的契约。任何 `Employee` 类型的变量都必须为 `firstName`、`lastName` 和 `birthDate` 提供值。

接下来，我们定义一个简单的函数：

```typescript
function displayFullName( emp: Employee ) {
    return `${ emp.firstName } ${ emp.lastName }`;
}
```

非常有趣的一点是，通过将参数 `emp` 定义为 `Employee` 类型，我们将获得 IDE 的智能提示（图 2-30）。

![图 2-30：一个窗口显示了一组与接口 `Employee` 相关的代码。它正在返回雇员的名字。](img/600184_1_En_2_Fig30_HTML.jpg)

如果我们现在尝试声明一个缺少接口中任何属性的 `Employee` 变量，就会发生如图 2-31 所示的错误。

![图 2-31：一个窗口在一组代码上方显示了一个弹出菜单。该弹出菜单指出变量 `birthDate` 在类型中缺失。](img/600184_1_En_2_Fig31_HTML.jpg)

修正该错误：

```typescript
let emp1: Employee = {
    firstName: "John",
    lastName: "Smith",
    birthDate: new Date('1975-08-21')
}
```

现在调用该函数并通过控制台显示结果：

```typescript
console.log( displayFullName( emp1 ) );
```

照例，让我们编译项目并在浏览器中观察结果（图 2-32）。

![图 2-32：控制台输出窗口显示：John Smith。](img/600184_1_En_2_Fig32_HTML.jpg)

面向对象编程是一种在绝大多数项目中都存在的编程范式。它处理的是对现实世界问题进行建模的对象。对象的定义被称为**类**，这将是下一节的主题。

## 类

TypeScript 是一种面向对象的语言。对于那些有过面向对象编程工作经验的读者来说，这里将要介绍的概念会显得非常自然且易于理解。

如果你之前没有接触过面向对象编程，那么可能需要多花些功夫。但别担心，我们将一步步地学习。

## 什么是类？

我们可以把类看作是构建对象的蓝图。类包含了所有属于该类的对象必须拥有的属性和行为的描述。

例如，我们来思考一个 `Person` 类。一般而言，一个人会有名字、姓氏和一定年龄。我们这里讨论的是人的一般属性。从这个描述中创建出来的对象将拥有这些属性的具体值。此外，一个人还可以拥有称之为“打招呼”的行为。

在面向对象编程语言中，我们称属性为`属性`，称行为为`方法`。

现在，我们直接进入代码部分。

首先，我们的新目录将被命名为 `classes`。我们将其初始化为一个 TypeScript 项目，并创建一个文件 `classes.ts` 和一个调用编译后文件的 `index.xhtml`。

在我们的 `classes.ts` 文件中，写入以下内容：

```typescript
class Person {
firstName: string;
lastName: string;
birthDate: Date;
constructor(firstName: string, lastName: string, birthDate: Date) {
this.firstName = firstName;
this.lastName = lastName;
this.birthDate = birthDate;
}
}
```

我们的类名为 `Person`。约定俗成，类名的首字母要大写。

接着，我们列出了一个人必须拥有的属性列表：

```typescript
firstName: string;
lastName: string;
birthDate: Date;
```

其中两个属于 `string` 类型，一个是 `Date` 类型。我们只是指定了属性的名称和类型，但并未明确指定它们所允许的访问类型。对于属性和方法，访问类型都可以定义为 `public`、`private` 或 `protected`。

由于没有指定上述属性的访问类型，它们会被隐式地视为 `public` 类型。

但这些访问类型究竟是什么意思？我们很快就会看到。

现在，我们来介绍第一个方法：

```typescript
constructor(firstName: string, lastName: string, birthDate: Date) {
this.firstName = firstName;
this.lastName = lastName;
this.birthDate = birthDate;
}
```

这个方法有一个特殊的名称。它是类的构造函数，是一个在创建 `Person` 类型对象时被调用的方法。创建对象的过程被称为实例化。

正如我们所见，它类似于我们在相应章节中见过的函数；因此，它可以有必选参数、带默认值的参数以及可选参数。唯一的区别是这个函数是在类的上下文中定义的。

考虑这行代码：

```typescript
this.firstName = firstName;
```

在这行代码中，我们将 `firstName` 参数的值赋给了 `firstName` 属性。

`this` 关键字将指向在对象创建过程中获取的对象实例。也就是说，如果我们创建一个名为 `person1` 的 `Person` 类型对象，那么 `this` 就是 `person1` 的同义词。

现在，让我们实例化第一个对象：

```typescript
let person1 = new Person("George", "Martin", new Date("2019-08-03"));
```

现在，我们有了一个名为 `person1` 的对象。它实际上做不了什么，但它可以让我们进行一些尝试。让我们向控制台输出一些信息：

```typescript
console.log( person1.firstName );
```

现在，使用 `tsc -w` 编译项目，以便实时监控更改。我们可以在图 2-33 中看到输出。

![](img/600184_1_En_2_Fig33_HTML.jpg)

一个控制台输出窗口显示 classes j s 11 输出 George。

图 2-33

类

很好。我们可以从类的外部直接访问 `person1` 对象的 `firstName` 属性的值，因为正如我们之前所提到的，这个属性和其他属性的访问类型都是 `public`。

但这可能会导致一些意想不到的后果。让我们添加以下两行代码：

```typescript
person1.firstName = "Brandon";
console.log( person1.firstName );
```

如果我们刷新浏览器，会得到图 2-34 中的输出。

![](img/600184_1_En_2_Fig34_HTML.jpg)

一个控制台输出窗口显示 classes j s 11 输出 George，以及 classes j s 13 输出 Brandon。

图 2-34

类

我们从外部更改了对象的属性值。为什么这是个坏主意？因为它违反了封装和信息隐藏的原则。

不过多深入细节，信息隐藏原则告诉我们，类的用户只能访问他需要的内容。你不应该知道属于该类的对象是如何组织数据和实现其方法的。你只应该知道调用哪些方法可以获得特定的行为。

通过隐藏实现细节，对象的完整性得以保证。这一点至关重要。假设我们有一个名为 `Account` 的类，代表银行中某个客户的账户。在这个类中，我们有一个名为 `balance` 的属性。

要更改账户余额，必须要有能确保该修改已获授权并正确执行的程序。允许通过像 `account1.balance = ...` 这样简单的方式来修改该属性的值，这将是不堪设想的。

我们将对属性的定义进行如下修改：

```typescript
private firstName: string;
private lastName: string;
private birthDate: Date;
```

现在，我们在 IDE 中看到了一系列错误（图 2-35）。

![](img/600184_1_En_2_Fig35_HTML.jpg)

一个窗口在一组代码上方显示了一个弹出菜单。该弹出菜单指出，属性 firstName 是私有的，只能在类 Person 内部访问。

图 2-35

可见性错误

并且，如果我们使用集成控制台（图 2-36）。

![](img/600184_1_En_2_Fig36_HTML.jpg)

一个终端窗口显示了三个相同的错误。错误是，属性 firstName 是私有的，只能在类 Person 内部访问。

图 2-36

控制台错误

既然属性现在是私有的，我们就不能直接读取或更改它们的值了。那么，我们该如何操作呢？答案是，通过称为访问器的特殊方法。

```typescript
getFirstName(): string {
return this.firstName;
}
getLastName(): string {
return this.lastName;
}
getBirthDate(): Date {
return this.birthDate;
}
```

我们有三个允许读取属性值的方法。对于如此简单的事情来说，这似乎有些繁琐，但请考虑到，这些方法的逻辑可能会复杂得多，例如，只有在授权用户请求时才返回一个值。

现在，我们可以将这一行代码：

```typescript
console.log( person1.firstName );
```

替换为：

```typescript
console.log( person1.getFirstName() );
```

不过，虽然不常见，但可能存在名字或姓氏需要更改的情况，因此我们将添加两个允许我们执行此操作的方法：

```typescript
setFirstName( firstName: string ) {
this.firstName = firstName;
}
setLastName( lastName: string ) {
this.lastName = lastName;
}
```

现在，我们可以将这一行代码：

```typescript
person1.firstName = "Brandon";
```

替换为：

```typescript
person1.setFirstName("Brandon");
```

当然，最后一行代码也必须修改为：

```typescript
console.log( person1.getFirstName() );
```

现在，所有的错误都消失了。同样，这些新方法的逻辑可能会复杂得多，在修改值之前需要进行各种检查。

为了确保无误，以下是到目前为止我们文件的完整代码：

# TypeScript类与继承

```typescript
class Person {
private firstName: string;
private lastName: string;
private birthDate: Date;
constructor(firstName: string, lastName: string, birthDate: Date) {
this.firstName = firstName;
this.lastName = lastName;
this.birthDate = birthDate;
}
getFirstName(): string {
return this.firstName;
}
getLastName(): string {
return this.lastName;
}
getBirthDate(): Date {
return this.birthDate;
}
setFirstName( firstName: string ) {
this.firstName = firstName;
}
setLastName( lastName: string ) {
this.lastName = lastName;
}
}
let person1 = new Person("George", "Martin", new Date("2019-08-03"));
console.log( person1.getFirstName() );
person1.setFirstName("Brandon");
console.log( person1.getFirstName() );
```

你可以在 GitHub 仓库的以下文件中找到这段代码：

类 `Person`

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-02/01-classes-01.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-02/01-classes-01.ts)

### 继承

与大多数面向对象语言一样，我们可以定义继承自其他类的类。例如，设想一个继承自 `Person` 类的 `Employee` 类。为了表达这种关系，我们使用关键字 `extends`：

```typescript
class Employee extends Person {
}
```

这几行代码让我们定义了一个扩展 `Person` 类的 `Employee` 类。因此，它继承了所有方法（包括构造函数）和属性。因此，我们可以编写：

```typescript
let emp1 = new Employee( "Mary Jane", "Watson", new Date("1965-06-01") );
```

但是，声明一个继承自另一个类的类，其目的恰恰是为了扩展功能。而我们还尚未进行任何扩展。让我们按以下方式修改类的定义：

```typescript
class Employee extends Person {
private department: string = "";
setDepartment( department: string ) {
this.department = department;
}
getDepartment(): string {
return this.department;
}
}
```

我们新增了一个 `string` 类型的属性来存储员工的部门。我们用一个空字符串初始化这个变量。可以看到，在类的定义中并没有构造函数。这是因为，正如我们提到的，新类继承了父类的属性和方法。

但完全有可能重写父类的一些或全部方法，例如构造函数：

```typescript
constructor(
firstName: string,
lastName: string,
birthDate: Date,
department: string ) {
super(firstName, lastName, birthDate);
this.department = department;
}
```

构造函数接收父类所需的三个参数，外加一个对应于部门的新参数。在下面这行代码中：

```typescript
super(firstName, lastName, birthDate);
```

调用了父类 (`Person`) 的构造函数。然后，我们有以下代码行将值赋给部门：

```typescript
this.department = department;
```

但是，现在会出现一个错误，如图 2-37 所示。

![](img/600184_1_En_2_Fig37_HTML.jpg)

一个弹出菜单提示未提供 `department` 参数。

**图 2-37** 参数错误

这是因为构造函数期望第四个参数（部门），而我们没有赋值。

但假设我们有这样一种情况：我们希望建模一个员工可以在尚未分配部门的情况下入职。为了反映这种情况，我们可以将这个第四参数定义为可选的。我们已经学过如何操作，即在参数名称旁边使用问号。修改后的构造函数如下：

```typescript
constructor(
firstName: string,
lastName: string,
birthDate: Date,
department?: string ) {
super(firstName, lastName, birthDate);
if ( department ) this.department = department;
}
```

这是一个简单而清晰的代码。为安全起见，以下是我们的完整代码：

```typescript
class Person {
private firstName: string;
private lastName: string;
private birthDate: Date;
constructor(firstName: string, lastName: string, birthDate: Date) {
this.firstName = firstName;
this.lastName = lastName;
this.birthDate = birthDate;
}
getFirstName(): string {
return this.firstName;
}
getLastName(): string {
return this.lastName;
}
getBirthDate(): Date {
return this.birthDate;
}
setFirstName( firstName: string ) {
this.firstName = firstName;
}
setLastName( lastName: string ) {
this.lastName = lastName;
}
}
let person1 = new Person("George", "Martin", new Date("2019-08-03"));
console.log( person1.getFirstName() );
person1.setFirstName("Brandon");
console.log( person1.getFirstName() );
class Employee extends Person {
private department: string = "";
constructor(
firstName: string,
lastName: string,
birthDate: Date,
department?: string ) {
super(firstName, lastName, birthDate);
if ( department ) this.department = department;
}
setDepartment( department: string ) {
this.department = department;
}
getDepartment(): string {
return this.department;
}
}
let emp1 = new Employee( "Mary Jane", "Watson", new Date("1965-06-01") );
```

以下是相应的文件：

类 `Person`

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-02/02-classes-02.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-02/02-classes-02.ts)

最后，我们举例说明在`Person`类中将属性`firstName`、`lastName`和`birthDate`定义为`private`的一个后果。让我们在子类`Employee`中添加以下方法：

```typescript
sayFullName() {
return `${ this.firstName } ${ this.lastName }`;
}
```

从表面上看，一切正常。然而，我们的 IDE 会显示图 2-38 中所示的错误。

![](img/600184_1_En_2_Fig38_HTML.jpg)

弹出菜单指示属性`firstName`是私有的，并且只能在类`Person`内部访问。

**图 2-38** 可见性错误

私有属性只能由类自身的方法访问。如果我们想正确地重写该方法，应该如下所示：

```typescript
sayFullName() {
return `${ this.getFirstName() } ${ this.getLastName() }`;
}
```

另一种选择是使用声明为`protected`的属性。

与可以从任何程序访问的`public`属性，以及只能由定义它们的类的实例访问的`private`属性不同，`protected`属性可以被类的实例方法和所有派生类对象的方法访问。

我们来看一个例子。

我们将创建一个名为`classes2.ts`的新文件。在这个文件中，我们将定义以下类：

```typescript
class Vehicle {
protected brand: string = "";
protected color: string;
protected wheels: number;
constructor( wheels: number, color: string ) {
this.colour = color;
this.wheels = wheels;
}
setColor( color: string ) {
this.colour = color;
}
getColor(): string {
return this.color;
}
}
```

`brand`属性有一个默认值；因此，在构造函数中不强制为其赋值。所有属性都是`protected`的。

现在我们来定义一个继承自它的类：

```typescript
class Automobil extends Vehicle {
constructor( color: string, brand: string) {
super( 4, color );
this.brand = brand;
}
}
```

由于`brand`属性是`protected`的，我们可以在构造函数中为其赋值。但现在让我们将`brand`的类型从`protected`改为`private`，我们将得到图 2-39 中所示的错误。

![](img/600184_1_En_2_Fig39_HTML.jpg)

一个弹出菜单指示属性`brand`是私有的，并且只能在类`Vehicle`内部访问。

**图 2-39** 可见性错误

好了，让我们将`brand`属性从`private`改回`protected`以消除错误。

定义好我们的类之后，我们可以完美地创建两个类的实例：

```typescript
let v1 = new Vehicle( 2, "white");
let a1 = new Automobil( "red", "porsche" );
```

然而，我们可能会质疑，能够实例化（即创建对象）通用类`Vehicle`是否真的合乎逻辑。有时，定义可以扩展但不能直接实例化的类是方便或必要的。因此，我们引入了抽象类的概念。

## 抽象类

到目前为止，`classes2.ts`的完整内容如下：

```typescript
class Vehicle {
protected brand: string = "";
protected color: string;
protected wheels: number;
constructor( wheels: number, color: string ) {
this.colour = color;
this.wheels = wheels;
}
setColor( color: string ) {
this.colour = color;
}
getColor(): string {
return this.color;
}
}
class Automobil extends Vehicle {
constructor( color: string, brand: string) {
super( 4, color );
this.brand = brand;
}
}
let v1 = new Vehicle( 2, "white");
let a1 = new Automobil( "red", "porsche" );
```

为了确保万无一失，这里是对应的文件：

类

[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-02/03-classes-03.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-02/03-classes-03.ts)

我们将按以下方式修改基类的定义：

```typescript
abstract class Vehicle {...
```

我们现在确认无法实例化`Vehicle`类的对象（图 2-40）。让我们删除冲突的代码行。

![](img/600184_1_En_2_Fig40_HTML.jpg)

一个弹出菜单指示无法创建抽象类的实例。

**图 2-40** 抽象类

## 类与接口

之前，我们介绍了接口。我们将接口定义为保证某些规则得到遵守的契约。例如，当时我们定义了以下接口：

```typescript
interface employee {
firstName: string,
lastName: string,
birthDate: Date
}
```

那时，我们将接口用作变量定义中的类型，例如：

```typescript
let emp1: employee = {
firstName: "John",
lastName: "Smith",
birthDate: new Date('1975-08-21')
}
```

但接口可以做更多的事情。

在创建复杂软件架构时，定义由类实现的接口极其有用，从而可以实现一致的设计，尤其是在团队协作时。让我们来看一个例子。

让我们创建一个名为`classes3.ts`的新文件，内容如下：

```typescript
interface Animal {
name: string;
family: string;
}
```

这是一个极其简单的接口，只有两个属性。但除了属性之外，我们还可以拥有方法声明：

```typescript
interface Animal {
name: string;
family: string;
makeSound(): string;
}
```

请注意以下内容：我们有方法名称`makeSound`，后面跟着返回值的类型，然后是一个分号。该方法没有方法体。这就是它与抽象类的区别。接口只能声明方法，而不能实现它们。

现在我们声明一个实现该接口的类。接口是被实现的，而不是被扩展的：

```typescript
class Dog implements Animal {
}
```

然而，我们的类会报错，如图 2-41 所示。

![](img/600184_1_En_2_Fig41_HTML.jpg)

一个弹出菜单指示类`Dog`错误地实现了接口`Animal`。

**图 2-41** 实现错误

这是因为，正如我们所说，接口是一个契约，如果`Dog`类想要实现`Animal`接口，它必须遵守契约。让我们修复这个问题：

```typescript
class Dog implements Animal {
name: string;
family: string = "canidae";
constructor( name: string ) {
this.yam = name;
}
makeSound(): string {
return 'Woof';
}
}
```

现在`Dog`类正确地实现了该接口。我们可以开始理解接口的强大之处了。程序员可以定义接口，这样就能保证实现它的类保持一致。

在许多应用程序中，我们必须等待服务器响应。这意味着我们必须处理异步过程，同时不降低用户体验。幸运的是，Promise 可以帮我们解决这个问题，这也是我们下一节的主题。

## 承诺（Promises）

`Promises` 的引入是为了处理异步进程。但为了理解其价值，我们先来看另一种处理异步进程的方式：回调函数。

# Promise

1. 创建一个名为 `promises` 的新目录，并在其中创建 `promises.ts` 文件。与往常一样，初始化项目并创建对应的 `index.xhtml` 文件。异步进程是一种不确定的进程，也就是说，我们无法确切知道它何时结束。例如，假设我们正在访问一个应返回数据的 API。

2. 我们需要在数据返回时进行操作，但与此同时，等待期间不能冻结用户界面。来看一个小例子。添加以下内容：

```typescript
function asyncTask(callback: any) {
  setTimeout(() => {
    console.log("异步任务调用回调");
    callback();
  }, 3000);
}
asyncTask(() => console.log("回调被调用"));
```

首先，我们有一个名为 `asyncTask` 的函数。该函数模拟了一个异步进程，此处使用了 `setTimeout` 函数。`asyncTask` 函数接收一个参数，这个参数就是异步进程结束时我们希望执行的函数。

![图 2-42](img/600184_1_En_2_Fig42_HTML.jpg)
`图 2-42` 异步调用

3. 在浏览器中打开 `index.xhtml` 文件，三秒后将得到如图 `2-42` 所示的输出。

到目前为止一切顺利。但我们必须意识到，在实际场景中，异步进程可能遇到各种错误。如果异步进程发生错误，那么回调函数将永远不会被调用。

## 基本概念

1. 承诺的最简单形式如下：

```typescript
let asyncTask2 = new Promise( ( resolve, reject) => {
})
```

两个参数 `resolve` 和 `reject` 可以按需命名，但按惯例通常这样称呼。`resolve` 和 `reject` 实际上是两个函数。当异步进程完成时，会调用 `resolve()`；如果发生错误，则会调用 `reject`。

2. 来看承诺的完整版本：

```typescript
let asyncTask2 = new Promise( ( resolve, reject) => {
  setTimeout( ()=>{
    console.log("解决承诺");
    // 一切顺利
    resolve();
    // 出现问题
    // reject();
  }, 3000 )
})
```

3. 以及对该函数的调用：

```typescript
asyncTask2.then(
  function() {
    console.log("承诺已解决");
  },
  function() {
    console.error("出现问题");
  }
)
```

现在输出结果如图 `2-43` 所示。

![图 2-43](img/600184_1_En_2_Fig43_HTML.jpg)
`图 2-43` 承诺（Promises）

![图 2-44](img/600184_1_En_2_Fig44_HTML.jpg)
`图 2-44` 承诺错误

4. 如果我们注释掉 `resolve()` 行，并取消注释 `reject()` 行，将看到图 `2-44` 所示的输出。

至此，可能还不太清楚承诺相比回调的优势所在。其中一点是，承诺可以链式调用。假设我们有三个异步方法：第一个方法完成后必须调用第二个，第二个完成后调用第三个。我们来看如何通过承诺链式调用来解决这个问题。

## 链式调用

1. 创建一个新文件 `promises2.ts`，并添加以下代码：

```typescript
let firstMethod = function() {
  let promise = new Promise(function(resolve, reject){
    setTimeout(function() {
      console.log('第一个方法完成');
      resolve({data: '123'});
    }, 2000);
  });
  return promise;
};
let secondMethod = function(someStuff) {
  let promise = new Promise(function(resolve, reject){
    setTimeout(function() {
      console.log('第二个方法完成');
      resolve({newData: someStuff.data + ' 更多数据'});
    }, 2000);
  });
  return promise;
};
let thirdMethod = function(someStuff) {
  let promise = new Promise(function(resolve, reject){
    setTimeout(function() {
      console.log('第三个方法完成');
      resolve({result: someStuff.newData + ' 甚至更多数据'});
    }, 3000);
  });
  return promise;
};
firstMethod()
  .then(secondMethod)
  .then(thirdMethod)
  .then(
    (res: any) => console.log( res )
  )
```

文件地址：[`https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-02/04-promises2.ts`](https://github.com/Apress/The-Beginning-Angular-by-Victor-Hugo-Garcia/blob/main/Chapter-02/04-promises2.ts)

如果我们通过 `tsc -w` 让编译器监视文件变化，并在初始化项目时使用了 `tsc -init`，则应该会自动生成 `promises2.js` 文件。我们只需更改 `index.xhtml` 中的引用，包含该文件即可。

接下来分析代码内容。每个方法都返回一个承诺。该承诺包含一个未来结果，当异步进程结束时，执行 `resolve` 即可获得该结果。我们分析一下链式调用：

```typescript
firstMethod()
  .then(secondMethod)
  .then(thirdMethod)
  .then(
    (res: any) => console.log( res )
  )
```

通过调用 `firstMethod.then`，我们订阅了该方法返回的承诺。此时，我们也可以直接使用承诺返回的结果，例如：

```typescript
firstMethod()
  .then(
    (res: any) => console.log( res )
  )
```

在这种情况下，我们将得到图 `2-45` 所示的输出。

![图 2-45](img/600184_1_En_2_Fig45_HTML.jpg)
`图 2-45` 链式调用

然而，此处收到的输出被直接传递给了第二个方法：

```typescript
firstMethod()
  .then(secondMethod)
```

然后我们再次使用 `then` 订阅承诺。这次输出被依次传递给第三个方法，我们再次订阅。当第三个输出获取完成后，我们终于可以使用最终结果。在浏览器中运行 `index.xhtml` 文件，观察每个方法依次完成，直到最后一个方法，我们才能获得完整的数据（图 `2-46`）。

![图 2-46](img/600184_1_En_2_Fig46_HTML.jpg)
`图 2-46` 链式方法

正如我们后续开始在 Angular 中定义类时会看到的，这些类大量使用了一种称为装饰器的注解。我们将在下一节中学习相关内容。

# 装饰器

装饰器是可添加到类、方法、接口、属性或参数声明上的注解。装饰器的目的是在不修改现有代码本身的情况下，为其添加额外的功能。

我们来看一个例子。我们的新目录将命名为 `decorators`，并在其中创建一个 `decorators.ts` 文件。

编写如下代码：

```typescript
function log( constructor: Function ) {
  console.log( "Constructor log" );
}
@log
class Test {
  constructor() {}
}
```

编译器将给出如图 `2-47` 所示的错误。

![](img/600184_1_En_2_Fig47_HTML.jpg)
`图 2-47` 装饰器

弹出菜单提示，对装饰器的实验性支持是一个未来版本可能发生变更的功能。要解决此问题，我们必须在 `tsconfig.json` 中取消下面这行的注释：

```json
,"experimentalDecorators": true,
```

完成此操作后，我们就可以编译项目了。在控制台中，我们可以观察到如图 `2-48` 所示的输出。

![](img/600184_1_En_2_Fig48_HTML.jpg)
`图 2-48` 类装饰器

控制台输出窗口显示：`Constructor log`。

除了类装饰器，我们还可以拥有方法装饰器。按如下方式修改文件：

```
function log( constructor: Function ) {
console.log( "Constructor log" );
}
function authorize(target: Object,
propertyKey: string,
descriptor: TypedPropertyDescriptor): any {
console.log('target:', target);
console.log('propertyKey:', propertyKey);
console.log('descriptor:', descriptor);
// 保存对原始方法的引用
let originalMethod = descriptor.value;
descriptor.value = function (...args: any[]) {
// 前置操作
console.log('New method..');
console.log('The method args are: ' + JSON.stringify(args));
// 执行并存储结果
let result = originalMethod.apply(this, args);
// 后置操作
console.log('The return value is: ' + result);
// 返回原始方法的结果
return result;
};
return descriptor;
}
@log
class Test {
constructor() {}
@authorize
hello( name: string ): string {
return "Hello " + name;
}
}
let t = new Test();
t.hello("Victor");
```

`@authorize` 是一个更复杂的装饰器。如前所述，装饰器的目标是赋予新的属性和行为。在这个例子中，我们为 `hello` 方法添加了功能。但装饰器还有哪些用途呢？想想检查与验证之类的任务。装饰器通常会被放在独立的文件中，并在需要的地方导入。因此，对功能所需的修改将在这些文件中进行，并会反映到所有使用装饰器的地方。

## 小结

本章内容可能有点多，但我希望它既有趣又有用。我们学习了 TypeScript 的基础知识：数据类型、`let` 和 `const`、函数、箭头函数、类以及接口。虽然说实话我们只触及了表层，但所学的内容已经足以开发本书中的应用程序了。

如果你已经能够完成练习，那么可以继续学习下一章了。接下来会有新的、令人兴奋的章节。加油！

## 问答环节

### 问题

1.  全局安装 TypeScript 的命令是什么？

2.  TypeScript 的基本数据类型有哪些？

3.  如何定义接口？

4.  如何定义类？

5.  如何从子类调用父类的构造函数？

6.  promise 的基本形式是什么？

7.  什么是装饰器？

### 答案

1.  `npm install -g typescript`

2.  `number`、`string`、`boolean`、`null`、`undefined`

3.  `interface x { }`

4.  `class X { }`

5.  `super`

6.  `let prom = new Promise( ( resolve, reject) => { } )`

7.  可添加到类、方法、接口、属性或参数声明上以增加功能的注解