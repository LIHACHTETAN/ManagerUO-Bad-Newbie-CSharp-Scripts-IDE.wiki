[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# 構築の完全ガイド C#

バージョン列は参照の対象バージョンやプレビュー状態を示します。各構文が最初に導入された時期は、バージョン履歴で確認してください。 [C# のバージョン履歴](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [C# 14 の機能](JA-CSharp-14-Examples)

自己完結型の例では、一般的な C# 14: メインまたはトップレベルのコード、複数ファイル `.csproj` および特別にマークされた `.csx` を含む個別の `.cs` プログラムについて説明します。各プログラムは個別に起動されます。 `Console.WriteLine` はコンソールに書き込みます。ゲームログには、ICSharpScript の `context.UO.Print(...)` または .csx の `UO.Print(...)` を使用します。

[実践ガイド](JA-CSharp-Language-Manual) · [プログラム構成](JA-CSharp-Structure) ​​· [グループ UO](JA-UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### 簡単な例 (Example.cs)

この例を `Example.cs` として別に保存し、このページの他の例とは独立して実行してください。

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

## キーワードとコンテキスト

|建設 |説明と完全な例 |ステータス |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](JA-CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](JA-CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](JA-CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](JA-CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](JA-CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](JA-CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](JA-CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](JA-CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](JA-CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](JA-CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](JA-CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](JA-CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](JA-CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](JA-CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](JA-CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](JA-CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](JA-CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](JA-CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](JA-CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](JA-CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](JA-CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](JA-CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](JA-CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](JA-CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](JA-CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](JA-CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](JA-CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](JA-CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](JA-CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](JA-CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](JA-CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](JA-CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](JA-CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](JA-CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](JA-CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](JA-CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](JA-CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](JA-CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](JA-CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](JA-CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](JA-CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](JA-CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](JA-CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](JA-CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](JA-CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](JA-CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](JA-CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](JA-CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](JA-CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](JA-CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](JA-CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](JA-CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](JA-CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](JA-CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](JA-CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](JA-CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](JA-CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](JA-CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](JA-CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](JA-CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](JA-CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](JA-CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](JA-CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](JA-CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](JA-CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](JA-CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](JA-CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](JA-CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](JA-CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](JA-CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](JA-CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](JA-CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](JA-CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](JA-CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](JA-CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](JA-CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](JA-CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](JA-CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](JA-CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](JA-CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](JA-CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](JA-CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](JA-CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](JA-CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](JA-CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](JA-CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](JA-CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](JA-CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](JA-CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](JA-CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](JA-CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](JA-CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](JA-CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](JA-CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](JA-CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](JA-CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](JA-CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](JA-CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](JA-CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](JA-CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](JA-CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C#: `managed` — 関数ポインター呼び出し規則](JA-CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](JA-CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](JA-CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](JA-CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](JA-CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](JA-CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](JA-CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](JA-CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](JA-CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C#: `partial` は部分型です](JA-CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C#: `partial` は部分用語です](JA-CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](JA-CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](JA-CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](JA-CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](JA-CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](JA-CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](JA-CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](JA-CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C#: `unmanaged` — 関数ポインター呼び出し規則](JA-CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C#: `unmanaged` は型パラメーター制約です](JA-CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](JA-CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](JA-CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C#: `when` — フィルター条件](JA-CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C#: `where` は型パラメーター制約です](JA-CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](JA-CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](JA-CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](JA-CSharp-Keyword-yield) | C# 14 |

## 演算子と式

- [算数](JA-CSharp-Operator-Arithmetic)
- [インクリメントとデクリメント](JA-CSharp-Operator-Increment)
- [比較](JA-CSharp-Operator-Comparison)
- [平等](JA-CSharp-Operator-Equality)
- [論理演算](JA-CSharp-Operator-Logical)
- [ビットとシフト](JA-CSharp-Operator-Bitwise)
- [課題](JA-CSharp-Operator-Assignment)
- [nullの値](JA-CSharp-Operator-Null-Coalescing)
- [条件式](JA-CSharp-Operator-Conditional)
- [メンバー、通話、インデックス作成](JA-CSharp-Operator-Member-Access)
- [null許容警告を抑制](JA-CSharp-Operator-Null-Forgiving)
- [インデックスと範囲の終了](JA-CSharp-Operator-Index-Range)
- [コレクションと拡散](JA-CSharp-Operator-Collection-Expression)
- [ラムダ式とボディ式](JA-CSharp-Operator-Lambda)
- [明示的な変換](JA-CSharp-Operator-Cast)
- [ニックネーム修飾子](JA-CSharp-Operator-Alias-Qualifier)
- [ポインタを使った操作](JA-CSharp-Operator-Pointer)
- [文字列フォーム](JA-CSharp-Operator-Interpolation)
- [null-条件付きによる代入](JA-CSharp-Operator-Null-Conditional-Assignment)

## 指令

- [条件付きコンパイル](JA-CSharp-Directive-Conditional)
- [コンパイルシンボル](JA-CSharp-Directive-Define)
- [Null 許容コンテキスト](JA-CSharp-Directive-Nullable)
- [コードの折りたたみ](JA-CSharp-Directive-Region)
- [コンパイラメッセージ](JA-CSharp-Directive-Warning)
- [明示的なコンパイル エラー](JA-CSharp-Directive-Error)
- [診断管理](JA-CSharp-Directive-Pragma)
- [初期位置の表示](JA-CSharp-Directive-Line)
- [.csxソースの接続](JA-CSharp-Directive-Load)
- [アセンブリを.csxに接続](JA-CSharp-Directive-Reference)

C#-syntax と .NET ライブラリは異なるレベルです。追加のライブラリの場合、依存関係は .csproj で宣言されます。現在の公式カタログを完全にするためにプレビュー ページが含まれており、将来のプラットフォームの要件を明確に示しています。

公式カタログ: [キーワード Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) および [演算子 Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/)。
