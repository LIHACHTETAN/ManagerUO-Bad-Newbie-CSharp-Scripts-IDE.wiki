[Українська](CSharp-Keyword-var) · [Русский](RU-CSharp-Keyword-var) · [English](EN-CSharp-Keyword-var) · [Deutsch](DE-CSharp-Keyword-var) · [Français](FR-CSharp-Keyword-var) · [Italiano](IT-CSharp-Keyword-var) · [Español](ES-CSharp-Keyword-var) · [繁體中文](ZH-TW-CSharp-Keyword-var) · [日本語](JA-CSharp-Keyword-var) · [한국어](KO-CSharp-Keyword-var)

# C#: `var`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Fordert den Compiler auf, den statischen Typ einer lokalen Variablen aus ihrem Initialisierer abzuleiten. Das ist nicht dynamisch.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var count = 3;
System.Console.WriteLine(count.GetType().Name);
```

Ergebnis:

```text
Int32
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
var value = expression;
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
        var number = 12;
        var name = "ore";
        Console.WriteLine($"{number.GetType().Name}:{name.GetType().Name}");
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
        var item = new { Name = "ore", Count = 3 };
        var list = new List<int> { 1, 2, 3 };
        Console.WriteLine($"{item.Name}:{list.Sum()}");
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/declarations#implicitly-typed-local-variables).
