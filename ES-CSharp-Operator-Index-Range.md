[Українська](CSharp-Operator-Index-Range) · [Русский](RU-CSharp-Operator-Index-Range) · [English](EN-CSharp-Operator-Index-Range) · [Deutsch](DE-CSharp-Operator-Index-Range) · [Français](FR-CSharp-Operator-Index-Range) · [Italiano](IT-CSharp-Operator-Index-Range) · [Español](ES-CSharp-Operator-Index-Range) · [繁體中文](ZH-TW-CSharp-Operator-Index-Range) · [日本語](JA-CSharp-Operator-Index-Range) · [한국어](KO-CSharp-Operator-Index-Range)

# Índices y rangos finales

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

^1 denota el último elemento. El rango excluye el borde derecho; .. ilimitado significa todo el objeto admitido.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] values = [10, 20, 30];
System.Console.WriteLine(values[^1]);
System.Console.WriteLine(string.Join(",", values[..2]));
```

Resultado:

```text
30
10,20
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
items[^1] / items[start..end]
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
        int[] values = [10, 20, 30, 40];
        Console.WriteLine(values[^1]);
        Console.WriteLine(string.Join(",", values[1..3]));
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
        string name = "archer";
        Console.WriteLine(name[..3]);
        Console.WriteLine(name[^2..]);
    }
}
```

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#range-operator-).
