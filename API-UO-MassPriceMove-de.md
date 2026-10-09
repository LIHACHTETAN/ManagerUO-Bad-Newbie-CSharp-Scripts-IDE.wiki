# UO.MassPriceMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ermöglicht die Massenübertragung von Artikeln von einem TYPE mit automatischer Preisauszeichnung im Bestand des Lieferanten. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird als Ganzes übertragen und gilt als ein einziger item; Nach seiner Preisanfrage antwortet der Kunde und setzt die Warteschlange erst dann fort.

## Genaue Syntax

```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parameter

- `delay` — Der erste Parameter ist die Verzögerung zwischen Übertragungsanforderungen in Millisekunden, eine Ganzzahl von 0 bis 2147483647. 350 bedeutet 0,35 Sekunden. Mit 0 wird pro Spielframe nicht mehr als eine nächste Übertragung gesendet. Zu GrabDelay wird keine Verzögerung hinzugefügt. Ein negativer Wert deaktiviert den Modus und löscht die Warteschlange. Für das Herunterfahren wird die eindeutige Notation UO.MassPriceMove() bevorzugt.
- `quantity` — Der zweite Parameter ist das TOTAL-Limit der einzelnen Objektelemente (items), einschließlich der ersten manuellen Übertragung. Ein Stapel zählt als ein item, unabhängig von der Menge darin. 50 bedeutet bis zu 50 ganze Stapel oder 50 einzelne Artikel. Der Stapel wird bei diesem Limit NICHT geteilt. 0 – alle passenden items. Negative Werte sind nicht zulässig.
- `type` — Der dritte Parameter ist der Artikeltypcode (Graphic/Type), eine ganze Zahl 0..65535, zum Beispiel 0x0EED oder die Zeichenfolge "0x0EED" für Gold. Dies ist NICHT serial/ID und NICHT der Name AddObject. 0 ermittelt den Typ durch die erste manuelle Übertragung. Bei einem expliziten Typ wird die Warteschlange durch Ziehen eines anderen Typs nicht aktiviert; Der Modus wartet weiterhin auf ein passendes Element.
- `price` — Der vierte erforderliche Parameter ist der Gesamtpreis 0..2147483647 für jeden vollständig freigelegten item/Stapel. 0 bedeutet kostenlos, kein Herunterfahren. Negativer Preis wird abgelehnt.
- `destination` — Der fünfte optionale Parameter ist serial oder der gespeicherte Name des Containers im Inventar Ihres Lieferanten. Fehlt sie, wird sie aus dem manuellen Reset übernommen. Ein gewöhnlicher Rucksack, eine Truhe auf dem Boden und destination=0 weichen hier ab: Es ist unmöglich, einen Preis auf dem Boden festzulegen.
- `x` — Der sechste Parameter ist X im Vendor-Container: -1 oder 65535 für die automatische Platzierung, andernfalls 0..65535. Wird nur zusammen mit Y und Z angezeigt.
- `y` — Der siebte Parameter ist Y im Vendor-Container: -1/65535 für die automatische Platzierung, andernfalls 0..65535. Wird nur zusammen mit X und Z angezeigt.
- `z` — Der achte Parameter ist die Höhe -128..127, normalerweise 0 innerhalb des Containers. Ohne explizites X/Y/Z werden mit einem gegebenen destination -1,-1,0 verwendet; Beim manuellen Zuweisen wird der Reset-Speicherort übernommen.

## Rückgabewert

Unit: kein Wert. Activate MassPriceMove beinhaltet das Warten auf manuelle Proben. Übertragungs- und Preisnachrichten weisen auf eingereichte Anfragen hin und stellen keine Garantie für die Serverakzeptanz dar.

## Verhalten

- Formulare mit den Argumenten 0, 4, 5 oder 8. Genaue Reihenfolge: delay, quantity, type, price, destination, x, y, z. Partielle Koordinatentripel werden nicht unterstützt.
- Rufen Sie zuerst den Befehl auf, heben Sie dann das gesamte entsprechende Element auf und ziehen Sie es. Typ 0 merkt sich TYPE; Ein expliziter Typ überspringt manuelle Umbrüche anderer Typen. Als Quelle wird immer das erste passende Element übernommen.
- Die Menge beinhaltet das erste Handbuch item. 50 bedeutet 50-Vollstapel von 100, nicht 50-Einheiten vom Stapel. 0 – alle geeigneten geraden Objekte. Die Farbe wird nicht gefiltert und verschachtelte Container werden nicht erweitert.
- Es gelten die AllPrice-Preisanfrageerkennungsregeln, einschließlich ASCII/Unicode und 10-Sekunden-Wartezeit. Pause delay – Mindestintervall: Ein langsamer Server erhöht es, um die Preise nicht zu verwirren.
- Der allgemeine Modus AllPrice muss nicht aktiviert werden. Der Preis dieser Operation hat Vorrang vor AllPrice. Es wird nicht empfohlen, den Preis von AllPrice zu ändern oder zusätzliche Artikel während der Warteschlange manuell zu übertragen: Eine unbekannte Antwort oder ein Serverausfall unterbrechen die Warteschlange.
- MassPriceMove() schaltet die aktuelle Übertragungswarteschlange ab und bricht die ausstehende Preisantwort ab; das allgemeine AllPrice, sofern es separat aktiviert wurde, bleibt erhalten. TerminateAll() schaltet beide Modi aus. Dies ist die gleiche Warteschlange wie bei MassMove: Die neue Aktivierung ersetzt die alte.
- Wird die Preisanfrage nicht erkannt, verlässt der Befehl den Dialog zur manuellen Eingabe und stoppt weitere Übertragungen. Serverausfall, Tod, Kartenänderung und nicht verfügbare Gegenstände/Container funktionieren ebenfalls nicht mehr.
- Durch wiederholtes korrektes Aufrufen desselben Befehls, während der Modus noch auf das erste Ziehen mit der Maus wartet, wird das Warten abgeschaltet: Deactivate MassMove/MassPriceMove erscheint direkt im Spielfenster. Beim nächsten Anruf wird der Modus wieder aktiviert. Verwenden Sie nach der ersten Übertragung das Formular ohne Argumente, um die verbleibende Warteschlange zu stoppen. Bereits gesendete Anfragen werden nicht zurückgesetzt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Ermöglicht die Massenübertragung von Artikeln von einem TYPE mit automatischer Preisauszeichnung im Bestand Ihres Lieferanten. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird als Ganzes übertragen und gilt als ein einziger item; Nach seiner Preisanfrage antwortet der Kunde und setzt die Warteschlange erst dann fort.

Eingetragene Formulare:
```text
UO.MassPriceMove() -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any) -> Unit
UO.MassPriceMove(delay:Any, quantity:Any, type:Any, price:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Formulare mit den Argumenten 0, 4, 5 oder 8. Genaue Reihenfolge: delay, quantity, type, price, destination, x, y, z. Partielle Koordinatentripel werden nicht unterstützt.

Verifiziertes Fragment C#:
```csharp
case "masspricemove":
                    if (arguments.Length == 0) bridge.MassPriceMove(-1, 0, 0, 0, -1, -1, -1, 0);
                    else bridge.MassPriceMove(NumberConversions.ToInt(arguments[0]),
                        NumberConversions.ToInt(arguments[1]), ResolveType(arguments[2]),
                        NumberConversions.ToInt(arguments[3]),
                        arguments.Length > 4 ? ResolveTransferDestination(arguments[4], true) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : -1,
                        arguments.Length > 7 ? NumberConversions.ToInt(arguments[7]) : 0);
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. MassPriceMove

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

Rufen Sie zuerst den Befehl auf, heben Sie dann das gesamte entsprechende Element auf und ziehen Sie es. Typ 0 merkt sich TYPE; Ein expliziter Typ überspringt manuelle Umbrüche anderer Typen. Als Quelle wird immer das erste passende Element übernommen.

Getestetes Fragment C#:
```csharp
public void MassPriceMove(int delayMs, int quantity, int type, int price, int destination, int x, int y, int z)
            => Invoke(() =>
            {
                _manager.CancelVendorPrices();
                _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z, price);
            });
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MassPriceMove`.

Unit: kein Wert. Activate MassPriceMove beinhaltet das Warten auf manuelle Proben. Übertragungs- und Preisnachrichten weisen auf eingereichte Anfragen hin und stellen keine Garantie für die Serverakzeptanz dar.


## Beispiele

### Verschieben Sie 50-Stapel mit Preis und bestimmen Sie den Typ mit der Maus

```vb
# Verschieben Sie 50-Stapel mit Preis und bestimmen Sie den Typ mit der Maus
#
# Ermöglicht die Massenübertragung von Artikeln eines TYPE mit automatischer Preisgestaltung im Lagerbestand
# Ihr Anbieter. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird vollständig übertragen
# und gilt als eins item; Nachdem der Kunde nach einem Preis gefragt hat, antwortet er und fährt erst dann fort
# Warteschlange.
#
# Unit: kein Wert. Activate MassPriceMove beinhaltet das Warten auf manuelle Proben. Nachrichten über
# Transfer und Preis bedeuten gesendete Anfragen und keine Garantie für die Annahme durch den Server.

# delay=350 ms; quantity=50 einzelne items, einschließlich des ersten Handbuchs; type=0 erinnert sich an TYPE
# Probe; price=125 für jedes item in seiner Gesamtheit.
# destination und Koordinaten fehlen: Ziehen Sie die Probe direkt in das Inventar Ihres Anbieters.
# Wenn die Originalstacks 100 sind, werden maximal 50 Vollstacks übertragen. Jeder erhält einen Preis von 125
# nach der Serveranfrage.

SUB StockVendor()
    UO.MassPriceMove(350, 50, 0, 125)
    UO.Print('Drag one complete stack into your vendor bag')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay=350 ms; quantity=50 einzelne items, einschließlich des ersten Handbuchs; type=0 merkt sich das TYPE-Beispiel; price=125 für jeden item in seiner Gesamtheit.
- destination und Koordinaten fehlen: Ziehen Sie die Probe direkt in das Inventar Ihres Anbieters.
- Wenn die Originalstacks 100 sind, werden maximal 50 Vollstacks übertragen. Jeder erhält nach einer Serveranfrage einen Preis von 125.

### Alle Artikel bekannten Typs in die Tasche des ausgewählten Anbieters

```vb
# Alle Artikel bekannten Typs in die Tasche des ausgewählten Anbieters
#
# Ermöglicht die Massenübertragung von Artikeln eines TYPE mit automatischer Preisgestaltung im Lagerbestand
# Ihr Anbieter. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird vollständig übertragen
# und gilt als eins item; Nachdem der Kunde nach einem Preis gefragt hat, antwortet er und fährt erst dann fort
# Warteschlange.
#
# Unit: kein Wert. Activate MassPriceMove beinhaltet das Warten auf manuelle Proben. Nachrichten über
# Transfer und Preis bedeuten gesendete Anfragen und keine Garantie für die Annahme durch den Server.

# AddObject fordert Sie zur Auswahl eines Lieferantenbeutels auf und speichert ihn als vendor_bag. Dies ist das ID-Ziel.
# type bleibt der Code 0x0F7A.
# delay=500, quantity=0 keine Begrenzung, type=0x0F7A, price=250, destination=vendor_bag.
# X/Y/Z fehlt: -1,-1,0. Um die Warteschlange manuell zu starten, ziehen Sie ein Element
# geeigneter Typ; Daraus wird der Originalbeutel ermittelt.

SUB StockKnownType()
    UO.AddObject('vendor_bag')
    UO.MassPriceMove(500, 0, '0x0F7A', 250, 'vendor_bag')
    UO.Print('Now drag one matching item from the source')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- AddObject fordert Sie zur Auswahl eines Lieferantenbeutels auf und speichert ihn als vendor_bag. Dies ist das ID-Ziel. type bleibt der Code 0x0F7A.
- delay=500, quantity=0 keine Begrenzung, type=0x0F7A, price=250, destination=vendor_bag.
- X/Y/Z fehlt: -1,-1,0. Um eine Warteschlange zu starten, ziehen Sie manuell ein Element des entsprechenden Typs. Daraus wird der Originalbeutel ermittelt.

### Geben Sie alle acht Parameter an und legen Sie sie in den Beutel

```vb
# Geben Sie alle acht Parameter an und legen Sie sie in den Beutel
#
# Ermöglicht die Massenübertragung von Artikeln eines TYPE mit automatischer Preisgestaltung im Lagerbestand
# Ihr Anbieter. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird vollständig übertragen
# und gilt als eins item; Nachdem der Kunde nach einem Preis gefragt hat, antwortet er und fährt erst dann fort
# Warteschlange.
#
# Unit: kein Wert. Activate MassPriceMove beinhaltet das Warten auf manuelle Proben. Nachrichten über
# Transfer und Preis bedeuten gesendete Anfragen und keine Garantie für die Annahme durch den Server.

# delay=350 ms; quantity=10 voll items; type=itemType=0x0EED; price=1000 für jede volle
# Stapel
# destination=vendorBag – echte ID-Taschen von Ihrem Anbieter, ersetzen Sie das Beispiel. Dies ist der fünfte Parameter
# nicht der vierte.
# x=60, y=70 – Platz in dieser Tasche, z=0. Dies sind nicht die Koordinaten des Charakters auf der Karte.
# Nach dem Aufruf ziehen Sie das entsprechende Sample manuell per Drag & Drop aus der Quelle. Wenn der Server ablehnt
# Nach der Platzierung werden weitere Anfragen storniert.

SUB StockAtPosition()
    VAR itemType = '0x0EED'
    VAR vendorBag = '0x40005678'
    UO.MassPriceMove(350, 10, itemType, 1000, vendorBag, 60, 70, 0)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay=350 ms; quantity=10 voll items; type=itemType=0x0EED; price=1000 für jeden vollen Stapel.
- destination=vendorBag – echte ID-Taschen von Ihrem Anbieter, ersetzen Sie das Beispiel. Dies ist der fünfte Parameter, nicht der vierte.
- x=60, y=70 – Platz in dieser Tasche, z=0. Dies sind nicht die Koordinaten des Charakters auf der Karte.
- Nach dem Aufruf ziehen Sie das entsprechende Sample manuell per Drag & Drop aus der Quelle. Wenn der Server die Platzierung ablehnt, werden weitere Anfragen gestoppt.

### Warteschlange und ausstehende Preisantwort abbrechen

```vb
# Warteschlange und ausstehende Preisantwort abbrechen
#
# Ermöglicht die Massenübertragung von Artikeln eines TYPE mit automatischer Preisgestaltung im Lagerbestand
# Ihr Anbieter. Die Quelle wird durch die erste manuelle Übertragung ermittelt. Jeder Stapel wird vollständig übertragen
# und gilt als eins item; Nachdem der Kunde nach einem Preis gefragt hat, antwortet er und fährt erst dann fort
# Warteschlange.
#
# Unit: kein Wert. Activate MassPriceMove beinhaltet das Warten auf manuelle Proben. Nachrichten über
# Transfer und Preis bedeuten gesendete Anfragen und keine Garantie für die Annahme durch den Server.

# Ohne Argumente deaktiviert der Befehl die gemeinsam genutzte Massenübertragungswarteschlange und löscht die ausstehende Warteschlange.
# Preisreaktion.
# Bereits vom Server akzeptierte Preise und Überweisungen werden nicht zurückgesetzt. Um andere Verfahren zu stoppen und
# separat enthalten AllPrice verwenden UO.TerminateAll().

SUB StopVendorTransfer()
    UO.MassPriceMove()
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Ohne Argumente deaktiviert der Befehl die allgemeine Massenübertragungswarteschlange und löscht die ausstehende Preisantwort.
- Bereits vom Server akzeptierte Preise und Überweisungen werden nicht zurückgesetzt. Um andere Prozeduren und separat aktivierte AllPrice zu stoppen, verwenden Sie UO.TerminateAll().

## Shop lists / Списки покупки и продажи

[Shop lists / Списки покупки и продажи](Shop-Lists)

---

[ru](API-UO-MassPriceMove) · [en](API-UO-MassPriceMove-en) · [uk](API-UO-MassPriceMove-uk) · [de](API-UO-MassPriceMove-de) · [fr](API-UO-MassPriceMove-fr) · [it](API-UO-MassPriceMove-it) · [es](API-UO-MassPriceMove-es) · [zh-tw](API-UO-MassPriceMove-zh-tw) · [ja](API-UO-MassPriceMove-ja) · [ko](API-UO-MassPriceMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
