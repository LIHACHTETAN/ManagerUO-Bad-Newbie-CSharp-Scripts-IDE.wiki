[Українська](API-UO-Disconnect) · [Русский](RU-API-UO-Disconnect) · [English](EN-API-UO-Disconnect) · [Deutsch](DE-API-UO-Disconnect) · [Français](FR-API-UO-Disconnect) · [Italiano](IT-API-UO-Disconnect) · [Español](ES-API-UO-Disconnect) · [繁體中文](ZH-TW-API-UO-Disconnect) · [日本語](JA-API-UO-Disconnect) · [한국어](KO-API-UO-Disconnect)

# UO.Disconnect

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.Disconnect();
```

Trennt den aktuellen oder installierten Client-Transport und bereitet Skripts für die erneute Verbindung vor.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

void – kein Rückgabewert.

## Verhalten

- Wenn die automatische Wiederverbindung deaktiviert ist, speichert BeginScriptControlledDisconnect den Anruf des Mitarbeiters für später UO.Connect. Die Managersitzung erhält RequestDisconnect.
- Der eigenständige Client ruft Socket.Disconnect und PrepareForReconnect auf. Wenn die globale Wiederverbindung aktiviert ist, wird der gespeicherte Szenenübergang explizit geplant. In LoginScene wird das Popup gelöscht und Main zurückgegeben.
- Die Rückgabe von void meldet nicht das Ergebnis der erneuten Verbindung. Der Verbindungsstatus wird separat ausgelesen; Die Einstellungen für die automatische Wiederverbindung können eine neue Anmeldung initiieren.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### Einfaches Beispiel

Führe diesen Code als eigene `.csx`-Datei aus. Die Argumente stehen direkt im Aufruf; ersetze Beispielnamen, Serials und Adressen durch eigene Werte.

Der Befehl steht in einer eigenen Anweisung. Die Meldung davor zeigt den Beginn des Aufrufs und bestätigt keine Serveraktion.

```csharp
UO.Print("Calling UO.Disconnect");
UO.Disconnect();
```

### 1. Sitzung trennen – direktes Skript

**Parameter und Ablauf:**

- Der Befehl bricht sowohl den aktiven als auch den installierten Transport ab.

```csharp
UO.Disconnect();
```

### 2. Explizite Wiederverbindung – Skriptfunktion

**Parameter und Ablauf:**

- Wenn AR deaktiviert ist, kann der anrufende Mitarbeiter Connect selbst erreichen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Disconnect();
    await Delay(1000);
    UO.Connect();
    return null;
}

Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
```

### 3. Nur verbundene Sitzung deaktivieren – Skriptklasse

**Parameter und Ablauf:**

- Die Bedingung verwendet ein lokales Flag für die aktuelle Sitzung.

```csharp
return  new ScriptScenario(UO, WaitAsync, Args, Cancellation, Checkpoint).RunScenario();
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

     public object? RunScenario()
    {
        if (Truth(UO.Connected()))
        {
            UO.Disconnect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

<!-- SOURCE-HELPER-DOCUMENTATION -->
## Implementierung des Befehls

C# unterscheidet Groß- und Kleinschreibung. Verwenden Sie den genauen UO-Namen. Numerische Flags mit 0 vergleichen; bool nur bei Rückgabetyp bool verwenden.

### `UO.Disconnect()` — `UO.Disconnect()`

**Parameter:** Keine Parameter.

**Ergebnis:** `void` / `Unit`.

**Beim Aufruf:**
- [`InjectionScript.Runtime.InjectionApiUO.ExecuteClientApiCompatibility`](DE-Runtime-Helpers-A#helper-aa5e997230af991e).
- [`ClassicUO.Game.Managers.ClassicUOInjectionApiBridge.DisconnectClient`](DE-Runtime-Helpers-2#helper-2a4afc6277ef0107): `bridge.DisconnectClient()`.

Interner Implementierungscode; kein eigenständiges Skript.

```csharp INTERNALIMPLEMENTATION
case "disconnect": bridge.DisconnectClient(); return InjectionValue.Unit;
```

<!-- END-SOURCE-HELPER-DOCUMENTATION -->
