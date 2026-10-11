[Українська](API-UO-GetStaticTileAt) · [Русский](RU-API-UO-GetStaticTileAt) · [English](EN-API-UO-GetStaticTileAt) · [Deutsch](DE-API-UO-GetStaticTileAt) · [Français](FR-API-UO-GetStaticTileAt) · [Italiano](IT-API-UO-GetStaticTileAt) · [Español](ES-API-UO-GetStaticTileAt) · [繁體中文](ZH-TW-API-UO-GetStaticTileAt) · [日本語](JA-API-UO-GetStaticTileAt) · [한국어](KO-API-UO-GetStaticTileAt)

# UO.GetStaticTileAt

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2);
dynamic UO.GetStaticTileAt(object? arg0, object? arg1, object? arg2, object? arg3);
```

Gibt einen erweiterten Datensatz eines Datensatzes über dem Boden der ausgewählten Zelle zurück.

## Parameter

- `x` – X-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `y` – Y-Zelle der aktuell geladenen Karte; Weltkoordinate, nicht Position innerhalb des Gumps.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.
- `index` – Die Sequenznummer des Datensatzes in den Ergebnissen GetStaticTiles, beginnend mit 0. Dies ist nicht graphic, nicht Z und keine Ausrüstungsschicht. In der Form von 3-Argumenten kommt der Index an dritter Stelle; in Form von 4 Argumenten, drittes Map, vierter Index.

## Rückgabewert

Array von 11-Feldern eines Datensatzes; Indizes beginnen mit 0:

- `[0] kind` — string: „land“, „static“ oder „object“.
- `[1] serial` - int: serial dynamisches Element; für Land/statisch ist 0.
- `[2] graphic` - int: type Grafiken.
- `[3] x`, `[4] y` - int: Weltkoordinaten der Zelle.
- `[5] z` - int: die Höhe der Basis in der Welt.
- `[6] hue` - int: Farbe, in Bodennähe 0.
- `[7] flags` – int: niedrige 32 Bits der Tiledata-Flags.
- `[8] name` - string: Name aus Kacheldaten.
- `[9] layer` - int: Ausrüstungsschicht aus Tiledata, in Bodennähe 0; kein statischer Index.
- `[10] height` - int: Höhe graphic aus Kacheldaten, bodennah 0; nicht die Koordinate Z.

Ein leeres Array `[]` bedeutet keinen Eintrag oder eine unzugängliche Karte/Zelle. Für GetStaticTileAt erzeugt ein negativer/zu großer Index auch `[]`; Der Indexüberlauf wählt nicht den Eintrag einer anderen Person aus.

## Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesen Sie type, Z und schichten Sie sie separat – direktes Skript

**Parameter und Ablauf:**

- x/y – Zeichenposition; Die Karte wird automatisch abgesenkt und ausgewählt. Für GetStaticTileAt bedeutet index=0 den ersten Eintrag.
- Die Felder [2], [5], [9] haben unterschiedliche Bedeutungen; Alle sind schreibgeschützt, nachdem die Länge von 11 überprüft wurde.

```csharp
var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
if (Truth(ArrayLength(tile) == 11))
{
    UO.Print("Type: " + Convert.ToString(tile[2]));
    UO.Print("World Z: " + Convert.ToString(tile[5]));
    UO.Print("Equipment layer: " + Convert.ToString(tile[9]));
}
else
{
    UO.Print("Tile is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Name und Höhe abrufen graphic – Skriptfunktion

**Parameter und Ablauf:**

- Es werden die gleichen Koordinaten verwendet; GetStaticTileAt liest index=0.
- Tile[8] ist die Titelzeichenfolge, Tile[10] ist die Höhendimension aus Tiledata, nicht die Z-Basis.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
    if (Truth(ArrayLength(tile) == 11))
    {
        UO.Print(tile[8]);
        UO.Print("Graphic height: " + Convert.ToString(tile[10]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Ziel durch type und Koordinaten vorbereiten – Szenarioklasse

**Parameter und Ablauf:**

- WaitTargetTile empfängt graphic, x, y, z aus den Feldern 2…5.
- Dies ist nur eine Vorbereitung für das nächste Ziel. Das Beispiel löst kein Werkzeug oder Zauber aus. serial=0 für Statik sollte nicht als ID des Elements übergeben werden.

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
        var tile = UO.GetStaticTileAt(UO.GetX(), UO.GetY(), 0);
        if (Truth(ArrayLength(tile) == 11))
        {
            UO.WaitTargetTile(tile[2], tile[3], tile[4], tile[5]);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
