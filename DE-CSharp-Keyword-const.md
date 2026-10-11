[Українська](CSharp-Keyword-const) · [Русский](RU-CSharp-Keyword-const) · [English](EN-CSharp-Keyword-const) · [Deutsch](DE-CSharp-Keyword-const) · [Français](FR-CSharp-Keyword-const) · [Italiano](IT-CSharp-Keyword-const) · [Español](ES-CSharp-Keyword-const) · [繁體中文](ZH-TW-CSharp-Keyword-const) · [日本語](JA-CSharp-Keyword-const) · [한국어](KO-CSharp-Keyword-const)

# C#: `const`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Deklariert einen zur Kompilierungszeit bekannten Wert; Nach der Ankündigung wird es nicht geändert.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
const int Limit = 3;
System.Console.WriteLine(Limit);
```

Ergebnis:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
const int Limit = 5;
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
        const int Limit = 3;
        for (int i = 0; i < Limit; i++) Console.WriteLine(i);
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
        Console.WriteLine(Defaults.Prefix + Defaults.Maximum);
    }
}
public static class Defaults { public const string Prefix = "Limit="; public const int Maximum = 10; }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/const).
