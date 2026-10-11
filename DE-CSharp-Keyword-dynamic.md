[Українська](CSharp-Keyword-dynamic) · [Русский](RU-CSharp-Keyword-dynamic) · [English](EN-CSharp-Keyword-dynamic) · [Deutsch](DE-CSharp-Keyword-dynamic) · [Français](FR-CSharp-Keyword-dynamic) · [Italiano](IT-CSharp-Keyword-dynamic) · [Español](ES-CSharp-Keyword-dynamic) · [繁體中文](ZH-TW-CSharp-Keyword-dynamic) · [日本語](JA-CSharp-Keyword-dynamic) · [한국어](KO-CSharp-Keyword-dynamic)

# C#: `dynamic`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Verzögert die Auswahl der unterstützten Vorgänge bis zur Ausführung. Beim Start treten Fehler aufgrund fehlender Mitglieder auf.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
dynamic text = "ore";
System.Console.WriteLine(text.ToUpperInvariant());
```

Ergebnis:

```text
ORE
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
dynamic value = expression;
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
        dynamic value = "ore";
        Console.WriteLine(value.ToUpperInvariant());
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
        dynamic value = new System.Dynamic.ExpandoObject();
        value.Name = "wood"; value.Count = 4;
        Console.WriteLine($"{value.Name}:{value.Count}");
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
