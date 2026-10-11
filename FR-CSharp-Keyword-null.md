[Українська](CSharp-Keyword-null) · [Русский](RU-CSharp-Keyword-null) · [English](EN-CSharp-Keyword-null) · [Deutsch](DE-CSharp-Keyword-null) · [Français](FR-CSharp-Keyword-null) · [Italiano](IT-CSharp-Keyword-null) · [Español](ES-CSharp-Keyword-null) · [繁體中文](ZH-TW-CSharp-Keyword-null) · [日本語](JA-CSharp-Keyword-null) · [한국어](KO-CSharp-Keyword-null)

# C#: `null`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Référence manquante ou valeur nullable. Pas une chaîne ou un nombre vide 0.

## Syntaxe

```csharp
string? text = null;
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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
    }
}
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
        int? amount = null;
        Console.WriteLine(amount.HasValue);
        amount = 5;
        Console.WriteLine(amount.GetValueOrDefault());
    }
}
```

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/null).
