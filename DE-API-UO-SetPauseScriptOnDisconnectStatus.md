[Українська](API-UO-SetPauseScriptOnDisconnectStatus) · [Русский](RU-API-UO-SetPauseScriptOnDisconnectStatus) · [English](EN-API-UO-SetPauseScriptOnDisconnectStatus) · [Deutsch](DE-API-UO-SetPauseScriptOnDisconnectStatus) · [Français](FR-API-UO-SetPauseScriptOnDisconnectStatus) · [Italiano](IT-API-UO-SetPauseScriptOnDisconnectStatus) · [Español](ES-API-UO-SetPauseScriptOnDisconnectStatus) · [繁體中文](ZH-TW-API-UO-SetPauseScriptOnDisconnectStatus) · [日本語](JA-API-UO-SetPauseScriptOnDisconnectStatus) · [한국어](KO-API-UO-SetPauseScriptOnDisconnectStatus)

# UO.SetPauseScriptOnDisconnectStatus

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetPauseScriptOnDisconnectStatus(object? arg0);
```

Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.

## Parameter

- `Value` - 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- SetPauseScriptOnDisconnectStatus setzt _manager.PauseScriptsOnDisconnect = aktiviert != 0. Bereits laufende Skripte erhalten hier nicht den Befehl PauseResumeScript.
- Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert die Regel für Skripte, anzuhalten, wenn die Verbindung unterbrochen wird.

```csharp
UO.SetPauseScriptOnDisconnectStatus(1);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- SetPauseScriptOnDisconnectStatus setzt _manager.PauseScriptsOnDisconnect = aktiviert != 0. Bereits laufende Skripte erhalten hier nicht den Befehl PauseResumeScript.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetPauseScriptOnDisconnectStatus(0);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Ändert die Client-Einstellung. Der Wert ist nicht das Ergebnis eines Verbindungstests und bestätigt nicht die Verarbeitung durch den Server.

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
        ApplyMode(1);
        return null;
    }

    void ApplyMode(dynamic mode)
    {
        UO.SetPauseScriptOnDisconnectStatus(mode);
    }
}
```
