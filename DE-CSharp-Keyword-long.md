[Українська](CSharp-Keyword-long) · [Русский](RU-CSharp-Keyword-long) · [English](EN-CSharp-Keyword-long) · [Deutsch](DE-CSharp-Keyword-long) · [Français](FR-CSharp-Keyword-long) · [Italiano](IT-CSharp-Keyword-long) · [Español](ES-CSharp-Keyword-long) · [繁體中文](ZH-TW-CSharp-Keyword-long) · [日本語](JA-CSharp-Keyword-long) · [한국어](KO-CSharp-Keyword-long)

# C#: `long`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Eine vorzeichenbehaftete 64-Bit-Ganzzahl.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
long amount = 12L;
System.Console.WriteLine(amount + 2);
```

Ergebnis:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
long value = 120L;
```

Der Typ der Variablen bestimmt den Bereich und die Regeln der Arithmetik. Um den Überlauf von Ganzzahlen zu überprüfen, verwenden Sie geprüft; für die Textkonvertierung – TryParse.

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
        long first = 120L;
        long second = 2;
        Console.WriteLine(first + second);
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
        long[] values = [120L, 2, 3];
        foreach (long value in values) Console.WriteLine(value);
        Console.WriteLine(long.MaxValue);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
