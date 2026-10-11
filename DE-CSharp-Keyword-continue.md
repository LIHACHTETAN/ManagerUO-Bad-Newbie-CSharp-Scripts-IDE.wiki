[Українська](CSharp-Keyword-continue) · [Русский](RU-CSharp-Keyword-continue) · [English](EN-CSharp-Keyword-continue) · [Deutsch](DE-CSharp-Keyword-continue) · [Français](FR-CSharp-Keyword-continue) · [Italiano](IT-CSharp-Keyword-continue) · [Español](ES-CSharp-Keyword-continue) · [繁體中文](ZH-TW-CSharp-Keyword-continue) · [日本語](JA-CSharp-Keyword-continue) · [한국어](KO-CSharp-Keyword-continue)

# C#: `continue`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Überspringt den Rest der aktuellen Iteration und geht zur nächsten über.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
for (int i = 0; i < 3; i++)
{
    if (i == 1) continue;
    System.Console.WriteLine(i);
}
```

Ergebnis:

```text
0
2
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
continue;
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
        for (int i = 0; i < 6; i++) { if (i % 2 == 0) continue; Console.WriteLine(i); }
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
        foreach (string name in new[] { "", "ore", " " }) { if (string.IsNullOrWhiteSpace(name)) continue; Console.WriteLine(name); }
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-continue-statement).
