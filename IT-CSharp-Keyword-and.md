[Українська](CSharp-Keyword-and) · [Русский](RU-CSharp-Keyword-and) · [English](EN-CSharp-Keyword-and) · [Deutsch](DE-CSharp-Keyword-and) · [Français](FR-CSharp-Keyword-and) · [Italiano](IT-CSharp-Keyword-and) · [Español](ES-CSharp-Keyword-and) · [繁體中文](ZH-TW-CSharp-Keyword-and) · [日本語](JA-CSharp-Keyword-and) · [한국어](KO-CSharp-Keyword-and)

# C#: `and`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Combina le immagini: entrambe devono corrispondere. Questo è un combinatore di pattern, non un operatore logico &&.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = 15;
System.Console.WriteLine(value is > 10 and < 20);
```

Risultato:

```text
True
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
value is pattern1 and pattern2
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
