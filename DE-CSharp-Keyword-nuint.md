[Українська](CSharp-Keyword-nuint) · [Русский](RU-CSharp-Keyword-nuint) · [English](EN-CSharp-Keyword-nuint) · [Deutsch](DE-CSharp-Keyword-nuint) · [Français](FR-CSharp-Keyword-nuint) · [Italiano](IT-CSharp-Keyword-nuint) · [Español](ES-CSharp-Keyword-nuint) · [繁體中文](ZH-TW-CSharp-Keyword-nuint) · [日本語](JA-CSharp-Keyword-nuint) · [한국어](KO-CSharp-Keyword-nuint)

# C#: `nuint`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Eine vorzeichenlose Ganzzahl der Größe des Maschinenzeigers.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
nuint amount = 12;
System.Console.WriteLine(amount + 2);
```

Ergebnis:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
nuint value = 120;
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
        nuint first = 120;
        nuint second = 2;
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
        nuint[] values = [120, 2, 3];
        foreach (nuint value in values) Console.WriteLine(value);
        Console.WriteLine(nuint.MaxValue);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
