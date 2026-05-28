# 官方 Angular CLI 工具

在编写本书时，Angular 团队已发布了用于创建基于 Angular 的应用程序的 `angular-cli` 工具的第一个正式版本——1.0.0。这是一个开源项目，可在 [`https://github.com/angular/angular-cli`](https://github.com/angular/angular-cli) 找到。

该工具是一个命令行界面，用于创建新的 Angular 应用程序并在开发过程中生成代码。通过在命令行中执行几个简短、简单的命令，你就能创建新的组件、服务及其他常见文件。

你在命令行中与此工具交互时使用的主要命令是 `ng`。`angular-cli` 工具抽象了 `Webpack` 和 `Karma` 的使用，以及本章中涵盖的大量配置和工具。存储（store）和效果（effects）文件尚未包含在此工具中。此外，它还包含多个 npm 脚本，用于执行测试、构建和生产等各项任务。

## 本章小结

本章介绍了 Echoes Player (Lite) 应用程序所基于的模板代码。我们回顾了主要的构建工具，该工具编排所有文件，以帮助我们执行许多有用的操作，例如编写 TypeScript 并将其编译成一个捆绑的 JavaScript 文件。

我还介绍了此模板的目录和文件结构，指出了我们将添加 `ngrx/store` 和 `ngrx/effects` 的重要目录。

在下一章中，我们将深入研究使用 `ngrx/store` 库进行状态管理，并将其连接到一个组件。