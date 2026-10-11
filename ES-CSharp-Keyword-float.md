[Українська](CSharp-Keyword-float) · [Русский](RU-CSharp-Keyword-float) · [English](EN-CSharp-Keyword-float) · [Deutsch](DE-CSharp-Keyword-float) · [Français](FR-CSharp-Keyword-float) · [Italiano](IT-CSharp-Keyword-float) · [Español](ES-CSharp-Keyword-float) · [繁體中文](ZH-TW-CSharp-Keyword-float) · [日本語](JA-CSharp-Keyword-float) · [한국어](KO-CSharp-Keyword-float)

# C#: `float`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

32 número binario de punto flotante de bits; aritmética aproximada.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
float amount = 12.5F;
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
float value = 12.5F;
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
        float first = 12.5F;
        float second = 2;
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
        float[] values = [12.5F, 2, 3];
        foreach (float value in values) Console.WriteLine(value);
        Console.WriteLine(float.MaxValue);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
