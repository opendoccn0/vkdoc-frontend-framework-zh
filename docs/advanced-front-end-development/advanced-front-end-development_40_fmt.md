# 静态分析工具

`SonarQube` 和 `ESLint`（配合安全插件）等静态分析工具能够自动扫描代码库中的安全漏洞、未使用变量以及不安全的编码实践。这些工具能提供可操作的建议，帮助你在开发早期阶段降低已识别的风险。

通过将静态分析集成到你的 `CI/CD` 流水线中，你可以确保整个应用程序的一致性安全执行。一种实现方式是使用 `ESLint` 配合 `eslint-plugin-security`，它有助于检测诸如不安全的对象注入等潜在安全缺陷。

清单 15-8 配置 ESLint 用于安全测试

```
npm install --save-dev eslint eslint-plugin-security
```

接着，在你的 `.eslintrc.json` 文件中配置 `ESLint`：

```
// .eslintrc.json
{
"extends": ["eslint:recommended", "plugin:security/recommended"],
"plugins": ["security"],
"rules": {
"security/detect-object-injection": "warn"
}
}
```

运行分析：

```
npx eslint ./src
```

为了实现持续安全实施，可以考虑使用 `husky` 和 `lint-staged` 将 `ESLint` 与预提交钩子集成，确保在提交代码前进行安全检查。这可以通过命令 `npx husky-init && npm install` 进行设置。此外，引入 `GitHub Actions` 或 `Jenkins` 等 `CI/CD` 流水线可以在每次拉取请求时自动执行 `ESLint` 检查，防止不安全的代码被合并。通过采用静态分析工具、自动化安全检查并强制执行最佳实践，开发人员可以在保持高代码质量的同时显著降低安全风险。