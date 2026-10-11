[Українська](API-UO-AddFigure) · [Русский](RU-API-UO-AddFigure) · [English](EN-API-UO-AddFigure) · [Deutsch](DE-API-UO-AddFigure) · [Français](FR-API-UO-AddFigure) · [Italiano](IT-API-UO-AddFigure) · [Español](ES-API-UO-AddFigure) · [繁體中文](ZH-TW-API-UO-AddFigure) · [日本語](JA-API-UO-AddFigure) · [한국어](KO-API-UO-AddFigure)

# UO.AddFigure

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.AddFigure(object? arg0);
```

Fügt der ClassicUO-Weltkarte eine lokale Figur hinzu und gibt ihre ID zurück. Die Zahl wird clientseitig gespeichert, der Spielserver wird nicht benachrichtigt.

## Parameter

## Rückgabewert

`int` ist das positive ID der hinzugefügten Zahl. `0` wird zurückgegeben, wenn die Zahlendaten falsch sind oder die Karte das Hinzufügen verweigert. Übertragen Sie das empfangene ID an `UO.UpdateFigure` oder `UO.RemoveFigure`.

## Verhalten

- Erstellt eine lokale Figur für `WorldMapGump`. Linie, Ellipse, Rechteck, Richtungspfeil und Text werden unterstützt. Die `fcWorld`-Koordinaten folgen der Kartentransformation und dem Maßstab; `fcScreen` werden relativ zum Kartenfenster gemessen. Die Formen für die ausgewählte Facette werden angezeigt.

Array-Format: `[kind, coord, x1, y1, x2, y2, brushColor, brushStyle, color, worldNum, text]`. `kind`: `0` Linie, `1` Ellipse, `2` Rechteck, `3` Richtungspfeil, `4` Text. `coord`: `0` world, `1` Bildschirm. `color` verwendet die Bytereihenfolge Delphi `TColor` (`0x00BBGGRR`). Bei einem Pfeil mit Weltkoordinaten und `x2=0,y2=0` ist der Startpunkt das aktuelle Zeichen. Aus Kompatibilitätsgründen werden die historischen Versionen `brushColor` und `brushStyle` übernommen; Die visuelle Schattierung garantiert keine vollständige Übereinstimmung mit Delphi.

Die Figur verbleibt in der Client-Sammlung, bis sie gelöscht/bereinigt wird oder der Prozess endet. Bei einem Facettenwechsel werden nur Figuren ausgeblendet, die zu einer anderen Facette gehören.
- Es werden mindestens 9 Felder akzeptiert. Fehlt worldNum, wird die aktuelle Karte verwendet; ohne Text wird ein leerer String genommen. Art ist beschränkt auf 0..4, Koordinate - 0..1; andere Bedeutungen geben 0. Negativ worldNum ermöglicht die Anzeige auf jeder Facette. Der ID-Zähler wird erhöht, bevor SetYokoMapFigure geprüft wird, sodass ein abgelehntes Stück eine Lücke in ID hinterlassen kann. Sammlung WorldMapGump statisch in Bearbeitung; Reguläre Skripte eines Managers verwenden einen gemeinsamen persistenten Laufzeitstatus.
- brushColor und brushStyle werden im Eintrag gespeichert, aber der aktuelle Renderer verwendet sie nicht. Die Linie und das Rechteck werden als Umriss gezeichnet; Die Ellipse besteht aus 32 Segmenten. Die Textsignatur wird nur für kind=4; andere Arten geben es nicht aus. Farbe gibt den Umriss im Format COLORREF 0x00BBGGRR an.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Roter Umriss eines Rechtecks ​​auf der Spielkarte – direktes Skript

**Parameter und Ablauf:**

- kind=2 zeichnet einen roten Umriss. Das Textfeld mit dem Wert Fläche wird gespeichert, aber für diesen Typ wird die Beschriftung nicht gezeichnet; Der Text gibt kind=4 aus.

```csharp
dynamic[] fig = new dynamic[checked((int)(11) + 1)];
fig[0] = 2;
fig[1] = 0;
fig[2] = UO.GetX("self")-3;
fig[3] = UO.GetY("self")-3;
fig[4] = UO.GetX("self")+3;
fig[5] = UO.GetY("self")+3;
fig[6] = 0;
fig[7] = 1;
fig[8] = 255;
fig[9] = UO.WorldNum();
fig[10] = "Area";
var figureId = UO.AddFigure(fig);
```

### 2. Ein Pfeil von einem Charakter zu einem Punkt auf der Spielkarte – eine Skriptfunktion

**Parameter und Ablauf:**

- Mit world-Koordinaten und x2=0,y2=0 wird der Ursprung des Pfeils von der Position des Zeichens beim Zeichnen übernommen. Text mit dem Wert East für kind=3 wird nicht ausgegeben.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] dirFig = new dynamic[checked((int)(11) + 1)];
    dirFig[0] = 3;
    dirFig[1] = 0;
    dirFig[2] = UO.GetX("self") + 10;
    dirFig[3] = UO.GetY("self");
    dirFig[4] = 0;
    dirFig[5] = 0;
    dirFig[6] = 0;
    dirFig[7] = 1;
    dirFig[8] = 65280;
    dirFig[9] = UO.WorldNum();
    dirFig[10] = "East";
    var arrowId = UO.AddFigure(dirFig);
    return null;
}
```

### 3. Erstellen Sie eine blaue Linie zwischen zwei Punkten der aktuellen Facette. - Skriptklasse

**Parameter und Ablauf:**

- Erstellen Sie eine blaue Linie zwischen zwei Punkten der aktuellen Facette.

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
        dynamic[] lineFig = new dynamic[checked((int)(11) + 1)];
        lineFig[0] = 0;
        lineFig[1] = 0;
        lineFig[2] = UO.GetX("self");
        lineFig[3] = UO.GetY("self");
        lineFig[4] = UO.GetX("self") + 8;
        lineFig[5] = UO.GetY("self");
        lineFig[6] = 0;
        lineFig[7] = 1;
        lineFig[8] = 16711680;
        lineFig[9] = UO.WorldNum();
        lineFig[10] = "";
        var lineId = UO.AddFigure(lineFig);
        return null;
    }
}
```
