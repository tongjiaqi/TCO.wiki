# JS 实战篇

**该篇包含 jQuery、本地存储、网络通讯、渲染数据、正则表达式、文件I/O**

<h2>JS 本地存储</h2>

　　localStorage 保存数据、获取数据、删除数据

```javascript
const info = {
  name: 'Lee',
  age: 20,
  id: '001'
};
//保存数据
localStorage.setItem('key', JSON.stringify(info));
//获取数据
var data = JSON.parse(localStorage.getItem('key'));
//删除数据
localStorage.removeItem('key'); //删除某个
localStorage.clear(); //删除所有
```

sessionStorage 保存数据、获取数据、删除数据

```javascript
const info = {
  name: 'Lee',
  age: 20,
  id: '001'
};
//保存数据
sessionStorage.setItem('key', JSON.stringify(info));
//获取数据
var data = JSON.parse(sessionStorage.getItem('key'));
//删除数据
sessionStorage.removeItem('key'); //删除某个
sessionStorage.clear(); //删除所有
```

　　监听本地存储的变化(sessionStorage、localStorage)

> Storage 发生变化（增加、更新、删除）时的 触发，同一个页面发生的改变不会触发，只会监听同一域名下其他页面改变 Storage

```javascript
window.addEventListener('storage', function (e) {
  console.log('key', e.key);
  console.log('oldValue', e.oldValue);
  console.log('newValue', e.newValue);
  console.log('url', e.url);
})
```

<h2>JS 网络通讯</h2>

　　[ajax](https://github.com/tongjiaqi/Training-Course-Outline/wiki/AJAX)

　　websocket

<h2>JS 渲染数据</h2>

先来定义数据和骨架
```html
<ul id="el"></ul>
<script>
  var el = document.getElementById("el");
  var data = {
    num: 0,
    name: "Jack",
    age: 18,
    money: "50K",
  };
</script>
```

原生JavaScript渲染
> 实现原理：for循环拼接字符串，使用innerHTML插入到元素中。

```javascript
for(var i=0;i<data.length;i++){
  var html = '<li>' + data[i].num + '</li><li>' + data[i].name + '</li><li>' + data[i].age + '</li><li>' + data[i].money + '</li>';
  el.innerHTML += html;
}
```
    
框架jQuery渲染
> 实现原理：each循环拼接字符串，使用append追加到元素中。注意，append是向每个匹配的元素内部追加内容。 
即是append是在原来的格式上添加DOM节点，不会覆盖原先的节点数据。

```javascript
$(data).each(function(){
  var $this = $(this)[0]
  var html = '<li>' + $this.num + '</li><li>' + $this.name + '</li><li>' + $this.age + '</li><li>' + $this.money +'</li>';
  $('#el').append(html)
})
```

* $(data): 指向上面定义过的变量 `var data`

* append( )：追加元素

<h2>JS 正则表达式</h2>

> 正则表达式（英语：Regular Expression，在代码中常简写为regex、regexp或RE）使用单个字符串来描述、匹配一系列符合某个句法规则的字符串搜索模式。

语法

    /正则表达式主体/修饰符(可选)

修饰符(固定写法，目前只有三种)

| 修饰符  | 描述 |
| ------------- | ------------- |
| i  | 执行对大小写不敏感的匹配。  |
| g  | 执行全局匹配（查找所有匹配而非在找到第一个匹配后停止）。  |
| m  | 执行多行匹配。  |

用法

* search( ) 方法用于检索字符串中指定的子字符串，或检索与正则表达式相匹配的子字符串，并返回子串的起始位置。

* replace( ) 方法用于在字符串中用一些字符替换另一些字符，或替换一个与正则表达式匹配的子串。

* test( ) 方法用于检测一个字符串是否匹配某个模式，如果字符串中含有匹配的文本，则返回 true，否则返回 false。

例：校验是否中文名称组成

```javascript
function ischina(str) {
  var reg=/^[\u4E00-\u9FA5]{2,4}$/;   /*定义验证表达式*/
  return reg.test(str);     /*进行验证*/
}
```

详见[更多案例](https://www.cnblogs.com/sdream/p/5691176.html)