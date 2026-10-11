[Українська](CSharp-Keyword-add) · [Русский](RU-CSharp-Keyword-add) · [English](EN-CSharp-Keyword-add) · [Deutsch](DE-CSharp-Keyword-add) · [Français](FR-CSharp-Keyword-add) · [Italiano](IT-CSharp-Keyword-add) · [Español](ES-CSharp-Keyword-add) · [繁體中文](ZH-TW-CSharp-Keyword-add) · [日本語](JA-CSharp-Keyword-add) · [한국어](KO-CSharp-Keyword-add)

# C#: `add`

[Manuale C#](IT-CSharp-Complete-Reference) · [Guida pratica](IT-CSharp-Language-Manual)

Il gestore eventi che gestisce la sottoscrizione; il valore contiene il nuovo delegato del gestore.

## Sintassi

```csharp
event Action Changed { add { ... value ... } remove { ... } }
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
        Notifier source = new();
        Action handler = () => Console.WriteLine("Changed");
        source.Changed += handler; source.Publish(); source.Changed -= handler; source.Publish();
    }
}
public class Notifier { private Action? handlers; public event Action Changed { add { handlers += value; } remove { handlers -= value; } } public void Publish() { handlers?.Invoke(); } }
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
        Signal signal = new();
        Action handler = () => Console.WriteLine("Signal");
        signal.Fired += handler; signal.Fire(); signal.Fired -= handler;
    }
}
public class Signal { private readonly List<Action> handlers = []; public event Action Fired { add { handlers.Add(value); } remove { handlers.Remove(value); } } public void Fire() { foreach (Action handler in handlers.ToArray()) handler(); } }
```

Fonte ufficiale: [Microsoft Impara](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/add).
