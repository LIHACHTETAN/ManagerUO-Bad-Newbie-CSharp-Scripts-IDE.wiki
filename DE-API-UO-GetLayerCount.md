[Українська](API-UO-GetLayerCount) · [Русский](RU-API-UO-GetLayerCount) · [English](EN-API-UO-GetLayerCount) · [Deutsch](DE-API-UO-GetLayerCount) · [Français](FR-API-UO-GetLayerCount) · [Italiano](IT-API-UO-GetLayerCount) · [Español](ES-API-UO-GetLayerCount) · [繁體中文](ZH-TW-API-UO-GetLayerCount) · [日本語](JA-API-UO-GetLayerCount) · [한국어](KO-API-UO-GetLayerCount)

# UO.GetLayerCount

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetLayerCount(object? arg0, object? arg1, object? arg2);
```

Zählt Nicht-Erdgeometrie-Datensätze in einer Zelle.

## Parameter

- `X` – Weltkoordinate X der Zelle der aktuellen Karte, nicht die Position im Gump.
- `Y` — Welt-Y-Koordinate der aktuellen Kartenzelle.
- `WorldNum` – Karten-/Facettennummer; Verwenden Sie UO.WorldNum(). Es wird nur die aktuell geladene Karte gelesen.

## Rückgabewert

int – Anzahl der von GetStaticTiles empfangenen Tripel graphic/Z/hue. Im aktuellen Client werden Static, Multi und Item berücksichtigt: Mehrere Datensätze gleicher Höhe werden separat gezählt. Ein leeres Feld/eine andere Karte ergibt 0. Dabei handelt es sich nicht um die Nummer der Ausstattungsschicht, die Anzahl der Stockwerke, die Anzahl der eindeutigen Höhen oder bool.

## Verhalten

- Der Befehl liest die lokale Karte und löst keine Bewegung oder ein Ziel aus. Eine Zelle außerhalb der Kartengröße wird nicht durch eine Zelle in einer angrenzenden Spalte ersetzt.
- Die Höhe von Z, graphic/type, die Farbe von hue, Flaggen und Ausrüstungsebene haben unterschiedliche Bedeutungen. Null graphic oder Z=0 können gültige Daten sein; Überprüfen Sie das Ergebnisformular.
- Die Zusammensetzung entspricht ReadStaticsXY, nicht GetLayer oder ObjAtLayer. Dieser Client umfasst dynamische Elemente und mehrere Teile.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Datensätze unter einem Zeichen zählen – direktes Skript

**Parameter und Ablauf:**

- count – Anzahl der Zelldatensätze; 1 bedeutet einen Eintrag, keinen logischen Erfolg.

```csharp
var count = UO.GetLayerCount(UO.GetX(), UO.GetY(), UO.WorldNum());
UO.Print("Tile records: " + Convert.ToString(count));
```

### 2. Nebenzelle prüfen – Skriptfunktion

**Parameter und Ablauf:**

- Das Fehlen von Aufzeichnungen ist kein Beweis für den Landübergang. Auch das Vorhandensein einer Aufnahme beweist nicht, dass es sich um eine Wand handelt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX() + 1;
    var y = UO.GetY();
    var count = UO.GetLayerCount(x, y, UO.WorldNum());
    if (Truth(count > 0))
    {
        UO.Print("Non-land geometry exists: " + Convert.ToString(count));
    }
    else
    {
        UO.Print("No loaded non-land records");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Inhalte zweier Kartenebenen vergleichen – Skriptklasse

**Parameter und Ablauf:**

- Die aktuellen und benachbarten Zellen in derselben Welt werden überprüft. Die Anzahl der Schichten ist nicht ihre Höhe oder graphic.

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
        int x = UO.GetX();
        int y = UO.GetY();
        int world = UO.WorldNum();
        int land = UO.GetLayerCount(x, y, world);
        int nearby = UO.GetLayerCount(x + 1, y, world);
        UO.Print($"Layers here: {land}; adjacent tile: {nearby}");
        return null;
    }
}
```
