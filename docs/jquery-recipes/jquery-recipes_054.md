# 为列表项应用列表属性

### 问题

列表项广泛应用于下拉菜单、显示项目的层次结构等场景。您希望为列表项应用列表属性。

### 解决方案

我们创建一个包含特定列表项的 HTML 文件。以下是 HTML 代码。

**列表属性.html**

```html
<ul>
<li>茶</li>
<ul>
<li>大吉岭</li>
<li>阿萨姆</li>
</ul>
<li>绿叶</li>
<ul>
<li>草本</li>
<li>喀拉拉邦</li>
</ul>
<li>咖啡</li>
<ul>
<li>科钦</li>
<li>喀拉拉邦</li>
</ul>
</ul>
```

在应用列表属性之前，列表项的显示效果如图 12-14 所示。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig14_HTML.jpg](img/192218_2_En_12_Fig14_HTML.jpg)

**图 12-14** 未应用任何样式的无序列表项

我们来定义如下的样式规则。

**样式-列表属性.css**

```css
.dispdisc{list-style-type:disc}
```

`dispdisc` 样式规则会在列表项前显示一个实心圆点。以下是用于将 `dispdisc` 样式规则应用到列表项的 `jQuery` 代码。

**列表属性-jq.js**

```javascript
$(document).ready(function() {
$('li').addClass('dispdisc');
});
```

### 工作原理

`list-style-type` 被设置为 `disc`。图 12-15 显示了所有列表项前均出现实心圆点的效果。

![../images/192218_2_En_12_Chapter/192218_2_En_12_Fig15_HTML.jpg](img/192218_2_En_12_Fig15_HTML.jpg)

**图 12-15** 应用列表样式后的无序列表项

