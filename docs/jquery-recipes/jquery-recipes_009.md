# 4. 表单验证

在本章中，你将探索表单验证的不同方法。你将学习本章中的以下技巧：

-   确认必填字段不为空
-   确认只允许输入数字
-   验证电话号码
-   验证用户 ID
-   验证日期
-   验证电子邮件地址
-   检查复选框是否被选中
-   检测单选按钮是否被选中
-   检测是否从选择元素中选中了某个选项
-   为选项和表单按钮应用样式
-   同时选中和取消选中所有复选框
-   验证两个字段
-   匹配密码和确认密码
-   禁用某些字段
-   验证整个表单

## 4.1 确认必填字段不为空

### 问题

你有一个表单中的文本输入字段，并且你希望它不能留空。用户必须在该字段中输入所需数据，否则如果留空，则会收到错误消息。

### 解决方案

制作一个 HTML 文件，显示一个包含标签、文本字段、错误消息和提交按钮的表单，如下所示：

**Signupform.html**

```
User Id * This field cannot be blank
```

由于 HTML 表单的目的是验证输入文本字段，而不是将输入的数据发送到其他页面进行处理，因此表单的 `action` 属性被留空。表单被赋予一个 id `signup`，方法设置为 `post`，尽管这对验证过程没有影响。标签消息 **User Id** 被包裹在一个 class 为 `label` 的 `span` 元素中。输入文本字段被赋予 class 名称 `infobox`，错误消息（**This field cannot be blank**）被存储为一个 class 为 `error` 的 `span` 元素，提交按钮被赋予 class `submit`。为表单的这四个项目分配 class 的原因是为了将 class 选择器 `.label`、`.infobox`、`.error` 和 `.submit`（在样式表 `style.css` 中定义）中定义的属性自动应用到表单的这四个项目上。带有相应 class 选择器的样式表如下：

**style.css**

```
.label {float: left; width: 120px; }
.infobox {width: 200px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 125px; margin-top: 10px;}
```

用于确认输入文本字段不为空并在留空时显示错误消息的 jQuery 代码如下：

**Signupformjq.js**

```
$(document).ready(function() {
$('.error').hide();
$('.submit').click(function(event){
var data=$('.infobox').val();
var len=data.length;
if(len<1)
{
$('.error').show();
event.preventDefault();
}
else
{
$('.error').hide();
}
});
});
```

### 工作原理

class 选择器 `.label` 的 `float` 属性设置为 `left`，以便下一个项目（输入文本字段）显示在其右侧，其 `width` 属性设置为 `120px`，以便为标签显示提供足够空间。class 选择器 `.infobox` 的 `width` 属性设置为 `200px`，这是输入文本字段的大小。class 选择器 `.error` 的 `color` 属性设置为 `red` 以突出显示它，左侧的 `padding` 设置为 `10px`，以保持与输入文本字段的距离。class 选择器 `.submit` 的 `margin-left` 和 `margin-top` 属性分别设置为 `125px` 和 `10px`，以便设置其与浏览器窗口左边界和输入文本字段的距离，因为你希望提交按钮出现在输入文本字段下方。

在上面的 jQuery 代码中，你可以看到错误消息最初是隐藏的，并且一个点击事件被附加到提交按钮上。在该点击事件的事件处理函数中，你提取了用户在输入文本字段（被赋予 class 名称 `infobox`）中输入的数据，并将其存储在一个名为 `data` 的变量中。你找出数据的长度，如果小于 1（意味着用户没有在文本字段中输入任何内容），你就让错误消息在屏幕上显示出来。事件对象的 `preventDefault()` 方法用于阻止提交按钮将用户输入的数据发送到服务器。

执行 jQuery 代码后，你会看到一个带有标签、输入文本字段和提交按钮的表单。如果你在文本字段中未输入任何内容的情况下点击提交按钮，你会看到文本字段旁边会显示一个红色的错误消息 **This field cannot be blank**，如图 4-1 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig1_HTML.jpg](img/192218_2_En_4_Fig1_HTML.jpg)

**图 4-1** 当输入文本字段留空时显示错误消息

如果你在文本字段中输入一些名称并点击提交按钮，你将不会收到任何错误消息，如图 4-2 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig2_HTML.jpg](img/192218_2_En_4_Fig2_HTML.jpg)

**图 4-2** 如果在输入文本字段中输入了数据，则不会显示错误消息

## 4.2 验证数字字段



### 问题
你有一个用于输入年龄的文本字段，并且希望确认其中输入的是数值，而不是任何字符或符号。

### 解决方案
用于显示包含标签、输入文本字段、错误消息和提交按钮的表单的 HTML 代码如下：

**Validatenum.html**

```html

Enter Age  Only numericals allowed

```

由于此 HTML 表单的目的是验证输入文本字段，而不是将输入的数据发送到其他页面进行处理，因此表单的 `action` 属性留空。表单被赋予了一个 `id` 为 `signup`，并且 `method` 设置为 `post`，尽管这对验证过程没有影响。标签消息 `User Id` 被包含在一个类为 `label` 的 `span` 元素中。输入文本字段被赋予类名 `infobox`，错误消息（`This field cannot be blank`）被存储为类为 `error` 的 `span` 元素，提交按钮被赋予类 `submit`。

为表单中所有四个项目分配类的原因是为了自动将类选择器 `.label`、`.infobox`、`.error` 和 `.submit`（在样式表 `style.css` 中定义）中定义的属性应用于表单中对应的四个项目。包含这些类选择器的样式表如下：

**style.css**

```css
.label {float: left; width: 120px; }
.infobox {width: 200px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 125px; margin-top: 10px;}
```

### 仅允许数值
用于检查文本字段中输入的年龄仅包含数值且不含文本或符号的 jQuery 代码如下：

**Validatenumjq.js**

```javascript
$(document).ready(function() {
$('.error').hide();
$('.submit').click(function(event){
var data=$('.infobox').val();
var len=data.length;
var c;
for(var i=0;i<len;i++)
{
c=data.charCodeAt(i);
if(c<48 || c>57)
{
$('.error').show();
event.preventDefault();
break;
}
else
{
$('.error').hide();
}
}
});
});
```

从这段代码中可以看到，使用了 `0` 和 `9` 的 ASCII 值来确保用户输入的值在 `0` 到 `9` 之间。`0` 的 ASCII 值是 `48`，`9` 的 ASCII 值是 `57`。如果输入的 ASCII 值小于 `48` 或大于 `57`，将显示错误。

### 也允许负值
有时在输入数值时也会遇到负值。在上述 jQuery 代码中，不允许任何符号（即不能使用 `-`（连字符或减号）），因此使用上述代码无法在文本字段中输入负值。让我们修改 jQuery 代码以也接受负值：

**Allownegativejq.js**

```javascript
$(document).ready(function() {
$('.error').hide();
$('.submit').click(function(event){
var data=$('.infobox').val();
var len=data.length;
var c;
for(var i=0;i<len;i++)
{
c=data.charCodeAt(i);
if((c<48 || c>57) && c!=45 )
{
$('.error').show();
event.preventDefault();
break;
}
else
{
$('.error').hide();
}
}
});
});
```

### 允许数值范围
你想要输入人的年龄，并且希望年龄在 `5` 到 `99` 的范围内（即，如果输入的年龄低于或高于给定范围，则希望在屏幕上显示错误消息）。用于输入 `5` 到 `99` 范围内数值的 jQuery 代码如下：

**Allowrangejq.js**

```javascript
$(document).ready(function() {
$('.error').hide();
$('.submit').click(function(event){
var data=$('.infobox').val();
var len=data.length;
var c=0;
var age=0;
var flag=0;
for(var i=0;i<len;i++)
{
c=data.charCodeAt(i);
if(c<48 || c>57)
{
$('.error').show();
flag=1;
event.preventDefault();
break;
}
else
{
$('.error').hide();
}
}
if(flag==0)
{
age=parseInt(data);
if(age<5 || age>99)
{
$('.error').show();
$('.error').text('Invalid Age. Please enter the age within the range 5 to 99');
event.preventDefault();
}
}
});
});
```

### 工作原理
你可以在上述 HTML 文件中看到，标签被设置为显示文本**输入年龄**，错误消息被分配了文本**仅允许数字**。此外，四个项目（标签、输入文本字段、错误消息和提交按钮）被分配了不同的类名（`label`、`infobox`、`error` 和 `submit`），以便将类选择器（在样式表 `style.css` 中定义）中定义的属性应用于它们。在本方法中，你使用了与配方 4-1 中相同的外部样式表 `style.css`。

你可以在*仅允许数值*部分的 jQuery 代码中看到，错误消息最初设置为`不可见`。点击事件被附加到提交按钮上，以便在点击提交按钮时执行其事件处理函数。在事件处理函数中，你看到输入文本字段中的数据（文本字段包含在类为 `infobox` 的 `span` 元素中）被检索并存储在一个名为 `data` 的变量中。计算其长度，然后执行一个 `for` 循环，循环次数为输入数据的长度，以解析其每个单独的字符。

在 `for` 循环中，你一次取一个字符（来自输入数据），并借助 `charCodeAt()` 找到其 ASCII 值。如果该字符的 ASCII 值低于 `48`（即 `0`）或大于 `57`（即 `9`），意味着它不是数值，你就使错误消息在屏幕上可见并退出循环。事件对象的 `preventDefault()` 方法用于阻止用户输入的数据被发送到服务器或用户导航到目标表单。

程序执行时，如果你在年龄后输入一些字符，你将得到错误消息**仅允许数字**，如图 4-3 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig3_HTML.jpg](img/192218_2_En_4_Fig3_HTML.jpg)

**图 4-3** 如果在年龄后出现字符，则会显示错误消息

即使字符出现在数字之间，也会显示错误，如图 4-4 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig4_HTML.jpg](img/192218_2_En_4_Fig4_HTML.jpg)

**图 4-4** 如果字符出现在数字之间，则会显示错误消息

此外，如果你添加任何符号，如减号或下划线，你会得到错误消息，如图 4-5 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig5_HTML.jpg](img/192218_2_En_4_Fig5_HTML.jpg)

**图 4-5** 输入符号时显示错误消息



你可以在*允许负值*部分展示的 jQuery 代码中看到，错误信息在开始时被设置为隐藏。附加到“提交”按钮上的点击事件的事件处理函数会从输入文本字段中提取数据，并将其存储在变量 `data` 中。借助 `for` 循环解析存储在 `data` 中的每一个字符。在循环中，你将 `data` 变量中的每个字符转换为其 ASCII 值，并检查第一个字符的 ASCII 值是否为 45（即减号的 ASCII 值）。如果是，则继续检查其余字符，而不显示任何错误信息。`for` 循环中的第二个条件是你之前见过的（即检查 `data` 变量中的字符是否是数值，如果不是则显示错误信息）。

在*允许值范围*部分的 jQuery 代码中，你首先将错误信息设为不可见。然后，你将点击事件附加到“提交”按钮上。点击事件的事件处理函数会执行多项工作，例如提取输入文本字段（被分配了类名 `infobox`）中输入的数值，并将其存储在变量 `data` 中。接着，你获取数据的长度，并执行循环来解析其中的每个字符。如果 `data` 中的任何单个字符的 ASCII 值小于 48（0 的 ASCII 值）或大于 57（9 的 ASCII 值），则意味着 `data` 变量包含非数值的内容，因此你将显示错误信息。同时，你将变量 `flag` 的值设置为 1，以表明只允许数字，并退出 `for` 循环。如果 `flag` 的值被设为 1，这意味着没有检查数值范围的必要，因为数据是无效的。

如果数据是数字，你需要检查数值的范围（即它是否在 5 到 99 之间）。因此，如果 `flag` 变量的值为 0（在 `for` 循环执行完毕之后，检查完 `data` 变量的所有字符之后），则意味着输入的数据有效并且仅由数字组成；然后你应用条件语句：如果它小于 5 或大于 99，则显示错误信息并将错误信息的文本设置为“无效年龄”。事件对象的 `preventDefault()` 方法用于在输入数据无效时阻止数据的提交。如果数值不在 5 到 99 的范围内，你会看到如图 4-6 所示的错误信息。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig6_HTML.jpg](img/192218_2_En_4_Fig6_HTML.jpg)

图 4-6 — 当数值不在 5 到 99 的范围内时显示的错误信息。

## 4.3 验证电话号码

### 问题
你想要使用一个电话号码字段，并且希望用户只能输入数字以及 + 或 –（加号或减号）符号，不能输入其他任何内容。

### 解决方案
创建一个包含标签、输入文本字段、错误信息以及提交按钮的 HTML 文件：

**Validatephone.html**

```html
<form>
  <span class="label">输入电话号码</span>
  <span class="infobox"><input type="text" name="t1" id="text1" /></span>
  <span class="error">电话号码只能包含数字、+ 和 -</span>
  <span class="submit"><input type="submit" name="s1" id="sub1" value="提交" /></span>
</form>
```

这个 HTML 文件中的所有四个项目都分别被分配了类名 `label`、`infobox`、`error` 和 `submit`，以便在外部样式表 `style.css` 中定义的类选择器中指定的样式属性可以自动应用到这些项目上。样式表文件中定义的类选择器如下：

**style.css**

```css
.label {float: left; width: 150px; }
.infobox {width: 200px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 150px; margin-top: 10px;}
```

用于确认输入文本字段只接受数字以及 – 或 + 符号，不接受其他任何内容的 jQuery 代码如下：

**Validatephonejq.js**

```javascript
$(document).ready(function() {
  $('.error').hide();
  $('.submit').click(function(event){
    var data=$('.infobox').val();
    if(validate_phoneno(data))
    {
      $('.error').hide();
    }
    else
    {
      $('.error').show();
      event.preventDefault();
    }
  });
});
function validate_phoneno(ph)
{
  var pattern=new RegExp(/^[0-9-+]+$/);
  return pattern.test(ph);
}
```

### 工作原理
类选择器 `.label` 的 `float` 属性设置为 `left`，以便下一个项目（输入文本字段）可以出现在其右侧，并且其 `width` 属性设置为 `150px`，以便为标签信息“输入电话号码”的显示提供足够的空间。类选择器 `.infobox` 的 `width` 属性设置为 `200px`，这最终会成为输入文本字段的宽度。类选择器 `.error` 的 `color` 属性设置为 `red` 以突出显示，并且左内边距设置为 `10px`，以保持与输入文本字段的距离。类选择器 `.submit` 的 `margin-left` 和 `margin-top` 属性分别设置为 `150px` 和 `10px`，用于设置其与浏览器窗口左边界的距离以及输入文本字段的距离，因为你希望“提交”按钮刚好出现在输入文本字段下方。

你可以在 jQuery 代码中看到，错误信息在开始时被设置为不可见。点击事件被附加到“提交”按钮上。在点击事件的事件处理函数中，会检索用户在文本字段（包含在类名为 `infobox` 的 span 元素中）中输入的电话号码，并将其存储在 `data` 变量中。然后将 `data` 变量传递给 `validate_phoneno()` 方法进行验证。

在这里，`data` 变量的内容被赋值给 `validate_phoneno()` 方法的 `ph` 参数。在 `validate_phoneno()` 中，创建了一个 `RegExp` 类的实例。传递给 `RegExp` 构造函数的正则表达式是 `/^[0-9-+]+$/`，这意味着输入文本字段中的数据可以以 0 到 9 之间的任何数值或 – 或 + 符号开头和结尾（^ 表示开头，$ 表示结束）。右方括号（]）后面的 + 号表示此模式可以重复一次或多次（即，你可以在输入文本字段中输入的数字或 – 或 + 符号数量不限）。

`validate_phoneno()` 使用正则表达式测试 `ph` 参数的内容，如果 `ph` 变量的内容与提供的正则表达式匹配，则返回 `true`；否则返回 `false`。根据 `validate_phoneno()` 返回的布尔值，错误信息会被显示或隐藏。如果在输入电话号码时使用了除 + 或 – 号以外的符号，你将看到错误信息“电话号码只能包含数字、+ 和 -”，如图 4-7 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig7_HTML.jpg](img/192218_2_En_4_Fig7_HTML.jpg)

图 4-7 — 当输入除数字、+ 或 – 以外的数据时显示的错误信息。

如果电话号码由数字以及 + 或 – 符号组成，则它将被视为有效的电话号码并被接受，不会显示任何错误信息，如图 4-8 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig8_HTML.jpg](img/192218_2_En_4_Fig8_HTML.jpg)

图 4-8 — 如果电话号码由数字以及 + 或 – 符号组成，则被视为有效。

## 4.4 验证用户 ID

### 问题
你想要验证用户 ID，该 ID 只能包含字符、数字和下划线，不能包含其他符号。



方案
## 创建一个显示表单的 HTML 文件

该 HTML 文件显示一个表单，其中包含一个标签、一个输入文本框、一条错误消息和一个提交按钮。标签文本设置为**输入用户 ID**，消息设置为**用户 ID 只能包含字母、数字或下划线**。这四个元素还被分别分配了类名 `label`、`infobox`、`error` 和 `submit`。对于这些类名，相应的类选择器被写在外层样式表中。HTML 文件如下所示：

**Validateuser.html**

```
Enter User id  User id can contain only letters, numbers or underscore
```

这些类选择器包含自动应用于 HTML 元素的样式属性，并在样式表 **style.css** 中定义。你使用与方案 4-3 中相同的样式表文件 (`style.css`)。

用于接受仅由数字、字符和下划线组成的用户 ID 的 jQuery 代码如下：

**Validateuserjq.js**

```javascript
$(document).ready(function() {
$('.error').hide();
$('.submit').click(function(event){
var data=$('.infobox').val();
if(validate_userid(data))
{
$('.error').hide();
}
else
{
$('.error').show();
event.preventDefault();
}
});
});
function validate_userid(uid)
{
var pattern= new RegExp(/^[a-zA-Z0-9_]+$/);
return pattern.test(uid);
}
```

### 工作原理

你可以在这段 jQuery 代码中看到，错误消息在一开始是不可见的。点击事件被绑定到提交按钮上。在点击事件的处理函数中，获取用户在文本字段（该字段包含在类名为 `infobox` 的 span 元素中）中输入的用户 ID，并将其存储在 `data` 变量中。`data` 变量被传递给 `validate_userid()` 函数进行验证。`data` 变量的内容被赋值给 `validate_userid()` 方法的 `uid` 参数。

在 `validate_userid()` 中，创建了一个 `RegExp` 类的实例。传递给 `RegExp` 构造函数的正则表达式是 `/^[a-zA-Z0-9_]+$/`，这意味着在输入文本字段中输入的用户 ID 可以以 a 到 z（大写或小写）中的任意字符、0 到 9 之间的数字或 `_` 符号开头或结尾（`^` 表示开头，`$` 表示结尾）。右中括号（`]`）后的 `+` 号表示此模式可以重复一次或多次（即，你可以在输入文本字段中输入任意次数的字符、数字或 `_` 符号）。

`validate_userid()` 使用正则表达式测试 `uid` 参数的内容，如果 `uid` 变量的内容与提供的正则表达式匹配，则返回 `true`，否则返回 `false`。根据 `validate_userid()` 函数返回的布尔值，错误消息将变为可见或不可见。如果在输入用户 ID 时使用了除 `_` 符号以外的其他符号，你将看到错误消息**用户 ID 只能包含字母、数字或下划线**，如图 4-9 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig9_HTML.jpg](img/192218_2_En_4_Fig9_HTML.jpg)

**图 4-9** 如果在用户 ID 字段中使用了除 _ 以外的任何符号，则会显示错误消息

如果用户 ID 由字符、数字或 `_` 组成，则被视为有效的用户 ID 并被接受，不会显示任何错误消息，如图 4-10 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig10_HTML.jpg](img/192218_2_En_4_Fig10_HTML.jpg)

**图 4-10** 如果用户 ID 由字符、数字和 _ 符号组成，则被视为有效

## 4.5 验证日期

### 问题

你想要验证格式为 mm/dd/yyyy 或 mm-dd-yyyy 的日期。如果输入的日期与这两种格式都不匹配，你需要显示一条错误消息。

## 方案

创建一个显示表单的 HTML 文件，该表单包含一个标签、一个输入文本框、一条错误消息和一个提交按钮。标签文本设置为**输入出生日期**，错误消息设置为**无效日期**。这四个元素被分别分配了类名 `label`、`infobox`、`error` 和 `submit`。对于这些类名，相应的类选择器被写在外层样式表中。HTML 文件如下所示：

**Validatedate.html**

```
Enter Date of Birth  Invalid Date. Correct format is mm/dd/yyyy or mm-dd -yyyy
```

这些类选择器包含自动应用于 HTML 元素的样式属性，并在样式表 **style.css** 中定义。使用与方案 4-3 中相同的样式表文件 (`style.css`)。

用于接受格式为 mm/dd/yyyy 或 mm-dd-yyyy 日期的 jQuery 代码如下：

**Validatedatejq.js**

```javascript
$(document).ready(function() {
$('.error').hide();
$('.submit').click(function(event){
var data=$('.infobox').val();
if(validate_date(data))
{
$('.error').hide();
}
else
{
$('.error').show();
event.preventDefault();
}
});
});
function validate_date(date)
{
var pattern= new RegExp(/\b\d{1,2}[\/-]\d{1,2}[\/-]\d{4}\b/);
return pattern.test(date);
}
```

### 工作原理

在 jQuery 代码中，错误消息在一开始被隐藏。然后，将点击事件绑定到提交按钮上。在点击事件的处理函数中，获取用户在输入文本字段（该字段包含在类名为 `infobox` 的 span 元素中）输入的日期，并将其存储在 `data` 变量中。`data` 变量被传递给 `validate_date()` 函数进行验证。`data` 变量的内容被赋值给 `validate_date()` 函数的 `date` 参数。在 `validate_date()` 函数中，创建了一个 `RegExp` 类的实例。传递给 `RegExp` 构造函数的正则表达式是 `/\b\d{1,2}[\/-]\d{1,2}[\/-]\d{4}\b/`。

该正则表达式的解释如下：

-   正则表达式开头和结尾的 `\b` 表示单词边界（即，模式必须完全匹配该模式）。
-   `\d{1,2}` 表示可以有 1 到 2 位数字。
-   `[\/-]` 表示可以有 `/` 或 `–` 符号。
-   `\d{1,2}` 表示可以有 1 到 2 位数字。
-   `[\/-]` 表示可以有 `/` 或 `–` 符号。
-   `\d{4}` 表示必须有恰好 4 位数字。

因此，在输入文本字段中输入的日期必须以 1 或 2 位数字（月份）开头，后跟 `/` 或 `–` 符号。然后可以有 1 或 2 位数字（日），后跟 `/` 或 `–` 符号，最后必须有恰好 4 位数字（年份）。`validate_date()` 函数使用正则表达式测试 `date` 参数的内容，如果日期变量的内容与提供的正则表达式匹配，则返回 `true`，否则返回 `false`。根据 `validate_date()` 函数返回的布尔值，错误消息将变为可见或不可见。

假设你输入的日期不正确。例如，年份输入了 2 位而不是 4 位。你将看到一条错误消息**无效日期**，如图 4-11 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig11_HTML.jpg](img/192218_2_En_4_Fig11_HTML.jpg)

**图 4-11** 如果输入的日期格式不正确，则会显示错误消息“无效日期”

如果日期输入正确，并且在日、月、年之间使用了 `/` 或 `–` 分隔符，那么它将被接受，不会显示任何错误消息，如图 4-12 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig12_HTML.jpg](img/192218_2_En_4_Fig12_HTML.jpg)

**图 4-12** 如果日期遵循指定的模式，则会被接受且不显示任何错误消息

## 4.6 验证电子邮件地址



### 问题

你想要验证一个电子邮件地址（即确认电子邮件地址由字符和数字以及`@`和`.`符号组成）。

### 解决方案

创建一个 HTML 文件，该文件显示一个包含标签、输入文本字段、错误消息和提交按钮的表单。标签的文本设置为`Enter Email Id`，错误消息设置为`Invalid Email Address`。这四个项目分别分配了类名`label`、`infobox`、`error`和`submit`。对于这些类名，对应的类选择器在外部样式表中编写。HTML 文件如下：

**Validateemail.html**

```html
Enter Email Id
Invalid Email Address. Correct email address is the one that essentially has @ sign and a . (period) after @ sign. It should not have any other special symbol except hyphen or underscore and must be terminated by any letter only
```

类选择器由样式属性组成，自动应用于 HTML 元素，并在样式表`style.css`中定义，与食谱 4-3 中使用的样式表文件相同。用于接受电子邮件地址并验证的 jQuery 代码如下：

**Validateemailjq.js**

```javascript
$(document).ready(function() {
  $('.error').hide();
  $('.submit').click(function(event) {
    var data = $('.infobox').val();
    if (valid_email(data)) {
      $('.error').hide();
    } else {
      $('.error').show();
      event.preventDefault();
    }
  });
});

function valid_email(email) {
  var pattern = new RegExp(/^[\w-]+(\.[\w-]+)*@([\w-]+\.)+[a-zA-Z]+$/);
  return pattern.test(email);
}
```

### 工作原理

错误消息在 jQuery 代码开始时被设置为不可见。然后，为提交按钮附加一个点击事件。在点击事件的事件处理函数中，检索用户在输入文本字段（位于类名为`infobox`的`span`元素内）中输入的电子邮件地址，并存储在`data`变量中。`data`变量被传递给`validate_email()`函数进行验证。`data`变量的内容被分配给`validate_email()`函数的`email`参数。在`validate_email()`函数中，创建了一个`RegExp`类的实例。传递给`RegExp`构造函数的正则表达式是`/^[\w-]+(\.[\w-]+)*@([\w-]+\.)+[a-zA-Z]+$/`。

该正则表达式解释如下：

- `^[\w-]+` 意味着电子邮件地址的开头可以是一个字母、数字、下划线或连字符。`^`表示开头。`\w`指字母、数字和下划线。右括号（`]`）后的`+`表示一次或多次。
- `(\.[\w-]+)*` 意味着由一个`.`（句点）后跟一个字母、数字、下划线或连字符（出现 1 次或多次）组成的模式可以出现零次或多次。该模式末尾的`*`表示零次或多次。
- `@` 意味着上述模式之后必须出现`@`符号。
- `([\w-]+\.)+` 意味着字母、数字、下划线或连字符可以出现一次或多次，后跟一个`.`（句点）。这个组合（字符、数字、下划线、连字符和`.`）可以出现一次或多次。
- `[a-zA-Z]+$/` 意味着在电子邮件地址的末尾，换句话说，电子邮件地址必须以一个或多个大写或小写字母结尾。`$`表示结尾。

因此，在输入文本字段中输入的电子邮件地址必须以字母、数字、下划线或连字符开头，后跟一个`.`（句点），然后再次跟一个或多个字母、数字、下划线或连字符。之后，必须存在`@`符号，其后跟字母、数字、下划线或连字符，再后跟一个`.`（句点）。电子邮件地址必须以任何大写或小写字母结尾。

`validate_email()`函数使用正则表达式测试`email`参数的内容，如果`email`参数的内容与提供的正则表达式匹配，则返回`true`，否则返回`false`。根据`validate_email()`函数返回的布尔值，错误消息变为可见或不可见。

假设在电子邮件地址中你没有输入`.`（句点），你将得到错误消息`Invalid Email Address`，如图 4-13 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig13_HTML.jpg](img/192218_2_En_4_Fig13_HTML.jpg)

**图 4-13** 无效电子邮件地址时显示的错误消息

如果电子邮件地址正确输入，因为它包含`@`和`.`（句点），它将被接受而不显示任何错误消息，如图 4-14 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig14_HTML.jpg](img/192218_2_En_4_Fig14_HTML.jpg)

**图 4-14** 如果电子邮件地址包含`.`和`@`符号，则被接受

## 4.7 检查复选框是否被选中

### 问题

你有几个复选框，每个复选框指定了快餐柜台出售的商品。你想确认在选择提交按钮时至少选中了一个复选框。如果没有选中任何复选框，你希望显示一条错误消息。

### 解决方案

创建一个 HTML 文件，显示四个复选框、一条错误消息和一个用于显示结果（所选食品的总账单）的空段落元素。HTML 文件如下：

**Checkcheckbox.html**

```html
Pizza $5
HotDog $2
Coke $1
French Fries $3
Select at least one checkbox
```

用于自动将样式属性应用于 HTML 元素的类选择器在外部样式表`style1.css`中定义，如下所示：

**Style1.css**

```css
.infobox { margin-top: 15px; }
.error { color: red; }
```

用于检查复选框是否选中的 jQuery 代码如下：

**Checkcheckboxjq.js**

```javascript
$(document).ready(function() {
  $('.error').hide();
  $('.submit').click(function(event) {
    var count = 0;
    var amt = 0;
    $('form').find(':checkbox').each(function() {
      if ($(this).is(':checked')) {
        count++;
        amt = amt + parseInt($(this).val());
      }
    });
    if (count == 0) {
      $('p.result').hide();
      $('.error').show();
    } else {
      $('.error').hide();
      $('p.result').show();
      $('p.result').text('Your bill is $ ' + amt);
    }
    event.preventDefault();
  });
});
```

## 使用`length`方法检查

在以下 jQuery 代码中，你在使用循环单独检查每个复选框之前，确认是否有任何复选框被选中：

**Checkinglengthjq.js**

```javascript
$(document).ready(function() {
  $('.error').hide();
  $('.submit').click(function(event) {
    var amt = 0;
    var count = $('input:checked').length;
    if (count == 0) {
      $('p.result').hide();
      $('.error').show();
    } else {
      $('form').find(':checkbox').each(function() {
        if ($(this).is(':checked')) {
          amt = amt + parseInt($(this).val());
        }
      });
      $('.error').hide();
      $('p.result').show();
      $('p.result').text('Your bill is $ ' + amt);
    }
    event.preventDefault();
  });
});
```



### 工作原理

在 HTML 文件中，你可以看到四个复选框被赋予了类名 `infobox`，它们代表快餐柜台出售的四种商品：披萨、热狗、可乐和薯条，以及它们的价格。用于显示错误消息的段落元素被赋予了类名 `error`，其文本显示错误消息**请至少选择一个复选框**。还有一个段落元素用于显示通过复选框所选食品的账单，它被赋予了类名 `result`，当前处于空状态。它将通过 jQuery 代码被赋予用于显示账单的文本。

样式表定义了两个类别选择器：应用于复选框的 `.infobox` 和应用于用于显示错误消息的段落元素的 `.error`。`.infobox` 类别选择器包含一个名为 `margin-top` 的属性，设置为 `15px`，以在显示的复选框之间创建足够的垂直间距。类别选择器 `.error` 包含样式属性 `color` 设置为 `red`，以便错误消息以红色显示（使其看起来突出）。

在第一个 jQuery 代码中，错误消息被设置为不可见。然后，你将一个点击事件附加到“提交”按钮上。选择“提交”按钮后，其事件处理函数被执行并执行多项任务。在事件处理函数中，你首先初始化一个计数器 `count` 设置为 0（它将用于计算被选中的复选框数量），以及另一个名为 `amt` 的变量，设置为 0，该变量将用于汇总所选食品的账单总额。使用 `.each()` 函数，你逐一检查表单中的所有复选框，如果发现任何复选框被选中，则将计数器变量 `count` 的值增加 1，同时将该食品的金额添加到 `amt` 变量中。也就是说，你将已选中复选框的数量存储在 `count` 变量中，并将所选复选框的总金额存储在 `amt` 变量中。检查完所有复选框后，如果你发现 `count` 变量的值为 0，意味着没有选中任何复选框，你便将用于显示错误消息的段落元素设置为可见，以在屏幕上显示错误消息**请至少选择一个复选框**。如果 `count` 变量的值不为 0（意味着至少选中了一个复选框），你便将类 `result` 的段落元素设置为可见（并隐藏类为 `error` 的段落元素），并将其文本设置为**您的账单为 $+amt**，其中 `amt` 是用于存储所选食品总金额的变量。

如果你没有选中任何复选框并按下“提交”按钮，屏幕上将出现一条错误消息**请至少选择一个复选框**，如图 4-15 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig15_HTML.jpg](img/192218_2_En_4_Fig15_HTML.jpg)

**图 4-15** – 如果没有选中任何复选框，则会显示错误消息

如果你选中一个复选框，错误消息将变为不可见，并且所选食品的账单将显示出来，如图 4-16 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig16_HTML.jpg](img/192218_2_En_4_Fig16_HTML.jpg)

**图 4-16** – 显示所选一种食品的账单

如果你选中多个复选框，所选食品的总金额将以账单形式显示，如图 4-17 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig17_HTML.jpg](img/192218_2_En_4_Fig17_HTML.jpg)

**图 4-17** – 显示三种食品的总账单金额

在来自 *Checking with the Length Method* 部分的 jQuery 代码中，你使用了如下语句：

```
var count=$('input:checked').length;
```

来找出被选中的复选框总数。如果计数为零，则没有必要逐个检查所有复选框来计算所选项目的总额。当 `count` 变量的值不为零时，你使用 `.each()` 函数逐一检查每个复选框，以计算所选食品的总金额。此 jQuery 代码的输出将与图 4-15 至 4-17 所示完全相同。

## 4.8 检查是否选中了单选按钮

**问题**  
你有几个单选按钮，每个按钮指定访问者可能用于付款的信用卡。你希望在用户选择“提交”按钮时确认其中一个单选按钮已被选中。如果没有选中任何单选按钮，你希望显示一条错误消息。

**解决方案**  
以下 HTML 文件显示了三个单选按钮。每个单选按钮被赋予了用于验证检查和应用样式的类名 `infobox`。错误消息通过一个类名为 `error` 的段落元素显示，而“提交”按钮的类名为 `submit`。

**Checkradio.html**

```
Master Card 
ANZ Grindlay Card
Visa Card
Select at least one Option
```

外部样式表包含以下类别选择器：

**Style1.css**

```
.infobox { margin-top: 15px; }
.error { color: red; }
```

用于确认至少选中一个单选按钮的 jQuery 代码如下：

**Checkradiojq.js**

```
1\.     $(document).ready(function() {
2\.           $('.error').hide();
3\.           $('.submit').click(function(event){
4\.                var amt=0;
5\.                var count=$('input:checked').length;
6\.                if(count==0)
7\.                {
8\.                     $('p.result').hide();
9\.                     $('.error').show();
10\.           }
11\.           else
12\.           {
13\.                $('.error').hide();
14\.                $('p.result').show();
15\.                $('p.result').text('You have selected '+$('input:checked').attr("value"));
16\.           }
17\.           event.preventDefault();
18\.      });
19\. });
```

**工作原理**  
在样式表文件中，类别选择器 `.infobox` 包含 `margin-top` 属性，设置为 `15px`，以保持单选按钮之间的间距，类别选择器 `.error` 为错误消息指定了红色。  
jQuery 代码语句的解释如下：

1. 类为 `error` 的段落元素中的错误消息被隐藏。
2. 将点击事件附加到“提交”按钮上。
3. 找出被选中的单选按钮的数量（如果有的话），并将其存储在 `count` 变量中。
4. 如果没有选中任何单选按钮，则隐藏类为 `result` 的段落元素（用于显示所选信用卡的名称）。
5. 如果没有选中任何单选按钮，则显示类为 `error` 的段落元素中的错误消息。
6. 将文本设置为**您已选择 n**，其中 n 是所选单选按钮的值。

执行时，如果你未选中任何单选按钮就直接点击“提交”按钮，你将得到错误消息**请至少选择一个选项**，如图 4-18 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig18_HTML.jpg](img/192218_2_En_4_Fig18_HTML.jpg)

**图 4-18** – 如果没有选中任何单选按钮，则会显示错误消息

如果你选中一个单选按钮并点击“提交”按钮，如图 4-19 所示，则会显示一条消息，确认所选信用卡的名称。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig19_HTML.jpg](img/192218_2_En_4_Fig19_HTML.jpg)

**图 4-19** – 显示所选单选按钮的文本

## 4.9 检查是否选中了 Select 元素中的一个选项


好的，作为一名高级文档工程师和翻译员，我将严格遵循您的注意事项和示例格式，将给定的英文文本翻译成中文。


### 问题

你有一个显示食物项目的下拉列表（`select` 元素）。你想要在用户按下提交按钮之前，确认用户已从下拉列表中选择了某个选项，否则将显示一条错误信息。

### 解决方案

以下 HTML 文件显示了一个包含几个食物项目的下拉列表框。用于显示下拉列表的 `select` 元素被赋予了类名 `infobox`，以便将类选择器 `.infobox`（在样式表文件 `style.css` 中定义）中定义的样式属性直接应用于它。标签消息**选择食物项目**通过一个带有类名 `label` 的 `span` 元素显示。错误消息通过一个带有类名 `error` 的段落元素显示，而提交按钮则被赋予了类名 `submit`。

**Checkselect.html**

```html
<html>
<body>
<form>
<label>Select the Food Item</label>
<select class="infobox">
<option value="0">Select a Food</option>
<option value="1">Pizza $5</option>
<option value="2">HotDog $2</option>
<option value="3">Coke $1</option>
<option value="4">French Fries $3</option>
</select>
<p class="error">You have not selected any Option</p>
<input type="submit" class="submit" value="Submit">
</form>
</body>
</html>
```

外部样式表包含以下类选择器，它们将自动应用于指定类的相应 HTML 元素：

**style.css**

```css
.label { float: left; width: 150px; }
.infobox { width: 150px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 150px; margin-top: 10px;}
```

用于确认已从下拉列表中选择选项的 jQuery 代码如下所示：

**Checkselectjq.js**

```javascript
$(document).ready(function() {
  $('.error').hide();
  $('.submit').click(function(event){
    var count = $('select option:selected').val();
    if (count == 0) {
      $('p.result').hide();
      $('.error').show();
    } else {
      $('.error').hide();
      $('p.result').show();
      $('p.result').text('You have selected ' + $('select option:selected').text());
    }
    event.preventDefault();
  });
});
```

### 工作原理

在样式表文件中，类选择器 `.label` 包含 `float` 属性，其值设置为 `left`，以使标签显示在其左侧（为下拉列表在其右侧显示创造空间），并且 `width` 属性设置为 `150px` 以定义标签可以占用的宽度。类选择器 `.infobox` 包含 `width` 属性，其值设置为 `150px`，用于指定下拉列表的宽度。类选择器 `.error` 将错误消息设置为红色，并使其显示在距离浏览器窗口左侧 10px 的位置。类选择器 `.submit` 包含 `margin-left` 属性，其值设置为 `150px`，以使提交按钮显示在距离浏览器窗口左侧 150px 的位置（使其显示在下拉列表下方），并且 `margin-top` 属性设置为 `10px`，以与可能出现的上方元素（错误或结果消息）保持一些间距。

在 jQuery 代码中，你首先隐藏了用于显示错误消息的类为 `error` 的段落元素。然后，你为提交按钮附加了一个点击事件。语句

```javascript
var count = $('select option:selected').val();
```

检索从 `select` 元素中选中的选项的值，并将其存储在变量 `count` 中。如果 `count` 的值为 0，意味着用户没有选择任何选项，你通过使类为 `.error` 的段落元素可见来在屏幕上显示错误消息。如果 `count` 变量的值非零，你使用以下语句使类为 `result` 的段落元素显示结果：

```javascript
$('p.result').text('You have selected ' + $('select option:selected').text());
```

这会显示从 `select` 元素中选中的选项的文本。

执行时，如果你在没有从 `select` 元素中选择任何选项的情况下按下提交按钮，你将得到错误消息**尚未选择任何选项**，如图 4-20 所示。

![图 4-20](img/192218_2_En_4_Fig20_HTML.jpg)

**图 4-20** 如果没有从 `select` 元素中选择任何选项，则会显示错误消息。

如果你从列表中选择一个选项并按下提交按钮，你将得到一条显示所选选项的消息，如图 4-21 所示。

![图 4-21](img/192218_2_En_4_Fig21_HTML.jpg)

**图 4-21** 显示 `select` 元素所选选项的文本。

### 多选

让我们修改上述解决方案，以允许访客从 `select` 元素中选择多个选项。要从 `select` 元素中选择多个选项，请将 `MULTIPLE` 属性与 `select` 元素一起使用，如下所示：

**Multiselect.html**

```html
<html>
<body>
<form>
<label>Select the Food Item</label>
<select class="infobox" MULTIPLE>
<option value="0">Select a Food</option>
<option value="1">Pizza $5</option>
<option value="2">HotDog $2</option>
<option value="3">Coke $1</option>
<option value="4">French Fries $3</option>
</select>
<p class="error">You have not selected any Option</p>
<input type="submit" class="submit" value="Submit">
</form>
</body>
</html>
```

当 `MULTIPLE` 属性附加到 `select` 元素时，它将允许你选择多个选项（使用 Ctrl 或 Shift 键）。使用相同的 jQuery 代码和样式表（`style.css`），你将得到显示用户从 `select` 元素中选择的所有选项的消息，如图 4-22 所示。

![图 4-22](img/192218_2_En_4_Fig22_HTML.jpg)

**图 4-22** 显示 `select` 元素的所有选定选项，它们之间没有空格。

你可以看到，所选选项的显示之间没有任何空格。要使用逗号（`,`）分隔选项，请按如下方式修改 jQuery 代码：

**Multiselectjq.js**

```javascript
$(document).ready(function() {
  $('.error').hide();
  $('.submit').click(function(event){
    var selectedopts = "";
    var count = $('select option:selected').val();
    if (count == 0) {
      $('p.result').hide();
      $('.error').show();
    } else {
      $('select option:selected').each(function(){
        selectedopts += $(this).text() + ",";
      });
      $('.error').hide();
      $('p.result').show();
      $('p.result').text('You have selected ' + selectedopts);
    }
    event.preventDefault();
  });
});
```

你在上面的 jQuery 代码中定义了一个名为 `selectedopts` 的字符串变量，所有从 `select` 元素中选中的选项都通过使用 `.each()` 方法获取，然后将它们与逗号（`,`）一起拼接到 `selectedopts` 变量中。当所有选定选项的文本都添加到 `selectedopts` 变量后，你通过类为 `result` 的段落元素显示其内容。请参见图 4-23。

![图 4-23](img/192218_2_En_4_Fig23_HTML.jpg)

**图 4-23** 显示 `select` 元素的所有选定选项，它们之间用逗号分隔。

如果你没有从 `select` 元素中选择任何选项就按下了提交按钮，你将得到如图 4-24 所示的错误消息。

![图 4-24](img/192218_2_En_4_Fig24_HTML.jpg)

**图 4-24** 如果没有选择任何选项，则会显示错误消息。

## 4.10 将样式应用于选项和表单按钮

### 问题

你有一个显示食物项目的下拉列表（`select` 元素），并且希望将样式应用于 `select` 元素的选项。

### 解决方案

对于这个方案，请使用配方 4-9 中的同一个 HTML 文件。将该 HTML 文件重命名为 `multiselectstyle.html`。你还需要添加样式表的引用。在样式表中，你需要添加一个名为 `option` 的类型选择器，以自动将其样式属性应用于 `select` 元素的所有选项，还需要添加一个名为 `.meal` 的 CSS 类，以将样式应用于 `select` 元素的奇数编号选项。样式表如下：

**styleoption.css**

```css
.label { float: left; width: 150px; }
.infobox { width: 150px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 150px; margin-top: 10px;}
option {
  background-color: red;
  color: white;
}
.meal {
  background-color: cyan;
  color: blue;
}
```



为了让选项看起来色彩丰富，你将分别对`<select>`元素的偶数编号选项和奇数编号选项应用不同的样式。类型选择器`option`会将样式属性应用于`<select>`元素的所有偶数选项，设置其背景色为红色、前景色为白色；而样式规则`.meal`则会通过 jQuery 代码仅应用于`<select>`元素的奇数编号选项，设置其背景色为青色、前景色为蓝色。

要将样式规则`meal`应用于`<select>`元素的奇数编号选项，请在 jQuery 代码中添加以下语句：

```js
$('option:odd').addClass('meal');
```

完整的 jQuery 代码如下（关于验证逻辑的详细信息，请参阅配方 4-9）。在 HTML 文件中，需要修改对 jQuery 文件的引用。

**Optionsjq.js**

```js
$(document).ready(function() {
$('.error').hide();
$('option:odd').addClass('meal');
$('.submit').click(function(event){
var selectedopts="";
var count=$('select option:selected').val();
if(count==0)
{
$('p.result').hide();
$('.error').show();
}
else
{
$('select option:selected').each(function(){
selectedopts+=$(this).text()+",";
});
$('.error').hide();
$('p.result').show();
$('p.result').text('You have selected '+ selectedopts);
}
event.preventDefault();
});
});
```

### 工作原理

执行上述 jQuery 代码后，你会发现`<select>`元素的偶数编号和奇数编号选项会以不同的前景色和背景色显示，如图 4-25 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig25_HTML.jpg](img/192218_2_En_4_Fig25_HTML.jpg)

**图 4-25** 应用于`<select>`元素选项的样式

### 设计表单按钮样式

现在我们来为图 4-24 中显示的“提交”按钮应用样式，使其更具吸引力。为此，你需要按如下方式修改样式表`style.css`中定义的类选择器`.submit`的样式属性：

**Styleoption2.css**

```css
.label {float: left; width: 150px; }
.infobox {width: 150px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 150px; margin-top: 10px;font-size:1.5em;background-color:green;color:blue;}
option{
background-color:red;
color:white;
}
.meal{
background-color:cyan;
color:blue;
}
```

可以看到，类选择器`.submit`包含了几个属性：

*   `margin-left`属性设置为`150px`，使其出现在浏览器窗口左边界 150 像素的位置（以便显示在`<select>`元素下方）。
*   `margin-top`属性设置为`10px`，以在其顶部与`<select>`元素之间创建一些间距。
*   `font-size`属性设置为`1.5em`，将字体大小增加到默认字体大小的 150%。
*   `background-color`和`color`属性分别设置为`green`和`blue`，以便在绿色背景上显示蓝色文字。

提交按钮的显示效果如图 4-26 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig26_HTML.jpg](img/192218_2_En_4_Fig26_HTML.jpg)

**图 4-26** 应用于“提交”按钮的样式

### 创建图片提交按钮

现在，让我们用一个图片替换提交按钮，使其充当提交按钮。首先，你需要一个图片文件：`submit.jpg`，如图 4-27 所示。你还需要在样式表文件中按如下方式修改类选择器`.submit`：

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig27_HTML.jpg](img/192218_2_En_4_Fig27_HTML.jpg)

**图 4-27** 应用于“提交”按钮的图片

**Styleoption3.css**

```css
.label {float: left; width: 150px; }
.infobox {width: 150px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 150px; margin-top: 10px;width:150px;height:40px;}
option{
background-color:red;
color:white;
}
.meal{
background-color:cyan;
color:blue;
}
```

类选择器`.submit`定义了图片（提交按钮）距离浏览器窗口左边界的距离为`150px`，距离顶部元素的间距为`10px`，以及图片本身的宽度和高度分别为`150px`和`40px`。
要使用`submit.jpg`中的图片替换提交按钮，请按如下方式修改 HTML 代码：

**Multiselectstyle2.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>多选样式 2</title>
    <style>
        .label {float: left; width: 150px; }
        .infobox {width: 150px; }
        .error { color: red; padding-left: 10px; }
        .submit { margin-left: 150px; margin-top: 10px; font-size: 1.5em; background-color: green; color: blue; }
        option { background-color: red; color: white; }
        .meal { background-color: cyan; color: blue; }
    </style>
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
</head>
<body>
    <h3>选择菜品</h3>
    <form>
        <p class="label">选择一种食物</p>
        <select class="infobox">
            <option value="0">请选择</option>
            <option value="5">披萨 $5</option>
            <option value="2">热狗 $2</option>
            <option value="1">可乐 $1</option>
            <option value="3">薯条 $3</option>
        </select>
        <p class="error">您尚未选择任何选项</p>
        <div>
            <input type="submit" class="submit" value="提交">
        </div>
    </form>
</body>
</html>
```

在上述代码中可以看到（用粗体标记），通过将`type`属性指定为`image`并在`src`属性中指定图片文件名，即可使提交按钮以图片形式显示，如图 4-27 所示。

## 4.11 同时选中和取消选中所有复选框

### 问题
你有几个复选框，每个复选框对应快餐柜台出售的一个商品。你希望有一个“全选”复选框，当其被选中时，应同时选中所有其他复选框；当该复选框被取消选中时，应取消选中所有其他复选框。

### 解决方案
创建一个显示五个复选框的 HTML 文件（四个用于食品项目，一个用于集体选中/取消选中它们）。HTML 文件如下：

**Allcheckbox.html**

```html
<!DOCTYPE html>
<html lang="en">
<head>
    <meta charset="UTF-8">
    <title>全选/取消所有复选框</title>
    <style>
        .infobox { padding: 5px; }
    </style>
    <script src="https://code.jquery.com/jquery-3.6.0.min.js"></script>
</head>
<body>
    <form>
        <div class="infobox">
            <input type="checkbox" id="checkall"> 全选
        </div>
        <div class="infobox">
            <input type="checkbox" value="5"> 披萨 $5
        </div>
        <div class="infobox">
            <input type="checkbox" value="2"> 热狗 $2
        </div>
        <div class="infobox">
            <input type="checkbox" value="1"> 可乐 $1
        </div>
        <div class="infobox">
            <input type="checkbox" value="3"> 薯条 $3
        </div>
        <p></p>
    </form>
</body>
</html>
```

在样式表中，按如下方式定义类选择器`.infobox`：

**Style2.css**

```css
.infobox{ padding: 5px; }
```

`padding`属性设置为`5px`，用于在复选框之间创建间距。
用于在选中“全选”复选框时同时选中/取消选中所有复选框，并显示所选食品总价的 jQuery 代码如下：

**Allcheckboxjq.js**

```js
$(document).ready(function() {
$('#checkall').click(function(){
$("input[type='checkbox']").attr('checked', $('#checkall').is(':checked'));
});
$('form').find(':checkbox').click(function(){
var amt=0;
$('div').filter(':gt(0)').find(':checkbox').each(function(){
if($('div:gt(0)'))
{
if($(this).is(':checked'))
{
amt=amt+parseInt($(this).val());
}
}
});
$('p').remove();
$('<p></p>').insertAfter('div:eq(4)');
$('p').text('Your bill is $ '+amt);
});
});
```

### 工作原理
在 HTML 文件中，可以看到五个复选框都被分配了类名`infobox`，其中四个复选框代表快餐柜台出售的四种商品：披萨、热狗、可乐和薯条，以及它们的价格。

在 jQuery 代码中，你将一个点击事件附加到“全选”复选框（`id`为`checkall`的元素）。语句为：

```js
$("input[type='checkbox']").attr('checked', $('#checkall').is(':checked'));
```

为了理解这条语句，我们简要介绍一下该语句中使用的`.attr()`和`.is()`方法。

### `.attr()`
`.attr()`方法用于设置所选元素的属性。

**语法：**

```js
.attr(attribute, value)
```

### `.is()`
`.is()`方法使用选择器检查所选元素，如果任一选中的元素与选择器匹配则返回`true`，否则返回`false`。

**语法：**

```js
.is(selector)
```



`$('#checkall').is(':checked')` 检查 `checkall` 复选框是否被选中。如果 `checkall` 复选框被选中，`.is()` 方法将返回 `true`。如果 `.is()` 方法返回 `true`，所有 `checkbox` 类型的 `input` 元素（即所有复选框）将被设置为选中状态；显然，如果 `.is()` 方法返回 `false`，它们都将被设置为未选中状态。

由于用户也可以单独选中任何复选框，你需要检查索引值大于 0 的每个复选框的状态（因为索引值为 0 的复选框是“全选”复选框）。所有复选框的 `value` 值将被累加到 `amt` 变量中。

为了显示账单，你需要创建一个段落元素，添加文本“Your bill is amt”（其中 `amt` 是 `amt` 变量中包含的数字值），并将此段落元素插入到索引值为 4 的 `div` 元素之后（即最后一个复选框之后）。

如果选中“全选”复选框，所有复选框都将被选中，它们的 `value` 值之和将以账单形式显示，如图 4-28 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig28_HTML.jpg](img/192218_2_En_4_Fig28_HTML.jpg)

**Figure 4-28** 通过选中“全选”复选框，所有复选框均被选中

如果“全选”复选框未选中，所有复选框都将被取消选中，因此将显示 0 美元的账单，如图 4-29 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig29_HTML.jpg](img/192218_2_En_4_Fig29_HTML.jpg)

**Figure 4-29** 通过取消选中“全选”复选框，所有复选框均被取消选中

用户也可以单独选中任意复选框。所选复选框的总金额将显示出来，如图 4-30 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig30_HTML.jpg](img/192218_2_En_4_Fig30_HTML.jpg)

**Figure 4-30** 显示单独选中的食物项的账单

## 4.12 验证两个字段

### 问题

你有两个字段：`User Id` 和 `Password`，并且希望确认没有字段留空。如果任意字段留空，希望相应的错误信息显示在屏幕上。

### 解决方案

创建一个包含两个标签和两个文本字段的 HTML 文件：

**Validatetwo.html**

```
User Id * This field cannot be blank
Password * This field cannot be blank
```

包含相应类选择器的样式表如下：

**stylevalidate.css**

```
.label {float: left; width: 120px; }
.infobox {width: 200px; }
.error { color: red; padding-left: 10px; }
div{padding: 5px; }
```

用于测试没有字段留空的 jQuery 代码如下：

**Validatetwojq.js**

```
$(document).ready(function() {
$('.error').hide();
$('.infobox').each(function(){
$(this).blur(function(){
var data=$(this).val();
var len=data.length;
if(len<1)
{
$(this).parent().find('.error').show();
}
else
{
$(this).parent().find('.error').hide();
}
});
});
});
```

### 工作原理

在 HTML 文件中，标签信息 `User Id *` 和 `Password *` 被包含在分配了类名 `label` 的 `span` 元素中。输入文本字段分配了类名 `infobox`，错误信息（`This field cannot be blank`）则作为类名为 `error` 的 `span` 元素存储。对所有三个项目（标签、输入文本字段和错误信息）分配类的原因，是为了自动应用在类选择器 `.label`、`.infobox` 和 `.error` 中定义的属性（这些选择器定义在样式表 `style.css` 中）。

在样式表文件中，类选择器 `.label` 包含设置为 `left` 的 `float` 属性，以使标签显示在其左侧（为输入文本字段在其右侧显示腾出空间），以及设置为值 `120px` 的 `width` 属性，以定义标签可以占用的宽度。类选择器 `.infobox` 包含设置为值 `200px` 的 `width` 属性，以指定下拉列表的宽度。类选择器 `.error` 用于为错误信息分配红色，并使错误信息出现在其左侧元素 10px 的距离处。类型选择器 `div` 的 `padding` 属性设置为 `5px`，以在两个 `div` 元素之间创建一些空间，每个 `div` 元素包含一个标签、输入文本字段和错误信息的组合。

在 jQuery 代码中，首先隐藏所有错误信息（类名为 `error` 的 `span` 元素），然后使用 `.each()` 方法测试：如果任何文本字段上发生 `blur` 事件（即用户失去对该字段的焦点），则检索该输入文本字段中的值并将其存储到变量 `data` 中。如果 `data` 变量为空（即其长度小于 1），则显示与该字段相关的错误信息。

如果你从第一个文本字段（`User Id`）移开焦点并移动到下一个字段，第一个字段上会显示错误信息，如图 4-31 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig31_HTML.jpg](img/192218_2_En_4_Fig31_HTML.jpg)

**Figure 4-31** 如果第一个字段留空，则显示错误信息

如果第二个文本字段留空并且焦点在其上丢失，其错误信息如图 4-32 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig32_HTML.png](img/192218_2_En_4_Fig32_HTML.png)

**Figure 4-32** 如果第二个字段留空，则显示错误信息

如果两个输入文本字段都提供了数据，则不会出现错误，如图 4-33 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig33_HTML.jpg](img/192218_2_En_4_Fig33_HTML.jpg)

**Figure 4-33** 如果两个输入文本字段都提供了数据，则不显示错误信息

### 添加提交按钮

在以上解决方案中，你没有添加提交按钮。现在我们来添加一个提交按钮，并在用户选择提交按钮时逐一验证输入文本字段。按如下方式向 HTML 文件中添加一个提交按钮：

**Addsubmit.html**

```
User Id * This field cannot be blank
Password * This field cannot be blank
```

你需要在样式表文件（`style.css`）中添加一个类选择器 `.submit`，以自动将样式属性应用到提交按钮，使其出现在输入文本字段下方，并与上面的元素保持较小的间距。

**stylevalidate.css**

```
.label {float: left; width: 120px; }
.infobox {width: 200px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 125px; margin-top: 10px;}
div{padding: 5px; }
```

jQuery 代码被修改为在提交按钮上发生点击事件时执行验证，如下所示：

**Addsubmitjq.js**

```
$(document).ready(function() {
$('.error').hide();
$('.infobox').each(function() {
$(this).blur(function() {
var data = $(this).val();
var len = data.length;
if (len < 1) {
$(this).parent().find('.error').show();
} else {
$(this).parent().find('.error').hide();
}
});
});
$('#submit').click(function() {
$('.infobox').each(function() {
var data = $(this).val();
var len = data.length;
if (len < 1) {
$(this).parent().find('.error').show();
} else {
$(this).parent().find('.error').hide();
}
});
});
```



```javascript
$(document).ready(function() {
$('.error').hide();
$('.submit').click(function(event){
$('.infobox').each(function(){
var data=$(this).val();
var len=data.length;
if(len<1)
{
$(this).parent().find('.error').show();
}
else
{
$(this).parent().find('.error').hide();
}
});
event.preventDefault();
});
});
```

由于您感兴趣的是执行验证，而不是在选择**提交**按钮时将输入文本字段中输入的数据发送到服务器，因此您可以调用事件对象的`.preventDefault()`方法来阻止数据发送到服务器。事件对象由 JavaScript 自动发送给点击事件的事件处理函数。

如果您将两个字段留空并选择**提交**按钮，将显示如图 4-34 所示的两条错误消息。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig34_HTML.jpg](img/192218_2_En_4_Fig34_HTML.jpg)

**图 4-34** 如果两个字段都留空，将显示它们的错误消息

如果其中一个字段留空，在选择**提交**按钮时将显示相应的错误消息，如图 4-35 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig35_HTML.jpg](img/192218_2_En_4_Fig35_HTML.jpg)

**图 4-35** 如果第一个输入文本字段留空，将显示该字段的错误消息

## 4.13 匹配密码和确认密码字段

### 问题
您希望确保在**密码**和**确认密码**字段中输入的密码完全匹配。

### 解决方案
创建一个 HTML 文件，显示 **用户 ID**、**密码**和**确认密码**的三个标签和三个文本字段：

**Matchingpasswords.html**
```html
User Id 
Password  Password cannot be blank
Confirm Password  Password and Confirm Password don't match
```

具有相应类选择器的样式表如下：

**stylevalidate.css**
```css
.label {float: left; width: 120px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 125px; margin-top: 10px;}
div{padding: 5px; }
```

用于测试**密码**和**确认密码**字段中输入的数据是否完全相同的 jQuery 代码如下：

**Matchingpasswordsjq.js**
```javascript
$(document).ready(function() {
$('.error').hide();
$('.submit').click(function(event){
data=$('.password').val();
var len=data.length;
if(len<1)
{
$('.password').next().show();
}
else
{
$('.password').next().hide();
}
if($('.password').val() !=$('.confpass').val())
{
$('.confpass').next().show();
}
else
{
$('.confpass').next().hide();
}
event.preventDefault();
});
});
```

### 工作原理
在 HTML 文件中，标签消息 **用户 ID**、**密码**和**确认密码**被包含在分配了类 `label` 的 `span` 元素中。输入文本字段被分别分配了类 `userid`、`password` 和 `confpass`，以便通过 jQuery 检索其中输入的数据。最后，所有输入文本字段后面都跟着嵌套在类 `error` 的 `span` 元素中的错误消息。

为所有项（标签、错误消息和**提交**按钮）分配类的原因是为了自动应用在类选择器 `.label`、`.error` 和 `.submit`（在 `style.css` 中定义）中定义的属性。此外，标签、输入文本字段和错误消息的组合嵌套在 `div` 元素内，以便您可以向 `div` 元素应用样式属性，从而在标签、输入文本字段和错误消息的每个组合之间创建间距。

在样式表文件中，类选择器 `.label` 包含设置为 `left` 的 `float` 属性，使标签出现在浏览器窗口的左侧（为其右侧的输入文本字段留出空间），并且 `width` 属性设置为 `120px` 以定义标签可占用的宽度。类选择器 `.error` 为错误消息分配红色，并使错误消息出现在其左侧元素 10px 的距离处。类选择器 `.submit` 包含设置为 `125px` 的 `margin-left` 属性和设置为 `10px` 的 `margin-top` 属性，使其出现在距离浏览器窗口左边框 125px 的位置（位于输入文本字段下方），并与上方的元素保持 10px 的间距。类型选择器 `div` 的 `padding` 属性设置为 `5px`，以在 `div` 元素之间创建一些空间，其中每个 `div` 元素包含标签、输入文本字段和错误消息的组合。

在理解 jQuery 代码之前，让我们先了解其中使用的 `.next()` 方法的用法。

### `.next( )`
此方法检索指定元素的下一个紧随的同级元素。请记住，此方法返回每个元素的下一个紧邻的同级元素——而非所有后续同级元素，就像 `nextAll()` 方法所做的那样。

**语法：**
```javascript
.next(selector)
```
其中 `selector` 是一个可选参数，用于指定与指定元素匹配的选择器表达式。

在 jQuery 代码中，您首先隐藏错误消息（嵌套在类 `error` 的 `span` 元素中的元素）。然后，您将点击事件附加到**提交**按钮。在点击事件的事件处理函数中，您检索**密码**字段（类为 `password` 的输入文本字段）中的数据并将其存储在变量 `data` 中。如果变量 `data` 中内容的长度小于 1（即，如果用户未在密码字段中输入任何内容），您将使密码字段旁边的元素（即类为 `error` 的 `span` 元素）出现在屏幕上，从而显示错误消息 **Password cannot be blank**。

如果用户未将密码留空，您将检查**密码**字段和**确认密码**字段（类为 `.password` 和 `.confpass` 的元素中的数据）中输入的数据是否完全相同。如果两者不匹配，您将显示错误消息（即**确认密码**字段旁边的元素）**Password and Confirm Password don't match** 在屏幕上。您还调用事件对象的 `preventDefault()` 方法，以防止用户输入的数据发送到服务器，因为您的主要兴趣仅在于确认**密码**和**确认密码**字段中输入的数据相匹配。

执行 jQuery 代码时，如果您将**密码**字段留空并选择**提交**按钮，屏幕上将显示错误消息 **Password cannot be blank**，如图 4-36 所示。



![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig36_HTML.jpg](img/192218_2_En_4_Fig36_HTML.jpg)

图 4-36 — 未输入密码时显示的报错信息

如果**密码**和**确认密码**字段的内容不匹配，你会看到如图 4-37 所示的报错信息：**密码和确认密码不匹配**。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig37_HTML.jpg](img/192218_2_En_4_Fig37_HTML.jpg)

图 4-37 — 密码和确认密码字段不匹配时显示的报错信息

## 4.14 禁用特定字段

### 问题
你希望用户填写**用户 ID**、**密码**和**确认密码**字段。当用户输入无效数据或留空某个字段时，你不仅希望显示报错信息，还希望在错误被纠正前禁用其余字段。

### 解决方案
使用与配方 4-13 中相同的 HTML 和样式表文件（`style.css`）。你只需在该 HTML 文件中移除“提交”按钮，因为在本示例中你将通过 `blur()` 事件（而非 `click()` 事件）来验证字段。HTML 代码如下所示，供参考：

**Disablefields.html**
```
User Id  User id cannot be blank
Password  Password cannot be blank
Confirm Password  Password and Confirm Password don't match
```

样式表文件 `stylevalidate.css` 将与配方 4-13 中使用的完全相同。

以下 jQuery 代码将：
- 验证用户输入的数据
- 显示报错信息
- 如果数据被跳过或在任何字段中输入了无效数据，则禁用其余字段

**Disablefieldsjq.js**
```
$(document).ready(function() {
$('.error').hide();
$('.userid').blur(function(){
data=$('.userid').val();
var len=data.length;
if(len<1)
{
$('.userid').next().show();
$('.password').attr('disabled',true);
$('.confpass').attr('disabled',true);
}
else
{
$('.userid').next().hide();
$('.password').removeAttr('disabled');
$('.confpass').removeAttr('disabled');
}
});
$('.password').blur(function(){
data=$('.password').val();
var len=data.length;
if(len<1)
{
$('.password').next().show();
$('.confpass').attr('disabled',true);
}
else
{
$('.password').next().hide();
$('.confpass').removeAttr('disabled');
}
});
$('.confpass').blur(function(){
if($('.password').val() !=$('.confpass').val())
{
$('.confpass').next().show();
}
else
{
$('.confpass').next().hide();
}
});
});
```

### 工作原理

首先，你隐藏了报错信息（即嵌套在类名为 `error` 的 `span` 元素内的子元素）。之后，你检查类名为 `userid` 的输入文本字段是否发生了 `blur()` 事件（即**用户 ID**字段是否失去了焦点）。如果是，你获取用户在该字段中输入的数据并存储在变量 `data` 中。如果变量 `data` 中内容的长度小于 1（即**用户 ID**字段留空），你让**用户 ID**字段旁边的元素（即类名为 `error` 的 `span` 元素）在屏幕上显示（即在屏幕上显示报错信息 **User id cannot be blank**）。此外，你还使用以下两个语句：

```
$('.password').attr('disabled',true);
$('.confpass').attr('disabled',true);
```

来禁用**密码**和**确认密码**字段（即类名为 `password` 和 `confpass` 的两个输入字段）。因此，除非用户输入用户 ID，否则这两个字段都将被禁用。如果用户在**用户 ID**字段中输入了数据，将通过使用以下两个语句来启用这两个被禁用的字段：

```
$('.password').removeAttr('disabled');
$('.confpass').removeAttr('disabled');
```

类似地，你检查密码字段是否留空。如果是，同样会显示报错信息 **Password cannot be blank**，并且在用户在**密码**字段中输入数据之前，**确认密码**字段将被禁用。最后，你检查**密码**和**确认密码**这两个字段（即类名为 `.password` 和 `.confpass` 的元素中的数据）是否完全相同。如果不匹配，你会在屏幕上显示报错信息（即**确认密码**字段旁边的元素）：**Password and Confirm Password don't match**。

执行 jQuery 代码后，如果你将**用户 ID**字段留空并使其失去焦点，你会看到如图 4-38 所示的报错信息 **User id cannot be blank**。同时，**密码**和**确认密码**这两个字段都将被禁用（即用户在**用户 ID**字段中输入内容之前，将无法在这两个字段中输入任何内容）。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig38_HTML.jpg](img/192218_2_En_4_Fig38_HTML.jpg)

图 4-38 — 未提供用户 ID 时显示的报错信息，以及其他字段被禁用

如果**密码**字段留空并使其失去焦点，你会看到屏幕上显示报错信息 **Password cannot be blank**，同时**确认密码**字段会被禁用，直到在**密码**字段中输入内容，如图 4-39 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig39_HTML.jpg](img/192218_2_En_4_Fig39_HTML.jpg)

图 4-39 — 未输入密码时显示的报错信息，以及确认密码字段被禁用

## 4.15 验证整个表单

### 问题
你有一个表单，用户需要提供大量信息，包括用户 ID、密码和电子邮件地址。此外，用户还需要选择他们想要购买的食品项目、选择支付方式（指定信用卡）以及选择他们所属的国家。每个字段必须按以下方式验证：

- 用户 ID 只能包含字符、数字和下划线（`_`）。
- 密码不能留空。
- 电子邮件地址必须包含符号 `.` 和 `@`。
- 必须至少选择一个复选框（食品项目）。
- 用户必须选择一种支付方式。
- 必须选择用户所属的国家。

### 解决方案
创建一个如图 4-40 所示的 HTML 文件，用于显示标签和字段。你可以看到其中有六个标签、三个输入文本字段、四个复选框、三个单选按钮和一个选择元素。HTML 代码如下：

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig40_HTML.jpg](img/192218_2_En_4_Fig40_HTML.jpg)

图 4-40 — 未填写任何字段时显示的报错信息

**Validateform.html**
```
User Id User id can contain only numerical, character or _(underscore)
Password  Password cannot be blank
Email Address  Invalid email address
Select Food itemsPizza $5 
HotDog $2
Coke $1
French Fries $3
You have not selected any food item
Mode of  PaymentMaster Card 
ANZ Grindlay Card
Visa Card
You have not selected any payment method
Country

Select a Country
USA
United Kingdom
India
China

Please select the country
```

用于为 HTML 元素应用样式属性的样式表文件如下：

**styleform.css**
```
.label {float: left; width: 120px; }
.infobox {width: 120px; }
.error { color: red; padding-left: 10px; }
.submit { margin-left: 125px; margin-top: 10px;}
div{padding: 5px; }
.chkb { margin-left: 125px; margin-top: 10px;}
.radiobtn { margin-left: 125px; margin-top: 10px;}
```

用于验证所有字段的 jQuery 代码如下：

**Validateformjq.js**



```javascript
$(document).ready(function() {
  $('.error').hide();
  $('.fooderror').addClass('error');
  $('.fooderror').hide();
  $('.payerror').addClass('error');
  $('.payerror').hide();
  $('.submit').click(function(event){
    var data=$('.userid').val();
    if(validate_userid(data))
    {
      $('.userid').next().hide();
    }
    else
    {
      $('.userid').next().show();
    }
    data=$('.password').val();
    var len=data.length;
    if(len<1)
    {
      $('.password').next().show();
    }
    else
    {
      $('.password').next().hide();
    }
    data=$('.emailadd').val();
    if(valid_email(data))
    {
      $('.emailadd').next().hide();
    }
    else
    {
      $('.emailadd').next().show();
    }
    var count=0;
    $('div').find(':checkbox').each(function(){
      if($(this).is(':checked'))
      {
        count++;
      }
    });
    if(count==0)
    {
      $('.fooderror').css({'margin-left':250}).show();
    }
    else
    {
      $('.fooderror').hide();
    }
    count=0;
    $('div').find(':radio').each(function(){
      if($(this).is(':checked'))
      {
        count++;
      }
    });
    if(count==0)
    {
      $('.payerror').css({'margin-left':250}).show();
    }
    else
    {
      $('.payerror').hide();
    }
    count=$('select option:selected').val();
    if(count==0)
    {
      $('.infobox').next().show();
    }
    else
    {
      $('.infobox').next().hide();
    }
    event.preventDefault();
  });
});
function valid_email(email)
{
  var pattern= new RegExp(/^[\w-]+(\.[\w-]+)*@([\w-]+\.)+[a-zA-Z]+$/);
  return pattern.test(email);
}
function validate_userid(uid)
{
  var pattern= new RegExp(/^[a-z0-9_]+$/);
  return pattern.test(uid);
}
```

### 工作原理

该 jQuery 代码的含义如下：

2.  隐藏所有与用户 ID、密码、电子邮件地址和国家相关的错误信息。所有错误信息都嵌套在类为 `error` 的 `span` 元素内部。
3-4. 将类选择器 `.error` 中包含的样式属性应用于与显示不同食物选项的复选框相关的错误信息上。类选择器 `.error` 中的样式属性会为错误信息应用红色字体。该错误信息暂时处于隐藏状态。
5-6. 将类选择器 `.error` 的样式属性应用于与显示不同支付方式的单选按钮相关的错误信息上（错误信息将以红色显示）。该错误信息在初始时设置为不可见。
7.  为“提交”按钮附加点击事件。
8.  检索在 **用户 ID** 字段（类为 `userid` 的文本输入框）中输入的数据，并将其存储在变量 `data` 中。
9-16. 通过将变量 `data` 传递给 `validate_userid()` 函数来验证其中的用户 ID，以便与正则表达式进行匹配。该正则表达式用于检测用户 ID 是否仅由字符、数字或下划线组成，且不含其他内容。如果用户 ID 与提供的正则表达式匹配，则不显示错误信息；否则，屏幕上将显示错误信息（即文本输入框相邻的下一个元素）：**用户 ID 只能包含数字、字符或 _（下划线）**。
17-26. 检索在密码字段（类为 `password` 的文本输入框）中输入的数据，并将其存储在变量 `data` 中。接着获取变量 `data` 中内容的长度。如果长度小于 1（即 **密码** 字段为空），屏幕上将显示错误信息（即文本输入框相邻的下一个元素）：**密码不能为空**；否则，错误信息将保持隐藏状态。
27-35. 检索在 **电子邮件地址** 字段（类为 `emailadd` 的文本输入框）中输入的数据，并将其存储在变量 `data` 中。然后，通过将变量 `data` 传递给 `validate_email()` 函数来验证其中的电子邮件地址，以便与正则表达式进行匹配。该正则表达式用于检测电子邮件地址是否以字母数字开头，并且必须包含 `.` 和 `@` 符号。如果电子邮件地址与提供的正则表达式匹配，则不显示错误信息；否则，屏幕上将显示错误信息（即文本输入框相邻的下一个元素）：**无效的电子邮件地址**。
36-42. 将变量 `count` 初始化为 0。利用 `.each()` 函数找出 `div` 元素中所有被选中的复选框。每找到一个被选中的复选框，变量 `count` 的值就增加 1。换句话说，这是在计算被选中的复选框数量。
43-50. 如果变量 `count` 的值为 0，意味着没有选中任何复选框，则显示由类为 `fooderror` 的 `span` 元素定义的错误信息，并使用 `.css()` 方法为其应用值为 `250px` 的 `margin-left` 属性，使其显示在距浏览器窗口左边界 250 像素的位置（位于其他错误信息下方，如果存在的话）。如果变量 `count` 的值不为 0，则错误信息保持隐藏状态。
51-57. 将变量 `count` 初始化为 0。利用 `.each()` 函数找出 `div` 元素中所有被选中（选定）的单选按钮。每找到一个被选中的单选按钮，变量 `count` 的值就增加 1。
58-65. 如果变量 `count` 的值为 0，意味着没有选中任何单选按钮，则显示由类为 `payerror` 的 `span` 元素定义的错误信息，并使用 `.css()` 方法为其应用值为 `250px` 的 `margin-left` 属性，使其显示在距浏览器窗口左边界 250 像素的位置（位于其他错误信息下方，如果存在的话）。如果变量 `count` 的值不为 0，则错误信息保持隐藏状态。
66-74. 找出在 `select` 元素中被选中的选项数量。被选中选项的计数存储在变量 `count` 中。如果变量 `count` 的值为 0（即没有从 `select` 元素中选中任何选项），则屏幕上将显示错误信息（即类为 `infobox` 的 `select` 元素相邻的下一个元素）：**请选择国家**；否则，错误信息保持隐藏状态。
75. 调用事件对象的 `preventDefault()` 方法，以防止用户输入或选择的数据被发送到服务器，因为我们在此处只关注数据验证。
78-82. 用于验证电子邮件地址的函数。
83-87. 用于验证用户 ID 的函数。

执行该 jQuery 代码后，如果你将所有字段都留空并点击“提交”按钮，你将看到图 4-40 中所示的错误信息。



如果您输入了无效的用户 ID 或电子邮件地址，并且没有选中任何复选框或选择元素中的任何选项，则会显示如图 4-41 中所示的错误消息。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig41_HTML.jpg](img/192218_2_En_4_Fig41_HTML.jpg)

图 4-41 如果未提供数据或提供了无效数据，则会显示错误消息

当输入所有有效数据并选择所有必要选项时，数据将被接受，而不会显示任何错误消息，如图 4-42 所示。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig42_HTML.jpg](img/192218_2_En_4_Fig42_HTML.jpg)

图 4-42 有效数据被接受

### 突出显示输入字段并分组通用表单元素

现在，让我们对表单中的一些相关元素进行分组，并在输入字段获得焦点时将其突出显示。要对表单元素进行分组并为其添加标题，您需要使用两个 HTML 元素：`<fieldset>` 和 `<legend>`：

*   `<fieldset>` 标签用于将几个表单元素分组在一起。它会在分组的元素周围绘制一个框。
*   `<legend>` 标签用于为 `<fieldset>` 元素分组的表单元素定义标题。

让我们应用 `<fieldset>` 元素将上述表单分成三组，并应用 `<legend>` 元素为表单添加标题 **输入您的信息**。修改后的 HTML 表单如下：

**Highlightgroup.html**

```
Enter Your Information
    User Id User id can contain only numerical, character or _(underscore)
Password  Password cannot be blank
Email Address  Invalid email address

Select Food itemsPizza $5 
HotDog $2
Coke $1
French Fries $3
You have not selected any food item
Mode of  PaymentMaster Card 
ANZ Grindlay Card
Visa Card
You have not selected any payment method

Country

Select a Country
USA
United Kingdom
India
China

Please select the country
```

`<fieldset>` 标记分组的开始，`</fieldset>` 标记分组的结束。要为分组的元素定义边框，您需要为类型选择器 `fieldset` 定义样式属性；要为标题应用边框、前景色和背景色并使其显示为粗体，您需要为类型选择器 `legend` 定义样式属性。为了在输入文本字段获得焦点时将其突出显示，您需要在样式表中定义一个名为 `.inputs` 的样式规则。样式表如下：

**stylehighlight.css**

```
.submit { margin-left: 125px; margin-top: 10px;}
.label {float: left; width: 120px; }
.infobox {width: 120px; }
.error { color: red; padding-left: 10px; }
div{padding: 5px; }
.chkb { margin-left: 125px; margin-top: 10px;}
.radiobtn { margin-left: 125px; margin-top: 10px;}
.inputs{background-color:cyan}
fieldset{
border:1px solid #888;
}
legend{
border:1px solid #888;
background-color:cyan;
color:blue;
font-weight:bold;
padding:.5em
}
```

为了将样式规则 `.inputs` 中定义的样式属性应用于输入文本字段**用户 ID**、**密码**和**电子邮件地址**，您需要在上面的 jQuery 代码中添加一些语句。这些语句在下面的 jQuery 代码中以粗体显示。其余代码完全相同。

**Highlightgroupjq.js**

```
$(document).ready(function() {
$('.error').hide();
$('.userid').focus(function(){
$(this).addClass('inputs');
});
$('.password').focus(function(){
$(this).addClass('inputs');
});
$('.emailadd').focus(function(){
$(this).addClass('inputs');
});
$('.fooderror').addClass('error');
$('.fooderror').hide();
$('.payerror').addClass('error');
$('.payerror').hide();
$('.submit').click(function(event){
var data=$('.userid').val();
if(validate_userid(data))
{
$('.userid').next().hide();
}
else
{
$('.userid').next().show();
}
data=$('.password').val();
var len=data.length;
if(len<1)
{
$('.password').next().show();
}
else
{
$('.password').next().hide();
}
data=$('.emailadd').val();
if(valid_email(data))
{
$('.emailadd').next().hide();
}
else
{
$('.emailadd').next().show();
}
var count=0;
$('div').find(':checkbox').each(function(){
if($(this).is(':checked'))
{
count++;
}
});
if(count==0)
{
$('.fooderror').css({'margin-left':250}).show();
}
else
{
$('.fooderror').hide();
}
count=0;
$('div').find(':radio').each(function(){
if($(this).is(':checked'))
{
count++;
}
});
if(count==0)
{
$('.payerror').css({'margin-left':250}).show();
}
else
{
$('.payerror').hide();
}
count=$('select option:selected').val();
if(count==0)
{
$('.infobox').next().show();
}
else
{
$('.infobox').next().hide();
}
event.preventDefault();
});
});
function valid_email(email)
{
var pattern= new RegExp(/^[\w-]+(\.[\w-]+)*@([\w-]+\.)+[a-zA-Z]+$/);
return pattern.test(email);
}
function validate_userid(uid)
{
var pattern= new RegExp(/^[a-z0-9_]+$/);
return pattern.test(uid);
}
```

执行此 jQuery 代码后，您将获得如图 4-43 所示的输出。

![../images/192218_2_En_4_Chapter/192218_2_En_4_Fig43_HTML.jpg](img/192218_2_En_4_Fig43_HTML.jpg)

图 4-43 对表单的公共元素进行分组

## 4.16 小结

在本章中，您学习了简单的验证检查，例如字段不能留空、在给定范围内输入数字等。您还学习了如何确认电话号码、日期、电子邮件地址等的有效性。您学习了判断复选框或单选按钮是否被选中的技术。最后，您学习了如何验证整个表单。

在下一章中，您将学习如何制作不同类型的导航菜单。您将学习以面包屑导航的形式表示链接，并制作一个带有悬停菜单项的菜单。您将创建一个上下文菜单、一个带有访问键的导航菜单、包含各自菜单项和子菜单项的菜单、一个手风琴菜单以及一个动态可视化菜单。

