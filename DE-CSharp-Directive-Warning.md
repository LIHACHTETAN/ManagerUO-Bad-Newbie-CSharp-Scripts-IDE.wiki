[Українська](CSharp-Directive-Warning) · [Русский](RU-CSharp-Directive-Warning) · [English](EN-CSharp-Directive-Warning) · [Deutsch](DE-CSharp-Directive-Warning) · [Français](FR-CSharp-Directive-Warning) · [Italiano](IT-CSharp-Directive-Warning) · [Español](ES-CSharp-Directive-Warning) · [繁體中文](ZH-TW-CSharp-Directive-Warning) · [日本語](JA-CSharp-Directive-Warning) · [한국어](KO-CSharp-Directive-Warning)

# Compiler-Meldung

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Fügt eine Urheberrechtswarnung hinzu. Die Warnung selbst stoppt die Kompilierung nicht, sofern Warnungen nicht als Fehler interpretiert werden.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#warning Review this example
System.Console.WriteLine("Ready");
```

Ergebnis:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#warning message
```

## Beispiel 1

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

## Beispiel 2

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

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
