[Українська](CSharp-Operator-Lambda) · [Русский](RU-CSharp-Operator-Lambda) · [English](EN-CSharp-Operator-Lambda) · [Deutsch](DE-CSharp-Operator-Lambda) · [Français](FR-CSharp-Operator-Lambda) · [Italiano](IT-CSharp-Operator-Lambda) · [Español](ES-CSharp-Operator-Lambda) · [繁體中文](ZH-TW-CSharp-Operator-Lambda) · [日本語](JA-CSharp-Operator-Lambda) · [한국어](KO-CSharp-Operator-Lambda)

# Lambda-Ausdrücke und Körperausdrücke

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Deklariert eine anonyme Funktion oder einen prägnanten Member mit Ausdruckskörper. Die Parameter und der Ergebnistyp werden nach Möglichkeit aus dem Kontext abgeleitet.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Func<int, int> twice = value => value * 2;
System.Console.WriteLine(twice(4));
```

Ergebnis:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value => expression / (left, right) => { ... }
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
        Func<int, int> square = value => value * value;
        Console.WriteLine(square(4));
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
        int offset = 3;
        Func<int, int> adjusted = value => { int result = value + offset; return result; };
        Console.WriteLine(adjusted(5));
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/lambda-expressions).
