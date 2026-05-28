# 初始测试构建完成后，我们接着来优化实际应用程序的细节。

## 配置应用图标

正如你在构建过程中所见，系统提示“未设置应用图标，将使用默认的 Electron 图标。”现在我们来解决这个问题。默认情况下，`electron builder` 会在构建目录中查找这些资源。macOS 应用图标需要由我们提供的 `icon.icns` 文件生成。该文件包含六个不同尺寸的图标：

* 16px
* 32px
* 128px
* 256px (OS X 10.5+)
* 512px (OS X 10.5+)
* 1024px (OS X 10.7+)

你可以使用一些在线图标生成器，例如 [`https://iconverticons.com/online/`](https://iconverticons.com/online/)。

对于 Windows 应用，我们需要包含一个 `icon.ico` 文件。该文件只需包含一个 256x256 像素的图标即可。

Linux 图标集将基于 macOS 的 `icon.icns` 文件自动生成。

## 配置 macOS DMG

开发人员通常会为 macOS 安装窗口提供自定义背景图片。这可以通过提供自定义背景图片来实现。图 15-5 展示了这种自定义的示例。

![A437153_1_En_15_Fig5_HTML.jpg](img/A437153_1_En_15_Fig5_HTML.jpg)

图 15-5. 使用自定义背景图片的 ConfiGAP 安装窗口

`Electron Builder` 可以使用名为 `background.png` 或 `background.tif` 的文件。此图片的默认尺寸为 540x380。你可以将背景尺寸更改为其他值；但是，你需要调整应用图标和“应用程序”文件夹别名图标的位置。为此，你需要使用 `contents` 属性。该数组应包含每个元素的 `x` 和 `y` 坐标位置，以及“应用程序”别名和应用程序本身。

你可以进行的另一项调整是通过设置 `icon-size` 来更改安装程序窗口中显示的图标大小。作为参考，默认大小为 80 像素。

我们还可以更改用户双击 dmg 文件时创建的虚拟驱动器。其名称和图标可分别通过 `title` 和 `icon` 属性进行设置。

以下是 ConfiGAP dmg 的 dmg 属性配置：

```json
"dmg": {
  "title": "ConfiGAP 安装程序",
  "background": "./build/background.png",
  "icon": "./build/installer.icns",
  "iconSize": 128,
  "contents": [
    {
      "x": 388,
      "y": 160,
      "type": "link",
      "path": "/Applications"
    },
    {
      "x": 128,
      "y": 160,
      "type": "file",
      "path": ""
    }
  ]
}
```

如果你不想提供图片，也可以通过 `backgroundColor` 属性设置背景颜色。

## 配置 Windows 安装程序

Windows 安装程序也可以进行自定义，以获得更好的用户体验。Windows 安装程序有两种风格，Electron Builder 文档中将其称为“一键式”（见图 15-6）或“无聊”安装程序。所有这些选项都通过 `nsis` 属性对象来定义。对于这两种类型的安装程序，有几个属性是你需要定义的：

![A437153_1_En_15_Fig6_HTML.jpg](img/A437153_1_En_15_Fig6_HTML.jpg)

图 15-6. 一键安装程序对话框

* `installerIcon` - 这是安装对话框中显示的图标。默认文件名为 `installerIcon.ico`。
* `installerHeaderIcon` - 这是最终安装程序构建后将使用的图标。默认情况下，它将使用 `build/installerHeaderIcon.ico` 或应用图标。此选项仅用于一键式安装程序。
* `artifactName` - 这是安装程序文件本身的名称。默认情况下，它将为 `${productName} Setup ${version}.exe`。

如果你想要使用“无聊”安装程序，请将 `oneClick` 属性设置为 `false`。在使用这种风格的安装程序时，你还需要配置以下几个其他属性：

* `installerHeader` - 这是显示在安装屏幕右上角的 150x57 bmp 图片（见图 15-7）。

![A437153_1_En_15_Fig7_HTML.jpg](img/A437153_1_En_15_Fig7_HTML.jpg)

图 15-7. 安装程序窗口中标题图片的位置

* `installerSidebar` - 这是显示在安装完成屏幕左侧的 164x314 bmp 图片（见图 15-8）。

![A437153_1_En_15_Fig8_HTML.jpg](img/A437153_1_En_15_Fig8_HTML.jpg)

图 15-8. 安装程序窗口中侧边栏图片的位置

* `uninstallerSidebar` - 这是显示在卸载开始屏幕左侧的 164x314 bmp 图片（见图 15-9）。

![A437153_1_En_15_Fig9_HTML.jpg](img/A437153_1_En_15_Fig9_HTML.jpg)

图 15-9. 卸载程序窗口中侧边栏图片的位置

这是一个一键式安装程序的示例：

```json
"nsis" : {
  "oneClick": true,
  "artifactName": "Electron Builder Setup.exe",
  "installerIcon": "./build/installerIcon.ico",
  "installerHeaderIcon": "./build/installerHeaderIcon.ico"
}
```

以及一个“无聊”安装程序的示例：

```json
"nsis": {
  "oneClick": false,
  "artifactName": "Electron Builder Setup.exe",
  "installerIcon": "./build/installerIcon.ico",
  "installerHeader": "./build/installerHeader.bmp",
  "installerSidebar": "./build/installerSidebar.bmp",
  "uninstallerSidebar": "./build/uninstallerSidebar.bmp"
}
```

对于任何基于 NSIS 的安装程序，你还可以定义其他几个属性。要了解更多信息，请访问 [`https://github.com/electron-userland/electron-builder/wiki/Options#NsisOptions`](https://github.com/electron-userland/electron-builder/wiki/Options#NsisOptions)。

## 总结

本章我们讨论了为了打包和构建可发布的 Electron 应用程序，你需要在 `package.json` 文件中包含的主要元素。我们还研究了创建专业外观安装程序所需的一些辅助资源。我们鼓励你花时间查看此解决方案提供的所有其他选项。请访问 [`https://github.com/electron-userland/electron-builder/wiki/Options`](https://github.com/electron-userland/electron-builder/wiki/Options) 获取更多信息。在构建独立的 Electron 应用程序时，还有很多其他参数可以设置。

在下一章中，我们将探讨如何支持应用程序的自动更新。