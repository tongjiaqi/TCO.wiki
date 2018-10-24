# NodeJS express + vue 模拟腾讯QQ

### 一、创建文件夹

前端：fore-end

后端：back-end

### 二、项目搭建

**前端搭建**

1. 命令：`vue init webpack`

2. 命令：`npm i vuex axios vue-axios fastclick iscroll vueg socket.io-client -S`

**后端搭建**

1. 全局安装：`npm i express-generator -g`

2. 命令：`express`

3. 命令：`npm i`

4. 命令：`npm i body-parser socket.io -S`

### 三、前端模块部署

更改 `main.js`

```javascript
import Vue from 'vue'
import App from './App'
import router from './router'
import store from './store'

import axios from 'axios'
import VAxios from 'vue-axios'

import FastClick from 'fastclick'

import vueg from 'vueg'
import 'vueg/css/transition-min.css'

Vue.config.productionTip = false // 生产环境改为true

// axios 网络请求
Vue.use(VAxios, axios)

// vueg  转场动画
const options = {
  forwardAnim: 'fadeInRight', //前进动画，默认为fadeInRight 
  duration:0.2                //转场动画时长，默认为0.3，单位秒
  //官网：https://github.com/jaweii/vueg
}

Vue.use(vueg, router, options) // 一定要在router实例化之后，否则会报错

// fastclick,解决移动端300ms延迟
if ('addEventListener' in document) {
    document.addEventListener('DOMContentLoaded', function() {
      FastClick.attach(document.body)
    }, false)
}

new Vue({
  el: '#app',
  router,
  store,
  components: { App },
  template: '<App/>'
})
```

部署状态管理 vuex

★ vuex 的核心是：state，getter，actions，mutations

现在先搭建架子，别把模块分隔好，方便后面编写代码

新建文件 /src/store/index.js

```javascript
import Vue from 'vue'
import Vuex from 'vuex'
import * as actions from './actions'
import * as getters from './getters'
import { state, mutations } from './mutations'
// import nav from './modules/nav'

Vue.use(Vuex)

export default new Vuex.Store({
    actions,
    getters,
    state,
    mutations,
    modules: {
      // nav,
    }
})
```

修改入口文件：index.html

```html
<!DOCTYPE html>
<html>
  <head>
    <meta charset="utf-8">
    <meta name="viewport" content="width=device-width,height=device-height,
    initial-scale=1.0,user-scalable=no">
    <meta http-equiv="X-UA-Compatible" content="IE=Edge,chrome=1">
    <title>qq</title>
  </head>
  <body>
    <div id="app"></div>
    <!-- built files will be auto injected -->
  </body>
</html>
```

### 三、前端登陆模块(vuex)

如果对vuex不熟练的同学，请跟着教程完成todo试炼，[进入练习](https://github.com/tongjiaqi/TCO/wiki/Vuex-todo)