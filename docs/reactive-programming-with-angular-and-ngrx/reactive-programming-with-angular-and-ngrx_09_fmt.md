# 创建 `toFriendlyDuration` 管道

在 `core/pipe` 目录下，我创建了一个新文件：`toFriendlyDuration.pipe.ts`。首先，导入相关的 `@Pipe()` 装饰器，它允许我们定义将在 HTML 中使用的管道名称。同时，还导入了 `PipeTransform` 接口，该接口有助于指导我应该实现哪些函数以符合 Angular 的要求。

```typescript
import { Pipe, PipeTransform } from '@angular/core';
@Pipe({
name: 'toFriendlyDuration'
})
```

接下来，我定义了一个包含 `transform()` 方法的类。Angular 使用此方法将一个值转换为另一个新值。`transform()` 方法可以接收两个参数，如下所示：

1. `value`——这是在 HTML 代码中作为表达式声明的属性的实际值。
2. `args`——此参数是可选的，可用于增加更多的转换能力；例如，微调此过滤器应返回的字符数量。

`transform()` 方法的具体实现是用纯 JavaScript 编写的。它解析从 `value` 参数中的 `duration` 属性获取的字符串，将字符串解析到小时 (`H`) 时间参数，并返回一个友好格式的时间字符串，格式为 `00:46:25`（以持续时间示例值为例）。

```typescript
export class ToFriendlyDurationPipe implements PipeTransform {
transform(value: string, args?: any[]): any {
const time = value;
if (!time) {
return '...';
}
return ['PT', 'H', 'M', 'S'].reduce((prev, cur, i, arr) => {
const now = prev.rest.split(cur);
if (cur !== 'PT' && cur !== 'H' && !prev.rest.match(cur)) {
prev.new.push('00');
}
if (now.length === 1) {
return prev;
}
prev.new.push(now[0]);
return {
rest: now[1].replace(cur, ''),
new: prev.new
};
}, { rest: time, new: [] })
.new.filter(_time => _time !== '')
.map(_time => _time.length === 1 ? `0${_time}` : _time)
.join(':');
}
}
```

此管道被添加到 `PIPES` 数组中，该数组在同一目录下的 `index.ts` 文件中定义。`PIPES` 数组会被添加到 `core/index.ts` 文件中的核心模块中。它被添加在 `CoreModule` 类的 `@NgModule` 装饰器的 `declarations` 和 `exports` 属性中。

## 使用 `toFriendlyDuration` 管道

为了使用这个新管道，我们需要在 HTML 中结合 Angular 模板表达式来声明它。

在 `core/components/youtube-media` 目录下，我们将新的过滤器添加到 `youtube-media.html` 文件中。注意，解析为 `duration` 属性的表达式后面跟着管道符，然后是管道装饰器元数据中定义的管道名称。

```html
{{ media.contentDetails.duration | toFriendlyDuration }}
```

完成此代码更新后，时间长度、点赞数和观看数应如图 5-3 所示进行渲染。

![A431785_1_En_5_Fig3_HTML.jpg](img/A431785_1_En_5_Fig3_HTML.jpg)

**图 5-3.** 所有三个元数据属性在每个媒体卡片下解析并渲染

## 搜索新查询时清空结果

这一步实现起来非常简单。可能有几种不同的编码方式。

首先，在 `youtube.search.ts` 文件中向 `YoutubeSearch` 服务类添加一个方法。实际上，这个方法中的代码是从 `search` 方法中提取出来的，因此它是重构的良好候选方案，可以清理 `search` 方法并避免代码重复。现在，我们可以重用这段代码来判断查询是否为新的。

```typescript
@Injectable()
export class YoutubeSearch {
......
search(query: string, shouldBeReset?: Boolean) {
const isNewSearch = this.isNewSearchQuery(query);
....
}
......
isNewSearchQuery (query: string) {
return query !== this.api.config.get('q');
}
}
```

接下来，我们需要更新 YouTube-videos 组件的 `search` 方法处理程序。我们将在 `search` 方法执行 YouTube 搜索服务的 `search` 方法之前，添加一个 `if` 语句，然后向 YouTube 视频列表的存储库分发一个 `RESET` 动作。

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

从现在开始，如果用户搜索一个新的查询，之前的结果将从存储库中的 YouTube 视频列表中移除，只有新结果会渲染到视图中。

## 允许对结果进行分页

分页可以通过 UI 中的多种方式实现。我们将采用一种简单的方法：

1. 在最后渲染的结果后面渲染一个“搜索更多”按钮。
2. 将 UI 中的结果附加到当前已渲染的结果中，并将“搜索更多”按钮推到新的位置。

我们将使用 `YoutubeApiService` 类中已有的一些逻辑，但首先让我们添加 UI 更改。我在 YouTube-list 组件渲染之后，立即将“搜索更多”按钮添加到了 YouTube-videos 组件的模板中。我添加了一个条件性 `ngIf` 指令，以便仅在存在结果时显示此按钮。我使用 `async` 和相同的 `videos$` 可观察对象来确定这一点。

```html
<button *ngIf="(videos$ | async)?.length > 0"
(click)="searchMore()">搜索更多</button>
```

这会在结果之后渲染此按钮，如图 5-4 所示。

![A431785_1_En_5_Fig4_HTML.jpg](img/A431785_1_En_5_Fig4_HTML.jpg)

**图 5-4.** “搜索更多”按钮在结果列表末尾渲染

注意，我为此按钮添加了一个点击处理程序。此按钮调用 YouTube-videos 组件中的 `searchMore` 方法。该方法调用 `YoutubeSearch` 服务的 `searchMore` 方法。此方法在 `YoutubeApiService` 类中设置下一页令牌。代码使用 `setNextPageToken()`，该方法在此类内部管理，因此在搜索参数对象中设置 `pageToken` 属性。

```typescript
// youtube.search.ts
searchMore() {
if (!this.isSearching) {
this.api.setNextPageToken();
}
}
```

请注意，当搜索新查询时，此页面令牌应被清除。这是一个必需条件，因为只有这样 API 才会为新查询返回带有新页面令牌的结果。当前这是在 `search` 方法中完成的。这样就完成了搜索功能的分页支持；它将处理所有需要重置页面令牌的情况。