# 十八、在 Netlify 和 Docker 中部署 React

在前一章中，在媒体查询钩子的帮助下，使我们的应用对移动设备友好，现在我们准备部署我们的前端应用。

我们将以两种不同的方式部署我们的应用。

首先，我们将使用 `Netlify` 来构建、部署和托管我们的静态站点或应用。开发人员喜欢 `Netlify`，因为它的拖放界面允许从 `GitHub` 或 `Bitbucket` 进行持续集成和交付。在这种情况下，我们将使用 `GitHub` 部署到 `Netlify`。

我们的下一个部署策略是使用一种叫做 `Docker` 的流行容器技术。使用 `Docker` 的最大优势之一是将我们的应用打包在“容器”中。因此，我们的应用对于任何运行 `Windows` 操作系统或 `Linux` 操作系统的系统都是“可移植的”。

请记住，我们只是在使用一个假的本地服务器(使用运行在终端中的外部 `CLI` 工具来创建一个假的服务器)，所以我们实际上并没有为后端服务编译后端代码。这意味着我们一直使用的本地服务器或本地主机将无法与 `Netlify` 或 `Docker` 一起工作。

但是，我们仍然可以看到应用的实况。我们的目标是学习如何部署我们的前端应用，而不是后端，特别是使用 `Netlify` 和 `Docker`。

现在，让我们转到 `package.json`，因为我们需要更新我们的构建脚本。编辑构建脚本，如清单 18-1 所示。

```json
"scripts": {
    "start": "react-scripts start",
    "build": "CI= react-scripts build NODE_ENV=production",
    "test": "react-scripts test",
    "eject": "react-scripts eject",
    "test:generators": "ts-node --project=./internals/ts-node.tsconfig.json ./internals/testing/test-generators.ts",
    "cypress:open": "cypress open",
    "start:prod": "npm run build && serve -s build",
    "checkTs": "tsc --noEmit",
    "eslint": "eslint --ext js,ts,tsx",
```

现在，在开始部署我们的应用之前，让我们开始设置我们需要的工具。第一个上来的是 `GitHub`。

## 开源代码库

在开始之前，我们先来谈谈 `GitHub` 以及它的用途。

要了解 `GitHub` 是怎么回事，你应该知道 `Git`，这是一个开源的版本控制系统。版本控制系统允许我们有效地存储文件，更有效地与其他开发人员协作，进行更改，并上传最新的修订版。

那么 `GitHub` 是什么呢？`Git` 是一个命令行工具，但 `GitHub` 中的“中枢”是 `Git` 所关注的所有东西汇集在一起的地方，也是开发人员存储他们的项目和其他文件的地方。要部署到 `Netlify`，我们需要满足一些要求。我们可以有几种方法，但是我们会选择最直接的途径来通过我们的 `GitHub`。

如果您还没有帐户，请访问此网站 [`www.github.com`](http://www.github.com) 创建您的帐户。

![img/506956_1_En_18_Fig1_HTML.jpg](img/506956_1_En_18_Fig1_HTML.jpg)

图 18-1 `GitHub` 网站

您可以将所有示例代码或示例项目保存在您的 `GitHub` 帐户中；不需要将它们保存在本地机器中。

转到您的项目应用，并将其保存在 `GitHub` 帐户中。

为此，您需要单击初始化存储库。

![img/506956_1_En_18_Fig2_HTML.jpg](img/506956_1_En_18_Fig2_HTML.jpg)

图 18-2 初始化存储库或发布到 `GitHub`

提交任何更改；如果有，保存，然后发布到 `GitHub`。选择选项私有存储库。

![img/506956_1_En_18_Fig3_HTML.jpg](img/506956_1_En_18_Fig3_HTML.jpg)

图 18-3 提交 `GitHub` 私有存储库

接下来，进入你的 `GitHub` 账户，检查你的项目是否已经保存在你的私有存储库中。确认后，前往 [`www.netlify.com`](http://www.netlify.com) 并创建一个账户，如果你还没有的话。

## 网易

`Netlify` 是一个 `web` 开发托管平台，允许开发人员构建、测试和部署网站。主要功能包括托管、无服务器功能、表单、分割测试、持续部署和其他附加功能。

![img/506956_1_En_18_Fig4_HTML.jpg](img/506956_1_En_18_Fig4_HTML.jpg)

图 18-4 `Netlify` 网站

您也可以使用 `GitHub` 帐户登录。

![img/506956_1_En_18_Fig5_HTML.jpg](img/506956_1_En_18_Fig5_HTML.jpg)

图 18-5 `Netlify` 的登录选项

创建帐户后，我们将从 `Git` 创建一个新站点。

![img/506956_1_En_18_Fig6_HTML.jpg](img/506956_1_En_18_Fig6_HTML.jpg)

图 18-6 添加新站点

点击“从 `Git` 新建网站”按钮后，您将看到以下内容。选择 `GitHub` 进行我们的持续部署。

![img/506956_1_En_18_Fig7_HTML.jpg](img/506956_1_En_18_Fig7_HTML.jpg)

图 18-7 选择 `GitHub` 进行持续部署

然后，您将看到“创建新站点”页面。

![img/506956_1_En_18_Fig8_HTML.jpg](img/506956_1_En_18_Fig8_HTML.jpg)

图 18-8 搜索您的回购

搜索您的存储库的名称。

一旦你找到它，只需点击它，你会被引导到以下。检查您是否有相同的设置，然后单击“部署站点”按钮。

![img/506956_1_En_18_Fig9_HTML.jpg](img/506956_1_En_18_Fig9_HTML.jpg)

图 18-9 部署网站页面

点击按钮后，这个过程需要几分钟，所以只要坐下来放松一会儿。您将看到消息“部署您的站点”，这是第一步。

![img/506956_1_En_18_Fig10_HTML.jpg](img/506956_1_En_18_Fig10_HTML.jpg)

图 18-10 第一步:部署站点

如果部署成功，您应该会看到消息“您的站点已部署”

![img/506956_1_En_18_Fig11_HTML.jpg](img/506956_1_En_18_Fig11_HTML.jpg)

图 18-11 站点已成功部署

成功部署后，您应该会看到以下内容。

![img/506956_1_En_18_Fig12_HTML.jpg](img/506956_1_En_18_Fig12_HTML.jpg)

图 18-12 `Netlify` 上的应用

现在应用已经部署好了，点击 `Netlify` 给你的免费域名。是的，它是免费的，但你不能自定义或更改它，虽然有付费选项，其中您可以自定义您的网址。

## 码头工人

首先，我们讨论一下 `Docker` 是什么。简单地说，它是一个工具，使开发人员能够通过容器创建、部署和运行应用。在容器中，我们可以打包我们的应用及其所有部分——从库到依赖项——然后在一个包中部署它。

接下来，我们来试试 `Docker`。

我们将首先从 `Windows` 上的 `Docker` 桌面开始。您将在这里看到系统要求，并检查您的机器是否兼容。

![img/506956_1_En_18_Fig13_HTML.jpg](img/506956_1_En_18_Fig13_HTML.jpg)

图 18-13 在 `Windows` 上安装 `Docker` 桌面。来源: [`https://docs.docker.com/docker-for-windows/install/`](https://docs.docker.com/docker-for-windows/install/)

点击从 `Docker Hub` 下载按钮后，您将被重定向到以下页面。单击 `Get Docker` 按钮开始安装过程。

![img/506956_1_En_18_Fig14_HTML.jpg](img/506956_1_En_18_Fig14_HTML.jpg)

图 18-14

获取 Docker 按钮。来源: [`https://hub.docker.com/editions/community/docker-ce-desktop-windows`](https://hub.docker.com/editions/community/docker-ce-desktop-windows)

对于 Mac，安装过程基本相同。

### 在 Mac 上安装 docker 桌面

![img/506956_1_En_18_Fig16_HTML.jpg](img/506956_1_En_18_Fig16_HTML.jpg)

图 18-16

获取 Mac 上的坞站桌面

![img/506956_1_En_18_Fig15_HTML.jpg](img/506956_1_En_18_Fig15_HTML.jpg)

图 18-15

在 Mac 上安装 Docker 桌面。来源: [`https://docs.docker.com/docker-for-mac/install/`](https://docs.docker.com/docker-for-mac/install/)

### 在 Ubuntu 上安装 Docker 引擎

下面是如何在 Ubuntu 上下载 Docker 引擎。

![img/506956_1_En_18_Fig17_HTML.jpg](img/506956_1_En_18_Fig17_HTML.jpg)

图 18-17

在 Ubuntu 上安装 Docker 引擎。来源: [`https://docs.docker.com/engine/install/ubuntu/`](https://docs.docker.com/engine/install/ubuntu/)

Ubuntu 和另外两个，Mac 和 Windows 的唯一区别就是 Ubuntu 没有 Docker 客户端。Docker 客户端是 Docker 管理容器的 GUI 或 UI。

安装 Docker 后，图 18-18 显示了 Docker 客户端在 Windows 或 Mac 上的仪表板外观，如果你有容器运行的话。否则，您将看到一条指示板消息:没有容器在运行。

![img/506956_1_En_18_Fig18_HTML.jpg](img/506956_1_En_18_Fig18_HTML.jpg)

图 18-18

Docker 客户端仪表板

## Docker 忽略

接下来，让我们看看源代码，因为我们需要添加 Docker ignore 文件。在根目录中，创建`.dockerignore`。

![img/506956_1_En_18_Fig19_HTML.jpg](img/506956_1_En_18_Fig19_HTML.jpg)

图 18-19

Docker 忽略文件

我们忽略或者不提交测试和 Node 模块的 cypress。

## nginx 配置

之后，我们需要创建 NGINX 服务器配置。我们需要 NGINX 服务器在 Docker 内部运行，并为浏览器提供 React 应用。

但是 NGINX 是什么？发音像“engine-ex”，NGINX 是一个免费、开源、高性能的 HTTP 或 web 服务器，也可以充当反向代理、电子邮件代理和负载平衡器。

本质上，它通过异步和事件驱动的方法提供了低内存使用、负载平衡和高并发性，允许同时处理许多请求。

在根目录中，创建`nginx.conf`并添加以下配置。

```jsx
server {

  listen 80;

  location / {
    root   /usr/share/nginx/html;
    index  index.html index.htm;
    try_files $uri $uri/ /index.html;
  }

  error_page   500 502 503 504  /50x.html;

  location = /50x.html {
    root   /usr/share/nginx/html;
  }

}

Listing 18-2NGINX Config
```

### Dockerfile

接下来，让我们添加 Dockerfile 文件。

```jsx
# Stage 1
FROM node:15-alpine as build
WORKDIR /app
ENV PATH /app/node_modules/.bin:$PATH
COPY package.json ./
COPY package-lock.json ./
RUN npm install
COPY . ./
RUN npm run build

# Stage 2
FROM nginx:stable-alpine
COPY --from=build /app/build /usr/share/nginx/html
COPY nginx.conf /etc/nginx/conf.d/default.conf
EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]

Listing 18-3Dockerfile
```

在清单 18-3 中，我们使用 Alpine 版本 15 构建 Docker 图像和其他小型的类似容器的应用。`WORKDIR` (工作目录)类似于“cdying”或者转到 Docker 容器中的 cd 目录。

我们还指定了`ENV PATH`。我们正在复制`package.json`和`package-lock.json`，并将它们转储到 Docker 中。这是在`COPY`中完成的。

左侧(`package.json`)是您的存储库的一部分，而右侧是 Docker 的一部分。我们只是复制`package.json`和`package-lock.json`，并将它们转储到根文件中。/码头工人的。

### 运行 npm 安装

这不是在您的目录中运行，而是在 Docker 容器的应用目录中运行。app 目录与我们转储`package.json`和`package-lock.json`文件副本的根目录相同。

### 收到。。/

请注意点和点斜线之间的空格。第一个点与应用的整个存储库有关，它被复制并粘贴到。/或应用目录。

如果你要问我为什么我们要复制整个应用，为什么我们需要在早期复制`package.json`和`package-lock.json`？

这是因为我们需要 npm 先运行它，另一个原因与应用的优化有关。

Docker 为每个命令创建层，如复制、添加、运行等。按照目前的配置，Docker 不需要 npm 安装或重建所有层，包括`package.json`。每当我们的源代码发生变化时，这样做将花费大量的时间和资源，这可能会经常发生。

只有在`package.json`中有更改时，才会执行 npm 安装，比如删除或添加某些内容。

同时，在阶段 2 中，注意副本中的三个参数，前两个参数被复制或转储到第三个或最后一个参数中。

### 坞站集线器

现在，让我们试试 Docker 部署。但在此之前，请登录您的 Docker Hub 帐户，这样您就可以上传或推送您的 Docker 图片，并将其发布到您的 Docker Hub。

![img/506956_1_En_18_Fig20_HTML.jpg](img/506956_1_En_18_Fig20_HTML.jpg)

图 18-20

dock hub sign up/log in page-对接集线器登入/登入页面。资料来源: [`https://hub.docker.com/`](https://hub.docker.com/)

### Docker 命令

现在，让我们开始 Docker 部署过程。以下是从 docker 登录开始的 Docker 命令的屏幕截图。

![img/506956_1_En_18_Fig21_HTML.jpg](img/506956_1_En_18_Fig21_HTML.jpg)

图 18-21

Docker 命令

确保您的 Docker 正在运行，然后编写 Docker 构建。下面是一个成功的 Docker 构建的截图(已完成)。根据您的计算机，这可能需要几分钟才能完成。

![img/506956_1_En_18_Fig22_HTML.jpg](img/506956_1_En_18_Fig22_HTML.jpg)

图 18-22

码头工人建造

一旦你成功地构建了它并把它推送到 Docker Hub 的仓库，我认为最好先在我们的本地机器上运行它。运行 Docker 命令:

```jsx
$ docker run -p 8080:80 yourDockerUserName/react-docker:1.0.0
```

以下是 Docker 在我机器上运行的截图。你的用户名会不同。

![img/506956_1_En_18_Fig23_HTML.jpg](img/506956_1_En_18_Fig23_HTML.jpg)

图 18-23

码头运行

检查 Docker 客户端，看看它是否在您指定的端口 8080 上运行。hungry_raman 这个名字是由两个单词随机生成的，中间用下划线连接。简而言之，它是容器的 UUID 或通用唯一标识符。

![img/506956_1_En_18_Fig24_HTML.jpg](img/506956_1_En_18_Fig24_HTML.jpg)

图 18-24 Docker 客户端仪表板中的容器

转到`localhost:8080`来检查您的应用。

![img/506956_1_En_18_Fig25_HTML.jpg](img/506956_1_En_18_Fig25_HTML.jpg)

图 18-25 在端口 8080 上运行

好了，现在我们已经看到一切都在工作，我们可以把它推到我们的 Docker Hub:

```jsx
-$ docker push yourDockerUsername/react-docker:1.0.0
```

![img/506956_1_En_18_Fig26_HTML.jpg](img/506956_1_En_18_Fig26_HTML.jpg)

图 18-26 码头推送

之后，打开你自己的 Docker Hub，这样你就可以看到你的应用了。

![img/506956_1_En_18_Fig27_HTML.jpg](img/506956_1_En_18_Fig27_HTML.jpg)

图 18-27 成功部署后的 Docker Hub

你可以在任何地方下载或部署它，例如，在 Kubernetes、Azure 或 AWS 中使用它们的服务或容器实例。

如果你想了解更多关于 Kubernetes 的信息，可以去他们的网站: [`https://kubernetes.io/`](https://kubernetes.io/) 。

如果你想了解更多关于 Azure 的信息，可以去他们的网站: [`https://azure.microsoft.com/`](https://azure.microsoft.com/) 。

如果你想了解更多关于 AWS 的信息，可以去他们的网站: [`https://aws.amazon.com/`](https://aws.amazon.com/) 。

## 摘要

这就是我们的应用在 Netlify 和 Docker 中的部署过程。Netlify 非常适合静态网站，我们已经看到了将 Netlify 与我们的 GitHub 存储库连接以获取源代码并允许我们进行持续集成和部署是多么容易。

另一方面，如果我们需要在任何 Linux 机器上运行我们的应用，那么将我们的应用部署到 Docker 容器中就是一种方法。还有，记住 Docker 是开源的，所以任何人都可以贡献和扩展它来满足他们的需求，比如添加功能等等。

下一章只是额外的一章，在这一章中，我们将了解如何重用我们的 React 知识，以及如何将我们在构建项目应用时学到的概念和技能扩展到其他相关的平台和框架。