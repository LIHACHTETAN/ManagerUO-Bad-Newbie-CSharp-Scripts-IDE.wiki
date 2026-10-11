[Українська](CSharp-Keyword-finally) · [Русский](RU-CSharp-Keyword-finally) · [English](EN-CSharp-Keyword-finally) · [Deutsch](DE-CSharp-Keyword-finally) · [Français](FR-CSharp-Keyword-finally) · [Italiano](IT-CSharp-Keyword-finally) · [Español](ES-CSharp-Keyword-finally) · [繁體中文](ZH-TW-CSharp-Keyword-finally) · [日本語](JA-CSharp-Keyword-finally) · [한국어](KO-CSharp-Keyword-finally)

# C#: `finally`

[Manual C#](ES-CSharp-Complete-Reference) · [Guía Práctica](ES-CSharp-Language-Manual)

Realiza acciones finales al intentar salir, particularmente durante una excepción. No garantizado en caso de accidente.






<!-- SIMPLE-CSharp-START -->
### Ejemplo sencillo (Example.cs)

Guarde este ejemplo por separado como `Example.cs`. Ejecútelo independientemente de los demás ejemplos de esta página.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
try { System.Console.WriteLine("Work"); }
finally { System.Console.WriteLine("Cleanup"); }
```

Resultado:

```text
Work
Cleanup
```

<!-- SIMPLE-CSharp-END -->

## Sintaxis

```csharp
finally { ... }
```

## Ejemplo 1: forma básica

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

## Ejemplo 2: otra forma práctica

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

Fuente oficial: [Microsoft Aprender](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/exception-handling-statements#the-try-finally-statement).
