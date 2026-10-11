[Українська](CSharp-Operator-Interpolation) · [Русский](RU-CSharp-Operator-Interpolation) · [English](EN-CSharp-Operator-Interpolation) · [Deutsch](DE-CSharp-Operator-Interpolation) · [Français](FR-CSharp-Operator-Interpolation) · [Italiano](IT-CSharp-Operator-Interpolation) · [Español](ES-CSharp-Operator-Interpolation) · [繁體中文](ZH-TW-CSharp-Operator-Interpolation) · [日本語](JA-CSharp-Operator-Interpolation) · [한국어](KO-CSharp-Operator-Interpolation)

# Zeilenformulare

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Durch Interpolation werden Einfügungen in einer Zeichenfolge berechnet. wörtlich behält Backslashes bei; raw-literal ermöglicht verschachtelte Anführungszeichen und mehrzeiligen Text.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
System.Console.WriteLine($"Count={count}");
```

Ergebnis:

```text
Count=3
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
$"{value:format}" / @"text" / """text"""
```

## Beispiel 1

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
        decimal amount = 12.5M;
        string text = $"Amount: {amount:F2}";
        Console.WriteLine(text);
        Console.WriteLine(@"C:\Scripts\Data");
    }
}
```

## Beispiel 2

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
        string json = """{"name":"ore","count":3}""";
        Console.WriteLine(json);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/string-interpolation).
