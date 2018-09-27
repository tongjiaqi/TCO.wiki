# Vue.js 进阶篇

**Vue，是一个MVVM框架，一套构建用户界面的渐进式框架。**

Author：佟佳奇

编程环境：NodeJS、Git、Google Chrome

开发工具：HBuilder

***

## Content 目录

*   [Vue 工程构建](#C1)
    *   安装环境依赖
    *   vue-cli 推荐模板
    *   vue-cli 搭建项目
    *   交互式问答
*   [Vue 路由](#C2)
    *   [Vue 路由搭建](#C2-1)
    *   [Vue 路由解析](#C2-2)
    *   [Vue 路由视图](#C2-3)
*   [Vue 组件](#C3)
    *   Vue 组件通讯
*   [Swiper 实现轮播图](#C4)
*   [Echarts 数据可视化](#C5)
*   [Axios 网络请求](#C6)
* * *

<h3 id="C1">Vue 工程构建 (搭脚手架)</h3>

效果流程图：

![vuecli](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/vuecli.gif)

定义：输入命令泛指，运行**GIT**并输入指定的命令，或直接打开**CMD**

环境：[NodeJS LTS](https://nodejs.org/en/)、[GIT](https://git-scm.com/)

依赖：`webpack`、`vue`、`vue-cli`

安装：终端输入 `npm install -g webpack vue vue-cli`  （npm: 包管理工具、install: 下载、-g: 代表全局安装）

版本：终端输入 `vue -V`

模板：终端输入 `vue list`

**vue-cli 推荐模板：**

    * webpack：一个全面的webpack+vue-loader的模板，功能包括热加载，linting,检测和CSS扩展。

    * webpack-simple：一个简单webpack+vue-loader的模板，不包含其他功能，让你快速的搭建vue的开发环境。

    * browserify：一个全面的Browserify+vueify 的模板，功能包括热加载，linting,单元检测。

    * browserify-simple：一个简单Browserify+vueify的模板，不包含其他功能，让你快速的搭建vue的开发环境。

    * simple：一个最简单的单页应用模板。

搭建：终端输入 `vue init <template-name> <project-name>`

* `<template-name>`：表示模板名称，vue-cli官方为我们提供了5种模板

* `<project-name>`：标识项目名称，这个你可以根据自己的项目来起名字，如果不输入，默认将当前目录作为项目目录。

* 在实际开发中，一般我们都会使用webpack这个模板

**交互式问答**

    * `? Generate project in current directory? (Y/n)` 是否在当前目录中生成项目，回车即可！

    * `? Target directory exists. Continue? (Y/n)` 当前目录已确认是否继续，回车即可！

    * `? Project name (project-name)` 项目的名称（默认是文件夹的名称），项目的名称不能有大写，不能有中文否则会报错，回车即可！

    * `? Project description (A Vue.js project)` 项目描述，中英无限制，描述下项目做什么就OK，回车即可！

    * `? Author` 作者，如果你有配置git的作者，它会读取，回车即可！

    * `? Vue build (Use arrow keys)` 选择打包方式，有两种方式（runtime和standalone），使用默认即可！

    * `? Install vue-router? (Y/n)` 是否安装路由，一般都要安装，回车即可！

    * `? Use ESLint to lint your code? (Y/n)` 是否启用eslint检测规则，N！

    * `? Setup unit tests (Y/n)` 是否安装单元测试，N！

    * `? Setup e2e tests with Nightwatch? (Y/n) ` 是否安装e2e测试，N！

    * 询问是否安装时，直接选择npm install安装，完成后根据提示指令输入命令 `npm run dev`

***

<h3 id="C2">Vue 路由</h3>

　　路由起步，如何搭建并使用。（见文档[路由搭建](#C2-1)篇）

　　敲黑板：vue-router有三个要素：路由map、路由视图、路由导航。

　　1. 路由map指路由与组件的映射关系；（见文档[路由解析](#C2-2)篇）

　　2. 路由视图指路由映射对应组件的渲染位置；（见文档[路由视图](#C2-3)篇）

　　3. 路由导航指可以使地址栏发生变化的导航链接。（见文档[路由导航](#C2-4)篇）


<h3 id="C2-1">Vue 路由搭建</h3>

★★★ 在用 `vue-cli` 搭建项目过程中安装过 `vue-router` ，则无需配置，可跳过此章节到[Vue路由解析](#c3)。

1、安装路由

　　命令：`npm install --save vue-router `

　　安装过后，我们即可在文件 `package.json` 的 `dependencies` 内看到vue-router和版本 。

2、路由配置

　　2.1 新增文件路径：src/router/index.js   （如果没有自行创建文件）

```javascript
//引入Vue
import Vue from 'vue'
//引入插件
import Router from 'vue-router'
//引入模板
import HelloWorld from '@/components/HelloWorld'
//注册
Vue.use(Router)

export default new Router({
  routes: [
    {
      path: '/',                //匹配路径
      name: 'HelloWorld',       //命名路由
      component: HelloWorld     //组件映射
    }
  ]
})
```
![routerIndex](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/routerIndex.png)

　　2.2 修改文件内容：main.js
```javascript

//引入router文件
import router from './router'

//在 new Vue 内注册路由
new Vue({
  el: '#app',
  router, //注册路由
  components: { App },
  template: '<App/>'
})
```

![VueMainRouter](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/VueMainRouter.png)


**接下来，就可以通过路径来切换我们的页面了！**

　　进入项目目录，终端输入 `npm run dev`，运行成功后终端会给出网址，浏览器运行

　　切记：项目在运行中时，不得退出终端。

![NpmRunDev](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/NpmRunDev.png)

![http](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/http.png)

<h3 id="C2-2">Vue 路由解析</h3>

　　输入网址后，页面是如何输出内容的？ 如何显示我自己的写的页面呢？

　　还记得我们怎么配置路由的吗？

　　文件：src/router/index.js

```javascript
import Vue from 'vue'
import Router from 'vue-router'

//此处就是引入的组件，当前共引入2个组件
import HelloWorld from '@/components/HelloWorld'
import index from '@/components/index'

Vue.use(Router)

export default new Router({
  routes: [
    {
      path: '/',           //所对应的网址就是：http://localhost:8080/#/
      name: 'HelloWorld',
      component: HelloWorld
    },
    {
      path: '/index',      //所对应的网址就是：http://localhost:8080/#/index
      name: 'index',
      component: index
    }
  ]
})
```

![routerJS](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/vue-routerJS.png)

<h3 id="C2-3">Vue 路由视图</h3>

　　定义：路由视图指路由映射对应组件的渲染位置

　　思考：我们运行项目后打开网页，无论是默认首页也好切换路由也罢，它内容是如何呈现出来的呢？

　　实际上，在代码中，我们且看App.vue文件

```html
<div id="app">
  <router-view></router-view>
</div>
```

![路由视图](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/%E8%B7%AF%E7%94%B1%E8%A7%86%E5%9B%BE.png)

　　<router-view> 是一个顶级的外链，它会渲染一个和顶级路由匹配的组件。

　　顶级路由与嵌套路由

```javascript
export default new Router({
  routes: [
    {
      path: '/',
      name: 'HelloWorld',
      component: HelloWorld
    },
    {
      path: '/index',
      name: 'index',
      component: index,
      children: [
        {
          // ↓ 嵌套路由应为相对路径，且不必包含顶级路由；
          // ↓ 因为在生成路由时，主路由上的path会被自动添加到子路由之前，
          // ↓ 所以子路由上的path不用在重新声明主路由上的path了。
          path: 'Me',  
          name: 'Me',
          component: Me
        }
      ]
    }
  ]
})
```



<h3 id="C2-4">Vue 路由导航</h3>


***

<h3 id="C3">Vue 组件</h3>

组件通讯：父传子

组件通讯：子传父

组件通讯：兄弟传(同级)

***

<h3 id="C4">swiper 实现轮播图</h3>

依赖：`swiper `，输入命令 `npm install --save swiper `

配置：进入main.js置入代码

```javascript
import Vue from 'vue'
import 'swiper/dist/css/swiper.css';
```

在组件中使用

```html
<div class="swiper-container">
    <div class="swiper-wrapper">
        <div class="swiper-slide">Slide 1</div>
        <div class="swiper-slide">Slide 2</div>
        <div class="swiper-slide">Slide 3</div>
    </div>
    <!-- 如果需要分页器 -->
    <div class="swiper-pagination"></div>
    
    <!-- 如果需要导航按钮 -->
    <div class="swiper-button-prev"></div>
    <div class="swiper-button-next"></div>
    
    <!-- 如果需要滚动条 -->
    <div class="swiper-scrollbar"></div>
</div>
```

```javascript
import Vue from 'vue'
import 'swiper/dist/css/swiper.css';
```

在组件中使用

```javascript
import Swiper from 'swiper';
export default {
  mounted(){
    new Swiper ('.swiper-container', {
      loop: true,
      // 如果需要分页器
      pagination: '.swiper-pagination',
      // 如果需要前进后退按钮
      nextButton: '.swiper-button-next',
      prevButton: '.swiper-button-prev',
      // 如果需要滚动条
      scrollbar: '.swiper-scrollbar',
    })        
  }
}
```


***

<h3 id="C5">Echarts 数据可视化</h3>

依赖：`Echarts`，输入命令 `npm install --save echarts`

配置：[强制]按需引入，因为如果全局引入会将所有的echarts图表打包，导致体积过大。

<s>全局引入：`Vue.prototype.echarts = echarts`</s>

按需引入：
```html
<div id="myChart"></div>
```

```javascript
// 引入基本模板
let echarts = require('echarts/lib/echarts')
// 引入柱状图组件
require('echarts/lib/chart/bar')
// 引入提示框组件
require('echarts/lib/component/tooltip')
//引入title组件
require('echarts/lib/component/title')
export default {
  mounted() {
    // 基于准备好的dom，初始化echarts实例
    let myChart = echarts.init(document.getElementById('myChart'))
    // 绘制图表
    myChart.setOption({
      title: { text: 'ECharts 入门示例' },
      tooltip: {},
      xAxis: {
        data: ["衬衫", "羊毛衫", "雪纺衫", "裤子", "高跟鞋", "袜子"]
      },
      yAxis: {},
      series: [{
        name: '销量',
        type: 'bar',
        data: [5, 20, 36, 10, 10, 20]
      }]
    });
  }
}
```

可以按需引入的模块列表见 https://github.com/ecomfe/echarts/blob/master/index.js

***

<h3 id="C6">Axios 网络请求</h3>

依赖：`axios`、`vue-axios`，输入命令 `npm install --save axios vue-axios`

配置：进入main.js置入代码

```javascript
  //引入依赖
  import axios from 'axios'
  import VueAxios from 'vue-axios'
  //注册
  Vue.use(VueAxios,axios)
  //导入
  new Vue({
    axios
  })
```
   
使用：在脚手架中，Vue组件内调用的用法

说明：then()处理响应，catch()处理错误

<h5>GET请求方式</h5>

```javascript
this.axios.get('http://jsonplaceholder.typicode.com/users',{
    firstName: 'Tong',
    lastName: 'JiaQi'
  }).then((response) => {
  console.log(response);
  }).catch(function (error) {
  console.log(error);
});
```

<h5>POST请求方式</h5>

```javascript
// post 需要URLSearchParams传参，并且URLSearchParams兼容性并不高，后期需要babel来转换
var params = new URLSearchParams();
params.append('firstName', 'Tong');
params.append('lastName', 'JiaQi');
this.axios.post('http://jsonplaceholder.typicode.com/users',params).then((response) => {
  console.log(response);
}).catch(function (error) {
  console.log(error);
});
```

封装：新建一个文件命名为api.js与main.js同级，并在main.js引入api.js。

　　封装 1、在api中导入axios

　　`import axios from 'axios'`

　　`import qs from 'qs'`


　　封装 2、配置全局接口统一前缀，设置api访问基路径。

　　`axios.defaults.baseURL = "http://localhost:8080/kids/"`

　　封装 3、利用拦截器做预处理

　　在普通用法中，then()处理响应，catch()处理错误，通过拦截器，可以提前判断，并返回二者之一。

```javascript
// 请求时的拦截器
this.axios.interceptors.request.use(config => {
  NProgress.start() // 这里可以加一些动作, 比如来个进度条开始动作
  return config
  }, error => {
  return Promise.reject(error)
})

// 请求完成后的拦截器
this.axios.interceptors.response.use(response => {
    return response
  }, error => {
  // 这里我们把错误信息扶正, 后面就不需要写 catch 了
  return Promise.resolve(error.response)
})
```
   
   **`return response` 返回对象**

    {
      // 服务器提供的响应
      data: {},
      // 服务器响应的HTTP状态代码
      status: 200,
      // 服务器响应的HTTP状态消息
      statusText: 'OK',
      // 服务器响应头
      headers: {},
      // axios 的配置
      config: {}
    }

　　封装 4、请求封装

```javascript
export default {
      post(url, data) {
        return axios({
            method: 'post', // 请求协议
            url: url, // 请求的地址
            data: qs.stringify(data), // post 请求的数据
            timeout: 30000, // 超时时间, 单位毫秒
            headers: {
                'X-Requested-With': 'XMLHttpRequest',
                'Content-Type': 'application/x-www-form-urlencoded; charset=UTF-8'
            }
        })
      },
      get(url, params) {
        return axios({
            method: 'get',
            url: url,
            params, // get 请求时带的参数
            timeout: 30000,
            headers: {
                'X-Requested-With': 'XMLHttpRequest'
            }
        })
      }
    }
```

> 这里的 data 为什么需要用qs.stringify(data)包一下, 主要是配合下面headers里的Content-Type, 转成表单提交, 让后端可以直接用 $_POST 拿到数据这样, 一个大概的封装就完成了

　　封装 5、数据统一处理

　　我们先处理来自网络或者服务器的错误, 定义一个checkStatus函数

```javascript
function checkStatus(response) {
      // 这里可以加一些动作, 比如来个进度条结束动作
      NProgress.done()
      // 如果 http 状态码正常, 则直接返回数据
      if (response.status === 200 || response.status === 304) {
        return response
        // 这里, 如果不需要除 data 外的其他数据, 可以直接 return response.data, 这样可以让后面的代码精简一些
      }
      // 异常状态下, 把错误信息返回去
      // 因为前面我们把错误扶正了, 不然像 404, 500 这样的错误是走不到这里的
      return {
        data: {
            code: -404,
            message: response.statusText,
            data: response.statusText,
        }
      }
      // 如果上面你 return 的是 response.data, 那么这里可以写成
      // return {
      //    code: -404,
      //    message: response.statusText,
      //    data: response.statusText,
      //}
    }
```

　　再来处理来自程序端的错误, 创建一个checkCode的函数

```javascript
function checkCode(res) {
  // 如果状态 code 异常(这里已经包括网络错误, 服务器错误, 后端抛出的错误), 可以弹出一个错误提示, 告诉用户
  if (res.data.code !== 200) { // 或者是res.code, 视上面你返回的数据来决定
    alert(res.data.message)
  }
  return res
}
```

* checkStatus() 链式处理第一步，判断http状态码是否正常，和拦截器一样，请求正常则返回响应，请求异常则返回错误，最后返回结果给checkCode()。

* checkCode()
链式处理第二步，处理上一步的结果，分别处理网络异常，以及后端返回的异常。

**完整代码.. 后续直接放在github里**

***

上一篇: [Vue进阶篇](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E8%BF%9B%E9%98%B6%E7%AF%87)

[返回目录](https://github.com/tongjiaqi/Training-Course-Outline/wiki/%E5%89%8D%E7%AB%AF%E6%A1%86%E6%9E%B6) 

下一篇: [Vue实战篇](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E5%AE%9E%E6%88%98%E7%AF%87)