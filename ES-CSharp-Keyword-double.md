[Українська](CSharp-Keyword-double) · [Русский](RU-CSharp-Keyword-double) · [English](EN-CSharp-Keyword-double) · [Deutsch](DE-CSharp-Keyword-double) · [Français](FR-CSharp-Keyword-double) · [Italiano](IT-CSharp-Keyword-double) · [Español](ES-CSharp-Keyword-double) · [繁體中文](ZH-TW-CSharp-Keyword-double) · [日本語](JA-CSharp-Keyword-double) · [한국어](KO-CSharp-Keyword-double)

# C#: `double`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

64 número binario de punto flotante de bits; aritmética aproximada.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
double amount = 12.5D;
var result = amount + 2;
System.Console.WriteLine(result.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

Resultado:

```text
14.5
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
double value = 12.5D;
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
        double first = 12.5D;
        double second = 2;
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
        double[] values = [12.5D, 2, 3];
        foreach (double value in values) Console.WriteLine(value);
        Console.WriteLine(double.MaxValue);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
