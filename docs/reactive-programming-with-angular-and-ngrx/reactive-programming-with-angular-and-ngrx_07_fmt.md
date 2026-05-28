# 创建 now-playlist-filter 展示型组件

如果你对目前所读内容感到跃跃欲试或已相当熟悉，我建议你仅跟随标题（而非阅读具体内容）自行创建该组件。你可以参考 `now-playing` 组件的代码来回顾模板，以便了解我们期望它具备哪些输入和输出。

## 依赖项

该组件的唯一依赖项是框架层面的依赖。如本章前面所述，展示型组件通常不包含任何与应用强耦合的硬编码依赖。

唯一的例外是 `YoutubeMediaPlaylist` 依赖——这是一个位于 `core/store/now-playlist` 路径下的接口。尽管如此，它并不违反"零依赖"规则，因为它并非数据服务或应用服务相关的依赖。

```typescript
import { Component, EventEmitter, Input, Output, ChangeDetectionStrategy } from '@angular/core';
import { YoutubeMediaPlaylist } from '../../core/store/now-playlist';
import './now-playlist-filter.less';
```

## 变更检测模式——OnPush

由于 `now-playing` 是一个容器组件，由 `now-playlist-filter` 和 `now-playlist` 这两个组件构成，因此我们应该使用 `OnPush` 变更检测模式。

此代码可在本书的 `chapter-04` 分支中找到。

```typescript
@Component({
  selector: 'now-playlist-filter',
  template: `
    正在播放（{{ playlistLength }}）
  `,
  changeDetection: ChangeDetectionStrategy.OnPush
})
```

## 定义 @Input 和 @Output

`now-playlist-filter` 组件接收一个 `playlist` 对象作为唯一输入。它暴露了三个事件：`clear`、`filter` 和 `reset`。所有事件都发射 `string` 类型的数据。以下是该组件类的完整代码：

```typescript
export class NowPlaylistFilter {
  @Input() playlist: YoutubeMediaPlaylist;
  @Output() clear = new EventEmitter();
  @Output() filter = new EventEmitter();
  @Output() reset = new EventEmitter();

  handleFilterChange (searchFilter: string) {
    this.filter.emit(searchFilter);
  }

  resetSearchFilter () {
    this.reset.emit('');
  }

  isFilterEmpty () {
    return this.playlist.filter === '';
  }

  clearPlaylist () {
    this.clear.emit('');
  }

  isPlaylistEmpty() {
    return this.playlistLength === 0;
  }

  get playlistLength () {
    return this.playlist.videos.length;
  }
}
```

现在 `now-playing`、`now-playlist` 和 `now-playlist-filter` 三个组件的代码均已实现，我们可以通过名为 Augury 的开发者工具扩展，在浏览器中实时查看并与它们交互。

## 使用 Augury 查看组件

如果已安装 Augury，可以在开发者工具中的 Augury 面板看到组件树视图，如图 4-2 所示。

![A431785_1_En_4_Fig2_HTML.jpg](img/A431785_1_En_4_Fig2_HTML.jpg)

**图 4-2.** Augury 以树状视图显示 Echoes 的组件

### 检查组件

当组件被选中时，其输入和输出属性会显示在右侧的"属性"面板中。你可以直接粘贴或输入来修改输入值，如图 4-3 所示。此外，只需点击"发射"按钮，即可发射带有指定值的组件事件。

![A431785_1_En_4_Fig3_HTML.jpg](img/A431785_1_En_4_Fig3_HTML.jpg)

**图 4-3.** Augury 显示 `now-playlist-filter` 组件的属性

### 总结

本章展示了如何创建与 `ngrx/store` 运作方式一致，并能提升应用其他部分性能的组件。

以下是本章的关键要点：

1. 使用 `store.select` 在容器组件中连接 reducer。

2. 使用展示型组件组合成一个容器组件。

3. 创建无状态的展示型组件。

4. 在容器组件的模板中使用 `async` 管道，自动将更新后的数据传递到展示型组件。

5. 在展示型组件中使用 `OnPush` 变更检测模式。

6. 始终创建新的状态对象，不要直接修改 store 中的状态。

7. 遵循向 store 分发事件的做法，以便在 reducer 文件中处理数据和逻辑。

下一章，我将聚焦于应用的服务层。你将看到如何定义服务，并在已创建的组件中消费服务返回的结果。我们还将探讨如何在智能组件内部使用服务，同时将其结果与 `ngrx/store` 集成。