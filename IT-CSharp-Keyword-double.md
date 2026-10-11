[Українська](CSharp-Keyword-double) · [Русский](RU-CSharp-Keyword-double) · [English](EN-CSharp-Keyword-double) · [Deutsch](DE-CSharp-Keyword-double) · [Français](FR-CSharp-Keyword-double) · [Italiano](IT-CSharp-Keyword-double) · [Español](ES-CSharp-Keyword-double) · [繁體中文](ZH-TW-CSharp-Keyword-double) · [日本語](JA-CSharp-Keyword-double) · [한국어](KO-CSharp-Keyword-double)

# C#: `double`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

64 numero binario in virgola mobile a bit; aritmetica approssimativa.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
double amount = 12.5D;
var result = amount + 2;
System.Console.WriteLine(result.ToString(System.Globalization.CultureInfo.InvariantCulture));
```

Risultato:

```text
14.5
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
double value = 12.5D;
```

Il tipo della variabile determina l'intervallo e le regole dell'aritmetica. Per controllare l'eccesso di numeri interi, utilizzare checked; per la conversione del testo — TryParse.

## Esempio 1: forma base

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

## Esempio 2: un'altra forma pratica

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

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
