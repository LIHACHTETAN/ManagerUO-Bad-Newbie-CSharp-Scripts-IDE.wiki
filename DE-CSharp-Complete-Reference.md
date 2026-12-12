[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# Komplette Bauanleitung C#

Die Versionsspalte kennzeichnet das Ziel dieses Nachschlagewerks oder den Vorschauzustand. In der Versionshistorie steht, wann eine Sprachfunktion eingeführt wurde. [C#-Versionshistorie](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [Funktionen von C# 14](DE-CSharp-14-Examples)

In sich geschlossene Beispiele beschreiben häufige C# 14: einzelne `.cs`-Programme mit Haupt- oder Top-Level-Code, mehreren Dateien `.csproj` und speziell gekennzeichnetem `.csx`. Jedes Programm wird separat gestartet. `Console.WriteLine` schreibt auf die Konsole; Verwenden Sie für das Spielprotokoll `context.UO.Print(...)` in ICSharpScript oder `UO.Print(...)` in .csx.

[Praktischer Leitfaden](DE-CSharp-Language-Manual) · [Programmstruktur](DE-CSharp-Structure) · [Gruppen UO](DE-UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

Ergebnis:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Schlüsselwörter und Kontexte

| Bau | Erklärungen und vollständige Beispiele | Status |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](DE-CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](DE-CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](DE-CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](DE-CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](DE-CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](DE-CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](DE-CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](DE-CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](DE-CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](DE-CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](DE-CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](DE-CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](DE-CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](DE-CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](DE-CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](DE-CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](DE-CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](DE-CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](DE-CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](DE-CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](DE-CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](DE-CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](DE-CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](DE-CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](DE-CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](DE-CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](DE-CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](DE-CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](DE-CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](DE-CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](DE-CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](DE-CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](DE-CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](DE-CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](DE-CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](DE-CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](DE-CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](DE-CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](DE-CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](DE-CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](DE-CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](DE-CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](DE-CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](DE-CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](DE-CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](DE-CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](DE-CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](DE-CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](DE-CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](DE-CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](DE-CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](DE-CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](DE-CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](DE-CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](DE-CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](DE-CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](DE-CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](DE-CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](DE-CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](DE-CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](DE-CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](DE-CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](DE-CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](DE-CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](DE-CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](DE-CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](DE-CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](DE-CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](DE-CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](DE-CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](DE-CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](DE-CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](DE-CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](DE-CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](DE-CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](DE-CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](DE-CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](DE-CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](DE-CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](DE-CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](DE-CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](DE-CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](DE-CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](DE-CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](DE-CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](DE-CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](DE-CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](DE-CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](DE-CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](DE-CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](DE-CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](DE-CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](DE-CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](DE-CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](DE-CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](DE-CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](DE-CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](DE-CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](DE-CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](DE-CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](DE-CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C#: `managed` – Funktionszeiger-Aufrufkonvention](DE-CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](DE-CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](DE-CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](DE-CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](DE-CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](DE-CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](DE-CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](DE-CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](DE-CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C#: `partial` ist Teiltyp](DE-CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C#: `partial` ist ein Teilbegriff](DE-CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](DE-CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](DE-CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](DE-CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](DE-CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](DE-CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](DE-CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](DE-CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C#: `unmanaged` – Funktionszeiger-Aufrufkonvention](DE-CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C#: `unmanaged` ist eine Typparameterbeschränkung](DE-CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](DE-CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](DE-CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C#: `when` – Filterbedingung](DE-CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C#: `where` ist eine Typparameterbeschränkung](DE-CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](DE-CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](DE-CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](DE-CSharp-Keyword-yield) | C# 14 |

## Operatoren und Ausdrücke

- [Arithmetik](DE-CSharp-Operator-Arithmetic)
- [Inkrementieren und Dekrementieren](DE-CSharp-Operator-Increment)
- [Vergleich](DE-CSharp-Operator-Comparison)
- [Gleichheit](DE-CSharp-Operator-Equality)
- [Logische Operationen](DE-CSharp-Operator-Logical)
- [Bits und Verschiebungen](DE-CSharp-Operator-Bitwise)
- [Aufgabe](DE-CSharp-Operator-Assignment)
- [Wert bei null](DE-CSharp-Operator-Null-Coalescing)
- [Bedingter Ausdruck](DE-CSharp-Operator-Conditional)
- [Mitglieder, Aufruf und Indizierung](DE-CSharp-Operator-Member-Access)
- [Nullable-Warnung unterdrücken](DE-CSharp-Operator-Null-Forgiving)
- [Endindizes und -bereiche](DE-CSharp-Operator-Index-Range)
- [Sammlungen und Verbreitung](DE-CSharp-Operator-Collection-Expression)
- [Lambda-Ausdrücke und Körperausdrücke](DE-CSharp-Operator-Lambda)
- [Explizite Konvertierung](DE-CSharp-Operator-Cast)
- [Spitzname-Qualifikationsmerkmal](DE-CSharp-Operator-Alias-Qualifier)
- [Operationen mit Zeigern](DE-CSharp-Operator-Pointer)
- [Stringformen](DE-CSharp-Operator-Interpolation)
- [Zuweisung über null-bedingt](DE-CSharp-Operator-Null-Conditional-Assignment)

## Richtlinien

- [Bedingte Kompilierung](DE-CSharp-Directive-Conditional)
- [Symbole kompilieren](DE-CSharp-Directive-Define)
- [Nullable-context](DE-CSharp-Directive-Nullable)
- [Code reduzieren](DE-CSharp-Directive-Region)
- [Compiler-Meldung](DE-CSharp-Directive-Warning)
- [Expliziter Kompilierungsfehler](DE-CSharp-Directive-Error)
- [Diagnosemanagement](DE-CSharp-Directive-Pragma)
- [Anzeige der Originalpositionen](DE-CSharp-Directive-Line)
- [Anschließen von .csx-Quellen](DE-CSharp-Directive-Load)
- [Baugruppe mit .csx verbinden](DE-CSharp-Directive-Reference)

C#-Syntax- und .NET-Bibliotheken sind unterschiedliche Ebenen: Für zusätzliche Bibliotheken werden Abhängigkeiten in .csproj deklariert. Zur Vervollständigung des aktuellen offiziellen Katalogs sind Vorschauseiten enthalten, die die Anforderungen an die zukünftige Plattform deutlich machen.

Offizieller Katalog: [Schlüsselwörter Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) und [Operatoren Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).
