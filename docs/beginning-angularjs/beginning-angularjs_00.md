
![](img/A978-1-4842-0160-2_CoverFigure_HTML.jpg)

![A978-1-4842-0160-2_CoverFigure_HTML.jpg](img/A978-1-4842-0160-2_CoverFigure_HTML.jpg) 安德鲁·格兰特 **《AngularJS 入门》**

![A978-1-4842-0160-2_BookFrontmatter_Figa_HTML.png](img/A978-1-4842-0160-2_BookFrontmatter_Figa_HTML.png)

ISBN 978-1-4842-0161-9  
电子版 ISBN 978-1-4842-0160-2  
DOI 10.1007/978-1-4842-0160-2

© Apress 2014

**《AngularJS 入门》**

董事总经理：Welmoed Spahr  
主编：Louise Corrigan  
开发编辑：Gary Schwartz  
技术审校：Andrew Markham-Davies  
编委会：Steve Anglin, Mark Beckner, Ewan Buckingham, Gary Cornell, Louise Corrigan, Jim DeWolf, Jonathan Gennick, Robert Hutchinson, Michelle Lowman, James Markham, Matthew Moodie, Jeff Olson, Jeffrey Pepper, Douglas Pundick, Ben Renow-Clarke, Dominic Shakeshaft, Gwenan Spearing, Matt Wade, Steve Weiss  
协调编辑：Christine Ricketts  
文字编辑：Michael Laraque  
排版：SPi Global  
索引编制：SPi Global  
插图制作：SPi Global  
封面设计：Anna Ishchenko

本书由 Springer Science+Business Media New York 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：`orders-ny@springer-sbm.com`，或访问[`www.springeronline.com`](http://www.springeronline.com/)。Apress Media, LLC 是一家加利福尼亚有限责任公司，唯一成员（所有者）是 Springer Science + Business Media Finance Inc（SSBM Finance Inc）。SSBM Finance Inc 是一家特拉华州公司。

如需翻译信息，请发送电子邮件至`rights@apress.com`，或访问[`www.apress.com`](http://www.apress.com/)。Apress 和 friends of ED 书籍可批量购买，用于学术、企业或促销用途。大多数图书也提供电子版和许可证。如需更多信息，请参考我们的特殊批量销售–电子书许可网页：[`www.apress.com/bulk-sales`](http://www.apress.com/bulk-sales) 。

作者在本文中引用的任何源代码或其他补充材料，均可供读者在[`www.apress.com`](http://www.apress.com/)获取。有关如何查找本书源代码的详细信息，请访问[`www.apress.com/source-code/`](http://www.apress.com/source-code/) 。

本作品受版权保护。出版商保留所有权利，涉及材料的全部或部分内容，特别是翻译权、重印权、插图复用权、朗诵权、广播权、缩微胶片复制权或任何其他物理形式的复制权，以及信息存储与检索、电子改编、计算机软件，或现在已知或未来开发的类似或不同方法的传输权。本出版物中通用描述性名称、注册商标名称、商标、服务标志等的使用，即使在缺乏明确声明的情况下，也不意味着这些名称不受相关保护法律法规的约束，因此可自由使用。出版商、作者和编辑假设本书中的建议和信息在出版日期时是真实准确的。出版商、作者或编辑均不对本文所含材料或可能存在的任何错误或遗漏提供任何明示或暗示的保证。

谨以此书献给我出色的妻子莫妮卡，以及我可爱的孩子们：詹妮弗、凯蒂和克里斯托弗。

## 关于作者

安德鲁·格兰特（Andrew Grant）从事网站开发已有 18 年以上，既为乐趣也为盈利。他目前是一名全职 Web 开发人员，对尖端技术充满热情。安德鲁持有多种与 Web 开发相关的厂商认证，并拥有软件发展高级文凭。您可以通过他的个人网页[`http://andrewgrant.net.au`](http://andrewgrant.net.au/)联系他。

## 关于技术审校

安德鲁·马克姆-戴维斯（Andrew Markham-Davies）是一位来自英国约克郡的软件工程师，曾为 Sky、BBC、ADT 和 DePuy Synthes 等公司开发软件。虽然他过去广泛使用`C#`、`java`和`php`，但他的热情在于 JavaScript 和前端开发。作为 mv*风格框架的忠实粉丝，他发现了 AngularJS 是构建丰富、结构良好的重度 JavaScript 应用程序的理想工具。

他积极倡导重构，并将工程原则应用于 JavaScript，包括自动化、工具化和测试最佳实践。

您可以在推特上找到安德鲁：[`​twitter.​com/​atmd83`](http://twitter.com/atmd83)，他的博客地址是：[`​atmd.​co.​uk`](http://atmd.co.uk/)。

## 致谢

我要感谢我出色的妻子莫妮卡，她帮助我在写这本书的同时还能完成日常工作。我还要感谢 Apress 出色的编辑团队，特别是我的技术审校安德鲁·马克姆-戴维斯，感谢他宝贵的反馈意见。



**目录**

- 第 1 章：你需要了解的 JavaScript
  - JavaScript 入门
  - 在页面中引入脚本
  - 语句
  - 函数
  - 参数与返回值
  - 类型与变量
  - 基本类型
  - JavaScript 运算符
  - 相等性 vs. 同一性
  - 前置自增 vs. 后置自增
  - 使用对象
  - 创建对象
  - 读取和修改对象属性
  - 为对象添加方法
  - 枚举属性
  - 控制流
  - 使用数组
  - 回调函数
  - JSON
  - 本章小结
- 第 2 章：AngularJS 基础
  - 为什么需要框架
  - 什么是框架？
  - 下载与安装 AngularJS
  - 浏览器支持
  - 你的第一个 AngularJS 应用
  - 声明式编程 vs. 过程式编程
  - 指令与表达式
  - 本章小结
- 第 3 章：MVC 简介
  - 设计模式
  - 模型-视图-控制器
  - MVC 为何重要
  - AngularJS 中的 MVC
  - 本章小结
- 第 4 章：过滤器与模块
  - 过滤器简介
  - 内置过滤器
  - 数字过滤器
  - 日期过滤器
  - `limitTo` 过滤器
  - AngularJS 模块
  - 什么是模块？
  - 启动 AngularJS
  - 创建自定义过滤器
  - 本章小结
- 第 5 章：指令
  - 指令基础
  - 使用指令
  - 内置指令
  - `ngBind`
  - `ngCloak`
  - `ngInclude`
  - `ngShow` 与 `ngHide`
  - `ngRepeat`
  - 事件处理指令
  - 使用 API 文档
  - 创建自定义指令
  - `restrict` 选项
  - `template` 选项
  - `link` 选项
  - 本章小结
- 第 6 章：使用表单
  - HTML 表单概述
  - `form` 元素
  - `input` 元素
  - `textarea` 元素
  - `select` 元素
  - `label` 元素
  - 模型绑定
  - AngularJS 表单
  - 表单验证
  - 本章小结
- 第 7 章：服务与服务器通信
  - 使用服务
  - `$window` 服务
  - `$location` 服务
  - `$document` 服务
  - 创建服务
  - Promise 对象
  - 服务器通信
  - 处理返回数据
  - 本章小结
- 第 8 章：组织视图
  - 安装 `ngRoute` 模块
  - 使用 URL 路由
  - 定义路由
  - 路由参数
  - 即时加载 vs. 保守加载路由
  - 路由配置选项
  - HTML5 模式
  - 本章小结
- 第 9 章：AngularJS 动画
  - 安装 `ngAnimate` 模块
  - CSS 动画概述
  - 变换
  - 过渡
  - 应用动画
  - 本章小结
- 第 10 章：部署考量
  - 配置
  - 测试
  - 错误处理
  - 隐藏未处理的模板
  - 代码压缩与打包
  - 管理构建流程
  - 部署
  - 本章小结

**内容概览**

- 第 1 章：你需要了解的 JavaScript 1
- 第 2 章：AngularJS 基础 35
- 第 3 章：MVC 简介 47
- 第 4 章：过滤器与模块 57
- 第 5 章：指令 75
- 第 6 章：使用表单 91
- 第 7 章：服务与服务器通信 115
- 第 8 章：组织视图 131
- 第 9 章：AngularJS 动画 149
- 第 10 章：部署考量 163
- 索引 177



