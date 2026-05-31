# 3. 重构要点：你需要掌握的基础知识

在深入测试驱动开发之前，让我们讨论一些本书中会经常用到的常见重构手法。这些重构手法表面上看可能微不足道，似乎作用不大，但掌握它们能让你成为更高效的开发者。这不仅关乎你打字的速度，更在于你能否快速塑造和调整代码，以免丢失脑海中闪现的想法。

我整理了一份日常工作中最常用的重构手法清单，将在本节中呈现。

## 十种最常见的重构手法

就像其他许多领域一样，重构也遵循二八法则。如果你好奇的话，Martin Fowler 在他的著作《重构：改善既有代码的设计》中描述了大约 48 种常见重构手法，其中的 20%（`20% * 48 = 9.6`）大约是 10 种，这正是本章要涵盖的内容。

## 我们来谈谈问题——代码坏味道

> *任何傻瓜都能写出计算机能理解的代码。优秀的程序员能写出人类能理解的代码。*
>
> —Martin Fowler

以下是我在不同项目中遇到的一些常见代码坏味道或症状：

*   无意义的命名
*   过长的文件
*   过大的 Props 列表 (React)
*   计算逻辑与视图混杂 (React)
*   过度使用 Mock
*   不遵循既定原则

消除这些症状能极大提升代码的可读性和可维护性，这对于整洁代码至关重要。在接下来的部分，我们将详细讨论每一种症状。

### 过长的文件

过长文件这种代码坏味道指的是代码库中单个文件变得异常冗长，通常包含多个函数、类和其他组件。过长的文件难以浏览、理解和维护，并可能导致代码重复、性能下降以及可读性降低等问题。通常，最佳实践是保持文件尽可能小而专注，并在文件变得过大时将其拆分为多个独立文件。

### 过大的 Props 列表

过大 Props 列表问题指的是 React 组件接收大量 props 时出现的问题。随着时间的推移，这会使组件的代码难以阅读、理解和维护。它很糟糕，因为它违反了单一职责原则，并可能导致组件紧密耦合，难以重用或重构。此外，传递过多 props 可能导致性能问题，因为每当任何一个 props 发生变化时，React 都需要重新渲染该组件。

```
const BasketContainer = ({
testID,
orderData,
basketError,
addCoupon,
voucherSelected,
validationErrors,
clearErrors,
removeLine,
editLine,
hideOrderButton,
hideEditButton,
loading,
}: BasketContainerProps)
```

程序员倾向于把相关代码放在一起，这看似毫不费力。但根据我的经验，这可能是你能犯的最昂贵的错误。

大文件不好的原因有很多。首先，它难以阅读和理解。我们要明白，大部分开发工作在于理解现有代码，而不是编写新代码。其次，当文件很大时，变更的影响是不可预测的。文件越长，理解起来就越困难。大文件也意味着它试图在一个地方做太多事情，或者你可以称之为缺乏抽象。

### 计算逻辑与视图混杂

在 React 中将计算逻辑与渲染逻辑混杂在一起会使代码模块化程度降低、更难测试、更不易重用。同时也会让代码更难理解，更难以在不引入新错误的情况下进行修改。此外，它可能导致性能问题，因为重新渲染时额外的计算会拖慢渲染过程（重新渲染的频率可能比你想象的要高）。

```
const Order = () => {
const { t } = useTranslation('order');
const serviceText = serviceMethod === 'Pickup' ? t('PickUp') : t('Deliver');
const storeNameOrDeliveryAddress =
serviceMethod === 'Pickup'
? selectedStore && selectedStore.media.name
: selectedDeliveryAddress === undefined || '' || !selectedDeliveryAddress.displayAddress
? t('DeliveryAddressNotAvailable')
: selectedDeliveryAddress.displayAddress;
return
{...}

}
```



### 过度使用模拟对象

有时，你可能会在每个测试文件中看到一长串的 `mocks`，或者一个很长的 `beforeEach` 或 `afterEach` 块。在其他情况下，你可能会看到测试是在验证数据结构而非行为，但这些都属于“难以测试”的范畴。

```
const mockUseLocation = jest.fn().mockImplementation(() => ({ state: {} }))
jest.mock('@reach/router', () => ({
...jest.requireActual('@reach/router'),
navigate: jest.fn(),
useLocation: mockUseLocation,
}))
const mockShowAlert = jest.fn()
jest.mock('@company/hooks-and-hocs', () => ({
...jest.requireActual('@company/hooks-and-hocs'),
useSdkAvailable: jest.fn().mockImplementation(() => ({
found: true,
})),
useAlert: jest.fn().mockImplementation(() => ({
showAlert: mockShowAlert,
})),
//...
}))
```

在测试中使用过多的模拟对象可能产生一些不良后果，原因如下：

- **可能导致误报**：模拟对象用于模拟特定功能，但它们并非真实功能。这意味着，如果真实功能存在问题而模拟对象未能反映出来，你的测试可能会给你一种虚假的安全感。
- **可能导致脆弱的测试**：如果被测试代码的变更要求模拟对象也相应修改，你可能需要更新大量测试，这既耗时又容易出错。
- **可能降低测试的可读性和可维护性**：如果模拟对象过多，你的测试会变得难以理解和维护，从而导致错误并浪费时间。

### 未遵循既定原则

在计算机科学与软件工程行业不算悠久的历史中，我们有许多久经考验的设计原则，例如 SOLID、不要重复自己、你不会需要它等等。通常，只需遵循这些原则或模式，就能避免编写不整洁的代码。

不幸的是，许多开发者并未对这些原则给予足够重视，出于各种原因，他们只是将代码拼凑在一起，试图让应用程序能跑起来。说实话，我在项目中见过的许多软件并非经过设计，而仅仅是拼凑起来，期望它能正常工作。

好了，让我们先从 `ROT13` 的一个现有实现开始。

## 问题 – ROT13

本章中使用的代码片段实现了 `ROT13`。ROT13，即“旋转 13 个位置”，是一种简单的字母替换密码，它将一个字母替换为字母表中它后面第 13 个字母。因此 `A` 变成 `N`，`B` 变成 `O`，以此类推，直到 `M` 变成 `Z`。然后反转方向，所以 `N` 变成 `A`，`O` 变成 `B`，依此类推。

在本章中，我们将专注于 `ROT13` 的一种实现，并尝试应用不同的重构方法（以 WebStorm 快捷键为例进行演示），以得到更好的版本。

## 初始实现

我们这里已经有了一个实现；它显然有改进空间，但它能工作，并且可以通过所有测试：

```
export const convert = (str: string) => {
const letters = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
return str.split("")
.map((c) => {
const index = letters.indexOf(c);
if (index !== -1) {
if (index + 13 >= 26) {
return letters[index + 13 - 26];
} else {
return letters[index + 13];
}
}
return c;
}).join("");
};
```

对应的测试用例是：

- 给定 A 时返回 N
- 给定 N 时返回 A
- 给定 AB 时返回 NO（多字母）
- 给定 NO!! 时返回 AB!!（转换时保持其他符号不变）

在我们修改代码之前，先运行这些测试：

```
describe("ROT13", () => {
it("returns N when given A", () => {
expect(convert("A")).toEqual("N");
});
it("return A when given N", () => {
expect(convert("N")).toEqual("A");
});
it("return NO when given AB", () => {
expect(convert("AB")).toEqual("NO");
});
it("return AB!! when given NO!!", () => {
expect(convert("NO!!")).toEqual("AB!!");
});
});
```

现在所有测试都顺利通过。

![一个输出窗口截图，显示四个单元测试文件的初始实现结果。结果如下：分别通过四个测试文件和八个快照，耗时 0.136 秒，预估时间 1 秒。](img/510354_2_En_3_Fig1_HTML.jpg)

**图 3-1** 单元测试全部通过

在接下来的章节中，我们将审视上述实现，并使用 WebStorm 快捷键应用常用的重构方法，将代码转变为可维护的状态。您可以使用任何偏好的文本编辑器或 IDE 来完成此任务。

## 十大重构方法

本章将讨论的重构方法包括：

1.  **重命名变量**：更改变量名以提高清晰度和可读性。
2.  **更改函数声明**：修改函数签名以更好地体现其行为与用途。
3.  **重命名参数**：更新函数参数名以更好地反映其含义与用法。
4.  **提取变量**：创建新变量存储中间值，提高可读性与可维护性。
5.  **提取常量**：创建新常量存储常用值，提高代码清晰度。
6.  **提取参数**：创建新的函数参数以增加灵活性与复用性。
7.  **提取函数**：创建新函数以封装一组相关语句，提高模块化。
8.  **移动语句**：重新排列语句顺序以提高清晰度和可读性。
9.  **移动字段**：将字段从一个类移动到另一个类，以更好地对齐职责并提高可维护性。
10. **内联变量**：移除冗余或不必要的变量以简化代码。
11. **简化逻辑**：简化复杂的逻辑表达式以提高清晰度和可读性。

让我们一起进行代码变换。

### 第 1 步：移动语句

移动语句可能是你能找到的最简单的重构方法，但有时它能产生巨大的影响。想象一下，整理源码文件中的代码就像整理你书桌上的东西或书架上的书籍一样。试想一下，如果《魔法石》被放在《UNIX 网络编程》和《TCP/IP 详解》之间，你会怎么做？没错，把《魔法石》移到它自己的分类中。

我们在代码中也经常看到这种情况，因此移动语句是一种非常有效的技术，能使代码阅读起来更流畅、更连贯。

在 WebStorm 中，只需按 `Command+Shift+向上/向下` 键即可上下移动代码。你可以选择多行、一个代码块（例如一个 `for` 块），甚至一个函数，然后上下移动它们。

```
const letters = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
export const convert = (str: string) => {
return str.split("")
.map((c) => {
const index = letters.indexOf(c);
if (index !== -1) {
if (index + 13 >= 26) {
return letters[index + 13 - 26];
} else {
return letters[index + 13];
}
}
return c;
}).join("");
};
```



### 第 2 步：提取常量

当你发现某个表达式过长，或者需要一个概念来承载它时，最好为其创建一个变量。在 JavaScript 或 TypeScript 中，我并不将变量、字段和常量视为不同的重构操作。它们唯一的区别在于放置的作用域不同。

对于以下代码片段，空字符串可以被提取为一个名为 `separator` 的变量，因为它正好起到了分隔符的作用。同时，常量 `13` 可以被提取为 `shift` 或 `offset`，以表明其含义（我们稍后会这样做）。

在 WebStorm 中按下 `Command+Option+V` 即可完成此操作：

```
const letters = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
export const convert = (str: string) => {
return str.split(separator)
.map((c) => {
const index = letters.indexOf(c);
if (index !== -1) {
if (index + 13 >= 26) {
return letters[index + 13 - 26];
} else {
return letters[index + 13];
}
}
return c;
}).join(separator);
};
```

这并没有什么特别之处。整洁代码的一个重要方面是，它不应该让阅读者感到意外。它应当是简单明了的。

### 第 3 步：提取函数

函数是许多编程语言中最重要的构建块，也是放置业务逻辑和表达式的理想场所。如果不仔细留意，它很容易变得过于庞大或包含过多内容。

尽管对于函数体应该有多少行代码并没有硬性规定，但我倾向于让函数保持短小。如果函数变得过长，我会从一些语句中提取出子函数，使其更易读、更易修改。这里的关键在于如何命名你提取出来的函数。

例如，`map` 内部的匿名函数可以被提取为一个独立的函数，这样会更易于阅读和测试（或者在其他地方复用）。

提取函数的快捷键是 `Command+Option+M`（在面向对象语言中，M 代表方法）。

```
const letters = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
const transform = (c: string) => {
const index = letters.indexOf(c);
if (index !== -1) {
if (index + 13 >= 26) {
return letters[index + 13 - 26];
} else {
return letters[index + 13];
}
}
return c;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

### 第 4 步：重命名参数

重命名函数的参数与重命名其内部的变量同样重要。一个好的参数名应该能说明该参数期望接收什么。你可能有自己的命名约定。例如，`aLetter` 是我在一些旧代码库中常见的一种命名方式。我更喜欢为参数名使用通用且简短的名字。

在 WebStorm 中按下 `Command+Option+P` 可以启动重命名过程。会弹出一个小的提示框，完成编辑后，按 Enter 键确认，所有引用都会自动更新。

```
const letters = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
const transform = (letter: string) => {
const index = letters.indexOf(letter);
if (index !== -1) {
if (index + 13 >= 26) {
return letters[index + 13 - 26];
} else {
return letters[index + 13];
}
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

### 第 5 步：重命名变量

变量的重命名也是如此。很多时候，我想不出一个好名字，就会先用一个相当通用的名字，比如 `x` 或 `segment`，作为占位符。一旦我做出了更改，并对变量所保存的内容有了更好的理解，就会修改变量名。

```
const dict = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
const transform = (letter: string) => {
const index = dict.indexOf(letter);
if (index !== -1) {
if (index + 13 >= 26) {
return dict[index + 13 - 26];
} else {
return dict[index + 13];
}
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

旧的变量名 `letters` 有点不清晰，所以我按下 `Shift+F6` 将其重命名为 `dict`。这是一个通用的重命名快捷键，也可以用于重命名函数。

由于函数 `transform` 中还有不少行代码，我们可以再次应用提取函数。

### 第 6 步：提取函数

再次按下 `Command+Option+M`，在这里提取一个名为 `getLetterWithOffset` 的新函数。这样，我们使 `transform` 函数稍微简化了一些。请注意一个通用原则：**函数越小，复用的可能性就越大**。我们的目标不是追求函数短小，而是可复用性很重要。

```
const dict = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
const getLetterWithOffset = (letter: string) => {
const index = dict.indexOf(letter);
if (index + 13 >= 26) {
return dict[index + 13 - 26];
} else {
return dict[index + 13];
}
}
const transform = (letter: string) => {
const index = dict.indexOf(letter);
if (index !== -1) {
return getLetterWithOffset(letter);
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

请注意，函数是大多数语言中最重要的构建块，因此请多加关注函数的大小和含义。一旦发现函数过于庞大，尝试使用“提取函数”将其分解。

### 第 7 步：用 `?` 替换 `if-else`

在 WebStorm 中，如果你按下 `Option+Enter`，会弹出一些与上下文相关的建议。例如，如果一个 `if-else` 语句既简短又直接，我倾向于使用三元运算符来替换它。

```
const dict = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
const getLetterWithOffset = (letter: string) => {
const index = dict.indexOf(letter);
return index + 13 >= 26 ? dict[index + 13 - 26] : dict[index + 13];
}
const transform = (letter: string) => {
const index = dict.indexOf(letter);
if (index !== -1) {
return getLetterWithOffset(letter);
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

在 WebStorm 中，当你不知道要优化什么时，`Option+Enter` 常常会给你很好的选择。我也用它来修复自动导入问题，比如当它提示某些常量、类型或函数未定义时，或者修复不兼容的类型问题。

### 第 8 步：提取函数

让我们再次按下 `Command+Option+M` 来执行提取函数操作，将索引计算抽离成一个独立的函数。一旦我们有了 `getIndex`，是不是感觉某种模式即将浮现？

```
const dict = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
const getIndex = (index: number) => {
return index + 13 >= 26 ? index + 13 - 26 : index + 13;
}
const getLetterWithOffset = (letter: string) => {
const index = dict.indexOf(letter);
return dict[getIndex(index)];
}
const transform = (letter: string) => {
const index = dict.indexOf(letter);
if (index !== -1) {
return getLetterWithOffset(letter);
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

即使在某些情况下，创建一个新函数看似不必要，但这样做是值得的，因为在很多情况下，一旦你提取了一个新函数，一些重复的代码就会像魔法般地出现。而最坏的情况是，你总可以在 WebStorm 中按下 `Command+Option+N`，将提取出的逻辑内联回去。



### 步骤 9：提取参数

`提取参数` 通常发生在函数内部进行大型重构时。当你需要某个内部状态从外部传入，并且此时不希望使用全局常量时，可以先提取一个参数，然后在调用处传入一个变量（可以是全局常量）。

```
const dict = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
const getIndex = (index: number, offset: number) => {
return index + offset >= 26 ? index + offset - 26 : index + offset;
}
const getLetterWithOffset = (letter: string) => {
const index = dict.indexOf(letter);
return dict[getIndex(index, 13)];
}
const transform = (letter: string) => {
const index = dict.indexOf(letter);
if (index !== -1) {
return getLetterWithOffset(letter);
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

这里，我们先用 `Command+Option+P` 提取一个带有默认值的可选参数，这样就不会破坏任何现有代码。然后我们可以检查所有调用点并修复它们。

### 步骤 10：提取常量

这里的 `13` 似乎没什么实际意义，所以让我们用 `Command+Option+C` 给它起个更好的名字。请注意，你可以使用一组键盘快捷键来提取常量 (`Command+Option+C`)、提取变量 (`Command+Option+V`)、提取参数 (`Command+Option+P`) 和提取方法(函数) (`Command+Option+M`)。

```
const dict = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
const getIndex = (index: number, offset: number) => {
return index + offset >= 26 ? index + offset - 26 : index + offset;
}
const getLetterWithOffset = (letter: string) => {
const index = dict.indexOf(letter);
const shift = 13;
return dict[getIndex(index, shift)];
}
const transform = (letter: string) => {
const index = dict.indexOf(letter);
if (index !== -1) {
return getLetterWithOffset(letter);
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

### 步骤 11：滑动语句

然后我们将这个常量上移到变量定义区域，为下一步做准备：

```
const dict = "ABCDEFGHIJKLMNOPORSTUVWXYZ";
const separator = "";
const shift = 13;
const getIndex = (index: number, offset: number) => {
return index + offset >= 26 ? index + offset - 26 : index + offset;
}
const getLetterWithOffset = (letter: string) => {
const index = dict.indexOf(letter);
return dict[getIndex(index, shift)];
}
const transform = (letter: string) => {
const index = dict.indexOf(letter);
if (index !== -1) {
return getLetterWithOffset(letter);
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

正如我们之前提到的，你不仅可以滑动一条语句，还可以滑动多条语句、一个代码块或一个函数。选中代码块，然后按 `Command+Shift+Up/Down`。

### 步骤 12：移动字段

通常，当你将语句上移到更高作用域或提取一些工具函数后，很快会意识到将它们移动到一个地方以便其他模块使用可能是个好主意。此外，我发现即使这些代码不常被复用，将它们移到一个单独的文件中也能使当前文件更加简洁，从而更容易阅读和理解。

按下 `F6` 会弹出一个窗口；然后选择你想要移出的变量和函数，输入一个文件名，就完成了。如果文件不存在，WebStorm 会为你创建一个。否则，内容将被追加到现有文件中。

假设我们想要移动

```
export const dict = "ABCDEFGHIJKLMNOPQRSTUVWXYZ";
export const separator = "";
export const shift = 13;
```

到文件 `constants.ts` 中，然后在文件 `convert.ts` 中引用这些常量：

```
import {dict, separator, shift} from "./constants";
const getIndex = (index: number, offset: number) => {
return index + offset >= 26 ? index + offset - 26 : index + offset;
}
const getLetterWithOffset = (letter: string) => {
const index = dict.indexOf(letter);
return dict[getIndex(index, shift)];
}
const transform = (letter: string) => {
const index = dict.indexOf(letter);
if (index !== -1) {
return getLetterWithOffset(letter);
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

### 步骤 13：函数转换为箭头函数

现在，箭头函数应该是你的默认选择。一旦你习惯了，它会更简洁、更清晰。我只在极少数情况下使用传统的函数声明（带有 `function` 关键字），例如在 `displayName` 很重要的 React 函数名中。

```
import {dict, separator, shift} from "./constants";
const getIndex = (index: number, offset: number) => {
return index + offset >= 26 ? index + offset - 26 : index + offset;
}
const getLetterWithOffset = (letter: string) => {
const index = dict.indexOf(letter);
return dict[getIndex(index, shift)];
}
const transform = (letter: string) => {
if (dict.indexOf(letter) !== -1) {
return getLetterWithOffset(letter);
}
return letter;
}
export const convert = (str: string) => {
return str.split(separator)
.map(transform).join(separator);
};
```

这可以通过 `Option+Enter` 完成。WebStorm 会显示一些很棒的建议。在这种情况下，**转换为持有箭头函数的变量** 就能完成工作。

### 步骤 14：简化逻辑

最后，让我们做一些最终调整，使代码看起来更专业。

例如：

- 简化单语句箭头函数。
- 使用 `dict.includes` 替代 `dict.indexOf`。
- 使用 `dict.length` 替代硬编码的 `26`。
- 当索引超出 `dict` 边界时，使用取模运算 `%` 获取新索引。

```
import {dict, separator, shift} from "./constants";
const getIndex = (index: number, offset: number) =>
(index + offset) % dict.length;
const getLetterWithOffset = (letter: string) => {
const index = dict.indexOf(letter);
return dict[getIndex(index, shift)];
}
const transform = (letter: string) =>
dict.includes(letter) ? getLetterWithOffset(letter) : letter
export const convert = (str: string) =>
str.split(separator)
.map(transform).join(separator);
```

当我们再次运行所有测试时，结果完全符合预期，这并不令人意外。

## 总结

回顾一下，本章提供了关于如何使用键盘快捷键（在 WebStorm IDE 中）简化代码并使其更易于修改的分步指南。通过掌握这些基本重构技巧，你可以提高编码效率和生产力。随时根据需要回顾本章内容，并可以自由进入下一章，继续构建你的编码技能。

