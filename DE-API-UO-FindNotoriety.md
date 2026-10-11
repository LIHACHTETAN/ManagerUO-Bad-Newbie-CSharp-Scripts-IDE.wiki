[Українська](API-UO-FindNotoriety) · [Русский](RU-API-UO-FindNotoriety) · [English](EN-API-UO-FindNotoriety) · [Deutsch](DE-API-UO-FindNotoriety) · [Français](FR-API-UO-FindNotoriety) · [Italiano](IT-API-UO-FindNotoriety) · [Español](ES-API-UO-FindNotoriety) · [繁體中文](ZH-TW-API-UO-FindNotoriety) · [日本語](JA-API-UO-FindNotoriety) · [한국어](KO-API-UO-FindNotoriety)

# UO.FindNotoriety

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
dynamic UO.FindNotoriety(object? arg0, object? arg1);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5);
dynamic UO.FindNotoriety(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6);
```

Sucht nacheinander nach einem anderen mobile body/type und erlaubt Bekanntheit. Geeignet, wenn Sie einen bestimmten Charakter mit der richtigen Einstellung benötigen; Mit erweiterten Formen können Sie Radius, Höhe und hue einschränken. Hierbei handelt es sich lediglich um eine Objektauswahl, nicht um einen Angriff.

## Parameter

- `type` – Ein numerischer Textkörper graphic oder eine Hexadezimalzeichenfolge; nicht serial, nicht type des getragenen Artikels und nicht des Arrays. 0x0190 (400) – männlicher Mensch, 0x0191 (401) – weiblicher Mensch; Dabei handelt es sich um unterschiedliche Präzisionsfilter. Die beiden body erfordern separate Aufrufe oder GetMobiles mit einer Maske. -1 oder 0xFFFF – jeder Körper.
- `notoriety` – Beziehungsstatus zum vom Server empfangenen Charakter: 0 – unbekannt, 1 – unschuldig, 2 – Verbündeter, 3 – grau, 4 – kriminell, 5 – Feind, 6 – Mörder, 7 – Unverwundbar. Die Zahl bedeutet einen Status; „5|6“ oder eine Reihe von Zahlen – eine der oben genannten. Es liegt nicht an der Farbe der Kleidung oder der Klasse. Eine negative Zahl (normalerweise -1), 0xFFFF, „beliebig“, eine leere Zeichenfolge oder ein leeres Array deaktiviert diesen Filter separat. Eine ungültige Zeichenfolge ohne gültige Zahlen findet niemanden. Die Reihenfolge der Status legt keine Priorität fest. Der 5-Filter wählt den Feind aus, anstatt automatisch ein beliebiges NPC/Monster auszuwählen. Die tatsächlichen Werte hängen vom Server ab. Mehrere Werte werden als OR kombiniert: die Zahl 5, die Zeichenfolge „5|6“ oder ein flaches Array aus Zahlen/numerischen Zeichenfolgen. Sie können flache Arrays und einzelne Argumente mischen. Die Reihenfolge der Werte legt keine Priorität fest. Nicht numerische Token sind ausgeschlossen; Eine völlig fehlerhafte Maske findet nichts. Verschachtelte Arrays sind keine Zahlen und werden als ungültige Elemente ignoriert; Mehrdimensionale Masken werden nicht unterstützt. Merkmal der numerischen Form mit zwei Argumenten: Nur ein negativer Code deaktiviert den Filter, der numerische 0xFFFF gilt als wörtlicher Code und findet normalerweise niemanden.
- `distance` – Horizontaler Radius in Zellen einschließlich: 5 ermöglicht den Abstand 0..5. Der Abstand beträgt max(abs(dx),abs(dy)), daher ist die angrenzende Diagonale ebenfalls 1. Standardmäßig oder wenn die Zahl negativ ist, wird UO.FindDistance() anstelle einer unbegrenzten Suche verwendet. 0 verlässt dieselbe X/Y-Zelle. Nicht die Länge der Strecke; Hindernisse und Böden werden von diesem Parameter nicht überprüft.
- `nearest` - false/0 Standard: erster Treffer in der weltweiten Aufzählungsreihenfolge, keine Garantie für den nächsten oder kleineren ID. true/1: am nächsten, wenn gleich, kleiner serial.
- `maxZ` – Maximale Bauchmuskeln (Z des Ziels – Z des eigenen Charakters), einschließlich, in Welt-Z-Einheiten. Dabei handelt es sich nicht um die Anzahl der Stockwerke oder X/Y-Zellen. maxZ=4 mit Z-Spieler 10 erlaubt Z-Ziel 6..14; 0 erfordert genau die gleiche Höhe. Standardmäßig/für eine negative Zahl wird UO.FindVertical() verwendet. Auf der Treppe kann ein gleiches Z das gewünschte Ziel eliminieren. Selbst ein kleiner Unterschied in Z beweist nicht die Zugänglichkeit des Bodens.
- `color` – Farbton von mobile selbst: int oder numerische/hexadezimale Zeichenfolge. Negative Zahl (standardmäßig -1) und 0xFFFF – jedes hue; 0 ist genau hue 0 und kein beliebiger Wert. Nicht die Farbe des Berühmtheitsstreifens oder der Farbton der Kleidung. Dieser Parameter überprüft nicht die Farbe des getragenen Artikels.
- `container` – Standardmäßig nicht vorhanden: Welt. Wenn angegeben, sind ground/"ground"/UO.Ground(), die Zahlen 0/1 und -1/"my" als kompatible Weltbezeichnungen in diesem bestimmten Befehl akzeptabel. Ein expliziter serial-Container oder „backpack“ gibt 0 zurück: Es befinden sich keine Mobiltelefone im Container. Fügt keine Suche nach Dingen hinzu.

## Rückgabewert

int - serial des ausgewählten mobile oder 0, wenn es kein passendes gibt. Dies ist ID, nicht graphic/type, die Anzahl der gefundenen Objekte oder true/false: verwenden Sie if (found != 0) { ... }, not found == true. Ein gefundenes ID kann an UO.AddObject, UO.Attack oder UO.Follow übergeben werden, allerdings wird jede Spielaktion separat aufgerufen.

## Verhalten

- Die Suche liest nur Mobiltelefone, die bereits vom Client heruntergeladen wurden; Vernichtete Datensätze und Ignore sind ausgeschlossen. Der Aufruf selbst öffnet kein Ziel, greift nicht an, geht nicht zum Ziel und fordert keine Remote-Objekte vom Server an.
- Die Entfernung ist geometrisch max(abs(dx),abs(dy)), nicht die Routenlänge. Die Nähe garantiert nicht das Fehlen einer Wand oder die Zugänglichkeit einer anderen Etage. Der Zustand kann sich bei der Rückgabe ändern.
- Leben, Tarnung und Sichtlinie werden nicht automatisch überprüft. Wenn sie wichtig sind, verwenden Sie GetMobiles mit aliveOnly/visibleOnly oder Ihre eigenen Schecks. Wenn ein Server den Status „Feind“ hat, ist kein NPC berechtigt.
- Von 2 bis 7 Argumenten. Um maxZ zu übertragen, müssen Sie die vorherige Entfernung und den nächsten Abstand angeben. Für mehrfache Bekanntheit in diesem Befehl verwenden Sie eine einzelne Maske „5|6“ oder ein flaches Array im zweiten Argument; Das dritte Argument ist die Distanz, nicht der zweite Status.
- Ein wichtiger Unterschied in der Form: zwei Argumente mit NUMERIC Notoriety Call Bridge.FindNotoriety, wobei das alte FindItem/FindCount/GetFoundItems verworfen und alle Übereinstimmungen aufgezeichnet werden. Zwei STRING/ARARY-Argumente sowie alle Formen mit 3..7-Argumenten geben nur ID zurück und behalten die gleichen Find*-Felder bei. Lesen Sie FindCount nicht als Ergebnis einer erweiterten Abfrage.
- Alle Formen schließen self und Ignore aus, verwenden Sie die Grenze Z; Live-/sichtbare Filter und keine Sichtlinie. Keine Übereinstimmungen geben 0 zurück. Unlesbares type/distance/maxZ/color führt zu einem Konvertierungsfehler.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. Zählen Sie Männer und Frauen mit dem Ruf eines Feindes – direktes Drehbuch

**Parameter und Ablauf:**

- 0x0190 (400) ist ein männlicher menschlicher Körper, 0x0191 (401) ist ein weiblicher menschlicher Körper. 5 – Feind. Jeder Anruf erhält EIN body; Die Zeichenfolge 0x0190|0x0191 wird an dieser Position nicht unterstützt. Es werden die aktuellen FindDistance/FindVertical verwendet.
- Nach dem zweiten Aufruf beziehen sich FindItem/FindCount/GetFoundItems nur auf weibliche Körper; die erste Menge wird in menCount gespeichert. Der zurückgegebene Mann/die zurückgegebene Frau ist der erste serial oder 0, nicht die Nummer. NPC mit solchen Körpern können ebenfalls in das Ergebnis einbezogen werden; Geister und andere Rassen sind in diesen beiden body nicht enthalten.

```csharp
var man = UO.FindNotoriety(0x0190, 5);
var menCount = UO.FindCount();
var woman = UO.FindNotoriety(0x0191, 5);
var womenCount = UO.FindCount();
UO.Print("Male humans: " + Convert.ToString(menCount));
UO.Print("Female humans: " + Convert.ToString(womenCount));
UO.Print("Total humans: " + Convert.ToString(menCount + womenCount));
```

### 2. Der nächstgelegene von zwei höhenbegrenzten Status – Skriptfunktion

**Parameter und Ablauf:**

- -1 im ersten Parameter – beliebiger Körper; -1 im sechsten - beliebiges hue. ground – Frieden. FindCount wurde seit diesem Formular nicht aktualisiert; Verwendung gefunden.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    var found = UO.FindNotoriety(-1, "5|6", 12, true, 4, -1, "ground");
    if (Truth(found != 0))
    {
        UO.AddObject("near_enemy", found);
    }

    return null;
}

bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
```

### 3. Array von Status im zweiten Parameter – Szenarioklasse

**Parameter und Ablauf:**

- Das Array enthält zwei Codes. Fehlende Endargumente bedeuten den aktuellen Radius/Z, den nächsten=false und jeden hue. Dies ist nicht der Eintrag UO.FindNotoriety(type,5,6): dort wäre 6 der Radius.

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
        dynamic[] allowed = new dynamic[checked((int)(1) + 1)];
        allowed[0] = 5;
        allowed[1] = 6;
        var found = UO.FindNotoriety(0x0191, allowed);
        if (Truth(found != 0))
        {
            UO.AddObject("allowed_mobile", found);
            UO.Print("Selected ID: " + Convert.ToString(found));
        }

        return null;
    }

    bool Truth(object? value) => value is bool flag ? flag : value is string text ? !string.IsNullOrEmpty(text) : value != null && Convert.ToDouble(value) != 0;
}
```
