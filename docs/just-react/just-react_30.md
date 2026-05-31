# 对 `App.js` 的更改

以下是对 `App.js` 自上次列出（即第 3 章中的 [代码清单 3-16](https://doi.org/10.1007/978-1-4842-8294-6_3#PC56)）以来所做的更改：

1.  进行了语法更改 – 将组件函数更新为箭头函数。

2.  添加了一个标题为“学生注册表”的页眉：

    ```html
    <h3 className="title">学生注册表</h3>
    ```

3.  添加了单选按钮，而不是我们之前使用的下拉菜单。这只是为了改善样式。我们将单选按钮包裹在一个`</li>`标签内。`<li>`标签的`onChange`事件调用`handleChange`方法。对于本科，我们使用`defaultChecked`属性默认选中了单选按钮。除此之外，我还为研究生单选按钮添加了一个类名。这是为了让它有左外边距：

    ```html
    <li className="parentLabels" onChange={handleChange}>
      <input
        type="radio"
        value="UG"
        name="programGroup"
        checked={true}
      />
      本科
      <input
        type="radio"
        className="radioSel"
        value="PG"
        name="programGroup"
      />
      研究生
    </li>
    ```

4.  现在我们只有一个标签来显示剩余座位，而不是两个标签。如果我们选择本科，这将显示剩余的本科座位；如果我们选择研究生，则显示剩余的研究生座位。我们不需要两个标签：

    ```html
    <label className="parentLabels">
      剩余 {program} 座位 - {program === "UG" ? ugSeats : pgSeats}
    </label>
    ```

5.  将所有输入控件包裹在一个`<ul>`标签内以改善样式：

    ```html
    <ul className="ulEnrol">
    ```

6.  使用另外两个状态更新（用于设置`ugSeats`和`pgSeats`）更新了`onChange`方法。这将确保当用户选择单选按钮时，它会用正确的座位数更新相应的状态变量。这将使剩余座位标签能够显示与所选课程对应的座位：

    ```javascript
    const handleChange = (event) => {
      setProgram(event.target.value);
      setPgSeats(pgSeats);
      setUgSeats(ugSeats);
    };
    ```

7.  在大多数元素中添加或更新了类。我在`App.css`文件中定义了这些类名，该文件稍后将提供。

一旦你更新了`App.js`并消化了我们所做的所有更改，请像 代码清单 4-2 中那样更新`EnrolmentForm.js`。

---

**代码清单 4-2.** `EnrolmentForm.js`

```javascript
import { useState } from "react";
import "./App.css";

const EnrolmentForm = (props) => {
  const [firstName, setFirstName] = useState("");
  const [lastName, setLastName] = useState("");
  const [email, setEmail] = useState("");
  const [welcomeMessage, setWelcomeMessage] = useState("");

  const handleClick = (event) => {
    handleInputReset("", "", "");
    setWelcomeMessage(`${firstName} ${lastName} 已注册。电子邮件已发送至 - ${email}`);
    props.setUpdatedSeats(props.currentSeats - 1);
    event.preventDefault();
  };

  // 输入值设置方法的变更
  const handleInputChange = (setInput, event) => {
    setInput(event.target.value);
  };

  // 设置输入字段
  const handleInputReset = (fname, lname, email) => {
    setFirstName(fname);
    setLastName(lname);
    setEmail(email);
  };

  return (
    <div>
      <div className="enrolContainer">
        <form className="enrolForm" name="enrolForm">
          <ul className="ulEnrol">
            <li>
              <label for="firstname"></label>
              <input
                type="text"
                className="inputFields"
                id="firstname"
                name="firstname"
                placeholder="名字"
                value={firstName}
                onChange={(event) => handleInputChange(setFirstName, event)}
              />
            </li>
            <li>
              <label for="lastname"></label>
              <input
                type="test"
                className="inputFields"
                id="lastname"
                name="lastname"
                placeholder="姓氏"
                value={lastName}
                onChange={(event) => handleInputChange(setLastName, event)}
              />
            </li>
            <li>
              <label for="email"></label>
              <input
                type="email"
                className="inputFields"
                id="email"
                name="email"
                placeholder="电子邮件"
                value={email}
                onChange={(event) => handleInputChange(setEmail, event)}
              />
            </li>
            <li id="center-btn">
              <input
                type="submit"
                id="btnEnrol"
                name="Enrol"
                alt="注册"
                value="注册"
                onClick={handleClick}
              />
            </li>
            <li>
              {" "}
              <label id="studentMsg" className="message">
                {welcomeMessage}
              </label>
            </li>
          </ul>
        </form>
      </div>
    </div>
  );
};

export default EnrolmentForm;
```



以下是排版后的 Markdown 文档：

