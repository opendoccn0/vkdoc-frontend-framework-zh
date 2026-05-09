# 快照测试

快照测试是一种用于确保组件渲染输出随时间保持一致的测试技术。它会捕获组件当前的输出，并将其与之前存储的“快照”进行比较。如果检测到任何更改，测试将失败，从而提醒开发人员检查并在更改属意的情况下更新快照。

快照测试特别适用于：

- **检测意外更改**：防止对组件的结构或样式进行无意的修改
- **记录组件**：为组件在特定状态下的输出应呈现的样子提供清晰的参考
- **快速验证**：使开发人员无需编写大量断言即可测试视觉组件

考虑一个简单的按钮组件，它渲染通过 props 传递的标签。

```
// Button.jsx
const Button = ({ label }) => {
return {label};
}
export default Button;

// Button.test.js
import React from 'react';
import renderer from 'react-test-renderer';
import Button from './Button';

describe('Button Snapshot Test', () => {
it('matches the snapshot', () => {
const tree = renderer.create(<Button label="Click me" />).toJSON();
expect(tree).toMatchSnapshot();
});
});
清单 14-6
按钮组件的快照测试
```

在清单 14-6 中，使用来自 `react-test-renderer` 库的 `renderer` 模块来创建 `Button` 组件输出的序列化表示。`toJSON()` 方法将渲染输出转换为适合快照测试的 JSON 格式。

## 快照测试的工作原理

1.  **首次测试运行**：在首次测试运行时，Jest 会生成一个快照文件并将其存储在 `__snapshots__` 目录中。
2.  **后续运行**：在后续运行中，组件的当前输出会与存储的快照进行比较。
3.  **通过/失败逻辑**：
    -   如果输出与存储的快照匹配，则测试通过。
    -   如果检测到差异，则测试失败，提示开发人员更新快照（如果更改是属意的）或修复组件。

