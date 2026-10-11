[Українська](CSharp-Keyword-get) · [Русский](RU-CSharp-Keyword-get) · [English](EN-CSharp-Keyword-get) · [Deutsch](DE-CSharp-Keyword-get) · [Français](FR-CSharp-Keyword-get) · [Italiano](IT-CSharp-Keyword-get) · [Español](ES-CSharp-Keyword-get) · [繁體中文](ZH-TW-CSharp-Keyword-get) · [日本語](JA-CSharp-Keyword-get) · [한국어](KO-CSharp-Keyword-get)

# C#: `get`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Lit la valeur d'une propriété ou d'un indexeur ; peut effectuer des calculs.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new Item().Count);
class Item { public int Count { get { return 3; } } }
```

Résultat:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
get => expression; / get { return expression; }
```

## Exemple 1 : formulaire de base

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

## Exemple 2 : une autre forme pratique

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

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/get).
