# 当用户在名字输入框中输入值并点击外部区域时

当用户在名字输入框中输入值并点击外部区域时，调用`setFirstName`方法，参数为`event.target.value`，该方法将输入的值赋给`firstName`变量。`event.target`返回触发事件的目标元素，在本例中即名字输入框。因此，`event.target.value`获取的是在名字输入框中输入的值。接着`setFirstName`方法将此值设置到`firstName`变量中。

当用户在姓氏输入框中输入值并点击外部区域时，同样会发生类似的过程：

```html
<input type="text" name="lname" onBlur={(event) => setLastName(event.target.value)} />
```

`setLastName`方法将姓氏输入框中的输入值赋给`lastName`变量。因此，当用户分别完成名字和姓氏输入框的输入后，这两个值将被保存到各自对应的状态变量中。

在表单的`onSubmit`事件中，我们将其设置为调用`handleSubmit`函数。当用户点击提交按钮时，会触发表单提交：

```html
<form className="enrolForm" onSubmit={handleSubmit}>
```

现在，我们在`handleSubmit`函数中将名字和姓氏的值设置到输出标签中：

```javascript
const handleSubmit = (event) => {
  setWelcomeMessage(`Welcome ${firstName} ${lastName}`);
  event.preventDefault();
};
```

`handleSubmit`函数将`Welcome 名字 姓氏`这段消息设置到状态变量`welcomeMessage`中。

**注意：** 我们使用`event.preventDefault()`来避免额外的浏览器加载。表单提交事件会触发浏览器刷新，这是提交按钮的原生行为。通过添加`event.preventDefault()`可以取消这一默认行为。在使用提交按钮时，请务必在事件函数的末尾添加此行代码。

在 JSX 中，我们将`welcomeMessage`变量的值设置到输出标签中，从而使标签打印出`welcomeMessage`变量的值：

```html
<label id="studentMsg" className="message">
  {welcomeMessage}
</label>
```

当用户输入名字和姓氏并点击按钮时，`handleSubmit`函数被调用，然后将值设置到`welcomeMessage`变量中。标签随即显示包含用户姓名的消息。

现在，我们在浏览器中查看这个应用。输入名字和姓氏，点击按钮，即可看到输入的值显示在按钮下方。请参考图 3-12。我用红色勾号和数字标出了用户的步骤。

![](img/index-95_1.png)

**图 3-12.** React 组件中的状态处理（步骤：1. 输入名字和姓氏；2. 点击按钮；3. 显示消息）

在这个示例中，我们演示了如何通过处理元素的状态来让输入表单具有交互性。值得注意的是，React 和 JavaScript 在处理输入值并生成输出方面存在显著差异。

接下来，让我们探讨 React 代码在浏览器后台是如何执行的。

## 虚拟 DOM

在第一章中，我们讨论过文档对象模型（DOM）和虚拟 DOM。现在来看看虚拟 DOM 是如何在我们之前创建的`just-react`应用中工作的。在 DOM 中，HTML 元素被表示为对象的树形结构。例如，在我们的学生注册表单组件中，我们将每个输入字段视为对象树中的一个节点。关于注册表单的 DOM 图形化表示，请参考图 3-13。我们这里只考虑输入字段和输出标签。

![](img/index-96_1.png)

**图 3-13.** React 组件的 DOM 树

当 DOM 的某些部分发生变化时，浏览器会重新计算 CSS，重新验证渲染树的部分结构，执行回流（重新布局），然后重绘屏幕。

以下展示了如何使用纯 JavaScript 代码更新注册表单中的输出标签：

```javascript
const fieldLabel = document.getElementById("studentMsg");
fieldLabel.textContent = "Welcome John Smith";
```

在上述 JavaScript 示例中，我们从代码中访问 DOM，通过 id 获取标签并向其写入内容。

我们在注册表单组件中`return`语句内编写的 JSX 代码并不会创建任何 HTML 元素，也不会向 DOM 中插入任何内容。JSX 代码仅仅是对我们期望浏览器显示内容的描述。我们只是通过 JSX 代码描述了注册表单应该呈现的样子。随后，React 根据我们的 JSX 描述构建一个虚拟 DOM 元素树。这个虚拟 DOM 树是一个存在于内存中的蓝图，但永远不会被渲染到屏幕上。

在虚拟 DOM 中，React 会在内存中构建一个 DOM 树，然后将其渲染到真实的 DOM 中。学生时代，我们可能在课堂上用潦草的形式快速记笔记。之后，在经过所有必要的修正后，我们会将这些笔记整理成更易读的形式。虚拟 DOM 就类似于这些潦草的笔记。

我们继续以注册表单为例。当输出标签的内容被更新时，React 会更新虚拟 DOM。它会将更新后的虚拟 DOM 与之前标签内容为空白的虚拟 DOM 进行比较。最后，它会将差异部分修补到真实的 DOM 中。此时，浏览器不会重绘整个 DOM，而只重绘发生变化的 DOM 部分。如果你进行多次更改，React 会通过比较虚拟 DOM 的前后副本，找出最少的修改量。比较虚拟 DOM 和更新前的虚拟 DOM 的过程被称为*差异对比*。作为差异对比的结果，React 会生成一个补丁并更新 DOM。请参考图 3-14，该图展示了虚拟 DOM 如何更新真实 DOM。

![](img/index-97_1.png)

**图 3-14.** 虚拟 DOM

## Props

Props 之于 React 元素，就如同属性之于 HTML 元素。在 React 中，props 允许组件之间进行通信。例如，我们可以通过 props 将数据从`App`组件传递给`EnrolmentForm`组件。

我们继续以`EnrolmentForm`组件为例。目前，我们显示的表单标题是`Student Details`（学生详情）。假设有以下场景：我们需要为本科生和研究生分别设置不同的表单标题。本科生的标题应为`UG Student Details`（本科生学生详情），研究生的标题应为`PG Student Details`（研究生学生详情）。为了实现这一点，我们需要从`App`组件向`EnrolmentForm`组件传递一个 prop。

如您所知，我们是从`App`组件中调用`EnrolmentForm`组件的。这里`App`组件是父组件，`EnrolmentForm`是子组件。让我们看看是否可以从父组件向子组件传递一个参数。

首先，我们向`App`组件添加一个下拉菜单元素，以便用户可以选择`Undergraduate`（本科生）或`Postgraduate`（研究生）。然后，我们可以根据选择显示相应的表单标题。

按照清单 3-12 所示更新`App.js`。我们将在清单之后讨论代码的更改。

**清单 3-12.** 传递 Props 的 App.js

```javascript
import "./App.css";
import EnrolmentForm from "./EnrolmentForm";
import { useState } from "react";

function App() {
  const [program, setProgram] = useState("UG");

  const handleChange = (event) => {
    setProgram(event.target.value);
  };

  return (
    <div className="App">
      <div className="programs">
        <label>选择课程：</label>
        <select className="appDropDowns"
          onChange={handleChange}
          value={program} >
          <option value="UG">本科</option>
          <option value="PG">研究生</option>
        </select>
      </div>
      <EnrolmentForm chosenProgram={program} />
    </div>
  );
}

export default App;
```

让我们详细分析一下这段代码。在执行必要的 import 语句之后，我们初始化了一个状态变量`program`，其默认值为`UG`。

```markdown
# React 组件 Props 传递详解

```javascript
const [program, setProgram] = useState("UG");
```

看 JSX 部分，我们在 `EnrolmentForm` 标签上方添加了一个 `div` 元素。在 `div` 元素内部，有一个 `label` 和一个 `select` 元素。标签仅用于显示`选择课程：`。通过下拉菜单（即 `select` 元素），用户可以选择本科或研究生。我们为选择选项设置了值，`UG` 代表本科，`PG` 代表研究生：

```jsx
<select className="appDropDowns"
        onChange={handleChange}
        value={program} >
  <option value="UG">Undergraduate</option>
  <option value="PG">Postgraduate</option>
</select>
```

我们将 `select` 元素的 `onChange` 事件设置为调用 `handleChange` 函数。每当用户选择一个值时，就会调用 `handleChange` 方法，并根据选择设置状态变量 `program` 的值：

```javascript
const handleChange = (event) => {
  setProgram(event.target.value);
};
```

如果选择了本科，`event.target.value` 就是 `UG`；如果选择了研究生，则是 `PG`。因此，`program` 的值会相应地设置。

最后，我们向 `EnrolmentForm` 标签添加了一个名为 `chosenProgram` 的属性。我们将其设置为状态变量 `program`。该变量的值取决于用户的选择，为 `UG` 或 `PG`。默认情况下，下拉菜单会显示本科。这是因为在初始化变量 `program` 时，我们将其默认值设置为了 `UG`：

```jsx
<EnrolmentForm selectedProgram={program} />
```

我们为新元素添加了一些样式。用如代码清单 3-13 所示的额外 CSS 类更新 `App.css`。如果你愿意，也可以添加自己的样式。

`代码清单 3-13.` App.css 中的额外类

```css
.App {
  font-family: sans-serif;
  font-size: 26px;
  text-align: left;
  width: 100%;
  padding-top: 50px;
  float: left;
}

.programs {
  padding-left: 100px;
  width: 100%;
  float: left;
}

.appDropDowns {
  color: black;
  font-family: inherit;
  font-size: inherit;
  margin-left: 10px;
}
```

现在，如果你在浏览器中查看应用，会看到用于选择本科或研究生的下拉菜单。但标题仍会显示`学员详情`，而没有指定默认的本科。此时更改下拉菜单也不会对表单标题产生任何影响。这是因为，即使 `App` 组件将选定的课程作为属性传递，我们也没有设置 `EnrolmentForm` 组件来接收该属性。如果你查看 `EnrolmentForm.js`，会发现 `EnrolmentForm` 函数没有任何参数。

我们必须将 `props` 作为参数传递给此组件。`props` 参数会返回一个对象，我们可以从中获取所传递属性的值。通过添加 `props` 作为参数来更新 `EnrolmentForm` 组件。你还必须将 `chosenProgram` 属性的值添加到 `h1` 标签中，以便在标题中显示。请参考代码清单 3-14 获取 `EnrolmentForm.js` 的更新代码。我会在清单之后逐项说明每个更改。

`代码清单 3-14.` 接收属性的 EnrolmentForm.js

```jsx
import { useState } from "react";
import "./App.css";

function EnrolmentForm(props) {
  const [firstName, setFirstName] = useState("");
  const [lastName, setLastName] = useState("");
  const [welcomeMessage, setWelcomeMessage] = useState("");

  const handleSubmit = (event) => {
    setWelcomeMessage(`欢迎 ${firstName} ${lastName}`);
    event.preventDefault();
  };

  return (
    <div>
      <form className="enrolForm" onSubmit={handleSubmit}>
        <h1>{props.selectedProgram} 学员详情</h1>
        <label>名字：</label>
        <input
          type="text"
          name="fname"
          onBlur={(event) => setFirstName(event.target.value)}
        />
        <br />
        <label>姓氏：</label>
        <input
          type="text"
          name="lname"
          onBlur={(event) => setLastName(event.target.value)}
        />
        <br />
        <br />
        <input type="submit" value="提交" />
        <br />
        <label id="studentMsg" className="message">
          {welcomeMessage}
        </label>
      </form>
    </div>
  );
}

export default EnrolmentForm;
```

如你所见，我们对 `EnrolmentForm` 组件做了两处更改。首先，我们向组件添加了 `props` 作为参数：

```javascript
function EnrolmentForm(props)
```

接下来，我们在标题中的“学生详情”前添加了 `{props.selectedProgram}`：

```html
<h1>{props.selectedProgram} 学生详情</h1>
```

现在，如果在浏览器中查看表单，默认你会看到“本科生详情”作为表单标题。它会根据你选择的专业而变化。请参考图 3-15。

![](img/index-103_1.png)

`图 3-15.` 组件通过 props 进行通信

这个简单的例子解释了什么是 prop，以及组件如何通过 props 进行通信。

#### 仅向子组件传递

在前一节的例子中，我们看到了如何将数据从父组件（`App`）传递到子组件（`EnrolmentForm`）。父组件将 prop 沿着组件树向下传递。因此，子组件能够从父组件获取信息。如果我们想将信息向上传递，即从子组件（`EnrolmentForm`）传递到父组件 `App` 呢？接下来我们来看看。

子组件不能直接将 props 传递给父组件。不过，有一种方法可以实现这一点。我们可以在父组件中创建一个函数，然后将该函数作为 prop 传递。例如，在 `App` 组件中创建一个 `parentFunction` 函数，并以 `dataFromChild` 作为参数：

```javascript
const parentFunction = (dataFromChild) => {
  console.log(dataFromChild);
};
```

接着，我们可以这样将该函数作为 prop 传递：

```jsx
<EnrolmentForm parentFunction={ parentFunction } />
```

因此，这里的 `parentFunction` 函数被作为 prop 传递。现在，子组件可以通过 `props` 对象访问到这个函数。`EnrolmentForm` 组件可以调用该函数并传递参数，如下所示：

```javascript
props.ParentFunction("我正在传递这些数据");
```

这样，数据就可以在父组件中使用了。

通过这种方式，父组件可以向子组件传递一个或多个函数。子组件随后可以使用这些函数来传递数据，并更新父组件的状态。接下来，我们结合注册表项目来详细看看这一点。
```

假设每个专业有 100 个名额。假设我们创建的表单用于内部使用，供工作人员录入学生信息。一旦工作人员提交新学生信息，我们需要从总名额中减去一个名额，并向工作人员显示剩余名额。

`App` 组件需要显示剩余名额。这意味着每当用户在 `EnrolmentForm` 组件上点击提交按钮时，我们需要更新父组件（`App`）中的状态，以便它能够显示正确的名额数量。

用以下代码更新 `App.js`。请参考清单 3-15。我们将在下文讨论各项改动。

清单 3-15. 将函数作为 prop 传递的 `App.js`

```javascript
import "./App.css";
import EnrolmentForm from "./EnrolmentForm";
import { useState } from "react";

function App() {
  const [program, setProgram] = useState("UG");
  const [seats, setSeats] = useState(100);

  const handleChange = (event) => {
    setProgram(event.target.value);
  };

  const setUpdatedSeats = (updatedSeats) => {
    setSeats(updatedSeats);
  };

  return (
    <div className="App">
      <div className="programs">
        <label>剩余名额 - {seats}</label>
        <br />
        <br />
        <label>选择专业：</label>
        <select
          className="appDropDowns"
          onChange={handleChange}
          value={program}
        >
          <option value="UG">本科生</option>
          <option value="PG">研究生</option>
        </select>
      </div>
      <EnrolmentForm
        chosenProgram={program}
        setUpdatedSeats={setUpdatedSeats}
        currentSeats={seats}
      />
    </div>
  );
}

export default App;
```

与之前的代码（即清单 3-12）相比，我们对 `App.js` 只做了四处改动。

首先，我们为名额创建了一个状态变量，初始值为 100：

```javascript
const [seats, setSeats] = useState(100);
```

然后，我们定义了一个函数，该函数接收一个参数并据此设置名额：

```javascript
const setUpdatedSeats = (updatedSeats) => {
  setSeats(updatedSeats);
};
```

接下来，查看我们添加了一个标签（位于“选择项目”标签上方）的 JSX 代码，该标签显示了剩余座位数。这个标签最初显示的文字是“剩余座位 - 100”：

`<label>剩余座位 - {seats}</label>`

最后，我们向 `EnrolmentForm` 标签中添加了两个新属性。我们将变量 `seats` 和函数 `setUpdatedSeats` 作为属性（props）连同之前的属性 `program` 一起传递给了 `EnrolmentForm` 组件：

```jsx
<EnrolmentForm
  chosenProgram={program}
  setUpdatedSeats={setUpdatedSeats}
  currentSeats={seats}
/>
```

现在应用中的座位显示初始值为 `100`，您可以在浏览器中看到它。然而，如果添加一名新学生，座位数不会更新。为了实现更新，当用户在 `EnrolmentForm` 组件上点击提交按钮时，我们需要更新 `App` 组件中的 `seats` 状态。

我们只需在 `EnrolmentForm.js` 中做一处修改即可实现此功能。按如下方式更新 `EnrolmentForm.js` 中的 `handleSubmit` 函数：

```javascript
const handleSubmit = (event) => {
  setWelcomeMessage(`欢迎 ${firstName} ${lastName}`);
  props.setUpdatedSeats(props.currentSeats - 1);
  event.preventDefault();
};
```

我们在 `handleSubmit` 函数中添加了一行代码：`props.setUpdatedSeats(props.currentSeats - 1)`。

## 第 3 章 开始 React

这通过将剩余座位数作为参数传递，调用了 `App` 组件中的 `setUpdatedSeats`。剩余座位数是通过从当前座位数中减一计算得出的。`setUpdatedSeats` 函数接收此参数并相应地设置 `seats` 的值：

```javascript
const setUpdatedSeats = (updatedSeats) => {
  setSeats(updatedSeats);
};
```

现在，尝试输入并提交学生详细信息。您会看到座位数已更新。请参考图 3-16。

![img/index-108_1.png](img/index-108_1.png)

图 3-16. 使用属性（props）更新父组件状态（步骤：1，输入名和姓；2，点击按钮；3，座位数更新）

这里，我们演示了如何通过从父组件传递一个函数，然后在子组件中调用它，来使用属性（props）更新父组件的状态。这个例子展示了组件之间使用 `props` 和 `state` 进行双向通信。接下来，让我们讨论一下 `props` 和 `state` 的区别。

### 属性（Props）和状态（State）

让我们看看 `props` 和 `state` 之间的区别，以便您知道何时使用 `props`、何时使用 `state`。

`props` 是只读的，而 `state` 可以更新。例如，我们将座位的当前状态 `seats` 从 `App` 传递给了 `EnrolmentForm`。同时，我们也传递了一个函数：

```jsx
<EnrolmentForm
  setUpdatedSeats={setUpdatedSeats}
  currentSeats={seats}
/>
```

`EnrolmentForm` 组件现在可以通过 `props` 对象访问座位状态。它可以通过 `props.seats` 访问该状态属性。现在，`seats` 的值作为属性（prop）对 `EnrolmentForm` 组件是可访问的。因此它不能修改 `seats` 状态。为了更新座位，`EnrolmentForm` 组件需要告知其父组件 `App` 来改变它的状态。所以我们使用以下代码调用 `setUpdatedSeats` 函数：

`props.setUpdatedSeats(props.currentSeats - 1);`

现在，`App` 组件改变了状态：

```javascript
const setUpdatedSeats = (updatedSeats) => {
  setSeats(updatedSeats);
};
```

使用 `state`，您可以在组件内存储数据，并且可以通过更新状态使组件具有交互性。当您想与其他组件通信时，就需要用到 `props`。如果您想在组件外部访问该组件的状态，则需要使用 `props` 来传递该状态。这样，其他组件就可以访问它。但如果某个组件想要改变那个状态，它需要联系定义该状态的组件。同样，它可以利用一个 `prop` 来进行通信。

`props` 是只读的，而 `state` 可以更新。`props` 用于在组件树中从上到下传递数据。我们可以像示例中的 `setUpdatedSeats` 那样，将状态作为 `props` 传递。