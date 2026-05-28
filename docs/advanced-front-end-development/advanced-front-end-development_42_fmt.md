# 16. 可访问性与国际化

现代 Web 应用程序需要满足多样化的用户群体。这包括确保残障人士的可用性，并为全球受众适应不同的语言和文化偏好。通过在 React 应用程序中解决可访问性 (A11Y) 和国际化 (i18n) 问题，你可以提升用户体验，遵守法律标准，并扩大应用程序的覆盖范围。

本章探讨了核心的可访问性原则，例如语义化 HTML、ARIA 属性、键盘导航和屏幕阅读器兼容性，确保患有视觉、听觉、运动或认知障碍的用户也能使用 React 应用程序。本章还介绍了像 `Axe DevTools`、`Lighthouse` 和 `jest-axe` 这样的自动化测试工具，它们能帮助开发者识别和修复可访问性问题。

此外，本章深入探讨了国际化，涵盖了语言本地化、货币格式化和从右到左 (RTL) 文本支持等关键概念。我们使用 `react-i18next` 和 `FormatJS` 来演示如何动态切换语言、管理翻译以及支持多语言用户界面。

学完本章后，你将掌握构建包容、可访问且具备全球适应性的 React 应用程序所需的技能和工具，同时遵循现代 Web 开发的最佳实践。

## 无障碍性与国际化简介

无障碍性确保你的应用程序能够被视力、听力、行动或认知障碍人士使用。它遵循全球标准，例如《网页内容无障碍指南》（WCAG），该指南定义了创建可访问网页应用的最佳实践。此外，无障碍性还能提升所有人的使用体验，包括暂时性残障人士（如手臂骨折）或情境性障碍人士（如强光影响屏幕可见性）。

国际化使应用程序能够无缝适应不同的语言、货币和文化规范，而无需进行大量的重新开发。它支持本地化（L10N），即针对特定区域或受众翻译和格式化内容。此外，国际化通过为默认语言的非母语使用者创造友好的用户体验，使应用程序能够开拓全球市场。本章解决的主要挑战如下：

*   理解 WCAG 和 ARIA（可访问的富互联网应用）等无障碍标准
*   在 React 中为可访问导航、表单和交互元素实现实用方案
*   使用工具测试和验证应用程序的无障碍性
*   使用 `react-i18next` 和 `formatjs` 等工具管理多语言内容和区域格式
*   在不影响性能的情况下集成动态语言切换

在本章结束时，你将掌握实用技能和工具，能够构建包容性强且适应性好的 React 应用程序，使它们面向更广泛的受众，同时遵循现代标准。

## 在 React 中实现无障碍性

创建无障碍的 React 应用程序需要对表单、导航、ARIA 属性和键盘交互进行周密的规划。通过遵循最佳实践并利用现代工具，开发者可以确保其应用程序具有包容性并符合无障碍标准。

使表单可访问的基础步骤之一是正确使用 `<label>` 元素。每个输入字段都应有一个对应的 `<label>`，并通过 `for` 属性与输入的 `id` 形成关联。这种关联使得屏幕阅读器等辅助技术能够将标签文本与输入字段联系起来。此外，焦点管理至关重要，尤其是对于模态框或表单等交互式元素。开发者可以在 React 中使用 `ref`，或集成 `react-focus-lock` 等库，以确保用户的焦点被引导到正确的元素上，从而增强键盘用户和视障人士的可用性。

导航是另一个必须优先考虑无障碍性的关键领域。语义化 HTML 元素，如用于导航栏的 `<nav>`、用于主要内容的 `<main>` 和用于可操作项目的 `<button>`，为应用程序增加了有意义的结构。这些标签告诉辅助技术不同部分的用途，使用户更容易理解和浏览内容。

ARIA（可访问的富互联网应用）属性进一步增强了 UI 元素的无障碍性。例如，添加 `aria-label` 或 `aria-labelledby` 可以为按钮或链接等元素提供更多上下文信息，便于屏幕阅读器识别。类似地，`aria-describedby` 可用于将输入字段与帮助文本关联起来，为需要更详细信息的用户提供指导。对于动态内容，`aria-live` 属性确保内容更新能自动告知用户，无需手动操作。

键盘导航是无障碍性的一个重要方面，特别是对于无法使用鼠标的用户。所有可交互元素，如按钮、链接和表单字段，都应该可以通过 `Tab` 键获得焦点。合理的 Tab 顺序确保用户可以直观地浏览界面，而下拉菜单或模态框等自定义控件应包含键盘处理器，以支持使用 `Enter`、`Escape` 和方向键等按键进行交互。代码清单 16-1 展示了一个实现了这些实践的可访问表单示例，图 16-1 显示了其渲染输出。

![](img/637644_1_En_16_Fig1_HTML.jpg)

一个包含“用户名”和“密码”字段的登录表单。在密码字段下方，有一条红色的错误消息，内容为“用户名或密码无效”。底部有一个蓝色的“提交”按钮。说明文字提示按 Enter 键提交，按 Escape 键清除错误。

图 16-1

具有 ARIA、焦点管理和键盘导航的完全可访问 React 表单

```
import React, { useRef, useEffect, useState } from "react";
import FocusLock from "react-focus-lock";
import "./AccessibleForm.css"; // 导入样式

function AccessibleForm() {
  const [error, setError] = useState("");
  const firstInputRef = useRef(null);

  useEffect(() => {
    if (firstInputRef.current) {
      firstInputRef.current.focus();
    }
  }, []);

  const handleSubmit = (e) => {
    e.preventDefault();
    setError("用户名或密码无效。");
  };

  const handleKeyDown = (e) => {
    if (e.key === "Escape") {
      setError(""); // 按 Escape 键清除错误信息
    }
  };

  return (
    <FocusLock>
      <form onSubmit={handleSubmit} onKeyDown={handleKeyDown}>
        <h2>登录表单</h2>
        <div>
          <label htmlFor="username">用户名</label>
          <input
            id="username"
            type="text"
            ref={firstInputRef}
            aria-required="true"
            aria-describedby="username-help"
          />
          <div id="username-help">请输入您的用户名。</div>
        </div>
        <div>
          <label htmlFor="password">密码</label>
          <input
            id="password"
            type="password"
            aria-required="true"
            aria-describedby="password-error"
          />
          {error && (
            <div id="password-error" role="alert">
              {error}
            </div>
          )}
        </div>
        <button type="submit">提交</button>
        <p>按 Enter 键提交表单。按 Escape 键清除错误。</p>
      </form>
    </FocusLock>
  );
}

export default AccessibleForm;
```

代码清单 16-1

可访问表单示例

在代码清单 16-1 中，该表单通过使用与相应输入字段关联的 `<label>` 元素来实现无障碍设计原则，确保与屏幕阅读器的兼容性。`aria-required` 属性指示字段为必填项，而 `aria-describedby` 通过将输入字段与上下文帮助文本关联起来，为用户提供额外指导。

此外，焦点管理机制确保使用键盘或辅助技术导航的用户能够无缝地与表单进行交互。通过集成 `react-focus-lock`，该表单维护了逻辑上的焦点顺序，防止用户无意中将焦点移出交互元素。

通过语义化 HTML、ARIA 属性和键盘友好的导航，该实现为构建无障碍的 React 表单奠定了坚实的基础，从而提升了所有用户的可用性。

## 测试无障碍性

确保你的应用程序符合无障碍标准是开发过程中的关键一步。虽然实施最佳实践至关重要，但使用可靠的工具和自动化测试来测试无障碍性，可以确保你的应用程序在发展过程中保持包容性。本节介绍用于测试 React 应用程序无障碍性的最有效工具和技术。有多种工具可用于审计和测试应用程序的无障碍性。这些工具可以突出显示需要改进的地方，并验证你的努力成果：

*   **Axe DevTools**：一款流行的浏览器扩展，可直接在浏览器开发者工具中提供详细的无障碍性违规报告。它易于使用，并能无缝集成到你的工作流程中。
*   **Lighthouse**：内置于 Chrome DevTools，Lighthouse 提供无障碍性评分和可操作的建议，以改善应用的可用性。它还会突出显示颜色对比度和语义结构等方面的问题。
*   **Jest-axe**：这个 JavaScript 库可在开发过程中实现自动化无障碍测试。它与流行的测试框架 `Jest` 集成，特别适用于对 React 组件进行单元测试。

### 为无障碍编写自动化测试

自动化测试在维护 React 组件的无障碍性方面发挥着至关重要的作用。它们确保更新或新功能不会意外引入无障碍问题。`jest-axe` 库是实现此目的的绝佳工具，因为它能与 React 组件无缝配合。清单 16-2 中的示例演示了如何使用 Jest 和 `jest-axe` 为 `AccessibleForm` 组件编写无障碍测试，而图 16-2 则显示了运行测试用例的结果。

![](img/637644_1_En_16_Fig2_HTML.jpg)

该图片展示了一个名为 `Accessible.test.jsx` 的文件在软件项目中无障碍测试的结果。所有测试均通过，包括检查无无障碍违规、正确标记的输入字段，以及表单加载时用户名输入框获得焦点。测试套件摘要显示，共 1 个测试套件全部通过，3 个测试全部通过，0 个快照，总执行时间为 0.54 秒。

**图 16-2** 无障碍自动化测试用例

# 清单 16-2 使用 jest-axe 进行无障碍测试

```javascript
import React from "react";
import { render, screen, fireEvent } from "@testing-library/react";
import { axe } from "jest-axe";
import AccessibleForm from "./AccessibleForm";
describe("AccessibleForm Accessibility Tests", () => {
// Test 1: Ensure the component has no accessibility violations
it("should have no accessibility violations", async () => {
const { container } = render(<AccessibleForm />);
const results = await axe(container);
expect(results).toHaveNoViolations();
});
// Test 2: Ensure all form elements are accessible by screen readers
it("should have properly labeled input fields", () => {
render(<AccessibleForm />);
const usernameLabel = screen.getByLabelText("Username");
const passwordLabel = screen.getByLabelText("Password");
expect(usernameLabel).toBeInTheDocument();
expect(passwordLabel).toBeInTheDocument();
});
// Test 3: Ensure focus starts on the first input field
it("should focus on the username input when the form loads", () => {
render(<AccessibleForm />);
const usernameInput = screen.getByLabelText("Username");
expect(usernameInput).toHaveFocus();
});
});
```

在清单 16-2 中，`axe` 函数用于分析由 React Testing Library 渲染的 `AccessibleForm` 组件。该测试检查是否存在任何无障碍违规，并确保不存在任何违规。通过将此类测试集成到你的 CI/CD 流水线中，你可以在无障碍问题进入生产环境之前自动发现并解决它们。测试无障碍不仅能验证你的实现，还能帮助你识别设计中的不足。结合使用 Axe DevTools 等工具进行手动审计，以及通过 `jest-axe` 进行自动化测试，可以确保你的应用程序对所有用户都健壮且包容。

## React 中的国际化（i18n）

国际化，常缩写为 `i18n`，在使应用程序能够为全球用户所访问和适配上发挥着关键作用。通过让应用支持多种语言、区域格式和文化偏好，开发者可以提升用户体验，并将影响力扩展到全球受众。

国际化允许用户以其偏好的语言和格式与应用进行交互，打破语言障碍，并创造个性化体验。除了翻译之外，它还能确保日期、时间和货币格式自动适应用户的区域设置。例如，美国可能使用美元符号并加逗号分隔千位，而欧洲国家则常使用逗号作为小数点分隔符并配以欧元符号。

React 提供了强大的库来简化实现国际化的过程。两个流行的选项包括：

*   `react-i18next`：一个功能强大的库，可与 React 组件无缝集成，提供处理翻译、管理语言切换以及支持插值等高级功能的工具。

*   `formatjs`（React Intl）：一个综合性的库，专注于格式化数字、日期、字符串以及其他与区域设置相关的数据，非常适合具有复杂格式化需求的项目。

### 配置 `react-i18next`

为了演示如何实现国际化，我将指导你为一个简单的多语言应用配置 `react-i18next`。

**步骤 1：安装库**

首先，使用 `npm` 安装所需的库：

```bash
npm install react-i18next i18next
```

**步骤 2：创建翻译文件**

为每种语言在独立的 JSON 文件中定义翻译内容。例如，在 `locales` 文件夹中创建用于英语的 `en.json` 和用于西班牙语的 `es.json`：

```json
// en.json
{
  "welcomeMessage": "Welcome to our website!"
}
// es.json
{
  "welcomeMessage": "¡Bienvenido a nuestro sitio web!"
}
```

**步骤 3：初始化 i18n 配置**

配置 `i18n` 以加载翻译文件并设置默认语言：

```javascript
import i18n from "i18next";
import { initReactI18next } from "react-i18next";
import enTranslation from "./locales/en.json";
import esTranslation from "./locales/es.json";

i18n.use(initReactI18next).init({
  resources: {
    en: { translation: enTranslation },
    es: { translation: esTranslation },
  },
  lng: "en", // 默认语言
  fallbackLng: "en", // 翻译缺失时的回退语言
  interpolation: { escapeValue: false }, // React 已处理转义值
  detection: {
    order: ["localStorage", "cookie", "navigator"],
    caches: ["localStorage", "cookie"], // 存储所选语言
  },
});

export default i18n;
```

在此配置中，`resources` 对象指定了每种语言的翻译文件。`lng` 属性设置默认语言，而 `fallbackLng` 确保当翻译不可用时，应用回退到默认语言。

**步骤 4：在组件中使用 `useTranslation` 钩子**

来自 `react-i18next` 的 `useTranslation` 钩子可以让你轻松地在组件中访问翻译键：

```javascript
import { useTranslation } from "react-i18next";

function Welcome() {
  const { t } = useTranslation();
  return <h1>{t("welcomeMessage", "Default Welcome Message")}</h1>;
}

export default Welcome;
```

![图 16-3 locales 和 i18n.js 的推荐文件夹结构](img/637644_1_En_16_Fig3_HTML.jpg)

这里展示了一个项目的目录结构。根文件夹为 `"src"`，包含子文件夹和文件。`"components"` 文件夹包含 `"Welcome.js"` 和 `"AnotherComponent.js"`。`"locales"` 文件夹包含 `"en.json"` 和 `"es.json"`。列出的其他文件包括标记为 i18n 配置文件的 `"i18n.js"`、`"App.js"`、`"index.js"`、`"package.json"` 以及一些未指定的文件。

在这个示例中，使用 `t` 函数来获取键 `welcomeMessage` 对应的翻译文本。根据当前选择的语言，它将渲染 `"Welcome to our website!"` 或 `"¡Bienvenido a nuestro sitio web!"`。代码清单 16-3 展示了一个使用 `react-i18next` 的多语言 React 组件的简洁实现，相应的输出如图 16-4 所示。

![图 16-4 多语言 React 组件](img/637644_1_En_16_Fig4_HTML.jpg)

图片显示了一个网站语言选择界面，有两个按钮，分别是蓝色的 `"English"` 和绿色的 `"Español"`。按钮下方有一条西班牙语的欢迎信息：`"¡Bienvenido a nuestro sitio web!"`，翻译过来就是 `"Welcome to our website!"`。

# 代码清单与章节摘要

```
import React from "react";
import { useTranslation } from "react-i18next";

const Welcome = () => {
  const { t, i18n } = useTranslation();

  const switchLanguage = (lang) => {
    i18n.changeLanguage(lang); // 动态切换语言
  };

  return (
    <div>
      <button onClick={() => switchLanguage("en")}>English</button>
      <button onClick={() => switchLanguage("es")}>Español</button>
      <h1>{t("welcomeMessage")}</h1>
    </div>
  );
}

export default Welcome;

Listing 16-3
多语言 React 应用
```

在代码清单 16-3 中，该组件允许用户通过点击相应按钮在英语和西班牙语之间动态切换，这展示了 `react-i18next` 如何简化 React 应用中的语言处理。通过遵循这些步骤，你可以确保你的 React 应用为来自不同语言和文化背景的用户提供无缝且本地化的体验。无论你是在构建一个小型个人项目还是一个大型企业应用，国际化都是实现真正全球影响力的关键。

## 摘要

在本章中，我们探讨了如何让 React 应用对具有不同能力和文化背景的用户具备可访问性和适应性。可访问性被强调为现代 Web 应用的一个关键方面，它确保有视觉、听觉、运动或认知障碍的用户也能正常使用。我们演示了使用语义化 HTML、正确标签、ARIA 属性以及管理键盘导航等技术，来增强表单和导航组件的可访问性。

我们还介绍了诸如 Axe DevTools、Lighthouse 和 `jest-axe` 等工具，它们有助于识别和修复可访问性问题。一个实际示例展示了如何使用 `jest-axe` 编写自动化测试，以确保 React 组件在应用演进过程中始终保持可访问性。

然后，本章转向了国际化 (i18n)，强调了它在使应用支持多种语言、货币和区域格式方面的重要作用。通过集成 `react-i18next`，我们演示了如何动态切换语言并高效管理翻译。通过实施这些技术，开发者可以构建出包容、用户友好且具有全球适应性的 React 应用。

在下一章中，我们将过渡到准备 React 应用进行生产环境部署的过程。这包括为部署优化应用、选择合适的托管平台以及设置`持续集成与部署` (CI/CD) 流水线。