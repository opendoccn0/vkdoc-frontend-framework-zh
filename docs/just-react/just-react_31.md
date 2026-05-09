# 第四章 思考 React

以下是对`EnrolmentForm.js`所做的更改，与我们在第三章[清单 3-14](https://doi.org/10.1007/978-1-4842-8294-6_3#PC40)中的最后一个列表相比：

1.  **进行语法更改** – 将组件函数更新为箭头函数。
2.  **从该文件中移除标题**，因为我们现在将标题放在了`App`组件中。
3.  **为了改善样式**，我将输入控件包裹在一个`<ul>`标签内。这类似于我们在`App.js`中所做的：
    ```
    <ul className="ulEnrol">
    ```
4.  **为名字和姓氏字段引入了一个属性`value`**。这允许我们在填写并提交表单后将值重置为空白：
    ```
    value={firstName}
    ```
5.  **将名字和姓氏的`onBlur`事件更改为`onChange`事件**。既然我们现在为字段分配了`value`属性，就必须有`onChange`事件；否则将不允许在输入字段中键入数据：
    ```
    const handleInputChange = (setInput, event) => {
      setInput(event.target.value);
    };
    ```
6.  **名字和姓氏元素的`onChange`事件现在调用相同的函数`handleInputChange`**，并将相应的`set`状态参数传递给它。该函数根据参数将输入值设置到状态变量中：
    ```
    onChange={(event) => handleInputChange(setFirstName, event)}
    ```
7.  **为电子邮件添加了一个新的字段和状态变量**。该字段的工作方式与名字和姓氏字段类似，只是我们将类型指定为`email`而不是`text`。这允许我们验证电子邮件格式。
8.  **与使用表单提交事件不同，我们有一个按钮点击监听器**。代码的行为与之前完全相同。现在，表单中没有`onSubmit`事件。取而代之的是，按钮上有一个`onClick`事件，它调用相同的`handleSubmit`函数：
    ```
    <input
      type="submit"
      id="btnEnrol"
      name="Enrol"
      alt="Enrol"
      value="Enrol"
      onClick={handleClick}
    />
    ```
9.  **将`handleSubmit`函数重命名为`handleClick`**，以与其被调用的事件保持一致。此外，我还添加了一些额外的行，我将在接下来的步骤中解释这些行：
    ```
    const handleClick = (event) => {
      handleInputReset("", "", "");
      setWelcomeMessage(
        `${firstName} ${lastName} enrolled. Email sent to - ${email}`
      );
      props.setUpdatedSeats(props.currentSeats - 1);
      event.preventDefault();
    };
    ```
10. **添加了一个新的函数`handleInputReset`**，当用户点击“Enrol”按钮时，该函数将重置表单输入值。正如你在更改 9 中看到的，这是从`handleClick`方法中以空参数调用的：
    ```
    const handleInputReset = (fname, lname, email) => {
      setFirstName(fname);
      setLastName(lname);
      setEmail(email);
    };
    ```
11. **正如你在更改 9 中看到的，我稍微更新了欢迎消息**，并包含了电子邮件内容。
12. **在大部分元素中添加或更新了类**。你可以在下面的`App.css`文件中看到这些类的定义。

以上就是对 JS 文件的全部更改。请仔细检查`EnrolmentForm.js`，确保一切正确无误。然后，使用以下更改更新`App.css`，这些更改定义了我添加到`App.js`和`EnrolmentForm.js`中的所有类的样式。用清单 4-3 中的代码替换整个`App.css`。

***

**清单 4-3.** `App.css`

```
.App {
  font-family: sans-serif;
  font-size: 26px;
  text-align: left;
  width: 100%;
  padding-top: 30px;
}

.programs {
  position: absolute;
  background: rgba(22, 61, 97, 0.794);
  left: 50%;
  height: 500px;
  width: 40%;
  transform: translate(-50%, 0%);
  text-align: center;
  color: rgba(31, 226, 80, 0.671);
}

.radioSel{
  margin-left: 30px;
}

.parentInputs {
  margin: 15px 0;
  font-size: 16px;
  padding: 10px;
  margin-left: 10px;
  width: 250px;
  border-top: none;
  border-left: none;
  border-right: none;
  background: rgba(245, 240, 240, 0.925);
  color: rgb(5, 19, 66);
  outline: none;
}

.title
{
  color:rgba(255, 166, 0, 0.897)
}

.parentLabels {
  padding-bottom: 20px;
}

.enrolContainer {
  position: absolute;
  top: 420px;
  left: 50%;
  transform: translate(-50%, -50%);
  width: 40%;
  height: 450px;
  text-align: center;
  display: flex;
}

.enrolForm {
```




```css
width: 100%;

transition: 0.2s;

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
```

## 第四章 思考 React

```css
.ulEnrol {

list-style-type: none;

padding: 0;

}

#btnEnrol {

border: 1px solid ;

background: rgb(50, 58, 59);

font-size: 18px;

color: white;

margin-top: 20px;

padding: 10px 50px;

cursor: pointer;

transition: 0.4s;

margin-bottom: 30px;

}

::placeholder {

color: rgba(83, 70, 70, 0.596);

opacity: 1;

}

.message {

color:rgba(31, 226, 80, 0.671);

}
```

更新完这三个文件后，从你的项目目录运行项目。打开终端，导航到 `just-react` 文件夹，然后运行 `npm start`。表单应该会出现在浏览器中。你可以填写详细信息并点击按钮。欢迎消息将会出现。同时，它还会清空表单字段。请参考图 4-1。

![](img/index-129_1.jpg)

## 第四章 思考 React

***图 4-1.** 在 React 中构建一个基本表单*

我们默认选择了本科生，标签显示剩余本科生名额 - 60。当你输入详细信息并点击按钮后，名额将减少到 59，标签会显示欢迎消息。请参考图 4-1。如果你选择研究生，标签将显示剩余研究生名额 - 40。当你提交一名学生时，名额会相应减少。

至此，我们已经为表单添加了一些基本样式并重构了代码。

我们还增加了一个电子邮件字段，并优化了一些函数。现在，让我们构建一个列表视图来显示所有已注册的学生及其详细信息。

### 组合反应

目前，我们有一个学生注册表单，工作人员可以输入本科生和研究生的学生信息。但我们无法查看已注册的学生。让我们在本节解决这个问题。我们可以创建一个视图，让工作人员可以查看已注册学生的详细信息。我们可以将列表视图放在表单底部。一旦工作人员输入学生信息，它就会添加到视图中。我们将移除当前的欢迎消息，因为当我们可以在底部的列表中显示添加的学生时，就不再需要它了。

**注意** 我不会在本节及后续章节中列出完整的组件代码。我会针对每个改动提供一段代码和解释，以便你轻松理解。但有时，你可能希望在每个阶段复制或引用完整的组件代码。你可以在 GitHub 仓库（[`github.com/Apress/Just_React`](https://github.com/Apress/Just_React)）的路径 第 [4](https://doi.org/10.1007/978-1-4842-8294-6_4) 章 ➤ 最终章代码 下找到它。你也可以从路径 第 [4](https://doi.org/10.1007/978-1-4842-8294-6_4) 章 ➤ 项目 下载或克隆 `just-react` 项目。克隆后，在运行代码之前，先从项目文件夹运行 `npm install` 来安装所有必需的 node 模块。

要添加详细信息列表视图，我们首先创建一个新的组件。右键单击 `src` 文件夹并创建一个新文件，将其命名为 `EnrolList.js`。创建另一个文件 `EnrolList.css`，只是为了将样式分开。

对于列表视图，我们使用 Fluent UI 元素而不是普通的 HTML 元素。

这将使你熟悉使用来自 Fluent UI 等 UI 库的元素。它带有额外的功能。

**注意** Fluent UI 是由微软使用 React 设计的一套用户体验 (UX) 框架。你可以在此处访问完整列表：[`developer.microsoft.com/en-us/fluentui#/`](https://developer.microsoft.com/en-us/fluentui#/)。有一个关于 React 元素和样式的部分。你可以通过从 Fluent UI 主页选择“react”下的“Controls/Styles”进入。




