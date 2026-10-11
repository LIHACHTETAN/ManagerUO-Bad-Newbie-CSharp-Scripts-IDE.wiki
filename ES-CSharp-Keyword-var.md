[Українська](CSharp-Keyword-var) · [Русский](RU-CSharp-Keyword-var) · [English](EN-CSharp-Keyword-var) · [Deutsch](DE-CSharp-Keyword-var) · [Français](FR-CSharp-Keyword-var) · [Italiano](IT-CSharp-Keyword-var) · [Español](ES-CSharp-Keyword-var) · [繁體中文](ZH-TW-CSharp-Keyword-var) · [日本語](JA-CSharp-Keyword-var) · [한국어](KO-CSharp-Keyword-var)

# C#: `var`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Pide al compilador que infiera el tipo estático de una variable local a partir de su inicializador. Esto no es dinámico.

## Sintaxis

```csharp
var value = expression;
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
        var number = 12;
        var name = "ore";
        Console.WriteLine($"{number.GetType().Name}:{name.GetType().Name}");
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
        var item = new { Name = "ore", Count = 3 };
        var list = new List<int> { 1, 2, 3 };
        Console.WriteLine($"{item.Name}:{list.Sum()}");
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations#implicitly-typed-local-variables).
