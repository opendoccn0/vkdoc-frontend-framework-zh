# 3. Service Workers



## Service Worker 与 PWA 核心技术

某些场景下，Web 应用会因没有在浏览器中保持活跃的窗口标签页而受限。然而，当我们将应用带入移动世界时，这一限制便不复存在。因为即便移动应用被关闭，我们仍能通过例如推送通知等方式与用户互动。Service Worker 是为 Web 应用增添特殊能力的最佳选择，能让用户在从移动设备安装这些应用时（无需用户“进入”应用商店或 Google Play），感觉它们浑然天成。

Web 正在不断演进。如今，我们可以创建能同时在应用和浏览器中给用户提供类似体验的机制，这也推动了 PWA 和 Service Worker 的发展。

## 什么是 Service Worker？

Service Worker 可以被看作是一个在后台运行的脚本（JS 文件），无论网站是否打开，它都持续存在。Service Worker 有些令人兴奋的特性：

*   Service Worker 无法直接访问文档对象模型（DOM）。它们通过 `PostMessage` 接口与所掌控的页面进行通信，如有需要，可借此操作 DOM。
*   借助 Service Worker，我们可以控制网络请求的处理方式。
*   Service Worker 通过我此前提及的 `IndexedDB` 存储信息。`IndexedDB` 是浏览器中的一种事务型数据库系统。

### 使用 Service Worker 需要什么？

Service Worker 非常强大，但我们必须在应用中提供两项前提条件，才能整合其优势：

1.  浏览器支持。您可以在此处查看当前的浏览器支持情况：[`https://caniuse.com/#feat=serviceworkers`](https://caniuse.com/%2523feat%253Dserviceworkers)
2.  服务器需启用 HTTPS（`localhost` 除外）

## 理解生命周期

Service Worker 拥有独立于 Web 应用的生命周期（图 3-1）。理解 Service Worker 的生命周期，有助于我们为用户提供卓越的体验。

![../images/483082_1_En_3_Chapter/483082_1_En_3_Fig1_HTML.png](img/483082_1_En_3_Fig1_HTML.png)

*图 3-1：Service Worker 的生命周期*

让我们来看看各个状态：

*   **安装中（Installing）**：这是触发的第一个事件。每个 Service Worker 只会触发一次。如果此事件中调用的 promise 失败，浏览器将会丢弃该 Service Worker，并且不会让它接管客户端。
*   **已激活（Activated）**：当 Service Worker 接管客户端并准备好处理事件后，会进入 `activated` 状态。此时 Service Worker 处于活跃状态。
*   **已终止（Terminated）** 与 **获取/消息（Fetch/Message）**：在 Service Worker 掌控页面后，它可以处于两种状态之一：`terminated`（为节省内存）或 `fetch/message`（处理网络请求）。

```
self.addEventListener('install', event => {
// 安装阶段代码
});
self.addEventListener('activate', event => {
// 激活阶段代码
});
self.addEventListener('fetch', event => {
// 获取阶段代码
});
self.addEventListener('message', function(messageEvent) {
// 消息阶段代码
})
```

## 为应用添加 Service Worker

现在让我们为应用添加 Service Worker：

1.  创建一个 JS 文件 `sw.js`，并将其放置在 Web 项目的根目录（通常与主入口文件同级）。在 Vue 项目中，我们需要将此文件移动到 `public/` 文件夹，因为当我们构建项目时，工具会将此文件夹视为 Web 应用的根目录。
2.  通过添加以下代码来注册 Service Worker：

```
if ('serviceWorker' in navigator) {
window.addEventListener('load', function() {
navigator.serviceWorker.register('/sw.js').then(function(registration) {
// 成功
console.log('SW registered.');
}, function(err) {
// 错误
console.log('Something bad happened :(', err);
});
});
}
```

## 核心技术

得益于一些核心技术，Service Worker 得以实现新增功能。我们接下来看看这些技术。

### Promise

Promise 是 Web 平台的一项升级，旨在处理异步场景。Promise 是一个表示异步操作最终值的对象。一个 Promise 可能处于以下状态之一：

*   **pending（待定）**：初始状态
*   **fulfilled（已兑现）**：操作成功完成
*   **rejected（已拒绝）**：操作失败

我们可以使用以下语法创建一个基础的 Promise：

```
const myPromise = new Promise((resolve, reject) => {
// 已兑现
resolve(someValue);
// 已拒绝
reject("failure reason");
});
```

并且可以使用 `then()` 和 `catch()` 来使用这个 Promise：

```
myPromise.then(
(response) => {
console.log("success!", response);
}
).catch(
(error) => {
console.log("error!", error);
}
);
```

我们在集成到脚本中的每一个应用程序编程接口（API）里都会用到 Promise，因此我们必须深入理解这一概念。

### Fetch API

Fetch API 是一种新的 Web 接口，旨在简化 `XMLHttpRequest`，并提供更多有助于通过网络搜索资源的功能。

其用法如下：

```
var myImage = document.querySelector('img');
fetch('someimage.jpg').then(function(response) {
return response.blob();
}).then(function(myBlob) {
var objectURL = URL.createObjectURL(myBlob);
myImage.src = objectURL;
});
```

如您所见，它的工作方式类似于 Promise，并且易于进行响应管理。此外，得益于其 `request` 和 `response` 对象，我们能很好地控制从网络中拦截的请求。

### Cache

将文件保存到本地是 PWA 提供的最重要的优势之一。让我们稍作思考。

手机用户经常会遇到网络连接很差的情况，比如在地铁上或在地下室里。用户只想获得我们服务的良好体验，因此我们需要 Cache API 和 Cache Storage API 将重要文件存储到本地，并在所有情况下都使用应用外壳进行响应。这样，即使用户的网络连接不稳定，也无需等待 PWA 的用户界面加载。

Cache Storage 是新的存储层；请不要将其与浏览器缓存混淆。要与 Cache Storage 进行交互，我们使用 `cache` 对象：

```
caches.open(cacheName).then(function(cache) {
// 缓存代码写在这里
});
```

我们可以使用 Chrome DevTools 在 Application 标签页的 Cache 部分找到 Cache Storage（图 3-2）。

![../images/483082_1_En_3_Chapter/483082_1_En_3_Fig2_HTML.jpg](img/483082_1_En_3_Fig2_HTML.jpg)

*图 3-2：Google Chrome DevTools 中的 Cache Storage 部分*

上面的代码片段展示了 `cache` 存储 API 的基本用法。`cache` 对象允许我们执行一些重要的操作。以下列举几个：

*   `cache.addAll()`：向缓存存储中添加一个元素数组。
*   `cache.delete()`：从缓存存储中删除一个元素。
*   `cache.match()`：获取与所传参数匹配的第一个元素。如果找不到，则返回 `undefined`。
*   `cache.put()`：允许向缓存中添加一个新元素。

让我们在 Service Worker 中实现 Cache Storage。为此，我们创建一个版本号和一些想要存储的资源。在我们的新文件 `sw.js` 中，我们需要一个变量来标识 Service Worker 版本，以便将来激活更新：

```
const currentCache = 'cache-v1.0';
```

此外，我们还需要一个包含将要缓存到存储中的文件的数组：

```
const files = [
"favicon.ico",
"icons/icon-128x128.png",
"icons/icon-144x144.png",
"icons/icon-152x152.png",
"icons/icon-192x192.png",
"icons/icon-384x384.png",
"icons/icon-512x512.png",
"icons/icon-72x72.png",
"icons/icon-96x96.png",
"index.html",
"manifest.json",
];
```



此外，我们需要监听 Service Worker 生命周期中的 `install` 和 `activate` 事件。接着，在检测到 `install` 事件时，我们将文件添加到缓存存储中；当 `currentCache` 由于 `activate` 事件而拥有新版本时，则更新我们的文件：

```javascript
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(currentCache).then(cache => {
      return cache.addAll(files);
    })
  );
});
self.addEventListener('activate', event => {
  event.waitUntil(
    caches.keys().then(cacheNames => Promise.all(
      cacheNames.filter(cacheName => {
        return cacheName !== currentCache
      }).map(cacheName => caches.delete(cacheName))
    ))
  );
});
```

你可以通过 [repo](https://github.com/carlosrojaso/appress-book-pwa) (`https://github.com/carlosrojaso/appress-book-pwa`) 使用以下命令访问：

```bash
$git checkout v1.0.6
```

## 调试我们的 Service Worker

要检查一切是否正常，我们需要运行：

```bash
$npm run build
```

然后运行：

```bash
$serve -s dist
```

接着，打开 Chrome DevTools 并找到 Application 选项卡。选择 Service Workers。你应该能在屏幕上看到关于你的 Service Worker 的信息（图 3-3）。

![../images/483082_1_En_3_Chapter/483082_1_En_3_Fig3_HTML.jpg](img/483082_1_En_3_Fig3_HTML.jpg)

图 3-3 Google Chrome DevTools 中 Service Worker 状态为已激活并正在运行

此时，我们正在缓存存储中保存一些文件（图 3-4），但我们还没有实现离线支持，因为我们现在是从网络获取文件。在第 4 章中，我们将学习如何在离线时从缓存存储中获取文件。

![../images/483082_1_En_3_Chapter/483082_1_En_3_Fig4_HTML.jpg](img/483082_1_En_3_Fig4_HTML.jpg)

图 3-4 Google Chrome DevTools 中的缓存存储部分

## 总结

Service Worker 是一个在后台执行的 JavaScript 文件，无论网页是否处于打开状态。借助 Service Worker，我们可以为 CacheStorage 等 Web API 的新世界提供支持，并使用离线功能来改善用户与我们应用的交互体验。

