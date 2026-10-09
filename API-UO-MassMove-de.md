# UO.MassMove

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Ziehen Sie nach Activate MassMove ein passendes Element mit der Maus: Daraus wird der Quellcontainer ermittelt. Weitere Artikel dieser Art aus derselben Quelle folgen automatisch. Der dritte Parameter ist TYPE/Graphic, nicht ID des Artikels. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; Das explizite Ziel gibt an, wohin es gehen soll.

## Genaue Syntax

```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

## Parameter

- `delay` — Der erste Parameter ist die Verzögerung zwischen Übertragungsanforderungen in Millisekunden, eine Ganzzahl von 0 bis 2147483647. 350 bedeutet 0,35 Sekunden. Mit 0 wird pro Spielframe nicht mehr als eine nächste Übertragung gesendet. Zu GrabDelay wird keine Verzögerung hinzugefügt. Ein negativer Wert deaktiviert den Modus und löscht die Warteschlange. Für das Herunterfahren wird die eindeutige Notation UO.MassMove() bevorzugt.
- `quantity` — Der zweite Parameter ist das TOTAL-Limit der einzelnen Objektelemente (items), einschließlich der ersten manuellen Übertragung. Ein Stapel zählt als ein item, unabhängig von der Menge darin. 50 bedeutet bis zu 50 ganze Stapel oder 50 einzelne Artikel. Der Stapel wird bei diesem Limit NICHT geteilt. 0 oder kein Parameter – alles geeignet items. Negative Werte sind nicht zulässig.
- `type` — Der dritte Parameter ist der Artikeltypcode (Graphic/Type), eine ganze Zahl 0..65535, zum Beispiel 0x0EED oder die Zeichenfolge "0x0EED" für Gold. Dies ist NICHT serial/ID und NICHT der Name AddObject. 0 oder Abwesenheit bestimmt den Typ bei der ersten manuellen Übertragung. Bei einem expliziten Typ wird die Warteschlange durch Ziehen eines anderen Typs nicht aktiviert; Der Modus wartet weiterhin auf ein passendes Element.
- `destination` — Der vierte Parameter ist das Ziel. Truhe Serial (Nummer/hex-Zeichenfolge) oder gespeicherter Name AddObject wählt einen Container aus; X/Y – ein Platz in seinem Fenster. backpack, self und my wählen den Rucksack des aktuellen Charakters aus, auch mit den Koordinaten im Rucksack. ground oder 0 wählt Land aus: X/Y/Z – absolute Position auf der Karte, alle drei Parameter sind erforderlich. lastcontainer – zuletzt geöffneter Container; lastobject, lasttarget, lastcorpse, finditem, laststatus sind gültig, wenn sie auf einen verfügbaren Container verweisen. receiving und catchbag wählen den installierten SetCatchBag-Container und, falls nicht installiert, den Rucksack aus. self/my bedeutet hier genau den Rucksack, obwohl GetX(self) die Position des Charakters liest. Beim Vergleich der Namen wird die Groß-/Kleinschreibung nicht beachtet. Ein unbekannter oder noch nicht festgelegter Name führt zu einer Fehlermeldung, anstatt den Gegenstand auf den Boden fallen zu lassen. Ohne destination wird der Standort vom ersten manuellen Zurücksetzen an gespeichert: Sie können die Probe entweder in den Behälter oder auf den Boden legen. Für die Erde wird an die Welt X/Y/Z des ersten Resets erinnert.
- `x` — Fünfter Parameter. Bei einem Container die Koordinate innerhalb des Containers; -1 oder 65535 bedeutet automatische Platzierung. Für den Boden – die absolute Kartenkoordinate, von 0 bis 65535. Für ein Formular ohne X/Y/Z wird -1 im expliziten Container verwendet.
- `y` — Sechster Parameter. Für einen Container – die Koordinate innerhalb des Containers, -1/65535 für die automatische Platzierung; für den Boden - die absolute Kartenkoordinate 0..65535. Für ein Formular ohne Koordinaten in einem expliziten Container wird -1 verwendet.
- `z` — Der siebte Parameter ist die Zielhöhe, Ganzzahl -128..127. Der Container enthält normalerweise 0; am Boden zeigen die tatsächliche Höhe an. In der Kurzform werden Höhe und X/Y aus der manuellen Übertragung übernommen.

## Rückgabewert

Unit: kein Wert. Activate MassMove bedeutet, dass das manuelle Warten auf Übertragungen aktiviert wird. Die Gesamtzeile gibt die Anzahl der einzelnen items an, für die Anfragen gesendet wurden, einschließlich der ersten. Der Stapel wird als ein einziger item betrachtet; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

## Verhalten

- Registrierte Formulare mit den Argumenten 0, 1, 2, 3, 4 und 7. X/Y/Z können nur zusammen angegeben werden. Formulare mit den Argumenten 5, 6 oder 8 werden nicht unterstützt. Reihenfolge: delay, quantity, type, destination, x, y, z.
- UO.MassMove(350, 0) und der Konsolenbefehl massmove 350 0 aktivieren den Modus. Geben Sie mit dem Standard-Client-Präfix im Spielchat „massmove 350 0“ ein. Durch die Aktion des Makros Basic Command kann einer Taste ein Befehl zugewiesen werden.
- Aktivieren Sie den VOR-Mauserfassungsmodus. Die erste manuelle Übertragung zählt als ein item: Der gesamte Stapel von 1000 wird übertragen und belegt nur einen Speicherplatz ab dem 50-Limit. Der aktivierte Modus nimmt vollständige Stapel ohne einen geteilten Dialog auf. Wenn ein Teil des Stapels vor der Aufnahme genommen wurde, wird die Übertragung abgelehnt: Legen Sie den Teil zurück und beginnen Sie erneut.
- Eine Aktivierung bezieht sich auf eine manuelle Übertragung. Nach der Auswahl einer Probe wird der Auswahlmodus ausgeschaltet; Die verbleibende Warteschlange wird automatisch verarbeitet. Der einfache Aufruf von MoveItem aus einem anderen Skript zählt nicht als manuelle Probenauswahl.
- Verglichen wird der Typ Graphic. Die Farbe wird in diesem Befehl nicht gefiltert. Es werden nur die direkten Inhalte des Quellcontainers verarbeitet; Die beiliegenden Beutel lassen sich nicht öffnen. Neue Elemente, die nach dem Erstellen der Warteschlange angezeigt werden, werden dieser nicht hinzugefügt. Wenn die Probe auf dem Boden lag, werden geladene Objekte gleicher Art im Einfangradius berücksichtigt.
- Die Menge ist die Obergrenze der Anfragen. Der Befehl wiederholt nicht automatisch Übertragungen, die vom Server abgelehnt wurden. Wenn der Server ausfällt, das Ziel nicht verfügbar ist, der Charakter stirbt oder der nächste Gegenstand nicht genommen werden kann, wird der Vorgang abgebrochen. Wenn der Cursor beschäftigt ist, wartet die Warteschlange bis zu 5 Sekunden, bis sie frei wird.
- UO.MassMove() schaltet den Modus aus und löscht die verbleibende Warteschlange. UO.TerminateAll() und das Beenden des Zeichens brechen es ebenfalls ab. Eine bereits gesendete Anfrage wird durch einen Abbruch nicht zurückgesetzt. Die Warteschlange wird vom Client ausgeführt, nachdem der Befehl zurückgegeben wurde. Die nächste Zeile des Skripts bedeutet nicht, dass der Server die Übertragung bereits abgeschlossen hat.
- Um verschiedene Arten von Inhalten vollständig zu migrieren, verwenden Sie EmptyContainer. Um einen bestimmten Artikel zu übertragen - MoveItem. Die acht Argumente source, type, color, destination, x, y, z, delay beziehen sich auf MoveItems, nicht auf MassMove.
- Durch wiederholtes korrektes Aufrufen desselben Befehls, während der Modus noch auf das erste Ziehen mit der Maus wartet, wird das Warten abgeschaltet: Deactivate MassMove/MassPriceMove erscheint direkt im Spielfenster. Beim nächsten Anruf wird der Modus wieder aktiviert. Verwenden Sie nach der ersten Übertragung das Formular ohne Argumente, um die verbleibende Warteschlange zu stoppen. Bereits gesendete Anfragen werden nicht zurückgesetzt.

### Interne Funktionen: vom Aufruf zum Ergebnis

Die folgenden Schritte zeigen die tatsächlichen Projektmethoden und den Datenfluss dieses Teams. Die Skriptfunktionen werden in den Beispielen definiert.

#### 1. ExecuteLegacyManualAlias

Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Ziehen Sie nach Activate MassMove ein passendes Element mit der Maus: Daraus wird der Quellcontainer ermittelt. Weitere Artikel dieser Art aus derselben Quelle folgen automatisch. Der dritte Parameter ist TYPE/Graphic, nicht ID des Artikels. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; Das explizite Ziel gibt an, wohin es gehen soll.

Eingetragene Formulare:
```text
UO.MassMove() -> Unit
UO.MassMove(delay:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any) -> Unit
UO.MassMove(delay:Any, quantity:Any, type:Any, destination:Any, x:Any, y:Any, z:Any) -> Unit
```

Registrierte Formulare mit den Argumenten 0, 1, 2, 3, 4 und 7. X/Y/Z können nur zusammen angegeben werden. Formulare mit den Argumenten 5, 6 oder 8 werden nicht unterstützt. Reihenfolge: delay, quantity, type, destination, x, y, z.

Getestetes Fragment C#:
```csharp
case "massmove":
                    if (arguments.Length == 0) bridge.MassMove(-1, 0, 0, -1, -1, -1, 0);
                    else bridge.MassMove(NumberConversions.ToInt(arguments[0]),
                        arguments.Length > 1 ? NumberConversions.ToInt(arguments[1]) : 0,
                        arguments.Length > 2 ? ResolveType(arguments[2]) : 0,
                        arguments.Length > 3 ? ResolveTransferDestination(arguments[3], true) : -1,
                        arguments.Length > 4 ? NumberConversions.ToInt(arguments[4]) : -1,
                        arguments.Length > 5 ? NumberConversions.ToInt(arguments[5]) : -1,
                        arguments.Length > 6 ? NumberConversions.ToInt(arguments[6]) : 0);
                    break;
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

#### 2. MassMove

Die Eingabewerte und Aufrufe werden aus der vorherigen Stufe übernommen. Die spezifische Methode liest/ändert nur die unten gezeigten Daten.

UO.MassMove(350, 0) und der Konsolenbefehl massmove 350 0 aktivieren den Modus. Geben Sie mit dem Standard-Client-Präfix im Spielchat „massmove 350 0“ ein. Durch die Makroaktion Basic Command kann einer Taste ein Befehl zugewiesen werden.

Getestetes Fragment C#:
```csharp
public void MassMove(int delayMs, int quantity, int type, int destination, int x, int y, int z)
            => Invoke(() => _manager.MassMover.Configure(delayMs, quantity, type, destination, x, y, z));
```

Projektquelle: `src/ClassicUO.Client/Game/Managers/ClassicUOInjectionApiBridge.cs`; Funktion `MassMove`.

Unit: kein Wert. Activate MassMove bedeutet, dass das manuelle Warten auf Übertragungen aktiviert wird. Die Gesamtzeile gibt die Anzahl der einzelnen items an, für die Anfragen gesendet wurden, einschließlich der ersten. Der Stapel wird als ein einziger item betrachtet; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.


## Beispiele

### Aktivieren Sie das unbegrenzte Ziehen mit der Maus

```vb
# Aktivieren Sie das unbegrenzte Ziehen mit der Maus
#
# Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Nach Activate MassMove
# Ziehen Sie mit der Maus ein passendes Element: Daraus wird der Ausgangscontainer ermittelt. Der Rest
# Elemente dieser Art aus derselben Quelle folgen automatisch. Dritter Parameter -
# TYPE/Graphic, nicht ID-Artikel. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; explizit
# Das Ziel bestimmt, wohin er gehen wird.
#
# Unit: kein Wert. Activate MassMove bedeutet, dass das manuelle Warten auf Übertragungen aktiviert wird. Endgültig
# Die Zeile gibt die Anzahl der einzelnen items an, für die Anfragen gesendet wurden, einschließlich der ersten. Stapel
# zählt als eins item; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

# delay=350: Die folgenden Anfragen sind durch mindestens 350 ms voneinander getrennt. quantity=0: Top-Benutzerdefiniert
# Es gibt keine Grenze.
# type, destination und X/Y/Z werden nicht übertragen. Ziehen Sie nach Activate MassMove die Probe aus dem Beutel nach
# Truhe: Typ und Quelle werden daraus entnommen, Ziel – vom Dump-Standort.
# Wenn es sich bei der Probe um Gold handelt, werden die geladenen Goldstapel desselben Originalbehälters verschoben.
# Elemente anderer Art bleiben erhalten. Print erläutert lediglich die anschließende manuelle Aktion.

SUB SortGold()
    UO.MassMove(350, 0)
    UO.Print('Drag one sample item to the destination container')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay=350: Die folgenden Anfragen sind durch mindestens 350 ms voneinander getrennt. quantity=0: Es gibt keine obere Benutzerbegrenzung.
- type, destination und X/Y/Z werden nicht übertragen. Ziehen Sie nach Activate MassMove die Probe aus dem Beutel zur Truhe: Typ und Quelle werden daraus entnommen, das Ziel ist der Ablageort.
- Wenn es sich bei der Probe um Gold handelt, werden die geladenen Goldstapel desselben Originalbehälters verschoben. Elemente anderer Art bleiben erhalten. Print erläutert lediglich die anschließende manuelle Aktion.

### Verschieben Sie 50 ganze Stapel von 100

```vb
# Verschieben Sie 50 ganze Stapel von 100
#
# Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Nach Activate MassMove
# Ziehen Sie mit der Maus ein passendes Element: Daraus wird der Ausgangscontainer ermittelt. Der Rest
# Elemente dieser Art aus derselben Quelle folgen automatisch. Dritter Parameter -
# TYPE/Graphic, nicht ID-Artikel. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; explizit
# Das Ziel bestimmt, wohin er gehen wird.
#
# Unit: kein Wert. Activate MassMove bedeutet, dass das manuelle Warten auf Übertragungen aktiviert wird. Endgültig
# Die Zeile gibt die Anzahl der einzelnen items an, für die Anfragen gesendet wurden, einschließlich der ersten. Stapel
# zählt als eins item; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

# delay legt 350 ms fest. total wird an den zweiten Parameter quantity übergeben und begrenzt die GESAMTE Operation
# 50 separates items.
# Wenn die Quelle 100-Stacks desselben Typs enthält, werden die gesamten 50-Stacks übertragen: der erste
# Handbuch und auch 49. Jeder Stapel kann eine andere Menge enthalten; es hat keinen Einfluss auf den Zähler. Wenn
# Es handelt sich um Einzelposten, 50 Einzelposten werden befördert.
# Es gibt keine weiteren Optionen: Die erste Erfassung und Zuordnung werden nach dem Aufruf mit der Maus ausgewählt.

SUB MoveFifty()
    VAR delay = 350
    VAR total = 50
    UO.MassMove(delay, total)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay legt 350 ms fest. total wird an den zweiten Parameter quantity übergeben und beschränkt die GESAMTE Operation von 50 auf einzelne items.
- Wenn die Quelle 100-Stacks desselben Typs enthält, werden die gesamten 50-Stacks übertragen: der erste manuelle und ein weiterer 49. Jeder Stapel kann eine andere Menge enthalten; es hat keinen Einfluss auf den Zähler. Handelt es sich um Einzelposten, werden 50 Einzelposten übernommen.
- Es gibt keine weiteren Optionen: Die erste Erfassung und Zuordnung werden nach dem Aufruf mit der Maus ausgewählt.

### Wählen Sie die Goldsorte aus und stellen Sie die Truhe im Voraus ein

```vb
# Wählen Sie die Goldsorte aus und stellen Sie die Truhe im Voraus ein
#
# Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Nach Activate MassMove
# Ziehen Sie mit der Maus ein passendes Element: Daraus wird der Ausgangscontainer ermittelt. Der Rest
# Elemente dieser Art aus derselben Quelle folgen automatisch. Dritter Parameter -
# TYPE/Graphic, nicht ID-Artikel. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; explizit
# Das Ziel bestimmt, wohin er gehen wird.
#
# Unit: kein Wert. Activate MassMove bedeutet, dass das manuelle Warten auf Übertragungen aktiviert wird. Endgültig
# Die Zeile gibt die Anzahl der einzelnen items an, für die Anfragen gesendet wurden, einschließlich der ersten. Stapel
# zählt als eins item; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

# goldType – TYPE Gold, nicht ID ein separater Stapel. AddObject rettet die Truhe von serial an chest;
# Ersetzen Sie 0x40005678 durch Ihr ID.
# delay=350 ms, quantity=50 einzeln items, type=0x0EED, destination=chest. Das Limit beinhaltet
# der erste Stapel und nicht mehr 49; das Ganze.
# x=-1 und y=-1 legen die automatische Platzierung in der Brust fest, z=0. Dies sind alles sieben Parameter.
# Die Warteschlange beginnt, nachdem Sie das Gold manuell gezogen haben. Seine Originaltasche wird zur Quelle.
# Ein expliziter chest ersetzt den Maus-Reset-Speicherort; Ein Element eines anderen Typs startet die Warteschlange nicht.

SUB MoveGoldToChest()
    VAR goldType = '0x0EED'
    UO.AddObject('chest', '0x40005678')
    UO.MassMove(350, 50, goldType, 'chest', -1, -1, 0)
    UO.Print('Now drag one gold stack from the source bag')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- goldType – TYPE Gold, nicht ID ein separater Stapel. AddObject rettet die Truhe von serial an chest; Ersetzen Sie 0x40005678 durch Ihr ID.
- delay=350 ms, quantity=50 einzeln items, type=0x0EED, destination=chest. Das Limit umfasst den ersten Stapel und nicht mehr als 49; das Ganze.
- x=-1 und y=-1 legen die automatische Platzierung in der Brust fest, z=0. Dies sind alles sieben Parameter.
- Die Warteschlange beginnt, nachdem Sie das Gold manuell gezogen haben. Seine Originaltasche wird zur Quelle. Ein expliziter chest ersetzt den Maus-Reset-Speicherort; Ein Element eines anderen Typs startet die Warteschlange nicht.

### Wählen Sie eine Probe mit der Maus aus, aber legen Sie den Boden im Voraus fest

```vb
# Wählen Sie eine Probe mit der Maus aus, aber legen Sie den Boden im Voraus fest
#
# Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Nach Activate MassMove
# Ziehen Sie mit der Maus ein passendes Element: Daraus wird der Ausgangscontainer ermittelt. Der Rest
# Elemente dieser Art aus derselben Quelle folgen automatisch. Dritter Parameter -
# TYPE/Graphic, nicht ID-Artikel. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; explizit
# Das Ziel bestimmt, wohin er gehen wird.
#
# Unit: kein Wert. Activate MassMove bedeutet, dass das manuelle Warten auf Übertragungen aktiviert wird. Endgültig
# Die Zeile gibt die Anzahl der einzelnen items an, für die Anfragen gesendet wurden, einschließlich der ersten. Stapel
# zählt als eins item; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

# delay=350 ms, quantity=0 – alle geeignet items. type=0 übernimmt den Typ aus dem zukünftigen Handbuch
# übertragen.
# destination=0 bedeutet Erde, daher wird das vollständige Tripel x,y,z angezeigt. GetX/GetY/GetZ hier
# Gibt die aktuelle Position des Charakters zurück.
# Nach dem Aufruf können Sie die Probe mit der Maus aufnehmen und ablegen. Das Team wird ihn und den Rest passend schicken
# items zu den angegebenen Koordinaten, auch wenn sich die Maus über dem Container befand. Serverprüfungen
# Verfügbarkeit von Grundstücken.

SUB MoveToGround()
    VAR x = UO.GetX()
    VAR y = UO.GetY()
    VAR z = UO.GetZ()
    UO.MassMove(350, 0, 0, 0, x, y, z)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay=350 ms, quantity=0 – alle geeignet items. type=0 übernimmt den Typ aus der zukünftigen manuellen Übertragung.
- destination=0 bedeutet Erde, daher wird das vollständige Tripel x,y,z angezeigt. GetX/GetY/GetZ gibt hier die aktuelle Position des Charakters zurück.
- Nach dem Aufruf können Sie die Probe mit der Maus aufnehmen und ablegen. Der Befehl sendet es und andere passende items an die angegebenen Koordinaten, auch wenn sich die Maus über dem Container befindet. Der Server prüft die Verfügbarkeit von Grundstücken.

### Tragen Sie bis zu zehn Gegenstände einer bekannten Art in einem Rucksack

```vb
# Tragen Sie bis zu zehn Gegenstände einer bekannten Art in einem Rucksack
#
# Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Nach Activate MassMove
# Ziehen Sie mit der Maus ein passendes Element: Daraus wird der Ausgangscontainer ermittelt. Der Rest
# Elemente dieser Art aus derselben Quelle folgen automatisch. Dritter Parameter -
# TYPE/Graphic, nicht ID-Artikel. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; explizit
# Das Ziel bestimmt, wohin er gehen wird.
#
# Unit: kein Wert. Activate MassMove bedeutet, dass das manuelle Warten auf Übertragungen aktiviert wird. Endgültig
# Die Zeile gibt die Anzahl der einzelnen items an, für die Anfragen gesendet wurden, einschließlich der ersten. Stapel
# zählt als eins item; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

# delay=500 - eine halbe Sekunde; quantity=10 – zehn einzelne Artikel/Stapel für den gesamten Vorgang.
# type=0x0F7A – Grafiktyp des Elements. Bitte geben Sie Ihren Typ an; Seriennummer der Art 0x40001234 hier
# inakzeptabel.
# destination=backpack – Rucksack des Charakters. Die Koordinaten werden nicht übertragen, also drin
# Es werden x=-1, y=-1, z=0 verwendet.
# Die Quelle wird ausgewählt, indem zunächst manuell ein passender Artikel übertragen wird. Wenn die Quelle bereits ein Rucksack ist,
# Wählen Sie eine andere Tasche für einen praktischen Transport.

SUB MoveTenToBackpack()
    UO.MassMove(500, 10, '0x0F7A', 'backpack')
    UO.Print('Drag one matching item from the source chest')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay=500 - eine halbe Sekunde; quantity=10 – zehn einzelne Artikel/Stapel für den gesamten Vorgang.
- type=0x0F7A – Grafiktyp des Elements. Bitte geben Sie Ihren Typ an; Seriennummern der Form 0x40001234 sind hier nicht zulässig.
- destination=backpack – Rucksack des Charakters. Die Koordinaten werden nicht übertragen, daher werden darin x=-1, y=-1, z=0 verwendet.
- Die Quelle wird ausgewählt, indem zunächst manuell ein passender Artikel übertragen wird. Wenn es sich bei der Quelle bereits um einen Rucksack handelt, wählen Sie für den praktischen Transport eine andere Quellentasche.

### Stoppen Sie die verbleibende Übertragung

```text
UO.MassMove()
```

**Erläuterung der Parameter und Ausführung:**

- Keine Argumente: Dieses Formular dient speziell dazu, den Modus zu deaktivieren und die Warteschlange abzubrechen.
- Weisen Sie über Basic Command eine Zeichenfolge einer separaten Taste zu. Um andere Prozeduren gleichzeitig zu stoppen, verwenden Sie UO.TerminateAll().
- Bereits an den Server gesendete Anfragen werden nicht zurückgerufen. Der gestoppte Modus wird nach dem nächsten manuellen Ziehen nicht automatisch neu gestartet.

### Wählen Sie einen Platz in der Truhe anhand eines bereits dort liegenden Gegenstands aus

```vb
# Wählen Sie einen Platz in der Truhe anhand eines bereits dort liegenden Gegenstands aus
#
# Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Nach Activate MassMove
# Ziehen Sie mit der Maus ein passendes Element: Daraus wird der Ausgangscontainer ermittelt. Der Rest
# Elemente dieser Art aus derselben Quelle folgen automatisch. Dritter Parameter -
# TYPE/Graphic, nicht ID-Artikel. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; explizit
# Das Ziel bestimmt, wohin er gehen wird.
#
# Unit: kein Wert. Activate MassMove bedeutet, dass das manuelle Warten auf Übertragungen aktiviert wird. Endgültig
# Die Zeile gibt die Anzahl der einzelnen items an, für die Anfragen gesendet wurden, einschließlich der ersten. Stapel
# zählt als eins item; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

# Platzieren Sie den Gegenstand zunächst manuell an der gewünschten Stelle in der Truhe. Der erste AddObject wählt die Truhe selbst aus
# und speichert es ID bis chest. Der zweite wählt das darin enthaltene Element aus und speichert ID darin
# position_sample.
# GetX/GetY für ein Element in einem Container gibt seine Koordinaten innerhalb dieses Containers zurück.
# Sie hängen nicht davon ab, wo sich das Brustfenster auf dem Bildschirm befindet.
# delay=350 ms, quantity=50 ganze Zahl items, type=0 wird durch zukünftige manuelle Übertragung bestimmt
# Quelle, destination=chest.
# x und y legen den ausgewählten Ort innerhalb der Truhe fest, letzteres z=0. Artikel position_sample dient
# schreibgeschützte Koordinaten; Die Quelle und die Transportart werden durch das nachfolgende Handbuch bestimmt
# übertragen.
# Ersetzen Sie für einen Rucksack chest durch backpack oder self. Für den Boden verwenden Sie ground und Koordinaten
# Karten, zum Beispiel UO.GetX(), UO.GetY(), UO.GetZ() ohne Argumente für die aktuelle Position des Zeichens.

SUB CopyContainerPosition()
    UO.Print('Select the destination chest')
    UO.AddObject('chest')
    UO.Print('Select an item already at the desired position inside that chest')
    UO.AddObject('position_sample')
    VAR x = UO.GetX('position_sample')
    VAR y = UO.GetY('position_sample')
    UO.MassMove(350, 50, 0, 'chest', x, y, 0)
    UO.Print('Drag one source item to start the transfer')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Platzieren Sie den Gegenstand zunächst manuell an der gewünschten Stelle in der Truhe. Der erste AddObject wählt die Truhe selbst aus und speichert sie ID in chest. Der zweite wählt das darin enthaltene Element aus und speichert ID in position_sample.
- GetX/GetY für ein Element in einem Container gibt seine Koordinaten innerhalb dieses Containers zurück. Sie hängen nicht davon ab, wo sich das Brustfenster auf dem Bildschirm befindet.
- delay=350 ms, quantity=50 ganze Zahl items, type=0 wird durch zukünftige manuelle Übertragung von der Quelle bestimmt, destination=chest.
- x und y legen den ausgewählten Ort innerhalb der Truhe fest, letzteres z=0. Der Artikel position_sample wird nur zum Lesen von Koordinaten verwendet; Die zu migrierende Quelle und der Typ werden durch die anschließende manuelle Migration bestimmt.
- Ersetzen Sie für einen Rucksack chest durch backpack oder self. Für Land verwenden Sie ground und Kartenkoordinaten wie UO.GetX(), UO.GetY(), UO.GetZ() ohne Argumente für die aktuelle Position des Charakters.

### Von der Truhe bis zum Boden: Standort mit der Maus auswählen

```vb
# Von der Truhe bis zum Boden: Standort mit der Maus auswählen
#
# Ermöglicht eine einmalige Massenübertragung von Artikeln des ausgewählten Typs. Nach Activate MassMove
# Ziehen Sie mit der Maus ein passendes Element: Daraus wird der Ausgangscontainer ermittelt. Der Rest
# Elemente dieser Art aus derselben Quelle folgen automatisch. Dritter Parameter -
# TYPE/Graphic, nicht ID-Artikel. Alle Formulare beinhalten das Warten auf die erste manuelle Übertragung; explizit
# Das Ziel bestimmt, wohin er gehen wird.
#
# Unit: kein Wert. Activate MassMove bedeutet, dass das manuelle Warten auf Übertragungen aktiviert wird. Endgültig
# Die Zeile gibt die Anzahl der einzelnen items an, für die Anfragen gesendet wurden, einschließlich der ersten. Stapel
# zählt als eins item; Das Ergebnis bestätigt nicht die Annahme jeder Anfrage durch den Server.

# delay=350 – mindestens 350 ms zwischen aufeinanderfolgenden Anfragen. quantity=50 – bis 50 einzeln
# items/ganze Stapel, einschließlich Probe; Dabei handelt es sich nicht um 50-Einheiten aus einem Stapel.
# Nehmen Sie nach Activate MassMove den Gegenstand aus der offenen Truhe und legen Sie ihn mit der Maus auf den Boden. Sein Typ
# und die ursprüngliche Truhe werden anhand der Probe bestimmt; Weltweite X/Y/Z-Ziele werden lokal gespeichert
# dieser Reset.
# Die übrigen geladenen Gegenstände derselben Art aus dieser Truhe werden an denselben Punkt geschickt
# Land. Der Inhalt von verschachtelten Beuteln und anderen Beuteltypen ist davon nicht betroffen. Für alle passenden items
# Geben Sie anstelle von 50 0 ein.
# MassMove hat keinen Rückgabewert. Der Vorgang endet nach dem Einschalten des Modus, drehen
# funktioniert weiterhin im Client. Die letzte Nachricht zählt die gesendeten Anfragen, nicht
# Serverbestätigung. Um die verbleibende Warteschlange abzubrechen, rufen Sie UO.MassMove() auf.

SUB ChestToGroundByMouse()
    ' Arm the mode before picking up the first item.
    UO.MassMove(350, 50)
    ' Drag one stack from the chest onto a nearby world tile.
    UO.Print('Drag one item from the chest onto the ground')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay=350 – mindestens 350 ms zwischen aufeinanderfolgenden Anfragen. quantity=50 – bis zu 50 einzelne items/ganze Stapel, einschließlich einer Probe; Dabei handelt es sich nicht um 50-Einheiten aus einem Stapel.
- Nehmen Sie nach Activate MassMove den Gegenstand aus der offenen Truhe und legen Sie ihn mit der Maus auf den Boden. Sein Typ und die ursprüngliche Truhe werden durch das Muster bestimmt; Die weltweiten X/Y/Z-Ziele werden am Ort dieses Zurücksetzens gespeichert.
- Die restlichen geladenen Gegenstände derselben Art aus dieser Truhe werden an denselben Punkt auf dem Boden geschickt. Der Inhalt von verschachtelten Beuteln und anderen Beuteltypen ist davon nicht betroffen. Ersetzen Sie für alle anwendbaren items 50 durch 0.
- MassMove hat keinen Rückgabewert. Der Vorgang endet nach der Aktivierung des Modus, die Warteschlange arbeitet im Client weiter. Die letzte Nachricht zählt die gesendeten Anfragen, nicht die Serverbestätigungen. Um die verbleibende Warteschlange abzubrechen, rufen Sie UO.MassMove() auf.

---

[ru](API-UO-MassMove) · [en](API-UO-MassMove-en) · [uk](API-UO-MassMove-uk) · [de](API-UO-MassMove-de) · [fr](API-UO-MassMove-fr) · [it](API-UO-MassMove-it) · [es](API-UO-MassMove-es) · [zh-tw](API-UO-MassMove-zh-tw) · [ja](API-UO-MassMove-ja) · [ko](API-UO-MassMove-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
