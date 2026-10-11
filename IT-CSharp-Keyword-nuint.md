[Українська](CSharp-Keyword-nuint) · [Русский](RU-CSharp-Keyword-nuint) · [English](EN-CSharp-Keyword-nuint) · [Deutsch](DE-CSharp-Keyword-nuint) · [Français](FR-CSharp-Keyword-nuint) · [Italiano](IT-CSharp-Keyword-nuint) · [Español](ES-CSharp-Keyword-nuint) · [繁體中文](ZH-TW-CSharp-Keyword-nuint) · [日本語](JA-CSharp-Keyword-nuint) · [한국어](KO-CSharp-Keyword-nuint)

# C#: `nuint`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Un numero intero senza segno della dimensione del puntatore della macchina.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
nuint amount = 12;
System.Console.WriteLine(amount + 2);
```

Risultato:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
nuint value = 120;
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
        nuint first = 120;
        nuint second = 2;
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
        nuint[] values = [120, 2, 3];
        foreach (nuint value in values) Console.WriteLine(value);
        Console.WriteLine(nuint.MaxValue);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
