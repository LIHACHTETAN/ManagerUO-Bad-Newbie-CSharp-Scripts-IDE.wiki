[Українська](CSharp-Keyword-uint) · [Русский](RU-CSharp-Keyword-uint) · [English](EN-CSharp-Keyword-uint) · [Deutsch](DE-CSharp-Keyword-uint) · [Français](FR-CSharp-Keyword-uint) · [Italiano](IT-CSharp-Keyword-uint) · [Español](ES-CSharp-Keyword-uint) · [繁體中文](ZH-TW-CSharp-Keyword-uint) · [日本語](JA-CSharp-Keyword-uint) · [한국어](KO-CSharp-Keyword-uint)

# C#: `uint`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Un numero intero a 32 bit senza segno.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
uint amount = 12U;
System.Console.WriteLine(amount + 2);
```

Risultato:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
uint value = 120U;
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
        uint first = 120U;
        uint second = 2;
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
        uint[] values = [120U, 2, 3];
        foreach (uint value in values) Console.WriteLine(value);
        Console.WriteLine(uint.MaxValue);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
