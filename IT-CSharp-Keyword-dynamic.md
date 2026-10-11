[Українська](CSharp-Keyword-dynamic) · [Русский](RU-CSharp-Keyword-dynamic) · [English](EN-CSharp-Keyword-dynamic) · [Deutsch](DE-CSharp-Keyword-dynamic) · [Français](FR-CSharp-Keyword-dynamic) · [Italiano](IT-CSharp-Keyword-dynamic) · [Español](ES-CSharp-Keyword-dynamic) · [繁體中文](ZH-TW-CSharp-Keyword-dynamic) · [日本語](JA-CSharp-Keyword-dynamic) · [한국어](KO-CSharp-Keyword-dynamic)

# C#: `dynamic`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Ritarda la selezione delle operazioni supportate fino all'esecuzione. Gli errori dei membri mancanti si verificano all'avvio.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
dynamic text = "ore";
System.Console.WriteLine(text.ToUpperInvariant());
```

Risultato:

```text
ORE
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
dynamic value = expression;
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
        dynamic value = "ore";
        Console.WriteLine(value.ToUpperInvariant());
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
        dynamic value = new System.Dynamic.ExpandoObject();
        value.Name = "wood"; value.Count = 4;
        Console.WriteLine($"{value.Name}:{value.Count}");
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
