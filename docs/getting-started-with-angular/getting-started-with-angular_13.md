# 13. 测试

彻底测试我们开发的应用程序的重要性毋庸置疑。我甚至想说，这个词不是“重要”，而是“必要”。

在此值得做出一个重要澄清：测试我们的应用程序并不意味着它就没有缺陷了。除了在最简单的情况下，要交付一个完全没有错误的产品几乎是不可能的。但这并不意味着测试毫无用处。相反，测试使我们能够：

-   在缺陷变成错误（即被用户发现）之前发现许多缺陷。
-   在很大程度上限制变更破坏现有代码的可能性。

但如果测试如此重要，为什么我们却如此不情愿去做呢？原因之一是构建和运行测试是一个繁琐的过程。好在使用 Angular，这种繁琐感大大降低，这意味着我们测试产品的借口更少了。在本章中，我们将了解 Angular 为开发者提供的用于执行单元测试的工具，并构建包含规格说明的测试套件来测试类、管道和服务。

## Jasmine

是什么让使用 Angular 编写和运行测试变得如此简单？一方面，是因为 Angular 从一开始就集成了 Jasmine ([`jasmine.github.io/`](https://jasmine.github.io/))。Jasmine 是一个用于测试 JavaScript 代码的框架。它并非 Angular 专属；相反，如果我们使用 NodeJS 进行后端开发，也可以完美地使用它。只是 Angular 已经将其集成，以便我们无需额外设置即可使用。并且为了更方便，Angular 还整合了一个名为 Karma 的工具。

## Karma

Karma 是一个由 Angular 团队开发的测试运行器，旨在自动化与使用 Jasmine 执行开发者测试相关的任务。

我们将创建一个新项目：

```
ng new angular-test
```

执行该命令后，我们将得到新的 `angular-test` 目录，我们的项目就位于其中。我们知道可以通过在命令行中输入以下内容来运行它：

```
ng serve -o
```

其中，标记 `-o` 用于指示我们希望使用操作系统的默认浏览器。我们将看到如图 13-1 所示的熟悉界面。

![](img/600184_1_En_13_Fig1_HTML.jpg)

页面截图显示文本：Angular test app is running。并给出了资源和后续步骤。

**图 13-1** Angular-test

我们还没有修改任何一行代码，然而我们已经可以运行应用程序的第一次测试了。

让我们按下 `Ctrl+C` 停止项目运行。始终在 `angular-test` 目录下，我们执行：

```
ng test
```

这将打开一个新的浏览器窗口，其中显示如图 13-2 所示的输出。

![](img/600184_1_En_13_Fig2_HTML.jpg)

一个 Karma 页面的截图，显示大字文本：Karma version 6.4.1 connected, test, complete。其下方的栏显示测试中有 3 个规格说明和 0 个失败。

**图 13-2** Karma

这就是 Jasmine 在 Karma 的驱动下运行的结果。我们可以看到，它提示已执行了三个规格说明，并且全部通过，这在新创建的应用程序中是意料之中的。下面是我们唯一的 `AppComponent` 组件的对应条目，显示了哪些测试已通过验证。

但现在让我们在 IDE 中打开项目，以理解发生的事情。

在我们的应用程序中，`package.json` 文件里有一系列依赖项，这些依赖项负责让我们无需任何配置即可运行测试（图 13-3）。

![](img/600184_1_En_13_Fig3_HTML.jpg)

一个 VS Code 窗口的截图，包含一段 46 行代码。`angular-test` 项目的 `package.json` 选项卡处于选中状态。第 32 至 42 行被框在一个红色矩形内。

**图 13-3** Karma 配置

我们可以在那里看到对 Jasmine 和 Karma 的引用。正如我们所说，此配置是默认的，除非我们想用其他测试运行器（例如 Jest ([`jestjs.io/`](https://jestjs.io/))）替换 Karma，或者想用其他测试框架替换 Jasmine，否则我们不应修改它。然而，在绝大多数情况下，原始配置将允许我们以有条理的方式创建和运行所有需要的测试。

我们还会在项目中找到一个 `karma.conf.js` 文件（图 13-4）。

![](img/600184_1_En_13_Fig4_HTML.jpg)

一个窗口包含一段 33 行代码。`karma.conf.js` 选项卡处于选中状态，代码需求包括 `karma-jasmine`、`chrome-launcher` 和 `angular-devkit`。

**图 13-4** `package.json`

这是我们应该修改的文件，以便使用 Karma 运行 Jasmine 以外的其他框架。再次强调，我找不到太多理由去这样做。

现在，我们可以深入了解我们应用程序的代码了。



在`src`目录下，我们有一个`app.component.ts`文件，其中包含`AppComponent`类的声明。伴随这个文件，我们还可以看到另一个名为`app.component.spec.ts`的文件。每次我们使用`angular-cli`创建新的组件、服务或管道时，除非明确说明，否则都会创建相应的规格文件。该文件将包含以下内容：

```typescript
import { TestBed } from '@angular/core/testing';
import { AppComponent } from './app.component';
describe('AppComponent', () => {
beforeEach(async () => {
await TestBed.configureTestingModule({
declarations: [
AppComponent
],
}).compileComponents();
});
it('should create the app', () => {
const fixture = TestBed.createComponent(AppComponent);
const app = fixture.componentInstance;
expect(app).toBeTruthy();
});
it(`should have as title 'angular-test'`, () => {
const fixture = TestBed.createComponent(AppComponent);
const app = fixture.componentInstance;
expect(app.title).toEqual('angular-test');
});
it('should render title', () => {
const fixture = TestBed.createComponent(AppComponent);
fixture.detectChanges();
const compiled = fixture.nativeElement as HTMLElement;
expect(compiled.querySelector('.content span')?.textContent).toContain('angular-test app is running!');
});
});
```

我们来分析一下。

在 Jasmine 中，一组测试或规格被包含在一个**套件**中。Jasmine 测试文件最简单的形式如下：

```javascript
describe ("A suite", function() {
it ("contains spec with an expectation", function() {
expect(true).toBe(true);
});
});
```

`describe`是一个函数，其第一个参数是一个文本字符串，指示规格将被分组到的名称。在我们为`AppComponent`运行的规格中，套件的名称正是`AppComponent`。`it`是一个全局 Jasmine 函数，用于定义规格。它的第一个参数是对该规格期望获得的结果的描述。
然后我们有`expect`，它接受一个值并对该值执行检查。

回到我们`AppComponent`的规格文件，在声明套件之后，我们有以下内容：

```typescript
beforeEach (async (() => {
TestBed.configureTestingModule ({
declarations: [
AppComponent
],
}). CompileComponents ();
})) ;
```

`beforeEach`是一个将在每个规格运行之前执行的函数。在其中，我们使用`TestBed`工具，它将允许我们在应用程序的正常生命周期之外获取要测试的模块实例。`beforeEach`函数被声明为异步，因为我们必须先获取实例才能执行测试。

然后，我们有了规格本身，它们是不言自明的。例如，让我们看以下代码：

```typescript
it(`should have as title 'angular-test'`, () => {
const fixture = TestBed.createComponent(AppComponent);
const app = fixture.componentInstance;
expect(app.title).toEqual('angular-test');
});
```

我们检查的是`AppComponent`的`title`属性是否具有值“angular-test”。

如果我们按如下方式修改测试：

```typescript
it(`should have as title 'Testing in Angular'`, () => {
const fixture = TestBed.createComponent(AppComponent);
const app = fixture.componentInstance;
expect(app.title).toEqual('Testing in Angular');
});
```

现在运行`ng test`，我们将看到一个错误（图 13-5）。

![](img/600184_1_En_13_Fig5_HTML.jpg)

一个 Karma 本地主机页面的截图，上面有一大段文字显示：“Karma version 6.4.1 connected, test, complete”。下面的栏显示测试中有 3 个规格和 1 个失败。

**图 13-5** Karma

这是可以预料的，因为我们还没有修改`AppComponent`中`title`属性的值。我们可以进行修改，显示测试执行结果的窗口将自动刷新。

如果我们进行修改，该错误将会消失，但我们会遇到另一个错误（图 13-6）。

![](img/600184_1_En_13_Fig6_HTML.jpg)

一个 Karma 本地主机页面的截图，上面有一大段文字显示：“Karma version 6.4.1 connected, test, complete”。下面的栏显示测试中有 3 个规格和 1 个失败。

**图 13-6** Karma

这与以下规格相关：

```typescript
it('should render title', () => {
const fixture = TestBed.createComponent(AppComponent);
fixture.detectChanges();
const compiled = fixture.nativeElement as HTMLElement;
expect(compiled.querySelector('.content span')?.textContent).toContain('angular-test app is running!');
});
```

由于我们修改了标题，现在我们希望得到的是：

```typescript
it('should render title', () => {
const fixture = TestBed.createComponent(AppComponent);
fixture.detectChanges();
const compiled = fixture.nativeElement as HTMLElement;
expect(compiled.querySelector('.content span')?.textContent).toContain('Testing in Angular app is running!');
});
```

现在三个规格都将通过（图 13-7）。

![](img/600184_1_En_13_Fig7_HTML.jpg)

一个 Karma 本地主机页面的截图，上面有一大段文字显示：“Karma version 6.4.1 connected, test, complete”。下面的栏显示测试中有 3 个规格和 0 个失败。

**图 13-7** Karma

如您所见，对组件的属性值及其显示方式进行检查非常简单。现在我们将继续展示如何为管道和服务执行测试。

## 测试管道

我们将构建一个管道，该管道返回一个截断到特定长度的字符串：

```
ng g p pipes/truncate
```

已创建了两个文件——一个包含管道的定义，另一个包含对应的套件（`truncate.pipe.spec.ts`）：

```typescript
import { TruncatePipe } from './truncate.pipe';
describe('TruncatePipe', () => {
it('create an instance', () => {
const pipe = new TruncatePipe();
expect(pipe).toBeTruthy();
});
});
```

我们的套件有一个唯一的规格，用于验证可以创建管道的实例。
但既然我们知道管道的预期行为是什么，我们可以添加一个管道必须通过的新规格。
这是我们编写测试应该遵循的方法。先编写测试，然后实现功能。当然，第一次运行测试时它们会失败，但通过先于代码本身开发测试，我们将确保不会编写不必要的代码。我们只实现通过测试所需的内容。
此外，这也是一种组织工作的方式，我们可以让一个可能更有经验的团队编写测试定义，以指导功能的开发。

让我们按如下方式修改文件：

```typescript
import { TruncatePipe } from './truncate.pipe';
describe('TruncatePipe', () => {
it('create an instance', () => {
const pipe = new TruncatePipe();
expect(pipe).toBeTruthy();
});
});
it ('should truncate a string to 10 characters', () => {
// create instance
const pipe = new TruncatePipe();
// pass params
const ret: any = pipe.transform('abcdefghijklmnopq', 10);
// assert
expect (ret.length) .toBe (10);
});
```

当然，这个规格会失败（图 13-8）。

![](img/600184_1_En_13_Fig8_HTML.jpg)

一个 Karma 本地主机页面的截图，上面有一大段文字显示：“Karma version 6.4.1 connected, test, complete”。下面的栏显示测试中有 5 个规格和 1 个失败。

**图 13-8** Karma

但现在，我们可以开始处理我们的管道，因为我们知道有一个测试可以确保一切正常工作。让我们重写管道如下：

```typescript
import {Pipe, PipeTransform } from '@angular/core';
@Pipe ({
name: 'truncate'
})
export class TruncatePipe implements PipeTransform {
transform (value: string, limit: number): any {
return value.length> limit? value.substr (0, limit): value;
}
}
```

现在测试将成功执行（图 13-9）。

![](img/600184_1_En_13_Fig9_HTML.jpg)



## 排版后的内容

这是 Karma 本地主机页面的截图，显示大号文字："Karma 版本 6.4.1 已连接，测试完成。"下方的状态栏显示测试中有 **5 个规格**和 **0 个失败**。

**图 13-9** Karma

当然，我们可以让管道变得更复杂，例如将 `limit` 参数声明为可选的，并在句子末尾可选地添加省略号。对于每一项修改，我们都会遵循相同的流程——先编写规格，观察其失败，再实现功能。

让我们添加以下规格：

```
it('应截断字符串为 10 个字符并添加省略号', () => {
  // 创建实例
  const pipe = new TruncatePipe();
  // 传递参数
  const ret: any = pipe.transform('abcdefghijklmnopq', 10, '...');
  // 断言
  expect(ret).toEqual('abcdefghij...');
});
```

首先，IDE 会提示错误，因为我们的管道只接受两个参数，但我们传递了三个参数。现在让我们修改它：

```
import { Pipe, PipeTransform } from '@angular/core';
@Pipe({
  name: 'truncate'
})
export class TruncatePipe implements PipeTransform {
  transform(value: string, limit: number, ellipsis: string = ''): any {
    return value.length > limit ? value.substr(0, limit) : value;
  }
}
```

现在我们会看到测试失败（图 13-10）。

![](img/600184_1_En_13_Fig10_HTML.jpg)

这是 Karma 本地主机页面的截图，显示大号文字："Karma 版本 6.4.1 已连接，测试完成。"下方的状态栏显示测试中有 **5 个规格**和 **1 个失败**。

**图 13-10** Karma

这是意料之中的，因为我们没有在返回值中添加省略号。

让我们修改这一点：

```
import { TruncatePipe } from './truncate.pipe';
describe('TruncatePipe', () => {
  it('创建实例', () => {
    const pipe = new TruncatePipe();
    expect(pipe).toBeTruthy();
  });
});
it('应截断字符串为 10 个字符并添加省略号', () => {
  // 创建实例
  const pipe = new TruncatePipe();
  // 传递参数
  const ret: any = pipe.transform('abcdefghijklmnopq', 10, '...');
  // 断言
  expect(ret).toEqual('abcdefghij...');
});
```

一切正常（图 13-11）。

![](img/600184_1_En_13_Fig11_HTML.jpg)

这是 Karma 本地主机页面的截图，显示大号文字："Karma 版本 6.4.1 已连接，测试完成。"下方的状态栏显示测试中有 **5 个规格**和 **0 个失败**。

**图 13-11** Karma

至此，我们应该对如何测试管道有了相当清晰的认识。现在让我们来处理服务。

## 测试服务

首先，我们将创建一个待测试的服务。该服务命名为 `auth`，包含三个方法：`login()`、`logout()` 和 `isAuthenticated()`。

前两个方法的功能是用户登录和登出，第三个方法会根据用户是否提供凭据返回 `true` 或 `false`。

```
ng g s services/auth
```

让我们为 `AuthService` 添加一些基本功能，先创建空方法：

```
import { Injectable } from '@angular/core';
@Injectable({
  providedIn: 'root'
})
export class AuthService {
  constructor() { }
  login() {}
  logout() {}
  isAuthenticated() {}
}
```

在 `login()` 方法中，我们应该接收用户名和密码，调用 API 等。但我们目前关注的是测试机制。

现在转到测试文件，按如下方式重写：

```
import { TestBed } from '@angular/core/testing';
import { AuthService } from './auth.service';
describe('AuthService', () => {
  let service: AuthService;
  beforeEach(() => {
    TestBed.configureTestingModule({});
    service = TestBed.inject(AuthService);
  });
  it('应该被创建', () => {
    expect(service).toBeTruthy();
  });
  it('应该验证用户身份', () => {
    const service: AuthService = TestBed.get(AuthService);
    localStorage.setItem('currentUser', 'admin');
    expect(service.isAuthenticated()).toBeTruthy();
  });
});
```

当然，测试会失败（图 13-12）。



![](img/600184_1_En_13_Fig12_HTML.jpg)

Karma 本地主机页面截图，页面显示大字：Karma 版本 6.4.1 已连接，测试完成。下方状态栏显示测试中包含 7 个规范和 1 个失败。

**图 13-12**  
Karma

但如果我们现在将 `isAuthenticated` 方法修改如下：

```
isAuthenticated() {
const currentUser = localStorage.getItem('currentUser');
if (currentUser) {
return true;
}
return false;
}
```

测试将通过（图 13-13）。

![](img/600184_1_En_13_Fig13_HTML.jpg)

Karma 本地主机页面截图，页面显示大字：Karma 版本 6.4.1 已连接，测试完成。下方状态栏显示测试中包含 7 个规范和 0 个失败。

**图 13-13**  
Karma

## 总结

我们已经了解了 Angular 为开发者提供的用于执行单元测试的工具。我们构建了包含规范 (specs) 的测试套件来测试类、管道和服务。当然，这只是我们能力范围内的一小部分，但有了这些坚实的基础，我们可以继续探索和扩展我们的技能。当开始考虑测试问题时，它可能会显得乏味，但我发现 Angular 不仅让测试变得简单，甚至还很有趣，我相信你也会有同样的感受。

