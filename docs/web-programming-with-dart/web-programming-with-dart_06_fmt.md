# 19. 隐式接口和抽象类

在本章中，我们将介绍 Dart 中的接口和抽象类。我们还将看到实现接口和继承父类之间的区别。

当你定义一个类时，Dart 会隐式地定义一个接口，该接口包含该类的所有实例成员和方法，以及它实现的其余接口的方法和实例成员。

简而言之，如果你想编写一个支持类 B 的 API（应用程序编程接口）但又不继承 B 实现的类 A，那么 A 类必须实现 B 接口。为此，在定义类时，你可以添加关键字 `implements`，后跟你想实现的类，并定义接口的实现。

让我们看一个例子来澄清这一点。我们将创建一个类及其隐式接口。然后我们将创建另一个类，该类将实现第一个类。

```dart
// 在 Animal 类的隐式接口中，包含了 speak() 方法
class Animal {
  String _name;       // 它存在于接口中，
                      // 但仅在 Animal 类中可见。
  Animal(this._name); // 构造函数不存在于接口中。
  void speak() => print('你好，我是一个动物，我的名字是 $_name');
}

// Animal 接口的实现。
class Dog implements Animal {
  String _name; // 必须定义它，因为
                // 它在 Animal 类中只是可见的。
  void speak() => print('你好，我是一只狗，我没有名字');
}

// 接收一个对象并执行其 speak() 方法的函数
sayHello(Animal animal) => animal.speak();

void main() {
  sayHello(new Animal('Boby')); // 你好，我是一个动物，我的名字是 Boby
  sayHello(new Dog());          // 你好，我是一只狗，我没有名字
}
```

在这个简单的例子中，我们在 `Dog` 类中实现了 `Animal` 接口。我们必须实现 `Animal` 类方法中的隐式接口中的所有内容，以及实例变量。我们实现了 `speak()` 方法和实例变量 `_name`，尽管后来它没有被使用。如果你查看 Dart SDK，你会发现这种机制非常普遍。图 19-1 提供了一个实现多个接口的例子，该例子可在 `dart:html` 中找到。

![A978-1-4842-0556-3_19_Fig1_HTML.jpg](img/A978-1-4842-0556-3_19_Fig1_HTML.jpg)

图 19-1. `Element` 类继承自 `Node` 并实现了 `GlobalEventHandlers`、`ParentNode` 和 `ChildNode` 的接口

在前面的示例中，你可以看到 `Element` 如何从 `Node` 扩展（extend）并实现了 `GlobalEventHandlers`、`ParentNode` 和 `ChildNode` 的接口。`implements` 允许你的类从多个类继承。

那么，`extends` 和 `implements` 有什么区别？正如我们在第 18 章中所看到的，当你想从父类创建子类并继承父类的实例成员时，使用关键字 `extends`。

子类将拥有父类中的所有方法和实例变量，但你无需像使用 `implements` 那样再次定义它们。让我们看一个关于 `extends` 和 `implements` 的简单示例。

```dart
class Animal {
  String name;
  Animal(this.name);
  void greet() => print('你好！');
}

class Dog extends Animal {
  Dog(String name):super(name);
  void eat() => print('正在吃...!');
}
```

`Dog` 类可以使用 `name` 和 `greet()`，并且无需再次定义它们。

```dart
class Animal {
  String name;
  Animal(this.name);
  void greet() => print('你好！');
  void eat() => print('正在吃...');
}

class Dog implements Animal {
  String name;
  Dog(this.name);
  void greet() => print('汪！');
  void eat() => print('唔....');
}
```

在 `Dog` 类中，必须定义接口中存在的 `name`、`greet()` 和 `eat()` 方法。`extends` 主要用于通过将通用代码提取到超类中来减少代码库。接口用于描述多个类共享的功能。在讨论接口时，必须了解抽象类。抽象类定义为普通类，但必须在类定义前使用关键字 `abstract`。

## 抽象类意味着什么？

在进行类层次结构设计时，有时会存在一种在所有类中都存在、但具体实现方式各不相同的行为。针对这种情况，我们使用抽象类。

抽象类定义了所有继承或实现该类的类所共有的行为。抽象类对于定义接口也非常有用。不仅类可以是抽象的，方法也可以是抽象的。过程相同：抽象方法将是所有类中都存在的通用函数，但它在每个不同的类中会有不同的工作方式。在定义抽象类或抽象方法时，通常它们会被定义而无具体实现，由实现该抽象类的类来定义代码。只有类使用 `abstract` 关键字定义。抽象方法只能通过省略其方法体来隐式定义。

```dart
// 定义 GeometricFigure 接口。它永远不会被实例化。
abstract class GeometricFigure {
  // 定义构造器、方法和实例变量。
  void draw(); // 抽象方法。
}

class Circle extends GeometricFigure {
  void draw() {
    // 在此处编写绘制圆形的代码。
  }
}
```

我们将看到另一个抽象类的例子以及如何使用它们。我们将创建两个抽象类来表示乐器和弦乐器，以及像 `ElectricGuitar`、`SpanishGuitar` 和 `BassGuitar` 这样的其他类如何使用这些抽象类。

```
// 所有乐器的抽象类。
abstract class Instrument {
  String name;
  void play();
}

// 所有弦乐器的抽象类。
abstract class StringedInstrument extends Instrument {
  int number_of_strings;
}

// 电吉他的具体类。
class ElectricGuitar extends StringedInstrument {
  String name;
  int number_of_strings;

  ElectricGuitar(this.name, this.number_of_strings);

  void play() {
    print('$name Electric Guitar with $number_of_strings strings playing rock !');
  }
}

// 西班牙吉他的具体类。
class SpanishGuitar extends StringedInstrument {
  String name;
  int number_of_strings;

  SpanishGuitar(this.name, this.number_of_strings);

  void play() {
    print('$name Spanish Guitar with $number_of_strings strings playing flamenco !');
  }
}

// 贝斯的具体类。
class BassGuitar extends StringedInstrument {
  String name;
  int number_of_strings;

  BassGuitar(this.name, this.number_of_strings);

  void play() {
    print('$name Bass Guitar with $number_of_strings strings playing Jazz !');
  }
}

void main() {
  ElectricGuitar eg = new ElectricGuitar('Fender', 6);
  eg.play(); // Fender Electric Guitar with 6 strings playing rock !

  SpanishGuitar sg = new SpanishGuitar('Manuel Rodriguez', 6);
  sg.play(); // Manuel Rodriguez Spanish Guitar with 6 strings playing flamenco !

  BassGuitar bg = new BassGuitar('Ibanez', 4);
  bg.play(); // Ibanez Bass Guitar with 4 strings playing Jazz !
}
```

我们已经讨论了隐式接口和抽象类。现在是时候谈谈混入了。混入是一种在多个类层次结构中重用类代码的方式。

你可以使用混入向类中注入功能，而无需使用继承。

要在 Dart 中定义混入，可以使用一个具有一些限制的抽象类。

* 创建一个继承自`Object`的类。在 Dart 中，所有类默认都继承自`Object`。

* 该类没有声明的构造器。

* 该类不包含`super`调用。

根据我们的先前乐器示例，我们可以修改`StringedInstrument`抽象类，并将其作为混入（`mixin`）用于吉他乐器类。下面来看看如何定义和使用混入。

```dart
// Instrument 继承自 Object
// 没有声明构造函数
// 没有调用 super
// 它是一个混入！
abstract class Instrument {
  String name;
  void play() => print('Playing $name ... ');
}

// StringedInstrument 继承自 Object
// 没有声明构造函数
// 没有调用 super
// 它是一个混入！
abstract class StringedInstrument {
  int number_of_strings;
  void tune() => print('Tunning $number_of_strings strings instrument ... ');
}

// 电吉他的具体类
class ElectricGuitar extends Object with Instrument, StringedInstrument {
  String name;
  int number_of_strings;
  ElectricGuitar(this.name, this.number_of_strings);
}

void main() {
  ElectricGuitar eg = new ElectricGuitar('Fender', 6);
  eg.tune(); // Tunning 6 strings instrument ...
  eg.play(); // Playing Fender ...
  print(eg is ElectricGuitar);     // true
  print(eg is StringedInstrument); // true
  print(eg is Instrument);         // true
}
```

如你所见，在这个例子中，你可以在`ElectricGuitar`对象上使用`play()`和`tune()`方法，而无需继承，这得益于混入。请注意，使用混入的类同时也是混入类型的一员。

我们修改了乐器示例以使用混入，是为了展示如何将类从继承改为混入。但这并不是理解混入的最佳示例。

通常，当你的类不适合“是一个”关系（`is-a`）时，应使用混入。正因如此，我们说上述代码并非混入的完美示例，因为`ElectricGuitar`是一种`Instrument`，它符合“是一个”关系。

让我们看另一个例子，将混入用于不适合“是一个”关系的类。假设你有一个管理产品的应用。你有不同类型的产品，例如光盘和书籍。你的类如下所示：

```dart
class Product {
  String name;
  double price;
  Product(this.name, this.price);
}

class Disc extends Product {
  String artist;
  String title;
  Disc(name, price, this.artist, this.title):super(name, price);
}

class Book extends Product {
  String isbn;
  String author;
  String title;
  Book(name, price, this.isbn, this.author, this.title):super(name, price);
}

void main() {
  var d = new Disc('Planes, trains and Eric', 19.95, 'Eric Clapton',
      'Planes, trains and Eric');
  var b = new Book('Web Programming with Dart', 31.99, '978-1-484205-57-0',
      'Moises Belchin & Patricia Juberias', 'Web Programming with Dart');
}
```

你有了一个新的后端，现在需要将产品的信息以 JSON 格式发送到后端。因此，你编写了一个名为`JSONSupport`的类，用于将`Product`对象转换为 JSON 并发送到后端，反之亦然。

你的任何产品都不适合与新的`JSONSupport`类构成“是一个”关系。因此，你可以使用混入将这个新功能添加到你的类中，而无需更改类层次结构。这是修改后的代码：

```dart
abstract class JSONSupport {
  convertToJSON() => print('Converting to JSON object ...');
  sendToBackend() => print('Sending to Backend ...');
}

class Product extends Object with JSONSupport {
  String name;
  double price;
  Product(this.name, this.price);
}

class Disc extends Product {
  String artist;
```

String title;

  Disc(name, price, this.artist, this.title):super(name, price);

}

class Book extends Product {

  String isbn;

  String author;

  String title;

  Book(name, price, this.isbn, this.author, this.title):super(name, price);

}

void main() {

  var d = new Disc('Planes, trains and Eric', 19.95, 'Eric Clapton',

      'Planes, trains and Eric');

  var b = new Book('Web Programming with Dart', 31.99, '978-1-484205-57-0',

      'Moises Belchin & Patricia Juberias', 'Web Programming with Dart');

  d.convertToJSON();

  b.sendToBackend();

}

```

如你所见，现在可以在`Disc`和`Book`对象上使用`.convertToJSON()`和`.sendToBackend()`方法，而无需更改这些类，这要归功于混入。

#### 总结

本章我们学习了：

*   什么是隐式接口以及如何使用它们。
*   如何实现接口。
*   `extends`和`implements`之间的区别。
*   什么是抽象类，以及如何在 Dart 中创建和使用它们。
*   什么是混入，以及如何通过混入为类添加新功能而无需继承。

# 20. 实现泛型和类型定义

正如本书多次提到的，Dart 是一种可选类型语言，这意味着你不需要在应用中指定变量的数据类型。然而，数据类型化对于源代码的自文档化非常有用，并且如果你需要维护应用，它能让你的工作更轻松。

如果你在应用中指明了数据类型，一些奇妙的事情就会发生：所有 Dart 工具都会开始为你工作，并在你工作时提供各种警告。这些警告可能指示函数参数之间的类型错误，或函数结果与变量赋值之间的类型错误。在像 Dart 这样的语言中提供明确的数据类型，就像对自己说一句：“嘿，记住这是个数字！”

这些也可以称为**类型注解**（type annotations），不要与**元数据注解**（metadata annotations）混淆。元数据由一系列注解组成，每个注解以`@`开头，后跟一个以标识符开头的常量表达式。这意味着你可以使用具有常量构造函数的类作为注解。元数据注解用于为代码提供额外信息。

在 Dart 中，有三种对所有 Dart 代码都可用的注解：`@deprecated`、`@override`和`@proxy`。让我们看一个例子：

```

class Person{

  @deprecated  // 使 Dart Editor 对使用 sayHello() 发出警告。

  void sayHello(String msg) => print(msg);

  void greet(String new_msg) => print(new_msg);

}

```

你可以创建自己的元数据注解，这可以简单到创建一个具有常量构造函数的类，如下所示。我们来创建一个名为`FixMe`的类，用于在代码中添加注解，以便修复错误或实现更好的实现。请看这里：

```

class FixMe {

  final String note;

  const FixMe(this.note);

}

class Person{

  @FixMe("Find better name")

  void eat() => print('eating...');

}

```

```

```markdown

#### 泛型

泛型（Generics）是用于集合的类型注解。在介绍映射（Map）和列表（List）时，你已经看到了如何指定映射或列表中元素的数据类型，这就是泛型的作用。

使用尖括号（`<..>`）紧跟数据类型，我们可以向 Dart 表明我们的列表或映射将包含该类型的元素。有两种不同的方式为集合添加类型注解：

```

List<int> l_num_1 = [1, 2, 3, 4, 5];

var l_num_2 = <int>[1, 2, 3, 4, 5];

```

它们之间有什么区别呢？第一种方式表明变量`l_num_1`是一个`List<int>`，而第二种方式表明该变量可以是任何类型，当前包含一个`int`类型的列表。当向列表中添加字符串时，第一种方式会产生警告，而第二种方式仅会产生提示。如果向变量赋值为字符串（替换掉列表），第一种方式会产生警告，而第二种方式不会产生任何警告或提示。

泛型能让 Dart 轻松验证你对集合元素执行的操作。Dart 会验证你添加的元素是否为`num`或`String`类型，并且如果你对这些对象执行了无效操作，它会向你发出警告。

泛型还能帮助你减少代码量。假设你创建了一个操作数据结构的类，你决定定义该结构的数据类型，以便在开发过程中利用数据类型检查和警告。你决定设定类型，并且使用`String`。后来，你发现自己写了一个很棒的类，这个类也可以用于操作包含`num`的其他数据结构。难道你需要复制这个类，然后只修改数据类型吗？

如果使用泛型，则无需复制已创建的类。你可以在你的类中使用一个`泛型`参数。通过这个泛型参数，你告诉 Dart 这个类可以管理任何数据类型。让我们看一个非常简单的例子来更好地理解这一点。我们将创建一个`cache`类来管理客户端侧的缓存。这个`cache`类非常棒，我们希望它能与任何数据类型一起使用。为此，我们将在`cache`类中使用泛型作为参数：

```

// 定义类并指明该参数可以是任何数据类型。

class Cache<T> {

  Map<String, T> _cache;

  // getByKey 将返回任何数据类型的值。

  T getByKey(String key) {

    if(_cache.containsKey(key)) {

      return _cache[key];

    }

    return null;

  }

  // setByKey 将存储任何数据类型的值。

  void setByKey(String key, T value) {

    _cache[key] = value;

  }

  Cache() {

    if(_cache == null) {

      _cache = {};

    }

  }

}

void main() {

  var strings = new Cache<String>();

  strings.setByKey('one', '1');

  print(strings.getByKey('one')); // '1'

  // 该语句将抛出异常

  // type 'int' is not a subtype of type 'String' of 'value'.

  strings.setByKey('two', 2);

  var numbers = new Cache<num>();

  numbers.setByKey('two', 2);

  print(numbers.getByKey('two')); // 2

  print(numbers.getByKey('one')); // null

  // 该语句将抛出异常

  // type 'String' is not a subtype of type 'num' of 'value'.

  numbers.setByKey('one', '1');

}

```

通过指明这个`泛型`参数，我们可以避免代码重复，同时继续享受类型注解带来的好处。你会在 Dart SDK 中看到许多使用泛型的例子。例如，`List`、`Map`和`Iterable`类就是使用泛型很好的例子。

这些数据类型注解非常有用，你可以在设计和编程阶段、即代码执行之前，通过它们来调试应用程序，从而获益。数据类型确实是一个强大而伟大的工具！现在我们来看另一个有用的工具：`typedef`。

#### Typedef

为了提供关于应用中函数的更多信息，你可以使用`typedef`。`typedef`本质上为函数签名提供了一个别名。Dart 中的函数是一等对象，因此它们可以作为参数传递给另一个函数，或者赋值给变量。让我们看一个例子来更好地理解`typedef`；我们将使用许多 JavaScript 开发者习惯使用的`callback`函数。

`callback`是一个作为参数传递给另一个函数的函数。在 JavaScript 世界中，由于内存泄漏问题，函数通常被赋值给一个变量，然后该变量作为参数传递。以下是一个简单的 JavaScript 示例：

```

var out = console.log;


# Dart 中的 `typedef` 与函数类型注解

## 问题引入

让我们看一个 Dart 中的类似情况，并了解如果不使用 `typedef` 会发生什么：

```dart
function login(user, password, out) {
  if (user == ''  or password == '') {
    out('Access error. Enter username and password');
  }
}
```

## 第一个示例：变量赋值导致的类型丢失

```dart
String formatLog(String msg, {int pos: 2}) {
  String cad = '';
  for(var i=0; i<pos; i++) {
    cad += '-';
  }
  return '${cad}${msg}';
}

void main() {
  var log = formatLog;
  var cad = 2 + log('My test message');
}
```

如果你看这个例子，你会发现它有一个明显的错误。在我们标记的行中，Dart Editor 应该提醒您不能将 `num` 与 `String`（`formatLog` 函数返回的值）连接。实际上，如果你运行这个例子，你会在 Dart Editor 中得到这个异常：`type 'String' is not a subtype of type 'num' of 'other'`。

为什么 Dart Editor 在编程时没有警告我们呢？因为我们将一个函数赋值给了一个没有数据类型注解的变量，Dart Editor 丢失了原始函数的数据类型。那么，我们该如何避免这种情况呢？

答案很简单：使用 `typedef`。

`typedef` 允许我们指明一个函数，即使它被赋值给变量或作为函数参数传递，也应该返回一个 `String` 类型的结果。

## 使用 `typedef` 进行变量赋值

现在让我们看看如何使用 `typedef` 来利用类型注解，即使我们将函数赋值给变量：

```dart
String formatLog(String msg, {int pos: 2}) {
  String cad = '';
  for(var i=0; i<pos; i++) {
    cad += '-';
  }
  return '${cad}${msg}';
}

typedef String LoggerOutputFunction(String msg, {int pos});

void main() {
  LoggerOutputFunction log = formatLog;
  var cad = 2 + log('My test message');
}
```

多亏了 `typedef`，我们可以在设计和编程应用程序时从 Dart Editor 获得警报。Dart Editor 会警告我们，不能将 `String` 与 `num` 连接。

![A978-1-4842-0556-3_20_Fig1_HTML.jpg](img/A978-1-4842-0556-3_20_Fig1_HTML.jpg)

Figure 20-1. Dart Editor 显示了类型警告，这要归功于新的 `typedef`

## 第二个示例：函数作为参数传递

让我们看看如何在使用函数作为参数传递给另一个函数时，利用 `typedef` 来进行数据类型检查。请看这个例子：

```dart
void log(String msg) => print(msg);

num sum(num a, num b, logger) {
  logger(a);
  logger('+');
  logger(b);
  var res = a + b;
  logger('=');
  logger(res);
  return res;
}

void main() {
  sum(4, 9, log);
}
```

我们现在有两个函数：`log` 打印消息，`sum` 将两个数字相加。我们将 `log` 作为参数传递给 `sum`。这段代码有什么问题？如果你运行这个例子，你会从 Dart 得到一个异常，提示类型 `int` 不是类型 `String` 的子类型（对于 `msg` 参数）。

在我们将 `log` 函数作为参数传递给 `sum` 的那一刻，Dart 丢失了关于 `log` 函数的返回类型和参数类型信息。正因如此，我们在编码应用时没有得到警告。

## 使用 `typedef` 进行参数类型检查

让我们看看如果添加一个 `typedef` 会发生什么：

```dart
void log(String msg) => print(msg);

typedef void Logger(String msg);

num sum(num a, num b, Logger logger) {
  logger(a);
  logger('+');
  logger(b);
  var res = a + b;
  logger('=');
  logger(res);
  return res;
}

void main() {
  sum(4, 9, log);
}
```