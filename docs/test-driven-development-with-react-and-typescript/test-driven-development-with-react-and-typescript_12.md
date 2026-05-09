# 8. 按关键字搜索

欢迎来到我们旅程中的第三个功能——实现按书名搜索的功能。该功能在提升用户体验方面起着至关重要的作用，尤其是在处理大量图书列表时。随着列表增长到超出单个屏幕或页面，用户找到特定书籍的难度越来越大。因此，让用户能够轻松地按书名搜索书籍，将成为我们应用中的一个宝贵功能。

在本章中，我们将重点实现搜索功能，让用户只需输入书籍名称即可快速找到所需书籍。通过加入这一功能，我们旨在简化书籍发现过程，为用户提供无缝且高效的浏览体验。

有了搜索功能，用户不再需要滚动浏览冗长的图书列表，试图找到他们寻找的书籍。相反，他们可以轻松输入书名，相关结果便会立即显示，从而节省时间并提升整体满意度。



## 验收测试

与之前一样，我们首先编写一个 `验收测试`：

```
it('按书名搜索', () => {
  cy.visit('http://localhost:3000/');
  cy.get('div.book-item').should('have.length', 4);
  cy.get('[data-test="search"] input').type('design');
  cy.get('div.book-item').should('have.length', 1);
  cy.get('div.book-item').eq(0).contains('Domain-driven design');
});
```

在此测试场景中，我们模拟了在搜索输入框中输入关键词“design”的操作，并验证了书籍列表仅显示名为“Domain-driven design”的书籍。通过执行此测试，我们旨在确保搜索功能能够根据提供的关键词准确过滤书籍列表，仅显示相关结果。让我们继续进行此测试，验证搜索功能的预期行为，并确保其能够有效地向用户提供精确的搜索结果。

实现此功能的最简单方法是修改 `BookListContainer`，为其增加一个来自 `Material UI` 的 `TextField`：

```
return (
  <TextField
    value={term}
    onChange={(e: any) => setTerm(e.target.value)}
    margin='normal'
    variant='outlined'
  />
);
```

我们需要为组件引入 `state`——在 `return` 语句之前添加以下代码行，并记得从 `react` 中导入 `useState`：

```
const [term, setTerm] = useState('');
```

当 `term`（搜索词）发生变化时，我们希望触发一次新的搜索。我们可以利用 `useEffect` 钩子，像这样：

```
useEffect(() => {
  performSearch(`http://localhost:8080/books?q=${term}`)
}, [term]);
```

等一下，这个逻辑看起来很熟悉。我们在 `useBooks` 中已经包含了类似的逻辑，对吗？我们修改 `useBooks` 使其更通用以支持搜索功能会容易得多。

`useBooks` 的定义如下：

```
const useBooks = () => {
  const [books, setBooks] = useState([]);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(false);
  useEffect(() => {
    const fetchBooks = async () => {
      setError(false);
      setLoading(true);
      try {
        const response = await axios.get(
          "http://localhost:8080/books?_sort=id"
        );
        setBooks(response.data);
      } catch (e) {
        setError(true);
      } finally {
        setLoading(false);
      }
    };
    fetchBooks();
  }, []);
  return {
    loading,
    error,
    books,
  };
};
```

因此，我们需要将 `term` 或 `keyword` 状态引入到该钩子中，并暴露 `setter`，以便每当用户输入内容时，我们都能触发重新获取数据：

```
const [term, setTerm] = useState('');
useEffect(() => {
  const fetchBooks = async (term: string) => {
    setError(false);
    setLoading(true);
    try {
      const response = await axios.get(`http://localhost:8080/books?q=${term}&_sort=id`);
      setBooks(response.data);
    } catch (e) {
      setError(true);
    } finally {
      setLoading(false);
    }
  }
  fetchBooks(term);
}, [term])
```

请注意，我们使用 `books?q=${e.target.value}` 作为获取数据的 URL。`json-server` 提供了一个全文搜索 API；你可以向后端发送 `books?q=domain`，它将返回所有包含 domain 的内容。

你可以像这样在命令行中验证该 API：

```
curl http://localhost:8080/books?q=domain
```

因此，`BookListContainer` 中唯一的变化是我们使用了来自 `useBooks` 钩子的 `term` 和 `setTerm`：

```
const BookListContainer = () => {
  const { books, term, setTerm } = useBooks();
  return (
    <div>
      <TextField
        value={term}
        onChange={(e: any) => setTerm(e.target.value)}
        margin='normal'
        variant='outlined'
      />
    </div>
  );
};
```

现在我们的测试再次通过了（如图 8-1 所示）。让我们进入 `红-绿-重构` 循环的下一步。

![一个标题为 bookish-react-second 的窗口截图。浏览器标签页包含 local host 3000。右侧是一个书呆子应用程序，访问书呆子网站，显示一个书籍列表，以及搜索标题。左侧是带有搜索选项和 domain-driven design 的书呆子应用程序。](img/510354_2_En_8_Fig1_HTML.jpg)

**图 8-1** – 按书名搜索

### 更进一步

假设其他人也想在这个页面上使用我们刚刚完成的搜索框，我们该如何复用这个组件？这很困难，因为目前搜索框与 `BookListContainer` 中的其余代码紧密耦合，但我们可以将其提取到另一个名为 `SearchBox` 的组件中：

```
import { TextField } from "@mui/material";

const SearchBox = ({
  term,
  onSearch,
}: {
  term: string;
  onSearch: (term: string) => void;
}) => {
  return (
    <TextField
      value={term}
      onChange={(e) => onSearch(e.target.value)}
      margin="normal"
      variant="outlined"
    />
  );
};

export default SearchBox;
```

提取之后，`BookListContainer` 变为：

```
const BookListContainer = () => {
  const { books, term, setTerm } = useBooks();
  return (
    <div>
      <SearchBox term={term} onSearch={setTerm} />
    </div>
  );
};
```

现在让我们添加一个单元测试：

```
describe("SearchBox", () => {
  it("渲染输入框", () => {
    const props = {
      term: "",
      onSearch: jest.fn(),
    };
    render(<SearchBox {...props} />);
    const input = screen.getByRole("textbox");
    userEvent.type(input, "domain");
    expect(props.onSearch).toHaveBeenCalled();
  });
});
```

我们使用 `jest.fn()` 创建一个 `spy` 对象，它可以记录调用的迹。我们使用 `userEvent.type` API 来模拟一个 `change` 事件，其负载为 `domain`。然后我们可以断言 `onChange` 方法已经被调用。

我们再添加一个需求：执行搜索时，我们不希望 `空白字符` 成为请求的一部分。因此，在将字符串发送到服务之前，我们对其执行 `trim` 操作。让我们先编写一个测试：

```
it('修剪空字符串', () => {
  const props = {
    term: '',
    onSearch: jest.fn()
  }
  render(<SearchBox {...props} />);
  const input = screen.getByRole("textbox");
  userEvent.type(input, '  ');
  expect(props.onSearch).not.toHaveBeenCalled();
})
```

这个测试会失败，因为当前我们将所有 `值` 都发送给了 `books` API。为了修复它，我们可以在 `SearchBox` 中定义一个函数，该函数将在事件到达上层之前 `拦截` 它：

```
const performSearch = (event: any) => {
  const value = event.target.value;
  if (value && value.trim().length === 0) {
    return;
  }
  onSearch(value);
}
```

并使用该函数作为 `onChange`，而不是直接调用 `onSearch`：

```
return (
  <TextField
    value={term}
    onChange={performSearch}
    margin="normal"
    variant="outlined"
  />
);
```

成功的结果如图 8-2 所示。

![一个标题为 bookish-react-N P M run test 的输出窗口截图。其中包含四个通过的测试文件，四个通过且总计的测试套件，七个通过的测试，以及 0 个快照，耗时 1.547 秒。](img/510354_2_En_8_Fig2_HTML.jpg)

**图 8-2** – 搜索按预期工作

在我们的开发过程中，我们采用了全面的测试方法，涵盖了端到端测试和较低级别的测试。我们从一个端到端测试开始测试阶段，重点关注快乐路径场景的成功执行。这个测试使我们能够确保应用程序的关键功能按预期运行，提供无缝的用户体验。

基于这个基础，我们精心构建了较低级别的测试，涵盖各种场景和边界情况，以确认我们的组件即使在困难条件下也能按预期工作。这些测试增加了我们的测试覆盖深度，并帮助我们识别和修复意外问题。通过结合端到端测试和较低级别测试，我们创建了一个全面的测试环境，能够处理典型和异常场景，确保应用程序的性能，并增强其应对意外挑战的韧性。

我们的测试工作成为了一个宝贵的质量保证工具，有助于识别潜在的弱点和需要改进的领域。有了全面的测试套件，我们可以自信地部署应用程序，因为它已经过严格评估，能够提供可靠且令人满意的用户体验。



#### 我们完成了什么？

太棒了！我们已成功实现全部三个功能，是时候快速回顾一下我们的成果：

-   我们开发了三个纯组件，即 `BookDetail`、`BookList` 和 `SearchBox`，以及它们对应的单元测试。这些组件构成了应用程序的基础，提供了核心功能，并通过彻底的测试确保了代码质量。
-   此外，我们还实现了两个容器组件 `BookDetailContainer` 和 `BookListContainer`。这些容器组件在纯组件与数据层之间搭建了桥梁，简化了数据管理和状态操作。
-   为了高效处理数据获取，我们创建了一个专用于此目的的自定义 Hook。这个 Hook 简化了数据检索流程，提升了代码的可重用性和可维护性。
-   为确保应用程序的整体功能，我们设计了四个验收测试。这些测试涵盖了最有价值的路径，包括列表查看、图书详情和搜索。通过覆盖这些关键区域，我们提供了全面的测试覆盖，保证了应用程序的可靠性和准确性。

通过完成这些里程碑，我们为应用程序的成功奠定了坚实的基础。我们可以自信地继续前进，因为我们创建了一套健壮的组件，集成了高效的数据获取机制，并通过严格的测试验证了我们的功能。让我们庆祝取得的成就，并满怀自豪地在这个坚实的框架上继续构建。

## 展望未来——测试代码同样重要

你可能已经注意到我们 `端到端` 测试中有些代码异味。我们使用了许多花哨的 `命令`，但没有精确表达出我们正在做的事情的业务价值：

```
it("显示图书列表", () => {
cy.visit("http://localhost:3000/");
cy.get('div[data-test="book-list"]').should("exist");
cy.get("div.book-item").should((books) => {
expect(books).to.have.length(4);
const titles = [...books].map((x) => x.querySelector("h2").innerHTML);
expect(titles).to.eql([
"重构",
"领域驱动设计",
"构建微服务",
"使用 React 进行验收测试驱动开发",
]);
});
});
```

通过引入几个函数，我们可以显著提高可读性：

```
const 进入应用 = () => {
cy.visit('http://localhost:3000/');
}
const 检查应用标题 = () => {
cy.get('h2[data-test="heading"]').contains('Bookish');
}
```

在测试用例中，我们可以这样使用它们：

```
it('访问 Bookish', () => {
进入应用();
检查应用标题();
});
```

对于复杂函数，我们可以进行更多抽象：

```
const 检查图书列表包含 = (预期列表 = []) => {
cy.get('div[data-test="book-list"]').should('exist');
cy.get('div.book-item').should((books) => {
expect(books).to.have.length(预期列表.length);
const titles = [...books].map(x => x.querySelector('h2').innerHTML);
expect(titles).to.deep.equal(预期列表)
})
}
```

并像这样使用它：

```
检查图书列表包含([
"重构",
"领域驱动设计",
"构建微服务",
"使用 React 进行验收测试驱动开发",
]);
```

或者

```
const 检查搜索结果 = () => {
检查图书列表包含(['领域驱动设计'])
}
```

在提取了几个函数之后，一些模式浮现出来。我们可以进行进一步的重构：

```
describe('Bookish 应用', () => {
beforeEach(() => {
准备虚拟数据();
进入应用();
});
afterEach(() => {
清理虚拟数据();
});
it('访问 Bookish', () => {
检查应用标题();
});
it('显示图书列表', () => {
检查图书列表包含(['重构', '领域驱动设计', '构建微服务']);
});
it('进入详情页面', () => {
进入列表中第 0 本书();
检查图书详情();
});
it('搜索标题', () => {
检查图书列表包含(['重构',
'领域驱动设计',
'构建微服务',
'使用 React 进行验收测试驱动开发']);
执行搜索('设计');
检查图书列表包含(['领域驱动设计']);
});
});
```

结果不仅在视觉上令人愉悦，而且展示了业务价值与实现细节之间的显著分离。这种分离对于未来的工作具有潜在的好处，例如可能迁移到另一个测试框架或重写特定组件。

这些方面有了清晰的区别后，对任何读者或开发者来说都一目了然，使得未来的修改和适配更加直接。这种有意为之的关注点分离方法，不仅有助于代码库的整体整洁，还确保了其长期的维护性和适应性。

## 总结

在前三章中，我们沉浸式地为我们名为 Bookish 的应用程序开发了三个核心功能。在此过程中，我们获得了关于在实际项目中实施验收测试驱动开发（ATDD）的宝贵见解。

我们首先快速搭建了 React 环境，确保了无缝的开发体验。利用 mock 服务器，我们成功启动了一项 mock 服务，使我们能够模拟各种场景以进行测试。

借助 Cypress，我们精心编写了验收测试，构成了测试策略的骨干。通过遵循经典的红-绿-重构循环，我们采用了迭代方法，确保代码通过了定义的验收测试，并通过持续重构进行优化。在重构阶段，我们关注代码异味，采用负责任的代码拆分、方法提取、类重命名和文件夹重组来提高代码的可读性和可维护性。

此外，我们还探索了 `json-server` 的扩展，通过在测试执行前后便利化数据准备和清理来增强测试能力。这简化了测试场景，使其更具可读性、自包含性和独立性。

最后，我们发现了将 Cypress 命令重构为有意义的函数的力量，提升了整个测试套件的可读性和理解性。

通过本章，我们不仅获得了 ATDD 的实践知识，还磨练了创建干净、可维护代码的技能。凭借新的理解，我们有能力在坚持测试和代码组织最佳实践的同时，应对未来的开发挑战。

