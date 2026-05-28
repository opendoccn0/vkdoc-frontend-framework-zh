# 2. 数组与迭代

在本章中，你将学习如何使用数组以及在数组中搜索所需信息的不同迭代技术。我们将涵盖以下内容：
* 排序数组
* 将数组拆分为二
* 从数值数组中搜索并显示所需值
* 连接两个数组
* 在字符串数组中搜索所需信息
* 操作数组元素
* 将数值数组转换为字符串并查找其子字符串
* 创建对象数组并显示内容
* 使用关联数组
* 对对象数组进行排序

## 2.1 排序数组

### 问题

你有一个元素数组，希望按所需顺序对其进行排序。

### 解决方案

以下是一个包含 `<div>` 元素和无序列表的 HTML 文件：

**Sortarray.html**

```html
<html>
<head>
<title>JQuery 示例</title>
</head>
<body>
<div>元素已排序</div>
<ul class="sorted">
</ul>
</body>
</html>
```

在上述代码中，定义了一个 `<div>` 元素和一个无序列表，并为该列表分配了类 `sorted`。通过 `<div>` 元素显示一段文本，通过无序列表显示排序后的电子产品项目。

按升序对数组元素进行排序并将其显示在屏幕上的 jQuery 代码如下：

**Sortarrayjq.js**

```javascript
$(document).ready(function() {
var items=["电视机", "冰箱", "相机", "手机", "笔记本电脑" ]
items.sort();
$('div').text("以下是待售的 " +  items.length + " 种电子产品");
for (var i = 0; i < items.length; i++) {
  $('ul.sorted').append("<li>" + items[i] + "</li>");
}
});
```

在上述 jQuery 代码中，使用了一些方法，例如 `sort()`、`append()` 以及 `length` 属性，因此我们先来了解它们。

### `sort()`

顾名思义，`sort()` 方法会对数组元素进行原地排序。默认情况下，元素将按升序排序。此方法会直接对原始数组进行排序：

**语法：**

```javascript
array.sort(compare_function)
```

其中 `compare_function` 是可选的，用于定义排序顺序。

**示例：**

```javascript
array.sort(function(a,b){
return a-b;
});
```

比较函数可能返回值 <0、=0 或 >0。
* 当返回值 <0 时，表示第二个值大于第一个值，因此在数组中会向后移动。
* 当返回值 >0 时，表示第一个值更大，因此在数组中会向后移动。
* 当返回值 =0 时，两个值相等，顺序不会改变。

### `append()`

`append()` 方法会在每个所选元素的末尾插入指定的信息。

**语法：**

* `info` 参数表示需要插入的数据。该数据可以是简单的 HTML 元素或 jQuery 对象。
* `function(index,html)` 其中 `function` 参数返回要插入的数据，`index` 参数指向元素的位置，`html` 返回所选元素的 HTML 内容。

```javascript
$(selector).append(info,function(index,html))
```

### `length` 属性

`length` 属性用于统计指定 jQuery 对象中元素的数量并返回该值。

**语法:**

```javascript
$(selector).length
```

其中 `selector` 是需要确定其计数的 jQuery 对象。

### 工作原理

定义了一个名为 `items` 的字符串数组，并为其分配了某些电子商品。调用 `sort` 方法，数组 `items` 按字母顺序排列。使用 `text()` 方法，通过 `<div>` 元素显示一条文本消息，指示待售电子商品的数量。使用 `for` 循环逐一访问数组的每个元素，并以无序列表的列表项形式显示，如图 2-1 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig1_HTML.jpg](img/192218_2_En_2_Fig1_HTML.jpg)

**图 2-1** 商品数量及其排序顺序

为了反转排序（即以相反字母顺序排列商品），在 `items.sort()` 方法之后，添加以下语句：

```javascript
items.reverse();
```

接下来简要介绍 `reverse()` 方法。

### `reverse()`

`reverse()` 方法反转数组中元素的顺序。数组本身会被修改。

**语法：**

```javascript
array.reverse()
```

添加 `reverse()` 方法后，你将得到如图 2-2 所示的输出。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig2_HTML.jpg](img/192218_2_En_2_Fig2_HTML.jpg)

**图 2-2** 显示商品数量，商品按相反顺序显示

> **注意**
> `items.sort()` 对于数值数组不会给出正确结果，因为 125 会被认为小于 45（以 1 开头的数字被认为小于以 4 开头的数字）。要排序数值数组，需要用以下语句替换 `items.sort` 语句：
> ```javascript
> items.sort(function(a,b){
>   return a-b;
> });
> ```

以下是完整的 jQuery 代码：

```javascript
$(document).ready(function() {
    var items = [67,51,125,39,84,44];
    items.sort(function(a,b){
        return a-b;
    });
    $('div').text("Following are the " + items.length + " numericals in ascending order");
    for (var i = 0; i < items.length; i++) {
        $('div').append("<li>" + items[i] + "</li>");
    }
});
```

运行程序，你将得到按升序排序的数值数组，如图 2-3 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig3_HTML.jpg](img/192218_2_En_2_Fig3_HTML.jpg)

**图 2-3** 显示数组长度，其元素按升序排列

---

## 2.2 将一个数组拆分为两个

### 问题

你有一个包含多个项目的数组，希望将其分成两个部分。

### 解决方案

以下是包含两对 `<div>` 和 `<p>` 元素的 HTML 文件：

**Splitarray.html**

在上述代码中，由于希望分别显示电子商品和服装商品，因此包含两对 `<div>` 和 `<p>` 元素。每个 `<div>` 元素将显示相应的标题（即其下方显示的是电子商品还是服装商品）。类似地，每个 `<p>` 元素用于显示相应的项目。为了区分这两个 `<div>` 元素，它们被分别分配了 `electronics` 和 `garments` 的 ID。同样，两个 `<p>` 元素被分别分配了 `electronics` 和 `garments` 的类。

用于初始化数组、拆分数组并分别显示其内容的 jQuery 代码如下：

**Splitarrayjq.js**

```javascript
$(document).ready(function() {
    var items=["Television", "Refrigerator", "Cameras", "Cell Phones", "Laptops", "Jeans", "Shirts", "Blazers"];
    electronics=items.splice(0,5);
    $('div#electronics').text("Following are the " + electronics.length + " electronic items for sale");
    $('p.electronics').html(electronics.join());
    $('div#garments').text("Following are the " + items.length + " garments for sale");
    $('p.garments').html(items.join());
});
```

在上述 jQuery 代码中，使用了 `splice()` 和 `join()` 方法，因此先快速了解这两个方法。

### `splice()`

`splice()` 方法用于向数组添加新元素或从数组中删除现有元素。该方法返回修改后的数组。

`语法：`

```
array.splice(location, number, items_to_insert )
```

- `location` 参数表示要添加或删除元素的起始下标或索引位置。如果该值为负数，则表示位置从数组末尾开始计算。

- `number` 参数指定要从指定位置删除的元素个数。

- `items_to_insert` 参数是一个用逗号分隔的项目列表，表示要插入到指定位置的元素。此参数为可选。

该方法会修改原数组，并返回被删除的元素列表。如果没有元素被删除，则返回一个空数组。

### `join()`

`join()` 方法将数组的元素连接起来，并以字符串形式返回。

`语法：`

```
array.join(separator)
```

其中 `separator` 参数是用于分隔数组各元素的分隔符。默认分隔符是逗号。该方法返回一个由所有连接元素组成的字符串，元素之间用指定的分隔符分隔。

### 工作原理

初始化 `items` 数组，并为其分配一些电子商品和服装商品。

由于数组 `items` 中的前五个元素是电子商品，因此使用 `splice()` 方法从 `items` 数组中提取前五个元素，并将它们赋值给另一个名为 `electronics` 的数组。应用 `splice()` 方法后，从第六个元素开始到末尾的元素将保留在 `items` 数组中（即服装商品保留在 `items` 数组中）。通过 ID 为 `electronics` 的 `<div>` 元素显示电子商品的数量。接着，通过类为 `electronics` 的 `<p>` 元素显示电子数组中的所有电子商品。类似地，通过 ID 为 `garments` 的 `<div>` 元素显示服装商品的数量。`items` 数组中的服装商品名称通过分配了 `garments` 类的 `<p>` 元素显示（见图 2-4）。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig4_HTML.jpg](img/192218_2_En_2_Fig4_HTML.jpg)

**图 2-4** 拆分数组，一个显示电子商品，另一个显示服装商品

如果你希望元素逐个垂直显示，可以在 `join()` 方法中传入 `<br/>` 作为参数。

> **注意**
>
> 在本实例中，你正在学习如何根据数组索引拆分数组。基于内容拆分数组将在本章后续部分介绍。

---

## 2.3 从数值数组中搜索并显示所需值

### 问题

你有一个包含一些值的数值数组，希望显示该数组中的前五个值，以及所有小于 5 的值。

### 解决方案

为了显示数组的所有元素、前五个元素以及值小于 5 的元素，在 HTML 文件中定义了三对 `<div>` 和 `<p>` 元素，如下所示：

**`Searchnumarr.html`**

由于你希望显示三类值（所有值、前五个值以及小于 5 的值），因此创建了三对 `<div>` 和 `<p>` 元素。这三个 `<div>` 元素被分别分配了 `allnums`、`first5` 和 `lessthan5` 的 ID。类似地，为了区分三个 `<p>` 元素，它们被分别分配了 `allnums`、`first5` 和 `lessthan5` 的类。

用于显示数组中的所有项目、前五个元素以及小于 5 的元素的 jQuery 代码如下：

**`Searchnumarrjq.js`**

```javascript
$(document).ready(function() {
var nums=[5,0,4,2,7,1,9,3,6,8]
$('div#allnums').text("Complete list");
$('p.allnums').html(nums.join(", "));
first5 =$.grep(nums, function( n, i ) {
return ( i<=4 );
});
$('div#first5').text("First 5 values");
$( "p.first5" ).text(first5.join( ", " ) );
lessthan5 =$.grep(nums, function( n, i ) {
return ( n<5 );
});
$('div#lessthan5').text("Values less than 5");
$( "p.lessthan5" ).text(lessthan5.join( ", " ) );
});
```

在上述 jQuery 代码中，使用了 `grep()` 方法，接下来我们来了解它的工作原理。

### `grep()`

`grep()` 方法用于搜索数组中满足过滤函数条件的元素。

`语法：`

```
jQuery.grep(array, function(value, location) [, invert])
```

- `array` 参数表示需要执行搜索的数组。

- `function(value, location)` 参数代表一个过滤函数，该函数包含两个参数：
    - `value` 指向当前数组元素。
    - `location` 指向当前元素的下标。

- `invert` 参数：如果忽略该参数，则返回一个包含所有使函数返回 `true` 的元素的数组。但如果将此参数设置为 `true`，则会进行反向操作，返回一个包含所有使函数返回 `false` 的元素的数组。

`grep()` 方法会返回满足过滤函数的元素，且不会影响原数组。

### 工作原理

定义一个名为 `nums` 的整数数组，并用几个整数值初始化。ID 为 `allnums` 的 `<div>` 元素被分配文本 **Complete list** 用于显示。`nums` 数组中的所有整数值通过被分配了 `allnums` 类的 `<p>` 元素显示。显示的元素用逗号分隔，并显示在同一行。如需在不同行显示数组元素，可将 `join()` 方法中的逗号替换为 `<br/>` 元素。

`grep()` 方法与 `filter` 函数结合使用，其中 `filter()` 函数设置的条件为 `i<=4`，因此它将从 `nums` 数组中提取索引值小于或等于 4 的元素，并赋值给数组 `first5`。数组 `first5` 中的元素将通过被分配了 `first5` 类的段落显示（见图 2-5）。

再次利用 `grep()` 方法与 `filter` 函数结合使用，此时 `filter()` 函数设置的条件为 `n<5`，因此 `filter` 函数将提取 `nums` 数组中值小于 5 的元素，并赋值给数组 `lessthan5`。`lessthan5` 数组中的元素将通过被分配了 `lessthan5` 类的段落显示，如图 2-5 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig5_HTML.jpg](img/192218_2_En_2_Fig5_HTML.jpg)

**图 2-5** 显示完整的数组、前五个值以及小于 5 的值

## 2.4 连接两个数组

### 问题

你有一个包含若干数值的数组。你想从中创建两个数组，一个包含所有能被 3 整除的数字，另一个包含能被 5 整除的数字。然后，你想将这两个数组合并为一个，使其包含能被 3 或 5 整除的数字。

### 解决方案

为了显示原始数组、包含能被 3 整除的元素的数组、包含能被 5 整除的元素的数组以及两个数组的连接结果，在 HTML 文件中定义了四对 `<div>` 和 `<p>` 元素：

**`Arrconcatenate.html`**

从上述代码中可以看到，定义了四对 `<div>` 和 `<p>` 元素，其中 `<p>` 元素用于显示内容，`<div>` 元素用于显示标题（即说明通过 `<p>` 元素显示的内容）。为了彼此区分，这些元素被分配了 ID：`allnums`、`divisibleby5`、`divisibleby3` 和 `divisibleby3or5`。

jQuery 首先从主数组中创建两个数组，一个包含能被 3 整除的元素，另一个包含能被 5 整除的元素，最后将这两个数组连接起来，形成一个包含能被 3 或 5 整除的元素的数组。完成上述任务的完整 jQuery 代码如下：

**`Arrconcatenatejq.js`**

```
$(document).ready(function() {
var nums=[5,0,4,2,7,1,9,3,6,8]
$('div#allnums').text("Complete list");
$('p.allnums').html(nums.join(", "));
divby5 =$.grep(nums, function( n, i ) {
return ( (n!=0) && (n%5==0 ));
});
$('div#divisibleby5').text("Values divisible by 5");
$( "p.divisibleby5" ).text(divby5.join( ", " ) );
divby3 =$.grep(nums, function( n, i ) {
return ( (n!=0) && (n%3==0) );
});
$('div#divisibleby3').text("Values divisible by 3");
$( "p.divisibleby3" ).text(divby3.join( ", " ) );
$.merge( divby3,divby5 )
//divby3or5=divby3.concat(divby5);
$('div#divisibleby3or5').text("Values divisible by 3 or 5");
$( "p.divisibleby3or5" ).text(divby3.join( ", " ) );
//$( "p.divisibleby3or5" ).text(divby3or5.join( ", " ) );
});
```

在上述 jQuery 代码中，使用了两个方法：`merge()` 和 `concat()`，让我们先快速了解它们。

### `merge()`

`merge()` 方法将两个数组的内容合并到第一个数组中。

**语法：**

```
$.merge( first_array, second_array )
```

其中，`first_array` 是目标数组，`second_array` 的元素将合并到其中。`second_array` 的内容保持不变。

### `concat()`

`concat()` 方法可用于连接两个字符串和数组。被连接的两个数组将保持不变，并返回连接后的版本。

**语法：**

```
concatenated_array = array1.concat(array2, ...)
```

其中，`array1`、`array2` 等是要连接的数组，连接后的数组（即合并的元素）被返回，并可被赋值给新数组。

### 工作原理

定义了一个名为 `nums` 的整数数组，包含若干数值。为了首先显示数字，通过 ID 为 `allnums` 的 `<div>` 元素显示标题 **Complete list**。在 `<div>` 元素下方，使用类为 `allnums` 的 `<p>` 元素显示 `nums` 数组中的所有数值。

要从 `nums` 数组中获取能被 5 整除的数字，我们使用带有 `filter` 函数的 `grep()` 方法，并在 `filter` 函数中使用 `%5` 表达式来查找能被 5 整除的数字。因此，所有能被 5 整除的数字都被从 `nums` 数组中提取出来，并赋值给名为 `divby5` 的数组。`divby5` 数组中的元素通过类为 `divisibleby5` 的 `<p>` 元素显示。这些元素的标题是通过 ID 为 `divisibleby5` 的 `<div>` 元素显示的文本 `Values divisible by 5`。

采用相同的过程，从 `nums` 数组中提取能被 3 整除的元素，并赋值给名为 `divby3` 的数组。此后，调用 `merge()` 方法，并将 `divby3` 和 `divby5` 两个数组传入该方法，将 `divby5` 数组的内容添加到 `divby3` 数组中。合并后的元素（即 `divby3` 数组中能被 3 或 5 整除的元素）随后通过类为 `divisibleby3or5` 的 `<p>` 元素显示。图 2-6 展示了该程序的输出结果。

**注意**

还有一种方法可以显示能被 3 或 5 整除的数组元素。你也可以用 `concat` 方法替换 `merge()` 方法。也就是说，将 `divby3` 和 `divby5` 数组的内容连接起来，并将合并后的元素赋值给 `divby3or5` 数组。上述代码中第一个被注释的语句就实现了这个功能：`//divby3or5=divby3.concat(divby5);`。然后，`divby3or5` 数组中连接后的元素可以通过类名为 `divisibleby3or5` 的 `<p>` 元素显示在屏幕上。第二个被注释的语句就负责这个任务：`//$( "p.divisibleby3or5" ).text(divby3or5.join( ", " ) );`。

![图 2-6 显示所有数组元素，以及能被 5 整除、能被 3 整除、能被 3 或 5 整除的元素](img/192218_2_En_2_Fig6_HTML.jpg)

**图 2-6** 显示所有数组元素，以及能被 5 整除、能被 3 整除、能被 3 或 5 整除的元素

## 2.5 在字符串数组中搜索所需信息

**问题**

你有一个字符串数组，并且想从这个数组中显示出特定长度的字符串、以特定字符结尾的字符串，以及包含特定子字符串的字符串。

**解决方案**

为了显示对字符串数组执行不同查询的结果，在以下 HTML 程序中定义了四对 `<div>` 和 `<p>` 元素：

**Desiredstr.html**

上述代码中，可以看到有四对 `<div>` 和 `<p>` 元素，它们将用于显示所有项目、长度恰好为 8 个字符的项目、以字符 s 结尾的项目以及列表中的所有果汁。`<div>` 元素将用于显示所显示项目类别的标题，因此它们被分别分配了 ID `allitems`、`length8`、`endingwiths` 和 `juices`。`<p>` 元素用于显示属于这些类别的项目，因此被分别分配了类名 `allitems`、`length8`、`endingwiths` 和 `juices`。用于从字符串数组中显示所需字符串（即搜索满足特定条件的字符串）的 jQuery 代码如下：

**Desiredstrjq.js**

```
$(document).ready(function() {
var items=["Aloe vera juice", "Apple juice", "Biscuits", "Juice of oranges", "Cakes", "Brownies", "Doughnut", "Juice of pomegranate" ]
$('div#allitems').text("Complete list");
$('p.allitems').html(items.join(", "));
$('div#length8').text("Items of length 8 characters");
length8items =$.grep(items, function( n, i ) {
return ( n.length ==8 );
});
$( "p.length8" ).text(length8items.join( ", " ) );
$('div#endingwiths').text("Items ending with 's'");
endingwithsitems =$.grep(items, function( n, i ) {
return n.match(/[s]$/)
});
$( "p.endingwiths" ).text(endingwithsitems.join( ", " ) );
$('div#juices').text("List of juices");
juiceitems =$.grep(items, function( n, i ) {
return ( n.toLowerCase().indexOf("juice") >= 0 );
});
$( "p.juices" ).text(juiceitems.join( ", " ) );
});
```

在上述 jQuery 代码中，使用了 `indexOf()` 方法，所以我们先来看一下这个方法。

### `indexOf()`

`indexOf()` 方法在主字符串中搜索指定的字符串，并返回该指定字符串首次出现的位置。返回的位置是基于 0 的，如果在主字符串中未找到被搜索的字符串，则该方法返回 -1。

**语法：**

- `string_to_search` 参数表示要搜索的字符串。它区分大小写。

- `location_to_start` 参数指定开始搜索的位置。此参数是可选的，其默认值为 0。

```
string.indexOf(string_to_search, location_to_start)
```

为了在特定的选择器中搜索子字符串，会使用 `index()` 方法。我们也来看一下这个方法。

## `index()`

`index()` 方法在选择器中搜索指定的元素，并返回一个表示该元素索引位置的整数。

**语法：**

```
$(selector).index(element_to_search)
```

其中，`element_to_search` 参数表示要搜索的元素。如果未使用参数，该方法将返回选择器中第一个元素相对于其兄弟元素的索引位置。

### 工作原理

访问 ID 为 `allitems` 的 `<div>` 元素，并将其文本设置为**完整列表**。`items` 数组中的所有元素通过赋值给类名为 `allitems` 的 `<p>` 元素来显示在屏幕上。类似地，ID 为 `length8` 的 `<div>` 元素被分配文本**长度为 8 个字符的项目**。使用 `grep` 方法结合一个过滤器函数，该函数从 `items` 数组中提取所有长度等于 8 个字符的项目，并将它们赋值给数组 `length8items`。然后，数组 `length8items` 中的所有元素通过类名为 `length8` 的 `<p>` 元素显示。同样，ID 为 `endingwiths` 的 `<div>` 元素被分配文本**以 s 结尾的项目**。使用 `grep` 方法结合一个过滤器函数，该函数使用正则表达式从 `items` 数组中提取最后一个字符为 s 的元素，然后将这些元素赋值给名为 `endingwithsitems` 的数组。最后，数组 `endingwithsitems` 中的元素通过类名为 `endingwiths` 的 `<p>` 元素显示。

最后一个 ID 为 `juices` 的 `<div>` 元素被设置为显示文本**果汁列表**。使用 `grep()` 方法结合过滤器函数，该函数在 `items` 数组的元素中搜索单词**juices**，这些元素被赋值给数组 `juiceitems`。然后，数组 `juiceitems` 中的所有元素通过类名为 `juices` 的 `<p>` 元素显示，如图 2-7 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig7_HTML.jpg](img/192218_2_En_2_Fig7_HTML.jpg)

**图 2-7** 显示整个字符串数组，以及长度为 8 个字符的元素、以 s 结尾的元素和所有包含果汁子字符串的元素

## 2.6 操作数组元素

**问题**

你想对数组元素进行操作，例如为其添加序列号、将其转换为大写字母等任务。

**解决方案**

假设有一个 HTML 文件，其中包含一个用于显示消息 `我的小组成员` 的标题元素和一个空的段落元素，如下所示：

`manipulatearray.html`

```
我的小组成员是
```

这个空的段落元素将显示从数组中获取的姓名，并附带序列号。用于显示数组元素及其序列号的 jQuery 代码如下所示：

`manipulatearrayjq.js`

```
$(document).ready(function() {
var members = [ "John", "Steve", "Ben", "Damon", "Ian" ];
members = $.map(members, function(n,i){ return(i+1+"."+n); });
$('p').html(members.join(""));
});
```

### 将姓名转换为大写

让我们看看如何在回调方法中使用其他有用的方法来操作数组的成员。第一个解决方案展示了如何使用 `toUpperCase()` 方法将所有姓名转换为大写。

`convnamestoupperjq.js`

```
$(document).ready(function() {
var members = [ "John", "Steve", "Ben", "Damon", "Ian" ];
members=$.map(members, function(n,i){ return(i+1+"."+n.toUpperCase());});
$('p').html(members.join(""));
});
```

### 使用有序列表

另一种以大写字母显示数组元素并附带序列号的方法是使用有序列表元素。这是一个 HTML 文件，它显示一个标题元素和一个空的有序列表元素。

`orderedlist.html`

```
我的小组成员是
```

用于以大写形式显示数组元素的 jQuery 代码如下：

`orderedlistupperjq.js`

```javascript
$(document).ready(function() {
var memlist = $( "#list" );
var members = [ "John", "Steve", "Ben", "Damon", "Ian" ];
members=$.map(members, function(n){ return(n.toUpperCase());});
$.each(members,function( index, value ){
memlist.append($( "<li>" + value + "</li>" ));
});
});
```

在上述 jQuery 代码中，使用了 `each()` 方法，因此我们快速了解一下这个方法。

## `each()`

`each()` 方法用于定义在每一个被选元素上执行的函数。也就是说，循环会遍历所有选中的 DOM 元素，并执行函数中定义的代码。

### 语法

- `function(index,element)` 参数包含需要在每个被选元素上执行的语句。

- `index` 表示选择器的位置。

- `element` 表示当前元素。

```javascript
$(selector).each(function(index,element))
```

### 工作原理

要理解这一方法，你需要了解 `map()` 方法。该方法会遍历数组中的每个元素，并对每个数组元素调用一个回调函数。返回的元素可以赋值给另一个数组，如果你愿意，也可以赋值给同一个数组。`map()` 方法还可以遍历具有 `length` 属性的类数组对象。以下是 `map()` 的语法：

```javascript
map(array, callback);
```

这里的回调函数包含用于对数组元素执行处理任务的语句。在第一个解决方案中，你想要显示数组中存储的名称及其序号。可以看到，定义了 `members` 数组，其中包含你想要显示的名称。接着，你将这个数组传递给 `map()` 方法。`map()` 方法中的回调函数包含两个参数：`n` 和 `i`，其中 `n` 指向传递给 `map()` 方法的数组元素（名称），`i` 是各个数组元素的索引（索引从 0 开始）。为了让序号从 1 而不是 0 开始，你可以在每次迭代中给 `i` 加 1。因此，回调函数返回的值如下所示：

```javascript
return(i+1+"."+n)
```

这条语句会逐一返回数组的所有元素，索引从 1 开始。输出结果如图 2-8 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig8_HTML.jpg](img/192218_2_En_2_Fig8_HTML.jpg)

**图 2-8** 使用数组映射为数组元素分配序号

接下来，你在回调函数中使用 `toUpperCase()` 方法，将数组中存储的所有名称转换为大写：

```javascript
members=$.map(members, function(n,i){ return(i+1+"."+n.toUpperCase()); });
```

回忆一下，回调函数中的参数 `n` 和 `i` 分别指向数组元素和索引编号。可以看到，对 `n`（即数组中存储的名称）应用 `toUpperCase()` 会将这些名称转换为大写，并返回显示在段落元素中。输出结果将是转换为大写的名称，并带有序号，如图 2-9 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig9_HTML.jpg](img/192218_2_En_2_Fig9_HTML.jpg)

**图 2-9** 使用数组映射将数组元素转换为大写

有序列表的解决方案对其列表元素应用了自动编号。你将 `map()` 方法的结果赋值给 `members` 数组，该方法会将每个数组元素转换为大写。然后，你逐个将 `members` 数组中的每个成员追加到有序列表（该列表的 id 为 `list`，以便通过 jQuery 代码识别）中。你将得到如图 2-10 所示的输出。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig10_HTML.jpg](img/192218_2_En_2_Fig10_HTML.jpg)

**图 2-10** 通过列表项以大写形式显示数组元素

## 2.7 将数值数组转换为字符串并查找其子串

### 问题

你有一个数值数组，希望将其转换为字符串，以便使用 `substr()` 方法取出该字符串的一部分。

### 解决方案

以下是一个 HTML 文件，包含三个标题元素，分别用于显示原始数值数组、转换为字符串形式的数组，以及最终的子串。此外，每个标题元素下方都有一个段落元素。这三个段落元素被分配了类名 `origarr`、`arrstring` 和 `partstring`。类名为 `origarr` 的段落用于显示数值数组的元素。类名为 `arrstring` 的段落用于显示字符串（即转换为字符串形式后的数组），类名为 `partstring` 的段落用于显示你想要取出的字符串部分。HTML 文件如下：

`convnumarrayintostring.html`

```html
<!DOCTYPE html>
<html>
<head>
<title>将数值数组转换为字符串</title>
</head>
<body>
<h2>原始数组为</h2>
<p class="origarr"></p>
<h2>字符串形式的数组</h2>
<p class="arrstring"></p>
<h2>子串为</h2>
<p class="partstring"></p>
</body>
</html>
```

将数值数组转换为字符串，再取出其一部分的 jQuery 代码如下：

`convnumtostringjq.js`

```javascript
$(document).ready(function() {
var members = [67,51,125,39,84];
$('p.origarr').html(members.join(""));
var str = members.join("");
$('p.arrstring').text(str);
var substr = str.substr(0,3);
$('p.partstring').text(substr);
});
```

### 工作原理

你定义了一个名为 `members` 的数值数组，包含五个元素，并在类名为 `origarr` 的段落元素中显示其内容，每个数组元素之间用换行符（`<br/>`）分隔，使数组元素上下排列。然后，你将数值数组 `members` 中的每个元素连接成字符串变量 `str`，中间不留任何空白字符。也就是说，字符串 `str` 将包含数值数组的所有数值，一个接一个地连接在一起，中间没有任何空格。`str` 变量显示在类名为 `arrstring` 的段落元素中。

最后，你从字符串变量 `str` 中取出从索引位置 0 开始的一部分。从此处提取三个字符，并存储在字符串变量 `substr` 中。变量 `substr` 的内容将显示在类名为 `partstring` 的段落元素中。输出结果如图 2-11 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig11_HTML.jpg](img/192218_2_En_2_Fig11_HTML.jpg)

**图 2-11** 转换为字符串的数值数组

## 2.8 创建对象数组并显示内容

### 问题

你想要创建一个对象数组，其中每个对象包含一对数据，即国家名称及其首都。

### 解决方案

为了显示对象数组中的内容（即显示国家名称和对应的首都），创建如下所示的 `<div>` 元素和 `<p>` 元素：

`Countrycap.html`

```html
<!DOCTYPE html>
<html>
<head>
<title>对象数组</title>
</head>
<body>
<div id="allcountries"></div>
<p class="allcountries"></p>
</body>
</html>
```

在上述代码中，你可以看到，为了赋予唯一标识，`<div>` 元素被赋值为 ID `allcountries`，`<p>` 元素被赋值为类 `allcountries`。以下是创建对象数组并显示其中存储的不同国家及其首都信息的 jQuery 代码：

`Countrycapjq.js`

```javascript
$(document).ready(function() {
var countries=[
{
"country": "印度",
"capital": "新德里"
},
{
"country": "美国",
"capital": "华盛顿 D.C."
},
{
"country": "英国",
"capital": "伦敦"
},
{
"country": "澳大利亚",
"capital": "堪培拉"
}
];
$('div#allcountries').text("国家及其首都列表");
for(var i=0;i<countries.length;i++)
{
$('p.allcountries').append("<li>"+countries[i].country+ " "+countries[i].capital+"</li>");
}
});
```

### 工作原理

创建了一个名为 `countries` 的对象数组，其中每个对象包含两个属性：`country` 和 `capital`。创建了几个包含不同国家名称及其各自首都的对象。

ID 为 `allcountries` 的 `<div>` 元素被赋予文本“国家及其首都列表”。使用 `for` 循环遍历数组中的每个对象，显示 `country` 和 `capital` 属性中的值，并通过 ID 为 `allcountries` 的 `<p>` 元素显示，如图 2-12 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig12_HTML.jpg](img/192218_2_En_2_Fig12_HTML.jpg)

**图 2-12** 显示对象数组的所有元素，其中每个对象包含一个国家及其首都对

为了按国家名称的升序对该对象数组进行排序，请在通过 `<div>` 元素显示数组之前，添加以下完整代码：

```javascript
countries=countries.sort(function(a,b){
if(a.country < b.country){return -1};
if(a.country > b.country){return 1};
return 0;
});
```

将上述代码添加在 jQuery 中以下语句之前：

```javascript
$('div#allcountries').text("国家及其首都列表");
```

`sort()` 方法已在第一个技巧中解释过。数组中的对象将按国家名称的升序排列，如图 2-13 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig13_HTML.jpg](img/192218_2_En_2_Fig13_HTML.jpg)

**图 2-13** 按国家名称排序后显示对象数组

## 2.9 使用关联数组

关联数组是指索引本质上不一定是数值，也可以是字符串的数组。这些字符串索引也称为键（即关联数组不过是一系列键/值对）。

### 问题

你想要以关联数组的形式显示某些国家及其首都。

### 解决方案

为了显示标题以及国家及其各自的首都，创建包含 `<div>` 和 `<p>` 元素的下述 HTML 文件：

`Associativearr.html`

```html
<!DOCTYPE html>
<html>
<head>
<title>关联数组</title>
</head>
<body>
<div id="allcountries"></div>
<p class="allcountries"></p>
</body>
</html>
```

在上述代码中，你可以看到定义了一个 ID 为 `allcountries` 的 `<div>` 元素和一个类为 `allcountries` 的 `<p>` 元素，其中 `<div>` 元素用于显示标题，`<p>` 元素用于显示内容。你需要编写 jQuery 代码来定义一个关联数组，以键和值的形式分配国家和首都，然后显示它们。

`Associativearrjq.js`

```javascript
$(document).ready(function() {
var countries={
"印度" : "新德里",
"美国" : "华盛顿 D.C.",
"英国" : "伦敦",
"澳大利亚" : "堪培拉"
};
$('div#allcountries').text("国家及其首都列表");
$.each(countries, function(key, value) {
$('p.allcountries').append("<li>"+key+ " "+value+"</li>");
});
});
```

### 工作原理

创建了一个名为 `countries` 的关联数组，包含键/值对，其中键是国家名称，值是首都。使用四个国家及其各自的首都来初始化该关联数组。

使用 ID 为 `allcountries` 的 `<div>` 元素显示文本“国家及其首都列表”。使用 `each()` 循环，对关联数组的所有元素执行指定函数。函数访问键及其关联的值，并通过类为 `allcountries` 的 `<p>` 元素显示出来，如图 2-14 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig14_HTML.jpg](img/192218_2_En_2_Fig14_HTML.jpg)

`图 2-14` 显示关联数组的内容

## 2.10 对对象数组进行排序

### 问题

你拥有以对象数组形式存储的学生信息。假设每个学生对象包含三个属性：`roll`、`name` 和 `emailId`。你想要根据 `roll` 属性对数组进行排序。

### 解决方案

让我们创建一个 HTML 文件，其中显示一个标题和一个类名为 `listofstud` 的空表格元素。该表格元素将用于显示一个排序后的对象数组。HTML 文件的内容可能如下所示：

`sortarrobject.html`

```
<!DOCTYPE html>
<html>
<head>
  <title>排序后的对象数组</title>
</head>
<body>
  <h1>学生列表如下</h1>
  <table class="listofstud"></table>
</body>
</html>
```

现在编写 jQuery 代码，创建一个对象数组，用于存储三名学生的信息，其属性包括 `roll`、`name` 和 `emailId`。此外，你还需要包含对 `student` 对象的 `roll` 属性执行排序的代码。jQuery 代码如下所示，在下一节中，你将了解其工作原理。

`sortarrobjectjq.js`

```
$(document).ready(function() {
  var students=[
    {
      "roll": 101,
      "name": "Ben",
      "emailId":"ben@gmail.com"
    },
    {
      "roll": 102,
      "name": "Ian",
      "emailId":"ian@gmail.com"
    },
    {
      "roll": 103,
      "name": "Caroline",
      "emailId":"carol@gmail.com"
    }
  ];
  students = students.sort(function(a,b){
    return b.roll-a.roll;
  });
  $.each(students,function( index, value ){
    $('table.listofstud').append(
      "<tr><td>"+value.roll+"</td><td>"+value.name+"</td><td>"+
      value.emailId+"</td></tr>"
    );
  });
});
```

如果你想按 `name` 属性的字母顺序对数组进行排序，则需要将前面的 `sort()` 函数替换为如下形式：

```
students = students.sort(function(a,b){
  if(a.name < b.name) { return -1 };
  if(a.name > b.name) { return 1 };
  return 0;
});
```

### 工作原理

在 `sort()` 方法中，你需要添加一个比较函数，该函数反复从数组中取出一对值，并根据比较结果返回 <0、=0 和 >0 的值。你可以看到，在比较函数中，你是在比较 `students` 对象的 `roll` 属性。该函数返回以下内容：

```
return b.roll-a.roll;
```

这意味着该函数将按 `roll` 属性的降序对数组进行排序。之后，你使用 `each()` 来解析每个数组元素，并通过其回调函数进行处理。在回调函数中，每个数组元素的属性（即 `roll`、`name` 和 `emailId`）都通过用 `<td>` 和 `</td>` 标签包裹来显示。这意味着每个数组元素都存储在一个单独行的表格数据元素中，并且数组元素的每个属性都以列的形式显示。最终结果是，对象数组以表格格式呈现，如图 2-15 所示。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig15_HTML.jpg](img/192218_2_En_2_Fig15_HTML.jpg)

`图 2-15` 按 `roll` 属性降序排列的学生对象数组

当你按 `name` 属性排序时，可以看到这次你是在比较 `students` 对象的 `name` 属性。如果第一个元素的 `name` 属性（按 ASCII 值）小于第二个元素的 `name` 属性，则函数返回 -1，反之返回 1。结果将是按 `name` 属性排序的 `student` 对象数组。你将看到类似于图 2-16 的输出。

![../images/192218_2_En_2_Chapter/192218_2_En_2_Fig16_HTML.jpg](img/192218_2_En_2_Fig16_HTML.jpg)

`图 2-16` 按 `name` 属性字母顺序排列的学生对象数组

## 2.11 总结

在本章中，你学习了如何处理数值数组、字符串数组、关联数组以及对象数组。你还学会了如何对数组进行排序、将数组拆分为多个部分、在数组中搜索所需元素以及如何连接数组。此外，你还学习了如何定义对象数组以及关联数组的工作原理。

下一章将重点介绍事件处理方法。你将学习如何在单击鼠标按钮、输入框获得焦点或鼠标悬停在任意按钮上时执行操作。你还将学习如何在鼠标按下和释放事件以及按键按下或释放时执行任务。此外，你还将学习如何放大和缩小图像，并在某个事件发生时对图像应用淡入淡出效果和动画效果。