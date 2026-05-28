# 7. 后台同步

在某些场景下，用户期望应用在断网时能自动响应。如果他们在离线状态下对应用进行了操作，系统应在连接恢复时自动恢复状态。在这种情况下，后台同步对我们非常有用。

试想一下一个聊天应用。作为用户，我希望在空闲时能看到朋友发来的消息，有时间回复每一条，关闭应用，然后继续我的生活。然而，如果我在一个网络不稳定或没有网络的地方呢？我可能无法回复消息，因为如果尝试回复，可能会显示空白页、加载器或错误消息（如果使用的是常规 Web 应用）。但是，通过在我们的 PWA 中使用后台同步，用户可以回复消息，并在设备恢复连接时由应用自动处理。

## 使用后台同步

后台同步结合 Service Worker，为我们构建 PWA 提供了巨大能力。使用后台同步相对简单。我们只需使用 `SyncManager` 注册事件，然后响应同步事件即可：

```
navigator.serviceWorker.ready
.then(function(registration){
    registration.sync.register('my-event-sync');
});
```

注册事件后，我们可以在 Service Worker 的 `sync` 事件中使用它：

```
self.addEventListener("sync",
    function(event) {
        if (event.tag === "my-event-sync") {
            // The logic of our event goes here.
        }
    }
);
```

### SyncManager

`SyncManager` 是用于处理和注册同步事件的 Service Worker API（图 7-1）。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig1_HTML.jpg](img/483082_1_En_7_Fig1_HTML.jpg)

**图 7-1** `SyncManager` 工作流程

同步事件在以下情况下触发：

* 注册了同步事件
* 用户从离线状态切换为在线状态
* 每隔几分钟，如果存在尚未成功完成的注册

要使用 `SyncManager`，我们需要用到三个东西：`event` 标签、`getTags()` 方法和 `lastChance()` 方法。

### 事件标签

`event` 标签允许我们在 `SyncManager` 中注册事件。这些事件是唯一的，如果重复注册，`SyncManager` 会忽略它们。

```
self.addEventListener('sync', function(event) {
    const tag = event.tag
});
```

## 获取事件列表

我们可以使用 `getTags()` 方法获取 `SyncManager` 中所有已注册的事件，该方法返回一个 promise：

```
navigator.serviceWorker.ready.then(
    (registration) => {
        registration.sync.getTags().then((tag)=> console.log(tag));
    }
);
```

## 获取事件的最后一次机会

在某些情况下，`SyncManager` 会决定丢弃一个多次失败的事件。但发生这种情况时，`SyncManager` 允许你使用 `lastChance()` 方法对该事件做出响应：

```
self.addEventListener('sync', function(event) {
    console.log('I am in sync', event.tag);
    if(event.lastChance) {
        // 执行某些操作；这是最后一次机会。
    }
});
```

正如你所见，后台同步非常易于使用，它为我们的用户带来积极的体验开启了无限可能。此外，我们还可以将其与 IndexedDB 结合使用，使我们的应用更加可靠。继续沿用我在本章开头提到的聊天应用示例，我们可以这样做：

*index.html*

```
Background Sync

Background Sync Demo
Open Chrome Dev Tools
Send Message

if ('serviceWorker' in navigator) {
    // 在站点根目录注册一个 service worker，使用更严格的作用域。
    navigator.serviceWorker.register('/sw.js', {scope: './'}).then(
        (registration) => {
            console.log('Service worker registration succeeded:', registration);
        },
        (error) => {
            console.log('Service worker registration failed:', error);
        }
    );
} else {
    console.log('Service workers are not supported.');
}
```

接下来，我们模拟一个聊天应用。通过将消息保存在 IndexedDB 的队列中，我们增加了可靠性，然后将一些消息发送到一个假的 API（更多信息请参见 [`https://jsonplaceholder.typicode.com/guide.html`](https://jsonplaceholder.typicode.com/guide.html)）。当响应成功时，我们从队列中删除这些消息；否则，我们会稍后使用后台同步重新尝试发送（图 7-2）。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig2_HTML.jpg](img/483082_1_En_7_Fig2_HTML.jpg)

**图 7-2** 聊天应用工作流程

我们需要一个基本的 IndexedDB 实现来处理队列逻辑。

*indexedDB.js*

## IndexedDB 操作

```javascript
var DB_VERSION = 1;
var DB_NAME = "messages";
var db;
var connection;
function openDatabase(){
return new Promise(
(resolve, reject) => {
connection = self.indexedDB.open(DB_NAME, DB_VERSION);
connection.onupgradeneeded = (upgradeDb) => {
var db = upgradeDb.target.result;
if (!db.objectStoreNames.contains('message-queue')) {
db.createObjectStore('message-queue', {keyPath: 'title'});
}
};
connection.onsuccess = (event) => {
// 打开成功后的处理。
db = event.target.result;
resolve(db);
};
connection.onerror = (event) => {
// 处理打开数据库的错误。
reject(event.target.errorCode);
};
}
);
}
function writingObjectStore(data) {
// 可以是只读或读写模式。
var transaction = db.transaction(['message-queue'], 'readwrite');
// 将数据添加到 objectStore。
let objectStore = transaction.objectStore("message-queue");
let request = objectStore.add(data);
request.onerror = (e) => {
};
request.onsuccess = (e) => {
console.log('Item added to indexedDB');
};
}
function getAllMessagesFromQueue() {
return new Promise(
(resolve, reject) => {
let transaction = db.transaction(["message-queue"], "readonly");
// 将数据添加到 objectStore。
let objectStore = transaction.objectStore('message-queue') ;
let request = objectStore.getAll();
request.onsuccess = () => {
resolve(request.result);
};
request.onerror = () => {
reject(request.error);
}
}
);
}
function deleteMessageFromQueue(item) {
console.log('deleteMessageFromQueue()');
return new Promise(
(resolve, reject) => {
// 删除一条记录。
let request = db.transaction(["message-queue"], "readwrite")
.objectStore("message-queue")
.delete(item.title);
request.onsuccess = () => {
// 成功删除。
console.log('message deleted', item);
resolve(request.result);
};
request.onerror = () => {
// 成功删除。
reject(request.error);
};
}
);
}
```

## Service Worker

接下来，我们将同步事件添加到 service worker 中。

`sw.js`

```javascript
importScripts("/indexedDB.js");
const url = 'https://jsonplaceholder.typicode.com';
self.addEventListener('install', function(event) {
// 执行安装步骤。
});
self.addEventListener('sync', function(event) {
console.log('I am in sync', event.tag);
if(event.tag === 'message-queue') {
event.waitUntil(syncMessages());
}
});
function syncMessages() {
console.log('syncMessages()');
openDatabase()
.then(() => {
getAllMessagesFromQueue()
.then((messages) => {
console.log('messages', messages);
solveMessages(messages);
});
})
.catch((e)=>{console.log(e)});
}
function solveMessages(messages) {
Promise.all(
messages.map(
(message) => {
console.log('a message', message);
fetch(`${url}/posts`,
{
method: 'post',
body: JSON.stringify({
title: message.title,
body: message.body,
userId: message.userId
}),
headers: {
"Content-type": "application/json; charset=UTF-8"
}
}
)
.then((response) => {
console.log('response>>>', response);
return deleteMessageFromQueue(message);
});
}
)
)
}
```

在上面的 service worker 代码中，请注意包含了 `importScripts()`（更多信息请访问 [`https://developer.mozilla.org/en-US/docs/Web/API/WorkerGlobalScope/importScripts`](https://developer.mozilla.org/en-US/docs/Web/API/WorkerGlobalScope/importScripts)）。通过它，我们可以在 service worker 的作用域内找到库和其他脚本——在本例中，是 `indexedDB.js` 脚本。我们通过 `syncMessages()` 函数分离代码，该函数获取队列中的所有消息，然后调用 `solveMessages()`，在其中使用 `fetch()` 向我们的 API 发起请求。如果此调用成功，我们将从队列中删除这些消息。

## 应用集成

最后，我们需要为应用添加功能。

`App.js`

```javascript
let button = document.getElementById('myButton');
const messagesToSend = [
{
title: 'new Message',
body: 'Hello there',
userId: 1
},
{
title: 'new Message 2',
body: 'Hello there again',
userId: 1
},
{
title: 'new Message 3',
body: 'Hello there again again',
userId: 1
},
{
title: 'new Message 4',
body: 'Hello there again 4 times',
userId: 1
}
];
button.addEventListener('click', function(){
messagesToSend.forEach(
(item) => {
sendMessage(item);
}
);
messageQueueSync();
});
// 后台同步机制函数
function sendMessage(message) {
let messageItem = {
title: message.title,
body: message.body,
userId: message.userId
};
openDatabase()
.then(() => {
writingObjectStore(messageItem);
})
.catch((e)=>{console.log(e)});
}
function messageQueueSync() {
navigator.serviceWorker.ready.then(
(registration) => {
registration.sync.register('message-queue');
}
);
}
```

在前面的代码中，我们模拟了发送四条消息并使用队列继续处理的过程（图 7-3）。

你可以通过以下命令从[代码仓库](https://github.com/carlosrojaso/appress-book-pwa)（`https://github.com/carlosrojaso/appress-book-pwa`）进入该状态：

```
$ git checkout backgroundSync-plain
$ serve -S indexedDB
```

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig3_HTML.jpg](img/483082_1_En_7_Fig3_HTML.jpg)

图 7-3 在线模拟聊天消息

现在，我们可以通过从 Service Workers 面板中选择“Offline”复选框来模拟离线聊天（图 7-4）。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig4_HTML.jpg](img/483082_1_En_7_Fig4_HTML.jpg)

图 7-4 离线模拟聊天消息

然后，我们恢复网络连接，如图 7-5 所示。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig5_HTML.jpg](img/483082_1_En_7_Fig5_HTML.jpg)

图 7-5 网络连接已恢复

在 VueNoteApp Workbox 中使用 Background Sync 可以让我们轻松地在 service worker 中实现后台同步。我们只需要修改 `src/service-worker.js` 文件并添加 `workbox.backgroundSync.Plugin()`（更多信息请访问 `https://developers.google.com/web/tools/workbox/modules/workbox-background-sync`）。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Figa_HTML.gif](img/483082_1_En_7_Figa_HTML.gif)

现在，让我们创建一个通知，当所有待处理的 `POST` 请求被解决时显示该通知，这由 `workbox.backgroundSync.Plugin()` 中的 `queueDidReplay` 回调处理。此外，我们需要使用 `NetworkOnly()` 方法，因为我们的 API 请求调用，并且我们使用 `workbox.routing.registerRoute(/\/*/, networkWithBackgroundSync, "POST");` 来捕获所有的 `POST` 调用。然后我们在 `Dashboard.vue` 中添加 `addtoApiNote()` 来模拟对 API 的调用。

*Dashboard.vue*

```

New Note

*indicates required field

Close
Save

import {fireApp} from'../firebase.js'
import Notes from './Notes.vue'
const db = fireApp.database().ref();
export default {
name: 'Dashboard',
components: {
Notes
},
data: () => ({
pages:[],
newTitle: ",
newContent: ",
index: 0,
dialog: false
}),
mounted() {
db.once('value', (notes) => {
notes.forEach((note) => {
this.pages.push({
title: note.child('title').val(),
content: note.child('content').val(),
ref: note.ref
})
})
})
},
methods: {
newNote () {
this.dialog = true;
},
saveNote () {
const newItem = {
title: this.newTitle,
content: this.newContent
};
this.pages.push(newItem);
this.index = this.pages.length - 1;
db.push(newItem);
this.addtoAPINote(newItem);
this.resetForm();
this.closeModal();
},
addtoAPINote(note) {
fetch('https://jsonplaceholder.typicode.com/posts',
{
method: 'POST',
body: JSON.stringify({
title: note.title,
body: note.body,
userId: 1
}),
headers: {
"Content-type": "application/json; charset=UTF-8"
}
}
).then(
(response) => {
// eslint-disable-next-line
console.log('fetch call:', response);
}
).catch(
() => {
// eslint-disable-next-line
console.log('Error sending to API...');
}
);
},
closeModal () {
this.dialog = false;
},
deleteNote (item) {
let noteRef = this.pages[item].ref;
if(noteRef) { noteRef.remove(); }
this.pages.splice( item, 1);
this.index = Math.max(this.index - 1, 0);
},
resetForm () {
this.newTitle = ";
this.newContent = ";
}
}
}

```

使用这种方法，当有人添加笔记时，应用程序会进行 API 调用（图 7-6）。你可以通过以下命令从[代码仓库](https://github.com/carlosrojaso/appress-book-pwa)（`https://github.com/carlosrojaso/appress-book-pwa`）进入该状态：

```
$ git checkout backgroundSync
$ npm run build
$ serve -S dist
```

接下来，我们需要进入 Chrome DevTools ➤ Application ➤ Background Sync 并激活记录 Background Sync（图 7-7）。

# 总结

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig7_HTML.jpg](img/483082_1_En_7_Fig7_HTML.jpg)

图 7-7 在 Chrome DevTools 中激活记录 Background Sync 活动

现在，我们需要关闭电脑网络（图 7-8）。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig8_HTML.jpg](img/483082_1_En_7_Fig8_HTML.jpg)

图 7-8 在 OS X 中关闭网络

现在尝试添加一条笔记（图 7-9）。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig9_HTML.jpg](img/483082_1_En_7_Fig9_HTML.jpg)

图 7-9 Background Sync 活动

图 7-10 显示 Background Sync 检测到 API 调用失败，并将其保存在 `IndexedDB` 中。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig10_HTML.jpg](img/483082_1_En_7_Fig10_HTML.jpg)

图 7-10 `IndexedDB` 队列

现在，让我们打开电脑网络（图 7-11）。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig11_HTML.jpg](img/483082_1_En_7_Fig11_HTML.jpg)

图 7-11 在 OS X 中开启网络

图 7-12 显示了通知和已清空的队列。

![../images/483082_1_En_7_Chapter/483082_1_En_7_Fig12_HTML.jpg](img/483082_1_En_7_Fig12_HTML.jpg)

图 7-12 已清空的队列

Background Sync 与 `service worker` 相结合，使我们能够构建 PWA。使用 Background Sync 相对简单。我们只需用 `SyncManager` 注册事件，并对同步事件做出反应。`SyncManager` 是负责处理和注册同步事件的 `service worker API`。