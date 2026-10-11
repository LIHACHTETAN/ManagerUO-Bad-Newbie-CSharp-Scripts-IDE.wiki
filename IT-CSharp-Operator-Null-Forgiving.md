[Українська](CSharp-Operator-Null-Forgiving) · [Русский](RU-CSharp-Operator-Null-Forgiving) · [English](EN-CSharp-Operator-Null-Forgiving) · [Deutsch](DE-CSharp-Operator-Null-Forgiving) · [Français](FR-CSharp-Operator-Null-Forgiving) · [Italiano](IT-CSharp-Operator-Null-Forgiving) · [Español](ES-CSharp-Operator-Null-Forgiving) · [繁體中文](ZH-TW-CSharp-Operator-Null-Forgiving) · [日本語](JA-CSharp-Operator-Null-Forgiving) · [한국어](KO-CSharp-Operator-Null-Forgiving)

# Soppressione degli avvisi nullable

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Indica all'analisi nullable che l'espressione viene trattata come non-null. Non controlla il valore e non protegge da NullReferenceException.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = "ore";
System.Console.WriteLine(name!.Length);
```

Risultato:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
possiblyNull!.Member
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
        string? text = "ore";
        Console.WriteLine(text!.Length);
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
        Dictionary<string, string> values = new() { ["name"] = "Archer" };
        values.TryGetValue("name", out string? name);
        Console.WriteLine(name!.ToUpperInvariant());
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/null-forgiving).
