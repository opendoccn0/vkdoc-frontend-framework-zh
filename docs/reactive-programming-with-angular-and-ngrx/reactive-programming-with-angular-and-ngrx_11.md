# ReplaySubject 可观察对象

`ReplaySubject` 可观察对象基于 `Subject` 可观察对象构建。与 `Subject` 可观察对象的不同之处在于，它可以记录可观察对象执行过程中的多个配置值，并将它们“重播”给新的订阅者。

这意味着即使某个值已经发送给当前的订阅者，它也可以再次发送给该可观察对象的新订阅者。在播放器模块的上下文中，这个特性很重要，原因如下：

1. 我们需要加载一个用于创建播放器的第三方外部脚本；这是一个异步操作，可能需要未知的时间。
2. 我们需要使用 YouTube 的播放器 API 来创建一个新的播放器；这个操作是异步的，并且持续时间未知。
3. 用户可能会在播放器准备就绪之前选择播放媒体项；这也被认为是一个异步操作。

为了协调所有这些异步操作，`ReplaySubject` 可观察对象可能会提供帮助。让我们看看它是如何做到的。

首先，我们定义 `Player` 服务类、它的构造函数以及 `ReplaySubject` 实例。在这种情况下，我需要一个重播“记录数”为“1”的设置，因为 YouTube 播放器 iframe API 将仅为整个应用加载一次：

```
@Injectable()
export class YoutubePlayerService {
  player: YT.Player;
  api: ReplaySubject;
  private isFullscreen: boolean = false;
  private defaultSizes = {
    height: 270,
    width: 367
  };

  constructor(private zone: NgZone) {
    this.createApi();
  }

  createApi() {
    this.api = new ReplaySubject(1);
    const onYouTubeIframeAPIReady = () => { this.api.next(window['YT']); };
    window['onYouTubeIframeAPIReady'] = onYouTubeIframeAPIReady;
  }
}
```

这段代码中有几个重要的代码片段。

构造函数注入了 `NgZone` 服务。我们需要这个服务，因为我们将与一个外部服务（Angular 应用沙箱之外的服务）进行交互。这次交互之后，事情可能会发生变化。因此，为了通知 Angular 内容已更改并让它开始检测更改，我们将使用 `NgZone.run()` 方法。

`createApi()` 方法创建了这个类的主要可观察对象。`ReplaySubject` 可观察对象 `this.api` 在 YouTube 的 iframe API 加载完成后使用。iframe API 允许我们作为开发人员创建 YouTube 播放器的新实例。

现在我们需要加载 YouTube 的 iframe API 脚本的方法。`loadPlayerApi()` 方法创建一个 script 元素并将其注入到文档中。一旦脚本加载完成（一个“就绪”事件），YouTube 将调用 `onYoutubeIframeAPIReady` 函数，该函数将反过来调用 `ReplaySubject` 可观察对象实例的 `next()` 方法。这会将 `window.YT` 对象发送给每一个订阅者——无论是那些在此“就绪”事件之前订阅的，还是之后订阅的。

```
loadPlayerApi() {
  const doc = window.document;
  let playerApiScript = doc.createElement('script');
  playerApiScript.type = 'text/javascript';
  playerApiScript.src = 'http://www.youtube.com/iframe_api';
  doc.body.appendChild(playerApiScript);
}
```

接下来，我定义了用于与 YouTube `player` 对象交互的方法。这些方法使用实际的 YouTube iframe API，该 API 可通过 `player` 属性访问。`playVideo()` 方法将根据视频 ID 加载视频并播放它。

```
play() {
  this.player.playVideo();
}

pause() {
  this.player.pauseVideo();
}

playVideo(media: any) {
  const id = media.id.videoId ? media.id.videoId : media.id;
  this.player.loadVideoById(id);
  this.play();
}
```

现在，我们准备添加第一个订阅者。这个方法接收一个 HTML ID，YouTube 的 `YT` 对象需要这个 ID 来创建新的播放器实例。在这个方法中，我创建了一个订阅 API 的方法。一旦 API 发送一个值，`createPlayer()` 方法就会运行，并且只有当 `YT` 对象存在时，才会调用类的实际 `createPlayer()` 方法。新的 YouTube 播放器实例被保存到 `player` 属性中。

```
setupPlayer(elementId: string) {
  const createPlayer = () => {
    if (window['YT'].Player) {
      this.player = this.createPlayer(elementId);
    }
  };
  this.api.subscribe(createPlayer);
}

createPlayer(elementId: string) {
  const playerSize = {
    height: this.defaultSizes.height,
    width: this.defaultSizes.width
  };
  return new window['YT'].Player(elementId, Object.assign({}, playerSize, {
    videoId: '',
    events: {
      onReady: (ev) => {
        this.zone.run(() => {});
      },
      onStateChange: (ev) => {
        this.zone.run(() => {});
      }
    }
  }));
}
```

太棒了——我们的服务已准备好被消费并创建我们的播放器。现在，我们将创建将使用此服务的播放器组件。

## 播放器组件

**注意：** 本节代码可在 `app/player/player.component.ts` 文件中找到。

首先，我们导入该组件使用的相关核心对象。请注意，模板中嵌套的 HTML 元素是为了样式和可见性决策。需要记住的重要一点是，被引用为 `#ytPlayerContainer` 的 `<div>` 是 YouTube 播放器实例将为播放器创建实际 DOM 的地方。YouTube Iframe API 会创建一个 iframe 来代替它。

```
import { Component, ChangeDetectionStrategy, OnInit, AfterContentInit } from '@angular/core';
import { YoutubePlayerService } from './player.service';

@Component({
  selector: 'player',
  template: `
    <div>
      <div #ytPlayerContainer></div>
    </div>
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
```

接下来，我们声明播放器组件的类。该组件实现了 `AfterContentInit()` 生命周期。只有在组件的内容可用之后，此方法才会运行。我们需要这个生命周期接口，因为 YouTube 播放器实例期望存在一个带有传递给它的相关 `htmlId` 的现有 DOM 元素。因此，此方法中执行了两个重要的设置操作：

1. 我们请求播放器服务加载播放器的 API。这将加载 YouTube iframe API 的外部脚本。
2. 然后，我们使用 `setupPlayer` 方法请求设置播放器。这将订阅 `ReplaySubject` 可观察对象并调用内部的 `createPlayer()` 方法来创建实例。

```
export class Player implements OnInit, AfterContentInit {
  constructor(
    private playerService: YoutubePlayerService,
  ) { }

  ngAfterContentInit() {
    const htmlId = 'yt-player-ng2-component';
    this.playerService.loadPlayerApi();
    this.playerService.setupPlayer(htmlId);
  }
}
```

### 连接播放器视图组件

现在，我们将更新 YouTube-videos 和 now-playing 组件，以便我们可以选择视频并在新的播放器上播放它。

#### 让 YouTube 视频组件播放

首先，将 `PlayerService` 注入到构造函数中。现在是注意到构造函数变得很大的好时机；它期望的参数太多了。我们将在下一章中处理这个问题，并看看如何减少它。出于本章的目的，我们仍将在构造函数中注入此服务。

```
constructor(
  ....
  private playerService: PlayerService,
  private store: Store
) { }
```

接下来，我添加了 `playSelectedVideo(media)` 方法，它期望一个 `GoogleApiYouTubeVideoResource` YouTube 媒体对象。目前，它直接使用播放器服务与 YouTube 播放器 API 交互。在下一章中，我们将使用 store 和 `PlayerActions` 服务配合适当的 action，但目前这样已经足够了。

通常，与大多数媒体播放器一样，当选择了一个媒体进行播放时，它会被添加到当前播放列表。我们可以简单地通过调用已实现的 `queueSelectedVideo` 方法来实现这一点。

```
playSelectedVideo(media: GoogleApiYouTubeVideoResource) {
  this.playerService.playVideo(media);
}

queueSelectedVideo(media) {
  this.store.dispatch(this.nowPlaylistActions.queueVideo(media));
}
```



### 让“正在播放”组件工作起来

我们现在要对“正在播放”组件做同样的处理。`PlayerService` 被注入到构造函数中，并在 `selectVideo` 方法中被用于播放所选媒体文件。

此外，如果“正在播放”组件中已存在该媒体文件，我还想将其标记出来。为此，我使用了 `nowPlaylistService.updateIndexByMedia()` 方法。

``` export class NowPlaying implements OnInit {
....
constructor(
public nowPlaylistService: NowPlaylistService,
private playerService: PlayerService
) {}
selectVideo (media: GoogleApiYouTubeVideoResource) {
this.nowPlaylistService.updateIndexByMedia(media.id);
this.playerService.playVideo(media);
this.nowPlaylistService.updateIndexByMedia(media.id);
}
```

现在，应用程序应该既能播放媒体文件，也能更新正在播放的播放列表，如图 5-5 所示。

![A431785_1_En_5_Fig5_HTML.jpg](img/A431785_1_En_5_Fig5_HTML.jpg)

图 5-5. 播放器正在播放一个媒体文件，该文件在“正在播放”播放列表中被标记

## 服务的 BDD（行为驱动开发）

在本章中，我提到了模拟和测试这两个术语，以及与依赖注入相关的概念。由于服务是标准的 ES6 类，因此编写测试非常容易。

行为驱动开发是一种编写带有测试代码的软件开发策略。BDD 增强了测试驱动开发 (TDD)，其特点在于从业务角度定义测试，并使用更自然的语言来描述预期结果。BDD 建议用简单、平实的英语来描述单元测试。

编写测试是软件开发的一个重要方面。没有什么比看到那些绿色的对勾更令人振奋的了，它告诉你一切都在按预期工作。然而，定义这些预期并确保覆盖所有场景，是开发者——你的责任。

在本节中，我将演示如何为 YouTube 搜索服务编写测试，以确保其行为符合预期。我使用的测试框架是 Jasmine，它是一个 BDD 测试框架。Jasmine 暴露了这些全局函数来定义测试套件、测试用例和预期结果：`describe()`、`it()` 和 `expect()`。你可以在 [`https://jasmine.github.io/`](https://jasmine.github.io/) 了解更多信息。

### 测试设置

首先，导入 YouTube 搜索服务和单元测试所需的依赖项。前两个导入来自 `@angular/core/testing` 包，它们是设置测试环境所必需的。

接下来，由于 http 服务被注入到这个类中，我们需要导入 http 模块；它在后续代码中会被用到。

`YoutubeApiFactory` 类也是如此。但是，这是一个工厂类，用于创建 `YoutubeApiService` 实例。我们必须要模拟其在 YouTube 搜索服务内部使用的函数和属性。

最后，我导入被测试的实际服务 `YoutubeSearch`。将使用这个实际的类来创建一个新实例，稍后将在此单元测试文件中通过断言来验证它。

``` import { TestBed, inject } from '@angular/core/testing';
import { Http, HttpModule } from '@angular/http';
import { YoutubeApiFactory, YoutubeApiService } from './youtube-api.service';
import { YoutubeSearch } from './youtube.search';
```

### 启动测试套件

每个测试套件都以一个 `describe()` 语句开始。它描述了测试套件，实际上是一个函数，其中包含一个或多个测试。我定义了 `service` 变量，它对于在此函数内编写的所有后续测试都是可访问的。

``` describe('Youtube Search Service', () => {
let service: YoutubeSearch;
```

接下来，我使用 Jasmine 的 `beforeEach()` 生命周期钩子。这是一个主要用于为要在此 `describe()` 套件内运行的每个测试设置所需状态的函数。

``` beforeEach(() => {
```

现在，我们需要设置一些对象，这些对象我们希望在创建 `YoutubeSearch` 服务实例之前进行检查和运行。我将使用 Jasmine 的“间谍”功能。

“间谍”是一个模拟对象，包含可以被 Jasmine 追踪的特殊模拟函数。我们可以使用间谍来判断一个函数是否被调用、被调用了多少次、是否带参数调用，甚至是否用特定的参数调用了。

我为 `YoutubeApiService` 设置了一个间谍。在这个阶段，我并不想真正测试这个服务，而是需要它的 API 接口，因为它被用在 YouTube 搜索类内部。我使用 `createSpyObj()` 函数创建一个带有这些特殊函数的间谍对象，以便追踪。

我创建了一个简单的 `YoutubeApiFactory` 对象来替代真实的类。

``` let youtubeApiServiceSpy =  jasmine.createSpyObj('youtubeApiServiceSpy',
[ 'setOptions', 'setConfig', 'isNewSearchQuery',
'setNextPageToken', 'resetPageToken' ]
);
const youtubeApiFactory = {
create: () => youtubeApiServiceSpy
};
```

`YoutubeSearch` 类使用 `list()` 函数来实际执行对 YouTube API 的搜索。我并不想在每次测试时都真正发出这个请求，所以我模拟了这个函数，它应该返回一个类似 Observable API 的对象。由于我只需要这个 API 的 `map` 函数，所以可以通过创建一个简单的对象来轻松模拟，该对象带有一个 `map` 函数，该函数接收一个函数作为参数并使用返回值调用它。

对于 `config` 属性也是如此，它是 Angular 的 `URLSearchParams` 的一个实例。这个类有助于为 URL 搜索参数创建一个类似映射的对象。它暴露了用于设置和获取参数的 `set` 和 `get` 方法，这些方法在 `YoutubeApiService` 类内部被使用。

``` youtubeApiServiceSpy.list = (val) => {
return {
map: (fn) => fn({ items: [ 'mock' ] })
};
};
youtubeApiServiceSpy.config = {
q: '',
get: (q) => youtubeApiServiceSpy.config.q,
set: (q) => youtubeApiServiceSpy.config.q = q
};
```

还有一种监视对象的方法。在这里，我附加了一个监视器来追踪 `YoutubeSearch` 类的 `isNewSearchQuery` 和 `resetPageToken` 函数的调用。我仍然希望这些函数执行代码，所以我使用 Jasmine 的 `.and.callThrough()` 来确保这些函数会被执行。

``` spyOn(YoutubeSearch.prototype, 'isNewSearchQuery').and.callThrough();
spyOn(YoutubeSearch.prototype, 'resetPageToken').and.callThrough();
```

结束这个 `beforeEach` 函数的代码为测试创建了环境。这里使用 `TestBed` 类创建了一个用于测试目的的模块。这也是我指示 Angular 注入一个不同的对象来替代 `YoutubeApiFactory` 实际实现的地方。在这种情况下，由于 `YoutubeApiFactory` 是一个类，Angular 默认会使用 `new` 操作符实例化它，然后注入该实例。但是，我使用 `useValue` 来放置我之前创建的对象 `youtubeApiFactory`，这样 Angular 就可以直接注入这个对象，而跳过实例化过程。

``` TestBed.configureTestingModule({
imports: [ HttpModule ],
providers: [
YoutubeSearch,
{ provide: YoutubeApiFactory, useValue: youtubeApiFactory },
]
});
});



# 测试环境搭建

为了完成测试环境搭建过程，我们需要获取实际的`YouTube-search`实例。我们可以使用导入的`inject`函数来实现这一点。该函数的功能与装饰器`@Inject()`相同；但截至目前，在编写测试时还无法使用装饰器。`Inject`可以在 Jasmine 的`beforeEach`和`it`函数中使用。这就像是我们在组件的构造函数中注入这个服务一样。

一个重要的说明：为了保持代码 DRY（不重复）并避免在每个后续测试中重复注入，我选择将实例保存在`service`变量中，该变量对此套件内的所有测试都是可访问的。

```
beforeEach(inject([YoutubeSearch], (youtubeSearch) => {
service = youtubeSearch;
}));
```

我喜欢从检查构造函数开始。在本例中，构造函数应使用`YoutubeApiFactory`创建一个实例。实际的期望值检查`API`属性是否已定义。

```
it('should have an api instance', () => {
const actual = service.api;
expect(actual).toBeDefined();
});
```

接下来，我需要确保`search`方法执行两个重要操作：

1.  它应检查新查询是否不同（新查询）。
2.  当查询是新的时，它应重置页面令牌。

在这个测试中，我使用 Jasmine 的`toHaveBeenCalled()`匹配器（函数）与对`isNewSearchQuery`和`resetPageToken`的实际函数调用。这正是我之前设置的间谍发挥作用的地方。

```
it('should check if query is new before search', () => {
const actual = service.isNewSearchQuery;
service.search('ozrics');
expect(actual).toHaveBeenCalled();
});
it('should reset page token when query is new', () => {
const query = 'ozrics';
service.search(query);
const actual = service.resetPageToken;
expect(actual).toHaveBeenCalled();
});
```

我想展示的最后一个表达“假”期望的示例是针对`searchMore`功能的。这次，当 YouTube 搜索服务处于“搜索”模式时调用`searchMore`函数，它不应该设置`API`属性的下一个页面令牌。

```
it('should NOT set the next page token when searching and asked to search more', () => {
const query = 'ozrics';
service.searchMore();
const actual = service.api.setNextPageToken;
expect(actual).not.toHaveBeenCalled();
});
```

这结束了 YouTube 搜索服务的测试。在开发过程中，测试解决了巨大的困扰。无需手动反复运行这些场景，该过程变得自动化和文档化。此外，编写测试确保我们反复运行所有场景而不遗漏任何重要内容。我们应用程序的质量、其测试周期以及功能重要性的水平都得到了提升。看到所有绿色对勾是一幅美丽的画卷（图 5-6）。

![A431785_1_En_5_Fig6_HTML.jpg](img/A431785_1_En_5_Fig6_HTML.jpg)

**图 5-6.**
播放器正在播放媒体文件，并在当前播放列表中标记

### 总结

本章内容涵盖了创建服务和整合 RxJS 的强大功能。我从多个角度讨论了创建服务，如下所示：

1.  创建可复用的可注入服务
2.  使用工厂创建实例
3.  将服务作为与第三方 API 交互的“代理”
4.  介绍`ReplaySubject`——一种“可记录的”特殊可观察对象
5.  为服务编写测试

在下一章中，我将重点讨论应用的架构层面——组织与简化应用的代码。随着我们的应用越来越大，我们应该关注它的结构方式、架构由哪些层组成以及每层的角色是什么。我计划在引入一个新的专用层（主要用于异步操作和部分逻辑）的同时，最小化组件中的职责和代码量，该新层将与我们目前通过`store`实现响应式流程相连。

# 6. 使用`ngrx/effects`管理副作用

`随附代码` 本章的基础代码可以在`chapter-06`分支中找到。

在上一章中，我们的应用已成长为一个功能性的应用。我们添加了更多功能，导致增加了更多异步操作。我们使用`ngrx/store`来分发事件。我们已经看到，某些操作可能会引发更多的异步操作，无论是`store`操作还是`service`操作。

目前，我们的应用可能会变得更大，`youtube-videos`组件已经能够处理超出接收状态和显示状态之外的更多职责。

当一个操作导致一个或多个其他操作时，这被视为副作用。为了缓解这种情况并以更合理的方式管理代码，`ngrx/effects`应运而生。

`ngrx/effects`是`ngrx`扩展套件下的另一个工具，它规定了一种管理`ngrx/store`操作副作用的方法。它使用 RxJS 来接入`store`的可观察流，并从旧操作创建新操作。

在本章中，我们将重点使用`ngrx/effects`重新设计应用中的部分逻辑。我们将为应用创建一个更健壮的结构，并定义一个用于管理副作用的稳固层。

## `ngrx/effects`简介

`ngrx/effects`库是作为处理`ngrx/store`副作用的解决方案而开发的。与受 Redux 启发的`ngrx/store`类似，已经有一些库提出了管理副作用的方法，例如`redux-saga`（[`github.com/redux-saga/redux-saga`](https://github.com/redux-saga/redux-saga)）。

让我们回顾一下如何使用`ngrx/effect`扩展的功能在我们的代码中定义副作用。

### `@Effect()` 装饰器

`@Effect()`是一个装饰器，用于定义操作的来源，同时将类的方法或属性标记为效果。一旦连接到`store`的流，一个特定的操作可以被拦截，并将流转换为一个新的操作。

这是一个非常强大的概念，因为它允许我们在一个专门的效果层中声明所有异步源操作。这意味着应用应该执行的所有异步操作都将源自这个效果层。

在我们的代码和`ngrx`套件的上下文中，副作用是指为了响应先前的操作而应分发的操作。可选地，新操作可能会考虑先前操作的负载。

副作用的一个常见用例是登录过程，如图 6-1 所述。`store`分发一个`LOGIN`操作。此操作导致向第三方授权服务发起登录请求。然后，根据此请求的响应和状态，应向`store`分发一个后续操作。此后续操作应该是`LOGIN_SUCCESS`或`LOGIN_FAILURE`操作。

![A431785_1_En_6_Fig1_HTML.gif](img/A431785_1_En_6_Fig1_HTML.gif)

**图 6-1.**
带副作用的登录过程

使用代码，这个片段可能看起来像这样：

```
Class AuthorizationEffects {
constructor(private actions$: Actions) { }
@Effect() logActions$ = this.actions$
.ofType('LOGIN')
.switchMap(action =>
this.auth.login(action.payload)
.map(res => ({ type: 'LOGIN_SUCCESS', payload: res }))
.catch(err => Observable.of({ type: 'LOGIN_FAILURE', payload: err }))
);
}
```

这个过程可以很容易地在`service`或组件中编码。然而，这可能导致复杂的设计，其中组件可能有责任发起登录请求（使用`service`）并处理响应。

`@Effect()`接受一个可选的配置对象，该对象具有一个属性`dispatch: boolean-value`（`true`/`false`），其结果将是禁用由此效果产生的操作的调度。当需要防止副作用调度后续操作时，这很有用。



### 安装与连接 `ngrx/effects`

在创建应用程序的第一个副作用处理器之前，我们先来了解 `ngrx/effect` 的安装流程。`ngrx/effects` 是一个独立的 npm 包，可通过在终端（或命令行）执行以下命令安装：

```bash
npm i @ngrx/effects --save-dev
```

在本项目中，我将所有 effects 都编写在 `core/effects` 目录下——每个功能模块对应一个 effects 类。该目录下有一个 `index.ts` 文件，用于导出包含这些 effects 类实例的数组。

接下来，核心模块导入这个数组。为了连接这些 effects，每个 effect（在 `ngrx/effects` 第 2 版中）需要在 `ngrx/store` 启动后通过 `EffectsModule` 运行。我使用 JavaScript 数组的 `map` 方法对 effects 数组进行一次线性迭代，然后 `run` 每个 effect。请注意，store 是在 `CoreStoreModule` 中初始化的。

```typescript
import { CoreStoreModule } from './store';
import effects from './effects';
@NgModule({
imports: [
CommonModule,
FormsModule,
CoreStoreModule,
...effects.map(effect => EffectsModule.run(effect)),
],
....
})
```

### 创建第一个 Effect

现在，我们来为 Echoes Player 创建第一个副作用。通常，effect 与 reducer 的 actions 相对应。我在 `core/effects` 目录下创建了 `youtube-videos.effects.ts` 文件。

首先，我们导入相关包。`effects` 类实际上是一个可注入到应用中的服务。我从 `ngrx/effects` 包中导入 `Effect` 装饰器，同时导入 `Actions` 类。该类是一个流，包含从应用任何位置分派到 store 的所有 actions。

`toPayload` 导入是一个函数，它直接返回 action 的 payload 属性。

```javascript
function toPayload(action) {
return action.payload;
}
// 或者使用 ES6
const payload = (action) => action.payload;
```

接下来，由于我们要添加与当前应用中异步操作相关的副作用，因此需要导入相应的 `YoutubeVideosActions` 类、`YoutubeSearch` 服务类和 `YoutubeVideosInfo` 服务类。这些服务随后被注入到构造函数中。

```typescript
import { Injectable } from '@angular/core';
import { Effect, Actions, toPayload } from '@ngrx/effects';
import { YoutubeVideosActions } from '../store/youtube-videos';
import { YoutubeSearch } from '../services/youtube.search';
import { YoutubeVideosInfo } from '../services/youtube-videos-info.service';
@Injectable()
export class YoutubeVideosEffects {
constructor(
private actions$: Actions,
private youtubeVideosActions: YoutubeVideosActions,
private youtubeSearch: YoutubeSearch,
private youtubeVideosInfo: YoutubeVideosInfo
) {}
}
```

通过这段代码，我们定义了一个可注入的服务，该服务通过 `actions$`（一个 `Actions` 可观察对象的实例——即 store 的流）连接到 `ngrx/store` 流。在我们将 effect 处理器添加为该类的属性之前，让我们分析一下 youtube-videos 组件的代码，并理解哪些副作用应该被提取到 effects 类中。

### 将逻辑从 youtube-videos 组件提取到 Effect

我们尚未创建 effect。我们要将搜索逻辑从 youtube-videos 组件中提取出来。这样做是因为搜索方法已经变得复杂，并负责多个 action，如下所示：

1.  重置视频数组。
2.  启动搜索操作（异步操作）。
3.  启动另一个异步操作以获取视频的额外元数据。
4.  通过 action 将结果添加到视频数组中。

这个函数中发生了太多事情。让我们让它更清晰、更简洁。

### youtube-videos 组件的更新

目前，我们将只关注 `search` 方法。它应该专注于其目的——发出一个搜索的 action。现在很明显，`search` 只有一个职责，编写测试也变得非常简单。

```typescript
search (query: string) {
this.store.dispatch(this.youtubeVideosActions.searchNewQuery(query));
}
```

现在，我们将开始向新的 `YoutubeVideosEffects` 类添加副作用作为其属性。

## 为 Actions 构建副作用

我们将在 `YoutubeVideosEffects` 类上定义四个副作用。作为参考，我们将前面编号的每个逻辑项都设置为一个副作用。一个副作用由一个或多个 RxJS 操作符组成，如下所示：

1.  当某个 action 被分派时启动。
2.  可能使用过滤、转换或切换到另一个流的操作符。
3.  必须通过返回一个 action 对象（即使用 `map`）来结束。

这是我们将要提取为副作用的旧代码：

```typescript
search (query: string) {
if (this.youtubeSearch.isNewSearchQuery(query)) {
this.store.dispatch(this.youtubeVideosActions.reset());
}
this.youtubeSearch
.search(query)
.map((mediaItems: GoogleApiYouTubeSearchResource[]) => mediaItems.map(video => video.id.videoId))
.switchMap((mediaIds: string[]) => this.youtubeVideosInfo.fetchVideoData(mediaIds.join(',')))
.subscribe(mediaItems => {
this.store.dispatch(this.youtubeVideosActions.addVideos(mediaItems));
});
}
```

在以下部分中，我们将向 `YoutubeVideosEffects` 类添加 effects。请记住，这些 effects 在定义为属性时，将在该类的构造函数阶段运行。

### 副作用：重置视频数组

在搜索 action 发出之前，仅当查询值是一个新值时，才应调用 `reset()` 方法来清空视频数组，以避免包含之前不相关的结果。显然，这是搜索动作的一个副作用。

```typescript
@Effect()
resetVideos$ = this.actions$
.ofType(YoutubeVideosActions.SEARCH_NEW_QUERY)
.map(toPayload)
.filter((query: string) => this.youtubeSearch.isNewSearchQuery(query))
.map(() => this.youtubeVideosActions.reset());
```

使用 `ofType()` 方法，上述代码仅在 `SEARCH_NEW_QUERY` 动作被分派后运行。由于 `this.actions$` 是一个可观察对象，`ofType()` 方法返回此可观察序列，这一事实允许我们继续使用任何 RxJS 操作符。我使用 `filter` 操作符来确保仅当查询值是新值时才会分派 `reset` 动作。



### 副作用：通过 YouTube 搜索服务进行搜索

为了执行实际的搜索，我们将使用与前几章相同的 `youtubeSearch.search()` 方法。借助 `ngrx/effects`，我们可以为同一个动作创建多个副作用；毕竟，它是一个可观察序列，我们可以根据需要多次连接。

但在添加代码之前，我们将在 `youtube-videos.actions.ts` 文件中添加两个新动作：

1.  `SEARCH_START` – 这将负责调用 `youtubeSearch.search()` 方法。
2.  `SEARCH_ENDED_SUCCESS` – 这将声明搜索已成功结束。如果我们想显示一个“旋转器”来表示后台正在处理某些事情，这也会非常方便。

```
static SEARCH_ENDED_SUCCESS = '[YoutubeVideos] SEARCH_ENDED_SUCCESS';
static SEARCH_START = '[YoutubeVideos] SEARCH_START';
.....
searchEndedSuccess(items: GoogleApiYouTubeSearchResource[]): Action {
return {
type: YoutubeVideosActions.SEARCH_ENDED_SUCCESS,
payload: items
};
}
searchStart(query: string): Action {
return {
type: YoutubeVideosActions.SEARCH_START,
payload: query
};
}
```

首先，我决定创建一个可能可与 `searchMore()` 功能复用的副作用。这个副作用将搜索动作转换为一个将发出动作创建器 `searchStart()` 的动作。

```
@Effect()
startSearch$ = this.actions$
.ofType(YoutubeVideosActions.SEARCH_NEW_QUERY)
.map(toPayload)
.map((query) => this.youtubeVideosActions.searchStart(query));
```

在另一个副作用中，我们实际上需要启动一个异步操作——在 YouTube 上进行实际搜索。我们需要告诉可观察序列，是时候切换到一个新的可观察序列了，这个新序列从此刻开始应该发出其值。这就是 `switchMap` 的用武之地。此时需要注意的一个重要点是，`switchMap` 操作符会停止它之前启动的任何请求，并启动一个新的请求。

一旦 `search` 方法的响应成功返回，我将 `items` 数组映射到一个新的视频 ID 数组。我选择调用新的动作创建器 `searchEndedSuccess`，以便在另一个独立的序列中处理它的副作用。

```
@Effect()
searchVideos$ = this.actions$
.ofType(YoutubeVideosActions.SEARCH_START)
.map(toPayload)
.switchMap((query: string) => this.youtubeSearch.search(query))
.map((mediaItems) => mediaItems.map(video => video.id.videoId))
.map((mediaIds) => this.youtubeVideosActions.searchEndedSuccess(mediaIds));
```

### 副作用：获取元数据并添加视频

很好，我们快完成了！现在，我们需要连接第二个异步操作，该操作负责为每个视频获取额外的元数据。我在这里使用相同的 `switchMap` 操作符来将可观察序列切换到 `youtubeVideosInfo.fetchVideoData()` 方法的序列。在调用 `switchMap` 之前，我额外做了一步，将 `mediaIds` 转换为一个以逗号分隔的 ID 字符串。

最终，在 `fetchVideosData()` 请求成功返回后，我们可以使用 `addVideos()` 方法添加 `videos` 响应。可选地，我们可以再采取一步，分派一个动作来声明元数据已就绪。现在，为了简洁起见，我们只使用 `addVideos()` 动作。

```
@Effect()
fetchMetadata$ = this.actions$
.ofType(YoutubeVideosActions.SEARCH_ENDED_SUCCESS)
.map(toPayload)
.map((mediaIds) => mediaIds.join(','))
.switchMap((mediaIds) => this.youtubeVideosInfo.fetchVideoData(mediaIds))
.map((videos) => this.youtubeVideosActions.addVideos(videos));
```

这总结了搜索动作的副作用。我们创建了四个副作用，它们应该在发出搜索动作时触发。让我们看看如何复用其中的一些副作用。

### 副作用：搜索更多功能

搜索更多功能目前由 `youtube-videos` 组件中的两条语句组成：

```
searchMore (query: string) {
this.youtubeSearch.searchMore();
this.search(query);
}
```

这是一个适合作为副作用的候选。我们应该分派一个 `searchMore` 动作，并让一个副作用启动搜索操作。我们已经有了这样一个副作用，所以我们可以复用它。`searchMore()` 方法现在应该是：

```
searchMore (query: string) {
this.store.dispatch(this.youtubeVideosActions.searchMore());
}
```

为了让这段代码正常运行，我们需要将搜索更多动作和动作创建器添加到 `youtube-videos.actions.ts` 文件中：

```
static SEARCH_MORE = '[YoutubeVideos] SEARCH_MORE';
searchMore(): Action {
return {
type: YoutubeVideosActions.SEARCH_MORE
};
}
```

对于 `searchMore` 方法的正确运行，我们需要从 `search` 方法中提取一段代码。搜索更多过程会为 API 设置下一个令牌字符串以进行获取（根据配置，每次设置为获取五十个结果）。`search()` 方法中的以下几行可以被移除。相反，我使用 RxJS 的 `mapTo()` 操作符将 `resetPageToken()` 调用添加到了 `resetVideos$` 副作用中。有了它，第二个可选参数 `shouldBeReset` 也变得多余，可以被移除。

```
search(query: string, shouldBeReset?: Boolean) {
const isNewSearch = this.isNewSearchQuery(query);
if (shouldBeReset || isNewSearch) {
this.resetPageToken();
}
....
}
```

`mapTo()` 操作符会发出一个常量值，而不管流中的源值是什么。如果 `resetPageToken()` 方法返回一个值（例如，时间戳或最后一个页面令牌），该值可用于记忆该值以供各种用例使用，最值得注意的是撤销搜索操作，那么它可能会变得非常有用。

```
@Effect()
resetVideos$ = this.actions$
.ofType(YoutubeVideosActions.SEARCH_NEW_QUERY)
.map(toPayload)
.filter((query: string) => this.youtubeSearch.isNewSearchQuery(query))
.mapTo(() => this.youtubeSearch.resetPageToken())
.map(() => this.youtubeVideosActions.reset());
```

然而，如果我选择坚持“单一职责原则”，我会创建另一个 `@Effect()`，同时使用 `switchMap` 将 `resetPageToken()` 转换为一个可观察对象，并发出一个相关的动作，例如 `PAGE_TOKEN_RESET`。

```
@Effect()
resetVideos$ = this.actions$
.ofType(YoutubeVideosActions.SEARCH_NEW_QUERY)
.map(toPayload)
.filter((query: string) => this.youtubeSearch.isNewSearchQuery(query))
.switchMap(() => Observable.of(this.youtubeSearch.resetPageToken()))
.map(() => ({ type: "PAGE_TOKEN_RESET" }));
```

`searchMore` 的副作用将调用 `youtubeSearch.searchMore()` 方法。作为此动作的副作用，将发出带有空字符串的 `searchStart()` 动作。我在这里使用空字符串是因为 `searchStart(query: string)` 方法需要一个查询值。为了将查询值保留在 `YoutubeSearch` 类中，如果查询值为 `false`，`search` 方法不会更新 `API` 对象的 `q` 参数。如果将空字符串传递给 `if` 语句，它会被视为假表达式。

```
@Effect()
searchMoreVideos$ = this.actions$
.ofType(YoutubeVideosActions.SEARCH_MORE)
.map(toPayload)
.map(() => this.youtubeSearch.searchMore())
.map(() => this.youtubeVideosActions.searchStart(''));
```

让我们看看如何简化这段代码的实现。



## 在 Effect 内部从 Store 中检索数据

我们可以再多花点功夫来精简 `youtubeSearch.search()` 方法的代码，同时让 `searchMoreVideos$` effect 发送实际的查询值。使用空字符串似乎有点奇怪。我们可能希望允许使用空字符串搜索 YouTube API；这将返回最新的结果。有两种选择：

1.  将实际的查询值发送到 `search` 方法
2.  发送一个布尔值

如果我们打算支持第二种选项，就需要在 `search` 方法或 effect 内部以一种略显取巧的方式添加更多逻辑。选择第一种选项会揭示副作用概念的一个很好的补充。这要求我们重新设计视频 reducer 的结构。

### 重构 Reducer

目前，视频 reducer 是一个 YouTube 项目结果数组。从长远来看，将查询值作为状态的一部分可能是值得的。我们已经有了一个需要检索当前查询值的用例。为了实现这一点，我重新设计了视频 reducer，使其采用以下接口：

```typescript
export interface EchoesVideos {
  results: GoogleApiYoutubeVideo[];
  query: string;
  isSearching: boolean;
}
```

这要求我们首先更新视频 reducer 的函数体。我创建了一个 `initialState` 对象作为新状态的默认值。

```typescript
let initialState: EchoesVideos = {
  results: [],
  query: '',
  isSearching: false
};
```

其余针对每个 case 的调整都使用 `Object.assign` 来创建状态的新副本，而现在 `results` 属性是视频数组的引用。

```typescript
export function videos (
  state: EchoesVideos = initialState,
  action: Action
): ActionReducer {
  switch (action.type) {
    case YoutubeVideosActions.ADD:
      return Object.assign({}, state, {
        results: [...state.results, ...action.payload]
      });
    case YoutubeVideosActions.REMOVE:
      return state;
    case YoutubeVideosActions.RESET:
      return Object.assign({}, state, { results: [] });
    default:
      return state;
  }
}
```

在我们修改这个 reducer 的同时，也是添加一些与搜索相关 action 处理程序的好时机。我们将更新该 reducer 状态中的新 `query` 属性以及搜索过程的状态。以下是其余 switch case 的内容：

```typescript
case YoutubeVideosActions.SEARCH_START:
  return Object.assign({}, state, {
    isSearching: true
  });
case YoutubeVideosActions.SEARCH_ENDED_SUCCESS:
  return Object.assign({}, state, {
    isSearching: false
  });
case YoutubeVideosActions.SEARCH_NEW_QUERY:
  return Object.assign({}, state, {
    query: action.payload
  });
```

这也要求我们更新 youtube-videos 组件。我们在 `ngOnInit()` 生命周期中更新 `videos$` 属性的类型及其 store 的选择器函数。

首先，我导出了 `youtube-videos.reducer.ts` 文件中的特定类型：

```typescript
export type GoogleApiYoutubeVideo = GoogleApiYouTubeVideoResource | Object;
```

接下来，我在 youtube-videos 组件中添加了以下类型：

```typescript
import { EchoesVideos, videos, YoutubeVideosActions, GoogleApiYoutubeVideo } from '../core/store/youtube-videos';
```

然后，我将 `videos$` 属性更新为新的 `GoogleApiYoutubeVideo` 数组类型的可观察对象及其选择器。我们还可以从构造函数中移除 `YoutubeSearch` 和 `YoutubeVideosInfo` 的依赖注入，因为它们在这个组件的任何地方都没有被使用：

```typescript
export class YoutubeVideosComponent implements OnInit {
  videos$: Observable<GoogleApiYoutubeVideo[]>;
  // ...
  constructor(
    private youtubeVideosActions: YoutubeVideosActions,
    private nowPlaylistActions: NowPlaylistActions,
    private playerService: PlayerService,
    private store: Store
  ) {
  }
  ngOnInit() {
    this.videos$ = this.store.select(state => state.videos.results);
  }
  // ...
}
```

在继续讨论搜索服务之前，我们还需要更新 `youtube-videos` reducer 的单元测试。

### 更新 Reducer 的测试

每次代码重构都伴随着更新其测试的责任。如果你采用 TDD 或 BDD 风格进行开发，测试应该始终在后台的终端中运行，因此当测试出现错误时，你应该能看到红色的通知，如图 6-2 所示。

![A431785_1_En_6_Fig2_HTML.jpg](img/A431785_1_En_6_Fig2_HTML.jpg)

图 6-2. 当测试失败时，会显示红色通知

为了修复 reducer 的错误，我们将根据最新的更改更新代码，这可能会导致我们删除不必要的测试或更新其断言。

视频状态现在是一个对象，因此我们必须更新每个 spec 中创建初始模拟视频状态的代码。为此，我创建了一个 `createStateMock` 函数，它返回一个模拟的状态对象。我使用了 ES6 的参数默认特性，以便在未发送值时将空数组分配给 `results`。该函数接受一个可选的 `results` 数组参数，这一事实将使重构变得容易，如下面的伪代码片段所述：

```javascript
const createStateMock = (results = []) => {
  return Object.assign({ query: '', isSearching: false }, {
    results
  });
};
const oldState = [...mockedState];
// 将变为：
const state = createStateMock([...mockedState]);
```

下一个更新是修复任何引用 `results` 数组的测试，使其引用数组的正确引用。例如，`actual.length` 对象现在将是 `actual.results.length`。

```javascript
it('应该 ADD 视频', () => {
  const state = createStateMock([...mockedState]);
  const actual = videos(state, youtubeVideosActions.addVideos(YoutubeMediaItemsMock));
  const expected = [...state.results, ...YoutubeMediaItemsMock];
  expect(actual.results.length).toBe(expected.length);
});
```

现在 youtube-videos 的单元测试已经修复，我们可以继续讨论搜索服务的单元测试，并更新检查 `resetPageToken()` 方法的测试。

### 更新 YouTube 搜索服务的测试

YouTube 搜索服务的测试也需要更新。我们在创建副作用时重构了 `search` 方法和该类的其他部分，因此测试也必须更新。

首先，引用已移除的 `isNewSearchQuery` 方法的代码也可以安全地移除。我从 `youtube-videos.effects.spec.ts` 文件中移除了 "it should should check if query is new before search." 这个 spec。

其次，检查重置页面令牌的测试也应该更新。因为 `resetPageToken` 方法调用了 `api` 属性的 `resetPageToken` 方法，我们可以轻松地将测试更新为：

```javascript
it('应该重置页面令牌', () => {
  const query = 'ozrics';
  service.resetPageToken();
  const actual = service.api.resetPageToken;
  expect(actual).toHaveBeenCalled();
});
```

现在，是时候更新 `search-more` effect 了，以便它能够在 effect 的流中从 store 检索最新状态。



### 将 Store 添加到 Effect 的流中

我想介绍 RxJS 的一个新操作符——`withLatestFrom(...observables)`。这是一个组合操作符，允许我们将一个或多个可观察对象（作为参数）的最新发出的值与当前流进行组合。

组合的结果以数组形式返回，数组中的每个对象代表每个可观察对象发出的值。为了重构 `searchMore` 操作的副作用，我们可以像下面这样使用 `withLatestFrom()` 组合操作符：

```typescript
import 'RxJS/add/operator/withLatestFrom';
....
@Effect()
searchMoreVideos$ = this.actions$
.ofType(YoutubeVideosActions.SEARCH_MORE)
.map(toPayload)
.map(() => this.youtubeSearch.searchMore())
.withLatestFrom(this.store.select(state => state.videos))
.map((state) => this.youtubeVideosActions.searchStart(state[1].query));
```

通过这次更新，我们可以让 `youtubeSearch.search()` 方法更加精简，同时也可以去掉 `if` 语句：

```typescript
search(query: string) {
  this.api.config.set('q', query);
  this.isSearching = true;
  return this.api.list('video')
    .map((response: any) => {
      this.isSearching = false;
      return response.items;
    });
}
```

现在，我们可以继续处理下一个副作用类——`now-playlist` effects 类。这个类应该处理与 `now-playlist` reducer 中的操作相关的所有副作用。

### 将非可观察对象转换为可观察对象

我们还可以通过副作用进一步“清理”`youtube-videos` 组件。`playSelectedVideo(media)` 方法承担两个职责：

1.  从结果列表中播放选中的媒体项
2.  将该媒体项添加（排队）到当前播放列表

它使用播放器服务播放选中的媒体，并通过组件的 `queueSelectedVideo` 方法调用一个排队操作。这是一个很适合创建副作用的场景。目前 `playSelectedVideo` 的代码如下：

```typescript
playSelectedVideo (media: GoogleApiYouTubeVideoResource) {
  this.playerService.playVideo(media);
  this.queueSelectedVideo(media);
}
```

这段代码还存在一个错误——当首次加载播放器时，它不会在当前播放列表中标记选中的媒体。

使用与 `search` 方法重构相同的思路，我将这段代码修改为从 `NowPlaylistActions.selectVideo()` 分发一个已有的操作（通过操作创建器）。该函数的 reducer 会更新当前选中的视频 ID。我将创建一个 `now-playlist` effect 类，用于处理 YouTube 播放器中的实际播放操作，并将媒体排队到 `NowPlaylistVideos` 属性中。

我在 `core/effects` 目录下的一个新文件中添加的代码，导入了处理这些副作用所需的依赖项——`PlayerService` 和 `NowPlaylistActions`：

```typescript
import { Injectable } from '@angular/core';
import { Actions, Effect, toPayload } from '@ngrx/effects';
import { NowPlaylistActions } from '../store/now-playlist';
import { PlayerService } from '../services/player.service';

@Injectable()
export class NowPlaylistEffects {
  constructor(
    private actions$: Actions,
    private nowPlaylistActions: NowPlaylistActions,
    private playerService: PlayerService,
  ) {}
}
```

`now-playlist` 的 `select` 操作的第一个副作用会将选中的媒体排队到列表中，以便应用渲染更新后的列表：

```typescript
@Effect()
queueVideo$ = this.actions$
  .ofType(NowPlaylistActions.SELECT)
  .map(toPayload)
  .map((media) => this.nowPlaylistActions.queueVideo(media));
```

`now-playlist` 的 `select` 操作的第二个副作用将使用播放器服务播放选中的媒体。在这个 effect 中，我使用了 `dispatch: false` 来指示此副作用不应期望分发后续操作。

```typescript
@Effect({ dispatch: false })
playVideo$ = this.actions$
  .ofType(NowPlaylistActions.SELECT)
  .map(toPayload)
  .mapTo((media) => this.playerService.playVideo(media));
```

这两个副作用修复了在当前播放列表中播放、排队和标记当前媒体的行为。它对 `youtube-videos` 组件的影响体现在两个方面：

1.  `playSelectedVideo` 方法只分发一个操作；添加此视频的副作用在 `now-playlist.effects` 类中处理。
2.  构造函数不再需要播放器服务。

```typescript
export class YoutubeVideosComponent implements OnInit {
  constructor(
    private youtubeVideosActions: YoutubeVideosActions,
    private nowPlaylistActions: NowPlaylistActions,
    private store: Store
  ) {}
  ....
  playSelectedVideo (media: GoogleApiYouTubeVideoResource) {
    this.store.dispatch(this.nowPlaylistActions.selectVideo(media));
  }
}
```

由于 effects 类是服务，我们还可以编写单元测试，并根据分发的操作和发送的载荷，为每个 effect 设置预期结果。

### 测试 Effects

Effects 的测试方式与服务的测试方式类似。事实上，在开发过程中编写测试非常重要，因为它会影响代码设计并阐明其目的。

#### 必要的导入

首先，我们需要导入所需的包。与我对服务进行的测试设置类似，我从 `angular/core/testing` 包中导入 `inject` 和 `TestBed`。我还导入注入到 `effects` 类中的相关包；除了 `YoutubeVideosActions` 之外，这些包将在每个测试用例中被模拟，因为我们实际上不想为每个测试搜索 YouTube。相反，我们假设响应是正确的（或错误的），并检查应该处理该响应的 effect。

```typescript
import { inject, TestBed } from '@angular/core/testing';
import { Store } from '@ngrx/store';
import { EffectsTestingModule, EffectsRunner } from '@ngrx/effects/testing';
import { YoutubeSearch } from '../services/youtube.search';
import { YoutubeVideosInfo } from '../services/youtube-videos-info.service';
import { YoutubeVideosEffects } from './youtube-videos.effects';
import { YoutubeVideosActions } from '../store/youtube-videos';
```



### 特效的测试环境搭建

与每个测试一样，`describe()` 函数会创建一个新的测试套件。我定义了两个将在本套件其余部分使用的变量。这些变量将针对每个测试用例被赋予新对象。

```
describe('Youtube Videos Effect', () => {
let runner: EffectsRunner;
let youtubeVideosEffects: YoutubeVideosEffects;
```

在第一个 `beforeEach` 代码块中，我使用 `jasmine.createSpyObj()` 为每个服务创建了一个间谍。使用此方法时，第一个参数在 Jasmine 内部的类似“哈希映射”的间谍仓库中声明一个新键。第二个参数接受一个字符串数组，用于创建可被跟踪和“监视”的桩函数。最后，我使用 `TestBed.configureTestingModule` 方法，以 `EffectsTestingModule` 作为容器模块，为 `effects` 类创建了一个测试环境。通过使用 `useValue` 键引用每个间谍，我将创建的间谍提供给此模块中的每个服务。

请注意，我手动设置了 `youtubeSearchSpy` 上的 `isNewSearchQuery` 方法，以便调整其值，从而测试两种布尔值（true 和 false）。为此，我只需将 `isNewSearchQuery` 变量设置为测试用例所需的值。

```
beforeEach(() => {
const storeSpy = jasmine.createSpyObj('storeSpy', [
'dispatch', 'subscribe', 'select'
]);
const youtubeSearchSpy = jasmine.createSpyObj('youtubeSearchSpy', [
'resetPageToken', 'search', 'searchMore'
]);
youtubeSearchSpy.isNewSearchQuery = () => isNewSearchQuery;
const youtubeVideosInfoSpy = jasmine.createSpyObj('youtubeVideosInfoSpy', [
'fetchVideoData'
]);
TestBed.configureTestingModule({
imports: [
EffectsTestingModule
],
providers: [
YoutubeVideosEffects,
{ provide: Store, useValue: storeSpy },
{ provide: YoutubeSearch, useValue: youtubeSearchSpy },
{ provide: YoutubeVideosInfo, useValue: youtubeVideosInfoSpy },
YoutubeVideosActions
]
});
});
```

第二个 `beforeEach()` 代码块注入在测试模块引导过程中初始化的对象。我保存了 `runner` 和 `youtubeVideosEffects` 对象，以便在每个测试用例中引用它们。

```
beforeEach(inject([
EffectsRunner, YoutubeVideosEffects
],
(_runner, _youtubeVideosEffects) => {
runner = _runner;
youtubeVideosEffects = _youtubeVideosEffects;
}
));
```

现在我们已经为 YouTube 视频效果类搭建好了测试环境，就可以开始编写测试用例了。

### 为特效创建测试用例

每个测试用例都应反映针对源动作应采取的副作用。如果我们在开始编码之前编写期望值，就可能发现应该创建哪些副作用。

当我们重构 youtube-videos 组件的代码以使用副作用时，我们已经定义了这些期望值。

### 一个简单的特效测试

我们将从重置视频数组开始。简单来说，当我们使用新词条搜索视频时，视频数组应被重置。

首先，我创建将要测试其副作用的源动作：`SEARCH_NEW_QUERY`。接着，我定义期望被分发的动作：`RESET`。我使用在第二个 `beforeEach` 代码块中分配的 `runner` 对象。这是一个基于 `ReplaySubject` 的可观察对象，该对象在前一章中介绍过。我使用 `queue` 方法来发出源动作。为了断言此副作用的期望值，我直接订阅了属性引用：`searchVideos$`。

```
it('should reset when searching new videos', () => {
const action = {
type: YoutubeVideosActions.SEARCH_NEW_QUERY,
payload: 'testing'
};
const expected = {
type: YoutubeVideosActions.RESET
};
runner.queue(action);
youtubeVideosEffects.searchVideos$.subscribe(result => {
expect(result).toEqual(expected);
});
});
```

### 使用间谍测试特效

`SEARCH_NEW_QUERY` 的第二个测试将检查 `resetPageToken` 方法是否已被调用。为此，我需要获得注入的 `youtubeSearchSpy` 服务类的引用。我现在可以使用 `inject` 函数来获取对 YouTube 搜索服务的引用。这将返回 `youtubeSearchSpy` 的引用，因为我已经指示 Angular 在注入 `YoutubeSearch` 时提供该间谍对象。

接下来，与之前的测试类似，我为 `SEARCH_NEW_QUERY` 创建一个源动作，并将其加入 `runner` 的队列。此测试的期望是确保 `resetPageToken` 方法已被实际动作调用。

```
it('should reset page token when searching new videos', inject(
[YoutubeSearch],
(youtubeSearchSpy) => {
const action = {
type: YoutubeVideosActions.SEARCH_NEW_QUERY,
payload: 'testing'
};
runner.queue(action);
youtubeVideosEffects.resetVideos$.subscribe(result => {
expect(youtubeSearchSpy.resetPageToken).toHaveBeenCalled();
});
}));
```

### 使用动作创建器测试特效

`SEARCH_NEW_QUERY` 动作的第三个副作用存在于一个单独的新的副作用中：`SEARCH_START` 动作。此动作的预期副作用是分发一个 `SEARCH_START` 动作，该动作包含随载荷一起发送的查询条件。

在此测试用例中，我再次使用 `inject()` 来注入 `YoutubeVideosActions` 实例。这是一个好机会，可以通过使用此类的动作创建器来减少 `action` 和 `expected` 对象的代码。在此测试用例中，我检查从该副作用分发的动作是否与从 `action` 对象分发的查询值相同。

```
it('should dispatch a search start action when searching new query', inject(
[ YoutubeVideosActions ],
(youtubeVideosActions: YoutubeVideosActions) => {
const action = youtubeVideosActions.searchNewQuery('guitar tracks');
const expected = youtubeVideosActions.searchStart(action.payload);
runner.queue(action);
youtubeVideosEffects.startSearch$.subscribe(result => {
expect(result).toEqual(expected);
});
}));
```



### 使用 Store 和 Observables 测试 Effects

一种重要的测试类型是验证某个 effect 是否为 `SearchMore` 动作的副作用，该 effect 使用 `withLatestFrom()` 运算符从 store 中的 `videos` 对象获取最新值。

为了进行测试，我们需要模拟 `store.select()` 的返回值。为此，我更新了第一个 `beforeEach()` 代码块中的代码。我创建了一个模拟的 `select()` 方法，它使用 `Observable.of` 创建一个静态 observable，该 observable 输出分配给它的状态对象——即 `videosStateMock` 变量。我添加这个变量是为了模拟 store 中的视频状态，以便在测试中访问和更新其属性。

```
describe('My Effect', () => {
....
let videosStateMock = {
query: ''
};
beforeEach(() => {
const storeSpy = jasmine.createSpyObj('storeSpy', [
'dispatch', 'subscribe'
]);
storeSpy.select = () => Observable.of(videosStateMock);
...
});
});
```

在这个测试中，我创建了一个待分发的 `SEARCH_MORE` 动作。请注意，该动作没有携带任何 payload（如查询值），因此它应该从 store 中获取查询值。为了测试这一点，我随后通过将值赋给 `videosStateMock` 来定义查询值。接下来，我将预期的动作对象设置为类型为 `SEARCH_START` 的动作，其 payload 携带相同的查询值——在本例中为 `ambient music`。

```
it('should start search with the existing query when searching more', () => {
const action = {
type: YoutubeVideosActions.SEARCH_MORE
};
videosStateMock.query = 'ambient music';
const expected = {
type: YoutubeVideosActions.SEARCH_START,
payload: videosStateMock.query
};
runner.queue(action);
youtubeVideosEffects.searchMoreVideos$.subscribe(result => {
expect(result).toEqual(expected);
});
}));
```

此技术适用于任何应返回 observable 的运算符，例如 `switchMap`、`mergeMap` 等。现在所有测试都已通过，如图 6-3 所示。

![A431785_1_En_6_Fig3_HTML.jpg](img/A431785_1_En_6_Fig3_HTML.jpg)

图 6-3.

播放器正在播放一个媒体项，该项已在“正在播放”播放列表中被标记

至此，`ngrx/effects` 的集成已完成。此外，`ngrx/effects` 扩展还提供了更多可用于处理副作用的功能。

## ngrx/effects 的更多 API 特性

`ngrx/effects` 模块包含其他可能在不同情况下有用的功能。

### 使用 mergeEffects 合并 Effects

你可以选择在任何副作用执行完毕后创建一个动作。如果你想将一个副作用类专门用于某个动作类，这可能会很有用。简而言之，你可以通过订阅一个 effects 类来触发另一个类的副作用或动作。

在这个例子中，我订阅了 `youtubeVideosEffects` 类。每当有副作用执行时，订阅的函数就会运行，并传递该副作用所产生的动作对象。我选择对 `youtubeVideosEffects` 类的每个副作用都触发 `nowPlayingActions` 的动作创建器 `updateList`，并传递该动作的 payload。请记住：在 `ngOnDestroy` 生命周期方法中使用 `EffectsSubscription` 实例取消订阅非常重要。

注意

`updateList` 只是一个动作示例。我们并未在此应用的代码中创建这个动作。

```
import { mergeEffects } from '@ngrx/effects';
...
class YoutubeVideosComponent {
constructor(
private youtubeVideosActions: YoutubeVideosActions,
private nowPlaylistActions: NowPlaylistActions,
private store: Store,
private youtubeVideosEffects: YoutubeVideosEffects,
private subscription: EffectsSubscription
) {}
ngOnInit() {
this.videos$ = this.store.select(state => state.videos.results);
mergeEffects(this.youtubeVideosEffects)
.subscribe((action) => {
this.store.dispatch(this.nowPlaylistActions.updateList(action.payload))
});
}
ngOnDestroy {
this.subscription.unsubscribe();
}
}
```

还有一个 API 可以使用 `this.subscription.addEffects([ effectsClassInstance ])` 向当前订阅添加更多 effects。如果一个 effects 类属于某个特定模块，或者它通过一个独立的注入器（而非应用的注入器）被注入，这将会很有用。

使用此功能的一个好例子是，当你有一个应用的公共副作用类，该副作用也可能在某个特性模块的副作用中被处理。以 Echoes Player 为例，我们可能会有一个应用级别的 `PLAY_MEDIA` 动作副作用，它将用于在应用的播放器中播放一个媒体项。如果为 `YoutubeVideos` 组件实现了一个副作用类，那么这个动作将触发一个副作用，该副作用必须在显示有“正在播放”徽章的众多视频卡片中标记出当前选中的媒体项。

### 总结

在本章中，我讨论了如何创建一个副作用层来处理异步请求和分离关注点。我们通过以下操作重构了应用的代码：

1.  从复杂代码中创建副作用  
2.  测试使用 `ngrx/effects` 创建的几种类型的副作用  
3.  重构 reducer  
4.  重构单元测试  

以下是本章的一些重要要点：

*   尽可能保持组件方法的简洁。
*   从一个组件的方法中只分发一个动作。
*   带着设计和测试去解决代码挑战。
*   Effects 类对于处理异步操作非常有用。
*   记得在服务的异步方法中返回一个 observable；这在许多情况下（尤其是与 effects 类配合使用时）是可复用的。
*   在重构代码时记得更新测试。如果你采用 BDD（行为驱动开发）方法，这将会自然而然地完成。
*   为每个组件、服务和函数应用“单一职责原则”非常重要。

下一章将重点介绍常见解决方案，其中涉及在应用一些使用 `ngrx` 进行 Angular 开发的良好实践的同时添加功能。我还将讨论如何使用响应式表单，以及它如何与 `ngrx` 完美结合。

# 7. 响应式表单与常见解决方案

在上一章中，我介绍了 `ngrx/effects`，用于在我们应用的独立层中管理动作的副作用。`ngrx/effects` 是对基于 Angular 的应用中软件架构的补充，并使用 RxJS 进行响应式编程。

现在是时候微调我们的应用并熟悉更多响应式视角了。

在本章中，我们将重点放在为搜索功能使用响应式表单上，同时应用响应式编程来解决 Angular 应用中的一些常见挑战。我将介绍更多 RxJS 和 `ngrx` 的概念和功能，它们可能使我们的代码更易读、更易维护和更易测试。

## 深入了解响应式表单

响应式表单是一种以响应式编程风格构建和定义表单的新技术。它们通过将数据模型与 UI（模板）进行显式分离，并（通常）在组件的类代码中构建它们来实现这一点。

响应式表单是使用 `FormBuilder` 创建的。`FormBuilder` 有助于创建表单控件对象树，同时使用指令将其绑定到 HTML 表单模板。

响应式表单事件基于 observables，这一事实使我们能够观察表单状态的变化并对这些变化做出反应。

选择使用响应式表单可以让我们轻松测试和验证表单在组件中的行为和显示方式。它还允许我们以很少的精力扩展和扩展表单模型。



### 切换到响应式表单

要开始使用响应式表单，需要将当前的表单模块替换为响应式表单模块。具体操作是在 `src/app/core/index.ts` 文件中，加载 `ReactiveFormsModule` 来替代 `FormsModule`，并将其添加到 `@NgModule()` 装饰器元数据中的 `imports` 和 `exports` 数组中。

```
...
import { ReactiveFormsModule } from '@angular/forms';
...
@NgModule({
imports: [
ReactiveFormsModule
],
exports: [
ReactiveFormsModule
]
})
export class CoreModule { }
```

现在我们的应用已经加载了 `ReactiveFormsModule`，接下来就可以在组件代码中声明响应式表单了。

### 创建响应式搜索表单

目前，Echoes Player（精简版）应用有一个用于搜索视频的表单。这个表单是模板驱动的，它使用元素引用来将输入值传递给 `search` 方法。为了切换到响应式表单，我采取了以下步骤。

### 使用 `FormBuilder` 创建响应式表单

`FormBuilder` 是一个便捷的可注入类，用于声明表单。它包含创建 `FormGroup` 和 `FormControl` 的简写方法，这两个都是类。

首先，我将 `FormBuilder` 类注入到 `youtube-videos` 组件的构造函数中。我创建了一个名为 `searchForm` 的属性，它将保存对表单模型的引用，该模型将通过 `FormBuilder` 创建。

```
export class YoutubeVideosComponent implements OnInit {
videos$: Observable;
searchForm: FormGroup;
constructor(
private youtubeVideosActions: YoutubeVideosActions,
private nowPlaylistActions: NowPlaylistActions,
private store: Store,
private formBuilder: FormBuilder
) {
}
...
}
```

**注意**

可以使用相同的 `this.formBuilder.group()` 方法让 `FormGroup` 包含额外的嵌套表单组。

接下来，我添加了一个 `setupForm` 方法，用于封装表单的创建过程。请注意，我使用了 `group` 方法来创建一个顶级的 `FormGroup`。在其中，我定义了 `mediaSearch` 值，稍后它将绑定到 `mediaSearch` 输入框。注意，在这种情况下，`FormBuilder` 抽象了为 `mediaSearch` 输入元素创建 `FormControl` 的过程。最后，我在组件的 `ngOnInit` 生命周期钩子中调用了这个方法：

```
ngOnInit() {
this.videos$ = this.store.select(state => state.videos.results);
this.setupForm();
}
setupForm() {
this.searchForm = this.formBuilder.group({
mediaSearch: ''
});
}
```

最后一步是更新 `search()` 方法。现在，它应该从响应式表单属性 `searchForm` 中获取用户的输入值。为此，我引用了 `this.searchForm.value`，它返回表单数据模型的最新更新值。这将反映出所有使用 `FormBuilder` 定义并已在组件模板中绑定的表单元素的值。然后，我就可以直接引用包含输入框值的 `mediaSearch` 值了。

```
search (query: string) {
this.store.dispatch(this.youtubeVideosActions
.searchNewQuery(this.searchForm.value.mediaSearch));
}
```

现在，我们可以将表单绑定到组件的模板。在这种情况下，组件模板的更新反映了两处更改：

1. `[formGroup]` 指令 – 它将 `searchForm` 模型声明与表单绑定起来。这是将整个表单及其子元素绑定到表单嵌套控件所必需的指令。
2. `formControlName` 属性指令 – 它被赋值为合适的属性名称，即我们在 `setupForm()` 方法中定义的那个。因此，在组件初始化时该方法中赋值的任何值（目前是一个空字符串）都可以在此处使用。

```
@Component({
selector: 'youtube-videos',
template: `

...
`
})
```

完成此更新后，您可以运行项目，体验与之前相同的效果，但代码更少，并且已经实现了响应式表单。

## 使用新特性增强表单

我之前提到，使用响应式表单，我们可以轻松地扩展表单模型。这意味着，我们可以在为应用优雅地添加更多功能的同时，向表单结构中添加更多的模型数据。利用响应式表单的响应式特性，我们可以观察表单值的变化，并使用 RxJS 操作符对这些变化做出响应。

### 添加预设表单控件

我想为应用的搜索添加一个预设功能，使其显示为一组按钮。每个按钮代表一个影响搜索查询的预设。例如，我发现自己经常搜索“smashing pumpkins live”。这里的“live”是一个对其他查询也同样适用的预设，所以，与其让你手动输入，不如设置一个按钮。我要添加的视图如下面的图 7-1 所示。

![A431785_1_En_7_Fig1_HTML.jpg](img/A431785_1_En_7_Fig1_HTML.jpg)

图 7-1.

搜索栏中的预设按钮

首先，我将使用相关的数据属性 `preset` 来更新表单的数据模型。由于这些将是单选按钮，每个按钮的值是一个字符串。作为默认值，我希望为“任意”预设使用一个空字符串，这与旧的搜索表单是向后兼容的。

```
setupForm() {
this.searchForm = this.formBuilder.group({
mediaSearch: '',
preset: ''
});
}
```

我们需要向组件的模板中添加相关的 HTML 代码。由于与预设按钮的交互是搜索表单的一部分，我将 `btn-group` HTML 代码追加到了表单元素内部，该表单元素已绑定到模型的 `searchFrom` 属性。

```
@Component({
selector: 'youtube-videos',
template: `
....

任意

专辑

现场

```

### 响应表单变化

现在到了我们可以使用 RxJS 的部分了。每次预设设置发生变化时，我都希望更新相关数据，并使用新选择的预设发起一个新的搜索。为了实现这个功能，我们需要对应用代码进行几处修改。

1. 使用一个新的 `presets` 属性更新 `YoutubeVideos` 组件的 reducer。
2. 创建一个新的 action 来更新预设。
3. 为 `YoutubeVideos` 组件更新相关的预设处理器。
4. 更新 `YoutubeVideos` 组件副作用类中的 `search()` 方法，以添加预设。
5. 当预设改变时触发搜索。

#### 更新 Reducer 和 Actions

为了更新 reducer，我向该 reducer 的接口添加了一个 `preset` 条目，并更新了初始状态对象，为新添加的 `preset` 条目设置了一个默认的空字符串。

```
// app/core/store/youtube-videos/youtube-videos.reducer.ts
export interface EchoesVideos {
results: GoogleApiYoutubeVideo[];
query: string;
preset: string;
isSearching: boolean;
}
let initialState: EchoesVideos = {
results: [],
query: '',
preset: '',
isSearching: false
};
```

下面的更新在 `videos` reducer 函数内部添加了一个 case 处理，用于处理新的 action `SEARCH_PRESET`。这段代码简单地更新了状态对象中的 `preset`。我还进行了更新，将新的 action 添加到了 `youtube-videos` actions 类中。

```
// app/core/store/youtube-videos/youtube-videos.reducer.ts
...
case YoutubeVideosActions.SEARCH_PRESET:
return Object.assign({}, state, {
preset: action.payload
});
...
// app/core/store/youtube-videos/youtube-videos.actions.ts
export class YoutubeVideosActions {
static SEARCH_PRESET = '[YoutubeVideos] SEARCH_PRESET';
updatePreset(preset: string): Action {
return {
type: YoutubeVideosActions.SEARCH_PRESET,
payload: preset
};
}
}
```



### 处理预设变更

响应式表单会将表单模型暴露为可观察的数据流，我们可以将其作为数据源来观察并响应变更。每个 `FormGroup` 对象都有一个 `valueChanges` 可观察属性，它是一个 `RxJS Subject`，可以使用 RxJS 操作符进行操作。需要注意的是，`valueChanges` 可观察对象会为每个表单控件发出完整的更新后模型。

为了响应预设变更，我使用了多个 RxJS 操作符并引入了一个新操作符 `pairwise()`。该操作符允许我们获取之前和当前发出的值，并将它们作为数组一起发出。这对我们很有帮助，因为我们需要区分预设是否已更改，然后调度相关操作。结合 `filter()` 操作符，我们可以确保仅在预设表单控件的前一个值和当前值不同时，才会调用 `onPresetChange()`。

`patchValue` 是一个方法，允许我们更新表单控件的值，同时发出关于此变更的通知（就像用户实际修改了它一样）。由于 `pairwise` 操作符会“等待”直到有第二个值出现，因此我使用 `patchValue` 来模拟预设的第一个值。如果不调用此方法，当用户选择其他预设之一时，`pairwise` 操作符会阻止数据流继续，直到它收到两个值。

```
setupForm(){
  ...
  this.searchForm.valueChanges
    .map((changes) => changes.preset)
    .pairwise()
    .filter((presets) => presets[0] !== presets[1])
    .map((presets) => presets[1])
    .subscribe((preset ) => this.onPresetChange(preset));
  this.searchForm.patchValue({ preset: '' });
}

onPresetChange (preset) {
  this.store.dispatch(this.youtubeVideosActions.updatePreset(preset));
}
```

### 更新副作用

目前，搜索操作仅使用查询参数的值来调用。为了添加预设支持，我需要对 `youtube-videos.effects.ts` 文件进行更新。我使用 `withLatestFrom()` 操作符添加了视频状态的最新值。然后，我更新了 `switchMap()` 参数，使其接收一个状态数组。索引 0 处的状态是随 `SEARCH_START` 动作一起发送的查询，而索引 1 处的状态是完整的视频状态。我使用这两个状态来构造合适的查询字符串，其中包含查询值和预设值。

```
@Effect()
searchVideos$ = this.actions$
  .ofType(YoutubeVideosActions.SEARCH_START)
  .map(toPayload)
  .withLatestFrom(this.store.select(state => state.videos))
  .switchMap((states: any[]) => this.youtubeSearch.search(`${states[1].query} ${states[1].preset}`))
  .map((mediaItems) => mediaItems.map(video => video.id.videoId))
  .map((mediaIds) => this.youtubeVideosActions.searchEndedSuccess(mediaIds));
```

此副作用的实现结果完全达到了我的预期——在已选择“专辑”预设的情况下，向 YouTube 数据 API 查询 `chillout`，如图 7-2 所示。

![A431785_1_En_7_Fig2_HTML.jpg](img/A431785_1_En_7_Fig2_HTML.jpg)

**图 7-2.** 带查询参数向 YouTube API 发送的请求

现在，我们将介绍另一个可以通过副作用处理器处理的用例。

### 预设变更时触发搜索

此步骤是一个可选功能。但它展示了 ngrx/effects 如何很好地适应此场景，并且可以相当容易地集成到应用程序功能中，而不会影响其核心业务。

为此功能，我为 `SEARCH_PRESET` 动作添加了两个副作用：`updatePreset` 和 `searchWithNewPreset`。需要执行以下操作才能正确触发搜索功能：

1. 由于这实际上是一个新的搜索查询，我们需要重置页面令牌。
2. （可选）我们需要重置结果数组（如果我们希望只显示与当前查询和预设相关的结果）。
3. 我们需要使用相同的查询值触发一个搜索动作。

在下面的代码片段中，我添加了两个副作用来反映我刚才描述的操作。第一个副作用实现了前两个操作，而第二个副作用实现了第三个操作和实际的搜索。

```
// src/app/core/effects/youtube-videos.effects.ts

@Effect()
updatePreset$ = this.actions$
  .ofType(YoutubeVideosActions.SEARCH_PRESET)
  .map(toPayload)
  .do(() => this.youtubeSearch.resetPageToken())
  .map(() => this.youtubeVideosActions.reset());

@Effect()
searchWithNewPreset$ = this.actions$
  .ofType(YoutubeVideosActions.SEARCH_PRESET)
  .map(toPayload)
  .withLatestFrom(this.store.select(state => state.videos.query))
  .map((states) => this.youtubeVideosActions.searchStart(states[1]));
```

下一部分专门介绍可以应用于代码的常见解决方案和增强功能。

## 常见解决方案

我们在本书中已经回顾了很多内容。像每个开发过程一样，总有一些我们可以实现的更优解决方案。这里的“更优”是指它们可能使我们的代码保持 DRY、可重用，或者可能更容易开发。

在本节中，我将向您展示几种可以带来更好、可重用代码的解决方案，以及一些可以让开发更轻松、更愉快的技术和工具。

### ngrx/store 选择器

选择器是一种技术的一部分，该技术涉及通过定义 getter 函数来选择 store 中的某个值。选择器函数接收一个可观察对象作为输入，并从中返回一个“可选择的”可观察对象切片。

随着应用程序的增长，store 的某个特定切片可能会被多个组件选择和使用的几率会增加。此外，正如我们所看到的，store 的“切片”可能会更改和更新其结构，因此拥有一个用于从 store 中获取“切片”的 getter 函数，可以确保返回正确的数据。

在 `youtube-videos` 组件中使用选择器将导致更新 `ngOnInit` 中的代码，使用 `getVideoResults$` 选择器。请注意，为了正确使用它，`youtube-videos` 组件内部的 store 代码现在使用了 `let` 操作符，该操作符将 store 的可观察对象“移交”给选择器函数。

```
// /youtube-videos.component.ts

// 旧实现
ngOnInit() {
  this.videos$ = this.store.select(state => state.videos.results);
  this.setupForm();
}

// 使用选择器的新实现
import { EchoesState, getVideoResults$ } from '../core/store';
...
ngOnInit() {
  this.videos$ = this.store.let(getVideoResults$);
  this.setupForm();
}
```

为了实现选择器函数，我将选择 store “切片”的代码移到了函数 `getVideoResults$` 中，该函数从主 `store/index.ts` 文件中导出。目前，您需要从 `@ngrx/core` 包中导入 `select` 操作符（可选地，您可以在 `vendor.browser.ts` 文件中添加 `select` 导入）。

```
import '@ngrx/core/add/operator/select';

export const getVideoResults$ = (store$: Observable) => {
  return store$.select(state => state.videos.results);
};
```

这种选择器期望一个可观察参数，函数在其上操作。您还可以为状态对象创建一个选择器，该选择器可以替代函数箭头选择器表达式 `getVideoResults` 的位置。

```
import '@ngrx/core/add/operator/select';

const getVideoResults = (state) => state.videos.results;
export const getVideoResults$ = (store$: Observable) => {
  return store$.select(getVideoResults);
};
```

总而言之，最好创建选择器函数来从 store 中选择合适的状态。它可重用、易于测试，并且在 store 结构需要更改时可能变得非常有用。



### 使用 `take()` 操作符显式获取状态

尽管本书的前提是采用响应式编程，但在某些情况下，我们可能需要从 store 中显式获取一次性值，以便在特定场景中使用。

为此，我们可以使用 RxJS 的 `take` `(number)` 操作符。该操作符接收一个数字作为参数，表示流应发出的值的数量。因此，在获取一次性值的情况下，我们可以执行以下操作：

```
this.videos$.take(1).subscribe(videos => {
this.userService.saveVideosSearchHistory(videos);
});
```

然而，为了持续使用响应式编程，最好从操作和副作用的角度思考任务。由于此操作符运行订阅函数“N”次，因此无需取消对该可观察对象的订阅。

### 使用 ngrx store-devtools 扩展跟踪状态

此工具对开发非常有用。它依赖于 Redux Devtools，允许您随时查看 store 的状态、观察哪些操作与负载一起被派发、撤销操作等等。

设置好 store-devtool 模块后，您将能够在 devtools 中打开一个新面板，该面板应显示类似于图 7-3 的内容。

![A431785_1_En_7_Fig3_HTML.jpg](img/A431785_1_En_7_Fig3_HTML.jpg)

图 7-3. ngrx-devtools 面板

在设置此模块之前，您需要先安装 Redux Devtools 作为浏览器扩展，可通过 [`https://github.com/zalmoxisus/redux-devtools-extension`](https://github.com/zalmoxisus/redux-devtools-extension) 获取（内有 Chrome 应用商店链接）。

使用 `npm i @ngrx/store-devtools --save-dev` 安装 store-devtools 包。接下来，将 `StoreDevtoolsModule` 的导入添加到 app/core/store/index.ts 文件中：

```
import { StoreDevtoolsModule } from '@ngrx/store-devtools';
```

为了确保此模块仅在扩展可用时加载，我们可以使用 `instrumentOnlyWithExtension()` 方法。请注意，为了仅在开发模式下添加此模块，我创建了一个可选模块导入数组，该数组在 store 导入之后包含。重要的是，仅在 store 模块导入后包含 devtools 模块。

```
const optionalImports = [];
if ('production' !== ENV) {
// 注意：您必须在导入 StoreModule 之后进行 instrument
optionalImports.push(StoreDevtoolsModule.instrumentOnlyWithExtension());
}
@NgModule({
imports: [
StoreModule.provideStore(reducers),
...optionalImports
]
...
})
```

`instrumentOnlyWithExtension()` 方法接受一个可选的 `options` 配置对象作为参数。您可以使用 `maxAge` 属性设置记录操作历史记录的“大小”。您还可以使用 `monitor` 属性设置一个 monitor reducer，并创建一个自定义 monitor 来记录和显示数据流。

### 如何使用日志监视器检查 Store

使用 devtools 扩展，我们可以随时检查 store，查看在任何给定时间存储的值。“给定时间”与已派发并可能更改 store 的操作相关联。

当扩展面板打开时，我们可以从右上角的下拉菜单中选择“Log monitor ”选项，导航到时间轴操作视图。此视图显示一个操作列表，并附带应用每个操作后 store 的快照，同时显示操作的负载（如果存在）。在图 7-4 中，我们可以看到在第一个 `@ngrx/store/init` 操作派发后 store 的初始状态（这是一个内部的 ngrx/store 操作）。

![A431785_1_En_7_Fig4_HTML.jpg](img/A431785_1_En_7_Fig4_HTML.jpg)

图 7-4. 记录到日志监视器的初始状态

在图 7-5 中，我们可以看到响应搜索操作而派发的操作。

![A431785_1_En_7_Fig5_HTML.jpg](img/A431785_1_En_7_Fig5_HTML.jpg)

图 7-5. 记录到日志监视器的搜索操作和副作用操作

除了显示操作、store 和操作负载之外，日志监视器还相当具有交互性。它对调试非常有用的一项功能是能够禁用过去执行的操作并观察它如何影响 UI。

要实现这一点，只需点击操作即可禁用它。这将隐藏该操作的 store 状态快照，并且该操作将被划掉。假设状态正确连接到 store，更改将反映在 UI 中。在图 7-6 中，您可以看到我禁用了 `ADD_VIDEOS` 操作，并且 UI 显示为空白视图。

![A431785_1_En_7_Fig6_HTML.jpg](img/A431785_1_En_7_Fig6_HTML.jpg)

图 7-6. 禁用的操作及其如何影响视图

### 如何使用检查器检查 Store

devtools 扩展包含另一个用于检查 store 和操作时间轴的视图。“Inspector”选项显示了一个与 store 及其操作时间轴截然不同的视图。

首先，它分为两个部分，如图 7-7 所示。左侧部分是一个已记录的操作列表。右侧部分包含四个视图：用于检查 store 状态、操作负载、当前操作负载与被替换的先前负载之间的差异，甚至还有一个用于生成单元测试的内嵌代码编辑器。

![A431785_1_En_7_Fig7_HTML.jpg](img/A431785_1_En_7_Fig7_HTML.jpg)

图 7-7. 检查器视图

此视图也是交互式的，允许您禁用操作、搜索和过滤操作，以及在右侧面板中查看每个选项的原始数据。

### 通过 Store 订阅防止内存泄漏

到目前为止，我们一直在模板中使用 async 操作符订阅 store。在某些情况下，我们可能不得不订阅 store 的更新并执行一些不一定仅与视图相关的操作。在这些情况下，我们需要确保取消我们已建立的任何 store 订阅。通常，最佳取消订阅时机是在 `ngOnDestroy` 生命周期钩子中。

为了便于管理，您可以创建一个订阅数组的属性。利用此数组属性，可以轻松遍历订阅元素并取消我们已在组件内进行的任何手动订阅。

```
ngOnInit() {
this.videos$ = this.store.let(getVideoResults$);
this.subscriptions.push(this.videos$.subscribe((videos) => {
this.logService(videos);
this.processVideos(videos);
this.notifyService(videos);
}));
this.setupForm();
}
ngOnDestroy() {
this.subscriptions.forEach(sub => sub.unsubscribe())
}
```



### 连接 Store 与响应式表单

尽管响应式表单确实提供了订阅表单内部变化的功能性方法，但尚无法将属性绑定到响应式表单，并在该属性值更改后自动更新表单。

实现这一目标的方法是采用一种更具声明性的方式：我们可以订阅 store 并手动更新表单。在我们的应用中，如果通过另一个 UI 控件更新了预设，目前没有实现来更新预设按钮组。此类功能的一个很好的例子是“撤销”按钮，它可以取消之前的操作并恢复到之前保存的状态（实际上，这可以通过 `store-devtools` 扩展实现）。

为了支持这一点，我们可以在 `youtube-videos` 组件的 `ngOnInit` 生命周期中添加以下代码。我添加了一个 `select` 语句，该语句订阅了 store 中的视频状态并订阅了每次更改。我使用 `searchForm.patchValue()` 方法来更新“预设”控件。为了防止其触发事件提交，我传递了可选配置 `{ emitEvent: false }`。

```
ngOnInit() {
  this.videos$ = this.store.let(getVideoResults$);
  this.setupForm();
  this.preset$ = this.store.select(state => state.videos.preset)
    .subscribe(preset => {
      this.searchForm.patchValue({ preset }, { emitEvent: false });
    });
}
```

请注意，由于我们手动订阅了 store，因此需要记得在 `ngOnDestroy` 生命周期中取消订阅。

在撰写本书时，`ngrx` 团队正在讨论如何改进响应式表单的使用体验。您可以在 `ngrx/core` 库的 Github 仓库中查看此讨论：[`github.com/ngrx/core/issues/12`](https://github.com/ngrx/core/issues/12)。

### 将 Store 状态同步到本地存储

由于某些 Web 应用的需求是采用离线优先的方法构建的，将 store 的状态（或部分状态）保存到浏览器的本地存储可能会变得非常有用。有几种方法可以将 store 连接到本地存储解决方案——使用 `localstorage` 和 `indexedDb`。

有几个包可以添加对将 store 状态同步到浏览器本地存储的支持。我将使用 `npm` 包 `ngrx-store-localstorage`。它的设置非常简单，并且与 store 无缝集成。

要安装该包，请在终端（命令行）中运行以下命令：

```
npm i ngrx-store-localstorage --save-dev
```

接下来，在 `app/core/store/index.ts` 文件中从此包导入 `localStorageSync` 函数。该函数接收几个参数，如下所示：

1.  Keys 数组 – 一个字符串数组。每个字符串代表我们想要同步到本地存储的一个 store“切片”。
2.  Rehydrate 布尔值 – 如果您希望在启动时从本地存储拉取初始状态，请将其设置为 `true`（默认值为 `false`）。
3.  Storage – 您可以提供一个符合 `Local Storage` 接口的存储对象。默认值为 `Local Storage`。

```
import { localStorageSync } from 'ngrx-store-localstorage';
const composeStore = compose(
  localStorageSync(['videos', 'player', 'nowPlaylist', 'search'], true),
  combineReducers
)(reducers);
```

这就是将 store 状态同步到本地存储所需做的全部工作。状态会随着每次分发的动作进行同步。

### 更简单的动作创建器

我们到目前为止定义的 action creator 函数展示了一种创建相同数据结构的模式。

为了保持代码最少并遵循 DRY 原则，我创建了一个 `npm` 模块，允许您以最少的函数声明和类型支持来声明 action creator。

要安装此包，请在终端中运行以下命令：

```
npm i ngrx-action-creator-factory
```

接下来，如果您想使用带有依赖管理支持的工厂，请将 `ActionCreatorFactory` 导入到应用的模块管道数组中（或任何其他模块）。否则，您可以直接将工厂函数导入到任何 actions 文件中。

要使用它，您应该使用 `ActionCreatorFactory.create()` 方法为一个成员赋值，该方法接受一个动作名称（字符串）作为第一个也是唯一一个参数。您可以使用 intersection 类型通过 `create` 方法为载荷定义类型。假定载荷将只有一个参数，该参数可以包含与动作相关的任何数据（这也遵循了 Ecmascript 中事件对象的原则）：

```
updateIndexByMedia = ActionCreatorFactory.create(NowPlaylistActions.UPDATE_INDEX);
```

### 使 Reducers 兼容 AOT

预编译（AOT）编译器会生成一份静态就绪的代码，以便在浏览器中运行。这意味着当应用在浏览器中运行时，不需要编译阶段。相反，不使用 AOT 的编译是 JIT——即时编译——代码在运行时于浏览器内编译。

使用 AOT 编译有几个好处，如下所示：

1.  最终生产包中的代码更少
2.  渲染速度更快，因为代码已准备好使用
3.  模板错误在编译时被捕获
4.  安全性更高——由于模板被编译成代码，HTML 注入被阻止。

为了更新我们应用中的代码以使其兼容 AOT，我们需要遵循两条准则。

#### 准则 1：为 Reducers 使用函数声明

到目前为止，我们一直使用匿名函数赋给变量的方式来定义 reducer。为了确保 reducer 兼容 AOT，需要遵循一些规则。首先，AOT 不支持 ES6 “箭头”函数导出——即函数表达式或“命名”函数表达式。Reducer 必须使用命名“函数”声明来声明：

```
// 变量匿名函数赋值
export const videos: ActionReducer = (
  state: EchoesVideos = initialState,
  action: Action
) => {
  ...
};

// 使用 "function" 关键字声明的 reducer
export function videos (state: EchoesVideos = initialState, action: Action) {...}
```

这将确保 reducer 能够被 AOT 编译器静态分析。

#### 准则 2：更新 ngrx/effects 定义

对于更新 `ngrx/effects` 代码，我们需要进行几项更新。使用 “default” 关键字导出与 AOT 编译器不兼容。我们需要更新 `core/effects/index.ts` 文件中的代码：

```
// 旧代码
export default [
  YoutubeVideosEffects,
  NowPlaylistEffects
];

// 新代码
export const AppEffects = [
  YoutubeVideosEffects,
  NowPlaylistEffects
];
```

下一步是逐个创建 effects 类，而不是动态生成它们。我们需要按如下方式更新 `core/index.ts` 文件中的相关代码：

```
// 旧代码
import effects from './effects';
@NgModule({
  imports: [
    InfiniteScrollModule,
    CommonModule,
    ReactiveFormsModule,
    CoreStoreModule,
    ...effects.map(effect => EffectsModule.run(effect)),
  ],
  ..
})

// 新代码
import { AppEffects } from './effects';
const AppEffectsModules = [
  EffectsModule.run(AppEffects[0]),
  EffectsModule.run(AppEffects[1])
];
@NgModule({
  imports: [
    InfiniteScrollModule,
    CommonModule,
    ReactiveFormsModule,
    CoreStoreModule,
    ...AppEffectsModules
  ],
```

最后一点，应该创建一个 `tsconfig-aot.json` 配置文件。它应包含一个配置，告诉 `compiler-cli`（使用 AOT 编译代码的工具）将 AOT 存储在一个专用文件夹中，并阻止编译器随编译后的应用生成元数据文件。在撰写本书时，AngularClass 团队正在更新样板代码以支持 AOT 编译。

有关更全面的指南和进一步的解释，我建议您查看 [`angular.io/docs/ts/latest/cookbook/aot-compiler.html`](https://angular.io/docs/ts/latest/cookbook/aot-compiler.html) 上的完整指南。



### ngrx 代码规范

在使用 Angular 和 ngrx 编写代码时，我遵循一些代码规范。这些规范有助于保持代码的一致性。以下规范仅供参考，您可以选择遵循。

#### 操作名称

在 reducer 中处理（而**不仅仅**在副作用中处理）的操作，应描述即将发生的操作。这通常由一个动词和一个名词（可选）组成：`VERB_NOUN`，例如 `QUEUE_VIDEOS`。

#### 副作用操作名称

在副作用中处理并描述事件（例如“成功”）的操作，可以为动词添加“事件”含义：`VERB_NOUN_EVENT`，例如 `SEARCH_ENDED_SUCCESS`。

#### 操作创建函数名称

操作创建函数应遵循操作名称，以便更容易查找或浏览处理相同操作名称的代码：`queueVideos()` 处理 `QUEUE_VIDEOS`。

#### Store 选择器

在本章的前面部分，我讨论了定义可复用的函数选择器，用于从 store 的状态中选取一个“切片”。有两种类型的选择器：

1.  获取 store 并返回 observable 的函数选择器。
2.  获取状态对象并返回其切片的函数选择器。

按照惯例，返回 observable 的选择器按以下模式命名：`getNOUN$`，例如 `getVideoResults$`。返回状态切片的择器直接命名，不带“$”后缀：`getNOUN`，例如 `getVideoResults`。

您可以使用“reselect”库来优化选择器函数，将“元”选择器组合在一起，并准备好“记忆化”的状态，详情请见 `https://github.com/reactjs/reselect`。

### 总结

在本章的开头，我介绍了响应式表单模块，并展示了如何将其连接到我们的应用程序，以及如何替换我们目前使用的常规表单模块。

在本章的第二节，我讨论了在使用 ngrx 扩展和 Angular 时遇到的各种常见挑战及其解决方案。

至此，我们完成了使用 Angular 和 ngrx 进行响应式编程创建 Web 应用的开发之旅。正如您所见，有各种不同的状态管理方法。现在您应该明白，响应式编程超越了代码实现本身。在编写响应式代码时，您应将应用程序的生命周期视为一个不断变化并实时响应这些变化的连续活体应用。这是另一种视角。

我给您的一句建议是：在开始编写代码之前，请确保您理解了挑战或问题，设计好解决方案（编写测试可能对此过程大有裨益），运用常识，并规划好实现。

我相信下面这句话描述了人们在面对挑战时的心态——“初学者心中充满可能性，而专家心中却寥寥无几。”（铃木俊隆）

如果您对本书中的主题有任何疑问，请随时通过 `http://orizens.com` 联系我。您也可以在 Twitter 或 Github 上通过 @orizens 关注我。

请确保您热爱自己所做的事情，享受其中，并不断探索。

### 索引

A  
`动作创建函数名称`  
`动作创建函数`  
`AfterContentInit()` 生命周期  
提前编译 (AOT) 编译器  
`Angular`  
`动作`  
`参数`  
`应用程序`  
`结构`  
`开发环境`  
`IDE/代码编辑器`  
`ngrx/effects` 模块  
`Angular`  
`Angular` 应用程序结构  
`AngularClass` 样板  
`Angular` 终端与命令行  
`Angular v2`  
`app.component.ts`  
`app.module.ts`  
`Augury`  
`核心` 目录  
`ngrx`  
`ngrx/store`  
`ngrx/store-log-monitor`  
`RxJS` 库  
`终端/命令行`  
`版本控制` 与 `部署`  
`Augury 开发工具扩展`  

B  
`beforeEach()` 函数  
`beforeEach()`  
`beforeEach()` 生命周期  
行为驱动开发 (BDD)  
`BehaviorSubject`  
`样板`  
`app` 目录  
`config` 目录  
`core` 目录  
目录结构  
`effects` 目录  
`module` 设置  
`node` 设置  
`output` 设置  
`package`  
`插件`  
`resolve`  
`services` 目录  
`store` 目录  

C  
变更检测策略  
Chrome 开发者工具  
代码编辑器  
命令行界面  
`CoreStoreModule`  
`CreateApi()` 方法  
`CreatePlayer()` 方法  

D  
`describe()` 语句  
`devtool`  
`devtools` 扩展  

E  
`Echoes Player (Lite)`  
`Echoes` 项目  
`EchoesVideos`  
效果流  
等待填充的空样板  

F, G, H, I  
`FetchVideoData` 方法  
获取视频数据  
微调—管道与视图  
Flux 模式  
`FormBuilder`  
`FriendlyDuration` 管道  

J  
JavaScript 库  

K  
`Karma` 配置  
文件  
输出结果  
支持的框架  
测试进程模式  
Karma 支持的框架  

L  
`LoadPlayerApi()` 方法  
登录过程  
日志监视器  

M  
合并效果  

N  
`ngrx`  
`ngrx-devtools` 面板  
`ngrx/effects`  
`describe()` 函数  
`Echoes Player`  
`@Effect()` 装饰器  
`mapTo()` 操作符  
`元数据和视频`  
`非 observable 与 observable`  
`ofType()` 方法  
`reducer`  
`reset()` 方法  
`search` 方法  
`搜索更多` 功能  
第二个副作用  
设置和连接副作用  
效果的测试用例  
测试环境搭建  
测试效果  
`youTube 搜索服务`  
`youtube-videos` 组件  
`youtube-videos.effects`  
`ngrx/effects` 模块  
`ngrx/store`  
`状态流`  
`NgZone` 服务  
`NgZone.run()` 方法  
当前播放组件  
`play`  
`当前播放` 容器组件  
当前播放播放列表  
`当前播放` 智能组件  
当前播放列表动作  
`当前播放列表过滤器` 组件  
`当前播放列表过滤器` 展示型组件  
当前播放列表服务  

O  
官方 Angular CLI 工具  
`ofType()` 方法  
`OnPush` 策略  

P, Q  
`Pairwise()`  
`patchValue`  
`管道` 数组  
`玩家搜索` 组件  
`PlaySelectedVideo(media)`  
`插件`  
`Polyfill`  
`预置` 按钮  
`预置` 变更  

R  
响应式组件  
`AngularJS`  
`异步管道`  
`Augury`  
容器组件  
容器/智能组件  
创建者—函数  
依赖  
`HTML`  
`@Input()` 属性  
`ngrx/store`  
非容器组件  
`OnPush` 变更检测模式  
`玩家搜索` 组件  
展示型组件  
展示型组件  
`reducer` 函数  
`youtube-videos` 组件  
响应式表单  
`动作名称`  
`AOT`  
`FormBuilder`  
`检查器` 视图  
`localStorageSync` 函数  
`日志监视器`  
`ngrx/effects`  
`ngrx/store`  
`选择器`  
`预置` 功能  
`响应式表单`  
`reducer` 与动作  
`RxJS` store  
`选择器`  
`store` 订阅  
`store-devtools` 扩展  
切换  
`Reducer`  
`Reducer` 重构  
`Redux`  
`ReplaySubject` observable  
`Reset()` 方法  
`RxJS`  
`take`  

S  
`SearchMore` 方法  
`搜索更多` 按钮  
服务  
`BDD`  
`类` 构造函数  
`类` 依赖  
`类` 属性  
概念  
构造函数  
`createPlayer()` 方法  
依赖  
`isSearching` 属性  
`NgZone.run()` 方法  
`分页`  
`玩家搜索` 方法  
测试设置  
`setupForm` 方法  
`setupPlayer` 方法  
状态管理  
`动作`  
`BehaviorSubject`  
概念  
`开发者工具`  
JavaScript 库  
`ngrx/store`  
`性能`  
`reducer`  
`Redux`  
渲染数据  
`Rx.Observable`  
`Rx.Observer`  
`store`  
`store` 解决方案  
`可测试性`  
用户界面  
`视频 reducer`  
`视频 observer`  
`视频` 属性  
`流`  

T  
测试驱动开发 (TDD)  
测试效果  
使用动作创建函数  
使用 spy  
使用 store 和 observables  
`Transform()` 方法  

U  
`URLSearchParams`  

V  
供应商库  

W, X  
Webpack 配置  
入口设置  
`Webpack` 配置文件  
Webpack 的 Devtool  
`withLatestFrom()` 操作符  

Y, Z  
YouTube API 工厂  
`YoutubeApiFactory` 类  
`YoutubeApiFactory` 对象  
`Youtube-list` 组件  
YouTube 的 API  
YouTube 搜索结果  
YouTube 搜索服务  
YouTube 视频信息服务  
`Youtube-videos`  
`Youtube-videos` 组件  
`YoutubeVideosInfo`  
YouTube 视频 reducer  
