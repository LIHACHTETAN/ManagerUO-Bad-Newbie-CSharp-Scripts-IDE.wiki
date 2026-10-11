[Українська](API-UO-MassPriceMove) · [Русский](RU-API-UO-MassPriceMove) · [English](EN-API-UO-MassPriceMove) · [Deutsch](DE-API-UO-MassPriceMove) · [Français](FR-API-UO-MassPriceMove) · [Italiano](IT-API-UO-MassPriceMove) · [Español](ES-API-UO-MassPriceMove) · [繁體中文](ZH-TW-API-UO-MassPriceMove) · [日本語](JA-API-UO-MassPriceMove) · [한국어](KO-API-UO-MassPriceMove)

# UO.MassPriceMove

[Home](DE-Home) · [C#](DE-CSharp-Language-Manual) · [IDE](DE-CSharp-IDE) · [UO API](DE-UO-API-by-Topic) · [A–Z](DE-Runtime-API-Alphabetical-Index) · [Beispiele](DE-Examples-and-Recipes) · [Sprachen](DE-Languages)

## C#-Signaturen

```csharp
void UO.MassPriceMove();
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4);
void UO.MassPriceMove(object? arg0, object? arg1, object? arg2, object? arg3, object? arg4, object? arg5, object? arg6, object? arg7);
```

Ermöglicht die Massenübertragung von Artikeln eines TYPE mit automatischer Preisauszeichnung im Bestand Ihres Lieferanten. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird vollständig übertragen und gilt als ein Artikel; Nach seiner Preisanfrage antwortet der Kunde und setzt die Warteschlange erst dann fort.

## Parameter

- `delay` – Der erste Parameter ist die Verzögerung zwischen Übertragungsanforderungen in Millisekunden, eine Ganzzahl von 0 bis 2147483647. 350 bedeutet 0,35 Sekunden. Mit 0 wird pro Spielframe nicht mehr als ein nächster Carry gesendet. Zu GrabDelay wird keine Verzögerung hinzugefügt. Ein negativer Wert deaktiviert den Modus und löscht die Warteschlange. zum Ausschalten ist eine eindeutige UO.MassPriceMove()-Notation zu bevorzugen.
- `quantity` – Der zweite Parameter ist das TOTAL-Limit einzelner Artikel (Artikel), einschließlich der ersten manuellen Übertragung. Ein Stapel gilt als ein Artikel, unabhängig von der Menge darin. 50 bedeutet bis zu 50 ganze Stapel oder 50 einzelne Artikel. Der Stapel wird bei diesem Limit NICHT geteilt. 0 – alle passenden Artikel. Negative Werte sind nicht zulässig.
- `type` – Der dritte Parameter ist der Artikeltypcode (Grafik/Typ), die Ganzzahl 0..65535, zum Beispiel 0x0EED oder die Zeichenfolge „0x0EED“ für Gold. Dies ist NICHT serial/ID und NICHT der Name AddObject. 0 bestimmt den Typ durch die erste manuelle Übertragung. Bei einem expliziten Typ wird die Warteschlange durch Ziehen eines anderen Typs nicht aktiviert; Der Modus wartet weiterhin auf ein passendes Element.
- `price` – Der vierte erforderliche Parameter ist der Gesamtpreis 0..2147483647 für jeden angezeigten vollständigen Artikel/Stapel. 0 bedeutet frei, kein Herunterfahren. Negativer Preis wird abgelehnt.
- `destination` – Der fünfte optionale Parameter ist serial oder der gespeicherte Name des Containers im Inventar Ihres Anbieters. Bei Fehlen wird es aus dem manuellen Reset übernommen. Von einem gewöhnlichen Rucksack, einer Truhe am Boden und dem Ziel=0 wird hier abgewichen: Es ist unmöglich, einen Preis am Boden festzulegen.
- `x` – Sechster Parameter – X im Vendor-Container: -1 oder 65535 für automatische Platzierung, andernfalls 0..65535. Wird nur zusammen mit Y und Z angezeigt.
- `y` – Siebter Parameter – Y im Vendor-Container: -1/65535 für automatische Platzierung, andernfalls 0..65535. Wird nur zusammen mit X und Z angegeben.
- `z` – Der achte Parameter ist die Höhe -128..127, innerhalb des Containers normalerweise 0. Ohne explizites X/Y/Z werden mit einem gegebenen Ziel -1,-1,0 verwendet; Beim manuellen Zuweisen wird der Reset-Speicherort übernommen.

## Rückgabewert

void: kein Wert. Durch Aktivieren von MassPriceMove wird die manuelle Probenwartezeit aktiviert. Übertragungs- und Preisnachrichten weisen auf eingereichte Anfragen hin und stellen keine Garantie für die Serverakzeptanz dar.

## Verhalten

- Formulare mit den Argumenten 0, 4, 5 oder 8. Genaue Reihenfolge: Verzögerung, Menge, type, Preis, Ziel, x, y, z. Partielle Koordinatentripel werden nicht unterstützt.
- Rufen Sie zuerst den Befehl auf, heben Sie dann das gesamte entsprechende Element auf und ziehen Sie es. Geben Sie 0 ein und merken Sie sich TYPE; Ein expliziter Typ überspringt manuelle Umbrüche anderer Typen. Als Quelle wird immer das erste passende Element übernommen.
- Die Menge beinhaltet den ersten manuellen Artikel. 50 bedeutet 50 volle Stapel von 100, nicht 50 Einheiten vom Stapel. 0 – alle geeigneten geraden Gegenstände. Die Farbe wird nicht gefiltert und verschachtelte Container werden nicht erweitert.
- Es gelten die AllPrice-Preisanfrageerkennungsregeln, einschließlich ASCII/Unicode und 10-Sekunden-Wartezeit. Pausenverzögerung – Mindestintervall: Ein langsamer Server erhöht es, um die Preise nicht zu verwirren.
- Der allgemeine Modus AllPrice muss nicht aktiviert werden. Der Preis dieser Operation hat Vorrang vor AllPrice. Das Ändern des Preises AllPrice oder das manuelle Übertragen zusätzlicher Artikel während der Warteschlange wird nicht empfohlen: Eine unbekannte Antwort oder ein Serverausfall unterbricht die Warteschlange.
- MassPriceMove() schaltet die aktuelle Übertragungswarteschlange ab und bricht die ausstehende Preisantwort ab; das allgemeine AllPrice, sofern es separat aktiviert wurde, bleibt erhalten. TerminateAll() schaltet beide Modi aus. Dies ist eine Warteschlange, die mit MassMove gemeinsam ist: Die neue Aktivierung ersetzt die alte.
- Wird die Preisanfrage nicht erkannt, verlässt der Befehl den Dialog zur manuellen Eingabe und stoppt weitere Übertragungen. Serverausfall, Tod, Kartenänderung und nicht verfügbare Gegenstände/Container funktionieren ebenfalls nicht mehr.
- Wiederholtes korrektes Aufrufen desselben Befehls, während der Modus noch auf das erste Ziehen mit der Maus wartet, schaltet das Warten ab: Deaktivieren MassMove/MassPriceMove erscheint direkt im Spielfenster. Beim nächsten Anruf wird der Modus wieder aktiviert. Verwenden Sie nach der ersten Übertragung das Formular ohne Argumente, um die verbleibende Warteschlange zu stoppen. Bereits gesendete Anfragen werden nicht zurückgesetzt.

## Eigenständige C#-Skripte

Jedes Beispiel kann als separate Datei `.csx` gespeichert und in IDE ausgeführt werden. Die `UO`-Objekt- und Wartefunktionen stellen den Host der aktuellen Spielsitzung bereit. Ersetzen Sie Demo-serial-Namen, Koordinaten und Adressen durch Ihre eigenen.

### 1. 50 Stapel mit Preis verschieben, Typ mit der Maus bestimmen – Direktskript

**Parameter und Ablauf:**

- Verzögerung=350 ms; Menge=50 der einzelnen Artikel, einschließlich des ersten manuellen Artikels; type=0 merkt sich das TYPE-Beispiel; Preis=125 für jeden gesamten Artikel.
- Ziel und Koordinaten fehlen: Ziehen Sie die Probe direkt in das Inventar Ihres Anbieters.
- Wenn die ursprünglichen Stapel 100 sind, werden maximal 50 volle Stapel übertragen. Jeder erhält nach der Serveranfrage einen Preis 125.

```csharp
UO.MassPriceMove(350, 50, 0, 125);
UO.Print("Drag one complete stack into your vendor bag");
```

### 2. Alle Artikel eines bekannten Typs in den ausgewählten Lieferantenbeutel – Skriptfunktion

**Parameter und Ablauf:**

- AddObject fordert Sie auf, eine Lieferantentasche auszuwählen und speichert sie als Vendor_bag. Dies ist das ID-Ziel; type bleibt Code 0x0F7A.
- Verzögerung=500, Menge=0 ohne Begrenzung, type=0x0F7A, Preis=250, Ziel=vendor_bag.
- X/Y/Z fehlt: -1,-1,0. Um eine Warteschlange zu starten, ziehen Sie manuell ein Element des entsprechenden Typs; Daraus wird der Originalbeutel ermittelt.

```csharp
return await RunScenarioAsync();
async Task<object?> RunScenarioAsync()
{
    UO.AddObject("vendor_bag");
    UO.MassPriceMove(500, 0, "0x0F7A", 250, "vendor_bag");
    UO.Print("Now drag one matching item from the source");
    return null;
}
```

### 3. Geben Sie alle acht Parameter und die Position innerhalb der Tasche an – Szenarioklasse

**Parameter und Ablauf:**

- Verzögerung=350 ms; Menge=10 volle Artikel; type=itemType=0x0EED; Preis=1000 für jeden vollen Stapel.
- Destination=vendorBag ist das echte ID der Taschen Ihres Lieferanten. Ersetzen Sie das Beispiel. Dies ist der fünfte Parameter, nicht der vierte.
- x=60, y=70 ist der Platz in dieser Tasche, z=0. Dies sind nicht die Koordinaten des Charakters auf der Karte.
- Nach dem Aufruf ziehen Sie das entsprechende Sample manuell per Drag & Drop aus der Quelle. Wenn der Server die Platzierung ablehnt, werden weitere Anfragen gestoppt.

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
        var itemType = "0x0EED";
        var vendorBag = "0x40005678";
        UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0);
        return null;
    }
}
```

### 4. Warteschlange abbrechen und ausstehende Preisantwort – direktes Skript

**Parameter und Ablauf:**

- Ohne Argumente deaktiviert der Befehl die allgemeine Massenübertragungswarteschlange und löscht die ausstehende Preisantwort.
- Bereits vom Server akzeptierte Preise und Überweisungen werden nicht zurückgesetzt. Um andere Vorgänge zu stoppen und AllPrice separat zu aktivieren, verwenden Sie UO.TerminateAll().

## Shop-Listen / Kauf- und Verkaufslisten

[Shop Listen / Kauf- und Verkaufslisten](DE-Shop-Lists)

```csharp
UO.MassPriceMove();
```
