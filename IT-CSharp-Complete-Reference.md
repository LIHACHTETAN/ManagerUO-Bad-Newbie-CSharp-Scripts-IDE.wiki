[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# Guida completa alle costruzioni C#

La colonna della versione indica il target della guida o lo stato di anteprima. Per la versione che ha introdotto un costrutto, consulta la cronologia. [Cronologia delle versioni di C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [Funzionalità di C# 14](IT-CSharp-14-Examples)

Esempi autonomi descrivono comuni C# 14: programmi individuali `.cs` con codice principale o di livello superiore, multi-file `.csproj` e `.csx` appositamente contrassegnati. Ogni programma viene avviato separatamente. `Console.WriteLine` scrive sulla console; per il registro del gioco utilizzare `context.UO.Print(...)` in ICSharpScript o `UO.Print(...)` in .csx.

[Guida pratica](IT-CSharp-Language-Manual) · [Struttura del programma](IT-CSharp-Structure) · [Gruppi UO](IT-UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

Risultato:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Parole chiave e contesti

| Costruzione | Spiegazioni ed esempi completi | Stato |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](IT-CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](IT-CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](IT-CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](IT-CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](IT-CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](IT-CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](IT-CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](IT-CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](IT-CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](IT-CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](IT-CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](IT-CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](IT-CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](IT-CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](IT-CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](IT-CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](IT-CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](IT-CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](IT-CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](IT-CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](IT-CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](IT-CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](IT-CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](IT-CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](IT-CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](IT-CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](IT-CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](IT-CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](IT-CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](IT-CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](IT-CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](IT-CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](IT-CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](IT-CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](IT-CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](IT-CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](IT-CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](IT-CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](IT-CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](IT-CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](IT-CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](IT-CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](IT-CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](IT-CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](IT-CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](IT-CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](IT-CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](IT-CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](IT-CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](IT-CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](IT-CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](IT-CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](IT-CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](IT-CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](IT-CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](IT-CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](IT-CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](IT-CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](IT-CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](IT-CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](IT-CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](IT-CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](IT-CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](IT-CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](IT-CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](IT-CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](IT-CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](IT-CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](IT-CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](IT-CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](IT-CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](IT-CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](IT-CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](IT-CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](IT-CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](IT-CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](IT-CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](IT-CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](IT-CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](IT-CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](IT-CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](IT-CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](IT-CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](IT-CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](IT-CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](IT-CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](IT-CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](IT-CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](IT-CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](IT-CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](IT-CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](IT-CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](IT-CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](IT-CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](IT-CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](IT-CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](IT-CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](IT-CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](IT-CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](IT-CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](IT-CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C#: `managed` — convenzione di chiamata del puntatore a funzione](IT-CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](IT-CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](IT-CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](IT-CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](IT-CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](IT-CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](IT-CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](IT-CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](IT-CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C#: `partial` è di tipo parziale](IT-CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C#: `partial` è un termine parziale](IT-CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](IT-CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](IT-CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](IT-CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](IT-CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](IT-CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](IT-CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](IT-CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C#: `unmanaged` — convenzione di chiamata del puntatore a funzione](IT-CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C#: `unmanaged` è un vincolo di parametro di tipo](IT-CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](IT-CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](IT-CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C#: `when` — condizione del filtro](IT-CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C#: `where` è un vincolo di parametro di tipo](IT-CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](IT-CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](IT-CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](IT-CSharp-Keyword-yield) | C# 14 |

## Operatori ed espressioni

- [Aritmetica](IT-CSharp-Operator-Arithmetic)
- [Incremento e decremento](IT-CSharp-Operator-Increment)
- [Confronto](IT-CSharp-Operator-Comparison)
- [Uguaglianza](IT-CSharp-Operator-Equality)
- [Operazioni logiche](IT-CSharp-Operator-Logical)
- [Bit e spostamenti](IT-CSharp-Operator-Bitwise)
- [Assegnazione](IT-CSharp-Operator-Assignment)
- [Valore a null](IT-CSharp-Operator-Null-Coalescing)
- [Espressione condizionale](IT-CSharp-Operator-Conditional)
- [Membri, chiamate e indicizzazione](IT-CSharp-Operator-Member-Access)
- [Elimina avviso nullable](IT-CSharp-Operator-Null-Forgiving)
- [Fine indici e intervalli](IT-CSharp-Operator-Index-Range)
- [Collezioni e diffusione](IT-CSharp-Operator-Collection-Expression)
- [Espressioni lambda ed espressioni del corpo](IT-CSharp-Operator-Lambda)
- [Conversione esplicita](IT-CSharp-Operator-Cast)
- [qualificatore del soprannome](IT-CSharp-Operator-Alias-Qualifier)
- [Operazioni con puntatori](IT-CSharp-Operator-Pointer)
- [Forme stringa](IT-CSharp-Operator-Interpolation)
- [Assegnazione tramite null-condizionale](IT-CSharp-Operator-Null-Conditional-Assignment)

## Direttive

- [Compilazione condizionale](IT-CSharp-Directive-Conditional)
- [Compila Simboli](IT-CSharp-Directive-Define)
- [Contesto nullable](IT-CSharp-Directive-Nullable)
- [Comprimi codice](IT-CSharp-Directive-Region)
- [Messaggio del compilatore](IT-CSharp-Directive-Warning)
- [Errore esplicito di compilazione](IT-CSharp-Directive-Error)
- [Gestione diagnostica](IT-CSharp-Directive-Pragma)
- [Visualizzazione delle posizioni originali](IT-CSharp-Directive-Line)
- [Collegamento sorgenti .csx](IT-CSharp-Directive-Load)
- [Collega il gruppo a .csx](IT-CSharp-Directive-Reference)

Le librerie di sintassi C# e .NET sono livelli diversi: per le librerie aggiuntive, le dipendenze sono dichiarate in .csproj. Le pagine di anteprima sono incluse per completare l'attuale catalogo ufficiale e indicano chiaramente i requisiti per la futura piattaforma.

Catalogo ufficiale: [parole chiave Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) e [operatori Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).
