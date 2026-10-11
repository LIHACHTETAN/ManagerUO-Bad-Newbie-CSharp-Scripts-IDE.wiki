[Українська](CSharp-Keyword-byte) · [Русский](RU-CSharp-Keyword-byte) · [English](EN-CSharp-Keyword-byte) · [Deutsch](DE-CSharp-Keyword-byte) · [Français](FR-CSharp-Keyword-byte) · [Italiano](IT-CSharp-Keyword-byte) · [Español](ES-CSharp-Keyword-byte) · [繁體中文](ZH-TW-CSharp-Keyword-byte) · [日本語](JA-CSharp-Keyword-byte) · [한국어](KO-CSharp-Keyword-byte)

# C#: `byte`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Eine vorzeichenlose 8-Bit-Ganzzahl von 0 bis 255.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
byte amount = 12;
System.Console.WriteLine(amount + 2);
```

Ergebnis:

```text
14
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
byte value = 12;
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
        byte first = 12;
        byte second = 2;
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
        byte[] values = [12, 2, 3];
        foreach (byte value in values) Console.WriteLine(value);
        Console.WriteLine(byte.MaxValue);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/integral-numeric-types).
