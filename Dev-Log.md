# kintone aid 开发日志

tags: devlog

---

[toc]
# 近期todo

## 投稿历史


# 概要

## 地址

### github
https://github.com/forestsheep911/kintoneaid

### google web store develop
`privite link`
https://chrome.google.com/webstore/devconsole/g04491402226016427360/aifcogmioeencjbmlgcfnfkgffahnmpf/edit?hl=zh_CN

### google web store
https://chrome.google.com/webstore/detail/kintone-aid/aifcogmioeencjbmlgcfnfkgffahnmpf?utm_source=chrome-ntp-icon


## 功能

- 用户头像放大
- 用户字段的简易@
- 最常用app
- 节约首页显示区域
- 折叠首页各个模块

### 用户头像放大

### 用户字段的简易@

### 最常用app

# Time Line


## early time

完成了**用户头像放大**和**用户字段的简易@**的初步功能

`未能解决问题`

10. 不支持页面内js的相应 -> 考虑用MutationObserver解决
20. content script和background未能打通 -> chrome提供的message应该可以解决

## 2019/10/14
content script的存储都是独立存在，所以靠background收集来的数据要体现出来，就要打通他们之间的通信。
chrome 自己提供了这种机制
https://developer.chrome.com/extensions/runtime#event-onMessage
https://developer.chrome.com/extensions/runtime#method-sendMessage

## 2019/10/15
`问题`
1. 发现content script给background送信没有问题，但是等background拿好db数据，在返回的时候，发现通信端口已经关闭。如果直接返回信息则没什么问题，估计是时间db时间太长，导致超时。
2. 为解决1，等db拿好之后在sendmessage，在content script处写好onMessage即可。但发现送不回去，显示没有响应的终端。

## 2019/10/16
`已解决`
解决昨天的问题，原来是content script送信时应该使用chrome.runtime.sendMessage,响应别人给的信息时用chrome.runtime.onMessage。但是，background给content script送信时却应该使用chrome.tabs.sendMessage,附上tabid

`暂时解决`
另外一个问题是url中#的变化会导致dom还没加载完，找不到添加的对象，所以在下面加入一个延迟
``` javascript
window.addEventListener('popstate', function (e) {
    setTimeout(() => {
        //do something
    }, 2000)
})
```
这种方法也许只是一个权宜之计，因为不能保证2秒后加载完毕。如果时间设的太长又影响体验。

`工作`
加上了host的判断，只返回当前使用域名的app

## 2019/10/28
### 需要注意在检测DOM是否存在时的一些坑。

- onload时还未加载（以为没有，其实之后会有）
- popstate时还未加载（以为没有，其实之后会有）
- popstate时旧的dom还在（以为有，其实之后没有或换掉）
- onload完了之后还会popstate（不小心执行了2遍）

### 需要做一下改变：
除了各个画面的的操作会在 document idle 执行（chrome决定）外，
所有的onload，onpopstate，onhashchange都应该合写在一个文件中。因为注册是一次性的，不应该到处注册。
而在document idle加settimeout本就可以解决很多延迟加载的问题。且没有性能问题，只是加载稍慢而已。

## 2019/11/12

### ArrayBuffer to String

### String to ArrBuffer

如果是Unit
```javascript
function ab2str(buf) {
    return String.fromCharCode.apply(null, new Uint8Array(buf))
}

function str2ab(str) {
    var buf = new ArrayBuffer(str.length /* 2*/); // 2 bytes for each char ??? no need * 2?
    var bufView = new Uint8Array(buf)
    for (var i = 0, strLen = str.length; i < strLen; i++) {
        bufView[i] = str.charCodeAt(i)
    }
    return buf
}
```

### webRequest
除了fuction必须外，filter也为必须

The three arguments to the web request API's addListener() have the following definitions:

```javascript
var callback = function(details) {...};
var filter = {...};
var opt_extraInfoSpec = [...];
```

OnBeforeRequest只有这里可以找到requestBody，必须在opt_extraInfoSpec加上 "requestBody"

## 2019/12/03
### 0.0.0.95审核通过，成功发布
### 发现上线版本2个bug
#### 其一：most used app不显示
经调查发现原因是localstorage读了废弃的地方，导致报错后，后续代码没有正确执行。这个马上就修正好了。
#### 其二：折叠按钮的图标不显示
这个原因是因为图标原先是用css切换来显示的，css里需要明确指明
`chrome-extension://fddekggkcckafbhlmjkbmhilkodcnaao/icon/dup.png`
但其实开发版和发布版的扩展id并不一样，所以只能放弃用css切换。改由js切换。
### 改完2个bug后，马上尝试发布0.0.0.951
### 新功能：保存发言
经过前些天的试探，已经成功拿到发言内容和link。现在打算把需要的信息组织好json object后存盘。
#### date
今天的系统日期，时间拿网页上的

## 2019/12/04
接昨天

#### 发言文档
拿innerHTML

```js
let commentTexts = document.getElementsByClassName("ocean-ui-comments-commentbase-text")
if (commentTexts.length > 0) {
    console.log(commentTexts[0].innerHTML)
}
```

#### 存储地方

是不是应该存网站为单位的indexeddb呢？这样之前在background上建立的indexeddb version 2中的`utterance_history`这个objectstore应该废弃掉。

#### date
直接拿now比较方便

## 2019/12/05
### space发言和app发言分开
存储上是否要加一个区域分类？ 暂定加
> done
### 通知中的space和通知中的app也需要分开
> doing

## 2019/12/06
### 问题：节点直接是text的拿不到内容

解决：

拿不到是因为问题的概念没厘清

首先拿子节点的2种方法
`element.children`
`element.childNodes`

二者返回的都是数组，但是children排除了纯text节点，只返回带tag的节点。而childNodes返回所有节点。另外firstChild的准则和childNodes一致。

举个例子会很明显。

假设有html如下

```html
<div id="mynode">
    abcd
    <span>efg</span>
    hij
</div>
```

执行js会有如下结果
```js
let elediv = document.getElementById("mynode")
console.log(elediv)
console.log(elediv.firstChild) //"abcd" 注意这不是字符串
console.log(elediv.firstChild.nodeName) //#text
console.log(elediv.firstChild.nodeValue) //abcd
console.log(elediv.firstChild.nodeType) //3 (1是元素，2是属性，3是文本)
console.log(typeof elediv.firstChild) //object

console.log(elediv.childNodes) //NodeList(3)
console.log(elediv.childNodes[1]) //<span>...
console.log(elediv.childNodes[1].nodeName) //SPAN
console.log(elediv.childNodes[1].nodeValue) //null
console.log(elediv.childNodes[1].nodeType) //1
console.log(typeof firstEle.childNodes[1]) //object

console.log(elediv.innerText) //abcdefghij 不关心结构只拿所有文本的话可以用
```

> 结论是，如果是文本节点，用nodeValue拿就行。

### @的相关人员应该存数组

> done

### 问题：@的人名也会存到内容中
因为拿的是总的innerText，所以会造成这个结果。
能不能排除class是ocean-ui-plugin-mention-user这个<a>的内容之后再innerText

> 用克隆节点后，排除里面的mention元素，剩下的取innerText的方法解决

## 显示历史记录
初步测试显示

### bozuman节约显示问题
所有人都可以把option提上来，但只有bozuman会把地区的三个按钮一起提上来

> 应该已经解决，拿不到的会try catch

### customize portal关闭没有起作用
1. 测试下来关闭值都没有保存上
2. 其他值也一样
3. chrome.storage有变化，localstorage无变化
4. 正式版无问题

> 为什么刷新一下插件就好了？

### icon左键既然没有动作的话，就打开option如何

> 稍后考虑
也许打开一个网页后，里面有option。如果有其他功能可以到时候一起考虑添加

## 2019/12/11

### mermaid图研究

> 目前初步调试成功。引包和演示已经完成

### bug
event_reg.js line 17 次数较多（4）
```
Uncaught TypeError: Cannot read property 'sendMessage' of undefined
```

_generated_background_page.html
```
Unchecked runtime.lastError: Could not establish connection. Receiving end does not exist.
```

event_reg.js line 518 一次
```
Uncaught TypeError: Cannot read property 'sendMessage' of undefined
```

## 2019/12/12
演示给桝山看过

### 图片放大的时机
不是通知的，可以用app一览和detail打开的event来做

### 发言记录关闭，停止记录和显示

### 首页模块上下移动交换位置

### 常用space，thread

## 2019/12/13

## 2019/12/16
### 【发言历史】新功能
- [ ] 分类标题
- [ ] 分类中增加是space还是app，带图标，显示文字是哪个space或app
- [ ] 标题带排序
- [ ] 显示条目数和翻页

### 【发言历史】通用任务
- 收起和展开
- option开关

### 问题
刚刷完扩展，直接在已达开的space上发言，会报error。说不存在接受方

> 估计问题在于，由于刷新bg的对象已经更换，所以cs发消息时，指向的原先的bg地址。所以出错。解决方法，应该抓这个runtime error。然后忽略掉。也许不应该这么做，因为会漏掉别的错误信息，但是担心release版会报太多错误干扰用户。

### 域名扩充

- kintone.com
- *-dev.com

## 2019/12/18

### 951之后952可以加的功能

- [x] 域名扩充
- [x] 通知不需要收起按钮
- [x] @mark可以自定义
- [ ] space里可以用@ (暂时不做）
- [ ] 删除bg里的utterance history数据库(暂时不做）

0.0.0.952 已经请求发布

## 2019/12/19

- [ ] 发言的用户隔离问题
- [ ] 发言加密问题
- [ ] 常用app用户隔离问题
    1. 新版本上的时候，把旧数据都填上第一次打开portal的用户名
    2. 新版本上的时候，把旧数据都删除
    3. 貌似1好一点，也没那么大的危害吧，也许2好一点，1的影响很长远。
    
953的开发内容tbd

## 2019/12/25

现在考虑常用app用户是不是也不需要隔离，自己电脑登别人账号本来也不常见。且常用app也不是很敏感的信息。

发言历史相对来说敏感很多。应该需要隔离。

现命名发言为【投稿历史】

### 投稿历史todo整理

- [ ] 存的时候存用户id
- [ ] 取的时候比较用户id
- [ ] 分类标题行
- [ ] 分类中增加是space还是app，带图标，显示文字是哪个space或app
- [ ] 标题带排序
- [ ] 显示条目数和翻页
- [ ] 鼠标跟随快照
- [ ] 加密解密
- [ ] 收起和展开
- [ ] option开关
- [ ] option clear history
- [ ] option 历史数量上限

### 详细设计

加密解密只针对contentSummary和link

## 2019/12/26

投稿历史的表格展现基本完成

## 2019/12/30

### idea
1. 能不能得到chrome用户的id之类的加上扩展自身编号作为密码
2. 升降箭头能不能不用图片之类的，例如svg（done）

### bug
没有内容只有@的不会被记录

### done
投稿表格style调整，按钮颜色，border等

## 2019/12/30

### done
投稿表格style调整，图标文字协调，列宽等

### bug
1. 以new tab的方式打开portal，没有任何功能加载
2. 只有@无发言的，没有内容链接可以点击
3. customportal关闭，但功能还是实现，传值乱套@值也不对，background 123行 是 undefined


> 1。 （没有“on portal”事件，看来只能作罢）

## 2020/1/2
接上

>3 原因是直接用config.value1.value2,还没有转化为json object没办法使用第二层。

### done
现在厘清了默认无值null undefined的时候，需要开启的情况。

1. 询问后台时
2. option初始化时

### 搁置任务

1. [ ] 投稿历史的鼠标快照
1. [ ] 投稿历史的历史清除

## 2020/1/6
### 新需求
经常使用app里加一个模块，最后使用app，二者可切。共用UI。space照搬设计。

## 20201/7

### 数据结构设计
most used app和most used space
采取什么样的数据结构
现在设想2种

1

```json
// 一张表解决
// 问题是没有记录每次访问的时间
// 将来如果限定时间范围的话就无法扩展功能
{
    appName:"",
    appURL:"",
    viewTimes:"",
    lastViewDatetime:""
}
```

2

```json
// app master表
{
    appId:"",
    appName:""
}
// 访问时间transaction表
// 访问次数通过统计groupby appId作出
{
    id(ai):"auto",
    appId:"",
    viewDateTime:""
}
// 好处是可以做时间范围
// 但逻辑处理方面复杂和存储空间上需求较大
```

2的情况下
most used app：
通过创建id的index，排序去重，统计数量

lastviewedapp：
通过创建viewdatetime的index，取不同appID的前几个

目前偏向于用2，易于扩展

space的情况
```json
// space master表
// 由于是有space+thread决定URL的，所以ID考虑用复合唯一
// 如果是单thread space，则唐threadName留空
{
    spaceId:"s1t1",
    spaceName:"",
    threadName:"",
    spaceURL:"",
}
{
    id(ai):"auto",
    spaceId:"",
    viewDateTime:""
}
```

## 2020/01/08

### 需注意问题
app space 改名 存储问题

## 提案
app访问次数统计，分为一览view，汇总report，记录record，以便分配权重，计算什么才叫最常用

## 2020/01/09

循环执行异步方法，所有方法都完成后才执行下一步

```js
function asyncfunc(resolve, reject) {
    setTimeout(() => {
        console.log("wait 0.1 second")
        resolve()
    }, 100);
}

let myArray = new Array(10)
let promiseArray = new Array(myArray.length)
for (let i = 0; i < promiseArray.length; i++) {
    promiseArray[i] = new Promise(asyncfunc)
}
Promise.all(promiseArray).then(function () {
    console.log("over")
})
```

## 2020/02/10
在日本总部方便工具里提交。

## 2020/02/12
黑泽回复说非常好用

## 2020/02/24

截至目前，使用人数达到33。

### bug汇报
mac canary 开发模式导入 日报app上comment没有被记录

## 2020/02/27

### bug汇报
投稿历史记录app comment的时候，有时会记录到上一次的内容，但时间还是本次的。
> 深深怀疑，是网速慢导致新的一条还没显示，所以抓的是老的。

## 2020/03/10

截至目前，使用人数达到38。

## 2020/03/19

### bug讨论
[投稿历史中的app名字抓错](https://github.com/forestsheep911/kintoneaid/issues/8)

问题在于本不该去抓title的。
在根目录下建立的app，title显示app名。
在space下建立的app，title则会显示space名。

现在考虑用另外的class来抓。
导航条可能是唯一的途径了，也就是日本所叫的面包屑list。
有这样2个class

- gaia-argoui-app-breadcrumb-item
- gaia-argoui-app-breadcrumb-link

用item会有5个，用link会有3个。多出的那个是portal名和记录的数字。所以应该用link可以少判断2个。

现在的问题是，有三个地方会用到，其中列表我是不想要的，其他的space名和app名是我想要的
区分它们看来只有用href里的内容了。格式区别大致如下：

space: /k/#/space/7
app:   /k/53/
list:  /k/53/?q&view=20

现在决定区分list用不带问号来判断。

## 2020/04/13
再次发现投稿记录不能记录的问题，正式版和开发版都有再现。
等有空调查。

## 2020/04/15
投稿记录问题，有点头疼。正式环境不好，开发环境有坏掉过，刷新过又变好了。

现在能想到的只有发行一个带console.log的正式版。

又发现config不能保存，是否跟上述问题关联呢。

**刚才想到，很有可能是升级问题。**