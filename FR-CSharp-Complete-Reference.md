[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# Guide complet des constructions C#

La colonne de version indique la cible du guide ou le statut de préversion. L’historique des versions indique quand chaque construction a été introduite. [Historique des versions de C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [Fonctionnalités de C# 14](FR-CSharp-14-Examples)

Des exemples autonomes décrivent des programmes C# 14 courants : des programmes `.cs` individuels avec un code principal ou de niveau supérieur, un `.csproj` multi-fichiers et un `.csx` spécialement marqué. Chaque programme est lancé séparément. `Console.WriteLine` écrit sur la console ; pour le journal de jeu, utilisez `context.UO.Print(...)` dans ICSharpScript ou `UO.Print(...)` dans .csx.

[Guide pratique](FR-CSharp-Language-Manual) · [Structure du programme](FR-CSharp-Structure) · [Groupes UO](FR-UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

Résultat:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Mots-clés et contextes

| Construction | Explications et exemples complets | Statut |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](FR-CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](FR-CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](FR-CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](FR-CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](FR-CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](FR-CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](FR-CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](FR-CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](FR-CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](FR-CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](FR-CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](FR-CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](FR-CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](FR-CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](FR-CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](FR-CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](FR-CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](FR-CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](FR-CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](FR-CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](FR-CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](FR-CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](FR-CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](FR-CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](FR-CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](FR-CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](FR-CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](FR-CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](FR-CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](FR-CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](FR-CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](FR-CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](FR-CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](FR-CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](FR-CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](FR-CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](FR-CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](FR-CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](FR-CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](FR-CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](FR-CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](FR-CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](FR-CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](FR-CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](FR-CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](FR-CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](FR-CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](FR-CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](FR-CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](FR-CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](FR-CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](FR-CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](FR-CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](FR-CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](FR-CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](FR-CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](FR-CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](FR-CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](FR-CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](FR-CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](FR-CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](FR-CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](FR-CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](FR-CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](FR-CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](FR-CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](FR-CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](FR-CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](FR-CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](FR-CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](FR-CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](FR-CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](FR-CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](FR-CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](FR-CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](FR-CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](FR-CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](FR-CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](FR-CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](FR-CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](FR-CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](FR-CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](FR-CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](FR-CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](FR-CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](FR-CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](FR-CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](FR-CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](FR-CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](FR-CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](FR-CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](FR-CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](FR-CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](FR-CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](FR-CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](FR-CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](FR-CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](FR-CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](FR-CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](FR-CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](FR-CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C# : `managed` — convention d'appel du pointeur de fonction](FR-CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](FR-CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](FR-CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](FR-CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](FR-CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](FR-CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](FR-CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](FR-CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](FR-CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C# : `partial` est de type partiel](FR-CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C# : `partial` est un terme partiel](FR-CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](FR-CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](FR-CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](FR-CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](FR-CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](FR-CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](FR-CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](FR-CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C# : `unmanaged` — convention d'appel du pointeur de fonction](FR-CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C# : `unmanaged` est une contrainte de paramètre de type](FR-CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](FR-CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](FR-CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C# : `when` — condition du filtre](FR-CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C# : `where` est une contrainte de paramètre de type](FR-CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](FR-CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](FR-CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](FR-CSharp-Keyword-yield) | C# 14 |

## Opérateurs et expressions

- [Arithmétique](FR-CSharp-Operator-Arithmetic)
- [Incrémenter et décrémenter](FR-CSharp-Operator-Increment)
- [Comparaison](FR-CSharp-Operator-Comparison)
- [Égalité](FR-CSharp-Operator-Equality)
- [Opérations logiques](FR-CSharp-Operator-Logical)
- [Bits et décalages](FR-CSharp-Operator-Bitwise)
- [Affectation](FR-CSharp-Operator-Assignment)
- [Valeur à null](FR-CSharp-Operator-Null-Coalescing)
- [Expression conditionnelle](FR-CSharp-Operator-Conditional)
- [Membres, appel et indexation](FR-CSharp-Operator-Member-Access)
- [Supprimer l'avertissement nullable](FR-CSharp-Operator-Null-Forgiving)
- [Fin des indices et des plages](FR-CSharp-Operator-Index-Range)
- [Collections et diffusion](FR-CSharp-Operator-Collection-Expression)
- [Expressions lambda et expressions corporelles](FR-CSharp-Operator-Lambda)
- [Conversion explicite](FR-CSharp-Operator-Cast)
- [qualificatif de surnom](FR-CSharp-Operator-Alias-Qualifier)
- [Opérations avec des pointeurs](FR-CSharp-Operator-Pointer)
- [Formes de chaîne](FR-CSharp-Operator-Interpolation)
- [Affectation via null-conditionnel](FR-CSharp-Operator-Null-Conditional-Assignment)

## Directives

- [Compilation conditionnelle](FR-CSharp-Directive-Conditional)
- [Compiler les symboles](FR-CSharp-Directive-Define)
- [Contexte nullable](FR-CSharp-Directive-Nullable)
- [Réduire le code](FR-CSharp-Directive-Region)
- [Message du compilateur](FR-CSharp-Directive-Warning)
- [Erreur de compilation explicite](FR-CSharp-Directive-Error)
- [Gestion des diagnostics](FR-CSharp-Directive-Pragma)
- [Affichage des positions originales](FR-CSharp-Directive-Line)
- [Connexion des sources .csx](FR-CSharp-Directive-Load)
- [Connecter l'assemblage à .csx](FR-CSharp-Directive-Reference)

La syntaxe C# et les bibliothèques .NET sont des niveaux différents : pour les bibliothèques supplémentaires, les dépendances sont déclarées dans .csproj. Des pages d'aperçu sont incluses pour garantir l'exhaustivité du catalogue officiel actuel et indiquent clairement les exigences de la future plateforme.

Catalogue officiel : [mots-clés Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) et [opérateurs Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).
