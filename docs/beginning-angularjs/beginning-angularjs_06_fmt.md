# 4. 过滤器与模块

在处理从数据库检索到的数据时，你将会花费大量时间处理原始未格式化的数据。遇到格式异常的日期、小数点后位数过多的数字，以及全大写的姓名，这都是很常见的情况。请记住，数据并不总是以最适合我们应用的格式存储的，其原始用途可能完全服务于另一种不同的应用程序。然而，在向最终用户呈现数据时，我们需要一种处理这类问题的方法。AngularJS 过滤器通常正是实现这一目标的绝佳方式。

在本章中，我们将探讨 AngularJS 过滤器，包括内置过滤器以及自定义过滤器。我们还将探讨 AngularJS 模块，模块本身非常重要，并且是创建自定义过滤器的前提条件。

## 过滤器简介

AngularJS 过滤器会格式化表达式的值，以便向最终用户显示。它们实际上并不会改变底层数据，但会改变数据在应用了该过滤器的特定场景中的显示方式。

通过一个示例可以更容易理解这一点。首先，我们先准备一些示例数据（参见清单 4-1），以便应用一些过滤器。

*清单 4-1. 原始示例数据*

```javascript
<script>
  function MyFilterDemoCtrl($scope) {
    var someData = {
      firstName: 'JENNA',
      surname: 'GRANT',
      dateJoined: new Date(2010, 2, 23),
      consumption: 123.659855,
      plan: 'super-basic-plan'
    };
    $scope.data = someData;
  }
</script>
```

这类数据通常来自对 Web 服务或数据库的请求，但我们只需要一些示例数据，这样就可以在没有数据访问代码干扰的情况下学习 AngularJS 过滤器。这份虚构的数据（在清单 4-1 中我们将其捕获在一个名为`someData`的 JavaScript 对象中）代表了一些客户详细信息。从本节开始，我们将随着章节的深入使用这些数据，并首先初步了解 AngularJS 过滤器的语法。

我们要看的第一个过滤器将解决`firstName`和`surname`显示为大写的问题。为了稍加改进，我们将其转换为小写。要实现这一点，主要需要知道使用管道符`|`来调用过滤器。在本章后面，我们将探讨如何进一步改进这一点：保留首字母大写，仅将剩余字符转换为小写，这种技术称为首字母大写。

清单 4-2 展示了如何实现这一点。`MyFilterDemoCtrl`控制器唯一的任务就是让数据可用于视图。正如你在上一章中回忆的那样，将数据放入作用域（scope）即可实现此目标。

*清单 4-2. Angular 过滤器示例*

```html
<!DOCTYPE html>
<html>
<head>
  <title>清单 4-2</title>
  <script src="js/angular.min.js"></script>
  <script>
    function MyFilterDemoCtrl($scope) {
      var someData = {
        firstName: 'JENNA',
        surname: 'GRANT',
        dateJoined: new Date(2010, 2, 23),
        consumption: 123.659855,
        plan: 'super-basic-plan'
      };
      $scope.data = someData;
    }
  </script>
</head>
<body ng-app ng-controller="MyFilterDemoCtrl">
  <p>
    <!-- 未过滤的数据 -->
    <strong>名</strong>: {{data.firstName}}<br/>
    <strong>姓:</strong> {{data.surname}}
  </p>
  <p>
    <!-- 已过滤的数据 -->
    <strong>名</strong>: {{data.firstName | lowercase}}<br/>
    <strong>姓:</strong> {{data.surname | lowercase}}
  </p>
</body>
</html>
```

清单 4-2 展示了应用`lowercase`过滤器是多么简单。我们通过声明要过滤的值，后跟管道符`|`，再跟上过滤器名称来应用它。代码中最关键的部分已加粗显示。如图 4-1 所示，第一段显示了未过滤的原始数据，第二段则显示了过滤后的数据。

![A978-1-4842-0160-2_4_Fig1_HTML.jpg](img/A978-1-4842-0160-2_4_Fig1_HTML.jpg)

*图 4-1. `lowercase`过滤器——使用前后对比*

你得知存在一个名为`uppercase`的内置过滤器可能并不会感到惊讶，它显然用于将字符转换为大写。AngularJS 附带了一组其他实用的过滤器，我们将在下一节中介绍它们。然而，在了解这些之前，让我们退一步思考为什么要使用过滤器。毕竟，JavaScript 已经具备了执行此类任务所需的工具。例如，我们完全可以不借助过滤器，直接在控制器中添加将数据值转换为小写的代码。清单 4-3 采用了这种方法，并且产生了与清单 4-2 完全相同的结果。

*清单 4-3. 不使用过滤器实现相同结果*

```javascript
<script>
  function MyFilterDemoCtrl($scope) {
    var someData = {
      firstName: 'JENNA',
      surname: 'GRANT',
      dateJoined: new Date(2010, 2, 23),
      consumption: 123.659855,
```