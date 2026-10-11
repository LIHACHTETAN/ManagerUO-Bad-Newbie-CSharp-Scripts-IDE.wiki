[Українська](CSharp-Keyword-required) · [Русский](RU-CSharp-Keyword-required) · [English](EN-CSharp-Keyword-required) · [Deutsch](DE-CSharp-Keyword-required) · [Français](FR-CSharp-Keyword-required) · [Italiano](IT-CSharp-Keyword-required) · [Español](ES-CSharp-Keyword-required) · [繁體中文](ZH-TW-CSharp-Keyword-required) · [日本語](JA-CSharp-Keyword-required) · [한국어](KO-CSharp-Keyword-required)

# C#: `required`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Erfordert, dass das Mitglied während der Initialisierung aufgerufen wird, es sei denn, der Konstruktor ist mit SetsRequiredMembers markiert.

## Syntax

```csharp
public required string Name { get; init; }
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
        Profile profile = new() { Name = "Archer" };
        Console.WriteLine(profile.Name);
    }
}
public class Profile { public required string Name { get; init; } }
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
        Item item = new() { Code = 12, Label = "Ore" };
        Console.WriteLine($"{item.Code}:{item.Label}");
    }
}
public class Item { public required int Code { get; init; } public required string Label { get; init; } }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/required).
