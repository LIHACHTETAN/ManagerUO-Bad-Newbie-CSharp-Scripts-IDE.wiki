[Українська](CSharp-Keyword-yield) · [Русский](RU-CSharp-Keyword-yield) · [English](EN-CSharp-Keyword-yield) · [Deutsch](DE-CSharp-Keyword-yield) · [Français](FR-CSharp-Keyword-yield) · [Italiano](IT-CSharp-Keyword-yield) · [Español](ES-CSharp-Keyword-yield) · [繁體中文](ZH-TW-CSharp-Keyword-yield) · [日本語](JA-CSharp-Keyword-yield) · [한국어](KO-CSharp-Keyword-yield)

# C#: `yield`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Erstellt eine Iteratormethode: yield return gibt das nächste Element aus; yield break beendet die Sequenz. Der Code wird während der Iteration ausgeführt.

## Syntax

```csharp
yield return expression; / yield break;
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
        foreach (int value in Sequences.Count(3)) Console.WriteLine(value);
    }
}
public static class Sequences { public static IEnumerable<int> Count(int count) { for (int i = 0; i < count; i++) yield return i; yield break; } }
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
        await foreach (int value in Sequences.CountAsync(3)) Console.WriteLine(value);
    }
}
public static class Sequences { public static async IAsyncEnumerable<int> CountAsync(int count) { for (int i = 0; i < count; i++) { await Task.Delay(1); yield return i; } } }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/yield).
