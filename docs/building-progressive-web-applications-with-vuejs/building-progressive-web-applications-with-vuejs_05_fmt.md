# 4. 缓存策略

如今，大多数 Web 应用在运行时都不具备离线能力。它们几乎完全依赖于服务器。当我们在浏览器中使用 Web 应用时，如果断开了连接，屏幕上就会出现恐龙游戏，这就是我们观察到的情况。这是 Google Chrome 在告诉我们，我们已经离线了（图 4-1）。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig1_HTML.jpg](img/483082_1_En_4_Fig1_HTML.jpg)

图 4-1 Chrome 恐龙游戏

这并不是我们想要避免的唯一场景。还有一种常见场景是，LiFi 既不显示我们的应用，也不显示恐龙，而是让用户面对一个空白的浏览器窗口，只能干等着。

有些解决方案能很好地处理这种无连接状态，例如 PouchDB 或 Firebase。然而，通过使用 `Service Worker`、`IndexedDB` 和 `缓存 API` 等 Web 技术，我们可以为 PWA 规划离线策略。

## 何时存储信息

如果你还记得，`Service Worker` 在其生命周期中有几个阶段（图 4-2），从它被安装开始，到它在 Web 应用中被终止为止。这些时刻非常适合启动保存、更新、返回或删除缓存存储中数据的机制。我们来看看一些可以应用到我们 PWA 中的知名策略。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig2_HTML.png](img/483082_1_En_4_Fig2_HTML.png)

图 4-2 `Service Worker` 生命周期

`install` 事件是首次存储文件的最佳时机。如果你还记得 `Service Worker` 的生命周期，这个阶段是在 Web 应用中检测到它之后达到的。要达到这个阶段，我们会这样做：

*sw.js*

```javascript
const currentCache = 'cache-v1.0.0';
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
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(currentCache).then(cache => {
      return cache.addAll(files);
    })
  );
});
```

你可以通过 [repo](https://github.com/carlosrojaso/appress-book-pwa) (`https://github.com/carlosrojaso/appress-book-pwa`) 使用以下命令访问：

```bash
$git checkout v1.0.7
```

如你所见，我们在应用外壳中将要存储的文件放入了 `files` 数组中。接着，我们进入 `install` 事件，该事件从网络获取应用外壳元素并将其存储在缓存存储中，然后进入 `Service Worker` 的 `activate` 事件（图 4-3）。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig3_HTML.jpg](img/483082_1_En_4_Fig3_HTML.jpg)

图 4-3 在 `install` 事件中保存数据

## 何时更新缓存中的文件

尽管我们假设应用外壳中的文件不会频繁更改，但它们也有可能发生变化，例如，为了改进用户体验、更改品牌形象等。我们必须为这个时刻做好准备，避免让我们的用户永远使用旧版本的应用。

为了处理缓存存储的更新，我们在缓存名称中使用版本号，或者利用 `Service Worker` 生命周期的 `activated` 事件来删除旧文件并用新文件替换它们。更新我们的 `Service Worker` 后，看起来像这样：

*sw.js*

```javascript
const currentCache = 'cache-v1.0.0';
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
self.addEventListener('install', event => {
  event.waitUntil(
    caches.open(currentCache).then(cache => {
      return cache.addAll(files);
    })
  );
});
self.addEventListener('activate', event => {
  let version = 'v1.0.0';
  event.waitUntil(
    caches.keys()
    .then(
      cacheNames => {
        Promise.all(
          cacheNames
          .map(c => c.split('-'))
          .filter(c => c[0] === 'cache')
          .filter(c => c[1] !== version)
          .map(c => caches.delete(c.join('-')))
        )
      }
    )
  );
});
```

你可以通过 [repo](https://github.com/carlosrojaso/appress-book-pwa) (`https://github.com/carlosrojaso/appress-book-pwa`) 使用以下命令访问：

```bash
$git checkout v1.0.8
```

如果你查看之前的代码，你会发现我们在 `Service Worker` 进入 `activate` 事件时添加了一系列操作。我们检查 `cacheNames` 中携带的名称是否与我们 `version` 变量中的版本号相同。如果不同，我们就删除检测到的其他缓存（图 4-4）。这确保了像 `cache-v0.0.0` 或 `cache-v0.0.1` 这样的旧版本会从客户端的缓存存储中被删除。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig4_HTML.jpg](img/483082_1_En_4_Fig4_HTML.jpg)

图 4-4 在 `activate` 事件中更新数据

这两个时刻——当我们首次将文件存储在缓存中以及当我们更新缓存存储时——通常是每个应用都通用的部分。

## 响应请求

尽管有许多策略组合可用于响应用户请求，但有一些已识别的模式对大多数应用都非常有效。

当我们发起一个请求时，`Service Worker` 会触发一个 `fetch` 事件。它包含关于该 fetch 的信息，包括请求以及接收方将如何处理响应：

*sw.js*

```javascript
self.addEventListener("fetch", (event) => {
});
```

### `cacheFirst`

模式从缓存存储中响应请求。如果缓存存储的响应失败，它会尝试从网络获取文件（图 4-5）。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig5_HTML.jpg](img/483082_1_En_4_Fig5_HTML.jpg)

图 4-5 `cacheFirst` 策略流程

*sw.js*

*   *用例*：当内容很少改变时，例如公司网站。内容始终相同。你可以在首次使用时保存文件，在后续使用中提供快速加载，并在内容发生变化时更新不频繁的更改。

```markdown
## 缓存策略

```javascript
self.addEventListener('fetch', event => {
  event.respondWith(
    caches.match(event.request).then(function(response) {
      return response || fetch(event.request);
    })
  );
});
```

你可以从[仓库](https://github.com/carlosrojaso/appress-book-pwa)（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）获取，使用以下命令：

```
$git checkout v1.0.9
```

### `cacheOnly`

`cacheOnly` 模式使用缓存存储文件响应所有请求。如果找不到文件，则失败（图 4-6）。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig6_HTML.jpg](img/483082_1_En_4_Fig6_HTML.jpg)

图 4-6 `cacheOnly` 策略流程

其实现如下：

*sw.js*

*   *用例*：当你只想访问静态文件时，例如一本可以离线阅读的书。内容基本上始终相同。

```javascript
self.addEventListener('fetch', event => {
  event.respondWith(caches.match(event.request));
});
```

你可以从[仓库](https://github.com/carlosrojaso/appress-book-pwa)（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）获取，使用以下命令：

```
$git checkout v1.0.10
```

### `networkFirst`

`networkFirst` 模式使用网络内容响应所有请求。如果失败，则尝试从缓存存储获取内容（图 4-7）。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig7_HTML.jpg](img/483082_1_En_4_Fig7_HTML.jpg)

图 4-7 `networkFirst` 策略流程

其实现应如下所示：

*sw.js*

*   *用例*：当内容频繁更新时，例如一个可以离线阅读的博客。内容时刻在变化，用户希望阅读最新内容。但如果用户处于离线状态，你至少可以显示最后存储的内容。

```javascript
self.addEventListener('fetch', event => {
  event.respondWith(
    fetch(event.request).catch(function() {
      return caches.match(event.request);
    })
  );
});
```

你可以从[仓库](https://github.com/carlosrojaso/appress-book-pwa)（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）获取，使用以下命令：

```
$git checkout v1.0.11
```

### `stale-while-revalidate`

`stale-while-revalidate` 模式使用缓存存储中的缓存内容（如果有）响应所有请求；但同时，它会从网络获取更新以供下次使用（图 4-8）。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig8_HTML.jpg](img/483082_1_En_4_Fig8_HTML.jpg)

图 4-8 `stale-while-revalidate` 策略流程

*sw.js*

*   *用例*：当内容频繁更新但最新版本不关键时，例如新闻推送应用。内容经常变化，但你可以下次访问时显示更新内容，而不会给用户带来糟糕的体验。

```javascript
self.addEventListener('fetch', (event) => {
  event.respondWith(
    caches.open(currentCache)
    .then(function(cache) {
      return cache.match(event.request)
      .then(function(response) {
        var fetchPromise = fetch(event.request)
        .then(function(networkResponse) {
          cache.put(event.request, networkResponse.clone());
          return networkResponse;
        })
        return response || fetchPromise;
      })
    })
  );
});
```

你可以从[仓库](https://github.com/carlosrojaso/appress-book-pwa)（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）获取，使用以下命令：

```
$git checkout v1.0.12
```

## 更新我们的应用

至此，我们已经了解了清单、Service Worker 和缓存策略。现在，我们可以通过一个使用 Vue CLI 安装的包来简化我们的工作：

```
$vue add @vue/pwa
```

通过这个包，我们添加了 `Workbox` 和官方插件。当你运行该命令时，你会看到类似图 4-9 所示的内容。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig9_HTML.png](img/483082_1_En_4_Fig9_HTML.png)

图 4-9 安装 `@vue/cli-plugin-pwa`

重要的是，现在我们运行

```
$npm run build
```

之后，我们会在 `dist/` 文件夹中看到新的 `Service Worker`。由于之前的更改，我们需要在 `icons` 和 `manifest` 文件中保留我们的更改。

现在运行我们的应用：

```
$serve -s build
```

图 4-10 显示了控制台。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig10_HTML.jpg](img/483082_1_En_4_Fig10_HTML.jpg)

图 4-10 在 VueNoteApp 中使用 `@vue/cli-plugin-pwa`

如果我们查看缓存存储，我们的文件就在那里（图 4-11）。

![../images/483082_1_En_4_Chapter/483082_1_En_4_Fig11_HTML.jpg](img/483082_1_En_4_Fig11_HTML.jpg)

图 4-11 在 VueNoteApp 中使用 `@vue/cli-plugin-pwa` 的缓存存储

你可以从[仓库](https://github.com/carlosrojaso/appress-book-pwa)（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）获取，使用以下命令：

```
$git checkout v1.0.13
```

## 总结

通过 Service Worker，我们可以在 Web 应用中保存资源并添加离线支持。我们研究了一些模式和最佳实践，帮助我们为用户提供更好的体验。我们还研究了 Service Worker 生命周期的事件，以确定何时有效且高效地使用存储能力。
```