[Українська](CSharp-Keyword-and) · [Русский](RU-CSharp-Keyword-and) · [English](EN-CSharp-Keyword-and) · [Deutsch](DE-CSharp-Keyword-and) · [Français](FR-CSharp-Keyword-and) · [Italiano](IT-CSharp-Keyword-and) · [Español](ES-CSharp-Keyword-and) · [繁體中文](ZH-TW-CSharp-Keyword-and) · [日本語](JA-CSharp-Keyword-and) · [한국어](KO-CSharp-Keyword-and)

# C#: `and`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Kombiniert Bilder: beide müssen übereinstimmen. Dies ist ein Musterkombinator, kein logischer Operator &&.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 15;
System.Console.WriteLine(value is > 10 and < 20);
```

Ergebnis:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value is pattern1 and pattern2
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
        int value = 15;
        Console.WriteLine(value is > 10 and < 20);
        Console.WriteLine(value is 12 or 15);
        Console.WriteLine(value is not 0);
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
        string? text = "ore";
        Console.WriteLine(text is not null and { Length: > 1 });
        Console.WriteLine(text is "ore" or "wood");
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns#logical-patterns).
