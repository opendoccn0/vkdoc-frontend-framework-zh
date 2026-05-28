# 6. 实现书籍列表

我们的第一个需求是实现一个书籍列表。从验收测试的角度来看，我们只需要确保页面上包含一个书籍列表——无需担心使用什么技术来实现该页面。无论页面是动态生成还是仅包含静态 HTML，只要页面上有一个书籍列表即可。

在这一阶段，采取小步快跑的方式至关重要。最初，我们可以模拟功能以使验收测试通过，然后逐步用动态代码替换静态内容。

## 书籍列表的验收测试

### 一个列表（书籍）

首先，让我们在 `bookish.spec.js` 文件的 `describe` 块中添加一个测试用例：

```javascript
it('Shows a book list', () => {
  cy.visit('http://localhost:3000/');
  cy.get('div[data-test="book-list"]').should('exist');
  cy.get('div.book-item').should('have.length', 2);
})
```

我们期望存在一个 `data-test` 属性值为 `book-list` 的容器，并且该容器包含多个 `.book-item` 元素。如果现在运行测试（`npm run e2e`），测试将会失败，如图 6-1 所示。

![](img/510354_2_En_6_Fig1_HTML.jpg)

*图 6-1* – 失败的端到端测试

按照 `TDD` 的步骤，我们需要实现尽可能简单的代码来让测试通过。我们可以将书籍的 HTML 结构添加到 `App.tsx` 中：

```jsx
function App() {
  return (
    <div>
      <h1>Bookish</h1>
      <div data-test="book-list">
        <div className="book-item">
          <h2>Refactoring</h2>
        </div>
        <div className="book-item">
          <h2>Domain-driven design</h2>
        </div>
      </div>
    </div>
  );
}
```

太棒了，测试成功通过。由此，我们通过测试驱动了 HTML 结构的生成，这是一项了不起的成就。请注意，我们在容器 `div` 中硬编码了两个 `book-item` 的 `div` 元素。

### 验证书名

让我们进入下一步，向测试中添加另一个期望：

```javascript
it('Shows a book list', () => {
  cy.visit('http://localhost:3000/');
  cy.get('div[data-test="book-list"]').should('exist');
  cy.get('div.book-item').should((books) => {
    expect(books).to.have.length(2);
    const titles = [...books].map(x => x.querySelector('h2').innerHTML);
    expect(titles).to.deep.equal(
      ['Refactoring', 'Domain-driven design']
    )
  })
})
```

为了使这个测试通过，我们可以在 `App.tsx` 中再次硬编码预期的 HTML：

```jsx
<div data-test="book-list">
  <div className="book-item">
    <h2>Refactoring</h2>
  </div>
  <div className="book-item">
    <h2>Domain-driven design</h2>
  </div>
</div>
```

太棒了！我们的测试再次通过了（图 6-2）。

![](img/510354_2_En_6_Fig2_HTML.jpg)

*图 6-2* – UI 测试现在通过了

现在是时候审查代码，检查是否存在任何代码异味，然后进行必要的重构了。

### 重构 – 提取函数

首先，将所有 `.book-item` 元素放在 `render` 方法中可能并非理想方案。我们可以改用 `for loop` 来生成 HTML 内容。

作为追求代码整洁的开发者，我们深知静态重复是不可取的。为解决此问题，我们可以将重复部分提取为名为 `books` 的变量，并使用 `map` 函数替代。这种方法能实现更高效简洁的代码，提升可维护性与可读性。

```diff
 Function App() {
+  const books = [{ name: 'Refactoring' }, { name: 'Domain-driven design' }];
+
   return (
     <div>
       <h1>Bookish</h1>
       <div data-test="book-list">
-        <div className="book-item">
-          <h2>Refactoring</h2>
-        </div>
-        <div className="book-item">
-          <h2>Domain-driven design</h2>
-        </div>
+      {
+        books.map(book => (
+          <div className="book-item">
+            <h2>{book.name}</h2>
+          </div>
+        ))
+      }
       </div>
     </div>
   );
 }
```

上述代码段展示了 diff 格式，该格式通常用于表示对代码库所做的变更。以下是各部分说明：

- 以 `-` 符号开头的行表示已移除或删除的代码。
- 以 `+` 符号开头的行表示已添加或插入的代码。
- 未更改的行直接显示，无任何前缀。

在给定的代码段中，使用 diff 格式明确展示了修改内容。`-` 行表示已被删除的旧代码，而 `+` 行表示新添加的代码。

之后，我们可以使用 [提取函数](https://refactoring.com/catalog/extractFunction.html) 将 `map` 块提取为一个函数，该函数负责根据任意数量的 `book` 对象渲染书籍。

针对所有公共类型定义，我们可以新建一个 `types.ts` 文件，将所有类型定义在该文件中。让我们在 `types.ts` 文件中定义名为 `Book` 的新类型，内容如下：

```typescript
type Book = {
  name: string;
}
```

然后，我们可以像这样导入并使用该类型：

```typescript
import type {Book} from "./types";

const renderBooks = (books: Book[]) => {
  return (
    <div>
      {
        books.map(book => (
          <div className="book-item">
            <h2>{book.name}</h2>
          </div>
        ))
      }
    </div>
  );
}
```

每当调用该方法时，我们可以像这样传入一个书籍数组：

```diff
     <div data-test="book-list">
-      {
-        books.map(book => (
-          <div className="book-item">
-            <h2>{book.name}</h2>
-          </div>
-        ))
-      }
+      {renderBooks(books)}
     </div>
   );
```

我们的测试仍然通过。我们在不修改外部行为的情况下改进了内部实现。这很好地展示了 `TDD` 提供的诸多好处之一：更轻松、更安全地进行代码清理。

### 重构 – 提取组件

现在代码更加简洁紧凑，但仍有优化空间。一个可能的改进是进一步模块化代码；抽象粒度应基于 `component`，而非 `function`。例如，我们使用函数 `renderBooks` 将解析后的数组渲染为书籍列表，我们可以抽象一个名为 `BookList` 的组件来完成相同功能。创建文件 `BookList.ts`，并将函数 `renderBooks` 移入其中。

从 React 16 开始，大多数情况下创建组件不再需要 `class`。通过使用纯函数，可以更轻松地实现（且代码更少）：

```typescript
import React from 'react';
import type {Book} from "./types";

const BookList = ({books}: {books: Book[]}) => {
  return (
    <div>
      {
        books.map(book => (
          <div className="book-item">
            <h2>{book.name}</h2>
          </div>
        ))
      }
    </div>
  );
}

export default BookList;
```

现在，我们可以像使用任何 `React` 内置组件（例如 `div` 或 `h1`）一样使用这个自定义组件：

```jsx
function App() {
  const books = [
    { name: 'Refactoring' },
    { name: 'Domain-driven design' }
  ];
  return (
    <div>
      <h1>Bookish</h1>
      <BookList books={books} />
    </div>
  );
}
```

通过这次重构，我们的代码更具声明性，也更易于理解。此外，我们的测试仍然保持 `green`。你可以放心地修改代码，无需担心破坏现有功能。这让你有信心修改现有代码并提升内部质量。

## 与后端服务器通信

以下是可行的修订方案。

通常，书籍列表数据不应硬编码在应用程序中。在大多数真实项目中，这些数据远程存储在服务器上，需要在应用程序启动时获取。为此，我们需要执行以下步骤：

- 配置一个桩服务器来提供必要的书籍数据
- 使用 `axios` 网络库从服务器获取数据
- 使用获取到的数据渲染我们的组件

虽然我们可以使用原生的 `fetch` API 与服务器通信，但 `axios` 是更优的选择，因为它提供了语义化的 API（如 `axios.get`、`axios.put` 等）以及处理浏览器差异的抽象层，包括同一浏览器不同版本间的差异。

现在让我们来检视桩服务器。

### 桩服务器

桩服务器是开发过程中常用的工具。我们将使用名为 `json-server` 的包。这是一个 Node 包，允许你通过简单的 JSON 文件作为数据源快速搭建 RESTful API 服务器。它易于使用，提供了 CRUD 操作、分页、排序、过滤等典型 RESTful API 的功能。`json-server` 是用于快速原型开发、模拟和测试 Web 应用程序的绝佳工具。

#### 设置 `json-server`

首先，我们需要像安装其他工具一样将其安装到全局空间：

```bash
npm install json-server –global
```

然后，我们将创建一个名为 `stub-server` 的空文件夹：

```bash
mkdir -p stub-server
cd stub-server
```

之后，我们创建一个包含以下内容的 `db.json` 文件：

```json
{
  "books": [
    { "name": "Refactoring" },
    { "name": "Domain-driven design" }
  ]
}
```

该文件定义了一个 `路由` 及其对应数据。现在，我们可以通过以下命令启动服务器：

```bash
json-server –watch db.json –port 8080
```

如果你打开浏览器并访问 `http://localhost:8080/books`，应该能看到类似这样的内容：

```json
[
  {
    "name": "Refactoring"
  },
  {
    "name": "Domain-driven design"
  }
]
```

当然，你也可以在命令行中使用 `curl` 来获取数据。

#### 确认桩服务器正常工作

```bash
$ curl http://localhost:8080/books
[
  {
    "name": "Refactoring"
  },
  {
    "name": "Domain-driven design"
  }
]
```

我们添加一个脚本来让生活更轻松些。在 `package.json` 的 `scripts` 文件夹下，于 `scripts` 部分添加：

```json
"scripts": {
  "stub-server": "json-server –watch db.json –port 8080"
},
```

我们可以从根目录运行 `npm run stub-server` 来启动桩服务器。很棒！现在让我们尝试修改 `bookish` 应用程序，通过 HTTP 调用来获取这些数据。

### 应用中的异步请求

回到应用文件夹：`bookish-react`。我们将使用 `axios` 从远程服务获取数据。

在我们的项目中安装 `axios` 很简单：

```bash
npm install axios –save
```

然后我们可以像这样在 `App.ts` 中使用它获取数据：

```javascript
import React, {useEffect, useState} from 'react';
import Typography from '@mui/material/Typography';
import axios from 'axios';
import BookList from './BookList';

function App() {
  const [books, setBooks] = useState([]);
  useEffect(() => {
    axios.get('http://localhost:8080/books').then(res => setBooks(res.data));
  }, [])
  return (
    <div>
      <Typography variant="h2">Bookish</Typography>
      <BookList books={books} />
    </div>
  );
}
```

我们使用 React 的 Hook API，`useState` 和 `useEffect` 来管理初始状态。`useState` 类似于 `this.setState` API，而 `useEffect` 用于处理副作用，如 `setTimeout` 或 `async` 远程调用。在回调中，我们定义了一个 `effect`，它会向 `localhost:8080/books` 发送一个异步调用，一旦数据获取完成，`setBooks` 将被调用并传入该数据，最后 `BookList` 会从状态中接收 `books` 并渲染。

当我们现在运行应用时，可以在桩服务器的控制台中看到一些输出（图 6-3）。

![图 6-3](img/510354_2_En_6_Fig3_HTML.jpg)

这是一个标题为 stub-server 的输出窗口截图。它显示了资源 URL 和主页 URL。命令行中包含五个来自状态的书籍列表。

图 6-3 命令行中的桩服务器

### 设置与清理

让我们仔细看看我们的代码和测试。如你所见，这里隐含了一个假设：测试*知道*实现会返回 `两` 本书。这个假设的问题在于它让测试显得有些神秘：为什么我们期望 `expect(books.length).toEqual(2)`，而不是 `3`？为什么这两本书是 `重构` 和 `领域驱动设计`？这种假设应该被避免，或者应该在测试中的某个地方明确解释。

实现这一点的一种方法是创建一些夹具数据，这些数据会在每个测试开始前设置，并在每个测试完成后清理。

`json-server` 提供了一种编程方式来实现这一点。我们可以通过一些代码来定义桩服务器的行为。

#### 使用 `middleware` 扩展桩图书服务

要使用自定义逻辑（设置和清理）来定制 `json-server`，我们需要在本地安装 `json-server`。因此，在 `stub-server` 文件夹中从命令行运行 `npm install json-server --save-dev`；并创建一个名为 `server.js` 的文件。

然后我们需要添加一个 `middleware` 来处理带有特殊查询字符串 `_cleanup` 的 HTTP `DELETE` 操作：

```javascript
const jsonServer = require('json-server')
const server = jsonServer.create()
const router = jsonServer.router('db.json')
const middlewares = jsonServer.defaults()

server.use((req, res, next) => {
  if (req.method === 'DELETE' && req.query['_cleanup']) {
    const db = router.db
    db.set('books', []).write()
    res.sendStatus(204)
  } else {
    next()
  }
})

server.use(middlewares)
server.use(router)
server.listen(8080, () => {
  console.log('JSON Server is running')
})
```

这个函数会根据接收到的请求方法和查询字符串执行一些操作。如果请求是 `DELETE` 请求并且查询字符串中包含 `_cleanup` 参数，我们将通过将 `req.entity` 设置为空数组来清理实体。因此，当你向 `http://localhost:8080/books?_cleanup=true` 发送 `DELETE` 请求时，该函数会将 `books` 数组设置为空。

有了这段代码，你可以使用以下命令启动服务器：

```bash
node server.js
```

桩服务器代码的完整版本托管在[这里](https://github.com/abruzzi/stub-server-for-bookish)（[`https://github.com/abruzzi/stub-server-for-bookish`](https://github.com/abruzzi/stub-server-for-bookish)）。

一旦我们拥有了这个 `middleware`，我们就可以在我们的测试设置和清理钩子中使用它。在 `bookish.spec.ts` 的顶部，在 `describe` 块内，为我们的测试添加以下设置和清理逻辑：

```javascript
before(() => {
  return axios
    .delete('http://localhost:8080/books?_cleanup=true')
    .catch((err) => err);
});

afterEach(() => {
  return axios
    .delete('http://localhost:8080/books?_cleanup=true')
    .catch(err => err)
})

beforeEach(() => {
  const books = [
    { 'name': 'Refactoring', 'id': 1 },
    { 'name': 'Domain-driven design', 'id': 2 }
  ]
  return books.map(item =>
    axios.post('http://localhost:8080/books', item,
      { headers: { 'Content-Type': 'application/json' } }
    )
  )
})
```

确保在文件顶部也导入了 `axios`。

在所有测试运行之前，我们将通过向端点`'http://localhost:8080/books?_cleanup=true'`发送`DELETE`请求来删除数据库中的任何内容。然后在每个测试运行之前，我们通过向URL`http://localhost:8080/books`发送`POST`请求将两本书插入到桩服务器中。最后，在每个测试之后，我们将它们清理掉。

在桩服务器运行的情况下，运行测试并观察控制台中的输出。

### `beforeEach` 和 `afterEach` 钩子

现在我们可以随心所欲地修改设置中的数据。例如，我们可以添加另一本名为《构建微服务》的书：

```javascript
beforeEach(() => {
const books = [
{ 'name': 'Refactoring', 'id': 1 },
{ 'name': 'Domain-driven design', 'id': 2 },
{ 'name': 'Building Microservices', 'id': 3 }
]
return books.map(item =>
axios.post('http://localhost:8080/books', item,
{ headers: { 'Content-Type': 'application/json' } }
)
)
})
```

并在测试中期望有三本书：

```javascript
it('Shows a book list', () => {
cy.visit('http://localhost:3000/');
cy.get('div[data-test="book-list"]').should('exist');
cy.get('div.book-item').should((books) => {
expect(books).to.have.length(3);
const titles = [...books].map(x => x.querySelector('h2').innerHTML);
expect(titles).to.deep.equal(
['Refactoring', 'Domain-driven design', 'Building Microservices']
)
})
});
```

太棒了！让我们来看看我们取得了什么成果。我们的 React 应用现在正在与桩服务器通信，获取数据，渲染数据，并构建一个列表。此外，Cypress 测试成功地在设置和清理阶段读写桩服务器，并且我们相应地更新了端到端测试。

## 添加加载指示器

我们的应用正在远程获取数据，并且不能保证数据会立即返回。我们希望有一些加载时间的指示器来改善用户体验。此外，当根本没有网络连接（或超时）时，我们需要显示一些错误消息。

在我们将其添加到代码之前，让我们想象一下如何模拟这两种场景：

*   慢速请求

*   失败的请求

不幸的是，这两种场景都不容易模拟，即使我们能够模拟，我们也必须将测试与代码紧密耦合。让我们仔细重新思考我们想要做什么：组件有三种状态（加载中、错误、成功），因此，如果我们能够以隔离的方式测试这三种状态的行为，那么我们就可以确保我们的组件是功能正常的。

### 先重构

为了让测试更易编写，我们需要先做一些重构。看一下`App.ts`：

```typescript
import type {Book} from "./types";
import BookList from "./BookList";
function App() {
const [books, setBooks] = useState([]);
useEffect(() => {
axios.get('http://localhost:8080/books').then(res => setBooks(res.data));
}, [])
return (

Bookish

);
}
```

目前来看，目的似乎很明确，但如果我们想要添加更多状态，职责可能会变得混杂。

#### 添加更多状态

如果我们需要处理`loading`（加载中）或`error`（错误）状态，就需要向组件中引入更多状态：

```typescript
const App = () => {
const [books, setBooks] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState(false);
useEffect(() => {
const fetchBooks = async () => {
setError(false);
setLoading(true);
try {
const response = await axios.get('http://localhost:8080/books');
setBooks(response.data);
} catch (e) {
setError(true);
} finally {
setLoading(false);
}
}
fetchBooks();
}, [])
//...
```

由于并非总是需要在整个页面上显示`loading`和`error`，我们可以将其移入自己的组件`BookListContainer.ts`中。

#### 重构：提取组件

我们可以做一个简单的重构：将逻辑从`App.ts`中移出，创建一个名为`BookListContainer`的新组件：

```typescript
import React, {useEffect, useState} from 'react';
import axios from 'axios';
import BookList from './BookList';
const BookListContainer = () => {
const [books, setBooks] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState(false);
useEffect(() => {
const fetchBooks = async () => {
setError(false);
setLoading(true);
try {
const res = await axios.get('http://localhost:8080/books');
setBooks(res.data);
} catch (e) {
setError(true);
} finally {
setLoading(false);
}
};
fetchBooks();
}, []);
return 
}
export default BookListContainer;
```

然后应用变为：

```typescript
const App = () => {
return (

Bookish

);
}
```

这是一个好的开始，但缺点是它将网络请求与渲染过程耦合在一起，这会使单元测试变得复杂。为了简化测试，我们需要将网络请求与渲染过程分离开。

### 定义一个 React Hook

幸运的是，React 允许我们以非常灵活的方式定义我们的 hooks。React hooks 是 React 库的一项新增功能，允许开发者无需编写类组件即可使用状态和其他 React 特性。它为函数式组件中管理状态和生命周期方法提供了一种更简单、更直观的方式。

我们可以将网络部分提取到一个名为`useBooks.ts`文件的 hook 函数中：

```typescript
const useBooks = () => {
const [books, setBooks] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState(false);
useEffect(() => {
const fetchBooks = async () => {
setError(false);
setLoading(true);
try {
const response = await axios.get('http://localhost:8080/books');
setBooks(response.data);
} catch (e) {
setError(true);
} finally {
setLoading(false);
}
}
fetchBooks();
}, [])
return {
loading,
error,
books
}
}
```

这里，我们将所有与网络相关的代码拆分到了一个 hook 中。在`BookListContainer`中，我们可以这样调用它：

```
const BookListContainer = () => {
const {loading, error, books} = useBooks();;
// if(loading) {
//   return Loading...
// }
// if(error) {
//   return Error...
// }
return 
}
```

看起来很棒，对吧？`useBooks` 唯一需要的参数是 `BookList` 渲染所需的默认值。现在代码简洁而清晰，最重要的是，功能测试仍然通过。

在我们直接进入（关于 loading 和 error 的）实现之前，让我们为这些场景编写一些单元测试。

## Bookish 应用的单元测试

区分端到端测试和单元测试非常重要。端到端测试模拟用户与整个应用的交互，而单元测试则隔离并测试应用的单个函数或组件。虽然端到端测试非常适合测试应用的整体功能和流程，但它们运行起来可能缓慢且繁琐。另一方面，单元测试更快、更专注，并且可以在错误进入代码库之前捕获它们。

在本书中，我们将使用 React Testing Library 进行所有单元测试。通过使用 React Testing Library，我们可以确保每个组件按预期工作，并在开发过程中尽早捕获错误。

在附录中，有一个额外的章节介绍了各种类型的测试，以及为什么以特定方式组织它们很重要。它全面概述了测试金字塔，区分了端到端测试和单元测试，并解释了每种类型的优缺点。通过遵循本章中概述的最佳实践和指南，你可以确保你的测试策略有效且高效，并且你的代码可靠且可维护。

### 使用 React Testing Library 进行单元测试

React Testing Library 已包含在 `create-react-app` 中，因此我们只需编写几行代码即可验证组件。

#### 测试加载状态

现在在 `src` 目录下创建一个名为 `BookList.test.ts` 的测试文件：

```javascript
import React from 'react';
import {render, screen, within} from '@testing-library/react';
import BookList from './BookList';
describe('BookList', () => {
it('渲染书籍', async () => {
const props = {
books: [
{ 'name': '重构', 'id': 1 },
{ 'name': '领域驱动设计', 'id': 2 },
]
};
render();
const headings = await screen.findAllByRole('heading')
headings.forEach((heading, index) => {
expect(heading).toHaveTextContent(props.books[index].name);
});
})
});
```

这是一个测试用例，用于验证 `BookList` 组件的渲染。它创建了一个包含两个书籍对象的模拟 `props` 对象，然后使用 React Testing Library 中的 `render()` 渲染 `BookList` 组件。

之后，它使用 `screen.findAllByRole('heading')` 异步查找渲染组件中的所有 `heading` 元素（这些元素应对应书籍标题）。找到所有标题后，使用 `.forEach()` 遍历它们，并通过 `expect(heading).toHaveTextContent(props.books[index].name)` 验证每个标题是否包含预期的书籍名称。

此测试用例确保 `BookList` 组件能正确渲染通过 props 提供的所有书籍标题。

你可能会想这是否重复——我们不是已经在`验收测试`中测试过这个场景了吗？嗯，是也不是。单元测试中的用例可以作为文档使用；它明确指出组件所需的参数、字段名称和类型。例如，在 `props` 中，我们明确展示了 `BookList` 需要一个包含 `books` 字段的对象，该字段是一个数组。

运行测试时，我们会在控制台看到一条警告：

```
console.error node_modules/react/cjs/react.development.js:172
Warning: Each child in a list should have a unique 'key' prop.
Check the render method of `BookList`. See https://fb.me/react-warning-keys for more information.
in div (at BookList.jsx:14)
in BookList (at BookList.test.jsx:32)
```

这告诉我们，在渲染列表时，`React` 要求每个项目都有一个唯一的 `key` 属性，例如 `id`。我们可以通过在循环中为每个项目添加 `key` 来快速修复。在我们的场景中，由于每本书都有唯一的 `ISBN`（国际标准书号），我们可以在存根服务器中使用它。现在，我们的最终版 `BookList` 如下所示：

```javascript
import React from 'react';
const BookList = ({books}) => {
return 
{
books.map(book => (
{book.name}
))
}
;
}
export default BookList;
```

所有单元测试（如图 6-4 所示）都通过了，太棒了！

![](img/510354_2_En_6_Fig4_HTML.jpg)

一个标题为 "bookish-react-second N P M run test" 的输出窗口截图。其中包含三个 booklists。所有测试文件在 0.366 秒内通过，预估时间为 1 秒。

**图 6-4**

所有单元测试也都通过

## 本章小结

当我们为代码编写测试时，确保测试健壮、可靠且可维护非常重要。然而，有时我们需要测试的代码可能包含大量外部依赖或紧密耦合的依赖关系，导致难以模拟或进行隔离测试。在这种情况下，如果不先对代码进行重构，就很难为其编写良好的测试。

重构允许我们将依赖关系从代码中分离出来，使代码更具模块化且更易于测试。通过解耦代码与依赖关系，我们可以创建这些依赖的模拟版本，并隔离地测试代码。这有助于我们编写更有效、更高效的测试，同时从长远来看也使代码更易于维护和扩展。因此，当我们遇到包含大量外部依赖的复杂代码时，务必在编写测试之前先考虑重构。

在下一章中，我们将开始研究书籍详情页面的实现。
```