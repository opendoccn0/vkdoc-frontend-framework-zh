# 第一部分：核心概念

## 1. TypeScript 快速入门

你很可能需要向同事介绍 TypeScript。以下是具体的介绍方法。

在日常工作中，领导要求我向一群经验丰富的软件开发者介绍 TypeScript、Angular 和 Node。这些人大多属于**高级**或更高级别，其中几位的工作年限甚至超过了我。尽管他们累计拥有超过 200 年的开发经验，但从未使用过这些技术。本章就是我向他们展示的内容：面向经验丰富的开发者的 TypeScript 入门指南。

### TypeScript 演练场

为了帮助你更好地理解即将看到的概念，建议在浏览器中打开[`www.typescriptlang.org/play/`](http://www.typescriptlang.org/play/)。该网站允许你在一个文本区域输入 TypeScript 代码，并立即看到对应的 JavaScript 代码。同时，当 TypeScript 出现错误时，它还会提供有用的反馈信息。我发现这在理解 TypeScript 转译过程中发生了什么时非常方便。

##### 类型！

关于 TypeScript，首先要了解的是——惊喜吧——它是有类型的。它支持你预期中的基本类型，例如字符串和数字。你可以像最上面的示例那样显式地指定类型。或者，你也可以省略类型，直接提供一个值。如果你为变量提供了值，TypeScript 会自动推断其类型。

```
// 显式类型声明
let isDone: boolean = false;
let decimal: number = 6;
let hex: number = 0xf00d;
let binary: number = 0b1010;
let octal: number = 0o744;
// 隐式类型声明
let isDone = false;
let decimal = 6;
let hex = 0xf00d;
let binary = 0b1010;
let octal = 0o744;
```

但是，不要被误导。类型推断仍然意味着变量拥有类型；你只是不需要手动设置它而已。试图将一个数字赋值给一个字符串变量仍然会报错。

##### 字符串

TypeScript 支持字符串。你可以使用单引号或双引号来表示字符串常量，但应保持风格一致。许多团队倾向于其中一种方式，并使用工具来强制执行这一偏好。

第三种引号是反引号，用于创建模板字符串。下面代码中的 `sentence` 变量是一个三行字符串——没错，模板字符串可以包含换行符。`${ }` 内部的表达式会被求值，并将结果值替换整个 `${ }` 结构。

```
let color: string = 'red';
let fullName = "Bob Bobbington";
let age = 37;
let sentence = `Hello, my name is ${ fullName }.
I'll be ${ age + 1 } years old next month.`;
console.log(sentence);
// 输出:
"Hello, my name is Bob Bobbington.
I'll be 38 years old next month."
```

有趣的是，模板字符串在现代 JavaScript 中的表示方式是一样的！在使用更早版本的 JavaScript 时，它会被转换成一个传统的字符串赋值，并带有预期的拼接操作。

##### 数组

TypeScript 支持数组。这里我们创建了一个数字数组的列表，类型后面跟的方括号表明了这一点。当然，这并非必要，因为等号右侧的值已经清楚地表明它是一个数字数组。大多数情况下，你只需要在未同时提供值时显式设置类型。

```
let list: number[] = [1, 2, 3];
let list = [1, 2, 3];
```

##### 枚举

枚举（`Enum`）允许你定义一组人类可读的值，这些值代表了变量可以包含的仅有的合法值。在这个例子中，我定义了一个名为 `Color` 的枚举，它包含三个值：`Red`、`Green` 和 `Blue`。该类型的常量或变量只允许取这三个值中的一个。如你所见，要使用赋值操作右侧的值，你需要指定枚举名，后面跟一个点，然后是枚举值。尝试设置一个不存在的值会导致错误。

```
enum Color {
Red,
Green,
Blue,
}
const green: Color = Color.Green;
const purple = Color.Purple; // 错误！
```



##### 字符串字面量类型

TypeScript 中的字符串字面量类型允许你指定一个类型，该类型只能包含一组特定的字符串值。这提供了一种定义类型的方法，使其只能是几个不同字符串中的某一个。这类似于枚举，但用于字符串。语法很简单：你定义一个类型，使其等于一个或多个由竖线（`|`）分隔的字符串字面量。

当你希望确保一个变量或函数参数只接受某些特定的字符串值时，这种结构就非常有用。通过在编译时捕获潜在错误，这有助于编写更安全的代码。你可以将其视为创建了一种用于字符串的枚举类型，确保值来自指定列表。

考虑这个例子，我们有一个`Fruit`类型，它可以是`"Apple"`、`"Banana"`或`"Cherry"`。尝试将一个其他字符串值赋给`Fruit`类型的变量会导致 TypeScript 错误。

```
type Fruit = "Apple" | "Banana" | "Cherry";
let myFruit: Fruit;
myFruit = "Apple"; // 这是有效的
myFruit = "Banana"; // 这也是有效的
myFruit = "Pear"; // 错误！'Pear' 不能赋值给类型 'Fruit'
```

同样，我们可以使用字符串字面量类型来限制函数接受的参数：

```
type Direction = "Up" | "Down" | "Left" | "Right";
function move(direction: Direction) {
// 函数体
}
move("Up"); // 这是有效的
move("Down"); // 这也是有效的
move("North"); // 错误！类型为 '"North"' 的参数不能赋值给类型 'Direction' 的参数
```

在这个例子中，`move`函数只接受`"Up"`、`"Down"`、`"Left"`或`"Right"`作为有效的方向。尝试调用`move("North")`会导致 TypeScript 错误，因为“North”不是有效的`Direction`。这通过确保只传递期望的值，有助于创建更健壮、更不易出错的代码。

字符串字面量类型和枚举有一些相似之处，它们都将变量可能的值限制在一个预定义的集合内。然而，它们也有一些关键区别。对于枚举，其值是数字的（除非你手动为枚举成员分配字符串值），而对于字符串字面量类型，其值当然是字符串。这种差异在实际值很重要的情况下变得显著，例如当值用于比较或显示给用户时。

例如，在 Angular 模板中，字符串字面量类型可能比枚举更方便。这是因为 Angular 模板本质上是 HTML 块，是一种基于文本的格式。当你在 Angular 模板中将一个属性绑定到枚举值时，会使用底层的数值，这通常不是你想要的。另一方面，当你绑定到字符串字面量类型时，会使用字符串值，这在像 HTML 这样的基于文本的上下文中通常更有用。

例如，考虑一个显示状态消息的组件。如果我们使用枚举来表示状态，就需要创建一个从枚举值到对应状态消息的映射。但使用字符串字面量类型，我们可以直接在模板中使用状态值，这使得代码更直接、更容易理解。

示例如下：

```
type Status = "Loading" | "Success" | "Error";
@Component({
selector: "my-app",
template: `{{ status }}`,
})
export class AppComponent {
status: Status = "Loading";
}
```

在这个例子中，`status`属性是一个字符串字面量类型，可以是“Loading”、“Success”或“Error”。`status`属性的值可以直接在模板中使用，与使用枚举相比，这简化了代码。

##### 接口

接口作为纯 TypeScript 构造被支持，并且不会编译成任何形式的 JavaScript。你可以在 TypeScript Playground 中尝试定义一个接口。但不要因此就认为它们没有用。

接口可以用来强制规定传入函数的数据的形状，或者在从对象字面量初始化一个强类型对象时提供帮助。这里定义的接口由四个字符串值组成，并要求任何定义为`Member`的对象必须包含电子邮件地址、名字和姓氏。电话号码是可选的，由字段名末尾的问号表示。

使用接口处理数据对象将有助于 TypeScript 编译器在初始化对象时帮助你防止常见的拼写错误，而无需在不严格需要的地方构建完整的类。

```
interface Member {
email: string;
firstName: string;
lastName: string;
phone?: string; // 问号表示这是可选的
}
```

##### 对象和数组字面量

例如，假设我们想要初始化一个`Member`对象的数组。将类型显式指定为`Member[]`会让 TypeScript 编译器知道检查提供的每个对象字面量是否符合`Member`接口定义。注意我没有提供电话号码，因为该字段在接口中被标记为可选的。

```
const allMembers: Member[] = [
{ email: "1234@company.com", firstName: "Mike", lastName: "Smith" },
{ email: "2345@company.com", firstName: "Bob", lastName: "Johnson" },
{ email: "3456@company.com", firstName: "Debbie", lastName: "Jones" },
{ email: "4567@company.com", firstName: "Carol", lastName: "Brown" },
];
```

如果`Member`被定义为一个类，我们需要使用它的构造函数来定义新的`Member`对象，这将需要更多的代码，并且最终的可读性远不如这种方法。

### TypeScript 中的类

TypeScript 也提供了具体的类。以下是一个假设的、与上述`Member`接口相同的类实现。如你所见，代码量大增，并且绝不比简单地使用接口更具可读性。

```
class MemberImpl implements Member {
email: string;
firstName: string;
lastName: string;
phone?: string;
constructor(email: string, firstName: string, lastName: string, phone: string = "") {
this.email = email;
this.firstName = firstName;
this.lastName = lastName;
this.phone = phone;
}
}
```

我的一般建议是，除非并且直到你有需要添加到类中的代码，否则不要使用类。即使如此，我认为在向数据对象添加代码之前也应当三思。诸如验证之类的代码应该在单独的实用工具类中完成。让你的数据对象保持干净，但这又是另一个话题了。

### TypeScript 中的泛型

与许多其他现代语言一样，TypeScript 支持泛型。这允许你创建通用的代码，无论传递给它的类型是什么，其操作方式都是相同的。这里展示了一个潜在的接口，表示一个对象栈，包含三个函数：`pop`、`push`和`length`。

```
interface Stack<T> {
pop(): T;
push(item: T);
length(): number;
}
```

注意接口定义中的尖括号内包含一个`T`。这声明了该接口是一个泛型，其中`T`表示编译时的类型。使用`T`是一种常见的约定，但它可以是任何未使用的标识符。函数`pop()`返回该类型的单个对象；`push()`接受一个相同类型的`item`参数。函数`length()`返回一个数字。

接下来，你可以看到创建了两个`Stack`类型的变量，每个变量传递了不同的类型。你可能猜到，不能向它的任何函数传递错误类型的参数。

```
let numbers: Stack<number>;
let names: Stack<string>;
names.push("Mike"); // 正确
names.push(5); // 错误
```



### TypeScript 中的箭头函数

TypeScript 支持箭头函数，它可以替代你习惯使用的匿名函数。在如下示例中，我们调用窗口的 `setTimeout` 函数延迟五秒，然后弹出一个提示框。

```
window.setTimeout(function () {
alert("已经过去五秒钟了！");
}, 5000);
window.setTimeout(() => {
alert("已经过去五秒钟了！");
}, 5000);
window.ondblclick = (ev: MouseEvent) => {
// `this` 指向当前类
this.mouseX = ev.clientX;
this.mouseY = ev.clientY;
};
```

乍一看，你可能会想这有什么大不了的。我们只是去掉了 `function` 关键字，并添加了一个等号和一个大于号（也就是箭头）。这总共只节省了三个字符，何必费这个劲呢，对吧？

在我看来，箭头函数最重要的方面是，箭头右侧的匿名函数**不会**重新定义 `this` 变量。如果你曾经被 JavaScript 在函数内部重新定义 `this` 的行为坑过，你就会非常欣赏这种特性。现在，你可以在类内部编写事件处理器，只需在事件处理器的箭头函数中通过 `this` 对象来引用，就能正确地访问类变量了。

### TypeScript 中的 Promise

TypeScript 支持 Promise，因此你无需依赖 Bluebird 等外部库。

Promise 是一种保证，即函数将在未来的某个未知时刻完成。最经典的例子就是 HTTP 调用。当你发起一个 HTTP 请求时，你正在等待远程服务器返回数据。如果你等待这个回复，你的代码就会卡住，无法做其他任何事情，包括响应用户交互。因此，许多异步函数返回的是一个 Promise，而不是实际的结果。当函数最终完成时，我们就说这个 Promise 被“兑现”了。如果出现错误，则称 Promise 被“拒绝”。你在代码中处理这一点的方式很直接，但如果你之前没见过，可能会觉得有点奇怪。

```
function getMyIpAddress(): Promise {
return fetch("https://api.ipify.org/?format=json")
.then((response) => response.json())
.catch((error) => console.log(error));
}
getMyIpAddress()
.then((ip) => console.log(`你的 IP 地址是: ${JSON.stringify(ip)}`))
.catch((error) => console.log(error));
```

这里我们看到一个简单的函数实现，用于获取浏览器运行时的公网 IP 地址。请注意，我们在这里组合了多个概念。该函数返回一个类型为 `string` 的 Promise。调用函数调用了 `fetch`，它同样返回一个 Promise。然而，它还在返回的 Promise 上调用了另外两个函数。`then` 函数接受一个函数，该函数将在 Promise 本身被兑现时调用。在这个例子中，我传入了一个箭头函数，它将响应转换为 `json` 并返回该值。这里我使用了一个快捷方式：如果箭头函数只返回单个表达式的结果，你可以同时省略 `return` 关键字和分号。

在 `then` 函数内部，我只是简单地记录了我命名为 `ip` 的响应对象。你可以用箭头函数做到这一点。其签名只指定了参数的数量（有时还有类型），但你可以随意命名它们。另外请注意，我调用了 `JSON.stringify(ip)` 来将 `ip` 对象转换为可读的文本。否则，输出只会是 `[object object]`，这对任何人都没有帮助。

`then` 函数本身返回一个 Promise，我用它来调用它的 `catch` 函数。`catch` 函数也接受一个函数，该函数在出现错误时被调用。这里我提供了另一个箭头函数，它接收错误对象并将其记录。

本质上，这里发生的事情是请求了提供的 URL。在未来的某个时刻，将发生以下两种情况之一：

* HTTP 调用成功，此时 Promise 被“兑现”，然后传递给 `then()` 的函数被调用。
* 或者 HTTP 调用失败，Promise 被“拒绝”，然后传递给 `catch()` 的函数被调用。

最后，也请注意，`getMyIpAddress()` 函数本身返回一个 Promise，因此调用它的方式看起来非常相似。这是你将在 TypeScript 中经常看到的一种常见模式。

### Promise：async/await

另一种处理 Promise 的模式是使用 `async` 和 `await`。任何用关键字 `async` 标记的函数都可以对 Promise 调用 `await`，这使得代码看起来更像命令式，希望也更容易阅读。

在这个例子中，我使用 `async` 和 `await` 重写了 `getMyIpAddress()` 及其调用方。不再有 `.then()` 或 `.catch()`。相反，其功能看起来和读起来完全像一个没有任何异步调用的函数。然而，这纯粹是一种错觉，如果你将那段代码粘贴到 TypeScript Playground 中就能看到。

```
async function getMyIpAddress(): Promise {
const response = await fetch("https://api.ipify.org/?format=json");
const data = await response.json();
return data.ip;
}
async function run(): Promise {
try {
const ip = await getMyIpAddress();
console.log(`你的 IP 地址是: ${ip}`);
} catch (error) {
console.log(error);
}
}
run();
```

正如我之前所说，每个含有 `await` 关键字的函数都必须标记为 `async`。这是因为 `await` 关键字只能在 `async` 函数内部使用。在这段代码中，由于 `getMyIpAddress` 函数包含一个 `await` 语句，它需要被声明为 `async`。

为了确保代码顺利运行，我将执行过程包装在另一个名为 `run` 的函数中。这个函数充当执行代码的入口点。通过将其标记为 `async`，我们可以在 `run` 内部使用 `await` 关键字来暂停执行，并等待异步操作完成，例如 `getMyIpAddress` 函数。

当 `run` 被调用时，它会触发其内部代码的执行。`run` 中的 `await getMyIpAddress()` 行会导致函数暂停，等待 `getMyIpAddress` 函数兑现并返回 IP 地址。一旦获取到 IP 地址，它就会被存储在 `ip` 变量中，然后代码继续执行到下一行，将 IP 地址记录到控制台。

通过将执行过程包装在 `run` 函数中并将其标记为 `async`，我们确保可以在函数内部使用 `await` 关键字，从而使我们能够优雅地处理异步操作。

当使用 `await` 关键字调用 `fetch` 函数时，`getMyIpAddress` 函数会立即退出。

当 `fetch` 成功兑现时，Promise 的结果会被设置为 `response` 常量的值，然后代码继续执行下一行。如果 Promise 被拒绝，错误将作为异常抛出，并在上层被捕获。

同样，对 `getMyIpAddress` 的调用也以相同的方式工作。执行会在那一行暂停（但应用程序会照常运行）。当 `getMyIpAddress` 返回的 Promise 被兑现时，其响应会被设置为常量 `ip` 的值，然后从该点继续执行。任何抛出的异常都将在 `catch` 块中被捕获。

使用 `async` 和 `await` 的好处在于，你的代码看起来更传统，但你永远不应忘记，在魔法的背后仍然是 Promise。



### 有的值比其它值更平等

值什么时候相等？答案可能会让你惊讶。虽然这个问题并非 TypeScript 专属，但许多 JavaScript 和 TypeScript 新手都曾在此碰壁。请看下面的例子。

```
console.log("1" == 1); // true
console.log("" == 0); // true
console.log("1" == [1]); // true
```

如果你预想这些结果都是 `false`，那么这篇解释就是为你准备的。如果你在 TypeScript 练习场中跟着操作，你会注意到它警告你不要这样做。

问题在于，JavaScript 会进行类型强制转换以进行比较，即使这并非你所愿或所预期。解决方案是使用 `===` 代替 `==`，它表示不使用强制转换。因此，下面每一行都返回预期的 `false` 值。

```
console.log("1" === 1); // false
console.log("" === 0); // false
console.log("1" === [1]); // false
```

建议你在比较时使用 `===`，大多数团队也会使用工具来确保这一点。

## 那 `var` 呢？

你可能注意到了，我在任何示例中都没有使用 `var` 关键字。TypeScript，以及较新版本的 JavaScript，分别引入了两种新的声明变量（和常量）的方式：`let` 和 `const`。

需要注意的重要区别是，用 `var` 声明的对象是“函数作用域”的，而用 `let` 声明的对象是“块级作用域”的。请看这个例子。

```
for (var i = 0; i < 100; i++) {
if (i % 3 === 0) {
console.log("FIZZ");
}
if (i % 5 === 0) {
console.log("BUZZ");
}
if (i % 5 && i % 3) {
console.log(i);
}
}
console.log(i); // 100
```

在这个例子中，你可能会认为最后一行使用 `i` 是不合法的，因为它被定义为 `for` 循环的一部分。但由于 `var` 是函数作用域的，它可以在其出现的函数中的任何位置被定义，即使声明得非常深层嵌套。

如果我们用 `let` 代替 `var`，生成的 JavaScript 代码将是相同的，但 TypeScript 编译器会将 `console.log` 中使用 `i` 标记为错误。建议在你的 TypeScript 代码中使用 `let` 而不是 `var`。

另一个新关键字 `const` 的工作方式与 `let` 完全相同，即定义的对象将是块级作用域的。但是，使用 `const` 你必须提供一个值。而且，一旦声明，其值就永远不能改变。

```
const myName = "Mike";
myName = "Bob"; // 错误 - 不能重新定义
```

此规则仅适用于命名对象本身，而不适用于其任何成员（在复杂对象或数组的情况下）。例如，你可以操作数组的成员。你还可以向对象添加、更改或删除属性。你只是不能重新赋值。

```
const mike: Member = { email: "1234@company.com", firstName: "Mike", lastName: "Smith" };
mike.email = "mike";
// 这些没问题
const allMembers: Member[] = [];
allMembers.push(mike);
// 错误 - 不能重新定义常量
allMembers = [];
mike = { email: "2345@company.com", firstName: "Bob", lastName: "Johnson" };
```

### 总结

正如我们在本章中所探讨的，TypeScript 提供了一套丰富而强大的功能，增强了 JavaScript 的开发体验，确保了类型安全，并促使代码更可靠、更易维护。从简单类型、数组、枚举、接口、类，到字符串字面量类型，TypeScript 为我们提供了编写清晰、自文档化代码的工具，其中的实体及其预期行为都被明确定义。

### 深入探索 TypeScript

我们仅仅触及了 TypeScript 能力的皮毛。凭借其其他特性，如泛型、装饰器以及映射类型和条件类型等高级类型操作能力，TypeScript 有能力彻底改变你编写 JavaScript 代码的方式。

此外，TypeScript 与 JavaScript 的兼容性意味着你可以按自己的节奏开始受益。你可以从注释现有的 JavaScript 代码开始，随着你对 TypeScript 特性的熟悉而逐步采用，甚至可以直接用 TypeScript 启动一个新项目。

TypeScript 的真正力量不仅来自其功能，更来自它如何促进更好的编码实践，鼓励清晰、精确和可预测性，这反过来又带来了更健壮、更易维护的软件。

### 学习并掌握 TypeScript

记住，学习之旅并非止步于此。如果你想深入研究并真正掌握 TypeScript，大量的信息和资源正等着你。官方 TypeScript 网站 [`www.typescriptlang.org`](http://www.typescriptlang.org) 是一个很好的起点。它提供了详细的文档、示例和指南，可以帮助你理解 TypeScript 的细微差别，并在你的项目中有效地应用它。

### 结论

最终，TypeScript 是 JavaScript 开发世界中一个强大的盟友。拥抱 TypeScript 就是拥抱一个健壮、可扩展、抗错误的代码的未来。进入 TypeScript 的旅程可能新颖且充满挑战，但回报值得付出努力。所以，继续探索，继续学习，最重要的是，享受 TypeScript 的旅程。

