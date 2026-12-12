[Українська](CSharp-Complete-Reference) · [Русский](RU-CSharp-Complete-Reference) · [English](EN-CSharp-Complete-Reference) · [Deutsch](DE-CSharp-Complete-Reference) · [Français](FR-CSharp-Complete-Reference) · [Italiano](IT-CSharp-Complete-Reference) · [Español](ES-CSharp-Complete-Reference) · [繁體中文](ZH-TW-CSharp-Complete-Reference) · [日本語](JA-CSharp-Complete-Reference) · [한국어](KO-CSharp-Complete-Reference)

# Guía completa de construcciones C#

La columna de versión indica el objetivo de la referencia o su estado de vista previa. Consulta el historial para saber cuándo se introdujo una construcción. [Historial de versiones de C#](https://learn.microsoft.com/en-us/dotnet/csharp/whats-new/csharp-version-history) · [Características de C# 14](ES-CSharp-14-Examples)

Los ejemplos independientes describen C# 14 comunes: programas `.cs` individuales con código principal o de nivel superior, múltiples archivos `.csproj` y `.csx` especialmente marcados. Cada programa se lanza por separado. `Console.WriteLine` escribe en la consola; para el registro del juego use `context.UO.Print(...)` en ICSharpScript o `UO.Print(...)` en .csx.

[Guía Práctica](ES-CSharp-Language-Manual) · [Estructura del Programa](ES-CSharp-Structure) · [Grupos UO](ES-UO-API-by-Topic)






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

Resultado:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Palabras clave y contextos

| Construcción | Explicaciones y ejemplos completos | Estado |
| --- | --- | --- |
| `abstract` | [C#: `abstract`](ES-CSharp-Keyword-abstract) | C# 14 |
| `as` | [C#: `as`](ES-CSharp-Keyword-as) | C# 14 |
| `base` | [C#: `base`](ES-CSharp-Keyword-base) | C# 14 |
| `bool` | [C#: `bool`](ES-CSharp-Keyword-bool) | C# 14 |
| `break` | [C#: `break`](ES-CSharp-Keyword-break) | C# 14 |
| `byte` | [C#: `byte`](ES-CSharp-Keyword-byte) | C# 14 |
| `case` | [C#: `case`](ES-CSharp-Keyword-case) | C# 14 |
| `catch` | [C#: `catch`](ES-CSharp-Keyword-catch) | C# 14 |
| `char` | [C#: `char`](ES-CSharp-Keyword-char) | C# 14 |
| `checked` | [C#: `checked`](ES-CSharp-Keyword-checked) | C# 14 |
| `class` | [C#: `class`](ES-CSharp-Keyword-class) | C# 14 |
| `const` | [C#: `const`](ES-CSharp-Keyword-const) | C# 14 |
| `continue` | [C#: `continue`](ES-CSharp-Keyword-continue) | C# 14 |
| `decimal` | [C#: `decimal`](ES-CSharp-Keyword-decimal) | C# 14 |
| `default` | [C#: `default`](ES-CSharp-Keyword-default) | C# 14 |
| `delegate` | [C#: `delegate`](ES-CSharp-Keyword-delegate) | C# 14 |
| `do` | [C#: `do`](ES-CSharp-Keyword-do) | C# 14 |
| `double` | [C#: `double`](ES-CSharp-Keyword-double) | C# 14 |
| `else` | [C#: `else`](ES-CSharp-Keyword-else) | C# 14 |
| `enum` | [C#: `enum`](ES-CSharp-Keyword-enum) | C# 14 |
| `event` | [C#: `event`](ES-CSharp-Keyword-event) | C# 14 |
| `explicit` | [C#: `explicit`](ES-CSharp-Keyword-explicit) | C# 14 |
| `extern` | [C#: `extern`](ES-CSharp-Keyword-extern) | C# 14 |
| `false` | [C#: `false`](ES-CSharp-Keyword-false) | C# 14 |
| `finally` | [C#: `finally`](ES-CSharp-Keyword-finally) | C# 14 |
| `fixed` | [C#: `fixed`](ES-CSharp-Keyword-fixed) | C# 14 |
| `float` | [C#: `float`](ES-CSharp-Keyword-float) | C# 14 |
| `for` | [C#: `for`](ES-CSharp-Keyword-for) | C# 14 |
| `foreach` | [C#: `foreach`](ES-CSharp-Keyword-foreach) | C# 14 |
| `goto` | [C#: `goto`](ES-CSharp-Keyword-goto) | C# 14 |
| `if` | [C#: `if`](ES-CSharp-Keyword-if) | C# 14 |
| `implicit` | [C#: `implicit`](ES-CSharp-Keyword-implicit) | C# 14 |
| `in` | [C#: `in`](ES-CSharp-Keyword-in) | C# 14 |
| `int` | [C#: `int`](ES-CSharp-Keyword-int) | C# 14 |
| `interface` | [C#: `interface`](ES-CSharp-Keyword-interface) | C# 14 |
| `internal` | [C#: `internal`](ES-CSharp-Keyword-internal) | C# 14 |
| `is` | [C#: `is`](ES-CSharp-Keyword-is) | C# 14 |
| `lock` | [C#: `lock`](ES-CSharp-Keyword-lock) | C# 14 |
| `long` | [C#: `long`](ES-CSharp-Keyword-long) | C# 14 |
| `namespace` | [C#: `namespace`](ES-CSharp-Keyword-namespace) | C# 14 |
| `new` | [C#: `new`](ES-CSharp-Keyword-new) | C# 14 |
| `null` | [C#: `null`](ES-CSharp-Keyword-null) | C# 14 |
| `object` | [C#: `object`](ES-CSharp-Keyword-object) | C# 14 |
| `operator` | [C#: `operator`](ES-CSharp-Keyword-operator) | C# 14 |
| `out` | [C#: `out`](ES-CSharp-Keyword-out) | C# 14 |
| `override` | [C#: `override`](ES-CSharp-Keyword-override) | C# 14 |
| `params` | [C#: `params`](ES-CSharp-Keyword-params) | C# 14 |
| `private` | [C#: `private`](ES-CSharp-Keyword-private) | C# 14 |
| `protected` | [C#: `protected`](ES-CSharp-Keyword-protected) | C# 14 |
| `public` | [C#: `public`](ES-CSharp-Keyword-public) | C# 14 |
| `readonly` | [C#: `readonly`](ES-CSharp-Keyword-readonly) | C# 14 |
| `ref` | [C#: `ref`](ES-CSharp-Keyword-ref) | C# 14 |
| `return` | [C#: `return`](ES-CSharp-Keyword-return) | C# 14 |
| `sbyte` | [C#: `sbyte`](ES-CSharp-Keyword-sbyte) | C# 14 |
| `sealed` | [C#: `sealed`](ES-CSharp-Keyword-sealed) | C# 14 |
| `short` | [C#: `short`](ES-CSharp-Keyword-short) | C# 14 |
| `sizeof` | [C#: `sizeof`](ES-CSharp-Keyword-sizeof) | C# 14 |
| `stackalloc` | [C#: `stackalloc`](ES-CSharp-Keyword-stackalloc) | C# 14 |
| `static` | [C#: `static`](ES-CSharp-Keyword-static) | C# 14 |
| `string` | [C#: `string`](ES-CSharp-Keyword-string) | C# 14 |
| `struct` | [C#: `struct`](ES-CSharp-Keyword-struct) | C# 14 |
| `switch` | [C#: `switch`](ES-CSharp-Keyword-switch) | C# 14 |
| `this` | [C#: `this`](ES-CSharp-Keyword-this) | C# 14 |
| `throw` | [C#: `throw`](ES-CSharp-Keyword-throw) | C# 14 |
| `true` | [C#: `true`](ES-CSharp-Keyword-true) | C# 14 |
| `try` | [C#: `try`](ES-CSharp-Keyword-try) | C# 14 |
| `typeof` | [C#: `typeof`](ES-CSharp-Keyword-typeof) | C# 14 |
| `uint` | [C#: `uint`](ES-CSharp-Keyword-uint) | C# 14 |
| `ulong` | [C#: `ulong`](ES-CSharp-Keyword-ulong) | C# 14 |
| `unchecked` | [C#: `unchecked`](ES-CSharp-Keyword-unchecked) | C# 14 |
| `unsafe` | [C#: `unsafe`](ES-CSharp-Keyword-unsafe) | C# 14 |
| `ushort` | [C#: `ushort`](ES-CSharp-Keyword-ushort) | C# 14 |
| `using` | [C#: `using`](ES-CSharp-Keyword-using) | C# 14 |
| `virtual` | [C#: `virtual`](ES-CSharp-Keyword-virtual) | C# 14 |
| `void` | [C#: `void`](ES-CSharp-Keyword-void) | C# 14 |
| `volatile` | [C#: `volatile`](ES-CSharp-Keyword-volatile) | C# 14 |
| `while` | [C#: `while`](ES-CSharp-Keyword-while) | C# 14 |
| `add` | [C#: `add`](ES-CSharp-Keyword-add) | C# 14 |
| `allows` | [C#: `allows`](ES-CSharp-Keyword-allows) | C# 14 |
| `alias` | [C#: `alias`](ES-CSharp-Keyword-alias) | C# 14 |
| `and` | [C#: `and`](ES-CSharp-Keyword-and) | C# 14 |
| `ascending` | [C#: `ascending`](ES-CSharp-Keyword-ascending) | C# 14 |
| `args` | [C#: `args`](ES-CSharp-Keyword-args) | C# 14 |
| `async` | [C#: `async`](ES-CSharp-Keyword-async) | C# 14 |
| `await` | [C#: `await`](ES-CSharp-Keyword-await) | C# 14 |
| `by` | [C#: `by`](ES-CSharp-Keyword-by) | C# 14 |
| `closed` | [C#: `closed`](ES-CSharp-Keyword-closed) | preview C# 15 |
| `descending` | [C#: `descending`](ES-CSharp-Keyword-descending) | C# 14 |
| `dynamic` | [C#: `dynamic`](ES-CSharp-Keyword-dynamic) | C# 14 |
| `equals` | [C#: `equals`](ES-CSharp-Keyword-equals) | C# 14 |
| `extension` | [C#: `extension`](ES-CSharp-Keyword-extension) | C# 14 |
| `field` | [C#: `field`](ES-CSharp-Keyword-field) | C# 14 |
| `file` | [C#: `file`](ES-CSharp-Keyword-file) | C# 14 |
| `from` | [C#: `from`](ES-CSharp-Keyword-from) | C# 14 |
| `get` | [C#: `get`](ES-CSharp-Keyword-get) | C# 14 |
| `global` | [C#: `global`](ES-CSharp-Keyword-global) | C# 14 |
| `group` | [C#: `group`](ES-CSharp-Keyword-group) | C# 14 |
| `init` | [C#: `init`](ES-CSharp-Keyword-init) | C# 14 |
| `into` | [C#: `into`](ES-CSharp-Keyword-into) | C# 14 |
| `join` | [C#: `join`](ES-CSharp-Keyword-join) | C# 14 |
| `let` | [C#: `let`](ES-CSharp-Keyword-let) | C# 14 |
| `managed (function pointer calling convention)` | [C#: `managed` — convención de llamada de puntero de función](ES-CSharp-Keyword-managed-function-pointer-calling-convention) | C# 14 |
| `nameof` | [C#: `nameof`](ES-CSharp-Keyword-nameof) | C# 14 |
| `nint` | [C#: `nint`](ES-CSharp-Keyword-nint) | C# 14 |
| `not` | [C#: `not`](ES-CSharp-Keyword-not) | C# 14 |
| `notnull` | [C#: `notnull`](ES-CSharp-Keyword-notnull) | C# 14 |
| `nuint` | [C#: `nuint`](ES-CSharp-Keyword-nuint) | C# 14 |
| `on` | [C#: `on`](ES-CSharp-Keyword-on) | C# 14 |
| `or` | [C#: `or`](ES-CSharp-Keyword-or) | C# 14 |
| `orderby` | [C#: `orderby`](ES-CSharp-Keyword-orderby) | C# 14 |
| `partial (type)` | [C#: `partial` es de tipo parcial](ES-CSharp-Keyword-partial-type) | C# 14 |
| `partial (member)` | [C#: `partial` es un término parcial](ES-CSharp-Keyword-partial-member) | C# 14 |
| `record` | [C#: `record`](ES-CSharp-Keyword-record) | C# 14 |
| `remove` | [C#: `remove`](ES-CSharp-Keyword-remove) | C# 14 |
| `required` | [C#: `required`](ES-CSharp-Keyword-required) | C# 14 |
| `safe` | [C#: `safe`](ES-CSharp-Keyword-safe) | preview C# 15 |
| `scoped` | [C#: `scoped`](ES-CSharp-Keyword-scoped) | C# 14 |
| `select` | [C#: `select`](ES-CSharp-Keyword-select) | C# 14 |
| `set` | [C#: `set`](ES-CSharp-Keyword-set) | C# 14 |
| `unmanaged (function pointer calling convention)` | [C#: `unmanaged` — convención de llamada de puntero de función](ES-CSharp-Keyword-unmanaged-function-pointer-calling-convention) | C# 14 |
| `unmanaged (generic type constraint)` | [C#: `unmanaged` es una restricción de parámetro de tipo](ES-CSharp-Keyword-unmanaged-generic-type-constraint) | C# 14 |
| `value` | [C#: `value`](ES-CSharp-Keyword-value) | C# 14 |
| `var` | [C#: `var`](ES-CSharp-Keyword-var) | C# 14 |
| `when (filter condition)` | [C#: `when` — condición de filtro](ES-CSharp-Keyword-when-filter-condition) | C# 14 |
| `where (generic type constraint)` | [C#: `where` es una restricción de parámetro de tipo](ES-CSharp-Keyword-where-generic-type-constraint) | C# 14 |
| `where (query clause)` | [C#: `where` — LINQ clause](ES-CSharp-Keyword-where-query-clause) | C# 14 |
| `with` | [C#: `with`](ES-CSharp-Keyword-with) | C# 14 |
| `yield` | [C#: `yield`](ES-CSharp-Keyword-yield) | C# 14 |

## Operadores y expresiones

- [Aritmética](ES-CSharp-Operator-Arithmetic)
- [Incremento y disminución](ES-CSharp-Operator-Increment)
- [Comparación](ES-CSharp-Operator-Comparison)
- [Igualdad](ES-CSharp-Operator-Equality)
- [Operaciones lógicas](ES-CSharp-Operator-Logical)
- [Bits y cambios](ES-CSharp-Operator-Bitwise)
- [Asignación](ES-CSharp-Operator-Assignment)
- [Valor en null](ES-CSharp-Operator-Null-Coalescing)
- [Expresión condicional](ES-CSharp-Operator-Conditional)
- [Miembros, llamadas e indexación](ES-CSharp-Operator-Member-Access)
- [Suprimir advertencia que acepta valores NULL](ES-CSharp-Operator-Null-Forgiving)
- [Fin de índices y rangos](ES-CSharp-Operator-Index-Range)
- [Colecciones y difusión](ES-CSharp-Operator-Collection-Expression)
- [Expresiones lambda y expresiones corporales](ES-CSharp-Operator-Lambda)
- [Conversión explícita](ES-CSharp-Operator-Cast)
- [calificador de apodo](ES-CSharp-Operator-Alias-Qualifier)
- [Operaciones con punteros](ES-CSharp-Operator-Pointer)
- [Formularios de cadena](ES-CSharp-Operator-Interpolation)
- [Asignación vía null-condicional](ES-CSharp-Operator-Null-Conditional-Assignment)

## Directivas

- [Compilación condicional](ES-CSharp-Directive-Conditional)
- [Compilar símbolos](ES-CSharp-Directive-Define)
- [Contexto que admite valores NULL](ES-CSharp-Directive-Nullable)
- [Colapso de código](ES-CSharp-Directive-Region)
- [Mensaje del compilador](ES-CSharp-Directive-Warning)
- [Error de compilación explícito](ES-CSharp-Directive-Error)
- [Gestión de diagnósticos](ES-CSharp-Directive-Pragma)
- [Visualización de posiciones originales](ES-CSharp-Directive-Line)
- [Conectando fuentes .csx](ES-CSharp-Directive-Load)
- [Conecte el conjunto a .csx](ES-CSharp-Directive-Reference)

Las bibliotecas C#-sintaxis y .NET son niveles diferentes: para bibliotecas adicionales, las dependencias se declaran en .csproj. Se incluyen páginas de vista previa para completar el catálogo oficial actual e indicar claramente los requisitos para la plataforma futura.

Catálogo oficial: [palabras clave Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/) y [operadores Microsoft](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/).
