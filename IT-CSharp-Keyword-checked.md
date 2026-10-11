[Українська](CSharp-Keyword-checked) · [Русский](RU-CSharp-Keyword-checked) · [English](EN-CSharp-Keyword-checked) · [Deutsch](DE-CSharp-Keyword-checked) · [Français](FR-CSharp-Keyword-checked) · [Italiano](IT-CSharp-Keyword-checked) · [Español](ES-CSharp-Keyword-checked) · [繁體中文](ZH-TW-CSharp-Keyword-checked) · [日本語](JA-CSharp-Keyword-checked) · [한국어](KO-CSharp-Keyword-checked)

# C#: `checked`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Abilita il controllo dell'overflow per l'aritmetica degli interi e le conversioni corrispondenti nel suo contesto lessicale.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int value = int.MaxValue;
try { System.Console.WriteLine(checked(value + 1)); }
catch (System.OverflowException) { System.Console.WriteLine("Overflow"); }
```

Risultato:

```text
Overflow
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
checked(expression) / checked { ... }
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
        int maximum = int.MaxValue;
        try { Console.WriteLine(checked(maximum + 1)); } catch (OverflowException) { Console.WriteLine("Overflow"); }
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
        int maximum = int.MaxValue;
        int wrapped = unchecked(maximum + 1);
        Console.WriteLine(wrapped);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/checked-and-unchecked).
