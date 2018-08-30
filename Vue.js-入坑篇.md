# Vue.js 入坑篇

**Vue，是一个MVVM框架，一套构建用户界面的渐进式框架。**

Author：佟佳奇

编程环境：NodeJS、Git、Google Chrome

开发工具：HBuilder

***

## Abstract 摘要

> 　　Vue将 HTML模板 配合 传入Vue构造函数中的JSON数据 渲染进DOM。Vue的主要关注点在视图层，围绕其生命周期钩子函数展开。在beforeCreate之前，Vue为其实例初始化部分属性，在created之后，vue初始化了其props，methods，data，属性，同时实现对data数据的观察，因此created之后就可以访问vue上的data属性了，接着是beforeMount，将传进来的el赋给vue的$el作为组件的容器。mounted时，数据已经渲染进模板中并在页面上显示。Vue可以很方便的将复杂的功能拆分成一个个组件，并能很方便的实现组件之间的通信。同时配合vue-router可以很方便的实现前端路由，配合vue-resource实现跨域资源获取。

### **特点**

* 简洁：页面由HTML模板+JSON数据+Vue实例组成

* 数据驱动：可自动计算属性的模板表达式

* 组件化：组件可复用，解耦

* 轻量：代码量小，不依赖于其他库

### **描述**

　　这一期，小编我用项目实战的方式来学习Vue2，这期大致分为**入坑篇、基础篇、进阶篇、实战篇**共四大部分。

　　**入坑篇**，主要告诫读者在学习之前必备的知识储备，以及关于Vue相关的一些简述。

　　**基础篇**，主要是对Vue核心功能的介绍和使用方法。包括：

* 内置指令与自定义指令
* 双向数据绑定
* 计算属性
* 组件
* 生命周期

　　**进阶篇**，主要讲解前端工程化及搭建Vue工程和插件的使用。

　　**实战篇**，着重开发完成两个完整的实战项目，所涉及的内容涵盖Vue绝大部分的API。

　　本文要求读者有一定的JavaScript编程能力，并假定读者已经掌握了HTML和CSS，否则阅读本文会有一定的难度。

　　望各位通过阅读本文，能够快速掌握Vue框架主要的API使用方法，这一期主要侧重实战，适用于刚接触或即将接触Vue开发者，也适用于对Vue有过开发经验，但需要进一步提升的开发者。

## Content 目录

*   [入坑前置知识储备](#A1)
*   [Vue有什么不同](#A2)
*   [为何使用Vue](#A3)
*   [定义](#A4)

* * *


框架名称：Vue

框架作者：Evan You 尤雨溪

官方网站：https://cn.vuejs.org/

官网教程：https://cn.vuejs.org/v2/guide/instance.html

官网接口：https://cn.vuejs.org/v2/api/

<h3 id="A1">入坑前置知识储备</h3>

*     First！    JavaScript架构设计模式，其中包含MVC、MVVM、面向对象、单例、工厂、观察者等常用模式。

*     Second！   论模块化的重要性。

*     Third！    单页面应用与多页面应用的区别、WEB前端模板引擎

*     lastly！   能够编写出电商项目中购物车模块，例如分页，全选，增、减、删，结算，根据数量显示价格等模块。

<h3 id="A2">Vue有什么不同</h3>

　　写个demo，假定你会jQuery，我们指定DOM中插入一个元素，并给它绑定一个点击事件。

```javascript
if(showBtn){
    var btn = $('<button>Click me</button>');
    btn.on('click',function(){
        console.log('Clicked!');
    })
    $('#app').append(btn);
}
```

　　传统写法，会让我们的视图代码和业务逻辑紧耦合在一起，随着功能不断增加，直接操作DOM会使得代码越来越难以维护。

　　**Vue可通过MVVM模式拆分为视图与数据两部分，并将其分离**。

　　因此，你只需要关心你的数据即可，DOM的事情Vue会帮你搞定，例如：

```html
<body>
    <div id="app">
        <button v-if="showBtn" v-on:click="handleClick">Click me</button>
    </div>
    <script>
        new Vue({
            el:'#app',
            data:{
                showBtn:true
            },
            methods:{
               handleClick: function(){
                   console.log('Clicked！');
               }
            }
        })
    </script>
</body>
```

> 暂时不需要理解上述代码，后面会详细介绍每个参数的用法

<h3 id="A3">为何使用Vue</h3>

　　每一个框架的产生都是为了解决某个具体的问题。在正式学习Vue之前，我们先对传统前端开发模式和Vue开发模式做个对比，以此了解Vue的重要性。

　　WEB前端技术在近几年野性成长，新的概念层出不穷，比如ECMAScript6、Node.js、前端工程化等，这些新体系不断优化我们的开发模式，改变我们的编程思想。

　　随着这些技术的普及，`jQuery` + `artTemplate(doT)`/`ejs`/`Handlebars` + `webpack` 技术栈被许多商业项目用于生产环境。

> 这套技术以jQuery为核心,能兼容绝大部分的浏览器。轻量级模版引擎doT等，可以将数据与HTML模板分离。webpack作为模块化解决方案，搞定代码依赖混乱、便于维护及团队协作，同时具备模块打包能力。由于它的简单、高效、实用，至今仍有不少开发者在使用。

　　不过随着项目扩大和时间的推移，出现了更复杂的业务场景。比如[SPA(单页面富应用)](http://www.baidu.com)、组件解耦等。为了提升开发效率，降低维护成本，传统开发模式已经不能完全满足我们的需求，这时就出现了如`Angular`、`React`、`Vue`。

<h3 id="A4">Definition</h3>

　　我们首先要知道，有两种的方式，能够使用Vue！

**1. 通过文件外引的方式使用Vue！(基础篇采用)**

```html
<script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
```

**2. 使用Vue单文件形式配合webpack使用！ 依赖于NodeJS、Git环境。**

```cmd
npm install -g webpack vue vue-cli
```

### What？

* 对于初学者来说，第一种方式往往能够迅速进入状态，高效学习Vue核心功能，不必闹心配置文件等。

* 对适用场景来说，

  * 如果你只是想体验Vue带来的快感，或者开发简单的H5页面或小应用，请使用第一种方式。

  * 对于一些业务逻辑复杂，对前端工程有要求的项目，请使用第二种方式。

　　好，接下来就是三个分水岭基础、进阶、实战。

### 在这之前，我们先约好规定：

**1. 本文所有Demo，舍去基本结构，也就是`<!DOCTYPE html>`、`<html>`、`<head>`、`<body>`等。**

**2. 本文所指的`Vue单文件`，一律指向工程化的脚手架，非外引JS，也就是第二种方式。**

* * *


[返回目录](https://github.com/tongjiaqi/Training-Course-Outline/wiki/%E5%89%8D%E7%AB%AF%E6%A1%86%E6%9E%B6) 

下一篇: [Vue基础篇](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E5%9F%BA%E7%A1%80%E7%AF%87)
 