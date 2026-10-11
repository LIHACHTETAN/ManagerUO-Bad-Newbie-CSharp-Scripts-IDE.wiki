[Українська](CSharp-Keyword-short) · [Русский](RU-CSharp-Keyword-short) · [English](EN-CSharp-Keyword-short) · [Deutsch](DE-CSharp-Keyword-short) · [Français](FR-CSharp-Keyword-short) · [Italiano](IT-CSharp-Keyword-short) · [Español](ES-CSharp-Keyword-short) · [繁體中文](ZH-TW-CSharp-Keyword-short) · [日本語](JA-CSharp-Keyword-short) · [한국어](KO-CSharp-Keyword-short)

# C#: `short`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un entero de 16-bit con signo.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
short amount = 12;
System.Console.WriteLine(amount + 2);
```

Resultado:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
short value = 120;
```

El tipo de variable determina el rango y las reglas de la aritmética. Para comprobar el desbordamiento de números enteros, utilice check; para conversión de texto: TryParse.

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
        short first = 120;
        short second = 2;
        Console.WriteLine(first + second);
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
        short[] values = [120, 2, 3];
        foreach (short value in values) Console.WriteLine(value);
        Console.WriteLine(short.MaxValue);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
