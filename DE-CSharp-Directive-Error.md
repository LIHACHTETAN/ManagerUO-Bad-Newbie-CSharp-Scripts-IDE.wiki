[Українська](CSharp-Directive-Error) · [Русский](RU-CSharp-Directive-Error) · [English](EN-CSharp-Directive-Error) · [Deutsch](DE-CSharp-Directive-Error) · [Français](FR-CSharp-Directive-Error) · [Italiano](IT-CSharp-Directive-Error) · [Español](ES-CSharp-Directive-Error) · [繁體中文](ZH-TW-CSharp-Directive-Error) · [日本語](JA-CSharp-Directive-Error) · [한국어](KO-CSharp-Directive-Error)

# Offensichtlicher Kompilierungsfehler

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Stoppt die Kompilierung mit einem Autorenfehler, wenn die Direktive zum aktiven Zweig gehört. Die Beispiele zeigen Bedingungen für eine absichtliche Ablehnung.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#define CONFIGURED
#if !CONFIGURED
#error Missing configuration
#endif
System.Console.WriteLine("Configured");
```

Dieses Beispiel wird kompiliert: CONFIGURED ist definiert, deshalb ist der #error-Zweig inaktiv. Die absichtlich fehlerhaften Beispiele darunter bleiben gekennzeichnet.

Ergebnis:

```text
Configured
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#error message
```

Diese Beispiele werden absichtlich nicht kompiliert. Nachdem Sie die gewünschte Konfiguration festgelegt haben, entfernen Sie den Fehler oder verschieben Sie ihn in einen inaktiven Zweig.

**Status: Absichtlicher Kompilierungsfehler.**

## Beispiel 1

```csharp
#error Missing required configuration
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
        Console.WriteLine("Never reached");
    }
}
```

## Beispiel 2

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
        #if !CONFIGURED
        #error Define CONFIGURED before compiling
        #endif
        Console.WriteLine("Configured");
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
