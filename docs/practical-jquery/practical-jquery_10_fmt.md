# 4. 使用 jQuery 操作 DOM

在上一章中，我们讨论了使用 jQuery 遍历文档对象模型（DOM），现在你对 jQuery 的强大功能有了更深入的了解。本章将帮助你理解 DOM 操作，以制作更高效的网页。学完本章后，你将熟悉以下内容：

- 使用 jQuery CSS 方法编辑外观
- 编辑/更改元素的属性、内容和位置
- 创建和插入新的 DOM 元素
- 删除和克隆 DOM 元素
- 处理尺寸

## 使用 jQuery CSS 方法编辑外观

jQuery 提供的 CSS 方法可以对 HTML 节点添加/移除 CSS 类。也就是说，与其编写额外的 CSS 代码（有时甚至是内联样式）来调整 HTML 元素的样式，不如让这些 CSS 方法发挥作用。动态更改网页的样式很容易，但要做到这一点，你必须熟悉 jQuery 提供的众多 CSS 技巧中的一部分。

让我们从标志性的 `.css()` 函数开始。

```jquery
$('jQuery 选择器').css({"css 属性名":"css 属性值"});
```

因此，如果你想将段落元素的文本颜色更改为蓝色，可以通过编写以下代码来实现：

```jquery
$('p').css({"color":"blue"});
```

`.css()` 方法是一种便捷的方式，可以为选中的元素设置一些样式或获取一个或多个样式属性。这里需要注意的重要事项是，根据其用法，同一个 `.css()` 方法可以返回或设置某个特定的 CSS 属性。行为的变化取决于传入的值。

### 获取 CSS 属性

要获取指定 CSS 属性的值，必须使用以下签名：

`.css( propertyName );`

它只能接受一个 CSS 属性，如果你想返回一个或多个 CSS 属性的数组，可以使用`propertyNames`，例如：

`.css( propertyNames );`

例如，要检索由选择器`elem`表示的元素的全部四个渲染后的`border-width`值，你可以使用以下代码：

`$( elem ).css([ "borderTopWidth", "borderRightWidth", "borderBottomWidth", "borderLeftWidth" ])。`

> 注意：向 `.css()` 传递一个 CSS 属性数组将返回一个属性-值对的对象。此功能自 jQuery 1.9 起可用。

### 设置 CSS 属性

我们提到，jQuery 框架提供了一个便捷方法 `.css()`，用于设置由选择器表达式匹配的元素的 CSS 属性。为此，你必须使用 `.css()` 方法的以下签名：

`.css( propertyName , value );`

`.css()` 接受的两个参数简要说明如下：

*   `propertyName`：CSS 属性的名称，类型为字符串。
*   `value`：你必须设置的值。类型为字符串或数值。

利用这些信息，让我们尝试更改一个`div`元素的背景颜色。演示用的 HTML 代码如下所示：

```html
<!DOCTYPE html>
<html>
<head>
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<script>
$(document).ready(function(){
    $("button").click(function(){
        $("p").css("background-color","red");
    });
});
</script>
</head>
<body>
<h2>以下是视觉效果</h2>
<p style="background-color:#ff0000">这是一个红色的 p 元素。</p>
<p style="background-color:#00ff00">这是一个绿色的 p 元素。</p>
<p style="background-color:#0000ff">这是一个蓝色的 p 元素。</p>
<p>这是一个段落。你注意到颜色变化了吗？点击按钮查看变化。</p>
<button>设置 p 元素的 background-color</button>
</body>
</html>
```

在这个示例中，我们使用了来自 Google 库的 jQuery，不过你也可以根据需要使用其他内容分发网络（CDN）。代码很容易理解，因为你已经掌握了 jQuery 的基础知识。

在按钮的`click`事件中，我们为所有`p`元素设置 CSS 属性。因此，当你点击按钮时，所有段落都会变成红色。图 4-1 展示了上述代码的输出。

![A978-1-4842-0787-1_4_Fig1_HTML.jpg](img/A978-1-4842-0787-1_4_Fig1_HTML.jpg)

**图 4-1.** 所有`p`元素的属性更改后的代码输出

### 使用计算设置 CSS 属性

我们一直在说 jQuery 框架提供了一种非常便捷的方法来操作 HTML 元素的 CSS 属性。话虽如此，同样的 `.css()` 方法通过另一个签名，也可以用于设置 DOM 元素中的 CSS 属性。该功能是在 1.4 版本中引入的。在当前上下文中的 `.css()` 方法签名如下所示，并附有对其所接受参数的简要说明：

`.css( propertyName , function );`

*   `propertyName`：要设置或更改的 CSS 属性名称
*   `function`：一个返回要设置为 CSS 属性值的函数。该函数接收元素在集合中的索引，并将返回值设置为 CSS 属性。此外，`this` 表示正在调用 `.css()` 的当前元素。

> 注意：如果 setter 函数返回 `nothing` 或 `undefined`，则当前 CSS 属性保持不变。

让我们考虑一个简单的例子，使用 setter 函数来设置 CSS 属性。在这个例子中，我们将在`mouseover`事件中将`div`的颜色更改为红色。HTML 部分如下：

```html
<div>将鼠标悬停在此文本上即可看到颜色变化。</div>
<div>宾果，玛达夫！！</div>
```

虽然这里的 CSS 属性并不十分重要，但为了清晰和方便，我们提供如下：

```css
div {
    color: black;
    width: 250px;
    font-size: 20px;
}
```

而最重要的部分——jQuery 代码——如下所示：

```javascript
$( "div" ).on( "mouseover", function() {
    $( this ).css( "color", function(index){
        return index == 0 ? 'red' : 'green';
    } );
});
```

此操作的结果是，`div`元素内所包含的文本颜色会变为红色，因为在其被引用时只有一个`div`。也就是说，在示例提供的两个`div`元素中，只有鼠标悬停的那个`div`的文本颜色会改变。因为在那一刻，只有一个元素，参数`index`的值将为 0，因此函数会返回`red`。于是，CSS 颜色属性将变为`red`。你可以继续在 fiddle 上摆弄这些代码：[`http://jsfiddle.net/mukund002/5fufr1u4/2/`](http://jsfiddle.net/mukund002/5fufr1u4/2/)。

表 4-1 总结了可以传递给 `.css()` 方法以更改渲染后 HTML 页面内 CSS 属性的各种参数。

**表 4-1.** CSS Setter 方法接受的参数表格表示

| 参数 | 描述 |
| --- | --- |
| `Property` | 指定一个 CSS 属性，例如 `color`、`font-size` 等。 |
| `Value` | 指定一个 CSS 属性的值，例如 `"red"`、`"1.2em"` 等。 |
| `function(index,value)` | 指定返回新 CSS 属性值的函数 |

## 设置多个 CSS 属性

有许多用例需要设置多个 CSS 属性。在此之前，如果让你这样做，一个非常自然的做法是重复调用 `.css()` 方法，每次传递单个属性名和属性值对。但 jQuery 框架提供了一种机制，使得设置多个 CSS 属性和值比你想象的更简单。下面的签名应该能说明这一点：

`.css({property1:value1,property2:value2,property3:value3,...});`

现在，再次通过一个简单的例子来让用法更容易理解。让我们尝试在点击按钮元素时改变一些段落的文本颜色。此示例所需的基本 HTML 如下：

```
<script src="http://ajax.googleapis.com/ajax/libs/jquery/1.11.1/jquery.min.js"></script>
<body>
<button>为所有 p 元素设置多个 CSS 属性</button>
<p>这是第一个段落。</p>
<p>这是另一个段落。</p>
</body>
```

`jQuery`：

```javascript
$(document).ready(function(){
    $("button").click(function(){
        $("p").css({
            "color":"white",
            "background-color":"#4679BD",
            "font-family":"Arial",
            "font-size":"20px",
            "padding":"5px",
            "margin":"5px"
        });
    });
});
```

该代码从 `Google CDN` 加载 `jQuery`，然后简单地加载 `HTML`，如图 4-2 所示。

![A978-1-4842-0787-1_4_Fig2_HTML.jpg](img/A978-1-4842-0787-1_4_Fig2_HTML.jpg)

**图 4-2.** 代码运行前的 `HTML` 输出

现在运行代码。点击按钮，你将看到输出，如图 4-3 所示。

![A978-1-4842-0787-1_4_Fig3_HTML.jpg](img/A978-1-4842-0787-1_4_Fig3_HTML.jpg)

**图 4-3.** 代码的输出

> **注意：** 你也可以在 `jsfiddle.net` 上亲自尝试。请前往此 URL 进行测试：[`http://jsfiddle.net/mukund002/6k36eaoL/`](http://jsfiddle.net/mukund002/6k36eaoL/)。

### 编辑/更改元素的属性、内容和位置

`jQuery` 提供了多种方法，让编辑元素的属性、内容和位置变得轻而易举。值得注意的是，`HTML` 元素的属性对于打造令人满意的用户体验也相当重要。例如，`title` 属性在应用了适当的 `CSS` 样式后，可以作为工具提示使用。因此，你可以利用 `jQuery` 框架提供的方法，修改目标元素的属性、元素内部的内容以及元素的位置。

### 编辑属性

在进入正题之前，我们先来思考一下，在 `HTML` 中属性究竟是什么。属性是附加到 `HTML` 元素上的额外信息，根据属性的不同，它们服务于各种目的。例如，图片标签的 `alt` 属性用于提供替代文本，这有助于用户在图片未完全加载时看到一段文字描述。

`jQuery` 框架提供的 `attr()` 方法用于设置或返回所选元素的属性和值。当该方法用于返回属性值时，它会返回第一个匹配元素的属性值。当该方法用于设置属性值时，它会为匹配元素集合设置一个或多个属性/值对。

`attr()` 方法的签名如下，并附有其主要特点列表：

`.attr(attributeName)`

- 此方法用于获取一组匹配元素中第一个元素的属性值。

- 返回类型为字符串，`attributeName` 是要获取的属性名称。

- 此方法可以直接在 `jQuery` 对象上调用，并且可以轻松地与其他 `jQuery` 方法链式调用。

- `.attr()` 方法也利用了浏览器兼容性方面的优势。即使某些属性的值在同一浏览器的不同版本中报告不一致，它们也能消除浏览器兼容性问题。

> **注意**：如果你仍在使用 `IE 6`、`7` 或 `8`，应避免尝试更改 `HTML` 文档中 `input` 元素的 `type` 属性（或特性）。这会导致错误。不过，新浏览器不存在此问题。

在介绍 `.attr()` 方法的下一个签名之前，有必要先了解 `.prop()` 方法，因为它涉及到更改 `DOM` 属性。在 `jQuery 1.6` 之前，`.attr()` 方法在检索某些属性时，有时会获取属性值，这可能导致行为不一致。

为克服这种不一致的行为，`jQuery 1.6` 引入了 `.prop()` 方法，它提供了一种检索属性值的方式，而 `.attr()` 则检索特性。例如，如果我们要检索和更改 `DOM` 属性，如 `checked`、`selected` 或 `disabled` 状态，就必须使用 `.prop()` 方法。让我们看一个示例，展示复选框的 `checked` 特性和属性。

```html
// HTML
<input id="chk" type="checkbox" checked="checked">
<label for="chk"><b>点击此处选中我</b></label>
<div></div>

// jQuery
<script>
$( "input" )
    .change(function() {
        var $input = $( this );
        $( "div" ).html( ".attr( 'checked' ): <b>" + $input.attr( "checked" ) + "</b><br><br>" +
            ".prop( 'checked' ): <b>" + $input.prop( "checked" ) + "</b>");
    })
    .change();
</script>
```

结果将展示 `.prop()` 的工作方式。它会返回一个布尔值。您可以亲自尝试： [`jsfiddle.net/mukund002/veebLu2p/`](http://jsfiddle.net/mukund002/veebLu2p/)。

在某些情况下，`.attr()` 还有几个有用的签名。

`.attr(attributeName, value)`

- 此方法用于为一组匹配元素设置一个或多个属性。`attributeName` 的类型为字符串。

- `value` 参数为属性设置值，它可以接受 `string` 和 `number` 类型。

`.attr(attributeName, function)`

- 这在设置多个属性或使用函数返回的值时非常有用。

`.attr(attribute)`

- 这在您设置一个属性-值对的对象时非常有用。

- 返回类型是一个普通对象。

### 编辑内容

当你想在 `jQuery` 中操作内容时，你需要使用 `jQuery` 的 `.text()`、`.html()` 和 `.position()` 方法。我们将依次介绍每一种方法。

#### `.text()`

`jQuery` 的 `.text()` 方法用于设置或返回所选元素（包括其后代元素）的文本内容。当你使用此方法返回内容时，它会返回所有匹配的元素，并且 `HTML` 标记会被移除。

从 `.text()` 方法的 `getter` 版本开始，当你使用此方法获取内容时，其签名如下，并附有相同的主要特点列表：

`.text()`

- 此方法不接收任何参数。

- `.text()` 方法的结果是一个字符串，包含所有元素组合在一起的文本。由于 `HTML` 解析器的差异，不同浏览器中的结果可能会有所不同。这种差异可能仅在于换行符或空白字符。

例如，考虑以下 `HTML`：

```html
<div class="container">
    <div class="apress">作者有</div>
    <ul>
        <li>库马尔</li>
        <li>乔杜里</li>
    </ul>
</div>
```

要查看 `.text()` 方法的输出，我们将使用：

```javascript
alert($("div.container").text());
```

结果大致如下：

```
作者有
    库马尔
    乔杜里
```

你可以访问此 `fiddle` 地址查看并尝试一些简单的实验： [`jsfiddle.net/mukund002/9h9hsndd/1/`](http://jsfiddle.net/mukund002/9h9hsndd/1/)。

现在我们来介绍 `.text()` 方法的 `setter` 版本，这是 `.text()` 方法的其他签名。其使用方法如下，并附有其特点列表：

`.text(textcontent)`

- 此方法用于设置集合中所有匹配元素的内容。

- 它接受 `number`、`string` 或 `boolean` 类型。

> **注意**：如果你在参数中传递任何特殊字符，它将被替换为相应的 `HTML` 实体。

在使用 `jQuery` 处理 `HTML` 元素中包含的文本内容时，值得注意的是，`.html()` 和 `.val()` 方法也将服务于类似的目的。

#### `.html()`

`.html()` 方法用于设置或返回匹配元素的 `HTML` 内容（在 `JavaScript` 中相当于 `innerHTML`）。用于返回内容时，它会返回第一个匹配元素的内容；用于设置内容时，它会覆盖所有匹配元素的内容。
```

与功能类似的方法相比，该方法的签名与`.text()`方法非常相似。其基本形式如下所示，同时包含该方法的一个显著特性：

```
.html()
```

*   这是`.html()`方法的第一个版本，不接受任何参数，且不适用于 XML 文档。这一差异值得注意。

需要牢记的重要事项是：如果选择器表达式匹配了多个元素，则只会返回第一个匹配元素的 HTML 内容。例如，以下 HTML 代码需要检索`div`内容，其中第一个`div`的`class`为`"container"`，另一个`div`的`class`为`"apress"`。代码如下：

```html
<div class="container">
    <div class="apress">Welcome Readers</div>
</div>
```

用于演示`.html()`方法的 jQuery 代码如下：

```javascript
$("div.container").html();
```

结果如下：

```html
<div class="apress">Welcome Readers</div>
```

类似地，我们可以使用`.html`的其他签名，如下所示，其后列出了每种签名的用途说明：

```
.html( content )
```

*   与`.html()`不同，此签名中的参数是必需的。

*   `.html( content )`方法用于为选中元素设置新内容，且可包含 HTML 标签。

```
.html( function( index, currentcontent ) )
```

*   该方法也用于设置新内容，通过一个返回新内容的函数来实现。

*   `index`返回索引位置，`currentcontent`返回选中元素的当前 HTML 内容。

> **提示**
>
> 如需设置或返回选中元素的文本内容，请使用`.text()`方法而非`.html()`。当需要处理 HTML 内容时，建议使用`.html()`。

## `.position()`

在修改文本内容时，有时也需要调整某些 HTML 元素的位置。为此，jQuery 框架提供了`.position()`方法供使用。让我们通过一个示例来更清晰地理解`.position()`方法的应用场景。假设你需要在网页上打开一个弹窗，并希望将该弹窗定位在网页中心。在多种实现居中弹窗的方法中，它们都有一个共同点：都会用到 x 轴和 y 轴。

基于此，来看一下`.position()`的写法。`.position()`的签名如下所示，其后列出了该方法的关键特性：

```
.position()
```

*   `.position()`方法允许用户获取匹配元素集中当前的位置。

*   该方法返回一个包含`top`和`left`两个属性的对象。

> **注意**
>
> jQuery 不会返回隐藏元素的位置。同样重要的是，如果用户放大或缩小页面，它也不会返回正确的坐标。

现在，我们提供一个示例，该示例将显示选中元素的位置（`top`和`left`）。示例的 HTML 部分如下：

```html
<p>This paragraph returns has some X and Y coordinates</p>
<button>Show me the co-ordinates</button>
```

对应的 jQuery 代码如下：

```javascript
$("button").click(function(){
    var position = $("p").position();
    alert("Top: " + position.top + " Left: " + position.left);
});
```

如示例所示，我们有一个`<p>`元素和一个`button`元素。在按钮元素的`click`事件中调用了`alert`，返回了`<p>`元素的位置。结果将以`Top`和`Left`的形式返回位置。输出结果为：`Top`: 0, `Left`: 8。

> **注意**
>
> 你可以在以下 fiddle 中查看结果位置：[`http://jsfiddle.net/mukund002/m2x4kw70/`](http://jsfiddle.net/mukund002/m2x4kw70/)

## 创建并插入新的 DOM 元素

根据你目前所学的内容，你知道使用 jQuery 框架提供的丰富库可以轻松地操作 DOM 元素。现在，我们将探讨在现有 DOM 中创建并插入新元素的可能性。在此，我们想强调一点：使用 JavaScript 创建新 DOM 元素非常简单，因此我们将比较 JavaScript 和 jQuery 两种实现方式。

从 JavaScript 开始，我们使用`document.createElement()`函数来创建新元素。例如，如果你想要创建一个新的`div`元素并将引用存储到某个变量中，可以使用以下代码：

```javascript
var div = document.createElement('div');
```

在这个示例中，我们只创建了一个新元素，但并未将其插入到文档中。要将这个新元素插入到`body`标签的末尾，必须使用`.appendChild()`函数。此情况下，实现创建新元素并插入到现有 DOM 的两个目标，代码如下：

```javascript
var div = document.createElement('div');
document.body.appendChild(div);
```

使用 jQuery，我们将展示 DOM 操作同样简单。无需单独创建元素，只需调用`.append()`方法，如下所示：

```javascript
$('body').append('div');
```

此处，代码创建了一个新元素并将其插入到闭合`body`标签之前。你会注意到，使用 jQuery 方法还为我们节省了一行代码！

`.append()`的签名如下：

```
.append( content [, content ] )
.append( function( index, content ) )
```

*   `.append()`函数用于在每个元素的末尾插入指定内容。

*   第一个签名中的内容可以是`htmlString`、`Element`或对象数组类型。

*   当需要将内容作为元素的最后一个子元素插入时，此方法非常有用。

> **提示**
>
> 如需将内容作为元素的第一个子元素插入，请使用`.prepend()`方法。

### `.append()` vs. `.appendTo()`

在介绍其他插入 DOM 元素的方法之前，我们先来区分一下`.append()`和`.appendTo()`——jQuery 框架提供的另一个同样支持插入元素到现有 DOM 的方法。

`.append()`和`.appendTo()`方法执行相同的任务，输出结果也相同。然而，它们的签名在内容和选择器的放置位置上有所不同。在`.append()`中，选择器在前；而在`.appendTo()`中，内容在前，选择器表达式在后。让我们通过以下 HTML 来理解两者签名的区别：

```html
<div class="apress"> It is a container area.</div>
```

对于`.append()`，使用如下代码：

```javascript
$('.apress').append("<div class='author'> It is a container</div>");
```

而对于`.appendTo()`，则使用：

```javascript
$("<div class='author'> It is a new container</div>").appendTo('.apress');
```

两种情况下的输出结果相同，均为以下 HTML：

```html
<div class="apress">It is a container
  <div class="author">It is a new container</div>
</div>
```

## 在特定位置插入新元素

现在，我们该讨论其他插入 DOM 元素的方法了。在某些情况下，你可能需要在某个特定元素之前或之后插入新元素，或者必须将元素插入到，比如说，第三个或第四个索引位置。针对这些情况，你可以使用诸如`.before()`和`.after()`这样的方法。

我们先来看一下`before()`和`after()`的方法签名，然后基于这些方法看一些实际应用中的挑战。

`.before( content [, content ] )`

- `.before()`方法用于在匹配元素集合中的每个元素之前插入内容。

- 你插入的内容类型可以是一个或多个额外的 DOM 元素、元素数组，或者是一个 HTML 字符串或 jQuery 对象。

# jQuery DOM操作示例

例如，考虑一个使用以下 HTML 的示例：

```html
<div class="container">
<div class="apress">Authors<div>
<div>
```

如果你像这样使用 `.before()`：

```javascript
$('.apress').before("<p>How are you?</p>");
```

你将得到以下结果：

```
How are you? Authors
```

另一方面，`.after()` 方法在匹配元素集合之后插入内容。`.after()` 的方法签名与 `.before()` 方法相同。

如果你对同一个 HTML 示例使用 `.after()` 方法：

```javascript
$('.apress').after("<p>How are you?</p>");
```

结果将是：

```
Authors How are you?
```

### 将方法付诸实践

现在你已经对几个方法有了一定了解，是时候看一个实际示例了，我们将创建一个新元素，然后将其插入到内容的末尾或内容之前。我们先来看一下 HTML。然后，会展示 CSS，之后我们再更详细地研究 jQuery。

以下是需要查看的 HTML 代码：

```html
<div class="content-holder">
<form method="post">
<fieldset id="payment-slip">
<legend>CREATING A NEW ELEMENT</legend>
<div class="row">
<div class="large-4 column">
Upload Slip 1 :
</div>
<div class="large-4 column">
<input type="file" name="Slip1">
</div>
<div class="large-4 column">
<input type="submit" value="Upload">
</div>
</div>
</fieldset>
<div class="text-right"><a href="javascript:void(o);" class="js-add-new-slip">+ Add New Slip</a></div>
<hr>
<fieldset>
<legend>inserting HTML elements at the end of the selected element</legend>
<div class="paragraph-container">
<p class="paragraph-1">
Paragraph 1: <br><br>
Lorem Ipsum is simply dummy text of the printing and typesetting industry.
</p>
</div>
</fieldset>
<div class="text-right"><a href="javascript:void(o);" class="js-new-paragraph">+ Add New Paragraph</a></div>
<hr>
<fieldset>
<legend>inserting HTML elements at the beginning of the selected element</legend>
<div class="paragraph-container2">
<p class="Nparagraph1">
Paragraph 1: <br><br>
Lorem Ipsum is simply dummy text of the printing and typesetting industry.
</p>
</div>
</fieldset>
<div class="text-right"><a href="javascript:void(o);" class="js-new-paragraph2">+ Insert Before Selected ELEMENT</a></div>
<hr>
<fieldset>
<legend>inserting HTML elements after the selected element</legend>
<p class="After-paragraph1">
Paragraph 1: <br><br>
Lorem Ipsum is simply dummy text of the printing and typesetting industry.
</p>
</fieldset>
<div class="text-right"><a href="javascript:void(o);" class="js-after-paragraph">+ Insert After Selected ELEMENT</a></div>
</form>
</div>
```

因为这是纯 HTML 代码，除了说明这会生成 HTML 视图外，我们不会提供其他解释。现在，将展示一些 CSS 代码，和 HTML 一样，我们不打算解释它。

```css
<style>
*{
box-sizing: border-box;
font-family:Arial;
}
.content-holder{
border:solid 1px #ccc;
border-radius:5px;
padding:10px;
max-width:778px;
margin:0 auto;
overflow:hidden;
}
h5{
border-bottom:solid 2px #ccc;
margin-bottom:10px;
padding:10px 0;
}
.column{
float:left;
padding:0 10px 10px 10px;
}
.large-4{
width:33.333%
}
.text-right{
text-align:right;
}
</style>
```

现在我们已经完成了代码的视图部分，是时候执行一些操作了。在下面的 jQuery 中，你将实际执行将元素插入到 DOM 中的任务。

```
<script>
(function(){
var `Slipcount` = 0,`Paragraphcount`=0,`NParagraphcount`=0,`aftercount`=0;
$('.js-add-new-slip').on('click',function(){
`Slipcount` += 1;
if(`Slipcount`<=2){
var newSlip = '<div class="row">' +
'<div class="large-4 column">Upload Slip '+parseInt(`Slipcount`+1)+': </div>'+
'<div class="large-4 column">'+
'<input type="file" name="Slip'+parseInt(`Slipcount`+1)+'">'+
'</div>'+
'<div class="large-4 column">'+
'<input type="submit" value="Upload">'+
'</div>'+
'</div>';
$('#payment-slip').append(newSlip);
}else{
alert('You have reached the maximum number of uploads, please refresh your browser');
}
});
$('.js-new-paragraph').on('click',function(){
`Paragraphcount` += 1;
if(`Paragraphcount`<=2){
var newParagraph = '<p class="paragraph-'+parseInt(`Paragraphcount`+1)+'">' +
'Paragraph '+parseInt(`Paragraphcount`+1)+':<br><br>'+
'It is a long established fact that a reader will be more interested in
having illustrations in text explanations.'+
'</p>';
$(newParagraph).appendTo('.paragraph-container');
}else{
alert('You have performed the maximum number of uploads, please refresh your'+
'browser');
}
});
$('.js-new-paragraph2').on('click',function(){
`NParagraphcount` += 1;
if(`NParagraphcount`<=1){
var NParagraph = '<p class="Nparagraph-'+parseInt(`NParagraphcount`+1)+'">' +
'Paragraph '+parseInt(`NParagraphcount`+1)+':<br><br>'+
'This paragraph is coming before selected elements'+
'</p>';
$('.Nparagraph1').before(NParagraph);
}else{
alert('You have reached the maximum limit, please refresh your browser');
}
});
$('.js-after-paragraph').on('click',function(){
`aftercount` += 1;
if(`aftercount`<=1){
var afterParagraph = '<p class="After-paragraph-'+parseInt(`aftercount`+1)+'">' +
'Paragraph '+parseInt(`aftercount`+1)+':<br><br>'+
'This paragraph is coming after selected elements'+
'</p>';
$('.After-paragraph1').after(afterParagraph);
}else{
alert('You have reached the maximum limit, please refresh your browser');
}
});
})(jQuery);
</script>
```

我们之前在本节中学到的内容在上面的示例中得到了应用。在第一个段落中，我们创建了一个新元素，用于实现此功能的关键代码基于`.append()`方法的使用。该代码确保如果创建了两个元素，则不允许添加第三个元素。在代码的其余部分，为了进行说明，使用了`.after()`和`.before()`方法。我们建议你在自己的系统上甚至在`jsfiddle`上尝试此代码示例。代码位于`jsfiddle.net/mukund002/Ldj2sjL9/4/`。