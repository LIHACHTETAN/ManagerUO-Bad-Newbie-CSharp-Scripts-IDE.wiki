[Українська](CSharp-Operator-Assignment) · [Русский](RU-CSharp-Operator-Assignment) · [English](EN-CSharp-Operator-Assignment) · [Deutsch](DE-CSharp-Operator-Assignment) · [Français](FR-CSharp-Operator-Assignment) · [Italiano](IT-CSharp-Operator-Assignment) · [Español](ES-CSharp-Operator-Assignment) · [繁體中文](ZH-TW-CSharp-Operator-Assignment) · [日本語](JA-CSharp-Operator-Assignment) · [한국어](KO-CSharp-Operator-Assignment)

# Aneignung

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Speichert den Wert in einer Variablen oder einem beschreibbaren Element. Zusammengesetzte Formulare wenden die Operation an und zeichnen das Ergebnis auf, ohne die Berechnung der linken Seite zu duplizieren.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 2;
count += 3;
System.Console.WriteLine(count);
```

Ergebnis:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value = expression / value += amount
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
        int value = 10;
        value += 5; value -= 2; value *= 3; value /= 2; value %= 7;
        Console.WriteLine(value);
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
        int mask = 0b0011;
        mask |= 0b0100; mask &= 0b0111; mask ^= 0b0001;
        mask <<= 2; mask >>= 1; mask >>>= 1;
        Console.WriteLine(mask);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/assignment-operator).
