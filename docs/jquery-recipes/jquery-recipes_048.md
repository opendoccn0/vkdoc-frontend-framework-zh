# `Indentingparagraphjq.js`

```
$(document).ready(function() {
$('p.feature1').addClass('indent1');
$('p.feature2').addClass('indent2');
$('p.feature3').addClass('indent3');
});
```

### 工作原理

第一条语句从 HTML 文件中选取 `feature1` 类的段落元素，并将 `indent1` 样式规则中定义的属性应用于它。类似地，第二条和第三条语句分别选取 `feature2` 类和 `feature3` 类的段落元素，并分别应用 `indent2` 和 `indent3` 样式规则中定义的属性。输出结果如图 12-3 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig3_HTML.jpg](img/192218_2_En_12_Fig3_HTML.jpg)

**图 12-3** 三个段落以三种不同级别缩进

## 12.4 为段落应用首字下沉

### 问题
你想让段落**的第一个字符**实现首字下沉效果。首字下沉可以使用不同的字体、不同的颜色，甚至可以使用图片。

### 解决方案
让我们考虑以下包含单个段落元素的 HTML 文件。

