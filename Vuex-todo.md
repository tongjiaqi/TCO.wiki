# vuex 入门试炼

## 概念：

* 专为vue.js应用程序开发的状态管理模式

* 采用集中式存储管理应用的所有组件的状态

* 以相应的规则保证状态以一种可预测的方式发生变化

## 什么情况下使用Vuex：

1. 多个视图依赖于同一状态（特指依赖多层嵌套组件的某一状态）

2. 来自不同视图的行为需要变更同一状态

## Vuex核心概念：

    store: 类似容器，包含应用的大部分状态，
           一个页面只能有一个store，
           状态存储是响应式的，
           不能直接改变store中的状态，唯一途径是提交（commit）mutations

    State: 包含所有应用级别状态的对象

    Actions: 包含异步操作、提交mutaions改变状态

    Mutations: 唯一修改状态的事件的回调函数

    Modules: 将store分割成不同的模块

## 试炼：todo

样板：http://todomvc.com/examples/vue/

需求：

    1、生成任务清单（增加、删除），并能更改状态（鼠标点击后标志为完成，再次点击标志未完成）

    2、切换选项卡(全部、未完成、已完成)，显示对应的任务清单

    3、反馈当前未完成任务总数量

    4、一键清空已完成任务清单

![todo](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/todo.gif)


### 第一步，搭建项目

命令：`vue init webpack vxdemo`

命令：`cd vxdemo && vue i vuex -S`

### 第二步，部署模块（Vuex）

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

### 第三步，搭建静态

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


### 第四步，状态管理 - 存数据

Tong：先来绑定input键盘事件，随后将value数据输出到vuex store进行管理。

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
      // 将Value存到 vuex store 中。
      // @ 使用 commit 将数据按类型提交到 vuex store 中的 mutations。
      // @ 格式：this.$store.commit('类型',数据)
      // @ 类型名字不固定，语义化即可，作为变量名的存在。
      this.$store.commit('add',ev.target.value)
      //确认后清空输入值
      ev.target.value = '';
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
   // 同步操作，唯一能够改变 state 的选项。
   mutations:{
      add:(state,payLoad)=>{
        // 参数说明：state，自身携带Store state，供内部调用，必写。
        // 参数说明：payLoad 载荷(也就是 input Value 值)
        console.log(payLoad)
        state.list.push(payLoad); // 保存到state
      }
   },
   // 异步操作，需要调用 mutations 内的方法才能改变 state。
   actions:{
      //...
   }
})
```

成功后效果图：

![todoCommit3](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/todoCommit3.gif)

> Vuex 也集成到 Vue 的官方调试工具 devtools extension，利用谷歌浏览器插件机制，监听状态的流动。

Chrome插件神器：`vue-devtools `

作用：监听Vuex变动

安装：使用[chrome商店](http://www.ggfwzs.com/)下载安装`vue-devtools`

### 第五步，状态管理 - 取数据

Tong：需要点击选项卡拿到的对应状态的数据。

知识点：Vuex 的辅助函数 “ mapState ”

修改组件：src/components/all.vue

```html
<template>
  <div class="all">
    <p>all</p>
    <ul>
      <li v-for="item in list" :key="item">
        <input type="checkbox">
        {{item}}
      </li>
    </ul>
  </div>
</template>

<script>
import { mapState } from "vuex";
export default {
  name: 'all',
  data () {
    return {

    }
  },
  computed:{
    ...mapState(['list'])
  }
}
</script>
```

效果图：

![todoMapState](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/todoMapState.gif)



Vuex 流程图：

![vuex](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/vuex.png)