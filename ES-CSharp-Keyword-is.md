[Українська](CSharp-Keyword-is) · [Русский](RU-CSharp-Keyword-is) · [English](EN-CSharp-Keyword-is) · [Deutsch](DE-CSharp-Keyword-is) · [Français](FR-CSharp-Keyword-is) · [Italiano](IT-CSharp-Keyword-is) · [Español](ES-CSharp-Keyword-is) · [繁體中文](ZH-TW-CSharp-Keyword-is) · [日本語](JA-CSharp-Keyword-is) · [한국어](KO-CSharp-Keyword-is)

# C#: `is`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Comprueba el tipo o imagen de un valor y puede vincular las partes correspondientes a variables.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = 7;
if (value is int number) System.Console.WriteLine(number + 1);
```

Resultado:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
value is Type variable / value is pattern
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
        object value = 12;
        if (value is int number) Console.WriteLine(number + 1);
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
        int[] values = [1, 2, 3];
        Console.WriteLine(values is [1, .., 3]);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/is).
