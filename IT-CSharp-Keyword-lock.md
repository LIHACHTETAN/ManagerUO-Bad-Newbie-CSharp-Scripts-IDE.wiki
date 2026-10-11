[Українська](CSharp-Keyword-lock) · [Русский](RU-CSharp-Keyword-lock) · [English](EN-CSharp-Keyword-lock) · [Deutsch](DE-CSharp-Keyword-lock) · [Français](FR-CSharp-Keyword-lock) · [Italiano](IT-CSharp-Keyword-lock) · [Español](ES-CSharp-Keyword-lock) · [繁體中文](ZH-TW-CSharp-Keyword-lock) · [日本語](JA-CSharp-Keyword-lock) · [한국어](KO-CSharp-Keyword-lock)

# C#: `lock`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Esegue un blocco di mutua esclusione sull'oggetto specificato o su System.Threading.Lock. Non consente l'attesa in un blocco bloccato.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var gate = new object();
int count = 0;
lock (gate) { count++; }
System.Console.WriteLine(count);
```

Risultato:

```text
1
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
lock (gate) { ... }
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
        object gate = new(); int counter = 0;
        Parallel.For(0, 20, _ => { lock (gate) { counter++; } });
        Console.WriteLine(counter);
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
        System.Threading.Lock gate = new();
        List<int> values = [];
        Parallel.For(0, 10, i => { lock (gate) { values.Add(i); } });
        Console.WriteLine(values.Count);
    }
}
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/statements/lock).
