# AJAX

**AJAX - Asynchronous Javascript And XML—（异步JavaScript和XML）**

**AJAX 是一种用于创建快速动态网页的技术**
> 通过在后台与服务器进行少量数据交换，AJAX 可以使网页实现异步更新。这意味着可以在不重新加载整个网页的情况下，对网页的某部分进行更新。 传统的网页（不使用 AJAX）如果需要更新内容，必须重载整个网页页面。

----

## 目录


* XMLHttpRequest
* JavaScript AJAX (原生)
* jquery AJAX 介绍
* jquery AJAX 渲染
* 微信小程序 MINA - wx.request
* Vue Axios
* HTTP请求错误排错方案



## XMLHttpRequest

XMLHttpRequest对象是ajax的基础,XMLHttpRequest 用于在后台与服务器交换数据。目前所有浏览器都支持XMLHttpRequest。

ajax请求过程：创建XMLHttpRequest、连接服务器、发送请求、服务器做出响应、接收响应数据 

方法  | 描述
------------- | -------------
abort()  | 	停止当前请求 
getAllResponseHeaders()  | 	把HTTP请求的所有响应首部作为键/值对返回
getResponseHeader("header") | 返回指定首部的串值
open("method","URL",[asyncFlag],["userName"],["password"])   | 建立对服务器的调用。method参数可以是GET、POST或PUT。url参数可以是相对URL或绝对URL。这个方法还包括3个可选的参数，是否异步，用户名，密码
send(content) | 	向服务器发送请求
setRequestHeader("header", "value")  | 把指定首部设置为所提供的值。在设置任何首部之前必须先调用open()。设置header并和请求一起发送 ('post'方法一定要 )

## JavaScript AJAX (原生)

五大步骤：
1. 创建XMLHTTPRequest对象

* 非IE6浏览器
```javascript
    var ajax = new XMLHttpRequest();
```
* IE6浏览器
```javascript
    var ajax = new ActiveXObject("Microsoft.XMLHTTP");
```

2. 使用open方法设置和服务器的交互信息

+ ajax.open(方法,文件名,异步传输);
     * 同步:js中指事情必须一件一件来
+ 阻止缓存方法 : 
    * 同步:js中指事情必须一件一件来
    * 异步:js中指多件事情要一起做
    * ajax是做异步传输的,并不是同步
```javascript
    //GET
    ajax.open('GET','http://192.168.2.253:8080/ProName/Function.do',true);
    //POST
    ajax.open('POST','http://192.168.2.253:8080/ProName/Function.do',true);
```
3. 发送请求

```javascript
    ajax.send();
```
 
4. 请求状态监控

   onreadystatechange事件：当自己的Ajax与服务器之间有通讯时触发，主要通过readyState属性来判断结束没有,结束了也并没有代表成功,status属性来判断
    
* readyState：请求状态
    | 返回值 | 状态   |  描述  |
    | --------   | -----:  | :----:  |
    | 0  | 未初始化 |  还没有调用open方法 |
    | 1  | 载入     |  已经调用send()方法,正在发送请求   |
    | 2  | 载入完成 |  send()方法完成,已经收到全部相应内容列表三  |
    | 3  | 解析     |  正在解析收到的响应内容  |
    | 4  | 完成     |  响应内容解析完成,可以在客户端调用(完成并不一定成功,需要status来检测是成功还是失败)  |
    
* status：请求结果,是成功(200)还是失败(404)
* responseText：从服务器返回来的文本

5. 更新界面
```javascript
   console.log(ajax.responseText);
```



## jquery AJAX 介绍

##### 引入jquery

```html
<script src="https://cdn.bootcss.com/jquery/1.12.4/jquery.min.js"></script>
```

##### 常用参数说明
| 参数名  | 类型  | 描述 |
| :------------ |:---------------:| -----:|
|* url |String|请求路径|
|* type|String|请求方式，默认为"GET"。POST/GET以外的请求，部分浏览器不支持。|
| cache | Boolean  | 是否调用缓存，默认为"true"。|
| async | Boolean  | 是否异步，默认为"true"。注意，同步请求将锁住浏览器，用户其它操作必须等待请求完成才可以执行。|
| data | Object,String | (可选)要发送给服务器的数据，必须以 Key/value 的键值对形式表示。将自动转换为请求字符串格式，查看 processData 选项说明以禁止此自动转换。|
| processData | Boolean  | (默认: true) 默认情况下，发送的数据将被转换为对象(技术上讲并非字符串) 以配合默认内容类型 "application/x-www-form-urlencoded"。如果要发送 DOM 树信息或其它不希望转换的信息，请设置为 false。|
| dataType | String  | 预期服务器返回的数据类型。|
| success | Function | 请求成功后回调函数。参数：服务器返回数据，返回状态。|
| error | Function  | 请求失败后执行的函数。参数：XMLHttpRequest 对象，错误信息，（可能）捕获的错误对象。|

##### 附加参数说明
| 参数名  | 类型  | 描述 |
| :------------ |:---------------:| -----:|
| global | Boolean  | 	(默认: true) 是否触发全局 AJAX 事件。设置为 false 将不会触发全局 AJAX 事件，如 ajaxStart 或 ajaxStop 。可用于控制不同的Ajax事件 |
| timeout | Number  | 设置请求超时时间（毫秒）。此设置将覆盖全局设置。|
| beforeSend | Function  | 发送请求前执行的函数，可修改 XMLHttpRequest 对象的函数，如添加自定义 HTTP 头。XMLHttpRequest 对象是唯一的参数。|
| complete | Function  | 请求完成后回调函数 (无论请求成功或失败都调用)。参数： XMLHttpRequest 对象，成功信息字符串。|
| contentType | String  | 发送信息至服务器时内容编码类型，默认为"application/x-www-form-urlencoded"。默认值适合大多数应用场合。|
| ifModified | Boolean  | (默认: false) 仅在服务器数据改变时获取新数据。使用 HTTP 包 Last-Modified 头信息判断。 |

##### 代码体
```javascript
$.ajax({
    type：'GET',
    url:"http://192.168.2.253:8080/ProName/Function.do",
    dataType:"JSON",
    data:{
        userName:'tongjiaqi',
	password:'123456'
    },
    success:function(res){
	console.log(res)
    },
    error:function(err){
        console.log(err)
    }
})
```

----


## jquery AJAX 渲染

实现原理：使用AJAX拿到服务端返回的结果集后，用for循环渲染从后台获取到的数据，再用append填充到页面。 
注意append是向每个匹配的元素内部追加内容，也就是在原来的格式上添加DOM节点，不会覆盖原先的节点数据。

##### HTML 代码
```html
<body>
<div id="ajax">
    <table border="" cellspacing="" cellpadding="">
	<tr><th>项目名</th><th>操作</th></tr>
    </table>
</div>
</body>
```

##### JavaScript 代码
```javascript
$.ajax({
    url:"http://192.168.2.253:8080/ProName/Function.do",
    dataType:"JSON",
    success:function(res){
        //遍历服务端返回的结果集中的数据list
	for (var i = 0;i<res.list.length;i++) {
	    //1、传统写法渲染
	    $("#ajax table").append("<td>"+res.list[i].pro_name+"</td>");
	    //2、ES6 写法渲染
	    $("#ajax table").append(`
		<tr>
		    <td>${res.list[i].pro_name}</td>
		    <td>
		        <button data-id=${res.list[i].pro_id}>删除</button>
		        <button>查看</button><button>编辑</button>
		    </td>
		</tr>
	    `);
	}
    }
})
```

提醒一点，渲染数据写标签的属性的属性值的时候，如果这个属性值是个变量，一定要加个双引号，然后再引用变量，
否则，当这个变量值有空格的时候，就无法获取到空格后面的值，如下
```javascript
    '<option value="'+res.list[i].id+'" selected="selected">'+res.list[i].pro_name+'</option>'
```


## 微信小程序 MINA - wx.request

##### 前言 关于请求
* 开发环境请求协议无限制，生产环境也就是线上环境，强制要求使用HTTPS协议，可在开发工具详情内设置跳过域名校验。
* 默认超时时间和最大超时时间都是 60s
* request最大并发限制是 10 个
* 建议服务器返回值使用 UTF-8 编码。对于非 UTF-8 编码，小程序会尝试进行转换，但是会有转换失败的可能。
* 只要成功接收到服务器返回，无论statusCode是多少，都会进入success回调。请开发者根据业务逻辑对返回值进行判断。

##### 参数说明

| 参数名  | 类型  | 描述 |
| :------------ |:---------------:| -----:|
| * url    | String | 开发者服务器接口地址 |
| data   | Object/String/ArrayBuffer | 请求的参数 |
| header | Object | 设置请求的 header，header 中不能设置 Referer。 |
| method   | String | （需大写）有效值：OPTIONS, GET, HEAD, POST, PUT, DELETE, TRACE, CONNECT |
| dataType   | String | 如果设为json，会尝试对返回的数据做一次 JSON.parse |
| responseType  | String | 设置响应的数据类型。合法值：text、arraybuffer |
| success   | Function | 收到开发者服务成功返回的回调函数 |
| fail   | Function | 接口调用失败的回调函数 |
| complete   | Function | 接口调用结束的回调函数（调用成功、失败都会执行） |

##### success 返回参数说明
| 参数名  | 类型  | 描述 |
| :------------ |:---------------:| -----:|
| data    | Object/String/ArrayBuffer | 开发者服务器返回的数据 |
| statusCode | Number | 开发者服务器返回的 HTTP 状态码 |
| header | Object | 开发者服务器返回的 HTTP Response Header |

##### 代码体
```javascript
wx.request({
  url: 'http://192.168.2.253:8080/ProName/Function.do', //线上环境，要改成https协议，并且要将ip改为域名
  data: {
     username: 'tong' ,
  },
  header: {
      'content-type': 'application/json'
  },
  success: function(res) {
    console.log(res.data)
  }
})
```
##### 中断请求

requestTask 可中断请求任务，对象的方法列表：

| 方法        | 参数   |  描述  |
| --------   | -----:  | :----:  |
| abort      |    | 中断请求任务 |

##### 代码体
```javascript
const requestTask = wx.request({
  url: 'http://192.168.2.253:8080/ProName/Function.do', 
  data: {
     username: 'tong' ,
  },
  header: {
      'content-type': 'application/json'
  },
  success: function(res) {
    console.log(res.data)
  }
})

requestTask.abort() // 取消请求任务
```

## Vue Axios

一个基于Promise 用于浏览器和 nodejs 的 HTTP 客户端

| 参数 | 类型 | 描述 |
| --------   | -----:  | :----:  |
| url      | String  | 开发者服务器接口地址 |
| method   |  String | 创建请求时使用的方法 |
| baseURL  |  String | 域名路径 |
| transformRequest | Function | 允许在向服务器发送前，修改请求数据|
| transformResponse | Function | 在传递给 then/catch 前，允许修改响应数据|
| headers  | Object | 是即将被发送的自定义请求头 |
| params   | Object | 是即将与请求一起发送的 URL 参数 |
| paramsSerializer |  Function  | 是一个负责 `params` 序列化的函数 |
| data | Object/String/ArrayBuffer  |  是作为请求主体被发送的数据 |
| timeout | Number | 指定请求超时的毫秒数(0 表示无超时时间) |
| withCredentials |  Booleans | 表示跨域请求时是否需要使用凭证 |
| adapter | Function | 允许自定义处理请求，以使测试更轻松 |
| auth    |  Object   | 表示应该使用 HTTP 基础验证，并提供凭据 |
| responseType | String | 表示服务器响应的数据类型，可以是 'arraybuffer', 'blob', 'document', 'json', 'text', 'stream' |
| xsrfCookieName | String | 是用作 xsrf token 的值的cookie的名称 |
| xsrfHeaderName  | String | 是承载 xsrf token 的值的 HTTP 头的名称 |
| onUploadProgress  | Function  | 允许为上传处理进度事件 |
| onDownloadProgress |  Function | 允许为下载处理进度事件 |
| maxContentLength  | Number  | 定义允许的响应内容的最大尺寸 |
| validateStatus  |  Function | 定义对于给定的HTTP 响应状态码是 resolve 或 reject  promise 。|


##### 请求方法

* axios#request(config)
* axios#get(url[, config])
* axios#delete(url[, config])
* axios#head(url[, config])
* axios#options(url[, config])
* axios#post(url[, data[, config]])
* axios#put(url[, data[, config]])
* axios#patch(url[, data[, config]])


----

## HTTP请求错误排错方案

##### 400 错误
说明：传参错误

1. K键错误，与后台需要的K键不一致。
2. 数据类型错误，前端使用JSON.stringify()转换JSON字符串。
3. 必须为K:V键值对格式。

##### 404 错误
说明：未找到路径
检查方向：

1. 后台无服务。
2. service方法名称写错。
3. 开发环境中，检查服务端IP是否正确，命令行，ping 下后台的IP。
4. 注意请求协议，HTTP/HTTPS。
5. 是否已处理过跨域。

##### 405 错误
说明：web服务器找不到service方法处理请求
检查方向：

1. type/method请求方式错误，GET/POST。
2. method = "post"，服务器不识别，需改成大写"POST"，'GET'同理。

##### 415 错误
说明：请求路劲没有出错并且不存在跨域，出现415错误。
解决方法：在ajax请求中加上contentType: 'application/json'。
实例：
```javascript
$.ajax({
	type: "POST",
	contentType: 'application/json;charset=UTF-8',
	url: "http://192.168.2.253:8080/ProName/Function.do",
	dataType: "json",
	data: loginPostData,
	async: false,
	success:function(res){
		console.log(res)
	},
	error:function(err){
		console.log(err)
	}
})
```

##### 500 错误

排错方法：
1. 服务器错误，检查后台代码。
2. 前端传值错误，从而导致后台报500。


### End
