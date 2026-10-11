[Українська](API-UO-GlobalChatActiveChannel) · [Русский](RU-API-UO-GlobalChatActiveChannel) · [English](EN-API-UO-GlobalChatActiveChannel) · [Deutsch](DE-API-UO-GlobalChatActiveChannel) · [Français](FR-API-UO-GlobalChatActiveChannel) · [Italiano](IT-API-UO-GlobalChatActiveChannel) · [Español](ES-API-UO-GlobalChatActiveChannel) · [繁體中文](ZH-TW-API-UO-GlobalChatActiveChannel) · [日本語](JA-API-UO-GlobalChatActiveChannel) · [한국어](KO-API-UO-GlobalChatActiveChannel)

# UO.GlobalChatActiveChannel

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GlobalChatActiveChannel();
```

Liest ChatManager.CurrentChannelName.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

string - CurrentChannelName oder eine leere Zeile, wenn der Kanal nicht ausgewählt ist.

## Verhalten

- Liest ChatManager.CurrentChannelName. Leere Zeile – kein Name, kein Fehlercode; der Kanal selbst ist nicht eingetragen.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest ChatManager.CurrentChannelName.

```csharp
UO.Print(UO.GlobalChatActiveChannel());
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Liest ChatManager.CurrentChannelName. Leere Zeile – kein Name, kein Fehlercode; der Kanal selbst ist nicht eingetragen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var channel = UO.GlobalChatActiveChannel();
    if (Truth(Len(channel) > 0))
    {
        UO.Print(channel);
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.

```csharp
return await new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenarioAsync();
class ScriptScenario
{
    private readonly global::ClassicUO.CSharp.CSharpGameApi UO;
    private readonly Func<int, Task> WaitAsync;
    private readonly string[] Args;
    private readonly CancellationToken Cancellation;
    private readonly Action Checkpoint;
    public ScriptScenario(global::ClassicUO.CSharp.CSharpGameApi api, Func<int, Task> wait, string[] args, CancellationToken cancellation, Action checkpoint)
    {
        UO = api;
        WaitAsync = wait;
        Args = args;
        Cancellation = cancellation;
        Checkpoint = checkpoint;
    }

    async public Task<object?> RunScenarioAsync()
    {
        var before = UO.GlobalChatActiveChannel();
        UO.Wait(500);
        var after = UO.GlobalChatActiveChannel();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
