[Українська](CSharp-Keyword-static) · [Русский](RU-CSharp-Keyword-static) · [English](EN-CSharp-Keyword-static) · [Deutsch](DE-CSharp-Keyword-static) · [Français](FR-CSharp-Keyword-static) · [Italiano](IT-CSharp-Keyword-static) · [Español](ES-CSharp-Keyword-static) · [繁體中文](ZH-TW-CSharp-Keyword-static) · [日本語](JA-CSharp-Keyword-static) · [한국어](KO-CSharp-Keyword-static)

# C#: `static`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Vincula un miembro a un tipo en lugar de a una instancia. la clase estática contiene sólo miembros estáticos; lambda estática no captura variables locales.

## Sintaxis

```csharp
static class Tools { public static int Value { get; } }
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
        Console.WriteLine(Tools.Double(6));
    }
}
public static class Tools { public static int Double(int value) => value * 2; }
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
        int[] values = [1, 2, 3];
        Console.WriteLine(values.Select(static value => value * value).Sum());
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/static).
