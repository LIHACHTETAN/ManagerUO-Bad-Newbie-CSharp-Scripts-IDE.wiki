[Українська](API-UO-SetShowZ) · [Русский](RU-API-UO-SetShowZ) · [English](EN-API-UO-SetShowZ) · [Deutsch](DE-API-UO-SetShowZ) · [Français](FR-API-UO-SetShowZ) · [Italiano](IT-API-UO-SetShowZ) · [Español](ES-API-UO-SetShowZ) · [繁體中文](ZH-TW-API-UO-SetShowZ) · [日本語](JA-API-UO-SetShowZ) · [한국어](KO-API-UO-SetShowZ)

# UO.SetShowZ

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetShowZ(object? arg0);
```

Ändert das lokale Flag showZ zur Laufzeit.

## Parameter

- `stateValue` - 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Weist showZ den Wert von 0 oder 1 nach NumberConversions.ToInt zu. Diese Funktion selbst ändert die Koordinaten nicht und sendet das Paket nicht.
- Dies ist der Kompatibilitätsspeicher der aktuellen Laufzeit. Es gibt keine Verbraucher im Projekt privat mulPath/showZ; Durch die Änderung werden keine Assets neu geladen oder die Höhenanzeige geändert.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert das lokale Flag showZ zur Laufzeit.

```csharp
UO.SetShowZ(1);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Weist showZ den Wert von 0 oder 1 nach NumberConversions.ToInt zu. Diese Funktion selbst ändert die Koordinaten nicht und sendet das Paket nicht.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetShowZ(0);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Dies ist der Kompatibilitätsspeicher der aktuellen Laufzeit. Es gibt keine Verbraucher im Projekt privat mulPath/showZ; Durch die Änderung werden keine Assets neu geladen oder die Höhenanzeige geändert.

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
        ApplyValue(1);
        return null;
    }

    void ApplyValue(dynamic value)
    {
        UO.SetShowZ(value);
    }
}
```
