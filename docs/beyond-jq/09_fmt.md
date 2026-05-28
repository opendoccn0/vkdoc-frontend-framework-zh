# 九、AJAX 请求：动态数据和页面更新

AJAX，即异步 JavaScript 和 XML，是 web API 提供的一个特性，它允许在不重新加载整个页面的情况下从服务器更新或检索数据。浏览器最初没有这种功能。没有这个特性的时代标志着 web 的婴儿期，随之而来的是不太理想的用户体验，导致大量冗余字节在客户机和服务器之间循环。这种原始模式的低效率由于互联网带宽受到当今标准的极大限制而变得更加复杂。早在 1999 年，当微软首次将`XMLHTTP`作为 ActiveX 控件引入 Internet Explorer 5.0 时，<sup>1</sup> 大约 95%的互联网用户受到 56 Kbps 或更慢的拨号连接的限制。<sup>2</sup>

`XMLHTTP`是在微软的 Internet Explorer 浏览器中实现的专有 JavaScript 对象，它代表了 web 开发技术和用户体验的巨大飞跃。它是第一个全功能的内置传输，用于集中客户端/服务器通信，允许在不替换整个页面的情况下进行更新。以前，即使页面上只有一小部分数据发生了变化，也必须重新加载整个页面。这种新传输的初始 API 与其现代的标准化表亲相匹配:`XMLHttpRequest`。本质上，这个对象允许开发人员构造一个`new`传输实例，向任何端点(在同一个域上)发送 GET、POST、PUT、PATCH 或 DELETE 请求，然后以编程方式检索服务器响应的状态和消息体。尽管老化的`XMLHttpRequest`最终将被 Fetch API<sup>3</sup>所取代，但它在没有对手的情况下茁壮成长，并且在大约 15 年的时间里基本没有变化。

## 掌握 AJAX 通信的概念

在处理 AJAX 通信时，理解几个关键概念至关重要:

1.  异步操作。
2.  超文本传输协议，也称为 HTTP。
3.  JSON、URL 编码和多部分格式编码。
4.  同源政策。

除了对 web 套接字的介绍之外，前两项将在本节中直接讨论(web 套接字不像其他一些概念那样重要，但仍然有潜在的用处)。列表中的最后两个将在本章稍后讨论。

### 异步很难

根据我在 AJAX 通信方面的丰富经验，以及对其他开发人员在 web API 方面的观察，这个特性最吸引人的地方也是最令人困惑的地方。JavaScript 对异步操作的抽象不如其他更传统的语言，比如 Java。除了对发生在带外的任务(比如 AJAX 请求)缺乏直观的本地支持之外，目前有三种不同的常见方法来处理这些类型的异步操作。这些方法包括回调、承诺和异步函数。尽管对异步操作的本机支持已经随着时间的推移而改进，但大多数开发人员仍然必须显式地处理这些类型的任务，这可能是一个挑战，因为它通常需要相应地构造所有周围的代码。这通常会使软件开发人员处理异步调用的工作变得笨拙，并导致代码变得复杂。这当然增加了风险，并可能给底层应用带来更多的错误。

回调将在本章中演示，承诺也是如此。承诺和回调都在第十一章中有更详细的介绍，还有异步函数，这是 ECMAScript 2017 规范中定义的一个功能，旨在使处理异步操作(如 AJAX 请求)变得异常简单。然而，一些开发人员没有使用异步函数的奢侈(由于截至 2016 年缺乏当前的浏览器支持)，因此处理 AJAX 请求的现实仍然是，您必须接受它们的异步特性，而不是躲避它。起初，这很令人费解。即使在您成功地掌握了这个概念之后，也要预料到在不太重要的情况下会经常遇到挫折，比如在处理嵌套的异步请求时。如果这一点在之前的经历中还不清楚，当你完成这一章的时候，你甚至会意识到这种复杂性。尽管如此，在处理 AJAX 请求时，这个概念可能是最重要的。

### 超文本传送协议

用于浏览器和服务器之间通信的主要协议当然是 HTTP，它代表超文本传输协议。Web 之父蒂姆·伯纳斯·李于 1991 年创建了第一个官方 HTTP 规范<sup>4</sup>。第一个版本是和 HTML 一起设计的，第一个 web 浏览器只有一个方法:GET。当浏览器请求一个页面时，将发送一个 GET 请求，服务器将使用构成请求页面的 HTML 进行响应，然后 web 浏览器将呈现该页面。在 AJAX 作为补充规范被引入之前，HTTP 主要局限于这个工作流。

尽管 HTTP 最初只有一个方法——GET——但随着时间的推移，又增加了几个。目前，HEAD、POST、PUT、DELETE 和 PATCH 都是当前规范第 2 版的一部分，该规范由互联网工程任务组(IETF)维护为 RFC 7540。<sup>5</sup> GET 请求应该有一个空的消息体(请求有效负载)，以及一个描述请求 URI(通用资源指示符)中引用的资源的响应。这是一种“安全”的方法，因此在处理该请求时，服务器端不会对资源进行任何更改。HEAD 与 GET 非常相似，只是它返回一个空的消息体。然而，HEAD 是有用的，因为它包括一个响应头—`Content-Length`—其值等于请求被 GET 所传输的字节数。例如，这对于在不实际返回整个文件的情况下检查文件的大小很有用。HEAD，正如你所料，也是一个“安全”的方法。

DELETE、PUT、POST 和 PATCH 是不安全的，因为它们可能会更改服务器上的相关资源。在这四个“不安全”的方法中，有两个——PUT 和 DELETE——被认为是幂等的，这意味着即使它们被多次调用，它们也将总是产生相同的结果。PUT 通常用于替换资源，而 DELETE 显然用于删除资源。PUT 请求应该有一个描述更新的资源内容的消息体，而 DELETE 不应该有有效负载。POST 不同于 PUT，它将创建一个新的资源。最后，PATCH，一种相对较新的 HTTP 请求方法，<sup>6</sup> 允许以非常特定的方式修改资源。这个请求的消息体准确地描述了应该如何修改资源。PATCH 不同于 PUT 方法，因为它不完全替换引用的资源。

所有 AJAX 请求都将使用其中一种方法与服务器进行动态通信。请注意，旧浏览器可能不支持 PATCH 等新方法。在本章的后面，我将更详细地介绍如何正确使用这些方法，以及如何将 AJAX 请求规范与这些方法结合使用，以生成高度动态的 web 应用。

### 预期和意外反应

理解客户机和服务器之间的通信协议是一个非常重要的概念。当然，发送请求是其中的一部分，但是对这些请求的响应也同样重要。请求有消息头和可选的消息体(有效负载)，而响应由三部分组成:响应消息体、消息头和状态代码。状态代码对于响应是唯一的，并且通常可以在底层传输实例上访问(比如`XMLHttpRequest`或`fetch`)。状态代码通常是三位数，通常可以根据最高有效位进行分类。200 级状态代码表示成功，300 用于重定向，而 400 级和 500 级状态表示某种错误。这些都在 RFC 2616 中有详细的正式定义。<sup>7</sup>

正如用`try` / `catch`块处理代码异常很重要一样，处理异常的 AJAX 响应也同样重要。虽然 200 级的响应通常是预期的，或者至少是期望的，但是您还必须考虑意外的或者不期望的响应，比如 400 级和 500 级，或者甚至是状态为`0`的响应(如果请求由于网络错误而终止或者服务器返回完全空的响应，这种情况可能会发生)。我观察到，简单地忽略异常情况似乎很常见，这不仅限于 HTTP 响应的处理。其实我自己也为此感到内疚。

### Web 套接字

与传统的 AJAX 请求相比，Web 套接字是一个相对较新的 web API 特性。它们于 2011 年由 IETF(互联网工程任务组)在 RFC 6455<sup>8</sup> 中首次标准化，目前受到除 Internet Explorer 9 之外的所有现代浏览器的支持。Web 套接字在许多方面不同于纯粹的 HTTP 请求，最显著的是它们的生存期。尽管 HTTP 请求的寿命通常很短，但 web 套接字连接意味着在应用实例或网页的生命周期内保持开放。web 套接字连接以 HTTP 请求开始，这是初始握手所必需的。但是在这个握手完成之后，客户机和服务器就可以随意交换数据了，无论它们同意什么格式。这个 web 套接字协议允许客户端和服务器之间真正的实时通信。尽管本章没有更深入地探讨 web 套接字，但我觉得至少提到它们是有用的，因为它们确实说明了 JavaScript 发起的异步通信的另一种方法。

## 发送获取、发布、删除、上传和修补请求

jQuery 通过恰当命名的`ajax()`方法为 AJAX 请求提供了一流的支持。通过这种方法，您可以发送任何类型的 AJAX 请求，但是 jQuery 也为一些标准化的 HTTP 请求方法提供了别名——比如`get()`和`post()`——这样可以节省一些击键的时间。web API 提供了两个对象，`XMLHttpRequest`和`fetch`，用于从浏览器向服务器发送任何类型的异步请求。所有浏览器都支持`XMLHttpRequest`，但`fetch`相对较新，并非所有现代浏览器都支持，尽管有一种实心 polyfill 可为所有浏览器提供支持。

使用 jQuery 向服务器端点发出一个简单的 GET 请求，带有一个简单的响应处理程序，如下所示:

```javascript
$.ajax({
  url: '/api/data',
  method: 'GET',
  success: function(response) {
    console.log(response);
  }
});
```

# HTTP请求方法

在前面的代码中，我们向`/my/name`服务器端点发送一个 GET 请求，并期待一个包含名称值的明文响应，然后我们将它打印到浏览器控制台。如果请求失败（比如服务器返回一个错误状态代码），就会调用`failure`函数。在这种情况下，我使用 jQuery 的`ajax()`方法及其别名返回的`promise-like object (or “thenable”)`。jQuery 提供了几种处理响应的方法，但是我将特别关注前面演示的那种。第十一章讲述了更多关于承诺的内容，这是 JavaScript 的标准化部分。

```js
$.get('/my/name').then(
  function success(name) {
    console.log('my name is ' + name);
  },
  function failure() {
    console.error('Name request failed!');
  }
);
```

**Note**

除非开发人员工具已打开，否则在 Internet Explorer 9 和更早版本中，`console`对象不可用。

同样的请求，在没有 jQuery 的情况下发送，可以在所有浏览器中使用，需要更多的输入，但肯定不会太难：

```js
var xhr = new XMLHttpRequest();
xhr.open('GET', '/my/name');
xhr.onload = function() {
  if (xhr.status >= 400) {
    console.error('Name request failed!');
  }
  else {
    console.log('my name is ' + xhr.responseText);
  }
};
xhr.onerror = function() {
  console.error('Name request failed!');
};
xhr.send();
```

当请求完成并且收到一些响应时，调用`onload`。不过，这可能是一个错误响应，所以我们必须通过查看响应状态代码来确认。如果请求在某个非常低的级别失败，比如由于 CORS 错误，就会调用`onerror`。`onload`属性是我们可以轻松设置响应处理程序的地方。从这里，我们可以确保响应已经完成，然后可以确定请求是否成功，并获得响应数据的句柄。所有这些都可以在我们创建并分配给`xhr`变量的`XMLHttpRequest`实例中获得。从前面的代码中，您可能会对 web API 不支持像 jQuery 这样的承诺感到有点失望。这是真的，直到 WHATWG 创建了`fetch` API <sup>9</sup> 。Fetch API 为老化的`XMLHttpRequest`传输提供了一个现代的本地替代品，目前它受到 Firefox、Chrome、Opera 和 Microsoft Edge 的支持，Safari 的支持也即将到来。让我们用`fetch`来看看这个例子：

```js
fetch('/my/name').then(function(response) {
  if (response.ok) {
    return response.text();
  }
  else {
    throw new Error();
  }
}).then(
  function success(name) {
    console.log('my name is ' + name);
  },
  function failure() {
    console.error('Name request failed!');
  }
);
```

代码不仅包含了 promises 规范，还删除了很多常见于`XMLHttpRequest`的样板文件。在这一章中，你会看到更多关于`fetch`的例子。请注意，除了方法说明符之外，前面的任何示例对于 HEAD 请求都是相同的。您还会注意到`fetch`返回一个`Promise`，类似于 jQuery 的`ajax()`。不同之处在于，当执行非成功状态代码时，jQuery 会执行 error 函数。`fetch`仅当发生低级网络错误时，才会像`XMLHttpRequest`一样执行此操作。但是，当服务器返回一个带有错误代码的响应时，我们可以通过传递给第一个 promise 处理程序的`Response`对象上的`ok`属性，通过抛出一个异常来触发我们的错误函数。

许多通过 jQuery 学习 web 开发的开发人员可能认为，当您调用`$.ajax()`方法时，这个库正在做一些神奇而复杂的事情。这与事实相去甚远。所有繁重的工作都由浏览器通过`XMLHttpRequest`对象来完成。jQuery 的`ajax()`只是对`XMLHttpRequest`的包装。使用浏览器对 AJAX 请求的内置支持并不困难，您马上就会看到这一点。即使是跨来源的请求，没有 jQuery 也不简单——您将看到没有 jQuery 它们实际上是如何变得更容易。

## 发送发布请求

我已经演示了如何使用 jQuery、`XMLHttpRequest`和`fetch`从服务器端点获取信息。但是其他一些可用的 HTTP 方法呢？假设您想向服务器添加一个新名称，而不是获取一个名称。对于这种情况，最合适的方法是 POST。要添加的名称将包含在我们的请求有效负载中，这是发送帖子时包含此类数据的常见位置。为了简单起见，我们将使用文本/普通的 MIME 类型来发送名称（我将在本章后面介绍更高级的编码技术）。我在这里也将省略响应处理代码，以便我们可以专注于关键概念：

```js
$.ajax({
  method: 'POST',
  url: '/user/name',
  contentType: 'text/plain',
  data: 'Mr. Ed'
});
```

我们使用 jQuery 的通用`ajax()`方法，所以我们可以指定各种参数，比如请求的`Content-Type`头。这将发送一个 POST 请求，其明文正文包含文本“Mr. Ed”。在这种情况下，我们必须显式指定`Content-Type`，因为 jQuery 会将这个头设置为“application/x-www-form-urlencoded ”，这不是我们想要的。

使用`XMLHttpRequest`的相同 POST 请求如下所示：

```js
var xhr = new XMLHttpRequest();
xhr.open('POST', '/user/name');
xhr.send('Mr. Ed');
```

不使用 jQuery 发送这个请求实际上需要更少的代码行。默认情况下，`XMLHttpRequest`<sup>10</sup>将`Content-Type`设置为“text/plain ”，因此我们不需要弄乱任何请求头。我们可以方便地将请求体作为参数传递给`send`方法，如前所述。

如果你的目标是接受最新最好的网络标准，你可以试着用`fetch`来发送这篇文章：

```js
fetch('/user/name', {
  method: 'POST',
  body: 'Mr. Ed'
});
```

发送这个请求看起来类似于 jQuery，但是没有太多的样板文件。像`XMLHttpRequest`，`fetch`基于请求负载智能地设置请求`Content-Type`（在某些情况下），所以我们不需要指定这个请求头。 <sup>11</sup>

## 发送上传请求

POST 请求通常用于创建新资源，而 PUT 请求通常用于替换现有资源。例如，PUT 更适合于替换现有产品的信息。请求的 URI 标识要用位于主体中的新信息替换的资源。为了简单地说明使用 jQuery、`XMLHttpRequest`和`fetch`发送 PUT 请求，我将演示更新现有用户记录的手机号码：

```js
$.ajax({
  method: 'PUT',
  url: '/user/1',
  contentType: 'text/plain',
  data: //complete user record including new mobile number
});
```

这个使用 jQuery 的 PUT 请求看起来与之前展示的 POST 几乎相同，除了`method`属性。这个用户是通过他们的 ID 来标识的，这个 ID 恰好是 1。看到用`XMLHttpRequest`发送 PUT 与前面的例子相似，您可能不会感到惊讶：

```js
var xhr = new XMLHttpRequest();
xhr.open('PUT', '/user/1');
xhr.send(/* complete user record including new mobile number */);
```

正如所料，Fetch API 提供了最简洁的方法:

```js
fetch('/user/1', {
  method: 'PUT',
  body: //complete user record including new mobile number
});
```

### 发送删除请求

删除请求类似于放置请求，因为要操作的资源是在请求 URI 中指定的。主要区别在于，尽管 RFC 7231 没有明确规定，但删除请求通常不包含消息体。IETF 文档提到了消息体实际上给请求者带来问题的可能性: <sup>13</sup>

*   删除请求消息中的负载没有定义的语义；在删除请求中发送有效负载正文可能会导致一些现有的实现拒绝该请求。

这意味着，除了要操作的资源之外，指定参数的唯一安全方法是将它们作为查询参数包含在请求 URI 中。除了这种例外情况，删除请求以与 put 相同的方式发送。和 PUT 请求一样，DELETE 请求也是幂等的。请记住，幂等请求无论被调用多少次，其行为都是一样的。如果删除同一资源的多次调用导致例如删除不同的资源，这将是非常令人惊讶的。

使用 jQuery 删除资源的请求如下所示:

```js
$.ajax('/user/1', {method: 'DELETE'});
```

同样的简单请求，使用`XMLHttpRequest`，只需要两行额外的代码就可以实现:

```js
var xhr = new XMLHttpRequest();
xhr.open('DELETE', '/user/1');
xhr.send();
```

最后，我们可以使用非常优雅的 Fetch API 在许多现代浏览器中本地发送这个删除请求(或者在任何带有对`fetch`(在 GitHub 上维护) <sup>14</sup> 的 polyfill 的浏览器中)

```js
fetch('/user/1', {method: 'DELETE'});
```

用`fetch`发送这个请求就和`$.ajax()`一样简单；我们可以很容易地在一行中写出全部内容，而不会失去可读性。

### 发送补丁请求

如前所述，补丁请求在 HTTP 场景中相对较新，用于更新现有资源的一部分。以我们之前的 PUT 请求为例，我们只想更新用户的手机号码，但是还必须在我们的 PUT 请求中包含所有其他用户数据。对于小记录，这可能没问题，但是对于大记录，这可能是对带宽的浪费。一种方法可能是为用户数据的每个部分定义特定的端点，或者根据 URI 查询参数确定要更新的数据，但这只会使我们的 API 变得混乱。对于这种情况，最好使用补丁请求。

让我们重新看看 PUT 示例，我们需要更新一个现有用户的手机号码，这次用的是 PATCH。jQuery 方法——使用简单的基于明文的键值消息体来指示要随新属性值一起更改的属性——如下所示:

```js
$.ajax({
  method: 'PATCH',
  url: '/user/1',
  contentType: 'text/plain',
  data: 'mobile: 555-5555'
});
```

**Note**

如果您的底层模型是 JSON，那么发送一个 JSON 补丁文档更合适。 <sup>15</sup> 但是我们还没怎么谈 JSON。我将在这一章的后面讨论这个问题。

请记住，我们可以使用我们为补丁请求主体选择的任何格式来指定要更新的数据，只要客户机和服务器达成一致。如果我们更喜欢使用`XMLHttpRequest`，同样的请求看起来像这样:

```js
var xhr = new XMLHttpRequest();
xhr.open('PATCH', '/user/1');
xhr.send('mobile: 555-5555');
```

为了完整起见，我将向您展示如何使用 Fetch API 发送完全相同的请求:

```js
fetch('/user/1', {
  method: 'PATCH',
  body: 'mobile: 555-5555'
});
```

## 编码请求和读取编码的响应

在上一节中，我谈到了所有编码方法中最简单的一种——text/plain——它是用于构成 HTTP 请求或响应的无格式文本的多用途 Internet 邮件扩展(MIME)。纯文本的简单是福也是祸。也就是说，它很容易使用，但只适合非常小和简单的情况。缺乏任何标准化的结构限制了它的表现力和实用性。对于更复杂(也更常见)的请求，有更合适的编码类型。在本节中，我将讨论另外三种 MIME 类型:“application/x-www-form-urlencoded”、“application/json”和“multipart/form-data”。在本节结束时，您不仅会熟悉这些额外的编码方法，还会理解如何在没有 jQuery 的情况下编码和解码消息，尤其是在发送 HTTP 请求和解析响应时。

### URL 编码

URL 编码可以发生在请求的 URL 中，也可以发生在请求/响应的消息体中。这种编码方案的 MIME 类型是“application/x-www-form-urlencoded”，数据由简单的键/值对组成。每个键和值由等号(`=`)分隔，而每对键和值由&符号(`&`)分隔。但是编码算法远不止这些。键和值可以进一步编码，这取决于它们的字符构成。非 ASCII 字符以及一些保留字符被替换为百分号(`%`)，后跟字符相关字节的十六进制值。W3C HTML5 规范的 HTML 表单部分对此做了进一步的定义。 <sup>16</sup> 这个描述可能有点过于简单，但对于本章的目的来说，它足够恰当和全面。如果您想了解更多关于这种 MIME 类型的编码算法，请看看规范，虽然它有点枯燥，可能需要一些阅读才能正确解析。

对于 GET 和 DELETE 请求，URL 编码的数据应该包含在 URI 的末尾，因为这些请求方法通常不应该包含有效负载。对于所有其他请求，消息体是放置 URL 编码数据的最合适位置。在这种情况下，请求或响应必须包含“application/x-www-form-urlencoded”的`Content-Type`头，这是编码方案的 MIME 类型。URL 编码的消息预计相对较小，尤其是在处理 GET 和 DELETE 请求时，因为现实世界中浏览器和服务器上存在 URI 长度限制。 <sup>17</sup> 虽然这种编码方式比 text/plain 更优雅，但是缺乏层次性意味着这些消息在某种程度上也限制了它们的表现力。但是，可以使用括号将子属性绑定到父属性。例如，具有一组子键/值对(即“child1”和“child2”)的值的“parent”键可以编码为“parent[child 1]= child 1 val&parent[child 2]= child 2 val”。事实上，这就是 jQuery 在将 JavaScript 对象编码成 URL 编码的字符串时所做的事情。

jQuery 的 API 提供了一个函数，该函数获取一个对象并将其转换为 URL 编码的字符串:`$.param`。例如，如果我们想将一对简单的键/值对编码成一个 URL 编码的字符串，我们的代码应该是这样的:

```js
$.param({
  key1: 'some value',
  'key 2': 'another value'
});
```

这一行将产生一个字符串“key 1 = some+value & key+2 = other+value”。application/x-www-form-urlencoded MIME 类型的规范声明空格是保留字符，应该转换为“加号”字符。然而，在实践中，ASCII 字符代码也是可以接受的。因此，同样的一对键/值对也可以表示为“key1 =某个%20 值& key % 202 =另一个% 20 值”。当我用 web API 介绍 URL 编码时，您将会看到一个这样的例子。

如果我们想要创建一个具有三个属性的新用户——姓名、地址和电话——我们可以向我们的服务器发送一个 POST 请求，其中包含 URL 编码的请求正文，其中包含新用户的信息。对于 jQuery，请求看起来像这样:

```js
$.ajax({
  method: 'POST',
  url: '/user',
  data: {
    name: 'Mr. Ed',
    address: '1313 Mockingbird Lane',
    phone: '555-555-5555'
  }
});
```

# jQuery 与 AJAX 数据编码详解

jQuery 确实让这变得相对直观，因为它允许您传入一个描述新用户的 JavaScript 对象。没有必要使用`$.param`方法。如前所述， jQuery 的`$.ajax()` API 方法假设一个“application/x-www-form-urlencoded”的`Content-Type`，它将您的`data`属性的值编码为自动匹配这个假设。在这种情况下，您根本不必考虑编码或编码类型。

尽管 web API 确实要求您了解编码类型，并且要求您在发送请求之前对数据进行编码，但是这些任务并不太复杂。我已经向您展示了 jQuery 如何允许您使用`$.param()`将一个文本字符串编码为“application/x-www-form-urlencoded”——并且您可以使用全局名称空间上可用的`encodeURI()`和`encodeURIComponent()`方法在没有 jQuery 的情况下完成同样的工作。这些方法在 ECMAScript 规范中定义，并且自 1999 年完成的 ECMA-262 第三版规范、 <sup>18</sup> 以来就已经可用。

## URL 编码方法：`encodeURI()` 与 `encodeURIComponent()`

`encodeURI()`和`encodeURIComponent()`都执行相同的常规任务——URL 编码一个字符串。但是它们各自决定了字符串的哪一部分编码有所不同，所以它们与特定的用例联系在一起。`encodeURI()`意在用于一个完整的 URL，比如或一串由一个&符号(`&`)分隔的键值对，比如“first=ray & last=nicholus”。然而，`encodeURIComponent()`只用于需要 URL 编码的单个值，比如“雷·尼科尔斯”或“艾德先生”。如果您使用`encodeURIComponent()`对本段前面列出的完整 URL 进行编码，那么冒号、正斜杠、问号和&符号都将被 URL 编码，这可能不是您想要的(除非整个 URL 本身就是一个查询参数)。

回顾一下本节中使用 jQuery 的简单 URL 编码示例，我们可以使用 web API 使用`encodeURI()`对相同的数据进行编码:

```js
encodeURI('key1=some value&key 2=another value');
```

关于`encodeURI`的输出，它产生“key 1 = some % 20 value&key % 202 = another % 20 value”。首先，请注意，jQuery 用加号(`+`)替换空格，`encodeURI()`(和`encodeURI-Component`)用“%20”替换空格。这是完全正确的，但也是一个显著的区别。其次，jQuery 允许将数据编码为 JavaScript 对象，`encodeURI()`要求用等号(`=`)将键与值分开，用 and 符号(`&`)将键/值对分开。更进一步，我们可以复制之前发送的相同 POST 请求，添加一个新名称，首先使用`XMLHttpRequest`:

```js
var xhr = new XMLHttpRequest(),
    data = encodeURI(
      'name=Mr. Ed&address=1313 Mockingbird Lane&phone=555-555-5555');
xhr.open('POST', '/user');
xhr.setRequestHeader('Content-Type', 'application/x-www-form-urlencoded');
xhr.send(data);
```

`XMLHTTPRequest`路由和 jQuery 的`$.ajax()`路由的另一个显著区别是，我们还必须设置请求头的`Content-Type`头。jQuery 默认为我们设置，需要让服务器知道如何解码请求数据。幸运的是，`XMLHttpRequest`提供了一种设置请求头的方法——名副其实的`setRequestHeader()`。

## 使用 Fetch API

我们可以从 Fetch API 中获得一些相同的好处，但是我们仍然需要自己编码。不用担心——这可以很容易地完成:

```js
var data =
  encodeURI('name=Mr. Ed&address=1313 Mockingbird Lane&phone=555-555-5555');
  fetch('/user', {
  method: 'POST',
  headers: {'Content-Type': 'application/x-www-form-urlencoded'},
  body: data
});
```

与`XMLHttpRequest`一样，`Content-Type`头也必须在这里指定，因为`fetch`发起的带有`String`正文的请求的默认`Content-Type`也是“文本/普通”。但是，Fetch API 允许 AJAX 请求以更优雅、更简洁的形式构造，类似于 jQuery 已经提供了一段时间的解决方案。`Fetch`在 Firefox，Chrome，Opera，和 Edge 都支持，有一个开放的案例增加了对 Safari 的支持。 <sup>19</sup> 在不久的将来，`XMLHttpRequest`将成为历史的神器，与 jQuery 的 AJAX 支持相匹敌的`fetch`将成为 AJAX 传输的首选。

### JSON 编码

JavaScript 对象符号，更好的说法是 JSON，被认为是一种“数据交换语言”(如 json.org 上所描述的)。如果这个晦涩的描述让你有点困惑，不要难过——这不是一个特别有用的总结。可以把 JSON 想象成一个转化成字符串的 JavaScript 对象。还有一点需要解释，但这在我看来是一个合理的高层次定义。在 web 开发中，如果基于浏览器的客户端希望轻松地将 JavaScript 对象发送到服务器端点，这将非常有用。反过来，服务器可以响应来自这个客户机的请求，并在响应体中提供 JSON，客户机可以很容易地将其转换成 JavaScript 对象，以便进行简单的编程解析和操作。虽然“application/x-www-form-urlencoded”要求数据以平面格式表示(或者用非标准括号符号表示父/子关系)，但“application/json”允许数据以层次格式表示。一个键可以有许多子键，这些子键也可以有子键。从这个意义上说，JSON 比 URL 编码的数据更具表现力，而 URL 编码的数据本身比纯文本更具表现力和结构化。

如果您还不熟悉这种通用的数据格式，让我们用 JSON 表示一个用户:

```js
{
  "name": "Mr. Ed",
  "address": "1313 Mockingbird Lane",
  "phone": {
    "home": "555-555-5555"
    "mobile": "444-444-4444"
  }
}
```

注意，JSON 让我们能够轻松地表达子键，这是明文和 URL 编码的字符串所缺乏的特性。Ed 先生有两个电话号码，使用 JSON，我们可以很好地将这两个号码与父“电话”属性关联起来。从上一节扩展我们的 AJAX 示例，让我们使用 jQuery 向我们的服务器添加一个新的名称记录，这次使用 JSON 编码的有效负载:

```js
$.ajax({
  method: 'POST',
  url: '/user',
  contentType: 'application/json',
  data: JSON.stringify({
    name: 'Mr. Ed',
    address: '1313 Mockingbird Lane',
    phone: {
      home: '555-555-5555',
      mobile: '444-444-4444'
    }
  });
});
```

请注意，我们的代码看起来比前一个 URL 编码的示例要难看一些。有两个原因，一个是我们必须通过一个`contentType`属性显式地指定`Content-Type`头，这个抽象实际上没有太大的帮助。其次，我们必须离开舒适熟悉的 jQuery API，将 JavaScript 对象转换成 JSON。因为 jQuery 没有提供实现这一点的 API 方法(这很奇怪，因为它提供了一种将 JSON 字符串转换成 object - `$`的方法。`parseJSON()`)，我们必须利用`JSON`对象，它已经被标准化为 ECMAScript 规范的一部分。`JSON`对象提供了两种将 JSON 字符串转换成 JavaScript 对象的方法。它最早出现在 ECMAScript 5.1 规范中， <sup>20</sup> ，这意味着它在 Node.js 以及所有现代浏览器中都受到支持，包括 Internet Explorer 8。在前面的 jQuery POST 示例中使用的`JSON.stringify()`方法获取用户记录，该记录表示为一个 JavaScript 对象，并将其转换为适当的 JSON 字符串。在我们将记录发送到服务器之前，这是必需的。

如果您想发送一个接收 JSON 数据的 GET 请求，那么使用`get` `JSON`就可以很简单地做到:

```js
1  $.getJSON('/user/1', function(user) {
2    // do something with this user JavaScript object

3  });
```

不使用 jQuery 发送之前的 POST 请求怎么办？首先，用`XMLHttpRequest`:

```js
 1  var xhr = new XMLHttpRequest(),
 2      data = JSON.stringify({
 3        name: 'Mr. Ed',
 4        address: '1313 Mockingbird Lane',
 5        phone: {
 6          home: '555-555-5555',
 7          mobile: '444-444-4444'
 8        }
 9      });
10  xhr.open('POST', '/user');
11  xhr.setRequestHeader('Content-Type', 'application/json');
12  xhr.send(data);
```

XHR 没什么好惊讶的。这个尝试看起来非常类似于我们在上一节中发送的 URL 编码的 POST 请求，除了字符串化我们的 JavaScript 对象和设置适当的`Content-Type`头。正如您已经看到的，无论我们是否使用 jQuery，我们都必须解决相同的问题。

但是发送 JSON 编码的请求只是所需知识的一半。我们也必须准备好接收和解析 JSON 响应。看起来就像这样:

```js
1  var xhr = new XMLHttpRequest();
2  xhr.open('GET', '/user/1');
3  xhr.onload = function() {
4    var user = JSON.parse(xhr.responseText);
5    // do something with this user JavaScript object

6  };
7  xhr.send();
```

请注意，我们发送了一个获取用户数据的请求，并期望服务器以 JSON 编码的字符串形式返回该记录。在前面的代码中，我们利用了`onload`函数，该函数将在请求完成时被调用。此时，我们可以通过 XHR 实例上的`responseText`属性获取响应体。要将它转换成合适的 JavaScript 对象，我们必须使用 JSON 对象的另一个方法— `parse()`。在现代浏览器中(除了 Internet Explorer)，用`XMLHttpRequest`接收 JSON 数据甚至更容易:

```js
1  var xhr = new XMLHttpRequest();
2  xhr.open('GET', '/user/1');
3  xhr.onload = function() {
4    var user = xhr.response;
5    // do something with this user JavaScript object

6  };
7  xhr.send();
```

前面的例子假设服务器已经包含了“application/json”的`Content-Type`头。这让`XMLHttpRequest`知道如何处理响应数据。它最终将其转换成一个 JavaScript 对象，并使转换后的值在我们的`XMLHttpRequest`实例的`response`属性上可用。

最后，我们可以使用 Fetch API 将这个新的用户记录添加到我们的服务器，同样使用 JSON 编码的请求:

```js
 1  fetch('/user', {
 2    method: 'POST',
 3    headers: {'Content-Type': 'application/json'},
 4    body: JSON.stringify({
 5      name: 'Mr. Ed',
 6      address: '1313 Mockingbird Lane',
 7      phone: {
 8        home: '555-555-5555',
 9        mobile: '444-444-4444'
10      }
11    });
12  });
```

这并不奇怪，也很简单，但是从我们的服务器收到 JSON 编码的响应怎么办？让我们使用`fetch`发送一个简单的 GET 请求来获取一个用户记录，期望我们的服务器将响应一个编码为 JSON 字符串的用户记录:

```js
1  fetch('/user/1').then(function(request) {
2      return request.json();
3    }).then(function(userRecord) {
4        // do something with this user JavaScript object

5  });
```

Fetch API 为我们约定的回调提供了一个`Request`对象。 <sup>21</sup> 因为我们期待 JSON，所以我们在这个对象上调用`json()`方法，它本身返回一个`Promise`。注意，`json()`方法实际上是在`Body`接口上定义的。<sup>22</sup>`Request`对象实现了`Body`接口，所以我们在这里可以访问两个接口上的方法。通过返回该承诺，我们可以链接另一个约定的处理程序，并期望在最后一次成功回调中接收响应有效负载的 JavaScript 对象表示作为参数。现在我们有了来自服务器的用户记录。挺简单大方的！同样，如果承诺仍然有点含糊不清，不要担心——我会在第十一章中详细介绍。

有趣的是，ECMAScript 2016 提供了使用替代语法的能力，使上述(任何其他代码示例)更加优雅。下面，我用“箭头函数”重写了前面的例子:

```js
1  fetch('/user/1')
2    .then(request => request.json())
3    .then(userRecord => {
4      // do something with this userRecord object

5    });
```

箭头函数超出了本书的范围，但是我认为向还不知道这种语言特性的读者指出这一点会很好。注意，并不是所有的浏览器都支持箭头函数，所以您可能需要使用一个编译时编译器来将这些函数转换成“传统的”函数。一些 JavaScript 编译器包括 TypeScript、Closure 编译器、Babel 和 Bublè。其中一些会在本书后面提到，比如第十一章。

### 多部分编码

另一种通常与 HTML 表单提交相关的常见编码方案是 multipart/- form-data，也称为 multipart 编码。IETF 在 RFC 2388 中正式定义了这种数据传递方法的算法。 <sup>23</sup> 该算法在 HTML 表单上下文中的使用由 W3C 在 HTML 规范中进一步描述。多部分/格式数据消息中的非 ASCII 字符不必转义。相反，消息的每一部分都被分割成字段，每个字段都包含在一个多部分边界内。边界由浏览器生成的唯一 ID 分隔，并且保证它们在请求中的所有其他数据中是唯一的，因为浏览器分析请求中的数据以确保不会生成冲突的 ID。多部分编码消息中的字段通常是 HTML `<form>`字段。每个字段都位于其自己的多部分边界内。每个边界内部都有一个标题，其中存放着关于字段的元数据(如名称/键)，还有一个正文(其中存放着字段值)。

考虑以下形式:

# multipart/form-data 编码

当点击提交按钮时，任何输入的数据都将被提交到服务器。假设用户在第一个文本输入中输入“Ray”，在第二个文本输入中输入“Nicholus”。点击提交后，请求正文可能如下所示:

```
-----------------------------1686536745986416462127721994
Content-Disposition: form-data; name="first"

Ray
-----------------------------1686536745986416462127721994
Content-Disposition: form-data; name="last"

Nicholus
-----------------------------1686536745986416462127721994--
```

服务器知道如何通过在请求体中查找标记每个部分的惟一 ID 来找到每个表单字段。这个 ID 由浏览器包含在`Content-Type`头中，在本例中是`multipart/form-data; boundary=---------------------------1686536745986416462127721994`。请注意，邮件正文的 MIME 类型由多部分边界 ID 用分号分隔。

但是 HTML 表单提交并不是我们希望使用`multipart/form-data` MIME 类型编码请求消息的唯一实例。因为这种 MIME 类型在所有服务器端语言中实现起来都很简单，所以它可能是从客户端向服务器传输键/值对的安全选择。但是，最重要的是，多部分编码非常适合将键/值对与二进制数据(如文件)混合在一起。我将在下一节中讨论更多关于上传文件的内容。

那么我们如何使用 jQuery 的`$.ajax()`方法发送多部分编码的请求呢？很快您就会看到，这很难看，而且 jQuery 通常提供的抽象层在这种情况下是不完整的，因为无论如何您都必须直接委托给 web API。继续前面的一些例子，让我们向我们的服务器发送一个新的用户记录——一个由用户名、地址和电话号码组成的记录:

```js
var formData = new FormData();
formData.append('name', 'Mr. Ed');
formData.append('address', '1313 Mockingbird Lane');
formData.append('phone', '555-555-5555');

$.ajax({
  method: 'POST',
  url: '/user',
  contentType: false,
  processData: false,
  data: formData
});
```

要发送一个多部分编码的 AJAX 请求，我们必须发送一个包含我们的键/值对的`FormData`对象，浏览器会处理剩下的事情。这里没有 jQuery 抽象；您必须直接使用 web API 的`FormData`。请注意，Internet Explorer 9 不支持`FormData`。缺乏抽象是 jQuery 的一个漏洞，尽管`FormData`相对直观且非常强大。事实上，您可以向它传递一个`<form>`元素，键/值对就会为您创建，并准备好异步提交到您的服务器。Mozilla Developer Network 在`FormData`上有一篇很棒的文章。更多细节你应该读一下。

用 jQuery 发送 MPE 请求的最大问题是必须设置模糊的选项才能让它工作。`processData: false`？这到底是什么意思？如果不设置这个选项，jQuery 会尝试将`FormData`转换成 URL 编码的字符串。至于`contentType: false`，这是确保 jQuery 不插入自己的内容类型头所必需的。请记住引言部分，浏览器必须为您指定内容类型，因为它包含服务器解析请求时使用的计算出的多部分边界 ID。

同样的请求和普通的旧的`XMLHttpRequest`没有什么不同，坦率地说，并不比 jQuery 的解决方案更直观:

```js
var formData = new FormData(),
    xhr = new XMLHttpRequest();

formData.append('name', 'Mr. Ed');
formData.append('address', '1313 Mockingbird Lane');
formData.append('phone', '555-555-5555');

xhr.open('POST', '/user');
xhr.send(formData);
```

事实上，使用 XHR 会产生更少的代码，我们不必包含无意义的选项，比如`contentType: false`和`processData: false`。正如所料，Fetch API 甚至更简单:

```js
var formData = new FormData();
formData.append('name', 'Mr. Ed');
formData.append('address', '1313 Mockingbird Lane');
formData.append('phone', '555-555-5555');

fetch('/user', {
  method: 'POST',
  body: formData
});
```

看到了吗？如果你能稍微看看 jQuery 之外的东西，你会发现 web API 并不总是像有些人说的那样可怕。在这种情况下，jQuery 的 API 就显得不够优雅。

## 上传和操作文件

异步文件上传，这个我颇有经验的话题， <sup>26</sup> 是 jQuery 经常无法有效包装 web API 并为用户提供证明使用该库的体验的又一个例子。这确实是一个复杂的主题，虽然我不能在这里涵盖与文件上传相关的所有内容，但我一定会解释基本知识，并展示如何在现代浏览器和古代浏览器中使用 jQuery、`XMLHttpRequest`和`fetch`上传文件。在这种特殊且有点不寻常的情况下，请注意 Internet Explorer 9 被排除在“现代浏览器”的定义之外。这样做的原因很快就会清楚了。

### 在古代浏览器中上传文件

在我们开始在旧浏览器中上传文件之前，让我们定义一个非常重要的术语:浏览上下文。例如，浏览上下文可以是`window`或`iframe`。因此，如果我们有一个`window`，并且在这个`window`中有一个`iframe`，我们就有两个浏览上下文:父`window`和子`iframe`。

在古代浏览器(包括 Internet Explorer 9)中上传文件的唯一方法是在`<form>`中包含一个`<input type="file">`元素并提交这个表单。默认情况下，服务器对表单提交的响应会替换当前的浏览上下文。当使用高度动态的单页面 web 应用时，这是不可接受的。我们需要能够在旧浏览器中上传文件，并且仍然保持对当前浏览上下文的完全控制。不幸的是，没有办法阻止表单提交替换当前的浏览上下文。但是我们当然可以创建一个子浏览上下文，在这里我们提交表单，然后监视这个浏览上下文，通过监听更改来确定我们的文件何时被上传。

这种方法很容易实现，只需让表单指向文档中的一个`<iframe>`。为了确定文件何时完成上传，将一个“onload”事件处理程序附加到`<iframe>`。为了演示这种方法，我们需要做一些假设，以使这相对不那么痛苦。首先，假设我们的主浏览上下文包含如下所示的标记片段:

```html
<form action="/upload"
      method="POST"
      enctype="multipart/form-data"
      target="uploader">

  <input type="file" name="file">

</form>

<iframe name="uploader" style="display: none;"></iframe>
```

请注意，`enctype`属性被设置为`multipart/form-data`。您可能还记得上一节，带有文件输入元素的表单必须生成一个多部分编码的请求，以便将文件字节正确地传递给服务器。

第二个假设：我们有一个函数——`upload()`——当用户通过 `input` 元素选择一个文件时，这个函数被调用。我现在不打算讨论这个具体的细节，因为我们还没有讨论事件处理。我在第十章中讨论事件。

好的，那么我们如何用 jQuery 实现这一点呢？像这样：

```js
function upload() {
  var $iframe = $('IFRAME'),
      $form = $('FORM');

  $iframe.on('load', function() {
    alert('file uploaded!')
  });

  $form.submit();
}
```

如果需要的话，我们可以用 JavaScript/jQuery 完成更多的工作，比如设置 `target` 属性。如果我们只使用一个文件输入元素，我们也可以动态地创建表单并将文件输入移动到表单中。但是这些都是不必要的，因为我们的标记已经包含了我们需要的一切。jQuery 为我们节省了多少工作量和复杂性？让我们看一下非 jQuery 版本进行比较：

```js
function upload() {
   var iframe = document.getElementsByTagName('IFRAME')[0],
       form = document.getElementsByTagName('FORM')[0]

   iframe.onload = function() {
     alert('file uploaded!');
   }

   form.submit();
}
```

jQuery 并没有为我们做多少事情。web API 解决方案几乎与最初的 jQuery 代码相同。在这两种情况下，我们都必须选择 iframe 和表单，附加一个 `onload` 处理程序，在上传完成后执行一些操作，然后提交表单。在这两种情况下，我们的主要浏览上下文/窗口保持不变。服务器的响应被埋在我们隐藏的 `<iframe>` 里。相当整洁！

### 在现代浏览器中上传文件

有一种更现代的方式来异步上传文件，这在所有现代浏览器中都是可能的，除了 Internet Explorer 9。由于文件 API、 <sup>27</sup> 和 `XMLHttpRequest` Level 2（在 API 方面对原始规范的一个小的、不间断的更新），通过 JavaScript 上传文件的能力是可能的。web API 的这两个元素都是由 W3C 规范标准化的。jQuery 并没有让上传文件变得更容易。将文件上传到浏览器的现代本地 API 优雅、易用且功能强大。jQuery 并没有试图在这里提供一个抽象层，实际上让文件上传变得有些尴尬。

典型的工作流程包括以下步骤：

1.  用户通过 `<input type="file" multiple>` 元素选择一个或多个文件。请注意，`multiple` 布尔属性允许用户选择多个文件，前提是浏览器支持该属性。

2.  JavaScript 用于指定一个“更改”事件监听器，当用户选择一个或多个文件时会调用该监听器。

3.  当调用“change”监听器时，从 `<input type="file">` 元素获取一个或多个文件。这些作为 `File` 对象、 <sup>29</sup> 提供，它们扩展了 `Blob` 接口。 <sup>30</sup>

4.  使用您选择的 AJAX 传输上传 `File` 对象。

因为我们还没有涉及到事件，所以假设有一个函数存在，当被调用时，它发出信号，表明我们的用户已经选择了我们正在监视的 `<input type="file">` 上的一个或多个文件。目标是上传这些文件。为了保持这个例子的重点和简单，还假设用户只能选择一个文件。这意味着我们的 `<input type="file">` 元素将不包含 `multiple` 布尔属性。在我刚才描述的环境中，可以使用 jQuery 在现代浏览器（除了 IE9）中上传文件，如下所示：

```js
function onFileInputChange() {
  var file = $('INPUT[type="file"]')[0].files[0];

  $.ajax({
    method: 'POST',
    url: '/uploads',
    contentType: false,
    processData: false,
    data: file
  });
}
```

前面的代码将向“/uploads”端点发送一个 POST 请求，请求体将包含用户选择的文件的字节。同样，我们必须使用模糊的 `contentType: false` 选项来确保 jQuery 不处理 Content-Type 头，以便浏览器可以设置它来反映文件的 MIME 类型。另外，`processData: false` 是防止 jQuery 对 `File` 对象进行编码所必需的，这样会破坏我们试图上传的文件。我们也可以将文件包含在一个 `FormData` 对象中，然后上传。如果我们需要在一个请求中上传多个文件，或者如果我们想在文件旁边轻松地包含其他表单数据，这将是一个更好的选择。

没有 jQuery，使用 `XMLHttpRequest`，文件上传其实简单多了：

```js
function onFileInputChange() {
  var file = document.querySelector('INPUT[type="file"]').files[0],
      xhr = new XMLHttpRequest();

  xhr.open('POST', '/uploads');
  xhr.send(file);
}
```

与 jQuery 示例一样，我们从文件输入的 `files` 属性中获取选择的 `File`，作为文件 API 的一部分，并通过将它传递给 `send()` 方法将其发送到我们的端点，该方法从 `XMLHttpRequest` 级别 2 开始支持 `Blob`。

使用 Fetch API 也可以上传文件。让我们来看看：

```js
function onFileInputChange() {
  var file = document.querySelector('INPUT[type="file"]').files[0];

  fetch('/uploads', {
    method: 'POST',
    body: file
  });
}
```

### 读取和创建文件

一般来说，熟悉 jQuery 的开发人员经常试图用 jQuery 解决他们所有的前端开发问题。他们有时看不到图书馆之外的网络。当开发人员变得依赖于这个安全网时，如果问题无法通过 jQuery 解决，通常会导致沮丧。这就是我在第一章中提到的压迫性魔法。您刚刚看到了 jQuery 在上传文件时，充其量几乎不提供任何帮助。假设您想要读取一个文件，或者甚至创建一个新文件或者修改一个现有文件以发送到服务器端点？这是 jQuery 完全没有覆盖的领域。对于读取文件，你必须依赖于 `FileReader` 接口， <sup>31</sup> ，它被定义为文件 API 的一部分。在浏览器端创建“文件”需要使用 `Blob` 构造函数。 <sup>32</sup>

最简单的 `FileReader` 例子是向控制台读取一个文本文件，这个例子足以满足这里的演示目的。假设用户通过 `<input type="file">` 选择了这个文本文件，文本 `File` 对象被发送给一个函数进行输出。读取该文件并将其输出到开发人员工具控制台所需的代码包括以下代码：

```js
function onTextFileSelected(file) {
  var reader = new FileReader();

  reader.onload = function() {
    console.log(reader.result);
  }

  reader.readAsText(file);
}
```

不需要 jQuery，甚至不可能读取文件。你为什么需要它？读取文件相当容易。假设您想获取同一个文本文件，然后在将它上传到服务器之前，在文件末尾添加一些文本。令人惊讶的是，这也非常简单：

```js
function onTextFileSelected(file) {
  var modifiedFile = new Blob([file, 'hi there!'], {type: 'text/plain'});
  // ...send modifiedFile to uploader
}
```

这里的 `modifiedFile` 是所选文件的副本，文本为“你好！”加到最后。这是在总共一行代码中完成的。

## 跨域通信：一个重要的话题

# 跨域请求

随着越来越多的逻辑被卸载到浏览器，web 应用从多个 API 提取数据变得越来越常见，其中一些 API 作为第三方服务的一部分存在。一个很好的例子是一个 web 应用(像 Fine Uploader) <sup>33</sup> 直接上传文件到亚马逊 Web 服务(AWS)简单存储服务(S3)桶。服务器到服务器的跨域请求很简单，没有任何限制。但是对于从浏览器发起的跨域请求，情况就不一样了。对于想开发一个从浏览器直接向 S3 发送文件的 web 应用的开发人员来说，有一个障碍:同源策略。 <sup>34</sup> 该策略对 JavaScript 发起的请求进行限制。更具体地说，禁止域间的`XMLHttpRequest`请求。比如从 `https://mywebapp.com` 向 `https://api.github.com` 发送请求，因为同源策略被浏览器阻止。虽然这种限制是为了增加安全性，但这似乎是一个主要的限制因素。如果不首先通过域 A 上的服务器，如何从域 A 向域 B 发出合法请求呢？接下来的两节将介绍实现这一目标的两种具体方法。

## 早期(JSONP)

同源策略防止脚本在其当前浏览上下文的域之外发起请求。虽然这涵盖了 AJAX 传输，比如`XMLHttpRequest`，但是像`<a>`、`<img>`和`<script>`这样的元素不受同源策略的约束。带填充的 JavaScript 对象表示法(JSONP)利用了这些异常中的一种，允许脚本发出跨源 GET 请求。

如果您不熟悉 JSONP，这个名称可能会有点误导。这里实际上根本不涉及 JSON。一个很常见的误解是，当客户端发起 JSONP 调用时，JSON 必须从服务器返回，但这并不正确。相反，服务器返回一个函数调用，这不是有效的 JSON。

JSONP 本质上只是一个丑陋的黑客，它利用了从服务器加载内容的`<script>`标签不受同源策略约束的事实。为了正常工作，客户端和服务器端需要合作并理解约定。您只需要将一个`<script>`标签的`src`属性指向一个支持 JSONP 的端点，并包含一个现有全局函数的名称作为查询参数。然后，服务器必须构造一个字符串表示，当浏览器执行该字符串表示时，它将调用全局函数，传入请求的数据。

在 jQuery 中利用这种 JSONP 方法实际上非常容易。假设我们想从不同域中的服务器获取用户信息:

```js
$.ajax('http://jsonp-aware-endpoint.com/user/1', {
  jsonp: 'callback',
  dataType: 'jsonp'
}).then(function(response) {
  // handle user info from server
});
```

jQuery 负责为我们创建`<script>`标签，还创建和跟踪一个全局函数。当收到来自服务器的响应后调用全局函数时，jQuery 会将它传递给前面提到的响应处理程序。这实际上是一个非常好的抽象。在没有 jQuery 的情况下完成同样的任务当然是可能的，但是没有那么好:

```js
window.myJsonpCallback = function(data) {
  // handle user info from server
};

var scriptEl = document.createElement('script');
scriptEl.setAttribute('src',
  'http://jsonp-aware-endpoint.com/user/1?callback=myJsonpCallback');
document.body.appendChild(scriptEl);
```

既然您有了这个新发现的知识，我建议您忘记它，并完全避免使用 JSONP。事实证明这是一个潜在的安全问题。 <sup>35</sup> 还有，在现代浏览器中，CORS 是一条好得多的路线。你很幸运:CORS 是下一小节的特色。对 JSONP 的解释主要是作为一个历史教训，并说明在 web 规范的现代发展之前，jQuery 是多么有用和重要。

## 现代(CORS)

CORS 是跨源资源共享的缩写，是从浏览器发送域间 AJAX 请求的更现代的方式。CORS 实际上是一个相当复杂的话题，即使是经验丰富的 web 开发人员也很容易误解。虽然 W3C 规范 <sup>36</sup> 可能很难解析，但是 Mozilla 开发者网络有一个很好的解释。 <sup>37</sup> 我在这里只打算触及一些 CORS 的概念，但是如果你想更详细地了解这个主题，MDN 的文章是有用的。

对 CORS 有了合理的理解，在现代浏览器中通过 JavaScript 发送跨来源的 AJAX 请求并不特别困难。不幸的是，在 Internet Explorer 8 和 9 中，这个过程并不容易。在 IE7 和更早的版本中，跨源 AJAX 请求只能通过 JSONP 实现，并且您被限制在这些浏览器中获取请求(因为这是 JSONP 的固有限制)。在所有非 JSONP 的情况下，jQuery 不提供任何帮助。

对于现代浏览器，所有的工作都委托给服务器代码。浏览器在客户端为你做一切必要的事情。在最基本的情况下，当使用 jQuery 的`ajax()` API 方法，或者直接使用 web API 的`XMLHttpRequest`传输，甚至使用 Fetch API 时，现代浏览器中跨来源 AJAX 请求的代码与同源 AJAX 请求是相同的。所以，我就不在这里展示了。

CORS 请求可以分为两种不同的类型:简单请求和非简单请求。简单请求由 GET、HEAD 和 POST 请求组成，内容类型为“text/plain”或“application/x-www-form-urlencoded”。“简单”请求中不允许使用非标准头，如“X-”头。这些 CORS 请求由浏览器发送，带有包含发送域的`Origin`报头。服务器必须确认来自这个来源的请求是可接受的。否则，请求失败。非简单请求包括 PUT、PATCH 和 DELETE 请求，以及其他内容类型，比如“application/json”。此外，正如您刚刚了解到的，非标准头会将 CORS 请求标记为“不简单”事实上，例如，如果 GET 或 POST 请求包含非标准的请求头，那么它也可能是不简单的。

非简单的 CORS 请求必须由浏览器“预先检查”。预检是浏览器在发送基本请求之前发送的选项请求。如果服务器正确地确认了预检，浏览器将发送底层/原始请求。非简单的跨源请求，例如带有 X-header 的 PUT 或 POST/GET 请求，不能从 CORS 规范之前的浏览器发送。因此，对于这些类型的请求，预检的概念被写入规范中，以确保服务器在没有明确选择的情况下不会接收这些类型的非简单跨来源的基于浏览器的请求。换句话说，如果您不想允许这些类型的请求，您不必对您的服务器进行任何更改。浏览器首先发送的预检请求将会失败，并且浏览器永远不会发送底层请求。

还有一点很重要，那就是跨源 AJAX 请求默认不发送 cookies。您必须在`XMLHttpRequest`传输上设置`withCredentials`标志。例如:

```js
$.ajax('http://someotherdomain.com', {
  method: 'POST',
  contentType: 'text/plain',
  data: 'sometext',
  beforeSend: function(xmlHttpRequest) {
    xmlHttpRequest.withCredentials = true;
  }
});
```

jQuery 在这里提供了一些有漏洞的抽象。我们必须在 jQuery 管理的底层`xmlHttpRequest`上设置`withCredentials`属性。这也可以通过向 xhrFields 设置对象添加值为 true 的 withCredentials 属性来实现。ajax 方法文档中提到了这一点，但是可能很难定位，除非您确切知道在哪里查找。web API 路径是熟悉的，正如所料，我们必须设置`withCredentials`标志，以确保 cookies 被发送到我们的服务器端点:

```js
var xhr = new XMLHttpRequest();
xhr.open('POST', 'http://someotherdomain.com');
xhr.withCredentials = true;
xhr.setRequestHeader('Content-Type', 'text/plain');
xhr.send('sometext');
```

Fetch API 使得跨源 AJAX 请求的凭证发送变得更加简单:

```js
fetch('http://someotherdomain.com', {
  method: 'POST',
  headers: {
    'Content-Type': 'text/plain'
  },
  credentials: 'include'
});
```

这里使用的`credentials`选项确保任何凭证(比如 cookies)都与 CORS 请求一起发送。注意，即使对于同源请求，`fetch`在默认情况下也不会向服务器端点发送 cookies。对于同源请求，您必须包含一个`credentials: 'same-origin'`选项，以确保`fetch`随请求一起发送 cookies。`credentials`选项的默认值是“省略”，这就是为什么默认情况下`fetch`不发送带有任何请求的 cookies。

当我们需要在 IE8 或 IE9 中发送跨域 AJAX 请求时，jQuery 实际上变得令人头疼。如果您将 jQuery 用于此目的，那么您实际上是在试图将一个方钉装进一个圆孔中。要理解为什么 jQuery 不适合 IE9 和 IE8 中的跨源请求，考虑几个底层要点很重要:

1.  IE8 和 IE9 中的跨源 AJAX 请求只能使用 IE 专有的`XDomainRequest`传输来发送。我将把为什么这是 IE 开发团队的一个巨大错误的咆哮留到另一本书里。无论如何，`XDomainRequest`是`XMLHttpRequest`的精简版本，在 IE8 和 IE9 中进行跨源 AJAX 请求时必须使用它。对这种传输有很大的限制，比如除了 POST 和 GET 请求之外不能发送任何东西，以及缺少设置请求头或访问响应头的 API 方法。

2.  jQuery 的`ajax()`方法(以及所有相关的别名)只是`XMLHttpRequest`的包装器。它对`XMLHttpRequest`有很强的依赖性。我在这一章的前面提到了这一点，但是根据上下文，在这里再次指出这一点是有用的。

因此，在 IE8/9 中需要使用`XDomainRequest`来发送跨原点请求，但是`jQuery.ajax()`被硬编码为使用`XMLHttpRequest`。这是一个问题，在 jQuery 的上下文中解决它并不容易。幸运的是，对于那些坚决使用 jQuery 进行这种调用的人来说，有几个插件可以在这方面“修复”jQuery。本质上，插件必须通过`$.ajaxTransport()`方法覆盖 jQuery 的 AJAX 请求发送/处理逻辑。

当试图在旧浏览器中发送跨来源 AJAX 请求时，不要与 jQuery 较劲，坚持使用 web API。以下代码演示了一种简单的方法来确定是否需要使用`XDomainRequest`而不是`XMLHttpRequest`(仅在需要时使用):

```js
if (new XMLHttpRequest().withCredentials === undefined) {
    var xdr = new XDomainRequest();
    xdr.open('POST', 'http://someotherdomain.com');
    xdr.send('sometext');
}
```

native web 不仅为启动 AJAX 请求提供了一个合理的 API，使用`XMLHttpRequest`时更是如此，在这种情况下，它有时甚至比 jQuery 更直观，尤其是在发送一些跨来源的 AJAX 请求时。

Footnotes 1

[`https://blogs.msdn.microsoft.com/ie/2006/01/23/native-xmlhttprequest-object/`](https://blogs.msdn.microsoft.com/ie/2006/01/23/native-xmlhttprequest-object/)

 2

[`www.websiteoptimization.com/bw/0403/`](http://www.websiteoptimization.com/bw/0403/)

 3

[`https://fetch.spec.whatwg.org`](https://fetch.spec.whatwg.org)

 4

[`www.w3.org/Protocols/HTTP/AsImplemented.html`](http://www.w3.org/Protocols/HTTP/AsImplemented.html)

 5

[`https://httpwg.github.io/specs/rfc7540.html`](https://httpwg.github.io/specs/rfc7540.html)

 6

[`https://tools.ietf.org/html/rfc5789`](https://tools.ietf.org/html/rfc5789)

 7

[`www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10`](http://www.w3.org/Protocols/rfc2616/rfc2616-sec10.html#sec10)

 8

[`https://tools.ietf.org/html/rfc6455`](https://tools.ietf.org/html/rfc6455)

 9

[`https://fetch.spec.whatwg.org`](https://fetch.spec.whatwg.org)

 10

[`www.w3.org/TR/XMLHttpRequest#dom-xmlhttprequest-send`](http://www.w3.org/TR/XMLHttpRequest#dom-xmlhttprequest-send)

 11

[`https://fetch.spec.whatwg.org/#body-mixin`](https://fetch.spec.whatwg.org/#body-mixin)

 12

[`https://tools.ietf.org/html/rfc7231`](https://tools.ietf.org/html/rfc7231)

 13

[`https://tools.ietf.org/html/rfc7231#section-4.3.5`](https://tools.ietf.org/html/rfc7231#section-4.3.5)

 14

[`https://github.com/github/fetch`](https://github.com/github/fetch)

 15

[`https://tools.ietf.org/html/rfc6902`](https://tools.ietf.org/html/rfc6902)

 16

[`www.w3.org/TR/html5/forms.html%23application/x-www-form-urlencoded-encoding-algorithm`](http://www.w3.org/TR/html5/forms.html%23application/x-www-form-urlencoded-encoding-algorithm)

 17

[`http://stackoverflow.com/questions/417142/what-is-the-maximum-length-of-a-url-in-different-browsers`](http://stackoverflow.com/questions/417142/what-is-the-maximum-length-of-a-url-in-different-browsers)

 18

[`http://www.ecma-international.org/publications/files/ECMA-ST-ARCH/ECMA-262%2C3rdedition%2CDecember1999.pdf`](http://www.ecma-international.org/publications/files/ECMA-ST-ARCH/ECMA-262%2C3rdedition%2CDecember1999.pdf)

 19

[`https://bugs.webkit.org/show_bug.cgi?id=151937`](https://bugs.webkit.org/show_bug.cgi?id=151937)

 20

[`www.ecma-international.org/ecma-262/5.1/#sec-15.12`](http://www.ecma-international.org/ecma-262/5.1/#sec-15.12)

 21

[`https://fetch.spec.whatwg.org/#request-class`](https://fetch.spec.whatwg.org/#request-class)

22. [`https://fetch.spec.whatwg.org/#body`](https://fetch.spec.whatwg.org/#body)
23. [`www.ietf.org/rfc/rfc2388.txt`](http://www.ietf.org/rfc/rfc2388.txt)
24. [`www.w3.org/TR/html5/forms.html#multipart-form-data`](http://www.w3.org/TR/html5/forms.html#multipart-form-data)
25. [`https://developer.mozilla.org/en-US/docs/Web/API/FormData`](https://developer.mozilla.org/en-US/docs/Web/API/FormData)
26. [`http://fineuploader.com`](http://fineuploader.com)
27. [`www.w3.org/TR/FileAPI/`](http://www.w3.org/TR/FileAPI/)
28. [`www.w3.org/TR/XMLHttpRequest2/`](http://www.w3.org/TR/XMLHttpRequest2/)
29. [`www.w3.org/TR/FileAPI/#dfn-file`](http://www.w3.org/TR/FileAPI/#dfn-file)
30. [`www.w3.org/TR/FileAPI/#dfn-Blob`](http://www.w3.org/TR/FileAPI/#dfn-Blob)
31. [`www.w3.org/TR/FileAPI/#dfn-filereader`](http://www.w3.org/TR/FileAPI/#dfn-filereader)
32. [`www.w3.org/TR/FileAPI/#dfn-Blob`](http://www.w3.org/TR/FileAPI/#dfn-Blob)
33. [`http://fineuploader.com`](http://fineuploader.com)
34. [`https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy`](https://developer.mozilla.org/en-US/docs/Web/Security/Same-origin_policy)
35. [`http://security.stackexchange.com/a/23439`](http://security.stackexchange.com/a/23439)
36. [`www.w3.org/TR/cors/`](http://www.w3.org/TR/cors/)
37. [`https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Access_control_CORS)
38. [`http://blogs.msdn.com/b/ieinternals/archive/2010/05/13/xdomainrequest-restrictions-limitations-and-workarounds.aspx`](http://blogs.msdn.com/b/ieinternals/archive/2010/05/13/xdomainrequest-restrictions-limitations-and-workarounds.aspx)