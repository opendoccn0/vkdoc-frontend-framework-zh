# 3. 使用 jQuery 遍历 DOM

在完成设置并掌握了 jQuery 的一些复杂细节之后，现在能否请你戴上工作手套，准备大干一场？在本章中，我们保证你会通过一些真实的实战动作来大展身手。你要攻克的目标是 DOM（文档对象模型）。正如你在第 2 章（参见图 2-1）中所见，DOM 是一棵 m 叉树。访问任何节点的最佳方式就是遍历节点并定位到所需的元素节点。在本章中，你将观察并学习 jQuery 如何帮助进行 DOM 遍历。学完本章后，你将熟悉以下内容：

*   使用 CSS 选择器选择元素
*   使用 jQuery 选择器
*   jQuery 遍历方法
*   缓存与链式调用方法
*   jQuery 过滤

## 使用 CSS 选择器选择元素

在第 2 章中，我们讨论了选择 CSS 元素最常用的方法。我们还承诺会提供这些方法的详细描述。现在是时候兑现这个承诺了。接下来是一系列演示，说明当面对一个 DOM 时如何选择元素。前提条件是具备基本的 CSS 工作知识，并且已经阅读过第 2 章。

选择器，即进行选择的工具。要理解选择器的工作原理，请尝试理解选择器的书写方式。在最常见的用法中，选择器被写成一个 CSS 规则表达式。我们从示例开始，然后进行解释。首先，根据万维网联盟（[www.w3.org](http://www.w3.org/)）的建议，CSS 中的选择器应为以下类型之一：

*   类型选择器
*   通用选择器
*   属性选择器
*   类选择器
*   ID 选择器
*   伪类选择器

### 类型选择器

类型选择器是一种 CSS 选择器，当给定要搜索的 HTML 节点类型时，它会在 DOM 树中查找并选择该 HTML 元素。因此，你可以通过编写 `input` 来选择所有 HTML `input` 元素，通过编写 `span` 来选择所有 HTML `span` 元素，依此类推。

### 通用选择器

通用选择器是一种 CSS 选择器，用于查找并选择 DOM 树中的所有 HTML 元素。为了明确起见，我们举几个例子。你可以使用星号（`*`）符号来选择所有可用的 HTML 元素。例如，你可以使用 `*` 选择器选择 `body` 标签内的所有 HTML 元素。

```
body *
```

类似地，你可以使用 `*` 选择器选择 HTML 表单元素内的所有元素。

```
form *
```

关于通用选择器，一个重要且相当有趣的方面是，在某些条件下，选择器是隐含的，即使不编写它也能实现功能。例如，如果你想选择 HTML 表单元素内所有具有 CSS 类 `test` 的 HTML 输入元素，你可以使用

```
form > *.test
```

或者，为了更具体，你也可以使用以下方式：

```
form > *input.test
```

但使用以下任意一种不带 `*` 选择器的写法也足够了：

```
form > .test
```

```
form > input.test
```

这展示了通用选择器的一个有趣特性。当一个选择器表达式由一系列简单选择器组成时，星号符号（`*`）可以被完全省略。

### 属性选择器

属性选择器用于查找并选择渲染后的网页中由某个属性标识的那些 HTML 元素。一些非常常见的 HTML 属性有 `text`、`rel`、`href`、`title`、`class`、`name` 和 `id`。因此，你可以指定一些 HTML 属性来选择所需的元素。通过演示可以更清楚地了解这类选择器。

你可以使用选择器表达式选择表单元素内的所有文本框

```
input[type="text"]
```

类似地，你可以选择具有 `title` 属性的某个 span。因此，如果 HTML 如下

```
<span title="Ankur-plays-football">Ankur 正在踢足球</span>
```

你可以使用以下选择器表达式选择所有设置了 `title` 属性的此类 span：

```
span[title]
```

作为一个更复杂的用法，你可以匹配 HTML 元素属性中存在的值列表。你可以基于精确匹配、包含匹配或包含单词匹配来选择元素。例如，要基于精确匹配选择元素，可以这样做：

```
img[alt="test"]
```

这将选择 DOM 树中所有 `alt` 属性精确为 "test" 的图像（`img`）元素。这只是另一个例子，因为我们之前已经通过选择类型为 `text` 的 `input` 元素演示了此概念。

如果你想了解更多关于包含匹配的信息，可以通过编写如下选择器表达式来实现：

```
img[alt~="test"]
```

使用此选择器，你将能够选择 DOM 树中那些包含完整单词 "test" 的图像元素。因此，上面编写的选择器将选择那些 `alt` 属性类似于 "Ankur is writing a test" 或 "A human is tested at all times during his/her lifetime." 的图像。

然后是包含单词选择器。使用这种类型的选择器，你可以选择其中出现单词 test 的 HTML 元素，即使它是另一个单词（如 contest）的一部分。举例说明会更清楚。

```
img[alt*="test"]
```

这将选择所有出现字母 test 的图像元素。因此，选择结果将包括 `alt` 属性类似于 "Testing is quite important in Software Engineering"、"People contesting elections have to pay a security deposit" 等的图像元素。

### 类选择器

类选择器可用于从 DOM 树中选择具有指定 CSS 类的 HTML 元素。这在日常开发活动中也相当常用，我们在前面的章节中也提到过。作为详细说明，类选择器的工作方式如下：

对于第一个示例，我们使用以下 HTML：

```
<div class="mukesh">超级设计师</div>
<div class="ankur">策划者</div>
<div class="mukund">老板</div>
```

因此，要选择类 `ankur`，你需要执行类似这样的操作

```
.ankur
```

或者甚至这样

```
div.ankur
```

现在，让我们探讨多个类的使用。如果你为某些 HTML 元素分配了多个 CSS 类，你也可以使用类选择器来选择它们。

从以下 HTML 开始，

```
<div class="mukesh ankur mukund">网络极客</div>
```

你可以使用以下任意选择器选择这两个类：

```
.mukesh.ankur
```

```
.mukund.ankur
```

```
.ankur.mukesh
```

```
.mukund.mukesh.ankur
```

这里，值得注意的是，简单的类选择器同样有效。因此，你可以使用以下选择器之一来选择同一个 div 元素：

```
.mukesh
```

```
.mukund
```

```
.ankur
```

所以，本质上，类选择器尝试在 DOM 树中查找至少包含选择器中提到的类值的 HTML 元素。

### ID 选择器

ID 选择器用于从 DOM 树中选择其 ID 属性与给定值匹配的 HTML 元素。这个选择器在前面的章节中已经提到过，并且将在本书中继续提及，因为这是一个非常常见且有用的工具。让我们快速演示如何使用这个选择器。

使用以下 HTML

```
<div id="apress">Apress 出版社的实用 jQuery</div>
```

你可以使用以下选择器之一来选择这个 div：

```
#apress
```

```
div#apress
```

如果附带了 CSS 类，你仍然可以使用 ID 选择器来选择所需的 HTML 元素。你可以通过编写选择器表达式来实现，如以下 HTML 所示：

```
<div id="apress" class="Practical-series">由 Mukund Chaudhary 和 Ankur Kumar 编写的实用 jQuery</div>
```

你可以使用以下任意选择器：

```
.Practical-series#apress
```

```
div.Practical-series#apress
```

### 伪类选择器

接下来，我们有伪类选择器，它用于从 DOM 树中选择那些附带了伪类名称的 HTML 元素。伪类是一个关键字，它附加到其他选择器之后，表示该元素将在某种特殊条件下被选择器选中。我们遵循的惯例是在伪类前面加上一个冒号（`:`）。常用的伪类包括 `:hover`、`:visited`、`:first-child`、`:nth-child` 和 `:link`。演示伪类选择器会使情况更加清晰。

对于以下 HTML，

```
<a href="www.apressmedia.com">Apress 官方网站</a>
```

当鼠标悬停在此链接节点上时，选择该链接的选择器是

```
a:hover
```

类似地，你可以通过使用 `:first-child` 选择器来选择特定节点类型的所有第一个子元素。使用以下 HTML 的情况下，操作如下：

```
<div>
    <span>这是为了测试 :first-child</span>
    <span><a href="www.apress.com">查看关于 Apress 出版社的更多详情</a></span>
</div>
```

因此，`span :first-child` 将只选择第一个 `span` 元素，而不选择第二个元素。

## 基于关系的选择器

CSS 中的选择器使用一些特殊符号来表示特定的层级关系。正如你使用伪类 `:first-child` 选择了第一个类型为 `span` 的子元素一样，有许多符号可以帮助你从 DOM 树中选取 HTML 元素。其中一些已经在第 2 章中提及。为了清晰和进一步阐述，我们将讨论其他符号。

*   `>` 符号
*   `+` 符号
*   `∼` 符号

`>` 符号用于选取某个 HTML 元素节点的直接子代。下面的演示将使其更加清晰。

对于这段 HTML：

```html
<div class="apress">
    <p>
    <span>A new author waits to be added to apress.</span>
    <form action="http://www.apress.com/authors/add" method="post">
    <input type="text" name="new-author" />
    <input type="submit" value="submit" />
    </form>
        <ul>
            <li>Have you done your homework?</li>
        </ul>
    </p>
    <div>
    <p>This is to demonstrate the symbolic selectors present</p>
    </div>
</div>
```

下面的选择器将只选取作为该 `div` 直接子元素的 `p` 元素：

```css
div.apress > p
```

**注意：** 如果你想亲自尝试，可以访问 [`http://jsfiddle.net/ankur6971/6ne8zp9u/17`](http://jsfiddle.net/ankur6971/6ne8zp9u/17) 上的在线示例。你可以查看或进行实验。

`+` 符号也称为相邻选择器，因为它选取的是与选择器所指定的目标 HTML 元素相邻的元素。换句话说，此选择器会选取所有与选择器指定的元素处于同一层级且相邻的元素。考虑到这个棘手的选择器可能难以理解，我们来演示一下如何掌握它。在 [`http://jsfiddle.net/ankur6971/6v4bz5u2/1/`](http://jsfiddle.net/ankur6971/6v4bz5u2/1/) 上有一个在线示例，包含了与前一个例子相同的 HTML，但使用了不同的选择器：

```css
p + div
```

被选取的元素将是所有与 `p` 元素处于同一层级的 `div` 元素。

接下来是 `∼` 符号，它选取同一层级的元素，与 `+` 符号类似，但区别在于，它选取的元素不需要是相邻的；它们可以处于任意位置。为了演示，我们来看一个使用以下 HTML 的场景：

```html
<div class="apress">
    <p>
        <span>A new author waits to be added to apress.</span>
    </p>
    <form action="http://www.apress.com/authors/add" method="post">
        <input type="text" name="new-author" />
        <input type="submit" value="submit" />
    </form>
    <ul>
        <li>Have you done your homework?</li>
    </ul>
    <span>Can this prevent the ∼ to work?</span>
    <div>
        <p>This is to demonstrate the symbolic selectors present</p>
    </div>
</div>
```

一个演示其用法的选择器可以是：

```css
p ∼ div
```

**注意：** 此演示也有一个在线示例，可访问 [`http://jsfiddle.net/ankur6971/1u10gw02/`](http://jsfiddle.net/ankur6971/1u10gw02/)。你可以查看并进行实验。

现在你可能在想，为什么我们花了这么多篇幅来演示和解释如何使用 CSS 选择器选取元素。原因很简单：jQuery 选择器函数可以使用 CSS 选择器表达式从 DOM 树中选取 HTML 元素。这一点在前面的章节中也曾提及，但我们将在下一节中更详细地描述。

## 使用 jQuery 选择器

无论是 CSS 还是 jQuery，选择器都是相同的。并非选择器被设计成那样，而是 jQuery 被设计成那样。正如我们在第 1 章中讨论的，jQuery 发展背后的灵感来源于 cssQuery。我们现在将扩展讨论并提供详细演示，以帮助你理解如何使用 jQuery 选择器。

首先，让我们回顾一下，jQuery 中的选择器并非特殊构造。任何像 `$('.class')` 这样的写法都成为一个选择器。为了演示和全面理解，我们将尽可能使用与 CSS 选择器相同的示例和案例，并同时引入其他一些例子，以便使这个主题更加清晰。

### 类型选择器

jQuery 中的类型选择器使用起来非常简单。你只需了解基本选择器，并将要选取的元素类型以单引号或双引号字符串的形式传入即可：`$('input')`、`$('span')` 等等。

### 通用选择器

jQuery 中的通用选择器使用方式与 CSS 类似。你需要将通用选择器表达式作为字符串传递给 jQuery 选择器函数。如下所示：

```javascript
$('body *')
$('form *')
$('form > *.test')
```

### 属性选择器

属性选择器的使用方式与 CSS 类似。你需要将选择器表达式传递给 jQuery 选择器，就像使用其他选择器一样。例如，我们执行以下操作：

```javascript
$('input[type="text"]')
```

来选取所有 `type` 属性值为 `"text"` 的 `input` 元素。简而言之，我们选取了网页中存在的所有文本框。

另一个演示是，你可以使用以下选择器选取 DOM 树中所有具有 `title` 属性的 `span` 元素：

```javascript
$('span[title]')
```

类似地，jQuery 允许你使用以下选择器选取所有 `alt` 属性为文本 `"test"` 的图片元素：

```javascript
$('img[alt="test"]')
```

jQuery 还允许你使用以下选择器选取所有在 `title` 属性中包含确切单词 `test`（作为独立单词）的图片元素：

```javascript
$('img[alt~="test"]')
```

同样，你可以使用以下 jQuery 选择器选取 DOM 树中所有 `alt` 属性任何位置包含单词 `test`（甚至作为其他单词的一部分）的图片元素：

```javascript
$('img[alt*="test"]')
```

### 类选择器

jQuery 中的类选择器使用方式与类型选择器非常相似，它选取与选择器中指定的 CSS 类属性相匹配的元素。示例如下：

```javascript
$('.apress')
```

其中 `apress` 是附加到目标 HTML 元素的某个 CSS 类的名称。

### ID 选择器

类似地，使用 ID 选择器，你可以根据附加到目标元素的 ID 属性，从 DOM 树中选取某个 HTML 元素。示例如下：

```javascript
$('#ankur-pen-color')
```

其中 `ankur-pen-color` 是附加到目标 HTML 元素（例如 `<div id="ankur-pen-color">笔的颜色并不能决定其内容</div>`）的 ID 属性。

### 伪类选择器

接下来是 jQuery 选择器，用于选取附加了某些伪类的 HTML 元素。你可以使用如下选择器：

```javascript
$('span:first-child')
```

这将会在我们之前讨论伪类选择器时提供的 HTML 中选取 `span` 元素的第一个子元素。鼓励你在我们提供的 HTML 上尝试更多示例，因为最好的学习来自于亲自实践。

### 其他 jQuery 选择器

在此，我们想继续讨论，说明 jQuery 选择器并非完全依赖于 CSS 选择器。有许多方法可以帮你更进一步。使用 CSS 完成这些额外工作可能很困难，或者至少是冗长且费力的。我们将介绍一些常用方法，并通过类比 CSS 的方式逐一解释，以便你能够在看似“敌对”的环境中建立起 jQuery 和 CSS 之间的联系！

我们来了解 `:eq()` 选择器。该选择器的工作原理是将子元素视为从 0 开始的索引，无论你传递什么索引值给它，它都会尝试从 DOM 树中为你选择对应的特定元素。作为演示，我们沿用上一节 fiddles 中展示的相同 HTML。因此，如果你想选择 class 值为 `apress` 的 `div` 内部的第 0 个子元素，你需要使用

`$('div.apress:eq(0)')`

接下来，我们有 `:gt()` 选择器，它的工作方式与 `:eq()` 类似，区别在于该选择器会选择索引大于所传递值的 HTML 元素。因此，在同一个例子中，如果你想选择所有索引大于 0 的 `p` 元素（因为此方法采用零基索引），你需要按如下方式使用 `:gt()` 选择器：

`$('p:gt(0)').css('background', 'powderblue');`

既然有大于选择器，那必然也存在小于选择器。所以，jQuery 提供了 `:lt()`，它的功能正如你所预期的那样。它会选择索引小于你所指定索引的元素。那么，再次考虑同一个例子，以下是该选择器的演示：

`$('p:lt(1)')`

它的任务是选择所有索引小于 1 的段落元素。根据我们在本章各主题中一直使用的 HTML 示例，选择结果将简单到只选中一个段落元素。

此外还有 `:has()` 选择器，它检查某个 HTML 元素在 DOM 树中是否包含另一个 HTML 元素作为其子元素（不一定是直接子元素）。因此，引用上一节相同的 HTML 示例，如果你必须选择包含 `span` 元素的 `p` 元素，以下代码可能是你的答案：

`$('p:has(span)')`

除了前面提到的这些可供 Web 开发社区使用的选择器之外，jQuery 中还有其他一些看似伪类类型的选择器，但不在我们的讨论范围之内。如果你想了解它们的信息（我们始终建议不断学习），可以访问 jQuery 官方 API 文档网站 [`http://api.jquery.com/category/selectors/`](http://api.jquery.com/category/selectors/)，查找诸如 `:animated` 和 `input[name!='newsletter']` 这类选择器的信息。

**注意**：需要意识到，jQuery 提供的选择器无法利用原生 DOM 实现的优势。究其原因，CSS 选择器已在浏览器的 DOM 表示中实现，因此 CSS 选择器能直接从浏览器获得支持，执行速度也快得多。而 jQuery 特有的选择器无法享受这种“自由”。因此，始终建议你尽量避免使用这类选择器。始终选择具有原生支持的元素。

## 使用 jQuery 遍历方法进行 DOM 遍历

作为我们引导你走向正确道路的职责延续，现在我们为你阐明如何运用至今所学（本章内容）并将其应用到实际场景中。由于你已经初步了解了什么是选择器以及如何使用它们，接下来你将学习如何使用 jQuery 遍历 DOM。在当前的上下文中，“遍历”一词并无拼写错误，因为我们之前提到过，DOM 是一个多叉树，因此要以编程方式访问某个节点，你必须实际穿过正确的层级结构。这种现象被称为树遍历，是 Web 开发人员日常工作中的关键部分。

### 序幕拉开

在我们真正开始遍历 DOM 树之前，先以一个示例 DOM 树为例。为简单起见，我们将使用之前演示某些选择器时用到的同一个 HTML 示例。

```html
<div class="apress">
    <p>
        <span>A new author waits to be added to apress.</span>
    </p>
    <form action="http://www.apress.com/authors/add" method="post">
        <input type="text" name="new-author" />
        <input type="submit" value="submit" />
    </form>
    <ul>
        <li>Have you done your homework?</li>
    </ul>
    </p>
    <span>Can this prevent the ∼ to work?</span>
    <div>
        <p>This is to demonstrate the symbolic selectors present</p>
    </div>
</div>
```

采用这段 HTML 代码片段是为了让你熟悉树遍历中常用的一些行话。我们来尝试对层级关系做几点说明。（请注意，行话已用*斜体*强调。）在当前场景中，class 属性为 `apress` 的 `div` 是所有其他 HTML 元素的父元素。这个 `div` 也可称为示例中所有其他 HTML 元素的祖先元素。该 `div` 的直接子元素是 `p`、`span` 和另一个 `div` 元素。这三个元素彼此是兄弟元素的关系。除 class 值为 `apress` 的 `div` 之外的所有元素，都是该 `div` 的后代元素。

这些陈述被组织成一个段落，这将让你清晰地了解树元素之间是如何相互关联的。现在，你可以轻松地想象到，既然它们存在关联，就需要某种机制来利用这种关系并访问到适当的节点。有人可能会自然而然地提出一个问题：既然我们已经有了选择器，为什么还需要担心遍历？这个问题的答案是，使用选择器，我们可以访问 DOM 中的正确节点。所以，你可以认为选择器和遍历是相辅相成的。换句话说，选择器是 DOM 遍历的补充。为了更好地理解 DOM 结构和层级关系，请参见图 3-1。

![A978-1-4842-0787-1_3_Fig1_HTML.gif](img/A978-1-4842-0787-1_3_Fig1_HTML.gif)

**图 3-1.** DOM 结构与层级

### 用于 DOM 遍历的 jQuery 方法

所以，jQuery 提供了许多方法帮助你进行 DOM 遍历。一些常用的方法包括：

- `parent()`

- `parents()`

- `parentsUntil()`

- `closest()`

- `children()`

- `find()`

- `prev()`

- `next()`

- `siblings()`

我们将在以下章节中对这些方法进行解释和演示。

### `parent()` 方法

jQuery 提供的 `parent()` 方法用于查找目标元素的父元素。让我们考虑与上一节相同的 HTML 示例。因此，如果你想查找示例中 `p` 的父元素，jQuery 代码如下：

`$('p').parent()`

但是，正如你在 HTML 代码中所观察到的，`p` 出现了多次，并且每个 `p` 都有不同的父元素。值得注意的是，在当前场景下，`$().parent()` 会返回多个对象，因此，你尝试应用于此选定元素的任何操作都将应用于所有出现的位置。所以，如果你希望为选中的元素添加 1px 的边框，则会得到不均匀的边框；某些区域会出现粗边框。此现象如图 3-2 所示。

![A978-1-4842-0787-1_3_Fig2_HTML.jpg](img/A978-1-4842-0787-1_3_Fig2_HTML.jpg)

图 3-2. 直接父元素与不均匀的边框

在这种情况下，`p` 元素的直接父元素恰好是类属性为 `apress` 的祖先 `div`。因此，样式也会应用于这个 `div`。

但别担心，你仍然可以选择这两个结果之一。`parent()` 方法（可选地）接受一个参数，该参数可以是字符串类型，并且必须是一个有效的选择器。因此，如果你想确定具有类 `apress` 的元素，可以使用以下 jQuery 代码片段：

`$('p').parent('.apress')`

例如，如果你希望为目标元素应用一些样式，例如宽度为 1px、颜色为红色的实线边框，你可以这样写：

`$('p').parent('.apress').css('border', '1px solid red')`

图 3-3 显示了上述代码的结果。

![A978-1-4842-0787-1_3_Fig3_HTML.jpg](img/A978-1-4842-0787-1_3_Fig3_HTML.jpg)

图 3-3. `$('p').parent('.apress').css('border', '1px solid red')` 的结果

### `parents()` 方法

此方法执行与 `parent()` 方法类似的操作，不同之处在于 `parents()` 会向上遍历 DOM 树至可用高度，并匹配 DOM 树中所有可用的目标元素。在使用 `parents()` 方法时，需要考虑以下几点：

*   由于树遍历是从下到上进行的（我们正在搜索父元素），因此返回的对象包含按从最近匹配项开始的顺序排列的匹配元素。

*   当同一个 DOM 元素重复出现时，重复元素会从对象中移除。

使用 `parents()` 方法选择输入元素的父元素的方法如下：

`$().parents()`

# jQuery DOM 遍历方法详解

因此，在同一个示例中，`parents()` 方法可用于为输入元素的所有父元素添加 1px 的红色实线边框，如下所示：

```javascript
$('input').parents().css('border', '1px solid red')
```

图 3-4 显示了应用于父元素的边框。

![A978-1-4842-0787-1_3_Fig4_HTML.jpg](img/A978-1-4842-0787-1_3_Fig4_HTML.jpg)

图 3-4. `parents()` 选择器的结果

作为简要说明和验证，你可以看到名为 `form`、`div`、`body` 和 `html` 的输入元素的所有父元素都获得了你通过 jQuery 方法调用应用的样式，因为它们是输入元素的父元素。

提示

如果你想进行一些试验来找出 `parent()` 和 `parents()` 之间的区别，可以尝试查找 `html` 元素的父元素。这样做时，你将观察到两个完全不同且独特的结果。因此，如果你编写：

```javascript
$('html').parent()
```

你将获得文档对象（我们在第 1 章中介绍过）。当你使用 `parents()` 方法尝试相同操作时：

```javascript
$('html').parents()
```

你将得到一个空对象。这与你迄今为止在本书中遇到的理论一致：jQuery 将尝试向上移动到根元素以找到类型为元素节点的匹配元素。由于文档（它是 `html` 元素的父元素）不是元素类型，因此返回的集合为空。这很明显，因为 `html` 元素本身没有父元素。

你可以通过传入要停止的选择器表达式作为参数来限制 `parents()` 方法返回的结果。因此，如果你希望为输入元素的匹配父元素（`form`）添加 1px 红色实线边框的样式，可以编写以下代码：

```javascript
$('input').parents("form").css('border', '1px solid red');
```

### `parentsUntil()` 方法

`parentsUntil()` 方法的行为与 `parents()` 方法类似，不同之处在于它会防止搜索向上遍历 DOM 树超过某个目标节点元素。简单来说，当你使用 jQuery `parentsUntil()` 方法时，它会持续向上遍历 DOM 树，直到找到你指定的元素。一个值得注意的有趣事实是，遍历会在匹配之前立即停止。因此，在我们的 HTML 示例中，如果你希望将宽度为 1px 的红色实线边框样式应用于类为 `apress` 的 `div`，你需要执行以下操作：

```javascript
$('input').parentsUntil("body").css('border', '1px solid red')
```

该代码将按预期工作，因为类为 `apress` 的 `div` 的直接父元素就是 `body` 本身。输出结果如图 3-5 所示。

![A978-1-4842-0787-1_3_Fig5_HTML.jpg](img/A978-1-4842-0787-1_3_Fig5_HTML.jpg)

图 3-5. `parentsUntil` 方法的输出

### `closest()` 方法

jQuery 中还有另一种方法，它可以执行遍历 DOM 的任务，从自身开始，一直向上遍历 DOM，直到找到匹配项。这就是 `closest()` 方法。它包含了搜索的两个端点：自身和匹配的元素。匹配的元素（如果有）会以包含匹配元素的对象形式返回，并且这些元素的顺序与它们在 DOM 中出现的实际顺序一致。

你可以轻松地使用 `closest()` 方法来查找并设置最靠近 `p` 元素内 `span` 元素的 `div` 元素的样式。为此，你可以编写以下 jQuery 代码：

```javascript
$('span').closest('div').css('border', '1px solid red');
```

这将以两种方式对最近的 `div` 设置样式。因为第一个 `span` 位于一个直接包含在 `div` 内的 `p` 元素中，所以类名为 `apress` 的 `div` 会被设置样式。另外，第二个 `span` 直接位于 `div` 内，因此，最近的 `div` 恰好就是其直接的父元素，所以样式会再次被应用。虽然这不是推荐的做法，因为这种方法无法保证在其他所有场景下都能正确设置样式，但此处仅为演示目的而进行。样式设置的结果将类似于图 3-6 所示。

![A978-1-4842-0787-1_3_Fig6_HTML.jpg](img/A978-1-4842-0787-1_3_Fig6_HTML.jpg)

图 3-6. `closest()` 方法的结果

使用此方法时，你还有另一个选择。你可以通过将第二个参数指定为某个 jQuery 对象，来限制在特定上下文内进行搜索。简单来说，当你以 jQuery 对象的形式指定某个上下文时，你也就将搜索限制在了该 DOM 上下文范围内。为了消除疑虑和困惑，这里有一个例子。

```javascript
$('span').closest('p', $('div.apress')).css('border', '1px solid red');
```

这段代码的作用是：从 `span` 开始向上遍历 DOM 节点，并尝试找出位于某个类名为 `apress` 的 `div` 内部且最近的 `p` 元素。找到后，代码尝试应用宽度为 1px 的红色实线边框样式。样式设置的结果类似于图 3-7 所示。

![A978-1-4842-0787-1_3_Fig7_HTML.jpg](img/A978-1-4842-0787-1_3_Fig7_HTML.jpg)

图 3-7. 我们使用 `closest()` 方法的示例样式的结果

### `children()` 方法

顾名思义，jQuery 提供的 `children()` 方法会向选择器表达式中指定的元素的子节点进行遍历。`children()` 方法在 DOM 树中准确向下移动一层，以选择直接的子元素。下面的示例展示了这一点。在该示例中，我们尝试选择类属性等于 `apress` 的 `div` 的所有第一级子元素。实现该结果的代码如下：

```javascript
$('div.apress').children().css('border', '1px solid red');
```

该操作的结果如图 3-8 所示。

![A978-1-4842-0787-1_3_Fig8_HTML.jpg](img/A978-1-4842-0787-1_3_Fig8_HTML.jpg)

图 3-8. `children()` 方法的结果

作为 `children()` 方法演示的延续，我们想说明，你可以限制选择范围，只查找选择器表达式中指定的某些元素。因此，当你使用以下 jQuery 代码时，你可以找到特定目标元素（`div.apress`）的选定子元素（`p` 元素）：

```javascript
$('div.apress').children('p').css('border', '1px solid red');
```

可以理解，这会将所需的样式添加到所有作为类名为 `apress` 的 `div` 的第一级或直接子元素的 `p` 元素上。

### `find()` 方法

`find()` 方法，名副其实，用于在 DOM 树中查找元素。关于这个方法的一个有趣事实是，它会向下遍历整个可用深度以匹配元素。至于此方法的使用，你只需记住必须向其传递一个参数。这个单一参数可以是一个选择器表达式，也可以是代表某个 DOM 元素的 jQuery 对象。

为了演示，可以使用以下 jQuery 代码：

```javascript
$('body').find('p').css('border', '1px solid red');
```

该操作的结果如图 3-9 所示。

![A978-1-4842-0787-1_3_Fig9_HTML.jpg](img/A978-1-4842-0787-1_3_Fig9_HTML.jpg)

图 3-9. 带有边框的已查找元素

你还可以将某个 jQuery 对象作为参数传递给 `find()` 方法。这种情况下的用法是：

```javascript
$('body').find($('p')).css('border', '1px solid red');
```

这种用法是专门设计用来产生与前面情况相同的输出的。熟悉此方法将增强你从现在起使用 jQuery 的信心和能力。

### `prev()` 方法

此方法用于查找符合期望条件的紧邻的前一个节点。作为演示，我们为你提供了以下 jQuery 代码：

```javascript
$('ul').prev().css('border', '1px solid red');
```

这段代码将在我们一直用于其他方法的同一个示例中，选择 `ul` 元素的紧邻前一个兄弟元素。可能会让你惊讶的是，还有另一种用法会产生与此相同的结果。这种其他用法涉及将一个选择器作为参数传递给 `prev()` 方法。jQuery 代码如下：

```javascript
$('ul').prev('form').css('border', '1px solid red');
```

### `next()` 方法

## `next()` 方法

jQuery 提供的下一个方法名为 `next()`。恰如其名，它帮助你选择在 DOM 树中紧邻其后且与你指定的某个元素处于同一层级的 HTML 元素。换句话说，`next()` 方法会选择 DOM 树中紧邻的下一个兄弟元素。作为演示，以下是 jQuery 代码：

```
$('div').next().css('border', '1px solid red');
```

相当令人惊讶的是，前面的代码这次选择了 `script` 标签。这也说明了 `next()` 方法可以选择 DOM 树中任何可用的元素。另一个有意义的例子，请参见以下 jQuery 代码：

```
$('p').next().css('border', '1px solid red');
```

因为在我们的示例中，有两个 `p` 元素，并且它们紧邻的下一个元素分别是 `form` 和 `span` 元素，所以前面的代码将为这两个兄弟元素各添加一个 1px 宽的红色边框。最后一个演示的输出如图 3-10 所示。

![A978-1-4842-0787-1_3_Fig10_HTML.jpg](img/A978-1-4842-0787-1_3_Fig10_HTML.jpg)

图 3-10. `next()` 方法的输出

### `siblings()` 方法

如果你仔细观察，会发现 `next()` 和 `prev()` 方法的功能是选择 DOM 树中的兄弟元素。但由于这些方法选择的是紧邻的下一个或上一个兄弟元素，jQuery 提供了另一种方法，名为 `siblings()`，它将选择与你指定的所需元素处于同一层级的所有节点。为了演示这一点，请注意以下 jQuery 代码：

```
$('ul').siblings().css('border', '1px solid red');
```

这将选择并设置我们一直使用的 HTML 示例中 `ul` 元素的所有兄弟元素的样式。

如果你想限制选择范围，可以将某些过滤器作为参数传递给这个 `siblings()` 方法。演示如下面的 jQuery 代码所示：

```
$('ul').siblings('p').css('border', '1px solid red');
```

这将在 DOM 树中选择所有作为 `ul` 元素兄弟元素的 `p` 元素，参照的是我们在本章中一直使用的同一个 HTML 示例（见图 3-11）。

![A978-1-4842-0787-1_3_Fig11_HTML.jpg](img/A978-1-4842-0787-1_3_Fig11_HTML.jpg)

图 3-11. 选择所有作为 `ul` 元素兄弟元素的 `p` 元素