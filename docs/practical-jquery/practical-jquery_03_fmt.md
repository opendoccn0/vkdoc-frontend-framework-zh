# 文档对象

HTTP 旨在链接分布在不同地理区域的文档。因此，本质上，每当一个网页被加载到 Web 浏览器中时，它就会成为该窗口的一个文档，这就是该对象命名为 `document`（文档）的原因。由于此对象代表加载到 Web 浏览器中的网页，因此 `document` 对象充当唯一的代理，用于访问网页提供的以及为网页提供的所有属性和功能。用类和现实世界实体的术语来说，`document` 对象代表 HTML 文档的根节点。将 `document` 对象以树的形式可视化，HTML 文档中的所有其他节点，例如元素节点（文档对象模型 [DOM] 元素，如 `div`、`span`、`section` 等）、文本节点（DOM 元素中包含的文本）、属性节点（DOM 元素的属性，如 CSS 属性 `style` 等）和注释节点（HTML 注释）都仅位于文档节点之下。

图 1-1 提供了 `document` 对象及其最常见子节点的粗略树状表示，其中 N1 到 N9 代表节点，ROOT 代表 `document` 对象。

![A978-1-4842-0787-1_1_Fig1_HTML.gif](img/A978-1-4842-0787-1_1_Fig1_HTML.gif)

图 1-1。文档对象树示意图

与其他所有对象一样，`document` 对象封装了许多方法和类，以下列表描述了一些常用的方法和属性。`document` 对象下封装的方法代表可以对浏览器中渲染的 HTML 元素执行的操作，例如，添加、删除和修改 DOM 树。

- `document.createElement()`：当你想要在现有文档中创建一个新的 HTML 元素时，这个方法非常方便。在你希望通过向文档添加更多节点来修改文档的情况下，此方法非常有用。因此，如果需要创建一个新的 `div` 元素来满足某些业务需求，可以使用以下方法：`var div = document.createElement('div');`

- `document.getElementById()`：大多数 Web 开发人员将此方法视为老朋友。它用于访问文档中已指定标识符的任何节点。它返回一个类型为 `HTML<Element Name>Element` 的对象，该对象代表由所提及的标识符标识的元素。例如，如果需要更改某个元素的颜色属性，你可以使用此方法。此方法的用法如下面的代码片段所示：

  ```
  var div = document.getElementById("some-div-id");
  div.style.color = 'red';
  ```

- 因此，`div` 变量中包含的值是 `HTMLDivElement` 类的对象。类似地，如果选择了 `span`，则该对象的名称将是 `HTMLSpanElement`，以此类推。

- `document.getElementsByClassName()`：此方法用于从渲染的网页中获取具有指定 CSS 类名作为其属性的 HTML 元素列表。该方法返回一个代表 `NodeList` 类的对象。可以循环遍历 `NodeList` 对象以获取所有具有指定 CSS 类的可用 HTML 元素。此方法的用法如下：

  ```
  var classElements = document.getElementsByClassName("some-css-class");
  classElements[0].style.color = 'red'; // 这将文本颜色更改为红色
  ```

- `document.getElementsByTagName()`：类似于 `getElementsByClassName`，此方法在渲染的网页中提供具有指定标签名称的 HTML 元素列表。标签名称是 DOM 树中节点上存在的 HTML 标签的名称。因此，要使整个渲染网页中所有 `div` 内的文本颜色变为红色，你需要执行以下操作：

  ```
  var tagElements = document.getElementsByTagName("div");
  tagElements[0].style.color = 'red';
  ```

- `document.getElementsByName()`：HTML `input` 标签和 `select` 具有一个 `name` 属性，该属性充当通过 HTTP 请求方法（例如 `GET` 或 `POST`）从一个页面传递到另一个页面的数据的索引。因此，`document` 对象提供了 `document.getElementsByName` 这个方法，用于访问任何具有指定值的 `name` 属性的元素。要将所有 `name` 属性为 `username` 的元素内的文本颜色更改为红色，你可以使用以下代码片段：

  ```
  var nameElement = document.getElementsByName("username");
  nameElement.style.color = "red";
  ```

- `document.write()`：`document` 对象提供的 `write` 方法允许你将一个字符串或多个字符串写入输出流，该输出流恰好是 Web 浏览器本身。你可以将单个字符串作为参数传递给此方法，也可以传递一个字符串序列。这些字符串将按照它们作为参数传递的顺序输出到流中。你还可以使用此方法输出 HTML 标签。因此，如果你需要向 Web 浏览器写入一些 HTML，可以使用以下代码片段：

  ```
  document.write("什么是 JavaScript？");
  document.write("<p><br/>如何使用 JavaScript？", "<br/>什么是 jQuery？</p>");
  document.write("<div>你好，Madhav</div>");
  ```

在了解了 `document` 对象封装的常用方法之后，我们想提请您注意 `document` 对象的一个重要的子属性，它值得在此提及：`readyState`。`document` 对象允许使用此 `readyState`（用法为 `document.readyState`）属性来获取当前正在加载到 Web 浏览器中的网页（文档）的状态。调用时，此属性（或特性）会返回以下值之一，这些值也正是正在加载的文档的状态。这些值为：`uninitialized`、`loading`、`interactive`、`complete`。因此，当文档尚未开始加载到浏览器中时，值为 `uninitialized`。在加载过程中，状态变为 `loading`。当文档已加载足够，用户可以与其交互时，状态为 `interactive`。加载完成后，状态变为 `complete`。

`提示`

如需复习，可以从位于 [`https://developer.mozilla.org/en-US/docs/Web/API/document`](https://developer.mozilla.org/en-US/docs/Web/API/document) 的 Mozilla 开发者网络获取关于 `document` 对象的更多信息。

### History 对象

`window` 对象也提供了一个 `history` 对象。这个（子）对象负责管理你在同一窗口内访问过的 URL。它提供了返回你上一次访问的 URL，或从你访问过的 URL 列表中跳转到其他 URL 的方法。因此，这个（子）对象提供的方法如下：

- `go`：此方法提供了一种跳转到特定窗口已打开 URL 列表中任意 URL 的方式。`go` 方法接受一个正数或负数作为参数。正数表示向前跳转，负数表示向后跳转。该方法的使用方式如下：`history.go(-3); // 从会话列表中，回到当前 URL 之前访问过的第 3 个 URL` `history.go(2); // 从会话列表中，前进到当前 URL 之后访问过的第 2 个 URL`

- `back`：与 `go` 非常相似，`back` 提供了一种访问窗口会话列表中最近一次访问过的 URL 的机制。此方法的使用非常简单，只需编写 `history.back();`

- `forward`：`history` 对象中的 `forward` 方法提供了一种从窗口会话列表中，向前跳转到当前 URL 之后一个 URL 的方式。`forward` 的使用也非常简单，只需编写 `history.forward();`

与本讨论中概述的其他对象一样，`history` 对象也具有一些属性或特征。因此，`history` 对象封装了一个 `length` 属性。该属性表示你在特定窗口内访问过的 URL 数量。此属性的使用非常简单：

```
var numberOfUrls = history.length;
```

这将使变量 `numberOfUrls` 包含你在当前窗口中访问过的 URL 数量。

### Location 对象

## window 对象的子对象

Web 是一个互联的网络——其链接建立在存储信息的不同位置（Location）上。因此，出现一些与这些位置相关的业务需求是非常自然的，而 JavaScript 也为此提供了支持。`window` 对象为此提供了一个 `location` 对象。与该对象的名称一致，它包含了当前窗口中正在浏览的 URL 的相关信息。`location` 对象允许对当前位置（此概念常与 URL 互换使用）执行特定操作。这些操作以方法的形式提供，就像任何其他遵循 OOP 范式的编程语言一样。除了常见的 Web 开发问题解决方法外，我们对这些方法进行简要描述。

- `assign`：此方法用于在窗口中加载一个新文档（一个网页）。要打开的网页的 URL 作为参数传递给此方法。例如，如果你想加载 Apress Media 的主页，你需要编写 `location.assign('www.apress.com');`

- `reload`：此方法用于重新加载当前网页。你可以从浏览器缓存重新加载文档，也可以从服务器本身重新加载。要从浏览器缓存重新加载文档，你需要编写 `location.reload()`；而如果需要从服务器重新加载，则需编写 `location.reload(true);`

- `replace`：此方法用于在同一窗口中，用其他网页替换当前浏览器窗口中显示的网页。此方法与 `assign` 方法类似，不同之处在于它会将被替换的 URL 从历史记录中移除，这样你就无法再返回到那个 URL 了。因此，如果你希望加载 `apress.com` 并且让之前的 URL 被遗忘，你需要编写 `location.replace("www.apress.com");`

`location` 对象具有许多属性，这些属性与一个位置（即 URL）的常见属性相关。在此，我们借机介绍这些属性的实用性。请看以下属性及其可以解决的常见问题：

- `href`：该属性表示当前浏览页面的完整 URL。然而，它也可以设置网页的 `href` 属性，从而使浏览器重定向到新的位置。你需要为该属性分配一个有效的 URL 才能使其生效。用法如下：`var currentUrl = location.href; // 获取当前 URL` `location.href = "http://www.apress.com"; // 将当前 URL 设置为 Apress 主页`

- `hostname`：该属性表示当前浏览的网站页面的域名。

- `pathname`：该属性表示当前在浏览器窗口中浏览的资源或网页的路径名。

### Navigator 对象

用户代理在网页的渲染方式中扮演着重要角色。因此，`window` 对象提供了一个名为 `navigator` 的（子）对象，它代表整个浏览器。所以，这个（子）对象可用于获取关于浏览器的大量信息，例如浏览器名称（`navigator.appName`）、浏览器语言（`navigator.language`）、浏览器预期运行的平台（`navigator.platform`）、浏览器的渲染引擎（`navigator.product`）或浏览器发送给 HTTP 服务器的用户代理标头（`navigator.userAgent`）。你还可以检查当前使用的浏览器是否启用了 Java。通过这种方式，该方法可以检查诸如小程序等 Java 内容是否可以在浏览器上执行。该方法返回一个 `Boolean` 类型的值，当 Java 启用时返回 `true`，否则返回 `false`。因此，如果你编写：

```
document.write(navigator.javaEnabled);
```

如果你执行脚本的浏览器启用了 Java，它将输出 `true`，否则输出 `false`。

### Screen 对象

Web 开发很大一部分工作围绕着为网页浏览器编写代码展开。在某些情况/场景/业务需求下，你需要获取用于渲染 HTML 的屏幕信息。为了满足这一目的，`window` 对象拥有另一个（子）对象，称为 `screen`。这个（子）对象提供的属性与正在浏览网页的最终用户的屏幕相关。借助这个（子）对象，可以获取许多属性，例如：

- `screen.availHeight`：这表示用户屏幕的可用高度，即用户屏幕高度减去操作系统提供的必需元素（如任务栏）后的高度。因此，如果用户屏幕的分辨率是 1366 × 768 像素，而任务栏高度是 25 像素，则此属性将返回 768 - 25 = 743 像素。

- `screen.availWidth`：与 `availHeight` 类似，此属性返回用户屏幕的可用宽度。因此，如上一个例子，如果底层操作系统没有提供垂直界面元素，此属性将包含 1366 像素。

- `screen.height`：此属性表示用户屏幕的实际高度。在上述情况下，该值将为 768。

- `screen.width`：此属性表示用户屏幕的实际宽度。在上述情况下，该值将为 1366。