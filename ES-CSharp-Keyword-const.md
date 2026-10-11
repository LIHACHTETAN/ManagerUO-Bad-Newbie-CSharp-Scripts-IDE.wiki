[Українська](CSharp-Keyword-const) · [Русский](RU-CSharp-Keyword-const) · [English](EN-CSharp-Keyword-const) · [Deutsch](DE-CSharp-Keyword-const) · [Français](FR-CSharp-Keyword-const) · [Italiano](IT-CSharp-Keyword-const) · [Español](ES-CSharp-Keyword-const) · [繁體中文](ZH-TW-CSharp-Keyword-const) · [日本語](JA-CSharp-Keyword-const) · [한국어](KO-CSharp-Keyword-const)

# C#: `const`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Declara un valor conocido en tiempo de compilación; después del anuncio, no se cambia.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
const int Limit = 3;
System.Console.WriteLine(Limit);
```

Resultado:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
const int Limit = 5;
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
        const int Limit = 3;
        for (int i = 0; i < Limit; i++) Console.WriteLine(i);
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
        Console.WriteLine(Defaults.Prefix + Defaults.Maximum);
    }
}
public static class Defaults { public const string Prefix = "Limit="; public const int Maximum = 10; }
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/const).
