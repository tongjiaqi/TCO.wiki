
<h2>目录<h/2>

+ MySQL
    * [安装MySQL](#install)
    * [删除MySQL](#delete)
    * [MySQL5.5 命令](#cmd)
+ Navicat

***

<h4 id="install">安装 MySQL5.5</h4>

32位安装包：https://gitee.com/tjq97/templet/blob/master/mysql-essential-5.1.53-win32.msi

64位安装包：https://gitee.com/tjq97/templet/blob/master/mysql-5.5.17-winx64.msi

安装步骤

 **1. 确认安装** 

![确认安装](https://images.gitee.com/uploads/images/2018/1022/102225_08a88284_1646454.png "确认安装.png")

 **2. 同意条款** 

![同意条款](https://images.gitee.com/uploads/images/2018/1022/102359_f60a200a_1646454.png "同意条款.png")

 **3. 选择安装方式** 

![选择安装方式](https://images.gitee.com/uploads/images/2018/1022/102445_1ace0ba4_1646454.png "选择安装方式.png")

 **4. 安装路径** 

![安装路径](https://images.gitee.com/uploads/images/2018/1022/102522_dfcc3dfd_1646454.png "安装路径.png")

![安装路径2](https://images.gitee.com/uploads/images/2018/1022/102557_5711da6d_1646454.png "安装路径2.png")

 **5. 开始安装** 

![开始安装](https://images.gitee.com/uploads/images/2018/1022/102802_78f64c9f_1646454.png "开始安装.png")

 **6. mysql enterprise** 

![mysql enterprise](https://images.gitee.com/uploads/images/2018/1022/102941_4558c2bc_1646454.png "mysql enterprise.png")

![mysql enterprise2](https://images.gitee.com/uploads/images/2018/1022/103026_179f0fb2_1646454.png "mysql enterprise2.png")

![mysql enterprise3](https://images.gitee.com/uploads/images/2018/1022/103247_1a341152_1646454.png "mysql enterprise3.png")

![mysql enterprise4](https://images.gitee.com/uploads/images/2018/1022/103330_7b61b592_1646454.png "1162749-20170510125138285-1313740290.png")

 **7. 选择详细配置** 

![选择详细配置](https://images.gitee.com/uploads/images/2018/1022/103423_b79eea32_1646454.png "选择详细配置.png")

 **8. 选择开发机** 

![选择开发机](https://images.gitee.com/uploads/images/2018/1022/103505_cec1cbe7_1646454.png "选择开发机.png")

 **9. 选择多功能数据库** 

![选择多功能数据库](https://images.gitee.com/uploads/images/2018/1022/103545_284e8220_1646454.png "选择多功能数据库.png")

 **10. 确定 InnoDB Tablespace 路径** 

![确定 InnoDB Tablespace 路径](https://images.gitee.com/uploads/images/2018/1022/103609_93671bea_1646454.png "确定 InnoDB Tablespace 路径.png")

 **11. 连接数量配置** 

![连接数量配置](https://images.gitee.com/uploads/images/2018/1022/103850_98f32456_1646454.png "连接数量配置.png")

 **12. 设置端口号** 

![设置端口号](https://images.gitee.com/uploads/images/2018/1022/103942_9468381b_1646454.png "设置端口号.png")

 **13. 自定义编码集** 

![自定义编码集](https://images.gitee.com/uploads/images/2018/1022/104017_7508a898_1646454.png "自定义编码集.png")

 **13. 服务选择** 

![服务选择](https://images.gitee.com/uploads/images/2018/1022/104050_7be3136b_1646454.png "服务选择.png")

 **14. 设置密码** 

![设置密码](https://images.gitee.com/uploads/images/2018/1022/104121_4614053b_1646454.png "设置密码.png")

 **15. 执行** 

![执行](https://images.gitee.com/uploads/images/2018/1022/104212_3501bced_1646454.png "执行.png")

 **16. 安装** 

![安装](https://images.gitee.com/uploads/images/2018/1022/104220_75e44f5b_1646454.png "安装.png")



<h4 id="delete">删除 MySQL5.5</h4>

1. 控制面板删除 Mysql

2. 删除注册表

  cmd输入：`regedit`

  查找路径：HKEY_LOCAL_MACHINE\SYSTEM\ControlSet001\Services\Eventlog\Application\MySQL

3. 删除文件夹mysql

  路径：C:\Documents and Settings\All Users


<h4 id="cmd">MySQL5.5 命令</h4>

命令大全：https://www.cnblogs.com/coder-wzr/p/8056415.html

基本命令

mysql服务的启动和停止

停止服务：`net stop mysql`

启动服务：`net start mysql `

登录本地mysql

`mysql -u -p`

解释：-u后面跟用户名，-p后面跟密码

实例：mysql -uroout -p123456


***

<h4 id="Navicat">Navicat</h4>

！断网安装：https://gitee.com/tjq97/templet/blob/master/navicat.rar

安装前，断网安装，输入注册码注册，重启即可。
