[Українська](CSharp-Keyword-implicit) · [Русский](RU-CSharp-Keyword-implicit) · [English](EN-CSharp-Keyword-implicit) · [Deutsch](DE-CSharp-Keyword-implicit) · [Français](FR-CSharp-Keyword-implicit) · [Italiano](IT-CSharp-Keyword-implicit) · [Español](ES-CSharp-Keyword-implicit) · [繁體中文](ZH-TW-CSharp-Keyword-implicit) · [日本語](JA-CSharp-Keyword-implicit) · [한국어](KO-CSharp-Keyword-implicit)

# C#: `implicit`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Deklarieren Sie eine benutzerdefinierte Konvertierung, die der Compiler ohne explizite Umwandlung anwenden kann.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
Count count = 7;
System.Console.WriteLine(count.Value);
readonly record struct Count(int Value)
{
    public static implicit operator Count(int value) => new(value);
}
```

Ergebnis:

```text
7
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
public static implicit operator Target(Source value) => ...;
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
        Distance distance = 12;
        Console.WriteLine((int)distance);
    }
}
public readonly record struct Distance(int Value) { public static implicit operator Distance(int value) => new(value); public static explicit operator int(Distance value) => value.Value; }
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
        Label label = "ore";
        Console.WriteLine((string)label);
    }
}
public readonly record struct Label(string Text) { public static implicit operator Label(string text) => new(text); public static explicit operator string(Label label) => label.Text; }
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/user-defined-conversion-operators).
