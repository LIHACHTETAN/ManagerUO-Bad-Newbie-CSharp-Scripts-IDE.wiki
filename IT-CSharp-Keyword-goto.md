[Українська](CSharp-Keyword-goto) · [Русский](RU-CSharp-Keyword-goto) · [English](EN-CSharp-Keyword-goto) · [Deutsch](DE-CSharp-Keyword-goto) · [Français](FR-CSharp-Keyword-goto) · [Italiano](IT-CSharp-Keyword-goto) · [Español](ES-CSharp-Keyword-goto) · [繁體中文](ZH-TW-CSharp-Keyword-goto) · [日本語](JA-CSharp-Keyword-goto) · [한국어](KO-CSharp-Keyword-goto)

# C#: `goto`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Passa all'etichetta, al caso o al valore predefinito nell'area disponibile. Usare con attenzione: le transizioni arbitrarie rendono difficile la lettura.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
goto finished;
finished:
System.Console.WriteLine("Done");
```

Risultato:

```text
Done
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
goto label; / goto case value; / goto default;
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
        int attempt = 0;
        retry:
        attempt++;
        Console.WriteLine(attempt);
        if (attempt < 3) goto retry;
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
        int state = 1;
        switch (state) { case 1: Console.WriteLine("Prepare"); goto case 2; case 2: Console.WriteLine("Execute"); break; default: Console.WriteLine("Stop"); break; }
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/jump-statements#the-goto-statement).
