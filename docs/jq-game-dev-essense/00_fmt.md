# 零、序言

编写游戏不仅有趣，而且是通过游戏学习技术的一个很好的方法。尽管 HTML 和 JavaScript 并不是用来运行游戏的，但在过去几年中，发生了一系列事件，使得用 JavaScript 编写游戏成为可行的解决方案：

*   浏览器 JavaScript 引擎的性能有了显著提高，现代引擎的速度是 2008 年最先进引擎的十倍
*   jQuery 和其他类似的库使使用 DOM 变得尽可能轻松
*   Flash 失去了很多优势，部分原因是它没有出现在 iOS 上
*   W3C 开始开发许多面向游戏的 API，如 canvas、WebGL 和全屏 API

在这本书中，你将做三个游戏，学习各种各样的技巧。你将不仅能够使用自己的游戏，而且最重要的是，你将从中获得乐趣！

# 这本书涵盖的内容

[第一章](01.html "Chapter 1. jQuery for Games")*游戏 jQuery*深入介绍了 jQuery 的功能，这些功能可能对游戏开发有用。

[第 2 章](02.html "Chapter 2. Creating Our First Game")*创建了我们的第一个游戏*，实现了一个包含精灵、动画和预加载的简单游戏。

[第三章](03.html "Chapter 3. Better, Faster, but not Harder")*更好、更快，但不是更难*优化了我们在[第二章](02.html "Chapter 2. Creating Our First Game")中看到的游戏*创建了我们的第一个游戏*，使用了各种技术，如超时内联、键盘轮询和 HTML 片段。

[第 4 章](04.html "Chapter 4. Looking Sideways")*侧视*s，用瓷砖地图和碰撞检测编码一款平板游戏。

[第 5 章](05.html "Chapter 5. Putting Things into Perspective")*将事物放入透视图*中，创建了一个正交 RPG，具有瓷砖贴图优化、精灵遮挡和更好的碰撞检测。

[第 6 章](06.html "Chapter 6. Adding Levels to Your Games")*在游戏中添加关卡*，通过使用 JSON 和 AJAX 添加多个关卡，扩展了我们在[第 4 章](04.html "Chapter 4. Looking Sideways")*中看到的游戏*。

[第 7 章](07.html "Chapter 7. Making a Multiplayer Game")*制作一款多人游戏*，将[第 5 章](05.html "Chapter 5. Putting Things into Perspective")中看到的游戏进行改造*透视*，以支持多台机器上的多人游戏。

[第 8 章](08.html "Chapter 8. Let's Get Social")、*让我们开始社交*，将平台游戏与 Facebook 和 Twitter 整合，并创建防作弊排行榜。

[第 9 章](09.html "Chapter 9. Making Your Game Mobile")*让你的游戏移动*优化了我们在[第 5 章](05.html "Chapter 5. Putting Things into Perspective")*中看到的游戏*为移动设备和触摸控制提供了视角。

[第 10 章](10.html "Chapter 10. Making Some Noise")、*制造噪音*通过音频元素、网络音频 API 或 Flash 为游戏添加音效和音乐。

# 这本书你需要什么

使用 web 技术的优点之一是，您不需要任何复杂或昂贵的软件即可开始使用。对于严格意义上的客户端游戏，您只需要最喜欢的代码编辑器（如果您不介意在不突出显示任何语法的情况下工作，甚至需要一个简单的文本编辑器）。如果你还没有选择任何一款，那么你周围有很多免费软件可以尝试，从非常古老的学校，比如 VIM（[http://www.vim.org/](http://www.vim.org/) 和 Emacs（[http://www.gnu.org/software/emacs/](http://www.gnu.org/software/emacs/) ）到更现代的，比如 Eclipse（[http://www.eclipse.org/](http://www.eclipse.org/) 和 Aptana（ [http://www.aptana.com/](http://www.aptana.com/) 、记事本++（[http://notepad-plus-plus.org/](http://notepad-plus-plus.org/) 或 Komodo 编辑（[http://www.activestate.com/komodo-edit](http://www.activestate.com/komodo-edit) 。这些只是您可以找到的一些可用编辑器。对于 JavaScript，您不需要非常高级的编辑器，所以只需使用您更熟悉的编辑器即可。

如果您创建自己的图形，您还需要一个图像编辑软件。在这里，你会有很多选择。最著名的开源软件是 Gimp（[http://www.gimp.org/](http://www.gimp.org/) 和我个人最喜欢的 Pixen（[之一）http://pixenapp.com/](http://pixenapp.com/) ）。

对于本书中需要一些服务器端脚本的部分，我们将使用 PHP 和 MySQL。如果您还没有支持它们的服务器，要在您的机器上安装它们，可以使用 MAMP（[http://www.mamp.info/](http://www.mamp.info/) 、XAMPP（[http://www.apachefriends.org/en/xampp.html](http://www.apachefriends.org/en/xampp.html) 或 EasyHP（[http://www.easyphp.org/](http://www.easyphp.org/) ）取决于您的操作系统。

# 这本书是给谁的

本书的主要读者是在 JavaScript 和 jQuery 方面有一定经验的初学者 web 开发人员。由于服务器端部分是用 PHP 实现的，如果您对它也有一些了解，这会有所帮助，但是如果您对另一种服务器端语言更熟悉，那么您可以使用它来代替 PHP，而不会遇到太多麻烦。

你不需要任何游戏开发的先验知识就可以欣赏这本书！

# 公约

在这本书中，你会发现许多不同类型的文本可以区分不同类型的信息。下面是这些风格的一些例子，并解释了它们的含义。

文本中的代码如下所示：“jQuery 中的`.animate()`函数允许您使属性随时间而变化，从当前值变为新值。”

代码块设置如下：

```js
$("#myElementId")
.animate({top: 200})
.animate({left: 200})
.dequeue();
```

当我们希望提请您注意代码块的特定部分时，相关行或项目以粗体显示：

```js
gf.keyboard = [];
// keyboard state handler
 $(document).keydown(function(event){
 gf.keyboard[event.keyCode] = true;
});
$(document).keyup(function(event){
    gf.keyboard[event.keyCode] = false;
});
```

任何命令行输入或输出的编写方式如下：

```js
# cp /usr/src/asterisk-addons/configs/cdr_mysql.conf.sample
     /etc/asterisk/cdr_mysql.conf
```

**新术语**和**重要词语**以粗体显示。例如，您在屏幕上的菜单或对话框中看到的文字在文本中显示如下：“下图显示了两段**a**和**b**的典型一维交点**i**的样子”。

### 注

警告或重要注释显示在这样的框中。

### 提示

提示和技巧如下所示。

# 读者反馈

我们欢迎读者的反馈。让我们知道你对这本书的看法你喜欢或可能不喜欢什么。读者反馈对于我们开发您真正从中获益最多的标题非常重要。

要向我们发送一般反馈，只需向`<[feedback@packtpub.com](mailto:feedback@packtpub.com)>`发送电子邮件，并通过邮件主题提及书名即可。

如果您对某个主题有专业知识，并且您有兴趣撰写或贡献一本书，请参阅我们的作者指南，网址为[www.packtpub.com/authors](http://www.packtpub.com/authors)。

# 客户支持

既然您是一本 Packt 图书的骄傲拥有者，我们有很多东西可以帮助您从购买中获得最大收益。

## 下载示例代码

您可以下载您在[账户购买的所有 Packt 书籍的示例代码文件](http://www.packtpub.com)。如果您在其他地方购买了本书，您可以访问[http://www.packtpub.com/support](http://www.packtpub.com/support)并注册，将文件直接通过电子邮件发送给您。

## 勘误表

虽然我们已尽一切努力确保内容的准确性，但错误确实会发生。如果您在我们的一本书中发现错误，可能是文本或代码中的错误，如果您能向我们报告，我们将不胜感激。通过这样做，您可以使其他读者免于沮丧，并帮助我们改进本书的后续版本。如果您发现任何错误，请访问[进行报告](http://www.packtpub.com/submit-errata)，选择您的书籍，点击**勘误表提交表单**链接，输入您勘误表的详细信息。一旦您的勘误表得到验证，您的提交将被接受，勘误表将上传到我们的网站上，或添加到该标题勘误表部分的任何现有勘误表列表中。通过从[中选择您的标题](http://www.packtpub.com/support)，可以查看任何现有勘误表。

## 盗版

在互联网上盗版版权材料是所有媒体的一个持续问题。在 Packt，我们非常重视版权和许可证的保护。如果您在互联网上发现我们作品的任何形式的非法复制品，请立即向我们提供地址或网站名称，以便我们采取补救措施。

请致电`<copyright@packtpub.com>`与我们联系，并提供可疑盗版材料的链接。

我们感谢您在保护我们的作者方面的帮助，以及我们为您带来有价值内容的能力。

## 问题

如果您对本书的任何方面有疑问，请致电`<questions@packtpub.com>`与我们联系，我们将尽力解决。