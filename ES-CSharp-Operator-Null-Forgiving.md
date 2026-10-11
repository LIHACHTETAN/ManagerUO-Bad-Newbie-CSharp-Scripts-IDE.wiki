[Українська](CSharp-Operator-Null-Forgiving) · [Русский](RU-CSharp-Operator-Null-Forgiving) · [English](EN-CSharp-Operator-Null-Forgiving) · [Deutsch](DE-CSharp-Operator-Null-Forgiving) · [Français](FR-CSharp-Operator-Null-Forgiving) · [Italiano](IT-CSharp-Operator-Null-Forgiving) · [Español](ES-CSharp-Operator-Null-Forgiving) · [繁體中文](ZH-TW-CSharp-Operator-Null-Forgiving) · [日本語](JA-CSharp-Operator-Null-Forgiving) · [한국어](KO-CSharp-Operator-Null-Forgiving)

# Supresión de advertencias que aceptan valores NULL

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Le indica al análisis que acepta valores NULL que la expresión se trata como no null. No comprueba el valor y no protege contra NullReferenceException.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = "ore";
System.Console.WriteLine(name!.Length);
```

Resultado:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
possiblyNull!.Member
```

## Ejemplo 1

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        string? text = "ore";
        Console.WriteLine(text!.Length);
    }
}
```

## Ejemplo 2

```csharp
using System;
using System.Collections.Generic;
using System.Linq;
using System.Threading;
using System.Threading.Tasks;
using System.IO;
using System.Runtime.InteropServices;
using System.Runtime.CompilerServices;

public static class Program
{
    public static async Task Main(string[] args)
    {
        Dictionary<string, string> values = new() { ["name"] = "Archer" };
        values.TryGetValue("name", out string? name);
        Console.WriteLine(name!.ToUpperInvariant());
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-forgiving).
