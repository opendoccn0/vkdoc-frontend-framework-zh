# 使用 Spread 语法、Modules 和数组操作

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
