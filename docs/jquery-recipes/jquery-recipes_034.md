# 10. AJAX

在本章中，你将学习实现 AJAX（即与后台的 Web 服务器交换数据）并以异步方式更新网页。本章涵盖以下内容：

-   从服务器返回单行文本
-   从服务器返回多行文本
-   使用 JSON 返回名称/值对
-   返回 JSON 对象
-   返回显示图像的 JSON 对象
-   使用 AJAX 将字符串转换为大写
-   通过 AJAX 请求显示所选产品的价格
-   使用 AJAX 验证用户身份
-   验证用户名
-   使用自动完成
-   导入 HTML
-   获取 XML 数据
-   对表格进行分页

你需要安装 WampServer 才能运行本章的程序。附录 A 包含了下载和安装 WampServer 的所有步骤。将本章的代码（连同本书的源代码包）复制到你计算机上安装的 WampServer 的 `www` 文件夹中（即 `C:\wamp64\www` 文件夹）。

## 10.1 从服务器返回单行文本

**问题**  
你希望向服务器发出一个 AJAX 请求，该请求返回单行文本。

**解决方案**  
以下是用于显示一个 `H1` 元素和一个提交按钮的 HTML 代码。`H1` 元素显示服务器返回的文本，提交按钮则负责向服务器发起请求。

**Returnonetext.html**

```html
<h1 id="askname">What is your name</h1>
<button>Submit</button>
```

定义了一个 id 为 `askname`、文本内容为“What is your name”的 `H1` 元素。在该 `H1` 元素下方创建了一个提交按钮。服务器上的文件应返回单行文本，因此服务器上的文件 `returnname.txt` 包含一行文本：“My Name is Bintu”。

**Returnname.txt**

```
My Name is Bintu
```

以下是向服务器发出 AJAX 请求并显示服务器返回的文本行的 jQuery 代码。

**Returnonetextjq.js**

```javascript
$(document).ready(function(){
  $("button").click(function(){
    $.ajax({
      url: "/returnname.txt",
      success: function(result){
        $("#askname").html(result);
      }
    });
  });
});
```

这段 jQuery 代码展示了一个 `ajax()` 方法；让我们先了解这个方法的作用。

**ajax( )**  
`ajax()` 方法在 jQuery 中实现 AJAX 功能（即向服务器发送异步 HTTP 请求）。

**语法**

-   `url` 代表要发送请求的 URL。默认情况下，当前页面被视为 URL。
-   `success` 代表请求成功时要执行的回调函数。
-   `complete` 代表请求完成时（即在成功和错误函数之后）要执行的回调函数。
-   `data` 代表要发送到服务器的数据。数据可以是 JSON 对象、字符串或数组。
-   `error` 代表请求失败时要执行的回调函数。

```javascript
$.ajax({name:value, name:value, ... })
```

每当按钮上发生点击事件时，就会调用 `ajax()` 方法。`ajax()` 方法将请求发送到 WampServer 上可用的 `returnname.txt` 文件。当请求成功时，会调用通过 `success` 选项定义的回调函数。该回调函数在替换 `H1` 元素的先前内容后，将从 URL 文件返回的内容显示到该 `H1` 元素中。运行 HTML 程序时，你会得到如图 10-1(a) 所示的 `H1` 元素和提交按钮。点击提交按钮后，会通过 `H1` 元素显示 URL 文件返回的文本，如图 10-1(b) 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig1_HTML.jpg](img/192218_2_En_10_Fig1_HTML.jpg)

图 10-1  
(a) 显示 `H1` 元素和一个提交按钮。 (b) 通过 `H1` 元素显示 URL 文件返回的文本。

## 10.2 从服务器返回多行文本

**问题**  
你希望向服务器发出一个 AJAX 请求，当请求成功时，服务器返回多行文本。

**解决方案**  
服务器返回的两行文本将通过 `H1` 元素显示，因此用于显示两个 `H1` 元素和一个提交按钮的 HTML 代码如下所示。提交按钮负责向服务器发起 AJAX 请求。

**Returnmultipletext.html**

```html
<h1 id="name">What is your name</h1>
<h1 id="work">What do you do</h1>
<button>Submit</button>
```

定义了两个 `H1` 元素，其 id 分别为 `name` 和 `work`。id 为 `name` 的 `H1` 元素显示文本“What is your name”。id 为 `work` 的 `H1` 元素显示文本“What do you do”。在 `H1` 元素下方是一个提交按钮。

**Returndata.txt**

```
My Name is Bintu 
I am working on jQuery 
```

服务器上的文件返回两行文本，中间有换行符。以下是向服务器发出 AJAX 请求，并将服务器返回的多行文本进行拆分并显示的 jQuery 代码。

**Returnmultipletextjq.js**

```javascript
$(document).ready(function(){
  $("button").click(function(){
    $.ajax({
      url: "/returndata.txt",
      success: function(result){
        var lines = result.split("\n");
        $("#name").html(lines[0]);
        $("#work").html(lines[1]);
      }
    });
  });
});
```

运行 HTML 程序时，你会看到两个 `H1` 元素分别显示“What is your name”和“What do you do”文本，底部还有一个提交按钮（见图 10-2(a)）。当用户点击按钮时，会调用 `ajax()` 方法，向服务器上的 `returndata.txt` 文件发送请求。



通过 `success` 选项指定的回调函数会在请求成功时被调用。回调函数中的参数包含服务器上 URL 所指文件返回的内容。由于服务器文件返回了两行内容，因此每当遇到 `<br/>` 换行符时就会进行分行，各行内容被分配到 `lines` 数组中。服务器返回的第一行和第二行内容分别被赋值给 `lines[0]` 和 `lines[1]` 索引位置。`lines[0]` 索引位置中的文本（即 `My Name is Bintu`）通过带有 `name` id 的 `H1` 元素显示。`lines[1]` 索引位置中的文本（即 `I am working on jQuery`）则通过带有 `work` id 的 `H1` 元素显示，如图 10-2(b) 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig2_HTML.jpg](img/192218_2_En_10_Fig2_HTML.jpg)

图 10-2
(a) 显示两个带有提交按钮的 `H1` 元素。(b) 服务器返回的两行内容通过两个 `H1` 元素显示

JSON 是 JavaScript 对象表示法（JavaScript Object Notation）的缩写。它是一种用于将数据从服务器发送到客户端浏览器的轻量级语法。JSON 以逗号分隔的名称/值对形式维护数据。对象被包含在花括号内，数组则使用方括号。

## 10.3 使用 JSON 返回名称/值对

### 问题
你希望向服务器发起一个 AJAX 请求，若请求成功，服务器将以 JSON 格式返回名称/值对。

### 解决方案
由于服务器返回的内容是通过将其追加到 HTML 文件的 `<body>` 元素来显示的，当前 HTML 文件中并不存在用于显示的元素。

**Returnjson1.html**

```
Returning JSON using jQuery
```

因此，HTML 程序不会显示任何内容。正是通过 jQuery 的 `ajax()` 方法向服务器发起请求，服务器返回的数据才会显示在 HTML 程序的正文中。服务器上的 JSON 文件包含一些名称/值对格式的数据。该文件包含一些快餐食品及其价格，如下所示。

**Jsonsample1.json**

```
{
"Pizza": "20$",
"Burger": "10$",
"Hot Dog": "7$"
}
```

以下是用于从服务器获取 JSON 数据并以所需格式显示在屏幕上的 jQuery 代码。

**Returnjson1jq.js**

```
$.getJSON( "/jsonsample1.json", function(result ) {
var items = [];
$.each(result, function( item, price ) {
items.push( "" + item + "" + price + "" );
});
$( "", {
html: items.join( "" )
}).appendTo( "body" );
});
```

这段 jQuery 代码使用了诸如 `getJSON()`、`each()`、`arr.push()` 和 `join()` 等方法，因此我们先快速了解这些方法。

### `getJSON()`
顾名思义，`getJSON()` 方法通过 GET HTTP 请求从服务器获取 JSON 数据。

**语法**

- `url` 表示要发送请求的 URL。
- `data` 表示要发送的数据。
- `success` 表示请求成功时执行的回调函数。

```
$(selector).getJSON(url,data,success(data,status,xhr))
```

成功函数的语法为：

- `data` 表示从服务器返回的数据。
- `status` 表示包含请求状态的字符串。状态可以是 `"success"`、`"notmodified"`、`"error"`、`"timeout"` 或 `"parsererror"`）。
- `xhr` 表示 `XMLHttpRequest` 对象。

```
success(data,status,xhr)
```

### `each()`
`each()` 方法指定一个函数，该函数需要在每个匹配的元素上执行。

**语法**

- `function(index,element)` 表示要在每个匹配元素上执行的函数。
- `index` 表示选择器的索引位置。
- `element` 表示当前元素。

```
$(selector).each(function(index,element))
```

### `arr.push()`
`arr.push()` 方法类似于通常在栈上执行的压栈操作（即它将一个或多个值推入或添加到数组中）。

**语法**

```
arr.push(element1, element2 ...)
```



`element` 表示要插入到数组中的元素。

### `join()`

`join()` 方法将数组以字符串格式返回，原数组不会被改变。指定的分隔符用于分隔数组中的所有元素。默认分隔符是逗号（`,`）。

### 语法

```
array.join(separator)
```

分隔符是可选的。如果不使用，则元素之间以逗号分隔。

`getJSON()` 方法向服务器发送 AJAX 请求，如果请求成功，则执行回调函数。服务器上 `jsonsample1.json` 文件中的内容会通过回调函数的 `result` 参数返回。定义了一个 `items`。使用 `each()` 方法，遍历服务器上文件返回的结果，并对返回的每个名称/值对应用一个回调函数。名称（即商品名）和值（即价格）被推入（即添加到）`items` 数组中，之后将它们包裹在表格列中。表格列将商品名及其价格整齐对齐。将所有商品名及其价格值添加到 `items` 数组后，关闭 `<table>` 元素。通过调用 `join()` 方法，将 `items` 数组中的整个表格转换为字符串格式。

最后，将包含商品名及其价格的字符串格式表格追加到 HTML 文件的 `<body>` 元素中进行显示（见图 10-3）。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig3_HTML.jpg](img/192218_2_En_10_Fig3_HTML.jpg)

**图 10-3** 服务器上文件返回的结果以表格形式格式化显示

## 10.4 返回 JSON 对象

### 问题
你想向服务器发送 AJAX 请求以返回一个 JSON 对象。该 JSON 对象包含一个人的姓名和工作——服务器会返回这个人的姓名及其从事的工作类型。

### 解决方案
为了通过 H1 元素显示一个人的姓名和工作，定义了两个 H1 元素和一个按钮。这两个 H1 元素将显示服务器返回的 JSON 对象的姓名和工作属性。以下是 HTML 代码。

**Returnjson2.html**

以下是用来显示两个 H1 元素和一个按钮的 HTML 代码。

```
使用 jQuery 返回 JSON

你叫什么名字
你做什么工作

输入信息
```

两个 H1 元素分别定义了 `id`、`Name` 和 `Work`。两个 H1 元素都设置为显示某些默认文本。第一个 H1 元素显示 JSON 对象返回的 `name` 属性，第二个 H1 元素显示 JSON 对象的 `work` 属性。服务器上的 URL 文件包含一个 JSON 对象，该对象包含两个属性：`name` 和 `work`。

**Jsonsample2.json**

```
{"name": "Bintu Harwani", "work": "我在使用 jQuery 工作"}
```

以下是用于从服务器获取 JSON 对象、访问对象中的 `name` 和 `work` 属性并进行显示的 jQuery 代码。

**Returnjson2jq.js**

```
$(document).ready(function(){
$("button").click(function(){
$.getJSON( "/jsonsample2.json", function(jsonObj ) {
$("#Name").html( jsonObj.name);
$("#Work").html( jsonObj.work);
});
});
});
```

运行应用程序时，两个 H1 元素会显示分配给它们的默认文本：“你叫什么名字”和“你做什么工作”。H1 元素下方是一个按钮，如图 10-4(a) 所示。当按钮上发生点击事件时，会调用 `getJSON()` 方法向服务器发送 AJAX 请求。如果请求成功，则会调用回调函数，服务器返回的 JSON 对象被赋值给回调函数的 `jsonObj` 参数。该人的姓名和工作分别存储在 JSON 对象 `jsonObj` 的 `name` 和 `work` 属性中，并通过 ID 分别为 `Name` 和 `Work` 的 H1 元素进行显示（见图 10-4(b)）。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig4_HTML.jpg](img/192218_2_En_10_Fig4_HTML.jpg)

**图 10-4** (a) 显示两个带有分配文本的 H1 元素和一个按钮。(b) 通过 H1 元素显示从服务器返回的 JSON 对象中访问到的姓名和工作

## 10.5 返回显示图片的 JSON 对象

### 问题
你想向服务器发送 AJAX 请求，如果请求成功，服务器会返回产品名称及其图片文件名。

### 解决方案
你希望当用户点击按钮时，产品名称和图片显示在屏幕上。以下是用于显示按钮和 `<div>` 元素的 HTML 代码。

**Returnjsonimages.html**

```
使用 JSON 返回图片

显示图片
```

`id` `<div>` 元素用于显示 JSON 对象中相应属性返回的图片。以下是服务器上的文件，其中包含一个 JSON 对象数组，每个 JSON 对象包含两个属性：`Name` 和 `Image`。

**Jsonsampleimages.json**

```
[
{
"Name": "Intel",
"Image": "chip.jpg"
},
{
"Name": "AMD",
"Image": "chip2.jpg"
},
{
"Name": "Cisc",
"Image": "chip3.jpg"
},
{
"Name": "Risc",
"Image": "chip4.jpg"
},
{
"Name": "Dual Core",
"Image": "chip5.jpg"
}
]
```

以下是 jQuery 代码，它向服务器发送 AJAX 请求，当请求成功时，代码会访问指定 URL 返回的 JSON 对象，并在屏幕上显示图片名称和相应的图片。

**Returnjsonimagesjq.js**

```
$(document).ready(function(){
$("button").click(function(){
$.getJSON("/jsonsampleimages.json", function (data) {
var arrItems = [];
$.each(data, function (index, value) {
arrItems.push(value);
});
var arrImages = [];
for (var i = 0; i < arrItems.length; i++) {
arrImages.push("<td><img src='" + arrItems[i].Image + "' width='100' height='100'><br>" + arrItems[i].Name + "</td>");
};
$("<table>", {
html: arrImages.join("")
}).appendTo("#Images");
});
});
});
```

当按钮上发生点击事件时，会调用 `getJSON` 方法向服务器发送 AJAX 请求；如果请求成功，服务器上 `jsonsampleimages.json` 文件中的 JSON 对象会被返回，并可通过回调函数中的 `data` 参数访问。定义了一个数组 `arrItems`。使用 `each` 方法，访问 URL 文件中的每个 JSON 对象，并将其推入 `arrItems` 数组。因此，`arrItems` 数组包含从服务器获取的 JSON 对象。

现在，需要分离 JSON 对象中的 `Name` 和 `Image` 属性，并将它们插入到另一个数组中，因此创建了另一个数组 `arrImages`。使用 `for` 循环遍历 `arrItems` 数组中的每个 JSON 对象，在将其包裹在 `<td>` 和 `</td>` 元素中后，将 JSON 对象的 `Name` 和 `Image` 属性推入 `arrImages` 数组。`<td>` 和 `</td>` 元素使 JSON 对象属性以表格格式呈现。JSON 对象的 `Name` 和 `Image` 属性分别包含产品名称和图片文件名。通过调用 `join()` 方法，将所有表格格式的产品名称和图片文件名转换为字符串，并追加到 ID 为 `Images` 的 `<div>` 元素中进行显示。应用程序运行时，“显示图片”按钮会显示在屏幕上，如图 10-5(a) 所示。按下“显示图片”按钮时，会显示产品名称和相应的图片，如图 10-5(b) 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig5_HTML.jpg](img/192218_2_En_10_Fig5_HTML.jpg)

**图 10-5** (a) “显示图片”按钮显示在屏幕上。(b) 按下“显示图片”按钮后显示产品名称及其对应的图片

## 10.6 使用 AJAX 将字符串转换为大写

### 问题
你有一个网页，提示用户输入一个字符串。如果点击“提交”按钮，则会向服务器发送 AJAX 请求，该请求会访问服务器上的一个 PHP 脚本。它会将输入的字符串转换为大写，并返回给浏览器。


### 解决方案

以下为 HTML 文件，其中包含一段代码，该代码会提示用户输入一个字符串，并将其发送到服务器转换为大写。

**`Ajaxphp1.html`**

```html
<!DOCTYPE html>
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.0/jquery.min.js"></script>
<script src="Ajaxphp1jq.js"></script>
</head>
<body>
<form>
<label>输入字符串</label>
<input type="text" class="enteredStr" size="50" />
<button id="submit">提交</button>
</form>
<div id="response"></div>
</body>
</html>
```

在 HTML 代码中可以看到，定义了一个表单，并在表单内定义了标签、输入框和按钮。标签设置为显示“输入字符串”消息。输入框用于接收用户输入的字符串。框的尺寸定义为 50 个字符，但当输入的文本滚动时，用户始终可以输入更多字符。当点击按钮时，会向服务器发起 AJAX 请求。服务器发送的响应通过 id 为`response`的`<div>`元素显示。

以下是用于发起 AJAX 请求、将用户输入的字符串发送到服务器上的文件，并显示服务器发回的响应的 jQuery 代码。

**`Ajaxphp1jq.js`**

```javascript
$(document).ready(function() {
$('#submit').click(function () {
var str = $('.enteredStr').val();
var data = 'enteredStr=' + str;
$.ajax({
type:"POST",
url:"convertcap.php",
data: data,
success: function (html) {
$('#response').html(html);
}
});
return false;
});
});
```

当按钮上发生点击事件时，会访问具有`enteredStr`类的输入框中输入的字符串，并将其赋值给`str`变量。一个名称/值对由名称(`enteredStr`)和用户输入的字符串作为值组成。此名称/值对被赋值给`data`变量。

之后，向服务器发起 AJAX 请求，并使用 HTTP POST 请求方法从服务器获取数据。服务器上的`convertcap.php`脚本被访问。`data`变量中的名称/值对被传递给服务器上的文件（即`convertcap.php`脚本）。如果 AJAX 请求成功，则会调用回调函数，并且服务器发送的响应将被赋值给`html`参数。

服务器在`html`参数中发送的响应，通过 id 为`response`的`<div>`元素显示。

以下是服务器上将字符串转换为大写的 PHP 脚本文件。

**`Convertcap.php`**

```php
<?php
$str = $_POST['enteredStr'];
echo strtoupper($str);
?>
```

在 PHP 脚本中使用了`strtoupper()`方法。让我们讨论一下这个方法的作用。

### `strtoupper()`

`strtoupper()`函数将字符串转换为大写。

### 语法

```php
strtoupper(string)
```

`string`参数表示要转换为大写的字符串。

运行程序时，HTML 程序会显示一个输入框，要求用户输入一个字符串，如图 10-6(a)所示。假设用户在输入框中输入了一些文本并点击了“提交”按钮。接下来发生的事情是，使用 PHP 超全局变量`$_POST`，访问传递到脚本文件的字符串。回想一下，名称/值对是通过`data`变量发送到服务器上的 PHP 脚本文件的，其中名称是`enteredStr`，值是用户输入的字符串。用户输入的字符串使用`$_POST`全局变量访问并赋值给`str`变量。最后，通过调用`strtoupper()`方法，将字符串转换为大写并返回，然后显示在屏幕上，如图 10-6(b)所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig6_HTML.jpg](img/192218_2_En_10_Fig6_HTML.jpg)

**图 10-6** (a) 显示输入框，要求用户输入字符串。(b) 输入的字符串被转换为大写并显示在屏幕上。

## 10.7 通过 AJAX 请求显示所选产品的价格

### 问题

你想用一个组合框显示三种快餐食品，当用户选择其中任意一种食品时，向服务器发起 AJAX 请求。服务器将发送所选食品的价格。

### 解决方案

以下是显示包含三种食品的组合框的 HTML 代码。

**`Ajaxphp2.html`**

```html
<!DOCTYPE html>
<html>
<head>
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.6.0/jquery.min.js"></script>
<script src="Ajaxphp2jq.js"></script>
</head>
<body>
<h3>选择你的食品：</h3>
<select class="fooditem">
<option>选择食品</option>
<option>披萨</option>
<option>汉堡</option>
<option>热狗</option>
</select>
<div id="info"></div>
</body>
</html>
```

可以看到，显示了一条文本消息“选择你的食品：”。在文本消息之后，通过使用 HTML `<select>`元素显示了一个组合框。该组合框中定义了三个食品项。在组合框之后，定义了一个 id 为`info`的`<div>`元素，用于在 AJAX 请求成功时显示服务器发送的结果。

用于发起 AJAX 请求的 jQuery 代码，将选中的食品发送到服务器上的文件，并显示服务器返回的食品价格。

**`Ajaxphp2jq.js`**

```javascript
$(document).ready(function() {
$('.fooditem').on('change', function () {
var str = $('.fooditem').val();
var data = 'fooditem=' + str;
$.ajax({
type:"GET",
url:"findprice.php",
data: data,
success: function (html) {
$('#info').html(html);
}
});
return false;
});
});
```

组合框被分配给`fooditem`类。回调函数在组合框的“change”事件上被调用（即，当选择任何食品项时，回调函数被调用）。在回调函数中，访问用户选择的食品并赋值给`str`变量。由名称和数据定义一个名称/值对，其中名称是`fooditem`。值是用户选择的食品。向服务器发起 AJAX 请求，并使用 HTTP GET 方法将名称/值对传递给 PHP 脚本`findprice.php`。如果 AJAX 请求成功，服务器返回的内容（即服务器返回的食品价格）被赋值给与`ajax()`方法的`success`选项相关联的回调函数的`html`参数。服务器返回的价格通过使用`info` id 的`<div>`元素显示在屏幕上。

**`Findprice.php`**

```php
<?php
$product = $_GET['fooditem'];
if ($product == "Pizza")
$price = 250;
else if ($product == "Burger")
$price = 100;
else if ($product == "Hot Dog")
$price = 50;
else
$price = 0;
echo "Price of $product is Rs. $price";
?>
```

使用组合框显示某些食品项（见图 10-7(a)）。当选择一个食品项时，会发起一个 AJAX 请求，该请求调用服务器上的 PHP 脚本。在 PHP 脚本中，你会发现，使用 PHP 超全局变量`$_GET`，可以访问以名称`fooditem`传递的值并将其赋值给`product`变量。回想一下，用户选择的食品是连同名称`fooditem`一起传递到服务器的。当使用`if-else`语句时，会检查食品项，并将其价格赋值给`price`变量。最后，`price`变量中的食品价格被返回给客户端浏览器并显示，如图 10-7(b)所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig7_HTML.jpg](img/192218_2_En_10_Fig7_HTML.jpg)

**图 10-7** (a) 使用组合框显示一些食品项。(b) 显示服务器返回的所选食品的价格。

## 10.8 使用 AJAX 验证用户身份

### 问题

你有一个 MySQL 数据库表，其中包含用户的电子邮件地址、密码和姓名。如果用户输入有效的电子邮件地址和密码，则会显示欢迎消息以及从 MySQL 表中获取的用户姓名。

### 解决方案

要完成此任务，你需要创建一个 MySQL 数据库和一个表，并插入几行数据。让我们快速查看一下 MySQL 的基本语句。

#### 创建数据库

`CREATE DATABASE`语句用于创建一个新的 SQL 数据库。

**语法**

```sql
CREATE DATABASE database_name;
```

`database_name`表示要创建的数据库的名称。

#### 显示数据库

顾名思义，`SHOW DATABASES`语句用于获取所有 MySQL 数据库的列表。

**语法**

```sql
SHOW DATABASES;
```

#### 使用语句

`USE`语句告知 MySQL 使用指定的数据库来执行后续的 SQL 语句。

**语法**

```sql
USE database_name;
```

一旦使用了`USE`语句，指定的数据库将保持为当前数据库，直到执行另一条`USE`语句。

#### 创建表

顾名思义，`CREATE TABLE`语句用于创建一个数据库表。

**语法**

```sql
CREATE TABLE table_name (
column1 datatype,
column2 datatype,
column3 datatype,
...
);
```



```sql
CREATE TABLE table_name (
    column_name datatype optional_attribute,
    column_name datatype optional_attribute,
    ...
);
```

`datatype` 包括 `varchar`、`int` 和 `timestamp`，它们是该列存储的数据类型。

`optional_attribute` 可以是以下任意一种：

- `NOT NULL`：该列必须存储一个值。不允许在该列中使用空值。
- `DEFAULT value`：当没有为该列提供值时，该列将存储一个指定的默认值。
- `AUTO_INCREMENT`：添加新行时，该列的值会自动递增 1。
- `PRIMARY KEY`：该列的值必须是唯一的。此属性通常与 `AUTO_INCREMENT` 一起使用。如果数据库表具有主键列，则可以高效地进行搜索。

### `SHOW TABLES` 语句

此语句用于显示当前打开的数据库中的表。

**语法**

```sql
SHOW TABLES [LIKE 'pattern']
```

使用 `LIKE` 关键字，仅会显示与指定模式匹配的表。

### `SELECT` 查询

`SELECT` 语句用于从 MySQL 数据库中获取数据。此语句可以通过命令提示符运行，也可以写入任何脚本语言（如 PHP 和 Ruby）中。

**语法**

- `[DISTINCT | ALL]`：`DISTINCT` 显示唯一的行，而 `ALL` 则显示所有行，包括重复的行。`ALL` 选项为默认选项。
- `[ * | selected_fields ]`：`*` 显示所选表的所有字段。您也可以在输出中仅显示选定的字段。
- `FROM table_name`：指定必须从中选取选定字段的一个或多个表。必须指定表名。
- `WHERE` 条件用于指定逻辑表达式。将显示满足给定条件的行。此条件为可选项。

```sql
SELECT [DISTINCT|ALL] [ * | selected_fields ] FROM table_name [WHERE condition]
```

### `INSERT INTO`

`INSERT INTO` 语句用于向指定表中插入新行。

**语法**

```sql
INSERT INTO table_name (column1, column2, column3, ...)
VALUES (value1, value2, value3, ...)
```

您可以按顺序指定列名及其对应的值。但是，如果您要为表中的所有列指定值，则无需指定列名——但提供的值必须与表中列的顺序一致。

打开 MySQL 命令行客户端窗口，运行以下命令：创建一个名为 `jquerydb` 的 MySQL 数据库，并在该数据库中创建一个名为 `users` 的表。`users` 表包含三列：电子邮件地址、密码和用户名。

```sql
mysql> CREATE DATABASE jquerydb;
mysql> USE jquerydb;
mysql> CREATE TABLE users (
    email_address VARCHAR(50) NOT NULL,
    password VARCHAR(15) NOT NULL,
    user_name VARCHAR(50),
    PRIMARY KEY (email_address));
mysql> SHOW TABLES;
mysql> SELECT * FROM users;
mysql> INSERT INTO users VALUES ('bintu@yahoo.com', 'gold123', 'bintu');
mysql> INSERT INTO users VALUES ('chirag@gmail.com', 'chirag123', 'chirag');
mysql> SELECT * FROM users;
+------------------+-----------+-----------+
| email_address    | password  | user_name |
+------------------+-----------+-----------+
| bintu@yahoo.com  | gold123   | bintu     |
| chirag@gmail.com | chirag123 | chirag    |
+------------------+-----------+-----------+
2 rows in set (0.00 sec)
```

MySQL 命令执行时的截图如图 10-8 和 10-9 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig9_HTML.jpg](img/192218_2_En_10_Fig9_HTML.jpg)

**图 10-9** — 显示表、运行 Select 和 Insert SQL 语句的截图

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig8_HTML.jpg](img/192218_2_En_10_Fig8_HTML.jpg)

**图 10-8** — 创建数据库和表的截图

下一步是创建一个用于用户界面的 HTML 文件。以下是要求用户输入其电子邮件地址和密码的 HTML 代码。

**Ajaxphp3.html**

```html
输入您的电子邮件地址
输入您的密码
```



```html
在 HTML 代码中可以看到定义了一个`<form>`，在表单内定义了两个标签和两个输入框。两个标签显示的文本用于引导用户在相邻的输入框中输入电子邮件地址和密码。两个输入框分别用于输入电子邮件地址和密码，并且分别被赋予了`email`类和`passwd`类。

两个输入框下方是一个提交按钮，点击该按钮时会发起 AJAX 请求。提交按钮下方是一个 id 为`response`的`<div>`元素，用于在 AJAX 请求成功时显示服务器发送的结果。

以下是用于发起 AJAX 请求、调用服务器上的 PHP 脚本并获取服务器返回结果的 jQuery 代码。

**Ajaxphp3jq.js**

```jquery
$(document).ready(function() {
  $('#submit').click(function () {
    var emailaddr = $('.email').val();
    var pwd = $('.passwd').val();
    var data='email='+emailaddr+'&password='+pwd;
    $.ajax({
      type:"GET",
      url:"authenticate.php",
      data:data,
      success:function(html) {
        $("#response").html(html);
      }
    });
    return false;
  });
});
```

当点击提交按钮时，会获取用户输入的电子邮件地址并将其赋值给`emailaddr`变量。用户输入的密码会被获取并赋值给`pwd`变量。用户名和密码被组合成“名称-值”对并赋值给`data`变量。然后发起一个 AJAX 请求，将`data`变量中的电子邮件地址和密码传递给服务器上的 PHP 脚本`authenticate.php`。如果 AJAX 请求成功，将调用`success`选项中的回调函数。服务器发送的结果会赋值给回调函数的`HTML`参数。`HTML`参数中的服务器返回内容通过 id 为`response`的`<div>`元素显示在屏幕上。

以下是建立与 MySQL 数据库连接并将用户输入的电子邮件地址和密码与 MySQL 表中的数据进行比较的 PHP 脚本。

**Authenticate.php**

```php
<?php
  $host = "localhost";
  $user = "root";
  $password = “”;
  $database = “test”;
  $con = mysqli_connect($host, $user, $password, $database);
  if (mysqli_connect_errno()) {
    echo "Connection failed: " . mysqli_connect_error() . "<br/>";
  }
  $email = trim($_GET['email']);
  $passwd = trim($_GET['password']);
  $result = mysqli_query($con, "SELECT user_name FROM users WHERE email='$email' AND password='$passwd'");
  $results = $result;
  if ($results) {
    if (mysqli_num_rows($results) > 0) {
      while ($row = mysqli_fetch_array($results, MYSQLI_ASSOC)) {
        extract($row);
        echo 'Welcome ' . $user_name. ' !';
      }
    } else {
      echo "Invalid email address or password";
    }
  } else {
    echo "Sorry database table not found or access is denied";
  }
?>
```

该 PHP 脚本使用了多个方法，例如 `trim()`、`mysqli_connect()`、`die()`、`mysqli_query()` 和 `mysqli_num_rows()`。我们先快速了解一下这些方法。

### `trim()`

`trim()` 函数用于移除字符串两侧的空白字符及其他预定义的字符。

**语法**

```
trim(string, char_to_remove)
```

- `string` 表示需要移除空白字符的字符串。
- `char_to_remove` 表示要从字符串中移除的字符。该参数是可选的，如果不使用，则会移除以下所有字符：
  - `“\0”`（空字符）
  - `“\t”`（制表符）
  - `“\n”`（换行符）
  - `“\x0B”`（垂直制表符）
  - `“\r”`（回车符）
  - `“ ”`（空格）

### `mysqli_connect()`

`mysqli_connect` 用于打开一个到 MySQL 服务器的新的连接。

**语法**

```
mysqli_connect(host, user_name, password, database, port, socket)
```

- `host` 表示主机名。也可以指定主机的 IP 地址。如果使用本地服务器，可以使用关键字 `localhost`。该参数是可选的。
- `user_name` 表示一个有效的 MySQL 用户名。该参数是可选的，通常使用 `root` 作为用户名。
- `password` 表示 MySQL 密码。
- `database` 表示要连接的数据库。
- `port` 表示连接 MySQL 服务器的端口号。该参数是可选的。
- `socket` 表示要使用的套接字或命名管道。该参数是可选的。

### `die()`

`die()` 方法用于输出错误信息并退出当前脚本。

**语法**

```
die(message)
```

`message` 参数包含要显示的文本。该参数是可选的。

### `mysqli_query()`

`mysqli_query()` 方法用于对数据库执行指定的查询。

**语法**

```
mysqli_query(connection, query)
```

- `connection` 指定要使用的 MySQL 连接。
- `query` 指定要执行的查询字符串。

### `mysqli_num_rows()`

`mysqli_num_rows()` 函数用于返回结果集中的行数。

**语法**

```
mysqli_num_rows(result)
```

- `result` 是由 `mysqli_query()` 返回的结果集标识符。
```



*   `connection_link` 表示要使用的 MySQL 连接
*   `query_string` 表示 SQL 查询字符串
*   `result_mode` 是可选的，用于确定 MySQL 服务器如何返回结果。可以使用以下常量：
    *   `MYSQLI_STORE_RESULT`（默认）返回一个带有缓冲结果集的 `mysqli_result` 对象。
    *   `MYSQLI_USE_RESULT` 返回一个带有非缓冲结果集的 `mysqli_result` 对象。在所有行被提取之前，连接线将一直处于忙碌状态，并且所有后续调用都会导致错误。因此，必须从服务器提取所有行，或者通过调用 `mysqli_free_result()` 丢弃结果集。
    *   `MYSQLI_ASYNC` 查询是异步执行的，不会立即返回结果集。使用 `mysqli_poll()` 函数来获取结果。

```
mysqli_query(connection_link, query_string, result_mode)
```

`mysqli_num_rows()`：`mysqli_num_rows()` 函数返回结果集中的行数。它常用于确定数据库中是否存在所需的数据。

### 语法

```
mysqli_num_rows(result_set);
```

`result_set` 参数表示由 fetch 查询函数（如 `mysqli_query()`）返回的结果集。

当 HTML 程序运行时，你会看到一个提示用户输入电子邮件地址和密码的屏幕。输入电子邮件地址和密码后，当用户点击提交按钮时，一个 AJAX 请求会调用服务器上的 PHP 脚本。在 PHP 脚本中，通过 PHP 超全局变量 `$_GET` 来访问通过 `data` 变量发送的电子邮件地址和密码。传递给 PHP 脚本的电子邮件地址和密码会被访问并赋值给 `emailaddr` 和 `pswd` 变量。

通过传递 `userid`、`root` 和密码来建立与 `jquerydb` MySQL 数据库的连接。建立与 MySQL 数据库的连接后，执行 SQL `SELECT` 语句，以在 `users` 表中查找与提供的电子邮件地址和密码匹配的行。如果在 `users` 表中未找到该行，则向客户端浏览器返回一条消息“无效的电子邮件地址或密码”（见图 10-10(a)）。如果在 `users` 表中找到与提供的电子邮件地址和密码匹配的任何行，则会将一条欢迎消息以及用户名（从 `users` 表中获取）发送回客户端浏览器进行显示，如图 10-10(a) 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig10_HTML.jpg](img/192218_2_En_10_Fig10_HTML.jpg)

**图 10-10** (a) 当在 `users` 表中未找到该行时，出现“无效的电子邮件地址或密码”消息。(b) 如果在用户表中找到匹配的行，则会显示欢迎消息以及用户名。

## 10.9 验证用户名

### 问题
你想让用户输入一个名字，并且你想使用服务器端脚本来确认该字段未被留空。如果用户在姓名字段中未输入任何内容，他们应该收到一条错误消息。

### 解决方案
首先创建一个 HTML 文件，显示一个标签：“输入你的姓名”，一个输入文本字段和一个提交按钮。HTML 文件内容可能如下所示。

**validateuser.html**

```
<html>
    <body>
        <label>Enter your Name</label>
        <input type="text" class="uname" />
        <span class="error"></span>
        <input type="submit" id="submit" />
    </body>
</html>
```

你可以看到，输入文本字段被分配了 `uname` 类，以便通过 jQuery 代码访问它。在输入文本字段之后是一个空的、`error` 类的 span 元素。此 span 元素的文本由服务器生成的响应分配——如果用户将输入文本字段留空。为了指定输入文本字段标签的宽度和错误消息的颜色，你需要在样式表文件中编写一些样式规则。

**stylesuservalidate.css**

```
.label {float: left; width: 120px; }
.uname {width: 200px; }
.error { color: red; padding-left: 10px; }
#submit { margin-left: 125px; margin-top: 10px;}
```

以下是调用服务器端脚本的 jQuery 代码，该脚本将用户输入的姓名作为参数传递给 `validateuser.php`，并在用户将姓名字段留空时显示错误消息。

**validateuserjq.js**

```
$(document).ready(function() {
    $('.error').hide();
    $('#submit').click(function () {
        var name = $('.uname').val();
        var data='uname='+name;
        $.ajax({
            type:"POST",
            url:"validateuser.php",
            data:data,
            success:function(html) {
                $('.error').show();
                $('.error').text(html);
            }
        });
        return false;
    });
});
```

`validateuser.php` 脚本文件位于服务器上。它检查用户的姓名是否未被留空。代码如下所示。

**validateuser.php**

```
<?php 
    if(empty($_POST["uname"])){
        echo "This field cannot be blank";
    }
?>
```

### 工作原理
你从隐藏 `error` 类的 span 元素开始编写上面看到的 jQuery 代码，并为分配了 `submit` id 的提交按钮附加一个点击事件。然后，你检索用户在输入文本字段（`uname` 类）中输入的名称，并将其存储在 `name` 变量中。该变量存储一个字符串 `uname=name`，其中 `name` 保存用户输入的名称。这个 `data` 变量被发送到服务器，分配给 `validateuser.php` 脚本文件（假定该文件已存在于服务器上），以确认名称未被留空。

你通过 `ajax()` 方法发起请求，在其中指定你将使用的请求方法是 POST，并且在服务器上执行的脚本文件名称是 `validateuser.php`。你还指定要传递给脚本文件的参数包含在字符串 `data` 中。处理传递的数据后，你在 `validateuser.php` 中的代码生成输出，该输出由 JavaScript 文件在回调函数的 `html` 参数中接收。然后，脚本文件返回的响应（存储在 `html` 中）被分配给 `error` 类的 span 元素，以向用户显示服务器上脚本文件生成的错误响应。但是，在将响应 `html` 分配给 `error` 类的 span 元素之前，你首先使其可见，因为在代码开头你将其隐藏了。最后，你在点击事件中返回 `false`，以抑制浏览器的默认点击行为；也就是说，你希望它执行通过 jQuery 代码指定的操作，而不是其默认操作。

你还可以看到 PHP 脚本如何通过 `$_POST` 数组检索通过 `data` 参数传递的名称，并在发现其为空时，用错误消息 “This field cannot be blank” 进行响应，该消息显示在 `error` 类的 span 元素中。如果名称不为空，则不会生成任何响应。

如果输入文本字段留空，当你选择提交按钮时，你将看到显示的错误消息，如图 10-11 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig11_HTML.jpg](img/192218_2_En_10_Fig11_HTML.jpg)

**图 10-11** 当姓名字段为空时显示的错误消息

如果输入了有效姓名，则接受该姓名，不显示任何错误消息，如图 10-12 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig12_HTML.jpg](img/192218_2_En_10_Fig12_HTML.jpg)

**图 10-12** 姓名被接受且未显示错误消息

## 10.10 使用自动完成

### 问题
你想让用户在输入文本字段中输入姓名，以便在用户键入姓名的第一个字符时，出现一个建议框，显示所有以键入字符开头的姓名。你还希望建议框中显示的姓名具有悬停效果，以便当鼠标指针移过它们时，它们会高亮显示，并且点击的姓名会被插入到输入文本字段中。



### 解决方案

首先创建一个显示“Enter userid”（输入用户 ID）标签和输入文本字段的 HTML 文件。在输入文本字段下方，创建两个空的`div`元素，分别赋予类名`listbox`和`nameslist`。以下是 HTML 文件的内容。

`autocomplete.html`

```html
<!DOCTYPE html>
<html>
<head>
<title>自动补全</title>
<link rel="stylesheet" href="stylesautocomplete.css" />
<script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
<script src="autocompletejq.js"></script>
</head>
<body>
<label>Enter userid</label>
<input type="text" class="userid" />
<div class="listbox">
<ul class="nameslist">
</ul>
</div>
</body>
</html>
```

`listbox`类的`div`元素用于显示一个框，而`nameslist`类的`div`元素用于显示带有悬停效果的名字。接下来在`style.css`文件中定义应用于这两个`div`元素的样式规则。

`stylesautocomplete.css`

```css
.listbox {
position: relative;
left: 10px;
margin: 10px;
width: 200px;
background-color: #000;
color: #fff;
border: 2px solid #000;
}
.nameslist {
margin: 0px;
padding: 0px;
list-style:none;
}
.hover {
background-color: cyan;
color: blue;
}
```

以下 jQuery 代码用于实现：当用户在输入文本字段中键入第一个字符时，显示建议框；并且当用户点击建议框中的名字时，该名字会自动填入输入文本字段。

`autocompletejq.js`

```javascript
$(document).ready(function() {
$('.listbox').hide();
$('.userid').keyup(function () {
var uid = $('.userid').val();
var data='userid='+uid;
$.ajax({
type:"POST",
url:"autocompletescript.php",
data:data,
success:function(html) {
$('.listbox').show();
$('.nameslist').html(html);
$('li').hover(function(){
$(this).addClass('hover');
},function(){
$(this).removeClass('hover');
});
$('li').click(function(){
$('.userid').val($(this).text());
$('.listbox').hide();
});
}
});
return false;
});
});
```

服务器端的`autocomplete.php`脚本文件用于发送名字列表作为响应，其内容应如下所示。

`autocompletescript.php`

```php
<?php
echo 'Jackub';
echo 'Jenny';
echo 'Jill';
echo 'John';
?>
```

## 从数据库获取生成的名字

这个服务器端脚本有一个缺点：它只返回以字母`j`开头的名字。即使输入其他字符，它仍然生成以`j`开头的名字。你希望改为生成以用户输入的任意字符开头的名字。为此，你需要创建一个包含数百个名字的数据库和表。我创建了一个名为`autofill`的数据库（使用 MySQL 服务器），并在其中创建了一个包含名字信息的表。该表信息包含一个名字字段，你将向其中插入一些名字，这些名字以字母`a`到`z`开头。

`autocompletedbscript.php`

```php
<?php
$con = mysqli_connect("localhost","root","");
mysqli_select_db($con,"autofill");
$user_name = $_POST['userid'];
$result = mysqli_query($con,"select * from tbl_name where name like '$user_name%'");
while($row = mysqli_fetch_array($result))
{
echo '<li>' . $row['name'] . '</li>';
}
?>
```

### 工作原理

在样式表文件中，`listbox`样式规则设置了`position`属性值为`relative`，以便相对于其容器（未定义时通常是浏览器窗口）定位。`left`属性设置为`10px`，使建议框出现在距浏览器窗口左边界`10px`的位置。`Margin`属性设置为`10px`，以保持与上方输入文本字段`10px`的距离。`Width`属性设置为`200px`，使（显示在框内的）名字占据`200px`的宽度。`background-color`和`color`属性分别设置为`#000`和`#fff`，使框的背景变为黑色，名字以白色显示。`border`属性设置为`2px solid #000`，以便在建议框中显示的名字周围添加`2px`厚的实心黑色边框。

接着看 jQuery 代码：你在一开始隐藏了`listbox`类的`div`元素，因为你只想在用户在输入文本字段中输入字符时才显示它。你为输入文本字段（被赋予类名`userid`）绑定了`keyup()`事件，这样当用户松开键盘上的按键时，其事件处理函数就会被触发。然后你检索用户在`userid`类的输入文本字段中输入的字符，并将其存储在`uid`变量中；接着定义一个`data`变量，该变量存储字符串`userid=uid`，其中`uid`包含用户输入的第一个字符。这个`data`变量被发送到服务器，分配给（假定已存在于服务器上的）`autocomplete.php`脚本文件，以向用户显示建议框。

你通过`ajax()`方法发起实际请求，其中指定你将使用的请求方法为`POST`，并且在服务器上执行的脚本文件名为`autocompletescript.php`。要传递给脚本文件的参数包含在字符串`data`中。处理完传递的数据后，脚本文件（服务器上的`autocompletescript.php`）生成输出，该输出在回调函数的`HTML`参数中被 jQuery 文件接收。然后你使`listbox`类的`div`元素可见，以便在其中显示名字。

你还将脚本文件返回的响应（存储在`HTML`中）赋给`nameslist`类的`div`元素。脚本文件随后以列表项的形式返回几个名字。接下来，你为脚本文件返回的名字（以列表项形式）绑定`hover`事件。在此事件中，当鼠标指针移到名字上时，你为名字（以列表项形式）添加上`hover`样式规则中定义的样式属性，使其以蓝字显示在青色背景上。当鼠标指针移开时，你也会移除名字上的`hover`样式属性。

你为列表项中的名字绑定`click`事件，使被点击的名字出现在`userid`类的输入文本字段中，并隐藏包含名字的建议框。在`click`事件中返回`false`，以阻止浏览器的默认点击行为，因为你希望它执行 jQuery 代码指定的操作，而不是默认操作。

可以看到，PHP 代码只是生成几个列表项形式的名字，发送回 jQuery 文件。如果用户只输入`j`字符（作为第一个字符），脚本会发送几个以`j`开头的名字。为了让这个脚本能生成以用户输入的任意字符（从`a`到`z`）开头的名字，你需要一个包含数百个名字的数据库。你很快会了解如何与此类数据库交互，但目前，执行后你会看到一个“Enter user id”输入文本字段。当用户输入一个字符时，服务器发送的名字会显示在建议框中，如图 10-13 所示。



![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig13_HTML.jpg](img/192218_2_En_10_Fig13_HTML.jpg)

**图 10-13** 在输入文本字段中输入单个字符时出现建议框

您可以将鼠标指针悬停在任意名称上。您可能还会观察到悬停的名称会高亮显示，如图 10-14 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig14_HTML.jpg](img/192218_2_En_10_Fig14_HTML.jpg)

**图 10-14** 悬停时可用的选项会高亮显示

点击某个名称会将其显示在输入文本字段中，如图 10-15 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig15_HTML.jpg](img/192218_2_En_10_Fig15_HTML.jpg)

**图 10-15** 点击的选项出现在输入文本字段中

让我们来审视一下数据库解决方案。我使用了`jquerydb`数据库和 10-8 节中创建的`users`表。为了在输入字符时显示用户名，我在`users`表中又插入了几行数据。以下是向`users`表插入几行数据所执行的 SQL 命令列表。在插入行之前，我们先看一下选择数据库和显示表中现有行的 SQL 语句。

```
mysql> show databases;
+--------------------+
| Database           |
+--------------------+
| information_schema |
| jquerydb           |
| mysql              |
| performance_schema |
| sys                |
+--------------------+
5 rows in set (1.21 sec)
mysql> use jquerydb;
Database changed
mysql> select * from users;
+------------------+-----------+-----------+
| email_address    | password  | user_name |
+------------------+-----------+-----------+
| bintu@yahoo.com  | gold123   | bintu     |
| chirag@gmail.com | chirag123 | chirag    |
+------------------+-----------+-----------+
2 rows in set (0.09 sec)
mysql> insert into users values('ben@gmail.com', 'ben777', 'ben');
Query OK, 1 row affected (0.44 sec)
mysql> insert into users values('bekky@yahoo.com', 'bekky123', 'bekky');
Query OK, 1 row affected (0.15 sec)
mysql> insert into users values('bittu@yahoo.com', 'bitty555', 'bittu');
Query OK, 1 row affected (0.05 sec)
mysql> select * from users;
+------------------+-----------+-----------+
| email_address    | password  | user_name |
+------------------+-----------+-----------+
| bekky@yahoo.com  | bekky123  | bekky     |
| ben@gmail.com    | ben777    | ben       |
| bintu@yahoo.com  | gold123   | bintu     |
| bittu@yahoo.com  | bitty555  | bittu     |
| chirag@gmail.com | chirag123 | chirag    |
+------------------+-----------+-----------+
5 rows in set (0.03 sec)
```

在向`jquerydb`数据库的`users`表中插入行之后，您就可以理解 PHP 脚本`autocompletedbscript.php`中的代码了。首先，借助`$_POST`数组（因为请求是通过 HTTP POST 方法发送的）检索从 JavaScript 文件发送的字符（`data`参数），并将其存储在`$name`变量中。然后，您编写一个 SQL 查询，从`users`表中检索所有以`$name`（用户在输入文本字段中输入的字符）开头的`user_name`。执行 SQL 查询后，查询结果返回的行存储在`$results`数组中。接着，使用`while`循环逐一检索`$results`数组中存储的每个名称，并将每个`user_name`用`<li>`标签包裹后发送给 jQuery 文件，因为您希望以列表项的形式生成名称。

**注意：**您还可以缓存结果，并为每个用户会话在缓存上进行过滤。

现在，您可以在输入文本字段中键入任何字符，然后获取以该字符开头的名称。因此，如果您键入字符`b`，您将获得所有以字母`b`开头的名称，如图 10-16 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig16_HTML.jpg](img/192218_2_En_10_Fig16_HTML.jpg)

**图 10-16** 建议框中的选项根据在输入文本字段中键入的首字符而变化

## 10.11 导入 HTML

### 问题
您希望将另一个文件中的 HTML 内容导入到当前网页中。

### 解决方案
让我们创建一个包含一个段落元素和一个超链接的 HTML 文件。您希望仅在用户选择超链接时才导入内容。以下是该 HTML 文件。

**importhtml.html**

```
You are going to organize the Conference on IT on 2nd Feb 2022
Participants

```

该超链接被赋予了`list`类名，以便您可以通过 jQuery 代码访问它。在该超链接下方，有一个名为`message`的空`div`元素，您将用它来显示导入的 HTML 内容。您想要从中导入 HTML 内容的文件名为，例如，`namesinfo.htm`，其内容可能如下所示。

**namesinfo.html**

```
The list of the persons taking part in conference

Jackub
Jenny
Jill
John

We wish them All the Best
```

您可以看到，该 HTML 文件包含两个段落元素和一个列表项。以下是用于导入 HTML 内容的 jQuery 代码。

**importhtmljq.js**

```
$(document).ready(function() {
$('.list').click(function () {
$('#message').load('namesinfo.html');
return false;
});
});
```

### 仅导入所需元素
您也可以仅从导入的文件中导入所需的 HTML 元素。因此，在以下 jQuery 代码中，您仅从`namesinfo.html`文件中导入列表项（而不导入段落元素）。

**importdesiredhtmljq.js**

```
$(document).ready(function() {
$('.list').click(function () {
$('#message').load('namesinfo.html li');
return false;
});
});
```

### 工作原理
在您开始理解 jQuery 代码之前，让我们先了解一下`load()`方法的作用以及它在前面代码中的用法。本质上，该函数从服务器添加指定的文件并返回其 HTML 内容，如下所示。

**语法**

`.load(url, parameters, callback function)`

- `url`是定义服务器端脚本文件位置的字符串。
- `parameters`包含您希望传递给服务器端脚本文件进行某些处理的数据。
- `callback`函数是在请求成功时执行的函数。

**注意：** 在 Internet Explorer 中，`load()`方法会缓存加载的文件。

jQuery 代码首先将`click`事件附加到`list`类的超链接上，在其事件处理函数中，您加载`namesinfo.htm`文件的 HTML 内容并将其分配给`div`元素`message`。您在`click`事件中返回`false`以抑制浏览器的默认点击行为，因为您希望它执行通过 jQuery 代码指定的操作，而不是其默认操作。

最初，网页包含一个段落元素和一个文本为“Participants”的超链接（见图 10-17）。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig17_HTML.jpg](img/192218_2_En_10_Fig17_HTML.jpg)

**图 10-17** 带有超链接的原始网页

选择超链接后，内容（由两个段落元素和列表项组成）会从`namesinfo.htm`文件导入到当前网页中，如图 10-18 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig18_HTML.jpg](img/192218_2_En_10_Fig18_HTML.jpg)

**图 10-18** 从其他 HTML 文件导入内容后的网页

当仅导入所需元素时，您可以看到在`load()`方法中，`namesinfo.htm`文件后面跟着`li`，以声明您只想导入`namesinfo.htm`文件中存在的列表项。因此，当您单击“Participants”超链接时，只会显示导入到`div`元素`message`中的列表项（见图 10-19）。



![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig19_HTML.jpg](img/192218_2_En_10_Fig19_HTML.jpg)

**图 10-19** 从另一个 HTML 文件导入列表项后的网页

## 10.12 获取 XML 数据

### 问题
你有一个包含若干学生信息的 XML 文件。希望以异步方式将该 XML 文件中的信息导入到当前网页。该 XML 文件使用一些自定义标签来组织信息。

### 解决方案
首先创建一个 HTML 文件，其中包含一个段落元素、一个提交按钮和一个空的 `div` 元素。该 HTML 文件应如下所示。

**gettingxml.html**

```
<!DOCTYPE html>
<html>
<head>
    <title>获取 XML 数据</title>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script src="gettingxmljq.js"></script>
</head>
<body>
    <p>要查看从 XML 文件中提取的学生姓名，请单击下方按钮：</p>
    <button id="submit">提交</button>
    <div id="message"></div>
</body>
</html>
```

段落元素以友好方式向用户显示消息，你希望用户在准备好时选择提交按钮。然后，将 XML 文件中的信息导入并显示在 `div` 元素 `message` 中。假设 XML 文件名为 `student.xml`，其 XML 内容可以如下所示。

**student.xml**

```
<?xml version="1.0" encoding="UTF-8"?>
<school>
    <student>
        <roll>1</roll>
        <first-name>Anil</first-name>
        <last-name>Sharma</last-name>
        <address>
            <street>22/10 Sri Nagar Road</street>
            <city>Ajmer</city>
            <state>Rajasthan</state>
        </address>
        <marks>78</marks>
    </student>
    <student>
        <roll>2</roll>
        <first-name>Manoj</first-name>
        <last-name>Arora</last-name>
        <address>
            <street>H.No 11-B Alwar Gate</street>
            <city>Ajmer</city>
            <state>Rajasthan</state>
        </address>
        <marks>85</marks>
    </student>
</school>
```

用于导入 XML 标签 `first-name` 中存储的信息，并在当前网页中以列表项形式显示的 jQuery 代码如下所示。

**gettingxmljq.js**

```
$(document).ready(function() {
    $('#submit').on("mousedown", function(event) {
        $.ajax({
            type: "GET",
            url: "student.xml",
            dataType: "xml",
            success: function(sturec) {
                var stud = "<ul>";
                $(sturec).find('student').each(function() {
                    var name = $(this).find('first-name').text();
                    stud += "<li>" + name + "</li>";
                });
                stud += "</ul>";
                $('#message').append(stud);
            }
        });
        return false;
    });
});
```

#### 从 XML 文件中显示编号、名字和成绩
在查看上述代码如何工作之前，值得简要说明一下，你可以非常轻松地修改 jQuery 代码以检索其他标签中的文本。以下代码从 `<roll>`、`<first-name>`、`<last-name>` 和 `<marks>` 标签中检索文本。

**retrievespecificjq.js**

```
$(document).ready(function() {
    $('#submit').on("mousedown", function(event) {
        $.ajax({
            type: "GET",
            url: "student.xml",
            dataType: "xml",
            success: function(sturec) {
                var stud = "<table border='1'><tr><th>编号</th><th>姓名</th><th>成绩</th></tr>";
                $(sturec).find('student').each(function() {
                    var roll = $(this).find('roll').text();
                    var fname = $(this).find('first-name').text();
                    var lname = $(this).find('last-name').text();
                    var marks = $(this).find('marks').text();
                    stud += "<tr><td>" + roll + "</td><td>" + fname + " " + lname + "</td><td>" + marks + "</td></tr>";
                });
                stud += "</table>";
                $('#message').append(stud);
            }
        });
        return false;
    });
});
```

### 原理
首先，你为提交按钮附加一个 `mousedown`（即鼠标点击事件），然后通过 `ajax()` 方法发起请求，在该方法中指定请求方法为 `GET`，服务器上 XML 文件的 URL 为 `student.xml`。你还将 `dataType` 键的值设置为 `xml`，以表明该 URL 包含 XML 格式的数据。

从 XML 文件（假设存在于服务器上）加载的信息以服务器生成的响应形式返回给 JavaScript 文件，并在回调函数的参数中接收。这里的 `sturec` 是一个对象数组，每个元素包含以下标签：`<school>`、`<student>`、`<roll>`、`<name>`、`<first-name>`、`<last-name>`、`<address>`、`<street>`、`<city>`、`<state>` 和 `<marks>`。这些对应于 XML 文件中的标签。

你初始化一个变量，并将其赋值为 `<ul>` 标签，因为你希望以无序列表的形式将响应（学生的名字）发送到网页。`sturec` 中接收到的信息包含多个标签，你只想以列表项的形式将 `<first-name>` 标签中的内容返回给网页。

因此，你首先在 `sturec` 中找到 `<student>` 标签，并使用 `each()` 方法逐一解析 `sturec` 中的每条学生记录。在 `<student>` 标签中，搜索 `<first-name>` 标签，检索其文本并存储在 `name` 变量中。这样做的结果是，每个学生的 `<first-name>` 标签中的文本都被提取出来。

名字被嵌套在 `<li>` 和 `</li>` 标签之间，以使其显示为列表项，并拼接到 `stud` 变量中。最后，你将 `stud` 变量中的内容赋值给用于显示的 `message` 的 `div` 元素。

与往常一样，你在点击事件中返回 `false`，以抑制浏览器的默认点击行为。你希望该事件通过 jQuery 代码指定的方式执行操作，而不是默认操作。执行时，网页最初会显示段落元素和提交按钮，如图 10-20 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig20_HTML.jpg](img/192218_2_En_10_Fig20_HTML.jpg)

**图 10-20** 带有文本消息和提交按钮以导入 XML 内容的初始网页

选择提交按钮后，所有学生（在 XML 文件中）的名字将以列表项形式显示，如图 10-21 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig21_HTML.jpg](img/192218_2_En_10_Fig21_HTML.jpg)

**图 10-21** 以列表项形式导入的 XML 文件 `first-name` 标签内容

当修改代码后，`<roll>`、`<first-name>`、`<last-name>` 和 `<marks>` 标签中的文本内容也被检索，并嵌套在 `<tr>` 和 `<td>` 标签中，以表格形式显示。执行后，你将得到所有学生的编号、姓名和成绩的表格，如图 10-22 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig22_HTML.jpg](img/192218_2_En_10_Fig22_HTML.jpg)

**图 10-22** 以表格形式从 XML 文件导入的标签：`roll`、`first-name`、`last-name` 和 `marks`

## 10.13 分页表格

### 问题
你想从 MySQL 服务器的表中检索一些学生信息，并希望分页显示。要求每页显示五条记录。

### 解决方案
首先，创建一个 HTML 文件，其中包含一个空的 `div` 元素 `message`，用于分页显示学生记录表。该 HTML 文件应如下所示。

**paginatingtable.html**

```
<!DOCTYPE html>
<html>
<head>
    <title>分页表格</title>
    <script src="https://ajax.googleapis.com/ajax/libs/jquery/3.5.1/jquery.min.js"></script>
    <script src="paginatingtablejq.js"></script>
</head>
<body>
    <div id="message"></div>
</body>
</html>
```

以下 jQuery 代码用于将表的行分页，每页五行，并在点击页码时显示相应的行。

**paginatingtablejq.js**



```javascript
$(document).ready(function() {
$.ajax({
type:"POST",
url:"getusersrec.php",
success:function(html) {
$('#message').html(html);
var rows=$('table').find('tbody tr').length;
var no_rec_per_page=5;
var no_pages=Math.ceil(rows/no_rec_per_page);
var $pagenumbers=$('');
for(i=0;i'+(i+1)+'').appendTo($pagenumbers);
}
$pagenumbers.insertBefore('table');
$('.page').hover(function(){
$(this).addClass('hover');
}, function(){
$(this).removeClass('hover');
});
$('table').find('tbody tr').hide();
var tr=$('table tbody tr');
for(var i=0;i<=no_rec_per_page-1;i++)
{
$(tr[i]).show();
}
$('span').click(function(event){
$('table').find('tbody tr').hide();
for(i=($(this).text()-1)*no_rec_per_page;i<=$(this).text()*no_rec_per_page-1;i++)
{
$(tr[i]).show();
}
});
}
});
});
```

可以看到，你通过`ajax()`方法发起请求，其中指定请求方法为`POST`，服务器端脚本文件的 URL 为`getstudrec.php`。该服务器端脚本文件生成的所有学生记录响应会返回给 JavaScript 文件，并在回调函数的`HTML`参数中接收。然后，你将服务器响应（`HTML`）赋值给`div`元素`message`进行显示。以下是`getusersrec.php`脚本文件的代码。

**getusersrec.php**

```php
<?php
$connection = mysqli_connect("localhost", "root", "", "jquerydb");
if (isset($_POST['click'])) {
$query = mysqli_query($connection, "select * from users");
$results = mysqli_query($connection, $query);
echo '<table border="1">';
echo '<tr>';
echo '<th>User Name</th><th>Password</th><th>Email Address</th>';
echo '</tr>';
echo '<tr>';
while ($row = mysqli_fetch_array($results, MYSQLI_ASSOC)) {
extract($row);
echo '<td>' . $user_name . '</td><td>' . $password . '</td><td>' . $email_address . '</td>';
}
echo '</tr>';
echo '</table>';
}
?>
```

要为页码应用悬停效果并为其分配间距，你需要在样式表文件中定义两条样式规则，如下所示。

**stylepaginating.css**

```css
.hover { background-color: #00f; color: #fff; }
.page { margin: 5px; }
```

### 工作原理

在服务器端脚本中，你首先连接 MySQL 服务器并选择`jquerydb`数据库。然后编写 SQL 查询，从`users`表中检索所有用户的用户名、密码和电子邮件地址。接着执行 SQL 查询，查询结果中返回的表格行会存储在`$results`数组中。

`.hover`样式规则包含`background-color`和`color`属性，分别设置为`#00f`和`#fff`值，以便将悬停页码的背景颜色变为蓝色，前景颜色变为白色。`.page`样式规则包含`margin`属性，设置为`5px`，以便在页码之间创建`5px`的间距。

在 jQuery 代码中，你通过`ajax()`方法发起请求，其中指定请求方法为`POST`，服务器端脚本的 URL 为`getusersrec.php`。服务器端脚本文件生成的响应会返回给 JavaScript 文件，并在回调函数的`HTML`参数中接收。请注意，这里的`HTML`是一个用户行数组，因此它是一个用户记录表格（包含关于用户名、密码和电子邮件地址的用户数据）。

服务器端脚本生成的响应被赋值给`div`元素`message`，用于在屏幕上显示记录表格。为此，你需要计算行数（嵌套在`tbody`元素内的`tr`元素数量），并将计数存储在变量`rows`中。假设你希望每页显示五行，并将`no_rec_per_page`变量的值初始化为`5`。

通过将总行数除以每页想要显示的记录数，可以计算出总页码数。页码总数被赋值给`no_pages`变量。你定义`div`元素`page`并将其赋值给`$pagenumbers`变量。然后借助`for`循环，创建若干`span`元素（数量与页码数相同），这些元素包含页码序列（即`1`、`2`、`3`……），并且`span`元素被赋予`page`类，以便选择器`page`类中定义的样式属性自动应用于所有页码。最后，所有包含页码的`span`元素被追加到 id 为`pages`的`div`元素中。你将存储在`$pagenumbers`变量中的`div`元素`pages`插入到`table`元素之前，这样页码就会显示在表格上方。

在页码（`pages`类的`span`元素）的悬停事件中，你会看到当鼠标指针移过时，通过操作`.hover`样式规则中定义的属性来高亮显示页码，这些属性应用于页码。在该事件中，分别将背景和前景颜色更改为蓝色和白色。当没有悬停时，则移除这些样式属性及相关视觉效果。

然后你隐藏表格的所有行（即嵌套在`tbody`元素内的`tr`元素），只保留列标题可见，并检索表格的所有行，将其存储在`tr`变量中。请记住，`tr`是一个包含所有表格行的数组，因此你使用`for`循环显示表格的前五行。

将点击事件附加到`span`元素上，以便显示表格的所有页码和隐藏行，只留下列标题。最后，使用`tr`数组显示用户点击的页码范围内的行。执行时，你会看到表格的前五行以及顶部的页码，如图 10-23 所示。

![../images/192218_2_En_10_Chapter/192218_2_En_10_Fig23_HTML.jpg](img/192218_2_En_10_Fig23_HTML.jpg)

**图 10-23** 表格与顶部页码一同显示



## 10.14 本章小结

在本章中，你学习了 AJAX 如何在后台异步完成处理。你学习了从服务器返回单行和多行文本。你还学习了使用 JSON 返回名称/值对、从服务器返回包含文本的 JSON 对象，以及显示图像的 JSON 对象。你还学习了使用 AJAX 转换字符串的大小写、显示所选产品的价格，以及使用 AJAX 对用户进行身份验证。

下一章的重点是创建插件、使插件可链式调用，以及向插件传递自定义选项。你还将学习使用内置插件，如 Magnific Popup 插件、iCheck 插件、blueimp Gallery 插件和验证插件，来实现图片轮播、格式化复选框和单选按钮，以及验证表单。

