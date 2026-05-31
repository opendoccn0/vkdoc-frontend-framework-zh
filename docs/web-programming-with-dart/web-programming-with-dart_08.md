# 22. 利用隔离区实现并发与多进程处理

本章将介绍什么是隔离区，以及如何利用它们（结合并发与多进程）来运行 Dart 程序。我们将通过两个简单的示例全面了解隔离区，从而掌握如何在程序中运用多进程。得益于现代计算机的多核技术，Dart 也支持并发操作并充分利用多进程能力。

在其他编程语言中，这通常被称为线程。其他语言中的线程与 Dart 隔离区之间的区别在于，后者不共享内存；每个隔离区相互独立，通过消息进行通信。

当线程共享内存时，程序容易出错，代码会变得非常复杂，调试困难。Dart 的每个`isolate`都拥有自己的内存，并以隔离方式执行，因此得名“隔离区”。Dart 以及编译成 JavaScript 时都能支持隔离区，这是因为 HTML5 提供了网络工作线程（Web Workers）。网络工作线程是在后台运行的 JavaScript 任务，可避免网页在进程结束前被锁定。当 Dart 代码编译为 JavaScript 时，`dart2js`会使用网络工作线程运行，尽管理想情况是使用 future 和 stream（后续会详细介绍）。

以下是一个 Dart 隔离区的简单示例：

```dart
import 'dart:async';
import 'dart:isolate';

void CostlyProcess(SendPort replyTo) {
  var port = new ReceivePort();
  replyTo.send(port.sendPort);
  port.listen((msg) {
    var data = msg[0];
    replyTo = msg[1];
    if (data == "START") {
      replyTo.send("Running costly process....");
      // 此处为耗时操作
      replyTo.send("END");
      port.close();
    }
  });
}

void main() {
  print('Start application');
  // 为隔离区创建回复端口。
  var reply = new ReceivePort();
  // 我们将在隔离区中运行耗时进程。
  Future<Isolate> iso = Isolate.spawn(CostlyProcess, reply.sendPort);
  iso.then((_) => reply.first).then((port) {
    // 创建隔离区后，发送开始消息，并等待耗时进程的回复。
    reply = new ReceivePort();
    port.send(["START", reply.sendPort]);
    reply.listen((msg) {
      print('Message received from isolate: $msg');
      if (msg == "END") {
        print('Costly process completed successfully !!!');
        reply.close();
      }
    });
  });
  // 在等待后台耗时进程执行回复的同时，可以继续执行其他指令。
  print ('Continue running instructions');
}
```

我们定义了一个名为`CostlyProcess`的函数，它代表一个耗时进程，将利用并发编程来执行。如你所见，该函数使用端口（`SendPort`和`ReceivePort`）与主进程进行通信。

`SendPort`由`ReceivePort`创建。通过`SendPort`发送的任何消息都会被传递到对应的`ReceivePort`。同一个`ReceivePort`可以有多个`SendPort`。`SendPort`可以传输给其他隔离区，并且在传输时保持相等性。

`SendPort`类的`send()`方法通过该`SendPort`向其对应的`ReceivePort`发送异步消息。消息内容可以是原始值（`null`、`num`、`bool`、`double`、`String`）、`SendPort`实例，以及元素为这些类型的列表或映射。

随后，我们创建了`ReceivePort`与`main`函数产生的耗时进程通信，并使用`Isolate.spawn`函数在一个独立的隔离区中执行该耗时函数。

`ReceivePort`有一个`SendPort` getter，返回一个`SendPort`。通过此`SendPort`发送的任何消息都会被传送到创建它的`ReceivePort`。在那里，消息被分派给`ReceivePort`的监听器。

`ReceivePort`是一个非广播流。这意味着它会缓冲传入的消息，直到注册了监听器。只有一个监听器可以接收消息。运行上述进程将得到以下结果：

```
Start application
Continue running instructions
Message received from isolate: Running costly process....
Message received from isolate: END
Costly process completed successfully !!!
```

在这个例子中，我们展示了如何在并发处理中运行一个进程。我们执行的进程与`main()`函数位于同一个文件中。Dart 还允许你使用位于不同源文件中的隔离区来运行并发进程。

我们来看一个如下文件结构的简单示例。`chapter22.html`文件包含以下内容，这是当你选择“构建示例应用程序代码”时 Dart Editor 加载的基本示例。请参见下文：

```html
<!DOCTYPE html>
<html>
<head>
  <meta charset="utf-8">
  <meta name="viewport" content="width=device-width, initial-scale=1">
  <title>第 22 章 隔离区</title>
  <script async type="application/dart" src="chapter22_isolates.dart"></script>
  <script async src="packages/browser/dart.js"></script>
  <link rel="stylesheet" href="chapter22.css">
</head>
<body>
  <h1>第 22 章 隔离区</h1>
  <p>来自 Dart 的问候！</p>
  <div id="sample_container_id">
    <p id="sample_text_id"></p>
  </div>
</body>
</html>
```

我们还有一个`chapter22.css`文件，包含以下 CSS 样式：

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

#sample_container_id {
  width: 100%;
  height: 400px;
  position: relative;
  border: 1px solid #ccc;
  background-color: #fff;
}

#sample_text_id {
  font-size: 15pt;
  text-align: center;
  margin-top: 140px;
  -webkit-user-select: none;
  user-select: none;
}
```

接着是`chapter22_isolates.dart`文件，包含以下代码：

```dart
import 'dart:isolate';
import 'dart:html';
import 'dart:async';

main() {
  Element myresult = querySelector('#sample_text_id');
  // 定义发送/回复端口。
  SendPort sendPort;
  ReceivePort receivePort = new ReceivePort();
  receivePort.listen((msg) {
    if (sendPort == null) {
      sendPort = msg;
    } else {
      switch(msg) {
        case "FROM PROCESS: START":
          myresult.appendHtml(' 正在运行耗时进程....<br/><br/>');
          break;
        case "FROM PROCESS: END":
          myresult.appendHtml(' 耗时进程已成功完成<br/><br/>');
          receivePort.close();
          break;
        default:
          myresult.appendHtml(' 从隔离区收到: $msg<br/><br/>');
      }
    }
  });
  // 这是我们要执行的一个耗时进程。
  String Costlyprocess = 'costly_process.dart';
  int counter = 0;
  var timer;
  Isolate.spawnUri(Uri.parse(Costlyprocess), [], receivePort.sendPort).then((isolate) {
    print('隔离区正在运行！！');
    timer = new Timer.periodic(const Duration(seconds: 1), (t) {
      switch (counter) {
        case 0:
          sendPort.send("START");
          break;
        case 5:
          sendPort.send("END");
          timer.cancel();
          break;
        default:
          // 每秒向耗时进程发送一条消息。
          sendPort.send('From application: ${counter}');
      }
      counter += 1;
    });
  });
  // 在等待后台进程执行回复的同时，可以继续执行更多代码。
  print('继续执行更多指令');
  print('.....');
  print('应用程序已完成');
}
```

最后，我们还有另一个名为`costly_process.dart`的文件，其中包含我们的耗时进程代码，这将在`chapter22_isolate.dart`中新创建的隔离区中调用：

```dart
import 'dart:isolate';

main(List<String> args, SendPort sendPort) {
  ReceivePort receivePort = new ReceivePort();
  sendPort.send(receivePort.sendPort);
  receivePort.listen((msg) {
    sendPort.send('FROM PROCESS: $msg');
  });
}
```



### 23. 使用 Dart 进行异步编程

在本章中，我们将介绍 Dart 中的异步编程，什么是 `Future` 和 `Stream`，以及如何使用它们。我们还将学习如何使用 `Future` API 和 `Completers` 在 Dart 中创建自己的异步函数。

在本章末尾，我们将展示一个示例，介绍如何基于 `Future` API 创建自己的库，以管理存储在 `IndexedDb` 中的联系人信息。

当我们开始使用 Dart 时，我们注意到这门语言潜力巨大，不仅因为它提供了强大的工具，更因为它统一了我们进行 Web 开发时所使用的各种工具、语言和浏览器。

此外，Dart 目前已经包含了一些 API，而这些 API 在 JavaScript 中要等到新语言版本发布后才能使用。

考虑到即将发布的 JavaScript 第 6 版（我们希望能在 2014 年底前可用），Dart 中已经提供了许多功能和 API，包括：

-   块级作用域变量。
-   函数中的默认值。
-   按名称传递的可选参数。
-   字符串插值。
-   箭头函数。
-   Promises API。

而这仅仅是一些例子。

#### 什么是异步编程？

正如 Dart 和 JavaScript 6 通过其 `Promises` API 所呈现的那样，异步编程是一种以自然、简单且结构化的方式创建和执行异步进程的工作方法。Dart 提供了 `dart:async` API，其中包含 `Future` 和 `Stream` 类，您可以使用它们进行异步编程。实际上，理解什么是 `Future` 和 `Stream` 以及它们如何工作至关重要，因为这是在 Dart 的 `SDK` 中工作的常见方式。当您开始运行和使用它们时，您会意识到这些类拥有巨大的潜力。它们提供了一种非常结构化的异步工作方式，并避免了在 JavaScript 中非常常见的回调地狱。

#### Future

一个 `Future` 对象代表一个将在未来某个时刻返回结果的过程、函数或返回值。例如，我们将执行一个函数，但我们不会立即得到该函数的返回值，而是会在应用程序执行的另一个时刻得到它。考虑一下网站是如何与指向其他文档的链接一起工作的。浏览器渲染文档并将其显示给用户。用户可能在两分钟后开始阅读文本，然后点击一个链接。如果您想知道用户何时点击该链接，必须捕获用户的点击事件。该事件就是监听该链接（`Future`）直到用户点击它的结果。当用户点击链接时，您会在未来的某个时刻得到一个结果，这个时刻可能是网页加载后的 5 秒或 45 分钟，具体取决于用户在该网站上的操作。

除了少数细微差别外，`Future` 对象在 Dart 中的工作方式正是如此。您执行一个执行某些操作的进程，然后等待结果。最棒的是，在等待结果时，您的应用程序不会卡住，它会持续运行更多操作，而您的用户不会注意到任何问题。使用 `Future` 类，您可以处理这些对象，并为您的应用程序添加异步函数。



##### 使用 Future

让我们看一些 `Future` 的示例以及如何使用它们。我们之前提到过，在 Dart SDK 中你可以找到许多返回 `Future` 对象作为执行结果的类。在 `dart:html` 中就可以找到这样的例子。我们将使用 `dart:html` 中的 `HttpRequest` 类来发起异步请求并处理这些请求的结果。

```
import 'dart:html';

void main() {

print('1. 异步发起请求 ');

var result = HttpRequest.getString('response.json');

result.then((future_result) {

print('2. Future 已完成，我得到了结果。');

print(future_result);

}).catchError((_) {

print('3. 请求执行出错。');

});

print('4. 我继续执行更多操作。');

}
```

为了正确运行此示例，你需要创建一个名为 `response.json` 的文件，内容如下。

```
{'message': '欢迎来到使用 Dart 进行异步编程'}
```

如果你运行这个小应用程序，你会看到这些信息。

```
1. 异步发起请求
4. 我继续执行更多操作。
2. Future 已完成，我得到了结果。
{'message': '欢迎来到使用 Dart 进行异步编程'}
```

如你所见，无论我们显示什么信息，这个小应用程序都不会等待 `HttpRequest.getString` 的响应，它会继续执行更多操作，当服务器返回有效值或错误时，才会执行返回的 `Future` 对象的 `.then` 或 `.catchError` 方法。在 `Future` 类中，你可以找到用于处理这些对象的有趣方法，掌握这些方法对于精通异步编程至关重要。

首先，我们有多个构造函数来创建 `Future` 对象。使用默认的 `Future` 构造函数，我们可以创建一个 future 对象，其中包含通过 `Timer.run` 异步调用计算的结果。让我们看一个这个构造函数的例子。

```
import 'dart:async';

int myfunc() {
print('在这里做了很多事');
print('...');
print('...');
var result = 159;
return result;
}

void main() {
print('1');
var fut = new Future(myfunc);
fut.then((r) => print('myfunc 的结果: $r'));
for(var i = 0; i<5; i++) {
print('执行其他任务');
}
}
```

我们创建了 `myfunc`，这是一个将成为新的 `Future` 计算的函数。在 main 方法中，我们使用 `new Future(myfunc)` 函数作为参数创建了一个 future 对象。这会创建一个 `Future` 对象，并安排一个 `Timer` 来执行我们作为参数传入的函数。如果你运行上述代码，你将得到这个结果。

```
1
执行其他任务
执行其他任务
执行其他任务
执行其他任务
执行其他任务
在这里做了很多事
...
...
myfunc 的结果: 159
```

我们可以看到第一条语句，之后我们创建了 `Future` 对象，并继续执行其他语句或任务。一旦 `new Future(myfunc)` 的结果可用，我们就会得到它。

在 `Future` 类中，我们有 `Future.microtask`，它与 `Future` 构造函数非常相似。它创建一个 future，其中包含通过 `scheduleMicrotask` 异步调用计算的结果。让我们看一个例子。

```
import 'dart:async';

void main() {
print('1');
var fut = new Future.microtask(() => 12);
fut.then((v) => print('结果: $v'));
print('2');
}
```

运行此示例后，你会看到以下输出。

```
1
2
结果: 12
```

如你所见，print 语句首先执行，然后当 future 对象就绪时，我们会看到 `结果: 12` 这条语句。`Future` API 还有另一个构造函数 `Future.value`；此构造函数创建一个 future 对象，其值在下一个事件循环迭代中可用。让我们看一个例子。

```
import 'dart:async';

void main() {
print('1');
var fut = new Future.value(12);
fut.then((v) => print('结果: $v'));
print('2');
}
```

如果你运行此代码，你会看到这些结果：

```
1
2
结果: 12
```

你会首先看到 print 语句，然后在下一个事件循环迭代中，你会看到 `Future.value` 的结果。

我们还有另一个有趣的构造函数，允许我们创建在其计算延迟后运行的 future 对象。让我们看一个例子。

```
import 'dart:async';

int costly_function() => 12;

void main() {
print('开始');
var fut = new Future.delayed(new Duration(seconds:5), costly_function);
fut.then((v) => print(v));
for(var i=0; i<8; i++) {
print('其他任务');
}
print('结束');
}
```

如果你运行该程序，你会看到所有的 print 语句，5 秒后，你会看到 Dart 在“输出工具”视图中显示 `costly_function` 的结果。

```
开始
其他任务
其他任务
其他任务
其他任务
其他任务
其他任务
其他任务
其他任务
结束
12
```

你有一个静态方法 `wait`，用于启动多个异步函数并等待所有函数的结果。

```
var futures = [HttpRequest.getString('response.json'),
HttpRequest.getString('response.json'),
HttpRequest.getString('response.json')];
Future.wait(futures).then((response) {
response.forEach((e) => print(e));
});
```

**注意：** 请记住，如果你想执行这些示例，你必须在你的 Dart 应用中导入 `dart:html` 和 `dart:async`。

我们在第一个示例中看到了 `.then` 方法。此方法允许你在 `Future` 对象完成时获取其返回的值，并返回一个值。

```
var fut = HttpRequest.getString('http://www.google.es');
fut.then((response) => handleResponse(response));
```

之前我们也看到了 `.catchError` 方法，它在检测异步函数执行期间是否发生错误时非常有用。

```
var fut = HttpRequest.getString('http://www.google.es');
fut.catchError((error) => handleError(error));
```

我们已经看到了用于处理 `Future` 产生的错误的 `.catchError` 方法，但是如果你需要用错误来结束你自己的 future，你可以使用新的 `Future.error` 构造函数。此方法创建一个 future 对象，该对象在下一个事件循环迭代中以错误结束。让我们看一个例子。

我们将创建一个 future 函数，该函数将做一些参数验证。如果参数有问题，我们会抛出一个 `Exception`。由于我们正在开发一个 future 函数，但我们必须使用 `Future.error` 构造函数抛出异常，这样 `.catchError` 才能正确地处理错误。

```
import 'dart:async';

Future costly_calculation(Map parameters) {
if(parameters.isEmpty) {
return new Future.error(new Exception('缺少参数'));
}
print('正在进行耗时的计算...');
print('在某个时刻我们遇到了错误');
return new Future.value(12);
}

void main() {
costly_calculation({})
.then((v) => print('结果: $v'))
.catchError((error) => print('错误: $error'));
}
```

`.whenComplete` 方法允许你注册一个函数，该函数将在 `Future` 对象完成其任务时执行，无论任务是否成功完成。

```
var fut = HttpRequest.getString('http://www.google.es');
fut.whenComplete(() => handleTask());
```

`.asStream` 方法允许你从 `Future` 对象生成一个 `Stream`。

```
var fut = HttpRequest.getString('response.json');
fut.asStream().listen((v) => print(v));
```

最后，你还有 `.timeout` 方法，用于注册一个在指定时间后执行的函数。例如，如果你想从互联网获取资源但网络连接中断，future 不会永远等待；10 秒后，它将打印出 `超时！` 消息。

```
var fut = HttpRequest.getString('response.json');
fut
.then((v) => print(v))
.timeout(new Duration(seconds:10), onTimeout: () => print('超时！'));
```



在完成本节之前，我们想谈谈 Future 链式调用。在某些情况下，你需要执行一些 Future 函数，并根据第一个 Future 函数的结果来执行第二个，以此类推。有两种方法可以实现这一点，如下节所述。

```dart
import 'dart:async';

Future<int> one()   => new Future.value(1);
Future<int> two()   => new Future.value(2);
Future<int> three() => new Future.value(3);

void main() {
  one().then((v) {
    print('Result from one: $v');
    two().then((v) {
      print('Result from two: $v');
      three().then((v) {
        print('Result from three: $v');
        print('End');
      });
    });
  });
}
```

在这个例子中，我们开始执行`one()`，当这个 Future 完成时，然后执行`two()`，当它完成时再执行`three()`。嵌套调用可以工作，但可读性较差。我们可以改用链式调用。

```dart
import 'dart:async';

Future<int> one()   => new Future.value(1);
Future<int> two()   => new Future.value(2);
Future<int> three() => new Future.value(3);

void main() {
  one().then((oneValue) {
    print('Result from one: $oneValue');
    return two();
  }).then((twoValue) {
    print('Result from two: $twoValue');
    return three();
  }).then((threeValue) {
    print('Result from three: $threeValue');
    print('End');
  });
}
```

当返回 Future 的函数需要按顺序执行时，请使用链式的`then()`调用，因为它们更易读。

#### Stream

`Stream`对象与`Future`对象类似。唯一的区别在于它是为重复数据集设计的，但从概念上讲，它类似于 Future 对象，都将在特定时间返回异步执行的结果。因此，你可以将`Stream`转换为`Future`，也可以将`Future`转换为`Stream`。实际上，当你在`dart:html`中为 HTML 文档中的按钮添加事件处理器时，使用的就是`Stream`类。事实上，所有 HTML 事件管理应用都使用这个类。它还可用于管理`dart:io`中的文件和目录，例如打开、创建、复制文件，或创建目录并列出其内容。

##### 使用 Stream

让我们看一些`dart:html`中事件管理的例子，以及当我们注册新的事件处理器时如何使用`Stream`。

我们将从一个 HTML 文档开始，在其中添加一个按钮，并为按钮点击事件创建一个处理器。我们将使用`Stream`类持续监听该按钮的此事件类型。

每次用户点击此按钮，我们都会得到一个`StreamSubscription`对象，它将允许我们获取 HTML 元素上发生的事件、取消对此事件的监听，或暂时暂停它。

以下是在`dart:html`中，针对`ButtonElement`使用`Stream`和`StreamSubscription`的一些例子。

```dart
var button = document.querySelector('#button');

button.onClick.listen((event) {
  print('Button clicked !!!');
});
```

通过`Stream`类的`.listen`方法，我们可以创建一个新订阅，每次用户点击按钮时，`StreamSubscription`的`onData`函数都会被执行，并显示消息`Button clicked !!!`。

除了`onData`函数外，此方法还提供了`onError`、`onDone`和`cancelOnError`函数。正如你所想，这些函数分别用于注册在 Stream 发生错误时执行的函数、在 Stream 关闭时执行`onDone`方法，以及允许在发生错误时终止订阅。

如果你查看一下`Stream`类，会看到许多我们在处理`Iterable`时在`dart:core`中见过的方法。`Stream`类上的这些方法与专为重复数据集设计的`Iterable`方法类似。换句话说，`Stream`允许你处理放入 Stream 中的每个元素，因此有诸如`where`、`map`、`fold`、`join`、`forEach`、`every`、`any`、`last`、`first`和`single`等方法。

```dart
void main() {
  print('1. Actions');
  var serie = [1, 2, 3, 4, 5];
  var stream = new Stream.fromIterable(serie);
  // We subscribe to the events of Stream
  stream.listen((value) {
    print("2. Stream: $value");
  });
  print('3. More actions');
}
```

执行这段代码后，你将得到以下结果。

```
1. Actions
3. More actions
2. Stream: 1
2. Stream: 2
2. Stream: 3
2. Stream: 4
2. Stream: 5
```

如你所见，结果与执行`Future`的例子类似。我们的`main`程序并没有等待`Stream`；它是完全异步的，当从`Stream`接收到数据时，注册的`onData`函数就会被执行。



#### 创建异步函数

我们已经了解了 `Future` 和 `Stream` 类，现在是时候创建并使用自己的异步函数，充分发挥它们的所有功能了。`dart:async` 中有一个我们尚未讨论的类 `Completer`，它允许你创建 `Future` 对象，并在之后用特定值或失败状态来**完成**它。我们将创建一个非常简单的函数，但会使其完全异步。通过这个简单的示例，你将理解如何制作异步应用程序。

```dart
import 'dart:async';

Future getUser() {
  final c = new Completer();
  c.complete({'user': 'Moises'});
  return c.future;
}

void main() {
  print('1\. 正在做一些事情');
  var u = getUser();
  u.then((v) {
    print('2\. Future 的结果。');
    print(v['user']);
  });
  print('3\. 正在做更多事情');
}
```

首先，我们创建一个返回 `Future` 对象的函数。在这个函数中，我们使用 `Completer` 类来创建一个 `Completer` 对象，该对象将返回值，然后我们返回该 `Completer` 对象的 future。接着，从我们的应用程序中调用该函数，并使用 `Future` 对象的方法来处理它。

如果你运行这段代码，你会看到该函数是如何异步执行的：主程序继续执行更多操作，然后当 future 值准备就绪时，我们接收它并打印出来。

```
1\. 正在做一些事情
3\. 正在做更多事情
2\. Future 的结果。
Moises
```

虽然 `Completer` 对于创建基于 `Future` 的 API 非常强大，但对于大多数基于 `Future` 的 API 而言，它们往往比实际需要的更复杂。建议使用 `Future` 构造函数和链式调用。让我们看看如何在不使用 `Completer` 类的情况下使 `getUser()` 函数异步。

```dart
Future getUser() => new Future.value({'user': 'Moises'});

void main() {
  print('1\. 正在做一些事情');
  var u = getUser();
  u.then((v) {
    print('2\. Future 的结果。');
    print(v['user']);
  });
  print('3\. 正在做更多事情');
}
```

在这种情况下，我们可以使用上一节中介绍的一个构造函数，例如 `new Future.value`，使我们的函数异步，而无需使用 `Completer`。`Completer` 主要适用于将基于回调的 API 转换为基于 `Future` 的 API 时（例如，在创建包装器时）。

##### 练习：使用 IndexedDB 和 Google Maps 库创建异步类

正如我们在第 21 章中提到的，你可以找到一个用于管理联系人信息的大型项目。在那章中，我们开发了一个类，用于将联系人存储在 MySQL 数据库服务器上。我们了解了抽象类，以及如何扩展它们以创建更具体的类，以及如何使用库来增强 Dart 应用程序的能力。

我们已经知道什么是异步编程，以及如何创建自己的异步函数，所以现在是重新回到这一章，再次研究 future 对象工作原理的好时机。在这个练习中，我们将再次深入探讨这些概念，包括抽象类、库和异步编程。我们将使用 `Streams` 而不仅仅是 `Futures`，创建我们自己的异步函数，并使用两个不同的库。我们将创建一个名为 `chapter_23_sample` 的新 Web 应用程序项目，并在 `lib/` 目录中创建一个 `contacts.dart` 文件。这将是我们名为 `Contacts` 的主要抽象类。这与我们在第 21 章示例中使用的类相同。

```dart
library chapter_23_sample.idb_contacts;

import 'dart:async';
import 'dart:html';
import 'package:lawndart/lawndart.dart';
import 'package:google_maps/google_maps.dart';

/// 用于管理联系人的抽象类。
abstract class Contacts {
  /// 创建一个新联系人。
  /// 它将返回新联系人的 ID。
  Future add(Map data);

  /// 更新一个现有联系人。
  Future update(var id, Map data);

  /// 删除一个现有联系人。
  Future delete(var id);

  /// 获取给定联系人 ID 的数据。
  Future get(var id);

  /// 列出现有联系人。
}
```


```markdown

`Future list();`

`/// 搜索联系人`
`Future search(String query);`

`/// 根据联系人地址获取地图`
`Future map(String address, String container);`
`}`

注意，在这个类里，我们新增了一个名为`map`的方法，用于从联系人地址位置获取地图。我们将使用`Google Maps`在应用中绘制地图。我们创建了一个新的类来管理联系人，它继承自`Contacts`抽象类。但在这个例子中，我们将使用浏览器上的`IndexedDb`来存储联系人及其所有信息。这是我们的`IdbContacts`类，它通过`lawndart` pub package 使用`IndexedDb`，并通过`google_maps` pub package 使用`Google Maps`。要使用这些包，你必须将它们添加到你的`pubspec.yaml`文件中，并在类中导入它们。

`import 'dart:async';`
`import 'dart:html';`
`import 'dart:math';`
`import 'package:lawndart/lawndart.dart';`
`import 'package:google_maps/google_maps.dart';`

正如你看到的，我们的`IdbContacts`类将使用`dart:async`和`dart:html`包。下面你可以看到`IdbContacts`类及其方法、实例变量和构造函数。

`/// 使用 IndexedDb 在浏览器上管理联系人的具体类`
`/// 该类需要 lawndart 包`
`///` [`https://pub.dartlang.org/packages/lawndart`](https://pub.dartlang.org/packages/lawndart)
`class IdbContacts extends Contacts {`
  `/// IndexedDb 数据库对象`
  `IndexedDbStore _db;`

  `/// 数据库名称`
  `String _dbName;`

  `/// 数据库表名`
  `String _tableName;`

  `/// 构造函数`
  `IdbContacts([String dbName='idbContacts',`
               `String tableName='contacts']) {`
    `_dbName = dbName;`
    `_tableName = tableName;`
    `_db = new IndexedDbStore(_dbName, _tableName);`
  `}`

  `/// 删除数据库中的所有信息`
  `Future dropDB() => _db.open().then((_) => _db.nuke());`

  `/// 创建新联系人`
  `Future add(Map data) {`
    `var now = new DateTime.now().millisecondsSinceEpoch;`
    `var rand = new Random().nextDouble().toString().split('.')[1].substring(0, 10);`
    `var id = 'c_$now$rand';`
    `return _db.open().then((_) => _db.save(data, id));`
  `}`

  `/// 更新现有联系人`
  `Future update(String id, Map data) {`
    `return _db.open().then((_) => _db.save(data, id));`
  `}`

  `/// 删除现有联系人`
  `Future delete(String id) {`
    `return _db.open().then((_) => _db.removeByKey(id));`
  `}`

  `/// 获取指定联系人的数据`
  `Future get(String id) {`
    `return _db.open().then((_) => _db.getByKey(id));`
  `}`

  `/// 列出现有联系人`
  `Future<Map> list() {`
    `var results = {};`
    `var c = new Completer();`
    `_db.open().then((_) {`
      `_db.keys().listen((key) {`
        `results[key] = _db.getByKey(key);`
      `}, onDone: () => Future.wait(results.values).then((vals) {`
        `var i = 0;`
        `results.forEach((k, v) {`
          `results[k] = vals[i];`
          `i++;`
        `});`
        `c.complete(results);`
      `}));`
    `});`
    `return c.future;`
  `}`

  `/// 搜索联系人`
  `Future<Map> search(String query) {`
    `var matches = {};`
    `var c = new Completer();`
    `list().then((results) {`
      `results.forEach((k, v) {`
        `v.values.forEach((f) {`
          `if(f.toString().toLowerCase().contains(query.toLowerCase())) {`
            `matches[k] = v;`
          `}`
        `});`
      `});`
      `c.complete(matches);`
    `});`
    `return c.future;`
  `}`

  `Future map(String address, String container) {`
    `var c = new Completer();`
    `var req = new GeocoderRequest();`
    `req.address = address;`
    `new Geocoder().geocode(req, (results, status) {`
      `// 获取地址地理编码的经纬度`
      `var latlng = results[0].geometry.location;`
      `final coords = new LatLng(latlng.lat, latlng.lng);`
      `// 地图`
      `final mapOptions = new MapOptions()`
        `..zoom = 18`
        `..center = coords`
        `..mapTypeId = MapTypeId.ROADMAP;`
      `final map = new GMap(querySelector(container), mapOptions);`
      `// 标记`
      `final markerOptions = new MarkerOptions()`
        `..position = coords`
        `..map = map`
        `..title = address;`
      `final marker = new Marker(markerOptions);`
      `// 完成 future`
      `c.complete(true);`
    `});`
    `return c.future;`
  `}`
`}`

让我们看看如何使用这个强大的类，以及`future`对象在这里是如何工作的。

`import 'package:chapter_23_sample/contacts.dart';`

`void main() {`
  `// 在 IndexedDb 存储中管理联系人`

```


```dart
var id;
var idb = new IdbContacts();
// 添加新联系人。
idb.add({'fname': 'Moises'}).then((k) {
  // 为此联系人创建了新键。
  id = k;
  print(id);
  // 获取指定 ID 的信息
  return idb.get(id);
}).then((contact) {
  print(contact);
  return idb.update(id, {'fname': 'Moisés', 'lname': 'Belchín'});
}).then((_) {
  print('updated');
  // 显示更新后的变化。
  return idb.get(id);
}).then((contact) {
  print(contact);
  // 更新后我们将删除该联系人。
  return idb.delete(id);
}).then((_) {
  // 获取不存在的键将返回 NULL
  return idb.get(id);
}).then((contact) => print(contact));
}
```

我们导入了位于`contacts.dart`文件中的`idbContacts`类。实例化`IdbContacts`类后，向浏览器数据库添加了一个新联系人。当`add`方法完成任务后，将会获取到新添加联系人的新 ID。利用这个 ID，我们可以通过`get`方法获取其信息。

我们通过传递 ID 和一个包含需要更新信息的映射表，更新了浏览器 IndexedDb 数据库中的联系人信息。最后，使用`delete`方法删除了该联系人。运行此代码后，您将在输出视图窗口中看到以下消息。

```
c_14180566623240908087689
{fname: Moises}
updated
{fname: Moisés, lname: Belchín}
null
```

现在让我们看看如何添加多个联系人，在浏览器中查看它们，并使用`list`和`search`方法列出所有联系人或查找其中一个联系人。

```dart
import 'dart:async';
import 'package:chapter_23_sample/contacts.dart';

void main() {
  var idb = new IdbContacts();
  // 清理数据库并添加联系人到数据库，用于列出和搜索。
  Future.wait([
    idb.dropDB(),
    idb.add({
      'fname': 'Moises',
      'lname': 'Belchin',
      'address': 'paseo del prado, 28',
      'zip': '28014',
      'city': 'Madrid',
      'country': 'Spain'
    }),
    idb.add({
      'fname': 'Patricia',
      'lname': 'Juberias',
      'address': 'Paseo de la Castellana, 145',
      'zip': '28046',
      'city': 'Madrid',
      'country': 'Spain'
    }),
    idb.add({
      'fname': 'Peter',
      'lname': 'Smith',
      'address': 'Cyphress avenue',
      'zip': '11217',
      'city': 'Brooklyn',
      'country': 'EEUU'
    }),
  ]).then((_) {
    // 列出所有记录
    idb.list().then((results) {
      results.forEach((k, v) {
        print('$k :: ${v['fname']}');
      });
    });
  });
}
```

如果您运行此代码，您将在输出视图窗口中看到以下消息。

```
c_14180569406757565057583 :: Moises
c_14180569406785295107053 :: Patricia
c_14180569406785694021442 :: Peter
```

现在我们将向您展示如何在 Chromium 浏览器中查看这些新联系人。打开 Chromium 上的开发者工具，进入 Resources 选项卡。在右侧窗格中，您可以看到 Chromium 支持的不同存储类型。进入`IndexedDB` ➤ `idbContacts` ➤ `contacts`。在这里，您可以看到我们添加到 IndexedDb 的新联系人。

![A978-1-4842-0556-3_23_Fig1_HTML.jpg](img/A978-1-4842-0556-3_23_Fig1_HTML.jpg)

图 23-1. 通过 Chromium 开发者工具查看 IndexedDb 中的新联系人

让我们看看如何使用`idbContacts search`方法在 IndexedDb 数据库中查找联系人。

```dart
import 'dart:async';
import 'package:chapter_23_sample/contacts.dart';

void main() {
  var idb = new IdbContacts();
  // 清理数据库并添加联系人到数据库，用于列出和搜索。
  Future.wait([
    idb.dropDB(),
    idb.add({
      'fname': 'Moises',
      'lname': 'Belchin',
      'address': 'paseo del prado, 28',
      'zip': '28014',
      'city': 'Madrid',
      'country': 'Spain'
    }),
    idbC.add({
      'fname': 'Patricia',
      'lname': 'Juberias',
      'address': 'Paseo de la Castellana, 145',
      'zip': '28046',
      'city': 'Madrid',
      'country': 'Spain'
    }),
    idbC.add({
      'fname': 'Peter',
      'lname': 'Smith',
      'address': 'Cyphress avenue',
      'zip': '11217',
      'city': 'Brooklyn',
      'country': 'EEUU'
    }),
  ]).then((_) {
    // 全文本搜索
    var term1 = 'cyphress';
    idb.search(term1).then((regs) {
      print('搜索：$term1');
      if(regs.length <= 0) {
        print('未找到匹配项');
      } else {
        print('找到 ${regs.length} 条记录'); // Found 1 reg(s)
        regs.forEach((k,v) {
          print('$k :: ${v['fname']}');
        });
      }
    });
    var term2 = 'Spain';
    idb.search(term2).then((regs) {
      print('搜索：$term2');
      if(regs.length <= 0) {
        print('未找到匹配项');
      } else {
        print('找到 ${regs.length} 条记录'); // Found 2 reg(s)
        regs.forEach((k,v) {
          print('$k :: ${v['fname']}');
        });
      }
    });
  });
}
```

在 Dart 编辑器上运行此代码示例后，您将看到类似下面的内容。

```
搜索：cyphress
找到 1 条记录
c_14180570189567842745959 :: Peter
搜索：Spain
找到 2 条记录
c_14180570189524856050621 :: Moises
c_14180570189566459398852 :: Patricia
```

最后，我们将向您展示如何使用`map`方法，通过`google_maps`库从谷歌地图获取地图，并将其显示在 HTML 网页上。您必须向`chapter_23_sample.html`文件添加一个 script 标签。替换位于`<body>`和`</body>`之间的这些标签。

```html
<script async type="application/dart" src="chapter_23_sample.dart"></script>
<script async src="packages/browser/dart.js"></script>
```

替换为这些标签：

```html
<script async type="application/dart" src="chapter_23_sample.dart"></script>
<script src="http://maps.googleapis.com/maps/api/js?sensor=false"></script>
<script async src="packages/browser/dart.js"></script>
```

请注意，您需要从您自己的 `indexdb` 中选择一个键。

```dart
import 'package:chapter_23_sample/contacts.dart';

void main() {
  var idb = new IdbContacts();
  idb.get('c_14180572994103464119734').then((contact) {
    var address = """${contact['address']}, ${contact['zip']},
${contact['city']}, ${contact['country']}""";
    idb.map(address, '#sample_container_id');
  });
}
```

如果在 Dart 编辑器上运行此代码，几秒钟后您将看到该联系人位置的地图。

![A978-1-4842-0556-3_23_Fig2_HTML.jpg](img/A978-1-4842-0556-3_23_Fig2_HTML.jpg)

图 23-2. 为指定联系人的地址位置加载谷歌地图

#### 总结

在本章中，我们学习了：

*   什么是异步编程
*   什么是`Future`和`Stream`类
*   如何使用`Future`对象
*   如何使用`Stream`对象
*   如何在 Dart 中使用 `Future` API 构造函数或 `Completers` 创建自己的异步函数。
*   如何结合抽象类、库、包以及你自己的异步函数来开发一个应用程序，用于管理存储在 `IndexedDb` 中的联系人信息。

### 24. 高级语法摘要

当你学习一门新的编程语言时，有一份速查表来快速查看主要指令和语法是非常有用的。以下是我们迄今为止学过的语法总结。



#### 异常与错误

表 24-1 列出了异常管理速查表及一些使用示例。在表 24-2 和 24-3 中，你可以看到 Dart 支持的 `Exception`（异常）和 `Error`（错误）类型。

**表 24-1. 异常管理速查表**

| 异常管理 | |
| --- | --- |
| `throw` | 用于抛出异常 |
| `try {}, on {}, catch {}` | 用于捕获异常 |
| `finally {}` | 无论是否发生异常，始终执行的代码片段 |

让我们看一些异常管理的示例。下面展示了如何抛出异常或错误：

```dart
throw new Exception('密码错误!!');
```

```dart
throw new TypeError();
```

使用 `try-on-catch` 来捕获并处理异常。

```dart
try {
  login();
} on PasswordEmptyException { // 捕获特定异常。
  reLogin();
} on Exception catch (e) {     // 捕获任何类型的异常。
  print('这里发生了什么？');
} catch (e) {                  // 捕获其他一切可能发生的异常。
  print('出错了。我不知道发生了什么！');
}
```

使用 `finally` 在 `try-catch` 块末尾执行代码。

```dart
var myresult;
try {
  // 我尝试访问系统。
  myresult = login();
} on Exception catch(e) {
  // 系统中发生错误。
  myresult = '你没有说出魔法词！';
} finally {
  // 向用户显示结果。
  print(myresult);
}
```

**表 24-2. 异常类型速查表**

| 异常类型 | |
| --- | --- |
| `Exception` | 表示系统失败的抽象类。你必须继承此类才能创建自己的异常。 |
| `FormatException` | 当字符串或其他值格式不正确时产生的格式错误。 |
| `IntegerDivisionByZeroException` | 除以零时引发的异常。 |

**表 24-3. 错误类型速查表**

| 错误类型 | |
| --- | --- |
| `AssertionError` | 断言语句失败。 |
| `TypeError` | 类型断言语句失败。 |
| `CastError` | 将值从一种类型转换为另一种类型失败。 |
| `NullThrownError` | 当抛出空值时。 |
| `ArgumentError` | 函数参数中发生错误。 |
| `RangeError` | 尝试访问超出对象索引范围的索引。 |
| `FallThroughError` | 到达 switch case 的末尾。 |
| `AbstractClassInstantiationError` | 尝试实例化抽象类。 |
| `NoSuchMethodError` | 尝试访问对象上不存在的方法。 |
| `UnsupportedError` | 对象不允许的操作。 |
| `UnimplementedError` | 对象中未实现的方法。 |
| `StateError` | 对象当前状态不允许的操作。 |
| `ConcurrentModificationError` | 在迭代期间修改了集合。 |
| `OutOfMemoryError` | 内存不足。 |
| `StackOverflowError` | 栈溢出。 |
| `CyclicInitializationError` | 无法初始化延迟初始化的变量。 |

#### 类

在表 24-4 和 24-5 中，你可以看到关于类与继承、接口、抽象类、混入、泛型和类型定义的的基本语法。

**表 24-4. 类速查表**

| 类 | |
| --- | --- |
| `class ClassName {}` | 创建一个类。 |
| `var obj = new classConstructor();` | 实例化一个类。 |
| `.method()` `.instance_variable` | 访问其实例或静态变量或方法 |
| `this.method()` `this.variable` | 自引用 |
| `const ClassName {}` | 常量类 |
| `_variableName` | 私有变量 |
| `< + \| [ ] > / [ ] = <= ~/ & ~ >= ^ * << == - % >>` | 可在类定义中重写的运算符。`class GPS {` `num latitude;` `num longitude;` `GPS(this.latitude, this.longitude);` `GPS operator + (GPS g);` `GPS operator - (GPS g);` } |

**表 24-5. 继承速查表**

| 继承 | |
| --- | --- |
| `class subClass extends parentClass` | 创建子类 |
| `super` | 引用父类 |
| 静态变量和方法 | |
| `static method() {} static variable = value;` | 创建静态方法或变量 |
| 接口 | |
| `class NewClass implements classA, classB, classC {}` | 定义一个实现另一个或多个类的类。 |
| 抽象类 | |
| `abstract class myAbsClass {}` | 定义抽象类 |
| 混入 | |
| `abstract class myMixin {}` | 类必须继承自 Object 类；没有声明的构造函数；没有对 super 的调用。你可以使用 mixins 为你的类添加更多功能，而无需通过 `with` 关键字继承。`class MyClass extends Object with myMixin {}` |
| 泛型 | |
| `<..>` | 表示列表、映射或你自己类的内容是泛型的。它适用于任何泛型值，例如 num、string 等。 |
| 类型定义 | |
| `typedef DataType FunctionName();` | 指示该函数应返回的数据类型结果。 |

表 24-6 列出了处理库的所有基本语法。

**表 24-6. 库速查表**

| 库 | |
| --- | --- |
| `library LibName` | 定义一个库 |
| `import 'LibName.dart'` | 导入一个库 |
| `import 'dart:LibName'` | 导入 Dart 原生库 |
| `import 'package:LibName.dart'` `import 'package:path/LibName.dart'` | 导入一个包 |
| `import 'LibName' as Prefix`（例如 `import 'dart:math' as Math`） | 带前缀导入一个库 |
| `import 'LibName' show partToShow` | 仅导入库的一部分 |
| `import 'LibName' hide partToHide` | 导入除 partToHide 之外的所有名称 |
| `library LibName; part 'file1.dart'; part 'file2.dart';` `file1.dart: part of LibName;` `file2.dart: part of LibName;` | 创建包含多个文件的库。在 `file1.dart` 和 `file2.dart` 中，你必须使用 `part of` 关键字指明这些文件是库 `LibName` 的一部分。 |
| `export LibName` | 导出一个库 |
| `export LibName show partToExport` | 仅导出库的一部分 |

在表 24-7 中，你可以看到用于处理 Future 和 Stream 的基本方法。

**表 24-7. Future 和 Stream 速查表**

| FUTURE | |
| --- | --- |
| `Future fut = new Future(myFunction)` | 创建一个 Future，其中包含通过 run 异步调用你的函数的结果。 |
| `Future.then()` | 获取异步函数的结果 |
| `Future.catchError()` | 获取异步函数的错误 |
| `Future.whenComplete()` | 当异步函数完成时获取值 |
| `Future.timeout(Duration, onTimeout: () {})` | 检测异步函数消耗的过量时间并执行给定函数。 |
| `new Future.delayed(Duration duration, myFunction)` | 创建一个 Future，在延迟后运行你的函数。 |
| `new Future.value("my_values")` | 一个 Future，其值在下一个事件循环迭代中可用。 |
| `Future.wait([myFuture1, myFuture2]);` | 等待所有给定的 Future 完成并收集它们的值。 |
| 流 | |
| `Stream.listen(onData, onError, onDone, cancelOnError)` | 订阅流事件 |

