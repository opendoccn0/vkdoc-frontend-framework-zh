# 3. 理解事件模型

在本章中，你将学习不同的事件处理方法。我们将介绍本章中的以下内容：

- 在获得焦点和失去焦点时显示消息
- 判断按下的是哪个鼠标按钮
- 在鼠标进入和离开 HTML 元素时更改样式
- 使用鼠标悬停事件更改按钮样式
- 使用鼠标按下和释放事件显示和隐藏图像
- 制作两个按钮，一个用于隐藏图像，一个用于显示图像
- 使用 `toggleClass` 放大和缩小图像
- 避免事件冒泡
- 识别哪个键被按下、按下或释放
- 对图像应用淡入淡出效果
- 对图像应用动画
- 自动触发事件
- 在按钮被点击一次后禁用该按钮
- 查找鼠标按钮按下的屏幕坐标
- 动态高亮显示文本
- 根据鼠标移动使图像变亮或变模糊
- 创建基于图像的翻转效果
- 响应事件添加和移除文本
- 显示气泡提示
- 创建“返回顶部”链接
- 使用动画显示文本
- 使用滑动效果替换文本

事件模型，顾名思义，处理诸如点击事件、按键、鼠标按下、鼠标悬停等事件。你将学习当某个事件发生时如何执行一个操作。

## 3.1 在获得焦点和失去焦点时显示消息

### 问题

你希望在输入框获得用户焦点时以及用户离开该输入框时显示一条消息。

### 解决方案

以下是包含一个段落元素、一个表单以及表单内的一个输入框和一个按钮的 HTML 文件：

`Inputfocus.html`

```html
<!DOCTYPE html>
<html>
<head>
  <title>输入框焦点示例</title>
</head>
<body>
  <p>我们经营电子产品</p>
  <form action="destinationfile.html">
    <label>要搜索的产品：</label>
    <input type="text" name="product">
    <button type="submit">搜索</button>
  </form>
</body>
</html>
```

在上述代码中，你可以看到使用了一个段落元素来显示文本“我们经营电子产品”。一个表单由标签、输入框和按钮组成。当按下表单中的按钮时，用户将被导航到名为 `destinationfile` 的网页。标签设置为显示文本“要搜索的产品”，输入框的名称设置为 `product`。

要在输入框获得焦点以及用户点击输入框外任意位置时显示消息，请使用以下 jQuery 代码：

`Inputfocusjq.js`

```javascript
$(document).ready(function() {
  $("input").on("focus", function() {
    alert("输入要搜索的产品");
  }).on("blur", function() {
    alert("我们将通过邮件向您发送相关产品");
    //$("#submit").trigger( "click" );
  });
});
```

在上述 jQuery 代码中，你使用了方法 `on()`、`focus()`、`blur()` 和 `trigger()`。让我们先来看看这些方法。

### `on()`

`on()` 方法用于将一个或多个事件处理程序关联或连接到选定的元素及其子元素。

**语法：**

- 参数 `event` 表示要链接到选定元素的一个或多个事件。如果有多个事件，则需用空格分隔。
- 参数 `child_selector` 是可选的，但如果使用，则表示事件处理程序仅需附加到指定的子元素，而不是主选择器。

### jQuery 事件处理方法

### `on()` 方法

- `passed_data` 参数表示要传递给函数的数据。它是可选的。
- `function` 参数表示事件发生时必须执行的函数。
- `map` 参数以 `event:function, event:function, ...` 格式指定事件-函数对，当事件发生时将执行相应的函数。

```javascript
$(selector).on(event, child_selector, passed_data, function, map)
```

要从选中的元素中移除事件处理程序，可以使用 `off()` 方法。

### `focus()` 方法

当输入元素获得焦点时，会触发 `focus` 事件。输入元素可以通过按下 Tab 键或鼠标点击来获得焦点。当获得焦点时（即输入元素上发生 `focus` 事件时），会执行附加函数中的代码。

**语法：**

```javascript
$(selector).focus(function)
```

其中 `function` 参数包含在输入元素获得焦点时要执行的代码。它是可选的。`focus` 方法通常与 `blur` 方法一起使用。

`alert()` 方法已在第 1 章中讨论过。回顾一下，它用于显示带有消息和确定按钮的对话框。除非用户点击确定按钮并关闭警告框，否则用户无法访问页面上的任何其他部分。

### `blur()` 方法

当元素失去焦点时，会触发 `blur` 事件。`blur()` 方法可用于执行以下两项操作：

- 触发 `blur` 事件
- 附加一个在 `blur` 事件发生时运行代码的函数

**语法：**

以下语法在指定的选择器上触发 `blur` 事件：

```javascript
$(selector).blur()
```

以下语法将函数附加到 `blur` 事件。该函数包含在 `blur` 事件发生时执行的代码。

```javascript
$(selector).blur(function)
```

`blur` 方法通常与 `focus()` 方法一起使用。

### `trigger()` 方法

`trigger()` 方法用于在选中的元素上触发指定的事件处理程序。也就是说，可以使用 `trigger()` 方法为选中的元素调用事件的默认行为。

**语法：**

```javascript
$(selector).trigger(event, parameter1, parameter2, ...)
```

其中 `event` 参数表示您想要在选中的元素上触发的事件。`parameter1` 和 `parameter2` 是要传递给事件处理程序的参数。这些参数是可选的。

### 工作原理

每当任何输入元素获得焦点时（即用户点击输入框的瞬间，`focus` 事件将被触发，警告框将显示消息 **Enter product to search**），都会显示一个警告对话框。

在输入框中输入产品信息后，当用户按下 Tab 键或点击输入框外的任何位置时，将触发 `blur()` 事件，进而显示一个包含消息 **We will mail you the related products** 的警告对话框。

如果您希望表单自动提交并导航到目标文件，则需要 `destinationfile`。然后您可以移除 `trigger()` 方法中的注释。`trigger()` 方法将调用提交按钮上的 `click` 事件；因此表单将被提交，您将导航到 `action` 属性 `destinationfile` 中提到的目标文件。由于当前不存在 `destinationfile`，导航时将出现 *page not found* 错误。

运行 HTML 文件后，您会看到如图 3-1(a) 所示的屏幕。点击输入框（即输入框获得焦点的瞬间），会出现一个警告对话框，显示消息 **Enter product to search**（见图 3-1(b)）。点击确定关闭警告对话框后，当用户点击输入框外的任何位置或按下 Tab 键时，输入框失去焦点，会显示一个包含消息 **We will mail you the related products** 的警告对话框（见图 3-1(c)）。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig1_HTML.jpg](img/192218_2_En_3_Fig1_HTML.jpg)

**图 3-1** (a) 要求输入要搜索的产品的屏幕 (b) 当输入元素获得焦点时，警告对话框显示消息“Enter product to search” (c) 当焦点从输入框中移除时，警告对话框显示消息“We will mail you the related products”

---

## 3.2 判断按下了哪个鼠标按钮

### 问题

您在网页上有一些 HTML 元素，并且您想知道在这些 HTML 元素上按下的是哪个鼠标按钮（左键、右键还是中键）。

### 解决方案

创建一个包含无序列表的 HTML 文件，如下所示：

`Mousebutton.html`

```html
<ul id="ElectronicsProducts">
<li class="product">Cameras</li>
<li class="product">Cell Phones</li>
<li class="product">Laptops</li>
</ul>
```

在这个HTML文件中，您可以看到创建了一个ID为`ElectronicsProducts`的无序列表，其中包含三个列表项，文本分别为`Cameras`、`Cell Phones`和`Laptops`。这三个列表项被分配了一个类名`product`。

为了显示在哪个元素上按下了哪个鼠标按钮，编写了以下jQuery代码：

**Mousebuttonjq.js**

```javascript
$(document).ready(function() {
    $(".product").on("mousedown", function(event) {
        if(event.which == 1) {
            alert("Left mouse button is pressed on " + $(this).text());
        } else {
            alert("Right mouse button is pressed on " + $(this).text());
        }
    });
});
```

让我们看看前面jQuery代码中使用的方法和属性：`mousedown()`方法和`event.which`属性。

## `mousedown()`方法

顾名思义，当鼠标指针悬停在某个元素上并且在该元素上按下鼠标按钮时，会发生`mousedown`事件。`mousedown()`方法执行以下两项任务：

-   触发`mousedown`事件。
-   将函数与`mousedown`事件连接起来。该函数包含在`mousedown`事件发生时需要运行的代码。

**语法：**

以下语法在选中的元素上触发`mousedown`事件：

```
$(selector).mousedown()
```

以下语法将函数关联到`mousedown`事件：

```
$(selector).mousedown(function)
```

其中参数`function`包含在选中的元素上发生鼠标事件时要执行的代码。

## `event.which`属性

`event.which`属性指示事件期间按下了哪个键盘键或鼠标按钮。该属性对于左按钮表示值1，中键表示2，右键表示3。

**语法：**

```
event.which
```

其中`event`是事件绑定函数中使用的参数。

## 工作原理

当鼠标按钮在具有`product`类的任何元素上被点击时，将会触发`mousedown()`事件。所有三个列表项都被分配了`product`类，因此如果在任何列表项上点击了鼠标左键，则会检查`event.which`属性以了解按下了哪个鼠标按钮。相应地，会显示一个警告对话框，指示按下的是左键、中键还是右键，以及按下鼠标按钮的列表项。

在`Cameras`列表项上按下鼠标左键时，将弹出一个警告对话框，提示已在`Cameras`上按下鼠标左键，如图3-1(a)所示。当在`Laptops`列表项上单击鼠标右键时，警告对话框将显示如图3-2(b)所示的消息。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig2_HTML.jpg](img/192218_2_En_3_Fig2_HTML.jpg)

**图3-2** (a) 提示已在`Cameras`上按下鼠标左键的警告对话框 (b) 提示已在`Laptops`上单击鼠标右键的警告对话框

## 3.3 鼠标进入和离开HTML元素时更改样式

### 问题描述

你有一个已经应用了某种CSS样式的按钮。你希望在鼠标指针进入按钮时更改其样式，并在鼠标指针离开按钮时重新应用原始的CSS样式。

### 解决方案

创建一个包含无序列表的HTML文件，如下所示：

`Mousehover.html`

```html
We deal with Electronics Products

Hide Image
Show Image
```

使用一个段落元素来显示文本**We deal with Electronics Products.**。显示一张宽200像素、高100像素的图片。图片下方显示两个按钮，按钮文本分别为**Hide Image**和**Show Image**。这两个按钮被分配了类`btn`。为了访问jQuery代码，这两个按钮分别被分配了ID`hide`和`show`。

为了将CSS类应用于按钮，并定义鼠标指针悬停时需要应用的CSS类，请在样式表中编写不同的CSS类，如下所示：

`Mousehoverstyle.css`

```css
.btn{
font-style: italic;
background-color: #0f0;
}
.highlight{
font-style: bold;
background-color: #f00;
}
```

为了在鼠标指针悬停在按钮上时应用一个CSS类，并在鼠标指针移开按钮时移除该CSS类，请编写以下jQuery代码：

`Mousehoverjq.js`

```javascript
$(document).ready(function() {
$("button#hide").on("mouseenter", function() {
// alert("hovered over");
$("button#hide").addClass("highlight");
}).on("mouseleave", function() {
$("button#hide").removeClass("highlight");
// alert("hovered out");
});
});
```

在这段jQuery代码中，使用了`mouseenter()`、`mouseleave()`、`mouseover()`和`mouseout()`方法。我们先快速了解一下这些方法。

### `mouseenter()`

当鼠标指针位于所选元素上方时，会发生`mouseenter`事件。`mouseenter()`方法执行以下两项任务：

*   触发`mouseenter`事件。
*   关联一个函数，该函数包含`mouseenter`事件发生时需要运行的代码。

**语法：**

以下语法在所选元素上触发`mouseenter`事件：

```
$(selector).mouseenter()
```

以下语法将一个函数关联到`mouseenter`事件：

```
$(selector).mouseenter(function)
```

其中，`function`参数包含`mouseenter`事件触发时必须运行的代码。

`mouseover`事件与`mouseenter`事件的区别在于：`mouseenter`事件仅在鼠标指针进入所选元素时触发，而`mouseover`事件在鼠标指针进入任何子元素时也会触发。`mouseenter`方法通常与`mouseleave`事件一起使用。

### `mouseleave()`

当鼠标指针离开所选元素时，会发生`mouseleave`事件。`mouseleave()`方法执行以下两项任务：

*   触发`mouseleave`事件。
*   附加一个函数，该函数在`mouseleave`事件发生时运行。

**语法：**

以下语法为所选元素触发`mouseleave`事件：

```
$(selector).mouseleave()
```

以下语法将一个函数关联到`mouseleave`事件：

```
$(selector).mouseleave(function)
```

其中，`function`参数包含`mouseleave`事件发生时需要执行的代码。

`mouseout`事件与`mouseleave`事件的区别在于：`mouseleave`事件仅在鼠标指针离开所选元素时触发，而`mouseout`事件在鼠标指针离开任何子元素时也会触发。`mouseleave()`方法通常与`mouseenter()`事件一起使用。

### `mouseover()`

当鼠标指针位于所选元素上方时，会发生`mouseover`事件。`mouseover()`方法执行以下任务：

*   触发`mouseover`事件。
*   将一个包含`mouseover`事件发生时需运行代码的函数与该事件关联。

**语法：**

以下语法在所选元素上触发`mouseover`事件：

```
$(selector).mouseover()
```

以下语法将一个函数关联到`mouseover`事件：

```
$(selector).mouseover(function)
```

其中，`function`参数包含`mouseover`事件发生时需要运行的代码。

mouseenter 事件与 mouseover 事件的区别在于：mouseover 事件在鼠标指针进入所选元素或任何子元素时触发，而 mouseenter 事件仅在鼠标指针进入所选元素时触发。`mouseover` 方法通常与 mouseout 事件一起使用。

### `mouseout()`

当鼠标指针离开所选元素时，会发生 mouseout 事件。`mouseout()` 方法执行以下两项任务：

* 触发 mouseout 事件。
* 将一个包含 mouseout 事件发生时需执行代码的函数与该事件关联。

#### 语法

以下语法为所选元素触发 mouseout 事件：

```
$(selector).mouseout()
```

以下语法将一个函数关联到 mouseout 事件：

```
$(selector).mouseout(function)
```

其中，`function` 参数包含 mouseout 事件发生时需要执行的代码。

mouseleave 事件与 mouseout 事件的区别在于：mouseout 事件在鼠标指针离开所选元素或任何子元素时触发，而 mouseleave 事件仅在鼠标指针离开所选元素时触发。`mouseout()` 方法通常与 mouseover 事件一起使用。

### 工作原理

CSS 样式 `btn` 会自动应用于 `Hide Image` 和 `Show Image` 这两个按钮，因为这两个按钮都被分配了 `btn` 类。按钮标题以斜体显示，并且颜色为绿色。当鼠标悬停在 `Hide Image` 按钮上时，会应用 `highlight` 这个 CSS 样式。

当鼠标悬停在标题为 `Hide Image` 的按钮上时，样式类 `highlight` 会被应用到该按钮，使其标题变为粗体且颜色变为红色。当鼠标离开 `Hide Image` 按钮时，`highlight` 样式类会从该按钮上移除，使其恢复原样。

#### 注意

如果移除两个语句中的注释，当鼠标悬停在 `Hide Image` 按钮上时，会显示一个内容为 `hovered over` 的消息的警告对话框；当鼠标离开 `Hide Image` 按钮时，警告对话框会显示内容为 `hovered out` 的消息。

最初，会显示一张带有两个按钮 (`Hide Image` 和 `Show Image`) 的图片。两个按钮均以绿色显示，标题为斜体（见图 3-3(a)）。当鼠标悬停在 `Hide Image` 按钮上时，标题将变为粗体，按钮颜色变为红色（见图 3-3(b)）。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig3_HTML.jpg](img/192218_2_En_3_Fig3_HTML.jpg)

**图 3-3** (a) Hide Image 和 Show Image 两个按钮以绿色显示 (b) Hide Image 按钮的颜色变为红色

## 3.4 使用鼠标悬停事件更改按钮样式

### 问题

你网页上有一个按钮，当用户将鼠标悬停在该按钮上时，希望该按钮的 CSS 样式发生改变。

### 解决方案

创建一个包含一个段落元素、一张图片和两个按钮的 HTML 文件，如下所示：

**Mousehover2.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>鼠标悬停事件</title>
    <link rel="stylesheet" href="mousehoverstyle.css">
</head>
<body>
    <p>我们经营电子产品</p>
    <img src="electronics.jpg" width="200" height="100">
    <button class="btn" id="hide">隐藏图片</button>
    <button class="btn" id="show">显示图片</button>
</body>
</html>
```

一个段落被设置为显示文本`我们经营电子产品`。段落下方显示一张宽 200 像素、高 100 像素的图片。图片下方显示两个按钮，标题分别为`隐藏图片`和`显示图片`。两个按钮分别被分配了类 `btn` 和 ID `hide` 与 `show`。

为了定义按钮的原始 CSS 类，并定义当鼠标指针悬停时需应用的 CSS 类，你将使用在先前菜谱中创建的 CSS 样式文件 `mousehoverstyle.css`。

当鼠标指针悬停在按钮上时，用于将 CSS 样式类应用于按钮的 jQuery 代码如下：

**Mousehover2jq.js**

```javascript
$(document).ready(function() {
    $("button.btn").hover(function() {
        $(this).addClass("highlight");
    }, function() {
        $(this).removeClass("highlight");
    });
});
```

在这段 jQuery 代码中，使用了 `hover()` 方法，因此我们先来看看这个方法。

### `hover()`

顾名思义，`hover()` 方法表示一个函数，该函数包含当鼠标指针悬停在一个元素上（即鼠标指针进入并离开指定的元素）时要执行的代码。这也意味着 hover 方法会同时触发 `mouseenter` 和 `mouseleave` 事件。`hover()` 方法指定了两个要运行的函数，如下所示：

#### 语法

- `enterFunction` 是一个函数，包含当 `mouseenter` 事件发生时需要执行的代码。
- `leaveFunction` 是一个函数，包含当 `mouseleave` 事件发生时需要执行的代码。此函数是可选的。如果未使用此函数，则 `mouseenter` 和 `mouseleave` 事件都将执行相同的函数。

```
$(selector).hover(enterFunction, leaveFunction)
```

### 工作原理

由于两个按钮都被分配了类 `btn`，因此 CSS 类 `btn` 会自动应用于这两个按钮，使其标题以斜体显示，背景颜色为绿色。

当鼠标指针悬停在任一按钮上时，CSS 类 `highlight` 将应用于该按钮，使其标题变为粗体，并且背景颜色变为红色。

最初，运行网页时，你会得到如图 3-4(a) 所示的输出，即两个标题为`隐藏图片`和`显示图片`的按钮，两个标题均为斜体，并且两个按钮的背景颜色为绿色。当悬停在任一按钮上时，该按钮的标题将变为粗体，并且按钮的背景颜色将变为红色（如图 3-4(b) 所示）。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig4_HTML.jpg](img/192218_2_En_3_Fig4_HTML.jpg)

**图 3-4** (a) 标题为“隐藏图片”和“显示图片”的两个按钮具有绿色背景。(b) 悬停时，按钮标题变为粗体，背景颜色变为红色

---

## 3.5 使用鼠标按下和释放事件来显示和隐藏图片

### 问题

在本菜谱中，你将制作一个按钮，当用户按下该按钮时将显示一张图片。当鼠标按钮从图片上释放时，图片将再次变为不可见。

### 解决方案

以下是一个 HTML 文件，将显示文本、一个按钮和一张图片。图片将通过应用 CSS 样式初始隐藏。

**Mouseupdown.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>鼠标按下释放事件</title>
    <link rel="stylesheet" href="mouseupdownstyle.css">
</head>
<body>
    <p>我们经营电子产品</p>
    <button id="show">显示图片</button>
    <img src="electronics.jpg" width="200" height="100">
</body>
</html>
```

在此代码中，你可以看到段落元素被设置为显示文本`我们经营电子产品`。显示一个标题为`显示图片`的按钮，并且该按钮的 ID 设置为 `show`。按钮下方显示一张宽 200 像素、高 100 像素的图片。

为了在加载 HTML 文件时将样式应用于图片，可以按如下方式创建外部样式表：

**Mouseupdownstyle.css**

```css
img {
    display: none;
}
```

`img` 样式中的 `display: none` 样式规则将使图片在程序启动时不可见。

按下按钮时显示图片的 jQuery 代码如下：

**Mouseupdownjq.js**

```
$(document).ready(function() {
    $("button#show").on("mousedown", function() {
        $("img").fadeIn();
    });
    $("button#show").on("mouseup", function() {
        $("img").fadeOut();
    });
});
```

这段 jQuery 代码使用了 `mouseup()`、`fadeOut()` 和 `fadeIn()` 方法，因此我们先来看看这些方法。

## `mouseup()`

当在选定的元素上释放鼠标左键时，会触发 `mouseup` 事件。`mouseup()` 方法执行以下两项任务：

- 触发 `mouseup` 事件。
- 关联一个函数，该函数包含在 `mouseup` 事件发生时需要运行的代码。

**语法：**

以下语法在选定的元素上触发 `mouseup` 事件：

```
$(selector).mouseup()
```

以下语法关联一个函数，该函数包含在 `mouseup` 事件发生时必须执行的代码：

```
$(selector).mouseup(function)
```

其中参数 `function` 是在 `mouseup` 事件发生时调用的函数。

**注意：** `mouseup()` 方法通常与 `mousedown()` 方法一起使用。

## `fadeOut()`

此方法淡出选定的元素，使其透明（即，所选元素的不透明度逐渐改变，使其完全不可见）。

**语法：**

```
$(selector).fadeOut(speed, easing, function)
```

- 参数 `speed` 定义淡出的速度。有效选项包括：
  - `slow`：选定的元素缓慢淡出。
  - `fast`：选定的元素快速淡出。
  - `milliseconds`：选定的元素在指定的毫秒数内淡出。如果不使用 `speed` 参数，默认值为 400 毫秒。
- `easing` 参数表示在不同时间点淡出的速度。此参数的有效值为 `swing` 或 `linear`。`swing` 选项使淡出过程在开始或结束时较慢，在中间较快。`linear` 选项使淡出过程以恒定速度持续进行。默认的 easing 值为 `swing`。
- `function` 参数表示在淡出完成后要执行的函数。

**注意：** `fadeOut` 方法通常与 `fadeIn()` 方法一起使用。

## `fadeIn()`

`fadeIn()` 方法使隐藏的元素可见（即，改变元素的不透明度使其可见）。

**语法：**

```
$(selector).fadeIn(speed, easing, function)
```

- `speed` 参数定义所选元素变为可见的速度。有效选项包括：
  - `slow`：隐藏的元素将缓慢变为可见。
  - `fast`：隐藏的元素将快速变为可见。
  - `milliseconds`：隐藏的元素将在指定的毫秒数内变为可见。
  - `speed` 参数是可选的。如果不使用，默认值为 400 毫秒。
- `easing` 参数定义在隐藏元素变为可见的过程中不同时间点的速度。有效值为：
  - `swing`：在开始或结束时缓慢显示元素，在中间快速显示。
  - `linear`：以恒定速度显示元素。
  - easing 参数的默认值为 `swing`。
- `function` 参数是可选的，用于编写要在 `fadeIn()` 方法完成后执行的代码。

```
$(selector).fadeIn(speed,easing,function)
```

`fadeIn()` 方法通常与 `fadeOut()` 方法一起使用。

## 工作原理

当鼠标按钮按下时，图像将逐渐淡入（即慢慢变得可见），当鼠标按钮松开时，图像将淡出（即图像逐渐变得不可见）。`img` 样式类将自动应用于图像，使其不可见。

运行 HTML 文件后，您会看到如图 3-5(a) 所示的屏幕，其中包含文本“We deal with Electronic Products”和一个名为“Show Image”的按钮。按下按钮后，图像出现，如图 3-5(b) 所示。松开鼠标按钮时，图像再次消失。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig5_HTML.jpg](img/192218_2_En_3_Fig5_HTML.jpg)

**图 3-5** (a) 显示文本和一个名为“Show Image”的按钮。(b) 按下“Show Image”按钮后，图像出现。

## 3.6 制作两个按钮，一个用于隐藏图像，一个用于显示图像

### 问题

您想要创建两个用于单独任务的按钮。一个按钮被点击时使图像不可见，另一个按钮被点击时使图像重新出现。

### 解决方案

以下是包含一个段落元素、一个图像以及两个分别负责隐藏和显示图像任务的按钮的 HTML 文件：

**Showhideimage.html**

```
<!DOCTYPE html>
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
<script src="Showhidejq.js"></script>
</head>
<body>
<p>We deal with Electronics Products</p>
<img src="image.jpg" style="width:200px;height:100px;"><br>
<button id="hide">Hide Image</button>
<button id="show">Show Image</button>
</body>
</html>
```

您可以在代码中看到，使用一个段落元素来显示文本“We Deal with Electronic Products”。之后，显示一个宽 200 像素、高 100 像素的图像。图像下方是两个标题分别为“Hide Image”和“Show Image”的按钮。

使按钮能够隐藏图像并使其重新出现的 jQuery 代码如下：

**Showhidejq.js**

```
$(document).ready(function() {
$("button#hide").on("click", function() {
$("img").fadeOut();
});
$("button#show").on("click", function() {
$("img").fadeIn();
});
});
```

在这段 jQuery 代码中，您使用了方法 `fadeOut()`、`fadeIn()`、`slideDown()`、`off()` 和 `hide()`。在这些方法中，`fadeOut()` 和 `fadeIn()` 方法已在先前的菜谱中介绍过。接下来我们快速了解一下其余的方法。

### `slideDown()`

`slideDown()` 方法使隐藏的元素向下滑动（即逐渐变得可见）。

**语法：**

```
$(selector).slideDown(speed,easing,function)
```

- `speed` 参数决定了元素变得可见的速度。有效选项如下：
  - `slow`：隐藏的元素将逐渐变得可见。
  - `fast`：隐藏的元素将快速变得可见。
  - `milliseconds`：隐藏的元素将在指定的毫秒数内变得可见。
  - `speed` 参数是可选的。如果未指定，默认值为 400 毫秒。
- `easing` 参数定义了在显示元素过程中不同点的速度。有效选项为：
  - `swing`：使隐藏的元素在开始或结束时缓慢可见，在中间时快速可见。
  - `linear`：以恒定速度显示隐藏的元素。
  - `easing` 参数的默认值为 `swing`。
- `function` 参数是可选的，用于编写在隐藏元素完全可见后要执行的代码。

只有使用 jQuery 方法和 CSS 中 `display:none` 属性隐藏的元素，才能通过 `slideDown()` 方法使其可见。

### `off()`

`off()` 方法是 `on()` 方法的反向操作。因此，它会移除使用 `on()` 方法附加到任何元素上的事件处理程序。

**语法：**

- `event` 参数表示需要从所选元素中移除的事件。如果有多个事件，则需要用空格分隔。
- `selector` 参数表示必须从中移除事件的元素。这些是 `on()` 方法中使用的元素。
- `function(event_object)` 参数包含在 off 事件发生时运行的代码。此参数是可选的。
```

*   `map` 参数表示事件和相关函数的键值对，格式为 `(event:function, event:function, ...)`，指示事件发生时执行的相应函数。

```
$(selector).off(event,selector,function(event_object),map)
```

如果事件只需要执行一次，通常使用 `one()` 方法将事件关联到元素。事件执行完毕后会自动被移除。

### `hide()`

顾名思义，`hide()` 方法用于隐藏所选元素。

**语法：**

*   `speed` 参数决定了隐藏元素的速度。有效选项为：
    *   `slow`：逐渐隐藏所选元素。
    *   `fast`：相当快地隐藏所选元素。
    *   `milliseconds`：在指定的毫秒数内隐藏所选元素。默认值为 400 毫秒。
*   `easing` 参数决定了隐藏元素过程中不同点的速度。有效选项为：
    *   `swing`：在开始或结束时缓慢隐藏元素，在中间时快速隐藏。
    *   `linear`：以恒定速度隐藏元素。
    *   `easing` 参数是可选的。如果未使用，其默认值为 `swing`。
*   `function` 参数是一个函数，包含在元素完全隐藏后要执行的代码。它是可选的。

```
$(selector).hide(speed,easing, function)
```

要显示隐藏的元素，通常使用 `show()` 方法。

### 工作原理

当 id 为 `hide` 的按钮被点击时（即标题为 `Hide Image` 的按钮被点击），`fadeOut()` 方法将在图像元素上被调用，使图像逐渐不可见。类似地，当 id 为 `show` 的按钮被点击时（即标题为 `Show Image` 的按钮被点击），`fadeIn()` 方法在图像元素上被调用，使图像缓慢可见。如果用 `hide()` 方法替换 `fadeOut()` 方法，也会发生类似的动作。同样，`fadeIn()` 方法可以被 `slideDown()` 方法替代，后者可以使图像缓慢可见。您还可以修改 jQuery 代码如下：

**Showhidejq.js**

```javascript
$(document).ready(function() {
$("button#hide").on("click", function() {
$("img").hide();
$("button#hide").off("click");
});
$("button#show").on("click", function() {
$("img").slideDown();
$("button#show").off("click");
});
});
```

`hide()` 方法会隐藏所选元素（即，点击 `Hide Image` 按钮后，图像将被隐藏）。使用 `off()` 方法的效果是，在点击事件发生一次后，这些按钮的点击事件将被移除。因此，`Show Image` 和 `Hide Image` 按钮将仅工作一次。

运行 HTML 文件后，您会看到如图 3-6(a) 所示的屏幕。段落元素显示文本 `We deal with Electronics Products`。文本下方是一个图像，图像后面是两个标题分别为 `Hide Image` 和 `Show Image` 的按钮。点击 `Hide Image` 按钮，图像将逐渐消失，如图 3-6(b) 所示。点击 `Show Image` 按钮，图像将重新出现，如图 3-6(a) 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig6_HTML.jpg](img/192218_2_En_3_Fig6_HTML.jpg)

### 图 3-6
(a) 显示了一个段落元素、一张图片以及两个按钮：`Hide Image` 和 `Show Image`。(b) 点击 `Hide Image` 按钮后，图片消失。

## 3.7 使用 `toggleClass` 实现图片的放大与缩小

### 问题描述
你有一个网页图片，希望在按下按钮时放大该图片，再次点击按钮时将其缩小。

### 解决方案
以下是包含图片和缩放按钮的 HTML 文件：

**Zoominoutimage.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>图片放大/缩小</title>
    <link rel="stylesheet" href="Zoominoutstyle.css">
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script src="Zoominoutjq.js"></script>
</head>
<body>
    <p>我们经营电子产品</p>
    <button id="zoom">放大 / 缩小图片</button>
    <img src="product.jpg" alt="产品图片" width="200" height="100">
</body>
</html>
```

在该程序中，文本 `我们经营电子产品` 通过段落元素显示。随后显示一个标题为 `放大 / 缩小图片` 的按钮。该按钮被分配了 id 为 `zoom`，以便在 jQuery 代码中对其进行操作。按钮下方显示了一张宽 200 像素、高 100 像素的图片。我们创建了一个名为 `enlarge` 的 CSS 样式，当应用于某个元素时，会将其宽度和高度均设为 300 像素。以下是 CSS 文件：

**Zoominoutstyle.css**

```css
.enlarge {
    width: 300px;
    height: 300px;
}
```

用于在首次点击按钮时应用 CSS 样式、再次点击时移除该样式的 jQuery 代码如下：

**Zoominoutjq.js**

```javascript
$(document).ready(function() {
    $("button#zoom").on("click", function() {
        $("img").toggleClass('enlarge');
    });
});
```

在上述 jQuery 代码中使用了 `toggleClass()` 方法，下面我们来了解它。

### `toggleClass( )`
顾名思义，该方法会在所选元素上尚未应用该类时进行添加；如果已应用，则将其移除。

**语法：**
- `class` 表示要添加或移除的类名。如果使用多个类，则需用空格分隔。
- `function(location, class)` 是一个函数，返回一个或多个要添加或移除的类名。该参数为可选。
- `location` 返回元素的下标或位置。
- `class` 返回所选元素的类名。
- `switch` 参数是一个布尔值，设为 `true` 表示需要添加类，设为 `false` 表示需要移除类。该参数为可选。

```
$(selector).toggleClass(class, function(location, class), switch)
```

## 3.7

### 工作原理
当点击 id 为 `zoom` 的按钮（即点击**放大 / 缩小图片**按钮）时，通过 `toggleClass()` 方法，CSS 样式 `enlarge` 会被应用于图片，使其尺寸放大至宽 300 像素、高 300 像素。当用户再次点击**放大 / 缩小图片**按钮时，`toggleClass()` 方法会从图片上移除 CSS 样式 `enlarge`，使其恢复为原始尺寸（宽 200 像素、高 100 像素）。

运行该 HTML 文件后，会显示文本消息**我们经营电子产品**。文本下方会显示一个标题为**放大 / 缩小图片**的按钮，随后是一张宽 200 像素、高 100 像素的图片（见图 3-7(a)）。点击**放大 / 缩小图片**按钮后，图片会被放大（即扩大）至宽 300 像素、高 300 像素（见图 3-7(b)）。再次点击**放大 / 缩小图片**按钮，图片将恢复至原始尺寸。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig7_HTML.jpg](img/192218_2_En_3_Fig7_HTML.jpg)

**图 3-7** (a) 显示了一条文本消息、一个**放大 / 缩小图片**按钮以及一张图片。(b) 点击**放大 / 缩小图片**按钮后，图片被放大。

---

## 3.8 避免事件冒泡

### 问题描述
当事件触发于嵌套在其他元素内部的元素上时，事件不仅会在该元素上触发，还会在其所有父级元素上触发（即事件会一直向上冒泡到 DOM 树顶层）。你希望在嵌套元素上发生事件时避免事件冒泡。

### 解决方案
以下 HTML 文件包含了一些相互嵌套的元素：

**Eventbublling.html**

```html
<!DOCTYPE html>
<html>
<head>
    <title>事件冒泡示例</title>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script src="Eventbubblingjq.js"></script>
</head>
<body>
    <div>
        <h1>欢迎访问我们的网站</h1>
        <ul>
            <li>相机</li>
            <li>手机</li>
            <li>笔记本电脑</li>
        </ul>
        <p>我们经营电子产品，如手机、笔记本电脑、洗衣机</p>
    </div>
</body>
</html>
```

你可以看到，此代码中设置了一个 `<div>` 元素来显示文本**欢迎访问我们的网站**。在 `<div>` 元素内部，定义了一个无序列表元素，其中包含三个列表项：`相机`、`手机` 和 `笔记本电脑`。在无序列表下方，`<div>` 元素内有一个 `<p>` 元素，而 `<p>` 元素内又包含一个 `<strong>` 元素。每个元素都设置了要显示的特定文本。以下 jQuery 代码会导致事件冒泡：

**Eventbubblingjq.js**

```javascript
$(document).ready(function() {
    $('div').click(function(event) {
        alert('<div> 元素被点击');
    });
    $('ul').click(function(event) {
        alert('<ul> 元素被点击');
    });
    $('p').click(function(event) {
        alert('<p> 元素被点击');
    });
    $('strong').click(function(event) {
        alert('<strong> 元素被点击');
    });
});
```

### 工作原理
当用户点击 `<div>` 元素时，会弹出一个显示**<div> 元素被点击**消息的对话框。由于 `<div>` 元素是所有元素的父级，因此不会发生事件传播。

当用户点击 `<ul>` 元素时，会弹出一个显示**<ul> 元素被点击**消息的对话框。由于 `<ul>` 元素嵌套在 `<div>` 元素内部，点击事件会向上传播到父元素（即 `<div>` 元素）；因此，还会再弹出一个显示**<div> 元素被点击**消息的对话框。

当用户点击 `<p>` 元素时，会弹出一个显示**<p> 元素被点击**消息的对话框。同样，`<p>` 元素嵌套在 `<div>` 元素内部，所以点击事件也会传播到 `<div>` 元素；因此，还会再弹出一个显示**<div> 元素被点击**消息的对话框。

当用户点击 `<strong>` 元素时，会弹出一个显示**<strong> 元素被点击**消息的对话框（见图 3-8(a)）。由于 `<strong>` 元素嵌套在 `<p>` 元素中，而 `<p>` 元素又嵌套在 `<div>` 元素中，点击事件会同时传播到 `<p>` 和 `<div>` 元素。因此，还会依次弹出两个对话框，分别显示**<p> 元素被点击**和**<div> 元素被点击**消息（见图 3-8(b)）。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig8_HTML.jpg](img/192218_2_En_3_Fig8_HTML.jpg)

**图 3-8** (a) 提示 `<strong>` 元素被点击的警告对话框。(b) 由于事件传播，依次出现了两个警告对话框，分别显示消息“`<p>` 元素被点击”和“`<div>` 元素被点击”。

要阻止事件冒泡，需要调用 `stopPropagation()` 方法。因此，将 jQuery 代码修改如下。可以看到，添加了 `event.stopPropagation()` 语句（以粗体标记）。

```javascript
$(document).ready(function() {
    $('div').click(function(event) {
        alert('<div> 元素被点击');
    });
    $('ul').click(function(event) {
        event.stopPropagation();
        alert('<ul> 元素被点击');
    });
    $('p').click(function(event) {
        event.stopPropagation();
        alert('<p> 元素被点击');
    });
    $('strong').click(function(event) {
        event.stopPropagation();
        alert('<strong> 元素被点击');
    });
});
```

此 jQuery 代码中使用了 `stopPropagation()` 方法，因此我们先对其进行简要了解。

### `stopPropagation()`
顾名思义，`stopPropagation()` 方法用于阻止事件向父元素冒泡（即，事件将仅发生在选中的元素上，而不会在选中元素所嵌套的父元素上发生）。

**语法：**

```
event.stopPropagation()
```

在这段 jQuery 代码中，当用户点击任何元素时，分配给该事件的任务会被执行。但是，通过在事件处理程序中使用 `event.stopPropagation()` 方法，事件将仅发生在选中的元素上，而不会传播到其父元素。

## 3.9 识别按下、按住或释放的按键

### 问题
你有一个输入框，并且想知道其中哪个键被按下，哪个键被按住，以及哪个键被释放。

### 解决方案
用于显示输入框并定义段落元素以显示哪个键被按下、按住或释放的 HTML 文件如下：

**Keypressdown.html**

```
We deal with Electronics Products

Product to search:
```

你可以在这段代码中看到，使用了一个段落元素来显示文本 `We deal with Electronics Products`。提示用户通过输入框输入要搜索的产品。在输入框下方定义了三个段落元素，其 ID 分别为 `kdown`、`kpress` 和 `kup`。正是通过这些段落元素，你可以显示输入框中哪个键被按下、按住或释放。

## 处理键盘事件

以下是处理 `keydown`、`keypress` 和 `keyup` 事件，并通过各自的段落元素显示相应事件代码的 jQuery 代码：

**Keypressdownjq.js**

```javascript
$(document).ready(function() {
    $("input").on("keydown", function(event) {
        $('p#kdown').text('Key down is '+ event.keyCode);
        //$('p#kdown').text('Key down is '+String.fromCharCode(event.keyCode));
    });
    $("input").on("keypress", function(event) {
        $('p#kpress').text('Key pressed is '+event.keyCode);
    });
    $("input").on("keyup", function(event) {
        $('p#kup').text('Key up is '+ event.keyCode);
    });
});
```

**注意：** 上述代码中被注释掉的语句用于类型转换（即，将整数格式的键码转换为字符串格式）。

上述 jQuery 代码使用了 `keydown()`、`keypress()` 和 `keyup()` 方法，下面我们先来看一下这些方法。

### `keydown()`

按下某个键时，会触发 `keydown()` 事件。

**语法：**

```javascript
$(selector).keydown()
```

`keydown` 事件将在选中的元素上触发。

```javascript
$(selector).keydown(function)
```

当 `keydown` 事件发生时，执行该函数。

### `keypress()`

该方法表示键被按住。

**语法：**

```javascript
$(selector).keypress()
```

以上语法为选中的元素触发 `keypress` 事件。

```javascript
$(selector).keypress(function)
```

其中，函数在 `keypress` 事件发生时执行。虽然 `keypress` 事件看起来与 `keydown` 事件相似，但 `keypress` 事件并非对所有键都会触发。它不会对 Alt、Ctrl、Shift、Esc 等键触发。

### `keyup()`

该方法表示键被释放。

**语法：**

```javascript
$(selector).keyup()
```

通过上述语法，`keyup` 事件会在选中的元素上触发。

```javascript
$(selector).keyup(function)
```

其中，函数在 `keyup` 事件发生时执行。

### 工作原理

当输入框中发生 `keydown` 事件时，按下的键的 Unicode 值会被赋值给 `keyCode` 或 `charCode` 属性。`charCode` 是一个数字，代表所按键的 ASCII 字符。`a` 和 `A` 的 ASCII 字符不同，而 `keyCode` 是一个键盘码，对于大写和小写字母是相同的。

按下的键的 Unicode 值通过 ID 为 `kdown` 的 `<p>` 元素显示。所按键的 ASCII 字符通过 ID 为 `kpress` 的 `<p>` 元素显示。当按下的键被释放时，释放的键的 Unicode 值会通过 ID 为 `kup` 的 `<p>` 元素显示。

在输入框中按下例如 `a` 键时，`a` 的键码会通过 `keydown()` 事件显示，其 ASCII 值会通过 `keypress()` 事件显示，而释放 `a` 时，其键码会通过 `keyup()` 事件显示，如图 3-9(a) 所示。

按下 Shift 键时，`keypress()` 事件不会触发，Shift 键的 `keyCode` 会通过 `keydown()` 事件显示，并在 Shift 键释放时通过 `keyup()` 事件显示（见图 3-9(b)）。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig9_HTML.jpg](img/192218_2_En_3_Fig9_HTML.jpg)

**图 3-9** (a) 显示了字符 a 的键码和 ASCII 值。 (b) 显示了 Shift 键的键码。

## 3.10 为图像应用淡入淡出效果

### 问题

你有一张图片，希望实现以下效果：当鼠标指针悬停在一个按钮上时，图片淡出，并被其放大版本（在原位置）取代；当鼠标指针移开按钮时，放大版本淡出，恢复为原始尺寸的图片。

### 解决方案

考虑以下包含一张图片和一个按钮的 HTML 文件：

**fadingeffect.html**

```html
<p>We deal with Electronics Products</p>
<button id="fade">Fade In / Out Image</button>
<img id="pic1" src="..." width="200" height="100">
```

你可以在这个文件中看到，通过一个段落元素显示了一条消息 `We deal with Electronics Products`。显示了一个标题为 `Fade In / Out Image` 的按钮。为了通过 jQuery 代码访问它，为按钮分配了 ID `fade`。按钮下方是一张宽度为 200px、高度为 100px 的图片。该图片被分配了 ID `pic1`。一个名为 `enlarge` 的 CSS 样式将元素的宽度设置为 300px，高度设置为 300px。CSS 样式表文件如下所示：

**Fadingeffectstyle.css**

```css
.enlarge{
    width: 300px;
    height: 300px;
}
```

用于在鼠标悬停按钮时应用图片淡出效果，用其放大版本替换图片，并在鼠标移开按钮时再次淡出放大版本，恢复原始尺寸图片的 jQuery 代码如下：

**Fadingeffectjq.js**

```javascript
$(document).ready(function() {
    $("button#fade").hover( function() {
        $("img#pic1").fadeTo('slow',0,"linear");
        $("img#pic1").addClass("enlarge").fadeTo('fast',1, "swing");
    }, function() {
        $("img#pic1").removeClass("enlarge").fadeTo('slow',0, "linear");
        $("img#pic1").fadeTo('slow',1);
    });
});
```

这段 jQuery 代码中使用了 `fadeTo()` 方法，所以让我们先快速看一下这个方法。

### `fadeTo()`

`fadeTo()` 方法逐渐将选中元素的不透明度改变到指定的淡入淡出效果。

**语法：**

```javascript
$(selector).fadeTo(speed,opacity,easing,function)
```

- `speed` 参数决定了淡入淡出效果的速度。其值可以是 `slow` 或 `fast`。
- `opacity` 参数指定要淡入淡出的不透明度。它是一个介于 0.00 和 1.00 之间的数字，其中 0.00 将使元素完全淡出（不可见），1.00 将使元素淡入（完全可见）。
- `easing` 参数指定了元素在动画不同点的速度。其取值可以为 `swing` 或 `linear`。`swing` 值使动画在开始或结束时较慢，在中间较快。`linear` 值使动画以恒定速度运动。默认值为 `swing`。
- `function` 参数包含在 `fadeTo()` 方法完成后执行的代码。此为可选参数。

### 工作原理

当用户将鼠标悬停在按钮上时，原始图像将逐渐淡出（即变得不可见）。在图像变为不可见后，立即将其变为可见，并对其应用 CSS 样式`enlarge`，将图像尺寸增加到 300 像素宽、300 像素高。

当鼠标离开按钮时，CSS 样式类`enlarge`将从图像上移除，使其恢复原始尺寸并逐渐淡出。在图像变为不可见后，立即再次使其可见。

起初，图像将以其原始尺寸显示，如图 3-10(a)所示。当用户将鼠标悬停在按钮上时，原始图像将逐渐淡出，然后尺寸放大并逐渐变为可见（见图 3-10(b)）。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig10_HTML.jpg](img/192218_2_En_3_Fig10_HTML.jpg)

**图 3-10** (a) 图像以其原始尺寸显示。(b) 悬停在按钮上时，放大的图像缓慢出现

## 3.11 对图像应用动画

### 问题

你有一张图像，希望它在点击按钮时产生动画效果。即希望点击按钮时，图像向右移动。同时，在移动过程中，图像尺寸逐渐变大。

### 解决方案

考虑以下包含一个按钮和一张图像的 HTML 文件：

**Animation1.html**

```html
<p>We deal with Electronics Products</p>
<button id="anim">Animate Image</button>
<img id="pic1" src="..." width="200" height="100">
```

在此代码中，使用段落元素显示了消息`We deal with Electronics Products`。文本下方显示了一个标题为`Animate Image`的按钮。为了在 jQuery 代码中访问该按钮，为其分配了一个`id="anim"`。按钮下方显示了一张 200 像素宽、100 像素高的图像。

用于以动画效果放大图像尺寸的 jQuery 代码如下所示：

**Animation1jq.js**

```javascript
$(document).ready(function() {
    $("button#anim").click( function() {
        $("img#pic1").animate({width: '400px',height: '500px'}, 'slow');
    });
});
```

在此 jQuery 代码中，使用了`animate()`方法，下面先了解该方法。

### `animate()`

`animate()`方法用于创建自定义动画。

**语法：**

- `style`参数定义了要动画化的 CSS 属性。
- `speed`参数指定了动画的持续时间，其有效值为`slow`、`fast`或以毫秒为单位的值。此为可选参数。
- `easing`参数指定了动画期间元素的速度。有效值为`swing`和`linear`。`swing`值使元素在开始和结束时移动较慢，在中间较快。`linear`值使元素以恒定速度移动。
- `function`参数表示动画完成后要执行的函数。此为可选参数。

```javascript
$(selector).animate({style},speed, easing, function);
```

### 工作原理

点击按钮时，图像将缓慢动画化为 400 像素宽、500 像素高。运行 HTML 文件后，您将得到如图 3-11(a)所示的输出。显示了一条文本消息、一个按钮和一张图像。点击按钮后，图像将缓慢增大尺寸（见图 3-11(b)）。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig11_HTML.jpg](img/192218_2_En_3_Fig11_HTML.jpg)

**图 3-11** (a) 显示了一条文本消息、一个按钮和一张图像。(b) 点击按钮后，图像尺寸将缓慢增大

要在 HTML 文件加载时自动将 CSS 样式应用于图像，请创建一个名为`Animation1style.css`的文件，包含以下代码：

**Animation1style.css**

```css
.pic{
    position: absolute;
    width: 150px;
    height: 100px;
}
```

图像的`position`属性设置为`absolute`，以便图像将相对于其最近的已定位祖先元素进行定位。由于图像没有祖先元素，因此图像将相对于网页边界进行定位。此外，图像的宽度和高度初始分别设置为 150 像素和 100 像素。

要将上述 CSS 样式表文件包含到 HTML 文件中，请在`<head>`部分添加以下语句：

```html
<link ref="stylesheet" type="text/css" href="Animation1style.css">
```

要使图像从其当前位置向右动画化，请将 jQuery 代码修改如下：

**Animation1jq.js**

```javascript
$(document).ready(function() {
    $("button#anim").click( function() {
        $("img#pic1").animate({ left: '350px'}, 'slow');
    });
});
```

在此 jQuery 代码中，当点击`Animate Image`按钮时，图像将缓慢向右动画化。图像将从其当前位置向右移动，并在距离左边缘 350 像素处停止。

起初，HTML 页面将如图 3-12(a)所示。点击按钮后，图像将缓慢向右动画化，并在距离网页左边缘 350 像素处停止（见图 3-12(b)）。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig12_HTML.jpg](img/192218_2_En_3_Fig12_HTML.jpg)

**图 3-12** (a) 显示了一条文本消息、一个 Animate Image 按钮和一张图像。(b) 点击 Animate Image 按钮后，图像向右动画化

## 3.12 自动触发事件

### 问题

你有一个包含两个按钮（分别显示`Bold`和`Italic`）的网页，希望点击事件能自动触发在任一按钮上。

### 解决方案

在此方法中，有两个按钮，您希望自动触发一个事件。让我们定义一个 HTML 文件，其中包含您要创建的按钮文本`Bold`和`Italic`：

**triggerautomatically.html**

```html
<span class="bold buttons">Bold</span>
<span class="italic buttons">Italic</span>
```

在外部样式表`stylebuttons.css`中，编写 CSS 类`buttons`来为文本提供按钮形状：

**stylebuttons.css**

```css
.buttons{
    width: 100px;
    float: left;
    text-align: center;
    margin: 5px;
    border: 2px solid;
    font-weight: bold;
}
```

让我们编写 jQuery 代码以使事件自动发生（即由脚本触发，而非由用户触发）。您可能需要某些事件自动发生，例如按钮的自动点击或表单的自动提交。jQuery 提供的用于触发事件的方法是`trigger()`。使点击事件自动触发在`Italic`按钮上。实现此目的的 jQuery 代码如下：

**triggerautojq.js**

```javascript
$(document).ready(function() {
    $('.buttons').bind('click', function(){
        alert('You have clicked the ' +$(this).text()+' button');
    });
    $('.italic').trigger('click');
});
```

### 工作原理

在 HTML 文件中，语句`<span class="bold buttons">Bold</span>`和`<span class="italic buttons">Italic</span>`分别表示两个按钮。当文档就绪时，会为所有具有`class="buttons"`的元素绑定一个点击事件，该事件会弹出一个包含被点击按钮文本的警告框。紧接着，通过`$('.italic').trigger('click');`语句，代码会自动触发`class="italic"`元素（即`Italic`按钮）的点击事件。因此，页面加载后，`Italic`按钮的点击事件会立即自动触发，弹出一个警告框。

这段代码在类名为`bold`和`buttons`的`span`元素中定义了文本`Bold`。其中，类名`bold`用于将 jQuery 代码应用到`span`元素上，而类名`buttons`则用于应用样式表中定义的 CSS 类`buttons`所指定的样式。

类似地，第二条语句在类名为`italic`和`buttons`的`span`元素中定义了文本`Italic`。`italic`类用于应用 jQuery 代码，`buttons`类用于应用 CSS 类。在 jQuery 代码中，使用`trigger()`方法触发一个事件。下面我们来简要介绍这个方法。

### `trigger()`

该方法会调用指定事件类型（作为参数传入该方法的）的事件处理程序。

**语法：**

```javascript
trigger(eventType)
```

其中，`eventType` 是一个字符串，用于指定事件的类型（例如，是点击、双击、聚焦等）。该方法返回一个 jQuery 对象。当你触发事件时，相应事件处理程序中的代码将会被执行。因此，在任何元素上使用 `trigger()` 方法之前，你需要确认该元素已定义了事件处理程序。

在 jQuery 代码中，你可以看到点击事件被绑定到了 `buttons` 类的元素上（即，同时绑定到了 `Bold` 和 `Italic` 按钮）。此外，还为它们定义了内联函数形式的事件处理程序。之后，以下语句：

```javascript
$('.italic').trigger('click');
```

会在 `Italic` 按钮上触发点击事件，从而调用其事件处理程序。该事件处理程序会显示一个提示消息，表明该按钮被点击了。这种情况会在没有点击 `Italic` 按钮时发生，也会在它被点击时发生，如图 3-13 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig13_HTML.jpg](img/192218_2_En_3_Fig13_HTML.jpg)

**图 3-13** 自动触发 Italic 按钮点击事件时显示的警告消息

---

## 3.13 在按钮被点击一次后禁用它

### 问题
有时你希望事件只触发一次，或者在满足特定条件时禁用该事件。例如，你可能希望在“提交”按钮被点击一次后就禁用它。

### 解决方案
在本例中，有两个按钮，你想让按钮在被点击一次后就被禁用。以下是一个 HTML 文件，其中包含了你想要创建的按钮的文本 `Bold` 和 `Italic`：

`disablingbutton.html`

```html
Bold

Italic
```

在本例中，你将使用与范例 3-12 中相同的名为 `stylebuttons.css` 的外部样式表。该样式表包含 CSS 类 `buttons`，用于赋予文本按钮的形状。

我们来编写 jQuery 代码，以在事件处理程序被点击一次后禁用它：

`disablingbuttonjq.js`

```javascript
$(document).ready(function() {

$('.buttons').bind('click', function(){

alert('您已点击了 ' +$(this).text()+' 按钮');

$('.buttons').unbind('click');

});

});
```

### 工作原理
jQuery 提供了 `unbind()` 方法，用于从指定元素中移除事件类型。jQuery 还支持带命名空间的事件，这允许你触发或取消绑定已绑定的特定处理程序组，而无需直接引用它们。

`unbind()` 方法会从指定元素中移除先前附加的事件处理程序：

### 语法：
- `eventType` 指的是不同的事件，比如点击、双击等。所有附加到指定 `eventType` 上的事件处理程序都将被停止执行。
- `handler` 是要移除的事件处理程序；它必须与传递给 `bind()` 的处理程序相同。
- 如果你不传入任何参数，则所有事件都将被移除。

```javascript
unbind(eventType, handler)

unbind(eventType)

unbind()
```

在 jQuery 代码中，你可以看到点击事件被绑定到了按钮上。点击任一按钮都会显示一个警告消息，其中包含所选按钮的文本。因此，如果你点击 `Bold` 按钮，你将得到如图 3-14 所示的输出。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig14_HTML.jpg](img/192218_2_En_3_Fig14_HTML.jpg)

**图 3-14** 点击 Bold 按钮时显示的警告消息

但是，在此之后，以下语句：

```javascript
$('.buttons').unbind('click');
```

会取消绑定点击事件的事件处理程序（内联函数），因此点击任何按钮都不会显示任何消息。

---

## 3.14 查找鼠标按键按下时的屏幕坐标

### 问题
你的网页上有一张图片，你希望在图片上按下鼠标按键的位置显示屏幕坐标。

### 解决方案
让我们创建一个 HTML 文件，其中包含一张图片和一个空的段落元素，如下所示：

`mousecoordinate.html`

这个空的段落元素将用于显示屏幕坐标。

现在编写 jQuery 代码，将 `mousedown` 事件附加到图片上，以感应是否在图片的任意部分按下了鼠标按键。代码如下所示：

`mousecoordinatejq.js`

```javascript
$(document).ready(function() {

$('img').mousedown(function(event){

$('p').text('鼠标在水平坐标: '+event.screenX+' 和垂直坐标: '+event.screenY+' 处被点击');

});

});
```

### 工作原理
在本例中，你使用了事件对象的属性。事件对象是当事件发生时由 JavaScript 自动发送给事件处理函数的对象。事件对象有多个属性。在本解决方案中你将要用到的两个属性如下：

- `screenX` 指定事件发生位置相对于屏幕原点的水平坐标。
- `screenY` 指定事件发生位置相对于屏幕原点的垂直坐标。

在 `mousedown` 事件的事件处理函数中，你将代码编写为以段落元素文本的形式显示事件对象的 `screenX` 和 `screenY` 属性的值。执行 jQuery 代码后，你将得到如图 3-15 所示的输出。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig15_HTML.jpg](img/192218_2_En_3_Fig15_HTML.jpg)

**图 3-15** 显示鼠标在图片上点击位置屏幕坐标的位置

---

## 3.15 动态高亮显示文本

### 问题
你的网页上有一段文本和一个按钮，你想要在鼠标移到按钮上方时高亮显示该文本（通过改变其背景色和前景色）。

### 解决方案
以下是一个 HTML 文件，其中包含一个 span 元素（类名为 `buttons`）中的文本 `Highlight` 和一段段落文本：

`highlighttextdyn.html`

```html
Highlight

Styles make the formatting job much easier and more efficient. To give an attractive look to web sites, styles are heavily used. A person must have a good knowledge of HTML and CSS

and a bit of JavaScript.
```

对于文本 `Highlight`，将应用样式表 `stylebuttons.css` 中定义的按钮样式规则 `buttons`，使其呈现按钮形状。使用你在范例 3-12 中使用的同一个样式表 `stylebuttons.css`。

为了动态地将样式应用到文本上（当鼠标移到文本上方时），编写以下 jQuery 代码：

`highlighttextdynjq.js`

```javascript
$(document).ready(function() {

$('.buttons').mouseover(function(){

$('p').css({

'background-color':'cyan',

'font-weight':'bold',

'color':'blue'

});

});

});
```

### 工作原理

本教程中，你将学习一种技术：通过覆盖样式表中定义的样式属性，直接将 CSS 属性应用于指定元素。jQuery 提供了一种名为 `css()` 的方法，用于直接将 CSS 属性应用于 HTML。该方法会直接将 CSS 属性设置到指定元素上，并覆盖样式表中定义的样式（如果有的话）。这使得你能够更好地控制单个元素以及元素集合的样式应用。

```javascript
.css(property, value)
```

这里的 `property` 是你想要设置的 CSS 属性名称，`value` 可以是你要分配给该属性的属性值，也可以是一个返回要设置的属性值的函数。下面是一个示例：

```javascript
$('p').css('color':'blue');
```

该代码将段落文本的颜色设置为蓝色。以下代码使用了一个函数，该函数返回 `img` 元素的高度并增加 30 像素；也就是说，它会使 `img` 元素的高度增加 30px：

```javascript
$('img').css('height',function(){ return $(this).height()+30;});
```

此方案的输出将显示按钮和段落文本，如图 3-16 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig16_HTML.jpg](img/192218_2_En_3_Fig16_HTML.jpg)

图 3-16 按钮和段落文本

你可以在 jQuery 代码中看到，`css()`定义了多个属性，比如`background-color`属性用于将段落文本的背景色设置为青色，`font-weight`用于使文本以粗体显示，以及`color`用于将段落文本的前景色更改为蓝色。当鼠标移动到按钮上时，`css()`方法中的属性将应用于段落文本，显示效果可能如图 3-17 所示（虽然这是黑白图，但你能理解大致效果）。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig17_HTML.jpg](img/192218_2_En_3_Fig17_HTML.jpg)

图 3-17 当鼠标移动到按钮上时，段落文本高亮显示

## 3.16 通过鼠标移动使图像变亮或模糊

### 问题

假设你的网页上显示了一个图像和一个按钮。图像最初是模糊的。你希望实现：当鼠标移动到按钮上时，图像变亮；当鼠标移开按钮时，图像重新变模糊。此外，当单击按钮时，你还希望增加图像的宽度和高度。

### 解决方案

以下是一个显示按钮和图像的 HTML 文件：

`brightblurr.html`

```html
<span class="buttons">Bright Image</span>
<img src="image.jpg" alt="Image">
```

文本`Bright Image`被包含在类为`buttons`的`span`元素中，以便外部样式表`stylebuttons.css`中定义的`buttons`样式规则应用于该文本，使其呈现按钮形状。本教程中，请使用来自教程 3-12 的样式表文件。用于对图像应用效果的 jQuery 代码如下：

`brightblurjq.js`

```javascript
$(document).ready(function() {
    $('img').css('opacity',0.4);
    $("span#bright").on("mouseenter", function() {
        $('img').css('opacity',1.0);
    }).on("mouseleave", function() {
        $('img').css('opacity',0.4);
    });
    $("span#bright").on("mousedown", function(event) {
        $('img').css('width',function(){ return $(this).width()+50;});
        $('img').css('height',function(){ return $(this).height()+30;});
    });
});
```

### 工作原理

在此方案中，你将使用 CSS 的`opacity`属性。`opacity`属性的取值范围是 0（透明）到 1（不透明），或 0%到 100%。

让我们逐行分析代码：

```javascript
$('img').css('opacity',0.4);
```

这行代码在初始时以及鼠标移开按钮时使图像模糊。

```javascript
$('img').css('opacity',1.0);
```

这行代码在鼠标悬停在`Bright Image`按钮上时使图像变亮（不透明）。

```javascript
$('img').css('width',function(){ return $(this).width()+50;});
```

这行代码在鼠标按下`Bright Image`按钮时使图像宽度增加 50px。

```javascript
$('img').css('height',function(){ return $(this).height()+30;});
```

这行代码在鼠标按下`Bright Image`按钮时使图像高度增加 30px。

当鼠标远离`Bright Image`按钮时，图像最初显示为模糊，如图 3-18 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig18_HTML.jpg](img/192218_2_En_3_Fig18_HTML.jpg)

图 3-18 当鼠标远离按钮时，显示按钮和模糊图像

当鼠标指针移至`Bright Image`按钮上时，图像变亮（即不透明），如图 3-19 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig19_HTML.jpg](img/192218_2_En_3_Fig19_HTML.jpg)

图 3-19 当鼠标移至 Bright Image 按钮上时，图像变亮（不透明）

当在`Bright Image`按钮上按下鼠标按钮时，图像的宽度和高度分别增加 50 像素和 30 像素，如图 3-20 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig20_HTML.jpg](img/192218_2_En_3_Fig20_HTML.jpg)

图 3-20 点击 Bright Image 按钮时，图像的高度和宽度增加

## 3.17 创建基于图像的翻转效果

### 问题

你想要创建一个基于图像的翻转效果。图像翻转效果是指当鼠标移动到图像上时改变形状，并指向某个网站的超链接。如果图像被单击一次，也会改变，表示它已被访问过。

### 解决方案

创建一个包含超链接元素的 HTML 文件：

`rollover.html`

在样式表中，编写名为`link`、`hover`和`active`的样式规则。样式表还需要一个名为`img`的类型选择器，其属性将自动应用于`img`元素，无需使用 jQuery 代码。样式表文件可能如下所示：

`stylesrollover.css`

```css
.link{
    display:block;
    width:170px;
    height:55px;
    background-image:url(btn1.png);
    background-repeat:no-repeat;
    background-position: top left;
}
.hover{
    display:block;
    width:220px;
    height:100px;
    background-image:url(btn2.png);
    background-repeat:no-repeat;
    background-position: top left;
}
.active{
    display:block;
    width:170px;
    height:55px;
    background-image:url(btn3.png);
    background-repeat:no-repeat;
    background-position: top left;
}
img{
    border:0;
}
```

将样式表中定义的样式规则应用于类为`roll`的空`span`元素的 jQuery 代码如下：

`rolloverjq.js`

```javascript
$(document).ready(function() {
    $('.roll').addClass('link');
    $('.roll').hover(
        function(){
            $(this).addClass('hover');
        },
        function(){
            $(this).removeClass('hover');
        }
    );
    $('.roll').click(function(event){
        $(this).addClass('active');
        event.preventDefault();
    });
});
```

### 工作原理

前面的 HTML 文件包含一个类为`roll`的`span`元素，该元素将通过样式规则和 jQuery 代码填充图像。在本解决方案中，你将使用三张图片：`btn1.png`、`btn2.png`和`btn3.png`，如图 3-21 至 3-23 所示。

在样式表中，样式规则`link`包含了网页加载时应用于图片的属性。它分别为图片指定了 170 像素和 55 像素的宽度和高度。同时，背景中加载了`btn1.png`图片，并将`background-repeat`属性的值设为`no-repeat`，以避免图片重复，使其仅出现一次。

由于你希望当鼠标指针移过时按钮变大，`hover`样式规则包含了第二张图片：`btn2.png`（如图 3-21 所示）。该样式规则中的其他属性与`link`样式规则相同。第三条样式规则指定了链接被访问过一次后的图片，因此使用的是名为`btn3.png`的图片。`btn1.png`和`btn3.png`这两张图片之间的唯一变化在于按钮文本的颜色。`btn3.png`中按钮文本的颜色被设置为栗色，以表示其链接已被访问。样式表还包含一个类型选择器`img`，它有一个属性`border`，其值设为零，以移除将要显示的三张图片的边框。

在 jQuery 代码中，语句

```
$('.roll').addClass('link');
```

会将`link`样式规则应用于`span`元素，使`btn1.bmp`中的图片显示在屏幕上。

语句

```
$('.roll').hover(
    function(){
        $(this).addClass('hover');
    },
    function(){
        $(this).removeClass('hover');
    }
);
```

为`span`元素添加了`hover`事件，并附有两个内联函数。第一个函数将样式规则`hover`应用于`span`元素（当鼠标指针移过图片时），使`btn2.png`（放大后的图片）出现在`btn1.png`的位置。`btn1.png`图片将被`btn2.png`图片隐藏，因为图片的位置通过`background-position`属性设置为左上角。第二个内联函数（当鼠标指针移离图片时应用）会移除图片上的样式规则`hover`，使其恢复原样（即与`btn1.png`相同）。

语句

```
$(this).addClass('active');
```

将`active`样式规则中定义的属性应用于图片，设置背景图片`btn3.png`显示。这张图片将按钮文本设置为栗色，使其看起来与初始图片不同，以表示该链接已被访问。

语句

```
event.preventDefault();
```

阻止浏览器导航到超链接网站。也就是说，它使超链接忽略其默认操作（即导航到链接的网站）。因此，即使点击图片后，你仍停留在同一网页上。初始时，图片可能如图 3-21 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig21_HTML.jpg](img/192218_2_En_3_Fig21_HTML.jpg)

**图 3-21** 默认状态下出现的按钮

当鼠标指针移过图片时，图片会放大，如图 3-22 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig22_HTML.jpg](img/192218_2_En_3_Fig22_HTML.jpg)

**图 3-22** 鼠标移过时按钮处于放大状态

如果你点击图片链接，图片会发生改变，如图 3-23 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig23_HTML.jpg](img/192218_2_En_3_Fig23_HTML.jpg)

**图 3-23** 按钮文本颜色在激活状态（被点击时）发生变化

## 3.18 响应事件添加和移除文本

### 问题

你的网页上有两个按钮，文本分别是“添加”和“移除”。你希望当用户选择“添加”按钮时，向网页中添加特定文本；当用户选择“移除”按钮时，移除已添加的文本。

### 解决方案

首先创建一个 HTML 文件，其中包含文本“添加”和“移除”，它们被包裹在类为`buttons`的`span`元素中，以便可以应用样式表中定义的类选择器`buttons`：

**addingremovingtext.html**

```
<span class="buttons">
    <button class="add">添加</button>
    <button class="remove">移除</button>
</span>
```

使用食谱 3-12 中的样式表`stylebuttons.css`。以下是 jQuery 代码，用于为两个按钮添加点击事件及其内联函数，以实现文本的添加和移除：

**addingremovingjq.js**

```
$(document).ready(function() {
    $('.add').on("mousedown", function() {
        $('div').prepend('<p>样式使得格式化工作更加轻松高效。为了给网站一个吸引人的外观，样式被广泛使用。一个人必须对 HTML 和 CSS 有很好的了解，并掌握一点 JavaScript。</p>');
    });
    $('.remove').on("mousedown", function() {
        $('p').remove();
    });
});
```

### 工作原理

你可以看到 HTML 文件中有一个空的`div`元素。当点击“添加”按钮时，你向这个`div`元素中添加一个段落元素（其中包含一些文本）。当点击“移除”按钮时，新添加的段落元素将被从`div`元素中移除。为了添加段落，你使用了`prepend()`方法。为了移除段落元素，你使用了`remove()`方法。`remove()`方法会从 DOM 中移除选定的元素集，并返回一个 jQuery 对象。它还会移除所有事件处理器和内部缓存的数据。使用此方法时无需传递任何参数。

在 jQuery 代码中，语句

```
$('div').prepend('<p>样式...</p>');
```

会在点击“添加”按钮时，将段落元素添加到`div`元素的开头；而语句

```
$('p').remove();
```

会访问 HTML 文件中的段落元素并将其移除。由于 HTML 文件中只有一个段落元素（通过“添加”按钮添加），因此在点击“移除”按钮时它将被移除。

执行 jQuery 代码后，你最初会看到显示“添加”和“移除”文本的两个按钮，如图 3-24 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig24_HTML.jpg](img/192218_2_En_3_Fig24_HTML.jpg)

**图 3-24** 用于添加和移除文本的两个按钮

选择“添加”按钮后，包含一些文本的段落元素会出现，如图 3-25 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig25_HTML.jpg](img/192218_2_En_3_Fig25_HTML.jpg)

**图 3-25** 选择“添加”按钮后文本出现

选择“移除”按钮后，文本消失。

## 3.19 显示文字气泡

### 问题

你的网页上有两个按钮，一个名为“加粗”，另一个名为“斜体”。你希望当点击其中任何一个按钮时，产生文字气泡效果。如果点击“加粗”按钮，你希望文字“这是加粗菜单”出现在文字气泡中（稍后见图 3-28）；如果点击“斜体”按钮，你希望文字“这是斜体菜单”出现在文字气泡中（稍后见图 3-29）。

### 解决方案

使用以下 HTML 文件来显示“加粗”和“斜体”两个按钮：

**wordballoons.html**

```
<span class="buttons">
    <button class="bold">加粗</button>
    <button class="italic">斜体</button>
</span>
```

创建一个样式表，其中包含一个名为`buttons`的类，用于将属性应用到`span`元素上，使其呈现按钮形状。该样式表还包含两个样式规则：`hover`和`showtip`，用于给按钮添加悬停效果，并在气泡中显示文本。样式表文件内容如下：

**styleswordballoons.css**

```
.buttons{
    width: 150px;
    float: left;
    text-align: center;
    color:#000;
    background-color:red;
    margin: 5px;
    font-weight: bold;
}
.hover{
    color:red;
    background:url(balloon.png);
    background-repeat:no-repeat;
    background-position:bottom;
}
.showtip{
    display:block;
    margin:25px;
}
```

将样式规则应用于按钮的 jQuery 代码展示如下：

**wordballoonsjq.js**

```
$(document).ready(function() {
    $('.buttons').hover(
        function(event){
```

$(this).addClass('hover');

var $txt=$(this).text();

$(' This is '+$txt+' menu ').appendTo($(this));

},

function(){

$(this).removeClass('hover');

$('.showtip').remove();

}

);

});

```

## 工作原理

前述样式表中使用的图片文件 `balloon.jpg` 包含如图 3-26 所示的图像。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig26_HTML.jpg](img/192218_2_En_3_Fig26_HTML.jpg)

图 3-26
`balloon.png` 文件中的气泡图像

在样式表中，`hover` 样式规则包含以下属性：

*   `color` 将按钮文本的前景色设置为红色。
*   `background` 将气泡图像显示为背景。
*   `background-repeat` 设置为 `no-repeat`，使气泡图像仅出现一次。
*   `background-position` 使气泡图像出现在底部。

在样式表文件中，`showtip` 样式规则包含 `display` 属性，其值设置为 `block`，以便将（将在气泡中显示的）文本视为一个块级元素，首尾留有空白。它还包含 `margin` 属性，设置为 `25px`，用于设置文本与气泡边界之间的间距。

在 jQuery 代码中，`hover` 事件被分配给类 `buttons`（即，分配给两个按钮）。因此，当鼠标指针进入任一按钮时，首先会应用样式规则 `hover` 中定义的属性，在屏幕上创建一个空白气泡。其次，该按钮的文本将被存储在变量 `$txt` 中。同时，一个 `span` 元素将被追加到该按钮之前。该 `span` 元素被分配了类 `showtip`（以便类选择器 `showtip` 中定义的属性可以自动应用于其文本）。`span` 元素的文本内容设置为 `This is $txt menu`，其中 `$txt` 包含鼠标指针悬停其上的按钮文本，从而使所需文本显示在气泡内。`hover` 事件的第二个内联函数会移除样式规则 `hover` 和 `showtip` 中定义的属性。

初始状态下，按钮显示如图 3-27 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig27_HTML.jpg](img/192218_2_En_3_Fig27_HTML.jpg)

图 3-27
未选择任何按钮时的“粗体”和“斜体”按钮

当鼠标指针移动到**粗体**按钮上时，将应用样式以更改按钮的前景色和背景色，并显示气泡及文本 `This is Bold menu`，如图 3-28 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig28_HTML.jpg](img/192218_2_En_3_Fig28_HTML.jpg)

图 3-28
当鼠标悬停在“粗体”按钮上时，文本 `This is Bold menu` 出现在气泡中

同样地，当鼠标指针移动到**斜体**按钮上时，其前景色和背景色将被更改，并出现包含文本 `This is Italic menu` 的气泡，如图 3-29 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig29_HTML.jpg](img/192218_2_En_3_Fig29_HTML.jpg)

图 3-29
当鼠标悬停在“斜体”按钮上时，文本 `This is Italic menu` 出现在气泡中

## 3.20 创建“返回顶部”链接

### 问题
你有一个包含大量文本的网页。在每个文本块之后，你希望显示一个名为**返回顶部**的链接，该链接应引导用户回到网页的开头。

### 解决方案
让我们创建一个包含几个段落形式文本块的 HTML 文件，如下所示：

**returntotop.html**

```html
<!DOCTYPE html PUBLIC "-//W3C//DTD XHTML 1.0 Transitional//EN"
"http://www.w3.org/TR/xhtml1/DTD/xhtml1-transitional.dtd">
```

使用样式可以使格式化工作更轻松、更高效。

为了使网站具有吸引力，样式被广泛使用。

jQuery 是一个功能强大的 JavaScript 库，它允许我们为网站添加动态元素。它不仅易于学习，而且易于实施。

一个人必须精通 HTML 和 CSS，并了解一些 JavaScript。jQuery 是一个开源项目，提供跨平台兼容的各种功能。

用于在每个段落元素之后创建一个包含文本**返回顶部**的超链接，并使该文本导航到网页开头的 jQuery 代码如下：

**returntotopjq.js**

```javascript
$(document).ready(function() {
    $('Return to top').insertAfter('p');
    $('').prependTo('body');
});
```

### 工作原理

语句

```javascript
$('Return to top').insertAfter('p');
```

在 HTML 文件的每个段落元素之后添加一个包含文本**返回顶部**的超链接，当用户选择该链接时，他们将被导航到 `id` 为 `topofpage` 的元素。

语句

```javascript
$('').prependTo('body');
```

在 HTML 文件的 body 之前添加一个锚点元素，其 `name` 和 `id` 均赋值为 `topofpage`。换句话说，在网页的开头创建了一个 `id` 为 `topofpage` 的锚点元素。上述 jQuery 代码的输出如图 3-30 所示。

![../images/192218_2_En_3_Chapter/192218_2_En_3_Fig30_HTML.jpg](img/192218_2_En_3_Fig30_HTML.jpg)

图 3-30
文本“返回顶部”出现在每个段落之后

如果点击任何一个**返回顶部**链接，你将被导航到网页的开头。

## 3.21 以动画效果显示文本

### 问题
你的网页上有三个按钮，分别是**书籍**、**电影**和**音乐**。你希望在单击这些按钮之一时显示相应的文本。你希望单击按钮时显示的文本具有动画效果。

### 解决方案
让我们创建一个 HTML 文件，其中包含三个按钮：**书籍**、**电影**和**音乐**，以及三个段落，其类名分别被分配为 `books`、`movies` 和 `music`。这些段落包含在单击每个按钮时要显示的文本。初始状态下，这些段落的文本将保持不可见。只有当其对应的按钮被单击时，文本才会以动画效果显示。HTML 文件内容如下所示：

**textanimation.html**

```html
```