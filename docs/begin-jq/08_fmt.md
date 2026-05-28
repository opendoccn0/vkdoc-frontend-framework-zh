# 八、jQuery Ajax

Ajax 代表异步 JavaScript 和 XML，让我们可以在后台异步地向服务器发送数据，而不会影响用户的体验。

在第七章中，你看到了异步行为的例子。当动画运行时，您能够执行其他代码，比如更改元素的背景颜色，并且用户(在本例中是您)完全能够在动画运行时使用页面。除了动画之外，似乎没有什么不同。用 Ajax 获取数据非常类似。作为用户，在数据被获取并显示在页面上之前，您不会意识到发生了什么。

在这一章中，你将彻底探索 Ajax。虽然 Ajax 代表“异步 JavaScript 和 XML”，但现在获取数据的最常见格式是 JSON，即 JavaScript 对象符号；在开始获取数据之前，您将熟悉这种格式。接下来，您将看到一些示例 JSON，并了解如何使用 JavaScript 来处理它。然后，将向您介绍 jQuery 的`ajax()`方法。最后，您将使用现实世界中的第三方 API 来获取数据并将其显示在页面上。为此，您需要探索 JSONP，这是一种从第三方网站请求数据的方法。

Ajax 在最近几年有点流行，但是它的真正含义可能会令人困惑。这只是一种异步获取数据的方式。就这样。

## 数据

Ajax 中的“x”可能代表 XML，但目前几乎每个人都喜欢的格式是 JSON，它代表 JavaScript 对象符号( [`http://json.org`](http://json.org) )。

JSON 数据看起来非常类似于常规的 JavaScript 对象。这里有一个例子:

```js
  "name":"Jack Franklin",
  "age":20,
  "location":"London, UK",
  "friends":[
    "Grant",
    "Jamie",
    "Dan",
    "Richard",
    "Alex"
  ]
}
```

这里有两件重要的事情需要注意。首先，与 JavaScript 不同，JSON 对象中的键必须用双引号括起来。例如，在 JavaScript 中，以下所有内容都有效:

```js
var jack = { "age": 20 };
var jack = { 'age': 20 };
var jack = { age: 20 };
```

然而，在 JSON 中只有第一行是有效的。

JSON 中的值可以是以下类型:

*   线
*   数字
*   排列
*   布尔值真/假
*   空

数组中的项也可以是这些类型中的任何一种。字符串需要用双引号括起来，但其余的不需要:

```js
{
   "num":2,
   "decimal":2.5,
   "boolean":true,
   "array":[
      1,
      2,
      3,
      true,
      null
   ]
}
```

与 JavaScript 对象非常相似，键值对后面需要一个逗号，除非它是对象中的最后一对。

所有当前的浏览器都带有用于解析 JSON 的原生 JS 方法。有两种主要方法:

*   `JSON.stringify()`:获取一个 JavaScript 对象并从中产生一个 JSON 字符串。
*   `JSON.parse()`:获取一个 JSON 字符串，并将其解析为一个 JavaScript 对象。

“我可以使用”网站( [`http://caniuse.com/json`](http://caniuse.com/json) )显示了当前所有浏览器都支持 JSON(见图 8-1 )。

img/A310335_2_En_8_Fig1_HTML.jpg)

图 8-1。

Table showing JSON support across multiple browsers

## 用 JavaScript 解析 JSON

从一个基本的 JSON 字符串开始:

```js
var json = '{ "person" : { "age" : 20, "name" : "Jack" } }';
```

现在，JavaScript 在这里看到的只是一个字符串。它不知道它其实是 JSON。您可以将它传递给`JSON.parse()`以将其转换成 JavaScript 对象:

```js
var parsed = JSON.parse(json);
console.log(parsed);
```

这给了你:

```js
{  person:   { age: 20, name: 'Jack' } }
```

现在它是一个普通的 JavaScript 对象，您可以访问属性，正如您所期望的那样，使用以下两种符号之一:

```js
console.log(parsed.person);
console.log(parsed.person["age"]);
```

这给出了以下内容:

```js
{ age: 20, name: 'Jack' }
20
```

如果 JSON 出错，就会看到一个错误。以下面的无效 JSON 为例:

```js
var invalid = '{ person: "Jack" }';
```

这是无效的，因为键`person`应该用引号括起来。尝试在 Google Chrome 中运行`JSON.parse(invalid)`会得到这个结果(其他浏览器可能会显示稍微不同的错误信息):

```js
SyntaxError: Unexpected token p
```

这很容易解决，如下所示:

```js
var invalid = '{ "person": "Jack" }';
```

您可以反过来将对象转换为字符串:

```js
var json = {
  person: {
    age: 20,
    name: "Jack"
  }
}
console.log(JSON.stringify(json));
```

这将为您提供一个包含以下内容的字符串:

```js
{"person":{"age":20,"name":"Jack"}}
```

当处理来自 jQuery Ajax 调用的 JSON 响应时，您不必太担心解析 JSON。jQuery 会帮你解决这个问题。

## 带有 jQuery 的 Ajax

jQuery 附带了`jQuery.ajax()`，一种复杂而强大的处理 Ajax 请求的方法( [`http://api.jquery.com/jQuery.ajax/`](http://api.jquery.com/jQuery.ajax/) )。这个方法与您见过的其他方法不同，因为您不是在包含元素的 jQuery 对象上调用它，而是在 jQuery 对象本身上调用它。大多数方法是在元素集上调用的；例如:

```js
$("div").addClass("foo");
```

这将对 jQuery 对象`$("div")`中的每个元素调用`addClass()`方法，该对象是页面上的所有`div`元素。然而，使用`$.ajax()`方法，您只需调用

```js
$.ajax(...)
```

看看如何向一个虚构的 URL 发出请求来获取一些 JSON。稍后，您将使用一个实际的 API，但是现在，请熟悉这个方法。使用`$.ajax()`方法，您可以传入一个参数，它是选项的对象，或者您可以传入两个参数。第一个是要传入的 URL，第二个是选项的对象。我们更喜欢第一种方法—传入一个包含 URL 属性的对象，例如:

```js
$.ajax({
  "url": "/myurl",
  //more settings here
});
```

或者

```js
$.ajax("/myurl", { ... });
```

我们更喜欢第一种方法，因为我们认为将每个选项放在一个对象中，并将每个选项放在自己的行上更清晰。因此，这是我们将在整本书中使用的风格。这也是我们看到大多数其他人使用的方法，这是效仿的另一个好理由。但是，如果您喜欢其他语法，请随意使用。

最重要的参数是 URL，它可以是本地 URL(与脚本在同一个域中)或外部 URL(托管在不同的域中)。如果您想使用外部 URL，还需要做一些工作，所以现在，假设它是一个本地 URL，将返回 JSON 格式的数据。稍后您将获得外部 URL。

该 URL 相对于脚本加载到的页面。这可能因您的站点结构而异，因此确定脚本将访问哪个 URL 的最佳方法是将其设为绝对 URL，也就是说，在开头添加一个“/”，以便 URL 相对于域根。

这些年来，可以设置的属性列表不断增加。完整列表请参考文档( [`https://api.jquery.com/jQuery.ajax/`](https://api.jquery.com/jQuery.ajax/) )。

这里我们将概述几个重要的属性来说明如何使用 jQuery 从服务器发出请求。

添加 URL 后，您还可以添加类型。这是应该提出的请求类型。缺省值是`GET`，这是您请求从 URL 获取数据的时候。另一个是`POST`，就是你要向服务器发送(或者 post)数据的时候。

接下来是`dataType`，它表示返回给您的数据类型。jQuery 在这里相当聪明，因为它能够相当准确地猜测，但是我们喜欢明确地设置`dataType`，几乎总是设置为“json”。

## Ajax 请求的配置与回调

为了查看 Ajax 调用的成功或失败，您可以链接`done()`或`fail()`方法:

```js
$.ajax({
"url" : 'https://jsonplaceholder.typicode.com/posts'
}).done(function(data){
      //if the call is successful
      console.log(data)
}).fail(function(jqXHR, textStatus, errorThrown){
     //if the call is not successful
}).always(function(){
    //runs all the time
});
```

**Note**

从 jQuery 1.8 开始，不推荐使用`error()`和`success()`，这意味着不应该使用它们；相反，请使用以下内容:

`done()`，替代`success()`

`fail()`，替代`error()`

`always()`，无论请求是否成功都会运行

## Ajax 的异步特性

再次注意 Ajax 调用是异步的，这一点很重要。当某个东西是异步的时，它在后台运行，并且不会阻止你的代码的其他部分的执行。这也称为非阻塞。异步运行会使它成为非阻塞的，因为它不会阻止下面的代码执行。一些基本的东西，比如对`console.log`的调用，被阻塞了，因为当它运行时(尽管只是一小段时间)，在它完成之前，其他任何东西都不能运行。

当您发出 Ajax 请求时，无论 Ajax 调用是否结束，Ajax 请求代码之后的代码都会立即运行。当你看第七章的动画时，你必须使用回调函数，因为动画下面的代码会立即运行。动画也是异步的，正如您在动画中使用回调一样，您也可以在 Ajax 中这样做。因此，您不能只在函数中返回您的数据，因为当 Ajax 方法被调用时，数据将花费任意长的时间返回给您，并且它是在您的其他代码执行时发生的。因此，您将知道只有在获得数据后才会运行的函数链接起来。这很像您在动画元素中使用的回调，您知道只有在动画完成后才会运行。

## 完整示例

把这些都放在一个例子里。像往常一样，获取一个`index.html`页面，对于本例，它应该只包含以下内容:

```js
<!DOCTYPE html>
<html>
  <head>
    <title>Chapter 08, Exercise 01</title>
    <script src="jquery.js"></script>
    <script src="app.js"></script>
  </head>
  <body>
  </body>
</html>
```

不需要任何实际的 HTML 元素或样式表。接下来，创建一个名为`sample.json`的文件。这将包含一些 JSON，您将通过 Ajax 请求获取这些 JSON。将以下内容放入其中:

```js
  "people": [
    { "name": "Jack", "age" : 20 },
    { "name": "Grant", "age": 21 },
    { "name": "Lisa", "age": 21 }
  ]
}
```

这是一个 JSON 对象，包含一个带有`age`和`name`属性的人员数组。在您的`app.js`文件中实现 Ajax 调用。注意下面是如何使用`/sample.json`中的`url`的。这意味着 JSON 文件必须位于项目根目录中。如果没有，或者如果你宁愿把它放在子目录中，修改这个。

```js
$(function() {
  $.ajax({
    "url": "/sample.json",
    "type": "get",
    "dataType": "json",
  }).done(function(results){
    console.log(results);
     });
});
```

### 设置本地开发服务器

由于 Ajax 的内部特性，您将无法在浏览器中打开`index.html`文件。您需要在本地服务器上运行代码才能正常工作。如果你在 macOS 上，你可以通过 Python 轻松地运行一个简单的 HTTP 服务器，Python 是默认安装在 macOS 机器上的。只需在项目目录下的终端窗口中运行以下命令:

`python -m simple httpserver` (python -m 简单 http 服务器)

然后你可以在浏览器中加载`http://localhost:8080`来查看它。设置本地服务器的另一种跨平台方式是使用 Node.js. Node.js 可以安装在所有平台上。得到它的一个方法是去 [`https://nodejs.org`](https://nodejs.org) 。这将为您的平台提供运行时。

安装后，Node.js 包含一个包管理器。节点包管理器(npm)允许您下载 JavaScript 内置的工具，对于本章的目的，它将允许您使用 Node.js 作为本地服务器。

要使当前文件夹成为 web 服务器的根目录，您必须使用 macOS 上的终端或 Windows 上的命令行工具(例如 Git Bash)。在命令行中，导航到要提供服务的文件夹，并安装 http-server 模块。使用命令`npm install http-server –g`。`–g`标志表示将在全球范围内安装。安装后，您可以将任何文件夹设置为服务器。

如果您尚未找到想要提供的文件夹，请确保导航到该文件夹。然后通过键入`http-server`启动服务器。这将创建一个服务器，您现在可以打开浏览器并转到 localhost:8080。

一旦你设置好了，在你的浏览器中查看站点并打开开发者工具。你应该会看到类似图 8-2 的东西，它显示了 Chrome 开发者工具，但是所有的开发者工具都应该显示相似的输出。

![img/A310335_2_En_8_Fig2_HTML.jpg](img/A310335_2_En_8_Fig2_HTML.jpg)

图 8-2。The object parsed from the JSON that the Ajax call returned

您可以看到 jQuery 将 JSON 转换成了一个对象——因此您不必进行解析阶段。如果你给 Ajax 方法一个错误的 URL，你会看到一个抛出的错误，如图 8-3 所示。

![img/A310335_2_En_8_Fig3_HTML.jpg](img/A310335_2_En_8_Fig3_HTML.jpg)

图 8-3。The error thrown if the Ajax URL is incorrect, shown in the Chrome developer tools console

现在看看如果你定义了`fail()`方法会发生什么(见图 8-4 ):

```js
$(function() {
  $.ajax({
    "url": "/sample2.json",
    "type": "get",
    "dataType": "json"
  }).fail(function(){
      console.log(‘fail’, arguments);
   });
});
```

您可以通过`fail()`函数输出传递回来的细节，但我们从未真正发现它有什么大用处。

![img/A310335_2_En_8_Fig4_HTML.jpg](img/A310335_2_En_8_Fig4_HTML.jpg)

图 8-4。The output from the fail() function , shown in the Chrome developer tools console

就像你在动画中看到的`fadeIn()`和`fadeOut()`便利类型的方法一样，Ajax 也有一些。您可以使用`getJSON()`方法( [`http://api.jquery.com/jQuery.getJSON/`](http://api.jquery.com/jQuery.getJSON/) )将前面的示例修改如下:

```js
$(function() {
  $.getJSON("/sample.json", function(data) {
    console.log(data);
  });
});
```

这相当于以下内容:

```js
$.ajax({
  "url": "/sample.json",
  "dataType": "json"
}).done(function(){
});
```

如你所见，它节省了一点工作。您会注意到没有定义错误消息。这是因为`getJSON()`只支持在 Ajax 请求成功时定义一个函数。您可能认为这是可以接受的，但是这是处理错误的最佳实践，所以您可能会像我们一样，坚持直接使用`$.ajax()`，这样您就可以定义一个错误处理程序。

幸运的是，在 jQuery 1.5 之后，这一切都变得更容易了，延迟（[`api.jquery.com/category/deferred-object/`](https://api.jquery.com/category/deferred-object/)），这是以一种更好的方式管理回调的方法。延迟非常强大，但是您只需要了解 Ajax 工作的皮毛。

## 了解 `jqXHR` 对象

让我们花点时间来了解一下`jqXHR`对象。这是一个浏览器本机`XMLHttpRequest`对象的包装器 Ajax 请求只需 JavaScript 就能完成，让您的生活变得更加轻松。每个 jQuery Ajax 方法——既有像`$.getJSON()`这样方便的方法，也有主要的`$.ajax()`方法——都返回这个对象的一个实例。然后你可以做的是在上面添加你的回调方法，这意味着你不必在 Ajax 方法的调用中定义它们。例如，而不是:

```js
$.ajax({
  "url": "/someUrl",
  "success": function() {
    //before deferred objects
    //do something here
  }
});
```

您可以这样做:

```js
var req = $.ajax({
  "url": "/someUrl"
});

req.done(function() {
  //do something
});
```

您将`$.ajax()`（`jqXHR`对象）的返回值保存到一个变量中，然后可以在该变量上声明回调函数，这样更简洁。

看看传递给这些函数的参数，从`done(response, status, jqXHR)`开始:

*   `response`是来自服务器的响应；通常，服务器已经响应了 JSON。

*   `status`是表示状态的字符串；有了`done()`，几乎总是`"success"`。

*   `jqXHR`返回`jqXHR`对象。

与`fail()`，顺序略有不同；它与您之前使用的错误回调中的参数顺序相同:

```js
.fail(jqXHR, status, errorThrown)
```

向`always()`传递与`.done()`或`fail()`相同的参数，这取决于哪一个运行（它们不可能同时运行）。

这样做的真正好处是，您可以设置多个回调:

```js
var req = $.ajax({
  "url": "/someUrl"
});

req.done(function() {
  //do something
});
req.done(function() {
  //do something else
});

req.always(function() {
  //always do this
});
```

这意味着，如果您在获取数据时有多件事情要做，您可以将它分成多个功能，以使事情更有条理。无论 Ajax 请求是成功还是失败，`.always()`回调对于执行某些事情非常有用。从这本书的这一点开始，我们将使用这种回调风格，我们鼓励你也这样做。

## 一个真正的 API: TVmaze

TVmaze（[`http://www.tvmaze.com`](http://www.tvmaze.com)）是一个面向各种电视节目粉丝的网站。这个站点还有一个免费开放的 API，可以返回 JSON 对象格式的结果。你可以在[`http://www.tvmaze.com/api`](http://www.tvmaze.com/api)找到文档。

例如，如果您想获得关于电视节目或电影的信息，您可以使用带有`shows?q=showName`的 URL，其中占位符`showName`是您正在搜索的节目的名称。这将返回一个 JSON 对象，其中包含 ID、语言和摘要等信息。搜索“重力瀑布”（[`http://api.tvmaze.com/search/shows?q=Gravity%20Falls`](http://api.tvmaze.com/search/shows?q=Gravity%20Falls)）会返回一个类似于图 8-5 所示的物体。

![img/A310335_2_En_8_Fig5_HTML.jpg](img/A310335_2_En_8_Fig5_HTML.jpg)

图 8-5。The results of a call to the TV Maze API, returned as a JSON object

有了这些信息，你现在可以提出更具体的要求。可以拿着身份证号点播所有剧集。文档使用`:id`作为占位符。调用[`API . TV maze . com/shows/:id/episodes`](http://api.tvmaze.com/shows/:id/episodes)检索剧集列表。代码应该是这样的:

```js
$(function() {
  var req = $.ajax({
    url: " http://api.tvmaze.com/shows/396/episodes "
  });
  req.done(function(data) {
    console.log(data);
  });
});
```

加载控制台，看看会得到什么（见图 8-6）。

![img/A310335_2_En_8_Fig6_HTML.jpg](img/A310335_2_En_8_Fig6_HTML.jpg)

图 8-6。A partial list of results from the network section of Chrome’s developer tools

可能存在调用远程服务器返回错误的情况。可能是这样的:“XMLHttpRequest 无法加载[`http://api.mysite.com`](http://api.mysite.com)。访问控制允许来源不允许来源`http://localhost:8000`。

请注意，不是所有的浏览器都会解释 Ajax 请求失败的原因，而只会通知您失败了。如果你对请求失败的原因有疑问，在浏览器中加载是个好主意，你知道浏览器会更明确地显示错误，比如 Chrome 的控制台。

这涉及到安全问题。默认情况下，浏览器不允许一个域对另一个域上的 URL 进行 Ajax 调用来获取数据，因为这可能有潜在的危险。Mozilla 开发者网络（[`https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS)）很好地解释了这一点:

> When a resource requests resources from different domains, protocols or ports, it sends out HTTP requests from different sources. For example, an HTML page from http://domain-a.com sends a < img > src request to http://domain-b.com/image.jpg. Nowadays, many pages on the web load resources from different fields, such as CSS style sheets, images and scripts. For security reasons, browsers restrict cross-source HTTP requests from within scripts. For example, XMLHttpRequest and Fetch follow the homologous policy. Therefore, web applications using XMLHttpRequest or Fetch can only make HTTP requests to their own domains. In order to improve web applications, developers require browser vendors to allow cross-domain requests.

当然，当涉及到使用第三方 API 时，这是不实际的，因此，存在许多变通办法。一种解决方法是跨源资源共享（CORS），它允许服务器在其响应中包含一个标头，说明跨源请求是有效的。

另一种解决方案，也是现在常用的一种，是使用 JSONP，它代表 JSON Padded。Johnny Wey（[`https://johnnywey.wordpress.com/2012/05/20/jsonp-how-does-it-work/`](https://johnnywey.wordpress.com/2012/05/20/jsonp-how-does-it-work/)）的一篇博客文章对此进行了详细的解释，但这篇博客文章特别触及到了其工作原理的本质:

# JSONP 的工作原理

> The idea of JSONP is actually very simple: put a script tag into DOM and reference a resource that returns JSON data. Let the server return JSON with "padding" (the "p" part of JSONP), which performs a function to wrap the incoming data.

此时，您可能已经意识到了一些事情：您不能向服务器发出请求来访问 JSON，但是您可以包含外部样式表或脚本。例如，第一章向您展示了如何将来自 Google CDN 的 jQuery 源代码包含在常规的`script`标签中：

```js
<script src="http://ajax.googleapis.com/ajax/libs/jquery/3.2.1/jquery.min.js"></script>
```

如果您可以将所需数据的 URL 放入一个`script`标记中，并以 JavaScript 脚本的形式获得服务器的响应，从而允许您获取数据，会怎么样？JSONP 就是这样工作的。只要服务器支持它（大多数流行的 API 都会支持），您就可以使用它。它的工作原理是将来自服务器的响应封装在一个函数中。例如，服务器可能会响应：

```js
someFunction(data);
```

`data`是 JSON 数据。然后将它作为常规 JavaScript 包含在您的页面中，然后您可以定义`someFunction`来处理数据。这就是 JSONP 的工作方式。令人欣慰的是，jQuery 为您做了所有这些，使它变得更容易；因此，在使用 jQuery 时，您不需要担心这些细节，但是知道事情是如何工作的是很好的。

## 使用 jQuery 实现 JSONP

那么，使用 jQuery 有多容易呢？难以置信。这里有一个例子：

```js
$(function() {
  var req = $.ajax({
    url: "http://api.remote-site.com/show/626625"
  });
  req.done(function(data) {
    console.log(data);
  });
});
```

将`dataType`属性添加到`ajax`调用中：

```js
$(function() {
  var req = $.ajax({
    url: "http://api.remote-site.com/show/626625",
    dataType: "jsonp"
  });
  req.done(function(data) {
    console.log(data);
  });
});
```

## 注意事项

在继续之前，JSONP 有一个重要的警告值得一提，那就是如果出错，错误回调将不会运行。这是一个不幸的交易，你不得不绕开它。

## 摘要

多么精彩的一章！

*   向您介绍了 Ajax 请求的概念并展示了它是如何工作的。
*   您了解了术语“异步”的含义。
*   您已经熟悉了 JavaScript 对象符号（JSON）。
*   您研究了 JSON 和跨来源请求的问题，以及如何使用 JSONP 克服这些问题。
*   您看到了如何使用 jQuery 及其提供的方法进行 Ajax 调用。
*   您向外部 API 发出了请求，并获得了数据。

在下一章，我们开始编写我们的第一个 jQuery 插件。