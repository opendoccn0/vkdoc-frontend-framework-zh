# 4. 不同的图表类型

Sourabh Mishra^(a*)
^a IECE Digital，班加罗尔，印度

在本章中，你将学习如何使用 Highcharts 开发不同的图表类型。本章将详细介绍不同类型的图表，以及如何使用 Angular 将它们应用到你的 Web 应用中。

你将在本章中探索以下图表：

-   饼图
-   环形图
-   下钻图
-   折线图
-   面积图
-   散点图
-   直方图
-   热力图系列图
-   堆叠柱状图
-   柱状金字塔图
-   仪表图

## 饼图

在饼图中，饼图的每一块描述了其所占数据的大小。饼图主要用于商业、建筑、媒体和市场研究。对于商业而言，饼图可能有助于根据每个产品展示商业的成功或失败。你还可以通过饼图来分析一个人的饮食结构。饼图的一个好处是，不需要轴线来误导数据；只需要带有类别标签的数据即可。

让我们开始使用 Angular 和 Highcharts 创建一个简单的饼图。在前面的章节中，你创建了基本的 Angular 配置和应用程序。在本章中，你只会在组件级别进行开发，因此大部分工作将在 `app.component.ts` 中完成。要创建此组件，你可以参考第 3 章。

在本示例中，你将创建一个饼图，用于描述全球开发者使用的各种编程语言。请参见清单 4-1 和 4-2。

```
清单 4-2
piechart.component.xhtml
```

```
import { Component, OnInit } from '@angular/core';
import * as Highcharts from "highcharts";
@Component({
selector: 'app-piechart',
templateUrl: './piechart.component.xhtml',
styleUrls: ['./piechart.component.css']
})
export class PiechartComponent  {
title = 'myHighChartsApp';
highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'pie'
},
title: {
text: '全球开发者使用的编程语言'
},
plotOptions: {
pie: {
allowPointSelect: true,
cursor: 'pointer',
dataLabels: {
enabled: true,
format: '{point.name}: {point.percentage:.1f} %'
}
}
},
tooltip: {
pointFormat: '{series.name}: {point.percentage:.1f}%'
},
series: [{
type: "pie",
name: '使用量',
colorByPoint: true,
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
清单 4-1
piechart.component.ts
```

在本章中，对于所有示例，`piechart.component.xhtml` 的代码都是相同的（清单 4-2）；你只需要更改 `piechart.component.ts`（清单 4-1）中的代码。

要运行此示例，请输入 `ng serve` 并按 Enter。你将得到图 4-1 所示的输出。

![](img/488279_2_En_4_Fig1_HTML.jpg)

一个显示全球开发者使用编程语言百分比的饼图。C# 占 55%，VB 占 25%，J# 占 10%，VC++ 占 10%。

**图 4-1** 简单饼图

现在让我们理解 `piechart.component.ts` 文件中的代码。在上一章中，我讨论了 Angular 的基础知识。这里我将讨论 Highcharts 代码。在 `piechart.component.ts` 代码中，你将 `type` 属性设置为 `pie`，从而创建了一个饼图。

现在让我们来看 `plotOptions`。它是每个系列类型配置的包装器对象：

```
plotOptions: {
pie: {
allowPointSelect: true,
cursor: 'pointer',
dataLabels: {
enabled: true,
format: '{point.name}: {point.percentage:.1f} %'
}
}
}
```

接下来，`allowPointSelect` 是一个布尔类型属性。这里设置为 `true`，以便用户可以点击图表来选择或取消选择图表中的特定系列。例如，在此图表中，如果用户点击 C# 或 VB，该特定切块会根据点击被选中或取消选中。如果设置为 `false`，此功能将不起作用。对于 `cursor`，每当鼠标指针悬停在一个系列上时，如果设置为 `cursor: 'pointer'`，就会出现一个**手型**鼠标指针。

你可以在每个系列中看到数据标签。这里你必须将 `dataLabels` 设置为 `true`，以便可以将数据的格式设置到标签中。图 4-2 显示了数据标签；在此示例中，红色矩形定义了数据标签。

![](img/488279_2_En_4_Fig2_HTML.jpg)

来自 My High Charts App 网页（Chrome 窗口）的一个饼图，显示了全球开发者使用的编程语言百分比。C# 占 55%，VB 占 25%，J# 占 10%，VC++ 占 10%。这些值用带边框的矩形突出显示。

**图 4-2** 饼图中的 `dataLabels` 属性

如果你想在此特定饼图中设置图例，请添加 `showInLegend: true`。你可以在 `allowPointSelect` 属性之后设置此属性。代码如下，图表如图 4-3 所示：

![](img/488279_2_En_4_Fig3_HTML.jpg)

一个显示全球开发者使用编程语言百分比的饼图。C# 占 55%，VB 占 25%，J# 占 10%，VC++ 占 10%。

**图 4-3** 带图例的饼图

```
pie: {
allowPointSelect: true,
showInLegend: true,
cursor: 'pointer',
dataLabels: {
enabled: true,
format: '{point.name}: {point.percentage:.1f} %'
}
}
```

`slicedOffset` 属性用于设置希望将饼图的特定部分从图表中移出的距离。默认情况下，该值设置为 10，但你可以增加它。

接下来，`sliced` 是一个布尔属性。如果设置为 `true`，则根据应用此属性的系列，它会将该部分从饼图中切出（加上你设置的任何偏移量）那么远的距离。参考以下代码：

```
pie: {
allowPointSelect: true,
showInLegend: true,
slicedOffset:50,
cursor: 'pointer',
dataLabels: {
enabled: true,
format: '{point.name}: {point.percentage:.1f} %'
}
}
series: {
type: "pie",
name: '使用量',
data: [{
name: 'C#',
y: 55,
sliced: true,
selected: true
}
```

运行此代码可显示图 4-4 所示的图表。

![

一个显示全球开发者使用编程语言百分比的饼图。C# 占 55%，VB 占 25%，J# 占 10%，VC++ 占 10%。

**图 4-4** 应用了 `sliced` 和 `slicedOffset` 属性的饼图

## 环形图

环形图是饼图的另一种类型。当你需要展示更详细的信息时，它非常有用。此图表中心的孔使其看起来像一个环形。



下一个示例展示了环形图如何帮助呈现细节。在此示例中，你将获知开发者使用的不同 JavaScript 框架的详细信息。此演示仅为示例，并非真实数据。我希望向你展示如何开发环形图，让你的工作更轻松。清单 4-3 展示了相关代码。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
selector: 'app-donutchart',
templateUrl: './donutchart.component.xhtml',
styleUrls: ['./donutchart.component.css']
})
export class DonutchartComponent {
highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
renderTo: 'container',
type: 'pie'
},
title: {
text: '全球开发者使用的 JavaScript 框架'
},
plotOptions: {
pie: {
innerSize: '60%'
}
},
series:
[
{
type:'pie',
name: '使用人数',
data: [
['AngularJs', 10.2],
['Angular', 20.7],
['JQuery', 10],
['Vue', 3.1],
['ReactJs', 5.4]
]
}
]
}
}
```

如清单 4-3 所示，有一个属性是 `innerSize:60%`；这个属性在饼图中挖了一个洞，从而形成了环形图设计。你可以根据需求增大或减小这个值（图 4-5）。

![](img/488279_2_En_4_Fig5_HTML.jpg)

全球开发者使用的 JavaScript 框架的饼图。Angular 使用最多，其次是 jQuery、AngularJS、React.js，Vue 使用最少。

**图 4-5** 带环形功能的饼图

```typescript
plotOptions: {
pie: {
innerSize: '60%'
}
}
```

## 钻取图

钻取图提供了图表的深入详细视图。Highcharts 为饼图提供了钻取效果，以便你获取图表中的更多详细信息。要在图表中添加钻取效果，你必须在代码中添加一些依赖项。

### 所需依赖

**jQuery：**

**Angular：**

```typescript
import More from 'highcharts/highcharts-more';
More(Highcharts);
import Drilldown from 'highcharts/modules/drilldown';
Drilldown(Highcharts);
```

### 为系列设置唯一名称

钻取图主要是为显示图表的详细信息而设计的。假设在一个系列中，你有四种类型的信息，并且希望在每次点击时查看该特定类型的详细信息，那么你需要使用唯一的名称。这些唯一名称用于与钻取事件连接。清单 4-4 展示了创建钻取系列的语法，清单 4-5 展示了如何在列表中应用相同的唯一名称并获取图表的详细信息。

```typescript
drilldown: {
series: [{
type:'pie'
name: '钻取系列的名称',
id: '唯一名称',
data: [
['详细信息 1', 值 1],
['详细信息 2', 值 2],
['详细信息 3', 值 3],
['详细信息 4', 值 4],
['详细信息 5', 值 5]
]
}]
```

```typescript
series: [{
type:'pie'
name: '系列名称',
data: [
{
name: '系列名称',
y: 62.12,
drilldown: '唯一名称'
},
['数据 1', 值 1],
['数据 2', 值 2],
['数据 3', 值 3]
]
}],
```

在接下来的示例中，你将绘制一个钻取图，该图提供 JavaScript 框架版本的深入详细信息。如果你点击一个框架，比如 Angular，它会带你进入该特定系列的下一层。将清单 4-6 中的完整代码复制并粘贴到 `drilldownchart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
import More from 'highcharts/highcharts-more';
More(Highcharts);
import Drilldown from 'highcharts/modules/drilldown';
Drilldown(Highcharts);
@Component({
selector: 'app-drilldownchart',
templateUrl: './drilldownchart.component.xhtml',
styleUrls: ['./drilldownchart.component.css']
})
export class DrilldownchartComponent {
title = 'myHighChartsApp';
highcharts = Highcharts;
chartOptions: Highcharts.Options  = {
chart: {
type: 'pie',
},
title: {
text: '带钻取功能的饼图'
},
plotOptions: {
pie: {
innerSize: 100,
}
},
tooltip: {
headerFormat:'{series.name}',
pointFormat:'{point.name}: {point.y:.2f}% of total'
},
series: [{
type:'pie',
name: 'JavaScript 框架',
data: [
{
name: 'Angular',
y: 62.12,
drilldown: 'angular-versions'
},
['VueJs', 9.35],
['ReactJs', 15.89],
['Jquery', 12.64]
]
}],
drilldown: {
series: [{
type:'pie',
name: 'Angular 版本',
id: 'angular-versions',
data: [
['Angular Js', 17.07],
['Angular 2', 15],
['Angular 5', 16],
['Angular 8', 20.58],
['Angular 10', 27.35],
['Angular 14', 47.35]
]
}]
}
}
}
```

清单 4-6 仅为第一个系列数组（仅限 Angular）提供了钻取功能；其余框架（如 React）未获得钻取功能。如果要提供钻取效果，则必须将系列设置为 `drilldown: '钻取的唯一名称'`。这个唯一名称是必需的，因为当你进入该钻取的详细信息时，唯一属性名称应与系列数组的钻取名称匹配。你可以将此钻取功能添加到其他系列数组中。所以始终记住，唯一名称应该不同。

```typescript
series: [{
type:'pie',
name: 'JavaScript 框架',
data: [
{
name: 'Angular',
y: 62.12,
drilldown: 'angular-versions'
},
['VueJs', 9.35],
['ReactJs', 15.89],
['Jquery', 12.64]
]
}],
```

每当运行此代码时，它会首先显示如图 4-6 所示。现在让我们进入代码的下一层级：

![](img/488279_2_En_4_Fig6_HTML.jpg)

带钻取功能的饼图。Angular 占据图表的大部分，其次是 React.js，然后是 jQuery，最后是 Vue.js。

**图 4-6** 带饼图钻取功能

```typescript
drilldown: {
series: [{
type:'pie',
name: 'Angular 版本',
id: 'angular-versions',
data: [
['Angular Js', 17.07],
['Angular 2', 15],
['Angular 5', 16],
['Angular 8', 20.58],
['Angular 10', 27.35],
['Angular 14', 47.35]
]
}]
}
```

在这段代码中，钻取 id（`'angular-versions'`）与你系列的钻取属性值相匹配；两个 id 都与 Angular 版本相同。这样 Highcharts 就能在其需要调用的功能中进行交互。在此示例中，一旦你点击 Angular 部分，你将得到图 4-7。

![](img/488279_2_En_4_Fig7_HTML.jpg)

带钻取功能的饼图展示了 Angular 的 JavaScript 框架。Angular 14 占据最大份额，其次是 Angular 10、Angular 8、Angular 5、Angular JS，最后是 Angular 2。

**图 4-7** 点击系列后饼图显示钻取详细效果

在图 4-7 中，有一个自动生成的按钮，标签为 `<返回 JavaScript 框架>`。点击此按钮将带你返回图 4-6。这就是如何在饼图中实现钻取效果的方式。希望你喜欢这种与 Highcharts 和饼图结合的钻取功能。

## 折线图

折线图也称为线图、折线图或曲线图。它是一种以一系列数据点（称为标记）来显示信息的图表类型。这些标记通过直线连接。让我们创建一个简单的折线图。参见清单 4-7。



## Highcharts 图表示例

### 基本折线图

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from "highcharts";
@Component({
  selector: 'app-line-chart',
  templateUrl: './line-chart.component.xhtml',
  styleUrls: ['./line-chart.component.css']
})
export class LineChartComponent {
  title = 'myHighChartsApp';
  highcharts = Highcharts;
  chartOptions: Highcharts.Options = {
    chart: {
      type: 'line'
    },
    title: {
      text: 'Industry Growth by Sector, 2017-2022'
    },
    xAxis: {
      categories: ["2017", "2018", "2019", "2020", "2021", "2022"]
    },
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
    series: [{
      type: 'line',
      name: 'IT',
      data: [400, 489, 354, 180, 785, 293]
    }, {
      type: 'line',
      name: 'Cement',
      data: [180, 100, 50, 89, 105, 206]
    }, {
      type: 'line',
      name: 'Pharmacy',
      data: [350, 400, 250, 400, 550, 480]
    }, {
      type: 'line',
      name: 'Agriculture',
      data: [190, 210, 250, 280, 310, 500]
    }],
  }
}
```
*清单 4-7：`Linechart.component.ts`*

这是基本的折线图代码，用于创建显示多个行业增长趋势的图表。在 Highcharts 中，默认的图表 `type` 被设置为 `line`。如果你不指定图表类型，它会自动为你绘制折线图，参见图 4-8。

![图 4-8](img/488279_2_En_4_Fig8_HTML.jpg)

*图 4-8：基本多折线图*

该图展示了 Chrome 浏览器中 High Charts Angular 应用网页的折线图，绘制了 2017 年至 2022 年各行业部门的收入增长情况（单位：百万）。折线分别代表 IT、水泥、制药和农业。

### 面积图

面积图用于表示随时间发生的变化，常用于展示定量数据。在开发时，Highcharts 的图表 `type` 设置为 `area`。在这种图表中，x 轴部分会以颜色填充。接下来创建第一个面积图。将清单 4-8 的代码复制到 `areachart.component.ts` 文件中。

```typescript
import { Component } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
  selector: 'app-areachart',
  templateUrl: './areachart.component.xhtml',
  styleUrls: ['./areachart.component.css']
})
export class AreachartComponent {
  title = 'myHighChartsApp';
  Highcharts: typeof Highcharts = Highcharts;
  chartOptions: Highcharts.Options = {
    chart: {
      type: 'area'
    },
    title: {
      text: 'Average scored by students in Computer Science'
    },
    xAxis: {
      categories: ['Quarterly', 'Six Monthly', 'Final Year'],
    },
    yAxis: {
      title: {
        text: 'Average Scores'
      }
    },
    legend: {
      layout: 'vertical',
      align: 'right',
      verticalAlign: 'middle'
    },
    series: [{
      type: 'area',
      name: 'Science Score',
      data: [45, 75, 80]
    }],
  }
}
```
*清单 4-8：`areachart.component.ts`*

这是一个简单的面积图示例，帮助你理解如何使用 Highcharts 开发面积图。运行此代码后，你将得到如图 4-9 所示的输出。

![图 4-9](img/488279_2_En_4_Fig9_HTML.jpg)

*图 4-9：基本面积图*

该图展示了计算机科学专业学生的平均成绩，绘制了季度、半年度和期末的平均分数。其中，半年度科学成绩为 75 分。

清单 4-9 演示了如何开发包含负值的面积图。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
  selector: 'app-areachart',
  templateUrl: './areachart.component.xhtml',
  styleUrls: ['./areachart.component.css']
})
export class AreachartComponent {
  title = 'myHighChartsApp';
  Highcharts: typeof Highcharts = Highcharts;
  chartOptions: Highcharts.Options = {
    chart: {
      type: 'area'
    },
    title: {
      text: 'Yearly Performance of XYZ Mutual Fund'
    },
    xAxis: {
      categories: ["2018", "2019", "2020", "2021", "2022"],
    },
    yAxis: {
      title: {
        text: 'Absolute Profit in percentage'
      }
    },
    legend: {
      layout: 'vertical',
      align: 'right',
      verticalAlign: 'middle'
    },
    series: [{
      name: 'Large Cap',
      type: 'area',
      data: [10, 8, 12, 15, -2]
    }, {
      name: 'Mid cap',
      type: 'area',
      data: [9, 6.5, 7, 18, 5]
    }, {
      name: 'Small cap',
      type: 'area',
      data: [5.6, -2, -3, 25, 3]
    }],
  }
}
```
*清单 4-9：`areachart.component.ts`*

如清单 4-9 所示，在不同的数据系列中包含了负值，基于这些数据构建了面积图（图 4-10）。

![图 4-10](img/488279_2_En_4_Fig10_HTML.jpg)

*图 4-10：包含负值的面积图*

该图展示了 XYZ 共同基金的年度表现，绘制了 2018 年至 2022 年的绝对利润百分比。趋势线分别代表大盘股、中盘股和小盘股。

### 面积样条图

接下来学习面积样条图，它结合了面积图和样条图的功能。将清单 4-10 的完整代码复制到 `areachart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
  selector: 'app-areachart',
  templateUrl: './areachart.component.xhtml',
  styleUrls: ['./areachart.component.css']
})
}
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
  selector: 'app-area-spline-chart',
  templateUrl: './area-spline-chart.component.xhtml',
  styleUrls: ['./area-spline-chart.component.css']
})
export class AreaSplineChartComponent {
  title = 'myHighChartsApp';
  Highcharts: typeof Highcharts = Highcharts;
  chartOptions: Highcharts.Options = {
    chart: {
      type: 'areaspline'
    },
    title: {
      text: 'Number of visitors visited Taj Mahal in a week'
    },
    legend: {
      layout: 'vertical',
      align: 'left',
      verticalAlign: 'top',
    },
    xAxis: {
      categories: [
        'Monday',
        'Tuesday',
        'Wednesday',
        'Thursday',
        'Friday',
        'Saturday',
        'Sunday'
      ],
      plotBands: [{ // Design to visualize the weekend
        from: 5,
        to: 6,
        color: 'orange'
      }]
    },
    yAxis: {
      title: {
        text: 'Number of visitors'
      }
    },
    tooltip: {
      valueSuffix: ' people'
    },
    plotOptions: {
      areaspline: {
        fillOpacity: 0.6
      }
    },
    series: [{
      type: 'areaspline',
      name: 'Taj Mahal',
      data: [5000, 2700, 3200, 3800, 4100, 5600, 6000]
    }]
  };
}
```
*清单 4-10：`areachart.component.ts`*

清单 4-10 是面积样条图的示例，它结合了面积图和样条图的特点。该图表展示了泰姬陵一周内每天的游客数量。如果将图表 `type` 设置为 `areaspline`，可以使用 `plotBands` 属性来突出显示图表中的周末部分（图 4-11）：

```typescript
plotBands: [{ // 用于可视化周末的设计
  from: 5,
  to: 6,
  color: 'orange'
}]
```

这里使用了 `from` 和 `to` 两个属性，`from` 表示起始位置，`to` 表示结束位置。计数从 0 开始。如果要突出显示周六，则设置 `from` 为 5，`to` 为 6。参见图 4-11。

![图 4-11](img/488279_2_En_4_Fig11_HTML.jpg)

*图 4-11：带有 `plotBands` 的面积样条图*

该图展示了泰姬陵一周内的游客数量，绘制了从周一到周日的每日游客数。周六和周日游客最多，超过 5000 人。



## 散点图

散点图，也称为散布图、散点图或散点图，是一种使用笛卡尔坐标系来显示一组数据中通常两个变量的图表。点使用颜色和形状/大小进行编码和定义。数据以点的集合形式呈现；每个点都有一个值。将清单 4-11 中的代码复制到 `stacked bar-chart.component.ts` 文件中。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
// 扩展 SeriesStatesHoverOptionsObject 类型
interface ExtendedSeriesStatesHoverOptionsObject
extends Highcharts.SeriesStatesHoverOptionsObject {
marker: object;
}
// 扩展 XAxisTitleOptions 类型
interface ExtendedXAxisTitleOptions extends Highcharts.XAxisTitleOptions {
enabled: boolean;
}
interface ExtenedZoom extends Highcharts.ChartOptions
{
zoomType: string
}
@Component({
selector: 'app-stackbar-chart',
templateUrl: './stackbar-chart.component.xhtml',
styleUrls: ['./stackbar-chart.component.css']
})
export class StackbarChartComponent {
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'scatter',
zoomType: 'xy',
} as ExtenedZoom,
title: {
text: '圣托马斯学院学生身高体重对比（按性别）',
},
xAxis: {
title: {
enabled: true,
text: '身高 (cm)',
} as ExtendedXAxisTitleOptions,
startOnTick: true,
endOnTick: true,
showLastLabel: true,
},
yAxis: {
title: {
text: '体重 (kg)',
},
},
legend: {
layout: 'vertical',
align: 'left',
verticalAlign: 'top',
x: 150,
y: 40,
floating: true,
borderWidth: 1,
},
plotOptions: {
scatter: {
marker: {
radius: 5,
states: {
hover: {
enabled: true,
lineColor: 'black',
},
},
},
states: {
hover: {
marker: {
enabled: false,
},
} as ExtendedSeriesStatesHoverOptionsObject,
},
tooltip: {
headerFormat: '{series.name}',
pointFormat: '{point.x} cm, {point.y} kg',
},
},
},
series: [
{
type: 'scatter',
name: '女性',
color: 'red',
data: [
[151.2, 53.1],
[157.3, 51.0],
[169.5, 69.2],
[147.0, 50.0],
[175.8, 83.6],
[150.0, 51.0],
[151.1, 57.9],
[156.0, 79.8],
[146.2, 46.8],
[158.1, 74.9]
],
},
{
type: 'scatter',
name: '男性',
color: 'blue',
data: [
[172.0, 63.7],
[165.3, 72.7],
[183.5, 79.2],
[176.5, 75.7],
[177.2, 85.8],
[171.5, 64.8],
[181, 82.4],
[174.5, 77.4],
[177.0, 61.0],
[174.0, 83.7]
],
},
],
};
}
```
清单 4-11
`stacked bar-chart.component.ts`

清单 4-11 为你提供了一个基于性别显示学生身高和体重的图表。在解释这段代码之前，你必须了解 TypeScript 的接口扩展机制。TypeScript 允许一个接口去扩展一个类；通过这个 `extend` 关键字，接口可以继承属性和方法。在 Highcharts 中，有时你必须使用继承特性来扩展你的类。在清单 4-11 中，你使用了三次 `extend`。让我们来探究一下 `ExtendedZoom` 接口：

```typescript
interface ExtendedZoom extends Highcharts.ChartOptions

{
zoomType: string
}
```

在 Highcharts 中，有一个名为 `zoomType` 的属性，其值为 `xy`，这意味着如果你在 x 轴或 y 轴上拖动鼠标，图表将自动缩放。`zoomType` 属性可用于图表部分的任何图形中。对于这个属性，你必须扩展 `Highcharts.ChartOptions`，然后将其属性 `zoomType` 定义为 `string`。

代码中的图表 `type` 为 `scatter`：

```typescript
chart: {
type: 'scatter',
zoomType: 'xy',
} as ExtenedZoom,
```

在 `plotOptions` 部分，你可以设置 `scatter` 的子属性，例如当鼠标悬停时圆圈的半径和线条颜色。

```typescript
plotOptions: {
scatter: {
marker: {
radius: 5,
states: {
hover: {
enabled: true,
lineColor: 'black'
}
}
},
states: {
hover: {
marker: {
enabled: false,
},
} as ExtendedSeriesStatesHoverOptionsObject,
},
tooltip: {
headerFormat: '{series.name}',
pointFormat: '{point.x} cm, {point.y} kg'
}
}
}
```

运行这段代码，你将得到如图 4-12 所示的输出。

![](img/488279_2_En_4_Fig12_HTML.jpg)

一张圣托马斯学院学生身高与体重的散点图，以性别为区分，绘制了体重（公斤）与身高（厘米）的关系。

图 4-12
散点图

## 直方图

直方图是一种将一组数据放入用户指定范围的方式。直方图看起来像柱状图。这种图表用于统计分析，以说明特定范围内有多少种变量，例如以图形形式呈现的数据，如一个州的普查数据，或者特定年龄的人数。参见清单 4-12。

```typescript
import { Component } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
selector: 'app-root',
templateUrl: './app.component.xhtml',
styleUrls: ['./app.component.css']
})
export class AppComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'column'
},
title: {
text: '降雨量直方图'
},
xAxis: {
categories: [
'六月',
'七月',
'八月',
'九月',
'十月',
],
crosshair: true
},
yAxis: {
title: { text: '降雨量 (mm)' },
min: 0,
},
plotOptions: {
column: {
pointPadding: 0,
borderWidth: 0,
groupPadding: 0,
shadow: false
}
},
series: [{
type: 'column',
name: '月份',
data: [49.9, 71.5, 106.4, 129.2, 144.0]
}]
};
}
```
清单 4-12
`histogram.component.ts`

这个直方图是通过设置图表 `type` 为 `column` 来开发的。为此，你将 `plotOptions` 设置为

```typescript
plotOptions: {
column: {
pointPadding: 0,
borderWidth: 0,
groupPadding: 0,
shadow: false
}
},
```

一旦你运行这个图表，你将得到如图 4-13 所示的结果。

![](img/488279_2_En_4_Fig13_HTML.jpg)

一张降雨量的直方图，绘制了从六月到十月的降雨量（毫米）与月份的关系。六月降雨量最低，为 50 毫米；十月降雨量最高，接近 150 毫米。

图 4-13
图表类型为柱状图的基础直方图

## 热力图系列图表

热力图系列是一种以矩阵形式表示数据值的方式。该矩阵通过不同的颜色来定义。如果你想在你的仪表盘中实现热力图系列，你需要配置以下内容：

**jQuery：**
将这段代码添加到脚本部分：

```

```

**Angular：**
将这段代码添加到 `app.component.ts` 文件中：

```typescript
import Heatmap from 'highcharts/modules/heatmap';
Heatmap(Highcharts);
```

现在查看清单 4-13。


```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
import Heatmap from 'highcharts/modules/heatmap';
Heatmap(Highcharts);
@Component({
selector: 'app-heatmap-series-chart',
templateUrl: './heatmap-series-chart.component.xhtml',
styleUrls: ['./heatmap-series-chart.component.css']
})
export class HeatmapSeriesChartComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'heatmap',
plotBorderWidth: 1
},
title: {
text: '学生每日（周一到周五）获得的总分数'
},
xAxis: {
categories: ['John', 'Dale', 'Jacob', 'Johnson', 'Thomas', 'James', 'Mike', 'Jaeffry', 'Ben', 'Jack']
},
yAxis: {
categories: ['周一', '周二', '周三', '周四', '周五'],
},
colorAxis: {
min: 0,
minColor: '#FFFFFF',
maxColor: "#ADD8E6",
},
legend: {
align: 'right',
layout: 'vertical',
margin: 0,
verticalAlign: 'top',
y: 25,
symbolHeight: 280
},
series: [{
type: 'heatmap',
name: '学生分数',
borderWidth: 1,
data: [[0, 0, 10], [0, 1, 19], [0, 2, 8], [0, 3, 24], [0, 4, 67], [1, 0, 92], [1, 1, 58], [1, 2, 78], [1, 3, 94], [1, 4, 48], [2, 0, 35], [2, 1, 15], [2, 2, 84], [2, 3, 64], [2, 4, 52], [3, 0, 72], [3, 1, 78], [3, 2, 98], [3, 3, 19], [3, 4, 16], [4, 0, 38], [4, 1, 5], [4, 2, 8], [4, 3, 75], [4, 4, 55], [5, 0, 88], [5, 1, 32], [5, 2, 12], [5, 3, 6], [5, 4, 50], [6, 0, 13], [6, 1, 44], [6, 2, 88], [6, 3, 98], [6, 4, 96], [7, 0, 31], [7, 1, 1], [7, 2, 82], [7, 3, 32], [7, 4, 30], [8, 0, 85], [8, 1, 97], [8, 2, 123], [8, 3, 64], [8, 4, 84], [9, 0, 47], [9, 1, 24], [9, 2, 31], [9, 3, 48], [9, 4, 91]],
dataLabels: {
enabled: true,
color: '#000000'
}
}]
}
}
Listing 4-13
`heatmap-series-chart.component.ts`
```

在 Listing 4-13 中，图表的`type`是`heatmap`。此示例以矩阵形式展示了不同学生在一周内的成绩。x 轴显示学生姓名。如果运行此代码，将得到如图 4-14 所示的输出。

![](img/488279_2_En_4_Fig14_HTML.jpg)

一张显示每位学生每天（周一至周五）所获成绩的表格，包含了 John, Dale, Jacob, Johnson, Thomas, James, Mike, Jaeffry, Ben 和 Jack 的值。

Figure 4-14
热力图系列图表

如您所见，右侧的图例是一种不同的图例形式。这种图例由热力图提供。请参考以下代码：

```typescript
legend: {
align: 'right',
layout: 'vertical',
margin: 0,
verticalAlign: 'top',
y: 25,
symbolHeight: 280
},
```

在系列 (`series`) 部分中，数据以 `data: [[0,0,10], [0,1,19]...]` 的形式编写，此处数据以列、行和成绩的形式定义。这是定义矩阵的方式。

### 堆叠柱状图

堆叠图表将不同的分组上下堆叠在一起。条形的高度代表分组的组合结果。当某些分组包含负值时，堆叠条形图并不适用。让我们看一下。请参考 Listing 4-14。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
@Component({
selector: 'app-stackbar-chart',
templateUrl: './stackbar-chart.component.xhtml',
styleUrls: ['./stackbar-chart.component.css']
})
export class StackbarChartComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'column'
},
title: {
text: '一周学习总时数'
},
xAxis: {
categories: ['数学', '科学', '历史', '社会科学', '英语']
},
yAxis: {
min: 0,
title: {
text: '总学习时数'
},
stackLabels: {
enabled: true,
style: {
color: 'gray'
}
}
},
legend: {
align: 'right',
x: -30,
verticalAlign: 'top',
y: 25,
floating: true,
backgroundColor:
'yellow' || 'white',
borderColor: '#CCC',
borderWidth: 1,
shadow: false
},
plotOptions: {
column: {
stacking: 'normal',
dataLabels: {
enabled: true
}
}
},
series: [{
type: 'column',
name: 'Rocy',
data: [4, 2, 1, 8, 9]
},
{
name: 'Luies',
type: 'column',
data: [1, 5, 1, 4, 2]
},
{
type: 'column',
name: 'Simon',
data: [7, 2, 3, 1, 4]
}]
}
}
Listing 4-14
`stackbar-chart.component.ts`
```

这段代码是堆叠图表的完美示例。它计算了每个学生在一周内花在特定科目上的总小时数。图表 `type` 是 `column`；在 Highcharts 中，没有 `stackedchart` 类型，但如果你将 `plotOptions` 的子属性设置为 `stacking: 'normal'`，则可以非常快速地用柱状条实现一个堆叠图。这意味着此属性负责将每个系列堆叠在一起。

```typescript
plotOptions: {
column: {
stacking: 'normal',
dataLabels: {enabled: true }
}
}
```

为了更好理解，在每个系列组中添加标签。为此，请参考以下代码。在 y 轴中，使用了 `stackLabels` 属性及其子属性。

```typescript
yAxis: {
min: 0,
title: {
text: '总学习时数'
},
stackLabels: {
enabled: true,
style: {
color: 'gray'
}
}
}
```

设置 `enabled: true`，使标签显示在每个系列中。然后为标签文本添加一些样式。图 4-15 展示了 Listing 4-14 的输出。

![](img/488279_2_En_4_Fig15_HTML.jpg)

一张显示一周学习总时数的柱状图，绘制了 3 名学生（Rocy, Luies, 和 Simon）在数学、科学、历史、社会科学和英语科目上的总学习时数。

Figure 4-15
带柱的堆叠柱状图

### 柱状金字塔图

柱状金字塔图是柱状图的一种，只是外观像金字塔。金字塔图旨在通过离散数据值（而非类别）来比较数据。
要开发一个简单的金字塔图，需要以下依赖：

**对于 jQuery 用户：**

```javascript
  
```

**对于 Angular 用户：**

```typescript
import More from 'highcharts/highcharts-more';
More(Highcharts);
```

现在让我们创建一个金字塔图。请参考 Listing 4-15。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
import More from 'highcharts/highcharts-more';
More(Highcharts);
@Component({
selector: 'app-pyramid-chart',
templateUrl: './pyramid-chart.component.xhtml',
styleUrls: ['./pyramid-chart.component.css']
})
export class PyramidChartComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'columnpyramid'
},
title: {
text: '班级中不同学生的身高'
},
colors: ['red', 'blue', 'green', 'yellow', 'pink'],
xAxis: {
type: 'category',
crosshair: true,
labels: {
style: {
fontSize: '10px'
}
},
},
yAxis: {
min: 0,
title: {
text: '身高 (cm)'
}
},
tooltip: {
valueSuffix: ' cm'
},
series: [{
name: '身高',
type: 'columnpyramid',
colorByPoint: true,
showInLegend: true,
data: [
['Mohan', 162.56],
['Ram', 177.8],
['John', 157.48],
['Daisy', 160],
['Mike', 175.5]
],
}]
};
}
Listing 4-15
`pyramid-chart.component.ts`
```


在该代码中，图表的 `type` 被设置为 `columnpyramid`。此代码创建了一个学生身高系列。如您所见，该代码中所有金字塔都呈现不同颜色。

为此，在 `series` 部分，有一个子属性：

```json
colorByPoint: true
```

如果将这个属性设置为 `false`，所有系列的金字塔将变为相同颜色。现在输入 `ng serve`，您将得到如图 4-16 所示的输出。

![](img/488279_2_En_4_Fig16_HTML.jpg)

一个展示班级中不同学生身高的三角形柱状图，绘制了 Mohan、Ram、John、Daisy 和 Mike 的身高（厘米）。Ram 的身高是 177.9 厘米。

**图 4-16** 简单棱柱图

您还可以使用 Highcharts 快速开发一个堆积棱柱图。清单 4-16 计算了一个学生一周内在特定学科上花费的总小时数。

```typescript
import { Component, OnInit } from '@angular/core';
import * as Highcharts from 'highcharts';
import More from 'highcharts/highcharts-more';
More(Highcharts);
@Component({
selector: 'app-stack-pyramid-chart',
templateUrl: './stack-pyramid-chart.component.xhtml',
styleUrls: ['./stack-pyramid-chart.component.css']
})
export class StackPyramidChartComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'columnpyramid'
},
title: {
text: '堆积棱柱图'
},
xAxis: {
categories: ['数学', '科学', '历史', '社会科学', '英语']
},
yAxis: {
min: 0,
title: {
text: '学习总时长'
},
stackLabels: {
enabled: true,
style: {
fontWeight: 'bold',
color: 'gray'
}
}
},
legend: {
align: 'right',
x: -30,
verticalAlign: 'top',
y: 25,
floating: true,
backgroundColor: 'white',
borderColor: '#CCC',
borderWidth: 1,
shadow: false
},
tooltip: {
headerFormat: '{point.x}',
pointFormat: '{series.name}: {point.y}<br/>总计: {point.stackTotal}'
},
plotOptions: {
columnpyramid: {
stacking: 'normal',
dataLabels: {
enabled: true,
color: 'white'
}
}
},
series: [{
type: 'columnpyramid',
name: 'Rocy',
data: [4, 2, 1, 8, 9]
}, { type: 'columnpyramid', name: 'Luies', data: [1, 5, 1, 4, 2] },
{
type: 'columnpyramid', name: 'Simon', data: [7, 2, 3, 1, 4]
}]
}
}
```

**清单 4-16** `stack-pyramid-chart.component.ts`

在清单 4-16 中，图表的 `type` 是 `columnpyramid`，但在 `plotOptions` 中，请注意 `stacking: 'normal'`。这个属性有助于在 Highcharts 中创建基于堆积的图表。

```json
plotOptions: {
columnpyramid: {
stacking: 'normal',
dataLabels: {
enabled: true,
color: 'white'
}
}
},
```

如果运行这段代码，您将得到图 4-17。

![](img/488279_2_En_4_Fig17_HTML.jpg)

一个三角形金字塔柱状图，绘制了学生 Rocy、Luies 和 Simon 在数学、科学、历史、社会科学和英语科目上的学习总时长。

**图 4-17** 堆积棱柱图

## 仪表图

仪表图也称为表盘图或速度表图。这种图表读取表盘上的指针，可以为仪表盘提供出色的可视化效果。仪表图主要由飞行员使用。让我们来看看如何使用 Highcharts 和 Angular 实现仪表图。请参阅清单 4-17。

```typescript
import { Component } from "@angular/core";
import * as Highcharts from "highcharts";
import More from 'highcharts/highcharts-more';
import solidGauge from "highcharts//modules/solid-gauge.js";
More(Highcharts);
solidGauge(Highcharts);
@Component({
selector: 'app-gauge-chart',
templateUrl: './gauge-chart.component.xhtml',
styleUrls: ['./gauge-chart.component.css']
})
export class GaugeChartComponent {
title = 'myHighChartsApp';
Highcharts: typeof Highcharts = Highcharts;
chartOptions: Highcharts.Options = {
chart: {
type: 'gauge',
plotBorderWidth: 0,
plotShadow: false
},
title: {
text: '速度表'
},
pane: {
startAngle: -150,
endAngle: 150,
background: [{
backgroundColor: {
linearGradient: { x1: 0, y1: 0, x2: 0, y2: 1 },
stops: [
[0, '#FFF'],
[1, '#333']
]
},
borderWidth: 0,
outerRadius: '109%'
}, {
backgroundColor: {
linearGradient: { x1: 0, y1: 0, x2: 0, y2: 1 },
stops: [
[0, '#333'],
[1, '#FFF']
]
},
borderWidth: 1,
outerRadius: '107%'
}, {
// 默认背景
}, {
backgroundColor: '#DDD',
borderWidth: 0,
outerRadius: '105%',
innerRadius: '103%'
}]
},
yAxis : {
min: 0,
max: 200,
minorTickInterval: 'auto',
minorTickWidth: 1,
minorTickLength: 10,
minorTickPosition: 'inside',
minorTickColor: '#666',
tickPixelInterval: 30,
tickWidth: 2,
tickPosition: 'inside',
tickLength: 10,
tickColor: '#666',
labels: {
step: 2
},
title: {
text: 'km/h'
},
plotBands: [{
from: 0,
to: 120,
color: '#55BF3B' // 绿色
}, {
from: 120,
to: 160,
color: '#DDDF0D' // 黄色
}, {
from: 160,
to: 200,
color: '#DF5353' // 红色
}]
},
plotOptions: {
solidgauge: {
dataLabels: {
y: 5,
borderWidth: 0,
useHTML: true
}
}
},
series: [{
type: 'gauge',
name: '速度',
data: [60],
tooltip: {
valueSuffix: ' km/h'
}
}]
};
}
```

**清单 4-17** `gauge-chart.component.ts`

让我们理解一下清单 4-17。图表的 `type` 是 `gauge`。`pane` 部分为：

```json
pane: {
startAngle: -150,
endAngle: 150,
background: [{
backgroundColor: {
linearGradient: { x1: 0, y1: 0, x2: 0, y2: 1 },
stops: [
[0, '#FFF'],
[1, '#333']
]
},
borderWidth: 0,
outerRadius: '109%'
}, {
backgroundColor: {
linearGradient: { x1: 0, y1: 0, x2: 0, y2: 1 },
stops: [
[0, '#333'],
[1, '#FFF']
]
},
borderWidth: 1,
outerRadius: '107%'
}, {
// 默认背景
}, {
backgroundColor: '#DDD',
borderWidth: 0,
outerRadius: '105%',
innerRadius: '103%'
}]
},
```

在仪表图中，`startAngle` 以度为单位指定 x 轴起始角度，其中 0 度代表正北方向。`endAngle` 以度为单位指定 x 轴结束角度，其中 0 度代表正北方向。

y 轴用于设置仪表图的最小和最大速度：

```json
yAxis: {
min: 0,
max: 200,
minorTickInterval: 'auto',
minorTickWidth: 1,
minorTickLength: 10,
minorTickPosition: 'inside',
minorTickColor: '#666',
tickPixelInterval: 30,
tickWidth: 2,
tickPosition: 'inside',
tickLength: 10,
tickColor: '#666',
labels: {
step: 2,
rotation: 'auto'
},
title: {
text: 'km/h'
},
plotBands: [{
from: 0,
to: 120,
color: '#55BF3B' // 绿色
}, {
from: 120,
to: 160,
color: '#DDDF0D' // 黄色
}, {
from: 160,
to: 200,
color: '#DF5353' // 红色
}]
},
```

现在，您根据速度和颜色设置了 `plotBands` 的起止范围。接着设置 `plotOptions`，然后定义系列数据。在后面的章节中，您将详细了解仪表盘的动态仪表图，但现在，请先看图 4-18。

![](img/488279_2_En_4_Fig18_HTML.jpg)

一张显示速度为 60 公里/小时的速度表照片。

**图 4-18** 使用 Highcharts 和 Angular 实现的简单仪表图



## 总结
在本章中，你学习了如何利用 Highcharts 快速轻松地创建不同类型的图表。这些图表基于特定条件可有效增强你的仪表板功能。某些图表需要额外的依赖项，例如堆叠条形图、金字塔图、热力图等。请根据你使用的 JavaScript 框架（Angular 或 jQuery），按照说明首先在项目中添加这些依赖项。在接下来的章节中，你将看到更多图表类型，这将有助于你根据客户需求创建出色的图表。

