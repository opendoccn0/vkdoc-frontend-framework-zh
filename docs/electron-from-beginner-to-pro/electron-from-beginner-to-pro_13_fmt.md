# 定义键盘快捷键与菜单项角色

这只会调整我们的菜单结构。该菜单中通常可见的传统菜单项将不复存在。不过，我们确实包含了`退出`菜单项，以便让这个示例的操作更简便一些。我们将在本章稍后部分介绍如何为 macOS 应用程序菜单添加其余菜单项。现在，先来探索如何扩展我们的菜单。

接下来，我们将用一个更复杂的菜单模板（比如标准的“编辑”菜单）替换掉当前简单的菜单模板。以下是我们将使用的模板：

```javascript
let template = [{
  label: '编辑应用',
  submenu: [{
    label: '撤销',
    accelerator: 'CmdOrCtrl+Z',
    role: 'undo'
  }, {
    label: '重做',
    accelerator: 'Shift+CmdOrCtrl+Z',
    role: 'redo'
  }, {
    type: 'separator'
  }, {
    label: '剪切',
    accelerator: 'CmdOrCtrl+X',
    role: 'cut'
  }, {
    label: '复制',
    accelerator: 'CmdOrCtrl+C',
    role: 'copy'
  }, {
    label: '粘贴',
    accelerator: 'CmdOrCtrl+V',
    role: 'paste'
  }, {
    label: '全选',
    accelerator: 'CmdOrCtrl+A',
    role: 'selectall'
  }]
}]
```

我们通过 `label` 属性设置了顶级菜单的名称。现在，编辑菜单的标准惯例是简单地称之为“编辑”；我们将其改为“编辑应用”，以便你能确认这个菜单是你自定义的，而不是 Electron 预定义的编辑菜单。

> **注意：** 你应始终遵循各平台关于键盘快捷键和菜单命名的惯例。请参考各平台的用户界面指南以获取更多信息。

接下来，我们将通过一个菜单项数组来设置子菜单。我们先看看第一个子菜单：

```javascript
{
  label: '撤销',
  accelerator: 'CmdOrCtrl+Z',
  role: 'undo'
}
```

同样，我们使用 `label` 属性设置菜单名称。然后，我们定义了 `accelerator`。这是一个可选属性，但它用于定义菜单项的键盘快捷键。我们可以监听以下修饰键：

- Command（或简写为 `Cmd`）
- Control（或简写为 `Ctrl`）
- CommandOrControl（或简写为 `CmdOrCtrl`）
- Alt
- Option
- AltGr
- Shift
- Super

修饰键与键码相结合来定义我们的快捷键。在我们的代码片段中，快捷键被设置为 `'CmdOrCtrl+Z'`。这意味着，如果用户按下 Command 键或 Control 键（取决于平台）以及 Z 键，该菜单项就会被触发。

由于我们的 Electron 应用程序将在多种平台上运行，我们需要一种解决方案来将快捷键正确映射到平台的惯例。例如，在 Windows 和 Linux 上没有 Command 键。但是，通过使用 `CommandOrControl` 修饰键，Electron 会根据平台将修饰键正确映射到相应的按键。

虽然存在 `Option` 修饰键，但建议使用 `Alt` 来代替。`Option` 键仅存在于 macOS 上，而 `Alt` 键在所有平台上都可用。

`Super` 键在 Windows 和 Linux 上映射为 Windows 键，在 macOS 上映射为 `Cmd` 键。

还可以组合使用多个修饰键。通常，这仅意味着将 `Shift` 修饰键作为额外的按键包含在内。

接下来定义的属性是 `role`。虽然我们的许多菜单项可能会触发应用程序内的自定义操作，但其中很多操作会简单地映射到标准角色上。与其尝试在每个点击函数中实现各操作的行为，不如利用内置的角色行为。

`role` 属性可以具有以下值：

- `undo`（撤销）
- `redo`（重做）
- `cut`（剪切）
- `copy`（复制）
- `paste`（粘贴）
- `pasteandmatchstyle`（粘贴并匹配样式）
- `selectall`（全选）
- `delete`（删除）
- `minimize` - 最小化当前窗口
- `close` - 关闭当前窗口
- `quit` - 退出应用程序
- `reload` - 重新加载当前窗口
- `toggledevtools` - 切换当前窗口的开发者工具
- `togglefullscreen` - 切换当前窗口的全屏模式
- `resetzoom` - 将焦点页面的缩放级别重置为原始大小
- `zoomin` - 将焦点页面放大 10%
- `zoomout` - 将焦点页面缩小 10%

在 macOS 上，`role` 还可以具有以下额外值：

- `about` - 映射到 `orderFrontStandardAboutPanel` 操作
- `hide` - 映射到 `hide` 操作
- `hideothers` - 映射到 `hideOtherApplications` 操作
- `unhide` - 映射到 `unhideAllApplications` 操作
- `startspeaking` - 映射到 `startSpeaking` 操作
- `stopspeaking` - 映射到 `stopSpeaking` 操作
- `front` - 映射到 `arrangeInFront` 操作
- `zoom` - 映射到 `performZoom` 操作
- `window` - 该子菜单是一个“窗口”菜单
- `help` - 该子菜单是一个“帮助”菜单
- `services` - 该子菜单是一个“服务”菜单

如果你不想使用预定义的角色之一，你可以设置 `click` 属性来调用自定义函数：

```javascript
{
  label: '生成图标',
  click: doGenerateIcon
}
```

现在，当用户选择“生成图标”菜单项时，我们的自定义函数 `doGenerateIcon` 将被调用。Electron 会自动将三个参数 `menuItem`、`browserWindow` 和 `event` 传入我们的函数。`menuItem` 参数可用于确定是从哪个菜单项调用的函数。`browserWindow` 参数会告诉我们调用该函数时哪个窗口获得了焦点。在具有多窗口且需要影响特定渲染视图中的内容时，这一点很重要。最后一个参数 `event` 会告诉我们触发该函数时修饰键的状态。

> **注意：** 在 macOS 上，如果你指定了菜单项的 `role`，则只能影响 `label` 和 `accelerator`。所有其他菜单项选项将被忽略。

还有其他几个菜单项属性你应该了解。第一个是简单的分隔符。这个菜单项会在菜单中插入一条水平线（图 5-3）。

![A437153_1_En_5_Fig3_HTML.jpg](img/A437153_1_En_5_Fig3_HTML.jpg)

**图 5-3.** 编辑菜单

```javascript
{
  type: 'separator'
}
```

## 创建子菜单与复选标记

你还会用到的另一种菜单类型是子菜单。我们已经用它来定义每个菜单名称下的菜单了。但如果你想要从一个菜单项创建子菜单，这就是你要用的类型。在我们“编辑应用”菜单中的“全选”定义之后，让我们添加一个同时演示分隔符和子菜单的示例：

```javascript
{
  label: '全选',
  accelerator: 'CmdOrCtrl+A',
  role: 'selectall'
}, {
  type: 'separator'
}, {
  label: '我的子菜单',
  submenu: [
    {
      label: '项目 1'
    },
    {
      label: '项目 2'
    }
  ]
}
```

图 5-4 展示了其效果。

![A437153_1_En_5_Fig4_HTML.jpg](img/A437153_1_En_5_Fig4_HTML.jpg)

**图 5-4.** 我们的自定义子菜单

除了这些菜单项类型之外，还可以在菜单项上设置其他几个属性。例如设置 `enabled` 属性。如果将其设置为 `false`，菜单项将变灰且不可点击。要完全隐藏一个菜单，可以将 `visible` 属性设置为 `false`。

通常，你可能会想指示某个菜单项的功能是激活状态。通常，这通过菜单名称旁边的复选标记来显示（见图 5-5）。Electron 提供了两种方法来实现这一点。第一种是复选框类型。将菜单项的 `type` 设置为 `'checkbox'`。复选框的状态通过 `checked` 属性设置。

![A437153_1_En_5_Fig5_HTML.jpg](img/A437153_1_En_5_Fig5_HTML.jpg)

**图 5-5.** 带有复选标记的菜单项

```json
{
  "label": "项目 1",
  "type": "checkbox",
  "checked": true
}
```

复选框的切换将完全由你的应用程序管理。

如果你的菜单项是一组选项中的一部分，且必须始终选中其中一个项目，那么你可以使用菜单项类型 `'radio'`：

```json
{
  "label": "项目 1",
  "type": "radio",
  "checked": false
},
{
  "label": "项目 2",
  "type": "radio",
  "checked": true
}
```

Electron 会自动为你处理菜单项之间复选标记的切换，但你仍然需要自己处理该选择的应用程序逻辑。

## 完成 macOS 应用程序菜单

### macOS 菜单调整

在本章前面，我们添加了一段简短的代码来调整 macOS 上的菜单以正确渲染。现在，我们回到那个代码块，将其替换为完整版本（见图 5-6）。

![A437153_1_En_5_Fig6_HTML.jpg](img/A437153_1_En_5_Fig6_HTML.jpg)

**图 5-6.** macOS 上的应用程序菜单

```javascript
if (process.platform === 'darwin') {
  let name = 'App Name'
  template.unshift({
    label: name,
    submenu: [
      {
        label: `About ${name}`,
        role: 'about',
      },
      { type: 'separator' },
      {
        label: 'Preferences',
        accelerator: 'Command+,',
        click: appPrefs
      },
      { type: 'separator' },
      {
        label: 'Services',
        role: 'services',
        submenu: [],
      },
      { type: 'separator' },
      {
        label: `Hide ${name}`,
        accelerator: 'Command+H',
        role: 'hide',
      }, {
        label: 'Hide Others',
        accelerator: 'Command+Alt+H',
        role: 'hideothers',
      }, {
        label: 'Show All',
        role: 'unhide',
      },
      { type: 'separator' },
      {
        label: `Quit ${name}`,
        accelerator: 'Command+Q',
        click: function () {
          app.quit()
        }
      }]
  })
}
```

> **注意**：偏好设置菜单调用了自定义函数 `appPrefs`，该函数未定义；模板的其余部分可以依赖内置菜单角色。此外，我们的退出菜单项将执行立即退出。如果您的应用程序需要检查文件是否需要保存，则需要扩展此函数以实现该功能。

### macOS 的窗口菜单修改

macOS 还需要另一个菜单修改，以符合其用户界面指南。“窗口”菜单需要包含一些额外的菜单项，例如“全部置于顶层”。此外，还可以从此菜单中关闭或最小化当前窗口。

标准窗口菜单如下所示：

```javascript
{
  label: 'Window',
  role: 'window',
  submenu: [{
    label: 'Minimize',
    accelerator: 'CmdOrCtrl+M',
    role: 'minimize'
  }, {
    label: 'Close',
    accelerator: 'CmdOrCtrl+W',
    role: 'close'
  }, {
    type: 'separator'
  }, {
    label: 'Reopen Window',
    accelerator: 'CmdOrCtrl+Shift+T',
    enabled: false,
    key: 'reopenMenuItem',
    click: function () {
      app.emit('activate')
    }
  }]
}
```

将这个新菜单添加到模板中。由于菜单模板可能非常冗长且具有复杂的嵌套，我们将每个菜单分配给自己的变量，然后将其推送到 `template` 数组中。这有助于使代码更易于管理。

```javascript
let windowMenu = {
  label: 'Window',
  role: 'window',
  submenu: [{
    label: 'Minimize',
    accelerator: 'CmdOrCtrl+M',
    role: 'minimize'
  }, {
    label: 'Close',
    accelerator: 'CmdOrCtrl+W',
    role: 'close'
  }, {
    type: 'separator'
  }, {
    label: 'Reopen Window',
    accelerator: 'CmdOrCtrl+Shift+T',
    enabled: false,
    key: 'reopenMenuItem',
    click: function () {
      app.emit('activate')
    }
  }]
}
template.push(windowMenu)
```

然后，我们可以扩展此基本菜单，以包含一个“全部置于顶层”菜单项以及其前的分隔符。由于模板只是一个对象数组，我们可以直接选择正确的索引，然后调整子菜单。对于我们的示例菜单模板，窗口菜单位于索引 2。请记住，我们将菜单移动了 1 个位置，以适应 macOS 上的应用程序菜单（见图 5-7）。

![A437153_1_En_5_Fig7_HTML.jpg](img/A437153_1_En_5_Fig7_HTML.jpg)

**图 5-7.** 在窗口菜单中插入“全部置于顶层”菜单

然后，我们简单地将两个新菜单项推送到子菜单中。

```javascript
if (process.platform === 'darwin') {
  ...
  template[2].submenu.push({
    type: 'separator'
  }, {
    label: 'Bring All to Front',
    role: 'front'
  })
}
```

以下是 Electron 应用程序的完整入门菜单系统：

```javascript
let template = [{
label: 'Edit',
submenu: [{
label: 'Undo',
accelerator: 'CmdOrCtrl+Z',
role: 'undo'
}, {
label: 'Redo',
accelerator: 'Shift+CmdOrCtrl+Z',
role: 'redo'
}, {
type: 'separator'
}, {
label: 'Cut',
accelerator: 'CmdOrCtrl+X',
role: 'cut'
}, {
label: 'Copy',
accelerator: 'CmdOrCtrl+C',
role: 'copy'
}, {
label: 'Paste',
accelerator: 'CmdOrCtrl+V',
role: 'paste'
}, {
label: 'Select All',
accelerator: 'CmdOrCtrl+A',
role: 'selectall'
}]
}, {
label: 'View',
submenu: [{
label: 'Reload',
accelerator: 'CmdOrCtrl+R',
click: function (item, focusedWindow) {
if (focusedWindow) {
// on reload, start fresh and close any old
// open secondary windows
if (focusedWindow.id === 1) {
BrowserWindow.getAllWindows().forEach(function (win) {
if (win.id > 1) {
win.close()
}
})
}
focusedWindow.reload()
}
}
}, {
label: 'Toggle Full Screen',
accelerator: (function () {
if (process.platform === 'darwin') {
return 'Ctrl+Command+F'
} else {
return 'F11'
}
})(),
click: function (item, focusedWindow) {
if (focusedWindow) {
focusedWindow.setFullScreen(!focusedWindow.isFullScreen())
}
}
}, {
label: 'Toggle Developer Tools',
accelerator: (function () {
if (process.platform === 'darwin') {
return 'Alt+Command+I'
} else {
return 'Ctrl+Shift+I'
}
})(),
click: function (item, focusedWindow) {
if (focusedWindow) {
focusedWindow.toggleDevTools()
}
}
}]
}, {
label: 'Window',
role: 'window',
submenu: [{
label: 'Minimize',
accelerator: 'CmdOrCtrl+M',
role: 'minimize'
}, {
label: 'Close',
accelerator: 'CmdOrCtrl+W',
role: 'close'
}, {
type: 'separator'
}, {
label: 'Reopen Window',
accelerator: 'CmdOrCtrl+Shift+T',
enabled: false,
key: 'reopenMenuItem',
click: function () {
app.emit('activate')
}
}]
}, {
label: 'Help',
role: 'help',
submenu: [{
label: 'Learn More',
click: function () {
electron.shell.openExternal('http://electron.atom.io')
}
}]
}]
```

由于我们现在已在模板中包含了一个“视图”菜单，因此我们将“全部置于顶层”菜单项的索引值调整 1。

```javascript
template[3].submenu.push({
type: 'separator'
}, {
label: 'Bring All to Front',
role: 'front'
}
)
```

## 上下文菜单

Electron 也可以使用`Menu`和`MenuItem`模块创建上下文菜单（即右键菜单）。图 5-8 展示了上下文菜单的外观。

![A437153_1_En_5_Fig8_HTML.jpg](img/A437153_1_En_5_Fig8_HTML.jpg)

图 5-8. 上下文菜单

与包含默认菜单的应用程序菜单不同，上下文菜单没有内置的默认项。此功能必须完全由我们编写。但是，由于用户操作发生在窗口本身内部，因此`click`事件发生在渲染进程内。而`Menu`和`MenuItem`模块只能由主进程直接使用。我们无法直接混合使用特定进程允许的 API。解决在不同进程中使用 API 的问题有两种方案。第一种方案是利用`remote`模块。根据文档，`remote`模块提供了一种在渲染进程（网页）和主进程之间进行进程间通信的简单方法。

通过在`renderer.js`文件中导入此模块，我们可以在渲染进程中访问`Menu`模块。以下是一个简单的上下文菜单示例。

```javascript
const { remote } = require('electron')
const { Menu } = remote
const myContextMenu = Menu.buildFromTemplate ([
{ label: 'Cut', role: 'cut' },
{ label: 'Copy', role: 'copy' },
{ label: 'Paste', role: 'paste' },
{ label: 'Select All', role: 'selectall' },
{ type: 'separator' },
{ label: 'Custom', click() { console.log('Custom Menu') } }
])
window.addEventListener('contextmenu', (event) => {
event.preventDefault()
myContextMenu.popup()
} )
```

另一种解决方案是直接使用 `IPC`（进程间通信）模块。由于与上下文菜单的交互可能会影响应用程序的菜单，这种方法可能更受青睐。将所有与菜单相关的代码集中在一个进程中，在组织上可能更合理。虽然我们将在后续章节详细讲解 `IPC` 模块，但这里先概述一下该方案的代码。

## 主进程（`main.js`）

```javascript
////
//上下文菜单模块导入
const MenuItem = electron.MenuItem
const ipc = electron.ipcMain
...
//////
//上下文菜单
//////
const contextMenu = new Menu()
contextMenu.append(new MenuItem({ label: '剪切', role: 'cut' }))
contextMenu.append(new MenuItem({ label: '复制', role: 'copy' }))
contextMenu.append(new MenuItem({ label: '粘贴', role: 'paste' }))
contextMenu.append(new MenuItem({ label: '全选', role: 'selectall' }))
contextMenu.append(new MenuItem({ type: 'separator' }))
contextMenu.append(new MenuItem({ label: '自定义', click() { console.log('自定义菜单') } }))
ipc.on('show-context-menu', function (event) {
const win = BrowserWindow.fromWebContents(event.sender)
contextMenu.popup(win)
})
```

## 渲染进程（`renderer.js`）

```javascript
const { remote, ipcRenderer } = require('electron')
const ipc = ipcRenderer
window.addEventListener('contextmenu', (event) => {
event.preventDefault()
ipc.send('show-context-menu')
})
```

在这段代码示例中，我们使用直接菜单方式重新创建了第一个上下文菜单示例中的菜单。然后，我们创建了一个 `IPC` 事件监听器，用于监听我们的自定义事件 `'show-context-menu'`。它会解析消息来自哪个窗口，然后通过 `popup` 方法触发上下文菜单。

在渲染进程中，我们也有一个针对 `contextmenu` 事件的事件监听器。但这里我们不直接触发菜单，而是使用 `IPC` 的 `send` 命令将自定义事件广播到主进程。

## 总结

在本章中，我们探讨了创建应用程序菜单系统时可用的各种选项。我们介绍了如何为菜单项分配键盘快捷键（即加速器）；如何启用或禁用菜单项；以及如何让菜单项触发预置操作或自定义代码。

我们还简要了解了如何在 Electron 应用中实现自定义上下文菜单（即右键菜单），为应用增添一层‘原生’体验。