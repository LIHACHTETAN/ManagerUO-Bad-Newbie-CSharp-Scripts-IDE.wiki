[Українська](CSharp-Directive-Define) · [Русский](RU-CSharp-Directive-Define) · [English](EN-CSharp-Directive-Define) · [Deutsch](DE-CSharp-Directive-Define) · [Français](FR-CSharp-Directive-Define) · [Italiano](IT-CSharp-Directive-Define) · [Español](ES-CSharp-Directive-Define) · [繁體中文](ZH-TW-CSharp-Directive-Define) · [日本語](JA-CSharp-Directive-Define) · [한국어](KO-CSharp-Directive-Define)

# Compilare simboli

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

#define dichiara un carattere locale, #undef lo sovrascrive. Le direttive vengono posizionate prima del primo token di file normale.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define REPORT
#undef REPORT
#if REPORT
System.Console.WriteLine("Enabled");
#else
System.Console.WriteLine("Disabled");
#endif
```

Risultato:

```text
Disabled
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
#define NAME / #undef NAME
```

## Esempio 1

```csharp
#define REPORT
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
        #if REPORT
        Console.WriteLine("Report");
        #endif
    }
}
```

## Esempio 2

```csharp
#define REPORT
#undef REPORT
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
        #if REPORT
        Console.WriteLine("Report");
        #else
        Console.WriteLine("Disabled");
        #endif
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
