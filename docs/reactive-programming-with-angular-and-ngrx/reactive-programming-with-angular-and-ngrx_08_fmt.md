# 5. 使用响应式编程理解服务

服务是任何应用的重要构建模块。通常，服务是数据获取的入口点，也是数据更新（当该选项可用时）的入口点。

服务允许应用与远程服务交互以执行操作。这些操作通常由一个或多个语句组成，之后它们会发起一个超出应用沙盒范围的请求。

当应用集成了 `ngrx/store` 后，服务扮演着重要角色，并且其构造方式应便于连接到 store，同时也能在应用的多个组件中复用。

服务是应用逻辑、数据转换、过滤或组合的理想场所。这也是应用 RxJS 进行响应式编程的绝佳位置。我们还希望将服务暴露为可观察对象，以便它们能很好地融入整个响应式应用。

在本章中，我们将专注于创建与 ngrx 套件的响应式风格完美契合的响应式服务。我们将利用可观察对象的强大能力，为构建健壮的数据提供层奠定基础，同时保证应用架构的整洁和有序扩展。

本章将创建一些服务，使应用能够与 YouTube 的 API 交互以获取数据并播放视频。本章的主要章节将涵盖以下概念。

1. 深入探索搜索服务
2. 审查通用 YouTube API 工厂服务
3. 深入探索 YouTube 视频信息服务
4. 在 `youtube-videos` 组件中组合使用我们创建的服务
5. 使用 Angular 的“管道”在数据渲染到浏览器之前进行转换
6. 将 YouTube 播放器作为组件和服务添加，以播放选中的视频
7. 为服务编写行为驱动开发（BDD）风格的单元测试

## 深入探索搜索服务

到目前为止，Echoes Player (Lite) 应用在展示 YouTube 媒体项时，都是直接返回调用 YouTube 搜索 API 所获得的响应结果。

当通过在终端中运行 `npm start` 命令将本章的分支部署到浏览器后，应用会展示一个设计精良的 `youtube-list` 组件，该组件为每个媒体项都提供了更美观的卡片设计（图 5-1）。

![A431785_1_En_5_Fig1_HTML.jpg](img/A431785_1_En_5_Fig1_HTML.jpg)

图 5-1. YouTube 搜索结果

目前，搜索服务负责根据搜索框中的查询内容调用 YouTube 的数据 API 来获取搜索结果。该服务的实现代码相当简短。

在上一章中，我们通过将 YouTube 搜索服务注入到 `YoutubeVideos` 组件中来使用它。在本例中，该服务的 `search` 方法是通过 promise API 实现的。该 API 返回一个 `thenable` 对象接口，我们在其上注册了一个函数，该函数使用 store 来分发 `addVideos` 方法。

```typescript
constructor(
  private youtubeSearch: YoutubeSearch,
  private nowPlaylistService: NowPlaylistService,
  private youtubeVideosActions: YoutubeVideosActions,
  private nowPlaylistActions: NowPlaylistActions,
  private store: Store
) {
}

search (query: string) {
  this.youtubeSearch.search(query, false).then(response => {
    this.store.dispatch(this.youtubeVideosActions.addVideos(response.items));
  });
}
```

然而，与上一章不同的是，本章我们将更新该服务的代码，使其 `search` 方法使用可观察对象（observable）的 API，而非 promise API。最终将采用如下代码：

```typescript
search (query: string) {
  this.youtubeSearch.search(query, false)
    .subscribe(mediaItems => {
      this.store.dispatch(this.youtubeVideosActions.addVideos(mediaItems));
    });
}
```

### YouTube 搜索服务

YouTube 搜索服务是应用中的一个服务，它连接到 YouTube 的搜索 API，允许您搜索视频。让我们来审视一下这个服务。

注意：代码可在 `app/core/services` 文件中找到。

#### 类依赖

首先，我们来回顾一下 YouTube 搜索服务。它主要基于另一个低层级的通用 YouTube API 服务，我们可以使用并适配这个服务来对接 YouTube 搜索 API。为此，我们使用了 `YoutubeApiFactory.create()`，它会返回 `YoutubeApiService` 的一个新实例。

```typescript
import { Http } from '@angular/http';
import { Injectable } from '@angular/core';
import { YoutubeApiFactory, YoutubeApiService } from './youtube-api.service';
```

#### 类属性

接下来，我将为该服务定义公有属性。`url` 是用于执行搜索查询的 YouTube 数据 API。`API` 属性将持有对 `YoutubeApiService` 新实例的引用。`isSearching` 属性是一个布尔值，用于指示 API 调用是否正在进行中。这对于在用户界面（UI）中显示相关的可视化进度非常有用。稍后我还会在该类中使用这个属性来发起另一个 API 调用，不过我们后面再讨论。

```typescript
@Injectable()
export class YoutubeSearch {
  url: string = 'https://www.googleapis.com/youtube/v3/search';
  api: YoutubeApiService;
  isSearching: Boolean = false;
```

#### 类构造函数

接下来，让我们在 YouTube 搜索服务的构造函数中创建 `YoutubeApiService` 的实例。我使用 `YoutubeApiFactory.create()` 来创建一个新实例。

我使用了 Angular 的依赖注入，这样既能方便测试时模拟该服务，也能将该工厂替换为其他实现。创建实例后，我设置了相关选项以确保该 API 能正常工作。

```typescript
constructor(private http: Http, apiFactory: YoutubeApiFactory) {
  this.api = apiFactory.create();
  this.api.setOptions({
    url: this.url,
    http: http,
    config: {
      part: 'snippet,id',
      q: '',
      type: 'video'
    }
  });
}
```

`setOptions` 方法接收一个 JSON 对象，其中包含多个用于配置新实例的属性。

- `http` – 我选择将 `YoutubeApiService` 设计为可以使用任何 HTTP 服务，在此例中，使用的是 Angular 默认的 HTTP 服务。
- `config` – 用于配置实际请求的选项参数，这些参数会在 HTTP 向 YouTube 数据 API 发起请求时使用。
  - `part` – 指示响应中应包含资源的哪些属性
  - `q` – 实际搜索查询的占位符，我们会根据搜索输入内容进行更新
  - `type` – 指示要搜索的媒体结果类型
  - `url` – 用于 API 的 URL

注意：关于 YouTube 搜索数据 API 的更多信息，您可以访问 `https://developers.google.com/youtube/v3/docs/search`。稍后我们会深入探讨 `YoutubeApiService`。

#### 搜索方法

如前所述，这是应用执行搜索的主要方法。

该方法接受两个参数：

1. `query` – 搜索请求中使用的查询字符串。
2. `shouldBeReset` – 使用此参数可以在传入新的查询字符串时重置请求。这是必要的，因为有时我们可能需要获取多页数据（每页最多五十条结果），这就需要将 `config` 设置为 `pageToken`。我们稍后会深入探讨。

最后，我使用了 `YoutubeApiService.list` 方法，该方法现在返回一个可观察对象。在此例中，我使用 `map` 操作符来更新 `isSearching` 属性以表示搜索已完成。使用 `map` 操作符仍然返回一个可观察对象。

这是一个需要重点理解的概念：只有当我们订阅（subscribe）这个函数时，搜索操作才会开始。`subscribe` 会启动执行上下文，在本例中也就是发起请求。

```typescript
search(query: string, shouldBeReset?: Boolean) {
  const isNewSearch = query && query !== this.api.config.get('q');
  if (shouldBeReset || isNewSearch) {
    this.resetPageToken();
  }
  if (query) {
    this.api.config.set('q', query);
  }
  this.isSearching = true;
  return this.api.list('video')
    .map((response: any) => {
      this.isSearching = false;
      return response.items;
    });
}
```

### YouTube API 工厂

注意：本节的代码可以在 `app/core/services` 文件中找到。

到目前为止，我已经介绍了 YouTube 搜索服务，它的作用是为应用提供搜索功能。如果再次查看构造函数，您会发现 Angular 注入了两个服务：

1. HTTP

2. `YoutubeApiFactory`

我创建了 `YoutubeApiFactory` 类，用于生成另一个可复用服务类 `YoutubeApiService` 的新实例。由于 YouTube API 的某些特性与其他 API 调用相同，我将这些主要的通用特性提取到一个类中，事实证明该类对其他 API 调用也很有用，从而减少了代码量并保持了代码的 DRY 原则。

注意：DRY 代表"不要重复自己"（Don't Repeat Yourself），这是在开发和设计可复用代码时一个良好且值得推荐的概念。

`YoutubeApiFactory` 服务类的代码相当简短：

```typescript
@Injectable()
export class YoutubeApiFactory {
  create(): YoutubeApiService {
    return new YoutubeApiService();
  }
}
```

这允许您创建多个 `YoutubeApiService` 实例，为它们配置正确的 API URL，甚至可以设置初始的 URL 搜索参数。使用工厂模式在使用 Angular 时能带来几个好处：

1. 使用依赖注入（DI）

2. DI 允许您在使用该工厂类的其他类中轻松地测试和模拟该工厂类。

3. 测试和模拟该工厂类本身

让我们看看如何在另一个服务中复用 `YoutubeApiFactory` 服务类。这也是了解如何将多个服务与 RxJS 结合使用的好机会。

### YouTube 视频信息服务

目前，当搜索视频时，应用程序会根据向 YouTube 搜索服务发起的请求来渲染结果。YouTube 搜索 API 返回的数据不包含统计信息和视频时长等信息。当前应用程序的渲染状态如图 5-2 所示。

![A431785_1_En_5_Fig2_HTML.jpg](img/A431785_1_En_5_Fig2_HTML.jpg)

图 5-2. 缺少信息的 YouTube 搜索结果

我们可以向 YouTube 的视频 API 发起另一个独立的 API 调用，以获取缺失的信息。接下来的几节将展示如何创建一个主要目的是获取此类信息的服务。

#### 类依赖项

该类的依赖项与 YouTube 搜索服务的依赖项类似。我使用相同的 `YoutubeApiFactory` 和 `YoutubeApiService` 类来创建此服务。

```typescript
import { Http } from '@angular/http';
import { Injectable } from '@angular/core';
import { YoutubeApiFactory, YoutubeApiService } from './youtube-api.service';
```

#### 类属性

目前这个类很简单。我们只需要这个类的一个 `YoutubeApiService` 服务类实例。

```typescript
@Injectable()
export class YoutubeVideosInfo {
private api: YoutubeApiService;
```

#### 类构造函数

构造函数与 YouTube 搜索服务类似。它使用 `YoutubeApiFactory` 创建了一个新的 `YoutubeApiService` 实例。

为了将此 API 配置为视频 API，我使用 `setOptions()` 方法来定义相关的 URL。我还设置了 `part` 属性，以便在获取实际的 `snippet`（视频元数据）之外，请求 `statistics` 和 `contentDetails`（其中包含视频时长）。

```typescript
constructor(private http: Http, private apiFactory:
YoutubeApiFactory) {
this.api = apiFactory.create();
this.api.setOptions({
url: 'https://www.googleapis.com/youtube/v3/videos',
http: this.http,
idKey: 'id',
config: {
part: 'snippet,contentDetails,statistics'
}
});
}
```

#### 获取视频数据

接下来，我添加一个方法，该方法应使用构造函数中定义的 API 服务，为任何给定的 ID 请求其额外的视频元数据。`mediaId` 参数可以是一个 ID 字符串，或者更确切地说，是一个由逗号分隔的多个 ID 组成的字符串（根据 YouTube API 的参考文档）。

```typescript
fetchVideoData (mediaId: string) {
return this.api
.list(mediaId)
.map(response => response.items);
}
```

### 整合搜索与视频数据

在本节中，我们将学习 RxJS 的一个新的转换函数。为了仅在完整数据（统计信息和视频时长）可用时才渲染视频列表，我们需要更新 `YoutubeVideos` 组件中 `search` 方法的代码。

目前，该组件调用 `YoutubeSearch` 服务类的 `search` 方法，并在返回响应后调度一个事件：

```typescript
search (query: string) {
this.youtubeSearch
.search(query)
.subscribe(mediaItems => {
this.store.dispatch(this.youtubeVideosActions.addVideos(mediaItems));
});
}
```

为了使用新的 `YoutubeVideosInfo` 服务，我们需要按照下面概述的步骤进行操作。

#### 在依赖注入中添加 `YoutubeVideosInfo`

我导入了该服务，并将其作为依赖注入添加到构造函数中：

```typescript
import { YoutubeVideosInfo } from '../core/services/youtube-videos-info.service';
constructor(
private youtubeSearch: YoutubeSearch,
private nowPlaylistService: NowPlaylistService,
private youtubeVideosActions: YoutubeVideosActions,
private nowPlaylistActions: NowPlaylistActions,
private youtubeVideosInfo: YoutubeVideosInfo,
private store: Store
) {
}
```

#### 组合搜索和 `VideosInfo`

到目前为止，我们知道 `fetchVideoData` 方法需要一个 ID 字符串，或者更确切地说，是一个由逗号分隔的多个 ID 组成的字符串。由于 `search` 方法返回一个视频对象数组，我们可以用它来提取每个视频的 ID，并创建一个新的 ID 数组。这是通过 `map` 操作符完成的，它与数组的 `map` 函数相同。

现在到了有趣的部分。我使用了 `switchMap` 转换函数。`switchMap` 接收一个函数，该函数应返回一个新的可观察对象。然后，它“切换”流从该点开始的返回值，以携带新可观察对象的返回值。请注意，我使用 JavaScript 的数组方法 `join(',')` 来创建一个由逗号分隔的 ID 字符串。

最终，`subscribe` 方法获取 `fetchVideoData` 请求的返回值，这是一个包含统计信息和时长元数据的新视频数组。

```
search (query: string) {
this.youtubeSearch
.search(query)
.map((mediaItems: GoogleApiYouTubeSearchResource[]) => mediaItems.map(video => video.id.videoId))
.switchMap((mediaIds: string[]) => this.youtubeVideosInfo.fetchVideoData(mediaIds.join(',')))
.subscribe(mediaItems => {
this.store.dispatch(this.youtubeVideosActions.addVideos(mediaItems));
});
}
```

## 微调——管道与视图

到目前为止，我们已经为应用程序创建了服务，这些服务允许我们从远程 API 检索数据。现在，是时候微调我们应用程序中的视图并做最后润色了。

在继续之前，有几个问题需要解决：

1.  我们需要为每个媒体组件添加时长信息。

2.  如果使用了新的搜索查询，我们需要清除当前结果。

3.  我们需要允许用户为相同的搜索查询检索下一页结果（即某种形式的分页）。

### 通过转换（管道）更改服务数据

我们已经拥有了 `duration` 属性的数据；但是，它是以 ISO 8601 格式返回的。目前，时长显示的值形式如下：`PT46M52S`。这个片段意味着时长为 46 分 52 秒。这对用户来说不太友好。

注意

`ISO 8601` 是一种表示日期和时间的格式，适用于公历，基于 24 小时计时系统。更多信息，请阅读 [`https://en.wikipedia.org/wiki/ISO_8601`](https://en.wikipedia.org/wiki/ISO_8601)。

我们可以将每个时长更改为用户友好的可读字符串；但是，改变服务的数据不是一个好主意。我们可能需要在应用程序中以不同的方式使用原始数据。

为了实现这一点，我们将使用管道。管道是在视图渲染之前转换数据的一种方式。它是在 HTML 模板中声明的表达式，并且不会改变实际的源数据。

注意

管道在 AngularJS 中被称为过滤器。