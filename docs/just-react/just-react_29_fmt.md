# 第一部分的主要任务

第一部分的主要任务是通过应用一些样式和重构来构建注册表单。在本章中，你还会初步了解 Fluent UI。我们将为应用程序添加更多组件，并让各组件更具内聚性。在接下来的几节中，我们将致力于设计一个用于存储和显示学生详细信息的列表。我们会加入添加、删除和编辑项目的功能，从而让表单与列表组件之间实现更多交互。

本章将运用 React 最推荐的概念来构建一个功能完整的应用程序。学完本章后，你将熟练掌握如何在组件之间管理状态。

## VS Code 扩展

在开始本章之前，建议你在 Visual Studio Code (VS Code) 中安装一些扩展，以获得更佳的开发体验。你可以在 VS Code 中安装多种扩展。进入扩展选项卡，输入扩展名并安装即可。我建议至少安装 `Prettier`、`ESLint`、`ES7 React/Redux/GraphQL/React-Native snippets`、`VS Code React Refactor` 和 `JS JSX Snippets`。另一个有用的扩展是 `JavaScript Booster`。你随时可以在扩展搜索栏中输入 `React`，查看扩展详情，如果觉得有用就安装。选中某个扩展后，可以在底部看到其详细信息。

© Hari Narayn 2022

H. Narayn，*《Just React！》* [，https://doi.org/10.1007/978-1-4842-8294-6_4](https://doi.org/10.1007/978-1-4842-8294-6_4#DOI)

## 第四章 用 React 思维思考

**注意** 如果你想在 VS Code 中复制一行或多行代码，请选中要复制的代码，然后按 `Shift+Alt+向下箭头`。这样就会将选中的一行或多行代码复制到下方。

### 重构 React 表单

在上一章中，我们构建了一个供工作人员注册本科生和研究生的表单。在继续构建之前，我们先给它添加一些基本样式。

我们还会做一些代码重构。在 VS Code 中打开 `just-react` 项目。这是我们在第 [3 章](https://doi.org/10.1007/978-1-4842-8294-6_3)创建的注册项目。打开 `App.js`、`EnrolmentForm.js` 和 `App.css`，并根据以下列表进行更新。我会在列表后解释每个文件所做的更改。首先，打开 `App.js`，按照清单 4-1 替换代码。

**注意** 你可以在 GitHub 仓库的 Chapter [4](https://doi.org/10.1007/978-1-4842-8294-6_4) ➤ Projects ➤ `just-react` 路径下找到本章的最终项目代码。你可以通过本书的产品页面访问该仓库，地址为 [`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)。

***清单 4-1.*** `App.js`

```js
import "./App.css";

import EnrolmentForm from "./EnrolmentForm";

import { useState } from "react";

const App = () => {

const [program, setProgram] = useState("UG");

const [ugSeats, setUgSeats] = useState(60);

const [pgSeats, setPgSeats] = useState(40);

const handleChange = (event) => {

setProgram(event.target.value);

setPgSeats(pgSeats);

setUgSeats(ugSeats);

};

const setUpdatedSeats = (updatedSeats) => {

if (program === "UG") {

setUgSeats(updatedSeats);

} else {

setPgSeats(updatedSeats);

}

};

return (

<div className="App">

<div className="programs">

<h3 className="title">Student Enrolment Form</h3>

<ul className="ulEnrol">

<li className="parentLabels" onChange={handleChange}>

<input

type="radio"

value="UG"

name="programGroup"

defaultChecked

/>

Undergraduate

<input

type="radio"

className="radioSel"

value="PG"

name="programGroup"

/>

Postgraduate

</li>

<li>

<label className="parentLabels">

Remaining {program} Seats - {program === "UG" ? ugSeats :

pgSeats}

</label>

</li>

</ul>

</div>

<EnrolmentForm

chosenProgram={program}

setUpdatedSeats={setUpdatedSeats}

currentSeats={program === "UG" ? ugSeats : pgSeats}

/>

</div>

);

}

export default App;
```