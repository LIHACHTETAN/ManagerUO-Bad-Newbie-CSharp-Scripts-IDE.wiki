[Українська](CSharp-Operator-Cast) · [Русский](RU-CSharp-Operator-Cast) · [English](EN-CSharp-Operator-Cast) · [Deutsch](DE-CSharp-Operator-Cast) · [Français](FR-CSharp-Operator-Cast) · [Italiano](IT-CSharp-Operator-Cast) · [Español](ES-CSharp-Operator-Cast) · [繁體中文](ZH-TW-CSharp-Operator-Cast) · [日本語](JA-CSharp-Operator-Cast) · [한국어](KO-CSharp-Operator-Cast)

# Explizite Konvertierung

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Fordert eine explizite Konvertierung an, insbesondere einen numerischen Operator, einen Referenzumwandlungsoperator oder einen benutzerdefinierten expliziten Operator. Eine unmögliche Referenzumwandlung löst eine Ausnahme aus.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
double value = 3.9;
System.Console.WriteLine((int)value);
```

Ergebnis:

```text
3
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
(TargetType)value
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
        double value = 12.75;
        int whole = (int)value;
        Console.WriteLine(whole);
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
        object value = "ore";
        string name = (string)value;
        Console.WriteLine(name.Length);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#cast-expression).
