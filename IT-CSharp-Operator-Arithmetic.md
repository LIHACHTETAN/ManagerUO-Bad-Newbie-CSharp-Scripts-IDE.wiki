[Українська](CSharp-Operator-Arithmetic) · [Русский](RU-CSharp-Operator-Arithmetic) · [English](EN-CSharp-Operator-Arithmetic) · [Deutsch](DE-CSharp-Operator-Arithmetic) · [Français](FR-CSharp-Operator-Arithmetic) · [Italiano](IT-CSharp-Operator-Arithmetic) · [Español](ES-CSharp-Operator-Arithmetic) · [繁體中文](ZH-TW-CSharp-Operator-Arithmetic) · [日本語](JA-CSharp-Operator-Arithmetic) · [한국어](KO-CSharp-Operator-Arithmetic)

# Aritmetica

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Calcola somma, differenza, prodotto, quoziente e resto. La divisione intera scarta la parte frazionaria; unario +/− imposta il segno.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(7 / 2);
double quotient = 7.0 / 2;
System.Console.WriteLine(quotient.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

Risultato:

```text
3
3.5
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
left + right / left % right / -value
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
        int left = 17, right = 5;
        Console.WriteLine($"{left + right}:{left - right}:{left * right}:{left / right}:{left % right}");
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
        double value = 17.0 / 5.0;
        Console.WriteLine($"{+value}:{-value}:{Math.Round(value, 2)}");
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/arithmetic-operators).
