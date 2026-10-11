[Українська](API-UO-Ground) · [Русский](RU-API-UO-Ground) · [English](EN-API-UO-Ground) · [Deutsch](DE-API-UO-Ground) · [Français](FR-API-UO-Ground) · [Italiano](IT-API-UO-Ground) · [Español](ES-API-UO-Ground) · [繁體中文](ZH-TW-API-UO-Ground) · [日本語](JA-API-UO-Ground) · [한국어](KO-API-UO-Ground)

# UO.Ground

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.Ground();
```

Gibt einen speziellen Landbezeichner für den Suchcontainerparameter oder das Übertragungsziel zurück.

## Parameter

Es gibt keine Parameter.

## Rückgabewert

int, immer 0. Diese Null ist ein gültiger Bodenbezeichner, kein false, kein Suchfehler, kein ID-Element, kein graphic, keine Kartennummer oder Koordinate. Markieren Sie Ground() nicht als Erfolgszeichen; Überprüfen Sie das Such- oder Übertragungsergebnis, dem dieser Wert übergeben wurde.

## Verhalten

- Es gibt keine Parameter. Der Ground()-Aufruf selbst sucht nicht nach irgendetwas, verschiebt nichts, öffnet kein Ziel, sendet keine Pakete und ändert nicht die Ergebnisse der vorherigen Suche. Vor dem Betreten des Spiels wird außerdem 0 zurückgegeben.
- Senden Sie die Befehle FindType, FindList, Count, FindTypeEx, FindTypesArrayEx, CountEx oder MoveItem an die Container-/Zielposition. Die Suche erkennt geladene Weltobjekte, lädt jedoch keine entfernten Zellen. Für die Übertragung auf den Boden sind X/Y/Z die Weltkoordinaten, nicht die Pixel des Containerfensters.
- FindType(type, Farbe) sieht immer noch im Inventar aus: Der zweite Parameter ist Farbe. Schreiben Sie für Land FindType(type, Farbe, UO.Ground()). Im alten Kompakt FindType/MoveItem gibt die Zahl -1 den Bestand an; in kompatibel FindTypeEx/FindTypesArrayEx/CountEx - 1 ist auch als Masse zulässig. Verwenden Sie UO.Ground() oder den expliziten Namen ground, übertragen Sie numerische Bezeichnungen nicht ungeprüft zwischen verschiedenen Befehlen.
- Die Notationsunterschiede zwischen den Befehlen und den obigen Beispielen beschreiben diesen Client.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Landsymbol lesen – direktes Skript

**Parameter und Ablauf:**

- Ziel empfängt int 0, Print druckt diese Zahl. Der Anruf selbst wirft nichts weg.

```csharp
var destination = UO.Ground();
UO.Print(Convert.ToString(destination));
```

### 2. Finden Sie einen Stapel Gold auf dem Boden – Skriptfunktion

**Parameter und Ablauf:**

- 0x0EED – goldene Grafiken; das zweite -1 bedeutet jedes hue. Ground() setzt eine Suche in der Welt, false deaktiviert die Containerrekursion. FindTypeEx gibt ein serial oder 0 zurück, wenn kein Ergebnis vorliegt. != 0 prüft dies serial. Es werden der aktuelle FindDistance/FindVertical und die Liste Ignore verwendet.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var id = UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    if (Truth(id != 0))
    {
        UO.Print(Hex(id));
    }
    else
    {
        UO.Print("0");
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Funktion zum Finden zweier Graphen auf der Erde – Skriptklasse

**Parameter und Ablauf:**

- FindGroundTypes(firstType, secondType, Radius, Höhe) sucht nach Gold 0x0EED und schwarzer Perle 0x0F7A mit Radius=5 und Höhe=10. Durch die Deklaration der Variablentypen[1] werden zwei Zellen erstellt. Farben[0] und Behälter[0] – jeweils einer. Der gesamte Stapel zählt als ein Ergebnis; Typen/Farben sind Alternativen, sich überschneidende Container duplizieren ID nicht. Die Funktion gibt das gespeicherte Array serial zurück; Stellt schließlich beide Grenzwerte wieder her. Hauptausgänge alle ID. Der Funktionscode ist vollständig angegeben.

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
        var ids = FindGroundTypes(0x0EED, 0x0F7A, 5, 10);
        foreach (var id in ids)
        {
            UO.Print(Hex(id));
        }

        return null;
    }

    dynamic FindGroundTypes(dynamic firstType, dynamic secondType, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        dynamic[] types = new dynamic[checked((int)(1) + 1)];
        types[0] = firstType;
        types[1] = secondType;
        dynamic[] colors = new dynamic[checked((int)(0) + 1)];
        colors[0] = -1;
        dynamic[] containers = new dynamic[checked((int)(0) + 1)];
        containers[0] = UO.Ground();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypesArrayEx(types, colors, containers, false);
            return UO.GetFoundItems();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
}
```

### 4. Verschieben Sie ein bekanntes Element in die Zelle eines Charakters – direktes Skript

**Parameter und Ablauf:**

- Ersetzen Sie 0x40001001 durch serial eines verfügbaren Artikels. IsObjectExists prüft zunächst das geladene Objekt. MoveItem(Gegenstand, Menge, Ziel, X, Y, Z): Menge=0 – der gesamte Stapel, Ground() – Land, GetX/GetY/GetZ – die Weltzelle des Charakters. Das Ergebnis ist 1, wenn der Client die Übertragungsanforderung akzeptiert hat, andernfalls 0. Dies ist das Ergebnis von MoveItem, nicht Ground() und keine Zustellbestätigung vom Server.

```csharp
var item = 0x40001001;
if (Truth(UO.IsObjectExists(item)))
{
    var result = UO.MoveItem(item, 0, UO.Ground(), UO.GetX("self"), UO.GetY("self"), UO.GetZ("self"));
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
