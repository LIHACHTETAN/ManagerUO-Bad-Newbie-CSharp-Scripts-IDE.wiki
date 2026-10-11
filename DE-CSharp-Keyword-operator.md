[Українська](CSharp-Keyword-operator) · [Русский](RU-CSharp-Keyword-operator) · [English](EN-CSharp-Keyword-operator) · [Deutsch](DE-CSharp-Keyword-operator) · [Français](FR-CSharp-Keyword-operator) · [Italiano](IT-CSharp-Keyword-operator) · [Español](ES-CSharp-Keyword-operator) · [繁體中文](ZH-TW-CSharp-Keyword-operator) · [日本語](JA-CSharp-Keyword-operator) · [한국어](KO-CSharp-Keyword-operator)

# C#: `operator`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Gibt das unterstützte Vorgangsverhalten für den benutzerdefinierten Typ an. Die Anzahl der Parameter und die Statik-/Instanzform hängen vom Operator ab.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var sum = new Count(2) + new Count(3);
System.Console.WriteLine(sum.Value);
readonly record struct Count(int Value)
{
    public static Count operator +(Count a, Count b) => new(a.Value + b.Value);
}
```

Ergebnis:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
public static Type operator +(Type left, Type right) => ...;
```

Zusammengesetzte Zuweisungsoperatoren als Instanzmitglieder und Instanz ++/-- werden zu C# 14 hinzugefügt. ==/!= und entsprechende Vergleiche erfordern ordnungsgemäße paarweise Deklarationen.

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
        Amount total = new Amount(2) + new Amount(3);
        Console.WriteLine(total.Value);
    }
}
public readonly record struct Amount(int Value) { public static Amount operator +(Amount left, Amount right) => new(left.Value + right.Value); }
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
        Counter value = new();
        value += 5; value++;
        Console.WriteLine(value.Value);
    }
}
public class Counter { public int Value { get; private set; } public void operator +=(int amount) { Value += amount; } public void operator ++() { Value++; } }
```

## Beispiel 3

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
        Flag value = new(true);
        if (value) Console.WriteLine("Enabled");
    }
}
public readonly record struct Flag(bool Enabled) { public static bool operator true(Flag value) => value.Enabled; public static bool operator false(Flag value) => !value.Enabled; }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/operator-overloading).
