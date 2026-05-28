# 零、序言

## 我们能建造它吗？是的，我们可以！

移动是目前发展最快的技术部门。这是一场变革浪潮，打破了所有分析师的预期。你可以选择驾驭海浪，也可以选择被海浪淹没。在*使用 jQuery Mobile*创建移动应用程序的过程中，我们将带您了解多个行业中日益复杂的项目。同时，我们将解决几个移动可用性和体验问题，这些问题是所有移动实现（而不仅仅是 jQuery mobile）所共有的。

到最后，您将拥有使用 `jQuery Mobile` 和大量其他技术和技巧来创建真正独特的产品所需的所有技能。这会很有趣。这将是一个挑战，到最后，你会引用建筑商鲍勃的话，“我们能建造它吗？是的，我们能！”

## 这本书涵盖的内容

[第一章](01.html "Chapter 1. Prototyping jQuery Mobile")*原型化 jQuery Mobile*在开始编码之前利用了快速原型化的力量。更快、更好地与客户达成共识。

[第二章](02.html "Chapter 2. A Mom-and-Pop Mobile Website")*夫妻移动网站*实现了[第一章](01.html "Chapter 1. Prototyping jQuery Mobile")的原型。设计是独特的，并开始建立一个基本的服务器端模板。

[第 3 章](03.html "Chapter 3. Analytics, long forms, and frontend validation")、*分析、长表单和前端验证*采用了[第 2 章](02.html "Chapter 2. A Mom-and-Pop Mobile Website")的临时实现，并添加了谷歌分析、`jQuery` 验证框架和处理长表单的技术。

[第 4 章](04.html "Chapter 4. QR Codes, Geolocation, Google Maps API, and HTML5 Video")、*二维码、地理位置、谷歌地图 API 和 HTML5 视频*将让您为电影院连锁店实施一个网站。

[第 5 章](05.html "Chapter 5. Client-side Templating, JSON APIs, and HTML5 Web Storage")、*客户端模板、JSON API 和 HTML5 Web 存储*利用 Twitter、Flickr 和 Google Feeds API 的 API 功能，创建了一个社交新闻链接。

[第 6 章](06.html "Chapter 6. HTML5 Audio")*HTML5 音频*采用 HTML5 音频和渐进增强，将一个非常基本的网络音频播放器页面变成音乐艺术家的展示。

[第 7 章](07.html "Chapter 7. Fully Responsive Photography")、*全响应式照片*首先将 `jQueryMobile` 用户作为手机进行探索，**响应式网页设计**（**RWD**）平台。我们还可以很快地了解一下适用于 RWD 的排版。

[第 8 章](08.html "Chapter 8. Integrating jQuery Mobile into Existing Sites")*将 jQuery Mobile 整合到现有站点*中，探索了为希望页面被移动但没有**内容管理系统**（**CMS**）的客户构建 `jQuery Mobile` 站点的方法。我们还深入研究了移动检测方法，包括客户端、服务器端以及两者的结合。

[第 9 章](09.html "Chapter 9. Content Management Systems and jQM")、*内容管理系统和 jQM*教我们如何将 `jQM` 集成到 WordPress 和 Drupal 中。

[第 10 章](10.html "Chapter 10. Putting It All Together – Flood.FM")将所有内容放在一起–Flood.FM，在前几章知识的基础上创建、添加了更多内容，并考虑使用 PhoneGap Build 进行编译。

## 这本书你需要什么

这本书你真的只需要几样东西。

*   A text editor

    您所需要的只是为代码提供一个基本的文本编辑器；记事本++在 Windows 上非常好。我真的很喜欢崇高的文本 2。Eclipse 虽然有点笨手笨脚，但仍然可以工作。Dreamweaver 相当不错，但价格昂贵。这真的没什么关系；你可以选择任何让你高兴的文本编辑器。

*   A web server

    您可以使用 HostGator、Godaddy、1&1 等托管解决方案，或者在开发箱上使用 XAMPP、WAMP、MAMP 或 LAMP 等工具将所有测试保持在本地。

*   JavaScript libraries

    在本章中，我们将介绍一些 JS 库。在每种情况下，我都会告诉你它们是什么以及在哪里找到它们。

*   A developer's sense of humor

    我们都在想，我们都在说。你会在这里听到一两声咆哮。不管他们值多少钱，都要认真对待他们。

## 这本书是给谁的

如果您已经相当擅长 web 开发（HTML、CSS、JavaScript 和 `jQuery`），那对我来说就足够了。你可以在这本书中了解 `jQM`，我想你会没事的。

## 我们将报道什么

*   构思与原型技术

*   集成自定义字体和图标集

*   使用 `jqueryvalidate` 集成客户端表单验证

*   谷歌分析、地图和提要 API

*   地理位置

*   嵌入 HTML5 视频和音频

*   使用客户端模板和 JSON

*   消化 RSS 提要

*   集成光擦除

*   媒体查询

*   移动检测技术

*   与 Wordpress 和 Drupal 集成

*   与现有站点集成

## 为什么 jQuery 移动

国王在移动领域起落落如此之快，以至于几乎不可能预测谁会赢，什么会赢。只要问问 RIM（黑莓设备制造商）就知道了，他们的全球市场份额从总体上的主导地位下降到了 6%。在这样的变化水平和速度下，您如何知道您正在为您的项目选择正确的平台？

*   **A safe bet**

    在现有的所有网站中，超过 57%的网站使用了核心 `jQuery` 库，而且增长速度没有放缓的迹象。（[http://trends.builtwith.com/javascript/jQuery](http://trends.builtwith.com/javascript/jQuery) ）。到目前为止，它是开源 JavaScript 库中最受信任的名称。现在，他们已经将自己的帽子扔进了移动领域，你可以打赌 `jquerymobile` 是一个非常安全的选择，可以用最小的努力接触到大多数人。

    同样值得注意的是，一段时间后，你可能会离开你的大部分项目。使用 `jQM` 将增加这样的可能性，即在您之后的任何人都已经具备了从您离开的地方重新开始的技能。

*   **Broadest device support**

    `jQuery Mobile` 拥有最广泛的设备支持。这一直是他们的使命的一部分，因为他们非常坚持**渐进增强**（**PE**）。当自动扶梯发生故障时，它并非完全无用。它变成了简单的楼梯。同样，`jQuery Mobile` 为那些拥有智能手机的人做了一些非常棒的事情。但其余的呢？他们将看到一个标准的网页，没有所有的铃声和口哨。最终，一个精心设计的 `jQM` 页面可以为每个人工作。

*   **Mobile-first but not mobile-only**

    `jQM` 的设计从一开始就考虑到了手机，但明智地使用了**响应式网页设计**（**RWD**）。单个 `jQM` 项目可以服务于手机、平板电脑甚至桌面。

*   **Declarative, not programmatic**

    您想在 `jQM` 中执行的大部分操作都可以在不编写一行代码的情况下完成。这使得它成为一个理想的工具，即使是最新的新手跳进去，让他们的脚在移动空间湿。没有真正编程经验的设计师可以很容易地将他们的愿景转化为肤浅的工作原型。对于我们这些能够编程的人来说，这意味着我们需要做的编码要少得多，这总是一件好事。`jQM` 完全符合 `jQuery` 的核心格言“少写，多做”

*   **jQM versus other frameworks**

    如果您想使用移动框架，有很多选择供您考虑。退房[http://www.markus-falk.com/mobile-frameworks-comparison-chart/](http://www.markus-falk.com/mobile-frameworks-comparison-chart/) 用于比较所有选项的细分工具。底线是：如果您想支持所有人并轻松地做到这一点，`jQueryMobile` 是框架的正确选择。

*   **jQM versus responsive web design**

最近关于 RWD 的讨论很多。我完全赞成。一个统一的网站是每个开发者的梦想。然而，这通常要求网站从一开始就考虑 RWD。这也意味着网站的每个页面都值得为移动用户服务。如果你曾经有过这样的成长机会，请尽情享受。

可悲的事实是，我们大多数人没有从零开始创建一个全新网站的奢侈，也没有时间和三倍的预算来做好这项工作。而且，如果我们非常诚实的话……许多网站都有很多无用的页面，这些页面没有任何商业价值，它们都处于高度集中、面向任务、进进出出的世界，即移动网络。你知道的。我知道。一个完全符合用户需求和上下文的定制解决方案通常是更好的选择。

## jQM versus rolling your own

你当然可以选择从零开始推出自己的移动网站，但那就等于用斧头砍掉一片森林，这样你就可以制作木板来建造自己的房子。你是一个使用预制组件制作杰作的工匠。移动框架的存在是有原因的，其开发时间和跨设备测试的数量将为您节省更多的时间和麻烦，您无法想象。

值得注意的是，Kasina 报告中强调的三大行业领先者中有两位，*资产管理公司和保险公司的移动领导力*（[http://www.kasina.com/Page.asp?ID=1415](http://www.kasina.com/Page.asp?ID=1415) ），是使用 jQuery Mobile 精心制作的。富兰克林·邓普顿、美国世纪投资公司和先锋集团都受到了关注。前两个是使用 jQM 实现的。

*完全披露：我是为美国世纪投资创建移动网站参考版本的团队的一员，因此我对这份报告感到相当自豪。*

## 渐进增强和优雅退化

抵抗是徒劳的。这会发生在你身上。每年都有新的开发项目在黑帽会议上公布（[http://www.blackhat.com/](http://www.blackhat.com/) ）。就像 clockwork 一样，公司通过关闭 JavaScript 直到可以提供补丁，来阉割智能手机用户。移动受众中的一个或多个用户将受到影响。

虽然这种情况几乎和早期版本的 InternetExplorer 一样令人恼火，但 jQueryMobile 可以提供帮助，这要归功于它对渐进增强的熟练使用。如果您已经按照框架的设计对页面进行了编码，那么失去 JavaScript 就没有什么可担心的了。该网站仍将运行。它可能没有那么漂亮，但它将为从最聪明的智能手机到最愚蠢的“傻瓜手机”的所有人提供功能。

在关闭 JavaScript 的情况下测试我们的产品是我们的责任（尽管这可能令人不快），以确保人们能够始终访问我们的产品。翻动手机上的设置，看看会发生什么并不难。通常，修复任何错误都是微不足道的。

尽管如此，我们还是要无情地打破这本书中的规则，因为我们超越了框架的基础。如果可能的话，我们会尽量记住这一原则，并提供备用方案，但如果没有 JavaScript，我们将要尝试的一些方法是无法实现的。欢迎来到二十一世纪！

## 可达性

对于那些有无障碍需求的人来说，智能手机是极好的工具。jQuery 移动团队已尽一切努力支持 W3C 的 WAI-ARIA 可访问性标准。至少，你应该用手机的语音辅助技术测试你的成品。你会惊讶于你的网站能有多好的表现。需要帮助的客户一定会非常激动。

# 公约

在这本书中，你会发现许多不同类型的文本可以区分不同类型的信息。下面是这些风格的一些例子，并解释了它们的含义。

文本中的代码如下所示：“要使用清单文件，您的 web 服务器或`.htaccess`必须配置为返回`text/cache-manifest`类型。”

代码块设置如下：

```html
<link rel="apple-touch-icon-precomposed" sizes="144x144" href="images/album144.png">     
<link rel="apple-touch-icon-precomposed" sizes="114x114" href="images/album114.png">     
<link rel="apple-touch-icon-precomposed" sizes="72x72" href="images/album72.png">     
<link rel="apple-touch-icon-precomposed" href="images/album57.png"> 
```

**新术语**和**重要词语**以粗体显示。例如，您在屏幕上、菜单或对话框中看到的文字如下所示：“您可以从那里下载**WURFL API 包**的最新副本并将其解压缩。”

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

### 提示

**下载本书彩色图片**

我们还为您提供了一个 PDF 文件，其中包含本书中使用的屏幕截图/图表的彩色图像。彩色图像将帮助您更好地理解章节。您可以从[下载此文件 http://www.packtpub.com/sites/default/files/downloads/0069_images.pdf](http://www.packtpub.com/sites/default/files/downloads/0069_images.pdf) 。

## 下载示例代码

您可以下载您在[账户购买的所有 Packt 书籍的示例代码文件 http://www.packtpub.com](http://www.packtpub.com) 。如果您在其他地方购买了本书，您可以访问[http://www.packtpub.com/support](http://www.packtpub.com/support) 并注册，将文件直接通过电子邮件发送给您。

## 勘误表

虽然我们已尽一切努力确保内容的准确性，但错误确实会发生。如果您在我们的一本书中发现错误，可能是文本或代码中的错误，如果您能向我们报告，我们将不胜感激。通过这样做，您可以使其他读者免于沮丧，并帮助我们改进本书的后续版本。如果您发现任何错误，请访问[进行报告 http://www.packtpub.com/support](http://www.packtpub.com/support) ，选择您的书籍，点击**勘误表提交表**链接，输入您勘误表的详细信息。一旦您的勘误表得到验证，您的提交将被接受，勘误表将上传到我们的网站，或添加到该标题勘误表部分的任何现有勘误表列表中。

## 盗版

在互联网上盗版版权材料是所有媒体的一个持续问题。在 Packt，我们非常重视版权和许可证的保护。如果您在互联网上发现我们作品的任何形式的非法复制品，请立即向我们提供地址或网站名称，以便我们采取补救措施。

请致电`<[copyright@packtpub.com](mailto:copyright@packtpub.com)>`与我们联系，并提供可疑盗版材料的链接。

我们感谢您在保护我们的作者方面的帮助，以及我们为您带来有价值内容的能力。

## 问题

如果您对本书的任何方面有疑问，请致电`<[questions@packtpub.com](mailto:questions@packtpub.com)>`与我们联系，我们将尽力解决。