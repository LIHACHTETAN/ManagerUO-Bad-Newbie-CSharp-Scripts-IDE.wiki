[Українська](API-UO-UserStaticExists) · [Русский](RU-API-UO-UserStaticExists) · [English](EN-API-UO-UserStaticExists) · [Deutsch](DE-API-UO-UserStaticExists) · [Français](FR-API-UO-UserStaticExists) · [Italiano](IT-API-UO-UserStaticExists) · [Español](ES-API-UO-UserStaticExists) · [繁體中文](ZH-TW-API-UO-UserStaticExists) · [日本語](JA-API-UO-UserStaticExists) · [한국어](KO-API-UO-UserStaticExists)

# UO.UserStaticExists

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.UserStaticExists(object? arg0);
```

Überprüft das Vorhandensein von ID in statischen Benutzerdatensätzen.

## Parameter

- `id` — int ID AddUserStatic; nicht graphic/type und nicht serial.

## Rückgabewert

Numerisches Flag int: 1 – der Schlüssel ist im Zustand. UserStatics, 0 – fehlt.

## Verhalten

- Im Laufzeitwörterbuch wird nur ContainsKey überprüft. Die Sichtbarkeit eines Objekts auf der Karte, die erfolgreiche Erstellung eines Brückenobjekts und die Serverwelt werden nicht überprüft.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Überprüft das Vorhandensein von ID in statischen Benutzerdatensätzen.

```csharp
UO.Print(UO.UserStaticExists(1));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Im Laufzeitwörterbuch wird nur ContainsKey überprüft. Die Sichtbarkeit eines Objekts auf der Karte, die erfolgreiche Erstellung eines Brückenobjekts und die Serverwelt werden nicht überprüft.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    if (Truth(UO.UserStaticExists(1)))
    {
        UO.Print(UO.GetUserStatic(1));
    }

    return null;
}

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
        var records = UO.GetUserStatics();
        if (Truth(UO.GetArrayLength(records) > 0))
        {
            UO.Print(UO.UserStaticExists(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
