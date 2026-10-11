[Українська](CSharp-Keyword-event) · [Русский](RU-CSharp-Keyword-event) · [English](EN-CSharp-Keyword-event) · [Deutsch](DE-CSharp-Keyword-event) · [Français](FR-CSharp-Keyword-event) · [Italiano](IT-CSharp-Keyword-event) · [Español](ES-CSharp-Keyword-event) · [繁體中文](ZH-TW-CSharp-Keyword-event) · [日本語](JA-CSharp-Keyword-event) · [한국어](KO-CSharp-Keyword-event)

# C#: `event`

[Handbuch C#](DE-CSharp-Complete-Reference) · [Praktischer Leitfaden](DE-CSharp-Language-Manual)

Deklarieren Sie eine Nachricht, die externer Code mit += abonniert und mit -= abbestellt. Der Anruf gehört normalerweise zum Eigentümertyp.






<!-- SIMPLE-CSharp-START -->
### Einfaches Beispiel (Example.cs)

Speichern Sie dieses Beispiel separat als `Example.cs`. Führen Sie es unabhängig von den anderen Beispielen dieser Seite aus.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var source = new Source();
source.Changed += () => System.Console.WriteLine("Changed");
source.Raise();
class Source { public event System.Action? Changed; public void Raise() => Changed?.Invoke(); }
```

Ergebnis:

```text
Changed
```

<!-- SIMPLE-CSharp-END -->

## Syntax

```csharp
public event Action? Changed;
```

## Beispiel 1: Grundform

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

## Beispiel 2: eine weitere praktische Form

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

Offizielle Quelle: [Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/keywords/event).
