# 十三、附录 B：开发工具

> 当问题出现时
> 你必须鞭打它
> -德沃，
> “鞭打它”

文档可以帮助我们解决 JavaScript 应用的问题，但是没有一套好的软件开发工具可以替代。幸运的是，有许多软件包可用于检查和调试 JavaScript 代码，其中大多数都是免费的。

## Firefox 工具

Mozilla Firefox 是 web 开发人员的首选浏览器，因此拥有一些最广泛、最受尊敬的开发工具。

### 萤火虫

Firefox 的`Firebug`扩展对于 jQuery 开发是必不可少的：[http://www.getfirebug.com/](http://www.getfirebug.com/)

`Firebug`的一些特性是：
*   一个优秀的 DOM 检查器，用于查找文档片段的名称和选择器
*   CSS 操作工具，用于找出页面为何以某种方式显示并更改它
*   交互式 JavaScript 控制台
*   可以监视变量和跟踪代码执行的 JavaScript 调试器

### 网站开发者工具栏

这不仅在 DOM 检查领域与`Firebug`重叠，而且还包含用于常见任务（如 cookie 操作、表单检查和页面大小调整）的工具。您还可以使用此工具栏快速、轻松地禁用站点的 JavaScript，以确保在用户浏览器功能较差时功能正常退化：[http://chrispederick.com/work/web-developer/](http://chrispederick.com/work/web-developer/)

### 文克曼

`Venkman`是 Mozilla 项目的官方 JavaScript 调试器。它提供了一个类似 GDB 系统的故障排除环境，用于调试用其他语言编写的程序。[http://www.mozilla.org/projects/venkman/](http://www.mozilla.org/projects/venkman/)

### 正则表达式测试仪

JavaScript 中用于匹配字符串的正则表达式可能很难编写。Firefox 的这个扩展允许使用一个输入搜索文本的界面对正则表达式进行简单的实验：[http://sebastianzartner.ath.cx/new/downloads/RExT/](http://sebastianzartner.ath.cx/new/downloads/RExT/)

## 用于 Internet Explorer 的工具

站点在 IE 中的行为通常与在其他 web 浏览器中不同，因此为该平台提供调试工具非常重要。

### 微软 Internet Explorer 开发者工具栏

`开发者`工具栏主要提供网页的 DOM 树视图。可以直观地定位元素，并使用新的 CSS 规则动态修改元素。它还提供其他杂项开发辅助工具，例如用于测量页面元素的标尺：[http://www.microsoft.com/downloads/details.aspx?FamilyID=e59c3964-672d-4511-bb3e-2d5e1db91038](http://www.microsoft.com/downloads/details.aspx?FamilyID=e59c3964-672d-4511-bb3e-2d5e1db91038)

### 微软 Visual Web Developer

`微软 Visual Studio`包可用于检查和调试 JavaScript 代码：[http://msdn.microsoft.com/vstudio/express/vwd/](http://msdn.microsoft.com/vstudio/express/vwd/)

要在免费版本（Visual Web Developer Express）中以交互方式运行调试器，请按照此处概述的过程进行操作：[http://www.berniecode.com/blog/2007/03/08/how-to-debug-javascript-with-visual-web-developer-express/](http://www.berniecode.com/blog/2007/03/08/how-to-debug-javascript-with-visual-web-developer-express/)

### 调试条

`调试栏`提供了一个 DOM 检查器和一个用于调试的 JavaScript 控制台：[http://www.debugbar.com/](http://www.debugbar.com/)

### 滴水

JavaScript 代码中的内存泄漏可能会导致 Internet Explorer 的性能和稳定性问题。`滴水`有助于检测和隔离这些记忆问题：[http://Sourceforge.net/projects/ieleak/](http://Sourceforge.net/projects/ieleak/)

## 狩猎工具

Safari 仍然是开发平台上的新成员，但对于这种浏览器中的代码行为与其他地方不同的情况，仍然有可用的工具。

### 网络检查员

Safari 的夜间构建包括检查单个页面元素和收集信息的能力，特别是关于应用于每个元素的 CSS 规则的信息。[http://trac.webkit.org/projects/webkit/wiki/Web%20Inspector](http://trac.webkit.org/projects/webkit/wiki/Web%20Inspector)

### 德罗塞拉

`Drosera`是 Safari 和其他 WebKit 驱动应用的 JavaScript 调试器。它支持断点、变量监视和交互式控制台。

## 其他工具

### 萤火虫 Lite

虽然`Firebug`扩展本身仅限于 Firefox web 浏览器，但一些功能可以通过在网页上包含`Firebug Lite`脚本来复制。这个包模拟`Firebug`控制台，包括允许调用`console.log()`，这通常会导致 JavaScript 错误在其他浏览器中抛出：[http://www.getfirebug.com/lite.html](http://www.getfirebug.com/lite.html)

### TextMate jQuery 捆绑包

流行的 Mac OS X 文本编辑器`TextMate`的此扩展为 jQuery 方法和选择器提供语法高亮显示、方法的代码完成，以及代码中的快速 API 参考。该捆绑包还与 Windows 的`E`文本编辑器兼容：[http://www.learningjquery.com/2006/09/textmate-bundle-for-jquery](http://www.learningjquery.com/2006/09/textmate-bundle-for-jquery)

### 查尔斯

在开发 AJAX 密集型应用时，准确查看浏览器和服务器之间发送的数据可能会很有用。`Charles`web 调试代理显示两点之间的所有 HTTP 流量，包括正常 web 请求、HTTPS 流量、Flash 远程处理和 AJAX 响应：[http://www.xk72.com/charles/](http://www.xk72.com/charles/)