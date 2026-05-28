# 9. 为发布做好准备

*启动某件事的最后百分之十所需的精力和前百分之九十一样多。*

——罗伯·卡林

这是一句有力的引言，但事实往往证明它非常正确。然而，对于使用 React Native 启动我们的应用来说，这只是小菜一碟。本章涵盖了如何为 iOS 和 Android 创建构建版本以分发你的 React Native 应用。我们还介绍了一些第三方平台，它们可以使分发过程完全无压力。以下是本章涵盖的主题：

*   Apple 和 Google Play 分发系统
*   为 iOS 或 Android 创建构建版本
*   测试版测试

## `Apple` 开发者账户

要为 iOS 设备创建用于测试的构建版本，或者将应用分发给 `Apple App Store` 上的实际用户，你必须首先创建并支付 `Apple` 开发者账户的费用。个人开发者账户费用约为 99 美元，非常适合独立开发者，或者即使是小型组织中的开发者也是如此。但是，如果你的公司政策要求你是团队成员，那么你的公司可以申请企业账户。表 9-1 列出了差异，以便你确定最适合你的组织的方式。

**表 9-1.** 选择你的选项

| | 仅 `Apple ID` | `Apple` 开发者计划 | 企业计划 |
|---|---|---|---|
| `Xcode` 开发者工具 | ✓ | ✓ | ✓ |
| `Xcode` 测试版 | ✓ | ✓ | ✓ |
| 在设备上测试 | ✓ | ✓ | ✓ |
| 开发者论坛 | ✓ | ✓ | ✓ |
| 操作系统测试版 | × | ✓ | ✓ |

### `iOS` 开发相关配置

### 开发者账户对比

| 功能 | 免费账户 | 个人开发者账户 | 企业开发者账户 |
|------|----------|----------------|----------------|
| 高级应用功能 | × | ✓ | ✓ |
| 代码级支持 | × | ✓ | ✓ |
| 在苹果应用商店之外分发 | × | ✓ | ✓ |
| 应用商店分发 | × | ✓ | × |
| `App Store Connect` | × | ✓ | × |
| `Safari` 扩展 | × | ✓ | × |
| 提供自定义应用 | × | ✓ | × |
| 向员工分发自定义应用 | × | ✓ | × |
| 向员工分发专有应用 | × | × | ✓ |
| 费用 | 免费 | 99 美元（每年） | 299 美元（每年） |

### 创建 `Apple` 开发者账户

要创建您的 `Apple` 开发者账户，请访问 [`https://developer.apple.com/`](https://developer.apple.com/)。

## `Google Play Console`

对于 `Android` 系统，在开发或测试阶段您无需拥有 `Google Play` 的付费账户。但是，当您最终需要发布应用（即将其发布到 `Google Play Store`）时，需要支付一次性注册费用 US$25。不过，只有在章节末尾您希望将应用发布到 `Play Store` 时才需要此项操作。要了解更多关于 `Google Play Console` 的信息，请访问 [`https://play.google.com/apps/publish/`](https://play.google.com/apps/publish/)。

## `iOS` 构建流程

为了做好准备，我们必须设置 `Apple` 开发者资料。`Apple` 有一套特定的方式来设置证书、标识符和配置文件。不用担心；我们将通过为 `React Native` 应用设置这些来了解它们。一旦您拥有了付费的开发者账户，请登录 [`https://developer.apple.com/`](https://developer.apple.com/)。您将看到两个选项，如图 9-1 所示。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig1_HTML.jpg](img/346704_2_En_9_Fig1_HTML.jpg)

**图 9-1.** `Apple Developer` console

第一个选项是 `Certificates, Identifiers & Profiles`，第二个是 `App Store Connect`。`App Store` 是我们上传应用构建版本来提交给 `Apple` 审核以发布应用到 `App Store`，以及使用 `TestFlight` 进行 `Beta` 测试的地方。

打开 `Certificates, Identifiers & Profiles` 页面，在左侧选择 `Development`，然后点击右侧的加号（+）按钮，开始开发和分发证书的流程（图 9-2）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig2_HTML.jpg](img/346704_2_En_9_Fig2_HTML.jpg)

**图 9-2.** 开始开发和分发流程

然后您将可以选择创建开发证书或分发证书（图 9-3）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig3_HTML.jpg](img/346704_2_En_9_Fig3_HTML.jpg)

**图 9-3.** 选择开发和分发证书

两者我们都需要，因为我们计划将应用发布到 `App Store`，并且两者的流程是相同的。选择 `iOS App Development` 并继续下一步。那里会有如何在 `Mac` 机上生成证书的说明，然后上传该证书。为此，您需要使用钥匙串工具。

### 创建 `CSR` 文件

在 `Mac` 的 `Applications` 文件夹中，打开 `Utilities` 文件夹并启动 `Keychain Access`。从 `Keychain Access` 下拉菜单中，选择 `Keychain Access ➤ Certificate Assistant ➤ Request a Certificate from a Certificate Authority`。在 `Certificate Information` 窗口中，输入以下信息：

1.  在 `User Email Address` 字段中，输入您的电子邮件地址。
2.  在 `Common Name` 字段中，为您的私钥创建一个名称（例如 `John Doe Dev Key`）。
3.  `CA Email Address` 字段应留空。
4.  在 `Request is` 组中，选择 `Saved to disk`。

在 `Keychain Access` 中点击 `Continue` 以完成 `CSR` 生成过程。完成后，点击 `Continue`，您将在开发者门户中看到上传 `CSR` 文件的选项（图 9-4）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig4_HTML.jpg](img/346704_2_En_9_Fig4_HTML.jpg)

**图 9-4.** `Apple Developer` portal 上的证书上传页面

`CSR` 文件上传后，点击 `Continue`。在最后一步，您将可以选择下载证书。双击它，它将加载到您的钥匙串中。

接下来，按照相同的步骤设置分发证书。成功完成后，您可以在 `Keychain ➤ My Certifications` 中检查已安装的证书。

接下来，我们要创建一个对每个应用都唯一的 `App ID`。在 `Identifiers` 下，选择 `App IDs`，然后点击加号（+）按钮（图 9-5）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig5_HTML.jpg](img/346704_2_En_9_Fig5_HTML.jpg)

**图 9-5.** `Developer` portal 上的 `App ID` 列表页面

这将打开图 9-6 所示的屏幕。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig6_HTML.jpg](img/346704_2_En_9_Fig6_HTML.jpg)

**图 9-6.** 在 `Apple Developer` portal 中注册 `App ID`

请注意 `Bundle ID`，因为它与我们在 `App ID` 中必须使用的 `ID` 相同。稍后当打开代码创建应用构建版本时，我们会用到它。在我们的示例中，它被命名为 `com.sampleRN.app`，但您可以使用任何您想要的名字。点击 `Continue`，您的 `App ID` 将列在 `App IDs` 部分中（图 9-7）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig7_HTML.jpg](img/346704_2_En_9_Fig7_HTML.jpg)

**图 9-7.** `Apple Developer` portal 中显示的 `App ID`

接着，我们为 `sampleReactNative` 应用创建一个开发和分发配置文件。向下滚动到 `Provisioning Profiles` 部分，选择 `Development`，然后点击加号（+）按钮（图 9-8）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig8_HTML.jpg](img/346704_2_En_9_Fig8_HTML.jpg)

**图 9-8.** Apple Developer portal 中的 iOS Provisioning Profiles 列表页面

从下拉列表中选择相应的 App ID。在我们的案例中，它是我们在上一节为 `sampleReactNative` 应用创建的 App ID（图 9-9）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig9_HTML.jpg](img/346704_2_En_9_Fig9_HTML.jpg)

**图 9-9.** Apple Developer portal 上的 "添加 iOS Provisioning Profiles" 页面

点击 `Continue`。您的 `Development Provisioning` 配置文件将被生成。双击它，它将自动加载到您的 Xcode 中。在继续下一节之前，请使用相同的过程为 `sampleReactNative` 应用创建一个 `Distribution Provisioning` 配置文件。

至此，所有基本设置已完成。在下一节中，您将学习如何为应用创建构建版本，并使用 TestFlight 在团队成员之间分发。

### 生成 iOS .ipa（iPhone 应用归档文件）

在创建构建版本并将其托管到 TestFlight 进行测试之前，我们应先将源代码加载到 Xcode 中。从 React Native 源代码的根目录，导航到相应的文件夹并点击 Xcode 项目文件（图 9-10）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig10_HTML.jpg](img/346704_2_En_9_Fig10_HTML.jpg)

**图 9-10.** iOS 项目的文件夹结构

双击它以在 Xcode 中加载您的应用。

点击应用的 `General` 选项卡，添加图 9-11 所示的设置。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig11_HTML.jpg](img/346704_2_En_9_Fig11_HTML.jpg)

**图 9-11.** 项目的 Xcode General 选项卡设置

使用您之前创建的应用 ID 作为 `Bundle Identifier`。此标识符必须与开发者控制台中提及的保持一致，并且对于您创建的每个应用程序都是唯一的。它在 Apple 系统中本质上是您应用的唯一标识符。

接下来，让我们为示例应用添加一些应用图标和一个启动屏幕。保持启动屏幕简单即可，仅使用初始化 React Native 应用时自带的文本。但是，我们必须添加所有类型的图标，以便构建成功并提交给 Apple，用于 App Store 发布和通过 TestFlight 进行测试。

要向您的应用添加图标，请在 Xcode 中选择项目目录中的 `Images.xcassets` ➤ `AppIcon` 文件夹（图 9-12）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig12_HTML.jpg](img/346704_2_En_9_Fig12_HTML.jpg)

**图 9-12.** Xcode 中的图标图像集屏幕

此处显示的图标代表您应用在不同位置使用的同一个图标；简而言之，它们以各种尺寸代表您的应用图标。我们不会在这里讨论如何创建这些图标，因为那是设计师的专业领域。对于我们的工作，我们可以使用一些应用——我们建议为您的 Macintosh 下载 `Icon Set Creator`——来为 iOS 设备生成所有尺寸的图标（图 9-13）。有许多在线网站可以帮助您完成同样的任务。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig13_HTML.jpg](img/346704_2_En_9_Fig13_HTML.jpg)

**图 9-13.** 在 Mac 上创建图标集的应用

接下来，将您的图标拖放到 `AppIcon` 窗格中，如图 9-14 所示。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig14_HTML.jpg](img/346704_2_En_9_Fig14_HTML.jpg)

**图 9-14.** Xcode 中的图标图像集屏幕

完成此操作后，您将看到所有图标已自动设置好，您已准备好进行下一步，即设置您的启动屏幕。

选择 `LaunchScreen.xib` 来添加或修改您应用的启动屏幕。在我们的示例应用中，我们将保留相同的默认启动屏幕，因为它不会破坏我们的构建或阻止我们上传它。但是，对于打算发布到 App Store 的实际应用，最好有一个合适的启动屏幕。

接下来，让我们创建构建，这实际上是通过使用 `Archive` 命令来完成的。在创建构建之前，请选择 `Generic iOS Device` 作为目标，如图 9-15 所示。将此设置从模拟器更改为 `Generic iOS Device` 的原因是，如果不进行此更改，您的 `Archive` 命令将被禁用。在 Xcode 菜单栏上，选择 `Product` ➤ `Archive`，构建过程将开始。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig15_HTML.jpg](img/346704_2_En_9_Fig15_HTML.jpg)

**图 9-15.** Xcode 归档生成

构建成功后，您将获得如图 9-16 所示的窗口，其中列出了所有您的归档。如果由于某种原因此窗口未出现，即使在成功构建后，或者您误关闭了它，您可以重新打开它。这就是 Xcode Organizer。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig16_HTML.jpg](img/346704_2_En_9_Fig16_HTML.jpg)

**图 9-16.** Xcode Organizer

点击 `Distribute App`，系统会为您提供一些选项。选择 `iOS App Store`，经过几步操作后，您的 `ipa` 文件将准备好上传到 App Store Connect（图 9-17）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig17_HTML.jpg](img/346704_2_En_9_Fig17_HTML.jpg)

**图 9-17.** Xcode Organizer 详细信息屏幕

在点击 `Upload` 之前，您需要先在 App Store Connect 上创建应用程序。

前往 [`developer.apple.com/account`](https://developer.apple.com/account) 并选择 App Store Connect 图标，或访问 [`appstoreconnect.apple.com/`](https://appstoreconnect.apple.com/)。那里有几个选项。选择 `My Apps`，如图 9-18 所示。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig18_HTML.jpg](img/346704_2_En_9_Fig18_HTML.jpg)

**图 9-18.** App Store Connect 首页

在 `My Apps` 中，您将看到所有 iOS 应用程序。点击加号（`+`）按钮，选择 `New App` 来为我们的 React Native 应用程序创建新的 App Store 应用（图 9-19）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig19_HTML.jpg](img/346704_2_En_9_Fig19_HTML.jpg)

**图 9-19.** App Store Connect 创建新应用

选择后，将显示如图 9-20 所示的表单。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig20_HTML.jpg](img/346704_2_En_9_Fig20_HTML.jpg)

**图 9-20.** App Store Connect 创建新应用的表单

为您的应用填写适当的详细信息。您可以从下拉列表中选择合适的`Bundle ID`。必须添加一个`SKU`，它可以与`Bundle ID`不同。此`SKU`对 App Store 用户不可见。对于用户访问权限，如果您已经创建了任何特定的用户组，您可以选择它。如果没有，请选择`Full Access`，特别是如果这是您的第一个应用程序。

点击`Create`，您的空应用将在 App Store Connect 上创建。返回 Xcode，从我们上次停下的地方继续。点击`Upload`，您的应用程序构建将很快上传到 App Store Connect（图 9-21）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig21_HTML.jpg](img/346704_2_En_9_Fig21_HTML.jpg)

**图 9-21.** Organizer 成功屏幕

稍后您可以在 App Store Connect 上检查您的应用程序构建。从 App Store Connect，您可以将您的应用程序提交给 Apple 进行审核。在您的应用程序成功通过审核且没有问题或错误后，您的应用将在两到五天内上线 Apple App Store 供用户使用。

在为您最终用户发布应用程序之前，必须对其进行彻底测试。此过程称为 beta 测试，可以通过 TestFlight 实现。

### 生成 Android .apk（Android 应用程序包）

与 Apple 一样，Google 期望所有 Android 应用在安装到设备上用于测试或在 Google Play Store 发布之前，都使用证书进行签名。

要开始此过程，首先导航到您安装 Java Development Kit（JDK）的文件夹。对于 Macintosh，如果您不确定 JDK 安装在哪里，请在终端中键入以下命令：

```
$ /usr/libexec/java_home
```

这将打印出`jdk`文件夹的路径。导航到该目录并键入以下命令：

```
$ sudo keytool -genkey -v -keystore my-release-key.keystore -alias my-key-alias -keyalg RSA -keysize 2048 -validity 10000
```

执行此命令时，它会询问几个问题并要求为您的密钥设置密码。请记住此密码，因为稍后在为您的 React Native 应用程序应用这些设置时会用到它。

将`my-release-key.keystore`文件复制到 React Native 应用程序文件夹中的`android/app`目录下（图 9-22）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig22_HTML.jpg](img/346704_2_En_9_Fig22_HTML.jpg)

**图 9-22.** 应用的 Android 文件夹结构

> **注意**
>
> 务必确保您的密钥保持私密，切勿提交到项目目录中。

接下来，我们需要在两个文件中添加一些配置。首先打开`android/gradle.properties`并添加以下设置：

```env
MYAPP_RELEASE_STORE_FILE=my-release-key.keystore
MYAPP_RELEASE_KEY_ALIAS=my-key-alias
MYAPP_RELEASE_STORE_PASSWORD=∗∗∗∗∗
MYAPP_RELEASE_KEY_PASSWORD=∗∗∗∗∗
```

如前所述，请提供您在生成密钥时设置的密码。

接下来，打开`android/app/build.gradle`。在`signingConfigs` → `release`部分，添加以下`config`：

```gradle
signingConfigs {
    release {
        if (project.hasProperty('MYAPP_RELEASE_STORE_FILE')) {
            storeFile file(MYAPP_RELEASE_STORE_FILE)
            storePassword MYAPP_RELEASE_STORE_PASSWORD
            keyAlias MYAPP_RELEASE_KEY_ALIAS
            keyPassword MYAPP_RELEASE_KEY_PASSWORD
        }
    }
}
```

在同一文件的`buildTypes` → `release`部分，添加以下`config`：

```gradle
buildTypes {
    release {
        ...
        signingConfig signingConfigs.release
    }
}
```

最后，要生成 APK，请转到 React Native 应用程序中的`android`文件夹，并执行以下命令：

```shell
$ gradlew assembleRelease
```

这将生成 APK 构建文件，您可以在`android/app/build/outputs/apk/release/app-release.apk`找到它。此 APK 可以分发给用户并提交到 Google Play 商店。

## 使用 TestFlight 进行 Beta 测试

`TestFlight`是您在设置 Apple 开发者账户时附带的工具。它允许您邀请用户测试您的应用程序，为您提供反馈，并提供有价值的测试信息（如崩溃等）。每个构建版本的有效期为 90 天，您可以邀请最多 25 名内部测试人员（无需 App Store 审核）和最多 10,000 名外部测试人员（仅在 App Store 审核后适用）。

让我们也为我们的示例 React Native 应用程序设置 TestFlight。过程非常简单。在 App Store Connect 中，选择您的应用程序并点击 TestFlight 选项卡（图 9-23）。

![../images/346704_2_En_9_Chapter/346704_2_En_9_Fig23_HTML.jpg](img/346704_2_En_9_Fig23_HTML.jpg)

**图 9-23** App Store Connect TestFlight 选项卡

您将看到最近上传的构建版本可用。它会提示缺少合规信息。在“App Information”下，从菜单窗格中选择“Test Information”。再次点击“Missing Compliance”消息，然后点击“Start Internal Testing”。您可以邀请最多 25 名用户参与内部测试。要添加用户，请返回 App Store Connect 主屏幕，选择“Users and Access”。从那里，您可以添加测试用户，并在需要时将它们分组。

您的测试人员需要从 Apple App Store 安装 TestFlight 应用程序才能访问构建版本，该构建版本将单独安装在您的 iOS 设备上。

TestFlight 是一个不错的选择，但仅限于 iOS 设备测试。除了 TestFlight，我们还推荐 TestFairy 和 HockeyApp 作为替代方案，它们可以同时用于 iOS 和 Android。TestFairy 是付费工具，而 HockeyApp 完全免费（在撰写本文时）。

## 总结

在本章中，我们终于到达了移动应用开发周期的终点：创建可供用户测试并提交到 Apple App Store 或 Google Play Store 的构建版本。您学习了两个系统的签名流程：Apple 的签名流程有特定步骤，而 Google Android 的流程相对较快。但两者都旨在防止用户权限和设备被滥用。您还了解了使用 TestFlight 进行 Beta 测试以及其他一些流行选项。