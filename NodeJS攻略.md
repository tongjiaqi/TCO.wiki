# NodeJS攻略

<h2 id="menu">目录</h2>

+ [前言](#introduction)
+ [Hello World](#helloWorld)
+ [搭建 NodeJS Web 应用解读](#nodejs_web)
+ [快速创建 NodeJS Web 应用](#go_nodejs)
    * [框架及工具类](#go_nodejs)
    * [Express-Generator](#go_nodejs)
    * [Koa-Generator](#go_nodejs)

<h2 id="introduction">前言</h2>

打上标签：全栈，后端，解析器，跨平台(浏览器，桌面应用'exe'，移动端应用)。

安装：[Nodejs LTS](https://nodejs.org/en/) 

检测：命令行(cmd)执行 `node -v` , 如果输出版本号，代表安装成功

[返回目录](#menu)
***

<h2 id="helloWorld">Hello World</h2>

创建NodeJS项目，并在目录中创建helloworld.js

helloworld.js

```javascript
  console.log('Hello World')
```

windows快捷命令，快速新建文件夹并编写内容
```cmd
  echo "hello world">helloworld.js
```

进入目录，命令行(cmd)执行 

```cmd
 node helloworld.js
```

正常的话，就会在终端输出 Hello World

helloworld.gif ( ↓ 图片过大，建议保存到本地进行高清查看 )

![HelloWorld](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/nodeJS/Hello.gif)

[返回目录](#menu)
***

<h2 id="nodejs_web">搭建 NodeJS Web 应用解读</h2>

* 我们需要提供Web页面，因此需要一个HTTP服务器

* 对于不同的请求，根据请求的URL，我们的服务器需要给予不同的响应，因此我们需要一个路由，用于把请求对应到请求处理程序

* 当请求被服务器接收并通过路由传递之后，需要可以对其进行处理，因此我们需要最终的请求处理程序

* 路由还应该能处理POST数据，并且把数据封装成更友好的格式传递给请求处理入程序，因此需要请求数据处理功能

* 我们不仅仅要处理URL对应的请求，还要把内容显示出来，这意味着我们需要一些视图逻辑供请求处理程序使用，以便将内容发送给用户的浏览器

* 最后便是业务功能的处理了

[返回目录](#menu)
***

<h2 id="go_nodejs">快速创建 NodeJS Web 应用</h2>

### 准备工作

环境：NodeJS

框架：express、koa

工具类：

> 通过应用生成器工具类可以快速创建一个应用的骨架

　　Express-Generator，框架express的快速生成器，需要全局安装

　　Koa-Generator，框架koa的快速生成器，需要全局安装

```javascript
  //Express Generator安装示范
  npm install express-generator -g
  //koa-generator 安装示范
  npm install koa-generator -g
```

工具类使用方法：

　　[express-generator](#express-generator)

　　[koa-generator](#koa-generator)

<h3 id="express-generator">express-generator</h3>


命令行

```javascript
  //说明命令，列出所有可用的命令行选项
  express -h
  //搭建命令
  express --view=pug
  //安装依赖并运行
  //运行命令
  npm start
```

<h3 id="koa-generator">koa-generator</h3>

命令行

```javascript
  //说明命令，列出所有可用的命令行选项
  koa2 -h
  //搭建命令，obj是你的项目名，非必填项，为空则不新建文件夹，以根目录为主搭建项目。
  koa2 obj
  //安装依赖并运行
  npm i && npm start
```

[返回目录](#menu)
***

