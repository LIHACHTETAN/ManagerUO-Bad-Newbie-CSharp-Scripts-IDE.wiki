[Українська](CSharp-Operator-Equality) · [Русский](RU-CSharp-Operator-Equality) · [English](EN-CSharp-Operator-Equality) · [Deutsch](DE-CSharp-Operator-Equality) · [Français](FR-CSharp-Operator-Equality) · [Italiano](IT-CSharp-Operator-Equality) · [Español](ES-CSharp-Operator-Equality) · [繁體中文](ZH-TW-CSharp-Operator-Equality) · [日本語](JA-CSharp-Operator-Equality) · [한국어](KO-CSharp-Operator-Equality)

# Gleichwertigkeit

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Prüft auf Gleichheit oder Ungleichheit. Bei Klassen prüft der normale Vergleich oft Referenzen; string und Datensatz haben ein Verhalten nach Wert.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string first = "ore";
string second = new string(['o', 'r', 'e']);
System.Console.WriteLine(first == second);
```

Ergebnis:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
left == right / left != right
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
        string left = "ore", right = new string(['o', 'r', 'e']);
        Console.WriteLine(left == right);
        Console.WriteLine(left != "wood");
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
        Point first = new(1, 2), second = new(1, 2);
        Console.WriteLine(first == second);
    }
}
public readonly record struct Point(int X, int Y);
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/equality-operators).
