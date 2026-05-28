# 9. 使用 jQuery 创建插件

Web 开发者往往容易偏离软件工程的道路。本章将通过解释和演示软件工程的一个非常核心的原则——可重用性——来弥合这一差距。在本章中，我们将让你熟悉 jQuery 上下文中的插件。你将了解到，（jQuery）插件在跨越多个项目的功能方面通常非常有用。到本章结束时，你将熟悉：

*   为什么需要插件？
*   插件的基本特性
*   如何编写一个优秀的插件
*   创建一个表单验证插件
*   创建一个手风琴式插件

## 什么是插件？

对这个问题的答案最简洁的是：“插件是为向现有软件系统添加某些功能而编写的一段软件。” 简单来说，插件是用某种语言编写的程序，其目的是为语言本身添加特定功能。为了更深入、更好地理解什么是插件，让我们考虑一个具体场景。假设存在语言 X，并且你是该语言的专家级开发者——你可以称自己为忍者程序员。如果某个任务需要你来编程，你会直接编写类（如果 X 遵循 OOP）和成员方法来完成任务。到目前为止，一切顺利。但是，假设相同的功能被另一位开发者（假设是非忍者）需要，而该开发者不得不重写整个功能。这是需要代码可重用性的众多场合之一，我们将在本章中更详细地解释这一点。

话虽如此，你自然会问为什么需要插件。从本书开始，我们就强调了 DRY（不要重复自己）原则。你可能还记得在 第一章 中，我们推荐使用 jQuery 正是出于这个原因。在当前上下文中应用该标准，如果你通过编写代码来解决问题，那你是在工作。但如果你通过编写可重用代码来解决问题，那你是在做一份出色的工作。在确保高质量工作的众多方法中，使用插件只是其中一种方法。我们之所以选择这一种，是由于本章展开的背景。如果你想使用一个插件，那就必须由你来开发它。由你来创建它，由你来使用它。

让我们考虑一个由我们构思的 HTML 输入表单验证用例，以更好地演示对插件的需求。几乎每一项你需要完成的业务需求，都涉及以某种形式验证用户输入。因为是客户端编程的时代，在客户端（网页内部）验证用户输入是当前的需求。那么，想象一下你需要在五个网页上进行验证。你能够为所有五个网页重复相同的代码吗？如果你以某种方式做到了，我们保证该网页的保修期是值得怀疑的。你绝对需要一个插件，以减少编写的代码行数，保持源代码的模块化，实现代码可重用性，并遵循软件工程的原则。

你还应该意识到插件在软件开发中的好处。以下是部分好处的列表：

- **代码模块化**：插件增强了代码的模块性。我们在前一节已简要讨论过这一点，但这里需要说明代码模块化带来此效果的原因。每当创建一个插件时，其目的都是为了解决某个特定问题。你可以将其类比为库函数——比如 `sort`。`sort` 方法的实现方式总能让你用它解决多种排序问题——排序列表、数组以及特定语言中任何可用的数据结构。因此，如果用"模块化"这个词来形容，并无不妥，因为当我们想修改插件时，只需修改插件内部的代码。这样做不会影响为使用该插件而编写的源代码！你对软件源代码还能有更多要求吗？

- **易于使用**：插件实现了易用性。我们这样说，是因为对插件用法的改变仅意味着调整插件自带的选项或配置。换句话说，如果你的软件需要更改功能，只需通过可用的调整因子来调整插件的用法即可。

- **聚焦业务需求**：插件让你能着眼全局。你可以利用插件解决方案所提供的时间，专注于更宏观的问题。例如，对于之前提到的表单验证问题，你只需调用适当的方法即可确保输入验证的功能（前提是插件开发者值得信赖）。拥有一个能解决问题的插件，让你无需担忧具体实现。已经有人为解决那个特定问题付出了努力。

通过以上内容，我们为另一个讨论奠定了基础——使用你将通过本章所学内容创建的插件。

与本章标题一致，我们将引入 jQuery 来扩大覆盖范围。你会很高兴地知道，有 jQuery 插件目录可供查阅，当你需要插件时随时可参考。（我们将在下一章详细讨论这个插件目录。）由于 jQuery 是一个让全世界为之疯狂的开源框架，开发插件以扩展其已然多样化的功能是提升知名度的好方法。想象一下，一旦你创建了一个能解决世界上无人能解问题的插件，你将在 Web 开发界获得怎样的声名！最后这句话也强调了贯穿本书的一个事实：我们所能做的只是提供创建插件的相关知识，但识别那些持续影响他人的问题，并编写出一款不仅对你自己、也对他人有用的软件，这实际工作仍取决于你。

既然我们已经提供了关于插件优势的一些信息，可以认为你已获得了足够动力来推进学习进程。我们将讨论编写插件的难点，以便最终你能成功编写自己的插件。在下一章，当我们指导你在其他网页中使用同一个插件时，你将进一步理解插件的实用性。

## 插件最佳实践

每台机器都有基本的零部件。此外还有一些设置。这些设置使机器能够平稳运行，这样即使使用方式发生变化，机器也不会出故障。软件也是如此，插件亦然。毕竟，插件在某些方面与软件类似。因此，如果要制造某种机器，就必须遵循某些原则。说到这里，让我们来考虑插件的核心组成部分。

jQuery 中的插件与 JavaScript 中的成员函数有着惊人的相似性。这很合理，因为根据定义，插件是为了增强某个现有软件应用的功能而编写的。在这里，这个软件应用就是 jQuery 本身，而 jQuery 本身是大量方法的集合。如果将其称为 jQuery 类，也并无不妥。因此，一旦我们将 jQuery 视为一个类，就能很自然地为其添加更多方法，甚至为其添加子类。一旦我们以这种方式看待插件，就会浮现出许多与类属性相似的点。我们将插件的这一方面视为 jQuery 插件的核心组成部分。缺少这些组成部分，你将无法写出好的插件。以下是这些组成部分的列表，并附有简要说明。

- 私有变量
- 公有变量
- 参数

### 私有变量

请相信，你最终会在插件中使用大量私有变量。插件内部的私有变量是用于为计算或类似操作提供临时存储所需的变量。让我们快速看看命名函数中的私有变量是什么样子。到现在为止，你已经有了相当的编程经验，因此我们可以轻松地声明一个函数，并展示私有变量在函数内部的样子。

```
var namedFunction = function(){
    var privateVar = "我在自己的家里很安全";
    ...// 一些逻辑
}
```

由于我们尚未向你介绍插件，目前只能推测插件内部的私有变量会是什么样子。你可以假设，当你编写插件时，本质上是在为 jQuery 类编写一个方法。因此，允许我们在不同主题之间建立联系，如果插件内部需要一个名为 `namedFunction` 的方法，那么私有变量就会呈现与 `privateVar` 相同的形式。继续讨论私有变量在插件中的重要性：假设有一个对象，通过代码中其他执行完全不同任务的部分经过计算获得了某个值。如果你需要利用这个值的优势，最佳方式（在大多数情况下）是复制该对象，然后在这个本地/私有的对象副本上进行计算，最后丢弃或返回这个本地修改后的值。这样做还能带来一个好处，即你编写的方法中可以使用 `privateVar` 这个名称。

### 公有变量

插件中的公有变量，就如同身体需要肌肉。没有肌肉，身体会僵硬，无法正常运作（也谈不上美观）。公有变量亦如此。公有变量旨在为插件增添灵活性，这一点显而易见。插件的用途可能各不相同，且差异悬殊，比如处理用户输入。有时你的目标是从终端用户提供的数字输入中提取某个子字符串（比如取前几位数字），有时则可能需要对同一输入进行算术计算。由于公有成员可以通过对象引用在类外部访问（在大多数基于面向对象的编程语言以及 JavaScript 中都是如此），你可以在执行预期计算之前设置某个值。同样，解决方案需要你充分发挥想象力，因为我们尚未提供一个完整的插件给你参考，但你可以相信，一个插件将与我们演示的示例类似。考虑一个包含公有变量的示例插件（方法）如下：

```
var namedFunction = function(){
    var privateVar = "I am safe in my home";
    this.publicVar = "This is for public use";
    ...//Some logic
}
```

如果不使用，声明便毫无意义。因此，公有变量 `publicVar` 的使用方式如下：

```
var anObject = new namedFunction();
alert(anObject.publicVar); // Do something with the publicVar
```

插件中公有变量的另一个重要方面是，它让你的插件更具“社交性”（在现有的源代码生态系统中）。公有变量是一种旨在被公开访问的属性。因此，如果插件的业务需求需要，另一段代码可以使用这个属性。

**注意**

过度使用公有变量会增加因意外修改而产生副作用的风险，因此理想的软件工程实践建议使用 getter 和 setter 方法来访问公有属性。

我们承认，将公有变量视为插件必要组成部分的考虑并不完整。我们将在后面提供更完整的演示，但在此之前，我们希望你尝试遵循这些基础知识，以便在编写第一个插件时获得更高的熟练度。

### 参数

# 插件开发指南

这个组件在我们已讨论过的插件的某个方面相当重要。为插件添加参数有助于在很大程度上控制其行为。我们知道，我们的陈述引发的问题比答案更多，但请相信我们，这将是我们在实际编写插件之前涉及的最后一个方面。你可以将此视为编写插件的序幕！继续讨论，插件中的参数提高了插件的可用性：参数使插件的功能依赖于所提供的输入。考虑到任何机器的使用方式，这都很正常，因为机器应根据你提供的输入来运作。本质上，一个插件应当根据你的输入进行调整。你可能会问，插件内部的公有变量和传递给插件的参数有什么区别。参数和公有变量之间没有显式的关联，但如果你愿意，它们可以存在联系。两者虽路径不同，但为插件实现的目标相同——灵活性。让我们进入演示环节。考虑一个虚构的插件方法，如下所示：

```javascript
var doIt = function(thisWay){
    var privateVar = "I am safe in my home";
    this.publicVar = "This is for public use";
    if(thisWay === 'this-way'){
        ...//DO THIS
    } else {
        ...//DO THAT
    }
    ...//Some more logic here
}
```

该方法的使用方式如下：

```javascript
var someAction = new doIt('some-way');
someAction.publicVar = "This can also depend on external factors";
```

另一种用法如下：

```javascript
var someOtherAction = new doIt('this-way');
someOtherAction.publicVar = "We will write a plugin soon";
```

再次强调，所提供的示例仅具代表性，目的只是为了让你感受这些组件在真实插件中的样子。话虽如此，假设时机成熟，可以介绍插件了，我们将为你提供编写插件时应牢记的基本要点。

### 插件编写指南

好了，你现在正处于“战壕”之中，需要组装或创建所有这些精细组件，以便为有需求的业务提供一个闪亮（且显然能正常运作）的解决方案。在本节中，我们提供的信息不仅能帮助你增长知识，还能让你有信心自己编写一个插件。

### 你真的需要这个插件吗？

在开始任何新任务之前，我们必须问自己一个问题：“我们即将开始构建的东西真的有必要吗？” 尽管这个问题可能看起来很可笑，但实际上并非如此。试想一下，如果你花了数小时开发了一个根本不需要的东西（原因稍后提及），那么这个产品或你花费的开发时间还有什么用呢？你完全可以把时间更高效地花在其他事情上。至于产品无用，可能有很多原因。可能有另一个插件正在执行与你完全相同的任务。你可能误判了业务需求等等。这两个原因中，后者发生的频率较低，但前者的可能性相当高。如果已有现成的插件，你却还要编写一个新的，那就违反了我们在本章开头提到的最基本原则——DRY 原则（不要重复自己）。

### 重用已有成果

当我们讨论 DRY 原则时，指的是可重用性。这种可重用性涵盖了各种形式的重用，无论是重用变量、对象、方法，还是任何形式的已编写代码。将插件视为一段已编写的代码（尽管有时规模较大），你可以通过上述方式重用某些现有的插件。`jQuery` 框架旨在简化你的编程工作，因此，它提供了许多方法，你只需传入合适的参数即可完成工作。因此，在你着手编写插件时，如果恰好需要某些功能，我们建议你使用 `jQuery` 内置的方法作为功能的小模块，而不是一切从头编写。这有诸多好处，此处仅提两点。`jQuery` 框架本身由开发人员持续维护，他们在不断改进已有功能和特性、添加新功能。因此，一旦你使用了 `jQuery` 库提供的方法和组件，你就处于安全区域，因为 `jQuery` 团队为框架添加的更新和增强将自动反映到你的插件中。此外，由于你的插件将增强 `jQuery` 的功能，重用 `jQuery` 方法和属性的另一个目的是确保你无需从零开始。在本节末尾，我们会在提供一些额外的有用信息后，给出一个示例。

**注意**

你必须跟上插件开发的步伐，以免插件端发生变更（例如某些库方法的功能改变或某些现有方法被弃用），从而破坏依赖这些插件的代码功能。这并非要引起焦虑，只是想建议你保持谨慎。

### 保留对 `jQuery` 的引用

`jQuery` 对象最常用的引用是美元符号（`$`）。在创建插件时，你应该确保不对 `jQuery` 创建其他引用，而是继续使用相同的引用。这一点特别有用且重要，因为通过引用，使用的是包含方法和属性的 `jQuery` 对象。例如，`jQuery` 对象包含了当前 DOM 树的表示。因此，如果对同一个 `jQuery` 框架存在多个引用，在一个对象中进行的更改将会与其他对象中的更改产生冲突，进而导致代码冲突。

从另一个角度来看（我们在第 2 章中已经讨论过），你必须保留对 `jQuery` 的引用，以防止与其他框架（如果你的代码库中存在其他框架）发生冲突。重申关键部分：如果你必须在网页中使用另一个框架，并且该框架也使用美元符号（`$`）进行其操作，那么你的 `jQuery` 插件将无法正常工作。正如我们在第 2 章中解释的那样，你必须使用 `noConflict()` 方法来避免冲突。

### 不要不必要地修改对象

人类是社会性动物，需要与他人共存。你的插件也应如此：它需要与周围生态系统中编写的其他代码共存。也就是说，你以插件形式编写的代码，不应干扰代码中已有的其他对象或属性。例如，如果你希望对驱动网页的源代码另一部分中已存在的某个对象执行某些操作，我们建议你先复制该对象，然后再修改那个副本。原因很简单：你可能不了解创建或维护该副本的其他开发者的意图，因此无法预知修改对象会引发何种副作用。作为处理对象副本的另一个方面，你必须能够以原子方式对对象执行操作。一旦出现错误，你可以轻松丢弃所创建的副本，并根据业务需求重新开始或中止整个操作。

### 确保可链式调用

我们在第 1 章和第 2 章介绍 `jQuery` 的基础主题时，曾提到过链式调用。快速回顾一下：`jQuery` 中的链式调用是一种特性，凭借该特性，可以在一条语句中按期望的执行顺序执行一系列操作。我们记得曾提到这是促使你使用 `jQuery` 的因素之一。通过本书的学习，其好处无疑已变得更为清晰——并且在本章中还会继续变得更加清晰。

每当你着手编写插件时，必须确保你编写的方法不会破坏 `jQuery` 的链式调用系统。因此，假设插件需要完成 n 个独立任务。利用链式调用特性，你必须确保插件的用户可以通过链式调用来使用这 n 个任务。我们建议一种可行的实现方式：你在插件内部创建的方法应返回被操作后的已修改对象。这将确保下一个要链式调用的操作是在返回的对象本身上执行的。简而言之，我们建议你的插件能够实现如下功能：

```javascript
someObject.doThis().doThisToo().pleaseDoThisToo();
```

在这里，`doThis` 对 `someObject` 进行一些修改，并使其可用于其他方法/操作。`doThisToo` 从这里接过任务，并传递给 `pleaseDoThisToo` 方法。因此，一旦这条语句执行完毕，`someObject` 必须包含由这两个操作共同完成的修改。

在给出了这些指导原则后，我们兑现了承诺，通过建议一些适合编写插件的用例，引领你进入插件开发的世界。在下一节中，你将看到前面所有繁琐的理论都将被付诸实践，用于编写一个插件。

### 创建表单验证插件

本章开篇时我们曾提到，会提供一些常见用例，以便为插件的使用提供具体示例和说明。现在，我们将为你介绍如何编写一个基础的表单验证插件，同时确保该插件遵循本章之前提供的指南。

表单验证需提供的预期功能如下所示。

*   包含姓名的文本框不应包含任何非字母字符。在向输入框提供输入时以及提交表单时都应进行此项检查。

*   电子邮件应具有特定格式，应在提交表单时进行检查。

*   电话号码应包含有效的电话号码格式。

为了确保不偏离主题，我们将使用在第 8 章中讨论过的验证规则。

从头开始，需要给插件起个名称。我们根据其将要执行的操作来命名——`validate`。你应该始终记住，`jQuery` 插件只是一个常规的 `JavaScript` 方法，因此它必须遵循基本规则——即用于在 `JavaScript` 中编写方法的规则。因此，将 `jQuery` 对象视为父类，你需要为其添加一个新方法。在 `JavaScript` 中，你添加 `ClassName.prototype.methodName = function(){ }` 并编写方法体。在 `jQuery` 中，则是 `jQuery.prototype.validate = function(){ }`。由于 `jQuery` 是一个旨在提高可用性的框架，因此提供了许多实用方法/属性。所以，你可以使用 `jQuery.fn` 作为 `jQuery.prototype` 的替代。你还可以自由地编写 `$.fn`，它与 `jQuery.prototype` 相同。

# 公共变量与私有成员

当我们讨论插件中的公共变量及其用途时，我们提到公共成员最常见的用法是指定插件工作所需的默认设置。当调用插件时未传递任何设置时，默认设置可使插件正常工作。在这里，你也会观察到编写 jQuery 的方式与编写 JavaScript 的方式之间的相似性。在 JavaScript 中，公共成员在类外部编写为 `ClassName.prototype.memberName`。在类内部编写时，使用 `this.memberName` 作为语法。这里你会注意到，由于插件方法被添加到类中，当你编写 `this` 时，它将指向 jQuery 对象。因此，你可以编写 `this.defaultOptions`。你也可以编写 `jQuery.fn.defaultOptions` 来实现相同的效果。

**提示**

从插件用户体验的角度来看，将默认设置指定为公共变量是有价值的，因此我们建议你采用这种方法。

我们还提到插件中有私有成员，并且你会发现编写私有成员（方法或变量）非常容易。那么，回到正题，插件中的私有方法需要将你不希望泄露到全局命名空间中的那些操作封装在插件内部。这符合使用私有成员的哲学！一个简单的建议是，只要代码保持清晰和可读（并且功能正常），就尽可能多地编写私有成员。现在，我们继续前进，向你展示我们建议的插件，它将执行一个简单的表单验证，类似于我们在演示使用 Ajax 向服务器发送数据时所做的那样。这里我们只考虑了客户端编程，将服务器端部分留待你的想象和业务需求来决定。

## 插件代码示例

我们建议的插件代码如下所示，随后是对驱动整个机制的关键要素进行逐行解释。

```javascript
jQuery.fn.validate = function (inputOptions) { // inputOptions 既是配置也是参数

jQuery.fn.validate.defaultOptions = { // 公共变量

name: {

regExp: /^(a-z?(\ )?){3,}$/i,

errorMessage: "姓名中包含无效字符"

},

email: {

regExp: /^([a-z0-9]\.?\_?)+\@[a-z0-9]+\.?[a-z]{2,3}\.?[a-z]{2,3}$/i,

errorMessage: "电子邮件中包含无效字符"

},

phone: {

regExp: /^\+?[0-9]{6,15}$/i,

errorMessage: "电话号码中包含无效字符"

}

};

jQuery.extend(jQuery.fn.validate.defaultOptions, inputOptions);

function check(targetElement) { //私有方法

var value = targetElement.val();

var type = targetElement.attr('name');

if (value.length > 0 &&

jQuery.fn.validate.defaultOptions[type].regExp.test(value) === false

) {

throw jQuery.fn.validate.defaultOptions[type].errorMessage;

}

}

try {

jQuery.each(this.find('input[type="text"]'), function () {

check(jQuery(this));

});

} catch (exception) {

console.log(exception);

return false;

}

return this;

}
```

我们建议你再阅读一遍代码。在继续之前，我们添加一些注释，以便第一时间解释内部发生了什么。

## 代码解释

我们首先命名了该方法。我们将插件创建为 jQuery 类的公共成员。我们确保插件会接受一个参数。为了实现这三个目标，我们编写了

```javascript
jQuery.fn.validate = function (inputOptions);
```

我们包含了一个公共变量——供插件内部使用，也可被代码的其他部分外部使用，这些部分将通过编写 `jQuery.fn.validate.defaultOptions =...` 来调用插件。通过这种方式，我们还确保了名称 `defaultOption` 在其他插件使用时不会产生冲突。

我们必须确保插件足够灵活，能够接受用户输入并相应地进行调整。我们通过编写 `jQuery.extend(jQuery.fn.validate.defaultOptions, inputOptions)` 来确保验证标准可以由用户指定，并且确保当用户未传递任何验证标准时插件不会停止运行。这确保了即使用户提供了一些输入，插件也不会忘记现有的标准。

**提示**

`jQuery.extend` 方法将第二个及后续的对象合并到第一个对象中。因此，执行前面提到的语句后，`defaultOptions` 现在也将包含 `inputOptions`。

接下来，我们有一个方法，它根据提供给它的输入执行操作。这里是为检查 HTML 输入表单上提供的输入而编写的实际验证逻辑。通过此方法，代码判断指定输入框中包含的文本是否有效。如前所述，验证标准是公共对象中的 `regExp` 和 `defaultOptions`，分别针对三个默认情况（姓名、电子邮件和电话号码）。根据输入元素的 name 属性，代码决定其必须执行的验证类型。输入值会与 `defaultOptions` 中为特定元素指定的模式进行对比。如果验证失败（正则表达式匹配失败），则会向代码抛出一个异常，该异常将调用此 `check` 方法。

最后，实际调用带有 jQuery 上下文的 `check` 方法是在一个 `try`-`catch` 块中，通过遍历 DOM 并查找所有类型为 text 的输入元素来完成的。`check` 方法是一个插件私有可访问的方法，作为选择器操作的结果被调用。实现方式如下：

```javascript
try {

jQuery.each(this.find('input[type="text"]'), function () {

check(jQuery(this));

});

} catch //...
```

在这里，你需要注意 `each` 循环中 `this` 关键字的使用方式。因此，当我们编写 `this.find('input[type="text"]')` 时，我们指向的是插件将要被调用的上下文。我们所采取的行动符合`this`关键字指向当前被处理对象的一行理论。在 `each` 方法内部，`this` 的用法可以通过 `each` 方法的工作方式来更好地理解。`each` 方法会遍历第一个参数指定的元素中的每个组件。该插件的预期用法是通过在表单元素上调用插件来验证表单元素。因此，遍历表单元素中找到的输入元素，将为你提供对单个输入元素的引用。当我们编写 `check(jQuery(this))` 时，实际上是在引用输入元素（它恰好是当前被处理的对象，因此，一行理论再次成立！）。

## 使用示例

如果你想要一个如何使用该插件测试功能的示例，我们已为你准备了一个。HTML 部分将简单到只需编写一个 HTML 表单，如下所示。

```html
<form id="capture-data">
  <input type="text" name="name" />
  <input type="text" name="email" />
  <input type="text" name="phone" />
  <input type="submit" value="Send" />
</form>
```

假设你已经拥有了该插件（可能是通过在同一个 HTML 文件中编写代码，或者包含编写了插件的外部 JavaScript 文件），该插件的使用方式如下：

```javascript
$('#capture-data').submit(function (event) {
  if (!event)
    event = window.event;
  event.preventDefault();
  if ($(this).validate() === false) {
    alert('There was an error, Please check browser console for details');
    return false;
  }
  var data = $(this).serialize();
  alert(data); // This can be replaced by some other and useful activity
});
```

在这里，我们遵循了贯穿本书所有事件处理代码编写所共有的习惯。我们将验证表单输入的功能绑定到了`form`元素的`submit`事件上。由于按下提交按钮时会触发表单提交，我们通过在事件（或`window.event`）对象上调用`preventDefault`方法来阻止了默认操作的发生。一旦插件方法`validate()`返回某个值，我们检查它是否为false。如果返回的值是false，我们会向浏览器显示一个警告消息，然后退出函数。在另一种情况下，即条件未满足时，我们使用jQuery框架中提供的`serialize`方法，将表单数据收集到单个查询字符串中。根据业务需求，可以对收集到的数据执行一些有用的操作，例如将其发送到某个URL。

**注意**

我们使用了`jQuery`来代替常用的符号`$`来编写插件。这样做是为了避免jQuery引用与使用`$`符号的其他（以及可能的）框架发生冲突。我们在第2章的冲突解决部分对此进行了解释。保留引用的另一种方法是使用自执行匿名函数，如下所示：

```javascript
(function( $ ){
  $.fn.validate = function(inputOption) {
    // The plugin logic
  };
})( jQuery );
```

### 创建手风琴插件

在开始我们的手风琴插件之前，我们先讨论一下什么是手风琴以及它是如何工作的。手风琴是一种可折叠的内容面板，用于在空间不足的情况下呈现信息。当你点击面板时，它会展开/折叠。当需要在狭小空间内展示大量信息时，手风琴非常有用。例如，你可能有一个常见问题解答（F.A.Q.）页面，上面有很多问题和答案，无法在一页上全部显示，即使设法显示出来，用户也很难浏览。手风琴能根据用户导航的需求，提供更好的体验。用户可以点击标题查看详细信息，而其他部分则保持隐藏。

**提示**

你可能还记得在第6章中尝试创建手风琴时的情景。

手风琴很容易创建，但你必须注意以下几点，如下所列：

- 你必须检查面板是展开的还是折叠的。如果它已展开，那么你必须编写代码来折叠它；如果它已折叠，你必须展开它。
- 如果有任何同级面板已被展开，则必须折叠它。
- 折叠时，你可以提供效果，例如向下滑动/向上滑动、淡入/淡出、动画，或者你也可以使用简单的显示和隐藏功能。

现在是时候制作另一个插件了，这次是一个新的手风琴插件。你已经知道了创建插件的基础知识，因为我们在上一节中制作了一个表单验证插件。那么，继续深入，我们将创建一个基本的HTML页面，其中包含来自Google服务器的jQuery库、一个手风琴脚本和一个CSS样式表。

以下是我们将要使用的HTML代码：

```html
<html>
<head>
<title>Accordion Plugin Example - Chapter 9 | Practical jQuery</title>
<script type="text/javascript" src="https://ajax.googleapis.com/ajax/libs/jquery/1.5/jquery.min.js"></script>
<script type="text/javascript" src="jquery.accordion.js"></script>
<link rel="stylesheet" type="text/css" href="accordion.css" />
<script type="text/javascript">
$(document).ready(function() {
  $(".accordion").accordion();
});
</script>
</head>
<body>
<ul class="accordion">
  <li><a href="#" class="accordionTitle">ICC Cricket World Cup 2015 Teams</a>
    <div class="wc15content">
      <ul>
        <li><a href="#">INDIA</a></li>
        <li><a href="#">SOUTH AFRICA</a></li>
        <li><a href="#">SRI LANKA</a></li>
        <li><a href="#">ENGLAND</a></li>
        <li><a href="#">NEW ZEALAND</a></li>
        <li><a href="#">PAKISTAN</a></li>
        <li><a href="#">WEST INDIES</a></li>
        <li><a href="#">BANGLADESH</a></li>
        <li><a href="#">ZIMBABWE</a></li>
        <li><a href="#">AFGHANISTAN</a></li>
        <li><a href="#">IRELAND</a></li>
      </ul>
    </div>
  </li>
  <li><a href="#" class="accordionTitle">Pool A Teams</a>
    <div class="wc15content">
      <ul>
        <li><a href="#">New Zealand</a></li>
        <li><a href="#">Australia</a></li>
        <li><a href="#">Bangladesh</a></li>
        <li><a href="#">Sri Lanka</a></li>
        <li><a href="#">England    </a></li>
        <li><a href="#">Afghanistan</a></li>
        <li><a href="#">Scotland</a></li>
      </ul>
    </div>
  </li>
  <li><a href="#" class="accordionTitle">Pool B Teams</a>
    <div class="wc15content">
      <ul>
        <li><a href="#">India</a></li>
        <li><a href="#">South Africa</a></li>
        <li><a href="#">Pakistan</a></li>
        <li><a href="#">Ireland    </a></li>
        <li><a href="#">West Indies</a></li>
        <li><a href="#">Zimbabwe</a></li>
        <li><a href="#">United Arab Emirates</a></li>
      </ul>
    </div>
  </li>
</ul>
</body>
</html>
```

接下来是我们将使用的CSS代码。我们将CSS放在一个名为`accordion.css`的文件中，并保存在同一目录下。

```css
body { font-family: Arial, verdana, tahoma; font-size: 13px; }
.accordion,.accordion ul {
  list-style:none;
  margin:0;
  padding:0;
}
.accordion li {
  background:#cc9900;
  float:left;
  width:100%;
  margin-bottom:4px;
}
.accordion li a {
  display:block;
  font-weight:bold;
  color:#fff;
  padding:10px 10px 9px;
  text-decoration: none;
}
.accordion li .content { display: none; }
.accordion li li {
  background:#222 ;
  border-bottom:1px solid #cc9900;
  margin:0;
  float:none;
  width:auto;
  color: #fff;
}
.accordion li li a {
  color:#cc9900;
  font-weight:normal;
  height: 15px;
  line-height: 15px;
  margin-left: 10px;
  text-decoration: none;
}
```

`.accordion li li.active,`

`.accordion li li:hover {`

`background:#e6ac00;`

}`

`.accordion li li.active a,`

`.accordion li li:hover a {`

`font-weight:800;`

`color:#fff;`

}`

最后，我们来编写插件的代码。我们创建了一个与插件同名的文件，但保持同名并非强制要求。按照标准，我们创建了一个名为 `jquery.accordion.js` 的文件，它将成为我们插件工作的主文件。

要启动插件，我们使用了以下代码：

```javascript
(function($){
    $.fn.accordion = function(options) {
        // 插件代码将写在这里
    };
})(jQuery);
```

如果你注意到了，我们给了一个函数名，它将用于调用插件。我们还设置了 `function(options)`，这将允许我们为插件指定一些选项。

现在我们使用代码来设置选项。其工作原理是先设定一些默认值，然后使用 jQuery 的 `extend` 函数将传入的任何选项合并到默认数组中。

```javascript
var defaults = {
    aTlt: 'accordionTitle',
    aCnt: 'wc15content',
    active: 'opened'
};
// 使用 extend 方法合并内容
var settings = $.extend({}, defaults, options);
```

我们使用了 jQuery 的 `extend` 方法，该方法用于将一个对象的内容合并到 jQuery 原型上，以提供新的 jQuery 实例方法。

接下来的代码将隐藏所有内容面板（如果它们尚未隐藏的话）。

```javascript
$(document).ready(function() {
    // 隐藏所有内容面板
    $('.'+settings.aCnt).hide();
    $('.'+settings.aTlt).each(function() {
        if($(this).hasClass(settings.active))
        {
            $(this).siblings('.'+settings.aCnt)
            .addClass(settings.active)
            .slideDown();
        }
    });
});
```

接下来是加载时运行的代码，它通过隐藏所有内容来设置列表，使其准备好成为手风琴菜单。需要注意的一点是，我们如何引用前一段代码中的 `settings` 变量。这允许插件运行默认值或传入的参数。

```javascript
$('.'+settings.aTlt).click(function() {
    // 被点击按钮的对象
    var obj = $(this);
    //console.log(obj);
    // 这里我们检查是否点击了当前活动选项卡
    var slide = true;
    if(obj.hasClass('opened'))
    {
        slide = false;
    }
    // 这里我们关闭所有当前元素
    $('.'+settings.aCnt).slideUp().removeClass(settings.active);
    $('.'+settings.aTlt).removeClass(settings.active);
    // 检查是否仍应滑动
    if(slide)
    {
        // 这里我们将点击的按钮设为活动并展开
        obj.addClass(settings.active);
        obj.siblings('.'+settings.aCnt).addClass(settings.active).slideDown();
    }
    return false;
});
```

是的，你已经全部写完，并且知道可以传入选项。例如，像这样启动插件：

```javascript
$('.accordion').accordion({
    'aTlt' : 'accordion_button',
    'aCnt' : 'accordion_content',
    'active' : 'accordion_active'
});
```

通过这样做，你可以将所有引用中的 `'aTlt'` 更改为 `'accordion_button'`，`'aCnt'` 更改为 `'accordion_content'`，`'opened'` 更改为 `'accordion_active'`。

如果你一次性展示全部代码，它将如下所示：

```javascript
(function($){
    // 这里我们给出了函数名
    $.fn.accordion = function(options) {
        // 这里我们设置一些默认值
        var defaults = {
            aTlt: 'accordionTitle',
            aCnt: 'wc15content',
            active: 'opened'
        };
        // 使用 extend 方法合并内容
        var settings = $.extend({}, defaults, options);
        $(document).ready(function() {
            // 隐藏所有内容面板
            $('.'+settings.aCnt).hide();
            $('.'+settings.aTlt).each(function() {
                if($(this).hasClass(settings.active))
                {
                    $(this).siblings('.'+settings.aCnt)
                    .addClass(settings.active)
                    .slideDown();
                }
            });
        });
        // 这里我们检查点击事件
        $('.'+settings.aTlt).click(function() {
            // 被点击按钮的对象
            var obj = $(this);
            //console.log(obj);
            // 这里我们检查是否点击了当前活动选项卡
            var slide = true;
            if(obj.hasClass('opened'))
            {
                slide = false;
            }
            // 这里我们关闭所有当前元素
            $('.'+settings.aCnt).slideUp().removeClass(settings.active);
            $('.'+settings.aTlt).removeClass(settings.active);
            // 检查是否仍应滑动
            if(slide)
            {
                // 这里我们将点击的按钮设为活动并展开
                obj.addClass(settings.active);
                obj.siblings('.'+settings.aCnt).addClass(settings.active).slideDown();
            }
            return false;
        });
    };
})(jQuery);
```

图 9-1 展示了手风琴菜单的运行效果。

![A978-1-4842-0787-1_9_Fig1_HTML.jpg](img/A978-1-4842-0787-1_9_Fig1_HTML.jpg)

图 9-1. 手风琴菜单运行效果

你也可以从 GitHub 获取插件代码：[`github.com/mukund/accordion-plugin`](https://github.com/mukund/accordion-plugin)

### 本章小结

本章带你走过了软件工程中被称为“可重用性”的道路。你了解了什么是插件。你还通过阅读构成插件的核心组件，学会了如何编写一个插件。本章为你提供了在插件开发生命周期中应考虑的各个方面。通过查看两个既基础又日常实用的插件，你直接了解了插件是如何工作的。在下一章中，我们将通过提供一些常用插件的示例，带你了解插件的使用，这些示例也展示了 jQuery 在解决 Web 开发问题方面的实用程度。