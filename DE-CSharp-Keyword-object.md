[Українська](CSharp-Keyword-object) · [Русский](RU-CSharp-Keyword-object) · [English](EN-CSharp-Keyword-object) · [Deutsch](DE-CSharp-Keyword-object) · [Français](FR-CSharp-Keyword-object) · [Italiano](IT-CSharp-Keyword-object) · [Español](ES-CSharp-Keyword-object) · [繁體中文](ZH-TW-CSharp-Keyword-object) · [日本語](JA-CSharp-Keyword-object) · [한국어](KO-CSharp-Keyword-object)

# C#: `object`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Basisobjekttyp .NET. Der Wert type wird gepackt, wenn er object zugewiesen wird.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = 7;
if (value is int number) System.Console.WriteLine(number + 1);
```

Ergebnis:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
object value = 42;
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
        object value = 42;
        if (value is int number) Console.WriteLine(number + 1);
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
        object[] values = ["ore", 12, true];
        foreach (object value in values) Console.WriteLine(value.GetType().Name);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/reference-types).
