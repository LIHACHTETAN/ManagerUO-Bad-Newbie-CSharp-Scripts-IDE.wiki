[Українська](API-UO-GetTileXYM) · [Русский](RU-API-UO-GetTileXYM) · [English](EN-API-UO-GetTileXYM) · [Deutsch](DE-API-UO-GetTileXYM) · [Français](FR-API-UO-GetTileXYM) · [Italiano](IT-API-UO-GetTileXYM) · [Español](ES-API-UO-GetTileXYM) · [繁體中文](ZH-TW-API-UO-GetTileXYM) · [日本語](JA-API-UO-GetTileXYM) · [한국어](KO-API-UO-GetTileXYM)

# UO.GetTileXYM

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetTileXYM(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Liest das übereinstimmende graphic ID aus der Objektkette der Zelle der aktuell geladenen Spielkarte.

## Parameter

- `x` – X-Zellenkoordinate, int.
- `y` – Y-Zellenkoordinate, int.
- `map` – Kartennummer; muss mit World.MapIndex übereinstimmen und World.Map muss vorhanden sein.
- `tileStart` – Unterer aktivierter Grafikrand.
- `tileEnd` – Der obere eingeschlossene Rand der Grafik. Der umgekehrte Bereich wird nicht neu angeordnet und erzeugt keine Übereinstimmungen.
- `uoPath` – Der Kompatibilitätsparameter wird in string umgewandelt, aber die aktuelle Bridge verwendet ihn nicht und lädt den anderen Dateiordner UO nicht.

## Rückgabewert

Array int mit flachen Quadern [graphic,x,y,z,graphic,x,y,z,...]. Der Kartenfehler gibt ein leeres Array und eine Meldung aus; Keine Übereinstimmungen führen ebenfalls zu einem leeren Array.

## Verhalten

- Folgt World.Map.GetTile(x,y).TNext und prüft tileStart<=Graphic<=tileEnd. Objekttypen werden nicht separat gefiltert: Es handelt sich um eine Zellkette, nicht nur um statische Elemente.
- Der Befehl liest die geladene Geometrie des Clients. Daten von einer anderen Karte/Facette werden nicht geladen. Der Parameter uoPath wird nicht zum Herunterladen von Dateien verwendet; Die Anzahl der Einträge entspricht der Länge des Arrays/4.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Alle Diagramme der aktuellen Zelle sind ein direktes Skript

**Parameter und Ablauf:**

- Jeder Eintrag belegt vier int.

```csharp
var tiles = UO.GetTileXYM(UO.GetX(),UO.GetY(),UO.WorldNum(),0,65535,"");
UO.Print(Convert.ToString(ArrayLength(tiles)/4));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. graphic und Höhe drucken – Skriptfunktion

**Parameter und Ablauf:**

- Die Indizes i und i+3 entsprechen graphic und z desselben Datensatzes.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 0, 65535, "");
    for (int i = (int)(0); i <= ArrayLength(tiles) - 1; i += (int)(4))
    {
        UO.Print(Convert.ToString(tiles[i]) + " " + Convert.ToString(tiles[i + 3]));
    }

    return null;
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 3. Reverse Range – Skriptklasse

**Parameter und Ablauf:**

- Der Bereich 100..99 enthält kein graphic und erzeugt ein leeres Array.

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
        var tiles = UO.GetTileXYM(UO.GetX(), UO.GetY(), UO.WorldNum(), 100, 99, "");
        UO.Print(Convert.ToString(ArrayLength(tiles)));
        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
}
```
