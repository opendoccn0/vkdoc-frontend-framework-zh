# 5. 使用 Vue.js

Vue.js 是一个开源、渐进式的 JS 框架，用于构建旨在逐步采用的 UI。Vue.js 的核心库仅专注于视图层，易于上手并与其他库或现有项目集成。我们将看到如何利用其特性来构建快速、高性能且支持离线的 PWA。我们还将构建笔记应用，并理解 Vue.js 组件的关键概念。

## Vue.js 的主要特性是什么？

Vue.js 拥有构建 SPA 框架应具备的所有特性，但其中一些特性脱颖而出：

*   *虚拟 DOM*：虚拟 DOM 是原始 HTML DOM 的轻量级内存树表示，并且可以在不影响原始 DOM 的情况下进行更新。
*   *组件*：组件用于在 Vue.js 应用中创建可复用的自定义元素。
*   *模板*：Vue.js 提供了基于 HTML 的模板，将 DOM 与 Vue 实例数据绑定。
*   *路由*：页面间的导航通过 `vue-router` 实现。
*   *轻量级*：与其他框架相比，Vue.js 是一个轻量级库。

## 什么是组件？

组件是我们为其定义名称和行为的可复用元素。有关组件概念的概述，请参见图 5-1。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig1_HTML.jpg](img/483082_1_En_5_Fig1_HTML.jpg)

### 图 5-1

Web 应用中的组件

如图 5-1 所示，我们有六个处于不同层级的组件。组件 1 是组件 2 和 3 的父级，也是组件 4、5 和 6 的祖父级。我们可以根据这个关系构建一个层次树（图 5-2）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig2_HTML.jpg](img/483082_1_En_5_Fig2_HTML.jpg)

### 图 5-2

组件的层次结构

每个组件都可以是我们想要的任何东西：一个列表、一张图片、一个按钮、一段文本，或者我们定义的任何其他内容。

定义一个简单组件的基本方法是

```javascript
Vue.component('my-button', {
  data: function () {
    return {
      counter: 0
    }
  },
  template: 'Clicks {{ counter }}.'
})
```

我们可以将其作为一个新的 HTML 标签添加到应用中。

### 什么是组件中的生命周期钩子？

组件的创建和销毁过程被称为生命周期。有一些方法可用于在特定时刻运行函数。请考虑以下组件：

```javascript
export default {
  name: 'HelloWorld',
  created: function () {
    console.log('Component created.');
  },
  mounted: function() {
    fetch('https://randomuser.me/api/?results=1')
      .then(
        (response) => {
          return response.json();
        }
      )
      .then(
        (reponseObject) => {
          this.email = reponseObject.results[0].email;
        }
      );
    console.log('Component is mounted.');
  },
  props: {
    msg: String,
    email:String
  }
}
```

这里，我们添加了一个 `email` 属性；使用了 `created()` 和 `mounted()`。这些方法被称为*生命周期钩子*，我们利用它们在组件的特定时刻执行操作。例如，当组件挂载时，我们调用一个 API 并在此刻获取 `email`。

你可以通过 [仓库](https://github.com/carlosrojaso/appress-book-pwa) (`https://github.com/carlosrojaso/appress-book-pwa`) 访问，使用命令：

```bash
$git checkout lifecycles-chapter
```

生命周期钩子是任何严肃组件的关键部分（图 5-3）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig3_HTML.jpg](img/483082_1_En_5_Fig3_HTML.jpg)

### 图 5-3

组件生命周期钩子

#### `beforeCreate`

`beforeCreate` 钩子在组件初始化时运行。

```javascript
new Vue({
  beforeCreate: function () {
    console.log('Initialization is happening');
  }
})
```

#### `created`

`created` 钩子在组件初始化时运行。此时你可以访问响应式数据，并且事件是激活的。

```javascript
new Vue({
  created: function () {
    console.log('The Component is created');
  }
})
```

#### `beforeMount`

`beforeMount` 钩子在首次渲染之前、模板或渲染函数编译之后运行。

```javascript
new Vue({
  beforeMount: function () {
    console.log('The component is going to be Mounted');
  }
})
```

#### `mounted`

使用 `mounted` 钩子，你可以完全访问响应式组件、模板和渲染后的 DOM。

```javascript
new Vue({
  mounted: function () {
    console.log('The component is mounted');
  }
})
```

#### `beforeUpdate`

`beforeUpdate` 钩子在组件数据发生变化、更新周期开始后、DOM 被修补和重新渲染之前运行。

```javascript
new Vue({
  beforeUpdate: function () {
    console.log('The component is going to be updated');
  }
})
```

#### `updated`

`updated` 钩子在组件数据发生变化且 DOM 重新渲染后运行。

```javascript
new Vue({
  updated: function () {
    console.log('The component is updated');
  }
})
```

#### `beforeDestroy`

`beforeDestroy` 钩子在组件即将被销毁前触发。此时你的组件仍然完全存在且功能正常。

```javascript
new Vue({
  beforeDestroy: function () {
    console.log('The component is going to be destroyed');
  }
})
```

#### `destroyed`

`destroyed` 钩子在所有附加到该组件的内容都被销毁后触发。你可能会使用 `destroyed` 钩子来做最后的清理工作。

```javascript
new Vue({
  destroyed: function () {
    console.log('The component is destroyed');
  }
})
```

### 组件间通信

组件之间通常需要共享信息。对于基本场景（图 5-4），如果我们想向子组件传递数据，可以使用 `props` 或 `ref` 属性；如果想向父组件传递数据，可以使用事件发射器；如果想在子组件和父组件之间同步数据，可以使用双向数据绑定。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig4_HTML.jpg](img/483082_1_En_5_Fig4_HTML.jpg)

### 图 5-4

父组件与子组件通信

#### 什么是 Props？

Props 是你可以在组件上注册的自定义属性。当一个值被传递给 `prop` 属性时，它就成为了该组件实例的一个属性。基本结构如下：

```javascript
Vue.component('some-item', {
  props: ['somevalue'],
  template: '{{ somevalue }}'
})
```

现在你可以这样传递值。

#### 什么是 `ref` 属性？

`ref` 用于注册一个对元素或子组件的引用。该引用在父组件的 `$refs` 对象下注册。更多信息，请访问 [`https://vuejs.org/v2/api/#ref`](https://vuejs.org/v2/api/%2523ref)。基本结构是

```javascript
const input = this.$refs.email;
```

## 发射事件

如果你希望子组件与父组件通信，请使用 `$emit()`，这是传递信息或回调的推荐方法（图 5-5）。属性函数是另一种传递信息的方式，但这被认为是不良实践，此处不讨论。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig5_HTML.jpg](img/483082_1_En_5_Fig5_HTML.jpg)

### 图 5-5

子组件与父组件通信

在 `Vue` 中，我们有 `$emit()` 方法，用于向父组件发送数据。发射事件的基本结构是

```javascript
Vue.component('child-custom-component', {
  data: function () {
    return {
      customValue: 0
    }
  },
  methods: {
    giveValue: function () {
      this.$emit('give-value', this.customValue++)
    }
  },
  template: `
    <div>
      <button @click="giveValue">Click me for value</button>
    </div>
  `
})
```

## 使用双向数据绑定

维护组件间通信的一种简单方法是使用双向数据绑定。在这种情况下，`Vue.js` 为我们处理了组件间的通信（图 5-6）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig6_HTML.jpg](img/483082_1_En_5_Fig6_HTML.jpg)

### 图 5-6

组件双向通信

双向数据绑定意味着 `Vue.js` 为你同步数据属性和 `DOM`。数据属性的变化会更新 `DOM`，而 `DOM` 的变化也会更新数据属性；数据双向流动。使用双向数据绑定的基本结构是

```javascript
new Vue({
  el: '#app',
  data: {
    somevalue: 'I am a two-way data value.'
  }
});
```

## 什么是 Vue Router？

`Vue Router` 是为单页应用（SPA）设计的官方路由插件，旨在与 `Vue.js` 框架一起使用。路由器是在 `SPA` 中从一个视图跳转到另一个视图的方法。它的一些特性包括：

*   嵌套路由/视图映射
*   模块化、基于组件的路由器配置
*   路由参数、查询、通配符
*   细粒度的导航控制
*   `HTML5` 历史模式或哈希模式，在 `IE9` 中自动回退

在我们的 `Vue` 应用中集成 `Vue Router` 很简单。

1.  安装插件。

```bash
$npm install vue-router
```

2.  在 `main.js` 中添加 `VueRouter`。

```javascript
...
import VueRouter from 'vue-router'
...
Vue.use(VueRouter);
```

3.  在一个新的 `routes.js` 文件中创建路由。

```javascript
import HelloWorld from './components/HelloWorld.vue'
export const routes = [
  {path: '/', component: HelloWorld}
];
```

4.  创建一个 `VueRouter` 实例。

```javascript
const router = new VueRouter({routes});
```

5.  将 `VueRouter` 添加到 `Vue` 实例中。

```javascript
const app = new Vue({
  router
}).$mount('#app')
```

## 构建 VueNoteApp

在第 1 章中，我们开始开发 `VueNoteApp`（图 5-7）。在本节中，我们将使用 `Vue.js` 为基本笔记应用添加所需的功能。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig7_HTML.jpg](img/483082_1_En_5_Fig7_HTML.jpg)

图 5-7 `VueNoteApp` 设计

### 创建笔记

首先，我们需要创建一个按钮来添加新笔记，以及一个显示概览信息的视图。我们还需要在主视图中展示这些笔记。为此，我们需要两个额外的组件：`Notes.vue` 和 `About.vue`。需要创建的结构如下：

*App.vue*

```
components/Notes.vue
components/About.vue
```

接下来，我们需要修改 `Apps.vue` 并告知它在此处需要使用 `Notes` 组件。

*App.vue*

```html
<template>
  <div id="app">
    <img src="./assets/logo.png">
    <h1>VueNoteApp</h1>
    <Notes/>
  </div>
</template>

<script>
import Notes from './components/Notes.vue'
export default {
  name: 'app',
  components: {
    Notes
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
```

然后，我们必须创建一个新的 `components/Notes.vue` 文件，并编写组件所需的内容，如下所示：

*Notes.vue*

```html
<template>
  <div class="hello">
    <h1>{{ msg }}</h1>
  </div>
</template>

<script>
export default {
  name: 'Notes',
  props: {
    msg: String
  }
}
</script>

<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
</style>
```

现在，我们将使用一个数组（名为 `pages`）来存储笔记。此外，我们将在模板中使用 `v-for` 来遍历此数组，并将元素添加到 `DOM` 中。在 `Notes` 组件中，我们需要触发一个“添加”按钮，允许用户添加新笔记。

*Notes.vue*

```html
<template>
  <div>
    <ul>
      <li v-for="page in pages" :key="page.id">
        <h3>{{page.title}} tit</h3>
        <p>{{page.content}} cont</p>
      </li>
    </ul>
    <button @click="newNote">add</button>
  </div>
</template>

<script>
export default {
  name: 'Notes',
  props: ['pages'],
  methods: {
    newNote () {
      this.$emit('new-note')
    }
  }
}
</script>

<style scoped>
h3 {
  margin: 40px 0 0;
}
ul {
  list-style-type: none;
  padding: 0;
}
li {
  display: inline-block;
  margin: 0 10px;
}
a {
  color: #42b983;
}
</style>
```

现在，我们需要修改 `App.vue` 组件以将 `pages` 数组发送给 `Notes` 组件。然后，我们创建一个 `newNote` 函数来向此数组添加新元素。

*App.vue*

```html
<template>
  <div id="app">
    <img src="./assets/logo.png">
    <h1>VueNoteApp</h1>
    <Notes :pages="pages" @new-note="newNote"/>
    <router-view/>
    <router-link to="/about">About</router-link>
  </div>
</template>

<script>
import Notes from './components/Notes.vue'
export default {
  name: 'app',
  components: {
    Notes
  },
  data: () => ({
    pages:[],
    index:0
  }),
  methods:  {
    newNote () {
      this.pages.push({
        title: '',
        content: ''
      });
      console.log(this.pages);
    },
    saveNote () {
    },
    deleteNote () {
    }
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
```

此时，请运行 `$npm run serve` 并确保您看到类似图 5-8 所示的内容。

## VueNoteApp 笔记应用开发

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig8_HTML.jpg](img/483082_1_En_5_Fig8_HTML.jpg)

图 5-8 `VueNoteApp`创建笔记

您可以通过[仓库](https://github.com/carlosrojaso/appress-book-pwa)（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）访问该阶段，使用如下命令：

```
$git checkout v1.1.0
```

接下来，我们将使用`Vuetify`组件和`CSS`来优化应用样式。

*Notes.vue*

```
<template>
  <div>
    <div v-for="(page, index) in pages" :key="index">
      {{page.title}} tit + {{index}}
      <p>{{page.content}} tit</p>
    </div>
    <button @click="newNote">add</button>
  </div>
</template>

<script>
export default {
  name: 'Notes',
  props: ['pages'],
  methods: {
    newNote () {
      this.$emit('new-note')
    }
  }
}
</script>

<style>
a {
  color: #42b983;
}
</style>
```

*App.vue*

```
<template>
  <div id="app">
    <h1>VueNoteApp</h1>
    <p>About</p>
    <Notes :pages="pages" @new-note="newNote"/>
  </div>
</template>

<script>
import Notes from './components/Notes.vue'
export default {
  name: 'app',
  components: {
    Notes
  },
  data: () => ({
    pages:[],
    index:0
  }),
  methods:  {
    newNote () {
      this.pages.push({
        title: 'Title',
        content: 'Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus et elit id purus accumsan lacinia. Suspendisse nulla urna, facilisis ac tincidunt in, accumsan sit amet enim. Donec a ante dolor'
      });
    },
    saveNote () {
    },
    deleteNote () {
    }
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}
</style>
```

经过这些小改动，您现在应该会看到类似图 5-9 所示的内容。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig9_HTML.jpg](img/483082_1_En_5_Fig9_HTML.jpg)

图 5-9 优化样式

您可以通过[仓库](https://github.com/carlosrojaso/appress-book-pwa)（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）访问该阶段，使用如下命令：

```
$git checkout v1.1.1
```

### 添加表单

到目前为止，我们已提供了通过点击按钮添加笔记的功能，但现在我们需要允许用户输入自己的笔记。为此，我们需要添加一个表单。为了保持应用简单，我们将在`App.vue`组件中使用`v-dialog`——这是一个可以显示漂亮模态窗口的组件，我们可以在其中放置表单。此外，我们需要将表单中的数据与组件同步。为此，我们需要创建两个变量——`newTitle`和`newContent`——并在`App.vue`中使用`v-model`指令与表单进行双向数据绑定：

如您所见，我们添加了`v-model="newTitle"`和`v-model="newContent"`，并在组件数据中创建了同名的两个属性。

```
data: () => ({
  ...
  newTitle: '',
  newContent: '',
  ...
}),
```

通过添加`v-model`，`Vue.js`自动为我们更新数据和模板。所有代码整合如下：

*App.vue*

```
<template>
  <div id="app">
    <h1>VueNoteApp</h1>
    <p>About</p>
    <Notes :pages="pages" @new-note="newNote"/>
    <v-dialog v-model="dialog" persistent max-width="600px">
      <template v-slot:activator="{ on, attrs }">
        <v-btn color="primary" dark v-bind="attrs" v-on="on">New Note</v-btn>
      </template>
      <v-card>
        <v-card-title>
          <span class="headline">User Profile</span>
        </v-card-title>
        <v-card-text>
          <v-container>
            <v-row>
              <v-col cols="12">
                <v-text-field label="Title*" required v-model="newTitle"></v-text-field>
              </v-col>
              <v-col cols="12">
                <v-textarea label="Content*" required v-model="newContent"></v-textarea>
              </v-col>
            </v-row>
          </v-container>
          <small>*indicates required field</small>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn color="blue darken-1" text @click="dialog = false">Close</v-btn>
          <v-btn color="blue darken-1" text @click="saveNote">Save</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </div>
</template>

<script>
import Notes from './components/Notes.vue'
export default {
  name: 'app',
  components: {
    Notes
  },
  data: () => ({
    pages:[],
    newTitle: '',
    newContent: '',
    index:0,
    dialog: false
  }),
  methods:  {
    newNote () {
      this.dialog = true;
    },
    saveNote () {
      this.pages.push({
        title: this.newTitle,
        content: this.newContent
      });
      this.resetForm();
      this.closeModal();
    },
    closeModal () {
      this.dialog = false;
    },
    deleteNote () {
    },
    resetForm () {
      this.newTitle = '';
      this.newContent = '';
    }
  }
}
</script>

<style>
#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
}
</style>
```

*Notes.vue*

```
<template>
  <div>
    <div v-for="(page, index) in pages" :key="index">
      <h3>{{page.title}}</h3>
      <p>{{page.content}}</p>
    </div>
    <button @click="newNote">add</button>
  </div>
</template>

<script>
export default {
  name: 'Notes',
  props: ['pages'],
  methods: {
    newNote () {
      this.$emit('new-note');
    }
  }
}
</script>

<style>
.floatButton {
  margin: 10px;
}
</style>
```

现在，如果您运行我们的应用，您可以添加笔记，如图 5-10 所示。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig10_HTML.jpg](img/483082_1_En_5_Fig10_HTML.jpg)

图 5-10 添加新笔记的表单

您可以通过[仓库](https://github.com/carlosrojaso/appress-book-pwa)（[`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)）访问该阶段，使用如下命令：

```
$git checkout v1.1.2
```

### 删除笔记

现在，用户可以在我们的应用中添加笔记，但我们还需要赋予他们删除笔记的能力。为此，我们需要修改存储笔记的数组`pages`，删除用户选择删除的元素，并重新计算数组的大小。`JS`有两种方法可以帮助我们实现此功能：`splice()`和`Math.max()`。

`splice()`方法允许我们更改数组中的内容。我们使用`deleteNote(item)`方法传递要删除的项目的索引。我们使用`splice()`将其从数组中移除。

```
deleteNote (item) {
  this.pages.splice( item, 1);
  ...
}
```

当我们从数组中移除一个项目时，需要在保存`pages`数组大小时更新`this.index`数据。

[`Math.max()`](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Math/max) 方法允许我们获取数值之间的最大值。我们用它来避免在删除最后一个项目时出现错误。如果删除了最后一个项目，我们的索引值将变成 –1，这会导致应用出现意外行为。通过 `Math.max()`，我们可以将值赋为 0 来防止这种情况发生。

```
deleteNote (item) {
  ...
  this.index = Math.max(this.index - 1, 0);
}
```

### 挑战

为我们的应用添加一个操作按钮及配套功能，用于编辑笔记。

所有代码整合如下：

#### `App.vue`

```vue
VueNoteApp

关于

新建笔记

*表示必填字段

关闭

保存

import Notes from './components/Notes.vue'
export default {
name: 'app',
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
methods:  {
newNote () {
this.dialog = true;
},
saveNote () {
this.pages.push({
title: this.newTitle,
content: this.newContent
});
this.index = this.pages.length - 1;
this.resetForm();
this.closeModal();
},
closeModal () {
this.dialog = false;
},
deleteNote (item) {
this.pages.splice( item, 1);
this.index = Math.max(this.index - 1, 0);
},
resetForm () {
this.newTitle = ";
this.newContent = ";
}
}
}

#app {
font-family: 'Avenir', Helvetica, Arial, sans-serif;
-webkit-font-smoothing: antialiased;
-moz-osx-font-smoothing: grayscale;
color: #2c3e50;
}
```

#### `Notes.vue`

```vue
{{page.title}}
{{page.content}}

删除

添加

export default {
name: 'Notes',
props: ['pages'],
methods: {
newNote () {
this.$emit('new-note');
},
deleteNote (item) {
this.$emit('delete-note', item++);
}
}
}

.floatButton {
margin: 10px;
}
```

你可以通过以下命令从[仓库](https://github.com/carlosrojaso/appress-book-pwa) ([`https://github.com/carlosrojaso/appress-book-pwa`](https://github.com/carlosrojaso/appress-book-pwa)) 访问

```bash
$git checkout v1.1.3
```

查看图 5-11。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig11_HTML.jpg](img/483082_1_En_5_Fig11_HTML.jpg)

**图 5-11** 删除按钮

## 什么是 PRPL 架构模式？

PRPL 是谷歌开发的一种实验性 Web 应用架构，用于构建在不稳定网络连接下依然表现出色的网站和应用。

PRPL 代表：

*   *推送*（Push）初始 URL 路由的关键资源。

*   *渲染*（Render）初始路由。

*   *预缓存*（Precache）其余路由。

*   *懒加载*（Lazy-load）并按需创建其余资源。

此模式的主要目标是：

*   最短的交互时间

*   最高的缓存效率

*   易于开发和实施

对于大多数 Web 应用项目来说，要完全实现 PRPL 的所有要求还为时过早，因为现代 Web API 尚未在所有主流浏览器中得到支持。

要将 `PRPL` 模式应用于 PWA，必须满足以下条件：

*   主入口点

*   应用壳

*   应用中其余通过懒加载加载的片段

### 主入口点

主入口点负责快速加载壳及任何必要的 polyfill²。它还对其所有依赖项使用绝对路径。在 VueNoteApp 中，我们的主入口点是 `index.html`。

### 应用壳

应用壳负责路由，并包含最简的 HTML 和 CSS 代码，以便尽可能快地与用户交互。在 VueNoteApp 中，应用壳由 Workbox 生成，存在于 `precache-manifest.xxxxxx.js` 中，该名称是每次运行 `$npm run build` 时自动生成的。

### 通过懒加载加载的片段

当使用打包工具构建应用时，JS 打包文件可能会变得相当大，从而影响页面加载时间。更有效的方法是将每个路由的组件拆分成单独的代码块，然后仅在访问该路由时才加载它们。

我们需要在应用中让用户在点击“关于”链接时按需加载一个片段。为此，我们在 `About.vue` 中开发一个 `about` 视图，代码如下：

```javascript
const About = () => import('./About.vue')
```

然后我们将这个新路由添加到路由器中：

```javascript
export const routes = [
  {path: '""', component: HelloWorld},
  {path: '/about', component: About},
];
```

当我们创建 `routes.js` 文件时，我们会将此内容添加到应用程序中，并将懒加载和打包职责委托给 Vue CLI。`PRPL` 模式是一种旨在缓解用户在移动设备上浏览网页时体验不佳的设计范式。

## 添加路由器

通常在应用程序中，我们会在不同视图之间切换。为此，我们需要一个路由机制。Vue.js 有一个官方插件需要添加：

```bash
$ npm install vue-router
```

然后，我们按照“什么是 Vue 路由器？”一节中的步骤操作。

*main.js*

```javascript
import Vue from 'vue'
import App from './App.vue'
import Vuetify from 'vuetify'
import VueRouter from 'vue-router'
import { routes } from "./routes"
import 'vuetify/dist/vuetify.min.css'
import './registerServiceWorker'
Vue.config.productionTip = false
Vue.use(Vuetify)
Vue.use(VueRouter);
const myRouter = new VueRouter({
  routes: routes
});
new Vue({
  router: myRouter,
  render: h => h(App),
}).$mount('#app')
```

我们创建一个 `routes.js` 文件来处理要在应用程序中使用的路由。这里需要注意的重要一点是，如果你还记得 `PRPL` 模式，我们需要在应用程序中使用懒加载。在这里，你可以看到我们正在以懒加载的方式加载 `About.vue`：

*routes.js*

```javascript
import Dashboard from './components/Dashboard.vue'
const lazyAbout = () => import('./components/About.vue')
export const routes = [
  {path: '""', component: Dashboard},
  {path: '/dashboard', component: Dashboard},
  {path: '/about', component: lazyAbout}
];
```

所有代码整合在一起如下所示：

*App.vue*

```vue
VueNoteApp

About

export default {
  name: 'app'
}

#app {
  font-family: 'Avenir', Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  color: #2c3e50;
}
a {
  text-decoration: none;
}
```

*components/About.vue*

```vue
Building PWAs with VueJS.
repo: https://github.com/carlosrojaso/appress-book-pwa

export default {
  name: 'About'
}
```

*components/Dashboard.vue*

# VueNoteApp 与 Firebase 集成

## Vue 组件代码

```vue
New Note

*indicates required field

Close
Save

import Notes from './Notes.vue'
export default {
  name: 'Dashboard',
  components: {
    Notes
  },
  data: () => ({
    pages:[],
    newTitle: "",
    newContent: "",
    index: 0,
    dialog: false
  }),
  methods: {
    newNote () {
      this.dialog = true;
    },
    saveNote () {
      this.pages.push({
        title: this.newTitle,
        content: this.newContent
      });
      this.index = this.pages.length - 1;
      this.resetForm();
      this.closeModal();
    },
    closeModal () {
      this.dialog = false;
    },
    deleteNote (item) {
      this.pages.splice( item, 1);
      this.index = Math.max(this.index - 1, 0);
    },
    resetForm () {
      this.newTitle = "";
      this.newContent = "";
    }
  }
}
```

*components/Notes.vue*

```vue
{{page.title}}
{{page.content}}

Delete

add

export default {
  name: 'Notes',
  props: ['pages'],
  methods: {
    newNote () {
      this.$emit('new-note');
    },
    deleteNote (item) {
      this.$emit('delete-note', item++);
    }
  }
}

.floatButton {
  margin: 10px;
}
```

## 应用程序加载与路由

现在，当我们加载应用程序时，`Vue.js` 只加载主视图的资源，如图 5-12 所示。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig12_HTML.jpg](img/483082_1_En_5_Fig12_HTML.jpg)

**图 5-12** 带有路由器的 `VueNoteApp`

其他视图，例如 `about`，会等到用户导航到 `/about` 路由时才加载该资源（图 5-13）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig13_HTML.jpg](img/483082_1_En_5_Fig13_HTML.jpg)

**图 5-13** `VueNoteApp` `/about` 路由

如图 5-13 所示，我们现在有了一个额外的视图。你可以从[仓库](https://github.com/carlosrojaso/appress-book-pwa) (`https://github.com/carlosrojaso/appress-book-pwa`) 中使用以下命令跳转到该视图：

```bash
$ git checkout v1.1.4
```

## 添加 Firebase

此时，如果我们尝试重新加载应用程序，会发现所有笔记都丢失了。因此，我们需要一个外部存储系统来保存数据并在所有客户端之间同步数据。`Firebase Database` 是一个完美的解决方案，可以实时将数据同步到所有客户端，并且我们可以使用其 `JS` 软件开发工具包轻松保存数据。

首先，登录 `https://firebase.google.com/` 并使用你的 `Google` 账号登录（图 5-14）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig14_HTML.jpg](img/483082_1_En_5_Fig14_HTML.jpg)

**图 5-14** `Firebase` 网站

然后进入控制台（图 5-15）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig15_HTML.jpg](img/483082_1_En_5_Fig15_HTML.jpg)

**图 5-15** `Firebase` 控制台链接

我们创建一个新项目（如第 1 章所述），只需几分钟，我们就可以开始使用新项目（图 5-16）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig16_HTML.jpg](img/483082_1_En_5_Fig16_HTML.jpg)

**图 5-16** 创建新项目

当我们的项目在 `Firebase` 控制台中就绪后，我们必须提供允许我们连接应用程序和 `Firebase` 的信息。选择 **项目概览** > **项目设置**（图 5-17）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig17_HTML.jpg](img/483082_1_En_5_Fig17_HTML.jpg)

**图 5-17** `Firebase` 项目概览

选择 `Web` 应用按钮（图 5-18 中从左数第三个按钮）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig18_HTML.jpg](img/483082_1_En_5_Fig18_HTML.jpg)

**图 5-18** `Firebase` 项目设置视图

`Firebase` 启动一个设置向导（图 5-19）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig19_HTML.jpg](img/483082_1_En_5_Fig19_HTML.jpg)

**图 5-19** `Firebase` `Web` 应用向导

最后，我们会看到 `firebaseConfig`（图 5-20）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig20_HTML.jpg](img/483082_1_En_5_Fig20_HTML.jpg)

**图 5-20** `Firebase` 配置摘要

复制这些信息。在控制台中，我们需要做的最后一件事是创建一个新数据库，并开放安全规则，以便无需身份验证即可访问（我们这样做是为了保持应用程序的简单性）。

在 **项目概览** 中，选择 **数据库**（图 5-21）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig21_HTML.jpg](img/483082_1_En_5_Fig21_HTML.jpg)

**图 5-21** `Firebase` 数据库链接

然后选择 **创建实时数据库**（图 5-22）。

![../images/483082_1_En_5_Chapter/483082_1_En_5_Fig22_HTML.jpg](img/483082_1_En_5_Fig22_HTML.jpg)

**图 5-22** `Firebase` 安全规则

确保选中“以测试模式启动”。在此模式下，我们无需身份验证即可将数据写入数据库。这是开发过程中的一个便捷功能，但在生产环境中不安全。现在我们可以回到应用程序中。

在终端中，运行以下命令：

```bash
$ npm install firebase --save
```

然后，创建一个新文件 `firebase.js`，并粘贴来自 `Firebase` 项目的数据。

*firebase.js*

```markdown
## 总结

Vue.js 的核心库只关注视图层，易于上手并与其他库或现有项目集成。组件在其生命周期内会被创建和销毁，我们可以在特定时间点利用某些方法来运行函数。这些方法被称为*生命周期钩子*。生命周期钩子是任何重要组件中必不可少的一部分。

组件通常需要共享信息。为此，我们可以使用 `props`、`ref` 属性、事件发射器以及双向数据绑定。

Vue Router 是用于单页应用（SPA）的官方路由插件，专为 Vue.js 框架设计。路由是在 SPA 中从一个视图跳转到另一个视图的方式。

我们可以使用 Firebase 数据库来保持所有客户端之间的笔记同步。

## 脚注

6. IndexedDB

在开发过程中，有时我们想在应用离线时保存事务性信息。我们可以将其保存在缓存存储中，但在某些场景下（例如在 CRUD（创建、读取、更新、删除）操作中管理信息），这可能会非常复杂。为了解决这类问题，Web 浏览器中存在已久的技术——IndexedDB 应运而生。

### 什么是 IndexedDB？

IndexedDB 是一个事务性数据库系统，与浏览器中的其他选项不同，它非常适合存储大量数据，例如目录或需要快速信息搜索的其他类型数据。关于 IndexedDB，需要熟悉以下几个术语：

*   **对象存储（Object store）**：对象存储类似于传统关系型数据库中的表或关系。

*   **数据库（Database）**：数据库是存放所有对象存储的地方。你可以创建任意数量的数据库，但通常每个应用一个就足够了。

*   **事务（Transaction）**：IndexedDB 中的每个操作都通过事务进行。要执行任何操作，首先需要创建一个事务，然后监听完成事件。事务有助于维护完整性。如果其中一个操作失败，整个操作都会被取消。

IndexedDB 非常适合与 PWA 配合使用的一个特性是它是异步的。之前，它既有同步版本也有异步版本。同步 API 原本仅用于 Web Worker，但由于其必要性不明确，已从规范中移除了。有关异步 API 的更多信息，请参见 [`https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB`](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API/Using_IndexedDB)。

### 使用 IndexedDB

概括而言，在我们的应用中使用 IndexedDB 的流程如图 6-1 所示。
```

![`../images/483082_1_En_6_Chapter/483082_1_En_6_Fig1_HTML.png`](img/483082_1_En_6_Fig1_HTML.png)

图 6-1 IndexedDB 工作流程

### 打开数据库

使用 JS 打开 IndexedDB 的过程如下：

```javascript
var connection;
connection = window.indexedDB.open("notes", 1);
connection.onsuccess = (event) => {
  // 数据
  let dummyData = [];
  // 打开成功后的处理。
  db = event.target.result;
  writingObjectStore(dummyData);
  readingObjectStore();
};
connection.onerror = (event) => {
  // 处理打开数据库的错误。
  console.error('error:', event.target.errorCode);
};
```

### 在对象存储中启动读/写操作

使用 JS 从 IndexedDB 写入/读取的过程如下：

```javascript
function writingObjectStore(dummyData) {
  // 可以是 readonly 或 readwrite。
  var transaction = db.transaction(['notes'], 'readwrite');
  // 在 objectStore 中添加数据。
  let objectStore = transaction.objectStore("notes");
  dummyData.forEach(
    (note) => {
      let request = objectStore.add(note);
      request.onerror = (e) => {
        // 处理错误。
      };
      request.onsuccess = (e) => {
        console.log('Item added to indexedDB');
      };
    }
  );
}

function readingObjectStore() {
  let transaction = db.transaction(["notes"], "readonly");
  // 在 objectStore 中添加数据。
  let objectStore = transaction.objectStore('notes') ;
  let request = objectStore.getAll();
  request.onsuccess = () => {
    request.result.forEach((item) => console.log('Items by name:', item));
  };
}
```

### 从对象存储中删除

使用 JS 从 IndexedDB 删除的过程如下：

```javascript
function deletingFromTheObjectStore() {
  // 删除一条记录。
  let request = db.transaction(["notes"], "readwrite")
    .objectStore("notes")
    .delete("title 1");
  request.onsuccess = (event) => {
    // 成功删除。
    console.log('registry deleted');
  };
}
```

所有代码整合在一起如下所示：

```javascript
(function() {
var db;
var connection;
connection = window.indexedDB.open("notes", 1);
connection.onupgradeneeded = (upgradeDb) => {
var db = upgradeDb.target.result;
if (!db.objectStoreNames.contains('notes')) {
db.createObjectStore('notes', {keyPath: 'title'});
}
};
connection.onsuccess = (event) => {
// data
let dummyData = [
{
"title": "title 1",
"content": "PWA"
},
{
"title": "title 2",
"content": "Loren Ipsum"
}
];
// Opening successful process.
db = event.target.result;
writingObjectStore(dummyData);
readingObjectStore();
};
connection.onerror = (event) => {
// We handle the opening DB error.
console.error('error:', event.target.errorCode);
};
function writingObjectStore(dummyData) {
// It can be read-only or readwrite.
var transaction = db.transaction(['notes'], 'readwrite');
// Adding the data in objectStore.
let objectStore = transaction.objectStore("notes");
dummyData.forEach(
(note) => {
let request = objectStore.add(note);
request.onerror = (e) => {
};
request.onsuccess = (e) => {
console.log('Item added to indexedDB');
};
}
);
}
function readingObjectStore() {
let transaction = db.transaction(["notes"], "readonly");
// Adding the data in objectStore.
let objectStore = transaction.objectStore('notes') ;
let request = objectStore.getAll();
request.onsuccess = () => {
request.result.forEach((item) => console.log('Items by name:', item));
};
}
function deletingFromTheObjectStore() {
// Deleting a registry.
let request = db.transaction(["notes"], "readwrite")
.objectStore("notes")
.delete("title 1");
request.onsuccess = (event) => {
// It was deleted successfully.
console.log('registry deleted');
};
}
})();
```

您可以从这个[`仓库`](https://github.com/carlosrojaso/appress-book-pwa)（`https://github.com/carlosrojaso/appress-book-pwa`）获取代码，并运行：

```
$git checkout indexedDB-plain
$serve -S indexedDB
```

启动服务器，在浏览器中打开 Chrome DevTools，现在您将看到与图 6-2 中相同的内容。

![`../images/483082_1_En_6_Chapter/483082_1_En_6_Fig2_HTML.jpg`](img/483082_1_En_6_Fig2_HTML.jpg)

**图 6-2** 使用纯 JavaScript 操作 IndexedDB

## 在 VueNoteApp 中使用 IndexedDB

如您所见，使用 IndexedDB 相对容易，但在设计和实现上有时会变得混乱。因此，出现了许多库和封装器来帮助我们更轻松地处理事务。我推荐使用 `localForage`（类似于 `localStorage`），但我个人最喜欢的是 `Dexie.js`。我喜欢它是因为它能让我轻松使用 Promise，并且文档齐全。您可以在 `https://dexie.org/docs/` 找到相关文档。

要使用 `Dexie.js`，我们需要切换到 git 中一个新的 IndexedDB 分支：

```
$git checkout indexedDB
```

并且需要在项目中安装 `Dexie.js`：

```
$npm install dexie --save
```

然后，我们创建一个名为 `indexedDB.js` 的 IndexedDB 配置文件：

```javascript
import Dexie from 'dexie';
let iDB = new Dexie('Notes');
const version = 1;
iDB.version(version).stores({
notes: '++id, title'
});
export let indDB = iDB;
```

接着，更新 `Dashboard.vue` 来从 IndexedDB 中获取、保存和删除笔记：

```vue
<template>
  <v-container>
    <v-row>
      <v-col>
        <h1>Dashboard</h1>
      </v-col>
    </v-row>
    <v-row>
      <v-col>
        <v-btn @click="newNote">New Note</v-btn>
      </v-col>
    </v-row>
    <v-row>
      <v-col>
        <Notes :pages="pages" :index="index" @delete="deleteNote" />
      </v-col>
    </v-row>

    <v-dialog v-model="dialog" max-width="500">
      <v-card>
        <v-card-title>
          <span class="text-h5">New Note</span>
        </v-card-title>
        <v-card-text>
          <v-container>
            <v-row>
              <v-col cols="12">
                <v-text-field label="Title*" required v-model="newTitle"></v-text-field>
              </v-col>
              <v-col cols="12">
                <v-textarea label="Content*" required v-model="newContent"></v-textarea>
              </v-col>
            </v-row>
          </v-container>
          <small>*indicates required field</small>
        </v-card-text>
        <v-card-actions>
          <v-spacer></v-spacer>
          <v-btn color="blue darken-1" text @click="closeModal">Close</v-btn>
          <v-btn color="blue darken-1" text @click="saveNote">Save</v-btn>
        </v-card-actions>
      </v-card>
    </v-dialog>
  </v-container>
</template>

<script>
import {indDB} from '../indexedDB.js'
import Notes from './Notes.vue'
export default {
  name: 'Dashboard',
  components: {
    Notes
  },
  data: () => ({
    pages:[],
    newTitle: "",
    newContent: "",
    index: 0,
    dialog: false
  }),
  mounted() {
    indDB.open().catch(function (e) {
      console.log("Something happened opening indexed DB: " + e.stack);
    });
    this.getAllRows();
  },
  methods:  {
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
      indDB.transaction('rw',indDB.notes,() =>
      {
        indDB.notes.add(newItem);
      });
      this.resetForm();
      this.closeModal();
    },
    closeModal () {
      this.dialog = false;
    },
    getAllRows () {
      indDB.notes.each(note => {this.pages.push(note);});
    },
    deleteNote (item) {
      this.deleteRow(this.pages[item]);
      this.pages.splice( item, 1);
      this.index = Math.max(this.index - 1, 0);
    },
    deleteRow (item){
      const criteria = {'title': item.title};
      // Get primaryKey.
      indDB.notes.where(criteria).first(
        (result) => {
          indDB.notes.delete(result.id);
        }
      );
    },
    resetForm () {
      this.newTitle = "";
      this.newContent = "";
    }
  }
}
</script>
```

您可以在 `Chrome DevTools` 的 `Application` 选项卡中查看 `IndexedDB` 数据库（图 6-3）。

![../images/483082_1_En_6_Chapter/483082_1_En_6_Fig3_HTML.jpg](img/483082_1_En_6_Fig3_HTML.jpg)

**图 6-3** `Chrome DevTools` 的 `Application` 选项卡

在 `Application` 选项卡中，选择 `Storage` ➤ `IndexedDB`。您应该会看到如图 6-4 所示的内容。

![../images/483082_1_En_6_Chapter/483082_1_En_6_Fig4_HTML.jpg](img/483082_1_En_6_Fig4_HTML.jpg)

**图 6-4** `Chrome DevTools` 的 `IndexedDB` 存储视图

## 总结

`IndexedDB` 是一个事务型数据库系统，非常适合存储大量数据，这使其成为我们应用的优秀选择。