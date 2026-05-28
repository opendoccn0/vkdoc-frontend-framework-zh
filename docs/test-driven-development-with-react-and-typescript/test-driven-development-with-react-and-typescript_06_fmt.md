# 2. Jest 入门

在本章中，我们将探索 [Jest](https://jestjs.io/)⁷ 的关键概念和特性，Jest 是一个流行的 JavaScript 测试框架。我们将涵盖不同类型的 `匹配器`，以及强大灵活的 `expect` 和用于单元测试的有用 Mock 功能。此外，我们将学习如何以易于维护的方式组织我们的测试套件，并探索从实际项目中总结出的最佳实践。到本章结束时，你将扎实理解 Jest 的能力以及如何在你的项目里有效使用它。

本书将使用 `ES6` 作为主要编程语言。

首先，我们将引导您设置环境，以编写您的第一个测试。在本书中，我们将使用 `ES6` 作为主要编程语言。

## 搭建环境

要跟随本书的示例进行学习，你需要安装 `node.js`，我们将使用它作为主要平台。如果你使用的是安装了 `homebrew` 的 `MacOS`，可以通过运行以下命令来安装 `node`：

```
brew install node
```

如果你使用的是其他操作系统或偏好其他方式，可以从[这里](https://nodejs.org/en/download/)下载 `node`。^(⁸)

一旦你在本地安装了 `node`，就可以使用 `npm`（Node 包管理器）来安装 Node 包。`npm` 是一个与 `node` 运行时捆绑在一起的二进制程序。

### 安装并配置 Jest

`Jest` 是来自 `Facebook` 的一个测试框架，它允许开发人员以更易读的语法编写可靠且运行快速的测试。它可以监视测试/源文件的变化，并自动重新运行必要的测试。这让你能够快速获得反馈，而这是 `TDD` 中的一个关键因素。反馈的速度甚至能决定 `TDD` 是否适合你。简单来说，测试运行得越快，开发人员的效率就越高。

首先，为我们的实验创建一个文件夹，并用 `package.json` 初始化该文件夹，以管理后续的所有包安装：

```
mkdir jest-101
cd jest-101
npm init -y # 使用默认设置初始化当前文件夹
```

当你将 `jest` 作为 `development dependency`（开发依赖）安装时，这意味着 `jest` 仅在项目的开发阶段需要，而最终的生产包中不需要它。这有助于保持生产包的精简，并专注于用户所需的必要组件。

```
npm install --save-dev jest
```

安装完成后，你可以运行 `jest --init` 来指定一些默认设置，例如 `jest` 应在哪里查找测试文件和源代码，`jest` 应针对哪个环境（有很多种）运行（浏览器或用于后端的 Node），等等。你需要回答一些问题，让 `jest` 了解你的需求；现在，我们只需对所有问题回答 `Yes` 来接受所有默认设置。

请注意，如果你已全局安装了 `jest`（通过 `npm install jest -g`），可以直接使用以下命令来 `init` 配置：

```
jest --init
```

否则，你将不得不通过 `npx` 使用本地安装，它会在 `node_modules/.bin/` 中查找 `jest` 二进制文件并调用它：

```
npx jest --init
```

为简单起见，我们使用 `node` 作为测试环境，不生成 `coverage report`（覆盖率报告），其他所有默认设置如下：

```
npx jest --init
```

以下问题将帮助 Jest 为你的项目创建合适的配置：

```
✔ 配置文件是否要使用 TypeScript？... 否
✔ 选择用于测试的测试环境 › node
✔ 是否需要 Jest 添加覆盖率报告？... 否
✔ 应使用哪个提供程序来检测覆盖率代码？› v8
✔ 是否在每次测试前自动清除模拟调用、实例、上下文和结果？... 否
文本内容如下：配置文件已创建在 users、juntao、i code it、ideas、jest 101 以及 jest dot config dot j s。每个词后都有一个斜杠。
```

要在 `jest-101` 中使用 TypeScript，我们需要先安装并配置 `babel`。如果你不熟悉 `babel`，别担心——我们会在下一章介绍。本质上，`babel` 是一个可以将 TypeScript 转换为 JavaScript 运行时（Node）能够理解的 JavaScript 的工具。

```
npm install --save-dev babel-jest @babel/core @babel/preset-env
```

然后在项目根目录（`jest-101` 文件夹）下创建一个 `babel.config.js` 文件，内容如下：

```
module.exports = {
presets: [['@babel/preset-env', {targets: {node: 'current'}}]],
};
```

现在，为我们的源代码启用 TypeScript：

```
npm install --save-dev @babel/preset-typescript
```

并将 `babel.config.js` 修改为以下内容：

```
module.exports = {
presets: [
['@babel/preset-env', {targets: {node: 'current'}}],
'@babel/preset-typescript',
],
};
```

一切准备就绪。接下来，开始编写我们的第一个 Jest 测试。

## 初识 Jest

太棒了，我们现在可以编写一些测试来验证所有部分是否能协同工作了。创建一个名为 `src` 的文件夹，并在其中放入两个文件：`calc.test.ts` 和 `calc.ts`。

文件以 `"test.ts"` 结尾，这意味着它是一种 `jest` 能够识别并视为测试的模式，正如我们在之前生成的 `jest.config.js` 中所定义的那样：

```
// Jest 用于检测测试文件的 Glob 模式
// testMatch: [
//   "**/__tests__/**/*.[jt]s?(x)",
//   "**/?(*.)+(spec|test).[tj]s?(x)"
// ],
```

请注意，以上配置是默认生成的，你可以修改它以支持其他文件名模式。我们保持原样，因为 `ts` 已经包含在内了。

现在，向我们的 `calc.test.ts` 文件中添加一些代码：

```
import { add } from "./calc";
describe("calculator", function () {
it("should be able to add two numbers", function () {
expect(add(1, 2)).toEqual(3);
});
});
```

在 Jest 中，`describe` 函数用于将相关的测试分组，并在测试套件内创建逻辑结构。它提供了一种基于特定功能、组件或特性来组织和分类测试的方法。而 `it` 函数，也称为测试用例或规范，用于在测试套件内定义一个单独的测试。它代表了你想要在代码中验证的一个特定场景或行为。

`describe` 函数接受两个参数：一个描述字符串和一个回调函数。描述字符串通常是对该组测试目标的简要说明。回调函数则包含实际的测试或嵌套的 `describe` 块。

`it` 函数接受两个参数：一个描述字符串和一个回调函数。描述字符串描述了你要测试的行为或结果。回调函数包含实际的测试断言或期望值。

在我们的示例中，断言 `expect(add(1, 2)).toEqual(3)` 检查了使用参数 `1` 和 `2` 调用 `add` 函数的结果是否等于 `3`。

`add` 函数从另一个文件导入，其实现如下：

```
function add(x: number, y: number) {
return x + y;
}
export { add };
```

运行测试并检查结果：

```
npm run test
```

你会看到类似下面的输出：

```
npm run test
> jest-101@1.0.0 test
> jest
PASS  src/calc.test.ts
calculator
✓ add two numbers (1 ms)
Test Suites: 1 passed, 1 total
Tests:       1 passed, 1 total
Snapshots:   0 total
Time:        0.259 s, estimated 1 s
Ran all test suites.
```

太棒了，我们成功运行了第一个测试！

### Jest 中的基本概念

通过利用 `describe` 和 `it` 的强大功能，你可以构建测试套件，增强可读性，并更有效地传达测试意图。这些函数构成了在 Jest 中创建全面且组织良好的测试套件的基石。让我们深入 Jest 测试的世界，充分利用 `describe` 和 `it` 的潜能，确保代码的质量和可靠性。

### Jest API：`describe` 和 `it`

例如，我们可以将所有的算术运算归为一组：

```
describe("calculator", () => {
  it("should perform addition", () => {});
  it("should perform subtraction", () => {});
  it("should perform multiplication", () => {});
  it("should perform division", () => {});
});
```

此外，我们还可以像这样嵌套`describe`函数：

```
describe("calculator", () => {
  describe("should perform addition", () => {
    it("adds two positive numbers", () => {});
    it("adds two negative numbers", () => {});
    it("adds one positive and one negative numbers", () => {});
  });
});
```

其核心思想是将相关的测试分组，这样测试描述对于维护者来说更容易理解。如果你能用业务领域的术语来描述`description`（即`describe`和`it`函数的第一个参数），那会更有帮助。这样，测试套件就更容易理解，并且与最终受益于被测试软件的`利益相关者`的需求更加契合。

### 组织测试，方便维护

例如，当你在开发一个酒店预订应用时，测试读起来就像这样：

```
describe("Hotel Sunshine", () => {
  describe("Reservation", () => {
    it("should make a reservation when there are enough rooms available", () => {});
    it("should warn the administrator when there are only 5 available rooms left", () => {});
  });
  describe("Checkout", () => {
    it("should check if any appliance is broken", () => {});
    it("should refund guest when checkout is earlier than planned", () => {});
  });
});
```

你有时可能会发现测试用例中存在一些重复代码，例如，在每个测试中设置测试对象是很常见的：

```
describe("addition", () => {
  it("adds two positive numbers", () => {
    const options = {
      precision: 2,
    };
    const calc = new Calculator(options);
    const result = calc.add(1.333, 3.2);
    expect(result).toEqual(4.53);
  });
  it("adds two negative numbers", () => {
    const options = {
      precision: 2,
    };
    const calc = new Calculator(options);
    const result = calc.add(-1.333, -3.2);
    expect(result).toEqual(-4.53);
  });
});
```

### 设置与清理

为了减少重复，我们可以利用`Jest`提供的`beforeEach`函数来定义可重用的对象实例。这个函数会在`Jest`运行每个测试用例之前自动调用。在我们的例子中，`calculator`实例可以在同一个`describe`块内的所有测试用例中使用，这是一种方便且高效的方式来减少代码重复：

```
describe("addition", () => {
  let calc = null;
  beforeEach(() => {
    const options = {
      precision: 2,
    };
    calc = new Calculator(options);
  });
  it("adds two positive numbers", () => {
    const result = calc.add(1.333, 3.2);
    expect(result).toEqual(4.53);
  });
  it("adds two negative numbers", () => {
    const result = calc.add(-1.333, -3.2);
    expect(result).toEqual(-4.53);
  });
});
```

你可能想知道是否存在一个名为`afterEach`的对应函数，或者是否有办法处理清理任务。答案是肯定的！`Jest`提供了一个`afterEach`函数，可用于在每个测试用例运行后执行任何必要的清理工作：

```
describe("database", () => {
  let db = null;
  beforeEach(() => {
    db.connect("localhost", "9999", "user", "pass");
  });
  afterEach(() => {
    db.disconnect();
  });
});
```

在这个例子中，我们在每个测试用例之前建立数据库连接，并在之后关闭连接。在实际场景中，你可能还需要在`afterEach`步骤中添加一个函数来回滚任何数据库更改或执行其他清理任务。

此外，如果你需要在所有测试用例开始之前设置某些内容，并在它们全部完成后进行清理，你可以使用`Jest`提供的`beforeAll`和`afterAll`函数：

```
beforeAll(() => {
  db.connect("localhost", "9999", "user", "pass");
});
afterAll(() => {
  db.disconnect();
});
```

### 在 Jest 中使用匹配器

`Jest`提供了各种辅助函数（匹配器），开发人员可以在编写测试时用于断言。这些匹配器允许你在不同场景下测试各种数据类型。我们从一个基础例子开始，然后逐步讲解更高级的用法。

#### 基本用法

##### 相等性

`toEqual`和`toBe`可能是你在几乎所有测试用例中都会发现和使用的最常见的匹配器。顾名思义，它们用于断言值是否彼此相等（实际值和期望值）。

例如，它可以用于`字符串`、`数字`或组合对象：

```
it("basic usage", () => {
  expect(1 + 1).toEqual(2);
  expect("Juntao").toEqual("Juntao");
  expect({ name: "Juntao" }).toEqual({ name: "Juntao" });
});
```

而对于`toBe`：

```
it("basic usage", () => {
  expect(1 + 1).toBe(2); // 通过
  expect("Juntao").toBe("Juntao"); // 通过
  expect({ name: "Juntao" }).toBe({ name: "Juntao" }); // 失败
});
```

最后一次测试将会失败。对于`字符串`、`数字`和`布尔值`这样的原始类型，你可以使用`toBe`来测试相等性。而对于`对象`，`jest`内部使用`Object.is`进行检查，这是严格的，并且通过内存地址比较对象。所以，如果你想确保所有字段都匹配，请使用`toEqual`。

##### 用于反向匹配的 `.not` 方法

`Jest`还提供了`.not`，你可以用它来断言相反的值：

```
it("basic usage", () => {
  expect(1 + 2).not.toEqual(2);
});
```

有时，你可能不需要精确匹配。比如，你想要一个字符串匹配某个特定的模式。那么你可以改用`toMatch`：

```
it("match regular expression", () => {
  expect("juntao").toMatch(/\w+/);
});
```

事实上，你可以编写任何有效的正则表达式：

# Jest 匹配器详解

`Jest`使得处理`字符串`非常容易。不过，你也可以使用数字进行比较：

```javascript
it("match numbers", () => {
  expect("185-3345-3343").toMatch(/^\d{3}-\d{4}-\d{4}$/);
  expect("1853-3345-3343").not.toMatch(/^\d{3}-\d{4}-\d{4}$/);
});
```

```javascript
it("compare numbers", () => {
  expect(1 + 2).toBeGreaterThan(2);
  expect(1 + 2).toBeGreaterThanOrEqual(2);
  expect(1 + 2).toBeLessThan(4);
  expect(1 + 2).toBeLessThanOrEqual(4);
});
```

## 数组和对象的匹配器

`Jest`还提供了用于`数组`和`对象`的匹配器。

### `toContainEqual` 和 `toContain`

例如，测试一个元素是否包含在`数组`中是很常见的：

```javascript
const users = ["Juntao", "Abruzzi", "Alex"];
it("match arrays", () => {
  expect(users).toContainEqual("Juntao");
  expect(users).toContain(users[0]);
});
```

请注意，`toContain`和`toContainEqual`之间存在差异。基本上，`toContain`通过使用`===`严格比较元素来检查项目是否在列表中。另一方面，`toContainEqual`仅检查值（而非内存地址）。

例如，如果你想检查一个对象是否在列表中：

```javascript
it("object in array", () => {
  const users = [{ name: "Juntao" }, { name: "Alex" }];
  expect(users).toContainEqual({ name: "Juntao" }); // 通过
  expect(users).toContain({ name: "Juntao" }); // 失败
});
```

第二个断言将会失败，因为它使用了更严格的比较。由于对象只是其他 JavaScript 原始类型的组合，我们可以使用点符号来测试字段的`存在性`，或者对对象中的字段使用前面的匹配器：

```javascript
it("match object", () => {
  const user = {
    name: "Juntao",
    address: "Xian, Shaanxi, China",
  };
  expect(user.name).toBeDefined();
  expect(user.age).not.toBeDefined();
});
```

## 强大的函数 `expect`

在前面的章节中，我们已经初步见识了 `matcher` 的强大之处。现在，让我们来探索 `Jest` 提供的另一个强大工具：`expect` 对象。

`expect` 对象自带了一些有用的辅助函数，例如：

- `expect.stringContaining`

- `expect.arrayContaining`

- `expect.objectContaining`

使用这些函数，你可以创建自定义的 `matcher`。例如：

```javascript
it("字符串包含", () => {
  const givenName = expect.stringContaining("Juntao");
  expect("Juntao Qiu").toEqual(givenName);
});
```

这里的变量 `givenName` 并非一个简单的值，而是一个新的匹配器，用于匹配包含 `Juntao` 的字符串。

类似地，你可以使用 `arrayContaining` 来检查数组的一个子集：

```javascript
describe("数组", () => {
  const users = ["Juntao", "Abruzzi", "Alex"];
  it("数组包含", () => {
    const userSet = expect.arrayContaining(["Juntao", "Abruzzi"]);
    expect(users).toEqual(userSet);
  });
});
```

乍看之下可能有些奇怪，但一旦理解了，这种模式就能帮助你构建更复杂的匹配器。

例如，假设我们从后端 API 获取了一些数据，其载荷如下所示：

```typescript
interface User {
  name: string;
  address: string;
  projects: Project[];
}

interface Project {
  name: string;
}

const user: User = {
  name: "Juntao Qiu",
  address: "Xian, Shaanxi, China",
  projects: [
    { name: "ThoughtWorks University" },
    { name: "ThoughtWorks Core Business Beach" },
  ],
};
```

无论出于何种原因，在我们的测试中我们完全不关心 `address` 字段。我们关心的是 `name` 字段是否包含 `Juntao`，以及 `project.name` 是否包含 `ThoughtWorks`。

### `containing` 函数族

那么，让我们使用 `stringContaining`、`arrayContaining` 和 `objectContaining` 来定义一个匹配器，如下所示：

```javascript
const matcher = expect.objectContaining({
  name: expect.stringContaining("Juntao"),
  projects: expect.arrayContaining([
    { name: expect.stringContaining("ThoughtWorks") },
  ]),
});
```

这个表达式精确地描述了我们期望的结果，然后我们可以使用 `toEqual` 进行断言：

```javascript
expect(user).toEqual(matcher);
```

正如你所见，这种模式非常强大。基本上，你可以像用自然语言一样定义匹配器。它甚至可以用在前端和后端服务之间的 `契约` 中。

## 构建你自己的匹配器

`Jest` 也允许你扩展 `expect` 对象来定义自己的匹配器。通过这种方式，你可以增强默认的匹配器集，并使测试代码更具可读性。

在本节中，让我们看一个具体的例子。我们将使用一个名为 `jsonpath` 的包，它可以从 JSON 对象中提取数据，或者使用 JSONPath 表达式转换 JSON 数据。

JSONPath 是一种用于搜索和操作 JSON 数据的查询语言。它类似于用于搜索 XML 数据的 XPath，但 JSONPath 是专门为 JSON 数据设计的。

### 示例：jsonpath 匹配器

首先，让我们将 `jsonpath` 安装到项目根目录 `jest-101` 中：

```bash
npm install jsonpath --save
```

然后像这样使用它：

```javascript
import jsonpath from "jsonpath";

const user = {
  name: "Juntao Qiu",
  address: "Xian, Shaanxi, China",
  projects: [
    { name: "ThoughtWorks University" },
    { name: "ThoughtWorks Core Business Beach" },
  ],
};

const result = jsonpath.query(user, "$.projects");
console.log(JSON.stringify(result));
```

你将得到结果：

```json
[
  [
    { name: "ThoughtWorks University" },
    { name: "ThoughtWorks Core Business Beach" },
  ],
]
```

查询 `$.projects[0].name`

```javascript
const result = jsonpath.query(user, '$.projects[0].name')
```

将得到

```json
["ThoughtWorks University"]
```

如果路径没有匹配到任何内容，`query` 将返回一个空数组 (`[]`)：

```javascript
const result = jsonpath.query(user, '$.projects[0].address')
```

## 扩展 `expect` 函数

让我们使用函数 `expect.extend` 定义一个名为 `toMatchJsonPath` 的扩展匹配器：

```javascript
import jsonpath from "jsonpath";

expect.extend({
  toMatchJsonPath(received, argument) {
    const result = jsonpath.query(received, argument);
    if (result.length > 0) {
      return {
        pass: true,
        message: () => "匹配成功",
      };
    } else {
      return {
        pass: false,
        message: () =>
          `期望 ${JSON.stringify(received)} 匹配 jsonpath ${argument}`,
      };
    }
  },
});
```

在内部，`Jest` 会向自定义匹配器传递两个参数。第一个是实际结果——你传递给 `expect()` 函数的那个值。第二个是传递给匹配器的期望值，在我们的例子中就是 `toMatchJsonPath`。

至于返回值，它是一个简单的 JavaScript 对象，包含 `pass`（一个布尔值，表示测试是否通过）和 `message`（一个描述通过或失败原因的字段）。

定义完成后，你就可以像使用其他内置匹配器一样，在测试中使用它：

```javascript
describe("jsonpath", () => {
  it("匹配 jsonpath", () => {
    const user = {
      name: "Juntao",
    };
    expect(user).toMatchJsonPath("$.name");
  });

  it("不匹配 jsonpath", () => {
    const user = {
      name: "Juntao",
      address: "ThoughtWorks",
    };
    expect(user).not.toMatchJsonPath("$.age");
  });
});
```

是不是很令人印象深刻？当你想要使用领域特定语言时，这项技术对于让你的 `matcher` 更具可读性非常有用。

例如：

```javascript
const employee = {};
expect(employee).toHaveName("Juntao");
expect(employee).toBelongToDepartment("Product Halo");
```

## Mocking 与 Stubbing

在单元测试期间，通常需要避免真正调用底层的外部函数。在这种情况下，我们可以使用一种叫做 `mocking` 的技术，即模拟函数调用，而不是实际调用它。例如，在测试电子邮件模板功能时，我们可能不希望给真实的客户发送一封邮件。相反，我们可以测试生成的 HTML 是否包含正确的内容，或者验证是否向特定地址发送了一封邮件。同样，连接生产数据库来测试删除 API，在大多数场景下也是不可接受的。

而在 Jest 中，有很多方法可以进行 mocking。

### 用于监视的 `jest.fn`

作为开发人员，我们需要建立一种机制来实现这一点。`Jest` 提供了多种方法来实现 `mock`。最简单的方法是使用函数 `jest.fn` 来为一个函数设置监视：

```javascript
it("创建一个可调用的函数", () => {
  const mock = jest.fn();
  mock("Juntao");
  expect(mock).toHaveBeenCalled();
  expect(mock).toHaveBeenCalledWith("Juntao");
  expect(mock).toHaveBeenCalledTimes(1);
});
```

你可以使用 `jest.fn()` 创建一个可调用的函数，就像其他普通函数一样，只是它提供了可审计的能力。一个 `mock` 可以追踪所有对它的调用。它可以记录调用次数以及每次调用时传入的参数。这非常有用，因为在许多场景中，我们只想确保某个特定函数已经被调用，并且使用了指定的参数和正确的顺序——我们不必真正执行该调用。

### Mock 实现

前面例子中的哑 `mock` 对象不执行任何有趣的操作。下面这个更有意义：

```javascript
it("模拟实现", () => {
  const fakeAdd = jest.fn().mockImplementation((a, b) => 5);
  expect(fakeAdd(1, 1)).toBe(5);
  expect(fakeAdd).toHaveBeenCalledWith(1, 1);
});
```

除了定义一个静态的 `mock`，你也可以自己定义实现。真实的实现可能非常复杂；也许它基于某个复杂公式对给定的参数进行了一些计算。

### 桩化远程服务调用

另外，想象一个调用远程 API 获取数据的函数：

```javascript
export const fetchUser = (id: string, process: () => void) => {
  return fetch(`http://localhost:4000/users/${id}`);
};
```

在测试代码中，特别是单元测试中，我们不想执行任何远程调用，因此使用 `mock` 来代替。在这个例子中，我们测试 `fetchUser` 函数会调用全局 `fetch`：

```javascript
describe("mock API call", () => {
  const user = {
    name: "Juntao",
  };
  it("mock fetch", () => {
    // given
    global.fetch = jest
      .fn()
      .mockImplementation(() => Promise.resolve({ user }));
    const process = jest.fn();
    // when
    fetchUser(111).then((x) => console.log(x));
    // then
    expect(global.fetch).toHaveBeenCalledWith(
      "http://localhost:4000/users/111"
    );
  });
});
```

我们期望 `fetch` 被 `http://localhost:4000/users/111` 调用；注意这里使用的 `id`。可以看到用户信息被打印在控制台上：

```
PASS  src/advanced/matcher.test.ts
● Console
console.log src/advanced/matcher.test.js:152
{ user: { name: 'Juntao' } }
```

这非常有用。`Jest` 还提供了其他 `mock` 机制，但我们不在此讨论。本书除了前面提到的内容外，不会使用任何高级特性。

如果你感兴趣，请查阅 `jest` 帮助文档或主页了解更多信息。

## 总结

本章涵盖了 `jest` 的基础知识，包括其核心特性，如测试块、匹配器和 `expect` 对象。以此为基础，下一章将深入探讨使用 `jest` 进行测试驱动开发（TDD）。TDD 是一种非常高效的技术，能帮助我们编写更高质量的代码，并在早期发现缺陷。通过 `jest`，我们将学习在编写代码之前先编写测试，并将其作为整个开发过程中的指导。准备好踏上激动人心的旅程，将你的开发技能提升到新高度吧！

脚注 1   2