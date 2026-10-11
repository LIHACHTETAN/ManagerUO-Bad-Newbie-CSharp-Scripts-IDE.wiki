[Українська](API-UO-GetStaticTiles) · [Русский](RU-API-UO-GetStaticTiles) · [English](EN-API-UO-GetStaticTiles) · [Deutsch](DE-API-UO-GetStaticTiles) · [Français](FR-API-UO-GetStaticTiles) · [Italiano](IT-API-UO-GetStaticTiles) · [Español](ES-API-UO-GetStaticTiles) · [繁體中文](ZH-TW-API-UO-GetStaticTiles) · [日本語](JA-API-UO-GetStaticTiles) · [한국어](KO-API-UO-GetStaticTiles)

# UO.GetStaticTiles

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetStaticTiles(object? arg0, object? arg1, object? arg2);
```

Liest Einträge über dem Boden in einer Zelle der aktuellen Karte.

## Parameter

- `x` – X-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` – Y-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

## Rückgabewert

Array ist eine flache Folge von int-Tripeln `[graphic0, z0, hue0, graphic1, z1, hue1, …]`. Die Anzahl der Einträge entspricht der Länge des Arrays / 3. Für die i-Notation steht graphic in `[i*3]`, Z in `[i*3+1]`, hue in `[i*3+2]`. Ein leeres Array bedeutet keine Einträge oder eine unzugängliche Karte/Zelle. Seriennummer und Layernummer werden hier nicht zurückgegeben.

## Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.
- Die aktuelle Bridge listet statische, Multi- und Weltelemente in der Zellkette auf. Der Name des Befehls beschränkt das Ergebnis nicht ausschließlich auf statics.mul-Einträge. Die Kettenreihenfolge garantiert keine Z-Sortierung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zelldatensätze zählen – direktes Skript

**Parameter und Ablauf:**

- x/y/map wählt die aktuelle Zelle aus.
- Die Länge des Arrays ist die Anzahl der Felder. Die Division durch 3 ergibt die Anzahl der Einträge.

```csharp
var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
var count = ArrayLength(tiles) / 3;
UO.Print("Tile records: " + Convert.ToString(count));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Schleife durch graphic und die Höhe aller Einträge – Skriptfunktion

**Parameter und Ablauf:**

- Offset ist der Index des ersten Feldes des nächsten Tripels, erhöht um 3.
- Die Offset+2-Prüfung schützt den gesamten Datensatz vor dem Lesen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetStaticTiles(UO.GetX(), UO.GetY(), UO.WorldNum());
    var offset = 0;
    while (Truth(offset + 2 < ArrayLength(tiles)))
    {
        UO.Print("Type: " + Convert.ToString(tiles[offset]) + ", Z: " + Convert.ToString(tiles[offset + 1]));
        offset = offset + 3;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lesen Sie hue des ersten Eintrags – Skriptklasse

**Parameter und Ablauf:**

- x+1 wählt eine benachbarte Zelle aus.
- Tiles[2] – Farbe des ersten Eintrags; Dies ist nicht die dritte Kachel.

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
        var tiles = UO.GetStaticTiles(UO.GetX() + 1, UO.GetY(), UO.WorldNum());
        if (Truth(ArrayLength(tiles) >= 3))
        {
            var hue = tiles[2];
            UO.Print("First tile hue: " + Convert.ToString(hue));
        }
        else
        {
            UO.Print("No tile records");
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
