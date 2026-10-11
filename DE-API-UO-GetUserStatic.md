[Українська](API-UO-GetUserStatic) · [Русский](RU-API-UO-GetUserStatic) · [English](EN-API-UO-GetUserStatic) · [Deutsch](DE-API-UO-GetUserStatic) · [Français](FR-API-UO-GetUserStatic) · [Italiano](IT-API-UO-GetUserStatic) · [Español](ES-API-UO-GetUserStatic) · [繁體中文](ZH-TW-API-UO-GetUserStatic) · [日本語](JA-API-UO-GetUserStatic) · [한국어](KO-API-UO-GetUserStatic)

# UO.GetUserStatic

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetUserStatic(object? arg0);
```

Liest einen gespeicherten statischen Benutzerdatensatz.

## Parameter

- `id` - int ID, erhalten durch AddUserStatic; nicht das graphic/type und nicht das serial der Welt.

## Rückgabewert

string – gespeicherter serialisierter Datensatz; unbekannt ID ergibt eine leere Zeichenfolge.

## Verhalten

- state.UserStatics.TryGetValue gibt die Zeichenfolge zurück, ohne sie zu analysieren. Geometrische Notation - „graphic|x|y|z|hue|map“; Bei alten Texteinträgen kann es sich um einen anderen Text handeln.
- Liest den aktuellen lokalen Status. Es gibt kein Paket, Ziel oder automatische Aktualisierung; Einzelne Lesevorgänge können unterschiedliche Zustände aufweisen.
- In einem regulären Client-Host werden diese Statusdaten vom GetPersistentState-Manager übernommen und gelten für Skripte/Chat/Makros derselben Welt/dieselben Profils und gehören nicht zu einem einzigen Skript. Ein anderer Prozess oder ein scheinbar separater InjectionRuntimeState hat einen anderen Zustand. Das Laden/Löschen eines Profils kann es ersetzen; Die gespeicherten serial werden weiterhin mit der geladenen Welt verglichen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest einen gespeicherten statischen Benutzerdatensatz.

```csharp
UO.Print(UO.GetUserStatic(1));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- state.UserStatics.TryGetValue gibt die Zeichenfolge zurück, ohne sie zu analysieren. Geometrische Notation - „graphic|x|y|z|hue|map“; Bei alten Texteinträgen kann es sich um einen anderen Text handeln.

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
            UO.Print(UO.GetUserStatic(records[0][0]));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
