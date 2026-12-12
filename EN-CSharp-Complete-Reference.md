[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# Complete guide to constructions C#

The table marks the reference target or preview status. For the release that first introduced a construct, consult the C# version history. [C# version history](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [C# 14 features](EN-CSharp-14-Examples)

Self-contained examples describe common C# 14: individual `.cs` programs with Main or top-level code, multi-file `.csproj` and specially marked `.csx`. Each program is launched separately. `Console.WriteLine` writes to the console; for game log use `context.UO.Print(...)` in ICSharpScript or `UO.Print(...)` in .csx.

[Practical Guide](EN-CSharp-Language-Manual) · [Program Structure](EN-CSharp-Structure) · [Groups UO](EN-UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

Result:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Keywords and contexts

| Construction | Explanations and full examples | Status |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](EN-CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](EN-CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](EN-CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](EN-CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](EN-CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](EN-CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](EN-CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](EN-CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](EN-CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](EN-CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](EN-CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](EN-CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](EN-CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](EN-CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](EN-CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](EN-CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](EN-CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](EN-CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](EN-CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](EN-CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](EN-CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](EN-CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](EN-CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](EN-CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](EN-CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](EN-CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](EN-CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](EN-CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](EN-CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](EN-CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](EN-CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](EN-CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](EN-CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](EN-CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](EN-CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](EN-CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](EN-CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](EN-CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](EN-CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](EN-CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](EN-CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](EN-CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](EN-CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](EN-CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](EN-CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](EN-CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](EN-CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](EN-CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](EN-CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](EN-CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](EN-CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](EN-CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](EN-CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](EN-CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](EN-CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](EN-CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](EN-CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](EN-CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](EN-CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](EN-CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](EN-CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](EN-CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](EN-CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](EN-CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](EN-CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](EN-CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](EN-CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](EN-CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](EN-CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](EN-CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](EN-CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](EN-CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](EN-CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](EN-CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](EN-CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](EN-CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](EN-CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](EN-CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](EN-CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](EN-CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](EN-CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](EN-CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](EN-CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](EN-CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](EN-CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](EN-CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](EN-CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](EN-CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](EN-CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](EN-CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](EN-CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](EN-CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](EN-CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](EN-CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](EN-CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](EN-CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](EN-CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](EN-CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](EN-CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](EN-CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](EN-CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C#: `managed` — function pointer call convention](EN-CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](EN-CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](EN-CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](EN-CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](EN-CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](EN-CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](EN-CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](EN-CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](EN-CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C#: `partial` is partial type](EN-CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C#: `partial` is a partial term](EN-CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](EN-CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](EN-CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](EN-CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](EN-CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](EN-CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](EN-CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](EN-CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C#: `unmanaged` — function pointer call convention](EN-CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C#: `unmanaged` is a type parameter constraint](EN-CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](EN-CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](EN-CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C#: `when` — filter condition](EN-CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C#: `where` is a type parameter constraint](EN-CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](EN-CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](EN-CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](EN-CSharp-Keyword-yield) | C# 14 |

## Operators and expressions

- [Arithmetic](EN-CSharp-Operator-Arithmetic)
- [Increment and Decrement](EN-CSharp-Operator-Increment)
- [Comparison](EN-CSharp-Operator-Comparison)
- [Equality](EN-CSharp-Operator-Equality)
- [Logical operations](EN-CSharp-Operator-Logical)
- [Bits and Shifts](EN-CSharp-Operator-Bitwise)
- [Assignment](EN-CSharp-Operator-Assignment)
- [Value at null](EN-CSharp-Operator-Null-Coalescing)
- [Conditional Expression](EN-CSharp-Operator-Conditional)
- [Members, Calling and Indexing](EN-CSharp-Operator-Member-Access)
- [Suppress nullable-warning](EN-CSharp-Operator-Null-Forgiving)
- [End Indices and Ranges](EN-CSharp-Operator-Index-Range)
- [Collections and spread](EN-CSharp-Operator-Collection-Expression)
- [Lambda expressions and body expressions](EN-CSharp-Operator-Lambda)
- [Explicit conversion](EN-CSharp-Operator-Cast)
- [nickname qualifier](EN-CSharp-Operator-Alias-Qualifier)
- [Operations with pointers](EN-CSharp-Operator-Pointer)
- [String forms](EN-CSharp-Operator-Interpolation)
- [Assignment via null-conditional](EN-CSharp-Operator-Null-Conditional-Assignment)

## Directives

- [Conditional compilation](EN-CSharp-Directive-Conditional)
- [Compile Symbols](EN-CSharp-Directive-Define)
- [Nullable-context](EN-CSharp-Directive-Nullable)
- [Code Collapse](EN-CSharp-Directive-Region)
- [Compiler Message](EN-CSharp-Directive-Warning)
- [Explicit compilation error](EN-CSharp-Directive-Error)
- [Diagnostics Management](EN-CSharp-Directive-Pragma)
- [Display of original positions](EN-CSharp-Directive-Line)
- [Connecting .csx sources](EN-CSharp-Directive-Load)
- [Connect assembly to .csx](EN-CSharp-Directive-Reference)

C#-syntax and .NET libraries are different levels: for additional libraries, dependencies are declared in .csproj. Preview pages are included for the completeness of the current official catalog and clearly indicate the requirements for the future platform.

Official catalog: [keywords Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) and [operators Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).
