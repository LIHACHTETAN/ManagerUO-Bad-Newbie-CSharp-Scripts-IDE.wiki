[Українська](CSharp-Operator-Increment) · [Русский](RU-CSharp-Operator-Increment) · [English](EN-CSharp-Operator-Increment) · [Deutsch](DE-CSharp-Operator-Increment) · [Français](FR-CSharp-Operator-Increment) · [Italiano](IT-CSharp-Operator-Increment) · [Español](ES-CSharp-Operator-Increment) · [繁體中文](ZH-TW-CSharp-Operator-Increment) · [日本語](JA-CSharp-Operator-Increment) · [한국어](KO-CSharp-Operator-Increment)

# Incremento e decremento

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Il prefisso restituisce un nuovo valore; il suffisso restituisce quello precedente. Entrambe le forme modificano la variabile.

## Sintassi

```csharp
++value / value++ / --value / value--
```

## Esempio 1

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

## Esempio 2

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

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators).
