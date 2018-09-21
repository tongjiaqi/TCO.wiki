# WEB项目部署与维护

+ [webpack4](#webpack)
    * 入门教程
    * 迭代指南
+ [SVN](#svn)
    * 客户端
    * 服务端
+ [Github](#github)
    * 项目部署(创建、上传、修改、删除)
    * 搭建博客

<h2 id="webpack">webpack4</h2>

环境：node V8.9.4以上版本 ( webpack4 不再支持 node4 以下的版本)

说明：具体更新说明可见[webpack4更新日志](https://github.com/webpack/webpack/releases/tag/v4.0.0)

用途：

1. 一个是作为打包器的存在

　　ts、sass等文件转译，代码压缩，自动补充兼容浏览器前缀等

2. 一个是作为服务器的存在

　　实际开发中，需要手机或其它设备如ipad即时访问该服务器

鸡肋：webpackV4中的0配置概念，只适用于练习，对于开发项目来说缺少必要的内置依赖。

<h3 id="wp1">使用webpack4简易打包</h3>

**1. 创建项目目录，并通过以下的脚本命令来建立初始化文件**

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

**2. 配置mode指定环境(V4重大突破)**

> webpack一直以来最饱受诟病的就是其配置门槛极高，配置内容复杂而繁琐，容易让人从入门到放弃，而它的后起之秀如rollup，parcel等均在配置流程上做了极大的优化，做到开箱即用，webpack在V4中应该也从中借鉴了不少经验来提升自身的配置效率。

修改生成的 `package.json` 文件的 `scripts` 字段

```json
"scripts": {
  "dev": "webpack --mode development", 
  "build": "webpack --mode production"
}
```
    development：将侧重于功能调试和优化开发体验，简称开发环境
    production ：将侧重于模块体积优化和线上部署，简称生产环境/发布环境

　　执行打包，终端输入：`npm run dev` 或 `npm run build`

**3. 补充webpack参数**

修改 `package.json` 文件的 `scripts` 字段

```json
"scripts": {
  "dev": "webpack --mode development --watch --progerss --display-modules --display-reasons",
  "build": "webpack --mode production --progerss --display-modules"
}
```

webpack 指令列表

    --watch：监控文件变化，一旦文件有变化，就重新构建。但默认情况下，watch 选项是禁用的

    --progerss：会出现打包过程，有百分比进度条

    --display-modules：会把所有打包的模块列出来

    --display-reasons：会把打包的原因列出来


### 项目工程构建流程

前提：必看[《使用webpack4简易打包》](#wp1)

核心：`webpack.config.js`

`webpack.config.js` 配置项简介

* module.exports：输出模块

* entry：入口文件配置，Webpack 执行构建的第一步将从 Entry 开始，完成整个工程的打包。

* output：输出结果，在Webpack经过一系列处理并得出最终想要的代码后输出结果，配置项用于指定输出文件夹，默认是./dist。

* module：模块，在Webpack里一切皆模块，Webpack会从配置的Entry开始递归找出所有依赖的模块，最常用的是rules配置项，功能是匹配对应的后缀，从而针对代码文件完成格式转换和压缩合并等指定的操作。

* Loader：模块转换器，用于把模块原内容按照需求转换成新内容，这个是配合Module模块中的rules中的配置项来使用。

* plugins：扩展插件，在Webpack构建流程中的特定时机注入扩展逻辑来改变构建结果或做你想要的事情。(插件API)

* devServer：用于配置开发过程中使用的本机服务器配置，属于webpack-dev-server这个插件的配置项。

简单看下结构

```javascript
module.exports = {
    entry: {},
    output:{},
    module:{},
    plugins:[],
    devServer:{}
}
```

**1. 项目依赖**

　　本身webpack只能打包JS文件，要想让webpack处理更多的文件或者某些拓展功能，必须要有相对应的依赖。

　　依赖列表

    css-loader、style-loader：绑定关系缺一不可，让webpack能够识别css

    extract-text-webpack-plugin：让webpack能够打包css

    html-webpack-plugin：让webpack能够打包html

    webpack-dev-server：用于搭建服务器

    file-loader：解决css等文件中引入图片路径的问题

    url-loader：当图片较小的时候会把图片BASE64编码，大于limit参数的时候还是使用file-loader进行拷贝

    postcss-loader、autoprefixer：绑定关系缺一不可，使CSS自动添加浏览器前缀，用于兼容

    babel-loader、babel-core、babel-preset-env：绑定关系缺一不可，转译es6语法，用于兼容

　　安装依赖语法

    `npm install css-loader style-loader html-webpack-plugin -D`

* 使用npm用install安装css-loader等依赖，并安装到--save-dev中

* 安装多个依赖，每个依赖用空格隔开即可

**2. 创建 `webpack.config.js`**

　　想要依赖生效，只是安装是没有效果的，我们需要启用依赖并加以配置。

　　根目录下新建：`webpack.config.js`

　　完成输出模块小Demo

　　输出单文件

```javascript
module.exports = {
    entry: __dirname + "/src/index.js",
    output: {
        path: __dirname + "/dist",
        filename: "bundle.js"
    }
};
```
　　输出多文件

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

*  __dirname是nodejs的一个全局变量，它指向当前执行脚本所在的目录。

* entry：文件入口

* output：文件输出，指定输出路径path、输出文件名filename


补充结构

```javascript

const path = require('path');
const HtmlWebpackPlugin = require('html-webpack-plugin') // html依赖
const ExtractTextWebapckPlugin = require('extract-text-webpack-plugin') //CSS依赖
const webpack = require('webpack')

module.exports = {
    entry: {
        index: path.resolve(__dirname, 'src', 'index.js'),
        login: path.resolve(__dirname, 'src', 'login.js'),
        vendor:'lodash' // 多个页面所需的公共库文件，防止重复打包带入
    },
    output:{
        publicPath: '/',  //这里要放的是静态资源CDN的地址
        path: path.resolve(__dirname,'dist'),
        filename:'[name].[hash].js'
    },
    module: {
        rules:[
            {
                test: /\.css$/,
                use: ExtractTextWebapckPlugin.extract({
                    fallback: 'style-loader',
                    use: ['css-loader', 'postcss-loader']
                }),
                include: path.join(__dirname, 'src'), //限制范围，提高打包速度
                exclude: /node_modules/
            },
            {
                test: /\.jsx?$/,
                use: {
                    loader: 'babel-loader',
                    query: { //同时可以把babel配置写到根目录下的.babelrc中
                      presets: ['env', 'stage-0'] // env转换es6 stage-0转es7
                    }
                }
            },
            {
                test: /\.(png|jpg|jpeg|gif|svg)/,
                use: {
                  loader: 'url-loader',
                  options: {
                    outputPath: 'images/', // 图片输出的路径
                    limit: 1 * 1024
                  }
                }
            }
        ]
    },
    plugins: [
        
    ],
    devServer: {
        contentBase: path.join(__dirname, "dist"), //静态文件根目录
        port: 3824, // 端口
        host: 'localhost',
        overlay: true,
        compress: false // 服务器返回浏览器的时候是否启动gzip压缩
    }
}

```




<h2 id="svn">SVN</h2>

### SVN 客户端

[HBuilder](http://www.dcloud.io/) SVN插件

安装：打开HBuilder，在菜单栏点击工具一项，点击插件安装，选择SVN然后安装，记住安装后要重启HBuilder

### SVN 服务端

[官网下载](https://www.visualsvn.com/server/download/)

***

<h2 id="github">Github</h2>

项目部署

　　安装客户端：[官网下载](https://desktop.github.com/)

搭建博客

1. 创建一个新的项目(前提拥有github账户，[去注册](https://github.com/))

　　登陆Github账户，[创建项目](https://github.com/new)

　　创建博客Repository name格式必须为`<username>.github.io`，其中`<username>`替换成你的github账户名

　　例如：tongjiaqi.github.io

![githubIO.png](https://github.com/tongjiaqi/images/blob/master/Training-Course-Outline/web/githubIO.png)

　　接下来的操作与正常创建项目一样，简单描述(Description)比如"佟佳奇的博客"，然后直接点`Create repository`按钮即可。

2. 上传主文件`index.html`

　　克隆项目到本地，然后进入到本地项目中创建index.html，内容就是你想展示的页面，最后提交到github就可以了