[Українська](CSharp-Keyword-init) · [Русский](RU-CSharp-Keyword-init) · [English](EN-CSharp-Keyword-init) · [Deutsch](DE-CSharp-Keyword-init) · [Français](FR-CSharp-Keyword-init) · [Italiano](IT-CSharp-Keyword-init) · [Español](ES-CSharp-Keyword-init) · [繁體中文](ZH-TW-CSharp-Keyword-init) · [日本語](JA-CSharp-Keyword-init) · [한국어](KO-CSharp-Keyword-init)

# C#: `init`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Ermöglicht die Zuweisung der Eigenschaft bei der Initialisierung des Objekts, anstatt sie später willkürlich zu ändern.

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

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/init).
