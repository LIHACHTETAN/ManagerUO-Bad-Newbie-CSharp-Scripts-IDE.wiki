[Українська](CSharp-Keyword-switch) · [Русский](RU-CSharp-Keyword-switch) · [English](EN-CSharp-Keyword-switch) · [Deutsch](DE-CSharp-Keyword-switch) · [Français](FR-CSharp-Keyword-switch) · [Italiano](IT-CSharp-Keyword-switch) · [Español](ES-CSharp-Keyword-switch) · [繁體中文](ZH-TW-CSharp-Keyword-switch) · [日本語](JA-CSharp-Keyword-switch) · [한국어](KO-CSharp-Keyword-switch)

# C#: `switch`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Seleziona un ramo per valore o immagine; switch espressione restituisce il risultato.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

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

Risultato:

```text
Ready
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
switch (value) { case pattern: ...; break; default: ...; break; }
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
        int state = 2;
        switch (state) { case 0: Console.WriteLine("Idle"); break; case 1: case 2: Console.WriteLine("Active"); break; default: Console.WriteLine("Other"); break; }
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
        object value = 12;
        switch (value) { case int number when number > 10: Console.WriteLine(number); break; case string text: Console.WriteLine(text); break; default: Console.WriteLine("Unknown"); break; }
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/operators/switch-expression).
