[Українська](CSharp-Keyword-throw) · [Русский](RU-CSharp-Keyword-throw) · [English](EN-CSharp-Keyword-throw) · [Deutsch](DE-CSharp-Keyword-throw) · [Français](FR-CSharp-Keyword-throw) · [Italiano](IT-CSharp-Keyword-throw) · [Español](ES-CSharp-Keyword-throw) · [繁體中文](ZH-TW-CSharp-Keyword-throw) · [日本語](JA-CSharp-Keyword-throw) · [한국어](KO-CSharp-Keyword-throw)

# C#: `throw`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Löst eine Ausnahme aus oder löst sie erneut aus. werfen; in Catch speichert den anfänglichen Stapel.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { throw new System.InvalidOperationException("Stop"); }
catch (System.InvalidOperationException error) { System.Console.WriteLine(error.Message); }
```

Ergebnis:

```text
Stop
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
throw new Exception(...); / throw;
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

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-throw-statement).
