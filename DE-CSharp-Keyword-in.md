[Українська](CSharp-Keyword-in) · [Русский](RU-CSharp-Keyword-in) · [English](EN-CSharp-Keyword-in) · [Deutsch](DE-CSharp-Keyword-in) · [Français](FR-CSharp-Keyword-in) · [Italiano](IT-CSharp-Keyword-in) · [Español](ES-CSharp-Keyword-in) · [繁體中文](ZH-TW-CSharp-Keyword-in) · [日本語](JA-CSharp-Keyword-in) · [한국어](KO-CSharp-Keyword-in)

# C#: `in`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Im Parameter wird ein schreibgeschützter Link übergeben; legt Kontravarianz in der generischen Deklaration fest; in foreach und LINQ trennt das Element von der Sequenz.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(in int value) => value * 2;
int count = 3;
System.Console.WriteLine(Double(in count));
```

Ergebnis:

```text
6
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
Method(in value) / interface IConsumer<in T> / foreach (var x in items)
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
        Point value = new(2, 3);
        Console.WriteLine(Geometry.Sum(in value));
    }
}
public readonly record struct Point(int X, int Y);
public static class Geometry { public static int Sum(in Point value) => value.X + value.Y; }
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
        IConsumer<object> broad = new Writer();
        IConsumer<string> narrow = broad;
        narrow.Accept("ore");
    }
}
public interface IConsumer<in T> { void Accept(T value); }
public class Writer : IConsumer<object> { public void Accept(object value) { Console.WriteLine(value); } }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/in).
