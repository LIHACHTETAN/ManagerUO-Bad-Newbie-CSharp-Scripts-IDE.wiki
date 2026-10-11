[Українська](CSharp-Keyword-finally) · [Русский](RU-CSharp-Keyword-finally) · [English](EN-CSharp-Keyword-finally) · [Deutsch](DE-CSharp-Keyword-finally) · [Français](FR-CSharp-Keyword-finally) · [Italiano](IT-CSharp-Keyword-finally) · [Español](ES-CSharp-Keyword-finally) · [繁體中文](ZH-TW-CSharp-Keyword-finally) · [日本語](JA-CSharp-Keyword-finally) · [한국어](KO-CSharp-Keyword-finally)

# C#: `finally`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Führt abschließende Aktionen beim Try-Exit aus, insbesondere während einer Ausnahme. Im Falle eines Unfalls kann die Garantie nicht übernommen werden.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { System.Console.WriteLine("Work"); }
finally { System.Console.WriteLine("Cleanup"); }
```

Ergebnis:

```text
Work
Cleanup
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
finally { ... }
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
        try { int number = int.Parse("invalid"); Console.WriteLine(number); }
        catch (FormatException error) { Console.WriteLine(error.Message); }
        finally { Console.WriteLine("Finished"); }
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
        try { Validation.Positive(-1); }
        catch (ArgumentOutOfRangeException error) when (error.ParamName == "value") { Console.WriteLine("Negative value"); }
        finally { Console.WriteLine("Cleanup"); }
    }
}
public static class Validation { public static void Positive(int value) { if (value < 0) throw new ArgumentOutOfRangeException(nameof(value)); } }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-try-finally-statement).
