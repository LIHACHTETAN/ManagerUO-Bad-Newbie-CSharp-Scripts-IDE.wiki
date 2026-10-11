[Українська](CSharp-Keyword-char) · [Русский](RU-CSharp-Keyword-char) · [English](EN-CSharp-Keyword-char) · [Deutsch](DE-CSharp-Keyword-char) · [Français](FR-CSharp-Keyword-char) · [Italiano](IT-CSharp-Keyword-char) · [Español](ES-CSharp-Keyword-char) · [繁體中文](ZH-TW-CSharp-Keyword-char) · [日本語](JA-CSharp-Keyword-char) · [한국어](KO-CSharp-Keyword-char)

# C#: `char`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Ein 16-Bit-Codeelement UTF-16. Das Symbol wird in einfache Anführungszeichen geschrieben; Ein Unicode-Zeichen kann aus mehreren Elementen bestehen.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
char letter = 'A';
System.Console.WriteLine((int)letter);
```

Ergebnis:

```text
65
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
char letter = 'A';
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
        char letter = 'A';
        Console.WriteLine(char.ToLowerInvariant(letter));
        Console.WriteLine((int)letter);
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
        char[] letters = ['a', '7', 'Я'];
        foreach (char letter in letters) Console.WriteLine($"{letter}: {char.IsLetter(letter)}");
    }
}
```

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/char).
