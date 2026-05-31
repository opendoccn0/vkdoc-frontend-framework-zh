# 目录

第 1 章：欢迎使用 Electron 1  
什么是 Electron？ 1  
什么是 Node？ 2  
什么是 Chromium？ 2  
谁在使用 Electron？ 2  
我需要了解什么？ 3  
为什么选择 Electron？ 3  
Electron 的优势 4  
超越沙盒 5  
离线优先设计 5  
Electron 如何工作？ 5  
主进程 6  
渲染进程 6  
其他解决方案 7  
总结 7

第 2 章：安装 Electron 9  
安装前准备 9  
安装 Node 9  
在 macOS 上安装 Node 11  
在 Windows 上安装 Node 16  
在 macOS 上安装 Git 20  
在 Windows 上安装 Node 22  
在 Windows 上安装 Git 28  
安装 Electron 38  
总结 40

第 3 章：Electron 快速入门 41  
获取快速入门代码 41  
更新项目使其属于你 42  
主进程文件 44  
快速入门的渲染进程 48  
总结 51

第 4 章：BrowserWindow 基础 53  
开始 53  
禁用 Chrome DevTools 53  
更新代码以使用 ready-to-show 事件 56  
BrowserWindow 选项参数 57  
基本窗口属性（`width`、`height`、`minWidth`、`minHeight`、`maxWidth`、`maxHeight`） 59  
`center`、`x` 和 `y` 属性 59  
`resizable` 和 `movable` 属性 60  
`title` 属性 61  
其他窗口类型 66  
无边框窗口 66  
透明窗口 70  
总结 72

第 5 章：添加自定义菜单 73  
开始 73  
菜单模板 75  
macOS 的应用程序菜单 76  
定义键盘快捷键和菜单项角色 76  
创建子菜单和复选框 80  
完成 macOS 的应用程序菜单 83  
macOS 的窗口菜单修改 84  
上下文菜单 90  
总结 92

第 6 章：理解 IPC 模块 93  
开始 93  
同步 IPC 消息传递 94  
异步 IPC 消息传递 98  
管理事件监听器 101  
总结 102

第 7 章：使用 Dialog 模块 103  
开始 103  
文件打开对话框 103  
其他打开对话框属性 106  
选择文件 108  
BrowserWindow 参数 110  
简要了解 Node 的 FS 模块 112  
工作目录 115  
文件保存对话框 116  
消息对话框 119  
自定义图标 125  
处理响应 127  
错误对话框 127  
总结 128

第 8 章：WebContents、屏幕和区域设置 129  
开始 129  
探索 Electron 的 WebContents 130  
开始前的一点设置 134  
WebContents 事件 137  
“did-start-loading”事件 139  
capturePage 方法 144  
printToPDF 方法 149  
获取屏幕信息 152  
查找区域设置 156  
总结 157

第 9 章：macOS 上的 Dock 图标 159  
开始 159  
应用程序的 Dock 图标 160  
让 Dock 图标弹跳 163  
更改 Dock 图标 164  
Dock 图标徽章 165  
总结 167

第 10 章：Shell 169  
开始 169  
播放系统提示音 170  
在操作系统中显示文件 171  
使用操作系统打开文件 172  
使用操作系统打开 HTML 文件 173  
总结 174

第 11 章：在线/离线检测 175  
开始 175  
使用渲染进程检测在线状态 176  
纯渲染器解决方案的优缺点 182  
纯主进程解决方案 183  
纯主进程方法的优缺点 187  
组合方法 187  
总结 188

第 12 章：高级 BrowserWindow 189  
加载应用程序 189  
启动窗口 189  
安装快速入门 190  
设置启动窗口 190  
创建启动窗口文件 191  
在启动窗口中显示版本号 193  
加载主窗口 196  
设置主窗口 197  
总结 198

第 13 章：调试你的 Electron 应用程序 199  
Chromium 的开发者工具 199  
调试主进程 201  
在 VS Code 中调试主进程 201  
在 node-inspector 中调试主进程 204  
Chrome DevTools 扩展 206  
Devtron 207  
Require Graph 208  
事件监听器 209  
IPC 监视器 210  
Linter 211  
无障碍 212  
Spectron 212  
总结 212

第 14 章：使用 Spectron 进行测试 213  
开始 213  
添加测试文件 215  
使用 Spectron 的 browserWindow API 218  
测试 browserWindow 的大小 222  
测试渲染进程中的交互 223  
让示例交互式运行 224  
总结 229

第 15 章：构建你的应用程序 231  
安装 Electron Builder 231  
调整构建目录 231  
更新 package.json 文件 232  
在 macOS 上构建 Windows 版本 233  
在 macOS 上构建 Linux 版本 233  
配置选项 233  
测试我们的首次构建 235  
配置应用程序图标 238  
配置 macOS DMG 238  
配置 Windows 安装程序 239  
总结 244

第 16 章：自动更新你的应用程序 245  
自动更新 macOS 245  
自动更新服务器选项 248  
测试我们的自动更新 250  
签名你的应用程序 250  
构建应用程序 - macOS 251  
生成更新 251  
自动更新 Windows 应用程序 252  
签名你的 Windows 应用程序 254  
自定义 Squirrel 安装程序 255  
生成我们的首次构建 258  
生成更新 259  
替代解决方案 260  
总结 261

第 17 章：其他资源 263  
其他 Electron API 263  
desktopCapturer 263  
crashReporter 263  
ClientRequest 263  
net 264  
DownloadItem 264  
Electron Forge 264  
社区资源 264  
总结 265

## 索引

关于作者与关于技术审稿人

## 关于作者
## 关于技术审稿人



