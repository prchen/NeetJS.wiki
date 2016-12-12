# NeetJS教程

* **NeetJS是一个JavaScript库。**
* **NeetJS是一个轻量级前端MVC框架。**
* **NeetJS以jQuery插件的形式工作。**
* **NeetJS可以实现数据到页面的绑定。**
* **NeetJS可以大幅降低在前端渲染界面的难度。**
* **NeetJS很容易学习。**

---

**在开始前您应具备的知识**

1. HTML
2. JavaScript
3. jQuery
4. AJAX
5. JSON

**如果您了解以下内容将会很有帮助**

1. AppML、AngularJS等具备类似功能的JS库。
2. PHP、Jsp、Jstl等在服务器端动态生成页面的语言或库。

**您将学到的东西**

1. 如何快速地在前端用JSON渲染出页面并在需要时快速地更新页面。
2. Web前后端分离，面向REST接口进行系统测试、系统开发的思想。

---

**本教程将包含很多实例**

教程中大部分实例将以以下的方式呈现。首先，会给出节选的核心代码：

```html
...
<div nt-class="org-neetjs-demo-hello">
<div nt-body>
    <h1>Hello NeetJS!</h1>
    <p>Welcome to use NeetJS tutorial, <span nt-html="title"></span> <span nt-html="name"></span></p>
</div>
</div>
<script type="text/javascript">
$(function () {
    $.neetjs.loadFromBody();
    $('body').ntInject({
        'class': 'org-neetjs-demo-hello',
        'data': {'title': 'Mr.', 'name': 'Chen'}
    });
});
</script>
...
```

然后给出节选的渲染结果并给出一个前往实例演示系统的链接：

```html
...
<h1>Hello NeetJS!</h1>
<p>Welcome to use NeetJS tutorial, <span>Mr.</span> <span>Chen</span></p>
...
```

[亲自试一下](https://neetjs.github.io/demo.html?case=tutorial_case_0)

在实例演示系统中，您将可以修改代码并点击“Submit Code”按钮来查看修改后的效果。

---

## 基础教程

在本部分教程中您将学会：
* 如何在自己的页面中使用NeetJS。
* NeetJS有哪些基础的功能以及怎样使用它们。

---

### NeetJS的代码结构

一个简单的使用了NeetJS的页面结构如下：

* head中引入jQuery和NeetJS。
* 定义页面加载时的初始化流程或一些使用到NeetJS的函数。
* body中写入NeetJS类的定义以及body中的其它内容。

```html
<!DOCTYPE html>
<html>
<head>
<meta charset="utf-8" />
<script type="text/javascript" src="/res/jquery.min.js"></script>
<script type="text/javascript" src="/res/jquery.neet.js"></script>
<!-- Init process -->
<script type="text/javascript">
$(function () {
    // Load classes
    $.neetjs.loadFromBody();
    $('.addBtn').click(function () {
        // Call a render method
        $('body').ntAppend({'class': 'org-neetjs-demo-hello'});
    });
});
</script>
<title>Hello NeetJS</title>
</head>
<body>

<!-- Definitions of NeetJS classes -->
<div nt-class="org-neetjs-demo-hello">
<div nt-body>
    <p>Hello NeetJS!</p>
</div>
</div>

<!-- Original body contents -->
<p><button class="addBtn">Add Some Content</button></p>

</body>
</html>
```

上例中，点击几次“Add Some Content”按钮后，body中的结果为：

```html
...
<body>
<p><button class="addBtn">Add Some Content</button></p>
<p>Hello NeetJS!</p>
<p>Hello NeetJS!</p>
<p>Hello NeetJS!</p>
...
</body>
...
```

[亲自试一下](https://neetjs.github.io/demo.html?case=tutorial_case_1)

NeetJS是通过“类”的方式来组织模块的，您也可以将NeetJS的“类”理解为MVC框架中的“视图”或是大部分模板引擎中“模板”的概念。一个NeetJS类的结构如下：
```html
<div nt-class="org-neetjs-demo-hello">
<div nt-head>
    <link rel="stylesheet" type="text/css" href="mycss.css" />
</div>
<div nt-body>
    <p>Hello NeetJS!</p>
</div>
</div>
```

其中，最外面包含nt-class属性的标签声明了名为“org-neetjs-demo-hello”的NeetJS类。每个NeetJS类中分为两个主要的组成部分，即一个带有nt-head属性的标签和一个带有nt-body属性的标签。

带有nt-head属性的标签代表了在使用本类时，HTML的head标签中所需加入的内容，如上例中，便是声明了在“org-neetjs-demo-hello”要使用link标签引入“mycss.css”。

```html
<div nt-head>
    <link rel="stylesheet" type="text/css" href="mycss.css" />
</div>
```

带有nt-body属性的标签代表了类所包含的实体内容的模板。

```html
<div nt-body>
    <p>Hello NeetJS!</p>
</div>
```
---

### NeetJS的调用方式

NeetJS提供了6中将渲染内容插入到页面中的方式，它们分别与jQuery中的一些函数的效果相对应：

```javascript
$(...).ntReplace(option); // use $(...).replace(renderResult)
$(...).ntInject(option);  // use $(...).html(renderResult)
$(...).ntPrepend(option); // use $(...).prepend(renderResult)
$(...).ntAppend(option);  // use $(...).append(renderResult)
$(...).ntBefore(option);  // use $(...).before(renderResult)
$(...).ntAfter(option);   // use $(...).after(renderResult)
```

其中，参数option是一个JS对象，以ntInject为例，介绍一下它的格式：

```javascript
$('body').ntInject({
    'class': 'org-neetjs-demo-mydatatable',
    'data': {
        'studentAmount': '2',
        'studentList': [
            {'studentId': '1', 'name': 'A'},
            {'studentId': '2', 'name': 'B'}
        ]
    }
});
```

option中“class”域会告诉NeetJS我们这次渲染的类是什么，而“data”域则是渲染时使用的数据。这类似于MVC框架中“Controller”层获取数据，将其封装到“Model”中，然后传给“View”层让其渲染出最终的界面的过程。“class”指出“view”的名字，“data”就是传给“view”的“model”。

***TODO: Add Example***

---

### 输出内容

NeetJS有两种基础的将数据输出到页面中的方式：

* 将内容作为html注入给元素。
* 将内容作为属性注入给元素。

#### nt-html

nt-html可以用于将变量/运算结果作为元素的内部html代码注入给标签：

```html
<div nt-class="org-neetjs-demo-hello">
<div nt-body>
    <h1 nt-html="textHeader"></h1>
    <p nt-html="textContent"></p>
</div>
</div>
<script type="text/javascript">
$(function () {
    $.neetjs.loadFromBody();
    $('body').ntInject({
        'class': 'org-neetjs-demo-hello',
        'data': {'textHeader': 'This is h1.', 'textContent': 'This is p.'}
    });
});
</script>
```

其结果将是：

```html
...
<body>
    <h1>This is h1.</h1>
    <p>This is p.</p>
</body>
...
```

***TODO: Add Example***

#### nt-attr

---

### 控制流

#### nt-if & nt-elseif & nt-else

#### nt-repeat



---

## 进阶教程

在本部分教程中您将学会：
* 如何控制类所依赖的html头部资源。
* NeetJS有哪些进阶的渲染指令及如何使用它们。
* 如何组合使用多种渲染指令。
* 如何自定义NeetJS类装载器实现类的自动加载。
* 如何借助AJAX进行页面的动态更新。

---

### nt-head详解

---

### 输出运算得到的结果

---

### 引入其他类

#### nt-replace
#### nt-inject
#### nt-prepend
#### nt-append
#### nt-before
#### nt-after

---

### 其他nt-*属性及其功能

---

#### nt-eval

#### nt-remove

---

### 组合指令

---

### 类装载器（ClasLoader）

---

### 与AJAX结合

---

## 结束语