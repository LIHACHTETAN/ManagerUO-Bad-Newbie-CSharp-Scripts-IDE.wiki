[Українська](CSharp-Keyword-nameof) · [Русский](RU-CSharp-Keyword-nameof) · [English](EN-CSharp-Keyword-nameof) · [Deutsch](DE-CSharp-Keyword-nameof) · [Français](FR-CSharp-Keyword-nameof) · [Italiano](IT-CSharp-Keyword-nameof) · [Español](ES-CSharp-Keyword-nameof) · [繁體中文](ZH-TW-CSharp-Keyword-nameof) · [日本語](JA-CSharp-Keyword-nameof) · [한국어](KO-CSharp-Keyword-nameof)

# C#: `nameof`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Crea una cadena con el nombre del símbolo en tiempo de compilación; Útil para informar y comprobar argumentos.

## Sintaxis

```csharp
nameof(symbol)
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
        int amount = 3;
        Console.WriteLine($"{nameof(amount)}={amount}");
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
        Console.WriteLine(nameof(Profile.Name));
    }
}
public class Profile { public string Name { get; set; } = ""; }
```

## Ejemplo 3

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
        Console.WriteLine(nameof(List<>));
        Console.WriteLine(nameof(Dictionary<,>));
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/nameof).
