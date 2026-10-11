[Українська](CSharp-Keyword-namespace) · [Русский](RU-CSharp-Keyword-namespace) · [English](EN-CSharp-Keyword-namespace) · [Deutsch](DE-CSharp-Keyword-namespace) · [Français](FR-CSharp-Keyword-namespace) · [Italiano](IT-CSharp-Keyword-namespace) · [Español](ES-CSharp-Keyword-namespace) · [繁體中文](ZH-TW-CSharp-Keyword-namespace) · [日本語](JA-CSharp-Keyword-namespace) · [한국어](KO-CSharp-Keyword-namespace)

# C#: `namespace`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Organiza tipos y evita conflictos de nombres. Puede utilizar una declaración de ámbito de bloque o archivo.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
namespace MyTools;
class Item { public string Name => "Ore"; }
```

Solo declaración: este código se compila como biblioteca; llámelo desde Main para ejecutarlo.

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
namespace Name { ... } / namespace Name;
```

## Ejemplo 1: forma básica

```csharp
using System; namespace GameTools { public static class Program { public static void Main() { Console.WriteLine(typeof(Program).FullName); } } }
```

## Ejemplo 2: otra forma práctica

```csharp
using System; namespace MyTools; public static class Program { public static void Main() { Console.WriteLine(typeof(Program).Namespace); } }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/namespace).
