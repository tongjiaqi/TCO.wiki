# WEB安全漏洞防范

## XSS跨站脚本攻击

**名称：**
跨站脚本攻击(Cross Site Scripting)，为不和层叠样式表(Cascading Style Sheets, CSS)的缩写混淆，故将跨站脚本攻击缩写为XSS。

**描述：**
XSS是一种经常出现在web应用中的计算机安全漏洞，也是web中最主流的攻击方式，谷歌的orkut曾经就遭受到XSS，“微博病毒”攻击事件等。

**手段：**
恶意攻击者往Web页面里插入恶意html代码，当用户浏览该页之时，嵌入其中Web里面的html代码会被执行，从而达到恶意用户的特殊目的

* XSS攻击的危害包括：
  * 盗取各类用户帐号，如机器登录帐号、用户网银帐号、各类管理员帐号
  * 控制企业数据，包括读取、篡改、添加、删除企业敏感数据的能力
  * 盗窃企业重要的具有商业价值的资料
  * 非法转账
  * 强制发送电子邮件
  * 网站挂马
  * 控制受害者机器向其它网站发起攻击

XSS攻击代码网上有很多，在这里就不做攻击演示了，主要讲下如何**防御XSS**。

### 原因解析

主要原因：根源就是没完全过滤客户端提交的数据，过于信任客户端提交的数据！

攻击分类：反射型xss攻击、存贮型xss攻击、DOMBasedXSS（基于dom的跨站点脚本攻击）等，了解即可。

解决办法：不信任任何客户端提交的数据，只要是客户端提交的数据就应该先进行相应的过滤处理然后方可进行下一步的操作。

进一步分析细节：

　　客户端提交的数据本来就是应用所需要的，但是恶意攻击者利用网站对客户端提交数据的信任，在数据中插入一些符号以及javascript代码，那么这些数据将会成为应用代码中的一部分了。那么攻击者就可以肆无忌惮地展开攻击啦。因此我们绝不可以信任任何客户端提交的数据！！！

### XSS漏洞修复

* 将重要的cookie标记为http only, 这样的话Javascript 中的document.cookie语句就不能获取到cookie了.

* 表单数据规定值的类型，例如：年龄应为只能为int、name只能为字母数字组合

* 过滤或移除特殊的Html标签， 例如: <script>, <iframe> , &lt; for <, &gt; for >, &quot for

* 过滤JavaScript 事件的标签。例如 "onclick=", "onfocus" 等等。

* 将能被转换为html的输入内容，在写代码时改为innerText而不用innerHTML

```javascript

var data = "<div>123</div>"

function safeStr(str){
  return str.replace(/</g,'&lt;').replace(/>/g,'&gt;').replace(/"/g, "&quot;").replace(/'/g, "&#039;");
}

console.log(safeStr(data))

```

输出结果为：`&lt;div&gt;123&lt;/div&gt;`

### 检测工具

[JSPrime](https://github.com/dpnishant/jsprime/)：基于JavaScript DOM XSS检测的轻量级代码审计工具