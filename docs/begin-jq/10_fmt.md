# 十、更多 jQuery 插件

你以一个非常棒的 accordion 插件结束了上一章，这个插件是基于你在第五章中编写的初始 accordion 代码构建的。在这一章中，你将从第八章中取出你的 TVmaze API 工作，并把它变成一个插件。您将通过创建一个稍微不同类型的插件来实现这一点，这个插件直接存在于 jQuery 对象上。这意味着不像以前那样在集合中调用它:

```js
$("div").somePlugin();
```

你直接称之为:

```js
$.somePlugin();
```

在某些情况下，您应该使用第一种风格，而在其他情况下，您应该使用后者。本章解释了后者。本章还包括一些其他内容:

*   您将进一步探索使您的插件更有用的方法。保持它的通用性，并确保它完成它应该做的工作，使得其他人更容易使用它。您将看到实现这一点的技术。
*   我们将简要讨论为您的插件编写文档的最佳实践，并展示示例。

## TVmaze API 插件

为了提醒您，下面是您编写的用于获取剧集列表的代码，包括我们在第七章中使用的 `dataType` 属性:

```js
$(function() {
  var req = $.ajax({
    url: " http://api.tvmaze.com/shows/396/episodes ",
    dataType: "jsonp"
  });
  req.done(function(data) {
    console.log(data);
});
```

是时候把这段代码变成一个 jQuery 插件了。它将直接存在于 jQuery 对象上，因为您将扩展您的插件以拥有两个不同的方法。一个将获得单个节目的数据，另一个将获得该节目的所有剧集并构建一个列表。我们的目标是能够这样称呼它们:

```js
$.tvmaze.getShow();
$.tvmaze.getEpisodes();
```

因此您的插件将存在于 jQuery 对象上，但是包含不止一个要调用的方法。

首先，为这个项目创建一个新目录。如果您记得以前使用过 `npm`，这里有一个再次使用它的好机会。如果您没有安装 `http-server`，请确保已经安装了 Node.js，然后在命令行键入 `npm install –g http-server`。之后，同样使用命令行，键入 `http-server`。这将使您的当前目录成为本地 web 服务器。

你可以通过输入 `localhost:8080` 在浏览器中看到你正在做的一切。

首先，您将创建页面的基本结构。为了让它看起来更好，您还将包括 Twitter Bootstrap ( [`http://getbootstrap.com`](http://getbootstrap.com) )。创建空白的 `app.js` 和 `tvmaze.jquery.js` 文件，以及一个 `index.html` 文件，我们在这里添加需要使用 Bootstrap 来设计页面样式的部分(参考 [`http://getbootstrap.com`](http://getbootstrap.com) 了解如何从 CDN 使用 Bootstrap 的说明):

```js
<!DOCTYPE html>
<html>
  <head>
    <title>Chapter 10, TVMaze Plugin</title>
    <link rel='stylesheet' href='add URL to bootstrap css'>
</head>
  <body>
         <div class="container">
               <h1> TV Maze – TV Show Search </h1>
                  <form>
        <div class="form-group">
           <input type="text" class="form-control" id="showInput" placeholder="Search TV Show" required>
<button tyhpe="submit" class=" btn btn-primary" id-"submitButton">Submit</button>
        </dir>
                 </form>
           </div>
     <div>
            <table class="table">
                    <thead id="tableHead">
                           <tr>
                              <td>Name</td>
                              <td>Network</td>
                             <td>Type</td>
                              <td>Image</td>
                         </tr>
                   </thead>
              <tbody id="tableBody">
                </tbody>
          </table>

         <table class="table">

              <thead>
                   <tr>
                     <td>Airdate</td>
                     <td>Episode Name</td>
                     <td>Episode Number</td>
                     <td>Season</td>
                     <td>Run Time</td>
                     <td>Summary</td>
                  </tr>
            </thead>
             <tbody id="episodeInfo">

             </tbody>
         </table>
    </div>
 </div>
    <script src="jquery.js"></script>
    <script src="tvmaze.jquery.js"></script>
    <script src="app.js"></script>
  </body>
</html>
```

此时，你的页面应该看起来如图 10-1 所示。

img/A310335_2_En_10_Fig1_HTML.jpg)

图 10-1。

The page with some basic CSS styling

打开 `tvmaze.jquery.js` 并添加以下内容。我们添加以下内容来创建 `tvmaze` 对象，并为其分配方法:

```js
(function($) {

$.tvmaze = {
       getEpisode: function(showId, callback) {
        var req = $.ajax({
        url:'http://api.tvmaze.com/shows/' + showId + '/episodes'
        });
                  req.done(callBack);
    },

    getShow: function(showName, callBack) {
        var req = $.ajax({
                url:'http://api.tvmaze.com/search/shows/?q=' + showName
          });

          req.done(callBack);
   }
};

})(jQuery);
```

现在插件已经就绪，您可以开始调用 TVmaze 了。随着时间的推移，您可以添加功能来进行其他 API 调用。现在，您可以打开 `app.js` 并开始让应用工作。类似于 TVmaze 插件，这将是一个 IIFE(立即调用的函数表达式)。简而言之，它将在创建后立即运行。

```markdown
# jQuery 插件开发教程

## 代码示例与解释

```js
(function() {
    $('#submitButton').on('click', getShowName);

    function getShowName(evt) {
        evt.preventDefault();
        if ($('#showInput')[0].value.length > 0) {
            let searchValue = $('#showInput')[0].value;
            $().tvmaze.getShow(searchValue, (results) => {
                displayShowResults(results[0].show);
            });
        }
    }
})();
```

此时，该函数应该已经执行，jQuery 会向`submitButton`添加一个事件监听器。单击时，调用函数`getShowName()`并评估文本字段的值是否大于 0。如果是，它会将值赋给一个名为`searchValue`的变量。

在这里，您可以使用您最近创建的插件。使用从文本字段传递的值调用方法`getShow()`。在这个例子中，您可能会注意到回调函数看起来有点不同。这个例子使用了一个箭头函数。就您的目的而言，它的工作方式与普通的匿名函数完全相同。您的结果返回一个对象数组，然后传递给`displayShowResults()`函数，您接下来添加它，如下所示:

> **Note**
> 有关箭头函数与函数表达式有何不同的更多信息，请查看 MDN Web 文档: [`https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions`](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Functions/Arrow_functions)

```js
function displayShowResults(results) {
    $('#tableBody').html('<td id="episodeName" data-episodeid="' + results.id + '">'
        + results.name + '</td>' + '<td>'
        + checkNetwork(results.network) + '</td>'
        + '<td>' + results.type + '</td>'
        + '<td> <img class="image-border" src=" '
        + results.image.medium '"> </td>');
    $('#episodeInfo tr').remove();

    $('#episodeName').on('click', (event) => {
        getEpisodes(event.target.dataset.episodeid);
    });
}

function checkNetwork(networkName) {
    if (networkName != null) {
        return networkName.name;
    } else {
        return 'Not Listed';
    }
}
```

在这里，您开始显示您的插件为您进行的 API 调用的结果。jQuery 添加一行结果，显示 ID、名称和图像。还有一个叫做`checkNetwork()`的函数，只有在 API 返回的结果为 null 的情况下才会包含。在这种情况下，您会得到一个错误。为了避免这种情况，您可以检查是否有空值，如果有，就返回字符串`'Not Listed'`。

下一行删除任何以前的电视节目列表。第一次运行时，不会删除任何内容，但是您很快就会看到这一点变得多么重要。另一个点击事件被添加到 ID `episodeName`中。

如果您想知道数据属性在做什么，这里是它的用武之地。data 属性是 HTML5 的一部分，允许您添加没有任何可视化表示的额外信息。检索信息时，可以查看`dataset`属性，调用自己定制的属性`episodeid`。这样，您现在可以再次调用 TVmaze 插件并获取该电视节目的所有剧集:

```js
function getEpisodes(episodeID) {
    $().tvmaze.getEpisodes(episodeID, function(results) {
        for (var i = 0; i < results.length; i++) {
            $('#episodeInfo').append('<tr> <td>'
                + results[i].airdate + '</td> <td>'
                + results[i].name + '</td> <td>'
                + results[i].number + '</td> <td>'
                + results[i].season + '</td> <td>'
                + results[i].runtime + '</td> <td>'
                + results[i].summary + '<td>'
                + '</tr>');
        }
    });
}
```

本例中的最后一个函数调用 TVmaze 插件。当结果返回时，它将遍历这些结果，并在现有的表中添加一个新行，其中包含有关剧集的信息。

如果您在本地 web 服务器(例如，`http-server`)上运行它，您应该能够调用 API 并获得结果。图 10-2 显示了应该是什么样子的部分截图。

![img/A310335_2_En_10_Fig2_HTML.jpg](img/A310335_2_En_10_Fig2_HTML.jpg)

图 10-2。Results from the TVmaze site using the jQuery plugin

## 文件

我们将非常简要地讨论如何记录您的插件。为您的插件编写文档对其他可能使用它的开发人员来说很重要，但对您来说也是如此。当您在一段时间后重新访问一个插件时，好的文档确实很有帮助。

您需要清楚地记录每个方法。最好提供以下详细信息:

*   用一两句话描述这个方法的作用。
*   请注意该方法接受的选项、示例值以及每个选项的默认值。
*   举例说明插件的用法及其返回的数据。

以下是我如何记录你的`getShow()`方法的例子:

### The Getshow Method

`getShow()`是一个方法，它接受一个表示电视节目名称的字符串，并向 TVmaze 发出 Ajax 请求，返回该节目的 JSON 数据。

*   `showName`:这是一个字符串，表示您想要获取其数据的电视节目的 ID；比如:“重力下降”
*   `callback`:Ajax 请求返回数据时将被调用的函数。

它只需要一个字符串:

下面是一个使用示例，以及收到的响应:

```js
$.tvmaze.getShow({
    showName: "Star Wars: Rebels",
    callback: function(data) {
        console.log(data);
    }
});
```

返回的 JSON 是:

![img/A310335_2_En_10_Fig3_HTML.jpg](img/A310335_2_En_10_Fig3_HTML.jpg)

这是我如何记录方法的一个例子。我的主要原则是，如果我在考虑是否要记录某个功能，我无论如何都会去做。文档太多总比不够好。

## 摘要

这是又一个复杂的章节，您在其中探索了组织代码并学习了如何有效地重构。您的插件的最终用户将调用的方法都只有两行长，主要工作在您的工具方法中完成。

接下来，您将通过创建一个图像滑块插件来完成这本书。您将使用到目前为止在本书中学到的所有内容的组合来制作一个包装良好的 jQuery 插件，该插件具有良好的结构，通过选项为用户提供定制，并且可以很容易地重用。
```