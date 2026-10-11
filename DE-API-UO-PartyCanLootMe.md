[Українська](API-UO-PartyCanLootMe) · [Русский](RU-API-UO-PartyCanLootMe) · [English](EN-API-UO-PartyCanLootMe) · [Deutsch](DE-API-UO-PartyCanLootMe) · [Français](FR-API-UO-PartyCanLootMe) · [Italiano](IT-API-UO-PartyCanLootMe) · [Español](ES-API-UO-PartyCanLootMe) · [繁體中文](ZH-TW-API-UO-PartyCanLootMe) · [日本語](JA-API-UO-PartyCanLootMe) · [한국어](KO-API-UO-PartyCanLootMe)

# UO.PartyCanLootMe

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.PartyCanLootMe(object? arg0);
```

Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.

## Parameter

- `Value` - 0 schaltet sich aus; Jede Ganzzahl ungleich Null enthält.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- PartyCanLoot stellt Party.CanLoot lokal ein und ruft RequestPartyLootState auf (aktiviert). Ein Wert ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server überprüft weiterhin die Regeln.
- Bridge sendet die Anfrage im Game-Stream. Es gelten die Serverregeln; Es gibt kein eingebautes Warten auf Bestätigung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert, ob Gruppenmitglieder Gegenstände von einer Leiche entfernen dürfen.

```csharp
UO.PartyCanLootMe(1);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PartyCanLoot stellt Party.CanLoot lokal ein und ruft RequestPartyLootState auf (aktiviert). Ein Wert ungleich Null schaltet sich ein, 0 schaltet sich aus. Der Server überprüft weiterhin die Regeln.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.PartyCanLootMe(0);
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
        UO.PartyCanLootMe(mode);
    }
}
```
