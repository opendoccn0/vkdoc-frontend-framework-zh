# 七、AJAX 方法

> 她不同步了
>
> 她从出口进来
>
> 从未停下来思考
>
> -德沃
>
> “不同步”

jQuery 中的 AJAX 功能帮助我们从服务器加载数据，而无需刷新浏览器页面。在本章中，我们将研究每个可用的 AJAX 方法和函数。我们将看到启动 AJAX 请求的各种方法，以及可以随时观察正在进行的请求的几种方法。

## 低层接口

这些方法可用于发出任意 AJAX 请求。

### `$.ajax()`

执行异步 HTTP（AJAX）请求。

```js
$.ajax(settings)
```

#### 参数

*   `settings`：请求的选项映射可以包含以下项目：
    *   `url`：包含请求发送到的 URL 的字符串。
    *   `type`（可选）：定义用于请求的 HTTP 方法的字符串（`GET`或`POST`。默认值为`GET`。
    *   `dataType`（可选）：定义期望从服务器返回的数据类型的字符串（`xml, html, json`或`script`。
    *   `ifModified`（可选）：一个布尔值，指示服务器在响应请求之前是否应检查页面是否已修改。
    *   `timeout`（可选）：请求失败时超时的毫秒数。
    *   `global`（可选）：一个布尔值，指示此请求是否会触发全局 AJAX 事件处理程序。默认值为`true`。
    *   `beforeSend`（可选）：在发送请求之前执行的回调函数。
    *   `error`（可选）：请求失败时执行的回调函数。
    *   `success`（可选）：请求成功时执行的回调函数。
    *   `complete`（可选）：在请求完成时执行的回调函数。
    *   `data`（可选）：随请求发送到服务器的映射或字符串。
    *   `processData`（可选）：一个布尔值，指示是否将提交的数据从对象表单转换为查询字符串表单。默认值为`true`。
    *   `contentType`（可选）：包含为请求设置的 MIME 内容类型的字符串。默认值为`application/x-www-form-urlencoded`。
    *   `async`（可选）：表示是否异步执行请求的布尔值。默认值为`true`。

#### 返回值

创建的`XMLHttpRequest`对象。

#### 说明

`$.ajax()`函数是 jQuery 发送的所有 AJAX 请求的基础。此函数很少直接调用，因为有几个更高级别的选项，如`$.post()`和`.load()`可用，并且更易于使用。但是，如果需要不太常见的选项，可以使用`$.ajax()`来获得更大的灵活性。

在最简单的情况下，`$.ajax()`函数必须至少指定要从中加载数据的 URL：

```js
$.ajax({
  url: 'ajax/test.html',
});
```

#### 注

通过使用`$.ajaxSetup()`功能设置默认值，甚至可以选择此唯一必需的参数。

本例使用 only required 选项加载指定 URL 的内容，但对结果不做任何处理。为了使用结果，我们可以实现一个回调函数。`beforeSend, error, success`和`complete`选项采用在适当时间调用的回调函数：

*   `beforeSend`：请求发送前调用；`XMLHttpRequest`对象作为参数传递给它。
*   `error`：请求失败时调用。`XMLHttpRequest`对象作为参数传递，作为指示错误类型的字符串，以及异常对象（如果适用）。
*   `success`：请求成功时调用。返回的数据作为参数传递给它。
*   `complete`：请求完成时调用，无论是失败还是成功。`XMLHttpRequest`对象以及包含成功或错误代码的字符串作为参数传递给它。

为了利用返回的 HTML，我们可以实现一个`success`处理程序：

```js
$.ajax({
  url: 'ajax/test.html',
  success: function(data) {
    $('.result').html(data);
    $().log('Load was performed.');
  },
});
```

使用`.load()`或`$.get()`通常会更好地服务于这样一个简单的示例。

`$.ajax()`功能依赖服务器提供有关检索到的数据的信息。如果服务器将返回数据报告为 XML，则可以使用普通 XML 方法或 jQuery 的选择器遍历结果。如果检测到另一种类型，如上面示例中的 HTML，则数据将被视为文本。

使用`dataType`选项可以实现不同的数据处理。除了普通的`xml`之外，`dataType`还可以是`html, json`或`script`。如果指定了`html`，则在 HTML 作为字符串返回之前，将执行检索到的数据中的任何嵌入式 JavaScript。类似地，`script`将执行从服务器拉回来的 JavaScript，并将脚本本身作为文本数据返回。`json`选项使用`eval()`将获取的数据文件解析为 JavaScript 对象，并将构造的对象作为结果数据返回。

#### 注

我们必须确保 web 服务器报告的 MIME 类型与我们选择的`dataType`匹配。特别是，服务器必须将`xml`声明为`text/xml`，以获得一致的结果。

默认情况下，使用`GET HTTP`方法发送 AJAX 请求。如果需要使用`POST`方法，可以通过设置`type`选项的值来指定该方法。此选项影响将`data`选项的内容发送到服务器的方式。

`data`选项可以包含表单`key1=value1&key2=value2`的查询字符串，也可以包含表单`{key1: 'value1', key2: 'value2'}`的映射。如果使用后一种形式，则数据在发送前会转换为查询字符串。可通过将`processData`设置为`false`来防止此处理。如果希望将 XML 对象发送到服务器，则处理可能是不需要的；在这种情况下，我们还希望将`contentType`选项从`application/x-www-form-urlencoded`更改为更合适的 MIME 类型。

剩下的选项`ifModified, timeout, global`和`async`很少需要。有关`ifModified`的信息，请参考`$.getIfModified()`功能。通常可以使用`$.ajaxSetup()`将请求超时设置为全局默认值，而不是使用`timeout`选项将特定请求设置为全局默认值。`global`选项可防止使用`.ajaxSend(), .ajaxError()`或类似方法的注册处理程序在被此请求触发时触发。例如，如果请求频繁且简短，这有助于抑制我们使用`.ajaxSend()`实现的加载指示器。最后，`async`选项的默认值为`true`，表示请求后可以继续执行代码。强烈反对将此选项设置为`false`，因为它会导致浏览器无响应。

#### 提示

使用`blockUI`插件可以获得更好的结果，而不是使用此选项使请求同步。

`$.ajax()`函数返回它创建的`XMLHttpRequest`对象。这通常可以被丢弃，但它确实为观察和操作请求提供了一个较低级别的接口。特别是，对对象调用`.abort()`将在请求完成之前停止请求。

### `$.ajaxSetup()`

为将来的 AJAX 请求设置默认值。

```js
$.ajaxSetup(settings)
```

#### 参数

*   `settings`：未来请求的选项映射。与`$.ajax()`中相同的可能项目。

#### 返回值

没有一个

#### 说明

有关`$.ajaxSetup()`可用设置的详细信息，请参考`$.ajax()`。所有使用任何函数的后续 AJAX 调用都将使用新设置，除非被单个调用覆盖，直到下一次调用`$.ajaxSetup()`。

例如，我们可以在重复 ping 服务器之前为 URL 参数设置默认值：

```js
$.ajaxSetup({
  url: 'ping.php',
});
```

现在，每次发出 AJAX 请求时，都会自动使用此 URL：

```js
$.ajax({});
$.ajax({
  data: {'date': Date()},
});
```

## 速记方法

这些方法用更少的代码执行更常见类型的 AJAX 请求。

### `$.get()`

使用 GET HTTP 请求从服务器加载数据。

```js
$.get(url[, data][, success])
```

#### 参数

# jQuery AJAX 方法

## $.get（）

| 使用`GET HTTP`请求从服务器加载数据。

```js
$.get(url[, data][, success])
```

### 参数

*   `url`：包含请求发送到的 url 的字符串
*   `数据`（可选）：随请求发送的数据映射
*   `success`（可选）：请求成功时执行的函数

### 返回值

创建的`XMLHttpRequest`对象。

### 说明

这是一个速记 AJAX 函数，相当于：

```js
$.ajax({
  url: url,
  data: data,
  success: success
});
```

回调传递返回的数据，返回的数据是 XML 根元素或文本字符串，具体取决于响应的 MIME 类型。

大多数实现将指定一个成功处理程序：

```js
$.get('ajax/test.html', function(data) {
  $('.result').html(data);
  $().log('Load was performed.');
});
```

此示例获取请求的 HTML 代码段并将其插入页面。

## $.getIfModified（）

| 使用`GET HTTP`请求从服务器加载数据（如果自上次请求以来已更改）。

```js
$.getIfModified(url[, data][, success])
```

### 参数

*   `url`：包含请求发送到的 url 的字符串
*   `数据`（可选）：随请求发送的数据映射
*   `success`（可选）：请求成功时执行的函数

### 返回值

创建的`XMLHttpRequest`对象。

### 说明

这是一个速记 AJAX 函数，相当于：

```js
$.ajax({
  url: url,
  data: data,
  success: success,
  ifModified: true
});
```

回调传递返回的数据，返回的数据是 XML 根元素或文本字符串，具体取决于响应的 MIME 类型。

大多数实现将指定一个成功处理程序：

```js
$.getIfModified('ajax/test.html', function(data) {
  if (data) {
    $('.result').html(data);
  }
  $().log('Load was performed.');
});
```

此示例获取请求的 HTML 代码段并将其插入页面。

发送 AJAX 请求时，会添加一个`If-Modified-Since`HTTP 头。如果文件没有更改，Web 服务器应该遵守这一点，并忽略数据。当从页面内刷新数据时，可以利用此功能节省带宽。

页面未修改的响应仍被视为`success`。在这种情况下，仍将执行回调，但没有可用的数据。回调应该为此设置陷阱，以避免丢弃以前获取的数据。

## .load（）

| 从服务器加载数据，并将返回的 HTML 放入匹配的元素中。

```js
.load(url[, data][, success])
```

### 参数

*   `url`：包含请求发送到的 url 的字符串
*   `数据`（可选）：随请求发送的数据映射
*   `success`（可选）：请求成功时执行的函数

### 返回值

jQuery 对象，用于链接目的。

### 说明

此方法是从服务器获取数据的最简单方法。它大致相当于`$.get(url, data, success)`，只是它是一个方法，而不是一个全局函数，并且有一个隐式回调函数。当检测到成功响应时，`.load()`将匹配元素的 HTML 内容设置为返回的数据。这意味着该方法的大多数用途可能非常简单：

```js
$('.result').load('ajax/test.html');
```

提供的回调（如果有）在执行此后处理后执行：

```js
$('.result').load('ajax/test.html', function() {
  $(this).log('Load was performed.');
});
```

如果提供数据，则使用 POST 方法；否则，假定为 GET。

### 注

事件处理套件还有一个名为`.load()`的方法。触发哪一个取决于传递的参数集。

## .loadIfModified（）

| 从服务器加载数据（如果自上次请求以来数据已更改），并将返回的 HTML 放入匹配的元素中。

```js
.loadIfModified(url[, data][, success])
```

### 参数

*   `url`：包含请求发送到的 url 的字符串
*   `数据`（可选）：随请求发送的数据映射
*   `success`（可选）：请求成功时执行的函数

### 返回值

jQuery 对象，用于链接目的。

### 说明

此方法大致相当于`$.getIfModified(url, data, success)`，只是它是一个方法而不是一个全局函数，并且它有一个隐式回调函数。当检测到成功响应时，`.loadIfModified()`将匹配元素的 HTML 内容设置为返回的数据。这意味着该方法的大多数用途可能非常简单：

```js
$('.result').loadIfModified('ajax/test.html');
```

提供的回调（如果有）在执行此后处理后执行：

```js
$('.result').loadIfModified('ajax/test.html', function() {
  $(this).log('Load was performed.');
});
```

如果提供数据，则使用 POST 方法；否则，假定为 GET。

有关修改日期检查工作方式的更多信息，请参见`$.getIfModified()`。

## $.post（）

| 使用`POST HTTP`请求从服务器加载数据。

```js
$.post(url[, data][, success])
```

### 参数

*   `url`：包含请求发送到的 url 的字符串
*   `数据`（可选）：随请求发送的数据映射
*   `success`（可选）：请求成功时执行的函数

### 返回值

创建的`XMLHttpRequest`对象。

### 说明

这是一个速记 AJAX 函数，相当于：

```js
$.ajax({
  type: 'POST',
  url: url,
  data: data,
  success: success
});
```

回调传递返回的数据，返回的数据是 XML 根元素或文本字符串，具体取决于响应的 MIME 类型。

大多数实现将指定一个成功处理程序：

```js
$.post('ajax/test.html', function(data) {
  $('.result').html(data);
  $().log('Load was performed.');
});
```

此示例获取请求的 HTML 代码段并将其插入页面。

使用`POST`获取的页面永远不会被缓存，因此`ifModified`选项对这些请求没有影响。

## $.getJSON（）

| 使用`GET HTTP`请求从服务器加载 JSON 编码的数据。

```js
$.getJSON(url[, data][, success])
```

### 参数

*   `url`：包含请求发送到的 url 的字符串
*   `数据`（可选）：随请求发送的数据映射
*   `success`（可选）：请求成功时执行的函数

### 返回值

创建的`XMLHttpRequest`对象。

### 说明

这是一个速记 AJAX 函数，相当于：

```js
$.ajax({
  url: url,
  dataType: 'json',
  data: data,
  success: success
});
```

回调传递返回的数据，该数据将是 JSON 结构定义的 JavaScript 对象或数组，并使用`eval()`函数进行解析。

有关 JSON 格式的详细信息，请参见[http://json.org/](http://json.org/) 。

大多数实现将指定一个成功处理程序：

```js
$.getJSON('ajax/test.json', function(data) {
  $('.result').html('<p>' + data.foo + '</p><p>' + data.baz[1]+ '</p>');
  $().log('Load was performed.');
});
```

当然，这个示例依赖于 JSON 文件的结构：

```js
{
  "foo": "The quick brown fox jumps over the lazy dog.",
  "bar": "How razorback-jumping frogs can level six piqued gymnasts!",
  "baz": [52, 97]
}
```

使用此结构，示例将文件中的第一个字符串和第二个数字插入页面。如果 JSON 文件中存在语法错误，请求通常会以静默方式失败；因此，避免频繁手工编辑 JSON 数据。

## `$.getScript()`

使用 `GET HTTP` 请求从服务器加载 JavaScript，并执行它。

```js
$.getScript(url[, success])
```

### 参数

*   `url`：包含请求发送到的 url 的字符串
*   `success`：（可选）：请求成功时执行的函数

### 返回值

创建的 `XMLHttpRequest` 对象。

### 说明

这是一个速记 AJAX 函数，相当于：

```js
$.ajax({
  url: url,
  type: 'script',
  success: success
});
```

回调传递返回的 JavaScript 文件。这通常没有用处，因为此时脚本已经运行。

脚本在全局上下文中执行，因此它可以引用其他变量并使用 jQuery 函数。包含的脚本应该对当前页面有一些影响：

```js
$('.result').html('<p>Lorem ipsum dolor sit amet.</p>');
```

然后可以通过引用文件名来包含和运行脚本：

```js
$.getScript('ajax/test.js', function() {
  $().log('Load was performed.');
});
```

在 Safari 中，不能保证在调用成功回调之前执行脚本。实际上，这意味着回调中的代码不应该调用外部脚本中定义的函数或引用变量，至少要有一点延迟。

# 全局 AJAX 事件处理程序

这些方法注册在页面上任何 AJAX 请求发生特定事件时调用的处理程序。

## `.ajaxComplete()`

注册 AJAX 请求完成时要调用的处理程序。

```js
.ajaxComplete(handler)
```

### 参数

*   `handler`：要调用的函数

### 返回值

jQuery 对象，用于链接目的。

### 说明

每当 AJAX 请求完成时，jQuery 就会触发 `ajaxComplete` 事件。此时将执行所有已向 `.ajaxComplete()` 方法注册的处理程序。

为了观察这种方法的实际效果，我们可以设置一个基本的 AJAX 加载请求：

```js
<div class="trigger button">Trigger</div>
<div class="result"></div>
<div class="log"></div>
```

我们可以将事件处理程序附加到任何元素：

```js
$('.log').ajaxComplete(function() {
  $(this).log('Triggered ajaxComplete handler.');
});
```

现在，我们可以使用任何 jQuery 方法发出 AJAX 请求：

```js
$('.trigger').click(function() {
  $('.result').load('ajax/test.html');
});
```

当用户单击按钮并且 AJAX 请求完成时，将显示日志消息。

所有 `ajaxComplete` 处理程序都会被调用，不管 AJAX 请求完成了什么。如果我们必须区分请求，我们可以使用传递给处理程序的参数。每次执行 `ajaxComplete` 处理程序时，都会传递创建请求时使用的事件对象、`XMLHttpRequest` 对象和设置对象。例如，我们可以将回调限制为仅处理处理特定 URL 的事件：

```js
$('.log').ajaxComplete(function(e, xhr, settings) {
  if (settings.url == 'ajax/test.html') {
    $(this).log('Triggered ajaxComplete handler for "ajax/test.html".');
  }
});
```

## `.ajaxError()`

注册一个处理程序，当 AJAX 请求完成并出现错误时调用该处理程序。

```js
.ajaxError(handler)
```

### 参数

*   `handler`：要调用的函数

### 返回值

jQuery 对象，用于链接目的。

### 说明

每当 AJAX 请求完成并出现错误时，jQuery 就会触发 `ajaxError` 事件。此时将执行所有已向 `.ajaxError()` 方法注册的处理程序。

为了观察这种方法的实际效果，我们可以设置一个基本的 AJAX 加载请求：

```js
<div class="trigger button">Trigger</div>
<div class="result"></div>
<div class="log"></div>
```

我们可以将事件处理程序附加到任何元素：

```js
$('.log').ajaxError(function() {
  $(this).log('Triggered ajaxError handler.');
});
```

现在，我们可以使用任何 jQuery 方法发出 AJAX 请求：

```js
$('.trigger').click(function() {
  $('.result').load('ajax/missing.html');
});
```

当用户单击该按钮并且 AJAX 请求失败时，由于请求的文件丢失，将显示日志消息。

所有 `ajaxError` 处理程序都会被调用，不管 AJAX 请求完成了什么。如果我们必须区分请求，我们可以使用传递给处理程序的参数。每次执行 `ajaxError` 处理程序时，都会传递创建请求时使用的事件对象、`XMLHttpRequest` 对象和设置对象。如果请求因 JavaScript 引发异常而失败，则将异常对象作为第四个参数传递给处理程序。例如，我们可以将回调限制为仅处理处理特定 URL 的事件：

```js
$('.log').ajaxError(function(e, xhr, settings, exception) {
  if (settings.url == 'ajax/missing.html') {
    $(this).log('Triggered ajaxError handler for "ajax/missing.html".');
  }
});
```

## `.ajaxSend()`

注册 AJAX 请求开始时要调用的处理程序。

```js
.ajaxSend(handler)
```

### 参数

*   `handler`：要调用的函数

### 返回值

jQuery 对象，用于链接目的。

### 说明

每当要发送 AJAX 请求时，jQuery 都会触发 `ajaxSend` 事件。此时将执行所有已向 `.ajaxSend()` 方法注册的处理程序。

为了观察这种方法的实际效果，我们可以设置一个基本的 AJAX 加载请求：

```js
<div class="trigger button">Trigger</div>
<div class="result"></div>
<div class="log"></div>
```

我们可以将事件处理程序附加到任何元素：

```js
$('.log').ajaxSend(function() {
  $(this).log('Triggered ajaxSend handler.');
});
```

现在，我们可以使用任何 jQuery 方法发出 AJAX 请求：

```js
$('.trigger').click(function() {
  $('.result').load('ajax/test.html');
});
```

当用户单击按钮，AJAX 请求即将开始时，将显示日志消息。

所有`ajaxSend`处理程序都会被调用，而不管要发送什么 AJAX 请求。如果我们必须区分请求，我们可以使用传递给处理程序的参数。每次执行`ajaxSend`处理程序时，都会传递创建请求时使用的事件对象、`XMLHttpRequest`对象和设置对象。例如，我们可以将回调限制为仅处理处理特定 URL 的事件：

```js
$('.log').ajaxSend(function(e, xhr, settings) {
  if (settings.url == 'ajax/test.html') {
    $(this).log('Triggered ajaxSend handler for “ajax/test.html".');
  }
});
```

## .ajaxStart()

注册第一个 AJAX 请求开始时要调用的处理程序。

```js
.ajaxStart(handler)
```

### 参数

*   `handler`：要调用的函数

### 返回值

`jQuery` 对象，用于链接目的。

### 说明

无论何时发送 AJAX 请求，`jQuery` 都会检查是否存在任何其他未完成的 AJAX 请求。如果没有进行中，`jQuery` 将触发`ajaxStart`事件。此时将执行所有已向`.ajaxStart()`方法注册的处理程序。

为了观察这种方法的实际效果，我们可以设置一个基本的 AJAX 加载请求：

```html
<div class="trigger button">Trigger</div>
<div class="result"></div>
<div class="log"></div>
```

我们可以将事件处理程序附加到任何元素：

```js
$('.log').ajaxStart(function() {
  $(this).log('Triggered ajaxStart handler.');
});
```

现在，我们可以使用任何 `jQuery` 方法发出 AJAX 请求：

```js
$('.trigger').click(function() {
  $('.result').load('ajax/test.html');
});
```

当用户单击按钮并发送 AJAX 请求时，将显示日志消息。

## .ajaxStop()

注册在所有 AJAX 请求完成时调用的处理程序。

```js
.ajaxStop(handler)
```

### 参数

*   `handler`：要调用的函数

### 返回值

`jQuery` 对象，用于链接目的。

### 说明

无论何时 AJAX 请求完成，`jQuery` 都会检查是否存在任何其他未完成的 AJAX 请求；如果没有剩余，`jQuery` 将触发`ajaxStop`事件。此时将执行所有已向`.ajaxStop()`方法注册的处理程序。

为了观察这种方法的实际效果，我们可以设置一个基本的 AJAX 加载请求：

```html
<div class="trigger button">Trigger</div>
<div class="result"></div>
<div class="log"></div>
```

我们可以将事件处理程序附加到任何元素：

```js
$('.log').ajaxStop(function() {
  $(this).log('Triggered ajaxStop handler.');
});
```

现在，我们可以使用任何 `jQuery` 方法发出 AJAX 请求：

```js
$('.trigger').click(function() {
  $('.result').load('ajax/test.html');
});
```

当用户单击按钮并且 AJAX 请求完成时，将显示日志消息。

### 注

因为`.ajaxStart()`、`.ajaxStop()`、`.ajaxSend()`、`.ajaxError()`和`.ajaxComplete()`是作为方法而不是全局函数实现的，所以我们可以像这里一样使用关键字`this`来引用回调函数中所选的元素。

## .ajaxSuccess()

注册 AJAX 请求成功完成时要调用的处理程序。

```js
.ajaxSuccess(handler)
```

### 参数

*   `handler`：要调用的函数

### 返回值

`jQuery` 对象，用于链接目的。

### 说明

只要 AJAX 请求成功完成，`jQuery` 就会触发`ajaxSuccess`事件。此时将执行所有已向`.ajaxSuccess()`方法注册的处理程序。

为了观察这种方法的实际效果，我们可以设置一个基本的 AJAX 加载请求：

```html
<div class="trigger button">Trigger</div>
<div class="result"></div>
<div class="log"></div>
```

我们可以将事件处理程序附加到任何元素：

```js
$('.log').ajaxSuccess(function() {
  $(this).log('Triggered ajaxSuccess handler.');
});
```

现在，我们可以使用任何 `jQuery` 方法发出 AJAX 请求：

```js
$('.trigger').click(function() {
  $('.result').load('ajax/test.html');
});
```

当用户单击按钮并且 AJAX 请求成功完成时，将显示日志消息。

### 提示

因为`.ajaxSuccess()`是作为一个方法而不是一个全局函数实现的，所以我们可以像这里一样使用`this`关键字来引用回调函数中所选的元素。

所有`ajaxSuccess`处理程序都会被调用，不管 AJAX 请求完成了什么。如果我们必须区分请求，我们可以使用传递给处理程序的参数。每次执行`ajaxSuccess`处理程序时，都会传递创建请求时使用的事件对象、`XMLHttpRequest`对象和设置对象。例如，我们可以将回调仅限于处理处理特定 URL 的事件：

```js
$('.log').ajaxSuccess(function(e, xhr, settings) {
  if (settings.url == 'ajax/test.html') {
    $(this).log('Triggered ajaxSuccess handler for “ajax/test.html".');
  }
});
```

# 辅助功能

此函数有助于处理执行 AJAX 任务时遇到的常见习惯用法。

## .serialize()

将一组表单元素编码为字符串以供提交。

```js
.serialize(param)
```

### 参数

没有一个

### 返回值

包含元素的序列化表示形式的字符串。

### 说明

`.serialize()`方法以标准 URL 编码表示法创建文本字符串。它对表示一组表单元素的 `jQuery` 对象进行操作。表单元素可以有几种类型：

```html
<form>
  <div><input type="text" name="a" value="1" id="a" /></div>
  <div><input type="text" name="b" value="2" id="b" /></div>
  <div><input type="hidden" name="c" value="3" id="c" /></div>
  <div><textarea name="d" rows="8" cols="40">4</textarea></div>
  <div><select name="e">
    <option value="5" selected="selected">5</option>
    <option value="6">6</option>
    <option value="7">7</option>
  </select></div>
  <div><input type="checkbox" name="f" value="8" id="f" /></div>
  <div><input type="submit" name="g" value="Submit" id="g">
</form>
```

选择这些元素类型后，我们可以序列化它们：

```js
$('form').submit(function() {
  $(this).log($('input, textarea, select').serialize());
  return false;
});
```

这将生成一个标准外观的查询字符串：

```js
a=1&b=2&c=3&f=8&g=Submit&d=4&e=5
```

该字符串与浏览器在正常表单提交期间生成的字符串接近，但不完全相同。`.submit()`方法使用每个元素的`.name`和`.value`属性来创建字符串，因此在这些属性不反映实际表单值的情况下，字符串可能不正确。例如，无论复选框是否选中，上例中的复选框始终具有`.value`的`8`。

对于更健壮的解决方案，`表单`插件可用。它的方法提供与浏览器提供的编码匹配的编码。