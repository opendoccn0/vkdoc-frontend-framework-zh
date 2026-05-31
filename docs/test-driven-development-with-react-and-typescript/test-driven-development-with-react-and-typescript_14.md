# 10. 图书评论

欢迎来到在应用中实现评论功能的章节。在本章中，我们将探讨如何让用户能够创建和更新图书的评论。评论提供了宝贵的见解和反馈，使用户能够与他人分享自己的观点和体验。

为了实现这一目标，我们将对后端和前端组件进行修改。我们将使用 `json-server` 修改后端，以支持将评论作为图书的子资源进行创建和更新。这将涉及定义路由并相应地处理请求。

在前端，我们将通过添加一个新的切片（slice）将评论功能集成到 Redux 存储中。该切片将包含必要的动作和 Reducer，以管理与评论相关的状态，例如创建、更新和获取评论。

在本章中，我们将重点编写测试，以确保评论实现的正确性和可靠性。我们将涵盖各种测试技术，包括针对动作和 Reducer 的单元测试，以及验证组件之间交互的集成测试。

到本章结束时，您将扎实掌握如何实现评论功能、有效测试代码，并让用户能够在您的应用中对图书提供有价值的反馈。让我们开始吧，马上进入正题！

在任何实际项目中，您通常都需要处理某种类型的资源管理。广告管理系统通过在业务限制下创建、修改或删除项目来管理 `schedule`（日程）或 `campaign`（活动）。人力资源系统会通过创建（公司有新员工时）、修改（升职时）和删除（退休时）来帮助 HR 管理 `employee records`（员工记录）。如果您审视这些系统试图解决的问题，就会发现一个相似的模式：它们都在对某些资源应用 `CRUD`（创建、读取、更新、删除）操作。

然而，并非所有系统都必须涉及全部四种操作；对于关键系统，数据不会被删除——程序员只需在记录中设置一个标记，将其标记为已删除。记录仍然存在，但用户无法再从图形用户界面中检索到它。

在本章中，我们将学习如何通过扩展我们的应用 `bookish`，在 `review`（评论）资源上实现一组经典的 `CRUD` 操作，当然，我们会应用 `ATDD`（验收测试驱动开发）。

## 业务需求

图书详情页面展示了重要细节，如书名、描述和封面图片。然而，为了丰富用户体验并提供更深入的见解，我们希望集成用户评论。评论提供了读者宝贵的视角，表达了他们对图书的观点。这些评论可以从正面到负面不等，通常还附有评分，使用户能够评估图书的整体反响和质量。

让我们从最简单的场景开始：没有评论。我们需要渲染一个空的容器——我们称它为 `reviews-container`。

### 从空列表开始

```
describe("ReviewList", () => {
  it("renders an empty list", () => {
    const reviews = [
      {
        id: 1,
        bookId: 1,
        name: "Juntao Qiu",
        date: "2023/06/01",
        content: "Excellent work, really impressed by your efforts",
      },
    ];
    render();
    expect(screen.getByTestId("reviews-container")).toBeInTheDocument();
  });
});
```

让测试通过应该很简单：

```
type Review = {
  id: number;
  bookId: number;
  name: string;
  date: string;
  content: string;
}

const ReviewList = ({reviews}: {reviews: Review[]}) => {
  return <div data-testid="reviews-container"></div>
}

export default ReviewList;
```

### 渲染静态列表

我们的第二个测试用例可以涉及一些静态数据：

```
it("renders a list when data is passed", () => {
  const reviews = [
    {
      id: 1,
      bookId: 1,
      name: "Juntao Qiu",
      date: "2023/06/21",
      content: "Excellent work, really impressed by your efforts",
    },
    {
      id: 2,
      bookId: 1,
      name: "Abruzzi Kim",
      date: "2023/06/22",
      content: "What a great book",
    },
  ];
  render(<ReviewList reviews={reviews} />);
  const items = screen.getAllByTestId("review");
  expect(items.length).toBe(2);
});
```

这里，我们演示了如何从外部使用该组件（传入一个评论数组，每个评论都包含 `name`、`date` 和 `content` 字段）。这样，其他程序员无需查看我们的实现细节就能重用我们的组件。

简单的 `map` 方法就能满足我们的需求。由于 `map` 需要为 `key` 属性提供唯一标识，让我们结合 `name` 和 `date` 来生成一个 key；在下一节中，当我们与后端 API 集成时，会创建一个 `id`。

```
const ReviewList = ({ reviews }: { reviews: Review[] }) => {
  return (
    <div data-testid="reviews-container">
      {reviews.map((review) => (
        <div data-testid="review" key={`${review.name}-${review.date}`}>
          <p>{review.content}</p>
        </div>
      ))}
    </div>
  );
};
```

### 在 BookDetail 中使用 Review 组件

为了开始我们的首次集成，我们将从实现 `ReviewList` 和 `BookDetail` 之间集成的测试开始。您可能已经猜到，我们的方法遵循测试优先的原则。

我们可以在 `BookDetail.test.tsx` 中添加一个新的测试用例，因为我们想验证 `BookDetail` 是否包含一个 `ReviewList`：

```
it("renders reviews", () => {
  const props = {
    book: {
      id: 1,
      name: "Refactoring",
      description:
        "Martin Fowler's Refactoring defined core ideas and techniques...",
      reviews: [
        {
          id: 1,
          bookId: 1,
          name: "Juntao",
          date: "2023/06/21",
          content: "Excellent work, really impressed by your efforts",
        },
      ],
    },
  };
  render(<BookDetail book={props.book} />);
  const reviews = screen.getAllByTestId("review");
  expect(reviews.length).toBe(1);
  expect(reviews[0].innerHTML).toEqual(
    "Excellent work, really impressed by your efforts"
  );
});
```

在实现阶段，我们引入了 `ReviewList` 组件，它接收 `reviews` 属性作为 prop。借助组件化的能力，这种集成变得非常简单，只需最少的额外代码：

```
const BookDetail = ({ book }: { book: Book }) => {
  return (
    <div>
      <h1>{book.name}</h1>
      <p>{getDescriptionFor(book)}</p>
      {book.reviews && <ReviewList reviews={book.reviews} />}
    </div>
  );
};
```



### 填写书籍评价表单

我们可以生成一些静态数据显示在 `BookDetail` 组件中，但如果能展示来自最终用户的真实数据会更好。我们需要一个简单的表单供用户分享他们对这本书的看法。目前，我们可以提供两个输入框和一个提交按钮。第一个输入框用于填写用户名（或邮箱地址），第二个输入框（`textarea`）用于填写评价内容。

我们可以在 `BookDetail` 组件中添加一个新的测试用例：

```
it("renders review form", () => {
  const props = {
    book: {
      id: 1,
      name: "Refactoring",
      description:
        "Martin Fowler's Refactoring defined core ideas and techniques...",
    },
  };
  render();
  const nameInput = screen.getByTestId("name");
  const contentInput = screen.getByTestId("content");
  const button = screen.getByTestId("submit");
  expect(nameInput).toBeInTheDocument();
  expect(contentInput).toBeInTheDocument();
  expect(button).toBeInTheDocument();
});
```

确保 `<form>` 显示在书籍描述部分的下方和 `reviews` 的上方。`TextField` 和 `Button` 组件都可以从 Material UI 导入：

```
import { Button, TextField } from "@mui/material";
```

接下来，我们需要将其连接到 `state`：

```
const BookDetail = ({ book }: { book: Book }) => {
  const [name, setName] = useState("");
  const [content, setContent] = useState("");
  const dispatch = useDispatch();
  return (
    <div>
      {book.name}
      {getDescriptionFor(book)}
      <TextField
        onChange={setName(e.target.value)}
      />
      <TextField
        onChange={setContent(e.target.value)}
      />
      <Button
      >
        Submit
      </Button>
      {book.reviews && <ReviewList reviews={book.reviews} />}
    </div>
  );
};
```

为确保数据持久化，我们需要在后端服务中进行相应修改。这可能涉及修改 API 端点或新增专门处理评价数据的端点。通过协调前后端，我们可以建立无缝连接，确保评价数据的成功存储与检索。

### 端到端测试

你可能已经注意到，这个功能中我们是从 `ReviewList` 组件的单元测试开始入手的。选择这种方式是因为此时的改动属于静态性质，不涉及任何行为交互。在这种情况下，你可以选择从顶层的端到端测试开始，也可以从底层的单个组件开始。我个人认为从组件本身入手更有益处，因为它能提供更快速的反馈，从而推进实现流程。

端到端测试的流程可概括为：导航到详情页面，找到输入字段，输入相关内容，然后点击提交按钮。完成操作后，我们预期提交的内容会显示在页面上。

```
it('Write a review for a book', () => {
  gotoNthBookInTheList(0);
  checkBookDetail('Refactoring');
  cy.get('input[name="name"]').type('Juntao Qiu');
  cy.get('textarea[name="content"]').type('Excellent work!');
  cy.get('button[name="submit"]').click();
  cy.get('div[data-test="reviews-container"] .review').should('have.length', 1);
});
```

点击后该测试将会失败，因为它既没有向服务器发送数据，也没有收到响应并重新渲染（图 10-1）。

![](img/510354_2_En_10_Fig1_HTML.jpg)

一张名为 bookish-react-second 的窗口截图。浏览器标签页中输入的地址是本地主机 3000。Cypress 测试失败，并在单元测试文件下方显示了 Cypress 错误信息。左侧显示“bookish refactoring”字样及提交按钮。

图 10-1

Cypress 测试目前失败

为了让测试通过，我们需要向后端发送一个 POST 请求，然后刷新页面以获取该本书的最新数据。我们可以从添加一个新的 Redux 切片开始。

### 定义评价切片

我们已经了解到，在 `redux` 中，所有网络活动和其他事务都由 `action` 处理。那么，我们先定义一个用于创建 `review` 的 action：

```
type AddReviewRequest = {
  id: number;
  name: string;
  content: string;
};

export const addReview = createAsyncThunk(
  "reviews/addReview",
  async ({ id, name, content }: AddReviewRequest) => {
    try {
      const response = await axios.post(
        `http://localhost:8080/books/${id}/reviews`,
        {
          name,
          content,
        }
      );
      return response.data;
    } catch (error) {
      throw error;
    }
  }
);
```

在这段代码中，我们使用 Redux Toolkit 的 `createAsyncThunk` 定义了一个异步 thunk `addReview`。它的第一个参数是一个 `AddReviewRequest` 对象，表示添加评价所需的数据。

`AddReviewRequest` 类型定义了该对象的结构，包含 `id`（书籍 ID）、`name`（评论者姓名）和 `content`（评价内容）等属性。

在 `addReview` 异步 thunk 内部，使用 `axios.post` 向指定的 URL 端点（`http://localhost:8080/books/${id}/reviews`）发起请求，并携带提供的 `name` 和 `content` 数据。如果请求成功，则返回响应数据。

该异步 thunk 使用 `<Review, AddReviewRequest>` 的类型注解创建。这表示 `addReview` 的 fulfilled action 将返回一个类型为 `Review` 的值，代表新添加的评价对象。

如果 API 调用过程中出现任何错误，代码中包含了错误处理块，用于捕获和处理潜在异常。`throw error` 语句会在必要时重新抛出错误，以便进一步传递。

通过使用 `createAsyncThunk` 并定义 `addReview` 异步 thunk，你可以轻松处理添加评价的异步操作，并在 Redux 应用中管理相关状态更新。

我们假设当向端点 `http://localhost:8080/books/1/reviews` 发送 POST 数据时，将为 id 为 `1` 的书籍创建一条新评价：

```
{
  "name": "Juntao Qiu",
  "content": "Excellent work!"
}
```

然后我们在 `BookDetail` 组件的表单中添加一个 `onClick` 事件处理程序：

```
<Button onClick={() => dispatch(addReview({ id: book.id, name, content }))}>
  Submit
</Button>
```

现在 `BookDetail` 的单元测试会失败，因为 `useDispatch` 只能在 `Provider` 内部使用。我们可以通过以下方式修复：

```
import { Provider } from "react-redux";
import store from "../redux/store";

const renderWithProvider = (component: JSX.Element) => {
  return {
    ...render({component}),
  };
};
```

并在所有使用 `render` 的地方改用 `renderWithProvider`：

```
renderWithProvider(<BookDetail />);
```



### 为书评调整桩服务器

我们一直在使用 `json-server` 作为便捷的后端 API 工具。为了满足新需求，需要进一步定制它。具体来说，我们希望通过将 `review` 视为 `book` 的子资源，来建立两者之间的关联。这样，我们就能通过向 `/books/1/reviews` 发送请求，来获取特定书籍的所有评论。

此外，我们还希望将所有 `reviews` 作为嵌入资源包含在 `/books/1` 的响应中。这能简化书籍详情页面的渲染过程。为了实现这一点，我们必须使用以下配置在 `json-server` 中定义相应的 `route`：

```
server.post('/books/:id/reviews', (req, res) => {
  const { id } = req.params;
  const { name, content } = req.body;
  const book = router.db.get('books').find({ id: parseInt(id) }).value();
  if (book) {
    if(!book.reviews) {
      book.reviews = [];
    }
    const review = { id: book.reviews.length+1, bookId: parseInt(id), name, content };
    book.reviews.push(review);
    router.db.write();
    res.status(201).json(review);
  } else {
    res.status(404).json({ error: 'Book not found' });
  }
});
```

上述代码片段是 `json-server` 中 `POST /books/:id/reviews` 端点的自定义路由处理器。它执行了以下步骤：

1. 从请求参数和请求体中提取 `id`、`name` 和 `content`
2. 根据 `id` 从 JSON 文件中的 `books` 集合里检索对应的书籍
3. 如果书籍存在，则为评论生成一个新 ID，并创建一个包含所提供细节的评论对象
4. 检查书籍是否拥有 `reviews` 数组，若无则初始化一个空数组
5. 将新评论添加到书籍的 `reviews` 数组中
6. 将更新后的数据写回 JSON 文件
7. 如果成功，发送包含新创建评论的响应；如果未找到书籍，则发送错误消息

请注意，为了解码请求体中的 JSON 对象，我们需要一个中间件 `body-parser`。因此，在桩服务器文件夹中，我们可以先安装 `body-parser` 包，然后在 `server.js` 中进行以下修改：

```
const bodyParser = require('body-parser');
server.use(bodyParser.json());
server.use(bodyParser.urlencoded({ extended: true }));
```

每当你访问 `/books/1` 时，它都会将评论连同响应一起返回。例如，如果我们在命令行中通过 `curl` 发送如下请求：

```
curl http://localhost:8080/books/1
```

我们将得到类似如下的响应：

```
{
  "name": "Refactoring",
  "id": 1,
  "description": "Martin Fowler's Refactoring defined core ideas...",
  "reviews": [
    {
      "id": 1,
      "bookId": 1,
      "name": "Juntao",
      "content": "Great book!"
    }
  ]
}
```

干得漂亮！此外，当我们向 `http://localhost:8080/books/1/reviews` 发送带有评论数据的 `POST` 请求时，它会在 id 为 `1` 的书籍下创建一条 `review`。现在，我们可以通过图 10-2 所示的表单来创建评论了。

![一个窗口截图显示四个标签页：Headers, preview, response, and timing。其中 Headers 选项卡被选中。左侧包括了请求 URL、方法、状态码、远程地址和 Referrer 策略的常规信息。](img/510354_2_En_10_Fig2_HTML.jpg)

**图 10-2** 桩服务器支持添加评论

当然，提交后我们需要刷新页面才能看到新创建的评论：

```
const dispatch = useDispatch();
const handleSubmit = () => {
  dispatch(addReview({ id: book.id, name, content }));
  dispatch(fetchBookDetails(book.id));
};
//...
Submit
//...
```

`useDispatch` 钩子用于访问 Redux store 的 dispatch 函数。当点击提交按钮（`onClick` 事件）时，会触发 `addReview` action，并传入书籍 ID、姓名和评论内容。此外，还会触发 `fetchBookDetails` action 来获取更新后的书籍详情。

然后，我们可以像之前一样使用 `afterEach` 来进行所有的清理工作：

```
afterEach(() => {
  cy.request('DELETE', 'http://localhost:8080/books/1/reviews');
})
```

当然，我们需要在桩服务器中定义一个新端点：

```
server.delete('/books/:id/reviews', (req, res) => {
  const { id } = req.params;
  const book = router.db.get('books').find({ id: parseInt(id) }).value();
  book.reviews = [];
  router.db.write();
  res.sendStatus(204);
});
```

这个端点通过将书籍的 `reviews` 属性设置为空数组，来删除与特定书籍关联的所有评论。现在我们不必担心单个失败的测试会给其他测试带来问题了。

### 重构

我们现在已经完成了 `Review` 的创建和检索功能。测试覆盖率仍然很高，这很棒。有了这些测试保障，我们可以自信且无畏地进行重构。对于 `BookDetail` 组件，`form` 是自包含的，应该拥有自己的文件：

```
const ReviewForm = ({ book }: { book: Book }) => {
  const [name, setName] = useState("");
  const [content, setContent] = useState("");
  const dispatch = useDispatch();
  const handleSubmit = () => {
    dispatch(addReview({ id: book.id, name, content }));
    dispatch(fetchBookDetails(book.id));
  };
  return (
    <div>
      <TextField value={name} onChange={(e) => setName(e.target.value)} />
      <TextField value={content} onChange={(e) => setContent(e.target.value)} />
      <Button onClick={() => handleSubmit()}>Submit</Button>
    </div>
  );
};
export default ReviewForm;
```

请注意，这里我去掉了 `TextField` 和 `Button` 的一些繁琐属性。执行提取操作后，`BookDetail` 组件变得更加精简和简洁：

```
import ReviewForm from "./ReviewForm";
const BookDetail = ({ book }: { book: Book }) => {
  return (
    <div>
      <h1>{book.name}</h1>
      <p>{getDescriptionFor(book)}</p>
      {book.reviews && <ReviewForm book={book} />}
    </div>
  );
};
```

对于 `cypress` 中的功能测试，我们可以提取一些辅助函数来简化测试用例：

```
it('Write a review for a book', () => {
  gotoNthBookInTheList(0);
  checkBookDetail();
  composeReview('Juntao Qiu', 'Excellent work!');
  checkReview();
});
```

函数 `composeReview` 和 `checkReview` 定义如下：

```
const composeReview = (name: string, content:string) => {
  cy.get('input[name="name"]').type(name);
  cy.get('textarea[name="content"]').type(content);
  cy.get('button[name="submit"]').click();
};

const checkReview = () => {
  cy.get('div[data-testid="reviews-container"] .review').should('have.length', 1);
}
```



## 添加更多字段

如果仔细查看 `Review` 组件，你会发现缺少一些重要信息：用户名和创建时间。我们需要补充这些字段：

```
it("renders book review detailed information", () => {
  const reviews = [
    {
      id: 1,
      bookId: 1,
      name: "Juntao Qiu",
      date: "2023/06/21",
      content: "Excellent work, really impressed by your efforts",
    },
  ];
  render();
  expect(screen.getByTestId("name")).toHaveTextContent("Juntao Qiu");
  expect(screen.getByTestId("review-content")).toHaveTextContent(
    "Excellent work, really impressed by your efforts"
  );
});
```

实现起来应该毫不费力：

```
{reviews.map((review) => (
  <div>
    {review.name}
    {review.content}
  </div>
))}
```

随着 `map` 中的代码不断增长，我们可以将其提取到一个单独的文件中——`Review`：

```
const ReviewItem = ({review}: { review: Review }) => {
  return (
    <div>
      {review.name}
      {review.content}
    </div>
  );
};
```

并将其用作一个纯粹的 `presentational` 组件：

```
import ReviewItem from "./ReviewItem";

const ReviewList = ({ reviews }: { reviews: Review[] }) => {
  return (
    <div>
      {reviews.map((review) => (
        <ReviewItem review={review} />
      ))}
    </div>
  );
};
```

由于渲染评论的所有逻辑都已移至其自身组件，因此我们也可以移动相应的测试：

```
describe("ReviewItem", () => {
  it("renders", () => {
    const review = {
      id: 1,
      bookId: 1,
      name: "Juntao Qiu",
      date: "2023/06/21",
      content: "Excellent work, really impressed by your efforts",
    };
    render();
    expect(screen.getByTestId("name")).toHaveTextContent("Juntao Qiu");
    expect(screen.getByTestId("review-content")).toHaveTextContent(
      "Excellent work, really impressed by your efforts"
    );
  });
})
```

通过这种方法，测试不同数据变体会变得更加简单。例如，如果要求以相对格式（例如“5 分钟前发布”或“昨天发布”）而非绝对日期显示日期，则无需修改 `ReviewList` 组件。

所有测试均已成功通过，这证明了我们代码的健壮性，如图 10-3 所示。

![](img/510354_2_En_10_Fig3_HTML.jpg)

一个标题为 `bookish-react-N-P-M` 测试的输出窗口截图。它显示了代码修改后 8 个通过的测试文件。它有 8 个通过的测试套件，0 个快照，耗时 1.645 秒，预计时间 2 秒。

**图 10-3** 所有代码更改后所有测试均通过

现在它更加精简，每个组件都有清晰明确的用途。全面的测试覆盖确保了任何重构或修改都不会意外引入错误。我们可以自信地继续，因为我们知道代码既可靠又可维护。

## 编辑评论

`Review` 组件现在提供了基本的呈现。然而，在现实世界中，用户可能在评论中留下了输入错误，或者想要完全重写内容。我们需要允许用户编辑他们已发布的 `Review`。

我们需要添加一个 `Edit` 按钮，该按钮在点击后会变为 `Submit` 按钮（等待用户提交）。当用户点击 `Submit` 时，文本会再次变回 `Edit`。因此，第一个测试可以是：

```
it('edit a review item', () => {
  const review = {
    id: 1,
    bookId: 1,
    name: "Juntao Qiu",
    date: "2023/06/21",
    content: "Excellent work, really impressed by your efforts",
  };
  render();
  const button = screen.getByRole('button');
  expect(button).toHaveTextContent('Edit');
  act(() => {
    userEvent.click(button);
  })
  expect(button).toHaveTextContent('Submit');
})
```

通过使用 `userEvent.click`，我们可以模拟在 `Edit` 按钮上的点击事件，并验证按钮上的文本变化。我们可以通过向组件引入 `state` 来实现这一点：

```
const [editing, setEditing] = useState(false);
```

我们需要做的就是切换 `editing` 的状态。对于渲染，我们可以像这样通过 `editing` 状态来决定显示哪个文本：

```
const ReviewItem = ({ review }: { review: Review }) => {
  const [editing, setEditing] = useState(false);
  return (
    <div>
      {review.name}
      {review.content}
      <button onClick={() => setEditing(!editing)}>
        {!editing ? "Edit" : "Submit"}
      </button>
    </div>
  );
};
```

我们希望当用户点击 `Edit` 时显示一个 `textarea`，并将所有评论内容复制到 `textarea` 中供编辑：

```
it("copy content to a textarea for editing", () => {
  const review = {
    id: 1,
    bookId: 1,
    name: "Juntao Qiu",
    date: "2023/06/21",
    content: "Excellent work, really impressed by your efforts",
  };
  render();
  const button = screen.getByRole("button");
  const content = screen.getByTestId("review-content");
  expect(content).toBeInTheDocument();
  act(() => {
    userEvent.click(button);
  });
  const editingContent = screen.getByRole("textbox");
  expect(content).not.toBeInTheDocument();
  expect(editingContent).toBeInTheDocument();
  expect(editingContent).toHaveValue(
    "Excellent work, really impressed by your efforts"
  );
});
```

为了实现这一点，我们也需要在 `state` 中维护该内容：

```
const [content, setContent] = useState(review.content);
```

并根据 `editing` 状态渲染 `textarea` 和 `static text`：

```
{!editing ? (
  <div>{review.content}</div>
) : (
  <textarea value={content} onChange={(e) => setContent(e.target.value)} />
)}
```

`Review` 组件现在有两种不同的状态：“查看”和“编辑”，可以通过点击“编辑”按钮进行切换。为了将更新后的内容持久化到后端，我们需要定义一个操作。



### 保存评论——动作与归约器

与创建评论的过程类似，要保存评论，我们需要向后端发送请求。好消息是 `json-server` 已经提供了此功能。我们发送一个 `PUT` 请求到 `http://localhost:8080/books/<book-id>/reviews/<id>` 来更新评论。

在 RESTful 风格的 API 中，当你更新某个已有资源时，你会使用 `PUT` 作为 HTTP 动词。让我们用一个新的异步动作来更新 `reviewSlice.ts`：

```
type UpdateReviewRequest = {
  bookId: number;
  reviewId: number;
  content: string;
};

export const updateReview = createAsyncThunk(
  "reviews/updateReview",
  async ({ bookId, reviewId, content }: UpdateReviewRequest) => {
    try {
      const response = await axios.put(
        `http://localhost:8080/books/${bookId}/reviews/${reviewId}`,
        { name, content }
      );
      return response.data;
    } catch (error) {
      throw error;
    }
  }
);
```

相应地，我们可以为更新动作编写两个不同的单元测试：

```
it("updates a review", async () => {
  const mockStore = configureStore({
    reducer: {
      reviewSliceReducer,
    },
  });

  const review = {
    id: 1,
    content: "Good work",
  };

  const putSpy = jest.spyOn(axios, "put").mockResolvedValue({ data: review });

  await mockStore
    .dispatch(
      updateReview({
        bookId: 1,
        reviewId: 1,
        content: "Good work",
      })
    )
    .then((response) => {
      expect(response.payload).toEqual(review);
    });

  expect(putSpy).toHaveBeenCalledWith(
    "http://localhost:8080/books/1/reviews/1",
    {
      content: "Good work",
    }
  );
});
```

这段代码测试了“更新评论”的场景。它创建了一个模拟 store，监视 `axios.put` 函数以追踪其调用，并派发了 `updateReview` 动作。该测试断言此动作以预期的载荷成功解析，并验证 `axios.put` 是否以正确的参数被调用。

`jest.spyOn` 是 Jest 的一个工具函数，用于创建对函数的模拟或监视。它允许你追踪对函数的调用，并为函数定义自定义行为。在上述代码片段中，`jest.spyOn(axios, "put")` 用于监视 `axios.put` 函数，这使我们能够监控其使用情况并在测试中控制其行为。

通过使用 `jest.spyOn`，我们可以断言 `axios.put` 以预期的参数被调用，并使用 `mockResolvedValue` 为该函数提供一个已解析的值。这允许我们在测试异步动作时模拟来自服务器的成功响应。

对于错误处理的情况，我们需要确保监视模拟的是拒绝操作：

```
it("handles network error", async () => {
  const mockStore = configureStore({
    reducer: {
      reviewSliceReducer,
    },
  });

  const error = new Error("Network error");
  const putSpy = jest.spyOn(axios, "put").mockRejectedValueOnce(error);

  await mockStore
    .dispatch(
      updateReview({
        bookId: 1,
        reviewId: 1,
        content: "Good work",
      })
    )
    .then((response) => {
      expect(response.type).toEqual("reviews/updateReview/rejected");
    });

  expect(putSpy).toHaveBeenCalledWith(
    "http://localhost:8080/books/1/reviews/1",
    {
      content: "Good work",
    }
  );
});
```

代码中的错误模拟部分使用 `jest.spyOn` 创建了对 `axios.put` 函数的监视。通过使用 `mockRejectedValueOnce`，它设置了监视，以便在测试期间调用 `axios.put` 函数时返回一个包含指定错误对象的拒绝承诺。这允许我们模拟网络错误并测试代码如何处理它。

### 整合所有部分

既然编辑评论的所有部分都已准备就绪，是时候将它们整合在一起了。我们需要确保当点击“提交”（Submit）时，会调用远程服务：

```
it("update the content", () => {
  const review = {
    id: 1,
    bookId: 1,
    name: "Juntao Qiu",
    date: "2023/06/21",
    content: "Excellent work, really impressed by your efforts",
  };

  renderWithProvider();

  const putSpy = jest.spyOn(axios, "put").mockResolvedValue({ data: review });
  const button = screen.getByRole("button");

  // 进入编辑模式
  act(() => {
    userEvent.click(button);
  });

  const editingContent = screen.getByRole("textbox");
  expect(editingContent).toBeInTheDocument();

  act(() => {
    userEvent.clear(editingContent);
    userEvent.type(editingContent, "I mean this is fantastic");
  });

  // 提交表单
  act(() => {
    userEvent.click(button);
  });

  expect(putSpy).toHaveBeenCalledWith(
    "http://localhost:8080/books/1/reviews/1",
    { content: "I mean this is fantastic" }
  );
});
```

上述代码使用提供的评论数据渲染了 `ReviewItem` 组件。通过 `jest.spyOn` 监视 `axios.put` 函数，并在调用时设置为使用更新后的评论数据解析。测试通过点击按钮进入编辑模式、清除现有内容并输入新内容与组件进行交互。然后，点击另一个按钮提交表单。测试断言 `axios.put` 函数已使用正确的 URL 和更新后的内容被调用。

对于用户交互，使用 `userEvent.clear` 函数清除文本框中的现有内容，并使用 `userEvent.type` 模拟输入新内容。做出更改后，点击另一个按钮提交表单并更新评论。通过模拟这些用户交互，测试确保组件调用了正确的 API 端点。

对于 `ReviewItem` 组件，我们可以非常直接地实现它：

```
// ...
const dispatch = useDispatch();

const updateReviewContent = () => {
  if (editing) {
    dispatch(
      updateReview({ reviewId: review.id, bookId: review.bookId, content })
    );
  }
  setEditing((editing) => !editing);
};
// ...

{!editing ? "Edit" : "Submit"}
```

## 总结

在本章中，我们重点实现了为图书创建和更新评论的功能。我们使用 `json-server` 在后端进行了必要的更改以支持这些操作，使我们能够在特定图书下创建和更新评论。

在前端方面，我们向 Redux 存储中添加了 `reviewSlice`，其中包含处理评论相关状态所需的动作和归约器。我们还更新了组件以与 `reviewSlice` 交互，允许用户添加和更新评论。

为确保实现的正确性，我们讨论了各种测试技术。我们涵盖了如何使用 Redux Toolkit 的 `createAsyncThunk` 和 `jest.spyOn` 来模拟网络请求并模拟 `axios`，以测试动作和归约器。我们还探讨了如何使用 React Testing Library 和 `userEvent` 通过模拟事件和用户输入来测试用户交互。

在本章结束时，我们成功实现了为图书创建和更新评论的功能。我们还了解了如何有效地测试代码以确保其正确性和可维护性。



