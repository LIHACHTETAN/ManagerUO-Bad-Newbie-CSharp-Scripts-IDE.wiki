[Українська](CSharp-Keyword-static) · [Русский](RU-CSharp-Keyword-static) · [English](EN-CSharp-Keyword-static) · [Deutsch](DE-CSharp-Keyword-static) · [Français](FR-CSharp-Keyword-static) · [Italiano](IT-CSharp-Keyword-static) · [Español](ES-CSharp-Keyword-static) · [繁體中文](ZH-TW-CSharp-Keyword-static) · [日本語](JA-CSharp-Keyword-static) · [한국어](KO-CSharp-Keyword-static)

# C#: `static`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Bindet einen Member an einen Typ statt an eine Instanz. Die statische Klasse enthält nur statische Mitglieder. Statisches Lambda erfasst keine lokalen Variablen.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(Tools.Double(4));
static class Tools { public static int Double(int x) => x * 2; }
```

Ergebnis:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
static class Tools { public static int Value { get; } }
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
        Console.WriteLine(Tools.Double(6));
    }
}
public static class Tools { public static int Double(int value) => value * 2; }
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
        int[] values = [1, 2, 3];
        Console.WriteLine(values.Select(static value => value * value).Sum());
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/static).
