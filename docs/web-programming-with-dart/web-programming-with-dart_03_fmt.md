# 第 3 部分

## Dart 语言：基础

### 11. Dart 注释系统

在本章中，我们将介绍 Dart 的注释系统——在编写 Dart 代码时可用的不同类型的注释。我们将学习行内注释、块注释和文档注释，以及如何使用它们来正确记录您的应用程序。此外，在章节末尾，我们将看到可用于为程序文档添加额外功能的 Markdown 语法。

#### 注释概览

众所周知，注释是任何应用程序源代码的重要组成部分。它们有助于阐明代码中某些棘手部分，尤其是当你之后需要回过头来修改某些内容时。

它们也有助于其他团队成员。在涉及许多人参与同一项目的开发团队中，每个人不仅要完成自己的工作，还要为其他人的工作提供便利，通过在代码构建中留下清晰的注释来避免任何混淆，这一点至关重要。

注释在所有语言中都有使用，甚至用于像自动生成系统文档这样简单的事情。例如，PHP、Java 和 JavaScript 分别使用了 `PHPDoc`、`JavaDoc` 和 `JSDoc`。如你所知，在 Dart 中，我们会使用 `docgen` 达到同样的目的。

无论如何，我们总是需要编写文档，因此我们将学习如何创建这些类型的注释。

#### 行内注释

在 Dart 中，我们可以通过以字符 `//` 开头来创建只占一行的注释。

```
String htmlEscape(String text) {
  //更高效的实现。
  return text.replaceAll("&", "&amp;")
             .replaceAll("<", "&lt;")
             .replaceAll(">", "&gt;")
             .replaceAll('"', "&quot;")
             .replaceAll("'", "&apos;");
}
```

在这个例子中，我们在一个函数中创建了一个行内注释，说明了我们使用这种实现方式的原因。

#### 块注释

在 Dart 中，如同其他编程语言一样，也有块注释。当我们需要详细说明代码的更多信息时，可以使用它们。这些注释以 `/*` 开始，以 `*/` 结束。

```
/*
* 我们在 1.2 版本中修改了 htmlEscape 方法
* 为了更高效和安全的实现，
* 修改了替换方法。
*/
String htmlEscape(String text) {
  //更高效的实现。
  return text.replaceAll("&", "&amp;")
             .replaceAll("<", "&lt;")
             .replaceAll(">", "&gt;")
             .replaceAll('"', "&quot;")
             .replaceAll("'", "&apos;");
}
```

在这个例子中，你可以看到创建了一个多行注释来添加更多信息。开头的 `*` 是一种美化格式，并非严格要求，如下所示。这是一种格式类型，但也可以采用其他格式。下面你可以看到另一种格式化块注释的方式：

```
/* 我们在 1.2 版本中修改了 htmlEscape 方法。为了更高效和安全的实现，
修改了替换方法。 */
String htmlEscape(String text) {
  //更高效的实现。
  return text.replaceAll("&", "&amp;")
             .replaceAll("<", "&lt;")
             .replaceAll(">", "&gt;")
             .replaceAll('"', "&quot;")
             .replaceAll("'", "&apos;");
}
```

##### 文档注释

之前，我们了解到有些应用程序可以通过使用代码中的注释来自动生成系统文档。你可以通过为你的系统添加大量注释来改进你的应用程序，此外，你还能从中获得出色的系统文档。

你知道在 Dart 中，这要归功于 `docgen` 工具，它利用你在编写代码时插入的注释来生成文档。这些文档注释类似于块注释，只有一点小小的区别——它们以 `/**` 开始，以 `*/` 结束，并且每一行前面都有一个 `*`。

与之前看到的块注释不同，现在每行开头需要 `*` 后跟一个空格。这种类型的注释如图 11-1 所示。

![A978-1-4842-0556-3_11_Fig1_HTML.jpg](img/A978-1-4842-0556-3_11_Fig1_HTML.jpg)

图 11-1.

文档块注释

使用三斜杠 `///` 来创建行内文档注释。Dart 风格指南目前推荐使用三斜杠作为文档注释，即使是多行注释也是如此。这种风格如图 11-2 所示，是首选的文档注释方法。

![A978-1-4842-0556-3_11_Fig2_HTML.jpg](img/A978-1-4842-0556-3_11_Fig2_HTML.jpg)

图 11-2.

文档行内注释

文档注释可以出现在代码的任何部分。通常，程序员在类、方法或函数的开头使用它们；然而，你也可以在类、函数或方法内部添加文档注释。例如，如果你想为类的任何属性添加文档注释，你可以在程序的适当部分添加它们，如图 11-3 所示。

![A978-1-4842-0556-3_11_Fig3_HTML.jpg](img/A978-1-4842-0556-3_11_Fig3_HTML.jpg)

图 11-3.

在实例变量上添加文档注释

注释在库级别也非常重要。你可以在库声明之前看到许多行内注释、块注释甚至文档注释，如图 11-4 所示。

![A978-1-4842-0556-3_11_Fig4_HTML.jpg](img/A978-1-4842-0556-3_11_Fig4_HTML.jpg)

图 11-4.

库级别的注释

#### Markdown

`Docgen` 工具也能识别其他受 Markdown 包（ [`https://pub.dartlang.org/packages/markdown`](https://pub.dartlang.org/packages/markdown) ）启发的 Dart Doc 注释语法。`docgen` 使用这种语法来格式化文档注释，并为文档添加额外功能，例如链接、代码片段、代码字体、斜体、粗体、有序和无序列表项等。

我们将向你展示如何使用这个新功能来改进你自己 API 的文档。

##### 链接

你可以在你的 Dart Doc 注释中添加链接，这些链接可以指向一个标识符、构造函数或外部超链接。使用 `[id]` 或 `id` 可以生成指向 Dart 标识符、类、方法或属性的超链接。

在下面的示例中，我们创建了两个类，`FirstClass` 的 Dart Doc 注释中包含指向 `FirstClass` 和 `SecondClass` 这两个标识符的链接。

```
/// First class is used to create [FirstClass] objects.
/// This class also uses [SecondClass] to accomplish other tasks.
class FirstClass {}
class SecondClass {}
```

运行 `docgen` 之后，你可以在生成的文档中查看这些链接，如图 11-5 所示。

![A978-1-4842-0556-3_11_Fig5_HTML.jpg](img/A978-1-4842-0556-3_11_Fig5_HTML.jpg)

图 11-5. 指向 Dart 标识符的链接

你添加到 Dart Doc 注释中的链接可以指向构造函数或外部超链接，如下面的代码示例所示。`[new c]` 或 `new c` 会创建一个指向 c 的构造函数的新链接。`text` 或 `<uri>` 会创建一个外部超链接，前者使用 text 作为链接文本，后者使用 uri 作为链接文本。

在代码中使用这些类型的链接将生成如下代码和图 11-6 所示的文档。

```
/// First class is used to create [FirstClass] objects.
/// This class also uses [SecondClass] to accomplish other tasks.
class FirstClass {
  /// The [new FirstClass] constructor is inspired on
  /// [Uri class](https://api.dartlang.org/apidocs/channels/stable/dartdoc-viewer/dart:core.Uri)
  /// You can find this class on <https://api.dartlang.org/apidocs/channels/stable/dartdoc-viewer/dart:core>
  FirstClass();
}
class SecondClass {}
```

![A978-1-4842-0556-3_11_Fig6_HTML.jpg](img/A978-1-4842-0556-3_11_Fig6_HTML.jpg)

`图 11-6.` 外部链接

## 块级样式

你可以使用一个空行来表示一个段落的结束：

```
/// This is a paragraph.
///
/// This is another paragraph.
```

你可以通过在注释行后使用四个空格，在 Dart Doc 注释中添加代码片段。这相当于在 `*` 或 `/` 后使用五个空格，如下所示：

```
/**
 *
 * Example:
 *
 *     Uri uri1 = Uri.parse("a://b@c:4/d/e?f#g");
 *     Uri uri2 = uri1.replace(scheme: "A", path: "D/E/E", fragment: "G");
 *     print(uri2);  // prints "A://b@c:4/D/E/E/?f#G"
 *
 */
```

你可以使用 `##` 来指定标题文本，如下所示，效果如图 11-7：

```
/**
 * ## Other resources
 *
 * See [StringBuffer] to efficiently build a string incrementally. See
 * [RegExp] to work with regular expressions.
 *
 */
```

![A978-1-4842-0556-3_11_Fig7_HTML.jpg](img/A978-1-4842-0556-3_11_Fig7_HTML.jpg)

`图 11-7.` 向 Dart Doc 注释添加标题文本

你还可以在 Dart Doc 注释中添加有序或无序列表：无序列表使用 `*` 作为第一个字符，有序列表则使用数字如 `1.`、`2.` 等。如以下代码和图 11-8 所示。

```
/// This class is used to create:
///
///   * FirstClass objects
///   * User objects
///   * SecondClass objects
///
/// This class is also used to create:
///
///   1. Objects with one property
///   2. Objects with two properties
///   3. Objects with three properties
///
class FirstClass {}
```

![A978-1-4842-0556-3_11_Fig8_HTML.jpg](img/A978-1-4842-0556-3_11_Fig8_HTML.jpg)

`图 11-8.` 使用有序和无序列表

## 内联样式

在 Dart Doc 注释中，我们可以使用内联样式来强调备注或警告，也可以使用代码风格的字体。让我们看一些例子。

` `code` ` 或 `[:code:]` 会为你编写的代码使用代码风格字体。使用单个下划线或单个星号会将单词或句子标记为斜体，而双下划线或双星号则会将单词或句子标记为粗体。

让我们在下面的代码和图 11-9 中看看这些内联样式的实际应用。

```
/// This class is used to create [FirstClass] objects.
///
/// `new FirstClass();` will create a new [FirstClass] object.
///
/// **Warning** This class uses cache.
///
/// Remember _clear the cache_ after using these objects.
///
class FirstClass {}
```

![A978-1-4842-0556-3_11_Fig9_HTML.jpg](img/A978-1-4842-0556-3_11_Fig9_HTML.jpg)

`图 11-9.` 内联样式

## 总结

在本章中，我们学习了以下内容：

- 什么是 Dart Doc
- 你可以在应用程序中使用的不同注释类型
- 如何创建单行注释
- 如何创建块注释
- 如何使用文档注释
- 什么是 Markdown 以及如何使用它来改进你的程序文档
- 如何使用链接、块级样式和内联样式

# 12. 理解运算符与表达式

在本章中，我们将了解什么是运算符和表达式，以及我们可以在 Dart 应用程序中使用的不同类型。在章节末尾，我们将回顾如何创建你自己的运算符。

## Dart 运算符简介

运算符是任何编程语言的基本组成部分。借助它们，你可以对数字进行算术运算，在变量之间赋值，并在特定时刻做出决策，以便你的程序执行一个或另一个指令块。

Dart 是一种面向对象的语言；Dart 中的一切都是对象，因此运算符是实例方法的别名（快捷方式）。这些方法的特殊之处在于，它们不能像其他对象那样赋值给变量，并且具有特殊的名称，例如 `+`、`-`、`*`、`%` 等。

本质上，实例方法是一种应用于类定义的特定方法的分类。实例方法作用于对象实例变量，但也可以访问类变量。

如果你到目前为止什么都没理解，也不用担心，当我们学习 Dart 的类、方法、实例变量和面向对象编程时，会更详细地介绍这些内容。Dart 中默认定义的运算符可以被重写或重新声明。如果你想在自己定义的类中重写一个运算符，必须使用保留关键字 `operator`，如图 12-1 所示。

![A978-1-4842-0556-3_12_Fig1_HTML.jpg](img/A978-1-4842-0556-3_12_Fig1_HTML.jpg)

`图 12-1.` 定义一个包含其运算符的类

在图 12-1 中，我们可以看到如何定义 `double` 类，它包含不同的运算符，或具有特殊名称的方法：加法运算符 `[+]`、减法运算符 `[-]`、乘法 `[*]`、除法 `[/]` 和取模运算符 `[%]`。

**注意：** 并非所有运算符都可以重写，只有特定的子集可以，例如 `<`、`+`、`|`、`[ ]`、`>`、`/`、`^`、`[ ]=`、`<=`、`` ` ``, `∼/`, `&`, `∼`, `>=`, `*`, `<<`, `==`, `-`, `%`, `>>`。

## 运算符类型

Dart 中的运算符类型分类如下：

- 算术运算符
- 相等性与关系运算符
- 类型测试运算符
- 赋值运算符
- 条件运算符
- 位运算符
- 其他

让我们更详细地探讨这些内容。

## 算术运算符

下表为表 12-1 中的算术运算符。

表 12-1. 算术运算符

| `+` | 加法 |
| --- | --- |
| `-` | 减法 |
| `-expr` | 一元取反 |
| `*` | 乘法 |
| `/` | 除法 |
| `∼/` | 整数除法 |
| `%` | 取余 |
| `++var` | 执行其他操作前自增 |
| `var++` | 执行语句后自增 |
| `--var` | 执行其他操作前自减 |
| `var--` | 执行语句后自减 |

下面来看一些算术运算符的示例。

```
void main() {
  num a = 3;
  num b = 15;
  print(a + b);  // 18
  print(a - b);  // -12
  print(-a);     // -3
  print(a * b);  // 45
  print(a / b);  // 0.2
  print(a ∼/ b); // 0
  print(a % b);  // 3
  print(a);      // 3
  print(++a);    // 4
  print(a);      // 4
  print(a++);    // 4
  print(a);      // 5
  print(b);      // 15
  print(--b);    // 14
  print(b);      // 14
  print(b--);    // 14
  print(b);      // 13
}
```

## 相等与关系运算符

表 12-2 列出了相等与关系运算符。

表 12-2. 相等与关系运算符

| `==` | 等于 |
| --- | --- |
| `!=` | 不等于 |
| `>` | 大于 |
| `<` | 小于 |
| `>=` | 大于等于 |
| `=<` | 小于等于 |

下面是相等与关系运算符的实际应用示例。

## 比较运算符

```dart
void main() {
  num a = 3;
  num b = 15;
  print(a == b); // false
  print(a != b); // true
  print(a > b); // false
  print(a < b); // true
  print(a >= b); // false
  print(a <= b); // true
}
```

## 类型测试运算符

表 12-3 描述了类型测试运算符。

表 12-3. 类型测试运算符

| `as` | 类型转换，将一种类型的对象转换成另一种类型的对象 |
| --- | --- |
| `is` | 如果对象是指定类型，则为真 |
| `is!` | 如果对象不是指定类型，则为假 |

以下是类型测试的几个示例：

```dart
void main() {
  int a = 3;
  print((a as num).toDouble()); // 3.0
  print(a is double); // false
  print(a is! double); // true
}
```

## 赋值运算符

表 12-4 将向你展示赋值运算符。

表 12-4. 赋值运算符

| `=` | 为变量赋值 |
| --- | --- |
| `*=` | 乘法赋值 |
| `∼/=` | 整数除法赋值 |
| `%=` | 取模赋值 |
| `+=` | 加法赋值 |
| `-=` | 减法赋值 |
| `/=` | 除法赋值 |
| `<<=` | 按位左移赋值 |
| `>>=` | 按位右移赋值 |
| `&=` | 按位与赋值 |
| `^=` | 按位异或赋值 |
| `!=` | 按位或赋值 |

让我们看几个赋值运算符的示例：

```dart
void main() {
  var a;
  a = 15;
  print(a); // 15
  a *= 3;
  print(a); // 45
  a ∼/= 2;
  print(a); // 22
  a %= 3;
  print(a); // 1
  a += 14;
  print(a); // 15
  a -= 7;
  print(a); // 8
  a /= 2;
  print(a); // 4.0
  a = a.toInt();
  a <<= 2;
  print(a); // 16
  a >>= 1;
  print(a); // 8
  a &= 0;
  print(a); // 0
  a ^= 1;
  print(a); // 1
  a != 1;
  print(a); // 1
}
```

## 条件运算符

表 12-5 中列出了条件运算符。

表 12-5. 条件运算符

| `!expr` | 反转条件表达式的值 |
| --- | --- |
| `&#124;&#124;` | 逻辑或 |
| `&&` | 逻辑与 |

这里有一个条件运算符的使用示例：

```dart
void main() {
  num a = 3;
  print(a == 3); // true
  print(!(a == 3)); // false
  print(a > 2 || a < 4); // true
  print(a > 2 && a < 4); // true
}
```

## 位运算符

表 12-6 描述了位运算符。

表 12-6. 位运算符

| `&` | 按位与 |
| --- | --- |
| `&#124;` | 按位或 |
| `^` | 按位异或 |
| `∼expr` | 按位取反 |
| `<<` | 左移 |
| `>>` | 右移 |

下面是位运算符的用法示例。

```dart
void main() {
  print(1 & 0); // 0
  print(0 | 1); // 1
  print(1 ^ 0); // 1
  print(4 << 1); // 8
  print(4 >> 1); // 2
}
```

## 其他运算符

Dart 还有其他常用的运算符，如表 12-7 所示。

表 12-7. 其他运算符

| `()` | 调用函数 |
| --- | --- |
| `[]` | 从列表中引用值 |
| `cond?exp1:exp2` | 如果条件为真，则执行表达式 1；否则执行表达式 2。 |
| `.` | 访问对象的成员 |
| `..` | 对对象执行多个操作，称为级联运算符 |

### 表达式简介

Dart 中的表达式是代码片段。它们在运行时被求值以获得一个值，该值始终是一个对象。每个表达式都有一个关联的静态类型，每个值都有一个关联的动态类型。

表达式是由算术、逻辑或任何其他运算符连接的一组数据或函数。

稍后我们会深入探讨数据类型，所以现在不用太担心，让我们继续学习表达式。

下面将介绍你可以在 Dart 程序中使用的不同类型的表达式。

#### 条件表达式

根据布尔条件对两个表达式之一求值。

`expr1 ? expr2 : expr3`

如果 `expr1` 为真，则执行 `expr2`；否则，执行 `expr3`。

#### 逻辑表达式

逻辑表达式通过合取和析取运算符组合布尔对象。

`expr1 || expr2`

`expr1` `或` `expr2`

`expr1 && expr2`

`expr1` `与` `expr2`

#### 位表达式

你可以使用位表达式来操作数字的各个位。

`expr1 & expr2`

按位逻辑乘，例如，`12 & 10` 的结果是 `8`。

`expr1 | expr2`

按位逻辑加，例如，`12 | 10` 的结果是 `14`。

`expr1 ^ expr2`

按位异或，例如，`12 ^ 10` 的结果是 `6`。

#### 相等表达式

这用于检查对象的相等性或同一性。

`expr1 == expr2`

如果 `expr1` 等于 `expr2`，此表达式返回布尔对象 `true`，否则返回 `false`。

`expr1 != expr2`

如果 `expr1` 不等于 `expr2`，此表达式返回布尔对象 `true`，否则返回 `false`。

#### 关系表达式

这将对表达式对象调用关系运算符。

`expr1 > expr2`

如果 `expr1` 大于 `expr2`，返回 `true`，否则返回 `false`。

`expr1 >= expr2`

如果 `expr1` 大于或等于 `expr2`，返回 `true`，否则返回 `false`。

`expr1 < expr2`

如果 `expr1` 小于 `expr2`，返回 `true`，否则返回 `false`。

`expr1 <= expr2`

如果 `expr1` 小于或等于 `expr2`，返回 `true`，否则返回 `false`。

#### 按位移位表达式

这将对表达式对象调用移位运算符。

`expr1 >> expr2`

将位模式向右移动，舍弃左侧的位。

`expr1 << expr2`

将位模式向左移动，右侧用零填充。

#### 加法表达式

对表达式对象调用加法运算符。

`expr1 + expr2`

`expr1 - expr2`

#### 乘法表达式

对表达式对象调用乘法运算符。

`expr1 * expr2`

`expr1 / expr2`

`expr1 ∼/ expr2`

`expr1 % expr2`

#### 前置与后置表达式

也称为一元表达式，它们作用于表达式对象。根据使用前置还是后置表达式，可能会得到不同的结果。

*   `++expr`。`expr` 自增 1 并返回 `expr`
*   `expr++`。返回 `expr`，然后将其值自增 1
*   `--expr`。`expr` 自减 1 并返回 `expr`
*   `expr--`。返回 `expr`，然后将其值自减 1

#### 赋值

为表达式对象赋值。通过赋值，你可以在变量或属性可变（即可以被更改）时修改其值。

主要的运算符是 `[=]`，但还有更多，例如 `[*=]`、`[/=]`、`[∼/=]`、`[%=]`、`[+=]`、`[-=]`、`[<<=]`、`[>>=]`、`[&=]`、`[^=]`、`[|=]`。

`expr1 += 5`。获取 `expr1` 的值，加上 5，然后将新值赋给 `expr1`。

### 13. 掌握 Dart 的变量与数据类型

在本章中，我们将学习 Dart 的所有基本数据类型，例如字符串、数字和布尔值。我们还会了解如何在 Dart 中定义变量，以及如何使用 `final` 和 `const` 保留关键字。

稍后，我们将了解更复杂的类型，例如列表、集合和映射，以及如何使用正则表达式和 `DateTime` 对象。

#### 变量与数据类型简介

让我们从一个关于变量是什么的非常基础和简单的定义开始。

> 变量就是存储场所，是我们用来存储信息的内存空间。

你已经知道，运算符在所有编程语言中都是必要且基础的，但如果没有变量，运算符将毫无意义。我们将字符串、数字、其他函数的结果、实例等存储在内存中。要访问它们，你必须使用引用，也就是变量。变量是我们为计算机内存中存储数据的那部分所起的名字。

如果我们能够访问数据，就可以对其进行操作。如果我们把一个数字 5 存储在一个变量中，把另一个数字 2 存储在另一个变量中，我们就可以使用加法运算符来处理这些变量，并将其中包含的数字相加，从而得到一个结果。这个新结果可以存储在另一个变量中，以便在以后需要时使用。

Dart 还支持不同类型的数据来定义我们在程序中使用的众多变量。数据类型就像一种注解，你可以用它来了解变量中的值是数字、字符串还是其他数据类型，从而可以正确处理此数据类型。例如，你可以对数字进行减法或除法等数学运算，但不能对文本字符串进行此类运算。

Dart 使用数据类型来改善你的开发体验，在编写应用程序时提醒你注意错误。数据类型还有助于 Dart 将 Dart 代码转换为 JavaScript 代码。

让我们看一些使用变量的简单例子：

```dart
void main() {
  var variable1 = 5;
  var variable2 = 2;
  print(variable1+variable2); // 结果是 7
}
```

我们定义了两个没有指定数据类型的变量，然后将它们相加，并在屏幕上显示结果。

在下一个例子中，我们使用两个不同的变量，一个是 `String` 类型变量，另一个是 `num` 类型变量。我们将通过插值两个变量的内容来显示一条消息：

```dart
void main() {
  String variable1 = 'Welcome to Dart';
  num variable2 = 1.6;
  print('$variable1 $variable2'); // 结果是 "Welcome to Dart 1.6"
}
```

#### 变量定义

正如我们在前面的例子中看到的，在 Dart 中有两种定义变量的方法；第一种是使用关键字 `var` 后跟变量名。

```dart
void main() {
  var my_variable;
  var other_variable = 'This is the content of the variable';
}
```

你也可以在定义变量时指定其数据类型，如下所示：

```dart
void main() {
  double my_variable;
  String other_variable = 'This is the content of the variable';
}
```

因此，Dart 是一种可选类型的语言。如果你愿意，可以指定类型注解，也可以不指定，像在 JavaScript 中一样编写你的应用程序。

注意：使用数据类型注解对于维护应用程序很有用。编辑器和编译器使用数据类型在 `checked` 模式下为你提供帮助，在你编写代码时自动补全代码并提供警告或错误。如果禁用了 `checked` 模式，则类型注解将被忽略，不会产生错误或警告。

请注意，当你定义一个变量时，你可以指定其值，也可以不指定。在第一种情况下，变量没有被赋值，因此对于 Dart 来说，无论数据类型是什么，该值都是 `null`。在第二种情况下，变量被初始化为文本字符串 `“This is the contents of the variable.”`。

##### 变量类型：`final` 和 `const`

有两种修饰符可以改变变量的默认行为：`final` 和 `const`。编写代码时，你应判断某个变量在程序执行期间是否会发生变化。如果该变量永远不会改变，可以使用 `final` 或 `const` 来向 Dart 表明这些变量不会变化，而不是使用 `var`。示例如下：

```dart
void main() {
  final app_title = 'My first Dar application';
  final String app_subtitle = 'So cool!';
}
```

注意，当你用 `final` 定义变量时，可以选择添加数据类型注解。

`const` 和 `final` 有什么区别？被声明为 `final` 的变量只会被初始化一次。而被声明为 `const` 的变量在运行期间被视为常量。无论是全局作用域、局部作用域还是类成员，被声明为 `final` 的变量都会在第一次被使用时才初始化。这被称为**惰性初始化**，有助于加快应用程序的启动速度。

对于任何你想要在运行期间保持恒定的值，可以使用 `const`，后面跟上变量名及其值。我们来看一个例子。

我们将创建一个计算圆面积的小应用。如你所知，圆的面积可用公式 A = Π * r² 计算。圆周率 π 是一个数学常量，因此我们在 Dart 程序中将其定义为 `const`。

#### 如何创建你自己的运算符

开头我们提到过，Dart 允许你根据任何需要重写或重新定义运算符。让我们看一个例子，看看它有多么简单。

我们将创建一个 `Address` 类，用于存储一个人所居住的街道，并使用 `[+]` 运算符来获取完整的地址，包括街道、门牌号、楼层和城市，如下所示。

```dart
/// Address 类
class Address {
  /// 存储地址的实例变量。
  String _dir;

  /// 简单的类构造函数。
  Address(this._dir);

  /// 添加运算符，将我们的地址与更多信息连接起来。
  Address operator + (Address more_info) {
    return new Address("$_dir, $more_info");
  }

  /// 覆盖 Object.toString() 方法。
  String toString() => _dir;
}

void main() {
  var adrs = new Address("Main street");
  print(adrs); // Main street
  adrs += new Address("number 3, 4th floor, Madrid");
  print(adrs); // Main street, number 3, 4th floor, Madrid
}
```

在这个例子中，我们创建了自己的 `Address` 类，以便创建一个自定义的加法运算符。这个方法需要两个特殊条件。其一，它必须返回一个 `Address` 对象。其二，它必须需要一个 `Address` 对象作为参数。这是一个操作 `Address` 对象的运算符方法，用于将两个新的 `Address` 对象相加。

不要担心示例中的类定义、构造函数、覆盖等概念，只需查看 `Address operator +` 方法。

```dart
/// 添加运算符，将我们的地址与更多信息连接起来。
Address operator + (Address more_info) {
  return new Address("$_dir, $more_info");
}
```

并且，只需看看在 `main` 函数中，我们如何将两个不同的 `Address` 对象相加。

`adrs += new Address("number 3, 4th floor, Madrid");`

#### 总结

在本章中，我们学习了以下内容：

- Dart 运算符是什么
- Dart 表达式是什么
- 一些结合运算符和表达式的例子
- 如何创建你自己的运算符

#### 代码示例：运算符

```dart
void main() {
  var a;

  a = 15;
  print(a); // 15

  a *= 3;
  print(a); // 45

  a ∼/= 2;
  print(a); // 22

  a %= 3;
  print(a); // 1

  a += 14;
  print(a); // 15

  a -= 7;
  print(a); // 8

  a /= 2;
  print(a); // 4.0

  a = a.toInt();
  a <<= 2;
  print(a); // 16

  a >>= 1;
  print(a); // 8

  a &= 0;
  print(a); // 0

  a ^= 1;
  print(a); // 1

  a != 1;
  print(a); // 1
}
```

# Dart 数据类型

Dart 提供了多种数据类型可供使用，每种都有其特殊用途：

- Numbers（数值）
- Strings（字符串）
- Booleans（布尔值）
- Lists（列表，也称为数组）
- Maps（映射，在 Python 中称为字典）

在 Dart 中，每个变量都是对一个对象的引用。如你所知，Dart 是一门面向对象的语言，Dart 中的一切都是对象，即使是最基本的数据类型也不例外。对象是某个类的实例，我们将在后面讨论。

当你创建这个对象（即类的实例）时，会使用一个构造方法来初始化该对象及其类成员。Dart 的某些数据类型有自己的构造器；例如，要创建一个列表，你可以使用构造器 `new List()`。

但你也可以使用所谓的**字面量**来初始化这些特殊的数据类型。

```dart
void main() {
  var string = 'This is a string'; // 字符串对象
  var number = 15;                 // 数值对象
  var correct = true;              // 布尔对象
  var list = [1,2,3];              // 列表对象
  var map = {                      // 映射对象，键值对
    'name': 'Juan',                // name 的字符串对象
    'age': 29,                     // age 的数值对象
    'sick': false                  // sick 的布尔对象
  };
}
```

## 数值

在 Dart 中，数值可以是 `int` 或 `double`，它们都是 `num` 的子类型。赋予变量的整型或小数数值会将该变量定义为 `num` 类型。`num` 类型包含了你在处理数值时常用的大部分操作。如果在 `num` 中找不到某些数学运算，你可以在 Dart 的 `library:math` （后续会详细讨论）中找到，例如 `sin`、`cos`、`pow`、`min`、`max` 等。

`int` 是不带小数点的数值。

```dart
void main() {
  var number = 15;
  var other_number = 159763213;
  var hexadecimal_number = 0x3F;
}
```

`double` 是带小数点的数值。

```dart
void main() {
  var double_1 = 15.83;
  var double_2 = 159763213.764398216;
  var double_3 = 1.3e-5;
  var double_4 = -98.72;
}
```

### 在 Dart 中处理数值

我们来看看在 Dart 中处理数值时可以使用的一些方法。所有这些方法都位于 `dart:core` 中，这是 Dart 的主要库，提供了一套丰富的预定义函数。该库会自动导入到所有程序中。

这个库定义了三个基本类来处理 `num`、`int` 和 `double` 数据类型。`num` 类是 `int` 和 `double` 的超类，这意味着 `int` 和 `double` 继承了 `num` 类中的所有方法。

将字符串转换为数值：

```dart
int.parse('189'); // 返回 int 对象 189
double.parse('15.48'); // 返回 double 对象 15.48
```

这些解析方法自带错误处理机制，以防你无法解析和转换字符串为数值。示例如下：

```dart
var int_number = int.parse('15');
print(int_number);        // 显示 int 对象 15
print(int_number is int); // 显示 true

var error_int_number = int.parse('15€', onError: (_) {return null;});
print(error_int_number);        // 显示 null，因为无法解析该字符串
print(error_int_number is int); // 显示 false

var double_number = double.parse('15.42');
print(double_number);           // 显示 double 对象 15.42
print(double_number is double); // 显示 true
print(double_number is num);    // 显示 true

var error_double_number = double.parse('15.42€', (_) {return null;});
print(error_double_number); // 显示 null，因为无法解析该字符串
print(error_double_number is double); // 显示 false
```

`num.parse` 也同样有效，它会先尝试将字符串转换为整数，如果失败则尝试转换为小数，如果仍然失败，则会执行 `onError` 处理程序（如果已定义）。这些自带错误处理的方法在尝试收集用户信息并需要正确处理数据时非常有用。

如果你想把数值转换为字符串，可以使用 `toString()` 方法：

```dart
int num = 5;
String mystring = num.toString();
print(mystring); // 显示字符串对象 5
```

现在来看看 `num` 类中用于在 Dart 中处理数值的常用方法。从一个数值开始：

```dart
num number = -15.84;
```

通过这些方法，你可以判断一个数值是有限的、无限的、负数还是非数值（NaN）。该方法总会返回一个 `bool` 值：`True` 或 `False`：

```dart
print(number.isFinite);   // True
print(number.isInfinite); // False
print(number.isNegative); // True
print(number.isNaN);      // False
```

如果想了解一个数值的符号，可以使用以下方法：

```dart
print(number.sign); // -1.0
```

如果数值小于零，返回 -1.0；大于零，返回 +1.0；如果数值是 -0.0、0.0 或 NaN，则返回数值本身。

如果想获取一个数值的绝对值，使用以下代码：

```dart
print(number.abs()); // 15.84
```

看看如何向上取整到大于该数值的下一个整数：

```dart
print(number.ceil()); // -15
```

看看如何向下取整到小于该数值的前一个整数：

```dart
print(number.floor()); // -16
```

现在看看如何四舍五入到最接近的整数：

```dart
print(number.round()); // -16
```

现在返回整数部分，舍弃小数部分：

```dart
print(number.truncate()); // -15
```

所有这些方法都会返回一个整数数值，但对应的 `toDouble` 变体将返回这些相同操作的 double 数值，如下所示：

```dart
print(number.ceilToDouble());     // -15.0
print(number.floorToDouble());    // -16.0
print(number.roundToDouble());    // -16.0
print(number.truncateToDouble()); // -15.0
```

你也可以使用 `toInt` 将 double 数值转换为整数：

```dart
print(number.toInt()); // -15
```

并且你可以从数值中获取一个字符串，并指定小数部分的位数：

```dart
number = 3.14159265358979;
print(number.toStringAsExponential(6)); // 3.141593e+0
print(number.toStringAsFixed(4));       // 3.1416
print(number.toStringAsPrecision(2));   // 3.1
```

在最新版本的 Dart 中引入两种新方法：`remainder` 和 `clamp`。前者返回一个数被另一个数截断除法后的余数。后者将一个数限制在你指定的 `lowerlimit`（下限）和 `upperlimit`（上限）之间。

# Dart 数字与字符串处理

`int` 类包含我们已经学过的方法，还有一些其他方法：

```dart
int number = 18;
var result = 18.remainder(2.5);
print(result); // 显示 0.5
```

```dart
int number = 18;
print(number.clamp(1, 9));   // 9
print(number.clamp(10, 30)); // 18
print(number.clamp(18, 50)); // 18
```

要判断一个数是偶数还是奇数，请使用以下代码：

```dart
int number = 15;
print(number.isEven); // False
print(number.isOdd);  // True
```

你可以用以下代码获取整数在二进制表示中的位长度：

```dart
print(number.bitLength); // 4 - 二进制数 1111
```

你也可以将数字转换为指定进制表示的字符串对象，如下所示：

```dart
print(number.toRadixString(5));  // 30
print(number.toRadixString(2));  // 1111
print(number.toRadixString(16)); // f
```

`double` 类包含了我们已经学过的相同方法，唯一的区别在于使用常量来处理这种类型的数字：

```dart
static const double NAN = 0.0 / 0.0;
static const double INFINITY = 1.0 / 0.0;
static const double NEGATIVE_INFINITY = -INFINITY;
static const double MIN_POSITIVE = 5e-324;
static const double MAX_FINITE = 1.7976931348623157e+308;
```

`double` 数据类型具有传染性，这意味着当你对 `double` 数字执行运算时，结果将是 `double` 类型，如下所示：

```dart
int num1 = 15;
double num2 = 2.0;
print(num1 * num2); // 30.0
```

## dart:math 库

现在我们已经了解了用于处理数字的基本 Dart 类，让我们看看 `dart:math` 库，它允许你对数字进行高级数学计算。这个库提供了生成随机数、三角函数以及常用数学常量（如 `pi` 和 `e`）的功能。要在应用程序中使用这个库，你需要这样导入它：

```dart
import 'dart:math';
```

除了我们已经学过的 `dart:math` 函数之外，还有一些其他类允许你处理用于 2D 图形设计的二维位置和矩形表示。让我们看看一些 `dart:math` 方法。用于应用程序的数学常量，请看这里：

```dart
print(E);  // 2.718281828459045
print(PI); // 3.141592653589793
```

对于计算余弦、正弦、正切、反余弦、反正弦和反正切的三角函数，请使用以下代码：

```dart
var degrees = 30;
var radians = degrees * (PI / 180); // 0.5235987755982988
print(cos(radians)); // 0.8660254037844387
print(sin(radians)); // 0.49999999999999994
print(tan(radians)); // 0.5773502691896257
print(acos(radians)); // 1.0197267436954502
print(asin(radians)); // 0.5510695830994463
print(atan(radians)); // 0.48234790710102493
```

要计算平方根、指数函数、对数和幂，请使用以下代码：

```dart
print(sqrt(25)); // 5.0
print(exp(3)); // 20.085536923187668
print(log(10)); // 2.302585092994046
print(pow(2, 3)); // 8
```

它还包括计算两个数最小值和最大值的函数：

```dart
print(min(2, 8));   // 2
print(max(15, 10)); // 15
```

## 随机数

我们已经学习了可以使用 `dart:math` 完成的一些操作，但还有更多用法；其中之一是使用 `Random` 类处理随机数。

通过调用其构造函数来实例化一个 `Random` 类型的对象：

```dart
var rand = new Random();
```

然后你可以使用如下代码生成十个介于 1 和 100 之间的随机 `int` 数字：

```dart
for (var i = 0; i < 10; i++) {
  print(rand.nextInt(100));
}
```

这段代码可能返回一串数字，如下所示：

`40, 84, 35, 26, 58, 86, 77, 28, 68, 28`

使用以下代码，你将得到一个介于 0 和 1 之间的十个随机 `double` 数字列表：

```dart
for (var i = 0; i < 10; i++) {
  print(rand.nextDouble());
}
```

这个示例将返回一串数字，如下所示：

`0.35400081214332246, 0.2540705633345569, 0.15263890994501117, 0.265262387358984, 0.9386646648924302, 0.8545231577991513, 0.5948728139929099, 0.04713641533447943, 0.6284813334686553, 0.5992417288687604`

`Random` 还允许你生成随机的 `bool` 值：

```dart
for (var i = 0; i < 10; i++) {
  print(rand.nextBool());
}
```

这段简短的代码将返回一个值列表，如下所示：

`true, false, false, false, false, true, false, true, true, false`

## 字符串

Dart 字符串是 UTF-16 字符序列。要初始化一个字符串，你可以使用由双引号或单引号括起来的字面量，如下所示：

```dart
var str_1 = "Example of string enclosed in double quotes";
var str_2 = 'Example of string enclosed in single quotes';
// 你可以在一个引号内包含另一种引号。
var str_3 = 'This is a "string"';
// 你可以使用反斜杠转义引号。
var str_4 = 'Escaping \'single quotes\' inside single quotes';
```

Dart 支持字符串插值，这意味着你可以在字符串中使用 `$variableName` 或 `${expression}` 格式来包含另一个变量或表达式的值：

```dart
var my_number = 4000;
var str_1 = 'Dart is used for more than $my_number people!';
print(str_1); // Dart is used for more than 4000 people!
```

你还可以像在 Python 中那样，使用三单引号或三双引号定义多行字符串。在这些字符串中你也可以使用插值。请注意，开头的换行符会被去除；然而，三引号末尾的换行符是有效的（会显示一个空行）。请看这里：

```dart
var name = 'John';
var template = '''
<html>
<head>
   <tittle> Dart </tittle>
</head>
<body>
   <h1> Welcome to Dart $name !! </h1>
</body>
</html>
''';
```

稍后，我们将看到 `StringBuffer` 类以及它在连接字符串时的高效性。但如果你只需要进行简单的字符串连接，可以使用相邻的字符串字面量。不需要 `+` 号——使用它也是有效的，但不是必需的。

```dart
var address = 'Picasso Street, 12'
    'Postal Code: 28001'
    'Madrid'
    'Spain';
print(address); // Picasso Street, 12 Postal Code: 28001 Madrid Spain
```

### 字符串处理

在`dart:core`中，你可以找到之前学过的用于处理数字的类，此外，还能找到其他用于处理基本数据类型的实用类。接下来，你将了解如何使用字符串以及`dart:core`中`String`类提供的各种方法。

需要谨记的是，字符串是不可变的——你无法直接修改一个字符串，但可以对字符串执行操作并将结果赋值给另一个字符串。示例如下：

```dart
var my_string = 'Welcome to Dart';
var new_string = my_string.substring(11, 15);
print(new_string); // Dart
```

在内部，字符串以字符列表的形式工作，因此你可以访问字符串中的特定位置，并通过操作符`[`和`]`获取该位置的字符：

```dart
var my_string = 'Welcome to Dart';
print(my_string[0]); // W
```

字符串是字符序列（使用 UTF16 编码），因此你可以获取该位置字符的编码：

```dart
print(my_string.codeUnitAt(0)); // 87
```

你还可以获取字符串中所有字符的编码：

```dart
print(my_string.codeUnits); // [87, 101, 108, 99, 111, 109, 101, 32, 116, 111, 32, 68, 97, 114, 116]
```

通过以下方法可以获取字符串的长度：

```dart
print(my_string.length); // 15
```

你可以判断字符串是否以特定字符结尾、是否以另一个字符串结尾，或者是否以正则表达式结尾。`endsWith`、`startsWith`、`split`、`replace`、`contains`、`lastIndexOf`和`indexOf`方法允许将简单字符串或正则表达式作为参数传入：

```dart
print(my_string.endsWith('t'));   // True
print(my_string.endsWith('bye')); // False
print(my_string.startsWith('Wel'));               // True
print(my_string.contains(new RegExp(r'\bto\b'))); // True
print(my_string.contains(new RegExp(r'[0-9]')));  // False
```

你可以通过以下方式查找字符串或特定字符的位置：

```dart
print(my_string.indexOf('Dart')); // 11
print(my_string.indexOf('hello')); // -1
print(my_string.lastIndexOf('a')); // 12
```

你还可以判断字符串是否为空：

```dart
print(my_string.isEmpty);    // False
print(my_string.isNotEmpty); // True
```

你可以使用以下方法仅获取字符串的一个片段。也可以指定可选的结束索引参数：

```dart
print(my_string.substring(11));     // Dart
print(my_string.substring(11, 13)); // Da
```

你还可以使用`trim()`移除首尾的空白字符：

```dart
var my_string2 = 'Dart';
print(my_string2.trim()); // Dart
```

随着 Dart 1.4 的发布，`String`类新增了两个修剪方法：`trimLeft()`和`trimRight()`。前者返回去除开头空白字符后的字符串，后者返回去除结尾空白字符后的字符串。示例如下：

```dart
print(my_string2.trimLeft());   // Dart
print(my_string2.trimRight());  // Dart
```

在处理字符串时，你可能需要用指定数量的字符（如零或空格）来填充它们，以达到理想的格式。Dart 提供了`padLeft()`和`padRight()`方法来完成这些任务。`padLeft()`方法会将你指定的字符（默认为空格）重复添加到字符串前面，直到字符串长度达到指定的宽度。示例如下：

```dart
var str_num = '12';
print(str_num.padLeft(5, '0')); // 00012
str_num = '37546';
print(str_num.padLeft(5, '0')); // 37546
```

另一方面，使用`padRight()`可以在字符串后面追加字符（默认为空格）：

```dart
var name = 'Moises';
var age = '30';
var row = '| ${name.padRight(20, '_')}${age.padRight(5,'_')} |';
print(row); // | Moises______________30___ |
```

通过以下方法，你可以判断字符串是否包含特定字符或其他字符串。你还可以替换给定字符串中的第一次出现或所有出现。你也可以根据某个字符或字符串对字符串进行拆分。示例如下：

```dart
print(my_string.contains('hello')); // False
print(my_string.contains('Dart')); // True
print(my_string.replaceFirst('to', 'to the amazing')); // Welcome to the amazing Dart
print(my_string.replaceAll('e', '3')); // W3lcom3 to Dart
print(my_string.split('e')); // [W, lcom,  to Dart]
```

将字符串转换为小写或大写的方法如下：

```dart
print(my_string.toLowerCase()); // welcome to dart
print(my_string.toUpperCase()); // WELCOME TO DART
```

现在我们已经了解了`dart:core`中`String`类的方法，接下来要向你展示`StringBuffer`类的巨大潜力。正如我们之前提到的，`StringBuffer`是一个非常高效的字符串拼接实现。

要创建一个新的`StringBuffer`，需要调用其构造函数：

```dart
StringBuffer result = new StringBuffer();
```

创建对象后，你可以使用`write`方法向`StringBuffer`中写入内容。当需要显示`StringBuffer`对象的内容时，可以使用`.toString()`方法。在下面的示例中，由于`print`语句会自动调用`toString`方法，因此无需显式调用：

```dart
result.write('Welcome');
result.write('to');
result.write('Dart');
print(result); // Welcome to Dart
```

你甚至可以使用`writeln()`方法写入换行：

```dart
result.writeln(); // 此方法会在字符串缓冲区末尾添加新行
result.write('version 1.7');
print(result.toString()); // Welcome to Dart
// version 1.7
```

你可以获取字符串缓冲区的大小，并判断其是否为空：

```dart
print(result.length);     // 27
print(result.isEmpty);    // False
print(result.isNotEmpty); // True
```

你还可以使用`writeAll`方法将字符串列表(`List<string>`)写入字符串缓冲区对象：

```dart
result.writeAll(['. the ', 'new ', 'programming ', 'language']);
print(result.toString()); // Welcome to Dart
// version 1.7. the new programming language
```

要清空`StringBuffer`对象，可以使用`clear()`方法：

```dart
print(result..clear());   // '' [空字符串]
```

## 正则表达式

我们已经学习了如何使用字符串和 `StringBuffer`。在之前的示例中，我们了解到有些方法可以接受字符串、字符或正则表达式。为了在 Dart 中使用正则表达式，`dart:core` 包含了 `RegExp` 类。Dart 的正则表达式语法和语义与 JavaScript 相同。

`提示`：请参阅 JavaScript 正则表达式规范 [`http://www.ecma-international.org/ecma-262/5.1/#sec-15.10`](http://www.ecma-international.org/ecma-262/5.1/#sec-15.10)

#### 方括号

方括号用于搜索一组字符。请参见表 13-1。

**表 13-1.** 方括号

| `[` `[abc]` `]` | 搜索方括号内指定的任意字符。可以使用连字符指定字母范围，例如 `[A-Z]`。 |
| `[` `[^abc]` `]` | 搜索不在方括号内指定的任意字符。 |
| `[` `[0-9]` `]` | 搜索方括号内指定的任意数字。 |
| `[` `[⁰-9]` `]` | 搜索不在方括号内指定的任意数字。 |
| `(` `[x&#124;y]` `)` | 搜索任意指定的备选模式。 |

#### 元字符

正则表达式使用一些特殊字符进行搜索。请参见表格 13-2。

**表 13-2.** 元字符

| `.` | 匹配除行终止符或换行符之外的任意字符 |
| `\w` | 匹配一个字母。 |
| `\W` | 匹配一个非单词字符。 |
| `\d` | 匹配数字。 |
| `\D` | 匹配非数字字符。 |
| `\s` | 匹配空白字符。 |
| `\S` | 匹配非空白字符。 |
| `\b` | 匹配单词边界。 |
| `\B` | 匹配非单词边界。 |
| `\0` | 匹配 NUL 字符。 |
| `\n` | 匹配换行符。 |
| `\f` | 匹配换页符。 |
| `\r` | 匹配回车符。 |
| `\t` | 匹配制表符。 |
| `\v` | 匹配垂直制表符。 |
| `\xxx` | 匹配由八进制数 `xxx` 指定的字符。 |
| `\xdd` | 匹配由十六进制数 `dd` 指定的字符。 |
| `\uxxxx` | 匹配由十六进制数 `xxxx` 指定的 Unicode 字符。 |

例如，要在字符串中搜索数字，可以使用如下正则表达式：

```dart
var text = 'Welcome to Dart';
var re = new RegExp(r'\d+');
print(re.hasMatch(text)); // False
text = 'Welcome to Dart 1.7';
print(re.hasMatch(text)); // True
```

`RegExp` 类的构造函数允许您创建一个新的正则表达式，并决定是否要让它区分大小写或支持跨行搜索。

```dart
var re = new RegExp('e');
```

在此示例文本中，您可以看到 `RegExp` 对象的处理方式：

```dart
var mytext = 'Welcome Dart';
```

您可以使用 `hasMatch` 方法找出正则表达式在文本中是否有匹配：

```dart
print(re.hasMatch(mytext)); // True
```

`stringMatch` 方法将返回第一个匹配项：

```dart
print(re.stringMatch(mytext)); // e
```

而 `allMatches` 允许您处理所有找到的匹配项。在此特定示例中，我们将遍历所有匹配项；我们展示了字符串中的起始索引和结束索引：

```dart
re.allMatches(mytext).forEach((m) {
  print(m.start);
  print(m.end);
}); // 1, 2
    // 6, 7
```

以下这些方法会告诉您正则表达式的模式、是否支持多行以及是否区分大小写：

```dart
print(re.pattern);         // 'e'
print(re.isMultiLine);     // False
print(re.isCaseSensitive); // True
```

### 布尔值

使用 `bool` 数据类型定义为布尔型的变量通常表示在两个语句之间有所不同的变量：真或假。在 Dart 中，布尔变量使用字面量 `true` 或 `false` 定义。

```dart
var my_bool = true;
bool other_bool = false;
```

`注意：` Dart 仅将 `true` 值视为 `bool` 变量的真值；其他所有内容都被解释为 `false`（这与 JavaScript 中的情况相反）。

在您使用 Dart 时应记住这一点，因为您将被迫检查您期望的值。以下是在非布尔值上使用条件表达式的示例。

```dart
var name = 'Juan';
if(name) {
  print(name);
}
```

如果您使用这样的代码，将会出现一个 Dart 错误，显示 `String` 类型的变量不是用于条件表达式的 `Bool` 子类型。发生此错误是因为 `name` 变量是一个字符串；如果此变量是 `bool` 变量，则此类条件表达式将在无错误的情况下求值。然而，这类条件表达式在 JavaScript 中非常常见，并且运行完美。

您可以更改该示例如下运行：

```dart
var name = 'Juan';
if(name != null && name.isNotEmpty) {
  print(name);
}
```

#### 使用布尔值

在 `dart:core` 中，您可以找到 `bool` 类，当您想处理布尔值时将用到它。这个类没有像 `int`、`num` 或 `string` 类那样的方法。实际上，这些数据类型常用于条件表达式中，以确定是否执行特定的代码块。`bool` 类唯一的方法是 `toString()` 方法，它返回一个包含布尔变量值的字符串对象。请参见以下内容：

```dart
bool done = false;
if(done) {
  print(' 干得好，你已经完成了！');
} else {
  print(' 抱歉，但你得继续努力！');
}
print(done.toString()); // "false"
```

## 列表

所有编程语言中最常用的数据结构之一就是列表。在其他语言中，你称它们为数组。在 Dart 中，数组是对象的集合，被称为列表。如你所见，你可以使用方括号和逗号分隔值，通过字面量来初始化一个 `list` 类型的变量。请看这里：

```dart
main() {
  var people = ['Patricia', 'Moises'];
  List pets = ['Benchara', 'Erik', 'Lily'];
  List empty_list = new List();

  // 向空列表添加元素。
  empty_list.add('First element');
  empty_list.add(28);

  print(people);     // [Patricia, Moises]
  print(pets);       // [Benchara, Erik, Lily]
  print(empty_list); // [First element, 28]
}
```

在此示例中，你可以看到如何通过字面量或使用构造函数 `new List()` 来创建和初始化一个列表。我们添加了 `add()` 方法，以便您了解如何向列表中添加任何类型的元素。此外，你还可以嵌套列表，这意味着一个列表内可以包含另一个列表或其他数据类型。

如你所知，Dart 拥有可选类型系统，但如果你只想限定列表中值的类型，你可以使用尖括号和数据类型来实现，如下例所示：

```dart
main() {
  List<int> numbers_list = [1, 2, 3, 4, 5];
  List<String> names_list = ['Peter', 'John', 'Mary'];
}
```

### 使用 List 类

现在让我们来看看 `dart:core` 中 `List` 类提供的全部方法，该类有四个不同的构造函数，可用于创建 Dart 列表。

默认构造函数允许你创建一个不含元素的列表，并且无需指定列表大小：

```dart
var empty_list = new List();
```

```dart
print(empty_list); // []
```

你也可以定义一个固定大小的列表：

```dart
var empty_list_2_elements = new List(2);
```

```dart
print(empty_list_2_elements); // [null, null]
```

你可以创建一个固定大小的列表，并同时用某个值、数字、字符串或映射对其进行初始化；例如：

# Dart 列表操作指南

## 列表的创建

你可以使用 `List.filled` 构造函数创建一个固定长度的列表，并用特定值填充它。

```dart
var my_filled_list_num = new List.filled(3, 0);
var my_filled_list_str = new List.filled(3, 'A');
var my_filled_list_map = new List.filled(3, {});
```

```dart
print(my_filled_list_num); // [0, 0, 0]
print(my_filled_list_str); // [A, A, A]
print(my_filled_list_map); // [{}, {}, {}]
```

你可以使用 `List.from` 构造函数，从另一个列表创建一个新列表。该构造函数带有一个参数，用于创建固定长度或可变长度的列表，从而决定列表是否可以增长：

```dart
var my_list_from_another = new List.from(my_filled_list_str, growable:true);
```

```dart
print(my_list_from_another); // [A, A, A]
my_list_from_another.add('B');
print(my_list_from_another); // [A, A, A, B]
```

最后，你可以使用 `List.generate` 构造函数方法，通过一个迭代器并确保满足某些条件，从另一个列表创建新列表。传递给 `generate` 构造函数的方法会接收元素在列表中的索引。请看示例列表：

```dart
var other_list = ['/etc/', '/home/pi/'];
```

由此，你可以使用第一个列表的元素，并用反斜杠分隔它们，来创建一个新列表：

```dart
var my_iterator_list_1 = new List.generate(other_list.length, (e) {
  return other_list[e].split('/');
}, growable: true);
```

```dart
print(my_iterator_list_1); // [[, etc, ], [, home, pi, ]]
```

或者，你可以创建一个新列表，用反斜杠分隔每个元素，并丢弃空元素：

```dart
var my_iterator_list_2 = new List.generate(other_list.length, (e) {
  return other_list[e].split('/').where((e) => e != '').toList();
}, growable: true);
```

```dart
print(my_iterator_list_2); // [[etc], [home, pi]]
```

## 列表管理操作

除了构造函数之外，Dart 中还有其他处理列表的方法。我们将通过一个简单列表的示例来讲解列表管理的操作方法，如下所示：

```dart
var my_list = [1, 2, 3];
```

### 访问与修改

此方法显示列表的长度，即列表包含的元素个数：

```dart
print(my_list.length); // 3
```

你也可以按如下方式更改列表的长度：

```dart
my_list.length = 5;
print(my_list.length); // 5
```

如果你想要访问特定位置并获取其值，可以使用方括号指明索引：

```dart
print(my_list[1]); // 2
```

使用方括号，你还可以向这些位置赋值：

```dart
my_list[3] = 4;
my_list[4] = 5;
print(my_list); // [1, 2, 3, 4, 5]
```

### 添加与删除

或者，你可以使用 `add()` 方法向列表添加元素。如果列表是不可扩展的，`add()` 方法会抛出错误。

```dart
my_list.add(6);
print(my_list); // [1, 2, 3, 4, 5, 6]
```

还有一个方法可以将一个列表添加到另一个列表中：

```dart
my_list.addAll([7, 8, 9]);
print(my_list); // [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

要从列表中删除某个特定值，你可以使用 `remove` 方法，并指明要删除的元素。请注意，我们指定的是要移除的元素，而不是该元素的索引或位置：

```dart
my_list.remove(6);
print(my_list); // [9, 3, 5, 5, 5, 3, 3, 5, 1, 2, 4, 9]
```

你也可以使用 `removeAt` 删除给定位置的元素：

```dart
my_list.removeAt(0);
print(my_list); // [3, 5, 5, 5, 3, 3, 5, 1, 2, 4, 9]
```

你可以使用 `removeLast` 删除列表的最后一个元素。

### 查找与排序

你可以使用 `reversed` 方法反转列表：

```dart
print(my_list.reversed); // (9, 8, 7, 6, 5, 4, 3, 2, 1)
```

下一个方法允许你对列表进行排序：

```dart
my_list.sort();
print(my_list); // [1, 2, 3, 4, 5, 6, 7, 8, 9]
```

`sort()` 方法可以接受一个函数，用于手动比较值以确定排序顺序。让我们看一个例子。我们有这个包含应用名称和版本的列表：

```dart
List apps = [
  {'name': 'WordPress', 'version': 4},
  {'name': 'SourceTree', 'version': 2},
  {'name': 'Google Chrome', 'version': 38},
  {'name': 'Safari', 'version': 8},
];
```

```dart
apps.forEach((a) => print(a['name'])); // WordPress
// SourceTree
// Google Chrome
// Safari
```

我们可以使用这个 `compare` 函数，按名称升序对它们进行排序：

```dart
// 按应用名称升序排序
var compare = (a, b) => a['name'].compareTo(b['name']);
apps.sort(compare);
apps.forEach((a) => print(a['name'])); // Google Chrome
// Safari
// SourceTree
// WordPress
```

现在，我们使用另一个 `compare` 函数，按版本号降序排列它们：

```dart
// 按应用版本降序排序
compare = (b, a) => a['version'].compareTo(b['version']);
apps.sort(compare);
apps.forEach((a) => print(a['name'])); // Google Chrome
// Safari
// WordPress
// SourceTree
```

你还可以使用 `shuffle()` 方法随机打乱列表元素：

```dart
my_list.shuffle();
print(my_list); // [3, 6, 8, 7, 5, 1, 2, 4, 9]
```

现在，假设你已列出这些值：

```dart
my_list = [3, 6, 8, 7, 5, 1, 2, 4, 9];
```

使用以下方法可以找到元素 `7` 的位置。如果找不到该元素，它将返回 `-1`：

```dart
print(my_list.indexOf(7)); // 3
```

你可以使用 `lastIndexOf()` 获取某个元素的最后位置，如果不存在则返回 `-1`：

```dart
print(my_list.lastIndexOf('Z')); // -1
```

### 插入与替换

`insert()` 方法允许你在特定位置插入一个值。在此示例中，我们在位置 `0` 插入值 `9`：

```dart
my_list.insert(0, 9);
print(my_list); // [9, 3, 6, 8, 7, 5, 1, 2, 4, 9];
```

你还可以使用 `insertAll` 方法将一个值列表插入到另一个列表中，并将这些值放置在某个特定位置：

```dart
my_list.insertAll(5, [3, 3, 3]);
print(my_list); // [9, 3, 6, 8, 7, 3, 3, 3, 5, 1, 2, 4, 9]
```

前面两种方法还会通过扩展列表的大小来让你向列表中插入内容。

以下方法 `setAll` 允许你替换列表中某个特定位置的值：

```dart
my_list.setAll(3, [5, 5, 5]);
print(my_list); // [9, 3, 6, 5, 5, 5, 3, 3, 5, 1, 2, 4, 9]
```

## 关于 `Iterable`

我们之前看到的方法是 Dart 在 `dart:core` 中为 `List` 类定义的内置方法，但是当处理列表或集合时，还有更多方法可用，因为 `List` 和 `Set` 实现了 `Iterable` 接口。这个接口非常重要，因为它也被 `dart:collection` 中的类实现。

`Iterable` 是一个对象，它使用迭代器，允许一次处理一个对象。换句话说，它允许你在对象上使用 `for-in` 循环进行迭代，然后对它们执行某些操作。下面是一些使用 `for-in` 循环的 `Iterable` 示例：

```dart
var my_list = [1, 2, 3];

for(var my_element in my_list) {
  print(my_element); // 1
                     // 2
                     // 3
}

Set my_set = new Set.from([true, false]);

for(var value in my_set) {
  print(value); // true
                // false
}

var my_map = {'1': 'one',
              '2': 'two',
              '3': 'three'};

for(var my_element in my_map.values) {
  print(my_element); // one
                     // two
                     // three
}
```

让我们看看可用于处理此类对象的所有方法。使用 `map` 方法，你可以获得一个新的可迭代对象，其中每个可迭代元素都被 `map` 中执行的函数的结果替换：

```dart
var dicc = {'1': 'one',
            '2': 'two',
            '3': 'three'};

dicc.keys.toList().forEach((k) {
  print('${k} :: String? ${k is String} :: Int? ${k is int}');
});
```

对于字典中的每个键，它将显示以下结果：

```
// 1 :: String? true :: Int? false
// 2 :: String? true :: Int? false
// 3 :: String? true :: Int? false
```

现在，让我们将这个键为字符串的映射转换为一个键为 `int` 的新映射：

```dart
var keys = dicc.keys.map((key) => int.parse(key));
dicc = new Map.fromIterables(keys, dicc.values);

dicc.keys.toList().forEach((k) {
  print('${k} :: String? ${k is String} :: Int? ${k is int}');
});
```

`Map.fromIterables(keys, dicc.values)` 方法将按预期工作，因为 Dart 的默认映射是 `LinkedHasMap`，它保证了值的顺序。对于映射的每个键，你将看到以下结果：

```
// 1 :: String? false :: Int? true
// 2 :: String? false :: Int? true
// 3 :: String? false :: Int? true
```

你可以使用 `where` 方法获取满足特定条件的那些元素的新 `Iterable`：

```dart
var dicc = {'1': 'one',
            '2': 'two',
            '3': 'three'};

var odd = dicc.keys.where((e) => int.parse(e).isOdd);
print(odd); // (1, 3)
```

`expand` 方法允许你从初始 `Iterable` 的元素创建一个新的 `Iterable`，根据函数的结果将每个元素扩展为零个或多个元素。参见此处：

```dart
var queryString = 'arg1=value1&arg2=value2&arg3=value3';
var arguments = queryString.split('&');
print(arguments); // [arg1=value1, arg2=value2, arg3=value3]

arguments = arguments.expand((String arg) => arg.split('=')).toList();
print(arguments); // [arg1, value1, arg2, value2, arg3, value3]
```

如果你需要检查一个可迭代对象是否包含某个特定元素，可以使用 `contains` 方法：

```dart
var dicc = {'1': 'one',
            '2': 'two',
            '3': 'three'};

print(dicc.values.contains(4));       // false
print(dicc.values.contains('two'));   // true
```

你也可以遍历每个元素并使用 `forEach` 应用特定函数：

```dart
dicc.keys.forEach((key) {
  key = int.parse(key);
  print(key); // 1
              // 2
              // 3
});
```

`reduce` 方法允许你通过遍历元素并使用给定的函数组合它们，将数据集缩减为单个值：

```dart
my_list.removeLast();
print(my_list); // [3, 5, 5, 5, 3, 3, 5, 1, 2, 4]
```

处理列表时，你可以使用 `removeWhere` 方法删除特定元素，并定义删除元素必须满足的条件：

```dart
my_list.removeWhere((e) => e==5);
print(my_list); // [3, 3, 3, 1, 2, 4]
```

另一方面，通过使用 `retainWhere` 方法，你可以获取满足定义条件的元素：

```dart
my_list.retainWhere((e) => e!=3);
print(my_list); // [1, 2, 4]
```

你可以通过指定索引范围来保留列表的特定部分。子列表的结束索引是可选的；如果未指定，它将提供从起始索引到列表末尾所有内容的一个子列表：

```dart
print(my_list.sublist(1, 2)); // [2]
```

`getRange` 方法将返回一个可迭代对象，让你处理索引 `from-to` 范围内指定的元素。请注意，在此方法中，与上一个方法一样，最终索引被排除在返回的范围之外：

```dart
print(my_list.getRange(0, 2)); // (1, 2)
```

`setRange` 允许你将可迭代对象的值复制到 `from-to` 范围内。如果你还指定了最后一个参数（`skipCount`），这些值将被跳过：

```dart
print(my_list); // [1, 2, 4]
var my_list2= [7, 8, 9, 6];
my_list.setRange(1, 2, my_list2, 2);
print(my_list); // [1, 9, 4]
```

使用 `removeRange` 方法删除 `from-to` 范围内的元素：

```dart
my_list.removeRange(1, 2);
print(my_list); // [1, 4]
```

使用指定的值设置 `from-to` 范围内的值，如下所示：

```dart
my_list.fillRange(1, 2, 2);
print(my_list); // [1, 2]
```

删除 `from-to` 范围内的值，并插入给定的值，如下所示：

```dart
my_list.replaceRange(1, 2, [7, 8, 9]);
print(my_list); // [1, 7, 8, 9]
```

此外，你可以将列表转换为字典，其中键是连续的数字，`Map` 的值是列表的元素，如下所示：

```dart
var my_map = my_list.asMap();
print(my_map.keys); // (0, 1, 2, 3)
print(my_map.values); // (1, 7, 8, 9)
```

如果你想清空列表，可以使用 `clear`：

```dart
my_list.clear();
print(my_list); // []
```

## 可迭代对象（Iterable）

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three'};

var keys_sum = dicc.keys.reduce((total, element) => total + element);
print(keys_sum); // 6
```

有一个类似的方法也允许你初始化变量，以便将结果存储到指定值。

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three'};

var keys_sum = dicc.keys.fold(45, (total, element) => total + element);
print(keys_sum); // 51
```

如果 `Iterable` 的所有元素（`every`）都满足某个条件，你可以得到一个布尔值：

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three'};

var keys = dicc.keys.every((e) => e.isEven);
print(keys); // false

keys = dicc.keys.every((e) => e is int);
print(keys); // true
```

另一种方法允许你获取布尔值 `true` 或 `false`，如果 `Iterable` 的任意元素（`any`）满足某个条件：

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three'};

var keys = dicc.keys.any((key) => key.isOdd);
print(keys); // true

keys = dicc.keys.any((key) => key.isEven);
print(keys); // true
```

使用 `join` 方法，你可以将每个元素转换为字符串，并使用指定的分隔符连接所有可迭代元素，如下所示：

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three'};

var keys = dicc.keys.join("--");
print(keys); // 1--2--3
```

你可以分别使用 `.toList()` 和 `.toSet()` 方法将可迭代对象转换为列表或集合：

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three'};

print(dicc.keys.toList()); // [1, 2, 3]
print(dicc.keys.toSet());  // {1, 2, 3}
```

你可以查找可迭代对象的长度以及它是否为空：

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three'};

print(dicc.keys.length);      // 3
print(dicc.keys.isEmpty);     // false
print(dicc.keys.isNotEmpty);  // true
```

要获取第一个和最后一个元素，你可以分别使用 `first` 和 `last` 方法。如果你只需要获取可迭代对象中包含的一个元素，可以使用 `single` 方法。如果可迭代对象为空或包含多个元素，该方法将引发异常：

```dart
print(dicc.keys.first);   // 1
print(dicc.keys.last);    // 3
print(dicc.keys.single);  // Bad state: More than one element
```

在此处查看如何使用 `elementAt` 方法访问可迭代对象并获取指定位置的特定元素：

```dart
print(dicc.values.elementAt(1)); // two
```

使用 `take` 方法，你可以检索指定数量的元素：

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three'};

print(dicc.values.take(2)); // (one, two)
```

你可以使用 `takeWhile` 检索一定数量的项目，这需要指定一个条件。当条件不再满足时，此方法将停止。请参见下文：

```dart
print(dicc.keys.takeWhile((k) => k.isEven)); // ()
print(dicc.keys.takeWhile((k) => k.isOdd));  // (1)
```

你可以保留对象的某些元素，但也可以丢弃某些元素：

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three',
            4: 'four'};

print(dicc.values.skip(2));                    // (three, four)
print(dicc.keys.skipWhile((k) => k.isEven));   // (1, 2, 3, 4)
print(dicc.keys.skipWhile((k) => k.isOdd));    // (2, 3, 4)
```

最后，你可以使用以下方法保留满足特定条件的第一个、最后一个和唯一元素：

```dart
var dicc = {1: 'one',
            2: 'two',
            3: 'three'};

print(dicc.keys.firstWhere((k) => k.isOdd));    // 1
print(dicc.keys.lastWhere((k) => k.isOdd));     // 3
print(dicc.keys.singleWhere((k) => k.isEven));  // 2
```

## 集合（Set）

我们来探讨一下`Set`数据类型，它可以让你像操作列表一样来处理数据集。集合的主要特点如下：

-   不允许存储重复的元素，以及
-   是无序的

集合继承自可迭代对象，并拥有上一节刚学过的所有方法。下面来看一些集合的示例及其使用方法。

要创建一个新集合，我们可以使用其任一构造函数，例如 `new Set()` 或 `Set.from()`。

```dart
var con = new Set();
con.addAll([1, 1, 2, 3]);
print(con); // {1, 2, 3}

con = new Set.from([1, 1, 2, 2, 3, 3, 4]);
print(con); // {1, 2, 3, 4}
```

> **注意：** 创建集合时，重复的条目会自动消失。

在处理集合时，你可以使用`contains`方法检查集合是否包含某个特定元素，或者使用`containsAll`检查是否包含一组元素：

```dart
print(con.contains(1)); // true
print(con.contains(5)); // false
print(con.containsAll([2, 3])); // true
```

你可以查找特定值，如果该值在集合中，`Set`类将返回找到的元素，如果未找到则返回`null`。如下所示：

```dart
print(con.lookup(9)); // null
print(con.lookup(4)); // 4
```

要向集合中添加元素，可以使用`add`或`addAll`方法。它们的工作方式与我们之前在列表中学到的相同。如下所示：

```dart
con.add(5);
print(con); // {1, 2, 3, 4, 5}

con.addAll([6, 7, 8, 9]);
print(con); // {1, 2, 3, 4, 5, 6, 7, 8, 9}
```

要从集合中移除元素，可以使用以下方法。你可以删除单个元素、多个元素，或删除满足特定条件的元素。

```dart
con.remove(9);
print(con); // {1, 2, 3, 4, 5, 6, 7, 8}

con.removeAll([8, 7, 6]);
print(con); // {1, 2, 3, 4, 5}

con.removeWhere((e) => e==5);
print(con); // {1, 2, 3, 4}
```

你可以使用`retainAll`，后跟一个`Iterable`，只保留集合中的部分元素；也可以使用`retainWhere`，后跟一个条件，从而得到一个仅包含指定元素的新集合：

```
con.retainAll([1,2,3]);
print(con); // {1, 2, 3}

con.retainWhere((e) => e.isOdd);
print(con); // {1, 3}
```

最后，该类提供了处理数据集所必需的`intersection`（交集）、`union`（并集）和`difference`（差集）方法：

```
var con = new Set.from([1, 3]);
var con2 = new Set.from([3, 4]);

print(con.intersection(con2)); // {3}
print(con.union(con2));        // {1, 3, 4}
print(con.difference(con2));   // {1}
```

#### 映射（Map）

`Map`是一个将`键`和`值`关联起来的对象；如果你熟悉 Python，对此应该不陌生，因为它类似于 Python 的字典，并且与 JavaScript 的对象也非常相似。

在这种情况下，映射可以通过字符串字面量或使用构造函数`new Map()`来定义。如果你使用字符串字面量进行初始化，`键`和`值`可以是任何数据类型（包括列表或其他映射）。让我们看一个示例：

```
var literal_map = {
  1: 'values',
  'key': 12,
  true: 'true',
  'false': false,
  12.45: 12,
  [1, 2]: [1, 2],
  {1: 'one'}: {2: 'two'}
};
```

让我们看看如何向映射添加更多的键值对：

```
var p1 = {
  'name': 'John',
  'age': 29
};

// 你可以这样向映射添加键值对。
p1['surname'] = 'Smith';

Map p2 = new Map();
p2['name'] = 'Peter';
p2['age'] = 32;

Map results = new Map();
results[1] = 'Ranked first 1500 points';
results[2] = 'Ranked second 990 points';
results[3] = 'Ranked third 786 points';

// 访问映射的键。
print(p1['name']);    // John
print(p1['surname']); // Smith
print(p2['old']);     // 32
print(p2[surname]);   // null
```

你可以在应用程序中的任何时候向映射添加更多键，并且如果你尝试访问映射中未定义的属性，Dart 会返回`null`。

与列表一样，你可以使用尖括号指定`键`值和`映射`值的数据类型：

```
Map<String, double> champions = {
  'Sebastian Vettel': 397.0,
  'Fernando Alonso': 242.0,
  'Mark Webber': 199.0
};

Map<int, List> positions = {
  1: [1, 3, 4, 1, 7, 8],
  2: [4, 13, 1, 2, 4, 5],
  3: [7, 8, 9, 10, 2, 4]
}
```

`Map`类包含多种操作方法，其中一些你应该已经了解。现在我们来逐一介绍。

除了我们刚刚讨论过的构造方法外，`Map`类还有一些构造函数，可以通过其他映射或可迭代对象来创建新映射。如下所示：

```
var p1 = {
  'nombre': 'John',
  'age': 29
};

var p2 = new Map.from(p1);
p2['age'] = 32;
print(p1);
print(p2);

var my_list = ['one', 'two', 'three', 'four'];
var my_map = new Map.fromIterable(my_list,
    key: (item) => item.toString().length,
    value: (item) => item);
print(my_map); // {3: two, 5: three, 4: four}

var keys = [1, 2, 3];
var values = ['one', 'two', 'three'];
var my_map2 = new Map.fromIterables(keys, values);
print(my_map2); // {1: one, 2: two, 3: three}
```

你可以使用以下方法查看映射是否包含特定的键或值。

```
var my_map = {1: 'one', 2: 'two', 3: 'three'};
print(my_map.containsKey('7')); // false
print(my_map.containsKey(2));   // true
print(my_map.containsValue('7'));     // false
print(my_map.containsValue('three')); // true
```

`Map`类有一个方法，用于在键不存在于对象中时添加该键；这个方法会同时关联一个值：

```
my_map.putIfAbsent(4, () => 'four');
print(my_map); // {1: one, 2: two, 3: three, 4: four}
```

它还允许你使用`addAll`方法添加其他键值对：

```
my_map.addAll({5: 'five', 6: 'six'});
print(my_map); // {1: one, 2: two, 3: three, 4: four, 5: five, 6: six}
```

你可以使用`remove`从`map`对象中删除一个键。该键及其关联的值都会被移除。请注意，你必须指明要删除的键，而不是索引、位置或元素。

```
my_map.remove(5);
print(my_map); // {1: one, 2: two, 3: three, 4: four, 6: six}
```

你还可以使用`forEach`对每个键值对应用一个函数：

```
my_map.forEach((k, v) {
  print('Key ${k} = ${v}'); // Key 1 = one
  // Key 2 = two
  // Key 3 = three
  // Key 4 = four
  // Key 6 = six
});
```

`Map`类中有几种方法可以用于获取对象的键和值、键值对的数量，以及判断映射是否为空：

```
print(my_map.keys);       // (1, 2, 3, 4, 6)
print(my_map.values);     // (one, two, three, four, six)
print(my_map.length);     // 5
print(my_map.isEmpty);    // false
print(my_map.isNotEmpty); // true
```

最后，你可以使用`clear`方法完全清空一个映射：

```
my_map.clear();
print(my_map); // {}
```

#### 日期和时间

除了基本的 Dart 数据类型之外，我们还学习了一些最有趣的 `dart:core` 类，例如 `Lists`、`Sets`、`Maps`、`RegExp` 等等。这些类让你能够处理其他非常有用的数据结构。

现在，让我们来看一个当需要处理日期和时间时会经常用到的类：`DateTime` 类。这个类位于 `dart:core` 中，并提供了一组构造器来定义 `DateTime` 对象。

你可以使用构造器 `DateTime.now()` 定义一个包含当前时间的 `DateTime` 对象：

```
var my_date = new DateTime.now();
print(my_date); // 2014-10-07 19:31:17.610
```

你也可以通过指定年、月、日、时、分、秒和毫秒来显式地定义它。如果某个值未指定，则默认初始化为 0：

```
my_date = new DateTime(2014, 3, 14, 17, 30, 0);
print(my_date); // 2014-03-14 17:30:00.000
```

这个类还允许你从符合 ISO 8601 格式的字符串定义 `DateTime` 对象：

```
my_date = DateTime.parse('2014-12-09 09:00:00');
print(my_date); // 2014-12-09 09:00:00.000
```

# Dart DateTime 类详解

你可以使用 `DateTime.utc()` 构造器直接以协调世界时定义 `DateTime` 对象：

```dart
my_date = new DateTime.utc(2014, 10, 7, 17, 30, 0);
print(my_date); // 2014-10-07 17:30:00.000Z
print(my_date.isUtc); // true
```

或者，你也可以根据表示毫秒的时间戳来定义它们：

```dart
my_date = new DateTime.fromMillisecondsSinceEpoch(1394280000000);
print(my_date); // 2014-03-08 13:00:00.000
```

请注意，由于时区的原因，上面注释中的时间可能因计算机而异，除非传递了可选的 `isUtc` 参数来指定时区，如下所示：

```dart
my_date = new DateTime.fromMillisecondsSinceEpoch(1394280000000, isUtc: true);
print(my_date); // 2014-03-08 12:00:00.000Z
```

除了这些 `DateTime` 构造器方法，这个新类还提供了 getter 方法和方法供你处理日期。要获取 `DateTime` 对象的值，你可以使用这些 getter 方法。如你所见，在 Dart 中，一周的天数从星期一的 1 开始，到星期日的 7 结束：

```dart
var today = new DateTime.now(); // 2014-03-08 18:52:33.906
print(today.year);              // 2014
print(today.month);             // 3
print(today.day);               // 8
print(today.hour);              // 18
print(today.minute);            // 52
print(today.second);            // 33
print(today.millisecond);       // 906
print(today.weekday);           // 6 - 星期六
```

你可以通过这种方式从 `DateTime` 对象获取本地时间或协调世界时：

```dart
print(today.toLocal()); // 2014-03-08 18:52:33.906
print(today.toUtc());   // 2014-03-08 17:52:33.906Z
```

并且你可以使用 `toString()` 方法将 `DateTime` 对象转换为 `String` 对象：

```dart
print(today.toString()); // 2014-03-08 18:52:33.906
```

现在我们将定义另一个 `DateTime` 对象，并查看我们可以对其执行的操作：

```dart
var yesterday = new DateTime(2014, 3, 7, 18, 23, 0);
```

我们可以很容易地通过这种方式比较两个对象。你将得到一个布尔值，指示一个日期时间是否等于、小于或大于另一个。请看这里：

```dart
print(today == yesterday);                    // false
print(today.isAtSameMomentAs(today));         // true
print(today.isBefore(yesterday));             // false
print(today.isAfter(yesterday));              // true
```

`DateTime` 实现了其他方法，这些方法可以在日期时间对象之间进行比较，然后返回 `int` 值作为结果，如下所示：

```dart
print(today.compareTo(yesterday)); // 1
print(yesterday.compareTo(today)); // -1
print(today.compareTo(today));     // 0
```

在处理 `DateTime` 对象时，通常需要添加或减去日期时间，或者计算 `DateTime` 对象之间的差异，以在你的程序中完成某些任务。所有这些操作都可以在 Dart 中轻松完成，但在看到它们之前，我们必须讨论另一个同样位于 `dart:core` 中的新类，叫做 `Duration`。这个类被用作参数，或者可以作为表示日期之间差异的结果返回。

`Duration` 类有自己的方法和运算符来比较、转换为 `String` 对象，以及执行诸如 `add`、`subtract`、`multiply` 或 `divide` 之类的操作。这个类被 Dart 库的其他部分使用，例如 `Timers` 和 `Futures`。

`Duration` 类最有趣的方面是它的构造器，它根据指定的参数定义一个 `Duration` 对象；如果没有指定，则默认值为 0。让我们看一个例子：

```dart
var dur = new Duration(days: 20, hours: 4, minutes: 2, seconds: 17, milliseconds: 300, microseconds: 155897);
print(dur); // 484:02:17.455897
```

你可以使用以下方法获取以天、小时、分钟、秒、毫秒或微秒为单位的值：

```dart
print(dur.inDays);          // 20
print(dur.inHours);         // 484
print(dur.inMinutes);       // 29042
print(dur.inSeconds);       // 1742537
print(dur.inMilliseconds);  // 1742537455
print(dur.inMicroseconds);  // 1742537455897
```

如果你想给一个日期增加一天，你必须使用 `add()` 方法，并将一个 `Duration` 对象作为参数，指示要添加的天数。根据我们之前的 `today` 变量：

```dart
print(today.add(new Duration(days: 1))); // 2014-03-09 18:52:33.906
```

你也可以通过将表示为小时的 `Duration` 对象作为参数来添加小时：

```dart
print(today.add(new Duration(hours: 10))); // 2014-03-09 04:52:33.906
```

你已经知道如何使用 `Duration` 对象添加天、小时或任何你指定的参数。现在我们来看看如何进行减法。这个过程非常相似；你可以使用 `subtract()` 方法减去日期的特定值，该方法使用一个 `Duration` 对象作为参数，其中包含想要减去的值——例如，天或小时。请看这里：

```dart
print(today.subtract(new Duration(days: 1)));   // 2014-03-07 18:52:33.906
print(today.subtract(new Duration(hours: 10))); // 2014-03-08 08:52:33.906
```

请注意，`add` 和 `subtract` 方法返回 `DateTime` 对象的一个新实例，并且不会修改现有的实例。

如果你想知道两个日期之间的差异，可以使用 `difference()` 方法；你将得到一个 `Duration` 对象作为结果。你可以根据需要，例如以小时、秒或天为单位，使用相应的 getter 方法来使用 `Duration` 对象。请看下面的例子：

```dart
var today = new DateTime(2014, 10, 9, 18, 23, 0);
var yesterday = new DateTime(2014, 10, 7, 18, 23, 0);
print(today.difference(yesterday).inDays);    // 2
print(today.difference(yesterday).inHours);   // 48
print(today.difference(yesterday).inSeconds); // 172800
```

现在让我们看看 `DateTime` 类的另外两个方法：一个用来获取客户端时区的名称，另一个用来获取偏移量，后者将返回一个 `Duration` 对象。请看这里：

```dart
print(today.timeZoneName);                // CET
print(today.timeZoneOffset.toString());   // 1:00:00.000000
```

## 总结

在本章中，我们学习了：

- 所有基本的 Dart 数据类型：字符串、数字和布尔值。

- Dart SDK 中所有可用于处理字符串、数字和布尔值的方法。

- 如何在 Dart 中定义变量，以及如何使用 `final` 进行惰性初始化和使用 `const` 定义常量。

- 更复杂的 Dart 类型，例如列表、集合和映射。

- 你可以用来处理列表、集合和映射的所有方法。

- 正则表达式对象以及它们如何与 JavaScript 规范相似。

- `DateTime` 对象以及如何在日期之间进行添加、减去或计算差异。

### 14. 流程控制语句

在本章中，我们将学习程序中用于改变执行流程或重复语句的流程控制语句。我们将了解 `if-else` 和 `switch` 语句。

随后，我们将学习 Dart 中的循环语句：`for` 循环和 `while` 循环，它们允许你在应用程序中重复执行代码块。我们还将学习用于处理集合的 `for-in` 和 `forEach` 循环。

如你所知，程序是一系列按顺序执行的语句。语句分为两种类型：

*   **简单语句**：一条接一条地执行

*   **控制语句**：通过引入循环和条件（某些代码块必须满足这些条件才能执行），允许你改变程序的执行流程。

我们先从条件语句这种控制语句类型开始讲解。

#### If 和 Else

`if` 语句让你可以选择是否执行一个指令块。如果该语句包含 `else` 块，那么当条件为 `true` 时，将执行一个指令块；当条件为 `false` 时，则执行另一个不同的指令块。Dart 允许使用带有可选 `else` 语句的 `if` 语句。

其特殊性在于，在使用条件和 `if` 语句时，我们必须更加明确，因为 Dart 认为所有不同于 `True` 的值都是 `False`。这与 JavaScript 不同，正如我们在“掌握 Dart 的变量和数据类型”一章中所讨论的，如果你使用这类条件，将会导致错误。

```dart
var name = 'John';

if(name) {

  print(name);

}
```

让我们看看如何在 Dart 中使用 `if-else` 条件语句。根据标准的风格建议，我们应该始终使用明确的花括号。

```dart
var weather = 'risk';

if (weather == 'risk') {

  caution();

} else {

  withoutCaution();

}
```

Dart 也支持嵌套的 `if-else-if` 语句，因此你可以像这样使用它们：

```dart
var color = '#0000ff';

if (color == '#ff0000') {

print('Red');

} else if (color == '#00ff00') {

print('Green');

} else if (color == '#0000ff') {

print('Blue');

} else {

print('I dont know this color!');

}
```

这种结构并不是完美的解决方案，因为要实现这个目的，我们应该使用 `switch` 语句，它比 `if-else-if` 链执行得更快，并且能生成更易读的代码，我们将在下面看到。

#### Switch 语句

如前所述，`switch` 语句允许在多个备选方案之间做出决策，从而避免使用嵌套的 `if-else-if` 语句。这提高了代码的可读性，并且其执行速度比使用嵌套的 `if-else-if` 更快。让我们看一个 `switch` 语句的例子。

```dart
var action = 'Open';

switch (action) {

  case 'Paid':

    pay();

    break ;

  case 'Unpaid':

    unpay();

    break ;

  case 'Rejected':

    rejected();

    break ;

  default :

    check();

}
```

如你所见，该语句定义了一些匹配的 case（情况）以及当某个 case 满足时要执行的动作。在满足 case 并执行动作后，应始终包含 `break` 语句以退出 `switch`。

注意

在其他语言中，不在每个 case 之后包含 `break` 语句会导致奇怪或不适当的行为。在 Dart 中，当你编写代码时，可以看到 Dart Editor 如何警告你缺少 `break` 语句。即使你尝试运行代码，它也会抛出错误并停止执行。

你也可以指定 `default` case，如果其他选项都不匹配，则会执行该 case。在这种特定情况下，不需要包含 `break` 语句，因为其后没有更多 case 了。

`switch` 语句可以包含空的 case，如下面 `Unpaid` 这个 case 所示：

```dart
switch (invoiceStatus) {

  case 'Paid':

    pay();

    break;

  case 'Unpaid':

  case 'Rejected':

    unpaid();

    break;

  default:

    throw(' Error invoice Status !');

}
```

这意味着如果发票状态是 `Unpaid` 或 `Rejected`，将执行 `unpaid()` 函数。

如前面的例子所示，一个匹配的 case 可以包含对其他函数的调用，但它也可以包含你想要执行的任何代码块。你甚至可以定义所需的局部变量。这些局部变量仅在该 case 的作用域内可见。

```dart
switch (invoiceStatus) {

  case 'Paid':

    pay();

    break;

  case 'Paid':

  case 'Rejected':

    unpaid();

    break;

  default:

    var error = 'Error Invoice Status !';

    sendEmail(subject:error, to:' error@company.com ');

    throw(error);

}
```

#### For 循环

现在我们已经回顾了条件语句，该看看循环语句了。循环用于重复执行一条或多条指定的语句，执行指定次数。Dart 有几种不同类型的循环，但目前我们重点关注 `for` 循环。这种循环的格式你非常熟悉，因为它继承了 JavaScript、C 等语言的语法。

```dart
for (var i=0; i < 3; i++) {

  print(i); // 0

            // 1

            // 2

}
```

`for` 循环还允许你遍历 `List`、`Map` 和 `Set` 对象。

```dart
var my_list = ['one', 'two', 'three', 'four'];

for (var i=0; i < my_list.length; i++) {

print('$i :: ${my_list[i]}');  // 0 :: one

                                // 1 :: two

                                // 2 :: three

                                // 3 :: four

}
```

实际上，如果你要遍历的对象是一个集合，可以使用 `forEach()` 方法。如果你不需要知道当前的迭代次数，这是一个完美的选择。

```dart
var my_list = [one', two', 'three', 'four'];

my_list.forEach((item) {

print(item);  // one

               // two

               // three

               // four

});
```

要遍历一个集合或任何可迭代对象而不需要知道迭代次数，你可以使用 `for-in` 循环。

```dart
var documents = ['orders', 'invoices'];

for (var doc in documentos) {

print(doc); // orders

             // invoices

}
```

你可以对任何 `Iterable` 使用这种 `for-in` 循环。

#### While 循环

`while` 循环在一个条件保持为 `true` 时重复执行一个代码块。该语句会在进入循环前评估条件，并在条件为 `true` 时重复执行循环。

```dart
while (missingCalls()) {

  blinkLight();

}
```

如果你想在执行循环体之后评估条件（即至少执行一次循环），可以使用 `do-while` 语句。

# 15. 使用函数

本章我们将讨论 Dart 中的函数：如何创建函数、如何定义函数，以及它们可以接收哪些类型的参数。

我们将详细了解位置参数和命名参数之间的区别。我们还会看到函数参数的默认值。接着，我们将了解函数的返回值，并在本章末尾探讨 Dart 中的递归函数。到目前为止，你已经学习了单条语句、控制语句和循环结构。借助这些工具，你可以开始用 Dart 构建应用程序，但随着应用程序的扩展，你将需要更好地组织代码，并复用已在应用程序其他位置编写过的代码。得益于函数，你可以实现这类操作，从而获得更清晰、更高效且更易于维护的代码。

函数是一组执行特定任务的指令。函数通过从代码的其他部分、类方法或其他函数中调用来执行。函数可以根据需要被调用多次，甚至可以调用自身（递归函数）。

函数可以处理参数并返回结果。Dart 中的函数参数可以是必需的或可选的。如果函数参数是可选的，它们可以按位置可选（称为位置参数），也可以按名称可选（称为命名参数）。

我们通常使用函数来将大型任务拆分为更简单的操作，或者实现将在应用程序中重复使用的操作。

## 定义函数

让我们看看如何在 Dart 中定义函数。

```
函数名(函数参数) {
  // 函数体
}
```

这里展示一个非常简单的函数示例：

```
greet(name) {
  print('欢迎来到 Dart，$name');
}
```

如果你想从主程序中执行这个函数，只需像这样调用它：

```
void main() {
  greet('Peter'); // 执行我们的示例函数。
}
```

尽管上述代码完全有效，但建议遵循 Dart 代码风格指南。因此，在定义函数时，应始终指定函数的返回值数据类型以及传递给函数的参数的数据类型。因此，我们的函数声明应如下所示：

```
返回类型 函数名(参数类型 参数) {
  // 函数体
}
```

继续我们的示例，让我们修改问候函数：

```
void greet(String name) {
  print('欢迎来到 Dart，$name');
}
```

为了在 Dart 中正确声明一个函数，并遵循代码风格指南，你必须指定：

*   函数的返回类型，如果函数不返回任何值则指定为 `void`。
*   函数名。
*   函数参数，指定每个参数的数据类型和名称。
*   函数体，位于花括号之间。

为了向你展示返回数据类型以及函数如何返回值，我们的示例函数将重新声明如下：

```
String greet(String name) {
  var msg = '欢迎来到 Dart，$name';
  return msg;
}
```

对于只有单个语句的简单函数，你可以使用简化的定义形式。这里有一个例子：

```
void welcome() => print('欢迎来到 Dart!');
```

然后你可以像这样调用这个函数来使用它：

```
void main() {
  welcome(); // 欢迎来到 Dart!
}
```

正如我们之前提到的，任何函数都可以接收必需或可选的参数。必需参数在圆括号内指定。你可以根据需要指定任意数量的参数，每个参数之间用逗号分隔。

```
void greet(String 必需参数 _1, num 必需参数 _2) {
  // 函数体
}
```

可选参数也在圆括号内指定，但在此情况下，我们必须根据特定的命名规则来指示它们。我们知道，可选参数可以分为两种不同类型：按位置可选（位置参数）或按名称可选（命名参数）。

## 位置可选参数

位置可选参数用方括号括起来，其描述方式与必需参数相同：数据类型和参数名。

```
void greet(String name, [String lastname, num age]) {
  if(lastname != null && age != null) {
    print('欢迎来到 Dart，$name $lastname，你今年 $age 岁。');
  } else {
    print('欢迎来到 Dart，$name。');
  }
}
```

如果你使用这些不同的参数对该函数进行几次调用，可能会得到以下结果：

```
void main() {
  greet('Peter');              // 欢迎来到 Dart，Peter。
  greet('Peter', 'Smith');     // 欢迎来到 Dart，Peter。
  greet('Peter', 'Smith', 28); // 欢迎来到 Dart，Peter Smith，你今年 28 岁。
}
```

如果我们调用函数时更改了参数的位置，会发生什么？我们会得到意想不到的结果：

```
void main() {
  greet('Smith', 'Peter');     // 欢迎来到 Dart，Smith。
  greet('28', 'Peter', 28);    // 欢迎来到 Dart，28 Peter，你今年 28 岁。
  greet(28, 'Peter', 'Smith'); // 这将抛出异常。
}
```

如果我们的函数有 150 个参数呢？调用函数时几乎不可能不犯错，对吧？为了处理这些情况，并作为进一步增强 API 自文档化的一种手段，Dart 引入了按名称调用的可选参数。

## 命名可选参数

除了位置可选参数，我们还有命名可选参数。它们确实非常有用，因为你不需要像位置参数那样按特定顺序调用函数，而且这种参数在调用时能改进函数的文档说明，特别是当函数有很多参数时。

另一个重要的好处是，对于位置参数，如果你想传递最后一个参数，则必须传递所有前面的参数。而命名参数只允许传递需要用到的参数。

在下一个示例代码中，你可以看到我们的函数没有任何必需参数，因此所有参数都是可选的；在这个特定的例子中，它们被称为可选参数。

```
void greeting({String name, String lastname, num age}) {
  var greet = new StringBuffer('欢迎来到 Dart');
  if (name != null) {
    greet.write(' $name');
  }
  if (lastname != null) {
    greet.write(' $lastname');
  }
  if (age != null) {
    greet.write('，你今年 $age 岁。');
  }
  print(greet.toString());
}
```

```
void main() {
  greeting(name:'Peter');                          // 欢迎来到 Dart Peter
  greeting(lastname:'Smith', name:'Peter');        // 欢迎来到 Dart Peter Smith
  greeting(lastname:'Smith', age: 29, name:'Peter'); // 欢迎来到 Dart Peter Smith，你今年 29 岁。
  greeting(); // 欢迎来到 Dart
  // 如果我们只想传递最后一个参数，我们可以轻松做到，而无需
  // 传递前面的参数。
  greeting(age:29); // 欢迎来到 Dart，你今年 29 岁。
}
```

请注意，传递给函数的参数顺序并不重要，因为你是将参数名与值进行映射。这真的很棒，因为在可以接受许多可选参数的函数中，记住传递给函数参数的确切顺序是一项既繁重又容易出错的任务。

## 总结

在本章中，我们学习了以下内容：

*   关于流程控制语句
*   关于 `if-else` 和 `switch` 语句
*   如何使用 `For` 或 `While` 循环来重复语句
*   在处理集合时如何使用 `for-in` 和 `forEach` 循环

如果通过命名可选参数调用函数，我们可以忘记确切的参数顺序。此外，如果我们为可选参数使用非常描述性的名称，我们还能获得更好的文档说明。这将改进我们的代码维护过程。

## 默认值

具有可选参数的函数也可以设置默认值。如果在执行函数时未指定某个可选参数，则会将默认值赋给该参数。默认值必须在声明函数时指定。

要为可选参数指定默认值，我们根据该参数是按位置可选还是按名称可选，分别使用等号（`=`）或冒号（`:`）。

下面是一个为位置可选参数设置默认值的示例：

```dart
void greeting( [String name= 'ANONYMOUS'] ) {
  var greet = new StringBuffer('Welcome to Dart');
  if (name != null) {
    greet.write(' $name');
  }
  print(greet.toString());
}

void main() {
  greeting();       // Welcome to Dart ANONYMOUS
  greeting('John'); // Welcome to Dart John
}
```

这里我们看一个为命名可选参数设置默认值的示例：

```dart
void greeting( {String name: 'ANONYMOUS'} ) {
  var greet = new StringBuffer('Welcome to Dart');
  if (name != null) {
    greet.write(' $name');
  }
  print(greet.toString());
}

void main() {
  greeting();             // Welcome to Dart ANONYMOUS
  greeting(name: 'John'); // Welcome to Dart John
}
```

函数可以作为其他函数的参数。让我们看一个示例：

```dart
void welcome(element) => print('Welcome to Dart element $element');

void main() {
  var list = [1, 2, 3];
  list.forEach( welcome );    // Welcome to Dart element 1
                                // Welcome to Dart element 2
                                // Welcome to Dart element 3
}
```

请注意，函数签名必须与所期望的方法签名完全匹配。例如，你不能将一个需要两个必需参数或有返回值的函数传递给 `forEach` 方法。让我们看一个示例：

```dart
void welcome(element, position) => print('Welcome to Dart element $element');

void main() {
  var list = [1, 2, 3];
  list.forEach(welcome); // 这将抛出异常并停止执行。
}
```

下面的示例同样会抛出异常：

```dart
int welcome(element) => element * 2;

void main() {
  var list = [1, 2, 3];
  list.forEach(print(welcome));
}
```

要正确运行上述代码，应将其修改为以下版本：

```dart
int welcome(element) => element * 2;

void main() {
  var list = [1, 2, 3];
  list.forEach((i) => print(welcome(i))); // 2
                                            // 4
                                            // 6
}
```

你也可以将函数赋值给一个变量。在这种特定情况下，我们的函数没有名称，因此它将通过变量名来标识。因此，如果我们需要执行这个函数，我们将调用该变量，并在其后加上括号和参数（如果函数有参数的话）。

```dart
var hello = (element) => print('Welcome to Dart element $element');

void main() {
  hello(1); // Welcome to Dart element 1
}
```

## 返回值

之前我们了解到，当一个函数不返回任何值时，作为语法和风格的规则，我们应使用保留字 `void` 进行指示。实际上，这并不完全正确，因为 Dart 中所有函数都会返回一个值；当你的函数没有显式指明返回值时，该函数将返回 `null`。

```dart
num sum(num a, num b) {
  return a+b;
}

void main() {
  var result = sum(1, 5);
  print(result); // 6
}
```

在前一个示例中，`sum` 函数返回了一个数字。

```dart
void greeting() {
  print('Hello!');
}

void main() {
  var result = greeting(); // 执行打印 Hello!
  print(result);           // null
}
```

在这个例子中，函数执行了 `print` 语句，向我们显示了 `'Hello!'` 消息，但它没有返回任何值，因此 Dart 会返回 `null`。

就像你可以将函数用作另一个函数的参数一样，你也可以将函数用作另一个函数的返回值。请看下面的内容。

```dart
String formatNums(num digit) {
  return digit.toStringAsPrecision(3);
}

String sum(num a, num b) {
  return formatNums (a+b);
}

void main() {
  print(sum(5, 3));               // 8.00
  print(sum(1.34578, 0.7863123)); // 2.13
}
```

在前面的示例中，我们向你展示了将一个函数调用作为另一个函数的返回值，但你甚至可以返回函数本身，如下所示。

```dart
dynamic sum (num a) {
  return (b) => a + b;
}

void main() {
  var sumThree = sum(3);
  print(sumThree);    // Closure: (dynamic) => dynamic
  print(sumThree(5)); // 8
  // 我们也可以通过这种方式实现相同的效果
  print(sum(3));    // Closure: (dynamic) => dynamic
  print(sum(3)(5)); // 8
}
```

## 递归函数

如前所述，你可以拥有一个调用自身的函数。这种类型的函数被称为递归函数，它们对于展示如何仅使用一个反复执行自身的函数来解决问题非常有用。递归函数最重要的部分是基础情况，它将停止递归并解决问题。如果你没有正确定义基础情况，递归函数将会一遍又一遍地执行，类似于无限循环。

```dart
num factorial(num f) {
  if(f < 1) {
    return 1;                  // 基础情况
  } else {
    return f * factorial(f-1); // 递归调用
  }
}

void main() {
  print(factorial(5));
}
```

如果没有正确定义基础情况，我们的隔离区可能会出现问题，从而 Dart 将停止执行并通知我们出现了 `StackOverFlow` 错误。

![A978-1-4842-0556-3_15_Fig1_HTML.jpg](img/A978-1-4842-0556-3_15_Fig1_HTML.jpg)

图 15-1. Dart 中的堆栈溢出错误

## 总结

在本章中，我们学习了以下内容：

-   如何在 Dart 中定义函数

-   什么是可选参数，以及我们可以使用哪些类型

-   如何在函数中使用位置参数以及如何将它们与默认值一起使用

-   如何在函数中使用命名参数以及如何将它们与默认值一起使用

-   什么是返回值

-   如何将函数用作其他函数的返回值

-   什么是递归函数，以及如何在 Dart 中创建递归函数