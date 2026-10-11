[Українська](API-UO-GetStaticTilesArrayEx) · [Русский](RU-API-UO-GetStaticTilesArrayEx) · [English](EN-API-UO-GetStaticTilesArrayEx) · [Deutsch](DE-API-UO-GetStaticTilesArrayEx) · [Français](FR-API-UO-GetStaticTilesArrayEx) · [Italiano](IT-API-UO-GetStaticTilesArrayEx) · [Español](ES-API-UO-GetStaticTilesArrayEx) · [繁體中文](ZH-TW-API-UO-GetStaticTilesArrayEx) · [日本語](JA-API-UO-GetStaticTilesArrayEx) · [한국어](KO-API-UO-GetStaticTilesArrayEx)

# UO.GetStaticTilesArrayEx

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.GetStaticTilesArrayEx(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
```

Sucht nach statischen/Multi-/Item-Einträgen nach graphic/type in einem Rechteck.

## Parameter

- `Xmin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `Ymin` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `Xmax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `Ymax` – Weltkoordinaten von zwei Winkeln, einschließlich; 0..65535. Die neu angeordneten Winkel werden normalisiert. Fläche nicht größer als 1 000 000 Zellen; Ungültige Grenzen verursachen einen Skriptfehler, bevor die Karte gelesen wird.
- `WorldNum` – Karte/Facette 0..255; Verwenden Sie UO.WorldNum(). Eine andere Karte ergibt ein leeres Array. Wenn sich die Karte zwischen den Blöcken ändert, wird das Teilergebnis verworfen.
- `TileTypes` – Array aus numerischen graphic/type; jedes passende type wird eingeschaltet. Durch das Wiederholen von type werden keine Einträge dupliziert. Der Skalar wird auch als eins type angenommen. Leeres Array bedeutet alles type; Ein Array von einem 0 durchsucht nur 0.

## Rückgabewert

Array-Einträge [graphic, X, Y, Z, hue]; alle Felder int. graphic – type, Z – Basis, hue – Farbe. Mehrere Zelleneinträge bleiben getrennt. Keine Übereinstimmungen: leeres Array. Die Menge ist ArrayLength(Ergebnis), nicht das Ergebnis selbst. Indizes beginnen mit 0. Dies ist kein bool-, serial- oder Pascal-Datensatz; Es gibt keinen siebten Ausgabeparameter.

## Verhalten

- Lokale Daten werden gelesen. Die Suche ändert FindItem/FindCount nicht und führt keinen Verschiebungs-, Ziel- oder Netzwerkbefehl aus.
- Reihenfolge: X aufsteigend, innerhalb von X - Y aufsteigend. Aufzeichnungen einer Zelle bewahren die Reihenfolge der Brücke; Es ist nicht nach Entfernung oder Höhe sortiert.
- Die Suche wird in Blöcken von bis zu 32 Zellen mit einem Softbudget von etwa 1 ms verarbeitet. Die Stornierung wird zwischen den Portionen überprüft. Eine komplexe Zellen- oder Kaltablesung kann das Budget sprengen. Es ist besser, eine große Fläche zu unterteilen; Beim Lesen kann sich die Welt verändern.
- Der Static-Zweig des aktuellen Kunden umfasst Static, Multi und Item aus der Zelle, einschließlich geladener Items auf dem Boden; Land und Mobil sind nicht enthalten. Es ist umfangreicher als die klassische Auswahl nur statischer Dateien.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Suche in der Nähe eines Zeichens – direktes Skript

**Parameter und Ablauf:**

- x/y – Position self, Karte – aktuelle Karte. Die Region 3×3 umfasst die Grenzen. In Ex werden zwei type übertragen, in Normalform eines. Ändern Sie die Beispiele entsprechend Ihren Ressourcen. Dies ist ein graphic-Objekt, kein ID-Objekt.

```csharp
dynamic[] types = new dynamic[checked((int)(1) + 1)];
types[0] = 0x0CCA;
types[1] = 0x0CCB;
var x = UO.GetX();
var y = UO.GetY();
var map = UO.WorldNum();
var rows = UO.GetStaticTilesArrayEx(x, y, x + 2, y + 2, map, types);
UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
```

### 2. Winkel neu angeordnet und Ausgabe aller Felder – Script-Funktion

**Parameter und Ablauf:**

- Der Bereich 2×2 wird vom größeren Winkel auf den kleineren übertragen. Der Algorithmus selbst normalisiert die Grenzen. Zeile – ein Datensatz; PrintTile wird vollständig deklariert und formatiert nur Zahlen, ohne etwas zu verschieben. graphic - type, x/y – Koordinaten, z – Höhe, hue – Farbe. Für Grundstücke wird eine Bedingung hue=0 übergeben: Es gibt kein Farbfeld im Grundstücksdatensatz.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    dynamic[] types = new dynamic[checked((int)(1) + 1)];
    types[0] = 0x0CCA;
    types[1] = 0x0CCB;
    var x = UO.GetX();
    var y = UO.GetY();
    var map = UO.WorldNum();
    var rows = UO.GetStaticTilesArrayEx(x + 1, y + 1, x, y, map, types);
    var i = 0;
    while (Truth(i < ArrayLength(rows)))
    {
        var row = rows[i];
        PrintTile(row[0], row[1], row[2], row[3], row[4]);
        i = i + 1;
    }

    return null;
}

void PrintTile(dynamic graphic, dynamic x, dynamic y, dynamic z, dynamic hue)
{
    UO.Print("Type=" + Convert.ToString(graphic) + " X=" + Convert.ToString(x) + " Y=" + Convert.ToString(y));
    UO.Print("Z=" + Convert.ToString(z) + " hue=" + Convert.ToString(hue));
}

int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Erneute Abfrage mit Wiederholungslimit – Skriptklasse

**Parameter und Ablauf:**

- Nicht mehr als drei Suchvorgänge für eine Zelle; zwischen Versuchen WaitAsync(250). Jeder Aufruf erzeugt ein neues Ergebnis. Die Länge Null bedeutet, dass es jetzt keine Übereinstimmungen gibt und dass das Objekt nicht dauerhaft auf dem Server fehlt.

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
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = 0x0CCA;
        types[1] = 0x0CCB;
        var x = UO.GetX();
        var y = UO.GetY();
        var map = UO.WorldNum();
        var attempt = 0;
        while (Truth(attempt < 3))
        {
            var rows = UO.GetStaticTilesArrayEx(x, y, x, y, map, types);
            UO.Print("Records: " + Convert.ToString(ArrayLength(rows)));
            attempt = attempt + 1;
            await Delay(250);
        }

        return null;
    }

    int ArrayLength(object? value) => value is System.Array array ? array.Length : 0;
    Task Delay(object? milliseconds) => WaitAsync(checked((int)Convert.ToDouble(milliseconds)));
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
