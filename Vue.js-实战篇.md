# Vue.js 实战篇

**Vue，是一个MVVM框架，一套构建用户界面的渐进式框架。**

Author：佟佳奇

编程环境：NodeJS、Git、Google Chrome

开发工具：HBuilder

***

<h2 id='menu'>目录</h2>

* [vue-cli 请求跨域](#a)

* [Vue-cli 调用后台接口](#ajax)

  * [Axios 网络请求基本操作](#axios)

  * [Axios 网络请求登录安全Token](#token)

* [vuex](#vuex)

* Vue UI框架

  * [elementUI](http://element-cn.eleme.io/#/zh-CN)

  * [iview](https://www.iviewui.com/)

  * [Vue UI 框架对比 elementUI VS iview](https://www.jianshu.com/p/5cee11d69b70)

*   [Swiper 实现轮播图](#swiper)

*   [Echarts 数据可视化](#echarts)

*   [socket.io 实时通信](#socket)

***
<h3 id="a">vue-cli 请求跨域</h3>

方法：在webpack内配置proxyTable

修改文件：/config/index.js

```javascript
dev: {
    proxyTable: {

      '/api': {
        //设置调用接口域名和端口号
        target: 'http://192.168.200.18:8080/',

        changeOrigin: true,

        pathRewrite: {

          '/api': '/'
          //这里理解成用‘/api’代替target里面的地址，后面组件中我们调接口时直接用api代替
          //比如调用'http://192.168.200.18:8080/user/add'，直接写‘/api/user/add’即可

        }

      }
    },
```

[返回目录](#menu)
***

<h3 id="ajax">Vue-cli 调用后台接口</h3>

　　在接触Vue之前想必都是在用JQ的AJAX，使用Vue重构项目后，该如何下手呢。

　　我们先来了解一下官方历史

　　Vue1.0 版本官方采用的是 `Vue-request`，

　　Vue2.0 版本官方将用 `Axios` 来替代 `Vue-request`。

**功能特性：**

* 从浏览器中创建 XMLHttpRequests

* 从 node.js 创建 http 请求

* 支持 Promise API

* 拦截请求和响应

* 转换请求数据和响应数据

* 取消请求

* 自动转换 JSON 数据

* 客户端支持防御 XSRF

[返回目录](#menu)
***

<h3 id="axios">Axios 网络请求基本操作</h3>

* 引入模块

* 模块方法：GET\POST

* 全局配置

* 常见错误：session丢失问题

**1、引入模块**

依赖：`axios`、`vue-axios`，输入命令 `npm install --save axios vue-axios`

配置：进入main.js置入代码

```javascript
  //引入依赖
  import axios from 'axios'
  import VueAxios from 'vue-axios'

  //注册
  Vue.use(VueAxios,axios)

  Vue.prototype.$http = axios

  //导入
  new Vue({

    axios

  })
```

![axios](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/axios.png)

**2、模块方法**

<h5>GET请求方式</h5>

```javascript

this.$http.get('http://jsonplaceholder.typicode.com/users',{

    params:{
        firstName: 'Tong',
        lastName: 'JiaQi'
    }

  }).then((response) => {

    console.log(response);

  }).catch(function (error) {

    console.log(error);

});

//★★★ then()处理响应，catch()处理错误

```

<h5>POST请求方式</h5>

```javascript
// post 需要URLSearchParams传参，并且URLSearchParams兼容性并不高，后期需要babel来转换

var params = new URLSearchParams();

    params.append('firstName', 'Tong');

    params.append('lastName', 'JiaQi');

this.$http.post('http://jsonplaceholder.typicode.com/users',params).then((response) => {

  console.log(response);

}).catch(function (error) {

  console.log(error);

});
```

![method](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/method.png)

**3、全部配置**

修改文件：main.js

```javascript
const http = axios.create({
    //baseURL：配置基本路径，不必每次使用axios时再写域名/IP了，更方便统一管理，更换地址。
    baseURL: 'http://www.baidu.com',
    //timeout：请求超时时间
    timeout: 5000,
    //是否启用头部授权，该处能够解决后台session丢失问题
    withCredentials: true,
    //配置请求头
    headers: {
        'Content-Type': 'application/x-www-form-urlencoded;charset=UTF-8'
    }
});

//修改$http
Vue.prototype.$http = http

```

![create](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/create.png)

**4、常见问题**

问题：后端报500错误，debug发现session为空，请求中session丢失

解决方法

修改：main.js

```javascript
    axios.defaults.withCredentials = true;
```

<h3 id="token">Axios 网络请求登录安全Token</h3>

* 应用场景：每次请求接口时，需要在headers添加对应的Token验证

* 究竟什么是Token？ 工作原理是什么

    * Token是你验证身份的密钥，遵从oauth2.0规范，原理就是 **用户登录的时候** 把用户的相关信息 **加上自己加密字符做一个hash加密生成一串字符** 返回给客户端

* Token是平台的功能，还是一种解决方案

    * Token是一种认证方式和平台无关就像原来后端使用**Session认证**一样，只能说token更灵活。

实现前置：登录的时候需要拿到token值，需要跟后端配合才能拿到，必须确保Axios开启了头部授权，也就是`withCredentials`

实现过程：访问后台登陆接口成功后，将后端提供的Token储存到HTTP请求头，登陆后每次调用后端接口时都会携带这个保存到请求头中的Token，即可实现身份验证。

```javascript
//
axios.post('login.do', {
  "NickName": "admin",
  "Password": "123465"
}).then(res => {
  axios.defaults.headers.common['Authorization'] = res.headers.authorization
})
```

后续我将加入，判断Token是否存在、是否失效，权限控制等。

[返回目录](#menu)
***

<h3 id="vuex">vuex 状态管理</h3>

试炼：[查看详情](https://github.com/tongjiaqi/TCO/wiki/Vuex-todo)

[返回目录](#menu)
***

<h3 id="swiper">swiper 实现轮播图</h3>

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

[返回目录](#menu)
***

<h3 id="echarts">Echarts 数据可视化</h3>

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

[返回目录](#menu)
***

<h3 id="socket">socket.io 实时通信</h3>

前言：前端与后端交互时，一般都使用ajax，但ajax无法实时获取更新的数据，采用轮询方式开销会非常大,且后端也无法主动推送数据给前端。vue提供了socket.io来解决这个问题，一旦数据进行更新，服务端可主动将数据推送至客户端，常用于消息类推送的场景中。

简述：基于Node.js、支持WebSocket的协议用于实时通信、跨平台的开源框架

优势：Socket.IO会根据浏览器对通讯机制的支持情况,选择最佳方式实现网络实时通信。

> Socket.IO是一个完全由JavaScript实现、基于Node.js、支持WebSocket的协议用于实时通信、跨平台的开源框架。Socket.IO除了支持WebSocket通讯协议外，还支持许多种轮询（Polling）机制以及其它实时通信方式，并封装成了通用的接口，并且在服务端实现了这些实时机制的相应代码。 

Socket通信运行流程：

1. 服务端启动Socket监听端口，监听是否有客户端连接进来，即Watch Socket；

2. 客户端通过http协议发送请求报文，服务端响应请求后会将协议升级为WebSocket，并创建一个新的Socket对象，客户端Socket随即与服务端Socket进行连接和通信，且客户端不再与Watch Socket通信；

3. Watch Socket继续监听是否有其它客户端连接。

安装依赖：`npm i vue-socket.io socket.io-client -S`

全局引入：

main.js

```javascript
import VueSocketio from 'vue-socket.io';

import socketio from 'socket.io-client';

Vue.use(VueSocketio, socketio('xxxx:80')); // xxxx 填后台给的socket地址，端口号根据实际后台端口写

```

[返回目录](#menu)
***

上一篇: [Vue进阶篇](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E8%BF%9B%E9%98%B6%E7%AF%87)

[返回目录](https://github.com/tongjiaqi/Training-Course-Outline/wiki/%E5%89%8D%E7%AB%AF%E6%A1%86%E6%9E%B6) 