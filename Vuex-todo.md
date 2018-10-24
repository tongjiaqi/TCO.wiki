# vuex 入门试炼

> Vuex 是一个专为 Vue.js 应用程序开发的状态管理模式。它采用集中式存储管理应用的所有组件的状态，并以相应的规则保证状态以一种可预测的方式发生变化。Vuex 也集成到 Vue 的官方调试工具 devtools extension，监听到状态的流动。

![vuex](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/vuex.png)


试炼：todo

样板：http://todomvc.com/examples/vue/

需求：

    1、生成任务清单（增加、删除），并能更改状态（鼠标点击后标志为完成，再次点击标志未完成）

    2、切换选项卡(全部、未完成、已完成)，显示对应的任务清单

    3、反馈当前未完成任务总数量

    4、一键清空已完成任务清单

![todo](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/todo.gif)


第一步，搭建项目

命令：`vue init webpack vxdemo`

命令：`cd vxdemo && vue i vuex -S`

第二步，部署模块（Vuex）

修改文件：src/main.js

```javascript
import store from './store'

new Vue({
  //根实例内加入下面选项。
  store,
})
```

创建并修改文件：src/store/index

```javascript
import Vue from 'vue'
import Vuex from 'vuex'
Vue.use(Vuex)

export default new Vuex.Store({
   state:{
      //...
   },
   mutations:{
      //...
   },
   actions:{
      //...
   }
})
```

第三步，搭建静态

修改文件：src/components/HelloWorld.vue

```html
<template>
  <div class="hello">
      <input type="text" autofocus="你打算做什么？" autocomplete="off" @keyup.enter="keyupE">
      <ul>
        <router-link to="/all" tag="li">所有</router-link>
        <router-link to="/active" tag="li">未完成</router-link>
        <router-link to="/completed" tag="li">已完成</router-link>
      </ul>
      <section>
        <router-view></router-view>
      </section>
  </div>
</template>
```

新增并修改文件：src/components/all.vue

```html
<template>
  <div class="all">
    <p>all</p>
  </div>
</template>

<script>
export default {
  name: 'all'
}
</script>
```


新增并修改文件：src/components/active.vue

```html
<template>
  <div class="active">
    <p>active</p>
  </div>
</template>

<script>
export default {
  name: 'active'
}
</script>
```

新增并修改文件：src/components/completed.vue

```html
<template>
  <div class="completed">
    <p>completed</p>
  </div>
</template>

<script>
export default {
  name: 'completed'
}
</script>
```

静态效果




