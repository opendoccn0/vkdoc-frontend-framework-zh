# 9. jQuery UI

在本章中，你将学习使用 jQuery UI 提供的不同小部件。你将在本章中实现以下内容：

- 使用日期选择器
- 使用自动完成小部件
- 使用手风琴
- 使用对话框
- 使用选项卡小部件

从 [`https://jqueryui.com/download/`](https://jqueryui.com/download/) 下载最新的 jQuery UI。你会获得 `jquery-ui-1.12.1.zip` 文件并下载到计算机。解压缩该文件，并将 `jquery-ui.js` 和 `jquery-ui.css` 复制到你创建 HTML 文件的文件夹中。

## 9.1 使用日期选择器

日期选择器小部件提供了一个用户友好的界面来选择日期。日期小部件可以关联到任何需要输入日期的输入框。当用户点击输入框时，日期选择器小部件会通过动画打开。用户可以使用鼠标或键盘选择日期。要使用键盘导航，需要按住 Ctrl 键并使用箭头键，最后按 Enter 键选择日期。

### 问题

你正在制作一个酒店预订页面，希望用户选择预订日期。不要求用户手动输入日期，而是希望打开一个日期选择器小部件，显示完整的月历以及工作日，并具备导航到任意所需日期的功能。

### 解决方案

第一步是创建一个要求用户输入日期的界面。以下 HTML 文件显示了一个输入框，提示用户输入预订酒店房间的日期：

**Datepicker.html**

```
$( function() {
$( "#reserve_date" ).datepicker();
} );

输入预订日期:
```

在上面的 HTML 程序中，可以看到屏幕上显示了文本“输入预订日期:”。文本后面显示了一个输入框，为了将日期选择器关联到这个输入框，为该输入框分配了一个 `reserve_date` 的 id。在 jQuery 代码中，可以看到选择了 id 为 `reserve_date` 的输入框，并通过 `datepicker()` 方法调用了默认配置的日期选择器。

运行 HTML 程序后，会出现一个要求用户输入酒店房间预订日期的输入框（见图 9-1(a)）。在 Firefox 浏览器中运行该程序时可能会遇到问题，因为它不支持日期选择器。点击输入框后，日期选择器会通过动画打开并显示当前日期，如图 9-1(b) 所示。日期选择器可以配置不同的选项，但即使是默认的日期选择器也具有许多功能。使用“上一步”和“下一步”按钮，可以导航到所需的月份。从所需月份中选择一个日期后，所选日期会添加到输入框中，日历会关闭。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig1_HTML.jpg](img/192218_2_En_9_Fig1_HTML.jpg)

**图 9-1** (a) 输入框要求用户输入酒店房间预订日期。(b) 日期选择器打开，点击输入框后显示当前日期

### 配置日期选择器小部件的属性

以下是可与日期选择器一起配置以进行设置的属性：

- `appendText`：在日期选择器的 `<input>` 框后添加文本，以提示所选日期的格式。
- `changeMonth`：设为 `true` 以显示月份更改下拉菜单。
- `changeYear`：设为 `true` 以显示年份更改下拉菜单。
- `isRTL`：如果想将日历设置为从右到左的格式，请将此选项设为 `true`。
- `duration`：将此选项的值设为 `slow`、`normal` 或 `fast`，以确定日期选择器打开时的动画速度。
- `numberOfMonths`：将此选项的值设为 `1` 或 `2`，以设置单个日期选择器上显示的月份数量。
- `showOtherMonths`：如果不想显示上个月的最后几天和下个月的前几天，请将此选项的值设为 `false`。

为了配置日期选择器小部件以所需格式显示日历，你需要修改前面显示的 jQuery 代码。此外，你不会将 jQuery 代码嵌入到 HTML 文件中，而是创建一个单独的文件。因此，让我们将上述 HTML 文件修改为以下内容：

**datepicker1.html**

```
输入预订日期:
```



您在以上代码中可以看到，一个外部的 jQuery 文件 `datepicker1jq.js` 被引用。HTML 代码会提示用户输入期望的日期。当点击输入框时，日期选择器将会打开，允许用户选择所需日期。为了配置日期选择器小部件，jQuery 代码设置了以下日期选择器属性：

**Datepicker1jq.js**

```javascript
$(document).ready(function() {
var datepicker_Options = {
appendText: " MM/DD/YYYY",
changeMonth: true,
changeYear: true,
isRTL: false,
showOtherMonths: true,
numberOfMonths: 2,
duration: "normal"
};
$( "#reserve_date").datepicker(datepicker_Options);
});
```

运行 HTML 程序后，您可以在以上 jQuery 代码中看到，文本 `MM/DD/YYYY` 会被追加到输入框之后，告知用户所选日期将以此格式显示（见图 9-2(a)）。页面会显示一个月份下拉列表，方便用户跳转到任意月份。同样地，使用 `changeYear` 选项，会显示一个年份下拉列表，允许用户直接选择所需的年份。

日历将被设置为从左到右显示。通过 `showOtherMonths` 选项，上个月的最后几天和下个月的前几天也会显示出来。动画速度通过 `duration` 选项设置为 `normal`。`numberOfMonths` 选项被设置为 `2`，以显示两个月的日历（见图 9-2(b)）。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig2_HTML.jpg](img/192218_2_En_9_Fig2_HTML.jpg)

**图 9-2** (a) 文本 `MM/DD/YYYY` 被追加到输入框之后，显示了所选日期的显示格式。(b) 显示两个月的日历，并带有月份和年份的下拉列表。

除了默认的 `MM/DD/YYYY` 日期格式外，您还可以使用其他所需的日期格式。

### 更改日期格式

日期选择器小部件的 `dateFormat` 属性用于设置日期的格式。以下是可用于组合成所需日期格式的有效选项：

*   `d`：以单个数字显示月份中的日期。
*   `dd`：以两位数字显示月份中的日期。
*   `m`：以单个数字显示年份中的月份。
*   `mm`：以两位数字显示年份中的月份。
*   `y`：以两位数字显示年份。
*   `yy`：以四位数字显示年份。
*   `D`：以缩写格式显示星期。
*   `DD`：显示完整的星期名称。
*   `M`：以缩写格式显示月份。
*   `MM`：以完整格式显示月份。

让我们创建另一个名为 `datepicker2jq.js` 的 jQuery 文件，并在其中编写以下 jQuery 代码，以特定格式显示所选日期：

**datepicker2jq.js**

```javascript
$(document).ready(function() {
var datepicker_Options = {
dateFormat: "dd-mm-yy"
};
$( "#reserve_date" ).datepicker(datepicker_Options);
});
```

您可以看到，日期被设置为以两位数字显示，其后跟一个短横线（`-`）。随后，月份以两位数字显示，后跟一个短横线（`-`）。最后，年份以四位数字显示（见图 9-3）。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig3_HTML.jpg](img/192218_2_En_9_Fig3_HTML.jpg)

**图 9-3** 日和月以两位数字显示，年份以四位数字显示，并使用短横线作为分隔符。

您也可以修改 jQuery 文件，尝试另一种日期格式，如下所示：

```javascript
$(document).ready(function() {
var datepicker_Options = {
dateFormat: "dd MM y"
};
$( "#reserve_date" ).datepicker(datepicker_Options);
});
```

此日期格式中，日期以两位数字显示，后跟一个空格。随后，月份以完整格式显示，后跟一个空格。最后，年份以两位数字显示（见图 9-4）。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig4_HTML.jpg](img/192218_2_En_9_Fig4_HTML.jpg)

**图 9-4** 日和年以两位数字显示，月份以完整格式显示，并使用空格作为分隔符。

### 为日期选择器应用样式

您可以为日历边框、显示的数字、背景颜色、鼠标悬停时数字的颜色等应用样式。以下 HTML 代码对不同的日期选择器组件应用了不同的样式：

**Datepicker2.html**

```html
<style>
#ui-datepicker-div { border:1px solid #0000ff; }
#ui-datepicker-div a, .ui-datepicker-inline a {
color:#ff0000;
}
#ui-datepicker-div a:hover, .ui-datepicker-inline a:hover {
color:#00ff00 ;
background-color:#000000;
}
.ui-datepicker-header { background:#ff0000; }
</style>
Enter Date of reservation:
<input type="text" id="reserve_date" name="reserve_date" />
```

在这段代码中，日期选择器的边框被设置为实线且为蓝色。日期选择器中的日期被设置为红色显示。当鼠标悬停在日期选择器的任何日期上时，背景色将变为黑色，日期将变为绿色。日期选择器的标题被设置为红色显示（见图 9-5）。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig5_HTML.jpg](img/192218_2_En_9_Fig5_HTML.jpg)

**图 9-5** 对日期选择器的边框、日期和标题应用了格式化样式。

## 9.2 使用自动完成小部件

为了加快数据输入速度并避免输入错误，自动完成小部件被广泛使用。当用户输入几个字符后，自动完成小部件会立即显示建议列表，用户只需从显示的建议列表中点击所需的单词即可。建议列表可以通过数组或从其他来源（包括任何文件或数据库）显示。

### 问题

您希望让用户选择一种食品，并提供一个自动完成小部件以实现更快、无差错的选择。

### 解决方案

为了创建一个用户界面让用户选择食品，需要创建一个包含以下代码的 HTML 程序。HTML 代码将显示一个输入框，提示用户选择所需的快餐食品。

**Autocomplete.html**

```html
<div class="ui-widget">
  <label for="items">Select your food item: </label>
  <input id="items">
</div>
```

您可以在以上 HTML 代码中看到，定义了一个 `<div>` 元素，其 `class` 为 `ui-widget`。这样做是为了让 `jquery-ui.css` 样式表文件中为 `ui-widget` 类定义的 CSS 样式可以自动应用于该 `<div>` 元素。在 `<div>` 元素内部，定义了一个标签和一个输入框。标签显示一条消息，告知用户选择一个食品。为了在 jQuery 代码中访问它，输入框被赋予了 `items` 的 `id`。

以下 jQuery 代码用于定义将通过自动完成小部件显示的食品来源，并在用户在输入框中输入任何字符时以建议形式显示该来源：

**Autocompletejq.js**

```javascript
$(document).ready(function() {
var foodItems = [
"Bacon Cheese Burger",
"Biscuits",
"Blizzard",
"Cajun Fries ",
"Chicken Nuggets",
"Chicken Sandwich",
"Chicken Tenders",
"Crunch Shell Tacos",
"Curly Fries",
"Fries",
"Frosty",
"Pretzel",
"Shack Burger",
"Tacos",
"Waffle Fries"    ];
$( "#items" ).autocomplete({
source: foodItems
});
});
```



你可以在上述代码中看到，一个名为 `fooditems` 的字符串数组包含了你想通过自动补全控件显示的食物项目。随后，自动补全控件与输入框关联，并且 `fooditems` 数组作为其数据源链接到该控件。运行 HTML 程序时，你会看到一个输入框，提示你选择一个食物项目。当你按下任意键时，所有与所按键相关的建议都会通过自动补全控件显示出来，如图 9-6 所示。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig6_HTML.jpg](img/192218_2_En_9_Fig6_HTML.jpg)

**图 9-6**
所有与所按键相关的建议均通过自动补全控件显示

### 配置自动补全控件

你可以根据需求配置自动补全控件。以下是可用于配置自动补全控件的选项：

* `appendTo`：用于向自动补全控件追加一个元素。默认值为 null。
* `autoFocus`：当选项出现时，第一项将自动获得焦点。默认值为 false。
* `delay`：用于指定查找匹配值的时间延迟（以毫秒为单位）。默认值为 300ms。
* `disabled`：如果此选项设置为 true，则自动补全控件将被禁用。默认值为 false。
* `minlength`：用于指定查找匹配值前必须输入的最少字符数。默认值为 1。
* `position`：决定自动补全选项弹出时的位置。默认值为 `{ my: "left top", at: "left bottom", collision: "none" }`。
* `source`：用于指定自动补全控件中显示选项的数据源。

为了配置自动补全控件，你需要修改之前创建的 jQuery 代码。那么，让我们创建一个新的 jQuery 文件来配置自动补全控件。修改 HTML 代码以指向这个新的 jQuery 文件。

**Automcomplete1.html**

```
Select your food item:
```

上面展示的 HTML 代码仅包含两个元素：一个标签和一个输入框。标签显示一条文本消息，输入框被赋予了一个 id `items`，以便 jQuery 代码能够访问它。当在输入框中键入任何字符时，用于显示自动补全控件并配置其不同属性的 jQuery 代码如下：

**Autocomplete1jq.js**

```
$(document).ready(function() {
var foodItems = [
"Bacon Cheese Burger",
"Biscuits",
"Blizzard",
"Cajun Fries ",
"Chicken Nuggets",
"Chicken Sandwich",
"Chicken Tenders",
"Crunch Shell Tacos",
"Curly Fries",
"Fries",
"Frosty",
"Pretzel",
"Shack Burger",
"Tacos",
"Waffle Fries"
];
$( "#items" ).autocomplete({
autoFocus: true,
delay: 400,
minLength: 1,
position: { my : "left top", at: "right bottom" },
//disabled: true,
source: foodItems
});
});
```

一个名为 `fooditems` 的字符串数组包含了一些食物项目，用作自动补全控件中的建议。当用户在输入框中点击任意字符时，自动补全控件会自动打开。该自动补全控件经过配置，使得 `fooditems` 数组中的食物项目会作为建议显示，并且当选项出现时，第一个食物项目会自动获得焦点。设置了 400ms 的时间延迟来显示匹配的选项。当用户在输入框中输入一个字符时，选项便开始出现。自动补全控件的位置被设置为出现在输入框的右下方。通过将 `disabled` 属性设置为 true 可以禁用自动补全控件，但该行已被注释掉，因为你希望自动补全控件处于启用状态（见图 9-7）。

![../images/192218_2_En_9_Chapter/192218_2_En_9_Fig7_HTML.jpg](img/192218_2_En_9_Fig7_HTML.jpg)



