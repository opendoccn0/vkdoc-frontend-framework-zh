# 更多关于 JavaScript 模块的内容

模块包含在 JavaScript 和 TypeScript 文件中。每个文件只能有一个模块。每个文件可以导入和导出多个项目，例如类、对象、函数和常量。

## 导入和导出代码的主要方式

要导出项目，请使用 `export` 关键字。每个文件可以有一个默认导出，同时可以导出多个其他项目。清单 3-11 导出了一个 `Array` 对象和另外两个函数。`superheroes` 数组被导出为默认项。

```typescript
const superheroes: SuperHero[] = [
{
name: "batman",
creators: ["Bob Kane", "Bill Finger"],
firstAppearance: "Year 1939",
livesIn: "Gotham City",
},
{
name: "Chhota Bheem",
creators: [
"Raj Viswanadha",
"Arun Shendurnikar",
"Nidhi Anand"
],
firstAppearance: "Year 2008",
livesIn: "India",
},
];
export default superheroes;
function findSuperhero(name: string): SuperHero[] {
return superheroes.find(x => x.name === name);
}
export function getSuperheroLocation(name: string): string {
return findSuperhero(name).livesIn;
}
export function getSuperheroCreators(name: string): string {
return findSuperhero(name).creators;
}
```
清单 3-11 导出 JavaScript 模块

请注意，我们没有导出 `findSuperhero` 函数。因此，我们无法在模块或文件外部访问它。它对模块来说是私有的。其他函数是公开的 API，供其他模块使用。

在另一个文件中，导入并使用这些函数和对象。在清单 3-12 中，请注意默认导出的语法不包含在括号内。

```typescript
import superheroes, {getSuperheroCreators, getSuperheroLocation} from './superhero';
```
清单 3-12 导入 JS 模块

在清单 3-11 和清单 3-12 中，`getSuperheroCreators` 和 `getSuperheroLocation` 被称为命名导出。可以有多个命名导出。导入 JavaScript 代码（在本例中为函数）的文件通过其名称来标识函数。这意味着它不能是匿名函数。

然而，一个模块只有一个默认导出。因此，它可以是匿名的。我们可以将清单 3-13 重写为默认导出一个匿名数组对象。

```typescript
export default [
{
name: "batman",
creators: ["Bob Kane", "Bill Finger"],
firstAppearance: "Year 1939",
livesIn: "Gotham City",
},
{
name: "Chhota Bheem",
creators: [
"Raj Viswanadha",
"Arun Shendurnikar",
"Nidhi Anand"],
firstAppearance: "Year 2008",
livesIn: "India",
},
];
```
清单 3-13 数组对象的匿名默认导出

我们使用清单 3-14 导入此代码。对象的名称可以是任何内容。

```typescript
import aCustomObjectName from './superhero';
```
清单 3-14 导入匿名对象

这也同样适用于匿名函数（参见清单 3-15）。

```typescript
export default function (name: string): string {
// 函数定义
}
```
清单 3-15 导出匿名函数

## 全部导入

要从一个模块导入所有函数、常量和类，请使用以下语法。

```typescript
import * as heroApi from './superhero'
```

这会在导入的 TypeScript 文件中创建一个变量 `heroApi`。使用函数或常量名称访问命名导入。

```typescript
heroApi.getSuperheroCreators("batman")
```

使用 `default` 关键字访问默认导出。

```typescript
heroApi.default
```

你可以使用以下语法重命名默认导入。请注意，`getSuperheroCreators` 通过 `as` 关键字被重命名为 `renamedSuperheroCreators`。

```typescript
import superheroes, {getSuperheroCreators as renamedSuperheroCreators, getSuperheroLocation} from './superhero'
```

在类或函数中使用自定义名称访问它。

```typescript
renamedSuperheroCreators("batman")
```

## 结论

在使用 Angular、JavaScript 或 TypeScript 开发复杂应用程序时，理解模块系统非常重要。在本章中，我们首先介绍了 ES6/ES2015 模块系统。本章描述了导入和导出 JavaScript 和 TypeScript 类、函数、常量等的基础知识。

接下来，本章介绍了 Angular 模块。它解释了如何使用 `NgModule` 装饰器创建 Angular 模块。涵盖了 `NgModule` 装饰器内字段的用法。这些字段及其值作为 Angular 模块的元数据。

本章通过 Superheroes 示例应用程序描述了逻辑分组和代码组织。最后，本章详细阐述了 ES6 模块的语法和用法。