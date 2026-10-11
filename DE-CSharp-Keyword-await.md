[Українська](CSharp-Keyword-await) · [Русский](RU-CSharp-Keyword-await) · [English](EN-CSharp-Keyword-await) · [Deutsch](DE-CSharp-Keyword-await) · [Français](FR-CSharp-Keyword-await) · [Italiano](IT-CSharp-Keyword-await) · [Español](ES-CSharp-Keyword-await) · [繁體中文](ZH-TW-CSharp-Keyword-await) · [日本語](JA-CSharp-Keyword-await) · [한국어](KO-CSharp-Keyword-await)

# C#: `await`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Wartet asynchron auf eine erwartbare Operation und empfängt deren Ergebnis; Beim Warten treten Betriebsfehler auf.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
await System.Threading.Tasks.Task.Delay(1);
System.Console.WriteLine("Done");
```

Ergebnis:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
var result = await operation;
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
        int result = await Jobs.DoubleAsync(4);
        Console.WriteLine(result);
    }
}
public static class Jobs { public static async Task<int> DoubleAsync(int value) { await Task.Delay(1); return value * 2; } }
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
        Task<int>[] jobs = [Jobs.CountAsync(2), Jobs.CountAsync(3)];
        int[] results = await Task.WhenAll(jobs);
        Console.WriteLine(results.Sum());
    }
}
public static class Jobs { public static async Task<int> CountAsync(int value) { await Task.Yield(); return value; } }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/await).
