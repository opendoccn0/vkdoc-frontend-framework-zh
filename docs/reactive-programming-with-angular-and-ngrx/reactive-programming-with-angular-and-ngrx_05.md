# 使用 `ngrx/store` 添加状态管理

软件开发最重要的方面之一是状态管理。每个开发项目都会对随时间变化的数据以及对该数据所做的任何更新进行某种跟踪。

在前端开发中处理用户界面时，拥有一个单一的数据来源至关重要。UI 应该显示数据的精确状态。在 JavaScript 中，很容易丢失对数据结构的引用，从而产生幽灵引用，导致错误数据的不正确呈现。

在使用 Angular 1 版本时，保持和跟踪状态的一个常见最佳实践是在服务（而非控制器）中管理状态。然而，即便如此，如何更新此状态的实现完全依赖于开发者。跟踪状态更新并对其进行预测最终是一项艰巨的任务。必须有更好的方法。

在本章中，我们将讨论状态管理的好处，以及它如何利用一致的、可预测的状态变化。我们将开始深入学习 Angular 的 ngrx 套件，包括 `ngrx/store` 库以及基于 RxJS 的状态管理。我们将把 `ngrx/store` 集成到我们的应用程序中，将状态连接到组件，并最终在屏幕上显示出来。

## 使用 Store 进行状态管理的好处

`ngrx/store` 是一个用于 Angular 应用程序状态管理的库。在我们开始理解 `ngrx/store` 的技术细节之前，了解集成 store 解决方案的优势以及它如何促进开发、生产和测试阶段至关重要。

### 状态的单一位置

Store 解决方案要求将应用程序的状态保存在一个目录中。这使得预测对状态结构的更新或更改，以及在被 reducer 保存之前如何操作和存储它变得更加容易。

### 性能

利用单向数据流，依赖单个状态变化并利用观察者（observables），使得 Angular 的变化检测更加精确和高效，因为它旨在标记需要更新的直接路径。

### 可测试性

由于 store 是 reducers（纯函数）的集合，因此很容易为这些函数编写测试；给定相同的输入，纯函数应输出相同的结果。此外，纯函数不会产生副作用；即，更改或更新其作用域之外的变量。每个测试可能涵盖各种各样的案例，测试覆盖率报告最终可以汇总这些案例。

### 开发者工具

上述所有元素都为创建有用的开发者工具奠定了非常高效的基础，这些工具可以在使用 store 解决方案进行开发时为你提供帮助。Redux（在第 [1 章](http://dx.doi.org/10.1007/978-1-4842-2635-3_1)中介绍）最初是伴随着“时间旅行”的概念引入的——在状态变化时对其进行观察，并能够控制它，理解在开发过程中何时以及为何出现问题。其他有用的功能可以通过在动作（actions）派发前后连接到 store 来实现——包括客户端和后端存储、日志记录（客户端和后台）以及任何其他可以提供有用功能的“中间件”。

## Redux 入门

正如我之前提到的，前端应用程序中的状态管理有多种形式。简单来说，“状态管理”指的是基本的 CRUD（创建、读取、更新和删除）操作：检索状态、更改状态、删除状态以及创建新状态。

Redux 为如何实现正确的状态管理提供了许多挑战的答案。Redux 是一种可预测的应用程序状态管理解决方案。由 Dan Abramov 开发，Redux 是一个实现了 Flux 思想的库。Flux 是一种设计模式，它普及了单向数据流（也称为单向流），由 Facebook 首次提出。

### Flux

Flux 模式的核心是，执行 CRUD 操作的流程应该是单向的。状态应该通过向 store 派发动作（action）来更新，而不是直接操作它。一旦 store 更新，视图（view）应重新渲染最新的状态。

目前已有数十种 Flux 的实现。其中一些使用了更彻底的方式来处理多个 store 和动作，而另一些则采用了更简单的方法。Redux 采用了更简单的方法，最终在前端应用程序的状态管理领域广受欢迎。

`ngrx/store` 是 Redux 的一种实现，它使用 RxJS 开发，同时保留了 Redux 的核心概念和 API。在我们深入研究 `ngrx/store` 之前，我们将回顾一下 Redux 的基本概念。

### Redux 实战

Redux 是一个用于状态管理的 JavaScript 库。尽管它是围绕 React 框架开发的，但它与任何框架无关。它借鉴了 Flux 和 Elm 的思想，帮助你在利用函数式编程强大功能的同时设计出具有一致行为的应用程序。

在 Redux 中，状态保存在 store 中。store 本质上是一个单例对象，是对某个数据结构的引用。这些数据通过称为 reducers 的纯函数进行更新。reducer 的返回值在 store 中创建一个新状态。在以下代码片段中，我们创建了一个简单的 reducer 函数，它返回一个值来指示电灯开关是打开还是关闭：

```
import { createStore } from 'redux';
// reducer
function lightSwitch(state = 0, action) {
switch (action.type) {
case 'LIGHT_ON':
return 1;
case 'LIGHT_OFF':
return 0;
default:
return state;
}
}
```

要将此 reducer 连接到 store，我们使用 `createStore` 函数：

```
let store = createStore(lightSwitch);
```

为了打开和关闭灯，我们开始派发相应的动作：

```
store.dispatch({ type: 'LIGHT_ON' }); // 打开灯 - '1'
store.dispatch({ type: 'LIGHT_OFF' }); // 关闭灯 - '0'
```

为了在 store 中的值发生变化时监听事件，我们可以订阅 store：

```
store.subscribe( () => {
console.log(store.getState()); // 输出状态
});
```

这就是在任何框架中使用 Redux 作为状态管理解决方案的基础。然而，Redux 的功能远不止于此，它还包括更多。它包含了允许通过连接插件来扩展库功能的中间件；例如，添加异步动作来改变状态。



### Redux 中的 `Reduce` 与 `Flux`

考虑到状态保存在数组中，而 reducer 用于操作 Flux 存储中的实际数据，为了实现该存储，`reduce` 函数（来自数组）将另一个函数作为第一个参数，并将初始值作为第二个参数。最终，`reduce` 操作的输出包含一个值。

为状态的每个切片都设置一个 `reduce` 函数的概念非常适合 `Array.reduce` 函数，既利用了生成新状态（数组）的性能，也减少了在调用 action 后应用状态变化时的样板代码。

## `ngrx/store`

`ngrx/store` 本质上是 Angular 版本的 Redux。底层基于 RxJS，它实现了 Redux API，同时暴露了 RxJS API 的特性。这使得存储从一开始就支持异步操作，因为 RxJS 统一了同步和异步事件处理。

与 Redux 类似，`ngrx/store` 基于单向数据流，如图 3-1 所示。

![A431785_1_En_3_Fig1_HTML.gif](img/A431785_1_En_3_Fig1_HTML.gif)

**图 3-1.** 简单的 `ngrx/store` 状态流

接下来，我们将深入探讨 `ngrx/store` 及其实现，并将其集成到我们的应用程序中。

### 核心概念

与 Redux 类似，`ngrx/store` 的使用围绕三个主要对象设计：

1.  `store`
2.  `reducers`
3.  `actions`

在底层，还有更多的对象，这使得使用这三个对象变得轻而易举。

### `Store`

`store` 是一个保存应用程序状态的单例对象。它应被视为传递给应用程序的唯一且单一的数据源。遵循此规则，`store` 在任何时候都代表应用程序真实且唯一的状态。

可以将 `store` 视为一个具有事件总线功能的对象。因为其主要目标之一是保持和追踪状态，为了能够获知状态更新，我们可以“订阅”`store`。另一方面，要更改状态，我们可以使用新的状态值“派发”一个 action。

为实现这一点，`store` 包含了 RxJS 的两个重要特性：可观察对象（observable）和观察者（observer）。

#### `Rx.Observable`

可观察对象是一种保存可能随时间更新数据的对象。可以订阅它以在数据更新或更改时获得通知。换句话说，该对象允许 `store` 保存和追踪数据，被其订阅者“观察”，并在有变化时通知它们。

区分两种类型的可观察对象很重要。“热”可观察对象甚至在订阅之前就产生值（例如，鼠标移动事件）。“冷”可观察对象只有在被观察者订阅后才会产生值。

这是一个简单的可观察对象，它发出值 1、2 和 3，然后完成整个过程。

```javascript
var observable = Rx.Observable.create(observer => {
observer.next(1);
observer.next(2);
observer.next(3);
observer.complete();
});
```

通常，通过可观察对象发出的数据被称为流。虽然看起来很简单，但在可观察对象将流的值发送给其订阅者之前（对于冷可观察对象，是在订阅之后），这些值可以通过操作符函数进行转换。例如，就像在 JavaScript 数组中一样，值在被发送到订阅函数之前可以被映射成新值：

```javascript
var observable = Rx.Observable.create(observer => {
observer.next(1);
observer.next(2);
observer.next(3);
observer.complete();
}).map(value => value * 2);
```

#### `Rx.Observer`

观察者是一种可以订阅可观察对象的对象。换句话说，该对象允许 `store` 监视其状态的更新，然后让这个更新传递给下一个订阅者。

观察者应至少实现一个可观察对象可能随时间调用的三个函数之一：`next(x)`、`error(e)` 和 `complete()`。要将观察者连接到可观察对象并开始接收值，应使用 `subscribe` 方法：

```javascript
var observable = Rx.Observable.create(observer => {
observer.next(1);
observer.next(2);
observer.next(3);
observer.complete();
});
var observer = {
next: (value) => console.log(value),
error: (err) => console.log(err),
complete: () => console.log('done!')
};
observable.subscribe(observer);
```

> **注意**  
> 只有在订阅可观察对象后，值才能被发出。每个 `subscribe` 方法都会为订阅的函数创建一个新的执行环境。

一个可观察对象可以有多个观察者订阅它。但是，由于 RxJS 会为每个订阅者创建一个新的执行环境，因此如果值被转换（例如，使用 `map`），每个订阅者都将获得最新的转换值。

```javascript
var observable = Rx.Observable.create(observer => {
observer.next(1);
observer.next(2);
observer.next(3);
observer.complete();
}).map(value => value * 2);
observable.subscribe(val => console.log('1st', val));
observable.subscribe(val => console.log('2nd', val * 2));
```

这段代码的输出将是：

```
1st 2
1st 4
1st 6
2nd 4
2nd 8
2nd 12
```

但是，回顾 Redux 中的 `store` 概念，我们希望数据既是可观察对象又是观察者。一方面，我们希望观察 `store` 的数据是否有任何变化。另一方面，我们希望在将这些值发送给潜在的订阅者之前，对这些数据执行一些操作。

#### `Rx.BehaviorSubject`

`BehaviorSubject` 是可观察对象和观察者对象的组合。它实际上可以被认为是一个特殊的事件总线（或事件发射器），它追踪其数据，并在订阅时发出当前值。它存储最新的发出值，一旦有订阅者订阅，该值就会传递给该订阅者。

由于这种存储最新发出值的特殊功能，`BehaviorSubject` 非常适合与存储相关的实现。它凭借其可观察对象和观察者特性，减少了样板代码，并且可以追踪和存储数据以供后续使用。

> **注意**  
> `BehaviorSubject` 是 `Rx.Subject` 的一个变体，而 `Rx.Subject` 是可观察对象和观察者的基本组合，也用于 `Subject` 的其他变体。

`ngrx/store` 中的几个主要对象都基于 `BehaviorSubject`：`dispatcher`、`reducer` 和 `state`。它们各自扩展了 `BehaviorSubject`，并利用其可观察对象和观察者特性，在主存储流旁边发出值。



### Reducers（归约器）

归约器是一个纯函数（类型为`ActionReducer`）。它接收两个值作为输入参数：上一个状态和一个动作对象，该对象包含一个动作类型和一个可选的`payload`属性。它应返回一个新的状态对象作为输出值。因此，测试归约器并覆盖该函数应处理的所有相关情况是很容易的。

存储由一个或多个归约器组成，因此每个归约器代表一部分数据以及如何在存储中更改该数据的方式。它遵循 Redux 的归约器模式。

对于每个归约器，都会创建一个基于`BehaviorSubject`的`Reducer`类实例。它利用了可观察对象和观察者的优势，并将更新后的状态发送到存储的流中。

关于归约器，需要牢记的一条重要规则是：它应始终返回一个新的状态对象，而不是直接修改它。新更新的状态随后会被传递给相应的`subscribe`方法，因此你不必担心在使用该状态对象的地方丢失对其的引用。

归约器对其接收的参数进行操作。第一个参数是上一个`state`，通常用于构建新的状态（复制不应更改的数据）。同时，作为第二个参数发送的`action`数据决定了状态中哪些数据应更改。通常，一个`reducer`函数体类似于这样：

```
export function user (state = {}, action: Action): ActionReducer {
switch (action.type) {
case "UPDATE_NAME":
return Object.assign({}, state, { name: action.payload });
case "LOG_OUT":
return Object.assign({}, {
logged_in: false,
name: ''
});
default:
return state;
}
```

### Action（动作）

要更新状态，必须发出一个动作。`reducer`函数中接收到的`action`对象由类型和载荷（可选）组成。类型是一个字符串值，通过`switch`语句进行判断。

`payload`属性是可选的，可以包含任何数据类型。如果动作需要携带任何相关数据来更新状态，那么载荷将保存这些数据。

使用存储的`dispatch`方法即可发出动作。这是更新存储中状态的唯一方法；不应使用其他任何方法。一旦分派了一个动作，存储就会对其所有已注册的归约器执行归约过程，生成新状态，并更新订阅者。

我们将采用的一个常见做法是使用动作创建器来创建动作。动作创建器接收一个可选参数作为载荷数据，并返回一个包含动作类型和载荷的对象。由于动作的发出很常见，我们可以重用动作对象的创建过程，封装其创建过程，并确保返回的对象关联了确切的动作类型。这也允许我们在需要这些动作的测试中使用模拟数据。

作为定义“动作创建器”的示例，如果要分派一个用于更新用户名的动作，我们可以直接调用`updateName`方法（假设它存在并且已由服务或自身导入），并将其作为参数传递给`dispatch`：

```
updateName(name: string): Action {
return {
type: "UPDATE_NAME",
payload: name
};
}
// 使用方式
this.store.dispatch(updateName("oren"))
```

这总结了 ngrx/store 的核心概念。接下来，我们将把它连接到我们的应用程序中，添加第一个归约器，并在屏幕上显示出来。

## 添加 ngrx/store

现在我们已经理解了 ngrx/store 的基本概念，是时候在相关文件中将其实际连接到我们的应用程序，并开始将它作为状态管理工具来使用了。为此，我们需要执行以下主要步骤，所有这些步骤将在后续小节中详细介绍。

1.  安装 npm 包。
2.  定义主存储模块。
3.  创建 YouTube 视频归约器。
4.  将归约器连接到存储。
5.  将归约器连接到组件。

### 安装 NPM 包

ngrx/store 可以通过 npm 注册表作为 npm 包进行安装。它分为 ngrx/core 和 ngrx/store。要安装，我们可以直接使用`npm`：

```
npm install ngrx/store ngrx/core --save-dev
```

### 定义主存储模块

`文件` 本节指的是`src/app/core/store`目录。

ngrx/store 是一个 Angular 模块；然而，我们将定义应用程序存储模块，这样我们就可以简单地将其包含在主应用程序模块中。不需要单独的模块。

让我们关注此目录中的`index.ts`文件。首先，我们导入所有与创建存储相关的对象：

```
import { NgModule } from '@angular/core';
import { Store, StoreModule } from '@ngrx/store';
import { ActionReducer, Action, combineReducers } from '@ngrx/store';
import { compose } from '@ngrx/core/compose';
```

接下来，我们定义占位符。目前这些将是空的，但请放心——我们稍后会添加相关代码。然后，我们为存储`EchoesState`定义一个接口。这将在开发中为我们提供帮助，提供代码补全和错误报告辅助。这样，我们定义一个`actions`数组，并将其提供给我们模块，以便我们以后可以从文件中导入动作。

最后，我们包含`reducers`对象，它保存函数归约器引用，并将用于创建保存应用程序数据的存储对象。

```
export interface EchoesState {
}
const actions = [
];
const reducers = { };
```

接下来，我们定义自己的`CoreStoreModule`，准备将其导入到我们的主应用程序模块文件中。

```
@NgModule({
imports: [
StoreModule.provideStore(composeStore),
],
declarations: [
],
exports: [
],
providers: [ ...actions ]
})
export class CoreStoreModule {};
```

实际上，这个模块已经通过核心模块（`src/app/core/index.ts`）连接到应用程序的主模块。这意味着任何消费应用程序核心模块的其他模块都可以使用该存储对象。

目前，存储中没有任何内容可供消费并在屏幕上显示。让我们创建第一个归约器。

### 创建 YouTube 视频归约器

`文件` 本节指的是`src/app/core/store/youtube-videos`目录。

YouTube 视频归约器负责存储 YouTube 媒体项对象的数组。此目录包含四个文件：

#### youtube-videos/index.ts

此文件导出此归约器的动作和归约器函数，以便在导入后可以轻松连接到存储。

```
export * from './youtube-videos.reducer';
export * from './youtube-videos.actions';
```

#### youtube-videos /youtube-videos.actions.ts

在此文件中，我们声明此归约器可以处理的动作，以及允许应用程序模块分派的动作。

这些动作可通过应用程序任何模块（可注入）都可以使用的服务获得。然而，我们将使用动作创建器来封装其创建过程并实现重用。请注意，每个动作都被定义为一个带有前缀的静态属性。这确保了在调用归约器时每个动作的唯一性。导入`Action`接口是为了提示每个`action creator`函数的返回值。

```
import { Injectable } from '@angular/core';
import { Action } from '@ngrx/store';
@Injectable()
export class YoutubeVideosActions {
static ADD = '[YoutubeVideos] ADD_VIDEOS';
static RESET = '[YoutubeVideos] RESET';
addVideo(videos: GoogleApiYouTubeVideoResource[]): Action {
return {
type: YoutubeVideosActions.ADD,
payload: videos
};
}
reset(): Action {
return {
type: YoutubeVideosActions.RESET
};
}
}
```



#### `youtube-videos/youtube-videos.reducer.ts`

该 reducer 文件定义了`reducer`函数，每次派发 action 时，store 都会运行这个函数。

首先，导入`ActionReducer`和`Action`接口，以明确 reducer 函数的类型及其返回值类型。

其次，为此 reducer 定义了`EchoesVideos`接口——它是一个数组，包含`GoogleApiYouTubeVideoResource`类型的对象。在将 reducer 连接到 store，以及后续在展示型组件中使用此 reducer 时，我们都会用到这个接口。同样，这也能让 TypeScript 的 linting 工具以及支持 TypeScript 的代码编辑器辅助完成代码补全和错误报告。

`videos ActionReducer`是实际的 reducer 函数。它期望第一个参数是一个`state`数组，如果该参数不存在，则将其初始化为空数组。它还期望一个`action`对象，该对象通过其`type`属性以及可选的`payload`属性进行处理。注意`RESET` case 返回的是一个空数组，因此它不需要使用 action 的 payload。

```typescript
import { ActionReducer, Action } from '@ngrx/store';
import { YoutubeVideosActions } from './youtube-videos.actions';

export interface EchoesVideos extends Array {};

export function videos (state: EchoesVideos = [], action: Action): ActionReducer {
  switch (action.type) {
    case YoutubeVideosActions.ADD:
      return [...state, ...action.payload];
    case YoutubeVideosActions.RESET:
      return [];
    default:
      return state;
  }
};
```

### `youtube-videos /youtube-videos.spec.ts`

此文件包含针对该 reducer 的测试。由于我们测试的是一个简单的 JavaScript 函数，测试代码相当简单，并且无需将其连接到 Angular。Angular 的默认测试框架是 Jasmine。不过，Angular 对测试框架完全不加限制，你可以根据自己的需求自由选择合适的解决方案。

首先，我们需要导入`videos` reducer 函数以及相关的 actions 类。接着，我们从静态文件中导入一个 json 对象，该对象将用作`ADD` action 的 payload 数据。向 store 添加视频有多种方式。在 Echoes Player (Lite) 中最常见的方式是通过其数据 API 搜索 YouTube。

然而，我们并不希望在每次测试时都真的向 YouTube 的 API 发送 ajax 请求。相反，我们想要测试向 store 添加视频的操作，特别是测试 ajax 请求是否成功返回了响应。因此，我们导入一个 json 文件，该文件是来自 tests 目录（位于应用的根目录）的一个模拟视频条目数组。

```typescript
import { videos } from './youtube-videos.reducer';
import { YoutubeVideosActions } from './youtube-videos.actions';
import { YoutubeMediaItemsMock } from '../../../../../tests/mocks/youtube.media.items';
```

现在，我们可以使用`describe`来创建一个测试套件了。由于`YoutubeVideosActions`类不存储数据也没有任何副作用，我们可以为整个测试套件只实例化它一次。当这个类被注入到我们的应用时，Angular 在幕后也会执行同样的操作。但在此处，我们必须手动进行实例化，以便能够使用它的函数。

```typescript
describe('The Youtube Videos reducer', () => {
  const mockedState = [];
  const youtubeVideosActions = new YoutubeVideosActions();
```

接下来，使用`it`函数定义了三个测试规范（specs）。每个 spec 都应该定义自己的期望。对于第一个 spec，我想确保当`videos` reducer 函数接收到一个它无法处理的 action 类型时，它会返回当前的状态。为了测试这一点，我只需运行该函数，将状态作为第一个参数，将一个包含未知类型的 action 对象作为第二个参数传入。然后，我将期望值设置为匹配该状态。

```typescript
  it('should return current state when no valid actions have been made', () => {
    const state = [...mockedState];
    const actual = videos(state, { type: 'INVALID_ACTION', payload: {} });
    const expected = state;
    expect(actual).toBe(expected);
  });
```

对于第二个 spec，我想测试`ADD` action。为此，我再次调用`videos`函数。这一次，函数接收的第二个参数是一个模拟的 YouTube 条目对象数组，同时使用`addVideos` action 创建器来创建一个正确的`ADD` action。最后，我期望状态发生变化，并在原有状态的基础上包含这个新数组。

```typescript
  it('should ADD videos', () => {
    const state = [...mockedState];
    const actual = videos(state, youtubeVideosActions.addVideos(YoutubeMediaItemsMock));
    const expected = [...state, ...YoutubeMediaItemsMock];
    expect(actual.length).toBe(expected.length);
  });
```

对于最后一个 spec，我测试`RESET` action。首先，我创建一个包含来自`YoutubeMediaItemsMock`文件的 YouTube 对象数组的初始状态对象。然后，我调用`videos` reducer 函数，将这个初始状态作为第一个参数（记住：这个参数充当 store 中存在的当前状态），同时传入`reset()`函数（或 action 创建器）。调用此 action 的结果是，我期望初始状态变为空，即其长度应该等于零。

```typescript
  it('should empty the state when RESET', () => {
    const state = [...YoutubeMediaItemsMock];
    const actual = videos(state, youtubeVideosActions.reset());
    const expected = 0;
    expect(actual.length).toEqual(expected);
  });
});
```

如果我们在终端中运行`npm test`，并祈祷一切顺利，我们将得到如图 3-2 所示的测试结果（假设`app.spec.ts`中的测试已通过`xdescribe`被禁用，因为目前尚未为其添加代码，故当前无法通过）。

![A431785_1_En_3_Fig2_HTML.jpg](img/A431785_1_En_3_Fig2_HTML.jpg)

**图 3-2.** YouTube videos reducer 的测试结果

很高兴看到 YouTube videos reducer 的所有五个测试规范都标记为绿色勾号（在源代码中你还能找到另外两个测试规范）。

有了这些结果，我们可以放心，我们的 reducer 函数会按预期处理数据。认识到我们有责任找出并实现该 reducer 应处理的所有边界情况的测试规范，这一点很重要。

现在，我们有了一个完全可用且经过测试的 reducer，是时候将 reducer 连接到 store，并将 store 连接到应用，以便查看和显示其内容了。



### 将 Reducer 连接到 Store

`文件` 本节内容涉及 `src/app/core/store/index.ts` 文件。

为了将 YouTube 视频的 reducer 连接到 store，我们需要导入 reducer 函数及其相关的 actions 类。

首先，我们导入 `videos` 的 reducer 函数和 `YoutubeVideosActions` 类。

```typescript
import { NgModule } from '@angular/core';
import { Store, StoreModule } from '@ngrx/store';
import { ActionReducer, Action, combineReducers } from '@ngrx/store';
import { compose } from '@ngrx/core/compose';
// reducers
import { videos, YoutubeVideosActions, EchoesVideos } from './youtube-videos';
```

我们还导入了 `EchoesVideos`，以便在主 store 中将其类型 `EchoesVideos` 用于定义 `videos` 条目。`YoutubeVideosActions` 类被添加到了 `actions` 数组中，该数组稍后会在本文件中作为该模块“providers”的一部分被引入。

```typescript
export interface EchoesState {
  videos: EchoesVideos;
}
const actions = [
  YoutubeVideosActions
];
```

我们尚未将 reducer 连接起来。要使其正式连接到主 store，我们只需将其作为一个键添加到 `reducers` 对象中。这个对象会被传递给 `provideStore` 方法，该方法会创建实际的 store 实例。

```typescript
const reducers = { videos };
@NgModule({
  imports: [
    StoreModule.provideStore(reducers),
  ],
  declarations: [
  ],
  exports: [
  ],
  providers: [ ...actions ]
})
export class CoreStoreModule {};
```

现在，reducers 已连接到我们的应用，它们已经可以被组件使用了。

### 将 Reducer 连接到组件

`文件` 本节内容涉及 `src/app/youtube-videos/youtube-videos.component.ts` 文件。

首先，我们需要导入将在该组件中使用的 store 对象。我们需要 `EchoesState` 接口、`EchoesVideos` 接口、`YoutubeVideosActions` 类以及 `YoutubeMediaItemsMock` 文件（用于演示）。

```typescript
import { Component, EventEmitter, Input, Output, ChangeDetectionStrategy, OnInit } from '@angular/core';
import { Observable } from 'rxjs/Observable';
import { Store } from '@ngrx/store';
import { EchoesState } from '../core/store';
import { EchoesVideos, YoutubeVideosActions } from '../core/store/youtube-videos';
import { YoutubeMediaItemsMock } from '../../../tests/mocks/youtube.media.items';
```

接下来，我们在 `YoutubeVideos` 组件上定义一个 `videos$` 属性，它将持有对 store 中 `videos` 键的引用。为了使它对 TypeScript 友好，我们在这里使用 `EchoesVideos` 接口来标注我们期望得到一个 `EchoesVideos` 类型的 observable。接着，我们在 `constructor` 方法中注入 `YoutubeVideosActions` 类和 `Store` 对象。我们使用 `EchoesState` 来定义这种类型的 store。

```typescript
export class YoutubeVideosComponent implements OnInit {
  videos$: Observable<EchoesVideos>;
  constructor(
    private youtubeVideosActions: YoutubeVideosActions,
    private store: Store<EchoesState>
  ) {
  }
```

现在，我们需要连接 `videos$` 属性，使其能够“监听”我们 store 中 `videos` reducer 的变化。这样，每当该 reducer 被新状态更新时，`videos$` 属性就会收到通知。使用 store 的 `select` 方法来定义当状态改变时应返回哪一部分的状态。在这里，我们选择 `state.videos` 并将其返回给 observable 成员 `videos$`。最好在输入参数初始化后的 `ngOnInit` 组件生命周期钩子中执行此连接操作。

```typescript
ngOnInit() {
  this.videos$ = this.store.select(state => state.videos);
  this.store.dispatch(this.youtubeVideosActions.addVideos(YoutubeMediaItemsMock));
}
```

请注意，为了本演示，我 dispatch 了 `YoutubeMediaItemsMock` 数组来模拟 YouTube 搜索结果响应。看我是如何使用 `youtubeVideosActions` 将视频添加到 reducer 中的。这个 dispatch 动作最终会调用 `videos` reducer 函数，并使用 `ADD` case 来更新状态。

最后一步（但仍然是在屏幕上显示内容的重要一步）是使用该组件的模板来渲染来自 `videos$` observer 的数据。

要在视图中使用 observable，我们需要使用 `async` 管道。由于 `videos$` 不是一个真正的数组，`async` 管道使我们能够从这个对象中提取实际数据并在视图中使用它。（这只是下一章的一个非常简短的介绍。）每当数据在依赖于 `videos` reducer 的 `videos$` observer 中发生变化时，我们便使用 `async` 管道来提取数据。然后，我们渲染这个 `videos` 数组的长度。

```typescript
@Component({
  selector: 'youtube-videos',
  template: `
    <h1>搜索结果</h1>
    <p>共有 {{ (videos$ | async).length }} 个视频</p>
  `
})
```

这个表达式内部涉及几个操作，如下所示：

1.  我们要求视图监听 `videos$` observer 的变化。
2.  变化发生后，它们会被传播到该组件的 html 代码中。我们要求计算 `videos` 数据对象的 `length` 属性。此操作仅在来自 `videos$` reducer 的数据被解析后才执行。

现在，我们可以运行应用程序并查看效果：

1.  在终端中运行：`npm start`。
2.  打开浏览器，导航至 `http://localhost:3000`。

你应该能看到类似图 3-3 所示的内容，指示了 `videos` reducer 中存在的视频数量：

![A431785_1_En_3_Fig3_HTML.jpg](img/A431785_1_En_3_Fig3_HTML.jpg)

**图 3-3.** 从 videos reducer 渲染数据

我们可以更进一步，渲染一个带图片的视频列表：

![A431785_1_En_3_Fig4_HTML.jpg](img/A431785_1_En_3_Fig4_HTML.jpg)

**图 3-4.** 从 videos reducer 渲染视频列表

```typescript
@Component({
  selector: 'youtube-videos',
  template: `
    <h1>搜索结果</h1>
    <p>共有 {{ (videos$ | async).length }} 个视频</p>
    <div *ngFor="let video of (videos$ | async)">
      <p>{{ video.snippet.title }}</p>
    </div>
  `
})
```

恭喜！你已经成功将第一个真正的 reducer 连接到了应用的视图。

### 总结

在本章中，我介绍了状态管理的概念及其在 JavaScript 中通过 Redux 的流行度。我介绍了 `ngrx/store` 作为一个基于 RxJS 的、适用于 Angular 的状态管理解决方案，以及它的优势和核心概念。最后，我详细讲解了将 `ngrx/store` 添加到我们的应用、创建 store 的第一个 reducer，以及在视图中通过组件使用它所需要遵循的步骤。

在接下来的章节中，我们将在这些概念的基础上，结合应用的更多方面，同时加入更多的 reducer 和相关技术来构建应用。



