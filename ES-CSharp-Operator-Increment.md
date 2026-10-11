[Українська](CSharp-Operator-Increment) · [Русский](RU-CSharp-Operator-Increment) · [English](EN-CSharp-Operator-Increment) · [Deutsch](DE-CSharp-Operator-Increment) · [Français](FR-CSharp-Operator-Increment) · [Italiano](IT-CSharp-Operator-Increment) · [Español](ES-CSharp-Operator-Increment) · [繁體中文](ZH-TW-CSharp-Operator-Increment) · [日本語](JA-CSharp-Operator-Increment) · [한국어](KO-CSharp-Operator-Increment)

# Incremento y decremento

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Prefijo devuelve un nuevo valor; el sufijo devuelve el anterior. Ambas formas modifican la variable.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
System.Console.WriteLine(count++);
System.Console.WriteLine(++count);
```

Resultado:

```text
2
4
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
++value / value++ / --value / value--
```

## Ejemplo 1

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
        int value = 2;
        Console.WriteLine(value++); Console.WriteLine(++value);
        Console.WriteLine(value--); Console.WriteLine(--value);
    }
}
```

## Ejemplo 2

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
        int[] values = [10, 20, 30];
        int index = 0;
        while (index < values.Length) Console.WriteLine(values[index++]);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators).
