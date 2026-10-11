[Українська](CSharp-Keyword-nint) · [Русский](RU-CSharp-Keyword-nint) · [English](EN-CSharp-Keyword-nint) · [Deutsch](DE-CSharp-Keyword-nint) · [Français](FR-CSharp-Keyword-nint) · [Italiano](IT-CSharp-Keyword-nint) · [Español](ES-CSharp-Keyword-nint) · [繁體中文](ZH-TW-CSharp-Keyword-nint) · [日本語](JA-CSharp-Keyword-nint) · [한국어](KO-CSharp-Keyword-nint)

# C#: `nint`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Intero con segno La dimensione del puntatore della macchina.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
nint amount = 12;
System.Console.WriteLine(amount + 2);
```

Risultato:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
nint value = 120;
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
        nint first = 120;
        nint second = 2;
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
        nint[] values = [120, 2, 3];
        foreach (nint value in values) Console.WriteLine(value);
        Console.WriteLine(nint.MaxValue);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
