# 2. 函数式编程：纯净代码的蓝图

*(图片由 OpenAI 的 DALL-E 生成。© OpenAI 2024)*

在掌握项目的范围与限制后，团队开始了严格的技术调研，其核心起点便是：JavaScript 代码。

为确保持续产出高质量的代码，他们着手定义“简洁”代码的特征，并最终在初创公司的 `GitHub Wiki` 上创建了“内部简洁代码宣言”。

该文档将成为团队开发实践的核心参考与指导原则。

## JavaScript 与其它技术的对比

团队进行了一次深入的头脑风暴，评估是继续使用 JavaScript 还是探索其他技术。以下是他们讨论的总结：

**为何选择 JavaScript？**

- **简洁性：** 相比某些其他语言，相对易于学习和实现。
- **流行度：** 拥有庞大的开发者社区，支持广泛，资源与教程丰富。
- **生态系统：** 拥有大量现成的库、框架（React、Angular、Vue.js）和工具。
- **全栈潜力：** 可用于前端（UI）和后端（服务器端）开发，简化技术栈。
- **动态 UI：** 非常擅长构建交互式和响应式用户界面。

**为何考虑 JavaScript 的替代方案？**

- **浏览器兼容性问题：** 可能需要额外努力确保代码在不同浏览器上无缝运行。
- **SEO 挑战：** 重度依赖 JavaScript 的网站有时会给搜索引擎爬虫带来挑战，可能影响可见度。
- **性能：** JavaScript 是动态类型且解释执行的，相比静态类型和编译型语言，有时会出现性能瓶颈。代码包过大也是一个问题。
- **可扩展性：** 尽管 JavaScript 已发展到能处理大型应用，但仍需要谨慎的架构规划和维护来管理复杂性。
- **依赖管理：** 使用 `npm` 和 `node_modules` 文件夹管理依赖可能繁琐且易出错。
- **异步编程：** 异步模式（回调、Promise、`async/await`）可能会增加额外的复杂性。
- **安全性：** 在浏览器中运行的 JavaScript 代码容易受到某些安全风险的影响，例如跨站脚本（XSS）。
- **工具与配置：** 与更简单的设置相比，配置 linting、打包工具（如 `Webpack`）和单元测试可能需要更多工作。

**JavaScript 的替代方案**

- **Elm：** 一种编译成 JavaScript 的函数式编程语言，能强有力地保证无运行时错误，并强调可维护性。
- **ReasonML：** 另一种编译成 JavaScript 的函数式语言，将 OCaml 的类型系统和工具的强大功能带到了 Web 端。
- **Emscripten：** 一个将 C/C++ 代码编译成 `WebAssembly` 的工具链，`WebAssembly` 是一种二进制格式，可在性能关键任务中与 JavaScript 一同运行。
- **TypeScript：** JavaScript 的超集，增加了静态类型，使代码更可预测，更易于重构，同时仍可编译为常规 JavaScript。

让我们深入探讨每种替代方案的优缺点，以便更深入地了解它们对该项目的潜在益处和弊端。

**需考虑的关键点**

- **学习曲线：** 团队学习并掌握替代方案并提高生产力的难易程度如何？
- **生态系统成熟度：** 该替代方案的社区、工具和库支持有多强大？
- **性能：** 该替代方案与 JavaScript 相比，特别是针对我们的具体用例，性能如何？
- **互操作性：** 该替代方案与现有 JavaScript 代码或库协同工作的容易程度如何？
- **长期可行性：** 该替代方案的整体前景和采用趋势如何？



### Elm：深度解析

`Elm` 是一种专为构建用户界面而设计的纯函数式编程语言。它强调安全性、性能和开发者体验。`Elm` 代码会被编译成 `JavaScript`，因此非常适合 Web 开发。让我们深入了解。

`Elm` 编译器会获取项目中多个 `.elm` 文件，并将其整合成一个单一的 `.js` 文件，如图 2-1 所示。

![](img/607182_1_En_2_Fig1_HTML.jpg)

图 2-1  
`Elm` 编译器内部工作流程^(¹)

这种翻译是必需的，因为浏览器只理解 `JavaScript`。

你也可以只使用 `Elm` 编写应用程序代码的一部分，而不必完全用 `Elm` 来编写。当我们在 `Elm` 中遇到困难，或者想将 `Elm` 引入一个正在进行的或已有的项目时，这会非常有帮助。

生成的 `elm.js` 文件不仅包含编写的代码，还包含了 `Elm` 运行时以及任何已安装的额外 `Elm` 包。由于浏览器需要 `JavaScript`，因此每一段 `Elm` 代码，甚至运行时本身，都必须被转换，如图 2-2 所示。

![](img/607182_1_En_2_Fig2_HTML.jpg)

图 2-2  
`elm.js` 文件包含我们编写的代码、`Elm` 运行时以及我们安装的所有其他 `Elm` 包^(²)

一个典型的由 `Elm` 驱动的 `HTML` 页面可能如下所示：

```
var app = Elm.HomePage.init({
node: document.getElementById("elm-app-id")
});
```

`Elm` 的运行时使用一个名为 `elm/virtual-dom` 的包来高效地渲染 `HTML`：

![](img/607182_1_En_2_Fig3_HTML.jpg)

图 2-3  
`Elm` 虚拟 DOM^(³)

这个虚拟 DOM 充当了 `Elm` 代码与真实浏览器 DOM 之间的中介，允许进行优化以实现更快的渲染。

`Elm` 拥有其独特的架构（TEA），这是一种以模型（Model）、视图（View）和更新（Update）为核心概念的模式（图 2-4）。

![](img/607182_1_En_2_Fig4_HTML.jpg)

图 2-4  
`Elm` 架构^(⁴)

*   **模型（Model）：** 应用程序的状态在此处持有。
*   **视图（View）：** 将模型以 `HTML` 的形式呈现给用户。
*   **更新（Update）：** 响应用户操作（消息），并相应地修改模型。

如果我们总结一下关于 `ELM` 的各种发现：

**关键特性**

*   **虚拟 DOM：** `Elm` 使用虚拟 DOM 来实现高效更新，与 `React` 类似。这可以实现快速渲染和流畅的用户体验。
*   **不可变性：** `Elm` 强制实施不可变性，这意味着数据一旦创建就无法更改。这导致代码更可预测，调试更容易。
*   **静态类型：** `Elm` 拥有强大的静态类型系统，可在编译时捕获错误，防止运行时错误并提高代码可靠性。
*   **Elm 架构 (TEA)：** `Elm` 推广一种特定的架构模式（模型-视图-更新），该模式鼓励单向数据流，使应用程序逻辑更易于推理。

**优点**

*   **安全性：** `Elm` 的编译器保证无运行时异常，使其成为构建健壮应用程序的可靠选择。
*   **性能：** 虚拟 DOM 和函数式范式共同造就了卓越的性能。
*   **开发者体验：** `Elm` 的工具和错误信息设计得既实用又信息丰富。

**缺点**

*   **学习曲线：** `Elm` 的函数式范式及其严格性，对于来自命令式或面向对象背景的开发者来说可能具有挑战性。
*   **生态系统：** 虽然正在发展，但 `Elm` 的生态系统不如 `JavaScript` 那么广泛。
*   **互操作性：** 将 `Elm` 与现有的 `JavaScript` 代码库集成可能很复杂。

在仔细权衡了 `Elm` 的利弊之后，团队决定拓宽他们的探索，接下来将目光转向 `ReasonML`。

### `ReasonML`：概述

`ReasonML` 是 `OCaml`（一种具有强大类型系统的函数式编程语言）的一种语法和工具链。`ReasonML` 旨在通过提供更熟悉的语法以及与 `JavaScript` 的无缝互操作性，将 `OCaml` 的优势带给 `JavaScript` 开发者。

图 2-5 展示了 `ReasonML` 集成到 `OCaml` 生态系统中的情况。

![](img/607182_1_En_2_Fig5_HTML.jpg)

图 2-5  
`ReasonML` 集成到 `OCaml` 生态系统^(⁵)

`ReasonML` 可以编译为原生代码、字节码和 `JavaScript`，并且未来计划支持 `WebAssembly`。目前，`JavaScript`（用于浏览器和 `Node.js`）是 `ReasonML` 的默认编译目标。

超快的编译时间是 `ReasonML` 的一个关键特性，可实现快速且安全的迭代周期。相同的代码不会编译两次，每次运行时仅编译必要的文件。

此外，`JSX` 是一种用于描述 UI 的可嵌入类 `XML` 语法，它是该语言的一个元素，并与 `ReasonML` 的其他部分无缝组合。

虽然 `ReasonML` 提供了若干好处，但与成熟的纯 `JavaScript` 和 `ReactJS` 等现有技术相比，其语言和社区的成熟度可能会带来挑战。例如，由于缺乏原生支持，延迟加载 `React` 组件并不直接，并且组件内的异步调用也可能很复杂。

此外，`ReasonReact` 在底层使用了 `React.js`，这可能会引入与调试、性能和更新相关的挑战。

如果我们总结一下关于 `ReasonML` 的各种发现：

**关键特性**

*   **函数式编程：** `ReasonML` 拥抱函数式编程原则，提倡不可变性、纯函数和强类型。
*   **JavaScript 互操作性：** `ReasonML` 代码可以轻松地与现有的 `JavaScript` 代码库和库集成。
*   **BuckleScript 编译器：** `ReasonML` 使用 `BuckleScript`，这是一个快速高效的编译器，可将 `ReasonML` 代码转换为可读且高性能的 `JavaScript`。

**优点**

*   **类型安全：** `ReasonML` 强大的类型系统有助于在开发早期捕获错误。
*   **性能：** 编译后的 `JavaScript` 输出通常性能非常高。
*   **熟悉的语法：** `ReasonML` 的语法与 `JavaScript` 相似，使 `JavaScript` 开发者更容易采用。

**缺点**

*   **学习曲线：** 虽然语法熟悉，但理解 `OCaml` 的类型系统和函数式概念仍需时间。
*   **社区：** `ReasonML` 社区比 `JavaScript` 社区小。
*   **工具：** 虽然有所改进，但 `ReasonML` 的工具不如 `JavaScript` 的成熟。

团队的探索尚未结束，他们仍在寻找一种能够为开发者和终端用户同时提供出色体验的替代方案。他们的下一个重点是 `Emscripten`，这是一个将 `C/C++` 代码转换为 `WebAssembly` (`Wasm`) 的工具链。



### Emscripten：深度解析

`Emscripten` 是一个工具链，允许开发者将 C 和 C++ 代码编译为 WebAssembly（`Wasm`，一种用于 Web 的二进制指令格式）。这使得高性能代码可在浏览器中运行，为将现有应用程序和库移植到 Web 打开了可能性。

![](img/607182_1_En_2_Fig6_HTML.jpg)

图 2-6

ReasonML 集成到 OCaml 生态系统^(⁶)

**主要特性**

*   **C/C++ 到 WebAssembly：** `Emscripten` 将 C 和 C++ 代码库编译成 WebAssembly 模块。
*   **性能：** WebAssembly 提供接近原生的性能，使其适用于计算密集型任务。
*   **互操作性：** WebAssembly 模块可以与 JavaScript 交互，从而实现与现有 Web 技术的集成。

**优点**

*   **性能：** WebAssembly 的性能优势对于计算密集型应用来说非常显著。
*   **代码复用：** 现有的 C/C++ 代码库可用于 Web 开发。
*   **不断增长的生态系统：** WebAssembly 生态系统正在扩展，支持和工具也越来越多。

**缺点**

*   **复杂性：** 使用 `Emscripten` 和 WebAssembly 可能比较复杂，需要了解 C/C++ 和 Web 开发知识。
*   **调试：** 与 JavaScript 相比，调试 WebAssembly 代码更具挑战性。
*   **浏览器支持有限：** 虽然主流浏览器支持 WebAssembly，但较旧的浏览器可能不支持。

考虑到这些因素，团队开会研究了最终备选方案：TypeScript。

## TypeScript：深度解析

TypeScript 是 JavaScript 的一个超集，为语言添加了静态类型。这意味着我们可以定义变量、函数参数和返回值的类型，这有助于在开发过程中捕获错误并提高代码的可维护性。

**主要特性**

*   **静态类型：** TypeScript 的静态类型系统有助于防止错误并提高代码的可预测性。
*   **增强的 IDE 支持：** TypeScript 提供了出色的工具和编辑器支持，包括自动补全、类型检查和重构。
*   **渐进式采用：** TypeScript 可以逐步引入到现有的 JavaScript 项目中。

**优点**

*   **提高代码质量：** 静态类型有助于在开发早期捕获错误，从而使代码更可靠。
*   **增强可维护性：** TypeScript 的类型注解使代码更易于理解和重构。
*   **大型社区：** TypeScript 拥有庞大且活跃的社区，提供丰富的资源和库。

**缺点**

*   **学习曲线：** 开发者需要学习 TypeScript 的类型系统和语法。
*   **编译步骤：** TypeScript 代码需要先编译成 JavaScript 才能在浏览器中运行。
*   **潜在开销：** 类型系统可能会给开发过程增加一些开销，尤其是在较小的项目中。

是时候做出最终决定了。

## 决定：JavaScript

在对 JavaScript 的替代方案有了全面了解之后，做出了决定。团队最终选择了 JavaScript，原因如下：

*   **掌控力：** 对源代码及其演进拥有直接控制权。
*   **响应性：** 能够快速解决错误和性能问题。
*   **社区与标准：** 拥有庞大的全球社区、完善的标准以及广泛的工具。

为了减轻 JavaScript 固有的弱点，团队决定采取以下措施：

*   **定义编码风格：** 为编写代码制定明确的指南和约定。
*   **确立架构：** 创建明确定义的架构来管理复杂性。
*   **实施工具：** 利用工具进行自动化模块生成和代码质量分析。

经过这些讨论和决策，Sarah 更新了 Wiki 页面“清理代码内部宣言”。

接下来的部分将重点介绍各种编码风格的定义，从 JavaScript 开始。

## 函数式编程的兴起

### JavaScript 范式

从外部看，JavaScript 被视为一种多范式语言，可用于命令式/过程式编程、面向对象编程（OOP）和函数式编程。

然而，从 JavaScript 内部来看，有一个特性使用最为频繁：函数。JavaScript 中的函数具有特殊性质：它们可以作为参数传递给其他函数，可以被其他函数返回，也可以作为值赋给变量。这些被称为一等函数。

JavaScript 中的函数还具有以下显著特征：

*   **独立性：** 函数是独立的单元，促进了可复用性。
*   **直接调用：** 函数可以通过其名称直接调用。
*   **数据限制：** 函数仅限于使用提供给它们的数据。

这些属性使 JavaScript 成为比其它范式更吸引人的函数式编程候选者。函数式编程增强了 JavaScript，使其能够创建“好”的函数，而无需改变或复杂化现有概念。

在接下来的部分中，我们将探讨函数式编程如何促进设计良好的函数的开发，以及如何将其原理扩展到涵盖 JavaScript、React 和架构方面的考虑。

### 函数式思维的基础

#### 由组合驱动的代码

函数式编程的特点是，将纯函数编排成一个管道，用于转换输入，而不会修改输入或产生副作用。

![](img/607182_1_En_2_Fig7_HTML.jpg)

图 2-7

通过函数转换实现不可变输入

函数式代码中的基本工作单元是函数：

*   **单一性：** 每个函数只有一个职责，并遵循 DRY（不要重复自己）原则。
*   **不可变性：** 函数不会改变其输入变量，而是创建新的、经过转换的输出。

组合可以比作胶水，将函数（工作单元）像一系列管道一样连接在一起，使数据能够根据需要流经应用程序。

在设计时，组合将被优先考虑，因为它有助于保持应用程序的简单性和可理解性。

大型函数应该被分解为较小的函数，然后再重新组合成新的函数，而无需改变其内部实现细节。

函数式编程也是声明式的，强调“做什么”而非“怎么做”。例如：

```
// 命令式代码
const double1 = (array) => {
    for(let i=0; i < array.length; i++) {
        array[i] = array[i] * 2;
    }
    return array;
}

// 声明式代码
const double2 = (array) => array.map(item => item * 2);

console.log('double1 : ', double1([1, 4, 2, 8]));
// "double1 : ", [2, 8, 4, 16]
console.log('double2 : ', double2([1, 4, 2, 8]));
// "double2 : ", [2, 8, 4, 16]
```

命令式代码描述了实现结果的步骤（“怎么做”），而声明式代码则侧重于描述期望的结果（“做什么”）。这可能导致命令式代码中出现包含多个步骤的大型函数，可能使其更复杂、可读性更差。

**要点总结**

*   函数是函数式代码中的基本工作单元。
*   函数式编程是纯函数的管道或组合。
*   函数式编程是声明式的，优先考虑“做什么”而非“怎么做”。

在接下来的部分中，某些概念将进一步阐述。



### 副作用

> *函数式编程禁止带有副作用的代码。副作用与并发水火不容。*
>
> —《Erlang 编程：面向并发的软件世界》第二版，Joe Armstrong

副作用定义为执行操作、任务或函数时产生非预期且不可预见的后果。

副作用的例子包括：

- 修改（改变）函数的输入
- 依赖外部状态
- 查询/更新 DOM
- 记录日志（即使输出到控制台）
- 发起 XHR/fetch 请求
- 与本地存储交互
- 路由操作
- 抛出异常

我们来看这段代码：

```javascript
const formatUsers = (users) => {
// 只保留有效用户：手机号和邮箱不为空
for (let i = 0; i  {
if (a.name  b.name) {
return 1;
}
return 0;
});
return users;
};
```

假设后端返回如下数据：

```javascript
const data = [
{
name: 'Terry',
email: 'atuny0@sohu.com',
phone: '+63 791 675 8914',
},
{
name: 'Sheldon',
email: 'hbingley1@plala.or.jp',
phone: '+7 813 117 7139',
},
{
name: 'Miles',
email: 'rshawe2@51.la',
phone: '+63 739 292 7942',
},
{
name: 'Mavis',
}];
```

执行 `formatUsers` 函数得到如下结果：

```javascript
console.log('data before : ', data);
/*
"data before : ", [{
email: "atuny0@sohu.com",
name: "Terry",
phone: "+63 791 675 8914"
}, {
email: "hbingley1@plala.or.jp",
name: "Sheldon",
phone: "+7 813 117 7139"
}, {
email: "rshawe2@51.la",
name: "Miles",
phone: "+63 739 292 7942"
}, {
name: "Mavis"
}]
*/
console.log('execution : ', formatUsers(data));
/*
"execution : ", [{
email: "rshawe2@51.la",
name: "Miles",
phone: "+63 739 292 7942"
}, {
email: "hbingley1@plala.or.jp",
name: "Sheldon",
phone: "+7 813 117 7139"
}, {
email: "atuny0@sohu.com",
name: "Terry",
phone: "+63 791 675 8914"
}]
*/
console.log('data after: ', data);
/*
"data after: ", [{
email: "rshawe2@51.la",
name: "Miles",
phone: "+63 739 292 7942"
}, {
email: "hbingley1@plala.or.jp",
name: "Sheldon",
phone: "+7 813 117 7139"
}, {
email: "atuny0@sohu.com",
name: "Terry",
phone: "+63 791 675 8914"
}]
*/
```

这个函数的问题在于执行后 `data` 的值被改变了。来自后端的原始数据无法再按原样使用。`splice` 和 `sort` 函数是"就地"操作，这意味着它们会修改原始数组。

即使引入一个中间变量也无法解决这个问题：

```javascript
const formatUsersModified = (users) => {
const userData = users;
// 只保留有效用户：手机号和邮箱不为空
for (let i = 0; i  {
if (a.name  b.name) {
return 1;
}
return 0;
});
return userData;
};
```

这是因为 JavaScript 数组是引用值，所以将 `users` 赋值给 `userData` 只复制了引用，而不是数组的实际值。两个变量指向同一个底层数组，通过一个变量所做的更改会反映到另一个变量上。

同样的"引用值"问题也适用于对象。

副作用的另一个例子是函数对外部变量的依赖：

```javascript
const user = {
name: 'Terry',
email: 'atuny0@sohu.com',
phone: '+63 791 675 8914',
};
console.log('user before: ', user);
const userModified = user;
userModified.name = 'Hela';
console.log('user after: ', user);
console.log('userModified: ', userModified);
/*
"user before: ", {
email: "atuny0@sohu.com",
name: "Terry",
phone: "+63 791 675 8914"
}
"user after: ", {
email: "atuny0@sohu.com",
name: "Hela",
phone: "+63 791 675 8914"
}
"userModified: ", {
email: "atuny0@sohu.com",
name: "Hela",
phone: "+63 791 675 8914"
}
*/
```

原始对象和新对象指向同一个对象，新对象和原始对象都能看到这些更改。

副作用的另一种情况是依赖一个或多个外部变量（除了输入之外）：

```javascript
let greeting = 'Hello';
const sayGreeting = (name) => `${greeting} ${name}`;
// 当 greeting 是 "Hello" 时
sayGreeting('Héla'); // 返回 "Hello Héla"
// 当 greeting 是 "Hola" 时
sayGreeting('Héla'); // 返回 "Hola Héla"
```

`sayGreeting` 的输出取决于外部变量 `greeting` 的值。

副作用可以分为"入"和"出"两类（图 2-8）：

![](img/607182_1_En_2_Fig8_HTML.jpg)

**图 2-8** 副作用的种类

- **入：** 函数接收一个副作用。
- **出：** 函数产生一个副作用。

无论哪种类型，副作用都会降低函数的确定性和可预测性，导致潜在的 bug，并使调试和测试更加困难。

为了减轻副作用的影响，下一节将探讨"纯函数"的概念。

### 纯函数：可预测代码的基石

在函数式编程中，"纯函数"的概念至关重要。这些函数是可预测、可靠和可测试代码的基石。纯函数遵循一套严格的原则，使其成为构建健壮软件的有力工具。

#### 定义纯度

如果一个函数满足以下标准，则认为它是纯函数：

1. **确定性输出：** 给定相同的输入，纯函数总是产生相同的输出。它不依赖于任何可能改变其行为的外部状态或隐藏变量。
2. **无副作用：** 纯函数不会修改任何外部状态，例如全局变量、数据库记录或 DOM。它仅根据接收到的输入进行操作。
3. **引用透明性：** 我们可以用纯函数调用的结果替换该调用，而不会影响程序的行为。这使得纯函数易于推理和重构。

#### 为什么纯函数很重要

纯函数提供了几个引人注目的优势：

- **可测试性：** 纯函数非常容易测试。由于它们的输出仅取决于输入，我们可以编写简单的单元测试来验证其行为，而无需担心外部依赖。
- **调试：** 当使用纯函数的程序出现问题时，我们可以更容易地隔离问题。我们知道问题出在函数内部，而不是某些隐藏的副作用中。
- **可组合性：** 纯函数可以像积木一样组合起来创建更复杂的函数。这种模块化使我们的代码更有条理，更易于维护。
- **并行性：** 纯函数天生适合并行执行，因为它们不共享状态。这可以在并发应用程序中带来显著的性能提升。

#### 纯函数 vs 不纯函数：JavaScript 视角

让我们用 JavaScript 示例来说明区别：

```javascript
// 纯函数
const double = x => x * 2;
// 不纯函数（修改外部状态）
let counter = 0;
const incrementCounter = () => {
counter++;
return counter;
};
```

`double` 函数是纯函数，因为它只依赖于输入 `x`，并且不修改其作用域之外的任何内容。`incrementCounter` 函数是不纯的，因为它修改了外部变量 `counter`。

#### React 中的纯函数

React 组件可以是纯的，也可以是不纯的。纯组件对于相同的 props 总是渲染相同的输出，并且不会引起副作用。这使得它们更容易测试和推理。

```jsx
// 纯 React 组件
const Greeting = ({ name }) => <div>Hello, {name}!</div>;
```

#### 实际应用

纯函数不仅仅是理论概念；它们在实际的 JavaScript 开发中被广泛使用。例如：

- **Redux Reducers：** Redux 中的 Reducer 是纯函数，它接收当前状态和一个 action 作为输入，并返回一个新的状态。
- **数组操作：** 许多数组方法，如 `map`、`filter` 和 `reduce`，都是纯函数，使它们在进行数据转换时安全且可预测。
- **工具库：** 像 Lodash 和 Ramda 这样的库为常见任务（如字符串操作、对象操作和数据验证）提供了大量纯函数。



### 数学符号

纯函数可以用数学符号表示为

```
f(x) = y
```

其中

*   `f` 是函数
*   `x` 代表输入值
*   `y` 代表输出值

这种表示法强调了输出 `y` 完全由输入 `x` 决定，并且不存在其他隐藏的依赖关系或副作用。

我们可以用一种简化的方式来表示不纯函数：

```
f(x) = y = a * x + b
```

其中

*   `f` 是函数
*   `x` 是输入
*   `y` 是输出
*   `a` 和 `b` 是函数所依赖的外部变量（状态）

**对外部状态的依赖：** 输出 `y` 不仅取决于输入 `x`，还取决于 `a` 和 `b` 的值。如果 `a` 或 `b` 发生变化，相同输入 `x` 对应的输出也会改变。这违反了**确定性**原则。

**非确定性行为：** 由于输出依赖于外部因素，该函数是非确定性的。对于相同的输入，在不同的时间或条件下，它可能会产生不同的结果。

核心思想在于，不纯函数的输出并非仅由其输入决定。它依赖于外部因素，这使得代码更难推理、测试和维护。

这是一个简化的表示。不纯函数可能对外部状态有更复杂的依赖关系，例如全局变量、数据库交互、文件 I/O 或网络请求。

在这个表示中，`a` 和 `b` 的值可能是其他计算的结果或与环境交互的结果，从而使函数的行为更加不可预测。

![](img/607182_1_En_2_Fig9_HTML.jpg)

图 2-9

纯函数与不纯函数^(⁷)

#### 要点总结

通过采用纯函数、不可变性和声明式编程，我们可以编写出更可靠、更易于测试和维护的 JavaScript 和 React 代码。这带来了更愉快和高效的开发体验，也使得代码更能适应变化且不易出错。

## 不可变变量、可变变量与参数

### 为什么不可变性如此重要？

可以修改的内存区域的技术术语是“可变状态”。在函数式编程语言中不存在可变状态。

如果使用 C 或 Java 等编程语言来编写多核 CPU 的程序，我们将不得不处理共享内存的问题。为了防止共享内存损坏，在访问时需要将其锁定。

在函数式编程中，没有可变状态，没有共享内存，也没有锁。这使得我们的程序易于并行化。

### 基本数据类型与引用数据类型

深入了解 JavaScript 如何处理动态类型，对于深入研究纯函数至关重要。

在 JavaScript 中，类型可以分为两组：基本类型和引用类型：

*   数字、布尔值以及 `null` 和 `undefined` 类型是基本类型。
*   对象、数组和函数是引用类型。

内存是后续所有解释的基础，我将首先描述内存的结构。

图 2-10 描绘了一个正在运行的程序典型的内存布局。

![](img/607182_1_En_2_Fig10_HTML.jpg)

图 2-10

运行程序的内存

*   **静态内存**：固定大小，静态分配（编译时），用于全局变量和静态局部变量
*   **栈内存（调用栈）**：固定大小，动态分配（运行时），用于局部变量
*   **堆内存**：动态大小，动态分配（运行时）

由于基本类型具有固定的内存大小，它被存储在**栈**中。因为每个基本类型都有固定的大小，内存使用可以预测且高效。复制一个基本类型相当于在内存中复制一份数据，因为创建它所需的内存和时间很少。

例如：

*   一个布尔值用一位表示。
*   一个数字占用八个字节的内存。

图 2-11 清晰地总结了我刚才解释的内容。

![](img/607182_1_En_2_Fig11_HTML.jpg)

图 2-11

基本类型存储在栈中

然而，引用类型则不同。例如，字典可以有任意长度。数组也一样：一个数组可以包含任意数量的元素。同样，一个函数可以包含任意数量的 JavaScript 代码。

由于它们的大小不确定，它们的值不能直接存储在栈内存的八个字节中。它们的值将存储在堆内存中，而它们的地址（引用）将存储在栈内存中。引用不是数据值本身，但它告诉变量去哪里查找数据。

图 2-12 清晰地总结了我刚才解释的内容。

![](img/607182_1_En_2_Fig12_HTML.jpg)

图 2-12

非基本类型存储在堆中

当我们复制一个 JavaScript 对象（一种引用类型的数据）时，它复制的是对象的地址而非对象本身，这意味着它指向同一个对象。然后，如果通过一个变量对对象进行了修改，这种修改将反映在所有引用该对象的变量上，如图 2-13 所示。

![](img/607182_1_En_2_Fig13_HTML.jpg)

图 2-13

原始对象和副本指向相同的内存地址

现在的挑战在于，如何在不牺牲性能（CPU 和内存）的情况下，对非基本类型进行隔离复制，特别是当表格包含大量字典类型条目时。让我们来看一下！


好的，作为一名高级文档工程师和翻译员，我已根据您提供的注意事项和示例，对给定的英文文本进行了专业、准确的中文翻译。

译文如下：


### 深拷贝 vs. 浅拷贝：理解 JavaScript 中的对象复制

在 JavaScript 中，复制对象和数组并不像看起来那么简单。有两种基本的复制方式：深拷贝和浅拷贝。理解它们之间的区别对于防止意外行为并确保代码按预期工作至关重要。

图 2-14 突出了这一区别。

![](img/607182_1_En_2_Fig14_HTML.jpg)

**图 2-14** 深拷贝 vs. 浅拷贝^(⁸)

*   **浅拷贝（Shallow Copy）：** 浅拷贝会创建一个新的对象或数组，但它只复制顶层的引用。如果原始对象或数组包含嵌套的对象或数组，则浅拷贝仍将指向相同的嵌套引用。这意味着修改拷贝中的嵌套对象也会修改原始对象。
*   **深拷贝（Deep Copy）：** 另一方面，深拷贝会创建一个完全独立的对象或数组副本，包括所有嵌套的对象和数组。对拷贝或原始对象的更改不会相互影响。

```
原始对象:
{ a: 1, b: { c: 2 } }
浅拷贝:
{ a: 1, b: { c: 2 } }  // 'b' 引用与原始对象中相同的对象
深拷贝:
{ a: 1, b: { c: 3 } }  // 'b' 是一个新对象，拥有自己的 'c' 副本
```

**性能考量**

*   **浅拷贝：** 通常更快且更节省内存，尤其适用于大型对象或数组。适用于仅需修改顶层属性的情况。
*   **深拷贝：** 计算成本更高且更耗内存，因为它会为所有嵌套结构创建全新的对象。当需要修改嵌套对象而不影响原始对象时，必须使用深拷贝。

**JavaScript 浅拷贝**

根据 MDN 文档，可以使用以下几种方法创建浅拷贝：

*   展开语法（在“使用展开语法创建浅拷贝”一节中有详细讨论）
*   `Array.prototype.concat()`
*   `Array.prototype.slice()`
*   `Array.from()`
*   `Object.assign()`
*   `Object.create()`

需要注意的是，使用浅拷贝时，只会复制顶层属性，而不会复制嵌套对象的值。这意味着：

*   重新赋值拷贝中的顶层属性不会影响源对象
*   但是，重新赋值拷贝中的嵌套对象属性*会*影响源对象

深拷贝应仅在必要时使用，因为它可能更耗费资源。

在使函数变为纯函数并消除了突变的原因之后，我们现在将注意力转向函数式编程中的另一个重要概念：声明式方法。

### 声明式方法以减少代码量

#### 声明式 vs. 命令式

让我们首先比较两段实现相同目标（从数组中过滤出偶数）的代码片段：

| 命令式 | 声明式 |
| :--- | :--- |
| `const numbers = [1, 2, 3, 4, 5, 6, 7, 8]` `const evens = []` `for (const number of numbers) {`   `if (number % 2 === 0) {` `evens.push(number)`   `}` `}` | `const numbers = [1, 2, 3, 4, 5, 6, 7, 8]` `const evens = filter(numbers, number => number % 2 === 0)` |

两种方法都能找到偶数，但声明式方法更简洁、更易读。它抽象了*如何做*（循环和条件逻辑），并专注于*做什么*（过滤偶数）。

#### 使用高阶函数进行泛化

让我们探讨如何使用高阶函数来泛化这种声明式方法。考虑以下两个函数：

```
const squareArray = (array) => {
  const arrayCopy = [...array]; // 创建浅拷贝以避免突变
  if (arrayCopy && arrayCopy.length) {
    for (let i = 0; i < arrayCopy.length; i++) {
      arrayCopy[i] = arrayCopy[i] * arrayCopy[i];
    }
  }
  return arrayCopy;
};

const tripleArray = (array) => {
  const arrayCopy = [...array]; // 创建浅拷贝以避免突变
  if (arrayCopy && arrayCopy.length) {
    for (let i = 0; i < arrayCopy.length; i++) {
      arrayCopy[i] = 3 * arrayCopy[i];
    }
  }
  return arrayCopy;
};
```

这些函数共享大量代码，仅在应用于每个元素的操作上有所不同。我们可以使用高阶函数对其进行重构：

```
const transform = (array, fn) => {
  const arrayCopy = [...array]; // 创建浅拷贝以避免突变
  if (arrayCopy && arrayCopy.length && fn) {
    for (let i = 0; i < arrayCopy.length; i++) {
      arrayCopy[i] = fn(arrayCopy[i], i, arrayCopy);
    }
  }
  return arrayCopy;
};

// 现在可以这样使用
const data = [1, 2, 3, 4];
const square = x => x * x;
const double = x => x * 2;
const plusOne = x => x + 1;
console.log('double array:', transform(data, double));
console.log('plus one array:', transform(data, plusOne));
```

现在，`transform` 是一个高阶函数，它接受另一个函数 (`fn`) 作为参数。该函数被应用于数组的每个元素，从而生成一个新的转换后数组。

#### 抽象、模块化和函数组合

`transform` 函数封装了循环和转换逻辑，使代码更加模块化且易于理解。它还通过避免修改原始数组并确保相同输入始终产生相同输出，遵循了函数式编程的原则。

与高阶函数（HOF）最密切相关的数学概念是函数组合，通常表示为：

`h(x) = (f ∘ g)(x) = f(g(x))`

这种表示法意味着函数 `h` 是组合函数 `f` 和 `g` 的结果。换句话说，`h` 接收一个输入 `x`，将 `g` 应用于它，然后将 `f` 应用于其结果。

`transform` 函数可以被视为一个高阶函数，它将 `fn` 函数与数组映射操作组合在一起。从数学上讲，我们可以将其表示为：

```
transform(array, fn) = map(fn, array)
```

其中 `map` 是一个高阶函数，它将 `fn` 应用于数组的每个元素。

虽然高阶函数是一种编程结构，但其组合函数的底层原则在函数组合中拥有坚实的数学基础。这种联系凸显了 HOF 在将复杂计算表达为一系列更简单、可复用的函数时的优雅和强大之处。

通过将通用模式抽象为高阶函数，我们可以编写更声明式的代码，专注于期望的结果而非实现细节。这带来了更简洁、更易于维护的代码，同时也更易于推理且不易出错。

### 处理代码复杂性：拆分、组合与复用

在软件开发领域，复杂性是可维护性的敌人。随着应用程序的增长，函数可能会因承担多个职责而变得臃肿，从而难以理解、测试和修改。函数式编程提供了一种强大的策略来应对这种复杂性：通过组合进行分解。

#### 组合的力量

在数学中，函数组合是将两个或多个函数组合起来以产生一个新函数的过程。一个函数的输出成为下一个函数的输入，从而形成一个转换链。这个概念可以无缝地转化为函数式编程，我们可以将复杂的任务分解成更小、更易于管理的函数，然后将它们组合起来以实现期望的结果。

```
f(x) = x²
g(x) = 2x + 1
h(x) = f(g(x)) = (2x + 1)²
```

#### JavaScript 中的组合

让我们通过一个 JavaScript 示例来阐明这一点。假设有一个任务，涉及将数组中的数字加倍，然后排序，最后记录结果。我们可以将其分解为三个更简单的函数，而不是编写一个单一的整体函数：

```
const double = arr => arr.map(x => x * 2);
const sort = arr => arr.slice().sort((a, b) => a - b);
const log = arr => console.log(arr);
```

现在，我们可以使用 `pipe` 函数（或 `.` 运算符）来组合这些函数：

```
const numbers = [6, 2, 4, 8];
const result = pipe(double, sort, log)(numbers); // 输出: [4, 8, 12, 16]
```

`pipe` 函数接受一系列函数作为参数，并返回一个新函数，该函数按顺序应用它们。在这个例子中，它首先将数字加倍，然后排序，最后记录结果。



### 组合的优势

*   **可读性提升：** 每个函数只负责单一职责，使代码更易于理解和推理。
*   **可测试性增强：** 更小、更专注的函数更容易进行隔离测试。
*   **可复用性提高：** 组合而成的函数能在应用的不同部分复用，践行了 DRY（不要重复自己）原则。
*   **灵活性：** 你可以轻松修改或重新排列组合函数的顺序，以适应不断变化的需求。

### 高阶函数：组合的粘合剂

高阶函数是将函数组合粘合在一起的粘合剂。JavaScript 提供了几个内置的高阶函数，如 `map`、`filter` 和 `reduce`，它们对于函数式编程至关重要。

```
const complexOperation = [6, 2, 4, 8]
  .map(x => x * 2)
  .map(x => x + 1)
  .filter(x => x > 10); // [13, 17]
```

在这个例子中，我们通过链式调用多个高阶函数（`map` 和 `filter`）来对数组执行复杂操作。

这个 `compose` 函数可用于链式处理数组、Promise 或任何其他函子上的变换，为从简单部分构建复杂计算提供了强大工具：

```
const compose = (...fns) => x => fns.reduceRight((v, f) => f(v), x);
```

### 柯里化：通过部分应用简化函数

在函数式编程中，管理具有众多参数的函数会变得很繁琐。柯里化提供了一种优雅的解决方案，它将一个接受多个参数的函数转换为一系列嵌套函数，每个嵌套函数只接受一个参数。这种技术不仅增强了代码的可读性，还释放了部分应用的能力，使我们能够从更通用的函数中创建专门的函数。

柯里化根植于函数组合的数学概念。本质上，它允许我们将一个多参数函数表达为一系列嵌套函数，每个函数接受一个参数并返回一个期望下一个参数的新函数。

```
f(x, y, z)  =>  h(x)(y)(z)
```

让我们通过应用柯里化来简化代码，回顾一下这个单位转换的例子：

```
// 之前
const converterOld = (toUnit, factor, offset, input) => {
  const converterOffset = offset || 0;
  return [((converterOffset + input) * factor).toFixed(2), toUnit].join(' ');
};

// 之后
const converter = toUnit => factor => offset => input => {
  const adjustedInput = input + (offset || 0);
  const convertedValue = adjustedInput * factor;
  return `${convertedValue.toFixed(2)} ${toUnit}`;
};

// 创建专门的转换器
const milesToKm = converter('km')(1.60936)(0);
const poundsToKg = converter('kg')(0.453592)(0);

console.log(milesToKm(10)); // "16.09 km"
console.log(poundsToKg(2.5)); // "1.14 kg"
```

在这个例子中，`converter` 是一个柯里化函数。每次只传入一个参数都会返回一个期望下一个参数的新函数。这允许我们创建像 `milesToKm` 和 `poundsToKg` 这样针对特定转换定制的专门函数。

#### 柯里化的优势

*   **可读性增强：** 柯里化函数具有清晰的、逐步的结构，使其更易于理解和推理。
*   **部分应用：** 你可以通过向柯里化函数部分应用参数来创建新函数。这提升了代码的复用性和灵活性。
*   **惰性求值：** 柯里化函数本质上是惰性的。它们不会执行完整的计算，直到提供了所有参数，这可能节省资源。

#### 超越单位转换

柯里化并不局限于单位转换。它可以应用于广泛的场景，例如：

*   **验证函数：** 创建柯里化函数来验证不同的数据类型（例如，`isInteger`、`isString`、`isEmail`）。
*   **排序函数：** 构建柯里化函数，根据不同的属性对数组进行排序。
*   **事件处理器：** 柯里化可用于创建部分应用了特定数据或配置的事件处理器。

通过拥抱柯里化和部分应用，我们可以编写出更加模块化、可复用和富有表现力的 JavaScript 代码。

##### 关键要点

函数式编程为我们提供了多种方法来增强代码编写，尤其是在函数方面。

通过函数式编程，可以创建可靠、可预测且确定性的代码，因为所有函数都是纯函数且不可变的。

利用抽象和组合来降低代码复杂度并提高可读性。

函数的单一性便于隔离、测试、修复和替换各个组件。

其结果模型由于用户友好性，使得各部分易于扩展、移除和重新排列。

除了其“整洁代码”的能力，函数式编程还能解锁其他超能力。让我们进一步探索这些！

## 函数式编程的超能力

### 记忆化

记忆化，由 Donald Michie 提出的概念，指的是缓存函数结果以优化参数值重复出现的函数性能。这是函数式编程中一种常用的特性，无论是原生支持还是易于实现。

#### 为何使用记忆化？

记忆化对于需要大量处理能力且被重复调用的函数非常有益。它利用内部缓存来存储这些昂贵计算的结果。当再次使用相同参数调用该函数时，会返回缓存的值，从而避免重新计算。

这项技术是计算机科学中一个经典的权衡：用增加内存使用（通常内存是充足的）来换取性能随时间提升。它对于经常使用相同参数调用的函数尤其有利。

#### 记忆化的要求

有效的记忆化需要纯函数。这些函数对于相同的参数始终返回相同的结果，且不产生副作用，从而保证了缓存结果的可靠性。



#### JavaScript 中的记忆化

虽然记忆化并非内置特性，但在 JavaScript 中可以通过字典、`Map`、`WeakMap` 或 LRU 缓存轻松实现。以下是一个使用字典的例子：

```javascript
// 记忆化函数
const memoize = (fn) => {
let cache = {}; // 或者使用 Map()、WeakMap()
return (...args) => {
let n = args[0]; // 假设只有一个参数 'n'
if (n in cache) {
console.log('从缓存中获取', n);
return cache[n];
} else {
console.log('计算结果', n);
let result = fn(n);
cache[n] = result;
return result;
}
};
};
```

##### `memoize` 函数

-   接收一个函数 `fn` 作为参数。
-   创建一个空对象 `cache` 用于存储记忆化结果。（也可以使用 `Map()` 或 `WeakMap()` 来实现不同的行为。）
-   返回一个执行实际记忆化的新函数。

##### 内部函数

-   检查缓存中是否存在 `key`（即 `n in cache`）。
-   如果找到，则返回缓存值（`cache[n]`）。
-   如果未找到，则调用原始函数 `fn` 并传入参数，计算结果，然后将结果以 `key` 为键存储在 `cache` 中，最后返回结果。

##### 要点

-   所提供的代码是一个基础示例。**在实际应用**中，需要考虑错误处理和边界情况。
-   使用 `JSON.stringify` 作为缓存键是一种简便方法，但不适用于复杂对象。
-   记忆化是一种强大的性能优化技术，但应谨慎使用，因为过度缓存可能导致内存消耗问题。

记忆化是一种强大的优化技术，能显著提升 JavaScript 中计算密集型函数的性能。通过缓存重复输入的结果，记忆化避免了重复计算，用内存消耗换取更快的执行速度。

然而，必须牢记记忆化**仅适用于纯函数**，因为其确定性特性确保了相同输入总能得到一致的结果。

### 递归

递归是指函数调用自身，而该调用又执行相同的处理过程。这一循环会持续进行，**直到满足基础条件**，进而消除调用链：

```javascript
// 持续加一，直到 1100
const addOne = (n) => {
if (n >= 1100) { // 基础条件
return n;
}
return addOne(n + 1); // 函数调用自身
}
```

递归对于函数式程序员至关重要，通过将实现细节委托给语言和引擎，可以避免循环和强制重新赋值：

```javascript
const powIterative = (x, n) => {
let result = 1;
// 在循环中将 result 乘以 x n 次
for (let i = 1; i < n; i++) {
result *= x;
}
return result;
}

const powRecursive = (x, n) => {
if (n == 1) {
return x;
} else {
return x * powRecursive(x, n - 1);
}
}
```

递归可以成为解决问题的强大声明式工具：

| 迭代 | 递归 |
|-----------|-----------|
| • 命令式<br>• 重复性<br>• 有状态 | • 声明式/函数式代码更易读和维护<br>• 自引用<br>• 无状态 |

需要谨慎对待。递归不应成为默认方法，我们必须在代码中始终平衡可读性、可维护性和性能。如果失去了可读性，采用迭代方法可能更好。复杂的代码脆弱性可能导致演化过程中出现错误。

某些问题天然涉及递归，例如深度查找、深度归约、图遍历、查找节点、DOM 树搜索、文件树搜索、目录搜索、多维数组搜索等。所有“分治”算法都需要递归技术。

对于二分查找、冒泡排序、快速排序、归并排序等算法，使用迭代而非递归较为困难，且代码量会很大！

以下是冒泡排序的实现，同时使用了迭代和递归两种方法：

```javascript
// 递归冒泡排序
const recursiveBubbleSort = (arr, n = arr.length) => {
if(n == 1){
return arr;
}
for(let j = 0; j < n - 1; j++){
if(arr[j] > arr[j + 1]){
[arr[j], arr[j+1]] = [arr[j+1], arr[j]];
}
}
// 递归调用函数进行排序
return recursiveBubbleSort(arr, n-1);
}

// 迭代冒泡排序
const iterativeBubbleSort = (arr) => {
let swapped;
do {
swapped = false;
for (let i = 0; i < arr.length - 1; i++) {
if (arr[i] > arr[i + 1]) {
[arr[i], arr[i + 1]] = [arr[i + 1], arr[i]];
swapped = true;
}
}
} while (swapped);
return arr;
};

const myArray1 = [12, 10, 3, 7, 4];
console.log(recursiveBubbleSort(myArray1)); // 返回 [3, 4, 7, 10, 12]
const myArray2 = [12, 10, 3, 7, 4];
console.log(iterativeBubbleSort(myArray2)); // 返回 [3, 4, 7, 10, 12]
```

现实代码中递归的例子可以在各种库和框架中找到，例如 Java 开发工具包 (JDK)、Go 语言和 V8 JavaScript 引擎。

和任何技术一样，总会有权衡取舍。递归要发挥全部潜力，需要“尾调用优化 (TCO)”机制来优化调用栈中创建的帧（层）。

让我们看看 JavaScript 中的情况：

```javascript
const max = 1000;
const addOne = (n) => {
if (n >= max) {
return n;
}
return addOne(n + 1);
}
const result = addOne(5); // 1000
const max = 20000;
const addOne = (n) => {
if (n >= max) {
return n;
}
return addOne(n + 1);
}
const result = addOne(5); // Uncaught RangeError: Maximum call stack size exceeded
```

当 `max` 为 1000 时，栈中仍有可用内存空间，我们还能分配内存帧。然而当 `max = 20000` 时，就出现了异常。

![图 2-15](img/607182_1_En_2_Fig15_HTML.jpg)

**图 2-15** 未捕获的 RangeError：超出最大调用栈大小

为了理解这个错误，我们必须探究调用栈：

-   每次函数调用会分配一小块内存，称为栈帧。
-   栈帧保存着关于函数中当前处理语句状态的重要信息，包括任何变量的值。
-   在内存中（栈帧内）存储这些信息是必要的，因为函数可能会调用其他函数，这可能导致当前函数暂停。



#### 函数调用栈与递归优化

当其他函数执行完毕后，引擎必须恢复到暂停前的状态。

图 2-16 展示了程序逐步执行的堆栈帧。

![](img/607182_1_En_2_Fig16_HTML.jpg)

**图 2-16** 程序的堆栈帧

如果每个函数在下一次函数调用开始前完成，帧就不会累积，因为每个函数调用完成并移除其帧后，下一个才会被添加。

每次函数调用都需要额外的内存。在“正常”程序条件下这不是问题。但一旦引入递归，这就变成了一个重要问题。

`addOne`函数抛出了`RangeError`，因为引擎在认为调用栈增长过大并应停止时，会在一个任意限制点进行干预。

这个限制是任意的，因为它不太可能基于实际接近零的内存水平，而是引擎做出的预测：如果程序继续运行，内存使用将超出限制。

这个限制取决于实现。ECMAScript 规范完全没有提及这一点。几乎所有 JS 引擎都有一个限制，因为没有它，设备将不稳定且容易受到恶意代码攻击。函数调用栈无法预测或保证，因为不同设备环境中的每个引擎都会执行自己的限制。

如果我们使用像 Haskell 这样的纯函数式编程语言，原生就会有一个称为尾调用优化（TCO）的神奇机制。TCO 的本质是：如果一个函数将其调用另一个函数作为最后一条语句，它不需要返回调用者以恢复上下文。因此，无需在调用栈上存储任何信息，如图 2-17 所示。

![](img/607182_1_En_2_Fig17_HTML.jpg)

**图 2-17** 递归中的尾调用优化

尾调用优化将递归的空间复杂度从`O(n)`降低到`O(1)`。

TCO 在 JavaScript 中的状态如何？尽管 TCO 被收录在[ECMAScript 规范](https://262.ecma-international.org/6.0/#sec-tail-position-calls)中，但[许多主流浏览器并不支持](https://stackoverflow.com/a/42788286)。等等，我刚才的话是否意味着 JavaScript 不可能实现递归？递归是可以实现的，但只能使用一种叫做“蹦床函数”（Trampoline）的神奇技巧。

蹦床函数的思路相当直接。蹦床函数不过是一个循环，它迭代执行那些可以返回序列中下一个函数或返回另一种值来标记迭代结束的函数。下面是一个蹦床函数的典型实现：

```javascript
// 蹦床函数
const TcoExecutor = (f) => {
  while (typeof f == "function") {
    f = f();
  }
  return f;
}
```

现在，让我们尝试用蹦床函数（像高阶函数一样）包装我们的递归函数`addOne`：

```javascript
const max = 20000;
const addOne = (n) => {
  if (n >= max) {
    return n;
  }
  return addOne(n + 1);
}
const TcoExecutor = (f) => {
  while (typeof f == "function") {
    f = f();
  }
  return f;
}
let result = TcoExecutor(addOne(0));
console.log('result: ', result);
```

哎呀，什么都没变，我们仍然遇到了异常！是的，很明显，因为我们在蹦床函数外部执行了递归，问题出在这一行：

```javascript
…
  return addOne(n + 1);
}
```

我们需要对函数做一些修改，确保它由蹦床函数执行：

```javascript
const max = 20000;
const addOne = (n) => {
  if (n >= max) {
    return n;
  }
  return () => addOne(n + 1);
}
```

嗒哒！是的，仅此而已！

这是完整的代码：

```javascript
const max = 20000;
const addOne = (n) => {
  if (n >= max) {
    return n;
  }
  return () => addOne(n + 1);
}
const TcoExecutor = (f) => {
  while (typeof f == "function") {
    f = f();
  }
  return f;
}
let result = TcoExecutor(addOne(0)); // 20000
console.log('result: ', result);
```

我们的函数即使在使用较大值的情况下也能继续执行而不出错。

因此，通过蹦床函数，我们假装是递归，但实际上是一个接一个地执行函数，并且对初始递归函数的改动很小。

#### 记忆化与递归

让我们将记忆化、递归和蹦床函数的超能力结合起来：

```javascript
const max = 5;
// 记忆化一个函数
const memoize = (fn) => {
  let cache = {}; // Map() // WeakMap()
  return (...args) => {
    let n = args[0];
    if (n in cache) {
      console.log('Fetching from cache', n);
      return cache[n];
    }
    else {
      console.log('Calculating result', n);
      let result = fn(n);
      cache[n] = result;
      return result;
    }
  }
}
// 蹦床函数
const TcoExecutor = (f) => {
  while (typeof f == "function") {
    f = f();
  }
  return f;
}
const addOne = memoize((n) => {
  if (n > max) {
    return n;
  } else {
    return () => addOne(n + 1);
  }
});
let resultFirstCall = TcoExecutor(addOne(0));
console.log("first call: ", resultFirstCall);
let resultSecondCall = TcoExecutor(addOne(0));
console.log("second call: ", resultSecondCall);
```

执行的结果为：

```
"Calculating result", 0
"Calculating result", 1
"Calculating result", 2
"Calculating result", 3
"Calculating result", 4
"Calculating result", 5
"Calculating result", 6
"first call: ", 6
"Fetching from cache", 0
"Fetching from cache", 1
"Fetching from cache", 2
"Fetching from cache", 3
"Fetching from cache", 4
"Fetching from cache", 5
"Fetching from cache", 6
"second call: ", 6
```

我们可以看到第一次运行时进行了计算。然后，对于已经计算过的值，我们依赖缓存。这太神奇了！

我们还没有探索完函数式编程的一切。接下来的部分将专门讨论“惰性求值”。

#### 惰性求值：通过需求驱动执行优化计算

惰性求值，即按需调用，是一种策略，表达式的求值会被延迟，直到其值被严格需要时才进行。这与急切求值相反，后者中表达式一旦绑定到变量就会被求值。

在函数式编程的理论基础——Lambda 演算中，惰性求值对应于正则顺序规约，其中最外层的可规约表达式总是先被规约。这确保了除非最终结果绝对需要，否则不会对任何表达式进行求值。

**惰性求值的优点**

*   **效率：** 通过避免不必要的计算，惰性求值可以显著提高性能，尤其是在处理大型或复杂表达式时。

*   **无限数据结构：** 它使得创建像流这样的无限数据结构成为可能，其中元素是按需计算的，从而节省内存。

**JavaScript 中的急切求值与惰性求值**

JavaScript 主要使用急切求值。然而，我们可以使用 thunk 和生成器等技术模拟惰性。

```javascript
// 急切求值
const x = 1 + 2; // x 立即被求值为 3
// 使用 thunk 进行惰性求值
const y = () => 1 + 2; // y 是一个 thunk，一个包装了计算的函数
const result = y(); // 只有当 y() 被调用时，计算才执行
```

**惰性求值与柯里化**

如前所述，柯里化表现出惰性行为。考虑这个例子：

```javascript
const add = x => y => x + y;
const add5 = add(5); // add5 是一个部分应用的函数
```

加法运算`5 + y`直到`add5`被传入参数`y`调用时才执行。

惰性求值是一个强大的工具，可以显著改善代码的性能和表现力。在我们继续函数式编程的旅程时，我们将探索这一概念的更高级应用，包括无限列表、惰性数据结构和记忆化技术。



### 函子：在安全上下文中的可组合变换

我们已经看到，`map`、`filter` 和 `reduce` 这类高阶函数能让我们在处理数组时，轻松地用声明式代码替代命令式循环。但其他数据类型呢？函子提供了一种以安全且可组合的方式，对任何类型的数据进行链式变换的方法。

**实际示例：**MagicBox** 函子**

想象一个可以存放任何值的 `MagicBox`。我们希望能够在不对原始值产生影响的情况下，对盒子内的值应用函数。以下是实现方法：

```
const MagicBox = value => ({
map: fn => {
if (!fn || typeof value === 'undefined' || value === null) {
return MagicBox(value); // 保留原始值（或其缺失状态）
}
return MagicBox(fn(value));
},
value
});
const result = MagicBox(5)
.map(v => v * 2) // MagicBox(10)
.map(v => v + 1) // MagicBox(11)
.map(v => v * 3) // MagicBox(33)
.value; // 33
```

请注意 `map` 函数是如何：

1.  **进行有效性检查：** 确保输入值和函数有效，以避免错误
2.  **应用函数：** 如果有效，则将函数应用于该值
3.  **返回一个新的** `MagicBox`：将结果封装到一个新的 `MagicBox` 中，以实现链式调用

这个 `MagicBox` 示例展示了函子的核心概念：

*   **数据抽象：** 函子提供了一种封装值并对其应用函数的方法，而无需直接操作值本身。
*   **可组合性：** 函子的变换可以链式调用，从而允许从简单的操作构建出复杂的操作。
*   **无副作用：** 函子保证原始值保持不变，使代码更可预测且更易于推理。

从数学角度来看，函子是范畴之间的映射，它保持了结构。用更简单的术语来说：

1.  **对象映射：** 函子将一个范畴中的对象（例如数字、字符串）映射到另一个范畴中的对象（例如 `MagicBox` 实例）。
2.  **态射映射：** 函子还将操作原始范畴中值的函数（态射）映射到操作新范畴中值的函数。
3.  **结构保持：** 这种映射必须保持原始范畴的同一性和组合性。

函子是函数式编程的基本构成单元。它们能够实现以下目标：

*   **更安全的代码：** 通过封装值和防止副作用，函子使代码更可靠。
*   **模块化代码：** 函子的变换可以被组合和复用，从而使代码更加模块化和易于维护。
*   **抽象代码：** 函子允许你在更高的抽象层次上处理值，专注于变换本身，而不是底层的实现细节。

### 单子：提升函数式编程

在我们对函数式编程的探索中，我们已经看到函子如何提供了一种在上下文中对值应用函数的方法。单子进一步延展了这一概念，为在可能具有额外上下文或副作用（例如错误处理、异步操作或状态管理）的值上链式调用操作提供了一种强大的机制。

单子是一种类型（或 JavaScript 中的类），它遵循特定的法则，并提供两个基本函数：

1.  `of`（或 `unit`）：此函数接受一个值并将其封装在单子上下文中。这就像把一个值放入盒子中，类似于函子的做法。
2.  `chain`（或 `flatMap` 或 `bind`）：此函数是单子的真正亮点。它接受一个对解包后的值进行操作并返回一个新单子的函数。关键在于，它会*展平*结果产生的嵌套单子结构。这种展平操作正是单子与函子的区别所在。

为了确保可预测的行为，单子必须遵守三条法则：

1.  **左同一性：** 直接将函数 `f` 应用于值 `a`，应与将 `a` 封装到单子中然后使用 `chain` 调用 `f` 的结果相同。
2.  **右同一性：** 对单子链式调用 `of` 函数，应返回原始单子，保持不变。
3.  **结合性：** 使用 `chain` 链式调用多个函数的顺序应该无关紧要。

单子可能看起来很抽象，但它们提供了实实在在的好处：

*   **副作用管理：** 单子提供了一个受控的环境来处理像错误或异步操作这样的副作用，从而保持纯函数的洁净。
*   **组合性：** `chain` 方法允许你从简单的操作组合出复杂的操作，使你的代码更加模块化和可复用。
*   **抽象性：** 单子抽象掉了副作用如何处理的细节，让你专注于程序逻辑。

JavaScript 中的 Promise，虽然在数学意义上不是严格的单子，但与之有许多关键的相似之处：

```
fetch("https://api.example.com/data")
.then(response => response.json())
.then(data => console.log(data))
.catch(error => console.error(error));
```

Promise 中的 `.then()` 方法本质上就是 `chain` 操作，允许我们对异步任务进行排序。

在接下来的章节中，我们将演示 `Maybe` 和 `Either` 单子的实际应用，展示它们如何简化处理可能缺失的数据以及优雅地处理错误。

现在是时候总结我们发现的要点。

##### 关键要点

*   纯函数和不可变状态是可靠、可测试代码的基石，可防止对全局状态进行非预期的修改。
*   函数式编程的声明式特性简化了代码的理解并降低了复杂性。
*   函数是基本的构建块，而高阶函数、组合、管道和链式调用则增强了模块化和可复用性。
*   函子提供了一种安全机制，可以在任何数据类型上进行链式变换，而不会引起突变或副作用。
*   单子提供了一种结构化的方法来管理副作用和异步操作，促进了更清洁和更可预测的代码。

这些见解和决策已被记录在项目维基的“内部洁净代码宣言”中。

下一步是将这些函数式编程原则应用到 JavaScript 代码中。

## 用 JavaScript 进行函数式思考



### 作用域变量：`let` 和 `const`

函数式编程推崇不依赖外部上下文（状态）的纯、独立函数。因此，我们也必须选择合适的变量作用域或提升修饰符。

为了控制变量的作用域（块级、函数级或模块级）并避免污染全局作用域，推荐使用`let`和`const`代替`var`。我们添加到全局作用域的变量越多，可用内存就越少（全局变量的生命周期是整个应用程序的生命周期）。

当`var`出现在全局作用域中时，它会创建一个全局变量。

此外，它还会在`window`上创建一个同名全局属性：

```
var pageTitle = 'JavaScript is magic !';
console.log('pageTitle: ', window.pageTitle) // "pageTitle: ", "JavaScript is magic !"
```

任何用`var`声明的变量，之后都可以重新赋值或重新声明，而不会产生任何错误或异常：

```
var pageTitle = 'JavaScript is magic !';
console.log('pageTitle: ', pageTitle) // "pageTitle: ", "JavaScript is magic !"
pageTitle = 'Reassigned value !';
console.log('pageTitle: ', pageTitle) // "pageTitle: ", "Reassigned value !"
var pageTitle = 'Redeclared variable !';
console.log('pageTitle: ', pageTitle) // "pageTitle: ", "Redeclared variable !"
```

未使用任何作用域修饰符（无论是`var`、`let`还是`const`）赋值的变量，默认会成为全局变量：

```
pageHeading = "Variables without scope modifiers become global!"
console.log('pageHeading: ', window.pageHeading)//"pageHeading: ", "Variables without scope modifiers become global!"
```

让我们看一下这个对比表格。

**表 2-1**

`var`、`let`和`const`的对比

| 标签 | 全局作用域 (window) | 函数作用域 | 块级作用域 | 可重新赋值 | 可重新声明 |
| --- | --- | --- | --- | --- | --- |
| `var` | 是 | 是 | 否 | 是 | 是 |
| `let` | 否 | 是 | 是 | 是 | 否 |
| `const` | 否 | 是 | 是 | 否 | 否 |

少量代码便于理解：

```
const title = 'This variable cannot reassigned or redeclared';
title = 'This will throw an error !' // Uncaught TypeError: Assignment to constant variable.
const title = 'This will throw an error !' // Uncaught SyntaxError: Identifier 'title' has already been declared
let title = 'This variable can be reassigned but not redeclared';
title = 'This will run normally !'
let title = 'This will throw an error !' // Uncaught SyntaxError: Identifier 'title' has already been declared
```

将`const`用于数组和字典时有一个细微之处，意识到这一点很重要。尽管变量不能被重新赋值或重新声明，但它仍然可以被修改（它不是不可变的）：

```
const myTable = [1, 2, 3, 4];
console.log('myTable before: ', myTable) // "myTable before: ", [1, 2, 3, 4]
myTable.push(5);
console.log('myTable after: ', myTable) // "myTable after: ", [1, 2, 3, 4, 5]
const myDictionary = {
greeting: 'Hello',
marks: ['!', '?']
};
/*
"myDictionary before: ", {
greeting: "Hello",
marks: ["!", "?"]
}
*/
console.log('myDictionary before: ', myDictionary)
myDictionary.greeting = 'Hi!'
myDictionary.marks.push(';');
/*
"myDictionary after: ", {
greeting: "Hi!",
marks: ["!", "?", ";"]
}
*/
console.log('myDictionary after: ', myDictionary)
```

数组和字典不是常量；`const`关键字有点误导性：它并没有定义一个不可变的数组（或字典）。它定义的是对数组（或字典）的常量引用。因此，我们仍然可以改变常量数组（或字典）的元素。

#### 要点总结

我们来总结一下：

*   当不需要重新赋值时，建议使用`const`而非`let`，以确保代码中的用法清晰。
*   当变量需要重新赋值时，使用`let`。它常用于循环或数学算法中。
*   在 JavaScript 中，`const`变量在声明时必须被赋值。
*   不推荐使用`var`。
*   建议使用作用域修饰符。
*   注意在数组和字典中使用`const`的细微差别非常重要。

在探讨了如何限制变量的作用域和副作用之后，我们现在将研究如何通过箭头函数进一步强调声明式编程。

### 箭头函数

自 ES6 JavaScript 起，lambda 表达式和箭头函数已成为 JavaScript 的一部分。与常规函数表示法相比，Lambda 表达式通过将函数调用的结构缩减到最关键的部分，提供了显著的语法优势：

```
// 函数表达式
let doMultiplication = function(x, y) {
return x * y;
}
// 使用箭头函数
let doMultiplication = (x, y) => x * y;
```

箭头函数不能在所有情况下使用，因为：

*   它们没有自己的`this`或`super`绑定，不应被用作方法。
*   它们不能用作构造函数。
*   它们不能使用特殊的`arguments`关键字。

箭头函数不会创建自己的`this`绑定。在常规函数内部，关键字`this`指向它被调用时的函数。但是，箭头函数没有自己的`this`。因此，每当我们在箭头函数内部调用`this`时，它指向的是其父级作用域：

```
const user = {
name: 'Martin',
age: 200,
readUser: function() {
console.log(this)
}
}
/*
{
age: 200,
name: "Martin",
readUser: function() {
console.log(this)
}
}
*/
user.readUser();
const user = {
name: 'Martin',
age: 200,
readUser: () => {
console.log(this)
}
}
user.readUser(); // 这里的 this 指向 window 对象
```

箭头函数的另一个特性是它们不能用作构造函数：

```
const operation = (x,y) => x + y;
const subOperation = new operation(); // Uncaught TypeError: operation is not a constructor
```

箭头函数也不能使用特殊的`arguments`关键字：

```
const user = {
name: 'Martin',
age: 200,
displayGreeting: function (greeting) {
console.log(arguments);
console.log(`${greeting} ${this.name} !`)
}
}
/*
arguments: {
0: "Hi"
}
*/
user.displayGreeting('Hi'); // "Hi Martin !"
const user = {
name: 'Martin',
age: 200,
displayGreeting: (greeting) => {
console.log(arguments);
console.log(`${greeting} ${this.name} !`)
}
}
user.displayGreeting('Hi'); // Uncaught ReferenceError: arguments is not defined
```

箭头函数的最后一个方面是其声明方式：

**隐式返回：**

```
// 单行
const multiply = x => x * 2;
const square = num => num * num;
```

**某些情况下可以省略括号**

```
// 有参数
const add = (a, b) => a + b;
// 无参数
const greeting= () => console.log("Hi!");
// 单一参数可省略括号
const square = x => x * x;
```

**多行箭头函数：**

```
const sumSquared = (a, b) => {
const sum = a + b;
return sum * sum;
};
```

#### 要点总结

由于其简洁便捷的函数编写语法，箭头函数已成为现代 JavaScript 开发中的关键元素。它们清晰简洁的特性使得代码更具可读性，更易于维护。箭头函数被认为非常适合小而独立的任务。

箭头函数的全部力量通过其组合得以实现。

在下一节中，箭头函数的威力将与高阶函数和函数组合相结合。




### 高阶函数：抽象的基本单元

高阶函数是函数式编程语言的精髓。函数式程序不仅能操作常规数据结构，还能操作转换数据的函数。

这意味着函数既可以作为其他函数的参数，也可以作为其他函数的返回值。高阶函数就是那些使用其他函数作为参数，或返回函数的函数。

高阶函数可用于以下场景：

- 对数组的每个元素执行相同操作。这种情况下，我们将函数作为参数传递给 `map`、`filter`、`reduce` 等函数。
- 创建我们自己的控制抽象。
- 实现惰性求值器等机制。这种情况下，我们编写返回函数（闭包）的函数。

随着我们深入学习，我们将使用模式匹配和高阶函数来替代所有的 `if` 语句、`switch` 语句、`for` 语句或 `while` 语句。这能显著减小程序体积，有时还能让代码清晰得多。

假设后端返回了如下数据：

```
const products = [
{
"id": 1,
"title": "iPhone 9",
"description": "An apple mobile which is nothing like apple",
"price": 549,
"discountPercentage": 12.96,
"rating": 4.69,
"stock": 94,
"brand": "Apple",
"category": "smartphones",
"thumbnail": "https://i.dummyjson.com/data/products/1/thumbnail.jpg",
"images": [
"https://i.dummyjson.com/data/products/1/1.jpg",
"https://i.dummyjson.com/data/products/1/2.jpg",
"https://i.dummyjson.com/data/products/1/3.jpg",
"https://i.dummyjson.com/data/products/1/4.jpg",
"https://i.dummyjson.com/data/products/1/thumbnail.jpg"
]
},
{
"id": 3,
"title": "Samsung Universe 9",
"description": "Samsung's new variant which goes beyond Galaxy to the Universe",
"price": 1249,
"discountPercentage": 15.46,
"rating": 4.09,
"stock": 36,
"brand": "Samsung",
"category": "smartphones",
"thumbnail": "https://i.dummyjson.com/data/products/3/thumbnail.jpg",
"images": [
"https://i.dummyjson.com/data/products/3/1.jpg"
]
},
{
"id": 10,
"title": "HP Pavilion 15-DK1056WM",
"description": "HP Pavilion 15-DK1056WM Gaming Laptop 10th Gen Core i5, 8GB, 256GB SSD, GTX 1650 4GB, Windows 10",
"price": 1099,
"discountPercentage": 6.18,
"rating": 4.43,
"stock": 89,
"brand": "HP Pavilion",
"category": "laptops",
"thumbnail": "https://i.dummyjson.com/data/products/10/thumbnail.jpeg",
"images": [
"https://i.dummyjson.com/data/products/10/1.jpg",
"https://i.dummyjson.com/data/products/10/2.jpg",
"https://i.dummyjson.com/data/products/10/3.jpg",
"https://i.dummyjson.com/data/products/10/thumbnail.jpeg"
]
},
{
"id": 16,
"title": "Hyaluronic Acid Serum",
"description": "L'OrÃ©al Paris introduces Hyaluron Expert Replumping Serum formulated with 1.5% Hyaluronic Acid",
"price": 19,
"discountPercentage": 13.31,
"rating": 4.83,
"stock": 110,
"brand": "L'Oreal Paris",
"category": "skincare",
"thumbnail": "https://i.dummyjson.com/data/products/16/thumbnail.jpg",
"images": [
"https://i.dummyjson.com/data/products/16/1.png",
"https://i.dummyjson.com/data/products/16/2.webp",
"https://i.dummyjson.com/data/products/16/3.jpg",
"https://i.dummyjson.com/data/products/16/4.jpg",
"https://i.dummyjson.com/data/products/16/thumbnail.jpg"
]
},
{
"id": 17,
"title": "Tree Oil 30ml",
"description": "Tea tree oil contains a number of compounds, including terpinen-4-ol, that have been shown to kill certain bacteria,",
"price": 12,
"discountPercentage": 4.09,
"rating": 4.52,
"stock": 78,
"brand": "Hemani Tea",
"category": "skincare",
"thumbnail": "https://i.dummyjson.com/data/products/17/thumbnail.jpg",
"images": [
"https://i.dummyjson.com/data/products/17/1.jpg",
"https://i.dummyjson.com/data/products/17/2.jpg",
"https://i.dummyjson.com/data/products/17/3.jpg",
"https://i.dummyjson.com/data/products/17/thumbnail.jpg"
]
}
]
```

接下来，我们将观察这些数据经历的各种转换。

#### 创建我们自己的控制抽象

我们来看这个神奇的“transform”函数：

```
const transform = (array, f) => {
const arrayCopy = [
...array || [],
];
if (arrayCopy && arrayCopy.length && f) {
for (let i = 0; i < arrayCopy.length; i++) {
arrayCopy[i] =  f(arrayCopy[i]);
}
}
return arrayCopy;
}
```

`transform` 是一个高阶函数，它接收 `f`（一个函数）作为参数。它将遍历数组并对其元素应用函数的代码抽象了出来。

![图 2-18](img/607182_1_En_2_Fig18_HTML.jpg)

图 2-18

“transform”函数的工作过程

`transform` 也是一个纯函数，因为我们返回的是数组的副本，而非修改原始数组。

我们选择创建一个通用的高阶函数来抽象循环，而不是重复编写相同的代码。通过精简、准确地将代码缩减到最核心的部分（转换），代码变得声明式且清晰。

“transform”函数在 JavaScript 中已通过数组的 `map` 函数原生实现。让我们来看一下。



### 使用 `map` 转换数组数据

`map` 是一个高阶函数，它接受一个函数作为参数。它会遍历数组的每个元素，并对每个元素调用一次该函数，传入元素值作为参数。随后将这些函数调用的结果汇总到一个新数组中。

![](img/607182_1_En_2_Fig19_HTML.jpg)

图 2-19 `map` 函数语法

你可能会注意到，循环、转换和赋值是在一行内完成的，这构成了一种称为**表达式**的结构。

**表达式 vs. 语句：**

- **表达式**是一段能求值为单个值的代码。
- **语句**是一段执行操作但不产生值的代码。

以下示例阐明了语句和表达式的区别。下面是一个 `if` 语句的例子：

```
let x;
if (y >= 0) {
    x = y;
} else {
    x = -y;
}
```

上述语句等价于下面的表达式：

```
const x = (y >= 0 ? y : -y);
```

因为 `map` 最终求值为一个单一值，我将这种模式称为“作为表达式的循环”，因为它等价于“for 语句”。因此，调用 `map` 却不使用其返回的数组是一种反模式（因为它会创建一个新数组）。

函数式编程与其他编程范式不同，它基于**转换**而非**变异**（创建而非改变），这对于避免副作用至关重要。这一点同样适用于 `map`。

![](img/607182_1_En_2_Fig20_HTML.jpg)

图 2-20 `map` 属性

让我们回到例子中进行更多练习。要显示产品列表，我们只需要以下数据：

```
{
    "id": 1,
    "title": "iPhone 9",
    "description": "An apple mobile which is nothing like apple",
    "price": 549,
    "discountPercentage": 12.96,
    "rating": 4.69,
    "stock": 94,
    "brand": "Apple",
    "category": "smartphones",
    "thumbnail": "https://i.dummyjson.com/data/products/1/thumbnail.jpg",
}
```

同时，我们需要根据这些字段计算折扣后的价格：

```
"price": 549,
"discountPercentage": 12.96
```

这里有两种实现方法，一种是指令式的，另一种是声明式的：

| 指令式 | 声明式 |
| --- | --- |
| `const imperativeTransformation = (data) => {`<br>`const newData = [];`<br>`for (let i = 0; i < data.length; i++) {`<br>`const item = data[i];`<br>`newData.push({`<br>`"id": item.id,`<br>`"title": item.title,`<br>`"description": item.description,`<br>`"price": item.price,`<br>`"discountPrice": item.discountPercentage * item.price,`<br>`"rating": item.rating,`<br>`"stock": item.stock,`<br>`"brand": item.brand,`<br>`"category": item.category,`<br>`"thumbnail": item.thumbnail,`<br>`})`<br>`}`<br>`return newData;`<br>`}` | `const declarativeTransformation = (data) =>`<br>`data.map(item => ({`<br>`"id": item.id,`<br>`"title": item.title,`<br>`"description": item.description,`<br>`"price": item.price,`<br>`"discountPrice": item.discountPercentage * item.price,`<br>`"rating": item.rating,`<br>`"stock": item.stock,`<br>`"brand": item.brand,`<br>`"category": item.category,`<br>`"thumbnail": item.thumbnail,`<br>`}))` |

声明式方法的魔力在于我们直击要点。我们专注于核心任务：转换数组，并将最优的迭代方式交由编译器处理。同样，我们不再需要中间数组来防止原始数组被篡改。`map` 会自动创建一个新数组。代码行数大大减少！

上述声明式函数可以重写为：

```
const transformProduct = item => ({
    "id": item.id,
    "title": item.title,
    "description": item.description,
    "price": item.price,
    "discountPrice": item.discountPercentage * item.price,
    "rating": item.rating,
    "stock": item.stock,
    "brand": item.brand,
    "category": item.category,
    "thumbnail": item.thumbnail,
});
const decalarativeTransformation = (data) => data.map(transformProduct);
```

这种方式便于复用 `transformProduct` 函数并能单独对其进行测试：我们将循环与内部处理逻辑分离。

数组操作不仅仅涉及改变元素，还包括移除不需要的元素或根据条件对元素进行归集。接下来我们看看这一点。

### 使用 `reduce` 对数组结果进行分组

回到产品列表，假设现在我们需要按类别对产品进行分组：

```
/*
{
    "smartphones": [{}],
    "laptops": [{}],
    "skincare": [{}],
}
*/
```

我们始终保持声明式风格，倾向于编写更少、更直接的代码以增强可读性：

```
const groupedProducts = (data) => data.reduce((accumulator, currentValue) => {
    if(!accumulator[currentValue.category]){
        accumulator[currentValue.category] = [];
    }
    accumulator[currentValue.category].push(currentValue);
    return accumulator;
}, {})
console.log('groupedProducts: ', groupedProducts(products));
```

这不是玩笑，你只需要这几行代码！让我们慢慢理解。

`reduce` 是一个高阶函数，它可以将数组中的元素压缩成单个值（`groupedProducts`）：

- **累加器（accumulator）**：包含上一次迭代计算得到的值。在第一次迭代中，如果提供了 `initialValue`，累加器将被设置为该初始值。
- **当前值（currentValue）**：数组中正在处理的当前元素的值。
- **转换函数**：对累加器和当前元素执行某些操作，并返回结果，该结果将成为下一次迭代的累加器新值。

```
const groupedValues = originalArray
    .reduce((accumulator, currentValue) => {//转换函数}, initialValue)
```

`map` 和 `reduce` 都是“应用于全部”的操作，这意味着它们无法被中途终止，也就是说它们会遍历整个数组。

然而，在某些情况下，我们并不想处理数据结构中的所有元素，并且希望避免任何 `null` 或 `undefined` 对象。

在计算之前能够从列表中移除或过滤特定元素，将显著提升性能。下一节将讨论这一主题。

### 使用 `filter` 过滤掉不想要的元素

我们坚持之前对声明式代码的理解：简洁、易读、易维护。这次我们的重点是筛选出属于 'skincare'（护肤品）类别的产品：

```
const isSkinCareProduct = item => item.category === 'skincare';
const skinCareProducts = data => data.filter(isSkinCareProduct);
console.log('skinCareProducts: ', skinCareProducts(products))
```

`filter` 操作接收一个数组作为输入，并使用选择标准（一个谓词函数）从原数组中生成一个可能更小的子集：

```
const filteredNewArray = originalArray.filter(item => predicate(item))
```

数组中的每个成员都通过 `filter` 接受的谓词函数进行包含性测试。如果谓词返回 `true`，则该元素会保留在结果中；否则，它会被跳过。请注意，`map` 和 `filter` 都是高阶函数，它们会基于现有数组返回一个新数组。



### 链式调用：对数组执行顺序操作

对于仅计算护肤品折扣价格的操作，您有何看法？是否有高效实现的建议？让我们来看看：

```
const transformProduct = item => ({
"id": item.id,
"title": item.title,
"description": item.description,
"price": item.price,
"discountPrice": item.discountPercentage * item.price,
"rating": item.rating,
"stock": item.stock,
"brand": item.brand,
"category": item.category,
"thumbnail": item.thumbnail,
});
const isSkinCareProduct = item => item.category === 'skincare'
const transformSkinCareProducts = (data) => data
.filter(isSkinCareProduct)
.map(transformProduct);
console.log('newData : ', transformSkinCareProducts(products))
```

确实，我们以声明式、简洁且可读的方式组合（或者说复合）了 `map` 和 `filter` 两种处理过程。这种复合或链式调用的过程是通过 **“.”（点号）** 来实现的。

值得一提的是，`filter` 和 `map` 之间的链式调用每次都会遍历整个数组，这与流机制（按需处理）有所不同。不过，借助生成器，我们仍然可以对数组进行“惰性”转换。我们将在后续章节中探讨这一点。

现在，让我们继续探索 JavaScript 为数组声明式操作提供了哪些功能。

### every/some

现在，如果我想知道**所有产品的库存是否都大于零**，如何以声明式且高效的方式实现？有两种方法：

| 使用 filter | 使用 every |
| --- | --- |
| `const hasStock = item => item.stock > 0;`<br>`const productsWithStock = products.filter(hasStock);`<br>`const isAllProductsWithStock = (`<br>  `productsWithStock.length === products.length`<br>`);`<br>`console.log('isAllProductsWithStock: ', isAllProductsWithStock); // true` | `const hasStock = item => item.stock > 0;`<br>`const isEveryProductsWithStock = products.every(hasStock);`<br>`console.log('isEveryProductsWithStock: ', isEveryProductsWithStock); // true` |

你发现 `every` 的神奇之处了吗？尝试用 `every` 替代 `filter`，如果数组中的**每个**元素都满足条件（谓词），它会立即返回 `true` 或 `false`。

现在，我们想知道产品列表中是否**至少有一款“iPhone 9”**。以声明式且高效的方式实现的最佳方法是什么？

这里我们需要至少存在一款 iPhone 9 来验证搜索结果。在这种情况下，不能使用 `every` 作为搜索方法。让我们来分析一下：

| 使用 filter | 使用 some |
| --- | --- |
| `const isIphone9 = item => item.title === 'iPhone 9';`<br>`const allIphone9Products = products.filter(isIphone9);`<br>`const hasAnIphone9 = allIphone9Products.length > 0;`<br>`console.log('hasAnIphone9: ', hasAnIphone9); // true` | `const hasSomeIphone9 = products.some(isIphone9);`<br>`console.log('hasSomeIphone9: ', hasSomeIphone9); // true` |

`some()` 会检查数组中是否至少有一个元素满足谓词函数的条件。该方法返回一个布尔值，可以是 `true` 或 `false`。与 `some()` 类似，`every()` 也根据给定的测试函数返回一个布尔值。然而，`every()` 检查的是数组中**所有**元素是否都满足指定条件。

`some()` 和 `every()` 都会短路，这意味着一旦找到最终答案，它们就会停止遍历数组。这与 `filter()` 不同，后者必须遍历整个数组。

在提供的示例中，`some()` 一旦发现数组中第一个匹配“iPhone 9”的元素，就会停止遍历。`every()` 一旦找到数组中第一个库存不大于零的元素，就会停止遍历。

这是一种高效且最优的策略，尤其是在数组包含大量元素时：它在最佳情况下避免了遍历所有元素的必要。

### JavaScript 数组方法的时间与空间复杂度

让我们看看这个汇总表。

**表 2-2**

**JavaScript 数组的时间与空间复杂度**

| 方法 | 最佳情况时间 | 最佳情况空间 | 最坏情况时间 | 最坏情况空间 |
| --- | --- | --- | --- | --- |
| `map` | O(n) | O(n) | O(n) | O(n) |
| `filter` | O(n) | O(1) | O(n) | O(n) |
| `reduce` | O(n) | O(1) (规约为原始类型) | O(n) | O(n) (规约为非原始类型) |
| `some` | O(1) (首个匹配项在索引 0) | O(1) (始终为布尔值) | O(n) (没有匹配谓词的元素) | O(1) (始终为布尔值) |
| `every` | O(1) (首个不匹配项在索引 0) | O(1) (始终为布尔值) | O(n) (没有匹配谓词的元素) | O(1) (始终为布尔值) |

请注意，在此表中，我假设高阶函数内部的处理不会增加另一层复杂度，即我们没有第二层迭代。

同样，不建议在高阶函数内部嵌套迭代。相反，应尝试应用我们之前学到的技巧：将内部处理块提取到单独的函数中、组合、链式调用等。

链式调用技术非常神奇，因为它允许我们创建每行最大复杂度为 O(n) 的代码行，最终复杂度合计为 O(n + n) = O(2\*n) = O(n)：

```
const transformSkinCareProducts = (data) => data
.filter(isSkinCareProduct) // O(n)
.map(transformProduct); // O(n)
```

为了在可读性和性能之间取得良好平衡，请考虑拆分或链式调用循环，而不是嵌套它们。

通过将代码拆分为不同的函数，可以更容易地定位缺陷部分并进行相应改进。不要害怕拆分和组合函数。

##### 关键要点

组合是任何复杂系统的核心。就像汽车出现故障时，通过诊断可以很容易地隔离原因，单独修复或更换有缺陷的部件，而不是更换整辆车。

函数式编程提供了一系列简化代码的方法：

*   采用声明式方法，可以将代码缩减到最核心的部分。
*   使用高阶函数简化命令式和迭代式方法。
*   通过链式调用组合对数组的小型处理。
*   将循环的内部处理提取到单独的函数中。

请注意，我们作为开发者的角色不是编写大量代码（我们的语境是技术性的，而非文学性的），而是用最少的代码创建最有效且可读性最高的程序。

机器的运行将由我们编写的程序决定。我们的思考将通过机器反映出来。在执行和运行时期间，不会有任何东西被发明或创造。最优的代码将确保最优的执行。反之亦然。我们代码的复杂程度和清晰度将对未来的使用者显而易见。拥有这些思考至关重要。

> *物质不灭，能量守恒，一切皆在转化。*
> 
> ——安托万·拉瓦锡

我们仍在探索声明式代码编写技巧。接下来让我们探索其他功能，如扩展运算符、可选链、空值合并运算符等。

### JavaScript 中的元编程

JavaScript 元编程利用了代理和反射的概念，使开发者能够在运行时操控对象的行为。这是通过使用 ECMAScript 6 中引入的 `Proxy` 和 `Reflect` 对象来实现的。



#### 代理（Proxy）

JavaScript 中的代理是一个对象，它包装另一个对象（目标对象）并拦截对目标对象执行的操作。这种拦截由陷阱（trap）处理，陷阱即定义在处理程序（handler）对象中的方法。一些常见的陷阱包括：

- `get(target, property, receiver)`：拦截属性访问
- `set(target, property, value, receiver)`：拦截属性赋值
- `has(target, property)`：拦截 `in` 操作符
- `deleteProperty(target, property)`：拦截属性删除
- `ownKeys(target)`：拦截属性列表的访问

**示例：**

```
const target = { age: 25 };
const handler = {
  set: function (obj, prop, value) {
    if (prop === "age" && (typeof value !== "number" || value < 0)) {
      throw new TypeError("Age must be a positive number");
    }
    obj[prop] = value;
  }
};
const proxy = new Proxy(target, handler);
proxy.age = 30; // 正常工作
proxy.age = -5; // 抛出 TypeError
```

这个代理确保 `age` 属性只能被设置为正数，从而维持对象状态的一致性。

#### 反射（Reflection）

`Reflect` 对象提供了一系列静态方法，这些方法镜像了代理所拦截的基本对象操作的行为。这些方法有助于简化代理的实现，并使代码更易读、更易维护。一些常用的 `Reflect` 方法包括：

- `Reflect.get(target, property, receiver)`：获取属性的值
- `Reflect.set(target, property, value, receiver)`：设置属性的值
- `Reflect.has(target, property)`：返回一个布尔值，指示属性是否存在
- `Reflect.deleteProperty(target, property)`：删除一个属性
- `Reflect.ownKeys(target)`：返回一个属性键的数组

**示例：**

```
const target = { a: 1, b: 2 };
const handler = {
  get: function (obj, prop, receiver) {
    console.log(`Getting ${prop}`);
    return Reflect.get(obj, prop, receiver);
  }
};
const proxy = new Proxy(target, handler);
console.log(proxy.a); // 输出: Getting a
//         1
```

#### 代理和反射的用例

##### 验证

代理可以在设置属性值之前强制执行规则。这有助于维持对象状态的一致性和有效性。

```
const target = { age: 25 };
const handler = {
  set: function (obj, prop, value) {
    if (prop === "age" && (typeof value !== "number" || value < 0 || value > 120)) {
      throw new TypeError("Age must be a positive number between 0 and 120");
    }
    obj[prop] = value;
    return true;
  }
};
const proxy = new Proxy(target, handler);
proxy.age = 30; // 正常工作
proxy.age = -5; // 抛出 TypeError
proxy.age = 130; // 抛出 TypeError
```

这确保了赋给 `age` 属性的任何值都必须是一个在合理范围内的正数。

##### 日志记录与性能分析

代理可以拦截方法调用和属性访问，以记录活动或测量性能。

```
const target = {
  add: function (x, y) {
    return x + y;
  }
};
const handler = {
  get: function (obj, prop) {
    if (typeof obj[prop] === "function") {
      return function (...args) {
        console.log(`Calling ${prop} with arguments: ${args}`);
        const start = Date.now();
        const result = objprop;
        console.log(`Finished ${prop} in ${Date.now() - start}ms`);
        return result;
      };
    }
    return obj[prop];
  }
};
const proxy = new Proxy(target, handler);
console.log(proxy.add(1, 2)); // 记录方法调用和执行时间
```

此示例记录了方法名称和执行时间，为性能分析和调试提供了有用的信息。

##### 不可变性

代理可以创建只读或一次性写入的属性，确保某些值在设置后无法修改。

```
const target = { a: 1, b: 2 };
const readOnlyHandler = {
  set: function (obj, prop, value) {
    throw new TypeError("Object is read-only");
  }
};
const writeOnceHandler = {
  set: function (obj, prop, value) {
    if (Object.prototype.hasOwnProperty.call(obj, prop)) {
      throw new TypeError("Property has already been set");
    }
    obj[prop] = value;
    return true;
  }
};
const readOnlyProxy = new Proxy(target, readOnlyHandler);
const writeOnceProxy = new Proxy(target, writeOnceHandler);
readOnlyProxy.a = 3; // 抛出 TypeError
writeOnceProxy.a = 3; // 正常工作
writeOnceProxy.a = 4; // 抛出 TypeError
```

##### 动态对象组合

代理允许创建具有动态属性和方法的对象，这对于设计灵活的 API 和库尤其有用。

```
let handler = {
  get: (target, name) => target[name] || (() => {
    let composedObject = {}
    Object.assign(composedObject, target, {
      [name]() {
        return target[name].apply(this, arguments);
      }
    });
    return composedObject;
  })
};
let object = new Proxy({}, handler);
object.add = (a, b) => a + b;
console.log(object.add(1, 2)); // 输出 3
```

#### 安全性

代理可以通过控制对敏感对象属性的访问并防止未经授权的修改来增加安全层。

```
const sensitiveData = {
  secret: "TopSecretData"
};
const handler = {
  get: function (obj, prop) {
    if (prop === "secret") {
      throw new Error("Access to this property is denied");
    }
    return obj[prop];
  },
  set: function (obj, prop, value) {
    if (prop === "secret") {
      throw new Error("Modification of this property is denied");
    }
    obj[prop] = value;
    return true;
  }
};
const proxy = new Proxy(sensitiveData, handler);
console.log(proxy.secret); // 抛出错误
proxy.secret = "NewSecretData"; // 抛出错误
```

### 元编程的注意事项

#### 调试

元编程可能使代码更难调试，因为代理引入的间接性可能会模糊执行流程。例如，如果代理拦截了属性访问并对其进行了修改，那么理解属性值在何处以及为何发生变化可能具有挑战性。

#### 性能

使用代理可能会带来性能开销。每个被拦截的操作（例如属性访问、方法调用）都涉及额外的处理，这可能会减慢应用程序的速度。务必谨慎使用代理，尤其是在代码的性能关键部分。

#### 安全性

虽然代理可以通过限制对敏感属性的访问来增强安全性，但它们也可能被滥用。例如，一个实现不佳的代理可能会意外暴露敏感数据或制造安全漏洞。至关重要的是要全面审查和测试代理处理程序，以确保它们不会引入漏洞。

总之，使用代理和反射的 JavaScript 元编程为动态行为和控制对象提供了强大的工具。然而，它需要仔细考虑潜在的调试挑战、性能影响和安全影响。



### 使用展开运算符创建浅拷贝

正如我们之前所见，为了高效地创建副本，我们最初会选择“浅拷贝”，直到有“深拷贝”的需求。在大多数情况下，浅拷贝就足够了。

得益于 JavaScript 中的 `Spread` 运算符，我们可以用简洁的方式创建数组或对象的浅拷贝。

**对象的浅拷贝：**

```javascript
const baseTheme = {
  palette: {
    primary: {
      main: '#ff4400',
    },
    secondary: {
      light: '#0066ff',
      main: '#0044ff',
      contrastText: '#ffcc00',
    },
  },
  typography: {
    fontSize: 12,
    fontFamily: [
      'Roboto',
      'Arial',
      'sans-serif',
    ],
  },
  button: {
    background: 'linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)',
    borderRadius: 3,
    border: 0,
    color: 'white',
    height: 48,
    padding: '0 30px',
    boxShadow: '0 3px 5px 2px rgba(255, 105, 135, .3)',
  }
}
const newTheme = {
  ...baseTheme, // 我们从 baseTheme 复制所有内容
  typography: {
    fontSize: 16,
    fontFamily: [
      'Roboto',
      'Arial',
    ],
  }, // 我们自定义所有 typography 属性
}
const otherNewTheme = {
  ...baseTheme, // 我们从 baseTheme 复制所有内容
  typography: {
    ...baseTheme.typography,
    fontSize: 18,
  }, // 我们只自定义 typography 的 fontSize 属性
}
/*
typography: {
  fontFamily: ["Roboto", "Arial", "sans-serif"],
  fontSize: 12
}
*/
console.log('baseTheme: ', baseTheme);
/*
typography: {
  fontFamily: ["Roboto", "Arial"],
  fontSize: 16
}
*/
console.log('newTheme: ', newTheme);
/*
typography: {
  fontFamily: ["Roboto", "Arial", "sans-serif"],
  fontSize: 18
}
*/
console.log('otherNewTheme: ', otherNewTheme);
```

**数组的浅拷贝：**

```javascript
const themes = [
  baseTheme,
  newTheme,
]
const copyThemes = [
  ...themes, // 我们创建了 themes 的浅拷贝
  otherNewTheme, // 然后添加一个新元素
]
/*
{
  background: "linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)",
  border: 0,
  borderRadius: 3,
  boxShadow: "0 3px 5px 2px rgba(255, 105, 135, .3)",
  color: "white",
  height: 48,
  padding: "0 30px"
}
*/
console.log('themes before: ', themes[0].button);
/*
{
  background: "linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)",
  border: 0,
  borderRadius: 3,
  boxShadow: "0 3px 5px 2px rgba(255, 105, 135, .3)",
  color: "white",
  height: 48,
  padding: "0 30px"
}
*/
console.log('copyThemes before: ', copyThemes[0].button);
const firstTheme = copyThemes[0];
firstTheme.button = {}; // 原数组和副本数组都会受到此更改的影响
/*
{}
*/
console.log('themes after: ', themes[0].button);
/*
{}
*/
console.log('copyThemes after: ', copyThemes[0].button);
```

以下是关于数组所发生情况的详细说明：

- 当我们创建一个新数组时，JavaScript 会将其存储在一个特定的内存位置。
- 如果我们创建该数组的一个或多个副本，每个副本都只是原始数组所分配内存位置的别名。
- 对副本或原始数组所做的任何更改都会导致所有地方都发生更改。

在处理对象数组时，务必注意这一点。

然后你会问我，如何才能修改对象的嵌套属性而不改变原始对象。让我们来看看：

```javascript
const firstTheme = {
  ...copyThemes[0],
  button: {
    ...copyThemes[0].button,
    newProperty: "我是新创建的",
  }
};
/*
{
  background: "linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)",
  border: 0,
  borderRadius: 3,
  boxShadow: "0 3px 5px 2px rgba(255, 105, 135, .3)",
  color: "white",
  height: 48,
  padding: "0 30px"
}
*/
console.log('themes after: ', themes[0].button);
/*
{
  background: "linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)",
  border: 0,
  borderRadius: 3,
  boxShadow: "0 3px 5px 2px rgba(255, 105, 135, .3)",
  color: "white",
  height: 48,
  newProperty: "我是新创建的",
  padding: "0 30px"
}
*/
console.log('firstTheme: ', firstTheme.button);
```

`map` 和 `Spread` 的结合在更改所有数组元素时非常有效：

```javascript
const anotherCopyThemes = themes.map(theme => ({
  ...theme,
  button: {
    ...theme.button,
    newProperty: "我是新创建的",
  }
}))
/*
"themes after: ", {
  background: "linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)",
  border: 0,
  borderRadius: 3,
  boxShadow: "0 3px 5px 2px rgba(255, 105, 135, .3)",
  color: "white",
  height: 48,
  padding: "0 30px"
}
*/
console.log('themes after: ', themes[0].button);
/*
"anotherCopyThemes: ", {
  background: "linear-gradient(45deg, #FE6B8B 30%, #FF8E53 90%)",
  border: 0,
  borderRadius: 3,
  boxShadow: "0 3px 5px 2px rgba(255, 105, 135, .3)",
  color: "white",
  height: 48,
  newProperty: "我是新创建的",
  padding: "0 30px"
}
*/
console.log('anotherCopyThemes: ', anotherCopyThemes[0].button);
```

虽然看起来可能有些繁琐，但这种方法很有效，尤其是对于大型数组。我们不是重新创建所有内容，而是在内存中创建小的片段。这也确保了创建副本的性能不会受到影响。

既然我们已经了解了关于数组和对象的几个技巧，现在是时候继续研究代码的其他方面了。我认为最值得探讨的话题是用声明式代码块替换命令式的 `if/else/switch` 代码块。让我们来看看。



### 使用“或”逻辑的可选链：带默认值的安全访问

在 JavaScript 中，长链的属性访问在遇到 `null` 或 `undefined` 时会引发错误。每一步都检查属性是否存在，很容易导致深层嵌套的 `if` 语句结构或冗长的 `if` 条件：

```javascript
const user = {
  "id": 1,
  "firstName": "Terry",
  "lastName": "Medhurst",
  "age": 50,
  "gender": "male",
  "email": "atuny0@sohu.com",
  "phone": "+63 791 675 8914",
  "birthDate": "2000-12-25",
  "company": {
    "address": {
      "address": "629 Debbie Drive",
      "city": "Nashville",
      "coordinates": {
        "lat": 36.208114,
        "lng": -86.58621199999999
      },
      "postalCode": "37076",
      "state": "TN"
    },
    "department": "Marketing",
    "name": "Blanda-O'Keefe",
    "title": "Help Desk Operator"
  }
};
// 我们希望安全地展示：
// user.company.address.street 或 'no company street' (如果属性为空)
// user.company.address.city 或 'no company city' (如果属性为空)
// user.company.address.postalCode 或 'no company postalCode' (如果属性为空)
// 如果 user.company.address 未定义: 'no company address'
let companyStreet = '';
let companyCity = '';
let companyPostalCode = '';
let errorMessage = '';
if(user && user.company && user.company.address){
  if(!user.company.address.street || !user.company.address.street.length){
    errorMessage += 'no company street';
  }else {
    companyStreet = user.company.address.street;
  }
  if(!user.company.address.city || !user.company.address.city.length){
    errorMessage += 'no company city';
  }else {
    companyCity = user.company.address.city;
  }
  if(!user.company.address.postalCode || !user.company.address.postalCode.length){
    errorMessage += 'no company postalCode';
  }else {
    companyPostalCode = user.company.address.street;
  }
}else {
  errorMessage = 'no company address';
}
/*
{
  companyCity: "",
  companyPostalCode: "",
  companyStreet: "",
  errorMessage: "no company address"
}
*/
console.log({
  companyStreet,
  companyCity,
  companyPostalCode,
  errorMessage,
})
/*
"street": null,
{
  companyCity: "Nashville",
  companyPostalCode: undefined,
  companyStreet: "no company street",
  errorMessage: ""
}
*/
console.log({
  companyStreet,
  companyCity,
  companyPostalCode,
  errorMessage,
})
```

这段代码的唯一目的是显示属性值或默认值！我们能做得更好吗？

```javascript
let companyStreet = user?.company?.address?.street || 'no company street';
let companyCity = user?.company?.address?.city || 'no company city';
let companyPostalCode = user?.company?.address?.postalCode || 'no company postalCode';
let errorMessage = user?.company?.address || 'no company address';
/*
{
  companyCity: "Nashville",
  companyPostalCode: "629 Debbie Drive",
  companyStreet: "629 Debbie Drive",
  errorMessage: ""
}
*/
console.log({
  companyStreet,
  companyCity,
  companyPostalCode,
  errorMessage,
})
/*
"company": null
{
  companyCity: "no company city",
  companyPostalCode: "no company postalCode",
  companyStreet: "no company street",
  errorMessage: "no company address"
}
*/
console.log({
  companyStreet,
  companyCity,
  companyPostalCode,
  errorMessage,
})
```

哦，没错，正是这样！我们在一行代码中完成了所有操作：检查、赋值属性值（如果不是默认值，则使用逻辑运算符 `||` 后面的代码）。

可选链（`?.`）运算符可以安全地访问对象的属性。如果被访问的对象或属性为 `undefined` 或 `null`，表达式会短路并求值为 `undefined`，而不会抛出错误（即，如果左操作数为 `null` 或 `undefined`，则不会对表达式进行求值）。对于动态属性，这非常有用。

可选链运算符有几个有趣的特性，包括短路、堆叠和可选删除：

- **短路** 意味着如果可选链运算符提前返回，则不会对表达式的其余部分进行求值。
- **堆叠** 意味着可以在属性访问序列中应用多个可选链运算符（`user?.company?.address`）。
- **可选删除** 意味着可以将 `delete` 运算符与可选链结合使用（`delete company?.address;`）。

在理解了如何移除访问嵌套属性并为空值（`null`、`undefined` 等）赋予默认值的嵌套 `if`/`else` 语句块之后，在接下来的部分中，我们将探索如何用一种优雅的“Maybe”来替换嵌套的条件转换。

### Maybe：“如果(不为空)则”作为表达式

`Maybe` 单子是一个强大的工具，能够以函数式和声明式的方式处理可空值。它允许我们表达条件逻辑，而无需显式使用 `if` 语句，使我们的代码更加简洁且更易于推理。

#### 空值检查的问题

在 JavaScript 中，经常会遇到可能为 `null` 或 `undefined` 的值。传统的错误处理通常涉及嵌套的 `if` 语句，在访问属性或调用方法之前检查 `null` 值。这可能导致冗长且容易出错的代码。

#### Maybe 解决方案

`Maybe` 单子提供了一种更优雅的解决方案。它表示一个可能存在也可能不存在的值。我们可以将其想象成一个盒子，里面要么包含一个值，要么是空的。

```javascript
class Maybe {
  constructor(value) {
    this._value = value;
  }
  static of(value) {
    return new Maybe(value);
  }
  map(fn) {
    if (this.isNothing()) return Maybe.of(null);
    return Maybe.of(fn(this._value));
  }
  isNothing() {
    return this._value === null || this._value === undefined;
  }
  getOrElse(defaultValue) {
    return this.isNothing() ? defaultValue : this._value;
  }
}
```

**示例：安全属性访问**

```javascript
const user = { address: { street: "123 Main St" } };
const streetName = Maybe.of(user)
  .map(u => u.address)
  .map(a => a.street)
  .getOrElse("Unknown Street");
```

在这个例子中，我们使用 `Maybe` 单子来安全地访问 `user` 对象的 `street` 属性。如果 `user` 或 `address` 为 `null` 或 `undefined`，`map` 操作将会短路，`getOrElse` 方法将提供一个默认值。

#### 优点

- **简洁性：** 无需使用嵌套的 `if` 语句。
- **可读性：** 清晰表达了处理可空值的意图。
- **可组合性：** `chain` 方法允许我们在可能为 `null` 的值上组合多个操作。

### Either：“如果/否则”作为表达式

`Either` 单子是一个多功能的工具，用于处理错误以及表示可能有两种结果的计算：成功的结果（`Right`）或失败的结果（`Left`）。

#### 传统错误处理的问题

JavaScript 中传统的错误处理通常涉及抛出和捕获异常，或使用 `if`/`else` 语句来检查错误条件。这可能导致代码难以阅读和推理。



#### Either 解决方案

`Either` 单子提供了一种更结构化的错误处理方式。它表示一个值要么是 `Right`（成功），要么是 `Left`（失败）。

```javascript
class Either {
  constructor(value) {
    this._value = value;
  }
  static of(value) {
    return new Right(value);
  }
  static Left(value) {
    return new Left(value);
  }
  chain(fn) {
    return this.isLeft() ? this : fn(this._value);
  }
  isLeft() {
    return this instanceof Left;
  }
  getOrElse(defaultValue) {
    return this.isLeft() ? defaultValue : this._value;
  }
}
class Left extends Either {
  map(_) {
    return this; // 左值不会被转换
  }
}
class Right extends Either {
  map(fn) {
    return Either.of(fn(this._value));
  }
}
```

此代码定义了一个 `Either` 类，它可以表示成功的值（`Right`）或失败的值（`Left`）。它包含以下方法：

- `of(value)`：创建一个包含给定值的新 `Right` 实例
- `Left(value)`：创建一个包含给定值（通常是一个错误消息）的新 `Left` 实例
- `chain(fn)`：如果该实例是 `Right`，则将给定的函数 `fn` 应用于包装的值；如果该实例是 `Left`，则原样返回该 `Left`
- `isLeft()`：如果实例是 `Left` 则返回 `true`，否则返回 `false`
- `getOrElse(defaultValue)`：如果实例是 `Right`，则返回包装的值；如果是 `Left`，则返回 `defaultValue`。

`Left` 和 `Right` 类是 `Either` 的子类，它们重写了 `map` 方法，以便为成功值和错误值提供不同的行为。`Left` 实例的 `map` 方法仅原样返回该 `Left`，而 `Right` 实例的 `map` 方法则将给定的函数应用于包装的值，并返回一个包含结果的新 `Right`。

#### 示例：除法函数中的错误处理

```javascript
const divide = (x, y) =>
  y === 0 ? Either.Left("Division by zero") : Either.of(x / y);
const result = divide(10, 2)
  .map(x => x + 5)
  .getOrElse("Error occurred"); // Right(7.5)
const errorResult = divide(10, 0)
  .map(x => x + 5)
  .getOrElse("Error occurred"); // "Error occurred"
```

在此示例中，`divide` 函数返回一个包含除法结果的 `Right`，或者当除数为零时返回一个包含错误消息的 `Left`。`chain` 和 `map` 方法使我们能够对结果进行组合操作，而 `getOrElse` 则提供了错误情况下的默认值。

#### 示例：处理 HTTP 响应

在进行 HTTP 请求（例如使用 `fetch`）时，我们通常会得到一个响应，它要么是成功的（带有数据），要么是失败的（例如 404 未找到、500 内部服务器错误）。处理这些不同情况通常涉及使用条件逻辑（`if/else`）来检查响应状态并解析数据或相应地处理错误。

`Either` 单子提供了一种更结构化且更具表达力的方式，来对这种“要么成功要么失败”的场景进行建模。我们可以使用 `Right` 实例来表示带有解析数据的成功响应，使用 `Left` 实例来表示带有错误消息的错误响应。

- **`fetchWithEither`**：此函数封装了 HTTP 请求并返回一个 `Either`。如果响应成功，则返回 `Either.Right(data)`。如果发生 HTTP 错误或网络错误，则返回 `Either.Left(errorMessage)`。
- **`chain`**：此方法允许我们在响应成功后对数据执行进一步操作。如果出现错误，则 `Left` 值会简单地传递下去。
- **`map`**：如果响应成功，我们可以使用 `map` 进一步转换数据（例如，提取特定属性）。如果出现错误，`Left` 值保持不变。
- **`getOrElse`**：最后，我们使用 `getOrElse` 来在成功时检索处理后的数据，或在失败时处理错误消息。

```javascript
// 使用 Either 进行错误处理的 fetch 函数
async function fetchWithEither(url) {
  try {
    const response = await fetch(url);
    if (response.ok) {
      const data = await response.json();
      return Either.Right(data);
    } else {
      return Either.Left(`Error: ${response.status} ${response.statusText}`);
    }
  } catch (error) {
    return Either.Left(`Network Error: ${error.message}`);
  }
}
// 使用示例
fetchWithEither("https://api.example.com/data")
  .chain(data => {
    // 如果成功，处理数据
    console.log(data);
    return Either.Right(data); // 用于链式调用后续操作
  })
  .map(data => data.someProperty) // 访问数据的一个属性
  .getOrElse(errorMessage => {
    // 处理错误
    console.error(errorMessage);
  });
```

###### 优势

- **清晰分离：** `Either` 单子明确分离了成功和错误的路径，使代码更具可读性且更易于推理。
- **错误传播：** 错误会在操作的链式调用中自动传播，防止它们被意外忽略。
- **铁路导向编程：** 这种方法与“铁路导向编程”范式一致，计算就像火车在轨道上运行一样，通过道岔来处理错误。

通过将 `Maybe` 和 `Either` 单子纳入我们的 JavaScript 工具箱，我们可以编写出更具表现力、更简洁且更抗错误的代码。这些单子为传统的条件逻辑和错误处理机制提供了优雅的替代方案，从而形成一种更函数式、更声明式的编程风格。

### 模式匹配：作为表达式的 switch

模式匹配是一种强大的技术，它允许我们针对多个模式测试一个值，并根据第一个成功匹配的结果执行代码。它为传统的 `if/else` 语句和 `switch` 块提供了一种更简洁、更声明式的替代方案，使我们的代码更易于阅读、推理和维护。

虽然 JavaScript 还没有内建的模式匹配语法，但我们仍然可以利用其灵活性来实现自定义匹配器。核心思想是定义一组模式（条件），并将每个模式与一个在值匹配时要执行的相应动作关联起来。

```javascript
// 自定义匹配器
const matched = x => ({
  with: () => matched(x),
  otherwise: () => x,
});
const match = x => ({
  with: (pred, fn) => (pred(x) ? matched(fn(x)) : match(x)),
  otherwise: fn => fn(x),
});
```

**示例：动态价格颜色标记**

```javascript
const price = 98;
const priceColor = match(price)
  .with(p => p >= 1000,   () => 'green')
  .with(p => p >= 100,    () => 'yellow')
  .with(p => p >= 10,     () => 'orange')
  .otherwise(() => 'red');
console.log('priceColor:', priceColor); // orange
```

在此示例中，`match(price)` 创建了一个匹配器对象。然后我们通过链式调用 `.with` 来根据不同的模式检查 `price`。第一个匹配模式所关联的函数会被执行，其结果成为 `priceColor` 的最终值。如果没有模式匹配，则会执行 `.otherwise` 函数。

**模式匹配的优势**

- **简洁性：** 模式匹配可以显著减少复杂条件逻辑所需的样板代码量。
- **可读性：** 模式通常比嵌套的 `if/else` 或 `switch` 语句更清晰地表达了我们代码的意图。
- **可维护性：** 模式匹配可以使我们的代码更易于适应变化，因为我们无需重构大块的代码就能轻松添加或修改模式。
- **穷尽性：** 一些具有模式匹配的语言（如 Haskell）甚至能检查我们是否覆盖了所有可能的情况，帮助我们在早期就发现错误。


### 核心要点

在本节中，我们学习了函数式思维如何带来简洁、模块化、可测试且精炼的代码，从而可能提升工作效率。

基于纯函数的技术和实践可以用于编写易于推理的代码，即使复杂度不断增加也是如此。通过使用纯函数，减少了全局状态变化的风险，从而使代码更易于测试和维护。

函数式编程的特点是其声明式方法，易于理解。箭头函数（lambda 表达式）的使用增强了应用程序的整体可读性，并实现了更精简的代码。

像 `map` 和 `reduce` 这样链接操作的函数链，能够高效处理集合元素中的数据。

在函数式编程中，函数被用作构建块，而对一等函数和高阶函数的依赖进一步增强了代码的模块化和可重用性。

基于这些交流和决策，Sarah 更新了 Wiki 页面“内部清洁代码宣言”。

## 使用 ReactJS 从函数式角度思考 UI

### React 的声明式方法

函数式方法超越了 JavaScript 代码，延伸到了界面、设计、架构以及前端相关的所有方面。这确保了代码在所有层面都清晰可读。

React 是一个用于创建用户界面（UI）的 JavaScript 库。它为 Web 开发引入了一个神奇的概念：使用纯函数和函数式编程概念创建视图，而无需干扰底层的 DOM 层。视图编写不再仅仅使用 HTML，而是以一种称为 JSX 的神奇混合体来完成。

假设我们想在浏览器页面（DOM）中添加一个按钮；如果使用经典的 Web 方法，我们会这样做：

```javascript
// 获取一个容器来插入按钮
const domContainer = document.getElementById('container');
// 清除容器之前的内容
domContainer.innerHTML = '';
// 创建新的宿主实例树
const domNode = document.createElement('button');
domNode.className = 'red_button';
domContainer.appendChild(domNode);
// 
```

而使用 React，我们只关注想要显示什么，而不是如何做到这一点：

```javascript
const MyButton = () =>  
```

除了消除了大量代码之外，我们还看到了性能的提升。传统的 HTML 方法速度缓慢，并且会丢失重要数据，例如焦点、选择、滚动状态等。为了优化，我们需要投入额外的精力、知识和经验。

因为我们不可能都拥有同等水平的学习和掌握能力，所以我们把以简单、清晰和高效的方式管理显示的责任交给了 React。React 在这方面表现出色！

换句话说，我们让 React 决定何时更新现有的宿主实例以匹配新的显示请求，以及何时创建新的实例。我们正在反转控制权。

在 React 中，每个组件都是一个函数，而函数就是 React 的工作单元。就像普通函数一样，这个特性允许组件的重用和组合。

我们之前学到的关于函数式编程的知识仍然适用于 React：

```javascript
const Avatar = ({ person, size }) => (

);
const Card = ({ children }) => (

{children}

);
const Profile = () => (

);
```

在下面的例子中，两个组件（两个函数）在 `Profile` 组件中被组合在一起。

每个组件都是一个纯声明式函数：

- 它仅依赖于其输入参数。
- 它不会改变（修改）在调用之前已存在的任何对象或变量。
- 对于纯函数，相同的输入应始终产生相同的结果。

否则，用户将会体验到基于副作用影响的随机显示。

随着代码库的扩展，纯函数使我们免于面对一整类令人困惑的错误和不可预测的行为。

这类组件是不允许的，因为它会引起副作用：

```javascript
let guest = 0;
const Cup = () => {
guest = guest + 1;
return Tea cup for guest #{guest};
}
const TeaSet = () => (

);
```

一个组件必须是单一的，意味着它仅依赖于自身及其输入，就像一个独立的微服务：

- 如果一个微服务宕机了，隔离它、调试它，并在必要时替换它会很简单。
- 在任何时候，都可以将微服务添加到流水线中，而不会导致整个系统停机。
- 微服务能够异步运行其处理，然后通知全局管理器。

React 组件类似于微服务：

- 组件必须是纯的。
- 组件用于渲染的输入必须保持不变。
- 渲染可能随时发生，因此组件不应相互依赖彼此的渲染顺序。

通过确保纯声明式组件（类似于 JavaScript），可以在 React 中实现几个有趣的能力：

- 惰性求值
- 记忆化
- 批处理
- 惰性加载
- 高阶组件（HOC）
- 副作用

让我们一起来仔细看看！

### 惰性求值

惰性求值，也称为按需调用，是一种求值策略，它将表达式的求值延迟到需要它的时候（非严格求值）。使用延迟求值时，表达式的值直到求值器被迫产生它时才会被评估。同样的事情也发生在 React 的世界中；让我们看看这两种情况：

```javascript
{ChildComponent()}
{<ChildComponent />}
```

虽然差异很微妙，但它对 React 如何处理每种情况有显著影响：

- 将 `ChildComponent()` 作为函数调用会导致立即执行，无论 `ParentComponent` 是否想要渲染它（急切执行）。
- 当我们传递一个 React 组件（`<ChildComponent />`）时，我们根本不会执行它。这允许 React 决定何时以及是否调用它。

这使我们能够避免执行那些将被丢弃且可能影响性能的不必要的渲染工作。

> *React 对组件采用惰性求值。它带来一些开销，但给了我们诸如悬念（suspense）、记忆化、时间切片、子组件间并行化、惰性计算等功能。Hook 是急切的，并将撤销所有这些好处。*
>
> ——Sebastian Markbåge

太棒了！



### 记忆化（Memoization）

React 依赖虚拟 DOM（VDOM）。实际上，React 以 JavaScript 对象的形式创建了真实 DOM 的自身表示。由于这个 DOM 的副本作为 JavaScript 对象存储在内存中，因此被称为虚拟 DOM。

当 DOM 被修改时，React 会复制这个 JavaScript 对象，对其进行更改，然后比较这两个 JavaScript 对象以确定发生了哪些变化。接着，它会将这些变化告知浏览器，并且仅重新绘制 DOM 中那些发生改变的部分。

通过仅重新绘制更新过的元素和组，虚拟 DOM 消除了不必要的重绘。

我概述 VDOM 的漫长历史是为了告知你，当保证了良好（纯净的）组件时，React 在本质上是高效且最优的。

尽管如此，在某些情况下，可以运用记忆化技术来进一步提升性能。当渲染树变得过深或过宽时，由于父组件状态等原因，叶子节点中的某些子组件可能会经历不必要的更新。

React 的 `memo` 包装器能够在此类情况下，当组件的 props 保持不变时，跳过对该组件的重新渲染：

```javascript
import { memo } from 'react';
const LeafComponent = memo((props) => {
// ...
});
```

通过用 `memo` 包装组件，我们可以获得其记忆化版本。只要 props 保持不变，当其父组件重新渲染时，就没有必要重新渲染这个记忆化版本。

需要重点注意的是，记忆化是一种优化性能的手段，而不是一种保证。实际上，React 是通过浅层相等性来比较新旧 props 的：它会判断每个新 prop 是否在引用上与旧 prop 相等。

因此，如果每次父组件重新渲染时我们都创建一个新的对象或数组，那么即便其中每个单独的元素都相同，React 仍会认为 prop 发生了变化。

类似地，如果在渲染父组件时创建了一个新函数，即使该函数具有相同的定义，React 也会认为它发生了改变。

因此，为了充分发挥 `memo` 的作用，要尽量减小 props 变化的次数。

如果 prop 是一个对象，请使用 `useMemo` 来阻止父组件每次都重新创建它：

```javascript
const UserInfosView = () => {
const [name, setName] = useState('Steve');
const [age, setAge] = useState(53);
const profile = useMemo(
() => ({ name, age }),
[name, age]
);
return ( ... );
}
```

当你需要向经过记忆化的组件传递一个函数时，要么在组件外部声明它，使其永远不会改变，要么使用 `useCallback` 在多次渲染之间缓存其定义。

```javascript
const ProductForm = () => {
// 告诉 React 在重新渲染之间缓存你的函数...
const handleSubmit = useCallback((orderDetails) => {
post('/product/' + productId + '/buy', {
referrer,
orderDetails,
});
}, [productId, referrer]);
return (
{/* 其他一些组件 */}
 );
}
```

通过用 `useCallback` 包装 `handleSubmit`，我们确保了它在所有重新渲染中（直到依赖项发生变化之前）都是同一个函数。

类似地，建议默认情况下避免使用 `useMemo` 和 `useCallback`，只有在必要时才使用它们以获得更好的性能提升。

只有在组件经常以完全相同且不变的 props 进行重新渲染，并且其重新渲染逻辑开销很大时，使用 `memo` 进行优化才是有价值的。如果组件重新渲染时没有可感知的延迟，那么 `memo` 就没有必要。

如果将记忆化添加到不需要它的代码中，可能会导致程序变得更差而非更好：

- 增加 CPU 和内存成本。
- 为现有代码增加额外的复杂性。
- 只要有一个“总是新的”值就足以破坏整个组件的记忆化效果。

### 懒加载（Lazy Loading）

依赖纯函数的一个优势是它允许进行懒加载。懒加载是指仅在需要时才加载某个组件或部分代码。

由于每个组件都有自己的生命周期，因此可以将组件的加载移至以下几种情况：

- **可见性：** 当用户滚动到组件附近时加载。
- **交互：** 当用户点击 UI 时加载。
- **路由切换：** 当用户导航到某个路由或组件时加载。

根据用户导航和使用应用的方式，他们可能永远都不会遇上需要使用某些组件的情况，而加载不需要的项目会耗费时间和计算资源。

懒加载允许应用按需渲染元素，从而提高了效率和用户体验。用户只需为其实际体验付费（CPU、GPU 和内存）。

React 有两个特性使得将懒加载应用于 React 组件变得非常容易：`React.lazy()` 和 `React.Suspense`。

```javascript
import React, { Suspense } from 'react';
import { Router } from 'reach/router';
import Loading from './Loading';
const Home = React.lazy(() => import('./Home'));
const Dashboard = React.lazy(() => import('./Dashboard'));
const Overview = React.lazy(() => import('./Overview'));
const History = React.lazy(() => import('./History'));
const NotFound = React.lazy(() => import('./NotFound'));
const MyApp = () => (
  <Router>
    <Home path="/" />
    <Dashboard path="/dashboard" />
    <Overview path="/overview" />
    <History path="/history" />
    <NotFound default />
  </Router>
);
```

`React.lazy()` 是一个函数，它可以将动态导入（延迟加载）渲染为常规组件。`React.Suspense` 会显示一个后备内容，直到其子组件加载完成。

你是否注意到 React 函数中使用的声明式方法？少量代码就能在内部完成大量工作。这提高了代码的可读性、清晰度和一致性。

这些能力之所以成为可能，完全归功于纯函数、不可变性以及不存在共享状态或对外部依赖。


好的，作为一名高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例，将以下英文文本翻译成中文。


### 高阶组件 (HOC)

就像在 JavaScript 中，高阶函数对于抽象化重复处理（例如遍历数组并更改其元素）非常有用。React 的高阶组件使得抽象化多个组件共有的处理逻辑成为可能。该逻辑可以涉及为组件应用特定样式、要求授权或添加全局状态。

简而言之，高阶组件是一个接收组件并返回一个新组件的函数：

```
const EnhancedComponent = higherOrderComponent(WrappedComponent);
```

组件将 props 转换为 UI，而高阶组件则将组件转换为另一个组件。

也可以组合多个 HOC：

```
const EnhancedComponent = thirdHOC(secondHOC(firstHOC(WrappedComponent)));
```

这让我们想起了数学公式：

![$$ h(x)=g\left(f(x)\right)=g\circ f $$](img/607182_1_En_2_Chapter_TeX_Equa.png)

```
函数 g 被应用于将函数 f 应用于 x 的结果。
```

HOC 的行为方式相同。

HOC 使得无需修改组件代码即可向组件添加更多功能。HOC 和作为参数的组件之间保持弱耦合至关重要。HOC 用额外的行为来装饰原始组件。该组件在没有 HOC 的情况下也必须是独立的。一旦我们不再需要 HOC，它应该只引起最小的混乱。

#### 高阶组件的优势

-   HOC 通过封装通用功能、减少重复并允许将共享逻辑提取到单独的组件中来鼓励代码复用。
-   HOC 支持将多个行为组合到一个组件中，从而提供对组件如何交互和行为的细粒度控制。
-   HOC 通过将身份验证、数据获取或样式等横切关注点与组件的核心业务逻辑解耦，有助于分离关注点。

为清晰起见，以下是 HOC 的示例及其用法：

```
import React from 'react';
import Header from './Header';
import Sidebar from './Sidebar';
import Footer from './Footer';
const withLayout = (WrappedComponent) => {
return function WithLayout(props) {
return (

);
};
};
export default withLayout;
import React from 'react';
import withLayout from './withLayout';
const HomePage = () => {
// 组件实现
};
export default withLayout(HomePage);
```

### Effects

我们之前讨论过，React 组件在渲染时不应有任何副作用。在函数组件的主体内部不允许进行突变、订阅、计时器、日志记录和其他副作用。这样做会导致令人困惑的错误和 UI 不一致。

但有时副作用是必要的。我们可能想要管理焦点、注册和注销事件监听器、处理计时器等等。

处理这些副作用最有效的方法是什么？

在 React 中，可以通过声明一个 effect 来完成此操作：

```
import React, {
useState,
useEffect
} from "react";
const ScrollingElement = () => {
const [scrollY, setScrollY] = useState(0);
useEffect(() => {
const updateScrollPosition = () => {
setScrollY(window.pageYOffset);
console.log(new Date().getTime());
}
const watchScroll = () => {
window.addEventListener("scroll", updateScrollPosition);
}
watchScroll();
return () => {
window.removeEventListener("scroll", updateScrollPosition); // 清理 effect
};
});
return (

滚动位置: {scrollY}px

);
};
```

Effect Hook，即 `useEffect`，增加了从函数组件执行副作用的能力：

-   传递给 `useEffect` 的函数将在渲染提交到屏幕后运行。
-   通常 effect 会创建一些在组件离开屏幕前需要清理的资源，例如订阅或计时器 ID。为此，传递给 `useEffect` 的函数应 `返回` 一个清理函数。
-   清理函数在组件从 UI 中移除之前运行，以防止内存泄漏。
-   此外，如果一个组件渲染多次（通常如此），则会在执行下一个 effect 之前清除前一个 effect。

为了确保稳定性、一致性并避免意外的错误，建议将 effect 管理委托给 React，就像 UI 管理一样。

### React 中的函数式响应式编程 (FRP)

除了我们讨论过的核心函数式概念外，React 也可以从函数式响应式编程 (FRP) 的原则中受益。FRP 是一种声明式编程范式，它将应用程序建模为一系列随时间变化的值，并根据这些值如何相互依赖来表达应用程序的逻辑。

虽然 React 本身不是一个纯粹的 FRP 框架，但它融入了一些 FRP 概念，特别是通过其状态管理机制。例如，`useState` 和 `useReducer` 钩子允许我们创建可观察对象（状态变量），这些对象在其值更改时发出事件。然后，我们可以使用 `useEffect` 钩子来订阅这些事件并相应地更新 UI。

有几个库将 FRP 原则更显式地引入到 React 中：

-   **RxJS:** 一个用于 JavaScript 响应式编程的强大库。它提供了大量用于处理可观察对象的操作符，可用于管理 React 应用程序中复杂的异步数据流。
-   **MobX:** 一个状态管理库，它使用可观察对象来跟踪应用程序状态的变化。它提供了一个简单直观的 API 来创建响应式组件。
-   **Recoil:** Facebook 提供的一个较新的状态管理库，旨在比 Redux 更具可扩展性和高性能。它使用称为 `atom` 的概念来表示部分状态，这些 atom 可以使用选择器组合和转换。

#### FRP 在 React 中的优势

-   **改进的代码可读性:** FRP 代码通常比依赖手动事件处理和状态更新的命令式代码更具声明性，更容易理解。
-   **简化的异步逻辑:** FRP 提供了强大的工具来管理复杂的异步操作，例如网络请求和用户交互。
-   **更好的性能:** FRP 可以通过优化状态更新的处理方式，并通过启用记忆化和惰性求值等技术，来实现更具性能的应用。

#### React 中的 FRP 示例

以下是如何使用 RxJS 在 React 中创建响应式搜索输入的简单示例：

```
import React, { useState, useEffect } from 'react';
import { fromEvent } from 'rxjs';
import { map, debounceTime, distinctUntilChanged, switchMap } from 'rxjs/operators';
function SearchBar({ onSearch }) {
const [searchTerm, setSearchTerm] = useState('');
useEffect(() => {
const search$ = fromEvent(document.getElementById('search-input'), 'input')
.pipe(
map(event => event.target.value),
debounceTime(300),
distinctUntilChanged(),
switchMap(term => onSearch(term))
);
const subscription = search$.subscribe();
return () => subscription.unsubscribe();
}, [onSearch]);
return (
 setSearchTerm(event.target.value)}
/>
);
}
```

在此示例中，我们使用 RxJS 的 `fromEvent` 操作符来创建一个可观察对象，该对象会在用户在搜索输入框中键入内容时发出事件。然后，我们使用一系列操作符（`map`、`debounceTime`、`distinctUntilChanged`、`switchMap`）在将事件传递给 `onSearch` 回调之前对其进行转换和过滤。

通过使用 FRP，我们创建了一个对用户输入做出响应并自动处理防抖和过滤的搜索输入，使我们的代码更加简洁且易于推理。



##### 关键要点

在本节中，函数式编程方法已扩展至包含 UI 层面。

`React` 被证明擅长以纯粹、确定且高性能的方式来管理显示内容。

我们已经概述了提升代码可读性和执行性能的简单声明式方法，包括使用钩子、高阶组件、懒加载以及 `Suspense`。

基于这些交流与决策，Sarah 已更新了 Wiki 页面“内部整洁代码宣言”。

## 从函数式角度思考异步副作用

在客户端 JavaScript 中，我们遇到的挑战比其他任何环境都要多。其中最艰巨的挑战之一便是异步行为。具体来说，就是如何在代码清晰度与运行时性能之间取得平衡。

异步函数与普通函数不同，因为它们不能简单地将数据返回给调用者。相反，它们依赖于回调模式，该模式会在耗时计算、数据库读取或远程 HTTP 调用完成时发出通知（回调驱动设计）。

这种处理方式会在代码复杂度上引发若干问题，包括回调地狱或嵌套金字塔。

接下来的章节将重点讨论如何使用函数式编程来应对涉及异步数据流和非线性代码的 JavaScript 编程挑战。

如果你想了解更多关于 JavaScript 运行时的知识，建议你阅读第 5 章《MOME：与用户执行能力为友》。我们当前专注于编写细节。

### 异步术语

在开始之前，我需要澄清围绕某些概念的一些困惑。

同步、异步、并发与并行之间有什么区别？区分这些不同概念非常重要。

每当我们讨论 JavaScript 中的异步编程时，对于它如何在单线程环境下实现异步总是存在一些不确定性。

在同步编程中，处理器顺序执行任务。在处理器拾取下一个任务执行之前，当前运行的任务必须完成。任务以阻塞方式执行：当前任务未完成时，下一个任务无法执行。

在异步编程中，处理器可以同时执行任务。处理器无需等待一个任务完成即可开始另一个任务。这种同时执行的方法称为非阻塞。

顺便一提，建议在执行耗时操作时使用异步函数。

异步程序可以是单线程或多线程的：

*   在单处理器系统中，多线程通过上下文切换实现：即并发。
*   在多处理器系统中，多线程通过并行实现。

JavaScript 的回调模型允许单线程的异步行为：异步函数执行一个回调来通知程序（主线程）其已完成。异步函数的执行不会阻塞其他函数的执行。

这种方法很有趣，因为它将同步执行与异步执行分离开来。这使得运行时更具可预测性和确定性。

这在浏览器中的实际运作方式如图 2-21 所示。

![](img/607182_1_En_2_Fig21_HTML.jpg)

图 2-21

浏览器架构^(⁹)

现在我们已经掌握了基本概念，是时候研究一下 JavaScript 中可用于尽可能整洁地编写异步函数的 API 了。



### Promise 化

在本书中，我一如既往地更关注概念的“整洁代码”层面和性能表现，而非历史理论概念。

我将从在 JavaScript 中编写异步任务的第一个方面开始：`Promise`。

`Promise` 是一个包装器对象，它充当一个可能在未来返回值的函数的容器：

```
const asyncTask = new Promise((resolve, reject) => {
// 执行内部操作
console.log('我开始了我的工作');
// 通知外部结果已可用
if (/* 已兑现 */) {
resolve('它成功了！');
} else {
reject(Error('它失败了！'));
}
});
```

`Promise` 是主动的，它们在声明时会立即开始工作：

```
const asyncTask = new Promise((resolve, reject) => {
// 执行内部操作
console.log('我开始了我的工作');
// 通知外部结果已可用
if (/* 已兑现 */) {
resolve('它成功了！');
} else {
reject(Error('它失败了！'));
}
});
// "我开始了我的工作"
```

然后，如果我们对 `Promise` 的内部结果感兴趣，我们可以这样做：

```
asyncTask
.then((result) => console.log(result)) // "它成功了！"
.catch((error) => console.log(error.message)); // "它失败了！"
// "我开始了我的工作"
// "它成功了！" 或 "它失败了！"
```

`Promise` 包含一个简单的通知机制。每当创建一个 `Promise`（意味着解释器执行到 `Promise` 声明时），构造函数回调函数中实现的异步操作会立即执行（忽略用户是否对该操作的结果感兴趣）。使用 `then()` 是一种连接 `Promise` 执行并接收关于其决议通知的可选方式。

我想传达的是，`Promise` 的概念与 Java 中的 `Thread` 概念不同。Java 线程需要显式调用“start”来启动其执行。声明和执行是分开的。

由于 JavaScript 的 Promise 是主动的而非惰性的，在声明一个 `Promise` 的 fetch 查询时，会立即触发网络查询。因此，我将毫无意义地浪费资源（CPU、内存、网络）。

为了避免默认的主动求值，我们必须强制进行惰性求值。这可以通过将 `Promise` 声明放在函数声明内部来实现：

```
const doAsyncTask = () => {
const asyncTask = new Promise((resolve, reject) => {
// 执行内部操作
console.log('我开始了我的工作');
// 通知外部结果已可用
if (/* 已兑现 */) {
resolve('它成功了！');
} else {
reject(Error('它失败了！'));
}
});
return asyncTask;
};
```

好吧，我们确实可以获得惰性行为，但为此我们又增加了一层包装。

主动性问题还隐藏着一个问题：我们无法取消一个 promise，因为它就是一段会运行到结束的常规代码。如果我们想在离开页面时取消一个网络调用的执行以避免内存泄漏，使用 `Promise` 是不可能的。

关于同时运行多个异步任务（并行），`Promise.all`、`Promise.allSettled` 和 `Promise.race` 提供了并发管理多个 promise 的方法。然而，这些方法各有其局限性。

**Promise.all:**

*   它返回一个新的 promise，当所有 promise 都兑现时该 promise 兑现，或者只要有一个 promise 拒绝就立即拒绝。
*   这在所有 promise 都必须成功时很好用。
*   然而，在某些情况下，仅因一个 promise 失败就将整个操作视为失败是不合适的。此外，如果某个 promise 完成耗时过长，所有其他 promise 将只会在那个慢的 promise 解决后才被解决。

```
Promise
.all([promise1, promise2]);
.then(values => {
console.log(values); // [resolvedValue1, resolvedValue2]
})
.catch(error => {
console.log(error); // 第一个被拒绝的 promise 的拒绝原因
});
```

**Promise.allSettled:**

*   它返回一个 promise，当所有 promise 都已敲定（无论兑现还是拒绝）时该 promise 敲定。
*   这在我们需要知道所有 promise 的结果时是有利的。
*   然而，缺点是我们需要额外的处理来区分已兑现和已拒绝的 promise，因为 `Promise.allSettled` 本身并不区分这两者。

```
// 全部敲定
Promise
.allSettled([promise1, promise2])
.then((responses) => responses.forEach((response) => display(response.status)));
```

**Promise.race:**

*   它返回一个 promise，只要有一个 promise 敲定（无论兑现还是拒绝）该 promise 就敲定。
*   这在我们只关心最快的 promise 时是有利的。
*   然而，重要的是要记住，一旦第一个 promise 敲定，`Promise.race` 会忽略其他任何 promise 的结果，这可能导致错误或结果被忽略。

```
// 当较快的 promise 敲定时
Promise
.race([promise1, promise2])
.then((response) => {
display(response);
});
```

这令人困惑且难以理解，不是吗？如果有一种更简单的方法来处理异步任务会怎样？例如，一种像这样的模式：

```
const createJSThread = async (url) => {
try {
const response = waitFor(doNetWorkCall(url));
return ({
response,
error: null,
})
} catch (error) {
return ({
response: null,
error,
})
}
}
const callAsyncTasks = () => {
const {
response1,
error1,
} = waitFor(createJSThread('一些 url 1'));
if (error1) {
return '任务 1 执行期间出错';
}
const {
response2,
error2,
} = waitFor(createJSThread('一些 url 2'));
if (error2) {
return '任务 2 执行期间出错';
}
const {
response34,
error34,
} = waitFor([
createJSThread('一些 url 3'),
createJSThread('一些 url 4'),
]); // 并行
if (error34) {
return '任务 3 和任务 4 执行期间出错';
}
return ({
response1,
response2,
response34,
})
}
```

就是这样，简单明了的异步函数！只有函数！

在异步函数内部，代码是按顺序编写的，这是一件美妙的事情，因为它极大地提高了代码的可读性。

`waitFor` 模式可以接受一个或多个线程（异步任务）。后续章节将介绍这个神奇模式的不同解决方案。

### 线性异步流程



### 生成器（Generators）

替代`"waitFor"`的一个解决方案是使用生成器函数，也就是`function*`或可中断函数。亲爱的 Hela，你能解释一下这到底是怎么回事吗？

JavaScript 函数的默认行为是"运行至完成"：一旦被调用，函数将一直运行到最后一行。执行上下文将在完成后被释放。

然而，在 ES6 中，增加了生成器函数：`function*`。

生成器函数为"运行至完成"提供了一种强大的替代方案：它们允许通过编写一个执行非连续性的单一函数来定义迭代算法。哇！

当被调用时，生成器函数最初不会执行其代码。相反，它们会返回一个名为 Generator 的特殊类型：

```javascript
function* fetchUsers() {
console.log('Start fetching users !')
}
const fetUserTask = fetchUsers(); // 这里什么也没发生！
/*
{
  constructor: GeneratorFunction {
    prototype: Generator, 
    Symbol(Symbol.toStringTag): 'GeneratorFunction', 
    constructor: ƒ
  },
  next: ƒ next(),
  return: ƒ return(),
  throw: ƒ throw(),
  Symbol(Symbol.toStringTag): "Generator"
}
*/
console.log('fetUserTask: ', fetUserTask);
```

我们发现了之前在与柯里化函数中看到的"懒惰"行为（惰性求值）。

要执行生成器函数，我们应该调用`next`：

```javascript
fetUserTask.next(); // "Start fetching users !"
```

让我们对`fetchUsers`函数做一些修改。

```javascript
function* fetchUsers() {
console.log('1');
yield 2;
console.log('2');
yield 3;
console.log('3');
yield 4;
console.log('4');
}
const fetUserTask = fetchUsers(); // 这里什么也没发生！
fetUserTask.next(); // "1"
```

尽管调用了`next`，函数只执行了第一个语句。让我们再调用一次`next`：

```javascript
const fetUserTask = fetchUsers(); // 这里什么也没发生！
fetUserTask.next(); // "1"
fetUserTask.next(); // "2"
fetUserTask.next(); // "3"
```

调用第一个`next`时，函数会执行直到遇到`yield`。`yield`会暂停函数的执行。要恢复执行，我们必须再次调用`next`。

`next()`的内容可以赋值给一个变量，其值等于`yield`当前保留的值：

```javascript
function* fetchUsers() {
console.log('1');
yield 2;
console.log('2');
yield 3;
console.log('3');
yield 4;
console.log('4');
}
const fetUserTask = fetchUsers(); // 这里什么也没发生！
const call1 = fetUserTask.next();
const call2 = fetUserTask.next();
const call3 = fetUserTask.next();
/*
"call1: ", {
done: false,
value: 2
}
"call2: ", {
done: false,
value: 3
}
"call3: ", {
done: false,
value: 4
}
{
done: true,
value: undefined
}
*/
console.log('call1: ', call1);
console.log('call2: ', call2);
console.log('call3: ', call3);
console.log(fetUserTask.next())
```

生成器函数会保持在"运行-停止-运行"的生命周期中，直到没有更多代码可运行为止。最后一次`next`的返回值将是：

```javascript
/*
{
done: true,
value: undefined
}
*/
console.log(fetUserTask.next());
```

简而言之，生成器是可以暂停（`yield`）和恢复（`next`）的函数。

#### 生成器：提前完成

让我们对我们的`fetUserTask`函数做一个小修改：

```javascript
function* fetUserTask() {
yield 2;
yield 3;
yield 4;
return '生成器结束！';
}
const userOperations = fetUserTask();
/*
"next : ", {
done: false,
value: 2
}
"next : ", {
done: false,
value: 3
}
"next : ", {
done: false,
value: 4
}
"next : ", {
done: true,
value: "生成器结束！"
}
*/
console.log('next : ', userOperations.next());
console.log('next : ', userOperations.next());
console.log('next : ', userOperations.next());
console.log('next : ', userOperations.next());
```

现在最后一个值不再是`undefined`，而是`"生成器结束！"`。`return`的魔力不仅在于能够修改生成器返回的最后一个值，还在于它能够中断生成器的执行并返回一个值；让我们看看：

```javascript
function* fetUserTask() {
yield 2;
yield 3;
yield 4;
}
const userOperations = fetUserTask();
/*
"next : ", {
done: false,
value: 2
}
*/
console.log('next : ', userOperations.next());
/*
"next : ", {
done: false,
value: 3
}
*/
console.log('next : ', userOperations.next());
/*
"forcedResult : ", {
done: true,
value: 12
}
*/
const forcedResult = userOperations.return(12);
console.log('forcedResult : ', forcedResult);
/*
"next : ", {
done: true,
value: undefined
}
*/
console.log('next : ', userOperations.next());
/*
"next : ", {
done: true,
value: undefined
}
*/
console.log('next : ', userOperations.next());
```

可以看出，值`4`从未被返回，即`return`之后的代码从未被执行。我们让生成器提前完成了（取消了执行）。

一旦生成器完成，无论是正常完成还是提前完成，它都会停止处理任何代码或返回任何值；这真是太棒了！

#### 生成器：提前中止

也可以通过引发异常来取消或中断生成器的执行：

```javascript
function* fetUserTask() {
yield 2;
yield 3;
yield 4;
}
const userOperations = fetUserTask();
/*
"next : ", {
done: false,
value: 2
}
*/
console.log('next : ', userOperations.next());
/*
"next : ", {
done: false,
value: 3
}
*/
console.log('next : ', userOperations.next());
try {
userOperations.throw( "发生了错误！" );
}catch (error) {
console.log('异常: ', error);
// 异常: 发生了错误!
}
/*
"next : ", {
done: true,
value: undefined
}
*/
console.log('next : ', userOperations.next());
/*
"next : ", {
done: true,
value: undefined
}
*/
console.log('next : ', userOperations.next());
```

同样，"异常"之后的代码也从未被执行。



#### 异步生成器的一次尝试

现在，让我们来看看如何使用生成器创建异步任务：

```javascript
function* forkAsyncTask(url) {
  // 等待 fetch 返回结果
  const response = yield fetch(url);
  // 等待 JSON 转换完成
  const jsonResponse = yield response.json();
  // 等待转换函数
  const transform = yield '给我一个数据处理函数';
  if (transform && jsonResponse && jsonResponse.length) {
      return transform(jsonResponse)
  }
  // 返回 JSON 解析后的响应数据
  return transformedData;
}
const executeAsyncTask = ({
  url,
  dataTransformer,
  dataReader,
}) => {
  const asyncTask = forkAsyncTask(url);
  const asyncFetch = asyncTask.next().value; // promise
  asyncFetch
    .then(data => asyncTask.next(data).value)
    .then(data => {
      // 让生成器继续执行一步
      asyncTask.next(data);
      // 转换数据并返回最终结果
      if (dataReader) {
        dataReader(asyncTask.next(dataTransformer));
      }
    })
}
```

让我们尝试逐步理解这段代码：

```javascript
function* forkAsyncTask(url) {
  // 等待 fetch 返回结果
  const response = yield fetch(url); // 步骤 1
  // 等待 JSON 转换完成
  const jsonResponse = yield response.json(); // 步骤 2
  // 等待转换函数
  const transform = yield '给我一个数据处理函数'; // 步骤 3
  if (transform && jsonResponse && jsonResponse.length) {
      return transform(jsonResponse) // 步骤 4.1
  }
  // 返回 JSON 解析后的响应数据
  return transformedData; // 步骤 4.2
}
```

`forkAsyncTask` 函数创建了一个异步任务：

-   为了让函数开始运行，需要先调用一次 `next`：

-   `asyncFetch` 是一个待解决或拒绝的 promise：

```javascript
const asyncTask = forkAsyncTask(url);
const asyncFetch = asyncTask.next().value;
```

-   在 `asyncFetch` 运行期间，生成器处于暂停（挂起）状态。
-   当数据可用时，生成器恢复执行，从而解析数据并以 JSON 格式返回结果：

```javascript
asyncFetch.then().catch()
```

-   每完成一步，生成器都会进入暂停状态：这发生在遇到 `yield` 时。
-   生成器被重新启动以转换数据：

```javascript
asyncFetch
  .then(data => asyncTask.next(data).value)
  .then(data => {
    // 让生成器继续执行一步
    asyncTask.next(data);
    // 转换数据并返回最终结果
    if (dataReader) {
      dataReader(asyncTask.next(dataTransformer));
    }
  })
```

你注意到什么重要的事情了吗？在任何时候，我都可以选择取消 `fetch` 之后的后续处理。只需不调用 `next` 或者执行 `throw` 即可。此外，在 `forkAsyncTask` 内部，所有操作都是以“顺序”方式完成的。

你注意到 `executeAsyncTask` 和 `forkAsyncTask` 之间的“双向数据流”了吗：

```javascript
asyncTask.next(data).value
asyncTask.next(data);
// 转换数据并返回最终结果
if (dataReader) {
  dataReader(asyncTask.next(dataTransformer));
}
```

这就像生成器与调用代码之间的一场对话：一种信息、信号或效果的交换。这难道不让你想起可观察（Observable）机制吗？我们通过将前一个值传递给 `.next()` 来与生成器通信。我们可以挂起生成器的执行，并通过自定义值 `next(value)` 恢复它。这个值将替换生成器中当前保存的值。

这一点非常强大，因为它实现了异步函数与调用代码之间的分离：通过信号交换在两者之间建立弱耦合。下面是一个更简单的示例，用以突出这一概念：

```javascript
function* genDialog() {
  let question1 = yield "你叫什么名字?";
  console.log('回答 1 : ', question1);
  let question2 = yield "你住在哪里?"
  console.log('回答 2 : ', question2);
}
/*
"问题 1: 你叫什么名字吗?"
"回答 1 : ", "我叫 Héla！"
"问题 2: 你住在哪里?"
"回答 2 : ", "我住在法国。"
{
  done: true,
  value: undefined
}
*/
let generatorDialog = genDialog();
// 读取生成器当前产出的值 '你叫什么名字吗?'
console.log(`问题 1: ${generatorDialog.next().value}`);
// a. 我们用值 '我叫 Héla！' 恢复生成器，该值将替换当前产出的值
// b. 执行直到下一个 yield
// c. 当前产出的值现在是 '你住在哪里?'
// d. 生成器被挂起
console.log(`问题 2: ${generatorDialog.next('我叫 Héla！').value}`);
// a. 我们用值 '我住在法国。' 恢复生成器
console.log(generatorDialog.next("我住在法国。"));
```

这就像一个乒乓球游戏：

![图 2-22](img/607182_1_En_2_Fig22_HTML.jpg)

**图 2-22** 生成器：双向数据流

让我们回到最初的目标，即寻找一种更清晰的方式来处理并行和依赖的异步调用。让我们看看已识别解决方案的结果。

**并行运行多个异步任务：**

```javascript
executeAsyncTask({
  url: url1,
  dataTransformer: parseToken,
  dataReader: readToken
})
executeAsyncTask({
  url: url2,
  dataTransformer: transformUsers,
  dataReader: readUsers
})
```

**运行多个具有依赖关系的异步任务：**

```javascript
const url1 = 'https://jsonplaceholder.typicode.com/users'
const url2 = 'https://jsonplaceholder.typicode.com/users'
const transformUsers = (users) => (users && users.length) ?
  users.map(user => ({
    id: user.id,
    email: user.email,
    name: user.name,
  })) : [];
const readUsers = (users) => { console.log('users: ', users); }
const parseToken = (token) => { // 执行某些操作 }
const readToken = (token) => {
  executeAsyncTask({
    url: url2,
    dataTransformer: transformUsers,
    dataReader: readUsers
  });
}
executeAsyncTask({
  url: url1,
  dataTransformer: parseToken,
  dataReader: readToken
})
```

尽管在调用过程中的改进看起来微乎其微，但实际上我们有效地改进了执行异步代码的函数：

| Promise | 生成器 |
| --- | --- |
| `const doAsyncTask = () => {`<br>`const asyncTask = new Promise((resolve, reject) => {`<br>`// 执行内部操作`<br>`console.log('我开始工作了');`<br>`// 通知外部结果已就绪`<br>`if (/* 已履行 */) {`<br>`resolve('成功了!');`<br>`} else {`<br>`reject(Error('失败了!'));`<br>`}`<br>`});`<br>`return asyncTask;`<br>`};` | `function* forkAsyncTask(url) {`<br>`// 等待 fetch 返回结果`<br>`const response = yield fetch(url); // 步骤 1`<br>`// 等待 JSON 转换完成`<br>`const jsonResponse = yield response.json(); // 步骤 2`<br>`// 等待转换函数`<br>`const transform = yield '给我一个数据处理函数'; // 步骤 3`<br>`if (transform &&`<br>`jsonResponse &&`<br>`jsonResponse.length) {`<br>`return transform(jsonResponse) // 步骤 4.1`<br>`}`<br>`// 返回 JSON 解析后的响应数据`<br>`return transformedData; // 步骤 4.2`<br>`}` |

它更易读，更易于调试和测试。

但这还不够，仍然存在以下问题：

-   依赖异步调用的嵌套
-   独立的错误管理

为此，我们需要将依赖的异步任务完全分离，就像它们是并行执行一样：

```javascript
const url1 = '链接 1'
const url2 = '链接 2'
const transformUsers = (users) => (users && users.length) ?
  users.map(user => ({
    id: user.id,
    email: user.email,
    name: user.name,
  })) : [];
const parseToken = (token) => {
  // 执行某些操作
  return token;
}
const token = waitFor executeAsyncTask({
  url: url1,
  dataTransformer: parseToken,
})
const users = waitFor executeAsyncTask({
  url: `${url2}/${token}`,
  dataTransformer: transformUsers,
});
```

为了实现这种行为，我们需要给生成器添加一些“佐料”：`async/await`。这将在下一节中讨论。



#### 异步生成器

第一步，我将修改 `executeAsyncTask`，使每个请求的响应变得独立，即无需嵌套回调（`forkAsyncTask` 保持不变）：

```
function* forkAsyncTask(url) {
// 等待 fetch 完成
const response = yield fetch(url);
// 等待 JSON 转换完成
const jsonResponse = yield response.json();
// 等待转换函数
const transform = yield 'Give me a transform Data';
if (transform &&
jsonResponse &&
jsonResponse.length) {
return transform(jsonResponse)
}
// 返回解析后的 JSON 响应
return jsonResponse;
}
const executeAsyncTask = async ({
url,
dataTransformer,
}) => {
try {
const asyncTask = forkAsyncTask(url);
const asyncFetch = asyncTask.next().value;
const asyncFetchResponse = await asyncFetch;
const asyncJsonReponse = await asyncTask.next(asyncFetchResponse).value;
asyncTask.next(asyncJsonReponse);
return asyncTask.next(dataTransformer).value;
} catch (error) {
console.log('error: ', error.message);
return null;
}
}
```

`await` 看起来像 `yield`：我们等待当前语句完成，然后才进入下一行。与 `yield` 不同，它不是惰性的；它会自动进入下一行。

就个人而言，我更喜欢这种方式：兼具代码清晰度和性能。得益于生成器，我可以随时停止或取消处理。

使用 `async/await` 能确保 Promise 的`回调`代码在异步运行时仍然按顺序执行。

我们可以更进一步，创建一个 `Http FiFo 请求执行器`；来看看完整代码：

```
const httpFiFoRequestsExecutor = ({
onTaskSuccess,
onTaskFail,
}) => {
async function* execute(taskInfos, props) {
const {
taskIdentifier,
taskFn
} = taskInfos || {};
try {
const result = await taskFn(props);
if (onTaskSuccess) {
onTaskSuccess(
taskIdentifier,
result[result.length - 1],
result
);
}
const nextTask = yield result; // 等待下一个任务
yield* execute(nextTask, result); // 从头开始：递归调用
} catch (reason) {
if (onTaskFail) {
onTaskFail(taskIdentifier, reason);
}
const nextTask = yield reason; // 等待下一个任务
yield* execute(nextTask, props); // 从头开始：递归调用
}
}
// 初始化异步生成器
// 并将游标移动到第一个 yield 处。
const taskManager = execute({
taskIdentifier: null,
taskFn: () => [],
}, []);
taskManager.next();
const executeTask = (taskIdentifier, taskFn) => taskManager.next({
taskIdentifier,
taskFn,
});
return {
executeTask,
cancel: () => taskManager.return()
};
}
const httpRequestsExecutor = httpFiFoRequestsExecutor({
onTaskSuccess: (requestId, requestResponse, responsesStack) => {
console.log('onTaskSuccess requestId : ', requestId);
console.log('onTaskSuccess requestResponse : ', requestResponse);
console.log('onTaskSuccess responsesStack : ', responsesStack);
},
onTaskFail: (requestId, requestError) => {
console.log('onTaskFail requestId : ', requestId);
console.log('onTaskFail requestError : ', requestError.message);
},
});
function* forkAsyncTask(url) {
// 等待 fetch 完成
const response = yield fetch(url);
// 等待 JSON 转换完成
const jsonResponse = yield response.json();
// 等待转换函数
const transform = yield 'Give me a transform Data';
if (transform &&
jsonResponse &&
jsonResponse.length) {
return transform(jsonResponse)
}
// 返回解析后的 JSON 响应
return jsonResponse;
}
const executeAsyncTask = async ({
url,
dataTransformer,
}) => {
try {
const asyncTask = forkAsyncTask(url);
const asyncFetch = asyncTask.next().value;
const asyncFetchResponse = await asyncFetch;
const asyncJsonReponse = await asyncTask.next(asyncFetchResponse).value;
asyncTask.next(asyncJsonReponse);
return asyncTask.next(dataTransformer).value;
} catch (error) {
console.log('error: ', error.message);
return null;
}
}
const urlUsers = 'https://jsonplaceholder.typicode.com/users'
const transformUsers = (users) => (users && users.length) ?
users.map(user => ({
id: user.id,
email: user.email,
name: user.name,
})) : [];
const urlPosts = 'https://jsonplaceholder.typicode.com/comments'
const transformPosts = (posts) => (posts && posts.length) ?
posts.map(post => ({
postId: post.id,
email: post.email,
name: post.name,
})) : [];
httpRequestsExecutor
.executeTask('1', () => executeAsyncTask({
url: urlUsers,
dataTransformer: transformUsers,
}));
httpRequestsExecutor
.executeTask('2', () => executeAsyncTask({
url: urlPosts,
dataTransformer: transformPosts,
}));
// "onTaskSuccess requestId : ", "1"
// "onTaskSuccess requestId : ", "2"
```

异步任务按顺序执行：

- 如果第一个任务出错，第二个任务将继续独立运行。
- 第一个任务的延迟会导致第二个任务也延迟。

即使查询被堆叠，其执行进程也可随时取消：

```
httpRequestsExecutor
.executeTask('1', () => executeAsyncTask({
url: urlUsers,
dataTransformer: transformUsers,
}));
httpRequestsExecutor.cancel(); // 此行之后不执行任何操作
httpRequestsExecutor
.executeTask('2', () => executeAsyncTask({
url: urlPosts,
dataTransformer: transformPosts,
}));
```

一个利用这种混合模式强大功能的真实 API 示例是 [Redux Saga](https://redux-saga.js.org/)。

```
import { all, call } from 'redux-saga/effects'
// 正确，effect 将并行执行
const [users, repos] = yield all([
call(fetch, '/users'),
call(fetch, '/repos')
])
import {cancel, fork, take} from "redux-saga/effects"
const takeLatest = (pattern, saga, ...args) => fork(function*() {
let lastTask
while (true) {
const action = yield take(pattern)
if (lastTask) {
yield cancel(lastTask) // 如果任务已终止，取消操作将无效
}
lastTask = yield fork(saga, ...args.concat(action))
}
})
```

生成器可用于创建：

- 线程机制（启动、停止、暂停、恢复）
- 线程管理器（分叉、取消、返回）
- 流机制（惰性求值）

生成器和 `async/await` 为 Promise 提供了一种更熟悉、命令式的方法，可将 Promise 链转换为一系列语句。

你也可以选择仅使用 `async/await` 来处理信息，但这将阻止你执行逐步处理、惰性求值以及取消或暂停执行。

##### 关键要点

让我们总结一下：

- 生成器是按需（每次调用 `next()`）生成值序列的函数，而非一次性生成所有值。
- 与标准函数不同，生成器可以暂停和恢复其执行。
- 在生成一个值后，生成器的执行会暂停，不会阻塞主线程，并等待下一个请求。
- 生成器和 Promise（或 `async/await`）可以结合使用，以同步代码的简洁性处理异步任务。

基于这些交流和决策，Wiki 页面“内部清洁代码宣言”已由 Sarah 更新。



## 结论

总而言之，函数式编程是一种能够创建更简洁、更高效且更易于维护的代码的方法。

通过遵循强调简洁性、可预测性和不变性的原则，函数式编程为复杂问题提供了精妙的解决方案。

它编写出的代码不仅简洁，而且健壮、可扩展，并能应对软件行业不断变化的需求（例如并发）。

函数式方法不仅涵盖 JavaScript 代码，还包括用户界面（借助 React）和架构。

至此，我们已建立了编写整洁 JavaScript 代码所需的工具。在下一章中，我们将学习如何通过采用 SAGE(S) 模式来创建整洁的网络体验。

脚注 1 2 3 4 5 6 7 8 9

