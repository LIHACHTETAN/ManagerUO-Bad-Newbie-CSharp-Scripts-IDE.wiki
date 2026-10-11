[Українська](CSharp-Keyword-decimal) · [Русский](RU-CSharp-Keyword-decimal) · [English](EN-CSharp-Keyword-decimal) · [Deutsch](DE-CSharp-Keyword-decimal) · [Français](FR-CSharp-Keyword-decimal) · [Italiano](IT-CSharp-Keyword-decimal) · [Español](ES-CSharp-Keyword-decimal) · [繁體中文](ZH-TW-CSharp-Keyword-decimal) · [日本語](JA-CSharp-Keyword-decimal) · [한국어](KO-CSharp-Keyword-decimal)

# C#: `decimal`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un número decimal para cálculos donde la representación decimal es importante.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
decimal amount = 12.5M;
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
decimal value = 12.5M;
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
        decimal first = 12.5M;
        decimal second = 2;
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
        decimal[] values = [12.5M, 2, 3];
        foreach (decimal value in values) Console.WriteLine(value);
        Console.WriteLine(decimal.MaxValue);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
