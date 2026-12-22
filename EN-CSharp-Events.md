[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# Events and Handlers

[Manual C#](EN-CSharp-Language-Manual) · [Examples UO](EN-Runtime-API-Alphabetical-Index)

`event` allows handlers to be signed via `+=` and removed via `-=`. The event is raised by the type that declared it. An externally owned handler holds the subscriber, so the subscription must be terminated when it is no longer needed.


[Game client events](EN-CSharp-Events#uo-client-events)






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

```csharp
sealed class Progress
{
    public event Action<int>? Changed;
    public void Report(int value) => Changed?.Invoke(value);
}

var progress = new Progress();
Action<int> handler = value => UO.Print($"Progress={value}");
progress.Changed += handler;
progress.Report(1);
progress.Changed -= handler;
```

```csharp
sealed class Signal
{
    public event EventHandler? Ready;
    public void Raise() => Ready?.Invoke(this, EventArgs.Empty);
}

var signal = new Signal();
signal.Ready += (_, _) => UO.Print("Ready");
signal.Raise();
```

These examples describe events of their own C#-classes. Game events are provided separately by API host; their names, arguments, and lifecycles must match the specific event documentation.

Official documentation: [Events and Handlers - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/).

<a name="uo-client-events"></a>
## Game client events

Subscribe with `SubscribeEvent`. The handler receives an array of arguments in the order shown.

```csharp
IDisposable SubscribeEvent(string name, Action<object?[]> handler);
IDisposable SubscribeEvent(string name, Func<object?[], Task> handler);
```

<a name="uo-journalentry"></a>
### UO.JournalEntry

`string text, int serial, string name, int hue`. A new game journal entry. serial carries the 32 bits of the speaker serial and hue is the text color.

<a name="uo-hitpointschanged"></a>
### UO.HitPointsChanged

`int current, int previous`. The current character’s hit points changed.

<a name="uo-manachanged"></a>
### UO.ManaChanged

`int current, int previous`. The current character’s mana changed.

<a name="uo-staminachanged"></a>
### UO.StaminaChanged

`int current, int previous`. The current character’s stamina changed.

<a name="uo-connectionchanged"></a>
### UO.ConnectionChanged

`int online`. The character entered or left the game world. 1 means in game and 0 means out of game.

Subscriptions receive new events. The initial state and earlier journal entries are never replayed. A character switch establishes a fresh baseline for stats. `using` disposes the subscription when the scope ends.

### Hit points subscription example

```csharp
using var subscription = SubscribeEvent("UO.HitPointsChanged", args =>
{
    int current = (int)args[0]!;
    int previous = (int)args[1]!;
    UO.Print($"HP: {previous} -> {current}");
});
await WaitAsync(10_000);
```
