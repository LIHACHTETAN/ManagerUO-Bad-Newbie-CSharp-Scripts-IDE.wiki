[Українська](CSharp-Keyword-not) · [Русский](RU-CSharp-Keyword-not) · [English](EN-CSharp-Keyword-not) · [Deutsch](DE-CSharp-Keyword-not) · [Français](FR-CSharp-Keyword-not) · [Italiano](IT-CSharp-Keyword-not) · [Español](ES-CSharp-Keyword-not) · [繁體中文](ZH-TW-CSharp-Keyword-not) · [日本語](JA-CSharp-Keyword-not) · [한국어](KO-CSharp-Keyword-not)

# C#: `not`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Nega la corrispondenza delle immagini. Ha una priorità più alta di and e or.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
string? name = null;
System.Console.WriteLine(name is not null);
```

Risultato:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
value is not pattern
```

## Esempio 1: forma base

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
        int value = 15;
        Console.WriteLine(value is > 10 and < 20);
        Console.WriteLine(value is 12 or 15);
        Console.WriteLine(value is not 0);
    }
}
```

## Esempio 2: un'altra forma pratica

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
        string? text = "ore";
        Console.WriteLine(text is not null and { Length: > 1 });
        Console.WriteLine(text is "ore" or "wood");
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/patterns#logical-patterns).
