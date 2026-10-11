[Українська](CSharp-Keyword-nint) · [Русский](RU-CSharp-Keyword-nint) · [English](EN-CSharp-Keyword-nint) · [Deutsch](DE-CSharp-Keyword-nint) · [Français](FR-CSharp-Keyword-nint) · [Italiano](IT-CSharp-Keyword-nint) · [Español](ES-CSharp-Keyword-nint) · [繁體中文](ZH-TW-CSharp-Keyword-nint) · [日本語](JA-CSharp-Keyword-nint) · [한국어](KO-CSharp-Keyword-nint)

# C#: `nint`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Ganzzahl mit Vorzeichen Die Größe des Maschinenzeigers.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
nint amount = 12;
System.Console.WriteLine(amount + 2);
```

Ergebnis:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
nint value = 120;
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
        nint first = 120;
        nint second = 2;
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
        nint[] values = [120, 2, 3];
        foreach (nint value in values) Console.WriteLine(value);
        Console.WriteLine(nint.MaxValue);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
