# 零、前言

我从 2007 年开始使用 jQuery，现在仍在使用它。诚然，从现在到那时发生了很多事情：新的 JavaScript 库、跨浏览器的更高一致性以及 JavaScript 本身的增强。10 年来没有改变的一件事是 jQuery 的表现力和简洁性。即使有了今天所有的新热点，jQuery 仍然是快速高效完成工作的首选工具。

这本书有着悠久的历史，在第五版中仍然完好无损。这是一本成功的书，因为它直截了当，容易理解。我已经尽了最大的努力来保存这本书中行之有效的东西。我的目标是在当前的 web 开发环境中使学习 jQuery 现代化。

## 这本书涵盖的内容

[第 1 章](01.html#J2B80-fd25fd954efc4043b43c8b05f3cc53ef)、*入门*让您的脚沾满了 jQuery JavaScript 库。本章首先介绍 jQuery 以及它可以为您做些什么。然后，它将引导您完成下载和设置库以及编写第一个脚本的过程。

[第 2 章](02.html#164MG0-fd25fd954efc4043b43c8b05f3cc53ef)*选择元素*，教您如何使用 jQuery 的选择器表达式和 DOM 遍历方法在页面上查找元素，无论它们位于何处。您将使用 jQuery 将样式应用于一组不同的页面元素，有时采用纯 CSS 无法实现的方式。

[第 3 章](03.html#1P71O0-fd25fd954efc4043b43c8b05f3cc53ef)*处理事件*引导您了解 jQuery 的事件处理机制，在浏览器事件发生时触发行为。您将看到 jQuery 如何轻松地将事件悄悄地附加到元素，甚至在页面完成加载之前。此外，您还将获得更深入主题的概述，如事件冒泡、委派和名称空间。

[第 4 章](04.html#2KS220-fd25fd954efc4043b43c8b05f3cc53ef)*样式和动画*向您介绍了 jQuery 的动画技术，以及如何隐藏、显示和移动页面元素，这些元素的效果既有用又美观。

[第 5 章](05.html#3BOFI0-fd25fd954efc4043b43c8b05f3cc53ef)*操作 DOM*，教您如何在命令上更改页面。本章还将教您如何改变 HTML 文档的结构以及动态添加内容。

[第 6 章](06.html#40NRU0-fd25fd954efc4043b43c8b05f3cc53ef)*使用 Ajax*发送数据，引导您了解 jQuery 在不使用笨拙的页面刷新的情况下轻松访问服务器端功能的多种方式。掌握了库的基本组件之后，您将准备好探索库如何扩展以满足您的需求。

[第 7 章](07.html#4KONO0-fd25fd954efc4043b43c8b05f3cc53ef)*使用插件*向您展示如何查找、安装和使用插件，包括强大的 jQuery UI 和 jQuery 移动插件库。

[第 8 章](08.html#5FF7G0-fd25fd954efc4043b43c8b05f3cc53ef)*开发插件*，教您如何利用 jQuery 令人印象深刻的扩展能力从头开发自己的插件。您将创建自己的实用程序函数，添加 jQuery 对象方法，并发现 jQuery UI 小部件工厂。接下来，您将再次浏览 jQuery 的构建块，学习更高级的技术。

[第 9 章](09.html#688M40-fd25fd954efc4043b43c8b05f3cc53ef)、*高级选择器和遍历*完善了您对选择器和遍历的了解，获得了优化选择器性能、操作 DOM 元素堆栈以及编写扩展选择和遍历功能的插件的能力。

[第 10 章](10.html#6S9HU0-fd25fd954efc4043b43c8b05f3cc53ef)*高级事件*进一步深入研究了委托和节流等技术，这些技术可以极大地提高事件处理性能。您还将创建自定义和特殊事件，为 jQuery 库添加更多功能。

[第 11 章](11.html#7DES20-fd25fd954efc4043b43c8b05f3cc53ef)*高级效果*向您展示了如何微调 jQuery 的视觉效果，这些效果可以通过制作自定义的轻松功能和对动画的每个步骤做出反应来提供。您将获得在动画发生时操纵动画并使用自定义队列安排动作的能力。

[第 12 章](12.html#7SN520-fd25fd954efc4043b43c8b05f3cc53ef)*高级 DOM 操作*为您提供了更多的实践，通过将任意数据附加到元素等技术修改 DOM。您还将学习如何扩展 jQuery 处理元素上 CSS 属性的方式。

[第 13 章](13.html#8JJII0-fd25fd954efc4043b43c8b05f3cc53ef)*高级 Ajax*帮助您更好地理解 Ajax 事务，包括用于处理稍后可能可用数据的 jQuery 延迟对象系统。

[附录 A](14.html#91TB00-fd25fd954efc4043b43c8b05f3cc53ef)*使用 QUnit*测试 JavaScript，向您介绍用于 JavaScript 程序单元测试的 QUnit 库。对于开发和维护高度复杂的 web 应用程序，此库将是对工具包的一个很好的补充。

[附录 B](15.html#9BEGK0-fd25fd954efc4043b43c8b05f3cc53ef)*快速参考*简要介绍了整个 jQuery 库，包括它的每一个方法和选择器表达式。它易于扫描的格式非常适合您知道要做什么，但不确定正确的方法名称或选择器的情况。

## 这本书你需要什么

为了运行本书中演示的示例代码，您需要一个现代的 web 浏览器，如 Google Chrome、Mozilla Firefox、Apple Safari 或 Microsoft Edge。

要使用示例进行实验并进行章节结束练习，您还需要以下内容：

*   基本文本编辑器

*   浏览器的 Web 开发工具，如 Chrome 开发者工具或 Firebug（如[第一章](01.html#J2B80-fd25fd954efc4043b43c8b05f3cc53ef)*入门*中*使用开发工具*一节所述）

*   每个章节的完整代码包，包括 jQuery 库的副本（参见*下载示例代码*部分）

此外，要运行[第 6 章](06.html#40NRU0-fd25fd954efc4043b43c8b05f3cc53ef)中的一些 Ajax 示例，*使用 Ajax*及更高版本发送数据，您需要 Node.js。

## 这本书是给谁的

本书是客户端 JavaScript 开发人员的理想选择。虽然基本的 JavaScript 编程知识是必要的，但您不需要有任何 jQuery 的经验。

## 习俗

在本书中，您将发现许多文本样式可以区分不同类型的信息。下面是这些风格的一些例子，并解释了它们的含义。

文本中的代码字、数据库表名、文件夹名、文件名、文件扩展名、路径名、虚拟 URL、用户输入和 Twitter 句柄如下所示：“当我们指示 jQuery 查找类`collapsible`中的所有元素并隐藏它们时，不需要遍历每个返回的元素。”

代码块设置如下：

```css
body { 
  background-color: #fff; 
  color: #000; 
  font-family: Helvetica, Arial, sans-serif; 
}
h1, h2, h3 { 
  margin-bottom: .2em; 
}
.poem { 
  margin: 0 2em; 
} 
.highlight { 
  background-color: #ccc; 
  border: 1px solid #888; 
  font-style: italic; 
  margin: 0.5em 0; 
  padding: 0.5em; 
} 
```

**新术语**和**重要词语**以粗体显示。您在屏幕上看到的单词（例如，在菜单或对话框中）会出现在文本中，如下所示：“源选项卡允许我们查看页面上所有加载脚本的内容。”

Warnings or important notes appear in a box like this. Tips and tricks appear like this.

## 读者反馈

我们欢迎读者的反馈。让我们知道你对这本书的看法你喜欢还是不喜欢。读者反馈对我们来说很重要，因为它可以帮助我们开发出您将真正从中获得最大收益的标题。

要向我们发送总体反馈，只需发送电子邮件`feedback@packtpub.com`，并在邮件主题中提及该书的标题。

如果您对某个主题有专业知识，并且您有兴趣撰写或贡献一本书，请参阅我们的作者指南[www.packtpub.com/authors](http://www.packtpub.com/authors)。

## 客户支持

既然您是一本 Packt 图书的骄傲拥有者，我们有很多东西可以帮助您从购买中获得最大收益。

## 下载示例代码

您可以从您的帐户[下载本书的示例代码文件](http://www.packtpub.com)。如果您在其他地方购买了本书，您可以访问[http://www.packtpub.com/support](http://www.packtpub.com/support)并注册，将文件直接通过电子邮件发送给您。

您可以通过以下步骤下载代码文件：

1.  使用您的电子邮件地址和密码登录或注册我们的网站。
2.  将鼠标指针悬停在顶部的“支持”选项卡上。
3.  点击代码下载和勘误表。
4.  在搜索框中输入图书的名称。
5.  选择要下载代码文件的书籍。
6.  从您购买本书的下拉菜单中选择。
7.  点击代码下载。

下载文件后，请确保使用以下最新版本解压或解压缩文件夹：

*   WinRAR/7-Zip for Windows
*   适用于 Mac 的 Zipeg/iZip/UnRarX
*   适用于 Linux 的 7-Zip/PeaZip

该书的代码包也托管在 GitHub 上的[https://github.com/PacktPublishing/Learning-jQuery-3](https://github.com/PacktPublishing/Learning-jQuery-3)。我们在[https://github.com/PacktPublishing/](https://github.com/PacktPublishing/)上还提供了丰富的书籍和视频目录中的其他代码包。看看他们！

## 勘误表

虽然我们已尽一切努力确保内容的准确性，但错误确实会发生。如果您在我们的一本书中发现错误，可能是文本或代码中的错误，如果您能向我们报告，我们将不胜感激。通过这样做，您可以使其他读者免于沮丧，并帮助我们改进本书的后续版本。如果您发现任何错误，请访问[http://www.packtpub.com/submit-errata](http://www.packtpub.com/submit-errata)进行报告，选择您的书籍，点击勘误表提交表单链接，然后输入勘误表的详细信息。一旦您的勘误表得到验证，您的提交将被接受，勘误表将上载到我们的网站或添加到该标题勘误表部分下的任何现有勘误表列表中。

要查看之前提交的勘误表，请转至[https://www.packtpub.com/books/content/support](https://www.packtpub.com/books/content/support)并在搜索字段中输入图书名称。所需信息将出现在勘误表部分下。

## 盗版行为

在互联网上盗版版权材料是所有媒体都面临的一个持续问题。在 Packt，我们非常重视版权和许可证的保护。如果您在互联网上发现任何形式的非法复制品，请立即向我们提供地址或网站名称，以便我们采取补救措施。

请致电`copyright@packtpub.com`与我们联系，并提供可疑盗版材料的链接。

我们感谢您在保护我们的作者方面提供的帮助以及我们为您带来有价值内容的能力。

## 问题

如果您对本书的任何方面有任何问题，可以通过`questions@packtpub.com`与我们联系，我们将尽力解决该问题。