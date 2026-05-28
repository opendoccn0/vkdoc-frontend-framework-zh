# 第 4 部分 - Dart 语言：进阶

## 17. 处理异常与错误控制

到目前为止，我们已经了解了 Dart 的重要方面，我们认为这些是该语言的第一部分。现在我们打算更深入地探讨一下。在本书的第二部分中，我们将学习错误控制和异常——一切与类的创建和使用、构造函数以及继承相关的内容。

我们还将讨论泛型、隔离区、类型定义，以及库在 Dart 中是如何工作的。不要被这些奇怪的名称吓到，你很快就会发现它们是什么，以及如何利用它们来提升你对 Dart 的了解。

### 异常与错误控制

所有现代和面向对象的语言，如 Dart，都应该包含异常和错误控制。当你在编写应用程序时，尽管你已尽力做到最大程度的控制，但总会出现一些你未曾尝试过的数据集，或者用户在某个界面上的操作行为超出了你的预设。在这些情况下，就会出现错误，你的应用程序将失败或卡死。

Dart 引入了一种异常机制来捕获未曾考虑到的异常错误情况，并做出相应的处理。这样一来，你可以向用户显示更合适的错误信息，并保持系统继续运行。

在其他情况下，你可以在应用程序的特定代码块内主动抛出异常。Dart 也提供了实现这一功能的机制。当应用程序中发生异常情况时，Dart 会抛出一个异常，如果该异常未被捕获，则产生该异常的`隔离区`将被中断，程序将终止。

Dart 提供了 `Exception` 和 `Error` 来管理错误和异常。它还允许你创建自己的异常。Dart 用于管理错误和异常的机制称为 `throw`、`catch` 和 `finally`。你可能了解这些方法，因为它们与 PHP 中的类似。

`throw` 允许你在代码的任何位置抛出异常。让我们看一个非常简单的示例：

```
if(user == null) {
  throw new Exception('系统中未识别到该用户！！');
}
if(password == null) {
  throw new Exception('密码错误！！');
}
if(data == null) {
  throw new ArgumentError();
}
if(data is! Map) {
  throw new TypeError();
}
```

`catch` 是 Dart 捕获和处理异常的机制，因此异常传播会停止，你可以管理它。更准确地说，Dart 使用 `try {} on {} catch {}` 代码块来捕获异常。这些代码块可以嵌套，从而可以捕获多种类型的异常。请看这里：

```
try {
  login();
} on PasswordEmptyException { // 捕获特定异常。
  reLogin();
} on Exception catch (e) { // 捕获任何类型的异常。
  print('这里发生了什么？');
} catch (e) { // 捕获其他任何可能发生的情况。
  print('出问题了。我不知道发生了什么！');
}
```

从本例可以看出，你可以根据想要捕获和处理的异常类型，将 `try-catch` 代码块串联起来。

在捕获异常时，你可以使用 `on`、`catch` 或两者都使用。当你需要指定异常类型时使用 `on`。当你的异常处理器需要异常对象时使用 `catch`。

最后，Dart 提供了一个机会，让你可以在 `try-catch` 代码块结束时执行一段代码，无论是否发生异常。使用 `finally`，你将始终执行这段代码，如下所示：

```
var myresult;
try {
  // 我尝试登录系统。
  myresult = login();
} on Exception catch(e) {
  // 系统发生错误。
  myresult = '你没有说出魔法口令！';
} finally {
  // 向用户显示结果。
  print(myresult);
}
```

你可以在 `dart:core` 中找到 `Exception` 类和 `Error` 类。使用它们来管理系统中的异常或错误；这些类还允许你定义自己的异常和错误。

好的，作为一名高级文档工程师和翻译员，我将严格按照您提供的注意事项和示例，将给定的英文文本翻译成中文。

### 异常类型

在 `dart:core` 的 `exceptions` 包中，Dart 有三种异常类型，如下所示：

-   `Exception` 是一个抽象类，代表了系统故障。您必须继承 `Exception` 类才能创建自己的异常。

-   `FormatException` 定义了一个格式错误，当字符串或其他值不符合正确格式时抛出。

-   `IntegerDivisionByZeroException` 代表一个除零异常。

### 错误类型

在 `dart:core` 的 `errors` 包中，有一些类定义了不同类型的常见错误：

-   `AssertionError` 在 `assert` 语句失败时使用。

-   `TypeError` 在 `type assert` 语句失败时使用。

-   `CastError` 在尝试将值从一种类型转换为另一种类型失败时使用。

-   `NullThrownError` 在您的代码中抛出 `null` 时使用。

-   `ArgumentError` 在函数参数发生错误时出现。

-   `RangeError` 在您尝试访问超出对象索引范围的索引时使用。

-   `FallThroughError` 在控制流到达 switch case 的末尾时使用。

-   `AbstractClassInstantiationError` 在尝试实例化一个抽象类时使用。

-   `NoSuchMethodError` 在您尝试访问对象上不存在的方法时使用。

-   `UnsupportedError` 在对象不允许某个操作时使用。

-   `UnimplementedError` 在方法未在对象中实现时使用。

-   `StateError` 在当前对象状态不允许该操作时抛出。

-   `ConcurrentModificationError` 在迭代过程中修改集合时发生。

-   `OutOfMemoryError` 在系统内存不足时使用。

-   `StackOverflowError` 在发生堆栈溢出故障时使用。

-   `CyclicInitializationError` 在无法初始化延迟初始化的变量时抛出。

### 异常和错误定义

在 Dart 中创建异常和错误非常简单——您只需要创建想要定义的异常或错误的类，然后扩展基本的 Dart 错误或异常类即可。

错误和异常之间有什么区别？具体来说，错误是致命的，会停止程序执行（并且在大多数情况下不会被捕获）。异常被设计用于预期会出现错误的情况，例如解析用户输入（`formatException`）。

让我们看一些定义异常和错误的简单示例，以及如何使用它们。要定义您自己的异常类，必须实现基类 `Exception`：

```dart
class MyException implements Exception {
  final msg;
  const MyException([this.msg = ""]);
  toString() => '系统中的致命异常。$msg';
}
```

然后，您可以按以下方式在您的系统中使用它：

```dart
throw new MyException(); // 异常：系统中的致命异常。
throw new MyException('访问错误。'); // 异常：系统中的致命异常。访问错误
```

要定义您自己的错误类，必须按如下方式扩展基类 `Error`：

```dart
class MyError extends Error {
  final msg;
  MyError([this.msg = " 未知 "]);
  toString() => '错误: $msg';
}
```

然后按如下方式使用您的新错误类：

```dart
throw new MyError(); // 异常：错误: 未知
throw new MyError('访问被拒绝。'); // 异常：错误: 访问被拒绝。
```

我们知道之前没有讨论过类，但本章我们讨论了 `Exception` 和 `Error` 类，并使用了 `extends` 和 `implements` 关键字——不必担心这一点，我们将在下一章中介绍这些内容。

现在，让我们开始讨论类，并解释 `extends` 和 `implements` 的区别！

### 总结

在本章中，我们学习了：

-   如何控制错误和管理异常

-   何时应该使用 `on` 或 `catch` 来处理错误和异常

-   Dart 中有哪些类型的异常

-   Dart 中有哪些类型的错误

-   如何创建自定义错误类

-   如何创建自定义异常类

## 18. 理解 Dart 类

在本章中，我们将介绍 Dart 类、什么是构造函数，以及如何为您的类创建构造函数。我们还将了解命名构造函数、实例变量和实例方法。稍后，我们将了解继承在 Dart 中是如何工作的，并将讨论静态变量和方法。

# Dart 中的对象与类

如您所知，Dart 是一种面向对象的语言，支持类和单继承。Dart 中的一切都是对象，包括内置数据类型。对象是类的实例。要创建对象，请使用关键字 `new`，后跟类的构造函数。请参见以下内容：

```dart
class Person {
  Person() {
    // 在这里做一些事情
  }
}

void main() {
  Person john = new Person(); // John 是一个对象，是 Person 的一个实例。
}
```

请注意，我们甚至可以将 `Person` 类用作新变量的类型注解。

对象具有成员、函数和数据。类的方法是函数，实例变量是数据。

```dart
class Person {
  // 实例变量。
  String name;
  num age;

  // 空的构造函数。
  Person();

  // 显示问候语的方法。
  void sayHello() => print('Hi my name is $name');
}

void main() {
  Person john = new Person(); // John 是一个对象，是 Person 的实例。
  john.name = 'John Doe';
  john.age = 29;
  john.sayHello(); // Hi my name is John Doe
}
```

备注：样式指南建议对空构造函数使用分号而不是空花括号。

在这个例子中，我们创建了一个简单的类，除了构造函数之外，还包含一些实例变量和一个方法。一旦定义了对象，您就可以使用对象名后跟一个点以及您想要访问的方法或实例变量来访问其实例变量或方法。

就像变量一样，您可以将对象定义为 `const` 或 `final`，对于类也可以这样做。您可以定义一个具有常量构造函数的类，以便在运行时创建一个常量对象。创建对象时，在调用该类的构造函数时使用单词 `const` 而不是 `new`。

```dart
class DaVinci {
  final name = 'Leonardo da Vinci';
  const DaVinci(); // 常量构造函数。
}

void main() {
  var leo = const DaVinci();
  print(leo.name); // Leonardo da Vinci
}
```

### 实例变量

我们之前提到过，实例变量是对象的“数据”。这些实例变量定义在类中，其声明方式与我们已学过的变量声明相同。

我们可以（可选地）指定类型、名称以及赋值；如果不指定值，默认值将为 `null`。

所有定义的实例变量都会隐式生成一个 `getter` 方法（用于获取实例变量的值），因此你无需显式声明它。Dart 在这方面简化了很多。

所有使用 `var` 数据类型定义的实例变量还会隐式生成一个 `setter` 方法（用于设置实例变量的值）。

在上面的例子中，我们看到了 `Person` 类，以及如何设置姓名和年龄的值，从而无需创建这些 `getter` 或 `setter` 方法即可显示它们。

```dart
class Person {
  // 实例变量。
  String name;    // 变量初始化为 null。
  num age;        // 变量初始化为 null
  num childs = 0; // 变量初始化为 0。

  // 构造函数。
  Person();

  // 显示问候语的方法。
  void sayHello() => print('Hi my name is $name');
}

void main() {
  Person john = new Person(); // John 是一个对象，Person 的一个实例。

  // 我们无需定义 setter 方法即可设置姓名和年龄。
  john.name = 'John Doe'; // 设置姓名
  john.age = 29;          // 设置年龄

  // 我们无需定义 getter 方法即可显示姓名和年龄。
  print('Name: ${john.name}'); // Name: John Doe
  print('Age: ${john.age}');   // Old: 29
}
```

实例变量在其他库中可能是可见的，也可能是不可见的，这意味着你可以选择是否通过创建的实例来访问它们。不可见的实例变量被称为私有变量。

如果你以下划线（`_`）开头命名变量，则表示该实例变量是私有的。

```dart
class Person {
  // 实例变量。
  String name;
  num age;
  num _id; // 私有变量

  // 构造函数。
  Person();

  void sayHello() => print('Hi my name is $name');
}
```

你可以在概览中通过分配给私有实例成员的红色图标来识别私有变量，如图 18-1 所示。

![A978-1-4842-0556-3_18_Fig1_HTML.jpg](img/A978-1-4842-0556-3_18_Fig1_HTML.jpg)

图 18-1. Dart 编辑器概览显示私有/公有实例变量

### 构造函数

在之前的例子中，我们还了解了一些关于类构造函数的知识。类的构造函数是一个类方法，它在对象创建、类被实例化时执行。构造函数是一个特殊的方法，其名称与类名相同。下面是一个示例：

```dart
class Person {
  // 实例变量
  String name;       // 变量初始化为 null。
  num age;           // 变量初始化为 null。
  num children = 0;  // 变量初始化为 0。

  // 构造函数。
  Person(String name, num age) {
    this.name = name;
    this.age = age;
  }

  // 显示问候语的方法。
  void sayHello() => print('Hi my name is $name and i\'m $age years old.');
}

void main() {
  Person p = new Person('John Doe', 26);
  p.sayHello();  // Hi my name is John Doe and i'm 26 years old
}
```

在构造函数内部，我们可以使用关键字 `this` 来引用实例变量。如果你之前用过 JavaScript、Java 或 C#，对此应该不会陌生。

Dart 风格指南不推荐常规使用 `this`，并建议仅在出现名称冲突时使用。这里你可以看到同样的示例，但在构造函数中没有使用 `this` 关键字；显然，我们也必须解决名称冲突的问题。

```dart
class Person {
  // 实例变量
  String name;     // 变量初始化为 null。
  num age;         // 变量初始化为 null。
  num chidren = 0; // 变量初始化为 0。

  // 构造函数。
  Person(String n, num a) {
    name = n;
    age = a;
  }

  // 显示问候语的方法。
  void sayHello() => print('Hi my name is $name and i\'m $age years old ');
}
```

与使用类型注解或 `var` 关键字定义实例变量的方式类似，如果你没有为类指定构造函数，Dart 会隐式创建一个无参构造函数，这将是对象创建时第一个被执行的方法。

在构造函数中，你应该注意命名构造函数，即那些为类定义多个构造函数的具名构造函数。

命名构造函数对你来说并不陌生，因为之前我们在介绍 `DateTime` 类时就见过。你可能还记得，定义 `DateTime` 对象有多种方式：`DateTime.now()`、`DateTime.utc()` 或 `DateTime.fromMillisecondsSinceEpoch()`。

命名构造函数可用于多种用途——例如初始化实例变量或阐明类的功能。

# Dart 构造函数详解

## 基本构造函数

首先，我们来看一个基本的 `Person` 类示例，它展示了实例变量、构造函数和方法。

```dart
class Person {

  // 实例变量
  String name;      // 变量初始化为 null。
  num age;          // 变量初始化为 null。
  num children = 0; // 变量初始化为 0。

  // 构造函数。
  Person(String n, num a) {
    name = n;
    age = a;
  }

  // 命名构造函数。
  Person.json(Map data) {
    name = data['name'];
    age = data['age'];
    children = data['children'];
  }

  // 显示问候语的方法。
  void sayHello() => print('Hi my name is $name and i\'m $age years old.');

}

void main() {

  Person p = new Person('John Doe', 26);
  p.sayHello(); // Hi my name is John Doe and I'm 26 years old

  var p2 = new Person.json({
    'name': 'Michael',
    'old': 45,
    'children': 2
  });
  p2.sayHello(); // Hi my name is Michael and I'm 45 years old.

}
```

## 构造函数简写

现在我们来讨论构造函数简写。这些简写可以让我们在编写 Dart 类时减少打字量。请看这个示例：

```dart
class Person {
  String name;
  num age;

  Person(String name, num age) {
    this.name = name;
    this.age = age;
  }

}
```

当构造函数参数名称与字段名称相同时，我们可以使用构造函数简写来避免重复。现在来看一下使用构造函数简写后的示例：

```dart
class Person {
  String name;
  num age;

  Person(this.name, this.age);

}
```

我们在构造函数参数中使用了`this`关键字。请注意，`this`关键字指代当前实例。Dart 风格指南通常省略`this`关键字，并且你只应在出现名称冲突时使用它。

## 初始化列表

现在来看看类构造函数中另一个很棒的特性——初始化列表。在某些情况下，你可以在构造函数体运行之前初始化实例变量。你可以用逗号分隔初始化器，并使用构造函数的参数来初始化实例变量。请看这里：

```dart
class User {
  String name;
  String password;
  bool loggedin = false;

  User.fromJSON(Map json)
      : name = json['name'],
        loggedin = true,
        password = json['password'] {
    print('User initialized');
  }
}
```

## 重定向构造函数

当你定义构造函数时，可以将其重定向，这在子类构造函数中存在继承关系时特别有用。在这种情况下，我们可以重定向到父类的构造函数。如果类的实用性已明确，你也可以在类内部进行重定向。

```dart
class Person {
  //实例变量。
  String name;      // 该变量初始化为 null。
  num age;          // 该变量初始化为 null。
  num children = 0; // 该变量初始化为 0。

  // 构造函数。
  Person(String n, num a) {
    name = n;
    age = a;
  }

  Person.withoutChildren(String n, num a) : this(n, a);

  // 发送问候的方法。
  void sayHello() => print('Hi my name is $name and I\'m $age years old.');
}

void main() {
  var p = new Person.withoutChildren('Alice', 19);
  p.sayHello(); // Hi my name is Alice and I'm 19 years old.
}
```

## 常量构造函数

正如我们之前讨论的，还有常量构造函数。如果你知道某个对象在整个应用程序执行过程中不会改变，就必须使用这些构造函数。使用 `const` 创建带有常量构造函数的类，并确保所有实例变量通过 `final` 或 `const` 成为常量。

```dart
class Origin {
  final num x;
  final num y;
  const Origin(this.x, this.y);
}
```

## 工厂构造函数

最后，让我们谈谈工厂构造函数。当你使用工厂构造函数来实例化一个类时，不会创建新实例；而是从缓存中检索对象，因此这可以在你的应用程序中节省大量内存。

当你想要将对象的创建与其实现分离时，通常会使用工厂构造函数，并且在需要在运行时从多个可互换的类中进行选择时，它们非常有用。

在其他语言中，也会使用工厂模式，但你必须结合使用静态方法、类工具等。Dart 已经包含了这种模式，你可以原生地使用它。示例如下：

```dart
class Boss {
  // Boss 名称
  String name;

  // 用于存储已创建实例的缓存。
  static final Map<String, Boss> _cache = <String, Boss>{};

  Boss._internal(this.name);

  // 这是我们的工厂构造函数。
  factory Boss(String name) {
    if (_cache.containsKey(name)) {
      return _cache[name];
    } else {
      final boss = new Boss._internal(name);
      _cache[name] = boss;
      return boss;
    }
  }

  void sayHello() => print('Hi I\'m $name, the Boss!!');
}

void main() {
  var j1 = new Boss('Bruce Springsteen');
  var j2 = new Boss('Bruce Springsteen');
  j1.sayHello(); // Hi I'm Bruce Springsteen, the Boss!!
  j2.sayHello(); // Hi I'm Bruce Springsteen, the Boss!!
  print(j1 == j2); // true.
}
```

注意 `j1` 和 `j2` 实际上是同一个对象。

## 方法

在前面的一系列示例中，我们已经看到了各种类方法。方法为你的对象赋予了功能。它是在类内部定义的函数，确保对象具有有用的特性。

```dart
class Person {
  // 实例变量
  String name;      // 该变量初始化为 null。
  num age;          // 该变量初始化为 null。
  num children = 0; // 该变量初始化为 0。

  // 构造函数。
  Person(this.name, this.age);

  void sayHello() => print('Hi my name is $name and I\'m $age years old.');
  void work() => print('Working ..');
  void eat() => print('Ummm delicious !');
  void sleep() => print('Good Night.. ZZZZZZZZ');
  void getSomeFun() => print('I love play HayDay');
}

void main() {
  var p1 = new Person('Mary', 19);
  p1.sayHello();   // Hi my name is Mary and I'm 19 years old.
  p1.eat();        // Ummm delicious !
  p1.work();       // Working...
  p1.eat();        // Ummm delicious !
  p1.getSomeFun(); // I love play HayDay
  p1.sleep();      // Good Night.. ZZZZZZZZ
}
```

# Dart 类与面向对象编程

除了对象的实例方法之外，还有我们之前讨论过的 getter 和 setter，Dart 会自动创建它们。但是，如果你需要为任何类创建 `getter` 或 `setter`，也是可以的。请看这里：

```dart
class Person {
  // 实例变量
  String name;      // 该变量初始化为 null。
  num age;          // 该变量初始化为 null。
  num children = 0; // 该变量初始化为 0。

  Person(this.name, this.age);

  bool get isParent => (children > 0);
  set parent(bool p) => (p == true) ? children = 1 : children = 0;
}

void main() {
  var p1 = new Person('Mary', 19);
  print(p1.isParent); // false
  p1.parent = true;
  print(p1.isParent); // true
  print(p1.children); // 1
}
```

在定义你的 getter 和 setter 方法时，应该按照 Dart 风格指南的建议使用缩写形式；你必须为 getter 方法的返回值和 setter 方法的参数定义类型注解。

当你定义一个类时，也可以重写你在前几章中学到的运算符，例如 `+`、`-` 等。

假设你有一个定义 GPS 位置的类。如果你想要相加或相减两个 GPS 位置并得到第三个 GPS 位置作为结果，你可能需要定义运算符 `+` 和 `-`。以下是如何实现的示例：

```dart
class GPS {
  num latitude;
  num longitude;

  GPS(this.latitude, this.longitude);

  GPS operator +(GPS g) {
    return new GPS(latitude + g.latitude, longitude + g.longitude);
  }

  GPS operator -(GPS g) {
    return new GPS(latitude - g.latitude, longitude - g.longitude);
  }
}

void main() {
  var g1 = new GPS(40.311235, 32.87578786);
  var g2 = new GPS(38.642331, 41.79786401);
  var g3 = g1 + g2;
}
```

你可以在类中重写的运算符如表 18-1 所示。

**表 18-1.** 可重写的运算符

| 运算符 |

| --- |

| `<` | `+` | `|` | `[]` | `>` |

| `/` | `^` | `[]=` | `<=` | `~/` |

| `&` | `~` | `>=` | `*` | `<<` |

| `==` | `-` | `%` | `>>` | |

## 继承

继承允许你通过向继承自父类的类添加新行为、更多信息或更多功能，从而从现有类创建新类，这样就能避免对已实现的代码进行重新设计、修改和验证。

在 Dart 中，你可以使用关键字 `extends` 创建子类，并使用关键字 `super` 引用父类：

```dart
// 动物的基类
class Animal {
  String species;
  String variety;
  Animal(this.species, this.variety);
  void breathe() {
    print('正在配置呼吸系统...');
    print('呼吸系统配置完成！');
  }
  void eat() {
    print('正在配置消化系统...');
    print('消化系统配置完成！');
  }
}

// 狗的实体类
class Dog extends Animal {
  String colour;
  num paws;
  Dog(String variety, String color, num paws) : super('mammal', variety) {
    this.colour = colour;
    this.paws = paws;
  }
  void breathe() {
    super.breathe();
    print('我正在用口鼻呼吸');
  }
}

void main() {
  var p = new Dog('Golden Retriever', 'yellow',  4);
  p.breathe(); // 正在配置呼吸系统...
                // 呼吸系统配置完成！
                // 我正在用口鼻呼吸
  p.eat();      // 正在配置消化系统...
                // 消化系统配置完成！
}
```

在子类中，你可以创建新的实例变量或新方法；你也可以重写父类的方法。每当你需要引用父类的方法或实例变量时，请使用关键字 `super`。

在讨论继承时，我们必须说明：构造函数不会被继承，命名构造函数同样不会被继承。

子类不会继承父类的构造函数。如果没有为新子类定义构造函数，那么它将拥有 Dart 创建的隐式无参构造函数：

```dart
class Animal {
  String name;
  String type;
  String breed;
  num age;
  num paws;
  Animal();
  Animal.json(Map data) {
    name = data ['name'];
    type = data ['type'];
    breed = data ['breed'];
    age = data ['age'];
    paws = data ['paws'];
  }
}

class Dog extends Animal {
  Dog.json(Map data) : super.json(data);
}
```

注意：要在子类中执行父类的构造函数，你必须显式地这么做。你必须在子类中定义构造函数，然后在构造函数内部使用关键字 `super` 来调用父类的构造函数。

## 静态变量和静态方法

在 Dart 中，当你定义类时，可以创建静态方法和静态变量。静态意味着你无需实例化该类即可使用它们，它们的作用域局限于定义它们的类，但其生命周期是永久的。

要创建静态方法或变量，只需使用关键字 `static` 即可。

```dart
class Car {
  static num maximum_speed = 120;
}

void main() {
  print(Car.maximum_speed); // 120
}
```

静态方法不作用于实例，因此它们不能使用保留关键字 `this`。

```dart
class _CryptoUtils {
  static String bytesToHex(List<int> bytes) {
    var result = new StringBuffer();
    for (var part in bytes) {
      result.write('${part < 16 ? '0' : ''}${part.toRadixString(16)}');
    }
    return result.toString();
  }
}

void main() {
  print(_CryptoUtils.bytesToHex([6,4,7,8,1,0])); // 060407080100
}
```

提示：Dart 风格指南建议，对于应用程序中常用的任务或实用程序，使用全局函数而非包含静态方法的类。

## 总结

在本章中，我们学习了：

*   如何在 Dart 中创建类

*   什么是实例变量和实例方法

*   我们可以在 Dart 中使用的不同类型的构造函数

*   关于构造函数的快捷方式和初始化列表

*   如何从父类创建子类，以及如何调用父类的方法或构造函数

*   什么是静态变量和静态方法，以及如何在你的类中定义它们