[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# 完整的建造指南C#

版本欄標示本參考資料的目標版本或預覽狀態。語法首次出現的版本可查閱版本歷程。 [C# 版本歷程](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [C# 14 功能](ZH-TW-CSharp-14-Examples)

獨立的範例描述了常見的C#14：具有主或頂級程式碼的單一`.cs`程序，多檔案`.csproj`和特別標記的`.csx`。每個程序都是單獨啟動的。 `Console.WriteLine`写入控制台；对于游戏日志，请使用 ICSharpScript 中的 `context.UO.Print(...)` 或 .csx 中的 `UO.Print(...)`。

[實用指南](ZH-TW-CSharp-Language-Manual) · [程式結構](ZH-TW-CSharp-Structure) ​​· [群組UO](ZH-TW-UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### 簡單範例 (Example.cs)

請將此範例另存為 `Example.cs`，並與本頁其他範例分開執行。

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

結果:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## 關鍵字和上下文

|建築 |解釋與完整範例 |狀態 |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](ZH-TW-CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](ZH-TW-CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](ZH-TW-CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](ZH-TW-CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](ZH-TW-CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](ZH-TW-CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](ZH-TW-CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](ZH-TW-CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](ZH-TW-CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](ZH-TW-CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](ZH-TW-CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](ZH-TW-CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](ZH-TW-CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](ZH-TW-CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](ZH-TW-CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](ZH-TW-CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](ZH-TW-CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](ZH-TW-CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](ZH-TW-CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](ZH-TW-CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](ZH-TW-CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](ZH-TW-CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](ZH-TW-CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](ZH-TW-CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](ZH-TW-CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](ZH-TW-CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](ZH-TW-CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](ZH-TW-CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](ZH-TW-CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](ZH-TW-CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](ZH-TW-CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](ZH-TW-CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](ZH-TW-CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](ZH-TW-CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](ZH-TW-CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](ZH-TW-CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](ZH-TW-CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](ZH-TW-CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](ZH-TW-CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](ZH-TW-CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](ZH-TW-CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](ZH-TW-CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](ZH-TW-CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](ZH-TW-CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](ZH-TW-CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](ZH-TW-CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](ZH-TW-CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](ZH-TW-CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](ZH-TW-CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](ZH-TW-CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](ZH-TW-CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](ZH-TW-CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](ZH-TW-CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](ZH-TW-CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](ZH-TW-CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](ZH-TW-CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](ZH-TW-CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](ZH-TW-CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](ZH-TW-CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](ZH-TW-CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](ZH-TW-CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](ZH-TW-CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](ZH-TW-CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](ZH-TW-CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](ZH-TW-CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](ZH-TW-CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](ZH-TW-CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](ZH-TW-CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](ZH-TW-CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](ZH-TW-CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](ZH-TW-CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](ZH-TW-CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](ZH-TW-CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](ZH-TW-CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](ZH-TW-CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](ZH-TW-CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](ZH-TW-CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](ZH-TW-CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](ZH-TW-CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](ZH-TW-CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](ZH-TW-CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](ZH-TW-CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](ZH-TW-CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](ZH-TW-CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](ZH-TW-CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](ZH-TW-CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](ZH-TW-CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](ZH-TW-CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](ZH-TW-CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](ZH-TW-CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](ZH-TW-CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](ZH-TW-CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](ZH-TW-CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](ZH-TW-CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](ZH-TW-CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](ZH-TW-CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](ZH-TW-CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](ZH-TW-CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](ZH-TW-CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](ZH-TW-CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](ZH-TW-CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C#: `managed` — 函數指標呼叫約定](ZH-TW-CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](ZH-TW-CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](ZH-TW-CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](ZH-TW-CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](ZH-TW-CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](ZH-TW-CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](ZH-TW-CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](ZH-TW-CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](ZH-TW-CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C#: `partial` 是部分類型](ZH-TW-CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C#: `partial` 是部分項](ZH-TW-CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](ZH-TW-CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](ZH-TW-CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](ZH-TW-CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](ZH-TW-CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](ZH-TW-CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](ZH-TW-CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](ZH-TW-CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C#: `unmanaged` — 函數指標呼叫約定](ZH-TW-CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C#: `unmanaged` 是型別參數限制](ZH-TW-CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](ZH-TW-CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](ZH-TW-CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C#: `when` — 過濾條件](ZH-TW-CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C#: `where` 是型別參數限制](ZH-TW-CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](ZH-TW-CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](ZH-TW-CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](ZH-TW-CSharp-Keyword-yield) | C# 14 |

## 運算符和表達式

- [算術](ZH-TW-CSharp-Operator-Arithmetic)
- [遞增與遞減](ZH-TW-CSharp-Operator-Increment)
- [比較](ZH-TW-CSharp-Operator-Comparison)
- [平等](ZH-TW-CSharp-Operator-Equality)
- [邏輯運算](ZH-TW-CSharp-Operator-Logical)
- [位元與移位](ZH-TW-CSharp-Operator-Bitwise)
- [作業](ZH-TW-CSharp-Operator-Assignment)
- [null處的值](ZH-TW-CSharp-Operator-Null-Coalescing)
- [條件式](ZH-TW-CSharp-Operator-Conditional)
- [成員、呼叫與索引](ZH-TW-CSharp-Operator-Member-Access)
- [抑制可空警告](ZH-TW-CSharp-Operator-Null-Forgiving)
- [結束索引與範圍](ZH-TW-CSharp-Operator-Index-Range)
- [收藏與傳播](ZH-TW-CSharp-Operator-Collection-Expression)
- [Lambda表達式與主體表達式](ZH-TW-CSharp-Operator-Lambda)
- [明確轉換](ZH-TW-CSharp-Operator-Cast)
- [暱稱限定符](ZH-TW-CSharp-Operator-Alias-Qualifier)
- [指針操作](ZH-TW-CSharp-Operator-Pointer)
- [字串形式](ZH-TW-CSharp-Operator-Interpolation)
- [透過null條件賦值](ZH-TW-CSharp-Operator-Null-Conditional-Assignment)

## 指令

- [條件編譯](ZH-TW-CSharp-Directive-Conditional)
- [編譯符號](ZH-TW-CSharp-Directive-Define)
- [可空上下文](ZH-TW-CSharp-Directive-Nullable)
- [程式碼崩潰](ZH-TW-CSharp-Directive-Region)
- [編譯器訊息](ZH-TW-CSharp-Directive-Warning)
- [明確編譯錯誤](ZH-TW-CSharp-Directive-Error)
- [診斷管理](ZH-TW-CSharp-Directive-Pragma)
- [原始位置顯示](ZH-TW-CSharp-Directive-Line)
- [連接.csx源](ZH-TW-CSharp-Directive-Load)
- [將組件連接到.csx](ZH-TW-CSharp-Directive-Reference)

C#-語法和.NET庫是不同層級的：對於其他函式庫，依賴項在.csproj中宣告。包含預覽頁面是為了確保目前官方目錄的完整性，並明確指出未來平台的要求。

官方目錄：[關鍵字Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/)和[運算子Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/)。
