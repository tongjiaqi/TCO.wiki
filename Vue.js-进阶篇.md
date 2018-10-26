# Vue.js 进阶篇

**Vue，是一个MVVM框架，一套构建用户界面的渐进式框架。**

Author：佟佳奇

编程环境：NodeJS、Git、Google Chrome

开发工具：HBuilder

***

<h2 id="menu">目录</h2>

*   [Vue 工程构建](#c1)
    *   安装环境依赖
    *   vue-cli 推荐模板
    *   vue-cli 搭建项目
    *   交互式问答
*   [Vue 路由](#c2)
    *   [Vue 路由搭建](#c2-1)
    *   [Vue 路由解析](#c2-2)
    *   [Vue 路由视图](#c2-3)
*   [Vue 组件](#c3)
    *   Vue 组件通讯
* * *

<h2 id="c1">Vue 工程构建 (搭脚手架)</h2>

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

[返回目录](#menu)
***

<h2 id="c2">Vue 路由</h2>

　　路由起步，如何搭建并使用。（见文档[路由搭建](#c2-1)篇）

　　敲黑板：vue-router有三个要素：路由map、路由视图、路由导航。

　　1. 路由map指路由与组件的映射关系；（见文档[路由解析](#c2-2)篇）

　　2. 路由视图指路由映射对应组件的渲染位置；（见文档[路由视图](#c2-3)篇）

　　3. 路由导航指可以使地址栏发生变化的导航链接。（见文档[路由导航](#c2-4)篇）

[返回目录](#menu)
***

<h2 id="c2-1">Vue 路由搭建</h2>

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

[返回目录](#menu)
***

<h2 id="c2-2">Vue 路由解析</h2>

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

[返回目录](#menu)
***

<h2 id="c2-3">Vue 路由视图</h2>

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

[返回目录](#menu)
***

<h2 id="c2-4">Vue 路由导航</h2>


[返回目录](#menu)
***

<h2 id="c3">Vue 组件</h2>

组件通讯：父传子

组件通讯：子传父

组件通讯：兄弟传(同级)

[返回目录](#menu)
***

上一篇: [Vue进阶篇](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E8%BF%9B%E9%98%B6%E7%AF%87)

[返回目录](https://github.com/tongjiaqi/Training-Course-Outline/wiki/%E5%89%8D%E7%AB%AF%E6%A1%86%E6%9E%B6) 

下一篇: [Vue实战篇](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E5%AE%9E%E6%88%98%E7%AF%87)