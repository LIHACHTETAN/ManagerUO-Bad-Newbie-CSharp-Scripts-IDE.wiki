[Українська](CSharp-Keyword-sbyte) · [Русский](RU-CSharp-Keyword-sbyte) · [English](EN-CSharp-Keyword-sbyte) · [Deutsch](DE-CSharp-Keyword-sbyte) · [Français](FR-CSharp-Keyword-sbyte) · [Italiano](IT-CSharp-Keyword-sbyte) · [Español](ES-CSharp-Keyword-sbyte) · [繁體中文](ZH-TW-CSharp-Keyword-sbyte) · [日本語](JA-CSharp-Keyword-sbyte) · [한국어](KO-CSharp-Keyword-sbyte)

# C#: `sbyte`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Eine vorzeichenbehaftete 8-Bit-Ganzzahl von −128 bis 127.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
sbyte amount = 12;
System.Console.WriteLine(amount + 2);
```

Ergebnis:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
sbyte value = 12;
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
        sbyte first = 12;
        sbyte second = 2;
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
        sbyte[] values = [12, 2, 3];
        foreach (sbyte value in values) Console.WriteLine(value);
        Console.WriteLine(sbyte.MaxValue);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
