# Vue.js 实战篇

**Vue，是一个MVVM框架，一套构建用户界面的渐进式框架。**

Author：佟佳奇

编程环境：NodeJS、Git、Google Chrome

开发工具：HBuilder

***
* 开发问题

* Vue UI框架（[Vue UI 框架对比 elementUI VS iview](https://www.jianshu.com/p/5cee11d69b70)）

  * [elementUI](http://element-cn.eleme.io/#/zh-CN)

  * [iview](https://www.iviewui.com/)

*   [Axios 网络请求](#Axios)

*   [Swiper 实现轮播图](#Swiper)

*   [Echarts 数据可视化](#Echarts)

*   [socket.io 实时通信](#Socket)

***

开发问题

vue-cli：请求跨域问题

解决：在webpack内配置proxyTable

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

vue.js+axios：session丢失问题

问题：后端报500错误，debug发现session为空，请求中session丢失

解决方法

修改：main.js

```javascript
    axios.defaults.withCredentials = true;
```

***

<h3 id="Axios">Axios 网络请求</h3>

依赖：`axios`、`vue-axios`，输入命令 `npm install --save axios vue-axios`

配置：进入main.js置入代码

```javascript
  //引入依赖
  import axios from 'axios'
  import VueAxios from 'vue-axios'
  //注册
  Vue.use(VueAxios,axios)
  //写入Vue原型链内
  Vue.prototype.axios = axios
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

<h3 id="Swiper">swiper 实现轮播图</h3>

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

<h3 id="Echarts">Echarts 数据可视化</h3>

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

<h3 id="Socket">socket.io 实时通信</h3>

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

***

上一篇: [Vue进阶篇](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E8%BF%9B%E9%98%B6%E7%AF%87)

[返回目录](https://github.com/tongjiaqi/Training-Course-Outline/wiki/%E5%89%8D%E7%AB%AF%E6%A1%86%E6%9E%B6) 