[Українська](CSharp-Keyword-void) · [Русский](RU-CSharp-Keyword-void) · [English](EN-CSharp-Keyword-void) · [Deutsch](DE-CSharp-Keyword-void) · [Français](FR-CSharp-Keyword-void) · [Italiano](IT-CSharp-Keyword-void) · [Español](ES-CSharp-Keyword-void) · [繁體中文](ZH-TW-CSharp-Keyword-void) · [日本語](JA-CSharp-Keyword-void) · [한국어](KO-CSharp-Keyword-void)

# C#: `void`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Il metodo non restituisce un valore. Una chiamata viene utilizzata come un'istruzione; return termina il metodo senza alcun risultato.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
void Report() { System.Console.WriteLine("Ready"); }
Report();
```

Risultato:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
static void Report(string text) { ... }
```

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
        Reports.Show("Ready");
    }
}
public static class Reports { public static void Show(string text) { Console.WriteLine(text); } }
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
        Action<string> writer = Reports.Show;
        writer("Finished");
    }
}
public static class Reports { public static void Show(string text) { if (text.Length == 0) return; Console.WriteLine(text); } }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/void).
