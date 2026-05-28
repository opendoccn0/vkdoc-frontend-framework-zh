# 三、JSX 基础

Electronic supplementary material The online version of this chapter (doi:[10.​1007/​978-1-4842-1245-5_​3](http://dx.doi.org/10.1007/978-1-4842-1245-5_3)) contains supplementary material, which is available to authorized users.

在第一章中，您了解了为什么应该使用 React，以及 React 带来的好处。第二章展示了 React 的重要核心功能，以及如何利用 React 的内部 API—`ReactElements`和`ReactComponents`—来理解如何构建一个功能强大的 React 应用。

在这些章节的每一章中，JSX 都被展示或至少被提及。JSX 并不需要使用 React，但是它可以使组件的创作更加容易。JSX 允许您创建 JavaScript 对象，这些对象要么是 DOM 元素，要么是来自类似 XML 的语法的`ReactComponents`。本章将展示 JSX 能做什么，以及如何在 React 应用中利用它。

## 为什么使用 JSX 而不是传统的 JavaScript？

你现在明白了，JSX 并不需要编写好的 React 代码。然而，这是一种普遍接受的写 React 的方式。之所以如此，正是因为这个或这些原因，你可能想用 JSX 而不是普通的 JavaScript 来编写你的 React 代码。

首先，JSX 有着开发人员和设计人员喜欢的熟悉的外观和感觉。它的结构类似于 XML，或者更恰当地说，类似于 HTML。这意味着您可以像构建 HTML 一样构建 React 代码。这不是一个新概念。能够从 JavaScript 呈现应用，同时保持类似 HTML 的文档的布局和结构，这是当今 web 上几乎所有模板语言的基础。

第二，JSX 仍然是 JavaScript。可能看起来不是这样，但是 JSX 是通过 JSX 编译器编译的，无论是在构建时还是在浏览器开发期间，它都将一切转换为可维护的 React JavaScript。JSX 带来的是一种不那么冗长的方式来做你无论如何都要写的相同的 JavaScript。

最后，引用脸书页面为 JSX 起草的官方规范作为 ECMAScript 的扩展，它定义了这种规范的目的:

> ... is to define a concise and familiar syntax to define a tree structure with attributes. A universal but well-defined grammar enables an independent parser and grammar highlighting community to conform to a single specification. Embedding a new grammar into an existing language is a risk. Other grammar implementers or existing languages may introduce another incompatible grammar extension. Through an independent specification, we make it easier for other implementers of grammar extension to consider JSX when designing their own grammar. This will hopefully allow various new grammar extensions to coexist. Our aim is to require minimum grammar space while keeping grammar concise and familiar. This opens the door for other expansion. This specification does not attempt to conform to any XML or HTML specification. JSX is designed as an ECMAScript feature, and the similarity with XML is just for familiarity.

[`https://facebook.github.io/jsx/`](https://facebook.github.io/jsx/)

需要注意的是，脸书并不打算在 ECMAScript 本身中实现 JSX，而是利用这个文档来提议将 JSX 作为一个扩展。但是调用 ECMAScript 主体会导致一个问题，即您是否应该接受已经在 ES6 中实现的模板文字。这是一个有效的论点，但是如果你检查下面的例子，清单 3-1 和 3-2 ，你会看到简洁的 JSX 语法的好处。

Listing 3-1. Template Literals

```
var box = jsx`
<${Box}>
${`
shouldShowAnswer(user) ?
jsx`<${Answer} value=${false}>no</${Answer}>` :
jsx`
<${Box.Comment}>
Text Content
</${Box.Comment}>
`}
</${Box}>
`
```

# JSX 详解

## 使用 JSX 变压器

在前一章中，您简要地学习了如何在浏览器或文本编辑器中启动和运行 React。这一节将提供更多关于如何着手建立一个可以利用 JSX 转换器的开发环境的细节。

可以简单地通过 [`https://facebook.github.io/react/docs/getting-started.html`](https://facebook.github.io/react/docs/getting-started.html) 访问 React 网站，并转到他们的“React JSFiddle”链接。这将允许您在浏览器中使用 React 和 JSX。如果您不想建立一个成熟的开发环境，这是一个很好的方法来学习本书中的例子。

另一种方法是将 React 和 JSX 转换器脚本集成到一个 HTML 文件中，您将利用该文件来开发 React 应用。一种方法是从 React 网站下载 React 和 JSX 变压器，或者从脸书 CDN 链接。这种方法非常适合开发，但是由于包含它会在客户端产生额外的脚本和处理，建议您在进入生产环境之前预编译您的 JSX。

```html
<script src="https://fb.me/react-0.13.2.js"></script>
<script src="https://fb.me/JSXTransformer-0.13.2.js"></script>
```

当然，还有其他方法来建立一个环境。你需要在你的机器上安装`Node.js`和`npm`。

首先，要获得 JSX 工具，你只需要安装来自`npm`的`react-tools`包。

```bash
npm install –g react-tools
```

然后，您可以观察任何填充有`*.jsx`文件的目录，并将它们输出到编译后的 JavaScript 目录，如下所示。这将查看`src`目录并输出到`build`目录。

```bash
jsx --watch src/ build/
```

另一种方式，也允许 ES6 模块和组件的简单传输，是利用几个`npm`包和一个`Node.js`实用程序来动态观察变化和传输。

为了开始这个设置，您需要通过`npm`安装一些全局工具。首先是 browserify，这是一个允许你在浏览器环境中使用 CommonJS `require("module")`语法的工具，不在`Node.js`之内。除了 browserify 之外，您还可以利用 watchify 来查看目录或文件，并使用一个名为 babel 的模块对其进行转换。Babel 是一个模块，它可以转换你用 ES6 写的任何东西，并使它与 ECMAScript 第 5 版(ES5)语法兼容。Babel 还会将 JSX 转换成合适的 JavaScript。下面的代码概述了完成此任务所需的命令。

```bash
# first you need to globally acquire browserify, watchify, and babel
npm install –g browserify watchify babel

# next in the directory in which you wish to develop your application
npm install react browserify watchify babelify --save-dev
```

现在您已经有了工具链，它将允许您创建您的`.jsx`文件，并在浏览器中将它们呈现为完整的 JavaScript 和 React 组件。为此，您可以创建一个`src`和一个`dist`目录，其中`src`目录将保存您的 JSX 文件。对于这个例子，假设有一个名为`app.jsx`的文件。这将编译成一个位于`dist`文件夹中的`bundle.js`文件。要指示 watchify 和 babelify 将 JSX 文件转换成`bundle.js`，命令应该如下。

```bash
watchify –t babelify ./src/app.jsx –o ./dist/bundle.js –v
```

这里您调用 watchify，它将监视一个文件并使用 babel (babelify)转换来转换(`-t`)该文件。下一个参数是要转换的源文件，后跟输出(`-o`)文件和目标目录和文件(`bundle.js`)。`–v`标志表示冗长，因此每次输入文件(`app.jsx`)被更改时，您将在控制台中看到转换的输出。这将看起来像下面这样:

```
624227 bytes written to ./dist/bundle.js (0.29 seconds)
624227 bytes written to ./dist/bundle.js (0.18 seconds)
624183 bytes written to ./dist/bundle.js (0.32 seconds)
```

然后，您可以创建一个包含对`bundle.js`的引用的 HTML 文件，该文件将包含 React 的 JavaScript 和转换后的 JSX。

```html
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<title>Introduction to React<title>
</head>
<body>
<div id="container"></div>
<script src="dist/bundle.js"></script>
</body>
</html>
```

> **Note**
> 使用 babelify 将您的 JSX 转换成 JavaScript 并不是唯一的方法。事实上，还有许多其他解决方案可供您使用，包括但不限于 gulp-jsx ( [`https://github.com/alexmingoia/gulp-jsx`](https://github.com/alexmingoia/gulp-jsx) )和 react fy([`https://github.com/andreypopp/reactify`](https://github.com/andreypopp/reactify))。如果本节概述的方法不适合您的工作流，您应该能够找到适合您的工作流的工具。

## JSX 如何将类似 XML 的语法转换成有效的 JavaScript

对于 JSX 如何能够采用类似 XML 的语法并将其转换为用于生成 React 元素和组件的 JavaScript，最基本的解释是，它只是扫描类似 XML 的结构，并用 JavaScript 中所需的函数替换标签。

您将看到几个示例，展示如何将 JSX 的一个片段转换成适当的 JavaScript，以便在 React 应用中使用。清单 3-3 显示了一个简单的“Hello World”应用。

**Listing 3-3. Original JSX Version of a Simple Hello World Application**

```jsx
var Hello = React.createClass({
  render: function() {
    return <div>Hello {this.props.name}</div>;
  }
});

React.render(<Hello name="World" />, document.getElementById('container'));
```

在这个例子中，您可以看到 JSX 创建了一个`div`元素，该元素还保存了对`this.props.name`属性的引用。这些都包含在一个叫做`Hello`的组件中。稍后在应用中，您调用`Hello`组件上的`React.render()`，将`"World"`的值传递给`name`属性，该属性将成为`this.props.name`。清单 3-4 展示了在 React JSX 转换器将这种类似 XML 的语法转换成 JavaScript 之后，它会转换成什么。

**Listing 3-4. Post-JSX Transformation of the Hello World Example**

```javascript
var Hello = React.createClass({displayName: "Hello",
  render: function() {
    return React.createElement("div", null, "Hello ", this.props.name);
  }
});

React.render(React.createElement(Hello, {name: "World"}), document.getElementById('container'));
```

首先，请注意，在这个简单的例子中，这两个例子与一个可能比另一个更受青睐的方式没有什么不同。后 JSX 时代的源阅读方式多了一点冗长。需要指出的是，有一个自动注入的`displayName`。只有当您在创建 React 组件时还没有在您的`ReactComponent`规范上设置这个属性时，才会发生这种情况。它通过检查组件对象的每个属性并检查`displayName`的值是否存在来实现这一点。如果没有，它会将`displayName`附加到组件上，正如您在示例中看到的。

这个组件的另一个值得注意的地方是 JSX 语法如何被分解成一个`ReactElement`的实际结构。这就是 JSX 转换器采用类似 XML 的结构的地方

```jsx
<div>Hello {this.props.name}</div>
```

并把它变成一个 JavaScript 函数:

```javascript
React.createElement("div", null, "Hello ", this.props.name);
```

在前一章中，`React.createElement`的细节表明它至少接受一个参数、一个类型和几个可选参数。在这种情况下，类型是一个`div`，一个`null`对象指定了对象的任何属性。那么孩子的`"Hello"`文本就会变成`div`元素的`innerHTML`。属性，具体来说就是`this.props.name`，也是通过的。这都是在 JSX 转换器代码中处理的，目标是构建一个表示元素功能 JavaScript 的字符串。它的源代码读起来很有趣，所以如果您愿意通读 transformer 源代码，就可以对转换的工作有所了解。

转换的主要思想是考虑到一切，并智能地编译表示 JSX 组件的 JavaScript 版本的字符串。这个例子的另一个被转换的部分是最终的渲染，它来自于:

```jsx
<Hello name="World" />
```

对此:

```javascript
React.createElement(Hello, {name: "World"})
```

对您来说，这似乎与发生在您的`div`元素上的转换相同，但是不同之处在于，在这种情况下，有一个非空的 property 对象表示`name`属性。这就是来自`Hello`组件的`this.props.name`的来源。当调用`React.render()`时，它是元素上的一个直接属性。您会看到有一个逻辑过程，其中这些 JSX 元素被解析，然后被重新构建成有效的 JavaScript，React 可以利用它将组件安装到页面上。这只是一个微不足道的例子。接下来，您将看到当您开始将 JSX 元素嵌套在一起时会发生什么。

为了展示嵌套的自定义`ReactComponents`是如何从 JSX 转换到 JavaScript 的，现在您将在清单 3-5 中看到一个同样的“Hello World”问候的复杂示例。

**Listing 3-5. Hello World Greeting**

```jsx
var GreetingComponent = React.createClass({
  render: function() {
    return <div>Hello {this.props.name}</div>;
  }
});

var GenericComponent = React.createClass({
  render: function() {
    return <GreetingComponent name={this.props.name} />;
  }
});

React.render(<GenericComponent name="World" />, document.getElementById('container'));
```

在这里你可以看到一个`GenericComponent`，它只是一个容器`div`，用来容纳另一个组件`GreetingComponent`。通过调用一个属性来呈现`GenericComponent`，类似于前面例子中的`Hello`组件。然而，这里有一个第二层`ReactComponent`，它将`this.props.name`作为属性传递给它的子元素。自然，你不会想在现实世界中制作这样的界面，但是你也不会从事制作组件的工作。你可以假设这只是一个展示 JSX 如何传输嵌套组件的例子。JSX 变换的结果如清单 3-6 所示。

**Listing 3-6. JSX Transform of GenericComponent**

```javascript
var GreetingComponent = React.createClass({displayName: "GreetingComponent",
  render: function() {
    return React.createElement("div", null, "Hello ", this.props.name);
  }
});

var GenericComponent = React.createClass({displayName: "GenericComponent",
  render: function() {
    return React.createElement(GreetingComponent, {name: this.props.name});
  }
});

React.render(React.createElement(GenericComponent, {name: "World"}), document.getElementById('container'));
```

乍一看，这与无关紧要的 Hello World 示例的转换没有太大的不同，但是经过更仔细的研究，您会发现这里有更多的东西可以帮助您更好地理解 JSX。对于这个例子，您可以从检查`React.render()`函数调用开始，它转换如下内容:

```jsx
<GenericComponent name="World" />
```

变成这样:

```javascript
React.createElement(GenericComponent, {name: "World"})
```

这正是在 Hello World 示例中创建`Hello`组件时发生的事情，其中`name`属性被转换成一个要传递给`GenericComponent`的属性。这种分歧出现在下一个层次，在这个层次中，`GenericComponent`被创建并引用`GreetingComponent`，从而将`name`属性直接传递给`GreetingComponent`。

```jsx
<GreetingComponent name={this.props.name} />
```

这展示了如何处理一个属性并将其传递给子元素。从`GenericComponent`的顶级属性开始，您可以使用`this.props`将该属性传递给子元素`GreetingComponent`。看到`GreetingComponent`被创建也很重要，就像任何其他的`ReactComponent`或 HTML 标签一样，在 React 组件结构中嵌套组件和嵌套 HTML 标签没有什么本质上的特殊。

与普通的 HTML 标签相比，关于`ReactComponents`需要注意的一点是，按照惯例，React 使用大写字母作为组件名称的开头，小写字母作为 HTML 标签的开头。

有时候你需要一个设计更巧妙的界面，即使是最简单的表单也是以结构化的方式构建的。在 JSX 中，您可以通过创建每个组件，然后根据添加到作用域中的变量的嵌套来构建层次结构，例如当您创建一个带有嵌套标签和输入的表单时。虽然这种方法工作得很好，但是它确实有一些限制，并且在为属于同一分组的项目创建单独的组件变量名时可能没有必要。在这种情况下，表单是作为父表单`FormComponent`的一部分构建的。好消息是，React 知道这是不必要的，并允许您创作与父组件同名的组件。在清单 3-7 中，您将看到一个`FormComponent`名称空间的创建，其中嵌套了多个相关组件。然后利用组件别名对其进行渲染，然后为渲染对组件命名空间。

**Listing 3-7. Creating FormComponent**

```jsx
var React = require("react");

var FormComponent = React.createClass({
  render: function() {
    return <form>{this.props.children}</form>;
  }
});

FormComponent.Row = React.createClass({
  render: function() {
    return <fieldset>{this.props.children}</fieldset>;
  }
});

FormComponent.Label = React.createClass({
  render: function() {
    return <label htmlFor={this.props.for}>{this.props.text}{this.props.children}</label>;
  }
});

FormComponent.Input = React.createClass({
  render: function() {
    return <input type={this.props.type} id={this.props.id} />;
  }
});

var Form = FormComponent;

var App = (
  <Form>
    <Form.Row>
      <Form.Label text="label" for="txt">
        <Form.Input id="txt" type="text" />
      </Form.Label>
    </Form.Row>
    <Form.Row>
      <Form.Label text="label" for="chx">
        <Form.Input id="chx" type="checkbox" />
      </Form.Label>
    </Form.Row>
  </Form>
);

React.render(App, document.getElementById("container"));
```

一旦 JSX 被转换成 JavaScript，就会得到清单 3-8 中所示的例子。

**Listing 3-8. JSX Transformed for the FormComponent**

```javascript
var React = require("react");

var FormComponent = React.createClass({
  displayName: "FormComponent",
  render: function render() {
    return React.createElement(
      "form",
      null,
      this.props.children
    );
  }
});

FormComponent.Row = React.createClass({
  displayName: "Row",
  render: function render() {
    return React.createElement(
      "fieldset",
      null,
      this.props.children
    );
  }
});

FormComponent.Label = React.createClass({
  displayName: "Label",
  render: function render() {
    return React.createElement(
      "label",
      { htmlFor: this.props["for"] },
      this.props.text,
      this.props.children
    );
  }
});

FormComponent.Input = React.createClass({
  displayName: "Input",
  render: function render() {
    return React.createElement("input", { type: this.props.type, id: this.props.id });
  }
});

var Form = FormComponent;

var App = React.createElement(
  Form,
  null,
  React.createElement(
    Form.Row,
    null,
    React.createElement(
      Form.Label,
      { text: "label", "for": "txt" },
      React.createElement(Form.Input, { id: "txt", type: "text" })
    )
  ),
  React.createElement(
    Form.Row,
    null,
    React.createElement(
      Form.Label,
      { text: "label", "for": "chx" },
      React.createElement(Form.Input, { id: "chx", type: "checkbox" })
    )
  )
);

React.render(App, document.getElementById("container"));
```

从这个例子中可以学到很多东西，不仅仅是嵌套和命名空间，还有 React 如何传递`this.props.children`中的 children 元素。需要注意的是，当您处理嵌套元素时，您需要在前一个元素的 JSX 中保存对它们的引用。如果您要创建一个如下所示的`FormComponent`元素，它将永远不会包含嵌套的子元素。

```jsx
var FormComponent = React.createComponent({
  render: function() {
    return <form></form>;
  }
});
```

在本例中，即使您已经将呈现设置为如下例所示，它仍然只返回表单，因为没有对元素的子元素的引用。

```jsx
<FormComponent>
  <FormRow />
</FormComponent>
```

正如您在正确的示例中看到的，有一种简单的方法可以使用`this.props.children`让这些元素正确嵌套:

```jsx
var FormComponent = React.createClass({
  render: function() {
    return <form>{this.props.children}</form>
  }
});
```

一旦您有能力传递子组件，您就可以像清单 3-9 所示那样构建您的 React 应用组件。所有的嵌套都将如您所期望的那样工作。

**Listing 3-9. Passing Children**

```jsx
var App = (
  <Form>
    <Form.Row>
      <Form.Label text="label" for="txt">
        <Form.Input id="txt" type="text" />
      </Form.Label>
    </Form.Row>
    <Form.Row>
      <Form.Label text="label" for="chx">
        <Form.Input id="chx" type="checkbox" />
      </Form.Label>
    </Form.Row>
  </Form>
);
```

## JSX 的传播属性和其他注意事项

到目前为止，您可能已经意识到 JSX 本质上是 React 和编写 React 组件的定制模板引擎。它使编写和构建应用变得更加容易，并允许团队的所有成员更容易访问用户界面的代码。本节概述了在 React 中使用 JSX 时的一些模板注意事项以及其他一些特殊特征。

扩展属性是一个源自 ES6 阵列和 ES7 规范早期工作的概念。它们在 React 的 JSX 代码中扮演了一个有趣的角色，因为它们允许您添加最初编写组件时可能不知道的属性。对于本例，假设您的普通 Hello World 应用接受参数名，现在需要在问候语后添加一条自定义消息。在这种情况下，您可以添加另一个命名参数`message`，它将像`name`属性一样被使用，或者您可以利用 spread 属性并创建一个包含`name`和`message`的 greeting 对象。清单 3-10 显示了这在实践中的样子。

**Listing 3-10. Using Spread Attributes**

```jsx
var greeting = {
  name: "World",
  message: "all your base are belong to us"
};

var Hello = React.createClass({
  render: function() {
    return <div>Hello {this.props.name}, {this.props.greeting}</div>;
  }
});

React.render(<Hello {...greeting} />, document.getElementById("container"));
```

您可以看到，您现在使用了三个点和一个对象的名称来表示扩展属性，而不是在`render`函数中的组件上命名的属性。则附加到该对象的每个属性都可以在组件中访问。`this.props.name`和`this.props.greeting`正在 JSX 组件中使用。

清单 3-11 显示了同一应用的另一个版本。这次请注意，它是在 ES6 中创作的，来自 JSX 组件的 JavaScript 输出略有不同。它比使用`React.createClass`创作的组件更加冗长。

**Listing 3-11. Spread Attributes with ES6**

```jsx
var greeting = {}
greeting.name = "World";
greeting.message = "All your base are belong to us.";

class Hello extends React.Component {
  render() {
    return (
      <div>Hello {this.props.name}, {this.props.message}</div>
    );
  }
}

React.render(<Hello {...greeting} />, document.getElementById("container"));
```

你可以看到，用 JSX 创建一个简单组件的方式没有太大的不同。清单 3-12 显示了来自 ES6 模块的 JSX 变换的实际结果看起来略有不同。

**Listing 3-12. Transform of the Component**

```javascript
var greeting = {};
greeting.name = "World";
greeting.message = "All your base are belong to us.";

var Hello = (function (_React$Component) {
  function Hello() {
    _classCallCheck(this, Hello);
    if (_React$Component != null) {
      _React$Component.apply(this, arguments);
    }
  }
  _inherits(Hello, _React$Component);
  _createClass(Hello, [{
    key: "render",
    value: function render() {
      return React.createElement(
        "div",
        null,
        "Hello ",
        this.props.name,
        ", ",
        this.props.message
      );
    }
  }]);
  return Hello;
})(React.Component);

React.render(React.createElement(Hello, greeting), document.getElementById("container"));
```

关于传播属性的渲染方式，您可能会注意到令人印象深刻的一点是，转换后的组件中没有内置任何额外的功能来指示属性来自传播属性。

对于每个使用 React 的人来说，这样做的好处可能不是很大，但是您可以看到，这样可以更简洁地向组件添加多个属性，而不是在 JSX 中将每个属性指定为自己的属性。

如果您看一下前面的表单示例，其中每个`HTMLfor`、`id`和`input`类型都是显式声明的。通过利用 spread 属性，您可以看到，如果输入数据来自 API 或 JSON 对象，它可以很容易地被组合到组件中。这显示在清单 3-13 中。

**Listing 3-13. Input Types and Spread Attributes**

```jsx
var input1 = {
  "type": "text",
  "text": "label",
  "id": "txt"
};

var input2 = {
  "type": "checkbox",
  "text": "label",
  "id": "chx"
};

var Form = FormComponent;

var App = (
  <Form>
    <Form.Row>
      <Form.Label {...input1} >
        <Form.Input {...input1} />
      </Form.Label>
    </Form.Row>
    <Form.Row>
      <Form.Label {...input2}>
        <Form.Input {...input2} />
      </Form.Label>
    </Form.Row>
  </Form>
);
```

在使用 JSX 构建 React 应用时，您可能会遇到的一个特殊用例是，如果您想要向组件添加一些逻辑。这类似于 JSX 中的`if-else`或`for`循环。

当呈现像`for`循环这样的项目时，你只需要记住你可以在你的组件的`render`函数中写 JavaScript。清单 3-14 中所示的简单循环示例遍历一个数组，并将列表项添加到一个无序列表中。一旦你意识到你不需要学习任何技巧，渲染就很容易了。

**Listing 3-14. Looping in JSX**

```jsx
class ListItem extends React.Component {
  render() {
    return <li>{this.props.text}</li>;
  }
}

class BigList extends React.Component {
  render() {
    var items = [ "item1", "item2", "item3", "item4" ];
    var formattedItems = [];
    for (var i = 0, ii = items.length; i < ii; i++ ) {
      var textObj = { text: items[i] };
      formattedItems.push(<ListItem {...textObj} />);
    }
    return <ul>{formattedItems}</ul>;
  }
}

React.render(<BigList />, document.getElementById("container"));
```

这个 JSX 接受格式化项的数组，该数组调用`ListItem`组件，并将 spread 属性对象传递给该组件。然后这些被添加到通过`render`函数返回的无序列表中。改造后的 JSX 看起来就像你期望的那样，包括创作时的`for`循环。如清单 3-15 所示。

**Listing 3-15. Transformed JSX for BigList**

```javascript
var ListItem = (function (_React$Component) {
  function ListItem() {
    _classCallCheck(this, ListItem);
    if (_React$Component != null) {
      _React$Component.apply(this, arguments);
    }
  }
  _inherits(ListItem, _React$Component);
  _createClass(ListItem, [{
    key: "render",
    value: function render() {
      return React.createElement(
        "li",
        null,
        this.props.text
      );
    }
  }]);
  return ListItem;
})(React.Component);

var BigList = (function (_React$Component2) {
  function BigList() {
    _classCallCheck(this, BigList);
    if (_React$Component2 != null) {
      _React$Component2.apply(this, arguments);
    }
  }
  _inherits(BigList, _React$Component2);
  _createClass(BigList, [{
    key: "render",
    value: function render() {
      var items = ["item1", "item2", "item3", "item4"];
      var formattedItems = [];
      for (var i = 0, ii = items.length; i < ii; i++) {
        var textObj = { text: items[i] };
        formattedItems.push(React.createElement(ListItem, textObj));
      }
      return React.createElement(
        "ul",
        null,
        formattedItems
      );
    }
  }]);
  return BigList;
})(React.Component);

React.render(React.createElement(BigList, null), document.getElementById("container"));
```

使用模板语言的另一个常见任务是`if-else`语句。在 React 中，这种条件可能以几种方式发生。首先，正如您可能会想到的，您可以在组件的 JavaScript 内处理应用逻辑中的`if`条件，就像您在前面的`for`循环中看到的那样。这将看起来像清单 3-16 ，如果用户没有登录，他们将得到一个“登录”按钮；否则，他们会得到用户的菜单。

**Listing 3-16. Using Conditionals in JSX**

```jsx
var SignIn = React.createClass({
  render: function() {
    return <a href="/signin">Sign In</a>;
  }
});

var UserMenu = React.createClass({
  render: function() {
    return <ul className="usermenu"><li>Item</li><li>Another</li></ul>;
  }
});

var userIsSignedIn = false;

var MainApp = React.createClass({
  render: function() {
    var navElement;
    if (userIsSignedIn) {
      navElement = <UserMenu />;
    } else {
      navElement = <SignIn />;
    }
    return <div>{navElement}</div>;
  }
});

React.render(<MainApp />, document.getElementById("container"));
```

这个例子一旦被转换成适当的 JavaScript，就会如清单 3-17 所示。

**Listing 3-17. Transformed Conditional**

```javascript
var SignIn = React.createClass({
  displayName: "SignIn",
  render: function render() {
    return React.createElement(
      "a",
      { href: "/signin" },
      "Sign In"
    );
  }
});

var UserMenu = React.createClass({
  displayName: "UserMenu",
  render: function render() {
    return React.createElement(
      "ul",
      { className: "usermenu" },
      React.createElement(
        "li",
        null,
        "Item"
      ),
      React.createElement(
        "li",
        null,
        "Another"
      )
    );
  }
});

var userIsSignedIn = false;

var MainApp = React.createClass({
  displayName: "MainApp",
  render: function render() {
    var navElement;
    if (userIsSignedIn) {
      navElement = React.createElement(UserMenu, null);
    } else {
      navElement = React.createElement(SignIn, null);
    }
    return React.createElement(
      "div",
      null,
      navElement
    );
  }
});

React.render(React.createElement(MainApp, null), document.getElementById("container"));
```

总之，您可以使用 JavaScript 来操作您的组件。然而，如果您想将逻辑更紧密地嵌入到组件中，也可以通过在代码中使用三元运算符来实现，如清单 3-18 所示。

**Listing 3-18. Ternary Operators in JSX**

```jsx
var SignIn = React.createClass({
  render: function() {
    return <a href="/signin">Sign In</a>;
  }
});

var UserMenu = React.createClass({
  render: function() {
    return <ul className="usermenu"><li>Item</li><li>Another</li></ul>;
  }
});

var userIsSignedIn = true;

var MainApp = React.createClass({
  render: function() {
    return <div>{ userIsSignedIn ? <UserMenu /> : <SignIn /> }</div>;
  }
});

React.render(<MainApp />, document.getElementById("container"));
```

JSX 变换后的 JavaScript 如清单 3-19 所示。

**Listing 3-19. Ternaries Transformed**

```javascript
var SignIn = React.createClass({
  displayName: "SignIn",
  render: function render() {
    return React.createElement(
      "a",
      { href: "/signin" },
      "Sign In"
    );
  }
});

var UserMenu = React.createClass({
  displayName: "UserMenu",
  render: function render() {
    return React.createElement(
      "ul",
      { className: "usermenu" },
      React.createElement(
        "li",
        null,
        "Item"
      ),
      React.createElement(
        "li",
        null,
        "Another"
      )
    );
  }
});

var userIsSignedIn = true;

var MainApp = React.createClass({
  displayName: "MainApp",
  render: function render() {
    return React.createElement(
      "div",
      null,
      userIsSignedIn ? React.createElement(UserMenu, null) : React.createElement(SignIn, null)
    );
  }
});

React.render(React.createElement(MainApp, null), document.getElementById("container"));
```

## 摘要

在这一章中，你看到了 JSX 的行动。您了解了 JSX 如何将许多人熟悉的类似 XML 的语法转换成 React 在创建组件和构建应用时使用的 JavaScript。

您还看到了如何在构建应用时将 JSX 整合到您的工作流中，或者在您刚刚开发和学习 React 时利用许多工具来整合 JSX。

最后，您不仅看到了它是如何工作的，还看到了几个如何利用 JSX 在 React 应用中构建逻辑模板和嵌套元素的例子。所有这些将有助于您理解下一章发生的事情，届时您将从线框化到最终产品完成完整 React 应用的创建。