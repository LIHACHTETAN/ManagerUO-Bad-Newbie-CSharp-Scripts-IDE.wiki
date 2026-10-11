[Українська](CSharp-Directive-Warning) · [Русский](RU-CSharp-Directive-Warning) · [English](EN-CSharp-Directive-Warning) · [Deutsch](DE-CSharp-Directive-Warning) · [Français](FR-CSharp-Directive-Warning) · [Italiano](IT-CSharp-Directive-Warning) · [Español](ES-CSharp-Directive-Warning) · [繁體中文](ZH-TW-CSharp-Directive-Warning) · [日本語](JA-CSharp-Directive-Warning) · [한국어](KO-CSharp-Directive-Warning)

# Messaggio del compilatore

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Aggiunge un avviso di copyright. L'avviso stesso non interrompe la compilazione, se gli avvisi non vengono interpretati come errori.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#warning Review this example
System.Console.WriteLine("Ready");
```

Risultato:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
#warning message
```

## Esempio 1

```csharp
#warning Review the sample configuration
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
        Console.WriteLine("Ready");
    }
}
```

## Esempio 2

```csharp
#define SAMPLE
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
        #if SAMPLE
        #warning Sample mode is active
        #endif
        Console.WriteLine("Mode selected");
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
