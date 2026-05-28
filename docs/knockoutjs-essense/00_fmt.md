# 零、序言

在构建用户界面时，最难解决的问题之一是同步开发人员在后台、代码中管理的数据以及显示给用户的数据。开发人员采取的第一步是分离表示和逻辑。这种分离使开发人员能够更好地分别管理双方。但这两层之间的沟通仍然很困难。这是因为 JavaScript 被认为是一种不重要的语言，我们过去只是为了验证而使用它。然后 `jQuery` 给了我们一个关于这种语言有多强大的线索。但数据仍然是在服务器中管理的，我们只是显示静态演示。这使得用户体验很差，速度也很慢。

在过去的几年里，一种新的建筑模式出现了。它被称为 `MVVM` 模式。使用这种模式的库和框架使开发人员能够轻松地同步视图和数据。其中一个库是 `Knockout`，使用 `Knockout` 的框架名为 `Durandal`。

`Knockout` 是一个快速且跨浏览器兼容的库，可帮助我们开发具有更好用户体验的客户端应用。

开发人员不需要再担心数据同步。`Knockout` 将我们的代码绑定到 `HTML` 元素，实时向用户显示代码的状态。

这种动态绑定使我们忘记了编码同步，我们可以将精力集中在编码应用的重要特性上。

如今，前端开发人员必须管理这些类型的框架。在本书中，您将学习 `Knockout` 和 `Durandal` 的基础知识，我们将深入了解 `JavaScript` 的最佳设计实践和模式。

如果您想改善应用的用户体验，并创建完全可操作的前端应用，那么 `Knockout` 和 `Durandal` 应该是您的选择。

# 这本书涵盖的内容

[第一章](01.html "Chapter 1. Refreshing the UI Automatically with KnockoutJS") `用 KnockoutJS 自动刷新 UI`，教你如何使用 `Knockout` 库。您将创建可观察对象，并使模板对更改作出反应。

[第 2 章](02.html "Chapter 2. KnockoutJS Templates") `KnockoutJS 模板` 展示了如何创建模板来减少 `HTML` 代码。模板将帮助您保持设计的可维护性，并且可以根据您的数据进行调整。

[第 3 章](03.html "Chapter 3. Custom Bindings and Components") `自定义绑定和组件` 展示了如何扩展敲除库，使您的代码更易于维护和移植。

[第 4 章](04.html "Chapter 4. Managing KnockoutJS Events") `管理 KnockoutJS 事件`，教您如何使用 `jQuery` 事件与独立模块和库进行通信。事件将帮助您在不同组件或模块之间发送消息。

[第 5 章](05.html "Chapter 5. Getting Data from the Server") `从服务器获取数据`，展示了如何使用 `jQuery AJAX` 调用从客户端与服务器通信。您还将学习如何使用模拟技术在没有服务器支持的情况下开发客户端。

[第 6 章](06.html "Chapter 6. The Module Pattern – RequireJS") `模块模式–RequireJS` 教您如何使用模块模式和 `AMD` 模式编写格式良好的模块，以管理库之间的依赖关系。

[第 7 章](07.html "Chapter 7. Durandal – The KnockoutJS Framework") `Durandal–KnockoutJS 框架`，教您如何使用最佳 `Knockout` 框架。您将了解框架的每个部分，从而能够用更少的代码生成大型应用。

[第 8 章](08.html "Chapter 8. Developing Web Applications with Durandal – The Cart Project") `使用 Durandal 开发 Web 应用–Cart 项目`，将本书中构建的应用迁移到 `Durandal`。你将用几行代码开发同一个应用，并能够添加新功能。

# 这本书你需要什么

以下是不同阶段所需的软件应用列表：

*   首先：
    *   `Twitter 引导程序 3.2.0`
    *   `jQuery 2.2.1`
    *   `淘汰赛 JS3.2.0`

*   要管理高级模板，请执行以下操作：
    *   `敲除外部模板引擎 2.0.5`

*   从浏览器执行 `AJAX` 调用的服务器：
    *   `Mongoose 服务器 5.5`

*   要模拟数据和服务器调用，请执行以下操作：
    *   `Mockjax 1.6.1`
    *   `MockJSON`

*   要验证数据，请执行以下操作：
    *   `淘汰验证 2.0.0`

*   要使用浏览器进行调试，请执行以下操作：
    *   `Chrome 淘汰调试器扩展`

*   要管理文件依赖项，请执行以下操作：
    *   `安魂曲`
    *   `需要文本插件`
    *   `击倒和帮助`

*   `KnockoutJS` 框架：
    *   `Durandal 2.1.0 入门套件`

*   其他：
    *   `iCheck 插件 1.0.2`

# 这本书是给谁的

如果您是一名 `JavaScript` 开发人员，一直在使用诸如 `jQuery`、`MooTools` 或 `Scriptaculous` 之类的 `DOM` 操纵库，并且希望通过一个简单、轻量级、文档丰富的库在现代 `JavaScript` 开发中更进一步，那么这项技术和这本书适合您。

学习 `Knockout` 将是构建响应用户交互的 `JavaScript` 应用的下一步。

# 公约

在本书中，您将发现许多文本样式可以区分不同类型的信息。下面是这些风格的一些例子，并解释了它们的含义。

文本中的代码字、数据库表名、文件夹名、文件名、文件扩展名、路径名、虚拟 `URL`、用户输入和 `Twitter` 句柄如下所示：“例如，`background-color` 将抛出错误，因此您应该编写 `'background-color'`”

代码块设置如下：

```js
var cart = ko.observableArray([]);
var showCartDetails = function () {
  if (cart().length > 0) {
    $("#cartContainer").removeClass("hidden");
  }
};
```

```js
[default]
exten => s,1,Dial(Zap/1|30)
exten => s,2,Voicemail(u100)
exten => s,102,Voicemail(b100)
exten => i,1,Voicemail(s0)
```

```html
<button class="btn btn-primary btn-sm" data-bind="click: showCartDetails, enable: cart().length  > 0">
  Show Cart Details
</button>

<button class="btn btn-primary btn-sm" data-bind="click: showCartDetails, disable: cart().length  < 1">
  Show Cart Details
</button>
```

任何命令行输入或输出的编写方式如下：

```bash
# cp /usr/src/asterisk-addons/configs/cdr_mysql.conf.sample
 /etc/asterisk/cdr_mysql.conf
```

**新术语**和**重要词语**以粗体显示。您在屏幕上看到的文字（例如，在菜单或对话框中）出现在文本中，如下所示：“一旦我们点击 **确认订单** 按钮，订单应显示给我们，以便我们查看并确认我们是否同意。”

## 注

警告或重要注释显示在这样的框中。

## 提示

提示和技巧如下所示。

# 读者反馈

我们欢迎读者的反馈。让我们知道你对这本书的看法你喜欢还是不喜欢。读者反馈对我们来说很重要，因为它可以帮助我们开发出您将真正从中获得最大收益的标题。

要向我们发送总体反馈，只需发送电子邮件 `<[feedback@packtpub.com](mailto:feedback@packtpub.com)>`，并在邮件主题中提及该书的标题。

如果您对某个主题有专业知识，并且您有兴趣撰写或贡献一本书，请参阅我们的作者指南 [www.packtpub.com/authors](http://www.packtpub.com/authors)。

# 客户支持

既然您是一本 `Packt` 图书的骄傲拥有者，我们有很多东西可以帮助您从购买中获得最大收益。

## 下载示例代码

# 下载与支持

您可以从您的账户[下载示例代码文件](http://www.packtpub.com) 对于您购买的所有 Packt 出版书籍。如果您在其他地方购买了本书，您可以访问[http://www.packtpub.com/support](http://www.packtpub.com/support) 并注册，将文件直接通过电子邮件发送给您。

## 勘误表

虽然我们已尽一切努力确保内容的准确性，但错误确实会发生。如果您在我们的一本书中发现错误，可能是文本或代码中的错误，如果您能向我们报告，我们将不胜感激。通过这样做，您可以使其他读者免于沮丧，并帮助我们改进本书的后续版本。如果您发现任何错误，请访问[进行报告](http://www.packtpub.com/submit-errata) ，选择您的书籍，点击`勘误表`、`提交`、`表单`链接，输入您勘误表的详细信息。一旦您的勘误表得到验证，您的提交将被接受，勘误表将上载到我们的网站或添加到该标题勘误表部分下的任何现有勘误表列表中。

要查看之前提交的勘误表，请转至[https://www.packtpub.com/books/content/support](https://www.packtpub.com/books/content/support) 并在搜索字段中输入图书名称。所需信息将出现在`勘误表`部分下。

## 盗版

在互联网上盗版版权材料是所有媒体都面临的一个持续问题。在 Packt，我们非常重视版权和许可证的保护。如果您在互联网上发现任何形式的非法复制品，请立即向我们提供地址或网站名称，以便我们采取补救措施。

请致电`<copyright@packtpub.com>`与我们联系，并提供可疑盗版材料的链接。

我们感谢您在保护我们的作者方面提供的帮助以及我们为您带来有价值内容的能力。

## 问题

如果您对本书的任何方面有任何问题，可以通过`<questions@packtpub.com>`与我们联系，我们将尽力解决该问题。