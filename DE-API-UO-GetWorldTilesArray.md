[Українська](API-UO-GetWorldTilesArray) · [Русский](RU-API-UO-GetWorldTilesArray) · [English](EN-API-UO-GetWorldTilesArray) · [Deutsch](DE-API-UO-GetWorldTilesArray) · [Français](FR-API-UO-GetWorldTilesArray) · [Italiano](IT-API-UO-GetWorldTilesArray) · [Español](ES-API-UO-GetWorldTilesArray) · [繁體中文](ZH-TW-API-UO-GetWorldTilesArray) · [日本語](JA-API-UO-GetWorldTilesArray) · [한국어](KO-API-UO-GetWorldTilesArray)

# UO.GetWorldTilesArray

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetWorldTilesArray(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
```

Liest erweiterte Bodenaufzeichnungen, oberirdische Aufzeichnungen und geladene Weltelemente im ausgewählten Bereich.

## Parameter

- `minX` – Der erste X-Rand des Rechtecks, einschließlich; 0…65535.
- `minY` – Der erste Y-Rand des Rechtecks, einschließlich; 0…65535.
- `maxX` – Zweite eingeschlossene Grenze X; das kleinere/größere der beiden X wird automatisch ausgewählt.
- `maxY` – Zweite eingeschlossene Grenze Y; das kleinere/größere der beiden Y wird automatisch ausgewählt.
- `map` – Kartennummer. Wenn dieses Argument im ausgewählten Formular nicht vorhanden ist, wird die aktuelle Karte verwendet. Der echte Client liest nur Kacheln aus der aktuell geladenen Karte.

## Rückgabewert

Array von Datensätzen. Jedes result[i]-Element hat das folgende Format:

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

ArrayLength(Ergebnis) – die Anzahl der Datensätze, nicht die Anzahl der Zellen und nicht die Anzahl der Routenschritte. Das Ergebnis kann leer sein. Ein x/y kann mehrere Einträge mit unterschiedlichen Z haben. Der Eintrag „object“ hat serial; der Eintrag „statisch“ hat kein verwendbares serial.

## Verhalten

- Die Daten beziehen sich auf die aktuell geladene Karte. Eine weitere Karte oder nicht erreichbare Zelle führt zu einem leeren Array. Bei direkten Kachelabfragen können zusätzlich Karteninkongruenzen gemeldet werden. GetWorldCell und GetWorldTilesArray geben sofort ein leeres Array ohne eine solche Meldung zurück.
- Array-Indizes beginnen mit 0. Überprüfen Sie ArrayLength, bevor Sie das Feld lesen. Z steht für Welthöhe; Layer ist die Geräteeigenschaft aus Tiledata und Index ist die Seriennummer des Zelleneintrags.
- Der statische Teil verwendet GetStaticTiles: Seine aktuelle Auswahl umfasst auch Multi/Item. Ein Weltgegenstand kann zusätzlich als „object“ mit serial erscheinen; Behandeln Sie nicht jeden Eintrag als Einzelstück.
- GetWorldTilesArray begrenzt den Bereich der 1 000 000 Zellen. Das Überschreiten von Koordinaten außerhalb von 0…65535/Karte außerhalb von 0…255 führt zu einem Befehlsfehler und nicht zu einem Teilarray. Wählen Sie für häufige Umfragen einen kleinen Bereich.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Datensätze zählen und auflisten – direktes Skript

**Parameter und Ablauf:**

- GetWorldCell liest eine Zelle; GetWorldTilesArray liest in diesem Beispiel das Quadrat 3×3 mit aktivierten Rändern.
- Zellen[i] ist ein verschachteltes Array. Kachel[0] – Kategorie, [2] – graphic, [5] – Z.

```csharp
var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
var i = 0;
while (Truth(i < ArrayLength(cells)))
{
    var tile = cells[i];
    UO.Print(tile[0] + ": " + Convert.ToString(tile[2]) + ", Z=" + Convert.ToString(tile[5]));
    i = i + 1;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Nur Einträge mit Punkt serial anzeigen - Skriptfunktion

**Parameter und Ablauf:**

- Der Bereich wird anhand der Koordinaten und nicht anhand des Containers ausgewählt.
- Die kind="object"-Prüfung trennt Serienartikel von geerdeten/statischen Artikeln; [1] enthält serial.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
    var i = 0;
    while (Truth(i < ArrayLength(cells)))
    {
        var tile = cells[i];
        if (Truth(tile[0] == "object"))
        {
            UO.Print("Object serial: " + Convert.ToString(tile[1]));
        }

        i = i + 1;
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Wählen Sie Datensätze in Zeichenhöhe – Skriptklasse aus

**Parameter und Ablauf:**

- Tile[5] und GetZ() werden in den gleichen Welthöheneinheiten verglichen.
- Gleichheit Z filtert die Basis, bedeutet aber nicht die Passierbarkeit oder Anpassung des gesamten Bodens.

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
        var cells = UO.GetWorldTilesArray(UO.GetX() - 1, UO.GetY() - 1, UO.GetX() + 1, UO.GetY() + 1, UO.WorldNum());
        var i = 0;
        while (Truth(i < ArrayLength(cells)))
        {
            var tile = cells[i];
            if (Truth(tile[5] == UO.GetZ()))
            {
                UO.Print(tile[8]);
            }

            i = i + 1;
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
