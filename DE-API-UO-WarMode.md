[Українська](API-UO-WarMode) · [Русский](RU-API-UO-WarMode) · [English](EN-API-UO-WarMode) · [Deutsch](DE-API-UO-WarMode) · [Français](FR-API-UO-WarMode) · [Italiano](IT-API-UO-WarMode) · [Español](ES-API-UO-WarMode) · [繁體中文](ZH-TW-API-UO-WarMode) · [日本語](JA-API-UO-WarMode) · [한국어](KO-API-UO-WarMode)

# UO.WarMode

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.WarMode();
void UO.WarMode(object? arg0);
```

Liest oder fragt den Kampfmodus des Charakters ab.

## Parameter

- `mode` – Optionaler int: 0 deaktiviert, jeder Wert ungleich Null aktiviert. Das Formular ohne Argumente liest nur.

## Rückgabewert

Keine Argumente Numerisches Flag int: 1 – aktueller Spieler im Kampfmodus, 0 – friedlicher Modus/kein Spieler. Im Modus - null gibt es kein Ergebnis.

## Verhalten

- WarMode() liest Player.InWarMode lokal. WarMode(Modus) ruft GameActions.ToggleWarMode mit dem ausgewählten Modus auf; Ohne Player wird die Anfrage nicht ausgeführt.
- Weisen Sie das Ergebnis eines Formulars mit einem Argument nicht einer Variablen zu. Das sofortige erneute Lesen ist keine Online-Bestätigung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Liest oder fragt den Kampfmodus des Charakters ab.

```csharp
var active = UO.WarMode();
UO.Print(active);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- WarMode() liest Player.InWarMode lokal. WarMode(Modus) ruft GameActions.ToggleWarMode mit dem ausgewählten Modus auf; Ohne Player wird die Anfrage nicht ausgeführt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.WarMode(1);
    UO.Wait(250);
    UO.Print(UO.WarMode());
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Weisen Sie das Ergebnis eines Formulars mit einem Argument nicht einer Variablen zu. Das sofortige erneute Lesen ist keine Online-Bestätigung.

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
        var before = UO.WarMode();
        UO.WarMode(0);
        UO.Print(before);
        return null;
    }
}
```
