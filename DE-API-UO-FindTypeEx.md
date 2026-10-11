[Українська](API-UO-FindTypeEx) · [Русский](RU-API-UO-FindTypeEx) · [English](EN-API-UO-FindTypeEx) · [Deutsch](DE-API-UO-FindTypeEx) · [Français](FR-API-UO-FindTypeEx) · [Italiano](IT-API-UO-FindTypeEx) · [Español](ES-API-UO-FindTypeEx) · [繁體中文](ZH-TW-API-UO-FindTypeEx) · [日本語](JA-API-UO-FindTypeEx) · [한국어](KO-API-UO-FindTypeEx)

# UO.FindTypeEx

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.FindTypeEx(object? arg0, object? arg1, object? arg2, object? arg3);
```

Sucht nach einer Grafik und Farbe in einem Behälter oder auf dem Boden und gibt eine gefundene Grafik zurück ID.

## Parameter

- `ObjType` – Grafik/body, nicht serial Element. 0..65534 – spezifische Grafiken; -1 oder 0xFFFF – beliebig. Andere negative int in diesem Client entfernen ebenfalls den Filter.
- `Color` – Farbton, nicht die Anzahl der Elemente. 0 – unbemaltes Objekt; -1 oder 0xFFFF – jedes hue. Andere negative int entfernen Sie auch den Farbfilter.
- `Container` - Masse: UO.Ground(), 0, -1, 0xFFFFFFFF oder String ground. Rucksack: Zeichenfolge backpack oder serial. Dezimal/Hex serial und Name AddObject werden akzeptiert. my wählt das gesamte Inventar seines Charakters aus, einschließlich der Ausrüstung und der dazugehörigen Taschen. Ein unbekannter Name verursacht einen Skriptfehler. Überprüfen Sie das resultierende serial: Das explizite 0 wählt den Boden aus. Die Namen ground/backpack sind klarer als die numerischen Bezeichnungen, die sich je nach Befehlsfamilie unterscheiden.
- `InSub` – Obligatorisch true/false (1/0). false – direkter Inhalt eines bestimmten Behälters; true – auch verschachtelte Säcke geladen. Für die Erde ändert die Rekursion nichts. my wählt bereits die gesamte Ausrüstung des Charakters aus.

## Rückgabewert

int: serial erste Übereinstimmung in der lokalen Durchlaufreihenfolge; 0, wenn es keine Übereinstimmungen gibt. Nicht graphic, count, array oder bool. Überprüfen Sie das Ergebnis != 0, nicht das Ergebnis == true oder das Ergebnis == 1. Ein Stapel wird als ein Objekt betrachtet; Mobil – ein Objekt und eine Einheit. Die Reihenfolge bedeutet keine Nähe und kann zwischen den Suchvorgängen nicht garantiert werden.

## Verhalten

- Alle vier Positionsargumente werden benötigt. Es gibt keine optionalen Argumente.
- Earth verwendet die FindDistance und FindVertical dieses Skripts, schließt self aus und schließt das entsprechende Item und Mobile ein. Bei der Suche innerhalb eines bestimmten Containers gelten diese Entfernungs-/Höhenbeschränkungen nicht. In beiden Fällen sind Ignore und zerstörte Objekte ausgeschlossen.
- Vor dem Bypass werden FindItem, FindCount, FindFullQuantity und GetFoundItems gelöscht. Sie beziehen sich dann auf diese Suche; Eine leere Suche hinterlässt Nullen und ein leeres Array. FindFullQuantity fasst die maximale Anzahl (1, Menge) der Artikel und 1 für Mobilgeräte zusammen. FindQuantity liest die aktuelle Menge FindItem. Speichern Sie GetFoundItems, wenn nach einer erneuten Suche die vorherige Liste noch benötigt wird.
- Die Brücke überquert geladene Gegenstände einmal und ist dann mobil, wenn Land ausgewählt ist. Art, Farbe und mindestens ein Behälter müssen übereinstimmen. Ein Objekt wird einmal gezählt, auch wenn es mehrere Bedingungen erfüllt. Es gibt keine wiederholte vollständige Durchquerung der Welt für jede Kombination.
- Es werden nur die vom Client empfangenen Daten gelesen. Container werden nicht geöffnet, Kartenzellen werden nicht geladen, es findet keine Übertragung statt. Ein leeres Ergebnis beweist nicht, dass die Truhe auf dem Server leer ist. Wenn ein aktiver Link benötigt wird, aktivieren Sie Connected: Die Suche selbst liest den lokalen Status.
- Die erste lokale Übereinstimmung wird hier gespeichert; Ein unbekannter Name schaltet die Suche nicht auf den Rucksack um. Ground akzeptiert auch 0; Ihr FindDistance Standard 18, maximal 255. Dies sind die Merkmale dieses Kunden.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Direkter Rucksackinhalt – direktes Drehbuch

**Parameter und Ablauf:**

- 0x0EED – Gold, -1 – beliebig hue; backpack/false schließt verschachtelte Beutel aus. Die drei Zeilen geben das erste ID in Hex ohne 0x, die Anzahl der Objekte und die Summe der Einsen aus. Zwei Stapel von 20 und 50: Objekte 2, Einheiten 70.

```csharp
var item = UO.FindTypeEx(0x0EED, -1, "backpack", false);
UO.Print(Hex(item));
UO.Print(Convert.ToString(UO.FindCount()));
UO.Print(Convert.ToString(UO.FindFullQuantity()));

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
```

### 2. Vollzeit-Bodensuchfunktion – Skriptfunktion

**Parameter und Ablauf:**

- Radius=5 und Höhe=10 arbeiten innerhalb von FindGoldNearSelf. Stellt schließlich beide Grenzwerte wieder her, auch bei Rückgabe oder Fehler. Die Funktion gibt serial Gold oder 0 zurück; Hauptprüfungen != 0 vor der Ausgabe.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var item = FindGoldNearSelf(5, 10);
    if (Truth(item != 0))
    {
        UO.Print(Hex(item));
    }
    else
    {
        UO.Print("Empty");
    }

    return null;
}

dynamic FindGoldNearSelf(dynamic radius, dynamic height)
{
    var oldDistance = UO.FindDistance();
    var oldVertical = UO.FindVertical();
    try
    {
        UO.FindDistance(radius);
        UO.FindVertical(height);
        return UO.FindTypeEx(0x0EED, -1, UO.Ground(), false);
    }
    finally
    {
        UO.FindDistance(oldDistance);
        UO.FindVertical(oldVertical);
    }
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Containername und verschachtelte Beutel – Skriptklasse

**Parameter und Ablauf:**

- GetSerial ermöglicht backpack; Die Prüfung auf Null verhindert eine zufällige Bodenauswahl. AddObject speichert ID als search_bag. true umfasst verschachtelte Beutel. GetFoundItems speichert ein separates Array; IsObjectExists prüft alle ID erneut.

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
        var bag = UO.GetSerial("backpack");
        if (Truth(bag != "0x00000000"))
        {
            UO.AddObject("search_bag", bag);
            UO.FindTypeEx(0x0EED, -1, "search_bag", true);
            var items = UO.GetFoundItems();
            foreach (var item in items)
            {
                if (Truth(UO.IsObjectExists(item)))
                {
                    UO.Print(Hex(item));
                }
            }
        }

        return null;
    }

    string Hex(object? value) => Convert.ToInt64(value).ToString("X");
    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
