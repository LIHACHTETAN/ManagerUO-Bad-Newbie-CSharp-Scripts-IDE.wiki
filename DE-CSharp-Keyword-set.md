[Українська](CSharp-Keyword-set) · [Русский](RU-CSharp-Keyword-set) · [English](EN-CSharp-Keyword-set) · [Deutsch](DE-CSharp-Keyword-set) · [Français](FR-CSharp-Keyword-set) · [Italiano](IT-CSharp-Keyword-set) · [Español](ES-CSharp-Keyword-set) · [繁體中文](ZH-TW-CSharp-Keyword-set) · [日本語](JA-CSharp-Keyword-set) · [한국어](KO-CSharp-Keyword-set)

# C#: `set`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Schreibt den Wert einer Eigenschaft oder eines Indexers. Der neue Wert steht als Wert zur Verfügung.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var item = new Item();
item.Count = 7;
System.Console.WriteLine(item.Count);
class Item { public int Count { get; set; } }
```

Ergebnis:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
set { field = value; }
```

## Beispiel 1: Grundform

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
        Meter value = new();
        value.Amount = -2;
        Console.WriteLine(value.Amount);
    }
}
public class Meter { private int amount; public int Amount { get => amount; set => amount = Math.Max(0, value); } }
```

## Beispiel 2: eine weitere praktische Form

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
        Storage storage = new();
        storage[0] = "ore";
        Console.WriteLine(storage[0]);
    }
}
public class Storage { private readonly string[] values = new string[2]; public string this[int index] { get => values[index]; set => values[index] = value; } }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/set).
