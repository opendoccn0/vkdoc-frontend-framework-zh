# 仅对选定的列表项应用样式

### 问题

为了突出显示，您希望仅对部分列表项应用样式。

### 解决方案

要对选定的列表项应用样式，需要将它们与其他项区分开来。为了选取列表的一部分，您可以为其分配一个类名或一个 `id`。在本解决方案中，我们为需要突出显示的列表项分配 `id` 为 `intro`。

**选定列表.html**

```html
<ul>
<li>茶</li>
<ul>
<li>大吉岭</li>
<li>阿萨姆</li>
</ul>
<li id="intro">绿叶</li>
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

我们来在样式表文件中定义一个应用于具有 `intro` 的列表项的样式规则。

**样式-选定列表.css**

```css
.dispdisc{color:green;font-style:italic}
```

要将该样式规则中定义的属性应用于 `id` 为 `intro` 的列表项，您可以编写如下的 `jQuery` 代码。

**选定列表-jq.js**

```javascript
$(document).ready(function() {
$('#intro').addClass('dispdisc');
});
```



