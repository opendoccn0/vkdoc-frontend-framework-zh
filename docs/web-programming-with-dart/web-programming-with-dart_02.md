# 第 1 部分：入门指南

### 2. 正确配置 Dart

现在您已经了解并掌握了更多关于使用 Dart 及其为您带来的所有实用程序的信息，是时候卷起袖子开始实操了。

我们理解您可能对该语言（例如其语法或特性）尚一无所知，但我们认为，为了让您全面了解该语言及相关工具，以便进行测试，向您展示使用 Dart 时的主要工具非常重要。

`Dart` 极易上手，拥有大量工具和非常强大的 SDK，但最重要的优势是，您只需下载一个简单的压缩 `ZIP` 文件即可开始使用。您需要做的第一件事是获取软件开发工具包（SDK）和代码编辑器（Dart Editor）。在本章中，我们将下载并安装它们，以便更好地熟悉我们新的软件开发环境。然后，我们将打开第一个示例应用程序，仅浏览一下代码。

#### 下载并安装软件

您必须做的第一件事是访问官方 `Dart` 编程语言网站 [`www.dartlang.org`](http://www.dartlang.org/)，获取最新版本的 SDK 和 Dart Editor。如图 2-1 所示的主页会自动检测您的操作系统和版本，以便为您提供直接链接，下载开始使用 `Dart` 所需的一切。

![A978-1-4842-0556-3_2_Fig1_HTML.jpg](img/A978-1-4842-0556-3_2_Fig1_HTML.jpg)

图 2-1. 用于下载工具的 Dartlang.org 主页

点击下载链接，我们将开始下载一个包含 Dart SDK 和 Dart Editor 的压缩 `ZIP` 文件。

下载文件后，您只需解压缩即可。无需安装。您无需遵循任何安装向导步骤，也无需长时间等待安装向导完成其工作，即可畅享您新的开发环境。只需下载，解压到您选择的目录，然后点击 `DartEditor` 应用程序图标即可运行。现在，您已拥有开始使用 `Dart` 所需的一切。

解压下载的文件后，您将看到类似图 2-2 的目录结构。

![A978-1-4842-0556-3_2_Fig2_HTML.jpg](img/A978-1-4842-0556-3_2_Fig2_HTML.jpg)

图 2-2. 解压下载文件后的目录结构

此刻，我们不会深入探讨这些目录的细节，我们只想让您开始接触并尝试 Dart，因此请双击 `Dart Editor` 图标，它将开始运行。

这就是您在使用 Dart 时使用的代码编辑器。它基于 Eclipse，因此如果您了解或之前使用过 Eclipse，会感到非常熟悉。

> **注意**：Dart Editor 是一个基于 Java 的应用程序。您必须安装 Java 6 或更高版本才能使 Dart 正常运行。请访问 [`www.java.com`](http://www.java.com/) 在您的系统上下载并安装 Java。当您首次尝试运行 Dart Editor 但未安装 Java SE 6 运行时，Dart Editor 会提示为您安装 Java。

##### 设置 Dart Editor 的旧版本

如果您之前下载过 Dart Editor，则必须检查您的版本，以便使用最新版本的 Dart SDK 和 Dart Editor。您可以在 Dart Editor 菜单中检查您的 Dart 版本，并选择 `About Dart Editor` 菜单项，如图 2-3 所示。将显示 `About Dart Editor` 对话框，您可以检查您的版本以及是否有其他可用的最新版本。

![A978-1-4842-0556-3_2_Fig3_HTML.jpg](img/A978-1-4842-0556-3_2_Fig3_HTML.jpg)

图 2-3. 获取新的 Dart 版本

点击 `Download update...` 按钮获取最新版本。下载完成后，您可以应用它。

您也可以通过点击右上角的图标来检查您的版本，如图 2-3 所示。此图标是 Dart Editor 首选项的快捷方式。当有新版本可用时，您会在此图标附近看到一个绿色箭头。

点击该图标会显示 `Preferences`（首选项）对话框（图 2-4），并提示有可用更新。

![A978-1-4842-0556-3_2_Fig4_HTML.jpg](img/A978-1-4842-0556-3_2_Fig4_HTML.jpg)

图 2-4. 更新首选项对话框以获取新的 Dart 版本

在此对话框中，您可以通过点击 `Download update...` 按钮获取最新的稳定版 Dart，并且可以选中 `Download updates automatically`（自动下载更新）选项以保持更新。

当最新版本已下载并准备安装时，只需点击 `Apply update`（应用更新）按钮，如图 2-5 所示。

![A978-1-4842-0556-3_2_Fig5_HTML.jpg](img/A978-1-4842-0556-3_2_Fig5_HTML.jpg)

图 2-5. 应用新下载的版本

此操作会将您安装目录中的所有内容替换为刚下载的新版本。无需担心您的 Dart Editor 首选项设置，因为它们都保存在您用户主目录中的不同位置，以防止被覆盖。

为使此更新生效，Dart Editor 在应用更新时会关闭并重新打开，因此请务必小心，并在应用新更新前记得保存您所有的工作。

#### Dart Editor 与软件开发环境

Dart Editor 为您提供了所需的一切；您可以直接在编辑器中查看 SDK。它帮助您开发代码，并允许您运行和测试您的应用程序。

在 Dart 安装目录中，双击可执行文件 `Dart Editor`。应用程序将打开并显示 `Welcome`（欢迎）窗口，如图 2-6 所示。

![A978-1-4842-0556-3_2_Fig6_HTML.jpg](img/A978-1-4842-0556-3_2_Fig6_HTML.jpg)

图 2-6. Dart Editor 欢迎窗口



##### 打开并运行示例

欢迎页面中的`Dart Editor`包含了示例代码。在`Dart`的“演示”部分，只需选择第一个示例，`Dart Editor`便会完成其余操作。

编辑器会显示`Sunflower.dart`的内容（图 2-7），文件视图（左侧面板）则会展示包含`Sunflower`应用程序文件的目录结构。

![A978-1-4842-0556-3_2_Fig7_HTML.jpg](img/A978-1-4842-0556-3_2_Fig7_HTML.jpg)

图 2-7.

`Dart Editor`中第一个示例应用`Sunflower`的初始视图。

我们知道您迫不及待想要开始，那么我们就来看看这个例子是如何运行的。查看`Dart Editor`的工具栏，找到一个绿色的圆形按钮 ![A978-1-4842-0556-3_2_Figb_HTML.jpg](img/A978-1-4842-0556-3_2_Figb_HTML.jpg)。这就是**运行**按钮，用于从`Dart Editor`运行应用程序。

`Sunflower`应用程序是一个网络应用，因此当你点击按钮运行时，该应用会在网络浏览器中运行，就像在运行一个 HTML 网页一样，如图 2-8 所示。

请注意，它并不会打开你默认的网络浏览器，而是会在`Dartium`中打开示例应用。`Dartium`是运行和测试`Dart`应用所必需的网络浏览器。我们将在后面的第 7 章“为 Dart VM 和 Dartium 进行优化”中讨论这个问题。

第一次点击**运行**按钮时，你需要有可用的互联网连接来下载所需的依赖项。

**注意**

`Dartium`是一个非常特定的`Dart`工具。虽然它类似于`Google Chrome`，但请不要将`Dartium`用作你的主要网络浏览器，因为你可能会遇到安全性和稳定性问题。

![A978-1-4842-0556-3_2_Fig8_HTML.jpg](img/A978-1-4842-0556-3_2_Fig8_HTML.jpg)

图 2-8.

运行`Sunflower` Dart 应用的`Dartium`界面

在图 2-8 中，你可以看到一个滑块条。使用鼠标向左或向右拖动向日葵条，你会看到绘制的向日葵随之变化。

恭喜！你已经成功安装了编辑器以及开发、运行和测试应用所需的所有工具。

#### 创建你的第一个应用

既然你已经执行过`Dart Editor`，并尝试打开和运行一个基础示例，那么现在让我们来创建第一个测试应用。你会看到，用`Dart Editor`创建一个新的网络应用或命令行应用是非常简单的。

##### 创建一个网络应用

首先，我们创建一个简单的网络应用。点击按钮 ![A978-1-4842-0556-3_2_Figc_HTML.jpg](img/A978-1-4842-0556-3_2_Figc_HTML.jpg) 来创建新应用（它位于与**运行**按钮类似的工具栏上），或者选择 **文件 ➤ 新建项目**。一个新的窗口会出现（图 2-9），你可以选择要开发的应用类型以及你想为第一个项目命名的名称。你必须选择**Web 应用程序**作为项目类型，并将其命名为`HelloWord`。这与著名的 Hello World!略有不同。

![A978-1-4842-0556-3_2_Fig9_HTML.jpg](img/A978-1-4842-0556-3_2_Fig9_HTML.jpg)

图 2-9.

用于创建新应用的“新建项目”对话框

一旦你选择了想要创建的应用类型，`Dart Editor`将生成一个基本结构和小段示例代码。这使得开始编码变得更加容易。最后点击**完成**，你就会看到新项目及其内容和示例代码，如图 2-10 所示。

![A978-1-4842-0556-3_2_Fig10_HTML.jpg](img/A978-1-4842-0556-3_2_Fig10_HTML.jpg)

图 2-10.

你的第一个`Dart`网络应用：`HelloWord`

`Dart Editor`已自动为这个新的网络应用创建了基本的目录结构和一小段示例代码。尽管你可能不完全理解所有的示例代码，但我们将会提及最重要的部分，以帮助你熟悉基础知识。

在这段示例代码中，你可以看到一个`import`语句，它导入了`dart:html`库以处理 HTML（因为它是一个网络应用），并创建了两个不同的方法。

`main`方法将是所有应用正常运行所需的唯一且必需的方法，另一个是`reverseText`方法。具体来说，这个方法获取位于`helloword.html`文件中的一个 DOM DIV 元素的文本，将其反转，然后再将其设置回`#sample_text_id` DIV 元素中。

点击工具栏上的**运行**按钮，观察`Dartium`如何运行这个新应用。在图 2-11 中，点击“点击我！”项目，看看每次点击时文本是如何变化的。

![A978-1-4842-0556-3_2_Fig11_HTML.jpg](img/A978-1-4842-0556-3_2_Fig11_HTML.jpg)

图 2-11.

你的第一个在`Dartium`上运行的`Dart Editor`网络项目

##### 创建命令行应用

现在你已经看过了第一个简单的网络项目示例并分析了示例代码，我们将创建一个不同类型的项目。

点击**新建项目**按钮来创建一个新应用，这次在**新建项目**窗口（图 2-12）中，选择**命令行应用程序**。

![A978-1-4842-0556-3_2_Fig12_HTML.jpg](img/A978-1-4842-0556-3_2_Fig12_HTML.jpg)

图 2-12.

你的新命令行应用

同样地，`Dart Editor`会生成示例内容和目录结构，让我们的开发体验更舒适、更有趣。点击**完成**按钮来查看我们新的命令行项目，如图 2-13 所示。

![A978-1-4842-0556-3_2_Fig13_HTML.jpg](img/A978-1-4842-0556-3_2_Fig13_HTML.jpg)

图 2-13.

`Dart Editor`显示我们的命令行应用项目

在这种情况下，示例代码更简单，没有导入任何库，只有一个`main`方法；你知道这是任何`Dart`应用必需且关键的方法，其中包含一条“Hello, World!”的消息。

再次点击**运行**按钮来运行你的命令行应用。现在不会再打开`Dartium`来显示命令行应用的结果，而是由`Dart Editor`负责在一个与你正在运行的文件同名的特定窗口中显示命令行应用的输出信息，如图 2-14 所示。

![A978-1-4842-0556-3_2_Fig14_HTML.jpg](img/A978-1-4842-0556-3_2_Fig14_HTML.jpg)

图 2-14.

在`Dart Editor`上运行示例命令行应用的结果

你可以在`Dart Editor`中看到命令行应用的输出，因为它是一个开发环境，允许你运行和调试应用。一旦你开发完成命令行应用，就可以直接在目标系统上运行，而无需`Dart Editor`。

转到你的命令行应用文件夹，使用这个简单的命令在你的系统中运行应用。

```
$ cd /path/to/your/command-line/application
$ /path/to/your/dart/installation/folder/dart-sdk/bin/dart hellocommand.dart
```

将这些路径替换为你系统中的路径。在我们的具体情况下，这些命令将是：

```
$ cd /Users/moisesbelchin/dart/HelloCommand/bin/
$ /Applications/dart/dart-sdk/bin/dart hellocommand.dart
```

如图 2-15 所示，这将是我们命令行应用的输出结果。

![A978-1-4842-0556-3_2_Fig15_HTML.jpg](img/A978-1-4842-0556-3_2_Fig15_HTML.jpg)

图 2-15.

示例 Dart 命令行应用的输出

#### 总结

在本章中，我们学习了：

*   如何下载、解压并运行我们的新开发环境
*   如何从旧版本的`Dart Editor`升级
*   如何运行`Dart Editor`并从欢迎视图打开应用示例
*   如何运行网络应用
*   如何从`Dart Editor`运行命令行应用
*   如何使用系统终端运行`Dart`命令行应用

### 第二部分
Dart 工具



### 3. 充分利用 Dart 编辑器

一门优秀的编程语言不仅需要简洁、方便、快捷的语法，或拥有能实现你能想象到的任何功能的出色库，还必须具备完善的文档、庞大的社区支持，以及一套让你在开发该语言时感到舒适的强大工具。

当你第一次接触一门新的编程语言时，你希望看到一些代码示例，了解其特性和优势，最重要的是，你希望能立即开始使用这门新语言进行工作。

在第 2 章中，我们描述了如何使用 Dart 来实现这一目标。你还学习了如何下载和安装包含所有工具和 SDK 的 Dart 编辑器。此外，你还可以通过 Dart 来玩一些示例并创建自己的小型应用。

现在，我们将深入探讨这些工具的使用。本章内容比书中其他章节稍长一些，因为我们将深入向你展示代码编辑器，这是你始终会使用的主要工具。

在本章中，我们将详细了解代码编辑器以及其他应用程序，例如编译、包管理和文档生成。

#### Dart 编辑器详解

Dart 编辑器是你大部分时间都会使用的 Dart 代码文件编辑器。如果你之前使用过 Eclipse 开发环境或其任何“同类产品”（如 Aptana Studio、Zend Studio 等），那么你很幸运！Dart 编辑器是 Eclipse 环境的轻量级版本，如图 3-1 所示。

Dart 开发团队选取了一个 Eclipse 版本，移除了他们认为多余的所有内容，并创建了包含开发、调试和运行 Dart 应用所必需工具的 Dart 编辑器。如果你对 Eclipse 一无所知，也不用担心，你将在几分钟内学会如何使用它，并了解它有多么强大和实用。

![A978-1-4842-0556-3_3_Fig1_HTML.jpg](img/A978-1-4842-0556-3_3_Fig1_HTML.jpg)

图 3-1. Dart 编辑器的第一印象

让我们浏览一下这个新开发环境，以便你熟悉它。你会发现它非常简单且强大。首次打开 Dart 编辑器时，你会看到三个主要区域：左侧、顶部和右侧。在顶部，你会看到菜单栏，其中包含指向主要编辑器选项的一些快捷方式（图 3-2）。

![A978-1-4842-0556-3_3_Fig2_HTML.jpg](img/A978-1-4842-0556-3_3_Fig2_HTML.jpg)

图 3-2. 顶部菜单栏

左侧是文件视图（图 3-3）。在该区域，你可以看到已打开的项目及其目录和文件。你还可以看到 Pub 已安装的包和 SDK。

![A978-1-4842-0556-3_3_Fig3_HTML.jpg](img/A978-1-4842-0556-3_3_Fig3_HTML.jpg)

图 3-3. 左侧面板文件视图

在右侧，首次打开 Dart 编辑器时，你会看到欢迎页面，如图 3-4 所示。你可能还记得，我们在前一章中使用它打开并体验了一些示例。

![A978-1-4842-0556-3_3_Fig4_HTML.jpg](img/A978-1-4842-0556-3_3_Fig4_HTML.jpg)

图 3-4. 用于打开和观看 Dart 运行的欢迎视图

在本章后面，我们将了解 Dart 编辑器的所有视图，以及如何在 Dart 编辑器中对它们进行配置。目前，这个概述已经足够了。

#### 打开一些示例

我们已经拥有了开发工具并进行了初步查看，那么让我们开始在欢迎页面上玩一些示例吧。欢迎页面显示了一些 Dart 示例。如果你点击其中任何一个，就可以打开它们并开始了解 Dart 的潜力。你可以看到一些 Dart 代码示例以及 Dart 应用的结构，包括它们的目录和最重要的文件。如图 3-5 所示，我们将打开 Sunflower 示例，看看 Dart 如何与 DOM 交互以及 Dart 如何使用 Canvas2D。

![A978-1-4842-0556-3_3_Fig5_HTML.jpg](img/A978-1-4842-0556-3_3_Fig5_HTML.jpg)

图 3-5. 打开 Sunflower 演示

点击示例的标题，查看应用如何在文件视图中显示（图 3-6）。

![A978-1-4842-0556-3_3_Fig6_HTML.jpg](img/A978-1-4842-0556-3_3_Fig6_HTML.jpg)

图 3-6. Dart 编辑器加载第一个 Dart 演示 Sunflower

在左侧面板上，你将看到应用的文件和目录。在右侧，你将看到此应用的主 Dart 文件。每次双击一个文件，它就会在右侧区域显示。

注意：在文件视图中，你还可以查看系统上已安装的包以及完整的 Dart SDK。这是 Dart 的优势之一，因为你无需离开工作区即可浏览和学习 Dart SDK。

正如你在本例中所见，Dart 应用有一个 `web` 目录，其中包含 `.dart` 文件（Dart 代码文件）、`.html` 文件（应用的 HTML 文件）和 `.css` 文件（包含应用模板样式定义的文件）。

此外，你还可以在此目录中存储应用所需的静态文件，例如图像、视频和音乐。

显然，你可以根据自己的想法更好地组织文件和目录。例如，如果你有大量 `css` 文件，可以创建一个 `CSS` 目录并将它们放入其中。或者，如果你有大量图像，可以创建所有你需要的目录来妥善组织它们。

如图 3-7 所示，Dart 应用有一个名为 `pubspec.yaml` 的特殊文件，其中将定义我们应用所需的所有包。Dart 编辑器会自动处理这些包。它会找到它们，下载它们，并使它们可供使用。下载的包将在每个应用的 `packages` 目录中可用。稍后我们将详细了解如何创建和配置这个特殊文件。

![A978-1-4842-0556-3_3_Fig7_HTML.jpg](img/A978-1-4842-0556-3_3_Fig7_HTML.jpg)

图 3-7. Sunflower 中使用的 `pubspec.yaml` 和包

点击顶部菜单栏上的图标 ![A978-1-4842-0556-3_3_Figa_HTML.jpg](img/A978-1-4842-0556-3_3_Figa_HTML.jpg)。你将看到 Dart 编辑器打开一个新的浏览器窗口，名为 Dartium，Sunflower 示例将在此运行（图 3-8）。

![A978-1-4842-0556-3_3_Fig8_HTML.jpg](img/A978-1-4842-0556-3_3_Fig8_HTML.jpg)

图 3-8. Sunflower 在 Dartium 上运行

如果你稍微移动一下位于示例底部的条，你会看到图形如何增大或减小。



#### 创建应用程序

您已从 Dart Editor 欢迎页面打开了其中一个示例应用程序，并了解了 Dart 应用程序的组织方式。现在，我们将创建第一个示例应用程序。

在欢迎页面中，您会看到“创建应用程序”的选项。点击该选项，您将创建一个新的应用程序，如图 3-9 所示。您也可以通过菜单栏的“文件 ➤ 新建项目”来访问此功能。

![A978-1-4842-0556-3_3_Fig9_HTML.jpg](img/A978-1-4842-0556-3_3_Fig9_HTML.jpg)

图 3-9. 创建您的第一个 Dart 应用程序

当您选择“创建一个新项目”选项时，会弹出一个对话框。在此对话框中，您必须输入新项目的名称。在本例中，我们选择了 `first_test`。然后，选择项目的目标文件夹，Dart Editor 默认会推荐一个。最后，您必须从示例内容框架中选择应用程序类型。在此特定情况下，我们将选择“Web 应用程序”。

**注意**：如您所见，Dart 允许您创建不同类型的应用程序，包括 Web 应用程序、命令行应用程序、您自己的库（包模板）、Chrome 打包应用程序以及使用 Polymer 库的 Web 应用程序。我们将在下一节中介绍所有这些类型的应用程序。

一旦您选择了所有必需的信息，Dart Editor 就会创建您的第一个示例应用程序，其中包括基本的目录结构、`pubspec.yaml` 文件以及包含所需包的目录。此外，Dart Editor 还会创建主要的 HTML 和 Dart 代码文件，如图 3-10 所示。快速浏览代码，您会发现它导入了管理 Web 文档 DOM 所需的 `dart:html` 库。它还创建了两个方法：`main`（此方法是 Dart 应用程序的入口点）和 `reverseText`。此方法会将文本字符串反转。

![A978-1-4842-0556-3_3_Fig10_HTML.jpg](img/A978-1-4842-0556-3_3_Fig10_HTML.jpg)

图 3-10. 第一个测试应用程序的代码

首次加载 `first_test` 示例应用程序时，Dart Editor 会自动运行 Pub（Dart 包管理器），以下载 `pubspec.yaml` 中定义的必需包。Pub 的输出以及其他 Dart 工具的输出将显示在“工具输出”视图中（图 3-11）。此视图仅在 Dart 工具正在运行且有信息显示时才会出现，但如果您想查看 Dart 工具的所有信息，可以轻松地将其固定。我们将在后续章节中介绍如何管理和组织视图。

![A978-1-4842-0556-3_3_Fig11_HTML.jpg](img/A978-1-4842-0556-3_3_Fig11_HTML.jpg)

图 3-11. Dart Editor 自动运行 Pub 以下载必需的包

#### Dart Editor 选项和主视图

您现在已经熟悉了新的开发环境，知道如何打开演示和创建自己的应用程序。在继续测试或调试新应用程序之前，是时候了解 Dart Editor 的所有功能了，包括其视图和配置选项。

如图 3-12 所示，Dart Editor 有许多视图、窗口和选项，但不必担心。目前我们只是想向您展示所有可用的选项。稍后，您可以根据需要配置它们，并将所需的视图添加到简单或更复杂的布局中。

![A978-1-4842-0556-3_3_Fig12_HTML.jpg](img/A978-1-4842-0556-3_3_Fig12_HTML.jpg)

图 3-12. Dart Editor 选项和视图

首先，我们将回顾 Dart Editor 的所有选项及其三个主要区域。稍后您将了解到，您可以拥有更多区域。在图 3-13 中，您可以看到位于顶部菜单栏中的 Dart Editor 通用选项。

![A978-1-4842-0556-3_3_Fig13_HTML.jpg](img/A978-1-4842-0556-3_3_Fig13_HTML.jpg)

图 3-13. Dart Editor 顶部菜单栏选项和功能

![A978-1-4842-0556-3_3_Figb_HTML.jpg](img/A978-1-4842-0556-3_3_Figb_HTML.jpg) 使用此选项可以创建新项目。

![A978-1-4842-0556-3_3_Figc_HTML.jpg](img/A978-1-4842-0556-3_3_Figc_HTML.jpg) 保存当前活动并打开的文件。

![A978-1-4842-0556-3_3_Figd_HTML.jpg](img/A978-1-4842-0556-3_3_Figd_HTML.jpg) 保存所有已打开的文件。

![A978-1-4842-0556-3_3_Fige_HTML.jpg](img/A978-1-4842-0556-3_3_Fige_HTML.jpg) 切换到上一个文件。

![A978-1-4842-0556-3_3_Figf_HTML.jpg](img/A978-1-4842-0556-3_3_Figf_HTML.jpg) 切换到下一个文件。

这些箭头可以让您在所有打开的文件之间切换。当您打开多个文件时，箭头旁边会有一个下拉菜单，允许您查看所有下一个或上一个打开的文件，并直接跳转到您选择的文件。

![A978-1-4842-0556-3_3_Figg_HTML.jpg](img/A978-1-4842-0556-3_3_Figg_HTML.jpg) 这是我们熟悉的圆形绿色按钮，用于运行 Dart 应用程序。

![A978-1-4842-0556-3_3_Figh_HTML.jpg](img/A978-1-4842-0556-3_3_Figh_HTML.jpg) 当您正在运行和调试应用程序时，此按钮将处于活动状态，它可以让您从当前断点继续运行应用程序到下一个断点或程序结束。

![A978-1-4842-0556-3_3_Figi_HTML.jpg](img/A978-1-4842-0556-3_3_Figi_HTML.jpg) 此按钮可让您暂停正在运行的应用程序。

![A978-1-4842-0556-3_3_Figj_HTML.jpg](img/A978-1-4842-0556-3_3_Figj_HTML.jpg) 如果您想结束正在运行的应用程序，请使用此按钮。

当您设置了断点并希望逐步调试应用程序时，接下来的按钮将被激活。别担心，我们将在后续章节中详细讨论这一点。

![A978-1-4842-0556-3_3_Figk_HTML.jpg](img/A978-1-4842-0556-3_3_Figk_HTML.jpg) **步入**按钮允许您进入当前行所在的函数或方法。您将跳转到此函数或方法中。一旦进入，您可以逐过程或再次步入此函数或方法中的各行。

![A978-1-4842-0556-3_3_Figl_HTML.jpg](img/A978-1-4842-0556-3_3_Figl_HTML.jpg) **逐过程**按钮允许您继续执行到下一行。无论此行中包含什么函数或方法，它都会执行，然后 Dart Editor 会继续执行到下一行。

![A978-1-4842-0556-3_3_Figm_HTML.jpg](img/A978-1-4842-0556-3_3_Figm_HTML.jpg) **跳出**将使您执行完当前所在的函数或方法体，并立即跳转到 return 语句结束后的下一行代码。

![A978-1-4842-0556-3_3_Fign_HTML.jpg](img/A978-1-4842-0556-3_3_Fign_HTML.jpg) **丢弃到帧**是一个特殊按钮。利用此功能，您可以回到之前的状态。您可以简单地跳转到堆栈帧中您之前所在的位置。因此，您可以从方法的入口点开始调试。如果您单击前面的方法调用，然后再次单击“丢弃到帧”按钮，您甚至可以回到该前面的方法调用。



![A978-1-4842-0556-3_3_Figo_HTML.jpg](img/A978-1-4842-0556-3_3_Figo_HTML.jpg)  `Toggle Mark Occurrences` 是一个非常有用的功能。它能够高亮显示当前文件中你正在查找的某个词的所有出现位置。当你有一个非常大的代码文件时，Dart Editor 可以帮助你快速找到你正在寻找的内容。

![A978-1-4842-0556-3_3_Figp_HTML.jpg](img/A978-1-4842-0556-3_3_Figp_HTML.jpg) `Omnibox` 搜索是一个特殊的搜索引擎，可以让你在一个地方找到所有你需要的内容。它可以让你找到你输入术语的出现位置、是谁声明了这个术语、以及谁使用了这个术语。此外，这个`omnibox`搜索功能还会在 Dart SDK 类型中进行搜索。

如果你正在查找一个`"String"`术语，`omnibox`搜索将会显示我们之前提到的三种不同类型的搜索结果（图 3-14），以及 SDK 中与该词匹配的所有类型。如果找到了内容，它会显示找到该内容所在的库。

![A978-1-4842-0556-3_3_Fig14_HTML.jpg](img/A978-1-4842-0556-3_3_Fig14_HTML.jpg)

图 3-14. 正在运行的 Omnibox 搜索，显示“String”类型及其所在的库

![A978-1-4842-0556-3_3_Figq_HTML.jpg](img/A978-1-4842-0556-3_3_Figq_HTML.jpg) 通过点击此按钮，你可以向开发团队发送关于 Dart Editor 的反馈。你也可以使用此功能报告错误。通过此选项报告的错误将发布在位于 [`www.dartbug.com`](http://www.dartbug.com/) 的公开问题追踪器中。你可以将你的电子邮件添加到反馈或错误报告中，以便获取该错误的抄送。

如果你选择此选项来报告错误，你可以附上截图和附加信息，以帮助开发团队处理错误。

![A978-1-4842-0556-3_3_Figr_HTML.jpg](img/A978-1-4842-0556-3_3_Figr_HTML.jpg) 扳手按钮是 Dart Editor 偏好设置和更新器功能的快捷方式。当有新的 Dart Editor 更新可用时，你会在此按钮附近看到一个绿色和白色的箭头，表示有新的更新可供下载和安装。

注意

如果你将鼠标悬停在这些按钮中的任何一个上，你会看到一个工具提示，显示选项的名称和键盘快捷键。例如，要在 Omnibox 搜索中开始搜索一个术语，你只需要在 MacOS 上输入 `CMD+3`，或在 Windows 上输入 `Ctrl+3`。

在右侧面板中提供辅助工具是非常常见的，因此 Dart Editor 被划分为三个主要区域：左侧是文件视图，中间是 Dart 代码文件，右侧是用于帮助你进行开发和调试的附加视图。

在我们完整的 Dart Editor 示例截图（图 3-13）中，我们向你展示了调试器视图和工具输出视图。你可以使用这种特定的配置，或者添加适合你需求的附加视图。我们将使用这种特定的配置来向你展示调试器视图的选项，以及如何堆叠你需要的所有视图（图 3-15）。

![A978-1-4842-0556-3_3_Fig15_HTML.jpg](img/A978-1-4842-0556-3_3_Fig15_HTML.jpg)

图 3-15. 调试器和工具输出视图

正如我们之前看到的，在调试器视图中，你有主要调试功能的快捷键。包括恢复、暂停和停止按钮。以及带有逐步进入、单步跳过和逐步返回按钮的逐步调试按钮。此外，在这个视图中，你可以找到以下这些新的功能按钮。

![A978-1-4842-0556-3_3_Figs_HTML.jpg](img/A978-1-4842-0556-3_3_Figs_HTML.jpg) 此按钮将显示一个名为“断点视图”的特殊视图，其中包含你在代码文件中设置的所有断点。我们稍后会看到这个视图。

![A978-1-4842-0556-3_3_Figt_HTML.jpg](img/A978-1-4842-0556-3_3_Figt_HTML.jpg) 对象检查器按钮将显示一个新视图，其中包含关于任何对象的所有信息，如图 3-16 所示。

![A978-1-4842-0556-3_3_Fig16_HTML.jpg](img/A978-1-4842-0556-3_3_Fig16_HTML.jpg)

图 3-16. 在对象检查器中检查一个`String`对象

![A978-1-4842-0556-3_3_Figu_HTML.jpg](img/A978-1-4842-0556-3_3_Figu_HTML.jpg) `Show expressions` 按钮将显示一个新的特殊视图，你可以在其中添加任何你在调试过程中需要评估或执行的变量、对象、函数、方法或语句（图 3-17）。

![A978-1-4842-0556-3_3_Fig17_HTML.jpg](img/A978-1-4842-0556-3_3_Fig17_HTML.jpg)

图 3-17. 在调试应用程序时使用表达式

只需点击 `Add new expression` 按钮来添加一个新表达式，你将立即看到表达式的结果。在图 3-17 中，我们添加了一个变量来查看其内容，进行了一些比较，并使用了一些字符串对象的方法，即 `length` 和 `split`。字符串的 `length` 方法将返回字符串的长度。字符串的 `split` 方法将根据你指定的分隔符拆分字符串，并返回一个元素列表。我们将在本书的后面深入探讨所有这些方法。

![A978-1-4842-0556-3_3_Figv_HTML.jpg](img/A978-1-4842-0556-3_3_Figv_HTML.jpg) `Show logical structure` 会在你调试应用程序时，向你展示你需要知道的关于任何对象的信息。你不需要知道一个 `List` 对象的内部表示；你需要知道列表中有多少个元素，以及每个元素包含什么。激活此选项后，你将看到这类信息，而不是对象的内部表示。

![A978-1-4842-0556-3_3_Figw_HTML.jpg](img/A978-1-4842-0556-3_3_Figw_HTML.jpg) 当使用 `Source Maps` 按钮时，你可以在出现问题后查看原始的代码行。正如我们提到的，并且将在下一节中看到的那样，你可以将你的应用程序从 Dart 编译为 JavaScript 以便分发。当你编译应用程序时，会生成一个 `.map` 文件，这个 `.map` 文件帮助 Dart Editor 从一行编译后的代码转换回原始的代码行。例如，你原始代码中的第 42 行，在编译后的代码中可能是第 1456 行。

在之前的图和我们的完整示例截图中，我们向你展示了一个底部区域，我们在其中放置了对象检查器、表达式视图和断点视图。正如我们将要教你的，你可以轻松地配置你的视图，并将它们放置在任何你想要的地方。现在让我们谈谈断点视图，如图 3-18 所示，其中包含了我们的完整 Dart Editor 示例截图。

![A978-1-4842-0556-3_3_Fig18_HTML.jpg](img/A978-1-4842-0556-3_3_Fig18_HTML.jpg)

图 3-18. 断点视图

断点视图将显示你在文件中设置的所有断点，你可以看到项目名称、文件名以及断点所在的行。通过点击这个断点，你将跳转到这个项目、文件和行。

![A978-1-4842-0556-3_3_Figx_HTML.jpg](img/A978-1-4842-0556-3_3_Figx_HTML.jpg) `Remove breakpoint` 按钮将移除你选中的断点。

![A978-1-4842-0556-3_3_Figy_HTML.jpg](img/A978-1-4842-0556-3_3_Figy_HTML.jpg) `Remove all breakpoints` 按钮将清空断点视图，并移除你在代码中设置的所有断点。

我们想向你展示所有视图中都存在的三个特殊按钮：关闭、最小化和最大化按钮。我们稍后将讨论每个视图以及如何配置它们以充分利用 Dart Editor 并改进你的开发。



##### 大纲视图附加按钮

大纲视图是一个你会经常使用的视图，值得深入了解。它有几个附加按钮（图 3-23），可让你管理此视图，并使你的工作更轻松，尤其是在处理大型文件时。

![A978-1-4842-0556-3_3_Fig23_HTML.jpg](img/A978-1-4842-0556-3_3_Fig23_HTML.jpg)

图 3-23. 大纲视图的附加按钮

![A978-1-4842-0556-3_3_Figaf_HTML.jpg](img/A978-1-4842-0556-3_3_Figaf_HTML.jpg) **隐藏非公开成员按钮**是一个开关按钮，用于隐藏或显示类的非公开成员。

![A978-1-4842-0556-3_3_Figag_HTML.jpg](img/A978-1-4842-0556-3_3_Figag_HTML.jpg) **排序按钮**可让你按字母顺序排序大纲中的所有内容，从而轻松找到方法、常量或实例变量。

![A978-1-4842-0556-3_3_Figah_HTML.jpg](img/A978-1-4842-0556-3_3_Figah_HTML.jpg) **全部展开按钮**将展开大纲视图中的所有类。

![A978-1-4842-0556-3_3_Figai_HTML.jpg](img/A978-1-4842-0556-3_3_Figai_HTML.jpg) **全部折叠按钮**将折叠大纲视图中的所有类。

##### 问题视图附加按钮

如你所知，项目中所有问题都会显示在此窗口中，该窗口拥有非常有趣的按钮，如图 3-24 所示。这些按钮是开关按钮，这意味着你可以激活/停用它们以显示或隐藏提示和任务。

![A978-1-4842-0556-3_3_Fig24_HTML.jpg](img/A978-1-4842-0556-3_3_Fig24_HTML.jpg)

图 3-24. 问题视图的附加按钮

![A978-1-4842-0556-3_3_Figaj_HTML.jpg](img/A978-1-4842-0556-3_3_Figaj_HTML.jpg) **显示提示**将会显示 Dart Editor 给出的建议，而不仅仅是错误。

![A978-1-4842-0556-3_3_Figak_HTML.jpg](img/A978-1-4842-0556-3_3_Figak_HTML.jpg) **显示任务**将会显示你添加到代码中的任务。若想向你的代码添加任务，只需编写一行包含 `TODO` 字样的注释即可。

![A978-1-4842-0556-3_3_Fig25_HTML.jpg](img/A978-1-4842-0556-3_3_Fig25_HTML.jpg)

图 3-25. 向 Dart Editor 问题视图添加任务

![A978-1-4842-0556-3_3_Figal_HTML.jpg](img/A978-1-4842-0556-3_3_Figal_HTML.jpg) 通过点击**聚焦当前项目按钮**，你可以仅查看活动项目的错误、提示和任务。如果你停用此按钮，你将看到你在 Dart Editor 中打开的所有项目的错误、提示和任务。

##### 设置视图

现在你已经了解了 Dart Editor 中主要的可用视图。我们将教你如何配置视图以创建一个舒适的工作区。

当你在 Dart Editor 中通过“工具”菜单选择一个视图时，它可能会出现在 Dart Editor 的左侧、右侧或底部。这种布局可能会带来问题，因为你最终会得到一个混乱的工作区。好消息是，你可以根据需要和喜好配置和放置你的视图。你只需单击视图的名称选项卡，并将其拖到编辑器的任何其他部分即可。你将看到如何将每个视图锚定到右侧、左侧或底部区域（图 3-26）。

当你单击视图的名称选项卡并拖动它时，Dart Editor 会显示一个箭头，指示所选视图的放置位置。

![A978-1-4842-0556-3_3_Fig26_HTML.jpg](img/A978-1-4842-0556-3_3_Fig26_HTML.jpg)

图 3-26. 将视图锚定到底部和右侧面板

#### 运行应用程序

如前所述，要在 Dart Editor 中运行应用程序，你可以按下绿色的运行应用程序按钮，在 MacOS 上按 `CMD + R`，在 Windows 上按 `Ctrl + R`，或单击菜单“运行” ➤ “运行”。你还可以将鼠标悬停在应用程序的主 Dart 文件上，如图 3-36 所示，右键单击，然后选择“在 Dartium 中运行”。

![A978-1-4842-0556-3_3_Fig36_HTML.jpg](img/A978-1-4842-0556-3_3_Fig36_HTML.jpg)

图 3-36. 使用上下文菜单运行应用程序

使用上述任何一种方法，你在 Dart Editor 中打开的 Dart 应用程序都将在 Dartium 上运行。

> **注意：** Dartium 是用于运行 Dart 应用程序的默认 Web 浏览器，因为它集成了 Dart 虚拟机。这允许更快的开发迭代，无需在每次更改后编译。

##### 这个示例应用是如何运行的？

当你启动应用程序时，Dart 会查找与此 Web 应用程序关联的 HTML 文件。它将加载此文件以及此 HTML 文件中引用的所有文件（图 3-37），因此它将加载 `.dart`、样式文件（`.css`）、图片和视频。

![A978-1-4842-0556-3_3_Fig37_HTML.jpg](img/A978-1-4842-0556-3_3_Fig37_HTML.jpg)

图 3-37. 主 HTML 文件

在我们的第一个测试应用程序中，Dart 还会加载浏览器包，因为这是正确运行我们应用程序所必需的，并且我们已经在 HTML 文件中调用了它。在加载 HTML 文件后，Dart Editor 会加载对 Dart 文件的引用。

> **注意：** 我们在 `script` 标签中使用 `async` 来加速初始加载。

在此示例中，Dart 加载了文件 `first_test.dart` 并开始执行此文件中的 `main` 方法。

```dart
import 'dart:html';

void main() {
  querySelector("#sample_text_id")
    ..text = "Click me!"
    ..onClick.listen(reverseText);
}
```

`main` 方法从 `first_test.html` 文件中获取段落元素（`<p></p>`）`sample_text_id`。将其文本设置为“Click me!”，并将 `reverseText` 方法的执行绑定到点击事件。

当你点击 `<p id="sample_text_id">Click me !</p>` 元素时，`reverseText` 方法会被执行。

```dart
void reverseText(MouseEvent event) {
  var text = querySelector("#sample_text_id").text;
  var buffer = new StringBuffer();
  for (int i = text.length - 1; i >= 0; i--) {
    buffer.write(text[i]);
  }
  querySelector("#sample_text_id").text = buffer.toString();
}
```

此方法将 `<p></p>` 元素的文本反转，然后将其重新设置到段落元素 `<p id="sample_text_id"></p>` 中。



##### 高级示例

现在你已经掌握了 Dart Editor 的所有功能、选项和偏好设置，打开了一些示例，并创建了自己的测试应用，我们希望通过高级示例向你展示 Dart 的全部威力。如果回到欢迎页面，你可以使用**工具**菜单并选择**欢迎页面**。在 Dart 演示部分有一个名为“Pop, Pop, Win!”的应用程序，另一个名为“Dartiverse Search”。作为简要介绍，我们想向你展示 Dart 能做什么，包括语言本身以及你将使用的工具。准备好了吗？让我们从“Pop, Pop, Win!”开始。在 Dart Editor 中打开欢迎页面，选择**工具** ➤ **欢迎页面**，然后选择“Pop, Pop, Win!”演示（图 3-38），即可将所有文件加载到 Dart Editor 中。

![A978-1-4842-0556-3_3_Fig38_HTML.jpg](img/A978-1-4842-0556-3_3_Fig38_HTML.jpg)

图 3-38. 选择并打开“Pop, Pop, Win!”演示

打开后，你将看到此应用程序的规模（图 3-39），以及它们如何组织和结构化代码以及其他元素，例如音频和图像。

![A978-1-4842-0556-3_3_Fig39_HTML.jpg](img/A978-1-4842-0556-3_3_Fig39_HTML.jpg)

图 3-39. “Pop, Pop, Win!”演示的目录和文件结构

如您所见，有许多库和类来支撑这个精彩的应用。别害怕；现在，让我们先享受这个游戏。

点击**运行应用程序**按钮，观察游戏加载。然后你只需点击想要引爆的气球即可（图 3-40）。其操作类似于流行的“扫雷”游戏。

![A978-1-4842-0556-3_3_Fig40_HTML.jpg](img/A978-1-4842-0556-3_3_Fig40_HTML.jpg)

图 3-40. 玩“Pop, Pop, Win!”Dart 演示

游戏效果非常棒：飞镖飞行的轨迹、爆炸的气球、音效以及其他细节都制作得非常精细。这表明，借助 Dart 以及 HTML5 和 CSS3 的新特性，在原生 Web 平台上开发游戏是完全可行的。

现在我们来看看 Dartiverse Search 示例，它使用 Dart 运行一个 http 服务器，并显示一个带有搜索框的主页，用于在 StackOverflow 和 GitHub 上查找与 Dart 相关的术语。起初看起来非常简单，但这个示例的强大之处在于展示了 Dart 在服务器端开发中同样有用。要运行此示例，请打开 `bin/server.dart` 文件，然后选择**工具** ➤ **Pub build (生成 JS)**（图 3-41）。

![A978-1-4842-0556-3_3_Fig41_HTML.jpg](img/A978-1-4842-0556-3_3_Fig41_HTML.jpg)

图 3-41. 为 Dartiverse Search 演示运行 Pub Build 命令

当 Pub Build 命令完成后，点击**运行应用程序**按钮。几秒钟后，你将在输出视图中看到以下初始消息（图 3-42）。

`INFO: 2014-09-01 16:05:40.791: Search server is running on 'http://127.0.0.1:9223/'`

![A978-1-4842-0556-3_3_Fig42_HTML.jpg](img/A978-1-4842-0556-3_3_Fig42_HTML.jpg)

图 3-42. 运行 Dartiverse Search 演示

这告诉你服务器正在 `http://127.0.0.1:9223/` 地址上运行。打开你的浏览器并加载此 URL。你将看到一个带有搜索框的屏幕，用于定位与 Dart 相关的资源。

我们搜索了术语“server dart”，以查找更多关于 Dart 在服务器端的信息，以下是找到的资源（图 3-43）。

![A978-1-4842-0556-3_3_Fig43_HTML.jpg](img/A978-1-4842-0556-3_3_Fig43_HTML.jpg)

图 3-43. 在 Dartiverse Search 演示中搜索“server dart”

#### 调试应用程序

我们已经向你展示了用 Dart 编写的高级示例，并且你已经知道如何在 Dartium 中创建和运行自己的 Web 项目。但是你对 Dart 语法仍然一无所知。是时候向你展示如何调试你的应用程序了。

让我们进入下一个层次。我们将通过向 `reverseText` 方法添加一些新的简单功能来修改我们的第一个测试应用程序。正如你所看到的，它会在你点击文本段落时将其反转。

如果我们为这个示例添加一些颜色，你觉得怎么样？想法是每次点击段落时，为文本段落添加一个背景颜色。

在 HTML 文件中有一个名为 `<div id="sample_container_id"></div>` 的元素，它是段落的容器。

我们将使用 DOM 方法 `document.querySelector` 检索此元素，并更改其 `backgroundColor` 属性。

这是我们新的应用程序。

```
import 'dart:html';
import 'dart:math'; // Math library necessary for Random functions.

void main() {
  querySelector("#sample_text_id")
    ..text = "Click me!"
    ..onClick.listen(reverseText);
}

void reverseText(MouseEvent event) {
  // Change container background color
  var list = ['#5a82d7', '#d35a5a', '#d75a5a' , '#5ad7d5', '#5ad773', '#d7cf5a'];
  var index = new Random().nextInt(list.length - 1);
  var color = list[index];
  var container = querySelector("#sample_container_id");
  container.style.backgroundColor = color;
  var text = querySelector("#sample_text_id").text;
  var buffer = new StringBuffer();
  for (int i = text.length - 1; i >= 0; i--) {
    buffer.write(text[i]);
  }
  querySelector("#sample_text_id").text = buffer.toString();
}
```

我们已经将新创建的代码加粗标记。首先，我们添加了一个新的导入，以便我们的应用程序可以使用数学随机函数。

```
import 'dart:math'; // Math library necessary for Random functions.
```

在 `reverseText` 方法中，我们定义了一个十六进制 HTML 颜色列表。

```
var list = ['#5a82d7', '#d35a5a', '#d75a5a' , '#5ad7d5', '#5ad773', '#d7cf5a'];
```

每次执行 `reverseText` 时，我们将使用 `dart:math` 库中的 `Random` 类生成一个介于 0 和 5（列表的六个元素）之间的新索引值。我们将随机选择的颜色存储在一个名为 `color` 的变量中。

```
var index = new Random().nextInt(list.length - 1);
var color = list[index];
```

然后我们通过其 ID 使用 `document.querySelector` 检索容器 DIV，并设置此元素的 `backgroundColor` 样式属性。

```
var container = querySelector("#sample_container_id");
container.style.backgroundColor = color;
```

每次我们点击段落时，颜色都会随机变化（图 3-44）。

![A978-1-4842-0556-3_3_Fig44_HTML.jpg](img/A978-1-4842-0556-3_3_Fig44_HTML.jpg)

图 3-44. 随机更改背景颜色

一切似乎都运行正常，但让我们思考一下。在修改完你的应用程序后，可能出现了问题。你该如何调试你的 Dart 应用程序？答案很简单：使用 Dart Editor 调试器。在每行代码的左侧，你可以看到行号（图 3-45）。如果你双击此数字的左侧，可以设置一个断点。Dart Editor 会在你双击的地方放置一个蓝点。我们在第 11 行添加了一个新断点。

![A978-1-4842-0556-3_3_Fig45_HTML.jpg](img/A978-1-4842-0556-3_3_Fig45_HTML.jpg)

图 3-45. 在 Dart Editor 中设置断点

现在再次运行你的应用程序，并点击显示“Click me!”的段落。你可以看到 Dart Editor 在你代码中第 11 行放置的断点处停止（图 3-46）。

![A978-1-4842-0556-3_3_Fig46_HTML.jpg](img/A978-1-4842-0556-3_3_Fig46_HTML.jpg)

图 3-46. Dart Editor 在第 11 行（放置断点处）停止



请注意，我们展示了`Debuggerview`（图 3-46），以便您看到 Dart Editor 如何在该点停止并显示所有调试器信息。

*   通过按下 `F5`、`F6`、`F7`、`F8` 键，您可以控制调试器。
*   `F5`（步入）进入正在运行的函数。
*   `F6`（步过）跳转到下一行。
*   `F7`（步出）跳转到下一个返回语句。
*   `F8`（继续）运行到下一个断点，如果没有更多断点，则运行到结束。

显然，您也可以使用调试器视图的按钮（图 3-47）。

![A978-1-4842-0556-3_3_Fig47_HTML.jpg](img/A978-1-4842-0556-3_3_Fig47_HTML.jpg)

图 3-47. 调试器视图中的操作按钮

正如我们在上一节提到的，您可以通过“工具”菜单选择“调试器”来查看调试器视图。

多次按下 `F6`（步过）键，看看 Dart Editor 如何逐行移动，以及调试器视图如何向您显示与此调试会话相关的所有信息（图 3-48）。您可以查看关于函数、对象和变量的信息。

![A978-1-4842-0556-3_3_Fig48_HTML.jpg](img/A978-1-4842-0556-3_3_Fig48_HTML.jpg)

图 3-48. 显示已执行行信息的调试器视图

为了获得更好的调试体验，您还可以使用 `ExpressionsView` 来评估比较结果、查看对象以及执行对象方法（图 3-49）。

![A978-1-4842-0556-3_3_Fig49_HTML.jpg](img/A978-1-4842-0556-3_3_Fig49_HTML.jpg)

图 3-49. 与 Dart Editor 调试器协同工作的表达式视图

##### 检查 SDK

正如我们讨论过的，Dart Editor 的一大优势是它允许您在开发应用程序的同时探索 SDK。这非常棒，因为您可以立即解决关于某个类或方法的任何疑问。例如，在您的第一个测试应用程序中，您导入了 `dart:math` 以使用 `Random` 类生成随机数，从而从您定义的色彩列表中获取随机颜色。我们还使用了一些 `dart:html` 方法，如 `querySelector`，来处理 DOM 及其元素。如果您对某个类或方法有任何疑问，请将光标放在该类或方法上，然后按 `F3` 或右键单击并选择“打开声明”，如图 3-50 所示。

![A978-1-4842-0556-3_3_Fig50_HTML.jpg](img/A978-1-4842-0556-3_3_Fig50_HTML.jpg)

图 3-50. 在 Dart SDK 中打开 `dart:html` 库的 `querySelector`

您将看到 Dart Editor 自动打开 `dart:html` 库，并带你到 `document.querySelector` 方法（图 3-51）。

![A978-1-4842-0556-3_3_Fig51_HTML.jpg](img/A978-1-4842-0556-3_3_Fig51_HTML.jpg)

图 3-51. 显示 `dart:html` 中的文档 `querySelector` 方法

实际上，它并没有显示 `querySelector` 本身的定义，那是一个更复杂、更底层的函数。但您可以在代码中看到关于该方法的信息，甚至还有使用示例。如果您在 `Random` 类上按 `F3`，您会看到 Dart Editor 如何将你带到 `dart:math` 库中的 `Random` 类（图 3-52）。

![A978-1-4842-0556-3_3_Fig52_HTML.jpg](img/A978-1-4842-0556-3_3_Fig52_HTML.jpg)

图 3-52. 在 Dart Editor 中探索 `dart:math` 的 `Random` 类

当然，在探索 Dart SDK 时，您可以通过按 `F3` 或从上下文菜单中选择“打开声明”选项，继续在类和方法之间浏览。正如您在 图 3-51 和 3-52 中所见，SDK 中的所有类和方法都有完善的文档和解释，并且在大多数情况下，您甚至可以看到代码片段。

举一个简单的例子，您可以查看 `dart:core` 中 `List` 类的 `sort()` 方法。它的文档非常完善，并附有几个代码示例以便更好地理解（图 3-53）。

![A978-1-4842-0556-3_3_Fig53_HTML.jpg](img/A978-1-4842-0556-3_3_Fig53_HTML.jpg)

图 3-53. Dart SDK 中的文档和代码示例

#### 总结

在本章中，我们学习了：

*   深入了解了 Dart Editor，所有选项及其三个主要区域
*   如何使用 Dart Editor 打开示例
*   如何创建您自己的 Dart 项目
*   项目的默认结构以及 `pubspec.yaml` 文件是什么
*   所有编辑器视图及其选项和按钮
*   如何配置编辑器视图
*   如何运行复杂应用程序
*   如何使用调试视图和断点调试应用程序
*   如何检查 SDK 以了解更多关于类、方法或对象的信息。

### 4. 使用 Pub 和 dart2js 将应用程序编译为 JavaScript

您已经创建了第一个 Dart 应用程序，使用了 Dart Editor 默认加载的示例内容，并添加了新功能。每次您点击段落元素时，您都添加了颜色。

您的应用程序在 Dartium 中完美运行，但您希望每个人都能体验它。现在该谈谈将 Dart 代码编译为 JavaScript 的问题了。

目前，只有 Dartium 能够运行 Dart 应用程序，因为它是唯一嵌入了 Dart 虚拟机（Dart VM）的 web 浏览器。未来，Dart 将能在其他浏览器上原生运行。很快，Dart 应用程序就能在 Google Chrome 上原生运行，因为 Chrome 将内置 Dart VM。

目前，如果您希望应用程序在其他浏览器中运行，必须将 Dart 代码编译成 JavaScript。当前，所有现代 web 浏览器都拥有执行 JavaScript 应用程序的 JavaScript 引擎。

嘿，等等，你不是说 Dart 超级简单吗？“编译”这个词听起来好可怕！别担心，编译过程并不复杂，它是一个完全透明的过程，就像在 Dartium 中运行您的应用程序一样简单。



#### 回顾编译过程

要将 Dart 应用程序编译为 JavaScript，只需打开应用的主 Dart 代码文件，点击 **工具** 菜单并选择 **Pub Build (生成 JS)**，如图 4-1 所示。

![A978-1-4842-0556-3_4_Fig1_HTML.jpg](img/A978-1-4842-0556-3_4_Fig1_HTML.jpg)

图 4-1. 将 Dart 代码编译为 JavaScript

编译过程由 `dart2js` 通过 `Pub Build` 命令完成，这是 Dart 附带的另一个优秀工具。这些工具将 Dart 代码转换为 JavaScript 代码。从一种编程语言编译到另一种编程语言的过程可能持续几秒到几分钟，具体取决于应用程序的代码量。不用担心，这个过程通常非常快。

运行 JavaScript 编译时，您会看到它打开了 **工具输出** 视图，其中会显示编译过程的进展和耗时，如图 4-2 所示。编译过程完成后，您会在 **文件** 视图中看到一个名为 `build` 的新文件夹，如图 4-2 所示。这个新文件夹包含了编译过程中生成的所有应用程序文件夹、文件以及新的 JavaScript 文件。

`build` 文件夹的名称旁边会有一个 `[generated]` 标记，Dart Editor 会用灰色标记此文件夹，表示这是一个生成的文件夹。您在此处所做的任何更改在下次运行编译过程时都会被删除。

![A978-1-4842-0556-3_4_Fig2_HTML.jpg](img/A978-1-4842-0556-3_4_Fig2_HTML.jpg)

图 4-2. 编译过程的输出以及新生成的 `build` 文件夹

现在，我们简要介绍一下生成的文件：

*   `first_test.dart.js`。包含已编译为 JavaScript 的应用程序代码的 JavaScript 文件。
*   `first_test.dart.js.map`。文件和名称之间的映射文件。
*   `first_test.dart.precompiled.js`。由 `dart2js` 生成的中间文件。

正如此章的标题所述，**使用 Pub 和 `dart2js` 将我们的应用程序编译为 JavaScript**，我们将了解这些新的命令行工具及其工作原理。Dart 诞生时，它使用 `dart2js` 编译代码，而 `Pub` 仅用作包管理器。编程语言、SDK 和工具都在不断演进，现在它们协同工作，使我们的生活更轻松。

#### Pub build

这就是命令行工具通过 **工具** ➤ **Pub Build (生成 JS)** 菜单将 Dart 代码编译为 JavaScript 所使用的方式。您也可以通过右键点击 `pubspec.yaml` 文件并选择 **Pub Build (生成 JS)** 来执行此功能，如图 4-3 所示。

![A978-1-4842-0556-3_4_Fig3_HTML.jpg](img/A978-1-4842-0556-3_4_Fig3_HTML.jpg)

图 4-3. 通过 `pubspec.yaml` 运行 Pub Build 命令

现在，我们将了解这些工具的内部工作原理。我们将看到如何从命令行控制台执行相同的功能。

为了简化操作，我们将 Dart SDK 的 `bin` 目录添加到系统路径中。还记得吗，我们的 Dart 安装在路径 `/Applications/dart/dart-sdk/bin/` 下。如果您使用 Mac，请打开终端并运行图 4-4 所示的命令。

![A978-1-4842-0556-3_4_Fig4_HTML.jpg](img/A978-1-4842-0556-3_4_Fig4_HTML.jpg)

图 4-4. 编辑 `/etc/paths`

输入您的 root 密码。转到文件底部，输入您要添加的路径，如图 4-5 所示。对我们来说，路径是 `/Applications/dart/dart-sdk/bin/`。

![A978-1-4842-0556-3_4_Fig5_HTML.jpg](img/A978-1-4842-0556-3_4_Fig5_HTML.jpg)

图 4-5. 将 `/Applications/dart/dart-sdk/bin/` 添加到系统路径

按 control-x 退出，然后按“Y”保存修改后的文件。

关闭终端并重新打开。

运行命令 `` echo `PATH` ``，如图 4-6 所示。

![A978-1-4842-0556-3_4_Fig6_HTML.jpg](img/A978-1-4842-0556-3_4_Fig6_HTML.jpg)

图 4-6. 查看新的系统路径

现在，您可以从系统的任意位置运行任何 dart-sdk 的 `bin` 命令行应用程序，而无需键入所需命令的完整路径，如图 4-7 所示。如果您使用 Linux，可以使用以下命令将 SDK 的 `bin` 目录添加到系统路径中：

`export PATH=$PATH:<SDK 路径>/bin`

在 Windows 上，您可以通过控制面板设置环境变量。在您常用的搜索引擎上快速搜索，应该可以找到适用于您 Windows 版本的说明。

![A978-1-4842-0556-3_4_Fig7_HTML.jpg](img/A978-1-4842-0556-3_4_Fig7_HTML.jpg)

图 4-7. 无需完整路径即可运行 Dart 工具

如果您执行命令 `pub --help`，您将看到关于此工具的、其可用的命令、参数和选项的所有信息。您会看到 Pub 的所有命令。目前，我们只对 `Pub build` 感兴趣。

```
MacBook-Pro-de-Moises:∼ moisesbelchin$ pub --help
Pub 是 Dart 的包管理器。
用法: pub <命令> [参数]

全局选项:
-h, --help           打印此用法信息。
    --version        打印 Pub 版本。
    --[no-]trace     发生错误时打印调试信息。
    --verbosity      控制输出详细程度。
[all]       显示所有输出，包括内部跟踪消息。
[io]        同时显示 IO 操作。
[normal]    显示错误、警告和用户消息。
[solver]    显示版本解析过程中的步骤。
-v, --verbose       “--verbosity=all”的快捷方式。

可用命令:
build             应用转换器来构建包。
cache             使用系统缓存。
deps              打印包依赖项。
downgrade         将当前包的依赖项降级到最旧版本。
get               获取当前包的依赖项。
global            使用全局包。
help              显示 Pub 的帮助信息。
publish           将当前包发布到 pub.dartlang.org。
run               从包中运行可执行文件。
serve             运行一个本地 Web 开发服务器。
upgrade           将当前包的依赖项升级到最新版本。
uploader          管理 pub.dartlang.org 上包的上传者。
version           打印 Pub 版本。
```

运行 `pub help [命令]` 以获取有关某个命令的更多信息。



参考 [`http://dartlang.org/tools/pub`](http://dartlang.org/tools/pub) 获取详细文档。

运行`pub help build`命令，获取关于`pub`的所有信息，特别是关于`pub build`命令的详细信息。

`MacBook-Pro-de-Moises:∼ moisesbelchin$ pub help build`

`Apply transformers to build a package.`

`Usage: pub build [options] [directories...]`

`-h, --help     Print usage information for this command.`

`--mode      Mode to run transformers in.`

`(defaults to "release")`

`--all       Use all default source directories.`

`--format    How output should be displayed.`

`[text (default), json]`

`-o, --output   Directory to write build outputs to.`

`(defaults to "build")`

以上是 Dart `pub build`命令的可用选项。当你在打开的应用程序中选择 **Tools ➤ Pub build** 时，Dart Editor 会运行此命令，如图 4-8 所示。

![A978-1-4842-0556-3_4_Fig8_HTML.jpg](img/A978-1-4842-0556-3_4_Fig8_HTML.jpg)

**图 4-8：** 通过终端运行 Pub build

如你所见，它显示的信息与在 **Output** 工具视图中看到的信息相同。Dart Editor 运行的命令与本例中我们执行的命令的唯一区别在于 `--mode "release"` 选项。默认情况下，Dart Editor 使用 `--mode "debug"`，并且会生成我们之前见过的文件：

*   `first_test.dart.js`
*   `first_test.dart.js.map`
*   `first_test.dart.precompiled.js`

使用 `--mode "release"` 选项，你将获得以下新文件：

*   `first_test.dart.js`
*   `first_test.dart.precompiled.js`

“debug”模式下的 `first_test.dart.js` 和 “release” 模式下的 `first_test.dart.js` 之间最重要的区别是这些文件的大小。前者有 6394 行代码和 218KB，后者有 3238 行代码和 93KB。“release”模式会删除所有不必要的信息并压缩文件内容。现在，它非常适合将你的新 Dart 应用程序发布到所有网络浏览器中。如你所见，差异非常显著，文件大小减少了 50%以上。

#### dart2js

Dart Editor 是开始快速轻松使用 Dart 的理想工具。当我们讨论 Dart Editor 并给出一些示例时，我们使用了 `dart2js` 将我们的 Dart 应用程序编译成 JavaScript 代码。事实上，我们并没有直接使用这个工具，而是通过 Pub build 间接使用的。

现在是时候了解 `dart2js` 的强大功能了，以及它如何运用“魔法”来减小我们的 Dart 应用程序在编译成 JavaScript 后的体积。如你所知，这个工具允许你将用 Dart 编写的应用程序编译成 JavaScript 代码，从而使这些应用程序能够在所有现代网络浏览器中运行。

让我们深入挖掘这个工具，并将 `dart2js` 视为一个可以独立使用的工具。正如你所见，Dart 的强大不仅在于其编程语言本身，还在于构成这个精彩开发生态系统的所有工具。

这是一个包含 Dart 代码的示例文件，名为 `hello_world.dart`：

`void main() => print("Hello, World!");`

运行以下命令，你可以将这个 Dart 文件转换为 JavaScript 代码：

`MacBook-Pro-de-Moises:bin moisesbelchin$ dart2js hello_world.dart`

`Dart file (hello_world.dart) compiled to JavaScript: out.js`

执行此命令后，`dart2js` 会告诉你它生成了一个 `out.js` 文件，这与图 4-9 所示非常相似。

![A978-1-4842-0556-3_4_Fig9_HTML.jpg](img/A978-1-4842-0556-3_4_Fig9_HTML.jpg)

**图 4-9：** `out.js`文件，`hello_world.dart`文件被编译为 JavaScript

注意：每次 Dart 新版本的编译性能都会得到改善，因此即使是相同的输入文件，生成的输出也会发生变化。

如你所见，你可以手动执行 Dart Editor 用于编译的相同操作。当你需要创建一个自动编译所有源文件的脚本时，这些工具非常有用。

让我们看看一些能使我们更好地使用 `dart2js` 的参数。它是一个命令行工具，因此有一些参数和修饰符你需要了解，这样才能充分利用这个工具。

运行以下命令可以获取可用选项的信息：

`MacBook-Pro-de-Moises:bin moisesbelchin$ dart2js --help`

`Usage: dart2js [options] dartfile`

`Compiles Dart to JavaScript.`

`Common options:`

`-o <file> Generate the output into <file>.`

`-c        Insert runtime type checks and enable assertions (checked mode).`

`-m        Generate minified output.`

`-h        Display this message (add -v for information about all options).`

`-o (output)` 选项，后面跟着目标文件的名称，允许你指定存储 JavaScript 生成代码的输出文件。

`-c (checked)` 选项可以启用检查模式。

`-m (minify)` 选项将生成混淆和压缩版本的 JavaScript 代码。这个选项非常有趣，因为它可以减小你的 JavaScript 代码体积，从而提高应用程序的加载速度。

最后，`-h (help)` 选项显示关于 `dart2js` 应用程序的帮助和文档。添加 `-v` 参数将提供比必要信息更详细的细节。

`MacBook-Pro-de-Moises:bin moisesbelchin$ dart2js -h -v`

`Usage: dart2js [options] dartfile`

`Compiles Dart to JavaScript.`

`Supported options:`

`-o <file>, --out=<file>`

`Generate the output into <file>.`

`-c, --enable-checked-mode, --checked`

`Insert runtime type checks and enable assertions (checked mode).`

`-m, --minify`

`Generate minified output.`

`-h, /h, /?, --help`

`Display this message (add -v for information about all options).`

`-v, --verbose`

`Display verbose information.`

`-D<name>=<value>`

`Define an environment variable.`

`--version`

`Display version information.`

`-p<path>, --package-root=<path>`

`Where to find packages, that is, "package:..." imports.`

`--analyze-all`

`Analyze all code.  Without this option, the compiler only analyzes`

`code that is reachable from [main].  This option implies --analyze-only.`

`--analyze-only`

`Analyze but do not generate code.`

`--analyze-signatures-only`

`Skip analysis of method bodies and field initializers. This option implies`



`--analyze-only`

`--suppress-warnings`

`不显示任何警告。`

`--suppress-hints`

`不显示任何提示。`

`--enable-diagnostic-colors`

`为诊断信息添加颜色。`

`--terse`

`输出诊断信息时不附带消除诊断问题的建议。`

`--show-package-warnings`

`显示来自包（packages）的警告和提示。`

`--csp`

`禁止在生成的输出中动态生成代码。这是满足 CSP 限制（参见 [`www.w3.org/TR/CSP/`](http://www.w3.org/TR/CSP/)）所必需的。`

以下选项仅用于编译器开发，并可能在未来的版本中被移除：

`--output-type=dart`

`输出 Dart 代码而非 JavaScript 代码。`

`--throw-on-error`

`如果检测到编译时错误，则抛出异常。`

`--library-root=<directory>`

`指定查找 Dart 平台库的位置。`

`--allow-mock-compilation`

`如果使用了以下任一库：dart:dom、dart:html、dart:io，则不生成对 main 函数的调用。`

`--enable-concrete-type-inference`

`启用具体的类型推断实验性功能。`

`--disable-native-live-type-analysis`

`禁用从 dart:html 及相关库中移除未使用原生类型的优化。`

`--categories=<categories>`

`逗号分隔的允许库类别列表。默认值为 "Client"。通过提供一个不支持的类别（例如 --categories=help）可以查看可能的类别。若要启用所有类别，请使用 --categories=all。`

`--dump-info`

`生成一个包含生成代码相关信息的 out.info.json 文件。您可以使用以下网址中的查看器检查生成的文件：[`dart-lang.github.io/dump-info-visualizer/build/web/viewer.html`](http://dart-lang.github.io/dump-info-visualizer/build/web/viewer.html)`

我们将进行一些测试，看看本章开头创建的 `out.js` 文件是如何变化的。让我们修改目标文件，并向 `dart2js` 指示我们要生成压缩后的文件。

`MacBook-Pro-de-Moises:bin moisesbelchin$ dart2js -o hello_world.js -m -c hellow_world.dart`

当 `dart2js` 完成工作后，几秒钟后，我们的应用就被编译成 JavaScript 并压缩到 `hello_world.js` 文件中。如果你查看文件大小，你会惊讶地发现，压缩后的 `hello_world.js` 大小（26K）竟然比未压缩生成的 `out.js`（14K）还要大。为什么呢？如果你还记得，我们启用了检查模式（checking mode），这会在运行时进行类型检查。如果你不带 `-c` 参数重新运行命令。

`MacBook-Pro-de-Moises:bin moisesbelchin$ dart2js -o hellow_world.js -m hellow_world.dart`

现在看看文件大小。

- `out.js`：14KB
- `hello_world.js`：6.8KB

对于这个小应用程序，我们节省了 7.2KB，这听起来并不多，但要知道，我们讨论的是将应用大小减少了 50% 以上。想象一下，当我们有一个 15,000 行代码的应用程序时，能节省多大的空间。

这非常棒，因为文件越小，应用加载速度就越快。这不仅会加速我们的应用，还会在我们发布项目时改善用户体验。

##### Pub Serve

在你了解了如何编译、部署以及让应用在所有现代浏览器上运行之后，我们想向你展示一个额外的 Pub 命令，名为 Pub serve。

`Pub serve` 命令允许 Dart Web 文件通过即时编译被 Dartium 或其他浏览器访问。此命令为你的 Dart Web 应用启动一个开发服务器。

该服务器是一个 HTTP 服务器，能够提供 Web 应用的资源。它会通过运行转换器（transformers）即时编译资源，这样你的 Dart Web 应用就可以被其他非 Dartium 浏览器访问。这是一个非常棒的功能，因为你可以在其他浏览器中测试 Dart 应用以检查兼容性，而无需每次都编译应用。

`Pub serve` 会为你完成这项工作，只需在你的应用路径下运行 `pub serve` 命令即可。现在，你可以从 Safari、Firefox、Chrome 或 Internet Explorer 访问你的应用。

你可以对应用进行任何所需的修改，`Pub serve` 会在你刷新浏览器时将其编译成 JavaScript。让我们看看如何使用这个神奇的功能。打开你的命令行工具，进入任意一个 Dart Web 应用，或者使用 Dart Editor 创建一个新的。我们将使用在第 3 章中创建的 `first_test` 示例。

进入你的应用路径后，运行 `pub serve` 命令，如图 4-10 所示。

![A978-1-4842-0556-3_4_Fig10_HTML.jpg](img/A978-1-4842-0556-3_4_Fig10_HTML.jpg)

图 4-10.

运行 `pub serve` 使得其他浏览器可以访问 Dart Web 应用

现在，你可以准备在其他浏览器中测试你的 Dart Web 应用了。我们将使用 Safari 来测试 `first_test` Dart 应用，如图 4-11 所示。打开你喜欢的浏览器，并导航至 `http://localhost:8080/first_test.html`。

![A978-1-4842-0556-3_4_Fig11_HTML.jpg](img/A978-1-4842-0556-3_4_Fig11_HTML.jpg)

图 4-11.

`First_test` Dart Web 应用在 Safari 上运行

在图 4-11 中，我们打开了 Safari 的开发工具，向您展示由 `Pub serve` 命令自动生成的编译文件 `first_test.dart.js`。完成测试后，你可以在命令行工具中按 `CTRL+X` 来停止开发服务器。

#### 总结

在本章中，我们学习了：

- 如何将 Dart 应用编译成 JavaScript
- 如何从 Dart Editor 使用 Pub Build 将 Dart 应用编译成 JavaScript
- 如何从命令行使用 `dart2js` 将 Dart 应用编译成 JavaScript
- `dart2js` 命令行工具支持的所有选项
- 如何将 Dart SDK 的 `bin` 目录添加到系统路径中
- 如何使用 `Pub serve` 通过即时编译来在其他非 Dartium 浏览器中测试你的 Dart Web 应用

### 5. 应用程序启动

在本章中，我们将看到应用程序所有可用的配置，无论它们是命令行应用还是 Web 应用。事实上，使用最新版本的 Dart Editor，你可以创建几种不同的配置。

我们将深入探讨“管理启动配置”（Manage Launches）工具，并查看如何配置你的应用程序。我们还将探讨如何将你的安卓移动设备连接到 Dart Editor，以便运行和测试你的 Dart Web 应用。



#### 管理启动配置

每当你在本书的示例中键入 `CMD+R` 或点击“运行”按钮时，你都能看到 Dart 应用程序的运行过程。你可以在“输出”视图中看到输出结果（如果是命令行应用程序），或者看到 Chromium 正在运行你的应用程序（如果是 Web 应用程序）。

到目前为止，Dart Editor 已经为你的应用程序创建了一个特定的配置。你所有的应用程序都存储在“管理启动配置”窗口中。让我们看看什么是应用程序启动配置，以及如何操作它们。

应用程序启动配置是我们为应用程序所做的配置，以便它们能够在 Dartium、Dart 虚拟机或 Android 移动设备上正确运行。使用哪种平台取决于我们正在开发的应用程序类型。

要打开“管理启动配置”窗口，请转到 `Run ➤ Manage Launches`（参见图 5-1）。

![A978-1-4842-0556-3_5_Fig1_HTML.jpg](img/A978-1-4842-0556-3_5_Fig1_HTML.jpg)

图 5-1. 打开“管理启动配置”工具

你也可以使用绿色的圆形“运行”按钮旁边的下拉菜单来查看已创建的所有应用程序启动配置以及“管理启动配置...”选项（参见图 5-2）。

![A978-1-4842-0556-3_5_Fig2_HTML.jpg](img/A978-1-4842-0556-3_5_Fig2_HTML.jpg)

图 5-2. 通过“运行”按钮访问“管理启动配置”工具

一旦你选择了“管理启动配置...”选项，你会看到如图 5-3 所示的配置工具：

![A978-1-4842-0556-3_5_Fig3_HTML.jpg](img/A978-1-4842-0556-3_5_Fig3_HTML.jpg)

图 5-3. “管理启动配置”工具

在这个新窗口中，我们可以为 Dart 应用程序创建不同的启动配置，此外，我们还可以为这些启动配置指定附加参数。如你所知，Dart Editor 为我们完成了所有繁琐的工作，但如果你需要对应用程序进行更多控制，你可以通过该配置工具来实现。

在“管理启动配置”窗口中，你应该会看到两个主要部分：左侧是显示现有启动配置的侧边栏；右侧是所选启动配置的选项。此窗口会根据你选择的启动类型而变化。

#### Dart 命令行启动

我们将使用 `HelloCommand`，这是我们在第 2 章中创建的第一个 Dart 命令行应用程序。在 Dart Editor 中打开此应用程序。这个应用程序非常简单，但它非常适合用来演示如何手动创建启动配置。

一旦你在 Dart Editor 中打开了你的应用程序，请转到“管理启动配置”工具，并点击第一个图标来创建一个新的 Dart 命令行应用程序启动配置，如图 5-4 所示。

![A978-1-4842-0556-3_5_Fig4_HTML.jpg](img/A978-1-4842-0556-3_5_Fig4_HTML.jpg)

图 5-4. 创建一个新的命令行应用程序启动配置

在右侧面板中，你看到的第一个文本输入框用于指定此启动配置的名称。然后你会看到“应用程序”和“VM”设置部分。在“应用程序”设置部分，你必须指定要在 Dart 虚拟机上运行的主 Dart 脚本。你还需要通过使用“选择...”按钮在你的计算机上导航来指定一个工作目录。最后，如果需要，你可以为应用程序指定参数。

“VM”部分允许你配置 Dart 虚拟机的特定选项。你可以在检查模式或生产模式下运行你的应用。你可以使用相应的复选框，在启动或退出时暂停运行你应用程序的主隔离区（main isolate）。如果需要向虚拟机传递特殊参数，你可以使用“VM 参数”文本输入字段。

##### 什么是检查模式？

此模式允许 Dart 在开发过程中对你的应用程序进行特殊检查，例如在数据类型验证、向函数传递参数、进行赋值或从方法或函数返回结果时进行检查。

当此模式处于启用状态并且你正在运行和测试你的应用程序时，如果发生错误，Dart 将停止并显示错误描述。你可以在开发过程中有机会捕获错误。

显然，这种额外的功能和检查是以牺牲性能为代价的。

现在我们已经准备好了第一个启动配置，我们将使用它来运行我们的 Dart 应用程序。使用绿色“运行”按钮旁边的下拉菜单，选择你刚刚创建的新命令行应用程序启动配置（参见图 5-5）。

![A978-1-4842-0556-3_5_Fig5_HTML.jpg](img/A978-1-4842-0556-3_5_Fig5_HTML.jpg)

图 5-5. 使用我们新的命令行应用程序启动配置

你将看到你的应用程序正在使用给定的配置运行，并且你的应用程序的输出将出现在“输出”窗口中。

#### Dartium 启动

接下来，我们将使用我们的第一个 Dart Web 应用程序 `HelloWord`，因此请重新打开它。同时打开“管理启动配置”工具，并选择新的 Dartium 启动图标。你会看到右侧面板与我们之前的命令行应用程序启动配置相比发生了变化。一些字段非常相似，但其他字段则完全不同（参见图 5-6）。

![A978-1-4842-0556-3_5_Fig6_HTML.jpg](img/A978-1-4842-0556-3_5_Fig6_HTML.jpg)

图 5-6. 新的 Dartium 应用程序启动配置

在这种情况下，我们必须为这个新的启动配置指定一个名称。然后我们处理三个不同的部分。

- **启动目标** 允许你选择应用程序的主 HTML 文件；你应该使用“选择...”按钮来完成此操作。此部分还允许你选择一个 URL 来加载你的 Dartium 应用程序，如果你的应用程序由 Web 服务器提供，则会用到此 URL。
- **在 Dartium 设置部分**，你将找到在运行应用程序时可以为 Dartium 更改的可用选项。你可以在检查模式或生产模式下运行你的应用程序。你可以指明是否希望在 Dartium 上启用实验性功能，或者是否在“输出”视图中显示浏览器输出。与命令行应用程序启动配置一样，你可以为浏览器指定附加参数。
- **最后，你可以更改默认的 Pub 设置**，以决定是否使用 Pub 来提供应用程序服务。

当你准备好新的 Dartium 启动配置后，点击“应用”按钮，然后点击“运行”按钮，你将看到 Dartium 使用这些新的配置选项运行你的应用程序。



#### Chrome 应用启动

新版 Dart 集成了许多新颖且实用的功能。其中，Chrome 应用和与安卓设备的连接功能是我们的最爱。

Dart 允许你创建 Chrome 打包应用。如果你不了解，Chrome 打包应用是运行在 Google Chrome 浏览器中的应用程序，用户可以通过 Chrome 网上应用店查找和安装它们。借助 Chrome 打包应用，你可以超越浏览器限制，将 Dart 应用作为独立的桌面应用来运行。

使用 Dart Editor 开发一个新的 Dart Chrome 应用非常简单。只需点击“创建新应用”图标，并选择“Chrome 打包应用”（见图 5-7）。Dart Editor 便会创建项目结构和示例应用所需的文件。

![A978-1-4842-0556-3_5_Fig7_HTML.jpg](img/A978-1-4842-0556-3_5_Fig7_HTML.jpg)

图 5-7. 创建 Chrome 打包应用

这类 Dart 应用与其他应用类似；唯一的区别在于，Chrome 打包应用需要一些特殊的 `pub` 包才能运行，并且它们有一个名为 `manifest.json` 的特殊文件，用于描述你的应用（见图 5-8）。

![A978-1-4842-0556-3_5_Fig8_HTML.jpg](img/A978-1-4842-0556-3_5_Fig8_HTML.jpg)

图 5-8. Dart 中 Chrome 打包应用的 `manifest.json` 文件

我们回到启动配置，看看如何为 Chrome 应用配置一个新的启动项。打开“管理启动配置”工具，这次点击 Chrome 应用启动图标。

与往常一样，你可以设置此启动项的名称，并且必须选择启动目标，在此例中为 `manifest.json` 文件（见图 5-9）。请注意下一部分：Dartium 设置。Chrome Dart 应用运行在 Dartium 上，因此你可以启用或禁用 Dartium 的检查模式，并添加额外的浏览器参数。如果需要设置任何特殊的环境变量，可以在“环境变量”文本框中操作。

![A978-1-4842-0556-3_5_Fig9_HTML.jpg](img/A978-1-4842-0556-3_5_Fig9_HTML.jpg)

图 5-9. Chrome 应用启动

#### 浏览器启动

浏览器启动允许你为 Web 应用配置启动项，以便它们可以在你电脑上安装的**其他浏览器**（而不仅仅是 Dartium）中运行。如你所知，Dartium 是 Dart 与 Chromium 结合的产物，也是 Dart Editor 中 Dart 应用的默认浏览器。

通过这种新的启动方式，你可以在系统默认浏览器中运行和测试 Dart 应用。打开“管理启动配置”工具，并点击“新建浏览器启动”图标（见图 5-10）。

![A978-1-4842-0556-3_5_Fig10_HTML.jpg](img/A978-1-4842-0556-3_5_Fig10_HTML.jpg)

图 5-10. 配置浏览器启动

与 Dartium 启动的工作方式类似，你可以设置启动项的名称，并选择目标为文件或 URL。一旦新的浏览器启动项准备就绪，执行你的 Dart 应用；你会看到应用运行在 Chrome、Safari、Firefox 或 IE 中——具体取决于你的系统默认浏览器和操作系统。

#### 安卓移动设备启动

通过安卓移动设备启动配置，你可以直接从 Dart Editor 将 Dart 应用运行到你的安卓移动设备上，这真是一个很棒的功能。

考虑你的 Web 应用在移动设备上的显示效果至关重要。得益于新的 HTML 和 CSS 特性，可以只构建一个能适配不同设备的 Web 应用，这被称为响应式和自适应设计（示例见图 5-11）。

![A978-1-4842-0556-3_5_Fig11_HTML.jpg](img/A978-1-4842-0556-3_5_Fig11_HTML.jpg)

图 5-11. 自适应设计的响应式布局示例

注意：响应式设计使用 CSS 媒体查询来更改布局，使其适应用户设备；无论世界上有多少种设备，你只需编写一次代码，你的 Web 应用就能在任何设备（手机、平板或电脑）上完美运行。

让我们看看如何使用安卓移动设备启动，以便你能舒适地在桌面上使用 Dart Editor 开发，同时在移动设备上查看应用的运行情况。打开“管理启动配置”，这次点击“创建新的移动启动”图标（见图 5-12）。

![A978-1-4842-0556-3_5_Fig12_HTML.jpg](img/A978-1-4842-0556-3_5_Fig12_HTML.jpg)

图 5-12. 创建新的移动启动

记住，你正在创建移动启动，因此必须选择一个 Dart Web 应用。像往常一样，你可以为正在创建的新启动项设置名称。“启动目标”部分让你可以选择文件或 URL；在本例中，我们将选择我们的 `HelloWord` 主 HTML 文件。

最后，你应该看到“服务器”部分，在这里你可以设置 Dart Editor 如何与你的安卓设备通信。

注意：你必须将一台安卓设备连接到电脑，并在安卓设备上启用 USB 调试选项。

你可以看到 `Pub Serve over USB`（通过 USB 的 Pub Serve）选项；这个选项非常有趣，因为每次你点击“运行”按钮运行应用时，Dart Editor 都会与你的安卓设备通信并发送变更。

你也可以将“服务器”部分配置为使用 `Embedded server over WIFI network`（通过 WiFi 网络的内嵌服务器）。使用此选项，你将使用 Dart Editor 内嵌的服务器通过网络连接。这要求你的手机通过 Wi-Fi 与运行 Dart Editor 的电脑建立直接连接。

一旦启动项准备就绪，点击“应用”按钮，然后点击“运行”；你应该会看到你的应用在你手机上运行（见图 5-13）。使用此选项时请耐心等待，因为它可能需要最多 30 秒才能在手机上正确运行你的应用。

![A978-1-4842-0556-3_5_Fig13_HTML.jpg](img/A978-1-4842-0556-3_5_Fig13_HTML.jpg)

图 5-13. 在安卓手机上运行我们的 `HelloWord` 应用

#### 总结

在本章中，我们学习了：

*   什么是 Dart 中的启动项以及如何管理它们
*   Dart 应用有哪些可用的配置类型
*   如何配置命令行启动
*   如何配置 Dartium 启动
*   如何配置 Chrome 应用启动
*   如何配置浏览器启动
*   如何配置安卓移动设备启动

### 6. 使用 Dart Pub 包管理器

在本章中，我们将了解什么是 Dart Pub 包管理器，如何使用它，以及它如何帮助你的 Dart 项目。我们将创建一个新应用，并添加一个外部 dart 包来了解 Pub 的工作方式。我们还将学习如何使用 `pubspec.yaml` 文件以及基本的 `pub` 命令。之后，我们将向你展示所有可用的 Pub 命令以及这些命令能做什么。

#### 什么是 Pub？

`Pub` 是 Dart 的包管理器。它是一个工具，让我们能够以一种非常简单的方式将其他开发者编写的任何库添加到我们的应用中。`Pub` 会自动解决依赖关系，并且如果我们愿意，它还能让我们保持使用最新的版本。

Dart 的包就是一个具有特定布局的 Dart 应用，包含一个依赖文件、一个包含一些代码文件的 web 目录，可能还有其他库。它还可能包含其他资源，例如文档、示例、测试、基准、图片、一个指明包版本的配置文件、额外的兴趣信息，以及正常运行所需的依赖库。得益于这种布局，我们可以使用 `Pub` 来下载特定的包，开始使用这个包，并且 `Pub` 会自动下载使其与你的应用一起工作所需的一切。以如此简单的方式工作真是太棒了！



#### 深入探究

让我们通过一个实际示例来了解如何使用 `Pub`，并学习不同的 `Pub` 命令，从而充分利用这个工具。与 `dart2js` 类似，`Pub` 是一个独立的应用程序（你也可以在命令行中使用它），并且它完美地集成在了 Dart Editor 中，能让你的工作更轻松。

假设你正在为一家电商网站编写一个 HTML5 应用程序，用户可以看到一系列待购买的商品，但暂时还不想购买。如果能将这些商品暂存起来，等用户下次访问我们的商店时，我们可以提醒他之前想买什么，那将非常棒。第一个选择是将这些商品存储在客户端浏览器中，而 *IndexedDB* 将是一个完美的选择。这个强大的 API 能让你在客户端浏览器中创建小型数据库并进行操作。

**注意**  
*IndexedDB* 是一项新的 HTML5 功能，它允许你使用浏览器客户端来存储数据。它非常适用于存储键值对。[`www.w3.org/TR/IndexedDB/`](http://www.w3.org/TR/IndexedDB/)

访问 [`pub.dartlang.org`](http://pub.dartlang.org/) 并查找与 *IndexedDB* 相关的内容。如图 6-1 所示，第一个搜索结果是一个看起来非常棒的包，这个包允许我们管理 *IndexedDB*，以及本地存储和 *WebSQL*。

![A978-1-4842-0556-3_6_Fig1_HTML.jpg](img/A978-1-4842-0556-3_6_Fig1_HTML.jpg)  
图 6-1. 在 pub.dartlang.org 上查找用于管理 IndexedDB 的包

看起来不错。我们已经找到了 `lawndart` 包，但是如何将这个包包含到我们的应用程序中呢？打开 Dart Editor，创建一个新项目，告诉 Dart Editor 创建一个名为 `testPub` 的新 Web 应用程序，并生成示例内容，如图 6-2 所示。

![A978-1-4842-0556-3_6_Fig2_HTML.jpg](img/A978-1-4842-0556-3_6_Fig2_HTML.jpg)  
图 6-2. 创建一个新的测试 Web 应用程序以使用 Pub

当新应用程序创建完成后，我们准备创建一个名为 `pubspec.yaml` 的文件。这个文件是必须的，用于向 `Pub` 表明我们希望在新项目中使用某个库。

实际上，如图 6-3 所示，这个文件刚刚创建完成，并且正如你在“工具输出”视图中看到的，Dart Editor 已经执行了 `pub get` 命令。我们马上就会了解所有 `Pub` 命令。

##### 使用命令和包

当你第一次创建这个新文件，或者运行 `pub get` 或 `pub upgrade` 时，`Pub` 会自动创建一个 `pubspec.lock` 文件和 `packages` 目录，如图 6-3 所示。`pubspec.lock` 文件确保了未来的获取操作会使用相同版本的依赖项。`packages` 目录将根据 `pubspec.yaml` 中的指定，存储你的新项目所需的所有库。

![A978-1-4842-0556-3_6_Fig3_HTML.jpg](img/A978-1-4842-0556-3_6_Fig3_HTML.jpg)  
图 6-3. packages 目录和 pubspec.yaml 文件

`pubspec.yaml` 文件是一个纯文本文件，但它由 Dart Editor 进行格式化，可以轻松地指明我们新项目的所有依赖项。

**注意**  
你可以通过单击“源码”选项卡，从格式化视图切换到原始视图。在处理某些包的转换器时，需要进行此操作。

在 `pubspec.yaml` 的“依赖项”部分，我们按下**添加...**按钮来添加一个新的依赖项。此时会打开一个搜索框，用于搜索、选择并添加 `lawndart` 包，以便在我们的应用程序中管理 *IndexedDB*，如图 6-4 所示。

![A978-1-4842-0556-3_6_Fig4_HTML.jpg](img/A978-1-4842-0556-3_6_Fig4_HTML.jpg)  
图 6-4. 我们将 lawndart 包添加到了应用程序中

在新打开的窗口中，输入我们在图 6-1 中搜索到的确切包名。输入 `lawndart` 后，点击“确定”。你会看到它现在出现在 `pubspec.yaml` 文件的依赖项部分，如图 6-5 所示。

添加这个新包后，保存对 `pubspec.yaml` 文件的更改。如果你勾选了相应的配置偏好，Dart Editor 将运行 `pub get` 命令，以便下载并将这个新包添加到我们的项目中，如图 6-5 所示。

![A978-1-4842-0556-3_6_Fig5_HTML.jpg](img/A978-1-4842-0556-3_6_Fig5_HTML.jpg)  
图 6-5. Dart Editor 自动下载我们的新包 lawndart

如果 Dart Editor 没有自动运行 `pub get`，你可以右键单击 `pubspec.yaml` 文件，然后选择 **Pub get** 来下载并安装这个新包，如图 6-6 所示。

![A978-1-4842-0556-3_6_Fig6_HTML.jpg](img/A978-1-4842-0556-3_6_Fig6_HTML.jpg)  
图 6-6. 右键单击 pubspec.yaml 文件可以运行一些 Pub 命令

你也可以从 **工具** 菜单运行 `Pub` 命令，如图 6-7 所示。

![A978-1-4842-0556-3_6_Fig7_HTML.jpg](img/A978-1-4842-0556-3_6_Fig7_HTML.jpg)  
图 6-7. 从工具菜单运行 Pub 命令

我们将在本章后面详细介绍所有 `Pub` 命令，但就目前而言，你需要知道 `Pub Get` 命令用于解析和下载依赖项，而 `Pub Upgrade` 命令用于下载当前包的最新版本。

现在，如图 6-8 所示，你的新应用程序中已经有了新的 `lawndart` 包。你可以导入它并开始使用。

![A978-1-4842-0556-3_6_Fig8_HTML.jpg](img/A978-1-4842-0556-3_6_Fig8_HTML.jpg)  
图 6-8. Lawndart 包已准备好在我们的项目中使用

这些包的导入方式与导入其他 Dart 库类似，不同之处在于你只需指定 `packages` 目录。

`import 'package:lawndart/lawndart.dart';`

下面是我们新应用程序的代码。

```
import 'package:lawndart/lawndart.dart';

void main() {

  // 将商品加载到浏览器数据库中。
  Store store = new IndexedDbStore('db_products', 'products');
  store.open()
    .then((_) => store.save('iPhone 6', 'VF32Gn95voEAL0E'))
    .then((_) => store.save('iPhone 6 Plus', 'c6w3hE471WZe5VGsa'))
    .catchError((e) {
      print('保存商品时出错。');
    });

  // 从浏览器数据库加载商品
  store.open()
    .then((_) {
      store.keys()
        .listen((key) {
          store.getByKey(key).then((String name) {
```


```plaintext
print('ID: ${key} PRODUCT: ${name}');
```

```
});
```

```
})
```

```
.onDone(() {
  print('Product loading finished ${new DateTime.now()}');
});
```

```
})
```

```
.catchError((e) {
  print('Error loading products');
});
```

```
}
```

在我们程序的第一部分中，我们创建了一个名为`db_products`的新浏览器数据库、一个名为`products`的表，并存储了几个产品。我们使用`store.open`方法打开 IndexedDB 数据库并进行操作，然后使用`store.save`存储键值对。

在第二部分中，我们利用本地 IndexedDB 浏览器数据库读取所有存储的键，并在 Dartium 控制台中显示它们。我们使用`store.open`打开数据库，然后使用`store.keys`读取数据库中的所有键。接着，我们使用`store.getByKey`获取指定键对应的值。

如果你不完全理解这个示例，没关系，我们创建它是为了向你展示如何在项目中导入和使用外部 Dart 包。在这个示例中，我们使用了 Future API。在接下来的章节中，你将全面了解 Future API，之后可以回到这个示例进行实践。

如果你在 Dartium 中运行此示例，可能不会看到什么特别的效果，但请打开 Chrome 开发者工具——点击 Chrome 按钮 ➤ 工具 ➤ 开发者工具，或者直接按 `CMD+ALT+I`。然后进入 Resources 选项卡并选择 IndexedDB。展开该资源，你将看到我们新建的数据库`db_products`。在其中，你会看到新建的表`products`以及表中的两个新产品，如图 6-9 所示。

![A978-1-4842-0556-3_6_Fig9_HTML.jpg](img/A978-1-4842-0556-3_6_Fig9_HTML.jpg)

**图 6-9.** 在本地浏览器数据库中存储和显示产品

#### 其他 Pub 命令

既然你已经了解了 Pub 的`upgrade`和`get`命令，并学习了`pubspec.yaml`和导入包的知识，现在是时候学习 Pub 支持的其他命令及其用途了。

* `pub build`
* `pub cache`
* `pub deps`
* `pub get`
* `pub global`
* `pub publish`
* `pub run`
* `pub serve`
* `pub upgrade`
* `pub uploader`
* `pub downgrade`
* `pub help`
* `pub version`

##### Pub Build

你已经了解`pub build`，在第 4 章中使用过它。该命令会为当前应用生成资源，将应用编译为 JavaScript，并将它们放入一个名为`build`的新目录中。

###### Pub Cache

Pub 使用一个内部缓存目录，下载的包物理存储在该目录中。然后 Pub 会创建指向该缓存的符号链接，而不会将包复制到你创建的每个项目的 packages 目录中。在 Mac 和 Linux 系统上，这个缓存目录位于`~/.pub-cache`；在 Windows 上则位于`AppData\Romaing\Pub\Cache`。

在旧版 Dart 中，当你从一个版本升级到另一个版本时，有时缓存会损坏，需要手动修复。方法是删除缓存目录中的所有内容，然后重新运行`pub get`。

在最新版本的 Dart 中，Dart 开发者引入了`pub cache`来管理 Pub 系统缓存。

`pub cache add` 用于在缓存中安装库。

`pub cache repair` 会执行系统缓存中所有包的干净重新安装。

###### Pub Deps

`pub deps` 会打印包的依赖关系图。它将绘制一个包含所有包依赖关系的树状图。打开终端，进入我们的`testPub`新项目，输入`pub deps`并按回车。你会看到应用的所有包依赖关系，如图 6-10 所示。

![A978-1-4842-0556-3_6_Fig10_HTML.jpg](img/A978-1-4842-0556-3_6_Fig10_HTML.jpg)

**图 6-10.** 显示`testPub`包的依赖关系

###### Pub Get

该命令用于获取`pubspec.yaml`中指定的所有依赖项，将其下载并准备好供应用使用。如果存在`pubspec.lock`文件，`pub get`将根据该文件下载依赖项；如果文件不存在，该命令会根据`pubspec.yaml`中的版本约束下载依赖项后创建`pubspec.lock`文件。

###### Pub Global

这个在最新 Dart 版本中引入的新命令，允许你在未处于包目录中时，通过命令行运行 Dart 脚本和使用包。

`pub global`命令允许你激活包、列出所有已激活的包、从命令行运行脚本，以及最后停用已激活的包。为实现这些任务，`pub global`使用以下命令：

* `pub global activate <package>`
* `pub global list`
* `pub global deactivate <package>`
* `pub global run <package>:<script>`

我们将用一个名为`simple_http_server`的新 Dart 包来测试这些命令。该包让你能快速使用一个类似`python -m SimpleHTTPServer`的简单 HTTP 服务器。在终端中运行以下命令，你将看到它如何激活`simple_http_server`（如图 6-11 所示），并下载所需依赖项。

`MacBook-Pro-de-Moises:testPub moisesbelchin$ pub global activate simple_http_server`

![A978-1-4842-0556-3_6_Fig11_HTML.jpg](img/A978-1-4842-0556-3_6_Fig11_HTML.jpg)

**图 6-11.** 运行 `pub global activate` 激活 `simple_http_server` 包

一旦激活了`simple_http_server` Dart 包，你可以在任何目录下运行`pub global run simple_http_server`，如图 6-12 所示。

![A978-1-4842-0556-3_6_Fig12_HTML.jpg](img/A978-1-4842-0556-3_6_Fig12_HTML.jpg)

**图 6-12.** 从命令行运行简单的 HTTP 服务器 Dart 包

现在启动一个简单的 HTTP 服务器，如图 6-13 所示。

![A978-1-4842-0556-3_6_Fig13_HTML.jpg](img/A978-1-4842-0556-3_6_Fig13_HTML.jpg)

**图 6-13.** 我们新的简单 HTTP 服务器正在运行

要停用这个已激活的包，只需运行以下命令，你将看到包被停用，如图 6-14 所示。

`MacBook-Pro-de-Moises:testPub moisesbelchin$ pub global deactivate simple_http_server`

![A978-1-4842-0556-3_6_Fig14_HTML.jpg](img/A978-1-4842-0556-3_6_Fig14_HTML.jpg)

**图 6-14.** 停用 `simple_http_server` Dart 包

###### Pub Publish

如你所知，你不仅可以创建 Dart 应用，还可以创建自己的包。`pub publish`会将你的包发布到 [`pub.dartlang.org`](http://pub.dartlang.org/)，供任何人下载和使用。

> **注意：** 如果你想发布自己的包，遵循 pubspec 格式和包布局约定非常重要。
> [`www.dartlang.org/tools/pub/pubspec.html`](https://www.dartlang.org/tools/pub/pubspec.html)
> [`www.dartlang.org/tools/pub/package-layout.html`](https://www.dartlang.org/tools/pub/package-layout.html)

###### Pub Run

使用`pub run`命令可以从命令行运行 Dart 脚本。它执行给定应用或包中`bin`目录下的文件，因此只能用于执行 Dart 命令行应用。让我们来看一个例子。

如果我们在新项目`testPub`文件夹中执行`pub run`，会看到如图 6-15 所示的错误信息。

`MacBook-Pro-de-Moises:testPub moisesbelchin$ pub run testpub`

![A978-1-4842-0556-3_6_Fig15_HTML.jpg](img/A978-1-4842-0556-3_6_Fig15_HTML.jpg)

**图 6-15.** 使用 `pub run` 命令时出错

进入`HelloCommand`应用目录（这是我们在第 2 章构建的 Dart 命令行应用），现在你可以执行`pub run`命令，并看到如图 6-16 所示的应用输出。

`MacBook-Pro-de-Moises:HelloCommand moisesbelchin$ pub run hellocommand`

![A978-1-4842-0556-3_6_Fig16_HTML.jpg](img/A978-1-4842-0556-3_6_Fig16_HTML.jpg)

**图 6-16.** 为 Dart 命令行应用运行 `pub run` 命令


##### Pub Serve

当你在 Dart Editor 中运行 Dart Web 应用时，就已经使用了此命令。通过单击 `Run` ➤ `Run` 菜单选项，你实际上是在对 Dart Web 应用调用 `pub serve` 命令，如图 6-17 所示。

![A978-1-4842-0556-3_6_Fig17_HTML.jpg](img/A978-1-4842-0556-3_6_Fig17_HTML.jpg)

图 6-17. 在 Dart Editor 中于 Dartium 里运行 Web 应用

此命令会启动一个开发服务器来执行你的 Dart Web 应用。进入 `testPub` 项目文件夹，运行 `pub serve` 以启动你的 Dart Web 应用，如图 6-18 所示。

![A978-1-4842-0556-3_6_Fig18_HTML.jpg](img/A978-1-4842-0556-3_6_Fig18_HTML.jpg)

图 6-18. 使用 `pub serve` 运行我们新的 `testPub` Dart Web 应用

##### Pub Upgrade

本章我们已经讨论过此命令，你可以直接从 Dart Editor 中使用它。如你所知，此命令会下载并安装你的 `pubspec.yaml` 项目文件中列出的所有依赖项的最新版本，如图 6-19 所示。

![A978-1-4842-0556-3_6_Fig19_HTML.jpg](img/A978-1-4842-0556-3_6_Fig19_HTML.jpg)

图 6-19. 运行 `pub upgrade`

##### Pub Uploader

此命令是一个用于管理软件包上传者的工具。上传者是指能够将软件包上传到 [`http://pub.dartlang.org`](http://pub.dartlang.org/) 的人员。使用此命令，你可以 `add`（添加）或 `remove`（移除）某个人员，使其成为或不再是该软件包的上传者。

* `pub uploader add me@email.com` 会将此人添加为上传者。
* `pub uploader remove me@email.com` 会将此人的上传者身份移除。

##### Pub Downgrade

此命令与 `Pub Upgrade` 相反。它允许你将当前软件包的依赖项降级到最旧的版本。

##### Pub help

`Pub help` 将显示 pub 的所有信息、命令和选项，如图 6-20 所示。

![A978-1-4842-0556-3_6_Fig20_HTML.jpg](img/A978-1-4842-0556-3_6_Fig20_HTML.jpg)

图 6-20. 运行 `pub help` 命令

##### Pub version

`Pub version` 将显示所安装的 Pub 的当前版本。

#### 总结

在本章中，我们学习了：

* 什么是 Pub 包管理器
* 如何为你的 Dart 项目创建 `pubspec.yaml` 文件
* 如何在你的项目中添加新的 pub 包
* 如何从 Dart Editor 运行 Pub 以获取添加到 `pubspec.yaml` 中的新 pub 包
* 所有用于正确管理 pub 包的 Pub 命令

### 7. 针对 Dart VM 和 Dartium 进行优化

在本书中，每当我们讨论如何运行应用程序时，都提到了 Dartium 和 Dart 虚拟机。

在本章中，我们将了解它们是什么以及如何使用它们。此外，我们还将向你展示什么是检查模式，以及如何在准备部署应用程序时，通过停用该模式来优化你的 Dart 应用程序。

#### Dart 虚拟机

Dart 虚拟机（Dart Virtual Machine）或 Dart VM 是 Dart 的虚拟机。与 Java 一样，Dart 需要一个能够识别并运行 Dart 代码的解释器。

**什么是虚拟机？**

虚拟机（VM）是对特定计算机系统的仿真。VM 是一种机器（例如，计算机）的软件实现，它像物理机一样执行程序。

例如，如果你编写一个 Dart 命令行应用程序并尝试在未安装 Dart VM 的系统上运行它，该应用程序将无法运行。它只是一个包含指令的简单文本文件，操作系统无法识别这些指令。为避免这种情况，你必须安装 Dart VM。Dart VM 能够识别并执行命令行应用程序、服务器端脚本、应用和服务器。就像 `pub` 或 `dart2js` 一样，Dart VM 也有可用的命令和选项。

**注意**

请记住，Dart 虚拟机是从 Dart 安装目录下执行的，在我们的例子中是 `/Applications/dart/dart-sdk/bin`。

运行此命令，你可以查看 Dart 虚拟机中所有可用的选项。

```
MacBook-Pro-de-Moises:bin moisesbelchin$ dart -h
用法: dart [<vm-标志>] <dart-脚本文件> [<dart-选项>]
执行作为 <dart-脚本文件> 传入的 Dart 脚本。

常用选项:
--checked 或 -c
    插入运行时类型检查并启用断言（检查模式）。
--help 或 -h
    显示此消息（添加 -v 或 --verbose 以获取有关所有 VM 选项的信息）。
--package-root=<路径> 或 -p<路径>
    查找包的位置，即 "package:..." 导入的位置。
--version
    打印 VM 版本。
```

`-c` 或 `--checked` 参数用于启用 Dart VM 的断言（检查模式）。正如我们提到的，此模式推荐在开发和测试阶段使用。

默认情况下，Dart VM 在生产模式下运行，因为检查模式会显著降低大型程序的执行速度。

`-h` 或 `--help` 参数用于显示 dart VM 的帮助信息。

`--version` 参数用于显示你安装的 Dart VM 版本。

```
MacBook-Pro-de-Moises:bin moisesbelchin$ dart --version
Dart VM 版本: 1.6.0 (2014 年 8 月 26 日 周二 22:30:33) 在 "macos_x64" 上
```

最后，`--package-root` 或 `-p` 后跟路径，将向 Dart 指明在应用程序中导入和使用包的位置。

我们将使用先前章节中创建的 `hello_world.dart` 文件，并演示如何通过 Dart VM 来执行它。我们可以通过运行此命令来确保我们的 `hola_mundo.dart` 应用程序能在我们的系统上运行。

```
MacBook-Pro-de-Moises:bin moisesbelchin$ dart /path/to/your/file/hellow_world.dart
Hello, World!
```

这看起来并不令人印象深刻，但接下来让我们看一些神奇的东西。我们将创建一个简单的 Web 服务器，并使用系统上的 Dart VM 来运行它。

这是我们简单 Web 服务器的代码：

```dart
import 'dart:io';

main() {
  HttpServer.bind('127.0.0.1', 8080).then((server) {
    server.listen((HttpRequest request) {
      request.response.write('Hello, Welcome to Dart');
      request.response.close();
    });
  });
}
```

代码非常简单。我们使用 `HttpServer` 类和 `bind` 方法，开始监听指定地址和端口上的 HTTP 请求。每当我们的服务器收到一个新请求，它就会显示一条欢迎信息，带你进入 Dart 的精彩世界，然后关闭与客户端的响应。通过此命令，使用 Dart VM 运行此 Web 服务器。

```
MacBook-Pro-de-Moises:bin moisesbelchin$ dart server.dart
```

运行命令后，你会看到 Dart VM 一直在等待接收 HTTP 请求。现在，打开浏览器，访问地址 [`http://127.0.0.1:8080`](http://127.0.0.1:8080/)。

我们这个用 Dart 编写的小服务器向我们发出了问候，如图 7-1 所示。

![A978-1-4842-0556-3_7_Fig1_HTML.jpg](img/A978-1-4842-0556-3_7_Fig1_HTML.jpg)

图 7-1. 来自我们小巧的 Dart Web 服务器的问候

**注意**

在服务器运行后，你可以在命令行中按 `CTRL+C` 来停止它。



#### Dartium

现在我们已经了解了 Dart VM 以及它对于运行代码的重要性，接下来我们将讨论 Dartium。但什么是 Dartium？我们之前已经提到过 Dartium，但为什么在下载并安装 Dart 时会包含它呢？正如我们所说，未来 Dart 应用程序可以直接在主流浏览器中本地运行，届时我们将不再需要 Dartium。但目前，我们有两种方式来运行和发布应用程序。第一种你已经在前面的章节中使用过：将 Dart 应用程序编译为 JavaScript 代码，随后任何带有 JavaScript 引擎的现代浏览器都能理解并执行它。第二种方式是在一个包含 Dart VM 的 Web 浏览器中直接运行 Dart Web 应用程序。

这就是 Dartium。Dartium 是一个开源的 Web 浏览器 [`Chromium`](http://www.chromium.org/)（谷歌 Chrome 正是基于此项目）并集成了 Dart VM。这也解释了其名称的由来：Dart + Chromium = Dartium。得益于这种浏览器与虚拟机的结合，我们可以直接在 Web 浏览器中执行 Dart Web 应用程序，而无需预先编译成 JavaScript。如前所述，Dartium 仅用于开发目的，不应在日常浏览中使用。Dart VM 和 Dartium 已包含在默认的 Dart 安装包中，与 Dart 编辑器、SDK、`pub` 以及 `dart2js` 一同提供。当你要运行 Web 应用程序时，它将作为运行 Dart Web 应用程序的默认浏览器。与其他应用程序类似，如果你使用的是 MacOS 系统，可以通过以下命令在命令行中运行 Chromium：

`$ /Applications/dart/chromium/Chromium.app/Contents/MacOS/Chromium`

如果你使用的是 Windows 系统，且 Dart 环境安装在 `C:\dart` 目录下，则使用以下命令：

`C:\dart> chromium\chrome.exe`

#### 检查模式

我们之前已经讨论过检查模式。该模式仅用于开发目的，因为它会添加警告和错误信息，以帮助你进行开发和调试。实际上，在检查模式下运行并带有警告的应用程序可能会被停止，但在生产模式下却可以正常运行。接下来，我们将了解如何启用和禁用检查模式，以便在部署 Dart 应用程序之前对其进行优化。我们将更改 Dartium 的标志来启用检查模式，以验证类型注解和检查断言。由于 Dartium 基于 Chromium，所有 Chromium 标志都应能正常工作。你可以通过访问 `chrome://version` 查看 Chromium 的命令行标志及更多信息，如图 7-2 所示。

![A978-1-4842-0556-3_7_Fig2_HTML.jpg](img/A978-1-4842-0556-3_7_Fig2_HTML.jpg)

图 7-2. 在 Chromium 中运行 `chrome://version`

如果你在 MacOS 或 Linux 系统上以检查模式运行 Dartium，可以使用 `DART_FLAGS='--checked'` 命令。通过运行此命令（如果你的系统是 MacOS），你将在检查模式下执行 Dartium。

`DART_FLAGS='--checked' path/Chromium.app/Contents/MacOS/Chromium`

如果你使用 Linux，可以使用此命令：

`DART_FLAGS='--checked' path /chrome`

在两种情况下都需要将 `path` 替换为你的 Chromium 路径。现在让我们看一个在 Dart VM 上启用检查模式的示例。我们将创建一个名为 `Chapter_7` 的命令行应用程序，该应用程序将包含以下示例代码：

```
void main() {
  int i = 'Hello, World!';
  print(i);
}
```

接下来，我们将向你展示启用和未启用检查模式运行此应用程序的区别。以及一个包含错误的应用程序如何在生产模式下正常工作，但在检查模式下失败。

打开你的命令行工具并运行以下命令：

`$ dart chapter_7.dart`

你将看到消息 `Hello World!`。这意味着什么？Dart VM 默认以检查模式关闭的状态运行，因此我们将一个字符串赋给了 `int` 变量 `i`，但 Dart VM 并未对此作出反应。

让我们看看如果启用检查模式运行相同的命令会发生什么。在你的终端中运行此命令：

`$dart –c chapter_7.dart`

你将看到类似于图 7-3 的输出。

![A978-1-4842-0556-3_7_Fig3_HTML.jpg](img/A978-1-4842-0556-3_7_Fig3_HTML.jpg)

图 7-3. 在检查模式下运行 Dart 代码

这就是检查模式在开发和调试阶段非常有用的主要原因。我们的示例代码中存在错误：不应该将字符串赋给 `int` 变量，而 Dart VM 抛出了一个 `TypeError` 异常来警告我们。检查模式会执行大量的类型检查和断言，这些操作在大型应用程序中会显著降低运行速度。

如 第 4 章 所示，`Pub` 具有 `--mode` 选项，而 `dart2js` 具有 `-c` 选项，用于在编译应用程序以部署时启用或禁用检查模式。这些选项会显著影响编译后文件的大小。如果启用检查模式，编译后的文件中会包含大量的运行时类型检查和断言。请记住，仅在开发和调试过程中使用检查模式，并在编译应用程序时禁用它。这将优化编译后文件的大小并加快应用程序的首次加载速度。

#### 总结

在本章中，我们学习了：

* 什么是 Dart 虚拟机
* 什么是 Dartium
* 什么是检查模式，以及如何在应用程序上线时禁用它以进行优化

### 8. 使用 Dart 格式化工具清理代码

在本章中，我们将向你介绍一款自 Dart 1.3 起可用的新 Dart 工具，它可以帮助你清理 Dart 代码。

我们将了解这个新工具是什么，以及如何通过命令行（包含所有选项）和 Dart 编辑器来使用它。



#### Dart 格式化工具

自 Dart 1.3 起，我们拥有了一款可与 Dart 一同使用的新工具，它能让你自动且正确地格式化 Dart 代码。这款工具就是 Dart 格式化工具，你可以通过以下两种模式从 Dart SDK 的 `bin` 目录下运行它。

```
dart-sdk/bin/dartfmt [flags] FILE.DART
```

```
dart-sdk/bin/dartfmt [flags] DIRECTORY
```

它的用法很简单。如果你指定一个 Dart 文件，该工具将对该文件进行相应修改；如果你指定一个目录，Dart 格式化工具将对该目录下递归找到的所有文件进行修改。默认情况下，`dartfmt` 所做的所有更改都会显示在标准输出中。以下是你可以与 Dart 格式化工具一起使用的所有选项或标志：

- `-h`, `--help`：显示使用信息。
- `-w`, `--write`：将重新格式化的结果直接写入文件（覆盖内容），并且不将结果显示在标准输出上。
- `-t`, `--transform`：对代码进行修改。例如，如果控制结构没有花括号，则会添加它们。
- `-l`, `--max_line_length`：设置行的长度到指定值，默认设置为 80 个字符。如果你不希望行符合特定长度，可以指定 `Infinity` 或 `Inf` 值。
- `-m`, `--machine`：重新格式化的结果以特定格式保存以便于解析，它会将文件保存为 JSON 格式。

让我们看一些示例。

使用 `-h` 选项运行 `dartfmt`，我们可以看到关于此应用程序的所有用户信息。

```
MacBook-Pro-de-Moises:bin moisesbelchin$ dartfmt -h
```

```
dartfmt formats Dart programs.
Without an explicit path, dartfmt processes the standard input. Given a file, it operates on that file; given a directory, it operates on all .dart files in that directory, recursively. (Files starting with a period are ignored.) By default, dartfmt prints the reformatted sources to standard output.
Usage: dartfmt [flags] [path...]
Supported flags are:
  -w, --write              Write reformatted sources to files (overwriting contents). Do not print reformatted sources to standard output.
  -t, --transform          Perform code transformations.
  -l, --max_line_length    Wrap lines longer than this length. To never wrap, specify "Infinity" or "Inf" for short.
  (defaults to "80")
  -m, --machine            Produce output in a format suitable for parsing.
  -h, --help               Print this usage information.
```

使用 `-w` 选项运行 `dartfmt` 会将更改写入文件。

处理一个包含以下示例代码的文件：

```
/**
 * DocString for this file.
 */
import 'dart:html';

/// Application entrypoint.
void main() {
  int zero;
  if (0==0)
    zero=0;
  else if (0==1)
    zero=1;
  else if (0==2)
    zero=2;
}
```

当你运行此命令时：

```
MacBook-Pro-de-Moises: bin moisesbelchin$ dartfmt -w test.dart
```

你将得到以下结果：

```
/**
 * DocString for this file.
 */
import 'dart:html';

/// Application entrypoint.
void main() {
  int zero;
  if (0 == 0) zero = 0; else if (0 == 1) zero = 1; else if (0 == 2) zero = 2;
}
```

使用 `-t` 选项运行 `dartfmt`，将进行代码转换，例如在控制结构中添加花括号。

当你运行此命令时：

```
MacBook-Pro-de-Moises: bin moisesbelchin$ dartfmt -w -t test.dart
```

你将得到以下结果：

```
/**
 * DocString for this file.
 */
import 'dart:html';

/// Application entrypoint.
void main() {
  int zero;
  if (0 == 0) {
    zero = 0;
  } else if (0 == 1) {
    zero = 1;
  } else if (0 == 2) {
    zero = 2;
  }
}
```

最后，如果你运行此命令：

```
MacBook-Pro-de-Moises: bin moisesbelchin$ dartfmt -w -t -m test.dart
```

你将得到 JSON 格式的结果：

```
{
  "source":"/**\n * DocString for this file.\n */\nimport 'dart:html';\n\n/// Aplicattion Entrypoint.\nvoid main() {\n int zero;\n if (0 == 0) {\n   zero = 0;\n } else if (0 == 1) {\n   zero = 1;\n } else if (0 == 2) {\n   zero = 2;\n }\n}\n",
  "selection": {
    "offset":-1,
    "length":-1 }
}
```

你还可以在使用 Dart Editor 时运行 Dart 格式化工具。在代码编辑器中，你可以右键单击正在编辑的文件并选择 `Format`。正如你在图 8-1 中看到的，这个选项类似于使用 `-w` 选项运行 `dartfmt`。

![A978-1-4842-0556-3_8_Fig1_HTML.jpg](img/A978-1-4842-0556-3_8_Fig1_HTML.jpg)

图 8-1. 在开发过程中运行 Dart 格式化工具

#### 总结

在本章中，我们学习了：

- 什么是 Dart 格式化工具
- 如何从命令行使用这个工具以及它支持哪些选项
- 如何从 Dart Editor 清理你的 Dart 代码

### 9. 生成 Dart 代码文档

在撰写本书时，我们使用的是最新的 Dart 稳定版本 1.7。在本章中，我们想要展示可用于在 Dart 中生成代码文档的工具。我们将讨论 `docgen`（文档生成器）。我们将介绍 `docgen` 工具及其选项，并使用它来生成一个简单库的文档。



#### docgen

此工具旨在替代之前的 Dart 文档生成工具 `dartdoc`，并彻底改变了文档生成流程。`dartdoc` 会从你选择的 Dart 文件中生成 HTML 静态文档，而 `docgen` 则生成更适合外部工具且易于处理的 YAML 或 JSON 文件。此外，`docgen` 配备了一个可作为本地服务器运行的新系统，用于处理 JSON 或 YAML 文件，并通过网页浏览器展示文档，类似于 `https://api.dartlang.org/`。显然，`docgen` 及其前身 `dartdoc` 都使用代码文档注释（我们将在后续章节中介绍）来生成你的应用、库或包的文档。

文档注释通过使用 `///` 或 `/**/` 来生成。

以下是一些文档注释的示例：

```
/**
 * Shift the bits of this integer to the right by [shiftAmount].
 *
 * Shifting to the right makes the number smaller and drops the least
 * significant bits, effectively doing an integer division by
 * `pow(2, shiftIndex)`.
 *
 * It is an error of [shiftAmount] is negative.
 */
int operator >>(int shiftAmount);

/// Returns true if and only if this integer is even.
bool get isEven;
```

让我们看看 `docgen` 是如何工作的，以及它的选项。这是你必须使用此工具的方式。

```
MacBook-Pro-de-Moises:dart moisesbelchin$ docgen [OPTIONS] directory/file
```

如果你选择一个目录，`docgen` 将递归处理该目录中的所有文件；如果你选择一个文件，`docgen` 将仅为该文件生成文档。以下是你可以与 `docgen` 一起使用的所有选项。运行此命令以查看所有选项。

```
MacBook-Pro-de-Moises: dart moisesbelchin$ docgen -h
```

你将获得关于如何使用此工具的所有信息。

```
-h, --help                   打印帮助和用法信息。
-v, --verbose                输出更多日志信息。
   --include-private         标记以包含私有声明。
   --[no-]include-sdk        标记以解析 SDK 库文件。
(默认为 on)
   --parse-sdk               仅解析 SDK 库文件。
   --package-root            设置被分析库的包根目录。
   --compile                 在本地克隆文档查看器仓库（如果尚不存在），并使用 dart2js 编译
   --serve                   在本地克隆文档查看器仓库（如果尚不存在），使用 dart2js 编译，并启动一个简单的服务器
   --no-docs                 不生成任何新文档
   --introduction            将所提供的 Markdown 文本文件作为生成文档的介绍。（默认为 ""）
   --out                     输出目录的名称。
(默认为 "docs")
   --exclude-lib             从文档中排除以此名称命名的库
   --[no-]include-dependent-packages          假定我们正在为单个包生成文档，并且在其包含 pubspec 文件的目录中运行。包括其所有依赖包的文档。（默认为 on）
   --sdk                     SDK 目录
   --start-page              默认情况下，查看器将从 SDK 介绍页面启动。要启动到其他页面（例如某个包），请在此参数中提供该包的名称，例如 --start-page=intl 将使查看器的起始页变为 intl 包。
   --[no-]indent-json        将 JSON 输出的每一级缩进两个空格
用法：dart docgen.dart [OPTIONS] fooDir/barFile
```

我们将详细为你展示所有选项。

#### DocGen 选项

- `-h, --help`。显示帮助和用法信息。
- `-v, --verbose`。在生成过程中显示更多有用的信息。
- `--include-private`。在文档中包含私有声明。私有声明是指你在库级别编写的私有方法、变量或类。我们将在第 18 章深入讨论此主题。
- `--[no-]include-sdk`。将在你的文档中包含或不包含 SDK 文件。默认为包含 SDK 文件。
- `--parse-sdk`。仅解析 SDK 库。
- `--package-root`。为被分析的库设置根目录。
- `--compile`。克隆文档查看器应用程序并使用 `dart2js` 编译。
- `--serve`。与 `--compile` 类似，下载应用程序查看器，编译它，并运行简单的 Web 服务器，以便通过网页浏览器查看文档。
- `--no-docs`。使用此选项避免生成任何新文档。如果文档之前已经编译过，此选项与 `--serve` 选项一起使用时，可以更快地启动。
- `--introduction`。添加文本作为生成文档的介绍。默认为 `""`。稍后我们将看到此选项的一个示例。
- `--out`。设置输出目录的名称。默认为 `"docs"`。
- `--exclude-lib`。将从文档中排除你设置的库。
- `--[no-]include-dependent-packages`。将在文档中包含或不包含依赖包。默认为开启。
- `--sdk`。设置 SDK 目录。
- `--start-page`。默认情况下，查看器将从介绍页面启动。使用此参数，你可以让查看器从另一个页面启动。

注意

`--compile` 和 `--serve` 选项要求你的系统上已安装 GIT。

我们将看一些 `docgen` 的使用示例。我们先从一个简单的包含如下内容的 `test.dart` 文件开始。

```
/**
 * An arbitrarily large integer.
 *
 * **Note:** When compiling to JavaScript, integers are
 * implemented as JavaScript numbers. When compiling to JavaScript,
 * integers are therefore restricted to 53 significant bits because
 * all JavaScript numbers are double-precision floating point
 * values. The behavior of the operators and methods in the [int]
 * class therefore sometimes differs between the Dart VM and Dart code
 * compiled to JavaScript.
 *
 * It is a compile-time error for a class to attempt to extend or implement int.
 */
abstract class int {
  /**
   * Bit-wise and operator.
   *
   * Treating both `this` and [other] as sufficiently large two's component
   * integers, the result is a number with only the bits set that are set in
   * both `this` and [other]
   *
   * Of both operands are negative, the result is negative, otherwise
   * the result is non-negative.
   */
  int operator &(int other);

  /** Returns `this.toDouble()`. */
  double roundToDouble();

  /** Returns `this.toDouble()`. */
  double floorToDouble();

  /** Returns `this.toDouble()`. */
  double ceilToDouble();

  /** Returns `this.toDouble()`. */
  double truncateToDouble();

  /**
   * Returns a String-representation of this integer.
   *
   * The returned string is parsable by [parse].
   * For any `int` [:i:], it is guaranteed that
   * [:i == int.parse(i.toString()):].
   */
  String toString();
}
```

如果你运行此命令：

```
MacBook-Pro-de-Moises:documentation moisesbelchin$ docgen test.dart
```

你将看到 `docgen` 生成了 `docs` 目录（`docgen` 的默认输出目录），其中包含所有包含文档的 JSON 格式文件。

```
MacBook-Pro-de-Moises:documentation moisesbelchin$ docgen test.dart
WARNING: No package root defined. If Docgen fails, try again by setting the --package-root option.
Package Root: null
Added to libraries: file:///Users/moisesbelchin/dart/documentation/test.dart
SDK Root: /Applications/dart/dart-sdk
```



这是 `docgen` 的新行为。在 Dart 的先前版本中，`docgen` 默认会自动生成包含核心库的文档，如下所示。

```
MacBook-Pro-de-Moises:documentation moisesbelchin$ docgen test.dart
WARNING: No package root defined. If Docgen fails, try again by setting the --package-root option.
Package Root: null
Added to libraries: file:///Users/moisesbelchin/dart/documentation/test.dart
Add to SDK: dart:async
Add to SDK: dart:collection
Add to SDK: dart:convert
Add to SDK: dart:core
Add to SDK: dart:html
Add to SDK: dart:indexed_db
Add to SDK: dart:io
Add to SDK: dart:isolate
Add to SDK: dart:js
Add to SDK: dart:math
Add to SDK: dart:mirrors
Add to SDK: dart:profiler
Add to SDK: dart:typed_data
Add to SDK: dart:svg
Add to SDK: dart:web_audio
Add to SDK: dart:web_gl
Add to SDK: dart:web_sql
SDK Root: /Applications/dart/dart-sdk
Cannot find MDN docs expected at /Applications/dart/utils/apidoc/mdn/database.json
```

在最近的 `docgen` 版本中，你可以使用 `--include-sdk` 选项将核心库添加到你的库文档中。

![A978-1-4842-0556-3_9_Fig1_HTML.jpg](img/A978-1-4842-0556-3_9_Fig1_HTML.jpg)

图 9-1. 使用 `docgen` 生成的 JSON 文件

好了，但 JSON 文件呢？我怎样才能以更人性化的格式查看文档呢？

让我们尝试一些更有趣的事情。我们将使用 `docgen` 的 `--serve` 选项，但请记住，你的系统上必须安装 GIT。

**注意：** GIT 是由 Linux 的创建者 Linus Torvalds 设计的版本控制系统。如果你想了解更多信息或使用说明，请访问 [`git-scm.com/`](http://git-scm.com/)。

为什么需要 GIT？`--serve` 选项会下载查看器文档仓库，用 `dart2js` 编译它，并启动一个本地 Web 服务器，以便你使用 Web 浏览器访问和查看文档。文档查看器应用程序的仓库是一个 GIT 仓库，因此你需要在系统上安装 GIT。在系统上安装 GIT 后，运行以下命令。

```
MacBook-Pro-de-Moises:documentation moisesbelchin$ docgen --serve test.dart
```

此时，除了生成 JSON 文件外，它还会下载 `dartdoc-viewer`，这是一个用 Dart 编写的应用程序，用于以更易读的格式显示生成的文档 JSON 文件。它将下载查看器启动器，运行 `dart2js` 来编译 `dartdoc-viewer`，并启动 Web 服务器以查看生成的文档。

命令的结果如图 9-2 所示。

![A978-1-4842-0556-3_9_Fig2_HTML.jpg](img/A978-1-4842-0556-3_9_Fig2_HTML.jpg)

图 9-2. `docgen --serve` 输出信息

正如你在输出信息中看到的，你现在可以浏览器导航到 `http://localhost:8080` 来查看新文档，如图 9-3 所示。

![A978-1-4842-0556-3_9_Fig3_HTML.jpg](img/A978-1-4842-0556-3_9_Fig3_HTML.jpg)

图 9-3. 我们的 `test.dart` 库的新文档

如前所述，我们可以将 `--no-docs` 选项与 `--serve` 结合使用，以更快地启动我们之前生成的文档。

如果你运行此命令，可以看到 `docgen` 如何启动 `dartdoc` 查看器应用程序，而无需重新编译文档。

```
MacBook-Pro-de-Moises:documentation moisesbelchin$ docgen --no-docs --serve test.dart
```

你可以看到类似如下的输出。

```
process output: Resolving dependencies...
analyzer 0.22.4 (0.23.0-dev.13 available)
> args 0.12.1 (was 0.12.0+2)
barback 0.15.2+2
browser 0.10.0+2
code_transformers 0.2.3+1
collection 0.9.4 (1.1.0 available)
csslib 0.11.0+2
html5lib 0.12.0
logging 0.9.2
matcher 0.11.1
observe 0.12.1+1
path 1.3.0
polymer 0.15.1+3
polymer_expressions 0.13.0
pool 1.0.1
smoke 0.2.1+1
source_maps 0.10.0
source_span 1.0.0
stack_trace 1.1.1
template_binding 0.13.1
unittest 0.11.0+5
utf 0.9.0+1
watcher 0.9.3
web_components 0.9.0
yaml 0.9.0+2 (2.1.0 available)
Changed 1 dependency!
Precompiling dependencies...
Loading source assets...
Loading polymer/src/build/mirrors_remover, polymer/src/build/delete_file, polymer/src/build/remove_sourcemap_comment, observe and smoke/src/default_transformer transformers...
Precompiled polymer and smoke.
Precompiling executables...
Loading source assets...
Precompiled polymer:new_element.
Precompiled polymer:new_entry.
process stderr:
Compiling the app to JavaScript.
process output: info Took 0.3s (0.0s awaiting secondary inputs).
info Took 1.0s (0.8s awaiting secondary inputs).
info Took 1.0s (0.8s awaiting secondary inputs).
warning line 10, column 3 of web/index.html: No need to include "dart_support.js" by hand anymore. See http://goo.gl/5HPeuP#polymer_43 for details.
<script src="packages/web_components/dart_support.js"></script>
^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^^
info Took 1.9s (0.0s awaiting secondary inputs).
Done! All files written to "out"
Running dart2js
Done
process stderr:
Docs are available at /Users/moisesbelchin/dart/documentation/dartdoc-viewer/client/out/web
Server launched. Navigate your browser to: http://localhost:8080
```

现在让我们看看如何使用 `--introduction` 选项向生成的文档添加文本。

我们将创建一个名为 `intro.txt` 的新文件，并添加以下文本到该文件中。

```
This is our test library with great documentation generated.
```

现在运行以下命令，看看如何使用这个新选项，并在生成的文档中查看新 `intro.txt` 文件的内容。

```
MacBook-Pro-de-Moises:documentation moisesbelchin$ docgen --introduction=intro.txt --serve test.dart
```

如图 9-4 所示，新文档包含了自定义的介绍文本。

![A978-1-4842-0556-3_9_Fig4_HTML.jpg](img/A978-1-4842-0556-3_9_Fig4_HTML.jpg)

图 9-4. 带有自定义介绍的新文档

#### 总结

在本章中，我们学习了：

-   什么是 `docgen` 及其所有选项
-   如何为我们的库生成文档
-   如何使用 `--serve` 选项提供生成的文档
-   如何加速 `docgen` 的启动查看器
-   如何使用 `--introduction` 选项向生成的文档添加自定义文本

### 10. 使用 Observatory 监控你的应用程序

在本章中，我们将了解 Dart 中引入的一个相对较新的工具，称为 Observatory。我们将学习如何利用它来调试和分析我们的 Web 及命令行应用程序。



#### Observatory

Observatory，一个用于分析和调试 Dart 应用的工具，在 Dart 1.4 中引入。如你所知，Dart 是一种需要`Dart VM`来运行的解释型编程语言。深入虚拟机非常重要，因为了解其内部工作机制有助于尝试改进它。遗憾的是，并非每个人都有知识或时间去研究虚拟机内部的工作原理。

每个工程师都知道，如果不掌握工作原理，就很难解决出现的问题，几乎不可能尝试改进它们。为了解虚拟机的工作方式以及如何改进你的应用，Dart 开发团队为你带来了`Observatory`。

此工具允许你实时查看应用在虚拟机内的运行情况，并调查应用在何处花费了更多时间、消耗了更多内存等。

`Observatory`将允许你：

*   确定应用在何处花费时间
*   检查已分配的内存
*   查看哪些代码行已执行
*   调试内存泄漏
*   调试内存碎片

这个令人惊叹的新工具将允许你调试 Dart Web 应用以及 Dart 命令行应用。

我们将使用两个不同的示例应用来了解`Observatory`的工作方式。

#### Observatory 与命令行应用

首先，我们将打开一个包含示例内容的命令行应用，如图 10-1 所示。

![A978-1-4842-0556-3_10_Fig1_HTML.jpg](img/A978-1-4842-0556-3_10_Fig1_HTML.jpg)

*图 10-1. 打开一个新的示例命令行应用*

我们对默认的示例应用做了一点改动，添加了一些变量，运行了一个`forEach`循环，并显示了一条消息。你可以在这里找到代码：

```
void main() {
  String msg = "Hello, Command-line app!";
  List greetings = [1, 2, 3, 4, 5];
  greetings.forEach((c) {
    print("${c} : ${msg}");
  });
}
```

现在让我们运行这个示例应用，并查看我们新朋友`Observatory`中显示的关于它的所有信息。请注意，我们在示例的第 2 行设置了一个断点，如图 10-2 所示。从 Dart Editor 运行此应用，然后在输出视图中单击“打开 Observatory”按钮（如图 10-2 所示）以打开此新工具。

![A978-1-4842-0556-3_10_Fig2_HTML.jpg](img/A978-1-4842-0556-3_10_Fig2_HTML.jpg)

*图 10-2. 打开 Observatory 以查看我们的命令行应用*

每次运行应用时，你都可以在输出视图中看到此消息，告知你`Observatory`正在哪里运行：

`Observatory listening on` `http://127.0.0.1:50751`

一旦你单击了“打开 Observatory”按钮，你就可以看到新工具正在运行，显示所有重要信息，如图 10-3 所示。

> **注意**
> `Observatory`需要互联网连接才能显示你在图 10-3 中看到的 Google 图表 API；没有它，页面将显示为空白页。

![A978-1-4842-0556-3_10_Fig3_HTML.jpg](img/A978-1-4842-0556-3_10_Fig3_HTML.jpg)

*图 10-3. Observatory 显示关于 `hellocommand.dart` 应用的信息*

返回你的应用，单击调试器的“单步跳过”按钮（或按几次 F6）以运行两个语句，然后转到浏览器查看`Observatory`如何变化以及向你显示更多关于内存的信息。你还将看到它的图形如何变化。此外，`Observatory`有不同的选项来查看关于类、堆栈跟踪、CPU 分析和内存管理的所有信息，如图 10-4 所示。

![A978-1-4842-0556-3_10_Fig4_HTML.jpg](img/A978-1-4842-0556-3_10_Fig4_HTML.jpg)

*图 10-4. Observatory 在运行中*

你可以直接通过`Observatory`使用恢复、单步、单步跳过和单步跳出按钮（如图 10-4 所示）来管理你的应用，就像在 Dart Editor 调试器中一样。

#### Observatory 与 Web 应用

是时候运行一个 Web 应用并探索我们可以通过`Observatory`获得的信息了。我们将打开 Sunflower Dart Editor 演示应用，通过`Observatory`进行测试。转到 `Tools ➤ Welcome Page` 并打开 Sunflower 演示 Web 应用。

应用打开后，单击 `Run ➤ Run`。请注意，在输出视图中，“打开 Observatory”按钮现在已禁用，如图 10-5 所示。那么，在运行 Web 应用时，你如何从`Observatory`获取信息呢？

![A978-1-4842-0556-3_10_Fig5_HTML.jpg](img/A978-1-4842-0556-3_10_Fig5_HTML.jpg)

*图 10-5. 运行 Web 应用时，“打开 Observatory”按钮被禁用*

当你在运行 Web 应用并希望通过`Observatory`检查正在发生的事情时，你需要在 Dartium 中打开 Chrome 开发者工具。

在 Mac OS 上按 `Alt+CMD+I`，在 Linux/Windows 上按 `CTRL+Shift+I`，或者从 Dartium 菜单中选择 `Tools ➤ Developer Tools`。你应该会在 Dartium 窗口底部看到一个新建面板。在这个新面板中，你应该会看到 `Observatory` 选项，如图 10-6 所示。单击此按钮以访问 `Observatory`。

![A978-1-4842-0556-3_10_Fig6_HTML.jpg](img/A978-1-4842-0556-3_10_Fig6_HTML.jpg)

*图 10-6. 在 Dartium 上打开 Observatory*

一旦你在 Dartium 上打开了`Observatory`，选择你想要调查的信息——类层次结构、堆栈跟踪、CPU 配置文件、分配配置文件、堆映射或度量。

一旦你选择了其中一项，你应该会看到其所有信息。`Observatory`将添加一个导航菜单，如图 10-7 所示，以便更轻松地在项目之间切换以查看不同的信息。

> **注意**
> 类层次结构和度量屏幕不会显示我们提到的导航面包屑，但你可以通过单击主要的`Observatory`链接返回。

![A978-1-4842-0556-3_10_Fig7_HTML.jpg](img/A978-1-4842-0556-3_10_Fig7_HTML.jpg)

*图 10-7. Observatory 导航菜单和内存管理*

在分配配置文件屏幕中（如图 10-8 所示），你将看到隔离区在给定时刻如何使用内存。此选项还提供了可用于研究已分配内存的累加器值。这有助于你检测内存泄漏错误。

![A978-1-4842-0556-3_10_Fig8_HTML.jpg](img/A978-1-4842-0556-3_10_Fig8_HTML.jpg)

*图 10-8. Observatory ➤ 分配配置文件*

堆栈跟踪屏幕（如图 10-9 所示）以树状形式显示任何给定隔离区的活动堆栈帧。此窗口允许你通过单击 `+` 图标展开任何帧。

![A978-1-4842-0556-3_10_Fig9_HTML.jpg](img/A978-1-4842-0556-3_10_Fig9_HTML.jpg)

*图 10-9. Observatory ➤ 堆栈跟踪*

CPU 配置文件屏幕（如图 10-10 所示）允许你调查虚拟机在执行隔离区时所花费的时间。

![A978-1-4842-0556-3_10_Fig10_HTML.jpg](img/A978-1-4842-0556-3_10_Fig10_HTML.jpg)

*图 10-10. Observatory ➤ CPU 配置文件*

堆映射屏幕（如图 10-11 所示）允许你随时查看特定隔离区的内存碎片。此屏幕将显示由颜色表示的内存块。一页内存为 256 KB，每个页面由一条水平黑线分隔。此屏幕上的每种颜色代表不同的对象、空闲空间或指令。

例如，白色表示空闲空间，紫色显示语句。

![A978-1-4842-0556-3_10_Fig11_HTML.jpg](img/A978-1-4842-0556-3_10_Fig11_HTML.jpg)

*图 10-11. Observatory ➤ 堆映射*



最后，`Metrics`（度量）屏幕显示 Dart 虚拟机如何使用不同的堆。在左侧，你可以选择想要详细查看的堆。在屏幕底部，你可以更改刷新率和样本缓冲区大小，如图 10-12 所示。

![A978-1-4842-0556-3_10_Fig12_HTML.jpg](img/A978-1-4842-0556-3_10_Fig12_HTML.jpg)

图 10-12.
Observatory ➤ 度量

#### 总结

在本章中，我们学习了以下内容：

- 什么是 `Observatory`
- 如何使用 `Observatory` 分析你的 Web 或命令行应用程序
- 如何从命令行应用程序和 Web 应用程序运行 `Observatory`
- 如何使用 `Observatory` 的不同屏幕来监控应用程序的类层次结构、堆栈跟踪、CPU 配置文件、分配配置文件、堆映射和度量。

