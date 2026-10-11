[Українська](API-UO-PrivateGetTile) · [Русский](RU-API-UO-PrivateGetTile) · [English](EN-API-UO-PrivateGetTile) · [Deutsch](DE-API-UO-PrivateGetTile) · [Français](FR-API-UO-PrivateGetTile) · [Italiano](IT-API-UO-PrivateGetTile) · [Español](ES-API-UO-PrivateGetTile) · [繁體中文](ZH-TW-API-UO-PrivateGetTile) · [日本語](JA-API-UO-PrivateGetTile) · [한국어](KO-API-UO-PrivateGetTile)

# UO.PrivateGetTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.PrivateGetTile(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.

## Parameter

- `x` — int Weltkoordinaten der aktuellen Karte.
- `y` — int Weltkoordinaten der aktuellen Karte.
- `unknown` – Der Legacy-Parameter int bleibt in der Syntax erhalten, wird aber von der Bridge nicht verwendet.
- `minTile` - int inklusive Grenzen graphic. Die Reihenfolge ändert sich nicht automatisch; minTile>maxTile stimmt nicht überein.
- `maxTile` - int inklusive Grenzen graphic. Die Reihenfolge ändert sich nicht automatisch; minTile>maxTile stimmt nicht überein.

## Rückgabewert

string „0xXXXX“ des ersten passenden graphic; „0x0000“ – kein Treffer oder Karte nicht geladen. Auch das reale graphic=0 hat diese Darstellung.

## Verhalten

- PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht graphic>=minTile && graphic<=maxTile. Nur „Statisch“ filtert nicht und berücksichtigt nicht hue/Höhe.
- Keine Pathfinder-/Server-Anfrage. Für präzise strukturierte Geometrie verwenden Sie GetWorldCell/ReadStaticsXY. Der Wächter einer fehlenden Karte gibt den vorherigen No-Match-Wächter zurück.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Aufruf – direktes Skript

**Parameter und Ablauf:**

- Sucht nach dem ersten graphic im angegebenen Bereich in der lokalen Zelle.

```csharp
UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535));
```

### 2. Explizite Option – Skriptfunktion

**Parameter und Ablauf:**

- PrivateGetTile durchläuft die TNext-Kette aller Zellobjekte in Kartenreihenfolge und vergleicht graphic>=minTile && graphic<=maxTile. Nur „Statisch“ filtert nicht und berücksichtigt nicht hue/Höhe.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.Print(UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0x0E21, 0x0E21));
    return null;
}
```

### 3. Vollständige Hilfsfunktion – Skriptklasse

**Parameter und Ablauf:**

- Keine Pathfinder-/Server-Anfrage. Für präzise strukturierte Geometrie verwenden Sie GetWorldCell/ReadStaticsXY. Der Wächter einer fehlenden Karte gibt den vorherigen No-Match-Wächter zurück.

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
        var tile = UO.PrivateGetTile(UO.GetX(), UO.GetY(), 0, 0, 65535);
        if (Truth(tile != "0x0000"))
        {
            UO.Print(tile);
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
