# 使用尺寸

尺寸在 DOM 中扮演着重要角色，并且在 jQuery 中处理它们并不困难。jQuery 尺寸的一些重要方法有：

- `width()`
- `height()`
- `innerWidth()`
- `innerHeight()`
- `outerWidth()`
- `outerHeight()`

在我们开始讲解尺寸方法之前，我们先看看它们在 jQuery 中是如何工作的。图 4-5 展示了不同尺寸方法所应用的区域。

![A978-1-4842-0787-1_4_Fig5_HTML.gif](img/A978-1-4842-0787-1_4_Fig5_HTML.gif)

**图 4-5.** 尺寸方法示例

我们将在后续章节中讨论各种 jQuery 尺寸方法。

### jQuery `width()` 与 `height()` 方法

`width()` 方法用于设置或返回元素的宽度，`height()` 方法用于设置或返回元素的高度。这里需要注意，这两个方法均不包含内边距、外边距或边框。

要计算元素的宽度和高度，只需使用 `selector.width()` 和 `selector.height()` 方法。下一节将给出这些方法的使用示例。

### jQuery `innerWidth()` 与 `innerHeight()` 方法

`innerWidth()` 方法返回元素的宽度（包含内边距），`innerHeight()` 方法返回元素的高度（包含内边距）。这些定义足以解释何时使用哪种方法。当你需要获取包含内边距的宽度或高度时，就应该使用这些方法。

我们来看一个计算元素宽度、高度、内高度和内宽度的示例。先从以下 HTML 开始：

```html
<div id="apress" style="height:150px;width:300px;padding:10px;margin:3px;border:2px solid #4679BD;"></div>
<br>
<button>显示尺寸</button>
```

以下是用于计算所需尺寸的 jQuery 代码：

```javascript
$("button").click(function(){
  var txt="";
  txt+="<strong>div 的宽度：</strong> " + $("#apress").width() + "</br>";
  txt+="<strong>div 的高度：</strong> " + $("#apress").height() + "</br>";
  txt+="<strong>div 的内宽度：</strong> " + $("#apress").innerWidth() + "</br>";
  txt+="<strong>div 的内高度：</strong> " + $("#apress").innerHeight();
  $("#apress").html(txt);
});
```

这段代码很容易理解。我们有一个 `id="apress"` 的 `<div>`，并且知道这些方法将返回所需的结果，如图 4-6 所示。

![A978-1-4842-0787-1_4_Fig6_HTML.jpg](img/A978-1-4842-0787-1_4_Fig6_HTML.jpg)

*图 4-6.* 在 `click` 事件中元素的宽度、高度、内宽度和内高度

### jQuery `.outerWidth()` 与 `.outerHeight()` 方法

`.outerWidth()` 方法返回元素的宽度（包含内边距和边框），`.outerHeight()` 方法返回元素的高度（包含内边距、边框以及可选的外边距）。以下是对这些方法及其显著特征的简要说明：

`.outerWidth()`

- 该方法用于获取匹配元素集合中第一个元素的当前宽度。
- `.outerWidth()` 方法也包含内边距和边框。
- 该方法接受一个 `boolean` 类型的参数。如果为 `true`，则还包含外边距；如果为 `false`，则仅包含内边距和边框。

`.outerHeight()`

- 该方法用于获取匹配元素集合中第一个元素的当前高度，同时包含内边距和边框。
- 与 `.outerWidth()` 方法一样，`.outerHeight()` 方法也接受一个 `boolean` 值（`true` 或 `false`），用于决定是否包含外边距。

**注意：** 如果你想从 `.outerWidth()` 和 `.outerHeight()` 方法中获取正确的值，必须首先显示父元素，因为这两个方法在元素隐藏的情况下无法完美工作。

如果你在浏览器中打开开发者视图（我们演示时使用的是 Google Chrome），也可以看到所选元素的尺寸，如图 4-7 所示。

![A978-1-4842-0787-1_4_Fig7_HTML.jpg](img/A978-1-4842-0787-1_4_Fig7_HTML.jpg)

*图 4-7.* 在控制台中查看的尺寸

## 总结

在本章中，你学习了许多用于 DOM 操作的 jQuery 方法。在操作类型中，你学习了更改元素外观、创建和插入 DOM 元素以及对其进行操作。你还了解了 DOM 克隆的概念、如何移除元素，以及 jQuery 中尺寸的基础知识。