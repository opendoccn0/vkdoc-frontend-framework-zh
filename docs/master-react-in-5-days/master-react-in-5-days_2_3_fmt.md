# 5. 第 5 天：实际应用——使用 React 管理任务列表

在本章中，我们将通过创建一个管理任务列表的应用，将之前几天学到的所有知识付诸实践。我们将使用组件、事件和 Hook 来创建一个动态且交互式的用户界面，允许用户添加、编辑和删除列表中的任务。我们还将看到如何使用状态和表单处理来管理 React 应用中的数据。

通过创建这个应用，你不仅将实践前几章学到的概念，还将发现如何逐步将这些元素组合起来，创建一个完整的 React 应用。准备好将你的 React 技能付诸实践了吗？让我们开始吧！

## 应用界面

首先，让我们展示应用的界面来解释其功能。我们将在本章剩余部分编写 React 代码。

最初，任务列表是空的。图 [5-1] 中的“Add Item”按钮允许你每次点击向列表中插入一个新项目。

![React App 页面截图，带有菜单栏。它有一个名为“add item”的图标。](img/611554_1_En_5_Fig1_HTML.jpg)

**图 5-1** 应用启动界面

让我们多次点击“Add Item”按钮（这里点击三次，见图 [5-2]）。

![React App 页面截图，带有菜单栏。它有一个名为“add item”的图标。它显示了已添加三个项目。每个项目旁边都有修改和删除图标。](img/611554_1_En_5_Fig2_HTML.jpg)

### 图 5-2

点击三次“添加项目”按钮后

每个插入的项目在列表中都会被分配一个索引（从 1 开始）（例如项目 1、项目 2 等）。列表中每个项目的旁边会添加一个“删除”按钮和一个“修改”按钮。

让我们点击第二行（项目 2）的“修改”按钮。该项目的文本将被替换为一个输入框，光标在其中闪烁，以便进行编辑（见图 5-3）。

![](img/611554_1_En_5_Fig3_HTML.jpg)

React 应用页面截图，带有菜单栏。其中有一个名为 `add item` 的图标。画面显示已添加三个项目。项目 2 可以使用 `modify` 图标进行修改。

### 图 5-3

列表中的第二个项目可被修改

让我们在输入框中输入文本“已修改的项目 2”（图 5-4）。

![](img/611554_1_En_5_Fig4_HTML.jpg)

React 应用页面截图，带有菜单栏。其中有一个名为 `add item` 的图标。画面显示已添加三个项目。项目 2 正在通过 `modify` 图标进行编辑。

### 图 5-4

编辑列表项

要应用对项目的修改，你需要点击页面上的其他位置来退出输入框（图 5-5）。

![](img/611554_1_En_5_Fig5_HTML.jpg)

React 应用页面截图，带有菜单栏。其中有一个名为 `add item` 的图标。画面显示已添加三个项目。项目 2 已被修改，项目 1 和项目 3 未被修改。

### 图 5-5

项目的修改已应用

最后，让我们点击第一行和第三行的“删除”按钮（图 5-6）。

![](img/611554_1_En_5_Fig6_HTML.jpg)

React 应用页面截图，带有菜单栏。其中有一个名为 `add item` 的图标。画面显示被修改后的项目 2。

### 图 5-6

删除第一个和最后一个项目后

现在让我们看看如何使用 React 创建这个应用。

## 使用 `create-react-app` 创建应用

我们通过在命令提示符中输入命令 `create-react-app list` 来创建“列表”应用。我们将使用此命令创建的目录结构，特别是在所创建应用的 `src` 目录中使用或创建新文件。

![](img/611554_1_En_5_Fig7_HTML.jpg)

页面截图。显示新 React 应用的安装程序。它通过 `cra-template` 安装 `react`、`react-dom` 和 `react-scripts`。

### 图 5-7

创建“列表”应用

一旦应用创建完成，启动服务器的命令会显示在应用创建过程的末尾（图 5-8）。

![](img/611554_1_En_5_Fig8_HTML.jpg)

页面截图。显示一个程序，你可以运行多个命令，如 `npm start`、`npm run build`、`npm test` 和 `npm run eject`。

### 图 5-8

应用创建结束

要启动位于 URL `http://localhost:3000` 的应用，只需依次输入命令 `cd list` 和 `npm start`。

## 将应用拆分为组件

根据前面列出的应用界面截图，我们已经可以识别出应用的主要组件：

- `App` 组件是包含其他组件的主要应用组件。

- `Items` 组件对应项目列表。

- `Item` 组件对应列表中的单个项目。

因此，`App` 组件将包含“添加项目”按钮和 `Items` 组件。

为了管理项目列表，我们将使用一个响应式变量 `items`，它是一个数组，包含列表中每个项目的名称。每当插入、删除或修改项目时，这个响应式变量 `items` 都会被更新。由于在点击位于 `App` 组件中的“添加项目”按钮时需要访问它，因此我们将把这个响应式变量集成到 `App` 组件中。

### 向列表中添加条目

现在，我们来探讨如何执行各种列表操作，具体包括：

- 向列表中添加条目

- 从列表中删除条目

- 修改列表中的条目

我们先从研究如何向列表中添加条目开始。

我们将按照之前描述的方式实现 `App`、`Items` 和 `Item` 组件。随着我们添加更多功能，这些组件也会相应调整。在当前阶段，我们的重点是处理“添加条目”按钮的点击事件。

这些文件位于 `list` 应用的 `src` 目录下。我们将修改 `App` 组件的 `App.js` 文件，并为 `Items` 和 `Item` 组件生成必要的文件。

`App` 组件的概要如下：

**App 组件（文件 `src/App.js`）**

```javascript
import logo from './logo.svg';
import './App.css';
import { useState } from "react";
import Items from "./Items";
function App() {
const [items, setItems] = useState([]);
function add() {
var item = "Item " + (items.length + 1);
items.push(item);
setItems([...items]);
}
return (
<div className="App">
  <header className="App-header">
    <img src={logo} className="App-logo" alt="logo" />
    <p>
      <button onClick={add}>Add Item</button>
    </p>
    <Items items={items} />
  </header>
</div>
);
}
export default App;
```

解释：

- 我们使用 `useState()` 钩子来定义响应式变量 `items`，并将其初始化为空数组 `[]`。该变量将存储与列表中条目关联的字符串，这些字符串的格式为 `"Item"` + `(items.length + 1)`。列表初始为空，因此初始化为 `[]`。

- 为了修改这个响应式变量的内容，我们使用由 `useState()` 返回的 `setItems()` 方法。当使用 `setItems()` 修改列表时，我们传入一个新数组作为参数，因为触发变量更新的是数组引用的改变，而不是其内容的修改。因此，我们使用 `[...items]` 来创建一个包含相同内容但具有不同内存引用的新数组。

- `App` 组件返回的 JSX 代码包含“添加条目”按钮，该按钮有一个 `onClick` 事件用于处理按钮点击，同时也包含了要显示的条目列表，该列表与 `Items` 组件关联。我们将存储在响应式变量 `items` 中的条目列表传递给该组件。`Items` 组件将使用这个 `items` 参数来显示它所包含的条目列表。

注意，返回的 JSX 代码必须始终有一个根元素来包裹所有其他元素。由于 `<button>` 和 `<Items>` 元素没有共同的根元素，我们使用 `<>` 和 `</>` 添加了一个虚拟的根元素。

我们还需要修改包含应用样式的 `App.css` 文件。我们只想在显示的元素和窗口边缘之间添加 10 像素的外边距。

**应用样式（文件 `src/App.css`）**

```css
body {
margin : 10px;
}
```

### Items 组件

接下来我们来描述应用的其他组件。先从用于整体显示列表的 `Items` 组件开始。

**`Items`组件（文件`src/Items.js`）**

```javascript
import Item from "./Item";
function Items({ items }) {
return (
<div>
  {items.map(function (item, index) {
    return <Item key={index} item={item} />;
  })}
</div>
);
}
export default Items;
```

在`Items`组件的参数中，我们以`{items}`的形式指定了传递给它的`items`属性的名称。然后通过`map()`方法使用这个`items`参数，为列表中的每一项返回要显示的JSX代码。

对于列表中的每一项，我们返回一个新组件，此处命名为`Item`，并向其传递要显示的条目文本（通过`item`属性）以及该项在列表中的索引（通过`key`属性），因为我们知道React要求显示的列表中的每个元素都必须有一个`key`属性，且该属性值在列表中唯一。

### `Item`组件

现在，让我们看看`Item`组件的描述，它是我们应用的最后一个组件。这个`Item`组件使用传递给它的`name`属性（包含要显示的条目文本）来显示列表中的一项。

**`Item`组件（文件`src/Item.js`）**

```javascript
function Item({ name }) {
return (
<li>{name}</li>
);
}
export default Item;
```

```jsx
function Item({name, index, setItems}) {
  function remove() {
    setItems(function(items) {
      items = items.filter(function(item, i) {
        if (index == i) return false;
        else return true;
      });
      return [...items];
    });
  }
  return (
    <li>
      {name}
      &nbsp;
      Modify
      &nbsp;
      Remove
    </li>
  );
}
export default Item;
```

`Item`组件用于展示列表项的文本（包含在`"item"`属性中），以及当前处于未激活状态的`Modify`和`Remove`两个按钮。

接下来，我们验证能否通过点击`Add Item`按钮向列表中添加项目（图 5-9）。

![](img/611554_1_En_5_Fig9_HTML.jpg)

这是带有菜单栏的React应用页面截图。页面上有一个名为`add item`的图标，显示已添加了三个项目。每个列表项旁边都有`modify`和`remove`图标。

**图 5-9** 向列表中插入三个项目

向列表插入功能正常。接下来，我们来看看如何从列表中移除项目。

## 从列表中移除项目

要从列表中移除项目，只需点击`Item`组件中的`Remove`按钮即可。我们将在`Item`组件中创建一个名为`remove()`的方法，该方法负责从列表中移除项目。

从列表中移除项目时，需要更新`App`组件中的响应式变量`"items"`。这种更新只能通过使用`App`组件中`useState()`返回的`setItems()`函数来实现。

因此，`Item`组件需要能够访问并更新位于父组件（`App`组件）中的这个响应式变量`"items"`。为此，我们将把`setItems()`方法作为一个属性传递下去。我们将引入一个新属性，例如命名为`setItems`，其值为`{setItems}`。该属性将从`App`组件传递到`Items`组件，然后再传递到`Item`组件。这将使`Item`组件能够更新位于`App`组件中的响应式变量`"items"`。

值得注意的是，我们也可以使用`useContext()`钩子，它支持在组件与其直接或嵌套的子组件之间共享数据。这样就不需要将`setItems()`更新函数传递给其他组件了。

此外，我们还需要传递待删除项目在列表中的索引。为此，我们在`Item`组件中使用`"index"`属性。当在`Items`组件中创建每个`Item`组件时，会设置这个`"index"`属性。

请注意，项目的索引也用于`"key"`属性，但该属性是React内部的，不能在我们的组件中直接使用。

需要修改`App`组件，以便在`App`组件内创建`Items`组件时，加入`setItems`属性。

现在的`App`组件如下所示：

*`App`组件（`src/App.js`文件）*

```jsx
import logo from './logo.svg';
import './App.css';
import { useState } from "react";
import Items from "./Items";
function App() {
  const [items, setItems] = useState();
  function add() {
    var item = "Item " + (items.length + 1);
    items.push(item);
    setItems([...items]);
  }
  return (
    <div>
      <div>
        <button onClick={add}>Add Item</button>
      </div>
      <Items items={items} setItems={setItems} />
    </div>
  );
}
export default App;
```

需要修改`Items`组件，使其能够接收传递进来的`setItems`属性，并在创建每个`Item`组件时添加`index`属性。

现在的`Items`组件如下所示：

*`Items`组件（`src/Items.js`文件）*

```jsx
import Item from "./Item";
function Items({ items, setItems }) {
  return (
    <ul>
      {items.map(function (item, index) {
        return <Item name={item} index={index} setItems={setItems} />;
      })}
    </ul>
  );
}
export default Items;
```

最后，需要修改`Item`组件，使其通过组件内新增的`remove()`方法来处理`Remove`按钮的点击事件。`index`和`setItems`属性会被传递到该组件。

现在的`Item`组件如下所示：

*`Item`组件（`src/Item.js`文件）*

```jsx
function Item({name, index, setItems}) {
  function remove() {
    setItems(function(items) {
      items = items.filter(function(item, i) {
        if (index == i) return false;
        else return true;
      });
      return [...items];
    });
  }
  return (
    <li>
      {name}
      &nbsp;
      <button onClick={modify}>Modify</button>
      &nbsp;
      <button onClick={remove}>Remove</button>
    </li>
  );
}
export default Item;
```

通过组件属性传递进来的`setItems()`函数在`Item`组件内部变得可访问。这里也可以通过`setItems(callback)`中的回调函数来访问响应式变量`"items"`。

要从列表中移除一个项目，只需使用`setItems()`函数更新响应式变量`"items"`即可。`Array`类的`filter()`方法允许我们返回一个新数组，其中对于要保留的元素返回`true`，对于要移除的元素返回`false`。在本例中，除了具有指定`index`属性的元素外，我们保留所有其他元素。

此外，为了触发响应式变量的更新，我们需要返回它的一个新引用，因此使用`[...items]`创建了一个新数组。这会创建一个具有新内存地址的新数组，其中包含与之前相同的元素。

> **注意**

> JavaScript 中的`filter()`方法会返回一个具有新内存引用的新数组。因此，这里不需要使用数组解构`return [...items]`，我们可以简单地使用指令`return items`。

让我们验证一下这个功能是否有效。我们创建了四个项目，然后移除了第二个和第三个项目。只剩下第一个和第四个项目（见图 5-10）。

![](img/611554_1_En_5_Fig10_HTML.jpg)

这是带有菜单栏的 React 应用页面截图。页面上有一个名为`add item`的图标，显示已添加了`Item 1`和`Item 4`两个项目。每个列表项旁边都有`modify`和`remove`图标。

`图 5-10` 从列表中移除项目

我们已经了解了如何向列表中添加和移除项目。现在，让我们看看如何修改它们。

## 修改列表中的项目

修改列表中的项目实现起来稍微复杂一些。让我们一步步来理解需求。

首先，我们需要将列表项的文本转换成一个输入字段，该字段初始时包含列表项的文本。程序的变化将发生在`Item`组件内部。

### 第 1 步：修改项目

为了根据是否点击了`Modify`按钮来显示输入字段或纯文本，我们使用一个新的响应式变量`"modifyOn"`。这是一个布尔变量，如果显示输入字段（已点击`Modify`按钮），则设为`true`；如果只显示纯文本（未点击`Modify`按钮），则设为`false`。这个响应式变量`"modifyOn"`初始化为`false`，当点击`Modify`按钮时变为`true`。

使用响应式变量允许我们在变量被修改时动态更改显示，这正是响应式变量的作用。

因此，`Item`组件变成如下所示。后续页面会进一步修改它以逐步达到最终目标，以便更好地理解。

*Item 组件 (`src/Item.js` 文件)*

```jsx
import { useState } from "react";
function Item({name, index, setItems}) {
  const [modifyOn, setModifyOn] = useState(false);
  function remove() {
    setItems(function(items) {
      items = items.filter(function(item, i) {
        if (index == i) return false;
        else return true;
      });
      return [...items];
    });
  }
  function modify() {
    setModifyOn(!modifyOn);
  }
  return (
    <li>
      { modifyOn ?
        <input type="text" value={name} /> :
        {name}
      }
      &nbsp;
      <button onClick={modify}>Modify</button>
      &nbsp;
      <button onClick={remove}>Remove</button>
    </li>
  );
}
export default Item;
```

如前所述，我们使用了初始化为`false`的响应式变量`"modifyOn"`。当点击`Modify`按钮时，该变量会在`modify()`函数中被修改，该函数由`Modify`按钮点击触发。

组件的 JSX 代码利用响应式变量`"modifyOn"`的值来决定显示输入字段还是文本元素。在这两种情况下，我们都在输入字段或文本元素中显示项目`{name}`的值。

让我们运行这个程序，同时使用`F12`打开控制台，其中包含任何潜在的错误信息。我们插入一个项目，然后点击`Modify`按钮（图 5-11）。

![](img/611554_1_En_5_Fig11_HTML.jpg)

一张包含菜单栏的 React 应用页面截图。页面上有一个名为“添加项目”的图标。它提供了添加项目 1 的空间。控制台下方显示了警告信息。

`图 5-11` 点击修改按钮

我们观察到，点击修改按钮会在输入字段和文本元素之间切换显示。实际上，修改组件内的响应式变量（此处为 `modifyOn`）会触发组件的更新，从而重新渲染。控制台中的消息（此处为警告）提示我们需要在输入字段中实现 `onChange` 事件。由于我们初始化了该字段的 `value` 属性，因此也需要处理其可能的变化。

接下来，让我们在输入字段中实现 `onChange` 事件的处理。目前，我们将其内容显示在控制台中（即 `event.target.value` 的值）。

#### 处理输入字段中的 onChange 事件（`src/Item.js` 文件）

```jsx
import { useState } from "react";
function Item({name, index, setItems}) {
  const [modifyOn, setModifyOn] = useState(false);
  function remove() {
    setItems(function(items) {
      items = items.filter(function(item, i) {
        if (index == i) return false;
        else return true;
      });
      return [...items];
    });
  }
  function modify() {
    setModifyOn(!modifyOn);
  }
  function change(event) {
    console.log(event.target.value);
  }
  return (
    <li>
      { modifyOn ?
        <input type="text" value={name} onChange={change} /> :
        {name}
      }
      &nbsp;
      <button onClick={modify}>Modify</button>
      &nbsp;
      <button onClick={remove}>Remove</button>
    </li>
  );
}
export default Item;
```

让我们在输入字段中输入字符，例如，依次输入“a”、“b”、“c”、“d”，最后输入“e”（见图 5-12）。

![](img/611554_1_En_5_Fig12_HTML.jpg)

一张包含菜单栏的 React 应用页面截图。页面上有一个名为“添加项目”的图标。它提供了添加项目 1 的空间。在控制台按钮下方，显示了包含 5 个项目的列表。

`图 5-12` 修改输入字段：它并未更新

我们可以看到，字符能被 `onChange` 事件正确捕获，但在输入字段中却不可见，输入字段保持原样。实际上，要修改输入字段，我们需要更新组件的显示，因为输入字段的 `value` 属性初始设置为初始值，即项目的文本，也就是 `{name}`。输入字段的 `value` 属性需要反映每次键入字符后在输入字段中的当前值。

为了实现这一点，我们使用一个新的响应式变量，此处命名为 `text`，它将用于存储和显示输入字段中的值。

让我们在 `Item` 组件中使用响应式变量 `text` 来处理输入字段的修改：

#### 修改输入字段（`src/Item.js` 文件）

```jsx
import { useState } from "react";
function Item({name, index, setItems}) {
  const [modifyOn, setModifyOn] = useState(false);
  const [text, setText] = useState(name);
  function remove() {
    setItems(function(items) {
      items = items.filter(function(item, i) {
        if (index == i) return false;
        else return true;
      });
      return [...items];
    });
  }
  function modify() {
    setModifyOn(!modifyOn);
  }
  function change(event) {
    console.log(event.target.value);
    setText(event.target.value);
  }
  return (
    <li>
      { modifyOn ?
        <input type="text" value={text} onChange={change} /> :
        {text}
      }
      &nbsp;
      <button onClick={modify}>Modify</button>
      &nbsp;
      <button onClick={remove}>Remove</button>
    </li>
  );
}
export default Item;
```

`text` 变量会在键入字符时由 `onChange` 事件触发更新。这个 `text` 变量是响应式的，并且在 JSX 代码中显示，取代了非响应式的 `name` 变量。这使得每次键入字符时，输入字段中显示的文本能够更新。

让我们像之前一样显示输入字段并输入字符。我们可以看到，键入的字符能同时在控制台和输入字段中正确显示（图 5-13）。

![](img/611554_1_En_5_Fig13_HTML.jpg)

一张包含菜单栏的 React 应用页面截图。页面上有一个名为“添加项目”的图标。它提供了添加项目 1 a b c d e 的空间。在控制台按钮下方，显示了包含 5 个项目的列表。

## 图 5-13 修改输入字段：它终于更新了

接下来，我们进入下一步，即考虑修改输入字段。

### 步骤 2：验证修改

输入字段已变得可编辑。现在，我们需要通过重新显示文本元素（替换输入字段）并在项目列表（响应式 `items` 变量中）中更新此元素，来处理离开输入字段（`onBlur` 事件）的情况：

- 要恢复文本元素以替换输入字段，只需将响应式变量 `modifyOn` 设置为 `false`。
- 要修改响应式 `items` 变量中元素的值，请更新 `items` 数组中的元素，然后使用 `return [...items]` 返回一个新数组。

让我们修改 `Item` 组件以纳入这些更改。

#### `Item` 组件（`src/Item.js` 文件）

```javascript
import { useState } from "react";
function Item({name, index, setItems}) {
const [modifyOn, setModifyOn] = useState(false);
const [text, setText] = useState(name);
function remove() {
setItems(function(items) {
items = items.filter(function(item, i) {
if (index == i) return false;
else return true;
});
console.log(items);
return [...items];
});
}
function modify() {
setModifyOn(!modifyOn);
}
function change(event) {
// console.log(event.target.value);
setText(event.target.value);
}
function blur(event) {
// 移除输入字段
setModifyOn(false);
// 修改 items 变量中的项目
setItems(function(items) {
items[index] = event.target.value;
return [...items];
});
}
return (

{ modifyOn ?
 :
{text}
}
&nbsp;
修改
&nbsp;
移除

);
}
export default Item;
```

我们还添加了一个控制台日志，用于在每次从列表中移除项目后显示响应式变量 `items`。这有助于验证移除功能是否仍正常工作。

让我们向列表中插入三个项目，然后移除列表中的第一个项目。观察控制台中显示的响应式变量 `items` 的值，并将其与页面上显示的列表进行比较（见图 5-14）。

![img/611554_1_En_5_Fig14_HTML.jpg](img/611554_1_En_5_Fig14_HTML.jpg)

一张包含菜单栏的 React 应用页面截图。页面上有一个名为“添加项目”的图标。它显示已添加两个项目。项目列表中的每个项目旁边都有修改和移除图标。同时显示了包含项目 2 和项目 3 的数组。

## 图 5-14 移除第一个项目后的列表

我们观察到，控制台中的 `items` 变量与预期结果一致，但页面显示却没有更新！即使第一个列表项本应被移除，它却依然存在。造成这种不一致的原因可能是什么？

在 React 中，`key` 属性用于帮助 React 识别列表中的每一项。当 React 更新列表内容时，它会基于列表项的键（`key` 属性）来比较新旧两个列表。这使得 React 能够确定哪个列表项被添加、移除或修改。为每个列表项赋予唯一的键非常重要，因为这能让 React 区分每一项，并在发生变化时正确地更新它们。如果两个列表项拥有相同的键，React 将不知道应该更新哪一个，从而导致意想不到的行为。

此外，每个列表项都应始终使用之前分配给它的同一个键。这确保了 React 不会在每次更新列表时都创建新的项，从而避免潜在的性能问题。

总之，在列表中使用唯一且一致的键，对于确保 React 在更新列表内容时正常运行至关重要。因此，需要对程序进行修改，以便每个列表项都关联一个唯一的键，这个键不能是该项在列表中的索引。在因移除项而修改列表的情况下，使用索引作为键将不具有唯一性。

### 步骤 3：为 `key` 属性分配一个唯一值

为了给每个列表项的 `key` 属性分配一个唯一值，我们使用一个名为 `key` 的响应式变量，该变量将使用 `useState()` 返回的 `setKey(value)` 方法进行更新。

现在，放入 `items` 数组中的每一项都将是一个对象 `{ name, key }`，这使得我们能够知道与每个列表项关联的唯一 `key`。

因此，`App` 组件修改如下：

*App 组件（`src/App.js` 文件）*

```javascript
import logo from './logo.svg';
import './App.css';
import { useState } from "react";
import Items from "./Items";
function App() {
const [items, setItems] = useState();
const [key, setKey] = useState(1);
function add() {
var name = "Item " + key;  // Item 1, Item 2, ...
setKey(key+1);  // 获取与列表项关联的下一个键
items.push({name, key});
setItems([...items]);
console.log(items);
}
return (

Add Item

);
}
export default App;
```

需要修改 `Items` 组件以适应 `items` 数组的新结构。

*Items 组件（`src/Items.js` 文件）*

```javascript
import Item from "./Item";
function Items({ items, setItems }) {
return (

{items.map(function (item) {
var {name, key} = item;
return ;
})}

);
}
export default Items;
```

现在，在 `Item` 组件中使用的 `key` 属性对于每个列表项都是唯一的。`index` 属性也被设置为 `key` 键的值。

`Item` 组件也相应修改，以便对某个项的修改或移除操作是基于与该项关联的 `key` 键的值（该值设置在 `index` 属性中）来执行的。

为什么要使用两个属性（`key` 和 `index`）来引用同一个值？

React 为了其内部运作，要求使用 `key` 属性，并且该属性必须为列表中的每一项提供唯一值。然而，我们无法直接在程序中操作这个 `key` 属性，因此这里使用了另一个名为 `index` 的属性，它持有相同的值。我们可以在程序中操作这个 `index` 属性来执行相关操作。

*Item 组件（`src/Item.js` 文件）*

```
import { useState } from "react";
function Item({name, index, setItems}) {
const [modifyOn, setModifyOn] = useState(false);
const [text, setText] = useState(name);
function remove() {
setItems(function(items) {
items = items.filter(function(item) {
// 移除索引等于 item.key 的项
if (index == item.key) return false;  // 移除
else return true;  // 保留
});
console.log(items);
return [...items];
});
}
function modify() {
setModifyOn(!modifyOn);
}
function change(event) {
// console.log(event.target.value);
setText(event.target.value);
}
function blur(event) {
// 移除输入框
setModifyOn(false);
// 修改 items 变量中的项
setItems(function(items) {
items = items.map(function(item) {
// 修改索引等于 item.key 的项
if (index == item.key) item.name = event.target.value;
return item;
});
return [...items];
});
}
return (

{ modifyOn ?
 :
{text}
}
&nbsp;
Modify
&nbsp;
Remove

);
}
export default Item;
```

让我们验证这些修改是否产生了预期的变化。我们创建三个列表项，然后移除第一个。之前的 bug 现在已经解决了（参见图 5-15）。

![](img/611554_1_En_5_Fig15_HTML.jpg)

一个带有菜单栏的 React 应用页面的截图。它有一个名为“add item”的图标。界面显示已添加了两个项目。每个列表项旁边都有“修改”和“移除”图标。在控制台按钮下显示了数组内容。

**图 5-15** 修改和移除项目后的正确显示

在这个例子中，我们展示了在 React 的列表项中为 `key` 属性分配唯一值的重要性。这个值必须是唯一的，无论列表中现有或将来可能有哪些项目。

### 步骤 4：直接将焦点获取到输入字段

最后，我们需要确保在点击 `Modify` 按钮时，输入字段能直接获得焦点，而不是需要用户再点击字段内部来聚焦。

为了实现这一点，我们将使用上一章解释过的 `useRef()` 钩子。我们将在 `Item` 组件中 JSX 代码的 `<input>` 元素上设置 `ref` 属性。`ref` 属性的值应来自组件代码中先前调用 `useRef()` 钩子所获得的值。

例如，如果我们定义 `const refInput = useRef()`，我们将在 `<input>` 元素的 JSX 代码中使用 `ref={refInput}`。然后，可以使用语句 `refInput.current.focus()` 来调用 `focus()` 方法。

何时使用这条指令？

这条指令应该在输入字段出现在 `Item` 组件中时使用，即在点击 `Modify` 按钮之后。React 允许使用 `useEffect()` 钩子在每次组件渲染或更新后执行操作，该钩子会在此时被调用。实际上，在组件中将文本字段转换为输入字段对应于组件的更新。

然而，有必要确保组件的更新涉及显示输入字段（`Item` 组件可以在没有输入字段的情况下显示或更新）。为此，只需在 `useEffect()` 钩子内测试 `refInput.current` 的值是否存在即可。如果存在，则表示输入字段在渲染期间存在，我们可以对此变量使用 `focus()` 方法。否则，在渲染项时会发生错误，因为输入字段不存在。

让我们使用 `useRef()` 和 `useEffect()` 钩子在输入字段创建时为其赋予焦点。

`Item` 组件（`src/Item.js` 文件）

```jsx
import { useState, useEffect, useRef } from "react";
function Item({name, index, setItems}) {
const [modifyOn, setModifyOn] = useState(false);
const [text, setText] = useState(name);
const refInput = useRef();
useEffect(function() {
// 如果输入框存在，则给予焦点
if (refInput.current) refInput.current.focus();
});
function remove() {
setItems(function(items) {
items = items.filter(function(item) {
// 移除索引等于 item.key 的项
if (index == item.key) return false;  // 移除
else return true;  // 保留
});
console.log(items);
return [...items];
});
}
function modify() {
setModifyOn(!modifyOn);
}
function change(event) {
// console.log(event.target.value);
setText(event.target.value);
}
function blur(event) {
// 移除输入框
setModifyOn(false);
// 修改 items 变量中的项
setItems(function(items) {
items = items.map(function(item) {
// 修改索引等于 item.key 的项
if (index == item.key) item.name = event.target.value;
return item;
});
return [...items];
});
}
return (

{ modifyOn ?
 :
{text}
}
&nbsp;
修改
&nbsp;
删除

);
}
export default Item;
```

我们来点击列表中第一个项目的 `修改` 按钮，焦点便会直接移动到输入框上（图 5-16）。

![](img/611554_1_En_5_Fig16_HTML.jpg)

React 应用的一个页面截图，显示有菜单栏。其中有一个名为“添加项目”的图标。页面显示已添加了三个项目。在项目列表中，每个项目旁边都有修改和删除图标。项目 1 正在被修改。

**图 5-16** 输入框直接获得焦点

## 结论

本章探索了如何使用 React 创建和管理列表。我们学习了如何处理带有唯一键的列表项，以及如何根据用户事件动态更新列表。本章所学技能对于创建各种类型的 Web 应用程序非常有用，包括企业仪表盘、待办事项应用或电子商务应用。通过运用这些技能，您能够创建动态且可交互的列表，从而使用户能够高效地操作和可视化数据。

现在，我们仅在 5 天内就完成了 React 的学习！您已掌握本书中有效使用 React 的基本要素，并理解了其内部运作机制。如果本书令您满意，恳请您在您使用的社交媒体平台上发表评论。除了购买本书，这将是对我最好的回报！

在下一章中，我们将为您总结之前使用的 JavaScript 特性。

# 6. JavaScript 要点回顾

这里是本书《5 天精通 React》的最后一章“JavaScript 要点回顾”。在深入 React 世界之前，回顾 JavaScript 的基础知识很重要。本章旨在帮助您回忆并复习本书中使用的关键 JavaScript 概念。

我们将涵盖诸如变量、数组、对象、箭头函数和模块等关键概念。我们还将探讨一些更高级的概念，比如异步函数。

*   如果您已经熟悉 JavaScript，本章将帮助您回忆并确保您拥有理解 React 代码示例所需的基础知识。

*   如果您是 JavaScript 新手，本章将为您提供扎实的基础，以便掌握我们将在全书中使用的概念。

准备好巩固您的 JavaScript 知识了吗？让我们开始吧！

## 在 JavaScript 中使用 `let` 和 `var` 关键字

在 JavaScript 中，`let` 和 `var` 是用于声明变量的两个关键字。两者之间的主要区别在于变量的作用域。`var` 关键字具有函数作用域，这意味着变量在其声明的函数内部以及该函数内部的任何位置都可以访问。

例如：

*使用 `var` 定义变量*

# JavaScript 变量作用域与对象操作

## 变量作用域：`var` 与 `let`

```javascript
function example() {
var x = 10;
if (true) {
var x = 20; // 变量 x 在函数 example() 内部是可访问的
}
console.log(x); // 显示 20
}
```

在这个例子中，变量 `x` 在函数 `example()` 内声明，但它在 `if` 块内也可以访问，因为 `var` 具有函数作用域。因此，编写 `var x = 20;` 并不会创建一个新变量，因为变量 `x` 之前已经声明过，并且可以直接在 `if` 块内访问。通过编写 `var x = 20;`，我们只是修改了之前创建的变量的值。

另一方面，`let` 关键字具有块级作用域，这意味着变量只能在其声明的块内以及该块内部的所有嵌套块中访问。

例如：

使用 `let` 定义变量

```javascript
function example() {
let x = 10;
if (true) {
let x = 20; // 变量 x 仅在 "if" 块内可访问
}
console.log(x); // 显示 10
}
```

在这个例子中，变量 `x` 在函数 `example()` 内声明。然而，在 `if` 块内第二次声明 `x` 创建了一个新的变量 `x`，它只能在该块内访问。`if` 块外部的变量 `x` 保持其初始值 10。

总而言之，`let` 和 `var` 的主要区别在于变量的作用域：`var` 具有函数作用域，而 `let` 具有块级作用域。通常建议在 JavaScript 代码中使用 `let` 而不是 `var`，因为它能更好地控制变量作用域，并有助于避免在不同块之间意外重用变量。

## 在 JavaScript 中使用 `const` 关键字

在 JavaScript 中，`const` 关键字用于声明一个在初始值赋值后无法重新赋值的变量。它创建了一个对值的常量、不可更改的引用。这意味着一旦将值赋给 `const` 变量，就不能在后面的代码中将其重新赋值为不同的值。

以下是对 `const` 关键字工作原理及其关键特性的说明：

使用 `const` 声明变量时，必须立即为其赋值。与 `var` 或 `let` 关键字不同，不能声明一个未初始化的 `const` 变量。

声明和初始化

```javascript
const pi = 3.14159;
```

一旦将值赋给 `const` 变量，其值就无法更改。尝试重新赋值 `const` 变量将导致错误。

值不可变性

```javascript
const pi = 3.14159;
pi = 3.14; // 这将导致错误
```

与使用 `let` 声明的变量一样，`const` 变量具有块级作用域。它们只能在定义它们的块（由花括号括起来）内访问。

块级作用域

```javascript
if (true) {
const message = "Hello";
console.log(message); // 可以
}
console.log(message); // 错误：'message' 未定义
```

如果已经用 `const` 声明了一个变量，就不能在同一作用域内声明另一个同名变量。

不能重复声明

```javascript
const value = 42;
const value = 100; // 错误：标识符 'value' 已声明
```

当将 `const` 用于对象和数组时，对对象或数组本身的引用是不可变的，但对象内的属性或数组内的元素仍然可以修改。

修改对象的属性和数组的元素

```javascript
const person = { name: "Alice", age: 30 };
person.age = 31; // 有效，修改对象内部的属性
const numbers = [1, 2, 3];
numbers.push(4); // 有效，向数组添加元素
```

总而言之，`const` 关键字用于声明在初始赋值后应保持不变的变量。它确保变量引用的不可变性，但使用 `const` 声明的对象和数组内部的属性或元素仍然可以修改。对于在变量整个作用域内不应更改的值，请使用 `const`。

## 在 JavaScript 中操作对象

在 JavaScript 中，对象的结构化和解构是允许高效数据操作的技术。

## JavaScript 中对象与数组的解构与构造

### 第一步：构造一个对象

构造对象是指为该对象定义一个数据结构。你可以通过一组属性及其对应的值来创建一个对象。例如，你可以按如下方式创建一个包含 `name`、`age` 和 `city` 属性的 `person` 对象：

创建 `person` 对象

```javascript
const person = {
  name: "Gaby",
  age: 40,
  city: "Austin"
};
```

这样我们就可以访问 `person.name` (值为 “Gaby”)、`person.age` (值为 40) 和 `person.city` (值为 “Austin”)。

### 第二步：对象解构

另一方面，对象解构允许你提取对象属性并独立使用它们。例如，你可以按如下方式从 `person` 对象中提取 `name` 和 `age` 属性：

解构 `person` 对象

```javascript
const { name, age } = person;
```

在这个例子中，我们创建了两个变量 `name` 和 `age`，它们与 `person` 对象中的同名属性相对应。现在我们可以独立于对象的其他部分来使用这些变量。解构也可以用于更简洁地将参数传递给函数。例如，你可以创建一个函数，它接受一个 `person` 对象作为参数并显示该人物的姓名和年龄：

在函数定义中使用解构

```javascript
function displayNameAge({ name, age }) {
  console.log(`The name is ${name} and the age is ${age}`);
}
```

在这个例子中，我们使用解构从作为参数传入的 `person` 对象中提取 `name` 和 `age` 属性。我们现在可以像这样使用 `person` 对象来调用这个函数：

使用该函数

```javascript
displayNameAge(person);
```

这将在控制台中显示 “The name is Gaby and the age is 40”。

总而言之，JavaScript 中的对象构造和对象解构是强大且高效的技术，可以实现简洁的数据操作。

### 第三步：将对象作为函数参数传递

在 JavaScript 中，`{ key1, key2 }` 这种写法被用于函数参数中，以执行对象解构。这种写法允许你解构一个字面量对象，提取指定属性关联的值，并将它们赋值给与属性同名的变量。

下面是一个例子来说明其用法：

对象作为函数参数

```javascript
function displayDetails({ name, age }) {
  console.log(`Name: ${name}`);
  console.log(`Age: ${age}`);
}

const person = {
  name: "Gaby",
  age: 40,
  city: "Austin",
  profession: "Developer",
};

displayDetails(person);    // 显示 "Name: Gaby" 和 "Age: 40"
```

在这个例子中，`displayDetails()` 函数接受一个对象作为参数，并解构该对象以提取与 `name` 和 `age` 属性关联的值。然后使用提取出的值来显示该人物的详细信息。

需要注意的是，如果解构写法中指定的属性在对象中不存在，那么它的值将是 `undefined`。此外，还可以使用 `{ property: newVariable }` 这种语法来重命名提取出的变量。

总而言之，函数参数中的 `{ key1, key2 }` 写法允许进行对象解构，提取与指定属性关联的值。这带来了更简洁、更易读的代码，避免了在函数体内部直接访问属性。

### 第四步：在对象中使用 “...” 符号

现在我们来解释一下在对象中使用 “...” (三个连续的点) 符号的问题。JavaScript 中的 “...” 符号，也称为展开或剩余运算符，用于展开或收集数组或对象的元素。

当与对象一起使用时，“...” 符号会创建原始对象的一个浅拷贝，包含其所有属性及对应的值。例如：

在对象中使用 “...” 符号

```javascript
const object1 = { x: 1, y: 2 };
const object2 = { ...object1 };
console.log(object2);     // { x: 1, y: 2 }
```

在这个例子中，“...” 符号被用来将 `object1` 的属性展开到 `object2` 中。这会创建 `object1` 的一个浅拷贝，具有相同的属性和值。

如果你写成 `const object2 = object1;`，那效果是完全不同的！这条语句创建了一个变量 `object2`，它与 `object1` 具有相同的内存引用，因此引用了与 `object1` 相同的内容。如果你修改了 `object1` 或 `object2` 的内容，另一个对象也会被相应修改。

“...” 符号也可以用于将多个对象合并成一个。例如：

*使用 “...” 合并对象*

```
const object1 = { x: 1, y: 2 };
const object2 = { z: 3 };
const object3 = { ...object1, ...object2 };
console.log(object3);    // { x: 1, y: 2, z: 3 }
```

在这个例子中，“...” 符号被用来将 `object1` 和 `object2` 对象的属性合并到一个新的对象 `object3` 中。

需要注意的是，“...” 符号只创建原始对象的一个浅拷贝。如果对象包含本身也是对象或数组的属性，这些属性不会被深拷贝，并且在原始对象和拷贝之间仍然是共享的（因为复制的是对象或数组的引用，所以它们在原始对象和新对象之间共享）。

---

## 在 JavaScript 中操作数组

在 JavaScript 中，数组是一种数据结构，允许你将多个元素存储为一个有序列表并进行访问。

### 第一步：构造一个数组

JavaScript 中的数组构造指的是创建、初始化和操作数组以存储和组织数据。

在 JavaScript 中，创建数组有几种方式。最常见的方式是声明一个空数组，然后使用 `push()` 方法添加元素。例如：

*使用 `push()` 方法创建数组*

```
let array = [];
array.push(1);
array.push(2);
array.push(3);
console.log(array);    // [1, 2, 3]
```

另一种常见的创建数组的方法是使用数组字面量表示法，它允许你在一步之内声明并初始化数组。例如：

*使用 `[]` 创建数组*

```
let array = [1, 2, 3];
console.log(array);    // [1, 2, 3]
```

### 第二步：数组解构

JavaScript 中的数组解构指的是将数组中的元素提取到单独的变量中。这个特性对于以更简洁和可读的方式操作数组非常有用。例如：

*将数组解构到单独的变量中*

```
let array = [1, 2, 3];
let [firstElement, secondElement, thirdElement] = array;
console.log(firstElement);   // 1
console.log(secondElement);  // 2
console.log(thirdElement);   // 3
```

### 第三步：在数组中使用 “...” 符号

解构还允许你使用 “...” 语法获取数组的一部分。例如：

*使用 “...” 符号解构数组*

```
let array = [1, 2, 3, 4, 5];
let [a, b, ...rest] = array;
console.log(a);     // 1
console.log(b);     // 2
console.log(rest);  // [3, 4, 5]
```

在这个例子中，“...” 符号被用来获取数组中剩余的元素，在将前两个元素分配给变量 `a` 和 `b` 之后。变量 `rest` 将包含元素 3、4 和 5，作为一个数组，即 `[3, 4, 5]`。

---

## 在 JavaScript 中使用模块的导入和导出

在 JavaScript 中，模块是可以包含函数、变量和类的代码文件，这些内容可以被导入并在其他代码文件中使用。模块允许对 JavaScript 代码进行结构化组织，使其更具模块化，更易于维护。

在 JavaScript 中，有多种定义和导入模块的方式，但最常见的方法是使用 `import` 和 `export` 语法。模块可以使用 `export` 和 `export default` 关键字导出，也可以使用 `import` 关键字导入。

下面是一个简单的例子，说明如何在 JavaScript 中创建和使用模块（文件 `myModule.js`）：

*文件: `myModule.js`*

```javascript
export const myVariable = "Hello world";
export function myFunction() {
    console.log("This is my function");
}
export default class MyClass {
    constructor() {
        console.log("This is my class");
    }
}
```

我们在模块 `myModule.js` 中导出了变量 `myVariable`、函数 `myFunction()` 和 JavaScript 类 `MyClass`。在另一个 JavaScript 文件（例如 `test.js`）中，我们导入这些先前导出的元素：

*文件：test.js*

```javascript
import { myVariable, myFunction } from './myModule.js';
import MyClass from './myModule.js';
console.log(myVariable);
myFunction();
const myInstance = new MyClass();
```

你也可以将 `import` 语句写成一行，如下所示：

*文件：test.js*

```javascript
import MyClass, { myVariable, myFunction } from './myModule.js';
console.log(myVariable);
myFunction();
const myInstance = new MyClass();
```

这样，我们就可以在 `test.js` 文件中访问 `myModule.js` 文件中导出的元素。

### 步骤 1：在 HTML 文件中使用模块

要在 HTML 文件中使用 JavaScript 模块，我们使用 `<script>` 标签，并将其 `type` 属性设置为 `module`。下面是一个导入名为 `myModule.js` 的模块的 HTML 代码示例：

*文件：index.html*

```html
<!DOCTYPE html>
<html>
<head>
    <title>在 HTML 中使用模块的示例</title>
</head>
<body>
    <h1>在 HTML 中使用模块的示例</h1>
    <script type="module">
        import { myFunction } from './myModule.js';
        myFunction();
    </script>
</body>
</html>
```

浏览器控制台中会显示消息 “This is my function”，这表明 `myFunction()` 在 HTML 文件的 JavaScript 代码中可以被成功访问。

### 步骤 2：使用 `import` 语句

`import` 语句用于在 JavaScript 中将模块从一个文件导入到另一个文件。导入模块的基本语法如下：

*从模块导入数据*

```javascript
import { variableName, functionName } from './path/to/module';
```

此语法允许你从模块中导入特定的变量或函数。该模块的路径应相对于当前 JavaScript 文件。以下是在 JavaScript 中使用 `import` 语句的一些示例：

*在模块中使用 `import`*

```javascript
// 导入特定变量
import { myVariable } from './myModule.js';
console.log(myVariable);

// 导入多个变量和一个函数
import { myVar1, myVar2, myFunction } from './myModule.js';
console.log(myVar1);
console.log(myVar2);
myFunction();

// 导入所有导出的变量和函数
import * as myModule from './myModule.js';
console.log(myModule.myVar1);
console.log(myModule.myVar2);
myModule.myFunction();
```

在这些示例中，`import` 语句用于从模块中导入特定的变量和函数。在最后一个示例中，使用 `*` 运算符导入了所有导出的变量和函数，并创建了一个别名 `myModule` 来访问这些导出的元素。需要注意的是，`import` 语句只能在模块上下文中使用。JavaScript 文件必须通过在调用它的 HTML 文件的 `<script>` 标签中使用 `type=module` 指令，才能被显式标记为模块。

### 步骤 3：使用 `export` 语句

JavaScript 中的 `export` 语句用于将变量、函数、类或其他元素从一个 JavaScript 文件导出到另一个文件。导出的元素可以通过导入包含它们的模块在其他文件中使用。在 JavaScript 中，有两种主要的导出方式：使用 `export` 语法或 `export default` 语法。`export` 语法用于导出命名的元素。例如，要从文件 `myModule.js` 中导出一个命名变量 `myVariable` 和一个命名函数 `myFunction`，可以使用以下语法：

*导出变量（文件 `myModule.js`）*

```javascript
export const myVariable = "Hello world";
export function myFunction() {
  console.log("This is my function");
}
```

然后，可以使用 `import` 语句将这些导出的元素导入到另一个文件中。示例如下：

*在另一个模块中导入变量*

```javascript
import { myVariable, myFunction } from './myModule.js';
console.log(myVariable); // 显示 "Hello world"
myFunction(); // 显示 "This is my function"
```

### 步骤 4：使用 `export default` 语句

`export default` 语法用于从模块中导出一个默认元素。例如，要从文件 `myModule.js` 中导出一个默认类，可以使用以下语法：

*使用 `export default`（文件 `myModule.js`）*

```javascript
export default class MyClass {
  constructor() {
    console.log("This is my class");
  }
}
```

在此示例中，`MyClass` 类被作为默认值导出。可以使用以下语法将其导入另一个文件：

*在另一个模块中导入变量*

```javascript
import MyClass from './myModule.js';
const myInstance = new MyClass(); // 创建 MyClass 类的一个新实例
```

总之，JavaScript 中的 `export` 语句允许你从模块中导出元素，以便在其他 JavaScript 文件中可用。它可以用于导出变量、函数、类或其他元素，并且可以与 `import` 语句结合使用，以创建模块化和可重用的 JavaScript 应用程序。

### 步骤 5：`export` 与 `export default` 语句的区别

在 JavaScript 中决定使用 `export` 还是 `export default`，取决于你希望如何暴露模块元素以及后续如何导入它们。`export` 语法用于从模块中导出多个命名的元素。这意味着当导入一个模块时，导出的元素必须使用其原始名称导入，并用花括号括起来。例如：

*先导出，再导入*

```javascript
// 在文件 "myModule.js" 中
export const myVar1 = "Hello";
export const myVar2 = "World";
export function myFunction() {
  console.log("This is my function");
}

// 在导入该模块的文件中
import { myVar1, myVar2, myFunction } from './myModule.js';  // 使用花括号
```

在此示例中，导出的元素必须使用其原始名称导入，并用花括号括起来。如果我们尝试使用与导出时指定的名称不同的名称导入元素，将会产生错误。`export default` 语法用于从模块中导出一个默认元素。这意味着被导出为默认值的元素可以在以后使用我们选择的任何名称进行导入。在一个模块中只能将一个元素导出为默认值，以避免混淆。JavaScript 会理解我们想要导入模块中的默认导出元素，因为我们导入它时不使用花括号表示法，这与使用 `export` 语句导出的元素不同，后者在导入时必须使用花括号表示法。例如：

*先导出默认值，再导入*

```javascript
// 在文件 "myModule.js" 中
export default class MyClass {
  constructor() {
    console.log("This is my class");
  }
}

// 在导入该模块的文件中
import MyCustomName from './myModule.js';   // 不使用花括号
const myInstance = new MyCustomName();
```

在此示例中，默认导出的元素（`MyClass` 类）可以使用我们选择的名称（本例中为 `MyCustomName`）进行导入。如果我们希望为导入的元素赋予更有意义的名称或避免命名冲突，这会很有用。总之，`export` 用于从模块中导出多个命名的元素，而 `export default` 用于导出在导入时将被视为默认值的元素。选择使用哪一种取决于我们希望如何暴露模块元素以及希望如何将它们导入到其他文件中。

## 在 JavaScript 中使用箭头函数

箭头函数是 ECMAScript 6 (ES6) 中引入的一种新的函数语法，用于以更简洁、更易读的方式编写函数。以下是箭头函数与传统函数的主要区别：

- **更简洁的语法**：箭头函数比传统函数拥有更简洁的语法。与经典的 `function() {函数体}` 不同，箭头函数的写法是：`() => {函数体}`。

## 理解 JavaScript 中的箭头函数与数组方法

### 没有绑定的 “this” 关键字

在传统函数中，“this” 关键字绑定到调用该函数的对象。而在箭头函数中，“this” 则绑定到函数定义时的词法上下文。这意味着箭头函数中的 “this” 指向其父级作用域中的 “this”（即箭头函数中的 “this” 值将与父级作用域中的 “this” 值相同）。

除了写法更简洁之外，在 JavaScript 代码中使用箭头函数的决定性因素，主要是我们对 `this` 变量期望的值。

现在，我们先来看看这些函数的语法，然后解释每个用例中 “this” 的值。

### 第一步：使用箭头函数语法

首先，我们来检查一下这些函数的编写语法。下面是一个示例：

#### 使用传统函数和箭头函数

```javascript
// 计算数字平方的传统函数
function square(x) {
  return x * x;
}

// 计算数字平方的箭头函数
const square2 = (x) => x * x;

// 使用函数
console.log(square2(5)); // 结果: 25
```

在这个例子中，第一个函数是一个计算数字平方的传统函数。第二个函数是同一函数的箭头函数版本，它使用了更简洁的语法。两个函数的功能相同，但箭头函数版本更简洁，也更容易阅读。

请注意，箭头函数语法包括参数周围的括号（本例中为 `x`），后跟箭头 `=>`，然后是函数体（本例中为 `x * x`）。这里箭头函数版本不需要 `return` 关键字，因为它会自动返回计算后的值。

下面是一个在 JavaScript 中使用 `return` 语句的箭头函数示例：

#### 使用 `return` 关键字的函数

# JavaScript 箭头函数与数组方法详解

## 传统函数与箭头函数

```javascript
// 在数组中查找最大数字的传统函数
function findLargest(array) {
  let largest = 0;
  for (let i = 0; i < array.length; i++) {
    if (array[i] > largest) {
      largest = array[i];
    }
  }
  return largest;
}

// 在数组中查找最大数字的箭头函数
const findLargest2 = (array) => {
  let largest = 0;
  for (let i = 0; i < array.length; i++) {
    if (array[i] > largest) {
      largest = array[i];
    }
  }
  return largest;
};

// 使用函数
console.log(findLargest2([4, 8, 2, 10, 5])); // 结果: 10
```

在这个例子中，第一个函数是一个在数组中查找最大数字的传统函数。第二个函数是同一函数的箭头函数版本，它使用了更简洁的语法。两个函数的功能相同，箭头函数版本也使用了 `return` 语句来返回计算后的值。

请注意，箭头函数语法仍然包括参数周围的括号和 `=>` 箭头，但这次还使用了花括号来界定函数体。并且使用了 `return` 语句来返回计算后的值。

## 理解箭头函数中 “this” 的值

箭头函数中 “this” 的值是由函数定义时的词法上下文决定的，这与传统函数中 “this” 的值是由函数如何被调用所决定的规则不同。

在箭头函数中，“this” 指向父级作用域中 “this” 的值。这意味着，例如，如果箭头函数是在一个对象内部定义的，那么箭头函数中的 “this” 指向的是父级对象，而不是调用该函数的对象。

下面是一个说明此概念的示例：

### 传统函数和箭头函数中 “this” 的值

```javascript
const obj = {
  name: "John",
  sayHello: function() {
    console.log(`Hello, my name is ${this.name}`);  // "John" (this 指向 obj)
  },
  sayHelloArrow: () => {
    console.log(`Hello, my name is ${this.name}`);  // undefined (this 指向 obj 的父级)
  }
};

obj.sayHello();       // 结果: "Hello, my name is John"
obj.sayHelloArrow();  // 结果: "Hello, my name is undefined"
```

在这个例子中，对象 `obj` 包含两个函数：`sayHello()` 和 `sayHelloArrow()`。`sayHello()` 是一个常规函数，它使用 “this” 来访问对象的 “name” 属性；而 `sayHelloArrow()` 是一个箭头函数，同样使用 “this” 来访问 “name” 属性。

当调用 `sayHello()` 函数时，“this” 指向 `obj` 对象，从而可以访问 “name” 属性并在控制台中显示出来。然而，当调用 `sayHelloArrow()` 函数时，“this” 指向函数定义时的词法上下文，在本例中即全局上下文。因此，在箭头函数中 `this.name` 是 `undefined`，控制台会显示 `undefined`。

根据我们想要访问的 “this” 的值，我们会相应地选择使用常规函数还是箭头函数。

## 使用 JavaScript 数组类中的 `map()` 和 `filter()` 方法

`map(callback)` 和 `filter(callback)` 方法是 JavaScript 中用于操作数组（或对象集合）的两个常用的高阶函数。它们经常与 React 一起使用。下面是每个方法的解释。

### 使用 `map()` 方法

`map(callback)` 方法通过将给定的函数（这里命名为 `callback()`）应用于原始数组的每个元素，来创建一个新数组。`map()` 方法接受一个 `callback()` 函数作为参数。

然后，`callback()` 函数会被应用于原始数组的每个元素。这个函数最多可以接受三个参数：

- `element`：当前正在处理的元素
- `index`（可选）：数组中当前正在处理的元素的索引
- `array`（可选）：我们正在应用函数的原始数组

然后，`map()` 方法会返回一个新数组，其中包含将 `callback()` 函数应用于每个原始元素后的结果。结果数组的长度将与原始数组相同。

下面是一个简单的示例，以便更好地理解：

#### 使用 `map()` 方法

```javascript
const array = [1, 2, 3, 4, 5];
const doubledArray = array.map(function(element) {
  return element * 2;
});
console.log(doubledArray); // [2, 4, 6, 8, 10]
```

在这里，我们创建了一个包含数字的数组，然后使用 `map()` 方法创建了一个新数组，其中的数字与原始数组相同，但每个数字都乘以了 2。

`map()` 方法返回一个由原始数组元素构建的新数组。结果数组的元素数量将与原始数组相同。

为了减少结果数组中的元素数量，我们将使用 `filter()` 方法，它允许我们选择要包含在结果数组中的元素（但不对它们进行修改）。现在，让我们来看看 `filter()` 方法。

### 使用 `filter()` 方法

`filter(callback)` 方法同样会创建一个新数组，但它会过滤出原始数组中满足指定条件的那些元素。这个方法也接受一个 `callback()` 函数作为参数，该函数会被应用于原始数组的每个元素。这个 `callback()` 函数必须返回一个布尔值：如果该元素应该被保留在 `filter()` 方法返回的结果数组中，则返回 `true`，否则返回 `false`。

用于过滤的 `callback()` 函数也最多可以接受三个参数：

- `element`：当前正在处理的元素
- `index`（可选）：数组中当前正在处理的元素的索引
- `array`（可选）：正在应用函数的原始数组

然后，`filter()` 方法会返回一个新数组，其中包含原始数组中满足指定条件的所有元素。

下面是一个简单的示例，以便更好地理解：

#### 使用 `filter()` 方法

```javascript
const array = [1, 2, 3, 4, 5];
const filteredArray = array.filter(function(element) {
  return element % 2 === 0;  // 如果元素是偶数则返回 true（元素被保留），否则返回 false
});
console.log(filteredArray); // [2, 4]
```

在这里，我们创建了一个包含数字的数组，然后使用 `filter()` 方法创建了一个仅包含偶数的新数组。

## 在 React 中使用 `map()` 和 `filter()` 方法

`map()` 和 `filter()` 方法在 React 中被广泛用于操作数据数组和生成用户界面元素。

以下是在 React 中使用这些方法的一些原因：

- **列表渲染**：当你的 React 应用程序中有一个数据列表时，你可以使用 `map()` 方法来动态生成用户界面元素列表。例如，如果你有一个想要在屏幕上显示的名称列表，你可以使用 `map()` 为列表中的每个名称生成一个列表项。
- **数据过滤**：`filter()` 方法用于根据特定条件过滤数据列表。例如，你可以过滤一个产品列表，只显示有库存或特定价格的产品。
- **数据操作**：通过使用 `map()` 方法，你还可以操作列表中的数据，以创建可用于生成用户界面元素的新数据。例如，你可以获取一个原始数据列表，并使用 `map()` 创建一个新列表，其中的元素已根据某些业务规则进行了转换。
- **性能**：在 React 中使用 `map()` 和 `filter()` 通常优于传统的 `for` 循环，因为它可以提高性能。实际上，`map()` 和 `filter()` 方法针对数组处理进行了优化，并且通常可以比 `for` 循环更高效地执行。

总之，`map()` 和 `filter()` 方法在 React 中非常有用，可用于根据数据列表动态生成用户界面元素、根据特定条件过滤数据、操作数据以创建新数据以及提高性能。

## 在 JavaScript 中使用 Promise 对象

JavaScript 中的 `Promise` 对象用于处理异步任务，即那些不会立即完成的任务。`Promise` 对象代表一个可能不会立即可用，但会在未来的某个时间点被解决（即变得可用）的值。

### 步骤 1：Promise 对象定义

`Promise` 对象通常作为函数的返回值创建，因为它们提供了一种更清晰、更有结构的方式来处理异步任务。当执行一个异步任务时，它不会立即返回结果，因为它需要执行一个可能需要时间的操作（例如 HTTP 请求或文件读取）。在等待此操作完成期间，后续的代码会继续执行，这可能会导致同步和阻塞问题。

`Promise` 对象用于解决此问题。它们通过返回一个代表未来结果承诺的对象，提供了一种清晰且结构化的方式来处理异步任务。这个对象可用于附加回调函数，这些回调函数将在异步任务完成且结果可用时被调用。例如，一个执行 HTTP 请求的函数可以返回一个 `Promise` 对象，代表该请求结果的承诺。然后可以使用 `then()` 和 `catch()` 方法将回调附加到这个 `Promise` 对象上，以处理成功的结果或异步任务执行期间可能发生的错误。

总之，`Promise` 对象是作为函数的返回值创建的，用于以结构化的方式处理异步任务，方法是返回一个代表未来结果承诺的对象，并附加回调来处理结果或错误。

一个 `Promise` 对象可以处于以下三种状态之一：

- “pending”（待定）：`Promise` 对象的初始状态，表示异步任务当前正在执行。
- “resolved”（已解决）：`Promise` 对象以一个值被解决的状态。
- “rejected”（已拒绝）：`Promise` 对象以一个错误原因被拒绝的状态。

`Promise` 对象暴露了两个用于处理异步任务结果的方法：

- `then()` 方法：用于在任务成功解决时处理结果。
- `catch()` 方法：用于处理任务被拒绝时发生的错误。

通过使用 `Promise` 对象，可以更高效、更易于阅读和维护的方式在 JavaScript 中执行异步任务。

为了理解 `Promise` 对象的使用，让我们先看一个未使用它们的例子，然后再看一个使用了它们的相同例子。

### 步骤 2：不使用 Promise 对象

这是一个没有使用 `Promise` 对象的例子。假设我们想从服务器加载图像并在应用程序中显示它。如果不使用 `Promise` 对象，我们将不得不使用回调来处理异步：

不使用 `Promise` 对象

```
function loadImage(url, callback) {
  const img = new Image();
  img.onload = function() {
    // 没有错误
    callback(null, img);
  };
  img.onerror = function() {
    // 出错
    callback("无法加载图像。", null);
  };
  img.src = url;  // 图像加载
}
loadImage("https://example.com/image.jpg", function(error, img) {
  if (error) {
    console.error(error);
  } else {
    document.body.appendChild(img);
  }
});
```

这个例子使用 `Image` 对象从服务器加载图像。`loadImage()` 函数接收图像 URL 和一个回调函数作为参数。这个回调将在图像加载完成后被调用。图像加载后，可以在回调函数中进行进一步处理，以处理异步。回调函数有两个参数：一个可能的错误和加载的 `img`（图像）本身。

### 步骤 3：使用 Promise 对象

现在，这是使用 `Promise` 对象的相同例子：

使用 `Promise` 对象

```
function loadImage(url) {
  return new Promise(function(resolve, reject) {
    const img = new Image();
    img.onload = function() {
      // 没有错误
      resolve(img);
    };
    img.onerror = function() {
      // 出错
      reject("无法加载图像。");
    };
    img.src = url;  // 图像加载
  });
}
loadImage("https://example.com/image.jpg")
  .then(function(img) {
    document.body.appendChild(img);
  })
  .catch(function(error) {
    console.error(error);
  });
```

在这里，`loadImage()` 函数返回一个 `Promise` 对象，如果图像加载成功，则使用该图像解决该对象；如果加载失败，则使用错误消息拒绝该对象。通过使用 `then()` 方法，我们可以在图像加载完成后处理它，而使用 `catch()` 方法，我们可以处理发生的错误。在这个例子中使用 `Promise` 对象使代码更易读、更易理解，并提供了简化的错误处理。

## 在 JavaScript 中使用 “async” 和 “await” 语句

“async” 和 “await” 语句是 JavaScript 的特性，它们使使用 `Promise` 对象处理异步任务变得更加易读和易于理解。通过使用 “async” 和 “await” 语句，可以像编写同步代码（即指令按顺序执行）一样编写代码，同时仍然有效地管理异步任务。“async” 语句用于将一个函数标记为异步函数，允许在该函数内部使用 “await” 语句。“await” 语句用于等待一个 `Promise` 对象被解决，然后再继续执行代码。这避免了使用回调，并使代码更易于阅读和理解。

例如，下面是一个使用 `Promise` 对象发起 HTTP 请求的例子。然后我们将看到如何使用 “async” 和 “await” 语句编写相同的代码。

使用 `Promise` 对象发起 HTTP 请求

```
fetch("https://api.example.com/data")
  .then(response => response.json())
  .then(data => console.log(data))
  .catch(error => console.error(error));
```

JavaScript 中的 `fetch()` 和 `json()` 方法各自返回一个 `Promise` 对象，使得可以在这些方法上使用 `then()` 和 `catch()` 方法。现在，以下是我们如何使用 “async” 和 “await” 语句重写这段代码：

使用 “async” 和 “await” 语句发起 HTTP 请求

```
async function getData() {
  try {
    const response = await fetch("https://api.example.com/data");
    const data = await response.json();
    console.log(data);
  } catch (error) {
    console.error(error);
  }
}
getData();
```

在这里，`getData()` 函数被标记为 `async`，这使得在 `getData()` 函数内部可以使用 `await` 语句来等待 `fetch()` 函数和 `json()` 方法返回的 `Promise` 对象执行完毕。使用 `async` 和 `await` 语句，可以在高效管理异步任务的同时，编写出更具可读性、更易于理解的代码。

总而言之，`async` 和 `await` 语句的使用提供了一种更简单、更具可读性的方式来利用 `Promise` 对象处理异步任务。这有助于避免使用回调函数并降低代码复杂度。

### 创建能够使用 JavaScript `await` 语句的异步函数

现在我们来看看如何创建一个能够使用 `await` 语句的异步函数。为此，使用 `await` 的函数应属于以下两种情况之一：

*   该函数返回一个 `Promise` 对象。例如，前面的 `fetch()` 和 `json()` 方法就属于这种情况。
*   该函数使用 `async` 关键字声明。在这种情况下，该函数的返回值始终被视为一个 `Promise` 对象（即使该函数返回其他值）。

现在让我们来研究这两种情况。

#### 步骤 1：在返回 `Promise` 对象的函数中使用 `await`

要让函数能够与 `await` 一起使用，该函数可以返回一个 `Promise` 对象，或者使用 `async` 关键字声明。

下面是一个返回 `Promise` 对象的函数示例：

返回 `Promise` 对象的函数

# `async` 与 `await` 详解

## 在 `async` 函数中使用 `await`

```javascript
function wait(ms) {
  return new Promise(resolve => setTimeout(resolve, ms));
}
```

`wait(ms)` 函数接收一个毫秒数作为输入，并返回一个将在指定毫秒数后兑现（resolve）的 `Promise` 对象。该函数利用 `setTimeout()` 函数在指定延迟后触发 `Promise` 对象的兑现。

要将 `wait(ms)` 函数与 `await` 语句一起使用，只需在一个标记为 `async` 的函数中调用它即可，如下所示：

```javascript
async function myFunction() {
  console.log("Start");   // 显示 "Start"
  await wait(2000);       // 等待 2 秒
  console.log("End");     // 然后显示 "End"（2 秒后）
}
myFunction();
```

这个 `myFunction()` 函数使用 `await` 语句来等待 `wait()` 函数返回的 `Promise` 对象兑现。该函数首先在控制台打印 `Start`，然后使用 `await wait(2000)` 等待两秒钟，最后在控制台打印 `End`。

## 返回值的 `wait(ms)` 函数

当 `wait(ms)` 函数想要返回一个值时，你可以简单地将该值（`value`）作为参数提供给 `resolve(value)` 函数调用。`wait(ms)` 函数变为如下形式：

```javascript
function wait(ms) {
  return new Promise(resolve => setTimeout(() => resolve("Waiting for " + ms + " ms"), ms));
}
```

我们不能再像之前那样简单地写成 `setTimeout(resolve, ms)`，因为现在需要显式调用 `resolve()` 函数并将返回值作为参数传递。因此，新语法写为 `setTimeout(() => resolve(value), ms)`。

## 使用 `wait(ms)` 函数返回的值

我们使用 `wait(ms)` 函数返回的值的方式如下：

```javascript
async function myFunction() {
  console.log("Start");           // 显示 "Start"
  const result = await wait(2000); // 等待 2 秒
  console.log(result);            // 显示 wait() 函数返回的结果
  console.log("End");             // 然后显示 "End"
}
myFunction();
```

## 步骤 2：在使用 `async` 声明的函数中使用 `await`

这是调用函数时使用 `await` 语句的第二种方式。该函数必须在定义时使用 `async` 关键字声明。

使用 `async` 关键字声明的函数被认为会返回一个 `Promise` 对象。因此，它可以在被调用时使用 `then()` 和 `catch()` 方法，也可以与 `await` 关键字一起使用。

### 在 `myFunction()` 函数中使用 `await`

```javascript
function wait(ms) {
  return new Promise(resolve => setTimeout(() => resolve("Waiting for " + ms + " ms"), ms));
}
async function myFunction() {
  console.log("Start");             // 显示 "Start"
  const result = await wait(2000);  // 等待 2 秒
  console.log(result);              // 显示 wait() 函数返回的结果
  console.log("End");               // 然后显示 "End"
  return "myFunction(): Waiting for 2000ms";
}
async function myMainFunction() {
  const result = await myFunction();
  console.log("result =", result);
}
myMainFunction();
```

由于 `myFunction()` 是用 `async` 声明的，因此可以在一个名为 `myMainFunction()` 的新函数中使用 `await` 关键字来调用它。`myFunction()` 返回的结果将作为 `myMainFunction()` 中的返回值被异步使用（等待两秒后）。同样的过程也可以使用 Promise 和 `then()` / `catch()` 方法来编写：

### 使用 Promise 代替 await

```javascript
function wait(ms) {
  console.log("wait(" + ms + ")");
  return new Promise(resolve => setTimeout(() => resolve("Waiting for " + ms + " ms"), ms));
}
async function myFunction() {
  console.log("Start");             // 显示 "Start"
  const result = await wait(2000);  // 等待 2 秒
  console.log(result);              // 显示 wait() 函数返回的结果
  console.log("End");               // 然后显示 "End"
  return "myFunction(): Waiting for 2000ms";
}
myFunction().then((res) => { console.log(res) });
```

在 `myFunction()` 这个 Promise 上使用的 `then(res)` 方法，允许我们在参数 `res` 中获取该 Promise 的结果，即字符串 “myFunction(): Waiting for 2000ms”。

## 本书总结

《5 天精通 React》是一本全面的指南，使读者能够在短短五天内学习 JavaScript 库 React 的基础知识。本书涵盖了组件创建、JSX 使用、事件处理、Hook 使用等关键概念。读者已经对 React 有了深刻的理解，现在可以使用它来构建现代的 Web 应用程序。通过本书获得的技能使读者能够从事实际项目，并创建交互式用户界面、表单和控件、仪表盘、电子商务应用程序等等。

此外，读者可以利用从本书中学到的技能继续学习和探索 React。在线资源非常丰富，并且有许多可以增强 React 技能的补充工具和库。

总而言之，希望《5 天精通 React》对你来说是一次丰富而有教育意义的学习体验！本书提供了对 React 库的扎实理解，并使读者能够发展实用的 Web 开发技能。从本书获得的技能为成为一名有能力且高效的 React 开发者奠定了坚实的基础，也为将来继续探索 React 提供的众多可能性打下了基础。

## 索引

**A, B**

`App()` 函数

自动启动

**C**

`callback()` 函数

`catch()` 方法

`change()` 函数

`clearInterval()` 函数

“const” 关键字

`Counter()` 函数

`createContext()` 方法

`create-react-app` 命令

自定义 Hook

组件更新

数据格式化

从服务器获取数据

过滤显示的数据

限制计数器值

响应式变量

**D**

DevTools 工具

`displayDetails()` 函数

文档对象模型 (DOM)

**E**

电子商务应用程序

事件处理

点击事件，按钮

捕获事件

组件

计数器组件

增加按钮

周期性计数器，开始按钮

元素

输入字段

App 组件

数字

显示的计数器

显示值

`focus()` 方法

实时求和

**F**

`fetch()` 和 `json()` 方法

`fetch(url)` 方法

`filter()` 方法

`focus()` 方法

`forceUpdate()` 函数

**G**

`getData()` 函数

**H**

# `handleClick()` 函数

# `handleIncrement()` 函数

# Hooks

## 定义

## 函数

## 主要规则

# `useContext()` 方法

## 子组件

## 父级 App 组件

## 响应式变量

## 解决问题

## `useContext()` Hook

## `useEffect()`

## `useReducer()` Hook

### 动作参数

### 计数器组件

### 功能

### 状态参数

## `useState()`

## `useRef()`

# `useState(initValue)`

# `useState()` 方法

## 无限循环

## 响应式变量

# I

## `incrValue()` 函数

# J

## JavaScript 库

## JavaScript 要点回顾

### 箭头函数

### async 和 await 语句

### 异步函数

### const 关键字

### 导入/导出模块

#### 示例

#### export default 语句

#### export *与* export default 语句

#### 函数

#### HTML 文件

#### 语句

### let 和 var 关键字

### 操作数组

#### 解构

#### 记号

#### 结构化

### 操作对象

#### 函数参数

#### 记号对象

#### 对象解构

#### 结构化

### `map()`/`filter()` 方法

### Promise 对象

#### 定义

#### 使用对象

#### 不使用对象

### `json()` 方法

# JSX 代码

## HTML 和 JavaScript

## JavaScript

## JavaScript 代码

## `React.Fragment` 组件

## 样式

## 编写条件

### App.js 文件

### 结束属性

### JavaScript 函数

### JavaScript 三元运算符

## 编写循环

### 调用的函数

### key 属性

### key 属性，列表元素

### 列表元素，`map()` 方法

### `map()` 方法

### 值

### `jsx.push()` 方法

# K

## “key” 属性

# L

## `loadImage()` 函数

# M

## `map(callback)` 方法

## `map()` 方法

## `modify()` 函数

## `myFunction()` 函数

# N

## `npm command`

# O

## `onChange` 事件

## `onClick` 属性

## `ondoubleclick` 属性

## `onKeyDown` 属性

# P, Q

## `parseInt()` 函数

## `parseInt(props.init)` 函数

## `preventDefault()` 方法

# R

## React

### 分析主要文件

#### App.js 文件

#### 目录

#### index.html 文件

#### index.js 文件

### 组件

### `create-react-app` 命令

### 创建组件

#### App.css 文件

#### App.js/Counter.js 文件

#### 属性

#### 计数器组件代码

#### DevTools，安装

#### 显示计数器

##### `setInterval()`

##### `useEffect()` 方法

##### `useState()` 方法

#### 分解应用程序，组件

#### 定义

#### JSX 语法

#### 协调过程

#### 用户友好

#### 虚拟 DOM

#### 虚拟树，创建

### ReactDOM

### `React.Fragment` 组件

#### 表单

#### `<Fragment>` 标签

#### HTML 元素

#### `<React.Fragment>` 标签

#### `<>` 标签

### React 库

### React Native

### `remove()` 方法

### `restart()` 函数

### `res.text()` 方法

### `root.render()` 方法

# S

## `sayHelloArrow()` 函数

## `sayHello()` 函数

## `setCount()` 函数

## `setCount(newValue)` 函数

## `setInterval()` 函数

## `setInterval()` 方法

## `setItems` 属性

## `setItems()` 函数

## `setItems()` 方法

## `setKey(value)` 方法

## `setTimeout()` 函数

## `setTotal` 属性

## `setTotal()` 函数

## `setTotal()` 方法

## `setValue()` 函数

## `setValue()` 方法

## `sort()` 方法

## “src” 目录

# T

## 任务列表

### 添加项目

#### 应用程序屏幕

#### 组件

#### create-react-app

### 修改项目

#### 输入字段

#### key 属性

#### modifyOn

#### 验证

### 移除项目

## `then()` 方法

# U

## `useContext()` Hook

## `useContext()` 方法

## `useEffect(callback)` 方法

## `useEffect()` 方法

## `useFetch()` 方法

## `useReducer()` 方法

## `useRef()` Hook

## `useRef()` 方法

## `useState()` Hook

## `useState(initValue)` 方法

## `useState()` 方法

# V, W, X, Y, Z

## “var” 关键字

## 虚拟 DOM