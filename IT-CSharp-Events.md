[Українська](CSharp-Events) · [Русский](RU-CSharp-Events) · [English](EN-CSharp-Events) · [Deutsch](DE-CSharp-Events) · [Français](FR-CSharp-Events) · [Italiano](IT-CSharp-Events) · [Español](ES-CSharp-Events) · [繁體中文](ZH-TW-CSharp-Events) · [日本語](JA-CSharp-Events) · [한국어](KO-CSharp-Events)

# Eventi e gestori

[Manuale C#](IT-CSharp-Language-Manual) · [Esempi UO](IT-Runtime-API-Alphabetical-Index)

`event` consente ai gestori di essere firmati tramite `+=` e rimossi tramite `-=`. L'evento viene generato dal tipo che lo ha dichiarato. Un gestore esterno detiene l'abbonato, quindi l'abbonamento deve essere terminato quando non è più necessario.


[Eventi del client di gioco](IT-CSharp-Events#uo-client-events)






<!-- SIMPLE-CSharp-START -->
### Esempio semplice (Example.cs)

Salvare questo esempio separatamente come `Example.cs`. Eseguirlo indipendentemente dagli altri esempi di questa pagina.

`Example.cs`:

```csharp
// PROJECT-EXAMPLE
var source = new Source();
source.Changed += () => System.Console.WriteLine("Changed");
source.Raise();
class Source { public event System.Action? Changed; public void Raise() => Changed?.Invoke(); }
```

Risultato:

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

Questi esempi descrivono eventi delle rispettive classi C#. Gli eventi di gioco sono forniti separatamente dall'host API; i loro nomi, argomenti e cicli di vita devono corrispondere alla documentazione dell'evento specifico.

Documentazione ufficiale: [Eventi e gestori - Microsoft Learn](https://learn.microsoft.com/en-us/dotnet/csharp/programming-guide/events/).

<a name="uo-client-events"></a>
## Eventi del client di gioco

Usa `SubscribeEvent`. Il gestore riceve gli argomenti in un array nell’ordine indicato.

```csharp
IDisposable SubscribeEvent(string name, Action<object?[]> handler);
IDisposable SubscribeEvent(string name, Func<object?[], Task> handler);
```

<a name="uo-journalentry"></a>
### UO.JournalEntry

`string text, int serial, string name, int hue`. Nuova voce nel diario. serial contiene i 32 bit dell’identificativo del parlante e hue indica il colore del testo.

<a name="uo-hitpointschanged"></a>
### UO.HitPointsChanged

`int current, int previous`. I punti vita del personaggio corrente sono cambiati.

<a name="uo-manachanged"></a>
### UO.ManaChanged

`int current, int previous`. Il mana del personaggio corrente è cambiato.

<a name="uo-staminachanged"></a>
### UO.StaminaChanged

`int current, int previous`. La resistenza del personaggio corrente è cambiata.

<a name="uo-connectionchanged"></a>
### UO.ConnectionChanged

`int online`. Il personaggio è entrato o uscito dal mondo di gioco. 1 indica in gioco, 0 fuori dal gioco.

La sottoscrizione riceve i nuovi eventi. Lo stato iniziale e le vecchie voci non vengono riprodotti. Cambiare personaggio stabilisce nuovi valori iniziali. `using` termina la sottoscrizione alla fine del blocco.

### Esempio per i punti vita

```csharp
using var subscription = SubscribeEvent("UO.HitPointsChanged", args =>
{
    int current = (int)args[0]!;
    int previous = (int)args[1]!;
    UO.Print($"HP: {previous} -> {current}");
});
await WaitAsync(10_000);
```
