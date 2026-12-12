[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# Полный справочник конструкций C#

Версия в таблице означает целевую версию справочника или пометку предварительной возможности. Даты появления отдельных конструкций приведены в истории версий языка. [История версий C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [Возможности C# 14](RU-CSharp-14-Examples)

Самодостаточные примеры описывают обычный C# 14: отдельные `.cs` программы с Main или верхнеуровневым кодом, многофайловые `.csproj` и специально обозначенные `.csx`. Каждое приложение запускается отдельно. `Console.WriteLine` пишет в консоль; Для игрового журнала используйте `context.UO.Print(...)` в ICSharpScript или `UO.Print(...)` в .csx.

[Практическое руководство](RU-CSharp-Language-Manual) · [Структура программы](RU-CSharp-Structure) · [Группы UO](RU-UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### Простой пример (Example.cs)

Сохраните этот пример отдельно как `Example.cs`. Запускайте его независимо от остальных примеров страницы.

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

## Ключевые слова и контексты

| Конструкция | Объяснения и примеры | Статус |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](RU-CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](RU-CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](RU-CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](RU-CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](RU-CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](RU-CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](RU-CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](RU-CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](RU-CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](RU-CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](RU-CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](RU-CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](RU-CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](RU-CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](RU-CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](RU-CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](RU-CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](RU-CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](RU-CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](RU-CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](RU-CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](RU-CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](RU-CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](RU-CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](RU-CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](RU-CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](RU-CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](RU-CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](RU-CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](RU-CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](RU-CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](RU-CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](RU-CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](RU-CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](RU-CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](RU-CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](RU-CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](RU-CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](RU-CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](RU-CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](RU-CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](RU-CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](RU-CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](RU-CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](RU-CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](RU-CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](RU-CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](RU-CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](RU-CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](RU-CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](RU-CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](RU-CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](RU-CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](RU-CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](RU-CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](RU-CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](RU-CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](RU-CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](RU-CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](RU-CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](RU-CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](RU-CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](RU-CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](RU-CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](RU-CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](RU-CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](RU-CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](RU-CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](RU-CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](RU-CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](RU-CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](RU-CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](RU-CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](RU-CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](RU-CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](RU-CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](RU-CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](RU-CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](RU-CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](RU-CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](RU-CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](RU-CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](RU-CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](RU-CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](RU-CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](RU-CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](RU-CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](RU-CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](RU-CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](RU-CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](RU-CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](RU-CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](RU-CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](RU-CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](RU-CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](RU-CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](RU-CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](RU-CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](RU-CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](RU-CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](RU-CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C#: `managed` — угода виклику function pointer](RU-CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](RU-CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](RU-CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](RU-CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](RU-CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](RU-CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](RU-CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](RU-CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](RU-CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C#: `partial` — частковий тип](RU-CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C#: `partial` — частковий член](RU-CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](RU-CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](RU-CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](RU-CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](RU-CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](RU-CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](RU-CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](RU-CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C#: `unmanaged` — угода виклику function pointer](RU-CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C#: `unmanaged` — обмеження параметра типу](RU-CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](RU-CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](RU-CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C#: `when` — условие фильтра](RU-CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C#: `where` — обмеження параметра типу](RU-CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](RU-CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](RU-CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](RU-CSharp-Keyword-yield) | C# 14 |

## Оператори та вирази

- [Арифметика](RU-CSharp-Operator-Arithmetic)
- [Инкремент и декремент](RU-CSharp-Operator-Increment)
- [Сравнение](RU-CSharp-Operator-Comparison)
- [Равенство](RU-CSharp-Operator-Equality)
- [Логические операции](RU-CSharp-Operator-Logical)
- [Бети и оползни](RU-CSharp-Operator-Bitwise)
- [Присвоение](RU-CSharp-Operator-Assignment)
- [Значення при null](RU-CSharp-Operator-Null-Coalescing)
- [Умовний вираз](RU-CSharp-Operator-Conditional)
- [Члены, вызов и индексация](RU-CSharp-Operator-Member-Access)
- [Подавление nullable-предупреждение](RU-CSharp-Operator-Null-Forgiving)
- [Индексы с конца и диапазоны](RU-CSharp-Operator-Index-Range)
- [Коллекции и spread](RU-CSharp-Operator-Collection-Expression)
- [Лямбда-выражения и тела-выражения](RU-CSharp-Operator-Lambda)
- [Явне перетворення](RU-CSharp-Operator-Cast)
- [Квалификатор псевдонима](RU-CSharp-Operator-Alias-Qualifier)
- [Операции с указателями](RU-CSharp-Operator-Pointer)
- [строчные формы](RU-CSharp-Operator-Interpolation)
- [Присвоение через null-conditional](RU-CSharp-Operator-Null-Conditional-Assignment)

## Директиви

- [Условная компиляция](RU-CSharp-Directive-Conditional)
- [Символы компиляции](RU-CSharp-Directive-Define)
- [Nullable-контекст](RU-CSharp-Directive-Nullable)
- [Згортання коду](RU-CSharp-Directive-Region)
- [Сообщение компилятора](RU-CSharp-Directive-Warning)
- [Явная ошибка компиляции](RU-CSharp-Directive-Error)
- [Управление диагностикой](RU-CSharp-Directive-Pragma)
- [Отображение исходных позиций](RU-CSharp-Directive-Line)
- [Подключение .csx выходников](RU-CSharp-Directive-Load)
- [Подключение сборника к .csx](RU-CSharp-Directive-Reference)

C#-синтаксис и библиотеки .NET — разные уровни: для дополнительных библиотек объявляют зависимости в .csproj. Preview-страницы включены для полноты актуального официального каталога и четко обозначают требования к будущей платформе.

Официальный каталог: [ключевые слова Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) и [операторы Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).
