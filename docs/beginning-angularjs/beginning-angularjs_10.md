# 7. 服务与服务器通信

在上一章中，我们探讨了如何利用 HTML 表单来呈现用户界面，以收集一组用户注册数据。不过，我们并未涉及该流程的下一步，即将数据发送到后端服务器进行处理。在本章中，我们将通过 Angular 服务来实现这一目标。由于 Angular 服务的用途远不止向服务器发送数据，我们首先会在更通用的层面上对其进行介绍。

“服务”一词在开发领域中已被过度使用，那么当我们谈论 Angular 服务时，究竟指的是什么？一个很好的理解方式是：将 Angular 服务视为一组紧密相关的函数，由 Angular 框架管理，并可在整个应用中随时调用。例如，你可以使用公司级的数据服务，使应用的任何部分都能向企业数据库发送和检索数据。而一个“营销与通信资产库”服务，则更为具体，能让你查找和检索图像及图像元数据。然而，在谈及 Angular 服务时，这类例子可能会让人误以为服务只涉及服务器通信和数据访问，但事实并非如此。在 Angular 中，甚至获取浏览器 `window` 对象的引用也可以通过服务实现：即内置的 `$window` 服务。你甚至可以使用内置的 `$animate` 服务来创建动画。

如果我们愿意，完全可以自己创建一个 JavaScript 对象，并为其赋予一组执行相关任务的方法。我们可以在需要时调用这个对象，并（或许有些天真地）将其描述为服务。这似乎与我刚才对 Angular 服务的描述颇为吻合，但又不完全一样。那么，Angular 服务究竟有何特别之处？诚然，Angular 自带了一系列非常有用的服务（我们稍后会介绍其中一部分），但问题的关键在于：它为我们提供了一个框架，使得服务能够被轻松管理。之所以说“轻松管理”，是因为没有这个框架的支持，这件事绝非小菜一碟。

如果你要独自处理此类任务，并且是认真的，那么你至少需要提出并解答以下问题：

*   何时何地才是实例化服务的最佳时机？
*   在整个应用中管理服务依赖关系的最佳方式是什么？
*   如何确保我的服务可进行单元测试且易于配置？
*   如何在控制器之间持久化和共享我的服务？

当然，诸如此类的问题，Angular 团队早已给出了解决方案。作为一名开发者，你只需学习一些实现细节，便可以安心地使用这一稳固且经过深思熟虑的解决方案。在我看来，这正是 Angular 服务如此特别的原因。

现在，我们对 Angular 服务有了宏观的了解，接下来就深入看看 Angular 自带的一些服务吧。

## 使用服务

如前所述，Angular 自带了一系列有用的内置服务。本章不会涵盖所有服务，但我们会介绍其中几个，足以让你了解它们能做什么以及如何使用。

### `$window` 服务

`$window` 服务本质上是对浏览器 `window` 对象的引用。在 JavaScript 中，可以使用内置的 `window` 引用来全局访问浏览器的 `window` 对象，但通常认为在使用 Angular 时最好避免这样做，因为它可能引发可测试性问题。相反，如果我们通过 `$window` 服务来引用它，就能保留更大的灵活性。例如，如果我们要在不存在浏览器 `window` 对象的非浏览器环境中测试服务，我们可以更轻松地将底层服务提供者切换为使用替代实现，该实现拥有与原对象完全相同的属性和方法。

遗憾的是，本书不涉及服务提供者和高级测试技术的使用，但这里真正需要牢记的是：通过使用服务，我们创建了一种抽象，使我们不必与特定实现紧密耦合。服务只是按我们的要求完成任务，而服务的使用者不必过多担心它是如何实现的，甚至不必担心其实现方式是否会改变。

如果你看一遍清单 7-1，就会发现我们通过控制器方法的匿名函数访问了 `$window` 服务。这里，我们将 `$scope` 指定为第一个参数（如同之前多次所做的那样），然后通过在此处指定来请求 `$window` 服务。

**清单 7-1.** `$window` 服务

```
<!DOCTYPE html >
<html ng-app="myapp">
<head>
    <title>Angular 服务</title>
    <script src="js/angular.min.js"></script>
    <script>
        var module = angular.module('myapp', []);
        module.controller("MyController", function ($scope, $window) {
            $scope.winWidth = $window.innerWidth;
        });
    </script>
</head>
<body ng-controller="MyController">
    <p>窗口宽度: {{winWidth}}px</p>
</body>
</html>
```

重要的一点是，我们并没有自行实例化这个服务。Angular 的依赖管理子系统在幕后替我们处理了这件事。这种技术是依赖注入的一个方面，这是一个相对复杂的话题，超出了本书的范围。不过，目前只需知道，以这种方式请求服务（而不是在控制器代码中自行声明和实例化它）是一个重大的好处。话虽如此，当我们下一节创建自己的服务时，你会对这里的运行机制有更深入的了解。

**注意**

与其他核心 Angular 标识符一样，内置服务始终以 `$` 符号开头。

将 `window` 对象视为服务，起初可能感觉有点奇怪，但这完全合乎逻辑。它包含一组我们希望在整个应用中随时可用的相关函数和属性。这正是一个服务！此外，因为它是一个服务，我们不必过分关注它是如何工作的，或者在其他上下文中应如何使用它。虽然你现在可能还是 Angular 新手，但专业级的测试是将来很可能会遇到的一种上下文。



### `$location` 服务

`$location` 服务基于 `window.location` 对象，能解析浏览器地址栏中的 URL，并将其提供给应用程序使用。当你在地址栏中修改 URL 时，这些变化会反映到 `$location` 服务中；反之，如果你修改 `$location` 服务中的值，浏览器地址栏也会随之更新。

乍一看，`$location` 服务似乎只是浏览器 `window.location` 对象的一个引用，但实际上它远不止如此。它与 Angular 框架的生命周期事件紧密集成，并且还完美支持 HTML5 history API（并为旧版浏览器提供自动降级支持）。一般而言，只要你的应用程序需要响应当前 URL 的变化，或者你想改变浏览器中的当前 URL，就应该使用这个服务。

**注意**

当浏览器 URL 改变时，`$location` 服务不会导致整个页面重新加载。如果需要实现页面重载，你应该使用 `$window.location.href` 属性。

清单 7-2 展示了 `$location` 服务的一个基本示例。在此例中，我们用它来显示当前 URL 以及 URL 各部分组成的列表。

**清单 7-2.** 使用 `$location` 服务

```
<!DOCTYPE html >
<html ng-app="myapp">
<head>
    <title>Angular Services</title>
    <script src="js/angular.min.js"></script>
    <script>
        var module = angular.module('myapp', []);
        module.controller("MyController", function ($scope, $location) {
            $scope.url = $location.absUrl();
            $scope.protocol = $location.protocol();
            $scope.host = $location.host();
            $scope.port = $location.port();
        });
    </script>
</head>
<body ng-controller="MyController">
<p>The URL is: {{url}}</p>
<ul>
    <li>{{protocol}}</li>
    <li>{{host}}</li>
    <li>{{port}}</li>
</ul>
</body>
</html>
```

与使用 `$window` 服务类似，我们只需在控制器的匿名函数中添加 `$location` 作为参数，即可请求该服务。在下一章中，我们将探讨如何更好地组织 HTML 视图，到那时你会看到 `$location` 服务在此情境下扮演着非常重要的角色。

### `$document` 服务

我们将简要介绍 `$document` 服务，以此作为本节的结尾。该服务本质上是浏览器 `window.document` 对象的一个 jqLite（或 jQuery）封装。请查看清单 7-3。

**清单 7-3.** 使用 `$document` 服务访问页面标题

```
<!DOCTYPE html >
<html ng-app="myapp">
<head>
    <title>Angular Services</title>
    <script src="js/angular.min.js"></script>
    <script>
        var module = angular.module('myapp', []);
        module.controller("MyController", function ($scope, $document) {
            $scope.docTitle = $document[0].title;
        });
    </script>
</head>
<body ng-controller="MyController">
    <p>The page title is: {{docTitle}}</p>
</body>
</html>
```

同样地，我们通过在控制器方法的匿名函数中指定 `$document` 作为参数来请求该服务。接着，我们用它来获取页面 `<title>` 元素的值，并将该值赋给 `$scope` 上的一个属性 `docTitle`。

Angular 通常不鼓励直接访问 DOM，因为它主要遵循声明式方法更优的原则。然而，有些情况下你确实需要直接访问，因此拥有像 `$document` 这样可用的服务是很好的。

#### 为什么要使用服务？

在阅读这些示例时，你可能会注意到一点：这些特定服务在功能上似乎并没有增加太多东西。例如，`$window` 服务似乎并没有提供多少普通 JavaScript `window` 对象所不具备的功能。虽然一些 Angular 服务（例如 `$http` 和 `$animation` 服务，我们将在后续章节中介绍）功能非常丰富，但我在此想传达的是：服务是 Angular 的核心组成部分。无论某个服务提供何种功能，我们访问服务的方式都是一致的，并且能带来重要的架构优势。

`$window` 服务为我们提供了抽象化的好处；我们并不特定地依赖于浏览器的 `window` 对象。因此，在更高级的场景中，我们实际上可以将其切换到其他实现。`$location` 服务也提供了类似的好处，并且它还被设计成能与 Angular 路由框架（我们也会在后续章节中介绍）完美配合。

Angular 服务是构建 Angular 应用程序的重要组成部分，因为它们是管理依赖关系的一种架构良好的方式，并且能极大地提高应用程序的健壮性。从服务的角度来思考应该并不困难，因为 Angular 大量使用了它们。随着时间和经验的积累，你将开始欣赏并认识到服务的好处，并且会更深入地理解应该在何时何地使用它们。



## 创建服务

Angular 服务提供了一种机制，用于在应用的整个生命周期内保存数据，并以一致的方式在控制器之间进行通信。由于服务以单例模式实现（即每个应用仅实例化一次的对象），因此每次使用服务时，你交互的都是同一个实例。Angular 也非常注重性能，它只会在你需要时才会创建服务，而不会提前创建。这些都是好消息，但这确实意味着我们在创建自己的服务时必须了解一些基本规则。

我们先从清单 7-4 开始，轻松入门。这个服务唯一的功能就是告诉我们当前日期和当前时间，但这足以让我们了解其运作机制。

**清单 7-4.** 一个基本的 Angular 服务

```
<!DOCTYPE html>
<html ng-app="myapp">
<head>
<title>Angular 服务</title>
<script src="js/angular.min.js"></script>
<script>
var module = angular.module('myapp', []);
module.factory('dateTimeService', function () {
    var dateTimeSvc = {};
    dateTimeSvc.getDate = function () {
        return new Date().toDateString();
    }
    dateTimeSvc.getTime = function () {
        return new Date().toTimeString();
    }
    return dateTimeSvc;
}).controller("MyController", function ($scope, dateTimeService) {
    $scope.theDate = dateTimeService.getDate();
    $scope.theTime = dateTimeService.getTime();
});
</script>
</head>
<body ng-controller="MyController">
<p>{{theDate}}</p>
<p>{{theTime}}</p>
</body>
</html>
```

在清单 7-4 中，你可以看到我们在模块上使用了 `factory` 方法。该方法接受两个参数，第一个参数是服务的名称。我们将此服务命名为 `dateTimeService`。第二个参数是工厂函数，它返回一个对象。这个对象被称为服务对象，它代表你最终将在应用中使用的服务。

当应用首次需要使用此服务时，框架会调用工厂函数。在这个例子中，它创建并返回的服务对象被称为 `dateTimeSvc`，并且每当再次需要该服务时，使用的都是这个对象。换句话说，这个服务对象一旦创建，就对整个应用通用。这一点非常重要，因为这意味着对该对象状态所做的更改在整个应用生命周期内都会持续生效。我们将在本章后面看到其影响。

由于我们工厂函数的主要目的是创建一个包含服务功能的对象，我们便专注于实现这一点。我们设置了一个空的 `dateTimeSvc` 对象，然后向其附加了两个服务方法：`getDate()` 和 `getTime()`。最后，我们将 `dateTimeSvc` 指定为返回值。

服务创建好后，是时候将注意力转向我们的控制器了，以便了解如何使用它。关于控制器函数，需要注意的主要一点是，它的第二个参数（匿名函数）请求 `dateTimeService` 的方式与我们之前查看内置服务时看到的完全一样。由于我们使用名称 `dateTimeService` 注册了服务，Angular 可以毫无问题地为我们解析此依赖关系。

图 7-1 展示了清单 7-4 的输出结果。结果仅仅是两个段落，包含我们对服务调用的返回值。

![A978-1-4842-0160-2_7_Fig1_HTML.jpg](img/A978-1-4842-0160-2_7_Fig1_HTML.jpg)

**图 7-1.** 运行中的 `dateTimeService`

这是一个相当精简的服务实现，但它涵盖了创建服务的基础知识。我们很快会再次看到这些相同的原则和步骤被应用，但首先，我们将稍微偏离主题，看一下即将到来的注册表单提交任务的一个相关方面：Promises API。

## Promises

JavaScript 的 Promises API 是一个新兴标准，已在主流浏览器中实现。这是一个相对深入的课题，但幸运的是，我们不必深究即可开始使用它。本质上，一个 promise 代表一个可能尚不可用，但将在未来某个时刻被解析的值。这个值通常是异步任务的结果，比如对远程服务器的 Ajax 调用，例如，我们将用于处理注册表单数据的 Ajax 调用。就像我们相互之间或对自己做出的承诺一样，一个 promise 可以处于不同状态。一开始，promise 处于待定状态。也就是说，已经做出了承诺，但仅此而已。在未来某个时刻，它将变成一个被履行的承诺或被打破的承诺。在 Promises API 中，我们将前者称为已兑现的 promise，后者称为已拒绝的 promise。

> **注意：** 一个 promise 只能成功或失败一次。此外，它不能从已兑现切换为已拒绝，反之亦然。

总体思路是，你创建回调函数，并将它们附加到 promise 的不同可能状态上。图 7-2 展示了这一总体概念。

![A978-1-4842-0160-2_7_Fig2_HTML.jpg](img/A978-1-4842-0160-2_7_Fig2_HTML.jpg)

**图 7-2.** promise 的作用

未完成的工作代表了用户点击我们的“注册”按钮后将发生的后端处理和网络通信。这两个过程都需要一些时间，但最终都会产生某种结果。与此同时，我们拥有 promise，一个代表这个尚不可知值的对象。此外，我们还有能力使用回调函数来响应 promise 的状态。

Promises API 非常复杂，旨在改进过去管理此类工作的方式。该 API 一个有趣的方面是，你可以将多个 promise 组合成一个更大的 promise。这在概念上就像向孩子承诺去动物园玩、去玩具店买玩具，然后回家路上吃冰淇淋。使用 promises，你可以编写非常清晰易读的代码，其本质意思是：“当所有这些事情都完成时，再做这件事。” 本书不会涉及那么深入，但我确实鼓励你进一步挖掘，如果你打算编写大量可能难以处理的异步 JavaScript 代码。

目前这一切都有点抽象，但我们现在已经准备好继续前进，看看服务器通信。很快，我们就会看到我们的代码如何使用 promises。



## 服务器通信

虽然我们不需要过多关注管理传入数据的后端流程，但我们确实需要知道如何通过网络传输这些数据。为此，我们将使用 Angular 的 `$http` 服务。该服务允许你通过浏览器的 `XMLHttpRequest` 对象与 Web 服务器进行通信。如果你有 jQuery 背景，那么这个服务与 jQuery 的 Ajax 方法类似。

请看清单 7-5，考虑到我们在上一节中介绍了 Promise，其中的部分内容可能已经可以理解。

清单 7-5. `$http` 服务初探

```
var promise = $http({method: 'POST', url: 'memberservices/register', data: theData});
promise.success(function (data, status, headers, config, statusText) {
    // 当响应可用时，将异步调用此回调函数
});
promise.error(function (data, status, headers, config, statusText) {
    // 如果发生错误或服务器返回了错误状态的响应，将异步调用此回调函数
});
```

如清单 7-5 所示，`$http` 服务是一个函数，它接受一个参数，即一个配置对象。虽然配置对象允许你配置许多不同的选项，但我们在这里尽量保持简单。我们通过其 `url` 属性提供了一个 HTTP 端点，并通过 `method` 属性使用了 HTTP POST 方法。我们还使用 `data` 属性传入我们想要发送到 Web 服务器的数据。在很多情况下，这就是 `$http` 服务完成其任务所需的全部内容。然而，通过使用配置对象，可以根据需要配置各种 HTTP 选项。

我们将 `$http` 服务的返回值（一个 Promise 对象）捕获到名为 `promise` 的变量中。由于 Promise 对象代表一个可能产生不同结果的事件，我们使用其 `success` 和 `error` 方法来处理这两种可能性。这两个方法都接受回调函数作为参数，并且每个函数都具有相同的签名。

```
function(data, status, headers, config, statusText) { }
```

回调函数的参数在表 7-1 中进行了概述。不过，我们主要关注前两个参数：`data` 和 `status`，稍后我们将在实际操作中看到它们。

表 7-1. 提供给成功和错误函数的参数

| 名称 | 类型 | 描述 |
| --- | --- | --- |
| `data` | string\|Object | 经过转换函数处理后的响应体 |
| `status` | number | 响应的 HTTP 状态码 |
| `headers` | function([headerName]) | 标头获取器函数 |
| `config` | Object | 用于生成请求的配置对象 |
| `statusText` | string | 响应的 HTTP 状态文本 |

接下来，让我们将 `$http` 服务用于我们自己的服务中，这个服务我们将命名为 `memberDataStoreService`。我们将使用这个新服务来处理注册表单数据，但这个服务还可以继续执行其他与会员相关的任务，例如处理登录和更改密码的功能。不过，我们在这里会保持简单，只关注注册功能。请看清单 7-6。

清单 7-6. `memberDataStoreService` 服务

```
var module = angular.module('myapp', []);
module.factory('memberDataStoreService', function ($http) {
    var memberDataStore = {};
    memberDataStore.doRegistration = function (theData) {
        var promise = $http({method: 'POST', url: 'memberservices/register', data: theData});
        return promise;
    }
    return memberDataStore;
});
```

关于清单 7-6，有几点需要注意。我们使用名称 `memberDataStoreService` 注册了我们的服务，并确保我们的工厂函数可以访问 `$http` 服务。接下来，我们创建了一个 `memberDataStore` 对象。这将是我们的工厂函数的返回值，也是我们可以挂载所有服务方法的对象。如前所述，我们这里只限于一个方法，即 `doRegistration()` 方法。

`doRegistration()` 方法只有一个参数：执行注册所需的数据。这些数据是通过注册表单从用户那里收集的。有趣的部分来了：这个方法返回通过调用 `$http` 服务创建的 Promise 对象。我们希望我们的服务负责与 Web 服务器的连接和数据传输，但我们绝对不希望它干涉我们的用户界面相关事务。正如你接下来将看到的，使用 Promise，我们可以转而从控制器代码中操作用户界面。

现在，我们准备查看一个更完整的代码清单。清单 7-7 是对我们在上一章构建的注册表单的重新设计。这次，它使用了我们的 `memberDataStoreService`。

清单 7-7. 使用我们的自定义服务

```
<!DOCTYPE html>
<html ng-app="myapp">
<head lang="en">
    <meta charset="UTF-8">
    <title>注册表单</title>
    <script src="js/angular.min.js"></script>
    <script>
        var module = angular.module('myapp', []);
        module.factory('memberDataStoreService', function ($http) {
            var memberDataStore = {};
            memberDataStore.doRegistration = function (theData) {
                var promise = $http({method: 'POST', url: 'memberservices/register', data: theData});
                return promise;
            }
            return memberDataStore;
        }).controller("MyController", function ($scope, memberDataStoreService) {
            $scope.person = {};
            $scope.person.newsletterOptIn = true;
            $scope.person.channels = [
                { value: "television", label: "电视" },
                { value: "radio", label: "广播" },
                { value: "social-media", label: "社交媒体" },
                { value: "other", label: "其他" }
            ];
            $scope.register = function () {
                $scope.firstNameInvalid = false;
                $scope.lastNameInvalid = false;
                $scope.emailInvalid = false;
                $scope.researchInvalid = false;
                $scope.showSuccessMessage = false;
                $scope.showErrorMessage = false;
                if (!$scope.registrationForm.firstName.$valid) {
                    $scope.firstNameInvalid = true;
                }
                if (!$scope.registrationForm.lastName.$valid) {
                    $scope.lastNameInvalid = true;
                }
                if (!$scope.registrationForm.email.$valid) {
                    $scope.emailInvalid = true;
                }
                if (!$scope.registrationForm.research.$valid) {
                    $scope.researchInvalid = true;
                }
                // 如果注册表单有效，则使用
                // memberDataStoreService 提交表单数据
                if ($scope.registrationForm.$valid) {
                    var promise = memberDataStoreService.doRegistration($scope.person);
                    promise.success(function (data, status) {
                        $scope.showSuccessMessage = true;
                    });
                    promise.error(function (data, status) {
                        $scope.showErrorMessage = true;
                    });
                    $scope.doShow = true;
                }
            }
        })
    </script>
    <style>
        body, input, select {
            font: normal 16px/1.4 Georgia;
        }
        input:not([type='checkbox']), select {
            width: 250px;
        }
        input, select {
            padding: 5px;
            margin-top: 12px;
        }
        input[name='email'].ng-dirty.ng-invalid-email {
            color: red;
        }
        input[name='email'].ng-dirty.ng-valid-email {
            color: green;
        }
        form span, .error {
            color: red;
        }
    </style>
</head>
<body>
    <div>
        <div ng-controller="MyController">
            <form name="registrationForm" ng-submit="register()" novalidate>
                <div ng-show="showSuccessMessage">
                    感谢您抽出时间注册！
                </div>
                <div class="error" ng-show="showErrorMessage">
                    您的注册似乎出现了问题。<br/>
                </div>
                <input type="text" placeholder="名字" name="firstName" ng-model="person.firstName" required/>
                <span ng-show="firstNameInvalid"><br/>请输入名字的值</span>
                <br/>



`<input type="text" placeholder="姓氏" name="lastName" ng-model="person.lastName" required/>`

`<span ng-show="lastNameInvalid"><br/>请输入姓氏的值</span>`

`<br/>`

`<input type="email" placeholder="邮箱" name="email" ng-model="person.email" required/>`

`<span ng-show="emailInvalid"><br/>需要提供有效的邮箱地址</span>`

`<br/>`

`<select name="research" ng-model="person.levels"`

`ng-options="obj.label as obj.value for obj in person.channels" required>`

`<option value="">您从何处得知我们？</option>`

`</select>             <span ng-show="researchInvalid"><br/>请告诉我们您从何处得知我们</span>`

`<br/>`

`<input ng-model="person.newsletterOptIn" type="checkbox" name="newsletterOptIn"`

`id="newsletterOptIn" value="newsletterOptIn"/>`

`<label for="newsletterOptIn">接收月度通讯</label>`

`<br/>`

`<input type="submit" value="注册"/>`

`</form>`

`</div>`

`</div>`

`</body>`

`</html>`

这里涉及的内容不少，其中大部分在上一章中已经介绍过，本章前半部分也有涉及。不过，请特别注意以**粗体**显示的代码。你会看到，在设置控制器时，我们请求了 `memberDataStore` 服务。在控制器方法接近结尾处，你会看到实际调用我们新建的 `memberDataStoreService` 服务。以下是该段代码的再次展示（列表 7-8）：

**列表 7-8.** 使用 `memberDataStoreService`

```
// 如果注册表单有效，则使用
// memberDataStoreService 提交表单数据
if ($scope.registrationForm.$valid) {
    var promise = memberDataStoreService.doRegistration($scope.person);
    promise.success(function (data, status) {
        $scope.showSuccessMessage = true;
    });
    promise.error(function (data, status) {
        $scope.showErrorMessage = true;
    });
    $scope.doShow = true;
}
```

提交无效数据没有任何意义，因此我们首先检查用户是否正确填写了所有必填字段。假设用户已正确填写，我们就可以使用 `memberDataStoreService.doRegistration` 方法将数据发送出去。请注意，该方法的参数是 `$scope.person`，其中包含表单录入过程中捕获的已验证数据。

当然，这并非流程的终点，我们仍需等待数据提交尝试的结果。这次尝试要么成功要么失败，我们通过 promise 对象的 `success` 和 `error` 方法对这两种可能性都做了处理。这两个方法都引用了我们放置在 HTML 表单顶部的一些额外 HTML 元素。以下是该段代码的再次展示（列表 7-9）：

**列表 7-9.** 聚焦成功与错误消息

```
<div ng-show="showSuccessMessage">
    感谢您花时间注册！
</div>
<div class="error" ng-show="showErrorMessage">
    您的注册似乎遇到了问题。<br/>
</div>
```

这两个 `div` 元素都使用了 `ngShow` 指令。一旦 promise 被解析，只会显示其中一个。成功方法会将 `showSuccessMessage` 设置为 `true`，或者错误方法会将 `showErrorMessage` 设置为 `true`。

到目前为止，我们所做的几乎足够了。不过，我们应该对此进行增强，以提供稍微更好的用户体验。让我们添加一个视觉提示，以便用户在单击“注册”按钮后知道正在进行某些操作。我们首先要做的，是在注册表单的“注册”按钮旁边添加一个小型加载动画。

我们要做的另一件事，是在“注册”按钮上使用 `ngDisabled` 指令。`ngDisabled` 指令非常有用。如果其表达式的值为 `true`，它将设置应用该指令的元素的 `disabled` 属性。在这里，我们用它来防止用户尝试多次单击按钮。

你可以在列表 7-10 和列表 7-11 中看到这些修订。请注意，列表 7-10 中的动画（一个 `.gif` 图片文件）位于一个 `span` 内部，其可见性由 `ngShow` 指令决定。

**列表 7-10.** 添加加载动画并禁用注册按钮

```
<input ng-disabled="working" type="submit" value="注册"/>
<span ng-show="working" style="padding-left:10px;">
    <img src="images/loading.gif"/>
</span>
```

列表 7-11 展示了我们对 `register()` 函数所做的更改。

**列表 7-11.** 指示正在进行中的工作

```
// 如果注册表单有效，则使用
// memberDataStoreService 提交表单数据
if ($scope.registrationForm.$valid) {
    $scope.working = true;
    var promise = memberDataStoreService.doRegistration($scope.person);
    promise.success(function (data, status) {
        $scope.showSuccessMessage = true;
    });
    promise.error(function (data, status) {
        $scope.showErrorMessage = true;
    });
    promise.finally(function () {
        $scope.working = false;
    });
    $scope.doShow = true;
}
```

我们做的第一件事是将 `$scope.working` 设置为 `true`。因此，得益于 `ngShow`，一旦用户点击“注册”按钮，加载动画就会出现（参见图 7-3）。当然，当工作完成时，我们希望它消失。为了实现这一点，我们只需将 `$scope.working` 设置为 `false`。这同时也负责启用和禁用“注册”按钮。

我们不能将此代码放在 `success` 方法中，因为如果发生错误，我们的表单将卡在工作状态。这会导致用户界面出现某种冲突。不过，我们可以将代码同时放在 `success` 和 `error` 方法中。这样做是可行的，但更好的方法是使用 promise 对象的 `finally` 方法。这是一种更简洁的方式来处理这类任务，即无论 promise 是被拒绝还是被履行，你都想执行的任务。

> **提示：** 无论 promise 的结果如何，`finally` 方法总是会被调用。

![A978-1-4842-0160-2_7_Fig3_HTML.jpg](img/A978-1-4842-0160-2_7_Fig3_HTML.jpg)

**图 7-3.** 点击注册按钮

### 处理返回数据

异步通信通常比简单地发送数据要复杂一些。某些场景要求我们处理 Web 服务器可能响应的数据。例如，用户名查找服务可能要求我们检查返回的值，以查看给定用户名是否存在于系统中。我们如何访问这些数据？错误处理呢？我们如何找出是否以及哪里出了问题？接下来我们来看看这些考量。

#### 访问返回数据

这可能是一个简单的事务标识符，或者是一个包含客户部分或全部购买历史记录的大型数据集；具体是什么并不重要。无论如何，这些信息，即服务器的响应，都由我们期望提供给 `success` 方法回调函数的 `data` 参数表示。列表 7-12 展示了如何向用户显示一个交易编号。

**列表 7-12.** 处理请求数据

```
promise.success(function (data, status) {
    $scope.successMessage = "您的事务标识符是 " + data.transactionID;
    $scope.showSuccessMessage = true;
});
```

此示例假设我们从服务器收到了一个 JSON 响应，并且该响应的结构类似于 `{"transactionID": "12587965"}`。当然，在你自己的项目中，你可能会遇到许多不同的结构，甚至是不同的格式，例如 XML。


好的，作为一名高级文档工程师和翻译员，我将遵循您的注意事项和示例，将给定的英文文本翻译成中文。


#### 处理错误

生活中一个不幸的事实是，事情并非总是一帆风顺。我们的应用程序会因为各种各样的原因产生错误。有些可能与网络相关，并且很可能不在我们的控制范围内。另一些可能是编码错误或配置问题——这些是我们完全可以控制的。无论错误来源如何，我们都应该做出适当的响应。一个很好的处理位置是在 Promise 对象的 `error` 方法中（参见清单 7-13）。

**清单 7-13.** 处理错误

```
promise.error(function (data, status) {
  if (status === 0) {
    $scope.errorMessage = "网络或 HTTP 级别问题";
  } else {
    $scope.errorMessage = "响应 HTTP 状态码为 " + status;
  }
  $scope.showErrorMessage = true;
});
```

这次，我们使用了 `status` 参数。这将通过向我们提供 HTTP 状态码来告诉我们服务器的响应情况。状态码在 200 到 299 之间被认为是成功的，因此你在 `error` 回调中不会看到任何此范围内的状态码。如果服务器由于某种网络或 HTTP 级别的问题而根本没有响应，你将得到 0 作为结果。

从用户角度来看，清单 7-13 并不是一种非常复杂的错误处理方式，但对于“快速浏览”的调试目的来说，它还是有些用处的。不过，理想情况下，你应该评估你的特定场景，并确定是否有任何方法可以从你自己的错误中恢复，或者更优雅地处理它们。

## 总结

在了解了一些 Angular 的内置服务之后，我们继续开发了自己的自定义服务，并在此过程中学习了一些关于 `$http` 服务的知识。我希望你已经看到，虽然创建自己的服务可能意味着额外的工作，但它们并不难创建，并且非常值得付出努力。

虽然指令占据了 Angular 的大部分荣耀，但我认为服务在某种程度上是稍显默默无闻的英雄。在本书中，我实际上只是浅尝辄止地介绍了它们的可能性和优点，但是，正如你所见，它们是一种非常强大的方式，可以将潜在复杂的逻辑与你的模型和视图逻辑隔离开来，并且它们是放置应用程序范围逻辑的理想位置。

# 8. 组织视图

AngularJS 在创建单页应用程序（通常称为 SPA）方面表现出色。鉴于 HTML5 的进步和更快互联网连接的可用性，这类应用程序已变得越来越普遍。通过 SPA，我们可以提供响应更快的用户体验，减轻 Web 服务器的负载，并受益于其他优势，例如能够更好地满足可能需要在离线状态下工作的用户的需求。然而，对于一个在单页请求期间下载大量内容的网站或 Web 应用程序来说，存在一个潜在的问题——组织和管理这些内容。

使用 Angular，我们可以通过 Angular 路由系统简洁而轻松地管理这种情况。正如你将看到的，这种方法为管理需要在单页应用程序上下文中提供大量内容（和功能）的应用程序提供了一个非常灵活且强大的解决方案。

理想情况下，我们应该能够告诉我们的应用程序内容驻留在哪里，而且，当用户请求内容时，它应该能够以最少的麻烦和复杂性找到并加载内容。这就是 Angular 路由系统发挥作用的地方。

在本章结束时，你应该能够熟练地掌握 Angular 系统最重要的部分——`$route` 服务及其相关的 Provider 和指令。然而，在我们研究这些之前，我们必须先下载并安装 `ngRoute` 模块。

## 安装 ngRoute 模块

由于 Angular 路由系统是在一个名为 `ngRoute` 的可选模块中定义的，因此我们必须先下载这个模块才能开始。为此，请访问 [`http://angularjs.org`](http://angularjs.org/)，点击下载，选择你需要的版本（本章中的代码清单使用的是 1.2.5 版本），然后点击“附加组件”(Extras) 旁边显示的“浏览附加模块”(Browse additional modules) 链接，如图 8-1 所示。

![A978-1-4842-0160-2_8_Fig1_HTML.jpg](img/A978-1-4842-0160-2_8_Fig1_HTML.jpg)

**图 8-1.** 下载附加模块

一个列出各种 Angular 模块的页面出现了。你需要将 `angular-route.js` 文件（或者如果你喜欢，也可以使用压缩版本 `angular-route.min.js`）下载到你的 angularjs 文件夹中。

在清单 8-1 中，你可以看到一个示例，展示了如何在一个新的 HTML 文件中为 `angular-route.js` 文件添加一个脚本元素。

**清单 8-1.** 添加对 `ngRoute` 模块的引用

```
<!DOCTYPE html>
<html ng-app="myApp">
<head>
<title></title>
<script src="angular.js"></script>
<script src="angular-route.js"></script>
</head>
<body>
<!-- 在此处编写 body 代码 -->
</body>
</html>
```

就是这样——这就是安装 Angular 路由系统的方法。现在让我们开始看看你能用它做些什么。

**注意：** 为什么将 `ngRoute` 定义在一个可选模块中？并非每个开发者都想使用 `ngRoute`，也许他们更喜欢使用其他路由系统或根本不使用路由系统。在这种情况下，如果用户不会使用 `ngRoute`，那么强迫他们下载它是没有意义的。

## 使用 URL 路由

你将通过一个我们将在本章中逐步创建的小型网站来了解路由。虽然它是个小型网站，但它足以展示路由系统的强大功能。它将包含一个首页、一个关于页面和一个联系页面。在一个传统的静态 HTML 网站中，我们会将这些内容结构化为三个独立的 HTML 文件，并且无疑会在三个页面中使用相同的导航元素和其他共同特性。然而，在本章中，我们将学习如何做类似的事情，但是使用 Angular 路由系统将这些页面注入到一个单独的容器或父视图页面中。

从技术上讲，我们可以提出一个不需要使用 Angular 路由系统或学习任何新内容的解决方案。例如，我们可以使用 `ngShow` 和 HTML `div` 元素来管理我们内容的可见性，并依赖控制器中的 `$scope` 变量来切换各个页面的显示或隐藏，或者按需加载它们。还有其他可能性，其中许多围绕着使用多功能的 `ngInclude` 指令。然而，由于控制器中需要额外的复杂性和代码，随着网站规模的扩大，这些技术可能会变得笨拙且越来越难以管理。我们真正想要的是，一种干净而简单的方法，将选择内容的任务与控制器分开，这样应用程序的内容就可以从应用程序的任何部分驱动。这就是路由允许我们做的事情。



### 定义路由

路由系统的核心是 `$route` 服务。该服务允许你创建一组 URL 与视图文件名之间的映射关系。这些映射通常被称为 URL 路由或简称为路由，它们与 `$location.path()` 方法返回的值紧密配合。当该值发生更改并匹配到某个路由时，对应的视图模板（由路由描述）将被加载并显示。清单 8-2 展示了一个基本路由。

**清单 8-2. 一个简单的路由**

```javascript
$routeProvider.when('/about', {
  templateUrl: 'pages/about.html',
  controller: 'aboutController'
});
```

如果这段代码列表看起来不太容易理解，不必过于担心。这只是对路由样貌的初步了解。首先，我们来考虑传递给 `$routeProvider.when()` 方法的两个参数的作用。第一个是路由系统要查找的路径，第二个是一个对象，它提供了当匹配到该路径时应执行的具体详细信息。这些详细信息——要加载的模板和要使用的控制器——正是这个特定路由所需的全部内容。将这段代码片段翻译成通俗语言，大致可以这样理解：

> 当 URL 的路径为 `/about` 时，使用 `aboutController` 加载视图模板 `/pages/about.html`。

让我们通过一个更完整的示例来了解其上下文。清单 8-3 是我们将要创建的小型网站的父页面。该文件 `index.html` 是网站的入口点。视图模板 `home.html`、`about.html` 和 `contact.html` 将由路由系统在需要时加载到该页面中。我们还有一个视图模板 `routeNotFound.html`，稍后将对此进行说明。

**清单 8-3. `index.html`，我们演示网站的入口页面**

```html
<!DOCTYPE html>
<html ng-app="app">
<head>
  <link rel="stylesheet" href="//netdna.bootstrapcdn.com/bootstrap/3.0.0/css/bootstrap.min.css"/>
  <link rel="stylesheet" href="//netdna.bootstrapcdn.com/font-awesome/4.0.0/css/font-awesome.css"/>
  <script src="angular.min.js"></script>
  <script src="angular-route.js"></script>
  <script>
    var app = angular.module('app', [ 'ngRoute' ]);
    app.config(function ($routeProvider) {
      // 配置路由
      $routeProvider
        .when('/', {
          // 主页的路由
          templateUrl: 'pages/home.html',
          controller: 'homeController'
        })
        .when(' pages/about', {
          // 关于页面的路由
          templateUrl: 'pages/about.html',
          controller: 'aboutController'
        })
        .when('pages/contact/', {
          // 联系页面的路由
          templateUrl: 'pages/contact.html',
          controller: 'contactController'
        })
        .otherwise({
          // 其他所有情况
          templateUrl: 'pages/routeNotFound.html',
          controller: 'notFoundController'
        });
    });
    app.controller('homeController', function ($scope) {
      $scope.message = '欢迎来到我的主页！';
    });
    app.controller('aboutController', function ($scope) {
      $scope.message = '了解更多关于我的信息。';
    });
    app.controller('contactController', function ($scope) {
      $scope.message = '联系我们！';
    });
    app.controller('notFoundController', function ($scope) {
      $scope.message = '似乎无法找到您要的页面';
      $scope.attemptedPath = $location.path();
    });
  </script>
</head>
<body ng-controller="homeController">
  <header>
    <nav class="navbar navbar-default">
      <div class="container">
        <div class="navbar-header">
          <a class="navbar-brand" href="/">我的网站</a>
        </div>
        <ul class="nav navbar-nav navbar-right">
          <li><a href="#"><i class="fa fa-home"></i> 主页</a></li>
          <li><a href="#about"><i class="fa fa-shield"></i> 关于</a></li>
          <li><a href="#contact"><i class="fa fa-comment"></i> 联系</a></li>
        </ul>
      </div>
    </nav>
  </header>
  <div id="main">
    <!-- 此处将注入内容 -->
    <div ng-view></div>
  </div>
</body>
</html>
```

稍后我们会回到这段代码列表，但目前请注意，我们已确保添加了对 `ngRoute` 模块的脚本引用，并通过以下代码行声明了对其的依赖。省略其中任何一个都将导致无法启动。

```javascript
var app = angular.module('app', [ 'ngRoute' ]);
```

我使用了 Bootstrap 框架来让这个演示网站看起来更美观。Bootstrap 是一个流行的前端框架，包含基于 HTML 和 CSS 的设计模板，适用于排版、表单、按钮、导航以及其他界面组件。许多 Web 设计人员和开发人员认为它不可或缺，因为它能让你快速构建外观漂亮的网站。开始使用 Bootstrap 非常简单。你可以在 [`getbootstrap.com`](http://getbootstrap.com/) 上找到更多信息。

图 8-2 展示了这个演示网站的成果。网站的每个部分基本上都具有相同的外观和感觉，因为视图模板（你很快就会看到）最终都成为这个单页的一部分。将代码的这些方面抽取出来后，我们真正拥有的只是 JavaScript 代码（稍后会提到）以及一个包含一些导航链接的页眉。我们看不到任何实际内容。然而，在列表末尾附近，我们遇到了 `ngView` 指令。该指令是路由系统的重要组成部分，其作用是将当前路由的渲染模板包含到主布局文件（本例中为 `index.html`）中。每次当前路由更改时，包含的视图都会根据我们配置路由的方式进行更改。

我们已将 `ngView` 声明为 `div` 元素上的一个属性；因此，该 `div` 元素就是内容注入的位置。让我们检查包含这些内容的四个视图模板。它们分别显示在清单 8-4、清单 8-5、清单 8-6 和清单 8-7 中。

**清单 8-4. 主页 `home.html`**

```html
<div class="jumbotron text-center">
  <h1>主页</h1>
  <p>{{ message }}</p>
  <div>
  </div>
</div>
```

**清单 8-5. 关于页面 `about.html`**

```html
<div class="jumbotron text-center">
  <h1>关于页面</h1>
  <p>{{ message }}</p>
  <div>
  </div>
</div>
```

**清单 8-6. 联系页面 `contact.html`**

```html
<div class="jumbotron text-center">
  <h1>联系页面</h1>
  <p>{{ message }}</p>
  <div>
  </div>
</div>
```

**清单 8-7. 路由未找到视图模板 `routeNotFound.html`**

```html
<div class="jumbotron text-center">
  <h1>这不太妙</h1>
  <p>{{message}}</p>
  <p class="has-error">{{attemptedPath}}</p>
</div>
```

这些视图模板看起来都一样，区别仅在于通过 `ngView` 指令引入父页面后所显示的内容。注意 `jumbotron` 和 `text-center` 类的使用。这些是 Bootstrap 定义的类，有助于我们进行布局。在 `routeNotFound.html` 视图模板的情况下，我还使用了 Bootstrap 的 `has-error` 类来将尝试访问的路径标红，以突出显示错误输入。

**图 8-2. 演示网站主页**

正如我所提到的，每次当前路由更改时，包含的视图（注入的内容）都会根据我们配置路由的方式进行更改。什么会导致当前路由更改？在我们的示例中，这发生在用户与 `index.html` 文件中的导航链接进行交互时。为了集中讨论这一点，我在清单 8-8 中再次列出了这些链接。

**清单 8-8. 入口页面 `index.html` 中的导航链接**

```html
<ul class="nav navbar-nav navbar-right">
  <li><a href="#"><i class="fa fa-home"></i> 主页</a></li>
  <li><a href="#about"><i class="fa fa-shield"></i> 关于</a></li>
  <li><a href="#contact"><i class="fa fa-comment"></i> 联系</a></li>
</ul>
```



你会注意到，这些链接在声明时使用了 `#` 字符，就像在 HTML 中定位命名锚点时一样。默认情况下，在为路由系统指定链接时，你应该使用这种风格的链接，因为在匹配过程中只会考虑第一个 `#` 字符之后的部分。基于这种匹配过程，让我们来看一些示例 URL，并考虑 `$location` 服务如何将它们分解成不同的组成部分（见表 8-1）。

**表 8-1.** `$location` 服务如何与 URL 协同工作

| http://localhost:63342/index.html#/ |
| --- |
| `$location.path()` | `/` |
| `$location.url()` | `/` |
| `$location.absUrl()` | `http://localhost:63342/index.html#/` |
| http://localhost:63342/index.html#/about |
| `$location.path()` | `/about` |
| `$location.url()` | `/about` |
| `$location.absUrl()` | `http://localhost:63342/index.html#/about` |
| http://localhost:63342/index.html#/contact?someParam=someValue |
| `$location.path()` | `/contact` |
| `$location.url()` | `/contact?someParam=someValue` |
| `$location.absUrl()` | `http://localhost:63342/index.html#/ http://localhost:63342/index.html#/contact?someParam=someValue` |

表 8-1 展示了 `$location` 服务的几个方法在不同 URL 上的作用，不过目前我们主要关注的是 `path()` 方法。路由系统正是通过这个方法来判断我们配置的路由是否匹配。让我们将注意力重新集中在 `index.html` 上，或者更具体地说，集中在已有的路由配置上。清单 8-9 展示了文件的这一部分。

**清单 8-9.** `index.html` 路由配置

```
var app = angular.module('app', ['ngRoute']);

app.config(function ($routeProvider) {

// 配置路由
$routeProvider
.when('/', {
// 首页的路由
templateUrl: 'pages/home.html',
controller: 'homeController'
})
.when('/pages/about', {
// 关于页面的路由
templateUrl: 'pages/about.html',
controller: 'aboutController'
})
.when('/pages/contact/', {
// 联系页面的路由
templateUrl: 'pages/contact.html',
controller: 'contactController'
})
.otherwise({
// 当所有路由都不匹配时
templateUrl: '/pages/routeNotFound.html',
controller: 'notFoundController'
});

});
```

值得重申的是，在创建应用模块时，我们声明了对 `ngRoute` 模块的依赖，因为缺少这个模块是 Angular 初学者遇到许多问题的根源。接下来，我们使用应用模块的 `config()` 方法来设置路由配置。虽然 `config()` 方法也可以用于其他配置目的，但在这里我们专门用它来设置路由系统。我们通过在其匿名函数参数中指定的 `$routeProvider` 参数来实现这一点。正是通过 `$routeProvider`，我们告诉路由系统我们希望它如何运作。

**警告**

你可能注意到了一些不寻常之处。我们谈论的是 `$route` 服务，但在 `config()` 方法中却使用了 `$routeProvider`。提供者是创建服务实例并暴露配置 API 的对象。你需要在 `config()` 方法中使用 `$routeProvider`，因为此方法有些特殊——它只能使用提供者，而不能使用服务。

路由提供者的 `when()` 方法会添加一个新的路由定义。正如我们讨论过的，这是通过传递给它的两个参数来实现的。在清单 8-9 中，第一个 `when()` 方法用于为首页创建路由。当路由系统能够将 `location.path()` 的值与 `'/'` 匹配成功时，它就会将模板 `'home.html'` 注入到 `ngView` 指令中，并将 `homeController` 设为它的控制器。

接下来的两个路由定义使用了 `'/pages/about'` 和 `'/pages/contact'`，逻辑相同。当然，在这些情况下，视图模板和使用的控制器是不同的。请特别注意这些路由中的正斜杠。例如，以下两个路由 `'/pages/about'` 和 `'pages/about'` 并不相同。注意后者缺少了正斜杠。如果没有这个正斜杠，你在浏览网站时可能会遇到“未找到”错误。请记住，URL 是相对于 `$location.path()` 方法返回的值进行计算的。

有时，路由可能无法匹配。这就是 `otherwise()` 方法发挥作用的地方。如果你在浏览器的地址栏中输入了一个不存在的 URL，就会触发 `otherwise()` 方法执行，并显示 `'routeNotFound.html'` 视图模板。当然，在这种情况下只需要一个参数，因为 URL 在此上下文中没有意义。

我们还为每个路由定义指定了一个控制器。清单 8-10 再次展示了这一点。除了最后一个，所有控制器都只是设置了一个 `$scope.message` 值，以便我们能够区分不同的页面。

**清单 8-10.** 视图模板的控制器

```
app.controller('homeController', function ($scope) {
$scope.message = '欢迎来到我的首页！';
});

app.controller('aboutController', function ($scope) {
$scope.message = '了解更多关于我的信息。';
});

app.controller('contactController', function ($scope) {
$scope.message = '联系我们！';
});

app.controller('notFoundController', function ($scope) {
$scope.message = '似乎无法找到您想要的页面';
$scope.attemptedPath = $location.path();
});
```

你可能已经正确推断出，最后一个控制器是对我们的 `otherwise()` 路由定义的补充。通过使用 `$location.path()`，这个控制器做了些更有趣的事情：它设置了 `$scope.attemptedPath` 的值，以便我们能够显示无效的 URL。这正是无法匹配的那个 URL。图 8-3 展示了其效果。

![A978-1-4842-0160-2_8_Fig3_HTML.jpg](img/A978-1-4842-0160-2_8_Fig3_HTML.jpg)

**图 8-3.** 路由未找到界面

如果你在此阶段加载并查看 `index.html` 文件，你将得到一个功能完整的（尽管是最简化的）网站。花些时间点击链接来回切换，观察 URL 的结构，并输入随机的 URL 来查看 `otherwise()` 方法的实际效果。做好准备后，我们将继续深入学习路由系统。



## 路由参数

我们迄今为止用于定义路由的 URL 相对简单，但有些不够灵活。这是因为对 `$location.path()` 的匹配必须是精确的。在许多情况下这完全没问题，但当我们需要向 URL 添加参数时就不适用了。请检查以下三个路由定义。

`$routeProvider.when("/product/123", { templateUrl: "product.html" });`

`$routeProvider.when("/product/789", { templateUrl: "product.html" });`

`$routeProvider.when("/product/926", { templateUrl: "product.html" });`

所有这些定义都使用了一个虚构的产品目录视图模板 `product.html`，但每个 URL 略有不同。每个 URL 都包含一系列不同的数字，代表产品 ID。如果我们有 50 多个产品，每个产品也都有自己唯一的 ID，难道我们要创建 50 多个路由定义吗？当然不是。幸运的是，我们可以通过路由参数来处理这种情况以及其他类似情况。

路由参数比我们目前看到的固定路由（或称静态路由）要灵活得多。为了演示其工作原理，我们将向联系人视图模板添加一个非常简单的联系表单，并使用一个路由参数来帮助我们确定其“主题”字段的初始状态。以下是修改后的联系人视图模板（清单 8-11）：

**清单 8-11. 修改后的联系人视图模板**

```
<div class="jumbotron text-center">
  <h1>Contact Page</h1>
  <form style="width:25%;margin:auto;" role="form">
    <div class="form-group">
      <input ng-model="subject" type="text" class="form-control" id="subject" placeholder="Subject">
    </div>
    <div class="form-group">
      <textarea class="form-control" id="message" placeholder="Message"></textarea>
    </div>
    <button type="submit" class="btn btn-default">Send Message</button>
  </form>
</div>
```

这里并没有什么特别复杂的内容；只是一个包含两个字段的基本表单。我们并非真正需要提交此表单，因此不会关注常规事项（例如字段验证和提交到服务器）。需要重点注意的是，我们在主题字段上设置了一个名为 `subject` 的绑定。此练习的目的是根据用户进入此视图模板的方式，预先填充主题字段。查看清单 8-12 时，这一点会更加清晰。这是之前看到的 `about.html` 文件，但已修改以支持此功能。

**清单 8-12. 修改后的关于视图模板**

```
<div class="jumbotron text-center">
  <h1>About Page</h1>
  <p>If you want to learn more about us <a href="#/contact/learn">please let us know</a>.</p>
  <p>If you want a free quote give us a call or inquire through <a href="#/contact/quote">our contact form</a>.</p>
</div>
```

同样，这里也没有什么特别复杂的内容，只是几个段落内容，其中包含几个链接。不过，请仔细观察这些链接，因为它们包含了我们的路由参数。这两个链接都有两个段：第一个链接的段是 `contact` 和 `learn`，第二个链接的段是 `contact` 和 `quote`。在这两种情况下，第二个段都充当路由参数，对应我们将要查看的路由定义（清单 8-13）。

**清单 8-13. 联系人视图模板的附加路由定义**

```
// route for the contact page with subject param
.when('/contact/:subject', {
  templateUrl: 'pages/contact.html',
  controller: 'contactController'
});
```

此路由中的第二个段作为对匹配 URL 中实际提供的任何值的引用。表 8-2 应该有助于阐明 `subject` 路由参数的可能值，并且它展示了一些无效值。

**表 8-2. `subject` 路由参数的可能值**

| URL | 匹配？ |
| --- | --- |
| `/contact/quote` | 是。路由参数的值为 `quote`。 |
| `/contact/learn` | 是。路由参数的值为 `learn`。 |
| `/contact/` | 段太少，不匹配 |
| `/contact/learn/more` | 段太多，不匹配 |

我们如何利用这一点来做些有用的事？第一步是提取路由参数的值。在此，我们将它用于一个简单的比较，以帮助我们确定要预先填充到主题文本框中的文本。如清单 8-14 所示，这是对 `contactController` 代码的修订。

**清单 8-14. 修订后的 `contactController`**

```
app.controller('contactController', function ($scope, $routeParams) {
  var subject = '';
  if ($routeParams['subject'] == "learn") {
    subject = 'I want to learn more about your services';
  } else if ($routeParams['subject'] == "quote") {
    subject = 'I would like to get a free quote';
  }
  $scope.subject = subject;
});
```

提取值很容易，只要我们将 `$routeParams` 服务提供给控制器，就像这里所做的那样。然后我们创建变量 `subject`，并将其初始化为空字符串。条件逻辑围绕着路由参数的值展开，在这里你可以看到通过其名称（也是 `subject`）检索该值。通过这种方式索引 `$routeParams` 服务，可以告诉我们 URL 中实际使用的值。至于它如何进入 URL，让我们看看我对 `about.html` 视图模板所做的更改（见清单 8-15）。

**清单 8-15. 创建包含路由参数值的 URL**

```
<div class="jumbotron text-center">
  <h1>About Page</h1>
  <p>If you want to learn more about us <a href="#/contact/learn">please let us know</a>.</p>
  <p>If you want a free quote give us a call or inquire through <a href="#/contact/quote">our contact form</a>.</p>
</div>
```

这里你看到了两个将把我们带到联系人视图模板的链接。`/contact/learn` 和 `/contact/quote` 都与 `/contact/:subject` 匹配。当然，路由参数 `subject` 在每种情况下都被赋予不同的值：前者为 `learn`，后者为 `quote`。清单 8-16 显示了新的路由配置。

**清单 8-16. 修订后的路由配置**

```
app.config(function ($routeProvider) {
  // configure the routes
  $routeProvider
  // route for the home page
  .when('/', {
    templateUrl: 'pages/home.html',
    controller: 'homeController'
  })
  // route for the about page
  .when('/about', {
    templateUrl: 'pages/about.html',
    controller: 'aboutController'
  })
  // route for the contact page
  .when('/contact', {
    templateUrl: 'pages/contact.html',
    controller: 'contactController'
  })
  // route for the contact page with subject param
  .when('/contact/:subject', {
    templateUrl: 'pages/contact.html',
    controller: 'contactController'
  })
  // when all else fails
  .otherwise({
    templateUrl: 'pages/routeNotFound.html',
    controller: 'notFoundController'
  });
});
```

你可以看到新的路由定义现在已投入使用。你也可以看到原始路由仍然有效。我们仍然需要它，以便可以继续在没有路由参数的情况下导航到联系人视图模板。另一种选择是删除它，并确保我们始终使用路由参数。这完全取决于你想要实现什么目标。在本例中，将其作为通用的备用方案是有意义的。

图 8-4 和图 8-5 显示了更新后的 `about.html` 和 `contact.html` 视图模板。图 8-5 是点击 `about.html` 视图模板中第二段链接的结果。你会看到其主题字段预先填充了文本“I would like to get a free quote”。

![A978-1-4842-0160-2_8_Fig5_HTML.jpg](img/A978-1-4842-0160-2_8_Fig5_HTML.jpg)

**图 8-5. 更新后的 `contact.html` 视图模板**



![A978-1-4842-0160-2_8_Fig4_HTML.jpg](img/A978-1-4842-0160-2_8_Fig4_HTML.jpg)

图 8-4. 更新后的 `about.html` 视图模板

### 贪婪路由 vs. 保守路由

像 `'/contact/:subject'` 这样的路由被称为保守路由。这实际上只是表示该路由可以匹配诸如 `'/contact/howareyou'` 这样的路径，但不会匹配 `'contact/how/are/you'`，因为后者包含了过多的 URL 段。保守路由对于匹配条件的要求非常严格。为了解释贪婪路由的工作原理，我们先考虑一个包含描述产品段的 URL，更具体地说，描述一件有多种尺寸、款式和颜色的衬衫。

`/product/123/medium/blue/loosefit`

`/product/698/large/green/snugfit`

基于我们已有的知识，这并不构成问题；我们可以使用保守路由。这样的路由看起来是这样的：

```
when('/product/:id/:size/:color/:fit', {
    templateUrl: 'pages/product.html',
    controller: 'productController'
});
```

在我们的控制器内部，我们可以像之前一样使用 `$routeParams` 来访问每个值。例如，`$routeParams['color']` 会给我们颜色，而 `$routeParams['size']` 会给我们尺寸。然而，这仍然是一个保守路由。为了匹配，它需要一个包含全部五个段的 URL。使用贪婪路由，你可以这样做：

```
when('/product/:id/:data*', {
    templateUrl: 'pages/product.html',
    controller: 'productController'
});
```

请注意，`data` 参数后缀的星号本质上表示“匹配任何至少有**三个**段的路径，其中**第一个**段是 `product`”。第二个段将被分配给路由参数 `id`，而其余段将被分配给路由参数 `data`。

**提示**

一个贪婪路由参数由冒号、名称和最后的星号表示。贪婪路由参数与保守路由参数的关键区别在于，后者匹配**一个**段，而前者会匹配尽可能多的段。

我个人以前从未需要使用过这种路由参数，但它们在特定场景下可能很有用。例如，也许有些衬衫没有修身或宽松款可选，而有些衬衫则有更多选项。在这种情况下，贪婪路由就很灵活，因为选项较少或较多仅仅对应着较少或较多的 URL 段。

### 路由配置选项

我们还没有完全了解 Angular 路由系统的所有知识，不过我们确实已经回顾了足够让你能良好起步的内容。在我结束本章之前，我想留给你一些额外配置选项的参考，如表 8-3 所示，至少让你了解一下还有哪些可用选项。

表 8-3. 路由配置选项

| 名称 | 描述 |
| --- | --- |
| `controller` | 指定要与路由显示的视图相关联的控制器名称 |
| `controllerAs` | 指定用于控制器的别名 |
| `template` | 指定视图的内容。（可以表示为字面量 HTML 字符串或返回 HTML 的函数。） |
| `templateUrl` | 指定路由匹配时要显示的视图文件的 URL。（可以表示为字符串或返回字符串的函数。） |
| `resolve` | 指定控制器的一组依赖项 |
| `redirectTo` | 指定路由匹配时浏览器应重定向到的路径。（可以表示为字符串或函数。） |
| `reloadOnSearch` | 当为 `true`（默认值）时，仅当 `$location` 的 `search` 和 `hash` 方法返回的值发生更改时，路由才会重新加载。 |
| `caseInsensitiveMatch` | 当为 `true`（默认值）时，路由匹配 URL 时不考虑大小写。 |

一个特别有趣的替代方案是 `template` 选项（参见清单 8-17）。它与 `templateUrl` 选项类似，但不同之处在于，它允许你直接在路由配置选项中创建模板（而不是使用视图模板文件）。在大多数情况下，这当然不是推荐的做法，但当你不需要特定视图模板时，它可能会很有用。

清单 8-17. Template 选项

```
.otherwise({
  template: '<h1>Oops</h1>' +
  '<p>Sorry, page not found</p>'
});
```

使用 `template`，清单 8-17 展示了这种方法的实际应用。如你所见，我们并没有指定路径；而是使用了一个包含一些 HTML 的字符串值。正如我提到的，除非有特定的理由，否则通常你不会想使用这种方法。我在此展示它的主要目的是为了阐明 `template` 和 `templateUrl` 之间的区别。

如表 8-3 所示，除了接受字符串值之外，`template` 和 `templateUrl` 都可以接受函数作为值。此函数本身必须返回一个字符串。以下两个路由定义在功能上是等价的。

```
when('/portfolio', {
  templateUrl: function () {return 'contact.html';},
  controller: 'contactController'
});

when('/portfolio', {
  templateUrl: 'contact.html',
  controller: 'contactController'
});
```

当然，在这个例子中使用基于函数的替代方案可能意义不大。使用基于字符串的方法更简单、更清晰。基于函数的方法真正的优势在于它可以实现动态化。

清单 8-18 中的示例更能体现这一点。这里，我们假设有十个个人作品页面，每个页面展示一个不同的作品。每个作品都有自己的视图模板，命名为 `portfolio1.html`、`portfolio2.html`、`portfolio3.html`，一直到 `portfolio10.html`。

清单 8-18. 动态的 `templateUrl` 值

```
when('/portfolio', {
  templateUrl: function () {
    // 生成一个 1 到 10 之间的数字
    var num = Math.floor((Math.random() * 10) + 1);
    // 使用这个数字生成指向
    // 十个视图模板之一的路径
    return 'pages/portfolio' + num + '.html';
  },
  controller: 'contactController'
});
```

分配给 `templateUrl` 的函数现在变得更有趣了。这个函数生成一个 1 到 10 之间的随机数，并将这个数字附加到文件名的末尾。每次函数运行时，都会生成一个不同的文件名。因此，每次都可能显示一个不同的个人作品视图模板。



### HTML5 模式

本章前面我已指出，默认情况下，链接使用 `#` 字符声明。使用 `#` 字符只是因为我们不希望浏览器向服务器发起实际的 HTTP 请求。例如，如果去掉它，像下面这样的 URL 就会向服务器发起请求。

`http://mydomain/index.html/about`

然而，如果我们像下面的 URL 那样保留 `#` 字符，浏览器就不会向服务器发起 HTTP 请求，因为 `#` 字符告诉浏览器我们是在当前加载页面的某部分查找内容。

`http://mydomain/index.html#/about`

实际上，这种整体方法只是针对非 HTML5 浏览器的一种变通方案。它运行良好，并且在你不确定目标受众的情况下，或许是使用的最佳方法。然而，还有一种更简洁的方案。你可以启用 HTML 模式。在该模式下，`#` 字符不再是必需的。这样做可能出于几个原因：你希望获得更美观的 URL，以及更利于搜索引擎优化的 URL。

启用 HTML5 模式并不特别困难，但确实需要一些 Web 服务器配置，并且对浏览器和 Web 服务器如何处理链接有相对较好的理解。我选择保留默认模式，以免在这本入门级书籍中把问题复杂化，但你应该了解这个选项，并且我鼓励你进一步探究。

**提示**

关于 HTML5 模式的官方介绍可以在 `https://docs.angularjs.org/guide/$location` 找到。

## 总结

组织你的视图模板并不是特别困难，但可能需要一些规划和熟悉路由。你不一定非要使用路由系统，但如果你想要一种简洁明了的方式，将选择内容的职责从控制器中分离出来，使得应用内容可以从应用的任何部分驱动，那么它是一个绝佳的选择。

当然，组织视图模板时还有其他因素需要考虑，比如如何命名文件以及如何构建文件系统。因此，你应该将路由系统视为你武器库中又一个强大的工具。

# 9. AngularJS 动画

为你的页面元素添加动画可以很有趣，但也容易做得过头。当然，你应该仅以有益的方式使用动画来支持你的应用。在某些场景下，淡入消息或视图，而非让它们突然出现，对用户来说可能是一种更有用且不那么突兀的体验。或许你可能希望加入一些微小的缩放或变换效果，以吸引用户注意某个已发生的事件——例如，文件上传完成。在本章中，我们将探讨如何实现这些效果。但归根结底，你是否将新能力用于正途还是歧途，仍取决于你自己。

`$animate` 服务是 Angular 用于让你的应用生动起来的核心，但正如你很快将看到的，你并不会直接与这个服务交互。相反，Angular 使用 CSS 和一些命名约定来简化事情。一旦你理解了这一切是如何运作的，你将能够创造更丰富的用户体验。然而，如果你不小心，也可能创造出更令人厌烦的体验！

在开始之前，我们首先必须下载 `ngAnimate` 模块。这个过程与我们上一章下载 `ngRoute` 模块的过程非常相似。

## 安装 ngAnimate 模块

Angular 的动画功能位于一个名为 `ngAnimate` 的可选模块中，因此我们必须先下载它才能开始。就像我们需要 `ngRoute` 模块时那样，访问 [`http://angularjs.org`](http://angularjs.org/) ，点击下载，并选择你需要的版本。（本章中的代码示例使用的是 1.2.5 版本。）然后点击“额外功能”（Extras）旁边显示的“浏览更多模块”（Browse additional modules）链接，如图 9-1 所示。

![A978-1-4842-0160-2_9_Fig1_HTML.jpg](img/A978-1-4842-0160-2_9_Fig1_HTML.jpg)

图 9-1.

下载额外模块

一个列出各种 Angular 模块的页面会出现。你需要下载 `angular-animate.js` 文件（如果你愿意，也可以是压缩后的版本 `angular-animate.min.js`）到你的 `angularjs` 文件夹中。在本章后面的“应用动画”部分，你将看到如何声明对该模块的依赖。

## CSS 动画概述

在 Angular 中可以使用 JavaScript 来创建动画，但在大多数情况下，CSS 是更受青睐的方式。鉴于 Angular 应用中通常执行的动画性质，CSS 通常是更简单、更自然的选择。而且，由于大多数 Web 浏览器的优化，CSS 动画的性能也远优于 JavaScript 动画。

考虑到这一点，在查看如何将这些技巧应用于 Angular 环境之前，我们将对 CSS3 动画功能进行一次快速浏览。如果你已经精通 CSS3，可以随意跳过本节，或将其用作简单回顾。

CSS 动画是一个相对较大的主题，其中大部分内容属于较新的 CSS3 规范。需要现代 Web 浏览器才能查看大多数新的动画特性——如果你的用户使用较旧浏览器，这一点需要牢记。好的一面是，在许多情况下，动画能优雅地降级。例如，一个淡入消息的应用，可能会简单地突然显示该消息，而不是逐渐淡入——这并不会造成什么严重后果。显然，如果这对你来说是个问题，你应该测试你的应用，以确保它在这些场景下仍能正常工作。

总的来说，CSS3 动画包含三个主要部分：变换、过渡以及更高级的基于关键帧（Keyframe）的动画。它们并非互斥，你当然也不需要成为所有三个方面的专家才能很好地利用动画。我们将在此处探讨变换和过渡，因为它们最容易上手，并且在编写 Angular 应用时能满足你大部分需求。首先，我们来看变换。



### 变换

你可以通过多种方式变换网页元素：旋转、缩放、移动，或沿水平和垂直轴进行扭曲（这一过程称为斜切）。例如，利用变换，你可以让图像在用户鼠标悬停时放大。你甚至可以同时应用多种变换，比如同时旋转元素并放大其尺寸。

负责变换的 CSS 属性名称很直观，就叫 `transform` 属性。它需要指定你想要的变换类型以及一个数值，用于指示元素变换的程度。例如，要旋转一个元素，你可以使用关键字 `rotate`，后跟旋转的角度值。

设置变换其实出奇地简单。清单 9-1 展示了一个实际案例。

**清单 9-1.** 一个基本变换

```
<!DOCTYPE html>
<html>
<head>
<title>基本变换</title>
<style>
#square {
width: 150px;
height: 150px;
margin:4em;
border: solid 3px green;
background-color: red;
}
#square:hover {
transform: scale(1.3) rotate(20deg);
}
</style>
</head>
<body>
<div id="square"></div>
</body>
</html>
```

这里有一个 `id` 为 `square` 的 `div` 元素。在 CSS 中，我们为其设置了一些基本样式，这样当在浏览器中加载时，它看起来就是一个带有绿色边框的红色方块。我们关注的部分是 `#square:hover` 中使用的 `transform` 属性。这里我们同时添加了两种效果：缩放和旋转。`scale` 函数接受一个数字作为参数，即缩放因子 1.3，这会使元素比初始大小稍微放大一些。`rotate` 函数接受一个数字，并后缀 CSS 单位 `deg`，这会使元素旋转 20 度。

**提示**  
某些 CSS 单位，比如 `deg`，含义很直观。而其他一些单位，比如前面 CSS 代码中 `margin` 规则里使用的 `em` 单位，往往不那么直观。`em` 等于当前字号。这意味着，例如，如果文档字号是 12 pt，那么 1 em 就等于 12 pt。与作为绝对度量单位的像素不同，`em` 是可伸缩的。这意味着 2 em 等于 24 pt，0.5 em 等于 6 pt，依此类推。由于这种可伸缩性及其对移动设备友好的特性，`em` 在网页文档中越来越受欢迎。

这种效果实现起来出奇地简单。图 9-2 展示了它在网页浏览器中的效果。左侧是初始状态，右侧是变换后的状态。

![A978-1-4842-0160-2_9_Fig2_HTML.jpg](img/A978-1-4842-0160-2_9_Fig2_HTML.jpg)

**图 9-2.** 使用 `scale` 和 `rotate` 的变换，前后对比

这看起来很不错，而且总的来说，变换有许多实际用途，但这实际上只是两帧动画。因为当用户将鼠标悬停在 `div` 元素上时，变换会立即应用。瞬间元素就从未旋转状态变为旋转状态。通常，让浏览器在两种状态之间创建平滑过渡，能实现更令人满意的效果。这就引出了 CSS 过渡。

关于本节中的这个以及其它代码清单，非常重要的一点是：我省略了浏览器厂商前缀。我这样做仅仅是为了避免混乱和重复，但实际情况是，你需要在你的项目中使用它们。例如，前面的 `transform` 属性通常看起来像下面这样：

```
-webkit-transform: scale(1.3) rotate(20deg);
-moz-transform: scale(1.3) rotate(20deg);
-o-transform: scale(1.3) rotate(20deg);
-ms-transform: scale(1.3) rotate(20deg);
transform: scale(1.3) rotate(20deg);
```

浏览器开发者使用 CSS 浏览器厂商前缀来添加可能不属于正式规范的新浏览器特性，以及在尚未定稿的浏览器规范中实现某些功能。这导致了一种不太理想的情况：你需要尽可能覆盖全面，以确保变换在不同浏览器中都能正常工作。如果你是 `SASS` 和 `Stylus` 这类 CSS 预处理器的爱好者，你会习惯浏览器厂商前缀被自动处理。如果你不喜欢这类工具，或者尚未发现它们，我建议你考虑选用一个。这些工具拥有广泛的功能，可以使 CSS 更直观，并大大提高你的工作效率。

**提示**  
你可以通过 [`http://sass-lang.com/`](http://sass-lang.com/) 了解更多关于 `SASS` 的信息。`Stylus` 是 `SASS` 的一个不错的替代品，你可以通过 [`http://learnboost.github.io/stylus/`](http://learnboost.github.io/stylus/) 了解更多。还有其他优秀的 CSS 预处理器；以上两个恰好是我个人使用过，并发现它们非常有效且得到良好支持的。



### 过渡

变换本身可以很有趣，但与 CSS3 过渡结合使用时，它们会变得更加有趣。过渡就是从一组 CSS 属性到另一组 CSS 属性的动画，该动画会在指定的时间段内发生。过渡有四个关键职责：它必须控制要动画化的属性、动画的持续时间、动画的类型，以及（可选）开始动画之前等待的时间。

过渡不能独立存在；在创建过渡之前，我们需要准备一些东西。具体如下：

*   **两种样式：** 一种样式表示元素的初始外观，另一种表示过渡的结束状态。例如，一个元素从正常大小开始，过渡到两倍大小。
*   **过渡属性：** 这是使动画成为可能的特殊成分。通常，你将过渡属性应用于元素的初始样式，即定义动画开始前元素外观的样式。
*   **触发器：** 触发器是导致两种样式之间过渡的动作。在 CSS 中，你可以使用几个伪类来触发动画：`:hover`、`:active`、`:focus` 等。你也可以使用 JavaScript 来触发动画。请记住，你只需在元素上设置一次过渡。当触发器不再适用时，浏览器将负责从一个样式到另一个样式，再回到原始样式的动画。

查看清单 9-2。这是一个非常基本的示例，但它展示了上述各点的实际应用。

**清单 9-2. 过渡的实际应用**

```
<!DOCTYPE html>
<html>
<head>
<title>一个基础过渡</title>
<style>
.navButton {
  width: 100px;
  text-align: center;
  padding: .3em;
  background-color: orange;
  color: #000000;
  /* 在 0.5 秒内过渡 width、color 和 background-color */
  transition: width .5s, color .5s, background-color .5s
}
.navButton:hover {
  width: 110px;
  background-color: green;
  color: #ffffff;
}
</style>
</head>
<body>
<div class="navButton"> 首页 </div>
<div class="navButton"> 关于我们 </div>
<div class="navButton"> 联系我们 </div>
</body>
</html>
```

如你所见，我们有两个类：第一个设置过渡，第二个是该过渡的结束状态。我们还明确指出了要过渡的属性以及完成过渡所需的时间。我们为每个过渡持续时间设置了 `.5s`（半秒）的值，尽管实际上可以为每个 CSS 属性赋予不同的持续时间值（这可以产生一些非常有趣的效果）。

当用户悬停在 `.navButton` 元素之一上时，过渡被触发。你也可以使用其他伪类作为动画的触发器，例如，当用户通过 Tab 键进入或点击表单字段时（使用 `:focus` 伪类），将该字段过渡到新的颜色。你不仅限于使用伪类；你也可以自己创建触发器，使用 JavaScript 编程式地添加和移除类。

当然，我无法展示动画的截图，但图 9-3 说明了开始和结束状态。当鼠标悬停在“关于我们”的 `div` 上时，我们可以看到我们指定的每个属性确实从一组值过渡到了另一组值。

![A978-1-4842-0160-2_9_Fig3_HTML.jpg](img/A978-1-4842-0160-2_9_Fig3_HTML.jpg)

**图 9-3. 过渡**

当你将变换与过渡结合使用时，事情会变得非常有趣，因此我将以一个关于如何实现这一点的示例来结束本章。实际上，你已经知道如何做，因为 `transform` 和其他属性一样，是一个属性；因此，它可以被过渡。查看清单 9-3。

**清单 9-3. 结合变换与过渡**

```
<!DOCTYPE html>
<html>
<head>
<title>变换与过渡</title>
<style>
.navButton {
  width: 100px;
  text-align: center;
  padding: .3em;
  background-color: orange;
  color: #000000;
  transition: all .5s;
}
.navButton:hover {
  width: 110px;
  background-color: green;
  color: #ffffff;
  transform:rotate(-6deg);
}
</style>
</head>
<body>
<div class="navButton"> 首页 </div>
<div class="navButton"> 关于我们 </div>
<div class="navButton"> 联系我们 </div>
</body>
</html>
```

这与清单 9-2 基本相同，不同之处以粗体显示。请注意这里更简洁的过渡声明。我们声明所有属性都可以进行过渡，并且每个属性都应在半秒内完成。主要的补充是我们在 `.navButton:hover` 中看到的 `transform` 属性。在这里，我们设置了一个旋转 -6 度的结束状态，并假设初始状态中隐式存在默认的（0 度）旋转。图 9-4 显示了开始和结束状态。

![A978-1-4842-0160-2_9_Fig4_HTML.jpg](img/A978-1-4842-0160-2_9_Fig4_HTML.jpg)

**图 9-4. 结合变换的过渡**

变换的一个不寻常的方面是它们并不真正关心周围发生了什么。也就是说，它们会遮挡其他元素，而不是将它们推开。如图 9-4 所示，“关于我们”的 `div` 遮挡了它原本整齐位于其间上下的 `div` 的右下角和左上角。这不是一件好事或坏事；只是在计划你的效果或动画如何工作时需要注意这一点。

CSS3 动画远不止这里提供的一小部分内容，但这应该足以帮助你开始在 Angular 中应用动画。网上有大量的教程，并且有数本关于该主题的优秀书籍。我发现 Dudley Storey 所著的《Pro CSS3 Animation》（Apress, 2012）是一本特别专注且有用的参考资料。



## 应用动画

在 Angular 中应用动画时，您无需直接操作 `$animate` 服务。相反，您需要使用支持的指令，并在编写 CSS 时遵循特定的命名约定。本质上，您是通过 CSS 钩子与 `$animate` 服务交互，这些钩子允许 Angular 在指令生命周期的特定节点触发您的动画。随着本节的深入，您会逐渐理解这个概念。

我们直接来看一段代码。代码清单 9-4 展示了一种相当简单且常见的动画类型：典型的淡入效果。此动画用于在点击“切换内容”按钮时，使一小段内容淡入。

**代码清单 9-4.** 基础淡入动画，`animate-one.html`

```
<!DOCTYPE html>
<html ng-app="app">
<head>
<title>应用动画</title>
<script src="js/angular.min.js"></script>
<script src="js/angular-animate.js"></script>
<script>
var app = angular.module('app', [ 'ngAnimate' ]);
app.controller('homeController', function ($scope) {
$scope.on = false;
});
</script>
<style>
/* 动画起始状态 */
.my-first-animation.ng-enter {
transition: .5s all;
opacity: 0;
}
/* 动画结束状态 */
.my-first-animation.ng-enter.ng-enter-active {
opacity: 1;
}
</style>
</head>
<body ng-controller="homeController">
<button ng-click="on=!on">切换内容</button>
<div class="my-first-animation" ng-if="on">
此内容将在半秒内淡入。
</div>
</body>
</html>
```

代码清单 9-4 中有几点非常重要。我们通过一个脚本引用来确保引入了 `ngAnimate` 模块，并且在创建应用程序模块时声明了对该模块的依赖。这些步骤在代码中以粗体显示，是当您遇到动画无法正常工作时，我建议您首先检查的步骤。

控制器除了设置一个名为 `on` 的简单布尔变量外，几乎没做其他事情。我们稍后再说明其用途。有趣的是，尽管我们在执行动画，但控制器中却没有更多操作，这主要是因为基于 CSS 与 `ngAnimate` 服务交互的方式。我们现在就来了解一下。

我们有两个 CSS 类：一个用于设置动画的起始状态，包括我们想要使用的过渡效果；另一个是动画的结束状态。我们知道这是一个淡入效果，因为可以看到透明度从 0 开始，以 1 结束，并且过渡效果指定这应该在半秒内完成。此时，我们已经设置了执行动画所需的类，但尚未告知 Angular 如何以及何时使用这些类。我们需要某种方法将其与 `$animate` 服务连接起来。这就是我之前提到的命名约定发挥作用的地方。

我们设置的两个 CSS 类会被 Angular 使用，但是如何以及在哪里告知 Angular 使用它们的呢？许多 Angular 指令在其生命周期的任何重大事件发生时都支持并触发动画。因此，使用 `$animate` 服务的技巧在于：了解哪些指令支持动画，以及如何将您的 CSS 连接到该指令。表 9-1 展示了哪些动画事件会被触发，以及由哪个指令触发。

**表 9-1.** 支持的指令及其相关动画事件

| 指令 | 动画 |
| --- | --- |
| `ngRepeat` | enter、leave 和 move |
| `ngView` | enter 和 leave |
| `ngInclude` | enter 和 leave |
| `ngSwitch` | enter 和 leave |
| `ngIf` | enter 和 leave |
| `ngClass` | add 和 remove |
| `ngShow & ngHide` | add 和 remove（`ngHide` 类值） |

在我们的示例中，我们使用了 `ngIf` 指令，从表 9-1 中可以看出，它支持 `enter` 和 `leave` 事件。我们通过在该指令上设置 `my-first-animation` 类来连接到这些事件，如下所示：

```
<div class="my-first-animation" ng-if="on">
此内容将在半秒内淡入。
</div>
```

这个类名可以随意命名，但应特别小心，确保它不会与代码中的其他内容或您可能使用的任何其他库发生冲突。此类实际上是通向 `$animate` 服务的门户，它成为我们附加 Angular 生成的类的基础类。`enter` 事件使用类名 `ng-enter` 和 `ng-enter-active`。因此，为了通过我们自己的 CSS 响应这些事件，我们确保将这些类添加到我们的基础类（即钩子类）中。下面再次展示了这些类名。它们符合所需的命名约定，以便 Angular 能在指令生命周期的正确时刻利用它们。

```
.my-first-animation.ng-enter
.my-first-animation.ng-enter.ng-enter-active
```

正如我们的示例所示，这些类对应于我们动画的起始和结束状态。请记住，我们将两个 CSS 类合并到了结束状态类中。这只是为了避免任何 CSS 特定性冲突。

**注意：** 仅当存在 `ngAnimate` 模块并且您已按本节前面所述设置了相关依赖项时，受支持的指令才会使用这些类。

这些类只有在 Angular（或在此案例中更具体地说，是 `ngIf` 指令）确定它们适用时才会变为活动状态。当然，我们使用此系统的能力依赖于我们了解这些事件何时发生。考虑到这一点，请看表 9-2。

**表 9-2.** 事件发生时机

| 事件 | 描述 |
| --- | --- |
| `enter` | 当新内容需要以动画形式进入时 |
| `leave` | 当旧内容需要以动画形式退出时 |
| `move` | 当 DOM 元素在重复列表中从一个位置移动到另一个位置时 |
| `add` | 当新的 CSS 类需要以动画形式添加时 |
| `remove` | 当旧的 CSS 类需要以动画形式移除时 |

让我们看一个稍微复杂的动画示例。这次，我们将创建一个滑动效果，将一些内容滑入视图，同时将任何现有内容滑出视图。我希望这个例子能融会贯通我们目前讨论的所有内容，让您准备好进行一些重要的实践探索。归根结底，这是掌握动画模块工作原理的最佳方式。

在阅读代码清单 9-5 时，请记住，这次我们为 `enter` 和 `leave` 事件都设置了动画，即新内容到达（进入）和原始内容离开（退出）。

**代码清单 9-5.** 滑动内容动画，`animate-two.html`

```
<!DOCTYPE html>
<html ng-app="app">
<head>
<title>应用动画</title>
<script src="js/angular.min.js"></script>
<script src="js/angular-animate.js"></script>
<script>
var app = angular.module('app', [ 'ngAnimate']);
app.controller('homeController', ['$scope', function ($scope) {
$scope.templates =
[
{ name: '凯蒂·格兰特', url: 'catie-grant.html'},
{ name: '塔拉·考特', url: 'tara-court.html'}
];
$scope.template = $scope.templates[0];
}]);
</script>
</head>
<body>
<div ng-controller="homeController">
<select ng-model="template" ng-options="t.name for t in templates">
<option value="">无</option>
</select>
<div class="my-slide-animation-container">
<div class="my-slide-animation" ng-include="template.url"></div>
</div>
</div>
</body>
</html>
```

通过 `ngInclude` 指令，代码清单 9-5 还使用了两个包含的内容文件，如代码清单 9-6 和 9-7 所示。

**代码清单 9-6.** 第一组内容，`catie-grant.html`

```
<div>
```


# 凯蒂·格兰特

凯蒂于 1998 年加入公司。她喜欢篮网球，也喜欢和塔拉待在一起。

**代码清单 9-7**：第二组内容，`tara-court.html`

# 塔拉·考特

塔拉于 2004 年加入公司。她喜欢篮球，也喜欢和凯蒂待在一起。

最后，但同样重要的是，包含动画类的 CSS 文件如代码清单 9-8 所示。

### 代码清单 9-8：CSS 动画代码

```css
.my-slide-animation-container {
  position: relative;
  border: 1px solid black;
  height: 120px;
  overflow: hidden;
}

.my-slide-animation {
  padding-left: 5px;
}

/* 为进入和离开事件设置过渡和定位规则 */
.my-slide-animation.ng-enter, .my-slide-animation.ng-leave {
  transition: all ease-in 0.5s;
  position: absolute;
  top: 0;
  left: 0;
  right: 0;
  bottom: 0;
}

/* 进入事件 - 起始类 */
.my-slide-animation.ng-enter {
  top: -50px;
}

/* 进入事件 - 结束类，离开事件 - 起始类 */
.my-slide-animation.ng-enter.ng-enter-active, .my-slide-animation.ng-leave {
  top: 0;
}

/* 离开事件 - 结束类 */
.my-slide-animation.ng-leave.ng-leave-active {
  top: 100px;
}
```

观察代码清单 9-8 中的 CSS，你会发现其中大部分内容都相当标准，因此我只介绍与动画效果相关的部分。单靠截图很难说明问题，不过图 9-5 展示了动画的初始状态。

其工作原理如下：使用下拉列表选择一个人员。选中后，当前人员的内容会向下滑出视野，而新选中的人员内容则会向上滑入视野。

![A978-1-4842-0160-2_9_Fig5_HTML.jpg](img/A978-1-4842-0160-2_9_Fig5_HTML.jpg)

**图 9-5** 内容滑块

理解这段 CSS 的关键在于，我们同时为 `enter`（进入）和 `leave`（离开）事件创建了钩子。此外，与第一个示例不同，我们现在有两个动画同时运行：一个将当前内容移走，另一个将新内容移入。CSS 中的注释解释了每个类的用途，你可以看到两个事件的起始类和结束类都处理了内容的位置问题。要么将其定位到可见位置，要么定位到隐藏位置。当然，内容之所以不会突兀地出现，是因为我们在 `my-slide-animation.ng-enter` 和 `my-slide-animation.ng-leave` 上设置的过渡效果。

现在让我们把注意力转向代码清单 9-5。可以看到，我们已经完成了在应用模块上设置 `ngAnimate` 依赖这一基本需求。至于控制器，我们只做了一件事：设置一个对象数组，每个对象只包含一个人的姓名和一个 HTML 文件的路径，该文件包含了关于这个人的内容（代码清单 9-6 和 9-7 展示了这两个文件的内容）。我们通过 `templates` 属性将这个数组放入当前作用域中。另外，请注意，我们在当前作用域中设置了一个默认模板，这样视图就不会一开始是空的。

这段代码的视图部分有几个有趣的地方。我们可以看到有一个 HTML 选择列表，其中包含了 `templates` 数组中的所有模板对象，并且重要的是，特定的数组项绑定到了 `template` 变量上。这就像触发器一样，会启动动画。

下一行代码将所有内容联系在了一起。请注意，`ngInclude` 指令使用了表达式 `template.url`。这个表达式会计算出当前所选模板的 URL 属性。

```html
<div class="my-slide-animation" ng-include="template.url"></div>
```

别忘了关键的一步：通过设置类名，将我们的 CSS 钩入 `ngInclude` 指令中。

如果你在 AngularJS 文件夹中重新创建了这些文件，你应该能够打开它们并看到动画效果。请记住，我在这里没有使用浏览器引擎前缀，如果你的浏览器需要它们，你可能需要自行添加。正如我之前提到的，如果你在自己的项目中部署任何 CSS 动画，都应该使用浏览器引擎前缀（我这里使用的浏览器是 Chrome 37.0.2062.124，可以直接运行这些动画）。

## 本章小结

在本章中，我们学习了 `ngAnimate` 模块是如何工作的。我们注意到它有点特别，因为并没有直接与 `$animate` 服务交互，同时我们也看到钩子系统使用起来相当简单，并且让我们能够自由地使用 CSS 来驱动动画。

动手实践是学习大多数新语言、框架和库的关键，但我发现这对于学习 Angular 动画来说更是加倍重要。它并不困难，但有一些移动部件非常值得探索和尝试。

我们仅仅触及了 Angular 动画可能性的表面，但很可能你并不需要深入太多就能进行一些有效的工作，特别是如果你已经相当熟悉 CSS 并且精通 CSS3 动画的话。在大多数情况下，你并不想把动画做得太过疯狂。通常，你只是想巧妙地引起用户的注意，让他们意识到某些内容发生了变化。

# 10. 部署注意事项

应用程序部署是一个日益复杂且涉及多个方面的话题。如何处理它没有快捷答案，因为每个应用程序都是独一无二的。然而，有许多最佳实践、技术和工具可供你考虑，你应该将它们集成到你的工作流程和构建过程中。虽然本章的标题是“部署注意事项”，但本章涵盖的大部分内容都适用于从项目开始到部署乃至后续的整个过程。

在本章中，我们将简要介绍一些主题，这些主题在你使用 AngularJS 一段时间后很可能会进入你的开发视野；这些主题没有太多时间或空间在本书中详细展开，但它们值得提及。你不会在这里找到深入的介绍，因为我的目的仅仅是向你介绍 AngularJS 开发者通常会在他们的项目和工作中考虑的一些活动和问题示例。



## 配置

我们经常希望 AngularJS 应用能够根据不同的设置或配置来运行。例如，许多 Web 应用需要连接到某种类型的服务，以便与后端数据源进行交互。通常，开发服务器会使用一个 URL，而生产服务器则会使用另一个 URL。在这种情况下，我们需要找到一种在应用内部提供配置的方法。在 AngularJS 中使用配置最简单的方法之一，可能是通过一个对象来设置一个常量，这也是我们接下来将要探讨的方式。

开发人员创建一个独立的模块专门用于配置的情况并不少见。下面的代码清单 10-1 位于名为 `app.config.js` 的文件中。

**清单 10-1.** `app.config.js`：设置一个常量

```
angular.module('app.config',[])
.constant('myConfig', {
  'apiUrl': 'http://localhost:8080',
  'adminEmail': 'admin@mycompany.com'
});
```

这个模块主要做的就是设置一个名为 `myConfig` 的常量，该常量通过 `constant()` 方法的第一个参数声明。这里需要关注的关键点是，`constant()` 方法的第二个参数是一个包含我们配置数据的对象；这个对象有两个属性。一个属性包含我们的应用用于与后端通信的 URL，另一个属性包含一个电子邮件地址，应用可以用它来确定向谁发送技术支持邮件。

如果这个模块无法被访问，那它对任何人都没太大用处。由于它是在一个单独的文件中声明的，因此需要一个脚本引用。此外，我们需要像声明任何 AngularJS 模块一样，将其声明为一个依赖项。

```
var app = angular.module('app', ['ngRoute', 'ngAnimate', 'app.config']);
```

现在，只需要能够访问 `myConfig` 常量，我们就可以访问它所包含的配置属性了。清单 10-2 就是一个这样的示例。

**清单 10-2.** 在 `app.config` 模块中使用配置数据

```
module.factory('memberDataStoreService', function ($http, myConfig) {
  var memberDataStore = {};
  memberDataStore.doRegistration = function (theData) {
    var promise = $http({method: 'POST', url: myConfig.apiUrl, data: theData});
    return promise;
  }
  return memberDataStore;
})
```

你可以看到，这里我们没有硬编码 API URL 的值，而是使用了 `myConfig.apiUrl`。还有其他更复杂的方法来管理应用配置；你具体需要哪种方法可能取决于你所从事项目的类型。接下来我们将探讨一种相对常见的方法。

一个典型需求是：开发环境有一套配置数据，生产环境有另一套。假设我们有一个本地安装的数据库服务器，本地运行的开发代码与之通信。当然，一旦我们的代码部署到生产服务器上，我们就希望它与生产数据库通信。在这种情况下，我们有两套有效的配置数据可供应用使用。

处理这种情况的一种方法是准备两个独立的配置模块——一个用于开发，一个用于生产。清单 10-3 展示了一个可用于开发环境的模块。

**清单 10-3.** `app.development.config.js`：我们的开发配置

```
angular.module('app.development.config',[])
.constant('myConfig', {
  'database-host': '127.0.0.1',
  'database-name': 'local-database'
});
```

你会注意到，`myConfig` 对象包含的值是针对我们本地安装的数据库服务器的。要特别注意的是，该模块被命名为 `app.development.config`。清单 10-4 展示了它的对应模块：生产配置模块。

**清单 10-4.** `app.production.config.js`：我们的生产配置

```
angular.module('app.production.config',[])
.constant('myConfig', {
  'database-host': '168.63.165.103',
  'database-name': 'production-database'
});
```

这次我们将模块命名为 `app.production.config`，并且它包含的是生产环境特定的配置数据。现在，我们所要做的就是告诉我们的应用，它应该使用哪套配置数据，或者说哪个模块。这只需要修改一处即可实现，如下例所示。

```
var app = angular.module('app', ['ngRoute', 'ngAnimate', 'app.development.config']);
```

在这个特定示例中，我们通过指定 `app.development.config` 作为依赖项，为应用提供了开发配置数据。而我们将要部署到生产服务器上的代码则会使用 `app.production.config`。



## 测试

测试是现代软件开发中的庞大主题，也是本书至今涉猎不多的话题。我们几乎没时间完整探讨这一主题，但我认为非常值得专门提出，因为 AngularJS 的设计充分考虑了可测试性，而测试也至关重要。

关于测试方式与时机存在多种学派——每种都有其合理性与利弊权衡。从宏观层面看，常见选择通常包括以下类别：

* **行为驱动开发（BDD）**：该方法主张先编写测试。在此场景下，我们撰写与未来待开发功能相匹配的测试。
* **后置测试（WBT）**：该方法将测试留到最后进行，即在完成功能代码后，验证其是否按预期运行。
* **编写黑盒测试**：针对整个系统的功能进行测试。

当前极为流行的两种方法是行为驱动开发及其近亲测试驱动开发（TDD）。两者在概念上相似：先编写单元测试，后续生产使测试通过的应用程序代码。这种方法需要自律，并至少掌握一个单元测试框架。优秀的单元测试框架能简化测试的编写与运行。

> 注意
>
> TDD 与 BDD 的主要区别虽细微却意义重大，源于开发者底层思维方式的差异。许多人认为 BDD 是 TDD 的改进版。我不认为某一种必然优于另一种，两者都是合理的选择。

为初步理解单元测试和行为驱动开发，我们将围绕某个典型登录流程的既定需求，审视一组简单测试。我们将使用 Jasmine——一个用于测试 JavaScript 代码的行为驱动开发框架。请记住，在此场景中，我们尚未编写任何应用程序代码；相反，我们将编写一组初始单元测试，这些测试将在后续逻辑实现后运行。事实上，在清单 10-5 中，Jasmine 的测试同样从空白开始。

**清单 10-5. 测试集的初始形态**

```
describe('用户登录表单', function() {

it('确保捕获无效电子邮件地址', function() {});

it('确保有效电子邮件地址通过验证', function() {});

it('确保提交表单后路径发生变化', function() { });

});
```

以编写这样一组单元测试作为起点，是促使你思考代码哪些方面需要测试的绝佳方式。随着项目需求与功能用例逐步演进，直接开始撰写这些测试完全可行。

这个名为 Jasmine 的特定框架使用 `describe` 函数，其内部包含多个 `it` 函数。`describe` 函数通过首个参数描述其中测试的目的；本质上这是一个描述这组单元测试的标题。由于这些测试均涉及用户登录表单，我们将其命名为"用户登录表单"。第二个参数是一个函数，包含各个独立的单元测试——即 `it()` 方法。

`it()` 方法的首个参数阐明其目的；需清晰且具描述性。第二个参数是函数，即测试本身。为直观了解测试的形态，我将为"确保有效电子邮件地址通过验证"测试添加代码，该测试对应清单 10-6 中的第二个 `it()` 方法。

**清单 10-6. "确保有效电子邮件地址通过验证"测试**

```
it('确保有效电子邮件地址通过验证', function() {

var 有效邮箱数组 = [

'test@test.com',

'test@test.co.uk',

'test734ltylytkliytkryety9ef@jb-fe.com'

];

for (var i in 有效邮箱数组) {

var 有效 = LoginService.isValidEmail(有效邮箱数组[i]);

expect(有效).toBeTruthy();

}

});
```

如名称所示，清单 10-6 的测试确保有效电子邮件地址能通过验证。最重要的语句已加粗处理。此处我们使用 `expect()` 方法设立期望，并链式调用匹配器方法 `toBeTruthy()`。该语句将决定测试的成功或失败。若 `有效邮箱数组` 中的任一邮箱无效，此测试将失败；反之则通过。

这种将期望链式匹配的模式，是判断测试成败的直观方式。清单 10-7 中的示例将展示通用模式，以及 Jasmine 单元测试框架自带的若干期望与匹配器。

**清单 10-7. 示例期望与匹配器**

```
// 我们期望 1 + 1 等于 2。
// 若不等于则测试失败
expect(1 + 1).toEqual(2);

// 我们期望 myObject 为 null。
// 若非 null 则测试失败
var myObject = null;
expect(myObject).toBe(null);

// 我们期望 null 为 null
// 若非则测试失败
expect(null).toBeNull();

// 我们期望 kids 数组包含字符串 "Natalie"
// 若不包含则测试失败
var kids = ["Jenna", "Christopher", "Natalie", "Andrew", "Catie"];
expect(kids).toContain("Natalie");

// 我们期望 10 小于 15。
// 若不满足则测试失败
expect(10).toBeLessThan(15);
```

这里给出五个期望，每个对应一个匹配器。你应该能体会到其表达能力之强。它并不如想象中困难——编写一个仅在 1 加 1 等于 2 时通过的测试并不费力。检测数组中是否缺失特定值而让测试失败，也同样简单。话虽如此，单元测试仍有大量知识需要掌握，即便精通，正确实践也堪称艺术。

尽管本书未能深入探讨测试，我强烈建议你进一步探索。对我而言，借助优秀测试框架预先编写测试，是确保应用程序无懈可击的绝佳方式。当我修改应用后，可重新运行测试验证其状态良好（若发现问题则及时修复）。

本节虽聚焦单元测试，但当然还有其他多种测试值得考虑。黑盒测试或端到端测试自有其价值，后置测试亦然。我鼓励你花时间深入钻研。信不信由你，测试其实可以相当有趣且富有成就感。

> 提示
>
> 了解更多关于 Jasmine 的信息，可访问 [`http://jasmine.pivotallabs.com/`](http://jasmine.pivotallabs.com/)。其他单元测试框架包括但不限于 qUnit ([`http://qunitjs.com/`](http://qunitjs.com/)) 和 Mocha ([`http://visionmedia.github.io/mocha/`](http://visionmedia.github.io/mocha/))。我个人很难从中挑选最爱，因为它们都极为出色。



## 错误处理

对于刚接触 JavaScript 框架的开发者来说，找出执行错误处理的最佳方式可能颇具挑战；我们经常看到有些应用在这方面毫无策略可言。与本章大多数其他主题一样，我们无法深入探讨太多细节，但一些关键提示有望促使您考虑制定某种错误处理策略。幸运的是，错误处理主要依赖于常识和规范。

首先，您必须制定某种策略。虽然出于调试目的可能尚可接受，但绝不应将包含清单 10-8 所示代码的应用部署上线。

**清单 10-8.** 偷懒的错误处理

```
if(user.paySuccess()){

// 用户支付成功

goToSuccessScreen();

}

else{

// 用户支付失败，弹出警告

// 并在控制台记录日志。

alert('发生错误');

console.log('发生错误');

}
```

这里的一个问题是我们向用户报告了错误，却没有帮他们采取任何应对措施。另一个问题是我们（或我们的支持团队）没有收到关于此错误发生的通知。我们可以做得更好一点。像清单 10-9 那样在浏览器控制台记录日志收益甚微，不如创建一个向服务器记录日志的函数。

**清单 10-9.** 基本的服务器日志机制

```
function log(sev, msg) {

var img = new Image();

img.src = "log.php?sev=" +

encodeURIComponent(sev) +

"&msg=" + encodeURIComponent(msg);

}
```

在清单 10-9 中，我们有一个基础函数来捕获发生的错误。这种方法通过向 Web 服务器请求一张图片来发起 http `GET`请求。这张图片在应用中不可见；它仅作为将错误信息从用户浏览器传递到应用后端的一种方式。清单 10-10 展示了实际应用。

**清单 10-10.** 使用日志服务

```
var paymentService = null;

try

{

paymentService.payForItem();

}

catch(e){

// 向用户显示错误提示

showSomeFriendlyFeedback();

// 将错误传输到服务器

log(1, "001: 用户无法完成购买");

}
```

清单 10-10 中有几个值得注意的地方。我们现在使用了 JavaScript 的`try/catch`错误处理结构；这比清单 10-6 中的方式更加优雅且可读性更强。为达到戏剧性效果，我们故意在`try`块中通过在 null 对象上调用`payForItem()`方法制造了一个错误；这迫使程序执行进入`catch`块。

现在我们进入了`catch`块，可以讨论传递给`log()`方法的两个参数了。第一个参数是严重级别；本例中设置为 1，代表最高紧急程度。第二个参数是描述错误的字符串。带有数字前缀的错误信息并不罕见，比如我们这里使用的"001"。这些前缀可以被技术支持人员通过电话引用，并用于更有效地查找问题解决方案。它们还可以用于在知识管理系统中以编程方式定位信息。

有了日志记录的具体实现，接下来需要考虑的是记录什么以及何时记录。每个应用各不相同，但毫无疑问，任何您认为是严重级别 1 的错误几乎都应该被记录。严重程度较低或纯信息型的日志也许根本不需要记录。在高流量网站中，最不希望看到的就是无意义的日志请求——这些请求只会给后端系统增加负担，而对开发者或最终用户毫无帮助。

这绝不是唯一的错误处理方式，您可能需要考虑适合特定项目的方法。在某些场景下，将日志记录到最终用户设备上可能更好，不过这仅仅是一种思路。我想可以公平地说，任何方法总比常见的"毫无计划"要好。

**警告**

如果选择将信息记录到用户设备上，需要考虑这带来的风险。除非设置了防护措施，否则这些信息可能被其他用户访问到。

### 隐藏未处理的模板

您的 AngularJS 应用需要先下载应用脚本和 AngularJS 脚本，然后才能开始工作。如您所知，工作之一就是模板处理；这项任务只有在所有必需文件完全下载到用户设备后才能完成。有可能——特别是当文件下载需要一些时间时——最终用户会看到原始的、未处理的 AngularJS 插值表达式，如图 10-1 所示。这种相当难看且可能令人困惑的视觉瑕疵可能只持续一瞬间，但很可能正是您想要避免的。

![A978-1-4842-0160-2_10_Fig1_HTML.jpg](img/A978-1-4842-0160-2_10_Fig1_HTML.jpg)

**图 10-1.** 未处理的模板非常碍眼！

`ng-cloak`指令允许您（通过使用`display: none`）隐藏 DOM 树的某些部分，直到 AngularJS 准备好处理整个页面并使其生效。您可以隐藏 DOM 树的特定部分，如清单 10-11 所示。

**清单 10-11.** 隐藏 DOM 树的特定部分

```
<h1 ng-cloak>你好，{{name}}！</h1>

<p ng-cloak>很高兴再次见到你，你上次登录是在{{lastLoggedIn}}</p>
```

或者，您可以通过在 DOM 树更高层级使用`ng-cloak`来隐藏整个页面。在清单 10-12 中，我们将`ng-cloak`应用在控制器元素本身，从而一次性隐藏所有内容。

**清单 10-12.** 隐藏 DOM 树中更大范围的部分

```
<div ng-controller="HelloCtrl" ng-cloak>

   <h1>你好，{{name}}！</h1>

   <p>很高兴再次见到你，你上次登录是在{{lastLoggedIn}}</p>

   <p>祝你有一个{{typeOfDay}}的一天！</p>

</div>
```

您采用哪种方法很可能取决于应用的结构。也就是说，如果应用的首屏大部分是动态内容，您可能希望将`ng-cloak`指令放在控制器元素甚至`<body>`标签上来隐藏整个页面。否则，您可能希望按元素逐个使用`ng-cloak`指令，这样用户可以在应用脚本完成加载并准备引导应用时，查看页面的静态部分。

本质上，`ng-cloak`只是临时将 CSS 代码`display: none`应用于声明了该指令的元素的一种方式。然而，这不是解决此问题的唯一方案。另一个可以考虑的方案是完全不使用双花括号，而是使用`ng-bind`指令。

**清单 10-13.** `ngBind`指令的实际应用

```
<div ng-controller="HelloCtrl">

    你好，<span ng-bind="name"></span>！

</div>
```

如果采用清单 10-13 所示的方法，在脚本较长下载时间的情况下，您将只能看到空白区域。一个空的`span`标签会短暂出现。也许这比显示难看的未处理表达式是更好的选择？



### 压缩与打包

许多 AngularJS 应用由大量可能体积庞大的文件组成；用户的网络浏览器必须逐一请求这些文件，并通过网络传输。这里有两个相关的关注点：如何将这些文件裁剪得更小，以及如何将这些文件所需的网络请求数量降至最低。这种情况下通常会采用一种称为压缩与打包的流程。

想一想你的 JavaScript 源代码格式有多规范；它（希望如此）有良好的注释，并且包含大量空格和制表符以使其易于阅读。从开发者的角度来看，这很棒，因为它让生活更简单。不过说到底，JavaScript 解释器并不关心这些。请考虑以下两个代码清单。你不需要理解代码，只需注意清单 10-14 和清单 10-15 在功能上是相同的。

**清单 10-14.** 典型的未压缩源代码

```
function getElementsByClassName(className) {

var results = [];

walkTheDOM(document.body, function (node) {

var array,                // 类名数组

ncn = node.className; // 节点的类名

// 如果节点有类名，则将其拆分为简单名称列表。

// 如果其中任何一个与请求的名称匹配，则将节点追加到结果列表中。

if (ncn && ncn.split(' ').indexOf(className) >= 0) {

results.push(node);

}

});

return results;

}
```

清单 10-14 是原始源代码。清单 10-15 是同一源代码的压缩版本。它不好看，对吧？然而，它生成的体积小得多，并且从服务器传输到用户浏览器所需的时间将大大减少。当然，注释没了，空格和制表符没了，甚至变量名也改得面目全非了，但 JavaScript 解释器并不关心这些，最终结果完全相同。

**清单 10-15.** 压缩后的源代码

```
function getElementsByClassName(e){var t=[];walkTheDOM(document.body,function(n){var r,i=n.className;if(i&&i.split(" ").indexOf(e)>=0){t.push(n)}});return t}
```

如果你的源代码文件很大，压缩能够明显改善你应用的感知性能与实际加载时间。将源代码文件转换为压缩版本也并不复杂，因为有许多工具和网站可以为你完成这种转换。处理此问题的一个特别好的方法是使用 UglifyJS (https://github.com/mishoo/UglifyJS2)；它自称是一个 JavaScript 解析器、压缩器、压缩程序或美化工具包。

打包则略有不同，但通常与压缩相辅相成。打包的理念是，你获取多个文件并将它们合并成一个文件。例如，你可能使用了几个 AngularJS 文件（标准的 Angular JavaScript 文件，以及用于路由和动画的另外两个 JavaScript 文件）和你自己的应用文件。可以预见，这些文件每个都会导致一次独立的网络请求。将所有文件合并成一个文件，意味着合并后的文件只需一次网络请求；这可以带来显著的性能提升。与压缩一样，你无需自己动手，因为有许多工具可以为你完成这项工作。

如果你决定使用这些技术，请务必以压缩和打包的形式测试你的应用。特别是压缩，可能会因为 AngularJS 使用依赖注入的方式而产生问题；因此，通常只需要找到一种对 AngularJS 友好的方法即可。你可能会考虑查看 `ng-annotate`，在撰写本文时，可以在 https://github.com/olov/ng-annotate 找到它。

### 管理构建过程

从前端的角度来看，网站和应用还需要专门的构建工具和任务运行器的日子仿佛就在昨天。那些日子已经一去不复返了；如今的网站和应用功能丰富。这种额外的复杂性催生了诸如 Grunt 和 Gulp 等工具的兴起，它们通常被称为任务运行器或构建工具。

正如我在本章中暗示的那样，在将网站部署到生产服务器之前，你可能需要考虑很多事情。你可能需要压缩和打包应用源文件，可能想要运行一组测试以确保应用仍然无懈可击且没有错误，还可能想要调整配置以反映生产环境，而不是开发或预发布环境。这工作量很大，而且通常还有更多事情要做。

像 Grunt 和 Gulp 这样的工具可以自动化这些工作，并且它们已被证明在大大小小的应用中都具有巨大的优势。

为了说明任务运行器是做什么的，让我们快速了解一下 Grunt。在 Grunt 的世界里，你创建一个名为 `Gruntfile.js` 的 JavaScript 文件，然后使用 JavaScript 配置和加载任务。清单 10-16 展示了一个 `Grunt.js` 文件可能的样子示例。

**清单 10-16.** 一个 Gruntfile 示例

```
module.exports = function (grunt) {

// 第一部分

// 配置我们想要运行的各种任务

grunt.initConfig({

watch: {

build: {

files: 'src/**/*.*',

tasks: ['uglify', 'copy' ],

options: {

livereload: true

}

}

},

uglify: {

options: {

mangle: true

},

my_target: {

files: {

'site/js/js.min.js': ['src/js/*.js']

}

}

},

copy: {

main: {

files: [

// 包含路径及其子目录中的文件

{expand: true, cwd: 'src/', src: ['**', '!**/assets-master/**', '!**/css/**', '!**/js/**'], dest: 'site/'}

]

}

}

});

// 第二部分

// 加载我们刚刚配置的任务

grunt.loadNpmTasks('grunt-contrib-watch');

grunt.loadNpmTasks('grunt-contrib-uglify');

grunt.loadNpmTasks('grunt-contrib-copy');

// 我们启动 Grunt 时要默认运行的任务

grunt.registerTask('default', ['watch']);

}
```

这个文件中有很多内容，如果你以前没有使用过 Grunt，你几乎肯定需要跟着一个像样的教程来了解其中细节。不过，主要需要观察的是，在脚本的第一部分（注释为第一部分）中，配置了一组任务。在第二部分（注释为第二部分）中，这些任务被加载并准备好用于命令行。现在，假设我们已经安装了 Grunt，我们可以启动 Grunt 并输入 `grunt` 命令。Grunt 随后将代表我们执行一系列任务。它会：

- 开始监视文件和目录的变化（`grunt-contrib-watch` 任务）。
- 在源文件发生变化时压缩并打包它们（`grunt-contrib-uglify` 任务）。
- 将我们的源文件和任何资源复制到一个准备部署的分发文件夹中（`grunt-contrib-copy` 任务）。

在这个特定的脚本中，当我们启动 Grunt 时启动的是 `grunt-contrib-watch` 任务，因为我们将其设为默认任务。如果此任务发现配置的目录中有任何变化，它将依次运行 `grunt-contrib-minify` 和 `grunt-contrib-copy` 任务。最终结果是一批处理过的文件被放置在输出目录中，供我们部署。虽然这里没有用到，甚至有 Grunt 任务可以帮我们处理部署步骤！

你可以用大约半天甚至更短的时间学会使用像 Grunt 或 Gulp 这样的任务运行器。像这样的工具确实能以惊人的方式改变你的工作流程。如果你发现自己已经到了需要手动执行大量任务的地步，你真的应该认真考虑采用一个任务运行器。



你可以在[`http://gruntjs.com/`](http://gruntjs.com/)上了解更多关于 Grunt 的信息。`Gulp` 采用了略有不同的方法，但它本质上与 Grunt 是同类型的工具，学习曲线相似，甚至可能更低。你可以在[`http://gulpjs.com/`](http://gulpjs.com/)上找到更多关于 `Gulp` 的信息。

#### 部署

部署是指使软件系统可供使用的一系列活动。正如本章中我们接触到的其他大多数方面一样，具体的实现方式在不同项目和组织之间可能存在巨大差异。

对许多开发者来说，只需通过简单的 `FTP` 连接到远程服务器，就能将文件从本地机器传输到生产环境的日子已经一去不复返了。对于小型网站而言，这种方法在某些情况下仍然可行。然而，由于 Web 开发项目正变得越来越复杂，其开发团队需要新的方式来管理这种复杂性。

如果你查看图 10-2 中的图表，你会看到一种典型的基于 `FTP` 的部署方法。`FTP`（文件传输协议）是一种久经考验、可靠的、用于在网络位置间传输文件的方法。你很可能之前用过 `FTP`，或者对它的大致用途有基本了解。图中，开发者已经建立了一个 `FTP` 连接（使用像 `FileZilla` 或 `cuteFTP` 这样的 `FTP` 客户端），并用它来将代码和资源从自己的机器传输到远程服务器。此时，网站（或对现有网站的更改）就可以被最终用户访问了。

![A978-1-4842-0160-2_10_Fig2_HTML.jpg](img/A978-1-4842-0160-2_10_Fig2_HTML.jpg)

*图 10-2. 将文件移至 Web 服务器的简单 FTP 方法*

这种方法效果尚可，但当项目变得更大、更复杂时，问题就开始显现了。

**提示：** 文件传输协议（`FTP`）是一种标准的网络协议，用于在基于 `TCP` 的网络（如互联网）上将计算机文件从一个主机传输到另一个主机。

在这种情况下，一个额外复杂的问题是：多个开发者必须能够访问和编辑源代码，并且他们必须了解其他开发者和利益相关者在做什么。必须提出并回答一些问题。我们如何管理源代码？在代码被修改后，我们如何测试它是否一切正常？如何在不遇到配置错误和其他失误的情况下，将测试成功的代码顺利迁移到生产环境？我们如何向其他开发者和利益相关者传达项目状态？

这些问题以及许多其他类似问题，通常通过一个称为“持续集成”的过程来解决。这个话题本身足以（也确实）填满整本书，因此我们在这里只做浅层介绍。

持续集成，通常被称为 `CI`，本质上是指任何允许一群开发者和利益相关者频繁且轻松地更新、构建、测试和部署软件变更的系统。通常，这个过程的大部分是自动化的。一个典型的 `CI` 流程至少会包含以下目标：

-   维护代码仓库
-   自动化构建
-   测试代码
-   报告系统状态
-   自动化部署

作为开发者，你很可能会遇到维护代码仓库的需求（目标 1），因为这需要你使用某种形式的版本控制系统。例如，你的团队可能选择使用 `GIT`（一种流行的分布式版本控制系统）来从远程源代码仓库拉取代码文件，以便执行添加新功能或修复 bug 等任务。稍后，你将提交你的更改，并将你的工作推送到版本控制系统。像 `GIT` 这样的工具可以帮助你识别和解决你的更改（或其他开发者的更改）可能引起的任何冲突。它们还能确保你的更改可以被团队中的其他开发者查看和访问。

**提示：** `Git` 是一个非常流行的源代码管理选项，但对于初学者来说可能会有些困惑。你可以在 [`https://www.atlassian.com/git/tutorials/`](https://www.atlassian.com/git/tutorials/) 找到一个非常出色且详尽的入门教程。

一个优秀的 `CI` 流程的便利之处在于，它可以由开发者将其更改放回远程代码仓库这一操作触发。请看下图 10-3。

![A978-1-4842-0160-2_10_Fig3_HTML.jpg](img/A978-1-4842-0160-2_10_Fig3_HTML.jpg)

*图 10-3. 持续集成的高层概览*

这张图从很高的层次描绘了一个典型的 `CI` 流程。开发者已提交并将她的代码更改推送到了版本控制系统；现在她的更改对团队其他成员可见。值得注意的是，将这些更改推送到版本控制系统这一行为触发了一次代码构建。构建过程可能非常复杂，而 `CI` 流程通常会被定制，以替你管理这种复杂性。图 10-3 显示，在代码构建成功后，我们会运行测试；这是整个流程的关键部分，因为它能防止有问题的软件进入生产环境。流程的另一个关键方面是报告，因为开发者和利益相关者需要了解发生了什么事情（这通常以报告的形式在 `CI` 系统中提供，并通过电子邮件发送给团队）。

为什么我们称这个过程为持续集成？主要是因为整个循环可以在一天内运行多次（持续），并且它集成了构建和部署过程中许多相关的方面。建立一个复杂的 `CI` 流程本身往往就是一个项目，但一般来说，作为开发者，你进入这一切的入口是版本控制系统。虽然你可能不会接触到配置 `CI` 流程的复杂性，但了解我们之前讨论的简单 `FTP` 方法与刚刚触及的更为复杂的 `CI` 流程之间的对比，是非常有益的。

## 总结

在本章开头，我断言应用程序部署是一个日益复杂且涉及多个方面的话题。这确实是事实，但我希望我已经让你了解到，有一些工具和技术可以用来管理它。虽然我们没有深入细节，但有大量的书籍和网络资源专门讨论这些话题。即使是经验丰富的专业人士，也可能感到不知所措，但如果你根本不需要这些技术，你完全不必使用它们。真正的诀窍是留意那些能让你的工作变得更简单的东西，并在你需要的时候去学习它。

本章是我们这本书的结尾，但它当然只是 `AngularJS` 学习过程的开始。我们在第一章简单了解了 JavaScript，然后转向了 MVC 和高层应用设计等更抽象的主题。我们还探讨了 `AngularJS` 的关键主题，如指令、过滤器和路由系统。尽管如此，还有更多内容值得学习，并且在学习过程中会充满乐趣。你会在网上找到大量优秀的 `AngularJS` 资源，包括主站 [`https://docs.AngularJS.org/guide`](https://docs.angularjs.org/guide) 上非常有用的 `AngularJS` 开发者指南，以及我同事 Adam Freeman 所著的、内容极其深入的《Pro Angular》一书（Apress, 2014）。



# 索引

## A

- **AngularJS 应用**: `BeginningAngularJS` 文件夹
- **浏览器支持**
- **声明式编程**
- **定义**
- **指令**: `ngClick`、`ngInit`、`ngShow`、`ngBind`、`ngCloak`、`ngController`、`ngHide`、`ngRepeat`
- **`DOM` 下载选项**
- **表达式**
- **前端 Web 开发**: `HTML5` 文档类型
- **安装**
- **`LibGDX` 框架**
- **`Microsoft Entity Framework`**
- **`ngApp` 输出**
- **过程式编程**
- **修修补补**

### AngularJS 代码

- **AngularJS 过滤器**（参见“过滤器”）
- **AngularJS 表单**：控制器代码，复选框表单代码，`select` 元素提交处理程序，电子邮件字段，初稿，`ngOptions` 指令，用户注册表单验证（参见“验证”）
- **AngularJS 模块**：控制器方法，自定义过滤器（参见“自定义过滤器”），模块定义，`myAppModule.js` 文件，`ngApp` 指令的设置与配置
- **Angular 服务**：`$animate` 服务，基本服务（`dateTimeService`、`dateTimeSvc` 对象）、`$document` 服务、工厂方法、`$location` 服务、Promise、服务器通信（参见“服务器通信”）、服务对象、`$window` 服务

### 动画

- `catie-grant.html` 文件
- 内容滑块
- `CSS` 类
- 指令
- 事件
- 淡入效果
- 特性
- `my-first-animation` 类
- `ngAnimate` 模块
- `ngInclude` 指令
- `tara-court.html` 文件
- 变换
- `SASS` 和 `Stylus`
- `scale` 和 `rotate` 函数
- 设置
- 过渡
- `action` 属性
- 样式
- 触发器 vs. 变换

### 应用部署

- `app.config.js` 文件
- `app.development.config` 和 `app.production.config`
- 构建工具
- 打包
- 错误处理
- 压缩
- 测试：`BDD`、黑盒测试、`expect()` 方法、`it()` 方法、`Jasmine` 测试、`toBeTruthy()` 匹配器方法、`TDD`、`WBD`、`WBT`、未处理的模板

## B

- **基本标题大小写函数**
- **行为驱动开发 (`BDD`)**
- **更好的标题大小写函数**

## C

- `charAt()`
- `config()` 方法
- `console.log()` 方法

### 控制器代码

- `angularJS` 代码
- 复选框表单代码
- `select` 元素
- 提交处理程序

### 自定义过滤器

- `angular` 过滤器实现
- 工厂函数
- 工厂模式
- `plan` 属性
- `Simple Replace Dashes` 函数
- `stripDashes` 过滤器
- `stripDashes` 函数
- 标题大小写技术
- `toTitleCase` 过滤器

## D, E

- **日期过滤器**
- **依赖注入**

### 指令

- `API` 文档
- 自定义指令 `colorList` 调用，配置，`link` 选项，对象定义，`restrict` 选项，`template` 选项
- 事件处理：`include-me.html` 文件，方法
- `ngBind`、`ngCloak`、`ngController` 指令
- `ngHide` 指令
- `ngRepeat`、`ngShow`
- `product-detail.html` 文件，默认视图，`myAppModule` 文件，产品选择页面，显示可用颜色视图，`showHideColors()` 函数
- **文档对象模型 (`DOM`)**（另请参阅“指令”）
- `$document` 服务
- `doRegistration()` 方法
- **双花括号方法**

## F, G

- **过滤器**：内置过滤器（`date` 过滤器、`limitTo`、`number`、`lowercase`、`MyFilterDemoCtrl`、原始示例数据、`uppercase` 过滤器）

## H, I

- **`HTML` 表单**：`form` 元素，`input` 元素（按钮、复选框、密码、单选按钮、提交、文本），`label` 元素，模型绑定，编码防御性，控制器代码，`firstName`、`HTML` 代码，模型属性，`ngModel`，单向绑定，文本输入，双向绑定，`select` 元素，`textarea` 元素
- `$http.post()` 方法
- `$http` 服务

## J, K

- **`JavaScript` 对象表示法 (`JSON`)**
- **`JavaScript` 入门**：内置函数（`console.log()` 方法），相等运算符，外部脚本，函数，恒等运算符，内联脚本，多个变量，运算符，参数和返回值，前/后递增，原始类型（布尔值、数字类型、字符串、`undefined` 和 `null`），分号，单行和多行注释，语句执行，`Unexpected identifier` 错误消息

## L

- `$location` 服务

## M

- `memberDataStoreService`
- **模型-视图-控制器 (`MVC`)**：优点，`Array.length` 属性，协作，解耦，设计模式，文档，领域模型，`DOM` 操作，`employees` 变量，`JavaScript` 实现，通信线路，`logger` 对象，`MyFirstCtrl` 函数，`ourEmployees` 属性，改进，单例模式，文档，`TDD` 测试，`UML`，视图模型
- `myAppModule.js` 文件：`MyFilterDemoCtrl`、`MyFirstCtrl` 函数、`myInfo` 方法、`mySimpleFunction`

## N

- **`new Object()` 技术**
- **数字过滤器**

## O

- **对象**：添加方法，数组（`$http.post()` 方法，`AngularJS` 支持，匿名函数，调用运算符，`communicateWithServer` 函数，枚举数组值，`JSON`，`length` 属性，字面量，数组值修改，`myFunctionReference` 变量，数值索引），控制流（条件语句，`for` 循环，`while` 循环，创建，`for in` 循环），属性
- **组织视图**：`ngRoute` 模块，`URL` 路由，关于页面，`Bootstrap`，`config()` 方法，配置选项，联系页面，急切路由 vs. 保守路由，首页，`HTML5` 模式，`HTML` 文件（`index.hmtl` 文件），`$location.path()` 方法，`$location` 服务，导航链接，`otherwise()` 方法，参数（参见“路由参数”），`routeNotFound.html` 文件，`$routeProvider.when()` 方法，`$scope.message`，`when()` 方法

## P, Q

- **原始类型**：布尔值，数字类型，字符串，`undefined` 和 `null`
- **Promise `API`**

## R

- **路由参数**：`about.html` 文件，配置，`contactController` 代码，`contact.html` 文件，定义，修订的联系视图，主题

## S

- **服务器通信**：`$http` 服务，`memberDataStoreService`，`ngDisabled` 指令，`Register` 按钮，`register()` 函数，成功和错误消息，`Super-basic-plan`

## T

- **测试驱动开发 (`TDD`)**
- **双向绑定**

## U

- **统一建模语言 (`UML`)**

## V

- **验证**：内置表单属性，类管理，`CSS` 代码，反馈，`novalidate` 属性，注册表单（`HTML` 代码，`JavaScript` 代码，注册方法），视觉实时

## W, X, Y, Z

- `$window` 服务
- **写后测试 (`WBT`)**
