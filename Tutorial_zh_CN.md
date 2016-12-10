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

**您将学到的东西**

---

**本教程将包含很多实例**

教程中大部分实例将以以下的方式呈现。首先，会给出节选核心的代码：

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

施工中。。。