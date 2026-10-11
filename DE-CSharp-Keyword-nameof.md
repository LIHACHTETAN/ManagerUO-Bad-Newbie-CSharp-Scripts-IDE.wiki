[Українська](CSharp-Keyword-nameof) · [Русский](RU-CSharp-Keyword-nameof) · [English](EN-CSharp-Keyword-nameof) · [Deutsch](DE-CSharp-Keyword-nameof) · [Français](FR-CSharp-Keyword-nameof) · [Italiano](IT-CSharp-Keyword-nameof) · [Español](ES-CSharp-Keyword-nameof) · [繁體中文](ZH-TW-CSharp-Keyword-nameof) · [日本語](JA-CSharp-Keyword-nameof) · [한국어](KO-CSharp-Keyword-nameof)

# C#: `nameof`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Erstellt zur Kompilierungszeit eine Zeichenfolge mit dem Namen des Symbols. nützlich für die Berichterstattung und Überprüfung von Argumenten.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 3;
System.Console.WriteLine(nameof(count));
```

Ergebnis:

```text
count
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
nameof(symbol)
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
        int amount = 3;
        Console.WriteLine($"{nameof(amount)}={amount}");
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
        Console.WriteLine(nameof(Profile.Name));
    }
}
public class Profile { public string Name { get; set; } = ""; }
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
        Console.WriteLine(nameof(List<>));
        Console.WriteLine(nameof(Dictionary<,>));
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/nameof).
