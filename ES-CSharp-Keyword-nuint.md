[Українська](CSharp-Keyword-nuint) · [Русский](RU-CSharp-Keyword-nuint) · [English](EN-CSharp-Keyword-nuint) · [Deutsch](DE-CSharp-Keyword-nuint) · [Français](FR-CSharp-Keyword-nuint) · [Italiano](IT-CSharp-Keyword-nuint) · [Español](ES-CSharp-Keyword-nuint) · [繁體中文](ZH-TW-CSharp-Keyword-nuint) · [日本語](JA-CSharp-Keyword-nuint) · [한국어](KO-CSharp-Keyword-nuint)

# C#: `nuint`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un entero sin signo del tamaño del puntero de la máquina.

## Sintaxis

```csharp
nuint value = 120;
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
        nuint first = 120;
        nuint second = 2;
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
        nuint[] values = [120, 2, 3];
        foreach (nuint value in values) Console.WriteLine(value);
        Console.WriteLine(nuint.MaxValue);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
