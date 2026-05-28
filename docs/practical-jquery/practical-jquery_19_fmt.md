# 创建一个基础灯箱

所有建筑都是由小型积木搭建而成。同样，复杂的 jQuery 功能也可以通过使用 jQuery 提供的基础动画方法来实现。只有掌握了构成最常用动画方法的具体方法知识后，才能进行这种应用。因此，在讨论了动画方法之后，我们将带您进入这些方法应用的下一个层次，来创建一些有用的东西。我们假设您想创建一个灯箱，就像现在社交网站上常见的那种。

遵循软件工程的（至少部分）原则，在开始编写代码之前，我们将列出示例灯箱所需的功能。

## 功能需求

- 灯箱是一个相册。
- 必须有 n 张照片供浏览。
- 需要一个按钮来启动相册。
- 必须有一个“下一张”按钮来切换到下一张可用图片。
- 必须有一个“上一张”按钮来切换到上一张可用图片。
- 可以有一个“关闭”按钮来关闭相册。
- 照片之间的切换必须平滑。
- 操作不应在显示最后一张照片后结束，而应返回到第一张照片。
- 同样，当用户在查看第一张照片时点击“上一张”按钮，应显示最后一张照片。
- 相册应显示在半透明背景上，以便最大程度地将视线聚焦在照片上。

我们是开发者；我们用代码交流并理解代码。因此，这里是一个基础灯箱功能所需的 HTML 代码，随后会解释内部原理以及我们需要添加哪些 jQuery 代码来让灯箱工作。我们提供以下 HTML：

```html
<div class="overlay absolute">
    <div class="centered margin-100-auto image-width image-height">
        <div class="image-container">
            <div class="controls absolute image-width white-text">
                <div class="close centered-text float-right">X</div>
                <!--此处未编写关闭幻灯片播放的逻辑：我们已将其省略-->
                <div class="margin-top-120">
                    <div class="next float-right">☛</div>
                    <div class="previous float-left">☚</div>
                </div>
            </div>
            <img src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-1.jpg" class="shown" />
            <img src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-2.jpg" class="hidden" />
            <img src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-3.jpg" class="hidden" />
            <img src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-4.jpg" class="hidden" />
            <img src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-5.jpg" class="hidden" />
            <img src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-6.jpg" class="hidden" />
            <img src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-7.jpg" class="hidden" />
        </div>
    </div>
</div>
```

此灯箱示例代码中使用的样式来自以下 CSS 代码：

```css
html, body, .overlay {
    height: 100%;
    width: 100%;
    padding: 0;
    margin: 0;
    font-family: sans-serif;
}
.overlay {
    background-image: url('http://mukundtechie.com/wp-content/uploads/2015/05/dot.png');
}
.centered {
    overflow: hidden;
}
.image-width {
    width: 570px;
}
.image-height {
    height: 270px;
}
.margin-top-120 {
    margin-top:120px;
}
.margin-100-auto {
    margin: 100px auto;
}
.hidden {
    display: none;
}
.shown {
    display: block;
}
.absolute {
    position: absolute;
}
.centered-text {
    text-align: center;
}
.float-right {
    float: right;
}
.white-text {
    color: #fff;
}
.controls {
    z-index: 1;
    cursor: pointer;
    font-size: 30px;
    font-weight: bold;
}
.close {
    background: red;
}
```

## 结构解释

现在，就本例所用的结构而言，我们已尽可能做到简单直接。我们创建了一个覆盖层（一个 `class` 属性为 `overlay` 的 `div`）来覆盖灯箱功能可用的整个区域。在容器内部有一个图片容器（一个 `class` 属性为 `image-container` 的 `div`），它严格确保灯箱出现在屏幕的水平正中央（一个 `class` 属性为 `centered` 的 `div`）。图片容器包含了图片以及“下一张”和“上一张”按钮。我们还添加了一个“关闭”按钮，但省略了其功能，因为它可以根据需要自行设置。我们将所有希望显示在灯箱中的图片都保留下来，并将除一张图片外的所有图片的 `display` 属性设置为隐藏（通过添加 `class` 属性为 `hidden`）。接下来是 jQuery 部分，我们提议的实现灯箱功能的 jQuery 代码如下：

```
var next = $('div.next');
var previous = $('div.previous');

function LightBox() {
    this.imageContainer = $('div.image-container');
}

LightBox.prototype.getElement = function(currentElement, targetParent, type) {
    if (type == 'next') {
        var nextElement = currentElement.next();
        if (!nextElement.attr('src')) {
            return targetParent.first();
        }
    } else {
        var nextElement = currentElement.prev();
        if (!nextElement.attr('src')) {
            return targetParent.last();
        }
    }
    return nextElement;
};

LightBox.prototype.go = function(where) {
    var imageElement = this.imageContainer.children('img');
    var currentElement = imageElement.filter('.shown');
    var nextElement = this.getElement(currentElement, imageElement, where);
    currentElement.fadeOut('slow', function() {
        currentElement.removeClass('shown').addClass('hidden');
        nextElement.fadeIn('slow', function() {
            nextElement.removeClass('hidden').addClass('shown');
        });
    });
};

function goNext() {
    var moveAhead = new LightBox();
    moveAhead.go('next');
}

function goBack() {
    var moveAhead = new LightBox();
    moveAhead.go('back');
}

next.on('click', goNext);
previous.on('click', goBack);
```

灯箱功能从为“下一张”和“上一张”按钮的 `click` 事件分配操作开始。“下一张”按钮在点击时调用 `goNext()` 方法，而“上一张”按钮在点击时调用 `goBack()` 方法。`goBack()` 和 `goNext()` 方法实例化 `LightBox` 类，并分别调用其 `go()` 方法，参数为 `'next'` 和 `'previous'`。`go()` 方法根据传入的参数进行操作，并执行一系列任务，如下文所述。

该序列首先查找 `image-container` 的子元素 `img`，并过滤出具有所示类属性的 `img` 元素。这个过滤后的元素将作为灯箱的当前元素。根据传递给 `go()` 方法的参数，`go` 方法会查找下一个元素（向前移动时）或上一个元素（向后移动时）。这一查找过程通过调用 `LightBox` 类的 `getElement()` 方法来完成。`getElement()` 方法接收当前元素（`currentElement`）、当前灯箱中图片的引用（`targetParent`）以及方向指示器（`type`）。`getElement()` 方法的任务是查找相对于当前元素的下一个或上一个元素。如果找不到下一个或上一个元素，它会分别从图片列表中返回最后一个或第一个元素，如传递给 `getElement()` 方法的第二个参数所指定。接着，`go()` 方法会缓慢淡出当前元素，完成后，将类属性 `shown` 替换为 `hidden`。随后，下一个元素（由 `getElement()` 方法找到）会缓慢淡入，完成后，类属性 `hidden` 被替换为类属性 `shown`。

> **提示**
>
> 示例中演示的灯箱功能，仅为了帮助您理解如何使用 jQuery 动画方法来实现更大的目标。我们鼓励您继续使用我们提供的演示。尝试做一些更改，制作一个适合您需求的灯箱。该 fiddle 位于 [`http://jsfiddle.net/ankur6971/uuzdtz84/`](http://jsfiddle.net/ankur6971/uuzdtz84/)。熟能生巧。

### 控制动画行为

可以确定的是，在您阅读了前面的演示和讲解后，您已经掌握了如何使用动画方法的实操知识。若要控制动画的工作方式，您必须深入了解动画在 jQuery 中的实现方式。在了解了 `animate()` 方法的实现方式后，我们将进一步介绍动画算法的实现方式。这将带给您额外的优势，使您能够在不修改已完成代码的情况下，理解如何控制动画行为。

### 平滑您的动画

在 jQuery 框架中，有一个特殊的算法，即补间算法，它为所有漂亮而有效的动画效果提供动力。详尽地描述补间算法几乎需要另一本书的篇幅，但就目前的讨论而言，我们可以说补间算法试图通过平滑地移动对象或改变对象的形状来使动画效果更加平滑。如果您重新回顾本章开头的示例，您会注意到提供给 CSS `left` 和 `top` 属性的增量是相当离散的——值为 `1px`。这种离散的值可能会导致锯齿状的移动，很容易破坏动画的外观。补间算法克服了这种锯齿状移动，为动画对象提供了平滑的外观。广义上讲，补间算法基于动画开始时指定的主要值、动画持续时间和当前时间进行计算。该算法计算动画剩余时间的百分比，并在过去和未来帧之间插入一些代表移动对象的帧，以呈现平滑过渡的外观。如果这一点还不完全清楚，也不必担心。随着您继续使用 jQuery，您会更好地理解这些概念。jQuery 是开源的，您可以随时查看源代码，因此我们建议您花些时间研究代码，看看 jQuery 是如何在底层处理事务的。

### 使用 `fx` 对象控制帧率

因此，通过为补间算法设置两个参数的值，您可以自由地根据自身需求优化动画行为。现在，快速进入演示的准备工作，jQuery 框架内部有一个名为 `fx` 的对象。与框架中可用的其他方法（如 `get`、`post` 等）类似，该对象可以通过 `$.fx`、`jQuery.fx` 或您为 jQuery 对象设置的任何别名来访问。`fx` 充当了框架中所有动画效果（如动画速度等）的基础。因此，从根本上讲，在 jQuery 中有两种主要方法来控制动画行为：使用 `jQuery.fx.interval` 和 `jQuery.fx.off`。

我们从 `jQuery.fx.interval` 属性开始讨论。`interval` 属性由 `fx` 对象提供，而 `fx` 对象又位于 `jQuery` 对象之下。关于 `interval` 属性的功能，它用于设置动画每秒执行的帧数。jQuery 框架为每秒执行的帧数提供的默认值是 `13`。结合我们刚才提到的补间算法，这个间隔表明：较低的值表示更平滑的动画，而较高的值则表示不太平滑的动画（在运行于较快处理单元的浏览器上皆是如此）。所以，您可以通过使用以下 jQuery 代码来调整，比如，让您的动画每秒处理 `20` 帧：

```javascript
jQuery.fx.interval = 20;
```

> **提示**
>
> 动画算法是计算资源密集型的。它们需要大量复杂的数学计算才能进行。因此，作为前端开发人员，您有责任不要忽略那些可能仍在使用旧电脑上网的用户。这些用户可能会发现您的动画拖慢了他们的电脑，甚至可能影响其机器上正在运行的其他应用程序。如果发生这种情况，将会造成严重的用户体验问题，您的 Web 应用程序也可能因此受到影响。您肯定不希望这种情况发生。

我们发现 jQuery 框架对其活动使用了奇怪的术语。例如，它将持续时间称为“速度属性”，将动画重复调用的次数称为“每秒帧数”。

### 关闭您的动画

还有另一种控制动画行为的方法——完全关闭动画效果。我们将回到动画算法的话题，同时紧扣要点。正如我们提到的，jQuery 有一种（对我们来说）奇怪的行为，即在一些（非常令人困惑的）上下文中使用持续时间和速度。如果您编写一段如下所示的代码：

```javascript
jQuery.fx.off = true;
```

框架会将持续时间视为 `0` 毫秒的值，因此将不应用任何速度，动画将从屏幕上消失。是的，我们完全正确；动画将会消失，所有方法——`slideUp()`、`slideDown()`、`animate()`、`fadeIn()`、`fadeOut()` 等等——都会表现得好像它们不知道如何制作动画一样。

提醒一句，由于 `interval` 和 `off` 属性是在全局上下文中使用的，您在设置任意值时应格外小心。这样的更改很容易影响网页上的其他动画。为此属性赋值的最佳方法是确保所有动画都已停止或未在运行。

## 创建基础图片轮播器

接下来，我们将聚焦于前端网页开发者频繁遇到的另一个问题，互联网上可能已有大量相关代码示例。这个问题就是创建一个图片轮播器。我们并不阻止你参考其他示例，但你应该理解其内部运作机制。完成后，我们鼓励你选取任何相关代码，并真诚地尝试改进那些特定代码。唯有如此，开源软件开发才能不断进步。

我们尊重软件工程，并宣扬软件工程原则。因此，为了解决下一个问题，我们首先需要理解基础图片轮播器的需求。我们列出其属性如下：

* 图片轮播器是另一种相册形式。
* 图片轮播器中的任何图片都可以随机访问。
* 图片轮播器支持三种操作：切换到下一张图片、切换到上一张图片、以及切换到任意一张随机图片。
* 默认操作应是切换到下一张图片，如果未选择任何图片，则从第一张开始。如果已选择某张图片，则默认操作从该所选图片继续。
* “下一张”操作使图片从右向左滑动。
* “上一张”操作使图片从左向右滑动。
* “随机选择”操作则按指定数量将图片从右向左滑动。
* 操作不应在显示最后一张照片后结束，而应返回到第一张照片。
* 同理，当用户在查看第一张照片时点击“上一张”按钮，应显示最后一张照片。

用于创建轮播器基础结构的 HTML 代码如下所示：

```html
<div class="centered margin-100-auto image-height image-width relative">
  <div class="image-container">
    <div class="controls absolute centered-text white-text float-right cursor-pointer">
      <div class="image-width height-35-pixel" >
        <div class="close centered-text text-30-pixel float-right">X</div>
      </div>
      <div id="thumbs" class="image-width margin-top-70 cursor-default">
        <div class="next float-right text-20-pixel margin-top-20 cursor-pointer">☛</div>
        <div class="previous float-left text-20-pixel margin-top-20 cursor-pointer">☚</div>
      </div>
    </div>
    <img class="absolute shown-image" src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-1.jpg" />
    <img class="absolute next-image" src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-2.jpg" />
    <img class="absolute next-image" src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-3.jpg" />
    <img class="absolute next-image" src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-4.jpg" />
    <img class="absolute next-image" src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-5.jpg" />
    <img class="absolute next-image" src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-6.jpg" />
    <img class="absolute next-image" src="http://mukundtechie.com/wp-content/uploads/2015/05/slide-7.jpg" />
  </div>
</div>
```

轮播器中使用的样式部分来自以下 CSS 代码：

```css
html, body, .overlay{
  height: 100%;
  width: 100%;
  padding: 0;
  margin: 0;
  font-family: sans-serif;
}

.overlay{
  background-image: url('http://mukundtechie.com/wp-content/uploads/2015/05/dot.png');
}

.centered{
  overflow: hidden;
}

.margin-100-auto{
}

.margin-top-70 {
    margin-top: 70px;
}

.margin-top-20 {
    margin-top: 20px;
}

.image-height {
    height: 270px;
}

.image-width {
    width: 570px;
}

#thumbs {
    height: 60px;
    background: #999;
}

.thumb-images {
    height: 50px;
    width: 70px;
    margin: 5px 0 5px 5px;
}

.cursor-pointer {
    cursor: pointer;
}

.cursor-default {
    cursor: default;
}

.previous-image {
    left: -570px;
}

.shown-image {
    left: 0px;
}

.next-image {
    left: 570px;
}

.absolute {
    position: absolute;
}

.relative {
    position: relative;
}

.centered-text {
    text-align: center;
}

.float-right {
    float: right;
}

.float-left {
    float: left;
}

.controls {
    z-index: 1;
    width: 24px;
    font-weight: bold;
}

.height-35-pixel {
    height: 35px;
}

.text-30-pixel {
    font-size: 30px;
}

.text-20-pixel {
    font-size: 20px;
}

.white-text {
    color: #fff;
}

.close {
    background: red;
}
```

我们坚信在创建用户界面时应遵循层级分明的 HTML 模式，这主要是为了代码的可读性和可维护性。为此，我们创建了一个覆盖层（overlay）来容纳其中所有的滑块。滑块（`image-container`）被放置在一个容器内，该容器能使其始终保持在水平方向的正中央（`centered`）。滑块包含了幻灯片控制组件：关闭按钮、下一张按钮和上一张按钮。我们还为缩略图创建了一个占位符（`thumbs`），它将帮助我们随机跳转到可用的图片。缩略图将通过我们在图片容器中指定的图片自动生成，也就是说，你无需复制图片来创建缩略图——我们的 jQuery 代码会自动处理。

在图片容器内部，图片附带了两个 CSS 类，用于实现幻灯片放映中的特定功能。`shown-image` 类被添加到了我们希望显示的图片上。`next-image` 类则用于让某些图片紧贴在带有 `shown-image` 样式属性的图片最右侧。还有一个类属性是 `previous-image`，它将被用于将图片向左移动一个自身宽度的距离。（为简洁起见，我们在此将宽度硬编码为 570px。）为了简化整体说明：当前会显示一张图片，这张图片左侧的所有图片将拥有 `previous-image` 样式属性，右侧的所有图片将拥有 `next-image` 样式属性。前一张图片的 `left` 属性设为 -570px，后一张图片的 `left` 属性设为 570px，这里的 570px 就是我们采用的图片宽度。

现在，让我们来看看驱动滑块的实际引擎。虽然这个问题有多种解决方案，但我们推荐使用以下 jQuery 代码来演示如何实现一个滑块：

```javascript
var Slider = function( ){
    this.imageContainer = $('div.image-container');
    this.checkAndSetLast( );
    this.prepareRandomMovement( );
}

Slider.getDistance = function(where){
    return (where=='next') ? ['-570px', '570px'] : ['570px', '-570px'];
}

Slider.replaceClass = function(whichElement, cssClassList, byWhat){
    var type = typeof cssClassList;
    if(type == 'object'){
        $.each(cssClassList, function(index, singleCssClass){
            whichElement.removeClass(singleCssClass);
        });
    } else {
        whichElement.removeClass(cssClassList);
    }
    return whichElement.addClass(byWhat);
}

Slider.prototype.getElement = function(referenceElement, targetParent, type){
    if(type == 'next'){
        var nextElement = referenceElement.next( );
        if(!nextElement.attr('src')){
            return targetParent.first( );
        }
    } else {
        var nextElement = referenceElement.prev( );
        if(!nextElement.attr('src')){
            return targetParent.last( );
        }
    }
    return nextElement;
}

Slider.prototype.go = function (where){
    var imageElement = this.imageContainer.children('img');
    var currentElement = imageElement.filter('.shown-image');
    var nextElement = this.getElement(currentElement, imageElement, where);
    var nextToNextElement = this.getElement(nextElement, imageElement, where);
    var distance = Slider.getDistance(where);

    currentElement.animate({'left': distance[0]},'slow', function( ){
        Slider.replaceClass(currentElement, 'shown-image', 'previous-image');
    });

    nextElement.animate({'left': '0px'},'slow', function( ){
        Slider.replaceClass(nextElement, 'next-image', 'shown-image');
        Slider.replaceClass(nextToNextElement.css({'left': distance[1]}), 'previous-image', 'next-image');
    });
}

Slider.prototype.checkAndSetLast = function( ){
    Slider.replaceClass(this.imageContainer.children('img').last( ), 'next-image', 'previous-image');
}

Slider.prototype.prepareRandomMovement = function( ){
    var imagesAvailable = this.imageContainer.children('img');
    $.each(imagesAvailable, function(index, imageObject){
        var img = document.createElement('img');
        var thumbs = document.getElementById('thumbs');
        img.setAttribute('class', 'thumb-images cursor-pointer');
        img.setAttribute('src', imageObject.src);
        $(img).on('click', function( ){
            var distance = Slider.getDistance( );
            imagesAvailable.filter('.previous-image').removeClass('previous-image');
            imagesAvailable.filter('.shown-image').removeClass('shown-image');
            imageObject = Slider.replaceClass($(imageObject).css({'left': '0px'}), ['next-image', 'previous-image'], 'shown-image');
            Slider.replaceClass(imageObject.nextAll('img').css({'left': distance[0]}), 'previous-image', 'next-image');
            Slider.replaceClass(imageObject.prevAll('img').css({'left': distance[1]}), 'next-image', 'previous-image');
            if(!$('.next-image').attr('src')){
                Slider.replaceClass(imagesAvailable.first( ).css({'left': distance[0]}), 'previous-image', 'next-image');
            }
            if(!$('.previous-image').attr('src')){
                Slider.replaceClass(imagesAvailable.last( ).css({'left': distance[1]}), 'next-image', 'previous-image');
            }
        });
        thumbs.appendChild(img);
    });
}

var slider = new Slider( );
```

# 滑动引擎组件讲解

接下来，我们将开始对滑动引擎（slider engine）进行讲解，讲解顺序为：全局元素、类的静态成员、类的其他方法，然后是这些不同的组件如何组合成一个有意义的系统。有几个全局元素：一个滑动对象（`Slider`）、一个代表“下一张”按钮的对象，以及一个代表“上一张”按钮的对象。我们将这些组件定义在功能的末尾部分，以避免即使在它们尚未准备就绪时也占用一块内存。

```javascript
var next = $('div.next');
var previous = $('div.previous');

next.on('click', function( ){
    slider.go('next');
});

previous.on('click', function( ){
    slider.go('back');
});
```

## 静态方法

接下来需要解释的是静态方法 `getDistance()` 和 `replaceClass()`。`getDistance()` 方法返回一个数组，其中包含代表图片向左或向右滑动幅度的数值。当传入参数为 `next` 时，返回的列表依次表示左移和右移的幅度。否则，返回的列表依次表示右移和左移的幅度。

另一个静态方法 `replaceClass()` 的作用原本需要通过在一个操作窗口中使用两个 jQuery 工厂方法——`removeClass()` 和 `addClass()`——来实现。该方法接受三个参数：目标元素、需要从目标元素中移除的 CSS 类名列表，以及需要附加到目标元素上的新类属性。因此，如果你传入一个数组，目标元素中所有指定在数组中的类都将被移除。然而，如果传入的是单个元素，该方法会将其从目标元素中移除。返回值是修改后的元素。

## 构造函数与实例方法

接下来要讲解的是 `Slider` 类的构造函数。该方法执行创建引用图片容器（`image-container`）的 jQuery 对象这一任务，并调用两个方法：`checkAndSetLast()` 和 `prepareRandomMovement()`。

`checkAndSetLast` 方法执行一个相当简单的任务。它遍历图片容器中的所有可用图片，并将图片容器最后一个图片子元素的 CSS 类属性替换为 `previous-image`。仔细观察该方法调用，你会发现替换是在没有搜索的情况下完成的。从算法的角度来看，这一点特别有用，因为该方法只被调用一次，而且是在创建方法对象时调用。由于构造函数只被调用一次，并且是在脚本的末尾，因此替换操作的成功性得到了保证。

`prepareRandomMovement()` 方法确保实现若干目标。它在图片容器内查找所有 `img` 子元素，以创建与实际图片完全匹配的缩略图。该方法创建图片元素，并将 CSS 类属性设置为缩略图的高度和宽度。对于创建的每张图片，都会在 `click` 事件上分配一个动作。因此，在点击每个缩略图图片时，图片容器中上一张和下一张图片的 CSS 属性 `previous-image` 和 `next-image` 会分别被移除。在与被点击缩略图对应的图片元素上，现有的每个 CSS 类（即 `previous-image` 和 `next-image`）都会被替换为 `shown-image`，此外，`left` 属性会被设置为 `0px`。该（幻灯片）图片的所有后续兄弟元素通过设置 CSS 类属性 `next-image` 变为下一张图片，而幻灯片图片的所有前驱兄弟元素通过设置 CSS 类属性 `previous-image` 变为上一张图片。下一张图片的 CSS 左对齐（`left`）属性被设置为位于右侧相邻末端，而上一张图片的该属性被设置为位于左侧相邻末端。为了使移动顺畅规整，如果没有可用的 `next-image`，则幻灯片图片列表中的第一张图片会被设为下一张图片（通过进行必要的 CSS 调整，如前所述）。对于上一张图片也采用同样的处理——将最后一张图片设为上一张图片，并进行其他必要的 CSS 属性调整。创建的缩略图会被追加到缩略图容器中——一个已创建的用于容纳幻灯片缩略图的 `div` 元素（其 ID 属性为 `thumbs`）。简而言之，该方法实现了随机访问任何幻灯片图片的功能。

接下来是 `getElement()` 方法。该方法旨在根据传入的参数返回所需的元素。`getElement()` 方法接受三个参数：当前元素（作为搜索的参考点）、目标集合（搜索将在其中进行），以及搜索方向。搜索方向可以是 `next` 或 `previous`。如果没有指定第三个参数，后者可以是默认的搜索方向。如果存在下一个元素，该方法返回在目标集合中与当前元素匹配的下一个元素。如果未找到匹配项，则返回第一个元素。类似地，如果 DOM 树中相对于当前元素没有前驱兄弟元素，则该方法返回指定目标元素集合中的最后一个元素。

## 图像轮播脚本

整个幻灯片动画的主引擎是 `go()` 方法，它是接下来要讲解的组件列表中的内容。该方法按照如下精确顺序执行一系列任务：

-   该脚本从图像容器中包含的图像列表中识别出当前元素、下一个元素以及下下个元素。
-   当前元素通过动画向左移动一段距离（以像素为单位），从而将其移出视野。
-   动画完成后，CSS 类属性会被静默地相应调整，对下一个元素和下下个元素也是如此。这一调整是通过将下一个合法元素以动画方式移动到中心舞台，并将其 `left` 属性设置为 `0px` 来实现的。
-   动画完成后，CSS 类和 `left` 属性会被相应调整。

我们刚刚演示的脚本相当冗长，因此花了一点时间来解释运行这个轮播系统所需的各个组件。在了解了各个组件之后，我们现在可以讨论如何使用它们。出于之前解释过的原因（此处提及仅为提醒），`Slider` 类的对象在脚本末尾被创建。由于对象已经创建，我们接下来进入 `go()` 方法，该方法会根据“下一个”和“上一个”按钮的 `click` 事件触发时指定的方向来执行操作。

## 代码局限性与改进建议

没有代码是完美的。它需要经受代码审查人员、质量保证人员、用户反馈以及业务需求变更的反复锤炼。我们提出的代码也不例外。脚本中存在一些需要解决的局限性，我们列举如下：

-   我们没有考虑图像数量少于三张的情况。
-   宽度和高度都不应硬编码。在我们的计算中，我们将高度指定为 `570px`。
-   当缩略图数量超过七个时，应允许容纳更多缩略图。这种容纳可以通过在主图像滑动时同步滑动缩略图来实现。
-   我们的代码很长。我们建议将此类代码放在单独的 JavaScript 文件中。为了便于解释，我们将所有代码都放在了一个文件中。您可以将 JavaScript 代码复制到一个名为 `Slider.js` 的单独文件中，然后在需要的网页中使用 `script` 标签引用它。

我们鼓励您修改代码来解决这些问题，并勇往直前，成为一名开源忍者战士！我们创建了一个代码片段（fiddle），感兴趣的读者可以查看代码的实际运行效果。该 fiddle 位于 [`http://jsfiddle.net/ankur6971/j1hyL4eh/`](http://jsfiddle.net/ankur6971/j1hyL4eh/) 。

## 总结

在本章中，我们涉及了广泛的内容，通过利用众多可选参数，使用函数来实现最大效率。因此，以下是您在本章所学内容的快速回顾。您发现了 jQuery 在动画方面的重要性。您探索了 jQuery 中主要的动画方法——`animate()`。通过示例，您学会了如何使用 jQuery 库提供的淡入淡出和滑动函数。使用 `toggle()` 方法，您可以控制某个特定元素的可见性。我们向您展示了如何通过描述每个版本的用途来区分 `toggle()` 的两个版本。利用演示中收集的信息，您能够创建一种非常基本形式的灯箱效果。为了让您熟悉动画行为，我们描述了如何通过全局关闭动画以及调整每秒处理的帧数来控制它。为了帮助您在成为编码忍者的道路上更进一步，我们鼓励您（通过一个演示）利用本章收集的信息创建一个基本的图像轮播。

在下一章中，我们将引导您进入 AJAX 的异步世界。您可能已经使用过这项技术，但这次，一旦您熟悉了它，您将不想再回到执行任务的旧方法上去。