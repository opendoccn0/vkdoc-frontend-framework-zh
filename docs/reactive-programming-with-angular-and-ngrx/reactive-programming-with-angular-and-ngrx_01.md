# Angular 与 ngrx 响应式编程

学习使用 RxJS 和 ngrx 扩展发挥响应式编程的力量

![A431785_1_En_BookFrontmatter_Figa_HTML.png](img/A431785_1_En_BookFrontmatter_Figa_HTML.png)

作者在本书中引用的任何源代码或其他补充材料，读者均可通过图书产品页面（位于[`www.apress.com/9781484226193`](http://www.apress.com/9781484226193)）在 GitHub 上获取。如需更多详细信息，请访问[`http://www.apress.com/source-code`](http://www.apress.com/source-code)。ISBN 978-1-4842-2619-3e-ISBN 978-1-4842-2620-9 DOI 10.1007/978-1-4842-2620-9 美国国会图书馆控制号：2017941328 © 奥伦·法尔希 2017 本作品受版权保护。出版方保留所有权利，无论涉及材料的全部或部分内容，具体包括翻译权、重印权、插图再利用权、朗诵权、广播权、缩微胶片或其他任何物理形式的复制权，以及电子信息存储与检索的传输权、电子改编、计算机软件，或目前已知或未来开发的任何类似或不类似的方法。本书中可能出现的商标名称、标识和图片。我们不针对每个商标名称、标识或图片使用商标符号，仅在编辑风格下使用这些名称、标识和图片，以维护商标所有者的利益，无意侵犯商标权。本出版物中使用的商品名称、商标、服务标志等类似术语，即使未作特别标识，也不应被视为对其是否受专有权利保护的表达。尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版方均不对可能出现的任何错误或遗漏承担法律责任。出版方不对本书所含内容作任何明示或暗示的担保。本书采用无酸纸印刷。本书由 Springer Science+Business Media New York（地址：233 Spring Street, 6th Floor, New York, NY 10013）向全球图书贸易发行。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。Apress Media, LLC 是加利福尼亚州的有限责任公司，其唯一成员（所有者）是 Springer Science + Business Media Finance Inc. (SSBM Finance Inc.)。SSBM Finance Inc. 是一家特拉华州的公司。谨以此书献给我生命中的挚爱——阿迪，感谢你一直以来的支持，让我得以不断前行；献给我可爱的孩子们，希望这本书能启迪你们的人生；献给我的父母，感谢你们无条件的爱；以及献给我所有支持我的家人。

## 引言

本书设计为配合一个可运行的代码示例应用进行学习。该应用是一个开源媒体播放器——Echoes Player 的精简版。Echoes Player 的完整源代码可在其 GitHub 仓库中获取，地址为[`http://github.com/orizens/echoes-player`](http://github.com/orizens/echoes-player)。

本书所使用的 Angular 版本针对该框架的第二代——从 2.0.0 版本及更高版本开始，并简称为“Angular”（区别于第一版的“AngularJS”）。Angular 目前采用语义化版本控制（semver），这意味着每个版本都有特定的含义，如表 1 所示。

**表 1.** 语义化版本控制（semver）的含义

| 4 | 0 | 1 |
|---|---|---|
| 主版本（破坏性变更） | 次版本（新功能，无破坏性变更） | 补丁版本（缺陷修复，无破坏性变更） |

本书中使用的 `ngrx/store` 指的是 2.2.1 版本。在撰写本书时，关于下一个主版本 3.0.0 有一些讨论。从 `ngrx/store` 的 GitHub 问题来看，版本 3 应该会增加一些增强功能和修复。存储模块的引导方式可能会有变化；然而，用于派发和选择存储状态的主要接口应该保持不变。

本书中使用的 `ngrx/effects` 指的是版本 2。在撰写本书时，尚未有关于下一个主版本的讨论。

从第 2 章开始，每章的示例代码都放在一个专属的分支中。例如，要切换到第 2 章的源代码，你需要检出 `chapter-02` 分支。

以下是每章可用的分支：

1.  第 2 章 – `git checkout chapter-02`
2.  第 3 章 – `git checkout chapter-03`
3.  第 4 章 – `git checkout chapter-04`
4.  第 5 章 – `git checkout chapter-05`
5.  第 6 章 – `git checkout chapter-06`
6.  第 7 章 – `git checkout chapter-07`

每章的分支都包含了在该章节中评审和展示的最终代码更新。

> **注意**  
> 切换分支时，请记得运行 `npm install`，因为某些分支引入了新的 `npm` 包。

你可以在此书中找到配套网站，网址为[`http://orizens.com/wp/angular-ngrx-book/`](http://orizens.com/wp/angular-ngrx-book/)。



## 目录

第 1 章：Echoes Player Lite 应用入门 1  
浏览器与开发环境 1  
Augury 开发者工具扩展 1  
版本控制与部署 3  
设置开发环境 3  
终端/命令行 3  
编辑器（IDE 或代码编辑器） 4  
应用程序结构 4  
RxJS 与 ngrx：Angular 响应式扩展 6  
RxJS 6  
ngrx：Angular 响应式扩展 7  
示例应用程序 9  
总结 11  

第 2 章：熟悉开发脚手架 13  
脚手架概述 13  
"config" 目录 14  
Karma 15  
Webpack 17  
Webpack 通用设置 17  
自定义设置 20  
第三方库 22  
供应商库（`vendor.browser.ts`） 22  
Polyfills（`polyfills.browser.ts`） 22  
App 目录 23  
应用组件 23  
核心目录 23  
运行项目 27  
备选脚手架 28  
官方 Angular CLI 工具 28  
总结 29  

第 3 章：使用 ngrx/store 添加状态管理 31  
Store 作为状态管理的优势 31  
单一状态管理 31  
性能 32  
可测试性 32  
开发者工具 32  
Redux 入门 32  
Flux 32  
Redux 实战 33  
Redux 中的 Reduce 与 Flux 34  
ngrx/store 34  
核心概念 35  
Store 35  
Reducer 37  
Action 38  
添加 ngrx/store 39  
安装 NPM 包 39  
定义主 Store 模块 39  
创建 YouTube 视频 Reducer 41  
将 Reducer 连接到 Store 45  
将 Reducer 连接到组件 46  
总结 49  

第 4 章：创建响应式组件：展示型与容器型 51  
组件简介 52  
HTML 组件 53  
容器/智能组件 54  
获取数据 54  
组合其他组件 55  
有状态组件 56  
处理内部组件的事件与异步操作 57  
`now-playing` 容器组件 59  
展示型/笨拙组件 63  
以 `@Input()` 作为数据提供者 63  
使用 `@Output()` 触发事件 65  
不依赖应用其他部分 66  
ngrx/store 与变更检测策略 67  
创建 `now-playlist-filter` 展示型组件 68  
依赖关系 68  
变更检测模式——`OnPush` 68  
定义 `@Input` 与 `@Output` 69  
使用 Augury 查看组件 70  
检查组件 71  
总结 71  

第 5 章：通过响应式编程理解服务 73  
深入搜索服务 74  
YouTube 搜索服务 75  
YouTube API 工厂 78  
YouTube 视频信息服务 79  
集成搜索与视频数据 81  
微调——管道与视图 82  
添加播放器 88  
创建主播放器服务 88  
播放器组件 91  
连接播放器视图组件 92  
服务的 BDD 测试 94  
测试设置 94  
启动测试套件 94  
总结 98  

第 6 章：使用 ngrx/effects 管理副作用 99  
ngrx/effects 简介 99  
`@Effect()` 装饰器 99  
设置并连接 ngrx/effects 101  
创建第一个 Effect 101  
将逻辑从 `youtube-videos` 组件提取到 Effect 102  
`youtube-videos` 组件的更新 103  
将副作用构建为 Action 103  
副作用：重置视频数组 104  
副作用：使用 YouTube 搜索服务进行搜索 104  
副作用：获取元数据并添加视频 105  
副作用：搜索更多功能 106  
在 Effect 内部从 Store 获取数据 108  
Reducer 重构 108  
更新 Reducer 测试 110  
更新 YouTube 搜索服务测试 112  
将 Store 添加到 Effect 的流中 112  
将非 Observable 转换为 Observable 113  
测试 Effects 115  
必需导入 115  
Effects 的测试环境设置 116  
为 Effects 创建测试用例 117  
Effect 的简单测试 117  
使用 Spy 测试 Effect 118  
使用 Action 创建器测试 Effect 118  
使用 Store 和 Observables 测试 Effects 119  
ngrx/effects 的更多 API 特性 120  
使用 `mergeEffects` 合并 Effects 120  
总结 122  

第 7 章：响应式表单与常见解决方案 123  
深入探究响应式表单 123  
切换到响应式表单 123  
创建响应式搜索表单 124  
使用 `FormBuilder` 创建响应式表单 124  
通过新特性增强表单 126  
添加预设表单控件 126  
响应表单变更 127  
更新副作用 130  
预设值变更时触发搜索 130  
常见解决方案 131  
ngrx/store 选择器 132  
使用 `take()` 操作符显式获取状态 133  
使用 ngrx `store-devtools` 扩展追踪状态 133  
如何使用日志监控器检查 Store 134  
如何使用检查器检查 Store 137  
通过 Store 订阅防止内存泄漏 138  
将 Store 与响应式表单连接 139  
将 Store 的状态同步到本地存储 139  
简化 Action 创建器 140  
使 Reducer 兼容 AOT 141  
ngrx 代码约定 143  
总结 144  

索引 145  

## 内容概览

关于作者 xiii  
关于技术审校 xv  
前言 xvii  

第 1 章：Echoes Player Lite 应用入门 1  
第 2 章：熟悉开发脚手架 13  
第 3 章：使用 ngrx/store 添加状态管理 31  
第 4 章：创建响应式组件：展示型与容器型 51  
第 5 章：通过响应式编程理解服务 73  
第 6 章：使用 ngrx/effects 管理副作用 99  
第 7 章：响应式表单与常见解决方案 123  
索引 145  

## 关于作者与技术审校

**关于作者**  
**关于技术审校**



