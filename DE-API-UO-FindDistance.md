[Українська](API-UO-FindDistance) · [Русский](RU-API-UO-FindDistance) · [English](EN-API-UO-FindDistance) · [Deutsch](DE-API-UO-FindDistance) · [Français](FR-API-UO-FindDistance) · [Italiano](IT-API-UO-FindDistance) · [Español](ES-API-UO-FindDistance) · [繁體中文](ZH-TW-API-UO-FindDistance) · [日本語](JA-API-UO-FindDistance) · [한국어](KO-API-UO-FindDistance)

# UO.FindDistance

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
int UO.FindDistance();
void UO.FindDistance(object? arg0);
```

Liest oder ändert den standardmäßigen horizontalen Suchradius.

## Parameter

- `value` – Optional int. Ohne Argument - Lesen; Wert – Einstellung. Der Wert ist auf den Bereich 0..255 begrenzt; das Negative wird zu 0 und nicht zu „No-Limit“. In der neuen Laufzeit: 18; Der wiederhergestellte Zustand kann einen anderen Wert enthalten. Die Bruchzahl wird auf Null gekürzt; Numerische Zeichenfolgen double/0x sind ebenfalls akzeptabel. Verwenden Sie int, um eine implizite Konvertierung zu vermeiden.

## Rückgabewert

Ohne Argumente: int ist die aktuelle Grenze (Entfernung in Zellen), nicht gefunden ID, Anzahl der Objekte oder bool. 0 bedeutet Nullgrenze, nicht Ausfall. Mit Wert: void – kein Wert; Dies ist nicht true/false oder die alte Einstellung. Lesen Sie nach der Installation FindDistance(), um den gespeicherten Wert herauszufinden.

## Verhalten

- Abstand: max(abs(dx), abs(dy)) vom aktuellen Referenzpunkt des Client-Bereichs; ein diagonales Quadrat zählt als eins. Der Rand ist aktiviert. Für 0 sind nur Objekte auf demselben X/Y geeignet. Beim Bewegen von Mobilgeräten berücksichtigt die Entfernung die endgültige Position der Stufenreihe.
- Die Einstellung wird in der Laufzeit des aktuellen Skripts gespeichert; Seine Prozeduren verwenden einen einzelnen Wert. Unabhängige Laufzeiten haben separate Einstellungen. Lesen und Schreiben lösen keine Suche aus, löschen FindItem/FindCount/GetFoundItems, senden kein Paket, verschieben kein Zeichen und laden keine entfernten Objekte.
- FindTypeEx und FindTypesArrayEx verwenden diese Grenzen bei der Suche am Boden, jedoch nicht im Container. Die restlichen Filter sind type, hue, Ignore und das Vorhandensein eines geladenen Objekts. FindAtCoord ignoriert beide Grenzwerte. In erweiterten Befehlen kann expliziter Abstand/maxZ Einstellungen überschreiben; -1 bedeutet in solchen Parametern, die Einstellung zu übernehmen, im Gegensatz dazu, die Einstellung selbst auf -1 zu setzen. FindList filtert auch Z bei der Suche nach Containern; Die angegebene Containerausnahme gilt nicht für ihn.
- Speichern Sie den Wert vor der vorübergehenden Suche und stellen Sie ihn auf „Endgültig“ wieder her. Die Installation wird nicht automatisch abgebrochen. Funktioniert schließlich bei normaler Fertigstellung und einem abgefangenen Skriptfehler; Der Not-Aus-Schalter kann nicht als Reinigungsmechanismus verwendet werden.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Lesen, Festlegen und Bereichsbegrenzung – Direktes Skript

**Parameter und Ablauf:**

- previous speichert die aktuelle Einstellung. value:=5 legt den normalen Grenzwert fest; 1000 zeigt die Grenze zu 255. Print liest das Ergebnis als separaten Aufruf ohne Argument. Stellt endlich das vorherige wieder her.

```csharp
var previous = UO.FindDistance();
try
{
    UO.FindDistance(5);
    UO.Print(Convert.ToString(UO.FindDistance()));
    UO.FindDistance(1000);
    UO.Print(Convert.ToString(UO.FindDistance()));
}
finally
{
    UO.FindDistance(previous);
}
```

### 2. Temporäre Bodensuche – Skriptfunktion

**Parameter und Ablauf:**

- previous speichert die Einstellung des aufrufenden Codes. 5 ändert nur FindDistance; die zweite Grenze bleibt gleich. 0x0EED – goldene Grafiken, -1 – jedes hue, Container=-1 – Welt, false – ohne Containerrekursion. id - eins serial; != 0 prüft die Verfügbarkeit. FindCount zählt ganze Objekte/Stapel. Stellt schließlich die Einstellung wieder her, nicht die Ergebnisliste.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var previous = UO.FindDistance();
    try
    {
        UO.FindDistance(5);
        var id = UO.FindTypeEx(0x0EED, -1, -1, false);
        if (Truth(id != 0))
        {
            UO.Print(Hex(id) + ":" + Convert.ToString(UO.FindCount()));
        }
        else
        {
            UO.Print("0");
        }
    }
    finally
    {
        UO.FindDistance(previous);
    }

    return null;
}

string Hex(object? value) => Convert.ToInt64(value).ToString("X");
bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Vollständige Funktion CountGroundInRange – Skriptklasse

**Parameter und Ablauf:**

- CountGroundInRange(graphic, Radius, Höhe) speichert beide Grenzen, setzt Radius=5 und Höhe=10, sucht nach graphic=0x0EED und gibt FindCount() zurück. Ein Stapel wird als ein Objekt betrachtet. Die vollständige Funktion ist nach Main angegeben. Stellt endlich beide Limits wieder her, auch wenn das Verlassen per Return erfolgt; Das Suchergebnis bleibt verfügbar.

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
        var count = CountGroundInRange(0x0EED, 5, 10);
        UO.Print(Convert.ToString(count));
        return null;
    }

    dynamic CountGroundInRange(dynamic graphic, dynamic radius, dynamic height)
    {
        var oldDistance = UO.FindDistance();
        var oldVertical = UO.FindVertical();
        try
        {
            UO.FindDistance(radius);
            UO.FindVertical(height);
            UO.FindTypeEx(graphic, -1, -1, false);
            return UO.FindCount();
        }
        finally
        {
            UO.FindDistance(oldDistance);
            UO.FindVertical(oldVertical);
        }
    }
}
```
