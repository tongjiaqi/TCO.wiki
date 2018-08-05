# WEB优化与兼容

## WEB兼容性解决方案

> 在大多数情况下，我们的需求是，无论用户用什么浏览器来查看我们的网站或者登陆我们的系统，都应该是统一的显示效果。所以浏览器的兼容性问题是前端开发人员经常会碰到和必须要解决的问题。

## 目录

* [入坑常识](#A)

  * [浏览器常见内核](#A1)

  * [浏览器 CSS 兼容前缀](#A2)

  * [IE版本兼容测试工具](#A3)

  * [初始化样式表](#A4)

* [HTML5 + CSS3 IE 向下兼容](#B)

  * [头部声明](#B1)

  * [HTML5标签兼容方案](#B2)

  * [CSS3媒体查询兼容方案](#B3)

  * [CSS3字体单位"rem"兼容方案](#B4)

  * [CSS3“background-size”属性的“cover”和“contain”属性值兼容方案](#B5)

  * [HTML5 <picture> 标签兼容方案](#B6)

  * [解决 IE9 以下浏览器不能使用 opacity](#B7)

<h2 id="A">入坑常识</h2>

<h4 id="A1">浏览器常见内核</h4>

| 内核  | 浏览器 |
| ------------- | ------------- |
| Trident  | IE、Maxthon、TT  |
| Gecko  | Netcape6及以上版本、FireFox  |
| Presto | Opera7及以上版本  |
| Webkit | Safari、Chrome |

<h4 id="A2">浏览器 CSS 兼容前缀</h4>

```css
-o-transform:rotate(7deg); // Opera

-ms-transform:rotate(7deg); // IE

-moz-transform:rotate(7deg); // Firefox

-webkit-transform:rotate(7deg); // Chrome

transform:rotate(7deg); // 统一标识语句
```

<h4 id="A3">IE版本兼容测试工具</h4>

  **打开IE控制台，找到"仿生"一项，调整文档模式，或者在控制台头部右侧菜单条中直接筛选版本模式。**

<h4 id="A4">初始化样式表</h4>

工具：Normalize.css

简介：不同浏览器的默认样式存在差异，可以使用 Normalize.css 抹平这些差异。当然，你也可以定制属于自己业务的reset.css，诸如百度的、谷歌的、腾讯的、阿里等等

<h2 id="B">HTML5 + CSS3 IE 向下兼容</h2>

<h4 id="B1">头部声明</h4>

```html
<!--[if lt IE 9]>

<script src="https://cdn.bootcss.com/html5shiv/3.7.3/html5shiv.min.js"></script>

<script src="https://cdn.bootcss.com/respond.js/1.4.2/respond.min.js"></script>

<![endif]-->
```

<h4 id="B2">HTML5标签兼容方案</h4>

工具：html5shiv.js

简述：IE8不支持HTML5的新标签，如<header>、<nav>等标签在IE8无法渲染。
html5shiv.js可帮助IE6-8浏览器兼容HTML5语义化标签。

使用方法：在页面中引用html5shiv.js文件，必须添加在页面的<head>元素内，因为IE浏览器必须在元素解析前知道这个元素，所以这个js文件不能在页面底部引用。

<h4 id="B3">CSS3媒体查询兼容方案</h4>

工具类：Respond.js

简述：IE8不支持CSS媒体查询，对响应式设计大大不利。
Respond.js可帮助IE6-8兼容“min/max-width”媒体查询条件。

使用方法：在页面中所有css文件的引用位置之后引用Respond.js，而且Respond.js的引用得越早，用户看到页面闪烁的机会越小。

<h4 id="B4">CSS3字体单位“rem”兼容方案</h4>

工具类：rem.js

GitHub地址：https://github.com/chuckcarpenter/REM-unit-polyfill

简述：CSS3引入了新的字体大小单位rem，与em的“相对于其父元素来设置字体大小”的功能不同，rem是相对于根元素<html>的字体大小比率单位，成了目前主流的单位之一。

IE9+开始支持，IE8就只能通过引入js库来支持了。

使用方法：在页面中引用rem.js文件。需要引用在<body>末尾处。


<h4 id="B5">CSS3“background-size”属性的“cover”和“contain”属性值兼容方案</h4>


工具类：background-size polyfill

GitHub地址：https://github.com/louisremi/background-size-polyfill

简述：“background-size”是CSS3新引入的属性，其中有两个属性值非常常用，分别为“cover”和“contain”。“cover”可以把背景图像扩展至足够大，以使背景图像完全覆盖背景区域，背景图像的某些部分也许无法显示在背景定位区域中。“contain”可以把图像图像扩展至最大尺寸，以使其宽度和高度完全适应内容区域。IE8同样不支持，非常不方便。这时可以引用“background-size polyfill”库来兼容。

使用方法：与以上几个库不同，“background-size polyfill”的代码文件需要在css中引用。在所有用到这两个“background-size”属性值的地方，加一行“-ms-behavior”属性

```css
.selector { 
    background-size: cover;
    /* 以下相对路径是相对于文档，而非css文件！ */
    /* 使用绝对路径可以避免混淆 */
    -ms-behavior: url(/backgroundsize.min.htc);
}
```

<h4 id="B6">HTML5 <picture> 标签兼容方案</h4>

工具类：picturefill.js

简介：解决 IE 9 10 11 等浏览器不支持 <picture> 标签的问题
补充：picture是HTML5的一个新元素，多用作响应式图片解决方案，它可以根据不同条件加载不同的图像，这些条件可以使视图当前的高度，宽度，方向，像素密度等。

<h4 id="B7">解决 IE9 以下浏览器不能使用 opacity</h4>

```css

opacity: 0.5;

filter: alpha(opacity = 50);

filter: progid:DXImageTransform.Microsoft.Alpha(style = 0, opacity = 50);


```