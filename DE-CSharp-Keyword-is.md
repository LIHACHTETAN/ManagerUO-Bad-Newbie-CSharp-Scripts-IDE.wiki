[Українська](CSharp-Keyword-is) · [Русский](RU-CSharp-Keyword-is) · [English](EN-CSharp-Keyword-is) · [Deutsch](DE-CSharp-Keyword-is) · [Français](FR-CSharp-Keyword-is) · [Italiano](IT-CSharp-Keyword-is) · [Español](ES-CSharp-Keyword-is) · [繁體中文](ZH-TW-CSharp-Keyword-is) · [日本語](JA-CSharp-Keyword-is) · [한국어](KO-CSharp-Keyword-is)

# C#: `is`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Überprüft den Typ oder das Bild eines Werts und kann die entsprechenden Teile an Variablen binden.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = 7;
if (value is int number) System.Console.WriteLine(number + 1);
```

Ergebnis:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value is Type variable / value is pattern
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
        object value = 12;
        if (value is int number) Console.WriteLine(number + 1);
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
        int[] values = [1, 2, 3];
        Console.WriteLine(values is [1, .., 3]);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/is).
