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
      <input type="text" 
          autofocus="autofocus"
          autocomplete="off"
          placeholder="你打算做什么？">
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

配置路由：src/router/index.js

```javascript
import Vue from 'vue'
import Router from 'vue-router'
import HelloWorld from '@/components/HelloWorld'

import all from '@/components/all'
import active from '@/components/active'
import completed from '@/components/completed'

Vue.use(Router)

export default new Router({
  mode: 'history',
  routes: [
    {
      path: '/',
      name: 'HelloWorld',
      component: HelloWorld,
      children:[
        {
          path:'all',
          name:'all',
          component:all
        },
        {
          path:'active',
          name:'active',
          component:active
        },
        {
          path:'completed',
          name:'completed',
          component:completed
        }
      ],redirect:'all' //默认显示
    }
  ]
})
```

静态效果

![todoStatic](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/todoStatic.gif)


第四步，状态管理

先来绑定input键盘事件，随后将value数据输出到vuex中进行管理。

静态文件路径：src/components/HelloWorld.vue

```html
<input type="text" 
    autofocus="autofocus"
    autocomplete="off"
    @keyup.enter="keyupE"  // 绑定回车键盘事件
    placeholder="你打算做什么？">
```

```javascript
<script>
export default {
  name: 'HelloWorld',
  data () {
    return {

    }
  },
  methods:{
    keyupE(ev){
      // 获取当前文本框的值
      console.log(ev.target.value);
      // 将Value存到Vuex中。
      // @ 使用 commit 将数据按类型提交到 vuex 中的 mutations。
      // @ 格式：this.$store.commit('类型',数据)
      // @ 类型名字不固定，语义化即可，作为变量名的存在。
      this.$store.commit('add',ev.target.value)
    }
  }
}
</script>
```

Vuex文件路径：src/store/index.js

```javascript
export default new Vuex.Store({
   state:{
      list:[]
   },
   mutations:{
      add:(state,payLoad)=>{
        // vuex 默认自动传一个状态，再携带一个参数
        // 也就是状态(state)和载荷(payLoad=input Value)
        console.log(payLoad)
        state.list.push(payLoad); // 保存到state，记住只能在mutations中更改操作state。
      }
   },
   actions:{
      // 不允许在这更改操作state
      //...
   }
})
```

成功后效果图：

![todoCommit3](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/todoCommit3.gif)

Chrome插件神器：`vue-devtools `

作用：监听Vuex变动

安装：使用[chrome商店](http://www.ggfwzs.com/)下载安装`vue-devtools`

