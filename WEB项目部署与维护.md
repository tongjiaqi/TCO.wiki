# WEB项目部署与维护

+ [webpack4](#webpack)
    * 入门教程
    * 迭代指南
+ [SVN](#svn)
    * 客户端
    * 服务端

<h2 id="webpack">webpack4</h2>

环境：node V8.9.4以上版本 ( webpack4 不再支持 node4 以下的版本)

说明：具体更新说明可见[webpack4更新日志](https://github.com/webpack/webpack/releases/tag/v4.0.0)

用途：

1. 一个是作为打包器的存在

　　ts、sass等文件转译，代码压缩，自动补充兼容浏览器前缀等

2. 一个是作为服务器的存在

　　实际开发中，需要手机或其它设备如ipad即时访问该服务器

鸡肋：webpackV4中的0配置概念，只适用于练习，对于开发项目来说缺少必要的内置依赖。

### 创建项目流程

**1. 首先创建项目目录，并通过以下的脚本命令来建立初始化文件**

```cmd

  //进入你的项目目录
  cd webpackDemo

  //初始化Npm,并快速构建package.json文件
  npm init -y

  //安装webpack，-D 同等于 --save-dev
  npm i webpack webpack-cli -D

  //创建src目录、并在src目录下新建index.js文件
  mkdir src && cd src && cd.>index.js
```

**2. 修改生成的package.json文件，配置mode指定环境(V4重大突破)**

> webpack一直以来最饱受诟病的就是其配置门槛极高，配置内容复杂而繁琐，容易让人从入门到放弃，而它的后起之秀如rollup，parcel等均在配置流程上做了极大的优化，做到开箱即用，webpack在V4中应该也从中借鉴了不少经验来提升自身的配置效率。

　　修改 `package.json` 文件的 `scripts` 字段

```json
"scripts": {
  "dev": "webpack --mode development", 
  "build": "webpack --mode production"
}
```
    development：将侧重于功能调试和优化开发体验，简称开发环境
    production ：将侧重于模块体积优化和线上部署，简称生产环境/发布环境

**3. 配置webpack4参数**

　　修改 `package.json` 文件的 `scripts` 字段

```json
"scripts": {
  "dev": "webpack --mode development --watch --progerss --display-modules --display-reasons",
  "build": "webpack --mode production --progerss --display-modules"
}
```
    --watch：监控文件变化，一旦文件有变化，就重新构建。但默认情况下，watch 选项是禁用的

    --progerss：会出现打包过程，有百分比进度条

    --display-modules：会把所有打包的模块列出来

    --display-reasons：会把打包的原因列出来

**4. 安装常用依赖**

　　依赖列表

    css-loader、style-loader：绑定关系缺一不可，使webpack可以处理css文件

    html-webpack-plugin：绑定关系缺一不可，使webpack可以处理html文件

    webpack-dev-server：用于搭建服务器

    postcss-loader、autoprefixer：绑定关系缺一不可，使CSS自动添加浏览器前缀，用于兼容

    babel-loader、babel-core、babel-preset-env：绑定关系缺一不可，转译es6语法，用于兼容

　　安装依赖语法

    `npm install css-loader style-loader html-webpack-plugin -D`

* 使用npm用install安装css-loader等依赖，并安装到--save-dev中

* 安装多个依赖，每个依赖用空格隔开即可

**5. 创建 `webpack.config.js`**

　　想要依赖生效，只是安装是没有效果的，我们需要启用依赖并加以配置。

　　再配置之前，我们先来了解下 `webpack.config.js`

　　根目录下新建：`webpack.config.js`

　　输出模块（单文件）

```javascript
module.exports = {
    entry: __dirname + "/src/index.js",
    output: {
        path: __dirname + "/dist",
        filename: "bundle.js"
    }
};
```

　　输出模块（多文件）

```javascript
module.exports = {
  entry: {
    main: './src/index.js',
    login: './src/login.js'
  },
  output: {
    path: __dirname + "/dist",
    filename: '[name].js'
  }
}
```

说明：

* module.exports：输出模块。

*  __dirname是nodejs的一个全局变量，它指向当前执行脚本所在的目录。

* entry：文件入口

* output：文件输出，指定输出路径path、输出文件名filename


<h2 id="svn">SVN</h2>

### SVN 客户端

[HBuilder](http://www.dcloud.io/) SVN插件

安装：打开HBuilder，在菜单栏点击工具一项，点击插件安装，选择SVN然后安装，记住安装后要重启HBuilder

### SVN 服务端

[官网下载](https://www.visualsvn.com/server/download/)
