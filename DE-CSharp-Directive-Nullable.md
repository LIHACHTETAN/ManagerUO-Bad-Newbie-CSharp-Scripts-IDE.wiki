[Українська](CSharp-Directive-Nullable) · [Русский](RU-CSharp-Directive-Nullable) · [English](EN-CSharp-Directive-Nullable) · [Deutsch](DE-CSharp-Directive-Nullable) · [Français](FR-CSharp-Directive-Nullable) · [Italiano](IT-CSharp-Directive-Nullable) · [Español](ES-CSharp-Directive-Nullable) · [繁體中文](ZH-TW-CSharp-Directive-Nullable) · [日本語](JA-CSharp-Directive-Nullable) · [한국어](KO-CSharp-Directive-Nullable)

# Nullable-Kontext

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Verwaltet nullfähige Anmerkungen und nullbare Warnungen. Fügt zur Laufzeit keine automatischen null-Prüfungen ein.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
#nullable enable
string? name = null;
System.Console.WriteLine(name ?? "Unknown");
```

Ergebnis:

```text
Unknown
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
#nullable enable / disable / restore / enable warnings / enable annotations
```

## Beispiel 1

```csharp
#nullable enable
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
        string? name = null;
        Console.WriteLine(name ?? "Unknown");
    }
}
```

## Beispiel 2

```csharp
#nullable enable annotations
#nullable enable warnings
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
        string? text = "ore";
        if (text is not null) Console.WriteLine(text.Length);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/preprocessor-directives).
