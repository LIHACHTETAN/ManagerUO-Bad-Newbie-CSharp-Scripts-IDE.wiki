[Українська](API-UO-FindType) · [Русский](RU-API-UO-FindType) · [English](EN-API-UO-FindType) · [Deutsch](DE-API-UO-FindType) · [Français](FR-API-UO-FindType) · [Italiano](IT-API-UO-FindType) · [Español](ES-API-UO-FindType) · [繁體中文](ZH-TW-API-UO-FindType) · [日本語](JA-API-UO-FindType) · [한국어](KO-API-UO-FindType)

# UO.FindType

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
string UO.FindType(object? arg0);
string UO.FindType(object? arg0, object? arg1);
string UO.FindType(object? arg0, object? arg1, object? arg2);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12);
string UO.FindType(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7, object? arg8, object? arg9, object? arg10, object? arg11, object? arg12, object? arg13);
```

Sucht nach Elementen und Charakteren, die bereits vom Client heruntergeladen wurden. Sie können nach Typ, Farbe, Behälter, Entfernung und zusätzlichen Filtern suchen. Das Ergebnis ist der Hex-String serial des ausgewählten Objekts; Eine leere Zeichenfolge bedeutet keine Übereinstimmung. Das Team selbst öffnet keine Container, hebt keinen Gegenstand auf und greift das gefundene Ziel nicht an.

## Parameter

- `type` – Ein graphic-Element oder body-Zeichen: Ganzzahl oder Zahlenzeichenfolge. 0x0EED - Gold; 0x0190 (400) – männlicher Mensch; 0x0191 (401) – weiblicher Mensch. Ein type 0x0190 beinhaltet nicht 0x0191. Um Charaktere beider Geschlechter aufzulisten, verwenden Sie GetMobiles mit body="0x0190|0x0191"; die Maske wird nicht an dieses einzelne Argument FindType übergeben. Ein negativer Wert oder 0xFFFF löscht den Typfilter.
- `color` – Farbton/Farbe: Ganzzahl oder Zahlenfolge. -1 oder 0xFFFF bedeutet jede Farbe; 0 – speziell hue 0. Merkmal des Formulars mit zwei Argumenten: Die Zeilen „ground“, „backpack“, „my“ an zweiter Stelle wählen den Suchbereich anstelle der Farbe aus. „my“ ermöglicht die Umgehung beladener Untercontainer.
- `container` – Suchbereich: „ground“ – die Welt, „backpack“ – die oberste Ebene Ihres Rucksacks, „my“ – ein Rucksack mit beladenen Unterbehältern in Kurzform; Sie können auch serial des Containers oder den gespeicherten Namen des Objekts übergeben. Container öffnen sich nicht automatisch. Die erweiterten Formen 7–14 der Argumente iterieren über den direkten Inhalt des angegebenen Containers und haben kein rekursives Flag.
- `range` – Das vierte Argument der Vier-Argument-Form: Abstand in Zellen. Ein negativer Wert verwendet die allgemeine Einstellung FindDistance; 0 hinterlässt nur Übereinstimmungen in derselben Zelle. Für einen Artikel in einem Container wird die Position des Containers in der Welt berücksichtigt.
- `distance` – Abstand in Zellen an Position 4 in Form von fünf Argumenten. -1 verwendet FindDistance; Die Zahl 0 und höher legt einen expliziten Grenzwert fest. Dies ist der Suchradius, nicht die Länge der Route.
- `recursive` – NUR das fünfte Argument der Form von fünf Argumenten: 1/true – sucht auch in geladenen Untercontainern, 0/false – nur die oberste Ebene. Das ist keine Berühmtheit. Durch den Wechsel zur Form mit sechs Argumenten ändert sich die Bedeutung der Position 5.
- `notoriety` – Position von 5 in den Argumentformen 6–14. Ruf des Charakters: 0 unbekannt, 1 unschuldig, 2 Verbündeter, 3 angreifbar, 4 kriminell, 5 Feind, 6 Mörder, 7 unverwundbar. Sie können eine Zahl, die Zeichenfolge „3|6“ oder ein Array von Werten übergeben. -1, 0xFFFF oder „any“ deaktiviert den Filter. Wenn der Filter aktiv ist, werden Elemente ausgeschlossen: Sie haben keinen Bekanntheitsgrad.
- `nearest` – Position 6: 1/true – wählen Sie das am nächsten geeignete Zeichen aus und in der erweiterten Form 7–14 – den am nächsten liegenden Kandidaten eines beliebigen zulässigen Typs; wenn der Abstand gleich ist, wird serial verwendet. 0/false behält die Suchreihenfolge bei. Im Formular mit sechs Argumenten wird bei der Suche nach Artikeln die normale Artikelsuchreihenfolge verwendet.
- `maxZ` - Position 7: maximale absolute Z-Höhendifferenz mit eigenem Zeichen. 0 – gleiche Höhe; -1 benötigt FindVertical. Bei Gegenständen innerhalb eines Containers wird die Höhe des Containers überprüft. Dies ist keine Etagennummer.
- `mobileOnly` – Position 8: 1/true – nur Charaktere und Mobs belassen; 0/false – auch Elemente zulassen. Wenn es kein Argument gibt, false.
- `itemOnly` – Position 9: 1/true – nur Objekte belassen; 0/false – auch Zeichen zulassen. Falls fehlend, false. Gleichzeitiges mobileOnly=true und itemOnly=true ergibt ein leeres Ergebnis.
- `includeIgnored` – Position 10: 1/true – Objekte von IgnoreList zulassen; 0/false – schließen Sie sie aus. Der Standardwert ist false. Der Befehl IgnoreList selbst ändert sich nicht.
- `includeSelf` – Position 11: 1/true – erlauben Sie Ihren eigenen Charakter unter den Kandidaten mobile; 0/false – ausschließen. Der Standardwert ist false. Betrifft keine Gegenstände.
- `aliveOnly` – Position 12: 1/true – tote Zeichen ausschließen; 0/false – beide Zustände zulassen. Der Standardwert ist false. Dieser Filter prüft nicht den Zustand des Artikels.
- `visibleOnly` – Position 13: 1/true – positive Prüfung erforderlich IsVisible; 0/false – nicht verwenden. Der Standardwert ist false. Der Befehl funktioniert weiterhin nur mit Objekten, die dem Client bekannt sind.
- `nameMask` – Position 14: Textteil des Namens, Groß- und Kleinschreibung wird nicht beachtet. Die Zeichenfolge „orc|troll“ ermöglicht eine der beiden Übereinstimmungen; Trennzeichen können auch Kommas und Semikolons sein. Eine leere Zeichenfolge, „any“ oder „-1“, entfernt den Filter. Dies ist eine Teilzeichenfolgensuche, kein regulärer Ausdruck oder eine Maske mit *. Fehlt das Argument, ist der Filter deaktiviert.

## Rückgabewert

string: Zum Beispiel „0x40001234“. Wenn nichts gefunden wird - „“. Überprüfen Sie das Ergebnis, indem Sie es mit einer leeren Zeichenfolge vergleichen. Verwechseln Sie es nicht mit der Anzahl der gefundenen Objekte oder der Anzahl der Schritte zu ihnen.

## Verhalten

- Es gibt Formen mit den Argumenten 1–14, aber dies ist keine lange Signatur mit willkürlich weggelassenen Parametern. Wählen Sie die genaue Syntaxzeile aus. Argumente werden positionell übergeben.
- Die Formulare 1–5 verwenden die normale Suche und aktualisieren FindItem/FindCount/ die Ergebnisliste. Verwenden Sie für die Formen 6–14 die zurückgegebene Zeichenfolge direkt: Die Zeichenfilterung erfolgt auf separate Weise und verspricht nicht, diese gemeinsamen Werte zu aktualisieren.
- Bei Kurzformen erfolgt die Suche standardmäßig in der Welt, beliebiger Farbe, Abstand FindDistance, ohne Rekursion. Die Zeichenfolge „my“ ist eine spezielle Kurzform für einen Rucksack mit Untercontainern.
- Das Formular mit sechs Argumenten sucht zunächst nach einem passenden Zeichen; In Ermangelung eines Bekanntheitsfilters und eines geeigneten Charakters ist die Suche nach Objekten möglich. Die Formen 7–14 kombinieren aufgelöste Kandidaten und wenden zusätzliche Filter an.
- Besonders wichtig ist die Änderung der Anzahl der Argumente von fünf auf sechs: Rekursiv wird durch Notorietät ersetzt und am nächsten wird das sechste Argument. Der Wert 1 an Position 5 bedeutet dann unschuldige, nicht rekursive Durchquerung.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Finden Sie Gold in der obersten Ebene des Rucksacks und verarbeiten Sie das fehlende Ergebnis – direktes Skript

**Parameter und Ablauf:**

- 1: type=0x0EED – auf der Suche nach Gold.
- 2: Farbe=-1 – jedes hue.
- 3: container="backpack" – nur der direkte Inhalt Ihres Rucksacks.
- Gold erhält die Zeichenfolge serial. Der Gold=""-Check trennt den fehlenden Artikel vom gefundenen Artikel. Info(Gold) zeigt Informationen an; Das Gold bewegt sich nicht.

```csharp
var gold = UO.FindType(0x0EED, -1, "backpack");
if (Truth(gold == ""))
{
    UO.Print("Gold was not found in the loaded backpack");
}
else
{
    UO.Print("Gold serial: " + gold);
    UO.Info(gold);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 2. Rekursive Suche nach einem Artikel in beladenen Rucksacktaschen – Skriptfunktion

**Parameter und Ablauf:**

- 1: wantedType enthält graphic 0x0EED.
- 2: -1 entfernt den Farbfilter.
- 3: „backpack“ wählt den Root-Container aus.
- 4: -1 verwendet den aktuellen FindDistance.
- 5: rekursiv=1 ermöglicht das Durchqueren von Untercontainern; Dies ist eine Form mit fünf Argumenten. Der Inhalt einer geschlossenen Tasche, die der Server noch nicht gesendet hat, wird auf diese Weise nicht geladen.
- AddObject speichert das gefundene serial erst nach Überprüfung des Ergebnisses unter dem Namenfound_gold.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var recursive = 1;
    var found = UO.FindType(wantedType, -1, "backpack", -1, recursive);
    if (Truth(found != ""))
    {
        UO.AddObject("found_gold", found);
        UO.Print("Saved object: " + found);
    }
    else
    {
        UO.Print("No matching item in loaded containers");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Finden Sie den nächstgelegenen Charakter mit einem von zwei Rufen – Szenarioklasse

**Parameter und Ablauf:**

- 1: body=-1 erlaubt jedes body.
- 2: color=-1 erlaubt jede Farbe.
- 3: „ground“ bedeutet geladene Weltobjekte.
- 4: radius=10 begrenzt den Abstand auf zehn Zellen.
- 5: Ruf="3|6" – angreifbar oder Mörder. Es ist bekannt, nicht rekursiv.
- 6: nächstgelegene=1 fordert Sie auf, das nächstgelegene auszuwählen. Der Reputationsfilter schließt Elemente aus. Das Beispiel zeigt nur Informationen an und greift das Ziel nicht an.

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
        var body = -1;
        var radius = 10;
        var reputation = "3|6";
        var nearest = 1;
        var found = UO.FindType(body, -1, "ground", radius, reputation, nearest);
        if (Truth(found != ""))
        {
            UO.Print("Matching mobile: " + found);
            UO.Info(found);
        }
        else
        {
            UO.Print("No matching mobile within the radius");
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```

### 4. Alle vierzehn Parameter: ein live sichtbarer Mob mit passendem Namen – direktes Skript

**Parameter und Ablauf:**

- 1 body=-1 und 2 hue=-1 schränken Typ und Farbe nicht ein.
- 3 Scope="ground" – Suche in der Welt; 4 Radius=5 – nicht weiter als fünf Zellen.
- 5 Ruf=-1 erlaubt jede Berühmtheit; 6 near=1 wählt den nächstgelegenen aus.
- 7 maxZ=16 ermöglicht absolute Höhenunterschiede von bis zu 16 Einheiten.
- 8 mobileOnly=1 schließt Elemente aus; 9 itemOnly=0 verbietet keine Mobs.
- 10 includeIgnored=0 behält die Wirkung von IgnoreList.
- 11 includeSelf=0 schließt deinen Charakter aus.
- 12 aliveOnly=1 und 13 visibleOnly=1 lassen sichtbare Kandidaten am Leben.
- 14 name="orc|troll" erfordert die Teilzeichenfolge orc oder troll in einem Namen, der dem Client bereits bekannt ist. Alle Filter müssen gleichzeitig ausgeführt werden.

```csharp
var body = -1;
var hue = -1;
var scope = "ground";
var radius = 5;
var reputation = -1;
var nearest = 1;
var maxZ = 16;
var mobileOnly = 1;
var itemOnly = 0;
var includeIgnored = 0;
var includeSelf = 0;
var aliveOnly = 1;
var visibleOnly = 1;
var names = "orc|troll";
var found = UO.FindType(body, hue, scope, radius, reputation, nearest, maxZ, mobileOnly, itemOnly, includeIgnored, includeSelf, aliveOnly, visibleOnly, names);
if (Truth(found == ""))
{
    UO.Print("No loaded mobile satisfies every filter");
}
else
{
    UO.Print("Selected serial: " + found);
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 5. Kurzform der Rucksacksuche – Skriptfunktion

**Parameter und Ablauf:**

- 1 wantedType=0x0EED ist Gold.
- 2 „my“ ist eine spezielle Zeichenfolge mit zwei Argumenten: Wählt einen Rucksack aus, enthält Rekursion und eine beliebige Farbe. Hier ist das zweite Argument nicht hue.
- Für die oberste Ebene übergeben Sie statt „my“ „backpack“; für die Welt - „ground“. Die Zahl an zweiter Stelle hingegen ist ein Farbfilter.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var wantedType = 0x0EED;
    var found = UO.FindType(wantedType, "my");
    if (Truth(found != ""))
    {
        UO.Print("Found in backpack or a loaded subcontainer: " + found);
    }
    else
    {
        UO.Print("Nothing found");
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```
