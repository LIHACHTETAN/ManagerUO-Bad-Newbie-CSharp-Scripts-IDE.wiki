[Українська](API-UO-GetARStatus) · [Русский](RU-API-UO-GetARStatus) · [English](EN-API-UO-GetARStatus) · [Deutsch](DE-API-UO-GetARStatus) · [Français](FR-API-UO-GetARStatus) · [Italiano](IT-API-UO-GetARStatus) · [Español](ES-API-UO-GetARStatus) · [繁體中文](ZH-TW-API-UO-GetARStatus) · [日本語](JA-API-UO-GetARStatus) · [한국어](KO-API-UO-GetARStatus)

# UO.GetARStatus

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetARStatus();
```

Liest das Flag für die automatische Wiederverbindung der aktuellen Managersitzung oder des globalen Clients.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int 1 – automatische Wiederverbindung ist aktiviert; 0 – deaktiviert.

## Verhalten

- SessionControl.AutoReconnect hat Vorrang. Wenn SessionControl fehlt, wird Settings.GlobalSettings.Reconnect verwendet. Dies ist eine Einstellung, nicht der Status der aktuellen Verbindung oder die Anzahl der Versuche.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Leseeinstellung – Direktskript

**Parameter und Ablauf:**

- Beim Lesen wird keine Verbindung hergestellt.

```csharp
var enabled = UO.GetARStatus();
UO.Print(Convert.ToString(enabled));
```

### 2. Zu Verbindung zuordnen – Skriptfunktion

**Parameter und Ablauf:**

- Die AR-Einstellung und die tatsächliche Verbindung sind zwei separate Werte.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var enabled = UO.GetARStatus();
    var online = UO.Connected();
    UO.Print(Convert.ToString(enabled) + " " + Convert.ToString(online));
    return null;
}
```

### 3. Manuelle Verbindung, wenn AR ausgeschaltet ist – Szenarioklasse

**Parameter und Ablauf:**

- Connect manuell zulässig, wenn die automatische Wiederverbindung deaktiviert ist.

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
        if (Truth(UO.GetARStatus() == 0) && !(Truth(UO.Connected())))
        {
            UO.Connect();
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
