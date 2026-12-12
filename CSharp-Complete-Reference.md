[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# Повний довідник конструкцій C#

Стовпець версії в таблиці позначає ціль довідника або статус попереднього перегляду. Історію появи окремих конструкцій дивіться за посиланням. [Історія версій C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [Можливості C# 14](CSharp-14-Examples)

Самодостатні приклади описують звичайний C# 14: окремі `.cs` програми з Main або верхньорівневим кодом, багатофайлові `.csproj` та спеціально позначені `.csx`. Кожну програму запускають окремо. `Console.WriteLine` пише у консоль; для ігрового журналу застосовуйте `context.UO.Print(...)` в ICSharpScript або `UO.Print(...)` у .csx.

[Практичне керівництво](CSharp-Language-Manual) · [Структура програми](CSharp-Structure) · [Групи UO](UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### Простий приклад (Example.cs)

Збережіть цей приклад окремо як `Example.cs`. Запускайте його незалежно від інших прикладів на сторінці.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

Результат:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Ключові слова та контексти

| Конструкція | Пояснення та повні приклади | Статус |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C#: `managed` — угода виклику function pointer](CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C#: `partial` — частковий тип](CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C#: `partial` — частковий член](CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C#: `unmanaged` — угода виклику function pointer](CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C#: `unmanaged` — обмеження параметра типу](CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C#: `when` — умова фільтра](CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C#: `where` — обмеження параметра типу](CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](CSharp-Keyword-yield) | C# 14 |

## Оператори та вирази

- [Арифметика](CSharp-Operator-Arithmetic)
- [Інкремент і декремент](CSharp-Operator-Increment)
- [Порівняння](CSharp-Operator-Comparison)
- [Рівність](CSharp-Operator-Equality)
- [Логічні операції](CSharp-Operator-Logical)
- [Біти та зсуви](CSharp-Operator-Bitwise)
- [Присвоєння](CSharp-Operator-Assignment)
- [Значення при null](CSharp-Operator-Null-Coalescing)
- [Умовний вираз](CSharp-Operator-Conditional)
- [Члени, виклик та індексація](CSharp-Operator-Member-Access)
- [Пригнічення nullable-попередження](CSharp-Operator-Null-Forgiving)
- [Індекси з кінця та діапазони](CSharp-Operator-Index-Range)
- [Колекції та spread](CSharp-Operator-Collection-Expression)
- [Лямбда-вирази та тіла-вирази](CSharp-Operator-Lambda)
- [Явне перетворення](CSharp-Operator-Cast)
- [Кваліфікатор псевдоніма](CSharp-Operator-Alias-Qualifier)
- [Операції з покажчиками](CSharp-Operator-Pointer)
- [Рядкові форми](CSharp-Operator-Interpolation)
- [Присвоєння через null-conditional](CSharp-Operator-Null-Conditional-Assignment)

## Директиви

- [Умовна компіляція](CSharp-Directive-Conditional)
- [Символи компіляції](CSharp-Directive-Define)
- [Nullable-context](CSharp-Directive-Nullable)
- [Згортання коду](CSharp-Directive-Region)
- [Повідомлення компілятора](CSharp-Directive-Warning)
- [Явна помилка компіляції](CSharp-Directive-Error)
- [Керування діагностикою](CSharp-Directive-Pragma)
- [Відображення вихідних позицій](CSharp-Directive-Line)
- [Підключення .csx вихідників](CSharp-Directive-Load)
- [Підключення збірки до .csx](CSharp-Directive-Reference)

C#-синтаксис і бібліотеки .NET — різні рівні: для додаткових бібліотек оголошують залежності в .csproj. Preview-сторінки включені для повноти актуального офіційного каталогу та чітко позначають вимоги до майбутньої платформи.

Офіційний каталог: [ключові слова Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) та [оператори Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).
