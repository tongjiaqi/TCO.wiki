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

创建项目流程

1. 新建项目文件

2. 快速构建 `package.json` 文件

　　`npm init -y`

3. 局部安装webpack4

　　`npm i webpack webpack-cli --save-dev`

4. 配置mode指定环境(webpack4重大突破)

　　修改 `package.json` 文件的 `scripts` 字段

```json
"scripts": {
  "dev": "webpack --mode development",
  "build": "webpack --mode production"
}
```












<h2 id="svn">SVN</h2>

### SVN 客户端

[HBuilder](http://www.dcloud.io/) SVN插件

安装：打开HBuilder，在菜单栏点击工具一项，点击插件安装，选择SVN然后安装，记住安装后要重启HBuilder

### SVN 服务端

[官网下载](https://www.visualsvn.com/server/download/)
