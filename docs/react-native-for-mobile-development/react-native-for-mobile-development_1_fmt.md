# React Native 实战

![封面](img/978-1-4842-4454-8_CoverFigure.jpg)

ISBN 978-1-4842-4453-1

电子版 ISBN 978-1-4842-4454-8

[`doi.org/10.1007/978-1-4842-4454-8`](https://doi.org/10.1007/978-1-4842-4454-8)

© 阿克沙特·保罗 与 阿布舍克·纳尔瓦亚 2019

标准 Apress 商标名称、徽标和图像可能出现在本书中。我们并非在每次出现商标名称、徽标或图像时都使用商标符号，而是仅在编辑风格下并为了商标所有者的利益而使用这些名称、徽标和图像，无意侵犯商标。在本出版物中使用商品名称、商标、服务标记和类似术语，即使未被标识为商标，也不应被视为对是否受所有权约束的意见表达。

尽管本书中的建议和信息在出版时被认为是真实准确的，但作者、编辑和出版商均不对可能出现的任何错误或遗漏承担法律责任。出版商对本书所含内容不作任何明示或暗示的保证。

本书通过 `Springer Science+Business Media New York` 在全球图书贸易中发行，地址：233 Spring Street, 6th Floor, New York, NY 10013。电话：1-800-SPRINGER，传真：(201) 348-4505，电子邮件：orders-ny@springer-sbm.com，或访问 www.springeronline.com。`Apress Media, LLC` 是加利福尼亚州的一家有限责任公司，其唯一成员（所有者）是 `Springer Science + Business Media Finance Inc (SSBM Finance Inc)`。`SSBM Finance Inc` 是特拉华州的一家公司。

## 引言

`React` 是截至 2019 年最流行的 `JavaScript` 框架之一。它一经推出便席卷了 `Web` 开发领域，此后在开发者社区中的受欢迎程度与日俱增。

`React Native` 在 2015 年首次推出时更进一步，帮助开发者利用 `JavaScript` 等 `Web` 技术的通用知识构建原生 `iOS` 应用。短短几年间，`React Native` 已成为原生移动开发的重要参与者，而其扩展支持苹果 `iOS` 和谷歌 `Android` 平台则是一项颠覆性的变革。这促使我们编写了本书的第二版，该版全面覆盖两个平台，以帮助您创建出色的 `React Native` 应用。

本书分为十个章节，每一章都教授构建 `React Native` 应用的一个独特方面。在此旅程结束时，我们相信您将成为 `React Native` 的专家级开发者，并能够将您的应用发布到 `Apple App Store` 或 `Google Play Store`。我们从第 1 章对 `React` 的介绍开始，您将学习核心的 `React` 概念，如虚拟 `DOM`、单向数据流、属性（`props`）和状态（`state`），并构建一个小型 `React` 应用。在第 2 章中，我们介绍如何搭建 `React Native` 环境并开始构建一个简单的 `Hello World` 程序。本章还涵盖 `React Native` 项目的结构以及如何调试应用程序。在第 3 章中，我们讨论诸如 `MVC` 的设计模式，以及 `Flux` 和 `Redux` 这类新的编程范式。在本章中，您将学习 `Redux` 的核心概念、如何将 `Redux` 与 `React Native` 结合使用，以及将其整合到 `React Native` 应用中的好处。第 4 章介绍如何借助 `Flexbox` 构建用户界面、使用 `React Navigation` 进行导航，以及一些关键的 `UI` 组件，例如 `TouchableHighlight`、`ListView`、`ScrollView` 等。在第 5 章中，我们阐述如何实现设备功能，包括创建使用地理定位、`MapView`、原生提示框、`WebView` 和深度链接等特性的应用。

第 6 章涵盖任何实际应用的关键特性：与后端服务器的通信。在本章中，您将学习如何使用各种可用的 `React Native` 选项来向服务器发送请求以获取数据，并将数据发布回服务器。在第 7 章中，我们讨论如何访问没有对应 `JavaScript` 库的原生应用程序编程接口（`API`），即构建原生桥接（`Native Bridge`）。这项技能有助于我们充分利用原生 `iOS` 和 `Android` 开发的所有特性。第 8 章介绍如何使用 `Jest` 为我们的 `React Native` 应用编写测试，同时也引入了快照测试。本章还介绍了一种在 `React Native` 世界中常用的静态类型检查工具，名为 `Flow`。在第 9 章中，当您学会如何创建一个功能齐全的 `React Native` 应用后，同样重要的是让用户测试它并将其推送到 `Apple App Store` 和 `Google Play Store`。本章描述了如何利用 `iOS` 和 `Android` 可用的分发系统对 `React Native` 应用进行 `Beta` 测试。我们还介绍了如何为 `iOS` 和 `Android` 创建构建包，这对于向 `Apple App Store` 和 `Google Play Store` 提交应用至关重要。在最后一章，即第 10 章中，您将了解一些流行的 `React Native` 库，以及接下来该往何处去、如何寻求帮助以及如何与出色的 `React Native` 社区保持联系。

总而言之，我们希望在本书结束时，您能充满信心地使用 `React Native` 构建您的下一个移动应用，并同时为 `iOS` 和 `Android` 平台发布它。祝一切顺利！

## 致谢

我们要感谢我们的家人，他们陪伴我们完成了这本书的写作，共同讨论问题，提供建设性反馈，并在我们紧张的日程中给予支持，没有他们，构思这本书是不可能实现的。

此外，我们还要感谢 Louise Corrigan、James Markham 以及 `Apress` 的整个团队。特别感谢 Nancy Chen，她给了我们在本书写作过程中完全的创作自由，有时这花费了比预期更多的时间。写书是一段漫长而艰辛的旅程，但你们让这一切变得如此轻松。

## 关于作者与关于技术审阅者

### 关于作者

### 关于技术审阅者