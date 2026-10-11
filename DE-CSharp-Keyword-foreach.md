[Українська](CSharp-Keyword-foreach) · [Русский](RU-CSharp-Keyword-foreach) · [English](EN-CSharp-Keyword-foreach) · [Deutsch](DE-CSharp-Keyword-foreach) · [Français](FR-CSharp-Keyword-foreach) · [Italiano](IT-CSharp-Keyword-foreach) · [Español](ES-CSharp-Keyword-foreach) · [繁體中文](ZH-TW-CSharp-Keyword-foreach) · [日本語](JA-CSharp-Keyword-foreach) · [한국어](KO-CSharp-Keyword-foreach)

# C#: `foreach`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Iteriert über Sequenzelemente; wait foreach liest eine asynchrone Sequenz.

## Syntax

```csharp
foreach (var item in items) { ... }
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
        string[] names = ["ore", "wood"];
        foreach (string name in names) Console.WriteLine(name);
    }
}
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
        Dictionary<string, int> counts = new() { ["ore"] = 5, ["wood"] = 3 };
        foreach (var (name, count) in counts) Console.WriteLine($"{name}={count}");
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-foreach-statement).
