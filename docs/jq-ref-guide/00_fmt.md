# 零、序言

jQuery 是一个功能强大但易于使用的 JavaScript 库，可帮助 web 开发人员和设计人员向其网站添加动态、交互式元素，消除浏览器不一致，并大大缩短开发时间。在《jQuery 参考指南》中，您可以以一种彻底的、可访问的格式研究该库的功能。

本书提供了每个 jQuery 方法、函数和选择器的有序菜单。这些条目伴随着详细的描述和有用的方法，它们将帮助您充分利用 jQuery，避免与 JavaScript 和其他客户端语言相关的陷阱。如果您仍然渴望得到更多，本书将向您展示如何使用 jQuery 优雅的插件体系结构编写自己的扩展。

您将发现 jQuery 提供的未开发的可能性，并在反复阅读本指南时磨练您的技能。

本书中的示例演示可在以下网址获得：[http:\\book.learningjquery.com](http://http:\\book.learningjquery.com)。

# 这本书涵盖的内容

在[第 1 章](01.html "Chapter 1. Anatomy of a jQuery Script")中，我们将首先剖析一个正在工作的 jQuery 示例。本脚本将作为本书的路线图，指导您阅读包含关于特定 jQuery 功能的更多信息的章节。

本书的核心是一组参考章节，允许您快速查找任何 jQuery 方法的详细信息。[第 2 章](02.html "Chapter 2. Selector Expressions")列出了用于查找页面元素的所有可用选择器。

[第 3 章](03.html "Chapter 3. DOM Traversal Methods")在前一章的基础上，建立了一个查找页面元素的 jQuery 方法目录。

[第 4 章](04.html "Chapter 4. DOM Manipulation Methods")描述了检查和修改页面 HTML 结构的每个机会。

[第 5 章](05.html "Chapter 5. Event Methods")详细介绍了 jQuery 可以触发和响应的每个事件。

[第 6 章](06.html "Chapter 6. Effect Methods")定义了 jQuery 内置动画的范围，以及可用于构建自己动画的工具包。

[第 7 章](07.html "Chapter 7. AJAX Methods")列出了 jQuery 在不刷新页面的情况下启动和响应服务器通信的方式。

[第 8 章](08.html "Chapter 8. Miscellaneous Methods")介绍了 jQuery 库的剩余功能，这些功能不适合其他类别。

在最后三章中，您将深入了解 jQuery 提供的扩展机制。[第 9 章](09.html "Chapter 9. Plug-In API")展示了使用插件增强 jQuery 已经强大的功能的四种主要方法。

[第 10 章](10.html "Chapter 10. Dimensions Plug-In")将引导您了解流行维度插件中提供的先进测量工具。

[第 11 章](11.html "Chapter 11. Form Plug-In")允许您将 AJAX 技术和 HTML 表单结合在一起，表单插件使这一过程变得简单。

[附录 A](12.html "Appendix A. Online Resources")提供了一些与 jQuery、JavaScript 和 web 开发相关的内容丰富的网站。

[附录 B](13.html "Appendix B. Development Tools")推荐了许多有用的第三方程序和实用程序，用于在您的个人开发环境中编辑和调试 jQuery 代码。

# 这本书是给谁的？

这本书是为那些想要为他们的设计创建交互元素的网页设计师，以及那些想要为他们的网页应用创建最佳用户界面的开发者而写的。

读者将需要 HTML 和 CSS 的基础知识，并且应该熟悉 JavaScript 的语法。不需要了解 jQuery，也不需要有使用任何其他 JavaScript 库的经验。

# 公约

在这本书中，你会发现许多不同类型的文本可以区分不同类型的信息。下面是这些风格的一些例子，并解释了它们的含义。

代码有三种样式。文本中的暗语如下所示：“综合起来，`$()`和`.addClass()`足以实现我们改变诗歌文本外观的目标。”

代码块的设置如下所示：

```js
$(document).ready(function() {
  $('span:contains(language)').addClass('emphasized');
});
```

当我们希望提请您注意代码块的特定部分时，相关行或项目将以粗体显示：

```js
$(document).ready(function() {
 $('a[@href$=".pdf"]').addClass('pdflink');
});
```

**新术语**和**重要词语**以粗体字体引入。例如，您在屏幕上、菜单或对话框中看到的文字会出现在我们的文本中，如下所示：“下一步是通过单击**All**按钮来运行这些测试”。

### 注

重要注释显示在这样的框中。

### 提示

提示和技巧如下所示。

## 读者反馈

我们欢迎读者的反馈。让我们知道你对这本书的看法，你喜欢什么或可能不喜欢什么。读者反馈对于我们开发您真正从中获益最多的标题非常重要。

要向我们发送一般反馈，只需发送电子邮件至`<[feedback@packtpub.com](mailto:feedback@packtpub.com)>`，确保在邮件主题中提及书名。

如果您需要并希望看到我们出版一本书，请在[www.packtpub.com](http://www.packtpub.com)或电子邮件`<[suggest@packtpub.com](mailto:suggest@packtpub.com)>`上的**建议书名**表格中向我们发送注释。

如果您对某个主题有专业知识，并且您有兴趣撰写或贡献一本书，请参阅我们的作者指南，网址为[www.packtpub.com/authors](http://www.packtpub.com/authors)。

## 客户支持

既然您是一本 Packt 图书的骄傲拥有者，我们有很多东西可以帮助您从购买中获得最大收益。

### 下载本书的示例代码

访问[http://www.packtpub.com/support](http://www.packtpub.com/support) ，并从标题列表中选择本书，以下载本书的任何示例代码或额外资源。然后将显示可供下载的文件。

可下载的文件包含如何使用它们的说明。

### 勘误表

虽然我们已尽一切努力确保内容的准确性，但错误确实会发生。如果您在我们的一本书中发现错误，可能是文本或代码中的错误，如果您能向我们报告，我们将不胜感激。通过这样做，你可以使其他读者免于沮丧，并有助于改进本书的后续版本。如果您发现任何勘误表，请访问[进行报告 http://www.packtpub.com/support](http://www.packtpub.com/support) ，选择您的书籍，点击**提交勘误表**链接，输入勘误表的详细信息。一旦您的勘误表得到验证，您的提交将被接受，并且勘误表将添加到现有勘误表列表中。通过从[中选择您的标题，可以查看现有勘误表 http://www.packtpub.com/support](http://www.packtpub.com/support) 。

### 问题

如果您对本书的某些方面有问题，可以通过`<[questions@packtpub.com](mailto:questions@packtpub.com)>`联系我们，我们将尽力解决。