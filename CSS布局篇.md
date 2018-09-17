# CSS布局篇

**该篇包含 复原设计稿、盒模型、Rem、元素居中**

<h2>复原设计稿</h2>

工具类别  | 工具名 | 备注
------------- | ------------- | -------------
检测元素大小  | Cutterman     | 满足需求：保证图片跟设计稿一样大小；保证字体大小及类型一致。
检测元素间距  | Markman       | 解决问题：photoshop精准度不高
检测元素位置  | perfect pixel | 甩锅神器：完美匹配设计稿

[Cutterman](http://www.cutterman.cn/zh/cutterman)

　　简述：一款运行在photoshop中的插件，能够自动将你需要的图层进行输出， 以替代传统的手工 "导出web所用格式" 以及使用切片工具进行挨个切图的繁琐流程。

[Markman](http://www.getmarkman.com/#/download-modal)

　　简述：一款高效的设计稿标注、测量工具。

[perfect pixel](http://www.welldonecode.com/perfectpixel/)

　　原理：photoshop图片遮盖在页面上，设置一个半透明效果，比对页面与设计稿差距。


<h2>CSS 标准盒模型 与 弹性盒模型</h2>

### CSS3 弹性盒子

> 弹性布局（flexible box）旨在提供一个更加有效的方式来布置，对齐和分布在容器之间的各项内容，即使它们的大小是未知或者动态变化的。主要思想是让容器有能力来改变项目的宽度和高度，以填满可用空间（主要是为了容纳所有类型的显示设备和屏幕尺寸）的能力。最重要的是弹性盒子布局与方向无关，相对于常规的布局（块是垂直和内联水平为基础），很显然，这些工作以及网页设计缺乏灵活性，无法支持大型和复杂的应用程序（特别当它涉及到改变方向，缩放、拉伸和收缩等）。

> 注意： Flexbox布局是最合适的一个应用程序的组件，以及小规模的布局，而网格布局是用于较大规模的布局。

**基础知识**

由于flexbox是一个整体模块，而不是单一的一个属性，它涉及到了很多东西，包括它的整个属性集。它们之中有一些是在父容器上设置，而有一些则是在子容器上设置。

* 弹性盒子由弹性容器(Flex container)和弹性子元素(Flex item)组成。
  * 弹性容器通过设置 display 属性的值为 flex 或 inline-flex将其定义为弹性容器。
  * 弹性容器内包含了一个或多个弹性子元素。

**属性介绍**

* display: flex | inline-flex; (适用于父类容器元素上)

　　定义：一个flex容器，内联或者根据指定的值，来作用于下面的子类容器。

* flex-direction (适用于父类容器的元素上)

　　定义：设置或检索伸缩盒对象的子元素在父容器中的位置。

* flex-wrap (适用于父类容器上)

　　定义：设置或检索伸缩盒对象的子元素超出父容器时是否换行。

* flex-flow (适用于父类容器上)

　　定义：复合属性。设置或检索伸缩盒对象的子元素排列方式。

* justify-content (适用于父类容器上)

　　定义：设置或检索弹性盒子元素在主轴（横轴）方向上的对齐方式。

　　当弹性盒里一行上的所有子元素都不能伸缩或已经达到其最大值时，这一属性可协助对多余的空间进行分配。当元素溢出某行时，这一属性同样会在对齐上进行控制。

* align-items (适用于父类容器上)

　　定义：设置或检索弹性盒子元素在侧轴（纵轴）方向上的对齐方式。

* align-content (适用于父类容器上)

　　定义：设置或检索弹性盒堆叠伸缩行的对齐方式。

* order (适用于弹性盒模型容器子元素)

　　定义：用整数值来定义排列顺序，数值小的排在前面。可以为负值

* flex-grow (适用于弹性盒模型容器子元素)

　　定义：设置或检索弹性盒的扩展比率。

　　根据弹性盒子元素所设置的扩展因子作为比率来分配剩余空间。

* flex-shrink (适用于弹性盒模型容器子元素)

　　定义：设置或检索弹性盒的收缩比率（根据弹性盒子元素所设置的收缩因子作为比率来收缩空间。）

* flex-basis (适用于弹性盒模型容器子元素)

　　定义：设置或检索弹性盒伸缩基准值。

* flex (适用于弹性盒模型子元素)

　　定义：复合属性。设置或检索伸缩盒对象的子元素如何分配空间。

* align-self (适用于弹性盒模型子元素)

　　定义：设置或检索弹性盒子元素自身在侧轴（纵轴）方向上的对齐方式。

后续补充..

<h2>CSS Rem</h2>

后续补充..

<h2>元素居中(图片、文字)</h2>

最令人头疼的居中：大小不固定的图片、多行文字的水平垂直居中

1. 单行文字居中

　　使用`line-height`，值与外部盒子高度设置成一致

```css
  p {
     height:3em; 
     line-height:3em;
  }
```

2. 多行文字居中

2.1 兼容写法

```css
.box{
	display: table; 
	height: 300px; 
	border:1px solid #ff0000; 
	width:400px; 
	margin:0 auto; 
}
.inner{
	display: table-cell; 
	vertical-align:middle;
	width:100%; 
	text-align:center;
}
```

```html
<div class="box">
    <div class="inner">
      <p>
        <span>Training-Course-Outline 前端实训大纲</span>
        <br/>
        <span>佟佳奇</span>
      </p>
      <p>
        <span>https://github.com/tongjiaqi/Training-Course-Outline/</span>
      </p>
    </div>
</div>
```

2.2 增加一个空白标签

```css
.box {
	height:300px; 
	border: 1px solid #f00; 
	width: 400px;
	margin: 0 auto; 
	text-align: center;
}
.box p {
	vertical-align: middle;
	display: inline-block;
}
.visible{
	height: 100%; 
	vertical-align: middle;
	width: 0; 
	display: inline-block;
}
```

```html
<div class="box">
    <p>
      <span>Training-Course-Outline 前端实训大纲</span>
      <br/>
      <span>https://github.com/tongjiaqi/Training-Course-Outline/</span>
    </p>
    <i class="visible"></i>
</div>
```
3. 大小不固定，图片的垂直居中


3.1 文字大小控制居中 和 display:inline-block

  font-size就是你图片中最大的高度值，基于最大高度值来垂直居中

```css
a {
  display:inline-block; 
  width:1.2em; 
  font-size:128px; 
  text-align:center; 
  vertical-align:middle;
}
img {
  vertical-align:middle; 
  padding:2px; 
  border:1px solid #beceeb;
}
```
```html
<div>
    <a>
        <img src="https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1537176188482&di=883859ffe942a8d2ded8324b836f258e&imgtype=0&src=http%3A%2F%2Fwww.cssxt.com%2Fuploadfile%2F2017%2F0728%2F20170728095453939.jpg" />
    </a>
    <a>
        <img src="https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1537176200710&di=6647f50b8249e3a5127c318fe719460f&imgtype=0&src=http%3A%2F%2Fimg.houxue.com%2Fnewsimg%2Fweb%2F18.jpg" />
    </a>
</div>
```

3.2 使用空白图片实现垂直对齐

```css
li {
    height:128px;
    width:150px; 
    padding:13px 0; 
    float:left; 
    margin-right:10px;
    border:1px solid #beceeb; 
    text-align:center; 
    font-size:0;
}
li img {
    height:100%; 
    width:1px; 
    vertical-align:middle;
}
li .transparent {
    vertical-align:middle;
}
```

```html
<ul>
    <li>
        <img src="https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1537176200710&di=6647f50b8249e3a5127c318fe719460f&imgtype=0&src=http%3A%2F%2Fimg.houxue.com%2Fnewsimg%2Fweb%2F18.jpg" />
        <img class="transparent" src="../image/transparent.gif" />
    </li>
    <li>
        <img src="https://timgsa.baidu.com/timg?image&quality=80&size=b9999_10000&sec=1537176200710&di=6647f50b8249e3a5127c318fe719460f&imgtype=0&src=http%3A%2F%2Fimg.houxue.com%2Fnewsimg%2Fweb%2F18.jpg" />
        <img class="transparent" src="../image/transparent.gif" />
    </li>
</ul>
```



end...