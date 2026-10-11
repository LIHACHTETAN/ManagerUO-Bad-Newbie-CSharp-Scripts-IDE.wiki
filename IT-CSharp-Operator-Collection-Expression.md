[Українська](CSharp-Operator-Collection-Expression) · [Русский](RU-CSharp-Operator-Collection-Expression) · [English](EN-CSharp-Operator-Collection-Expression) · [Deutsch](DE-CSharp-Operator-Collection-Expression) · [Français](FR-CSharp-Operator-Collection-Expression) · [Italiano](IT-CSharp-Operator-Collection-Expression) · [Español](ES-CSharp-Operator-Collection-Expression) · [繁體中文](ZH-TW-CSharp-Operator-Collection-Expression) · [日本語](JA-CSharp-Operator-Collection-Expression) · [한국어](KO-CSharp-Operator-Collection-Expression)

# Collezioni e diffusione

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

L'espressione di raccolta richiede un tipo di destinazione; spread aggiunge elementi di un'altra sequenza. Non confondere lo spread con il range.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] first = [1, 2];
int[] all = [.. first, 3];
System.Console.WriteLine(string.Join(",", all));
```

Risultato:

```text
1,2,3
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
int[] values = [1, ..other, 5];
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
        int[] middle = [2, 3];
        int[] values = [1, ..middle, 4];
        Console.WriteLine(string.Join(",", values));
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
        List<string> names = ["ore", "wood"];
        List<string> all = [..names, "food"];
        Console.WriteLine(all.Count);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/collection-expressions).
