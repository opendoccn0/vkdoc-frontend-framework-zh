# jQuery 选择器与样式应用

`jQuery` 选择器用于选取文档中需要应用样式的区域。`jQuery` 还具备**事件处理**能力，即我们可以在特定操作发生时应用样式。

## 为引文框应用两张图片

以下是用于为引文框应用两张图片的样式规则。

**样式-引文框图片.css**

```css
.quote{
background-image:url(leftfig.jpg);
background-repeat: no-repeat;
margin:5%;
color:#00a;
font-style: italic;
padding:30px 5px 5px 30px;
}
.closing{
background-image:url(rightfig.jpg);
background-repeat: no-repeat;
background-position: bottom right;
}
```

以下是用于将样式规则 `quote` 和 `closing` 添加到具有 `feature` 类名的段落以及 `div` 元素的 `jQuery` 代码。

**引文框图片-jq.js**

```javascript
$(document).ready(function() {
$('p.feature').addClass('quote');
$('div').addClass('closing');
});
```

### 工作原理

`quote` 样式规则将 `leftfig.jpg` 应用于段落左上角。`background-repeat` 属性的值设置为 `no-repeat`，以确保图片仅显示一次。`margin` 属性使段落从浏览器窗口的四边各缩进 5%。`font-style` 属性使段落以斜体显示，而 `padding` 属性则设置了段落文本与图片之间的距离。`closing` 样式规则将 `rightfig.jpg` 应用于段落右下角。

应用这些样式后，您会看到引文框在两个对角处与两张图片一同显示，如图 12-13 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig13_HTML.jpg](img/192218_2_En_12_Fig13_HTML.jpg)

**图 12-13** 将段落设置为带图片的引文框

