# 17. 部署与持续集成

在本章中，我们将探讨将 React 应用从开发阶段推向生产环境所需的关键步骤。部署不仅仅关乎托管应用；它涉及优化应用性能、确保安全性，并将其部署到满足业务需求的平台上。持续集成和持续部署（CI/CD）通过自动化测试、构建和部署流程，进一步增强了这一过程，确保应用在整个生命周期中的稳定性和效率。

部署 React 应用涉及多个考量因素。首先，开发者必须通过`压缩资源`、`高效打包代码`以及运用`懒加载`等技术来优化应用性能。优化完成后，需使用环境变量为生产环境配置应用，以安全地处理敏感数据。这些步骤确保应用为顺利、高效的部署做好准备。

选择正确的部署平台是另一个关键步骤。`Netlify`、`Vercel` 和 `AWS Amplify` 等平台为托管 React 应用提供了无缝集成。这些平台支持自定义域名配置、HTTPS，并提供针对现代 web 开发需求量身定制的独特功能。本章将深入探讨在这些平台上部署 React 应用的具体细节，为开发者提供针对不同托管场景的实用知识。

持续集成和持续部署对于维护现代应用不可或缺。通过自动化测试、构建和部署代码等重复性任务，CI/CD 流水线提升了开发速度并确保了稳定性。使用 `GitHub Actions` 等工具设置 CI/CD 流水线，使团队能够在成功构建和测试后自动部署应用，从而减少人工操作并降低错误率。

部署后的维护同样至关重要。`Sentry` 和 `LogRocket` 等监控工具有助于追踪应用性能并在生产环境中发现问题。设置警报和仪表盘可确保开发者能够快速响应错误或性能瓶颈，从而维持高质量的用户体验。

在本章结束时，开发者将全面了解如何在生产环境中准备、部署和维护 React 应用，以及如何自动化这些流程以实现高效性和可靠性。

## 为部署准备 React 应用

部署 React 应用不仅仅涉及托管；还需要优化应用性能、配置环境变量，并生成可用于生产环境的构建版本。恰当的准备工作能确保应用平稳高效运行，满足生产要求。

### 针对生产环境进行优化

优化是确保应用为用户快速高效加载的关键步骤。可实施以下几种策略来实现这一点：

1. **代码压缩**：压缩 JavaScript 和 CSS 文件可减小其体积，从而加快加载速度。`Webpack` 和 `Vite` 等工具会在构建过程中自动处理此操作。压缩会去除代码中不必要的空格、注释及其他非必要元素。

2. **Tree Shaking**：此过程从最终打包文件中移除未使用的代码。通过消除死代码，Tree Shaking 确保仅包含所需组件，从而减小打包体积。此技术在使用 `Lodash` 等模块化库时尤为有效。

3. **懒加载**：为了增强性能，组件应在需要时才动态加载。React 通过 `React.lazy()` 和 `Suspense` 提供了对懒加载的内置支持。例如，列表 17-1 演示了如何懒加载一个组件以最小化初始加载时间。

4. **图片优化**：优化后的图片能显著提升性能。使用如 WebP 等压缩格式可在不牺牲质量的情况下减小图片体积。此外，图片的懒加载确保仅在用户视口中的图片被初始加载，进一步加快应用速度。

```jsx
import React, { Suspense } from "react";
const LazyComponent = React.lazy(() => import("./LazyComponent"));
const App = () => {
  return (
    <Suspense fallback={<div>Loading...</div>}>
      <LazyComponent />
    </Suspense>
  );
}
export default App;
```
列表 17-1
懒加载一个 React 组件

### 设置环境变量

环境变量对于在不同环境（开发、预发布、生产）中安全高效地管理应用配置至关重要。这些变量通常存储在 `.env` 文件中，以避免对 API 密钥等敏感信息进行硬编码。以下是一个 `.env` 文件的示例：

```
REACT_APP_API_URL=https://api.example.com
REACT_APP_API_KEY=your-secret-api-key
```

在 React 中，环境变量必须以 `REACT_APP_` 为前缀，才能在应用内被访问。列表 17-2 演示了如何在应用代码中使用环境变量。如果你添加或更新了环境变量，必须重启 React 开发服务器（`npm start` 或 `yarn start`）。

```javascript
const apiUrl = process.env.REACT_APP_API_URL;
fetch(`${apiUrl}/endpoint`)
  .then((response) => response.json())
  .then((data) => console.log(data));
```
列表 17-2
在 React 中使用环境变量

### 创建构建版本

准备部署应用的最后一步是创建一个可用于生产环境的构建版本。此构建过程通过应用压缩、打包及其他性能增强措施来优化应用。要生成生产构建，请使用以下命令：

```
npm run build
```

此命令会创建一个包含可部署静态文件的 `build/` 目录。这些文件包括优化后的 `index.html`、JavaScript 包以及运行应用所需的其他资源。图 17-1 描述了构建目录的预期文件夹结构。

![](img/637644_1_En_17_Fig1_HTML.jpg)

展示了一个 web 项目的目录结构。根文件夹 "build" 包含 "index.html" 和 "asset-manifest.json" 文件。它还包含一个 "static" 文件夹，该文件夹下进一步包含 "css"、"js" 和 "media" 子文件夹。

图 17-1

构建目录结构

此文件夹结构包含了将 React 应用部署到托管平台所需的一切。

通过遵循这些步骤，开发者可以确保其 React 应用得到优化、安全，并准备好部署到生产环境中。在下一节中，我们将探讨各种部署平台及其托管 React 应用的具体配置，以高效地完成部署。接下来，让我们进入部署平台部分以完成整个过程。

## 部署平台

在准备好用于生产环境的 React 应用之后，下一步是将其部署到托管平台。选择合适的部署平台对于确保可扩展性、性能以及管理便捷性至关重要。本节将探讨流行的部署平台，每个平台都针对不同的用例量身定制，并提供部署 React 应用的分步指南。

### 流行的部署平台

1. **Netlify**：`Netlify` 是一个功能强大且易于使用的平台，用于部署现代 Web 应用程序。它与 Git 仓库无缝集成，可实现自动构建和部署。`Netlify` 开箱即用地支持无服务器函数、自定义域名和 HTTPS，使其成为开发者中的热门选择。

2. **Vercel**：`Vercel` 专门针对 React 应用程序进行了优化，并提供每次提交的预览 URL、无服务器函数和快速的全球内容交付等功能。对于需要动态更新和实时协作的应用程序来说，这是一个极佳的选择。

3. **AWS Amplify**：`AWS Amplify` 是一个可扩展的托管平台，内置了 CI/CD 功能。它与其它 AWS 服务深度集成，非常适合需要后端集成或采用云原生方法的应用程序。

### 部署到 Netlify

`Netlify` 简化了部署流程，当代码推送到关联的 Git 仓库时，它会自动构建和部署应用程序。请按照以下步骤部署你的 React 应用程序：

1. **将代码推送到 Git 仓库**

   确保你的 React 应用程序托管在 `GitHub`、`GitLab` 或 `Bitbucket` 等 Git 平台上。

2. **将仓库链接到 Netlify**

   创建一个 `Netlify` 账户并将你的 Git 仓库链接到它。`Netlify` 会自动检测仓库并导入你的项目。

3. **设置构建命令和发布目录**

   在设置过程中，将构建命令指定为 `npm run build`，将发布目录指定为 `build/`。

4. **自动部署**

   `Netlify` 会在每次提交到仓库后自动构建和部署你的应用程序。这种工作流程确保你的在线应用程序始终是最新的。清单 17-3 展示了 `Netlify` 的构建设置。

```
Build Command: npm run build
Publish Directory: build/
```
清单 17-3
Netlify 构建设置

### 部署到 Vercel

`Vercel` 是另一个用于托管 React 应用程序的优秀平台。它提供了一个简单的 CLI 工具，可在几分钟内部署应用程序。

1. **安装 Vercel CLI**

   使用 `npm` 在机器上全局安装 `Vercel CLI`：

2. **部署应用程序**

   导航到你的项目目录并运行 `vercel` 命令：

```
npm install -g vercel
```

3. **按照提示操作**

首次运行 `Vercel` 时，如果尚未登录，它会提示你登录。接着，它会要求你选择项目范围，允许你在个人账户或团队之间进行选择。最后，`Vercel` 会自动检测你的项目类型（例如 React）并相应配置部署设置。

## 4. 访问你的在线应用程序

部署完成后，`Vercel` 会为你的应用程序提供一个在线 URL，该 URL 会随着每次新提交而动态更新，例如 [`https://your-project.vercel.app`](https://your-project.vercel.app)。清单 17-4 展示了 `Vercel` 的构建设置。

```
vercel
npm install -g vercel
vercel
```

清单 17-4 部署到 Vercel

将你的 React 应用程序部署到这些平台可以确保以最小的投入获得可靠且专业的托管环境。`Netlify` 和 `Vercel` 都对开发者友好，并且自动化了大部分部署流程，而 `AWS Amplify` 则为高级用例提供了可扩展性和强大的后端集成。

在下一节中，我们将探讨如何集成持续集成和持续部署 (CI/CD) 管道，以进一步自动化你的构建和部署，确保效率和稳定性。

## 持续集成和持续部署 (CI/CD)

随着 React 应用程序复杂性的增长，手动部署流程变得低效且容易出错。持续集成 (CI) 和持续部署 (CD) 是自动化应用程序测试、构建和部署的基本实践，确保了一致性、可靠性和速度。

### 什么是 CI/CD？

- `持续集成 (CI)`：CI 自动化了代码更改的测试和合并到共享仓库的过程。开发者可以频繁地推送更改，而无需担心破坏构建，因为 CI 会确保所有代码都通过自动化测试进行验证。

- `持续部署 (CD)`：CD 更进一步自动化，在所有 CI 检查通过后自动将应用程序部署到生产环境。这种做法消除了人工干预，确保了更快、更可靠的发布。

### 使用 GitHub Actions 设置 CI/CD

`GitHub Actions` 是一个强大的自动化平台，可简化针对 React 应用程序的 `持续集成和持续部署（CI/CD）` 流水线的设置。通过自动化构建、测试和部署流程，你可以确保每次推送到代码仓库时，都能为托管在 Netlify 上的应用程序提供流畅、无错误的更新。

**步骤 1：创建 GitHub Actions 工作流文件**

要设置将 React 应用程序部署到 `Netlify` 的 CI/CD 流水线，你需要创建一个 `工作流文件`（`deploy.yml`），该文件定义了自动构建、测试和部署项目的步骤。有关 CI/CD 工作流文件在项目中的位置，请参考图 17-2。将该文件放在项目的 `.github/workflows/deploy.yml` 路径下。

![](img/637644_1_En_17_Fig2_HTML.jpg)

图中显示了一个项目的目录结构。它包含一个 `.github` 文件夹，其中有 `workflows` 子文件夹，子文件夹内包含 `deploy.yml`，并附有说明，提示将此文件放置于此。列出的其他文件夹和文件包括 `node_modules`、`public`、`src`、`.gitignore`、`package.json` 和 `README.md`。

图 17-2 CI/CD 工作流文件位置

**步骤 2：编写 CI/CD 工作流配置**

清单 17-5 展示了用于将 React 应用程序部署到 Netlify 的完整 GitHub Actions 工作流文件。

```
name: CI/CD Pipeline for Netlify
on:
  push:
    branches:
      - main
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout Repository Code
        uses: actions/checkout@v4
      - name: Set Up Node.js
        uses: actions/setup-node@v4
        with:
          node-version: 18
      - name: Install Dependencies
        run: npm install
      - name: Run Tests
        run: npm test
      - name: Build the React Application
        run: npm run build
      - name: Deploy to Netlify
        uses: nwtgck/actions-netlify@v2
        with:
          publish-dir: ./build
          production-branch: main
          github-token: ${{ secrets.GITHUB_TOKEN }}
          deploy-message: "Deployed via GitHub Actions"
        env:
          NETLIFY_AUTH_TOKEN: ${{ secrets.NETLIFY_AUTH_TOKEN }}
          NETLIFY_SITE_ID: ${{ secrets.NETLIFY_SITE_ID }}
```

清单 17-5 使用 GitHub Actions 的 CI/CD 流水线工作流

**步骤 3：步骤说明**

工作流中的每一步都在自动化部署过程中扮演着关键角色：

1. `检出仓库代码`：从 GitHub 仓库中检索最新的项目文件。

2. `设置 Node.js`：安装 Node.js（版本 18）以运行 React 应用程序。

3. `安装依赖项`：运行 `npm install` 以安装所需的项目依赖项。

4. `运行测试`：使用 `npm test` 执行自动化测试，以便在部署前验证代码更改。

5. `构建 React 应用程序`：运行 `npm run build` 以生成优化的、可用于生产环境的应用程序版本。

6. `部署到 Netlify`：使用 Netlify CLI 操作（`nwtgck/actions-netlify@v2`）将构建好的应用程序（`./build` 文件夹）部署到 `Netlify`。`Netlify 身份验证令牌`（`NETLIFY_AUTH_TOKEN` 和 `NETLIFY_SITE_ID`）被安全地存储为 `GitHub Secrets`，从而确保安全的部署过程。

**步骤 4：配置 Netlify 身份验证密钥**

要允许 GitHub Actions 部署到 Netlify，你必须将 `身份验证凭据` 配置为 `GitHub 仓库密钥`。以下是在 GitHub 中添加 Netlify 身份验证令牌的步骤：

* 进入你的 GitHub 仓库。

* 导航至 `Settings` ➤ `Secrets and Variables` ➤ `Actions`。

* 点击“New Repository Secret”。

* `添加以下密钥：`

  * `NETLIFY_AUTH_TOKEN` ➤ 可在 Netlify 的“User Settings” ➤ “Personal Access Tokens”中找到。

  * `NETLIFY_SITE_ID` ➤ 可在 Netlify 的“Site Settings” ➤ “Site Information”中找到。

**步骤 5：推送更改以触发部署**

一旦 `工作流文件`（`deploy.yml`）被提交到仓库中，GitHub Actions 将在每次你向主分支 `推送更改` 时自动执行部署。要推送更改并触发部署，请运行：

```
git add .
git commit -m "Added GitHub Actions CI/CD for Netlify"
git push origin main
```

**步骤 6：在 GitHub Actions 中监控部署**

推送更改后，你可以通过进入 GitHub 仓库并点击 `“Actions”` 选项卡，在 `GitHub Actions` 中监控工作流的执行情况。在那里，选择 CI/CD 流水线工作流以跟踪部署过程中每个步骤的状态。如果部署成功，Netlify 将为已部署的 React 应用程序生成一个实时 URL。

### 自动化测试和构建

自动化测试和代码检查是 CI 流程的组成部分。在 CI 过程中运行这些检查可确保及早发现问题，从而维护代码库的质量和稳定性。你可以将清单 17-6 中的脚本包含在你的 CI 流水线中，以运行测试和代码检查。

```
npm test && npm run lint
```

清单 17-6 测试和代码检查命令

该命令会运行项目的测试套件，随后进行代码检查。如果任何测试失败或代码不符合代码检查标准，CI 进程将停止，从而防止有缺陷的构建被部署。

通过将 CI/CD 流水线集成到你的开发工作流中，你可以自动化测试、构建和部署流程，确保一致且可靠的发布。在下一节中，我们将探讨如何监控和跟踪生产环境中的应用程序，使你能够维持高质量的用户体验。

## 生产环境中的监控和错误跟踪

一旦你的 React 应用程序上线，监控和错误跟踪对于维护性能、识别问题以及确保无缝的用户体验变得至关重要。监控工具可以深入了解应用程序在真实环境中的表现，并帮助开发人员在问题影响用户之前发现并解决它们。

监控确保应用程序在部署后继续以最佳性能运行。它有助于及早发现问题，例如崩溃、性能缓慢或 API 故障，从而使开发人员能够主动处理这些问题。通过使用监控和错误跟踪工具，你还可以分析用户行为、识别瓶颈并改善整体体验。有多种工具可用于监控生产环境中的 React 应用程序，每种工具都满足不同的需求：

1. `Sentry`：`Sentry` 是一种流行的工具，用于跟踪错误、性能问题和用户反馈。它与 React 无缝集成，并提供详细的错误报告、堆栈跟踪和上下文信息，以便有效调试问题。

2. `LogRocket`：`LogRocket` 记录用户会话并记录前端问题，使其更易于理解和重现错误。通过可视化用户交互，它为开发人员提供了有关 UI 问题的可操作见解。

3. `New Relic`：`New Relic` 是一个全面的监控解决方案，可跟踪前端和后端性能。它提供有关应用程序健康状态、响应时间和错误率的指标，从而实现端到端的可观测性。

### 为错误追踪配置 Sentry

`Sentry` 是一个用于在 React 应用中进行错误追踪和性能监控的强大工具。它帮助开发者捕获异常、跟踪性能瓶颈并主动解决问题。本节将演示如何将 `Sentry` 集成到 React 项目中。

**步骤 1：在 React 项目中安装 Sentry**

要集成 `Sentry`，请使用 `npm` 安装所需依赖。这些包在 React 应用中启用`错误追踪`和`性能监控`功能。

```bash
npm install @sentry/react @sentry/tracing
```

**步骤 2：初始化 Sentry**

在应用中初始化 `Sentry`，开始捕获错误和性能数据。将初始化代码放置在应用的入口文件（例如 `index.js` 或 `App.js`）中，如清单 17-7 所示。

```javascript
import * as Sentry from "@sentry/react";
import { BrowserTracing } from "@sentry/react";

Sentry.init({
  dsn: "https://your-dsn.sentry.io/", // 替换为来自 Sentry 的 DSN
  integrations: [new BrowserTracing()],
  tracesSampleRate: 1.0, // 为性能监控进行调整
  replaysSessionSampleRate: 0.1, // 启用会话回放
});
```

**清单 17-7** 在 React 应用中初始化 `Sentry`

`DSN`（数据源名称）是在 `Sentry` 中分配给您项目的唯一标识符，允许其收集和组织错误数据。`tracesSampleRate` 定义了为性能监控而捕获的事务比例，有助于跟踪应用性能指标。此外，`replaysSessionSampleRate` 启用了会话回放功能，使开发者能够通过记录和分析导致错误之前的交互来诊断用户问题。

**步骤 3：使用 Sentry 捕获错误**

使用 `Sentry` 以编程方式捕获异常并记录错误。例如，将可能出错的代码包裹在 `try-catch` 块中，并向 `Sentry` 报告错误。要以编程方式报告错误，在 `try-catch` 块内使用 `Sentry.captureException()`，如清单 17-8 所示。

```javascript
try {
  // 可能抛出错误的代码
  throw new Error("发生了一个意外错误！");
} catch (error) {
  Sentry.captureException(error);
}
```

**清单 17-8** 使用 `Sentry` 捕获错误

通过此设置，任何未处理的异常或使用 `Sentry.captureException` 记录的错误都将报告到您的 `Sentry` 仪表板，并提供详细的堆栈跟踪和调试信息。

通过将 `Sentry` 等监控工具集成到您的生产工作流程中，您可以保持高质量的用户体验并主动解决问题。像 `LogRocket` 和 `New Relic` 这样的工具通过提供用户会话回放和全栈监控功能，补充了错误追踪。

## 总结

在本章中，我们涵盖了在生产环境中准备、部署和维护 React 应用的必要步骤。我们首先探讨了诸如`代码压缩`、`摇树优化`、`懒加载`和`图片优化`等优化技术，以提升应用性能。此外，还讨论了使用环境变量进行安全和灵活的配置管理，接着介绍了使用 `npm run build` 命令创建生产就绪的构建包。

然后，本章介绍了流行的部署平台，如 `Netlify`、`Vercel` 和 `AWS Amplify`，每个平台都适合特定的托管需求。提供了将应用部署到 `Netlify` 和 `Vercel` 的详细步骤，重点介绍了自动构建、自定义域名和 HTTPS 支持等功能。

我们还深入探讨了使用 GitHub Actions 的`持续集成与部署`（CI/CD）流水线。通过自动化测试、构建和部署流程，CI/CD 确保了高效的工作流程并减少了错误。一个逐步的实践示例演示了如何设置流水线以将 React 应用部署到 `Netlify`，展示了自动化的优势。

最后，强调了生产中监控和错误追踪的重要性。介绍了 `Sentry` 和 `LogRocket` 等工具，用于跟踪应用性能、捕获错误并改进调试。通过代码示例演示了如何设置 `Sentry` 进行错误追踪，帮助开发者在生产环境中保持高质量的用户体验。

在本章结束时，开发者将全面了解如何部署 React 应用、使用 CI/CD 自动化工作流程以及在生产中监控应用。

下一章，我们将探讨如何通过`集成第三方服务和 API`来增强 React 应用。这包括学习如何使用 `Axios` 等库获取数据、管理异步操作以及安全地处理 API 密钥。