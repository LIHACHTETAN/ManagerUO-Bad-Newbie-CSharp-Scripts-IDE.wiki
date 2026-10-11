[Українська](CSharp-Keyword-throw) · [Русский](RU-CSharp-Keyword-throw) · [English](EN-CSharp-Keyword-throw) · [Deutsch](DE-CSharp-Keyword-throw) · [Français](FR-CSharp-Keyword-throw) · [Italiano](IT-CSharp-Keyword-throw) · [Español](ES-CSharp-Keyword-throw) · [繁體中文](ZH-TW-CSharp-Keyword-throw) · [日本語](JA-CSharp-Keyword-throw) · [한국어](KO-CSharp-Keyword-throw)

# C#: `throw`

[Manuel C#](FR-CSharp-Complete-Reference) · [Guide pratique](FR-CSharp-Language-Manual)

Lance ou relance une exception. lancer; dans catch stocke la pile initiale.






<!-- SIMPLE-CSharp-START -->
### Exemple simple (Example.cs)

Enregistrez cet exemple séparément dans `Example.cs`. Exécutez-le indépendamment des autres exemples de cette page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { throw new System.InvalidOperationException("Stop"); }
catch (System.InvalidOperationException error) { System.Console.WriteLine(error.Message); }
```

Résultat:

```text
Stop
```

<!-- SIMPLE-CSharp-END -->

## Syntaxe

```csharp
throw new Exception(...); / throw;
```

## Exemple 1 : formulaire de base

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

## Exemple 2 : une autre forme pratique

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

Source officielle : [Microsoft Apprendre](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-throw-statement).
