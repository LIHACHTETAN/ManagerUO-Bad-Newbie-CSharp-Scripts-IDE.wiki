[Українська](CSharp-Keyword-string) · [Русский](RU-CSharp-Keyword-string) · [English](EN-CSharp-Keyword-string) · [Deutsch](DE-CSharp-Keyword-string) · [Français](FR-CSharp-Keyword-string) · [Italiano](IT-CSharp-Keyword-string) · [Español](ES-CSharp-Keyword-string) · [繁體中文](ZH-TW-CSharp-Keyword-string) · [日本語](JA-CSharp-Keyword-string) · [한국어](KO-CSharp-Keyword-string)

# C#: `string`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Secuencia invariable de elementos de código UTF-16. Las operaciones de cadenas devuelven cadenas nuevas.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string name = "Player";
System.Console.WriteLine($"Hello, {name}!");
```

Resultado:

```text
Hello, Player!
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
string message = "Ready";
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
        string name = "Player";
        string message = $"Hello, {name}!";
        Console.WriteLine(message);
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
        string text = " ore, wood, food ";
        string[] parts = text.Split(',', StringSplitOptions.TrimEntries);
        Console.WriteLine(string.Join(" | ", parts));
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
