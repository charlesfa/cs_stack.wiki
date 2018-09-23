GFM
===========================
GitHub的markdown语法在标准的markdown语法基础上做了扩充，称之为`GitHub Flavored Markdown`。简称`GFM`，README/issues/wiki均支持markdown语法。

****
## 目录
* [横线](#横线)
* [标题](#标题)
* [文本](#文本)
* [图片](#图片)
    * 来源于网络的图片
    * GitHub仓库中的图片
* [链接](#链接) 
    * 文字超链接
    *  锚点
    * [图片链接](#图片链接)
* [列表](#列表)
* [块引用](#块引用)
* [代码高亮](#代码高亮)
* [表格](#表格) 
* [diff语法](#diff语法)

### 横线
-----------
***、---、___可以显示横线效果

标题
------

# 一级标题  
## 二级标题  

文本
------
这是一段普通的文本
	
	文本块1
    在连续几行的文本开头加入1个Tab或者4个空格。

```
文本块2 
三个连续的反引号
```
>文本块3

`文字高亮` `使用反引号` 

后跟两个空格 换行   

空行换行

#### 斜体、粗体、删除线

|语法|效果|
|----|-----|
|`*斜体1*`|*斜体1*|
|`_斜体2_`| _斜体2_|
|`**粗体1**`|**粗体1**|
|`__粗体2__`|__粗体2__|
|`这是一个 ~~删除线~~`|这是一个 ~~删除线~~|
|`***斜粗体1***`|***斜粗体1***|
|`___斜粗体2___`|___斜粗体2___|
|`***~~斜粗体删除线1~~***`|***~~斜粗体删除线1~~***|
|`~~***斜粗体删除线2***~~`|~~***斜粗体删除线2***~~|

图片
------
基本格式：
```
![alt](URL title)
```
alt和title即对应HTML中的alt和title属性（都可省略）： 
 
- alt表示图片显示失败时的替换文本
- title表示鼠标悬停在图片时的显示文本（注意这里要加引号）

URL即图片的url地址，如果引用本仓库中的图片，直接使用**相对路径**就可了，如果引用其他github仓库中的图片要注意格式，即：`仓库地址/raw/分支名/图片路径`，如：
```
https://github.com/guodongxiaren/ImageCache/raw/master/Logo/foryou.gif
```

|#|语法|效果|
|---|---|----
|1|`![baidu](http://www.baidu.com/img/bdlogo.gif "百度logo")`|![baidu](http://www.baidu.com/img/bdlogo.gif "百度logo")
|2|`![][baidu-logo]`|![][baidu-logo]
|3|`![](image/logo)`|![](image/logo)

注意例2的写法使用了**URL标识符**的形式  
在文末有foryou的定义：
`[foryou]:https://github.com/guodongxiaren/ImageCache/raw/master/Logo/foryou.gif`


链接
------
`[baidu](www.baidu.com)`[baidu](www.baidu.com)  
`[zhihu][zhihu]`[zhihu][zhihu]  

**仓库里的url**  
`[我的简介](/example/profile.md)`[我的简介](/example/profile.md)  
`[example](./example)` [example](./example)  
**图片链接**  
`[![weibo-logo]](http://weibo.com/linpiaochen)`[![weibo-logo]](http://weibo.com/linpiaochen)  
`[![](/img/zhihu.png "我的知乎，欢迎关注")][zhihu]`[![](/img/zhihu.png "我的知乎，欢迎关注")][zhihu]|  
`[![csdn-logo]][csdn]` [![csdn-logo]][csdn]|

> 本文URL标识符都放置于文末

### 锚点
`[回到顶部](#readme)`[回到顶部](#gfm)
不过要注意，标题中的英文字母都被转化为**小写字母**了。

## 列表
* 昵称：果冻虾仁
- 别名：隔壁老王
* 英文名：Jelly

### 多级无序列表
* 编程语言
    * 脚本语言
        * Python

### 一级有序列表
就是在数字后面加一个点，再加一个空格

1. 封装
2. 继承
3. 多态

### 多级有序列表
1. 这是一级的有序列表，数字1还是1
   1. 这是二级的有序列表，阿拉伯数字在显示的时候变成了罗马数字
      1. 这是三级的有序列表，数字在显示的时候变成了英文字母
     
### 复选框列表
- [x] 需求分析
- [x] 系统设计
- [x] 详细设计
- [ ] 编码
- [ ] 测试
- [ ] 交付


## 块引用

### 常用于引用文本
> **“端”（endian）的起源**  
以下是Jonathan Swift在1726年关于大小端之争历史的描述：  
“……下面我要告诉你的是，命令全体臣民吃鸡蛋时打破较小的一端，违令者重罚。”

### 块引用有多级结构
> 数据结构
>> 树
>>> 二叉树
>>>> 平衡二叉树
>>>>> 满二叉树

代码高亮
----------
```Java
public static void main(String[]args){} //Java
```
```c
int main(int argc, char *argv[]) //C
```
```Bash
echo "hello GitHub" #Bash
```
```javascript
document.getElementById("myH1").innerHTML="Welcome to my Homepage"; //javascipt
```
```cpp
string &operator+(const string& A,const string& B) //cpp
```
表格
--------

表头1  | 表头2|
--------- | --------|
表格单元  | 表格单元 |
表格单元  | 表格单元 |

| 表头1  | 表头2|
| ---------- | -----------|
| 表格单元   | 表格单元   |
| 表格单元   | 表格单元   |

### 对齐
表格可以指定对齐方式

| 左对齐 | 居中  | 右对齐 |
| :------------ |:---------------:| -----:|
| col 3 is      | some wordy text | $1600 |
| col 2 is      | centered        |   $12 |
| zebra stripes | are neat        |    $1 |


diff语法
---------
其语法与代码高亮类似，只是在三个反引号后面写diff，
并且其内容中，以 `+ `开头表示新增，`- `开头表示删除。

```diff
+ 鸟宿池边树，僧敲月下门
- 鸟宿池边树，僧推月下门
```


--------------------------------
[csdn]:http://blog.csdn.net "我的博客"
[zhihu]:https://www.zhihu.com "我的知乎，欢迎关注"
[weibo]:http://weibo.com 
[baidu-logo]:http://www.baidu.com/img/bdlogo.gif "百度logo"
[weibo-logo]:/img/weibo.png "点击图片进入我的微博"
[csdn-logo]:/img/csdn.png "我的CSDN博客"