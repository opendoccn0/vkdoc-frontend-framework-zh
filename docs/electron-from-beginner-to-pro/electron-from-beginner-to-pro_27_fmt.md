# 我们建议创建一个测试应用程序，通过它来熟悉整个设置流程，并探索不同参数可能带来的差异。从简单的应用入手，你可以先忽略实际应用中可能存在的额外需求。

如果你对 `Electron Builder` 还不熟悉，它支持以下功能：

*   为 macOS、Windows 和 Linux 构建和打包你的 Electron 应用。
*   支持应用的代码签名。
*   生成支持自动更新的应用。

## 安装 Electron Builder

要安装 `Electron Builder`，只需运行：

```
npm install electron-builder  --save-dev
```

安装好这个包之后，我们就可以开始修改 `package.json` 文件和目录结构，使其支持使用 `Electron Builder`。我们先从简单的部分——目录结构——开始。

### 调整构建目录

`Electron Builder` 会在名为 `build` 的目录中查找各种构建资源。如果你已经有同名的目录，则需要调整现有的构建流程。`Electron Builder` 对目录结构和资源命名的要求比较严格。

另一个需要创建的目录是 `dist` 目录。这个目录将用作运行 `electron-builder` 命令后输出结果的位置。

最后，再创建一个名为 `app` 的目录。虽然不是强制要求，但我们建议将你的实际应用程序单独存放在名为 `app` 的目录中。将 `index.html`、`main.js` 和 `renderer.js` 文件移动到这个新目录中，如图 15-1 所示。

![A437153_1_En_15_Fig1_HTML.jpg](img/A437153_1_En_15_Fig1_HTML.jpg)

*图 15-1. 修改后的目录结构*

### 更新 `package.json` 文件

`Electron Builder` 通过在 `package.json` 文件中设置属性并执行 `npm` 脚本来控制。现在，我们来添加将要用于执行构建的脚本。在 `scripts` 对象中，我们将添加 `dist` 脚本。这个脚本会为我们执行 `build` 命令。在这里，我们可以定义目标平台和架构（见下表）：

| 构建平台 | 描述 |
|---|---|
| `--mac, -m, -o, --macos` | 为 macOS 构建 |
| `--win, -w, --windows` | 为 Windows 构建 |
| `--linux, -l` | 为 Linux 构建 |
| 构建架构 | 描述 |
|---|---|
| `--x64` | 为 x64 构建 |
| `--ia32` | 为 ia32 构建 |

因此，要为所有三个平台和架构进行构建，我们的脚本将如下所示：

```json
"scripts": {
  "start": "electron .",
  "dist": "build -mwl --x64 --ia32"
}
```

在继续定义其他构建参数之前，我们可能需要进行一些额外的安装。如果你在 Mac 上开发，可以为 Windows 和 Linux 进行构建。遗憾的是，反之则不然。

#### 在 macOS 上构建 Windows 应用

要在 macOS 电脑上创建 Windows 可执行文件，你需要安装以下两个包：`Wine` 和 `Mono`。如果你不熟悉这些包，`Wine` 是 Unix 系统上一个免费的 Windows 实现，而 `Mono` 是微软 .NET Framework 的一个开源实现。我们将使用另一个软件包管理器 `Homebrew` 来安装它们。别担心，你的 Mac 上应该已经安装了 `Homebrew`。在命令行中输入：

```
brew install wine --without-x11
brew install mono
```

安装这两个包可能需要几分钟时间。安装完成后，你就可以构建兼容 Windows 的 Electron 应用了。

#### 在 macOS 上构建 Linux 应用

要在 macOS 上为 Linux 构建 Electron 应用，请安装这两个包：

```
brew install gnu-tar graphicsmagick xz
brew install rpm
```

完成这些安装后，我们可以转向为各个平台定义实际的构建参数。

### 配置选项

在 `package.json` 文件中，我们将添加 `build` 配置选项。这是一个最小化的脚本示例：

```json
"build": {
  "appId": "com.your-company.electron-app-name",
  "copyright": "Copyright © 2017 YOUR-NAME",
  "productName": "My Electron App",
  "electronVersion": "1.4.1",
  "mac": {
    "category": "public.app-category.developer-tools"
  },
  "win": {
    "target": [
      "nsis"
    ]
  },
  "linux": {
    "target": [
      "AppImage",
      "deb"
    ]
  }
}
```

我们来详细看看每个参数。

#### `appId`

这是应用的反向域名表示法标识符。在 macOS 上用作 `CFBundleIdentifier`，在 Windows 上用作 `Application User Model ID`。如果未提供，`electron-builder` 将默认为 `com.electron.${name}`。这作为应用程序的唯一 ID。

#### `copyright`

显示在应用程序信息窗口中的版权信息。如果未提供，则默认为 `Copyright © year author`。

#### `productName`

与 `name` 属性不同，此值可以包含空格和其他特殊字符。这将是应用的显示名称。如果未提供，则使用 `name` 的值。

#### `electronVersion`

如果你想指定打包所使用的 Electron 确切版本，请设置此值。建议你定义此值；否则，可能会使用比你开发时所用的版本更新的 Electron 版本来打包应用。

#### `mac`

我们将在此处设置 macOS 特定的选项。本章稍后将探讨更多选项。在此示例中，我们定义了应用程序的分类方式。有关有效条目的完整列表，请参阅 Apple 文档：[`developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/LaunchServicesKeys.html#//apple_ref/doc/uid/TP40009250-SW8`](https://developer.apple.com/library/ios/documentation/General/Reference/InfoPlistKeyReference/Articles/LaunchServicesKeys.html#//apple_ref/doc/uid/TP40009250-SW8)。

#### `windows`

我们将在此处设置 Windows 特定的选项。本章稍后将探讨更多选项。在此示例中，我们将目标构建定义为 NSIS（Nullsoft 脚本化安装系统）格式。

#### `linux`

我们将在此处设置 Linux 特定的选项。本章稍后将探讨更多选项。在此示例中，我们将目标构建定义为 `AppImage` 和 `deb` 格式。

由于我们已经将应用的入口点移动了，需要调整 `main` 属性的值：

```json
"main": "./app/main.js"
```

### 测试我们的首次构建

保存 `package.json` 文件后，在命令行中运行 `npm run dist`。你将在终端中看到如图 15-2 所示的输出：

![A437153_1_En_15_Fig2_HTML.jpg](img/A437153_1_En_15_Fig2_HTML.jpg)

*图 15-2. 初始构建输出*

然后，打开 `dist` 目录，你将看到构建过程产生的各种输出，如图 15-3 所示。

![A437153_1_En_15_Fig3_HTML.jpg](img/A437153_1_En_15_Fig3_HTML.jpg)

*图 15-3. dist 文件夹内容*

由于尚未安装各个平台的 Electron 二进制文件，`electron-builder` 会自动下载它们。一旦它们被下载到 `dist` 目录，除非你删除这些文件，否则后续的构建将无需再执行此任务。现在，尝试在你对应的平台上测试打包好的示例应用。

对于 macOS 用户，双击 `Electron Builder-1.0.0.dmg`。这将显示默认的应用安装窗口（见图 15-4）。将我们新的 Electron Builder 应用复制到 `Applications` 文件夹中。

![A437153_1_En_15_Fig4_HTML.jpg](img/A437153_1_En_15_Fig4_HTML.jpg)

*图 15-4. 默认的 OSX 安装程序窗口*

如果启动它，你将看到与本书中一直使用的相同应用。

对于 Windows 用户，双击 `Electron Builder Setup 1.0.0.exe` 文件来安装 Electron Builder 应用。

对于 Linux 用户，根据你的系统使用 `.deb` 或 `.AppImage` 文件。