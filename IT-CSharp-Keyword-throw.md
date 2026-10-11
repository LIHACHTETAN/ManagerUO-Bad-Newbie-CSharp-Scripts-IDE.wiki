[Українська](CSharp-Keyword-throw) · [Русский](RU-CSharp-Keyword-throw) · [English](EN-CSharp-Keyword-throw) · [Deutsch](DE-CSharp-Keyword-throw) · [Français](FR-CSharp-Keyword-throw) · [Italiano](IT-CSharp-Keyword-throw) · [Español](ES-CSharp-Keyword-throw) · [繁體中文](ZH-TW-CSharp-Keyword-throw) · [日本語](JA-CSharp-Keyword-throw) · [한국어](KO-CSharp-Keyword-throw)

# C#: `throw`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Genera o rilancia un'eccezione. gettare; nei catch store lo stack iniziale.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { throw new System.InvalidOperationException("Stop"); }
catch (System.InvalidOperationException error) { System.Console.WriteLine(error.Message); }
```

Risultato:

```text
Stop
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
throw new Exception(...); / throw;
```

## Esempio 1: forma base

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

## Esempio 2: un'altra forma pratica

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

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-throw-statement).
