# 第 6 部分
Dart 与 Web 服务器



### 27. 结合 Web 服务与 Dart

本章我们将探讨如何将 Web 服务与 Dart 结合使用。我们将介绍如何在 Dart 中处理 `HttpRequests`，并通过代码示例展示如何发起请求从服务器获取信息，以及如何使用 `POST` 方法向服务器发送数据。

我们已经知道，使用 Dart 可以处理 HTML 文档以及所有与 CSS 相关的内容。如今，网站大多利用客户端设备的性能在客户端侧下载并执行功能，从而减少服务器端的资源消耗。

增强客户端能力的一大优势在于，能够根据从服务器接收到的新数据动态修改 DOM。使用 Dart 可以开发客户端应用，我们将展示如何发起异步 HTTP 请求以从服务器获取数据，并根据用户操作修改 DOM。

除了异步 HTTP 请求，我们还将使用 JSON（JavaScript 对象表示法）作为客户端与服务器应用之间轻量级数据交换的模型。Dart 在其 `dart:convert` 包中内置了对 JSON 的支持，我们将学习如何利用它简化客户端与服务器之间消息传递的处理。

#### 使用 Dart 进行异步 HTTP 请求

在 Dart 中，我们可以利用 `HttpRequest` 类，从服务器获取数据来动态加载或修改 HTML 文档的某些部分。在 JavaScript 中，异步请求是通过 `XMLHttpRequest` 对象实现的。

使用 Dart 的 `HttpRequest` 可以双向与服务器通信——即从服务器获取数据，或从客户端向服务器发送数据。

`HttpRequest` 类存在一个与客户端浏览器相关的安全限制：该限制不允许客户端向初始加载资源所在域以外的其他域发起请求。我们来举一个例子。

假设你最初加载了 [`www.dart-awesome-app.com`](http://www.dart-awesome-app.com/)。这个域在客户端浏览器中运行着一个 Dart 应用，该应用使用 `HttpRequest` 类从服务器获取数据。此时，这个应用只能向 [`www.dart-awesome-app.com`](http://www.dart-awesome-app.com/) 发起请求，而不能向其他任何域（如 [`www.google.com`](http://www.google.com/)）发起请求。

显然，如果服务器（在例子中是 [`www.google.com`](http://www.google.com/)）启用了 CORS（跨域资源共享）选项，那么从 [`www.dart-awesome-app.com`](http://www.dart-awesome-app.com/) 域加载到客户端的 Dart 应用就可以向这个其他域发起请求。

在接下来的示例中，我们将向自己的客户端发起请求以获取 JSON 响应，并解决跨域访问的问题。我们还将看到一些向服务器发起请求的示例，并讨论刚才提到的 CORS 安全限制。第一步是在 Dart Editor 中创建一个新的 Web 应用。只需点击“Create a new Dart project”按钮，启动窗口，如图 27-1 所示。

![A978-1-4842-0556-3_27_Fig1_HTML.jpg](img/A978-1-4842-0556-3_27_Fig1_HTML.jpg)

图 27-1. 新建 Dart Web 应用 `HttpRequest`

`HttpRequest` 类位于 `dart:html` 库中，允许我们发起异步请求。该类包含一些方法，可以简化从服务器接收或向服务器发送数据的工作。使用 `HttpRequest.getString` 可以向特定 URL 发起请求，并返回文本格式的响应。使用 `HttpRequest.postFormData` 可以发起 `POST` 请求，数据编码为表单格式，即向服务器发送数据。

使用 `HttpRequest.request` 可以向指定的 URL 发起请求。该方法允许我们创建并配置请求所需的所有参数。我们可以将请求方法设置为 `GET`、`POST`、`PUT`、`DELETE` 等。我们还可以定义要发送的数据格式（如 `FormData`、`ByteBuffer`、`String`、`Blob`、`Document` 等）、MIME 类型、服务器响应的类型以及请求头。

如果目标域支持 CORS，我们将使用 `HttpRequest.requestCrossOrigin` 发起跨域请求。`HttpRequest` 类包含打开、发送和关闭 `HttpRequest` 对象以及管理服务器响应所需的方法。这些方法可以让您了解响应的状态、返回代码或是否已超时。

在我们的新项目中，我们将修改默认的 `chapter_27.css` 文件，加入定义我们将使用的元素样式的代码。如下所示：

```css
body {
  background-color: #F8F8F8;
  font-family: 'Open Sans', sans-serif;
  font-size: 14px;
  font-weight: normal;
  line-height: 1.2em;
  margin: 15px;
}

h1, p {
  color: #333;
}

#response {
  width: 100%;
  min-height: 200px;
  position: relative;
  border: 1px solid #ccc;
  background-color: #fff;
  text-align: left;
  padding-left: 5px;
  padding-top: 5px;
}
```

我们还将修改 `chapter_27.html` 文件，使其包含将构建我们基础架构应用的 HTML 元素，代码如下：

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
```


```html
<head>
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>第 27 章</title>
  <script async type="application/dart" src="chapter_27.dart"></script>
  <script async src="packages/browser/dart.js"></script>
  <link rel="stylesheet" href="chapter_27.css">
</head>
<body>
  <h1>第 27 章 - Http 请求</h1>
  <div id="buttons"></div>
  <div id="response"></div>
</body>
</html>
```

此外，我们还将创建另一个名为 `user_data.txt` 的文件，内容如下：

```
<b>用户：</b> Moises <br/>
<b>邮箱：</b> moisesbelchin@gmail.com <br/>
<b>上次登录：</b> 昨天 21:32 <br/>
```

该文件将用于模拟服务器返回的响应。如前所述，我们只能向提供应用程序的同一域名发送请求，因此我们将请求将数据发送到运行 Dart 应用程序的同一域名。

最后，我们的 `chapter_27.dart` 文件将包含以下代码，用于创建应用程序。该应用程序将使用 `HttpRequest` 请求数据并动态修改文档内容。您应该能够看到网页如何变化，而无需刷新页面或导航到其他 URL。请参见此处：

```dart
import 'dart:html';

void request(String asset) {
  var response = document.querySelector('#response');
  var url = 'http://localhost:8080/${asset}';
  HttpRequest.getString(
      url,
      onProgress:(_) => response.text = '加载中 ...')
      .then((resp) => response.setInnerHtml('<pre>${resp}</pre>'))
      .catchError((error) => response.text = '错误！！！: ${error.toString()}');
}

void main() {
  var buttons = document.querySelector('#buttons');
  var btn1 = new ButtonElement()
    ..id = 'btn1'
    ..text = '获取 CSS 代码'
    ..onClick.listen((_) => request('chapter_27.css'));
  var btn2 = new ButtonElement()
    ..id = 'btn2'
    ..text = '获取 Dart 代码'
    ..onClick.listen((_) => request('chapter_27.dart'));
  var btn3 = new ButtonElement()
    ..id = 'btn3'
    ..text = '获取用户信息'
    ..onClick.listen((_) => request('user_data.txt'));
  buttons.nodes.addAll([btn1, btn2, btn3]);
}
```

`main` 方法获取我们将添加按钮的容器。我们创建了三个不同的按钮：一个用于检索 CSS 代码（文件 `chapter_27.css`），另一个用于检索 Dart 应用程序代码（文件 `chapter_27.dart`），最后一个用于检索 `user_data.txt` 文件的内容。当您单击这些按钮时，关联的 `onClick` 事件将被触发，并执行 `request` 函数。

`request` 函数获取用于显示从服务器接收到的响应的容器。该函数还定义了 URL，将服务器 URL 与要请求的文件拼接起来。然后，它使用 `HttpRequest` 对象和 `getString` 方法向我们的 URL 发出请求。它定义了在请求过程中执行的操作。在本例中，我们显示一条文本，告知用户我们正在加载所请求的信息，如图 27-2 所示。

![A978-1-4842-0556-3_27_Fig2_HTML.jpg](img/A978-1-4842-0556-3_27_Fig2_HTML.jpg)

图 27-2. 从服务器发起请求

`HttpRequest.getString` 返回一个 `Future` 对象，我们将使用 `.then` 和 `.catchError` 方法来处理响应或处理发生的任何错误。在第一种情况下，当响应正确时，我们将其显示在响应 `Div` 元素中。如果发生错误，我们将显示一个警报错误以及系统返回的错误，如图 27-6 所示。

通过运行此示例，您可以看到这个小应用程序的操作，它会动态修改我们的 `response` Div 元素的内容，在您单击 `获取 CSS 代码`、`获取 Dart 代码` 或 `获取用户信息` 按钮时，显示服务器返回的消息，分别如图 27-3 至 27-5 所示。


![A978-1-4842-0556-3_27_Fig6_HTML.jpg](img/A978-1-4842-0556-3_27_Fig6_HTML.jpg)

图 27-6：从服务器接收到的错误响应

![A978-1-4842-0556-3_27_Fig5_HTML.jpg](img/A978-1-4842-0556-3_27_Fig5_HTML.jpg)

图 27-5：从服务器获取用户信息

![A978-1-4842-0556-3_27_Fig4_HTML.jpg](img/A978-1-4842-0556-3_27_Fig4_HTML.jpg)

图 27-4：从服务器获取 Dart 代码

![A978-1-4842-0556-3_27_Fig3_HTML.jpg](img/A978-1-4842-0556-3_27_Fig3_HTML.jpg)

图 27-3：从服务器获取 CSS 代码

现在我们来看看如何通过 `HttpRequest.postFormData` 方法向服务器发送数据。使用该方法，我们可以发送编码为 `Form Data` 格式的数据。我们将创建一个简单的示例，用户填写联系表单并将信息发送到我们的服务器。

为了让这个示例能够完整运行，我们需要一个能够处理 Dart 应用发出的 `POST` 请求的服务器环境。我们将创建一个简单的 Dart Web 服务器，当我们发起 `POST` 请求时，它会响应我们发送的表单参数。暂时不必担心这段 Dart 服务器代码，因为下一章会讲解如何处理。

在应用的 web 目录下创建一个名为 `server.dart` 的文件，并将以下代码添加进去：

```
import 'dart:io';
import 'dart:convert';

void handlePost(HttpRequest request) {
  ContentType contentType = request.headers.contentType;
  BytesBuilder builder = new BytesBuilder();
  request.listen((buffer) {
    builder.add(buffer);
  }, onDone: () {
    String jsonString = UTF8.decode(builder.takeBytes());
    Map data = Uri.splitQueryString(jsonString);
    request.response.headers.add('Access-Control-Allow-Origin', '*');
    request.response.headers.add('Access-Control-Allow-Methods', 'POST, OPTIONS');
    request.response.headers.add('Access-Control-Allow-Headers',
        'Origin, X-Requested-With, Content-Type, Accept');
    request.response.statusCode = HttpStatus.OK;
    request.response.write(data);
    request.response.close();
  });
}

void handleGet(HttpRequest request) {
  switch (request.uri.path) {
    case '/':
      request.response.statusCode = HttpStatus.OK;
      request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
      request.response.write('<h1>Index of chapter_27/web/</h1><ul>');
      new Directory('.').listSync().forEach((FileSystemEntity entity) {
        var df = entity.path.split('./').last;
        request.response.write('<li><a href="./${df}">${df}</a></li>');
      });
      request.response.write('</ul>');
      request.response.close();
      break;
    default:
      final String path = request.uri.toFilePath();
      final File file = new File('./$path');
      file.exists().then((bool found) {
        if (found) {
          request.response.statusCode = HttpStatus.OK;
          request.response.write(file.readAsStringSync());
        } else {
          request.response.statusCode = HttpStatus.NOT_FOUND;
          request.response.write('not found');
        }
        request.response.close();
      });
      break;
  }
}

void main() {
  HttpServer.bind('127.0.0.1', 8088)
      .then((server) {
        print("Server running on http://127.0.0.1:8088/");
        server.listen((HttpRequest request) {
          switch(request.method) {
            case 'POST':
              handlePost(request);
              break;
            case 'GET':
            default:
              handleGet(request);
              break;
          }
        });
      })
      .catchError((e) => print('Error :: $e'));
}
```

在上面的代码中，我们有 `main()` 函数，它启动 Dart Web 服务器；还有 `handleGet()` 和 `handlePost()` 函数，分别负责在响应客户端时处理 `GET` 或 `POST` 方法。

接下来，进入 `chapter_27` 应用的 web 目录，运行以下命令：

```
dart/chapter_27/web$ dart server.dart
```

执行命令后，你会看到服务器响应并显示以下信息：

```
Server running on http://127.0.0.1:8088/
```

如果你打开浏览器并访问这个 URL，将会看到 `chapter_27` web 目录下的文件，如图 27-7 所示。



![A978-1-4842-0556-3_27_Fig7_HTML.jpg](img/A978-1-4842-0556-3_27_Fig7_HTML.jpg)

图 27-7. 首次访问我们的 Web 服务器

现在，让我们看看 Dart 应用将如何处理向这个新服务器发送的 `POST` 请求。首先，将必要的样式输入到文件 `form.css` 中：

```css
body {
  background-color: #F8F8F8;
  font-family: 'Open Sans', sans-serif;
  font-size: 14px;
  font-weight: normal;
  line-height: 1.2em;
  margin: 15px;
}
h1, p {
  color: #333;
}
#response {
  width: 280px;
  height: 200px;
  position: relative;
  border: 1px solid #ccc;
  background-color: #fff;
  text-align: left;
  padding-left: 5px;
  padding-top: 5px;
  float:right;
}
#form {
  width: 200px;
  float:left;
}
```

我们创建了两个部分：左侧的 `#form` 显示数据表单，右侧的 `#response` 显示服务器响应，如图 27-8 所示。

![A978-1-4842-0556-3_27_Fig8_HTML.jpg](img/A978-1-4842-0556-3_27_Fig8_HTML.jpg)

图 27-8. 应用布局

以下是 `form.html` 文件的代码，其中包含了我们应用的基础骨架容器：

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>Http Request</title>
<script async type="application/dart" src="form.dart"></script>
<script async src="packages/browser/dart.js"></script>
<link rel="stylesheet" href="form.css">
</head>
<body>
<h1>Http request</h1>
<div id="buttons"></div>
<div id="form"></div>
<div id="response"></div>
</body>
</html>
```

您可以看到三个主要的 `div`：`#buttons`、`#form` 和 `#response`。我们将在 Dart 应用中与它们交互。

现在，让我们看看创建应用的 Dart 代码。在新文件 `form.dart` 中，我们为应用的每个部分创建了不同的函数，通过结构化代码使其更易于解释。在这个例子中，我们将使用 `main()` 方法，然后导入 `dart:html`。

```dart
void main() {
  var buttons = document.querySelector('#buttons');
  var btn1 = new ButtonElement()
    ..id = 'btn1'
    ..text = 'Contact'
    ..onClick.listen((e) => form());
  buttons.nodes.add(btn1);
}
```

获取 `#buttons` `div` 元素，并创建一个标签为 `"Contact"` 的新按钮。当我们点击这个按钮时，它会调用 `form()` 函数。

以下是 `form()` 函数的代码：

```dart
void form() {
  var resp = document.querySelector('#form');
  var name = new InputElement()
    ..id = 'name'
    ..size = 45
    ..placeholder = 'Insert your name';
  var email = new EmailInputElement()
    ..id = 'email'
    ..size = 45
    ..placeholder = 'Insert your email';
  var subject = new TextInputElement()
    ..id = 'subject'
    ..size = 45
    ..placeholder = 'What is the reason for your message?';
  var message = new TextAreaElement()
    ..id = 'message'
    ..cols = 40
    ..rows = 10
    ..placeholder = 'How we can help you?';
  var send = new ButtonElement()
    ..id = 'send'
    ..text = ' Send message ! '
    ..onClick.listen((e) => sendMessage());
  resp.nodes.clear();
  resp.nodes.addAll([name, new BRElement(),
    email, new BRElement(),
    subject, new BRElement(),
    message, new BRElement(),
    send]);
  name.focus();
}
```

此函数获取 `#form` `div` 元素，并向我们的联系表单添加 `Input` 和 `TextArea HTML` 字段。此外，它还创建了一个标签为“Send message !”的按钮，点击该按钮将启动 `sendMessage()` 函数。请看这里：

```dart
void sendMessage() {
  var resp = document.querySelector('#response');
  Map data = new Map();
  data['name'] = (document.querySelector('#name') as InputElement).value.trim();
  data['email'] = (document.querySelector('#email') as InputElement).value.trim();
  data['subject'] = (document.querySelector('#subject') as InputElement).value.trim();
  data['message'] = (document.querySelector('#message') as TextAreaElement).value.trim();
  var url = 'http://127.0.0.1:8088';
  var xhr = HttpRequest.postFormData(url, data,
```



`onProgress: (_) => resp.text = '发送中...'`

`.then((r) => response(r))`

`.catchError((error) => resp.text = '错误！：${error.toString()}');`

`}`

`sendMessage()` 函数检索表单字段的所有值，用这些数据创建一个 `Map`，并使用 `HttpRequest.postFormData` 方法将数据发送到服务器。它设置一个临时文本“`发送中...`”，在处理请求时显示在 `div #response` 中。

该函数还提供了用于管理由 `HttpRequest.postFormData` 方法返回的 `Future<HttpRequest>` 对象的方法。如果发生错误，它将在 `div #response` 中显示系统返回的错误。当服务器返回正确的响应时，它将执行 `response()` 函数。请参考以下代码：

```
void response(r) {
  var div_resp = document.querySelector('#response');
  var resp = r.responseText;
  resp = resp.replaceAll('{', '')
             .replaceAll('}', '')
             .replaceAll("['", "")
             .replaceAll("']", "")
             .replaceAll("'", "")
             .split(",")
             .join('<br/>');
  div_resp.setInnerHtml('<b>状态：</b> ${r.status} <br/>'
      '<b>响应：</b> <br/> ${resp}');
}
```

该函数接收服务器响应作为参数，然后获取 `#response div`，通过删除某些字符并分割逗号来清理服务器响应，最后在 `#response div` 元素上显示结果。

以下是你必须添加到 `form.dart` 文件中的所有代码：

```
import 'dart:html';

void response(r) {
  var div_resp = document.querySelector('#response');
  var resp = r.responseText;
  resp = resp.replaceAll('{', '')
             .replaceAll('}', '')
             .replaceAll("['", "")
             .replaceAll("']", "")
             .replaceAll("'", "")
             .split(",")
             .join('<br/>');
  div_resp.setInnerHtml('<b>状态：</b> ${r.status} <br/>'
      '<b>响应：</b> <br/> ${resp}');
}

void sendMessage() {
  var resp = document.querySelector('#response');
  Map data = new Map();
  data['name'] = (document.querySelector('#name') as InputElement).value.trim();
  data['email'] = (document.querySelector('#email') as InputElement).value.trim();
  data['subject'] = (document.querySelector('#subject') as InputElement).value.trim();
  data['message'] = (document.querySelector('#message') as TextAreaElement).value.trim();
  var url = 'http://127.0.0.1:8088';
  var xhr = HttpRequest.postFormData(url, data,
    onProgress: (_) => resp.text = '发送中...')
    .then((r) => response(r))
    .catchError((error) => resp.text = '错误！：${error.toString()}');
}

void form() {
  var resp = document.querySelector('#form');
  var name = new InputElement()
    ..id = 'name'
    ..size = 45
    ..placeholder = '输入您的姓名';
  var email = new EmailInputElement()
    ..id = 'email'
    ..size = 45
    ..placeholder = '输入您的邮箱';
  var subject = new TextInputElement()
    ..id = 'subject'
    ..size = 45
    ..placeholder = '您来信的原因是什么？';
  var message = new TextAreaElement()
    ..id = 'message'
    ..cols = 40
    ..rows = 10
    ..placeholder = '我们能为您做些什么？';
  var send = new ButtonElement()
    ..id = 'send'
    ..text = '发送消息！'
    ..onClick.listen((e) => sendMessage());
  resp.nodes.clear();
  resp.nodes.addAll([name, new BRElement(),
    email, new BRElement(),
    subject, new BRElement(),
    message, new BRElement(),
    send]);
  name.focus();
}

void main() {
  var buttons = document.querySelector('#buttons');
  var btn1 = new ButtonElement()
    ..id = 'btn1'
    ..text = '联系'
    ..onClick.listen((e) => form());
  buttons.nodes.add(btn1);
}
```

从 Dart 编辑器运行 `form.html` Web 应用程序。你可以看到 Dartium 正在加载此 URL `http://localhost:8080/form.html`，并且我们可以测试针对已创建的 Dart 服务器的 `POST` 请求，如图 27-9 所示。

![A978-1-4842-0556-3_27_Fig9_HTML.jpg](img/A978-1-4842-0556-3_27_Fig9_HTML.jpg)

**图 27-9.** 应用程序的初始加载

请记住，必须运行服务器，并且需要将新的 Dart `form.html` 应用程序加载到 Dartium 中才能正常运行。单击 `联系` 按钮查看表单的外观，我们将填写该表单并将其发送到服务器，如图 27-10 所示。

![A978-1-4842-0556-3_27_Fig10_HTML.jpg](img/A978-1-4842-0556-3_27_Fig10_HTML.jpg)

**图 27-10.** 填写联系表单以发送到服务器

如果你填写表单字段并单击 `发送消息！` 按钮，可以看到服务器如何正确响应并将结果显示在 `#response div` 元素中，如图 27-11 所示。

![A978-1-4842-0556-3_27_Fig11_HTML.jpg](img/A978-1-4842-0556-3_27_Fig11_HTML.jpg)

**图 27-11.** 发送联系表单以及来自服务器的响应

到目前为止，我们已经了解了如何使用 `HttpRequest.getString()` 发出 `GET` 请求，以及如何使用 `HttpRequest.postFormData()` 方法发出 `POST` 请求。`HTTP GET` 方法用于从服务器获取信息，`HTTP POST` 方法用于向服务器发送信息，但 HTTP 还支持其他方法，例如 `OPTIONS`、`HEAD`、`PUT`、`DELETE`、`TRACE` 和 `CONNECT`。

Dart 提供了 `HttpRequest.request()` 方法来正确处理这些其他 HTTP 方法。让我们看一个使用 `HttpRequest.request()` 方法的示例。我们将创建一个名为 `get` 的新 Dart Web 应用程序。我们将拥有 `get.css`、`get.html` 和 `get.dart` 文件。

我们的 `get.css` 文件将包含以下内容：

```
body {
  background-color: #F8F8F8;
  font-family: 'Open Sans', sans-serif;
  font-size: 14px;
  font-weight: normal;
  line-height: 1.2em;
  margin: 15px;
}

h1, p {
  color: #333;
}

#response {
  width: 600px;
  height: 200px;
  position: relative;
  border: 1px solid #ccc;
  background-color: #fff;
  text-align: left;
  padding-left: 5px;
  padding-top: 5px;
  float:right;
}

TH {
  background: #cccccc;
  text-align: center;
}
```

`get.html` 文件内容如下：

```
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>第 27 章</title>
<script async type="application/dart" src="get.dart"></script>
<script async src="packages/browser/dart.js"></script>
<link rel="stylesheet" href="get.css">
</head>
<body>
<h1>第 27 章 - HttpRequest.request</h1>
<div id="response"></div>
</body>
</html>
```

最后，`get.dart` 文件将包含以下代码：

```
import 'dart:html';

void main() {
  var url = 'http://localhost:8080/user_data.txt';
  HttpRequest.request(url, method: 'GET')
    .then((HttpRequest resp) {
      document.querySelector('#response').appendHtml(resp.responseText);
    })
    .catchError((error) => print(error));
}
```

`HttpRequest.request()` 方法支持不同的命名参数，例如：

- `method` 参数允许你运行任何 HTTP 方法，例如 `GET`、`POST`、`PUT`、`DELETE` 等。
- `withCredentials` 参数指示此请求需要凭据。凭据应在授权头中指定。
- `responseType` 参数告诉服务器所需的响应格式。默认值为 `String`。其他选项包括 `arraybuffer`、`blob`、`document`、`json` 和 `text`。
- `mimeType` 参数允许你指定响应所需的特定 MIME 类型（例如 `text/xml`）。
- `requestHeaders` 参数是一个包含请求头的 `Map`。



#### 在 Dart 中使用 JSON

在上一节中，我们学习了两种常用的方法：从服务器检索数据或以 `Form Data` 格式编码发送数据。

本章开头我们讨论了用于在 Dart 中处理 JSON 的 `dart:convert` 包。我们还讨论了如何将其用作客户端与服务器之间的轻量级数据交换格式。现在让我们来看看如何使用这个包。在本节的示例中，我们将使用 `HttpRequest` 类来发起异步请求。

`HttpRequest.request()` 与我们之前示例中看到的 `HttpRequest.getString()` 和 `HttpRequest.postFormData()` 方法一样，都是基于 `HttpRequest` 类的封装方法。该类是处理异步请求的基础，我们将看到一个完整的结合 JSON 使用它的示例。

让我们创建一个简单的应用程序，向服务器发送请求并获取 JSON 格式的数据，然后在 Dart 中处理这些信息。

首先，我们将看到 `http_json.css` 样式文件：

```css
body {
  background-color: #F8F8F8;
  font-family: 'Open Sans', sans-serif;
  font-size: 14px;
  font-weight: normal;
  line-height: 1.2em;
  margin: 15px;
}

h1, p {
  color: #333;
}

#response {
  width: 600px;
  height: 200px;
  position: relative;
  border: 1px solid #ccc;
  background-color: #fff;
  text-align: left;
  padding-left: 5px;
  padding-top: 5px;
  float: right;
}

TH {
  background: #cccccc;
  text-align: center;
}
```

接下来，我们为将包含请求结果的 `#response` `div` 元素定义类，同时定义表格标题的样式，以便更美观地显示结果。以下是我们 `http_json.html` 文件中的基本 HTML 结构：

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>第 27 章</title>
  <script async type="application/dart" src="http_json.dart"></script>
  <script async src="packages/browser/dart.js"></script>
  <link rel="stylesheet" href="http_json.css">
</head>
<body>
  <h1>第 27 章 - JSON 请求</h1>
  <div id="buttons"></div>
  <div id="response"></div>
</body>
</html>
```

我们创建了两个 `div` 元素：一个用于放置应用按钮，另一个用于显示服务器响应。接下来，我们将创建一个名为 `customers.json` 的 JSON 格式文件，其中包含系统中客户的列表。内容如下：

```json
{
  "customers": [
    {
      "id": "0001",
      "name": "Patricia",
      "surname": "Juberias",
      "address": {
        "street": "Paseo de la castellana",
        "number": 145,
        "zip": 28046,
        "country": "Spain",
        "state": "Madrid"
      }
    },
    {
      "id": "0002",
      "name": "Moises",
      "surname": "Belchin",
      "address": {
        "street": "Pase del prado",
        "number": 28,
        "zip": 28014,
        "country": "Spain",
        "state": "Madrid"
      }
    },
    {
      "id": "0003",
      "name": "Peter",
      "surname": "Smith",
      "address": {
        "street": "Cyphress avenue",
        "number": 1,
        "zip": 11217,
        "country": "EEUU",
        "state": "Brooklyn"
      }
    },
    {
      "id": "0004",
      "name": "Lili",
      "surname": "Haydn",
      "address": {
        "street": "BOYLSTON ST",
        "number": 195,
        "zip": 98102,
        "country": "EEUU",
        "state": "Seattle"
      }
    }
  ]
}
```

我们定义了一个包含 `customers` 键的主对象，其值为一个客户对象列表。每个对象通过属性 `id`、`name`、`surname` 和 `address` 来定义系统中的每位客户。`address` 是一个新的对象，包含 `street`、`number`、`zip`、`country` 和 `state` 属性。

最后，让我们来看看如何设计我们的 `http_json.dart` 文件以及代码是如何组织的。在本示例中，我们将使用两个库来处理 HTML 和 JSON，并且我们的 `main()` 方法会创建一个按钮，点击时向服务器发起请求。内容如下：

```dart
import 'dart:html';
import 'dart:convert' show JSON;

void main() {
  var buttons = document.querySelector('#buttons');
  var btn1 = new ButtonElement()
    ..id = 'btn1'
    ..text = '获取客户列表'
    ..onClick.listen((e) => getCustomers());
  buttons.nodes.add(btn1);
}
```



`getCustomers()`函数创建了`HttpRequest`对象并发出请求以获取客户列表，如下所示：

```
void getCustomers() {
  var url = 'http://localhost:8080/customers.json';
  var xhr = new HttpRequest();
  xhr
    ..onLoad.listen((e) {
      if ((xhr.status >= 200 && xhr.status < 300) ||
          xhr.status == 0 || xhr.status == 304) {
        listCustomers(xhr);
      } else {
        error(xhr.status);
      }
    })
    ..onError.listen((e) => error(e))
    ..onProgress.listen((_) => loading())
    ..open('GET', url)
    ..send();
}
```

它通过构造函数创建了一个新的`HttpRequest`对象，然后为不同状态关联了相应的操作。在请求进行中时，它会执行`loading()`方法，该方法在`#response` div 元素中显示消息`"Loading ..."`。

在出错的情况下，它会执行`error()`方法，在`#response` div 元素中显示系统返回的错误信息。

`onLoad`事件在请求完成时被调用。会验证请求的状态，如果请求成功完成，则执行`listCustomers()`函数。如果请求已完成但出现异常，我们将再次调用`error()`方法，但现在传入的是系统返回的状态码。

以下是`onProgress`和`onError`事件的方法：

```
void error(e) {
  var div_resp = document.querySelector('#response');
  div_resp.setInnerHtml('Error launching request: $e');
}

void loading() {
  var div_resp = document.querySelector('#response');
  div_resp.setInnerHtml('Loading...');
}
```

现在让我们看看`listCustomers()`函数。当它从服务器获取响应后，会利用检索到的信息生成一个 HTML 表格元素。由于服务器以 JSON 格式返回数据，通过使用`JSON.decode()`方法处理响应后，我们能得到一个`Map`，从而可以用来生成表格。

此外，我们使用了`StringBuffer`类来组合 HTML 模板，其中包含将在`#response` div 元素中显示的表格元素：

```
void listCustomers(HttpRequest xhr) {
  var div_resp = document.querySelector('#response');
  StringBuffer tpl = new StringBuffer('''<table border="1">
<tr>
<th colspan="3"></th>
<th colspan="5"> Address </th>
<tr>
<th>ID</th>
<th>Name</th>
<th>Surname</th>
<th>Street</th>
<th>Number</th>
<th>ZipCode</th>
<th>State</th>
<th>Country</th>
</tr>''');
  Map d = JSON.decode(xhr.responseText);
  d['customers'].forEach((c) {
    tpl.write('''
<tr>
<td>${c['id']}</td>
<td>${c['name']}</td>
<td>${c['surname']}</td>
<td>${c['address']['street']}</td>
<td>${c['address']['number']}</td>
<td>${c['address']['zip']}</td>
<td>${c['address']['state']}</td>
<td>${c['address']['country']}</td>
</tr>''');
  });
  tpl.write('</table>');
  div_resp.setInnerHtml(tpl.toString());
}
```

以下是完整的`http_json.dart`文件：

```
import 'dart:html';
import 'dart:convert' show JSON;

void listCustomers(HttpRequest xhr) {
  var div_resp = document.querySelector('#response');
  StringBuffer tpl = new StringBuffer('''<table border="1">
<tr>
<th colspan="3"></th>
<th colspan="5"> Address </th>
<tr>
<th>ID</th>
<th>Name</th>
<th>Surname</th>
<th>Street</th>
<th>Number</th>
<th>ZipCode</th>
<th>State</th>
<th>Country</th>
</tr>''');
  Map d = JSON.decode(xhr.responseText);
  d['customers'].forEach((c) {
    tpl.write('''
<tr>
<td>${c['id']}</td>
<td>${c['name']}</td>
<td>${c['surname']}</td>
<td>${c['address']['street']}</td>
<td>${c['address']['number']}</td>
<td>${c['address']['zip']}</td>
<td>${c['address']['state']}</td>
<td>${c['address']['country']}</td>
</tr>''');
  });
  tpl.write('</table>');
  div_resp.setInnerHtml(tpl.toString());
}

void error(e) {
  var div_resp = document.querySelector('#response');
  div_resp.setInnerHtml('Error launching request: $e');
}

void loading() {
  var div_resp = document.querySelector('#response');
  div_resp.setInnerHtml('Loading...');
}

void getCustomers() {
  var url = 'http://localhost:8080/customers.json';
  var xhr = new HttpRequest();
  xhr
    ..onLoad.listen((e) {
      if ((xhr.status >= 200 && xhr.status < 300) ||
          xhr.status == 0 || xhr.status == 304) {
        listCustomers(xhr);
      } else {
        error(xhr.status);
      }
    })
    ..onError.listen((e) => error(e))
    ..onProgress.listen((_) => loading())
    ..open('GET', url)
    ..send();
}

void main() {
  var buttons = document.querySelector('#buttons');
  var btn1 = new ButtonElement()
    ..id = 'btn1'
    ..text = 'Get customers'
    ..onClick.listen((e) => getCustomers());
  buttons.nodes.add(btn1);
}
```

如果你运行该应用程序，你会发现点击`Get customers`按钮后，我们从服务器以 JSON 格式获取了数据，并在客户端对其进行了处理。这些数据随后在`#response` div 中以格式良好的表格形式显示，如图 27-12 所示。

![A978-1-4842-0556-3_27_Fig12_HTML.jpg](img/A978-1-4842-0556-3_27_Fig12_HTML.jpg)

图 27-12. 从服务器接收的 JSON 格式响应并被处理为 HTML 表格

`dart:convert`库中的`JSON`类还允许你将 Dart 对象编码为 JSON 格式，以便发送给服务器处理。假设我们有一个包含用户系统信息及其最后登录时间的`Map`对象，我们可以将此数据编码为 JSON，并像下面这样发送给服务器：

```
void main() {
  Map data = {
    'user': 'moisesbelchin@gmail.com',
    'name': 'Moises Belchin',
    'access': '2014-10-29 17:22'
  };
  var url = 'http://localhost:8080';
  var xhr = new HttpRequest();
  xhr
    ..open('POST', url)
    ..setRequestHeader('Content-Type', 'application/json')
    ..send(JSON.encode(data));
}
```

我们创建了一个新的`HttpRequest`对象，并调用其`open()`方法，指明我们将进行`POST`请求以及目标 URL。然后，我们添加`Content-Type application/json`头，告知服务器它将接收一个有效的 JSON 消息。最后，我们调用`HttpRequest`的`send()`方法，通过`JSON.encode()`将编码为 JSON 格式的数据（即`Map`对象）发送出去。

我们展示了如何通过直接实例化`HttpRequest`类来发出请求，但通常只有在非常复杂或需要精细控制的情况下才需要这样做。这个示例使用`HttpRequest.request()`可以轻松完成，如下所示：

```
void main() {
  Map data = {
    'user': 'moisesbelchin@gmail.com',
    'name': 'Moises Belchin',
    'access': '2014-10-29 17:22'
  };
  var url = 'http://localhost:8080';
  HttpRequest.request(url,
    method:'POST',
    requestHeaders:{
      'Content-Type': 'application/json'
    },
    sendData: JSON.encode(data)
  )
  .then((v) => print(v))
  .catchError((error) => print(error));
}
```

如你所见，`JSON`类允许你使用`decode()`和`encode()`方法轻松管理客户端和服务器之间使用 JSON 传递的消息。

#### 总结

在本章中，我们学习了：

*   如何在 Dart 中进行异步 HTTP 请求
*   什么是 CORS
*   如何使用`HttpRequest.getString`从服务器获取数据
*   如何使用`HttpRequest.postFormData`将信息编码为`Form Data`发送给服务器
*   `dart:convert`是什么以及如何使用`JSON`类
*   如何使用 JSON 作为一种轻量级数据交换格式，在客户端和服务器之间传递消息
*   如何从服务器获取 JSON 格式的数据
*   如何向服务器发送 JSON 格式的数据



### 28. 服务器端的 Dart

在本书中，我们已经见识了`Dart`的工作方式及其提供的工具，并将其与`JavaScript`和`jQuery`框架等客户端语言进行了比较。然而，客户端开发并非这种神奇语言的唯一用途。`Dart`还包含一个完整的库，用于服务端开发。

在本章中，我们将介绍`dart:io`库中在构建`Dart` Web 服务器时最有趣的方法。在本章的后半部分，我们将为 Web 服务器添加更多功能；我们还将处理进程，并学习如何在服务器上运行外部应用程序。最后，我们将介绍如何在`Dart`中使用套接字。

#### I/O Dart 库

`I/O` Dart 库专为在`Dart`虚拟机上运行的服务端应用程序而设计。借助这个库，你可以使用同一种语言来开发后端和前端。

> **注意：** 此库不适用于在浏览器中运行的应用程序。

这个名为`dart:io`的库允许我们处理文件、目录、套接字、进程和`HTTP`服务器。如果你想在项目中使用这个库，只需导入相应的`SDK`包即可，如下所示：

`import 'dart:io';`

下面的列表包含了`dart:io`包中的所有源文件。稍后我们将介绍其中最有趣的一些。

- `bytes_builder.dart`
- `common.dart`
- `crypto.dart`
- `data_transformer.dart`
- `directory.dart`
- `directory_impl.dart`
- `eventhandler.dart`
- `file.dart`
- `file_impl.dart`
- `file_system_entity.dart`
- `http.dart`
- `http_date.dart`
- `http_headers.dart`
- `http_impl.dart`
- `http_parser.dart`
- `http_session.dart`
- `io_sink.dart`
- `io_service.dart`
- `link.dart`
- `platform.dart`
- `platform_impl.dart`
- `process.dart`
- `secure_server_socket.dart`
- `secure_socket.dart`
- `service_object.dart`
- `socket.dart`
- `stdio.dart`
- `string_transformer.dart`
- `timer_impl.dart`
- `websocket.dart`
- `websocket_impl.dart`

`http.dart`文件中包含了创建`HTTP`服务器和客户端所需的类。`directory.dart`文件包含了用于处理和创建目录的`Directory`类。`file.dart`文件包含了管理系统文件所需的类。`link.dart`提供了管理符号链接的功能。在`platform.dart`中，你可以找到用于访问机器和操作系统特性的`Platform`类。

`process.dart`包含了处理系统进程所需的所有类和方法。如果你需要通过`TCP`套接字使用`TLS`和`SSL`进行安全通信模式的机制，那么所有必需的类都在`secure_server_socket.dart`和`secure_server.dart`文件中。

在`socket.dart`文件中，包含了管理套接字和通过`TCP`套接字进行通信所需的所有类。最后，`stdio.dart`允许你从系统标准输入（`stdin`）读取，并向标准输出（`stdout`）和标准错误（`stderr`）写入。

##### 创建服务器应用程序

现在，我们将学习如何使用这个库，利用前面提到的某些包和类来创建服务端应用程序。我们将从一个非常简单的 Web 服务器开始，当用户请求资源时，它会显示一条欢迎信息。

在 Dart Editor 中创建一个新应用程序，选择命令行应用程序选项，并为这个新应用程序命名。我们在这里使用`server`作为名称。以下是我们的`server.dart`文件的代码：

```
import 'dart:io';

void main() {

  HttpServer.bind('127.0.0.1', 8080)

  .then((server) {

    server.listen((HttpRequest request) {

      // 处理来自服务器的请求。

      request.response.write('This is Dart on the server side !');

      request.response.close();

    });

  })

  .catchError((e) => print('Error :: $e'));

}
```

将这段代码添加到你的项目后，点击“运行”按钮来执行你的应用程序。现在，你可以在 Web 浏览器中访问地址，在本例中是 `http://127.0.0.1:8080`，从你的新 Web 服务器获取响应消息，如图 28-1 所示。

![A978-1-4842-0556-3_28_Fig1_HTML.jpg](img/A978-1-4842-0556-3_28_Fig1_HTML.jpg)

**图 28-1.** 你的新 Dart 编写的 Web 服务器发送的第一条欢迎消息

不错——仅用 13 行代码，你就拥有了一个错误处理完全正常运行的 Web 服务器。在这个例子中，我们使用了 `HttpServer`、`HttpRequest` 和 `HttpResponse` 类。`HttpServer` 类负责创建使用 `HTTP` 协议提供内容（如网页）的 Web 服务器。`HttpServer` 是一个提供 `HttpRequest` 对象的 `Stream`。每个 `HttpRequest` 都有一个关联的 `HttpResponse` 对象。服务器通过向该 `HttpResponse` 对象写入数据来响应请求。

在上面的例子中，你可以看到我们如何监听服务器将收到的每个请求，然后使用与该 `HttpRequest` 关联的 `HttpResponse` 对象向用户显示一条消息。

`HttpServer` 类有不同的 getter、setter 和方法，我们将详细介绍其中最有用的部分：

- `serverHeader` 获取和设置所有响应的服务器头部的默认值。
- `defaultResponseHeaders` 是服务器响应的一组默认头部。默认情况下，这组头部包含以下内容：

```
Content-Type: text/plain; charset=utf-8
X-Frame-Options: SAMEORIGIN
X-Content-Type-Options: nosniff
X-XSS-Protection: 1; mode=block
```

- `autoCompress` 定义服务器是否应该压缩内容。默认值为 `false`。
- `bind` 开始在指定的地址和端口上监听 `HTTP` 请求。
- `bindSecure` 类似于 `bind`，但用于安全连接。在这两个方法中，地址可以是一个 `String` 或一个 `InternetAddress` 对象。该类位于 `dart:io` 库的 `socket.dart` 文件中，允许你创建和管理互联网地址。
- `HttpServer.listenOn` 是一个工厂构造函数，它将 `HTTP` 服务器附加到现有的 `ServerSocket` 上。
- `close` 永久停止服务器监听新的连接。
- `port` 返回服务器正在监听的端口。
- `address` 返回包含服务器正在监听的地址的 `InternetAddress` 对象。
- `sessionTimeout` 设置服务器会话的超时时间（以秒为单位）。
- `connectionsInfo` 是一个方法，返回包含服务器当前套接字连接汇总统计数据的 `HttpConnectionsInfo` 对象，例如套接字连接总数、活动连接数、空闲连接数以及正在准备关闭的连接数。



`HttpRequest`类创建服务器端对象，其中包含 HTTP 请求的内容和信息，例如 `contentLength`、`method`、`uri`、`requestedUri`、`headers`、`cookies`、`certificate`、`session`、`protocolVersion` 和 `connectionInfo`，并通过 `response` 属性提供对关联 `HttpResponse` 对象的访问。

`HttpResponse`类创建 HTTP 响应对象，该对象将标头和数据从服务器返回给客户端，以响应 HTTP 请求。使用此类，您可以获取和设置响应的某些信息，例如 `contentLength`、`statusCode`、`reasonPhrase`、`persistentConnection`、`deadline`、`bufferOutput`、`headers`、`cookies` 和 `connectionInfo`。此类还具有 `detachSocket` 方法（用于从 HTTP 服务器分离底层套接字）和 `redirect` 方法（用于向客户端响应重定向到新位置）。

此外，此类实现了 `IOSink`，因此我们可以执行以下操作：

`request.response.write('This is Dart on the server side !');`

`request.response.close();`

设置好标头后，我们可以使用 `IOSink` 的方法（例如 `write()` 或 `writeln()`）来编写 HTTP 响应的正文。当响应正文完成时，您可以使用 `close()` 方法关闭响应并将其发送给客户端。

现在我们已经看到了第一个 Dart Web 服务器示例，并介绍了所涉及的主要类，我们将为服务器添加更多功能以使其更有趣。在此新项目中创建一个名为 `web` 的目录，并将其设为新 Dart Web 服务器上的根目录。

由于我们正在简化事情，我们不想将 `web` 目录作为 `bin` 的子目录，而是希望让我们的服务器向上导航出 `bin` 并进入 `web` 目录（例如 `../web/..`）。创建新服务器的主文件并将其命名为 `index.html`。我们还可以添加额外的目录来存储图像和 CSS，如图 28-2 所示。

![A978-1-4842-0556-3_28_Fig2_HTML.jpg](img/A978-1-4842-0556-3_28_Fig2_HTML.jpg)

图 28-2.

服务器上包含文件和目录的新 web 目录

现在让我们通过添加路径和目录管理来更改 Web 服务器的代码，如下所示：

```dart
import 'dart:io';

void main() {
  HttpServer.bind('127.0.0.1', 8080')
    .then((server) {
      server.listen((HttpRequest request) {
        // Handle server requests.
        switch (request.uri.path) {
          case '/':
          default:
            request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
            request.response.write('<h1>Index of /web/</h1><ul>');
            new Directory('web/').listSync().forEach((FileSystemEntity entity) {
              var df = entity.path.split('web/').last;
              request.response.write('<li><a href="web/${df}">${df}</a></li>');
            });
            request.response.write('</ul>');
            request.response.close();
        }
      });
    })
    .catchError((e) => print('Error :: $e'));
}
```

现在，如果您将浏览器指向`http://127.0.0.1:8080`地址，Web 服务器将列出我们定义为其 Web 服务器根目录的 `web` 目录中的目录和文件，如图 28-3 所示。

![A978-1-4842-0556-3_28_Fig3_HTML.jpg](img/A978-1-4842-0556-3_28_Fig3_HTML.jpg)

图 28-3.

列出根服务器目录

在此示例中，我们使用了两个新类：`Directory` 和 `FileSystemEntity`。`Directory` 类是对目录的引用，可让您管理文件系统上的目录。您可以创建、重命名或列出目录。

此类具有这些方法的异步和同步版本。例如，如果您想创建一个新目录，可以使用 `create()`（此操作的异步版本，返回一个 `Future` 对象），或者使用 `createSync()` 方法（同步版本）。



在我们的示例中，使用了 `listSync()` 来列出指定目录的子目录和文件。该方法返回一个包含 `FileSystemEntity` 对象的 `Stream`。`FileSystemEntity` 类包含了所有用于操作文件系统上目录、文件或链接的属性和方法。你可以通过异步或同步的方式处理文件系统实体。该类允许你使用 `exists()` 或 `existsSync()` 方法来检查对象是否存在，也允许你分别使用 `rename()`、`renameSync()`、`delete()` 和 `deleteSync()` 方法来重命名或删除对象。

使用这个类，你还可以通过 `stat()` 或 `statSync()` 方法获取文件系统实体的权限、大小、模式，或者该对象被更改、访问、修改的时间。`FileSystemEntity` 还允许你获取文件系统实体的父级信息，或者通过 `isLink()`、`isLinkSync()`、`isFile()`、`isFileSync()`、`isDirectory()` 和 `isDirectorySync()` 方法来判断该对象是链接、目录还是文件。

如你所见，`dart:io` 与 SDK 的许多部分一样，被设计为完全异步模式运行，所有方法都返回 `Future` 或 `Stream` 对象。但 `dart:io` 中的许多类也包含以同步模式执行某些任务的方法，例如我们刚才在 `Directory` 类中看到的 `listSync()`。现在我们将更进一步，使用我们的 Web 服务器来浏览目录并查看其内容。在 `CSS` 目录中，我们添加了一个名为 `main.css` 的空文件，以便在浏览这个 Web 目录时显示结果。请参见以下代码：

```
import 'dart:io';

void main() {

HttpServer.bind('127.0.0.1', 8080')

.then((server) {

server.listen((HttpRequest request) {

// 处理服务器请求。

switch (request.uri.path) {

default:

var path = 'web${request.uri.path}';

request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');

request.response.write('<h1>Index of /$path</h1><ul>');

if(FileStat.statSync(path).type == FileSystemEntityType.DIRECTORY) {

var dir = new Directory(path);

if (request.uri.path != '/') {

request.response.write('<li><a href="/">..</a></li>');

}

dir.listSync().forEach((FileSystemEntity entity) {

var df = entity.path.split(path).last;

request.response.write('<li><a href="${df}">${df}</a></li>');

});

}

request.response.write('</ul>');

request.response.close();

}

});

})

.catchError((e) => print('Error :: $e'));

}
```

通过这段简单的代码，我们现在可以显示根目录的内容。我们还可以浏览根目录内的子目录，并显示每个目录的内容，如图 28-4 所示。这次，我们使用了 `FileStat` 和 `FileSystemEntityType` 类，通过 `statSync()` 方法打开一个目录，并列出其内容。

![A978-1-4842-0556-3_28_Fig4_HTML.jpg](img/A978-1-4842-0556-3_28_Fig4_HTML.jpg)

图 28-4.

列出根目录的内容

我们添加了一个指向父目录的链接，方便导航，如图 28-5 所示。

![A978-1-4842-0556-3_28_Fig5_HTML.jpg](img/A978-1-4842-0556-3_28_Fig5_HTML.jpg)

图 28-5.

浏览 Web 服务器的目录

我们的 Web 服务器功能越来越完善了，现在我们让用户能够查看其托管的文件内容。向 `main.css` 文件和 `index.html` 文件添加内容，以便从 Web 服务器打开它们并查看其内容。

对于 `main.css` 文件，我们创建了以下简单内容：

```
/**
 * Main CSS
 */
BODY {
  background-color: #f4f4f4;
  color: #5a5656;
  font-family: 'Open Sans', Arial, Helvetica, sans-serif;
  font-size: 16px;
  line-height: 1.5em;
}
```

在 `index.html` 文件中，你可以添加类似如下的内容：

```
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <title>Index</title>
  <link rel="stylesheet" href="css/main.css">
</head>
<body>
  <h1>Welcome to Dart on server side !!</h1>
</body>
</html>
```



添加以下代码到 Web 服务器，以允许用户浏览不同的目录和文件，并查看文件内容：

```dart
import 'dart:io';

void handleDir(String path, HttpRequest request) {
  request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
  request.response.write('<h1>Index of /$path</h1><ul>');
  var dir = new Directory(path);
  if (request.uri.path != '/') {
    request.response.write('<li><a href="/">..</a></li>');
  }
  dir.listSync().forEach((FileSystemEntity entity) {
    var df = entity.path.split(path).last;
    request.response.write('''<li><a href="${request.uri.path}${df}">
${df}</a></li>''');
  });
  request.response.write('</ul>');
  request.response.close();
}

void handleFile(String path, HttpRequest request) {
  var fich = new File(path);
  request.response.write(fich.readAsStringSync());
  request.response.close();
}

void main() {
  HttpServer.bind('127.0.0.1', 8080)
    .then((server) {
      server.listen((HttpRequest request) {
        // Handle server requests.
        var path = 'web${request.uri.path}';
        switch(FileStat.statSync(path).type) {
          case FileSystemEntityType.DIRECTORY:
            handleDir(path, request);
            break;
          case FileSystemEntityType.FILE:
            handleFile(path, request);
            break;
        }
      });
    })
    .catchError((e) => print('Error :: $e'));
}
```

现在用户可以在不同的 Web 服务器目录中导航，也可以选择文件并在浏览器中查看其内容，如图 28-6 和图 28-7 所示。

![A978-1-4842-0556-3_28_Fig7_HTML.jpg](img/A978-1-4842-0556-3_28_Fig7_HTML.jpg)

图 28-7. 查看服务器上的 `index.html` 文件内容

![A978-1-4842-0556-3_28_Fig6_HTML.jpg](img/A978-1-4842-0556-3_28_Fig6_HTML.jpg)

图 28-6. 查看 `main.css` 文件内容

在这种情况下，我们使用了 `FileStat.statSync()` 方法获取文件系统实体的类型。如果是目录，则调用 `handleDir()` 函数；如果是文件，则调用 `handleFile()` 函数。

`handleDir()` 函数使用 `Directory` 类打开目录，并使用 `listSync()` 方法列出其内容，以 `text/html` 格式将响应返回给用户。`handleFile()` 函数创建一个新的 `File` 对象，并使用 `readAsStringSync()` 方法读取其内容。

`File` 类拥有处理文件系统上文件所需的所有方法。正如我们在其他 `dart:io` 类中所见，该类也支持异步和同步操作，例如 `create`、`rename`、`copy`、`get length`、`open`、`read` 和 `write`。`read` 方法允许你通过相应的方法将 `String` 作为 `Bytes` 或 `Lines` 读取。`Write` 操作允许你将内容作为 `Bytes` 或 `String` 写入文件。

正如你在查看 `index.html` 文件时所看到的，Web 服务器以纯文本形式显示内容；如果想将其视为 HTML 文件，则需要在写入和关闭响应服务器之前，向服务器响应对象添加相应的标头。

我们的代码将如下所示：

```dart
import 'dart:io';

void handleDir(String path, HttpRequest request) {
  request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
  request.response.write('<h1>Index of /$path</h1><ul>');
  var dir = new Directory(path);
  if (request.uri.path != '/') {
    request.response.write('<li><a href="/">..</a></li>');
  }
  dir.listSync().forEach((FileSystemEntity entity) {
    var df = entity.path.split(path).last;
    request.response.write('''<li><a href="${request.uri.path}${df}">
${df}</a></li>''');
  });
  request.response.write('</ul>');
  request.response.close();
}

void handleFile(String path, HttpRequest request) {
  var fich = new File(path);
  if(request.uri.path.endsWith('html')) {
    request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
  }
  request.response.write(fich.readAsStringSync());
  request.response.close();
}

void main() {
  HttpServer.bind('127.0.0.1', 8080)
    .then((server) {
      server.listen((HttpRequest request) {
        // Handle server requests.
        var path = 'web${request.uri.path}';
        switch(FileStat.statSync(path).type) {
          case FileSystemEntityType.DIRECTORY:
            handleDir(path, request);
            break;
          case FileSystemEntityType.FILE:
            handleFile(path, request);
            break;
        }
      });
    })
    .catchError((e) => print('Error :: $e'));
}
```

现在，如果你运行 Web 服务器并浏览到 `index.html` 文件，你可以看到文件内容，但它会被解析为 HTML 文件，如图 28-8 所示。

![A978-1-4842-0556-3_28_Fig8_HTML.jpg](img/A978-1-4842-0556-3_28_Fig8_HTML.jpg)

图 28-8. 在 Web 服务器上以 `text/html` 格式查看 `index.html` 文件内容



#### 处理请求

在上一章中，我们了解了如何将 Dart 与 Web 服务结合使用，以及如何发起 `GET` 或 `POST` 请求。我们还添加了一个示例 Dart Web 服务器，以便发起 `POST` 请求并从服务器获取响应。现在，我们将详细探讨这个示例，并学习如何在 Dart Web 服务器中管理 `GET` 或 `POST` 请求。我们将把这个示例与本章迄今学到的所有知识结合起来。

我们的 `main()` 函数将如下所示：

```dart
import 'dart:io';
import 'dart:convert';

void main() {
  HttpServer.bind(InternetAddress.LOOPBACK_IP_V4, 8080)
    .then((server) {
      print("Server running on http://${InternetAddress.LOOPBACK_IP_V4.address}:8080/");
      server.listen((HttpRequest request) {
        switch(request.method) {
          case 'POST':
            handlePost(request);
            break;
          case 'GET':
            handleGet(request);
            break;
          default:
            request.response
              ..statusCode = HttpStatus.NOT_IMPLEMENTED
              ..write('Unsupported method')
              ..close();
            break;
        }
      });
    })
    .catchError((e) => print('Error :: $e'));
}
```

如您所见，这里我们使用 `InternetAddress` 类及其 `LOOPBACK_IP_V4` getter 将 Dart Web 服务器绑定到 `127.0.0.1` 地址。我们的服务器将监听该地址和端口，并分析 `HttpRequest` 方法，以便妥善处理 `POST` 方法、`GET` 方法以及其他支持的 HTTP 方法（对于这些方法，我们会向用户显示一条消息）。

以下是我们的 `handleGet()` 函数。这里我们使用了本章中介绍过的相同方法来管理文件和目录：

```dart
void handleGet(HttpRequest request) {
  var path = 'web${request.uri.path}';
  switch(FileStat.statSync(path).type) {
    case FileSystemEntityType.DIRECTORY:
      handleDir(path, request);
      break;
    case FileSystemEntityType.FILE:
    default:
      handleFile(path, request);
      break;
  }
}

void handleDir(String path, HttpRequest request) {
  request.response.statusCode = HttpStatus.OK;
  request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
  request.response.write('<h1>Index of /$path</h1><ul>');
  var dir = new Directory(path);
  if (request.uri.path != '/') {
    request.response.write('<li><a href="/">..</a></li>');
  }
  dir.listSync().forEach((FileSystemEntity entity) {
    var df = entity.path.split(path).last;
    request.response.write('''<li><a href="${request.uri.path}${df}">
      ${df}</a></li>''');
  });
  request.response.write('</ul>');
  request.response.close();
}

void handleFile(String path, HttpRequest request) {
  request.response.statusCode = HttpStatus.OK;
  if(request.uri.path.endsWith('html')) {
    request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
  }
  var file = new File(path);
  file.exists().then((bool found) {
    if (found) {
      request.response.statusCode = HttpStatus.OK;
      request.response.write(file.readAsStringSync());
    } else {
      request.response.statusCode = HttpStatus.NOT_FOUND;
      request.response.write('not found');
    }
    request.response.close();
  });
}
```

我们使用了 `HttpResponse` 对象上的 `statusCode` setter 来设置每个响应的状态码。`HttpStatus` 类包含了所有支持的 HTTP 状态码，您可以使用它们让代码更具可读性。

在 `handleFile()` 函数中，我们使用了 `File.exists()` 方法的异步版本来判断请求的文件是否存在，并据此显示文件内容或告知用户请求的文件不存在。如果您浏览这个 URL——`http://127.0.0.1:8080/file.html`——您将在浏览器中看到 "not found" 消息。

最后，这是我们的 `handlePost()` 方法：

```dart
void handlePost(HttpRequest request) {
  ContentType contentType = request.headers.contentType;
  BytesBuilder builder = new BytesBuilder();
  request.listen((buffer) {
    builder.add(buffer);
  }, onDone: () {
    String bodyString = UTF8.decode(builder.takeBytes());
    Map data = Uri.splitQueryString(bodyString);
    request.response.headers.add('Access-Control-Allow-Origin', '*');
    request.response.headers.add('Access-Control-Allow-Methods', 'POST, OPTIONS');
    request.response.headers.add('Access-Control-Allow-Headers',
        'Origin, X-Requested-With, Content-Type, Accept');
    request.response.statusCode = HttpStatus.OK;
    request.response.write(data);
    request.response.close();
  });
}
```

这里，我们正在监听客户端在请求体中发送的所有信息；请记住 `HttpRequest` 类实现了 `Stream` 类。当 `listen` 方法完成时，会调用 `onDone` 方法，并对请求体进行处理。

这段代码将 `BytesBuilder` 中的字节解码为 UTF8 字符串，然后使用 `Uri.splitQueryString` 方法将其分割成一个 `Map`。在添加了相应的标头以使 Dart Web 服务器支持 CORS 之后，我们将数据作为转换为 `String` 的 `Map` 发送给客户端。



#### 处理进程

接下来，我们看看如何在服务端的 Dart 程序中运行进程。继续以我们的 Web 服务器为例，我们将创建一个特定的处理器，通过使用 `Process` 类来运行特定进程，从而执行某些系统功能。我们要创建的处理器是 `/ps`，这样当用户在浏览器地址栏中输入地址，例如 `http://127.0.0.1:8080/ps` 时，结果将显示系统上正在运行的进程。

> **注意**：在 Windows 系统上，你必须已安装 `ps` 命令才能正确运行此示例。

以下是我们的新 Web 服务器代码：

```dart
import 'dart:io';

void main() {
  HttpServer.bind('127.0.0.1', 8080)
    .then((server) {
      server.listen((HttpRequest request) {
        // 处理服务器请求
        switch(request.uri.path) {
          case '/ps':
            request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
            request.response.write('''
<html>
<head><title>系统进程</title></head>
<body>
<h2>系统进程</h2>
''');
            var proc = Process.runSync('ps', [], runInShell:true);
            request.response.write('<pre>');
            if(proc.exitCode == 0) {
              request.response.write(proc.stdout);
            } else {
              request.response.write(proc.stderr);
            }
            request.response.write('</pre>');
            request.response.write('</body></html>');
            request.response.close();
            break;
          default:
            var path = 'web${request.uri.path}';
            switch(FileStat.statSync(path).type) {
              case FileSystemEntityType.DIRECTORY:
                request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
                request.response.write('<h1>/web${request.uri.path} 的索引</h1><ul>');
                var dir = new Directory(path);
                if (request.uri.path != '/') {
                  request.response.write('<li><a href="/">..</a></li>');
                }
                dir.listSync().forEach((FileSystemEntity entity) {
                  var df = entity.path.split(path).last;
                  request.response.write('''
<li><a href="${request.uri.path}${df}">${df}</a></li>
''');
                });
                request.response.write('</ul>');
                request.response.close();
                break;
              case FileSystemEntityType.FILE:
                var fich = new File(path);
                if(request.uri.path.endsWith('html')) {
                  request.response.headers.add(HttpHeaders.CONTENT_TYPE, 'text/html');
                }
                request.response.write(fich.readAsStringSync());
                request.response.close();
                break;
              case FileSystemEntityType.NOT_FOUND:
                request.response.write('未找到');
                request.response.close();
                break;
            }
        }
      });
    })
    .catchError((e) => print('错误 :: $e'));
}
```

我们新增了一个代码块来控制特定的处理器。因此，如果接收到这些新处理器之一，我们将执行相应的功能；否则，将继续处理文件和目录。在这个特定的处理器中，我们将使用 `Process` 类的 `runSync()` 方法来执行一个进程，并监控进程是否成功终止，以便决定显示标准输出 (`stdout`) 还是错误输出 (`stderr`)。请看这里：

```dart
var process = Process.runSync('ps', [], runInShell:true);
if(process.exitCode == 0) {
  request.response.write(process.stdout);
} else {
  request.response.write(process.stderr);
}
```

此外，我们还为此方法添加了可选的命名参数 `runInShell`，它允许通过系统 shell 来生成进程。在 Linux 和 Mac OS 上，会使用 `/bin/sh`；而在 Windows 上，则会使用 `%WINDIR%\system32\cmd.exe`。

当你想要运行进程时，也可以将参数以列表形式传递给 `.run()` 方法或 `.runSync()` 方法。在上面的例子中，我们并没有为 `ps` 进程添加任何参数，如图 28-9 所示。

![图 28-9](img/A978-1-4842-0556-3_28_Fig9_HTML.jpg)

**图 28-9.** 在 Web 服务器上运行 `ps`

我们将对我们的 Web 服务器稍作改进，以便能够向 `/ps` 处理器传递参数。我们将像这样在 URL 中传递查询字符串参数：

`http://127.0.0.1:8080/ps?p=aW`

Web 服务器将检索用户输入的参数，并将其传递给 `ps` 命令，以便使用选定的参数来运行进程。

将这一行代码：

```dart
var proc = Process.runSync('ps', [], runInShell:true);
```

替换为以下代码块，Web 服务器便能管理查询参数并将其传递给 `Process.runSync()`，如下所示：

```dart
var myParameters = [];
if (request.uri.queryParameters.keys.length > 0) {
  if (request.uri.queryParameters.containsKey('p')) {
    myParameters.add('-${request.uri.queryParameters['p']}');
  }
}
var proc = Process.runSync('ps', myParameters, runInShell:true);
```

现在，我们能够查看所有系统进程了，如图 28-10 所示。

![图 28-10](img/A978-1-4842-0556-3_28_Fig10_HTML.jpg)

**图 28-10.** 通过向 `/ps` 处理器传递参数来显示系统中运行的所有进程

#### Socket

除了我们目前所介绍的所有功能之外，`dart:io` 还允许我们在命令行应用程序中使用 socket，以及在浏览器应用程序中使用 WebSocket，以便通过 TCP 协议在客户端和服务器之间进行通信。Socket 是一种在网络中客户端程序和服务器程序之间进行通信的方法，它被定义为连接的一个端点。让我们看一个使用 socket 进行通信的简单服务器和客户端示例，以便更好地理解它们的工作原理。

我们创建了两个文件，`server_socket.dart` 和 `client_socket.dart`，向您展示一种客户端和服务器之间通信的简单方式。`server_socket.dart` 文件负责创建服务器 socket 并监听来自客户端的消息。如下所示：

```dart
import 'dart:io';
import 'dart:convert';

void main() {
  ServerSocket.bind('127.0.0.1', 4041)
    .then((serverSocket) {
      serverSocket.listen((socket) {
        socket.transform(UTF8.decoder).listen(print);
      });
    });
  stdout.writeln('正在等待客户端的消息...');
}
```

`client_socket.dart` 文件是客户端，它连接到指定地址和端口的服务器，并向服务器发送一条消息。请看这里：

```dart
import 'dart:io';

void main() {
  Socket.connect('127.0.0.1', 4041).then((socket) {
    socket.write('你好，服务端 socket！');
  });
}
```

首先，分别启动 `server_socket.dart` 和 `client_socket.dart`。客户端连接到服务器的 socket 并发送一条消息。服务器接收到该消息并将其显示在屏幕上，如图 28-11 所示。

![图 28-11](img/A978-1-4842-0556-3_28_Fig11_HTML.jpg)

**图 28-11.** 使用 Dart 中的 Socket 进行客户端与服务器通信



#### 总结

在本章中，我们学习了：

- 什么是 I/O 库以及它所包含的所有文件
- 如何使用 `dart:io` 构建 Web 服务器应用程序
- 如何构建一个 Web 服务器，从最基本的功能开始，并逐步添加功能
- 如何使用 `HttpServer` 类构建 Web 服务器，然后管理请求和响应
- 如何向响应中添加额外的标头
- 如何使用 `response.write()` 和 `response.close()` 方法从服务器向客户端生成响应
- 如何使用 `Directory` 类和 `listSync()` 方法打开目录并读取其内容
- 如何使用 `File` 和 `readAsStringSync()` 方法打开文件并读取其内容
- 如何使用 `FileStat` 类及其 `statSync()` 方法来确定系统实体（如目录或文件）的类型
- 如何从请求中获取查询字符串参数
- 如何使用 `Process` 类在服务器端运行进程
- 如何获取已执行进程的状态，并返回标准结果或标准错误
- 如何传递参数以运行进程
- 如何使用 `ServerSocket` 类创建服务器
- 如何使用 `Socket` 类创建连接到服务器套接字的客户端

