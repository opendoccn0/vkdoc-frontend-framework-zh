# 9. 发布

恭喜！现在我们的 Web 应用有了应用图标、清单和服务工作者，这意味着我们的 PWA 可以被安装、支持离线工作，并且支持推送通知。现在我们需要将应用分享给全世界。为此，我们需要将其部署到支持 SSL 的 Web 服务器上（这是 PWA 的要求）。幸运的是，`Firebase Hosting` 可以帮助我们实现这一点。在本章中，得益于 `Firebase` 认证的强大功能，我们将添加一个基本的认证系统，允许用户拥有自己的账户。

## 添加 Firebase 认证

`Firebase` 通过其软件开发工具包为我们提供了一种为 JS 应用添加认证的简便方法。我们需要选择应用中支持的登录提供商。我们可以选择最流行的 `Facebook` 和 `Google`，直到与我们的自定义认证系统集成。为了简单起见，我们使用电子邮件地址和密码进行登录。

首先，我们进入 `Firebase` Web 控制台并选择“Authentication”（图 9-1）。

![../images/483082_1_En_9_Chapter/483082_1_En_9_Fig1_HTML.jpg](img/483082_1_En_9_Fig1_HTML.jpg)

图 9-1 `Firebase` Web 控制台中的 `Firebase` 认证

在“Authentication”中，我们选择“登录方法”（图 9-2）。

![../images/483082_1_En_9_Chapter/483082_1_En_9_Fig2_HTML.jpg](img/483082_1_En_9_Fig2_HTML.jpg)

图 9-2 登录方法

接下来，我们启用电子邮件/密码选项（图 9-3）。

![../images/483082_1_En_9_Chapter/483082_1_En_9_Fig3_HTML.jpg](img/483082_1_En_9_Fig3_HTML.jpg)

图 9-3 在 `Firebase` Web 控制台中启用电子邮件/密码认证

好了。Web 控制台这边就完成了。回到我们的代码。我们需要一个新的组件，其中包含一个表单，我们可以在其中输入电子邮件地址和密码，并生成认证过程。创建新文件 `components/Login.vue`。

### Login.vue

```html
<template>
  <div class="flex-container">
    <div class="row">
      <div class="flex-item">
        <h1>{{actionText}}</h1>
        <form @submit.prevent="submitAction">
          <input v-model="email" type="email" placeholder="Email">
          <input v-model="password" type="password" placeholder="Password">
          <button type="submit">{{actionButton}}</button>
        </form>
        <p>
          <a href="#" @click.prevent="goToRegister">注册</a>
          <a href="#" @click.prevent="goToLogin">登录</a>
        </p>
      </div>
    </div>
  </div>
</template>
```

```javascript
import { validationMixin } from 'vuelidate';
import { required, email } from 'vuelidate/lib/validators';
import { fireApp } from '../firebase';
const auth = fireApp.auth();
export default {
name: 'Login',
mixins: [validationMixin],
validations: {
email: { required, email },
},
data: () => ({
actionText: 'Login',
actionButton: 'Send',
email: "",
user: null,
show1: false,
password: 'Password',
rules: {
required: value => !!value || 'Required.',
min: v => v.length >= 8 || 'Min 8 characters',
emailMatch: () => ('The email and password you entered don\'t match')
}
}),
mounted () {
this.isUserLoggedIn()
.then(()=> {
this.goToDashboard();
this.$root.$emit('USER_LOGGED',true);
})
.catch(()=> {})
;
},
computed: {
emailErrors () {
const errors = []
if (!this.$v.email.$dirty) return errors
!this.$v.email.email && errors.push('Must be valid e-mail')
!this.$v.email.required && errors.push('E-mail is required')
return errors
}
},
methods: {
submit () {
this.$v.$touch()
},
isUserLoggedIn () {
return new Promise(
(resolve, reject) => {
auth.onAuthStateChanged(function(user) {
if (user) {
this.user = user;
resolve(user);
}
else {
reject(user);
}
})
}
)
;
},
clear () {
this.$v.$reset()
this.name = ""
this.email = ""
},
goToLogin () {
this.actionText= 'Login';
this.actionButton= 'Send';
},
goToRegister () {
this.actionText= 'Register';
this.actionButton= 'Register';
},
goToDashboard () {
this.$router.push('/dashboard');
},
signInUser (email, password) {
auth.signInWithEmailAndPassword(email,password)
.then(
() => {
this.goToDashboard();
}
)
.catch(
// eslint-disable-next-line
(error) => {console.log('Something happened.', error)}
);
},
signUpUser (email, password) {
auth.createUserWithEmailAndPassword(email,password)
.then(
// eslint-disable-next-line
(user) => {console.log('User registered.', user)}
)
.catch(
// eslint-disable-next-line
(error) => {console.log('Something happened.', error)}
);
},
submitAction () {
switch(this.actionText) {
case 'Login':
this.signInUser (this.email, this.password);
break;
case 'Register':
this.signUpUser (this.email, this.password);
break;
}
}
}
}
```

```css
html, body {
height: 100%;
}
body {
margin: 0;
}
.flex-container {
height: 100%;
padding: 0;
margin: 0;
display: -webkit-box;
display: -moz-box;
display: -ms-flexbox;
display: -webkit-flex;
display: flex;
align-items: center;
justify-content: center;
}
.row {
width: 95%;
}
.flex-item {
width: 90%;
margin: 5%;
text-align: center;
}
```

通过这段代码，我们利用 [`vuelidate`](https://github.com/vuelidate/vuelidate) 创建了一个带有验证功能的表单。更多信息请访问 [`https://github.com/vuelidate/vuelidate`](https://github.com/vuelidate/vuelidate)。我们通过运行以下命令来安装这个依赖：

```
$ npm install vuelidate --save
```

然后我们使用 `submitAction()` 方法来根据 `actionText` 属性执行 `signInUser()` 或 `signUpUser()` 方法。这是因为我们使用同一个组件来进行用户认证和注册，而 `actionText` 是一个标志，用于用户在应用中想要注册或登录时进行区分。通过这些方法，我们使用了 Firebase JS 软件开发工具包中的 `createUserWithEmailAndPassword()` 和 `signInWithEmailAndPassword()` 方法，这使得 Firebase 能够为我们处理这些复杂操作。更多信息请访问 [`https://firebase.google.com/docs/reference/js/firebase.auth.Auth.html#createuserwithemailandpassword`](https://firebase.google.com/docs/reference/js/firebase.auth.Auth.html%2523createuserwithemailandpassword) 和 [`https://firebase.google.com/docs/reference/js/firebase.auth.Auth.html#signinwithemailandpassword`](https://firebase.google.com/docs/reference/js/firebase.auth.Auth.html%2523signinwithemailandpassword)。

我们还需要注意的另一件事是，如果用户已经登录了应用，他们就不需要再次输入用户名和密码。为此，我们使用了 `isUserLoggedIn()` 方法，该方法在用户已登录时返回一个 promise。如果用户已登录，我们会跳转到仪表盘，并触发一个事件通知应用中的头部组件用户已登录，然后显示退出选项：

```
this.$root.$emit('USER_LOGGED',true);
```

`this.$root` 是一种将根引用作为组件间信息共享机制的方式。对于这样简单的值，这种选择是合理的。然而，如果信息共享比较复杂，Vue.js 提供了更复杂的方法：

```
https://vuejs.org/v2/guide/mixins.html
```

接下来，我们修改 `routes.js` 来添加这个新组件。

## routes.js

```
import Dashboard from './components/Dashboard.vue'
import Login from './components/Login.vue'
const lazyAbout = () => import('./components/About.vue')
export const routes = [
{path: ", component: Login},
{path: '/login', component: Login},
{path: '/dashboard', component: Dashboard},
{path: '/about', component: lazyAbout}
];
```

图 9-4 显示了结果。

![../images/483082_1_En_9_Chapter/483082_1_En_9_Fig4_HTML.jpg](img/483082_1_En_9_Fig4_HTML.jpg)

**图 9-4** 登录组件

现在我们需要在 `App.vue` 中添加退出链接。

## App.vue

```
<template>
  <div id="app">
    <nav>
      <router-link to="/">VueNoteApp</router-link>
      <router-link to="/about">关于</router-link>
      <a v-if="logged" @click="loggedOut">退出</a>
    </nav>
    <router-view/>
  </div>
</template>

<script>
import { fireApp } from './firebase';
const auth = fireApp.auth();
export default {
  name: 'app',
  data: () => ({
    logged: false,
  }),
  mounted() {
    this.$root.$on('USER_LOGGED', (payload)=>{ this.logged = payload });
  },
  methods: {
    loggedOut () {
      auth.signOut()
      .then(()=>{
        this.$router.push('/login');
        this.logged= false;
      })
      .catch((error)=> {
        // eslint-disable-next-line
        console.log('error', error)
      })
      ;
    },
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}
a, a:visited {
  text-decoration: none;
  color: white;
}
</style>
```

接下来，我们监听 `this.$root` 以查看用户是否已登录，然后显示退出链接（图 9-5）。

![../images/483082_1_En_9_Chapter/483082_1_En_9_Fig5_HTML.jpg](img/483082_1_En_9_Fig5_HTML.jpg)

**图 9-5** 用户已登录，显示退出链接

现在我们更新 `Dashboard.vue` 来处理认证，并使用用户的 ID 只获取属于该用户的笔记。

```
<template>
  <div>
    <h1>仪表盘</h1>
    <button @click="createNote">新建笔记</button>
    <p>*表示必填字段</p>
    <button @click="close">关闭</button>
    <button @click="save">保存</button>
  </div>
</template>
```

```markdown
# Dashboard 组件与 Firebase 部署

## 代码实现

```javascript
import {fireApp} from '../firebase.js'
import Notes from './Notes.vue'

const db = fireApp.database().ref();
const auth = fireApp.auth();

export default {
  name: 'Dashboard',
  components: {
    Notes
  },
  data: () => ({
    user: null,
    pages: [],
    newTitle: "",
    newContent: "",
    index: 0,
    dialog: false
  }),
  computed: {},
  mounted() {
    this.isUserLoggedIn()
      .then(
        (user) => {
          this.user = user;
          this.$root.$emit('USER_LOGGED', true);
          this.getUserNotes();
        }
      )
      .catch(
        () => {
          this.$router.push('/login');
        }
      );
  },
  methods: {
    newNote() {
      this.dialog = true;
    },
    saveNote() {
      const newItem = {
        title: this.newTitle,
        content: this.newContent,
        userId: this.user.uid
      };
      this.pages.push(newItem);
      this.index = this.pages.length - 1;
      db.push(newItem);
      this.resetForm();
      this.closeModal();
    },
    closeModal() {
      this.dialog = false;
    },
    getUserNotes() {
      db.orderByChild('userId').equalTo(this.user.uid).once("value")
        .then(
          (notes) => {
            notes.forEach((note) => {
              this.pages.push({
                title: note.child('title').val(),
                content: note.child('content').val(),
                ref: note.ref
              })
            })
          }
        )
        .catch(
          (error) => {
            // eslint-disable-next-line
            console.log('something wrong happened!', error);
          }
        );
    },
    deleteNote(item) {
      let noteRef = this.pages[item].ref;
      if (noteRef) { noteRef.remove(); }
      this.pages.splice(item, 1);
      this.index = Math.max(this.index - 1, 0);
    },
    resetForm() {
      this.newTitle = "";
      this.newContent = "";
    },
    isUserLoggedIn() {
      return new Promise(
        (resolve, reject) => {
          auth.onAuthStateChanged(function(user) {
            if (user) {
              resolve(user);
            } else {
              reject(user);
            }
          })
        }
      );
    }
  }
}
```

在上述代码中，我们使用 `getUserNotes()` 通过用户 ID `db.orderByChild('userId').equalTo(this.user.uid).once("value")` 来获取与某用户关联的笔记。

## 安全规则配置

现在我们需要返回 Firebase 网页控制台，并更新我们的安全规则（图 9-6）。

![Firebase 网页控制台数据库安全规则](img/483082_1_En_9_Fig6_HTML.jpg)

**图 9-6** Firebase 网页控制台数据库安全规则

现在只有已登录的会话才能读取和写入我们数据库中的数据。

你可以从 [repo](https://github.com/carlosrojaso/appress-book-pwa) (`https://github.com/carlosrojaso/appress-book-pwa`) 访问该内容，操作如下

```bash
$ git checkout v1.1.6
$ npm run build
$ serve -S dist
```

## 发送到 Firebase Hosting

接下来，我们需要使用我们的 Firebase 账户对 Firebase CLI 进行身份验证。为此，请运行

```bash
$ firebase login
```

成功验证后，我们使用 Firebase 工具将我们的应用与 Firebase 连接。

下一步是创建我们的生产环境构建包。请运行

```bash
$ npm run build
```

这将创建包含优化后 PWA 的 `dist/` 文件夹。现在我们需要运行 Firebase CLI 向导，将 VueNoteApp 与 Firebase 连接。运行以下命令，你应该会看到图 9-7 所示的内容：

![Firebase CLI 选择要配置的服务](img/483082_1_En_9_Fig7_HTML.jpg)

**图 9-7** Firebase CLI 选择要配置的服务

```bash
$ firebase init
```

选择 **Hosting**，你应该会看到图 9-8 显示的内容。

![Firebase CLI 选择 Firebase 项目](img/483082_1_En_9_Fig8_HTML.jpg)

**图 9-8** Firebase CLI 选择 Firebase 项目

选择你在 `https://firebase.google.com/` 创建的项目——在我的例子中是 `appress-book-pwa`，如图 9-9 所示。

![Firebase CLI 选择 Firebase 项目和公共目录](img/483082_1_En_9_Fig9_HTML.jpg)

**图 9-9** Firebase CLI 选择 Firebase 项目和公共目录

公共目录是 `dist/`。

现在我们已经准备好将应用发送到 Firebase Hosting（图 9-10）。为此，请运行

## Firebase CLI 部署与获取公共 URL

![Figure 9-10](img/483082_1_En_9_Fig10_HTML.jpg)

```bash
$ firebase deploy
```

最后，您将获得一个托管 URL，这就是您的 Web 网址。现在尝试通过 [`https://appress-book-pwa.firebaseapp.com`](https://appress-book-pwa.firebaseapp.com) 访问它。

## 结语

如果您读到了这里，我祝贺您！您现在能够在任何现有 Web 应用中实现 PWA 的基本功能。如果您有任何意见或反馈，请随时通过 `iam@carlosrojas.dev` 联系我。
```

此外，别忘了在“Can I Use”网站 ([`https://caniuse.com/#search=service%20worker`](https://caniuse.com/%2523search%253Dservice%2520worker)) 上检查浏览器中 Service Worker 的状态。

如果您在代码中发现问题，请随时在 [`https://github.com/carlosrojaso/appress-book-pwa/issues`](https://github.com/carlosrojaso/appress-book-pwa/issues) 创建 Issue。

最后，请确保从官方仓库更新代码：[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)。

下次见，继续编程！