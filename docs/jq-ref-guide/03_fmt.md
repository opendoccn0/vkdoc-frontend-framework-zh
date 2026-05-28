# 三、DOM 遍历方法

> 因为有一列火车进站了
>
> 但它正在走向一个新的目的地
>
> -德沃，
>
> “这对我来说无关紧要”

除了[第 2 章](02.html "Chapter 2. Selector Expressions")中描述的选择器表达式外，jQuery 还提供了多种 DOM 遍历方法来帮助我们选择文档中的元素。这些方法提供了很大的灵活性，甚至允许我们在一条链中作用于多组元素，如：

```js
$('div.section > p').addClass('lit').lt(1).addClass('profound');
```

有时，在选择器表达式和相应的 DOM 遍历方法之间进行选择只是一个品味问题，但毫无疑问，表达式和方法的组合集是一个非常强大的工具集，可以获得我们想要的任何东西。

从 jQuery1.1 开始，DOM 遍历方法不会修改它们发送到的 jQuery 对象。相反，将构造一个新的 jQuery 对象，其中包含对原始对象的引用。可以使用`.end`方法检索原始对象。

## jQuery 工厂函数

以下函数是整个 jQuery 库的基础，因为它允许我们创建所有其他方法都附加到的 jQuery 对象。

## `$()`

创建一个新的 jQuery 对象来匹配 DOM 中的元素。

```js
$(selector[, context])
$(element)
$(elementArray)
$(object)
$(html)
```

### 参数（第一版）

*   选择器：包含选择器表达式的字符串
*   上下文（可选）：DOM 树中要搜索的部分

### 参数（第二版）

*   元素：要包装在 jQuery 对象中的 DOM 元素

### 参数（第三版）

*   elementArray：包含一组要包装在 jQuery 对象中的 DOM 元素的数组

### 参数（第四版）

*   对象：要克隆的现有 jQuery 对象

### 参数（第五版）

*   html：包含描述要创建的新 DOM 元素的 html 片段的字符串

### 返回值

新构造的 jQuery 对象。

### 说明

在上面列出的第一个公式中，`$()`在 DOM 中搜索与提供的选择器匹配的任何元素，并创建引用这些元素的新 jQuery 对象：

```js
$('div.foo');
```

在[第 2 章](02.html "Chapter 2. Selector Expressions")中，我们探讨了可在此字符串中使用的选择器表达式的范围。

### 选择器上下文

默认情况下，选择器从文档根开始在 DOM 中执行搜索。但是，通过使用`$()`函数的可选第二个参数，可以为搜索提供另一个上下文。例如，如果我们希望在回调函数中搜索元素，我们可以限制该搜索：

```js
$('div.foo').click(function() {
  $('span', this).addClass('bar');
});
```

由于我们已将范围选择器限制在`this`的上下文中，因此只有单击元素中的范围才会获得额外的类。

选择器上下文对于 XML 文档也很有用，因为它们不构成默认 DOM 树的一部分。例如，如果 AJAX 调用在变量数据中返回了 XML 结构，那么我们可以在该结构中执行搜索：

```js
$('//foo/bar', data)
```

在内部，选择器上下文是通过`.find`方法实现的，所以`$(selector, context)`相当于`$(context).find(selector)`。

#### 注

虽然 jQuery API 仅将 DOM 元素、DOM 元素数组和 jQuery 对象指定为有效上下文，但实际上这里也可以使用选择器和 HTML 片段。

### 包装 DOM 元素

这个函数的第二个和第三个公式允许我们使用 DOM 元素创建一个 jQuery 对象。该工具的一个常见用途是对已传递给关键字`this`中回调函数的元素执行 jQuery 方法：

```js
$('div.foo').click(function() {
  $(this).slideUp();
});
```

此示例导致在单击时使用滑动动画隐藏元素。在调用 jQuery 方法之前，必须将元素包装在 jQuery 对象中，因为处理程序会将关键字`this`中单击的项作为裸 DOM 元素接收。

### 克隆 jQuery 对象

当 jQuery 对象作为参数传递给`$()`时，将创建一个引用相同 DOM 元素的新 jQuery 对象。然后可以修改初始对象而不影响新对象。

### 创造新元素

如果将字符串作为参数传递给`$()`，jQuery 将检查该字符串是否类似于 HTML。如果不是，字符串将被解释为选择器表达式，如上所述。但是，如果字符串看起来是一个 HTML 片段，jQuery 将尝试创建 HTML 描述的新 DOM 元素。然后创建并返回引用这些元素的 jQuery 对象。我们可以在此对象上执行任何常用的 jQuery 方法：

```js
$('<p>My <em>new</em> paragraph</p>').appendTo('body');
```

元素的实际创建由浏览器的`innerHTML`机制处理。具体来说，jQuery 创建一个新的`<div>`元素，并将该元素的 innerHTML 属性设置为传入的 HTML 片段。这意味着为了确保跨平台兼容性，代码段必须格式良好。可以包含其他元素的标记应始终与结束标记配对：

```js
$('<a></a>');
```

不能包含元素的标记应快速关闭：

```js
$('<img />');
```

## 过滤方法

这些方法从 jQuery 对象匹配的集合中删除元素。

### `.filter()`

将匹配元素集减少为与选择器匹配或通过函数测试的元素集。

```js
.filter(selector)
.filter(function)
```

#### 参数（第一版）

*   选择器：一个字符串，包含一个选择器表达式以匹配元素

#### 参数（第二版）

*   函数：用于测试集合中每个元素的函数

#### 返回值

新的 jQuery 对象。

#### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.filter`方法从匹配元素的子集构造一个新的 jQuery 对象。针对每个元件对提供的选择器进行测试；与选择器匹配的所有元素都将包含在结果中。

考虑一个页面，上面有一个简单的列表：

```js
<ul>
  <li>list item 1</li>
  <li>list item 2</li>
  <li>list item 3</li>
  <li>list item 4</li>
  <li>list item 5</li>
  <li>list item 6</li>
</ul>
```

我们可以将此方法应用于列表项集：

```js
$('li').filter(':even')
```

此调用的结果是 jQuery 对象包装项`1, 3`和`5`，因为它们与选择器匹配（请记住：偶数和：奇数使用基于 0 的索引）。

#### 使用过滤功能

这种方法的第二种形式允许我们根据函数而不是选择器过滤元素。假设我们有一个更复杂的 HTML 片段：

```js
<ul>
  <li><strong>list</strong> item 1 - one strong</li>
  <li><strong>list</strong> item <strong>2</strong> - two <span>strongs</span></li>
  <li>list item 3</li>
  <li>list item 4</li>
  <li>list item 5</li>
  <li>list item 6</li>
</ul>
```

我们可以选择列表项，然后根据其内容进行筛选：

```js
$('li').filter(function(index) {
  return $("strong", this).length == 1;
})
```

此表达式的结果将仅为第一个列表项，因为它正好包含一个`<strong>`标记。在 filter 函数中，`this`依次引用每个 DOM 元素。传递给函数的参数告诉我们 jQuery 对象匹配的集合中该 DOM 元素的索引。

我们还可以利用通过函数传递的`index`：

```js
$('li').filter(function(index) {
  return index % 3 == 2;
})
```

此表达式的结果将是第三个和第六个列表项，因为它使用模数运算符（`%`）选择索引值为 3 的每个项，该值除以 3 后，余数为 2。

### `.not()`

# jQuery 方法

## .not()

从匹配的元素集中删除元素。

```js
.not(selector)
.not(elements)
```

### 参数（第一版）

*   `selector`：一个字符串，包含一个选择器表达式以匹配元素

### 参数（第二版）

*   `elements`：要从匹配集中删除的一个或多个 DOM 元素

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.not` 方法从匹配元素的子集构造一个新的 jQuery 对象。针对每个元件对提供的选择器进行测试；与选择器不匹配的元素将包含在结果中。

考虑一个页面，上面有一个简单的列表：

```js
<ul>
  <li>list item 1</li>
  <li>list item 2</li>
  <li>list item 3</li>
  <li>list item 4</li>
  <li>list item 5</li>
</ul>
```

我们可以将此方法应用于列表项集：

```js
$('li').not(':even')
```

此调用的结果是 jQuery 对象包装项`2`和`4`，因为它们与选择器不匹配（请记住：偶数和：奇数使用基于 0 的索引）。

### 移除特定元件

`.not` 方法的第二个版本允许我们从匹配的集合中删除元素，假设我们以前通过其他方法找到了这些元素。例如，假设我们的列表中有一个标识符应用于它的一个项：

```js
<ul>
  <li>list item 1</li>
  <li>list item 2</li>
  <li id="notli">list item 3</li>
  <li>list item 4</li>
  <li>list item 5</li>
</ul>
```

我们可以使用本机 JavaScript `getElementById` 函数获取第三个列表项，然后将其从 jQuery 对象中删除：

```js
$('li').not(document.getElementById('notli'))
```

此表达式生成一个 jQuery 对象，该对象匹配项`1, 2, 4`和`5`。我们可以用一个更简单的 jQuery 表达式完成同样的事情，但是当其他库提供对普通 DOM 节点的引用时，这种技术会很有用。

## .contains()

将匹配元素集减少为包含指定文本的元素集。

```js
.contains(text)
```

### 参数

*   `text`：要搜索的文本字符串

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.contains` 方法从匹配元素的子集构造一个新的 jQuery 对象。在每个元素中搜索提供的文本；包含文本的所有元素（即使在子元素中）都将包含在结果中。

考虑一个页面，上面有一个简单的列表：

```js
<ul>
  <li>list item 1</li>
  <li>list <strong>item</strong> 2</li>
  <li>list item 3</li>
  <li>list item 4</li>
  <li>list item 5</li>
</ul>
```

我们可以将此方法应用于列表项集：

```js
$('li').contains('item 2')
```

此调用的结果是 jQuery 对象包装`item 2`，因为它包含指定的文本。搜索是使用 jQuery 的`.text`方法执行的，因此搜索文本可以位于匹配元素集或其任何后代中文本字符串串联的任何位置。

## .eq()

将匹配元素集减少为指定索引处的元素集。

```js
.eq(index)
```

### 参数

*   `index`：表示元素基于*0 的*位置的整数

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.eq` 方法从一个匹配元素构造一个新的 jQuery 对象。提供的索引标识此元素在集合中的位置。

考虑一个页面，上面有一个简单的列表：

```js
<ul>
  <li>list item 1</li>
  <li>list item 2</li>
  <li>list item 3</li>
  <li>list item 4</li>
  <li>list item 5</li>
</ul>
```

我们可以将此方法应用于列表项集：

```js
$('li').eq(2)
```

此调用的结果是 jQuery 对象包装`item 3`。请注意，提供的索引是基于*0 的*，它指的是元素在 jQuery 对象中的位置，而不是 DOM 树中的。

## .lt()

将匹配元素集减少到指定索引之前的元素。

```js
.lt(index)
```

### 参数

*   `index`：一个整数，表示选择元素之前基于*0 的*位置

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.lt` 方法从匹配元素的子集构造一个新的 jQuery 对象。提供的`index`标识集合中一个元素的位置；在此之前的所有元素都将包含在结果中。

考虑一个页面，上面有一个简单的列表：

```js
<ul>
  <li>list item 1</li>
  <li>list item 2</li>
  <li>list item 3</li>
  <li>list item 4</li>
  <li>list item 5</li>
</ul>
```

我们可以将此方法应用于列表项集：

```js
$('li').lt(2)
```

此调用的结果是一个 jQuery 对象包装项`1`和`2`。请注意，提供的索引是基于*0 的*，指的是 jQuery 对象中元素的位置，*而不是 DOM 树中的*。

## .gt()

将匹配元素集减少为指定索引之后的元素。

```js
.gt(index)
```

### 参数

*   `index`：一个整数，表示选择元素后基于*0 的*位置

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.gt` 方法从匹配元素的子集构造一个新的 jQuery 对象。提供的`index`标识集合中一个元素的位置；在这个元素之后的所有元素都将包含在结果中。

考虑一个页面，上面有一个简单的列表：

```js
<ul>
  <li>list item 1</li>
  <li>list item 2</li>
  <li>list item 3</li>
  <li>list item 4</li>
  <li>list item 5</li>
</ul>
```

我们可以将此方法应用于列表项集：

```js
$('li').gt(2)
```

此调用的结果是一个 jQuery 对象，它包装了项目 4 和 5。请注意，提供的索引是基于*0 的*，它指的是 jQuery 对象中元素的位置，*而不是 DOM 树中的*。

## 树遍历方法

这些方法使用 DOM 树的结构来定位一组新的元素。

### .find()

获取当前匹配元素集中每个元素的子代，并通过选择器进行筛选。

```js
.find(selector)
```

#### 参数

*   `selector`：一个字符串，包含一个选择器表达式以匹配元素

#### 返回值

新的 jQuery 对象。

#### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.find` 方法允许我们在 DOM 树中搜索这些元素的后代，并从匹配的元素构造一个新的 jQuery 对象。`.find` 和 `.children` 方法类似，只是后者只沿 DOM 树向下移动一层。

该方法接受与我们可以传递给`$()`函数的类型相同的选择器表达式。将通过测试元素是否匹配此选择器来筛选元素。

考虑一个页面，上面有一个基本的嵌套列表：

# jQuery 遍历方法

## .find()

```js
<ul class="level-1">
  <li class="item-i">I</li>
  <li class="item-ii">II
    <ul class="level-2">
      <li class="item-a">A</li>
      <li class="item-b">B
        <ul class="level-3">
          <li class="item-1">1</li>
          <li class="item-2">2</li>
          <li class="item-3">3</li>
        </ul>
      </li>
      <li class="item-c">C</li>
    </ul>
  </li>
  <li class="item-iii">III</li>
</ul>
```

如果我们从项目 II 开始，我们可以在其中找到列表项目：

```js
$('li.item-ii').find('li')
```

此调用的结果是 jQuery 对象包装项`A, B, 1, 2, 3`和`C`。即使项目`II`与选择器表达式匹配，也不包括在结果中；只有后代才被视为匹配的候选对象。

如 jQuery 工厂函数中部分所述，选择器上下文是通过`.find`方法实现的；因此，`$('li.item-ii').find('li')`相当于`$('li', 'li.item-ii')`。

### 注

与其他树遍历方法不同，调用`.find()`时需要选择器表达式。如果我们需要检索所有的子元素，我们可以传入选择器来完成这项工作。

## .children()

| 获取匹配元素集中每个元素的子元素（可选地由选择器筛选）。 |
| :--- |
| `.children([selector])` |

### 参数

*   选择器（可选）：包含选择器表达式的字符串，用于匹配元素

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.children`方法允许我们在 DOM 树中搜索这些元素的直接子元素，并从匹配的元素构造一个新的 jQuery 对象。`.find`和`.children`方法类似，只是后者只沿 DOM 树向下移动一层。

该方法选择性地接受与我们可以传递给`$()`函数的类型相同的选择器表达式。如果提供了选择器，将通过测试元素是否与选择器匹配来过滤元素。

考虑一个页面，上面有一个基本的嵌套列表：

```js
<ul class="level-1">
  <li class="item-i">I</li>
  <li class="item-ii">II
    <ul class="level-2">
      <li class="item-a">A</li>
      <li class="item-b">B
        <ul class="level-3">
          <li class="item-1">1</li>
          <li class="item-2">2</li>
          <li class="item-3">3</li>
        </ul>
      </li>
      <li class="item-c">C</li>
    </ul>
  </li>
  <li class="item-iii">III</li>
</ul>
```

如果我们从二级列表开始，我们可以找到它的子项：

```js
$('ul.level-2').children()
```

此调用的结果是 jQuery 对象包装项`A, B`和`C`。因为我们不提供选择器表达式，所以所有子对象都是对象的一部分。如果我们提供了一个，则只包括这三个项目中的匹配项。

## .parents()

| 获取当前匹配元素集中每个元素的祖先（可选地由选择器筛选）。 |
| :--- |
| `.parents([selector])` |

### 参数

*   选择器（可选）：包含选择器表达式的字符串，用于匹配元素

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.parents`方法允许我们在 DOM 树中搜索这些元素的祖先，并从匹配的元素构造一个新的 jQuery 对象。`.parents()`和`.parent()`方法类似，只是后者只在 DOM 树上移动一个级别。

该方法选择性地接受与我们可以传递给`$()`函数的类型相同的选择器表达式。如果提供了选择器，将通过测试元素是否与选择器匹配来过滤元素。

考虑一个页面，上面有一个基本的嵌套列表：

```js
<ul class="level-1">
  <li class="item-i">I</li>
  <li class="item-ii">II
    <ul class="level-2">
      <li class="item-a">A</li>
      <li class="item-b">B
        <ul class="level-3">
          <li class="item-1">1</li>
          <li class="item-2">2</li>
          <li class="item-3">3</li>
        </ul>
      </li>
      <li class="item-c">C</li>
    </ul>
  </li>
  <li class="item-iii">III</li>
</ul>
```

如果我们从`A`项开始，我们可以找到它的祖先：

```js
$('li.item-a').parents()
```

这个调用的结果是一个 jQuery 对象，它包装了`level-2`列表、`item ii`和`level-1`列表（在 DOM 树上一直到`<html>`元素）。因为我们不提供选择器表达式，所以所有祖先都是对象的一部分。如果我们提供了一个，那么只会包括其中匹配的项目。

## .parent()

| 获取当前匹配元素集中每个元素的父元素（可选地由选择器筛选）。 |
| :--- |
| `.parent([selector])` |

### 参数

*   选择器（可选）：包含与元素匹配的选择器表达式的字符串。

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.parent`方法允许我们在 DOM 树中搜索这些元素的父元素，并从匹配的元素构造一个新的 jQuery 对象。`.parents`和`.parent`方法类似，只是后者只在 DOM 树上移动一个级别。

该方法选择性地接受与我们可以传递给`$()`函数的类型相同的选择器表达式。如果提供了选择器，将通过测试元素是否与选择器匹配来过滤元素。

考虑一个页面，上面有一个基本的嵌套列表：

```js
<ul class="level-1">
  <li class="item-i">I</li>
  <li class="item-ii">II
    <ul class="level-2">
      <li class="item-a">A</li>
      <li class="item-b">B
        <ul class="level-3">
          <li class="item-1">1</li>
          <li class="item-2">2</li>
          <li class="item-3">3</li>
        </ul>
      </li>
      <li class="item-c">C</li>
    </ul>
  </li>
  <li class="item-iii">III</li>
</ul>
```

如果我们从`A`项开始，我们可以找到它的父项：

```js
$('li.item-a').parent()
```

这个调用的结果是一个 jQuery 对象，它包装了`level-2`列表。因为我们不提供选择器表达式，所以父元素明确地包含在对象中。如果我们提供了一个元素，那么在包含该元素之前，将对其进行匹配测试。

## .siblings()

| 获取匹配元素集中每个元素的同级，可选地由选择器筛选。 |
| :--- |
| `.siblings([selector])` |

### 参数

*   选择器（可选）：包含选择器表达式的字符串，用于匹配元素

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.siblings` 方法允许我们搜索 DOM 树中这些元素的同级，并从匹配的元素构造一个新的 jQuery 对象。

该方法选择性地接受与我们可以传递给 `$()` 函数的类型相同的选择器表达式。如果提供了选择器，将通过测试元素是否与选择器匹配来过滤元素。

考虑一个页面，上面有一个简单的列表：

```js
<ul>
   <li>list item 1</li>
   <li>list item 2</li>
   <li class="third-item">list item 3</li>
   <li>list item 4</li>
   <li>list item 5</li>
</ul>
```

如果我们从第三项开始，我们可以找到它的兄弟：

```js
$('li.third-item').siblings()
```

此调用的结果是 jQuery 对象包装项 `1, 2, 4` 和 `5`。因为我们不提供选择器表达式，所以所有同级都是对象的一部分。如果我们提供了一个，则只包括这四个项目中的匹配项。

原始元素不包括在兄弟元素中，当我们希望在 DOM 树的特定级别上查找所有元素时，记住这一点很重要。

## .prev()

获取匹配元素集中每个元素的前一个同级，可选地由选择器筛选。

```js
.prev([selector])
```

### 参数

*   选择器（可选）：包含与元素匹配的选择器表达式的字符串

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.prev` 方法允许我们在 DOM 树中搜索这些元素的前辈，并从匹配的元素构造一个新的 jQuery 对象。

该方法选择性地接受与我们可以传递给 `$()` 函数的类型相同的选择器表达式。如果提供了选择器，将通过测试元素是否与选择器匹配来过滤元素。

考虑一个页面，上面有一个简单的列表：

```js
<ul>
   <li>list item 1</li>
   <li>list item 2</li>
   <li class="third-item">list item 3</li>
   <li>list item 4</li>
   <li>list item 5</li>
</ul>
```

如果我们从第三项开始，我们可以找到它前面的元素：

```js
$('li.third-item').prev()
```

此调用的结果是 jQuery 对象包装 `item 2`。因为我们不提供选择器表达式，所以前面的元素明确地包含在对象中。如果我们提供了一个元素，那么在包含该元素之前，将对其进行匹配测试。

## .next()

获取匹配元素集中每个元素的紧随其后的同级，可选地由选择器筛选。

```js
.next([selector])
```

### 参数

*   选择器（可选）：包含与元素匹配的选择器表达式的字符串

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.next` 方法允许我们在 DOM 树中搜索这些元素的后续元素，并从匹配的元素构造一个新的 jQuery 对象。

该方法选择性地接受与我们可以传递给 `$()` 函数的类型相同的选择器表达式。如果提供了选择器，将通过测试元素是否与选择器匹配来过滤元素。

考虑一个页面，上面有一个简单的列表：

```js
<ul>
   <li>list item 1</li>
   <li>list item 2</li>
   <li class="third-item">list item 3</li>
   <li>list item 4</li>
   <li>list item 5</li>
</ul>
```

如果我们从第三项开始，我们可以找到紧随其后的元素：

```js
$('li.third-item').next()
```

此调用的结果是 jQuery 对象包装 `item 4`。由于我们不提供选择器表达式，下面的元素明确地包含在对象中。如果我们提供了一个元素，那么在包含该元素之前，将对其进行匹配测试。

# 各种遍历方法

这些方法提供了其他机制来操作 jQuery 对象中匹配的 DOM 元素集。

## .add()

将元素添加到匹配的元素集中。

```js
.add(selector)
.add(elements)
.add(html)
```

### 参数（第一版）

*   选择器：包含选择器表达式的字符串，用于匹配其他元素

### 参数（第二版）

*   元素：要添加到匹配元素集中的一个或多个元素

### 参数（第三版）

*   html：添加到匹配元素集中的 html 片段

### 返回值

新的 jQuery 对象。

### 说明

给定一个表示一组 DOM 元素的 jQuery 对象，`.add` 方法通过这些元素和传递给该方法的元素的并集来构造一个新的 jQuery 对象。`.add` 的参数几乎可以是 `$()` 接受的任何东西，包括 jQuery 选择器表达式、对 DOM 元素的引用或 HTML 片段。

考虑一个带有简单列表的页面和一个下面的段落：

```js
<ul>
  <li>list item 1</li>
  <li>list item 2</li>
  <li>list item 3</li>
</ul>
<p>a paragraph</p>
```

我们可以使用选择器或对 DOM 元素本身的引用作为 `.add` 方法的参数来选择列表项和段落：

```js
$('li').add('p') or
$('li').add(document.getElementsByTagName('p')[0])
```

此调用的结果是一个包含所有四个元素的 jQuery 对象。

使用 HTML 片段作为 `.add` 方法的参数（如第三个版本），我们可以动态创建其他元素，并将这些元素添加到匹配的元素集中。比如说，我们想在列表项、段落和新创建的段落中添加一个类 `foo`：

```js
$('li').add('p').add('<p id="new">new paragraph</p>').addClass('foo')
```

尽管已经创建了新段落并添加了 `foo` 类，但它仍然没有出现在页面上。要将其放置在页面上，我们可以向链添加一种插入方法。

有关插入方法的更多信息，请参考[第 4 章](04.html "Chapter 4. DOM Manipulation Methods")。

## .is()

根据选择器检查当前匹配的元素集，如果这些元素中至少有一个与选择器匹配，则返回 `true`。

```js
.is(selector)
```

### 参数

*   选择器：一个字符串，包含一个选择器表达式以匹配元素

### 返回值

指示元素是否与选择器匹配的布尔值。

### 说明

与本章中的其他方法不同，`.is()` 不创建新的 jQuery 对象。相反，它允许我们测试 jQuery 对象的内容，而无需修改。这在回调（如事件处理程序）中通常很有用。

假设我们有一个列表，其中两个项目包含一个子元素：

```js
<ul>
  <li>list <strong>item 1</strong></li>
  <li><span>list item 2</span></li>
  <li>list item 3</li>
</ul>
```

我们可以将 click 处理程序附加到 `<ul>` 元素，然后将代码限制为仅在单击列表项本身而不是其子项时触发：

```js
$('ul').click(function(event) {
  if ($(event.target).is('li') ) {
    $(event.target).remove();
  }
});
```

现在，当用户单击第一项中的单词 `list` 或第三项中的任意位置时，单击的列表项将从文档中删除。但是，当用户点击第一个项目中的 `item 1` 或第二个项目中的任何地方时，都不会发生任何事情，因为这些事件的目标分别是 `<strong>` 和 `<span>`。

## .end()

结束当前链中最近的筛选操作，并将匹配元素集返回到其先前的状态。

```js
.end()
```

### 参数

没有一个

### 返回值

上一个 jQuery 对象。

### 说明

本章中的大多数方法都对 jQuery 对象进行操作，并生成一个新的对象，以匹配不同的 DOM 元素集。发生这种情况时，就好像一组新的元素被推到了对象内部维护的堆栈上。每个连续的过滤方法都会将一个新元素集推送到堆栈上。如果我们需要一个旧的元素集，我们可以使用`.end()`将这些元素集从堆栈中弹出。

假设我们在一个页面上有两个短列表：

```js
<ul class="first">
   <li class="foo">list item 1</li>
   <li>list item 2</li>
   <li class="bar">list item 3</li>
</ul>
<ul class="second">
   <li class="foo">list item 1</li>
   <li>list item 2</li>
   <li class="bar">list item 3</li>
</ul>
```

`.end()`方法主要在利用 jQuery 的链接属性时有用。当不使用链接时，我们通常可以通过变量名调用前面的对象，这样就不需要操纵堆栈。但是，通过`.end()`，我们可以将所有方法调用串在一起：

```js
$('ul.first').find('.foo').addClass('some-class').end() .find('.bar').addClass('another-class');
```

此链仅搜索第一个列表中具有类`foo`的项目，并将类`some-class`添加到这些项目中。然后`.end()`将对象返回到调用`.find()`之前的状态，因此第二个`.find()`在`<ul class="first">`中查找`.bar`，而不仅仅是在该列表的`<li class="foo">`中，并将类`another-class`添加到匹配元素中。结果是第一个列表中的项目`1`和`3`都添加了一个类，而第二个列表中的项目都没有。

一个长的 jQuery 链可以可视化为一个结构化代码块，过滤方法提供嵌套块的开口，而`.end`方法关闭嵌套块：

```js
$('#example-traversing-end ul.first').find('.foo')
  .addClass('some-class')
    .end()
      .find('.bar')
        .addClass('another-class');
.end();
```

最后一个`.end()`是不必要的，因为我们将立即丢弃 jQuery 对象。然而，当代码以这种形式编写时，`.end()`提供了视觉对称性和闭包，使程序（至少在某些开发人员看来）更具可读性。