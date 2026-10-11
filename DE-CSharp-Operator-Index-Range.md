[Українська](CSharp-Operator-Index-Range) · [Русский](RU-CSharp-Operator-Index-Range) · [English](EN-CSharp-Operator-Index-Range) · [Deutsch](DE-CSharp-Operator-Index-Range) · [Français](FR-CSharp-Operator-Index-Range) · [Italiano](IT-CSharp-Operator-Index-Range) · [Español](ES-CSharp-Operator-Index-Range) · [繁體中文](ZH-TW-CSharp-Operator-Index-Range) · [日本語](JA-CSharp-Operator-Index-Range) · [한국어](KO-CSharp-Operator-Index-Range)

# Endindizes und -bereiche

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

^1 bezeichnet das letzte Element. Der Bereich schließt den rechten Rand aus; .. unbounded bedeutet das gesamte unterstützte Objekt.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int[] values = [10, 20, 30];
System.Console.WriteLine(values[^1]);
System.Console.WriteLine(string.Join(",", values[..2]));
```

Ergebnis:

```text
30
10,20
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
items[^1] / items[start..end]
```

## Beispiel 1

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
        int[] values = [10, 20, 30, 40];
        Console.WriteLine(values[^1]);
        Console.WriteLine(string.Join(",", values[1..3]));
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
        string name = "archer";
        Console.WriteLine(name[..3]);
        Console.WriteLine(name[^2..]);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/member-access-operators#range-operator-).
