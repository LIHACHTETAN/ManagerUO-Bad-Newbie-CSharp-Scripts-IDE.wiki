[Українська](API-UO-SetSeason) · [Русский](RU-API-UO-SetSeason) · [English](EN-API-UO-SetSeason) · [Deutsch](DE-API-UO-SetSeason) · [Français](FR-API-UO-SetSeason) · [Italiano](IT-API-UO-SetSeason) · [Español](ES-API-UO-SetSeason) · [繁體中文](ZH-TW-API-UO-SetSeason) · [日本語](JA-API-UO-SetSeason) · [한국어](KO-API-UO-SetSeason)

# UO.SetSeason

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.SetSeason(object? arg0);
```

Ändert lokal die angezeigte Jahreszeit.

## Parameter

- `season` — int: 0..4; Werte unter 0/über 4 sind auf die nächstgelegene Grenze begrenzt. Die Nummer entspricht der Enumeration Season des Clients.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Darstellung der Welt des Clients und keine Aufforderung, die Serversaison zu ändern.
- Serverdaten können die Saison später noch einmal ändern. Der Befehl ändert nicht die Karte, das Serverwetter oder das Kalenderdatum.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Ändert lokal die angezeigte Jahreszeit.

```csharp
UO.SetSeason(0);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.SetSeason ruft _world.ChangeSeason((Season)clamp(season,0,4), -1) auf. Dies ist eine Darstellung der Welt des Clients und keine Aufforderung, die Serversaison zu ändern.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.SetSeason(4);
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Serverdaten können die Saison später noch einmal ändern. Der Befehl ändert nicht die Karte, das Serverwetter oder das Kalenderdatum.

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
        UO.SetSeason(99);
        UO.Print("Season clamped to 4");
        return null;
    }
}
```
