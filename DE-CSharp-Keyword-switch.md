[Українська](CSharp-Keyword-switch) · [Русский](RU-CSharp-Keyword-switch) · [English](EN-CSharp-Keyword-switch) · [Deutsch](DE-CSharp-Keyword-switch) · [Français](FR-CSharp-Keyword-switch) · [Italiano](IT-CSharp-Keyword-switch) · [Español](ES-CSharp-Keyword-switch) · [繁體中文](ZH-TW-CSharp-Keyword-switch) · [日本語](JA-CSharp-Keyword-switch) · [한국어](KO-CSharp-Keyword-switch)

# C#: `switch`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Wählt einen Zweig nach Wert oder Bild aus; Der Schalterausdruck gibt das Ergebnis zurück.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int state = 1;
switch (state)
{
    case 1: System.Console.WriteLine("Ready"); break;
    default: System.Console.WriteLine("Unknown"); break;
}
```

Ergebnis:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
switch (value) { case pattern: ...; break; default: ...; break; }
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
        int state = 2;
        switch (state) { case 0: Console.WriteLine("Idle"); break; case 1: case 2: Console.WriteLine("Active"); break; default: Console.WriteLine("Other"); break; }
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
        object value = 12;
        switch (value) { case int number when number > 10: Console.WriteLine(number); break; case string text: Console.WriteLine(text); break; default: Console.WriteLine("Unknown"); break; }
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression).
