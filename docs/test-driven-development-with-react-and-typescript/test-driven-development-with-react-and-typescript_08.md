# 4. 测试驱动开发基础

在本章中，我们将通过一个分步指南学习如何将 `TDD` 应用到你的日常开发流程中。通过这个演示，你会了解如何将一个大型任务拆分成相对较小的子任务，并在一组通过测试的情况下完成每个子任务，同时学习一些重构技巧。在深入研究代码之前，我们先对如何编写一个恰当的测试有个基本了解。

## 编写测试

那么，你该如何开始编写一个测试呢？通常，需要三个步骤（即使把大象放进冰箱也得这样）。首先，做一些准备工作，比如设置数据库、初始化待测试的对象或加载一些固定数据。其次，调用待测试的方法或函数，通常将结果赋值给某个变量。最后，进行一些断言，看看结果是否如预期。


### 使用 Given-When-Then 来组织测试

`Given-When-Then` (GWT) 是软件开发中编写测试的一种常见且有效的结构。GWT 结构提供了一种清晰简洁的方式来组织和记录测试，并有助于确保测试的全面性，覆盖所有可能的场景和边界情况。

它包含测试的三个基本组成部分：

1.  **Given（给定）**：测试的初始上下文或设置。这包括在执行测试前需要创建或初始化的任何数据或对象。

2.  **When（当）**：正在测试的动作或行为。这是测试中在给定上下文上执行特定操作或运算的部分。

3.  **Then（那么）**：测试的预期结果。这是定义系统预期行为或状态的地方，并将实际结果与预期结果进行比较。

通过将测试分解为这三个组成部分，GWT 结构有助于确保测试清晰、组织良好且易于理解。它还有助于确保测试的全面性，覆盖所有可能的场景和边界情况。

测试也可以用 3A 格式来描述；3A（`Arrange-Act-Assert`）结构包含测试的三个基本组成部分：

1.  **Arrange（安排）**：测试的初始上下文或设置
2.  **Act（执行）**：正在测试的动作或行为
3.  **Assert（断言）**：测试的预期结果

它们本质上是同一回事。这里我们以 GWT 为例。

举例来说，假设我们有以下代码片段：

```
// given（给定）
const user = User.create({
  name: "Juntao",
  address: "ThoughtWorks Software Technologies (Melbourne)",
});
// when（当）
const name = user.getName();
const address = user.getAddress();
// then（那么）
expect(name).toEqual("Juntao");
expect(address).toEqual("ThoughtWorks Software Technologies (Melbourne)");
```

通常，你会将包含多个断言的测试用例拆分成几个独立的测试用例，让每个用例只有一个断言，如下所示：

```
it("creates user name", () => {
  // given（给定）
  const user = User.create({
    name: "Juntao",
    address: "ThoughtWorks Software Technologies (Melbourne)",
  });
  // when（当）
  const name = user.getName();
  // then（那么）
  expect(name).toEqual("Juntao");
});
it("creates user address", () => {
  // given（给定）
  const user = User.create({
    name: "Juntao",
    address: "ThoughtWorks Software Technologies (Melbourne)",
  });
  // when（当）
  const address = user.getAddress();
  // then（那么）
  expect(address).toEqual("ThoughtWorks Software Technologies (Melbourne)");
});
```

请注意，在开发者之间对于每个测试用例应该只有一个断言还是可以有多个断言存在一些争论。

“每个测试用例一个断言”方法的支持者认为，这有助于使测试更具针对性和具体性，从而更容易确定测试失败的原因。当一个测试用例有多个断言时，可能更难确定是哪个断言导致了测试失败，从而可能减慢调试过程。

另一方面，“每个测试用例多个断言”方法的支持者认为，这可以带来更高效、更有效的测试，因为它允许用一个测试用例测试代码的多个方面。这也有助于减少测试用例中的重复，并使测试更易于维护。

最终，每个测试用例是使用一个断言还是多个断言，将取决于项目的具体需求和约束，以及个人偏好和团队标准。无论使用哪种方法，重要的是确保测试设计良好、全面，并能有效捕捉错误和缺陷。

## 三角测量法

在测试驱动开发（TDD）中，`triangulation`（三角测量）是一种用于指导创建测试的技术。

这种方法包括为特定行为编写一个测试，运行该测试，然后再编写另一个测试来强制代码以不同的方式运行。通过迭代地编写探索不同路径或场景的测试，开发者可以更深入地理解代码的需求和约束，并创建更健壮、更全面的测试。

想象一下，我们正在用 `TDD` 实现一个计算器。一个 `addition`（加法）的测试可能是一个不错的起点。

### 示例：`addition` 函数

#### `addition` 的第一个测试

`addition` 的规格说明可能是

```
describe('addition', () => {
  it('returns 5 when adding 2 and 3', () => {
    const a: number = 2;
    const b: number = 3;
    const result: number = add(a, b);
    expect(result).toEqual(5);
  });
});
```

#### 一个快速但粗糙的实现

使测试通过的最简单实现可以是

```
const add = () => 5
```

乍一看，这样编写函数可能显得很奇怪。但它有几个好处。例如，这是开发者验证一切是否正确连接的好方法。它驱动了 `add` 函数的创建和函数的数据类型。

一种检查你的测试是否真正与代码关联的典型技巧是制造一个明显的失败。例如，运行前面的测试看到它通过，然后将前面的值 `5` 修改为 `3`，看看测试是否仍然通过。当测试和实现没有正确关联时，你可能会得到误导性的 *绿色* 测试结果。

#### 第二个测试用例：让我们的实现不那么具体

现在让我们为 `add` 函数创建另一个测试：

```
it('returns 6 when adding 2 and 4', () => {
  const a: number = 2;
  const b: number = 4;
  const result: number = add(a, b);
  expect(result).toEqual(6);
});
```

为了使测试通过，最简单的解决方案变成了

```
const add = (a: number, b: number): number => 2 + b;
```

其思想是在每一步中编写一个失败但具体的测试，以驱动实现代码变得更加通用。因此，现在的实现比第一步更加通用。然而，仍有改进的空间。

#### 最终且简单的实现

第三个测试可能是这样的

```
it("returns 7 when adding 3 and 4", () => {
  const a: number = 3;
  const b: number = 4;
  const result: number = add(a, b);
  expect(result).toEqual(7);
});
```

这次，测试数据中没有可以遵循的模式，因此我们必须编写更复杂的代码才能使其通过。实现变成了

```
const add = (a: number, b: number): number => a + b;
```

现在实现更加通用，将覆盖大多数 `addition`（加法）场景。将来，我们的计算器可能需要支持虚数的 `addition`（加法）；我们可以通过添加更多测试，以同样的方式驱动出解决方案来实现。

现在你明白为什么这种方法被称为 `Triangulation`（三角测量）了：你编写一个失败的测试，然后编写*刚好足够*的代码使其通过，接着再编写另一个测试从另一个角度驱动变化。而这又会引导你使实现更加通用。你继续以这种方式逐步工作，直到代码足够通用，能够支持业务需求范围内的绝大多数情况。

虽然这可能看起来是一种简单且耗时的方法，但这种小步快跑的方法为软件开发提供了坚实基础，你可以并且应该依赖它。无论你是在处理简单任务还是复杂项目，相同的基本过程都适用。这是因为 TDD 强调将较大的任务分解成更小、更易于管理的部分，从而使整个过程更易于管理，令人生畏感降低。通过采用这种方法，你可以简化任务，并确保你的代码经过良好测试且健壮。

好的，让我们更进一步，看看如何将 `TDD` 应用于一个更复杂的例子。



## 如何用 TDD 进行任务分解

在测试驱动开发中，任务分解是指将一个大问题拆解成更小、更易管理的任务。通过将问题分解为更小的部分，可以更容易地识别和解决具体问题，整体开发过程也变得更可控、更少压力。

任务分解需要定义为了实现预期结果而必须完成的特定任务或子任务。每个任务都应定义清晰、目标明确，并且能在特定时间内完成。通过专注于逐个完成任务，开发者可以逐步构建代码库的功能，并确保每个组件都经过充分测试且能按预期运行。

任务分解过程还能帮助在开发早期识别潜在问题或障碍，让开发者及时调整方法和优化策略。总的来说，任务分解是 TDD 的重要环节，有助于确保开发过程组织有序、高效且富有成效。

在我目前参与的项目中，团队采用非常简洁的方式来追踪每个用户故事（可独立完成的小块工作）的工作量。通常，一张卡片在其生命周期中会经历以下状态之一：`analysis`（分析中）、`doing`（进行中）、`testing`（测试中）或`done`（已完成）。如果某个用户故事因依赖未完成或未就绪的内容而无法推进，我们将其标记为`blocked`（受阻）。这套系统让我们能轻松追踪每个用户故事的进度，并发现开发过程中的潜在问题或障碍。

我们衡量故事工作量的方法非常简单。基本上，我们记录编码耗时天数或受阻天数。项目经理据此了解项目进展情况和整体健康状况，并决定是否需要采取进一步改进措施。

我们在卡片标题中用**小写`d`**表示已开发半天，**大写`D`**表示开发一整天；同理，**小写`q`**表示 QA 测试半天，**大写`Q`**表示 QA 测试一整天。这意味着任何时刻你都会在卡片标题上看到类似这样的内容：`[ddDQbq] Allow user to login to their profile page` —— 其中的`b`代表受阻状态。

### 用于追踪进度的表达式解析器

让我们构建一个解析器，它能读取`ddDQbq`这样的追踪标记，并将其转化为人类可读的格式，例如：

```json
{
"Dev days": 2.0,
"QA days": 1,
"Blocked": 0.5
}
```

看起来很简单，对吧？迫不及待要动手写代码了？别急，我们先从测试开始，感受一下如何在此场景中应用`TDD`。

#### 将解析器拆分为子任务

第一个问题可能是：**如何将这样的任务拆解成易于实现和验证的小任务？** 虽然有多种方法，但一个合理的拆分方案可以是：

1.  编写测试，确保能将`d`转换为半个开发日。
2.  编写测试，确保能将`D`转换为一个开发日。
3.  编写测试，处理多个标记，如`dD`。
4.  编写测试，处理`q`。
5.  编写测试，处理`qQ`。
6.  编写测试，处理`ddQ`。

正如我们在第 1 章中讨论的，这种拆分对于应用 TDD 至关重要。小任务应该具有吸引力，并通过不同方式激励你：

1.  它很有趣（事实证明，当我们取得微小成就时，大脑会释放多巴胺，这种物质与愉悦感、学习能力和动力相关）。
2.  它能确保快速反馈。
3.  它能让你随时轻松了解任务的进度。

## 逐步应用 TDD

### 第一个测试 —— 解析并计算标记 `d`

好了，理论就到这里，让我们开始动手。根据任务分解步骤的输出结果，第一个测试应该是：

```javascript
it("translates d to half a dev day", () => {
expect(translate("d")).toEqual({ Dev: 0.5 });
});
```

而实现方法也很直接，可以简单写成：

```javascript
const translate = () => ({ Dev: 0.5 });
```

它忽略了输入，直接返回一个虚拟的`{'Dev': 0.5}`，但不可否认，它满足了当前子任务的要求。虽简单粗暴，但确实有效。

### 第二个测试 —— 针对标记 `D`

让我们从任务列表中划掉第一个待办项，继续前进：

```javascript
it("translates D to one dev day", () => {
expect(translate("D")).toEqual({ Dev: 1.0 });
});
```

你能想到的最直接的解决方案是什么？也许是这样的：

```javascript
const translate = (c: string) => (c === "d" ? { Dev: 0.5 } : { Dev: 1.0 });
```

我知道这样写代码看起来很傻。但如你所见，我们的实现是由相关测试驱动的。只要测试通过——这意味着需求得到满足——我们就可以认为代码是合格的。毕竟，我们写代码的唯一原因就是满足某些业务需求，对吧？

由于测试现在已通过，如果你发现可以改进的地方（比如`魔法数字`或方法体过长），可以做一些重构。目前，我认为可以继续往下进行。

### 标记 `d` 和 `D` 的组合

第三个测试可以是：

```javascript
it("translates dD to one and a half dev days", () => {
expect(translate("dD")).toEqual({ Dev: 1.5 });
});
```

嗯，事情变得复杂了；我们必须逐个解析字符串中的字符并求和结果。下面的代码片段应该能解决问题：

```javascript
const translate = (input: string) => {
let sum: number = 0;
input.split("").forEach((c: string) => (sum += c === "d" ? 0.5 : 1.0));
return { Dev: sum };
};
```

现在，我们的程序可以毫无问题地处理所有`d`或`D`的组合序列，比如`ddd`或`DDdDd`。接下来是任务四：

```javascript
it("translates q to half a qa day", () => {
expect(translate("q")).toEqual({ QA: 0.5 });
});
```

看起来我们需要为每个状态（如`Dev`中的总和、`QA`中的总和）分别设置一个求和函数。如果能稍作重构，使这种修改更容易实现，会更方便。于是，TDD 最精彩的部分出现了——由于有测试覆盖，你完全不必担心意外破坏任何现有功能。

### 重构 —— 提取函数

让我们将解析部分提取成一个独立的函数，并在`translate`中使用它。

重构后的`translate`函数可以这样：

```javascript
const parse = (c: string) => {
switch(c) {
case 'd': return {status: 'Dev', effort: 0.5};
case 'D': return {status: 'Dev', effort: 1};
}
};
const translate = (input: string) => {
const state: {[key: string]: number} = {
'Dev': 0,
'QA': 0
};
input.split('').forEach((c: string) => {
const {status, effort} = parse(c);
state[status] = state[status] + effort;
});
return state;
};
```

现在，让新测试通过应该毫不费力。我们只需在`parse`中添加一个`case`：

```javascript
const parse = (c: string) => {
switch (c) {
case "d":
return { status: "Dev", effort: 0.5 };
case "D":
return { status: "Dev", effort: 1 };
case "q":
return { status: "QA", effort: 0.5 };
}
};
```



### 持续重构 —— 将函数提取到文件中

对于包含不同字符的任务，代码本身无需任何修改。然而，作为负责任的程序员，我们可以持续清理代码，使其达到*理想*状态。例如，我们可以将解析逻辑提取为查找字典：

```javascript
const dict = {
  d: {
    status: "Dev",
    effort: 0.5,
  },
  D: {
    status: "Dev",
    effort: 1.0,
  },
  q: {
    status: "QA",
    effort: 0.5,
  },
  Q: {
    status: "QA",
    effort: 1.0,
  },
};
```

这样就能将 `parse` 函数简化为如下形式：

```javascript
const parse = (c: string) => dict[c];
```

你甚至可以进一步将 `dict` 作为数据提取到名为 `constants` 的单独文件中，并导入到 `translator.js` 中以提高清晰度。对于 `translate` 函数中的 `forEach`，我们可以使用 `Array.reduce` 使其更加简洁：

```javascript
const translate = (input: string) => {
  const items = input.split("");
  return items.reduce((accumulator, current) => {
    const { status, effort } = parse(current);
    accumulator[status] = (accumulator[status] || 0) + effort;
    return accumulator;
  }, {});
};
```

从图 4-1 的测试用例可以看出，我们的翻译器代码目前已通过所有测试，既简洁又清晰。

![输出窗口截图显示了六个单元测试文件的初始设置。此处翻译器成功通过了所有六个测试文件，并清理了代码使其趋于完美。URL 为 SRC/translator.test.js。](img/510354_2_En_4_Fig1_HTML.jpg)

**图 4-1** 翻译器的所有测试用例均通过

值得注意的是，重构过程可以持续进行，你应该继续重构，直到对代码感到满意为止。但要注意，不要因为对潜在变化做过多的假设，或将代码抽象到超出实际帮助的程度，而导致过度设计。

## 本章小结

在本章中，我们学习了编写有效测试的三个基本步骤，并发现了如何使用 **三角测量法** 来探索测试中的各种路径。我们还熟悉了 **任务分解** ，以此作为结构化测试编写过程的方法。然后，我们将这些概念应用于一个小型程序，并逐步遵循 **测试驱动开发 (TDD)** 方法论。因此，我们对 TDD 如何能够——即使在复杂项目中——促成更具健壮性和可维护性的代码，有了实践性的理解。

