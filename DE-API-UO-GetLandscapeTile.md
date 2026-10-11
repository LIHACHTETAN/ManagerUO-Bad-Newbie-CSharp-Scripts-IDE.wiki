[Українська](API-UO-GetLandscapeTile) · [Русский](RU-API-UO-GetLandscapeTile) · [English](EN-API-UO-GetLandscapeTile) · [Deutsch](DE-API-UO-GetLandscapeTile) · [Français](FR-API-UO-GetLandscapeTile) · [Italiano](IT-API-UO-GetLandscapeTile) · [Español](ES-API-UO-GetLandscapeTile) · [繁體中文](ZH-TW-API-UO-GetLandscapeTile) · [日本語](JA-API-UO-GetLandscapeTile) · [한국어](KO-API-UO-GetLandscapeTile)

# UO.GetLandscapeTile

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetLandscapeTile(object? arg0, object? arg1, object? arg2);
```

Liest das Land einer Zelle der aktuellen Karte.

## Parameter

- `x` – X-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` – Y-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

## Rückgabewert

Array aus drei int: `[0] graphic` - type-Ländern; `[1] z` — Welthöhe der Erde; `[2] flags` – niedrige 32 Bits der Tiledata-Flags. Wenn die Karte/das Plättchen nicht verfügbar ist oder kein Land vorhanden ist, wird ein leeres Array `[]` zurückgegeben. Dies ist eine flache Aufzeichnung, keine Liste mit drei Kacheln.

## Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zeigen Sie den Boden unter der Figur – direktes Drehbuch

**Parameter und Ablauf:**

- x/y werden von der Position des Zeichens übernommen; map=WorldNum() wählt die aktuelle Karte aus.
- Vor der Indizierung wird das Vorhandensein von drei Feldern überprüft; land[0] - graphic, land[1] - Z.

```csharp
var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
if (Truth(ArrayLength(land) >= 3))
{
    UO.Print("Graphic: " + Convert.ToString(land[0]));
    UO.Print("Ground Z: " + Convert.ToString(land[1]));
}
else
{
    UO.Print("Land is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Höhe der Nachbarzelle vergleichen – Skriptfunktion

**Parameter und Ablauf:**

- x+1 ist eine Nachbarzelle, y und Karte bleiben erhalten.
- deltaZ vergleicht Land und Charakter. Hierbei handelt es sich nicht um eine Bestehensprüfung: Brücken und Statik werden getrennt gezählt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var land = UO.GetLandscapeTile(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
    if (Truth(ArrayLength(land) >= 3))
    {
        var deltaZ = land[1] - UO.GetZ();
        UO.Print("Ground height difference: " + Convert.ToString(deltaZ));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lesen Sie den Namen des gefundenen Landes – Szenarioklasse

**Parameter und Ablauf:**

- group=0 wählt Land aus; Land[0] – graphic.
- GetTileName gibt Text zurück, während GetLandscapeTile ein Array zurückgibt.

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
        var land = UO.GetLandscapeTile(UO.GetX(), UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(land) >= 3))
        {
            var name = UO.GetTileName(0, land[0]);
            UO.Print(name);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
