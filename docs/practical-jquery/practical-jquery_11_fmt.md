# 移除与克隆 DOM 元素

在上一节中，我们讨论了创建新的 DOM 元素、在所选元素开头插入 DOM 元素以及在 DOM 中随机位置执行插入操作。有时，你需要移除或克隆 DOM 元素。我们来看一个可能用到此功能的场景。假设你在实现这样一个功能：点击某个“添加”按钮时，必须添加一整行；点击“删除”按钮时，必须移除一整行。

在这种情况下，你应该明白，移除和克隆对你来说是更好的方法。更深入地分析这个问题描述，你会发现，当需要添加新行时，你可以复制某个已存在的行。这就是克隆的用武之地。同样，当需要删除一行时，你必须要移除该行。话虽如此，如果你对 jQuery 框架提供的 `.clone()` 和 `.remove()` 方法有实践知识，那就尽管去尝试吧！

在这里，我们将采用循序渐进的方法，帮助你学习这两种方法。不过，在移除 DOM 元素之前，我们会先展示如何克隆它。

首先，我们来考虑 `.clone()` 方法。

-   `.clone()` 方法用于对选定的元素进行深拷贝。深拷贝意味着它会包含子节点、文本和属性。

-   其签名很简单，接受一个 `boolean` 值，即 `true` 或 `false`。

-   默认情况下，它接受 `false`，这意味着不会复制事件处理程序。如果你需要复制它们，则传递 `true` 作为值。

-   使用 `.clone()` 方法，你还可以在将克隆的元素插入 DOM 之前，修改克隆元素或其内容。

**注意**

你应该尽可能避免使用 `.clone()`，因为在某些情况下，如果你克隆的源元素包含某个 `id` 属性，它会产生一个重复 `id` 属性的副作用。但是，如果必须使用，你应该使用 `class` 属性作为标识符，而不是 `id` 属性。类可以重复，但 `id` 属性不能重复。

我们将用一个简单的例子来说明 `.clone()` 和 `.remove()` 方法。但在此之前，是时候考虑 `.remove()` 方法了。

`.remove()` 方法用于从过滤后的集合中移除匹配的元素集（包括所有文本和节点）。使用此方法时，它还会移除与该元素关联的数据和事件。其签名为：

```
$(selector).remove();
```

让我们用一个简单的例子来理解这个方法以及 `.clone()` 方法是如何工作的。你必须从一个 `div` 中删除所有段落，例如下面这个：

```html
<div class="apress-container">
  <p>This is a paragraph</p>
  <p>This is second paragraph</p>
  <button class="remove">Remove The Paragraphs</button>
  <button class="add">Clone The Paragraphs</button>
</div>
```

如果你编写一个简单的代码来删除这两个段落，可以使用 `.remove()` 方法，如下所示：

```javascript
$('button.remove').on('click', function() {
  $('p').remove();
});
```

类似地，`.clone()` 方法的代码可以写成：

```javascript
$('button.add').on('click', function() {
  $('p').clone();
});
```

结果会非常简单。它会显示一个按钮，在 `click` 事件上，段落会被移除。

**注意**

如果你想在不移除数据和事件的情况下移除元素，那么使用 `.detach()` 方法；如果你只想移除所选元素的内容，可以使用 `.empty()` 方法。对于好奇的读者，jQuery 官方参考资料一直都在。你可以分别在 [`api.jquery.com/detach/`](https://api.jquery.com/detach/) 和 [`api.jquery.com/empty/`](https://api.jquery.com/empty/) 阅读更多关于 `.detach()` 和 `.empty()` 方法的内容。

现在你已经熟悉了 `.clone()` 和 `.remove()` 方法的签名和用法。是时候做一个练习了。假设要求你开发一个带有添加和删除行选项的网页，并且规定必须使用 jQuery 完成。这就是你 jQuery 知识发挥作用的地方。

首先，你必须创建一个包含几个已经添加的元素，并且每个元素都有一个用于添加和删除行的按钮的页面。我们先看代码，然后再进行解释。让我们从 HTML 代码开始，如下所示：

```html
<div class="content-holder">
  <div class="apress-container">
    <div class="column">
      <h4>Add New Candidate</h4>
      <hr>
    </div>
    <div id="callable-row">
      <div class="row">
        <div class="large-4 column">
          <input name="first-name" type="text" placeholder="First Name">
        </div>
        <div class="large-4 column">
          <input name="last-name" type="text" placeholder="Last Name">
        </div>
        <div class="large-4 column">
          <input name="email" type="email" placeholder="Email">
        </div>
      </div>
    </div>
  </div>
  <div class="row lblca">
    <div class="large-4 column">
      <a href="javascript:void(0);" class="js-add-row">+ Add New Row</a>
    </div>
    <div class="large-4 column">
      <a href="javascript:void(0);" class="js-remove-row">- Delete Row</a>
    </div>
  </div>
</div>
```

你可以使用上面的代码生成你的 HTML 页面。既然你已经添加了 HTML，现在是时候让这个页面看起来稍微好一点了。我们将使用 CSS 来美化我们的网页。

```css
<style>
.lblca {
  overflow: hidden;
}

.row {
  width: 660px;
  margin: 0 auto;
  clear: both;
}

.column {
  width: 100%;
  float: left;
  padding: 0 10px 10px 10px;
}

.large-4 {
  width: 200px;
}

.content-holder {
  padding: 10px;
  border: solid 1px #ccc;
  border-radius: 5px;
  max-width: 680px;
  margin: 0 auto;
}

.content-holder input {
  border: solid 1px #ccc;
  border-radius: 3px;
  font: normal 14px/1.5rem "Trebuchet Ms", Arial;
  width: 100%;
  padding: 2px 8px;
}
</style>
```

现在正是见证实际 jQuery 运行的时候。下面的 jQuery 代码使我们能够添加和删除行：

```html
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script>
$('.js-add-row').on('click', function () {
  $('.apress-container').append($('#callable-row').html());
});

$('.js-remove-row').on('click', function () {
  var LastSiblings = $('#callable-row').siblings('.row:last-child');
  if (LastSiblings.length != 0) {
    LastSiblings.remove();
  } else {
    alert('Please Add New Row First');
  }
});
</script>
```

我们使用了 Google CDN 来指向 jQuery；你可以使用任何你选择的 CDN，或者按照你的方便包含 jQuery 库。

图 4-4 显示了上述 jQuery 的输出屏幕。

![A978-1-4842-0787-1_4_Fig4_HTML.jpg](img/A978-1-4842-0787-1_4_Fig4_HTML.jpg)

**图 4-4.** 展示克隆与移除元素的示例

如果你想查看工作演示或尝试，请访问以下 URL：[`jsfiddle.net/mukund002/t6tdp59v/1/`](http://jsfiddle.net/mukund002/t6tdp59v/1/)。