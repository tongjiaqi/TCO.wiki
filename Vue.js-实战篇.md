# Vue.js 实战篇

**Vue，是一个MVVM框架，一套构建用户界面的渐进式框架。**

Author：佟佳奇

编程环境：NodeJS、Git、Google Chrome

开发工具：HBuilder

***

* Vue UI框架 [Vue UI 框架对比 elementUI VS iview](https://www.jianshu.com/p/5cee11d69b70)

  * [elementUI](http://element-cn.eleme.io/#/zh-CN)

  * [iview](https://www.iviewui.com/)



* 开发问题

***

开发问题

vue-cli：请求跨域问题

解决：在webpack内配置proxyTable

修改文件：/config/index.js

```javascript
dev: {
    proxyTable: {
      '/api': {
        //设置你调用的接口域名和端口号 别忘了加http
        target: 'http://40.00.100.100:3002/',
        changeOrigin: true,
        pathRewrite: {
          '/api': '/'
          //这里理解成用‘/api’代替target里面的地址，后面组件中我们掉接口时直接用api代替
          //比如我要调用'http://40.00.100.100:3002/user/add'，直接写‘/api/user/add’即可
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
上一篇: [Vue进阶篇](https://github.com/tongjiaqi/Training-Course-Outline/wiki/Vue.js-%E8%BF%9B%E9%98%B6%E7%AF%87)

[返回目录](https://github.com/tongjiaqi/Training-Course-Outline/wiki/%E5%89%8D%E7%AB%AF%E6%A1%86%E6%9E%B6) 