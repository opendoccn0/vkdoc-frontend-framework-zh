# 5. 处理实时数据

Sourabh Mishra\^(a\*)

\^a IECE Digital, 印度班加罗尔

在本章中，你将学习如何从服务器端获取实时数据，并使用 Angular 将其渲染到 Highcharts 中。要处理实时数据，你必须配置并向后端服务（例如 Web API、WCF、Web Services、REST Services 等）发送请求，该服务可以从服务器获取数据，其响应将为 Highcharts 系列提供数据。本章将讨论 Web API，以及如何使用 Visual Studio 开发一个 Web API，并在你的单页应用程序中消费此 Web API，以渲染实时数据。

## Web API

API 是 *application programming interface*（应用程序编程接口）的缩写，而 Web API 是一种业务逻辑接口，用户可以在其中消费和访问（基于权限的）特定功能的方法。这些方法被称为 *resources*（资源），并且这些方法位于 HTTP 动词层。一个 Web API 有四种常见的动词：

* `HttpGet`
* `HttpPost`
* `HttpPut`
* `HttpDelete`

它们分别对应：

* `HttpGet` - 读取
* `HttpPost` - 插入（创建）
* `HttpPut` - 更新
* `HttpDelete` - 删除

图 5-1 说明了 Web API 服务中的这种请求-响应模型。

![](img/488279_2_En_5_Fig1_HTML.jpg)

*Web API 的示例模型。它包括一个通过双箭头连接到业务逻辑服务的数据库。逻辑服务包含 get、post、put 和 delete。它连接到苹果、Windows、安卓、Internet Explorer 和 Chrome 图标。*

**图 5-1** Web API 框架

例如，你编写了一个方法来访问和分享实时市场数据，并托管了你的服务。现在，如果另一个应用程序想要访问你的服务来获取数据，它将消费那个特定的 Web API，也就是通过 HTTP 协议访问的那个。顾名思义，Web API 在 Web 上工作。Web API 是一个出色的框架，因为它可以覆盖众多客户端；浏览器、物联网应用程序和移动设备都可以非常快速地访问/消费它们。

图 5-1 显示了三个部分：

* 数据库
* Web API
* 浏览器和设备

请求从浏览器或移动应用程序发送到 Web API 服务。在 Web API 中，所有方法和业务逻辑都已编写好。如果请求的资源被允许访问某个方法，下一步它将访问数据库并获取信息，然后根据你的返回类型，以 XML 或 JSON 的形式返回响应。

### 什么是 REST？

REST 是 *representational states transfer*（表述性状态转移）的缩写，它是一种架构模式。Roy Fielding 在 2000 年他的博士演示中首次引入了 REST。在 REST 中，通信始终是无状态的。这里的 *stateless*（无状态）意味着，如果你发送一个请求，在得到响应后，连接关系就会断开，因此你必须发送一个新请求并获取一个新响应。如果你想保持状态，可以将其保存在客户端。在 REST 中，你可以为同一个资源方法定义多种响应，因此你可以获得 JSON、XML、CSV、JPG、PDF、HTML 等格式的响应。REST 使用 HTTP 方法以 get、put、post 和 delete 的形式操作资源。

以下是 JSON 格式的一个示例，它来自某个响应：

```json
{"studentId":1,"studentName":"ram","phone":982641***,"address":"delhi"}
```

这里每个资源/方法都有一个唯一的标识符，发送请求以访问某个方法并获取响应。例如：

* `Get`: `https://localhost:5001/api/getStudents/`
* `Post`: `https://localhost:5001/api/AddStudent/`
* `Put`: `https://localhost:5001/api/UpdateStudent/`
* `Delete`: `https://localhost:5001/api/DeleteStudent/`

现在，让我们使用 Highcharts 构建一个包含 Angular 和 Web API 的项目。

## 使用 Visual Studio 开发 Web API

这个应用非常简单。你将根据学生在特定科目上的成绩创建一个折线图。对于这个应用，你有两个不同的部分。在服务器端，你将使用 Entity Framework 编写一个带有 SQL Server 数据库的 Web API 服务。对于另一端，你将使用在第 3 章中开发的 Angular 应用。在本章中，你将只使用 Web API 来增强这个应用。

要创建 Web API 应用程序，请打开 Visual Studio 并转到 文件 ➤ 新建 ➤ 项目 ➤ 选择 Asp.Net Core Web 应用程序（图 5-2）。

![](img/488279_2_En_5_Fig2_HTML.jpg)

*“创建新项目”的截图。它有一个用于搜索项目模板的搜索选项。在列出的模板中，A S P dot net core web application 被高亮显示。其下方提到了它的描述：c hash、windows、Linux、mac O S 和 web。*

**图 5-2** 使用 Visual Studio 创建新的 Web API

单击“下一步”按钮。你将看到图 5-3 所示的界面。

![](img/488279_2_En_5_Fig3_HTML.jpg)

*“配置新项目”窗口的截图。其中包含一个 A S P dot net core web application，并填写了项目名称、位置和解决方案名称。右下角有“上一步”和“创建”选项。项目名称和创建选项被高亮显示。*

**图 5-3** 配置新项目

在这里，你可以设置项目的项目名称和位置路径（你想要保存到的特定目录）。填写这些字段后，单击“创建”按钮。

接下来，你将创建一个 Web API 项目（图 5-4），因此选择 API 并单击“创建”按钮。你的新 Web API 将被创建。一旦创建了你的 API，你将能够在解决方案资源管理器中看到所有相关文件和文件夹。让我们了解一下解决方案资源管理器，以及新的 Web API 项目附带哪些文件和文件夹。

![](img/488279_2_En_5_Fig4_HTML.jpg)

*标题为“创建新的 A S P dot net core web application”的窗口截图。在列出的模板中，带有描述的 A P I 被高亮显示。右侧是“身份验证”和“高级选项”，其中勾选了“为 H T T P S 配置”。“创建”按钮在下方高亮显示。*

**图 5-4** 项目模板选择界面

### 解决方案资源管理器

在 Visual Studio 中，解决方案资源管理器是你查看项目文件结构的地方。在一个解决方案中，你可以看到多个项目。在这里，你可以为你的项目添加/删除文件或项目，以及包含/排除文件。

图 5-5 显示了解决方案资源管理器。如果你在 Visual Studio 中看不到它，请转到 视图 ➤ 解决方案资源管理器，你将看到图 5-5 所示的信息。

![](img/488279_2_En_5_Fig5_HTML.jpg)

*标题为“解决方案资源管理器”的窗口截图。它列出了 Web App、Properties、Controllers、app settings dot JSON、program 和 startup 等选项。在 Properties 下，Launch settings dot JSON 被高亮显示。*

**图 5-5** 解决方案资源管理器

让我们逐一浏览所有需要的文件和文件夹。

* `Dependencies`：此文件夹用于存放所有项目相关的依赖项，例如 NuGet 相关包、项目分析器相关包和 SDK 相关包。你可以根据需求在此处添加更多依赖项。
* `Properties`：此文件夹包含`launchSettings.json`文件。你可以在该文件中设置与项目启动相关的设置，即当按 F5 运行项目时，决定具体运行哪一个 API，以及放置环境变量。
* `Controller`：这是 Web API 最重要的文件夹，因为你在此添加所有 API 控制器，并编写方法和业务逻辑。
* `appSettings.json`：所有与应用相关的设置均在此处配置。
* `Program.cs`：所有基于 ASP.NET Core 的项目都是从控制台应用程序启动的。`Program.cs`是执行入口点；你可以在此处看到`Main`方法。此方法与`startup.cs`相连接，并是运行应用程序所必需的。
* `Startup.cs`：该文件负责项目的所有配置方法。以下部分描述了所需的方法。

### ConfigureService()

你可以在`Startup.cs`中找到`ConfigureService()`方法。它负责设置所有与依赖注入相关的内容。请注意，.NET Core 内置了 IOC 容器概念，因此无需第三方容器。

但什么是依赖注入？在面向对象编程的世界中，你创建类，并且每当需要使用这些类时，就创建对象。例如，你有一个名为`Maths`的类：

```csharp
public class Maths
{
    public int Add(int a, int b)
    {
        int c = a + b;
    }
}
```

对于这个`Maths`类，如果你想访问其方法，必须通过以下方式创建`Maths`类的对象：

```csharp
var obj = new Maths();
```

如果你想访问该对象的方法，必须像这样调用：

```csharp
obj.Add(12, 3);
```

这涉及到对象创建的问题。如果你不想以这种方式创建对象，可以选择使用 IOC（控制反转）。当你希望将对象创建的任务交给其他人处理时，这被称为 IOC 模式，而依赖注入是实现 IOC 的方式。通过使用依赖注入，你无需每次都创建对象，这一过程会自动处理。实现依赖注入的一种方法是将对象注入到构造函数层级。在后续章节中，你将进一步探讨这一概念。

## Configure()

`Configure()`是你在`Startup.cs`中可以找到的另一个方法。在此方法中，你可以设置应用程序的请求管道，即决定请求处理的先后顺序。.NET Core 旨在使你的应用轻量化，因此你只需在此处调用必要的依赖和请求。

## Routing

在浏览器中，每当你想要打开一个网站时，都需要一个 URL。每个 URL 都有一个路径，例如`www.apress.com/in/about`。在这个 URL 中，`/in/about`是特定页面的地址。这也有助于 SEO（搜索引擎优化）。这里你不需要映射到文件，因此路由是一种将请求发送到特定 URL 路径的概念。它会以响应的形式返回结果。

## 属性路由

在 ASP.NET Web API 中，你可以非常轻松地实现属性路由。这使你能够精确处理用户请求的路径。如果你打开`ValuesController.cs`，会看到类似这样的代码：

```csharp
[Route("api/[controller]")]
```

这里的`Route`类为 values 控制器定义了路由方式，这意味着每当你想在应用中使用该控制器时，必须调用 API/控制器名称，然后是方法名称，依此类推。你也可以这样定义：

```csharp
[Route("api/values")]
```

现在打开`ValuesController.cs`，如清单 5-1 所示。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class ValuesController : ControllerBase
    {
        // GET api/values
        [HttpGet]
        public ActionResult<IEnumerable<string>> Get()
        {
            return new string[] { "value1", "value2" };
        }

        // GET api/values/5
        [HttpGet("{id}")]
        public ActionResult<string> Get(int id)
        {
            return "value";
        }

        // POST api/values
        [HttpPost]
        public void Post([FromBody] string value)
        {
        }

        // PUT api/values/5
        [HttpPut("{id}")]
        public void Put(int id, [FromBody] string value)
        {
        }

        // DELETE api/values/5
        [HttpDelete("{id}")]
        public void Delete(int id)
        {
        }
    }
}
```

**清单 5-1** `ValuesController.cs`

为了更详细地理解`ValuesController.cs`文件，请参考以下列表：

- `ControllerBase`：这是不支持视图的控制器基类。`ControllerBase`提供了许多对处理 HTTP 请求非常有用的方法。

- `ApiController`：使用此属性修饰的控制器将被配置为具有针对构建 API 改进开发者体验的特性和行为。当在程序集上应用此属性时，该程序集中的所有控制器都将被视为具有 API 行为的控制器。

- `ActionResult`：`ActionResult`在 ASP.NET Core 2.1 中引入，它是 API 控制器操作的返回类型。通过使用`ActionResult<type>`，你可以返回方法中定义的类型值。

`ActionResult`基于 HTTP 方法工作。以下是 Web API 中常用的方法列表：

- `HttpGet`：用于检索数据。成功的 GET 方法会返回 200 状态码（OK）。

- `HttpPost`：用于插入/创建记录。`Post`方法创建新资源并返回 201 状态码。如果没有结果，则返回 204 状态码（无内容）。如果发生错误或客户端请求发送了错误数据，则会返回 400 状态码（错误请求）。

- `HttpPut`：用于更新记录。它返回 201 作为状态码。204 表示输出中无内容。409 状态码表示冲突。

- `HttpDelete`：用于删除记录。如果删除成功，将返回 204 状态码。如果资源不存在，将返回 404 状态码（未找到）。

现在，是时候创建一个新的 Web API 控制器了。打开解决方案资源管理器。右键单击 Controller 文件夹 ➤ 添加 ➤ 控制器（图 5-6）。

![图 5-6 添加新控制器](img/488279_2_En_5_Fig6_HTML.jpg)

选择 API 控制器 ➤ 空，然后点击“添加”按钮（图 5-7）。你将看到图 5-8 所示的屏幕。

![图 5-8 添加空 API 控制器](img/488279_2_En_5_Fig8_HTML.jpg)

![图 5-7 添加新 API 控制器](img/488279_2_En_5_Fig7_HTML.jpg)

现在该为你的控制器命名了。在本演示中，请使用`StudentController`，然后点击“添加”按钮（图 5-8）。点击“添加”按钮后，你将得到清单 5-2 所示的代码。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading.Tasks;
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;

namespace WebApp.Controllers
{
    [Route("api/[controller]")]
    [ApiController]
    public class StudentController : ControllerBase
    {
    }
}
```

现在，我们要开始处理数据库相关活动了，因为你将要创建实时数据、获取这些数据，并将其渲染到 Highcharts 中。

## 创建数据库

如果你已经有数据库和表，可以跳过本节。创建数据库时，请根据你的需求选择数据库程序，例如 SQL Server、Oracle 或 MySQL。唯一需要记住的是用于连接的数据库服务器名称和数据库名称。在本章中，我将使用 Visual Studio 自带的 SQL Server。

如果你想继续操作，请进入“视图” ➤ “打开 SQL Server 对象资源管理器”（图 5-9）。

![图 5-9](img/488279_2_En_5_Fig9_HTML.jpg)

1.  打开 Local DB。

![图 5-10](img/488279_2_En_5_Fig10_HTML.jpg)

2.  右键单击“数据库”，然后选择“添加新数据库”。

3.  设置数据库路径和名称，然后单击“确定”按钮（图 5-10）。

![图 5-11](img/488279_2_En_5_Fig11_HTML.jpg)

4.  你可以在列表中看到你的数据库。打开它，里面是空的，所以让我们创建一个新表。

5.  要创建新表，请在表文件夹前面右键单击。添加新表（图 5-11）。

6.  粘贴以下代码，然后单击“更新”按钮：

# 创建表与数据

```sql
CREATE TABLE [dbo].StudentMarksNOT NULL,
[Name]           NVARCHAR (50) NULL,
[English]        INT NULL,
[Maths]          INT NULL,
[Science]        INT NULL,
PRIMARY KEY CLUSTERED ([Id] ASC)
);
```

![](img/488279_2_En_5_Fig12_HTML.jpg)

7.  单击“更新”按钮后，你会看到一个新表，名为`StudentMarks`。

8.  现在该添加一些数据了。在新创建的表前面右键单击，选择“查看数据”（图 5-12）。

![](img/488279_2_En_5_Fig13_HTML.jpg)

9.  这时你会看到一个基于行和列的界面来添加记录，所以请以行和列的形式添加数据。你的表数据将被存储起来。见图 5-13。

## 添加 Entity Framework

Entity Framework 是一个 ORM（对象关系映射）框架；它为用户提供了一种自动化机制来获取和存储数据库中的数据。Entity Framework 是 ADO.NET 的扩展版本。在本演示中，你已经有了一个数据库和表，因此这种情况将采用数据库优先的方法。这是开发人员在数据库表和存储过程已经存在并希望使用它们时选择的方法。

第一步，你必须从 NuGet 包管理器安装 Entity Framework Core 工具。因此，请进入“工具” ➤ “NuGet 包管理器” ➤ “程序包管理器控制台”。运行以下命令：

```
PM>Install-Package Microsoft.EntityFrameworkCore.SqlServer
PM> Install-Package Microsoft.EntityFrameworkCore.Tools
```

对于数据库优先的方法，你必须在程序包管理器控制台窗口中运行`Scaffold-DbContext`命令。进入“工具” ➤ “NuGet 包管理器” ➤ “程序包管理器控制台”。运行以下命令：

```
Scaffold-DbContext "Server=(localdb)\MSSQLLocalDB;Database=SchoolDb;Trusted_Connection=True;" Microsoft.EntityFrameworkCore.SqlServer -OutputDir Models
```

请注意，你必须根据你的要求更改数据库名称、服务器名称和受信任的连接。

以下是上述命令的描述：

- `Scaffold-DbContext`：此命令为现有数据库生成 Entity Framework 模型。

- `Server`：数据库服务器名称

- `Database`：创建时的数据库名称，例如`SchoolDb`

- `Trusted_Connection`：用于使用 Windows 安全受信任连接。如果你想设置数据库 ID 和密码，则必须删除此项。

- `–OutputDir`：你想要添加模型类和 DbContext 文件的文件夹名称

运行此命令后，它会在`Models`文件夹中为你生成两个文件：

- `StudentMarks.cs`

- `StudentDbContext.cs`

`StudentMarks.cs`是表的模型类。在本演示中，你只创建了一个表，因此你只会得到一个模型类。如果你根据需要创建了更多表，你将获得更多表文件。`StudentDbContext.cs`与表关系映射和数据库的完整模型相关。

现在该在 Web API 中编写一些代码来从表中获取数据了。打开`StudentController.cs`并将清单 5-3 中的代码复制进去。

```csharp
using System;
using System.Linq;
using Microsoft.AspNetCore.Mvc;
using WebApp.Models;
namespace WebApp.Controllers
{
[Route("api/[controller]")]
[ApiController]
public class StudentController : ControllerBase
{
SchoolDbContext schoolDbContext = new SchoolDbContext();
[HttpGet]
public ActionResult GetStudents()
{
var query = schoolDbContext.StudentMarks.ToList();
return Ok(query);
}
}
}
```

如果你查看`StudentController.cs`的代码，会发现为`SchoolDbContext`创建了一个对象，它负责连接数据库以及所有表、视图和存储过程。

```csharp
SchoolDbContext schoolDbContext = new SchoolDbContext();
```

接下来，有一个名为`GetStudents()`的方法。在调用时，此方法将从数据库中获取数据。

```csharp
[HttpGet]
public ActionResult GetStudents()
{
var query = schoolDbContext.StudentMarks.ToList();
return Ok(query);
}
```

这里创建一个名为`query`的变量，并将`StudentMarks`列表获取到该变量中。之后，返回`OK(query)`，这意味着将返回一个 OK 协商内容结果。

现在，是时候运行 Web API 了。如果希望将此学生控制器方法作为默认 API，即每次运行该项目时都会自动执行它，请进行以下更改。

转到解决方案资源管理器 ➤ 属性 ➤ 打开`launchSettings.json`文件，并将清单 5-4 中的更改添加到`launchUrl`部分。

```json
{
"$schema": "http://json.schemastore.org/launchsettings.json",
"iisSettings": {
"windowsAuthentication": false,
"anonymousAuthentication": true,
"iisExpress": {
"applicationUrl": "http://localhost:54066",
"sslPort": 44396
}
},
"profiles": {
"IIS Express": {
"commandName": "IISExpress",
"launchBrowser": true,
"launchUrl": "api/student",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
},
"WebApp": {
"commandName": "Project",
"launchBrowser": true,
"launchUrl": "api/student",
"applicationUrl": "https://localhost:5001;http://localhost:5000",
"environmentVariables": {
"ASPNETCORE_ENVIRONMENT": "Development"
}
}
}
}
```

清单 5-4

`launchSettings.json`

在`launchSettings.json`代码中，注意`launchUrl`更改为`"api/student"`：

```json
"launchUrl": "api/student",
```

以上步骤完全取决于你。如果想跳过这一步，你可以直接运行 Web API，然后在浏览器的地址栏中更改它。要运行 Web API，请转到解决方案资源管理器，右键单击项目 ➤ 调试 ➤ 启动新实例。见图 5-14。

![图 5-14：在 Visual Studio 项目中运行 Web API](img/488279_2_En_5_Fig14_HTML.jpg)

图 5-14：在 Visual Studio 项目中运行 Web API

单击“启动新实例”按钮后，它将运行你的项目。运行项目后，你将获得图 5-15 中的输出。

![图 5-15：api/student/getStudent 以 JSON 格式返回数据](img/488279_2_En_5_Fig15_HTML.jpg)

图 5-15：`api/student/getStudent`以 JSON 格式返回数据

如图 5-15 所示，你收到了 JSON 格式的响应。你的 API 运行正确，因此你也可以获取数据。现在是时候开发你的 Angular 应用，将 API 数据渲染到 Highcharts 中。

## Angular-Highcharts UI 应用

在第 3 章中，你创建了一个 Angular 应用。这里将继续使用同一个项目，但会做一些更改。让我们开始处理 Angular-Highcharts UI 应用。

### Angular 中的服务

服务是可以从多个组件访问的代码。服务的定义都有其目的。如果你想让代码模块化和可重用，服务是最佳选择。Angular 中的服务可以用作仓库。在仓库模式中，每个服务类负责一个目的。例如，`StudentService`负责学生相关的功能，如`AddStudent()`、`UpdateStudent()`和`GetStudentDetails()`。

让我们在 Angular 中创建一个新服务。打开你在第 3 章创建的`myFirstAngularHighchart`应用。现在，在 Visual Studio Code 的终端窗口中运行以下命令来创建服务：

```
ng generate service service/studentservice
```

该命令将生成一个名为`studentService`的新服务，位于`service`文件夹中（`service`文件夹由该命令自动创建）。

从`service`文件夹中打开`studentservice.service.ts`，你将得到清单 5-5 中的代码。

```typescript
import { Injectable } from '@angular/core';
@Injectable({
providedIn: 'root'
})
export class StudentserviceService{
constructor() { }
}
```

清单 5-5 `studentservice.service.ts`

我们来审查一下代码。在第一行，你可以看到一个`Injectable`装饰器。为此，你使用`import`导入`Injectable`，如`import { Injectable } from '@angular/core'`所示。你可以看到在`Injectable`装饰器中，你将其设置为根注入器（`providedIn: 'root'`），这意味着该特定服务对于此应用中的任何组件或任何服务级别都是可访问的。

现在，你将创建一个模型类来绑定来自 Web API 响应的数据。要创建模型类，请在 Visual Studio 中运行以下命令：

```
ng generate class  model/marksModel
```

此命令将为你生成一个模型类。现在将清单 5-6 中的代码粘贴到文件中。

```typescript
export class MarksModel
{
english: string = "";
maths: string = "";
science: string = "";
name: string = "";
}
```

清单 5-6 `marks-model.ts`

在这段代码中，有一个名为`MarksModel`的类和四个属性。你可以根据需求添加更多属性。

现在回到`Studentservice.service.ts`类。你将向 Web API 项目发送请求，并获取`MarksModel`类型的响应。将清单 5-7 中的完整代码复制到`studentservice.service.ts`中。

```typescript
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { MarksModel } from '../model/marks-model';
import { Observable } from 'rxjs';
@Injectable({
providedIn: 'root'
})
export class StudentserviceService {
constructor(private http: HttpClient) {
console.log('StudentserviceService called');
}
Get(url: string): Observable {
return this.http.get(url);
}
}
```

清单 5-7 `studentservice.service.ts`

现在我们来理解这段代码。这里添加了`HttpClient`。`HttpClient`模块是向 Web API 发送请求所必需的，因此你添加了以下行：

```typescript
import {HttpClient} from '@angular/common/http'
```

在下一行，你调用了`MarksModel`；如你所知，你刚刚创建了一个 Model 类。在下一行，你从 RxJs 调用了`Observable`。`Observable`帮助你的应用在发布者和订阅者之间传递消息。在这里，方法在消费者订阅之前永远不会执行。`Observable`可以处理任何类型的值，如消息、字面量和事件。`Observable`用于检索数据。`Observable`有助于处理异步数据，例如来自后端数据库或服务的数据。在这里，事件被视为一个集合。RxJs 代表 JavaScript 的响应式扩展，它用于使用`Observable`进行异步编程。使用 RxJs，你可以在服务器端使用 Node.js，也可以在浏览器端工作。这里的异步意味着你将调用方法并注册通知以在结果可用时接收，因此通过这种方法，你的网页永远不会变得无响应。

现在来看构造函数级别。你注入了`HttpClient`（这是 Angular 中依赖注入的最佳示例），因此你可以向 Web API 发送 get 请求。

```typescript
constructor(private http: HttpClient) {
}
```

接着，你需要一个 `Get` 方法，用于发送 `http.get` 请求。该方法名为 `Get(url)`，包含一个参数 `url`。该 `url` 来源于调用方，也就是本应用程序中的一个组件。当方法获取到 `url` 后，它会向 web API 发送一个 `http.get` 请求。方法的返回类型是 `MarksModel[]` 数组，因为从 web API 获取的数据是以集合形式呈现的，这就是为什么这里使用数组。在这个例子中，URL 将是 `https://localhost:5001/api/student`。（注意：你的端口号可能不同，请提供正确的端口号。参考图 5-15。）

在图 5-15 中，你可以看到 `https://localhost:5001/api/student` 这个 URL。如果你想访问学生 API，你必须调用这个特定的 URL。

```typescript
Get(url: string): Observable {
return this.http.get(url);
}
```

现在，我们需要在 `app.module.ts` 层面调用 `httpClient`，因此要添加 `HttpClientModule`，因为访问 web API 需要它。将清单 5-8 中的代码复制到 `app.module.ts` 文件中。

```typescript
import { BrowserModule } from '@angular/platform-browser';
import { NgModule } from '@angular/core';
import {HttpClientModule} from '@angular/common/http';
import { AppRoutingModule } from './app-routing.module';
import { AppComponent } from './app.component';
import { HighchartsChartComponent } from 'highcharts-angular';
@NgModule({
declarations: [
AppComponent,
HighchartsChartComponent,
],
imports: [
BrowserModule,
HttpClientModule,
AppRoutingModule
],
//providers: [StudentserviceService],
bootstrap: [AppComponent]
})
export class AppModule{ }
```

清单 5-8 `app.module.ts`

现在，我们要处理组件层面。将清单 5-9 中的代码复制到 `student-marks.component.ts` 文件中。

# 代码清单 5-9：`student-marks.component.ts`

```typescript
import { Component, OnInit } from '@angular/core';
import { MarksModel } from '../model/marks-model';
import { StudentserviceService } from '../services/studentservice.service';
import * as Highcharts from 'highcharts';
@Component({
selector: 'app-student-marks',
templateUrl: './student-marks.component.xhtml',
styleUrls: ['./student-marks.component.css']
})
export class StudentMarksComponent {
studentModel: MarksModel[] = [];
url: string = 'https://localhost:7050/api/Student';
studentNames: any;
constructor(private studentservice: StudentserviceService) {
}
public options: any = {
chart: {
type: 'line',
},
title: {
text: 'Real Time Data Example'
},
credits: {
enabled: false
},
xAxis: {
categories: ['English', 'Maths', 'Science']
},
yAxis: {
title: {
text: 'Marks'
},
},
series: [],
}
ngOnInit() {
this.getApiResponse(this.url).then(
data => {
constsubjectMarks:any = [];
const names: any = [];
data?.forEach(row => {
consttemp_row = [
row.english,
row.maths,
row.science
];
names.push(row.name);
subjectMarks.push(temp_row);
});
this.studentModel = subjectMarks;
this.studentNames = names;
var dataSeries = [];
for (var i = 0; i {
console.log('Something went wrong.');
})
}
getApiResponse(url:string) {
return this.studentservice.Get(this.url)
.toPromise().then(res => {
return res;
});
}
}
```

## 代码解析

接下来，我们逐行理解清单 5-9。这段代码是对你在第 3 章和第 4 章中开发的组件的增强。你引入了 `MarksModel` 和 `StudentserviceService` 以供引用。

```typescript
import { MarksModel } from '../model/marks-model';
import { StudentserviceService } from '../services/studentservice.service';
```

接下来是三个变量：`studentModel`、`url` 和 `studentNames`。`studentModel` 用于从服务获取成绩数据，`url` 用于向 web API 发送请求，`studentNames` 用于收集姓名。

```typescript
studentModel: MarksModel[] = [];
url: string = 'https://localhost:7050/api/Student';
studentNames: any;
```

然后你将 `studentserviceService` 注入（依赖注入的一个示例）到构造函数中。

```typescript
constructor(private studentservice: StudentserviceService) {
}
```

接着，你为 Highcharts 编写代码，在 `options` 中定义图表的所有基本属性。

在代码的最后一部分，你创建了一个名为 `getApiResponse(url)` 的方法；该方法负责向 `studentService` 的 `Get()` 方法发送请求。参考以下代码：

```typescript
getApiResponse(url:string) {
return this.studentservice.Get(this.url)
.toPromise().then(res => {
return res;
});
```

现在我们来讨论 `ngOnInit()` 函数。当组件加载完成时，该函数会在 Angular 的生命周期中开始运行，因此你可以将其视为一种页面加载事件方法。一旦 `student-marks.component.ts` 加载完成，此方法便开始执行。

```typescript
ngOnInit() {
this.getApiResponse(this.url).then(
data => {
constsubjectMarks:any = [];
const names: any = [];
data?.forEach(row => {
consttemp_row = [
row.english,
row.maths,
row.science
];
names.push(row.name);
subjectMarks.push(temp_row);
});
this.studentModel = subjectMarks;
this.studentNames = names;
var dataSeries = [];
for (var i = 0; i {
console.log('Something went wrong.');
})
}
```

在 `ngOnInit()` 代码中，你调用了 `getApiResponse(url)` 方法。此方法调用 `studentService`，并使用 `array.ForEach` 循环获取响应，将记录逐条存入 `temp_row` 变量中。

下一步，你将这个列表推送到 `studentNames` 和 `studentMarks` 数组类型的变量中。在 `dataSeries`（构建图表最关键的部分）中，你定义了 `data` 和 `name` 属性，因此 `data` 属性将按此方式构建。参考以下代码：

```typescript
[{
name: 'StudentName1',
data: [marks1, marks2, marks3]
}, {
name: 'StudentName2',
data: [marks1, marks2, marks3]
}, {
name: 'StudentName3',
data: [marks1, marks2, marks3]
}, {
name: 'StudentName4',
data: [marks1, marks2, marks3]
}],
```

然后你定义了 `options.series`，并在下一行调用 `Highcharts.chart` 来构建一个 `'container <div>'`。

现在，是时候将代码写入 `student-marks.component.xhtml` 了。将列表 5-10 中的代码复制到 `app.component.xhtml` 文件中。

## 代码清单 5-10：`student-marks.component.xhtml`

现在输入 `ng serve` 并按回车键。在浏览器中输入 `localhost:4200` 并按回车键。此时，你将看不到任何输出。按 F12 键以排查此问题。在浏览器中按 F12 后，你将看到如图 5-16 所示的屏幕。

![图 5-16：按 F12 键排查 CORS 问题](img/488279_2_En_5_Fig16_HTML.jpg)

一个窗口的截图。它有一个工具栏，包含元素、控制台、源代码、网络、性能、内存、应用、安全和审核。控制台被突出显示。显示了一段代码，其中对 XMLHttpRequest 的访问被突出显示。

# CORS 问题与 Highcharts 事件

图 5-16 显示这是一个 CORS 问题，CORS 代表`跨域资源共享`。当你向两个不同的资源或项目发送请求时，就会遇到此问题。这里，两个不同的项目指的是 Web API 项目和一个 Angular 应用项目。CORS 是一种允许在网页上显示受限资源的方法。如果你查看浏览器错误信息，它会清楚地指出，来自源 `http://localhost:4200`（这是 Angular 应用的地址）对 `http://localhost:5001/api/student`（此 URL 来自 Web API 项目）的 XMLHttpRequest 访问已被 CORS 策略阻止，因为所请求的资源上没有 `access-control-allow-origin` 头部信息。

对于所请求的资源（即 Web API），你必须添加 CORS 策略。为此，你需要许可 `localhost:4200`，因为这是你的 Angular 应用的 URL。因此，请停止你的 Web API 项目，并按照以下步骤操作。

步骤 1. 从 NuGet 包中添加 `Microsoft.AspNetCore.Cors`。

步骤 2. 如果你使用的是 .NET 6 或更高版本，请将以下代码添加到 `program.cs` 中（以本示例为例，我使用的是 .NET 6）：

```csharp
string CORSOpenPolicy = "AddCORSPolicy";
builder.Services.AddCors();
builder.Services.AddCors(options =>
{
options.AddPolicy(
name: CORSOpenPolicy,
builder => {
builder.WithOrigins("*").AllowAnyHeader().AllowAnyMethod();
});
});
app.UseCors(CORSOpenPolicy);
```

在这段代码中，首先声明一个名为 `CorsOpenPolicy` 的变量。你在 Web API 控制器和添加 CORS 名称的位置使用此字符串变量。下一步，将 CORS 策略添加到服务中。然后是诸如 `withOrigin`、`AllowAnyHeader` 和 `AllowAnyMethod` 之类的属性。这些字段用于设置 `url`、`header` 以及 `get`、`put`、`post` 和 `delete` 等 `method` 类型。因此，你可以根据需求进行设置。最后是 `useCors`，它表示 API 必须遵循的策略。

为了给你提供完整的参考，列表 5-11 包含了 `program.cs` 的完整代码。如果你遇到任何问题，可以将整个代码粘贴到 `program.cs` 中。

```csharp
var builder = WebApplication.CreateBuilder(args);
string CORSOpenPolicy = "AddCORSPolicy";
// 向容器中添加服务。
builder.Services.AddControllers();
// 了解更多关于配置 Swagger/OpenAPI 的信息，请访问 https://aka.ms/aspnetcore/swashbuckle
builder.Services.AddEndpointsApiExplorer();
builder.Services.AddSwaggerGen();
builder.Services.AddCors();
builder.Services.AddCors(options =>
{
options.AddPolicy(
name: CORSOpenPolicy,
builder => {
builder.WithOrigins("*").AllowAnyHeader().AllowAnyMethod();
});
});
var app = builder.Build();
// 配置 HTTP 请求管道。
if (app.Environment.IsDevelopment())
{
app.UseSwagger();
app.UseSwaggerUI();
}
app.UseCors(CORSOpenPolicy);
app.UseHttpsRedirection();
app.UseAuthorization();
app.MapControllers();
app.Run();
```

列表 5-11 `program.cs`

打开 `StudentController.cs` 文件，并在 `[Route("api/[controller]")]` 属性路由上方添加以下代码。

```csharp
[EnableCors("AddCORSPolicy")]
```

现在，重新运行你的 Web API 项目，然后运行 Angular 应用。你将看到如图 5-17 所示的输出。

![img/488279_2_En_5_Fig17_HTML.jpg](img/488279_2_En_5_Fig17_HTML.jpg)

图 5-17 带有后端 Web API 的实时折线图

当前数据来自后端服务。要调用后端服务，不一定要调用 Web API。你可以向 PHP 服务或你喜欢的任何 Web 服务发送请求；你只需要一个 URL。如果你的 URL 正确并且你知道响应类型，就可以非常轻松地获取数据。

## Highcharts 中的事件

事件是应用的重要组成部分。借助这些事件，应用可以对点击事件、鼠标悬停事件、加载事件和 `legendItemClicks` 等操作做出响应。在本节中，我将讨论事件。可以通过事件属性在 Highcharts 中生成事件。让我们看一个示例。此示例是一个简单的折线图。当你点击数据点时，将出现一个包含数据的警告框。

将列表 5-12 中的代码复制到 `line-chart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
selector: 'app-line-chart',
templateUrl: './line-chart.component.xhtml',
styleUrls: ['./line-chart.component.css']
})
export class LineChartComponent {
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: "line"
},
title: {
text: "月度销售图表（按部门）"
},
subtitle: {
text: "2022 年"
},
xAxis: {
categories: ["一月", "二月", "三月", "四月", "五月", "六月",
"七月", "八月", "九月", "十月", "十一月", "十二月"]
},
yAxis: {
title: {
text: "销售额（百万美元）"
}
},
series: [{
type: "line",
name: '营销部门',
data: [49.9, 51.5, 32.0, 82.0, 75.0, 66.0, 32.0, 25.0,
35.4, 65.1, 58.6, 34.4],
point: {
events: {
click: function () {
alert('名称: ' + this.series.name + ' = ' + this.y);
}
}
}
},
],
};
}
```

列表 5-12 `line-chart.component.ts`

运行 `ng serve` 中的 Listing 5-12 代码，您将得到图 5-18 所示的输出。点击任意系列，您将看到一个包含部门名称和销售额值的警告框。

![一张折线图截图，纵轴为销售额（百万美元），横轴为月份。营销部门的波动曲线显示最高销售额出现在四月（85），最低在八月（25）。弹窗显示：localhost:4200，内容为：名称: 营销部门 = 75。](img/488279_2_En_5_Fig18_HTML.jpg)

图 5-18 带有`plotOptions`系列点击事件的图表系列

让我们来理解 Listing 5-12 的代码。如您所知，这是上一个示例的延续，但这里添加了一些新内容来生成点击事件。首先，在创建 Highcharts 的选项区域中添加以下代码：

```typescript
series: [{
type: "line",
name: '营销部门',
data: [49.9, 51.5, 32.0, 82.0, 75.0, 66.0, 32.0, 25.0,
```

### Drilldown 事件

当您点击图表时，会触发 `drilldown` 事件，并且您将获得该特定系列的详细信息。您可以通过使用 `drilldown` 事件将此详细信息添加到任何图表中。在接下来的示例中，您将看到三种类型的软件：操作系统、编程语言和浏览器。当用户点击一个系列时，它将显示该产品在全球范围内的使用百分比。请查看 Listing 5-13 中的代码（将此代码添加到 `drill-down-event.component.ts` 中）。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
import Drilldown from 'highcharts/modules/drilldown';

Drilldown(Highcharts);

@Component({
  selector: 'app-drill-down-event',
  templateUrl: './drill-down-event.component.xhtml',
  styleUrls: ['./drill-down-event.component.css']
})
export class DrillDownEventComponent {
  Highcharts: typeof Highcharts = Highcharts;

  drilldownData = {
    series: [{
      type: 'column',
      id: 'programminglanguage',
      data: [
        ['C#', 60],
        ['Java', 40]
      ]
    }, {
      type: 'column',
      id: 'operatingsystem',
      data: [
        ['Windows', 80],
        ['Linux', 20]
      ]
    }, {
      type: 'column',
      id: 'browser',
      data: [
        ['Chrome', 70],
        ['IE', 10],
        ['FireFox', 20],
      ]
    }]
  } as Highcharts.DrilldownOptions;

  chartOptions: Highcharts.Options = {
    chart: {
      events: {
        drilldown: () => {
          console.log(this.drilldownData);
        }
      }
    },
    title: {
      text: '全球软件产品使用百分比',
    },
    xAxis: {
      type: 'category'
    },
    plotOptions: {
      series: {
        borderWidth: 0,
        dataLabels: {
          enabled: true
        }
      }
    },
    series: [{
      type: 'column',
      name: '软件产品',
      colorByPoint: true,
      data: [{
        name: '编程语言',
        y: 2,
        drilldown: 'programminglanguage'
      }, {
        name: '操作系统',
        y: 2,
        drilldown: 'operatingsystem'
      }, {
        name: '浏览器',
        y: 3,
        drilldown: 'browser'
      }]
    }],
    drilldown: this.drilldownData
  };
}
```

**Listing 5-13** `drill-down-event.component.ts`

让我们过一遍代码。如您所知，要使用 `drilldown` 功能，必须导入 `Drilldown` 依赖项。

```typescript
import Drilldown from 'highcharts/modules/drilldown';
Drilldown(Highcharts);
```

下一步，您必须调用一个系列。

```typescript
series: [{
  type: 'column',
  name: '软件产品',
  colorByPoint: true,
  data: [{
    name: '编程语言',
    y: 2,
    drilldown: 'programminglanguage'
  }, {
    name: '操作系统',
    y: 2,
    drilldown: 'operatingsystem'
  }, {
    name: '浏览器',
    y: 3,
    drilldown: 'browser'
  }]
}],
```

这里您使用了 `name` 属性。这个 `name` 成为了该特定系列详细信息的 ID，因为在 `drilldown` 中您必须显示该特定图表的详细信息。现在添加 `events` 方法。

```typescript
drilldownData = {
  series: [{
    type: 'column',
    id: 'programminglanguage',
    data: [
      ['C#', 60],
      ['Java', 40]
    ]
  }, {
    type: 'column',
    id: 'operatingsystem',
    data: [
      ['Windows', 80],
      ['Linux', 20]
    ]
  }, {
    type: 'column',
    id: 'browser',
    data: [
      ['Chrome', 70],
      ['IE', 10],
      ['FireFox', 20],
    ]
  }]
} as Highcharts.DrilldownOptions;

drilldown: this.drilldownData
```

请注意，`name` 属性与系列名称相同，因为在系列变量中您调用了 `drilldown`。这个数组提供了该特定系列的详细信息。

```typescript
drilldown: this.drilldownData
```

现在将 Listing 5-14 中的代码复制到 `drill-down-event.component.xhtml` 文件中。

```html
<!-- 此处应为组件模板代码 -->
```

**Listing 5-14** `drill-down-event.component.xhtml`

在终端窗口中输入 `ng serve`，您的代码将开始运行。见图 5-19。

![一张标题为“My high chart App”的窗口截图。它显示了一个柱状图，表示全球软件产品的使用百分比。浏览器和操作系统的值为 3，编程语言的值为 4。](img/488279_2_En_5_Fig19_HTML.jpg)

**图 5-19** 带有 `drilldown` 事件的柱状图

点击图表。您将获得所点击特定系列的详细信息。在图 5-20 中，有一个名为“软件产品/浏览器”的菜单链接。一旦您点击此按钮，它将重定向到主图表。

![一张窗口截图。它显示了一个柱状图，表示全球软件产品的使用百分比。Chrome 的值为 70，IE 的值为 10，Firefox 的值为 20。左上角高亮显示“软件产品 / 浏览器”。](img/488279_2_En_5_Fig20_HTML.jpg)

**图 5-20** 详细屏幕的 `Drilldown` 事件

### legendItemClick 事件

`legendItemClick` 事件在单击图例时触发。此操作被传递给该方法。你以切换方式将可见性设置为 `true` 或 `false`。请参阅清单 5-15 代码。

```javascript
plotOptions: {
  series: {
    events: {
      legendItemClick: function () {
        var visibility = this.visible ? 'visible' : 'hidden';
        if (!confirm('The series is currently ' +
          visibility + '. Want to change it ?'))
        {
          return false;
        }
      }
    }
  }
},
```

**Listing 5-15** `app.component.ts`

如清单 5-15 代码所示，在`plotOptions.series`中添加了`legendItemClick()`事件。一旦用户单击图例，它会检查该特定系列的图例是否可见。消息将根据系列的可见性生成。

如果用户单击“确定”按钮，操作将执行。如果用户单击“取消”按钮，则不会发生任何操作。现在，将清单 5-16 中的完整代码复制到`legend-click.component.ts`文件中。

```javascript
import { Component, OnInit } from '@angular/core';

import * as Highcharts from 'highcharts';

interface ExtendXAxis extends Highcharts.XAxisOptions {

categories: any;

}

@Component({

selector: 'app-legend-click',

templateUrl: './legend-click.component.xhtml',

styleUrls: ['./legend-click.component.css']

})

export class LegendClickComponent {

Highcharts: typeof Highcharts = Highcharts;

chartOptions: Highcharts.Options = {

chart: {

type: "line"

},

title: {

text: 'Industry Growth by Sector, 2014-2019'

},

xAxis: {

categories: [2014, 2015, 2016, 2017, 2018, 2019],

} as ExtendXAxis,

yAxis: {

title: {

text: 'Revenue Generated in million'

}

},

legend: {

layout: 'vertical',

align: 'right',

verticalAlign: 'middle'

},

plotOptions: {

series: {

events: {

legendItemClick: function () {

var visibility = this.visible ? 'visible' :

'hidden';

if (!confirm('The series is currently ' +

visibility + '. Want to change that ?')) {

return false;

}

else

{

return true;

}

}

}

}

},

series: [{

type: "line",

name: 'IT',

data: [400, 489, 354, 180, 785, 293]

}, {

type: "line",

name: 'Cement',

data: [180, 100, 50, 89, 105, 206]

}, {

type: "line",

name: 'Pharmacy',

data: [350, 400, 250, 400, 550, 480]

}, {

type: "line",

name: 'Agriculture',

data: [190, 210, 250, 280, 310, 500]

}],

}

}

Listing 5-16

legend-click.component.ts
```

使用`ng serve`运行清单 5-16 代码，你将获得如图 5-21 所示的输出。

![](img/488279_2_En_5_Fig21_HTML.jpg)

窗口“My High Charts App”的截图。它有一个以收入（百万）对比年份的图表。从上到下依次为 IT、Pharmacy、Agriculture 和 Cement 的线条。IT 在 2018 年的估计最高值为 800，Cement 在 2016 年的最低值为 80。显示了 local host 的弹窗。

Figure 5-21
`legendItemClick`事件使用 HighCharts

### CheckBoxClick 事件

`CheckBoxClick()`事件在用户单击图表图例部分旁可见的复选框时触发。当用户选中或取消选中复选框时，将触发`CheckboxClick`事件。你可以根据需求编写逻辑。请参阅清单 5-17。

在此示例中，一旦用户单击图例复选框，根据其选中或未选中状态，它将在图表区域中显示关于该特定系列的消息。

```javascript
plotOptions: {

series: {

events: {

checkboxClick: function (event) {

const chart: ExtendedChart = this.chart;

var text;

if (event.checked == true) {

text = 'The checkbox is now checked and Series Label is ' + this.name;

}

else {

text = 'The checkbox is now unchecked and Series Label is ' + this.name;

}

if (!chart.lbl) {

chart.lbl = this.chart.renderer.label(text, 100, 70)

.attr({

padding: 10,

r: 5,

fill: 'lightblue',

zIndex: 5

})

.css({

color: 'white'

})

.add();

} else {

chart.lbl.attr({

text: text

});

}

}

},

showCheckbox: true

}

},

Listing 5-17

checkbox-click-event.component.ts
```

在清单 5-17 中，有一个名为`showcheckbox: true`的属性。这是显示图例旁复选框的第一步。在接下来的部分，事件部分中，你调用了`checkboxclick()`方法事件。在`event.checked`中，你获取到`true`或`false`的值。如果复选框被选中，你将得到`true`；否则，你将得到`false`。基于此，你编写逻辑。

要获取完整代码，请将清单 5-18 的代码复制到`checkbox-click-event.component.ts`文件中。

```javascript
import { Component, OnInit } from '@angular/core';

import * as Highcharts from 'highcharts';

interface ExtendedChart extends Highcharts.Chart {

lbl?:Highcharts.SVGElement;

}

interface ExtendXAxisOption extends Highcharts.XAxisOptions

{

categories : any;

}

@Component({

selector: 'app-checkbox-click-event',

templateUrl: './checkbox-click-event.component.xhtml',

styleUrls: ['./checkbox-click-event.component.css']

})

export class CheckboxClickEventComponent {

Highcharts: typeof Highcharts = Highcharts;

chartOptions: Highcharts.Options = {

chart: {

type: "line"

},

title: {

text: 'Industry Growth by Sector, 2018-2023'

},

xAxis: {

categories: [2018, 2019, 2020, 2021, 2022, 2023],

}as ExtendXAxisOption,

yAxis: {

title: {

text: 'Revenue Generated in million'

}

},

legend: {

layout: 'vertical',

align: 'right',

verticalAlign: 'middle'

},

plotOptions: {

series: {

events: {

checkboxClick: function (event) {

const chart: ExtendedChart = this.chart;

var text;
```

# Highcharts Wrapper for .NET

Highcharts 封装器是一套 API，几乎适用于所有主流框架，如 Highcharts IOS、Highcharts Android、Highcharts Angular、Highcharts React、Highcharts React Native 以及 HighchartsVue（适用于 Vue.js）。

在本节中，我将介绍适用于 .NET 的 Highcharts 封装器；这是一个为 .NET 框架提供完整支持的 API。现在开发者无需编写 JavaScript 代码即可进行开发。如果你是一名 ASP.NET MVC 开发者，并希望在不使用 JavaScript 的情况下开发图表，你可以通过 Highcharts API 来构建。

在本节中，我将向你展示两个示例：一个折线系列图，以及一个使用 Highcharts 封装器的仪表图。

## 使用 Highcharts 封装器创建折线系列图

请按照以下步骤操作：

![](img/488279_2_En_5_Fig23_HTML.jpg)

窗口截图：NuGet 管理控制台 - MvcApp。已选中“浏览”选项，并在搜索框中输入了 `Highsoft.Web.Mvc.Charts`。在列出的选项中，`Highsoft.Web.Mvc` 已被高亮。右侧显示其详细信息，并高亮显示了“安装”按钮。

`图 5-23` 在 Visual Studio 中使用 NuGet 安装 Highcharts API

*   **步骤 1**：通过 Visual Studio 创建一个 ASP.NET MVC 应用程序。
*   **步骤 2**：进入“解决方案资源管理器”。右键点击 MVC 项目，从菜单中选择“管理 NuGet 程序包”。见 `图 5-23`。
*   **步骤 3**：点击“浏览”，搜索 `Highsoft.Web.Mvc.Charts` ➤ 选择 `Highsoft.Web.Mvc`，然后点击“安装”按钮（`图 5-23`）。
*   **步骤 4**：进入“解决方案资源管理器”。展开“依赖项”➤“NuGet”部分。你可以看到 `Highsoft.Web.Mvc`。
*   **步骤 5**：进入控制器，将代码清单 5-19 中的代码粘贴到 `Index` 方法中。此演示使用 `HomeController.cs`。

```csharp
using Microsoft.AspNetCore.Mvc;
using Highsoft.Web.Mvc.Charts;
using System.Diagnostics;
using System.Collections.Generic;
using WebApplication1.Models;

namespace WebApplication1.Controllers
{
    public class HomeController : Controller
    {
        private readonly ILogger _logger;

        public HomeController()
        {
        }

        public HomeController(ILogger logger)
        {
            _logger = logger;
        }

        public ActionResult Index()
        {
            List<double> marketingDepartmentCollection = new List<double>{ 49.9, 51.5, 32.0, 82.0, 75.0, 66.0, 32.0, 25.0, 35.4, 65.1, 58.6, 34.4 };
            List<double> CsDepartmentCollection = new List<double>{ 40.5, 34.5, 84.4, 39.2, 23.2, 45.0, 55.6, 18.5, 26.4, 14.1, 23.6, 84.4 };

            List<LineSeriesData> marketingData = new List<LineSeriesData>();
            List<LineSeriesData> CsData = new List<LineSeriesData>();

            marketingDepartmentCollection.ForEach(p => marketingData.Add(new LineSeriesData{ Y = p }));
            CsDepartmentCollection.ForEach(p => CsData.Add(new LineSeriesData{ Y = p }));

            ViewData["marketingData"] = marketingData;
            ViewData["CsData"] = CsData;

            return View();
        }
    }
}
```

代码清单 5-19 `HomeController.cs`

在这段代码中，你看到了市场部和计算机科学部的列表，并开发了一个折线图。

此演示使用了 `LineSeriesData` 类。如果你想创建面积图或饼图，必须调用相关的类，例如 `AreaSeriesData` 或 `PieSeriesData`。

后续章节将介绍 Highcharts API 的系列数据类。对于这个 `LineSeriesData`，它获取序列数据形式的集合；你将此集合发送到 `ViewBag` 集合内存中。当你需要将值从控制器传递到视图时，就需要使用 `ViewBag`。现在它将处理 UI 方面，因此打开“视图”文件夹 ➤ “主页”文件夹 ➤ `index.cshtml`，并粘贴代码清单 5-20 中的代码。

```csharp
@{
    ViewBag.Title = "主页";
}

@using Highsoft.Web.Mvc.Charts
@using Highsoft.Web.Mvc.Charts.Rendering;

@{
    var chartOptions = new Highcharts
    {
        标题 = new 标题
        {
            文本 = "按月部门销售图表",
        },
        图例 = new 图例
        {
            布局 = 图例布局.垂直,
            对齐 = 图例对齐.靠右,
            垂直对齐 = 图例垂直对齐.居中,
            边框宽度 = 0
        },
        副标题 = new 副标题
        {
            文本 = "2023 年",
        },
        X 轴 = new List<X轴>
        {
            new X轴
            {
                类别 = new List<string>{ "一月", "二月", "三月", "四月", "五月", "六月","七月", "八月", "九月", "十月", "十一月", "十二月" },
            }
        },
        Y 轴 = new List<Y轴>
        {
            new Y轴
            {
                参考线 = new List<参考线>
                {
```

（注：由于原始输入文本在代码清单 5-20 处被截断，此处仅展示已排版的部分。）

# 使用 Highcharts 封装器创建图表

## 折线图示例

如代码清单 5-20 所示，无需任何 JavaScript 代码。你只使用基于 Razor 和 C# 的类。这里有一个名为 `chartOptions` 的变量，该变量被调用来渲染 Highcharts：

```csharp
var 渲染器 = new Highcharts 渲染器(chartOptions);
```

一旦你使用 Visual Studio 运行上述代码，你将得到如图 5-24 所示的输出。

![图 5-24：MvcApp 窗口截图。一个按月部门销售图表的折线图，销售额（百万美元）与月份的关系。市场部在四月份销售额最高，为 85，在八月份最低，为 25。计算机科学部在三月和十二月销售额最高，为 85，在十月份最低，为 18。](img/488279_2_En_5_Fig24_HTML.jpg)

**图 5-24** 使用 .NET 框架的 Highcharts API 演示

## 使用 Highcharts 封装器创建仪表图

开发仪表图需要使用 `GaugeSeriesData` 类。为了更深入理解，请将代码清单 5-21 中的代码复制到 `HomeController.cs` 文件中。

```csharp
using Microsoft.AspNetCore.Mvc;
using Highsoft.Web.Mvc.Charts;
using System.Collections.Generic;

namespace MvcApp.Controllers
{
    public class HomeController : Controller
    {
        private readonly ILogger _logger;

        public HomeController()
        {
        }

        public HomeController(ILogger logger)
        {
            _logger = logger;
        }

        public ActionResult Index()
        {
            List<GaugeSeriesData> gaugeData = new List<GaugeSeriesData>();
            gaugeData.Add(new GaugeSeriesData{ Y = 60 });
            ViewData["gaugeData"] = gaugeData;
            return View();
        }
    }
}
```

**代码清单 5-21** `HomeController.cs`

在代码清单 5-21 中，你使用了 `GaugeSeriesData` 类。如你所知，在仪表图中必须设置一个起始值，所以这里起始值为 60。每当你运行此代码时，起始值将为 60。接下来是 UI 部分。将代码清单 5-22 中的代码复制到 `index.cshtml` 中。

```cshtml
@{
    ViewBag.Title = "主页";
}
```

```cs
@using Highsoft.Web.Mvc.Charts
@using Highsoft.Web.Mvc.Charts.Rendering
@{
    var chartOptions = new Highcharts
    {
        Chart = new Highsoft.Web.Mvc.Charts.Chart
        {
            PlotBorderColor = null,
            PlotBackgroundImage = null,
            PlotBorderWidth = 0,
            PlotShadow = new Shadow
            {
                Enabled = false
            }
        },
        Title = new Title
        {
            Text = "Speedometer"
        },
        Pane = new Pane
        {
            StartAngle = -150,
            EndAngle = 150
        },
        YAxis = new List<YAxis>
        {
            new YAxis
            {
                Min = 0,
                Max = 200,
                MinorTickWidth = 1,
                MinorTickLength = 10,
                MinorTickPosition = YAxisMinorTickPosition.Inside,
                MinorTickColor = "#666",
                TickPixelInterval = 30,
                TickWidth = 2,
                TickPosition = YAxisTickPosition.Inside,
                TickLength = 10,
                TickColor = "#666",
                Labels = new YAxisLabels
                {
                    Step = 2
                },
                Title = new YAxisTitle
                {
                    Text = "km/h"
                },
                PlotBands = new List<YAxisPlotBands>
                {
                    new YAxisPlotBands { From = 0, To = 120, Color = "#55BF3B" },
                    new YAxisPlotBands { From = 120, To = 150 },
                    new YAxisPlotBands { From = 150, To = 200, Color = "#DF5353" }
                }
            }
        },
        Series = new List<Series>
        {
            new GaugeSeries
            {
                Name = "Speed",
                Data = @ViewData["gaugeData"] as List<GaugeSeriesData>,
                Tooltip = new GaugeSeriesTooltip
                {
                    ValueSuffix = " km/h"
                }
            }
        }
    };
    chartOptions.ID = "chart";
    var renderer = new HighchartsRenderer(chartOptions);
}
@Html.Raw(renderer.RenderHtml())
```

```javascript
window.setTimeout(function () {
    var chart = Highcharts.charts[0];
    if (!chart.renderer.forExport) {
        setInterval(function () {
            var point = chart.series[0].points[0],
                newVal,
```

# 6. Highcharts 的主题与附加功能

Sourabh Mishra^(a*)
^a IECE Digital, Bangalore, India

在本章中，你将学习 Highcharts 的主题、样式以及附加功能。你还将学习如何以不同格式导出图表。此外，你将了解 3D 图表和 Highcharts Gantt（甘特图）。Highcharts Gantt 是 Highcharts 团队新推出的功能。这些特性将使你的仪表盘更丰富、更具交互性。让我们开始本章的学习。

## Highcharts 中的主题

在计算机科学中，主题是一组颜色和图形表示的集合。在 Highcharts 中，你可以定义自己的主题。以下是设置 Highcharts 样式和主题的方法：

* **`Axis`**：你可以为 x 轴和 y 轴添加样式。
* **`alternateGridColor`**：你可以为 x 轴和 y 轴设置此属性。这将在图表绘图区域的轴线上交替添加颜色带。请参阅清单 6-1。
* **`gridLineColor`**：设置轴的主要网格线颜色。
* **`gridLineDashStyle`**：通过此属性，你可以为重要的网格线建立虚线样式。
* **`gridLineWidth`**：此属性用于增加或减少图表主要网格线的宽度。请参阅清单 6-2。

```javascript
yAxis: {
    alternateGridColor: 'red'
},
xAxis: {
    alternateGridColor: 'green'
},
```

**清单 6-1** `app.component.ts`

```javascript
yAxis: {
    gridLineDashStyle: 'dash',
    gridLineWidth: 2,
    gridLineColor: 'green'
},
```

**清单 6-2** `app.component.ts`

如果你将清单 6-2 中的代码添加到折线图的 y 轴并运行，你将得到图 6-1。

![](img/488279_2_En_6_Fig1_HTML.jpg)

折线图展示了 Ram 在各科目的分数。Y 轴上标有三个点：英语 40 分、科学 45 分、数学 50 分。

**图 6-1** `gridLineDashStyle`、`gridLineWidth`和`gridLineColor`的演示

* **`tickWidth`**：此属性用于设置主刻度线的宽度。你可以为 x 轴和 y 轴设置此属性。
* **`tickPosition`**：默认情况下，此属性的值为`outside`。你也可以将其设置为`inside`，这会影响到主刻度线的位置。
* **`tickColor`**：通过此属性，你可以设置轴的主刻度线颜色。
* **`tickLength`**：这将增加或减少主刻度线的长度（以像素为单位）。请参阅清单 6-3。

```javascript
xAxis: {
    categories: ['English', 'Science', 'Maths'],
    tickWidth: 1,
    tickLength: 20,
    tickPosition: 'inside',
    tickColor: 'red',
},
```

**清单 6-3** `app.component.ts`

如果你将上述代码添加到 x 轴，你将得到如图 6-2 所示的输出。

![](img/488279_2_En_6_Fig2_HTML.jpg)

一条线上有三个标记点，Y 轴上对应英语 40、科学 45 和数学 50。起始点标记为"English, Ram 40"。

**图 6-2** Highcharts 的主刻度线相关属性

* **`lineColor`**：设置图表的轴线颜色。
* **`lineWidth`**：通过此属性，你可以设置轴线的宽度。

## Highcharts 折线图虚线样式系列

Highcharts 为折线图提供了虚线样式系列。为此，你需要设置 `series.dashStyle`。可设置的值包括 `LongDash`、`ShortDot`、`Dot`、`ShortDashDot`、`Dash` 和 `DotDash`。将清单 6-4 的代码复制到 `dash-line-chart.component.ts` 文件中。另请参见清单 6-4.1 中的代码。

**清单 6-4.1** `dash-line-chart.component.xhtml`

```ts
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
```

## SeriesData 类

Highcharts API 包装器适用于不同的框架，你需要根据需求安装这些依赖。请参考表 5-1。

**表 5-1** 在.NET 框架中使用 Highcharts API 的图表类型 SeriesData 类

| 类名 | 用途 |
| --- | --- |
| `LineSeriesData` | 用于绘制折线图并为折线组件生成系列数据。你已见过相关示例。 |
| `AreaSeriesData` | 用于生成面积图，并为面积图提供系列数据。 |
| `SplineSeriesData` | 用于生成样条图，并为样条图提供系列数据。 |
| `BarSeriesData` | 用于生成条形图，并为条形图提供系列数据。 |
| `ColumnSeriesData` | 用于生成柱状图，并为柱状图提供系列数据。 |
| `PieSeriesData` | 用于生成饼图，并为饼图提供系列数据。 |
| `ScatterSeriesData` | 用于生成散点图，并为散点图提供系列数据。 |

## 总结

在本章中，你了解了如何使用 Web API 和遵循 REST 模式的 Angular 服务来开发图表。你可以向任何后端服务发送 HTTP 请求；只需要一个 URL 及其返回类型即可。你还可以非常轻松地在图表脚本中添加事件；一旦发生相关操作（如点击事件、鼠标悬停、鼠标释放或图例勾选），这些事件就会在浏览器中执行。

在下一章中，你将学习 Highcharts 的主题以及 Highcharts 提供的附加功能，这些功能能使你的仪表盘更具交互性。

---

## 5. Highcharts 与 .NET

**清单 5-22** `index.cshtml`

在清单 5-22 中，你使用`Highcharts`类创建了一个仪表图（gauge chart）。之后，你使用 JavaScript 代码通过`window.setTimeout`生成了一个仪表事件，使仪表图的值每秒变化一次。

```javascript
window.setTimeout(function () {
    var chart = Highcharts.charts[0];
    if (!chart.renderer.forExport) {
        setInterval(function () {
            var point = chart.series[0].points[0],
                newVal,
                inc = Math.round((Math.random() - 0.7) * 30);
            newVal = point.y + inc;
            if (newVal < 0 || newVal > 200) {
                newVal = point.y - inc;
            }
            point.update(newVal);
        }, 1000);
    }
}, 1000);
```

运行上述代码，你将得到如图 5-25 所示的输出。仪表指针每秒都会变化。

![](img/488279_2_En_5_Fig25_HTML.jpg)

窗口截图中显示"Mvc App"，顶部有"Mvc App"、"Home"和"Privacy"字样。屏幕上显示一个速度表，指针指向 60。

**图 5-25** 使用.NET 的 Highcharts 包装器 API 创建的仪表图

## Highcharts 中的组合图表

Highcharts 支持组合图表，即在一个图表中展示多种图表类型。假设你想在一个图表中定义柱形图和样条曲线图，以展示某个城市基于降雨量的温度。你可以非常轻松地实现。让我们看一个例子，了解如何使用 Highcharts 和 Angular 设置组合图表。

在接下来的例子中，你将绘制一只共同基金相对于其基准指数的年度业绩。为此，你需要使用图表组合。在本例中，你将使用柱形图表示共同基金方案的业绩，使用样条曲线图表示基准指数。请查看清单 6-5。

```ts
series: [{
    name: '方案',
    type: 'column',
    yAxis: 1,
    data: [7.43, 8.5, 5.4, 8.2, 8.97, 6.9, 7.6, 8.5, 8.4, 8.9, 9.6, 10.4],
    tooltip: {
        valueSuffix: ' %'
    }
}, {
    name: '基准',
    type: 'spline',
    data: [4.12, 3.9, 2.68, 3.5, 4.2, 2.5, 3.2, 6.5, 6.3, 7.3, 7.9, 7.6],
    tooltip: {
        valueSuffix: '%'
    }
}],
```

### 清单 6-5
combination-chart.component.ts

在清单 6-5 中，你可以在一个系列数组中使用 `type` 属性，因此这里有两个系列，一个用于基准指数，一个用于方案业绩。请记住，你应该清楚该特定图表需要生成哪种类型的系列。请参阅第 4 章，其中我描述了 Highcharts 中不同的图表选项。清单 6-6 包含了完整代码。你可以将此代码复制到 `combination-chart.component.ts` 文件中。

```ts
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';

interface ZoomExtend extends Highcharts.ChartOptions{
    zoomType : string;
}

@Component({
    selector: 'app-combination-chart',
    templateUrl: './combination-chart.component.xhtml',
    styleUrls: ['./combination-chart.component.css']
})
export class CombinationChartComponent {
    title = 'myHighChartsApp';
    Highcharts: typeof Highcharts = Highcharts;
    chartOptions: Highcharts.Options = {
        chart: {
            zoomType: 'xy'
        } as ZoomExtend,
        title: {
            text: 'IECE 数字蓝筹基金（大盘类别）'
        },
        xAxis: [{
            categories: ['一月', '二月', '三月', '四月', '五月', '六月',
                '七月', '八月', '九月', '十月', '十一月', '十二月'],
        }],
        yAxis: [{
            labels: {
                format: '{value}%',
                style: {
                    color: 'black',
                }
            },
            title: {
                text: '基准',
                style: {
                    color: 'black',
                }
            }
        }, { // 次 y 轴
            title: {
                text: '方案',
                style: {
                    color: 'blue',
                }
            },
            labels: {
                format: '{value} %',
                style: {
                    color: 'green',
                }
            },
            opposite: true
        }],
        tooltip: {
            shared: true
        },
        legend: {
            layout: 'vertical',
            align: 'left',
            x: 170,
            verticalAlign: 'top',
            y: 70,
            floating: true,
            backgroundColor:
                'gray'
        },
        series: [{
            name: '方案',
            type: 'column',
            yAxis: 1,
            data: [7.43, 8.5, 5.4, 8.2, 8.97, 6.9, 7.6, 8.5, 8.4, 8.9, 9.6, 10.4],
            tooltip: {
                valueSuffix: ' %'
            }
        }, {
            name: '基准',
            type: 'spline',
            data: [4.12, 3.9, 2.68, 3.5, 4.2, 2.5, 3.2, 6.5, 6.3, 7.3, 7.9, 7.6],
            tooltip: {
                valueSuffix: '%'
            }
        }],
    }
}
```

### 清单 6-6
combination-chart.component.ts

现在将清单 6-7 的代码复制到 `app.component.xhtml` 中。

```
清单 6-7
combination-chart.component.xhtml
```

现在，在 Visual Studio 的终端窗口中输入 `ng serve`，或者在浏览器中输入你的 URL。你将得到如图 6-4 所示的输出。

![](img/488279_2_En_6_Fig4_HTML.jpg)

一个 IECE 数字蓝筹基金的柱状图和折线图，用曲线表示基准指数，用柱状图表示方案。该曲线在 11 月达到约 8% 的峰值。最高的柱状图出现在 12 月，约为 10.5%。

图 6-4
柱形图/样条曲线图组合图表

正如你所看到的，这里有两个 y 轴，一个用于方案，一个用于基准指数。

现在让我们看另一个组合图表的例子。这个例子是饼图、样条曲线图和柱形图的组合。在此图表中，你将构建一个用于展示不同国家所使用的移动操作系统的图表（清单 6-8）。

```ts
series: [
    {
        type: 'column',
        name: '印度',
```

在此代码中，你有一个基于图表类型的系列，因此你必须生成该系列。这将构建一个包含柱形图、样条曲线图和饼图的图表。清单 6-9 包含完整代码，请将其复制到 `multi-chart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';

interface ZoomExtend extends Highcharts.ChartOptions{
    zoomType : string;
}

interface ExtendedOptions extends Highcharts.Options
{
    labels : object;
}

@Component({
  selector: 'app-combination-chart',
  templateUrl: './combination-chart.component.xhtml',
  styleUrls: ['./combination-chart.component.css']
})
export class CombinationChartComponent {
  title = 'myHighChartsApp';
  Highcharts: typeof Highcharts = Highcharts;
  chartOptions: ExtendedOptions = {
    chart: {
      zoomType: 'xy',
    } as ZoomExtend,
    title: {
      text: '不同国家使用的移动操作系统百分比',
    },
    labels: {
      items: [
        {
          html: '总产品使用量',
          style: {
            left: '550px',
            top: '18px',
            color: 'black',
          },
        },
      ],
    },
    xAxis: {
      categories: ['IOS', 'Android', 'Windows', '黑莓', '塞班'],
    },
    series: [
      {
        type: 'column',
        name: '印度',
        data: [25, 55, 10, 5, 5],
        color:'LightSalmon',
      },
      {
        type: 'column',
        name: '英国',
        data: [57, 30, 7, 3, 3],
        color:'olive',
      },
      {
        type: 'column',
        name: '美国',
        data: [50, 30, 15, 3, 2],
        color:'darkred'
      },
      {
        type: 'spline',
        name: '平均值',
        data: [44, 38.3, 10.67, 3.67, 3.34],
        marker: {
          lineWidth: 2,
          lineColor: 'green',
          fillColor: 'white',
        },
      },
      {
        type: 'pie', //总计
        name: '总消耗量',
        data: [
          {
            name: '印度',
            y: 100,
            color: 'LightSalmon',
          },
          {
            name: '英国',
            y: 100,
            color: 'olive',
          },
          {
            name: '美国',
            y: 100,
            color: 'darkred',
          },
        ],
        center: [590, 80],
        size: 120,
        showInLegend: false,
        dataLabels: {
          enabled: false,
        },
      },
    ],
  };
}
```

代码清单 6-9 `multi-chart.component.ts`

## Highcharts 中的缩放选项

请注意在代码清单 6-9 中出现的 `zoomType: 'xy'`。你可以将 `chart.zoomType` 属性设置为 x 轴或 y 轴，或者如果需要，也可以设置为 xy 轴。你可以根据你设置的 x、y 或 xy 形式，通过拖拽鼠标指针进行缩放。缩放完成后，在图表区域的右上角，你将自动获得一个“缩小”按钮。

在 `label.item.style` 中，你使用 `left` 和 `top` 属性设置了 `style`；这是为了在图表区域中更改“总产品使用量”标签的位置。这和饼图的做法相同；这里的 `center` 和 `size` 属性用于设置饼图的位置和大小。

在 Visual Studio 的终端窗口中输入 `ng serve`，你将得到图 6-5 所示的输出。

![](img/488279_2_En_6_Fig5_HTML.jpg)

组合图展示了不同国家（如印度、美国和英国）使用的移动操作系统百分比。饼图表示总产品使用量。

**图 6-5** 柱状图/曲线图/饼图组合图

## 在图表区域中设置图像

你可以设置图像以使图表更具交互性。在 Highcharts 中，你可以在图表区域中安排一张图像。为此，你必须使用 `render` 方法；通过使用 `chart.renderer` 方法，你可以设置图像。参见代码清单 6-10。本示例仅是一个简单的折线图，带有一张图片，展示了某城市夏季的年平均温度。左侧是一张太阳的图片。

```typescript
chart: {
  events: {
    render: function () {
      var chart = this as ExtendedChart,
        renderer = chart.renderer,
        bg = chart.plotBackground;
      renderer
        .image(
          'https://www.highcharts.com/samples/graphics/sun.png',
          100,
          100,
          30,
        )
        .add();
    },
  },
}
```

代码清单 6-10 `image-chart.component.ts`

这里你渲染了 `event` 方法。在此方法中，你`必须`扩展 `plotBackground: SVGAElement`；这里你使用了 `ExtendedChart` 接口。你将一个变量设置为 `renderer = chart.renderer`，然后使用 `renderer.image` 方法来设置图表的图片路径、图片位置和图片大小。这就是如何将图片放置在图表中的方法。代码清单 6-11 是完整的代码，请将其复制到 `image-chart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts/highcharts';

// 引入自定义属性。
interface ExtendedChart extends Highcharts.Chart {
  plotBackground: SVGAElement;
}

@Component({
  selector: 'app-image-chart',
  templateUrl: './image-chart.component.xhtml',
  styleUrls: ['./image-chart.component.css']
})
export class ImageChartComponent  {
```

title = 'myHighChartsApp';

Highcharts: typeof Highcharts = Highcharts;

chartOptions: Highcharts.Options = {

title: {

text: '按范围统计的样本计数',

},

chart: {

events: {

render: function () {

var chart = this as ExtendedChart,

renderer = chart.renderer,

bg = chart.plotBackground;

renderer

.image(

'https://www.highcharts.com/samples/graphics/sun.png',

100,

100,

30,

)

.add();

},

},

},

xAxis: {

categories: [

'2013',

'2014',

'2015',

'2016',

'2017',

'2018',

'2019',

'2020',

'2021',

'2022',

],

},

series: [

{

type: 'line',

name: '温度',

data: [42.5, 41.3, 43.0, 44.0, 41.25, 42.52, 40.25, 44.5, 48.0, 48.2],

},

],

};

}

代码清单 6-11

`image-chart.component.ts`

```

在 Visual Studio 的终端窗口中输入 `ng serve`。运行此代码后，你将得到图 6-6 所示的输出。

![](img/488279_2_En_6_Fig6_HTML.jpg)

折线图表示夏季的年平均温度。图中标注了 2012 年 43 度的温度。

**图 6-6** 在 Highcharts 示例中添加图片

### 3D 图表

Highcharts 3D 为 Highcharts 提供了 3D 支持。借助此功能，你可以开发交互式图表。要使用 3D 图表，需要以下依赖项：

**jQuery：**

```

```

**Angular：**

```

import * as Highcharts from 'highcharts';

import highcharts3D from 'highcharts/highcharts-3d';

highcharts3D(Highcharts);

```

要在代码中实现 Highcharts 3D，请参见代码清单 6-12。

```

options3d:

{

enabled: boolean,

alpha: number,

beta: number,

depth: number,

viewDistance: number,

axisLabelPosition: "auto",

fitToPlot: boolean,

frame: {

bottom: {

size: number,

color: 'color'

},

back: {

size: number,

color: 'color'

},

side: {

size: number,

color: 'color'

},

}

}

代码清单 6-12

`app.component.ts`

```

你可以根据需求使用以下属性：

- `options3d`：开发 3D 图表的必需项；这是主要属性。
- `enabled`：这是一个布尔属性。如果为 `true`，你将看到 3D 图表。如果为 `false`，则不会产生任何效果。
- `alpha`：数字类型属性；它将使图表在底部和顶部视图层面旋转。
- `beta`：数字类型属性；它将使图表左右旋转。
- `depth`：用于设置图表的总深度。
- `viewDistance`：定义观看者与图表之间的距离。
- `frame`：用于从底部、背面和侧面设置图表。代码清单 6-13 是完整的代码，请将其复制到 `app-chart3d.component.ts` 中。

```typescript

import { Component, OnInit } from '@angular/core';

import * as Highcharts from 'highcharts';

import highcharts3D from 'highcharts/highcharts-3d';

highcharts3D(Highcharts);

// 扩展默认图表类型

interface ExtendedChart3dFrameOptions extends

Highcharts.Chart3dFrameOptions {

side: object;

}

@Component({

selector: 'app-chart3d',

templateUrl: './chart3d.component.xhtml',

styleUrls: ['./chart3d.component.css']

})

export class Chart3dComponent {

Highcharts: typeof Highcharts = Highcharts;

chartOptions: Highcharts.Options = {

chart: {

options3d: {

enabled: true,

alpha: 10,

beta: 45,

depth: 150,

viewDistance: 50,

axisLabelPosition: 'auto',

fitToPlot: true,

frame: {

bottom: {

size: 10,

color: 'orange',

},

back: {

size: 10,

color: 'orange',

},

side: {

size: 10,

color: 'orange',

},

} as ExtendedChart3dFrameOptions,

},

},

title: {

text: '实时数据示例',

},

xAxis: {

categories: ['英语', '数学', '科学'],

},

yAxis: {

title: {

text: '分数',

},

},

plotOptions: {

column: {

depth: 65,

},

},

series: [

{

type: 'column',

data: [35, 49, 42],

},

],

};

}

```

**清单 6-13** `app-chart3d.component.ts`

在 Visual Studio 的终端窗口中输入 `ng serve`，您将得到如图 6-7 所示的输出。

![](img/488279_2_En_6_Fig7_HTML.jpg)

一个实时数据示例的 3D 柱状图，包含英语、数学和科学三个柱体。数学柱体最高，标注为“数学，序列 1， 49”。

**图 6-7** Highcharts 3D 柱状图示例（`column`类型）

### 柱体图

柱体图是另一种类型的 3D 图表。如果您想实现柱体图，需要以下依赖项：

**jQuery:**

**Angular:**

```typescript

import * as Highcharts from 'highcharts';

import highcharts3D from 'highcharts/highcharts-3d';

highcharts3D(Highcharts);

import cylinder from 'highcharts/modules/cylinder.src'

cylinder(Highcharts);

```

要实现柱体图，`type`应设置为`cylinder`。您必须根据所使用的 JavaScript 框架添加依赖项。

将清单 6-14 的代码复制到`cylinder-chart.component.ts`中，以生成柱体图。

```typescript

import { Component, OnInit } from '@angular/core';

import * as Highcharts from 'highcharts';

import highcharts3D from 'highcharts/highcharts-3d';

highcharts3D(Highcharts);

import cylinder from 'highcharts/modules/cylinder.src'

cylinder(Highcharts);

interface ExtendedPlotSeriesOptions extends Highcharts.PlotSeriesOptions {

depth: any;

}

@Component({

selector: 'app-cylider-chart',

# Highcharts 3D 图表组件示例

```typescript
templateUrl: './cylider-chart.component.xhtml',

styleUrls: ['./cylider-chart.component.css']

})

export class CyliderChartComponent {

title = 'myHighchartsApp';

Highcharts: typeof Highcharts = Highcharts;

chartOptions: Highcharts.Options = {

chart: {

renderTo: 'container',

type: 'cylinder',

options3d:

{

enabled: true,

beta: 15,

alpha: 15,

viewDistance: 15,

depth: 50,

}

},

title: {

text: '实时数据示例'

},

xAxis: {

categories: ['英语', '数学', '科学']

},

yAxis: {

title: {

text: '分数'

},

},

plotOptions: {

series: {

depth: 25,

colorByPoint: true

} as ExtendedPlotSeriesOptions

},

series: [{

type: 'cylinder',

data: [35, 49, 42]

}],

}

}
```

**清单 6-14** `cylinder-chart.component.ts`

现在输入`ng serve`，您将得到如图 6-8 所示的输出。

![](img/488279_2_En_6_Fig8_HTML.jpg)

该图表展示了实时数据示例。三个柱体分别对应英语、数学和科学。英语柱体值为 32，数学为 49，科学为 40。

**图 6-8** 柱体图示例

### 漏斗 3D

漏斗 3D 图表是 Highcharts 中另一种用于 3D 图表的类型。漏斗图用于显示业务流程中的不同阶段；已完成流程位于顶部，待处理流程位于底部。
要实现漏斗 3D 图表，需要以下依赖项：

**jQuery:**

**Angular:**

```typescript
import * as Highcharts from 'highcharts/highcharts';

import highcharts3D from 'highcharts/highcharts-3d';

highcharts3D(Highcharts);

import cylinder from 'highcharts/modules/cylinder'

cylinder(Highcharts);

import funnel3d from 'highcharts/modules/funnel3d';

funnel3d(Highcharts);
```

要创建漏斗 3D 图表，图表的`type`应设置为`funnel3d`，下一步是定义数据序列。参见清单 6-15。

```typescript
series: [{

type: 'funnel3d',

name: '客户',

data: [

['客户总访问网站次数', 8000],

['应用下载量', 5150],

['索取报价清单', 2000],

['方案已发送', 1600],

]

}],
```

**清单 6-15** `funnel-chart.component.ts`

清单 6-15 展示了漏斗数据序列的标签和值。接下来，您需要配置`plotOptions`，参见清单 6-16。

```typescript
plotOptions: {

series: {

dataLabels: {

enabled: true,

format: '{point.name} ({point.y:,.0f})',

allowOverlap: true,

},

height: '50%',

width: '40%',

neckWidth: '15%',

neckHeight: '15%',

} as ExtendPlotSeriesOptions

},
```

**清单 6-16** `funnel-chart.component.ts`

在`plotOptions`中，您可以设置`height`、`width`以及与`funnel3d`格式相关的设置。清单 6-17 是生成`funnel3d`的完整代码，请将此代码复制到`app.components.ts`文件中。

```typescript
import { Component, OnInit } from '@angular/core';

import * as Highcharts from 'highcharts/highcharts';

import highcharts3D from 'highcharts/highcharts-3d';

highcharts3D(Highcharts);

import cylinder from 'highcharts/modules/cylinder'

cylinder(Highcharts);

import funnel3d from 'highcharts/modules/funnel3d';

funnel3d(Highcharts);

interface ExtendPlotSeriesOptions extends Highcharts.PlotSeriesOptions{

height:string;

}

@Component({

selector: 'app-funnel-chart',

templateUrl: './funnel-chart.component.xhtml',

styleUrls: ['./funnel-chart.component.css']

})

export class FunnelChartComponent {

Highcharts: typeof Highcharts = Highcharts;

chartOptions: Highcharts.Options = {

title: {

text: 'Highcharts 漏斗 3D 图'

},

chart: {

renderTo: 'container',

type: 'funnel3d',

options3d: {

enabled: true,

alpha: 10,

depth: 50,

viewDistance: 50

}

},

series: [{

type: 'funnel3d',

name: '客户',

data: [

['客户总访问网站次数', 8000],

['应用下载量', 5150],

['索取报价清单', 2000],

['方案已发送', 1600],

]

}],

plotOptions: {

series: {

dataLabels: {

enabled: true,

format: '{point.name} ({point.y:,.0f})',

allowOverlap: true,

},

height: '50%',

width: '40%',

neckWidth: '15%',

neckHeight: '15%',

} as ExtendPlotSeriesOptions

},

}

}
```

**清单 6-17** `funnel-chart.component.ts`

输入`ng serve`并按下回车键。您将得到如图 6-9 所示的输出。

![](img/488279_2_En_6_Fig9_HTML.jpg)

漏斗 3D 图表示意图。它显示了客户访问网站总次数、应用下载次数、索取价格列表次数以及发送方案次数的值。

**图 6-9** 漏斗 3D 图表

### 金字塔 3D

金字塔图是一种基于三角形的图表。三角形被分割成多个部分，这些部分自上而下排列。这种图表类型主要用于显示层级、优先级、步骤或流程。
要实现金字塔 3D 图表，需要以下依赖项：

**jQuery:**

**Angular:**

```typescript
import { Component, OnInit } from '@angular/core';

import * as Highcharts from 'highcharts';

import highcharts3D from 'highcharts/highcharts-3d';

highcharts3D(Highcharts);

import cylinder from 'highcharts/modules/cylinder';

cylinder(Highcharts);

import funnel3d from 'highcharts/modules/funnel3d';

funnel3d(Highcharts);

import pyramid3d from 'highcharts/modules/pyramid3d';
```

## 三维金字塔图

`pyramid3d(Highcharts);`

此演示与`funnel3d`的演示相同。3D 金字塔图自上而下工作。将清单 6-18 的代码复制到`pyramid3d-chart.component.ts`中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
import highcharts3D from 'highcharts/highcharts-3d';
highcharts3D(Highcharts);
import cylinder from 'highcharts/modules/cylinder';
cylinder(Highcharts);
import funnel3d from 'highcharts/modules/funnel3d';
funnel3d(Highcharts);
import pyramid3d from 'highcharts/modules/pyramid3d';
pyramid3d(Highcharts);
interface ExtendPlotSeriesOptions extends Highcharts.PlotSeriesOptions{
height:string;
}
@Component({
selector: 'app-pyramid3d-chart',
templateUrl: './pyramid3d-chart.component.xhtml',
styleUrls: ['./pyramid3d-chart.component.css']
})
export class Pyramid3dChartComponent {
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
title: {
text: 'Pyramid3D Chart Demo'
},
chart: {
renderTo: 'container',
type: 'pyramid3d',
options3d: {
enabled: true,
alpha: 10,
depth: 50,
viewDistance: 50
}
},
series: [{
type: 'pyramid3d',
name: 'Customers',
data: [
['Customer visits Website totally', 8000],
['App Downloads', 5150],
['Requested price list', 2000],
['Proposal sent', 1600],
]
}],
plotOptions: {
series: {
dataLabels: {
enabled: true,
format: '{point.name} ({point.y:,.0f})',
allowOverlap: true,
},
width: '40%',
height: '60%',
}as ExtendPlotSeriesOptions
},
}
}
```

清单 6-18 `pyramid3d-chart.component.ts`

运行这段代码，你将得到图 6-10 所示的结果。

![图 6-10 三维金字塔图](img/488279_2_En_6_Fig10_HTML.jpg)

一个三维金字塔图示例。它显示了已发送提案数量、已索取报价单数量、应用下载量以及网站总访问客户数的数值。

## 三维饼图

使用三维饼图，您可以非常轻松地添加 3D 效果。此处，图表的 `type` 为 `pie`。并且您必须添加以下依赖项：

**jQuery：**

**Angular：**

```typescript
import * as Highcharts from 'highcharts/highcharts';
import highcharts3D from 'highcharts/highcharts-3d';
highcharts3D(Highcharts);
```

接下来，您需要设置 `options3d` 和 `plotOptions`。参见清单 6-19。

```typescript
chart: {
type: 'pie',
options3d: {
enabled: true,
alpha: 65,
}
},
```

清单 6-19 `pie3d-chart.component.ts`

此处 `options3d.enabled` 为 `true`。注意 `alpha` 属性的使用，该属性用于旋转图表角度。接下来，您需要设置 `plotOptions` 以实现 3D 图表的深度；参见清单 6-20。

```typescript
plotOptions: {
pie: {
allowPointSelect: true,
cursor: 'pointer',
depth: 65,
dataLabels: {
enabled: true,
format: '{point.name}: {point.percentage:.1f} %'
}
}
},
```

清单 6-20 `app.component.ts`

将清单 6-21 的完整代码粘贴到 `pie3d-chart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts/highcharts';
import highcharts3D from 'highcharts/highcharts-3d';
highcharts3D(Highcharts);
@Component({
selector: 'app-pie3d-chart',
templateUrl: './pie3d-chart.component.xhtml',
styleUrls: ['./pie3d-chart.component.css']
})
export class Pie3dChartComponent {
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'pie',
options3d: {
enabled: true,
alpha: 65,
}
},
plotOptions: {
pie: {
allowPointSelect: true,
cursor: 'pointer',
depth: 65,
dataLabels: {
enabled: true,
format: '{point.name}: {point.percentage:.1f} %'
}
}
},
title: {
text: '全球开发者使用的编程语言'
},
tooltip: {
pointFormat: '{series.name}: {point.percentage:.1f}%'
},
series: [{
name: '使用率',
colorByPoint: true,
type: 'pie',
data: [{
name: 'C#',
y: 55,
sliced: true,
selected: true
}, {
name: 'VB',
y: 25
}, {
name: 'J#',
y: 10
}, {
name: 'VC++',
y: 10
}]
}]
};
}
```

清单 6-21 `pie3d-chart.component.ts`

运行清单 6-21 的代码，你将得到图 6-11 所示的结果。

![图 6-11 三维饼图](img/488279_2_En_6_Fig11_HTML.jpg)

一个饼图展示了全球开发者使用的编程语言。它显示 C# 占 55%，VB 占 25%，J# 占 10%，VC++ 占 10%。

你可以通过使用 `plotOptions.pie.innersize`：`number` 将相同的图表转换为环形图。参见清单 6-22。

```typescript
plotOptions: {
pie: {
innerSize: 100,
}
}
```

清单 6-22 `app.component.ts`

如果你将清单 6-22 中的代码添加到 `app.component.ts` 并运行，你将得到图 6-12 所示的结果。

![图 6-12 三维环形图演示](img/488279_2_En_6_Fig12_HTML.jpg)

一个三维环形图展示了全球开发者使用的编程语言。它分别显示 C# 占 55%，VB 占 25%，J# 占 10%，VC++ 占 10%。

## 导出和打印图表

Highcharts 还提供导出和打印功能，因此用户可以轻松地将图表导出为 PNG、JPEG、PDF、XLS、CSV 和 SVG 格式并进行打印。为了实现导出和打印功能，Highcharts 提供了不同的依赖项。

- `Exporting.js`：此 js 依赖项提供以下选项：
  - 全屏查看
  - 打印图表
  - 下载 PNG 图像
  - 下载 JPEG
  - 下载 PDF
  - 下载 SVG 矢量图

- `Export-data.js`：如果你想添加更多与导出为 CSV 和 XLS 相关的选项，则需要此依赖项，但你必须同时添加 `Exporting.js`。`Export-data.js` 添加了以下选项：
  - 下载 CSV
  - 下载 XLS
  - 在数据表中查看
  - 在 Highcharts 云中打开

如果你想添加导出和打印功能，则必须根据你的 JavaScript 框架添加这些依赖项：

**jQuery：**

**Angular：**

```typescript
import * as Highcharts from "highcharts";
import exporting from 'highcharts/modules/exporting';
exporting(Highcharts);
```

一旦你将依赖项添加到代码中，你将自动获得右侧的菜单栏。如果点击此菜单，你将获得导出和打印功能。参见图 6-13。

![一个三维环形图展示了全球开发者使用的编程语言。它分别显示 C# 占 55%，VB 占 25%，J# 占 10%，VC++ 占 10%。右上角的菜单图标已打开下拉菜单。](img/488279_2_En_6_Fig13_HTML.jpg)

图 6-13 Highcharts 中的导出和打印选项

## 其他图表功能

本节介绍 Highcharts 提供的新图表。

### 雷达图

雷达图对于提供多变量数据很有用，这些数据是你以二维或更多定量变量形式获取的数据。雷达图有助于显示数据比较，或者如果你想通过产品的特性来显示评分以进行分析。

在此演示中，你将展示两款移动特性的比较，以便人们可以基于功能分析哪一款最佳。

如果你想使用 Highcharts 创建雷达极地图，第一步是设置 `chart.polar: true`。在 `chart.type` 中，你可以设置为 `area`、`line`、`spline` 和 `columns`。要开发极地雷达图，需要以下依赖项：

**jQuery：**

**Angular：**

```typescript
import { Component } from '@angular/core';
import * as Highcharts from 'highcharts';
import More from 'highcharts/highcharts-more';
More(Highcharts);
```

现在将清单 6-23 的代码复制到 `radar-chart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
import More from 'highcharts/highcharts-more';
More(Highcharts);
@Component({
selector: 'app-radar-chart',
templateUrl: './radar-chart.component.xhtml',
styleUrls: ['./radar-chart.component.css']
})
export class RadarChartComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
polar: true,
type: 'line',
},
pane: {
size: '80%'
},
title: {
text: '手机对比',
},
tooltip: {
shared: true,
pointFormat: '{series.name}: {point.y:,.0f}'
},
xAxis: {
categories: ['摄像头', '电池', '品牌', '内存',
'显示屏', '耐用性'],
tickmarkPlacement: 'on',
lineWidth: 0
},
yAxis: {
gridLineInterpolation: 'polygon',
lineWidth: 0,
min: 0
},
legend: {
align: 'left',
verticalAlign: 'middle'
},
series: [{
type: 'line',
name: 'VG 手机',
data: [5, 4, 4, 3, 2, 3],
pointPlacement: 'on'
}, {
name: 'Kiara 手机',
type: 'line',
data: [4, 3, 5, 1, 5, 4],
pointPlacement: 'on'
}],
};
}
```

清单 6-23 `radar-chart.component.ts`

运行清单 6-23 的代码，你将得到如图 6-14 所示的输出。

![一个雷达图，用于比较 VG 和 Kiara 手机在耐用性、摄像头、显示屏、电池、内存和品牌方面的表现。显示 VG 手机的摄像头值为 5，Kiara 手机的摄像头值为 2.5。](img/488279_2_En_6_Fig14_HTML.jpg)

图 6-14 雷达图演示

### 帕累托图

帕累托图是折线图和条形图的组合，其中数值通过条形以递减顺序定义，累计总数以折线呈现。首先，您必须了解帕累托图的工作原理。表 6-1 描述了男性脱发的原因。

表 6-1 男性脱发原因

| 脱发原因 | 频率 | 累计频率 | 百分比 |
|---|---|---|---|
| 遗传 | 50 | 50 | 57.47% |
| 化学损伤 | 15 | 65 | 74.71% |
| 压力 | 11 | 76 | 87.35% |
| 吸烟 | 6 | 82 | 94.25% |
| 维生素缺乏 | 3 | 85 | 97.70% |
| 感染 | 2 | 87 | 100% |
| **总计** | 87 | | |

表 6-1 显示了脱发原因和频率。累计频率基于下一个值的总和。例如，遗传 + 化学损伤 = 累计频率。基于总和，您创建百分比，百分比部分进入帕累托图部分。

对于此示例，您将把表 6-1 中的信息转换为带有帕累托图的 Highcharts。

要生成帕累托图，需要以下依赖项：

**jQuery：**

**Angular：**

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from "highcharts";
import Pareto from 'highcharts/modules/pareto';
Pareto(Highcharts);
```

接下来，您必须设置 y 轴。请参阅清单 6-24。

```typescript
yAxis: [{
title: {
text: ''
}
}, {
title: {
text: ''
},
minPadding: 0,
maxPadding: 0,
max: 100,
min: 0,
opposite: true,
labels: {
format: "{value}%"
}
}],
```

清单 6-24 `pareto-chart.component.ts`

在清单 6-24 中，您为 `百分比` 设置了 `min` 和 `max` 属性。在下一部分，您将有一个用于柱状图和帕累托图的 series。请参阅清单 6-25。

```typescript
series: [{
type: 'pareto',
name: '帕累托',
yAxis: 1, // 声明的 y 轴数量
baseSeries: 1 // 柱状图序列的索引
},
{
name: '频率',
type: 'column',
data: [50, 15, 11, 6, 3, 2],
color: '#FF0000'
}]
```

清单 6-25 `pareto-chart.component.ts`

清单 6-26 是生成帕累托图的完整代码，请将此代码复制到 `pareto-chart.component.ts` 文件中。

```markdown
### 钟形曲线图

钟形曲线图用于变量的分布。考虑一个具有钟形曲线的正态分布，曲线上的最高点代表数据系列中最可能发生的事件。

要使用 Highcharts 生成钟形曲线，需要以下依赖项：

jQuery：

Angular：

```typescript
import * as Highcharts from 'highcharts';
import Bellcurve from 'highcharts/modules/histogram-bellcurve';
Bellcurve(Highcharts);
```

下一步，图表的 `type` 应为 `bellcurve`，并且 `baseSeries` 可以以 `id` 或索引的形式定义。

将清单 6-27 的代码复制到 `app.component.ts` 文件中以生成钟形曲线。

```typescript
import { Component } from '@angular/core';
import * as Highcharts from 'highcharts';
import Bellcurve from 'highcharts/modules/histogram-bellcurve';
Bellcurve(Highcharts);
@Component({
selector: 'app-root',
templateUrl: './app.component.xhtml',
styleUrls: ['./app.component.css']
})
export class AppComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
title: {
text: '钟形曲线'
},
xAxis: [{
title: { text: '数据' },
}, {
title: { text: '钟形曲线' },
opposite: true
}],
yAxis: [{
title: { text: '数据' }
}, {
title: { text: '钟形曲线' },
opposite: true
}],
series: [{
name: '钟形曲线',
type: 'bellcurve',
xAxis: 1,
yAxis: 1,
baseSeries: 'series1',
zIndex: -1
},
{
name: '数据',
type: 'scatter',
data: [5, 5.2, 5.4, 5.5, 5.6, 5.9, 6],
visible: true,
id: 'series1',
}]
};
}
```

清单 6-27 `app.component.ts`

如果你运行清单 6-27 中的代码，你将得到如图 6-16 所示的输出。

![一个图表呈现了钟形曲线和数据。钟形曲线从 (4.4, 0) 开始，逐渐上升到 (5.2, 0.7)，在 (5.5, 1) 处达到峰值，然后逐渐下降。数据点从 (0, 5) 开始，上升到 (2, 5.4)，经过 (4, 5.6)，并在 (6, 6) 处达到峰值。数值为近似值。](img/488279_2_En_6_Fig16_HTML.jpg)

**图 6-16** 钟形曲线演示

### 组织结构图

组织结构图是一种流程图，用以展示一个组织的完整层级结构，说明从上到下每个个体之间的联系。组织结构图通过节点从上到下连接，每个层级都带有一个标签。此处的图表 `type` 设置为 `organization`。然后你必须在 `[from and to]` 中定义键。接着需要提供数据，以数组形式定义各个标签。

如代码所示，有一个 `levels` 部分，它也是一个基于数组的集合。在这里，你可以从上到下设置层级。你可以用 0，1，2 等形式定义层级，并为其设置颜色。还有一个名为 `dataLabels` 的属性，你可以在这里设置文本颜色。

```typescript
levels: [
{
level: 0,
color: 'green',
dataLabels: {
color: 'black',
},
height: 25,
} as ExtendedPlotOrganizationLevelsOptions,
{
level: 1,
color: 'orange',
dataLabels: {
color: 'black',
},
height: 25,
},
{
level: 2,
color: '#980104',
},
]
```

接着，你必须设置 `nodes` 属性。这是一个数组属性，有助于从上到下连接各层。

```typescript
nodes: [
{
id: 'Shareholders',
},
{
id: 'Board',
},
{
id: 'CEO',
title: 'CEO',
name: 'Sourabh Mishra',
image: 'https://m.media-amazon.com/images/S/amzn-author-media-prod/5khlg2dgom6plqp7ptfumc8n4s._SX450_.jpg',
},
{
id: 'CTO',
title: 'CTO',
name: 'Andre P.',
color: '#007ad0',
},
{
id: 'HR',
title: 'CFO',
name: 'VB Jain',
color: '#007ad0',
},
{
id: 'Product',
name: 'Database Administrator',
},
]
```

这个示例是自上而下的 IECE 数字组织结构图（股东、董事会、CEO、CTO、CFO 等）。如果要开发一个组织结构图，需要以下依赖项：

jQuery：

Angular：

```typescript
import * as Highcharts from 'highcharts/highcharts';
import Sankey from 'highcharts/modules/sankey';
import Organization from 'highcharts/modules/organization';
```

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from "highcharts";
import Pareto from 'highcharts/modules/pareto';
Pareto(Highcharts);
@Component({
selector: 'app-pareto-chart',
templateUrl: './pareto-chart.component.xhtml',
styleUrls: ['./pareto-chart.component.css']
})
export class ParetoChartComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'column'
},
title: {
text: '男性脱发原因',
},
tooltip: {
shared: true,
},
xAxis: {
categories: [
'遗传',
'化学损伤',
'压力',
'吸烟',
'维生素缺乏',
'感染',
],
},
yAxis: [{
title: {
text: ''
}
}, {
title: {
text: ''
},
minPadding: 0,
maxPadding: 0,
max: 100,
min: 0,
opposite: true,
labels: {
format: "{value}%"
}
}],
series: [{
type: 'pareto',
name: '帕累托',
yAxis: 1, // 声明的 y 轴数量
baseSeries: 1 // 柱状图序列的索引
}, {
name: '频率',
type: 'column',
data: [50, 15, 11, 6, 3, 2],
color: '#FF0000'
}]
};
}
```

清单 6-26 `pareto-chart.component.ts`

运行清单 6-26 的代码，你将得到如图 6-15 所示的输出。

![帕累托图呈现了男性脱发原因，并绘制了帕累托折线和频率柱状图。折线在感染处达到接近 100% 的峰值，柱状图在遗传处达到约 50 的峰值。它同时标注了吸烟的帕累托值为 94.252873563218，频率为 6。](img/488279_2_En_6_Fig15_HTML.jpg)

**图 6-15** 帕累托图
```

# 组织结构图

为了完整理解代码，请将清单 6-28 中的代码复制到 `organization-chart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts/highcharts';
import Sankey from 'highcharts/modules/sankey';
import Organization from 'highcharts/modules/organization';
import Accessability from 'highcharts/modules/accessibility';

Sankey(Highcharts);
Organization(Highcharts);
Accessability(Highcharts);

// 引入自定义属性。
interface ExtendedPoint extends Highcharts.Point {
  toNode: {
    name: String;
    id: String;
  };
  fromNode: {
    id: String;
  };
}

interface ExtendedPlotOrganizationLevelsOptions
  extends Highcharts.PlotOrganizationLevelsOptions {
  height: Number;
}

@Component({
  selector: 'app-organisation-chart',
  templateUrl: './organisation-chart.component.xhtml',
  styleUrls: ['./organisation-chart.component.css']
})
export class OrganisationChartComponent {
  Highcharts: typeof Highcharts = Highcharts;
  chartOptions: Highcharts.Options = {
    chart: {
      height: 600,
      inverted: true,
    },
    title: {
      text: 'IECE 数字组织结构图',
    },
    series: [
      {
        type: 'organization',
        name: 'IECE',
        keys: ['from', 'to'],
        data: [
          ['Stackholders', 'Board'],
          ['Board', 'CEO'],
          ['CEO', 'CTO'],
          ['CEO', 'HR'],
          ['CTO', 'Product'],
          ['CTO', 'Web'],
          ['HR', 'Market'],
          ['HR', 'Market'],
          ['CTO', 'Market'],
        ] as any,
        levels: [
          {
            level: 0,
            color: 'green',
            dataLabels: {
              color: 'black',
            },
            height: 25,
          } as ExtendedPlotOrganizationLevelsOptions,
          {
            level: 1,
            color: 'orange',
            dataLabels: {
              color: 'black',
            },
            height: 25,
          },
          {
            level: 2,
            color: '#980104',
          },
          {
            level: 4,
            color: '#359154',
          },
        ],
        nodes: [
          {
            id: 'Shareholders',
          },
          {
            id: 'Board',
          },
          {
            id: 'CEO',
            title: 'CEO',
            name: 'Sourabh Mishra',
            image:
              'https://m.media-amazon.com/images/S/amzn-author-media-prod/5khlg2dgom6plqp7ptfumc8n4s._SX450_.jpg',
          },
          {
            id: 'CTO',
            title: 'CTO',
            name: 'Andre P.',
            color: '#007ad0',
          },
          {
            id: 'HR',
            title: 'CFO',
            name: 'VB Jain',
            color: '#007ad0',
          },
          {
            id: 'Product',
            name: '数据库管理员',
          },
          {
            id: 'Web',
            name: 'Web 开发人员，系统管理员',
          },
          {
            id: 'Market',
            name: '市场团队',
            column: 5,
          },
        ],
        colorByPoint: false,
        color: '#007ad0',
        dataLabels: {
          color: 'white',
        },
        borderColor: 'white',
        nodeWidth: 65,
      },
    ],
    tooltip: {
      outside: true,
    },
  };
}
```

现在是时候为 `.xhtml` 文件添加代码了，因此将清单 6-29 中的代码添加到 `organization-chart.component.xhtml` 文件中。

使用 `ng serve` 运行此代码，你将得到如图 6-17 所示的输出结果。

![组织结构图](img/488279_2_En_6_Fig17_HTML.jpg)

IECE 数字组织结构图包含股东，接着是董事会，然后是首席执行官 Sourabh Mishra。在 CEO 之下是首席技术官 Andre P. 和首席财务官 VB Jain。在 CTO 和 CFO 之下，该图表进一步包含数据库管理员、Web 开发人员和系统管理员，最后由市场团队跟进。

**图 6-17** 组织结构图

## 时间线图表

时间线图表旨在展示随时间推移的历程。在这里，你可以以垂直或水平线的形式定义关键事件。对于每个事件，你可以设置事件描述，以便用户通过工具提示了解事件的详细信息。如果要使用 `Highcharts` 制作时间线图表，需要以下依赖项：

**jQuery：**

**Angular：**

```typescript
import * as Highcharts from 'highcharts';
import TimeLine from 'highcharts/modules/timeline';
TimeLine(Highcharts);
```

现在将清单 6-30 的代码复制到 `timelineSeries-Chart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
import TimeLine from 'highcharts/modules/timeline';
TimeLine(Highcharts);

@Component({
  selector: 'app-timeline-series-chart',
  templateUrl: './timeline-series-chart.component.xhtml',
  styleUrls: ['./timeline-series-chart.component.css']
})
export class TimelineSeriesChartComponent  {
  Highcharts: typeof Highcharts = Highcharts;
  chartOptions: Highcharts.Options = {
    chart: {
      type: 'timeline',
      inverted: true
    },
    yAxis: {
      visible: false
    },
    title: {
      text: 'IECE 集团发展历程'
    },
    series: [{
      type: 'timeline',
      dataLabels: {
        connectorColor: 'black',
        connectorWidth: 3
      },
      data: [{
        name: '公司成立',
        label: '1975 年：电子研究所诞生',
```

## 时间线图表

在清单 6-30 中，图表的`type`是`timeline`。下一行有个名为`inverted: true`的属性，这意味着你可以垂直模式查看时间线。如果你想以水平模式开发，将其设置为`false`。接下来在`series`部分有一个名为`dataLabels`的属性；在这里你可以为标签的连接线设置`colors`和`width`。运行上述代码后，你将获得如图 6-18 所示的输出。

![](img/488279_2_En_6_Fig18_HTML.jpg)

时间线图表提供了关于公司成立、IECE 成立、IECE 库存控制软件发布以及最后 IECE Digital 启动的信息。

图 6-18 使用 Highcharts 的时间线图表演示

## 甘特图

甘特图用于展示项目进度。亨利·甘特引入了甘特图。这种图表还展示项目活动与当前进度状态之间的关系。在甘特图中，垂直轴可以定义要执行的任务，水平轴可以表示时间间隔和进度。开发甘特图需要以下依赖项：

**jQuery：**

**Angular：**

```typescript
import { Component } from '@angular/core';
import * as Highcharts from 'highcharts';
import GanttModule from 'highcharts/modules/gantt';
GanttModule(Highcharts);
```

清单 6-31 的代码展示了如何使用甘特图展示软件项目的开发进度。将清单 6-31 的代码复制到`gantt-chart.component.ts`文件中。

```typescript
import { Component } from '@angular/core';
import * as Highcharts from 'highcharts';
import GanttModule from 'highcharts/modules/gantt';
GanttModule(Highcharts);

Highcharts.setOptions({
    title: {
        style: {
            color: 'blue'
        }
    },
    legend: {
        enabled: false
    }
});

@Component({
    selector: 'app-gantt-chart',
    templateUrl: './gantt-chart.component.xhtml',
    styleUrls: ['./gantt-chart.component.css']
})
export class GanttChartComponent {
    Highcharts: typeof Highcharts = Highcharts;
    chartGantt: Highcharts.Options = {
        xAxis: {
            min: Date.UTC(2023, 3, 1),
            max: Date.UTC(2023, 3, 31)
        },
        title: {
            text: 'IECE 库存控制器项目进度'
        },
        series: [{
            name: 'IECE 库存控制器项目',
            type: 'gantt',
            data: [{
                name: '启动项目需求分析',
                start: Date.UTC(2023, 3, 5),
                end: Date.UTC(2023, 3, 15),
                completed: 0.90
            },
            {
                name: '开发',
                start: Date.UTC(2023, 3, 11),
                end: Date.UTC(2023, 3, 22),
                completed: {
                    amount: 0.35,
                    fill: 'green'
                }
            },
            {
                name: '持续测试软件',
                start: Date.UTC(2023, 3, 15),
                end: Date.UTC(2023, 3, 29)
            }]
        }]
    };
}
```

在`xAxis`部分，你设置了项目的最小（开始日期）和最大日期（结束日期）。在`series`部分，添加了三个新属性：

* `start`：这是日期时间属性，用于定义特定任务的开始日期。
* `end`：这里设置特定任务的结束日期时间。
* `completed`：在这里你可以定义某个特定任务完成了多少百分比。

你定义了`min`和`max`，其中设置了开始日期和结束日期；`completed`属性用于填充该特定部分完成的百分比值。现在将清单 6-32 的代码复制到`gantt-chart.component.xhtml`中以显示页面。

```html
清单 6-32
gantt-chart.component.xhtml
```

运行清单 6-32 的代码后，你将获得如图 6-19 所示的输出。

![](img/488279_2_En_6_Fig19_HTML.jpg)

甘特图提供了 IECE 库存控制器项目的进度信息。它展示了从第 47 周到第 51 周的启动项目需求分析、开发和持续测试软件的过程。

图 6-19 使用 Highcharts 的甘特图演示

## 更多图表

### 偏差图

偏差图由两个或多个对齐的条形图设计而成。当图表展示一组或多组定量值与参考值集的差异时，它会显示偏差关系。公司和不同领域的人们使用偏差图来更好地理解数据。在此演示中，你将偏差图用作阶梯图，通过步骤连接。此图表用于质量度量。

**公式：** `最大值-最小值/步数 = 步长`

清单 6-33 显示了展示偏差图的代码。这里你使用了钟形曲线。将此代码添加到`deviation-chart.component.ts`中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts/highcharts';
import Bellcurve from 'highcharts/modules/histogram-bellcurve';
Bellcurve(Highcharts);

@Component({
    selector: 'app-deviation-chart',
    templateUrl: './deviation-chart.component.xhtml',
    styleUrls: ['./deviation-chart.component.css']
})
export class DeviationChartComponent {
    title = 'myHighChartsApp';
    Highcharts: typeof Highcharts = Highcharts;
    chartOptions: Highcharts.Options = {
        title: {
            text: '按范围统计样本数'
        },
        xAxis: {
            min: 0,
            max: 4,
            tickInterval: 1
        },
        series: [{
            type: 'histogram',
            baseSeries: 's1',
            zIndex: -1,
            binsNumber: 5,
            color: 'transparent',
            borderWidth: 2,
            borderColor: 'green'
        }, {
            type: 'scatter',
            data: [0.17, 0.17, 0.18, 0.22, 0.26, 0.67, 0.98, 2.80,2.92, 3.30],
            id: 's1',
            visible: false,
            showInLegend: false
        }]
    }
}
```

使用 `ng serve` 运行此应用，你将看到如图 6-20 所示的输出。在代码中，你将 `xAxis` 的最小点设为 0，最大点设为 4。图表 `type` 为 `histogram`（直方图）。你将这个基础序列与 `s1` 连接，再将其与散点数据序列连接。你将此图表的 `visible` 和 `showInLegend` 均设为 `false`。

![](img/488279_2_En_6_Fig20_HTML.jpg)

按范围划分的样本计数偏差图。右上角有一个菜单图标。

图 6-20 偏差图

### 气泡序列图

气泡图是一种对比图表。它是散点图的扩展，以 `x`、`y`、`z` 的形式展示三个值之间的关系；每个点对应一个数据点。通过气泡图，你可以了解一个国家不同州有多少成年人、儿童和老年人，从而比较该国各州人口的高低。当需要进行内部和外部比较时，可以选择这种图表类型。接下来的示例展示了 ABC 软件在不同国家的销售情况，包括市场份额、销售额和销售增长。

如果你想开发一个气泡图，需要以下依赖项：

**jQuery：**

**Angular：**

```javascript
import * as Highcharts from 'highcharts/highcharts';
import HighchartsMore from 'highcharts/highcharts-more';
HighchartsMore(Highcharts);
```

清单 6-34 展示了气泡图的代码。将清单 6-34 的代码复制到 `bubble-chart.component.ts` 文件中。

```javascript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts/highcharts';
import HighchartsMore from 'highcharts/highcharts-more';
HighchartsMore(Highcharts);

interface ExtendedPointOptionsObject extends Highcharts.PointOptionsObject {
    country: string;
}

@Component({
    selector: 'app-bubble-chart',
    templateUrl: './bubble-chart.component.xhtml',
    styleUrls: ['./bubble-chart.component.css']
})
export class BubbleChartComponent {
    title = 'myHighChartsApp';
    Highcharts: typeof Highcharts = Highcharts;
    chartOptions: Highcharts.Options = {
        chart: {
            type: 'bubble',
            plotBorderWidth: 1,
        },
        legend: {
            enabled: false,
        },
        title: {
            text: 'ABC 软件的总收入（按国家划分）',
        },
        xAxis: {
            gridLineWidth: 1,
            title: {
                text: '市场份额',
            },
            labels: {
                format: '{value} ',
            },
        },
        yAxis: {
            startOnTick: false,
            endOnTick: false,
            title: {
                text: '销售额（千万卢比）',
            },
            labels: {
                format: '{value} $',
            },
            maxPadding: 0.2,
        },
        tooltip: {
            useHTML: true,
            headerFormat: '',
            pointFormat:
                '{point.country}' +
                '市场份额：{point.x} %' +
                '销售额：{point.y} 千万' +
                '销售增长：{point.z}%',
            footerFormat: '',
            followPointer: true,
        },
        plotOptions: {
            series: {
                dataLabels: {
                    enabled: true,
                    format: '{point.name}',
                },
            },
        },
        series: [
            {
                type: 'bubble',
                data: [
                    { x: 40, y: 70, z: 80, name: 'DE', country: '德国' },
                    { x: 45, y: 70, z: 135, name: 'FI', country: '芬兰' },
                    { x: 35, y: 68, z: 180, name: 'ES', country: '西班牙' },
                    { x: 30, y: 45, z: 142, name: 'FR', country: '法国' },
                    { x: 55, y: 65, z: 190, name: 'IN', country: '印度' },
                ] as Array,
            },
        ],
    };
}
```

清单 6-34 `bubble-chart.component.ts`

在 `series` 部分，你有 `x`、`y`、`z`、`name` 和 `country`，其中 `x` 表示市场份额，`y` 表示销售额，`z` 表示销售增长，`name` 部分表示国家代码。接着，图表 `type` 为 `bubble`，因为这里你构建了一个气泡序列。

在 `plotOptions` 中，你可以定义 `dataLabels`，这里你设置了名称的点格式。

```javascript
plotOptions: {
    series: {
        dataLabels: {
            enabled: true,
            format: '{point.name}',
        },
    },
},
```

如果你运行上述代码，你的气泡序列将如图 6-21 所示。

![](img/488279_2_En_6_Fig21_HTML.jpg)

气泡序列图展示了 ABC 软件的总收入。FI 的气泡表示芬兰，其市场份额为 45%，销售额为 70 千万卢比，销售增长为 135%。

图 6-21 气泡序列图

### Highcharts 中的自定义工具提示

清单 6-34 展示了工具提示的自定义格式，因此你可以设置自己的工具提示并以自己的方式展示信息。你也可以添加 HTML 标签和 CSS 设计。对于气泡图，你必须以 `x`、`y` 和 `z` 的形式显示值。请参阅以下代码：

```javascript
tooltip: {
    useHTML: true,
    headerFormat: '',
    pointFormat:
        '{point.country}' +
        '市场份额：{point.x} %' +
        '销售额：{point.y} 千万' +
        '销售增长：{point.z}%',
    footerFormat: '',
    followPointer: true,
},
```

这里你设置了 `useHTML: true`、`headerformat`、`pointFormat`、`footerFormat` 和 `followPointer`。

### 依赖关系轮图

依赖关系轮图是一种有吸引力的连接节点图，有助于可视化图表中两个依赖节点（元素）之间的关系。其节点连接并绘制在一个圆内。

在清单 6-35 中，你将看到有多少员工从一家公司跳槽到另一家公司。这些数据通过连接线的宽度来编码，以可视化员工流动量，并用颜色来表示公司，为获得更好的可视性而略微降低饱和度。将代码复制到 `dependency-wheel-chart.ts` 中。

```javascript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts/highcharts';
import sankey from 'highcharts/modules/sankey';
import dependencywheel from 'highcharts/modules/dependency-wheel';
import accesibility from 'highcharts/modules/accessibility';
sankey(Highcharts);
dependencywheel(Highcharts);
accesibility(Highcharts);

@Component({
    selector: 'app-dependency-wheel-chart',
    templateUrl: './dependency-wheel-chart.component.xhtml',
    styleUrls: ['./dependency-wheel-chart.component.css']
})
```

# 依赖关系轮图

```typescript
export class DependencyWheelChartComponent {

    title = 'myHighChartsApp';

    Highcharts: typeof Highcharts = Highcharts;

    chartOptions: Highcharts.Options = {

        accessibility: {

            point: {

                valueDescriptionFormat: '{index}. 从 {point.from} 到 {point.to}：{point.weight}.'

            }

        },

        title:{

            text: '员工从一家公司跳槽到另一家公司',

        },

        series: [{

            keys: ['from', 'to', 'weight'],

            data: [

                ['ABCCorp', 'WinCorp', 7],

                ['ABCCorp', 'FinTech', 3],

                ['ABCCorp', 'RoseInc', 3],

                ['ABCCorp', 'GIL', 2],

                ['GIL', 'RoseInc', 8],

                ['GIL', 'WinCorp', 7],

                ['GIL', 'MaxInc', 3],

                ['MaxInc', 'JbnInc', 2],

                ['MaxInc', 'JIL', 8],

                ['MaxInc', 'GIL', 4],

                ['MaxInc', 'RoseInc', 2],

                ['USCorp', 'PSInc', 4],

                ['USCorp', 'JIL', 1],

                ['USCorp', 'JbnInc', 1],

                ['USCorp', 'WinCorp', 5],

                ['JbnCorp', 'JIL', 2],

                ['JbnCorp', 'PsInc', 1],

                ['PsInc', 'JILInc', 3],

                ['PsInc', 'JbnInc', 3],

                ['KenFinTech', 'NPS', 2],

                ['KenFinTech', 'JLL', 5],

                ['NPS', 'USCorp', 3],

                ['JLL', 'RoseInc', 3],

                ['RoseInc', 'UsCorp', 2],

                ['EksInfotech', 'RoseInc', 8],

                ['PsInc', 'JVC', 7],

                ['JBCInc', 'CCDCorp', 9],

                ['BCCI', 'JLL', 10],

                ['WIL', 'MFR', 3],

            ],

            type: 'dependencywheel',

            name: '依赖关系轮序列',

            dataLabels: {

                color: '#333',

                style: {

                    textOutline: 'none'

                },

                textPath: {

                    enabled: true

                },

                distance: 10

            },

            size: '95%'

        }]

    }

}
```

清单 6-35 `dependency-wheel-chart.component.ts`

这里图表 `type` 为 `dependencywheel`。在 `series` 部分，你有 `from`、`to` 和 `weight` 这几个键。在 `from` 部分，标示员工之前工作的公司。`to` 部分用于新公司，`weight` 表示从一家公司转到另一家公司的员工数量。`data` 属性是基于数组的属性，你可以根据键来构建数据集合。

如果你运行这段代码，它将如图 6-22 所示。

![依赖关系轮图](img/488279_2_En_6_Fig22_HTML.jpg)

依赖关系轮图展示了员工从一家公司跳槽到另一家公司的情况。图中包括 `JLL`、`CCDCorp`、`Infotech`、`JVC`、`GIL` 等公司。

图 6-22 依赖关系轮图

## 误差棒系列

误差棒图用于理解数据中的不确定性或误差。您可以在散点图中应用误差图。误差棒图提供了关于不确定性的额外细节层次。通过误差棒图，您可以非常容易地找出标准差和置信区间。

此示例展示了一家公司如何完成订单以及他们离完成还有多远。月份在 X 轴上，两个 Y 轴分别表示工单和订单完成度。

如果您想使用 Highcharts 创建误差棒图，需要以下依赖项：

**jQuery:**

**Angular:**

```typescript
import * as Highcharts from 'highcharts/highcharts';
import HighChartsMore from 'highcharts/highcharts-more';
import Accessability from 'highcharts/modules/accessibility';

HighChartsMore(Highcharts);
Accessability(Highcharts);
```

现在，将清单 6-36 中的代码复制到 `error-bar-chart.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts/highcharts';
import HighChartsMore from 'highcharts/highcharts-more';
import Accessability from 'highcharts/modules/accessibility';

HighChartsMore(Highcharts);
Accessability(Highcharts);

interface ExtendedChartOptions extends Highcharts.ChartOptions {
    zoomType: string;
}

@Component({
    selector: 'app-error-bar-chart',
    templateUrl: './error-bar-chart.component.xhtml',
    styleUrls: ['./error-bar-chart.component.css']
})
export class ErrorBarChartComponent {
    title = 'myHighChartsApp';
    Highcharts: typeof Highcharts = Highcharts;
    chartOptions: Highcharts.Options = {
        chart: {
            zoomType: 'xy'
        } as ExtendedChartOptions,
        title: {
            text: '订单 vs 完成度'
        },
        xAxis: [{
            categories: ['一月', '二月', '三月', '四月', '五月', '六月', '七月', '八月', '九月', '十月', '十一月', '十二月']
        }],
        yAxis: [{ // 主 Y 轴
            labels: {
                format: '{value} $',
                style: {
                    color: 'DarkOliveGreen',
                }
            },
            title: {
                text: '工单',
                style: {
                    color: 'DarkOliveGreen',
                }
            }
        }, { // 次 Y 轴
            title: {
                text: '完成度',
                style: {
                    color: 'DarkRed'
                }
            },
            labels: {
                format: '{value} %',
                style: {
                    color: 'DarkRed'
                }
            },
            opposite: true
        }],
        tooltip: {
            shared: true
        },
        series: [{
            name: '完成度',
            type: 'column',
            yAxis: 1,
            data: [49.9, 71.5, 99.4, 88.2, 100.0, 99.0, 67.6, 48.5, 26.4, 94.1, 97.6, 54.4],
            tooltip: {
                pointFormat: '{series.name}: {point.y:.1f}  '
            }
        }, {
            name: '完成度误差',
            type: 'errorbar',
            yAxis: 1,
            data: [[43, 52], [62, 69], [91, 99], [82, 100], [40, 50], [71, 79], [35, 43], [42, 49], [20, 22], [89, 99], [91, 98], [52, 56]],
            tooltip: {
                pointFormat: '(误差范围: {point.low}-{point.high} )'
            }
        }, {
            name: '工单',
            type: 'spline',
            data: [7.1, 6.7, 8.5, 12.5, 16.2, 19.5, 22.2, 24.5, 22.3, 17.3, 11.9, 9.2],
            tooltip: {
                pointFormat: '{series.name}: {point.y:.1f} '
            }
        }]
    }
}
```

}

}, {

name: '工单误差',

type: 'errorbar',

data: [[5, 8], [5.3, 7.4], [8.6, 10.2], [14.1, 15.2], [16, 19.1], [20.0, 22.0], [21.2, 24.3], [26.3, 27.7], [23.1, 23.7], [17.0, 19.1], [10.9, 13.0], [7.2, 9.0]],

tooltip: {

pointFormat: '(误差范围: {point.low}-{point.high})'

}

}],

}

}

清单 6-36

`error-bar-chart.component.ts`

在序列部分，图表类型为 `errorbar` 和 `spline`，用于找出订单和完成度之间的差异。如果您运行此代码，将得到如图 6-23 所示的输出。

![](img/488279_2_En_6_Fig23_HTML.jpg)

组合图描绘了订单与完成度的对比。工单的折线在八月达到峰值 24，而完成度的柱状图在五月达到峰值 100%。数值为近似值。

`图 6-23` 误差棒图

### 棒棒糖图

棒棒糖图与柱状图相同，但在视觉上有所不同。它由一条线和末尾的一个点组成。棒棒糖图用于比较较大的值。棒棒糖圆心的位置表示数值。

如果您想使用 Highcharts 绘制棒棒糖图，需要以下依赖项：

**jQuery:**

**Angular:**

```
import * as Highcharts from "highcharts";
import More from "highcharts/highcharts-more";
import Dumbell from "highcharts/modules/dumbbell";
import Lollipop from "highcharts/modules/lollipop";
```

将清单 6-37 中的代码复制到 `lolipop-chart.component.ts` 文件中。

```
import { Component, OnInit } from '@angular/core';
import * as Highcharts from "highcharts";
import More from "highcharts/highcharts-more";
import Dumbell from "highcharts/modules/dumbbell";
import Lollipop from "highcharts/modules/lollipop";

More(Highcharts);
Dumbell(Highcharts);
Lollipop(Highcharts);

@Component({
selector: 'app-lolipop-chart',
templateUrl: './lolipop-chart.component.xhtml',
styleUrls: ['./lolipop-chart.component.css']
})
export class LolipopChartComponent {
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
accessibility: {
point: {
valueDescriptionFormat: '{index}. {xDescription}, {point.y}.'
}
},
legend: {
enabled: false
},
subtitle: {
text: '2022'
},
title: {
text: '金砖国家人口'
},
tooltip: {
shared: true
},
xAxis: {
type: 'category'
},
yAxis: {
title: {
text: '人口'
}
},
series: [{
type: 'lollipop',
name: '人口',
data: [{
name: '巴西',
low: 216082487 ,
}, {
name: '俄罗斯',
low: 146080304
}, {
name: '印度',
low: 1417173173
}, {
name: '中国',
low: 1425887337
}, {
name: '南非',
low: 59893885
}]
}]
};
}
```

清单 6-37

`lolipop-chart.component.ts`

这里您使用了 `dumbbell` 和 `lollipop` 依赖项。在序列部分，图表 `类型` 是 `lollipop`，您需要一个数据数组。在 `name` 部分是国家名称，在 `low` 属性中是指人口数量。如果您运行此代码，将得到如图 6-24 所示的输出。

![](img/488279_2_En_6_Fig24_HTML.jpg)

一张人口与国家的棒棒糖图展示了金砖国家的人口。截至 2022 年，中国以约 14 亿人口位居首位，其次是印度 13 亿人口，而南非人口最少，为 1 亿。数值为近似值。

`图 6-24` 棒棒糖图

如果您想将此图表改为垂直方向，可以将 `inverted` 属性设置为 `true`。

```
chart: {
inverted : true,
},
```

如果您运行此代码，将得到如图 6-25 所示的输出。

![](img/488279_2_En_6_Fig25_HTML.jpg)

一张垂直棒棒糖图展示了金砖国家的人口。在 2022 年，中国以约 16 亿人口位居首位，其次是印度 15 亿人口，而南非人口最少，为 1 亿。数值为近似值。

`图 6-25` 垂直棒棒糖图

### 旭日图

旭日图旨在显示层次数据结构，其中层次结构由圆圈表示。中心代表树的根节点。每个圆圈定义了一个不同的层级。在旭日图中，您可以轻松定义分层数据结构。例如，假设您想要表示全球工厂生产情况。在每一层中，您可以轻松定义国家数据、州数据和城市数据。

要生成旭日图，需要以下依赖项：

**jQuery:**

**Angular:**

```
import * as Highcharts from "highcharts";
import HC_sunburst from "highcharts/modules/sunburst";
HC_sunburst(Highcharts);
```

此示例展示了 IECE 数字员工的全球分布情况，因此将清单 6-38 中的代码复制到 `sunburst-chart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from "highcharts";
import HC_sunburst from "highcharts/modules/sunburst";
HC_sunburst(Highcharts);

@Component({
selector: 'app-sunburst-chart',
templateUrl: './sunburst-chart.component.xhtml',
styleUrls: ['./sunburst-chart.component.css']
})
export class SunburstChartComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
// 让中心圆透明
colors: ['green'],
title: {
text: "IECE 全球数字员工实力分布"
},
series: [
{
type: "sunburst",
data: [
{
id: "0.0",
parent: "",
name: "IECE 集团"
},
{
id: "1.1",
parent: "0.0",
name: "亚洲",
value: 100000
},
{
id: "2.1",
parent: "1.1",
name: "印度",
value: 50000
},
{
id: "3.1",
parent: "2.1",
name: "德里",
value: 10000
},
{
id: "3.2",
parent: "2.1",
name: "班加罗尔",
value: 30000
},
{
id: "3.3",
parent: "2.1",
name: "金奈",
value: 10000
},
{
id: "2.2",
parent: "1.1",
name: "日本",

```javascript
value: 20000
},
{
  id: "3.4",
  parent: "2.2",
  name: "东京",
  value: 20000
},
{
  id: "2.3",
  parent: "1.1",
  name: "菲律宾",
  value: 30000
},
{
  id: "3.5",
  parent: "2.3",
  name: "马尼拉",
  value: 30000
},
{
  id: "1.2",
  parent: "0.0",
  name: "美洲",
  value: 50000
},
{
  id: "2.4",
  parent: "1.2",
  name: "北美",
  value: 25000
},
{
  id: "3.6",
  parent: "2.4",
  name: "纽约",
  value: 10000
},
{
  id: "3.6",
  parent: "2.4",
  name: "蒙特利尔",
  value: 10000
},
{
  id: "3.6",
  parent: "2.4",
  name: "墨西哥",
  value: 5000
},
{
  id: "2.5",
  parent: "1.2",
  name: "南美",
  value: 25000
},
{
  id: "3.8",
  parent: "2.5",
  name: "罗萨里奥",
  value: 25000
}
],
name: "根节点",
allowTraversingTree: true,
levelIsConstant: false,
cursor: "pointer",
dataLabels: {
  format: "{point.name}",
  filter: {
    property: "innerArcLength",
    operator: ">",
    value: 16
  },
  rotationMode: "circular"
},
levels: [
  {
    level: 1,
    dataLabels: {
      filter: {
        property: "outerArcLength",
        operator: ">",
        value: 64
      }
    }
  },
  {
    level: 2,
    color: 'darkgreen'
  },
  {
    level: 3,
    colorVariation: {
      key: "brightness",
      to: -0.5
    },
    color: 'lightblue'
  },
  {
    level: 4,
    colorVariation: {
      key: "brightness",
      to: 0.5
    },
    color: 'darkred'
  }
]
}
],
tooltip: {
  headerFormat: "",
  pointFormat: "{point.name}的员工总数为 {point.value}"
}
};
}
```

# 7. 构建实时仪表板

Sourabh Mishra^(a*)
^a IECE Digital，印度班加罗尔

在本章中，您将学习如何在仪表板中显示多个实时图表。为了更好地理解如何轻松使用 Web API 并开发实时仪表板，您将创建一个示例学习应用程序。在本章中，您还将学习一些 Angular 路由和 Forms 模块的高级概念，以便快速使用 Angular 和 Highcharts 构建交互式应用。

## 实时仪表板应用

在这个示例学习型电子作品集应用中，您将开发提供股票市场实时历史数据的功能。用户可以生成任何股票的投资组合并检查其盈亏。他们还可以查看跌幅最大和涨幅最大的股票，以便在投资方面做出更明智的决策。开发此应用的理念是让您理解并学习使用 Angular 和 Highcharts 设计交互式应用是多么简单。该应用将包含两个部分：

*   市场雷达部分
*   仪表板部分

对于市场雷达，用户可以将他们喜爱的股票添加到数据库中。然后，他们可以选择股票名称、日期和周期（如每日或每月），并非常快速地查看特定股票的表现。在仪表板部分，用户可以分析他们投资了多少以及是盈利还是亏损。

在第 5 章中，我讨论了如何使用.NET Core 在 Angular 中轻松使用 Web API。对于此应用，您将使用同一个 Angular 项目，如果需要，您也可以使用 Angular CLI 开发一个新的 Angular 应用，我在第 3 章中讨论过这一点。

该应用采用客户端-服务器架构模型设计，包含两个不同的项目。一个是 UI 端，您将使用 Angular 和 Highcharts 进行开发。对于服务器端，您将开发一个基于.NET 6 的 Web API。

### 应用功能

对于此应用，用户将获得两个菜单：

*   **市场雷达**：用户可以从下拉列表中选择您插入数据库的任何股票，并附带起始日期、结束日期以及每日和每月形式的周期类型参数。用户点击搜索按钮后，将根据所选条件生成图表。
*   **仪表板**：在此部分，用户可以查看其已投资股票的列表。他们可以查看盈亏组合图表以及涨幅最大/跌幅最大的投资图表。此应用将通过 Highcharts 让用户对其投资有更清晰的了解。

### 创建 Web API

对于此应用程序，你将使用 Visual Studio 创建一个 Web API。请前往 `文件 ➤ 新建项目 ➤ 选择 ➤ ASP.NET Core Web API 应用程序 (.NET 6)`（图 7-1）。在第 5 章中，你已经了解了如何使用 `.NET 6` 开发 Web API。请参见图 7-1。

![](img/488279_2_En_7_Fig1_HTML.jpg)

一张屏幕截图，其中包含一个写着 `搜索模板` 的搜索栏。其下方有所有语言、所有平台和所有项目类型等选项，每个选项都配有筛选条件。`ASP.NET Core Web API` 处于高亮状态。右下角有一个 `下一步` 按钮。

**图 7-1**
创建新项目

点击 `下一步` 按钮（图 7-2）。

![](img/488279_2_En_7_Fig2_HTML.jpg)

一张窗口截图，标题为 `配置你的新项目`。其中包含项目名称、位置、解决方案名称和框架的填写选项。右下角有 `上一步` 和 `创建` 两个选项。

**图 7-2**
配置新项目

在此，你必须提供项目名称，并且可以选择 `.NET 6` 版本。点击 `创建` 按钮进入 `创建新的 ASP.NET Web 应用程序` 屏幕（图 7-3）。

![](img/488279_2_En_7_Fig3_HTML.jpg)

一张窗口截图，标题为 `创建新的 ASP.NET Web 应用程序`。其下方有诸如 `空`、`Web Forms`、`MVC`、`Web API` 和 `单页应用程序` 等选项，其中 `Web API` 已被选中。右侧有身份验证、添加文件夹和核心引用以及高级等选项，每个选项下都附带某些设置。右下角有 `上一步` 和 `创建` 选项。

**图 7-3**
创建新的 Web API 应用程序

点击 `下一步` 按钮。你可以看到你的 Web API 已创建完成。在第一步中，你将调用与 CORS 相关的依赖项，因为这个 Web API 将被 Angular 应用使用。打开 `解决方案资源管理器`，右键单击项目并选择 `管理 NuGet 包` 选项（图 7-4）。

![](img/488279_2_En_7_Fig4_HTML.jpg)

`解决方案资源管理器` 窗口的截图。其中有一个搜索栏。它有一个选项列表，包括 `Stock API`、生成、重新生成、发布、概览、范围限定到此、添加、`管理 NuGet 包`、调试、源代码管理、剪切、删除、重命名、卸载项目、在文件资源管理器中打开文件夹和属性。`管理 NuGet 包` 处于高亮状态。

**图 7-4**
为项目管理 NuGet 包

搜索 `Microsoft.AspNet.WebApi.Cors`。你会得到相同的列表，因此选择 `Microsoft.AspNet.WebApi.Cors` 并点击 `安装` 按钮（图 7-5）。

![](img/488279_2_En_7_Fig5_HTML.jpg)

`NuGet 包管理器：Stock API` 的截图。它有诸如 `浏览`、`已安装` 和 `更新` 等选项。其下方，`Microsoft.AspNet.WebApi.Cors` 已被选中。右侧有高亮显示的 `安装` 选项和描述。它有诸如版本、许可证、项目 URL 和标记等描述信息。

**图 7-5**
安装 `Microsoft.AspNet.WebApi.Cors`

现在点击 `确定` 按钮（图 7-6）。

![](img/488279_2_En_7_Fig6_HTML.jpg)

一个对话框的截图，标题为 `预览更改`。其中包含信息：`Visual Studio 即将对此解决方案进行更改。单击“确定”继续执行下面列出的更改。` 它显示了 `正在安装...`，其下方是 `Microsoft.AspNet.Cors.5.2.7` 和 `Microsoft.AspNet.WebApi.Cors.5.2.7`。右下角有 `确定` 和 `取消` 选项。

**图 7-6**
为项目安装 NuGet 包

点击 `我接受` 按钮。此步骤之后，NuGet 包的安装将完成。

现在是时候设置 CORS 了，所以打开 `解决方案资源管理器 ➤ Program.cs` 并复制清单 7-1 中的代码。

```csharp
var builder = WebApplication.CreateBuilder(args);

// 向容器添加服务。
```

```markdown
### 设置数据库

此学习应用程序需要一个数据库，因为你希望使用实时数据。在本节中，你将开发一个名为 `StockDb` 的数据库。`StockDb` 包含一个名为 `StockMaster` 的表，你将在其中存储与股票相关的信息。对于实时信息，你将从一个 NuGet 服务（即 Alpha Vantage API）获取数据。

让我们创建数据库。这里你将使用 Visual Studio，但你也可以根据自己的需求选择平台。

要在 Visual Studio 中创建数据库，请前往 `视图 ➤ SQL Server 对象资源管理器`。打开一个连接并右键单击 `数据库` 文件夹，然后选择 `添加新数据库`（图 7-7）。

![SQL Server 对象资源管理器的截图，其下方有如下选项：SQL Server、数据库和项目。数据库被选中，并具有下拉选项，如数据比较、发布数据层应用程序、添加新数据库和刷新。添加新数据库处于高亮状态。](img/488279_2_En_7_Fig7_HTML.jpg)

**图 7-7** 使用 Visual Studio 添加新数据库

一旦你点击 `添加新数据库`，你将看到如图 7-8 所示的屏幕。设置数据库名称并点击 `确定` 按钮。

![创建数据库对话框的截图。它有数据库名称和数据库位置的填写框。右下角有确定和取消选项。](img/488279_2_En_7_Fig8_HTML.jpg)

**图 7-8** 创建数据库屏幕

你的数据库已创建。现在是时候创建表了。展开 `StockDb` 并右键单击 `表` 文件夹，然后选择 `添加新表`（图 7-9）。

![SQL Server 对象资源管理器窗口的截图。其下方有诸如 SQL Server、数据库、安全性、服务器对象等选项。StockDb 下的表被选中，此时会弹出一个单独的对话框来显示诸如数据比较、添加新表和刷新等选项。](img/488279_2_En_7_Fig9_HTML.jpg)

**图 7-9** 添加新表屏幕

现在将清单 7-2 中的脚本添加到 T-SQL 部分（图 7-10）。

![dbo.StockMaster 的截图。它有一个表格，列标题为名称、数据类型、允许为空和默认值。允许为空列有复选框，StockId、StockName、BuyPrice、Quantity 和 IsActive 的复选框已被勾选。下方是为该表编写的脚本。](img/488279_2_En_7_Fig10_HTML.jpg)

**图 7-10** 添加表脚本

```sql
CREATE TABLE [dbo].[StockMaster] (
    [Id]         INT            IDENTITY (1, 1) NOT NULL,
    [StockId]   NVARCHAR (50) NULL,
    [StockName] NVARCHAR (50) NULL,
    [BuyPrice]  DECIMAL (18)  NULL,
    [Qty]        DECIMAL (18)  NULL,
    [IsActive]  BIT            NULL,
    PRIMARY KEY CLUSTERED ([Id] ASC)
);
```

点击**更新**按钮。之后，你会看到一个对话框，选择**更新数据库**，你的表就会被更新。右键点击 `StockMaster` 表并选择**查看数据**。现在你可以输入一些数据（图 7-11）。输入数据时，请记住要添加正确的 `stockId`。因此，如果你访问纳斯达克网站，就能获得每只股票正确的 `stockId`。例如，微软是 MSFT，安赛乐米塔尔是 MT，谷歌是 GOOGL，印孚瑟斯是 INFY。请查找你正确的 `stockId` 并填入数据库表中。

![一张 dbo stock master 的屏幕截图。表格包含列标题：I d、Stock I d、Stock Name、Buy Price、Qty 和 Is Active。表格共有 7 行数据。](img/488279_2_En_7_Fig11_HTML.jpg)

**图 7-11** 手动向表中添加数据

### 使用 Entity Framework Core 创建数据库优先的方法

在本节中，你将使用 Entity Framework Core 设置一个数据库优先的方法。关于数据库优先方法和 Entity Framework 的更多细节，请参考第 5 章，我在那里详细讨论了这一过程。

对于 Entity Framework Core 的数据库优先方法，你需要从 NuGet 获取一些依赖项。请遵循以下步骤。

**步骤 1：** 转到**包管理器控制台**，并逐一输入以下命令：

```
Install-Package Microsoft.Entityframeworkcore.SqlServer
Install-Package Microsoft.Entityframeworkcore.design
Install-Package Microsoft.Entityframeworkcore.tools
```

**步骤 2.** 创建一个名为 `Models` 的文件夹。

**步骤 3.** 现在是时候对数据库进行脚手架了。通过此方法，你可以设置提供程序、连接字符串和输出目录名称。因此，请复制并粘贴以下命令，并进行必要的更改：

```
scaffold-dbcontext -provider Microsoft.Entityframeworkcore.sqlserver -connection "Data Source=(localdb)\MSSQLLocalDB; Initial Catalog=StockDb" -OutputDir Models
```

第一个命令是`scaffold-dbcontext`。此处你必须提供`EntitiyFrameworkcore.Sqlserver`、已建立的连接数据源（你可以从你的数据源中获取，这部分需要根据你的本地设置进行更改）。接下来，你需要设置数据库名称，即`StockDb`，最后但同样重要的是输出目录，你已将其设置为`Models`。

如果你打开`Models`文件夹，你会得到两个文件：第一个是`StockdbContext`，第二个是`StockMaster`。`StockDbContext`是表示数据库结构的主要文件；数据库操作中会需要这个实例。`StockMaster`是你在数据库中创建的表。

## 现在，使用 Entity Framework Core 的数据库优先设置已完成。下一步是设置 NASDAQ API。在本应用程序中，出于学习目的，你将使用 Alpha Vantage Finance API，这样用户就可以从股票市场获取实时数据。对于此过程，你需要以下依赖项：

`步骤 1.` 从 NuGet 包管理器控制台安装第一个依赖项。

```
Install-Package AlphaVantage.Net.Core -Version 2.0.1
```

这是适用于 .NET Core 的 Alpha Vantage API 的基本依赖项。

`步骤 2.` 再安装一个依赖项，即：

```
Install-Package AlphaVantage.Net.Stocks -Version 2.0.1
```

此依赖项是安装股票 API 所必需的。

## 现在添加一个名为 `ProjectModels` 的新文件夹，并添加一个 `Model` 类。这将有助于未来的开发。因此，对于此应用程序，你将创建一个 `StockModel` 类。为此，请转到`解决方案资源管理器`，右键单击`Model`类，提供类的名称，然后单击`添加`按钮。现在将清单 7-3 的代码添加到这个`StockModel`类中。

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Web;

namespace Alpha.Models
{
    public class StockModel
    {
        public string StockId { get; set; }
        public string StockName { get; set; }
        public string Date { get; set; }
        public decimal Open { get; set; }
        public decimal High { get; set; }
        public decimal Low { get; set; }
        public decimal Close { get; set; }
        public decimal Volume { get; set; }
        public decimal? BuyPrice { get; set; }
        public decimal? Qty { get; set; }
        public bool IsActive { get; set; }
        public decimal? TotalInvested { get; set; }
        public decimal? CurrentValue { get; set; }
        public decimal? TotalGain { get; set; }
    }
}
```

## 现在是时候创建一个 API 控制器了，你可以在其中编写业务逻辑。打开`解决方案资源管理器`，右键单击`控制器`文件夹，然后从列表中选择`添加` ➤ `控制器` ➤ `Web API 2 控制器 - 空`（图 7-12）。

![添加脚手架对话框的屏幕截图。左上角显示“已安装”字样，下方是“通用”和“控制器”。列出了各种控制器，其中“Web A P I 2 控制器，空”被高亮显示。右下角有“添加”和“取消”选项。](img/488279_2_En_7_Fig12_HTML.jpg)

`图 7-12` 添加一个新的 Web API 控制器

单击`添加`按钮。你将看到`添加控制器`屏幕。提供你的控制器名称。对于此应用程序，请使用`StockController`。在此操作之后，你将看到`StockController`被添加到你的`控制器`文件夹中。此控制器将开始添加一些方法，这些方法将有助于获取和插入数据。

## 让我们理解这些方法。

- `AddStock()`: 此方法用于向`StockMaster`表中添加新的股票。在此方法中，你需要一个`StockId`。在此特定字段中，你必须提供股票简称；每家公司在纳斯达克都有别名。例如，微软是 MSFT，印孚瑟斯是 INFY，谷歌是 GOOGL。你可以从纳斯达克网站快速获取这些名称（如需帮助，可参考图 7-11）。Alpha Vantage Finance API 仅基于此股票 ID 跟踪数据，因此请仔细添加股票 ID；否则，数据将不会返回。然后，你需要股票名称、买入价、股票总数量和`IsActive`。你将使用 Entity Framework 编写此方法。
- `GetStock()`: 此方法将从`StockMaster`表中获取所有活动记录，并在市场雷达屏幕的下拉列表中显示股票集合。
- `GetStockData()`: 通过使用此方法，用户可以根据股票 ID、开始日期、结束日期和周期搜索其股票表现。此方法有助于基于时间探索股票表现。
- `GetActiveStock()`: 此方法提供`StockMaster`表中`IsActive = true`的股票列表。
- `GetDashboardPortfolioData()`: 此方法提供活动股票列表、总投资、股票的当前价值和总收益，以便你可以非常快速地预测和开发图表。
- `GetGainerLoserStockData()`: 此方法提供来自`StockMaster`表的涨幅最大和跌幅最大股票的数据。
- `GetStockClosingPrice()`: 此方法用于使用 Alpha Vantage API 获取股票信息。它需要将`stockId`和间隔类型信息传递给`GetTimeSeriesAsync`方法。

现在将清单 7-4 的代码复制到`StockController.cs`文件中。

```csharp
using Microsoft.AspNetCore.Http;
using Microsoft.AspNetCore.Mvc;
using AlphaVantage.Net.Core.Client;
using AlphaVantage.Net.Stocks;
using AlphaVantage.Net.Stocks.Client;
using AlphaVantage.Net.Common.Size;
using AlphaVantage.Net.Common.Intervals;
using Microsoft.AspNetCore.Cors;
using NodaTime;
using Interval = AlphaVantage.Net.Common.Intervals.Interval;
using Microsoft.IdentityModel.Tokens;
using StockApi.Models;
using StockApi.ProjectModels;

namespace StockApi.Controllers
{
    [EnableCors()] // 启用跨域资源请求
    [Route("api/[controller]")]
    [ApiController]
    public class StockController : ControllerBase
    {
        StockDbContext stockDbEntities = null;
        List stockModels = new List();

        private async Task GetStockClosingPrice(string stockId, DateTime startDate, DateTime endDate)
        {
            string apiKey = "2";
            using var client = new AlphaVantageClient(apiKey);
            using var stocksClient = client.Stocks();
            StockTimeSeries stockTs = await stocksClient.GetTimeSeriesAsync(stockId, Interval.Daily, OutputSize.Compact, isAdjusted: true);
            var query = stockTs.DataPoints.Where(c => c.Time >= startDate && c.Time <= endDate).ToList();
```

# API端点

## 获取仪表板投资组合数据

```csharp
[Route("~/api/GetDashboardPortfolioData")]
[HttpGet]
public List<StockModel> GetDashboardPortfolioData()
{
    var startDate = DateTime.UtcNow.AddDays(-5);
    var endDate = DateTime.UtcNow;
    stockDbEntities = new StockDbContext();
    var stockmasters = stockDbEntities.StockMasters
        .Where(x => x.IsActive == true).ToList();
    stockmasters.ForEach(x =>
    {
        var stockClosingData = GetStockClosingPrice(x.StockId, startDate, endDate).Result;
        if (stockClosingData != null)
        {
            StockModel stockModel = new StockModel();
            stockModel.StockId = x.StockId;
            stockModel.StockName = x.StockName;
            stockModel.BuyPrice = x.BuyPrice;
            stockModel.Qty = x.Qty;
            stockModel.TotalInvested = x.Qty * x.BuyPrice;
            stockModel.CurrentValue = x.Qty * (decimal)stockClosingData;
            stockModel.TotalGain = stockModel.CurrentValue - stockModel.TotalInvested;
            stockModels.Add(stockModel);
        }
    });
    return stockModels.OrderBy(c => c.TotalGain).ToList();
}
```

## 获取股票列表

```csharp
[Route("~/api/GetStock")]
[HttpGet]
public List<StockModel> GetStock()
{
    stockDbEntities = new StockDbContext();
    List<StockModel> stockModels = new List<StockModel>();
    var query = stockDbEntities.StockMasters.ToList();
    query.ForEach(x =>
    {
        StockModel stockModel = new StockModel();
        stockModel.StockId = x.StockId;
        stockModel.StockName = x.StockName;
        stockModels.Add(stockModel);
    });
    return stockModels;
}
```

## 添加股票

```csharp
[Route("~/api/AlphaAdvantage/AddStock")]
[HttpPost]
public IActionResult AddStock(string stockId)
{
    var stockModel = new StockModel();
    stockModel.StockId = stockId;
    try
    {
        stockDbEntities = new StockDbContext();
        StockMaster stockMaster = new StockMaster();
        stockMaster.StockId = stockModel.StockId;
        stockMaster.StockName = stockModel.StockName;
        stockMaster.BuyPrice = stockModel.BuyPrice;
        stockMaster.Qty = stockModel.Qty;
        stockMaster.IsActive = stockModel.IsActive;
        stockDbEntities.StockMasters.Add(stockMaster);
        stockDbEntities.SaveChanges();
    }
    catch (Exception ex)
    {
        return NotFound();
    }
    return Ok(true);
}
```

## 获取活跃股票

```csharp
[HttpGet]
public List<StockMaster> GetActiveStock()
{
    stockDbEntities = new StockDbContext();
    var stockmasters = stockDbEntities.StockMasters.Where(x => x.IsActive == true).ToList();
    return stockmasters;
}
```

## 获取股票历史数据

```csharp
[Route("~/api/GetStockData/{ticker}/{start}/{end}/{period}")]
[HttpGet]
public async Task<List<StockModel>> GetStockData(string ticker = "", string start = "", string end = "", string period = "")
{
    var p = AlphaVantage.Net.Common.Intervals.Interval.Monthly;
    var stockClosingData = GetStocksDataByDate(ticker, Convert.ToDateTime(start), Convert.ToDateTime(end), period).Result;
    List<StockModel> models = new List<StockModel>();
    foreach (var r in stockClosingData)
    {
        models.Add(new StockModel
        {
            StockId = ticker,
            StockName = ticker,
            Date = r.Time.ToString("yyyy-MM-dd"),
            Open = r.OpeningPrice,
            High = r.HighestPrice,
            Low = r.LowestPrice,
            Close = r.ClosingPrice,
            Volume = r.Volume
        });
    }
    return models.ToList();
}
```

## 获取股票历史数据（私有方法）

```csharp
private async Task<List<StockTimeSeries.DataPoint>> GetStocksDataByDate(string stockId, DateTime startDate, DateTime endDate, string period = "")
{
    StockTimeSeries stockTs = null;
    string apiKey = "2";
    using var client = new AlphaVantageClient(apiKey);
    using var stocksClient = client.Stocks();
    if ((period == "daily") || (period.IsNullOrEmpty()))
    {
        stockTs = await stocksClient.GetTimeSeriesAsync(stockId, Interval.Daily, OutputSize.Compact, isAdjusted: true);
    }
    else if (period == "monthly")
    {
        stockTs = await stocksClient.GetTimeSeriesAsync(stockId, Interval.Monthly, OutputSize.Compact, isAdjusted: true);
    }
    var query = stockTs.DataPoints.Where(c => c.Time >= startDate && c.Time <= endDate).ToList();
    return query;
}
```

## 获取涨跌幅股票数据

```csharp
[Route("~/api/GetGainerLoserStockData/{ticker}/{period}")]
[HttpGet]
public async Task<List<StockModel>> GetGainerLoserStockData(string ticker = "", string period = "")
{
    var p = AlphaVantage.Net.Common.Intervals.Interval.Monthly;
    var startDate = DateTime.Now.AddMonths(-11);
    var endDate = DateTime.Now;
}
```

# 代码清单 7-4

文件 `StockController.cs`

```csharp
var stockClosingData = GetStocksDataByDate(ticker, startDate, endDate).Result;

List models = new List();

foreach (var r in stockClosingData)

{

models.Add(new StockModel

{

StockId = ticker,

StockName = ticker,

Date = r.Time.ToString("yyyy-MM-dd"),

Open = r.OpeningPrice,

High = r.HighestPrice,

Low = r.LowestPrice,

Close = r.ClosingPrice,

Volume = r.Volume

});

}

return models.ToList();

}

}

}
```

按`F5`运行代码，Web API 将启动，如图 7-13 所示。

现在，让我们使用`Highcharts`开发一个 Angular 应用。如果你想了解如何配置新的 Angular 应用，请参考第 3 章。

![](img/488279_2_En_7_Fig13_HTML.jpg)

> Swagger UI 窗口截图。顶部显示“Web App stock”。所有股票项前都有一个`get`选项，除了`/api/vantage/addstock`（其前有`post`选项）。所有股票项都有一个下拉菜单。

# 图 7-13 Swagger Swashbuckle API

## Angular 应用中的路由

对于不同页面之间的导航，路由起着至关重要的作用。每个应用都有不同的页面，而路由是用户在不同页面之间进行通信的方式。图 7-14 描述了本应用的架构。在本应用中，你有一个`index.xhtml`文件，它调用了`AppComponent`。在这里配置了所有菜单；当用户点击某个菜单时，相应的组件会被调用。

![](img/488279_2_En_7_Fig14_HTML.jpg)

> 应用架构流程图。它从`index.html`开始，指向`AppComponent`，进而指向`AddStockComponent`、`DashboardComponent`和`StockComponent`。

# 图 7-14 E-投资组合学习应用的应用架构

如果你想在你的应用中配置路由，首先必须将`RouterModule`从`'@angular/router'`导入到`app.module.ts`文件中，然后使用`.forRoot([ ])`定义路径和组件属性。

-   `path`：在这里定义 URL。例如，当用户点击仪表盘（dashboard）时，它会重定向到`localhost/dashboard`。你在路径区域指定的名称必须与 HTML 页面的锚标签中定义的名称一致。下一个例子将对此进行更详细的解释。
-   `component`：在此属性中，定义在菜单点击时你想要调用的组件名称。

# 示例：

```javascript
import {RouterModule} from '@angular/router'

imports: [

RouterModule.forRoot([

{ path: 'stock', component: StockComponent },

{ path: 'dashboard', component: DashboardComponent },

])

]
```

在上面的示例中，在`.forRoot`方法数组中，你为所有三个菜单定义了`path`和`component`。现在将代码清单 7-5 的代码复制到`app.module.ts`文件中，以便在你的应用中启用路由。

```typescript
import { NgModule } from '@angular/core';

import { BrowserModule } from '@angular/platform-browser';

import { AppRoutingModule } from './app-routing.module';

import { AppComponent } from './app.component';

import { HttpClientModule } from '@angular/common/http';

import { AddstockComponent } from './addstock/addstock.component';

import { DashboardComponent } from './dashboard/dashboard.component';

import { RouterModule } from '@angular/router'

import { FormsModule, ReactiveFormsModule } from '@angular/forms';

import { StockComponent } from './stock/stock.component';

@NgModule({

declarations: [

AppComponent,

AddstockComponent,

DashboardComponent,

StockComponent

],

imports: [

BrowserModule,

AppRoutingModule,

HighchartsChartModule,

HttpClientModule,

FormsModule,

ReactiveFormsModule,

RouterModule.forRoot([

{ path: 'stock', component: StockComponent },

{ path: 'dashboard', component: DashboardComponent },

])

],

providers: [],

bootstrap: [AppComponent]

})

export class AppModule { }

// Listing 7-5
// app.module.ts
```

现在，打开`app.component.ts`并添加代码清单 7-6 的代码。

```typescript
import { Component } from '@angular/core';

@Component({

selector: 'app-root',

templateUrl: './app.component.xhtml',

styleUrls: ['./app.component.css']

})

export class AppComponent {

constructor() {

}

ngOnInit() {

}

}

// Listing 7-6
// app.component.ts
```

这个文件没有什么特别之处，因为`app.component.ts`仅提供 HTML 和 CSS；当用户点击超链接时，它会被重定向到不同的组件。现在将代码清单 7-7 的代码复制到`app.component.css`中。

```css
.topnav {

background-color: #333;

overflow: hidden;

}

/* Style the links inside the navigation bar */

.topnav a {

float: left;

color: #f2f2f2;

text-align: center;

padding: 14px 16px;

text-decoration: none;

font-size: 17px;

}

/* Change the color of links on hover */

.topnav a:hover {

background-color: #ddd;

color: black;

}

/* Add a color to the active/current link */

.topnava.active {

background-color: rgb(221, 97, 25);

color: white;

}

// Listing 7-7
// app.component.css
```

打开`app.component.xhtml`并复制代码清单 7-8 的代码。在这里配置你的菜单超链接。

```html
Dashboard

Market Radar

<!-- Listing 7-8 -->
<!-- app.component.xhtml -->
```

## 代码清单 7-8

在代码清单 7-8 中，使用了`[routerLink]`指令，以便在点击时打开你的路由路径。这直接与你之前在`app.module.ts`中定义的`RouterModule.forEach([])`相关联。

现在是时候为你的 Angular 应用添加一个模型类了。类名是`stockmodel.ts`，因此在 Visual Studio 中打开一个新的终端窗口，输入以下命令并按回车。此命令将在`model`文件夹中添加一个`stockmodel.ts`文件。

```
ng generate class model/stockmodel
```

现在将代码清单 7-9 的代码复制到`stockmodel.ts`文件中。

```
export class Stockmodel
{
    public stockName: string = "";
    public date: string  = "";
    public Open: number = 0;
    public high: number = 0;
    public Low: number = 0;
    public Close: number = 0;
    public Volume: number = 0;
    public stockId:string = "";
    public BuyPrice:number = 0;
    public Qty: number = 0;
    public IsActive:boolean = false;
    public TotalInvested:number = 0;
    public CurrentValue:number = 0;
    public TotalGain:number = 0;
}
```

## Listing 7-9 stockmodel.ts

你可以看到，这个模型类的属性与你之前在 Web API 模型类中创建的一致。创建此文件的原因是为了确保当你向 Web API 发送请求时，在响应时能将数据接收到`Stockmodel`对象中。响应后，此模型还将帮助生成用于不同图表的数据绑定。

现在是时候为你的 Angular 应用添加一个服务了。在此应用中，你只有一个服务文件，它将与 Web API 通信，根据需求插入和获取记录。要创建服务文件，请在 Visual Studio 的终端窗口中输入以下命令。此命令将在`services`文件夹中创建一个`stock.service.ts`文件。

```
ng generate service services/stock
```

现在，将代码清单 7-10 的代码复制到`stock.service.ts`文件中。

```
import { Injectable } from '@angular/core';
import { HttpClient } from '@angular/common/http';
import { Stockmodel } from '../model/stockmodel';
import { Observable } from 'rxjs';
import { tick } from '@angular/core/testing';

@Injectable({
  providedIn: 'root'
})
export class StockService {
  constructor(private http: HttpClient) {
    console.log('Stock Service called');
  }

  GetStockByTicks(url:string, ticker: string, start: string, end: string, period: string): Observable {
    return this.http.get(url + "/" + ticker + "/" + start + "/" + end + "/" + period);
  }

  GetGainerLoserStockData(url:string, ticker: string, period: string): Observable {
    return this.http.get(url + "/" + ticker + "/" + period);
  }

  GetStocks(url:string): Observable {
    return this.http.get(url);
  }
}
```

## Listing 7-10 stock.service.ts

如果你想了解更多关于 `httpClient`、`Observable` 和 `providerIn` 的知识，请参考第 5 章，我在那里详细介绍了如何与 Angular 服务进行通信。

现在，你将逐一添加新组件，并将它们与 `stock.service.ts` 连接起来。这里你必须记住一点：一旦运行 Web API 应用程序，你将获得一个类似于 `(:5037)` 或其他端口号的端口，例如 `https://localhost:5037/`。无论你的 Web API 分配了什么端口号，都要在 `component.ts` 文件的 `url` 变量中使用相同的端口；否则，请求永远不会发送到 Web API。在后续所有组件中请遵循此做法。

现在是时候添加 `stock.component.ts` 了，你可以在其中定义市场雷达，用户可以根据所选日期搜索股票的日表现和月表现。在 Visual Studio 的终端窗口中输入以下命令：

```
ng generate component stock
```

此命令会将 `stock.component.ts` 文件添加到你的文件夹结构中。

现在将清单 7-11 的代码复制到 `stock.component.ts` 文件中。

```
import { Component, OnInit } from '@angular/core';
import { Stockmodel } from '../model/stockmodel';
import { StockService } from '../services/stock.service';
import { FormBuilder, FormGroup, Validators, FormControl,FormArray } from "@angular/forms";
import * as Highcharts from 'highcharts';

@Component({
  selector: 'app-stock',
  templateUrl: './stock.component.xhtml',
  styleUrls: ['./stock.component.css']
})
export class StockComponent implements OnInit {
  url: string = 'http://localhost:5037/api/GetStockData';
  addForm: FormGroup = new FormGroup({});
  start: any;
  end: any = "";
  stockDates: any;
  stockModel: Stockmodel[] = [];
  SelStockId: any;
  SelPeriodId: any;
  Stocks: any[] = [];

  constructor(private stockService: StockService, private formBuilder: FormBuilder) {
  }

  public options: any = {
    chart: {
      type: 'line',
    },
    title: {
      text: 'E- Portfolio'
    },
    credits: {
      enabled: false
    },
    xAxis: {
      categories: [],
    },
    yAxis: {
      title: {
        text: ''
      },
    },
    series: [],
  }

  ngOnInit() {
    this.StockDDL();
    this.addForm = this.formBuilder.group({
      Stock: ['', Validators.required],
      Period: ['', Validators.required],
      StartDate: ['', Validators.required],
      EndDate: ['', Validators.required],
    });
  }

  onSubmit() {
    this.SelStockId = this.addForm.get('Stock');
    this.start = this.addForm.get('StartDate');
    this.end = this.addForm.get('EndDate');
    this.SelPeriodId = this.addForm.get('Period');
```

# 清单 7-11

`stock.component.ts`

```typescript
this.stockService.GetStockByTicks(this.url, this.SelStockId.value, this.start.value, this.end.value, this.SelPeriodId.value)
.toPromise().then(data => {
    const stockData:any = [];
    const dates:any = [];
    if (data != null) {
        for (let i = 0; i < data.length; i++) {
            stockData.push(data[i].value);
            dates.push(data[i].date);
        }
    }
    // ... (图表配置代码)
}).catch(error => {
    console.log('Something went wrong.');
});
```

```typescript
StockDDL() {
    this.stockService.GetStocks("http://localhost:5037/api/getstock")
    .toPromise().then(data => {
        const stockLData:any = [];
        if(data!=null) {
            for(let i=0; i<data.length;i++) {
                stockLData.push({
                    StockName: data[i].stockName,
                    StockId: data[i].stockId
                });
            }
        }
        return this.Stocks = stockLData;
    });
}
```

在清单 7-11 中，你定义了三个方法。第一个是 `StockDDL()`，它负责从 `StockMaster` 表中获取数据并将其绑定到下拉列表中；这个方法被 `ngOnInit()` 方法调用。如你所知，`ngOnInit()` 方法在页面加载时自动运行，因此每当该页面首次加载时，它就会将活跃的股票信息绑定到下拉列表中。
接下来是 `onSubmit()` 方法。这个方法在用户点击“搜索”按钮时触发事件。该方法将所有字段参数发送到 `GetstockByTicks()` 服务方法。在响应时，它会根据数据从 Alpha Vantage API 服务收集信息，这些数据将使用 Highcharts 填充折线图。如果你想更详细地了解这个过程，请参考第 5 章。

现在将清单 7-12 的代码复制到 `stock.component.xhtml` 文件中。

# 清单 7-12

`stock.component.xhtml`

```html
选择股票*
<select formControlName="SelStockId">
    <option *ngFor="let stock of Stocks" [value]="stock.StockId">
        {{Stock.StockName}}
    </option>
</select>
周期*
<select formControlName="SelPeriodId">
    <option value="Daily">每日</option>
    <option value="Monthly">每月</option>
</select>
开始日期*
<input type="date" formControlName="start">
结束日期*
<input type="date" formControlName="end">
<button (click)="onSubmit()">搜索</button>
```

在清单 7-12 的代码中，一旦用户点击“搜索”按钮，你的图表将填充容器 `<div>`。

添加了股票和市场雷达功能后，你可以开始开发仪表盘功能。在 Visual Studio 的终端窗口中输入以下命令：

```bash
ng generate component dashboard
```

在 `dashboard.component.ts` 代码中，有三个部分。顶部部分，你可以获取所有已添加到 `StockMaster` 表中的股票表。之后是一个名为“仪表盘图表”的按钮。点击此按钮，你将看到仪表盘中的三个图表。

1. 盈亏图表：这是一个饼图，显示投资组合的盈亏情况。
2. 涨幅最大股票图表：这是一个折线图。它找出并展示你投资组合中盈利最高的股票及其表现。
3. 跌幅最大股票图表：这是一个折线图；它找出你投资组合中表现最差的股票并显示其表现。

现在将清单 7-13 的代码复制到 `dashboard.component.ts` 文件中。

# 清单 7-13

`dashboard.component.ts`

```typescript
import { Component, OnInit } from '@angular/core';
import { Stockmodel } from '../model/stockmodel';
import { StockService } from '../services/stock.service';
import { FormBuilder, FormGroup, Validators } from "@angular/forms";
import * as Highcharts from 'highcharts';

@Component({
    selector: 'app-dashboard',
    templateUrl: './dashboard.component.xhtml',
    styleUrls: ['./dashboard.component.css']
})
export class DashboardComponent implements OnInit {
    addForm: FormGroup = new FormGroup({});
    url: string = 'http://localhost:5037/api/GetStockData';
    Stocks: Stockmodel[] = [];
    PortfolioStocks: any;//用于持有包含盈亏的投资组合数据

    constructor(private stockService: StockService, private formBuilder: FormBuilder) {
    }

    ngOnInit() {
        // this.GetActiveStocks();
        this.GetDashboardPortfolioData();
    }

    GetDashboardPortfolioData() {
        this.stockService.GetStocks("http://localhost:5037/api/GetDashboardPortfolioData")
        .toPromise().then(data => {
            return this.PortfolioStocks = data;
        });
    }

    public profitLossChart: any = {
        chart: {
            type: 'pie',
        },
        title: {
            text: '盈亏图表'
        },
        credits: {
            enabled: false
        },
        series: [],
    }

    GetProfitLossChart() {
        let totalInvestment: number = 0;
        let totalGain: number = 0;
        for(let i=0; i < this.PortfolioStocks.length; i++) {
            totalInvestment += this.PortfolioStocks[i].investment;
            totalGain += this.PortfolioStocks[i].gain;
        }
        // ... (图表配置代码)
    }

    public topGainerChart: any = {
        chart: {
            type: 'line',
        },
        title: {
            text: '最大涨幅股'
        },
        credits: {
            enabled: false
        },
        xAxis: {
            categories: [],
        },
        yAxis: {
            title: {
                text: ''
            },
        },
        series: [],
    }

    GetTopGainerChart() {
        let length = this.PortfolioStocks.length;
        if (length > 0) {
            this.stockService.GetGainerLoserStockData('http://localhost:5037/api/GetGainerLoserStockData', this.PortfolioStocks[length - 1].stockId, "Monthly")
            .toPromise().then(data => {
                const stockData:any = [];
                const dates:any = [];
                if(data!=null) {
                    for(let i = 0; i < data.length; i++) {
                        stockData.push(data[i].value);
                        dates.push(data[i].date);
                    }
                }
                // ... (图表配置代码)
            }).catch(error => {
                console.log('出现错误。');
            });
        }
    }

    public topLoserChart: any = {
        chart: {
            type: 'line',
        },
        title: {
            text: '最大亏损股'
        },
        credits: {
            enabled: false
        },
        xAxis: {
            categories: [],
        },
        yAxis: {
            title: {
                text: ''
            },
        },
        series: [],
    }

    GetTopLoserChart() {
        let length = this.PortfolioStocks.length;
        if (length > 0) {
            this.stockService.GetGainerLoserStockData('http://localhost:5037/api/GetGainerLoserStockData', this.PortfolioStocks[0].stockId, "Monthly")
            .toPromise().then(data => {
                const stockData:any = [];
                const dates:any = [];
                if(data!=null) {
                    for(var i=0; i < data.length; i++) {
                        stockData.push(data[i].value);
                        dates.push(data[i].date);
                    }
                }
                // ... (图表配置代码)
            }).catch(error => {
                console.log('出现错误。');
            });
        }
    }
}
```

## 方法说明

在清单 7-13 中有五个方法，我们来逐一探讨。

1. `GetDashboardPortfolioData()`：该方法将数据填充到网格中。从服务获取响应后，将数据存储到`this.portfolioStocks`变量中。该变量是`stockmodel[]`数组类型的变量。
2. `ngOnInit()`：在此处调用`GetDashboardPortfolioData()`方法。其理念是页面加载后，将显示一个网格。
3. `GetTopGainerChart()`：该方法向`GetGainerLoserStockData()`服务方法发送请求，并在返回时为折线图生成数据系列。
4. `GetTopLoserChart()`：该方法向`GetGainerLoserStockData()`服务方法发送请求。在响应时，为投资组合中表现最差的股票生成折线图的数据系列。
5. `GetProfitLossChart()`：该方法为饼图绑定数据系列。仪表板按钮点击后，该图表会显示在仪表板上。它内部会调用`GetTopGainerChart()`和`GetTopLoserChart()`方法。

## 代码示例

现在将清单 7-14 的代码复制到`dashboard.component.xhtml`中。

```html
<table class="table table-hover">
  <thead>
    <tr>
      <th scope="col">股票编号</th>
      <th scope="col">股票名称</th>
      <th scope="col">买入价格</th>
      <th scope="col">数量</th>
      <th scope="col">总投资额</th>
      <th scope="col">当前价值</th>
      <th scope="col">总收益</th>
    </tr>
  </thead>
  <tbody>
    <tr *ngFor="let stock of PortfolioStocks">
      <td>{{stock.stockId}}</td>
      <td>{{stock.stockName}}</td>
      <td>{{stock.buyPrice}}</td>
      <td>{{stock.qty}}</td>
      <td>{{stock.totalInvested}}</td>
      <td>{{stock.currentValue}}</td>
      <td>{{stock.totalGain}}</td>
    </tr>
  </tbody>
</table>
```

清单 7-14 `dashboard.component.xhtml`

您的应用程序已准备就绪。首先运行 Web API 应用程序，然后回到 Angular 应用程序，在 Visual Studio 的终端窗口中输入`ng serve`并按下 Enter 键。您将看到如图 7-15 所示的输出。

![](img/488279_2_En_7_Fig15_HTML.jpg)

我的应用网站截图。该截图包含一个仪表盘和一行显示的市场雷达。

**图 7-15**
带菜单的主页

点击 `Market` `Radar` 菜单，你将看到如图 7-16 所示的输出。

![](img/488279_2_En_7_Fig16_HTML.jpg)

我的应用网站截图。该截图包含一个仪表盘和一行显示的市场雷达。下方是一个电子投资组合的折线图，绘制了数值与日期的关系。该折线先下降后上升。

**图 7-16**
选定股票的市场雷达

现在让我们看看仪表盘。面板上有一个表格网格、一个饼图以及两个折线图（图 7-17）。

![](img/488279_2_En_7_Fig17_HTML.jpg)

我的应用网站截图。截图包含一个表格、一个饼图和两个折线图。表格列标题包括：股票 ID、股票名称、买入价、数量、总投资额、当前价值以及总收益。表格包含 4 行数据。饼图显示了总投资额和当前价值。微软（Microsoft）和印孚瑟斯（Infosys）的涨幅最大和跌幅最大图表呈现了波动趋势。

**图 7-17**
仪表盘屏幕

你已经看到了如何使用 Angular 和 Highcharts 配合 Web API，轻松地开发一个完整的应用程序并构建交互式仪表盘。

## 总结

在本章中，你使用 Web API、Angular 和 Highcharts 开发了一个电子投资组合学习应用程序。你还学习了如何创建路由和表单模块，以便你的控件能够与组件通信，从而高效地为用户提供服务。你还学习了如何使用 NuGet 包中的 Alpha Vantage 金融 API，以便获取历史股票数据。通过使用 Angular 和 Highcharts，你可以更快速、更交互式地开发图表。

在每一章中，你都逐步了解了如何轻松地使用 Angular 和 Highcharts 构建仪表盘。希望你喜欢和我一起的这段旅程。感谢你的阅读和支持。

祝你编程愉快！

# 索引

## A

- ABC 软件销售
- `ActionResult`
- `AddStock()` 方法
- 飞行员
- 对齐
- Angular
  - 配置
  - 描述
  - 函数
  - JavaScript
  - 主要特性
  - 主要改进
  - 现代框架
  - Node.js 设置
  - 网络应用
- Angular CLI
  - 应用创建
  - 环境开发
  - 全局安装
  - `myFirstAngularHighChart`
  - 样式表
  - Visual Studio 代码
- Angular-Highcharts UI 应用程序
- Angular IDE
- AngularJS
- Angular 服务
- API 控制器
  - 添加
  - 空
  - 新建
- `AppComponent`
- `app.component.css`
- `app.component.xhtml` 文件
- 应用程序编程接口 (API)
- `app.module.ts` 文件
- 面积图
  - 面积样条图
    - `component.ts`
    - 负值
    - 简单
  - Highcharts 图表类型
- `AreaSeriesData`
- 面积样条图
  - 面积图和样条图组合
  - `plotBands`
- 异步编程
- 属性路由

## B

- 后端服务
- 柱状图
- 钟形曲线图
- Bluefish
- 气泡图
  - `bubble-chart.component.ts` 文件
  - 依赖项
  - `plotOptions`
  - 人口数量
  - 关系

## C

- 笛卡尔坐标
- 图表区域，图像
  - 添加
  - 事件方法
  - `image-chart.component.ts` 文件
  - `ng serve`
  - 渲染方法
- 图表边距
- `chartOptions`
- `CheckBoxClick` 事件
  - `checkbox-click-event.component.ts` 文件
- 点击事件
- 代码编辑器
- 柱形金字塔图
  - 代码
  - 柱形图
  - `component.ts`
  - `plotOptions`
  - 所需依赖项
  - 简单
  - 堆叠
- 命令行界面 (CLI)
- 商业许可证
- `Configure()` 方法
- `ConfigureService()` 方法
- 内容分发网络 (CDN)
- `ControllerBase`
- 坐标点
- `CorsOpenPolicy`
- 跨域资源共享
- 曲线图
- 自定义提示框
- 圆柱图

## D

- `dashboard.component.ts` 代码
- 数据库创建
- 数据库程序
- 依赖关系轮盘图
  - `data` 属性
  - `dependency-wheel-chart.ts`
  - 员工
  - 用途
- 偏差图
- 表盘图
- 指令标签
- 环形图
  - `component.ts`
  - JavaScript 框架
  - 饼图
- 钻取依赖项
- 钻取图
  - `component.ts`
  - 创建系列
  - Highcharts
  - 饼图特性
  - 所需依赖项
  - 设置唯一名称、系列
- 钻取事件
  - `drill-down-event.component.xhtml` 文件
  - `drill-down-event.component.ts`

## E

- 实体框架
- 实体框架核心
- 电子投资组合学习应用
- 误差条形图
  - 依赖项
  - `error-bar-chart.ts`
  - 订单/完成情况
  - 输出
  - 用途
- 事件
  - 点击
  - 钻取

# 术语表

## F

- `Flash`：基于动画的图形图表
- `Funnel 3D chart`：漏斗 3D 图表
- `app.components.ts file`：`app.components.ts`文件
- `creation`：创建
- `dependencies`：依赖
- `ng serve`：`ng serve`命令
- `output`：输出
- `plotOptions`：`plotOptions`选项
- `uses`：使用

## G

- `Gantt chart`：甘特图
  - `demo`：演示
  - `dependencies`：依赖
  - `gantt-chart.component.xhtml`：`gantt-chart.component.xhtml`文件
  - `gantt-chart.component.ts file`：`gantt-chart.component.ts`文件
  - `properties`：属性
  - `uses`：使用
- `Gauge charts`：仪表图
  - `aircraft pilots`：飞机飞行员
  - `angular`：`Angular`
  - `component.ts`：`component.ts`
  - `dial chart`：表盘图
  - `highcharts`：`Highcharts`
  - `pane section`：`pane`部分
  - `speedometer chart`：速度表图
  - `y-axis`：`y`轴
- `GaugeSeriesData class`：`GaugeSeriesData`类
- `Geographical area`：地理区域
- `GetActiveStock()` method：`GetActiveStock()`方法
- `getApiResponse(url)` method：`getApiResponse(url)`方法
- `GetDashboardPortfolioData()` method：`GetDashboardPortfolioData()`方法
- `GetGainerLoserStockData()` service method：`GetGainerLoserStockData()`服务方法
- `GetProfitLossChart()` method：`GetProfitLossChart()`方法
- `GetstockByTicks()` service method：`GetstockByTicks()`服务方法
- `GetStockClosingPrice()` method：`GetStockClosingPrice()`方法
- `GetStockData()` method：`GetStockData()`方法
- `GetStock()` method：`GetStock()`方法
- `GetStudents()` method：`GetStudents()`方法
- `GetTopGainerChart()` method：`GetTopGainerChart()`方法
- `GetTopLoserChart()` method：`GetTopLoserChart()`方法
- `Get(url)` method：`Get(url)`方法
- `Graph`：图
  - `coordinate point`：坐标点
  - `definition`：定义
  - `essential parts`：基本部分
  - `origin point value`：原点值
  - `x-axis`：`x`轴
  - `y-axis`：`y`轴

## H

- `Heat map series charts`：热力图系列图表
  - `angular`：`Angular`
  - `component.ts`：`component.ts`
  - `data`：数据
  - `jQuery`：`jQuery`
  - `matrix`：矩阵
  - `right-hand side legend`：右侧图例
- `Highcharts`：`Highcharts`
  - `alignment`：对齐
  - `bar charts`：柱状图
  - `benefits`：优势
  - `chart margins`：图表边距
  - `combinations`：组合
    - `app.component.xhtml`：`app.component.xhtml`文件
    - `bar/spline`：柱状图/样条图
    - `column/spline chart`：柱状图/样条图
    - `combination-chart.component.ts file`：`combination-chart.component.ts`文件
    - `mobile operating systems`：移动操作系统
    - `multi-chart.component.ts file`：`multi-chart.component.ts`文件
    - `mutual fund performance vs. benchmark index`：共同基金表现对比基准指数
    - `type property`：`type`属性
  - `configuring and installation`：配置与安装
  - `creating chart`：创建图表
  - `credit properties`：`credit`属性
  - `exporting`：导出
  - `history`：历史
  - `interactive dashboard development`：交互式仪表板开发
  - `layout`：布局
  - `legends`：图例
  - `licenses`：许可证
  - `line charts`：折线图
  - `maps`：地图
  - `plot lines`：`plotLines`
  - `printing`：打印
  - `scatter plots`：散点图
  - `styles`：样式
  - `SVG`：`SVG`
  - `themes`：主题
  - `types`：类型
  - `zoom option`：缩放选项
- `Highcharts angular wrapper`：`Highcharts Angular`包装器
  - `app.component.xhtml file`：`app.component.xhtml`文件
  - `app.component.ts`：`app.component.ts`
  - `app.module.ts`：`app.module.ts`
  - `@Component decorator`：`@Component`装饰器
  - `component.xhtml`：`component.xhtml`
  - `directive tag`：指令标签
  - `feature visualization`：功能可视化
  - `installation command`：安装命令
  - `metadata properties`：元数据属性
  - `ng serve command`：`ng serve`命令
  - `package.json file`：`package.json`文件
  - `VS code`：`VS Code`
- `Highcharts wrapper`：`Highcharts`包装器
  - `gauge chart`：仪表图
  - `NuGet`：`NuGet`
  - `steps`：步骤
- `Histogram charts`：直方图
  - `bar chart`：柱状图
  - `chart type as column`：图表类型为`column`
  - `component.ts`：`component.ts`
  - `plotOptions`：`plotOptions`
  - `statistical analysis`：统计分析

## I, J, K

- `IECE Digital Organization Chart`：IECE 数字组织结构图
- `Injectable decorator`：`@Injectable`装饰器
- `IntelliSense`：`IntelliSense`
- `IOC pattern`：IOC 模式

## L

- `launchSettings.json`：`launchSettings.json`
- `legend-click.component.ts file`：`legend-click.component.ts`文件
- `legendItemClick event`：`legendItemClick`事件
- `Legends`：图例
- `line-chart.component.ts file`：`line-chart.component.ts`文件
- `Line charts`：折线图
  - `basic multiple`：基本多重
  - `component.ts`：`component.ts`
  - `curve chart`：曲线图
  - `dash style series`：虚线样式系列
  - `line graph`：线图
  - `line plot`：线图
- `Line graph`：线图
- `Line plot`：线图
- `LineSeriesData class`：`LineSeriesData`类
- `Load events`：加载事件
- `Lollipop charts`：棒棒糖图
  - `data array`：数据数组
  - `dependencies`：依赖
  - `inverted property`：`inverted`属性
  - `lolipop-chart.component.ts`：`lolipop-chart.component.ts`
  - `output`：输出
  - `uses`：使用

## M

- `Map charts`：地图图表
- `Markers`：标记点
- `Market radar`：市场雷达
- `Microsoft.AspNet.WebApi.Cors`：`Microsoft.AspNet.WebApi.Cors`
- `Microsoft Visual Studio IDE`：Microsoft Visual Studio IDE
- `Mouse-over events`：鼠标悬停事件

## N

- `NASDAQ website`：纳斯达克网站
- `ngOnInit() code`：`ngOnInit()`代码
- `ngOnInit() function`：`ngOnInit()`函数
- `ngOnInit() method`：`ngOnInit()`方法
- `ng serve code`：`ng serve`代码
- `Node.js`：`Node.js`
- `Non-commercial license`：非商业许可证

## O

- `Object-oriented programming`：面向对象编程
- `Object-relational mapping (ORM)`：对象关系映射（ORM）
- `onSubmit() method`：`onSubmit()`方法
- `Organization charts`：组织结构图
  - `array property`：数组属性
  - `datalabels`：`dataLabels`
  - `definition`：定义
  - `dependencies`：依赖
  - `label`：标签
  - `levels`：层级
  - `nodes`：节点
  - `organization-chart.component.ts file`：`organization-chart.component.ts`文件
  - `output`：输出

## P, Q

- `Pareto chart`：帕累托图
  - `columns`：列
  - `cumulative frequency`：累积频率
  - `dependencies`：依赖
  - `hair loss reasons, men`：男性脱发原因
  - `output`：输出
  - `pareto-chart.component.ts file`：`pareto-chart.component.ts`文件
  - `y-axis`：`y`轴
- `Pie 3D chart`：3D 饼图
  - `alpha property`：`alpha`属性
  - `app.component.ts`：`app.component.ts`
  - `demo`：演示
  - `dependencies`：依赖
  - `options3d/plotOptions`：`options3d/plotOptions`
  - `output`：输出
  - `pie3d-chart.component.ts file`：`pie3d-chart.component.ts`文件
  - `plotOptions.pie.innersize: number`：`plotOptions.pie.innersize: number`
- `Pie charts`：饼图
  - `benefit`：优点
  - `Boolean property`：布尔属性
  - `business`：业务
  - `component.xhtml`：`component.xhtml`
  - `component.ts`：`component.ts`
  - `dataLables property`：`dataLabels`属性
  - `donut chart`：甜甜圈图
  - `donut feature`：甜甜圈特性
  - `drilldown feature`：向下钻取特性
  - `legends`：图例
  - `plotOptions`：`plotOptions`
  - `slicedOffset property`：`slicedOffset`属性
  - `simple`：简单
  - `slicedOffset property`：`slicedOffset`属性
  - `sliced property`：`sliced`属性
- `PieSeriesData`：`PieSeriesData`
- `Plot lines`：`plotLines`
- `Profit/loss chart`：盈亏图
- `Pyramid 3D chart`：3D 金字塔图
- `Pyramid charts`：金字塔图

## R

- `Radar chart`：雷达图
  - `creation`：创建
  - `demo`：演示
  - `dependencies`：依赖
  - `mobile features`：移动特性
  - `radar-chart.component.ts file`：`radar-chart.component.ts`文件
  - `uses`：使用
- `renderTo`：`renderTo`
- `Representational states transfer (REST)`：表述性状态转移（REST）
- `Resources`：资源
- `Routing`：路由

## S

- `scaffold-dbcontext`：`scaffold-dbcontext`
- `Scalable Vector Graphics (SVG)`：可缩放矢量图形（SVG）
- `Scatter charts`：散点图
  - `Cartesian coordinates`：笛卡尔坐标
  - `ExtendedZoom interface`：`ExtendedZoom`接口
  - `Highcharts`：`Highcharts`
  - `plotOptions section`：`plotOptions`部分
  - `scatter plot`：散点图
  - `code chart type`：图表类型代码
- `Scattergram`：散点图
- `Scatter graph`：散点图
- `Scatter plots`：散点图
- `Search engine optimization (SEO)`：搜索引擎优化（SEO）
- `Series collection`：系列集合
- `SeriesData Classes`：`SeriesData`类
- `Services`：服务
- `Softwares/Browser`：软件/浏览器
- `Solution Explorer`：解决方案资源管理器
  - `appSettings.json`：`appSettings.json`
  - `controller`：控制器
  - `dependencies`：依赖
  - `Program.cs`：`Program.cs`
  - `properties`：属性
  - `Startup.cs`：`Startup.cs`
- `Speedometer chart`：速度表图
- `Spline chart`：样条图
- `Stacked bar-chart.component.ts`：`stacked-bar-chart.component.ts`
- `Stacked bar charts`：堆叠柱状图
  - `add labels`：添加标签
  - `code`：代码
  - `with columns`：带列
  - `component.ts`：`component.ts`
  - `plotOptions subproperty`：`plotOptions`子属性
- `Stacked column pyramid chart`：堆叠柱状金字塔图
- `Stateless`：无状态
- `stock.component.xhtml file`：`stock.component.xhtml`文件
- `stock.component.ts file`：`stock.component.ts`文件
- `StockController.cs file`：`StockController.cs`文件
- `StockDbContext`：`StockDbContext`
- `StockMaster table`：`StockMaster`表
- `StockModel class`：`StockModel`类
- `stockmodel.ts file`：`stockmodel.ts`文件
- `stock.service.ts file`：`stock.service.ts`文件
- `StudentController.cs file`：`StudentController.cs`文件
- `Student controller method`：学生控制器方法
- `StudentDbContext.cs`：`StudentDbContext.cs`
- `StudentMarks`：`StudentMarks`
- `student-marks.component.ts file`：`student-marks.component.ts`文件
- `StudentMarks.cs`：`StudentMarks.cs`
- `studentService Get() method`：`studentService.Get()`方法
- `Studentservice.service.ts class`：`StudentService.service.ts`类
- `Sunburst chart`：旭日图
  - `allowTraversingTree`：`allowTraversingTree`
  - `true`：`true`
  - `data array`：数据数组
  - `data structures`：数据结构
  - `dependencies`：依赖
  - `layers`：层
  - `output`：输出
  - `sunburst-chart.component.ts`：`sunburst-chart.component.ts`
- `SVG-based line chart presentation`：基于 SVG 的折线图呈现

## T, U

- `3D chart`：3D 图表
  - `app-chart3d.component.ts`：`app-chart3d.component.ts`
  - `column chart`：柱状图
  - `dependencies`：依赖
  - `implementation`：实现
  - `properties`：属性
- `Timeline chart`：时间线图
  - `demo`：演示
  - `dependencies`：依赖
  - `events`：事件
  - `properties`：属性
  - `timelineSeries-Chart.component.ts`：`timelineSeries-Chart.component.ts`
- `Top gainer stock chart`：涨幅最大股票图
- `Top loser stock chart`：跌幅最大股票图
- `TypeScript`：`TypeScript`

## V

- `ValuesController.cs file`：`ValuesController.cs`文件
- `Visual Studio code`：Visual Studio Code

## W, X, Y

- `Web API`：Web API
  - `application`：应用程序
  - `configure`：配置
  - `create`：创建
  - `framework`：框架
  - `verbs`：动词
  - `Visual Studio`：Visual Studio
- `WebStorm`：`WebStorm`
- `World Wide Consortium (W3C)`：万维网联盟（W3C）

## Z

- `zoomType`：`zoomType`