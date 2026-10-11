[Українська](API-UO-IsWorldCellPassable) · [Русский](RU-API-UO-IsWorldCellPassable) · [English](EN-API-UO-IsWorldCellPassable) · [Deutsch](DE-API-UO-IsWorldCellPassable) · [Français](FR-API-UO-IsWorldCellPassable) · [Italiano](IT-API-UO-IsWorldCellPassable) · [Español](ES-API-UO-IsWorldCellPassable) · [繁體中文](ZH-TW-API-UO-IsWorldCellPassable) · [日本語](JA-API-UO-IsWorldCellPassable) · [한국어](KO-API-UO-IsWorldCellPassable)

# UO.IsWorldCellPassable

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.IsWorldCellPassable(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Überprüft einen Übergang zu einer angrenzenden Weltzelle und gibt die passable Flagge zusammen mit der Höhe zurück.

## Parameter

- `CurrX` – Obligatorische Welt-X-Koordinate der Quellzelle. Ganzzahl 0..65535 innerhalb der geladenen Karte; Dies ist keine Gump-Koordinate.
- `CurrY` – Obligatorische Welt-Y-Koordinate der Quellzelle. Ganzzahl 0..65535 innerhalb der geladenen Karte; Dies ist keine Gump-Koordinate.
- `CurrZ` – Obligatorische Anfangshöhe −128..127. Dies ist die Höhe der Welt, nicht die Stockwerksnummer. Ungültige Höhe wird abgelehnt und nicht gekürzt.
- `DestX` – Obligatorische Welt-X-Koordinate der Zielzelle. Ganzzahl 0..65535 innerhalb der geladenen Karte; Dies ist keine Gump-Koordinate.
- `DestY` – Obligatorische Welt-Y-Koordinate der Zielzelle. Ganzzahl 0..65535 innerhalb der geladenen Karte; Dies ist keine Gump-Koordinate.
- `DestZ` – Erforderlicher Eingangsspeicher Z, normalerweise CurrZ. Dies ist nicht var: Die Variable ändert sich nicht und legt nicht die erforderliche Untergrenze fest. Lesen Sie die berechnete Höhe aus dem Ergebnis ab [1]. Diese Brücke gibt immer ihre Höhe zurück; Das Argument wird für die Kompatibilität mit der Pascal-Form benötigt.
- `WorldNum` – Obligatorische Kartennummer: UO.WorldNum(). Es wird nur die aktuelle Karte mit bekannten Abmessungen überprüft; Die andere Karte wird nicht geladen.

## Rückgabewert

Array aus zwei int: [0] – Passierbarkeit, 1 (Bedingung erfüllt), 0 (Bedingung nicht erfüllt); [1] – berechnet Z. Nur das erste Element ist logisch. Das Array selbst kann nicht mit true verglichen werden. Höhe 0/negativ ist akzeptabel; für [0]=0 ist die Höhe kein Beweis für die Erreichbarkeit. Das Ablehnen von Argumenten gibt [0, CurrZ] zurück.

## Verhalten

- Keine Bewegung, keine Türöffnung, kein Fadenkreuz oder keine Netzwerkpakete. Die vorhandene lokale Geometrie wird gelesen; Der Server kann den Schritt später ablehnen. Bei zwei Anfragen können unterschiedliche Zustände angezeigt werden.
- Die angrenzende Zelle wird akzeptiert (der X/Y-Unterschied beträgt nicht mehr als 1). Ein weiter entferntes Ziel, das über die Karte hinausgeht, das Fehlen eines Charakters/einer Karte und IsDestroyed führen zu einer Ablehnung vor der Berechnung. Für eine vollständige Route verwenden Sie GetPathArray oder NewMoveXY.
- Das gleiche gültige X/Y ergibt [1, CurrZ] ohne Kollisionsprüfung: kein Schritt erforderlich. Dies ist kein Test der Fähigkeit, aus dem Käfig zu entkommen. Der Zustand des Charakters und die aktuellen Pathfinder-Regeln wirken sich auf den nächsten Schritt aus; Ohne geladene Geometrie kann es abgelehnt werden.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Überprüfen Sie die Zelle im Osten – direktes Skript

**Parameter und Ablauf:**

- x/y/z ist die Startposition, x+1/y ist die angrenzende Zelle, der sechste Parameter z ist das Ersatz-Z, der letzte ist die aktuelle Karte. result[0] wird vor der Verwendung von result[1] überprüft.

```csharp
var x = UO.GetX();
var y = UO.GetY();
var z = UO.GetZ();
var result = UO.IsWorldCellPassable(x,y,z,x+1,y,z,UO.WorldNum());
if (Truth(Truth(result[0]) == true))
{
    UO.Print("Passable, Z=" + Convert.ToString(result[1]));
}
else
{
    UO.Print("Blocked");
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Lesen Sie Z, ohne das Eingabeargument zu ändern – Skriptfunktion

**Parameter und Ablauf:**

- proposedZ bleibt nach dem Aufruf 0. targetZ wird aus result[1] entnommen, nicht aus dem Argument. Im Fehlerfall werden aus dem Beispiel keine Rückschlüsse auf die Höhe gezogen.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var x = UO.GetX();
    var y = UO.GetY();
    var z = UO.GetZ();
    var proposedZ = 0;
    var result = UO.IsWorldCellPassable(x, y, z, x, y + 1, proposedZ, UO.WorldNum());
    if (Truth(result[0] == 1))
    {
        var targetZ = result[1];
        UO.Print("Input=" + Convert.ToString(proposedZ) + "; result=" + Convert.ToString(targetZ));
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Funktion IsCellOpen – Skriptklasse

**Parameter und Ablauf:**

- Der vollständige Helfer unter Main akzeptiert Quelle X/Y/Z, Ziel X/Y und Karte. Es fügt das erforderliche sechste Argument hinzu und gibt nur int 1/0 zurück, kein Array. Daher kann das Ergebnis von IsCellOpen mit true verglichen werden. Der Code verschiebt das Zeichen nicht.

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
        var x = UO.GetX();
        var y = UO.GetY();
        var openCell = IsCellOpen(x, y, UO.GetZ(), x + 1, y + 1, UO.WorldNum());
        if (Truth(Truth(openCell) == true))
        {
            UO.Print("Diagonal cell is locally passable");
        }

        return null;
    }

    dynamic IsCellOpen(dynamic x, dynamic y, dynamic z, dynamic toX, dynamic toY, dynamic map)
    {
        var cellResult = UO.IsWorldCellPassable(x, y, z, toX, toY, z, map);
        if (Truth(ArrayLength(cellResult) != 2))
        {
            return 0;
        }

        return cellResult[0];
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
