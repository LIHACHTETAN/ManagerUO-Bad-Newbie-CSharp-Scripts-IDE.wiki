[Українська](CSharp-Keyword-as) · [Русский](RU-CSharp-Keyword-as) · [English](EN-CSharp-Keyword-as) · [Deutsch](DE-CSharp-Keyword-as) · [Français](FR-CSharp-Keyword-as) · [Italiano](IT-CSharp-Keyword-as) · [Español](ES-CSharp-Keyword-as) · [繁體中文](ZH-TW-CSharp-Keyword-as) · [日本語](JA-CSharp-Keyword-as) · [한국어](KO-CSharp-Keyword-as)

# C#: `as`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Versucht, eine Referenz oder einen Nullable-Wert zu konvertieren; gibt null zurück, wenn die Konvertierung nicht passt.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
object value = "ore";
string? text = value as string;
System.Console.WriteLine(text ?? "Missing");
```

Ergebnis:

```text
ore
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
value as Type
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
        object value = "ore";
        string? text = value as string;
        Console.WriteLine(text ?? "Missing");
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
        int? number = value as int?;
        Console.WriteLine(number.GetValueOrDefault());
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/type-testing-and-cast#the-as-operator).
