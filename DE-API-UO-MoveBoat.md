[Українська](API-UO-MoveBoat) · [Русский](RU-API-UO-MoveBoat) · [English](EN-API-UO-MoveBoat) · [Deutsch](DE-API-UO-MoveBoat) · [Français](FR-API-UO-MoveBoat) · [Italiano](IT-API-UO-MoveBoat) · [Español](ES-API-UO-MoveBoat) · [繁體中文](ZH-TW-API-UO-MoveBoat) · [日本語](JA-API-UO-MoveBoat) · [한국어](KO-API-UO-MoveBoat)

# UO.MoveBoat

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.MoveBoat(object? arg0, object? arg1);
```

Fordert die Richtung und Geschwindigkeit des Bootes an.

## Parameter

- `Direction` – int, niedrige 3 Bits geben die Richtung an 0..7: N,NE,E,SE,S,SW,W,NW.
- `Speed` - int, begrenzt auf 0..255 und reduziert auf byte; 0 – Stoppanforderung. Protokollcode, nicht Geschwindigkeit in Zellen/Sekunde.

## Rückgabewert

void – kein Wert. Rufen Sie eine separate Leitung an; Der Abschluss bestätigt nicht die Aktion des Servers.

## Verhalten

- Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(Richtung&7), Klemme(Geschwindigkeit,0,255)). Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.
- Bewegt den Charakter nicht durch Pathfinder, wartet nicht auf einen Schritt und gibt keine Bootskoordinaten zurück. Der Server kann die Anfrage ablehnen.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Fordert die Richtung und Geschwindigkeit des Bootes an.

```csharp
UO.MoveBoat(0, 1);
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- Bridge.MoveBoat ruft BoatMovingManager.MoveRequest((Direction)(Richtung&7), Klemme(Geschwindigkeit,0,255)). Die aktuellen Boots- und Steuerrechte werden vom Client/Server bestimmt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.MoveBoat(2, 1);
    UO.Wait(500);
    UO.StopBoat();
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Bewegt den Charakter nicht durch Pathfinder, wartet nicht auf einen Schritt und gibt keine Bootskoordinaten zurück. Der Server kann die Anfrage ablehnen.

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
        UO.MoveBoat(0, 0);
        return null;
    }
}
```
