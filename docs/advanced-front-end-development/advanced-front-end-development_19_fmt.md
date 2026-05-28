# 8. 为你的应用添加样式

样式是 Web 开发中至关重要的一环，它决定了应用的观感和体验。React 在样式方面提供了灵活性，允许你在传统 CSS、CSS-in-JS 库以及 Tailwind 或 Bootstrap 等框架之间进行选择。在本章中，我们将探讨为 React 应用设置样式的各种技术、它们的优缺点，以及构建干净、可维护且响应式 UI 的最佳实践。

## 样式在 React 应用中的重要性

在 React 中，样式不仅仅是让应用看起来美观——它在塑造整体**用户体验**和确保所有用户的可访问性方面发挥着关键作用。在现代 Web 开发中，美学和功能是相辅相成的。一个设计精良、视觉吸引人的应用能够有效吸引用户、鼓励互动，并确保你的产品在竞争中脱颖而出。同时，直观的设计和恰当的样式使导航无缝衔接，减少认知负荷，让用户能够高效地完成任务。

一个样式良好的 React 应用的基本特征是它的**直观性**。直观的样式确保用户可以轻松地与你的应用进行交互，设计选择自然而然地符合用户的期望。例如，按钮明显可点击、链接适当突出显示、表单输入有清晰的焦点指示器。用户永远不应该猜测在哪里点击或如何导航应用。

此外，执行良好的样式能增强应用的**视觉吸引力**，保持用户的参与度。精心选择的配色方案、字体样式和间距营造出和谐统一的观感，使你的应用不仅功能强大，而且使用起来令人愉悦。当美学与品牌标识和内容相契合时，它能唤起用户更强的情感联系，从而提高用户留存率和满意度。

另一个关键因素是**响应式设计**。在当今的数字环境中，用户通过从台式机、平板电脑到智能手机的各种设备访问应用，样式必须无缝适应不同的屏幕尺寸和分辨率。响应式设计技术，如弹性网格、CSS 媒体查询和相对单位（例如百分比和 `rem`），可确保你的应用在所有设备上保持可用性和视觉一致性。React 应用通常利用 `styled-components`、`CSS-in-JS` 等库或 `Bootstrap` 和 `Tailwind CSS` 等框架来轻松实现响应式。

值得注意的是，样式也直接影响**可访问性**。一个样式良好的应用会考虑到有视力障碍或其他残疾的用户，确保他们能够有效地与内容进行交互。优先考虑文本和背景颜色的**对比度**对于满足 **Web 内容可访问性指南**标准至关重要，这使得内容对所有用户（包括弱视用户）都清晰可读。使用语义化的 HTML 元素、适当的 ARIA 角色以及键盘导航的可见焦点状态，可以进一步增强可访问性，实现包容性的体验。

最终，React 应用中的样式应该在形式与功能之间取得平衡。虽然美学创造了视觉吸引力，但样式的目的是确保每个与应用交互的用户都能获得清晰、可用和可访问的体验。通过结合响应式技术、可访问性最佳实践和现代样式工具，开发者可以创建引人入胜、用户友好且包容的界面，从而提升其应用的整体质量。

## 使用传统 CSS 添加样式

为 React 应用设置样式最简单、最广为人知的方法之一是使用**传统 CSS**，这涉及将外部样式表链接到组件。通过采用这种方法，开发者可以应用熟悉的 CSS 技术，而无需引入额外的复杂性或依赖关系。传统 CSS 非常适合从传统 Web 开发过渡到 React 的开发者，因为它的样式管理方式与静态 HTML 应用非常相似。

要实现传统 CSS，你首先要在一个 `.css` 文件中定义样式，然后将该文件导入到你的 React 组件中。样式通过类名应用，就像在标准 HTML 中一样。清单 8-1 有效展示了这种方法。

```css
/* App.css */
.header {
  font-size: 2rem;
  color: blue;
}
```

在你的组件中，导入 CSS 文件并将类名应用于所需的元素：

```jsx
// App.js
import './App.css';

const Header = () => {
  return <h1 className="header">Welcome to My App</h1>;
};

export default Header;
```

这里，CSS 文件中的 `header` 类被应用于 `<h1>` 标签，为其设置了 `2rem` 的字体大小和蓝色的 `color`。这种方法将样式和逻辑清晰地分开，为开发者提供了清晰度，并减少了组件内的代码杂乱。

### 使用传统 CSS 的优点

传统 CSS 有几个优势，特别是对于已经精通标准 CSS 技术的开发者而言。第一个主要好处是它的**简单性**——除了链接样式表之外，不需要额外的工具、库或配置。通过将样式集中保存在文件中，开发者可以保持关注点清晰分离，使代码库干净且易于理解。这种方法也非常适合那些不需要 CSS-in-JS 或作用域样式等高级技术来管理样式的 小型项目。

### 使用传统 CSS 的缺点

尽管传统 CSS 提供了简单性，但它也存在局限性，尤其是在大型应用中。一个重大挑战是**类名冲突**的风险。当多个组件共享相同的类名时，可能会发生意外样式覆盖，导致 UI 行为不一致。例如，在多个组件中使用像 `title` 或 `button` 这样的通用名称可能会造成冲突，因为样式可能会意外地影响到无关的元素。

## React 中的内联样式

React 中的内联样式提供了一种直接的方法，可以使用 `style` 属性为元素应用样式。与传统 CSS 不同，React 中的内联样式被定义为**JavaScript 对象**，其中样式属性采用驼峰命名法而非通常的中横线命名法。这使得根据组件内的逻辑或用户交互动态更新样式变得十分便捷。在代码清单 8-2 中，一个简单的按钮使用了内联样式。

```jsx
const Button = () => {
  return (
    <button style={{ backgroundColor: 'blue', color: 'white', padding: '10px', borderRadius: '5px' }}>
      Click Me
    </button>
  );
}
```

在这里，`style` 属性接收一个 JavaScript 对象，其中像 `backgroundColor`、`padding` 和 `borderRadius` 这样的属性以驼峰格式定义。最终呈现的按钮具有蓝色背景、白色文本和圆角。

### 内联样式的优点

内联样式最大的优点之一是**样式被限定在特定组件范围内**。这消除了类名冲突的风险，并使样式明确且局部化到元素上。内联样式对于**动态样式**也特别有用，在这种场景下，样式需要根据特定条件或用户交互而改变。例如，你可以像代码清单 8-3 所示的那样，根据状态变量轻松切换按钮的背景颜色。

```jsx
function DynamicButton() {
  const [isClicked, setIsClicked] = React.useState(false);
  return (
    <button
      style={{ backgroundColor: isClicked ? 'green' : 'red', color: 'white', padding: '10px' }}
      onClick={() => setIsClicked(!isClicked)}
    >
      {isClicked ? 'Clicked' : 'Click Me'}
    </button>
  );
}
```

在这里，当按钮被点击时，背景颜色动态变为绿色，否则保持为红色。内联样式使得管理此类交互式样式变得直观，无需依赖外部样式表。

### 内联样式的缺点

尽管内联样式简单且具有动态能力，但它有明显的局限性。主要缺点之一是**缺乏可复用性**。由于内联样式直接在组件内定义，因此无法跨多个元素或组件共享，导致代码重复和冗余。

此外，在大型应用程序中，内联样式很快就会变得**难以维护**。随着样式属性数量的增加，内联样式对象会使你的组件变得杂乱，降低代码的可读性。在处理需要大量样式的复杂 UI 时，这个问题尤其突出。

## CSS Modules

CSS Modules 是一种强大的 React 组件样式化方法，它支持限定范围的模块化样式，且没有类名冲突的风险。使用 CSS Modules，每个 `.css` 或 `.module.css` 文件都会生成唯一的类名，这些类名仅适用于引入它们的组件，为应用程序的样式化提供了一种清晰且可维护的方式。

### CSS Modules 的工作原理

CSS Module 文件以 `.module.css` 扩展名定义。当样式被导入到 React 组件中时，它们会被构建工具（例如 Webpack）自动转换为**唯一的类名**。这些类名确保样式仅限于该组件，从而防止与其他样式表发生冲突。代码清单 8-4 中的示例演示了如何在 React 项目中实现 CSS Modules。

```css
/* Button.module.css */
.button {
  background-color: blue;
  color: white;
  padding: 10px;
  border-radius: 5px;
  font-size: 16px;
  cursor: pointer;
}
```

在组件中导入并使用模块：

```jsx
// Button.js
import React from 'react';
import styles from './Button.module.css';

function Button() {
  return <button className={styles.button}>Click Me</button>;
}

export default Button;
```

在这个例子中，`Button.module.css` 中定义的 `button` 类作为一个对象 (`styles.button`) 被导入到 `Button` 组件中。当组件被渲染时，React 会生成一个唯一的类名（例如，`Button_button__3Kj4b`），这确保了样式仅适用于这个特定组件。

## CSS Modules 的优点

CSS Modules 的主要优势之一是它们**将样式局部限定**到组件，确保了模块化且无冲突的样式化方法。这在多个开发者可能同时处理不同组件的大型应用程序中尤其有益。通过限定样式范围，你无需遵循严格的类命名约定来避免冲突。

此外，CSS Modules 使你能够**编写干净且语义化的 CSS**，而无需担心手动生成唯一的类名。这有助于维护样式和逻辑的清晰分离，遵循良好的编码实践。另一个显著的优点是 CSS Modules 能与像 **Create React App** 和 **Webpack** 这样的流行构建工具无缝集成。大多数现代 React 设置都已预先配置为支持 CSS Modules，因此开始使用所需的努力极小。

## CSS Modules 的缺点

尽管有诸多好处，CSS Modules 确实需要一个支持它们的构建设置，例如 Webpack 或 Vite。对于不熟悉这些工具的开发者来说，配置项目以启用 CSS Modules 可能存在一个轻微的学习曲线。此外，虽然 CSS Modules 在限定样式范围方面表现出色，但在广泛使用时可能会变得冗长，特别是在具有动态类名或大型样式对象的组件中。

# CSS-in-JS 库

CSS-in-JS 库是一种现代化的 React 应用程序样式化方法，其中样式直接写在 JavaScript 代码中。这些库，例如 **styled-components** 和 **emotion**，使你能够使用 JavaScript 语法定义组件级样式。与传统的 CSS 或 CSS Modules 不同，CSS-in-JS 将样式与逻辑紧密集成，允许实现动态且上下文感知的样式化。

CSS-in-JS 库允许你将样式定义为 JavaScript 变量或模板字面量，然后这些样式会以内联样式或限定范围的类名的形式注入到 DOM 中。这种方法消除了对外部 CSS 文件的需求，并在你的组件内部提供了无缝的样式解决方案。代码清单 8-5 中的示例演示了 **styled-components** 的使用，这是最流行的 CSS-in-JS 库之一。

```javascript
import styled from 'styled-components';
const Button = styled.button`
background-color: blue;
color: white;
padding: 10px;
border-radius: 5px;
font-size: 16px;
cursor: pointer;
&:hover {
background-color: darkblue;
}
`;
const App = () => {
return Click Me;
}
export default App;
```

Listing 8-5 使用 Styled Components

在这个例子中，`Button` 组件直接在 JavaScript 文件中使用 `styled.button` 进行样式化。样式被定义为模板字面量，并包含诸如伪类（例如 `&:hover`）等 CSS 特性以实现动态行为。当组件被渲染时，会自动为 `Button` 生成一个唯一的类名，确保样式保持限定范围且无冲突。

CSS-in-JS 库的主要好处是能够**将样式与逻辑无缝结合**。通过将样式嵌入到组件文件中，你确保了样式逻辑与组件的行为和结构紧密关联。这对于需要高度动态样式的项目尤其有用，例如基于组件状态的主题或条件样式。

## 动态样式

使用 CSS-in-JS，你可以根据 props、状态或主题动态更改样式。例如，代码清单 8-6 演示了使用 CSS-in-JS 实现动态样式。

```javascript
const Button = styled.button`
background-color: ${(props) => (props.primary ? 'blue' : 'gray')};
color: white;
padding: 10px;
`;
function App() {
return (

Primary
Secondary

);
}
```

Listing 8-6 动态 Styled Components

在这里，`primary` 属性动态地决定了按钮的背景颜色，实现了组件级别的自定义。

## 主题化支持

像 `styled-components` 和 `emotion` 这样的库提供了内置的主题化支持，使得在应用程序中管理全局样式和主题变得非常容易。你可以定义一个主题，并使用 `ThemeProvider` 将其传递给组件，如清单 8-7 所示。

```javascript
import { ThemeProvider } from 'styled-components';
const theme = {
colors: {
primary: 'blue',
secondary: 'gray',
},
};
const Button = styled.button`
background-color: ${(props) => props.theme.colors.primary};
color: white;
padding: 10px;
`;
const App = () => {
return (
<ThemeProvider theme={theme}>
<Button>Click Me</Button>
</ThemeProvider>
);
}
```

清单 8-7 使用 ThemeProvider 进行主题化

这种方法能集中管理你的样式，并使它们能够在组件间复用，特别适用于需要浅色/深色模式或一致设计系统的应用程序。`CSS-in-JS` 会自动为组件生成唯一的类名，确保样式不会与应用程序的其他部分冲突，从而消除对命名约定或 `CSS Modules` 等工具的需求。

## 使用预处理器（SCSS/SASS）

像 `SASS` (Syntactically Awesome Style Sheets) 及其更常用的扩展 `SCSS` 这样的预处理器，提供了一种增强的方式来编写 CSS，添加了使样式更强大、可维护和可复用的特性。通过扩展传统 CSS 的能力，预处理器简化了样式编写流程，尤其适用于具有复杂设计需求的大型项目。

虽然 CSS 在基本样式方面表现良好，但它缺乏变量、嵌套、混合宏和函数等使样式更易于管理的特性。`SCSS` 和 `SASS` 填补了这一空白，使你能够编写更清晰、更有组织的样式。`SCSS` 语法与传统 CSS 非常相似，使开发者更容易过渡，而 `SASS` 则提供了更简洁、基于缩进的语法。

### SCSS/SASS 的特性

**变量**：变量允许你定义可复用的值，如颜色、字体或间距，从而方便地在应用程序中保持一致性，如清单 8-8 所示。

```scss
// styles.scss
$primary-color: blue;
$padding: 10px;
.button {
background-color: $primary-color;
color: white;
padding: $padding;
border-radius: 5px;
}
```

清单 8-8 SCSS 中的可复用变量

在这里，变量 `$primary-color` 和 `$padding` 被复用，以确保按钮样式统一。更改单个变量会更新所有使用它的实例，从而减少冗余。

**嵌套**：`SCSS` 允许你在父选择器内嵌套样式，反映 HTML 的结构，并减少重复代码，如清单 8-9 所示。

```scss
// styles.scss
.navbar {
background-color: blue;
ul {
list-style: none;
li {
display: inline-block;
a {
text-decoration: none;
color: white;
&:hover {
color: yellow;
}
}
}
}
}
```

清单 8-9 SCSS 中的嵌套

嵌套语法提高了可读性，并消除了重复输入父类名的需要。在此示例中，锚点 `<a>` 元素的悬停状态被整齐地嵌套在 `.navbar` 类结构中。

**混合宏**：混合宏允许你定义可复用的样式块，并将其包含在多个选择器中。它们支持动态输入，使其非常适用于重复性任务，如清单 8-10 所示。

### 混合宏

```scss
// styles.scss
@mixin button-style($bg-color) {
  background-color: $bg-color;
  color: white;
  padding: 10px;
  border-radius: 5px;
}
.primary-button {
  @include button-style(blue);
}
.secondary-button {
  @include button-style(gray);
}
```
清单 8-10 SCSS 中的混合宏

在这里，`@mixin` 指令定义了一个可复用的按钮样式，而 `@include` 则将该混合宏应用于单个组件，并带有动态背景颜色。

### 函数和运算

`SCSS` 支持数学运算和函数，用于创建动态样式，例如调整颜色、边距或尺寸，如清单 8-11 所示。

```scss
$base-size: 16px;
.header {
  font-size: $base-size * 2; // 32px
}
.button {
  background-color: lighten(blue, 10%);
}
```
清单 8-11 SCSS 中的函数和运算

像 `lighten()` 这样的函数和数学计算简化了在传统 CSS 中需要手动调整的任务。

### 如何在 React 中使用 SCSS/SASS

要在 React 项目中集成 `SCSS/SASS`，你需要使用像 `node-sass` 或 `sass` 这样的工具配置预处理器。通过 npm 安装 `SASS`，将 CSS 文件重命名为 `.scss` 扩展名（例如 `styles.scss`），并将 `SCSS` 文件导入到你的 React 组件中，如清单 8-12 所示。

```bash
npm install sass
```

```jsx
// Button.jsx
import './styles.scss';
const Button = () => {
  return <button>Click Me</button>;
}
export default Button;
```
清单 8-12 安装 SASS

当项目编译时，`SCSS` 文件将被转换为标准 CSS 并注入到 DOM 中。