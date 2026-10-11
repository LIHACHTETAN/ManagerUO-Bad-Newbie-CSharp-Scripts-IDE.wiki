[Українська](CSharp-Keyword-volatile) · [Русский](RU-CSharp-Keyword-volatile) · [English](EN-CSharp-Keyword-volatile) · [Deutsch](DE-CSharp-Keyword-volatile) · [Français](FR-CSharp-Keyword-volatile) · [Italiano](IT-CSharp-Keyword-volatile) · [Español](ES-CSharp-Keyword-volatile) · [繁體中文](ZH-TW-CSharp-Keyword-volatile) · [日本語](JA-CSharp-Keyword-volatile) · [한국어](KO-CSharp-Keyword-volatile)

# C#: `volatile`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Defines the read and write visibility rules of a field between threads. Does not make a compound operation like counter++ atomic.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
System.Console.WriteLine(new State().Stopped);
class State { public volatile bool Stopped = false; }
```

Result:

```text
False
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
private volatile bool stopping;
```

## Example 1: simple form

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

## Example 2: another practical form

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

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/volatile).
