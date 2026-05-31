# 16. Angular: HTTP 客户端

在浏览器中运行的 Angular 应用程序使用远程服务来检索和更新数据。通信通过 HTTP 进行。浏览器广泛支持通过 HTTP 的 `XMLHttpRequest` (XHR)。Angular 本身提供了服务，可以简化在 Angular 应用程序中发起 XHR 调用。JSON（JavaScript 对象表示法）是一种在服务器和浏览器应用程序之间交换数据的优秀格式。考虑到 JSON 对象是简单的文本，它轻量且高效。此外，浏览器无需额外的库即可轻松解析 JSON 数据。

本章将介绍如何开始使用 `HttpClient` 服务。我们增强示例应用程序以导入模块和服务。构建远程服务超出了本书的范围。为了演示与典型的 RESTful 远程服务交互，我们模拟了一个提供并更新超级英雄数据的示例服务。

`GET`、`POST`、`PUT` 和 `DELETE` HTTP 方法被广泛使用。本章将解释如何实现这些方法来执行检索、创建、更新和删除操作。

## 开始使用

本章介绍如何使用 Angular 的 `HttpClient` 服务，该服务可帮助从 Angular 应用程序发起 XHR 调用（XML HTTP 请求）。它是 Angular 模块 `HttpClientModule` 的一部分。我们导入它以使用 `HttpClient` Angular 服务。

在示例应用程序中，我们创建了三个模块。

- `superheroes-material-design`，它包含所有 Material Design 组件和功能。
- `app-routing`，它包含单页面应用程序的路由逻辑。
- `app`，应用程序的主模块。

让我们创建一个新模块，用于封装发起远程 HTTP 调用的功能。要使用 Angular CLI 创建新模块，请运行清单 16-1 中的命令。我们将模块命名为 `app-http-calls`。

```bash
ng g module app-http-calls
```

接下来，创建一个发起 HTTP 调用的服务。要使用 Angular CLI 生成服务，请运行清单 16-2 中的命令。数据服务是在新创建的 `app-http-calls` 模块下创建的。

```bash
ng g service app-http-calls/superhero-data
```


好的，作为一名高级文档工程师和翻译员，我将遵循您提供的注意事项和示例，将给定的英文文本翻译成中文。


### 注意

第 7 章讨论了构建、注入和使用 Angular 服务。服务是 Angular 中一个可重用的 TypeScript 类，可以被实例化并注入到组件和其他服务中。与组件和指令不同，服务没有用户界面。

我们主要使用 `HttpClient` 服务来进行 HTTP 调用。`HttpClientModule` 封装了进行 HTTP 调用的功能。我们将其导入到新创建的 `app-http-calls` 模块中。参考代码清单 16-3。

```typescript
import { NgModule } from '@angular/core';
import { CommonModule } from '@angular/common';
import { HttpClientModule } from '@angular/common/http';
@NgModule({
declarations: [],
imports: [
CommonModule,
HttpClientModule
]
})
export class AppHttpCallsModule { }
```
代码清单 16-3: 导入 HTTP 客户端模块

现在，创建了一个名为 `AppHttpClassModule` 的新模块，它导入了 `HttpClientModule`。要在应用程序的其余部分使用它，需要将其导入到 `App.Module` 中（参见代码清单 16-4）。

```typescript
import {SuperheroesMaterialDesignModule} from './superheroes-material-design/superheroes-material-design.module';
import { AppHttpCallsModule } from './app-http-calls/app-http-calls.module';
@NgModule({
declarations: [
AppComponent
],
imports: [
SuperheroesMaterialDesignModule,
AppHttpCallsModule
],
bootstrap: [AppComponent]
})
export class AppModule { }
```
代码清单 16-4: 主应用模块导入新的 AppHttpCallsModule

我们导入了 `HttpClientModule` 以便能够进行 API 调用。我们创建了一个新模块 `AppHttpCallsModule`，并为它添加了一个新服务。这个服务预期将包含进行 HTTP 调用的代码。

`AppHttpCallsModule` 与 `SuperheroMaterialDesignModule` 一同被导入到主应用模块中。新的服务 `Hero Data Service` 可以被应用模块引用的所有模块使用。该服务用于获取英雄数据的 HTTP 调用。

一个典型的 RESTful  API 允许以下 HTTP 方法。

*   **GET**：检索系统中一个或多个实体的数据。实体可以是订单、学生、客户等。在示例应用程序中，超级英雄就是实体。
*   **POST**：创建一个实体。
*   **PUT**：更新整个实体。
*   **PATCH**：更新实体中的部分数据。
*   **DELETE**：从系统中移除一个实体。

### 模拟数据

出于示例应用程序的目的，让我们运行一个基于 Node.js 的服务，该服务从模拟 JSON 文件返回数据。考虑创建一个包含超级英雄数据的 JSON 文件。

JSON Server 是一个 npm 包，它可以根据模拟 JSON 文件创建一个基于 ExpressJS 的 Web 服务器。一个典型的服务可能包含业务逻辑和用于从数据库或数据源保存和检索数据的数据访问逻辑。

要设置 JSON Server，请使用 Yarn 或 npm 安装它。参考代码清单 16-5 中的命令。它被全局安装在机器上。大多数依赖项安装在项目级别。考虑到 JSON Server 是一个跨项目使用的开发者工具，我们将其安装在机器级别的全局位置。

该命令可能需要提升机器上的权限。你也可以不带全局标志安装它。请记住从安装目录运行该库。

```bash
yarn global add json-server
Or
npm install json-server –global
```
代码清单 16-5: 安装 JSON Server 以获取模拟数据

在示例应用程序中，将一个包含超级英雄数据的模拟 JSON 文件放在 `src` 文件夹中。运行代码清单 16-6 中的命令来启动一个 Web 服务器，该服务器从此文件返回数据。运行新安装的 JSON Server。

```bash
json-server data.json
```
代码清单 16-6: 运行 JSON Server

现在，通过在浏览器中尝试以下 URL 来访问模拟响应：`http://localhost:3000/`。在图 16-1 中，`/heroes` 是一个基于模拟 JSON 文件中定义结构的数组对象。

### 注意

为了访问模拟真实服务器端 API 的模拟 JSON 响应，我们选择了 JSON Server。只要支持 RESTful 服务，你可以使用任何工具完成此目的。

![../images/475625_1_En_16_Chapter/475625_1_En_16_Fig1_HTML.jpg](img/475625_1_En_16_Fig1_HTML.jpg)

图 16-1: 使用 JSON Server 访问模拟响应

### 使用 HttpClient 进行 HTTP 调用

超级英雄数据服务从 `@angular/common/http` 导入 `HttpClient`。上一节中已导入该 Angular 模块。

在代码清单 16-7 中，该服务用可注入装饰器进行了装饰，并在根级别提供。它还注入了 `HttpClient` 服务。`HttpClient` 对象用于进行 HTTP GET 调用（见第 11 行）。

```typescript
1\. import { Injectable } from '@angular/core';
2\. import { HttpClient } from '@angular/common/http';
3\. import { Observable } from 'rxjs';
4\. const URL_PREFIX = "http://localhost:3000";
5\. @Injectable({
6\.   providedIn: 'root'
7\. })
8\. export class SuperheroDataService {
9\. constructor(private httpClient: HttpClient) { }
10\.  getHeroes(){
11\.    let heroes: Observable = this.httpClient.get(`${URL_PREFIX}/heroes`);
12\.    heroes.subscribe (
13\.      (data) => console.log(data),
14\.      () => ({})/** Error handling callback */,
15\.      () => ({})/** Done with the observable */,
16\.      );;
17\.  }
18\. }
```
代码清单 16-7: 使用 HttpClient 进行 HTTP 调用

`getHeroes` 使用 `httpClient` 实例并进行 GET 调用，这会发起一个远程 HTTP 调用。它返回一个 observable，该 observable 被赋值给一个名为 `heroes` 的变量（见第 11 行）。

`subscribe` 函数位于 `heroes` (observable) 上。`subscribe` 函数上的成功处理器（回调函数）接收并记录来自服务器端 API 的 JSON 响应。关于成功回调，请参见代码清单 16-7 中的第 13 行。图 16-2 显示了控制台输出和 HTTP 调用（在 Google Chrome 的网络选项卡中）。`get()` 函数调用导致在网络选项卡中看到的 HTTP 调用。

![../images/475625_1_En_16_Chapter/475625_1_En_16_Fig2_HTML.jpg](img/475625_1_En_16_Fig2_HTML.jpg)

图 16-2: API 响应的控制台日志

代码清单 16-8 展示了解析 HTTP 响应并创建用于 Angular 应用程序的所需对象的代码。

```typescript
1  getHeroes(){
2    let heroes: Observable = this.httpClient.get(`${URL_PREFIX}/heroes`);
3    heroes.subscribe (
4      (data) => {
5        console.log(data && data.forEach( (hero) => ({
6          "name":hero.name || "",
7          "email":hero.email || "",
8          "details":hero.details || "",
9         "country":hero.country || "",
10         "specialPowers":hero.specialPowers || [],
11         "cardImage":hero.cardImage || "/defaultImage.jpg",
12         "favFood":hero.favFood || []
13        })))},
14      () => ({})/** Error handling callback */,
15      () => ({})/** Done with the observable */,
16      );
17   }
```
代码清单 16-8: 迭代从服务响应创建英雄对象

当 `get` 函数调用成功或失败时，会调用 `subscribe` 函数。如果 GET 调用成功，结果将是一个超级英雄列表。代码清单 16-8 第 4 行中的成功回调函数参数 `data` 就是 HTTP 调用的结果。

我们执行一个空值检查，并遍历英雄列表。注意第 5 到 13 行。响应中的字段被赋值给一个新的 JSON 对象，并记录到控制台。为简单起见，我们将数据记录到控制台。我们可以创建一个 Promise 或 Observable 来向调用函数提供数据。通常，调用函数是组件或另一个服务的一部分。



### Note

我们不能从服务函数中直接返回 superhero 对象。`subscribe()` 上的成功回调是异步调用的。函数控制权在第 2 行调用 `get` 函数后就会返回给组件类（或任何其他调用函数）。在执行第 4 至 13 行之前，该函数已经返回。我们需要创建一个 Promise 或 Observable 来从该函数返回数据。

### 显式指定响应对象的类型

使用 TypeScript 的一个优势是，我们可以为响应结构定义一个类或类型。这有助于简化代码，并且是一个好的实践。

在清单 16-9 中，`httpClient` 的 `get` 函数位于第 2 行。它使用了一个模板类型，即 `Superhero` 对象的数组。`Superhero` 类的结构设计为与 API 响应相匹配。

随后，第 4 行的成功处理器使用了与 `get` 函数相同的数据类型。因此，我们可以遍历这些对象以进一步处理数据。

```
1.  getHeroes(){
2.    this.httpClient.get>(`${URL_PREFIX}/heroes`)
3.      .subscribe(
4.        (data: Array) => data.map( i => console.log(i.name, i.country, i.email)),
5.        () => ({/** Error handling code goes here */}),
6.        () => ({/** Observable complete */})
7.     );
8.  }
Listing 16-9
Remote Service Response Typed to a Class in Angular
```

### 注意

与之前的示例不同，我们没有为 `get` 函数的返回值创建一个单独的对象。它返回一个 Observable。我们将函数调用与 `subscribe()` 进行了链式调用。考虑到 `heroes` Observable 在函数其他位置未被使用，这样做是很有用的。创建一个单独的变量是多余的。

类型化对象有助于像 Visual Studio Code 这样的 IDE 提供更好的 IntelliSense。图 16-3 展示了 superhero 对象上的字段列表。

![../images/475625_1_En_16_Chapter/475625_1_En_16_Fig3_HTML.jpg](img/475625_1_En_16_Fig3_HTML.jpg)

**Figure 16-3**

Visual Studio Code IntelliSense on TypeScript object

### 将数据返回给调用函数

在前面的代码示例中，Angular 服务将从远程服务获取的数据记录到控制台。该示例从远程服务（使用 JSON Server 模拟）获取了一个 superhero 列表。如果我们在 Angular 服务中使用 `subscribe()` 函数（类似于清单 16-9 中的第 3 行），那么将会获取到远程服务的结果。如果这些结果可以在组件（或任何其他调用函数）中直接使用，我们可能避免在 Angular 服务函数中进行订阅。清单 16-10 将 `get` 函数调用返回的 Observable 直接返回给调用函数。

```
getHeroes(): Observable> {
return this.httpClient.get>(`${URL_PREFIX}/heroes`);
}
Listing 16-10
Return Observable from HTTP Client to the Calling Function
```

调用函数可以订阅并使用这些数据。在清单 16-11 中，一个组件将返回值设置到一个类变量上。数据由模板在组件中展示。清单 16-12 是该组件的 HTML 模板。第 2 行遍历了 `heroes` 数组引用。

```
1. 
2.  
3.      
10.    
11.  
12.
Listing 16-12
Results from the Angular Service Assigned to a Class Variable
```

```
this.heroService
.getHeroes()
.subscribe(data => this.heroes = data);
Listing 16-11
Results from the Angular Service Assigned to a Class Variable
```

或者，我们可以直接将 Observable 赋值给模板中使用的变量。在清单 16-13 中，变量 `heroes` 的数据类型是 `Observable`。

```
export class SuperheroGridListComponent implements OnInit {
heroes: Observable>;
constructor(private heroService: SuperheroDataService) { }
ngOnInit() {
this.heroes = this.heroService
.getHeroes();
}
}
Listing 16-13
Assign Hero Service Result to An Observable
```

在模板中使用 Async 管道与 Observable 配合。请注意清单 16-14 中第 2 行的突出显示区域。

```
1. 
2.  
3.      
10.    
11.  
12. 
Listing 16-14
Async Pipe on Observable
```

在某些情况下，我们需要更改对象结构，并使用额外的逻辑处理响应数据。在这种情况下，Angular 服务订阅 `HttpClient` 的 `get()` 函数返回的 Observable。它处理数据并将结果返回给调用函数。

该函数不能直接返回结果。考虑到 `subscribe` 回调函数是异步调用的，来自 Angular 服务 `getHeroes()` 函数的控制权已经返回给调用函数。在这种情况下，我们可以从 Angular 服务的 `getHeroes()` 函数创建并返回另一个 Observable 或 Promise。

清单 16-15 返回一个 Observable。

```
1.  getHeroes(): Observable> {
2.    return Observable.create((observer) => {
3.      let results: Array = [];
4.      this.httpClient.get>(`${URL_PREFIX}/heroes`)
5.        .subscribe(
6.          (data: Array) => {
7.            data.map( i => {
8.              // perform additional processing and transformation of data obtained from the service.
9.              results.push(i)
10.            });
11.            observer.next(results);
12               observer.complete();
13.          },
14.          () => ({/** Error handling code goes here */}),
15.          () => ({/** Observable complete */})
16.        );
17.    });
18.  }
Listing 16-15
Angular Service getHeroes() Function Returning Observable
```

第 2 行创建并返回一个 Observable。调用函数持有对该 Observable 的引用。在调用函数中，`subscribe` 函数在由 `getHeroes()` 创建的新 Observable 上被调用。

`Observable` 类上的静态 `create()` 函数充当工厂方法来创建 Observable。它期望一个回调函数，该函数带有一个用于 observer 的输入参数。订阅者（调用函数或组件）可以通过在 observer 上调用 `next()` 函数来访问结果（参见第 11 行）。

由 `HttpClient` 的 `get()` 函数返回的 Observable 在第 5 行被订阅。我们遍历来自远程服务的结果。执行额外的处理或对象结构的转换。在第 8 行，使用了一个占位符用于此目的。之后，我们遍历所有结果，并使用 observer 上的 `next()` 函数将数据发送给调用函数中的订阅者（参见第 11 行）。



### 注意

请点击本章末尾参考资料部分中的链接，以了解更多关于 RxJS 和可观察对象（Observables）的信息。

我们也可以返回一个 Promise（参见清单 16-16）。

```
1.  getHeroes(): Promise<Array<Superhero>>{
2.    return new Promise<Array<Superhero>>( (resolve /*, reject */)=> {
3.      let results: Array<Superhero> = [];
4.      this.httpClient.get<Array<Superhero>>(`${URL_PREFIX}/heroes`)
5.        .subscribe(
6.          (data: Array<Superhero>) => {
7.            data.map( i => {
8.              // 对从服务获取的数据执行额外的处理和转换
9.              results.push(i)
10.            });
11.            resolve(results);
12.          },
13.          () => ({/** 错误处理代码写在此处 */}),
14.          () => ({/** Observable 完成 */})
15.        );
16.    });
17.  }
清单 16-16
返回 Promise 的 Angular Service getHeroes() 函数
```

`getHeroes()` 函数创建并返回一个 Promise（见第 2 行）。`HttpClient` 的 `get()` 方法返回的可观察对象在第 5 行被订阅。我们遍历远程服务的结果，对对象结构执行额外的处理或转换。在第 8 行，为此目的使用了一个占位符。

之后，我们遍历所有结果，并使用 `resolve()` 函数，该函数是 Promise 构造函数中的第一个参数。通过 `resolve`，将数据发送给调用函数。在此示例中，调用函数位于一个组件中。清单 16-17 是使用从服务获取的数据的组件。

```
this.heroService.getHeroes().then( data => this.heroes = data);
清单 16-17
使用 Promise 的 Angular 组件
```

来自 Angular 服务的结果被设置在组件类的一个对象上，即 `heroes`（`this.heroes`）。HTML 模板使用这个组件变量在屏幕上显示结果。参见清单 16-18。

```
1.  
2.  
3.      
10.    
11.  
12.
清单 16-18
显示结果的 Angular HTML 模板组件
```

### 注意

大多数 HTTP 服务，尤其是遵循 REST 标准的服务，会返回与 URL 中指定的 ID 对应的单个实体的数据。考虑一个使用 JSON Server 的示例 URL `http://localhost:3000/heroes/001`，它会返回 ID 为 001 的英雄。我们可以使用 `HttpClient` 实例的 `get()` 方法，配合相应的 URL 来检索单个实体或列表的子集。

### 处理远程服务调用中的错误

Angular 应用需要处理使用远程服务时发生的 HTTP 错误。错误需要被优雅地处理，而不是导致整个页面崩溃。

可观察对象（来自 HTTP 调用或其他来源）的 `subscribe` 函数有三个处理程序：成功、错误和订阅完成（参见清单 16-19）。

```
1.    observableInstance.subscribe(
2.        (data) => ({/** 成功回调 */}),
3.        (error) => ({/** 错误回调 */}),
4.        () => ({/** 完成 */}),
清单 16-19
订阅 Observable
```

在代码示例中你已经看到了成功回调函数。第二个回调函数是错误处理程序。我们可以用它来处理调用远程服务时发生的错误。清单 16-20 的第 8 行和第 9 行使用日志服务来优雅地处理错误。

```
1.  getHeroes(): Observable<Array<Superhero>> {
2.    return Observable.create((observer) => {
3.      let results: Array<Superhero> = [];
4.      this.httpClient.get<Array<Superhero>>(`${URL_PREFIX}/heroes`)
5.        .subscribe(
6.          (data: Array<Superhero>) => ({/** 成功处理程序 */}),
7.          (error) => ({
8.            this.errorHandler.log("获取英雄时发生错误", error);
9.            this.errorHandler.alertFriendlyInfo("获取英雄时发生错误", observer)
10.          }),
11.          () => ({/** Observable 完成 */})
12.        );
13.    });
14.  }
清单 16-20
Observable 处理错误
```

请记住，错误处理程序位于可观察对象的 `subscribe` 函数上。回顾清单 16-20，如果可观察对象是直接从 Angular 服务返回而没有经过 `subscribe()`，那么它就失去了处理错误的能力。如果有多个调用函数，代码就需要集成到所有这些地方。

为了应对这种情况，我们可以使用 `pipe` 方法将错误处理操作符与可观察对象结合。参见清单 16-20 的第 7 行。Angular 服务函数返回一个未经订阅的可观察对象。当错误发生时，Angular 服务仍然会优雅地处理错误。

在清单 16-21 中，我们记录错误信息（见第 9 行）。同时，我们向订阅该可观察对象的调用函数抛出一个错误。我们这样做是因为订阅者需要知道错误已发生，无论 Angular 服务是否记录了它。

```
1. import { Observable, Observer, throwError } from 'rxjs';
2. import { catchError } from 'rxjs/operators';
3. // 为简洁起见，已移除部分代码
4. export class SuperheroDataService {
5.   getHeroes(): Observable<Array<Superhero>> {
6.      return this.httpClient.get<Array<Superhero>>(`${URL_PREFIX}/heroes`)
7.      .pipe(
8.        catchError( (error: HttpErrorResponse) => {
9.           this.errorHandler.log("获取英雄时发生错误", error);
10.          return throwError("获取英雄时发生错误");
11.        }));
12.  }
清单 16-21
Observable 管道错误处理程序
```

### 使用 HttpClient 进行 POST 调用

我们已经看到使用 `HttpClient` 的 GET 调用来获取超级英雄列表。正如本章开头所述，使用 HTTP POST 方法来创建一个实体——即一个新的超级英雄。使用 `HttpClient` 实例上的 `POST` 方法来创建一个新的超级英雄。考虑清单 16-22。

```
createHero(hero: Superhero2){
return this.httpClient
.post(`${URL_PREFIX}/heroes`, hero);
.pipe(
catchError( (error: HttpErrorResponse) => {
this.errorHandler.log("创建英雄时发生错误", error);
return throwError("创建英雄时发生错误");
}));
}
清单 16-22
使用 HttpClient 的 POST 方法
```

第二个参数是要创建的实体。在 POST HTTP 调用中，实体被放在 HTTP 请求的 body 中传输。图 16-4 显示了 POST 调用的网络数据。

![../images/475625_1_En_16_Chapter/475625_1_En_16_Fig4_HTML.jpg](img/475625_1_En_16_Fig4_HTML.jpg)
图 16-4
网络上的 POST 调用

在超级英雄示例应用中，更新创建超级英雄的表单组件以调用新的 Angular 服务函数。在清单 16-23 中，我们注入服务以创建一个实例（见第 7 行）。新的 `createHero` 函数在第 13 行被调用。

```
1. import { SuperheroDataService } from 'src/app/app-http-calls/superhero-data.service';
2. @Component({
3. // 为简洁起见，已移除部分代码
4. })
5. export class CreateSuperheroComponent implements OnInit {
6.  superhero: Superhero;
7.  constructor(private dataService: SuperheroDataService) {
8.    this.superhero = new Superhero();
9.  }
10.  submitForm(){
11.    let hero = this.superhero
12.    this.dataService
13.      .createHero(hero)
14.      .subscribe(data => console.log(data));
15.  }
16. }
清单 16-23
创建超级英雄组件
```

### 注意

直到可观察对象被订阅，POST 调用才会真正执行。仅仅在 `dataService` 实例上调用 `createHero` 并不会触发 API。在本示例中，我们在组件的第 14 行进行了订阅。



### 使用 `HttpClient` 发起 `PUT` 调用

使用 `PUT` 方法的 HTTP 调用与 `POST` 非常相似，但它用于更新实体而非创建实体。系统通过实体上的 ID 来识别需要更新的实体。在 HTTP 调用中，该 ID 在 URL 中指定。与 `POST` 类似，实体在 HTTP 请求体中被发送到远程服务器。在代码清单 16-24 中，我们使用实体 ID 作为参数来创建 URL（见第 3 行）。

```
1.  updateHero(hero: Superhero, heroId: string){
2.    return this.httpClient
3.    .put(`${URL_PREFIX}/heroes/${heroId}`, hero)
4.    .pipe(
5.      catchError( (error: HttpErrorResponse) => {
6.        this.errorHandler.log("更新英雄时出错", error);
7.        return throwError("更新英雄时出错");
8.      }));
9.  }
代码清单 16-24
使用 HTTP 客户端更新实体
```

图 16-5 显示了 `PUT` 调用的网络数据。

![../images/475625_1_En_16_Chapter/475625_1_En_16_Fig5_HTML.jpg](img/475625_1_En_16_Fig5_HTML.jpg)

图 16-5

网络上的 `PUT` 调用

### 注意

与 `PUT` 类似，`PATCH` 是一种用于更新系统中实体的 HTTP 方法。一个 RESTful API 在更新实体时，使用 `PATCH` 来更新字段的子集，而不覆盖整个实体，而 `PUT` 用于更新整个实体。在 `HttpClient` 实例上，我们可以使用 `patch` 函数；但具体行为取决于远程 API 的实现。

### 使用 `HttpClient` 发起 `DELETE` 调用

使用 HTTP `DELETE` 方法从系统中删除一个实体。与 `GET` 类似，`DELETE` HTTP 调用不包含请求体。系统通过唯一的 ID 来识别要删除的实体。该 ID 包含在 URL 中。在代码清单 16-25 中，请参见第 3 行。我们传递了要删除的英雄的 ID。服务实现通常会选择并在系统中标记该实体为待删除状态。

```
1.  deleteHero(heroId: string){
2.    return this.httpClient
3.    .delete(`${URL_PREFIX}/heroes/${heroId}`)
4.    .pipe(
5.      catchError( (error: HttpErrorResponse) => {
6.        this.errorHandler.log("删除英雄时出错", error);
7.        return throwError("删除英雄时出错");
8.     }));
9. }
代码清单 16-25
使用 HTTP 客户端删除实体
```

图 16-6 显示了 `DELETE` 调用的网络数据。

![../images/475625_1_En_16_Chapter/475625_1_En_16_Fig6_HTML.jpg](img/475625_1_En_16_Fig6_HTML.jpg)

图 16-6

网络上的 `DELETE` 调用

## 总结

Angular 通过 `HttpClient` 服务提供了开箱即用的 XHR（`XMLHttpRequests`）调用工具。它是 `@angular/common/http` 模块的一部分。在本章中，我们首先介绍了添加必要依赖项的说明。将远程服务集成分离到一个新模块是一个良好的实践。

本章描述了使用 JSON Server npm 包来模拟 API 响应。JSON Server 是模拟 API 响应的众多选择之一。我们可以使用任何有助于模拟远程服务的包或库。

本章还解释了如何使用 `HttpClient` 实例上的 `get()` 方法来检索数据。它使用 `GET` 方法进行 HTTP 调用。使用 `HttpClient` 实例上的 `post()` 方法来创建实体。它使用 `POST` 方法进行 HTTP 调用。使用 `HttpClient` 实例上的 `put()` 或 `patch()` 方法来更新实体。它分别使用 `PUT` 或 `PATCH` 进行 HTTP 调用。使用 `HttpClient` 实例上的 `delete()` 方法来删除实体。它使用 `DELETE` 方法进行 HTTP 调用。

## 练习

以 JSON 格式创建恐龙数据。将文件保存为 `.json` 扩展名。使用 JSON Server（或任何其他模拟工具）将数据作为远程服务提供。

使用本书中创建的屏幕，将恐龙列表屏幕与远程服务集成。使用 `GET` 调用来检索数据。

使用 `GET` 调用按 ID 检索数据，将详细信息屏幕与远程服务集成。在浏览器 URL 和 XHR 调用中指定恐龙 ID。

使用远程服务集成一个用于创建恐龙的响应式表单。使用 `POST` 调用来创建恐龙实体。

### 索引

### A, B

Angular 框架，异步函数调用

### C

变更检测，Ajax 调用，组件树，默认策略，JavaScript API，`OnPush` 策略，用户交互，类绑定，布尔变量，CSS 类，`ngClass` 指令，`showBorder`，组件，组件树，创建，DOM 树，元素和子组件，封装，事件处理器，页脚组件，HTML 模板代码，输入元素，ngOnChanges，提供者，选择器，值设置器函数，样式属性，styleUrls，templateUrl，视图提供者，CSS 类

### D

数据绑定，导入表单模块，插值，`ngModel` 指令，日期选择器控件，默认值，过滤不需要的日期，自定义逻辑，最小值和最大值，表单字段，导入模块，`MatNativeDateModule`，开关切换，年份和多年份视图，依赖注入，组件级别，计数器实现，模板中的计数器值，`HitCounter` 组件，`incrementCounter` 函数，模块级别，服务提供者，组件级别，`incrementCounter` 函数，模块级别，`remove` 函数，返回函数，不同级别，设计语言，品牌价值，组件，定义，排版，用户体验，指令，属性，组件，遍历数组，局部变量，`ngStyle` 指令，结构型，switch case，使用 `if…else` 条件，使用 `ng-container`，使用 `ng-template`

### E

ECMAScript，事件绑定，按钮点击事件，组合属性绑定，下拉菜单变更事件，输入事件和处理器，扩展面板指令，导入模块

### F

文件和目录，应用代码，应用组件，`app-routing.module.ts`，根模块，配置文件，`angular.json`，`Package.json`，`tsconfig.json`，`tslint.json`，`/src` 文件夹，`index.html`，`main.ts` 文件，TypeScript 配置文件

### G

网格列表组件，创建，导入模块

### H, I

`HttpClient` 服务，`Async pipe`，控制台日志，`DELETE` 方法，`getHeroes()` 函数，错误处理，HTTP 调用，`HttpClientModule`，模拟数据，`observable class`，`POST` 方法，主应用模块，`PUT` 方法，远程服务，RESTful API，服务调用，`subscribe()` 函数

### J, K

JavaScript 模块，匿名函数，`export`，`import`，JavaScript Promises，调用函数，构造函数，错误处理器，函数回调，JavaScript 阶段

### L

生命周期钩子函数，列表，Material Design，操作列表组件，创建，空组件导出选项，网格列表组件创建，导入模块，处理器函数，日志，导入模块，导航路由配置，选择列表，TypeScript 代码组件



### M

Material Design 卡片操作组件与指令、内容创建、页脚、图片与视频、导入模块、副标题、标题、芯片（chips）、添加项目、取消、图标、导入模块、`mat-chip` 元素、`matChipInputTokenEnd` 事件、分组选项、输入元素、`mat-form-field` 组件、外观、`create-superhero` 组件、浮动标签、提示文本、导入模块、`matInput` 指令、必填属性、文本区域、自动调整大小、文本字段、`mat-select` 和 `mat-option` 组件、多选选项、选项卡、导入模块、标签属性、根组件、路由集成、模型、对话框、访问数据、同意按钮、底部操作表、访问数据、附加配置、取消、确认消息、默认配置、导入模块、父组件、发送数据、TypeScript 文件、组件、取消操作、`CancelConfirmDialogComponent` 类、属性、确认和取消按钮、默认配置、指令、HTML 模板、导入模块、启动 Material 参数（或配置）、父组件、Snackbar、附加配置、删除按钮、导入模块、`open()` 函数、模块、Angular 代码、`app.module.ts`、bootstrap、`BrowserModule`、declarations、imports、`Ngmodule`、超级英雄、Material Design 模块、应用模块、导入与导出、个人资料、工具栏组件、MV* 框架、MVC 模式

### N, O

`ng serve` 命令

### P, Q

属性绑定、`bind-disabled` 语法、`isOptionsDisabled`、TypeScript 类

### R

JavaScript 响应式扩展 (RxJS)、可观察对象、远程服务 API、用户提示与对话框创建、响应式表单、表单控件创建、访问数据快照、捕获变化、`FormBuilder` 实例、分组值、HTML 模板、多个 `FormControl` 对象、设置值、快照、导入 `ReactiveFormsModule`、验证器、电子邮件、错误标志、`maxLength`、`minLength`、pristine/dirty、必填状态与错误、touched/untouched、valid/invalid、路由、默认路由、导入模块、多路由、路由配置、路由参数、`ActivatedRoute` 服务、链接、链接、可选导航、可观察对象、可选路由参数、快照、路由出口、链接到路由、导航、未定义路由

### S

脚本、构建脚本、lint 脚本、启动脚本、服务、用例、创建、侧边栏组件、创建、配置、导出、实现、导入模块、链接与 div 元素、菜单按钮、示例应用、滑块、复选框、反馈评级、`formControlName`、`formGroup` 和 `ForformControl`、导入模块、`onSliderChange` 函数、开关、值属性、样式绑定、`ngStyle` 指令、样式值

### T, U

模板驱动表单、dirty/pristine 字段、touched/untouched 字段、valid/invalid 字段、默认状态、禁用提交/保存表单、错误消息、导入模块、模型对象创建、组件、getter 函数、`ngModel`、文本字段、双向数据绑定、TypeScript 类、包裹表单控件、打印表单状态、验证与错误、电子邮件、`maxlength`、`minlength`、必填属性、工具栏、操作、颜色主题、导入模块、多行、路由集成、TypeScript 和 Material Design、Angular CLI 安装、Material 原理图（schematic）、功能、修改模板、模块参考、Node.js 包安装、字体与设计图标、样式表/主题、包管理器 npm、Yarn、路由选项、启动脚本、剧情线、Visual Studio Code、排版

### V, W, X, Y, Z

验证器、电子邮件、错误标志、`maxLength`、`minLength`、pristine/dirty、必填状态与错误、touched/untouched、valid/invalid
