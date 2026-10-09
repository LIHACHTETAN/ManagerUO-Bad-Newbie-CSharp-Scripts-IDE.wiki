# UO.EmptyContainer

ClassicUO • Runtime API

<!-- yoko-manual: 1 -->
<!-- yoko-locale: de -->

Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das Standardziel ist der Rucksack des aktuellen Charakters.

## Genaue Syntax

```text
UO.EmptyContainer(delay:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any) -> Integer
UO.EmptyContainer(delay:Any, source:Any, destination:Any) -> Integer
```

## Parameter

- `delay` — Erster erforderlicher Parameter: Verzögerung zwischen Übertragungen in Millisekunden. Zum Beispiel 350 - 0,35 Sekunden. Es werden ganzzahlige Werte verwendet; negative werden auf 0 reduziert. GrabDelay wird dieser Verzögerung nicht separat hinzugefügt. Die letzte Pause wird gespeichert, damit die nächste Zeile die letzte Anfrage nicht überholt.
- `source` — Zweiter optionaler Parameter: serial des Quellcontainers, eine numerische/hex-Zeichenfolge oder der gespeicherte Objektname. lastobject, lastcontainer, lasttarget, lastcorpse, backpack/my werden unterstützt. Wenn der Parameter fehlt oder gleich 0 ist, erscheint ein Fadenkreuz. Wählen Sie einen Containergegenstand oder eine Leiche aus; Esc bricht die Aktion ab.
- `destination` — Der dritte optionale Parameter ist serial oder der gespeicherte Name des Zielcontainers. backpack/self/my wähle den Rucksack des Charakters aus. receiving/catchbag wählt den installierten SetCatchBag-Container (oder Rucksack, falls nicht installiert) aus. lastcontainer/lastobject/lasttarget/lastcorpse/finditem/laststatus sind gültig, wenn sie in einen zugänglichen Container aufgelöst werden. Ein unbekannter oder nicht festgelegter Alias ​​führt zu einem Fehler. Wenn der Parameter nicht angegeben ist, wird der Rucksack verwendet. Die Einstellung receiving container ersetzt diese Auswahl nicht. Das Ziel muss vorhanden sein und sich von source unterscheiden. Ground/0 ist hier kein gültiger Zielcontainer.

## Rückgabewert

Integer: 1, wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine Übertragungsanforderung gesendet werden konnte; 0 bei leerer Quelle, Bereichsabbruch, ungültigem Ziel, Ladezeitüberschreitung oder teilweisem/gesamtem Sendefehler. Dies ist das Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.

## Verhalten

- Genaue Formen: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). Im Spielchat mit dem Standardpräfix: ,emptycontainer 350; aus dem Skript: UO.EmptyContainer(350).
- Beim Zielen wartet der Befehl auf Auswahl, Abbruch oder Notstopp. Der Client aktualisiert weiterhin das Image und das Netzwerk. Esc sendet keine Überträge, verwendet nicht das alte Objekt und gibt 0 zurück. Wenn diese Auswahl durch eine andere Sehenswürdigkeit ersetzt wird, wird die Aktion ebenfalls abgebrochen.
- Wenn der Inhalt noch nicht heruntergeladen wurde, öffnet der Client die Quelle und wartet bis 3000 ms auf die Antwort des Servers. Inhalte, die dem Client verborgen bleiben, können nicht ohne den Erhalt von Serverdaten übertragen werden. Eine unzugängliche/zu weit entfernte Truhe oder ein Serververbot führt eher zu einem Fehler als zur Auswahl eines anderen Containers.
- Nach Erhalt der Daten wird eine Liste der direkten Artikel erstellt. Jeder Stapel wird vollständig migriert, mit jeweils einer Erfassungs- und Rücksetzanforderung. Die beiliegende Tasche wird komplett getragen; Der Inhalt wird nicht separat durchsucht. Später hinzugefügte neue Elemente werden nicht in die aktuelle Liste aufgenommen.
- Vor jeder Anfrage wird erneut überprüft, ob sich der Artikel noch im Originalbehälter befindet. Sie können einen Container nicht in sich selbst oder in seinem eigenen untergeordneten Element verschachteln. Wenn der Cursor von einem anderen Element belegt ist, wird er durch den Befehl nicht in Ihrem Namen zurückgesetzt.
- Ein fehlender Zielbehälter wird nicht durch einen Rucksack ersetzt. Das Ergebnis 1 bedeutet nicht, dass der Server alle Aktionen akzeptiert hat: Überprüfen Sie ggf. den Inhalt nach der Aktualisierung des Servers. Ein Notstopp unterbricht das Warten; Bereits gesendete Aktionen werden nicht zurückgesetzt.
- Ein unbekannter gespeicherter Name oder ein ungültiges Argumentformat verursacht den Fehler API und gibt nicht 0 zurück. Unterscheiden Sie dies von einem gültigen fehlenden serial-Objekt: Dafür gibt die Operation 0 zurück.

### Interne Funktionen: Parameter, Status und tatsächliche Implementierung

Nachfolgend finden Sie die tatsächlichen C#-Methoden und den ausführbaren Zweig dieses Befehls. Der BASIC-Aufruf verwendet den oben genannten Parametervertrag; C#-Namen dienen der Überprüfung der Implementierung und sind keine zusätzlichen UO-Befehle.

#### 1. ExecuteLegacyManualAlias

Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das Standardziel ist der Rucksack des aktuellen Charakters. Genaue Formen: EmptyContainer(delay), EmptyContainer(delay, source), EmptyContainer(delay, source, destination). Im Spielchat mit dem Standardpräfix: ,emptycontainer 350; aus dem Skript: UO.EmptyContainer(350). Beim Zielen wartet der Befehl auf Auswahl, Abbruch oder Notstopp. Der Client aktualisiert weiterhin das Image und das Netzwerk. Esc sendet keine Übertragungen, verwendet nicht das alte Objekt und gibt 0 zurück. Wenn diese Auswahl durch eine andere Sehenswürdigkeit ersetzt wird, wird die Aktion ebenfalls abgebrochen. Wenn der Inhalt noch nicht heruntergeladen wurde, öffnet der Client die Quelle und wartet bis 3000 ms auf eine Antwort vom Server. Inhalte, die dem Client verborgen bleiben, können nicht ohne den Erhalt von Serverdaten übertragen werden. Eine unzugängliche/zu weit entfernte Truhe oder ein Serververbot führt eher zu einem Fehler als zur Auswahl eines anderen Containers. Nach Erhalt der Daten wird eine Liste der direkten Artikel erstellt. Jeder Stapel wird vollständig migriert, mit jeweils einer Erfassungs- und Rücksetzanforderung. Die beiliegende Tasche wird komplett getragen; Der Inhalt wird nicht separat durchsucht. Später hinzugefügte neue Elemente werden nicht in die aktuelle Liste aufgenommen. Vor jeder Anfrage wird erneut überprüft, ob sich der Artikel noch im Originalbehälter befindet. Sie können einen Container nicht in sich selbst oder in seinem eigenen untergeordneten Element verschachteln. Wenn der Cursor von einem anderen Element belegt ist, wird er durch den Befehl nicht in Ihrem Namen zurückgesetzt. Ein fehlender Zielbehälter wird nicht durch einen Rucksack ersetzt. Das Ergebnis 1 bedeutet nicht, dass der Server alle Aktionen akzeptiert hat: Überprüfen Sie ggf. den Inhalt nach der Aktualisierung des Servers. Ein Notstopp unterbricht das Warten; Bereits gesendete Aktionen werden nicht zurückgesetzt. Ein unbekannter gespeicherter Name oder ein ungültiges Argumentformat verursacht den Fehler API und gibt nicht 0 zurück. Unterscheiden Sie dies von einem gültigen fehlenden serial-Objekt: Dafür gibt die Operation 0 zurück.

```csharp
case "emptycontainer": return ExecuteEmptyContainer(arguments);
```

Projektquelle: `external/InjectionScript/src/InjectionScript/Runtime/InjectionApiUO.cs`; Funktion `ExecuteLegacyManualAlias`.

Ergebnis des externen Befehls: Integer: 1, wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine Übertragungsanforderung gesendet werden konnte; 0 bei leerer Quelle, Bereichsabbruch, ungültigem Ziel, Ladezeitüberschreitung oder teilweisem/gesamtem Sendefehler. Dies ist das Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.


## Beispiele

### Wählen Sie mit Ihrem Visier eine Truhe oder Leiche aus und übertragen Sie sie in Ihren Rucksack

```vb
# Wählen Sie mit Ihrem Visier eine Truhe oder Leiche aus und übertragen Sie sie in Ihren
# Rucksack
#
# Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen
# Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle
# angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das
# Standardziel ist der Rucksack des aktuellen Charakters.
#
# Integer: 1, wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine
# Übertragungsanforderung gesendet werden konnte; 0 bei leerer Quelle, Bereichsabbruch,
# ungültigem Ziel, Ladezeitüberschreitung oder teilweisem/gesamtem Sendefehler. Dies ist das
# Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.

# Der einzige Parameter delay=350 legt das Intervall 350 ms fest. source fehlt, daher erscheint
# das Fadenkreuz.
# destination fehlt ebenfalls: Der Inhalt wandert in den Rucksack des Charakters. Wählen Sie den
# Behälter/die Leiche selbst, nicht nur einen Gegenstand darin.
# sent empfängt 1 oder 0. Die Bedeutung von 0 vereint Aufhebung, Leere und Scheitern; Weitere
# Informationen finden Sie auch im Magazin.

SUB LootSelected()
    UO.Print('Select a chest or corpse')
    VAR sent = UO.EmptyContainer(350)
    IF sent == 0 THEN
        UO.Print('Cancelled, empty, unavailable, or a transfer failed')
    END IF
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- Der einzige Parameter delay=350 legt das Intervall 350 ms fest. source fehlt, daher erscheint das Fadenkreuz.
- destination fehlt ebenfalls: Der Inhalt wandert in den Rucksack des Charakters. Wählen Sie den Behälter/die Leiche selbst, nicht nur einen Gegenstand darin.
- sent empfängt 1 oder 0. Die Bedeutung von 0 vereint Aufhebung, Leere und Scheitern; Weitere Informationen finden Sie auch im Magazin.

### Von einer berühmten Truhe bis zu einem Rucksack ohne Zielfernrohr

```vb
# Von einer berühmten Truhe bis zu einem Rucksack ohne Zielfernrohr
#
# Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen
# Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle
# angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das
# Standardziel ist der Rucksack des aktuellen Charakters.
#
# Integer: 1, wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine
# Übertragungsanforderung gesendet werden konnte; 0 bei leerer Quelle, Bereichsabbruch,
# ungültigem Ziel, Ladezeitüberschreitung oder teilweisem/gesamtem Sendefehler. Dies ist das
# Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.

# delay=350; source ist das echte serial der Truhe. Ersetzen Sie das ungefähre ID durch Ihr
# eigenes. Der Anblick erscheint nicht.
# Der dritte Parameter ist nicht angegeben, also destination=backpack. Im Übertrag sind alle
# Arten von Direktartikeln und Vollstapeln enthalten.
# Print zeigt das Übermittlungsergebnis des Clients an, nicht die Anzahl der Elemente oder die
# Bestätigung des Servers.

SUB EmptyKnownChest()
    VAR source = '0x40001234'
    VAR sent = UO.EmptyContainer(350, source)
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay=350; source ist das echte serial der Truhe. Ersetzen Sie das ungefähre ID durch Ihr eigenes. Der Anblick erscheint nicht.
- Der dritte Parameter ist nicht angegeben, also destination=backpack. Im Übertrag sind alle Arten von Direktartikeln und Vollstapeln enthalten.
- Print zeigt das Übermittlungsergebnis des Clients an, nicht die Anzahl der Elemente oder die Bestätigung des Servers.

### Zwischen zwei ausgewählten Containern

```vb
# Zwischen zwei ausgewählten Containern
#
# Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen
# Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle
# angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das
# Standardziel ist der Rucksack des aktuellen Charakters.
#
# Integer: 1, wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine
# Übertragungsanforderung gesendet werden konnte; 0 bei leerer Quelle, Bereichsabbruch,
# ungültigem Ziel, Ladezeitüberschreitung oder teilweisem/gesamtem Sendefehler. Dies ist das
# Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.

# AddObject mit einem Parameter fordert Sie zur Auswahl eines Objekts auf und speichert seinen
# Namen. Die beiden Auswahlen werden nacheinander durchgeführt.
# Bei EmptyContainer delay=350; source=source_bag; destination=destination_bag. Der dritte
# Parameter gibt eine bestimmte Tasche anstelle eines Rucksacks an.
# Die Namen müssen sich auf verschiedene Container beziehen. Das gestrichene AddObject entfernt
# die bisherige Bedeutung seines Namens, sodass die alte Tasche nicht versehentlich verwendet
# wird.

SUB MoveBetweenBags()
    UO.Print('Select source')
    UO.AddObject('source_bag')
    UO.Print('Select destination')
    UO.AddObject('destination_bag')
    VAR sent = UO.EmptyContainer(350, 'source_bag', 'destination_bag')
    UO.Print('Client request result: ' + STR(sent))
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- AddObject mit einem Parameter fordert Sie zur Auswahl eines Objekts auf und speichert seinen Namen. Die beiden Auswahlen werden nacheinander durchgeführt.
- Bei EmptyContainer delay=350; source=source_bag; destination=destination_bag. Der dritte Parameter gibt eine bestimmte Tasche anstelle eines Rucksacks an.
- Die Namen müssen sich auf verschiedene Container beziehen. Das gestrichene AddObject entfernt die bisherige Bedeutung seines Namens, sodass die alte Tasche nicht versehentlich verwendet wird.

### Vom zuletzt geöffneten Behälter bis zu einer bestimmten Truhe

```vb
# Vom zuletzt geöffneten Behälter bis zu einer bestimmten Truhe
#
# Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen
# Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle
# angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das
# Standardziel ist der Rucksack des aktuellen Charakters.
#
# Integer: 1, wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine
# Übertragungsanforderung gesendet werden konnte; 0 bei leerer Quelle, Bereichsabbruch,
# ungültigem Ziel, Ladezeitüberschreitung oder teilweisem/gesamtem Sendefehler. Dies ist das
# Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.

# delay=500 – ein halbes Sekundenintervall. source=lastcontainer ist der letzte vom Server in
# diesem Client geöffnete Container.
# destination – explizites ID Ihrer Brust; Beispiel ersetzen. lastcontainer und lastobject haben
# unterschiedliche Bedeutungen: der zuletzt geöffnete Container und das zuletzt verwendete
# Objekt.
# Bevor Sie beginnen, stellen Sie sicher, dass die zuletzt geöffnete Quelle diejenige war, die
# Sie benötigen. Der Carry öffnet seine verschachtelten Taschen nicht rekursiv.

SUB EmptyLastOpened()
    VAR destination = '0x40005678'
    UO.EmptyContainer(500, 'lastcontainer', destination)
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay=500 – ein halbes Sekundenintervall. source=lastcontainer ist der letzte vom Server in diesem Client geöffnete Container.
- destination – explizites ID Ihrer Brust; Beispiel ersetzen. lastcontainer und lastobject haben unterschiedliche Bedeutungen: der zuletzt geöffnete Container und das zuletzt verwendete Objekt.
- Bevor Sie beginnen, stellen Sie sicher, dass die zuletzt geöffnete Quelle diejenige war, die Sie benötigen. Der Carry öffnet seine verschachtelten Taschen nicht rekursiv.

### Wählen Sie die Quelle absichtlich aus und geben Sie das Ziel im Voraus an

```vb
# Wählen Sie die Quelle absichtlich aus und geben Sie das Ziel im Voraus an
#
# Überträgt den gesamten direkten Inhalt einer Truhe, Tasche oder Leiche in den angegebenen
# Behälter. Der erste Parameter ist immer die Verzögerung in Millisekunden. Wenn keine Quelle
# angegeben ist, wird ein lokaler Bereich angezeigt: Wählen Sie den Quellcontainer aus. Das
# Standardziel ist der Rucksack des aktuellen Charakters.
#
# Integer: 1, wenn die Quelle nicht leer war und für jedes ausgewählte direkte Element eine
# Übertragungsanforderung gesendet werden konnte; 0 bei leerer Quelle, Bereichsabbruch,
# ungültigem Ziel, Ladezeitüberschreitung oder teilweisem/gesamtem Sendefehler. Dies ist das
# Ergebnis von Client-Anfragen und keine Garantie für eine vom Server bestätigte Entleerung.

# delay=350; source=0 ruft das Visier gezielt auf, behält aber die Möglichkeit, einen dritten
# Parameter zu übergeben.
# destination=storage zeigt auf eine zuvor gespeicherte Truhe. Sobald Sie eine Quelle auswählen,
# werden die Inhalte dorthin übertragen.
# Esc gibt sent=0 ohne Übertrag zurück. Wenn storage unbekannt ist oder nicht existiert, wird
# nicht automatisch ein anderer Container ausgewählt.

SUB SelectSourceOnly()
    UO.AddObject('storage', '0x40005678')
    VAR sent = UO.EmptyContainer(350, 0, 'storage')
END SUB
```

**Erläuterung der Parameter und Ausführung:**

- delay=350; source=0 ruft das Visier gezielt auf, behält aber die Möglichkeit, einen dritten Parameter zu übergeben.
- destination=storage zeigt auf eine zuvor gespeicherte Truhe. Sobald Sie eine Quelle auswählen, werden die Inhalte dorthin übertragen.
- Esc gibt sent=0 ohne Übertrag zurück. Wenn storage unbekannt ist oder nicht existiert, wird nicht automatisch ein anderer Container ausgewählt.

---

[ru](API-UO-EmptyContainer) · [en](API-UO-EmptyContainer-en) · [uk](API-UO-EmptyContainer-uk) · [de](API-UO-EmptyContainer-de) · [fr](API-UO-EmptyContainer-fr) · [it](API-UO-EmptyContainer-it) · [es](API-UO-EmptyContainer-es) · [zh-tw](API-UO-EmptyContainer-zh-tw) · [ja](API-UO-EmptyContainer-ja) · [ko](API-UO-EmptyContainer-ko)

[API](Runtime-API-Manual) · [A–Z](Runtime-API-Alphabetical-Index)
