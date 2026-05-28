# 4. 创建响应式组件：展示型组件与容器型组件

`配套代码` 本章的模板代码位于 `chapter-04` 文件中。

组件化开发方式已变得相当流行，多个框架都采用了这一概念。但实际上，早在 Angular、React 和其他 MV* 框架发布之前，这种概念就已经在 JavaScript 网页开发中被构思并使用了。当时有人称之为“小部件”，也有人称其为“插件”。

在 AngularJS（Angular 的第一个版本）中，指令 API 是创建自定义 HTML 元素的标准方法，这些元素更广为人知的名称是“组件”。这些组件可以在整个应用的其他组件模板中使用。

随着 React 的发布及其对网页开发中视图层的关注，组件架构方法获得了更广泛的应用和流行度。

Angular 则持续拥抱基于组件的架构本质，利用该概念的优势构建高性能的视图层，同时应用组合模式。在 Angular 开发中，将响应式编程与组件相结合是一个重要概念。

在本章中，我们将为 Echoes Player (Lite) 应用创建多个组件。首先，我们会回顾一下“智能组件”和“哑组件”的概念。接着，我们将创建当前播放这一智能组件及其配套的展示型组件：当前播放列表和当前播放列表过滤器。

如果在浏览器中打开项目（`chapter-04` 文件），你应该会看到类似图 4-1 所示的内容。输入任何搜索词并按回车键，屏幕上就会渲染出相关的 YouTube 媒体结果。

![A431785_1_En_4_Fig1_HTML.jpg](img/A431785_1_En_4_Fig1_HTML.jpg)

图 4-1. 带有当前播放组件的 Echoes 项目

左侧灰色的侧边栏中可以找到当前播放这一智能组件。当你在右侧区域点击缩略图时，便会渲染出一个媒体轨道。这是一个完全响应式的组件，集成了来自 `ngrx/store` 的数据，这些数据将与我们在本章中要审查的组件相结合。在创建这些组件的过程中，我们将会介绍在 Angular 中创建组件时需要遵循的几个关键概念，具体如下：

1.  在组件模板中使用 `async` 管道（通常用于容器组件中）
2.  结合响应式编程与 `ngrx/store` 来创建组件
3.  使用“动作创建器”来简化与 store 的交互，作为组件与 store 交互的一种“与 store 解耦”的方式，即通过使用 `functions` 接口，而不是硬编码的 `store.dispatch` 调用。

## 组件简介

到目前为止，你可能已经见过或使用过某种形式的组件了。在网页开发的语境中，组件是一个可重用的模块。它应该能够独立运行（不包含其依赖项）。

一个组件可能从外部接收一些参数，以便进行展示或进行一些计算。它可能会触发事件，表明组件内部发生了某些事情或状态发生了变化。

一个组件必须有一个与之关联的自定义 HTML 标签，这样它才能在应用中被使用。通常，它还包括一个模板，该模板在其标签的封装下进行操作。

### HTML 组件

组件在 Angular 发布之前就已经存在了。例如，如果你曾使用过 HTML 或 JavaScript，你可能见过以下内容：

1.  `select` 组件 – 一个下拉选择组件
2.  `video` 组件 – 一个加载和播放视频文件的组件

这两个 HTML 元素都可以被视为组件，因为它们具备以下特征：

1.  可以通过特定的 HTML 标签进行重用
2.  通过属性包含“输入”参数（`video` 的 `src`，`select` 的 `selected`）
3.  当内部发生某些事情或状态变化时，会触发事件（`select` 的 “change” 事件，`video` 的多个媒体事件）
4.  两者都封装了一个沙盒化的展示模板

在本章中，我们将为“当前播放列表”功能创建并审查自定义组件。由于这与 `select` 和 `video` 组件的构建方式类似，我们将遵循它们的构建模块和概念。首先，让我们回顾一下这些概念。

对于 `select` 和 `video` 这两个组件来说，它们主要关心的是如何展示数据，以及何时应该通知外部发生了某些事件或内部状态发生了变化（事件）。这些组件对它们所展示的数据没有控制权。两者都依赖于通过属性传递的外部输入。此外，为了提供事件通知，JavaScript 函数回调通过标准的事件监听器 API 进行注册。

然而，牢记这些之后，让我们来看看这两个组件各自实现其功能的一些独特特性。`video` 元素封装了其内部组件——控件和显示屏幕。它包含一些关于如何加载源视频文件的内部实现（最终委托给浏览器）。它允许支持内部组件 `source` 和 `track`，内部实现知道如何使用以及在哪里使用它们。

不过，在 JavaScript 的世界里，我们可以创建自己的组件，并为其附加我们认为适合实现其目的的逻辑。在上一章的末尾，我们创建了一个名为 `youtube-videos` 的自定义组件。这种组件既不暴露任何可供外部使用的事件或属性，它包含了负责获取其应显示数据的内部逻辑。

这被称为容器组件或智能组件。我们现在就来回顾一下。

## 容器组件 / 智能组件

容器组件关心的是其内部操作如何在其自身的沙盒边界内工作。`now-playlist` 组件就是一个容器组件的例子——它独立存在，负责将 `now-playlist` 状态与其内部组件连接起来。它还负责处理内部组件的事件，然后将正确的动作分发回 store。

总结一下，容器组件足够智能，可以执行一些操作并做出某些决策：

1.  它通常负责获取可能需要显示的数据。
2.  它可能由多个其他组件组合而成。
3.  它是“有状态的”——可能会管理某种状态。
4.  它处理内部组件的事件和异步操作。

让我们逐步了解这些特征，并分析它们是如何在智能组件中使用的。

`文件` 本节内容参考了 `src/app/youtube-videos/youtube-videos.component.ts` 文件。

### 获取数据

在上一章末尾，我们使用一个模拟的 json 文件向应用状态仓库中添加了一组媒体文件。但这仅仅是演示目的。由于 `youtube-videos` 组件是一个通过路由配置渲染的容器组件，它负责获取其需要显示的数据。

> **注意**：数据也可以在容器组件渲染之前，通过路由的“resolve”策略来获取。

让我们让 `youtube-videos` 组件更具交互性。我们将添加一个搜索框，用户可以通过它搜索任何词条。

```typescript
@Component({
  selector: 'youtube-videos',
  template: `
    <div>
      There are {{ (videos$ | async).length }} videos
      <div>{{ video.snippet.title }}</div>
    </div>
  `
})
```

现在该组件的模板包含一个带有单个输入元素的表单。表单的“submit”事件被绑定到 `youtube-videos` 组件类中的 `search` 函数。现在，当用户在输入框中按 Enter 键进行搜索时，`search` 函数将调用 `youtubeSearch` 服务的 `search` 方法，该服务在该类中可用。

```typescript
ngOnInit() {
  this.videos$ = this.store.select(state => state.videos);
}

search(query: string) {
  this.youtubeSearch.search(query, false).then(response => {
    this.store.dispatch(this.youtubeVideosActions.addVideos(response.items));
  });
}
```

一旦返回响应，我就会使用状态仓库的 `dispatch` 方法来调用 `"addVideos()"` 这个动作。由于我们已经使用状态仓库的 `select` 方法将 `videos$` 属性连接到了状态仓库的视频 reducer，可观察对象的响应式特性被触发，新的搜索结果将会在该组件的模板中渲染。

### 组合其他组件

目前，这个组件的模板相当庞大，如果我们添加更多 HTML 代码，它将变得难以维护和管理。这是个很好的信号，表明是时候重新思考该组件的架构并尝试分离关注点了。

搜索表单功能本身可能很适合作为一个独立的组件，并且我们或许可以为其添加其他功能（例如搜索建议、过滤条件等）。

我们可能希望为视频文件创建一个组件，以便以更美观的方式展示它。此外，由于此应用的核心是显示媒体文件，因此它可能很适合创建一个如 `youtube-media` 这样的组件。

最后，将大型模板拆分为多个组件是一种良好的实践。每个组件都应有一个明确用途，并封装那些可复用的样板代码，或者那些作为专用组件模板的一部分时更易于维护的样板代码。

一个可能适用于此的好例子如下：

```markdown
现在，这看起来比我们之前臃肿的模板要好得多。它更清晰地表明了这个组件由哪些部分组成，并且更容易隔离功能。在本章后面，我们将把此组件的模板重构为这些组件。

此外，我们可以利用 Angular 的变更检测机制，通过更新组件中更小的部分来提升应用的性能（我们将在本章后面看到具体方法）。例如，如果只有 `videos$` reducer 发生了变化，Angular 将仅更新该部分并渲染相应的更改，而不会同时更新 `player-search`，即使这两个组件都在同一个父容器组件之下。

### 有状态组件

我们正在使用 `ngrx/store` 来管理状态。在组合组件时，需要记住的一个关键概念是尽可能保持其`无状态`。然而，每当我们创建负责获取数据的容器组件时，我们很可能需要为状态定义占位符。正如我们在 `youtube-videos` 组件中看到的，这些占位符将通过初步的 `select` 函数连接到状态仓库，指示应该返回哪部分信息。

每当我们以从状态仓库中选择状态或向状态仓库派发更新的形式来管理状态时，就意味着该组件是`有状态的`。

也有一些例外情况，非容器组件可以管理内部状态。通常，这种状态无法与应用状态相连（想想视频组件——我们不保存实际视频内容，而是保存其源路径），所以有时我们会定义有助于组件功能的内部占位符（或属性）。

在容器组件中管理状态的目的是拥有一个可以访问状态的中央点，在此处执行诸如为其余嵌套组件更新或检索状态等操作。这样在需要时，查看数据流和追踪行为就变得容易了。

### 处理组件内部事件与异步操作

当容器组件管理状态时，它负责在派发动作时更新应用状态。以前面的模板为例，其中 `youtube-videos` 组件由两个组件组成，模板传递了 JavaScript 回调函数，以便在特定事件发生时与状态仓库交互。

这些回调函数可能导致异步操作，例如搜索 YouTube API（这可能需要时间）。作为回报，我们将更新状态仓库。然而，为了更新此组件的内部状态，我们必须使用 `async` 管道。

理解这些回调函数实际上为 Angular 的变更检测机制（需要被更新）标记了一条路径至关重要。

#### Async 管道

在数据可能随时间更新的响应式应用中，我们希望视图在数据发生变化时立即更新。我们通过选择相关的状态仓库 reducer 已经处理了这一点。这部分是我们要求监听对状态仓库某部分所做的更改，并请求更新我们为此 reducer 创建的引用，正如在 `videos$` 可观察对象属性中所做的那样：

```typescript
ngOnInit() {
  this.videos$ = this.store.select(state => state.videos);
}
```

正如我在上一章中解释的，为了在此组件的视图中使用这种自动更新，我们需要使用 `async` 管道。这通常在容器组件中完成：

```typescript
@Component({
  selector: 'youtube-videos',
  template: `
    <player-search [playerSearch$]="playerSearch$" 
                   (change)="search(query)" 
                   (search)="search(query)">
    </player-search>
    <youtube-list [videos$]="videos$" 
                  (play)="playVideo($event)" 
                  (queue)="queueVideo($event)">
    </youtube-list>
  `
})
```

模板只会在数据从异步操作中提取出来之后才更新。此外，每当此视图被销毁时，Angular 的机制知道需要将此视图从这些异步监听器中取消订阅。

> **注意**：如果你选择在 `Typescript` 类中进行订阅，请记住在完成后应手动取消订阅。`subscribe` 方法返回的对象包含一个 `unsubscribe` 方法。这应该在类中的 `NgDestroy` 生命周期方法内触发。

在这个模板中，有两个组件最终由 `youtube-videos` 组件处理。

`player-search` 组件，允许你更改将使用 YouTube API 搜索的查询条件，它通过状态仓库和回调函数两者与 `youtube-videos` 组件相连：

1.  `playerSearch$` 是状态仓库中的一个新 reducer。

2.  当输入元素发生改变时，会触发“change”事件。

3.  当用户按下 Enter 或点击搜索按钮时，会触发“search”事件。

`youtube-list` 组件的目的是渲染一个视频列表（对象数组）。该组件封装了 YouTube 视频的显示模板。它通过以下属性连接：

1.  `videos$` reducer 提供当前的搜索结果。

2.  当用户点击视频的缩略图时，会触发“play”事件。

3.  当用户点击“Queue”文本时，会触发“queue”事件。

现在我们已经理解了什么是容器组件，让我们为 Echoes Player 再添加一个容器组件。

### `now-playing` 容器组件

`文件` 此章节涉及 `src/app/now-playing` 目录。

鉴于已存在一个 `now-playlist` reducer，我们将创建一个位于应用侧边栏的容器组件。其主要功能是展示当前播放的播放列表。分解来看，它包含以下几个特性：

1.  展示用户选择的视频列表。

2.  标示当前或最近选中的视频。

3.  允许用户从列表中移除视频。

4.  允许用户过滤当前播放列表。

基于这些需求，我们可以开始构建组件。首先，我们可以为该组件定义比当前模板更高层次的抽象：

```typescript
@Component({
selector: 'now-playing',
template: `

`
})
```

与 `youtube-videos` 组件类似，由于 `now-playing` 是一个容器组件，我需要在其模板中使用异步管道，以确保 `now-playlist` reducer 的每次更新都能传入这些子组件，并确保子组件仅在提取到数据时才进行渲染。

通过组合两个嵌套组件来维护该组件的主要功能会更简单：

1.  `now-playlist-filter`

2.  `now-playlist`

遵循容器组件的方法，此组件的类应执行以下操作：

1.  连接到应用 store 中的 `now-playlist` reducer。

2.  处理内部组件触发的各种事件。

对于此组件，我选择了一种不同的方法，将对 store 的交互封装在一个服务中。这种方法使我们能够维护完全独立于 store 存在和实现的代码。这对测试以及将来尝试其他 store 实现都很有用。

```typescript
export class NowPlaying implements OnInit {
public nowPlaylist$: Observable;
constructor(
public nowPlaylistService: NowPlaylistService,
) {}
ngOnInit() {
this.nowPlaylist$ = this.nowPlaylistService.playlist$;
}
selectVideo (media: GoogleApiYouTubeVideoResource) {
this.nowPlaylistService.updateIndexByMedia(media.id);
}
updateFilter (searchFilter: string) {
this.nowPlaylistService.updateFilter(searchFilter);
}
resetFilter () {
this.nowPlaylistService.updateFilter('');
}
clearPlaylist () {
this.nowPlaylistService.clearPlaylist();
}
removeVideo (media) {
this.nowPlaylistService.removeVideo(media);
}
}
```

### `NowPlaylistService`

`NowPlaylistService` 类中的大部分函数都会与 store 交互，因此会通过相关事件类型和可选载荷来派发一个事件。

在 `NowPlaylistService` 类的这段代码片段中，我们可以看到一些方法：

1.  我为 `nowPlaylist` reducer 定义了一个选择器，并作为 `playlist$` 属性导出。
```

## NowPlaylistService

该类的一些函数通过 `nowPlaylistActions` 动作创建器向 store 派发动作。

```typescript
@Injectable()
export class NowPlaylistService {
public playlist$: Observable;
constructor(
public store: Store,
private nowPlaylistActions: NowPlaylistActions
) {
this.playlist$ = this.store.select(state => state.nowPlaylist);
}
queueVideos(medias: GoogleApiYouTubeVideoResource[]) {
this.store.dispatch(this.nowPlaylistActions.queueVideos(medias));
}
removeVideo(media) {
this.store.dispatch(this.nowPlaylistActions.removeVideo(media));
}
selectVideo(media) {
this.store.dispatch(this.nowPlaylistActions.selectVideo(media));
}
}
```

### `NowPlaylistActions`

在使用 `ngrx/store` 时，此类扮演着重要角色。

首先，它包含了 `now-playlist` reducer 应处理的所有可用动作。这些动作被定义为“静态”属性，因此只需通过访问类命名空间后跟动作属性名即可读取：

```typescript
selectVideo(media: GoogleApiYouTubeVideoResource): Action {
return {
type: NowPlaylistActions.SELECT,
payload: media
};
}
```

其次，它包含了动作创建器——返回动作对象的函数。此对象包含一个 `type` 属性和一个可选的 `payload` 属性。这种策略在派发动作时促进了代码结构的复用，同时也确保了代码的可维护性。当动作仅在代码仓库的某一处创建时，更容易理解和追踪。

这是 `NowPlaylistActions` 类的代码片段：

```typescript
@Injectable()
export class NowPlaylistActions {
static QUEUE = '[NOW PLAYLIST] QUEUE';
static QUEUE_LOAD_VIDEO_SUCCESS = '[NOW PLAYLIST] QUEUE_LOAD_VIDEO_SUCCESS';
static SELECT = '[NOW PLAYLIST] SELECT';
static REMOVE = '[NOW PLAYLIST] REMOVE';
static UPDATE_INDEX = '[NOW PLAYLIST] UPDATE_INDEX';
static QUEUE_FAILED = '[NOW PLAYLIST] QUEUE_FAILED';
static FILTER_CHANGE = '[NOW PLAYLIST] FILTER_CHANGE';
static REMOVE_ALL = '[NOW PLAYLIST] REMOVE_ALL';
static SELECT_NEXT = '[NOW PLAYLIST] SELECT_NEXT';
static SELECT_PREVIOUS = '[NOW PLAYLIST] SELECT_PREVIOUS';
static QUEUE_VIDEOS = '[NOW PLAYLIST] QUEUE_VIDEOS';
queueVideo(media: GoogleApiYouTubeVideoResource): Action {
return {
type: NowPlaylistActions.QUEUE,
payload: media
};
}
```

### `NowPlaylistReducer`

Reducer 函数是代码中唯一实际修改 `now-playlist` 状态的地方。提醒一下，reducer 函数通常将当前状态作为第一个参数，将动作对象作为第二个参数。通常，它会根据动作类型和载荷（如果有）返回已处理的值。

编写 reducer 的一种常见方式是使用与动作类型对应的 `switch/case` 语句。通常，`default` 情况会返回当前状态，以表示没有发生更改或该类型不应在此处处理。

```typescript
export function nowPlaylist (
state: YoutubeMediaPlaylist = initialState,
action: Action) {
let isDifferent = (media: GoogleApiYouTubeVideoResource) => media.id !== action.payload.id;
switch (action.type) {
case NowPlaylistActions.SELECT:
return Object.assign({}, state, { index: action.payload.id });
case NowPlaylistActions.REMOVE:
return Object.assign({}, state, { videos: state.videos.filter(isDifferent) });
default:
return state;
}
```

这里要强调一条重要的经验法则：返回值应该始终是新创建的值，无论是对象、数组还是其他类型。不应修改当前状态（此函数中的第一个参数）。这对于 Angular 的变更检测正常工作至关重要。

现在我们已经为 `now-playlist` reducer 定义了动作，可以开始深入研究将使用其状态的组件了。首先，我们将回顾什么是展示型组件，然后回顾构成 `now-playlist` 组件的实际展示型组件。

## 展示型 / 笨组件

展示型组件通常关注事物的外观和行为。

1.  通常包含 `@Input()` 属性作为数据提供者

2.  不修改数据，而是通过 `@Output()` 属性发出事件

3.  不依赖应用的其他部分

当出现以下一种或多种情况时，应使用展示型组件：

1.  有时创建展示型组件有助于“清理”组件模板中的 HTML 代码，这些代码可能很容易在更小的组件中封装和管理。

2.  当一段代码被复制粘贴时。

**注意**

`文件` 此章节涉及 `src/app/now-playing/now-playlist` 和 `src/app/now-playing/now-playlist-filter` 目录。

### @Input() 作为数据提供者

查看 `now-playlist` 容器组件的模板，很容易发现它由两个展示型组件组成：

1.  `now-playlist`

2.  `now-playlist-filter`

这些组件各自定义了 `@Input()` 属性，它们期望通过这些属性获取数据，从而在屏幕上显示内容并按预期工作。

`now-playlist` 组件依赖于从 `playlist` 属性传入的数据。该属性是一个对象，包含一个 `videos` 数组属性、一个包含所选曲目 ID 的 `index` 属性，以及一个指示用于筛选视频列表的字符串的 `filter` 属性。其主要作用是显示此播放列表中的曲目。让我们来定义这个组件：

```typescript
@Component({
selector: 'now-playlist',
template: `

{{ index + 1 }}

{{ video.snippet.title }}

`,
changeDetection: ChangeDetectionStrategy.OnPush
})
export class NowPlaylist implements AfterViewChecked {
@Input () playlist: YoutubeMediaPlaylist;
constructor() { }
}
```

注意这个类的构造函数是空的。它没有连接到任何存储库，而是期望数据来自 `@Input()` 成员装饰器——这是一个用来修饰紧随其后的属性的函数——因此它应该从组件外部获取其值。

### 使用 @Output() 触发事件

展示型组件不会修改从 `@Input()` 传入的数据。相反，它们应该触发一个事件，该事件通常描述组件内部发生的某个操作，并附带可能与该操作处理相关的一些可选数据。

`NowPlaylist` 类定义了这样两个事件：

1.  `select` – 当在此播放列表中选择一个曲目进行播放时

2.  `remove` – 当点击某个曲目的“移除”按钮时

## 展示型组件的状态管理

```typescript
export class NowPlaylist implements AfterViewChecked {
  @Input() playlist: YoutubeMediaPlaylist;
  @Output() select = new EventEmitter();
  @Output() remove = new EventEmitter();
  selectVideo (media) {
    this.select.emit(media);
  }
  removeVideo (media) {
    this.remove.emit(media);
  }
}
```

尽管在代码内部处理这些操作可能很诱人，但我坚持状态管理的规则，将事件分派给存储库，以便它通过 `reducer` 函数处理此操作。请记住：数据不会在这类组件内部被修改。

不过，此规则有一个例外情况，即当你管理一个可能与组件内部渲染方式或功能相关的内部状态时。例如，当播放曲目时，我确实希望播放列表滚动到该曲目。此时，`playlist` 对象包含了 `index` 属性，即当前所选曲目的 ID。

为了将容器滚动到 DOM 中的相关位置，我选择使用 JavaScript 的 `scrollIntoView()` 方法，该方法从 DOM 元素上调用。为此，我必须保存对所选 DOM 元素的引用。这对于此功能的正确运行至关重要。为了实现这一点，每当此组件渲染视频时，都会有一个函数检查所渲染的媒体是否是当前选中的媒体。此时，此组件也会保存对该 DOM 元素的引用。

```typescript
export class NowPlaylist implements AfterViewChecked {
  @Input() playlist: YoutubeMediaPlaylist;
  @Output() select = new EventEmitter();
  @Output() remove = new EventEmitter();
  private activeTrackElement: HTMLUListElement;
  constructor() { }
  ngAfterViewChecked() {
    this.scrollToActiveTrack();
  }
  scrollToActiveTrack() {
    if (this.activeTrackElement) {
      this.activeTrackElement.scrollIntoView();
    }
  }
  selectVideo (media) {
    this.select.emit(media);
  }
  removeVideo (media: GoogleApiYouTubeSearchResource) {
    this.remove.emit(media);
  }
  isActiveMedia(mediaId: string, trackElement: HTMLUListElement) {
    const isActive = this.playlist.index === mediaId;
    if (isActive) {
      this.activeTrackElement = trackElement;
    }
    return isActive;
  }
}
```

### 不依赖于应用的其他部分

这条规则意味着，展示型组件可以轻松地被容器组件使用（当它是一个共享的核心组件时），或者在容器组件内部的嵌套组件中使用（当它是一个属于某个功能模块（例如 `youtube-videos` 模块）的嵌套组件时）。

由于展示型组件旨在多种情况下在应用程序中被复用，因此硬编码特定的依赖关系是不被鼓励的，并且可能会造成阻碍。

需要注意的是，这条规则适用于应用程序所需的数据提供者和服务相关的依赖关系。组件不应依赖于 `ngrx/store`，因为存储注入只应存在于容器组件中。

这条规则有几个例外情况，例如：一个展示型组件可能由其他展示型组件组成，或者一个展示型组件可以包含一个特殊的服务，用于在其自身的“组件沙箱”中正常运行。

在我们继续讨论另一个展示型组件示例之前，理解 Angular 的变更检测策略以及它如何影响任何类型的组件，并整合 `ngrx/store` 的响应式特性非常重要。

## ngrx/store 和变更检测策略

将 `ngrx/store` 整合到应用程序和 `now-playing` 容器组件中后，我们可以利用 Angular 的变更检测策略来提升性能。

Angular 中的默认变更检测策略设置为在每次变更时检查每个组件（在变更检测器中标识为“CheckAlways”模式）。尽管 Angular 的变更检测速度相当快，但在不同的用例和实现下，它可能会变慢。

整合 `ngrx/store` 后，我们可以将变更检测策略设置为更聚焦的检查——`OnPush`。这通常适用于展示型组件，并在 `@Component()` 元数据装饰器的 `changeDetection` 属性中设置：

```typescript
@Component({
  selector: 'now-playlist',
  changeDetection: ChangeDetectionStrategy.OnPush
})
```

`OnPush` 策略与针对组件 `@Input()` 成员执行变更检测的方式有关。它指示变更检测机制仅在应用程序加载时检查一次。之后，只有当这些 `@Input()` 属性发生变化时，变更检测才会触发渲染。这意味着，如果展示型组件内部发生了状态变化，并且没有通过 `@Output()` 事件（该事件可能会在 `reducer` 中更新状态）进行通信，则不会发生重新渲染。

需要理解的一条重要规则是，为了通过 `@Input()` 属性触发变更，值或引用必须发生变化。这条规则消除了对象突变的情况。这也解释了为什么我们应该始终返回一个新的状态对象，而不是修改旧的对象，因为后者不会触发变更检测。

表 4-1 总结了一些方法，可用于为初始状态可能存在的不同状态类型创建新状态对象。

**表 4-1.** 为每种类型创建新状态

| 状态类型 | 创建新状态的方法 |
| --- | --- |
| 对象 | `Object.assign({}, otherProps)` |
| 数组 | `[...theArray]` 或 `theArray.concat()` |
| 基本类型 | 直接返回相同的值 |

牢记 `OnPush` 变更检测策略，我们将继续讨论展示型组件，并回顾另一个此类组件的示例——`now-playlist-filter` 组件。该组件根据在其输入元素中键入的搜索词来筛选 `now-playlist` 的曲目。