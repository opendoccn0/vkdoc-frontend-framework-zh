# float 属性

`float` 属性用于相对于同一容器中的另一个组件定位和格式化内容。它通常用于将文本环绕在图像周围。以下是有效的选项：

*   `left`：元素浮动到其容器的左侧。
*   `right`：元素浮动到其容器的右侧。
*   `none`：元素不浮动。这是默认值。
*   `inherit`：元素从其父元素继承 `float` 值。

`<body>` 元素的四周（所有四个边）设置了 `10px` 的内边距。ID 为 `image_slider` 的 `<div>` 元素的宽度和高度分别设置为 `210px` 和 `230px`。通过使用 `overflow` 属性，无法容纳在指定宽度和高度区域内的图像被隐藏起来。其想法是每次只使一张图像可见。整个 `<div>` 元素显示为一个块（即，它将在新行上显示并覆盖浏览器屏幕的整个宽度）。将移除无序列表项中的常规项目符号，并将无序列表的宽度和高度设置为 `1200px` 和 `210px`，以便容纳所有图像。无序列表的内外边距间距设置为 `0`。列表项的宽度和高度设置为 `210px` 和 `200px`，因为图像将仅通过列表项显示。使用 `float` 属性，列表项（即图像）被设置为在其容器内向左侧浮动。左右箭头图像的宽度和高度显示为 `20px`。左箭头设置为定位在左侧，右箭头图像设置为显示在右侧。

## Animation3jq.js

```
$(document).ready(function() {
$('img.leftarrow').click(function() {
if($("ul").css("marginLeft") == "0px"){
alert("You are at the first image");
} else {
$("#image_slider").children("ul").animate({
"margin-left" : "+=210px"
}, 2000);
};
});
$('img.rightarrow').click(function() {
if($("ul").css("marginLeft") == "-840px"){
alert("You are at the last image");
} else {
$("#image_slider").children("ul").animate({
"margin-left" : "-=210px"
}, 2000);
};
});
});
```

在这段 jQuery 代码中，使用了 `css()` 方法和 `margin-left` 属性，所以我们先来理解它们。