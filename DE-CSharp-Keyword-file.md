[Українська](CSharp-Keyword-file) · [Русский](RU-CSharp-Keyword-file) · [English](EN-CSharp-Keyword-file) · [Deutsch](DE-CSharp-Keyword-file) · [Français](FR-CSharp-Keyword-file) · [Italiano](IT-CSharp-Keyword-file) · [Español](ES-CSharp-Keyword-file) · [繁體中文](ZH-TW-CSharp-Keyword-file) · [日本語](JA-CSharp-Keyword-file) · [한국어](KO-CSharp-Keyword-file)

# C#: `file`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Beschränkt die Sichtbarkeit des Typs auf die aktuelle Ausgabedatei. Dies ist ein Typmodifikator der obersten Ebene, kein Klassenmitglied.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(Helper.Double(3));
file static class Helper { public static int Double(int x) => x * 2; }
```

Ergebnis:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
file class Helper { ... }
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
        Console.WriteLine(Helper.Double(3));
    }
}
file static class Helper { public static int Double(int value) => value * 2; }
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
        Token value = new(7);
        Console.WriteLine(value.Value);
    }
}
file readonly record struct Token(int Value);
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/file).
