# 7. 实现书籍详情视图

在本章中，我们将专注于使用 React 实现书籍详情功能。我们的目标是为书籍列表中的每本书创建一个超链接，允许用户点击书籍名称并导航到其专属的详情页面。该详情页面将提供关于书籍的全面信息，例如标题、封面图片、描述、评论等。通过开发此功能，我们旨在通过实现无缝导航并为每本书提供特定内容来增强用户体验。让我们深入探讨书籍详情的实现，为用户创造动态且吸引人的浏览体验。

## 验收测试

为确保满足此需求，我们将首先在 `bookish.spec.ts` 文件中编写一个验收测试。这个验收测试将作为所需功能的描述，概述预期行为并验证实现是否符合指定要求。通过将验收测试纳入测试套件，我们可以从用户角度验证应用程序的功能，确保其符合预期结果。

让我们撰写这个验收测试，并巩固对当前需求的理解：

```
it('跳转到详情页面', () => {
  cy.visit('http://localhost:3000/');
  cy.get('div.book-item').contains('查看详情').eq(0).click();
  cy.url().should('include', "/books/1")
});
```

运行测试，它会失败。

### 链接到详情页面

这是因为我们还没有 `/books` 路由，也没有链接。为了让测试通过，在 `BookList` 组件中添加一个超链接：

```
{
  books.map(book => (
    <div key={book.id}>
      <h2>{book.name}</h2>
      <Link to={`/books/${book.id}`}>查看详情</Link>
    </div>
  ))
}
```

### 验证详情页面上的书籍标题

然后，为了确保导航后页面显示预期内容，我们需要在 `bookish.spec.js` 中添加一行：

```
it('跳转到详情页面', () => {
  cy.visit('http://localhost:3000/');
  cy.get('div.book-item').contains('查看详情').eq(0).click();
  cy.url().should('include', '/books/1');
  cy.get('h2.book-title').contains('重构');
});
```

这会检查页面是否具有 `.book-title` 部分，并且其内容为 `重构`。测试再次失败；让我们通过为应用程序添加客户端路由来修复它。

如你所见，这里存在页面导航：用户点击 `按钮` 时将能够跳转到`详情页面`。这意味着我们需要某种机制来维护路由。

### 前端路由

我们需要将 `react-router` 和 `react-router-dom` 添加为依赖项。`react-router` 和 `react-router-dom` 是管理 React 应用路由的核心库。

`react-router` 是提供路由功能的核心库，允许你定义路由并在应用的不同视图或组件之间导航。它提供了一种灵活且声明式的路由处理方式，使你能够创建动态且无缝的用户体验。

`react-router-dom` 是一个配套库，它基于 `react-router` 构建，专门为 Web 应用提供了特定的路由组件。它包含了像 `BrowserRouter` 和 `Link` 这样专为浏览器路由设计的组件。

`react-router` 和 `react-router-dom` 共同为 React 应用提供了一个强大且直观的路由解决方案。它们使你能够处理复杂的路由场景，包括嵌套路由、路由参数和查询参数。借助这些库，你可以创建包含多个视图且导航流畅的**单页应用（SPA）**。

无论是构建简单的个人作品集网站，还是复杂的 Web 应用，`react-router` 和 `react-router-dom` 都是管理导航、打造流畅用户体验不可或缺的工具。通过将这些库集成到你的 React 项目中，你可以轻松处理路由，确保应用能够以无缝且直观的方式响应用户操作：

```
npm install react-router react-router-dom --save
```

在 `index.tsx` 中，我们导入 `BrowserRouter` 并将其包裹在 `<App />` 外部。这意味着整个应用都可以共享全局的 `Router` 配置：

```
import { BrowserRouter as Router } from "react-router-dom";
import App from "./App";

const root = ReactDOM.createRoot(
  document.getElementById("root") as HTMLElement
);
root.render(
  <Router>
    <App />
  </Router>
);
```

然后，我们在 `App.tsx` 中定义两个路由：

```
import Typography from "@mui/material/Typography";
import BookListContainer from "./BookListContainer";
import BookDetailContainer from "./BookDetailContainer";
import { Routes, Route } from "react-router-dom";

function App() {
  return (
    <>
      <Typography variant="h2" component="h1" gutterBottom>
        Bookish
      </Typography>
      <Routes>
        <Route path="/" element={<BookListContainer />} />
        <Route path="/books/:id" element={<BookDetailContainer />} />
      </Routes>
    </>
  );
}
```

有了这些路由，当用户访问根路径 `/` 时，将渲染 `BookListContainer` 组件。当访问 `/books/123` 时，则会显示 `BookDetailContainer`。

#### `BookDetailContainer` 组件

最后，我们需要创建一个新文件 `BookDetailContainer.tsx`。它和最初的 `BookListContainer.tsx` 版本非常相似，区别在于需要通过 `react-router` 提供的 `useParams` 钩子来提取书籍的 `id`。一旦我们获得了书籍 id，就可以发送 HTTP 请求从服务器端获取书籍详情：

```
import React, { useEffect, useState } from "react";
import axios from "axios";
import { useParams } from "react-router";
import { Book } from "./types";

const BookDetailContainer = () => {
  const { id } = useParams();
  const [book, setBook] = useState<Book>();

  useEffect(() => {
    const fetchBook = async () => {
      const book = await axios.get(`http://localhost:8080/books/${id}`);
      setBook(book.data);
    };
    fetchBook();
  }, [id]);

  return (
    <div>
      {book && book.name}
    </div>
  );
};

export default BookDetailContainer;
```

太好了，功能测试现在通过了，如图 7-1 所示。

![img/510354_2_En_7_Fig1_HTML.jpg](img/510354_2_En_7_Fig1_HTML.jpg)

一个标题为“bookish-react-second”的窗口截图。浏览器标签页中包含 URL local host 3000。截图包含一个 bookish 应用，访问了 bookish，显示了一个书籍列表，并导航到了右侧屏幕的详情页面。页面显示“bookish”这个短语。

**图 7-1** 重定向到详情页面

#### 提取 `useBook` 钩子

然而，数据获取过程可以进一步优化。是时候重构 `useBook` 以适应新需求了。因为我们已经有更高级别的测试准备就绪，所以可以自信地进行一些改动：

```
export const useBook = () => {
  const { id } = useParams();
  const [book, setBook] = useState({ id: 0, name: "" });
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(false);
  useEffect(() => {
    const fetchBook = async () => {
      try {
        const book = await axios.get(`http://localhost:8080/books/${id}`);
        setBook(book.data);
      } catch (e) {
        setError(true);
      } finally {
        setLoading(false);
      }
    };
    fetchBook();
  }, [id]);
  return {
    book,
    loading,
    error,
  };
};
```

我们定义了一个名为 `useBook` 的新钩子来管理数据获取和状态管理。在调用的地方，我们可以简单地使用：

```javascript
const {book, loading, error} = useBook();
```

#### 使用新钩子简化 `BookDetailContainer`

对于 `BookDetailContainer`，它可以被简化为：

```javascript
import React from "react";
import { useBook } from "./useBook";
const BookDetailContainer = () => {
  const { book } = useBook();
  return (
    <div>
      {book && book.name}
    </div>
  );
};
export default BookDetailContainer;
```

现在代码看起来清晰多了。

## 单元测试

在端到端测试中，我们只确保详情页面有一个“标题”。如果我们向页面添加更多细节，例如“描述”和“书籍封面”，我们则在更低层级的测试（即单元测试）中进行检查。单元测试运行速度快，并且比端到端测试更注重检查具体细节，这使得开发人员在出现问题时更容易调试。

### 重构

#### 提取展示组件 `BookDetail`

尽管 `BookDetailContainer` 中只有一行代码用于渲染详情，但将其提取到一个独立的组件（我们称之为 `BookDetail`）仍然是一个好主意：

```javascript
const BookDetail = ({ book }: { book: Book }) => {
  return (
    <div>
      {book.name}
    </div>
  );
};
export default BookDetail;
```

`BookDetailContainer` 随后可以被简化为：

```javascript
const BookDetailContainer = () => {
  const { book } = useBook();
  return <BookDetail book={book} />;
};
```

现在让我们检查所有测试：Cypress 测试全部通过，但你的单元测试可能会变红，并出现以下错误信息：

```
console.error
Error: Uncaught [Error: useRoutes() may be used only in the context of a <Router> component.]
```

该错误信息表明，React Router 的 `useRoutes` 钩子在 `<Router>` 组件的上下文之外被使用了。

`useRoutes` 钩子是 React Router 库的一部分，用于在 React 应用中管理和创建导航。像 `useRoutes` 这样的钩子必须在作为 `<Router>` 组件子级的组件内部使用。这是因为它们需要依赖 `<Router>` 提供的上下文才能正常工作。

此外，如果你使用的是 `react-router` 6 或更高版本，你将会遇到以下错误：

```
● BookList › render books
Invariant failed: You should not use <Link> outside a <Router>
```

`<Link>` 组件用于在你的应用中创建链接，它必须在一个 `<Router>` 组件内部使用，因为它需要依赖路由器的上下文才能工作。

另外，此时你还会看到一些与 `jest` 中的 `axios` 相关的问题：

```
Jest encountered an unexpected token
SyntaxError: Cannot use import statement outside a module
1 | import {useEffect, useState} from "react";
2 | import {Book} from "./types";
> 3 | import axios from "axios";
```

让我们先快速修复 `axios` 的问题，然后再来看测试中的 `react-router` 问题。你需要修改 `package.json`，并为 `jest` 添加一个新的配置段：

```json
"jest": {
  "moduleNameMapper": {
    "axios": "axios/dist/node/axios.cjs"
  }
},
```

现在让我们来看看路由器的问题。

### 用于测试的 `MemoryRouter`

为了解决这个问题，我们需要对 `BookList.test.ts` 稍作修改，为其提供一个 `<MemoryRouter>`。在 React Router 中，`MemoryRouter` 是一个专门的路由组件，它允许你在应用的内存中管理路由，而不是依赖浏览器的 URL 历史记录。

`MemoryRouter` 提供了一种路由器实现，它将当前位置和历史记录存储在内存中，因此非常适用于你不需要更新浏览器 URL 或以传统方式在页面之间导航的场景。该组件在测试或你希望以编程方式管理路由而不影响浏览器 URL 的场景中尤其有用。它允许你在应用的内存中模拟导航并跟踪位置变化。

借助 `MemoryRouter`，你可以定义路由、基于这些路由渲染组件，并以编程方式操作当前位置和历史堆栈。这为你需要在应用内存上下文中管理路由的场景提供了更强的控制力和灵活性。无论是编写测试、创建自定义导航逻辑，还是处理非传统路由场景，React Router 中的 `MemoryRouter` 组件都为在应用内存中管理路由提供了宝贵的工具。

我们在 `render` 函数内部添加一个包装器。这会将你传入的任何组件包裹在一个 `MemoryRouter` 中。然后，在所有需要渲染 `Link` 的测试中，我们可以调用 `renderWithRouter` 来替代 `render`。

在 React Testing Library 中，使用自定义渲染函数是一种常见做法，具有多种优点。通过利用自定义渲染函数，你可以增强代码组织性、减少重复并促进测试方法的一致性。

要正确使用自定义渲染函数，请遵循以下步骤：

1.  创建一个辅助函数，例如 `renderWithRouter`，该函数包装来自 React Testing Library 的 `render` 函数。

2.  在辅助函数中，应用你希望在测试中一致使用的任何默认配置或设置逻辑。

3.  返回调用原始 `render` 函数的结果，传入提供的组件和任意额外选项。

4.  导出自定义渲染函数，以便在你的测试文件中使用。

让我们定义自定义渲染函数 `renderWithRouter`：

```javascript
import { MemoryRouter as Router } from "react-router-dom";
const renderWithRouter = (component: JSX.Element) => {
  return {
    ...render({component}),
  };
};
```

在你的测试文件中，你可以导入并使用 `renderWithRouter` 函数，而不是使用 React Testing Library 默认的 `render` 函数。这让你能够从自定义渲染函数提供的额外设置或配置中获益。

```javascript
it("渲染图书列表", async () => {
  const props = {
    books: [
      { name: "重构", id: 1 },
      { name: "领域驱动设计", id: 2 },
    ],
  };
  renderWithRouter();
  const headings = await screen.findAllByRole("heading");
  headings.forEach((heading, index) => {
    expect(heading).toHaveTextContent(props.books[index].name);
  });
});
```

### 图书详情页面

#### 图书标题

现在我们可以快速地在文件 `BookDetail.test.ts` 中添加单元测试，以驱动实现：

```typescript
describe("BookDetail", () => {
  it("渲染标题", () => {
    const props = {
      book: {
        id: 1,
        name: "重构",
      },
    };
    render();
    const title = screen.getByRole("heading");
    expect(title.innerHTML).toEqual(props.book.name);
  });
});
```

这个测试会通过，因为我们已经在渲染 `name` 字段了。

#### 图书描述

让我们再添加一些字段。这次我们从单元测试开始，并用它来驱动出实现：

```typescript
it("渲染描述", () => {
  const props = {
    book: {
      id: 1,
      name: "重构",
      description:
        "Martin Fowler 的《重构》定义了核心思想和技术，" +
        "这些思想和技术已被成千上万的开发者用于改进他们的软件。",
    },
  };
  render();
  const description = screen.getByText(props.book.description);
  expect(description).toBeInTheDocument();
});
```

但由于我们修改了 `Book` 类型的接口，我们需要先更新类型定义：

```typescript
export type Book = {
  id: number;
  name: string;
  description?: string;
}
```

一个直接的实现可能如下所示：

```typescript
const BookDetail = ({ book }: { book: Book }) => {
  return (
    <div>
      <h1>{book.name}</h1>
      <p>{book.description}</p>
    </div>
  );
};
```

现在所有测试都已成功通过，代码库呈现出一片令人愉悦的绿色。然而，是时候退一步思考如何改进项目的整体结构了。我注意到一个现象，随着创建的文件越来越多，项目的结构规模正在急剧膨胀。它似乎超出了理想的范围，有必要进行更仔细的审查和潜在的重构，以提升组织性和可维护性。让我们探索解决这个问题的方法，以确保代码库更加精简和易于管理。

### 文件结构

我们当前的文件结构缺乏层级，所有文件都位于一个单一的文件夹中。这种扁平结构被认为是一种代码坏味道，并且可能导致查找特定文件变得困难。为了解决这个问题，让我们开始进行一项重构工作，以促进更好的组织和导航便利性。

目前，我们的文件结构如下：

```
src
├── App.tsx
├── BookDetail.tsx
├── BookDetail.test.tsx
├── BookDetailContainer.tsx
├── BookList.tsx
├── BookList.test.tsx
├── BookListContainer.tsx
├── hooks.ts
├── types.ts
└── index.tsx
```

有多种方法可以将应用拆分为模块并组织它们。在尝试了不同项目中所有可能的组合后，我发现按照 `功能` 来拆分应用对我来说最有意义。

#### 模块化

因此，现在我们定义两个独立的文件夹：分别用于功能一和功能二的 `BookDetail` 和 `BookList`。

```
src
├── App.ts
├── BookDetail
│   ├── BookDetail.tsx
│   ├── BookDetail.test.tsx
│   └── BookDetailContainer.tsx
├── BookList
│   ├── BookList.tsx
│   ├── BookList.test.tsx
│   └── BookListContainer.tsx
├── hooks.ts
├── types.ts
└── index.tsx
```

这种有组织的文件夹结构显著提升了定位需要修改的特定组件的能力。它增强了可读性，使开发者更容易浏览项目，从而营造更高效、更顺畅的开发体验。

### 测试数据

你可能会发现清理所有用于功能测试的数据有些棘手。而且当你想手动检查应用在浏览器中的显示效果时，却根本没有数据。

让我们引入另一个用于 `json-server` 的数据库文件来解决这个问题：

```json
{
  "books": [
    {
      "name": "重构",
      "id": 1,
      "description": "Martin Fowler 的《重构》定义了核心思想和技术……"
    },
    {
      "name": "领域驱动设计",
      "id": 2,
      "description": "解释了如何将有效的领域建模融入软件开发过程。"
    },
    {
      "name": "构建微服务",
      "id": 3,
      "description": "作者 Sam Newman 为你提供了扎实的概念基础，同时……"
    },
    {
      "name": "使用 React 进行验收测试驱动开发",
      "id": 4,
      "description": "本书描述了如何应用验收测试驱动开发……"
    }
  ]
}
```

并将内容保存为 `stub-server` 文件夹中的 `books.json`。现在更新 `package.json` 中的 `stub-server` 脚本：

```json
json-server --watch books.json --port 8080
```

然后运行服务器：`npm run stub-server`（图 7-2）。

![](img/510354_2_En_7_Fig2_HTML.jpg)

一个标题为“react-T D D-mock-server J son-server watch books. J son port 8080”的输出窗口截图。它在命令行中提供了资源 URL 和主页 URL。

图 7-2

启动桩服务器

别忘了在此处也运行端到端测试。由于我们正在更改图书列表中预期的数据，因此也需要更改测试所期望的数据。因为服务器承担了模拟所有数据的工作，你会注意到此时我们不再需要 `beforeEach` 和 `afterEach`。

### 用户界面优化

在成功完成两个激动人心且要求较高的功能后，是时候将注意力转向用户界面了（如图 7-3 所示，它看起来确实不太出彩），目前它缺乏视觉吸引力。为了解决这个问题，我们将开启一段提升应用样式和美感的旅程。

![](img/510354_2_En_7_Fig3_HTML.jpg)

一个标题为“react app”的窗口截图。浏览器标签页包含 URL localhost:3000。它中间页面包含了短语“bookish”、重构、领域驱动设计、构建微服务和使用 React 进行验收测试驱动开发。

图 7-3

UI 不够吸引人

在 Material UI 的领域中，拥有大量既提供基础又提供高级功能的 UI 组件。在这些组件中，有一个名为 `responsive` 网格系统的出色补充。这个网格系统为创建灵活且自适应布局的应用提供了宝贵的帮助。借助 Material UI 的工具集，我们可以访问广泛的 UI 组件和便捷的工具，从而设计出复杂且视觉上吸引人的用户界面。

#### 使用 `Grid` 系统

在我们的案例中，让我们在 `BookList` 中实现 `Grid` 和 `Card` 组件：

```jsx
const BookList = ({ books }: { books: Book[] }) => {
  return (
    <Grid container spacing={3}>
      {books.map((book) => (
        <Grid item xs={12} sm={4} key={book.id}>
          <Card>
            <CardActionArea>
              <CardContent>
                <Typography gutterBottom variant="h5" component="h2">
                  {book.name}
                </Typography>
                <Typography variant="body2" color="textSecondary" component="p">
                  {book.description}
                </Typography>
              </CardContent>
            </CardActionArea>
            <CardActions>
              <Button size="small" color="primary">
                <Link to={`/books/${book.id}`}>查看详情</Link>
              </Button>
            </CardActions>
          </Card>
        </Grid>
      ))}
    </Grid>
  );
};
```

这里涉及以下几个方面：

1.  使用 Material UI 的 `Grid` 组件来创建网格布局。它有一个 `container` 属性来指定其作为网格项目的容器。`spacing` 属性定义了网格项目之间的间距。

2.  在 `Grid` 组件内部，使用 `map` 函数遍历 `books` 数组。对于数组中的每本书，都会渲染一个 `Grid` 项目。

3.  每个 `Grid` 项目的大小是固定的，基于 `xs`（特小）和 `sm`（小）屏幕断点。在这种情况下，每个项目在特小屏幕和小屏幕上占据四列。

4.  在每个 `Grid` 项目内部，使用 Material UI 的 `Card` 组件来展示图书信息。它包含一个 `CardActionArea`、`CardContent` 和 `CardActions`。

5.  使用 Material UI 的 `Typography` 组件来显示书名和描述。

6.  `CardActions` 组件包含一个 `Button` 组件，带有一个查看图书更多详情的链接。该链接被包裹在 React Router 的 `Link` 组件中，并根据图书的 `id` 动态生成。

### 处理默认值

我们有一个新的需求需要解决：后端服务的数据中，某些字段偶尔可能包含意外的空值。为了确保无缝的用户体验，我们必须优雅地处理这些情况。例如，`description` 字段可能并不总是存在，可能包含空字符串或空值。

在这种情况下，我们应该通过使用书名作为描述的回退值来优雅地处理这种情况。通过实现这种回退机制，即使后端数据出现意外的空值，我们也能确保内容呈现的一致性和信息性。

### 一个因 `undefined` 导致的失败测试

我们可以添加一个测试来描述这种情况，注意 `props` 对象根本不包含 `description` 字段：

```javascript
it("当没有提供描述时显示书名", () => {
const props = {
book: {
id: 1,
name: "重构",
},
};
render();
const description = screen.getByTestId("book-description");
expect(description).toHaveTextContent(props.book.name);
});
```

然后我们的测试又失败了，如图 7-4 所示。

![](img/510354_2_En_7_Fig4_HTML.jpg)

一个标题为“bookish-react-N P M run test”的输出窗口截图。它包含 2 个测试套件，1 个通过，1 个失败。4 个测试文件，1 个失败，3 个通过，在 1.478 秒内没有快照。

图 7-4

找不到图书描述

我们可以使用条件运算符来修复它：

```jsx
const BookDetail = ({ book }: { book: Book }) => {
return (

{book.name}

{book.description ? book.description : book.name}

);
};
```

这里值得注意的是 `条件运算符`。目前它相当直接明了。但它可能会很快变得复杂。更好的选择是将该表达式提取为一个独立的函数。例如，我们可以使用一个提取函数来将该潜在变化隔离到一个纯计算函数中：

```typescript
const getDescriptionFor = (book: Book) => {
return book.description ? book.description : book.name;
};
const BookDetail = ({ book }: { book: Book }) => {
return (

{book.name}

{getDescriptionFor(book)}

);
};
```

在这个特定案例中，并没有必要提取一个函数。然而，警惕并留意此类场景是很重要的。当在渲染过程中进行计算时，建议要格外谨慎，因为这需要更多的关注。目标是保持渲染逻辑尽可能简单直接。通过保持警惕并留意此类情况，我们可以维护一个干净高效的渲染过程，有助于提升代码的整体性能和可维护性。

## 最后一次修改？

现在让我们考虑另一项修改：如果 `description` 的长度超过 300 个字符，我们需要将内容截断至 300 个字符，并显示一个 `Show more...` 链接。当用户点击该链接时，将显示完整内容。

我们可以为此情况添加一个新测试：

```javascript
it('当描述过长时显示“*更多*”链接', () => {
const props = {
book: {
id: 1,
name: '重构',
description: '一本关于如何进行重构的书....'
}
};
render();
const link = screen.getByText('Show more...');
expect(link).toBeInTheDocument();
const description = screen.getByTestId("book-description");
expect(description).toHaveTextContent('一本关于如何进行重构的书....');
})
```

这会迫使我们编写或修改代码以满足需求。在确保所有测试成功通过后，我们可以继续进行重构。这包括提取方法、创建新文件、重组方法或类、重命名变量、调整文件夹结构等。

重构是一个持续且迭代的过程。它为我们提供了无数优化代码库的机会。只要时间允许，我们就可以多次重复这个过程，不断改进代码，直到代码变得整洁且能够自我说明。

通过致力于重构，我们可以优化代码的可读性、可维护性和整体质量。通过持续的迭代，我们力求创建不仅功能完善，而且清晰、富有表现力且易于理解的代码。

## 总结

在本章中，我们踏上了实现书籍详情部分的旅程，确保用户获得无缝体验。我们首先编写了一个 Cypress 测试，从高层次验证功能。这个测试在整个实现过程中充当了我们的指导性需求。

接着，我们利用 React Testing Library 的强大功能来定义额外的边界情况，从更低层次验证行为。通过彻底测试不同的场景，我们确保了功能的健壮性，并捕获了任何潜在问题。

为了提升用户界面的视觉吸引力，我们引入了 Material UI，利用其丰富的组件库和样式功能。这使得我们能够为显示书籍详情创建出美观且协调的设计。

此外，我们认识到维护一个组织有序、便于导航的项目结构的重要性。为此，我们着手重组了文件夹层次结构，以提高导航的便捷性和代码的可发现性。这种重组促进了高效协作，并增强了项目的整体可维护性。

在本章中，我们专注于交付一个精良且全面的书籍详情部分，使其符合用户期望并提供增强的阅读体验。通过结合 Cypress 测试、React Testing Library、Material UI 以及改进的文件夹结构，我们创建了一个视觉上令人愉悦的书籍详情部分。让我们满怀信心地前进，因为我们的实现既功能完备又赏心悦目。