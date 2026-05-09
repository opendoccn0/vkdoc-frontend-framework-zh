# React 组件

在本节中，我们了解到 React 应用是由组件构建的。组件是 React 应用的基础。将应用拆分为多个组件非常重要，每个组件专注于完成单一任务。组件可以有选择地接受输入并返回 React 元素。每个组件代表用户界面的一部分。

### JSX

在上一节中，你看到我们在 `App` 组件中返回了 `div` 和 `button` 元素。它看起来像 HTML，但并非如此。它被称为 JavaScript XML（JSX）。React 使用 JSX 来描述用户界面的外观。我们可以用纯 JavaScript 编写组件代码，包括创建 HTML 元素。JSX 通过提供类似 HTML 的视觉感受，使这一过程更加简单。

JSX 看起来像 HTML，但它是 JavaScript 之上的语法糖。JSX 允许你在 React 中编写 HTML，并帮助你轻松创建用户界面。

我们在“如何开始 React”部分的第 5 步中讨论了一个名为 Babel 的工具。Babel 让你的浏览器能够理解 JSX。

让我们看看 JSX 在浏览器中是如何呈现的。前往你之前打开 `App` 组件的浏览器页面。然后按 F12 打开开发者工具。如果你已经停止了执行，只需输入命令 `npm start` 重新启动应用。

![](img/index-85_1.png)

接下来，点击 Sources（源代码）并检查页面树，找到 `bundle.js`，在其中搜索函数 `App()`。请参考图 3-9。

***图 3-9.** 检查组件*

如你所见，在幕后，Babel 已经将我们的代码转换成了浏览器可以理解的 JavaScript 代码。如果不使用 JSX，而是按这种风格编写代码，无论编写还是维护都会更加困难。JSX 让我们的 React 开发更加轻松。

简而言之，JSX 是你在 React 中构建 DOM 时可视化友好的编码选择。

随着我们逐步深入学习各个章节，你将学会编写更复杂的 JSX。接下来，让我们用 React 构建一个小应用，以便你更多地了解 React 中的组件、JSX 以及渲染过程。

### 对输入做出反应

在本节中，我们将在一个组件内创建一个输入表单，然后在浏览器中显示它。我们将通过扩展之前创建的 `just‑react` 应用来实现这一点。

让我们创建一个名为 `EnrolmentForm` 的组件，并创建一个表单供用户提供学生详细信息。

右键单击 `src` 文件夹，然后点击 New File。将其命名为 `EnrolmentForm.js`。将清单 3-8 复制到 `EnrolmentForm.js` 中。

***清单 3-8.*** `EnrolmentForm.js`

```
import "./App.css";

function EnrolmentForm() {

return (

<div>

<form>

<h1>学生详细信息</h1>

<label>名字：</label>

<input type="text" name="fname" />

<br />

<label>姓氏：</label>

<input type="text" name="lname" />

<br />

<br />

<input type="submit" value="提交" />

</form>

</div>

);

}

export default EnrolmentForm;
```

让我们逐行分析这段代码。如你所见，这只是一个包含两个输入框和一个按钮的简单表单。顶部有一行对 `App.css` 的引用。暂时忽略它。我们稍后会向其中添加一些代码用于样式设置。

`index.js` 已经包含渲染 `App` 组件的逻辑。但是，如果我们想在浏览器中看到注册表单的内容，应该更新 `App` 组件以渲染 `EnrolmentForm` 组件。因此，让我们更新 `App.js`，从上一节清单 3-7 结束的地方继续。

更新后的 `App.js` 请参考清单 3-9。

***清单 3-9.*** `App.js`

```
import './App.css';

import EnrolmentForm from './EnrolmentForm';

function App() {

return (

<div className="App">

<EnrolmentForm>Just React</EnrolmentForm>

</div>

);

}

export default App;
```

让我们逐行分析这段代码。首先，我们使用以下语句导入了 `EnrolmentForm`：

```
import EnrolmentForm from './EnrolmentForm';
```

这使得它可以在当前组件（即 `App` 组件）中使用。`./EnrolmentForm` 是 `EnrolmentForm.js` 的路径。

在 `div` 元素内部，我们将之前的 `button` 元素替换为 `EnrolmentForm` 标签。同时，我们删除了 `handleClick` 函数，当前阶段不需要它。

在浏览器中，你可以看到表单现在显示出来了。请参考图 3-10。

***图 3-10.** React 组件中的表单*

我们将 `EnrolmentForm` 组件添加到了根组件 `App` 组件中。我们已经看到了表单在浏览器中的样子。请注意，我们在 `EnrolmentForm` 组件中添加的表单元素是用 JSX 编写的。这里的 JSX 描述了表单的外观。在下一节中，让我们为表单添加一些样式，并学习如何在 React 组件中实现一些基本的样式设置。

### 为组件设置样式

我们可以通过层叠样式表（CSS）类或内联样式来设置 HTML 元素的样式。React 元素也适用同样的方法。在本节中，我们将探讨组件的基本样式设置。

如果你查看 `EnrolmentForm.js`，可以看到我们添加了对 `App.css` 的引用。`App.css` 在我们创建应用时默认创建。让我们删除其中的现有代码，并添加一些新类。将以下 CSS 代码复制到 `App.css` 中，并替换现有代码（清单 3-10）。

***清单 3-10.*** `App.css`

```
.enrolForm {

font-family:sans-serif;

font-size: 26px;

text-align: center;

width: 500px;

padding:100px;

}

.enrolForm input[type=text] {

margin :20px;

padding:20px;

border:0;

box-shadow:0 0 25px 4px rgba(0,0,0,0.06);

border: 2px solid #eee;

width: 250px;

font-family: inherit;

font-size: inherit;

}

.enrolForm input[type=submit]

{

background: #4691A4;

font-family: inherit;

font-size: inherit;

cursor: pointer;

color: white;

}
```

前面的 CSS 代码定义了三个类。一个是 `enrolForm` 类。另外两个基于输入类型。第二个类 `.enrolForm input[type=text]` 应用于具有 `enrolForm` 类的表单内的所有文本字段。最后，第三个类 `.enrolForm input[type=submit]` 用于表单内所有按钮元素，前提是表单具有 `enrolForm` 类。你可能已经知道，CSS 类以 `.` 符号开头。

现在，我们需要将 `enrolForm` 类应用于我们的表单，以便输入元素获得这些样式。更新 `EnrolmentForm.js` 中的 `form` 元素。用以下代码替换 `<form>` 标签。关于 `EnrolmentForm.js` 的代码，请参考上一节的清单 3-8：

```
<form className="enrolForm">
```

JSX 中的 `className` 关键字用于为元素指定一个类。现在，表单和子输入元素将根据定义的类进行样式设置。现在在浏览器中查看应用。它将如图 3-11 所示。

![](img/index-90_1.jpg)

***图 3-11.** React 组件中的样式*

由于我们应用了 `App.css` 中定义的所有样式，表单现在看起来更好了。

通过本节，你学会了如何通过导入 CSS 文件和使用 `className` 关键字为组件应用基本样式。在[第 6 章](https://doi.org/10.1007/978-1-4842-8294-6_6)中，我们将更深入地探讨 React 中的样式，并向你介绍动态样式、模块等。

我们现在有了一个带有基本样式的简单表单。你可以在两个输入框中输入数据，也可以点击按钮。在下一节中，我们将看到如何在点击按钮后捕获并显示你的数据。

### React 中的状态

状态是一个普通的 JavaScript 对象，React 用它来表示关于组件当前情况的信息。如果我们在函数作用域内声明一个普通变量，当退出该函数时，其值将会消失。然而，在 React 中，状态变量的值会被保留。



让我们看看如何让表单具备交互功能。在这个过程中，你将初步了解 React 中**状态**的概念。我们将在提交按钮下方创建一个标签，当用户点击按钮时，在该标签上显示一条消息。

在表单中添加一个 `<label>` 元素。请将以下代码添加到 `EnrolmentForm.js` 文件中 `</form>` 标签的下方：

```html
<label id="studentMsg" className="message"></label>
```

让我们为标签添加一些样式。将以下 CSS 类添加到你之前在 `App.css` 中添加的类中：

```css
.message
{
color:green;
font-family: inherit;
font-size: 30px;
font-style: italic;
}
```

现在我们已经有了一个标签，我们希望它能在用户输入名和姓并点击提交按钮后，立即显示名和姓。为了显示这些名称，让我们在 `App.js` 中添加一些逻辑。

针对这个场景，如果用纯 JavaScript 实现，我们会从输入字段中获取名和姓的值。我们可以通过按 id 或其他属性查询元素来实现这一点。而在 React 中，我们通过管理状态来实现。

在本示例中，我们将使用一个名为 `useState()` 的 React Hook 来处理状态。我们将在第 8 章中更详细地学习 Hooks。现在，你只需要理解 `useState` 是一个允许你在函数组件中声明状态变量的函数即可。

当你将初始状态传递给这个函数时，它会返回一个包含当前状态值的变量，以及另一个用于更新该值的函数。第一个元素保存值，第二个元素是一个函数，它可以更新第一个变量的值。

例如，让我们使用 `useState` Hook 为名声明一个状态变量，如下所示：

```javascript
const [firstName, setFirstName] = useState("");
```

正如 `useState()` 的空字符串参数所示，`firstName` 是一个初始值为空的变量。函数 `setFirstName` 可以设置 `firstName` 的值。例如，通过以下代码，你可以将 `firstName` 设置为 John：`setFirstName("John");`

请参考清单 3-11，更新 `EnrolmentForm.js`，以便将名和姓存储到标签中。我们将在后续内容中详细解释这段代码。

**清单 3-11.** 包含状态管理的 `EnrolmentForm.js`

```javascript
import { useState } from "react";
import "./App.css";

function EnrolmentForm() {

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

<h1>学生信息</h1>

<label>名：</label>

<input type="text" name="fname" onBlur={(event) => setFirstName(event.target.value)} />

<br />

<label>姓：</label>

<input type="text" name="lname" onBlur={(event) => setLastName(event.target.value)} />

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

让我们逐行分析这段代码。首先，我们从 react 中导入了 `useState`，以便使用它来创建状态变量：

```javascript
import { useState } from "react";
```

然后，我们添加了三个状态变量：一个用于名，一个用于姓，一个用于欢迎消息。一旦用户点击提交按钮，欢迎消息将被设置到标签上：

```javascript
const [firstName, setFirstName] = useState("");
const [lastName, setLastName] = useState("");
const [welcomeMessage, setWelcomeMessage] = useState("");
```

在下面的 JSX 代码中，你可以看到在用户输入名的输入字段的 `onBlur` 事件上调用了 `setFirstName` 方法：

```html
<input type="text" name="fname" onBlur={(event) => setFirstName(event.target.value)} />
```



