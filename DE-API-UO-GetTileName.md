[Українська](API-UO-GetTileName) · [Русский](RU-API-UO-GetTileName) · [English](EN-API-UO-GetTileName) · [Deutsch](DE-API-UO-GetTileName) · [Français](FR-API-UO-GetTileName) · [Italiano](IT-API-UO-GetTileName) · [Español](ES-API-UO-GetTileName) · [繁體中文](ZH-TW-API-UO-GetTileName) · [日本語](JA-API-UO-GetTileName) · [한국어](KO-API-UO-GetTileName)

# UO.GetTileName

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.GetTileName(object? arg0, object? arg1);
```

Liest den Namen graphic aus dem Tiledata-Eintrag.

## Parameter

- `group` - 0 - Landtabelle; 1 – Tabelle der statischen graphic. Die Implementierung betrachtet jede Gruppe ungleich Null als zweite Tabelle; Verwenden Sie 0 oder 1.
- `tileId` – Grafik-/type-Einträge in Kacheldaten, normalerweise die ganze Zahl 0…65535. Dies ist nicht das serial eines Objekts oder ein Index der Statik innerhalb einer Zelle.

## Rückgabewert

string – Name aus Spieldateien, Tiledata. Eine leere Zeichenfolge bedeutet einen leeren Namen oder ein ungültiges tileId. Der Name stammt aus den Spielressourcen und wird nicht automatisch in die Oberflächensprache IDE übersetzt. Dies ist nicht der Name eines bestimmten Elements vom Server.

## Verhalten

- Dieser Befehl liest den Referenzeintrag graphic; Weltkoordinaten werden nicht benötigt. group=0 und group=1 wählen verschiedene Tabellen aus, auch wenn tileId gleich ist.
- Die Eigenschaft wird aus den graphic-Daten gelesen, nicht aus dem aktuellen Status eines bestimmten Elements.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Eigenschaft des bekannten statischen graphic lesen – direktes Skript

**Parameter und Ablauf:**

- group=1 wählt statische Kacheldaten aus; tileId=0x0CCA - graphic Baum.
- Der Wert enthält das im Abschnitt „Rückgaben“ beschriebene Ergebnis. seine Bedeutung stimmt nicht mit serial überein.

```csharp
var value = UO.GetTileName(1, 0x0CCA);
if (Truth(value != ""))
{
    UO.Print(value);
}
else
{
    UO.Print("No tiledata name");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Eigenschaft graphic eines gefundenen Objekts lesen – Skriptfunktion

**Parameter und Ablauf:**

- FindType gibt serial zurück. GetType wandelt es in numerisches graphic um.
- group=1 wird für Elemente verwendet; in tileId graphic wird übertragen, nicht Artikel.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = UO.FindType(0x0EED, -1, "backpack");
    if (Truth(item != ""))
    {
        var graphic = UO.GetType(item);
        var value = UO.GetTileName(1, graphic);
        UO.Print(Convert.ToString(value));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Lesen Sie die Eigenschaft des Bodens unter der Charakter-Szenario-Klasse

**Parameter und Ablauf:**

- Die ersten beiden Argumente GetLandscapeTile sind die aktuelle Welt X/Y; Die dritte ist die aktuelle Karte.
- land[0] enthält graphic Länder. group=0 wählt Landkacheldaten aus. Für GetTileLayer/GetTileHeight gibt der Boden 0.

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
            var graphic = land[0];
            var value = UO.GetTileName(0, graphic);
            UO.Print(Convert.ToString(value));
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
