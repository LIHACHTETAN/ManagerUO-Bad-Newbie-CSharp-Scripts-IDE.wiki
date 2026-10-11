[Українська](CSharp-Keyword-file) · [Русский](RU-CSharp-Keyword-file) · [English](EN-CSharp-Keyword-file) · [Deutsch](DE-CSharp-Keyword-file) · [Français](FR-CSharp-Keyword-file) · [Italiano](IT-CSharp-Keyword-file) · [Español](ES-CSharp-Keyword-file) · [繁體中文](ZH-TW-CSharp-Keyword-file) · [日本語](JA-CSharp-Keyword-file) · [한국어](KO-CSharp-Keyword-file)

# C#: `file`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Limita la visibilidad del tipo al archivo de salida actual. Este es un modificador de tipo de nivel superior, no un miembro de la clase.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(Helper.Double(3));
file static class Helper { public static int Double(int x) => x * 2; }
```

Resultado:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
file class Helper { ... }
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
        Console.WriteLine(Helper.Double(3));
    }
}
file static class Helper { public static int Double(int value) => value * 2; }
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
        Token value = new(7);
        Console.WriteLine(value.Value);
    }
}
file readonly record struct Token(int Value);
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/file).
