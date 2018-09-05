# NodeJS攻略

打上标签：全栈，后端，解析器，跨平台(浏览器，桌面应用'exe'，移动端应用)。

安装：[Nodejs LTS](https://nodejs.org/en/) 

检测：命令行(cmd)执行 `node -v` , 如果输出版本号，代表安装成功

## Hello World

创建NodeJS项目，并在目录中创建helloworld.js

helloworld.js

```javascript
  console.log('Hello World')
```

进入目录，命令行(cmd)执行 

```cmd
 node helloworld.js
```

正常的话，就会在终端输出 Hello World


helloworld.gif ( ↓ 图片过大，建议保存到本地进行高清查看 )

![HelloWorld](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/NodeJS/HelloWorld.gif)


## 搭建 NodeJS Web 应用

### 模块分析

* 我们需要提供Web页面，因此需要一个HTTP服务器

* 对于不同的请求，根据请求的URL，我们的服务器需要给予不同的响应，因此我们需要一个路由，用于把请求对应到请求处理程序（request handler）

* 当请求被服务器接收并通过路由传递之后，需要可以对其进行处理，因此我们需要最终的请求处理程序

* 路由还应该能处理POST数据，并且把数据封装成更友好的格式传递给请求处理入程序，因此需要请求数据处理功能

* 我们不仅仅要处理URL对应的请求，还要把内容显示出来，这意味着我们需要一些视图逻辑供请求处理程序使用，以便将内容发送给用户的浏览器

* 最后便是业务功能的处理了

### 构建模块

## 服务器模块

　　初学者注意！网上教程多半都是业务层跟服务层混放一起，如果写项目是万万不可取的

　　铭记！保持代码可读性、代码分离，初学者最好搭建一个简易的MVC框架，避免后面学习时遇到瓶颈，不要只光顾眼前实现模块。

根目录下创建文件：server.js

```javascript
var http = require("http");
http.createServer(function(request, response) {
  response.writeHead(200, {"Content-Type": "text/plain"});
  response.write("Hello World");
  response.end();
}).listen(8888);
```

Node 执行
```cmd
   node server.js
```

