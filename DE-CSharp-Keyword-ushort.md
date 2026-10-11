[Українська](CSharp-Keyword-ushort) · [Русский](RU-CSharp-Keyword-ushort) · [English](EN-CSharp-Keyword-ushort) · [Deutsch](DE-CSharp-Keyword-ushort) · [Français](FR-CSharp-Keyword-ushort) · [Italiano](IT-CSharp-Keyword-ushort) · [Español](ES-CSharp-Keyword-ushort) · [繁體中文](ZH-TW-CSharp-Keyword-ushort) · [日本語](JA-CSharp-Keyword-ushort) · [한국어](KO-CSharp-Keyword-ushort)

# C#: `ushort`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Eine vorzeichenlose 16-Bit-Ganzzahl.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
ushort amount = 12;
System.Console.WriteLine(amount + 2);
```

Ergebnis:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
ushort value = 120;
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
        ushort first = 120;
        ushort second = 2;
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
        ushort[] values = [120, 2, 3];
        foreach (ushort value in values) Console.WriteLine(value);
        Console.WriteLine(ushort.MaxValue);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
