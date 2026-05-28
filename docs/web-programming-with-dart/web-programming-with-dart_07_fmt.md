在我们的新代码中，我们为`log`函数定义了一个`typedef`，并在`sum`函数定义中使用了它。借助这段简单的代码，Dart 编辑器现在就能警告我们`sum`函数内部的错误，如图 20-2 所示。

![A978-1-4842-0556-3_20_Fig2_HTML.jpg](img/A978-1-4842-0556-3_20_Fig2_HTML.jpg)

图 20-2. 得益于`typedef`，Dart 编辑器警告我们在`sum`函数内部存在的问题

## 总结

在本章中我们学习了：

*   `泛型`和`typedef`是什么
*   如何使用`泛型`来重用代码并利用数据类型检查
*   类如何通过`泛型`管理不同的数据类型
*   如何定义`typedef`，以避免函数在被赋值给变量或作为参数传递给其他函数时丢失数据类型注解

## 21. 使用 Dart 的库

在本章中，我们将介绍 Dart 的库、库是什么以及如何创建自己的库。我们将展示如何将函数、类或常量封装到库中以便后续使用。然后，我们将了解如何创建由多个源文件构成的更复杂的库，以及如何重新导出库以显示或隐藏某些命名空间。

在本章的结尾，你将看到一个实例，展示如何运用本书中介绍过的多个概念，例如抽象类、库和 pub 包。我们已经学习了如何在 Dart 中定义变量和函数、使用流程控制和迭代语句、以及创建类。这涵盖了 Dart 提供的许多功能。

Dart 是一门旨在成为下一代 Web 应用开发标准的语言，因此必须提供一种机制来组织代码，尤其适用于大型项目。在 Dart 中，大多数时候当你编写应用程序时，你会拥有多个类，其中一些类会继承自其他类，并且你会将整个应用程序的不同部分分别放在不同的文件中，等等。Dart 为你提供了`库`的概念来组织这一切。

目前，在 JavaScript 中我们有一个严重的限制，即必须非常努力才能在代码文件中组织整个项目。库允许你创建可以轻松共享和重用的模块化代码。一个库就是你所创建的一个包，其中包含接口、类和全局函数，以便在其他项目中重用，使用关键字`library`后跟一个名称来定义。

这是一个创建库的简单示例，其中我们省略了类的实现和全局函数体：

```dart
library animals;

num MAX_NUMBER = 12;

void createAnimal() {}

class Animal {}

class Dog extends Animal {}

class Cat extends Animal {}
```

> **注意：** 风格指南建议库名称前加上包名，并使用点分隔的路径。

因此，根据此风格指南，我们之前的库示例应命名为`chapter21.animals`，假设包名是`chapter21`。请参见此示例：

```dart
library chapter21.animals;

num MAX_NUMBER = 12;

void createAnimal() {}

class Animal {}

class Dog extends Animal {}

class Cat extends Animal {}
```

如您所见，您可以将所需的一切打包到库中。您可以添加类、全局函数或常量。一个库可以包含任意数量的文件，以便对代码进行良好的组织。在我们的示例中，库仅由一个名为`animals.dart`的文件构成。

当一个库包含多个文件时，总有一个文件名与库名相同。让我们来看一个更复杂的库示例。

![A978-1-4842-0556-3_21_Fig1_HTML.jpg](img/A978-1-4842-0556-3_21_Fig1_HTML.jpg)

图 21-1. 创建包含多个文件的更复杂的库

我们将创建一个名为`animals`的新目录，用于存放包含所有文件的新库。根据 Dart 风格指南，我们将新的`animals`库放在`lib`目录下。然后，我们将创建一个与库同名的主文件`animals.dart`，以下是`animals.dart`的代码：

```dart
library chapter21.animals;

part "animal.dart";
part "dog.dart";
part "cat.dart";
```

我们将指定以包名作为前缀的库名称，以及属于该库的所有文件。然后，我们将创建每个文件及其内容。`animal.dart`文件将包含`Animal`类：

```dart
part of chapter21.animals;

class Animal {
}
```

`dog.dart`文件将包含`Dog`类。如您所见，该文件的第一行通过使用保留关键字`part of`表明该文件是`animals`库的一部分：

```dart
part of chapter21.animals;

class Dog extends Animal {
}
```

最后，`cat.dart`文件将包含`Cat`类。如同前面的示例，我们省略了实现部分：

```dart
part of chapter21.animals;

class Cat extends Animal {
}
```

### 使用库

既然你已经熟悉了库的概念以及如何创建它们，接下来我们来学习如何使用库。一旦你定义了一个包含一系列接口、类、函数、常量等的库，只需使用 `import` 关键字加上库的存储路径，就可以在应用程序的任何位置使用它。

我们在讨论 `dart:math` 库并学习处理随机数时已经见过一个例子：

```dart
import 'dart:math';
```

唯一值得注意的是，Dart 原生库是通过使用 `dart:` 后跟库名称来导入的。当你想要使用通过 `pub` 下载的包时，情况也是如此：

```dart
import 'package:lawndart/lawndart.dart';
```

在处理你自己的包或应用程序时，也可以使用这种模式。任何入口点（`bin/`、`web/` 或 `test`、`benchmark`、`examples` 等其他文件夹中的任何内容）也都应能够使用包 URI 来导入你自己的包。例如：

```dart
import 'package:chapter21/animals/animals.dart';
```

这应结合将库放在 `lib/` 目录中的包布局建议来使用。你将使用特殊名称 `package:` 后跟要使用的库的名称或路径。

关于我们之前的 `animals` 库示例，我们可以使用 `import` 关键字后跟路径和库的第一个文件来使用这个库，如下所示：

```dart
import '../lib/animals/animals.dart';

void main() {
  // 使用我们的库
  Dog d = new Dog();
  Cat c = new Cat();
  Animal a = new Animal();
}
```

由于我们遵循了包布局的建议，我们也可以这样导入库：

```dart
import 'package:chapter21/animals/animals.dart';

void main() {
  // 使用我们的库
  Dog d = new Dog();
  Cat c = new Cat();
  Animal a = new Animal();
}
```

在你的系统上工作时，最常见的问题是你使用了多个库，其中一些库可能因为名称相似而产生冲突。存在两种不同类型的冲突。第一种涉及内部库名称（例如，你不能导入两个都定义为 `library animal` 的库）。第二种冲突涉及库引入到命名空间中的符号（例如，存在两个冲突的变量名为 `PI`，或者两个不同的类名为 `Random`）。

为了解决这些冲突，你可以在导入库时为其指定一个前缀。假设你正在开发一个科学应用程序，其中将使用 `dart:math` 和另一个也名为 `math` 的库。你可以通过以下方式解决名称冲突：

```dart
import 'dart:math' as math;
import 'math.dart' as math_lib;
```

之后，你可以使用导入时定义的前缀来引用每个库的任何函数、类或常量。

```dart
math.PI;
math_lib.ALPHA;
```

有时你可能只想导入库的一部分。为此，你必须使用关键字 `show`，它向 Dart 指示要显示该库的哪一部分。请看下面的内容：

```dart
import 'dart:convert' show JSON;

void main() {
  print(JSON.encode({'msg': 'Hello'})); // 字符串: {"msg":"Hello"}
  print(JSON.decode('{"msg":"Hello"}')); // 映射: {msg: Hello}
}
```

Dart 也支持 `hide`，以便导入除特定命名空间之外的所有内容。让我们看一个例子：

```
import 'dart:convert' hide JSON;

void main() {
  print(ASCII.encode("Hello")); // [72, 101, 108, 108, 111]
  // 这会抛出异常，因为 JSON 未定义。
  print(JSON.encode({'msg': 'Hello'}));
}
```

## 创建包含多个文件的库

在本节开头，我们看到了如何轻松地创建一个库。我们创建了一个名为 `animals.dart` 的单个文件，其中包含 `library` 指令及库名。在这个文件中，我们定义了组成库的所有类。我们已经看到，在 Dart 中，你可以定义包含多个文件的库。在主库文件中，你必须使用 `part` 指令后跟文件名来指定哪些文件组成该库。在库的每个文件中，你还必须指明 `part of` 指令及其库名，以表示该文件是该库的一部分。

让我们看一个遵循我们动物库定义的简单例子。创建一个名为 `animals.dart` 的基础文件，其内容如下所示：

```
library chapter21.animals;

part 'dogs.dart';
part 'birds.dart';

class Animal {}
```

现在创建 `dogs.dart` 和 `birds.dart` 文件，确保它们包含定义狗和鸟的类，并且是 `Animals` 库的一部分。

`dogs.dart` 文件如下所示：

```
part of chapter21.animals;

class Yorkshire extends Animal {}
class Beagle extends Animal {}
```

`birds.dart` 文件将包含以下代码：

```
part of chapter21.animals;

class Canary extends Animal {}
class Blackbird extends Animal {}
```

请注意，这个例子与我们在本章开头展示的例子略有不同。在这个新例子中，我们创建了包含 `part` 指令的 `animals.dart` 文件，并在其中添加了一个类。尽管这个文件是主库文件，但你可以用它来添加类、全局函数或常量。

此外，在这个新例子中，我们为属于该库的每个文件添加了几个类。你可以使用这些文件来为应用程序添加所有需要的代码。现在，从你的系统或另一个应用程序的任何部分，你都可以通过 `import` 语句后跟主库文件的路径和名称来使用该库。请看下面的内容：

```
import 'package:chapter21/animals.dart';

void main() {
  var ani = new Animal();
  var dog = new Yorkshire();
  var bird = new Canary();
}
```

## 重新导出库

在开发中，您可能会希望基于其他库的类似功能创建一个新库，以便在另一个应用程序中使用。或者，您可能想从某个库的功能子集中提取并创建一个小型库。为满足这些需求，Dart 提供了导出机制，下面将通过一个简单示例进行说明。

我们将从 `animals` 库中选取最实用的内容来创建新库；将其打包后生成一个新库。创建一个名为 `canine_mammals.dart` 的新文件，内容如下：

```
library chapter21.canine_mammals.dart;

import 'package:chapter21/animals.dart';

export 'package:chapter21/animals.dart' show Animal, Yorkshire, Beagle;

class CanineMammal extends Animal {}
```

我们基于之前的 `animals` 库创建了一个新库，并重新导出了所需的 `Animal` 基类以及两个犬类。注意，`show` 子句是可选的，如果需要导出整个库，可以省略此关键字。

现在，我们可以通过以下简单方式在任何应用程序中使用这个新库：

```
import 'package:chapter21/canine_mammals.dart';

void main() {
  var ani = new Animal();
  var dog_y = new Yorkshire();
  var dog_b = new Beagle();
}
```

在这个特定应用中，我们无法定义 `Canary` 或 `Blackbird` 类型的对象，因为它们在我们的 `canine_mammals` 库中不可见。

## 练习：使用 MySQL 驱动创建第一个库

在接下来的章节中，我们将通过不同的 Dart 代码示例来巩固您的知识。在本书末尾，我们将整合所有内容，创建一个完整的应用程序，用于管理联系人。

为了实现其功能，我们将使用 `IndexedDb` 进行浏览器本地存储，通过 MySQL 将联系人存储在服务器数据库中，同时还会使用 `Future` 异步 API、库、HTML5、CSS3、Web 服务等技术。

现在，我们将为这个最终项目应用创建第一个库。该库将协助我们操作 MySQL 数据库来存储联系人。通过本示例，我们将演示如何使用抽象类，以及如何在应用中利用 Pub 的外部包来最大化发挥 Dart 的优势。

创建一个名为 `chapter21_contacts` 的新命令行项目。然后在 `lib/` 目录下创建 `contacts.dart` 文件。这个新文件将包含我们的库 `chapter21_contacts.mysql_contacts`。

在该库中，我们将包含一个抽象类和一个具体类，用于管理 MySQL 中的联系人。抽象类定义如下：

```
library chapter21_contacts.mysql_contacts;

import 'dart:async';

import 'package:sqljocky/sqljocky.dart';

/// 用于管理联系人的抽象类。
abstract class Contacts {
  /// 创建新联系人。
  Future add(Map data);

  /// 更新现有联系人。
  Future update(var id, Map data);

  /// 删除现有联系人。
  Future delete(var id);

  /// 获取指定联系人的数据。
  Future get(var id);

  /// 列出已有联系人。
  Future list();

  /// 搜索联系人。
  Future search(String query);
}
```

这个抽象类定义了操作联系人的主要方法。我们可以通过 `add` 方法传递一个包含新联系人信息的 `Map` 参数来添加联系人。

```
{
  'fname': 'Moises',
  'lname': 'Belchin',
  'address': 'paseo del prado, 28',
  'zip': '28014',
  'city': 'Madrid',
  'country': 'Spain'
}
```

抽象类中还包含用于更新联系人信息的 `update` 方法；在这种情况下，我们需要传递联系人的主 ID 以及包含更新信息的 `Map` 作为参数。

`delete` 方法用于从数据库中移除联系人，此时仅需提供主 ID。我们可以通过 `get` 方法并指定联系人的主 ID 来检索某个联系人。

最后，我们开发了两个额外的方法，用于从数据库中获取所有联系人以及搜索联系人。这两个方法是 `list` 和 `search`。

如你所见，我们的抽象类 `Contacts` 将使用 `Future` API 和 `sqljocky` 包来与 MySQL 交互。

**注意**：你必须在计算机上安装 MySQL 以及来自 Pub 的 `sqljocky` 包。你可以在 [`http://dev.mysql.com`](http://dev.mysql.com/) 找到适合你系统的 MySQL 版本。前往第 6 章学习如何使用 Dart 包管理器 Pub 安装 `sqljocky` 包。请参阅此处：[`https://pub.dartlang.org/packages/sqljocky`](https://pub.dartlang.org/packages/sqljocky)。

在同一 `contacts.dart` 文件中，我们将开发 `MySQLContacts` 类。这将是我们用于管理联系人的具体类。它看起来像这样：
```

/// 使用 MySQL 管理物理存储中联系人的具体类。
/// 此类需要 `sqljocky` 包。
/// https://pub.dartlang.org/packages/sqljocky
///
/// MySQL 数据库结构：
///
/// ```sql
/// CREATE DATABASE `dbContacts`;
/// CREATE TABLE `dbContacts`.`contacts` (
///   `id` INT(11) NOT NULL AUTO_INCREMENT,
///   `fname` VARCHAR(150) NOT NULL,
///   `lname` VARCHAR(150) NULL,
///   `address` TEXT NULL,
///   `zip` VARCHAR(10) NULL,
///   `city` VARCHAR(150) NULL,
///   `country` VARCHAR(150) NULL,
///   PRIMARY KEY (`id`)
/// ) ENGINE = MYISAM;
/// ```
class `MySQLContacts` extends `Contacts` {
  /// MySQL `sqljocky` 数据库对象。
  `ConnectionPool` `_db`;

  /// MySQL 主机。
  `String` `_host`;

  /// MySQL 端口。
  `int` `_port`;

  /// 数据库名称。
  `String` `_dbName`;

  /// MySQL 默认表名。
  `String` `_tableName`;

  /// MySQL 用户名。
  `String` `_user`;

  /// MySQL 密码。
  `String` `_password`;

  /// 构造函数。
  `MySQLContacts`({`String` host:'localhost', `int` port:3306,
    `String` user:'root', `String` password:'',
    `String` db:'dbContacts', `String` table:'contacts'}) {
    `_host` = host;
    `_port` = port;
    `_dbName` = db;
    `_tableName` = table;
    `_user` = user;
    `_password` = password;
    if(`_password` != null && `_password`.isNotEmpty) {
      `_db` = new `ConnectionPool`(host:`_host`, port:`_port`, user:`_user`,
          password:`_password`, db:`_dbName`, max:5);
    } else {
      `_db` = new `ConnectionPool`(host:`_host`, port:`_port`, user:`_user`,
          db:`_dbName`, max:5);
    }
  }

  /// 删除`contacts`表中的所有信息。
  `Future` `dropDB`() {
    return `_db`.query("TRUNCATE TABLE `$_tableName`").then((_) => true);
  }

  /// 关闭数据库连接。
  `void` `close`() => `_db`.close();

  /// 创建一个新联系人。
  `Future` `add`(`Map` data) {
    var c = new `Completer`();
    var fields = data.keys.join(",");
    var q = data.keys.map((_) => '?').join(", ");
    var values = data.values.toList();
    `_db`.prepare("INSERT INTO `$_tableName` ($fields) VALUES ($q);").then((query) {
      c.complete(query.execute(values));
    });
    return c.future;
  }

  /// 更新一个已有联系人。
  `Future` `update`(`int` id, `Map` data) {
    var c = new `Completer`();
    var fields = data.keys.map((v) => "$v = ?").join(", ");
    var values = data.values.toList();
    values.add(id);
    `_db`.prepare("UPDATE `$_tableName` SET $fields WHERE id = ?;").then((query) {
      c.complete(query.execute(values));
    });
    return c.future;
  }

  /// 删除一个已有联系人。
  `Future` `delete`(`int` id) {
    var c = new `Completer`();
    `_db`.prepare("DELETE FROM `$_tableName` WHERE id = ?;").then((query) {
      c.complete(query.execute([id]));
    });
    return c.future;
  }

  /// 获取指定 id 的数据，若不存在则返回 null。
  `Future` `get`(`int` id) {
    var element;
    return `_db`.prepare("SELECT * FROM `$_tableName` WHERE id = ?")
        .then((query) => query.execute([id]))
        .then((result) => result.forEach((row) {
      element = {
        'fname': row.fname,
        'lname': row.lname,
        'address': row.address,
        'zip': row.zip,
        'city': row.city,
        'country': row.country};
    }))
        .then((_) => element);
  }

  /// 列出已有联系人。
  `Future` `list`() {
    var results = [];
    return `_db`.query("SELECT * FROM `$_tableName`")
        .then((rows) => rows.forEach((row) {
      results.add({
        'id': row.id,
        'fname': row.fname,
        'lname': row.lname,
        'address': row.address,
        'zip': row.zip,
        'city': row.city,
        'country': row.country
      });
    }))
        .then((_) => results);
  }
}

```dart
}

/// 搜索联系人，
Future search(String query) {
  query = query.toLowerCase().trim();
  var matches = [];
  var where = """LOWER(fname) like '%$query%' OR
      LOWER(lname) like '%$query%' OR LOWER(address) like '%$query%' OR
      LOWER(zip) like '%$query%' OR LOWER(city) like '%$query%' OR
      LOWER(country) like '%$query%'""";
  return _db.query("SELECT * FROM $_tableName WHERE $where")
      .then((rows) => rows.forEach((row) {
    matches.add({
      'id': row.id,
      'fname': row.fname,
      'lname': row.lname,
      'address': row.address,
      'zip': row.zip,
      'city': row.city,
      'country': row.country
    });
  }))
      .then((_) => matches);
}
```

我们具体的`MySQLContacts`类继承自抽象的`Contacts`类，并实现了其所有方法；此外，该类还添加了必要的实例变量及其构造函数。

该类的所有方法都将返回一个`Future`对象，使代码异步执行，这意味着我们不会等待 MySQL 操作完成。我们将在后续章节中更深入地了解`Future`类和异步编程。

现在我们有了抽象类和具体类，为了正确使用它们，我们将它们放在一个名为`sql_contacts`的库中。

该类将导入`dart:async`和`sqljocky`包：

![A978-1-4842-0556-3_21_Fig2_HTML.jpg](img/A978-1-4842-0556-3_21_Fig2_HTML.jpg)

**图 21-2.** 使用`Contacts`和`MySQLContacts`类创建我们的`chapter21_contacts.mysql_contacts`库

接下来，我们将看到如何使用这个类，并通过 Dart 和`sqljocky`将联系人存储到 MySQL 数据库服务器上。

> **注意：** 在运行 Dart 应用程序之前，请确保系统上已运行 MySQL 服务器，并且还需要创建数据库结构。

你可以通过在 MySQL 服务器上执行以下序列来创建所需的数据库结构：

```sql
CREATE DATABASE  `dbContacts` ;
CREATE TABLE  `dbContacts`.`contacts` (
  `id` INT( 11 ) NOT NULL AUTO_INCREMENT ,
  `fname` VARCHAR( 150 ) NOT NULL ,
  `lname` VARCHAR( 150 ) NULL ,
  `address` TEXT NULL ,
  `zip` VARCHAR( 10 ) NULL ,
  `city` VARCHAR( 150 ) NULL ,
  `country` VARCHAR( 150 ) NULL ,
  PRIMARY KEY (  `id` )
) ENGINE = MYISAM ;
```

下面是一个示例，展示如何创建新联系人、更新其信息以及删除它。

```dart
import 'package:chapter21_contacts/contacts.dart' show MySQLContacts;

void main() {
  // 管理联系人
  var id;
  var myc = new MySQLContacts();

  // 清理数据库并添加新联系人。
  myc.dropDB().then((_) => myc.add({'fname': 'Moises'}))
      .then((contact) {
    id = contact.insertId;
    print(id);
    // 获取给定 ID 联系人的信息
    return myc.get(id);
  })
      .then((contact) {
    print(contact);
    // 更新联系人信息
    return myc.update(id, {'fname': 'Moisés', 'lname': 'Belchín'});
  })
      .then((_) {
    print('已更新');
    // 显示更新后的变化。
    return myc.get(id);
  })
      .then((contact) {
    print(contact);
    // 删除联系人。
    return myc.delete(id);
  })
      .then((_) {
    // 获取一个不存在的键将返回 NULL
    return myc.get(id);
  })
      .then((contact) {
    print(contact); // NULL
    // 关闭数据库连接。
    myc.close();
  });
}
```

运行此代码后，你应在输出视图窗口中看到类似于以下内容的结果：

```
1
{fname: Moises, lname: null, address: null, zip: null, city: null, country: null}
已更新
{fname: Moisés, lname: Belchín, address: null, zip: null, city: null, country: null}
null
```

现在，我们将向你展示如何向数据库中添加多个联系人并列出所有信息：

```dart
import 'dart:async';
import 'package:chapter21_contacts/contacts.dart' show MySQLContacts;

void main() {
  var myc = new MySQLContacts();

  // 添加多个联系人
  Future.wait([
    myc.dropDB(),
    myc.add({
      'fname': 'Moises',
      'lname': 'Belchin',
      'address': 'paseo del prado, 28',
      'zip': '28014',
      'city': 'Madrid',
      'country': 'Spain'
    }),
    myc.add({
      'fname': 'Patricia',
      'lname': 'Juberias',
      'address': 'Castellana, 145',
      'zip': '28046',
      'city': 'Madrid',
      'country': 'Spain'
    }),
    myc.add({
      'fname': 'Peter',
      'lname': 'Smith',
      'address': 'Cyphress avenue',
      'zip': '11217',
      'city': 'Brooklyn',
      'country': 'EEUU'
    }),
  ]).then((_) {
    // 列出数据库中的所有联系人。
    myc.list().then((results) {
      results.forEach((r) => print(r));
      myc.close();
    });
  });
}
```

运行此代码后，你应该会看到类似于以下内容的结果：

```
{id: 1, fname: Moises, lname: Belchin, address: paseo del prado, 28, zip: 28014, city: Madrid, country: Spain}
{id: 2, fname: Peter, lname: Smith, address: Cyphress avenue, zip: 11217, city: Brooklyn, country: EEUU}
{id: 3, fname: Patricia, lname: Juberias, address: Castellana, 145, zip: 28046, city: Madrid, country: Spain}
```

最后，你可以使用此类在 MySQL 数据库服务器上搜索某些联系人：

```dart
import 'dart:async';
import 'package:chapter21_contacts/contacts.dart' show MySQLContacts;

void main() {
  var myc = new MySQLContacts();

  Future.wait([
    myc.dropDB(),
    myc.add({
      'fname': 'Moises',
      'lname': 'Belchin',
      'address': 'paseo del prado, 28',
      'zip': '28014',
      'city': 'Madrid',
      'country': 'Spain'
    }),
    myc.add({
      'fname': 'Patricia',
      'lname': 'Juberias',
      'address': 'Castellana, 145',
      'zip': '28046',
      'city': 'Madrid',
      'country': 'Spain'
    }),
    myc.add({
      'fname': 'Peter',
      'lname': 'Smith',
      'address': 'Cyphress avenue',
      'zip': '11217',
      'city': 'Brooklyn',
      'country': 'EEUU'
    }),
  ]).then((_) {
    // 搜索位于马德里的联系人
    var query1 = 'madrid';
    myc.search(query1).then((results) {
      print('正在查找：$query1');
      if(results.length <= 0) {
        print('未找到结果');
      } else {
        results.forEach((r) => print(r));
      }
      myc.close();
    });

    // 搜索包含 `cyp` 的联系人
    var query2 = 'cyp';
    myc.search(query2).then((results) {
      print('正在查找：$query2');
      if(results.length <= 0) {
        print('未找到结果');
      } else {
        results.forEach((r) => print(r));
      }
      myc.close();
    });
  });
}
```

执行此代码后，你可能会看到类似于以下的结果：

```
正在查找：madrid
{id: 2, fname: Moises, lname: Belchin, address: paseo del prado, 28, zip: 28014, city: Madrid, country: Spain}
{id: 3, fname: Patricia, lname: Juberias, address: Castellana, 145, zip: 28046, city: Madrid, country: Spain}
正在查找：cyp
{id: 1, fname: Peter, lname: Smith, address: Cyphress avenue, zip: 11217, city: Brooklyn, country: EEUU}
```

## 总结

在本章中，我们学习了：

* Dart 的库是什么

* 如何在 Dart 中创建自己的库

* 如何创建包含多个文件的更复杂的库

* 如何在项目中使用自己的库

* 如何通过显示或隐藏原始库的某些命名空间来重新导出库