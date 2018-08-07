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

*   [入坑篇](#A)
    *   [入坑前置知识储备](#A1)
    *   [Vue有什么不同](#A2)
    *   [为何使用Vue](#A3)
    *   [定义](#A4)
*   [基础篇](#B)
    *   [Hello World](#B1)
    *   [内置指令](#B2)
    *   [计算属性](#B3)
    *   [组件](#B4)
    *   [生命周期](#B5)
*   [进阶篇](#C)
*   [实战篇](#D)

* * *

<h2 id="A">入坑篇</h2>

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

<h2 id="B">基础篇</h2>

　　学习任何一种框架，实现一个Hello World应用，是最快了解该框架特性的途径。

<h3 id="B1">Hello World</h3>

```html
<div id="app">
  {{ message }}
</div>
<script src="https://cdn.jsdelivr.net/npm/vue/dist/vue.js"></script>
<script>
    var app = new Vue({
      el: '#app',
      data: {
        message: 'Hello World!'
      }
    })
</script>
```

　　执行以上代码，页面出现 Hello World!，表示你已经完成了Hello World的试炼，是不是很简单呢。

　　看起来这跟渲染一个字符串模板非常类似，但是 Vue 在背后做了大量工作。


> Look！现在**数据和 DOM **已经被建立了**关联**，所有东西都是**响应式**的。打开你的浏览器的 JavaScript 控制台 (就在这个页面打开)，并修改 app.message 的值，你将看到上例相应地更新。不会？没关系！打开谷歌浏览器控制台F12，Console下手动输入`app.message = 123` 后回车。执行后你将会看到页面输出的值已经被改变，**已证数据与DOM关联，并实时更新**。

#### 1. 我们先看元素，在`DIV`中包裹着 `{{ message }}` 是什么意思呢。

　　使用双大括号（ Mustache 语法）`{{ }}`是最基本的文本插值方法，它会自动将我们双向绑定的数据实时显示出来。

```html
<div id="app">
  {{ message }}
</div>
```

　　在 Mustache 语法中，除了简单的绑定属性值外，还可以使用 JavaScript **表达式**进行简单的运算、三元运算符等，且必须为表达式。

```html
<div id="app">
  {{ number/10 }}
  {{ if ? '确定' : '取消' }}
</div>
<script>
    var app = new Vue({
      el: '#app',
      data: {
        number: 100,
        isOK: false,
      }
    })
</script>
```

　　显示结果以此为：10、取消。

　　**需要注意的是，Vue只支持单个表达式，不支持语句和流控制。**

```html
<!-- 错！这是语句，不是表达式 -->
  {{ number/10 }}
<!-- 错！这是流控制，不是表达式 -->
  {{ if ? '确定' : '取消' }}
```

#### 2. 我们看看脚本里做了什么事。

　　**一个 Vue 应用由一个通过 new Vue 创建的根 Vue 实例，以及可选的嵌套的、可复用的组件树组成。**

```html
var app = new Vue({
  // 选项
})
```

　　如上示例，便是通过[构造函数](http://www.baidu.com)`new Vue`创建的**根Vue实例**，而变量`app`就代表了这个Vue实例。当创建一个 Vue 实例时，你可以传入一个选项对象。接下来就要用到选项来创建你想要的行为。

> 作为参考，你也可以在[API 文档](https://cn.vuejs.org/v2/api/#选项-DOM)中浏览完整的选项列表，包含数据、DOM、生命周期钩子、资源、组合等。


```html
var app = new Vue({
    el: '#app',
    data: {
      message: 'Hello World!'
    }
})
```

1. 首先在实例内必不可少的一个选项就是`el`。`el`绑定视图容器，多用于指定页面中已存在的DOM元素来挂载Vue实例，姑且理解为"作用域"。

　　我们可以通过 `app.$el` 来访问该元素：`console.log(app.$el)` 

2. 另一个选项Data，作为Vue 实例的数据对象，姑且称为"元数据"。**对象必须是纯粹以键值对(key/value)组成的对象**。

　　我们可以通过 `app.$data` 访问原始数据对象：`console.log(app.$el)`

> Vue 实例也代理了 data 对象上所有的属性，因此访问 app.message 等价于访问 app.$data.message。

> Vue 将会递归将 data 的属性转换为 getter/setter，从而让 data 的属性能够**响应数据变化**。

<h3 id="B2">内置指令</h3>

　　概念：指令（Directives）是 vue 自定以 `v-` 开头的**自定义属性**，每个不同的属性都有各自不同的意义和功能。它绑定一个表达式，并就并将一些特性应用到DOM上，其主要职责就是当其表达式的值改变时，相应将某些行为应用到DOM上。

　　语法：v-指令名 = “表达式判断或者是业务模型中属性名或者事件名”
    
　　**官网API：https://cn.vuejs.org/v2/api/#指令**
   
* [数据渲染](#Directives1)：{{ Mustache }}、v-text、v-html、v-pre、v-model、v-for

* [条件渲染](#Directives2)：v-show、v-if、v-else、v-else-if

* [特殊指令](#Directives3)：v-cloak、v-once

* [绑定、监听、语法糖](#Directives4)：v-bind、v-on

<h4 id='Directives1'>1、数据渲染</h4>

```html
<div id="app">
  <p>{{ title1 }}{{ title2 }}</p>
  <p v-pre>{{ 跳过编译，显示原始  Mustache 标签}}</p>
  <p v-text="textContent"></p>
  <div v-html="innerHTML"></div>
  <div id="todoList">
    <p>商品列表</p>
    <ul>
      <li v-for="item in items">{{ item.message }}</li>
    </ul>
  </div>
  <label>留言：</label><input v-model="message" placeholder="edit me">
  <p>留言内容: {{ message }}</p>
</div>
<script>
var app = new Vue({
  el: '#app',
  data: {
    title1: 'Hello',
    title2: 'World',
    textContent: 'What is Vue.js?',
    innerHTML: '<b>Vue is a progressive framework for building user interfaces.</b>',
    message: '',
    items: [
      { message: 'iponeX' },
      { message: 'ipone7' },
      { message: 'ipone6s' },
      { message: 'iponeSE' },
      { message: 'MacBook' },
    ]
  }
})
</script>
```

> 注意事项

* 实际开发中，v-text方法输出文本内容(渲染模板)会给用户更友好的方式。

* 在网站上动态渲染任意 HTML 是非常危险的，因为容易导致 XSS 攻击。只在可信内容上使用 v-html，永不用在用户提交的内容上。

* 除了v-model其他皆是单向数据绑定。数据对象上的值改变，插值会发生变化，但是当插值发生变化并不会影响数据对象的值。

<h4 id='Directives2'>2、条件渲染</h4>

```html
<div id="app">
  <p v-show="showTrue">{{ title }}</p>
  <!-- v-show="!showTrue" 与 showFalse 相等 -->
  <p v-show="showFalse">{{ title }}</p>
  <div v-if="isOK">
	<p v-if="type === 'A'">A</p>
	<p v-else-if="type === 'B'">B</p>
	<p v-else-if="type === 'C'">C</p>
	<p v-else>Not A/B/C</p>
  </div>
</div>
<script>
var app = new Vue({
  el: '#app',
  data: {
    showTrue: true,
    showFalse: false,
    isOK: true,
    type: "B",
    title: 'Hello World',
  }
})
</script>
```

<h4 id='Directives3'>3、特殊指令</h4>

```html
<style>
    [v-cloak] {
      display: none;
    }
</style>
<div id="app" v-cloak>
  <p>{{ title }}</p>
 <span v-once>This will never change: {{msg}}</span>
</div>
<script>
var app = new Vue({
  el: '#app',
  data: {
    title: 'Hello World',
    msg: '我只渲染一次，永不更改！',
  }
})
</script>
```

<h4 id='Directives4'>4、绑定、监听、语法糖</h4>

* 属性绑定：v-bind

　　作用：动态更新HTML元素上的属性，比如id、class等。

* 事件监听：v-on

　　作用：绑定事件监听器，诸如键盘事件、点击事件等。

* 语法糖：是指在不影响功能的情况下，添加某种方法实现同样的效果，从而方便程序开发。姑且称为"缩写方式"

例如：

指令  | 语法糖(缩写)
------------- | -------------
v-bind:src  | :src
v-on:click  | @click

```html
<style>
.ConLay{
  width: 100px;
}
</style>
<div id="app">
  <!--bind绑定-->
  <img v-bind:src="imageSrc" v-bind:class="styleClass">
  <!--bind绑定  缩写(语法糖)-->
  <img :src="imageSrc" :class="styleClass">
  <!--监听事件-->
  <button v-on:click="btn">监听事件</button>
  <!--监听事件 缩写-->
  <button @click="btn">监听事件</button>
</div>
<script>
var app = new Vue({
  el: '#app',
  data: {
    title: 'Hello World',
    imageSrc: 'https://cn.vuejs.org/images/logo.png',
    styleClass :'ConLay'
  },
  methods: {
    btn: function (event) {
      alert('事件监听触发成功')
    }
  }
})
</script>
```

<h3 id="B3">计算属性</h3>

　　模板内的表达式非常便利，但是设计它们的初衷是用于简单运算的。在模板中放入太多的逻辑会让模板过重且难以维护。例如：

```html
<div id="example">
  {{ message.split('').reverse().join('') }}
</div>
```

　　在这个地方，模板不再是简单的声明式逻辑。你必须看一段时间才能意识到，这里是想要显示变量 message 的翻转字符串。当你想要在模板中多次引用此处的翻转字符串时，就会更加难以处理。

　　所以，对于任何复杂逻辑，你都应当使用**计算属性**。

```html
<div id="example">
  <p>Original message: "{{ message }}"</p>
  <p>Computed reversed message: "{{ reversedMessage }}"</p>
</div>
<script>
var app = new Vue({
  el: '#example',
  data: {
    message: 'Hello'
  },
  computed: {
    // 计算属性的 getter
    reversedMessage: function () {
      // `this` 指向 app 实例
      return this.message.split('').reverse().join('')
    }
  }
})
</script>
```

结果：

Original message: "Hello"

Computed reversed message: "olleH"

<h3 id="B4">组件</h3>


#### 组件基础

> 随着模块化开发的理念越来越被开发者所重视，如何快速高效的开发项目成为了开发中所要注意的重点。在vue.js中组件系统作为一个重要的概念，它提供的组件可以独立、重复的使用来构建大型的应用。组件可以扩展HTML元素，封装可重用的HTML代码，我们可以将组件看作自定义的HTML元素。

* 组件使用步骤

1. 使用 Vue.extend()创建组件构造器

2. 使用 Vue.componnet()注册组件

3. 在 Vue的实例作用域范围内使用组件

```html
<div id="app">
    <my-component></my-component>
</div>
<script>
    // 创建组件构造器
    var myComponent = Vue.extend({
        template: '<div>this is a component!</div>'
    });
    // 全局注册组件
    Vue.component('my-component', myComponent)

    var app = new Vue({
        el: '#app'
    })
</script>
```

#### 组件通讯

组件通讯包括：父子组件间的通信和兄弟组件间的通信。在组件化系统构建中，组件间通信必不可少的。

子组件调用父组件：子组件通过 $parent 获得父组件，通过 $root 获得最上层的组件。

父组件直接获取子组件属性或方法：给要调用的子组件起个名字。将名字设置为子组件 ref 属性的值。父组件中通过 $refs.组件名 来获得子组件，也就可以调用子组件的属性和方法了。父组件通过 $children 可以获得所有直接子组件（父组件的子组件的子组件不是直接子组件）。需要注意 $children 并不保证顺序，也不是响应式的。

Bus中央通信：

目前中央通信是解决兄弟间通信，祖父祖孙间通信的最佳方法，不仅限于此，也可以解决父组件子组件间的相互通信。如下图：

![](https://segmentfault.com/img/bVRJMZ?w=587&h=466)

各组件可自己定义好组件内接收外部组件的消息事件即可，不用理会是哪个组件发过来；而对于发送事件的组件，亦不用理会这个事件到底怎么发送给我需要发送的组件。

先设置Bus，组件内监听事件，最终发送事件的组件，Bus中央通信的方案各种情况下都可用，比较方便，具体内在原理后续更新说明。

<h3 id="B5">生命周期</h3>

官网API：https://cn.vuejs.org/v2/api/#实例方法-生命周期

* 生命周期钩子

1. beforeCreate

　　Vue实例app数据未初始化，包括app.props，app.methods,app.data,app.el等，因此这时不能获取到实例上的任何属性。

```javascript
var app = new Vue({
    el: '#app',
    data: {
      message : "Welcome Vue"
    },
    beforeCreate: function () {
      console.log(this.$el);      //undefined
      console.log(this.$data);    //undefined
      console.log(this.message);  //undefined
    }
});
```

2. created

   此时app上的数据app.data,app.message已初始化，但是挂载点this.$el并未初始化。

```javascript
var app = new Vue({
    el: '#app',
    data: {
      message : "Welcome Vue"
    },
    beforeCreate: function () {
      console.log(this.$el);      //undefined
      console.log(this.$data);    //undefined
      console.log(this.message);  //undefined
    },
    created: function () {
      console.log(this.$el);      //undefined
      console.log(this.$data);    //[object Object]  =>  已被初始化
      console.log(this.message);  //Welcome Vue      =>  已被初始化
    },
});
```

3. beforeMount

   此阶段获取挂载点this.$el，其余和created相同。

```javascript
var app = new Vue({
    el: '#app',
    data: {
      message : "Welcome Vue"
    },
    beforeCreate: function () {
      console.log(this.$el);      //undefined
      console.log(this.$data);    //undefined
      console.log(this.message);  //undefined
    },
    created: function () {
      console.log(this.$el);      //undefined
      console.log(this.$data);    //[object Object]  =>  已被初始化
      console.log(this.message);  //Welcome Vue      =>  已被初始化
    },
    beforeMount: function () {
      console.log(this.$el);      //已被初始化，内容为： [object HTMLDivElement]，即HTML模板
      console.log(this.$data);    //[object Object]  =>  已被初始化
      console.log(this.message);  //Welcome Vue      =>  已被初始化
    },
});
```

4. mounted

   此阶段页面挂载点已被初始化。

```javascript
var app = new Vue({
    el: '#app',
    data: {
      message : "Welcome Vue"
    },
    beforeCreate: function () {
      console.log(this.$el);      //undefined
      console.log(this.$data);    //undefined
      console.log(this.message);  //undefined
    },
    created: function () {
      console.log(this.$el);      //undefined
      console.log(this.$data);    //[object Object]  =>  已被初始化
      console.log(this.message);  //Welcome Vue      =>  已被初始化
    },
    beforeMount: function () {
      console.log(this.$el);      //已被初始化，内容为： [object HTMLDivElement]，即HTML模板
      console.log(this.$data);    //[object Object]  =>  已被初始化
      console.log(this.message);  //Welcome Vue      =>  已被初始化
    },
    mounted: function () {
      console.log(this.$el);      //已被初始化，内容为： [object HTMLDivElement]，即页面元素
      console.log(this.$data);    //[object Object]  =>  已被初始化
      console.log(this.message);  //Welcome Vue      =>  已被初始化
    },
});
```

5. beforeUpdate

   在将this.message = ‘update’后，beforeUpdate中会看到this.message的值变了，但是页面并没有更新。

6. updated

   改变this.message的值后，会在updated后更新页面。但是在updated中更新app.data数据，不会提现到页面上来。

7. activated

　　keep-alive 组件激活时调用。

8. deactivated

　　keep-alive 组件停用时调用。

9. beforeDestroy

　　实例销毁之前调用。在这一步，实例仍然完全可用。

　　在methods中销毁：

```javascript
var app = new Vue({
    el: '#app',
    data: {
      message : "Welcome Vue"
    },
    methods:{
      destroy() {
        app.$destroy();
      }
    }
});
```

10. destroyed

　　Vue 实例销毁后调用。调用后，Vue 实例指示的所有东西都会解绑定，所有的事件监听器会被移除，所有的子实例也会被销毁。

* * *
<h2 id="C">进阶篇</h2>

### 1、Vue工程构建 (搭脚手架)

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


### 2、网络通讯请求后台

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

* * *
<h2 id="D">实战篇</h2>
