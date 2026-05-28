# 添加播放器

是时候制造点动静了！到目前为止，我们已经添加了搜索功能，允许用户搜索并显示搜索结果。现在是时候为 Echoes 添加最重要的功能之一——播放器模块了。

此播放器的集成涉及几个挑战：

1. 集成一个创建 DOM 元素的第三方 API
2. 集成一个与远程服务交互的第三方 API
3. 为播放器组件创建一个新的存储库

## 创建主播放器服务

**注意：** 本节代码位于 `app/core/services/player/player.service.ts` 中。

使用此模块，我们将开始创建与服务交互的主服务，该服务将用于创建实际 DOM 播放器的实例并与其服务交互来播放视频。

首先，我们导入声明服务所需的相关对象。稍后我们将讨论 `NgZone` 的重要性。我们现在可以引入一个新的 RxJS 可观察对象 `ReplaySubject`：

```typescript
import { Injectable, NgZone } from '@angular/core';
import { ReplaySubject } from 'rxjs/ReplaySubject';
```