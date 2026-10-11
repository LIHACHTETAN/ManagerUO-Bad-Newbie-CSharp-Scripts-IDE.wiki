[Українська](CSharp-Keyword-float) · [Русский](RU-CSharp-Keyword-float) · [English](EN-CSharp-Keyword-float) · [Deutsch](DE-CSharp-Keyword-float) · [Français](FR-CSharp-Keyword-float) · [Italiano](IT-CSharp-Keyword-float) · [Español](ES-CSharp-Keyword-float) · [繁體中文](ZH-TW-CSharp-Keyword-float) · [日本語](JA-CSharp-Keyword-float) · [한국어](KO-CSharp-Keyword-float)

# C#: `float`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

32 numero binario in virgola mobile a bit; aritmetica approssimativa.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
float amount = 12.5F;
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
float value = 12.5F;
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
        float first = 12.5F;
        float second = 2;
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
        float[] values = [12.5F, 2, 3];
        foreach (float value in values) Console.WriteLine(value);
        Console.WriteLine(float.MaxValue);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/floating-point-numeric-types).
