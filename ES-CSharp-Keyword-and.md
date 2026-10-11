[Українська](CSharp-Keyword-and) · [Русский](RU-CSharp-Keyword-and) · [English](EN-CSharp-Keyword-and) · [Deutsch](DE-CSharp-Keyword-and) · [Français](FR-CSharp-Keyword-and) · [Italiano](IT-CSharp-Keyword-and) · [Español](ES-CSharp-Keyword-and) · [繁體中文](ZH-TW-CSharp-Keyword-and) · [日本語](JA-CSharp-Keyword-and) · [한국어](KO-CSharp-Keyword-and)

# C#: `and`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Combina imágenes: ambas deben coincidir. Este es un combinador de patrones, no un operador lógico &&.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 15;
System.Console.WriteLine(value is > 10 and < 20);
```

Resultado:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
value is pattern1 and pattern2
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
        int value = 15;
        Console.WriteLine(value is > 10 and < 20);
        Console.WriteLine(value is 12 or 15);
        Console.WriteLine(value is not 0);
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
        string? text = "ore";
        Console.WriteLine(text is not null and { Length: > 1 });
        Console.WriteLine(text is "ore" or "wood");
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns#logical-patterns).
