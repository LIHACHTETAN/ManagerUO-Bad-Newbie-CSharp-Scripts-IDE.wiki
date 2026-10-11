[Українська](CSharp-Keyword-null) · [Русский](RU-CSharp-Keyword-null) · [English](EN-CSharp-Keyword-null) · [Deutsch](DE-CSharp-Keyword-null) · [Français](FR-CSharp-Keyword-null) · [Italiano](IT-CSharp-Keyword-null) · [Español](ES-CSharp-Keyword-null) · [繁體中文](ZH-TW-CSharp-Keyword-null) · [日本語](JA-CSharp-Keyword-null) · [한국어](KO-CSharp-Keyword-null)

# C#: `null`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Falta referencia o valor que acepta valores NULL. No es una cadena o número vacío 0.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Resultado:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
string? text = null;
```

## Ejemplo 1: forma básica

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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
    }
}
```

## Ejemplo 2: otra forma práctica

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
        int? amount = null;
        Console.WriteLine(amount.HasValue);
        amount = 5;
        Console.WriteLine(amount.GetValueOrDefault());
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null).
