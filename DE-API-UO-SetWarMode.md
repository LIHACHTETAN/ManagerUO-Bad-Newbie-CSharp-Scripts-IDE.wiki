[Українська](API-UO-SetWarMode) · [Русский](RU-API-UO-SetWarMode) · [English](EN-API-UO-SetWarMode) · [Deutsch](DE-API-UO-SetWarMode) · [Français](FR-API-UO-SetWarMode) · [Italiano](IT-API-UO-SetWarMode) · [Español](ES-API-UO-SetWarMode) · [繁體中文](ZH-TW-API-UO-SetWarMode) · [日本語](JA-API-UO-SetWarMode) · [한국어](KO-API-UO-SetWarMode)

# UO.SetWarMode

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetWarMode(object? arg0);
```

Fordert den Kampf- oder Friedensmodus des Charakters an.

## Parameter

- `Value` – 0 – friedlicher Modus; Jede Ganzzahl ungleich Null ist der Kampfmodus.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- WarMode übergibt den Modus an GameActions.ToggleWarMode: 0 deaktiviert, jeder Wert ungleich Null aktiviert. Ohne Spieler gibt es keine Aktion.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert den Kampf- oder Friedensmodus des Charakters an.

```csharp
UO.SetWarMode(1);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- WarMode übergibt den Modus an GameActions.ToggleWarMode: 0 deaktiviert, jeder Wert ungleich Null aktiviert. Ohne Spieler gibt es keine Aktion.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetWarMode(0);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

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
        UO.SetWarMode(mode);
    }
}
```
