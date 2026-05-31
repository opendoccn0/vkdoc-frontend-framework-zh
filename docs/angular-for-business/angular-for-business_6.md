# 升级 Angular

维护应用程序与最新 Angular 版本的兼容性，是任何使用这个强大平台的团队的关键职责。Angular 遵循六个月的发版周期，这使得持续更新项目成为必要。在撰写本文时，Angular 12 及更早版本已不再受支持。这意味着这些版本不再接收来自 Angular 团队的官方补丁、错误修复或安全更新。在关键项目中使用这些不受支持的版本，可能会使你的应用程序暴露于潜在的安全漏洞，并因未解决的错误而降低代码库的整体质量。

更新你的 Angular 版本不仅能减轻这些风险，还能带来诸多好处。这些好处包括获得最新的特性和改进、性能增强以及最新的安全更新。掌握 Angular 技术的前沿可以简化你的开发流程，促进更好的代码实践，并创建更加健壮和安全的应用程序。

然而，保持与 Angular 更新的同步看似艰巨，尤其是担心升级过程会破坏现有功能。幸运的是，Angular 团队在简化升级过程方面取得了重大进展，提供了全面的指南和工具来帮助开发者安全高效地迁移项目。通过紧跟这些更新，你将确保你的应用程序保持健壮、安全，并与不断发展的 Angular 生态系统中的最佳实践保持一致。



### 紧跟版本步伐

在 Angular 版本间顺利过渡的关键在于定期、及时地更新。如果你的项目版本严重滞后，更新过程将变得异常复杂。例如，直接将项目从 Angular 5 升级到 Angular 16 可能是一项复杂且颇具风险的操作。最佳实践是让你的项目保持最新，或者最多滞后于最新发布版本两个版本（即 n-2）。

Angular 团队将向后兼容性放在首位，这意味着大多数更新不会引入破坏性变更。当确实需要此类变更时，Angular 团队通常会提前两到三个版本发出警告。他们会利用这段时间来强调即将发生的变更，通常会将即将淘汰的功能标记为 **已弃用** (deprecated)，但在计划移除之前仍保持其可用性。这一流程为开发者提供了逐步调整代码库的时间，降低了突然进行潜在有害变更的风险。

因此，采用定期更新的策略有助于确保这些过渡不会让你措手不及。随着 Angular 版本的发布而定期更新，能使每次升级都成为一项小任务，而非艰巨工程。这种方法使你的团队能够持续将最新的功能、修复和改进纳入项目，从而提升应用程序的整体性能和稳定性。

只要不让你的项目落后太多，紧跟 Angular 的更新就是一项可控的任务。通过这样做，你可以利用最新的改进，同时确保你的应用程序保持健壮、安全并符合现代开发最佳实践。

### 动手实践

你可以使用本章概述的完全相同步骤来升级你自己的 Angular 项目。请记住，无论你迁移的具体版本是什么，操作流程都将是相似的。我们将演示从版本 12 到 16（跨越了四个主要版本）的升级——如果不进行广泛而细致的测试，这可能是你在一系列操作中希望尝试的最大胆的一步。

请记住，每个版本的变更都可能带来影响你项目的潜在变化。因此，尽管不同版本的步骤相似，但考虑升级的范围并规划充分的测试以确保无缝过渡仍然很重要。将本指南作为蓝本，根据你项目的具体需求进行调整，并始终将每次升级过程中的仔细测试放在首位。

### 官方升级指南

你知道吗，Angular 提供了官方升级指南？如果你还没有访问过该网站，请查看 [Angular 升级指南](https://update.angular.io/) 或直接访问原始 URL：[`https://update.angular.io/`](https://update.angular.io/)

### 我的项目

我将要升级的应用程序是我所著关于 Ionic 和 Angular 开发的书籍和课程中的展示项目。这是一个 Ionic 应用程序，采用响应式设计开发，可在桌面和移动平台上流畅运行。

此前，我已将应用程序更新到 Angular 12，然后暂停了一段时间的开发。现在，Angular 16 是当前版本（截至撰写本文时），我希望进一步更新应用程序以利用 Angular 的最新功能。

在升级之前，你可以通过此链接访问其公共 GitHub 仓库来了解该应用：[`https://github.com/walkingriver/at10dance-angular`](https://github.com/walkingriver/at10dance-angular)。

为了保持应用程序与 Angular 不断发展演进的特性同步，我决定将其升级到 Angular 16。这能确保应用程序继续高效运行，并充分利用 Angular 的前沿特性。

###### Angular 12.x 到 12.y

我做的第一件事是确保项目使用的是 Angular 12 的最新版本。

需要特别注意的是，Angular CLI 在更新过程中期望在干净的仓库上工作，这意味着你的项目中不应有未提交的更改。这背后的原因很简单：如果在升级过程中出现问题，如果你的所有更改都已提交，那么恢复到干净状态会容易得多。

另一个关键点是：在开始升级之前，确保你所有的 `npm` 包都已安装。Angular CLI 会检查你的 `node_modules` 以识别需要更新的内容。如果你没有安装所有包，它将无法清晰了解所需的更新。这可能会导致更新不完整或版本不匹配，继而引发后续错误。

本质上，一个干净且最新的仓库是成功、轻松升级的前提条件。在启动任何升级之前，始终确保你的代码库已完全提交，并且你的 `npm` 包已正确安装。

在确认仓库干净之后，我运行了以下命令：

```
ng update @angular/cli@12 @angular/core@12
```

该命令是要求 Angular CLI 将项目中的 `@angular/cli` 和 `@angular/core` 包更新到版本 12。

这是 Angular 更新过程中常见的第一步，因为通常你会希望确保 CLI 和核心框架的版本保持一致，然后再处理项目中的其他依赖项。

```
The installed local Angular CLI version is older than the latest stable version.
Installing a temporary version to perform the update.
✔ Package successfully installed.
Workspace extension with invalid name (defaultProject) found.
Using package manager: npm
Collecting installed dependencies...
Found 42 dependencies.
Fetching dependency metadata from registry...
Updating package.json with dependency @angular-devkit/build-angular @ "12.2.18" (was "12.2.13")...
Updating package.json with dependency @angular/cli @ "12.2.18" (was "12.2.13")...
Updating package.json with dependency @angular/compiler @ "12.2.17" (was "12.2.13")...
Updating package.json with dependency @angular/compiler-cli @ "12.2.17" (was "12.2.13")...
Updating package.json with dependency @angular/language-service @ "12.2.17" (was "12.2.13")...
Updating package.json with dependency @angular/common @ "12.2.17" (was "12.2.13")...
Updating package.json with dependency @angular/core @ "12.2.17" (was "12.2.13")...
Updating package.json with dependency @angular/forms @ "12.2.17" (was "12.2.13")...
Updating package.json with dependency @angular/platform-browser @ "12.2.17" (was "12.2.13")...
Updating package.json with dependency @angular/platform-browser-dynamic @ "12.2.17" (was "12.2.13")...
Updating package.json with dependency @angular/router @ "12.2.17" (was "12.2.13")...
Updating package.json with dependency typescript @ "4.3.5" (was "4.3.3")...
UPDATE package.json (1841 bytes)
✔ Packages successfully installed.
```

我明确指示 CLI 更新到 `@angular/cli` 和 `@angular/core` 的版本 12，这会将它们升级到该主版本的最新次要版本/修订版。

接着，我提交了更改。正如我所说，Angular 不会在未清理的工作仓库上进行更新。

```
git commit -am "Updated Angular to latest 12.x"
```

由于这是一个很小的次要版本升级，所以没有太多变化。Angular 的 schematics（代码生成器）没有检测到需要进行的代码更改。这种情况并非总是如此，我相信我们后面会看到。在这个时间点，以及每次升级之后，测试你的应用程序以确保一切按预期运行是个好主意。如果你有自动化测试，这一步将会容易得多。



###### Angular 12 到 Angular 13

从 Angular 12 升级到 Angular 13 时，将经历一次重大转变。此时，`Ivy`（Angular 最新的渲染管道和视图引擎）将成为强制性的选择。`Ivy` 自 Angular 9 起被引入作为默认渲染引擎，在包体积、调试、构建时间和类型检查方面带来了改进。虽然从第 9 版到第 12 版它是可选的，为开发者提供了充足的过渡时间，但直到 Angular 13，旧的 View Engine 才被完全淘汰。

因此，当你从 Angular 12 跃升至 13 时，也就意味着你承诺使用 `Ivy`。关键是要明白，在 Angular 12 之后，将无法再回退到 View Engine。这一转变既带来了机遇，也伴随着责任。你可以获得 `Ivy` 带来的进步，但同时也需要确保代码库与这个新引擎兼容。

升级到 Angular 13 意味着全心全意地拥抱 `Ivy`，因此，你应该彻底测试你的应用程序，以确保它在新的渲染引擎下按预期运行。

#### 将项目升级到 Angular 13

我使用以下命令将项目升级到 Angular 13：

```
ng update @angular/cli@13 @angular/core@13
```

此时，我遇到了第一个障碍。在更新的包安装阶段出现了错误。

```
The installed Angular CLI version is outdated.
Installing a temporary Angular CLI versioned 13.3.11 to perform the update.
✔ Package successfully installed.
Using package manager: 'npm'
Collecting installed dependencies...
Found 42 dependencies.
Fetching dependency metadata from registry...
Updating package.json with dependency @angular-devkit/build-angular @ "13.3.11" (was "12.2.18")...
Updating package.json with dependency @angular/cli @ "13.3.11" (was "12.2.18")...
Updating package.json with dependency @angular/compiler @ "13.4.0" (was "12.2.17")...
Updating package.json with dependency @angular/compiler-cli @ "13.4.0" (was "12.2.17")...
Updating package.json with dependency @angular/language-service @ "13.4.0" (was "12.2.17")...
Updating package.json with dependency typescript @ "4.6.4" (was "4.3.5")...
Updating package.json with dependency @angular/common @ "13.4.0" (was "12.2.17")...
Updating package.json with dependency @angular/core @ "13.4.0" (was "12.2.17")...
Updating package.json with dependency @angular/forms @ "13.4.0" (was "12.2.17")...
Updating package.json with dependency @angular/platform-browser @ "13.4.0" (was "12.2.17")...
Updating package.json with dependency @angular/platform-browser-dynamic @ "13.4.0" (was "12.2.17")...
Updating package.json with dependency @angular/router @ "13.4.0" (was "12.2.17")...
UPDATE package.json (1832 bytes)
npm ERR! code ERESOLVE
npm ERR! ERESOLVE could not resolve
npm ERR!
npm ERR! While resolving: at10dance@0.0.1
npm ERR! Found: @angular-devkit/build-angular@12.2.18
npm ERR! node_modules/@angular-devkit/build-angular
npm ERR! dev @angular-devkit/build-angular@"~13.3.11" from the root project
npm ERR! peer @angular-devkit/build-angular@">=0.800.0" from @ionic/angular-toolkit@2.2.0
npm ERR! node_modules/@ionic/angular-toolkit
npm ERR! dev @ionic/angular-toolkit@"².1.1" from the root project
npm ERR!
npm ERR! Could not resolve dependency:
npm ERR! dev @angular-devkit/build-angular@"~13.3.11" from the root project
npm ERR!
npm ERR! Conflicting peer dependency: @angular/compiler-cli@13.4.0
npm ERR! node_modules/@angular/compiler-cli
npm ERR! peer @angular/compiler-cli@"¹³.0.0 || ¹³.3.0-rc.0" from @angular-devkit/build-angular@13.3.11
npm ERR! node_modules/@angular-devkit/build-angular
npm ERR! dev @angular-devkit/build-angular@"~13.3.11" from the root project
npm ERR!
npm ERR! Fix the upstream dependency conflict, or retry
npm ERR! this command with --force or --legacy-peer-deps
npm ERR! to accept an incorrect (and potentially broken) dependency resolution.
```

让我们解析一下，看看能做些什么。似乎存在一些依赖问题。此时，我甚至无法运行简单的 `npm install` 而不遇到这些错误。

我通过使用 `npm install --legacy-peer-deps` 暂时绕过了这些错误。`--legacy-peer-deps` 标志是 `npm` 的一个特性，它会回退到 npm 6 版本的旧式同级依赖算法。在 npm v7 中，同级依赖的处理方式被更改为自动安装它们（而在 npm v6 及更早版本中，默认情况下不会安装）。这意味着，在 npm v7 中，如果存在不兼容的同级依赖，安装将失败。

`--legacy-peer-deps` 命令通过忽略同级依赖来规避这个问题，即使存在不兼容版本，也允许安装过程继续。当你试图解决冲突时，这个标志可以作为临时解决方案，但它不是长期修复方法。

为什么能起作用？本质上，这个命令之所以有效，是因为它绕过了 npm 7 采用的更严格的同级依赖解析规则，并恢复了 npm 6 的处理方式。这意味着它不会因为不兼容的同级依赖而中断安装过程。

然而，值得注意的是，不建议将此标志作为长期解决方案使用。它实际上会静默掉错误和警告，而这些错误和警告的存在是有原因的：帮助维护项目的兼容性和稳定性。如果依赖项彼此依赖某些特性或行为，忽略同级依赖可能会导致不可预测的行为、微妙的错误，甚至直接导致应用程序崩溃。

通常，最好解决冲突的根本原因。这可能包括将依赖项更新到彼此兼容的版本、寻找某些依赖项的替代方案，或者联系包维护者以解决兼容性问题。始终将 `--legacy-peer-deps` 选项视为最后的手段，并且即便如此，也仅用于短期修复。

#### 升级 Ionic 和其他依赖项

看来我还有一些较旧版本的 Ionic 和 Capacitor 也需要处理。虽然我原本打算在本文中忽略它们，但升级其他关键依赖项绝对是一个应该处理的情况，所以我现在就处理。我的猜测是，一旦这些依赖项更新，许多其他的依赖问题也会随之解决。

幸运的是，Ionic 可以通过 Angular CLI 进行更新。我知道 Ionic 已经到了第 7 版，但我会等到 Angular 更新到 16 再升级。

```
ng update @ionic/angular@6
```

此时，我的信心并不高。你或许也有同感，想知道自己的项目升级起来会有多糟糕。正如每次重大升级时都应该做的那样，我决定运行应用程序来看看效果。幸运的是，除了一些我注意到的拼写错误外，它运行正常。

###### Angular 13 到 Angular 14

在松了一口气之后，我提交了仓库的变更，然后让 CLI 将 Angular 从 13 升级到 14。希望不会再有意外情况，但如果出现了，我也会随时处理。

```
ng update @angular/cli@14 @angular/core@14
```

谢天谢地，这个命令完成了，没有出现任何依赖问题。然而，正如你将看到的，这是第一次需要 Angular 对项目本身进行更改的更新。



```text
当前安装的 Angular CLI 版本已过时。
正在安装临时版本的 Angular CLI 14.2.12 以执行更新。
✔ 软件包安装成功。
使用的包管理器：npm
正在收集已安装的依赖项...
发现 42 个依赖项。
正在从注册表获取依赖项元数据...
正在使用依赖项 @angular-devkit/build-angular @ "14.2.12"（原为 "13.3.11"）更新 package.json...
正在使用依赖项 @angular/cli @ "14.2.12"（原为 "13.3.11"）更新 package.json...
正在使用依赖项 @angular/compiler @ "14.3.0"（原为 "13.4.0"）更新 package.json...
正在使用依赖项 @angular/compiler-cli @ "14.3.0"（原为 "13.4.0"）更新 package.json...
正在使用依赖项 @angular/language-service @ "14.3.0"（原为 "13.4.0"）更新 package.json...
正在使用依赖项 @angular/common @ "14.3.0"（原为 "13.4.0"）更新 package.json...
正在使用依赖项 @angular/core @ "14.3.0"（原为 "13.4.0"）更新 package.json...
正在使用依赖项 @angular/forms @ "14.3.0"（原为 "13.4.0"）更新 package.json...
正在使用依赖项 @angular/platform-browser @ "14.3.0"（原为 "13.4.0"）更新 package.json...
正在使用依赖项 @angular/platform-browser-dynamic @ "14.3.0"（原为 "13.4.0"）更新 package.json...
正在使用依赖项 @angular/router @ "14.3.0"（原为 "13.4.0"）更新 package.json...
UPDATE package.json (1824 字节)
✔ 软件包安装成功。
**正在执行 '@angular/cli' 包的迁移**
❯ 从工作区配置中移除 'defaultProject' 选项。
将根据当前工作目录确定要使用的项目。
UPDATE angular.json (5630 字节)
迁移完成。
❯ 从浏览器和服务端构建器中移除 'showCircularDependencies' 选项。
迁移完成。
❯ 将工作区配置中的 'defaultCollection' 选项替换为 'schematicCollections'。
UPDATE angular.json (5647 字节)
迁移完成。
❯ 将 Angular 包的 'dependencies' 和 'devDependencies' 版本前缀改为 '^' 而非 '~'。
UPDATE package.json (1824 字节)
✔ 软件包安装成功。
迁移完成。
❯ 移除库项目辅助入口点中的 'package.json' 文件。
迁移完成。
❯ 将 TypeScript 编译目标更新为 'ES2020'。
UPDATE tsconfig.json (516 字节)
迁移完成。
**正在执行 '@angular/core' 包的迁移**
❯ 从 Angular 13 版本开始，`entryComponents` 不再必要。
UPDATE src/app/app.module.ts (584 字节)
迁移完成。
❯ 在 Angular 14 版本中，`Routes` 的 `pathMatch` 属性已被更新为两个有效选项的严格联合类型：`'full'|'prefix'`。
`Routes` 和 `Route` 变量需要显式类型，以便 TypeScript 不会将该属性推断为更宽松的 `string` 类型。
迁移完成。
❯ 从 Angular 14 版本开始，Forms 模型类接受一个类型参数，并且必须选择退出现有用法以保持向后兼容性。
迁移完成。
```

这些信息大多只是提示。你可以自行阅读这些消息，但我想指出以下几点：

-   将 `tsconfig.json` 中的目标从 `es2015` 更改为 `es2020`：`tsconfig.json` 文件中的 `target` 选项告诉 TypeScript 编译器，在将你的 TypeScript 代码转译成 JavaScript 时，应使用哪个 ECMAScript（定义 JavaScript 的标准）版本。通过将目标从 `es2015` 更改为 `es2020`，Angular 正在将你的项目更新为使用 ECMAScript 2020 规范中更现代的 JavaScript 特性。这可能包括可选链、空值合并等特性。这与 Angular 停止支持 Internet Explorer 的做法一致。

-   从 `app.module.ts` 中移除 `entryComponents` 数组：在 Angular 9 之前的版本中，`NgModule` 装饰器中的 `entryComponents` 数组用于定义在 HTML 模板中找不到的组件（即动态加载的组件）。随着 Angular 9 中 Ivy 编译器的引入，这个数组不再必要，因为 Ivy 可以根据需要编译和缓存这些组件，因此 Angular 会在更新过程中将其移除。

-   向 `angular.json` 中添加 `defaultProject: "app"`：`angular.json` 文件中的 `defaultProject` 选项用于指定，当 CLI 命令中未提供项目名称时，默认构建、提供等操作应针对哪个项目。通过设置 `defaultProject: "app"`，Angular 指定 `app` 项目应为默认项目。这在包含多个项目的工作区中尤其有用，因为它允许你运行 `ng serve` 或 `ng build` 等命令，而无需指定项目名称。

和之前一样，我再次确认了应用程序运行正常。然后，我提交了代码并检查了应用程序的行为。

###### Angular 14 到 Angular 15

接下来，我从 Angular 14 升级到 Angular 15。



```shell
ng update @angular/cli@15 @angular/core@15
已安装的 Angular CLI 版本已过时。正在安装一个临时的 Angular CLI 版本 15.2.9 以执行更新。
✔ 软件包安装成功。
使用包管理器：npm
正在收集已安装的依赖项...
找到 42 个依赖项。
正在从注册表中获取依赖项元数据...
正在更新 package.json 中的依赖项 @angular-devkit/build-angular @ "15.2.9"（原为 "14.2.12"）...
正在更新 package.json 中的依赖项 @angular/cli @ "15.2.9"（原为 "14.2.12"）...
正在更新 package.json 中的依赖项 @angular/compiler @ "15.2.9"（原为 "14.3.0"）...
正在更新 package.json 中的依赖项 @angular/compiler-cli @ "15.2.9"（原为 "14.3.0"）...
正在更新 package.json 中的依赖项 @angular/language-service @ "15.2.9"（原为 "14.3.0"）...
正在更新 package.json 中的依赖项 typescript @ "4.9.5"（原为 "4.6.4"）...
正在更新 package.json 中的依赖项 @angular/common @ "15.2.9"（原为 "14.3.0"）...
正在更新 package.json 中的依赖项 @angular/core @ "15.2.9"（原为 "14.3.0"）...
正在更新 package.json 中的依赖项 @angular/forms @ "15.2.9"（原为 "14.3.0"）...
正在更新 package.json 中的依赖项 @angular/platform-browser @ "15.2.9"（原为 "14.3.0"）...
正在更新 package.json 中的依赖项 @angular/platform-browser-dynamic @ "15.2.9"（原为 "14.3.0"）...
正在更新 package.json 中的依赖项 @angular/router @ "15.2.9"（原为 "14.3.0"）...
UPDATE package.json (1822 bytes)
✔ 软件包安装成功。
**正在执行 '@angular/cli' 包的迁移：**
❯ 移除与 Angular CLI 默认配置匹配的 Browserslist 配置文件。
迁移完成（未做任何更改）。
❯ 移除已导出的 `@angular/platform-server` `renderModule` 方法。
`renderModule` 方法现在已由 Angular CLI 导出。
迁移完成（未做任何更改）。
❯ 在 Karma 构建器主文件中移除不再需要的 require 调用。
UPDATE src/test.ts (459 bytes)
迁移完成（已修改 1 个文件）。
❯ 更新 TypeScript 编译器的 `target` 并设置 `useDefineForClassFields`。
这些更改仅用于 IDE 目的，因为 TypeScript 编译器选项 `target` 和 `useDefineForClassFields` 分别由 Angular CLI 设置为 `ES2022` 和 `false`。
要控制 ECMA 版本和功能，请使用 Browerslist 配置。
UPDATE tsconfig.json (584 bytes)
迁移完成（已修改 1 个文件）。
❯ 从 'angular.json' 中移除官方构建器不再支持的选项。
迁移完成（未做任何更改）。
**正在执行 '@angular/core' 包的迁移：**
❯ 在 Angular 版本 15 中，已移除 Router 中已弃用的 `relativeLinkResolution` 配置参数。
此迁移会移除 Router 配置对象中所有 `relativeLinkResolution` 字段。
UPDATE src/app/app-routing.module.ts (788 bytes)
迁移完成（已修改 1 个文件）。
❯ 自 Angular v15 起，`RouterLink` 包含了 `RouterLinkWithHref` 指令的逻辑。
此迁移将所有 `RouterLinkWithHref` 引用替换为 `RouterLink`。
迁移完成（未做任何更改）。
```

看起来很多，但仔细查看更改后发现，实际上改动并不多。有一点值得指出，它对 `tsconfig.json` 进行了修改：在 `compilerOptions` 部分的末尾添加了 `"useDefineForClassFields": false`。TypeScript 中的 `"useDefineForClassFields": false` 设置确保了类字段在构造函数调用之后才进行初始化。这对于那些在构造函数中使用依赖注入，并利用这些注入的依赖项来初始化类字段的 Angular 组件来说至关重要。

例如，考虑一个使用 `ActivatedRoute` 服务中的值来初始化类字段的 Angular 组件：

```typescript
@Component({
selector: "my-component",
template: `{{ name }}`,
})
export class MyComponent {
name = this.getName();
constructor(private route: ActivatedRoute) {}
getName(): string {
return this.route.snapshot.paramMap.get("name");
}
}
```

如果使用 `"useDefineForClassFields": true`，TypeScript 会尝试在 `route` 被定义之前初始化 `name`，从而导致错误。通过将 `"useDefineForClassFields"` 设置为 `false`，TypeScript 会在构造函数调用后初始化 `name`，确保在调用 `getName()` 时 `route` 已被定义。如果 Angular 团队没有做出这个决定，许多现有的 Angular 应用在升级到 Angular 15 及其更新的 TypeScript 版本时将会出错。之后，我再次检查了应用程序的行为。当我感到满意后，便提交了代码并继续前进。

### 从 Angular 15 升级到 Angular 16

最后，我让 CLI 从 Angular 15 升级到 Angular 16。

```shell
ng update @angular/cli@16 @angular/core@16
已安装的 Angular CLI 版本已过时。
正在安装一个临时的 Angular CLI 版本 16.1.4 以执行更新。
✔ 软件包安装成功。
使用包管理器：npm
正在收集已安装的依赖项...
找到 42 个依赖项。
正在从注册表中获取依赖项元数据...
正在更新 package.json 中的依赖项 @angular-devkit/build-angular @ "16.1.4"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/cli @ "16.1.4"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/compiler @ "16.1.5"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/compiler-cli @ "16.1.5"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/language-service @ "16.1.5"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/common @ "16.1.5"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/core @ "16.1.5"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/forms @ "16.1.5"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/platform-browser @ "16.1.5"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/platform-browser-dynamic @ "16.1.5"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 @angular/router @ "16.1.5"（原为 "15.2.9"）...
正在更新 package.json 中的依赖项 zone.js @ "0.13.1"（原为 "0.11.4"）...
UPDATE package.json (1822 bytes)
✔ 软件包安装成功。
**正在执行 '@angular/cli' 包的迁移：**
❯ 从工作区配置中移除 'defaultProject' 选项。
要使用的项目将由当前工作目录决定。
迁移完成（未做任何更改）。
❯ 将工作区配置中已移除的 'defaultCollection' 选项替换为 'schematicCollections'。
迁移完成（未做任何更改）。
❯ 更新 '@angular-devkit/build-angular:server' 构建器配置，以对非优化构建禁用 'buildOptimizer'。
迁移完成（未做任何更改）。
**正在执行 '@angular/core' 包的迁移：**
❯ 在 Angular 版本 15.2 中，守卫和解析器接口（如 CanActivate、Resolve 等）已被弃用。
此迁移会移除包含这些接口的导入和 'implements' 子句。
迁移完成（未做任何更改）。
❯ 从 Angular v16 开始，`@Component` 的 `moduleId` 属性已被弃用，因为它不再有任何作用。
迁移完成（未做任何更改）。
```

它没有对我的项目代码或配置做任何修改，这可以理解。虽然 Angular 16 增加了许多功能，但并没有移除或改变任何重要内容。不过，我确实想指出一件非常重要的事情，它在未来一两个版本中将会是一个问题。具体来说，是这样一条信息：

```
❯ 在 Angular 版本 15.2 中，守卫和解析器接口（如 CanActivate、Resolve 等）已被弃用。
```

Angular 中从基于类的守卫和解析器接口向函数式接口的转变，是行业内转向函数式编程的更广泛趋势的一部分，函数式编程具有以下几个优势：

-   **可测试性**：函数式代码通常更容易测试，因为它不依赖于外部状态。每个函数都是自包含的，接收输入并产生输出，没有副作用。


*   **简洁性**：函数式接口通常比基于类的接口更简单、更直接。它们不需要使用 `new` 关键字来创建实例，也不存在 `this` 上下文，而 `this` 往往是一个混乱的根源。
*   **摇树优化**：函数式代码更易于进行摇树优化，这是现代打包工具用于消除未使用代码并减少最终打包体积的一种过程。这有助于打造更小巧、更快速的应用程序。

在 Angular 的背景下，守卫和解析器转向函数式接口意味着你现在可以使用简单的函数而非类来定义它们。这能让你的代码更简洁、更易理解，并且可能更高效。然而，需要注意的是，虽然基于类的接口已被弃用，但为了确保向后兼容，它们在一段时间内仍会继续工作。你应该尽早规划迁移到新的函数式接口，以便利用其优势，并跟上 Angular 的发展步伐。我将在后续章节中对此进行更多讨论。

### 关于 Angular CLI 的说明

你可能已经注意到，每次 Angular 更新都以一条关于已安装 CLI 版本过时的消息开始。我全局安装的版本是 16.1.4，这是目前可用的最新版本。更新过程中显示此消息，是因为 Angular CLI 检测到当前安装的 CLI 版本与目标 Angular 版本之间存在版本不匹配。归根结底，这并不重要。Angular CLI 和 `ng update` 会做正确的事情。

### 总结

在本章中，我们探讨了定期更新 Angular 项目的重要性、其带来的好处，以及忽视更新可能存在的潜在陷阱。出于以下原因，定期更新你的 Angular 项目至关重要：

*   **安全性**：过时的版本可能存在未解决的安全漏洞，使你的应用程序面临潜在威胁。
*   **支持**：截至撰写本文时，Angular 12 及更早版本已不再受支持。这意味着如果你的应用程序运行在不受支持的版本上，你在寻求 bug 或问题帮助时可能会遇到困难。
*   **获取新功能**：每个新版本的 Angular 都会带来大量改进、增强和新功能，这些可以使你的开发过程更顺畅，并使你的应用程序更高效、性能更佳。
*   **性能提升**：较新版本的 Angular 通常包含优化和性能增强，这可以改善应用程序的整体性能和用户体验。

然而，如果你的项目更新严重滞后，可能会存在以下潜在陷阱：

*   **复杂的升级过程**：一次性跨多个主版本升级可能会变得复杂且耗时，通常需要大量测试和调试。
*   **已弃用的特性**：旧版本可能依赖于新版中已弃用的特性或 API。当这些被移除时，可能会导致应用程序发生破坏性变更。
*   **包兼容性问题**：较新的 Angular 版本可能与某些包的旧版本存在不兼容问题，这可能导致版本冲突，并使更新过程变得复杂。

通过定期更新你的 Angular 应用程序（理想情况下保持最新，或落后不超过 n-2 个版本），你可以减轻这些挑战。Angular 采用迭代更新方式，版本之间的破坏性变更很少，这使得更新成为一项可管理的任务。通过策略性的版本控制和频繁的测试，你可以利用最新的 Angular 功能，同时保持项目的安全性和高性能。在导航更新过程时，请记住始终保持仓库清洁、确保 npm 包已安装，并且拥有兼容的 Angular CLI 版本。虽然有解决包冲突的变通方法，例如 `npm install --legacy-peer-deps` 命令，但这些并非长期解决方案，及时解决这些问题至关重要。

最后，使用与你的 Angular 版本兼容的关联技术的适当版本（就像我对 Ionic 所做的那样），可以确保你的应用程序运行更顺畅。始终建议参考官方文档以了解这些规格的最新情况。保持 Angular 项目更新是维护一个安全、高效且高性能应用程序的重要组成部分，这个应用程序能够随着不断变化的 Web 开发生态系统持续发展和演进。虽然你的升级体验可能与我的不同，但我希望这些信息对你有所帮助。祝你一切顺利。

## 9. 独立组件

独立组件在 Angular 15.2 中作为开发者预览版引入，它标志着在简化开发过程方面迈出了重要一步。它们消除了对 `NgModule` 的需求，简化了开发者体验，使代码更加简洁清晰。这种新方法允许开发者直接在组件中指定依赖关系，而无需通过 `NgModule` 进行导航。

#### SCAM 模式

在独立组件出现之前，许多 Angular 开发者转向了一种被称为 SCAM 的模式。Angular 中的 SCAM 模式代表单一组件 Angular 模块（Single Component Angular Module）。这是一种设计模式，其中每个 Angular 组件都与它自己的 Angular 模块配对。SCAM 模式是为了应对与传统 Angular 模块组织相关的一些复杂性和挑战而出现的。在典型的 Angular 应用程序中，组件、指令和管道通常被分组到共享模块或特性模块中。虽然这种方法有其优点，但它可能导致在理解依赖关系、促进可重用性和优化性能方面面临挑战。SCAM 模式通过提供一种清晰简洁的方式来组织组件及其依赖关系，从而解决了这些挑战。它与现代开发实践以及迈向更模块化和可维护代码的趋势相一致。

### 独立组件简介

Angular 中的独立组件是一项较新的发展，旨在通过减少对 `NgModule` 的依赖来简化 Angular 应用程序的结构。虽然 SCAM 模式提供了一种将组件与其依赖项封装在一起的方法，但独立组件通过完全消除额外的模块需求，将这一概念推向了更远的层次。另一个使独立组件特别有吸引力的特点是它们能够增量式地采用。现有应用程序可以在没有任何破坏性变更的情况下拥抱这种新风格，从而提供平滑的过渡路径。此外，独立组件与现有的基于 `NgModule` 的库和依赖项兼容，允许开发者充分利用现有的 Angular 生态系统。独立组件的引入还带来了路由和懒加载的增强。更新后的路由 API 旨在与独立组件无缝协作，简化常见的懒加载场景，并消除对 `NgModule` 的需求。这不仅使代码更整洁，还提升了应用程序的性能。



#### 移除 `app.module.ts`

### 引导 Angular 应用

使用独立组件后，引导 Angular 应用也变得更加直接。开发者现在无需任何 `NgModule`，直接使用独立组件作为根组件即可完成应用引导。这进一步简化了应用结构，减少了样板代码。

库作者也会发现独立组件的优势。他们可以导出独立组件、指令和管道，在构建和分发库时拥有更大的灵活性。这种模式对于创建协同工作的指令集特别有用，例如轮播组件等逻辑单元。

独立组件还引入了新的依赖注入配置方式。环境注入器和独立注入器这两个概念提供了对依赖管理更精细的控制和灵活性。这种新的配置模式支持更高级的使用场景，并确保独立组件真正实现自包含，防止实现细节"泄漏"到应用的其他部分。

### 将 Angular 应用升级为独立组件模式

如果你希望将基于 `NgModule` 的应用迁移到独立组件模式，Angular CLI 提供了迁移方案来帮你完成大部分工作，我将在此演示具体过程。不过，我们很快会发现它并非万无一失。

我将继续上一章节的应用升级工作，将整个应用迁移到独立组件模式。我会展示具体步骤，但仅展示部分关键代码来帮助说明迁移过程。

#### 迁移准备

如果你想在自己的应用中跟着操作，请确保项目使用的是 Angular 15.2.0 或更高版本。我上一章刚将项目升级到 16，所以版本要求已满足。请确保项目构建无编译错误，且没有未提交的更改。另外，最好从干净的分支开始，我将在此处执行此操作以保存所有工作。

```
❯ git checkout -b standalone-migration
已切换到新分支 'standalone-migration'
```

#### 运行迁移脚本

我通过运行以下命令启动迁移，该命令提供了一些选项。这是一个多步骤过程，我将展示每个步骤及部分变更内容。我选择了第一个选项，将所有组件、指令和管道转换为独立模式。

```
❯ ng generate @angular/core:standalone
? 选择迁移类型: (使用方向键)
❯ 将所有组件、指令和管道转换为独立模式
移除不必要的 NgModule 类
使用独立 API 引导应用
? 项目中需要迁移的路径是？(./)
锥形示意图。自动迁移步骤已完成！锥形示意图。
重要！请手动验证应用构建和运行是否符合预期。
更多信息请参见 https://angular.io/guide/standalone-migration
更新 src/app/home/home.page.ts (402 字节)
更新 src/app/student-info/student-info.page.ts (2390 字节)
更新 src/app/roster/roster.page.ts (3071 字节)
更新 src/app/home/home.module.ts (423 字节)
更新 src/app/student-info/student-info.module.ts (521 字节)
更新 src/app/roster/roster.module.ts (437 字节)
更新 src/app/app.component.spec.ts (2218 字节)
更新 src/app/home/home.page.spec.ts (636 字节)
更新 src/app/roster/roster.page.spec.ts (650 字节)
更新 src/app/student-info/student-info.page.spec.ts (686 字节)
```

##### 审查变更

让我们来看看其中一个 Angular 组件，了解迁移脚本做了什么。我将仅展示名单页面组件的语义性变更。

**迁移前：**

```
@Component({
  selector: 'app-student-info',
  templateUrl: './student-info.page.html',
  styleUrls: ['./student-info.page.scss'],
})
```

**迁移后：**

```
@Component({
  selector: 'app-student-info',
  templateUrl: './student-info.page.html',
  styleUrls: ['./student-info.page.scss'],
  standalone: true,
  imports: [
    NgIf,
    IonicModule,
    FormsModule,
    AsyncPipe,
    JsonPipe,
  ],
})
```

起初，你可能会疑惑增加*更多*代码怎么会是好事。请记住我们将移除整个 `NgModule`，所以暂时请相信这个过程。

迁移为组件的元数据添加了 `standalone: true` 属性，将其标记为独立组件。同时还添加了 `imports` 数组，列出了该组件依赖的模块和指令等依赖项。独立组件需要告知 Angular 它们计划使用的其他组件和模块。这样做的好处是，通过在此处显式添加这些导入，Angular 的 tree-shaking 能够更智能地移除未使用的组件，从而可能减小打包体积。其中一些原本会在页面的 `ngModule` 或 `app.module.ts` 中导入，但这些文件很快都会被删除。

之后，我运行了应用和测试以确保一切正常。我可能过于谨慎，但在进行下一步之前，我还将更改提交到了 Git 仓库。

### 第二步：移除不必要的 `NgModule` 类

接下来，我需要移除不必要的 `NgModule` 类。使用独立组件后，我不再需要任何单独的组件模块，也不需要它们的单独路由模块。但是，我需要确保每个页面的路由已迁移到应用路由模块。

我一向乐观，尝试再次运行迁移脚本，这次选择第二个选项。

```
❯ ng generate @angular/core:standalone
? 选择迁移类型:
将所有组件、指令和管道转换为独立模式
❯ 移除不必要的 NgModule 类
使用独立 API 引导应用
? 项目中需要迁移的路径是？./
锥形示意图。自动迁移步骤已完成！锥形示意图。
重要！请手动验证应用构建和运行是否符合预期。
更多信息请参见 https://angular.io/guide/standalone-migration
无需任何操作。
```

这出乎我的意料，直到我仔细思考后才明白原因。正如我之前所说，我倾向于在 Angular 应用中使用 SCAM 模式，这个应用也不例外。显然，Angular CLI 的迁移功能不知道如何处理这种模式，这多少有些令人失望。

这意味着我必须手动处理。正如我之前提到的，我需要将每个页面的路由迁移到 `app-routing.module.ts` 中，然后直接删除每个组件的模块。

##### 路由

让我们看看应用路由在迁移前后的变化。

**迁移前：**

```
{
  path: 'home',
  loadChildren: () =>
    import('./home/home.module').then((m) => m.HomePageModule),
},
{
  path: 'student-info',
  loadChildren: () =>
    import('./student-info/student-info.module').then(
      (m) => m.StudentInfoPageModule
    ),
},
{
  path: 'roster',
  loadChildren: () =>
    import('./roster/roster.module').then((m) => m.RosterPageModule),
},
```

**迁移后：**

```
{
  path: 'home',
  loadComponent: () => import('./home/home.page').then((m) => m.HomePage),
},
{
  path: 'student-info',
  children: [
    {
      path: ':id',
      loadComponent: () => import('./student-info/student-info.page').then((m) => m.StudentInfoPage),
    }
  ]
},
{
  path: 'roster',
  loadComponent: () => import('./roster/roster.page').then((m) => m.RosterPage),
},
```

最初，我使用 `loadChildren` 方法来懒加载整个模块。替换为独立组件后，这不再必要，甚至变得不可行。因此，我改用 `loadComponent` 字段，其语法基本相同。通过文件名直接导入组件，这会返回一个 Promise。组件加载完成后，你可以在回调中以类型安全的方式获取组件本身。

这是一个细微的改变，但显著提升了代码的可读性，确保未来的开发者能够轻松理解。

完成这些更改后，我删除了所有现有组件的模块，并重新运行了应用。



### Ionic 6.x 警告

这是一本关于 `Angular` 的书，而不是 `Ionic`。不过，鉴于所讨论的应用使用了 `Ionic` 组件，我确实想指出我需要做的一项额外更改。

`Ionic 6` 通过使用 `environment` 注入器来支持独立组件。如果没有它，使用 `Ionic` 和独立组件的 `Angular` 应用将无法工作。其症状是应用除了白屏外不会渲染任何内容。

方便的是，修复方法会直接打印在浏览器控制台中。要修复它，你只需添加几行代码。

#### 修改前：`app.component.ts`

```
constructor(private platform: Platform, private students: StudentsService) {
this.initializeApp();
}
```

#### 修改后：`app.component.ts`

```
constructor(public environmentInjector: EnvironmentInjector, private platform: Platform, private students: StudentsService) {
this.initializeApp();
}
```

我将 `EnvironmentInjector` 对象添加到了应用组件的构造函数中。然后，在应用组件的 HTML 文件中，我使用 `Angular` 数据绑定将其插入到 `<ion-router-outlet>` 中。

#### 修改前：`app.component.html`

```

```

#### 修改后：`app.component.html`

```

```

> **注意**  
> `Ionic 7` 通过原生支持独立组件完全解决了这个问题。

### 步骤 3：使用独立 API 启动项目

作为最后一步，我使用独立 API 启动了项目。这意味着需要最后一次运行 schematics。

```
❯ npx ng generate @angular/core:standalone
? Choose the type of migration:
Convert all components, directives and pipes to standalone
Remove unnecessary NgModule classes
❯ Bootstrap the application using standalone APIs
? Which path in your project should be migrated? ./
锥形示意图。自动化迁移步骤已完成！锥形示意图。
重要！请手动验证您的应用是否按预期构建和运行。
更多信息请参见 https://angular.io/guide/standalone-migration。
DELETE src/app/app.module.ts
UPDATE src/main.ts (995 字节)
UPDATE src/app/app.component.ts (1159 字节)
UPDATE src/app/app.component.spec.ts (2198 字节)
```

让我们回顾一下它做了什么。

#### 修改前：`app.component.ts`

```
@Component({
selector: 'app-root',
templateUrl: 'app.component.html',
styleUrls: ['app.component.scss'],
})
```

#### 修改后：`app.component.ts`

```
@Component({
selector: 'app-root',
templateUrl: 'app.component.html',
styleUrls: ['app.component.scss'],
standalone: true,
imports: [
IonicModule,
NgFor,
RouterLinkActive,
RouterLink,
],
})
```

在 `app.component.ts` 中，schematics 向 `@Component` 装饰器添加了 `standalone: true` 属性。此外，必要的依赖项，如 `IonicModule`、`NgFor`、`RouterLinkActive` 和 `RouterLink`，被直接移入了组件的 `imports` 数组中。然后，schematics 完全删除了 `app.module.ts` 文件。

#### 修改前：`main.ts`

```
platformBrowserDynamic()
.bootstrapModule(AppModule)
.catch((err) => console.log(err));
```

#### 修改后：`main.ts`

```
bootstrapApplication(AppComponent, {
providers: [importProvidersFrom(BrowserModule, IonicModule.forRoot(), AppRoutingModule), { provide: RouteReuseStrategy, useClass: IonicRouteStrategy }],
}).catch((err) => console.log(err));
```

在 `main.ts` 中，schematics 没有使用传统的 `bootstrapModule` 方法通过模块启动应用，而是改为调用 `bootstrapApplication` 函数直接启动应用。在启动阶段，所需的提供者和配置被直接导入和集成。

### 这样工作吗？

自动升级代码很棒，但要有用，它还必须能正常工作。我用 `npm start` 启动了应用，并快速测试了它的功能。一切正常。

对迁移结果感到满意后，我提交了代码并推送到了我的 `GitHub` 仓库。

### 总结

在 `Angular` 中迁移到独立组件是一次重大的转变，但通过采用系统的方法，我确保了迁移成功。在每个阶段定期提交更改、运行测试并验证应用功能，使我对整个过程充满信心。我对结果感到满意，并且觉得我的代码库现在更加精简和易于维护，符合现代开发实践。

## 10. 理解你的服务 API

无论你是创建 API 还是使用 API，都必须理解它的所有含义。如果你是使用者，你有责任理解调用其各种函数会产生什么后果。如果你正在创建 API，你同样对你的使用者负有责任。我不会在这里详述所有规则，但会提及我在职业生涯中亲身经历的两个非常严重的问题。

### 使用者：了解你的 API 行为

这个故事发生在几年前。它虽然是个趣闻，但如果代码被部署到我们的生产服务器上，那可能会酿成悲剧。

几年前，我在审查一些使用 `LINQ to Entities` 的 `.NET` 代码。我看到了一行类似下面的代码：

```
var reservations = dataManager.Reservations()
.ToList()
.Where(res => res.GuestLastName == lastName);
```

作者的意图（用英文表述）是这样的：

*“获取所有客人姓氏与提供的姓氏匹配的预订列表。”*

任何使用过 `LINQ to Entities` 的人可能都能立即发现问题。默认情况下，`LINQ to Entities` 会在数据库上尽可能多地执行查询。然而，`ToList()` 调用（它甚至不是必需的）覆盖了这种行为。它导致查询立即执行，并将结果序列化为一个列表。然后这个列表被返回到方法链中，这时 `Where` 子句才被执行。

用英文表述，这个方法链的实际结果是：

*“获取数据库中所有预订的列表。一旦你把所有这些数据返回给我，再过滤这个列表，只保留那些姓氏匹配的记录。”*

我相信你能想象到，要求一个酒店预订系统返回其所有预订（没有任何约束）会返回大量的记录。你可能会认为这个问题会很快被发现。开发者在本地没有看到任何问题，因为本地开发数据库只包含几十条预订记录。这本身就是一个值得讨论的问题。

编写上述查询的一种正确方式是：

```
var reservations = dataManager.Reservations()
.Where(res => res.GuestLastName == lastName);
```

简单地移除 `ToList()` 方法会导致整个查询在数据库上执行。只有匹配的记录被返回给调用者。当然，仍然存在一些需要解决的问题，这些问题不仅需要理解 API，还需要理解数据库模式。

例如，返回所有匹配的记录可能没有意义。你可能希望将返回的数量限制在一个合理的大小，并对其余部分进行分页。`GuestLastName` 列可能也没有正确建立索引，这会导致对可能数百万条记录进行全表扫描。

重要的是，作为 API 的使用者，你有责任了解真正发生了什么。不要盲目地调用函数，然后期望最好的结果。你可能不想成为导致公司生产预订系统崩溃的那个人。



### 创作者们：请不要让你们的消费者崩溃

这事儿最近就发生在我身上。一个我已经用了好几个月的网络服务，突然开始返回错误，而不是有效的搜索结果。我发现这个问题，是因为我在测试环境中搜索时，总是习惯先搜自己的名字。我输入姓氏和名字首字母，这个操作从我开始使用这个服务起就一直有效。

在我们数十万人的数据库里，恰好有两个匹配结果，所以我用起来很方便。然而，这周它开始抛出"验证异常"了。显然，维护这个网络服务的人认为，如果按姓名搜索，每个字段至少要输入两个字母。我猜这可能是为了限制返回的数据量（见上文），但这并非最佳的处理方式。

他们还改了另一个搜索功能，要求必须提供邮政编码。同样，这次修改也毫无预警。坦率地说，如果他们需要限制返回的记录数，没问题。但我有一个请求：请提前告知你的 API 使用者！更好的做法是，创建一个带有新验证规则或必填参数的新搜索方法，弃用旧方法，并给使用者留出充足的迁移时间。这可以避免你的 API 消费者应用突然停止工作时，因找不到昨天还能用的代码今天为何突然失效，而导致系统在最后一刻发生故障。

### 总结

**如果你是 API 的使用者**

*   要了解如何使用 API。
*   理解所有可能的返回结果，并确保不会对 API 背后的任何服务造成过载压力。

**如果你是 API 的创建者**

*   要了解你的 API 是如何被使用的。
*   要构建能够自我保护的 API；不要返回"过大"的响应。
*   不要随意破坏你的 API 接口。

正如我之前所说，你肯定不想成为那个在周日早上搞垮生产系统的人。

---

## 11. RxJS：用还是不用？

在几年前的一个项目中，我正在将一个 AngularJS 应用重写为 Angular 10。在一次早期的代码审查中，有人对大量使用 RxJS 提出了一些担忧。我将在本章中尝试解决这些问题。特别值得注意的有以下几点：

*   RxJS 难以学习/阅读。
*   RxJS 难以测试。

### 难以学习

诚然，RxJS 的学习曲线比较陡峭。但话虽如此，熟悉它的使用通常只需要一周左右的时间。一旦你理解了基础知识，那些更冷门的操作符大多只是需要去查找的问题。有一个很棒的网站可以让这件事变得更容易，我就是从那里找到了下面用到的 `fromEvent` 和 `combineLatest` 操作符（[`https://rxjs.dev/operator-decision-tree`](https://rxjs.dev/operator-decision-tree)）。

### 难以测试

测试 Angular 本身往往就是一种令人沮丧的练习。关键在于知道该测试什么和不该测试什么，这是本书另一章的主题。

有些人会走极端，试图达到 100% 的代码覆盖率。我发现，超过 80-85% 的覆盖率通常是适得其反的。人们常常会编写脆弱（甚至无用）的测试，来试图达到某个神奇的覆盖率数字。

假设你从一开始就编写可以测试的代码，那么 RxJS 并不比 Angular 更难测试。但情况并非总是如此，尤其是当你试图一次性用 RxJS 做太多事情时。我的策略是创建那些只做一件我可以用注释解释清楚的事情的可观察对象。例如：

*   将输入事件转换为搜索词流。
*   在选择变更时调用网络服务。

这类可观察对象编写和测试起来都相当直接。更重要的是，它们也易于阅读和修改。

### 代码实现

我们讨论的代码包含一个带有搜索功能的自定义下拉列表。其理念是，你可以绑定一个很长的项目列表，然后要么选择一个，要么按名称搜索一个。该组件会触发一个自定义 DOM 事件 `selected-changed`，以表明用户做出了新的选择。

这个下拉列表代表了一个"商店"列表。每当选中一个商店，应用就需要发起一个网络请求，来加载与该商店关联的产品。

尽管它的呈现和行为都像 HTML `<select>` 标签，但它实际上并不包含 `<select>` 元素。幸运的是，这最终被证明是无关紧要的。

第一个挑战是要弄清楚触发的是什么事件。文档显示我可以使用 `(selected-change)="storeChange($event)"`，所以我把它连接起来，看看事件是什么样的。这似乎正是我所期望的：一个自定义的 DOM 事件。

下一步是创建一个我可以订阅的可观察对象。我创建了一个组件变量，通过 Angular 的 `@ViewChild` 装饰器来订阅这个事件。

```typescript
@ViewChild('storeList') storeListDropdown: ElementRef;
```

这引出了下面这段小代码：

```typescript
this.storeChanged$ = fromEvent(this.storeListDropdown.nativeElement, "selected-changed").pipe(
  tap((x) => {
    console.log(x);
  })
);
```

现在我可以验证我是否真的能订阅这些自定义事件。一个快速的测试表明，我确实可以。第一个障碍已清除。

### 发起服务调用

接下来，我需要获取新选中的值，并用它来发起一个服务调用。由于各种原因，我不能在这里展示实际的调用，但我认为可以展示足够的内容来阐明我的观点。

#### 我只关心选择事件

用户有可能什么都不选，在这种情况下我就不想发起服务调用。所以我在可观察对象的管道中添加了一个过滤器，以确保我只处理选择事件。

```typescript
this.storeChanged$ = fromEvent(this.storeListDropdown.nativeElement, "selected-changed").pipe(
  filter((x) => x.detail?.value?.length),
  tap((x) => {
    console.log(x.detail.value[0].value);
  })
);
```

这样一来，我就可以确认它只在用户选择某个选项时触发。还有一个用例是，如果用户什么都没选，就清除结果，但这目前并不重要。

#### 发起网络调用

接下来就是发起网络服务调用。我修改了 `tap` 函数，用来设置一个存储所选内容的组件变量，然后添加了一个 `switchMap` 来调用一个封装了实际 HTTP 调用的 Angular 服务。现在它看起来像这样：

```typescript
this.storeChanged$ = fromEvent(this.storeListDropdown.nativeElement, "selected-changed").pipe(
  filter((x) => x.detail?.value?.length),
  tap((x) => {
    this.selectedStore = x.detail.value[0].value;
  }),
  switchMap((x) => this.getProducts(this.selectedStore))
);
```

我可以省略 `tap`，将变量赋值和服务调用都放在 `switchMap` 操作符内部。我最终可能会这样做，但目前我喜欢每个步骤在视觉上被分开的方式。

### 实现搜索过滤器

在这个项目中，一个"商店"可能返回零个到成百上千个产品。每个记录都很小，所以目前我们将产品的过滤完全放在客户端进行。为此，UI 提供了一个搜索框。在搜索框中输入任何内容，都应该导致记录被过滤为与输入值匹配的记录。这需要另一个可观察对象，我将完整地展示它。

```typescript
this.searchFilterChanged$ = fromEvent(this.searchBox.nativeElement, "input").pipe(
  // tslint:disable-next-line: no-magic-numbers
  debounceTime(300),
  map((_) => {
    this.searchFilter = this.searchBox.nativeElement.value;
    return this.searchFilter;
  }),
  distinctUntilChanged(),
  startWith("")
);
```

如你所见，我从一个 HTML `input` 事件创建了一个可观察对象。该事件在文本框每次发生变化时都会触发。然后这个数据流被送入另一个 RxJS 管道，以执行以下操作。



#### 排版后的内容

-   observable 被“防抖”处理，因此任何值的发出都会延迟 300 毫秒。这可以防止用户在输入时事件来得太快。
-   `distinctUntilChanged` 运算符确保只发送值的变化。换句话说，如果用户快速连续重复按下空格键和退格键，导致文本框的值没有变化，我的代码将永远不会看到该事件。这种情况不太可能，但有可能。
-   在 `map` 内部，我将 `<input>` 元素的值赋给一个名为 `searchFilter` 的组件变量，并返回该值。这成功地将事件转换为一个字符串，稍后我可以将其用作搜索值。
-   最后一个运算符是 `startWith('')`，这将在后面变得很重要。它用一个空字符串值初始化 observable 流。

##### 分页器组件

我的最后一个组件是另一个用于处理分页的自定义组件。正如我所说，Web 服务的结果可能包含数千条记录，所以我希望为用户提供一种简单的方式来翻阅这些结果。与我的其他自定义组件一样，它也会触发一个名为 `nav-selected` 的 `CustomEvent`。我再次使用了 `fromEvent`，并以与第一个组件类似的方式设置它。

```typescript
this.pagerChanged$ = fromEvent(this.pager.nativeElement, "nav-selected").pipe(
  map((x) => x.detail.currentPage),
  startWith(1)
);
```

这是其中最简单的。在其 `pipe` 内部，我将自定义事件中的详情映射为用户选择的页面。同样，我用一个默认值启动流。

#### 整合它们

为什么我要经历这些，而不是简单地使用 Angular 的事件绑定？这就是原因。现在每个事件都是其独立的事件流，它们可以很容易地使用 RxJS 运算符 `combineLatest` 进行组合。该运算符接受一个 observable 数组作为输入，并返回一个单一的 observable。顾名思义，当它的任何一个输入 observable 的值发生变化时，这个 observable 就会触发。每当发生这种情况时，订阅者都会获取其每个组成 observable 的最新值。这个运算符的注意事项是，直到其输入数组中的每个 observable 至少触发一次，它才会发出事件。这就是为什么我之前的每个 observable（第一个除外）都使用 `startWith` 来设置一个初始值。商店下拉菜单不需要，因为除非用户选择了一个商店，否则没有理由做任何事情。

这在实践中是如何运作的？每当用户选择新商店、更改搜索过滤器或在分页器上选择新页面时，我的订阅者都会获取这三个 observable 中每一个的最新值。代码如下：

```typescript
this.filteredProducts$ = combineLatest([
  this.storeChanged$,
  this.searchFilterChanged$,
  this.pagerChanged$
]).pipe(
  map(([products, search, page]) => this.filterProducts(products, search, page))
);
```

在 `map` 运算符内部，你可以看到来自 observable 数组的每个值都被传递到其箭头函数中。我将这些值传递给组件上一个名为 `filterProducts` 的纯函数。此函数处理 `products` 数组上的过滤和分页，以返回一个新的产品数组。请记住，`combineLatest` 的返回值（赋值给 `this.filteredProducts$`）本身就是一个 observable。这一点对于后续步骤很重要。

#### 模板内部

由于这三个独立的 observable 组合成了一个单一的 observable，因此将其结果绑定到模板几乎是轻而易举的。在我的 HTML 模板中，我在一个 HTML `<table>` 标签内有以下标记。
```html
<tr *ngFor="let product of filteredProducts$ | async">
  ...
</tr>
```
通过使用 Angular 的 `async` 管道，我永远不需要订阅或取消订阅该 observable。Angular 为我处理了所有这一切。每当三个源 observable 中的任何一个发生变化时，表格都会更新以反映这些变化。

#### 这种方法的好处

我走上使用 RxJS 处理用户事件这条路，是因为我想隔离每个事件，并对其消费者隐藏不相关的细节。通过使用 `fromEvent`，我可以调整和修改每个事件，以独立于其他事件获得我正寻找的确切行为。这样一来，使用 `combineLatest` 创建的最终 observable 不需要额外的操作。我可以将值传递给一个纯函数，以获取要显示的确切数据，然后使用简单的 `*ngFor` 和 `async` 管道绑定该数据。独立测试每个 observable 流也变得几乎毫不费力。不过，我最喜欢这种方法的地方在于它的可扩展性。当我第一次编写这段代码时，我只有自定义下拉菜单和用于搜索的文本输入框。一切正常运行后，我决定添加自定义分页控件。结果是，我能够包含分页器，设置并测试其自定义事件，然后通过将其添加到输入数组，简单地将其接入 `combineLatest` 运算符。接着，我把它作为输入添加到我的 `filterProducts` 函数中。

#### 他人怎么看？

我与一些我认为是专家的人（包括团队内外）核实了我的理念。以下是我收到的一些回复（主要是转述）：

-   “那段代码太棒了！”
-   “对我来说，这是在简单性（Angular 的事件绑定）和强大性（RxJS 的 `fromEvent`）之间的权衡。在大多数情况下，我只需要简单的事件绑定。一旦你尝试做一些特殊的事情（防抖、过滤、延迟等），就使用 RxJS。”
-   “Observable 是一颗难以下咽的药丸。如果你明白为什么要使用它（同步/异步感觉相同、数据的纯函数管道、确定性、更容易进行单元测试），那很好。否则，将其隐藏在 Model 层中，以便开发者可以在其他地方远离它们。”
-   “我挣扎了很长时间去理解 RxJS（仍然没有掌握所有东西），但一旦我有了一个用例，使用这个库就是顺理成章的事。”
-   “每次我不得不接触 rxjs 代码，对我来说都是一个主要的 PITA（痛点）和 bug 来源。不管我读了多少 rxjs 教程，我都笨到无法理解它。”

有趣的是，一些人建议学习使用 NgRx 进行状态管理可能比原始的 RxJS 学习曲线更低。我的经验恰恰相反。最后，我建议你为工作选择最佳的工具。如果这意味着为了学习 RxJS 而稍微走出你的舒适区，那就这样吧。你之前看到的所有内容，从头到尾大约花了三天时间才搞定，包括我没有展示的单元测试。当我开始时，对我最终使用的这些 RxJS 运算符几乎一无所知。

### 总结

在本章中，我们探讨了在 Angular 项目中使用 RxJS 的关键考量。虽然 RxJS 学习曲线陡峭，但通过约一周的集中学习是可以掌握的。我还推荐了一个“决策树”来帮助你浏览其运算符。在 Angular 中进行测试可能很复杂，但将 RxJS 加入其中并不一定会使测试变得更复杂。关键在于编写可测试的代码并追求有意义的代码覆盖率，而不是追求 100% 的代码覆盖率。我们通过具体的示例演示了如何有效地使用 RxJS。这包括创建自定义下拉菜单、管理选择、进行 Web 服务调用以及实现搜索过滤器。本章的亮点是使用 `combineLatest` 运算符来合并多个 observable，使你的代码更易于维护且更高效。

## 12. Angular 中处理输入属性变化的最佳实践



### 属性设置器 vs `ngOnChanges` 的利弊分析

作为 Angular 开发者，我们经常面临的一个挑战是如何处理组件中输入属性的变更。有多种不同的方法可供选择，本章我们将分析使用属性设置器与 `ngOnChanges` 生命周期钩子的利弊，并提供一些指导原则，帮助您为项目选择最佳方案。

最近一条关于 Angular 中 `@Input()` 变更的推文引发了大量讨论。这条推文获得了足够的关注和讨论，我认为有必要将这些观点和建议整理汇总到一处。在撰写本文时，我仍未确定个人更偏好哪种方法，不过我会分享在这个具体应用中我实际采用的做法。

#### 引发讨论的场景

我编写了一个 Angular UI 组件，用于展示一组按钮集合。该组件不关心也不知道按钮的具体内容，它只需确保一次仅有一个按钮被选中，并在选中项发生变化时触发事件。

为简化说明，以下是该组件的一种可能用法。请将其视为以"胶囊按钮"形式实现的"单选按钮"，如图 12-1 所示。

![](img/600283_1_En_12_Fig1_HTML.jpg)

三个单选胶囊按钮。从左至右，标签分别为 morning、afternoon 和 evening。其中 evening 按钮处于高亮状态。

**图 12-1** 单选"胶囊"按钮

我想重点指出的是每个按钮上方的标签文字。在开始实现这个组件时，我发现项目中已有一个实现大部分功能的现有组件，但它不支持这些标签文字。图 12-2 展示了没有标签按钮的示例。

![](img/600283_1_En_12_Fig2_HTML.jpg)

五个不带标签文字的按钮，分别标记为 8 AM、9 AM、10 AM、11 AM 和 12 PM。

**图 12-2** 不带标签文字的按钮

当我为组件添加标签支持时，发现需要增加上边距以防止标签与上方内容重叠。但这却破坏了没有标签按钮的间距布局。于是我决定，或许可以引入一个类，在有按钮包含标签时自动添加上边距。

#### 支持使用 `ngOnChanges` 的理由

起初，我只是在新建的 `ngOnChanges` 函数中直接编写所需代码，每当输入属性变化时就重新计算值。

```
// 当 selectableTimes 输入属性变化时，检查是否存在标签，若发现则设置局部变量
ngOnChanges(changes: SimpleChanges) {
  if (changes.selectableTimes) {
    this.hasCaptions = this.selectableTimes.some(
      (selectableTime) => selectableTime.caption
    );
  }
}
```

这段代码能正常工作，但随后我意识到使用设置器可能更合理。于是我立即发布了前面提到的推文，征求他人的意见。

一位评论者建议使用 `ngOnChanges`，理由是"在设置器中写业务逻辑很奇怪"。Igor 强烈主张使用 `ngOnChanges`，甚至通过另一条推文附上了示例代码。他警告说，如果设置器需要读取其他输入属性，就不应使用，这一点我之前从未考虑过。我的用例虽然不涉及此情况，但确实值得铭记。

观点不断涌现。Josh 表示：*凡是需要更新计算值或基于多个输入做出响应的情况，我都会使用 `ngOnChanges`。例如，构建一个带最小/最大值输入的滑块……在 `ngOnChanges` 中将最小/最大值转换为数字，并验证范围。*

Ryan 支持在我的用例中使用 `ngOnChanges`，他认为应该"为输入使用`OnChange`，因为它更直观且更正确。我通常只对表单控件别名等简单场景使用设置器。"言下之意，由于我要根据变化计算其他值，将其作为"变更"事件的一部分更合理。

Rob 的另一个建议是使用 `ngOnChanges` 来更新内部可观察对象，再通过 `async` 管道绑定到模板。他虽未提供示例代码，但我猜想应该是通过内部 RxJS `Subject` 触发新值。

#### 处理 Angular 输入属性变更的最佳实践

##### 支持使用设置器的理由

尽管有上述观点，我仍决定尝试使用设置器，看看其代码风格或体验是否更好。使用属性设置器后，我可以在输入值变化时直接执行额外逻辑。坦率地说，这与 `ngOnChanges` 代码差异不大，唯一区别是无需通过条件判断来确认哪个属性发生了变化。

```
@Input()
set selectableTimes(value: SelectableTime[]) {
  this._selectableTimes = value;
  this.hasCaptions = value.some(
    (selectableTime) => selectableTime.caption
  );
}
```

##### 其他人的看法是什么？

许多人只回复了"设置器"三字，未加解释。这没问题，正合我意。部分人补充说设置器看起来更整洁，因为使用 `ngOnChanges` 时必须通过条件判断来精确确定变化内容。

Ashish 更倾向于在此场景使用设置器，主要原因是"省去了判断变化内容的额外检查……且代码可读性更高，意图更清晰。"Aissaoui 指出，设置器只针对特定输入变化触发，而 `ngOnChanges` 会在所有输入变化时触发。这种模式在偏爱设置器的开发者中颇为一致。

##### 需要考虑多少个输入属性？

Ben 指出，选择哪种方法可能取决于组件拥有的输入属性数量。他补充道："设置器的触发顺序可能无法预测……如果需要控制多个输入的执行顺序，或需要同时获取多个输入的值，则应使用 `ngOnChanges`。"这一警告也得到了其他人的重复。

##### 使用组件存储

Jason 建议完全不使用输入属性，而采用某种组件存储方案。事实上，建议使用组件存储的回复数量可能已超过其他所有建议的总和。对于我简单的用例来说，这显然是过度设计了。

##### 属性变更通知？

正如 Rob 指出的，这似乎是 Angular 缺失的一项功能。Jay 介绍了[他构建的一个 npm 包](https://www.npmjs.com/package/%2540trellisorg/update)（[`www.npmjs.com/package/@trellisorg/update`](http://www.npmjs.com/package/%2540trellisorg/update)）来填补这一功能空白。他描述道："该包提供了一个装饰器（`@Update`），允许你拦截类中属性的赋值操作，然后调用可注入对象上的某个函数来更新它。"

这似乎是一个优雅的解决方案。如果我将来需要更广泛地使用这类功能，可能会尝试使用它。



### Observable 输入

有人提出，我们可以对输入使用 `Observable`，然后直接在组件内部通过管道进行额外处理，生成的 `Observable` 无需额外操作即可在模板中的任何位置使用。对于包含应用上下文逻辑的组件，我会考虑这种方法，但在此例中，我构建的只不过是一个可复用的组件，因此我不想将这类智能逻辑内建其中。

### 我的解决方案

我最终决定怎么做？如果回顾我的用例，它足够简单，以至于我可以选择上述任何一种方案。但最终，我决定一个都不选。

我意识到宿主组件在*编译时*就已掌握所有必要信息，因此它最有资格决定何时添加这个额外的 CSS 类。

```
@Input() showCaptions: boolean;
```

我的最终代码只是为组件添加了一个新的 `@Input`，由组件的使用者设置。这样我就可以移除所有额外的逻辑，交付一个更简洁的组件。

### 总结

在 Angular 组件中处理输入属性变更时，仔细选择最佳方法非常重要。虽然属性 setter 和 `ngOnChanges` 生命周期钩子各有优缺点，但我们也可能过度思考问题，最终不必要地把解决方案复杂化。

如果你发现自己难以决定哪种方法最适合你的用例，退一步思考更简单的解决方案是否足够，可能会有所帮助。请记住，关键是选择一种对你和你的团队来说有效、可维护且易于理解的方法。

