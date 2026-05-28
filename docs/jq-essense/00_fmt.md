# 零、序言

*jQuery Essentials*帮助您掌握有史以来最流行的开源库的核心功能。首先，您将了解 jQuery 最基本的部分：选择器和过滤器。通过选择器，您可以学习 DOM 操作、事件、表单验证等。为了让你的网站保持快速运行，你必须衡量它的性能并改进它。在此过程中，我们将向您展示许多易于记忆的最佳实践。最终，您将能够使用 jQuery 使您的站点比以往任何时候都更加时髦。

# 这本书涵盖的内容

[第 1 章](01.html#DB7S1-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 1. jQuery Part by Part")*jQuery 逐部分*提供了 jQuery 的快速介绍，以及创建 jQuery 的原因。

[第 2 章](02.html#K0RQ1-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 2. jQuery Selectors and Filters")*jQuery 选择器和过滤器*展示了如何使用 jQuery 最基本的功能：查询文档对象模型或 DOM。

[第 3 章](03.html#OPEK1-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 3. Manipulating the DOM")*操作 DOM*引导您了解使用 jQuery 修改和替换屏幕上元素的各种方式。

[第 4 章](04.html#SJGS1-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 4. Events")*事件*解释了如何通过事件来响应用户和系统的交互，从而使您的站点动态化。

[第 5 章](05.html#173721-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 5. Making Your Site Snazzy with jQuery")*使用 jQuery*让你的网站变得时髦，我们来看看如何使用动画让你的网站变得生动。

[第 6 章](06.html#1CQAE2-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 6. Better Forms with jQuery")*Better Forms with jQuery*提供了在将用户表单数据发送到服务器之前使用 jQuery 处理和验证用户表单数据的示例和说明。

[第 7 章](07.html#1JFUC1-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 7. Talking to Your Server")*与您的服务器*交谈，开始使用 Ajax 从您的服务器发送和检索数据。

[第 8 章](08.html#1P71O1-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 8. Writing Code that You can Read Later")*编写您可以稍后阅读的代码*，讨论了克服 jQuery 作为难以阅读的意大利面代码来源的名声的方法。

[第 9 章](09.html#1TVKI2-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 9. Faster jQuery")*更快的 jQuery*介绍了一些加速 jQuery 代码的简单技术以及衡量其性能的方法。

[第 10 章](10.html#21PMQ1-6309aac535bb4c1b83b0d7aa1f605023 "Chapter 10. Benefiting from the Work of Others with Plugins")*得益于他人使用插件*所做的工作，介绍了 jQuery UI 和插件，这两种插件使您可以更轻松地使用他人编写的代码来增强您的站点。

# 这本书你需要什么

要遵循本书中使用的代码，您只需要一个程序员的文本编辑器。可以使用成熟的集成开发环境（IDE），但这不是必需的。除涉及 Ajax 的示例外，大多数示例都将直接在浏览器中运行。为了运行 Ajax 示例，您需要一个 web 服务器或带有内置服务器的 IDE。

# 这本书是给谁的

无论您是初学者还是寻求快速答案的经验丰富的开发人员，您都会在本书中找到您需要的内容。

# 约定

在本书中，您将发现许多文本样式可以区分不同类型的信息。下面是这些风格的一些例子，并解释了它们的含义。

文本中的代码字、数据库表名、文件夹名、文件名、文件扩展名、路径名、虚拟 URL、用户输入和 Twitter 句柄如下所示：“文档方法根据调用的方法返回不同的内容。如果调用`document.getElementById`，则返回元素对象，如果未找到元素，则返回`null`”

代码块设置如下：

```js
var $hide = $('#hide'),
        $show = $('#show'),
        $toggle = $('#toggle'),
        $allPictures = $('#allPictures')
```

当我们希望提请您注意代码块的特定部分时，相关行或项目以粗体显示：

```js
$(document).ready(function () {
    var $hide = $('#hide'),
        $show = $('#show'),
        $toggle = $('#toggle'),
        $allPictures = $('#allPictures');

    $hide.click(function () {
        $allPictures.hide();
    });
    $show.click(function () {
        $allPictures.show();
    });
    $toggle.click(function () {
 $allPictures.toggle();
 });
});
```

**新术语**和**重要词语**以粗体显示。您在屏幕上看到的文字（例如，在菜单或对话框中）显示在文本中，如下所示：“用户界面由标记为**停止**的单个按钮和水平规则组成。成员将显示在水平规则下方，消息将显示在按钮旁边。”

### 注

警告或重要注释显示在这样的框中。

### 提示

提示和技巧如下所示。

# 读者反馈

我们欢迎读者的反馈。让我们知道你对这本书的看法你喜欢还是不喜欢。读者反馈对我们来说很重要，因为它可以帮助我们开发出您将真正从中获得最大收益的标题。

要向我们发送总体反馈，只需发送电子邮件`<[feedback@packtpub.com](mailto:feedback@packtpub.com)>`，并在邮件主题中提及该书的标题。

如果您对某个主题有专业知识，并且您有兴趣撰写或贡献一本书，请参阅我们的作者指南[www.packtpub.com/authors](http://www.packtpub.com/authors)。

# 客户支持

既然您是一本 Packt 图书的骄傲拥有者，我们有很多东西可以帮助您从购买中获得最大收益。

## 下载示例代码

您可以从您的账户[下载示例代码文件 http://www.packtpub.com](http://www.packtpub.com) 对于您购买的所有 Packt 出版书籍。如果您在其他地方购买了本书，您可以访问[http://www.packtpub.com/support](http://www.packtpub.com/support) 并注册，将文件直接通过电子邮件发送给您。

## 勘误表

虽然我们已尽一切努力确保内容的准确性，但错误确实会发生。如果您在我们的一本书中发现错误，可能是文本或代码中的错误，如果您能向我们报告，我们将不胜感激。通过这样做，您可以使其他读者免于沮丧，并帮助我们改进本书的后续版本。如果您发现任何错误，请访问[进行报告 http://www.packtpub.com/submit-errata](http://www.packtpub.com/submit-errata) ，选择您的书籍，点击**勘误表提交表**链接，输入您勘误表的详细信息。一旦您的勘误表得到验证，您的提交将被接受，勘误表将上载到我们的网站或添加到该标题勘误表部分下的任何现有勘误表列表中。

要查看之前提交的勘误表，请转至[https://www.packtpub.com/books/content/support](https://www.packtpub.com/books/content/support) 并在搜索字段中输入图书名称。所需信息将出现在**勘误表**部分下。

## 盗版

在互联网上盗版版权材料是所有媒体都面临的一个持续问题。在 Packt，我们非常重视版权和许可证的保护。如果您在互联网上发现任何形式的非法复制品，请立即向我们提供地址或网站名称，以便我们采取补救措施。

请致电`<[copyright@packtpub.com](mailto:copyright@packtpub.com)>`与我们联系，并提供可疑盗版材料的链接。

我们感谢您在保护我们的作者方面提供的帮助以及我们为您带来有价值内容的能力。

## 问题


如果您对本书的任何方面有任何问题，可以通过`<[questions@packtpub.com](mailto:questions@packtpub.com)>`与我们联系，我们将尽力解决该问题。
