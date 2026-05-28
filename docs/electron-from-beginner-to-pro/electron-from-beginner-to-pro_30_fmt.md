# macOS 自动更新功能

macOS 上的自动更新功能基于`Squirrel.Mac`构建。因此，我们需要在客户端做一些基础工作来支持此功能。首先，我们需要在`main.js`文件中引入自动更新模块：

```javascript
const autoUpdater = electron.autoUpdater
```

该模块广播四个事件：

- `checking-for-update`
- `update-available`
- `update-not-available`
- `error`

利用这些事件，我们可以管理自动更新的生命周期。让我们将它们添加到应用中：

```javascript
autoUpdater.addListener("update-available", function(event) {
console.log('Update Available')
})
autoUpdater.addListener("update-downloaded", function(event, releaseNotes, releaseName, releaseDate, updateURL) {
console.log("Update Downloaded")
console.log('releaseNotes', releaseNotes)
console.log('releaseNotes', releaseName)
console.log('releaseNotes', releaseDate)
console.log('releaseNotes', updateURL)
})
autoUpdater.addListener("error", function(error) {
console.log(Error, error)
})
autoUpdater.addListener("checking-for-update", function(event) {
console.log('releaseNotes', 'Checking for Update')
})
autoUpdater.addListener("update-not-available", function(event) {
console.log('releaseNotes', 'Update Not Available')
})
```

我们可以使用这些事件向用户提供自动更新过程的状态反馈。接下来，我们需要配置 Electron 应用检查新版本的地址。

`Squirrel.Mac` 将向远程 URL 发送请求并处理响应。如果服务器返回 HTTP 状态码 204，自动更新程序将认定没有可用更新。如果服务器返回 HTTP 状态码 200，则表示有可用更新，并会返回一段 JSON 数据。以下是示例响应：

```json
{
"url": "http://mycompany.com/myapp/releases/myrelease",
"name": "My Release Name",
"notes": "These are some release notes",
"pub_date": "2017-03-18T12:29:53+01:00"
}
```

此 JSON 响应至少需要包含更新的 URL。其他属性为可选。自动更新程序将使用此 URL 值自动下载更新。

要设置自动更新程序检查的 URL，我们使用`setFeedURL`方法。设置完成后，我们可以调用`checkForUpdates`方法执行实际的检查。以下示例代码将获取应用的当前版本，然后调用我们的自定义端点执行自动更新检查：

```javascript
let appVersion = app.getVersion()
let updateUrl = 'https://apress-electron-manager.herokuapp.com/updates/latest?v=' + appVersion
Then within the createWindow function, add this snippet of code:
if (process.platform === 'darwin') {
autoUpdater.setFeedURL(updateUrl)
autoUpdater.checkForUpdates()
}
```

## 用户反馈

让我们更新那些事件处理器，向用户提供自动更新过程的一些反馈。这些对话框应该会让你想起之前关于对话框的章节。

```javascript
const dialog = electron.dialog
autoUpdater.addListener("update-available", function (event) {
console.log('Update Available')
dialog.showMessageBox({
type: "info",
title: "Update Available",
message: 'There is an update available.' + appVersion,
buttons: ["Update", "Skip"]
}, function (index) {
console.log(index)
})
})
autoUpdater.addListener("update-downloaded", function (event, releaseNotes, releaseName, releaseDate, updateURL) {
console.log('releaseNotes', "Update Downloaded")
console.log('releaseNotes', releaseNotes)
console.log('releaseNotes', releaseName)
console.log('releaseNotes', releaseDate)
console.log('releaseNotes', updateURL)
dialog.showMessageBox({
type: "info",
title: "Update Downloaded",
message: "Update has downloaded",
detail: releaseNotes,
buttons: ["Install", "Skip"]
}, function (index) {
if (index === 0) {
autoUpdater.quitAndInstall()
}
autoUpdater.quitAndInstall()
})
})
autoUpdater.addListener("error", function (error) {
console.log('Error')
console.log(error)
dialog.showMessageBox({
type: "warning",
title: "Update Error",
message: 'An error occurred. ' + error,
buttons: ["OK"]
})
})
autoUpdater.addListener("checking-for-update", function (event) {
console.log('releaseNotes', 'Checking for Update')
})
autoUpdater.addListener("update-not-available", function (event) {
console.log('releaseNotes', 'Update Not Available')
dialog.showMessageBox({
type: "warning",
title: "No Updates",
message: 'No update available at this time.',
buttons: ["OK"]
})
})
```

你可能需要根据实际情况调整这些代码以获得更好的用户体验。

## 自动更新服务器选项

有几种预构建的解决方案可供使用。自动更新模块的文档列出了以下选项：

- **nuts**：一个智能的发布服务器，使用 GitHub 作为后端，支持 Squirrel（Mac 和 Windows）的自动更新。[`https://github.com/GitbookIO/nuts`](https://github.com/GitbookIO/nuts)
- **electron-release-server**：一个功能完备、自托管的 Electron 应用发布服务器，兼容自动更新程序。[`https://github.com/ArekSredzki/electron-release-server`](https://github.com/ArekSredzki/electron-release-server)

- `squirrel-updates-server`：一个简单的 Node.js 服务器，适用于 Squirrel.Mac 和 Squirrel.Windows，使用 GitHub 发布。[`https://github.com/Aluxian/squirrel-updates-server`](https://github.com/Aluxian/squirrel-updates-server)
- `squirrel-release-server`：一个简单的 PHP 应用，适用于 Squirrel.Windows，从文件夹读取更新，支持增量更新。[`https://github.com/Arcath/squirrel-release-server`](https://github.com/Arcath/squirrel-release-server)

不过，服务器端代码并不复杂，因此让我们使用 `Heroku` 搭建我们自己的服务器。这是完全可选的；如果你对服务器操作比较熟悉，可以跳过本节直接阅读下一部分。

## 设置 Heroku

`Heroku` 是一个平台即服务（PaaS），使开发者能够完全在云端构建、运行和操作应用。它提供免费开发选项，因此我们可以在无需支付服务器费用的情况下测试自动更新引擎。

如果你没有 `Heroku` 账户，请前往[`https://signup.heroku.com/login`](https://signup.heroku.com/login) 创建一个。选择 `Node.js` 作为主要开发语言。

完成注册流程后，你将能够创建一个新的 `Heroku` 应用。为你的应用指定自定义名称，然后选择你希望应用运行的区域。

`Heroku` 提供多种部署方式：`Heroku CLI`、`GitHub` 或 `Dropbox`。请随意使用你最熟悉的方式。现在，让我们编写支持自动更新服务器的代码。

## 自动更新服务器

我们正在做的，是在 `Heroku` 上运行一个简单的 `Express` 服务器，该服务器将应用版本号作为参数。我们的服务器会检查这个值，并返回适当的响应。你当然可以运行自己的服务器，但与其承担服务器管理的职责，不如使用像 `Heroku` 这样的服务来解决这个问题。以下是驱动我们服务器的完整 `app.js` 文件：

```
'use strict'
const fs = require('fs')
const express = require('express')
const path = require('path')
const app = express()
app.get('/updates/latest', function (req, res) {
const latest = getLatestRelease()
const clientVersion = req.query.v
if (clientVersion === latest) {
res.status(204).end()
} else {
let baseURL = getBaseUrl()
let updateURL = baseURL + '/releases/darwin/' + latest + '/electron.zip'
res.json({
url: updateURL,
name: "My Release Name",
notes: "These are some release notes",
pub_date: "2017-04-18T12:29:53+01:00"
})
}
})
let getLatestRelease = () => {
const dir = __dirname + '/releases/darwin'
const versionsDesc = fs.readdirSync(dir).filter((file) => {
const filePath = path.join(dir, file)
return fs.statSync(filePath).isDirectory()
}).reverse()
return versionsDesc[0];
}
let getBaseUrl = () => {
if (process.env.NODE_ENV === 'development') {
return 'http://localhost:3000'
} else {
return 'http://your-company.com'
}
}
app.listen(process.env.PORT || 3000, () => {
console.log(`Express server listening on port ${process.env.PORT || 3000}`)
});
```

这段代码中仅有几点需要你注意。首先，服务器通过遍历 `/releases/darwin/` 目录来解析应用的最新版本。在 `darwin` 目录中，你会有多个子目录，每个版本对应一个。由于这是我们的第一个版本，我们有一个名为 `1.0.0` 的目录。为了让 `Git` 仓库存储一个目录，该目录内必须包含一个文件。这个文件可以是 `.gitkeep` 文件，或者只是一个占位文件。否则，我们的版本目录结构将不会被捕获，因而也就无法传输到 `Heroku` 服务器。当我们为应用发布新版本时，需要更新这个目录结构以反映新版本。

关于此代码块的另一注意事项是，`JSON` 中返回的 `url` 指向了实际更新文件的存储位置。它可以存放在传统的服务器上，或者托管在 `S3` 或 `GitHub` 上。具体选择由你决定。你需要修改 `getBaseUrl` 函数以指向基础 `url`，以及修改 `updateURL` 的路径。此代码示例展示了一种自行托管的解决方案。

完成代码更新，将其指向你将托管更新的位置后，将此服务器代码部署到你的 `Heroku` 账户。

## 测试自动更新

将服务器代码部署到 `Heroku` 后，我们在浏览器中测试一下。只需访问 `https://<你的应用名称>.herokuapp.com/updates/latest?v=1.0.0`，你应该会在窗口中看到以下内容：

```
{"url":"http://your-company.com/releases/darwin/1.0.0/electron.zip","name":"My Release Name","notes":"These are some release notes","pub_date":"2017-04-18T12:29:53+01:00"}
```

这表明我们的服务器正在运行并正常响应。现在我们可以回到 `Electron` 代码中，完成所需的修改。

## 为应用签名

要使自动更新功能正常运行，我们的 `Electron` 应用需要被签名。否则，自动更新机制将无法工作。对于自行分发的应用和测试，我们可以使用位于 `/Applications/Utilities` 目录下的 `钥匙串访问` 工具来生成自己的证书。

创建新证书：

`钥匙串访问` ➤ `证书助理` ➤ `创建证书…`

为你的证书命名，并将 `证书类型` 选择为 `代码签名`。接下来，我们需要设置信任级别。为此，在面板中找到新创建的证书，双击打开它。然后将 `使用此证书时` 更改为 `始终信任`。这将使我们的 `Electron` 应用能够被正确签名。

我们需要先设置`CSC_NAME`环境变量，以便在构建应用程序时进行签名。在终端中，进入应用程序的当前目录，运行：

```
export CSC_NAME="Certificate Name"
```

现在，当我们构建应用程序时，它将被签名，并且自动更新功能将生效。

如果你计划通过 `macOS` 商店分发，则需要从 `Apple` 获取签名证书。有关此过程的更多信息，请参阅：[`https://github.com/electron/electron/blob/master/docs/tutorial/mac-app-store-submission-guide.md`](https://github.com/electron/electron/blob/master/docs/tutorial/mac-app-store-submission-guide.md)

## 构建应用程序 - macOS

更新服务器已经就位并运行，签名证书也已生成并安装，现在我们可以构建应用程序的第一个版本。在`main.js`文件中，你需要先更新`updateURL`变量以指向你的 `Heroku` 服务器。为了减少构建时间，我们只针对 `macOS` 进行构建。将`package.json`文件中的`dist`脚本调整为：

```
"dist": "build -m"
```

现在，让我们构建应用程序。

```
npm run dist
```

片刻之后，我们将获得`.dmg`文件、`.app`文件以及应用程序的`.zip`文件。继续运行该应用程序。启动后，自动更新模块将 ping 我们的服务器。由于我们只有 `1.0.0` 版本的应用程序，服务器将返回没有更新的信息（图 16-1）。

![A437153_1_En_16_Fig1_HTML.jpg](img/A437153_1_En_16_Fig1_HTML.jpg)

图 16-1. 应用程序告知用户没有可用更新

## 生成更新

要生成更新，我们需要做三件事。首先，使用新的版本号构建一个新版本的应用程序。为此，我们只需更改`package.json`文件中的版本号：

```
"version": "1.0.1"
```

然后，重新构建应用程序。尽管我们没有做任何代码更改，但应用程序仍会以 1.0.1 版本响应。

其次，我们需要将新构建的应用程序上传到存储位置。

第三，我们需要更新 Heroku 服务器，使其根据正确的版本号正确响应。只需复制`1.0.0`目录并将其重命名为新版本号，然后将新结构上传到 Heroku，并重新启动服务器。

完成所有三个步骤后，运行应用程序。片刻之后，应用程序应通知您有可用更新（图 16-2）。

![A437153_1_En_16_Fig2_HTML.jpg](img/A437153_1_En_16_Fig2_HTML.jpg)

图 16-2. 自动更新模块已检测到更新

点击“更新”按钮以更新应用程序（图 16-3）。

![A437153_1_En_16_Fig3_HTML.jpg](img/A437153_1_En_16_Fig3_HTML.jpg)

图 16-3. 自动更新模块已下载更新并准备应用

应用程序将自动退出并重新启动。至此，我们为 macOS Electron 应用程序构建了一个可用的自动更新系统。

## 自动更新 Windows 应用程序

Windows 的自动更新模块也基于 Squirrel，但其管理更新的方式不同。与 Mac 需要自定义服务器响应不同，Windows 上的自动更新依赖于增量包和特殊的`RELEASES`文件。我们将展示如何正确创建这些文件，以便在 Windows 上实现自动更新。

除了安装 Electron Builder 之外，我们还需要安装另一个 Node 模块，`electron-builder-squirrel-windows`：

```
npm install electron-builder-squirrel-windows --save-dev
```

这是供 Electron Builder 使用的插件模块。

在上一章中，我们使用 NSIS 格式构建了 Electron 应用程序。

> **注意**
>
> 如果需要针对 x32 位 Windows 平台，请继续使用 NSIS 分发格式。如果针对 x64 位 Windows 平台，则可以毫无问题地使用 Squirrel 分发格式。

现在，我们希望 Electron Builder 使用 Squirrel 作为目标。在`package.json`中，将：

```
"win": {
"target": [
"nsis"
],
```

替换为：

```
"win": {
"target": [
"squirrel"
],
```

你可能还想临时更改构建标志，以仅生成 Windows 构建。这将在你学习该过程时节省一些时间。为此，将`dist`脚本设置为：

```
"dist": "build -w --x64"
```

现在，当我们在终端中执行`npm run dist`时，Electron Builder 将为我们生成三个文件：

*   `Electron Demo Setup 1.0.1.exe`

*   `autoupdatedemo-1.0.1-full.nupkg`

*   `RELEASES`

第一个文件是你可以分发的安装程序。它包含 Squirrel 运行时和你的应用程序。第二个文件是存储在特殊二进制文件中的应用程序源代码。随着我们生成应用程序的新版本，Squirrel 将引用`.nupkg`文件来创建增量包。我们稍后将讨论这一点。最后一个文件是一个文本文件，其中包含所有应用程序版本的列表，以及校验和与`*.nupkg`文件的文件名。

> **注意**
>
> 这个构建过程可以在 macOS 上完成，前提是你已安装 Wine。有关如何安装的更多信息，请参阅此指南：[`https://www.davidbaumgold.com/tutorials/wine-mac/`](https://www.davidbaumgold.com/tutorials/wine-mac/)，以及上一章。

要针对 Squirrel 构建，我们需要在`package.json`文件的`build`对象中添加一个新的属性`squirrelWindows`：

```
"build": {
"appId": "com.ajsoftware.electronapp",
"copyright": "Copyright © 2017 Chris Griffith",
"productName": "Electron Demo",
"electronVersion": "1.4.1",
"win": {
"target": [
"squirrel"
]
},
"squirrelWindows": {
}
}
```

在生成第一个应用程序版本之前，我们需要定义几个属性。第一个是应用程序图标。与上一章一样，我们可以将`icon`属性设置为一个`.ico`文件。

```
"win": {
"target": [
"squirrel"
],
"icon": "./build/icon.ico"
}
```

### 签名 Windows 应用程序

与构建 macOS 自动更新应用程序一样，Windows 应用程序也必须签名。否则，防病毒/恶意软件扫描程序可能会标记你的应用程序，或者 Windows SmartScreen 可能需要特殊操作才能运行它。我们认为这不是你期望的用户体验。有多种第三方证书供应商可以向你颁发证书，允许你对应用程序进行正式签名。不幸的是，这些选项并非免费。幸运的是，有一种方法可以生成自己的证书用于开发和测试目的。如果你打算公开发布应用程序，你将需要正式签名。

要生成自己的`.pfx`文件（Electron Builder 使用它来签名你的应用程序），你需要使用 OpenSSL。什么是 OpenSSL？来自其网站：

> OpenSSL 是一个开源项目，为传输层安全（TLS）和安全套接层（SSL）协议提供强大、商业级且功能齐全的工具包。

如果你在 macOS 计算机上构建应用程序，则 OpenSSL 已安装。如果你在 Windows 计算机上构建 Electron 应用程序，则需要从[`https://wiki.openssl.org/index.php/Binaries`](https://wiki.openssl.org/index.php/Binaries)下载安装程序。

要生成我们的`*.pfx`文件，我们首先需要生成一个私钥和证书。OpenSSL 允许我们完成所有三个步骤。安装 OpenSSL 后，启动终端，首先生成我们的私钥：

```
openssl genrsa -aes128 -out privateKey.key 2048
```

系统将提示你输入密钥的密码。输入你能记住的密码，并将其存储在安全的地方。此信息无法恢复。

接下来，我们可以使用该密钥生成我们的证书：

```
openssl req -new -x509 -days 365 -key privateKey.key -out certificate.crt
```

它会提示您输入刚才为密钥文件创建的密码短语。然后它会询问一系列问题，用于标识证书。以下是这些问题的一个示例。

您将被要求输入将包含在证书请求中的信息。

```
What you are about to enter is what is called a Distinguished Name or a DN.
There are quite a few fields but you can leave some blank
For some fields there will be a default value,
If you enter '.', the field will be left blank.

Country Name (2 letter code) [AU]:YORU COUNTRY
State or Province Name (full name) [Some-State]:YOUR STATE
Locality Name (eg, city) []:YOUR CITY
Organization Name (eg, company) [Internet Widgits Pty Ltd]:YOUR COMPANY
Organizational Unit Name (eg, section) []:YOUR UNIT
Common Name (e.g. server FQDN or YOUR name) []:YOUR NAME
Email Address []:your-name@somewhere.com
```

现在，生成了我们的私钥和证书后，我们可以使用以下命令将它们合并成一个`.pfx`文件：

# 生成证书

```
openssl pkcs12 -export -out certificate.pfx -inkey privateKey.key -in certificate.crt
```

您将再次被提示输入私钥的密码短语。然后，系统会要求您输入用于解锁`.pfx`文件的密码。请安全地保存所有三个文件，因为它们是唯一生成的。

# 配置Windows签名

创建了`.pfx`文件后，我们可以修改`package.json`以启用对Windows应用程序的签名。我们将`*.pfx`文件放在通用开发目录中的`cert`目录下。将`certificateFile`设置为`*.pfx`文件的路径，并将`certificatePassword`设置为导出密码。

```json
"win": {
  "target": [
    "squirrel"
  ],
  "certificateFile": "./certificate.pfx",
  "certificatePassword": "your-password",
  "icon": "./build/icon.ico"
},
```

## 自定义Squirrel安装程序

与NSIS安装程序不同，使用Squirrel安装程序实际上只有很少的配置项。我们可以设置的第一项是生成的`setup.exe`文件的图标。通常，这会与您的应用程序图标相同。但与应用程序图标不同的是，这个文件的位置必须远程托管。我们通常将其存放在存放Windows更新的同一个目录中。

```json
"squirrelWindows": {
  "iconUrl": "http://your-company.com/releases/win/icon.ico",
}
```

### 自定义加载动画

接下来，我们可以修改Squirrel在静默安装应用程序时显示的加载动画。默认图像看起来像图16-4，尽管是动画的。

![A437153_1_En_16_Fig4_HTML.jpg](img/A437153_1_En_16_Fig4_HTML.jpg)

图16-4. 默认的Squirrel加载GIF

您可以轻松地替换为自己的GIF文件。只需将`loadingGif`设置为一个文件即可。此图像不必是动画。

```json
"squirrelWindows": {
  "iconUrl": "http://your-company.com/releases/win/icon.ico",
  "loadingGif": "./build/loader.gif"
}
```

### 配置应用目录

下一个调整项比较微妙。当Squirrel安装您的应用程序时，它会将其放置在`AppData`目录中。它将根据您的`app ID`或`name`属性创建一个新目录。当Squirrel创建用于安装应用程序的文件夹时，默认会使用您的`app ID`。但是，由于您的`app ID`很可能遵循`com.company-name.app-name`的模式，Windows会将目录名截断为仅`com`。因此，我们建议改用您的`name`属性。为此，请添加`useAppIdAsId`并将其设置为`false`。

```json
"squirrelWindows": {
  "iconUrl": "http://your-company.com/releases/win/icon.ico",
  "loadingGif": "./build/loader.gif",
  "useAppIdAsId": false
}
```

## 支持自动更新

现在，这将使我们能够构建Windows应用程序，但我们还需要对`main.js`文件进行一些额外的修改，以支持使用Squirrel进行自动更新。首先，我们需要设置一个新的`updateURL`来检查更新。以下是新的代码块。

```javascript
if (process.platform === 'darwin') {
  autoUpdater.setFeedURL(updateUrl)
  autoUpdater.checkForUpdates()
} else {
  updateUrl = "http://your-company.com/releases/win/"
  autoUpdater.setFeedURL(updateUrl)
  autoUpdater.checkForUpdates()
}
```

由于我们的应用程序现在依赖于Squirrel进行自身管理，我们需要在应用程序创建窗口之前妥善处理这些事件。这些事件围绕可能发生的各种安装或卸载步骤。以下是应添加到`main.js`文件中的完整代码示例，用于处理每个Squirrel事件：

```javascript
if (handleSquirrelEvent()) {
  // squirrel event handled and app will exit in 1000ms, so don't do anything else
  return
}
function handleSquirrelEvent() {
  if (process.argv.length === 1) {
    return false
  }
  const ChildProcess = require('child_process')
  const path = require('path')
  const appFolder = path.resolve(process.execPath, '..')
  const rootAtomFolder = path.resolve(appFolder, '..')
  const updateDotExe = path.resolve(path.join(rootAtomFolder, 'Update.exe'))
  const exeName = path.basename(process.execPath)
  const spawn = function (command, args) {
    let spawnedProcess, error
    try {
      spawnedProcess = ChildProcess.spawn(command, args, { detached: true })
    } catch (error) { }
    return spawnedProcess
  }
  const spawnUpdate = function (args) {
    return spawn(updateDotExe, args)
  }
  const squirrelEvent = process.argv[1]
  switch (squirrelEvent) {
    case '--squirrel-install':
    case '--squirrel-updated':
      // Optionally do things such as:
      // - Add your .exe to the PATH
      // - Write to the registry for things like file associations and
      //   explorer context menus
      // Install desktop and start menu shortcuts
      spawnUpdate(['--createShortcut', exeName])
      setTimeout(app.quit, 1000)
      return true
    case '--squirrel-uninstall':
      // Undo anything you did in the --squirrel-install and
      // --squirrel-updated handlers
      // Remove desktop and start menu shortcuts
      spawnUpdate(['--removeShortcut', exeName])
      setTimeout(app.quit, 1000)
      return true
    case '--squirrel-obsolete':
      // This is called on the outgoing version of your app before
      // we update to the new version - it's the opposite of
      // --squirrel-updated
      app.quit()
      return true
  }
}
```

您可能想知道这个示例中引用的`spawn`代码。如果您还记得，Squirrel将我们的应用程序安装在`AppData`文件夹中。不幸的是，它不会自动为用户生成快捷方式并放置在桌面上。那个`spawn`代码将在安装或更新过程中完成此操作。我们的标准自动更新事件仍然会被触发，因此我们需要编写代码来允许Squirrel执行其任务。

# 生成我们的第一个构建版本

在更新了我们的应用程序代码以处理Squirrel事件和用于检查更新的URL之后，让我们正确地生成应用程序。在终端中：

```
npm run dist
```

这个过程需要一些时间来完成。完成后，继续在Windows机器上启动`xxx-setup.exe`。您应该会看到加载GIF屏幕，然后在桌面上创建一个快捷方式。自动更新检查也应该运行（图16-5）。

![A437153_1_En_16_Fig5_HTML.jpg](img/A437153_1_En_16_Fig5_HTML.jpg)

图 16-5. “无更新”对话框

由于我们还没有提供任何更新文件，您将看到一个对话框，通知您没有可用的更新。那么，让我们来创建一个更新！

## 生成一个更新

为了正确生成一个更新以及相关文件，我们需要遵循一些简单的步骤。首先，我们为第一个版本生成的三个文件需要上传到自动更新 URL 指向的服务器。

> **注意：** 从技术上讲，您不需要使用远程服务器。如果您运行本地服务器（例如使用 Express），您可以改为引用该 URL。

其次，我们需要更新`package.json`文件，以告知`Electron Builder`在哪里引用我们的远程发布版本。

```json
{
  "squirrelWindows": {
    "iconUrl": "http://your-company.com/releases/win/icon.ico",
    "remoteReleases": "http://your-company.com/releases/win/",
    "loadingGif": "./build/loader.gif",
    "useAppIdAsId": false
  }
}
```

此 URL 应与我们应用程序代码中的自动更新 URL 一致。现在，当我们构建新应用时，`Electron Builder`将使用该地址托管的文件来生成`*-delta.nupkg`文件，并使用新数据更新`RELEASES`文件。

最后，你需要在`package.json`中更新版本号。如果你想对`index.html`做一些简单的修改，也可以一并完成。

完成这些更改后，再次执行`npm run dist`命令。由于需要访问远程文件，该过程所需时间会稍长一些。完成后，我们会在首次构建生成的文件旁边看到几个新文件：

*   `autoupdatedemo-1.0.0-full.nupkg`
*   `autoupdatedemo-1.0.1-delta.nupkg`
*   `autoupdatedemo-1.0.1-full.nupkg`
*   `Electron Demo Setup 1.0.0.exe`
*   `Electron Demo Setup 1.0.1.exe`
*   `RELEASES`

将这些新文件连同`RELEASES`文件一起上传到服务器。上传完成后，在你的 Windows 机器上重新启动应用程序。这一次，将有一个可用更新（图 16-6）。

![A437153_1_En_16_Fig6_HTML.jpg](img/A437153_1_En_16_Fig6_HTML.jpg)

图 16-6. 自动更新对话框

点击“更新”按钮，更新程序将为我们下载（图 16-7）。

![A437153_1_En_16_Fig7_HTML.jpg](img/A437153_1_En_16_Fig7_HTML.jpg)

图 16-7. 自动更新下载对话框

完成后，我们可以安装它并重新启动我们的应用程序。我们的应用程序现在是最新的了！现在，你已经有了在 Windows 上自动更新 Electron 应用程序的框架。

## 替代方案

现在，使用`Electron Builder`并不是创建打包 Electron 应用程序的唯一选择。Electron 团队也有一个 Windows 安装程序模块。该包可以在[`https://github.com/electron/windows-installer`](https://github.com/electron/windows-installer)找到。这个模块为你的 Squirrel 实例暴露了更多设置。如果你的应用需要配置额外的参数，比如自定义加载 GIF，你可能会考虑研究这个解决方案。

另一个你可以探索的选择是 Electron Forge（[`https://beta.electronforge.io/`](https://beta.electronforge.io/)）。这个项目由开发`Electron Builder`的同一团队开发，旨在成为 Electron 的单一命令行界面。它支持打包到广泛的平台。有趣的是，它使用 Electron 的 Windows Installer 来处理任何 Squirrel 包。这项努力非常引人注目，并且可能成为你 Electron 开发工作流程中的一个绝佳解决方案。

最后，我们想谈谈`Electron Builder`本身。如果你花些时间阅读文档，可能会注意到它有一个关于自动更新的章节。它不使用 Electron 内置的`Auto Update`模块，而是依赖自己的`electron-updater`模块。使用这个解决方案而不是内置解决方案可能有一些优势，但你需要自己做出判断。

## 总结

你应该已经有了一个框架，可以为 macOS 和 Windows 启用自动更新。两个平台都需要独特的解决方案来实现此功能。现在你已经构建了这些探索性应用，你可以将代码合并到实际应用中。

你还可以改进更新过程中的对话框消息和用户交互。一个常见的改进是允许用户通过菜单项检查更新。你可能还希望在下载更新时提供一些反馈。

## 17. 附加资源

希望到现在为止，你已经有了一个坚实的基础来构建和编码你的 Electron 应用程序。我们已经涉及了大多数桌面应用程序所需的核心功能：原生菜单和对话框、特定平台的安装程序、与本地文件系统的集成等等。挑战在于如何将这些功能集成到你的实际应用中。

理解 Electron 构建在两个独立的系统之上，你应该能够将大部分 Electron 特定代码从主进程中隔离出来，让你的渲染进程专注于核心应用程序。当我们接近本书的结尾时，我们想涵盖一些在你开始编写下一个超棒的 Electron 应用之前需要触及的零散问题。

### 其他 Electron API

虽然我们向你介绍了 Electron 提供的许多核心 API，但并未涵盖所有。但是，如果我们不简要提及一些你应该了解的其他 API，那将是我们的疏忽：

- `desktopCapturer`：此 API 允许你从用户桌面捕获音频和视频。它建立在`webkitGetUserMedia` API 之上。值得注意的是，每当你访问媒体录制功能时，你需要对用户透明地执行录制操作。

- `crashReporter`：Electron 有这个内置 API，可以将崩溃报告提交到远程服务器。它确实需要一些额外的服务器配置才能从你的应用程序接收崩溃报告。

- `ClientRequest`：这个强大的 API 用于通过主进程发出 HTTP/HTTPS 请求。实际方法实现了 Node 的`Writable Stream`接口。支持流的一些示例如下：
  - HTTP 请求
  - HTTP 响应
  - `fs`写入流
  - `zlib`流
  - `crypto`流
  - TCP 套接字

- `net`：虽然类似于 Node.js 中的 HTTP 和 HTTPS 模块，但此 API 使用的是 Chromium 的原生网络库。更好的 Web 代理支持是您可能考虑使用此解决方案而不是 Node.js 模块的原因之一。

- `DownloadItem`：你可以使用此 API 控制来自远程源的文件下载。如果您需要与远程文件交互，这将非常有用。

### Electron Forge

该项目号称是 Electron 应用程序的命令行界面，由 Electron Userland 开发。你可能对这个名字很熟悉，因为他们是 npm 模块`electron-packager`和`electron-builder`的开发者。

该项目的主要思想是为许多常见的 Electron 任务提供一个 CLI，包括搭建新的 Electron 应用程序、安装新的 Node 模块、打包和发布。这无疑是我们密切关注并计划在下一个 Electron 应用程序中使用的努力。要了解有关此工具的更多信息，请访问[`https://beta.electronforge.io/`](https://beta.electronforge.io/)。

### 社区资源

任何开源项目的成功，部分归功于其周边社区的力量。Electron 有幸拥有一个活跃的社区，新手和经验丰富的开发者在遇到问题或寻求解决方案时都可以求助于此。以下是一些你可以加入的更受欢迎的频道列表：

- Discuss（[`https://discuss.atom.io/c/electron`](https://discuss.atom.io/c/electron)）
- Reddit（[`https://www.reddit.com/r/electronjs`](https://www.reddit.com/r/electronjs)）
- Stack Overflow（[`http://stackoverflow.com/questions/tagged/electron`](http://stackoverflow.com/questions/tagged/electron)）

- Twitter 上的`@electronjs`（[`https://twitter.com/electronjs`](https://twitter.com/electronjs)）

- Freenode 上的`#atom-shell`（[`http://webchat.freenode.net/?channels=atom-shell`](http://webchat.freenode.net/?channels=atom-shell)）

- Atom Slack 上的`#electron`（[`http://atom-slack.herokuapp.com/`](http://atom-slack.herokuapp.com/)）

- `electron-jp`（日语）（[`https://electron-jp-slackin.herokuapp.com/`](https://electron-jp-slackin.herokuapp.com/)）

- `electron-br` (巴西葡萄牙语) ( [`https://electron-br.slack.com/`](https://electron-br.slack.com/) )

- `electron-kr` (韩语) ( [`http://www.meetup.com/electronkr`](http://www.meetup.com/electronkr) )

- `@electron_ru` 在 Telegram 上 (俄语) ( [`https://telegram.me/electron_ru`](https://telegram.me/electron_ru) )

- `electronjs` 在 Facebook 上 ( [`https://www.facebook.com/groups/electronjs/`](https://www.facebook.com/groups/electronjs/) )

我们不应忘记 Electron 是一个在 GitHub 上活跃发展的开源项目。请花些时间查看该项目的问题列表，或者您也可以为该项目做出贡献。

## 摘要

至此，我们共同完成了本书的旅程。我们尝试以合理的深度，并按照有意义的顺序，涵盖 Electron 及其支持技术的许多不同部分。本书没有足够的篇幅或时间涵盖 Electron 的每一个部分，但这应该为您打下非常坚实的基础，让您能够快速构建出令人惊叹、流畅且高性能的桌面应用程序。请继续尝试新事物，并加入我们，共同将 Electron 打造成一个伟大的框架！

## 索引

### A

#### 自动更新

- 构建应用程序

- 生成更新

- Heroku

- macOS

- 服务器选项

- 签署您的应用程序

- 测试

- 更新服务器

- 用户反馈

- Windows 应用程序

- 下载对话框

- Electron Builder

- 生成更新

- 无更新对话框

- 登录

- Squirrel Installer

### B

#### BrowserWindow

- 参数

- `alwaysOnTop` 属性

- 基本窗口属性

- 无框窗口

- `movable` 属性

- `ready-to-show` 事件

- `resizable` 属性

- `title` 属性

- 透明窗口

- `center`、`x` 和 `y` 属性

- Chrome DevTools

- 代码更新

- `show()` 方法

#### Chrome Dev Tools

- 调试菜单

- 扩展

#### Chromium

- `createWindow` 方法

### C

### D

#### 调试主进程

- `node-inspector`

- `target` 选项

- 在 VS Code 中

#### Devtron

- 无障碍审计

- 描述

- 事件监听器

- IPC 监视器

- 语法检查器

- 需求图窗格

- 用户界面

#### Dialog 模块

- `BrowserWindow` 参数

- 错误对话框

- 文件目录

- 删除

- 读取

- 文件打开对话框

- 文件选择

- 消息对话框

- 回调函数

- 自定义图标

- 错误类型

- 在 macOS 上

- `showMessageBox` 方法

- 警告类型

#### Node 的 FS 模块

- 访问标志值

- 删除

- 文件信息

- `fs.watch()` 方法

- `open` 方法

- 读取

- 写入

- `showOpenDialog` 属性

- `showSaveDialog` 方法

- `title` 属性

#### Dock 图标

- Apple 人机界面指南

- 应用程序设置

- 徽章

- 弹跳

- 更改图标

- `npm start` 命令

- `package.json` 文件

### E

#### Electron

- 优势

- API

- `ClientRequest`（主进程）

- 社区资源

- `crashReporter`（两个进程）

- `desktopCapturer`（渲染器进程）

- `DownloadItem`（主进程）

- Electron Forge

- `.net`（主进程）

- 超越沙箱

- Chromium

- 定义

- FlexBox 支持表

- 主进程

- Node

- NW.js

- 概述

- 创建 `package.json` 文件

- 渲染进程

- 正确设置窗口标题

#### Electron Builder

- 应用图标配置

- macOS DMG

- Windows 安装程序

- 配置选项

- 目录结构

- `dist` 目录

- 在 macOS 上构建 Linux

- OSX 安装程序窗口

- `package.json` 文件

- 测试

- 在 macOS 上构建 Windows

### F, G

#### 查找区域设置

#### 无框窗口

### H

#### Heroku

### I, J, K

#### 安装

- Electron

- Git

- Node

#### 进程间通信 (IPC) 模块

- 异步消息

- 通信桥梁

- 事件监听器

- 同步消息

### L

#### `loadURL` 方法

### M, N

#### 菜单

- 附加值

- 复选标记

- 上下文菜单

- 编辑

- 层级图

- 键盘快捷键

- macOS 的应用程序菜单

- 修饰键

- `role` 属性

- 子菜单

- Command 键

- 模板

- 窗口修改

### O, P

#### 在线/离线检测

- `checkIsOnline` 方法

- `checkOnlineStatus` 方法

- 组合方法

- 主进程

- 渲染进程

- `updateOnlineStatus` 方法

### Q

#### 快速入门代码

### R

#### 渲染器进程

### S

#### 屏幕

#### Shell

- `package.json` 文件

- `shell.beep`

- `shell.beep` 方法

- `shell.openExternal(filePath)` 方法

- `shell.openItem(filePath)` 方法

- `shell.showItemInFolder(filePath)` 方法

#### Spectron 测试

- 添加 `test.js` 文件

- `browserWindow` API

- `click` 方法

- `describe` 方法

- `getWindowCount` 方法

- 日志语句

- `package.json` 文件

- 项目创建

- 渲染器进程

- 屏幕尺寸

- `window.webContents.send()` 方法

#### 启动窗口

- 创建文件

- 安装

- 加载主窗口

- `renderer.js` 文件

- 设置

- 版本号

### T

#### 透明窗口

### U, V

#### `url.format()` 方法

### W, X, Y, Z

#### WebContents

- `capturePage` 方法

- `createWindow()` 方法

- `did-finish-load` 事件

- `did-start-loading` 事件

- 空数组

- 事件

- `getAllWebContents()` 方法

- `imageCaptured` 方法

- 概述

- `printToPDF` 方法