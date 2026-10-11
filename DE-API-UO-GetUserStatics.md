[Українська](API-UO-GetUserStatics) · [Русский](RU-API-UO-GetUserStatics) · [English](EN-API-UO-GetUserStatics) · [Deutsch](DE-API-UO-GetUserStatics) · [Français](FR-API-UO-GetUserStatics) · [Italiano](IT-API-UO-GetUserStatics) · [Español](ES-API-UO-GetUserStatics) · [繁體中文](ZH-TW-API-UO-GetUserStatics) · [日本語](JA-API-UO-GetUserStatics) · [한국어](KO-API-UO-GetUserStatics)

# UO.GetUserStatics

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetUserStatics();
```

Liest den Status.UserStatics.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

Array von Strings [id, serializedText], sortiert nach ID. Jede ID ist int, serializedText - string; Ein leeres Wörterbuch ergibt ein leeres Array.

## Verhalten

- Liest den Status.UserStatics. Die geometrische Notation wird als „graphic|x|y|z|hue|map“ gespeichert; Ältere Texteinträge AddUserStatic können ein anderes Format haben. Dabei handelt es sich um lokale Benutzereinträge, nicht nur um statische Karten.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest den Status.UserStatics.

```csharp
var records = UO.GetUserStatics();
UO.Print(UO.GetArrayLength(records));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Liest den Status.UserStatics. Die geometrische Notation wird als „graphic|x|y|z|hue|map“ gespeichert; Ältere Texteinträge AddUserStatic können ein anderes Format haben. Dabei handelt es sich um lokale Benutzereinträge, nicht nur um statische Karten.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var records = UO.GetUserStatics();
    if (Truth(UO.GetArrayLength(records) > 0))
    {
        UO.Print(records[0][0]);
        UO.Print(records[0][1]);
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
        var before = UO.GetUserStatics();
        UO.Wait(500);
        var after = UO.GetUserStatics();
        UO.Print(before);
        UO.Print(after);
        return null;
    }
}
```
