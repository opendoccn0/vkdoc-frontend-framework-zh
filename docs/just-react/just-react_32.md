# 排版后的内容

首先，安装 Fluent UI 的 NPM 包，然后在 `just-react` 文件夹中运行命令 `npm i @fluentui/react`。安装 `@fluentui/react` 包后，我们便能在组件中使用 Fluent UI 元素。将以下代码复制到 `EnrolList.js` 中。代码清单之后，我们来逐一解读。

***清单 4-4.*** 包含静态列表的 `EnrolList.js`

```
import "./EnrolList.css";

import { DetailsList } from "@fluentui/react/lib/DetailsList";

// 详细列表的列定义。

const columns = [

{

key: "fname",

name: "名",

fieldName: "fname",

minWidth: 90,

maxWidth: 200,

isResizable: true,

},

{

key: "lname",

name: "姓",

fieldName: "lname",

minWidth: 90,

maxWidth: 200,

isResizable: true,

},

{

key: "program",

name: "专业",

fieldName: "program",

minWidth: 60,

maxWidth: 200,

isResizable: true,

},

{

key: "email",

name: "邮箱",

fieldName: "email",

minWidth: 130,

maxWidth: 200,

isResizable: true,

},

];

// 测试数据项

let items = [];

for (let i = 1; i < 5; i++) {

items.push({

key: i,

fname: "名 " + i,

lname: "姓 " + i,

program: "UG",

email: "邮箱 " + i,

});

}

const EnrolList = () => {

return (

<div className="enrolList">

<DetailsList items={items} columns={columns} />

</div>

);

};

export default EnrolList;
```

在开头几行，我们将用于使用 Fluent UI `DetailsList` 的 CSS 和类导入到组件中：

```
import "./EnrolList.css";

import { DetailsList } from "@fluentui/react/lib/DetailsList";
```

接着，我们定义了一个数组变量 `columns` 用于表示列表的列。这些列分别对应名、姓、专业和邮箱。你可以单独调整每一列的宽度。随后，我们创建了一个数据项数组，并通过 `for` 循环添加了几个静态项：

```
let items = [];

for (let i = 1; i < 5; i++) {

items.push({

key: i,

fname: "名 " + i,

lname: "姓 " + i,

program: "UG",

email: "邮箱 " + i,

});

}
```

因此，这个循环在数组中创建了四个数据项，其名、姓和邮箱均以数字 1 到 4 结尾。之后，在返回函数内，我们通过将 `items` 和 `columns` 作为属性传入，添加了 `DetailsList` 元素。目前我们保持简单，不向 `DetailsList` 提供额外的属性或布局：

```
<DetailsList items={items} columns={columns} />
```

以上是对 `EnrolList.js` 中代码的解释。目前，我们创建了一个包含四个数据项的静态列表。为了在浏览器中查看此列表，我们需要从 `App` 组件中调用 `EnrolList` 组件。打开 `App.js` 并导入 `EnrolList` 组件。在 `App.js` 中已有的导入语句旁边添加以下声明：

```
import EnrolList from "./EnrolList";
```

然后，向下滚动到底部，在 `EnrolmentForm` 标签旁边添加 `<EnrolList />` 标签。在打开浏览器之前，我们先为 `EnrolList` 组件中的元素添加一些样式。将以下类添加到 `EnrolList.css`。请参考 清单 4-5。

***清单 4-5.*** `EnrolList.css`

```
.enrolList

{

position: absolute;

top: 800px;

left: 50%;

transform: translate(-50%, -50%);

width: 40%;

height: 450px;

text-align: center;

display: flex;

}

div[role="checkbox"]

{

display: none;

}
```

默认情况下，`DetailsList` 会出现一个复选框的空白区域。我添加的第二个类是为了隐藏这个区域，使其看起来更美观。否则，它会在列表左侧占用空间。

如果代码已在运行，直接打开浏览器。否则，运行 `npm start`，在浏览器中，你会看到注册表单下方出现一个静态列表。请参考 图 4-2。

***图 4-2.** React 中的静态列表*

现在，我们看到表单下方有一个列表。但它显示的是我们在 `EnrolList.js` 代码中提供的静态数据。在下一节中，我们将让这个列表变成动态的。列表初始时应该为空。每次添加学生时，该学生应被添加到这个列表中。

**兄弟组件响应**


好的，作为高级文档工程师和翻译员，我将严格遵循您提供的格式和注意事项，将给定的英文文本翻译成中文。


我们在`App`组件中同时调用了`EnrolmentForm`和`EnrolList`组件，这使得我们能够在浏览器中同时查看表单和列表。然而，`EnrolmentForm`组件内部没有`EnrolList`组件的标签，反之亦然。因此，`EnrolmentForm`和`EnrolList`组件之间没有直接关系。但它们有一个共同父组件，即`App`组件。`App`组件连接了这两个组件。所以，`EnrolmentForm`和`EnrolList`在此处是兄弟关系。

根据我们的需求，需要将数据从`EnrolmentForm`组件发送到`EnrolList`组件，也可能需要反向发送。但我们不能直接在兄弟组件之间传递`prop`。不过，兄弟组件可以将`prop`发送给父组件，然后父组件再将其发送给另一个兄弟组件。

因此，为了让`EnrolmentForm`组件与`EnrolList`组件通信，它必须先将数据发送给`App`组件，然后`App`组件再将这些数据传递给`EnrolList`组件。下面我们来看看这个兄弟组件间的交互是如何实现的。

首先，修改`App.js`。在`App.js`中添加一个状态变量`studentDetails`，用于存储学生详细信息。它应该是一个对象变量，因为需要保存名字、姓氏等值。我们用空对象初始化该变量：`const [studentDetails, setStudentDetails] = useState({});`

然后，滚动到底部，更新`EnrolmentForm`标签，为其添加一个新`prop` —— `setStudentDetails`。现在`EnrolmentForm`标签应如下所示：

```jsx
<EnrolmentForm
  chosenProgram={program}
  setUpdatedSeats={setUpdatedSeats}
  currentSeats={program === "UG" ? ugSeats : pgSeats}
  setStudentDetails={setStudentDetails}
/>
```

现在，`EnrolmentForm`组件可以通过`props.setStudentDetails`访问`setStudentDetails`函数。调用此函数并传入一个对象参数，会将传入的对象值设置给状态变量`studentDetails`。

以上就是我们需要在`App.js`中做的所有改动。接下来看`EnrolmentForm.js`。如下所示更新`handleClick`函数：

```jsx
const handleClick = (event) => {
  handleInputReset("","","");
  props.setUpdatedSeats(props.currentSeats - 1);
  // 学生 ID 生成
  const randomKey = Math.floor(1000 + Math.random() * 9000);
  let id = randomKey;
  props.setStudentDetails({
    key: id,
    fname: firstName,
    lname: lastName,
    program: props.chosenProgram,
    email: email,
  });
  event.preventDefault();
};
```

让我解释一下与此前代码相比，我们对这个函数所做的改动。（之前的代码请参考清单 4-2）。

在`handleClick`函数内部，我添加了一个设置学生详细信息的函数调用。我们将属性`fname`的值设置为`firstName`。类似地，我们为姓氏、邮箱和课程分别添加了属性`key`和值。除此之外，我们为`id`生成了一个四位随机数。然后，我们用这个`id`来设置学生详情对象的`key`属性。这个`id`始终是唯一的。

通过调用`props.setStudentDetails`，学生详情对象被设置到了`App`组件中的状态变量`studentDetails`。因此，在按钮点击时，`handleClick`函数会同时设置学生详情和座位数。

之前，我们在`handleClick`函数内部调用了设置欢迎消息的函数。我移除了这个调用，因为我们不再显示这条消息。同时，移除欢迎消息的变量声明以及用于显示消息的`<li>`标签块。我们不再需要设置消息，因为我们将改为向列表中添加学生详情。

当用户提交注册表单时，学生详情信息从`EnrolmentForm`组件传递给了`App`组件。`App`组件随后相应地更新了`studentDetails`的状态。接下来，我们更新`App.js`，将这个更新后的状态传递给`EnrolList`组件。滚动到底部，像这样更新`EnrolList`标签：

```jsx
<EnrolList studentDetails={studentDetails} setStudentDetails={setStudentDetails} />
```

这里，我们将`studentDetails`对象和`setStudentDetails`函数传递给了`EnrolList`组件。`EnrolList`组件需要`setStudentDetails`函数，以便在学生详情被添加到列表后将其清空。

最后一步是修改`EnrolList.js`以接收这些`props`。打开`EnrolList.js`，添加`useEffect` Hook 的导入语句：

```javascript
import { useEffect } from "react";
```

删除我们之前为显示静态条目而创建的`for`循环及其内容。我们不再需要这些静态条目，因为现在正在设置代码以接收来自`App`组件的学生详情。

请参考清单 4-4 与`EnrolList.js`之前的代码进行比较。

下一步是在`return`函数上方添加一个`useEffect`函数。请看下方代码：

```javascript
useEffect(() => {
  const curItemKey = props.studentDetails.key;
  if (curItemKey){
    items = [...items, props.studentDetails];
    props.setStudentDetails({});
  }
} , [props]);
```

在渲染过程中，这个`useEffect` Hook 会将从`App`组件接收到的学生详情添加到数组`items`中。我们通过`props.studentDetails.key`访问`key`。然后，函数检查`key`是否为空。如果不为空，则将学生详情添加到`items`数组。它通过`props.studentDetails`访问学生详情。

我们使用展开运算符来合并`items`和`props.studentDetails`。最后，在更新`items`数组之后，它调用`props.setStudentDetails`并传入一个空参数。这将清空学生详情对象。

`useEffect`并非每次重新渲染都会调用；它仅在`props`发生变化时才会执行。我们将`props`作为依赖项传递。目前，您只需理解：当我们向`useEffect`传递一个依赖项数组时，它仅在该数组发生变化时被触发。否则，它将在每次重新渲染时被触发。我将在第[8 章](https://doi.org/10.1007/978-1-4842-8294-6_8)中详细解释`useEffect`、依赖项数组及其具体工作原理。

因此，当您输入学生详情并点击按钮时，`EnrolmentForm`组件会将这些详情发送给`App`组件。`App`组件随后更新`studentDetails`的状态。由于状态更新，`App`组件会重新渲染，这会导致`EnrolList`组件接收到新的状态作为`prop`。因此，当`EnrolList`渲染时，因为`prop`（`studentDetails`）发生了变化，`useEffect`会被触发并将学生条目添加到列表中。结果，`DetailsList`会显示更新后的学生列表。这个过程会重复，每当添加新学生时，列表都会更新。太简单了！

在浏览器中查看应用程序。选择一个课程，输入一些学生详情。学生详情将被添加到列表中。座位数也会根据所选课程进行更新。请参考图 4-3，我添加了三名学生，可以在底部看到列表。

![图 4-3 动态列表](img/index-139_1.jpg)

**Figure 4-3.** Dynamic list in React

这里，我添加了三名学生，可以在随后的列表中看到他们所有的详细信息。我看到剩余座位标签上，本科（UG）的座位数已更新为 58。我添加的一名学生是研究生（PG）课程的。点击研究生单选按钮，可以看到有 39 个座位。座位数已根据相应课程减少。



## 组件交互与高级功能

我们已经了解了两个组件如何通过父组件进行交互。此外，现在你也知道了如何将表单中的数据添加到列表中。然而，如果组件树过于庞大，并且位于树底部的子组件想要进行交互，那该怎么办？在这种情况下，使用这种方法可能会变得过于复杂。代码会变得混乱不堪。对于子组件来说，在组件树中向上查找它们的共同父组件将是一项艰巨的任务😊。不过，你现在不必担心这个问题。有一些方法可以处理这些情况。我们可以使用`Context API`、`Redux`等工具。我们将在第[5 章](https://doi.org/10.1007/978-1-4842-8294-6_5)和第[8 章](https://doi.org/10.1007/978-1-4842-8294-6_8)中介绍这些内容。

接下来，我们将通过改进应用程序来了解更多的组件交互方式。让我们为已注册的学生信息提供编辑和删除选项。

## 第 4 章 深入思考 React

**组件对话继续…**

为了在列表的每一行中添加编辑和删除选项，我们需要两个图标。让我们使用`react-icons`库来实现这些图标。打开终端，按下`Ctrl+C`，然后按`Y`停止服务器。通过运行`npm i react-icons`来安装所需的模块。

> **注意：** `react-icons`是一个集成了大量图标的库，供你选择使用。

你可以使用任何可用的图标。你可以在这里查看完整的列表：[`react-icons.github.io/react-icons`](https://react-icons.github.io/react-icons)。你可以搜索图标名称并查看图标列表。所有这些库都会作为`react-icon`包安装的一部分而被安装。在本示例中，我将使用 Material Design 图标。

在命令完成安装后，将以下导入语句添加到`EnrolmentForm.js`中：

```javascript
import { MdEdit, MdDelete } from "react-icons/md";
```

使用以下代码将编辑和删除图标添加到`handleClick`函数中：

```javascript
const handleClick = (event) => {
  props.setUpdatedSeats(props.currentSeats - 1);

  // 学生 ID 生成
  const randomKey = Math.floor(1000 + Math.random() * 9000);
  let id = randomKey;

  props.setStudentDetails({
    key: id,
    fname: firstName,
    lname: lastName,
    program: props.chosenProgram,
    email: email,
    edit: <MdEdit />,
    delete: <MdDelete />,
  });

  event.preventDefault();
};
```

通过这一更改，我们将删除图标和编辑图标与每个学生行一起发送到`EnrolList`组件。

更新`EnrolList.js`中的`columns`声明，以包含两个新列。我将编辑列作为第一列，删除列作为最后一列。请参考以下代码：

```javascript
const columns = [
  {
    key: "edit",
    name: "Edit",
    fieldName: "edit",
    minWidth: 30,
    maxWidth: 200,
    isResizable: true,
  },
  {
    key: "fname",
    name: "First Name",
    fieldName: "fname",
    minWidth: 90,
    maxWidth: 200,
    isResizable: true,
  },
  {
    key: "lname",
    name: "Last Name",
    fieldName: "lname",
    minWidth: 90,
    maxWidth: 200,
    isResizable: true,
  },
  {
    key: "program",
    name: "Program",
    fieldName: "program",
    minWidth: 60,
    maxWidth: 200,
    isResizable: true,
  },
  {
    key: "email",
    name: "Email",
    fieldName: "email",
    minWidth: 130,
    maxWidth: 200,
    isResizable: true,
  },
  {
    key: "delete",
    name: "Delete",
    fieldName: "delete",
    minWidth: 50,
    maxWidth: 200,
    isResizable: true,
  },
];
```

以上就是对 UI 所做的更改。如果你通过表单添加学生，这些行将如图 4-4 所示。请注意，由于现在有多个列，如果你使用的是较小的屏幕，列表底部可能会出现水平滚动条。

![图 4-4 列表上的操作](img/index-143_1.jpg)

**图 4-4.** 列表上的操作

现在让我们实现编辑和删除学生信息的功能。首先从删除选项开始。要删除一个学生行，我们需要为删除图标附加一个`onClick`事件。我们需要在`EnrolmentForm`组件中定义这个`onClick`事件。这是因为我们是从`EnrolmentForm`组件中将编辑和删除作为`studentDetails`对象的属性传递出去的。



```markdown
在事件监听函数中，需要添加从 `items` 数组中移除特定行的逻辑。重要的是，这应该更新详细信息列表。当然，我们可以使用学生 ID 作为键来标识行。

首先，让我们在 `EnrolmentForm.js` 的 `handleClick` 函数中，为 `<MdDelete />` 标签添加一个事件监听器。打开 `EnrolmentForm.js` 并编辑 `handleClick` 函数，为删除图标添加一个点击事件。请参考以下代码：

```
const handleClick = (event) => {

handleInputReset("","","");

props.setSeats(props.currentSeats - 1);

// 学生 ID 生成

const randomKey = Math.floor(1000 + Math.random() * 9000);

let id = randomKey;

props.setStudentDetails({

key: id,

fname: firstName,

lname: lastName,

program: props.chosenProgram,

email: email,

edit: <MdEdit className="actionIcon" />,

delete: <MdDelete className="actionIcon" onClick={() => props.handleItemSelection("delete",id)}/>

});

event.preventDefault();

};
```

现在，我们在删除图标的 `onClick` 事件上传递了 `handleItemSelection` 函数，并将操作名称和 ID 作为参数。同时，我们为两个图标添加了一个类以提供一些样式。以下是我们对 `handleClick` 函数中删除相关部分的修改：

```
<MdDelete className="actionIcon" onClick={() => props.handleItemSelection ("delete",id)}/>
```

因此，这需要从 `App` 组件传递一个新的 prop 名为 `handleItemSelection`。在修改 `App.js` 之前，我们先更新 `App.css`，添加以下类来为这些编辑和删除图标提供一些样式。

将以下内容添加到 `App.css`：

```
.actionIcon {

font-size: 16px;

color: rgb(77, 133, 141);

cursor: pointer;

}
```

现在，让我们更新 `App.js`。首先，添加两个状态变量。第一个用于操作，第二个用于 ID。在前面的 `useState` 声明下方添加以下声明：

```
const [action, setAction] = useState();

const [selItemId, setSelItemId] = useState();
```

接下来，定义一个函数 `handleItemSelection`。在 `App.js` 中现有的 `handleChange` 函数下方或上方添加以下函数：

```
const handleItemSelection = (action, id) => {

setAction(action);

setSelItemId(id);

}
```

在这里，你可以看到该函数使用接收到的参数同时更新了 `action` 和 `id` 状态变量。

接下来，定义另一个函数 `restoreSeats`：

```
const restoreSeats = (pgm) =>

{

pgm === "UG" ? setUgSeats(ugSeats+1) : setPgSeats(pgSeats+1);

setAction("");

}
```

这个函数用于在发生删除操作时恢复可用的座位数量。

当调用 `restoreSeats` 时，它会将座位恢复到原始状态。如果我们删除了一个 UG 座位，它会通过加 1 来恢复 UG 座位；如果删除了一个 PG 座位，则会恢复 PG 座位。我们可以将此函数作为 prop 传递给 `EnrolList` 组件，以便用户在列表中删除一行后，它能恢复可用的座位数量。

滚动到底部，更新 `return` 函数中的 `EnrolmentForm` 标签，将 `handleItemSelection` 函数作为 prop 包含进去。这将允许 `EnrolmentForm` 组件访问上面定义的 `handleItemSelection` 函数：

```
<EnrolmentForm

chosenProgram={program}

setSeats={setUpdatedSeats}

currentSeats={program === "UG" ? ugSeats : pgSeats}

setStudentDetails={setStudentDetails}

handleItemSelection={handleItemSelection}

/>
```

在 `EnrolmentForm` 组件中，当我们使用 `props.handleItemSelection` 点击删除图标时，会调用 `handleItemSelection` 函数。

因此，如果用户点击删除，它将调用 `App` 组件中的 `handleItemSelection`。当函数执行时，字符串 `delete` 会存储到变量 `action` 中，所选项目的 ID 会存储到 `selItemId` 变量中。

之后，让我们将这些值传递给 `EnrolList` 组件，以便 `EnrolList` 组件能够识别要执行操作的行所对应的操作和 ID。打开 `App.js`，并使用以下代码更新 `EnrolList` 标签：

```
<EnrolList

studentDetails={studentDetails}
```


  
`setStudentDetails={setStudentDetails}`  

`selectedItemId={selItemId}`  

`action={action}`  

`restoreSeats={restoreSeats}`  

`/>`  

现在，我们在 `EnrolList` 标签中新增了三个属性。我们传递了 `action` 和 `id`。除此之外，还将 `restoreSeats` 函数作为 prop 传入。`EnrolList` 可以在删除后调用该函数，从而恢复可用座位数。  

前往 `EnrolList.js`，将 `useEffect` 代码块替换为以下内容。我们先看一下代码段之后的改动：  

```
useEffect(() => {
  const curItemKey = props.studentDetails.key;
  if (curItemKey) {
    items = [...items, props.studentDetails];
    props.setStudentDetails({});
  }
  // 对选中的项目执行删除操作
  if (props.action === "delete") {
    // 筛选出选中的项目
    const deleteItem = items.filter(
      (item) => item.key === props.selectedItemId
    )[0];
    // 从列表中移除
    items = items.filter((item) => item !== deleteItem);
    // 更新座位
    props.restoreSeats(deleteItem.program);
  }
}, [props]);
```

新增的代码会检查 `action` 是否为 `delete`。如果是，`filter` 函数会利用 key 筛选出对应的项目对象。之前我们已经将 key 设置为项目 id，因此可以通过比较 `item.key` 与 `props.selectedItemId` 来识别选中的项目。`props.selectedItemId` 的值即为项目 id。我们之前已在 `App.js` 中设置了该值：  

```
const deleteItem = items.filter(
  (item) => item.key === props.selectedItemId
)[0];
```

找到要删除的项目后，代码会使用 `filter` 方法从 `items` 数组中移除对应项目，从而更新学生列表：  

```
items = items.filter((item) => item !== deleteItem);
```

最后，它调用 `props.restoreSeats`，根据被删除学生所属的专业恢复可用座位数。这会在 `App` 组件中更新相应专业的座位状态：  

```
props.restoreSeats(deleteItem.program);
```

如果尚未运行，请执行 `npm start`。尝试添加多个项目并删除项目，应该能从列表中移除对应的学生信息，并相应更新座位数。  

总而言之，为了实现删除功能，我们在应用中构建了多组件交互。`EnrolmentForm` 组件构建了学生详情行，以及编辑和删除按钮。当用户点击“注册”按钮时，我们将这些信息传递给 `EnrolList` 组件。如果要删除某一行学生信息，`EnrolmentForm` 组件会启动操作，并通过 `App` 组件将详情传递给 `EnrolList` 组件。随后，`EnrolList` 组件会删除该项目并更新学生列表，同时通过 `EnrolList` 与 `App` 组件之间的通信恢复座位状态。React 通过改变组件内部状态以及实现组件间的通信，能够非常快速地完成所有这些操作。你会感受到这些操作在浏览器屏幕上执行得有多迅速。我知道你很兴奋！接下来，我们继续实现编辑功能，坚持学习 React。  

## 响应编辑操作  

由于 `EnrolmentForm` 组件中已包含所有必要信息，并且我们通过表单来更新信息，因此实现编辑详情并不需要像删除那样进行来回的组件交互。  

当用户点击编辑图标时，我们需要将详情填入文本字段，以便用户编辑修改，然后点击按钮进行更新。这应更新学生列表中的对应详情。如果操作为编辑，我们需要将按钮文本从“注册”改为“更新”。最后，还需要一个“取消”按钮，以便用户在需要时取消更改。  

前往 `EnrolmentForm.js` 并进行以下修改。  

首先，添加一个状态变量来处理按钮文本。将其初始值设为 `"Enrol"`：  

```
const [btnValue, setBtnValue] = useState("Enrol");
```

创建一个新的状态变量来存储选中的学生 id。将其初始值设为零。  


好的，作为高级文档工程师和翻译员，我将严格遵循您提供的注意事项和示例格式，将给定的英文文本翻译成中文。


# 第四章：思考 React

将以下代码紧接在前一行下方。我们将生成的随机 ID 存储到这个变量中，然后再发送给 `EnrolList` 组件：

```
const [studentID, setStudentID] = useState(0);
```

现在，创建一个新函数 `handleEdit`，并将其放置在 `handleClick` 函数之上：

```
const handleEdit = (stId) => {
  handleInputReset(firstName, lastName, email);
  setStudentID(stId);
  setBtnValue("Update");
};
```

我们将设置此函数在用户点击编辑图标时被调用。首先，它调用 `handleInputReset`，将选中行的字段值设置为名字、姓氏和电子邮件的文本字段。在下一行中，该函数将选中的学生 ID 设置为状态变量。这样，我们就能确保当用户点击“更新”按钮时，正确的行会被更新。此外，此函数将按钮文本从“注册”更改为“更新”，从而将其与提交新学生区分开来。

接下来，按如下所示更新 `handleClick` 函数。我将在后面解释每一行代码：

```
const handleClick = (event) => {
  handleInputReset("", "", "");
  props.setSeats(props.currentSeats - 1);

  // 学生 ID 生成
  const randomKey = Math.floor(1000 + Math.random() * 9000);
  let id = randomKey;
  setStudentID(randomKey);

  // 对于“注册”，使用 randomKey 变量；对于“更新”，使用状态变量
  id = btnValue === "Enrol" ? randomKey : studentID;

  props.setStudentDetails({
    key: id,
    fname: firstName,
    lname: lastName,
    program: props.chosenProgram,
    email: email,
    edit: <MdEdit className="actionIcon" onClick={() => handleEdit(id)} />,
    delete: (
      <MdDelete
        className="actionIcon"
        onClick={() => props.handleItemSelection("delete", id)}
      />
    ),
  });

  setBtnValue("Enrol");
  event.preventDefault();
};
```

我们在 `props.setStudentDetails` 上方添加了以下两行：

```
setStudentID(randomKey);
id = btnValue === "Enrol" ? randomKey : studentID;
```

在第一行中，我们通过 `setStudentID(randomKey)` 更新了状态变量 `studentID`。我们在这里将随机数值设置给了 `studentID` 变量。这个数值与我们在点击编辑时存储到 `id` 变量中并作为键传递的数值相同。

第二行指定了一个条件。它表示如果按钮是“注册”，则使用生成的随机数作为学生 ID；如果是“更新”，则使用状态变量 `studentID` 的值。这是因为，如果按钮是“更新”，我们不能使用随机数，因为它会创建新条目而不是更新。因此，我们指定在那里使用状态变量 `studentID`。这个变量将包含选中的学生 ID。

我们更新了 `studentID` 的状态，但它的值不会立即反映到变量中。因此，如果按钮文本是“注册”，我们就使用随机数本身作为键。也就是说，在进行新学生注册时。

我们对 `handleClick` 函数的下一个更新是在编辑图标中包含函数调用。如果你查看 `props.setStudentDetails` 部分，我们像这样更新了 `edit` 属性：

```
edit: <MdEdit className="actionIcon" onClick={() => handleEdit(id)}/>,
```

这里，我们添加了一个 `onClick` 事件，并将其指向 `handleEdit` 函数，并将选中的学生 ID 作为参数传递。如果你看看我们之前定义的 `handleEdit` 函数，可以看到它将 `studentID` 变量设置为选中的学生 ID。同时，它将按钮文本设置为“更新”。这样就能确保当编辑图标被点击时，按钮文本会变为“更新”。

最后，我们在 `handleClick` 函数内部将按钮值设置为“注册”，这样在更新之后，按钮值会重置为“注册”：

```
setBtnValue("Enrol");
```

接下来，创建一个新函数 `handleClickCancel`，并将其放置在 `handleClick` 函数之上。我们将把这个函数设置给“取消”按钮的 `onClick` 事件，这样当我们点击“取消”按钮时，这个函数就会被调用。此函数会将输入字段重置为空，并将按钮值设置回“注册”：

```
const handleClickCancel = (event) => {
  handleInputReset("", "", "");
  setBtnValue("Enrol");
};
```



# 第 4 章 思考 React

到目前为止，我们创建了两个新函数：`handleEdit` 和 `handleClickCancel`。

同时，我们也修改了 `handleClick` 函数。接下来，我们修改 JSX，以便包含对 Enrol 按钮属性的更改并添加一个新按钮。请将 Enrol 按钮对应的 `<li>` 标签替换为以下代码。保持其他 `<li>` 标签不变。仅替换 id 为 `center-btn` 的 `<li>`：

```html
<li id="center-btn">
  <input
    type="submit"
    id="btnEnrol"
    name="Enrol"
    className="btn"
    alt="Enrol"
    value={btnValue}
    onClick={handleClick}
  />
  <input
    type="submit"
    id="btnCancel"
    name="Cancel"
    className="btn"
    alt="Cancel"
    value="Cancel"
    onClick={handleClickCancel}
  />
</li>
```

与之前的代码相比，现在有两个按钮。Enrol 按钮现在有了一个指定的类 `btn`。按钮文本现在是动态的，我们将其初始化为值 Enrol。Cancel 按钮具有相同的类，但有不同的 id。

让我们在 `App.css` 中定义这些类。将 `#btnEnrol` 部分替换为以下代码：

```css
.btn {
  border: 1px solid;
  background: rgb(50, 58, 59);
  font-size: 18px;
  color: white;
  margin-top: 20px;
  padding: 10px 50px;
  cursor: pointer;
  transition: 0.4s;
  margin-bottom: 30px;
}

#btnCancel {
  margin-left: 20px;
}
```

现在我们有了一个定义的类，用于设置 Enrol 按钮和 Cancel 按钮的样式。如果你在浏览器中查看此表单，表单看起来和之前一样。但是，现在还会有一个 Cancel 按钮。

接下来，我们继续更新 `EnrolList` 组件，以实现其中的更新逻辑。转到 `EnrolList.js`，将 `useEffect` 块替换为以下代码：

```javascript
useEffect(() => {
  // 对选中的项目执行删除操作。
  if (props.action === "delete") {
    // 过滤出选中的项目
    const deleteItem = items.filter(
      (item) => item.key === props.selectedItemId
    )[0];
    // 更新座位
    props.restoreSeats(deleteItem.program);
    // 从列表中移除
    items = items.filter((item) => item !== deleteItem);
  }

  // 渲染后用学生详细信息更新列表项
  const curItemKey = props.studentDetails.key;
  if (curItemKey) {
    const i = items.findIndex((item) => item.key === curItemKey);
    if (i > -1) {
      items = items.map((item) =>
        item.key === curItemKey ? props.studentDetails : item
      );
    } else {
      items = [...items, props.studentDetails];
    }
    props.setStudentDetails({});
  }
});
```

我们来看看这些变化。首先，我们添加了一个条件，用于区分更新和创建操作。如果项目已存在于列表中，则视为更新；否则为创建。使用 `findIndex` 函数在 items 数组中查找选中项目的索引。如果找到了该项目，则用更新后的项目对象替换它：

```javascript
const i = items.findIndex((item) => item.key === curItemKey);
if (i > -1) {
  items = items.map((item) =>
    item.key === curItemKey ? props.studentDetails : item
  );
}
```

否则，该函数会像之前一样，直接将项目添加到 items 数组中：`items = [...items, props.studentDetails];`

![图 4-5](img/index-154_1.jpg)

当你点击列表中任意一行的“编辑”按钮时，所选学生的详细信息以及“更新”和“取消”按钮将显示在屏幕上。你可以更改任何字段值，例如名字、姓氏或电子邮件。当你点击“更新”按钮时，相应的列表行会得到更新。点击“取消”则会清空字段值，并再次显示“Enrol”按钮。让我们在浏览器中查看应用。请参考图 4-5。

**注意：** 如果尚未运行，请执行 `npm start`。你可以让其保持运行，并在键入时随时在浏览器中查看更改。

**图 4-5.** 编辑列表

例如，当我点击第二行旁边的编辑图标时，详细信息会显示在表单中供编辑。同时，按钮文本会变为“Update”。如果我做了任何修改并点击“Update”，相应的行就会更新。否则，如果我点击“Cancel”，表单会被清空。在“Update”或“Cancel”之后，按钮文本会重置为“Enrol”。尝试创建多个项目，并尝试编辑和删除它们。



然而，我们尚未完成编辑功能的实现。当前阶段，我们只能编辑学生详情。我们还需要实现用于更新专业和席位信息的方案。目前，专业和席位信息无法按预期更新，接下来让我们实现这部分功能。

**更多关于父组件的交互**

此应用中的学生分属两种专业：本科生和研究生。假设添加了一名研究生，之后再编辑该学生。此时，单选按钮的选中项可能不是研究生。我们虽然将数据发送到了注册表单以显示选中的学生详情，但并没有将数据发送到 App 组件来选择该学生对应的专业。此外，当学生从本科生切换到研究生（或反之）时，我们需要更新席位。让我们来实现这一点。

选中一个学生并编辑时，应该自动选中对应的专业单选按钮。同时，用户应该能够更改专业，并将更改保存回列表。重要的是，所有这些操作都应相应地显示剩余席位。例如，假设你添加了一名本科生，席位变为了 59。下次你编辑并将同一名学生转到研究生专业时，本科生席位应恢复为 60，而研究生席位应减少 1。

我们将从修改`App.js`开始，引入两个新的状态变量。第一个是`isUGChecked`，用于处理单选按钮的选中状态，我们将其初始化为`true`。第二个状态变量是`isRestoreSeats`，用于正确更新席位数量：

```javascript
const [isUGChecked, setIsUGChecked] = useState(true);

const [isRestoreSeats, setIsRestoreSeats] = useState(false);
```

**第 4 章 理解 React**

接着，按如下方式更新单选按钮的`<li>`标签。注意不要删除代表剩余席位的`<li>`标签。只替换单选按钮对应的那部分`<li>`标签：

```html
<li className="parentLabels" onChange={handleChange}>
  <input
    type="radio"
    value="UG"
    name="programGroup"
    checked={isUGChecked}
  />
  Undergraduate
  <input
    type="radio"
    className="radioSel"
    value="PG"
    name="programGroup"
    checked={!isUGChecked}
  />
  Postgraduate
</li>
```

我们为两个单选按钮都设置了`checked`属性。对于本科生，我们将其设置为`isUGChecked`变量的值；对于研究生，则设置为`isUGChecked`变量的相反值。我们将`isUGChecked`变量初始化为`true`。因此，默认会选中本科生。

现在，在`App.js`中，定义一个名为`setSelectedProgram`的新函数：

```javascript
const setSelectedProgram = (selProgram) => {
  selProgram === "UG" ? setIsUGChecked(true) : setIsUGChecked(false);
  setProgram(selProgram);
  setIsRestoreSeats(true);
};
```

该函数接收一个参数`selProgram`。如果`selProgram`是`UG`，它将把状态变量`isUGChecked`设置为`true`，这意味着本科生单选按钮被选中。如果`selProgram`是`PG`，它将把`isUGChecked`设置为`false`，这意味着研究生单选按钮被选中。接下来，我们将`program`变量设置为选中的专业，以显示正确的标签。这确保了标签会根据专业显示剩余的本科生或研究生席位。最后，我们将`isRestoreSeats`变量设置为`true`。这意味着我们需要相应地设置可用席位的数量。我们稍后在`handleChange`函数中处理这个问题，即在切换专业时处理。

当您选择一个项目进行编辑时，必须从`EnrolmentForm`组件调用上述`setSelectedProgram`函数。为此，向`EnrolmentForm`标签添加一个新的属性`setSelectedProgram`，如下所示。

从`EnrolmentForm`组件调用该属性将触发前述函数：

```jsx
<EnrolmentForm
  chosenProgram={program}
  setSeats={setUpdatedSeats}
  currentSeats={program === "UG" ? ugSeats : pgSeats}
  setStudentDetails={setStudentDetails}
  handleItemSelection={handleItemSelection}
  setSelectedProgram={setSelectedProgram}
/>
```



打开`EnrolmentForm.js`，并更新`props`中的`edit`属性。

更新`handleClick`函数中的`setStudentDetails`。这样做是为了将`program`作为参数与`id`一同传递。更新后的代码如下所示：

```
edit: <MdEdit className="actionIcon" onClick={() => handleEdit(id, props.chosenProgram)} />
```

因此，点击编辑图标会向`handleEdit`函数传递一个额外的参数，即所选项目的`program`。现在，按如下方式更新`handleEdit`函数：

```
const handleEdit = (stId, program) => {
  handleInputReset(firstName, lastName, email);
  setStudentID(stId);
  setBtnValue("Update");
  props.setSelectedProgram(program);
};
```

**第 4 章 像 React 一样思考**

`props.setSelectedProgram(program)`这行代码会调用`App`组件的`setSelectedProgram`，并将`program`的值传递给它。这将把所选项目的`program`传递到`App`组件中。随后，`App`组件中的`setSelectedProgram`函数将相应地选中对应的单选按钮。

最后，我们需要切换回`App.js`再做一处修改，以处理可用席位数量。在`App.js`中按如下方式更新`handleChange`函数：

```
const handleChange = (event) => {
  setProgram(event.target.value);
  setIsUGChecked(!isUGChecked);
  if (isRestoreSeats) {
    event.target.value === "UG" ? setPgSeats(pgSeats + 1) : setUgSeats(ugSeats + 1);
    setIsRestoreSeats(false);
  }
};
```

当我们选择一个学生进行编辑，并且将其专业从 UG 更改为 PG（或反之）时，`handleChange`函数的这一部分就会被调用。这会将前一个专业的席位数量增加 1。

让我通过一个例子来解释这个概念。假设你新增了两名 UG 学生：John 和 Ithal。UG 的席位数量现在减少到 58 个。当你点击其中任何一个学生（比如 John）的编辑按钮时，`handleEdit`会被调用。在`handleEdit`内部，我们调用了`props.setSelectedProgram`。这会调用`App`组件中的`setSelectedProgram`函数。我们在此函数中有一行代码，用于将`isRestoreSeats`设置为`true`。假设你将 John 的专业从 UG 改为了 PG。现在，`handleChange`函数被调用。它会检查`isRestoreSeats`是否为`true`，发现确实是`true`。然后，它检查 John 当前的专业，即 PG。因此，它将前一个专业 UG 的席位增加 1。这样，当切换专业时，就恢复了前一个专业的席位。一旦席位增加，该函数会将`IsRestoreSeats`设置为`false`。这确保了如果用户多次点击单选按钮，不会再次增加席位。之后，如果用户点击任何学生的编辑按钮，该函数会将`IsRestoreSeats`重新设置为`true`。

**第 4 章 像 React 一样思考**

转到应用程序，尝试创建一个专业变更场景，如图所示。例如，我添加了两名 UG 学生和一名 PG 学生。席位将分别显示为 58 和 39。点击一名 UG 学生的编辑按钮，然后使用单选按钮将专业切换到 Postgraduate（研究生）。如果你再点击回 Undergraduate（本科生）单选按钮，UG 席位现在将变为 59。即使你来回切换多次，席位数量将保持不变。如果保持为 Postgraduate 并保存表单，PG 席位将变为 38。你现在会在列表中看到一名 UG 学生和两名 PG 学生。同时，它会显示相应的剩余席位。

至此，我们完成了一个可运行的 React 前端应用程序。你可以试验不同的场景。

**注意**：正如第[3](https://doi.org/10.1007/978-1-4842-8294-6_3)章所述，本书包含的列表和代码片段已在 VS Code 中测试和验证，因此几乎不会发生错误。然而，由于不可预见的格式问题，如果某些代码无法运行或功能与预期不符，请确保您获取了相应的组件文件代码，或者从 GitHub 克隆整个项目。如前所述，您可以通过本书的产品页面（[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)）访问仓库。在那里，您可以在第[4](https://doi.org/10.1007/978-1-4842-8294-6_4)章的文件夹下找到最终的代码和本章的每个代码列表。

**总结**

总之，本章我们主要专注于编码。我的目标是让你熟悉组件间的交互，并让你学会像 React 一样思考。我们从上章开始的学生注册表单基础上继续构建。我们讨论了 Fluent UI 控件。之后，我们讨论了组件如何通过它们的公共父组件进行交互。我们构建了一个完整的学生注册前端表单。你学会了如何向列表添加项目、处理选中的列表项等。你学会了如何在不接触 DOM 的情况下实现所有这些功能。我们纯粹使用状态管理实现了所有这些特性。你学会了更好地使用 props、state、Hooks 等概念。

**第 4 章 像 React 一样思考**

本章主要基于注册表单应用程序。我们依靠 React 组件和状态管理的基本概念构建了应用。每个组件代表一个单一任务，组件之间相互通信以维持应用的运行。注册表单具备添加/更新详细信息的功能，而注册列表组件则以列表形式显示它们。`App`组件将这两个组件结合在一起，并处理席位和专业的更新。

在下一章，我们将讨论 React 中更多高级概念。你将学习 React Lazy、Suspense、Props Drilling、Context API 等。除了改进这个注册应用，我们将创建一个新的 React 项目来说明这些概念。像 React 一样思考，并准备好在下一章重新思考！

**第 5 章**

**重新思考 React**

在上一章中，我们为一个学生注册表单构建了一个完整的前端项目。本章是关于“重新”的：以 React 的方式重新思考、重新设计、重建和重构 React 应用。我们将主要讨论如何以更好的方式重建东西。在本章中，你将学习 React 的更高级概念。我们将探讨这些特性如何改进我们现有的解决方案。

我们要做的第一件事是学习代码分割。你将学习`Lazy`函数和`Suspense`组件。我们将把代码分割应用到我们的注册应用中。接下来，我们将讨论我们应用中潜在的问题。你将学习`Props Drilling`以及如何通过重新设计组件来解决潜在问题。

在下一节中，我们将创建一个新的单页应用（SPA）。该应用将支持多个用户视图。这个应用将进一步教会我们关于组件交互的知识。我们还将讨论 React 片段。

然后，我们将探索 React 在 16.3 版本中引入的一个相对较新的特性。React Context 提供了一种在组件之间管理状态的简便方法，而无需逐层传递。我们将学习使用`useContext` Hook。

在本章结束时，你将能够熟练地按照最推荐和最当前的方法设计和创建 React 应用。

**注意**：要查看你正在使用的`react`和`react-dom`版本，请在项目的 Visual Studio Code（VS Code）终端中运行`npm view react version`和`npm view react-dom version`。本书中的所有项目均使用 React 18。

© Hari Narayn 2022
H. Narayn，《Just React！》，[`doi.org/10.1007/978-1-4842-8294-6_5`](https://doi.org/10.1007/978-1-4842-8294-6_5)

**第五章 重新思考 React**

**React Lazy 和 Suspense**

思考一下我们的注册表单项目。我们有表单和列表组件。当你第一次加载页面时，你真的需要列表组件也一起加载吗？其实不需要。即使列表是空的，我们也不需要它立即加载。



这两个组件都是其父组件 `App` 的子组件。浏览器可以仅加载表单组件，而稍后再加载列表组件。要实现这个目标，我们可以在此处对 `App` 组件进行拆分，使其能够在浏览器中分时加载。我们将此称为代码拆分。这是 `React` 的一项重要功能，尤其适用于大型单页应用。

虽然这一改动在简易项目中不会带来显著的性能提升，但对于大型应用却相当有用。设想一下，如果我们的应用规模庞大，`Webpack` 会将所有文件打包，并在页面加载时一并包含。对于大型应用而言，这样的包会变得非常庞大，进而拖慢应用速度。

我们可以将这个包拆分成更小的代码块。当加载某个页面时，浏览器会先加载所需的代码块，其余部分则稍后加载。这就是懒加载（Lazy Loading）的概念。借助 `Lazy` 函数和 `Suspense` 组件，我们可以实现这种代码拆分。

接下来，我将结合我们的报名表单项目来演示这一过程。在 VS Code 中打开上一章结束时的 just-react 项目（报名应用项目）。

**注意**：请参阅 GitHub 仓库第 [4 章节的部分，](https://doi.org/10.1007/978-1-4842-8294-6_4) 以获取 just-react 项目的测试代码。您可以通过本书的产品页面访问该仓库：[`github.com/Apress/Just_React.`](https://github.com/Apress/Just_React) 所有项目的代码清单和最终组件代码均可在该仓库中找到。

在进行任何修改之前，我们先使用 Chrome 开发者工具检查一下组件当前的加载方式。使用 `npm start` 启动后，`localhost` 会在浏览器中打开。我这里使用 Chrome 作为浏览器。按下 `F12` 打开开发者工具，然后按 `Ctrl+Shift+P` 打开 `运行` 命令窗口。输入 `coverage`，然后选择 `显示覆盖率`。图 5-1 展示了这一操作。

![图 5-1. 显示覆盖率](img/index-163_1.jpg)

点击 `显示覆盖率` 后，开发者工具会在现有窗口下方打开一个新窗口。您可以点击覆盖率窗口内的重新加载按钮，也可以从浏览器顶部重新加载页面。重新加载后，覆盖率界面将如图 5-2 所示。

![图 5-2. 代码拆分前的覆盖率](img/index-164_1.jpg)

我们使用 `覆盖率` 工具来判断代码中哪些部分未被使用。它会显示打包文件中包含的所有代码文件。因此，我们在此用它来识别打包文件中包含的代码文件。在图 5-2 中，您可以看到打包文件中包含一个 `bundle.js` 文件和一个 CSS 文件。请先记下这些信息，然后在实现代码拆分后再检查是否存在差异。接下来，开始更新 `App.js`，按如下方式修改导入部分：

```javascript
import "./App.css";
import React, { useState, Suspense } from "react";
import EnrolmentForm from "./EnrolmentForm";
const EnrolList = React.lazy(() => import("./EnrolList.js"));
```

与之前的代码相比，我添加了一个 `React.lazy()` 函数来导入列表组件。这允许您实现列表组件的懒加载。此外，我还将 `React` 和 `Suspense` 的导入添加到 `React` 库的导入语句中。这是使用 `Lazy` 函数和 `Suspense` 组件所必需的。向下滚动，并将 `EnrolList` 标签替换为以下内容：

```javascript
<Suspense fallback={<div> 正在加载已报名学生详情……
</div>}>
  <EnrolList
    studentDetails={studentDetails}
    setStudentDetails={setStudentDetails}
    selectedItemId={selItemId}
    action={action}
    restoreSeats={restoreSeats}
  />
</Suspense>
```

我将 `EnrolList` 包裹在了一个 `Suspense` 组件内。这是 `Lazy` 函数包裹懒加载组件所要求的。我还添加了一个 `fallback` 属性。这样一来，如果懒加载的组件无法加载，它将显示这个回退的 `div`。在本例中，回退的 `div` 只包含一条提示信息。



### 使用 `Lazy` 和 `Suspense` 实现代码拆分

借助 `Lazy` 和 `Suspense`，我们在项目中实现了代码拆分。如果用 `npm start` 运行代码，你会发现应用的表现与之前完全相同。如果在慢速网络下运行，你会观察到在列表组件标题加载前，会先显示回退信息。要模拟慢速网络，请打开 Chrome 开发者工具，进入网络（Network）选项卡。点击“无节流”（No throttling）旁的下拉菜单，将其改为“快速 3G”（Fast 3G）。我在图 5-3 中对此进行了重点说明。

**图 5-3.** 模拟慢速网络

设置网络后，点击覆盖率中的重新加载按钮。

在覆盖率加载前，你会看到“正在加载学生详情...”的消息显示约一秒钟。这说明它在初始加载后才加载了 `EnrolList` 组件。

如果查看覆盖率，现在覆盖率选项卡下会多出两个文件。

请参见图 5-4.

![](img/index-166_1.jpg)

**图 5-4.** 代码拆分后的覆盖率

与之前的版本（图 5-2）相比，浏览器多加载了两个文件：`src_EnrolList_js.chunk.js` 和 `vendors-node_modules_fluentui-react_lib_components_DetailsList_DetailsList_js.chunk.js`。

因此，初始加载时网页加载的是不包含 `EnrolList` 组件的代码包。随后 `EnrolList` 组件及其内部的 `DetailsList` 组件以两个额外的代码块形式加载。这表明代码拆分如何帮助按块加载组件。

应用仍会像之前一样正常运行。你可以输入学生详情，列表会相应更新。在构建复杂的 React 单页应用时，代码拆分非常有用。

**注意：** 记得将网络设置从“快速 3G”重置回“无节流”。否则，在后续章节继续处理报名项目时，可能会遇到网络性能缓慢的问题。

### Props 逐层传递问题

所谓 props 逐层传递，是指将 props 从高层组件传递到低层组件。在[第 4 章](https://doi.org/10.1007/978-1-4842-8294-6_4)的报名项目中，我们沿着组件树向下传递了 props。例如，用户可以选择本科或研究生项目，我们将这个值传递给 `EnrolmentForm` 组件。这是因为在将学生详情保存到列表时，我们需要知道所选择的项目。关键问题在于：我们真的需要在 `EnrolmentForm` 组件中获取项目值吗？并不需要。在 `EnrolmentForm` 组件中，我们只是录入学生信息。我们设计这个组件就是为了数据录入。它不需要知道所选的项目。我们在 `EnrolmentForm` 组件中捕获这个值，只是为了将其传递给需要该项目值的 `EnrolList` 组件。这就好比将 props 传递给了根本不需要它们的组件。这是 props 逐层传递的主要缺点。座位管理也是如此。我们可以在 `App` 和 `EnrolList` 组件之间处理座位管理，而无需通过 `EnrolmentForm` 组件传递。

如果你的应用很复杂，想象一下它会是怎样的场景。由于组件树庞大，通过 props 逐层传递来管理应用将极其困难。通过使用一个名为 React Context 的概念，我们可以避免 props 逐层传递带来的这个问题。

Context 是 React 内置的一个 API，它提供了一种替代方案，能以更简单的方式在组件间传递数据，而无需使用 props。我们将在本章后续部分进一步了解 Context。

在本节中，我们将探讨如何修复组件交互中的缺陷。即使不使用 Context，我们也可以解决上述问题。例如，我们可以改进传递 `program` 这个 prop 的方式。为了避免 props 逐层传递的问题，我建议分析组件树，并寻找优化方法。针对报名应用，我们来看看具体如何操作。



继续上一节的内容，打开`just-react`项目。我们的目标是修改此项目，以避免现有的属性透传问题。通过让`App`组件直接将`program`传递给`EnrolList`组件，我们无需再经过`EnrolmentForm`。

为了让你能够轻松捕捉到这些变化，我们将分三步修改这三个组件的代码。

**步骤 1：** 修改`App.js`。目标是避免将`program`和`seat`信息传递给`EnrolmentForm`组件，而是将它们传递给`EnrolList`组件。

在底部，找到`EnrolmentForm`标签并将其替换为以下内容：

```
<EnrolmentForm
  setStudentDetails={setStudentDetails}
  handleItemSelection={handleItemSelection}
/>
```

**第 5 章 重新思考 React**

之前我们向`EnrolmentForm`标签传递了六个参数。现在，我们只传递两个函数：`setStudentDetails`和`handleItemSelection`作为 props。让我们回顾一下这两个函数的作用。`setStudentDetails`将输入的学员详细信息设置给状态变量`studentDetails`。`handleItemSelection`将选中的学员 ID 和选中的操作设置给各自的状态变量。

之前，我们还向`EnrolmentForm`传递了另外四个 props：`chosenProgram`、`setSelectedProgram`、`currentSeats`和`setSeats`。`chosenProgram`和`currentSeats`是所选专业及其可用名额的值。函数`setSelectedProgram`和`setSeats`是子组件可以用来设置所选专业和可用名额数量的函数 props。

我们的目标是将`program`、`seats`以及这些函数传递给`EnrolList`，而不是`EnrolmentForm`。因此，我们移除了所有这四个属性。现在我们需要将这些 props 添加到`EnrolList`标签中。

像这样更新`EnrolList`标签：

```
<EnrolList
  studentDetails={studentDetails}
  setStudentDetails={setStudentDetails}
  selectedItemId={selItemId}
  action={action}
  restoreSeats={restoreSeats}
  setUpdatedSeats={setUpdatedSeats}
  currentSeats={program === "UG" ? ugSeats : pgSeats}
  chosenProgram={program}
  setSelectedProgram={setSelectedProgram}
/>
```

所以现在，我们总共向`EnrolList`组件传递了九个 props。我们将`seats`、`program`以及两个函数 props 直接传递给了`EnrolList`组件。

**步骤 2：** 接下来，更新`EnrolmentForm.js`。目标是移除`EnrolmentForm`组件中所有对`program`和`seats`的引用。此外，当用户点击编辑时，选中学员的 ID 需要传递给`App`组件。首先，找到并更新`handleEdit`函数。将该函数替换为以下内容：

```
const handleEdit = (stId) => {
  handleInputReset(firstName, lastName, email);
  setStudentID(stId);
  setBtnValue("Update");
  props.handleItemSelection("edit", stId);
};
```

**第 5 章 重新思考 React**

让我们看一下函数中的变化。从现有代码中，我们移除了`program`参数以及对`setSelectedProgram`的调用。

**注意** 此时，你可以在 GitHub 仓库的[第 4 章部分](https://doi.org/10.1007/978-1-4842-8294-6_4)找到`just-react`项目中每个组件的最新代码。你可以通过本书的产品页面访问该仓库：[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)。

此外，我添加了`props.handleItemSelection("edit", stId)`。这与我们之前对删除操作的处理相同。现在，每次用户选择要编辑的学员时，`App`组件中的`handleItemSelection`函数都会被触发。这将更新`App`组件中状态变量`action`和`id`的值。我们已经将这些变量作为 props 传递给了`EnrolList`组件，因此`EnrolList`组件将接收到更新后的状态。

接下来，找到`handleClick`函数并将其替换为以下内容。我们稍后会讨论这些变化：

```
const handleClick = (event) => {
  handleInputReset("", "", "");
  // Student ID generation
```


```javascript
const randomKey = Math.floor(1000 + Math.random() * 9000);

let id = randomKey;

setStudentID(randomKey);

// 对于新增操作，使用 randomKey 变量；对于更新操作，使用状态变量

id = btnValue === "Enrol" ? randomKey : studentID;

props.setStudentDetails({

key: id,

fname: firstName,

lname: lastName,

email: email,

edit: <MdEdit className="actionIcon" onClick={() => handleEdit(id)} />,

delete: (

<MdDelete

className="actionIcon"

onClick={() => props.handleItemSelection("delete", id)}

/>

),

});

setBtnValue("Enrol");

event.preventDefault();
```

此前，在该函数中，我们通过 `props.setUpdatedSeats(props.currentSeats - 1)` 来设置可用座位数。我们移除了这一行，因为我们的目标是在此组件中不涉及座位相关的引用。这部分逻辑将在 `EnrolList` 组件中设置。

在该函数的先前版本中，可用座位数是通过 `props.setUpdatedSeats(props.currentSeats - 1)` 设置的。由于我们希望从 `EnrolList` 组件内部实现此功能，因此删除了这一行。

接下来，让我们移除该函数中所有对 `program` 的引用。下一个变动是，我们从 `props.setStudentDetails` 方法中移除了 `program` 属性。

此外，我们更新了 `edit` 键对应的 `handleEdit` 调用，从参数中移除了 `program`。`edit` 属性现在看起来如下所示，仅以学生 ID 作为参数：

```jsx
edit: (
  <MdEdit
    className="actionIcon"
    onClick={() => handleEdit(id)}
  />
)
```

以上就是对 `EnrolmentForm` 组件的全部改动。现在，我们已经移除了组件内部所有的 `program` 和 `seats` 引用。同时，我们也更新了 `handleEdit` 函数，使其在编辑时传递操作类型和学生 ID。

**步骤 3：** 接下来，我们需要更新 `EnrolList.js`，使其能够读取专业信息并根据编辑操作设置座位数。首先，我们需要在 `useEffect` 方法的底部添加以下两行代码：

```javascript
props.studentDetails.program = props.chosenProgram;
props.setUpdatedSeats(props.currentSeats - 1);
```

第一行代码将选中的专业设置到 `studentDetails` 对象中。`EnrolmentForm` 组件不再传递专业信息。因此，我们在此组件中根据选中的专业来设置学生的专业。在第二行代码中，调用了函数属性 `setUpdatedSeats`，根据选中的专业将座位数减少一个。当我们添加一名新学生时，座位数就减少一个。

这一操作之前是在 `EnrolmentForm` 组件的按钮点击事件中完成的。

经过上述修改，删除功能现在可以正常工作了。为了让编辑功能生效，我们需要在 `EnrolList` 组件中添加一个 `useEffect` 方法。

现有的 `useEffect` 会在 props 发生变化时触发，因为我们将整个 `props` 对象作为依赖项传递。然而，我们希望仅在 `EnrolmentForm` 组件调用 `handleEdit` 时才触发编辑操作。

`handleEdit` 会更新 App 组件中操作类型和学生 ID 的状态。

因此，我们需要创建另一个代码块，并将 `props.studentId` 或 `props.action` 作为依赖项。我们选择使用学生 ID。

所以，请在现有 `useEffect` 方法之上添加以下代码块：

```javascript
useEffect(() => {
  if (props.action === "edit") {
    const currentItem = items.filter(
      (item) => item.key === props.selectedItemId
    )[0];
    props.setSelectedProgram(currentItem.program);
  }
}, [props.selectedItemId]);
```

在这里，我们获取选中的条目，方式与删除操作类似。之后，我们调用函数属性 `setSelectedProgram`，并将当前条目的专业作为参数传递。这将使单选按钮的选中状态更新为对应的专业，并恢复座位数。此函数我们已在 `App.js` 中定义。

**注意** 若您希望随时查看完整的组件代码，请参考 GitHub 仓库 [`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)。您可以在路径 Chapter [5](https://doi.org/10.1007/978-1-4842-8294-6_5) ➤ Final chapter code ➤ just-react 下找到每个组件的代码。

![](img/index-172_1.jpg)


# 组件代码修改总结

以上就是我们在三个组件代码中所做的全部修改。总的来说，我们通过`App`组件将`id`和`action`从`EnrolmentForm`组件传递到`EnrolList`组件。`EnrolList`组件随后与`App`组件通信，以更新`program`和`seats`。`EnrolmentForm`组件不再与`program`和`seats`直接关联。

运行`npm start`并在浏览器中查看应用。添加、编辑和删除学生以及更改课程——所有这些功能都应能按预期工作。请参考图 5-5，我在其中添加了一名本科生和一名研究生，随后将研究生的课程更改为本科。

***Figure 5-5.** 正确传递 props 的方式*

# 第五章 重新思考 React

我们重新设计了应用，使其运行更佳。我们避免了`program`和`seats`这两个 props 的 props drilling 问题，同时仍然实现了所有功能。现在你可以暂时将注册项目放在一边。接下来，让我们创建一个具有多个用户视图的单页应用。

## 多视图 React 应用

在本节中，我们将创建一个具有多个视图的单页应用。最终用户会感觉它像一个多页面网站，但我们将在单个页面上实现它，无需导航到任何其他页面。我们通过状态管理来负责组件的加载和卸载。如前所述，Netflix、Airbnb、PayPal 等都是单页应用的例子。

假设你经营一家小食品店。你准备了鸡肉汉堡、素食汉堡、薯条和冰淇淋供销售。顾客只能在线下单并选择自取。顾客只能在取餐时付现金。你想开发一个 React 应用来处理销售。

在根组件（例如`App`）中，我们存储一份食品列表及其各自的剩余数量。在另一个组件（例如`Foods`）中，我们显示食品列表。

顾客可以查看此页面并点击每个项目。当用户点击任何食品项目时，用户将进入一个仅显示所选项目的项目页面。顾客可以选择数量并点击“提交订单”。我们将为这个项目页面设置另一个名为`FoodOrder`的组件。下单时，应根据顾客订购的数量减少相应食品项目的数量。

让我们使用这三个组件创建一个 React 项目。此时你的 VS Code 终端可能位于`just-react`文件夹。运行`cd..`返回上一级到根文件夹。然后运行`npx create-react-app just-food`。我们的项目名称为`just-food`。命令执行完毕后，使用“文件”➤“打开文件夹”在 VS Code 中打开项目文件夹。`src`文件夹下默认创建了`App.js`。让我们在这个`App`组件中定义食品项目及其数量。将`App.js`中的代码替换为列表 5-1 中的内容。

***Listing 5-1.** Just Food – App.js*

```javascript
import "./App.css";

import React, { useState } from "react";

const App = () => {

const [menuItems, setMenuItems] = useState([

{

id: 1,

name: "Chicken Burger",

quantity: 40,

desc: "Fried chicken burger - lettuce, tomato, cheese and

mayonnaise",

price: "24",

image: "cb.jpg",

},

{

id: 2,

name: "Veg Burger",

quantity: 30,

desc: "Plant-based burger - lettuce, tomato, vegan cheese and

mayonnaise",

price: "22",

image: "vb.jpg",

},

{

id: 3,

name: "Chips",

quantity: 50,

desc: "Potato chips fried to perfection",

price: "7",

image: "chips.jpg",

},

{

id: 4,

name: "Ice Cream",

quantity: 30,

desc: "Ice cream - Vanilla ice cream double scoop",

price: "4",

image: "ic.jpg",

},

]);

return (

<div className="App">

<h3 className="title">Just Food 在线商店</h3>

<h4 className="subTitle">菜单供应情况</h4>

<ul className="ulApp">

{menuItems.map((item) => {

return (

<li key={item.id} className="liApp">

{item.name} - {item.quantity}

</li>

);

})}

</ul>

</div>

);

};

export default App;
```

`menuItems`对象数组变量包含菜单中四种食品各自的初始数量。`setMenuItems`函数可以更新菜单项或现有项目的属性。例如，我们可以用它来设置用户下单后的项目数量。在 JSX 代码中，除了标题部分外，我们还有一个菜单元素（`<ul>`）。我添加了一个`map`函数来遍历`menuItems`数组，并为每个菜单项创建包含其名称和数量的`<li>`标签。

`id`属性作为`<li>`元素的键。此外，我们还为每个菜单项定义了描述、价格和图片。这在开发更多组件时会很有用。现在，将`App.css`中的默认代码替换为以下内容。请参考列表 5-2。

***Listing 5-2.** Just Food – App.css*

```css
.App {

font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;

text-align: left;

width: 100%;

margin-top: 30px;

position: absolute;

background: rgb(22, 61, 97);

left: 50%;

height: 630px;

width: 40%;

transform: translate(-50%, 0%);

text-align: center;

color: white;

}

.title {

color: rgba(235, 232, 51, 0.993);

font-weight: 400;

font-size: 44px;

}

.subTitle {

color: rgba(85, 191, 233, 0.993);

font-weight: 400;

font-size: 34px;

margin-bottom: 0px;

}

.ulApp {

list-style-type: none;

padding: 0;

font-size: 28px;

}

.liApp {

padding-bottom: 10px;

}

.toggleButton
{

float:left;

margin: 5px 0px 0px 5px;

align-items: center;

padding: 6px 14px;

border-radius: 8px;

border: none;

color: #fff;

background-color:#367AF6;

cursor: pointer;

}
```

现在，你在浏览器中会看到一个静态应用。请参考图 5-6。

***Figure 5-6.** 具有静态对象值的 App 组件*

如果你想添加另一个菜单项，只需在代码中的`menuItems`数组中添加它，应用就会立即反映出来。

因此，我们创建了一个组件，允许你（食品店老板）和员工查看当前的菜单供应情况。顾客无法看到这个。让我们再创建一个名为`Foods`的组件。该组件将显示所有四个项目，并附带简短描述、价格和图片。这将是顾客的主页。我们将设置一个按钮，用于在食品显示和供应显示之间切换。

在创建`Foods`组件之前，让我们准备好图片。右键点击`src`文件夹，选择“新建文件夹”。将文件夹命名为`images`。在`images`文件夹中，添加四张图片，分别命名为`cb.jpg`、`vb.jpg`、`chips.jpg`和`ic.jpg`。确保名称与`App`组件中`menuItems`对象的`image`属性名称匹配。

**注意** 你可以从我 GitHub 仓库（https://github.com/Apress/Just_React）获取我使用的图片。这些图片位于第 5 章 ➤ 食品图片下。所有四张图片均来自 unsplash.com，这些图片可免费使用。

接下来，右键点击`src`文件夹，创建一个新文件，命名为`Foods.js`。将以下代码添加到文件中。请参考列表 5-3。

***Listing 5-3.** Foods.js*

```javascript
import React, {Fragment, useState } from "react";

import "./Foods.css";

const Foods = (props) => {

return (

<Fragment>

<h4 className="foodTitle">从我们的菜单中选择</h4>

<ul className="ulFoods">

{props.foodItems.map((item) => {

return (

<li key={item.id} className="liFoods">

<img

className="foodImg"

src={require(`./images/${item.image}`)}

alt={item.name}

/>

<div className="foodItem">

<p className="foodDesc">{item.desc}</p>

<p className="foodPrice">{item.price}$</p>

</div>

</li>

);

})}

</ul>

</Fragment>

);

};

export default Foods;
```



`Foods`组件期望从父组件接收一个 prop，我们通过它来调用。此处，需要将`menuItems`从`App`组件传递到`Foods`组件。prop 的名称为`foodItems`。通过遍历`foodItems`，组件会生成食物图片、描述和价格的视图。与`App.js`类似，我们在其中使用对象属性来处理图片及其他内容。

我们将返回语句中的所有元素包裹在 React 片段（`<Fragment></Fragment>`）中。在 JSX 表达式中，如果没有容器元素，则无法保留多个子元素。因此，我们使用片段将返回函数内的所有子元素包裹起来。另外，除了使用`<Fragment></Fragment>`语法外，也可以使用`<></>`。

React 中的片段允许我们对元素进行分组，而无需将它们包裹在另一个元素（如`div`）中。在此案例中，没有必要添加新的`div`。相反，我们可以使用片段。需要注意的是，片段不会增加额外的 DOM 节点，而普通的`<div>`则肯定会。如果我们想为容器添加样式，或者容器有其他用途，可以使用`div`元素作为容器。否则就没有必要添加额外的节点，此时可以使用片段。如果在浏览器中运行应用程序，可以看到片段并没有增加额外的节点。按`F12`键，在开发者工具中查看 HTML 即可确认这一点。

要在浏览器中查看`Foods`组件，需要将其添加到`App.js`中。为此，我们先创建一个按钮，用于在食物可用性视图和食物选择视图之间切换。在真实场景中，食物的可用性通常仅对管理员用户（如店主或员工）可见。我们将在[第 9 章](https://doi.org/10.1007/978-1-4842-8294-6_9)学习身份验证时处理此问题。

**第 5 章 重新思考 React**

要导入`Foods`组件，请返回`App.js`并添加一条新的`import`语句。

同时，导入`Fragment`，因为我们需要用它来包裹 JSX 子元素：

```javascript
import React, { Fragment, useState } from "react";
import Foods from "./Foods";
```

现在，在`menuItems`变量声明下方添加一个新的状态变量，并将其初始值设为`false`：

```javascript
const [isChooseFoodPage, setIsChooseFoodPage] = useState(false);
```

接下来，按照代码清单 5-4 更新`return`语句。

***代码清单 5-4.*** 带切换功能的`App.js`返回函数

```jsx
return (
  <div className="App">
    <button className="toggleButton" onClick={() => setIsChooseFoodPage (!isChooseFoodPage)}>
      {isChooseFoodPage ? "Availability Check" : "Order Food"}
    </button>
    <h3 className="title">Just Food Online Shop</h3>
    {!isChooseFoodPage && (
      <Fragment>
        <h4 className="subTitle">Menu Availability</h4>
        <ul className="ulApp">
          {menuItems.map((item) => {
            return (
              <li key={item.id} className="liApp">
                {item.name} - {item.quantity}
              </li>
            );
          })}
        </ul>
      </Fragment>
    )}
    {isChooseFoodPage && <Foods foodItems={menuItems}></Foods>}
  </div>
);
```

**第 5 章 重新思考 React**

我们来分析一下对`return`函数所做的改动。我们在其中添加了一个按钮。

按钮的文本基于状态变量`isChooseFoodPage`。如果`isChooseFoodPage`为`true`，按钮显示"Availability Check"；否则显示"Order Food"：

```jsx
<button className="toggleButton" onClick={() => setIsChooseFoodPage (!isChooseFoodPage)}>
  {isChooseFoodPage ? "Availability Check" : "Order Food"}
</button>
```

默认情况下，`isChooseFoodPage`为`false`。因此，按钮文本默认显示"Order Food"。点击按钮时，文本会切换。我已在代码清单 5-2 的`App.css`中定义了按钮的样式。

接下来，我们在"Menu Availability"标题文本和菜单项周围添加了一个条件判断。这里的条件是：如果`isChooseFoodPage`为`false`，则显示该组件。我们将标题文本和菜单项的`<ul>`标签包裹在一个片段内。此处有一个 JSX 表达式`!isChooseFoodPage`。菜单项列表和标题文本元素都定义在该表达式内部。在 JSX 表达式中，如果没有容器，则无法保留多个子元素，因此我们添加了一个片段。

由于"Just Food Online Shop"这个标题在两种场景下都相同，我们将其保留在`!isChooseFoodPage`表达式之外。

最后一项改动是添加了`Foods`组件，并将`menuItems`作为`prop`传递给它。我们添加了一个条件来显示`Foods`组件，该条件与之前显示菜单项和可用性标题的条件相反。

如果`isChooseFoodPage`为`true`，`Foods`组件默认会被显示。如果用户点击"Order Food"按钮，按钮文本会变为"Availability Check"，此时会显示`Foods`组件。

在浏览器中查看应用之前，我们先为`Foods`组件添加一些样式。你可能已经注意到，在之前的`Foods.js`中我们导入了`Foods.css`。在相同的`src`文件夹下创建一个新文件`Foods.css`，并复制代码清单 5-5 中的内容。

***代码清单 5-5.*** `Foods.css`

```css
.foodTitle {
  color: rgba(85, 191, 233, 0.993);
  font-weight: 400;
  font-size: 34px;
  padding-bottom: 10px;
}
```

**第 5 章 重新思考 React**

```css
.ulFoods {
  list-style-type: none;
  padding: 0;
  font-size: 28px;
  height: 75%;
}

.liFoods {
  width: 100%;
  height: 18%;
  float: left;
  margin-left: 20%;
  text-align: center;
  margin-top: -3%;
  word-wrap: normal;
  margin-bottom: 5%;
  cursor: pointer;
}

.foodImg {
  width: 12%;
  height: 85%;
  float: left;
  margin-right: 10px;
}

.foodItem {
  width: 70%;
  text-align: left;
  font-size: 18px;
  height: 25%;
}

.foodDesc {
  margin: 0;
}
```

![](img/index-183_1.jpg)

**第 5 章 重新思考 React**

```css
.foodPrice {
  margin: 0;
  color: rgba(85, 191, 233, 0.993);
  font-weight: 600;
}
```

运行`npm start`并在浏览器中查看应用。默认会显示"Menu Availability"页面。点击左上角显示"Order Food"的按钮。点击后，页面会显示`Foods`组件，同时按钮文本变为"Availability Check"。现在你可以看到四个食物项，包括它们的图片、描述和价格。

详情请参见图 5-7。

***图 5-7.*** `Foods`组件

**第 5 章 重新思考 React**

每当鼠标悬停在任何一个食物项上时，会出现光标样式。我们为食物项添加了光标样式。你可以点击"Availability Check"切换回"Menu Availability"视图。

下一个任务是创建一个能够显示单个食物项的组件，以便顾客可以点餐。为了简单起见，我们允许顾客一次只点一个物品。顾客需要选择一个或多个数量，提供姓名和手机号，然后点击"Submit Order"。下单后，顾客屏幕上会显示一条消息。在后端，我们需要相应地减少库存。如果顾客想要另一个物品，他们需要从菜单可用性页面返回到"Order Food"页面（"Choose from our Menu"），再次选择物品，选择数量，提供详细信息，并下另一个单独的订单。

**注意**   假设顾客在订单准备好后会收到消息或电话。顾客可以一起领取多个订单。显然，我们的应用不处理这部分流程。

现在，我们来创建用于订购单个食物的组件，即`FoodOrder`组件。右键点击`src`文件夹，创建一个新文件，命名为`FoodOrder.js`。将以下代码复制进去。请参考代码清单 5-6，我们将在后文中详细讲解代码。

***代码清单 5-6.*** `FoodOrder.js`

```javascript
import React, { Fragment, useState } from "react";
import "./FoodOrder.css";

const FoodOrder = (props) => {
  const selectedFood = props.food;
```


好的，作为高级文档工程师和翻译员，我将严格按照您的注意事项和示例格式，将给定的英文文本翻译成中文。


```javascript
const [quantity, setQuantity] = useState(1);

const [totalAmount, setTotalAmount] = useState(selectedFood.price);

const [isOrdered, setIsOrdered] = useState(false);

const handleQuantityChange = (event) => {

setTotalAmount(selectedFood.price * event.target.value);

setQuantity(event.target.value);

};
```

# 第 5 章 重新思考 React

```javascript
const handleClick = () => {

setIsOrdered(true);

props.updateQuantity(selectedFood.id, quantity);

};

return (

<Fragment>

<h4 className="selFoodTitle">{selectedFood.name}</h4>

<img

className="selFoodImg" src={require(`./images/$
{selectedFood.image}`)}

alt={selectedFood.name}

/>

<ul className="ulFoodDetails">

<li>

<p className="selFoodDesc">{selectedFood.desc}</p>

</li>

<li>

<p className="selFoodPrice">{totalAmount}$</p>

</li>

<li className="selQuantity">

<label>数量</label>

<input

type="number"

defaultValue={1}

className="quantity"

min="1"

max="10"

onChange={handleQuantityChange}

/>

</li>

<li className="liDetails">

<label for="name"></label>

<input

type="text"

className="inputFields"

id="name"

name="name"

placeholder="您的姓名"

/>

</li>

<li>

<label for="mobile"></label>

<input

type="text"

className="inputFields"

id="mobile"

name="mobile"

placeholder="您的手机号码"

/>

</li>

<li>

<button className="btn btnOrder" onClick={handleClick}>

提交订单

</button>

<button className="btn btnReturnMenu" onClick={props.returnToMenu}> 返回菜单

</button>

</li>

{isOrdered && (

<li className="liMessage">

<label>

订单已提交！取餐时您将收到短信通知。

</label>

</li>

)}

</ul>

</Fragment>

);

};

export default FoodOrder;
```

# 第 5 章 重新思考 React

让我们先看看我们定义的 JSX。在这个组件中，我们展示了所选食物的图片、描述和价格。它期望从其父组件接收一个`selectedFood`属性。因此，这里我们期望`Foods`组件传递选中的食物项对象。`FoodOrder`组件会从该对象中检索属性，比如名称、图片等。

在它下方，有一个选择数量的选项。默认情况下，数量会是 1。

一旦用户更改了数量，价格会相应增加。为此，我们定义了两个状态变量：

```javascript
const [quantity, setQuantity] = useState(1);

const [totalAmount, setTotalAmount] = useState(selectedFood.price);
```

我们将数量初始化为 1，价格初始化为所选食物的价格。例如，如果您选择了冰淇淋，数量将和价格将分别是 1 和$4。

下一步，我们有一个`handleQuantityChange`函数。当用户更改数量输入字段时，这个函数会被调用：

```javascript
const handleQuantityChange = (event) => {

setTotalAmount(selectedFood.price * event.target.value);

setQuantity(event.target.value);

};
```

一旦顾客选择了数量，状态变量`totalAmount`就会被更新为所选数量与单价的乘积。除此之外，它还会将所选数量设置给变量`quantity`。

再次看看 JSX。在数量输入元素下方，我们有用于输入姓名和手机号码的文本输入框。这些字段没有设置任何操作，它们仅仅用于输入数据。最后，底部有两个按钮。首先，让我们检查右侧的按钮，即“返回菜单”按钮。

点击此按钮时，我们需要隐藏`FoodOrder`组件并显示`Foods`组件以便继续订购食品项。此按钮调用了回调函数`props.returnToMenu`。我们需要在`Foods`组件中定义这个函数，并将其作为属性传递。

# 第 5 章 重新思考 React

左侧的另一个按钮用于提交订单。当顾客点击它时，`handleClick`函数会被调用：

```javascript
const handleClick = () => {

setIsOrdered(true);

props.updateQuantity(selectedFood.id, quantity);

};
```

在第一行中，该函数将`IsOrdered`变量设置为`true`。我们定义了这个变量并将其初始化为`false`。如果`IsOrdered`为`true`，我们将在按钮下方显示一个标签，内容为订单已提交。为此，我们在按钮下方根据条件定义了一个标签。

在第二行中，`handleClick`调用`props.updateQuantity`，并传递两个参数：所选食品项的 ID 和所选数量。通过调用此函数，它会调用父组件`Foods`中的一个函数，以设置数量。

这意味着，在`Foods`组件中，我们需要向`FoodOrder`组件传递三个属性：选中的食品项，以及两个用于返回菜单和更新数量的函数属性。

接下来，让我们再次更新`Foods`组件以包含`FoodOrder`组件并传递所需的属性。

将`Foods`组件的代码替换为清单 5-7 中的代码。

***清单 5-7.*** Foods.js 包含选择项的功能
```javascript
import React, { Fragment, useState } from "react";

import "./Foods.css";

import FoodOrder from "./FoodOrder";

const Foods = (props) => {

const [selectedFood, setSelectedFood] = useState("");

const handleSelect = (event) => {

setSelectedFood(

props.foodItems.find((item) => {

return item.id === parseInt(event.currentTarget.dataset.id);

})

);

};
```

# 第 5 章 重新思考 React

```javascript
return (

<Fragment>

{!selectedFood && (

<Fragment>

<h4 className="foodTitle">从我们的菜单中选择</h4>

<ul className="ulFoods">

{props.foodItems.map((item) => {

return (

<li

key={item.id}

className="liFoods"

data-id={item.id}

onClick={handleSelect}

>

<img

className="foodImg"

src={require(`./images/${item.image}`)}

alt={item.name}

/>

<div className="foodItem">

<p className="foodDesc">{item.desc}</p>

<p className="foodPrice">{item.price}$</p>

</div>

</li>

);

})}

</ul>

</Fragment>

)}

{selectedFood && (

<FoodOrder

food={selectedFood}

returnToMenu={() => setSelectedFood("")}

updateQuantity={(id, quantity) => props.updateQuantity
(id, quantity)}

/>
)}

</Fragment>

);

};

export default Foods;
```

在`Foods`组件中，我们引入了一个新的状态变量`selectedFood`，它可以存储所选食品项的详细信息：

```javascript
const [selectedFood, setSelectedFood] = useState("");
```

在`return`语句中，我们将食品详情和标题包含在一个片段中。这部分仅在`selectedFood`为空时显示。这意味着当顾客选择一种食品时，我们向用户隐藏“从我们的菜单中选择”部分。

在其下方，我们添加了带有三个属性的`FoodOrder`标签。我们在顶部导入了该组件。`FoodOrder`组件仅在`selectedFood`有值时才会出现：

```javascript
<FoodOrder

food={selectedFood}

returnToMenu={() => setSelectedFood("")}

updateQuantity={(id, quantity) => props.updateQuantity
(id, quantity)}

/>
```

我们已将诸如名称、价格和图片等食品详细信息存储在`selectedFood`属性中。回调函数`returnToMenu`调用`setSelectedFood`并传入一个空参数。因此，当子组件调用`returnToMenu`函数时，`selectedFood`变量变为空。正因为如此，应用会显示“从我们的菜单中选择”部分，而不是`FoodOrder`组件。

第三个属性`updateQuantity`是一个回调函数。此函数通过`props.updateQuantity`调用`App`组件的`updateQuantity`。这意味着我们将不得不从`App`组件传递一个新的函数属性。我们稍后会完成这一步。

我们从`Foods`组件传递了所选食品项 ID 和订购数量。`Foods`组件从`FoodOrder`组件接收到相同的参数，作为此函数属性的参数。

# 第 5 章 重新思考 React

除此之外，我们还有一个新函数`handleSelect`，它在点击任何食品项时设置选中的食品。此函数从每个`<li>`标签的`onClick`事件中被调用：

```javascript
const handleSelect = (event) => {

setSelectedFood(

props.foodItems.find((item) => {

return item.id === parseInt(event.currentTarget.dataset.id);

})

);

};
```



我们将每个 `<li>` 标签的 `data-id` 定义为商品 ID。该函数遍历食品列表，并将 ID 与 `<li>` 标签的 `data-id` 进行比较。最后，它将匹配到的食品项赋值给 `selectedFood` 变量。一旦完成此操作，`FoodOrder` 组件就会加载，“Choose from our Menu” 文本消失。这是因为我们在这些区域周围设置了一个条件，使得当 `selectedFood` 有值时，`FoodOrder` 组件变为可见。

在 `App` 组件中，我们需要包含数量更新逻辑。由于我们在该组件中定义了数量，因此也需要在此处进行更新。我们只需做两处修改。首先，需要创建一个新的函数 `updateMenuItemQuantity`，并将其放置在 `return` 函数之上：

```javascript
const updateMenuItemQuantity = (id, orderQuantity) => {
  const updatedMenuItems = menuItems.map((item) => {
    if (item.id === id)
      return {
        ...item,
        quantity: item.quantity - orderQuantity,
      };
    return item;
  });
  setMenuItems(updatedMenuItems);
};
```

该函数接收 `id` 和 `orderQuantity` 两个参数。它将 `menuItems` 数组复制到 `updatedMenuItems` 变量中。然后，利用 `id` 找到被订购的菜单项，并通过减去 `orderQuantity` 来更新其数量。接着，使用 `setMenuItems` 方法将 `updatedMenuItems` 设置为 `menuItems` 变量。这样就通过减少已订购食品项的数量来更新菜单项。

现在，我们需要向 `Foods` 组件传递一个函数属性（prop），以调用上述的 `updateMenuItemQuantity` 函数。请向下滚动到底部，更新 `Foods` 组件，使其包含新的回调属性：

```jsx
<Foods
  foodItems={menuItems}
  updateQuantity={updateMenuItemQuantity}>
</Foods>
```

我们已经更新了 `Foods` 组件，以便在其子组件 `FoodOrder` 调用其函数属性 `updateQuantity` 时，能够调用 `props.updateQuantity`。

就是这样。现在，用户将能够选择食品，在新视图中查看详情，增加数量并提交订单。价格会根据数量相应增加。

提交订单后，会打印一条消息。用户可以使用“Return to Menu”按钮返回菜单。在查看浏览器效果之前，我们先添加一些样式。

创建一个新文件 `FoodOrder.css`，并从列表 5-8 复制以下 CSS 代码。我们已经将其导入到 `FoodOrder` 组件中。

***列表 5-8.*** `FoodOrder.css`

```css
.selFoodTitle {
  color: rgba(85, 191, 233, 0.993);
  font-weight: 400;
  font-size: 34px;
  margin-top: -5%;
  text-align: center;
  margin-left: 10%;
  width: 80%;
}

.selFoodImg {
  width: 40%;
  height: 30%;
  float: left;
  margin-left: 10%;
  margin-top: -5%;
}

.ulFoodDetails {
  list-style-type: none;
  padding: 0;
  width: 70%;
  margin-left: 20%;
  text-align: center;
  font-size: 18px;
  height: 25%;
}

.selFoodDesc {
  margin-top: -5%;
  margin-left: 45%;
  text-align: center;
}

.selFoodPrice {
  color: rgba(235, 232, 51, 0.993);
  font-weight: 600;
  font-size: 22px;
}

.liDetails {
  margin-top: 10px;
}

.inputFields {
  margin: 10px 0;
  font-size: 16px;
  padding: 10px;
  width: 250px;
  border: 1px solid rgb(13, 138, 65);
  border-top: none;
  border-left: none;
  border-right: none;
  background: rgb(245, 240, 240);
  color: rgb(5, 19, 66);
  outline: none;
}

.quantity {
  margin: 10px 10px;
  font-size: 16px;
  padding: 10px;
  width: 50px;
  border: 1px solid rgb(13, 138, 65);
  border-top: none;
  border-left: none;
  border-right: none;
  background: rgb(245, 240, 240);
  color: rgb(5, 19, 66);
  outline: none;
}

.btn {
  background-color: #0095ff;
  border-radius: 3px;
  box-shadow: rgba(255, 255, 255, 0.4) 0 1px 0 0 inset;
  box-sizing: border-box;
  color: #fff;
  cursor: pointer;
  display: inline-block;
  font-size: 16px;
  font-weight: 400;
  line-height: 1.15385;
  margin: 0;
  outline: none;
  padding: 8px 0.8em;
  position: relative;
  text-align: center;
  white-space: nowrap;
  margin-top: 5%;
  border: 1px solid rgba(235, 232, 51, 0.993);
}

.btnOrder {
  margin-right: 20px;
}

.btn:hover,
.btn:focus {
  background-color: #07c;
}

.btn:active {
  background-color: #0064bd;
  box-shadow: none;
}

.liMessage {
  margin-top: 10px;
  color: rgba(235, 232, 51, 0.993);
}
```




运行`npm start`在浏览器中查看应用。点击“Order Food”并选择其中一个食物项。当您选中后，食物详情会显示出来，并带有一个提交订单的选项。如果您增加数量，价格会相应增加。提交后，您将收到一条确认消息。如果您点击“Return to Menu”，所有食物项将再次可以供选择。

请参考图 5-8，图中我订购了三份冰淇淋。

![图 5-8](img/index-196_1.jpg)

CHApTeR 5 ReTHink ReACT

***图 5-8.** FoodOrder 组件（步骤：1. 输入数量；2. 输入详细信息；3. 提交订单；4. 接收消息；5. 检查可用性）*

假设我在应用上收到了一条确认消息。当我点击“Availability Check”时，我看到现在只剩 27 份冰淇淋了。请参考图 5-9。

![图 5-9](img/index-197_1.jpg)

CHApTeR 5 ReTHink ReACT

***图 5-9.** 从 FoodOrder 组件更新后的 App 组件* 数量根据相应项目的订购数量进行了更新。您可以尝试其他食物项并订购不同数量。可用性将据此更新。

应用按预期工作。但您可能已经注意到，在这个数量更新中，我们存在一个属性穿透问题。我们通过`Foods`组件发送了已订购的食物项 ID 和数量，而`Foods`组件本身完全不需要这些值。

与选课项目相比，我们这里无法通过重新设计来避免属性穿透问题。将数据从`App`组件传输到`FoodOrder`组件的唯一途径就是通过`Foods`组件。那么，我们该如何避免属性穿透问题呢？让我们来看看。

**React Context**

在选课项目中，我们通过优化组件设计解决了属性穿透问题。我们有一个`App`组件和它的两个子组件。这使我们能够重新设计，将属性直接传递给正确的组件。然而，对于 just-food 项目，第三个组件`FoodOrder`嵌套在第二个组件`Foods`内部。因此，我们无法在不通过第二个组件`Foods`传递属性的情况下，将属性从根组件`App`传递给第三个组件。

因为第二个组件不需要这些属性，所以出现了属性穿透问题。我们可以通过使用 Context 来解决这个问题。正如我们之前提到的，Context 是 React 内置的一个 API，它提供了一种在组件之间传递数据的备选且更方便的方法。

使用 Context，我们可以创建一种可供所有组件使用的全局状态。要实现 Context，我们需要三个步骤：创建一个上下文，从一个组件提供它，然后从任何需要它的其他组件消费它。

为了帮助您更好地理解，让我们借助 Context 修复 just-food 项目中的属性穿透问题。

在继续之前，让我们移除通过属性穿透实现的数量更新功能。从所有组件中删除相应的部分。转到`App.js`并删除`updateMenuItemQuantity`函数。然后向下滚动，从`<Foods>`标签中移除该属性。该标签现在应如下所示：

```jsx
<Foods foodItems={menuItems}></Foods>
```

转到`Foods.js`并从`<FoodOrder>`标签中移除`updateQuantity`属性。我们现在应该只有两个属性：

```jsx
<FoodOrder food={selectedFood} returnToMenu={() =>
setSelectedFood("")} />
```

为了更新`handleClick`函数，打开`FoodOrder.js`，并删除`props.updateQuantity`函数。`handleClick`应如下所示：

```jsx
const handleClick = () => {
  setIsOrdered(true);
};
```

我们现在已经移除了所有用于更新数量的代码。如果您现在运行应用，您会发现它在您订购项目后不会更新“菜单可用性”页面上的数量。让我们使用 Context 以更好的方式重新引入此功能。

首先，让我们创建一个上下文。转到`App.js`并在导入语句下方添加以下代码行：




`export const foodItemsContext = React.createContext();`

# 第 5 章 重新思考 React

这一步使用 `createContext` 方法创建了一个上下文对象。我们创建了上下文并将其存储在变量 `foodItemsContext` 中。我们将其导出到变量中，以便在 `FoodOrder` 组件中使用。

接下来，我们将 JSX 组件树包裹在上下文提供者中。滚动到 `return` 函数，并将整个 JSX 包裹在以下标签内：

```
<foodItemsContext.Provider value={menuItems}>

</foodItemsContext.Provider>
```

这意味着我们外层 `div` 元素及其子元素现在都包含在上述标签内。在这个上下文提供者中，我们将值设置为 `menuItems`。

因此，`menuItems` 对象现在通过此上下文提供。

最后一步是修改 `FoodOrder` 组件，使其从此处消费上下文。我们可以使用 React Hook `useContext` 来实现。在 `FoodOrder.js` 中添加以下两行代码：

```
import { useContext } from "react";
import { foodItemsContext } from "./App";
```

现在我们已经导入了 `useContext` 钩子。此外，我们还从 `App` 组件中导入了 `foodItemsContext`。我们之前在 `App` 组件中创建了 `foodItemsContext`，并在此处导入了它的引用。`useContext` 钩子使我们能够访问这个上下文。因此，声明一个变量来读取食物上下文。将其放在组件内部的 `useState` 声明旁边：

```
const menuItems = useContext(foodItemsContext);
```

现在该变量包含了由 `foodItemsContext` 提供的菜单项。接下来，按如下方式更新 `handleClick` 函数：

```
const handleClick = () => {
  setIsOrdered(true);
  menuItems.map((item) => {
    if (item.id === selectedFood.id) {
      item.quantity = item.quantity - quantity;
    }
  });
};
```

![](img/index-200_1.png)  
![](img/index-200_2.png)

# 第 5 章 重新思考 React

现在，该函数会检查 `menuItems`，并在 `id` 与已订购商品的 id 匹配时更新其数量。

现在你可以在浏览器中查看应用。尝试订购商品，你会观察到数量更新与之前完全一致，而这次无需通过 `Foods` 组件进行属性逐层传递！我们为此目的没有在 `Foods` 组件中进行任何编码。`Foods` 组件无需担心这里的数量问题，因为我们直接将上下文从 `App` 组件传递到了 `FoodOrder` 组件。当你从 `FoodOrder` 组件更新 `menuItems` 时，库存检查页面会随之更新已订购商品的数量。上下文变化（如同状态变化）会触发组件的重新渲染。上下文方案解决了属性逐层传递的问题，现在应用看起来清晰多了。

图 5-10 和 5-11 展示了我们如何在 just-food 应用中通过使用 Context 避免了属性逐层传递的问题。

**图 5-10.** 未使用 Context 的应用设计

**图 5-11.** 使用 Context 的应用设计

# 第 5 章 重新思考 React

**注意** 你可以访问 GitHub 仓库 (https://github.com/Apress/Just_React) 查看每章末尾的项目代码。实现了 Context 的 just-food 项目位于第 5 章 ➤ projects 目录下。你可以在每章结束时从 GitHub 仓库下载或克隆整个项目。克隆后，请在项目文件夹中运行 `npm install` 安装所有必需的 node 模块，然后再运行代码。

## 总结

本章的重点是以 React 的方式重新思考。我们进行了大量实践。我们从偷懒模式开始，学习了使用 `Lazy` 和 `Suspense` 进行代码分割。在编写复杂应用时，React 的代码分割功能非常有用。

接下来的讨论聚焦于 React 的一个常见问题：属性逐层传递。之后，我们回顾并重新分析了学生注册代码。在那里发现的属性逐层传递和其他一些问题，促使我们重新设计了组件。最后，我们通过消除属性逐层传递问题构建了应用。


# 在接下来的章节中，我们构建了一个名为 `just-food` 的不同应用。这个应用包含多个视图，但我们把所有内容都构建在了一个页面上。你学习了组件交互和条件渲染，还了解了 React 片段（React fragments）。

经过再次思考，我们发现了 props 逐层传递（props drilling）的问题，由于嵌套的组件结构，无法通过任何重新设计来解决。这时，另一个 React 特性——React Context 登场了。我们使用 Context 重新设计了应用，这使得我们能够绕过中间组件，直接在第一个和第三个组件之间共享状态。你还接触到了 Hook `useContext`。

我想接下来两章我们可以稍微放松一下了。我们将专注于调试和样式化 React 应用。在接下来的两章中，我会向你介绍一些有用的工具和库。更高级的 React 特性则在第 [8](https://doi.org/10.1007/978-1-4842-8294-6_8) 章和第 [9](https://doi.org/10.1007/978-1-4842-8294-6_9) 章中等着你。

我们下一章在调试 React 时再见！

## **第 6 章**

## **React：应对错误（React to Bugs）**

本章将讨论调试 React 应用的不同方法。主要内容是作为一名开发者，你应如何应对 React 应用中的错误和问题。

在本章中，我们将从 Chrome 开发者工具开始介绍，相信你们大多数人对此已经相当熟悉。如果你已经精通 Chrome 开发者工具，可以跳过这一节。接着，我们将转向我们在上一章开发的 `just-food` 应用。我们会通过制造一些错误来“破坏”这个 `just-food` 应用，然后看看 Chrome 工具如何帮助我们修复它们。

我们将讨论错误边界（Error Boundaries），并发现它们不适用于我们的函数式组件。但别担心，我们会为用户创建一个友好的错误页面。

然后，我们将探索并学习如何使用 React DevTools。你将学习如何使用“组件”（Components）选项卡，以及如何动态修改 props 和 state。接着，我们将讨论如何借助“性能分析器”（Profiler）来发现性能问题。最后，我们将讨论如何在 Visual Studio Code（VS Code）中进行调试来结束本章。你将学习如何设置断点、进行调试以及在 VS Code 中打印日志。

到本章结束时，你可能会对调试 React 应用比开发它们更兴奋。与那些代码密集的章节相比，本章将是一次轻松愉快的旅程。

### **Chrome 的应对（Chrome Reacts）**

在最初的几章中，我们介绍了 Chrome 开发者工具，这是一套随 Chrome 浏览器附带的 Web 开发者工具。这个工具具有许多强大的功能，用于调试 Web 应用。它是你查找问题（如错误、样式问题、性能问题等）的首选工具。

让我们看看现有的 `just-food` 项目，检查是否存在任何潜在的 bug 或问题。你可以运行 `npm start` 在 Chrome 浏览器中打开该应用。浏览器加载应用后，按 `F12` 打开开发者工具。如果你是第一次启动，开发者工具默认会在右侧打开。关闭底部第二个控制台，如图 6-1 中高亮所示。然后，你可以通过点击“设置”（Settings）➤“停靠到底部”（Dock to bottom）将工具定位到底部。我喜欢把它放在底部，但你可以选择任何你喜欢的位置。如果你更喜欢，甚至可以将其保持为独立窗口。请参考图 6-1。

***图 6-1.** 打开 Chrome 开发者工具*

从“元素”（Elements）选项卡中，我们可以看到浏览器将 JSX 元素渲染为了 HTML 元素。在右侧，我们将看到为每个类定义的样式。你可以调整选项卡的大小，为“元素”选项卡留出更多空间，以便查看所有元素。

你可以用鼠标拖动分隔条将其向右拉来实现这一点。请参考图 6-2。

***图 6-2.** “元素”选项卡*

你可以使用左上角的检查图标来查看每个 HTML 元素。使用检查图标，你可以从屏幕上选择一个特定的 HTML 元素。当你检查一个元素时，元素标记和样式会在开发者工具中高亮显示。

点击检查图标，然后点击应用，接着点击你想要选择的 HTML 元素。这会将元素在“元素”选项卡下高亮显示。我们可以在弹出窗口和右侧窗口中看到样式。请参考图 6-3。

***图 6-3.** 检查一个元素*

从右侧窗口中，你可以更改样式。例如，你可以将 `liApp` 类的 `padding-bottom` 改为 `25px`。你可以添加一个新样式，比如 `color:Red`。这将立即在应用中反映出来。通过这种方式，你可以检查每个 HTML 元素并在浏览器中查看更新后的样式。该样式仅在当前浏览器会话中生效，一旦刷新浏览器就会丢失。这有助于你确定应用所需的外观。当你满意后，可以返回并在 VS Code 中将更新后的样式复制到应用相应的 CSS 文件中。下面我更新了 `liApp` 类的 `padding-bottom` 和颜色。由于这个类对所有食物项通用，所以它会应用到所有项。

如果你只想给选中的项设置样式，可以通过向 `element.style` 块添加样式来实现。如果你在 `element.style` 内部添加样式，它将仅应用于选中的食物项元素，在这个例子中是鸡肉汉堡。创建一个新的 CSS 类并复制此样式，你就可以将该样式保留给选中的元素。

然后，在 JS 文件中仅对该元素应用这个 CSS 类。我在图 6-4 中高亮显示了样式如何应用于元素。

***图 6-4.** 更新样式*

你可以使用复选框选项（蓝色标记）来勾选或取消勾选单个样式。

通过这种方式，你可以检查元素并确定为每个元素所需的样式，然后在应用中更新或创建类。接下来，让我们看看第三个选项卡“源代码”（Sources）。

### **先别慌，调试先行（Don't React, Debug First）**

本节将展示如何使用开发者工具调试 React 代码。为此，我们将使用我们构建的供顾客订餐的 `Foods` 组件。点击顶部的“订餐”（Order Food）按钮，然后在结果页面中任意选择一个食物项。当你选择该项时，它会打开食物订单页面，显示所选项目的详细信息。

现在，点击开发者工具中的“源代码”选项卡。在左侧窗口中，展开 `localhost` 下的 `js` 文件夹。然后按照图 6-5 中高亮显示的树形结构向下展开，找到 `FoodOrder.js`。当你点击 `FoodOrder.js` 时，可以在中间窗口查看该文件的完整代码。只需点击 `handleChange` 和 `handleClick` 函数内第一行的行号，即可设置调试断点。现在行号已被高亮显示。此外，你还可以在右侧窗口中查看断点详情。

我在图 6-5 中高亮显示了前述所有步骤。

***图 6-5.** “源代码”*

当你更改数量时，调试器会在第 14 行暂停，也就是你之前设置断点的地方。如果你选择了鸡肉汉堡，当鼠标悬停在 `selectedFood.price` 上时，你会注意到它的值是 `24`。同样，你可以检查 `event.target.value` 的值。在顶部，你可以看到“在调试器中暂停”（paused in debugger）的消息。在该消息旁边，你可以看到两个按钮。

第一个是“恢复脚本执行”（Resume script execution）。点击它将继续执行，如果还有其他断点，则会移动到下一个断点。否则，执行将完成。



# 对 Bug 做出响应

你可以使用 `F8` 键作为替代操作。例如，当你点击脚本执行按钮时，如果当前位于前面示例中的第 14 行，它将移动到你设置了下一个断点的第 19 行。

第二种方式是单步跳过到下一行。我们可以使用 `F10` 键来代替此操作。按下 `F10`，你可以观察到蓝色线条移动到下一行。在此示例中，如果你点击单步跳过按钮（或按下 `F10`），`setTotalAmount` 将被执行，调试器将进入第 15 行。这样，你就可以检查代码每一行的即时值。这有助于你找出在出现错误或意外结果时需要修改哪一行。参考图 6-6。

***图 6-6.** 调试源码*

在调试某一行时，如果你切换到“控制台”选项卡，就可以打印出该时刻的值。例如，如果你在控制台输入 `selectedFood.price` 或 `event.target.value` 然后按回车，它将打印出该值。如果你输入 `selectedFood` 并按回车，控制台将显示 `selectedFood` 对象的值。参考图 6-7。

***图 6-7.** 在控制台中查看即时值*

我们可以通过按下 `F8` 键继续执行。当你点击“提交订单”按钮时，它将命中第 19 行的断点。你可以通过菜单项导航，检查 `map` 函数在那里的工作方式。你可以通过再次点击该行来移除断点。通过有效使用断点和控制台，你可以发现 Bug 和性能问题，并相应地更新代码。

### 控制台响应

你可以在“控制台”选项卡中查看任何错误和警告。它还会以红色显示详细的错误信息，包括行号和其他细节。此外，你可以通过向代码中添加日志记录，将任何结果记录到控制台中。让我们通过一个示例来看看这些是如何工作的。

在 `FoodOrder.js` 中，向 `handleQuantityChange` 函数添加以下几行代码：
- `console.log(`The price of the selected food is ${selectedFood.price}`);`
- `console.table(selectedFood);`
- `console.log(`The total price is ${selectedFood.price* event.target.value}`);`

在第一行中，我们将 `selectedFood.price` 记录到控制台。在第二行中，我们以表格格式记录 `selectedFood` 对象。在浏览器中查看应用，并打开开发者工具中的“控制台”选项卡。选择“订餐”，选择一个食物项，然后增加数量。现在，控制台将显示价格、食物详情以及总价。它会以表格格式显示食物详情。我们可以在右侧找到行号和文件名。如果你点击行号，它将带你跳转到代码文件。

图 6-8 突出了这些细节。

***图 6-8.** 记录到控制台*

现在，你可以从代码中移除这些控制台日志。接下来，让我们创建一个错误，并检查控制台如何显示它。

转到 `FoodOrder.js`，并在 `FoodOrder.js` 中给 `handleQuantityChange` 调用加上括号。为此，按如下方式更新数量的 `<li>` 标签：

```
<li className="selQuantity">
  <label>数量</label>
  <input
    type="number"
    defaultValue={1}
    className="quantity"
    min="1"
    max="10"
    onChange={handleQuantityChange()}
  />
</li>
```

我仅给 `handleQuantityChange` 方法添加了括号。在浏览器中打开应用，保持开发者工具打开，从顶部选择“订餐”按钮，然后选择一个项目。你将立即在控制台中发现几个错误。所选项目将无法加载。参考图 6-9。

***图 6-9.** 控制台错误*

除了细节之外，该错误还提供了如何追踪它的思路。此外，你可以在右侧找到文件名和代码行。如果你检查该错误，你会发现 `handleQuantityChange` 函数在你更新数量之前就被调用了。并且它没有找到事件的任何值，因此抛出了错误“无法读取未定义的属性（读取 'target'）”。

当你给函数调用加上括号时，它实际上会执行该函数，并尝试将其结果赋值给 `onChange` 调用。这不是我们想要的。我们希望向 `onChange` 属性添加一个对函数的引用，这样当我们更改数量时，该函数就会被调用。我们可以通过以下两种方法之一来实现这一点：

1. `onChange={handleQuantityChange}` – 这里事件是默认传递的。
2. `onChange={(event)=> handleQuantityChange(event)}` – 如果我们使用这样的箭头函数，我们需要显式传递一个事件。

因此，这是包含函数调用引用的两种方式。当我们执行 `onChange={handleQuantityChange()}` 时，它实际上是调用函数本身，而不是引用它。这会立即抛出错误。

以上是一个示例，说明我们如何从控制台检测错误并使用它来解决问题。现在，在你恢复代码并修复错误之前，让我们在发生错误时向用户显示一个备用界面。

正如你可以从图 6-9 中观察到的，浏览器在第二个错误中给了我们一个建议，建议我们考虑添加一个错误边界。这实际上是一个很棒的建议，但让我们看看是否能在下一节中实现它。

## 对错误做出响应

错误边界是帮助我们捕获错误并向用户显示不同用户界面的组件。通过这样做，我们可以避免应用崩溃，并向用户显示一个用户友好的界面。但是，我们不能在函数式组件中使用错误边界。我们使用函数式组件构建了 just-food 应用。本书的重点是使用函数式组件和 Hooks 构建应用。

让我们使用 JavaScript 的 `try-catch` 块方法，并向其中插入一些状态行为。我们也可以用它来处理错误处理。

在 just-food 项目中创建一个新组件。右键单击 `src` ➤ 新建文件，并将其命名为 `ErrorFunctionalBoundary.js`。将清单 6-1 复制到该文件中。

***清单 6-1.*** `ErrorFunctionalBoundary.js`

```
const ErrorFunctionalBoundary = () => {
  return <h1 align="center" >我们很快回来！请稍后再查看</h1>;
};

export default ErrorFunctionalBoundary;
```

该组件返回一个带有用户友好信息的标题。当然，我们可以添加图片并使其样式更好。现在我们保持简单。接下来，将以下语句添加到 `FoodOrder.js` 中，以导入 `ErrorFunctionalBoundary`：

```
import ErrorFunctionalBoundary from "./ErrorFunctionalBoundary";
```

创建一个新的状态变量，并将其初始化为 `false` 值：

```
const [isErrorCatched, setIsErrorCatched] = useState(false);
```

在 `handleQuantityChange` 函数中加入一个 `try-catch` 块，如下所示：

```
const handleQuantityChange = (event) => {
  try {
    setTotalAmount(selectedFood.price * event.target.value);
    setQuantity(event.target.value);
  }
  catch {
    setIsErrorCatched(true);
  }
};
```

每当发生错误时，它都会将状态变量 `isErrorCatched` 设置为 `true`。

下一步是在 `return` 函数中添加 `ErrorFunctionalBoundary` 组件。同时，将其包裹在一个条件中，使其仅在 `isErrorCatched` 为 `true` 时显示：

```
{isErrorCatched && <ErrorFunctionalBoundary />}
```

类似地，为现有的 JSX 元素添加一个 Fragment，并将其包裹在一个条件中，以便我们仅在 `isErrorCatched` 为 `false` 时显示它。请参考清单 6-2 了解更新后的 `FoodOrder.js` 的 `return` 函数。

***清单 6-2.*** 返回函数 – `FoodOrder.js`

```
return (
  <Fragment>
    {!isErrorCatched && (
      <Fragment>
```


```html
<h4 className="selFoodTitle">{selectedFood.name}</h4>

<img
  className="selFoodImg"
  src={require(`./images/${selectedFood.image}`)}
  alt={selectedFood.name}
/>

<ul className="ulFoodDetails">
  <li>
    <p className="selFoodDesc">{selectedFood.desc}</p>
  </li>
  <li>
    <p className="selFoodPrice">{totalAmount}$</p>
  </li>
  <li className="selQuantity">
    <label>数量</label>
    <input
      type="number"
      defaultValue={1}
      className="quantity"
      min="1"
      max="10"
      onChange={handleQuantityChange()}
    />
  </li>
  <li className="liDetails">
    <input
      type="text"
      className="inputFields"
      id="name"
      name="name"
      placeholder="您的姓名"
    />
  </li>
  <li>
    第 6 章 reaCt to Bugs
    <input
      type="text"
      className="inputFields"
      id="mobile"
      name="mobile"
      placeholder="您的手机号码"
    />
  </li>
  <li>
    <button className="btn btnOrder" onClick={handleClick}>
      提交订单
    </button>
    <button
      className="btn btnReturnMenu"
      onClick={props.returnToMenu}
    >
      返回菜单
    </button>
  </li>
  {isOrdered && (
    <li className="liMessage">
      <label>
        订单已提交！准备就绪后，您将收到一条短信通知。
      </label>
    </li>
  )}
</ul>

{isErrorCatched && <ErrorFunctionalBoundary />}

![](img/index-215_1.jpg)

## 第 6 章 reaCt to Bugs

**注意**：包含 `ErrorFunctionalBoundary` 组件实现的 `just-food` 项目位于 GitHub [仓库 (https://github.com/Apress/Just_React)](https://github.com/Apress/Just_React) 的第 [6](https://doi.org/10.1007/978-1-4842-8294-6_6) 章 ➤ 项目文件夹中。

现在，在浏览器中打开该应用。点击并选择一个食品项。您将看到我们在错误边界中设置的消息。参见图 6-10。

***图 6-10.** 错误处理*

由于我们在应用中处理了这个错误，您将不再在控制台中看到这个特定的错误。在开发过程中，如果您想查看控制台错误，可以随时注释掉 `try-catch` 部分。构建完成后，您可以再次启用它。

作为最佳实践，在所有其他组件中包含 `ErrorFunctionalBoundary` 组件。然后，使用 `try-catch` 块来捕获错误并设置状态。希望在将来，随着新的 React 版本，会有更好的错误处理方法。

不要忘记将您的 `onChange` 函数恢复到可用的版本。并确保应用现在像以前一样正常工作：

`onChange={handleQuantityChange()}`

![](img/index-216_1.jpg)

## 第 6 章 reaCt to Bugs

### React 开发者工具

React 开发者工具是 Chrome DevTools 的一个扩展。它为调试提供了更好的组件树视图，以及检查和编辑 props 和 state 的能力。使用我们的 `just-food` 应用，我们将了解其工作原理。

我们首先需要安装该扩展。在 Chrome 浏览器中搜索 `React Developer Tools` 并点击第一个链接。这将打开 React 开发者工具页面。点击“添加至 Chrome”。将出现一个弹窗。点击“添加扩展程序”。参见图 e 6-11。

***图 6-11.** 添加 React 开发者工具扩展*

现在，打开应用并按 F12 键，您会看到另外两个标签页：组件和性能分析器。如果没有看到，请重启浏览器。

在应用中点击选择一个食品项。我们可以从 DevTools 的“组件”标签页查看组件树、props、Hooks 等。参见图 6-12。

![](img/index-217_1.png)

## 第 6 章 reaCt to Bugs

***图 6-12.** React DevTools – 组件*

您可以查看所选组件的所有 props。展开它以查看详细信息。如果您编辑这些值，更改将立即在浏览器中更新。

Hooks 部分显示了所选组件的上下文和所有状态变量。您可以更改状态并观察会发生什么。如果您点击第三个状态（在图 6-12 中）的复选框，消息 `Order Submitted` 将会出现，这是因为它将 `isOrdered` 变量设置为 `true`。勾选第四个状态变量的复选框后，应用会显示 `ErrorFunctionalBoundary` 组件，因为此时 `isErrorCatched` 为 `true`。您会注意到消息 `We'll be back shortly`。这样，您就可以在浏览器中测试组件的行为。这让开发变得非常容易。

您也可以从左侧窗格的组件树中选择其他组件。您可以从浏览器中读取和更新 props 和 state。

我们可以使用 Profiler（性能分析器）来测量应用的性能。让我用一个例子来说明。要使用 Profiler，刷新应用，点击“Profiler”标签页，然后点击“记录”按钮。参见图 e 6-13。

![](img/index-218_1.jpg)
![](img/index-218_2.jpg)

## 第 6 章 reaCt to Bugs

***图 6-13.** React DevTools – 开始性能分析*

开始性能分析后，在应用中点击以订购一个食品项。例如，我选择了数量为 4 的 Chips 并下单。下单后，停止性能分析。参见图 6-14。

***图 6-14.** React DevTools – 停止性能分析*

停止性能分析过程后，我们可以在“Flamegraph”标签页中看到一些数据。停止性能分析后点击“Flamegraph”标签页。参见图 e 6-15。让我们解读这些信息并了解更多关于性能分析的知识。

![](img/index-219_1.jpg)
![](img/index-219_2.jpg)

## 第 6 章 reaCt to Bugs

***图 6-15.** React DevTools – 性能分析数据*

React 有两个方面：渲染（renders）和提交（commits）。渲染决定了需要对 DOM 进行哪些更改。React 调用渲染并将结果与前一次渲染进行比较。比较之后，React 决定哪些更改应应用于 DOM，然后应用这些更改。这被称为一次提交（commit）。

图 e 6-15 显示了六次提交。这些在右侧以条形图的形式显示。

默认情况下，它会选中第一次提交。我们可以点击每个条形图来逐一查看所有提交。

还有一个火焰图（Flamegraph）。火焰图显示了应用在给定提交时的当前状态。条形图的宽度显示了渲染一个组件及其子组件所花费的时间。颜色也显示相同的信息，但针对的是选中的提交。黄色表示耗时较多，蓝色表示耗时较少，灰色表示在此次提交中没有渲染。例如，如果您点击提交 2，您只能看到 `Foods` 和 `FoodOrder` 组件被渲染了。`Foods` 更快，而 `FoodOrder` 耗时更多。

详细信息请参见图 6-16。

***图 6-16.** React DevTools – 提交*

右侧窗口显示了特定提交的总渲染和提交时间。此外，如果您点击“Ranked”标签页，您可以看到组件按顺序排列，`FoodOrder` 位于顶部，因为它在提交 2 中渲染耗时最长。“Ranked”标签页显示特定于某次提交的数据。参见图 6-17。

![](img/index-220_1.jpg)
![](img/index-220_2.jpg)

## 第 6 章 reaCt to Bugs

***图 6-17.** React DevTools – 排名*

当您的应用很大，并且只想查看那些提交耗时较长的提交时，您可以使用设置中的“筛选提交”选项。参见图 e 6-18。

***图 6-18.** React DevTools – 提交筛选*

尽管我们已经讨论了很多，但 React Profiler 的功能并不仅限于此。随着您在 React 方面经验越来越丰富，还有很多东西值得探索。但就目前而言，关于 Profiler 在高级 React 开发方面的内容，我们已经覆盖了相当多的信息。
```


# 调试 React 应用

以上是关于强大且令人印象深刻的 React 开发者工具的全部内容。在下一节中，我们将转向 VS Code，在那里进行一些内置调试，让开发者的工作更轻松、更精彩！

## VS Code 内部的 React 调试

我在第一节中展示了如何使用 Chrome 开发者工具调试 React 应用。

有时使用 VS Code 调试会不会更方便？是的，VS Code 中有内置的调试功能，我们将使用它们来调试我们的 `just-food` 应用。

第一步是点击 VS Code 中的“运行和调试”部分。接下来，点击“创建 `launch.json` 文件”。参考图 6-19。`launch.json` 是配置调试器的地方。

![图 6-19 插图 1](img/index-221_1.jpg)
![图 6-19 插图 2](img/index-221_2.jpg)

**图 6-19.** 创建 `launch.json`

从出现的列表中选择 `Chrome`。更多信息请参考图 6-20。

**图 6-20.** 为调试器选择环境

它将创建包含一些默认内容的文件。类型是 `pwa-chrome`。这标识了 Chrome 浏览器的调试器。我们唯一需要做的更改是将端口改为 `3000`，这是我们正在使用的本地主机端口。代码清单 6-3 显示了您的最终 `launch.json` 应该是什么样子。

**代码清单 6-3.** `launch.json`

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "type": "pwa-chrome",
      "request": "launch",
      "name": "Launch Chrome against localhost",
      "url": "http://localhost:3000",
      "webRoot": "${workspaceFolder}"
    }
  ]
}
```

我们现在可以像在 Chrome 中一样进行调试。转到 `FoodOrder.js`，点击与 `handleQuantityChange` 函数中第一行对应的行号。这将在此处设置一个断点。确保 `npm start` 正在运行。现在，按 `F5` 开始调试。浏览器将打开应用。点击并选择一个食品项目。当您增加项目数量时，它将命中 VS Code 中 `FoodOrder.js` 的断点。您可以像在 Chrome 调试中一样查看时间点的值。参考图 6-21。

![图 6-21 插图](img/index-223_1.jpg)

**图 6-21.** 在 VS Code 中调试

在顶部栏中，您会找到用于单步执行代码、重新启动、停止等的按钮。在底部，我们有一个调试控制台。您可以在箭头指向的位置执行 `console` 日志，它将出现在控制台中。

`Watch` 选项位于屏幕左侧。使用 `Watch`，您可以观察变量和表达式的实时值。当您选择一个项目时，我们可以看到 `selectedFood` 对象的值，并查看当浏览器加载所选项目时它如何变化。

为了说明这一点，在 `Foods.js` 的 `handleSelect` 函数内部设置一个断点。

然后点击 `F5` 进行调试。然后，转到 `Watch` 部分。点击 `+` 在此添加一个变量。

输入 `selectedFood` 并按回车键。然后，切换到浏览器，点击主页上的“订购食品”按钮，并选择一个食品项目。然后，它到达断点，您会观察到此时 `selectedFood` 是 `undefined`。参考图 6-22。

![图 6-22 插图 1](img/index-224_1.jpg)
![图 6-22 插图 2](img/index-224_2.jpg)

**图 6-22.** 使用 `Watch`

按 `F8` 继续调试，现在它将在浏览器中打开食品项目页面。现在，尝试增加数量，它将命中 `FoodOrder.js` 的断点。

现在，您可以在 `Watch` 部分查看 `selectedFood` 的当前值。参考图 6-23 示例。

**图 6-23.** `Watch` 求值

这样，您就可以观察时间点的变量值，而无需每次都输入到控制台并检查。

**注意** 您可以访问 GitHub 仓库查看最终章节项目代码（[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)）。此外，本章的所有代码清单都位于 `Chapter 6` ➤ `Listings` 路径下。您也可以从 GitHub 仓库在每个章节结束时下载或克隆整个项目。克隆后，请从项目文件夹运行 `npm install` 以安装所有必需的 `node` 模块，然后再运行代码。

## 总结

在本章中，我们讨论了错误捕获以及调试应用的不同方法。我们首先学习了 Chrome 开发者工具。我们讨论了该工具的不同选项卡，以及如何使用这个不可思议的工具轻松调试应用。在下一节中，我们设计了一种捕获错误并向用户显示友好错误界面的方法。我们为应用中的函数式组件创建了一个自定义的错误边界组件。

接着，我们讨论了 React 开发者工具。我们讨论了 `Components` 选项卡，以及如何使用它在浏览器中实时更改属性和状态。然后，我们讨论了性能分析。性能分析是衡量 React 应用性能的绝佳方式。

最后但同样重要的是，我们讨论了 VS Code 的调试功能。您学习了如何在不离开轻量但功能强大的 VS Code 的情况下进行调试。

在下一章中，我将向您介绍样式化 React 组件的不同方法。我们也将练习一些基本的层叠样式表（CSS）。在第 8 章和第 9 章中，我们将继续探索更高级的 React 概念，例如 Hooks、React 中的身份验证、Redux 等。

# 第 7 章 React 中的样式

到目前为止，我们已经学习了 JavaScript、React、调试等知识。您学会了如何创建包含多个组件的应用以及如何管理状态和属性。

在构建应用时，我们添加了一些样式。但是，我们从未深入讨论过样式。在本章中，我们将讨论样式化组件的不同方法及其优缺点。我还将向您介绍一些工具，这些工具可以帮助您为 React 应用选择样式。

层叠样式表（CSS）是任何应用的重要组成部分。没有 CSS，我们无法创建一个美观的 React 应用。确保您的应用外观良好，不仅仅是过得去，而是要看起来很出色，这一点至关重要。一个功能超强的应用如果外观丑陋，那也毫无意义。

让我们在本章中检查一些基本的样式概念。样式化 React 应用的方法有很多种。本章不会指导您如何使用 CSS 来样式化您的 React 应用。相反，它为您概述了呈现应用的不同方法和最佳实践。

我们将讨论 CSS-in-JS 模式，该模式将样式放置在 JavaScript（JS）自身中。

在讨论过程中，我们将检查 `just-food` 项目的一个组件元素。我们将学习如何在我们的 React 组件中使用 `styled-components`，然后进一步探索 CSS 以及如何在我们的应用中使用它们。

接下来，我们将讨论 CSS 的缺点以及如何克服这些缺点。

最后，我们将介绍 Sassy CSS（SCSS）。我们将介绍 SCSS 带来的高级特性。

您将学习 CSS 模块，以及它们如何解决普通 CSS 面临的全局作用域问题。然后，将通过项目 `just-food` 的示例来说明这一点。我们将使用 CSS 模块更新应用的样式。我们将讨论一些有用的工具，这些工具可以帮助改善您开发和设计 React 应用的方式。最后但同样重要的是，我们将探索如何使您的应用对移动设备友好，并向您介绍一个新的 React Hook。

在本章结束时，您将了解样式化 React 应用的不同方法以及需要做出的选择。

© Hari Narayn 2022，H. Narayn，《Just React!》，[`doi.org/10.1007/978-1-4842-8294-6_7`](https://doi.org/10.1007/978-1-4842-8294-6_7#DOI)

## CSS-in-JS



## CSS-in-JS

`CSS-in-JS`是一种方法，我们在 JS 中创建 CSS 并将其定义在 JS 文件本身中，而不是使用外部 CSS 文件。这种方法可能对性能产生较大影响，并且看起来不够整洁。随着我们深入本节内容，你将了解为什么会这样。

然而，这种方法提供了一个优势：它允许你在 JS 中定义样式时使用表达式。此外，它还可以作为一种便捷的方式，用于快速测试或类似目的。

**注意：** 在“CSS-in-JS”和“Styled Components”这两节中修改`App.js`之前，请先备份`App.js`。当我们开始“CSS”章节时，可以恢复此文件。`CSS-in-JS`和`Styled Components`的文件位于 GitHub 仓库第 7 章章节下的单独文件夹中（[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)）。

让我们以`just-food`项目中的顶部按钮为例。我们使用该按钮在“Order Food”和“Menu Availability”部分之间切换。该按钮使用了一个名为`toggle button`的类。当我们使用内联样式时，不需要那个类。

相反，我们可以直接在 JS 文件中引用样式。

在 React 中，有两种实现`CSS-in-JS`模式样式的方法。第一种是应用内联样式。请看下面的代码。我移除了`className toggleButton`，并直接内联应用了样式：

```
<button
  style={{ float: 'left', marginTop: '5px', marginLeft: '3px', alignItems:
  'center', paddingTop:'6px', paddingRight: '14px', borderRadius: 8,
  border: 'none', color: '#fff', backgroundColor: 'red', cursor:
  'pointer' }}
  onClick={() => setIsChooseFoodPage(!isChooseFoodPage)}
>{isChooseFoodPage ? "Availability Check" : "Order Food"}</button>
```

当你内联应用样式时，属性名称必须使用驼峰命名法。例如，在 CSS 类中我们使用属性`background-color`，但在这里，我们使用了`backgroundColor`。

`CSS-in-JS`的第二种方式是将这些样式提取到一个`const`变量中，然后将其应用到特定元素上。在`App.js`的`return`函数正上方声明以下变量。样式是相同的，只是我们将背景颜色从红色改为绿色，以区分变化：

```
const toggleButtonStyles = {
  float: "left",
  marginTop: "5px",
  marginLeft: "3px",
  alignItems: "center",
  paddingTop: "7px",
  paddingRight: "14px",
  borderRadius: 8,
  border: "none",
  color: "#fff",
  backgroundColor: "green",
  cursor: "pointer",
};
```

之后，将变量名赋给元素，如下所示：

```
<button
  style={toggleButtonStyles}
  onClick={() => setIsChooseFoodPage(!isChooseFoodPage)}>
  {isChooseFoodPage ? "Availability Check" : "Order Food"}
</button>
```

如果现在在浏览器中查看应用程序，你应该看到相同的外观。唯一的区别是按钮的背景颜色，这是我们故意修改的。我们只是将样式改为`CSS-in-JS`，而不是使用 CSS 类。

### Styled Components

`Styled Components`是一个专门为样式化 React 应用而构建的库。它基于`CSS-in-JS`构建。因此，它本质上是一种使用`CSS-in-JS`类型样式的工具。其语法有些复杂。让我们通过使用一个样式化组件来替换之前的`CSS-in-JS`代码。

通过运行`npm install styled-components`来安装`Styled Components`。成功安装后，将以下导入语句添加到`App.js`中：

```
import styled from "styled-components";
```

不是使用`toggleButtonStyles`变量，而是添加以下变量：

```
const StyledtoggleButton = styled.button`
  float: left;
  margin: 5px 0px 0px 3px;
  align-items: center;
  padding: 6px 14px;
  border-radius: 8px;
  border: none;
  color: #fff;
  background-color: #367af6;
  cursor: pointer;
`;
```

它使用与 CSS 文件中类相同的结构。唯一的区别是需要一个前缀`styled`。此外，我们需要指定要跟随的元素类型。例如，对于按钮，我们添加前缀`styled.button`；对于`div`，我们会添加`styled.div`。

接下来，将按钮元素更改为样式化组件`StyledtoggleButton`：

```
<StyledtoggleButton
  onClick={() => setIsChooseFoodPage(!isChooseFoodPage)}>
  {isChooseFoodPage ? "Availability Check" : "Order Food"}
</StyledtoggleButton>
```

运行`npm start`之后，检查应用程序是否与之前看起来相同。如果使用`F12`键检查，你会注意到它随机生成了按钮的类名。

这是因为样式化组件生成唯一的类名。

与普通的`CSS-in-JS`相比，`Styled Components`的优点是我们可以轻松地重用它们，因为它们创建了基于组件的样式。此外，类名将是唯一的，这将避免全局作用域问题。我们将在下一节讨论全局作用域问题。

另外，你可以以 CSS 格式提供样式，而不是为每个属性添加驼峰命名样式。例如，你可以直接使用 CSS 属性`background-color`本身，而不是使用`backgroundColor`。

现在，将`App.js`恢复到本节开始之前的状态。让我们继续下一节。

# CSS

CSS 描述了元素应如何在浏览器中显示。以我们的`just-food`应用为例。我们是如何样式化这个应用的？我们使用了 CSS。让我以`App`组件为例进行演示。

如果你打开`just-food`项目并打开`App.js`，你会看到`ulApp`类被分配给了`<ul>`标签。我们在`App.css`中定义了`ulApp`类，并且已经将其导入到`App.js`中。我们使用`className`属性将其分配给了`<ul>`标签。

因此，使用 CSS 文件添加样式需要三个步骤。

**步骤 1：** 创建一个 CSS 文件并在其中定义类。在我们的`App`组件中，我们已经创建了`App.css`并按如下方式定义了`ulApp`类：

```
.ulApp {
  list-style-type: none;
  padding: 0;
  font-size: 28px;
}
```

**步骤 2：** 将 CSS 文件添加到组件文件（`.js`）中。我们通过使用导入语句来实现这一点：

```
import "./App.css";
```

**步骤 3：** 使用`className`属性将类分配给元素：

```
<ul className="ulApp">
```

这样，我们就可以在`App.css`中为`App`组件定义所有类，并根据需要分配给任何元素。如果需要，我们可以为不同的组件创建不同的 CSS 类。

我们在整本书中都使用这种模型，因为它使用简单且易于理解，特别是对于小型应用。对于较大的应用，存在一些缺点，包括 CSS 文件可能变得很大，以后难以维护或清理。此外，为每个元素命名类将具有挑战性。

![](img/index-231_1.jpg)

在编写 CSS 类时必须极其谨慎，否则可能由于 CSS 的全局特性而导致问题。CSS 会全局应用于常见的标记元素。例如，假设你在 CSS 类中为`h1`元素添加了一个新颜色，如下所示：

```
h1
{
  color: Blue
}
```

这将把应用中所有的`h1`标题设置为蓝色。这表明如果我们不加以注意，CSS 的全局特性可能很危险。然而，CSS 的全局特性也是它最大的优势之一。CSS 的全局作用域为网站和应用提供了一致性。

想象一下，你有大约 10 到 20 个 CSS 文件。在命名类时，你必须考虑是否在另一个 CSS 文件中使用了相同的名称。如果使用了，可能会覆盖另一个元素的样式。在大型应用中，追踪这些定义极其困难。

我将以`just-food`应用中的一个例子来解释这一点。我们将在`App.css`和`FoodOrder.css`中使用相同的类名。



# 在应用更改之前，运行 `npm start` 并在浏览器中查看应用。浏览应用并选择一个食品项。效果应如图 7-1 所示。

***图 7-1.** 不同的类名*

## 第 7 章 以样式做出反应

“鸡肉汉堡”标题按预期显示在顶部。我们在 `FoodOrder.css` 中为其定义了一个类 `selFoodTitle`。同时，按下 F12 在开发者工具中检查该类及其样式。

现在，如果你查看 `App.js`，可以看到我们在其中为 `h4` 元素应用了一个 `subTitle` 类：

```html
<h4 className="subTitle"> 菜单可用性</h4>
```

考虑这样一个场景：你忘记在 `App.css` 中已经存在一个名为 `subTitle` 的类，并在 `FoodOrder.css` 中使用了相同的类名。

在 `FoodOrder.css` 中，将类 `selFoodTitle` 重命名为 `subTitle`：

```css
.subTitle {
    color: rgba(85, 191, 233, 0.993);
    font-weight: 400;
    font-size: 34px;
    margin-top: -5%;
    text-align: center;
    margin-left: 10%;
    width: 80%;
}
```

将 `FoodOrder.js` 中的 `h4` 标题更新为以下内容，以反映新的类名：

```html
<h4 className="subTitle">{selectedFood.name}</h4>
```

现在，在浏览器中查看应用并选择一个食品项。我再次选择了“鸡肉汉堡”。你会注意到“鸡肉汉堡”标题移到了图片上方并位于其顶部。请参考图 7-2。

![](img/index-233_1.jpg)

***图 7-2.** 相同类名导致的全局作用域问题*

在此，两个 `subTitle` 类都应用于“鸡肉汉堡”标题。由于 `App` 组件是父组件，其 CSS 文件显然会加载到子组件中。从技术上讲，`Foods` 组件内嵌在 `App` 组件中。

因此，`Foods` 组件同时加载了两个类并应用了混合样式。这不是我们想要的结果。这就是 CSS 的全局作用域问题。我们在命名类时需要小心谨慎；它们不能与之前定义过的类名相同。这可能是使用 CSS 进行样式设计的主要缺点之一。

另一个需要注意的因素是，除非我们另行指定，否则子元素将始终继承其父元素类的样式。例如，在 `App` 组件中，`li` 元素从 `ul` 的类（`ulApp`）继承了内边距和字体大小。因此有必要为 `li` 元素定义 `liApp` 类，并提供 `padding-bottom` 来覆盖父元素在该处的样式。

本节的目的是向你介绍 CSS。我们还概述了一些在使用 CSS 进行样式设计时可能遇到的问题。接下来，在讨论 CSS 模块之前，我们先来谈谈 SCSS。

### 活泼的 CSS (SCSS)

活泼的 CSS（SCSS）是另一种为 React 组件设置样式的途径。SCSS 指的是一种名为“语法上很棒的样式表（SASS）”语言的现代语法。SASS 是一种会被编译成 CSS 的语言。它是一种基于 CSS 构建的语言。除了拥有 CSS 的所有特性之外，SCSS 还有一些额外的功能。

让我们通过在 `justfood` 应用中创建并使用一个 SCSS 文件来了解这些功能如何工作。首先，你需要安装 `node-sass` 库。在终端中运行以下命令：

```bash
npm install node-sass
```

完成后，右键单击 `src` 文件夹，然后创建一个新文件，并将其命名为 `App.scss`。一旦你重命名它，该文件名将在资源管理器中更新，并带有一个粉色图标。将清单 7-1 中的以下代码复制到该文件中。我们将在后续内容中深入探讨。

***清单 7-1.*** `App.scss`

```scss
$fullwidth: 100;
$colorAqua: rgba(85, 191, 233, 0.993);
$colorYellow: rgba(235, 232, 51, 0.993);
$colorBlue: rgb(22, 61, 97);
$colorChooseButton: purple;

.App {
    font-family: "Segoe UI", Tahoma, Geneva, Verdana, sans-serif;
    text-align: left;
    width: ($fullwidth*2/5)*1%;
    margin-top: 30px;
    position: absolute;
    background: $colorBlue;
    left: ($fullwidth/2)*1%;
    height: 630px;
    transform: translate(-50%, 0%);
    text-align: center;
    color: white;
}

.title {
    color: $colorYellow;
    font-weight: 400;
    font-size: 44px;
}

h4 {
    color: $colorAqua;
    font-weight: 400;
    font-size: 34px;
    margin-bottom: 0px;
}

.ulApp {
    list-style-type: none;
    padding: 0;
    font-size: 28px;
}
```



```css
.liApp {
  padding-bottom: 10px;
}

div {
  button {
    float: left;
    margin: 5px 0px 0px 3px;
    align-items: center;
    padding: 6px 14px;
    border-radius: 8px;
    border: none;
    color: #fff;
    background-color: $colorChooseButton;
    cursor: pointer;
  }
}
```

将 `App.js` 中的导入语句从 `import "./App.css"` 修改为 `import "./App.scss"`。这样我们就不再导入 CSS 文件，而是使用 SCSS 文件。运行 `npm start` 并在浏览器中查看应用。你会发现应用界面没有任何区别，唯一的不同是“点餐”按钮的背景色从之前的浅蓝色变成了紫色。我们特意更改了颜色以突出显示我们已做出改动。与 CSS 文件不同，这里我们使用了变量定义。我们可以在顶部定义一些变量，然后在类定义中使用这些变量。

## 第 7 章 样式变革

这对我们的应用来说可能并非必要，但在许多大型应用中却非常有用：

```scss
$fullwidth: 100;
$colorAqua: rgba(85, 191, 233, 0.993);
$colorYellow: rgba(235, 232, 51, 0.993);
$colorBlue: rgb(22, 61, 97);
$colorChooseButton: purple;
```

你可能还会注意到，我们使用嵌套类定义了顶部的按钮样式。这条规则的意思是：“对 `div` 内的所有按钮应用此样式”：

```scss
div {
  button {
    float: left;
    margin: 5px 0px 0px 3px;
    align-items: center;
    padding: 6px 14px;
    border-radius: 8px;
    border: none;
    color: #fff;
    background-color: $colorChooseButton;
    cursor: pointer;
  }
}
```

之前，我们在 CSS 文件中将其定义为 `.toggleButton` 类。如果你想在 `div` 内添加另一个按钮，无需为每个按钮定义类名。相反，你可以使用这种嵌套方法。这也是 SCSS 相较于普通 CSS 的一个优势。

此外，SCSS 支持数学计算。例如，我将变量 `$fullWidth` 设置为 100，并将 `App` 类的宽度设置为 `($fullwidth*2/5)*1%`；左边距设置为 `($fullwidth/2)*1%`。这意味着宽度为 40%，左边距为 50%。因此，它实现了与 `App.css` 文件相同的样式。

另一个有用的功能是导入能力。你可以将样式表导入到 SCSS 文件中。例如，如果你将 `Foods.css` 转换为 SCSS 文件，可以使用以下语句将 `App.scss` 导入到 `Foods.scss` 中：

```scss
import "./App.scss";
```

通过这种方式，你可以在 `FoodOrder.js` 文件中仅引用 `FoodOrder.scss`，并复用 `App.scss` 中的类。同样，你也可以将来自第三方库（如 Fluent UI、Bootstrap 等）的样式导入到 SCSS 文件中。

我们讨论了 SCSS 相比普通 CSS 具有更多功能，例如嵌套、变量、导入和数学运算等。然而，它也存在与使用普通 CSS 相同的缺点。文件可能会变得非常庞大，维护也将变得困难。

全局作用域问题仍然存在。每当你定义一个类时，都需要考虑它是否会影响其他地方。让我们看看如何通过使用 **CSS Modules** 来克服这个问题。

### CSS Modules

你可以使用 CSS 模块编写局部作用域的类。CSS 模块会自动生成唯一的类名。我们可以使用 CSS 模块解决全局作用域问题。CSS 模块在 React 应用程序中非常有用。这与普通的 CSS 文件相同，但扩展名是 `module.css`。让我再次通过我们的应用来解释什么是 CSS 模块。我们将修复之前遇到的鸡肉汉堡标题与图片重叠的问题。

在开始之前，将 `App.js` 的导入引用恢复为 `App.css` 而不是 `App.scss`，如下所示。我们也可以创建 SCSS 模块。不过，这里我们使用 CSS 模块：

```javascript
import "./App.css";
```

在实施 CSS 模块之前，让我们先在浏览器开发者工具中检查类名是如何显示的。在浏览器中查看应用，按 F12 并查看它们。请参考图 7-3。

![](img/index-238_1.jpg)

**图 7-3.** 使用普通 CSS 类的元素

它显示的每个类名与我们定义时的名称完全一致。



现在我们来实施 CSS 模块。在 Visual Studio Code (VS Code) 的资源管理器中选中 `App.css`，按下 `F2` 键，将其重命名为 `App.module.css`。之后，像下面这样修改 `App.js` 中的导入语句：

```
import appStyles from "./App.module.css";
```

这就是我们导入 CSS 模块文件的方式。`appStyles` 对象包含了来自 `App.module.css` 文件的所有样式。你可以随意命名它。按照惯例，在名称末尾加上 `styles`。我把它命名为 `appStyles`。这个对象包含了我们在 `App.module.css` 中定义的所有类。

现在，我们需要更新所有元素的 `className` 属性。例如，之前我们为根 `div` 元素定义的类名是这样的：

```
<div className="App">
```

当使用 CSS 模块时，定义将变为这样：

```
<div className={appStyles.App} >
```

所以这里我们从导入的 `appStyles` 对象中获取类名。

现在，让我们像这样替换所有元素的 `className` 属性。更新后的 `App.js` 的 `return` 语句现在应如清单 7-2 所示。

**清单 7-2.** 实施了 CSS 模块的 `App.js` 元素

```
return (
  <foodItemsContext.Provider value={menuItems}>
    <div className={appStyles.App}>
      <button
        className={appStyles.toggleButton}
        onClick={() => setIsChooseFoodPage(!isChooseFoodPage)}
      >
        {isChooseFoodPage ? "检查库存" : "订餐"}
      </button>
      <h3 className={appStyles.title}>Just Food 在线商店</h3>
      {!isChooseFoodPage && (
        <>
          <h4 className={appStyles.subTitle}>菜单库存</h4>
          <ul className={appStyles.ulApp}>
            {menuItems.map((item) => {
              return (
                <li key={item.id} className={appStyles.liApp}>
                  {item.name} - {item.quantity}
                </li>
              );
            })}
          </ul>
        </>
      )}
      {isChooseFoodPage && <Foods foodItems={menuItems}></Foods>}
    </div>
  </foodItemsContext.Provider>
);
```

图 7-4 展示了当你打开浏览器并按下 `F12` 时，类名在开发者工具中的显示效果。

![](img/index-240_1.jpg)

**图 7-4.** CSS 模块生成的类

你拥有同样的外观和感觉，同时每个类都有唯一的名称。你可以看到一个前缀，即组件名称，以及每个类名随机生成的后缀。

现在，如果你导航去订购一个食品项目，就不会再遇到图 7-2 中食品项目标题的问题了。因为我们在 `App` 组件中定义的 `subTitle` 类现在有了唯一的名称，它不会与我们在 `FoodOrder.css` 中定义的类发生冲突。详见图 7-5。

![](img/index-241_1.jpg)

**图 7-5.** CSS 模块解决了全局作用域问题

由于 `App` 组件拥有唯一的类，它的类不会与其子组件的类混淆。使用 CSS 模块，你在命名 CSS 类时无需担心其他类。

现在，你也可以像对待 `App` 组件一样，在 `Foods` 和 `FoodOrder` 组件中实施 CSS 模块。第一步是分别将两个 CSS 文件重命名为 `Foods.modules.css` 和 `FoodOrder.module.css`。接下来，替换相应的 CSS 文件导入语句。对于 `Foods.js`，CSS 导入现在将是：

```
import foodStyles from "./Foods.modules.css";
```

对于 `FoodOrder.js`，导入将是：

```
import foodOrderStyles from "./FoodOrder.module.css";
```

然后，像我们对 `App` 所做的那样，将每个元素的类名替换为模块格式。在 `FoodOrder.js` 中，你会看到某些元素定义了多个类。

要为元素添加多个类，请使用以下格式。以下是 `FoodOrder` 组件中的一个示例：

```
className={`${foodOrderStyles.btn} ${foodOrderStyles.btnOrder}`}
```

我们可以像创建 CSS 模块一样创建 SCSS 模块。我更喜欢 CSS 模块，而不是纯 CSS、SCSS、SCSS 模块、内联样式、CSS-in-JS 或 Styled Components。所有方法都有各自的优缺点。



在下一节中，我们将介绍几个第三方库和工具，它们可以帮助你在创建 React 应用时快速构建美观的用户界面。

**注意**：在学习过程中，你可以随时访问 GitHub 仓库查看项目代码。你可以通过本书的产品页面访问该仓库：

`https://github.com/Apress/Just_React`。

所有组件都使用了 CSS 模块实现的 `just-food` 项目位于第 7 章 ➤ 项目下。你可以参考各个组件的代码，也可以下载或克隆整个项目。克隆后，在运行代码之前，请先在项目文件夹中运行 `npm install` 来安装所有必需的 node 模块。

**CodeSandbox**

在线代码编辑器 `CodeSandbox` 是一个非常实用的工具，可以帮助你快速搭建 React 应用。你可以使用这个工具创建自己的 React 编码沙盒。

你可以通过访问 `https://codesandbox.io/` 在 `CodeSandbox` 中设置一个 React 项目。向下滚动并点击按钮 `</> Start coding for free`。会弹出一个窗口，点击“`Create Sandbox`”按钮。现在，会出现许多模板供你选择。见图 7-6。

![](img/index-243_1.png)

![](img/index-243_2.jpg)

**第 7 章 风格化 React**

***图 7-6.** Sandbox 模板*

你可以选择 `React`，它将为你创建一个沙盒。项目设置将类似于我们使用 `create-react-app` 创建 React 项目时的设置。它将创建 `App` 组件，如图 7-7 所示。

***图 7-7.** React CodeSandbox*

这个工具对于开发来说非常方便。

![](img/index-244_1.jpg)

**第 7 章 风格化 React**

**Material UI**

Material UI（`MUI`）是一个高级组件库，可以快速为 React 应用设置样式。你可以访问 `https://mui.com` 了解安装、示例、不同组件等详细信息。这里有非常多的选项可供选择。

当你点击一个组件时，可以看到该组件的不同选项和代码。例如，如果你想尝试 `Grid`，可以在布局部分的底部找到它。使用 `Grid` 有多种选项。你还可以直接在 `CodeSandbox` 中打开并从这里编辑代码。见图 7-8。

***图 7-8.** MUI 组件*

如果你点击“`Edit in CodeSandbox`”，它将在 `CodeSandbox.io` 中打开代码。在这个例子中，你可以直接在左侧编辑代码，并在右侧看到更改。通过这种方式，你可以确定组件的样式和布局，然后将其复制到你的项目中。

请参考图 7-9，我稍微更改了 `Grid` 的代码和样式。

![](img/index-245_1.jpg)

**第 7 章 风格化 React**

***图 7-9.** MUI 组件 – CodeSandbox*

这样，你可以使用 `MUI` 和 `CodeSandbox` 尝试不同的组件和样式，并进行模拟。

**响应式 React**

在本章中，我们主要关注桌面/笔记本电脑的 React 应用样式。如今，网站的大部分流量来自移动设备，因此让应用适配移动端非常重要。响应式设计是一种方法，我们通过这种方式设计网页，使其能够根据设备进行自适应。在本节中，我们将介绍响应式设计的基础知识。与往常一样，我们将使用 `just-food` 项目进行说明。在本例中，我们只关注首页，即 `App` 组件。

![](img/index-246_1.jpg)

**第 7 章 风格化 React**

**注意**：在本节中更改 `App.js` 之前，请先备份，并在本节结束后恢复。我们将在第 9 章继续使用此项目来演示身份验证。届时，我们将使用本节之前的代码，因为为了简化更改，我们不需要那里的响应式代码。在 GitHub 上。



在[repo（https://github.com/Apress/Just_React）](https://github.com/Apress/Just_React)中，你将看到`just-food`项目的两个副本：一个是在响应式更改之前的版本（`just-food`），另一个是应用了响应式更改的版本（`just-food-responsive`）。我们将在第[9](https://doi.org/10.1007/978-1-4842-8294-6_9)章中使用前者。

使用 Chrome 开发者工具，我们可以模拟移动端体验。运行`npm start`并在浏览器中查看应用。按`F12`打开开发者工具。当你点击底部的“切换设备工具栏”（Toggle Device Toolbar）时，设备工具栏将出现在顶部。在“尺寸”（Dimensions）部分，你可以选择所需的设备。我们的应用将根据此设置显示。当你选择“响应式”（Responsive）选项时，你将能够输入自定义的宽度和高度。参见图 7-10，我在此处选择了 iPhone 12 Pro。

**图 7-10.** 设备工具栏

你可以使用底部的“编辑”（Edit）链接从工具栏中选择或取消选择设备。此时你会发现我们的应用对移动端并不友好。如果你选择 iPad Air，页面上的至少全部内容将是可见的。

让我们用这个例子来说明响应式设计。在这个例子中，我们将专注于移动端，使我们的主页在移动设备以及桌面端/笔记本电脑上均可读。

我们将使用来自`react-responsive`这个 npm 包的一个名为`useMediaQuery`的钩子来实现响应式设计。媒体查询是最流行的根据屏幕尺寸指定不同样式的方法之一。

`react-responsive`包使得在 React 应用中实现媒体查询变得很容易。

首先，停止运行`npm start`，并使用以下命令安装`react-responsive`包：

```
npm install react-responsive
```

包安装完成后，将以下 import 语句添加到`App.js`中：

```
import { useMediaQuery } from "react-responsive";
```

下一步是定义两个布尔变量，一个用于移动端，一个用于桌面端。

在`App`函数内部定义这些变量，位置与你之前定义状态变量的地方相同：

```
const isLapOrDeskTop = useMediaQuery({
  query: "(min-width: 1224px)",
});
const isMobile = useMediaQuery({ query: "(max-width: 480px)" });
```

当使用`useMediaQuery`钩子时，如果屏幕尺寸大于或等于`1224px`，`isLapOrDesktop`变量返回`true`。同样，如果屏幕尺寸小于或等于`480px`，`isMobile`返回`true`。

接下来我们需要为移动端定义样式。我创建了下面这组 CSS 类。

将它们复制到`App.module.scss`文件的底部。参见列表 7-3。注意，你需要将这些类添加到`App.module.scss`中已有的样式中。

**列表 7-3.** 移动端 CSS 类 – 更新`App.module.scss`

```
.titleMobile {
  color: rgba(235, 232, 51, 0.993);
  font-weight: 400;
  float: left;
  font-size: 26px;
  padding-bottom: 30px;
}
.ulAppMobile {
  list-style-type: none;
  padding: 0;
  padding-top: 50px;
  font-size: 16px;
}
.subTitleMobile {
  color: rgba(85, 191, 233, 0.993);
  font-weight: 400;
  font-size: 24px;
  margin-bottom: 0px;
}
.liAppMobile {
  padding-bottom: 30px;
}
```

现在，我们有了适用于桌面端和移动设备的 CSS 类。

最后一步是更新`App.js`中的`return`语句，以包含移动端体验。理想情况下，为移动端创建一个单独的组件是个好主意。

现在我们保持简单。让我们复制根`div`及其子元素，并为移动端分配类。参见列表 7-4 了解`App.js`中更新后的`return`语句。

**列表 7-4.** `App.js`的`return`语句

```
return (
  <foodItemsContext.Provider value={menuItems}>
    {isMobile && (
      <div className={appStyles.App}>
        <button
          className={appStyles.toggleButton}
          onClick={() => setIsChooseFoodPage(!isChooseFoodPage)}
        >
          {isChooseFoodPage ? "Availability Check" : "Order Food"}
        </button>
        <h3 className={appStyles.titleMobile}>Just Food Online Shop</h3>
        {!isChooseFoodPage && (
          <>
            <h4 className={appStyles.subTitleMobile}>Menu Availability</h4>
            <ul className={appStyles.ulAppMobile}>
              {menuItems.map((item) => {
                return (
                  <li key={item.id} className={appStyles.liAppMobile}>
                    {item.name} - {item.quantity}
                  </li>
                );
              })}
            </ul>
          </>
        )}
        {isChooseFoodPage && <Foods foodItems={menuItems}></Foods>}
      </div>
    )}
    {isLapOrDeskTop && (
      <div className={appStyles.App}>
        <button
          className={appStyles.toggleButton}
          onClick={() => setIsChooseFoodPage(!isChooseFoodPage)}
        >
          {isChooseFoodPage ? "Availability Check" : "Order Food"}
        </button>
        <h3 className={appStyles.title}>Just Food Online Shop</h3>
        {!isChooseFoodPage && (
          <>
            <h4 className={appStyles.subTitle}>Menu Availability</h4>
            <ul className={appStyles.ulApp}>
              {menuItems.map((item) => {
                return (
                  <li key={item.id} className={appStyles.liApp}>
                    {item.name} - {item.quantity}
                  </li>
                );
              })}
            </ul>
          </>
        )}
        {isChooseFoodPage && <Foods foodItems={menuItems}></Foods>}
      </div>
    )}
  </foodItemsContext.Provider>
);
```

我们现在有两个`div`：一个在`isMobile`为`true`时渲染，另一个在`isLapOrDesktop`为`true`时渲染。运行`npm start`并查看应用。按`F12`并选择任意移动设备（参见图 7-10）。如果你之前处于桌面模式，进行这些设置后只需刷新屏幕。你将看到它在移动设备上现在是可读的。参见图 7-11。

**注意** 这只是一个示例，说明如何实现响应式设计。

我只是创建了一些基本的 CSS，没有添加额外的样式来使应用看起来更棒。你总是可以尝试改进样式以进行练习。你也可以为其他组件实现响应式设计。正如我之前提到的，在开发较大的应用程序时，理想的做法是为移动端、平板电脑和桌面端/笔记本电脑设备设置不同的组件和 CSS 模块。然后，我们可以像这里所做的那样，使用`useMediaQuery`来实现响应式设计。

![图 7-11](img/index-251_1.jpg)

**图 7-11.** 响应式设计

当你关闭设备工具栏并刷新浏览器时，它仍然会像以前一样工作，并在浏览器中打开而不会破坏视图。这意味着应用现在正在适应其渲染的环境。这就是响应式设计的概念。

**注意** 本节的所有代码均可在 GitHub 仓库（[`github.com/Apress/Just-React`](https://github.com/Apress/Just-React)）中找到。`App.js`和`App.css`的完整代码位于第[7](https://doi.org/10.1007/978-1-4842-8294-6_7)章 ➤ `listings` 目录下，项目位于第[7](https://doi.org/10.1007/978-1-4842-8294-6_7)章 ➤ `projects` ➤ `just-react-responsive` 目录下。

## 总结

本章讨论了样式问题。与之前许多章节类似，本章的大部分学习内容也基于我们的`just-food` React 应用。我们从学习 CSS-in-JS 及其用途开始。然后我们讨论了 Styled Components，接着学习了 CSS 的工作原理。有一个部分讨论了 CSS 在开发 React 应用时的一些潜在缺点。

在讨论了全局作用域问题之后，我们转向实现基于 SCSS 的样式。我们简要讨论了 SCSS 的几个特性。我们接下来的讨论是关于 CSS 模块的。我们将 CSS 模块实现了`just-food`应用的组件中。此外，我们还讨论了 CSS 模块如何克服全局作用域问题。我们谈到了 CodeSandbox 和 Material UI；我们看到了这些工具在 React 应用的开发阶段如何非常有用。最后，我们讨论了响应式设计，并了解了如何借助`react-responsive`包来实现它。

在本章中，我们讨论了不同样式方法的优缺点。



# 第 8 章：深入 React

我并非想在本章推荐你在 React 应用中应使用何种方法，而是想揭示 React 应用如何响应不同的样式方案。根据我的经验，CSS 模块与 React 配合得更好。不过，始终应基于你的应用选择最佳方法。例如，对于包含嵌套元素的 React 应用，根据你对调试 SCSS 样式的熟练程度，SCSS 模块可能更合适。

在下一章中，让我们来聊聊 React 最激动人心的特性之一——钩子！我们在前几章已经学习了钩子，并多次使用了`useState`钩子。然而，在[第 8 章中，我们](https://doi.org/10.1007/978-1-4842-8294-6_8)将更深入地探讨钩子，并尝试构建几个自定义钩子！

## 深入 React

最后两章涵盖了 React 应用的调试与样式处理。本章我们将继续学习 React 概念，接续[第 5 章的内容](https://doi.org/10.1007/978-1-4842-8294-6_5)。本章的主题是 React 钩子。你已从前几章了解了钩子的基础知识。

本章我们将深入探讨钩子，我向你保证这将是很有趣的阅读。钩子是现代 React 开发的引擎。

我们将从审视类组件的生命周期开始。在将其转换为函数式组件后，我们将研究钩子如何为其添加状态。我们将讨论状态钩子及其如何用于管理函数式组件中的状态。你将进一步了解效果钩子及其如何模拟函数式组件中的生命周期事件。

我们将讨论 React 中的引用以及不直接操作 DOM 的重要性。我将向你介绍`useRef`钩子，然后我们将学习`useReducer`钩子，并通过它掌握复杂的状态管理。

接下来，我们将通过一个示例讨论`useContext`。然后，我们将转向记忆化技术，讨论高阶组件 React.memo 以及两个记忆钩子`useMemo`和`useCallback`。一个详细的示例将展示如何使用这三种技术。在进入最后一节关于自定义钩子的内容之前，我们将讨论其余钩子。到本章结束时，你将精通钩子。

## 类组件的生命周期

在以下章节中，让我们探究钩子诞生背后的故事。为此，我们需要了解类组件及其生命周期事件。

© Hari Narayn 2022
H. Narayn，《深入 React！》[，https://doi.org/10.1007/978-1-4842-8294-6_8](https://doi.org/10.1007/978-1-4842-8294-6_8#DOI)

![](img/index-254_1.jpg)

通过创建类组件，我们可以研究`componentDidMount`、`componentDidUpdate`和`componentWillUnmount`等生命周期事件是如何工作的。随后我们将看到钩子如何用函数组件实现相同的目标。我们将使用 CodeSandbox 进行演示。首先，前往[`codesandbox.io/`](https://codesandbox.io/)并创建一个新的 React 沙盒。假设你已进入 CodeSandbox，点击左上角的三条横线，然后选择文件 ➤ 新建沙盒。参见图 8-1。

**图 8-1.** 创建新沙盒

从弹出窗口中选择 React，它将自动创建`App.js`。创建一个名为`Time`的新组件。右键点击 src 文件夹，创建一个文件并将其命名为`Time.js`。

将清单 8-1 的代码复制到`Time.js`中。

**注意** 每个清单中使用的代码均可在本书的 Github 仓库中找到：
[`github.com/Apress/Just_React。`](https://github.com/Apress/Just_React) 你可以通过路径第[8](https://doi.org/10.1007/978-1-4842-8294-6_8)章 ➤ projects ➤ 对应文件夹名称进行查阅。

**清单 8-1.** `Time.js`

```javascript
import React from "react";

class Time extends React.Component {

constructor(props) {

super(props);

this.state = {

currentTime: new Date().toLocaleString(),

close: false

};

}

componentDidUpdate(prevState) {

if (prevState.currentTime !== this.state.currentTime) {

console.log("时间正在变化。");

}

}

componentWillUnmount() {

console.log(`Time 组件即将在${this.state.currentTime}卸载`);

}

componentDidMount() {

console.log(`Time 组件在${this.state.currentTime}挂载`);

setInterval(() => {

this.setState({

currentTime: new Date().toLocaleString()

});

}, 1000);

}

render() {

return <h1>{this.state.currentTime}</h1>;

}

}

export default Time;
```

这里我们在一个标签中显示当前时间。为此，我们使用了`setInterval`方法，该方法每 1000 毫秒更新一次时间。我们将此`setInterval`方法放在了`componentDidMount`事件中。

`componentDidMount()` 是一个 React 生命周期方法，在组件首次渲染时执行。它调用`setInterval`来设置当前时间的状态。

当状态被设置时，组件会重新渲染，屏幕随之更新为当前时间。由于状态更新每 1000 毫秒重复一次，屏幕上的时间会持续更新。我们还在`componentDidMount`方法中添加了一个控制台日志，打印出`Time`组件在当前时间挂载的消息。

这里还有一个`componentDidUpdate`事件。在此方法内部，我们向控制台记录了一条消息，表明时间正在变化。`componentDidUpdate()` 在组件每次渲染后（首次渲染除外）立即触发。

最后，我们定义了一个`componentWillUnmount()` 方法，调用该方法会在控制台记录一条消息，告知`Time`组件即将在当前时间卸载。当组件即将从 DOM 中移除时，`componentWillUnmount`事件会被触发。当你点击子组件中的按钮返回父组件时，子组件会卸载。就在卸载之前，`componentWillUnmount`会被调用。

现在，这个组件中包含了全部三个生命周期方法。让我们更新`App.js`，使其调用`Time`组件。将清单 8-2 中的代码复制到`App.js`中。

**清单 8-2.** `App.js`

```javascript
import React from "react";
import Time from "./Time";

export default class App extends React.Component {

constructor(props) {

super(props);

this.state = {

open: true

};

}

render() {

return (

<div>

{this.state.open && (

<>

<Time />

<button onClick={() => this.setState({ open: false })}>

关闭时间

</button>

</>

)}

{!this.state.open && <h1>时间显示已关闭</h1>}

</div>

);

}

}
```

让我们检查一下`App.js`中的代码。我们定义了一个状态变量`open`，并将其默认值设为`true`。在返回语句中，只有当变量`open`为`true`时，我们才显示`Time`组件。为了关闭时间显示，我们设置了一个"关闭时间"按钮，该按钮将变量`open`设为`false`。屏幕仅在变量`open`为`true`时（即时间可见时）显示该按钮。我们用片段包裹了这两个元素。

因此，默认情况下，浏览器渲染`Time`组件，而"时间已关闭"的显示不可见。当我们点击按钮时，情况则相反。

在`App`组件初始渲染期间，它会挂载`Time`组件。这会触发`componentDidMount`。挂载后，时间持续更新，从而触发`componentDidUpdate`。点击"关闭时间"按钮后，`Time`组件将被卸载，并在卸载前触发`componentWillUnmount`。这总结了`Time`组件的生命周期事件。

![](img/index-258_1.jpg)

使用 CodeSandbox 对此进行可视化操作。刷新浏览器屏幕。你将看到消息，表明`Time`组件已在当前时间挂载。让时间运行一段时间。这将持续向控制台记录"时间正在变化"的消息。



点击`Close Time`按钮后，屏幕将显示标题`Time display closed`，并停止显示时间。同时，代码会在控制台输出日志，表明`Time`组件将在当前时刻被卸载。运行示例如图 8-2 所示，其中时间持续运行了大约 4 分钟。

**图 8-2.** React 组件生命周期

至此，我们了解了生命周期方法在 React 类组件中的工作方式。可以看到，在约 4 分钟内，`Time is changing`消息被记录了 250 次。

这是因为每次组件重新渲染时都会调用`componentDidUpdate`。关闭时间显示后，必须刷新屏幕才能再次显示时间，这将重新启动生命周期。

**注意**，底部有一条关于在已卸载组件上更新状态的警告。这是因为`Time`组件被卸载时，其内部的时间间隔仍在运行，导致状态持续更新。我们将在后续章节将其转换为函数组件并使用 hooks 时修复此问题。目前暂时忽略。

## 第 8 章 Hook 进入 React

以下解释了当`App`组件调用类组件`Time`时，其生命周期的工作方式：

1. 在初始渲染期间，当`App`组件调用`Time`组件时，React 会创建一个新的`Time`实例：
   ```js
   const TimeInstance = new Time()
   ```

2. 这会调用`Time`组件的构造函数，并首次渲染该组件：
   ```js
   TimeInstance.render()
   ```

3. 这会触发`componentDidMount`，时间开始更新。请注意，`componentDidMount`仅在初始渲染时触发：
   ```js
   TimeInstance.ComponentDidMount()
   ```

4. `componentDidMount`事件调用`setInterval`方法。该方法更新状态，导致组件重新渲染。重新渲染会触发`componentDidUpdate`。由于我们每 1000 毫秒更新一次时间状态，因此`componentDidUpdate`每 1000 毫秒被调用一次：
   ```
   TimeInstance.render() -> TimeInstance.ComponentDidUpdate()
   TimeInstance.render() -> TimeInstance.ComponentDidUpdate()
   ..........................
   ..........................
   ..........................
   ```

5. 当我们点击`Close Time`按钮时，它会将状态变量`open`设置为`false`。这将触发`componentWillUnmount()`，`TimeInstance`将被卸载。结果，时间不再显示在屏幕上。这结束了`TimeInstance`的生命周期：
   ```js
   TimeInstance.ComponentWillUnmount()
   ```

## 函数的生命周期与 Hooks 的诞生

想象一个函数组件。函数组件的生命周期比类组件简单得多。让我们看看它是如何工作的。定义一个函数组件，如下所示：

```js
const App = (props) => {
  return <h1>Function Component</h1>;
};

export default App;
```

在 React 中，它通过调用`App(props)`来渲染这个函数组件。如果我们不指定任何 props，参数将为空。如果 React 需要重新渲染此组件，它将再次调用`App(props)`。该组件没有像类组件那样的生命周期事件，因此无法管理状态。我们无法像上一节那样让计时器在该组件上持续变化。

让我们将`App`和`Time`组件重新设计为函数组件，以便探索在这些组件中能做什么和不能做什么。创建一个新的 React sandbox，或者直接更新现有 sandbox 中的代码。从弹出窗口中选择 React，它将默认创建`App.js`。像之前一样创建`Time.js`，并将清单 8-3 复制进去。

**注意**，在 CodeSandbox 中，你可以免费注册并保存工作，因为本章的所有示例都将使用它。要创建新的 sandbox，如果你已在某个 sandbox 中，请单击“File”和“New Sandbox”，如图 8-1 a 在章首所示。



***清单 8-3.*** 函数组件 – `Time.js`

```
let currentTime = new Date().toLocaleString();

const Time =(props) => {

return <h1>{currentTime}</h1>;

};

export default Time;
```

第 8 章 深入 React 的 Hook 机制

在这个组件中，我们获取当前时间并返回。我们无法让它持续更新。要获取更新后的时间，React 需要再次调用该组件。请将清单 8-4 复制到你的 `App.js` 文件中。

***清单 8-4.*** 函数组件 – `App.js`

```
import Time from "./Time";

const App =(props) => {

let open = true;

const closeTime = () => {

console.log("closeTime called");

open = false;

};

return (

<div>

{open && (

<>

<Time />

<button onClick={closeTime}>关闭时间</button>

</>

)}

{!open && <h1>时间显示已关闭</h1>}

</div>

);

};

export default App;
```

这个 `App` 组件导入了 `Time` 组件。变量 `open` 默认值为 `true`，因此默认会渲染 `Time` 组件和“关闭时间”按钮。如果我们把变量 `open` 设为 `false`，就会显示标题“时间显示已关闭”。请参考图 8-3。我们定义了一个 `closeTime` 函数来将变量 `open` 设为 `false`。当我们点击按钮时，该函数被调用，并将变量设为 `false`。

![](img/index-262_1.jpg)

第 8 章 深入 React 的 Hook 机制

看看 CodeSandbox 屏幕上的结果，检查它是否符合预期。你会注意到两个问题：

1. 时间完全没有变化。这是因为我们只调用了一次 `Time` 组件，并且无法在 `App` 组件内部重复调用它。
2. “关闭时间”按钮不起作用。当我们点击“关闭时间”按钮时，时间显示并未关闭。它会调用 `closeTime` 函数并将变量 `open` 设为 `false`。你可以在图 8-3 所示的控制台中看到这一点。到目前为止一切正常，但 `App` 组件并未重新渲染，因为没有状态变化。`App` 组件是根据变量 `open` 的旧值进行渲染的。

**注意** 在接下来的小节中，我们将把这些分别称为问题 1 和问题 2。

***图 8-3.*** React 函数组件

我们在这里观察到，函数组件很简单。它们接收 `props` 并可以返回 JSX。如果组件只包含渲染方法，你可以将它们创建为函数组件。但如果组件还需要状态管理，就像前面的例子一样，该怎么办呢？

第 8 章 深入 React 的 Hook 机制

以前，实现这种功能的唯一方法是使用类组件。这时，为了解决这个问题，就诞生了 Hooks 这一概念。Hooks 使得函数组件能够接入 React 的状态和生命周期。

在 React 16.8 之前，React 开发者习惯于使用类组件和生命周期方法来编写代码。直到某一天，人们清楚地认识到，使用类组件构建 React 应用并非正确的方向。随着开发者逐渐适应这位小镇新英雄——React Hooks，他们的生活变得轻松了许多。Hooks 让代码更具可读性和可复用性。多亏了 Hooks，现在我们无需编写类就能管理状态。

在第 4 章中，我们看到了一个通过将类组件转换为函数组件来使用 Hooks 的例子。现在，让我们利用 Hooks 为这些 `Time` 组件和 `App` 组件赋予状态和生命周期事件。

**注意** 在定义函数组件时，你可以使用普通函数语法或箭头函数语法。在接下来的大多数示例中，我将使用普通函数语法。

## `useState`

我们将从最流行的 `useState`（状态 Hook）开始学习 Hooks。顾名思义，`useState` 允许你在函数组件中拥有状态变量。你可以使用以下语句从 `react` 库中导入 `useState`：`import { useState } from 'react';`

作为 `useState` 的参数，我们可以传入状态的初始值。它会返回一个数组。如果你想为我们之前使用的变量 `open` 创建一个状态变量，只需像下面这样声明：

```
const open = useState(true);
```



你必须在组件内部包含此声明。你可能会疑惑，为什么不能将状态变量的声明放在组件声明之外。我来解释一下。状态变量存储有关组件的数据。组件会在状态变化时重新渲染。在触发重新渲染之前，React 需要查看状态并判断发生了什么变化。因此，我们必须在组件内部声明状态，以便 React 能够控制它。

现在，变量`open`将拥有一个数组值。如果你打印`open[0]`，你会得到值`true`，但如果你打印`open[1]`，你会得到一个函数。请参考图 8-4，我在控制台中记录了这些值。

**图 8-4.** `useState`的返回值

第二个元素是一个可以改变变量值的函数。如果我们对声明应用简单的数组解构，它将如下所示：

`const [open, setOpen] = useState(true);`

现在，变量`open`将具有值`true`，而`setOpen`将包含该函数。变量`open`现在被视为布尔类型，并且值为`true`。如果你调用`setOpen(false)`，它会将`open`的值设置为`false`。

在`App.js`中，让我们更新状态变量声明和`closeTime`函数，如下所示：

`const [open, setOpen] = useState(true);`

`const closeTime = () => {`
`setOpen(false);`
`};`

在这一步中，我们添加了状态 Hook 来为变量`open`设置值。在 CodeSandbox 中运行代码。点击“Close Time”按钮。你应该看到一条消息，提示时间显示已关闭。见图 8-5。

**图 8-5.** `useState`与重新渲染

现在我们已经解决了前面章节中提到的第 2 个问题。`useState` Hook 更新了变量的状态，导致组件重新渲染。这从而关闭了时间显示。状态 Hook 在重新渲染期间保留了状态变量的值。当我们调用`setOpen(false)`时，它将变量的值设置为`false`，并且组件重新渲染。在重新渲染期间，它会检查`open`的值，发现其为`false`，然后相应地显示元素。如果你刷新浏览器屏幕，它将再次显示时间，因为`open`的值再次初始化为`true`。

现在，我们可以借助状态 Hook 在时间显示和关闭消息之间切换。这解决了我们在前面章节中提到的第 2 个问题。第 1 个问题仍未解决，因为时间没有变化。在刷新之前，我们只能看到固定的时间。让我们在下一节学习 Effect Hook 时解决这个问题。

## `useEffect`

使用类组件的`componentDidMount`生命周期事件，我们可以显示不断变化的时间。在函数组件中，我们不能访问生命周期事件，但我们可以钩入它们。顾名思义，`useEffect` Hook 处理函数组件中的副作用。

副作用是函数或表达式范围之外变化的结果。让我们通过更新`Time`组件来观察一个实际的例子。请参考清单 8-5。

**清单 8-5.** `Time.js`中的`useEffect`

```javascript
import { useState, useEffect } from "react";

function Time(props) {
  const [currentTime, setCurrentTime] = useState(new Date().toLocaleString());

  useEffect(() => {
    console.log(" I am useEffect and I got invoked");
    setInterval(() => {
      setCurrentTime(new Date().toLocaleString());
    }, 1000);
  });

  return <h1>{currentTime}</h1>;
}

export default Time;
```

这里将 Hooks 导入到了`Time`组件中。我们定义了一个状态变量来保存当前时间。我们添加了`useEffect` Hook，在其中向控制台记录一条消息。此外，我们在`useEffect`内部定义了`setInterval`方法，它会持续更新当前时间。

现在，如果你更新代码并刷新浏览器屏幕，你会看到时间在持续变化。从控制台日志中，你可以看到`useEffect`在初始渲染发生时被触发。

然而，如果你让屏幕保持几分钟，你会看到在控制台中`useEffect`调用被一次又一次地触发。这是因为每次重新渲染都会产生一个副作用，从而触发`useEffect`。你可以在图 8-6 中看到，`useEffect`方法内部的第一行控制台日志被记录了 422 次！

**图 8-6.** `useEffect`

`setInterval`方法每 1000 毫秒设置一次当前时间，因此会有频繁的重新渲染，从而频繁调用`useEffect`。当你在`setInterval`方法中添加日志时，会看到在`useEffect`和`setInterval`中都存在一个调用循环。请参考图 8-7。

**图 8-7.** 每次渲染都会调用`useEffect`

尽管时间得到了更新，但在这里使用 Effect Hook 并不是一种干净的方式。`setInterval`会周期性地更新时间。因此，我们应该只在初始渲染期间调用一次`setInterval`。因此，我们希望`useEffect`仅在初始渲染期间被触发。

我们可以通过向`useEffect`传递一个参数来实现这一点。让我们看看它是如何工作的。

更新`useEffect`函数，如下所示：

```javascript
useEffect(() => {
  console.log(" I am useEffect and I got invoked");
  setInterval(() => {
    console.log("Time changing");
    setCurrentTime(new Date().toLocaleString());
  }, 1000);
}, []);
```

在 CodeSandbox 中检查，你可以看到`useEffect`函数仅在初始渲染期间被调用。屏幕显示当前时间，和之前一样。请参考图 8-8。

**图 8-8.** 仅在初始渲染时调用`useEffect`

唯一的变化是我们传递了一个空数组作为第二个参数，以使`useEffect`只在初始渲染时调用。这就像类组件中的`componentDidMount`一样。我们通过使用 Effect Hook 模拟了`componentDidMount`事件的行为。

它的工作原理如下。我们传递给`useEffect`的第二个参数基本上是一个依赖项。如果你指定一个依赖项数组，`useEffect`只会在依赖项数组的值发生变化时运行。在第一次渲染期间，数组是空的，`useEffect`运行。当组件重新渲染时，数组仍然是空的，所以没有变化，该效果不会运行。在第二次重新渲染期间，数组的值仍然没有变化。这会阻止该效果在任何重新渲染期间运行。

这个空数组永远不会更新，所以该效果将不会被再次调用。这就是将空数组作为依赖项传递，使得`useEffect`仅在初始渲染时运行的方式。

至此，我们在函数组件中实现了与类组件相同的结果。

现在，让我们尝试实现一个函数，当时间显示关闭时，在控制台中显示当前时间，就像我们在类组件中使用`componentWillUnmount`事件所做的那样。本质上，实现这个功能将为我们在`Time`组件卸载前提供一个清理函数。

让我们通过更新`useEffect`函数来更新`Time.js`。请参考清单 8-6。我将稍后解释代码。从下面的代码中可以看到，我添加了一个`return`语句。另外，我将初始渲染中的日志消息更新为“组件在`currentTime`挂载”。

**清单 8-6.** 使用`useEffect`的`Time.js`

```javascript
import { useState, useEffect } from "react";

function Time(props) {
  const [currentTime, setCurrentTime] = useState(new Date().toLocaleString());

  useEffect(() => {
    console.log(`The Time component is mounted at ${currentTime}`);
    setInterval(() => {
      console.log("Time is changing");
      setCurrentTime(new Date().toLocaleString());
    }, 1000);

    return () => {
      console.log(
```



# 第 8 章 接入 React

```
`时间组件即将卸载，当前时间为 ${ new Date().toLocaleString()}`);

};

}, []);

return `<h1>{currentTime}</h1>`;

}

`export default Time`;
```

![](img/index-270_1.jpg)

# 第 8 章 接入 React

我更新了初始渲染中的日志信息，以显示当前组件的时间。此外，我在 `useEffect` 中添加了一个 return 语句。在任何回调函数中，return 语句会在组件卸载事件时被调用。当我们在 `useEffect` 内部返回一个函数时，该函数会在组件即将卸载前执行。

运行代码并让它持续运行几分钟。如果你点击“关闭时间”按钮，时间显示将会关闭，控制台会记录包含当前时间的卸载信息。更多详情请参考图 8-9。

**图 8-9.** 卸载过程中的 `useEffect`

我们卸载了组件，并成功记录了卸载信息。然而，状态更新仍在继续，我们可以在控制台看到“时间正在变化”的消息。同时，控制台还出现了一条警告。我们在处理类组件时也看到过同样的警告。由于我们有一个 `setInterval` 方法在组件卸载后仍在持续更新状态，该警告提示需要进行清理。我们之前忽略了该警告，并且没有在类组件中执行清理操作。现在我们来解决这个问题。将 `useEffect` 函数更新如下：

```
useEffect(() => {
  console.log(`时间组件已挂载，当前时间为 ${currentTime}`);
  const interval = setInterval(() => {
    console.log("时间正在变化");
    setCurrentTime(new Date().toLocaleString());
  }, 1000);
```

![](img/index-271_1.jpg)

# 第 8 章 接入 React

```
  return () => {
    clearInterval(interval);
    console.log(
      `时间组件即将卸载，当前时间为 ${ new Date().toLocaleString()}`
    );
  };
}, []);
```

我们将 `setInterval` 的返回值赋给了变量 `interval`，并在组件卸载时调用了 `clearInterval` 方法。`clearInterval` 会取消 `setInterval` 的操作。在 CodeSandbox 浏览器中检查，我们会发现现在代码执行时不再有警告，并且一旦组件卸载，时间更新就会停止。参考图 8-10。

**图 8-10.** 卸载前的清理工作

这样，我们就使用 Effect Hook 实现了清理功能。在类组件中，我们可以通过 `componentWillUnmount` 事件来实现同样的效果。通过在函数组件中使用 Hooks `useState` 和 `useEffect`，我们实现了与类组件相同的结果。并且代码比使用类组件时更加简洁清晰。

# 第 8 章 接入 React

请注意，我们可以在单个组件中使用多个 `useEffect` 块，既可以传入空数组，也可以引用特定的 props。通过传递一个空数组作为依赖，你可以处理初始挂载逻辑。同样，你也可以通过添加更多 `useEffect` 块，设置仅在特定 prop 更新时触发的代码块。

**注意** 你可以在第 5 章（“Props 逐层传递问题”一节）中看到使用多个 `useEffect` 块的示例。我们在 `enrolList` 组件中添加了两个 `useEffect` 块来处理编辑功能：一个将所有 props 作为依赖，另一个仅将选中的学生 ID prop 作为依赖。

## `useRef`

React 中的引用（`ref`）属性是一种在 React 中存储对元素或文档对象模型（DOM）节点引用的方式。ref Hook `useRef` 接受一个初始值并返回一个 ref 对象。该对象的值在组件的整个生命周期内保持不变。

调用 `useRef` 不会像 `useState` 那样强制重新渲染。我们可以像下面这样声明一个 ref Hook 变量：

```
const newRef = useRef("谢谢");
```

这将创建一个名为 `newRef` 的 ref 变量，其初始值为 "谢谢"。如果你打印 `newRef.current`，它将输出值 "谢谢"。要设置一个新值，我们可以这样写：

```
newRef.current = "欢迎";
```



### 仅在必要时使用引用

React 的核心概念是其声明式编程风格。在 React 中，我们通过改变状态并重新渲染组件来更新浏览器中的数据。在声明式编程中，我们不直接与 DOM 交互。当我们改变状态时，用户界面（UI）会更新。当我们在 React 中使用引用（`refs`）时，我们违背了这一规则，直接访问了 DOM。我们把引用称为 React 中的“逃生舱”。

极少数情况下，有必要直接访问 DOM 属性。在这些场景中，我们可以使用引用。一个常见的例子是当我们想要将焦点设置到某个元素上时。让我们通过一个示例来逐步了解引用和 `useRef` 这个 Hook。

## 第 8 章 深入 React

让我们创建一个包含三个字段（State、City 和 Address）以及一个按钮的输入表单。

我们希望默认情况下焦点位于 State 字段。一旦我们填写了 City 和 State，就可以点击按钮，该按钮会以 `City, State` 格式填充 Address 字段内容。

之后，用户可以选择编辑 Address 字段内容。我们的需求是，一旦点击按钮，焦点就位于 Address 字段。

参见列表 8-7。在 CodeSandbox 中创建一个新的沙盒，并将以下代码复制到 `App.js` 文件中。代码列表之后，我会解释代码。

**列表 8-7.** `App.js` – `useRef` 示例

```javascript
import { useState, useRef } from "react";

const fieldStyle = {
  marginTop: "20px",
  float: "left",
  width: "70%",
  fontsize: 20
};

const buttonStyle = {
  marginTop: "20px",
  backgroundColor: "lightBlue",
  width: "30%",
  fontSize: 20,
  cursor: "pointer"
};

function App() {
  const [state, setState] = useState("");
  const [city, setCity] = useState("");
  const [address, setAddress] = useState("");
  const addressRef = useRef();

  const handleInputChange = (setInput, event) => {
    setInput(event.target.value);
  };

  const fillAddress = () => {
    setAddress(`${city}, ${state}`);
    addressRef.current.focus();
  };

  return (
    <div style={{ width: "100%" }}>
      <input
        placeholder="State"
        autoFocus
        value={state}
        style={fieldStyle}
        onChange={(e) => handleInputChange(setState, e)}
      />
      <input
        placeholder="City"
        value={city}
        style={fieldStyle}
        onChange={(e) => handleInputChange(setCity, e)}
      />
      <button style={buttonStyle} onClick={fillAddress}>
        Fill Address
      </button>
      <textarea
        value={address}
        placeholder="Address"
        style={fieldStyle}
        onChange={(e) => handleInputChange(setAddress, e)}
        ref={addressRef}
      />
    </div>
  );
}

export default App;
```

**注意：** 我将状态变量命名为 `state`。请注意这一点，避免与我们的 React 状态混淆。在后续示例中，我会重命名这些字段。

### 第 8 章 深入 React

让我解释一下 `App.js` 的代码。我们创建了一个包含三个字段（State、City 和 Address）的表单。当其中任何一个字段发生变化时，其值会通过 `handleInputChange` 函数设置到相应的状态变量中。我们通过使用 `autoFocus` 属性默认将焦点设置在 State 字段上。在初始渲染时，我们不需要使用任何引用来设置焦点；相反，我们可以使用 `autoFocus` 属性。

"Fill Address" 是一个按钮。填写完 State 和 City 后，如果你点击该按钮，它会调用 `fillAddress` 函数。该函数将状态变量 `address` 设置为 `City, State` 格式。这会更新 Address 字段。

到目前为止，我们没有直接访问 DOM，所有的屏幕变化都是通过状态管理完成的。有一个需求是：当我们点击按钮并填充地址时，需要将焦点设置到 Address 输入框上。为此，我们必须使用引用来访问 `address` 元素。

因此，我们使用 `useRef` Hook 声明了一个引用变量，如下所示：

```javascript
const addressRef = useRef();
```

对于 `textarea` 地址元素，我们定义了一个 `ref` 属性，并将其赋值给变量 `addressRef`：

```javascript
<textarea
  value={address}
  placeholder="Address"
  style={fieldStyle}
  onChange={(e) => handleInputChange(setAddress, e)}
  ref={addressRef}
/>
```

现在，`addressRef` 变量持有该文本区域元素。在 `fillAddress` 函数内部，我们通过使用引用来访问该元素，从而设置焦点。



# 第 8 章 React Hook

`addressRef.current.focus();`

请在 CodeSandbox 中查看屏幕。默认情况下，焦点位于 State 字段上。填写 State 和 City，然后点击 Fill Address 按钮。它将填充地址，并且光标焦点将位于 Address 字段上。请参考图 8-11。

![](img/index-276_1.jpg)

***图 8-11. useRef 用法***

请注意，我们仅在此处使用`ref`来聚焦 Address 字段。我们可以使用`ref`而不是`state`来获取城市和州的值。如果这样做，代码会更简洁。

然而，这不是正确的方法。它会破坏 React 的声明式概念。

仅在必要时使用`ref`。在所有其他情况下，使用状态管理更新组件数据。

**注意** 我们称由其状态控制的组件为受控组件（controlled component）。如果组件数据由 DOM 处理，我们称之为非受控组件（uncontrolled component）。

在此示例中，状态管理代码在组件主体中占用的空间并不大。但是，如果表单中有十个输入字段怎么办？我们必须为每个控件定义状态变量并使用`useState`进行状态管理。这将导致组件代码非常庞大。

## useReducer

现在让我们看看是否有办法保持代码简洁。我们实现的前述表单功能简单。该组件文件包含三个状态变量。我们使用`useState` Hook 在输入变化时管理状态。

此组件有两个逻辑部分。一部分是渲染部分，我们创建要渲染到浏览器的输入字段；第二部分是状态管理。

正如我之前提到的，想象一下如果此表单中有许多输入控件会发生什么。如果我们为每个控件创建状态变量并使用`useState`管理状态，代码将变得混乱且难以维护和测试。`useReducer` Hook 可以解决这个问题。`useReducer` Hook 处理复杂的状态管理。

我将通过使用`useReducer`修改前述表单来解释这个 Hook。您可以保留现有代码的备份。按清单 8-8 更新`App.js`。我将稍后解释代码。

***清单 8-8.*** App.js – 用于状态管理的 useReducer

```javascript
import { useReducer, useRef } from "react";

const fieldStyle = {
  marginTop: "20px",
  float: "left",
  width: "70%",
  fontSize: 20
};

const buttonStyle = {
  marginTop: "20px",
  backgroundColor: "lightBlue",
  width: "30%",
  fontSize: 20,
  cursor: "pointer"
};

const reducer = (state, action) => {
  const { type, payload } = action;
  return { ...state, [type]: payload };
};

function App() {
  const addressRef = useRef();
  const initialState = {
    fieldState: "",
    fieldCity: "",
    fieldAddress: ""
  };

  const [state, dispatch] = useReducer(reducer, initialState);
  const { fieldState, fieldCity, fieldAddress } = state;
  console.log(state);

  const fillAddress = () => {
    dispatch({
      type: "fieldAddress",
      payload: `${fieldCity},${fieldState}`
    });
    addressRef.current.focus();
  };

  return (
    <div style={{ width: "100%" }}>
      <input
        placeholder="State"
        autoFocus
        value={fieldState}
        style={fieldStyle}
        onChange={(e) =>
          dispatch({ type: "fieldState", payload: e.target.value })
        }
      />
      <input
        placeholder="City"
        value={fieldCity}
        style={fieldStyle}
        onChange={(e) =>
          dispatch({ type: "fieldCity", payload: e.target.value })
        }
      />
      <button style={buttonStyle} onClick={fillAddress}>
        Fill Address
      </button>
      <textarea
        value={fieldAddress}
        placeholder="Address"
        style={fieldStyle}
        onChange={(e) =>
          dispatch({ type: "fieldAddress", payload: e.target.value })
        }
        ref={addressRef}
      />
    </div>
  );
}

export default App;
```

更新代码并在 CodeSandbox 中查看后，您会发现表单的功能与之前完全相同。让我解释一下这些变化。首先，我们从 React 库导入`useReducer`而不是`useState`：

```javascript
import { useReducer, useRef } from "react";
```

接下来，让我们看看函数`App`的内部。我们定义了一个新对象，它包含三个与三个字段对应的属性。如果有十个字段，我们将创建一个包含十个属性的对象：

```javascript
const initialState = {
  fieldState: "",
  fieldCity: "",
  fieldAddress: ""
};
```

**注意** 正如前一节注释中提到的，现在我将变量重命名为`fieldState`、`fieldCity`和`fieldAddress`，而不是之前的名称：`state`、`city`和`address`。这与`useReducer` Hook 无关。这只是为了避免与 React 状态和变量名`state`混淆。

在下一行中，我们使用`useReducer`声明了一个状态变量，就像我们的`useState`声明一样：

```javascript
const [state, dispatch] = useReducer(reducer, initialState);
```

想象一下，如果使用`useState` Hook 来声明这个状态变量，它会是什么样子：

```javascript
const [state, setState] = useState(initialState);
```

这两个 Hook 都用初始值初始化变量`state`。使用`useState`时，第二个变量`setState`是一个函数，我们可以用它来修改变量`state`的状态。在`useReducer` Hook 中，第二个变量也是一个函数，即`dispatch`函数。此函数也用于更新状态，但方式不同。让我们更详细地看看区别。

当我们使用一个参数调用`setState`时，它会直接用传入的值更新变量的状态。当我们使用一个对象参数调用`dispatch`时，它会将该参数发送给一个名为`reducer`的函数。从`useReducer` Hook 的声明中可以看出，我们有一个额外的参数，即`reducer`函数：`const [state, dispatch] = useReducer(reducer, initialState);`

我们像这样声明`reducer`函数：

```javascript
const reducer = (state, action) => {
  const { type, payload } = action;
  return { ...state, [type]: payload };
};
```

您可以看到它有两个参数：`state`和`action`。当调用`dispatch`函数时，`reducer`函数将接收`action`参数的值。我们从每个输入值中调用`dispatch`函数。请参阅以下为城市字段添加的`dispatch`函数。当我们指定`dispatch`时，它会调用`dispatch`函数。它将`type`和`payload`发送给`reducer`函数，以便`reducer`可以相应地更新各自的字段：

```javascript
onChange={(e) =>
  dispatch({ type: "fieldCity", payload: e.target.value })
}
```

因此，在更改城市字段中的值时，将使用一个包含两个属性的对象参数调用`dispatch`函数：`type`（值为`fieldCity`）和`payload`（输入值）。这会将`reducer`函数与对象参数`action`一起调用。

在`reducer`函数中，它将这些值分别设置给变量`type`和`payload`。

```javascript
const { type, payload } = action;
```

接下来，它通过更新`fieldCity`属性来更新状态变量。这里，`reducer`函数使用了`dispatch`函数发送的对象来更新对象变量`state`。如果从`fieldState`调用`dispatch`，它将更新`state`对象的相应属性：

```javascript
return { ...state, [type]: payload };
```

请看我们添加到状态对象声明中的以下声明。这行代码设置每个变量具有来自状态对象的对应值：`const { fieldState, fieldCity, fieldAddress } = state;`

然后我们通过`value`属性将这些值分配给相应的输入：

```javascript
<input
  placeholder="City"
  value={fieldCity}
  style={fieldStyle}
  onChange={(e) =>
    dispatch({ type: "fieldCity", payload: e.target.value })
  }
/>
```

例如，让我们以城市字段为例解释其工作原理。该字段最初没有值，因为`initialState`的`fieldCity`属性是空的。当我们向字段输入数据时，它会使用`type`为`fieldCity`和`payload`为输入值来调用`dispatch`。

![](img/index-282_1.jpg)



### Reducer 函数

Reducer 函数通过更新 `state` 对象的 `fieldCity` 属性来更新状态。这会重新渲染组件，并且字段会随之更新为当前状态。当我们点击按钮时，会执行相同的操作，但这次是针对 `field address`，并使用 `city, state` 作为值：

```
const fillAddress = () => {
  dispatch({
    type: "fieldAddress",
    payload: `${fieldCity},${fieldState}`
  });
  addressRef.current.focus();
};
```

**注意：** 你可以自由地为 `state`、`dispatch`、`type`、`payload` 或 `reducer` 使用任何名称。但按照惯例，我们通常使用这些名称。

因此，通过使用 Reducer Hook，我们只需维护一个对象类型的 state 变量，即可处理所有状态管理。我在代码中添加了 state 变量的控制台日志。如果你查看控制台，可以观察状态是如何更新的。请参考图 8-12。

***图 8-12.*** `useReducer`

## 第 8 章 Hook 进入 React

正如你所见，使用 `useReducer` 钩子对于大型复杂应用中的状态管理非常有用。

## `useContext`

React 的 Context API 提供了一种更便捷的组件间数据传递方式。

实现 Context 需要三个步骤：你需要创建一个 context，从某个组件提供它，然后从任何需要它的其他组件消费它。`useContext` 钩子提供了一种使用 Hook 的方式消费 context。

从高层组件向低层组件传递 props 被称为 props 穿透（prop drilling），正如你在第[5](https://doi.org/10.1007/978-1-4842-8294-6_5)章所学到的。假设你有三个组件：A、B 和 C。组件 A 是组件 B 的父组件，组件 B 是组件 C 的父组件。你想将一个 prop 从组件 A 传递到组件 C。你需要将其从 A 传递到 B，然后再从 B 传递到 C。这导致不必要的 prop 穿透了组件 B。你可以想象，如果你的应用很复杂，这会是什么样子。由于组件树庞大，通过 props 穿透来管理应用将极具挑战性。

使用 Context 和 `useContext` 钩子，我们可以解决这个问题。React Context 使得数据可以在组件之间传递，而无需穿透中间组件。

通过第[5](https://doi.org/10.1007/978-1-4842-8294-6_5)章中的 just-food 项目，我们已经看到了如何使用 Context 和 `useContext` 的示例。这里我们将创建一个类似的应用，不过是一个小型应用，用于演示 `useContext` 钩子的工作原理。

让我们创建一个名为 Food Shop 的应用。这个应用包含三个组件。根组件 App 有一个标题和一个按钮。标题会显示店铺是营业还是打烊。点击按钮，可以在“营业”和“打烊”文本之间切换。App 组件还包含一个 Menu 组件。Menu 组件将展示一个静态的食物列表。它还包含一个 Order 组件。

在 Order 组件中，你显示一个“下单”按钮。点击它会显示一个警告。当店铺营业时，你想显示“下单”按钮。这发生在 App 组件中的标题显示店铺营业时。当店铺打烊时，Order 组件中的“下单”按钮应该不可见。现在让我们来实现它。

前往 CodeSandbox。创建一个 React sandbox，并创建两个新组件，分别命名为 Menu 和 Order。更新 `Order.js` 以匹配清单 8-9。

## 第 8 章 Hook 进入 React

***清单 8-9.*** `Order.js`

```
const Order = (props) => {
  const orderFood = () => {
    alert("已点餐");
  };

  return (
    <>{props.open === "营业" && <button onClick={orderFood}>下单</button>}</>
  );
};

export default Order;
```

在这个 `Order` 组件中，我们只有一个文本为 `Order` 的按钮。仅当 prop `open` 的值为 true 时，该按钮才可见。点击此按钮时，它会调用 `orderFood` 函数，该函数仅显示一个警告。

接下来，将清单 8-10 中的代码放入 `Menu.js`：

***清单 8-10.*** `Menu.js`

```
import Order from "./Order";

const Menu = (props) => {
  return (
    <>
      <ul>
        <li>披萨</li>
        <li>鸡块</li>
```



`Menu` 组件中有一个静态的食物列表。此外，该组件还调用了 `Order` 组件，并传递了 `isOpen` 属性。

最后，用代码清单 8-11 更新 `App.js`。接下来我会解释这段代码。

## 第 8 章 深入 React

***代码清单 8-11.*** `App.js`

```javascript
import React, { useState } from "react";
import Menu from "./Menu";

const App = (props) => {
  const [shopOpen, setShopOpen] = useState("Open");
  const [btnText, setBtnText] = useState("Close");

  const openOrCloseShop = () => {
    if (shopOpen === "Open") {
      setShopOpen("Closed");
      setBtnText("Open");
    } else {
      setShopOpen("Open");
      setBtnText("Closed");
    }
  };

  return (
    <>
      <h1>Food Shop is now {shopOpen}</h1>
      <button onClick={openOrCloseShop}>{btnText}</button>
      <Menu isOpen={shopOpen} />
    </>
  );
};

export default App;
```

首先，我们来看 `App` 组件中的 JSX。我们有一个标题，用于显示商店是营业还是打烊。然后，有一个按钮用于在“营业”和“打烊”之间切换。最后是 `Menu` 组件，并传递了一个属性给它：

```html
<h1>Food Shop is now {shopOpen}</h1>
<button onClick={openOrCloseShop}>{btnText}</button>
<Menu isOpen={shopOpen} />
```

我们定义了两个状态变量。一个用于显示标题，第二个用于按钮文本。当商店营业时，按钮文本会显示“打烊”，反之亦然：

```javascript
const [shopOpen, setShopOpen] = useState("Open");
const [btnText, setBtnText] = useState("Close");
```

![index-286_1.jpg](img/index-286_1.jpg)

## 第 8 章 深入 React

我们将这个状态变量 `shopOpen` 的值作为属性传递给 `Menu` 组件。

接下来是 `openOrCloseShop` 函数。这个函数会切换标题和按钮文本变量的值。该函数在按钮点击时被调用。

执行代码，你可以从控制台看到 `Menu` 组件在首次渲染时被渲染。点击“打烊”按钮，你会看到标题变为“Food Shop is now Closed”，`Order` 按钮消失了。点击 React DevTools 并选择 `Order` 组件，你可以看到传递的属性值。

请参见图 8-13。

***图 8-13.** Food Shop 应用 – 传递属性*

应用按预期工作。然而，我们将 `isOpen` 属性从 `App` 传递给了 `Menu`，又从那里传递给了 `Order` 组件。`isOpen` 属性的目的是设置 `Order` 组件中 `Order` 按钮的可见性。但是，我们通过根本不需要这个属性的 `Menu` 组件来“钻取”属性。通过使用 Context，我们可以避免这种“属性钻取”。

让我们使用 Context 重新设计组件。

**步骤 1：** 创建 context。首先，我们需要从提供者组件（即 `App`）创建一个 context。打开 `App.js`，在现有的导入语句下方添加以下代码行。这应该位于 `App` 的函数声明之外：

```javascript
export const shopContext = React.createContext();
```

## 第 8 章 深入 React

这一步使用 `createContext` 方法创建了一个 context。我们创建了 context 并将其存储在变量 `shopContext` 中。我们将其导出到一个变量中，以便可以在 `Order` 组件中使用它。

**步骤 2：** 提供 context。下一步，我们需要将 JSX 组件树包裹在 context provider 中。滚动到 `return` 函数，并将整个 JSX 包裹在以下标签内：

```javascript
<shopContext.Provider value={shopOpen}>
</shopContext.Provider>
```

这意味着我们所有的 JSX 元素现在都包含在前面的标签内。在这个 context provider 中，我们将 `value` 设置为 `shopOpen`。因此，商店是否营业现在都在这个 context 中提供了。

**步骤 3：** 消费 context。现在我们已经将 `shopOpen` 的状态提供在了 context 中。接下来，我们可以从 `Order` 组件中消费这个 context。这就是我们的“Hook”——`useContext`——发挥作用的地方。在 `Order.js` 文件的顶部添加以下两行代码：

```javascript
import React, { useContext } from "react";
import { shopContext } from "./App";
```



现在我们已经导入了 `useContext` 钩子。除此之外，我们还从 `App` 组件中导入了 `shopContext`。

`useContext` 钩子使我们能够访问这个上下文。因此，声明一个变量来读取购物上下文。在组件内部，`orderFood` 函数的上方添加以下代码行：

```javascript
const isTheShopOpen = useContext(shopContext);
```

接着，在 JSX 中，将条件变量从 `props.isOpen` 改为 `isTheShopOpen`。`return` 函数中的 JSX 现在应如下所示：

```jsx
<>
  {isTheShopOpen === "Open" && <button onClick={orderFood}>Order</button>}
</>
```

在运行应用之前，我们可以从 `App` 和 `Menu` 组件中移除属性引用，因为我们不再需要传递这些属性。转到 `App.js`，从 `Menu` 标签中移除属性：

```jsx
<Menu />
```

![](img/index-288_1.jpg)

接着，转到 `Menu.js`，从 `Order` 标签中移除属性：

```jsx
<Order />
```

运行应用，你会发现它和之前一样正常工作，但这次无需通过 `Menu` 组件进行属性逐层传递。商店的业务逻辑直接在 `App` 和 `Order` 之间处理，`Menu` 组件不再需要充当中间实体。

点击屏幕下方的 React 开发者工具，你可以看到上下文信息。

请参考图 8-14.

***图 8-14.** 食品商店应用——传递上下文*

**注意** 你可以在 GitHub 仓库（[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)）的[第 8 章](https://doi.org/10.1007/978-1-4842-8294-6_8)文件夹下查看每个部分的完整组件代码。

现在让我们讨论另外两个钩子：`useCallback` 和 `useMemo`。但在那之前，我们先尝试理解 React 中的记忆化概念。

**记住 React**

记忆化是一种技术，我们将某些内容记住并在后续使用，而不是重新获取。例如，到现在你已经记住了如何使用 state 钩子在 React 中设置状态变量。你不再需要查阅任何参考资料，你已经烂熟于心。

让我们看看记忆化的一般基本概念。请看下面这个对两个数求和的 JavaScript 函数：

```javascript
const memorizedData = [];

const addNumbers = (a, b) => {
  let result;
  result = memorizedData[(a, b)];
  if (result === undefined) {
    result = a + b;
    memorizedData[(a, b)] = result;
  }
  return result;
};

console.log(addNumbers(8, 9));
```

我们定义了一个数组 `memorizedData`。在第一次调用 `addNumbers(8, 9)` 时，它会检查 `memorizedData` 数组中是否有一个键为 `(8, 9)` 的值。由于这是第一次调用，没有对应的值，因此结果将是 `undefined`。然后它通过 `a + b` 计算结果，并将其以数字 `(8, 9)` 作为键存储在 `memorizedData` 数组中。下次当你再次调用 `addNumbers(8, 9)` 时，函数会检查 `memorizedData` 数组中是否有键为 `(8, 9)` 的值，会找到匹配该键的值 `17`，并返回它。

这样一来，这个函数就永远不会再对相同的数字进行计算。由于这是一个简单的计算，在此示例中影响不大。但如果计算非常复杂且耗费大量处理器时间，那么通过避免对相同参数重复计算，你可以节省大量时间，因为答案不会改变。

记忆化通常基于这一原理运作。

记忆化在 React 中也不例外。在 React 中，我们可以使用一个名为 React Memo 的高阶组件来记忆化一个组件。高阶组件包裹一个组件并返回一个新组件。React Memo 包裹一个组件并将其记忆化，然后后续利用这些信息来避免不必要的渲染。

为了在 React 中直观地看到记忆化的作用，让我们为图书馆构建一个应用。该图书馆希望知道在特定书架上摆放书籍的方式有多少种。用户想要输入一个书架名称并打印出来，同时也想输入书籍数量以及书籍在书架上的排列方式。



让我们再次使用 `CodeSandbox`。创建一个 React sandbox，并新建两个名为 `Combinations` 和 `Shelf` 的组件。用清单 8-12 的代码更新 `Shelf.js`。

***清单 8-12.*** `Shelf.js`

```js
const Shelf = ({ shelfName }) => {
  return `我们正在整理书架上的书籍 - ${shelfName}`;
};

export default Shelf;
```

这个 `Shelf` 组件是一个简单的组件，它接收一个参数 `shelfName`，并仅输出该名称及一条消息。

将清单 8-13 中的代码复制到 `Combinations.js` 中。

***清单 8-13.*** `Combinations.js`

```js
const Combinations = ({ countBooks }) => {
  console.log("Combinations 组件正在重新渲染");
  let arrangements = 1;
  for (let i = 2; i <= countBooks; i++) {
    arrangements *= i;
  }
  return `你可以对书籍进行排列的总方式数为：
  ${arrangements}`;
};

export default Combinations;
```

此组件根据提供的书籍数量计算排列组合数。它利用数学中的阶乘概念来计算排列方式。例如，如果书籍数量为 4，则返回 `4*3*2*1=24`。即使书籍数量稍微增加，比如 10 本书，计算量也可能变得很大。我们还在控制台添加了日志，以观察此组件的重新渲染频率。此组件的重新渲染会影响性能，因为它会重复进行高开销的计算。

接下来，我们将更新 `App` 组件，将其包含表单以及上述两个组件。用清单 8-14 更新 `App.js`。

***清单 8-14.*** `App.js`

```jsx
import React, { useState } from "react";
import Combinations from "./Combinations";
import Shelf from "./Shelf";

const fieldStyle = {
  marginTop: "20px",
  float: "left",
  width: "75%",
  fontSize: 20
};

function App() {
  const [bookCount, setBookCount] = useState("");
  const [shelfName, setShelfName] = useState("");

  const handleShelfChange = (e) => {
    setShelfName(e.target.value);
  };

  const handleBookCountChange = (e) => {
    setBookCount(e.target.value);
  };

  return (
    <div width="100%">
      <input
        placeholder="书架名称"
        style={fieldStyle}
        value={shelfName}
        onChange={handleShelfChange}
      />
      <label style={fieldStyle}>
        <Shelf shelfName={shelfName} />
      </label>

      <input
        placeholder="有多少本书？"
        style={fieldStyle}
        value={bookCount}
        onChange={handleBookCountChange}
      />
      <label style={fieldStyle}>
        {bookCount > 0 && <Combinations countBooks={bookCount} />}
      </label>
    </div>
  );
}

export default App;
```

`App` 组件返回一个包含两个输入字段的表单。第一个是 `Shelf` 字段，用户可以在其中输入书架名称。一旦我们输入书架名称，它就会显示在下面的标签中。这是因为我们渲染了 `Shelf` 组件，并将书架名称作为参数传递给标签内部的该组件。

第二个字段是用户输入书籍数量的地方。输入此数字后，`Combinations` 组件会进行渲染。`Combinations` 组件利用阶乘概念计算可能的排列方式数量。当书籍数量大于零时，屏幕会显示 `Combinations` 组件。我们可以在标签上看到返回的排列方式数量。

因此，`App` 组件包含两个子组件，它们分别展示书架名称和可能的书籍排列组合数。运行应用程序并观察其工作方式。保持控制台处于打开状态。输入 `South` 作为书架名称，`20` 作为书籍数量。

参见图 8-15。

**图 8-15.** *渲染组件*

图 8-15 展示了当我们输入一个两位数时，`Combinations` 组件被渲染了两次。现在，假设你意识到书架名称应该是 `South Block` 而不是 `South`。你对其进行编辑，将其更改为 `South Block`（图 8-16）。

**图 8-16.** *组件的不必要渲染*



# South Block 更新与性能优化

`South Block` 现已更新为新的书架名称。然而，`Combinations` 组件被渲染了八次。这意味着它计算了 20 的阶乘八次，这是不必要且代价高昂的，并且影响性能。即使书籍数量没有变化，每当更改书架名称时，它都会重新渲染 `Combinations` 组件。然而，它只需要在书籍数量变化时渲染。

通过将书籍数量的属性传递给 `Combinations` 组件，我们可以将代码设置为仅在传递给它的属性发生变化时渲染 `Combinations` 组件。使用清单 [8-15] 更新 `Combinations.js` 文件。

***清单 8-15.*** 使用 `Memo` 的 `Combinations.js`

```javascript
import React from "react";

const Combinations = React.memo(function ({ countBooks }) {

console.log("Combinations component is re-rendered");

let arrangements = 1;

for (let i = 2; i <= countBooks; i++) {

arrangements *= i;

}

return `The total number of ways you can arrange the books is :

${arrangements}`;

});

export default Combinations;
```

现在 `Combinations` 组件被包裹在 `React.memo` 中。`React.memo` 会记住整个组件，因此它仅在 props（本例中为 `countBooks`）发生变化时重新渲染。再次尝试相同的步骤，将书架名称从 `South` 编辑为 `South Block`，您会看到在更改书架名称后，`Combinations` 组件不会重新渲染。图 [8-17] 显示它仅在第一次输入数字 20 时渲染两次。

![](img/index-295_1.jpg)

***图 8-17.** React Memo*

以下示例展示了 `React Memo` 组件如何包裹其他组件以进行记忆化，并仅在 props 发生变化时渲染。

请注意，我们不必对所有内容进行记忆化。`Memo` 的目的是优化性能。因此，我们仅当它能改善应用性能时才使用 `Memo`。您可以像我们在第 [6 章] 中讨论的那样，使用 `Profiler` 检查应用的性能。

在使用 `Memo` 前后始终运行性能分析，以判断记忆化是否值得。

在下一节中，让我们回到“Hooks”主线。我们将专注于另外两种记忆化技术：`useMemo` 和 `useCallback` 这两个 Hooks。我们将使用相同的示例来演示它们。请注意，这三个有不同的用途。当我们讲解这两个 Hooks 时，您会看到它们的区别。但相同的规则适用于 `Memo`、`useMemo` 和 `useCallback`：仅在必要时使用以改善性能。

## `useMemo`

`React Memo` 高阶组件（HOC）可以记忆化一个组件，并在组件 props 未更改时阻止重新渲染。另一方面，`useMemo()` Hook 可以在函数依赖项未更改时记忆化一个函数输出。`useMemo()` 函数调用一个函数并记忆化其输出。下次调用该函数时，它会检查依赖项是否已更改。如果依赖项未更改，它将返回之前记忆化的值。否则，它将再次调用该函数。

让我们使用与上一节相同的示例。假设您希望在组合旁边显示书架名称。在 `Combinations` 组件中，将书架名称添加为属性。使用清单 [8-16] 中的以下代码更新 `Combinations.js`。

***清单 8-16.*** 包含书架名称的 `Combinations.js`

```javascript
import React from "react";

const Combinations = React.memo(function ({countBooks, shelfName }) {

console.log("Combinations component is re-rendered");

let arrangements = 1;

for (let i = 2; i <= countBooks; i++) {

arrangements *= i;

}

return `The total number of ways you can arrange the books on the shelf

${shelfName} is : ${arrangements}`;

});

export default Combinations;
```

现在 `Combinations` 组件接受两个 props：`countBooks` 和 `shelfName`。按如下方式更新 `App.js` 中的 `Combinations` 标签以设置这两个 props：

```javascript
<Combinations countBooks={bookCount} shelfName={shelfName} />
```



# 让我们重复输入书架名称和书籍数量，然后更新书架名称的场景

让我们重复输入书架名称和书籍数量，然后更新书架名称的场景。书架名称和排列方式现在一起显示在第二个标签中，但 React 渲染了 `Combinations` 组件八次。请参考图 8-18。

![](img/index-297_1.jpg)

## 第 8 章 Hook into reaCt

**图 8-18.** 因属性更改而重新渲染

原因在于我们现在为 `Combinations` 组件设置了两项属性，即书籍数量和书架名称。我们已经使用 `React Memo` 包裹了 `Combinations` 组件，并且 `countBooks` 属性没有变化。

然而，由于第二个属性 `shelfName` 发生了更改，它重新渲染了该组件。

结果，阶乘计算被重复执行了多次。如果只是名称变化，我们希望避免这种计算；我们只希望在书籍数量发生变化时才进行计算。

让我们看看如何使用 `useMemo()` 钩子来实现这一点。按清单 8-17 更新 `Combinations.js`。

**清单 8-17.** 使用 `useMemo()` 的 `Combinations.js`

```
import React, { useMemo } from "react";

const Combinations = React.memo(function ({countBooks, shelfName }) {

console.log("Combinations 组件正在重新渲染");

let arrangements = useMemo(() => {

console.log("正在计算总排列数");

let arrs = 1;

for (let i = 2; i <= countBooks; i++) {

arrs *= i;

}

return arrs;

}, [countBooks]);

return `你在书架 ${shelfName} 上排列书籍的总方式数为：${arrangements}`;

});

export default Combinations;
```

现在，我们导入了 `useMemo()` 钩子。我们在一个函数内部进行了阶乘计算，并将结果返回给 `arrangements` 变量。该函数是 `useMemo()` 钩子的第一个参数，`countBooks` 是第二个参数。第二个参数 `countBooks` 是依赖项。现在，在输入书籍数量后更新名称，重复我们的测试。在浏览器屏幕上查看结果。请参考图 8-19。

**图 8-19.** `useMemo()`

你可以观察到，现在计算只发生了两次。即当你输入第一个数字 `2` 和当你输入第二个数字 `0` 使其变成 `20` 的时候。`Combinations` 组件像之前一样因名称更改而重新渲染了八次。然而，阶乘计算不会发生，因为书籍数量没有变化。如果依赖项 `countBooks` 没有变化，`useMemo()` 将返回记忆化的输出。所以，当 `shelfName` 更改时，它会返回记忆化的值；而当 `countBooks` 更改时，它会重新计算输出并返回。这样，我们就可以通过使用 `useMemo()` 钩子记忆化代价高昂的代码执行来提升性能。

---

## 第 8 章 Hook into reaCt

## `useCallback`

`useCallback` 是 React 中的另一种记忆化技术。它的语法与 `useMemo` 相同。然而，`useCallback` 记忆化的是函数，而 `useMemo` 记忆化的是值。在前面的例子中，为了获取计算出的值，我们不能使用 `useCallback`，因为它会返回一个函数，而不是我们需要的值。

如前所述，只有在能显著提升性能的情况下，我们才应使用记忆化钩子和 `React Memo`。我们只在极少数情况下才需要 `useCallback`，例如当函数调用导致组件重新渲染时。`useMemo` 在少数情况下会很有用，例如前面计算量很大的场景。

为了说明 `useCallback()` 钩子的用法，让我们更新同一个例子来使用它。假设我们想根据书籍数量及其组合方式来检查书架空间。并且我们不再需要像在 `useMemo` 例子中那样显示书架名称。所以现在我们需要向 `Combinations` 组件传递一个回调函数，而不是书架名称。按清单 8-18 更新 `Combinations.js`。

**清单 8-18.** 使用回调函数的 `Combinations.js`

```
import React, { useMemo } from "react";

const Combinations = React.memo(function ({ countBooks, checkSpace }) {

console.log("Combinations 组件正在重新渲染");

let space = "";

switch (countBooks) {

case 1 - 5: space = "有空闲空间"; break;

case 5 - 10: space = "完美"; break;

case 10 - 15: space = "需要额外存储"; break;

default: space = "空间不足";

}

let arrangements = useMemo(() => {

console.log("正在计算总排列数");

let arrs = 1;

for (let i = 2; i <= countBooks; i++) {

arrs *= i;

}

return arrs;

}, [countBooks]);

return (

<>

<p>你排列书籍的总方式数为：{arrangements}</p>

<button onClick={() => checkSpace(space)}>检查空间</button>

</>

);

});

export default Combinations;
```

如你所见，现在 `Combinations` 组件除了返回总组合数之外，还返回一个按钮元素。该按钮调用带有参数 `space` 的函数 `checkSpace`。它基于一个 switch 函数计算空间，该 switch 函数依赖于书籍数量。我们去掉了 `shelfName` 属性，因为我们不再需要将书架名称与组合数一起显示。

接下来，更新 `App.js`。为 `space` 声明一个新的状态变量，并声明一个点击处理函数来设置 `space`：

```
const [shelfSpace, setShelfSpace] = useState("");

const handleClick = (theSpace) => {

setShelfSpace(theSpace);

};
```

然后使用更新后的属性更新 `Combinations` 标签。第二个属性是一个回调函数，用于调用 `handleClick` 函数：

```
<Combinations countBooks={bookCount} checkSpace={handleClick} />
```

在下方添加一个段落标签来显示空间：

```
{shelfSpace && (

<p style={fieldStyle}>书架的空间是 - {shelfSpace}</p>

)}
```

这样就完成了 `App.js` 中的更改。当你输入书籍数量时，`Combinations` 组件会随书籍数量和 `handleClick` 函数一起被调用。在 `Combinations` 组件内部，它将回调属性 `checkSpace` 设置为空间的值。这会调用 `App` 组件内部的 `handleClick` 方法，屏幕会显示空间和排列数。

重复输入书架名称、书籍数量并再次更新书架名称的测试过程。你不需要点击 `检查空间` 按钮。正如你在图 8-20 中看到的，Combinations 组件被渲染了八次，尽管属性相同，并且我们已使用 `React.memo` 包裹了该组件。

**图 8-20.** 因回调函数而重新渲染

我们向 `Combinations` 组件传递了两个属性，即书籍数量和 `checkSpace` 函数。当我们更新书架名称时，这两个属性都没有改变，但组件却重新渲染了。这是因为在 JavaScript (JS) 中，每次渲染时，函数对象都会不同，即便这些函数完全相同。见图 8-21，我在 CodeSandbox 中添加了一段代码。

**图 8-21.** 函数相等性检查

即使 `itemClick` 和 `itemClick2` 相同，比较它们也会返回 `false`。在 JS 中，一个函数只等于它自身。函数是引用类型，因此两个不同的函数即使相同，也会存储在内存中的不同位置。所以，在组件每次渲染之间，函数都会是不同的。

每当你更新书架名称时，状态变量 `shelfName` 会更新，`App` 组件会重新渲染，这会导致 `Combinations` 组件和 `Shelf` 组件重新渲染。`React.memo` 在渲染 `Combinations` 组件之前会检查属性是否已更改。检查时，它会发现书籍数量没有变化，但回调函数属性 `checkSpace` 发生了变化。这是由于前面的解释，即 JS 在重新渲染期间将每个函数视为不同，即使函数名称和定义没有变化。



我们需要一种方法来声明 `handleClick` 没有发生变化，这样 `React.memo` 就能发现 `checkSpace` 这个 prop 没有变，从而避免重新渲染。这时我们可以使用 `useCallback()` 这个 Hook。它可以记忆函数的引用。在 `App.js` 中更新 import 语句，引入 `useCallback()` Hook：

```jsx
import React, { useState, useCallback } from "react";
```

像下面这样更新 `handleClick` 函数：

```jsx
const handleClick = useCallback((theSpace) => {
  setShelfSpace(theSpace);
}, []);
```

![](img/index-303_1.jpg)

# 第 8 章：深入 React Hooks

图 8-22 展示了如果在输入计数后更新名称，组件将不会重新渲染。

**图 8-22.** `useCallback()`

这里，Hook `useCallback` 记忆了函数 `handleClick`。所以 `React.memo` 没有看到 prop `checkSpace` 有任何变化，从而防止了 `Combinations` 组件重新渲染。即使你点击 **Check Space** 按钮，由于传递的 `countBooks` 和 `handleClick()` 这两个 props 没有变化，组件也不会重新渲染。如果你改变书籍数量，组件会因为第一个 prop 的变化而重新渲染。这样一来，`useCallback` Hook 就在渲染之间记忆了函数引用，并避免了因函数相等性检查而触发的重新渲染。

从前面的例子可以看出，`React.memo` 用于记忆组件。`useMemo` Hook 用于记忆值，而 `useCallback` 用于记忆函数。不建议在开始开发应用时就使用这些技巧。你应该在开发完成应用或应用的大部分功能后，使用 Profiler 来检查性能问题。然后，找出原因并使用这些技巧来修复它。

# 第 8 章：深入 React Hooks

## **更多 “Hookies”**

让我们讨论一些其他的内置 Hook：

1.  `useImperativeHandle` – 我们将 `useImperativeHandle` 与 `useRef` hook 一起使用。例如，你可以使用这个 Hook 在父组件发生变化时，将焦点聚焦到子组件内的某个元素上。想象一下，App 组件有一个名为 Name 的输入字段。你在 App 组件中创建了一个 ref，并将该 ref 转发给子组件 Child1。为了转发 ref，我们可以使用一个名为 `forwardRef` 的高阶组件。这个转发到 Child1 组件的 ref 被分配给 Child1 内部的一个名为 Country 的输入字段。当 App 组件中定义的 Name 输入字段发生变化时，你希望将焦点聚焦到 Child1 组件的 Country 字段上。通过在 Child1 中定义一个 `useImperativeHandle` hook 和一个回调 prop，你可以在 Name 字段的 `onChange` 事件期间将焦点从 App 传递到 Child1。在实际场景中你可能很少用到这个 Hook，并且和 ref Hook 一样，使用这个 Hook 会直接访问 DOM。

2.  `useLayoutEffect` – 使用 `useLayoutEffect` 类似于使用 `useEffect`，不同之处在于它在 DOM 渲染期间同步运行。这个 Hook 在浏览器显示 DOM 变更之前被调用。而 `useEffect` 只在浏览器完成对屏幕的绘制后调用。建议仅在 `useEffect` 导致视觉阻塞（这种情况非常罕见）时才使用 `useLayoutEffect`。

3.  `useDebugValue` – 在创建自定义 Hooks 时，`useDebugValue` hook 会很有用。你可以用它来在 React DevTools 中显示日志信息。你可以用这个 Hook 替代 `console.log` 语句。

# 第 8 章：深入 React Hooks

## **自定义 “Hookies”**

自定义 hook 是一个 JavaScript 函数，其名称以单词 `use` 开头。并且，一个自定义 Hook 可以调用其他 Hooks。因此，如果你开发一个 Hook，它的名字应该以 `use` 开头。你可以通过前缀 `use` 来识别一个 Hook。我认为 `use` 是 Hooks 完美且合适的前缀，因为 Hooks 非常有用，是现代 React 编程中一个卓越的概念。

通过实现自定义 hooks，我们可以提取特定的逻辑并在应用的不同部分重用它们。让我们整合一个简单的自定义 Hook，来学习如何开发一个自定义 Hook。这里，我们将使用前面章节中的相同示例。我们将创建一个 Hook 来计算阶乘，而不是直接在 `Combinations` 组件中执行操作。

让我们看看如何实现这个 Hook。打开之前的 CodeSandbox，创建一个新文件夹 `Hooks`。在该文件夹中，创建一个文件 `useFactorial.js`，并复制清单 8-19 中的代码。

**清单 8-19.** `useFactorial.js`

```jsx
import { useMemo } from "react";

const useFactorial = (number) => {
  let factorial = useMemo(() => {
    let fact = 1;
    for (let i = 2; i <= number; i++) {
      fact *= i;
    }
    return fact;
  }, [number]);

  return factorial;
};

export default useFactorial;
```

我们现在创建了 `useFactorial` Hook。这个 Hook 接收一个数字并返回它的阶乘。此外，由于它涉及昂贵的计算，因此使用了 `useMemo` Hook。所以，如果这个 Hook 再次以相同的数字被调用，它将直接返回结果，而无需重新计算。

让我们看看如何在我们的 `Combinations` 组件中使用这个 Hook。用清单 8-20 中的代码更新 `Combinations.js`。

# 第 8 章：深入 React Hooks

**清单 8-20.** `Combinations.js`

```jsx
import React from "react";
import useFactorial from "./Hooks/useFactorial";

const Combinations = React.memo(function ({ countBooks, checkSpace }) {
  console.log("Combinations component is re-rendered");
  let space = "";
  switch (countBooks) {
    case 1 - 5:
      space = "Free Space available";
      break;
    case 5 - 10:
      space = "Perfect";
      break;
    case 10 - 15:
      space = "Need extra storage";
      break;
    default:
      space = "Not Sufficient";
  }

  const arrangements = useFactorial(countBooks);

  return (
    <>
      <p>The total number of ways you can arrange books is : {arrangements}</p>
      <button onClick={() => checkSpace(space)}>Check Space</button>
    </>
  );
});

export default Combinations;
```

现在，我们已经将自定义 hook `useFactorial` 导入到这个组件中。我们可以用一行代码找出书籍排列方式的总数。我们也不必担心记忆化问题，因为 Hook 已经处理好了。

这里我们不再需要导入 `useMemo` Hook。此外，根据 Hooks 的规则，我们不能在循环、条件、嵌套函数或回调函数中调用 Hooks。所以，我们不能在 `useMemo()` 内部调用 `useFactorial()`。我们在自定义 Hooks 中调用 Hooks，正如我们通过从 `useFactorial` 自定义 Hook 中调用 `useMemo()` 所做的那样。

如果你在浏览器中查看结果，它将和之前一样执行。请参考图 8-23。

![](img/index-307_1.jpg)

# 第 8 章：深入 React Hooks

**图 8-23.** 自定义 Hook

我们在这里展示了一个如何提取逻辑并创建自定义 hook 的例子。有许多社区构建的 Hooks 可供使用。你可以使用 `npm` 安装包含它们的包，然后在你的应用中引用这个 Hook。你可以将你开发的自定义 Hooks 与社区分享，以便其他开发者可以重用它们。然而，你可能根本不需要使用自定义 hooks，因为它只是对功能的封装。你也可以通过创建可重用的函数并导出它们来实现同样的目的，这样其他组件就可以引用它们。React Hooks 使你能够 Hook 进 React 的生命周期和状态，而自定义 Hook 则无法做到这一点。

**注意** 你可以访问 Github 仓库来查看每章末尾的项目代码。你可以通过本书的产品页面 `https://github.com/Apress/Just-React` 访问该仓库。本章使用的所有代码片段都位于第 8 章 ➤ projects 目录下。各章节的最终代码可以在相应的文件夹中找到，这些文件夹以各自的 app 和 hook 名称命名。同时，我也添加了清单的名称，这些可以在文件夹下找到。

# 第 8 章：深入 React Hooks

**总结**



# 钩子（Hooks）是现代 React 编程中的关键部分，本章将聚焦于此。

我们首先深入理解类组件生命周期，以此开启学习之旅。随后，我们学习了状态`Hook`和副作用`Hook`是如何让函数组件与生命周期事件建立联系的。我们通过实例了解了状态`Hook`和副作用`Hook`的细节。

接下来，我们学习了 ref `Hook`，即`useRef`。我们讨论了 React 中受控组件的概念，以及在何时使用 ref 做出明智决策的重要性。紧接着的主题是`useReducer`钩子，我们探讨了它如何管理状态，并在大型应用程序中发挥巨大作用。

之后，我们讨论了 React Context 和`useContext`钩子。我们通过一个示例，了解了如何使用`useContext` Hook 来消费组件数据。然后，我们讨论了记忆化技术如何提升 React 应用的性能。

我们探讨了`React.memo`如何记忆一个组件并避免其重新渲染。通过同一个例子，我们讨论了`useMemo`和`useCallback`这两个 Hook，并演示了这三种方法在使用上的区别。我们强调了仅在能够提升性能时才使用这些性能钩子。在最后一节中，我们创建了自己的自定义钩子，并对自定义 Hook 进行了解释。

React Hooks 和其他 React 概念一样，强调了“用 React 的思维方式来思考”的重要性。在选择特定的 Hook 之前，我们需要深思熟虑。构建一个 React 应用，更多依赖于你基于知识、实践和经验所进行的思考和行动。仅仅从网上复制一段代码是不可能构建出 React 应用的。我们需要反复思考、重新思考，要“React”再“React”。

在下一章中，我们将讨论 React 如何处理与后端服务的通信。你将了解认证、Redux 等内容。让我们进入下一章吧！

## 第 9 章

## React 后端

本章将探讨我们之前尚未讨论过的一些概念。这些概念有时是所有前端编程语言的共同需求。本章将讨论这些概念以及 React 如何满足它们。在之前的章节中，你已经学习了 React 作为前端库的工作原理。在本章中，我们将探索与后端服务的交互，例如应用程序编程接口（API）或数据库。

我们将从学习 React 应用中的路由开始。我们将讨论不同的路由概念，并通过一个简单的例子来演示。然后，我们将进入认证部分，这也是本章的主要内容。认证部分首先会概述 Firebase，它是一种后端即服务（BaaS）。我们将利用 Firebase 在 just-food 项目中设置电子邮件密码认证。你将学习如何与后端数据库交互以及如何对用户进行身份验证。

接下来，我们将讨论在 React 应用中如何使用 REST API。你将学习如何使用 Axios 库通过 GET 和 POST 方法发起超文本传输协议（HTTP）请求。本章的最后一节将通过一个易于理解的例子向你介绍 Redux。学完本章后，你将扎实地理解 React 如何与后端服务交互，并能够创建更复杂的 React 应用程序。

## 响应式路由

*路由*是编程中常用的术语之一。路由是根据请求或操作将用户重定向到不同页面的过程。通过路由，我们可以构建单页 Web 应用程序，使其在导航时无需刷新页面即可实现导航。当用户点击链接时，URL 会发生变化，页面上会渲染出新的视图。我们可以使用名为 React Router 的库在 React 中实现路由。

© Hari Narayn 2022

H. Narayn，*Just React!* [，https://doi.org/10.1007/978-1-4842-8294-6_9](https://doi.org/10.1007/978-1-4842-8294-6_9#DOI)

第 9 章 React 后端



### 创建应用并设置路由

让我们创建一个应用并设置路由以理解相关概念。假设该应用有三个页面：首页显示食品菜单，订餐页面允许您订餐，联系我们页面让您联系公司。

对于每个页面，我们将显示一个不同颜色的标题。

前往[`codesandbox.io`](https://codesandbox.io)并创建一个新的 React sandbox，就像我们在前几章中所做的那样。从资源管理器的左侧安装`react-router-dom`作为依赖项。对于实时应用，请从 VS Code 终端使用`npm install react-router-dom`来安装此依赖项。

**注意**：在 CodeSandbox 中，确保已安装`react-router-dom`依赖项。安装完成后，您将在依赖项部分看到该依赖项。如果将鼠标悬停在某个依赖项上，您会看到一个刷新图标。点击它可以更新依赖项到最新版本。这适用于您在 CodeSandbox 中安装的所有依赖项。

创建除默认`App`组件之外的三个组件，并将以下代码复制到这些组件中。请参考清单 9-1、9-2、9-3 和 9-4。

***清单 9-1.*** `Menu.js`

```
export default function Menu() {
  return (
    <>
      <h1 style={{ color: "green" }}>You are on the Home Page, Menu</h1>
    </>
  );
}
```

***清单 9-2.*** `Food.js`

```
export default function Food() {
  return (
    <>
      <h1 style={{ color: "blue" }}>You are on the Order page</h1>
    </>
  );
}
```

***清单 9-3.*** `Contact.js`

```
export default function Contact() {
  return (
    <>
      <h1 style={{ color: "orange" }}>You are on Contact Us page</h1>
    </>
  );
}
```

所有三个组件都有一个带有不同文本和颜色的标题，以便区分它们。

现在使用以下代码更新`App.js`。稍后我将解释代码的工作方式。

***清单 9-4.*** `App.js`

```
import { BrowserRouter, Route, Routes, Link } from "react-router-dom";
import Menu from "./Menu";
import Food from "./Food";
import Contact from "./Contact";

const ulStyle = {
  listStyleType: "none",
  fontSize: "22px",
  overflow: "hidden"
};
const liStyle = {
  float: "left",
  "padding-left": "20px"
};

export default function App() {
  return (
    <BrowserRouter>
      <ul style={ulStyle}>
        <li style={liStyle}>
          <Link to="/">Menu</Link>
        </li>
        <li style={liStyle}>
          <Link to="/Food">Order Food</Link>
        </li>
        <li style={liStyle}>
          <Link to="/Contact">Contact Us</Link>
        </li>
      </ul>
      <Routes>
        <Route path="/" element={<Menu />}></Route>
        <Route path="/Food" element={<Food />}></Route>
        <Route path="/Contact" element={<Contact />}></Route>
      </Routes>
    </BrowserRouter>
  );
}
```

我们从`react-router-dom`导入了`BrowserRouter`、`Route`、`Routes`和`Link`。

`BrowserRouter`是一种路由器组件类型。`react-router-dom`提供了`HashRouter`和`BrowserRouter`作为桌面应用的路由器。路由器组件用于创建路由。我们必须将其添加到应用的根目录以启用路由，因此我们将根组件包裹在路由器中。我们导入了`BrowserRouter`并将`App`组件包裹在其中。

我们使用`<ul>`和`<li>`标签添加了菜单项列表的代码，并为这些元素定义了一些基本样式。在每个`<li>`标签内，我们添加了一个`Link`。React Router 的`Link`组件提供了导航功能。例如，我们将`/Food`定义为了“Order Food”链接的`to`属性。当我们点击该链接时，URL 变为`localhost/Food`。

在最后一部分，我们定义了`Routes`。`Routes`是一个路由匹配组件，它将路径与当前 URL 进行匹配。您点击“Order Food”链接，它会将您重定向到 URL `localhost/Food`。`<Routes>`组件检查 URL 并发现它与`/Food`路径匹配。因此，它会渲染`Food`组件。类似地，所有其他组件会根据点击的链接被渲染。

**注意**：您可能会发现旧版本中使用`<Switch>`作为路由匹配器。请注意，`Switch`无法与最新版本的`react-dom-router`配合使用。始终使用`<Routes>`作为路由匹配器。

![](img/index-313_1.jpg)



如果你运行这段代码，你会看到当点击顶部的每个菜单项时，可以导航到不同页面。每当一个组件被渲染时，你就能看到带有对应颜色的相应标题文本。你可以在图 9-1 中看到这一点，图中我已高亮标识了我们讨论的内容。

**图 9-1.** 带路由功能的 React 应用

在这个示例中，我点击了“联系我们”链接，可以看到 URL 已更新为 `/Contact`，并且渲染了“联系我们”组件。

当你使用路由在组件之间导航时，只有被导航到的组件才会被渲染。路由使用户能够在单个页面内切换视图，而无需刷新浏览器。

**注意** 本节旨在提供对 React 路由的基本理解。

`react-router` 可能是一个庞大的主题，超出了本章的讨论范围。请查看 `react-router` 的官方文档 [`reactrouter.com/`](https://reactrouter.com/docs/en/v6) 来进一步探索相关内容。

## 第 9 章 React 回归

### 在我们做出响应之前管理访问权限

认证和授权流程对于管理应用程序的访问权限至关重要。尽管它们相辅相成，并且通常按顺序执行，但认证和授权在目的和执行方式上有所不同。为了理解这一点，我们以 Facebook 为例。要登录 Facebook，你需要输入用户名和密码。通过使用用户名，你是在声明你的身份。密码则用于证明你就是你所声称的那个人。这被称为认证。你输入了正确的密码并成功登录。现在你想查看某个特定群组的帖子。然而，你无法看到它们，因为你并非该群组的成员。

这被称为授权。授权决定了用户是否有权访问特定数据。认证和授权是任何应用程序的基础。

要在 React 中实现认证和授权，我们可以使用第三方后端服务。市面上有许多可供选择的服务。我们将使用 Firebase 在“just-food”React 项目中演示访问管理。Firebase 是一种后端即服务（BaaS）。Firebase 为开发者提供了多种工具和服务。借助它，你可以轻松地通过密码、手机号码、Google、Facebook 和 Twitter 等社交网络方式进行认证。

让我们回到我们在[第 5 章](https://doi.org/10.1007/978-1-4842-8294-6_5)创建的“just-food”项目。我们将在该应用中实现认证功能。每个用户都需要登录才能从“Just Food 在线商店”订购食物。登录后，将会显示“订购食物”页面。如果登录的用户是管理员，则应显示“可用性检查”按钮。只有管理员用户才能访问“菜单可用性”页面。管理员可以通过该按钮检查菜单可用性并访问“订购食物”页面。其他用户只能访问“订购食物”页面。

**注意** 请回顾[第 5 章](https://doi.org/10.1007/978-1-4842-8294-6_5)以重温“just-food”项目的实现，因为我们接下来将在相同应用的基础上构建认证功能。要查看“just-food”项目的最新代码，请访问 GitHub 仓库 ([`github.com/Apress/Just_React)`](https://github.com/Apress/Just_React) 中[第 7 章](https://doi.org/10.1007/978-1-4842-8294-6_7) ➤ projects 路径。你也可以下载或克隆整个项目。克隆后，在运行代码前，请先从项目文件夹执行 `npm install` 命令以安装所有必需的 node 模块。

![](img/index-315_1.jpg)

## 第 9 章 React 回归

让我们开始吧。我们将逐步讲解实现过程的每一部分。

### 第 1 步：Firebase 配置

首先，我们来设置 Firebase。访问 [`firebase.google.com`](https://firebase.google.com)，点击“开始使用”，并使用你的 Google 账户登录。登录成功后，点击“创建项目”。



命名您的项目并点击“Create”。我将其命名为`just-food`，与我们的 React 项目同名。

在下一个窗口中，关闭 Analytics 开关，然后点击“Create a project”。项目创建完成后，您将被重定向到控制台。点击 Explorer 左侧的“Authentication”，然后点击右侧窗口中的“Get Started”按钮。点击“Email/Password”按钮，打开对应开关以启用该登录方式。具体操作步骤请参考图 9-2 中的高亮顺序。本示例仅使用电子邮件/密码登录方式，其他登录方式暂不涉及。

***图 9-2.** Firebase – 设置身份验证方法*

![](img/index-316_1.jpg)

第 9 章 React 后端

接下来，创建一个数据库来存储用户详细信息。点击 Explorer 左侧的“Firestore Database”，然后点击右侧窗口中的“Create database”。系统将弹出一个窗口，选择“Start in test mode”并点击“Next”，随后要求选择数据库位置。您可以选择任意位置，建议选择离您最近的位置。点击“Enable”，稍等几秒即可创建数据库。详情请参考图 9-3。

***图 9-3.** Firebase – 创建数据库*

在 Firebase 配置的最后一步，我们需要向项目添加一个应用。

点击“Project settings”，然后点击 Web 图标（`</>`）添加应用，如图 9-4 所示。

![](img/index-317_1.jpg)

第 9 章 React 后端

***图 9-4.** Firebase – 设置应用*

当系统要求输入应用昵称时，输入`just-food`并点击“Register app”。

其他设置保持默认。系统将注册应用并显示 SDK 设置代码。直接点击“Continue to console”。在控制台中，您可以看到已创建的应用，并可查看 SDK 设置代码，如图 9-5 所示。后续在 VS Code 中为`just-food`项目配置身份验证时将使用此代码。

![](img/index-318_1.png)

第 9 章 React 后端

***图 9-5.** Firebase – 应用配置*

从图 9-5 中可以看到，点击“Config”单选按钮后，可以查看`firebaseConfig`变量，该变量将在步骤 2 中用于在 VS Code 中配置`just-food`应用的身份验证功能。

**步骤 2：配置应用与 Firebase 通信**

启动 VS Code，打开`just-food`项目。打开终端，使用以下命令安装`react-router-dom`、`firebase`和`react-firebase-hooks`包。我们需要 Router 包来设置登录页面和主页面之间的路由：

```
npm install react-router-dom firebase react-firebase-hooks
```

接下来，在`src`文件夹下创建一个名为`auth`的文件夹。在该文件夹中创建`firebase.js`文件。此文件将用于配置与 Firebase 通信的代码。我们将在该文件中定义登录、注销和注册函数。将列表 9-5 中的代码复制到`firebase.js`中。以下是对代码的说明。

***列表 9-5.*** `firebase.js`

```
import { initializeApp } from "firebase/app";
import {
  getAuth,
  signInWithEmailAndPassword,
  createUserWithEmailAndPassword,
  signOut,
  updateProfile,
} from "firebase/auth";
import { getFirestore, collection, addDoc } from "firebase/firestore";

const firebaseConfig = {
  apiKey: "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
  authDomain: "just-food-00000.firebaseapp.com",
  projectId: "just-food-000010",
  storageBucket: "just-food-00000.appspot.com",
  messagingSenderId: "000000000000",
  appId: "0:00000000000:web:0000000000000000",
};

const app = initializeApp(firebaseConfig);
const auth = getAuth(app);
const db = getFirestore(app);

const signIn = async (email, password) => {
  try {
    await signInWithEmailAndPassword(auth, email, password);
  } catch (err) {
    console.error(err);
    alert(err.message);
  }
};

const signUp = async (name, email, password) => {
  try {
```


```javascript
const result = await createUserWithEmailAndPassword(auth, email, password);

const user = result.user;

await updateProfile(user, { displayName: name });

await addDoc(collection(db, "users"), {

  uid: user.uid,

  name,

  authProvider: "local",

  email,

});

} catch (err) {

console.error(err);

alert(err.message);

}

};

const logOut = () => {

signOut(auth);

};

export {

auth,

db,

signIn,

signUp,

logOut,

};
```

复制代码后，将常量变量 `firebaseConfig` 替换为你的 Firebase 项目配置。请参考图 9-5.

在该文件中，首先我们从各自的 Firebase 包中导入了所有必需的组件：

```javascript
import { initializeApp } from "firebase/app";

import {

  getAuth,

  signInWithEmailAndPassword,

  createUserWithEmailAndPassword,

  signOut,

  updateProfile,

} from "firebase/auth";

import { getFirestore, collection, addDoc } from "firebase/firestore";
```

在下一步中，我们定义了 `firebaseConfig`。你需要在此处复制你的 Firebase 配置。这是一个占位配置：

```javascript
const firebaseConfig = {

  apiKey: "XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",

  authDomain: "just-food-00000.firebaseapp.com",

  projectId: "just-food-000010",

  storageBucket: "just-food-00000.appspot.com",

  messagingSenderId: "000000000000",

  appId: "0:00000000000:web:0000000000000000",

};
```

接下来，我们通过 `initializeApp` 方法使用该配置初始化了 Firebase 应用。同样地，我们也初始化了 Firebase 数据库和认证服务：

```javascript
const app = initializeApp(firebaseConfig);

const auth = getAuth(app);

const db = getFirestore(app);
```

然后，我们定义了三个方法：`signIn`、`signUp` 和 `logOut`。在 `signIn` 方法中，我们调用了 Firebase 的方法 `signInWithEmailAndPassword`。我们已经使用 Firebase 的 `getAuth` 方法初始化了 `auth`。这一步用于对应用中的用户进行身份验证。我们需要通过输入表单传递电子邮件和密码，稍后将设置此表单：

```javascript
const signIn = async (email, password) => {

  try {

    await signInWithEmailAndPassword(auth, email, password);

  } catch (err) {

    console.error(err);

    alert(err.message);

  }

};
```

注册方法使用了 Firebase 函数 `createUserWithEmailAndPassword`，参数为 `auth`、`email` 和 `password`。此外，它还期望一个 `name` 参数，并将用户添加到数据库中。我们通过调用 Firebase 的 `updateProfile` 方法，用这个 `name` 来更新用户的显示名称。与 `signIn` 方法类似，`signUp` 方法也需要一个输入表单来传递参数，包括 `name`、电子邮件地址和密码：

```javascript
const signUp = async (name, email, password) => {

  try {

    const result = await createUserWithEmailAndPassword(auth, email, password);

    const user = result.user;

    await updateProfile(user, { displayName: name });

    await addDoc(collection(db, "users"), {

      uid: user.uid,

      name,

      authProvider: "local",

      email,

    });

  } catch (err) {

    console.error(err);

    alert(err.message);

  }

};
```

接下来，我们定义了 `logOut` 方法，该方法使用 `auth` 参数调用了 Firebase 的 `signOut` 函数。调用此函数将注销用户：

```javascript
const logOut = () => {

  signOut(auth);

};
```

最后，我们导出了这三个方法，以及 `auth` 和 `db`。这样，我们就可以从各个组件中引用它们了：

```javascript
export {

  auth,

  db,

  signIn,

  signUp,

  logOut,

};
```

## 第 3 步：认证组件

在这一步中，我们创建一个组件，使用户可以在应用中登录或注销。我们将为这两个功能创建一个单一的组件。首先，在 `auth` 文件夹下创建一个 CSS 模块文件 `Auth.module.css`，并复制清单 9-6。

**清单 9-6.** `Auth.module.css`

```css
.boxAuth {

  height: 100vh;

  width: 100vw;

  display: flex;

  align-items: center;

  justify-content: center;

}

.boxAuthContainer {

  display: flex;

  flex-direction: column;

  text-align: center;

  background-color: #163d61;

  padding: 60px;

  padding-top: 30px;

}

.title {

  color: rgba(235, 232, 51, 0.993);

  padding-bottom: 30px;

  font-size: 28px;

  margin-bottom: 10px;

}

.inputAuth {

  padding: 10px;

  font-size: 18px;

  margin-bottom: 10px;

}

.btnAuth {

  padding: 10px;

  font-size: 18px;

}
```


# 第 9 章 React 后端

我们来创建`Auth`组件。在`auth`文件夹中新建`Auth.js`文件，并复制清单 9-7 中的代码。下面我们将详细解读这段代码。

**清单 9-7.** `Auth.js`

```jsx
import React, { useEffect, useState } from "react";
import { useNavigate } from "react-router-dom";
import { auth, signIn, signUp } from "./firebase";
import { useAuthState } from "react-firebase-hooks/auth";
import authStyles from "./Auth.module.css";

function Auth() {
  const [isNewUser, setIsNewUser] = useState(false);
  const [authButtonText, setAuthButtonText] = useState("Sign In");
  const [name, setName] = useState("");
  const [email, setEmail] = useState("");
  const [password, setPassword] = useState("");
  const [user, loading, error] = useAuthState(auth);
  const navigate = useNavigate();

  useEffect(() => {
    if (loading) {
      return;
    }
    if (user) {
      navigate("/app");
    }
  }, [user, loading]);

  const completeSignInOrSignUp = () => {
    isNewUser ? signUp(name, email, password) : signIn(email, password);
  };

  const toggleForm = () => {
    if (authButtonText === "Sign In") {
      setIsNewUser(true);
      setAuthButtonText("Sign Up");
    } else {
      setIsNewUser(false);
      setAuthButtonText("Sign In");
    }
  };

  return (
    <div className={authStyles.boxAuth}>
      <div className={authStyles.boxAuthContainer}>
        <label className={authStyles.title}>Just Food Online Shop</label>
        {isNewUser && (
          <input
            type="text"
            className={authStyles.inputAuth}
            value={name}
            onChange={(e) => setName(e.target.value)}
            placeholder="Full Name"
          />
        )}
        <input
          type="text"
          className={authStyles.inputAuth}
          value={email}
          onChange={(e) => setEmail(e.target.value)}
          placeholder="Email"
        />
        <input
          type="password"
          className={authStyles.inputAuth}
          value={password}
          onChange={(e) => setPassword(e.target.value)}
          placeholder="Password"
        />
        <button className={authStyles.btnAuth} onClick={completeSignInOrSignUp}>
          {authButtonText}
        </button>
        {!isNewUser && (
          <div className={authStyles.messageAuth}>
            New to Just Food?
            <span className={authStyles.linkAuth} onClick={toggleForm}>
              Click to Sign Up
            </span>
          </div>
        )}
        {isNewUser && (
          <div className={authStyles.messageAuth}>
            Already on Just Food?
            <span className={authStyles.linkAuth} onClick={toggleForm}>
              Click to Sign In
            </span>
          </div>
        )}
      </div>
    </div>
  );
}

export default Auth;
```

该组件将作为登录和注册功能的输入表单。

首先，我们从`react`、`react-router-dom`、`firebase`和`firebase-hooks`中导入所有必需的包。然后，我们定义了一组状态变量，分别用于`name`、`email`和`password`。此外，我们还创建了一个状态变量`isNewUser`来区分登录和注册。初始状态下，变量`isNewUser`为`false`，因此默认会渲染“登录”按钮：

```jsx
const [isNewUser, setIsNewUser] = useState(false);
```

对于按钮文本，我们定义了另一个状态变量。初始将其设置为“登录”：

```jsx
const [authButtonText, setAuthButtonText] = useState("Sign In");
```

下一行通过 Firebase 钩子`useAuthState`定义了一组变量。如果应用尚未获取到认证信息，变量`loading`的值将为`true`，同时`user`变量值为空。一旦用户认证成功，我们会将用户详细信息赋给变量`user`，并将`loading`设置为`false`。如果在认证过程中遇到任何错误，则会将错误对象的值赋给`error`变量：

```jsx
const [user, loading, error] = useAuthState(auth);
```


```markdown
在下一行，我们初始化了一个变量`navigate`，使用了来自`react-router-dom`的`useNavigate` Hook。该 Hook 允许你根据路径导航到一个 URL。例如，如果我们使用`navigate("/app")`，它会将我们带到 URL `localhost:3000/app`：`const navigate = useNavigate();`

接下来，让我们看一下`useEffect`函数。如果它找到了一个用户，则会使用`navigate`重定向到`/app` URL。我们将在后面的步骤中，在`index.js`文件中定义`App`组件的路由。我们会将其设置在路径`/app`上。

为了避免`useEffect`在每次组件渲染时都被调用，我们定义了一个依赖数组。因此，`useEffect`仅当`user`或`loading`变量发生变化时才会触发。这样，只有当用户成功通过身份验证时，才会被重定向到路径`/app` URL：

```javascript
useEffect(() => {
  if (loading) {
    return;
  }
  if (user) {
    navigate("/app");
  }
}, [user, loading]);
```

你可以在 JSX 中看到，我们定义了三个输入文本字段，分别用于姓名、电子邮件和密码。`Name`字段仅在变量`isNewUser`为`true`时渲染。这意味着它仅用于注册。每个字段都通过各自的`setState`调用来设置值。我们有一个按钮，其显示的文本为`Sign In`或`Sign Out`，这取决于`authButtonText`的值。

点击该按钮会调用一个名为`CompleteSignInOrSignUp`的方法：

```javascript
const completeSignInOrSignUp = () => {
  isNewUser ? signUp(name, email, password) : signIn(email, password);
};
```

`CompleteSignInOrSignUp`方法会调用我们在`firebase.js`中定义的相应 Firebase 函数。如果`isNewUser`为`true`，则调用`signUp`函数；否则，调用`signIn`函数。

最后，我们有两个`div`元素，它们提供了消息和一个链接，供用户在`Sign In`和`Sign Up`表单之间切换。当你点击该链接时，它会调用`toggleForm`函数。该函数会改变变量`isNewUser`和`authButtonText`的状态。这有助于在两个表单之间切换：

```javascript
const toggleForm = () => {
  if (authButtonText === "Sign In") {
    setIsNewUser(true);
    setAuthButtonText("Sign Up");
  } else {
    setIsNewUser(false);
    setAuthButtonText("Sign In");
  }
};
```

**第 4 步：定义路由。**

在这一步中，我们需要在`index.js`文件中定义路由，以确保`Sign In`表单在`App`组件之前加载，并且当用户注册或登录后，`App`组件能够加载。打开`index.js`并更新导入语句，如清单 9-8 所示：

```javascript
import { BrowserRouter } from "react-router-dom";
import { Routes, Route } from "react-router-dom";
import Auth from "./auth/Auth";
```

然后更新渲染部分，如下所示。

***清单 9-8.*** index.js 渲染部分

```javascript
root.render(
  <BrowserRouter>
    <React.StrictMode>
      <Routes>
        <Route exact path="/" element={<Auth />}></Route>
        <Route exact path="/app" element={<App />} />
      </Routes>
    </React.StrictMode>
  </BrowserRouter>,
  document.getElementById("root")
);
```

在这里，我们为`Auth`组件和`App`组件定义了路由。默认情况下，会加载`Auth`组件。当用户成功通过身份验证时，`Auth`组件中会调用`navigate("/app")`。因此，URL 会变为`localhost:3000/app`。结果，根据我们在此处定义的路由，`App`组件会加载。

**第 4 步：App 组件更改。**

这一步涉及更新`App.js`，以便我们能够区分管理员用户和其他用户。我们还会在顶部显示用户的电子邮件，以标识是谁登录了，最后，我们将添加一个登出选项。按照清单 9-9 中的概述更新`App.js`。之后，让我们深入探究代码。

***清单 9-9.*** App.js

```javascript
import appStyles from "./App.module.css";
import React, { useEffect, useState } from "react";
import Foods from "./Foods";
import { auth, logOut } from "./auth/firebase";
import { useAuthState } from "react-firebase-hooks/auth";
import { useNavigate } from "react-router-dom";

export const foodItemsContext = React.createContext();

const App = () => {
  const navigate = useNavigate();
```
```

```markdown

`const [user, loading, error] = useAuthState(auth);`

`const [isChooseFoodPage, setIsChooseFoodPage] = useState(true);`

`const [isAdmin, setIsAdmin] = useState(false);`

`const [userEmail, setUserEmail] = useState("");`

`const [menuItems, setMenuItems] = useState([`  
`{`  
`  id: 1,`  
`  name: "Chicken Burger",`  
`  quantity: 40,`  
`  desc: "Fried chicken burger - lettuce, tomato, cheese and mayonnaise",`  
`  price: "24",`  
`  image: "cb.jpg",`  
`},`  
`{`  
`  id: 2,`  
`  name: "Veg Burger",`  
`  quantity: 30,`  
`  desc: "Plant-based burger — lettuce, tomato, vegan cheese and mayonnaise",`  
`  price: "22",`  
`  image: "vb.jpg",`  
`},`  
`{`  
`  id: 3,`  
`  name: "Chips",`  
`  quantity: 50,`  
`  desc: "Potato chips fried to perfection",`  
`  price: "7",`  
`  image: "chips.jpg",`  
`},`  
`{`  
`  id: 4,`  
`  name: "Ice Cream",`  
`  quantity: 30,`  
`  desc: "Ice cream - Vanilla ice cream double scoop",`  
`  price: "4",`  
`  image: "ic.jpg",`  
`},`  
`]);`

`useEffect(() => {`  
`  if (user) {`  
`    const user = auth.currentUser;`  
`    setUserEmail(user.email);`  
`    if (user.email === "admin@justfood.com") {`  
`      setIsAdmin(true);`  
`    }`  
`  } else {`  
`    navigate("/");`  
`  }`  
`}, [user, loading]);`

`return (`  
`  <foodItemsContext.Provider value={menuItems}>`  
`    <div className={appStyles.App}>`  
`      <button className={appStyles.signOutButton} onClick={logOut}>`  
`        退出登录`  
`      </button>`  
`      {isAdmin && (`  
`        <button className={appStyles.toggleButton} onClick={() => setIsChooseFoodPage(!isChooseFoodPage)}>`  
`          {isChooseFoodPage ? "检查库存" : "点餐"}`  
`        </button>`  
`      )}`  
`      <span className={appStyles.signedInMessage}>`  
`        以 {userEmail} 身份登录`  
`      </span>`  
`      <h3 className={appStyles.title}>Just Food 在线商店</h3>`  
`      {!isChooseFoodPage && (`  
`        <>`  
`          <h4 className={appStyles.subTitle}>菜单库存情况</h4>`  
`          <ul className={appStyles.ulApp}>`  
`            {menuItems.map((item) => {`  
`              return (`  
`                <li key={item.id} className={appStyles.liApp}>`  
`                  {item.name} - {item.quantity}`  
`                </li>`  
`              );`  
`            })}`  
`          </ul>`  
`        </>`  
`      )}`  
`      {isChooseFoodPage && <Foods foodItems={menuItems}></Foods>}`  
`    </div>`  
`  </foodItemsContext.Provider>`  
`);`  
`};`  
`export default App;`

我们导入了 Firebase 的身份验证组件和 `logOut` 方法，以便识别用户并将其退出登录。我们还从 firebase-hooks 中导入了 `useAuthState` 钩子，以获取身份验证状态：

```
import { auth, logOut} from "./auth/firebase";
import { useAuthState } from "react-firebase-hooks/auth";
```

我们添加的另一个导入是来自 `react-router-dom` 的 `useNavigate` 钩子。我们需要用它来在用户退出登录后将他们重定向回登录页面：`import { useNavigate } from "react-router-dom";`

此外，我们通过添加 `useEffect` 更新了 React 导入，因为我们需要在初始渲染时检查用户状态：

```
import React, { useEffect, useState } from "react";
```

接下来，我们像在 `Auth` 组件中一样，为 `navigate` 和 `user` 定义了状态变量：

```
const navigate = useNavigate();
const [user, loading, error] = useAuthState(auth);
```

下一行创建了一个状态变量来存储用户的电子邮件地址，以及一个布尔状态变量来区分管理员用户和其他用户：

```
const [userEmail, setUserEmail] = useState("");
const [isAdmin, setIsAdmin] = useState(false);
```

我们更新了 `isChooseFoodPage` 变量的声明，将其初始值设为 `true`，以确保两种类型的用户都先加载点餐页面：

```
const [isChooseFoodPage, setIsChooseFoodPage] = useState(true);
```

接下来，我们添加了 `useEffect` 函数：

```
useEffect(() => {
  if (user) {
    const user = auth.currentUser;
    setUserEmail(user.email);
    if (user.email === "admin@justfood.com") {
      setIsAdmin(true);
    }
  } else {
    navigate("/");
  }
}, [user, loading]);
```

我们使用 `auth` 获取用户对象，然后将用户电子邮件设置到状态变量 `userEmail` 中。我们可以使用这个邮件地址将其显示在屏幕顶部。接着，我们插入了一个条件，检查用户的电子邮件是否等于 `admin@justfood.com`。如果条件为真，我们将 `isAdmin` 变量设置为 `true`。

当用户为空时，它会导航到路径 `/`，这会加载 `Auth` 组件，并显示登录表单。我们添加了一个依赖数组，以便 `useEffect` 仅在需要时执行，就像在 `Auth` 组件中一样。

```


## 修改 JSX

接下来，我们对 JSX 进行修改。在标题 “Just Food Online Shop” 上方，添加以下`<span>`元素。我们将在`App.module.css`中定义样式：

```jsx
<span className={appStyles.signedInMessage}>
  Signed in as {userEmail}
</span>
```

这确保了当用户登录时，应用会显示消息 “Signed in as [user email]”。

接着，我们为 “Availability Check” 按钮添加了条件渲染。如果用户是管理员，则显示用于在 “Availability Check” 和 “Order Food” 之间切换的按钮；否则，不渲染该按钮：

```jsx
{isAdmin && (
  <button
    className={appStyles.toggleButton}
    onClick={() => setIsChooseFoodPage(!isChooseFoodPage)}
  >
    {isChooseFoodPage ? "Availability Check" : "Order Food"}
  </button>
)}
```

这确保了只有管理员用户能看到 “Availability Check” 按钮，进而访问 “Menu Availability” 页面。

最后，我们在页面顶部添加了一个 “Sign Out” 按钮：

```jsx
<button className={appStyles.signOutButton} onClick={logOut}>
  Sign Out
</button>
```

用户会因调用`Firebase`的`logOut`函数而被登出。由于`useEffect`中定义的导航逻辑，用户会被重定向回登录表单。

## 第 9 章 React 后端

在浏览器中查看这些效果之前，请先在`App.module.css`中添加以下两个新类。这些样式用于已登录消息和登出按钮。请参考清单 9-10。

***清单 9-10.*** `App.module.css` – 需要添加的新类

```css
.signOutButton {
  float: right;
  margin: 5px 10px 0px 3px;
  align-items: center;
  padding: 6px 14px;
  border-radius: 8px;
  border: none;
  color: #fff;
  background-color: #367af6;
  cursor: pointer;
}

.signedInMessage {
  color: orange;
  font-weight: 200;
  font-size: 16px;
}
```

借助 Firebase，我们已经为 justfood 应用配置了基本的邮箱-密码身份验证。运行`npm start`并在浏览器中查看应用。默认情况下，你会看到登录表单。点击底部的 “Sign Up” 链接来创建用户。

点击 “Sign Up” 链接后，你将看到姓名字段。该字段在登录表单上不可见。我们先创建管理员账户。输入`admin@justfood.com`作为邮箱，并输入你喜欢的姓名和密码。请参考图 9-6。

![图 9-6](img/index-336_1.jpg)

***图 9-6.** 注册表单*

注册成功后，你的详细信息会保存到数据库，并直接登录。你将看到 “Order Food” 页面，以及 “Availability Check” 和 “Sign Out” 按钮。你会看到显示 “Signed in as admin@justfood.com” 的消息。请参考图 9-7，我已将它们用红色标出。

![图 9-7](img/index-337_1.jpg)

***图 9-7.** 管理员界面*

点击 “Availability Check” 按钮可查看菜单可用性。如果点击 “Sign Out”，你将被登出并重定向到登录页面。点击 “Sign Up” 链接并创建一个客户账户。我创建了`john.smith9@justfood.com`。通过点击 “Sign Up”，你将像之前一样注册并登录到应用。由于你现在不是管理员用户，你不会看到 “Availability Check” 按钮。不过，你可以看到已登录消息和 “Sign Out” 选项。详情请见图 9-8。

![图 9-8](img/index-338_1.jpg)

***图 9-8.** 客户界面*

由于你不是管理员用户，因此无权访问 “Menu Availability” 页面。

现在登出，然后使用管理员账户登录。这次你将使用默认的登录表单。你无需再次注册，因为已经拥有账户。

此时 “Availability Check” 按钮应可见，点击它将把你带到 “Menu Availability” 页面。这样，我们就完成了用户的身份验证和授权。如果返回 Firebase 并检查 “Authentication” 和 “Database” 部分，你可以看到所有已注册用户的详细信息。

![图 9-9](img/index-339_1.png)



# Firebase 功能特性

Firebase 内置了数据验证功能。例如，如果您尝试再次注册相同的用户邮箱，比如`john.smith9@justfood.com`，系统会提示该邮箱已存在。如果您尝试使用错误密码登录，则会弹出密码错误的警告。

比如下面我以 John Smith 的身份输入了错误密码，就收到了错误提示。详情请参考图 9-9。

**图 9-9.** 登录表单与身份验证错误

我们当然可以将这些错误信息转换成更友好的用户界面。不过在本节中，我们专注于学习如何在 React 中实现基本的邮箱密码身份验证与授权。

我们可以利用 Firebase 构建更复杂的验证和安全规则。通过 Firebase，我们可以实现“忘记密码”功能，以及使用谷歌、Facebook 等不同账号登录的认证方式。此外，还有许多像 Auth0 这样的后端服务可用于实现身份验证。这部分内容留待您自行探索。

## HTTP 交互

到目前为止，我们讨论了如何使用后端服务对 React 应用进行身份验证。本节我们将探讨如何在 React 中与后端 API 进行通信。API 是一种接口，通过它两个应用程序可以实现相互通信。API 使得应用的前端和后端能够进行数据交换。我们可以通过 API，从使用 React、Angular 等技术构建的前端应用中消费数据。

假设您有一些数据托管在服务器上。您希望将这些数据显示在 React 应用中，并希望能通过该应用更新这些数据。在 React 中有许多库可以实现这一目的。这里我们来看一下 Axios。Axios 是一个库，我们可以用它从浏览器发起 HTTP 请求。

我们来看一个例子。我们将创建一个应用，允许我们输入员工的姓名和职位。然后该应用会显示员工的姓名、职位、ID 以及创建时间。此外，该应用还会显示经理的姓名。我们将使用`https://reqres.in`来模拟 API 请求。

按照前几章的步骤，访问`https://codesandbox.io`并创建一个新的 React CodeSandbox。默认情况下，它会创建`App.js`。请参考清单 9-11。更新`App.js`的代码。接下来我们将详细解析这段代码。

**清单 9-11.** `App.js` – 员工信息应用

```javascript
import "./styles.css";
import axios from "axios";
import { useState } from "react";
import { format, parseISO } from "date-fns";

const fieldStyle = {
  marginTop: "20px",
  float: "left",
  width: "70%",
  fontSize: 20
};

const buttonStyle = {
  marginTop: "20px",
  backgroundColor: "lightBlue",
  width: "30%",
  fontSize: 20,
  cursor: "pointer",
  marginRight: "20px"
};

function App() {
  const [name, setName] = useState("");
  const [role, setRole] = useState("");
  const [display, setDisplay] = useState("");

  const submit = () => {
    axios
      .post(`https://reqres.in/api/users`, { name: name, job: role })
      .then((res) => {
        setDisplay(
          `${name} is appointed as ${role} on ${format(
            parseISO(res.data.createdAt),
            "dd-MMM-yyyy"
          )} with ID ${res.data.id}`
        );
        console.log(res.data);
      });
  };

  const getManagerName = () => {
    axios.get(`https://reqres.in/api/users/2`).then((res) => {
      console.log(res.data);
      setDisplay(
        `${res.data.data.first_name} is the manager. The contact email
        is ${res.data.data.email}.`
      );
    });
  };

  return (
    <div style={{ width: "100%" }}>
      <input
        placeholder="Name"
        value={name}
        style={fieldStyle}
        onChange={(e) => setName(e.target.value)}
      />
      <input
        placeholder="Role"
        value={role}
        style={fieldStyle}
        onChange={(e) => setRole(e.target.value)}
      />
      <button style={buttonStyle} onClick={submit}>
        Submit
      </button>
      <button style={buttonStyle} onClick={getManagerName}>
        Get Manager name
      </button>
      <br />
      {display && <label style={fieldStyle}> {display}</label>}
    </div>
  );
}

export default App;
```



# 第 9 章 React 后端交互

作为第一步，我们需要安装 `axios` 包。同时，还需要安装 `date-fns` 包来格式化日期。在 CodeSandbox 中，你可以通过在“添加依赖项”框中输入来安装这些包。在实际项目中，你可以使用以下命令并在 VS Code 终端中运行：

```
npm install axios date-fns
```

我们创建了一个包含两个输入字段的表单：姓名和角色。当用户填写详细信息并点击“提交”按钮时，会调用 `submit` 方法：

```
const submit = () => {
  axios
    .post(`https://reqres.in/api/users`, { name: name, job: role })
    .then((res) => {
      setDisplay(
        `${name} 被任命为 ${role}，任命日期为 ${format(
          parseISO(res.data.createdAt),
          "yyyy-MM-dd"
        )}，ID 为 ${res.data.id}`
      );
      console.log(res.data);
    });
};
```

使用此方法，我们向 `reqres.in` 发起了一个 HTTP POST 请求。我们以 JSON 格式提交了 `name` 和 `role`。它会创建用户，并返回一个包含 `name`、`role`、`id` 和创建时间的数据对象。然后我们格式化数据并将其显示在标签上。

我们还有另一个名为“获取经理”的按钮，点击后只会显示一个人的姓名和电子邮件。我们通过向 `https://reqres.in` 发起 HTTP GET 请求来实现这一点。当我们指定用户 ID（`2`）时，它会返回用户详细信息：

```
const getManagerName = () => {
  axios.get(`https://reqres.in/api/users/2`).then((res) => {
    console.log(res.data);
    setDisplay(
      `${res.data.data.first_name} 是经理。联系邮箱是
${res.data.data.email}。`
    );
  });
};
```

如图 9-10 所示，我提交了一个用户，它返回了详细信息。我在控制台上高亮显示了返回的数据对象。请尝试使用“提交”和“获取经理”这两个按钮。

![](img/index-344_1.jpg)

**图 9-10.** 从 React 发送 HTTP 请求

对于 POST 请求，我们使用 `https://reqres.in/api/users` 作为端点，并以 JSON 格式作为输入。对于 GET 请求，我们使用 `https://reqres.in/api/users/2` 作为端点。我们使用 `axios` 包来发起这些 HTTP 请求。我们看了一个从 API 创建和检索数据的简单示例。你也可以更新和删除数据。在使用 Axios 或其他任何库发起 HTTP 请求时，你还可以设置身份验证头信息。

## Redux

Redux 是一个在前端应用程序中用于状态管理的库。Redux 并非 React 所独有。你可以将其与任何其他库或框架（如 Angular、Vue 或纯 JavaScript）一起使用。

Redux 创建一个全局状态，该状态可以在 React 应用的独立组件之间共享。Redux 的基础建立在以下四个概念之上：

1.  **Store（存储）**：Store 保存应用的全局状态。与我们之前使用 Context API 类似，我们可以将应用的根组件包装在一个以 store 作为 prop 的 provider 标签中。这允许应用的所有组件访问该 store。

2.  **Action（动作）**：动作对象是访问 store 的门户。应用中的任何组件都可以通过此对象访问 store。动作对象有两个属性——`type` 和 `payload`——其中 `type` 描述要执行的动作，`payload` 包含要更改的数据。

3.  **Reducer（归约器）**：归约器函数接收当前状态和动作。然后它根据动作更改状态并返回新状态。

4.  **Dispatch（分发）**：Redux store 的 `dispatch` 方法是携带动作对象的方法。要更新状态，我们调用以动作对象作为参数的 `dispatch` 方法。

**注意** `action`、`dispatch` 和 `reducer` 的概念与我们之前学过的 `useReducer` 钩子相同。如需回顾，请参阅第 [8](https://doi.org/10.1007/978-1-4842-8294-6_8) 章的 “useReducer” 部分。如需回顾 Context API 和 provider 组件，请参阅第 [5](https://doi.org/10.1007/978-1-4842-8294-6_5) 章的 React Context 部分。

Redux 需要两个包：`redux`，它是 Redux 的主库，用于



### 状态管理与 Redux 集成

### 使用 Redux 与 React 实现待办事项应用

`state management`和`react-redux`，它连接了`Redux store`与`React`组件。

让我们创建一个应用来演示如何将`Redux`与`React`应用集成。我们将创建一个待办事项应用，用户可以输入任务并显示在待办列表中。请访问：

[`codesandbox.io`](https://codesandbox.io) 并创建一个新的`React sandbox`。添加`redux`和`react-redux`作为依赖项。如果你在`VS Code`中工作，使用以下命令安装这些包：

```
npm install redux redux-react
```

让我们从更新`index.js`开始，设置`store`。将列表 9-12 中的代码复制到`index.js`中。

***列表 9-12.*** `index.js` – 待办事项应用

```
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";
import { createStore } from "redux";
import { Provider } from "react-redux";

const reducer = (state = [{ name: "Meeting at 9" }], action) => {
  switch (action.type) {
    case "addNewTask":
      return [...state, action.payload];
    default:
      return state;
  }
};

const store = createStore(reducer);

const rootElement = document.getElementById("root");
const root = createRoot(rootElement);
root.render(
  <StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </StrictMode>
);
```

让我们看一下上述代码。我们从`redux`导入了`createStore`，从`react-redux`导入了`Provider`。`createStore`帮助我们创建`store`，`Provider`将这个`store`连接到应用的所有组件：

```
import { createStore } from "redux";
import { Provider } from "react-redux";
```

下一步是定义`reducer`函数。`reducer`接受`state`和`action`作为参数。我们用一个对象数组初始化了`state`。该数组最初包含一个带有属性`name`和值`Meeting at 9`的对象项：

```
const reducer = (state = [{ name: "Meeting at 9" }], action) => {
  switch (action.type) {
    case "addNewTask":
      return [...state, action.payload];
    default:
      return state;
  }
};
```

如果`action type`是`addNewTask`，我们将`payload`追加到数组并返回更新后的`state`。默认情况下，我们设置`reducer`返回当前`state`。这意味着在初始渲染时，它会返回数组的初始状态。最初，数组中包含一个任务名称为`Meeting at 9`的项。

接下来，我们使用以下代码创建了一个`Redux store`：

```
const store = createStore(reducer);
```

最后，我们将`App`组件包裹在`Provider`组件内部，这使得`Redux store`可供任何需要访问`Redux store`的嵌套组件使用。

通过将`App`组件包裹在`Provider`中，我们确保了应用的所有组件都能访问`store`：

```
const rootElement = document.getElementById("root");
const root = createRoot(rootElement);
root.render(
  <StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </StrictMode>
);
```

现在，按照列表 9-13 更新`App.js`。让我们在代码之后进行探索。

***列表 9-13.*** `App.js` – 待办事项应用

```
import { useState } from "react";
import { connect } from "react-redux";

function App(props) {
  const [task, setTask] = useState("");

  const handleClick = () => {
    props.dispatch({
      type: "addNewTask",
      payload: { name: task }
    });
    setTask("");
  };

  return (
    <>
      <h2> 添加任务 </h2>
      <input
        type="text"
        value={task}
        onChange={(e) => setTask(e.target.value)}
      />
      <br />
      <br />
      <button onClick={(e) => handleClick(e)}>
        添加
      </button>
      <hr />
      <h2>待办列表 </h2>
      <ul>
        {props.tasks.map((task) => (
          <li key={task.name}>{task.name}</li>
        ))}
      </ul>
    </>
  );
}

const mapStateToProps = (state) => {
  return { tasks: state };
};

export default connect(mapStateToProps)(App);
```

我们做的第一件事是从`react`导入`useState`，从`react-redux`导入`connect`。`connect`函数用于将`React`组件连接到`store`：

```
import { useState } from "react";
import { connect } from "react-redux";
```

接下来，我们定义了一个名为`task`的状态变量：

```
const [task, setTask] = useState("");
```



# 现在让我们来看看返回函数中的 JSX 元素

我们有一个输入文本框，用户可以在其中输入任务名称，然后点击按钮。按钮文本为`Add`。在它下方是一个菜单列表，即`<ul>`标签，用于显示已添加的任务。

接着，我们创建了一个名为`mapStateToProps`的函数。如果指定了`mapStateToProps`函数，组件就会订阅 store 的更新。该函数会返回当前的状态对象，并将其添加到我们定义它的组件的 props 中：

```
const mapStateToProps = (state) => {
  return { tasks: state };
};
```

在我们的应用中，该函数返回我们在`index.js`中定义的对象数组。因此，`App` 组件的 props 现在包含了该数组的初始状态。我们可以通过`props.tasks`来访问它。我们使用这些任务来创建`<ul>`标签内的菜单项：

```
<ul>
  {props.tasks.map((task) => (
    <li key={task.name}>{task.name}</li>
  ))}
</ul>
```

所以，列表初始时包含一个项目，即`Meeting at 9`。

点击按钮时，会调用`handleClick`函数。在`handleClick`内部，我们将 action 对象作为参数传递给`dispatch`函数。该 action 对象的`type`为`addNewTask`，并将输入的任务名称作为 payload。

我们还添加了一行代码，通过将变量`task`设置为空来清空输入框：

```
const handleClick = () => {
  props.dispatch({
    type: "addNewTask",
    payload: { name: task }
  });
  setTask("");
};
```

![](img/index-350_1.jpg)

`dispatch`函数会调用 reducer，从而更新状态。我们在`index.js`中定义了 reducer 函数。由于`App`组件订阅了 store 的更新，`tasks` prop 会随着新状态更新，从而刷新待办事项列表。

最后一步是在导出前，用`connect()`函数包裹`App`组件。这是将组件连接到 store 所必需的。`connect`函数接收`mapStateToProps`作为参数：

```
export default connect(mapStateToProps)(App);
```

简而言之，这就是 Redux 的工作方式。如果你在 CodeSandbox 中执行代码，会看到初始时的默认任务。当你添加新任务后，就能看到更新后的待办事项列表。请参考图 9-11。

***图 9-11.** Redux with React*

Redux 是一个庞大的主题。在本节中，我们仅通过一个简单示例来理解 Redux 是什么。这将帮助你入门 Redux。既然我们现在已经有了 React Hooks 和 Context API，在大多数应用中就不再需要 Redux 了。尽管如此，它在管理复杂应用的状态时仍然非常有用。

此外，它还通过 DevTools 提供了强大的调试功能，并支持使用中间件。

**注意** 你可以通过本书的产品页面访问 Github 仓库查看项目代码：[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)。与路由、HTTP 请求和 Redux 相关的应用代码位于第 [9](https://doi.org/10.1007/978-1-4842-8294-6_9) 章 ➤ projects 下。你还可以在第 [9](https://doi.org/10.1007/978-1-4842-8294-6_9) 章 ➤ projects 下访问添加了身份验证功能的 just-food 项目。

## 本章小结

本章主要关注 React 如何与后端服务交互。

在此之前，你学习了路由以及如何在一个多页 React 应用中设置导航。

下一节详细探讨了身份验证。我们首先配置了 Firebase，并在 Firebase 和我们的 just-food 应用之间建立了通信通道。然后，我们实现了登录、注册和注销组件。通过实现身份验证，我们改进了 just-food 应用。

接着，我们讨论了 React 应用如何消费 REST API。我们创建了一个可以通过 HTTP 请求和 Axios 检索和创建数据的应用。我们使用`reqres.in`创建了模拟 API。最后，我通过一个示例解释了 Redux 的工作原理。

本章力求以简单易懂的方式阐述上述概念，以便你能掌握学习并在此基础上进行构建。我们是否已进入 React 学习的尾声？显然不是。我们只是临近本书——《Just React》的结尾。但在讨论一些新的“反应”之前，我们不会结束！最后一章将介绍 React 18 令人兴奋的新特性。

# 第 10 章

# 全新“反应”

在最后一章中，我们将讨论 React 18 的新特性。React 18 的主要关注点是并发特性和性能改进。React 18 于 2022 年 3 月发布。包括 Redux 库在内的大多数依赖包都已经提供了兼容 React 18 的版本。本书中的所有项目都使用了 React 18。

我们将首先讨论新的 Root API 以及 React 18 中的新渲染方式。然后，我们将继续讨论新版 React 的并发行为。我将向你介绍并发特性，重点介绍 Transition 和流式服务端渲染（SSR）。在下一节中，我们将通过一个示例应用来回顾自动批处理。在本章结尾，我们将概述更新的严格模式以及 React 18 新增的 Hooks。

本章将使你了解最新的 React 特性，并为升级现有项目做好准备。

## 新的 Root 与新的渲染方式

我们渲染根组件的方式已经改变了。让我们通过一个例子来看看这个变化。我们先用 React 17 创建一个应用。访问 [`codesandbox.io`](https://codesandbox.io) 并创建一个新的 React sandbox。默认情况下，它会使用 React 18 创建项目。点击依赖项框，将`react`和`react-dom`的包版本都更改为`17.0.2`。

请参考图 10-1。

© Hari Narayn 2022
H. Narayn, *Just React!*, [`doi.org/10.1007/978-1-4842-8294-6_10`](https://doi.org/10.1007/978-1-4842-8294-6_10#DOI)

![](img/index-353_1.png)

***图 10-1.** 使用 React 17*

关于如何更改`react`包的版本，请参阅图 10-2。同样，将`react-dom`的版本也改为`17.0.2`。之后，将清单 10-1 中的代码复制到`index.js`文件中并保存。

***清单 10-1.*** `index.js` – React 17 Root API

```
import { StrictMode } from "react";
import ReactDOM from "react-dom";
import App from "./App";

const rootElement = document.getElementById("root");
ReactDOM.render(
  <StrictMode>
    <App />
  </StrictMode>,
  rootElement
);
```

![](img/index-354_1.jpg)

***图 10-2.** 升级到 React 18*

如你所见，应用运行没有问题。现在，尝试通过将依赖包版本切换回`18.0`来升级到 React 18。控制台会出现一条警告。

从警告中可以看出，`ReactDOM.render`在 React 18 中已不再支持。相反，我们需要使用`createRoot`。现在，用下面清单 10-2 中的代码替换`index.js`。

***清单 10-2.*** `index.js` – React 18 Root API

```
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

const rootElement = document.getElementById("root");
const root = createRoot(rootElement);
root.render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

点击 CodeSandbox 浏览器上的刷新图标。警告消失了。比较清单 10-1 和 10-2。你可以看到，新的 Root API 使用`ReactDOM.createRoot`，而旧的 API 使用`ReactDOM.render`。在旧的 API 中，必须将根元素传递给 render 方法，但现在已经不再需要了。

新的 API 提供了对 React 18 并发特性的支持。

## React 并发



# 从 React 18 开始，并发将成为 React 的常态

通过升级到 React 18 并使用新的 Root API，我们具备了 React 的并发特性。

让我用一个现实世界的例子来解释并发的概念。想象一个场景：你要去一家繁忙的餐厅吃晚饭，同时还需要完成当天的一些工作。你有两个选择。选项 1 是先吃完饭，回家，然后完成工作。这可能会推迟你的睡眠时间。选项 2 是点好餐，在等待时开始工作。如果你在完成工作之前饭菜就准备好了，那就停下工作，等你回家后再继续。这样可以帮助你节省一些时间，早点睡觉。

在这种情况下，你有两个任务：任务 1 是吃晚饭，任务 2 是完成工作。任务 1 是优先事项，但你也想在当天完成任务 2。使用选项 1，你可以按顺序完成这些任务。使用选项 2，你可以在任务 1 进行时开始任务 2。当任务 1 需要你的注意时，比如饭菜上桌了，你可以中断任务 2 并完成任务 1。完成任务 1 后（即你回到家时），你可以从之前中断的地方继续任务 2 并完成它。这样，你就可以节省一些时间，早点睡觉。

所以这里的选项 2 就是任务的并发执行。在此之前，在 React 中，一旦一个事务开始，我们就无法中断它。例如，想象一下当你点击一个按钮时，对元素 A 和 B 进行了两次状态更新。React 会将这些状态更新批处理在一起。它会一次性更新文档对象模型（DOM）。因此，用户界面（UI）会同时对这两个元素进行渲染。我们无法告诉 React 稍后再渲染元素 A。随着 React 18 的到来，这种情况发生了改变。它引入了并发特性。并发渲染提高了应用程序的性能。在下一节中，让我们看看 React 18 的并发特性。

# 第 10 章 新反应

### 放慢 React 以加快响应

默认情况下，React 渲染一个一致的用户界面（UI）。UI 会同时对所有元素进行渲染。但有时，通过在不同时间渲染元素来引入不一致性可能会有所帮助。使用并发渲染，我们可以实现这种不一致的 UI 渲染。React 18 引入了过渡（transition）和延迟（deferring）的并发特性。

UI 更新可以分为两类：紧急更新和非紧急更新。有时，紧急更新很轻量，而非紧急更新很繁重。可以让非紧急更新暂缓，而让紧急更新优先进行。这使应用响应更迅速、效率更高。我们可以通过一个名为 `startTransition` 的 API 来实现这一点。非紧急更新被称为过渡（transitions）。

让我通过创建一个示例来解释。我们将创建一个应用，用户可以在其中搜索一个关键词，它会返回大约 10000 条结果。我们将设置随机文本来返回 10000 个随机结果。将以下代码复制到我们之前创建的应用的 `App.js` 文件中。

在这个示例中，我们将创建一个允许用户搜索关键词并返回 10000 条结果的应用。我们将为每条结果设置随机文本。前往 CodeSandbox 并打开我们在“新的 Root 和新的渲染方式”一节中创建的应用，或者创建一个新的 Sandbox 应用。将以下清单 10-3 中的代码复制到 `App.js` 中。

***清单 10-3.*** `App.js` – 使用过渡之前

```javascript
import "./styles.css";
import { useState } from "react";

export default function App() {
  const [text, setText] = useState("");
  const [result, setResult] = useState();

  const handleChange = (event) => {
    const searchedFor = event.target.value;
    setText(searchedFor);
    const results = Array.from(Array(10000), (_, index) => {
      const randomTextPara1 = [...Array(100)]
        .map((i) => (~~(Math.random() * 36)).toString(36))
        .join("");
      const randomTextPara2 = [...Array(100)]
        .map((i) => (~~(Math.random() * 36)).toString(36))
        .join("");
      return (
        <li key={index}>
          <h3>结果 {index + 1}:</h3>
          <p>
            <strong>{searchedFor}</strong> - {randomTextPara1}
          </p>
          <p>{randomTextPara2}</p>
        </li>
      );
    });
    setResult(<ul>{results}</ul>);
  };

  return (
    <>
      <input type="text" value={text} onChange={handleChange} />
      {result}
    </>
  );
}
```

在这个应用中，我们有一个文本框，用户可以在其中输入关键词。一旦用户输入，我们就会更新状态，使文本出现在文本框中。之后，我们通过创建一个包含 10000 条随机结果的数组来执行一个模拟搜索。每条结果包含两个段落，每个段落有 100 个单词。最后，我们将结果值作为一个菜单列表设置给状态变量 `result`。我们将这个菜单列表显示在搜索文本框旁边。

假设你想搜索“React”。当你输入“R”时，你无法立即看到搜索结果，因为遍历 10000 个项目需要时间。你对此可以接受，因为你只想在输入完整个单词“React”后才看到结果，并且不介意再等几秒钟来看到结果。

然而，你希望在输入每个字符时都能看到它们，但由于 React 一致性的 UI 行为，这并没有发生。结果菜单列表的渲染尚未完成，因此它也没有渲染文本框。这里的繁重且非紧急的 UI 更新是搜索结果。轻量且紧急的 UI 更新是在文本框中显示输入的字符。尽管紧急更新本身很轻量，但对繁重 UI 更新的等待却拖慢了它。

这时 `startTransition` API 就可以介入并提供帮助。更新 `App.js` 中的导入语句以包含 `startTransition`：

```javascript
import { useState, startTransition } from "react";
```

接下来，像这样将结果状态更新包裹在 `startTransition` 方法内。这将告诉 React 将其视为非紧急更新：

```javascript
startTransition(() => {
  setResult(<ul>{results}</ul>);
});
```

当用户输入下一个字符时，React 会中断此更新，并渲染已更新的那部分 UI。在这里，它会显示已更新的文本框值，因为其状态已经更新。

如果你返回屏幕并输入“React”或任何其他单词，你将看到字符随着你的输入而出现。等待几秒钟后，结果将出现。如果我们想在等待期间让用户知道搜索结果正在加载，该怎么办？

为此，有一个名为 `useTransition` 的 Hook。让我们添加它。我们可以从这个 Hook 中提取一个名为 `isPending` 的变量，也可以从中提取 `startTransition` 方法。让我们更新 `App.js`。更新导入语句，移除 `startTransition` 方法并添加 `useTransition` Hook：

```javascript
import { useState, useTransition } from "react";
```

在现有状态变量声明之上添加以下声明：

```javascript
const [isPending, startTransition] = useTransition();
```

现在，更新 return 语句以包含一个带有加载消息的段落元素：

```javascript
return (
  <>
    <input type="text" value={text} onChange={handleChange} />
    {isPending && (
      <p>
        <strong>结果正在加载...</strong>
      </p>
    )}
    {!isPending && result}
  </>
);
```

仅此而已。现在你可以看到加载消息，直到搜索结果出现。结果出现后，消息消失。`isPending` 变量在结果加载期间为 `false`，在结果加载完成后变为 `true`。

图 10-3 显示了 CodeSandbox 中的代码执行情况。

***图 10-3.** 过渡 API 和 Hook*

**注意：** 你可以在 GitHub 仓库（`https://github.com/Apress/Just_React`）的 Chapter 10 ➤ projects ➤ 4. transition 文件夹下查看包含过渡的完整应用组件代码。



# React 18 并发特性详解

### `useDeferredValue`

`useDeferredValue` 是 React 18 的另一个并发特性。使用它，你可以延迟某个状态变量的值一段时间。在此期间，React 会显示该变量的旧值：

```jsx
import { useDeferredValue } from 'react';

const deferredValue = useDeferredValue(value, {
  timeoutMs: 5000
});
```

### 基于 `Suspense` 的服务端渲染

基于 `Suspense` 的服务端渲染（SSR）是 React 18 的关键特性之一，它可以大幅提升应用程序的性能。

在单页应用（SPA）中采用客户端渲染（CSR）时，要看到页面上的任何内容，我们需要等待整个 JavaScript（JS）在浏览器中执行完毕。在此之前，页面将是一片空白。对于大型应用来说，渲染耗时较长，会导致糟糕的用户体验。

服务端渲染是一种技术：我们在服务端将 React 组件生成 HTML，然后发送给客户端。这样用户无需等待客户端 JavaScript 执行，因为他们已经可以看到服务端发来的 HTML。

在 React 18 之前，服务端渲染会将整个 React 应用编译成 HTML，再发送给客户端。对于大型应用，由于服务端响应体积及其在客户端的渲染耗时，这同样会导致性能问题。

你可能有一些页面组件可以稍后加载。新的 Streaming SSR 特性允许你将这些组件放入 `Suspense` 组件中。这意味着服务端会优先为重要组件生成 HTML 并发送给客户端。这使得浏览器客户端在挂起组件的渲染工作仍在进行时，就能在页面上显示部分 HTML。

在服务端发送初始响应后，客户端会继续从 SSR 流接收更新。那些在过程中被挂起的组件会在服务端完成渲染，并流式传输到客户端。应用可以在所有功能准备就绪前就显示 HTML，这使得应用加载更快。

**注意：** 我们在第 [5](https://doi.org/10.1007/978-1-4842-8294-6_5) 章“React Lazy 和 Suspense”一节中看到了一个客户端渲染（CSR）中使用 `Suspense` 的例子。`Suspense` 在 SSR 中的工作方式类似。在 SSR 中，用于实现基于 `Suspense` 的 SSR 的 `react-dom/server` API 是 `renderToPipeableStream` 和 `renderToReadableStream`。

### React 水合（Hydration）

当你使用 SSR 时，还需要了解 React 水合（Hydration）。水合类似于渲染，但又有所不同。在渲染过程中，我们将组件渲染到一个空的 DOM 上。在水合过程中，DOM 已经渲染好了。然后，我们将事件监听器等功能附加到 DOM 中已经渲染好的 HTML 上。如果你使用 SSR，服务端会在初始渲染时渲染你的 HTML 页面，你可能需要为它添加功能。`hydrateRoot` 方法用于为已渲染的 HTML 添加事件监听器。使用客户端渲染（CSR）时，我们通过 `render` 方法将一切都渲染在一起。

水合仅适用于 SSR。例如，在客户端渲染中，当你初始渲染 HTML 到 DOM 时，可以这样写：

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

const rootElement = document.getElementById("root");
const root = createRoot(rootElement);
root.render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

当你使用水合时，它期望 DOM 中已经存在一个服务端渲染的 HTML。然后，你可以使用 `hydrateRoot` 方法向其添加内容，如下所示：

```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App";

const container = document.getElementById("App");
const root = ReactDOM.hydrateRoot(container,
  <StrictMode>
    <App />
  </StrictMode>
);
```

这里的 `container` 预期是已经存在的，并且需要由服务端渲染。

**注意：** 这里我们不会深入讨论服务端渲染的细节。本节的目的是概述 React 18 中 SSR 的变化。到目前为止，我们在这本书中还没有讨论过 SSR。它之前并不流行，因为没有太多优势。然而，随着 React 18 引入 Streaming SSR，SSR 现在成为了某些 React 应用的一个绝佳选择。

### Streaming SSR 与逐步水合

在 React 18 之前，整个应用的水合必须在客户端从服务端获取整个页面并渲染之后才开始。结果，用户必须等到整个应用水合完成才能与页面交互。因此，用户必须等待那些不那么重要的组件加载完毕，才能与另一个组件交互。如果这些不那么紧急的组件加载缓慢，将会对用户体验产生显著影响。

假设你有一个文章页面，提供了对每篇文章进行编辑和反馈的选项。反馈组件加载时间较长。用户想要先阅读和编辑文章，然后再添加反馈。当我们使用 React 17 及更早版本时，用户必须等待所有组件渲染并水合完成。如果我们能先加载文章组件，再加载反馈组件，效果会更好。

当我们使用 Streaming SSR 时，它允许水合逐步进行。首先对页面初始渲染的组件进行水合。然后用户可以与之交互。在整个页面水合完成后，用户才能与整个页面交互。

在前面的例子中，我们可以将反馈组件包裹在一个 `Suspense` 中。这样文章组件会先被渲染和水合。用户可以在反馈加载的同时阅读和编辑文章。反馈组件可以稍后加入。这就是基于 `Suspense` 的 Streaming SSR 带来的效率提升。这是 React 18 的并发特性之一。

#### React 18 之前：
- 必须先获取所有内容，才能加载任何东西。
- 必须先加载所有内容，才能水合任何东西。
- 必须先水合所有内容，才能与任何东西交互。

#### React 18 及以后：
- 可以在获取所有内容之前，加载你希望的部分内容。
- 可以水合你已加载的内容。
- 可以与你已水合的内容进行交互。

### 自动批处理（Automatic Batching）

自动批处理是指 React 将多个状态更新分组到一次重新渲染中，以获得更好的性能。即使在 React 18 之前，React 在事件处理程序内部也会对状态更新进行批处理。例如，如果你在按钮点击时进行两次或更多次状态更新，组件只会重新渲染一次。

我们将创建一个应用，其中包含一个按钮和一个旁边的 `<span>` 元素。当我们点击按钮时，按钮的背景色应在两种颜色之间切换。此外，`<span>` 元素应显示我们点击按钮的次数。

在 CodeSandbox 中创建一个新的沙箱。首先，按照第一部分所述，将 React 降级到 17。将 `react` 和 `react-dom` 包更新到版本 `17.0.2`，并将列表 10-1 中的代码复制到 `index.js` 中，因为 React 17 需要旧的根 API 代码。

更新 `App.js` 如列表 10-4 所示。

***列表 10-4.*** `App.js` – 自动批处理，事件处理程序

```jsx
import { useEffect, useState } from "react";

const App = () => {
  const [number, setNumber] = useState(0);
  const [bg, setBg] = useState("lightgreen");

  useEffect(() => {
    if (number) console.log("The Component Rendered!");
  });

  const handleOnClick = () => {
    setNumber(number + 1);
    setBg((color) => !color);
  };

  return (
    <>
      <button
        style={{ backgroundColor: bg ? "orange" : "lightgreen" }}
        onClick={() => {
          handleOnClick();
        }}
      >
        Change Color
      </button>
      <br />
      <span>Changed color {number} times</span>
    </>
  );
};

export default App;
```

在这个例子中，我们有一个按钮，其颜色在浅绿色和橙色之间切换。


  
此外，我们还有一个用于显示按钮颜色更改次数的 `<span>` 元素。在 `useEffect` 方法中，我们向控制台输出消息 "The Component Rendered"。请注意，我们这里没有给 `useEffect` 指定任何依赖数组，因为我们需要在每次重新渲染后调用它，而不是在首次渲染时调用。为了跳过首次渲染，我们添加了一个条件。  

在初始渲染期间，该数字为零，因此会跳过控制台日志记录。点击按钮时，我们会更改 `number` 和 `bg` 的状态，这是两个状态更新。  

然而，如果你点击按钮并查看控制台，你会发现组件只重新渲染了一次。请参考图 10-4 。  

![](img/index-365_1.jpg)  

***图 10-4.** 状态更新批处理*  

即使多次点击按钮，你也会发现每次点击按钮只发生一次重新渲染。这证明了 React 17 对事件处理器具有这种自动批处理能力。  

那么其他场景呢？比如 `setTimeout`，或者当我们在第 [9](https://doi.org/10.1007/978-1-4842-8294-6_9) 章使用 Axios 从 API 调用中获取数据时，如果想要执行多个状态更新。让我们看一个使用 `setTimeout` 的例子。  

在 `return` 函数上方添加一个 `setTimeout` 函数：  

```
setTimeout(() => {
  setNumber(number + 1);
  setBg((color) => !color);
}, 5000);
```  

这些状态更新与我们在按钮点击时所做的完全相同。现在，颜色和 `number` 每 5 秒自动更改一次。如果你查看控制台，你会发现每次调用 `setTimeout` 时，组件都会重新渲染两次。  

请参考图 10-5.  

![](img/index-366_1.jpg)  

![](img/index-366_2.jpg)  

***图 10-5.** 在 `setTimeout` 中无批处理*  

在旧版本的 React 中，批处理能力仅限于事件处理器。请将 `react` 和 `react-dom` 包升级到 React 18。同时更新 `index.js` 代码以反映新的 Root API。请参考代码清单 10-2 。  

一旦升级到 React 18，你会发现状态更新现在已被批处理，并且每次 `setTimeout` 调用只发生一次重新渲染。React 18 会批处理所有状态更新，无论它们发生在何处。它对事件处理器、原生事件处理器、`setTimeout`、API 回调等中的状态更新都进行批处理。见图 10-6 。  

***图 10-6.** React 18 中的自动批处理*  

如果你让屏幕保持几分钟，你会观察到颜色更改的次数与组件重新渲染的次数完全一致。  

有时，一个状态更新可能依赖于另一个，我们需要为每次更新重新渲染页面。如果存在这些场景，从 React 17 项目升级可能会导致代码中断。我们该如何修复这个问题？  

React 18 对此的答案是 `flushSync` API。`flushSync` 可防止自动批处理。如果我们在某个特定状态更新中使用 `flushSync`，它将触发该更新的重新渲染。  

现在让我们修改 `App.js` 来看看它是如何工作的。首先，从 `react-dom` 导入 `flushSync`：  

```
import { flushSync } from "react-dom";
```  

然后，将 `setTimeout` 方法更新如下：  

```
setTimeout(() => {
  flushSync(() => {
    setNumber(number + 1);
  });
  flushSync(() => {
    setBg((color) => !color);
  });
}, 5000);
```  

现在，你可以看到每次状态更新都会发生重新渲染。请参考图 10-7.  

![](img/index-368_1.jpg)  

***图 10-7.** 刷新自动批处理*  

仅在无法避免的特定情况下使用 `flushSync`。否则，就让出色的自动批处理功能继续保持吧。  

## “过于严格”模式  

作为 React 18 的一部分，它引入了一种新的严格模式行为。这有助于发现组件潜在的副作用问题。在新增的并发特性下，这些问题可能更加显著，而更新后的严格模式有助于解决这些问题。首次挂载的组件会被卸载并重新挂载。这会在第二次挂载时恢复之前的状态。严格模式检查仅在开发模式下运行，因此不会影响生产构建。严格模式与片段（Fragments）类似，不会渲染出可见的 UI。当你创建 React 18 项目时，你会看到 `App` 组件默认被包裹在严格模式中。  

访问 [`github.com/reactwg/react-18/discussions/19#:~:text=With%20the%20release%20of%20React`](https://github.com/reactwg/react-18/discussions/19#:~:text=With%20the%20release%20of%20React) 可以了解关于此主题的详细讨论。  

## 新的“钩子（Hookies）”  

除了我们讨论过的 `useTransition` 和 `useDeferredValue` 之外，React 18 还引入了三个新的 Hooks：  

1. **`useId`**：正如我们之前讨论的，React 18 的服务器端渲染有所变化。服务器会根据我们如何设置 `Suspense` 优先发送 HTML，水合（Hydration）也逐步进行。为了避免水合不匹配，我们需要在服务器和客户端都生成唯一 ID。`useId` 钩子可以用于此目的。  

2. **`useSyncExternalStore`**：React 18 引入了一个名为“撕裂（tearing）”的潜在问题。撕裂是指由于并发渲染，UI 对同一状态显示出不同的值。当我们使用像 Redux 存储这样的外部状态管理工具时，UI 可能对同一数据显示两个不同的值。当我们使用 `startTransition` 方法包裹存储更新时，可能会发生撕裂。`useSyncExternalStore` 钩子通过强制对存储的更新为同步来消除此问题。此 Hook 被推荐用于任何与 React 外部状态集成的库。  

3. **`useInsertionEffect`**：CSS-in-JS 库可能会生成打算插入到 DOM 中 `<style>` 标签里的新样式规则。在 React 18 中，由于并发渲染，这些注入可能会引起问题，因为 React 会在渲染过程完成之前与浏览器交互。`useInsertionEffect` 解决了这个问题。此钩子与 DOM 渲染并发运行，并在浏览器显示 DOM 更改之前被调用。它用于插入像 `<style>` 这样的全局 DOM 节点。`useInsertionEffect` 旨在用于 CSS-in-JS 库，例如 Styled Components。因此，在实际项目中你可能很少使用这个 Hook。  

**注意** 你可以访问 GitHub 仓库查看每章末尾的项目代码。你可以通过本书的产品页面访问该仓库：[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)。本章使用的所有代码片段均位于 [第 10 章](https://doi.org/10.1007/978-1-4842-8294-6_10) ➤ 项目下。  

## 总结  

本章的重点是 React 18 的新特性，这主要是对 React 的一次性能升级。我们学习了 React 18 与旧版本的区别以及如何升级。在本章中，我们学习了新的 Root API，并讨论了新的渲染方法。我们讨论了并发性以及 React 18 带来的新并发特性。接着，我们通过一个详细的例子介绍了 `useTransition` 钩子和 `startTransition` API。然后，我们讨论了 React 18 的服务器端渲染新特性。最后，我们讨论了自动批处理以及它如何提升 React 应用程序的性能。  



# 所以，我打算暂时停止反应。

谢谢！我们通过示例讨论了 React 的几乎所有特性。希望你喜欢阅读这本书，并希望它在您开发 React 应用程序时能成为有用的参考。如果您对本书或 React 有任何疑问，可以通过 Just React Q&A（[`jrhn22.wordpress.com`](https://jrhn22.wordpress.com)）联系我。只需留下评论，我将非常乐意回复。

毫无疑问，React 将主导 Web 开发的现在和未来。它简单而高效。随着你不断地实践 React，我相信你一定能从本书中有所收获！尽管去实践 React，并用 React 的方式持续学习 React 吧！

# 索引

### A

`backgroundColor`, 216, 218

`bookName` 变量, 23

`addEventListener()` 方法, 33

`BrowserRouter`, 302

`addNewTask`, 337, 339

内置浏览器函数, 29

Airbnb.com, 14

Angular, 13, 330

`App` 组件, 9, 68–71, 85, 91, 122, 124, 125, 134, 145, 165, 167, 185, 219, 230, 249, 251, 273, 282, 294, 319, 359

`App.js`, 301, 319, 330, 337, 347, 349, 354, 358

应用程序编程接口 (API), 46, 155, 186, 299, 330, 334, 340, 344, 346, 347, 350, 356, 357

`App.css`, 221

`App.module.scss`, 236

`appStyles` 对象, 227

箭头函数, 34–37, 106, 200

异步编程, 43, 46

`authButtonText`, 318

`Auth` 组件, 314, 319, 323, 324

身份验证, 299, 304, 305, 317

授权, 304, 329

自动批处理, 354, 358, 359, 361

`Availability Check` 按钮, 171, 304, 324, 327, 328

Axios 库, 299, 304, 305, 311, 313, 317, 322, 330, 334, 341

### B

Babel, 52, 60–62, 71, 72

后端即服务 (BaaS), 299, 304

### C

回调函数, 34, 35, 175, 178, 289, 290, 296

层叠样式表 (CSS), 1, 75, 76, 214, 215

子元素, 222

定义类, 219

描述, 219

`FoodOrder.js`, 221

问题, 220

覆盖, 220

`class selFoodTitle`, 221

样式化, 219

`subTitle` 类, 222

`cd just-react` 命令, 67

`changeContent` 函数, 5, 10

`Child` 组件, 85, 90, 91, 95, 126, 150, 246, 294

Chrome 浏览器, 191, 205, 210

Chrome 开发者工具, 150, 191, 192, 209, 214, 235

Chrome Reacts, 191–194

`className` 关键字, 76, 77

客户端渲染 (CSR), 351, 352

© Hari Narayn 2022
H. Narayn, *Just React!*, [`doi.org/10.1007/978-1-4842-8294-6`](https://doi.org/10.1007/978-1-4842-8294-6)

CodeSandbox, 231, 232, 234, 241, 244, 248, 250, 252, 255, 258, 261, 263, 265, 269, 273, 280, 291, 295, 300, 330, 332, 340, 346, 347, 350, 354

代码分割, 149, 189

覆盖率, 152, 154

定义, 150

`CompleteSignInOrSignUp` 方法, 318

基于组件的样式, 218

`ComponentDidMount`, 244, 246, 247, 249, 256, 258

`componentWillUnmount()` 方法, 246

条件渲染, 97, 100, 324

控制台反应, 197–200

Context API, 126, 147, 273, 334, 335, 340

`convertCase` 模块, 39, 41

覆盖率, 150–154

`createContext`, 187

`create-react-app` 命令, 51–53, 65, 66, 69, 161, 232

CSS-in-JS 模式, 215, 218, 230

属性名称, 216

描述, 216

模式样式, 216

样式化, 217

CSS 模块生成的类, 229

CSS 模块

`App.js`, 226

`appStyles` 对象, 227

自动生成, 226

类名, 226, 228

`FoodOrder` 组件, 230

解决全局作用域问题, 230

实现, 227, 228

`class subTitle`, 229

CSS 对象模型 (CSSOM) 树, 4

CSS 的全局性, 220

自定义 Hooks, 241, 294–298

### D

数据类型, 21–23

调试 React 代码, 195–197

`DetailsList` 元素, 120

`display` 函数, 44, 47

`div` 元素, 2, 4, 19, 68, 86, 227, 318

文档对象模型 (DOM), 3, 4, 82–84, 243, 246, 262, 265, 266, 294, 346

基于 DOM 的系统, 13

DOM 操作, 6

使用 React 更新 DOM, 9

### E

ECMAScript, 17

编辑实现, 142

`Elements` 标签页, 5, 192, 193

`element.style` 区块, 194

`EnrolList` 组件, 120, 122, 128, 139, 154, 160

`EnrolmentForm` 组件, 85, 87, 89, 91, 93, 96, 99, 122, 125, 130, 155, 160

错误边界, 200, 204

`ErrorFunctionalBoundary` 组件, 201, 204, 206

`ErrorFunctionalBoundary.js`, 200

事件, 33–34

### F

Facebook, 1, 13, 304, 330

`findIndex` 函数, 140

Firebase

应用配置, 308

身份验证组件和 logOut 方法, 322

BaaS, 304

配置, 305

### H

`handleItemSelection` 函数, 131–133, 157



# 索引

## `database`、`creation`、`306`

`handleQuantityChange`函数，`175`、`197`，
`firebase.js`，`308`
`199`、`201`
`initializeApp`方法，`311`
`handleSubmit`函数，`81`、`93`、`99`、`112`
`just-food`应用，`325`
`HashRouter`，`302`
`logOut`方法，`312`
高阶组件（`Higher-order component`，`HOC`），`243`，
设置认证方法（`setting up authentication methods`），`305`
`279`、`294`
设置应用（`setting up the app`），`307`
`Hookie`，`277`、`294`、`295`、`360`
`signIn`方法，`311`

## Hooks
`sign-up`方法，`311`
函数的生命周期与诞生，`250–253`
`Firebase`包，`310`
`transition`API，`350`
`Flamegraph`选项卡，`207`、`208`
`useContext`，`273–278`
`Fluent UI`元素，`117`
`useEffect`，`256–262`
`flushSync`API，`358`
`useId`，`360`
`foodItemsContext`，`187`
`useInsertionEffect`，`360`
`FoodOrder`组件，`187`、`188`
`useReducer`，`267–274`
`FoodOrder.js`，`172`、`186`、`187`、`195`、`197`、`198`、
`useRef`，`262–266`
`201`、`211`
`useState`，`253–255`
`Food Shop`应用，`273`、`276`、`278`
`useSyncExternalStore`，`360`
传递上下文（`passing context`），`278`
`html-webpack-plugin`，`58`、`60`
传递属性（`passing props`），`276`
`hydrateRoot`方法，`352`
函数式组件（`Functional component`），`70`、`71`、`78`、`200`、
`Hydration`，`352`、`353`、`360`
`214`、`256`、`261`
超文本标记语言（`HyperText Markup Language`，`HTML`），`1`、`2`
配合 CSS（`with CSS`），`1`

## **G**
元素（`element`），`2`、`192`、`193`
文件（`file`），`19`
`getContent`函数，`44`、`46–48`
配合 JavaScript（`with JavaScript`），`4`
`getElementById`，`7`
超文本传输协议（`Hypertext Transfer Protocol`，`HTTP`）
`getPublisher`方法，`42`
请求（`requests`），`299`、`330`、`333`、`334`、`341`

## **H**

## **I**
`handleChange`函数，`132`、`144`、`145`
`import`关键字，`39`、`40`
`handleClick`函数，`71`、`74`、`112`、`123`、`127`、
`index.js`，`57`、`60`、`69`、`318`、`339`、`340`、`344`、`345`、
`130`、`135–138`、`144`、`157`、`176`、`186`、
`354`、`357`
`187`、`195`、`291`、`339`
`init`命令，`53`、`55`
`handleEdit`函数，`137`、`144`、`158`
内联样式（`Inline styling`），`216`、`230`
指令（`Instructions`），`8`、`14`
`memorizedData`数组，`279`
`isChooseFoodPage`，`169`、`323`
元数据（`Metadata`），`3`
`isErrorCatched`，`201`、`206`
多页应用（`Multi-page application`，`MPA`），`13–15`
`isLapOrDesktop`，`236`、`239`
多视图 React 应用（`Multi-view react App`）
`isNewUser`，`317`、`318`
`App.css`，`163`、`164`、`169`
`isRestoreSeats`变量，`142`、`144`、`145`
`App.js`，`161`、`167`、`168`
`isUGChecked`变量，`142`、`143`
`Availability Check`，`169`、`172`
回调函数（`callback function`），`178`

## **J，K**
注册项目（`enrolment project`），`185`
`FoodOrder`组件，`161`、`172`、
`JavaScript`可扩展标记语言（`JavaScript Extensible Markup Language`
`176`、`179`
，`JSX`），`8`、`51`、`60`、`69`、`71–72`、`74`、`76`、
`FoodOrder.css`，`180`
`81`、`138`、`167–169`、`175`、`187`、`192`、
`FoodOrder`标签，`178`
`201`、`277`、`318`、`324`、`339`
`Foods.css`，`169`
`JavaScript`函数，`8`、`279`
`Foods.js`，`166`
`JavaScript`（`JS`），`1`、`4`
`handleClick`函数，`176`
`JS`模块，`38`、`40`、`41`
`handleQuantityChange`函数，`175`
`JSX`表达式，`167`、`169`
`handleSelect`函数，`179`
`just-food`应用，`189`、`191`、`205`、`220`
图片（`images`），`166`
使用上下文的应用程序设计（`app design with context`），`188`
`isChooseFoodPage`，`169`
不使用上下文的应用程序设计（`app design without context`），`188`
`IsOrdered`变量，`176`
`Just-food`项目，`216`、`299`、`304`、`307`、`308`、`341`
`menuItems`对象数组，`163`、`165`
`just-react`项目，`150`、`155`、`157`
`npm start`，`171`、`183`
`npx create-react-app just-food`，`161`

## **L**
`orderQuantity`参数，`180`
`launch.json`，`209–211`
属性（`props`），`167`
惰性函数（`Lazy function`），`149`、`150`、`153`
属性传递问题（`props drilling issue`），`185`
`liApp`类，`194`、`222`
`props.updateQuantity`，`176`
`for`循环（`for loop`），`27`、`28`、`119`、`124`
`React`片段（`React fragment`），`167`
`return`函数（`return function`），`169`

## **M**
`selectedFood`，`175`、`178`
`map()`函数，`31–33`
单页应用（`SPAs`），`161`
`mapStateToProps`函数，`339`、`340`
状态变量（`state variable`），`168`
`Material UI`（`MUI`），`233`、`234`、`241`
静态应用（`static app`），`165`
记忆化技术（`Memorization techniques`），`243`、`278`、`279`、
`totalAmount`，`175`
`285`、`289`、`296`、`298`
`updateMenuItemQuantity`函数，
`179`、`180`

## **N**
`EnrolmentForm.js`更新，`156`
`handleEdit`函数，`158`
`newRef`，`262`
`just-react`项目，`155`
`nextBook`对象，`25`、`26`
参数（`parameters`），`156`
`Node-sass`库，`223`
传递（`passing`），`156`
`Node`包管理器（`Node Package Manager`，`npm`），`54`
`program`参数，`157`
`npm install styled-components`，`217`
`program`属性，`158`
`npm start`，`150`、`160`
`setSelectedProgram`函数，`159`
`Node`包执行器（`Node Package Execute`，`npx`），`66`
`useEffect`方法，`159`
属性传递问题（`Props drilling issue`），`186`

## **O**
`pwa-chrome`，`210`
面向对象编程（`Object-oriented programming`，`OOP`），`41`
`onChange`函数，`107`、`204`

## **R**
`onChange`属性，`199`
`onClick`事件，`5`、`33`、`40`、`111`、`130`、`131`、`137`、

## React
`138`、`179`
对比（`vs`）Angular，`13`
`onSubmit`事件，`81`、`111`
`JavaScript`库，`1`
`Order Food`页面，`172`、`300`、`304`、`323`、`326`
性能（`performance`），`7`
属性传递问题（`props drilling issues`）（*参见* `Props drilling`）
单页应用与多页应用（`SPAs and MPAs`），`16`

## **P，Q**
UI 组件（`UI components`），`1`、`12`
密码（`Passwords`），`304`、`311`、`318`、`325`、`330`
更新（`update`），`11`
`p`元素（`p elements`），`2`、`5`、`7`、`9`、`10`
虚拟 DOM（`Virtual DOM`），`7`



# 索引

## A

`App component`, 157

## B

`Babel`, 60–62
`build` 与 `run`, 63–65

## C

`commit filter`, 209
`commits`, 208
`component code modifications`, 155
`component interactions`, 155
`component tree`, 155
`component trees`, 205
`Components` 标签, 205, 206
`create index files`, 57, 58

## D

`Debug Console`, 212
`dynamic list`, 126

## E

`edit`, 135
`EnrolList component`, 155
`EnrolmentForm component`, 155, 159
`ErrorFunctionalBoundary`, 154
`ErrorFunctionalBoundary component`, 206

## F

`FoodOrder.js`, 211
`form`, 74, 116

## H

`handleQuantityChange function`, 211
`handleSelect function`, 212

## I

`initialize`, 53, 54
`inputs`, 72–74
`install` `react` / `react-dom`, 55, 56

## L

`launch.json`, 209–211

## P

`Plain JavaScript` (vanilla JS), 7, 8, 10, 11
`Primitive types`, 23
`printYear function`, 36
`Profiler`, 206
`Profiling`, 214
`profiling data`, 208
`profiling`, 207
`Props`, 85, 96
`Props drilling`, 247

## R

`Ranked`, 208, 209
`React 17`, 343, 344, 353, 354, 356, 358
`React 18`, 343, 345–347, 351, 357, 359, 360
`React Context`, 149, 155, 185–189
`React developer tools`, 191–209, 276, 278
`React.lazy()` 函数, 152
`React Memo`, 243, 279, 285, 287, 289
`React Memo HOC`, 285
`React Profiler capabilities`, 209
`React project`, 52
`react-responsive` 包, 235, 236, 241
`React Router`, 299, 302, 303
`Rebuild`, 149
`Redesign`, 149, 185
`Redux`, 126, 334–338, 340, 341, 343, 360
`Redux` 的基础, 334
`Redux store`, 335, 337, 360
`Reference types`, 23–24
`Register app`, 307
`renders`, 208
`Responsive design`, 234, 235, 239, 240
`Responsive React`, 234–237
`REST APIs`, 299, 341
`Restructure`, 149
`Rethink`, 149, 189
`Routes`, 302, 303, 318, 319
`Routing`, 299, 300, 302, 303, 308, 317, 319, 341

## S

`Sassy CSS` (SCSS), 215, 222–226
`script tag`, 4, 5
`SCSS-based styling`, 241
`SCSS modules`, 226, 230
`Server-side rendering` (SSR), 343, 351, 353, 360
`setFirstName function`, 79, 80
`setMenuItems function`, 163, 180
`setTimeOut()` 函数, 34, 35, 37, 45, 47, 356–358
`setUpdatedSeats function`, 93, 94, 99
`Show Coverage`, 150, 151
`Single-page application` (SPA), 13–16, 149, 150, 154, 161, 351
`Single-page websites`, 14
`Slow network`, 153
`split function`, 31
`startTransition API`, 347, 349, 360, 361
`State`, 77–79, 82
`static list`, 121
`Streaming SSR`, 343, 351–354
`Strict mode`, 359
`Styled Components`, 217–219, 230, 241, 360
`Subclassing`, 43
`Superfunctional app`, 215
`Suspense-based SSR`, 351, 352, 354
`Suspense component`, 149, 150, 153, 351
`Swap case function`, 29, 30
`Synchronous programming`, 43
`Syntactically Awesome Style Sheets` (SASS), 222–226

## T

`Tags`, 2
`Template literals`, 48, 49
`Third-party libraries`, 226, 231
`Time component`, 246–252, 256, 259
`Toggle button`, 216
`toggleButtonStyles` 变量, 218
`Transitions`, 343, 347, 350
`Try-catch blocks`, 200, 201
`Try-catch sections`, 204

## U

`UI updates`, 347
`ul` (`ulApp`), 222
`updateMenuItemQuantity function`, 179, 180, 186
`updateQuantity` 属性, 176, 180, 186
`useAuthState hook`, 317, 322
`useCallback`, 243, 278, 285, 289–293
`useCallback()` 钩子, 289, 292
`useContext hook`, 149, 187, 189, 273, 277, 298
`useDebugValue hook`, 294
`useDeferredValue hook`, 351, 360
`useEffect function`, 124, 159, 256–261, 294, 355
`useId hook`, 360
`useImperativeHandle hook`, 294
`useInsertionEffect`, 360
`useLayoutEffect`, 294
`useMediaQuery`, 235, 236
`useNavigate hook`, 317, 322
`useReducer hook`, 266–273, 298
`useRef hook`, 243, 262–267, 294, 298
`User interface` (UI), 13, 346, 347
`useState hook`, 187, 241, 253–255, 261, 262, 266, 267, 270
`useSyncExternalStore hook`, 360
`useTransition hook`, 349, 360, 361

## V

`Variables`, 20–23, 60, 79, 80, 122, 137
`Virtual DOM`, 7, 10, 82–84, 101
`Visual Studio Code` (VS Code), 17, 18, 191, 227
`VS Code` 内置调试:
- `breakpoint`, 213
- `environment selection`, 210
`VS Code` 扩展, 103
`VS Code` 重构, 104, 110
`VS Code` 终端, 52

## W, X, Y, Z

`Webpack`, 58–60
`Webpack bundles`, 60, 150
`Webpack packages`, 58, 59
`welcomeMessage` 变量, 81
`Wrapper elements`, 3



*   目录
*   关于作者
*   关于技术审阅者
*   致谢
*   引言
*   第 1 章：是时候响应了
    *   在响应之前思考（HTML 和 JavaScript）
    *   React 如何响应：与 JavaScript 的比较
    *   React vs. Angular
    *   在哪里使用 React？
    *   小结
*   第 2 章：响应之前的 JavaScript
    *   入门
    *   变量
    *   引用类型
    *   条件语句与循环
    *   函数
    *   事件
    *   箭头函数
    *   模块
    *   子类化
    *   异步/等待
    *   模板字面量
    *   小结
*   第 3 章：开始响应
    *   搭建“响应”环境
    *   如何响应？
    *   create-react-app
    *   组件简介
    *   JSX
    *   响应输入
    *   为组件添加样式
    *   React 中的状态
    *   虚拟 DOM
    *   属性（Props）
    *   向子组件传递响应
    *   属性和状态
    *   条件响应
    *   小结
*   第 4 章：深入思考 React
    *   VS Code 扩展
    *   重构 React 表单
    *   组合响应
    *   同级组件间的响应
    *   组件通信持续进行……
    *   响应编辑操作
    *   更多对父组件的响应
    *   小结
*   第 5 章：重新思考 React
    *   React Lazy 和 Suspense
    *   属性钻取问题
    *   多视图 React 应用
    *   React Context
    *   小结
*   第 6 章：响应 Bug
    *   Chrome 的响应
    *   别急着响应，先调试
    *   控制台响应
    *   响应错误
    *   React 开发者工具
    *   在 VS Code 中响应 Bug
    *   小结
*   第 7 章：风格化响应
    *   CSS-in-JS
    *   样式化组件
    *   CSS
    *   Sassy CSS (SCSS)
    *   CSS 模块
    *   CodeSandbox
    *   Material UI
    *   响应式 React
    *   小结
*   第 8 章：接入 React Hooks
    *   类组件的生命周期
    *   函数组件的生命周期与 Hooks 的诞生
    *   useState
    *   useEffect
    *   useRef
    *   useReducer
    *   useContext
    *   记住要响应
    *   useMemo
    *   useCallback
    *   更多“钩子”
    *   自定义“钩子”
    *   小结
*   第 9 章：后端响应
    *   响应路由
    *   在响应前管理访问权限
    *   HTTP 响应
    *   Redux
    *   小结
*   第 10 章：新响应
    *   新的根节点与新的渲染方式
    *   React 并发模式
    *   慢速响应以获得更快的反馈
    *   服务端 Suspense
    *   自动批处理
    *   “严格”模式
    *   新“钩子”
    *   小结
*   索引
