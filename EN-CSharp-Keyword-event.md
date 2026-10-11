[Українська](CSharp-Keyword-event) · [Русский](RU-CSharp-Keyword-event) · [English](EN-CSharp-Keyword-event) · [Deutsch](DE-CSharp-Keyword-event) · [Français](FR-CSharp-Keyword-event) · [Italiano](IT-CSharp-Keyword-event) · [Español](ES-CSharp-Keyword-event) · [繁體中文](ZH-TW-CSharp-Keyword-event) · [日本語](JA-CSharp-Keyword-event) · [한국어](KO-CSharp-Keyword-event)

# C#: `event`

[Handbook C#](EN-CSharp-Complete-Reference) · [Practical Guide](EN-CSharp-Language-Manual)

Declare a message that external code subscribes to with += and unsubscribes with -=. The call usually belongs to the owner type.






<!-- SIMPLE-CSharp-START -->
### Simple example (Example.cs)

Save this example separately as `Example.cs`. Run it independently of the other examples on this page.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var source = new Source();
source.Changed += () => System.Console.WriteLine("Changed");
source.Raise();
class Source { public event System.Action? Changed; public void Raise() => Changed?.Invoke(); }
```

Result:

```text
Changed
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
public event Action? Changed;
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
        Notifier source = new();
        Action<string> handler = text => Console.WriteLine(text);
        source.Message += handler; source.Publish("Ready");
        source.Message -= handler;
    }
}
public class Notifier { public event Action<string>? Message; public void Publish(string text) { Message?.Invoke(text); } }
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
        Notifier source = new();
        Action handler = () => Console.WriteLine("Changed");
        source.Changed += handler; source.Publish(); source.Changed -= handler; source.Publish();
    }
}
public class Notifier { private Action? handlers; public event Action Changed { add { handlers += value; } remove { handlers -= value; } } public void Publish() { handlers?.Invoke(); } }
```

Official source: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event).
