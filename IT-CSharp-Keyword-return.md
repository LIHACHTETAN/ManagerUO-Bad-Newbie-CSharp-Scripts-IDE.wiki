[Українська](CSharp-Keyword-return) · [Русский](RU-CSharp-Keyword-return) · [English](EN-CSharp-Keyword-return) · [Deutsch](DE-CSharp-Keyword-return) · [Français](FR-CSharp-Keyword-return) · [Italiano](IT-CSharp-Keyword-return) · [Español](ES-CSharp-Keyword-return) · [繁體中文](ZH-TW-CSharp-Keyword-return) · [日本語](JA-CSharp-Keyword-return) · [한국어](KO-CSharp-Keyword-return)

# C#: `return`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Termina il metodo o la funzione corrente; restituisce il risultato per un metodo diverso da void.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
int Double(int value) { return value * 2; }
System.Console.WriteLine(Double(4));
```

Risultato:

```text
8
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
return; / return expression; / return ref variable;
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
        Console.WriteLine(Functions.Double(4));
    }
}
public static class Functions { public static int Double(int value) { return value * 2; } }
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
        Functions.Report("");
        Functions.Report("Ready");
    }
}
public static class Functions { public static void Report(string value) { if (value.Length == 0) return; Console.WriteLine(value); } }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-return-statement).
