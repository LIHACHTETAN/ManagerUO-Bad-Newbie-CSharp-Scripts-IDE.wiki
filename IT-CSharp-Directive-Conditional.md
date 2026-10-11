[Українська](CSharp-Directive-Conditional) · [Русский](RU-CSharp-Directive-Conditional) · [English](EN-CSharp-Directive-Conditional) · [Deutsch](DE-CSharp-Directive-Conditional) · [Français](FR-CSharp-Directive-Conditional) · [Italiano](IT-CSharp-Directive-Conditional) · [Español](ES-CSharp-Directive-Conditional) · [繁體中文](ZH-TW-CSharp-Directive-Conditional) · [日本語](JA-CSharp-Directive-Conditional) · [한국어](KO-CSharp-Directive-Conditional)

# Compilazione condizionale

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Seleziona parti del codice sorgente durante la compilazione tramite simboli, non tramite variabili runtime.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

Risultato:

```text
Enabled
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
#if FEATURE
// code
#elif OTHER
// other code
#else
// fallback
#endif
```

## Esempio 1

```csharp
#define FEATURE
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
        #if FEATURE
        Console.WriteLine("Feature enabled");
        #else
        Console.WriteLine("Fallback");
        #endif
    }
}
```

## Esempio 2

```csharp
#define SECOND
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
        #if FIRST
        Console.WriteLine("First");
        #elif SECOND
        Console.WriteLine("Second");
        #else
        Console.WriteLine("Neither");
        #endif
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
