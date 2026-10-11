[Українська](API-UO-GetLandTileData) · [Русский](RU-API-UO-GetLandTileData) · [English](EN-API-UO-GetLandTileData) · [Deutsch](DE-API-UO-GetLandTileData) · [Français](FR-API-UO-GetLandTileData) · [Italiano](IT-API-UO-GetLandTileData) · [Español](ES-API-UO-GetLandTileData) · [繁體中文](ZH-TW-API-UO-GetLandTileData) · [日本語](JA-API-UO-GetLandTileData) · [한국어](KO-API-UO-GetLandTileData)

# UO.GetLandTileData

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetLandTileData(object? arg0);
```

Liest den erweiterten Landreferenzdatensatz aus Tiledata.

## Parameter

- `Tile` ist ein Grafik-/type-Eintrag, nicht serial und kein Index innerhalb einer Zelle. Die Ländertabelle wird durch den Teamnamen selbst ausgewählt.

## Rückgabewert

Array von 7-Feldern für gültiges graphic. Alle Felder int außer Name (string):

- `[0] graphic` — graphic/type Datensätze.
- `[1] flags` – niederwertige 32 Flag-Bits.
- `[2] name` – Name aus Kacheldaten (string).
- `[3] texId` - ID Bodentexturen.
- `[4] wet` — 1 bei Nasseinbau, sonst 0.
- `[5] impassable` — 1 wenn unpassierbar, sonst 0.
- `[6] noDiagonal` — 1 wenn noDiagonal, sonst 0.

Für ein ungültiges graphic gibt es keine Referenzeigenschaften: Es wird ein kurzes Array `[переданный graphic, 0, ""]` zurückgegeben. Überprüfen Sie die vollständige Länge, bevor Sie die Eigenschaften lesen. Dies ist kein Pascal-Datensatz oder eine Liste von Objekten.

## Verhalten

- Der Befehl liest Kacheldaten und erfordert kein Element mit diesem graphic in der Welt. Flags beschreiben die Ressource; Das Ergebnis ersetzt keine vollständige Routenprüfung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Eintragsnamen lesen – direktes Skript

**Parameter und Ablauf:**

- Tile ist der numerische graphic der ausgewählten Tabelle.
- data[2] enthält den Namen. Die Längenprüfung trennt einen vollständigen Eintrag von einem kurzen Eintrag eines ungültigen graphic.

```csharp
var data = UO.GetLandTileData(0x0003);
if (Truth(ArrayLength(data) == 7))
{
    UO.Print(data[2]);
}
else
{
    UO.Print("Tiledata entry is unavailable");
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Überprüfen Sie einzelne boolesche Flags – Skriptfunktion

**Parameter und Ablauf:**

- data[5] ist ein separates unpassierbares Feld: 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt).
- Bei dieser Prüfung werden andere Objekte in der Zelle oder die Fähigkeiten des Charakters nicht berücksichtigt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var data = UO.GetLandTileData(0x0003);
    if (Truth(ArrayLength(data) == 7))
    {
        if (Truth(data[5]))
        {
            UO.Print("Impassable flag is set");
        }
        else
        {
            UO.Print("Impassable flag is not set");
        }
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Drucken Sie graphic und die allgemeine Flag-Maske – Skriptklasse

**Parameter und Ablauf:**

- data[0] wiederholt das übertragene graphic, data[1] ist eine allgemeine Flag-Maske.
- Die Maske kann mehrere Bits gleichzeitig enthalten; sein numerischer Wert ist nicht serial.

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
        var data = UO.GetLandTileData(0x0003);
        if (Truth(ArrayLength(data) == 7))
        {
            UO.Print("Graphic: " + Convert.ToString(data[0]));
            UO.Print("Flags: " + Convert.ToString(data[1]));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
