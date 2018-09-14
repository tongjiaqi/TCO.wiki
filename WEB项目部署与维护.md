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

鸡肋：webpack4的0配置

　　所谓0配置，就是安装好局部的webpack后，使用命令即可打包。

　　webpack功能强大，有很多独特的功能，但其中一个难点是配置文件。

　　webpack团队改变了这一现状：webpack 4默认不需要配置文件！也就是`webpack.config.js`

　　但对于开发项目来说，没有内置必备依赖，并且名字都是定义好的，只能说是鸡肋。

　　不过，出发点是好的，webpack也马上来临V5版本，希望得到改进吧。

用途：

1. 一个是作为打包器的存在

　　ts、SASS等文件转译，代码压缩，自动补充兼容浏览器前缀等

2. 一个是作为服务器的存在

　　实际开发中，需要手机或其它设备如ipad即时访问该服务器

### 创建项目流程

**1. 新建项目文件**

**2. 快速构建 `package.json` 文件**

　　`npm init -y`

**3. 局部安装webpack4**

　　`npm i webpack webpack-cli --save-dev`

**4. 配置mode指定环境(webpack4重大突破)**

　　修改 `package.json` 文件的 `scripts` 字段

```json
"scripts": {
  "dev": "webpack --mode development",
  "build": "webpack --mode production"
}
```

development模式下，将侧重于功能调试和优化开发体验，包含如下内容：

* 浏览器调试工具
* 开发阶段的详细错误日志和提示
* 快速和优化的增量构建机制

production模式下，将侧重于模块体积优化和线上部署，包含如下内容：

* 开启所有的优化代码
* 更小的bundle
* 去除掉只在开发阶段运行的代码
* Scope hoisting和Tree-shaking
* 自动启用uglifyJS对代码进行压缩

**5. 创建文件并以环境运行**

　　根目录新建：src/index.js （必须手建，而dist目录及main.js会自动生成）

　　并增加内容：`console.log("这是入口文件")`

　　终端执行：`npm run build`  /  `npm run dev`

**6. 配置webpack4参数**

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

**7. 安装常用依赖**

　　依赖列表

    (必装) css-loader、style-loader：绑定关系缺一不可，使webpack可以处理css文件

    (必装) html-webpack-plugin：绑定关系缺一不可，使webpack可以处理html文件

    (选装) webpack-dev-server：

    postcss-loader、autoprefixer：绑定关系缺一不可，使CSS自动添加浏览器前缀，用于兼容

    babel-loader、babel-core、babel-preset-env：绑定关系缺一不可，转译es6语法，用于兼容

　　安装依赖语法

    `npm install css-loader style-loader html-webpack-plugin -D`

* 使用npm用install安装css-loader等依赖，并安装到--save-dev中

* 安装多个依赖，每个依赖用空格隔开即可

**8. 创建 `webpack.config.js`**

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
