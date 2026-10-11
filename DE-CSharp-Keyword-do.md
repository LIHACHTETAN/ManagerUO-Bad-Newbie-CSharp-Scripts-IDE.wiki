[Українська](CSharp-Keyword-do) · [Русский](RU-CSharp-Keyword-do) · [English](EN-CSharp-Keyword-do) · [Deutsch](DE-CSharp-Keyword-do) · [Français](FR-CSharp-Keyword-do) · [Italiano](IT-CSharp-Keyword-do) · [Español](ES-CSharp-Keyword-do) · [繁體中文](ZH-TW-CSharp-Keyword-do) · [日本語](JA-CSharp-Keyword-do) · [한국어](KO-CSharp-Keyword-do)

# C#: `do`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Führt den Schleifenkörper aus, bevor die Bedingung überprüft wird, also mindestens einmal.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int count = 5;
do { System.Console.WriteLine(count); } while (count < 0);
```

Ergebnis:

```text
5
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
do { ... } while (condition);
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
        int count = 0;
        do { Console.WriteLine(count++); } while (count < 3);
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
        int value = 20;
        do { value /= 2; Console.WriteLine(value); } while (value > 3);
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/iteration-statements#the-do-statement).
