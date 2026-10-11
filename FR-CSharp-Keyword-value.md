[Українська](CSharp-Keyword-value) · [Русский](RU-CSharp-Keyword-value) · [English](EN-CSharp-Keyword-value) · [Deutsch](DE-CSharp-Keyword-value) · [Français](FR-CSharp-Keyword-value) · [Italiano](IT-CSharp-Keyword-value) · [Español](ES-CSharp-Keyword-value) · [繁體中文](ZH-TW-CSharp-Keyword-value) · [日本語](JA-CSharp-Keyword-value) · [한국어](KO-CSharp-Keyword-value)

# C#: `value`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Un paramètre implicite set/init/add/remove avec la valeur transmise par l'appel.

## Syntaxe

```csharp
set => field = value;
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

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/value).
