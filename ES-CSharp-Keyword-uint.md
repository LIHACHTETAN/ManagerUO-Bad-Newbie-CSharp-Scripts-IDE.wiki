[Українська](CSharp-Keyword-uint) · [Русский](RU-CSharp-Keyword-uint) · [English](EN-CSharp-Keyword-uint) · [Deutsch](DE-CSharp-Keyword-uint) · [Français](FR-CSharp-Keyword-uint) · [Italiano](IT-CSharp-Keyword-uint) · [Español](ES-CSharp-Keyword-uint) · [繁體中文](ZH-TW-CSharp-Keyword-uint) · [日本語](JA-CSharp-Keyword-uint) · [한국어](KO-CSharp-Keyword-uint)

# C#: `uint`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un entero de 32 bits sin signo.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
uint amount = 12U;
System.Console.WriteLine(amount + 2);
```

Resultado:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
uint value = 120U;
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
        uint first = 120U;
        uint second = 2;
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
        uint[] values = [120U, 2, 3];
        foreach (uint value in values) Console.WriteLine(value);
        Console.WriteLine(uint.MaxValue);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
