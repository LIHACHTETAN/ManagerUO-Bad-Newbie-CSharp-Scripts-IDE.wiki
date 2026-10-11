[Українська](CSharp-Keyword-decimal) · [Русский](RU-CSharp-Keyword-decimal) · [English](EN-CSharp-Keyword-decimal) · [Deutsch](DE-CSharp-Keyword-decimal) · [Français](FR-CSharp-Keyword-decimal) · [Italiano](IT-CSharp-Keyword-decimal) · [Español](ES-CSharp-Keyword-decimal) · [繁體中文](ZH-TW-CSharp-Keyword-decimal) · [日本語](JA-CSharp-Keyword-decimal) · [한국어](KO-CSharp-Keyword-decimal)

# C#: `decimal`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Un numero decimale per i calcoli in cui la rappresentazione decimale è importante.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
decimal amount = 12.5M;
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
decimal value = 12.5M;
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
        decimal first = 12.5M;
        decimal second = 2;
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
        decimal[] values = [12.5M, 2, 3];
        foreach (decimal value in values) Console.WriteLine(value);
        Console.WriteLine(decimal.MaxValue);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
