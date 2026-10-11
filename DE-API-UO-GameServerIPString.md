[Українська](API-UO-GameServerIPString) · [Русский](RU-API-UO-GameServerIPString) · [English](EN-API-UO-GameServerIPString) · [Deutsch](DE-API-UO-GameServerIPString) · [Français](FR-API-UO-GameServerIPString) · [Italiano](IT-API-UO-GameServerIPString) · [Español](ES-API-UO-GameServerIPString) · [繁體中文](ZH-TW-API-UO-GameServerIPString) · [日本語](JA-API-UO-GameServerIPString) · [한국어](KO-API-UO-GameServerIPString)

# UO.GameServerIPString

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GameServerIPString();
```

Liest die konfigurierte Serveradresse aus den globalen Einstellungen des Clients.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

string – Settings.GlobalSettings.IP oder eine leere Zeichenfolge, wenn kein Wert vorhanden ist.

## Verhalten

- GameServerAddress in der aktuellen Bridge liest die globale Einstellung IP. Hierbei handelt es sich weder um eine DNS/Netzwerk-Anfrage, noch wird die Adresse des tatsächlichen Peers überprüft. Eine Managersitzung kann über eigene Verbindungsparameter verfügen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Adresse lesen - direktes Skript

**Parameter und Ablauf:**

- Die aktuelle globale Einstellung IP wird zurückgegeben.

```csharp
var address = UO.GameServerIPString();
UO.Print(address);
```

### 2. Auf leere Adresse prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Ein leerer Wert weist auf keine Konfiguration und keinen gemessenen Netzwerkfehler hin.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var address = UO.GameServerIPString();
    if (Truth(Len(address) == 0))
    {
        UO.Print("no configured address");
    }

    return null;
}

int Len(object? value) => Convert.ToString(value)?.Length ?? 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Snapshot speichern – Skriptklasse

**Parameter und Ablauf:**

- Die Variable speichert die beim ersten Aufruf erhaltene Zeichenfolge.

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
        var address = UO.GameServerIPString();
        await Delay(100);
        UO.Print(address);
        return null;
    }

    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
}
```
