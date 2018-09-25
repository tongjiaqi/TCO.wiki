# Vue.js 基础篇

**Vue，是一个MVVM框架，一套构建用户界面的渐进式框架。**

Author：佟佳奇

编程环境：NodeJS、Git、Google Chrome

开发工具：HBuilder

***

<h2 id="menu">Content 目录</h2>

*   [Hello World](#B1)
    *  结构分析
*   [内置指令](#B2)
    *  数据渲染
    *  条件渲染
    *  特殊指令
    *  绑定、监听、语法糖
*   [计算属性](#B3)
*   <s>过滤器</s>
*   [组件详解](#B4)
    *  组件与复用
    *  组件通讯
*   [实例](#B5)
    *  TodoList 留言板
    *  ToduList 任务管理应用、待办列表
*   [生命周期](#B6)
    *  生命周期钩子
* * *

<h2 id="B1">Hello World</h2>

　　学习任何一种框架，实现一个Hello World应用，是最快了解该框架特性的途径。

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
  {{ isOK ? '确定' : '取消' }}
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


[返回目录](#menu)

***

<h2 id="B2">内置指令</h2>

　　概念：指令（Directives）是 vue 自定以 `v-` 开头的**自定义属性**，每个不同的属性都有各自不同的意义和功能。它绑定一个表达式，并就并将一些特性应用到DOM上，其主要职责就是当其表达式的值改变时，相应将某些行为应用到DOM上。

　　语法：v-指令名 = “表达式判断或者是业务模型中属性名或者事件名”
    
　　**官网API：https://cn.vuejs.org/v2/api/#指令**
   
* [数据渲染](#Directives1)：{{ Mustache }}、v-text、v-html、v-pre、v-model、v-for

* [条件渲染](#Directives2)：v-show、v-if、v-else、v-else-if

* [特殊指令](#Directives3)：v-cloak、v-once

* [绑定、监听、语法糖](#Directives4)：v-bind、v-on

<h3 id='Directives1'>1、数据渲染</h3>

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

<h3 id='Directives2'>2、条件渲染</h3>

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

<h3 id='Directives3'>3、特殊指令</h3>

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

<h3 id='Directives4'>4、绑定、监听、语法糖</h3>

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

[返回目录](#menu)

***

<h2 id="B3">计算属性</h2>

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

[返回目录](#menu)

***

<h2 id="B4">组件</h2>

　　**组件(Component)是Vue.js最核心的功能**

### 1、为何要使用组件

业务场景：

![](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/TIMS.png)

编程问题：

　　一个简易聊天界面内有一些标准控件，如关闭按钮、输入框、发送按钮等，有的同学就要问了...

　　乙：有什么难的不就是几个div，input吗，为什么非要用到组件呢。

　　甲：好，现在需求升级，比如说这几个控件再别的地方要用到。

　　乙：没问题，复制粘贴呗。

　　甲：那如果输入框要带数据验证，按钮的图标支持自定义呢？

　　乙：这样用JavaScript封装后一起复制吧。

　　甲：等项目完结，产品经理说，所有使用输入框的都需要改成回车键提交。

　　乙：好吧，给我一点时间，我一个个加上去。

　　上面的需求虽然有些变态，但却在业务中很常见，那就是一些组件、功能的复用。没错，Vue.js的组件就是提高重用性的，让代码可复用。使用Vue组件，再也不用怕产品经理的奇葩需求了。

> 随着模块化开发的理念越来越被开发者所重视，如何快速高效的开发项目成为了开发中所要注意的重点。在vue.js中组件系统作为一个重要的概念，它提供的组件可以独立、重复的使用来构建大型的应用。组件可以扩展HTML元素，封装可重用的HTML代码，我们可以将组件看作自定义的HTML元素。

### 2、组件用法

   在使用组件之前，确保已经建立好(根)实例，然后注册组件，之后才能调用，注册组件有两种方式，全局注册与局部注册。

   #### 全局注册

    <div id="app">
      <my-component></my-component>
    </div>

    <script>
      Vue.component('my-component',{
        // 选项
        template:"<p>来自全局组件的内容</p>"
      })
      var app = new Vue({
        el:'#app'
      })
    </script>

　　my-component 就是注册的组件自定义标签名称，推荐使用小写加减号分割的形式命名。

　　要在父实例中使用这个组件，必须要在实例创建前注册，之后就可以用<my-component></my-component>的形式来使用组件，在组件选项中添加template就可以显示内容了。

　　注意template的DOM结构必须被一个元素包含也就是html标签，否则无法渲染。

　　最后渲染的结果是

    <div id="app">
      <p>来自全局组件的内容</p>
    </div>

#### 局部注册

　　在Vue实例中，使用components选项可注册局部组件，注册后的组件只有在该实例作用域下有效。组件中还可再次使用components选项，达到组件嵌套的作用，示例代码如下。

    <div id="app">
     <my-component></my-component>
    </div>

    <script>
      var Child = {
        template:'来自局部组件的内容'
      }
      var app = new Vue({
        el:'#app',
        components: {
         "my-component": Child
        }
      })
    </script>

#### 组件通讯

父子组件通讯

扼要：props down, events up

描述：父组件通过 props 向下传递数据给子组件，子组件通过 events 给父组件发送。


兄弟组件通讯

扼要：new vue

描述：都引入一个新的vue实例，然后通过分别调用这个实例的事件触发和监听来实现通信和参数传递。

[返回目录](#menu)

***

<h2 id="B5">实例</h2>

**ToduList 留言板**

最终效果如下：

![listEasy](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/listEasy.gif)

```html
<template>
<div id="listEasy">
    <input 
      type="text" 
      v-model="inputVal" 
      v-on:keyup.enter="Btn" 
      placeholder="按回车键也可以提交哦"/>
    <button @click="Btn">提交</button>
    <ul>
      <li v-for="item in list">{{item}}</li>
    </ul>
</div>
</template>
<script>
export default {
    name: 'listEasy',
    data: () => ({
      inputVal: '',
      list: []
    }),
    methods: {
      Btn() {
        this.list.push(this.inputVal);
        this.inputVal = '';
      }
    }
}
</script>
```

**ToduList 任务管理应用、待办列表**

麻雀虽小，五张俱全。涉及到了组件化、双向绑定、自定义事件的触发与监听、计算属性等概念。

课下任务：自行补充删除、编辑、时间等功能

最终效果如下：

![todolist](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/Vue/todolist.gif)

组件设计

    +-----------------------+
    |                       |
    |  +-----------------+  |
    |  |    Todo Add     |  |
    |  +-----------------+  |
    |  +-----------------+  |
    |  |                 |  |
    |  |    Todo List    |  |
    |  |+---------------+|  |
    |  ||   Todo Item   ||  |
    |  |+---------------+|  |
    |  |+---------------+|  |
    |  ||   Todo Item   ||  |
    |  |+---------------+|  |
    |  |+---------------+|  |
    |  ||   Todo Item   ||  |
    |  |+---------------+|  |
    |  |                 |  |
    |  +-----------------+  |
    |                       |
    +-----------------------+

构建页面，组件准备如下：

* TodoAdd ：输入框及添加按钮
* TodoList：任务列表，里面有每个任务清单(Todo Item)

实现流程：在TodoList组件中引入TodoAdd

目录：`src/components/TodoAdd.vue`

```html
<template>
  <div id="addTodo">
    <input type="text" name="" class="input" value="" v-model="todo" @keyup.enter="addTodo">
    <button type="button" name="button" @click="addTodo">添加</button>
  </div>
</template>
<script>
export default {
  name: 'addTodo',
  data: () => ({
    todo: ''
  }),
  methods: {
    addTodo() {
      if(this.todo) {
        this.$emit('add', this.todo)
        this.todo = ''
      } else {
        alert('内容不能为空')
      }
    }
  }
}
</script>
<style scoped>
.input {
  min-width: 200px;
}
</style>
```

目录：`src/components/TodoList.vue`

```html
<template>
  <div id="todoList">
    <h1>Todo List</h1>
    <todo-add v-on:add="addTodo"></todo-add>
    <ul class="todos">
      <li v-for="todo, index in todos" class="todo">
        <input type="checkbox" name="" value="" :checked="todo.isCompleted" @click="completed(index)">
        <span :class="todo.isCompleted ? 'completed' : ''" @click="completed(index)">
          <em>{{ index }}.</em>{{ todo.text }}
    	</span>
      </li>
    </ul>
    <div>
      <p v-show="todos.length === 0">请添加待办事项</p>
      <p v-show="todos.length !== 0">
共 <strong>{{ todos.length }}</strong> 个待办事项。{{ completedCounts }} 个已完成，{{ notCompletedCounts }} 个未完成。
      </p>
    </div>
  </div>
</template>
<script>
import TodoAdd from './TodoAdd.vue'
export default {
  name: 'TodoList',
  components: {
    TodoAdd
  },
  data: () => ({
    todos: []
  }),
  computed: {
    completedCounts() {
      return this.todos.filter(item => item.isCompleted).length
    },
    notCompletedCounts() {
      return this.todos.filter(item => !item.isCompleted).length
    }
  },
  methods: {
    completed(index) {
      this.todos[index].isCompleted = !this.todos[index].isCompleted
    },
    addTodo(todo) {
      this.todos.push({
        text: todo,
        isCompleted: false
      })
    }
  }
}
</script>
<style scoped>
#todoList {
  margin: 0 auto;
  max-width: 350px;
}
.todos li {
  list-style: none;
}
.todo {
  text-align: left;
  cursor: pointer;
}
.completed {
  text-decoration: line-through;
}
</style>
```

[返回目录](#menu)

***

<h3 id="B6">生命周期</h3>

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
      // !! 注意 mounted 有缺陷，
      // 不保证实例已插入文档，如果你希望等到整个视图都渲染完毕；
      // 需要在该函数体包含 $nextTick 即可保证实例已完全插入。
      this.$nextTick(function () {
          console.log(this.$el);      //已被初始化，内容为： [object HTMLDivElement]，即页面元素
          console.log(this.$data);    //[object Object]  =>  已被初始化
          console.log(this.message);  //Welcome Vue      =>  已被初始化
      })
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

***

上一篇: [Vue入坑](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E5%85%A5%E5%9D%91%E7%AF%87)

[返回大纲](https://github.com/tongjiaqi/Training-Course-Outline/wiki/%E5%89%8D%E7%AB%AF%E6%A1%86%E6%9E%B6) 

下一篇: [Vue进阶篇](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E8%BF%9B%E9%98%B6%E7%AF%87)