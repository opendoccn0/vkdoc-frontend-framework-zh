# 8. 推送通知

## 服务工作线程与推送通知

我认为服务工作线程开始在 Web 应用中使用的原因之一，是为了增加推送通知功能（图 8-1）。

![../images/483082_1_En_8_Chapter/483082_1_En_8_Fig1_HTML.jpg](img/483082_1_En_8_Fig1_HTML.jpg)
**图 8-1** 在网页和移动设备上允许推送通知

推送通知功能让我们即使在用户关闭应用后，也能与用户进行交互。这在移动领域很常见，但在 Web 领域，直到现在才得以轻松实现。

## 什么是推送通知？

想一下你手机上的聊天应用。当你使用该应用时，可以看到别人给你发消息时的通知。但是，当你没使用应用时会发生什么呢？尽管应用已关闭，但通知会“推送”给你，而你无需做任何操作，就能在通知中心看到它。

从技术上讲，推送通知本质上是一种交互，它包含 `Push API` 和 `Notification API`。

流程如下：

1.  你的应用需要获得用户许可才能发送通知。
2.  你的应用联系推送服务为用户创建新的订阅。
3.  消息服务返回一个包含相关信息的对象。
4.  你的应用将该信息发送到服务器进行存储，以备将来使用。
5.  服务器利用存储的信息向用户发送消息。
6.  服务工作线程监听这些消息。
7.  服务工作线程将消息通知给用户。

## Push API

`Push API` 让你的应用能够接收服务器发送的推送消息。如前所述，应用要接收推送消息，必须有一个活跃的服务工作线程。借助活跃的服务工作线程，我们可以使用 `PushManager.subscribe()` 允许用户订阅我们的服务通知。

一个通用的使用示例如下：

```javascript
navigator.serviceWorker.register(sw.js').then(
(serviceWorkerRegistration) => {
var options = {
userVisibleOnly: true,
applicationServerKey: applicationServerKey
};
serviceWorkerRegistration.pushManager.subscribe(options).then(
function(pushSubscription) {
console.log(pushSubscription.endpoint);
}
);
});
```

当使用 `applicationServerKey`（我们从后端或 Firebase Cloud Messaging 等服务获取的令牌）时，我们允许用户进行订阅。如果你想了解关于 `Push API` 的更多详细信息，请访问 [`www.w3.org/TR/push-api/`](https://www.w3.org/TR/push-api/)。

## Notifications API

`Notifications API` 允许应用在用户关闭应用后显示系统通知（图 8-2）。

![../images/483082_1_En_8_Chapter/483082_1_En_8_Fig2_HTML.jpg](img/483082_1_En_8_Fig2_HTML.jpg)
**图 8-2** 通知 API

## 请求权限

如果我们的应用具备发送推送通知的能力，我们首先要做的是向用户请求发送通知的权限。为了处理这种情况，我们创建以下函数：

```javascript
function showMe() {
if (!("Notification" in window)) {
console.log("Does not support notifications");
}
else if (Notification.permission === "granted") {
new Notification("Hello World!");
}
else if (Notification.permission !== 'denied') {
Notification.requestPermission(function (permission) {
if (permission === "granted") {
new Notification("Hello World!");
}
});
}
}
```

有了这个函数，我们就可以处理用户的权限操作了。

## 创建通知

我们可以使用 `Notification()` 构建器创建一个函数，该函数允许我们轻松生成通知，方式如下：

```javascript
function createNotification(theBody,theIcon,theTitle) {
var options = {
body: theBody,
icon: theIcon
}
var n = new Notification(theTitle,options);
setTimeout(n.close.bind(n), 5000);
}
```

该函数将参数传递给构建器，并生成一个新通知。如果你想了解所有属性，请访问 [`developer.mozilla.org/en-US/docs/Web/API/notification`](https://developer.mozilla.org/en-US/docs/Web/API/notification)。

## 在 VueNoteApp 中使用推送通知

既然我们已经了解了推送通知的主要 API 和流程，接下来我们将此功能添加到我们的应用中。

### 配置应用

在我们的 Firebase 项目中，选择项目设置（图 8-3）。

![../images/483082_1_En_8_Chapter/483082_1_En_8_Fig3_HTML.jpg](img/483082_1_En_8_Fig3_HTML.jpg)
**图 8-3** Firebase 项目设置

在项目设置中，选择 Cloud Messaging（图 8-4）。记下服务器密钥和发送者 ID，以便后续使用。

![../images/483082_1_En_8_Chapter/483082_1_En_8_Fig4_HTML.jpg](img/483082_1_En_8_Fig4_HTML.jpg)
**图 8-4** Firebase Cloud Messaging

接下来，我们需要将 `gcm_sender_id`（即 "103953800507"）添加到所有使用 Firebase 服务的应用中。我们将此属性添加到 `manifest.json` 文件中：

```json
"gcm_sender_id": "103953800507"
```

好了。现在我们已经准备好开始在 VueNoteApp 中使用 Cloud Messaging 了。

### 添加推送通知

让我们向 `firebase.js` 添加一些值：

```javascript
import firebase from 'firebase/app';
import 'firebase/database';
import 'firebase/messaging';
```

首先，我们将 `firebase/messaging` 导入到应用中，然后在 `Dashboard.vue` 中添加一些代码。接下来，我们需要添加一个常量：

```javascript
const messaging = fireApp.messaging();
```

以及一些额外的数据：

```javascript
data: () => ({
pages:[],
newTitle: ",
newContent: ",
index: 0,
dialog: false,
showAlert: false,
alertContent: 'demo'
}),
```

我们需要 `showAlert` 和 `alertContent` 属性来处理通知发送到我们的 PWA 时的情况。

然后，我们在 `Dashboard.vue` 中使用 `retrieveMessaging()` 来获取权限和用于识别我们设备的令牌。

# Vue 应用集成 Firebase 消息推送

## 获取权限与令牌

```javascript
retrieveMessaging () {
  // 获取 Firebase Messaging 对象。
  messaging.requestPermission()
  .then(() => {
    //通知权限已授予。
    messaging.getToken()
    .then((currentToken) => {
      if (currentToken) {
        console.log("token:" + currentToken );
      } else {
        // 显示权限请求。
        console.log('No Instance ID token available. Request permission to generate one.');
      }
    })
    .catch((err) => {
      console.log('An error occurred while retrieving token. ', err);
    });
    this.onMessage();
  })
  .catch(function(err) {
    console.log('Unable to get permission to notify.', err);
  });
}
```

我们稍后会用到这个令牌。我们还需要使用 `onMessage()` 方法来显示我们的通知：

```javascript
onMessage() {
  messaging.onMessage((payload) => {
    console.log("Message received. ", payload);
    this.showAlert = true;
    this.alertContent = payload.notification.body;
  });
}
```

在这里，我们在应用中显示通知和文本。我们还需要在模板中使用 `v-alert` 组件。你可以在 `vuetifyjs.com/es-MX/components/alerts` 找到更多信息。

```html
{{alertContent}}
```

然后，我们在 `mounted()` 生命周期钩子中添加 `retrieveMessaging()`：

```javascript
mounted() {
  db.once('value', (notes) => {
    notes.forEach((note) => {
      this.pages.push({
        title: note.child('title').val(),
        content: note.child('content').val(),
        ref: note.ref
      })
    })
  });
  this.retrieveMessaging();
},
```

## 配置服务工作线程

接下来我们需要做的是创建一个在后台处理消息的服务工作线程。为此，我们需要在 `index.html` 同级目录下创建一个 `firebase-messaging-sw.js` 文件（如果你打算使用 Firebase 库，则使用此文件名）。在 `index.html` 中，我们实现推送通知处理。为此，我们需要修改一些文件。

`vue.config.js`：

```javascript
module.exports = {
  pwa: {
    // 配置 Workbox 插件。
    workboxPluginMode: 'InjectManifest',
    workboxOptions: {
      // 在 InjectManifest 模式下需要 swSrc。
      swSrc: 'src/firebase-messaging-sw.js',
    }
  }
}
```

在 `src/registerServiceWorker.js` 中：

```javascript
/* eslint-disable no-console */
import { register } from 'register-service-worker'
if (process.env.NODE_ENV === 'production') {
  register(`${process.env.BASE_URL}firebase-messaging-sw.js`, {
    ready () {
      /* console.log(
        'App is being served from cache by a service worker.\n' +
        'For more details, visit https://goo.gl/AFskqB'
      ); */
    },
    registered () {
      // console.log('Service worker has been registered.')
    },
    cached () {
      // console.log('Content has been cached for offline use.')
    },
    updatefound () {
      // console.log('New content is downloading.')
    },
    updated () {
      // console.log('New content is available; please refresh.')
    },
    offline () {
      // console.log('No Internet connection found. App is running in offline mode.')
    },
    error (error) {
      console.error('Error during service worker registration:', error)
    }
  })
}
```

现在我们需要创建一个新的 `firebase-messaging-sw.js` 文件：

```javascript
self.__precacheManifest = [].concat(self.__precacheManifest || []);
workbox.precaching.suppressWarnings();
workbox.precaching.precacheAndRoute(self.__precacheManifest, {});
importScripts('https://www.gstatic.com/firebasejs/5.5.6/firebase-app.js');
importScripts('https://www.gstatic.com/firebasejs/5.5.6/firebase-messaging.js');
firebase.initializeApp({
  'messagingSenderId': '217988350403'
});
const messaging = firebase.messaging();
messaging.setBackgroundMessageHandler(function(payload) {
  console.log('[firebase-messaging-sw.js] Received background message ', payload);
  // Customize notification here.
  var notificationTitle = 'Background Message Title';
  var notificationOptions = {
    body: 'Background Message body.',
    icon: '/icons/icon-128x128.png'
  };
  return self.registration.showNotification(notificationTitle,
    notificationOptions);
});
```

通过这段代码，我们为应用添加了 Workbox 离线功能和 Firebase 消息后台功能。此外，请注意我们在 `firebase.initializeApp()` 方法中使用了 `senderId`。

## 运行应用

好了。现在我们需要运行：

```bash
$npm run build
$serve -s dist
```

访问 `http://localhost:5000`。你应该会看到类似于图 8-5 所示的内容。

![../images/483082_1_En_8_Chapter/483082_1_En_8_Fig5_HTML.jpg](img/483082_1_En_8_Fig5_HTML.jpg)

图 8-5 在 VueNoteApp 中请求权限

当我们允许通知后，该设备的用户令牌就会显示出来（图 8-6）。

![../images/483082_1_En_8_Chapter/483082_1_En_8_Fig6_HTML.jpg](img/483082_1_En_8_Fig6_HTML.jpg)

图 8-6 设备 ID 令牌

这里的关键是我们需要一个服务器来发送推送通知，但我们也可以用 curl 脚本模拟。为了测试信息是否从终端发送（在我的例子中，我使用的是 Mac），你可以用以下命令模拟一条消息：

```markdown
我们只需将 `XXXXX` 替换为在 Firebase 项目设置的 Cloud Messaging 选项卡中找到的服务器配置密钥。同样，必须将 `YYYYYY` 替换为用户令牌。我们从页面的 `console.log` 中获取用户令牌。现在，每次执行脚本时，我们都会向该客户端发送一条推送通知（图 8-7）。

![../images/483082_1_En_8_Chapter/483082_1_En_8_Fig7_HTML.jpg](img/483082_1_En_8_Fig7_HTML.jpg)

图 8-7 在 VueNoteApp 中收到消息

图 8-8 显示了应用中的通知。

![../images/483082_1_En_8_Chapter/483082_1_En_8_Fig8_HTML.jpg](img/483082_1_En_8_Fig8_HTML.jpg)

图 8-8 在 VueNoteApp 中收到推送通知

将来，推送通知必须由后端服务器发送，但我们已经在处理推送服务协议和通知了。

你可以从仓库（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）中通过以下命令获取相关代码：

```
$git checkout PushNotifications
```

如果你使用的是 Mac，可以找到 `test.push.sh` 脚本，以便更轻松地模拟推送通知。更新你的服务器密钥和用户令牌信息后，运行：

```
$./test.push.sh
```

## 总结

拥有推送通知功能使我们可以与用户互动，即使他们已经关闭了我们的应用。在本章中，我们使用了多种方法来生成通知权限，并允许推送通知出现在我们的 PWA 中。
```