[Українська](CSharp-Keyword-volatile) · [Русский](RU-CSharp-Keyword-volatile) · [English](EN-CSharp-Keyword-volatile) · [Deutsch](DE-CSharp-Keyword-volatile) · [Français](FR-CSharp-Keyword-volatile) · [Italiano](IT-CSharp-Keyword-volatile) · [Español](ES-CSharp-Keyword-volatile) · [繁體中文](ZH-TW-CSharp-Keyword-volatile) · [日本語](JA-CSharp-Keyword-volatile) · [한국어](KO-CSharp-Keyword-volatile)

# C#: `volatile`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Definisce le regole di visibilità in lettura e scrittura di un campo tra thread. Non esegue un'operazione composta come counter++ atomic.






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new State().Stopped);
class State { public volatile bool Stopped = false; }
```

Risultato:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## Sintassi

```csharp
private volatile bool stopping;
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
        Worker worker = new();
        await Task.Run(() => worker.Stopping = true);
        Console.WriteLine(worker.Stopping);
    }
}
public sealed class Worker { public volatile bool Stopping; }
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
        State state = new();
        state.Publish();
        Console.WriteLine(state.IsReady);
    }
}
public sealed class State { private volatile bool ready; public bool IsReady => ready; public void Publish() { ready = true; } }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/volatile).
