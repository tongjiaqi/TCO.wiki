# Vue.js 进阶篇

**Vue，是一个MVVM框架，一套构建用户界面的渐进式框架。**

Author：佟佳奇

编程环境：NodeJS、Git、Google Chrome

开发工具：HBuilder

***

## Content 目录

*   [Vue工程构建](#C1)
*   [网络通讯请求后台](#C2)
* * *

<h3 id="C1">Vue工程构建 (搭脚手架)</h3>

定义：输入命令泛指，运行**GIT**并输入指定的命令，或直接打开**CMD**

环境：[NodeJS LTS](https://nodejs.org/en/)、[GIT](https://git-scm.com/)

依赖：`webpack`、`vue`、`vue-cli`，输入命令 `npm install -g webpack vue vue-cli`

> npm: 包管理工具、install: 下载、-g: 代表全局安装

版本：输入命令 `node -v` \ `vue -V`

模板：输入命令 `vue list`

> vue-cli 推荐模板：

* webpack：一个全面的webpack+vue-loader的模板，功能包括热加载，linting,检测和CSS扩展。

* webpack-simple：一个简单webpack+vue-loader的模板，不包含其他功能，让你快速的搭建vue的开发环境。

* browserify：一个全面的Browserify+vueify 的模板，功能包括热加载，linting,单元检测。

* browserify-simple：一个简单Browserify+vueify的模板，不包含其他功能，让你快速的搭建vue的开发环境。

* simple：一个最简单的单页应用模板。

搭建：输入命令 `vue init <template-name> <project-name>`

* `<template-name>`：表示模板名称，vue-cli官方为我们提供了5种模板

* `<project-name>`：标识项目名称，这个你可以根据自己的项目来起名字，如果不输入，默认将当前目录作为项目目录。

**在实际开发中，一般我们都会使用webpack这个模板**

> 输入命令后，(交互式问答) 会询问我们几个简单的选项，我们根据自己的需要进行填写就可以了。

* `? Generate project in current directory? (Y/n)` 是否在当前目录中生成项目 **回车即可**

* `? Target directory exists. Continue? (Y/n)` 当前目录已确认，是否继续 **回车即可**

* `? Project name (project-name)` 项目的名称（默认是文件夹的名称），项目的名称不能有大写，不能有中文，否则会报错 **回车即可**

* `? Project description (A Vue.js project)` 项目描述，中英无限制，描述下项目做什么就OK。**回车即可**

* `? Author` 作者，如果你有配置git的作者，它会读取。**回车即可**

* `? Vue build (Use arrow keys)` 选择打包方式，有两种方式（runtime和standalone），使用默认即可

* `? Install vue-router? (Y/n)` 是否安装路由，一般都要安装 **回车即可**

* `? Use ESLint to lint your code? (Y/n)` 是否启用eslint检测规则，直接输入 **N** ！

* `? Setup unit tests (Y/n)` 是否安装单元测试，直接输入 **N** ！

* `? Setup e2e tests with Nightwatch? (Y/n) ` 是否安装e2e测试，直接输入 **N** ！

* 静候安装，完成后根据提示指令走，输入命令 `npm run dev`

<h3 id="C2">网络通讯请求后台</h3>

依赖：`axios`、`vue-axios`，输入命令 `npm install --save axios vue-axios`

配置：进入main.js置入代码

    //引入依赖
    import axios from 'axios'
    import VueAxios from 'vue-axios'
    //注册
    Vue.use(VueAxios,axios)
    //导入
    new Vue({
      axios
    })
    
使用：在脚手架里面的用法！

    axios.get('api',{params}).then((response) => {
      console.log(response);
    }).catch(function (error) {
      console.log(error);
    });

    axios.post('api',{params}).then((response) => {
      console.log(response);
    }).catch(function (error) {
      console.log(error);
    });

    then()处理响应，catch()处理错误


封装：新建一个文件命名为api.js与main.js同级，并在main.js引入api.js。

　　封装 1、在api中导入axios

　　`import axios from 'axios'`

　　`import qs from 'qs'`


　　封装 2、配置全局接口统一前缀，设置api访问基路径。

　　`axios.defaults.baseURL = "http://localhost:8080/kids/"`

　　封装 3、利用拦截器做预处理

　　在普通用法中，then()处理响应，catch()处理错误，通过拦截器，可以提前判断，并返回二者之一。

    // 请求时的拦截器
    axios.interceptors.request.use(config => {
      NProgress.start() // 这里可以加一些动作, 比如来个进度条开始动作
      return config
    }, error => {
      return Promise.reject(error)
    })

    // 请求完成后的拦截器
    axios.interceptors.response.use(response => {
      return response
    }, error => {
      // 这里我们把错误信息扶正, 后面就不需要写 catch 了
      return Promise.resolve(error.response)
    })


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
    
> 这里的 data 为什么需要用qs.stringify(data)包一下, 主要是配合下面headers里的Content-Type, 转成表单提交, 让后端可以直接用 $_POST 拿到数据这样, 一个大概的封装就完成了


　　封装 5、数据统一处理

　　我们先处理来自网络或者服务器的错误, 定义一个checkStatus函数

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

　　再来处理来自程序端的错误, 创建一个checkCode的函数

    function checkCode(res) {
      // 如果状态 code 异常(这里已经包括网络错误, 服务器错误, 后端抛出的错误), 可以弹出一个错误提示, 告诉用户
      if (res.data.code !== 200) { // 或者是res.code, 视上面你返回的数据来决定
        alert(res.data.message)
      }
      return res
    }

* checkStatus() 链式处理第一步，判断http状态码是否正常，和拦截器一样，请求正常则返回响应，请求异常则返回错误，最后返回结果给checkCode()。

* checkCode()
链式处理第二步，处理上一步的结果，分别处理网络异常，以及后端返回的异常。

**完整代码.. 后续直接放在github里**