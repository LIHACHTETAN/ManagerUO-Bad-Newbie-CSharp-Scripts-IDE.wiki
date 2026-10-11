[Українська](CSharp-Keyword-byte) · [Русский](RU-CSharp-Keyword-byte) · [English](EN-CSharp-Keyword-byte) · [Deutsch](DE-CSharp-Keyword-byte) · [Français](FR-CSharp-Keyword-byte) · [Italiano](IT-CSharp-Keyword-byte) · [Español](ES-CSharp-Keyword-byte) · [繁體中文](ZH-TW-CSharp-Keyword-byte) · [日本語](JA-CSharp-Keyword-byte) · [한국어](KO-CSharp-Keyword-byte)

# C#: `byte`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Un entero de 8 bits sin signo, de 0 a 255.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
byte amount = 12;
System.Console.WriteLine(amount + 2);
```

Resultado:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
byte value = 12;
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
        byte first = 12;
        byte second = 2;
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
        byte[] values = [12, 2, 3];
        foreach (byte value in values) Console.WriteLine(value);
        Console.WriteLine(byte.MaxValue);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
