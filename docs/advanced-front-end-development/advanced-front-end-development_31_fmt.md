# 端到端测试

端到端（E2E）测试在确保应用程序在真实条件下按预期运行方面扮演着关键角色。与专注于特定组件或交互的单元测试或集成测试不同，E2E 测试模拟完整的用户工作流程，包括导航、交互和数据流。这些测试用于验证应用程序的整体功能和用户体验。

E2E 测试从用户的角度模拟真实场景，确保整个应用程序，从前端到后端，都能正常运行。例如，E2E 测试可以验证用户是否能够登录、浏览产品、将商品加入购物车并完成结账流程而不遇到错误。

`Cypress` 是用于现代 Web 应用程序 E2E 测试的流行工具，因为它拥有强大的 API 和直观的界面。设置步骤如下：

1.  安装 Cypress

    使用以下命令将 `Cypress` 作为开发依赖添加到项目中：

    ```
    npm install --save-dev cypress
    ```

2.  打开 Cypress

    使用命令启动 `Cypress`：

    ```
    npx cypress open
    ```

    这将打开 Cypress Test Runner，您可以在其中管理和执行测试。

3.  添加测试文件

    在 `cypress/integration` 目录下创建测试文件。例如，您可以添加一个名为 `navigation.spec.js` 的文件来测试导航。

清单 14-5 中的示例演示了如何使用 `Cypress` 测试导航到产品详情页。

```
// cypress/integration/navigation.spec.js
describe('Navigation', () => {
  it('should navigate to the product details page', () => {
    cy.visit('/'); // 访问首页
    cy.get('a[href="/product/1"]').click(); // 点击产品链接
    cy.url().should('include', '/product/1'); // 验证 URL 已更改
    cy.contains('Product Details').should('be.visible'); // 确认产品详情页面已显示
  });
});
```

清单 14-5 用于导航的 Cypress 测试

在清单 14-5 中，`Cypress` 模拟了用户访问首页并点击链接导航到产品详情页的过程。`cy.visit` 函数加载应用程序，而 `cy.get` 函数则识别对应于产品详情页的锚点标签。`cy.url` 断言确保 URL 按预期更新，`cy.contains` 则验证目标页面的内容是否正确显示。此测试不仅检查导航，还确保页面内容按预期渲染。