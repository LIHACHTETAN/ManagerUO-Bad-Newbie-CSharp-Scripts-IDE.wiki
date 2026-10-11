[Українська](CSharp-Keyword-long) · [Русский](RU-CSharp-Keyword-long) · [English](EN-CSharp-Keyword-long) · [Deutsch](DE-CSharp-Keyword-long) · [Français](FR-CSharp-Keyword-long) · [Italiano](IT-CSharp-Keyword-long) · [Español](ES-CSharp-Keyword-long) · [繁體中文](ZH-TW-CSharp-Keyword-long) · [日本語](JA-CSharp-Keyword-long) · [한국어](KO-CSharp-Keyword-long)

# C#: `long`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un entero de 64-bit con signo.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
long amount = 12L;
System.Console.WriteLine(amount + 2);
```

Resultado:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
long value = 120L;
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
        long first = 120L;
        long second = 2;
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
        long[] values = [120L, 2, 3];
        foreach (long value in values) Console.WriteLine(value);
        Console.WriteLine(long.MaxValue);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
