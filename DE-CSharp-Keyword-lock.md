[Українська](CSharp-Keyword-lock) · [Русский](RU-CSharp-Keyword-lock) · [English](EN-CSharp-Keyword-lock) · [Deutsch](DE-CSharp-Keyword-lock) · [Français](FR-CSharp-Keyword-lock) · [Italiano](IT-CSharp-Keyword-lock) · [Español](ES-CSharp-Keyword-lock) · [繁體中文](ZH-TW-CSharp-Keyword-lock) · [日本語](JA-CSharp-Keyword-lock) · [한국어](KO-CSharp-Keyword-lock)

# C#: `lock`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Führt einen gegenseitigen Ausschlussblock für das angegebene Objekt oder System.Threading.Lock aus. Erlaubt kein Warten in einem blockierten Block.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var gate = new object();
int count = 0;
lock (gate) { count++; }
System.Console.WriteLine(count);
```

Ergebnis:

```text
1
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
lock (gate) { ... }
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
        object gate = new(); int counter = 0;
        Parallel.For(0, 20, _ => { lock (gate) { counter++; } });
        Console.WriteLine(counter);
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
        System.Threading.Lock gate = new();
        List<int> values = [];
        Parallel.For(0, 10, i => { lock (gate) { values.Add(i); } });
        Console.WriteLine(values.Count);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock).
