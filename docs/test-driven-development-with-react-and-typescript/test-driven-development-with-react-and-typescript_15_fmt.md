# 11. 行为驱动开发

行为驱动开发（BDD）方法由 Dan North 提出。其目标是改善业务团队与技术团队之间的沟通，以帮助创建具有业务价值的软件。业务团队与技术团队之间的沟通不畅通常是软件项目交付中最大的瓶颈，开发人员经常误解业务目标，而业务团队也难以理解技术团队的能力范围。

> BDD 是一个旨在通过改善工程师与业务专业人员之间的沟通来辅助软件开发项目管理与交付的流程。通过这种方式，BDD 确保所有开发项目始终专注于交付业务实际所需的内容，同时满足用户的所有需求。
>
> ——摘自 Konstantin Kudryashov、Alistair Stead 和 Dan North 的博文《BDD 初学者指南》

这一概念源于成熟的敏捷实践，实现 BDD 有多种不同的实践方式，但其核心在于使用人类可读的语言编写自动化测试，使得业务团队和开发团队都能轻松理解每个测试的目标。这鼓励跨角色协作，以形成对所要解决问题的共同理解，并最终生成能够根据实际系统行为自动进行测试的系统文档。

在实践 BDD 时，你可能会接触到一些相关方法，包括[通过示例进行规格说明](https://en.wikipedia.org/wiki/Specification_by_example)和[活文档](https://cucumber.io/blog/podcast/living-documentation/)。这些方法提供了具体的技术，可以改善团队中不同角色之间的协作。它们能够帮助开发人员理解业务目标，并促使他们在业务限制下做出更优决策。`Live Document` 确保当因业务需求更新而实施变更时，软件行为符合预期。其目的在于防止出现所有测试都通过，但系统行为却不正确的情况。

在团队中实施 BDD 时，有许多工具可供选择，我们将在此展示其中一种：Cucumber。Cucumber 是一个强大的工具，它利用领域特定语言（DSL）让开发人员创建人类可读的文档，并通过一些巧妙的机制（我们稍后会讨论）作为副产品生成可执行代码。

Cucumber 可用作业务分析师与将业务规则翻译成代码的开发人员之间的沟通工具。由于沟通不畅常导致缺陷，为这一过程配备专用工具将大有裨益。虽然 Cucumber 生成的活文档可能并非始终可执行，或定期运行的成本过高，但它在 QA 流程中作为进行手动测试的出色指南仍极具价值。

## 上手使用 Cucumber

鉴于我们已经熟悉 Cypress，将这部分知识与 Cucumber 结合使用将会非常有利。好消息是，存在一个优秀的 Cypress Cucumber 插件，使我们能够将这两个工具配合使用。

### 安装并配置 `cucumber` 插件

只需几个步骤即可配置好并让它们协同工作：

```
npm install @badeball/cypress-cucumber-preprocessor \
@bahmutov/cypress-esbuild-preprocessor esbuild --save-dev
```

在 Cypress 配置文件 `cypress.config.ts` 中，我们需要告诉 Cypress 将 `feature` 文件作为输入，并调用预处理器来解析和执行它们：

```typescript
import { defineConfig } from "cypress";
import createBundler from "@bahmutov/cypress-esbuild-preprocessor";
import { addCucumberPreprocessorPlugin } from "@badeball/cypress-cucumber-preprocessor";
import createEsbuildPlugin from "@badeball/cypress-cucumber-preprocessor/esbuild";

export default defineConfig({
  e2e: {
    specPattern: "cypress/e2e/**/*.feature",
    async setupNodeEvents(
      on: Cypress.PluginEvents,
      config: Cypress.PluginConfigOptions
    ): Promise<void> {
      await addCucumberPreprocessorPlugin(on, config);
      on(
        "file:preprocessor",
        createBundler({
          plugins: [createEsbuildPlugin(config)],
        })
      );
      return config;
    },
  },
});
```

上述代码为 Cypress 导出了一个默认配置，专门用于与 Cucumber 配合运行端到端（e2e）测试。该配置包含以下内容：

*   `specPattern` 属性定义了查找 feature 文件的模式。它使用 glob 模式匹配 `cypress/e2e/` 目录及其子目录中的所有 `.feature` 文件。
*   `setupNodeEvents` 函数是一个异步函数，用于为 Cypress 设置额外的 Node 事件。它接受两个参数：`on` 和 `config`。
*   在 `setupNodeEvents` 函数内部，调用了 `addCucumberPreprocessorPlugin` 函数，为 Cypress 添加了一个 Cucumber 预处理器插件。该插件确保 feature 文件得到正确的预处理和解析。
*   使用 `createBundler` 函数和一个包含插件列表的对象配置了 `file:preprocessor` 事件。其中 `createEsbuildPlugin` 是其中一个插件，可能负责使用 Esbuild 插件来转译或打包测试文件。
*   随后返回修改后的配置。

我们需要修改的最后一件事是 TypeScript 配置文件 `tsconfig.json`（请查看托管在 [`https://github.com/Apress/Test-Driven-Development-with-React-second-edition-by-Juntao-Qiu`](https://github.com/Apress/Test-Driven-Development-with-React-second-edition-by-Juntao-Qiu) 的代码库），我们需要确保 `target` 为 `ES2017`，并且 `nodeResolution` 为 `node16`。`"target": "ES2017"` 表示生成的 JavaScript 代码将与 ECMAScript 2017 兼容。在 `"moduleResolution": "node16"` 中，值 `node16` 指示编译器使用 Node.js 风格的模块解析算法，专门针对 Node.js 16 版本及其模块解析行为。

## 使用 `cucumber` 创建活文档

### 文件结构

默认情况下，`cypress-cucumber-preprocessor` 会在 `cypress/e2e` 文件夹下查找 `feature` 文件：

```
cypress
├── e2e
│   ├── bookish.feature
│   ├── bookish.spec.cy.ts
│   ├── bookish.ts
│   └── helpers.ts
```

因此，在运行时，`cypress-cucumber-preprocessor` 会加载 `*.feature` 文件并尝试执行它们。

### 第一个功能规格

由于你可以用纯英语描述测试，因此将我们在第 3 章中描述的验收标准转换为 `cucumber` 所需的格式应该很简单：

```gherkin
Feature: 书籍列表
  作为读者
  我想看到正在流行的书籍
  以便我知道接下来该读什么

  Scenario: 标题
    Given 我是一名图书爱好者用户
    When 我打开列表页面
    Then 我能看到标题 "Bookish" 被列出
```

请注意所提供的文本中使用的缩进和特定关键字，例如 `Scenario`、`Given`、`When` 和 `Then`。文本中某些部分，例如以 `As a , I want to , So that ,` 开头的部分，是供人类阅读的，不会被 `Cucumber` 框架解释。这部分可以看作是其他编程语言中的注释，`Cucumber` 不会识别它们。`Cucumber` 的实际执行从 `Scenario` 部分开始。

### 定义步骤

`Scenario` 段落中的语句被称为 `step` 定义，需要在后台被翻译成可执行代码。Cucumber 使用正则表达式来匹配这些语句并提取参数，然后将这些参数传入对应的 `step` 函数中执行。

首先，让我们把当前端到端测试中使用的一些辅助函数移入 `helpers.ts` 文件中：

```
## 通过步骤定义解释语句

我们可以使用 `cypress-cucumber-preprocessor` 中的 `Given`、`When` 和 `Then` 函数来定义正则表达式，并在这些函数中执行一些有趣的操作。

例如：

```javascript
import { When, Then, Given } from "@badeball/cypress-cucumber-preprocessor";
import {
  checkAppTitle,
  gotoApp,
} from "./helpers";

Given(/^我是一个爱书的用户$/, function () {
  //...
});

When(/^我打开"([^"]*)"页面$/, function (page: string) {
  gotoApp();
});

Then(/^我可以看到标题"([^"]*)"已被显示$/, function (title: string) {
  checkAppTitle(title);
});
```

传递给 `Given`、`When` 和 `Then` 函数的`参数`非常相似：第一个是正则表达式，用于匹配`.feature`文件中的句子；第二个也是类似的正则表达式，它返回一个回调函数，一旦匹配成功该回调就会被调用。如果正则表达式中包含某些模式，则会提取对应的值并传递给回调函数（请参见 `Then` 示例）。这是一种简单但强大的机制，使我们能够执行一些有趣的操作——包括启动浏览器并检查特定元素是否显示在页面上（图 11-1）。

![输出屏幕截图，标题为 bookish-react-second juntaoqiu at unknown-Z S H-100 cross 32。句子由 cypress-cucumber preprocessor 解释，包括特性解释、参数提取、传递给方法及结果。](img/510354_2_En_11_Fig1_HTML.jpg)

**图 11-1** 在终端中结合 Cypress 运行 Cucumber

因此，我们的 `Feature` 被正确地解释了，参数也被提取出来并相应地传递给了方法。请注意，我们可以复用在前几章中提取的函数，比如 `gotoApp` 和 `checkAppTitle`。

## 书籍列表

所有部分都已连接起来后，我们现在可以开始使用现有的 `helper` 函数来定义步骤定义。

### 定义书籍列表 `scenario`

```gherkin
Scenario: 书籍列表
Given 我是一个爱书的用户
When 我打开"列表"页面
And 存在一个书籍列表
| name                                          |
| 重构                                          |
| 领域驱动设计                                   |
| 构建微服务                                      |
| 使用 React 进行验收测试驱动开发                  |
```

如果你曾使用 `markdown` 编写文档，你应该能认出来我们刚才定义的 `表格`。没错，在 `feature` 文件中，你可以通过使用 `表格` 来定义更复杂的数据结构：由竖线 `|` 包围的结构。这是一种在测试中组织可重复数据的更好方式，既便于人类阅读，也便于代码解析。

### 使用数据表格接口

每一行都会被当作表格中的一行，而且你实际上可以为每一行定义多个列：

```gherkin
And 存在
| name                   | price |
| 重构                   | $100  |
| 领域驱动设计             | $120  |
| 构建微服务              | $80   |
```

Cucumber 提供了一个强大的 `DTI`（数据表格接口），帮助开发者解析和使用数据表格。例如，如果我们希望在 `step` 中获取在 `feature` 文件中定义的 `BookList`，只需像下面这样使用函数 `table.rows()`：

```javascript
And(/^存在一个书籍列表$/, function (table: DataTable) {
  console.log(table.rows())
});
```

你将在控制台中看到如下形状的数据：

```javascript
[ [ '重构' ],
[ '领域驱动设计' ],
[ '构建微服务' ],
[ '使用 React 进行验收测试驱动开发' ]
]
```

或者，如果你更喜欢 JSON 格式，可以改用 `table.hashes()`：

```javascript
[ { name: '重构' },
{ name: '领域驱动设计' },
{ name: '构建微服务' },
{ name: '使用 React 进行验收测试驱动开发' } ]
```

因此，在步骤定义中，我们可以使用 `DTI` 来进行断言：

```javascript
And(/^存在一个书籍列表$/, function (table: DataTable) {
  const actual = table.rows().map((row) => row[0]);
  checkBookListWith(actual);
});
```

## 搜索

接下来我们可以测试的另一个场景是`搜索`功能。我们可以用简单的英语描述业务需求：

```gherkin
Scenario: 按关键词搜索
Given 我是一个爱书的用户
When 我打开列表页面
And 我输入"设计"进行搜索
Then 我应该看到"领域驱动设计"被匹配到
```

### 步骤定义

只要我们所有辅助函数都就位，实现这些步骤就非常简单：

```javascript
import { checkBookListWith, performSearch } from './helpers';
import {
  When,
  Then
} from "@badeball/cypress-cucumber-preprocessor";

When(/^我输入"([^"]*)"进行搜索$/, function (keyword: string) {
  performSearch(keyword);
});

Then(/^我应该看到"([^"]*)"被匹配到$/, function (title: string) {
  checkBookListWith([title]);
});
```

简洁明了！这些 `step` 函数几乎不言自明。请注意我们如何在步骤定义中复用了现有的 `helper` 函数。

## 评论页面

同样地，我们可以用以下英文句子重写 `评论` 功能测试：

```gherkin
Scenario: 写一条评论
Given 我是一个爱书的用户
When 我打开第一本书的详情页
And 我为那本书添加一条评论
| name       | content          |
| Juntao Qiu | 出色的作品！      |
Then 我可以看到它显示在描述部分下方，并包含文本"出色的作品！"
```

再次强调，我们可以复用很多之前定义的步骤，注意这里我们使用了 `数据表格接口` 来提取传入的多个参数：

```javascript
import {
  When,
  Then,
  Given,
  DataTable,
} from "@badeball/cypress-cucumber-preprocessor";
import {
  checkReview,
  composeReview,
  gotoApp,
  gotoNthBookInTheList
} from "./helpers";

When(/^我打开第一本书的详情页$/, function () {
  cy.request("DELETE", "http://localhost:8080/books/1/reviews");
  gotoApp();
  gotoNthBookInTheList(0);
});

When(/^我为那本书添加一条评论$/, function (table: DataTable) {
  const reviews = table.hashes();
  const review = reviews[0];
  composeReview(review.name, review.content);
});

Then(
  /^我可以看到它显示在描述部分下方，并包含文本"([^"]*)"$/,
  function (content: string) {
    cy.get('div[data-testid="reviews-container"] .review').should(
      "have.length",

    );
    checkReview(content);
  }
);
```

通过将行为抽象成辅助函数，我们可以显著提升 `step` 函数中文本的清晰度和相关性。此外，将相关代码整合起来还能增强代码的可读性和未来修改的可维护性。这种方法使得我们可以无缝地修改特定文件（如 UI 元素），而不会影响其他部分，因为我们可以轻松地导航到对应的文件中。

## 总结

在本章中，我们探讨了 `Cucumber` 测试和行为驱动开发（BDD）的概念与优势。`Cucumber` 是一种工具，允许创建以接近业务领域的语言编写的可执行规范。我们讨论了将 `Cucumber` 测试置于示例末尾如何提高可读性，使利益相关者和非技术团队成员能够轻松验证系统行为。

`Cucumber` 的关键优势之一在于其促进技术与非技术团队成员协作的能力。通过使测试与业务目标保持一致，并使用高度贴近业务领域的语言，`Cucumber` 促进了有效的沟通和对需求的共同理解。

我们了解了 `Cucumber` 测试的可重用性，这减少了测试代码的重复并简化了维护工作。`Cucumber` 测试的自动化实现了回归测试，并能更快地反馈系统行为，从而增强了整体测试流程。

最后，我们讨论了 `Cucumber` 如何与行为驱动开发（BDD）的原则保持一致。通过专注于协作、共同理解和需求的清晰性，`Cucumber` 鼓励团队共同努力为利益相关者创造价值。

总而言之，`Cucumber` 测试和 BDD 提供了宝贵的方法，以确保技术实现与业务需求保持一致。通过利用 `Cucumber` 的特性，团队可以在整个开发过程中增强协作、提高测试质量并实现有效沟通。

索引 A：验收测试，验收测试驱动开发（ATDD），`add` 函数，广告管理系统，`axios.put` 函数

B：`beforeAll` 和 `afterAll` 函数，行为驱动开发（BDD）`Cucumber` 书籍列表功能规范文件结构审查页面搜索步骤函数开发者沟通不畅

书籍详情视图：验收测试，详情页面功能默认值前端路由 `BookDetailContainer`，`BookDetailContainer.tsx`，`index.tsx`，`react-router`，`useBook` 钩子描述长度测试数据单元测试书籍详情页面文件结构重构用户界面优化

书籍列表：验收测试，添加列表提取组件，提取函数，验证书籍名称后端服务器异步请求设置/拆卸存根加载指示器网络连接 `react` 钩子重构首个单元测试 `BookListContainer`

书评：添加更多字段业务需求

`BookDetail`，`BookDetail` 组件空列表静态数据端到端测试 `cypress` 测试详情页面重构书评切片存根服务器书评编辑编辑集成保存书评

《构建微服务》

C：`createAsyncThunk` 函数，`create-react-app` 包，增删改查（CRUD），`createSlice` 函数，`Cucumber`，`Cypress`，`Cypress` 端到端 UI 测试框架

D：`describe` 函数，领域驱动设计，领域特定语言（DSL）

E，F：端到端（E2E）测试

G：Given-When-Then（GWT）

H：辅助函数

I：集成测试

J，K，L：JavaScript 测试框架 `Jest`，`calc.test.ts` 示例文件命名模式 `function add` 匹配器数组/对象相等性 `expect.extend`，`expect` 对象 `jsonpath`，`.not` 模拟/桩实现 `jest.fn` 远程服务调用设置环境设置/拆卸测试维护者友好 `jest.fn()`，`jest.spyOn`，`Jest` 测试框架

M，N，O：Material UI，MVVM 库

P，Q：项目设置应用需求，`create-react-app` 包，安装 `Cypress`，`async/await` 端到端测试设置快捷命令版本控制，Material UI，发布-订阅（Pub-Sub）模式

R：React 函数，React 钩子，`react-router`，React 测试库，红-绿-重构，Redux，重构箭头函数代码坏味大属性列表设计原则长文件混合计算、视图与模拟项目提取常量提取函数提取参数 `if-else` 实现精通模拟字段重命名参数重命名变量简化逻辑滑动语句，重构技术 `render` 方法，`ReviewList` 组件

S：`SearchBox`，搜索功能验收测试 `BookListContainer` 书籍标题组件钩子需求 `SearchBox` 测试代码 `TextField` `useBooks` `useEffect` 钩子发现过程 `useBooks` `setupNodeEvents` 函数，`Slice` 间距属性 `specPattern` 属性，状态管理构建 UI 解耦数据/视图公式 `view = f(state)` 实现环境搭建从远程切片存储库获取数据迁移应用书籍详情切片书籍列表容器 Redux `SearchBox` 组件测试独立 reducer 发布-订阅模式 Redux，步骤函数，存根服务器

T：测试驱动开发（TDD），ATDD，BDD 首个测试，Mark d Notes d and D 实用方法前提条件，红-绿-重构重构任务解析器，跟踪进度子任务系统技术测试类型编写测试，测试策略敏捷测试象限 E2E 测试集成测试单元测试测试金字塔 `totalPrice` 方法 `translate` 函数，三角测量法 `function addition` 编写测试，TypeScript 自定义类型类定义接口 React 组件类型别名定义特性原始类型静态类型检查

U，V，W，X：单元测试，`userEvent.clear` 函数

Y，Z：YAGNI